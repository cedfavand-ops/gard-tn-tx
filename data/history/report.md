# Vérification Tn/Tx – stations du Gard

44 jours, 1692 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1692 | +1.02 | 1.49 | +0.87 | 1.39 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1586 | +0.97 | 1.44 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 454 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 78 | +0.15 | 0.84 | -0.17 | 0.60 | -0.06 | 0.57 |
| couvert / vent moyen | 311 | +0.51 | 0.96 | +0.55 | 0.97 | +0.57 | 0.97 |
| dégagé / vent faible | 172 | +2.71 | 2.79 | +2.79 | 2.86 | +1.77 | 2.29 |
| dégagé / vent fort | 53 | -0.09 | 1.26 | -0.20 | 1.17 | +0.19 | 1.12 |
| dégagé / vent moyen | 239 | +0.90 | 1.49 | +0.92 | 1.53 | +0.83 | 1.46 |
| variable / vent faible | 211 | +1.51 | 1.91 | +1.61 | 2.01 | +1.04 | 1.72 |
| variable / vent fort | 25 | -0.21 | 0.82 | -0.22 | 0.57 | +0.10 | 0.60 |
| variable / vent moyen | 149 | +0.64 | 1.39 | +0.65 | 1.42 | +0.57 | 1.32 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 650 | +0.78 | 1.30 | +0.80 | 1.31 | +0.78 | 1.22 |
| 100-300 m | 587 | +0.93 | 1.45 | +1.08 | 1.53 | +0.72 | 1.42 |
| 300-600 m | 195 | +1.88 | 2.17 | +1.77 | 2.16 | +1.53 | 1.92 |
| >600 m | 260 | +1.19 | 1.53 | +1.12 | 1.46 | +0.97 | 1.34 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 650 | -0.59 | 1.17 | -0.56 | 1.16 |
| 100-300 m | 585 | -0.76 | 1.29 | -0.61 | 1.24 |
| 300-600 m | 195 | -0.65 | 1.06 | -0.77 | 1.09 |
| >600 m | 260 | -1.12 | 1.41 | -1.20 | 1.38 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 462 | -0.91 | 1.28 | -0.88 | 1.24 |
| variable | 385 | -0.97 | 1.33 | -0.91 | 1.30 |
| couvert | 843 | -0.54 | 1.17 | -0.51 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 441 | -2.64 | 6.11 | -2.69 | 6.11 |
| 100-300 m | 63 | -4.52 | 8.23 | -3.18 | 7.97 |
| 300-600 m | 189 | +5.23 | 10.58 | +6.47 | 10.34 |
| >600 m | 189 | -2.83 | 10.33 | +2.34 | 11.41 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 365 | +0.87 | 7.77 | +0.97 | 7.41 |
| fort | 114 | -5.13 | 10.89 | +2.12 | 12.94 |
| moyen | 403 | -1.80 | 7.67 | -0.79 | 7.76 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 585 | +0.08 | 0.09 |
| faible (0,1-2) | 451 | -0.05 | 0.59 |
| modérée (2-10) | 235 | -2.66 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 129 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.3 K/km** (1321 cas).
- `LAPSE_TX` ≈ **-7.7 K/km** (1690 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
