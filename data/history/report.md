# Vérification Tn/Tx – stations du Gard

40 jours, 1562 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1562 | +1.00 | 1.44 | +0.86 | 1.35 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1456 | +0.96 | 1.38 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 452 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 295 | +0.51 | 0.93 | +0.55 | 0.94 | +0.57 | 0.94 |
| dégagé / vent faible | 145 | +2.44 | 2.54 | +2.53 | 2.62 | +1.47 | 2.10 |
| dégagé / vent fort | 40 | -0.19 | 1.22 | -0.35 | 1.08 | +0.06 | 1.03 |
| dégagé / vent moyen | 196 | +1.00 | 1.52 | +1.02 | 1.56 | +0.93 | 1.48 |
| variable / vent faible | 202 | +1.47 | 1.89 | +1.58 | 1.99 | +0.99 | 1.71 |
| variable / vent fort | 20 | -0.23 | 0.69 | -0.24 | 0.54 | +0.19 | 0.54 |
| variable / vent moyen | 146 | +0.64 | 1.39 | +0.64 | 1.41 | +0.59 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 600 | +0.72 | 1.25 | +0.75 | 1.26 | +0.72 | 1.17 |
| 100-300 m | 542 | +0.88 | 1.36 | +1.02 | 1.44 | +0.68 | 1.35 |
| 300-600 m | 180 | +1.92 | 2.14 | +1.80 | 2.14 | +1.56 | 1.90 |
| >600 m | 240 | +1.29 | 1.57 | +1.21 | 1.52 | +1.06 | 1.38 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 600 | -0.56 | 1.18 | -0.53 | 1.17 |
| 100-300 m | 540 | -0.70 | 1.28 | -0.55 | 1.23 |
| 300-600 m | 180 | -0.64 | 1.06 | -0.76 | 1.09 |
| >600 m | 240 | -1.11 | 1.41 | -1.18 | 1.38 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 379 | -0.84 | 1.29 | -0.82 | 1.25 |
| variable | 368 | -0.95 | 1.33 | -0.89 | 1.30 |
| couvert | 813 | -0.52 | 1.17 | -0.49 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 406 | -2.53 | 6.09 | -2.58 | 6.09 |
| 100-300 m | 58 | -4.87 | 8.14 | -3.60 | 7.81 |
| 300-600 m | 174 | +4.70 | 9.87 | +5.86 | 9.64 |
| >600 m | 174 | -3.43 | 10.13 | +1.58 | 10.69 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 346 | +0.83 | 7.45 | +0.93 | 7.10 |
| fort | 100 | -6.25 | 10.80 | +1.02 | 12.22 |
| moyen | 366 | -2.05 | 7.56 | -1.06 | 7.61 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 479 | +0.10 | 0.10 |
| faible (0,1-2) | 431 | -0.03 | 0.59 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.94** (régression sur 109 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1227 cas).
- `LAPSE_TX` ≈ **-7.1 K/km** (1560 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
