# Summary

- **Total number of interactions: 10,699,052**
- **Total number of interactions with valid taxon names: 8,071,904**


# Interaction Types

**Counting interaction types of all interactions**:
```cypher
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL WITH r RETURN type(r), count(r)
``` 
| ﻿type(r)               | total   |
|------------------------|---------|
| INTERACTS_WITH         | 7751661 |
| CO_OCCURS_WITH         | 1302033 |
| HAS_HOST               | 854006  |
| EPIPHITE_OF            | 601609  |
| PARASITE_OF            | 59902   |
| KILLS                  | 52220   |
| ECTOPARASITE_OF        | 36706   |
| VISITS_FLOWERS_OF      | 17995   |
| SYMBIONT_OF            | 16008   |
| CREATES_HABITAT_FOR    | 3072    |
| MUTUALIST_OF           | 2146    |
| PREYS_UPON             | 879     |
| ATE                    | 445     |
| VISITS                 | 254     |
| PARASITOID_OF          | 31      |
| PROVIDES_NUTRIENTS_FOR | 30      |
| PATHOGEN_OF            | 30      |
| HYPERPARASITE_OF       | 16      |
| POLLINATES             | 9       |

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
MATCH (sourceSpecimen:Specimen)-[:CLASSIFIED_AS]->(sourceTaxon:Taxon),(sourceSpecimen:Specimen)-[r]->(targetSpecimen:Specimen)-[:CLASSIFIED_AS]->(targetTaxon:Taxon) WHERE r.inverted IS NULL AND sourceTaxon.externalId IS NOT NULL AND sourceTaxon.externalId <> 'no:match' AND sourceTaxon.kingdomName IS NOT NULL AND targetTaxon.externalId IS NOT NULL AND targetTaxon.externalId <> 'no:match'  AND targetTaxon.kingdomName IS NOT NULL WITH collect(sourceTaxon) + collect(targetTaxon) AS nodes UNWIND nodes AS n RETURN n.kingdomName, count(n) AS total ORDER BY total DESC
```

| ﻿n.kingdomName | total    |
|----------------|----------|
| Plantae        | 11344384 |
| Animalia       | 2261517  |
| Fungi          | 1055907  |
| Orthornavirae  | 538176   |
| Metazoa        | 472509   |
| Viridiplantae  | 239832   |
| Bacteria       | 98298    |
| Shotokuvirae   | 38178    |
| Chromista      | 26386    |
| Pararnavirae   | 21289    |
| Bamfordvirae   | 13126    |
| Protozoa       | 12103    |
| Heunggongvirae | 11515    |
| Chloroplastida | 8672     |
| Sangervirae    | 701      |
| Archaeplastida | 358      |
| Viruses        | 267      |
| Archaea        | 232      |
| Protista       | 144      |
| incertae sedis | 137      |
| Loebvirae      | 59       |
| Zilligvirae    | 10       |
| Trapavirae     | 8        |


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


