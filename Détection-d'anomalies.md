# Détection d'anomalies (question avancée n° 8)

> Identifier les mesures d'un lac qui sont **anormales par rapport à son propre historique**.

## Pourquoi ?

Sur les courbes, certaines mesures sont manifestement fausses ou exceptionnelles :
- lac d'Annecy en juin 2022 : **149 ha** au lieu d'environ 2 760 ha (erreur de mesure) ;
- lac du Der en août 2025 : **5 494 ha**, bien au-dessus des autres mois d'août.

On veut qu'un programme les repère **tout seul**.

## Le modèle : Isolation Forest (scikit-learn)

C'est un modèle d'**apprentissage non supervisé** : on ne lui donne aucun exemple étiqueté
« normal » / « anormal ». Il construit des centaines d'arbres qui coupent les données au hasard.
Un point **normal** est entouré d'autres points : il faut beaucoup de coupes pour l'isoler.
Un point **anormal** est seul : il est isolé en quelques coupes.

## Les deux indicateurs donnés au modèle

On ne lui donne pas la surface brute (sinon chaque automne du Der, vidé volontairement, paraîtrait anormal).
Pour chaque mesure :

1. **Écart à la moyenne du même mois** (%) : un octobre bas est normal pour le Der, un août à 5 500 ha ne l'est pas.
2. **Variation par rapport à la mesure précédente** (%) : une chute de −90 % en un mois est suspecte.

Le modèle est **entraîné lac par lac**, sur l'historique de ce lac.

## Le paramètre `sensibilite`

C'est la `contamination` d'Isolation Forest : la **part des mesures** que l'on accepte de signaler.
Avec 0,05, environ 5 % des mesures sont signalées (6 sur 104 pour le Der) ; avec 0,15, environ 15 % (16).
Le modèle ne décide pas **combien** il y a d'anomalies, mais **lesquelles**.
`random_state=0` rend le résultat identique d'une exécution à l'autre.

## Où le trouver

| Fichier | Contenu |
|---|---|
| `anomalies_essai.py` | premier essai en ligne de commande : `python anomalies_essai.py lake_der_001` |
| `main.py` | endpoint `GET /api/waterbodies/{id}/anomalies?sensibilite=0.05` |
| `dashboard.py` | anomalies en rouge sur le nuage de points + tableau |
| `test_api.py` | 6 tests |

## Résultats (sensibilité 5 %)

| Lac | Anomalies |
|---|---|
| Lac du Der | 2017-08 (733 ha), 2018-05, 2021-02 (451 ha), 2021-03, **2025-08 (5 494 ha)**, 2025-11 |
| Lac d'Annecy | 2022-04, **2022-06 (149 ha)**, 2022-07, 2025-01, 2025-07 |

## Limites

- Le modèle repère ce qui est **inhabituel**, pas **pourquoi** : erreur de mesure (reflets, brume, eau trouble)
  ou vrai événement (vidange exceptionnelle, sécheresse). C'est à l'humain d'interpréter.
- **La mesure qui suit une erreur est aussi signalée** : à Annecy, juillet 2022 (2 128 ha, valeur normale)
  est signalé parce que la variation depuis juin (149 ha) vaut +1 325 %. Amélioration possible : calculer la
  variation par rapport à la dernière mesure **normale**.
- Avec ~100 mesures par lac, le modèle apprend sur peu de données.
- Piste non réalisée : comparer un lac **aux autres lacs** (« ce lac baisse alors que tous les autres montent »).
