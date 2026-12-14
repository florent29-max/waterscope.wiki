# Résultats et limites

## Ce que montrent les données (2017 – 2026)

| Lac | Observation |
|---|---|
| **Mer d'Aral** | octobre 2026 : **−17,7 %** par rapport à la moyenne des octobres sur 9 ans ; −15,4 % en 5 ans |
| **Lake Mead** | −11,4 % en un an (fin 2026) |
| **Lac du Der** | vrai **cycle de réservoir** : plein de mars à août (≈ 4 000 ha), vidé en octobre (≈ 2 400 ha) |
| **Serre-Ponçon** | octobre 2026 : +9,2 % par rapport à la moyenne de 9 ans |
| **Lac d'Annecy** | mesures fiables ≈ 2 600 – 2 950 ha pour une surface réelle de 2 760 ha (validation) |

## Coût

Tout l'historique des 5 lacs a consommé environ **930 unités** de traitement Sentinel Hub,
sur un quota gratuit de 30 000 par mois (≈ 3 %).

## Limites

- **Rectangles** : chaque lac est décrit par un rectangle, qui inclut un peu de terre et d'autres plans d'eau.
- **Erreurs NDWI** : certains mois sont faux même par ciel dégagé (reflets, eau trouble, brume) ;
  ex. Annecy juin 2025 : 897 ha avec une fiabilité de 100 %.
- **Hiver** : beaucoup de mois sont écartés à cause des nuages ou de la glace.
- **Une mesure par mois** : un événement très court peut passer inaperçu.
- **Alertes (Q4)** : une seule mesure aberrante peut déclencher une fausse alerte.
- **Moins de 10 ans** : les premières images exploitables datent de début 2017 (9 ans d'historique).

## Améliorations possibles

- Utiliser le **contour exact** de chaque lac au lieu d'un rectangle
- **Ingestion planifiée** chaque mois (cron)
- Comparer chaque lac **aux autres lacs** dans la détection d'anomalies
- Ajouter une **région** à chaque lac pour filtrer
