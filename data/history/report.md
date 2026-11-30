# Vérification Tn/Tx – stations du Gard

29 jours, 1276 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1276 | +0.88 | 1.34 | +0.75 | 1.26 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1170 | +0.84 | 1.27 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 375 | +0.83 | 1.18 | +0.92 | 1.22 | +0.87 | 1.20 |
| couvert / vent fort | 65 | +0.20 | 0.73 | -0.17 | 0.51 | -0.04 | 0.47 |
| couvert / vent moyen | 283 | +0.51 | 0.92 | +0.54 | 0.93 | +0.57 | 0.93 |
| dégagé / vent faible | 94 | +2.50 | 2.59 | +2.60 | 2.68 | +1.33 | 2.12 |
| dégagé / vent fort | 35 | -0.29 | 1.27 | -0.41 | 1.10 | -0.04 | 1.07 |
| dégagé / vent moyen | 156 | +0.90 | 1.51 | +0.93 | 1.56 | +0.82 | 1.45 |
| variable / vent faible | 134 | +1.66 | 1.96 | +1.76 | 2.06 | +1.17 | 1.75 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 120 | +0.61 | 1.38 | +0.63 | 1.42 | +0.53 | 1.31 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 490 | +0.62 | 1.17 | +0.64 | 1.18 | +0.62 | 1.08 |
| 100-300 m | 443 | +0.78 | 1.29 | +0.93 | 1.37 | +0.61 | 1.29 |
| 300-600 m | 147 | +1.73 | 1.98 | +1.62 | 1.96 | +1.43 | 1.79 |
| >600 m | 196 | +1.14 | 1.44 | +1.06 | 1.36 | +0.89 | 1.22 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 490 | -0.51 | 1.19 | -0.49 | 1.18 |
| 100-300 m | 441 | -0.67 | 1.29 | -0.52 | 1.24 |
| 300-600 m | 147 | -0.61 | 1.03 | -0.73 | 1.05 |
| >600 m | 196 | -0.95 | 1.26 | -1.03 | 1.22 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 283 | -0.88 | 1.28 | -0.84 | 1.23 |
| variable | 268 | -0.96 | 1.32 | -0.90 | 1.28 |
| couvert | 723 | -0.44 | 1.15 | -0.41 | 1.14 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 329 | -2.79 | 6.52 | -2.84 | 6.52 |
| 100-300 m | 47 | -4.96 | 8.82 | -3.58 | 8.53 |
| 300-600 m | 141 | +4.81 | 10.51 | +5.97 | 9.97 |
| >600 m | 141 | -3.23 | 10.47 | +2.42 | 11.02 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 257 | +1.17 | 8.31 | +1.20 | 7.78 |
| fort | 94 | -6.45 | 10.71 | +0.83 | 12.07 |
| moyen | 307 | -2.02 | 7.74 | -1.00 | 7.73 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 302 | +0.15 | 0.15 |
| faible (0,1-2) | 322 | +0.03 | 0.72 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.91** (régression sur 66 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+1.8 K/km** (1057 cas).
- `LAPSE_TX` ≈ **-8.0 K/km** (1274 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
