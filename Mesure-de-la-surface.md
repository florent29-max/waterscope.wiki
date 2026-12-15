# Mesure de la surface d'eau

## Le principe

Le satellite **Sentinel-2** photographie chaque endroit de la Terre tous les 5 jours environ, dans
plusieurs « bandes » de lumière. L'eau a une signature particulière : elle **renvoie le vert** mais
**absorbe le proche infrarouge**.

## L'indice NDWI

Pour chaque pixel (environ 100 m × 100 m ici) :

```
NDWI = (B03 − B08) / (B03 + B08)
```

- `B03` = bande verte, `B08` = bande proche infrarouge
- **NDWI > 0.2 → le pixel est de l'eau** (1), sinon ce n'est pas de l'eau (0)

## Le masque des nuages

Un nuage cache le lac. Sentinel-2 fournit une classification de chaque pixel (bande `SCL`).
On ne garde que les classes **4, 5, 6 et 7** (végétation, sol nu, eau, nuage de faible probabilité) ;
les autres pixels (nuages, ombres, neige…) sont **ignorés**.

On ne prend aussi que les images couvertes à moins de **20 % de nuages** (`maxCloudCoverage`).

## Le calcul (dans `ingestion.py`)

On envoie à la **Statistical API** :
- la zone (un rectangle autour du lac),
- un petit programme, l'**evalscript**, qui calcule l'eau pixel par pixel,
- la période et l'intervalle : **un résultat par mois** (`P1M`).

Sentinel Hub renvoie pour chaque mois la **moyenne** de la sortie « eau » (0 ou 1) sur les pixels visibles,
c'est-à-dire la **fraction d'eau** de la zone. Ensuite :

```
surface du rectangle (ha) = (Δlat × 111,32 km) × (Δlon × 111,32 km × cos(latitude moyenne)) × 100
surface d'eau (ha)        = fraction d'eau × surface du rectangle
```

On enregistre aussi le **taux de pixels visibles** (`valid_pixel_ratio`) : 1 = ciel dégagé, 0 = tout est caché.

## La fiabilité

On **enregistre toutes les mesures** mais l'API **filtre à la lecture** : par défaut on ne garde que les mois
où au moins **50 %** des pixels sont visibles (paramètre `visible_min`). Les mois d'hiver (nuages, neige,
glace) sont souvent écartés.

## Validation

Pour le **lac d'Annecy**, dont la surface réelle est connue (≈ 2 760 ha), les mois fiables donnent
**2 600 à 2 950 ha** : le bon ordre de grandeur. Le rectangle contient un peu de terre et quelques petits
étangs, d'où un léger écart.
