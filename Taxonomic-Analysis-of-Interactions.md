# Interaction Types

**Counting interaction types**:
```bash
cat interactions.tsv.gz | gunzip | cut -f39 | sort | uniq -c | sort -nr
7751661 interactsWith
1302033 coOccursWith
 854006 hasHost
 601609 epiphyteOf
  59902 parasiteOf
  52220 kills
  36706 ectoparasiteOf
  17995 visitsFlowersOf
  16008 symbiontOf
   3072 createsHabitatFor
   2146 mutualistOf
    879 preysOn
    445 eats
    254 visits
     31 parasitoidOf
     30 providesNutrientsFor
     30 pathogenOf
     16 hyperparasiteOf
      9 pollinates
```

# Interactions by taxonomic ranks

### Preparing files

- `sourceTaxon`:
```bash
cat interactions-taxon.tsv.bz2 | bunzip2 | cut -f59 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-taxon.tsv.bz2 | bunzip2 | cut -f61 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks > /tmp/paths.tsv
```

- `targetTaxon`:
```bash
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f69 | sed 's/\s*|\s*/\n/g' > /tmp/ranks.tsv
cat interactions-translate-norm.tsv.bz2 | bunzip2 | cut -f71 | sed 's/\s*|\s*/\n/g' | paste - /tmp/ranks >> /tmp/paths.tsv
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

```bash
cat paths.tsv | egrep "\bkingdom\b" | sort | uniq -c | sort -nr
23284660 Plantae	kingdom
3448523 Animalia	kingdom
1249953 Fungi	kingdom
 167476 Bacteria	kingdom
 155683 Viridiplantae	kingdom
  78324 Metazoa	kingdom
  65342 Chromista	kingdom
  17740 Protozoa	kingdom
   5045 incertae sedis	kingdom
   2857 Viruses	kingdom
    681 Archaea	kingdom
    190 Orthornavirae	kingdom
     17 Bamfordvirae	kingdom
     16 Heunggongvirae	kingdom
     10 Shotokuvirae	kingdom
```

| Kingdom | Count | % |
|---------|-------|---|
|Plantae + Viridiplantae|23440343|82.3%|
|Animalia + Metazoa|3526847|12.4%|
|Fungi + Chromista|1315295|4.6%|
|Bacteria|167476|0.6%|
|Protozoa|17740|<1%|
|incertae sedis|5045|<1%|
|Viruses|3090|<1%|
|Archaea|681|<%1|
|**TOTAL**|**28476517**|**100%**|


```python
from sys import argv
import pandas as pd


def getKingdom(df, ranks_col, paths_col, kingdom_col):
    ranks = df[ranks_col].str.split(r'\s*\|\s*', expand=True)
    paths = df[paths_col].str.split(r'\s*\|\s*', expand=True)

    kingdoms = paths[ranks == 'kingdom']
    kingdoms = kingdoms.bfill(axis=1).iloc[:,0]
    kingdoms.name = kingdom_col

    return kingdoms


df = pd.read_csv(argv[1], sep='\t', header=None, names=[
    'interactionType', 'sourceTaxonName', 'sourcePaths', 'sourceRanks',
    'targetTaxonName', 'targetPaths',  'targetRanks'])

df = df.join(getKingdom(df, 'sourceRanks', 'sourcePaths', 'sourceKingdom'))
df = df.join(getKingdom(df, 'targetRanks', 'targetPaths', 'targetKingdom'))
df.to_csv(argv[2], sep='\t', header=False, index=False)
```
