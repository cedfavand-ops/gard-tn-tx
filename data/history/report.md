# Vérification Tn/Tx – stations du Gard

49 jours, 1822 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1822 | +1.05 | 1.52 | +0.90 | 1.42 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1716 | +1.01 | 1.49 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 464 | +1.01 | 1.34 | +1.10 | 1.38 | +1.04 | 1.35 |
| couvert / vent fort | 87 | +0.13 | 0.82 | -0.17 | 0.59 | -0.05 | 0.57 |
| couvert / vent moyen | 349 | +0.40 | 0.93 | +0.44 | 0.94 | +0.47 | 0.95 |
| dégagé / vent faible | 190 | +2.82 | 2.90 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 235 | +1.71 | 2.08 | +1.81 | 2.19 | +1.24 | 1.87 |
| variable / vent fort | 32 | +0.21 | 1.08 | +0.19 | 0.88 | +0.53 | 0.94 |
| variable / vent moyen | 156 | +0.71 | 1.43 | +0.71 | 1.46 | +0.63 | 1.35 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 700 | +0.82 | 1.33 | +0.85 | 1.35 | +0.83 | 1.26 |
| 100-300 m | 632 | +0.99 | 1.52 | +1.13 | 1.60 | +0.77 | 1.47 |
| 300-600 m | 210 | +1.87 | 2.20 | +1.75 | 2.20 | +1.51 | 1.95 |
| >600 m | 280 | +1.15 | 1.52 | +1.08 | 1.45 | +0.93 | 1.32 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 700 | -0.58 | 1.15 | -0.55 | 1.13 |
| 100-300 m | 630 | -0.74 | 1.27 | -0.58 | 1.22 |
| 300-600 m | 210 | -0.61 | 1.05 | -0.74 | 1.07 |
| >600 m | 280 | -1.15 | 1.42 | -1.22 | 1.39 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 497 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 423 | -0.88 | 1.30 | -0.82 | 1.26 |
| couvert | 900 | -0.54 | 1.14 | -0.50 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 476 | -2.82 | 6.22 | -2.89 | 6.23 |
| 100-300 m | 68 | -4.38 | 7.87 | -3.04 | 7.61 |
| 300-600 m | 204 | +4.77 | 10.65 | +5.99 | 10.44 |
| >600 m | 204 | -3.54 | 10.78 | +1.60 | 11.51 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 385 | +0.82 | 7.72 | +0.90 | 7.37 |
| fort | 125 | -6.46 | 11.74 | +0.69 | 13.17 |
| moyen | 442 | -2.03 | 7.76 | -1.05 | 7.86 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 648 | +0.08 | 0.08 |
| faible (0,1-2) | 469 | -0.06 | 0.58 |
| modérée (2-10) | 246 | -2.43 | 3.81 |
| forte (>10) | 318 | -10.29 | 16.85 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.3 K/km** (1410 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1820 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
