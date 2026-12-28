# Vérification Tn/Tx – stations du Gard

57 jours, 2030 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2030 | +1.09 | 1.57 | +0.95 | 1.48 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1924 | +1.04 | 1.54 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 525 | +1.06 | 1.41 | +1.15 | 1.45 | +1.09 | 1.42 |
| couvert / vent fort | 103 | +0.17 | 0.90 | -0.12 | 0.69 | +0.01 | 0.69 |
| couvert / vent moyen | 397 | +0.58 | 1.10 | +0.62 | 1.11 | +0.64 | 1.12 |
| dégagé / vent faible | 194 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.37 |
| dégagé / vent fort | 66 | +0.19 | 1.34 | +0.09 | 1.26 | +0.51 | 1.28 |
| dégagé / vent moyen | 269 | +1.04 | 1.60 | +1.06 | 1.64 | +0.96 | 1.55 |
| variable / vent faible | 258 | +1.55 | 2.04 | +1.65 | 2.14 | +1.10 | 1.85 |
| variable / vent fort | 39 | +0.30 | 1.17 | +0.28 | 0.93 | +0.57 | 0.97 |
| variable / vent moyen | 179 | +0.82 | 1.52 | +0.84 | 1.56 | +0.74 | 1.44 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 780 | +0.87 | 1.38 | +0.90 | 1.39 | +0.89 | 1.32 |
| 100-300 m | 704 | +1.06 | 1.61 | +1.20 | 1.70 | +0.85 | 1.56 |
| 300-600 m | 234 | +1.85 | 2.21 | +1.73 | 2.22 | +1.50 | 1.98 |
| >600 m | 312 | +1.12 | 1.50 | +1.05 | 1.42 | +0.92 | 1.31 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 780 | -0.62 | 1.13 | -0.59 | 1.12 |
| 100-300 m | 702 | -0.77 | 1.26 | -0.61 | 1.20 |
| 300-600 m | 234 | -0.65 | 1.05 | -0.77 | 1.08 |
| >600 m | 312 | -1.12 | 1.39 | -1.19 | 1.36 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 527 | -0.95 | 1.29 | -0.92 | 1.26 |
| variable | 476 | -0.87 | 1.25 | -0.81 | 1.22 |
| couvert | 1025 | -0.59 | 1.14 | -0.56 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 532 | -2.65 | 6.33 | -2.71 | 6.33 |
| 100-300 m | 76 | -4.61 | 7.98 | -3.26 | 7.67 |
| 300-600 m | 228 | +5.02 | 10.89 | +6.36 | 10.63 |
| >600 m | 228 | -3.00 | 11.00 | +2.18 | 11.88 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 430 | +0.91 | 7.72 | +1.02 | 7.38 |
| fort | 150 | -5.19 | 11.72 | +1.95 | 13.19 |
| moyen | 484 | -1.88 | 8.03 | -0.98 | 8.12 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 759 | +0.08 | 0.08 |
| faible (0,1-2) | 526 | -0.05 | 0.61 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 146 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+3.8 K/km** (1595 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (2028 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
