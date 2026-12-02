# Vérification Tn/Tx – stations du Gard

31 jours, 1328 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1328 | +0.91 | 1.37 | +0.77 | 1.28 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1222 | +0.86 | 1.29 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 393 | +0.92 | 1.26 | +1.01 | 1.30 | +0.96 | 1.27 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 288 | +0.51 | 0.93 | +0.55 | 0.93 | +0.57 | 0.94 |
| dégagé / vent faible | 94 | +2.50 | 2.59 | +2.60 | 2.68 | +1.33 | 2.12 |
| dégagé / vent fort | 35 | -0.29 | 1.27 | -0.41 | 1.10 | -0.04 | 1.07 |
| dégagé / vent moyen | 156 | +0.90 | 1.51 | +0.93 | 1.56 | +0.82 | 1.45 |
| variable / vent faible | 157 | +1.53 | 1.88 | +1.62 | 1.97 | +1.04 | 1.70 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 125 | +0.61 | 1.38 | +0.62 | 1.41 | +0.54 | 1.31 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 510 | +0.66 | 1.19 | +0.68 | 1.21 | +0.66 | 1.11 |
| 100-300 m | 461 | +0.79 | 1.31 | +0.94 | 1.39 | +0.61 | 1.32 |
| 300-600 m | 153 | +1.77 | 2.01 | +1.66 | 2.00 | +1.47 | 1.82 |
| >600 m | 204 | +1.14 | 1.43 | +1.06 | 1.37 | +0.89 | 1.23 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 510 | -0.53 | 1.19 | -0.50 | 1.18 |
| 100-300 m | 459 | -0.70 | 1.29 | -0.55 | 1.24 |
| 300-600 m | 153 | -0.63 | 1.03 | -0.75 | 1.06 |
| >600 m | 204 | -1.01 | 1.31 | -1.09 | 1.27 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 283 | -0.88 | 1.28 | -0.84 | 1.23 |
| variable | 296 | -0.97 | 1.33 | -0.92 | 1.29 |
| couvert | 747 | -0.48 | 1.16 | -0.44 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 343 | -2.73 | 6.46 | -2.78 | 6.46 |
| 100-300 m | 49 | -4.90 | 8.61 | -3.55 | 8.30 |
| 300-600 m | 147 | +4.71 | 10.38 | +5.88 | 9.90 |
| >600 m | 147 | -2.96 | 10.39 | +2.60 | 11.05 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 276 | +1.09 | 8.11 | +1.15 | 7.63 |
| fort | 95 | -6.21 | 10.77 | +1.10 | 12.22 |
| moyen | 315 | -2.00 | 7.71 | -0.97 | 7.73 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 334 | +0.13 | 0.14 |
| faible (0,1-2) | 342 | +0.01 | 0.70 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.91** (régression sur 66 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.1 K/km** (1086 cas).
- `LAPSE_TX` ≈ **-8.1 K/km** (1326 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
