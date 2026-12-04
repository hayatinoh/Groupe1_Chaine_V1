# Données Sentinel-1 pour Safi

## Images du cas pilote

Les deux images proviennent de la collection `COPERNICUS/S1_GRD`
de Google Earth Engine.

| Date | Rôle | Fichier attendu |
| --- | --- | --- |
| 2 décembre 2025 | Image avant la crue | `Safi_S1A_20251202_avant.tif` |
| 14 décembre 2025 | Image du jour de la crue | `Safi_S1A_20251214_jour_crue.tif` |

## Reproduire les exports

1. Ouvrir le script [01_export_gee.js](../src/01_export_gee.js).
2. Copier le code dans le Code Editor de Google Earth Engine.
3. Exécuter le script et lancer les deux exports dans l’onglet Tasks.
4. Récupérer les GeoTIFF dans le dossier `Safi_Sentinel1` de Google Drive.

## Contrôles avant traitement

Vérifier dans QGIS que chaque GeoTIFF contient les deux bandes attendues
(VV puis VH), que les deux images sont sur la même grille et que les
valeurs NoData sont correctement reconnues.

Les GeoTIFF sont conservés dans Google Drive.
