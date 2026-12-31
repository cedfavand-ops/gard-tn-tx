# Vérification Tn/Tx – stations du Gard

60 jours, 2108 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2108 | +1.12 | 1.61 | +0.99 | 1.51 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 2002 | +1.08 | 1.58 |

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
| variable / vent faible | 279 | +1.69 | 2.15 | +1.79 | 2.25 | +1.26 | 1.96 |
| variable / vent fort | 45 | +0.27 | 1.11 | +0.27 | 0.91 | +0.55 | 0.92 |
| variable / vent moyen | 199 | +0.96 | 1.64 | +0.98 | 1.69 | +0.88 | 1.56 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 810 | +0.93 | 1.44 | +0.96 | 1.46 | +0.95 | 1.37 |
| 100-300 m | 731 | +1.10 | 1.65 | +1.25 | 1.74 | +0.90 | 1.59 |
| 300-600 m | 243 | +1.87 | 2.24 | +1.75 | 2.25 | +1.52 | 2.01 |
| >600 m | 324 | +1.08 | 1.48 | +1.02 | 1.39 | +0.89 | 1.28 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 810 | -0.62 | 1.12 | -0.59 | 1.11 |
| 100-300 m | 729 | -0.78 | 1.26 | -0.63 | 1.20 |
| 300-600 m | 243 | -0.65 | 1.06 | -0.77 | 1.08 |
| >600 m | 324 | -1.13 | 1.39 | -1.20 | 1.37 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 550 | -0.92 | 1.26 | -0.89 | 1.22 |
| variable | 523 | -0.91 | 1.25 | -0.84 | 1.22 |
| couvert | 1033 | -0.60 | 1.14 | -0.57 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 553 | -2.72 | 6.35 | -2.78 | 6.35 |
| 100-300 m | 79 | -4.74 | 8.34 | -3.38 | 8.02 |
| 300-600 m | 237 | +5.37 | 11.22 | +6.76 | 10.95 |
| >600 m | 237 | -2.65 | 11.17 | +2.55 | 12.08 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 443 | +1.03 | 7.76 | +1.15 | 7.43 |
| fort | 158 | -5.12 | 11.84 | +2.05 | 13.21 |
| moyen | 505 | -1.74 | 8.25 | -0.85 | 8.37 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 823 | +0.07 | 0.07 |
| faible (0,1-2) | 539 | -0.05 | 0.60 |
| modérée (2-10) | 285 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.12** (régression sur 149 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+4.1 K/km** (1651 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (2106 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
