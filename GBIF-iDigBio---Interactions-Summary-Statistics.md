# Searching for Interactions in GBIF/iDigBio Darwin Core Archives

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

* *Total of potential interactions*: includes all DwC-A records which has **non-empty** values for any term indexed by `elton`. 
 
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

### List all names found in `interactions.tsv`:

```bash
cat interactions.tsv | cut --output-delimiter=$'\n' -f9,28 | sort | uniq -c | sort -nr > names.tsv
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

### Clean taxonomic names

Removing stop words and other common words from taxonomic names using `globi-correct` matcher in `nomer`:

`cat names.tsv | nomer append globi-correct -p nomer.properties > names-index.tsv`

**`names-index.tsv`**: is the index of original names to normalized names

```tsv
"	SAME_AS									
" Acourtia thurberi	SAME_AS		Acourtia thurberi							
" Fraxinus velutina	SAME_AS		Fraxinus velutina							
" Mandeville brachysiphon	SAME_AS		Mandeville brachysiphon							
" Nolina microcarpa	SAME_AS		Nolina microcarpa							
" Rhus aromatica	SAME_AS		Rhus aromatica							
" Sarcomphalus obtusifolius	SAME_AS		Sarcomphalus obtusifolius							
" Schizachyrium sp.	SAME_AS		Schizachyrium							
" a bacterial disease.	SAME_AS		bacterial disease		
```

### Find taxonomic names

[GNFinder](https://github.com/gnames/gnfinder) was used to find taxonomic names in the cleaned column (globi-correct output)
A docker container was created to provide access to GNFinder API at `localhost:8000/api/v0/find`

The follow script was used to find and expand the index of taxonomic names:

```bash
#!/bin/bash

findname() {
        IFS=$'\n'
	line="$(echo -e $1| sed -e 's/[[:space:]]*$//')"
#	line=${line%$'\n'}
	NAMES=$(echo $line | cut -f4 | xargs -0 -I {} -n 1  curl -s -X POST "http://localhost:8000/api/v0/find" -H  "accept: application/json" -H  "Content-Type: applicatio
n/json" -d '{"text":"{}"}' | jq -r 'try .names[].name catch ""')
	
	SOURCE=${NAMES:-$(echo $line | cut -f4)}

        for s in "${SOURCE[@]}"
        do
		echo -e "$line\t$s\n"
        done
}
export -f findname

cat "$@" | parallel -j4 -k findname
```

```bash
./gnfinder.sh names-index.tsv > names-index-expanded.tsv
mv names-index-expanded.tsv names-index.tsv
```

```tsv
SAME_AS	SAME_AS
"	SAME_AS	
" Acourtia thurberi	SAME_AS		Acourtia thurberi	Acourtia thurberi
" Fraxinus velutina	SAME_AS		Fraxinus velutina	Fraxinus velutina
" Mandeville brachysiphon	SAME_AS		Mandeville brachysiphon	Mandeville brachysiphon
" Nolina microcarpa	SAME_AS		Nolina microcarpa	Nolina microcarpa
" Rhus aromatica	SAME_AS		Rhus aromatica	Rhus aromatica
" Sarcomphalus obtusifolius	SAME_AS		Sarcomphalus obtusifolius	Sarcomphalus obtusifolius
" Schizachyrium sp.	SAME_AS		Schizachyrium	Schizachyrium
" a bacterial disease.	SAME_AS		bacterial disease	bacterial disease
```

### Using GNMatcher for fuzzy match taxa

[GNMatcher](https://github.com/gnames/gnmatcher) allows to fuzzy match of taxonomic names. All the names found in previous were used in GNMatcher to find misspelling taxa name.

A local installation of GNMatcher was used (docker container) using a [dump of GN database] (http://opendata.globalnames.org/dumps/gnames-latest.tar.gz).

GNMatcher can return more than one result per input. In the case the result with smaller `editDistance` was selected.

```bash
cat names-index.tsv | cut -f4 | sed 's/^\s*$/NONE/' | sed -e:n -e$\bo -e'N;s/\n/&/1000;to' -ebn -e:o -e'y/\n/,/' | sed 's/,/","/g' | xargs -n1 -d'\n' -i curl -s -X POST localhost:8080/api/v0/matches -H "accept: application/json" -H  "Content-Type: application/json" -d '["{}"]' | jq '.[] | if has("matchItems") then .matchItems | min_by(.editDistance) | .matchString else "" end' | paste names-index.tsv - > names-matched.tsv
```

```tsv
SAME_AS	SAME_AS		
"	SAME_AS			
" Acourtia thurberi	SAME_AS		Acourtia thurberi	Acourtia thurberi	Acourtia thurberi
" Fraxinus velutina	SAME_AS		Fraxinus velutina	Fraxinus velutina	Fraxinus velutina
" Mandeville brachysiphon	SAME_AS		Mandeville brachysiphon	Mandeville brachysiphon	Mandevilla brachysiphon
" Nolina microcarpa	SAME_AS		Nolina microcarpa	Nolina microcarpa	Nolina
" Rhus aromatica	SAME_AS		Rhus aromatica	Rhus aromatica	Rhus
" Sarcomphalus obtusifolius	SAME_AS		Sarcomphalus obtusifolius	Sarcomphalus obtusifolius	Sarcomphalus obtusifolius
" Schizachyrium sp.	SAME_AS		Schizachyrium	Schizachyrium	Schizachyrium
" a bacterial disease.	SAME_AS		bacterial disease	Bacterial disease
```

`mv names-matched.tsv names-index.tsv`

### Taxonomic name lookup in Catalogue of Life (CoL)

Creating a file with all taxonomic names matched by `nomer` and using `col` (Catalogue of Life) matcher in *names-index.tsv*.

`cat names-index.tsv | nomer append col -p nomer.properties > names-index-col.tsv`

`nomer.properties`:
```properties
...
nomer.schema.input=[{"column":5,"type":"name"}]
...
```

```tsv
" Acourtia thurberi	SAME_AS		Acourtia thurberi	Acourtia thurberi	Acourtia thurberi	Acourtia thurberi	HAS_ACCEPTED_NAME	COL:9J35	Acourtia thurberi	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Asterales | Asteraceae | Mutisioideae | Acourtia | Acourtia thurberi	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:ST | COL:622TP | COL:JXP | COL:N7P | COL:9J35	unranked | kingdom | phylum | class | order | family | subfamily | genus | species	https://www.catalogueoflife.org/data/taxon/9J35	
" Fraxinus velutina	SAME_AS		Fraxinus velutina	Fraxinus velutina	Fraxinus velutina	Fraxinus velutina	SYNONYM_OF	COL:7K576	Fraxinus chinensis subsp. chinensis	subspecies		Biota | Plantae | Tracheophyta | Magnoliopsida | Lamiales | Oleaceae | Fraxinus | Fraxinus chinensis | Fraxinus chinensis subsp. chinensis	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3F4 | COL:DK4 | COL:4L2N | COL:6JMRF | COL:7K576	unranked | kingdom | phylum | class | order | family | genus | species | subspecies	https://www.catalogueoflife.org/data/taxon/7K576	
" Fraxinus velutina	SAME_AS		Fraxinus velutina	Fraxinus velutina	Fraxinus velutina	Fraxinus velutina	HAS_ACCEPTED_NAME	COL:6JM32	Fraxinus velutina	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Lamiales | Oleaceae | Fraxinus | Fraxinus velutina	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3F4 | COL:DK4 | COL:4L2N | COL:6JM32	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/6JM32	
" Mandeville brachysiphon	SAME_AS		Mandeville brachysiphon	Mandeville brachysiphon	Mandeville brachysiphon	Mandevilla brachysiphon	NONE		Mandeville brachysiphon							
" Nolina microcarpa	SAME_AS		Nolina microcarpa	Nolina microcarpa	Nolina microcarpa	Nolina	HAS_ACCEPTED_NAME	COL:73YXZ	Nolina microcarpa	species		Biota | Plantae | Tracheophyta | Liliopsida | Asparagales | Asparagaceae | Nolina | Nolina microcarpa	COL:5T6MX | COL:P | COL:TP | COL:L2L | COL:SP | COL:6T3 | COL:64Q8 | COL:73YXZ	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/73YXZ	
" Rhus aromatica	SAME_AS		Rhus aromatica	Rhus aromatica	Rhus aromatica	Rhus	HAS_ACCEPTED_NAME	COL:4SMXR	Rhus aromatica	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Sapindales | Anacardiaceae | Rhus | Rhus aromatica	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3ZY | COL:6CK | COL:63QFF | COL:4SMXR	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/4SMXR	
" Sarcomphalus obtusifolius	SAME_AS		Sarcomphalus obtusifolius	Sarcomphalus obtusifolius	Sarcomphalus obtusifolius	Sarcomphalus obtusifolius	HAS_ACCEPTED_NAME	COL:79M58	Sarcomphalus obtusifolius	species		Biota | Plantae | Tracheophyta | Magnoliopsida | Rosales | Rhamnaceae | Sarcomphalus | Sarcomphalus obtusifolius	COL:5T6MX | COL:P | COL:TP | COL:MG | COL:3Z6 | COL:FN6 | COL:7CFM | COL:79M58	unranked | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/79M58	
" Schizachyrium sp.	SAME_AS		Schizachyrium	Schizachyrium	Schizachyrium	Schizachyrium	HAS_ACCEPTED_NAME	COL:63RDS	Schizachyrium	genus		Biota | Plantae | Tracheophyta | Liliopsida | Poales | Poaceae | Schizachyrium	COL:5T6MX | COL:P | COL:TP | COL:L2L | COL:627VM | COL:627FW | COL:63RDS	unranked | kingdom | phylum | class | order | family | genus	https://www.catalogueoflife.org/data/taxon/63RDS	
" a bacterial disease.	SAME_AS		bacterial disease	bacterial disease	Bacterial disease		NONE		Bacterial disease			
" and (probably planted) Enterolobium cyclocarpum	SAME_AS		probably planted  Enterolobium cyclocarpum	probably planted  Enterolobium cyclocarpum	Probably planted cyclocarpum		NONE		Probably planted cyclocarpum
```

### Catalogue of Life Summary

- Total number of names in the index: **1,495,834**
```bash
cat names-index.tsv | wc -l
1495834
```
- Total number of names matched in CoL: **322,859**
```bash
cat  names-index-col.tsv | grep -v NONE | wc -l
322859
```

`cat names-nomer-col.tsv | grep -v NONE | cut -f6,8,10 | head`:
```tsv
Acourtia thurberi	HAS_ACCEPTED_NAME	Acourtia thurberi
Fraxinus velutina	SYNONYM_OF	Fraxinus chinensis subsp. chinensis
Fraxinus velutina	HAS_ACCEPTED_NAME	Fraxinus velutina
Nolina microcarpa	HAS_ACCEPTED_NAME	Nolina microcarpa
Rhus aromatica	HAS_ACCEPTED_NAME	Rhus aromatica
Sarcomphalus obtusifolius	HAS_ACCEPTED_NAME	Sarcomphalus obtusifolius
Schizachyrium	HAS_ACCEPTED_NAME	Schizachyrium
Equisetum	HAS_ACCEPTED_NAME	Equisetum
Hypochaeris glabra	HAS_ACCEPTED_NAME	Hypochaeris glabra
Quercus stellata	HAS_ACCEPTED_NAME	Quercus stellata
```

- Total number of records missing source name in CoL: ** **
```bash
cat  names-index-col.tsv | grep  NONE | wc -l
953077
```

`cat names-nomer-col.tsv | grep NONE | cut -f6,8,10 | head`:
```tsv
Mandeville brachysiphon	NONE	Mandeville brachysiphon
Bacterial disease	NONE	Bacterial disease
Probably planted cyclocarpum	NONE	Probably planted cyclocarpum
Bench land aur orig finely	NONE	Bench land aur orig finely
Bench land aur orig finely	NONE	Bench land aur orig finely
Bromeliads	NONE	Bromeliads
Hedge	NONE	Hedge
Melrose apple tree	NONE	Melrose apple tree
Yshax	NONE	Yshax
Aroma beans	NONE	Aroma beans
```

### Counting missing names

`cat names-index-col.tsv | grep NONE | cut -f6 | sort | uniq -c | sort -nr | head -n20`
```tsv
65500 Http arctos database museum guid
  15743 Same slab
  15034 Http specimens kew org herbarium
   2713 Fungal
   2278 Same slide
   2207 Bacterium
   1593 The
   1478 Soil
   1420 Rocks
   1385 Rock
    903 Urn catalog
    902 Slope
    814 Bank
    781 Side
    751 Steep
    743 Trunk
    729 Roadside
    699 Ground
    694 Tree
    620 Top
```

### Taxonomic name lookup in Catalogue of Life (CoL) - 2nd run using GNMatcher results

`cat names-index.tsv | nomer append col -p nomer.properties > names-index-col-gnmacther.tsv``

- Total number of names matched in CoL: **449,867**
```bash
cat  names-index-col.tsv | grep -v NONE | wc -l
449867
```

`cat names-nomer-col.tsv | grep -v NONE | cut -f6,8,10 | head`:
```tsv
Acourtia thurberi	HAS_ACCEPTED_NAME	Acourtia thurberi
Fraxinus velutina	SYNONYM_OF	Fraxinus chinensis subsp. chinensis
Fraxinus velutina	HAS_ACCEPTED_NAME	Fraxinus velutina
Mandeville brachysiphon	HAS_ACCEPTED_NAME	Mandevilla brachysiphon
Nolina microcarpa	HAS_ACCEPTED_NAME	Nolina
Rhus aromatica	HAS_ACCEPTED_NAME	Rhus
Sarcomphalus obtusifolius	HAS_ACCEPTED_NAME	Sarcomphalus obtusifolius
Schizachyrium	HAS_ACCEPTED_NAME	Schizachyrium
Equisetum	HAS_ACCEPTED_NAME	Equisetum
Aroma beans	HAS_ACCEPTED_NAME	Aroma
```

- Total number of names not matched in CoL: **200,127**
```bash
cat  names-index-col.tsv | grep  NONE | wc -l
200127
```

`cat names-nomer-col.tsv | grep NONE | cut -f6,8,10 | head`:
```tsv
Fungus	NONE	Fungus
Buddleia davidii	NONE	Buddleia davidii
Group	NONE	Group
Aprica rock	NONE	Aprica
Black earth	NONE	Black
Bottle brush now bloom	NONE	Bottle
Cones	NONE	Cones
Conifer wood	NONE	Conifer
Green algae mangrove prop roots	NONE	Green
Red dog	NONE	Red
```

**GNMatcher + `nomer` CoL produces many false positives matches (eg. `Aroma beans` matches `Aroma` genus).

## Normalizing `source` and `target` names of interactions records

**`sourceTaxa`**:
`cat ../interactions.tsv.bz2 | cut -f8 | xargs -i -d'\n' grep -Fw -m 1 '{}' names-nomer-col.tsv | cut -f7-16 | paste ../interactions.tsv -

### TODO's

- Resolve URI's in `associatedOccurrecens` to get taxonomic data
- Normalize taxonomic names (synonyms, miss spelling, fuzzy matches)
- Re-run `elton` with the `interaction_types.tsv` file (*unsupported interaction types* mapped to RO)
