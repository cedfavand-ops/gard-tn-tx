# Vérification Tn/Tx – stations du Gard

61 jours, 2134 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2134 | +1.15 | 1.63 | +1.01 | 1.53 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 2028 | +1.10 | 1.60 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 525 | +1.06 | 1.41 | +1.15 | 1.45 | +1.09 | 1.42 |
| couvert / vent fort | 108 | +0.18 | 0.91 | -0.10 | 0.69 | +0.03 | 0.69 |
| couvert / vent moyen | 400 | +0.57 | 1.09 | +0.62 | 1.11 | +0.64 | 1.11 |
| dégagé / vent faible | 198 | +2.85 | 2.92 | +2.93 | 3.00 | +1.94 | 2.40 |
| dégagé / vent fort | 71 | +0.13 | 1.36 | +0.03 | 1.28 | +0.47 | 1.27 |
| dégagé / vent moyen | 283 | +1.09 | 1.65 | +1.12 | 1.69 | +1.00 | 1.60 |
| variable / vent faible | 296 | +1.80 | 2.23 | +1.90 | 2.33 | +1.37 | 2.03 |
| variable / vent fort | 45 | +0.27 | 1.11 | +0.27 | 0.91 | +0.55 | 0.92 |
| variable / vent moyen | 208 | +1.03 | 1.68 | +1.04 | 1.72 | +0.95 | 1.60 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 820 | +0.96 | 1.46 | +0.98 | 1.47 | +0.97 | 1.39 |
| 100-300 m | 740 | +1.13 | 1.67 | +1.27 | 1.76 | +0.92 | 1.61 |
| 300-600 m | 246 | +1.90 | 2.27 | +1.78 | 2.27 | +1.55 | 2.03 |
| >600 m | 328 | +1.11 | 1.50 | +1.04 | 1.41 | +0.91 | 1.30 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 820 | -0.59 | 1.13 | -0.57 | 1.11 |
| 100-300 m | 738 | -0.76 | 1.26 | -0.60 | 1.20 |
| 300-600 m | 246 | -0.64 | 1.05 | -0.77 | 1.07 |
| >600 m | 328 | -1.12 | 1.39 | -1.19 | 1.37 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 550 | -0.92 | 1.26 | -0.89 | 1.22 |
| variable | 549 | -0.81 | 1.26 | -0.75 | 1.23 |
| couvert | 1033 | -0.60 | 1.14 | -0.57 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 560 | -2.69 | 6.31 | -2.75 | 6.31 |
| 100-300 m | 80 | -4.68 | 8.25 | -3.32 | 7.94 |
| 300-600 m | 240 | +5.36 | 11.14 | +6.74 | 10.88 |
| >600 m | 240 | -2.58 | 11.11 | +2.61 | 12.05 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 450 | +1.06 | 7.70 | +1.18 | 7.37 |
| fort | 158 | -5.12 | 11.84 | +2.05 | 13.21 |
| moyen | 512 | -1.72 | 8.20 | -0.82 | 8.33 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 823 | +0.07 | 0.07 |
| faible (0,1-2) | 557 | -0.08 | 0.61 |
| modérée (2-10) | 293 | -2.10 | 3.52 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.12** (régression sur 149 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+4.1 K/km** (1660 cas).
- `LAPSE_TX` ≈ **-7.3 K/km** (2132 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
