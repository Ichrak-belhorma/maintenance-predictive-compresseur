# Maintenance prédictive d'un compresseur industriel

**Question :** peut-on repérer automatiquement la panne d'un compresseur en regardant seulement ses capteurs ?

Projet en cours.

## Les données

MetroPT-3 : 1,5 million de mesures prises sur le compresseur d'une rame de métro, de février à août 2020 (15 capteurs, environ une mesure toutes les 10 secondes). Les dates des quatre pannes viennent des rapports de l'entreprise et sont dans `data/pannes.csv`.

Source : Davari, N., Veloso, B., Ribeiro, R. et Gama, J. (2021). *MetroPT-3 Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5VW3R (licence CC BY 4.0)

## Avancement

- [x] 1. Découvrir les données
- [x] 2. Résumer les mesures par heure avec SQL
- [ ] 3. Détecter les pannes : règle simple, puis Isolation Forest
- [ ] 4. Évaluer : pannes repérées et fausses alertes
- [ ] 5. Tableau de bord Power BI

## Lancer le projet

```
pip install -r requirements.txt
jupyter notebook
```

Ouvrir ensuite `notebooks/01_decouvrir_les_donnees.ipynb`. Il télécharge les données tout seul la première fois.
