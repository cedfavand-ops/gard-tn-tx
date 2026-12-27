# Vérification Tn/Tx – stations du Gard

56 jours, 2004 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2004 | +1.07 | 1.56 | +0.93 | 1.47 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1898 | +1.03 | 1.53 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 525 | +1.06 | 1.41 | +1.15 | 1.45 | +1.09 | 1.42 |
| couvert / vent fort | 103 | +0.17 | 0.90 | -0.12 | 0.69 | +0.01 | 0.69 |
| couvert / vent moyen | 397 | +0.58 | 1.10 | +0.62 | 1.11 | +0.64 | 1.12 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 56 | -0.10 | 1.23 | -0.22 | 1.13 | +0.19 | 1.10 |
| dégagé / vent moyen | 256 | +0.96 | 1.54 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 258 | +1.55 | 2.04 | +1.65 | 2.14 | +1.10 | 1.85 |
| variable / vent fort | 39 | +0.30 | 1.17 | +0.28 | 0.93 | +0.57 | 0.97 |
| variable / vent moyen | 179 | +0.82 | 1.52 | +0.84 | 1.56 | +0.74 | 1.44 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 770 | +0.86 | 1.38 | +0.89 | 1.39 | +0.88 | 1.31 |
| 100-300 m | 695 | +1.03 | 1.59 | +1.17 | 1.68 | +0.83 | 1.55 |
| 300-600 m | 231 | +1.83 | 2.20 | +1.72 | 2.20 | +1.48 | 1.97 |
| >600 m | 308 | +1.10 | 1.49 | +1.03 | 1.41 | +0.90 | 1.29 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 770 | -0.62 | 1.14 | -0.59 | 1.13 |
| 100-300 m | 693 | -0.76 | 1.26 | -0.61 | 1.21 |
| 300-600 m | 231 | -0.63 | 1.04 | -0.76 | 1.07 |
| >600 m | 308 | -1.10 | 1.37 | -1.17 | 1.34 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 501 | -0.94 | 1.29 | -0.91 | 1.25 |
| variable | 476 | -0.87 | 1.25 | -0.81 | 1.22 |
| couvert | 1025 | -0.59 | 1.14 | -0.56 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 525 | -2.60 | 6.26 | -2.66 | 6.26 |
| 100-300 m | 75 | -4.67 | 8.08 | -3.32 | 7.75 |
| 300-600 m | 225 | +4.97 | 10.88 | +6.28 | 10.60 |
| >600 m | 225 | -3.09 | 10.94 | +2.09 | 11.83 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 430 | +0.91 | 7.72 | +1.02 | 7.38 |
| fort | 143 | -5.09 | 11.82 | +2.22 | 13.33 |
| moyen | 477 | -2.00 | 7.95 | -1.08 | 8.04 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 734 | +0.08 | 0.08 |
| faible (0,1-2) | 525 | -0.05 | 0.61 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+3.5 K/km** (1571 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (2002 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
