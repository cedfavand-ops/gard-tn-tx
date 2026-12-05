# Vérification Tn/Tx – stations du Gard

34 jours, 1406 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1406 | +0.92 | 1.39 | +0.78 | 1.32 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1300 | +0.88 | 1.33 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 424 | +1.01 | 1.34 | +1.10 | 1.38 | +1.04 | 1.35 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 292 | +0.52 | 0.93 | +0.56 | 0.94 | +0.58 | 0.94 |
| dégagé / vent faible | 98 | +2.45 | 2.58 | +2.55 | 2.67 | +1.27 | 2.13 |
| dégagé / vent fort | 36 | -0.27 | 1.24 | -0.41 | 1.08 | -0.02 | 1.06 |
| dégagé / vent moyen | 158 | +0.89 | 1.50 | +0.92 | 1.55 | +0.81 | 1.44 |
| variable / vent faible | 182 | +1.40 | 1.87 | +1.49 | 1.96 | +0.93 | 1.70 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 136 | +0.58 | 1.39 | +0.59 | 1.42 | +0.53 | 1.32 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 540 | +0.68 | 1.23 | +0.71 | 1.25 | +0.68 | 1.16 |
| 100-300 m | 488 | +0.80 | 1.34 | +0.95 | 1.42 | +0.61 | 1.35 |
| 300-600 m | 162 | +1.82 | 2.05 | +1.70 | 2.04 | +1.50 | 1.84 |
| >600 m | 216 | +1.13 | 1.44 | +1.06 | 1.39 | +0.90 | 1.25 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 540 | -0.56 | 1.19 | -0.53 | 1.18 |
| 100-300 m | 486 | -0.72 | 1.28 | -0.56 | 1.23 |
| 300-600 m | 162 | -0.61 | 1.01 | -0.73 | 1.04 |
| >600 m | 216 | -1.03 | 1.31 | -1.10 | 1.27 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 290 | -0.91 | 1.29 | -0.87 | 1.25 |
| variable | 332 | -1.01 | 1.33 | -0.95 | 1.29 |
| couvert | 782 | -0.48 | 1.14 | -0.44 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 364 | -2.67 | 6.27 | -2.72 | 6.27 |
| 100-300 m | 52 | -4.89 | 8.38 | -3.57 | 8.05 |
| 300-600 m | 156 | +4.52 | 10.03 | +5.64 | 9.58 |
| >600 m | 156 | -3.24 | 10.32 | +2.04 | 10.91 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 303 | +0.89 | 7.74 | +0.96 | 7.30 |
| fort | 96 | -6.34 | 10.85 | +0.92 | 12.27 |
| moyen | 329 | -2.09 | 7.61 | -1.09 | 7.62 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 387 | +0.12 | 0.12 |
| faible (0,1-2) | 367 | -0.00 | 0.66 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.90** (régression sur 70 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.6 K/km** (1136 cas).
- `LAPSE_TX` ≈ **-8.1 K/km** (1404 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
