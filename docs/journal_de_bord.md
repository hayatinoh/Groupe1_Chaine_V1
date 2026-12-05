# Journal de bord — Safi

| Date | Travail effectué | État et suite |
| --- | --- | --- |
| 28/11/2026 | Deux exports Sentinel-1 avant et jour de crue signalés comme téléchargés. | Bandes, grille et NoData à contrôler sur les fichiers. |
| 04/12/2026 | Dépôt créé. La documentation des données figure dans `data/README.md`. Notebook de contrôle et de calcul des différences préparé. | Exécuter sur les deux GeoTIFF puis consigner le résultat et les anomalies. |

Après l’exécution, noter les versions de Python et des bibliothèques, les contrôles passés, le nombre de pixels communs valides et les sorties produites. Le notebook est la première partie de la chaîne. Les masques, la partition par événement, les modèles et leur évaluation seront documentés au fur et à mesure.


*****Les images Sentinel‑1 du 2 et du 14 décembre 2025 ont été contrôlées et présentent la même grille en EPSG:32629, avec un pas de 10 m. Les différences de rétrodiffusion (14 décembre moins 2 décembre) ont été calculées pour VV et VH. Chaque carte compte 2 173 549 pixels valides (99,55 %). Les GeoTIFF et le rapport controle_safi.json ont été enregistrés dans Safi_Sentinel1_resultats.
*****À Bab Chaâba, l’inspection visuelle des cartes du 14 décembre moins le 2 décembre 2025 révèle des baisses localisées de rétrodiffusion en VV et en VH. Leur concordance spatiale reste à vérifier au même cadrage. L’attribution de ces changements à l’inondation nécessite une confrontation aux images d’origine et aux observations indépendantes.





Repère	ΔVV	ΔVH
Marché de Bab Chaâba — point situé à la porte	+10,01 dB	+2,15 dB
Avenue Bir Anzarane — adresse repère	+11,04 dB	+7,66 dB
Grande mosquée de la médina	+8,09 dB	−6,99 dB


Ce que tu peux écrire dans ton journal. Le signal VV augmente aux trois repères. En VH, il augmente à Bab Chaâba et sur l’avenue Bir Anzarane, tandis qu’il diminue à la grande mosquée. Ces mesures décrivent trois pixels. La présence d’eau dans chacun de ces pixels au moment du passage satellite reste à établir.
