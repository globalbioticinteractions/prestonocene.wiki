# Building the Taxon Map

Once the DwC-A had been processed and the datasets had been copied to the `$ELTON_DATASET_DIR` we used `elton` to create a list of all taxon names found in the interaction records:

```bash
elton names --cache-dir=$(ELTON_DATASET_DIR) | tail -n+2 | cut -f1-7 | gzip > $(BUILD_DIR)/globi-names.tsv.gz
```

The total number of taxon names in the list:
```bash
cat globi-names.tsv.gz | gunzip | wc -l
20775918
```

The total number of unique taxon names in the list:
```bash
cat globi-names.tsv.gz | gunzip | sort | uniq | gzip > globi-names-sorted.tsv.gz
mv globi-names-sorted.tsv.gz names.tsv.gz
cat names.tsv.gz | gunzip | wc -l
1234579
```

An example of names in the list:
`cat names.tsv.gz | gunzip | head -n20`
```tsv
	*^£L					local
	£. microthecum					local
	£. pusillum					local
	¥ret pil (Salix aurita)					local
	¥ret pil x grå-p. (Salix aurita x cinerea)					local
	000 feet.					local
	000 ft. elev.					local
	000 ft.					local
	000 individuals spread over about 5 acres of low rolling dunes.					local
	000'					local
	000 plants.					local
	000 sq. ft.) along the shoreline at numerous locations around Lake Britton. Not found in deep water. Myriophyllum spicatum				local
	003).					local
	004).					local
	0.05m high					local
	00K78 (unknown orchid)					local
	011)					local
	0-20 feet from river.					local
	0.20 m tall					local
	0-24 months					local
```

## The taxonMap and taxonCache archives

In order to generate the `taxonMap` and `taxonCache` archives, which are used in the next step for mapping taxon names in the interaction recrods to a valid taxon name in a specific catalogue (e.g. GBIF backbone, CoL, ITIS, etc.), we used a modified version of [Global Biotic Interactions Taxon Graph Builder](https://github.com/globalbioticinteractions/taxon-graph-builder). We changed the [`Makefile`](/globalbioticinteractions/prestonocene/blob/main/Makefile) to include new matchers available in `elton` tool and unnecessary steps.

```bash
make all
```

At the end the `Makefile` produces two output archives: `taxonMap.tsv.gz` and `taxonCache.tsv.gz`.

The `taxonMap.tsv.gz` contains the mappings between the names in the interactions records to valid taxon names in a catalogue:
```bash
cat taxonMap.tsv.gz | gunzip | head
```

```tsv
providedTaxonId	providedTaxonName	resolvedTaxonId	resolvedTaxonName
	Aacanthocnema dobsoni	GBIF:2015393	Aacanthocnema dobsoni
	Aaosphaeria arxii	GBIF:3542987	Aaosphaeria arxii
	Aaptos aaptos	GBIF:2251089	Aaptos aaptos
	Aaptos lobata	GBIF:9404628	Aaptos lobata
	Aaptos suberitoides	GBIF:2251105	Aaptos suberitoides
	Aaronsohnia factorovskyi	GBIF:11773349	Otoglyphis factorovskyi
	Abacarus acutatus	GBIF:4544220	Abacarus acutatus
	Abacarus doctus	GBIF:7556350	Abacarus doctus
	Abacarus hystrix	GBIF:2128596	Abacarus hystrix
```

The `taxonCache.tsv.gz` provides additional data for each of valid names:
```bash
cat taxonCache.tsv.gz | gunzip | head
```

```tsv
id	name	rank	commonNames	path	pathIds	pathNames	externalUrl	thumbnailUrl
COL:3222J	Cryptoripersia trichura	species		Biota | Animalia | Arthropoda | Insecta | Hemiptera | Coccoidea | Pseudococcidae | Cryptoripersia | Cryptoripersia trichura	COL:5T6MX | COL:N | COL:RT | COL:H6 | COL:HP | COL:4YN | COL:F8D | COL:3WSG | COL:3222J	null | kingdom | phylum | class | order | superfamily | family | genus | species	https://www.catalogueoflife.org/data/taxon/3222J	
COL:3222K	Cryptoripersia tubulata	species		Biota | Animalia | Arthropoda | Insecta | Hemiptera | Coccoidea | Pseudococcidae | Cryptoripersia | Cryptoripersia tubulata	COL:5T6MX | COL:N | COL:RT | COL:H6 | COL:HP | COL:4YN | COL:F8D | COL:3WSG | COL:3222K	null | kingdom | phylum | class | order | superfamily | family | genus | species	https://www.catalogueoflife.org/data/taxon/3222K	
COL:322FD	Cryptosiphum artemisiae	species		Biota | Animalia | Arthropoda | Insecta | Hemiptera | Aphidomorpha | Aphidoidea | Aphididae | Aphidinae | Macrosiphini | Cryptosiphum | Cryptosiphum artemisiae	COL:5T6MX | COL:N | COL:RT | COL:H6 | COL:HP | COL:8PRTX | COL:8NKG4 | COL:8NKH2 | COL:8PRWH | COL:8PS4C | COL:8NQD2 | COL:322FD	null | kingdom | phylum | class | order | infraorder | superfamily | family | subfamily | tribe | genus | species	https://www.catalogueoflife.org/data/taxon/322FD	
COL:322FF	Cryptosiphum atriplicivorum	species		Biota | Animalia | Arthropoda | Insecta | Hemiptera | Aphidomorpha | Aphidoidea | Aphididae | Aphidinae | Macrosiphini | Cryptosiphum | Cryptosiphum atriplicivorum	COL:5T6MX | COL:N | COL:RT | COL:H6 | COL:HP | COL:8PRTX | COL:8NKG4 | COL:8NKH2 | COL:8PRWH | COL:8PS4C | COL:8NQD2 | COL:322FF	null | kingdom | phylum | class | order | infraorder | superfamily | family | subfamily | tribe | genus | species	https://www.catalogueoflife.org/data/taxon/322FF	
COL:322HQ	Cryptosphaeria eunomia	species		Biota | Fungi | Ascomycota | Sordariomycetes | Xylariales | Diatrypaceae | Cryptosphaeria | Cryptosphaeria eunomia	COL:5T6MX | COL:F | COL:SM | COL:J2 | COL:622VK | COL:977 | COL:3WT5 | COL:322HQ	null | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/322HQ	
COL:322JF	Cryptosphaeria pullmanensis	species		Biota | Fungi | Ascomycota | Sordariomycetes | Xylariales | Diatrypaceae | Cryptosphaeria | Cryptosphaeria pullmanensis	COL:5T6MX | COL:F | COL:SM | COL:J2 | COL:622VK | COL:977 | COL:3WT5 | COL:322JF	null | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/322JF	
COL:322JK	Cryptosphaeria subcutanea	species		Biota | Fungi | Ascomycota | Sordariomycetes | Xylariales | Diatrypaceae | Cryptosphaeria | Cryptosphaeria subcutanea	COL:5T6MX | COL:F | COL:SM | COL:J2 | COL:622VK | COL:977 | COL:3WT5 | COL:322JK	null | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/322JK	
COL:322KY	Cryptospiza reichenovii	species		Biota | Animalia | Chordata | Vertebrata | Gnathostomata | Osteichthyes | Sarcopterygii | Tetrapoda | Amniota | Aves | Passeriformes | Estrildidae | Cryptospiza | Cryptospiza reichenovii	COL:5T6MX | COL:N | COL:CH2 | COL:8V4V3 | COL:8V4V5 | COL:8VVWB | COL:8VSMX | COL:9CK8W | COL:8VLBH | COL:V2 | COL:3RL | COL:623Q5 | COL:3WT8 | COL:322KY	null | kingdom | phylum | subphylum | infraphylum | null | null | megaclass | superclass | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/322KY	
COL:322N3	Cryptosporella alni-cordatae	species		Biota | Fungi | Ascomycota | Sordariomycetes | Diaporthales | Gnomoniaceae | Cryptosporella | Cryptosporella alni-cordatae	COL:5T6MX | COL:F | COL:SM | COL:J2 | COL:34H | COL:623KC | COL:3WTC | COL:322N3	null | kingdom | phylum | class | order | family | genus | species	https://www.catalogueoflife.org/data/taxon/322N3
```

## Next step

[Create neo4j database for biotic interactions](https://github.com/globalbioticinteractions/prestonocene/wiki/Create-neo4j-database-for-biotic-interactions)

