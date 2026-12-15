# Tests

```bash
cd ~/waterscope
source venv/bin/activate
pytest test_api.py -v
```

Elasticsearch doit être lancé (`docker compose up -d`) ; l'API, elle, n'a pas besoin de tourner :
les tests utilisent le `TestClient` de FastAPI.

**32 tests**, tous au vert :

| Question | Nombre | Exemples de vérifications |
|---|---|---|
| Accueil + Q1 surface | 6 | la série existe, elle est triée par date, le filtre de fiabilité fonctionne, sans filtre il y a plus de mesures, lac inconnu → 404 |
| Q3 sécheresse | 6 | les lacs renvoyés dépassent bien le seuil, seuil plus bas → plus de lacs, sans historique → aucun lac, filtre par région, **données simulées** |
| Q5 cycle annuel | 3 | les mois sont triés de 1 à 12, lac inconnu → 404 |
| Q4 alertes | 4 | chaque alerte dépasse le seuil, seuil plus bas → plus d'alertes, mesures espacées de 31 jours au plus |
| Q2 vs-normal | 4 | la date actuelle est la dernière de la série, l'écart en % est cohérent, lac inconnu → 404 |
| Q8 anomalies | 6 | le pic d'août 2025 du Der est trouvé, sensibilité plus haute → plus d'anomalies, 400 / 404, dates au même format que la série |
| Elasticsearch et liste des lacs | 3 | santé du serveur, CRUD sur une mesure de test, position des 5 lacs |

## Remarque

Certains tests dépendent des **données** stockées (ex. « août 2025 est une anomalie du Der »).
S'ils échouent après une nouvelle ingestion, il faut d'abord vérifier si les données ont changé
avant de chercher un bug dans le code.
