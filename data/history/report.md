# Vérification Tn/Tx – stations du Gard

53 jours, 1926 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1926 | +1.02 | 1.51 | +0.87 | 1.41 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1820 | +0.97 | 1.48 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 515 | +0.97 | 1.33 | +1.05 | 1.37 | +0.99 | 1.33 |
| couvert / vent fort | 92 | +0.14 | 0.81 | -0.17 | 0.58 | -0.06 | 0.55 |
| couvert / vent moyen | 370 | +0.39 | 0.93 | +0.43 | 0.94 | +0.46 | 0.94 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 254 | +1.57 | 2.06 | +1.67 | 2.16 | +1.10 | 1.86 |
| variable / vent fort | 34 | +0.18 | 1.08 | +0.14 | 0.87 | +0.48 | 0.91 |
| variable / vent moyen | 161 | +0.75 | 1.45 | +0.76 | 1.49 | +0.68 | 1.38 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 740 | +0.80 | 1.33 | +0.83 | 1.34 | +0.80 | 1.25 |
| 100-300 m | 668 | +0.93 | 1.50 | +1.07 | 1.58 | +0.72 | 1.45 |
| 300-600 m | 222 | +1.86 | 2.19 | +1.75 | 2.19 | +1.51 | 1.95 |
| >600 m | 296 | +1.13 | 1.49 | +1.06 | 1.42 | +0.92 | 1.30 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 740 | -0.62 | 1.16 | -0.59 | 1.14 |
| 100-300 m | 666 | -0.74 | 1.25 | -0.59 | 1.20 |
| 300-600 m | 222 | -0.61 | 1.04 | -0.74 | 1.06 |
| >600 m | 296 | -1.11 | 1.38 | -1.18 | 1.35 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 498 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 449 | -0.89 | 1.29 | -0.83 | 1.25 |
| couvert | 977 | -0.56 | 1.13 | -0.53 | 1.12 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 504 | -2.86 | 6.24 | -2.92 | 6.24 |
| 100-300 m | 72 | -4.67 | 7.97 | -3.33 | 7.64 |
| 300-600 m | 216 | +4.77 | 10.72 | +5.99 | 10.47 |
| >600 m | 216 | -3.13 | 10.93 | +2.02 | 11.80 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 422 | +0.79 | 7.72 | +0.92 | 7.37 |
| fort | 131 | -5.70 | 11.99 | +1.57 | 13.61 |
| moyen | 455 | -2.22 | 7.84 | -1.26 | 7.94 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 663 | +0.09 | 0.09 |
| faible (0,1-2) | 518 | -0.05 | 0.61 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.3 K/km** (1497 cas).
- `LAPSE_TX` ≈ **-7.6 K/km** (1924 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
