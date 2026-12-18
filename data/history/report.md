# Vérification Tn/Tx – stations du Gard

47 jours, 1770 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1770 | +1.10 | 1.55 | +0.94 | 1.44 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1664 | +1.05 | 1.51 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 455 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 80 | +0.15 | 0.85 | -0.17 | 0.59 | -0.06 | 0.56 |
| couvert / vent moyen | 313 | +0.51 | 0.96 | +0.55 | 0.97 | +0.57 | 0.97 |
| dégagé / vent faible | 190 | +2.82 | 2.90 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 235 | +1.71 | 2.08 | +1.81 | 2.19 | +1.24 | 1.87 |
| variable / vent fort | 32 | +0.21 | 1.08 | +0.19 | 0.88 | +0.53 | 0.94 |
| variable / vent moyen | 156 | +0.71 | 1.43 | +0.71 | 1.46 | +0.63 | 1.35 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 680 | +0.85 | 1.36 | +0.88 | 1.37 | +0.85 | 1.28 |
| 100-300 m | 614 | +1.04 | 1.53 | +1.19 | 1.62 | +0.82 | 1.48 |
| 300-600 m | 204 | +1.94 | 2.24 | +1.82 | 2.24 | +1.58 | 1.98 |
| >600 m | 272 | +1.20 | 1.54 | +1.13 | 1.47 | +0.98 | 1.34 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 680 | -0.59 | 1.16 | -0.56 | 1.15 |
| 100-300 m | 612 | -0.75 | 1.29 | -0.60 | 1.24 |
| 300-600 m | 204 | -0.64 | 1.06 | -0.77 | 1.08 |
| >600 m | 272 | -1.16 | 1.44 | -1.23 | 1.41 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 497 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 423 | -0.88 | 1.30 | -0.82 | 1.26 |
| couvert | 848 | -0.55 | 1.18 | -0.52 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 462 | -2.77 | 6.22 | -2.82 | 6.22 |
| 100-300 m | 66 | -4.46 | 8.05 | -3.13 | 7.79 |
| 300-600 m | 198 | +5.16 | 10.62 | +6.40 | 10.38 |
| >600 m | 198 | -3.17 | 10.50 | +1.96 | 11.41 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 383 | +0.82 | 7.75 | +0.90 | 7.40 |
| fort | 120 | -5.83 | 11.30 | +1.38 | 13.03 |
| moyen | 421 | -1.88 | 7.75 | -0.86 | 7.84 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 648 | +0.08 | 0.08 |
| faible (0,1-2) | 466 | -0.06 | 0.58 |
| modérée (2-10) | 235 | -2.66 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.6 K/km** (1358 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1768 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
