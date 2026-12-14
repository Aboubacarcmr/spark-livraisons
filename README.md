# Étude Spark : ventes et livraisons

Dans ce TP, j'analyse les commandes, les livraisons et les traces GPS d'une entreprise de vente en ligne. Le notebook utilise PySpark avec un `spark-master`, un worker et JupyterLab dans Docker.

Les données du cours ne sont pas incluses dans ce dépôt. Il faut les placer dans le dossier `data/` en gardant la structure fournie.

## Lancer le projet

```bash
docker compose up --build -d
```

Ensuite, ouvrir `http://localhost:8888` et lancer le notebook `notebooks/exercice_livraisons.ipynb`.

Le master Spark est visible sur `http://localhost:8080` et l'historique des applications sur `http://localhost:18080`.

Pour arrêter le projet :

```bash
docker compose down
```
