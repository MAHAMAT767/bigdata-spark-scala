# Big Data — Spark, Scala et SQL

**Master 2 Informatique de Gestion | UCAO Dakar**
Auteur : Mahamat Haroun Ibrahim

---

## Description

Ce projet couvre les fondamentaux du Big Data : theorie sur l ecosysteme Hadoop et pratique avec Apache Spark en Scala et Spark SQL.

---

## Contenu

### Partie 1 — Theorie

- Definition et les 5 V du Big Data
- Ecosysteme Hadoop : HDFS, MapReduce, YARN
- Traitement Batch vs Streaming
- Apache Spark vs Hadoop MapReduce
- Formats de stockage : CSV, Parquet, Avro

### Partie 2 — Pratique Spark / Scala

- Lecture d un fichier CSV avec inference de schema
- Transformation : ajout de colonne calculee (montant = quantite * prix_unitaire)
- Agregation : chiffre d affaires total par pays
- Filtrage et tri
- Spark SQL : Top 3 produits, CA par mois, jointures

---

## Dataset

Le fichier `ventes.csv` contient 36 transactions avec les champs suivants :

| Champ | Type | Description |
|-------|------|-------------|
| id_vente | Integer | Identifiant de la vente |
| date_vente | Date | Date de la transaction |
| pays | String | Pays de la vente |
| produit | String | Nom du produit |
| quantite | Integer | Quantite vendue |
| prix_unitaire | Double | Prix unitaire |

---

## Technologies

- Apache Spark
- Scala 2.12
- Spark SQL
- Jupyter Notebook (kernel Scala / Almond)

---

## Execution

Pour executer ce notebook, vous avez besoin d un kernel Scala pour Jupyter.
Installation avec Almond :

```bash
coursier launch --fork almond -- --install
jupyter notebook BigData_Spark_Scala.ipynb
```

---

## Auteur

Mahamat Haroun Ibrahim
Master 2 Informatique de Gestion — UCAO Dakar
mottiharoun3@icloud.com
https://github.com/MAHAMAT767
