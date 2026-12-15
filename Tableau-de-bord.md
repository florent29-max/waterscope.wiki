# Tableau de bord Streamlit

Lancement (l'API doit tourner) : `streamlit run dashboard.py` → http://localhost:8501

Le tableau de bord **appelle l'API** avec `requests` ; il ne lit jamais Elasticsearch directement.
Streamlit relance le script à chaque interaction (choix d'un lac, curseur).

## Partie « un lac au choix »

Une liste déroulante (noms lus dans `lacs.py`), puis :

| Section | Question | Affichage |
|---|---|---|
| Évolution de la surface d'eau | 1 | courbe (`st.line_chart`), curseur pour le nombre d'années |
| Comparaison avec les années précédentes | 2 | chiffre + écart en vert/rouge (`st.metric`) |
| Cycle annuel moyen | 5 | barres de janvier à décembre (`st.bar_chart`) |
| Détection d'anomalies | 8 | nuage de points, anomalies en **rouge** + tableau, curseur « part des mesures à signaler » |

## Partie « tous les lacs »

| Section | Question | Réglages |
|---|---|---|
| Carte des lacs | – | – |
| Lacs en forte baisse | 3 | région ; curseurs : baisse minimale (5–80 %), nombre de mois (12–108) |
| Alertes : changement rapide en 30 jours | 4 | curseur : changement minimal (5–50 %) |

## Messages d'erreur

- API arrêtée → « L'API ne répond pas. Lance-la d'abord avec : uvicorn main:app --reload »
- Lac sans données → « Aucune donnée pour ce lac. »
