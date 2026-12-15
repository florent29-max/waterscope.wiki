# Installation et lancement

## Prérequis

- **Docker Desktop** (sous Windows : avec l'intégration WSL2 activée)
- **Python 3.14**
- Un compte gratuit sur le **Copernicus Data Space Ecosystem** et un client OAuth Sentinel Hub
  (identifiant + secret)

## Installation

```bash
git clone https://github.com/florent29-max/waterscope.git
cd waterscope
./setup_environment.sh
```

Le script est **idempotent** (on peut le relancer sans risque). Il :
1. vérifie que Docker est installé (et propose de l'installer sous Linux) ;
2. crée le dossier `logs` ;
3. crée le fichier `.env` s'il n'existe pas ;
4. lance Elasticsearch et Kibana ;
5. crée l'environnement Python `venv` et installe `requirements.txt` ;
6. crée l'index `waterbody_stats` (avec `base.py`).

Il faut ensuite écrire ses identifiants dans `.env` :

```
SENTINEL_CLIENT_ID=...
SENTINEL_CLIENT_SECRET=...
```

> ⚠️ `.env` contient un secret : il est exclu de git (`.gitignore`) et de l'image Docker (`.dockerignore`).

## Lancement (à chaque session)

1. Lancer **Docker Desktop**.
2. Terminal 1 :
   ```bash
   cd ~/waterscope
   docker compose up -d
   source venv/bin/activate
   uvicorn main:app --reload
   ```
   → API : http://localhost:8000/docs
3. Terminal 2 :
   ```bash
   cd ~/waterscope
   source venv/bin/activate
   streamlit run dashboard.py
   ```
   → tableau de bord : http://localhost:8501
4. Kibana : http://localhost:5601

## Ingestion des données

| Je veux… | Commande |
|---|---|
| ingérer tous les lacs (de 2017 au dernier mois complet) | `docker compose run --rm ingestion` |
| ingérer un seul lac | `docker compose run --rm ingestion python ingestion.py lake_der_001` |
| ingérer un lac sur une période | `python ingestion.py lake_der_001 2017-01-01 2024-10-01` (fin exclue) |
| reconstruire l'image après une modification du code | `docker compose build ingestion` |

Les journaux sont écrits dans `logs/waterscope.log`.

## Ajouter un lac

1. Dessiner un rectangle autour du lac sur https://geojson.io et noter ses coordonnées.
2. Ajouter une ligne dans `lacs.py` :
   ```python
   {"id": "lake_annecy_001", "nom": "Lac d'Annecy", "region": "Auvergne-Rhone-Alpes", "bbox": [6.113, 45.786, 6.268, 45.905]},
   ```
   (`bbox` = `[longitude min, latitude min, longitude max, latitude max]`)
3. Ingérer ce lac : `docker compose build ingestion` puis
   `docker compose run --rm ingestion python ingestion.py lake_annecy_001`.

Le lac apparaît automatiquement dans l'API et dans la liste du tableau de bord.

## Problèmes fréquents

| Symptôme | Cause | Solution |
|---|---|---|
| `Connection refused` sur le port 9200 | Elasticsearch n'est pas lancé | lancer Docker Desktop puis `docker compose up -d` |
| `command 'docker' not found` dans WSL | Docker Desktop est fermé | le lancer et attendre « Engine running » |
| « L'API ne répond pas » dans Streamlit | uvicorn n'est pas lancé | `uvicorn main:app --reload` dans un autre terminal |
| le tableau de bord affiche « Aucune donnée » | un autre programme occupe le port 8000 | `docker ps` pour le trouver, puis `docker stop <nom>` |
| `pytest: command not found` | venv non activé ou mauvais dossier | `cd ~/waterscope && source venv/bin/activate` |
