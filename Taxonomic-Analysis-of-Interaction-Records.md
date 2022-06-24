# Interactions by Taxa

## 1) List all names found in `interactions.tsv`:

```bash
cat interactions.tsv | cut --output-delimiter=$'\n' -f9,28 | sort | uniq > names-1.tsv
```

```tsv
"
" Acourtia thurberi
" Fraxinus velutina
" Mandeville brachysiphon
" Nolina microcarpa
" Rhus aromatica
" Sarcomphalus obtusifolius
" Schizachyrium sp.
" a bacterial disease.
```

### Number of names
```bash
cat names-1.tsv | wc -l
1957706
```

## 2) Clean taxonomic names

Remove non-ascii character from names:
`cat names-1.tsv | sed 's/[^a-zA-Z[:space:]-]//g' | sed 's/^[[:space:]]//g' | sed 's/[[:space:]]$//g'| paste names-1.tsv - > names-clean-2.tsv`

```tsv
 pseudosericea × Potentilla jepsonii	pseudosericea  Potentilla jepsonii
"
" Acourtia thurberi	Acourtia thurberi
" Fraxinus velutina	Fraxinus velutina
" Mandeville brachysiphon	Mandeville brachysiphon
" Nolina microcarpa	Nolina microcarpa
" Rhus aromatica	Rhus aromatica
" Sarcomphalus obtusifolius	Sarcomphalus obtusifolius
" Schizachyrium sp.	Schizachyrium sp
```

## 3) Find taxonomic names

[GNFinder](https://github.com/gnames/gnfinder) was used to find taxonomic names in the cleaned names (second column in `names-clean-2.tsv`)
A docker container was created to provide access to GNFinder API at `localhost:8000/api/v0/find`

The follow script was used to find and expand the index of taxonomic names:

```bash
#!/bin/bash

findname() {
        IFS=$'\n'
	line="$1"
	NAMES=( $(echo $line | cut -f2 | xargs -I {} -n 1  curl -s -X POST "http://localhost:8000/api/v0/find" -H  "accept: application/json" -H  "Content-Type: application/json" -d '{"text":"{}"}' | jq -r 'try .names[].name catch ""') )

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

```tsv
 pseudosericea × Potentilla jepsonii	pseudosericea  Potentilla jepsonii	Potentilla jepsonii
" Acourtia thurberi	Acourtia thurberi	Acourtia thurberi
" Fraxinus velutina	Fraxinus velutina	Fraxinus velutina
" Mandeville brachysiphon	Mandeville brachysiphon	Mandeville brachysiphon
" Nolina microcarpa	Nolina microcarpa	Nolina microcarpa
" Rhus aromatica	Rhus aromatica	Rhus aromatica
" Sarcomphalus obtusifolius	Sarcomphalus obtusifolius	Sarcomphalus obtusifolius
" Schizachyrium sp.	Schizachyrium sp	Schizachyrium
" and (probably planted) Enterolobium cyclocarpum	and probably planted Enterolobium cyclocarpum	Enterolobium cyclocarpum
"(occasional) Hydrodiction utriculatum"	occasional Hydrodiction utriculatum	Hydrodiction utriculatum
```

**Number of unrecognized names:** 952,357 **
**Number of names found by `GNFinder`**: 1,005,349 (51%)
```
cat names-gnfinder-3.tsv | wc -l
1005349
```

**Time**:
```
real	156m32.738s
user	1961m39.937s
sys	361m34.689s
```

## 4) Exact matching using `nomer`

`Nomer` was used to find names in different taxonomic catalogs:
 - GBIF
 - Catalogue of Life (CoL)
 - ITIS
 - NBCI
 - OTT

The following configuration was used during `nomer` execution:

```properties
nomer.append.schema.output=[{"column":0,"type":"externalId"},{"column": 1,"type":"name"},{"column": 2,"type":"rank"},{"column": 3,"type":"commonNames"},{"column": 4,"type":"path"},{"column": 5,"type":"pathIds"},{"column": 6,"type":"pathNames"},{"column": 7,"type":"externalUrl"},{"column": 8,"type":"thumbnailUrl"}]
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

### 4.1) GBIF Matcher

`cat names-gnfinder-3.tsv | nomer append gbif -p nomer.properties > names-nomer-gbif.tsv`

**Total number of names found by `nomer`**: 1,215,681
```
grep -v NONE names-nomer-gbif.tsv | wc -l
1215681
```

**Total number of names not found by `nomer`**: 186,206
```
grep NONE names-nomer-gbif.tsv | wc -l
186206
```

**Time**:
```
real	1m28.721s
user	1m57.209s
sys	0m4.706s
```

## 4.2) Catalogue of Life (Col) Matcher

`cat names-gnfinder-3.tsv | nomer append col -p nomer.properties > names-nomer-col.tsv`

**Total number of names found by `nomer`**: 868,509
```
grep -v NONE names-nomer-col.tsv | wc -l
868509
```

**Total number of names not found by `nomer`**: 240,830
```
grep NONE names-nomer-col.tsv | wc -l
240830
```

**Time**:
```
real	1m55.582s
user	2m57.798s
sys	0m12.779s
```

## 4.3) ITIS

`cat names-gnfinder-3.tsv | nomer append col -p nomer.properties > names-nomer-itis.tsv`

**Total number of names found by `nomer`**: 528,113
```
grep -v NONE names-nomer-itis.tsv | wc -l
528113
```

**Total number of names not found by `nomer`**: 495,878
```
grep NONE names-nomer-itis.tsv | wc -l
495879
```

**Time**:
```
real	1m1.521s
user	1m28.704s
sys	0m4.286s
```

## 4.4) NCBI

`cat names-gnfinder-3.tsv | nomer append col -p nomer.properties > names-nomer-ncbi.tsv`

**Total number of names found by `nomer`**: 651,673
```
grep -v NONE names-nomer-ncbi.tsv | wc -l
651,673
```

**Total number of names not found by `nomer`**: 363,882
```
grep NONE names-nomer-ncbi.tsv | wc -l
363882
```

**Time**:
```
real	1m28.587s
user	2m2.716s
sys	0m16.599s
```

## 4.4) OTT

`cat names-gnfinder-3.tsv | nomer append col -p nomer.properties > names-nomer-ott.tsv`

**Total number of names found by `nomer`**: 3,102,591
```
grep -v NONE names-nomer-ott.tsv | wc -l
3102591
```

**Total number of names not found by `nomer`**: 296,653
```
grep NONE names-nomer-ott.tsv | wc -l
296653
```

**Time**:
```
real	6m24.870s
user	8m9.975s
sys	0m15.077s
```

### 4.4) Merging results

In order to produce a more complete list of recognized/valid names, the results of the taxonomic catalogues are merge into a *names index*.
The *index* was produced by running `nomer` sequentially over the non-matching names (*NONE*) according the following order: **GBIF --> CoL --> ITIS --> NBCI --> OTT**

```
grep -v NONE names-nomer-gbif.tsv > names-index.tsv
grep NONE names-nomer-gbif.tsv | cut -f1-3 | nomer append col -p nomer.properties > names-aux.tsv

grep -v NONE names-aux.tsv >> names-index.tsv
grep NONE names-aux.tsv | cut -f1-3 | nomer append itis -p nomer.properties > names-aux.tsv

grep -v NONE names-aux.tsv >> names-index.tsv
grep NONE names-aux.tsv | cut -f1-3 | nomer append ncbi -p nomer.properties > names-aux.tsv

grep -v NONE names-aux.tsv >> names-index.tsv
grep NONE names-aux.tsv | cut -f1-3 | nomer append ott -p nomer.properties > names-aux.tsv

grep -v NONE names-aux.tsv >> names-index.tsv
grep NONE names-aux.tsv | cut -f1-3 > names-none.tsv
```

**Total number of matched names after merging**: 1,275,436 
**Total number of non-matched names after merging**: 136,702

Examples of non-matched names:
`head names-none.tsv`

```tsv
" Mandeville brachysiphon	Mandeville brachysiphon	Mandeville brachysiphon	NONE		Mandeville brachysiphon							
"(occasional) Hydrodiction utriculatum"	occasional Hydrodiction utriculatum	Hydrodiction utriculatum	NONE		Hydrodiction utriculatum					
"Boemerica cylindrica"	Boemerica cylindrica	Boemerica cylindrica	NONE		Boemerica cylindrica							
"Crescentea alata."	Crescentea alata.	Crescentea alata	NONE		Crescentea alata							
"Dunderbergia" granulosa	Dunderbergia granulosa	Dunderbergia granulosa	NONE		Dunderbergia granulosa							
"Duneus garryana"	Duneus garryana	Duneus garryana	NONE		Duneus garryana							
"Hooker's Primrose Onothera hookeri	Hookers Primrose Onothera hookeri	Onothera hookeri	NONE		Onothera hookeri							
"Lefachigo pinnata"	Lefachigo pinnata	Lefachigo pinnata	NONE		Lefachigo pinnata							
& Chrysopsis zionis	Chrysopsis zionis	Chrysopsis zionis	NONE		Chrysopsis zionis							
& Pimelia spectabilis	Pimelia spectabilis	Pimelia spectabilis	NONE		Pimelia spectabilis
```

Most of non-matched names are misspelling (e.g: *Mandeville brachysiphon* ---> *Mandevilla brachysiphon*) or the genus is abbreviated (e.g: *U. americana*). 

**Note:** `nomer append` may return more than one result per input names, and so, the total number of matched names varies between matchers. But the number of non-matched names is a good comparison between the completeness of each catalog.

## 5) Fuzzy Match names

[GNMatcher](https://github.com/gnames/gnmatcher) allows to fuzzy match of taxonomic names. The names **not found** in the previous step were used as input in `gnmatcher` to fix possible misspelling names.

~A local installation of `gnmatcher` was used (docker container) using a [dump of GN database] (http://opendata.globalnames.org/dumps/gnames-latest.tar.gz).~

```bash
cat names-none.tsv | cut -f3 | sed -e:n -e$\bo -e'N;s/\n/&/5000;to' -ebn -e:o -e'y/\n/,/' | sed 's/,/","/g' | xargs -i -d'\n' -n 1  curl --stderr - -S -f -s -X POST https://matcher.globalnames.org/api/v0/matches -H "accept: application/json" -H  "Content-Type: application/json" -d "{\"names\": [\"{}\"]}" | jq -r 'try (.matches[] | if .matchType != "NoMatch" then .matchItems | min_by(.editDistance) | .matchString else .input end) catch "ERROR" ' | paste names-none.tsv - > names-gnmatcher-5.tsv
``` 

**Time:**
```
real	6m47.459s
user	7m4.052s
sys	0m3.471s
```

### 5.1) Exact matching using `nomer` (2nd iteration)

The output produced by `gnmatcher` was used as input for `nomer` in the same other as before: **GBIF --> Col --> ITIS --> NCBI --> OTT**, but instead of using the **third column** in `nomer.schema.input` configuration file the *fourth column* was used (`gnamatcher output`):

```properties
...
nomer.schema.input=[{"column": 3,"type":"name"}]
...
```

#### GBIF

`cat names-gnmatcher-5.tsv | nomer append gbif -p nomer.properties > names-gnmatcher-nomer-gbif.tsv`

**Total number of names found**: 132,326
``bash
grep -v NONE names-gnmatcher-nomer-gbif.tsv | wc -l
13226
```

**Total number of names not found**: 53,585 
``bash
grep NONE names-gnmatcher-nomer-gbif.tsv | wc -l
53585
```

**Time**:
```
real	0m16.109s
user	0m28.172s
sys	0m2.693s
```
#### CoL

`grep NONE names-gnmatcher-nomer-gbif.tsv | cut -f1-4 | nomer append col -p nomer.properties > names-gnmatcher-nomer-col.tsv`

**Total number of names found**: 120
``bash
grep -v NONE names-gnmatcher-nomer-col.tsv | wc -l
120
```

**Total number of names not found**: 53,462
``bash
grep NONE names-gnmatcher-nomer-col.tsv | wc -l
53462
```

**Time**:
```
real	0m4.567s
user	0m13.872s
sys	0m1.121s
```
#### ITIS

`grep NONE names-gnmatcher-nomer-col.tsv | cut -f1-4 | nomer append itis -p nomer.properties > names-gnmatcher-nomer-itis.tsv`

**Total number of names found**: 158
``bash
grep -v NONE names-gnmatcher-nomer-itis.tsv | wc -l
158
```

**Total number of names not found**: 53,308
``bash
grep NONE names-gnmatcher-nomer-itis.tsv | wc -l
53308
```

**Time**:
```
real	0m4.308s
user	0m13.442s
sys	0m1.127s
```

#### NCBI

`grep NONE names-gnmatcher-nomer-itis.tsv | cut -f1-4 | nomer append ncbi -p nomer.properties > names-gnmatcher-nomer-ncbi.tsv`

**Total number of names found**: 441
``bash
grep -v NONE names-gnmatcher-nomer-ncbi.tsv | wc -l
441
```

**Total number of names not found**: 52,867
``bash
grep NONE names-gnmatcher-nomer-ncbi.tsv | wc -l
52867
```

**Time**:
```
real	0m4.400s
user	0m13.217s
sys	0m1.146s
```
#### OTT

`grep NONE names-gnmatcher-nomer-ncbi.tsv | cut -f1-4 | nomer append ott -p nomer.properties > names-gnmatcher-nomer-ott.tsv`

**Total number of names found**: 1000
``bash
grep -v NONE names-gnmatcher-nomer-ott.tsv | wc -l
1000
```

**Total number of names not found**: 52,392
``bash
grep NONE names-gnmatcher-nomer-ott.tsv | wc -l
52392
```

**Time**:
```
real	0m4.987s
user	0m15.276s
sys	0m1.285s
```

### The unmatched names

Get the list of unmatched names:
`grep NONE names-gnmatcher-nomer-ott.tsv | cut -f1-4 > names-gnmatcher-none.tsv`

**Total number of names with abbreviated genus**: 18,907
```bash
cat names-gnmatcher-none.tsv | cut -f4 | egrep "[A-Z]\. [a-zA-Z]+" | wc -l
18907
```

**Total number of unmatched names excluding names with abbreviated genus**: 33,485
```bash
cat names-gnmatcher-none.tsv | cut -f4 | egrep -v "[A-Z]\. [a-zA-Z]+" | wc -l
33485
```

**Total number of unmatched names only with genus information**: 4,540
```bash
cat names-gnmatcher-none.tsv | cut -f4 | egrep "^[a-zA-Z]+$" | wc -l
4540
```

### Additional catalogs 

####  Index Fungorum

`cat names-gnmatcher-none.tsv | nomer append indexfungorum -p nomer.properties > names-gnmatcher-nomer-indexfungorum.tsv`

**Total number of matched names**: 1,036
```bash
grep -v NONE names-gnmatcher-nomer-indexfungorum.tsv | wc -l
1036
```

**Total number of unmatched names**: 51,367
```bash
grep NONE names-gnmatcher-nomer-indexfungorum.tsv | wc -l
51367
```
#### Discover Life

`grep NONE names-gnmatcher-nomer-indexfungorum.tsv | cut -f1-4 | | nomer append discoverlife -p nomer.properties > names-gnmatcher-nomer-dl.tsv`

**Total number of matched names**: 226
```bash
grep -v NONE names-gnmatcher-nomer-dl.tsv | wc -l
226
```

**Total number of unmatched names**: 51,142
```bash
grep NONE names-gnmatcher-nomer-dl.tsv | wc -l
51142
```

#### Global Names (online)

`grep NONE names-gnmatcher-nomer-dl.tsv | cut -f1-4 | nomer append globalnames -p nomer.properties > names-gnmatcher-nomer-gn.tsv`

**Total number of matched names**: 226
```bash
grep -v NONE names-gnmatcher-nomer-gn.tsv | wc -l
226
```

**Total number of unmatched names**: 51,142
```bash
grep NONE names-gnmatcher-nomer-gn.tsv | wc -l
51142
```

**Number of matches per catalog**:
```bash
cat names-gnmatcher-nomer-gn.tsv | cut -f6 | egrep -o "[a-zA-Z]+" | sort | uniq -c | sort -nr

```


GNMatcher can return more than one result per input. The result with smallest `editDistance` was selected.

```bash
cat names-gnfinder-3.tsv | cut -f3 | sed -e:n -e$\bo -e'N;s/\n/&/5000;to' -ebn -e:o -e'y/\n/,/' | sed 's/,/","/g' | xargs -n1 -d'\n' -i curl -s -X POST localhost:8080/api/v0/matches -H "accept: application/json" -H  "Content-Type: application/json" -d '["{}"]' | jq '.[] | if has("matchItems") then .matchItems | min_by(.editDistance) | .matchString else .input end' | paste names-gnfinder-3.tsv - > names-gnmatcher-4.tsv
```

**Number of names matched: 1,074,025**
```cat names-gnmatcher-4.tsv | wc -l
1074025
```

## 5) Lookup of names in different taxonomies

Using `nomer` to find taxon names in different taxonomies matchers.


First `nomer.properties` was changed to use third column as input (`GNFinder` output):
```properties
...
nomer.schema.input=[{"column":2,"type":"name"}]
...
```

After that, `nomer.properties` was changed to use the fourth column as input (`GNMatcher` output):
```properties
...
nomer.schema.input=[{"column":3,"type":"name"}]
...
```

### 5.1) Taxonomic name lookup in Catalogue of Life (CoL)

Creating a file with all taxonomic names matched by `nomer` and using `col` (Catalogue of Life) matcher in *names-gnmatcher-4.tsv*.

`cat names-gnmatcher-4.tsv | nomer append col -p nomer.properties > names-col-cX-5.tsv`, where cX is c3 (third column as input) or c4 (fourth column was input).

#### Catalogue of Life Summary

**Third column as input (`GNFinder` output):**
- Total number of unique names in the index: **452,430**
```bash
cat names-col-c3-5.tsv | cut -f3 | sort | uniq | wc -l
452430
```

- Total number of names matched in CoL: **266,758** (58.9%)
```bash
grep -v NONE names-col-c3-5.tsv| cut -f3 | sort | uniq | wc -l
266758
```

- Total number of unmatched names in CoL:**185,672** (41.1%)

```bash
grep NONE names-col-c3-5.tsv| cut -f3 | sort | uniq | wc -l
185672
```

`grep NONE names-col-c3-5.tsv | cut -f7 | head`:
```tsv
Mandeville brachysiphon
Hydrodiction utriculatum
Eurypterus
Inocaulis
Boemerica cylindrica
Bossiella chiloensis
Buddleia davidii
Crescentea alata
Dunderbergia granulosa
Duneus garryana
```

**Fourth column as input (`GNMatcher` output):**

- Total number of unique names in the index: **302,145**
```bash
cat names-col-c4-5.tsv | cut -f4 | sort | uniq | wc -l
302145
```

- Total number of names matched in CoL: **1,063,436** (69.3%)
```bash
grep -v NONE names-col-c4-5.tsv| cut -f4 | sort | uniq | wc -l
209294
```

- Total number of unmatched names in CoL:**163,324** (30.7%)

```bash
grep NONE names-col-c4-5.tsv | cut -f4 | sort | uniq | wc -l
92851
```

`grep NONE names-col-c4-5.tsv | cut -f7 | head`:
```tsv
Hydrodiction utriculatum
Eurypterus
Inocaulis
Boemerica cylindrica
Bossiella chiloensis
Buddleia davidii
Dunderbergia granulosa
Duneus garryana
Erineum
Erineum
```

### 5.2) Taxonomic name lookup in GBIF

Creating a file with all taxonomic names matched by `nomer` and using `gbif` (GBIF) matcher in *names-gnmatcher-4.tsv*.

`cat names-gnmatcher-4.tsv | nomer append col -p nomer.properties > names-gbif-5.tsv`

#### GBIF Summary

**Using third column:**

- Total number of unique names in `names-gbif-c4-5.tsv`: **452,432**
```bash
cat names-gbif-c3-5.tsv | cut -f3 | sort | uniq | wc -l
452432
```

- Total number of names matched in GBIF: **317,349** (70.14%)
```bash
grep -v NONE names-gbif-c3-5.tsv | cut -f3 | sort | uniq | wc -l
317349
```

- Total number of unmatched names in GBIF: **135,083** (29.86%)

```bash
grep NONE names-gbif-c3-5.tsv | cut -f3 | sort | uniq | wc -l
135083
```
`grep NONE names-gbif-c3-5.tsv | cut -f7 | head`:
```tsv
Mandeville brachysiphon
Hydrodiction utriculatum
Boemerica cylindrica
Buddleia davidii
Crescentea alata
Dunderbergia granulosa
Duneus garryana
Onothera hookeri
Lefachigo pinnata
Platanthera convallariaefolia var dilatatoides
```

**Using fourth column:**

- Total number of unique names in `names-gbif-c4-5.tsv`: **302,146**
```bash
cat names-gbif-c4-5.tsv | cut -f4 | sort | uniq | wc -l
302146
```

- Total number of names matched in GBIF: **262,431** (86.85%)
```bash
grep -v NONE names-gbif-c4-5.tsv | cut -f4 | sort | uniq | wc -l
262431
```

- Total number of unmatched names in GBIF: **39,715** (13.15%)

```bash
grep NONE names-gbif-c4-5.tsv | cut -f4 | sort | uniq | wc -l
39715
```
`grep NONE names-gbif-c4-5.tsv | cut -f7 | head`:
```tsv
Hydrodiction utriculatum
Boemerica cylindrica
Buddleia davidii
Dunderbergia granulosa
Duneus garryana
Lefachigo pinnata
Testudo biontops
Orvis dalli
Platanthera convallariaefolia
Platanthera convallariaefolia
```


### 5.3) Taxonomic name lookup in ITIS

Creating a file with all taxonomic names matched by `nomer` and using `itis` (ITIS) matcher in *names-gnmatcher-4.tsv*.

`cat names-gnmatcher-4.tsv | nomer append itis -p nomer.properties > names-itis-5.tsv`

#### ITIS Summary

**Using third column:**

- Total number of unique names in `names-itis-c4-5.tsv`: **452,430**
```bash
cat names-itis-c3-5.tsv | cut -f3 | sort | uniq | wc -l
452430
```

- Total number of names matched in ITIS: **317,349** (26.59%)
```bash
grep -v NONE names-itis-c3-5.tsv | cut -f3 | sort | uniq | wc -l
106709
```

- Total number of unmatched names in ITIS: **135,083** (76.41%)

```bash
grep NONE names-itis-c3-5.tsv | cut -f3 | sort | uniq | wc -l
230760
```
`grep NONE names-itis-c3-5.tsv | cut -f7 | head`:
```tsv
Mandeville brachysiphon
Sarcomphalus obtusifolius
Hydrodiction utriculatum
Allocetraria oakesiana
Eurypterus
Inocaulis
Boemerica cylindrica
Buddleia davidii
Berlinia
Brachystegia
```

**Using fourth column:**

- Total number of unique names in `names-itis-c4-5.tsv`: **302,145**
```bash
cat names-itis-c4-5.tsv | cut -f4 | sort | uniq | wc -l
302145
```

- Total number of names matched in ITIS: **85,984** (28.46%)
```bash
grep -v NONE names-itis-c4-5.tsv | cut -f4 | sort | uniq | wc -l
85984
```

- Total number of unmatched names in ITIS: **216,161** (71.54%)

```bash
grep NONE names-itis-c4-5.tsv | cut -f4 | sort | uniq | wc -l
216161
```
`grep NONE names-itis-c4-5.tsv | cut -f7 | head`:
```tsv
Sarcomphalus obtusifolius
Hydrodiction utriculatum
Allocetraria oakesiana
Eurypterus
Inocaulis
Boemerica cylindrica
Buddleia davidii
Berlinia
Brachystegia
Dunderbergia granulosa
```

### 5.3) Taxonomic name lookup in Open Tree of Life (OTT)

Creating a file with all taxonomic names matched by `nomer` and using `ott` (Open Tree of Life) matcher in *names-gnmatcher-4.tsv*.

`cat names-gnmatcher-4.tsv | nomer append itis -p nomer.properties > names-ott-5.tsv`

#### OTT Summary

**Using third column:**

- Total number of unique names in `names-ott-c3-5.tsv`: **452,430**
```bash
cat names-ott-c3-5.tsv | cut -f3 | sort | uniq | wc -l
452430
```

- Total number of names matched in OTT: **250,712** (54.42%)
```bash
grep -v NONE names-ott-c3-5.tsv | cut -f3 | sort | uniq | wc -l
250712
```

- Total number of unmatched names in OTT: **201,718** (44.58%)

```bash
grep NONE names-ott-c3-5.tsv | cut -f3 | sort | uniq | wc -l
201718
```
`grep NONE names-ott-c3-5.tsv | cut -f7 | head`:
```tsv
Mandeville brachysiphon
Hydrodiction utriculatum
Boemerica cylindrica
Buddleia davidii
Crescentea alata
Dunderbergia granulosa
Duneus garryana
Onothera hookeri
Lefachigo pinnata
Platanthera convallariaefolia var dilatatoides
```

**Using fourth column:**

- Total number of unique names in `names-ott-c4-5.tsv`: **302,145**
```bash
cat names-ott-c4-5.tsv | cut -f4 | sort | uniq | wc -l
302145
```

- Total number of names matched in OTT: **198,057** (65.55%)
```bash
grep -v NONE names-ott-c4-5.tsv | cut -f4 | sort | uniq | wc -l
198057
```

- Total number of unmatched names in OTT: **104,088** (34.45%)

```bash
grep NONE names-ott-c4-5.tsv | cut -f4 | sort | uniq | wc -l
104088
```
`grep NONE names-ott-c4-5.tsv | cut -f7 | head`:
```tsv
Hydrodiction utriculatum
Boemerica cylindrica
Buddleia davidii
Dunderbergia granulosa
Duneus garryana
Camptothecium pinnatifidum
Haliplus transversus
Onothera
Lefachigo pinnata
Megachile chomskyi
```

## 6) Merging results of taxon matchers

The third column of `names-gnmatcher-4.tsv` contains the output of `GNFinder`, these names are more completed than the names in the fourth column (`GNMatcher` output), since `GNMatcher` tries to match higher ranks when the provided input does not match any name in database. However, `GNMatcher` can correct misspeling names and then `nomer` can find matches for the corrected names.

In order to have most of the names normalized by `nomer` we combined the restuls of using `nomer` with `GNFinder` as input and the results of `nomer` with `GNMatcher` as input.
The order of matchers used to get a final list of normalized names were:

- GBIF (best number of hits)
- COL
- OTT
- ITIS

### 6.1) Combine results of `nomer`


```bash
grep -h -v NONE names-gbif-c3-5.tsv names-gbif-c4-5.tsv names-col-c3-5.tsv names-col-c4-5.tsv \
names-ott-c3-5.tsv names-ott-c4-5.tsv names-itis-c3-5.tsv names-itis-c4-5.tsv > aux.tsv
cat aux.tsv | sort | uniq > names-index.tsv
```

**Total number of unique names in `names-gnmatcher-4.tsv`: 302,146**
```bash
cat names-gnmatcher-4.tsv | cut -f4 | sort | uniq | wc -l
302146
```

**Total number of unique names in the `index`: 291,862** (90.73%)
```bash
cat names-index.tsv | cut -f4 | sort | uniq | wc -l
274134
```

**Total number of unregonized names: **

### 6.2) Using Global Names Matcher (online)

Global Names Matcher is an online matcher and it is much slower than other matchers.
The GN matcher was used to normalized names not found by any of previous matchers.

```bash
grep -h NONE names-gbif-c3-5.tsv names-gbif-c4-5.tsv names-col-c3-5.tsv names-col-c4-5.tsv \
names-ott-c3-5.tsv names-ott-c4-5.tsv names-itis-c3-5.tsv names-itis-c4-5.tsv > aux.tsv
cat aux.tsv | sort | uniq > names-none.tsv
cat names-none.tsv | nomer append globalnames -p nomer.properties > names-gn-6.tsv
```

## 7) Mapping names to `source` and `target` columns of interactions records

**`sourceTaxa`**:
`cat interactions.tsv | cut -f8 | xargs -i -d'\n' grep -Fw -m 1 '{}' names-nomer-col.tsv | cut -f7-16 | paste interactions.tsv - > interactions-norm.tsv`

**`targetTaxa`**:
`cat interactions-norm.tsv | cut -f29 | xargs -i -d'\n' grep -Fw -m 1 '{}' names-nomer-col.tsv | cut -f7-16 | paste interactions-norm.tsv - > interactions-norm2.tsv`

`mv interactions-norm2.tsv interactions-norm.tsv`

`head -n1 interactions-norm.tsv`:
```tsv
c8b78a5bccd176bb8fcedda9e524715fd608a7b9239d05583d40d18e50bed7f8	https://en.wiktionary.org/wiki/support	5d7d7493-9078-4f49-bd94-34bd1e0b7611		USON	b0f40a47-060e-44e0-a38b-2d9af2293648	UNISON		Amoreuxia palmatifida			Plantae | Magnoliophyta | Malvales | Bixaceae | Amoreuxia | Amoreuxia palmatifida	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Bursera fagaroides												PreservedSpecimen	2004-09-04T00:00:00Z	28.9849	-110.952		Cerro Agua Lurca		https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	local	hash://sha256/002d7f3e3148965d09d33f552b42ec5f050c783e2cc4577b415f8cd0fc5bf198 via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///media/external/projects/globi-dwca-index/data/002d7f3e3148965d09d33f552b42ec5f050c783e2cc4577b415f8cd0fc5bf198/./			0.12.4	Amoreuxia palmatifida	SYNONYM_OF	COL:WNKR	Cochlospermum palmatifidum	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Malvales | Cochlospermaceae | Cochlospermum | Cochlospermum palmatifidum	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3HP | COL:624CS | COL:3RQ6 | COL:WNKR	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/WNKR	Bursera	HAS_ACCEPTED_NAME	COL:5X5SF	Bursera fagaroides	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Sapindales | Burseraceae | Bursera | Bursera fagaroides	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3ZY | COL:7GV | COL:62HRS | COL:5X5SF	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/5X5SF
```

### Mapping results

**Number of interaction records with non-matched `source` OR `target` names: 7,583,067 (49.7%)**
```
grep NONE interactions-norm.tsv | wc -l
```

`grep NONE interactions-norm.tsv | head | cut -f28,65,66,68`:

```tsv
Fouquieria macdougalli	Fouquieria	NONE	Fouquieria macdougalli
Pachycereus pecten-aboriginum	Pachycereus pectenaboriginum	NONE	Pachycereus pecten aboriginum
Fouquieria macdougalli	Fouquieria	NONE	Fouquieria macdougalli
Fouquieria macdougallii	Fouquieria	NONE	Fouquieria macdougallii
Pachycereus pecten-aboriginum	Pachycereus pectenaboriginum	NONE	Pachycereus pecten aboriginum
limestone cliff bases. Chihuahuan desertscrub on limestone.		NONE	Limestone cliff bases desertscrub limestone
Jatropha cardiopylla	Jatropha cardiophylla	NONE	Jatropha cardiopylla
Fouquieria macdougalli	Fouquieria	NONE	Fouquieria macdougalli
F. splendens	Splendens	NONE	Splendens
Pachycereus pecten-aboriginum.	Pachycereus pectenaboriginum	NONE	Pachycereus pecten aboriginum
```

**Number of interaction records with matched both `source` AND `target` names: 7,665,431 (50.3%)**
```
grep -v NONE interactions-norm.tsv | wc -l
7665431
````