# Architecture

```
                 ┌──────────────────────────── Docker ────────────────────────────┐
 Sentinel Hub    │  ingestion.py      Elasticsearch (9200)        Kibana (5601)    │
 (Copernicus) ──>│  (conteneur) ───>  index waterbody_stats ───>  graphiques       │
 Statistical API │                          │                                     │
                 └──────────────────────────┼─────────────────────────────────────┘
                                            v
                                  API FastAPI (main.py, port 8000)
                                            │
                                            v
                              Tableau de bord Streamlit (dashboard.py, port 8501)
```

## Les briques

| Brique | Rôle | Fichier |
|---|---|---|
| **Sentinel Hub** (Copernicus Data Space Ecosystem) | fournit les statistiques des images Sentinel-2 | – |
| **Ingestion** | demande à Sentinel Hub la fraction d'eau de chaque lac, mois par mois, et l'enregistre | `ingestion.py`, `sentinel.py`, `lacs.py` |
| **Elasticsearch 8.11** | base de données : on n'y stocke que les **résultats** (pas les images) | `docker-compose.yml` |
| **Kibana 8.11** | visualisation rapide des mesures | `docker-compose.yml` |
| **API FastAPI** | répond aux questions en interrogant **uniquement Elasticsearch** | `main.py` |
| **Streamlit** | tableau de bord qui appelle l'API | `dashboard.py` |
| **Pytest** | tests automatiques de l'API | `test_api.py` |

## Pourquoi cette séparation ?

- **On ne télécharge pas d'images** : la *Statistical API* calcule directement la moyenne sur la zone.
  On ne reçoit que quelques nombres par mois, ce qui est rapide et consomme peu de quota.
- **L'API ne parle jamais à Sentinel Hub** : elle lit Elasticsearch. Elle répond donc en quelques
  millisecondes et ne consomme aucun quota.
- **Le tableau de bord ne lit pas Elasticsearch** : il passe par l'API. Aucun calcul n'est fait deux fois.

## Les 3 conteneurs Docker

| Service | Image | Lancement |
|---|---|---|
| `elasticsearch` | `elasticsearch:8.11.0` (1 Go de RAM, sécurité désactivée, volume `es_data`) | `docker compose up -d` |
| `kibana` | `kibana:8.11.0` | `docker compose up -d` |
| `ingestion` | image Python 3.14 construite par le `Dockerfile` | à la demande : `docker compose run --rm ingestion` |

Le service `ingestion` a un **healthcheck** : il attend qu'Elasticsearch réponde avant de démarrer.
Il est dans un **profil** : il ne se lance pas avec `docker compose up`, seulement quand on le demande.
Le fichier `.env` (secret) est passé au conteneur avec `env_file` mais **n'est jamais copié dans l'image**
(`.dockerignore`).

## Le document stocké pour chaque mesure

Index `waterbody_stats`, un document par lac et par mois, identifiant `{lac}_{AAAA-MM}` :

```json
{
  "waterbody_id": "lake_der_001",
  "name": "Lac du Der-Chantecoq",
  "timestamp": "2025-08-01T00:00:00Z",
  "surface_area_hectares": 5494.2,
  "water_fraction": 0.31,
  "valid_pixel_ratio": 0.54,
  "geometry": { "type": "Polygon", "coordinates": [...] }
}
```

Grâce à cet identifiant, **relancer l'ingestion remplace** les mesures au lieu de les dupliquer.
