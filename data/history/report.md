# Vérification Tn/Tx – stations du Gard

36 jours, 1458 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1458 | +0.96 | 1.42 | +0.82 | 1.34 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1352 | +0.92 | 1.36 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 448 | +1.05 | 1.36 | +1.13 | 1.40 | +1.08 | 1.37 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 295 | +0.51 | 0.93 | +0.55 | 0.94 | +0.57 | 0.94 |
| dégagé / vent faible | 107 | +2.51 | 2.63 | +2.61 | 2.72 | +1.34 | 2.13 |
| dégagé / vent fort | 36 | -0.27 | 1.24 | -0.41 | 1.08 | -0.02 | 1.06 |
| dégagé / vent moyen | 160 | +0.89 | 1.49 | +0.91 | 1.54 | +0.81 | 1.44 |
| variable / vent faible | 193 | +1.48 | 1.92 | +1.58 | 2.01 | +1.01 | 1.74 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 139 | +0.60 | 1.38 | +0.60 | 1.41 | +0.55 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 560 | +0.72 | 1.26 | +0.75 | 1.27 | +0.72 | 1.18 |
| 100-300 m | 506 | +0.84 | 1.36 | +0.99 | 1.44 | +0.65 | 1.36 |
| 300-600 m | 168 | +1.84 | 2.08 | +1.73 | 2.07 | +1.52 | 1.87 |
| >600 m | 224 | +1.16 | 1.46 | +1.09 | 1.41 | +0.93 | 1.28 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 560 | -0.57 | 1.19 | -0.54 | 1.18 |
| 100-300 m | 504 | -0.73 | 1.29 | -0.58 | 1.24 |
| 300-600 m | 168 | -0.63 | 1.02 | -0.76 | 1.05 |
| >600 m | 224 | -1.08 | 1.36 | -1.16 | 1.32 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 301 | -0.88 | 1.27 | -0.84 | 1.23 |
| variable | 346 | -1.01 | 1.35 | -0.95 | 1.32 |
| couvert | 809 | -0.53 | 1.17 | -0.49 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 378 | -2.63 | 6.16 | -2.68 | 6.16 |
| 100-300 m | 54 | -4.88 | 8.24 | -3.59 | 7.90 |
| 300-600 m | 162 | +4.46 | 9.87 | +5.56 | 9.47 |
| >600 m | 162 | -3.26 | 10.15 | +1.87 | 10.74 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 325 | +0.79 | 7.51 | +0.87 | 7.11 |
| fort | 96 | -6.34 | 10.85 | +0.92 | 12.27 |
| moyen | 335 | -2.12 | 7.56 | -1.12 | 7.58 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 418 | +0.12 | 0.12 |
| faible (0,1-2) | 388 | -0.01 | 0.64 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.94** (régression sur 78 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.7 K/km** (1168 cas).
- `LAPSE_TX` ≈ **-7.6 K/km** (1456 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
