# Searching for Interactions in GBIF/iDigBio Darwin Core Archives

## Setting up environment

Instructions at: [Home](/globalbioticinteractions/prestonocene/wiki)

## Methods


### Creating a local copy of DwC-A's in GBIF/iDigBio

The `preston-dwca-interactions.sh` script is used to find and download DwC-A from `https://deeplinker.bio` using `preston` and create a cache in `$CACHE_DIR` (*cache directory*). For each of the DwC-A found, `elton` is used to create a local cache of biotic interactions. The `preston-dwca-interactions.sh` script executes:

`elton updade -c $ELTON_CACHE_DIR --registry local $namespace` 

where

`$ELTON_CACHE_DIR` is the the location of `elton`s cache directory (`$CACHE_DIR/datasets`)
`$namespace` is the SHA256 hash of the DwC-A processed by `elton` without the prefix `hash://sha256/` (e.g. `fffd20f4c830a929ea433bee44e582c751a7c1c829076d9cb5594357c1c59c97`)

- **Script execution**: `preston-dwca-interactons.sh` script passing the absolute path (full path) of `preston` *cache directory* (data-dir, e.g biodata):
```bash 
./preston-dwca-interactons.sh -c /path/to/preston/data-dir -r
```

The `-r` flag (`remote`) will instruct the script to use a remote `preston` cache as data directory at [https://deeplinker.bio](https://deeplinker.bio). 

Remove the `-r` flag to use the local copy of `preston` biodiversity dataset graph located at the provided *cache directory*.

The script outputs the hashed version of the biodiversity dataset being used to search for DwC-Archives:
**QUERY_HASH**/**PROVENANCE HASH**: `hash://sha256/7cd305e9d275763c96e7685847460fcc381b5c97c1460c00441f663c1788800f`

The script will download from the remote dataset graph all DwC-A found if `-r` flag is set, or it will use the local copy in the *cache directory*. 

**Note: if you do not have a local copy of the dataset graph you need to run the script for the first time using the `-r` flag.**
The subsequent executions of the script without the `-r` flag will use the local copy (already filtered with only datasets formatted as DwC-Archives). 


### Identification of unsupported interactions types and mapping to Relation Ontology

For each interaction record found `elton` tries to map the interaction type specified in the record to a term in the [Relations Ontology, RO](https://oborel.github.io). However, the interaction types found in the records by present different labels from RO (e.g. non-English labels, spellings, synonyms), and the record is marked as *unsupported interaction type* and it is not indexed by `elton`. To maximize the number of interaction indexed we built a list of *unsupported interaction types* and use that list to create a mapping between *unsupported interaction types* to terms in RO. The interactions types mapping can be used to correct indexing the interaction previous marked as unsupported.

The *unsupported interaction types* was obtained by executing:

```bash
elton interactions -c $ELTON_CACHE_DIR 
elton reviews -c $ELTON_CACHE_DIR | grep "unsupported interaction type | cut -f6 | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr > unsupported_interactions_types.csv
```


`elton` uses [Relations Ontology, RO](https://oborel.github.io) to map the interaction types found in the records to ontology terms.
Since we did not know at the first time all the **interaction types** in the dataset. The first execution was to obtain a list of all **unsupported interaction types** found by `elton` (using remote source). The completed list of all **unsupported interaction types** can be found [here](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv). Then we create a mapping between the unsupported interaction types to terms in the [Relations Ontology, RO](https://oborel.github.io) (recognized by `elton`). The [`interaction_types_mapping.csv`](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv) was used in the second execution of the script (using local copy, offline), since `elton` will use that file for mapping the previous **unsupported interaction types** to the mapped terms in RO.

The list of **unsupported interaction types** was created as follow:
```bash
elton interactions -c $ELTON_CACHE_DIR 
elton review -c $ELTON_CACHE_DIR | grep "unsupported interaction type | cut -f6 | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr
```

### Listing interactions and reviews

```bash
elton interactions -c $ELTON_CACHE_DIR | gzip > interactions.tsv.gz
elton review -c $ELTON_CACHE_DIR | gzip > reviews.tsv.gz
```

### Results

- **QUERY HASH:**`hash://sha256/7cd305e9d275763c96e7685847460fcc381b5c97c1460c00441f663c1788800f`

- **Number of DwC-A:** 65,565
```bash
cat dwca-versions.txt | wc -l
66565
```

- **Number of records scanned:** 669,521,504
```bash
cat reviews.txt.bz2 | bunzip2 | grep scanned | cut -f6 | pv -l | grep -o -P "[0-9]+" | awk 'BEGIN {sum=0} {for (i = 1; i <= NF; i++) sum+=$i} END {print sum}'
669521504
```

- **Number of *potential* interactions found:** 10,701,102
```bash
cat interactions.tsv.bz2 | bunzip2 | wc -l
10701102
```
***Potential* interactions**: are the records which `elton` was able to identify a `sourceTaxonName`, `targetTaxonName` and the `interactionTypeName`. However, the names found are not necessary taxon names or valid taxon names.


- **Number of records with unsupported interaction types**: 4,205,090
```bash
cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | wc -l
4205090
```

- **Top 20 unsupported interaction types**:
`cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr | head -20`
```tsv

```

A complete list of *unsupported interaction types* and the mapping to Relations Ontology can be found at [Interaction Types Mapping](https://github.com/globalbioticinteractions/prestonocene/blob/main/interaction_types_mapping.csv).


#### Summary 

Number of datasets (DwC-A) | 65,565 |
---| --- |
Number of Records scanned | **713,640,623** |
Number of potential interactions** | **10,701,102** |
Number of records with unsupported interaction types | 4,205,090 |
 
#### DwC Terms and Interactions

The are many different ways to document **biological interactions** using DwC. `elton` is capable to recognize many of them, but considering the flexibility of DwC standard it may be unpractical to handle all the possibilities. Thus, biological interactions could be documented in many different ways not recognized by `elton`, specially when expressed in *natural language* using terms such `occurrenceRemarks`.

The total number of records with *potential interactions* per DwC term/class is show bellow (it list only terms/classes indexed by `elton`).

```bash
cat reviews.txt.bz2 | bunzip2 | grep "biotic interaction found" |  cut -f15 | jq -r '.context.resourceTypes' | sort | uniq -c | sort -nr
9692684 http://rs.tdwg.org/dwc/terms/associatedTaxa | http://rs.tdwg.org/dwc/terms/Occurrence
 342788 http://rs.tdwg.org/dwc/terms/Occurrence | http://purl.org/NET/aec/associatedTaxa
 253895 http://rs.tdwg.org/dwc/terms/habitat | http://rs.tdwg.org/dwc/terms/Occurrence
 156144 http://rs.tdwg.org/dwc/terms/associatedOccurrences | http://rs.tdwg.org/dwc/terms/Occurrence
 154925 http://rs.tdwg.org/dwc/terms/dynamicProperties | http://rs.tdwg.org/dwc/terms/Occurrence
  58356 http://rs.tdwg.org/dwc/terms/occurrenceRemarks | http://rs.tdwg.org/dwc/terms/Occurrence
  36734 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Occurrence
   4074 http://rs.gbif.org/terms/1.0/Reference
    677 http://rs.tdwg.org/dwc/terms/ResourceRelationship | http://rs.tdwg.org/dwc/terms/Taxon
    373 http://rs.tdwg.org/dwc/terms/Taxon
     12 null
```

#### Interaction Types

- **Interaction types of records with *potential interactions***

The *potential interactions* records contains only **interaction types** recognized by `elton`. However, the `sourceTaxonName` and `targetTaxonName` may not be valid taxon names. 

`cat interactions.tsv.bz2 | bunzip2 | cut -f20 | sort | uniq -c | sort -nr`

```
7759046 interactsWith
1300907 coOccursWith
 710848 hasHost
 601609 epiphyteOf
 143361 hostOf
  52058 killedBy
  50584 parasiteOf
  36706 ectoparasiteOf
  16008 symbiontOf
  13775 visitsFlowersOf
   9288 hasParasite
   3072 createsHabitatFor
   2146 mutualistOf
    442 preyedUponBy
    437 preysOn
    349 eats
    236 visits
     96 eatenBy
     31 parasitoidOf
     30 pathogenOf
     30 acquiresNutrientsFrom
     18 visitedBy
     16 hyperparasiteOf
      8 pollinatedBy
      1 pollinates
```

## Next step

[Building the Taxon Map](https://github.com/globalbioticinteractions/prestonocene/wiki/Building-the-Taxon-Map) 