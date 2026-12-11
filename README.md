# Plant_Biodiversity_Project

Projet d'analyse de données biologiques reproductible réalisé dans le cadre du **TP1** avec **Git**, **GitHub** et **Jupyter**.

## Objectif du projet
Créer un projet reproductible d'analyse de données écologiques et biologiques sur cinq espèces végétales (`Olea europaea`, `Quercus ilex`, `Cedrus atlantica`, `Juniperus oxycedrus`, `Pinus halepensis`) réparties sur quatre sites (`Site A`, `Site B`, `Site C`, `Site D`).

## Structure du dépôt
- `data/` : Données brutes au format CSV (`plant_data.csv`)
- `notebooks/` : Notebook Jupyter documenté (`analyse.ipynb`)
- `results/` : Tableaux de statistiques descriptives et résultats exportés
- `figures/` : Graphiques générés lors de l'analyse
- `README.md` : Présentation et documentation du projet

## Variables du jeu de données
- `Species` : Espèce végétale (catégorielle)
- `Site` : Site d'échantillonnage (catégorielle)
- `Temperature` : Température (numérique)
- `Rainfall` : Précipitations (numérique)
- `Height` : Hauteur de la plante (numérique)
- `Leaf_area` : Surface foliaire (numérique)
- `Biomass` : Biomasse (numérique)