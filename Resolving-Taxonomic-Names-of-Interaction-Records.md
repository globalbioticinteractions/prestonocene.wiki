# Resolving and normalizing taxonomic names using `nomer`

## Methods

### Cleaning up taxon names

Before using `nomer` to resolve taxonomic names in the interaction records we produced a list of all taxon names in the interaction records. We removed special characters in the names (non-alphabetic characters), as well as, white-spaces at the beginning and ending of the names and fix (probably) some OCR errors (e.g. 0 instead of O). We also converted uppercase name (e.g. `ZIZANIOPSIS MILIACEA`) to capitalized names, since `gnfinder` used to identify taxon names in the interactions records is sensitive to upper and lower case strings.

```Makefile
$(ELTON) names --cache-dir=$(ELTON_DATASET_DIR) | tail -n+2 | cut -f1-7 | gzip > $(BUILD_DIR)/globi-names.tsv.gz

cat names.tsv | sed 's/^0\([a-zA-Z]*\)/O\1/g' | sed 's/[^a-zA-Z[:space:]\.-]//g' | sed 's/^[[:space:]]+//g' | sed 's/[[:space:]]+$//g'| sed 's/^\([A-Z\.]\+[[:space:]]*[A-Z]*\)$/\L\1/g' | sed -e 's/\b\(.*\)/\u\1/g' | paste names.tsv - > names-cleaned.tsv
```

### Finding taxon names in strings

Many names in the `names-cleaned.tsv` file contain additional text besides the taxonomic name (e.g. *And Bouteloua curtipendula with scattered Juniperus deppeana*) or contains taxon names with non identified epithet (e.g. *And Botrychium sp*). Those names return no match when using `nomer`, since it use a exact name matching. In order to extract only the taxonomic names from these names we used [`gnfinder`](https://github.com/gnames/gnfinder). The `gnfinder` tool is very fast finder of scientific names, which uses dictionary and NLP approaches to find scientific names in texts. It can also verifies the scientific names found against several taxonomic catalogues (online). Here, we use the offline approach and we used `gnfinder` only to find scientific names without verification, since we used `nomer` to verify and resolve scientific names.

Using the `names-cleaned.tsv` file as input of the script shown bellow, we generated a list of names with additional column: the name found by `gnfinder` (third column in the output). 

The script bellow process each line of the input file in parallel passing the second column of `names-cleaned.tsv` file as input (cleaned name) to a `gnfinder` API (started at the `localhost:8080`). The `gnfinder` may produces multiple output for a single input name if more than one scientific name is found in the input name. In this case, we replicate the first and second columns of the input file and add the name found by `gnfinder` in the third column. When `gnfinder` did not find a scientific name we append the string `NONE` to the third column.

```bash
#!/bin/bash

findname() {
        IFS=$'\n'
        line="$1"
        INPUT=$(echo $line | cut -f2)
        NAMES=( $(echo $INPUT | xargs -I NAME -n 1  curl -s -X POST "http://localhost:8080/api/v1/find" -H  "accept: application/json" -H  "Content-Type: application/json" -d '{"text":"NAME"}' | jq -r 'try .names[].name catch ""') )

        SOURCE=( ${NAMES[@]:-"NONE"} )
        for s in "${SOURCE[@]}"
        do
                echo -e "$line\t$s"
        done
}

# Starting gnfinder API
./gnfinder -l eng -U -p 8080 &> /dev/null

# Finding names in parallel
export -f findname
cat "$@" | parallel -j`nproc` -k findname
```

After running the script above we replaced the `NONE` flag (names not found by `gnfinder`) with the name in the second column of the input file and then used `nomer` to resolve the names in the third column of `names-gnfinder.tsv` file.
```bash
./gnfinder.sh names-cleaned.tsv > names-gnfinder.tsv
```


### Pre-processing names for `nomer`

Extract binomials (genus + epithet) from names with infraspecific epithet:
```bash
cat names-gnfinder.csv | cut -f3 | awk '{if (NF>2) { print $1" "$2 } else { $0 }}' > binomials.tsv
cat binomials.tsv >> names-gnfinder.tsv
```


### Resolving taxon names using `nomer`

`Nomer` can be used several taxonomic names sources (catalogues) for matching names. The matchers can be divided in *online* and *offline* matchers. Online matchers try to match names against online catalogues API's (e.g. GlobalNames, GBIF API), while offline matchers use a dump file (first download from a source) of a catalogue (e.g. GBIF Backbone dump).

We use only offline matchers, since it simplifies the process to reproduce the results presented here, and these matchers are much faster compared to online matchers.

The dataset contained all interactions with names (source and target) resolved by `nomer` was produced by executing `nomer` sequentially using the output of a previous execution as input of the next execution. Before every execution we filtered out the taxonomic names resolved and used as input only those records with unmatched names. The order of matchers used was:  GBIF->CoL->ITIS->NCBI->World Flora Online->IndexFungorum->OTT.

Resolving names using each offline matcher individually:
```bash
cat names-gnfinder.tsv | nomer append gbif -p nomer.properties > names-gbif.tsv
cat names-gnfinder.tsv | nomer append col -p nomer.properties > names-col.tsv
cat names-gnfinder.tsv | nomer append itis -p nomer.properties > names-itis.tsv
cat names-gnfinder.tsv | nomer append ncbi -p nomer.properties > names-ncbi.tsv
cat names-gnfinder.tsv | nomer append wfo -p nomer.properties > names-wfo.tsv
cat names-gnfinder.tsv | nomer append indexfungorum -p nomer.properties > names-indexfungorum.tsv
cat names-gnfinder.tsv | nomer append ott -p nomer.properties > names-ott.tsv
```

Sequentially resolving names using offline matchers:
```bash
cat names-gnfinder.tsv | nomer append gbif -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE > names-index.tsv

cat names-nomer-none.tsv | nomer append col -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE >> names-index.tsv

cat names-nomer-none.tsv | nomer append itis -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-nok.tsv
cat names-nomer.tsv | grep -v NONE >> names-nomer-ok.tsv

cat names-nomer-none.tsv | nomer append ncbi -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE >> names-index.tsv

cat names-nomer-none.tsv | nomer append wfo -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE >> names-index.tsv

cat names-nomer-none.tsv | nomer append indexfungorum -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE >> names-index.tsv

cat names-nomer-none.tsv | nomer append ott -p nomer.properties > names-nomer.tsv
cat names-nomer.tsv | grep NONE | cut -f1-3 > names-nomer-none.tsv
cat names-nomer.tsv | grep -v NONE >> names-index.tsv
````

The command `nomer append` can produce multiple results for a single input name, but we maintained just the first match for each input name in the `names-index-uniq.tsv` file:
```bash
cat names-index.tsv | sort -t$'\t' -k1,3 -u > names-index.uniq.tsv
```

In all `nomer` execution above we used the `nomer.properties` as follow:
```properties
nomer.append.schema.output=[{"column":0,"type":"externalId"},{"column": 1,"type":"name"},{"column": 2,"type":"rank"},{"column": 3,"type":"commonNames"},{"column": 4,"type":"path"},{"column": 5,"type":"pathIds"},{"column": 6,"type":"pathNames"},{"column": 7,"type":"externalUrl"},{"column": 8,"type":"thumbnailUrl"}]
nomer.cache.dir=
nomer.col.name_usage.reverse_sorted=false
nomer.col.name_usage.url=zip:https://download.catalogueoflife.org/col/latest_coldp.zip!/NameUsage.tsv
nomer.doi.cache.url=
nomer.doi.min.match.score=100
nomer.eol.taxon=gz:https://zenodo.org/record/3834881/files/taxon.tab.gz!/taxon.tab
nomer.gbif.ids=gz:https://zenodo.org/record/6707049/files/gbif-backbone-by-id.tsv.gz!/gbif-backbone-by-id.tsv
nomer.gbif.names=gz:https://zenodo.org/record/6707049/files/gbif-backbone-by-name.tsv.gz!/gbif-backbone-by-name.tsv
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
nomer.preston.remotes=https://zenodo.org/record/7065661/files
nomer.preston.version=hash://sha256/f4e2b9806440d0605f60b81feb9782655291aac2d000c74e4e8fdeb937e29b1d
nomer.schema.input=[{"column": 2,"type":"name"}]
nomer.schema.output=[{"column":0,"type":"externalId"},{"column": 1,"type":"name"}]
nomer.taxon.name.correction.url=https://github.com/globalbioticinteractions/globi-taxon-names/raw/main/taxon-name-mapping.csv
nomer.taxon.name.stopword.url=https://github.com/globalbioticinteractions/globi-taxon-names/raw/main/non-taxon-words.txt
nomer.taxon.rank.cache.url=
nomer.taxon.rank.map.url=
nomer.term.cache.url=https://zenodo.org/record/6394935/files/taxonCache.tsv.gz
nomer.term.map.maxLinksPerTerm=125
nomer.term.map.url=https://zenodo.org/record/6394935/files/taxonMap.tsv.gz
nomer.wfo.classification.url=zip:http://104.198.143.165/files/WFO_Backbone/_WFOCompleteBackbone/WFO_Backbone.zip!/classification.txt
```

### Mapping resolved taxon names to interaction records

The mapping of taxon names resolved by `nomer` (`names-index-uniq.tsv`) were mapped to the interaction records (`sourceTaxonName` and `targetTaxonName`) using the `globi` matcher provided by `nomer` with a custom `taxonMap` and `taxonCache` data.
 
First we generate the `taxonMap.tsv.gz` file where the `providedTaxonName` is the original names as it appears in the `interactions.tsv` file (also first column in `names-index-uniq.tsv`) and `resolvedTaxonId` and `resolvedTaxonName` are the taxon identifier and name, respectively, as they are found by any of the previous matchers:

```bash
echo -e "providedTaxonId\tprovidedTaxonName\tresolvedTaxonId\tresolvedTaxonName" > taxonMap.tsv
at names-index-uniq.tsv | sort -T ../tmp/ -k1,1 -k6,6 | awk -F$'\t' '!a[$1,$6]++' | cut -f1,5,6 | awk -F$'\t' '{print "\t"$1"\t"$2"\t"$3}' >> taxonMap.tsv
gzip taxonMap.tsv
````

Then we created the `taxonCache.tsv.gz` with details of each name in the `taxonMap.tsv.gz` file:
```bash
echo -e "id\tname\trank\tcommonNames\tpath\tpathIds\tpathNames\texternalUrl\tthumbnailUrl" > taxonCache.tsv
cat names-index-uniq.tsv |  cut -f5-13 >> taxonCache.tsv
gzip taxonCache.tsv.gz
```

The `taxonCache.tsv.gz` and `taxonMap.tsv.gz` was used with `globi` matcher by editing the `nomer.properties` as follow:
```properties
...
nomer.term.cache.url=file:///taxonCache.tsv.gz
nomer.term.map.url=file:///taxonMap.tsv.gz
...
```

Now `nomer` will use the provided mapping with `globi` matcher. We executed `nomer` twice with `globi` matcher, since we have two columns with taxon names in the `interactions.tsv` file (the `sourceTaxonName` and `targetTaxonName`). So we changed the option `nomer.schema.input` in the  `nomer.properties` in each execution:

**`sourceTaxonName`:** `nomer.input.schema=[{"column": 7,"type":"name"}]`
```bash
cat interactions.tsv.bz2 | bunzip | nomer append globi -p nomer.properties > interactions-source-taxon.tsv
```

**`targetTaxonName`:** `nomer.input.schema=[{"column": 26,"type":"name"}]`
```bash
cat interactions-source-taxon.tsv | nomer append globi -p nomer.properties > interactions-taxon.tsv
bzip2 interactions-taxon.tsv
```

## Results

### Summary

**Initial number of names:** 1,113,666
```bash
cat names.tsv | wc -l
1113666
```

**Number of names matched by `gnfinder`:** 709,878
```bash
cat names-gnfinder.tsv | wc -l
709878
```

**Number of matches in `names-index.tsv`:** 876,302
```bash
cat names-index.tsv | wc -l
876302
```

**Number of unique matches in `names-index-uniq.tsv`:** 592,384
```bash
cat names-index-uniq.tsv | wc -l
592384
```

**Number of unmatched names:** 113,829
```bash
cat names-nomer-none.tsv | wc -l
113829
```

### Matches by different Catalogues

Count total number of matches for each catalogue:
```bash
cat names-<catalogue>.tsv | grep -v NONE | cut -f1,3 | sort | uniq | wc -l
```
where *<catalogue>* is one of the catalogues: `gbif`, `col`, `itis`, `ncbi`, `wfo`, `indxfungorum`, `ott`.

- **GBIF**: 554,821
- **Catalogue of Life (CoL)**: 521,266
- **Integrated Taxonomic Information System (ITIS)**: 381,076
- **National Center for Biotechnology Information (NBCI)**: 458,122
- **World Floral Online (WFO)**: 314,113
- **Index Fungorum**: 92,455
- **Open Tree of Life (OTT)**: 486,188


### Mapping names to interaction records

- **Total number of interaction records:** 10,701,102
```bash
cat interactions.tsv.bz2 | bunzip | wc -l
10701102
```

- **Number of interactions with valid `sourceTaxonName` and `targetTaxonName`:** 14,923,858
```bash
cat interactions-taxon.tsv.bz2 | bunzip | egrep -v "\bNONE\b" | wc -l
14923858
```



