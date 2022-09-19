# 1) List all names found in `interactions.tsv`:

```bash
cat interactions.tsv | cut --output-delimiter=$'\n' -f9,28 | sort | uniq > names-1.tsv
```

## Number of names
```bash
cat names-1.tsv | wc -l
998708
```

# 2) Clean taxonomic names

Remove non-ascii character and capitalize taxonomic names. Also remove some records which are known to not be taxon names.

```bash
cat names-1.tsv | sed 's/[^a-zA-Z[:space:]-]//g' | \
sed 's/^[[:space:]]//g' | \
sed 's/[[:space:]]$//g'| \
sed 's/.*/\u$/' | \
paste names-1.tsv - | \
egrep -v "^IP\." | \
egrep -v "^IPJ\." | \
egrep -v "^UCSC" | \
egrep -v "^ADGC" > names-clean-2.tsv
```

Number of remain names:
```bash
cat names-clean-2.tsv | wc -l
841731
```

# 3) Find taxonomic names

[GNFinder](https://github.com/gnames/gnfinder) was used to find taxonomic names in the cleaned names (second column in `names-clean-2.tsv`)
A docker container was created to provide access to GNFinder API at `localhost:8000/api/v1/find`

The follow script was used to find and expand the index of taxonomic names:

```bash
#!/bin/bash

findname() {
        IFS=$'\n'
	line="$1"
	NAMES=( $(echo $line | cut -f2 | xargs -I {} -n 1  curl -s -X POST "http://localhost:8000/api/v1/find" -H  "accept: application/json" -H  "Content-Type: application/json" -d '{"text":"{}"}' | jq -r 'try .names[].name catch ""') )

	SOURCE=( ${NAMES[@]:-"NONE"} )
        for s in "${SOURCE[@]}"
        do
		echo -e "$line\t$s"
        done
}
export -f findname
cat "$@" | parallel -j`nproc` -k findname
```

Run: `./gnfinder.sh names-clean-2.tsv > names-gnfinder-3.tsv`


```bash
cat names-gnfinder-3.tsv | wc -l
904084
```

Number of unique names found by `gnfinder`:

```bash
cat names-gnfinder-3.tsv | cut -f3 | sort | uniq | wc -l
473712
```

# 4) Exact matching using `nomer` offline matchers

`Nomer` was used to find names in different taxonomic catalogs:
 - GBIF (gbif)
 - Catalogue of Life (col)
 - ITIS (itis)
 - NBCI (ncbi)
 - Fungorum (indexfungorum)
 - DiscoverLife (discoverlife)

The following configuration was used during `nomer` execution:

```properties
nomer.append.schema.output=[{"column":0,"type":"externalId"},{"column": 1,"type":"name"},{"column": 2,"type":"rank"},{"column": 3,"type":"commonNames"},{"column": 4,"type":"path"},{"column": 5,"type":"pathIds"},{"column": 6,"type":"pathNames"},{"column": 7,"type":"externalUrl"}]
nomer.cache.dir=./.nomer
nomer.col.name_usage.reverse_sorted=false
nomer.col.name_usage.url=zip:https://download.catalogueoflife.org/col/latest_coldp.zip!/NameUsage.tsv
nomer.doi.cache.url=
nomer.doi.min.match.score=100
nomer.eol.taxon=gz:https://zenodo.org/record/3834881/files/taxon.tab.gz!/taxon.tab
nomer.gbif.ids=gz:https://zenodo.org/record/5222044/files/gbif-backbone-by-id.tsv.gz!/gbif-backbone-by-id.tsv
nomer.gbif.names=gz:https://zenodo.org/record/5222044/files/gbif-backbone-by-name.tsv.gz!/gbif-backbone-by-name.tsv
nomer.indexfungorum.export=https://uofi.box.com/shared/static/54l3b7h4q4pwqq4fgqvx42h3d328fl1c.csv
nomer.itis.synonym_links=gz:https://zenodo.org/record/3833105/files/synonym_links.gz!/synonym_links
nomer.itis.taxon_unit_types=gz:https://zenodo.org/record/3833105/files/taxon_unit_types.gz!/taxon_unit_types
nomer.itis.taxonomic_units=gz:https://zenodo.org/record/3833105/files/taxonomic_units.gz!/taxonomic_units
nomer.ncbi.merged=tar:gz:https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz!/taxdump.tar!/merged.dmp
nomer.ncbi.names=tar:gz:https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz!/taxdump.tar!/names.dmp
nomer.ncbi.nodes=tar:gz:https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz!/taxdump.tar!/nodes.dmp
nomer.nodc.url=tar:gz:https://www.nodc.noaa.gov/cgi-bin/OAS/prd/download/50418.1.1.tar.gz!/50418.1.1.tar!/0050418/1.1/data/0-data/NODC_TaxonomicCode_V8_CD-ROM/TAXBRIEF.DAT
nomer.ott.taxonomy=https://files.opentreeoflife.org/ott/ott3.3/ott3.3/taxonomy.tsv
nomer.plazi.treatments.archive=https://github.com/plazi/treatments-rdf/archive/master.zip
nomer.pmid2doi.cache.url=https://ftp.ncbi.nlm.nih.gov/pub/pmc/PMC-ids.csv.gz
nomer.preston.dir=
nomer.preston.remotes=https://zenodo.org/record/6473194/files
nomer.preston.version=hash://sha256/d58ab1acf350f056a75bde7f4175d14c5e4dfaf0bf20e2eedbb2fb585bdf0822
nomer.schema.input=[{"column": 2,"type":"name"}]
nomer.schema.output=[{"column":2,"type":"externalId"},{"column": 3,"type":"name"}]
nomer.taxon.name.correction.url=https://github.com/globalbioticinteractions/globi-taxon-names/raw/main/taxon-name-mapping.csv
nomer.taxon.name.stopword.url=https://github.com/globalbioticinteractions/globi-taxon-names/raw/main/non-taxon-words.txt
nomer.taxon.rank.cache.url=
nomer.taxon.rank.map.url=
nomer.term.cache.url=https://zenodo.org/record/6394935/files/taxonCache.tsv.gz
nomer.term.map.maxLinksPerTerm=125
nomer.term.map.url=https://zenodo.org/record/6394935/files/taxonMap.tsv.gz
```

In order to produce a more complete list of recognized/valid names, the results of the taxonomic catalogues are merge into a *names index*.
The *index* was produced by running `nomer` sequentially over the non-matching names (*NONE*) according the following order: **gbif --> col --> itis --> ncbi --> indexfungorum --> discoverlife**

## 4.1) GBIF
```bash
cat names-gnfinder-3.tsv | nomer append gbif -p nomer.properties > names-nomer-gbif.tsv
```

**Matched names**:
```bash
cat names-nomer-gbif.tsv | grep -v NONE | wc -l
746447
cat names-nomer-gbif.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
189872
```

**Unmatched names**:
```bash
cat names-nomer-gbif.tsv | grep NONE | wc -l
392481
```

**Timing**:
```
real	6m39,475s
user	2m14,402s
sys	0m20,500s
```


## 4.2) Catalogue of Life (CoL)

```bash
cat names-gnfinder-3.tsv | nomer append col -p nomer.properties > names-nomer-col.tsv
```

**Matched names**:
```bash
cat names-nomer-col.tsv | grep -v NONE | wc -l
545108
cat names-nomer-col.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
162688
```

**Unmatched names**:
```bash
cat names-nomer-col.tsv | grep NONE | wc -l
428019
```

**Timing**:
```
real	6m37,537s
user	2m54,598s
sys	0m18,444s
```

## 4.3) ITIS

```bash
cat names-gnfinder-3.tsv | nomer append itis -p nomer.properties > names-nomer-itis.tsv
```

**Matched names**:
```bash
cat names-nomer-itis.tsv | grep -v NONE | wc -l
347508
cat names-nomer-itis.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
76890
```

**Unmatched names**:
```bash
cat names-nomer-itis.tsv | grep NONE | wc -l
567829
```

**Timing**:
```
real	3m2,181s
user	1m38,765s
sys	0m14,242s
```

## 4.4) NCBI

```bash
cat names-gnfinder-3.tsv | nomer append ncbi -p nomer.properties > names-nomer-ncbi.tsv
```

**Matched names**:
```bash
cat names-nomer-ncbi.tsv | grep -v NONE | wc -l
425748
cat names-nomer-ncbi.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
133986
```

**Unmatched names**:
```bash
cat names-nomer-ncbi.tsv | grep NONE | wc -l
485989
```

**Timing**:
```
real	10m15,315s
user	2m3,297s
sys	0m17,801s
```

## 4.5) Open Tree of Life (OTT)

```bash
cat names-gnfinder-3.tsv | nomer append ott -p nomer.properties > names-nomer-ott.tsv
```

**Matched names**:
```bash
cat names-nomer-ott.tsv | grep -v NONE | wc -l
2028580
cat names-nomer-ott.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
170961
```

**Unmatched names**:
```bash
cat names-nomer-ott.tsv | grep NONE | wc -l
457221
```

**Timing**:
```
real	199m3,494s
user	79m59,802s
sys	2m53,609s
```

## 4.6) Fungorum (indexfungorum)

```bash
cat names-gnfinder-3.tsv | nomer append indexfungorum -p nomer.properties > names-nomer-indexfungorum.tsv
```

**Matched names**:
```bash
cat names-nomer-indexfungorum.tsv | grep -v NONE | wc -l
107503
cat names-nomer-indexfungorum.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
46841
```

**Unmatched names**:
```bash
cat names-nomer-indexfungorum.tsv | grep NONE | wc -l
805181
```

**Timing**:
```
real	1m38,728s
user	1m13,730s
sys	0m12,989s
```

## 4.7) DiscoverLife

```bash
cat names-gnfinder-3.tsv | nomer append discoverlife -p nomer.properties > names-nomer-discoverlife.tsv
```

**Matched names**:
```bash
cat names-nomer-discoverlife.tsv | grep -v NONE | wc -l
4915
cat names-nomer-discoverlife.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
3737
```

**Unmatched names**:
```bash
cat names-nomer-discoverlife.tsv | grep NONE | wc -l
899300
```

**Timing**:
```
real	1m14,029s
user	1m1,340s
sys	0m10,630s
```


## 4.8) Summary

Summary of results of matchers sorted by number of unique names matched (#Uniq. names matched):

| Matcher | #Uniq. names matched | #Matched | #Unmatched |
|---------|----------------------|------------|
| GBIF | 189872 | 746447 | 392481 |
| OTT | 170961 | 2028580 | 457221 |
| CoL |  162688 | 545108 | 428019 |
| NCBI | 133986 | 425748 |485989 |
| ITIS | 76890 | 347508 | 567829 |
| Index Fungorum | 46841 | 107503 | 805181 |
| DiscoverLife | 3737 | 4915 | 899300 |


## 4.9) Merging results

### Merging names

In order to produce a more complete list of recognized/valid names, the results of the taxonomic catalogues are merge into a *names index*.

Producing a list of unmatched names:
`cat names-gnfinder-3.tsv | nomer append gbif -p nomer.properties | grep NONE | cut -f1-3 | nomer append col -p nomer.properties |  cut -f1-3 | nomer append itis -p nomer.properties | grep NONE | cut -f1-3 | nomer append ncbi -p nomer.properties |  grep NONE | cut -f1-3 | nomer append indexfungorum -p nomer.properties | grep NONE | cut -f1-3 | nomer append discoverlife -p nomer.properties | grep NONE | cut -f1-3 | nomer append ott -p nomer.properties | grep NONE > names-none.tsv`

Producing a list of matched names:
`cat names-gnfinder-3.tsv | nomer append gbif -p nomer.properties | grep -v NONE | nomer append col -p nomer.properties |  grep -v NONE  | nomer append itis -p nomer.properties | grep -v NONE  | nomer append ncbi -p nomer.properties | grep -v NONE  | nomer append indexfungorum -p nomer.properties | grep -v NONE | nomer append discoverlife -p nomer.properties | grep -v NONE | nomer append ott -p nomer.properties | grep -v NONE > names-index.tsv`


**Total number of names in the index**: 790,104
**Total number of unique names in the index**: 213,589


### The Unmatched names

Examples of unmatched names:
`cat names-none.tsv | shuf | head`

```tsv
Seremoa serrulata	Seremoa serrulata	Seremoa serrulata
Dominant species: Larrea divaricata subsp. tridentata	Dominant species Larrea divaricata subsp. tridentata	Larrea divaricata subsp. tridentata
Lithosper	Lithosper	Lithosper
Eriogonium fasciculatum.	Eriogonium fasciculatum.	Eriogonium fasciculatum
Influenza A virus (A/chicken/Guangdong/Y367/2012(H9))	Influenza A virus AchickenGuangdongYH	Influenza A virus AchickenGuangdongYH
Microtus oeconomus unalascensis	Microtus oeconomus unalascensis	Microtus oeconomus unalascensis
Mykosyrinx cissi (DC.) G.Becker	Mykosyrinx cissi DC. G.Becker	Mykosyrinx cissi
5477 and 5479) collected at this location.	And  collected at this location.	And  collected at this location.
Diospyros virginica	Diospyros virginica	Diospyros virginica
Influenza A virus (A/swine/Italy/30574/2005(H3N2))	Influenza A virus AswineItalyHN	Influenza A virus AswineItalyHN
```

Some of the unmatched names are misspelled (e.g: *Mandeville brachysiphon* ---> *Mandevilla brachysiphon*, *Seremoa serrulata* ---> *Serenoa serrulata*) or the genus is abbreviated (e.g: *U. americana*).

**Note:** `nomer append` may return more than one result per input names, and so, the total number of matched names varies between matchers. But the number of non-matched names is a good comparison between the completeness of each catalog, as well as, the number of unique names.

**Total number of unmached names**: 352,451
```bash
cat names-none.tsv | wc -l
352451
```

**Total number of names with abbreviated genus**: 18,907
```bash
cat names-none.tsv | cut -f3 | egrep "[A-Z]\. [a-zA-Z]+" | wc -l
16476
```

**Total number of unmatched names excluding names with abbreviated genus**: 335,975
```bash
cat names-none.tsv | cut -f3 | egrep -v "[A-Z]\. [a-zA-Z]+" | wc -l
335975
```

**Total number of unmatched names contain only on word (e.g with genus only)**: 40,096
```bash
cat names-none.tsv | cut -f3 | egrep "^[a-zA-Z]{3,}$" | wc -l
40,096
```


## Global Names (online)

`grep NONE names-gnmatcher-nomer-dl.tsv | cut -f1-4 | nomer append globalnames -p nomer.properties > names-gnmatcher-nomer-gn.tsv`

**Total number names**: 352,451
```bash
cat names-none.tsv | wc -l
352451
```

**Total number of matched names**: 865,798
```bash
cat names-nomer-globalnames.tsv | grep -v NONE | wc -l
865798
```

**Total number of unique matched names**: 50,239
```bash
cat names-nomer-globalnames.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
50239
```

**Total number of unmatched names**: 1,322,766
```bash
cat names-nomer-globalnames.tsv | grep NONE | wc -l
1322766
```

**Number of matches per catalog**:
```bash
cat names-nomer-globalnames.tsv | cut -f6 | egrep -o "[a-zA-Z]+" | sort | uniq -c | sort -nr
 201809 GBIF
 162852 OTT
 123953 IRMNG
 109938 NCBI
  88235 IF
  82035 ITIS
  53097 WORMS
  43424 TAXON
  43424 INAT
    455 SpecCode
    455 FBC
    331 SLB
    124 FB
```


### Merging offline and online names indecies

`cat names-nomer-globalnames names-index.tsv > names-index.all.tsv`

#### Offiline index

**Total number of unique names**: 473,712
```bash
cat names-gnfinder-3.tsv | cut -f3 | sort | uniq | wc -l
473712
```

**Total number of matched names**: 238238
```bash
cat names-index.tsv | cut -f6 | sort | uniq | wc -l
238238
```

**Total number of unmatched names**: 235,474


#### Online index

**Total number of unique names**: 230,754
```bash
cat names-none.tsv | cut -f3 | sort | uniq | wc -l
230754
```

**Total number of matched names**: 50,239
```bash
cat names-nomer-globalnames.tsv | grep -v NONE | cut -f6 | sort | uniq | wc -l
50239
```

**Total number of unmatched names**: 180,515


#### Offline + Online index

**Total number of unique names**: 473,712
```bash
cat names-gnfinder-3.tsv | cut -f3 | sort | uniq | wc -l
473712
```

**Total number of matched names**: 255,290
```bash
cat names-index-all.tsv | cut -f6 | sort | uniq | wc -l
255290
```

**Total number of unmatched names**: 218,422


### Removing duplicates

The command `nomer append` may return multiple matches per input with the it matches more than one name in a taxonomy. So, we removed the duplicate using the original names as key:

- Remove quotes (`"`), commas (`,`) and blank spaces (`[[:space:]+]`) of only the first column (original names):  `awk -F"\t" 'BEGIN{OFS="\t"}{gsub(/[",]|^\.|\.$/,"",$1);print}'`
- Lower casing first column: (`sed -r 's/([^ \t]+\s)/\L\1/'`)
- Sort by first column and get only unique keys: sort -t$'\t' -u -k1,1 --parallel=`nproc`

```
cat names-index-all.tsv | awk -F"\t" 'BEGIN{OFS="\t"}{gsub(/[",]|^\.|\.$/,"",$1);print}' | sed 's/^[ \t]*//' | sed 's/[ \t]+\t/\t/' | sed -r 's/([^\t]+\s)/\L\1/' | sort -t$'\t' -u -k1,1 --parallel=`nproc` > names-index-uniq.tsv
```

**Total number of unique names in the index**: 575,862
```bash
cat names-index-all.tsv | wc -l
557862

```
**Total number of unique original names**: 842,155
```bash
cat names-gnfinder-3.tsv | cut -f1 | sort | uniq | wc -l
842155
```

# 6) Mapping matched names to `sourceTaxon` and `targetTaxon` columns of interactions records

## 6.1) Creating the mapping file

The `translate-names` matcher uses a [CSV mapping file](https://github.com/globalbioticinteractions/globi-taxon-names/raw/main/taxon-name-mapping.csv) in the format:

|Original name|New name|
|-----|-----|

Since we want to include the all the columns in the `names-index-uniq.tsv` file (valid names, paths, ranks, taxon ids, etc.) the **New name** column was created by concatenate all the columns using a dummy separator (`#`). It will simplify the execution of `nomer` and splitting the concatenated values into actual columns (`\t`).

Replace first tab (`\t`) by comma:
`cat names-index-uniq.tsv | cut -f1,5-12 | sed 's/\t/,/' | sed 's/\t/#/g' > taxon-name-mapping.csv`

Change `nomer` configuration:
```properties
...
nomer.taxon.name.correction.url=file:///home/jose_asalim_gmail_com/names-translate.csv
...
```

## 6.2) Prepare interactions records

- Grab only necessary columns from interactions file:
`cat interactions.tsv.bz2 | bunzip2 | cut -f9,20,21,28,41,42,43,45 | bzip2 -c > interactions-short.tsv.bz2`

- Remove quotes and commas from `sourceTaxon` and `targetTaxon`:
`cat interactions-short.tsv.bz2 | bunzip2 | awk -F"\t" 'BEGIN{OFS="\t"}{tolower(gsub(/[",]/,"",$9));tolower(gsub(/[",]/,"",$28));print}' | sed 's/^[ \t]*//' | sed 's/[ \t]*\t/\t/' | bzip2 -c > interactions-clean.tsv.bz2`

## 6.3) Running `translate-names` matcher

Change `nomer` configuration for `sourceTaxon`:
```properties
...
nomer.schema.input=[{"column": 0,"type":"name"}].
...
```

Run `nomer`:
`cat interactions-clean.tsv.bz2 | bunzip2 | nomer append translate-names -p nomer.properties | bzip2 -c > interactions-aux.tsv.bz2`


Change `nomer` configuration for `targetTaxon`:
```properties
...
nomer.schema.input=[{"column": 3,"type":"name"}].
...
```

Run `nomer`:
`cat interactions-aux.tsv.bz2 | bunzip2 | nomer append translate-names -p nomer.properties | bzip2 -c > interactions-translate.tsv.bz2`

Remove temporary file:
`rm interactions-aux.tsv.bz2`

## 6.4) Transform interactions output

Split field delimited by `#` into columns delimited by `\t`:
```bash
cat interactions-translate.tsv.bz2 | bunzip2 | sed 's/#/\t/g' | bzip2 -c > /tmp/interactions-translate.tsv.bz2
mv /tmp/interactions-translate.tsv.bz2 interactions-translate.tsv.bz2
```