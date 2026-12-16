# Vérification Tn/Tx – stations du Gard

45 jours, 1718 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1718 | +1.04 | 1.50 | +0.89 | 1.40 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1612 | +1.00 | 1.46 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 454 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 80 | +0.15 | 0.85 | -0.17 | 0.59 | -0.06 | 0.56 |
| couvert / vent moyen | 312 | +0.51 | 0.96 | +0.55 | 0.97 | +0.57 | 0.97 |
| dégagé / vent faible | 181 | +2.76 | 2.83 | +2.83 | 2.90 | +1.84 | 2.35 |
| dégagé / vent fort | 53 | -0.09 | 1.26 | -0.20 | 1.17 | +0.19 | 1.12 |
| dégagé / vent moyen | 247 | +0.91 | 1.51 | +0.93 | 1.56 | +0.85 | 1.48 |
| variable / vent faible | 213 | +1.53 | 1.93 | +1.63 | 2.03 | +1.05 | 1.73 |
| variable / vent fort | 26 | -0.00 | 0.99 | +0.00 | 0.76 | +0.30 | 0.79 |
| variable / vent moyen | 152 | +0.68 | 1.42 | +0.68 | 1.45 | +0.60 | 1.35 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 660 | +0.81 | 1.32 | +0.83 | 1.34 | +0.81 | 1.25 |
| 100-300 m | 596 | +0.97 | 1.48 | +1.11 | 1.56 | +0.76 | 1.44 |
| 300-600 m | 198 | +1.88 | 2.18 | +1.76 | 2.18 | +1.52 | 1.93 |
| >600 m | 264 | +1.17 | 1.52 | +1.10 | 1.45 | +0.95 | 1.32 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 660 | -0.60 | 1.17 | -0.57 | 1.16 |
| 100-300 m | 594 | -0.77 | 1.30 | -0.62 | 1.24 |
| 300-600 m | 198 | -0.66 | 1.07 | -0.78 | 1.09 |
| >600 m | 264 | -1.15 | 1.44 | -1.23 | 1.41 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 479 | -0.92 | 1.28 | -0.90 | 1.24 |
| variable | 391 | -0.97 | 1.33 | -0.91 | 1.29 |
| couvert | 846 | -0.55 | 1.18 | -0.52 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 448 | -2.69 | 6.14 | -2.74 | 6.13 |
| 100-300 m | 64 | -4.56 | 8.21 | -3.22 | 7.93 |
| 300-600 m | 192 | +5.24 | 10.64 | +6.50 | 10.35 |
| >600 m | 192 | -2.76 | 10.26 | +2.40 | 11.33 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 370 | +0.78 | 7.75 | +0.87 | 7.40 |
| fort | 115 | -5.15 | 10.86 | +2.16 | 12.88 |
| moyen | 411 | -1.74 | 7.71 | -0.72 | 7.79 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 606 | +0.08 | 0.09 |
| faible (0,1-2) | 456 | -0.05 | 0.59 |
| modérée (2-10) | 235 | -2.66 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 136 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.6 K/km** (1337 cas).
- `LAPSE_TX` ≈ **-7.6 K/km** (1716 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
