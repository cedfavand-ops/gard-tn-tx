# Vérification Tn/Tx – stations du Gard

32 jours, 1354 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1354 | +0.91 | 1.37 | +0.77 | 1.29 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1248 | +0.86 | 1.30 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 401 | +0.92 | 1.26 | +1.01 | 1.30 | +0.96 | 1.28 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 289 | +0.51 | 0.93 | +0.55 | 0.93 | +0.57 | 0.94 |
| dégagé / vent faible | 95 | +2.53 | 2.62 | +2.63 | 2.71 | +1.35 | 2.14 |
| dégagé / vent fort | 36 | -0.27 | 1.24 | -0.41 | 1.08 | -0.02 | 1.06 |
| dégagé / vent moyen | 157 | +0.89 | 1.50 | +0.93 | 1.55 | +0.81 | 1.45 |
| variable / vent faible | 163 | +1.51 | 1.87 | +1.60 | 1.96 | +1.02 | 1.70 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 133 | +0.64 | 1.38 | +0.65 | 1.41 | +0.57 | 1.30 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 520 | +0.66 | 1.20 | +0.69 | 1.21 | +0.67 | 1.12 |
| 100-300 m | 470 | +0.79 | 1.31 | +0.93 | 1.39 | +0.60 | 1.32 |
| 300-600 m | 156 | +1.79 | 2.02 | +1.67 | 2.01 | +1.48 | 1.82 |
| >600 m | 208 | +1.13 | 1.43 | +1.06 | 1.36 | +0.89 | 1.22 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 520 | -0.52 | 1.18 | -0.50 | 1.17 |
| 100-300 m | 468 | -0.70 | 1.28 | -0.54 | 1.23 |
| 300-600 m | 156 | -0.61 | 1.02 | -0.73 | 1.05 |
| >600 m | 208 | -1.03 | 1.32 | -1.11 | 1.28 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 286 | -0.88 | 1.27 | -0.85 | 1.22 |
| variable | 310 | -0.95 | 1.30 | -0.90 | 1.26 |
| couvert | 756 | -0.48 | 1.16 | -0.45 | 1.15 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 350 | -2.70 | 6.42 | -2.75 | 6.42 |
| 100-300 m | 50 | -4.83 | 8.46 | -3.48 | 8.14 |
| 300-600 m | 150 | +4.58 | 10.24 | +5.74 | 9.75 |
| >600 m | 150 | -3.11 | 10.39 | +2.36 | 11.02 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 282 | +1.03 | 8.02 | +1.10 | 7.54 |
| fort | 96 | -6.34 | 10.85 | +0.92 | 12.27 |
| moyen | 322 | -2.00 | 7.64 | -0.99 | 7.66 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 355 | +0.13 | 0.13 |
| faible (0,1-2) | 347 | +0.01 | 0.69 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.93** (régression sur 67 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.1 K/km** (1106 cas).
- `LAPSE_TX` ≈ **-8.1 K/km** (1352 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
