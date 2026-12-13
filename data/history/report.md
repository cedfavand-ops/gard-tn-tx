# Vérification Tn/Tx – stations du Gard

42 jours, 1614 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1614 | +0.98 | 1.45 | +0.84 | 1.36 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1508 | +0.93 | 1.39 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 454 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 77 | +0.13 | 0.84 | -0.18 | 0.60 | -0.07 | 0.57 |
| couvert / vent moyen | 310 | +0.51 | 0.96 | +0.55 | 0.97 | +0.57 | 0.97 |
| dégagé / vent faible | 148 | +2.48 | 2.57 | +2.56 | 2.65 | +1.51 | 2.13 |
| dégagé / vent fort | 46 | -0.02 | 1.24 | -0.15 | 1.14 | +0.23 | 1.09 |
| dégagé / vent moyen | 209 | +0.92 | 1.52 | +0.94 | 1.56 | +0.84 | 1.48 |
| variable / vent faible | 202 | +1.47 | 1.89 | +1.58 | 1.99 | +0.99 | 1.71 |
| variable / vent fort | 21 | -0.29 | 0.73 | -0.28 | 0.57 | +0.11 | 0.58 |
| variable / vent moyen | 147 | +0.63 | 1.39 | +0.63 | 1.41 | +0.58 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 620 | +0.72 | 1.25 | +0.75 | 1.27 | +0.72 | 1.18 |
| 100-300 m | 560 | +0.86 | 1.38 | +1.00 | 1.47 | +0.66 | 1.38 |
| 300-600 m | 186 | +1.86 | 2.14 | +1.75 | 2.14 | +1.52 | 1.90 |
| >600 m | 248 | +1.24 | 1.55 | +1.17 | 1.50 | +1.02 | 1.36 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 620 | -0.58 | 1.18 | -0.55 | 1.17 |
| 100-300 m | 558 | -0.74 | 1.30 | -0.59 | 1.24 |
| 300-600 m | 186 | -0.65 | 1.07 | -0.77 | 1.09 |
| >600 m | 248 | -1.12 | 1.41 | -1.19 | 1.39 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 401 | -0.89 | 1.31 | -0.86 | 1.27 |
| variable | 370 | -0.96 | 1.33 | -0.90 | 1.30 |
| couvert | 841 | -0.54 | 1.17 | -0.51 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 420 | -2.49 | 6.13 | -2.54 | 6.13 |
| 100-300 m | 60 | -4.65 | 8.18 | -3.32 | 7.88 |
| 300-600 m | 180 | +4.95 | 10.11 | +6.16 | 9.87 |
| >600 m | 180 | -2.85 | 10.41 | +2.22 | 11.17 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 350 | +0.94 | 7.49 | +1.04 | 7.13 |
| fort | 106 | -5.07 | 11.22 | +2.16 | 12.92 |
| moyen | 384 | -1.92 | 7.69 | -0.92 | 7.73 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 519 | +0.10 | 0.10 |
| faible (0,1-2) | 439 | -0.04 | 0.59 |
| modérée (2-10) | 235 | -2.66 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.95** (régression sur 110 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1276 cas).
- `LAPSE_TX` ≈ **-7.4 K/km** (1612 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
