# Summary Statistics

- **Number of interactions with both `sourceTaxonName` and `targetTaxonName`:** 14,923,858

## Interaction Types

**Counting interaction types**:
```bash
cat interactions-taxon.tsv.bz2 | bunzip2 | cut -f3 | sort | uniq -c | sort -nr
14135687 interactsWith
2777821 coOccursWith
 931665 hasHost
 775177 epiphyteOf
 164802 hostOf
  60453 killedBy
  53613 parasiteOf
  38246 ectoparasiteOf
  24020 visitsFlowersOf
  16017 symbiontOf
  13639 hasParasite
   3985 mutualistOf
   3138 createsHabitatFor
    444 preyedUponBy
    437 preysOn
    390 visits
    389 eats
    115 eatenBy
     40 pathogenOf
     38 acquiresNutrientsFrom
     31 parasitoidOf
     18 visitedBy
     16 hyperparasiteOf
      8 pollinatedBy
      1 pollinates
```

|Interaction Type|Count|
|----------------|-----|
|interactsWith|14,135,687|
|coOccursWith|2,777,821|
|hasHost|931,665|
|epiphyteOf|775,177|
|hostOf|164,802|
|killedBy|60,453|
|parasiteOf|53,613|
|ectoparasiteOf|38,246|
|visitsFlowersOf|24,020|
|symbiontOf|16,017|
|hasParasite|13,639|
|mutualistOf|3,985|
|createsHabitatFor|3,138|
|preyedUponBy|444|
|preysOn|437|
|visits|390|
|eats|389|
|eatenBy|115|
|pathogenOf|40|
|acquiresNutrientsFrom|38|
|parasitoidOf|31|
|visitedBy|18|
|hyperparasiteOf|16|
|pollinatedBy|8|
|pollinates|1|


## Interactions by taxonomic ranks

### Preparing files

- `sourceTaxon`:
```bash
cat interactions-taxon.tsv.bz2 | bunzip2 | cut -f14 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-taxon.tsv.bz2 | bunzip2 | cut -f12 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks > /tmp/paths.tsv
```

- `targetTaxon`:
```bash
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f22 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f20 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks >> /tmp/paths.tsv
```

`head paths.tsv`
```tsv
Plantae	kingdom
Tracheophyta	phylum
Magnoliopsida	class
Malvales	order
Cochlospermaceae	family
Cochlospermum	genus
Cochlospermum palmatifidum	species
Plantae	kingdom
Tracheophyta	phylum
Magnoliopsida	class
```


### Kingdom

`cat paths.tsv | egrep "\bkingdom\b" | sort | uniq -c | sort -nr`

```tsv
12330126 Plantae	kingdom
2250039 Animalia	kingdom
1003279 Fungi	kingdom
 100940 Bacteria	kingdom
  62861 Metazoa	kingdom
  51161 Chromista	kingdom
  44471 Viridiplantae	kingdom
  11140 Protozoa	kingdom
   4357 Archaeplastida	kingdom
   3850 Chloroplastida	kingdom
   3843 incertae sedis	kingdom
    814 Viruses	kingdom
    365 Archaea	kingdom
    336 Orthornavirae	kingdom
    152 Protista	kingdom
     45 Shotokuvirae	kingdom
     33 Heunggongvirae	kingdom
     18 Bamfordvirae	kingdom
      3 Pararnavirae	kingdom
```

| Kingdom | Count | % |
|---------|-------|---|

### Phylum

`cat paths.tsv | egrep "\bphylum\b" | sort | uniq -c | sort -nr`


```tsv
11844707 Tracheophyta	phylum
1284074 Arthropoda	phylum
 623441 Chordata	phylum
 594265 Ascomycota	phylum
 393833 Basidiomycota	phylum
 138301 Mollusca	phylum
 103841 Bryophyta	phylum
  97288 Platyhelminthes	phylum
  87150 Nematoda	phylum
  69259 Proteobacteria	phylum
  67270 Marchantiophyta	phylum
  46562 Streptophyta	phylum
  18102 Cnidaria	phylum
  16784 Oomycota	phylum
  15574 Porifera	phylum
  14617 Apicomplexa	phylum
  13401 Firmicutes	phylum
  12462 Myzozoa	phylum
  10404 Foraminifera	phylum
  10212 Chlorophyta	phylum
   9421 Acanthocephala	phylum
   8990 Rhodophyta	phylum
   7852 Bacteroidota	phylum
   7055 Ochrophyta	phylum
   6558 Glomeromycota	phylum
   5947 Actinobacteriota	phylum
   5880 Brachiopoda	phylum
   3649 Spirochaetota	phylum
   3588 Echinodermata	phylum
   3530 Euglenozoa	phylum
   2626 Mucoromycota	phylum
   2581 Bryozoa	phylum
   2570 Annelida	phylum
   2446 Microsporidia	phylum
   2438 Cyanobacteria	phylum
   2402 Ciliophora	phylum
   2337 Mycetozoa	phylum
   1963 \N	phylum
   1871 Campylobacterota	phylum
   1835 Zygomycota	phylum
   1400 Cercozoa	phylum
   1279 Charophyta	phylum
   1202 Chytridiomycota	phylum
    961 Amoebozoa	phylum
    941 Actinobacteria	phylum
    757 Choanozoa	phylum
    743 Pisuviricota	phylum
    740 Metamonada	phylum
    636 Myxozoa	phylum
    530 Sarcomastigophora	phylum
    499 Anthocerotophyta	phylum
    450 Parabasalia	phylum
    385 Nematomorpha	phylum
    329 Entomophthoromycota	phylum
    327 Blastocladiomycota	phylum
    322 Miozoa	phylum
    312 Tenericutes	phylum
    292 Ctenophora	phylum
    268 Spirochaetes	phylum
    241 Rotifera	phylum
    192 Nemertea	phylum
    186 Haptophyta	phylum
    165 Chloroflexota	phylum
    164 Verrucomicrobiota	phylum
    127 Halobacteriota	phylum
    119 Thermoproteota	phylum
    117 Bacteroidetes	phylum
    116 Kamptozoa	phylum
    109 Planctomycetota	phylum
    109 Dicyemida	phylum
    108 Acidobacteriota	phylum
    105 Tardigrada	phylum
    102 Evosea	phylum
     93 Uroviricota	phylum
     91 Kitrinoviricota	phylum
     77 Desulfobacterota	phylum
     76 Thermoplasmatota	phylum
     76 Perkinsozoa	phylum
     73 Gemmatimonadota	phylum
     68 Negarnaviricota	phylum
     66 Duplornaviricota	phylum
     64 Endomyxa	phylum
     63 Heterolobosea	phylum
     58 Sipuncula	phylum
     50 Lenarviricota	phylum
     50 Fusobacteriota	phylum
     49 Crenarchaeota	phylum
     44 Discosea	phylum
     39 Bigyra	phylum
     38 Nucleocytoviricota	phylum
     33 Peploviricota	phylum
     30 Cressdnaviricota	phylum
     27 Fornicata	phylum
     27 Cryptophyta	phylum
     27 Cossaviricota	phylum
     26 Planctomycetes	phylum
     26 Myxococcota	phylum
     26 Methanobacteriota	phylum
     24 Radiozoa	phylum
     20 Synergistota	phylum
     20 Gastrotricha	phylum
     19 Fibrobacterota	phylum
     17 Onychophora	phylum
     17 Bdellovibrionota	phylum
     15 Euryarchaeota	phylum
     15 Elusimicrobiota	phylum
     15 Deferribacterota	phylum
     14 Nitrospirota	phylum
     14 Deinococcota	phylum
     12 Omnibacteria	phylum
     11 Fusobacteria	phylum
     11 Calcitarcha	phylum
     10 Orthonectida	phylum
      8 Aquificota	phylum
      7 Xenacoelomorpha	phylum
      7 Armatimonadota	phylum
      6 Tubulinea	phylum
      6 Chaetognatha	phylum
      5 Protozoa	phylum
      5 Preaxostyla	phylum
      4 Nanoarchaeota	phylum
      3 Phoronida	phylum
      3 Lentisphaerae	phylum
      3 Dependentiae	phylum
      3 Cryptomycota	phylum
      3 Artverviricota	phylum
      2 Thermotogota	phylum
      2 Sulcozoa	phylum
      2 Nitrospinota	phylum
      2 Chlamydiae	phylum
      2 Cephalorhyncha	phylum
      1 Zoopagomycota	phylum
      1 Synergistetes	phylum
      1 Rhombozoa	phylum
      1 Preplasmiviricota	phylum
      1 Hemichordata	phylum
      1 Glaucophyta	phylum
      1 Bacillariophyta	phylum
```

### Class

`cat paths.tsv | grep "class" | sort | uniq -c | sort -nr | head -n20`


```tsv
9345604 Magnoliopsida	class
2098228 Liliopsida	class
1177416 Insecta	class
 496098 Pinopsida	class
 293410 Lecanoromycetes	class
 235441 Agaricomycetes	class
 207618 Mammalia	class
 205306 Aves	class
 165695 Polypodiopsida	class
 131442 Pucciniomycetes	class
 127708 Gastropoda	class
  95972 Sordariomycetes	class
  93175 Bryopsida	class
  91833 Dothideomycetes	class
  82231 Actinopterygii	class
  79777 Ascidiacea	class
  64441 Jungermanniopsida	class
  56432 Leotiomycetes	class
  55230 Gnetopsida	class
  48139 Gammaproteobacteria	class
```

### Order

`cat paths.tsv | grep "order" | sort | uniq -c | sort -nr | head -n20`


```tsv
1885992 Asterales	order
1643696 Poales	order
1129546 Caryophyllales	order
 805732 Fabales	order
 689732 Lamiales	order
 600181 Rosales	order
 585019 Fagales	order
 495980 Pinales	order
 491196 Hemiptera	order
 432092 Ericales	order
 403884 Boraginales	order
 398556 Hymenoptera	order
 391207 Malpighiales	order
 352923 Asparagales	order
 336523 Brassicales	order
 271498 Sapindales	order
 245572 Myrtales	order
 196065 Solanales	order
 179420 Gentianales	order
 169615 Ranunculales	order
```


### Family

`cat paths.tsv | grep "family" | sort | uniq -c | sort -nr | head -n20`


```tsv
1851641 Asteraceae	family
1167520 Poaceae	family
 793186 Fabaceae	family
 451658 Fagaceae	family
 406506 Rosaceae	family
 355634 Cyperaceae	family
 340666 Pinaceae	family
 313107 Brassicaceae	family
 310421 Polygonaceae	family
 309270 Cactaceae	family
 257697 Asparagaceae	family
 220104 Boraginaceae	family
 207906 Amaranthaceae	family
 204089 Miridae	family
 197427 Polemoniaceae	family
 189126 Lamiaceae	family
 185377 Plantaginaceae	family
 166201 Euphorbiaceae	family
 164600 Onagraceae	family
 158528 Hydrophyllaceae	family
```

### Genus

`cat paths.tsv | grep "genus" | sort | uniq -c | sort -nr | head -n20`


```tsv
351169 Quercus	genus
 214052 Carex	genus
 198940 Eriogonum	genus
 154188 Artemisia	genus
 154057 Salix	genus
 152567 Pinus	genus
 120469 Juniperus	genus
 110515 Ambrosia	genus
 100095 Phacelia	genus
  96542 Opuntia	genus
  87366 Fagus	genus
  86927 Juncus	genus
  85872 Euphorbia	genus
  85087 Cryptantha	genus
  84714 Triticum	genus
  84014 Clavilithes	genus
  83713 Yucca	genus
  83279 Cylindropuntia	genus
  82819 Larrea	genus
  82715 Lupinus	genus
```


### Species

`cat paths.tsv | grep "species" | sort | uniq -c | sort -nr | head -n20`


```tsv
64299 Larrea tridentata	species
  52848 Eriogonum fasciculatum	species
  50311 Artemisia tridentata	species
  44631 Pinus ponderosa	species
  36828 Senegalia greggii	species
  36428 Ambrosia dumosa	species
  35607 Artemisia californica	species
  34894 Adenostoma fasciculatum	species
  34698 Baccharis salicina	species
  30697 Gutierrezia sarothrae	species
  27840 Juniperus osteosperma	species
  27644 Ericameria nauseosa	species
  23673 Erodium cicutarium	species
  23141 Prosopis velutina	species
  22472 Fouquieria splendens	species
  22334 Opuntia engelmannii	species
  22166 Yucca baccata	species
  22072 Pinus monophylla	species
  20920 Bouteloua gracilis	species
  20342 Cylindropuntia acanthocarpa	species
```

# Creating a postgres database 


## Database schema: `entrypoint.sql`
```sql
CREATE TABLE taxon (
   id SERIAL PRIMARY KEY,
   t_kingdom varchar(20),
   t_phylum varchar(50),
   t_class varchar(50),
   t_order varchar(50),
   t_family varchar(50),
   t_genus varchar(50),
   t_species varchar(100)
);

CREATE TABLE interactions (
  id SERIAL PRIMARY KEY,
  source_taxon_id varchar(50),
  source_taxon varchar(100),
  interaction_type varchar(50),
  interaction_type_uri varchar(255),
  target_taxon_id varchar(50),
  target_taxon varchar(100),
  event_date date,
  lat float,
  lng float,
  locality text,
  geom POINT
);

CREATE INDEX kingdom_hash_idx ON taxon USING hash (t_kingdom);
CREATE INDEX phylum_hash_idx ON taxon  USING hash (t_phylum);
CREATE INDEX class_hash_idx ON  taxon USING hash (t_class);
CREATE INDEX order_hash_idx ON  taxon USING hash (t_order);
CREATE INDEX family_hash_idx ON  taxon USING hash (t_family);
CREATE INDEX genus_hash_idx ON  taxon USING hash (t_genus);
CREATE INDEX species_hash_idx ON  taxon USING hash (t_species);

CREATE INDEX source_taxon_hash_idx ON interactions  USING hash (source_taxon);
CREATE INDEX source_taxon_btree_idx ON interactions  USING btree (source_taxon);
CREATE INDEX target_taxon_hash_idx ON interactions  USING hash (target_taxon);
CREATE INDEX target_taxon_btree_idx ON interactions  USING btree (target_taxon);
CREATE INDEX interaction_type_idx ON interactions (interaction_type);
```

## Initialize postgres

`docker run --name postgis_interactions -e POSTGRES_PASSWORD=******* -e POSTGRES_DB=interactions -v /home/jose_asalim_gmail_com/db/data:/var/lib/postgresql/data -v /home/jose_asalim_gmail_com/db/scripts:/docker-entrypoint-initdb.d  -d postgis/postgis:14-3.2`

```bash
docker cp interactions-data.csv interactions_psql:~/`
docker exec -it interactions_psql psql -U jose -W interactions_db  -c "COPY interactions FROM '/tmp/interactions-data.csv' delimiter '\t' csv;"
docker exec -it interactions_psql psql -U jose -W interactions_db  -c "COPY taxon FROM '/tmp/taxon-data.csv' delimiter '\t' csv;"
```


# Results

## Interactions between taxon ranks 

### Kingdom

```sql
SELECT t1.kingdom, t2.kingdom, count(*) AS total FROM interactions i INNER JOIN taxon t1 ON i.source_taxon = t1.species INNER JOIN taxon t2 ON i.target_taxon = t2.species GROUP BY (t1.kingdom, t2.kingdom) ORDER BY total DESC;
```

```sql
SELECT t1.kingdom, i.interaction_type, t2.kingdom, count(*) AS total FROM interactions i INNER JOIN taxon t1 ON i.source_taxon = t1.species INNER JOIN taxon t2 ON i.target_taxon = t2.species GROUP BY (t1.kingdom, t2.kingdom, i.interaction_type) ORDER BY total DESC;
```



