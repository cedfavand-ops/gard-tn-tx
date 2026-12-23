# Vérification Tn/Tx – stations du Gard

52 jours, 1900 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1900 | +1.02 | 1.52 | +0.87 | 1.41 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1794 | +0.97 | 1.48 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 495 | +0.96 | 1.33 | +1.05 | 1.37 | +0.99 | 1.34 |
| couvert / vent fort | 91 | +0.13 | 0.81 | -0.17 | 0.58 | -0.06 | 0.55 |
| couvert / vent moyen | 365 | +0.40 | 0.94 | +0.44 | 0.95 | +0.46 | 0.95 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 254 | +1.57 | 2.06 | +1.67 | 2.16 | +1.10 | 1.86 |
| variable / vent fort | 34 | +0.18 | 1.08 | +0.14 | 0.87 | +0.48 | 0.91 |
| variable / vent moyen | 161 | +0.75 | 1.45 | +0.76 | 1.49 | +0.68 | 1.38 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 730 | +0.80 | 1.33 | +0.82 | 1.34 | +0.80 | 1.25 |
| 100-300 m | 659 | +0.94 | 1.51 | +1.08 | 1.60 | +0.72 | 1.46 |
| 300-600 m | 219 | +1.85 | 2.18 | +1.73 | 2.19 | +1.49 | 1.94 |
| >600 m | 292 | +1.14 | 1.50 | +1.07 | 1.43 | +0.93 | 1.31 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 730 | -0.61 | 1.15 | -0.58 | 1.14 |
| 100-300 m | 657 | -0.74 | 1.25 | -0.58 | 1.20 |
| 300-600 m | 219 | -0.62 | 1.05 | -0.74 | 1.06 |
| >600 m | 292 | -1.12 | 1.40 | -1.19 | 1.36 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 498 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 449 | -0.89 | 1.29 | -0.83 | 1.25 |
| couvert | 951 | -0.55 | 1.14 | -0.51 | 1.12 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 497 | -2.88 | 6.27 | -2.94 | 6.27 |
| 100-300 m | 71 | -4.62 | 7.97 | -3.28 | 7.66 |
| 300-600 m | 213 | +4.75 | 10.78 | +5.94 | 10.49 |
| >600 m | 213 | -3.16 | 10.97 | +1.99 | 11.83 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 412 | +0.81 | 7.77 | +0.91 | 7.40 |
| fort | 130 | -5.69 | 12.03 | +1.53 | 13.66 |
| moyen | 452 | -2.24 | 7.85 | -1.28 | 7.95 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 662 | +0.08 | 0.08 |
| faible (0,1-2) | 513 | -0.08 | 0.59 |
| modérée (2-10) | 264 | -2.37 | 3.68 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.4 K/km** (1471 cas).
- `LAPSE_TX` ≈ **-7.6 K/km** (1898 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
