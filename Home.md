# System specification

Property | Value |
--- | --- |
#CPU's | `80` |
RAM | `1T` |
OS | `Ubuntu 20.04.05 LTS (focal)` |
STORAGE | `500G`(SSD) |
Java (jre) | `openjdk 1.8.0_342` | 
Elton version | `0.12.4` |
Preston version | `0.4.5` |
Nomer version | `0.4.0` |


# Setting up environment

- Install Java JRE:
`sudo apt install openjdk-8-jre`

- Clone the repository [https://github.com/zedomel/globi-dwca-index](https://github.com/zedomel/globi-dwca-index) which contains the main script:
`git clone https://github.com/zedomel/globi-dwca-index`

- Download and install [`preston`](https://github.com/bio-guoda/preston):
```bash
sudo sh -c '(curl -L https://github.com/bio-guoda/preston/releases/download/0.4.5/preston.jar) > /usr/local/bin/preston && chmod +x /usr/local/bin/preston && preston config-manpage' && preston version
```

- Download and install [`elton`](https://github.com/globalbioticinteractions/elton):
```bash
sudo sh -c '(echo "#!/usr/bin/env sh" && curl -L https://github.com/globalbioticinteractions/elton/releases/download/0.12.4/elton.jar) > /usr/local/bin/elton && chmod +x /usr/local/bin/elton' && elton version
```

- Download and install [`nomer`](https://github.com/globalbioticinteractions/nomer):
```bash
sudo sh -c '(curl -L https://github.com/globalbioticinteractions/nomer/releases/download/0.4.0/nomer.jar) > /usr/local/bin/nomer && chmod +x /usr/local/bin/nomer && nomer install-manpage && nomer clean && nomer version'
```

# TOC

- [GBIF iDiBio Interactions from DwC-A](https://github.com/globalbioticinteractions/prestonocene/wiki/GBIF-iDiBio-Interactions-from-DwC-A)
- [Resolving Taxonomic Names of Interaction Records](https://github.com/globalbioticinteractions/prestonocene/wiki/Resolving-Taxonomic-Names-of-Interaction-Records)
- [Creating a neo4j database with interaction records]()

