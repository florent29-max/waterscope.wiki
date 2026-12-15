# Elasticsearch et Kibana

## Elasticsearch

Base de données orientée documents (JSON), lancée dans Docker sur http://localhost:9200.

- Index : **`waterbody_stats`** (0 réplique, un seul nœud)
- Champs : `waterbody_id` (keyword), `name` (text), `timestamp` (date), `surface_area_hectares` (float),
  `water_fraction` (float), `valid_pixel_ratio` (float), `geometry` (geo_shape)
- Identifiant d'un document : `{waterbody_id}_{AAAA-MM}` → pas de doublon si on ré-ingère

Quelques commandes utiles :

```bash
curl localhost:9200/waterbody_stats/_count          # nombre de documents (562)
curl localhost:9200/waterbody_stats/_doc/lake_der_001_2025-08   # un document
```

L'API demande à Elasticsearch les mesures fiables d'un lac, triées par date, puis fait les calculs
(moyennes, variations) en Python. Pour la question 3, c'est Elasticsearch qui calcule, avec les agrégations
`terms`, `date_range`, `avg` et `bucket_script`. Voir [[API]].

Le fichier `base.py` contient la connexion, le test de santé du serveur, la création de l'index et les
opérations de base sur une mesure (enregistrer, lire, modifier, supprimer).

## Kibana

Interface web sur http://localhost:5601 (en local, pas le site Elastic Cloud).

- **Data view** « Surfaces d'eau » sur l'index `waterbody_stats`, champ de temps `timestamp`
- **Dashboard** « WaterScope - Mer d'Aral » : surface au cours du temps
- Pour comparer les lacs : graphique Lens, axe X = `timestamp` (intervalle minimal **Mois**),
  axe Y = moyenne de `surface_area_hectares`, découpage (*breakdown*) par `waterbody_id`
  (5 valeurs, décocher « Other »)
