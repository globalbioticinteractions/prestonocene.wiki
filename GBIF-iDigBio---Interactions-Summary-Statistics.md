# Searching for Interactions in GBIF/iDigBio Darwin Core Archives

## System specification

Property | Value |
--- | --- |
#CPU's | `16` |
RAM | `30G` |
OS | `Ubuntu 20.04.02 LTS` |
SSD | `0.5T` |
Elton version | `0.10.13` |
Preston version | `0.2.5` |
Nomer version | `0.1.27` |


## Steps to reproduce

The results presented here can be reproduced by the following steps:

- Clone the repository [https://github.com/zedomel/globi-dwca-index](https://github.com/zedomel/globi-dwca-index):
```
git clone https://github.com/zedomel/globi-dwca-index
```
- Download and install [`preston`](https://github.com/bio-guoda/preston)
- Download and install [`elton`](https://github.com/globalbioticinteractions/elton)
- Execute `preston-dwca-interactons.sh` script (optionally the `OUTPUT_DIR` can be specified):
```
bash preston-dwca-interactons.sh <output_dir>
```

The script will use the latest version of the **biodiversity dataset graph** at [https://deeplinker.bio](https://deeplinker.bio). 

**QUERY_HASH**/**PROVENANCE HASH**: `hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03`

## Results

### Number of Records scanned

```
cat reviews.txt.bz2 | bunzip2 | grep scanned | cut -f6 | pv -l | grep -o -P "[0-9]+" | awk 'BEGIN {sum=0} {for (i = 1; i <= NF; i++) sum+=$i} END {print sum}'
767780455
```

### Number of *potential* interactions

```
cat reviews.txt.bz2 | bunzip2 | grep context | wc -l
30167984
```

### Number of recognized interactions
```
cat interactions.tsv.bz2 | bunzip2 | wc -l
15248478
```

### Summary 

Number of datasets (DwC-A) | 58,504 |
---| --- |
Number of Records scanned | **574,715,196** |
Number of potential interactions* | **30,167,984** |
Number of recognized interactions** | **15,248,478** |

\* *Total of potential interactions*: includes all DwC-A records which has **non-empty** values for any term indexed by `elton`. 
 
** *Total of recognized interactions*: includes all DwC-A records which has **valid** values for any term indexed by `elton`. A record is valid if it contains a recognized **interaction type** (see [interaction types mappings]() for a list of recognized interaction types) and non-empty names for the `sourceTaxon` and `targetTaxon` (even if it is not a valid taxon name).

#### Unsupported *interaction types*

Top 20 *unsupported interaction types*:

`cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr | head -20`

```
 535118 sameAs
 475992 has background sounds
 115755 on same slab
  84141 has host
  34233 Host of
  31829 on same slide
  23462 Encontrado sobre
  19504 original label stored with this specimen
  14359 symbiont of
   9526 Associated Plant
   7915 from same original lot
   6477 Canis latrans (Canidae)
   6347 foraging on
   6338 Associated species
   6011 cloned from record
   4364 Co-occurring
   3762 Visits flowers of
   3734 Parasite
   3552 Associates
   3270 Fauna associated with
```

A complete list of *unsupported interaction types* can be found at [Unsupported Interaction Types](https://github.com/globalbioticinteractions/prestonocene/blob/3ea867597953ec5f1c01c42ba5765b1320e11794/unsupported_interaction_types.tsv).

\* *The unsupported interaction types can be mapped to **supported types** (types in Relation Ontology) and then providing a `interaction_types_mappings.csv` to `elton`.*

#### Examples of *recognized interactions*:


`cat interactions.tsv.bz2 | bunzip2 | head -n 5`:

```tsv
https://en.wiktionary.org/wiki/support	PUJ:MPUJ_PECES:9671	MPUJ:9671	MPUJ-PECES	RNC:012	Pontificia Universidad Javeriana (PUJ)		Creagrutus calai	Animalia | Chordata | Actinopteri | Characiformes | Characidae | Creagrutus | Creagrutus calai	kingdom | phylum | class | order | family | genus | species			http://purl.obolibrary.org/obo/RO_0002627	killedBy							vehicle								PreservedSpecimen	2014-01-23T00:00:00Z	2.47	-73.74		ICT 06. Caño Canoas			PUJ:MPUJ_PECES:9671	local	hash://sha256/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196 via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///data/globi-gbif-latest/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196/./			0.12.3
https://en.wiktionary.org/wiki/support	PUJ:MPUJ_PECES:4906	MPUJ:4906	MPUJ-PECES	RNC:012	Pontificia Universidad Javeriana (PUJ)		Prochilodus magdalenae			Animalia | Chordata | Actinopteri | Characiformes | Prochilodontidae | Prochilodus | Prochilodus magdalenae	kingdom | phylum | class | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002627	killedBy						vehicle												PreservedSpecimen	2009-10-27T00:00:00Z	5.39	-74.77		Vereda el Gigante, Finca la Española, río Purnio			PUJ:MPUJ_PECES:4906	local	hash://sha256/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196 via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///data/globi-gbif-latest/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196/./			0.12.3
https://en.wiktionary.org/wiki/support	PUJ:MPUJ_PECES:4905	MPUJ:4905	MPUJ-PECES	RNC:012	Pontificia Universidad Javeriana (PUJ)		Hoplias malabaricusAnimalia | Chordata | Actinopteri | Characiformes | Erythrinidae | Hoplias | Hoplias malabaricus	kingdom | phylum | class | order | family | genus | species			http://purl.obolibrary.org/obo/RO_0002627	killedBy							vehicle								PreservedSpecimen	2009-10-27T00:00:00Z	5.39	-74.77		Vereda el Gigante, Finca la Española, río Purnio			PUJ:MPUJ_PECES:4905	local	hash://sha256/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196 via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///data/globi-gbif-latest/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196/./			0.12.3
https://en.wiktionary.org/wiki/support	PUJ:MPUJ_PECES:4904	MPUJ:4904	MPUJ-PECES	RNC:012	Pontificia Universidad Javeriana (PUJ)		Megaleporinus muyscorum			Animalia | Chordata | Actinopteri | Characiformes | Anostomidae | Megaleporinus | Megaleporinus muyscorum	kingdom | phylum | class | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002627	killedBy						vehicle												PreservedSpecimen	2009-10-27T00:00:00Z	5.39	-74.77		Vereda el Gigante, Finca la Española, río Purnio			PUJ:MPUJ_PECES:4904	local	hash://sha256/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196 via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///data/globi-gbif-latest/0022ef1d694d7f0ccb1317b88b4a31684210a464cd6ad4ccee3bc95cbf597196/./			0.12.3
https://en.wiktionary.org/wiki/support	4869405	ESA118306	ESA		ESA		Maranta protracta			Marantaceae | Maranta | Maranta protracta	family | genus | species							http://purl.obolibrary.org/obo/RO_0002627	killedBy				vehicle												PreservedSpecimen	0017-01-01T00:00:00Z					4869405	local	hash://sha256/001c1c0077ed7d7bba9a789dbc76ce058b26e5cd8818439cebdc9f34a4e1f58e via hash://sha256/15edbac974fb77347e07cda76358f7f662dd800bfc5b3e476fc66ecdc6203d03	file:///data/globi-gbif-latest/001c1c0077ed7d7bba9a789dbc76ce058b26e5cd8818439cebdc9f34a4e1f58e/./			0.12.3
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

`cat interactions.tsv.bz2 | bunzip2 | cut -f20 | sort | uniq -c | sort -nr``

```
4515410 interactsWith
 389325 hasHost
  93448 adjacentTo
  39157 parasiteOf
  38883 hostOf
   4399 ectoparasiteOf
     94 eatenBy
     67 eats
     42 visitsFlowersOf
     12 visits
```
## Interactions by Taxa

### Resolving taxonomic names for `sourceTaxaName` and `targetTaxaName`

Creating a file with all taxonomic names matched by `nomer` and using `col` (Catalogue of Life) matcher in *recognized interactions*.

`cat interactions.tsv.bz2 | nomer append col -p nomer-source.properties | nomer append col -p nomer-target.properties > interactions-taxa.tsv`

`nomer-source.properties`:
```properties
...
nomer.schema.input=[{"column":8,"type":"name"}]
...
```

`nomer-target.properties`:
```properties
...
nomer.schema.input=[{"column":27,"type":"name"}]
...
```

### Summary

- Total number of records in `interactions-taxa.tsv`: **17,767,670**
- Total number of records with both (source and target) name matched against CoL: ** **
- Total number of records missing source name in CoL: **7,606,289**
- Total number of records missing target name in CoL: ** **


### Kingdom

We use `nomer` to find the **kingdom** of all `sourceTaxonName` and `targetTaxonName` in the *recognized interactions* records:

`cat interactions_taxa.json.bz2 | bunzip2 | jq -r '.kingdom.name' | sort | uniq -c | sort -nr`

```
5450716 Plantae
 798094 Animalia
  59497 Fungi
   3854 Chromista
   1410 
    694 Protista
    424 Bacteria
    329 Protozoa
    224 Biota
     27 Hepaticae
```

### Unrecognized taxon names

`cat interactions_taxa.json.bz2 | bunzip2 | jq -r 'select(.path == null) | .norank.none.name' | sort | uniq -c | sort -nr`

[List of unrecognized taxon names](https://github.com/globalbioticinteractions/prestonocene/blob/b3d782d48e8fd6c60c1dc93015593bcf4297e71c/unrecognized_taxon_names.tsv)

### TODO's

- Resolve URI's in `associatedOccurrecens` to get taxonomic data
- Normalize taxonomic names (synonyms, miss spelling, fuzzy matches)
- Re-run `elton` with the `interaction_types.tsv` file (*unsupported interaction types* mapped to RO)
