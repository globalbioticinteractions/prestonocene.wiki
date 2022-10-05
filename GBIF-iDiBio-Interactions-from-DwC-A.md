# Searching for Interactions in GBIF/iDigBio Darwin Core Archives

- [Taxonomic report](https://github.com/globalbioticinteractions/prestonocene/wiki/Taxonomic-Analysis-of-Interaction-Records)

## System specification

Property | Value |
--- | --- |
#CPU's | `80` |
RAM | ~`60G` |
OS | `Ubuntu 20.04.05 LTS (focal)` |
STORAGE | `96T`(HD) |
Java (jre) | `openjdk 1.8.0_342` | 
Elton version | `0.12.4` |
Preston version | `0.4.5` |
Nomer version | `0.2.13` |


## Setting up environment

- Install Java JRE:
`sudo apt install openjdk-8-jre`

- Clone the repository [https://github.com/zedomel/globi-dwca-index](https://github.com/zedomel/globi-dwca-index) which contains the main script:
`git clone https://github.com/zedomel/globi-dwca-index`

- Download and install [`preston`](https://github.com/bio-guoda/preston):
```bash
sudo sh -c '(curl -L https://github.com/bio-guoda/preston/releases/download/0.4.5/preston.jar) > /usr/local/bin/preston && chmod +x /usr/local/bin/preston && preston config-manpage' && preston version
```

- Download and install [`elton`](https://github.com/globalbioticinteractions/elton):
```bash
sudo sh -c '(echo "#!/usr/bin/env sh" && curl -L https://github.com/globalbioticinteractions/elton/releases/download/0.12.4/elton.jar) > /usr/local/bin/elton && chmod +x /usr/local/bin/elton' && elton version
```

- Download and install [`nomer`](https://github.com/globalbioticinteractions/nomer):
```bash
sudo sh -c '(curl -L https://github.com/globalbioticinteractions/nomer/releases/download/0.3.0/nomer.jar) > /usr/local/bin/nomer && chmod +x /usr/local/bin/nomer && nomer install-manpage && nomer clean && nomer version'
```

## Methods

### Processing DwC-Archives with `preston` and `elton`


- Execute the `preston-dwca-interactons.sh` script passing the absolute path (full path) of `preston` *cache directory* (data-dir, e.g biodata):
```
bash preston-dwca-interactons.sh -c /path/to/preston/data-dir -r
```

The `-r` flag (`remote`) will instruct the script to use a remote `preston` cache as data directory at [https://deeplinker.bio](https://deeplinker.bio). 

Remove the `-r` flag to use the local copy of `preston` biodiversity dataset graph located at the provided *cache directory*.

The script outputs the hashed version of the biodiversity dataset being used to search for DwC-Archives:
**QUERY_HASH**/**PROVENANCE HASH**: `hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03`

The script will download from the remote dataset graph all DwC-A found if `-r` flag is set, or it will use the local copy in the *cache directory*. **Note: if you do not have a local copy of the dataset graph you need to run the script for the first time using the `-r` flag.** The subsequent executions of the script without the `-r` flag will use the local copy (already filtered with only datasets formatted as DwC-Archives). 
For all the DwC-A found, `elton` is used to extract the biotic interactions in the dataset.

Since we did not know at the first time all the **interaction types** in the dataset, we executed the script two times. The first execution was to obtain a list of all **unsupported interaction type**'s found by `elton`. The completed list of all **unsupported interaction types** can be found [here](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv). Then we create a mapping between the unsupported interaction types to terms in the [Relations Ontology, RO](https://oborel.github.io) (recognized by `elton`). The [`interaction_types_mapping.csv`](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv) was used in the second execution of the script, since `elton` will use that file for mapping the previous **unsupported interaction types** to the mapped terms in RO.

The script produces two files as output:
- `interactions.tsv`: contain all biotic interaction found by `elton`
- `reviews.txt`: the review report generate by `elton` (logging)

The list of **unsupported interaction types** was created as follow:
```bash
cat reviews.txt | grep "unsupported interaction type | cut -f6 | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr
```

### Resolving and normalizing taxonomic names using `nomer`

#### Cleaning up taxon names

Before using `nomer` to resolve taxonomic names in the interaction records we produced a list of all taxon names in the interaction records. We removed special characters in the names (non-ascii characters), as well as, whitespaces at the beginning and ending of the names. We also converted uppercase name (e.g. `ZIZANIOPSIS MILIACEA`) to capitalized names, since `gnfinder` used to identify taxon names in the interactions records is sensitive to upper and lower case strings.

```bash
cat interactions.tsv | cut --output-delimiter=$'\n' -f8,27 | sort | uniq > names.tsv
cat names.tsv | sed 's/[^a-zA-Z[:space:]\.-]//g' | sed 's/^[[:space:]]+//g' | sed 's/[[:space:]]+$//g'| 's/^\([A-Z]\+[[:space:]]*[A-Z]*\)$/\L\1/g' | sed -e 's/\b\(.*\)/\u\1/g' | paste names.tsv - > names-cleaned.tsv
```

#### Finding taxon names in strings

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

#### Resolving taxon names using `nomer`

`Nomer` can be used several taxonomic names sources (catalogues) for matching names. The matchers can be divided in *online* and *offline* matchers. Online matchers try to match names against online catalogues API's (e.g. GlobalNames, GBIF API), while offline matchers use a dump file (first download from a source) of a catalogue (e.g. GBIF Backbone dump).

We use only offline matchers, since it simplifies the process to reproduce the results presented here, and these matchers are much faster compared to online matchers.

All the offline matchers available in `nomer` was used to resolve and normalize taxonomic names. We executed `nomer` for all offline matchers passing the list of scientific names produced in the previous step (`names-gnfinder.tsv`). It allows us to compare the completeness of each catalogue. However, the final dataset contained all interactions with names (source and target) resolved by `nomer` was produced by executing `nomer` sequentially with the output of a previous execution as input of the next execution. Before every execution we filtered out the taxonomic names resolved and used as input only those records with unmatched names. The order of matchers used was:  GBIF->CoL->ITIS->NCBI->OTT->DiscoverLife->World Flora Online->IndexFungorum->BatNames->Plazi.

Resolving names using each offline matcher individually:
```bash
cat names-gnfinder.tsv | nomer append gbif -p nomer.properties > names-gbif.tsv
cat names-gnfinder.tsv | nomer append col -p nomer.properties > names-col.tsv
cat names-gnfinder.tsv | nomer append itis -p nomer.properties > names-itis.tsv
cat names-gnfinder.tsv | nomer append ncbi -p nomer.properties > names-ncbi.tsv
cat names-gnfinder.tsv | nomer append ott -p nomer.properties > names-ott.tsv
cat names-gnfinder.tsv | nomer append discoverlife -p nomer.properties > names-dl.tsv
cat names-gnfinder.tsv | nomer append wfo -p nomer.properties > names-wfo.tsv
cat names-gnfinder.tsv | nomer append indexfungorum -p nomer.properties > names-indexfungorum.tsv
cat names-gnfinder.tsv | nomer append batnames -p nomer.properties > names-batnames.tsv
cat names-gnfinder.tsv | nomer append plazi -p nomer.properties > names-plazi.tsv
```

Sequentially resolving names using offline matchers:
```bash
cat names-gnfinder.tsv | nomer append gbif -p nomer.properties | tee names-nomer.tsv |\
grep "NONE" | nomer append col -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append itis -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append ncbi -p nomer.properties | tee -a names-nomer.tsv |\  
grep "NONE" | nomer append ott -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append discoverlife -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append wfo -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append indexfungorum -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append batnames -p nomer.properties | tee -a names-nomer.tsv |\ 
grep "NONE" | nomer append plazi -p nomer.properties | tee -a names-nomer.tsv
````
 Then we filtered out the names not matched by `nomer` from the `names-nomer.tsv` file producing an index of valid/resolved taxonomic names:
```bash
grep -v "NONE" names-nomer.tsv > names-index.tsv
```

The command `nomer append` can produce multiple results for a single input name and then all matches were stored in the `names-index.tsv`.

In all `nomer` exuction above we used the `nomer.properties` as follow:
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

The mapping of taxon names resolved by `nomer` (`names-index.tsv`) were mapped to the interaction records (`sourceTaxoName` and `targetTaxonName`) using a special matcher provided by `nomer`, the `translate-names` which *translates incoming names using a two column csv file specified by property [nomer.taxon.name.correction.url]*. 
Using the first and third  `index-names.tsv`


### 

## Results

### Number of Records scanned

```
cat reviews.txt.bz2 | bunzip2 | grep scanned | cut -f6 | pv -l | grep -o -P "[0-9]+" | awk 'BEGIN {sum=0} {for (i = 1; i <= NF; i++) sum+=$i} END {print sum}'
713640623
```

### Number of *potential* interactions

```
cat reviews.txt.bz2 | bunzip2 | grep context | wc -l
108781392
```

### Number of recognized interactions
```
cat interactions.tsv.bz2 | bunzip2 | wc -l
101446239
```

### Summary 

Number of datasets (DwC-A) | 58,504 |
---| --- |
Number of Records scanned | **713,640,623** |
Number of potential interactions* | **108,781,392** |
Number of recognized interactions** | **9,235,859** |

* *Total of potential interactions*: includes all DwC-A records which has **non-empty** values for any term indexed by `elton`. 
 
** *Total of recognized interactions*: includes all DwC-A records which has **valid** values for any term indexed by `elton`. A record is valid if it contains a recognized **interaction type** (see [interaction types mappings](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv) for a list of recognized interaction types) and non-empty names for the `sourceTaxon` and `targetTaxon` (even if it is not a valid taxon name).

#### Unsupported *interaction types*

Top 20 *unsupported interaction types*:

`cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr | head -20`
```
 520486 Common lichens
 357858 Lichens Collected
 266439 Common Lichens
 199963 Elemental analysis material
 198111 Other lichens
 159600 Locality String
 106134 Elemental Analysis Material
 104822 Herbarium collection
  87458 Other associated plants include
  85244 original label stored with this specimen
  81926 Host part
  80667 Collected from
  69118 uplands
  62475 moss over rock. Common Lichens
  59382 and Xylorhiza tortifolia. Annuals
  50920 Rozeira & Fontes 1950 (=Holco mollis-Betuletum celtibericae (Romero 1993
  45563 large Woodwardia fimbriata at small spring. Other vascular plants associated with the creek bottom or chaparral slopes include
  45080 Brickellia coulteri.  On east slope
  44100 Rusavskia elegans. Bark/wood/twigs
  43680 and Ivesia santolinoides. Wet meadow areas had
```

A complete list of *unsupported interaction types* and the mapping to Relations Ontology can be found at [Interaction Types Mapping](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv).

\* *The unsupported interaction types can be mapped to **supported types** (types in Relation Ontology) and then providing a `interaction_types_mappings.csv` to `elton`.*

#### Examples of *recognized interactions*:


`cat interactions.tsv.bz2 | bunzip2 | head -n5`:

```tsv
argumentTypeId	sourceOccurrenceId	sourceCatalogNumber	sourceCollectionCode	sourceCollectionId	sourceInstitutionCode	sourceTaxonId	sourceTaxonName	sourceTaxonRank	sourceTaxonPathIds	sourceTaxonPath	sourceTaxonPathNames	sourceBodyPartId	sourceBodyPartName	sourceLifeStageId	sourceLifeStageName	sourceSexId	sourceSexName	interactionTypeId	interactionTypeName	targetOccurrenceId	targetCatalogNumber	targetCollectionCode	targetCollectionId	targetInstitutionCode	targetTaxonId	targetTaxonName	targetTaxonRank	targetTaxonPathIds	targetTaxonPath	targetTaxonPathNames	targetBodyPartId	targetBodyPartName	targetLifeStageId	targetLifeStageName	targetSexId	targetSexName	basisOfRecordId	basisOfRecordName	http://rs.tdwg.org/dwc/terms/eventDate	decimalLatitude	decimalLongitude	localityId	localityName	referenceDoireferenceUrl	referenceCitation	namespace	citation	archiveURI	lastSeenAt	contentHash	eltonVersion
https://en.wiktionary.org/wiki/support			USON	b0f40a47-060e-44e0-a38b-2d9af2293648	UNISON		Amoreuxia palmatifida			Plantae | Magnoliophyta | Malvales | Bixaceae | Amoreuxia | Amoreuxia palmatifida	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Bursera fagaroides												PreservedSpecimen	2004-09-04T00:00:00Z	28.9849	-110.952		Cerro Agua Lurca		https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	local	Salim, J.A.; Poelen, J.; Seltmann, K. GBIF/iDiBio Interaction records	file:///dados1/jose/./		0.12.4
https://en.wiktionary.org/wiki/support			USON	b0f40a47-060e-44e0-a38b-2d9af2293648	UNISON		Amoreuxia palmatifida			Plantae | Magnoliophyta | Malvales | Bixaceae | Amoreuxia | Amoreuxia palmatifida	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Stenocereus thurberi												PreservedSpecimen	2004-09-04T00:00:00Z	28.9849	-110.952		Cerro Agua Lurca		https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	local	Salim, J.A.; Poelen, J.; Seltmann, K. GBIF/iDiBio Interaction records	file:///dados1/jose/./		0.12.4
https://en.wiktionary.org/wiki/support			USON	b0f40a47-060e-44e0-a38b-2d9af2293648	UNISON		Amoreuxia palmatifida			Plantae | Magnoliophyta | Malvales | Bixaceae | Amoreuxia | Amoreuxia palmatifida	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Lycium berlandieri												PreservedSpecimen	2004-09-04T00:00:00Z	28.9849	-110.952		Cerro Agua Lurca		https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	local	Salim, J.A.; Poelen, J.; Seltmann, K. GBIF/iDiBio Interaction records	file:///dados1/jose/./		0.12.4
https://en.wiktionary.org/wiki/support			USON	b0f40a47-060e-44e0-a38b-2d9af2293648	UNISON		Amoreuxia palmatifida			Plantae | Magnoliophyta | Malvales | Bixaceae | Amoreuxia | Amoreuxia palmatifida	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Acacia willardiana												PreservedSpecimen	2004-09-04T00:00:00Z	28.9849	-110.952		Cerro Agua Lurca		https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468https://herbanwmex.net/portal/collections/individual/index.php?occid=4925468	local	Salim, J.A.; Poelen, J.; Seltmann, K. GBIF/iDiBio Interaction records	file:///dados1/jose/./		0.12.4
```

## DwC Terms and Interactions

The are many different ways to document **biological interactions** using DwC. `elton` is capable to recognize many of them, but considering the flexibility of DwC standard it may be unpractical to handle all the possibilities. Thus, biological interactions could be documented in many different ways not recognized by `elton`, specially when expressed in *natural language* using terms such `occurrenceRemarks`.

### Total number of records with *potential interactions*

The total number of records with *potential interactions* per DwC term/class is show bellow (it list only terms/classes indexed by `elton`).

`cat reviews.txt.bz2 | bunzip2 | grep resourceType | cut -f15 | jq -r '.context.resourceTypes'  | cut -d "|" -f1 | sed 's/^ *//g' | sort | uniq -c | sort -nr`

```
6350347 http://rs.tdwg.org/dwc/terms/associatedTaxa 
1492374 http://rs.tdwg.org/dwc/terms/ResourceRelationship
 271383 http://rs.tdwg.org/dwc/terms/associatedOccurrences 
  92858 http://rs.tdwg.org/dwc/terms/occurrenceRemarks 
  87934 http://rs.tdwg.org/dwc/terms/ResourceRelationship 
   4091 http://rs.gbif.org/terms/1.0/Reference
   1151 http://rs.tdwg.org/dwc/terms/Taxon
     14 http://rs.tdwg.org/dwc/terms/dynamicProperties 
      1 http://rs.tdwg.org/dwc/terms/Occurrence
```

### Total number of records with *recognized interactions*

The total number of records with *recognized interactions* (ie. **valid interactions**) per DwC term/class is show bellow (it list only terms/classes indexed by `elton`).

`cat reviews.txt.bz2 | bunzip2 | grep "biotic interaction found" |  cut -f15 | jq -r '.context.resourceTypes' | sort | uniq -c | sort -nr`


```
4905348 http://rs.tdwg.org/dwc/terms/associatedTaxa | http://rs.tdwg.org/dwc/terms/Occurrence
  92856 http://rs.tdwg.org/dwc/terms/occurrenceRemarks | http://rs.tdwg.org/dwc/terms/Occurrence
  77464 http://rs.tdwg.org/dwc/terms/associatedOccurrences | http://rs.tdwg.org/dwc/terms/Occurrence
   4399 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Occurrence
    677 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Taxon
     63 http://rs.gbif.org/terms/1.0/Reference
     14 http://rs.tdwg.org/dwc/terms/dynamicProperties | http://rs.tdwg.org/dwc/terms/Occurrence
     12 null
      4 http://rs.tdwg.org/dwc/terms/Taxon
```


### Total number of records for *unsupported interaction types*

`cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | cut -f15 | jq -r '.context.resourceTypes' | sort | uniq -c | sort -nr`

```
948553 http://rs.tdwg.org/dwc/terms/associatedTaxa | http://rs.tdwg.org/dwc/terms/Occurrence
 497233 http://rs.tdwg.org/dwc/terms/ResourceRelationship
  41282 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Occurrence
  11279 http://rs.tdwg.org/dwc/terms/associatedOccurrences | http://rs.tdwg.org/dwc/terms/Occurrence
   4028 http://rs.gbif.org/terms/1.0/Reference
   1144 http://rs.tdwg.org/dwc/terms/Taxon
    288 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Taxon
     26 null
```

## Interaction Types

### Interaction types of records with *potential interactions*

The *potential interactions* records contains many expressions for **interaction type** not recognized by `elton` or not valid interactions. The list of all "interaction types" (valid and invalid) can be found at [List of All Interaction Types](https://github.com/globalbioticinteractions/prestonocene/blob/1d77e164b34de0d077846ec09fc4da02acb2edc8/all_interaction_types.tsv).

### Interaction types of records with *recognized interactions*

`cat interactions.tsv.bz2 | bunzip2 | cut -f20 | sort | uniq -c | sort -nr`

```
80265666 interactsWith
18935528 coOccursWith
1232742 hasHost
 795893 adjacentTo
 130612 hostOf
  32614 symbiontOf
  17225 hasParasite
  12665 parasiteOf
   7125 visitsFlowersOf
   6144 createsHabitatFor
   4377 ectoparasiteOf
   3416 epiphyteOf
   1726 preysOn
    251 eats
     61 hyperparasiteOf
     42 visits
     38 eatenBy
     36 visitedBy
     30 acquiresNutrientsFrom
     17 pathogenOf
     15 preyedUponBy
     15 parasitoidOf
```
