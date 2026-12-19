# Vérification Tn/Tx – stations du Gard

48 jours, 1796 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1796 | +1.07 | 1.54 | +0.92 | 1.43 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1690 | +1.02 | 1.50 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 463 | +1.01 | 1.34 | +1.10 | 1.38 | +1.04 | 1.35 |
| couvert / vent fort | 83 | +0.12 | 0.84 | -0.18 | 0.60 | -0.07 | 0.57 |
| couvert / vent moyen | 328 | +0.46 | 0.95 | +0.50 | 0.96 | +0.52 | 0.96 |
| dégagé / vent faible | 190 | +2.82 | 2.90 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 235 | +1.71 | 2.08 | +1.81 | 2.19 | +1.24 | 1.87 |
| variable / vent fort | 32 | +0.21 | 1.08 | +0.19 | 0.88 | +0.53 | 0.94 |
| variable / vent moyen | 156 | +0.71 | 1.43 | +0.71 | 1.46 | +0.63 | 1.35 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 690 | +0.84 | 1.35 | +0.86 | 1.36 | +0.84 | 1.27 |
| 100-300 m | 623 | +1.02 | 1.52 | +1.16 | 1.61 | +0.80 | 1.47 |
| 300-600 m | 207 | +1.90 | 2.22 | +1.78 | 2.22 | +1.54 | 1.97 |
| >600 m | 276 | +1.17 | 1.53 | +1.10 | 1.46 | +0.95 | 1.34 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 690 | -0.59 | 1.15 | -0.56 | 1.14 |
| 100-300 m | 621 | -0.74 | 1.28 | -0.59 | 1.23 |
| 300-600 m | 207 | -0.63 | 1.05 | -0.76 | 1.07 |
| >600 m | 276 | -1.15 | 1.43 | -1.23 | 1.40 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 497 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 423 | -0.88 | 1.30 | -0.82 | 1.26 |
| couvert | 874 | -0.55 | 1.16 | -0.51 | 1.14 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 469 | -2.82 | 6.22 | -2.88 | 6.23 |
| 100-300 m | 67 | -4.39 | 7.94 | -3.06 | 7.70 |
| 300-600 m | 201 | +4.86 | 10.70 | +6.08 | 10.46 |
| >600 m | 201 | -3.45 | 10.74 | +1.72 | 11.51 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 385 | +0.82 | 7.72 | +0.90 | 7.37 |
| fort | 122 | -6.19 | 11.57 | +1.08 | 13.10 |
| moyen | 431 | -2.07 | 7.83 | -1.08 | 7.93 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 648 | +0.08 | 0.08 |
| faible (0,1-2) | 469 | -0.06 | 0.58 |
| modérée (2-10) | 241 | -2.57 | 3.77 |
| forte (>10) | 297 | -10.75 | 17.64 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1384 cas).
- `LAPSE_TX` ≈ **-7.4 K/km** (1794 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
