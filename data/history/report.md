# Vérification Tn/Tx – stations du Gard

50 jours, 1848 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1848 | +1.03 | 1.51 | +0.89 | 1.41 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1742 | +0.99 | 1.48 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 486 | +0.95 | 1.32 | +1.04 | 1.36 | +0.98 | 1.33 |
| couvert / vent fort | 88 | +0.13 | 0.81 | -0.17 | 0.59 | -0.06 | 0.56 |
| couvert / vent moyen | 352 | +0.40 | 0.93 | +0.44 | 0.94 | +0.47 | 0.95 |
| dégagé / vent faible | 190 | +2.82 | 2.90 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 235 | +1.71 | 2.08 | +1.81 | 2.19 | +1.24 | 1.87 |
| variable / vent fort | 32 | +0.21 | 1.08 | +0.19 | 0.88 | +0.53 | 0.94 |
| variable / vent moyen | 156 | +0.71 | 1.43 | +0.71 | 1.46 | +0.63 | 1.35 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 710 | +0.81 | 1.32 | +0.84 | 1.34 | +0.82 | 1.25 |
| 100-300 m | 641 | +0.96 | 1.51 | +1.11 | 1.59 | +0.75 | 1.46 |
| 300-600 m | 213 | +1.84 | 2.18 | +1.73 | 2.19 | +1.49 | 1.94 |
| >600 m | 284 | +1.14 | 1.50 | +1.07 | 1.44 | +0.93 | 1.31 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 710 | -0.58 | 1.14 | -0.55 | 1.13 |
| 100-300 m | 639 | -0.73 | 1.26 | -0.57 | 1.21 |
| 300-600 m | 213 | -0.60 | 1.05 | -0.72 | 1.06 |
| >600 m | 284 | -1.12 | 1.41 | -1.20 | 1.38 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 497 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 423 | -0.88 | 1.30 | -0.82 | 1.26 |
| couvert | 926 | -0.53 | 1.13 | -0.49 | 1.11 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 483 | -2.88 | 6.23 | -2.95 | 6.24 |
| 100-300 m | 69 | -4.47 | 7.91 | -3.13 | 7.64 |
| 300-600 m | 207 | +4.69 | 10.74 | +5.89 | 10.49 |
| >600 m | 207 | -3.46 | 10.70 | +1.67 | 11.44 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 395 | +0.73 | 7.76 | +0.82 | 7.40 |
| fort | 126 | -6.46 | 11.69 | +0.73 | 13.11 |
| moyen | 445 | -2.07 | 7.77 | -1.10 | 7.87 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 648 | +0.08 | 0.08 |
| faible (0,1-2) | 481 | -0.07 | 0.59 |
| modérée (2-10) | 260 | -2.38 | 3.70 |
| forte (>10) | 318 | -10.29 | 16.85 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.2 K/km** (1436 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1846 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
