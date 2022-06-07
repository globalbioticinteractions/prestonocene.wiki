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

**Number of names found by `GNFinder`**: 1,074,025 (~55%)
```
cat names-gnfinder-3.tsv | wc -l
1074025
```

### Names not found by `GNFinder`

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

## 4) Using GNMatcher for fuzzy match taxa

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