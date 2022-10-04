# Summary of biotic interactions found in DwC-A

The biodiversity dataset graph (**HASH**: *hash://sha256/7cd305e9d275763c96e7685847460fcc381b5c97c1460c00441f663c1788800f*) contains **65,5665** DwC-A (datasets) and a total of **** records.

**Total number of scanned records**: `669,521,504`
```bash
cat reviews.txt.bz2 | bunzip2 | grep scanned | cut -f6 | pv -l | grep -o -P "[0-9]+" | awk 'BEGIN {sum=0} {for (i = 1; i <= NF; i++) sum+=$i} END {print sum}'
669521504
```

The total number of *potential* interaction records found by `elton` is given by:
```bash
```
cat reviews.txt.bz2 | bunzip2 | grep "biotic interaction found" | wc -l

```

The *potential* interactions include all records where `elton` was able to identify the `sourceTaxon`, `targetTaxon` and the `interactionType`, but it does not means that the taxonomic names are valid names. Thus, we use `nomer` to resolve and normalize taxonomic names in the *potential* interaction records.

The final number of interactions records where `sourceTaxon` and `targetTaxon` were found in any of the taxonomic catalogue was XXXX (Y% of the total records and Z% of the *potential* interactions). 

## Summary

Number of datasets (DwC-A) | 58,504 |
---| --- |
Number of Records scanned | **713,640,623** |
Number of potential interactions* | **108,781,392** |
Number of recognized interactions** | **9,235,859** |

## The unsupported interaction types

All the unsupported interaction types that were found by `elton` (interaction types not present in RO and in the [interaction_types_mapping.csv)() mapping file) are available at [](). Here the top 20 unsupported interaction types:
```bash
cat reviews.txt.bz2 | bunzip2 | grep "unsupported interaction type" | cuf -f6 | sed "s+.*\[++g" | sed "s+\]++g" | sort | uniq -c | sort -nr | head -20
```
```tsv
```

## The recognized interaction types

The total number of records per interaction type found by `elton` is given by:
```bash
cat interactions.tsv.bz2 | bunzip2 | cut -f20 | sort | uniq -c | sort -nr
```

```tsv
```

## DwC terms used to documenting biotic interacitons

The are many different ways to document **biotic interactions** using DwC. `elton` is capable to recognize many of them, but considering the flexibility of DwC standard it may be unpractical to handle all the possibilities. Thus, biotic interactions could be documented in many different ways not recognized by `elton`, specially when expressed in *natural language* using terms such `occurrenceRemarks`.

The total number of records with *potential interactions* per DwC term/class is show bellow (it list only terms/classes indexed by `elton`).

`cat reviews.txt.bz2 | bunzip2 | grep resourceType | cut -f15 | jq -r '.context.resourceTypes'  | cut -d "|" -f1 | sed 's/^ *//g' | sort | uniq -c | sort -nr`


```tsv
```

The total number of records with *recognized interactions* (ie. **valid interactions**) per DwC term/class is show bellow (it list only terms/classes indexed by `elton`).

`cat reviews.txt.bz2 | bunzip2 | grep "biotic interaction found" |  cut -f15 | jq -r '.context.resourceTypes' | sort | uniq -c | sort -nr`


```tsv
```


