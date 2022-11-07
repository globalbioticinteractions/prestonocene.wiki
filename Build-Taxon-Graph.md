```bash
elton names --cache-dir=$(ELTON_DATASET_DIR) | tail -n+2 | cut -f1-7 | gzip > $(BUILD_DIR)/globi-names.tsv.gz
```

```bash
cat globi-names.tsv.gz | gunzip | wc -l
3802320
```

```bash
cat globi-names.tsv.gz | gunzip | sort | uniq | gzip > globi-names-sorted.tsv.gz
mv globi-names-sorted.tsv.gz names.tsv.gz
cat names.tsv.gz | gunzip | wc -l
189064
```

`cat names.tsv.gz | gunzip | head -n20``
```tsv
¥ret pil (Salix aurita)					09ad37b896de6432733176b0564ede08587d3a43ffbc9dc9e223a4492fe158ef
	¥ret pil x grå-p. (Salix aurita x cinerea)					09ad37b896de6432733176b0564ede08587d3a43ffbc9dc9e223a4492fe158ef
	....					028b6146dd5b346ce908fc14f48eb6fcd246c6b4e8b1876ab1bfb8651090cb5c
	028H05-P-BN-P5			Bacteria | Planctomycetes | 028H05-P-BN-P5	kingdom | phylum | class	169f551c1e35a4e0ff7f834c124f8ba9e8ed96006b29bc1ed9fe51c42e8573d4
	0319-6E2			Bacteria | Armatimonadetes | 0319-6E2	kingdom | phylum | class	169f551c1e35a4e0ff7f834c124f8ba9e8ed96006b29bc1ed9fe51c42e8573d4
	0.4 road miles					028b6146dd5b346ce908fc14f48eb6fcd246c6b4e8b1876ab1bfb8651090cb5c
	@					0660494193d843a88a31ba2ba697b6876e2a6272e8ebc054758aa73e38226371
	###					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	### ###					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	#####					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	####`					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	=					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	?					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@ @					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@@					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@@@@					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@@@@?					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@@@@@					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
	@@@@@@					07af7bb6f8e580fb28386e222117c7b426e3ec725b8c028eead05d0cd6423cc4
````



