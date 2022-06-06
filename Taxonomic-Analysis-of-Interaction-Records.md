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
```
cat names.tsv | wc -l 
1957706
```

## 2) Clean taxonomic names

Remove non-ascii character from names:
`cat names.tsv | sed 's/[^a-zA-Z[:space:]-]//g' | sed 's/^[[:space:]]//g' | sed 's/[[:space:]]$//g'| paste names.tsv - > names-clean-2.tsv`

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

Run: `./gnfinder.sh names-clean.tsv > names-gnfinder-3.tsv`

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

**Number of names found by `GNFinder`**: 1,074,025 (~55%)
```
cat names-gnfinder-3.tsv | wc -l
1074025
```

## Names not found by `GNFinder`

```tsv
K | Herbarium | K000706704 | http://specimens.kew.org/herbarium/K000706704	K  Herbarium  K  httpspecimenskeworgherbariumNONE
the side of the levada	the side of the levada	NONE
rock cliff at summit	rock cliff at summit	NONE
Q. arizonicus	Q arizonicus	NONE
http://arctos.database.museum/guid/UAM:Mamm:78557	httparctosdatabasemuseumguidUAMMamm	NONE
decaying organic manure	decaying organic manure	NONE
K | Herbarium | K000621156 | http://specimens.kew.org/herbarium/K000621156	K  Herbarium  K  httpspecimenskeworgherbariumNONE
open sand just E of the community	open sand just E of the community	NONE
rotten stumps in temperate rainforest.	rotten stumps in temperate rainforest	NONE
NW side of red sandhill.	NW side of red sandhill	NONE
```

**Number of unrecognized names:** 1,052,306
```bash
cat names-gnfinder-3-none.tsv | wc -l 
1052306
```

## Using GNMatcher for fuzzy match taxa

[GNMatcher](https://github.com/gnames/gnmatcher) allows to fuzzy match of taxonomic names. All the names found in previous step were used in GNMatcher to find misspelling taxa names.

A local installation of GNMatcher was used (docker container) using a [dump of GN database] (http://opendata.globalnames.org/dumps/gnames-latest.tar.gz).

GNMatcher can return more than one result per input. The result with smallest `editDistance` was selected.

```bash
cat names-gnfinder-3.tsv | cut -f3 | sed -e:n -e$\bo -e'N;s/\n/&/5000;to' -ebn -e:o -e'y/\n/,/' | sed 's/,/","/g' | xargs -n1 -d'\n' -i curl -s -X POST localhost:8080/api/v0/matches -H "accept: application/json" -H  "Content-Type: application/json" -d '["{}"]' | jq '.[] | if has("matchItems") then .matchItems | min_by(.editDistance) | .matchString else .input end' | paste names-gnfinder-3.tsv - > names-gnmatcher-4.tsv
```

**Number of names matched: 1,074,025**
```cat names-gnmatcher-4.tsv | wc -l
1074025
```

## Taxonomic name lookup in Catalogue of Life (CoL)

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

## Catalogue of Life Summary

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

- Total number of names **not** matched in CoL: ** **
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

## Counting missing names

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

## Taxonomic name lookup in Catalogue of Life (CoL) - 2nd run using GNMatcher results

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

## Mapping names to `source` and `target` columns of interactions records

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