# Cartographie post-crue à Safi avec Sentinel-1

Projet de groupe — FormaSIG, module 6, séance 4.

## Objectif

Comparer U-Net et Random Forest pour délimiter les zones inondées à
partir d’images radar Sentinel-1, puis appliquer les deux modèles à Safi.

## Données

Le premier cas de travail utilise deux exports GeoTIFF des 2 et 14
décembre 2025. Chaque export est prévu avec deux bandes, VV et VH.
Les bandes, l’alignement des pixels et les valeurs NoData doivent
être vérifiés sur les fichiers.

## Organisation prévue

- `src/` — scripts d’export, de contrôle et de traitement.
- `data/` — inventaire des images et instructions d’accès aux données.
- `docs/` — fiche de traitement et journal de bord.
- `requirements.txt` — dépendances Python de la chaîne locale.

## Avancement

Les exports Sentinel-1 de Safi ont été téléchargés. La prochaine
étape est de vérifier les GeoTIFF avant de calculer les différences
VV et VH. L’entraînement et l’évaluation des modèles restent à faire.
