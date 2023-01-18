```bash
elton names --cache-dir=$(ELTON_DATASET_DIR) | tail -n+2 | cut -f1-7 | gzip > $(BUILD_DIR)/globi-names.tsv.gz
```

```bash
cat globi-names.tsv.gz | gunzip | wc -l
20775918
```

```bash
cat globi-names.tsv.gz | gunzip | sort | uniq | gzip > globi-names-sorted.tsv.gz
mv globi-names-sorted.tsv.gz names.tsv.gz
cat names.tsv.gz | gunzip | wc -l
1234579
```

`cat names.tsv.gz | gunzip | head -n20``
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
````



