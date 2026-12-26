# Vérification Tn/Tx – stations du Gard

55 jours, 1978 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1978 | +1.03 | 1.52 | +0.89 | 1.42 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1872 | +0.99 | 1.49 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 520 | +1.00 | 1.35 | +1.09 | 1.39 | +1.02 | 1.36 |
| couvert / vent fort | 99 | +0.16 | 0.82 | -0.13 | 0.60 | -0.00 | 0.59 |
| couvert / vent moyen | 380 | +0.44 | 0.97 | +0.48 | 0.98 | +0.51 | 0.99 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 56 | -0.10 | 1.23 | -0.22 | 1.13 | +0.19 | 1.10 |
| dégagé / vent moyen | 256 | +0.96 | 1.54 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 258 | +1.55 | 2.04 | +1.65 | 2.14 | +1.10 | 1.85 |
| variable / vent fort | 39 | +0.30 | 1.17 | +0.28 | 0.93 | +0.57 | 0.97 |
| variable / vent moyen | 179 | +0.82 | 1.52 | +0.84 | 1.56 | +0.74 | 1.44 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 760 | +0.82 | 1.34 | +0.84 | 1.35 | +0.83 | 1.27 |
| 100-300 m | 686 | +0.98 | 1.54 | +1.12 | 1.63 | +0.77 | 1.50 |
| 300-600 m | 228 | +1.83 | 2.16 | +1.72 | 2.16 | +1.48 | 1.92 |
| >600 m | 304 | +1.09 | 1.47 | +1.02 | 1.39 | +0.89 | 1.27 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 760 | -0.61 | 1.14 | -0.59 | 1.13 |
| 100-300 m | 684 | -0.75 | 1.25 | -0.59 | 1.20 |
| 300-600 m | 228 | -0.62 | 1.04 | -0.75 | 1.06 |
| >600 m | 304 | -1.09 | 1.36 | -1.16 | 1.34 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 501 | -0.94 | 1.29 | -0.91 | 1.25 |
| variable | 476 | -0.87 | 1.25 | -0.81 | 1.22 |
| couvert | 999 | -0.57 | 1.13 | -0.54 | 1.12 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 518 | -2.63 | 6.28 | -2.69 | 6.28 |
| 100-300 m | 74 | -4.60 | 8.07 | -3.26 | 7.75 |
| 300-600 m | 222 | +4.99 | 10.85 | +6.28 | 10.64 |
| >600 m | 222 | -3.08 | 10.91 | +2.09 | 11.72 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 428 | +0.90 | 7.73 | +1.02 | 7.39 |
| fort | 140 | -5.14 | 11.92 | +2.12 | 13.43 |
| moyen | 468 | -2.03 | 7.91 | -1.09 | 8.01 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 712 | +0.08 | 0.09 |
| faible (0,1-2) | 521 | -0.05 | 0.61 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.7 K/km** (1545 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1976 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
