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

**QUERY_HASH**/**PROVENANCE HASH**: `hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233`

## Results

### Number of Records scanned

```
cat reviews.txt.bz2 | bunzip2 | grep scanned | cut -f6 | pv -l | grep -o -P "[0-9]+" | awk 'BEGIN {sum=0} {for (i = 1; i <= NF; i++) sum+=$i} END {print sum}'
574715196
```

### Number of *potential* interactions

```
cat reviews.txt.bz2 | bunzip2 | grep context | wc -l
8300191
```

### Number of recognized interactions
```
cat interactions.tsv.bz2 | bunzip2 | wc -l
5080837
```

### Summary 

Number of datasets (DwC-A) | 55,928 |
---| --- |
Number of Records scanned | **574,715,196** |
Number of potential interactions* | **8,300,191** |
Number of recognized interactions** | **5,080,837** |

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

```
https://en.wiktionary.org/wiki/support	3c0a64c9-79db-42aa-9e4c-0b7c08abbfc1	20505		9798472c-c2da-40b9-a636-cec2c61d4589	CMC		Hydrocharis morsus-ranae		Plantae | Magnoliophyta | Alismatales | Hydrocharitaceae | Hydrocharis | Hydrocharis morsus-ranae	kingdom | phylum | order | family | genus | species					http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Typha spp.									preservedSpecimen	2018-06-05T00:00:00Z	42.95673833	-85.61088667		Reeds Lake Trl, East Grand Rapids, MI, US		https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920605	https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920605	local	hash://sha256/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946 via hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233	file:///data/globi-gbif-latest/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946/./			0.10.13
https://en.wiktionary.org/wiki/support	3c0a64c9-79db-42aa-9e4c-0b7c08abbfc1	20505		9798472c-c2da-40b9-a636-cec2c61d4589	CMC		Hydrocharis morsus-ranae		Plantae | Magnoliophyta | Alismatales | Hydrocharitaceae | Hydrocharis | Hydrocharis morsus-ranae	kingdom | phylum | order | family | genus | species					http://purl.obolibrary.org/obo/RO_0002437	interactsWith							duckweed spp.									preservedSpecimen	2018-06-05T00:00:00Z	42.95673833	-85.61088667		Reeds Lake Trl, East Grand Rapids, MI, US		https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920605	https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920605	local	hash://sha256/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946 via hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233	file:///data/globi-gbif-latest/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946/./			0.10.13
https://en.wiktionary.org/wiki/support	31413af8-74ce-440b-bb0c-e2d50acdfee7	20506		9798472c-c2da-40b9-a636-cec2c61d4589	CMC		Nymphoides peltata			Plantae | Magnoliophyta | Asterales | Menyanthaceae | Nymphoides | Nymphoides peltata	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Lemna sp.									preservedSpecimen	2018-06-05T00:00:00Z	42.9574	-85.6063		Hodenphl Woods, East Grand Rapids, MI, US		https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920606	https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920606	local	hash://sha256/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946 via hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233	file:///data/globi-gbif-latest/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946/./			0.10.13
https://en.wiktionary.org/wiki/support	5890d19d-9198-46d5-9d5e-be2cf4d6424a	20507		9798472c-c2da-40b9-a636-cec2c61d4589	CMC		Nymphoides peltata			Plantae | Magnoliophyta | Asterales | Menyanthaceae | Nymphoides | Nymphoides peltata	kingdom | phylum | order | family | genus | species							http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Lemna sp.									preservedSpecimen	2018-06-05T00:00:00Z	42.9574	-85.6063		Hodenphl Woods, East Grand Rapids, MI, US		https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920607	https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920607	local	hash://sha256/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946 via hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233	file:///data/globi-gbif-latest/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946/./			0.10.13
https://en.wiktionary.org/wiki/support	b6bf7a68-adeb-4da4-bc61-99900d8c0df1	20508		9798472c-c2da-40b9-a636-cec2c61d4589	CMC		Hydrocharis morsus-ranae		Plantae | Magnoliophyta | Alismatales | Hydrocharitaceae | Hydrocharis | Hydrocharis morsus-ranae	kingdom | phylum | order | family | genus | species					http://purl.obolibrary.org/obo/RO_0002437	interactsWith							Typha spp.									preservedSpecimen	2018-06-09T00:00:00Z	42.57832167	-82.58013833		Voakes Rd, Clay, MI, US		https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920608	https://midwestherbaria.org/portal/collections/individual/index.php?occid=21920608	local	hash://sha256/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946 via hash://sha256/810b22c16e1a3911c6eecfca348758d3ffd5b29fc36990015cda6427bdde2233	file:///data/globi-gbif-latest/00a327772028c1e534ee4f70d15257057e16458cf6226b18fb91e4a2205fe946/./	0.10.13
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

The list of recognized interaction types used in this report can be found at [](). The list includes all **expressions** used by dataset authors to express any association between documented organisms, but many of them are not valid **interaction types**. Expressions in the list which don't have a respective mapping to the [`Relations Ontology`]() are ignored by `elton`, and thus, are not **valid** interactions.

### Interaction types of records with *potential interactions*

The *potential interactions* records contains many expressions for **interaction type** not recognized by `elton` or not valid interactions. The list of all "interaction types" (valid and invalid) can be found at [List of All Interaction Types](https://github.com/tdwg/interaction/blob/master/docs/resources/interaction_types_all.tsv).

### Interaction types of records with *recognized interactions*

Interaction type | Number of Records |
--- | --- |
adjacentTo | 93,448
eatenBy | 94
eats | 67
ectoparasiteOf | 4,399
hasHost | 389,325
hostOf | 38,883
interactsWith | 4,515,410
parasiteOf | 39,157
visits | 12
visitsFlowersOf | 42

## Interactions by Taxa

### Kingdom

We use `nomer` to find the **kingdom** of all `sourceTaxonName` in the *recognized interactions* records:

```
cat interactions.tsv.bz2 | bunzip2 | cut -f8 | awk '{print "\t"$0}' | nomer replace ncbi-taxon -p nomer.properties | sort | uniq -c
```

The `nomer.properties` file includes all default settings (`nomer properties`) and we only changed the follow line to:
```
nomer.schema.output=[{"column":0,"type":"path.kingdom.id"},{"column": 1,"type":"path.kingdom.name"}]
```

#### NCBI taxonomy 

Kingdom | Count | \% |
--- | --- | --- |
Viridiplantae | 2,426,455 | 47.76% |
Metazoa | 307,297 | 6.05% |
Fungi | 35,429 | 0.70% |
Not found | 2,311,656 | 45.50% |
**TOTAL** | 5,080,837 | 100% |

#### Globi Taxon Cache

Kingdom | Count | \% |
--- | --- | --- |
Animalia | 628,490 | 12.37%
Archaeplastida | 4,624 | 0.09%
Bacteria | 220 | 0.00%
Biota | 194| 0.00%
Chromista | 2,662 | 0.05%
Fungi | 56,062 | 1.10%
Hepaticae| 18| 0.00%
Metazoa | 8,042 | 0.16%
Orthornavirae| 301 | 0.01%
Pararnavirae | 1 | 0.00%
Plantae | 2,852,619 | 56.14%
Protista | 679 | 0.01%
Protozoa | 303 | 0.01%
Shotokuvirae | 12 | 0.00%
Viridiplantae | 95,533 | 1.88%
Not found | 1,431,077 | 28.17%
**TOTAL** | **5,080,837** | **100.00%**