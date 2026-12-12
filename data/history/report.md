# Vérification Tn/Tx – stations du Gard

41 jours, 1588 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1588 | +0.99 | 1.44 | +0.85 | 1.36 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1482 | +0.95 | 1.39 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 452 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 68 | +0.21 | 0.74 | -0.16 | 0.50 | -0.04 | 0.47 |
| couvert / vent moyen | 296 | +0.51 | 0.93 | +0.55 | 0.93 | +0.57 | 0.94 |
| dégagé / vent faible | 148 | +2.48 | 2.57 | +2.56 | 2.65 | +1.51 | 2.13 |
| dégagé / vent fort | 46 | -0.02 | 1.24 | -0.15 | 1.14 | +0.23 | 1.09 |
| dégagé / vent moyen | 209 | +0.92 | 1.52 | +0.94 | 1.56 | +0.84 | 1.48 |
| variable / vent faible | 202 | +1.47 | 1.89 | +1.58 | 1.99 | +0.99 | 1.71 |
| variable / vent fort | 21 | -0.29 | 0.73 | -0.28 | 0.57 | +0.11 | 0.58 |
| variable / vent moyen | 146 | +0.64 | 1.39 | +0.64 | 1.41 | +0.59 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 610 | +0.73 | 1.25 | +0.75 | 1.26 | +0.73 | 1.18 |
| 100-300 m | 551 | +0.86 | 1.37 | +1.00 | 1.46 | +0.66 | 1.37 |
| 300-600 m | 183 | +1.91 | 2.16 | +1.80 | 2.15 | +1.56 | 1.91 |
| >600 m | 244 | +1.27 | 1.56 | +1.20 | 1.51 | +1.05 | 1.37 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 610 | -0.57 | 1.18 | -0.54 | 1.17 |
| 100-300 m | 549 | -0.73 | 1.29 | -0.58 | 1.25 |
| 300-600 m | 183 | -0.65 | 1.07 | -0.77 | 1.10 |
| >600 m | 244 | -1.12 | 1.42 | -1.19 | 1.39 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 401 | -0.89 | 1.31 | -0.86 | 1.27 |
| variable | 369 | -0.96 | 1.33 | -0.90 | 1.30 |
| couvert | 816 | -0.52 | 1.17 | -0.49 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 413 | -2.45 | 6.14 | -2.51 | 6.14 |
| 100-300 m | 59 | -4.60 | 8.19 | -3.29 | 7.92 |
| 300-600 m | 177 | +5.02 | 10.10 | +6.21 | 9.93 |
| >600 m | 177 | -3.10 | 10.34 | +1.94 | 11.00 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 349 | +0.94 | 7.50 | +1.03 | 7.14 |
| fort | 103 | -5.54 | 11.07 | +1.72 | 12.64 |
| moyen | 374 | -1.88 | 7.70 | -0.87 | 7.78 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 500 | +0.10 | 0.10 |
| faible (0,1-2) | 434 | -0.03 | 0.60 |
| modérée (2-10) | 233 | -2.64 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.95** (régression sur 110 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1250 cas).
- `LAPSE_TX` ≈ **-7.3 K/km** (1586 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
