# Summary Statistics

## Filter interaction with both `sourceTaxa` and `targetTaxa` normalized:
`cat interactions-translate.tsv.bz2 | bunzip2 | cut -f1-7,11,21 |  awk 'BEGIN{OFS=FS="\t"}{gsub("#","",$1); gsub("#","",$4); print}' | sed 's/#/\t/g' | awk -F$'\t' '{if (NF>=23) { print $0}}' | bzip2 -c > interactions-translate-norm.tsv.bz2`

**Original number of interactions records**: 15,248,481
`cat interactions-short.tsv.bz2 | bunzip2 | wc -l`

**Number of interactions records after taxonomic normalization:** 7,947,822 (52%)
`cat interactions-translate-norm.tsv.bz2 | bunzip2 | wc -l`

## Interaction Types

**Counting interaction types**:
`cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f3 | sort | uniq -c | sort -nr`

|Interaction Type|Count|%|
|----------------|-----|-|
|interactsWith|6959537|87.5|
|hasHost|551458|7.0|
|adjacentTo|431129|5.4|
|ectoparasiteOf|2965|<<1|
|hostOf|1535|<<1|
|hasParasite|596|<1|
|parasiteOf|510|<1|
|visitsFlowerOf|41|<<1|
|hyperparasiteOf|29|<<1|
|visits|12|<<1|
|eats|8|<<1|
|eatenBy|1|<<1|

## Interactions by taxonomic ranks

### Preparing files

- `sourceTaxon`:
```bash
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f14 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f12 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks > /tmp/paths.tsv
```

- `targetTaxon`:
```bash
cat interactions-aux.tsv.bz2 | bunzip2 | cut -f20 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-aux.tsv.bz2 | bunzip2 | cut -f22 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks >> /tmp/paths.tsv
```

```tsv
```


### Kingdom

`cat /tmp/paths.tsv | grep "kingdom" | sort | uniq -c | sort -nr`


| Kingdom | Count | % |
|---------|-------|---|

### Phylum

`cat /tmp/paths.tsv | grep "phylum" | sort | uniq -c | sort -nr`


```tsv
```

### Class

`cat /tmp/paths.tsv | grep "class" | sort | uniq -c | sort -nr`


```tsv
```

### Order

`cat /tmp/paths.tsv | grep "order" | sort | uniq -c | sort -nr`


```tsv
```


### Family

`cat /tmp/paths.tsv | grep "family" | sort | uniq -c | sort -nr`


```tsv
```


### Genus

`cat /tmp/paths.tsv | grep "genus" | sort | uniq -c | sort -nr`


```tsv
```


### Species

`cat /tmp/paths.tsv | grep "species" | sort | uniq -c | sort -nr`


```tsv
```

# Creating a postgres database 


## Database schema: `entrypoint.sql`
```sql
CREATE TABLE taxon (
   id SERIAL PRIMARY KEY,
   kingdom varchar(20),
   phylum varchar(50),
   class varchar(50),
   order varchar(50),
   family varchar(50),
   genus varchar(50),
   species varchar(100)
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
  lat double,
  lng double,
  locality text,
  geom POINT
)

CREATE INDEX kingdom_hash_idx ON interactions(kingdom) USING hash;
CREATE INDEX phylum_hash_idx ON interactions(phylum) USING hash;
CREATE INDEX class_hash_idx ON interactions(class) USING hash;
CREATE INDEX order_hash_idx ON interactions(order) USING hash;
CREATE INDEX family_hash_idx ON interactions(family) USING hash;
CREATE INDEX genus_hash_idx ON interactions(genus) USING hash;
CREATE INDEX species_hash_idx ON interactions(species) USING hash;

CREATE INDEX source_taxon_hash_idx ON interactions(source_taxon) USING hash;
CREATE INDEX source_taxon_btree_idx ON interactions(source_taxon) USING btree;
CREATE INDEX target_taxon_hash_idx ON interactions(target_taxon) USING hash;
CREATE INDEX target_taxon_btree_idx ON interactions(target_taxon) USING btree;
CREATE INDEX interaction_type_idx ON interactions(interaction_type);
```

## Initialize postgres

`docker run postgis -v ./data:/... -p 5433:5432 -e ...`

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



