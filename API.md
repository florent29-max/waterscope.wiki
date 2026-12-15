# API FastAPI

Lancement : `uvicorn main:app --reload` → documentation interactive : http://localhost:8000/docs

L'API interroge **uniquement Elasticsearch**. Paramètre commun : `visible_min` (défaut `0.5`) =
taux minimal de pixels visibles pour qu'une mesure soit utilisée.

| Q | Endpoint | Paramètres (défaut) |
|---|---|---|
| – | `GET /` | – |
| – | `GET /api/waterbodies` (liste des lacs, pour la carte) | – |
| 1 | `GET /api/waterbodies/{id}/surface-area` | `date_debut`, `date_fin`, `visible_min` |
| 2 | `GET /api/waterbodies/{id}/vs-normal` | `visible_min` |
| 3 | `GET /api/analytics/drought-risk` | `seuil` (40), `mois` (12), `region`, `visible_min` |
| 4 | `GET /api/analytics/alerts` | `seuil` (25), `visible_min` |
| 5 | `GET /api/waterbodies/{id}/annual-cycle` | `visible_min` |
| 8 | `GET /api/waterbodies/{id}/anomalies` | `sensibilite` (0.05), `visible_min` |

Identifiants des lacs : `lake_aral_001`, `lake_mead_001`, `lake_der_001`, `lake_serre_ponson_001`,
`lake_annecy_001`.

## Question 1 – Évolution de la surface

`/api/waterbodies/lake_der_001/surface-area?date_debut=2024-01-01&date_fin=2025-01-01`

Recherche des mesures du lac (filtre sur le lac, la période et la fiabilité), triées par date.
Renvoie `nombre_mesures` et `serie` (date, surface, fiabilité). **404** si aucune donnée.

## Question 2 – Surface actuelle vs moyenne du même mois

1. Dernière mesure fiable du lac (tri par date décroissante, 1 résultat).
2. Moyenne des mesures **du même mois**, les **années précédentes**.

Renvoie la surface actuelle, la moyenne historique, le `nombre_annees` et l'`ecart_pct`.
Exemple (oct. 2026) : mer d'Aral **−17,7 %** par rapport à la moyenne de 9 ans.

## Question 3 – Lacs en forte baisse

Pour chaque lac, moyenne des **3 derniers mois** comparée à la moyenne des **mêmes 3 mois, N mois plus tôt**.
Comparer les mêmes mois évite de confondre une baisse avec la saison (le Der est vidé chaque automne).
Tout est calculé par Elasticsearch : un paquet par lac (`terms`), deux périodes (`date_range`), la moyenne de
chacune (`avg`), puis la variation en % (`bucket_script`).
Renvoie les lacs dont la baisse dépasse `seuil` %. Avec `region` (ex. `region=Grand Est`), seuls les lacs de
cette région sont étudiés.

## Question 4 – Alertes de changement rapide

Pour chaque lac, les **2 dernières mesures fiables**. Alerte si elles sont espacées de
**31 jours au plus** et si la variation (hausse **ou** baisse) dépasse `seuil` %.

## Question 5 – Cycle annuel moyen

Les mesures sont regroupées par **mois de l'année** (de 1 à 12)
→ moyenne de la surface. Montre par exemple que le Der est plein de mars à août (≈ 4 000 ha) et
vidé en octobre (≈ 2 400 ha).

## Question 8 – Détection d'anomalies

Voir [[Détection d'anomalies]]. Renvoie `nombre_mesures`, `nombre_anomalies` et la liste des anomalies
(date, surface, `ecart_mois_pct`, `variation_pct`).
**400** si `sensibilite` n'est pas entre 0 et 0,5 ; **404** si le lac a moins de 10 mesures.

## Codes de réponse

| Code | Signification |
|---|---|
| 200 | réponse normale |
| 400 | paramètre invalide (ex. `sensibilite=0.9`) |
| 404 | lac inconnu ou pas assez de données |
| 422 | paramètre du mauvais type (ex. `seuil=abc`), géré automatiquement par FastAPI |
