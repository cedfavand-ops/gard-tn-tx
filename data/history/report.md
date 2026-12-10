# Vérification Tn/Tx – stations du Gard

39 jours, 1536 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1536 | +1.00 | 1.44 | +0.85 | 1.35 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1430 | +0.96 | 1.38 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 452 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 295 | +0.51 | 0.93 | +0.55 | 0.94 | +0.57 | 0.94 |
| dégagé / vent faible | 136 | +2.47 | 2.57 | +2.55 | 2.65 | +1.47 | 2.13 |
| dégagé / vent fort | 38 | -0.22 | 1.24 | -0.37 | 1.11 | +0.03 | 1.06 |
| dégagé / vent moyen | 185 | +1.00 | 1.54 | +1.02 | 1.58 | +0.92 | 1.48 |
| variable / vent faible | 201 | +1.46 | 1.89 | +1.57 | 1.99 | +0.99 | 1.71 |
| variable / vent fort | 18 | -0.24 | 0.70 | -0.28 | 0.51 | +0.16 | 0.54 |
| variable / vent moyen | 145 | +0.63 | 1.38 | +0.63 | 1.41 | +0.58 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 590 | +0.72 | 1.25 | +0.75 | 1.26 | +0.72 | 1.17 |
| 100-300 m | 533 | +0.86 | 1.35 | +1.01 | 1.44 | +0.67 | 1.35 |
| 300-600 m | 177 | +1.92 | 2.14 | +1.80 | 2.13 | +1.57 | 1.90 |
| >600 m | 236 | +1.29 | 1.58 | +1.22 | 1.53 | +1.06 | 1.39 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 590 | -0.54 | 1.17 | -0.51 | 1.16 |
| 100-300 m | 531 | -0.69 | 1.27 | -0.53 | 1.23 |
| 300-600 m | 177 | -0.62 | 1.05 | -0.74 | 1.08 |
| >600 m | 236 | -1.12 | 1.42 | -1.20 | 1.39 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 357 | -0.81 | 1.27 | -0.78 | 1.23 |
| variable | 364 | -0.95 | 1.34 | -0.90 | 1.30 |
| couvert | 813 | -0.52 | 1.17 | -0.49 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 399 | -2.62 | 6.04 | -2.68 | 6.04 |
| 100-300 m | 57 | -5.03 | 8.21 | -3.76 | 7.85 |
| 300-600 m | 171 | +4.50 | 9.75 | +5.60 | 9.45 |
| >600 m | 171 | -3.56 | 10.17 | +1.43 | 10.61 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 343 | +0.77 | 7.44 | +0.88 | 7.10 |
| fort | 98 | -6.49 | 10.90 | +0.74 | 12.17 |
| moyen | 357 | -2.24 | 7.46 | -1.27 | 7.45 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 458 | +0.11 | 0.11 |
| faible (0,1-2) | 426 | -0.03 | 0.60 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.96** (régression sur 102 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1211 cas).
- `LAPSE_TX` ≈ **-7.1 K/km** (1534 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
