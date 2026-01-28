# TP Hadoop – Installation d’un cluster avec Docker

## Étudiante
- Nom : Laila Benabderrassoul

## Objectifs
- Installer un cluster Hadoop avec Docker
- Démarrer Hadoop et YARN
- Manipuler le système de fichiers HDFS

## Environnement
- OS : Ubuntu
- Docker
- Image Docker : yassern1/hadoop-spark-jupyter:1.0.3

## Architecture
- hadoop-master (NameNode, ResourceManager)
- hadoop-slave1 (DataNode)
- hadoop-slave2 (DataNode)

## Étapes réalisées
1. Création du réseau Docker
2. Création des conteneurs Hadoop
3. Démarrage de Hadoop et YARN
4. Accès aux interfaces Web
5. Manipulation des commandes HDFS
6. Téléchargement et stockage d’un fichier dans HDFS

## Commandes principales
```bash
docker network create hadoop

docker run -itd --name hadoop-master ...
docker run -itd --name hadoop-slave1 ...
docker run -itd --name hadoop-slave2 ...

./start-hadoop.sh

hdfs dfs -mkdir input
hdfs dfs -put purchases.txt input/
hdfs dfs -chmod 777 input/purchases.txt
hdfs dfs -mv input/purchases.txt .
hdfs dfs -get purchases.txt achat.txt

hdfs dfs -mkdir web_input
hdfs dfs -put alice.txt web_input

