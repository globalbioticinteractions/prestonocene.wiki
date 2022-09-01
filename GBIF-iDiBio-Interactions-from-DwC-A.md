# Searching for Interactions in GBIF/iDigBio Darwin Core Archives

- [Taxonomic report](https://github.com/globalbioticinteractions/prestonocene/wiki/Taxonomic-Analysis-of-Interaction-Records)

## System specification

Property | Value |
--- | --- |
#CPU's | ~`16`~`8` |
RAM | ~`30G`~`8G` |
OS | `Ubuntu 20.04 LTS` |
STORAGE | ~`0.5T`(SSD)~`1.5T`(HD) |
Elton version | ~`0.10.13`~`0.12.4` |
Preston version | ~`0.2.5`~`0.3.6` |
Nomer version | ~`0.1.27`~`0.2.11` |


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
