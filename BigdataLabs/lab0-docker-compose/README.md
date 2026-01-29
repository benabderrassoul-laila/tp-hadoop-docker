# Lab0 – Installation d’un cluster Hadoop avec Docker Compose

## Objectif
Déployer un cluster Hadoop composé d’un nœud maître et de deux nœuds esclaves
en utilisant Docker Compose, puis manipuler un dataset sur HDFS.

## Outils utilisés
- Ubuntu
- Docker
- Docker Compose
- Image Docker : yassern1/hadoop-spark-jupyter:1.0.3
- Apache Hadoop

## Architecture du cluster
- hadoop-master : NameNode, ResourceManager
- hadoop-slave1 : DataNode
- hadoop-slave2 : DataNode

## Dataset
- purchases.txt
- Le dataset est monté dans le conteneur via un volume Docker
- Chemin dans le conteneur : /shared_volume

## Lancement du cluster
```bash
docker-compose up -d
docker exec -it hadoop-master bash
./start-hadoop.sh
