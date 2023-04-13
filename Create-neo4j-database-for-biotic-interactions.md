# Create neo4j database for biotic interactions

## Installing `elton4n`

The `elton4n` is a tool to import `elton` processed datasets (`$ELTON_DATASET_DIR`) to a [neo4j](https://neo4j.com) database.
The tool is provided in the [Global Biotic Interactions (GloBI)](https://github.com/globalbioticinteractions/globalbioticinteractions/) as Java jar package.

### Requirements

- Java JDK 1.11+
- [Apache Maven](https://maven.apache.org)
- git
- [Docker engine](https://docs.docker.com/engine/install/ubuntu/)

### Download the code
```bash
git clone https://github.com/globalbioticinteractions/globalbioticinteractions.git
```
Alternatively, the source code can be download from the package releases. Example:
```bash
wget https://github.com/globalbioticinteractions/globalbioticinteractions/archive/refs/tags/v0.25.5.tar.gz
tar -zxvf v0.25.5.tar.gz
```

### Compile and generate the `elton4n` jar

```bash
mvn clean compile package -DskipTests
```

Remove the `-DskipTests` flag to execute the tests during the package compilation.
A jar file for `elton4n` will be located at: `elton4n/target/elton4n-0.25.6-SNAPSHOT.jar`. Also, a software package format for the Debian Linux distribution and its derivatives will be generated: `elton4/target/elton4n_0.25.6~SNAPSHOT_all.deb`.

The `deb` package can be installed system wide by executing:
```bash
sudo dkpg -i elton4/target/elton4n_0.25.6~SNAPSHOT_all.deb
```

To verify if everything is correct, execute the follow command and it will display the `elton4n` version installed:
```bash
elton4 -V
0.25.5@f72a9260f3cafa77a8867234f73f42abf6d4b3b0
```

## Importing interactions datasets to neo4j

After successful installation of `elton4n` we used the `import` command to import the datasets from elton cache dir (`$ELTON_DATASET_DIR`):
```bash
elton4n import -datasetDir=$ELTON_DATASET_DIR -graphDbDir=$NEO4J_DB_DIR -taxonCache=file:///$BUILD_DIR/taxonCache.tsv.gz -taxonMap=file:///$BUILD_DIR/taxonMap.tsv.gz
```

Where `ELTON_DATASET_DIR` is the location of elton tracked datasets, `NEO4J_DB_DIR` is the location where neo4j `graph.db` will be created and the `$BUILD_DIR` is the location of `taxonCache.tsv.gz` and `taxonMap.tsv.gz` generated in the [previous step](https://github.com/globalbioticinteractions/prestonocene/wiki/Building-the-Taxon-Map).


## Linking taxon names to valid taxon names in taxonCache/Map 

```bash
elton4n link -datasetDir=$ELTON_DATASET_DIR -graphDbDir=$NEO4J_DB_DIR -taxonCache=file:///$BUILD_DIR/taxonCache.tsv.gz -taxonMap=file:///$BUILD_DIR/taxonMap.tsv.gz
```

## Dump neo4j database to different formats

```bash
elton4n package -datasetDir=$ELTON_DATASET_DIR -graphDbDir=$NEO4J_DB_DIR -taxonCache=file:///$BUILD_DIR/taxonCache.tsv.gz -taxonMap=file:///$BUILD_DIR/taxonMap.tsv.gz -exportDir=./package
```

The command above will dump data in neo4j database to different formats in the `./package' directory.
```bash
ls ./package
aggregatedByStudy  all  csv  interactions.nq.gz  ncbi-link-out  sitemap  taxa  tsv
```

## neo4j installation

We used the neo4j official docker image to create a instance of neo4j data with the follow command:

```bash
docker run \
    --publish=7474:7474 --publish=7687:7687 \
    --volume=$NEO4J_DB_DIR:/data/databases/neo4j \
    neo4j
```

The neo4j database can be access through the browser at `http://localhost:7474` or using the `cypher-shell` tool.

## Next step

[Results: DwC A summary interactions](https://github.com/globalbioticinteractions/prestonocene/wiki/Results:-DwC-A-summary-interactions)