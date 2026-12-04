# Vérification Tn/Tx – stations du Gard

33 jours, 1380 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1380 | +0.89 | 1.37 | +0.75 | 1.29 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1274 | +0.84 | 1.30 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 404 | +0.92 | 1.26 | +1.01 | 1.30 | +0.96 | 1.27 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 289 | +0.51 | 0.93 | +0.55 | 0.93 | +0.57 | 0.94 |
| dégagé / vent faible | 98 | +2.45 | 2.58 | +2.55 | 2.67 | +1.27 | 2.13 |
| dégagé / vent fort | 36 | -0.27 | 1.24 | -0.41 | 1.08 | -0.02 | 1.06 |
| dégagé / vent moyen | 158 | +0.89 | 1.50 | +0.92 | 1.55 | +0.81 | 1.44 |
| variable / vent faible | 179 | +1.39 | 1.87 | +1.49 | 1.96 | +0.92 | 1.70 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 136 | +0.58 | 1.39 | +0.59 | 1.42 | +0.53 | 1.32 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 530 | +0.64 | 1.20 | +0.67 | 1.22 | +0.65 | 1.13 |
| 100-300 m | 479 | +0.77 | 1.31 | +0.91 | 1.39 | +0.57 | 1.32 |
| 300-600 m | 159 | +1.79 | 2.03 | +1.67 | 2.02 | +1.47 | 1.82 |
| >600 m | 212 | +1.12 | 1.43 | +1.05 | 1.38 | +0.89 | 1.24 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 530 | -0.56 | 1.20 | -0.53 | 1.19 |
| 100-300 m | 477 | -0.73 | 1.30 | -0.57 | 1.24 |
| 300-600 m | 159 | -0.61 | 1.02 | -0.74 | 1.05 |
| >600 m | 212 | -1.04 | 1.33 | -1.12 | 1.29 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 290 | -0.91 | 1.29 | -0.87 | 1.25 |
| variable | 329 | -1.02 | 1.34 | -0.96 | 1.30 |
| couvert | 759 | -0.48 | 1.16 | -0.45 | 1.15 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 357 | -2.69 | 6.35 | -2.74 | 6.35 |
| 100-300 m | 51 | -4.89 | 8.45 | -3.56 | 8.13 |
| 300-600 m | 153 | +4.54 | 10.15 | +5.68 | 9.68 |
| >600 m | 153 | -3.18 | 10.31 | +2.19 | 10.92 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 292 | +0.95 | 7.88 | +1.01 | 7.42 |
| fort | 96 | -6.34 | 10.85 | +0.92 | 12.27 |
| moyen | 326 | -2.05 | 7.62 | -1.04 | 7.63 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 370 | +0.12 | 0.13 |
| faible (0,1-2) | 358 | +0.00 | 0.67 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.90** (régression sur 70 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.1 K/km** (1113 cas).
- `LAPSE_TX` ≈ **-8.1 K/km** (1378 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
