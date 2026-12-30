# Vérification Tn/Tx – stations du Gard

59 jours, 2082 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 2082 | +1.12 | 1.60 | +0.98 | 1.50 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1976 | +1.07 | 1.57 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 525 | +1.06 | 1.41 | +1.15 | 1.45 | +1.09 | 1.42 |
| couvert / vent fort | 107 | +0.17 | 0.90 | -0.10 | 0.69 | +0.03 | 0.69 |
| couvert / vent moyen | 399 | +0.58 | 1.10 | +0.62 | 1.11 | +0.64 | 1.11 |
| dégagé / vent faible | 194 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.37 |
| dégagé / vent fort | 66 | +0.19 | 1.34 | +0.09 | 1.26 | +0.51 | 1.28 |
| dégagé / vent moyen | 269 | +1.04 | 1.60 | +1.06 | 1.64 | +0.96 | 1.55 |
| variable / vent faible | 279 | +1.69 | 2.15 | +1.79 | 2.25 | +1.26 | 1.96 |
| variable / vent fort | 44 | +0.28 | 1.14 | +0.26 | 0.92 | +0.55 | 0.92 |
| variable / vent moyen | 199 | +0.96 | 1.64 | +0.98 | 1.69 | +0.88 | 1.56 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 800 | +0.93 | 1.43 | +0.95 | 1.44 | +0.94 | 1.36 |
| 100-300 m | 722 | +1.09 | 1.63 | +1.24 | 1.72 | +0.89 | 1.58 |
| 300-600 m | 240 | +1.85 | 2.23 | +1.74 | 2.24 | +1.51 | 2.00 |
| >600 m | 320 | +1.08 | 1.48 | +1.02 | 1.40 | +0.89 | 1.29 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 800 | -0.63 | 1.13 | -0.60 | 1.12 |
| 100-300 m | 720 | -0.79 | 1.27 | -0.63 | 1.21 |
| 300-600 m | 240 | -0.67 | 1.06 | -0.79 | 1.09 |
| >600 m | 320 | -1.13 | 1.39 | -1.20 | 1.37 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 527 | -0.95 | 1.29 | -0.92 | 1.26 |
| variable | 522 | -0.90 | 1.25 | -0.84 | 1.22 |
| couvert | 1031 | -0.60 | 1.14 | -0.56 | 1.13 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 546 | -2.63 | 6.30 | -2.68 | 6.31 |
| 100-300 m | 78 | -4.62 | 8.27 | -3.25 | 7.95 |
| 300-600 m | 234 | +5.33 | 11.09 | +6.70 | 10.85 |
| >600 m | 234 | -2.60 | 11.19 | +2.60 | 12.15 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 442 | +1.05 | 7.76 | +1.17 | 7.42 |
| fort | 154 | -4.93 | 11.83 | +2.26 | 13.39 |
| moyen | 496 | -1.74 | 8.16 | -0.83 | 8.28 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 799 | +0.07 | 0.08 |
| faible (0,1-2) | 537 | -0.05 | 0.60 |
| modérée (2-10) | 285 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 146 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+4.0 K/km** (1629 cas).
- `LAPSE_TX` ≈ **-7.6 K/km** (2080 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
