# WaterScope – Wiki

**WaterScope** surveille la surface d'eau de lacs et de réservoirs à partir des images du satellite **Sentinel-2**.
Projet IA de Bachelor 3 – IPSA.

Chaque mois, pour chaque lac, on mesure la surface d'eau visible depuis l'espace, on la stocke dans
Elasticsearch, puis on répond à des questions : *le lac baisse-t-il ? est-ce normal pour la saison ?
y a-t-il une mesure anormale ?*

## Pages

1. [[Architecture]] – les briques du projet et le trajet des données
2. [[Installation et lancement]] – installer, lancer, ajouter un lac
3. [[Mesure de la surface]] – comment on calcule la surface d'eau avec le NDWI
4. [[Elasticsearch et Kibana]] – le stockage et la visualisation des mesures
5. [[API]] – les 8 endpoints FastAPI (questions 1 à 5 et 8)
6. [[Tableau de bord]] – l'interface Streamlit
7. [[Détection d'anomalies]] – le machine learning (Isolation Forest)
8. [[Tests]] – les 32 tests Pytest
9. [[Résultats et limites]] – ce que montrent les données, et ce qui reste imparfait

## Le projet en chiffres

| | |
|---|---|
| Lacs suivis | 5 (mer d'Aral, Lake Mead, lac du Der, Serre-Ponçon, lac d'Annecy) |
| Période | 2017 → 2026, une mesure par mois |
| Mesures stockées | 562 |
| Endpoints de l'API | 8 |
| Tests Pytest | 32 |
| Conteneurs Docker | 3 (Elasticsearch, Kibana, ingestion) |

## Le plan suivi (4 mois)

- **Mois 1** : environnement automatisé, ingestion d'un lac, visualisation Kibana
- **Mois 2-3** : API FastAPI répondant aux questions 1 à 5, testée avec Pytest
- **Mois 4** : tableau de bord Streamlit et question avancée n° 8 (détection d'anomalies par machine learning)
