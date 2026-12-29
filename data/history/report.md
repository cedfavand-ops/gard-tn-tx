# Vérification Tn/Tx – stations du Gard

58 jours, 2056 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2056 | +1.11 | 1.59 | +0.97 | 1.49 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1950 | +1.07 | 1.56 |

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
| variable / vent faible | 273 | +1.66 | 2.13 | +1.76 | 2.23 | +1.22 | 1.94 |
| variable / vent fort | 41 | +0.29 | 1.14 | +0.26 | 0.90 | +0.53 | 0.93 |
| variable / vent moyen | 188 | +0.91 | 1.60 | +0.93 | 1.64 | +0.82 | 1.51 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 790 | +0.91 | 1.41 | +0.94 | 1.43 | +0.92 | 1.35 |
| 100-300 m | 713 | +1.08 | 1.63 | +1.22 | 1.71 | +0.87 | 1.57 |
| 300-600 m | 237 | +1.88 | 2.24 | +1.76 | 2.24 | +1.53 | 2.00 |
| >600 m | 316 | +1.10 | 1.49 | +1.03 | 1.41 | +0.90 | 1.30 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 790 | -0.63 | 1.14 | -0.60 | 1.12 |
| 100-300 m | 711 | -0.78 | 1.27 | -0.62 | 1.21 |
| 300-600 m | 237 | -0.66 | 1.06 | -0.78 | 1.08 |
| >600 m | 316 | -1.12 | 1.39 | -1.20 | 1.36 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 527 | -0.95 | 1.29 | -0.92 | 1.26 |
| variable | 502 | -0.90 | 1.26 | -0.84 | 1.23 |
| couvert | 1025 | -0.59 | 1.14 | -0.56 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 539 | -2.63 | 6.31 | -2.69 | 6.32 |
| 100-300 m | 77 | -4.86 | 8.19 | -3.50 | 7.85 |
| 300-600 m | 231 | +5.16 | 10.99 | +6.52 | 10.73 |
| >600 m | 231 | -2.71 | 11.11 | +2.49 | 12.07 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 438 | +1.01 | 7.77 | +1.14 | 7.43 |
| fort | 151 | -4.91 | 11.89 | +2.32 | 13.49 |
| moyen | 489 | -1.89 | 8.06 | -0.99 | 8.15 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 775 | +0.08 | 0.08 |
| faible (0,1-2) | 536 | -0.05 | 0.60 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 146 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+4.0 K/km** (1609 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (2054 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
