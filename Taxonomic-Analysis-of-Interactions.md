# Summary

- **Total number of interactions: 10,699,052**
```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL WITH count(r) as count RETURN count
```
- **Total number of interactions with valid taxon names: 8,071,904**



# Interaction Types

**Counting interaction types of all interactions**:
```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL WITH type(r) as int_type, count(r) as count RETURN int_type, count ORDER BY count DESC
``` 

| type(r)                  | count(r) |
|--------------------------|----------|
| "INTERACTS_WITH"         | 7751661 |
| "CO_OCCURS_WITH"         | 1302033 |
| "HAS_HOST"               | 854006  |
| "EPIPHITE_OF"            | 601609  |
| "PARASITE_OF"            | 59902   |
| "KILLS"                  | 52220   |
| "ECTOPARASITE_OF"        | 36706   |
| "VISITS_FLOWERS_OF"      | 17995   |
| "SYMBIONT_OF"            | 16008   |
| "CREATES_HABITAT_FOR"    | 3072    |
| "MUTUALIST_OF"           | 2146    |
| "PREYS_UPON"             | 879     |
| "ATE"                    | 445     |
| "VISITS"                 | 254     |
| "PARASITOID_OF"          | 31      |
| "PROVIDES_NUTRIENTS_FOR" | 30      |
| "PATHOGEN_OF"            | 30      |
| "HYPERPARASITE_OF"       | 16      |
| "POLLINATES"             | 9       |



**Counting interaction types of only interactions with valid taxonomic names (i.e. matched by nomer)**:
```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL and sourceTaxon.externalId is not null AND sourceTaxon.externalId <> 'no:match' and sourceTaxon.kingdomName is not null and targetTaxon.externalId is not null and targetTaxon.externalId <> 'no:match'  and targetTaxon.kingdomName is not null WITH r RETURN type(r), count(r) as total ORDER BY total desc
```

| ﻿type(r)               | total   |
|------------------------|---------|
| INTERACTS_WITH         | 6293265 |
| CO_OCCURS_WITH         | 1198271 |
| HAS_HOST               | 493742  |
| ECTOPARASITE_OF        | 35669   |
| VISITS_FLOWERS_OF      | 17794   |
| PARASITE_OF            | 11180   |
| SYMBIONT_OF            | 8114    |
| EPIPHITE_OF            | 5401    |
| CREATES_HABITAT_FOR    | 2706    |
| KILLS                  | 2288    |
| MUTUALIST_OF           | 2138    |
| PREYS_UPON             | 764     |
| VISITS                 | 249     |
| ATE                    | 215     |
| PARASITOID_OF          | 31      |
| PATHOGEN_OF            | 29      |
| PROVIDES_NUTRIENTS_FOR | 25      |
| HYPERPARASITE_OF       | 14      |
| POLLINATES             | 9       |


# Interactions by taxonomic ranks

## Kingdom

```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL AND sourceTaxon.externalId <> 'no:match' and targetTaxon.externalId <> 'no:match' AND sourceTaxon.kingdomName IS NOT NULL  AND targetTaxon.kingdomName IS NOT NULL  WITH collect(sourceTaxon) + collect(targetTaxon) AS nodes UNWIND nodes AS n RETURN n.kingdomName, count(n) AS total ORDER BY total DESC
```

| ﻿Kingdom Name | total    |
|----------------|----------|
| "Plantae"        | 11424226 |
| "Animalia"       | 2361332  |
| "Fungi"          | 1065653  |
| "Orthornavirae"  | 538690   |
| "Metazoa"        | 491532   |
| "Viridiplantae"  | 248479   |
| "Bacteria"       | 99433    |
| "Shotokuvirae"   | 38245    |
| "Chromista"      | 28219    |
| "Pararnavirae"   | 21289    |
| "Heunggongvirae" | 13179    |
| "Bamfordvirae"   | 13153    |
| "Protozoa"       | 12293    |
| "Chloroplastida" | 8760     |
| "Sangervirae"    | 711      |
| "Archaeplastida" | 388      |
| "Viruses"        | 267      |
| "Archaea"        | 257      |
| "Protista"       | 144      |
| "incertae sedis" | 139      |
| "Loebvirae"      | 60       |
| "Zilligvirae"    | 20       |
| "Trapavirae"     | 14       |
| "Helvetiavirae"  | 2        |


Summarize:

| Kingdom | Count | % |
|---------|-------|---|
|Plantae + Viridiplantae + Chloropastida + Archaeplastida|11593246|71.8%|
|Animalia + Metazoa + Protozoa|2746129|17.0%|
|Fungi + Chromista|1082293|6.7%|
|Viruses + Orthornavirae + Shotokuvirae + Pararnavirae + Bamfordvirae + Heunggongvirae + Sangervirae + Loebvirae + Zilligvirae + Trapavirae|623329|3.8%|
|Bacteria|98298|0.6%|
|Archaea|232|<%1|
|incertae sedis|137|<1%|
|**TOTAL**|**16143664**|**100%**|


## Interacting Kingdoms:

```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL AND sourceTaxon.externalId is not null AND sourceTaxon.externalId <> 'no:match' and sourceTaxon.kingdomName is not null and targetTaxon.externalId is not null and targetTaxon.externalId <> 'no:match'  and targetTaxon.kingdomName is not null RETURN sourceTaxon.kingdomName,targetTaxon.kingdomName, count(*) as total ORDER BY total DESC
```

| ﻿sourceTaxon.kingdomName | targetTaxon.kingdomName | total   |
|--------------------------|-------------------------|---------|
| Plantae                  | Plantae                 | 4570454 |
| Animalia                 | Plantae                 | 1027048 |
| Fungi                    | Plantae                 | 865648  |
| Animalia                 | Animalia                | 372286  |
| Orthornavirae            | Metazoa                 | 327278  |
| Orthornavirae            | Animalia                | 156558  |
| Plantae                  | Animalia                | 78062   |
| Animalia                 | Viridiplantae           | 73354   |
| Plantae                  | Viridiplantae           | 63925   |
| Fungi                    | Fungi                   | 60995   |
| Bacteria                 | Animalia                | 48728   |
| Metazoa                  | Animalia                | 43844   |
| Orthornavirae            | Plantae                 | 37299   |
| Viridiplantae            | Plantae                 | 35092   |
| Metazoa                  | Plantae                 | 29284   |
| Fungi                    | Viridiplantae           | 29098   |
| Fungi                    | Animalia                | 19292   |
| Bacteria                 | Plantae                 | 18522   |
| Bacteria                 | Metazoa                 | 17729   |
| Animalia                 | Metazoa                 | 16384   |
| Pararnavirae             | Animalia                | 12729   |
| Orthornavirae            | Viridiplantae           | 12573   |
| Chromista                | Plantae                 | 11781   |
| Shotokuvirae             | Animalia                | 11442   |
| Shotokuvirae             | Plantae                 | 11071   |
| Shotokuvirae             | Metazoa                 | 10328   |
| Bacteria                 | Viridiplantae           | 8115    |
| Chromista                | Animalia                | 7596    |
| Bamfordvirae             | Animalia                | 6577    |
| Plantae                  | Fungi                   | 6445    |
| Viridiplantae            | Fungi                   | 5962    |
| Bamfordvirae             | Metazoa                 | 5942    |
| Pararnavirae             | Metazoa                 | 5889    |
| Shotokuvirae             | Viridiplantae           | 5286    |
| Heunggongvirae           | Animalia                | 5198    |
| Chloroplastida           | Plantae                 | 4591    |
| Protozoa                 | Plantae                 | 4582    |
| Protozoa                 | Animalia                | 4363    |
| Heunggongvirae           | Metazoa                 | 3563    |
| Orthornavirae            | Fungi                   | 3458    |
| Plantae                  | Chloroplastida          | 2917    |
| Heunggongvirae           | Bacteria                | 2741    |
| Pararnavirae             | Plantae                 | 2380    |
| Metazoa                  | Metazoa                 | 2328    |
| Viridiplantae            | Animalia                | 1845    |
| Metazoa                  | Viridiplantae           | 1836    |
| Plantae                  | Chromista               | 1811    |
| Protozoa                 | Metazoa                 | 1808    |
| Fungi                    | Metazoa                 | 1516    |
| Animalia                 | Fungi                   | 1307    |
| Plantae                  | Metazoa                 | 1227    |
| Chromista                | Metazoa                 | 1074    |
| Chromista                | Viridiplantae           | 864     |
| Plantae                  | Protozoa                | 653     |
| Chromista                | Chromista               | 633     |
| Sangervirae              | Animalia                | 632     |
| Bacteria                 | Chromista               | 587     |
| Viridiplantae            | Viridiplantae           | 582     |
| Animalia                 | Orthornavirae           | 461     |
| Plantae                  | Bacteria                | 433     |
| Fungi                    | Chloroplastida          | 385     |
| Fungi                    | Chromista               | 379     |
| Animalia                 | Chromista               | 375     |
| Bacteria                 | Bacteria                | 358     |
| Orthornavirae            | Chromista               | 328     |
| Bamfordvirae             | Plantae                 | 299     |
| Pararnavirae             | Viridiplantae           | 283     |
| Animalia                 | Bacteria                | 248     |
| Viruses                  | Animalia                | 246     |
| Animalia                 | Chloroplastida          | 242     |
| Bacteria                 | Fungi                   | 216     |
| Orthornavirae            | Protozoa                | 156     |
| Plantae                  | Archaeplastida          | 146     |
| Protista                 | Animalia                | 144     |
| Bamfordvirae             | Viridiplantae           | 138     |
| Chromista                | Chloroplastida          | 128     |
| Plantae                  | incertae sedis          | 112     |
| Protozoa                 | Protozoa                | 96      |
| Animalia                 | Protozoa                | 95      |
| Plantae                  | Archaea                 | 82      |
| Protozoa                 | Viridiplantae           | 82      |
| Fungi                    | Bacteria                | 80      |
| Bamfordvirae             | Chromista               | 76      |
| Chloroplastida           | Animalia                | 74      |
| Archaea                  | Animalia                | 74      |
| Chloroplastida           | Chloroplastida          | 73      |
| Chloroplastida           | Viridiplantae           | 73      |
| Bamfordvirae             | Protozoa                | 69      |
| Archaeplastida           | Plantae                 | 66      |
| Loebvirae                | Bacteria                | 59      |
| Viridiplantae            | Archaeplastida          | 52      |
| Metazoa                  | Fungi                   | 38      |
| Sangervirae              | Metazoa                 | 38      |
| Orthornavirae            | Chloroplastida          | 36      |
| Viridiplantae            | Chromista               | 36      |
| Sangervirae              | Bacteria                | 31      |
| Protozoa                 | Fungi                   | 31      |
| Archaeplastida           | Chromista               | 29      |
| Metazoa                  | Chloroplastida          | 25      |
| Viridiplantae            | Metazoa                 | 25      |
| Bamfordvirae             | Bacteria                | 23      |
| Shotokuvirae             | Protozoa                | 20      |
| Orthornavirae            | Viruses                 | 20      |
| incertae sedis           | Animalia                | 19      |
| Bacteria                 | Chloroplastida          | 19      |
| Fungi                    | Protozoa                | 19      |
| Viridiplantae            | Chloroplastida          | 15      |
| Archaea                  | Metazoa                 | 15      |
| Chromista                | Fungi                   | 14      |
| Shotokuvirae             | Fungi                   | 14      |
| Heunggongvirae           | Archaea                 | 13      |
| Archaeplastida           | Archaeplastida          | 13      |
| Archaeplastida           | Bacteria                | 13      |
| Bacteria                 | Protozoa                | 13      |
| Chromista                | Archaeplastida          | 12      |
| Zilligvirae              | Archaea                 | 10      |
| Archaea                  | Archaea                 | 10      |
| Protozoa                 | Chromista               | 10      |
| Orthornavirae            | Bacteria                | 9       |
| Trapavirae               | Archaea                 | 8       |
| Pararnavirae             | Fungi                   | 8       |
| Shotokuvirae             | Chloroplastida          | 7       |
| Viridiplantae            | Protozoa                | 7       |
| Shotokuvirae             | Chromista               | 6       |
| Animalia                 | Archaea                 | 5       |
| Fungi                    | Archaeplastida          | 5       |
| Metazoa                  | Chromista               | 5       |
| Chloroplastida           | Bacteria                | 4       |
| Chromista                | Bacteria                | 4       |
| Shotokuvirae             | Bacteria                | 4       |
| Viridiplantae            | incertae sedis          | 4       |
| Chloroplastida           | Chromista               | 3       |
| Chloroplastida           | Metazoa                 | 3       |
| Fungi                    | Archaea                 | 2       |
| Archaeplastida           | Chloroplastida          | 2       |
| Archaea                  | Chromista               | 2       |
| Chloroplastida           | Protozoa                | 2       |
| Archaeplastida           | Viridiplantae           | 2       |
| Archaeplastida           | Animalia                | 1       |
| Bacteria                 | Archaea                 | 1       |
| Animalia                 | Archaeplastida          | 1       |
| Bacteria                 | Archaeplastida          | 1       |
| Viridiplantae            | Bacteria                | 1       |
| Bamfordvirae             | Bamfordvirae            | 1       |
| incertae sedis           | Metazoa                 | 1       |
| Archaeplastida           | Metazoa                 | 1       |
| Archaeplastida           | Protozoa                | 1       |
| Bacteria                 | Viruses                 | 1       |
| Animalia                 | incertae sedis          | 1       |


**Summarize**:

| ﻿sourceKingdom | targetKingdom | total   |
|------------------------------|-----------------------------|---------|
| Plantae                      | Plantae                     | 4678003 |
| Animalia                     | Plantae                     | 1136454 |
| Fungi                        | Plantae                     | 907921  |
| Viruses                      | Animalia                    | 546665  |
| Animalia                     | Animalia                    | 441204  |
| Plantae                      | Animalia                    | 81901   |
| Viruses                      | Plantae                     | 69372   |
| Bacteria                     | Animalia                    | 66470   |
| Fungi                        | Fungi                       | 62021   |
| Fungi                        | Animalia                    | 29497   |
| Bacteria                     | Plantae                     | 26657   |
| Plantae                      | Fungi                       | 14286   |
| Viruses                      | Fungi                       | 3890    |
| Viruses                      | Bacteria                    | 2867    |
| Animalia                     | Fungi                       | 1766    |
| Bacteria                     | Fungi                       | 803     |
| Animalia                     | Viruses                     | 461     |
| Plantae                      | Bacteria                    | 451     |
| Bacteria                     | Bacteria                    | 358     |
| Animalia                     | Bacteria                    | 248     |
| Protista                     | Animalia                    | 144     |
| Plantae                      | incertae sedis              | 116     |
| Archaea                      | Animalia                    | 89      |
| Fungi                        | Bacteria                    | 84      |
| Plantae                      | Archaea                     | 82      |
| Viruses                      | Archaea                     | 31      |
| Viruses                      | Viruses                     | 21      |
| incertae sedis               | Animalia                    | 20      |
| Archaea                      | Archaea                     | 10      |
| Animalia                     | Archaea                     | 5       |
| Archaea                      | Fungi                       | 2       |
| Fungi                        | Archaea                     | 2       |
| Animalia                     | incertae sedis              | 1       |
| Bacteria                     | Viruses                     | 1       |
| Bacteria                     | Archaea                     | 1       |


# Taxonomic Coverage

## ITIS

### Preparing ITIS data

- Downloading ITIS data in MySQL format:
```bash
wget https://www.itis.gov/downloads/itisMySQLBulk.zip`
unzip itisMySQLBulk.zip
```

- Create a MySQL docker container:
```bash
docker run --name itis-mysql -e MYSQL_ROOT_PASSWORD=itis123 -v ./itisMySQL030123:/docker-entrypoint-initdb.d mysql
```

- Connect to ITIS MySQL database:
```bash
docker exec -it itis-mysql mysql -u root -pitis123 ITIS
```

### Coverage statistics

Get the total number of taxon (any rank) in the dataset with ITIS id:
```cyper
MATCH (n:Taxon) where n.externalId STARTS WITH "ITIS:" WITH distinct(n.externalId) as nn RETURN count(nn)
78325
```

- Counting the total number of Scientific Names (any rank, any usage) in ITIS dataset:
```mysql
SELECT COUNT(*) FROM taxonomic_units
+----------+
| count(*) |
+----------+
|   909058 |
+----------+
```

- The total number of unique species names in the dataset:
```cyper
MATCH (n:Taxon{rank: 'species'}) where n.externalId STARTS WITH "ITIS:" WITH distinct(n.externalId) as nn return count(nn)
57893
```

- Counting the total number of species names (only accepted/valid usage) in ITIS dataset:
```mysql
select count(*) from taxonomic_units where (name_usage = 'valid' or name_usage = 'accepted') and rank_id=220;
+----------+
| count(*) |
+----------+
|   491080 |
+----------+
```

- The total number of taxon by kingdom in the dataset:
```cypher



``

