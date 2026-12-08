# Vérification Tn/Tx – stations du Gard

37 jours, 1484 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1484 | +0.97 | 1.42 | +0.83 | 1.34 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1378 | +0.93 | 1.36 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 449 | +1.05 | 1.36 | +1.13 | 1.40 | +1.08 | 1.37 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 295 | +0.51 | 0.93 | +0.55 | 0.94 | +0.57 | 0.94 |
| dégagé / vent faible | 116 | +2.47 | 2.58 | +2.56 | 2.66 | +1.39 | 2.12 |
| dégagé / vent fort | 37 | -0.21 | 1.26 | -0.34 | 1.11 | +0.04 | 1.09 |
| dégagé / vent moyen | 171 | +0.93 | 1.49 | +0.95 | 1.54 | +0.84 | 1.43 |
| variable / vent faible | 195 | +1.48 | 1.91 | +1.57 | 2.01 | +1.00 | 1.73 |
| variable / vent fort | 16 | -0.16 | 0.69 | -0.21 | 0.47 | +0.20 | 0.59 |
| variable / vent moyen | 139 | +0.60 | 1.38 | +0.60 | 1.41 | +0.55 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 570 | +0.72 | 1.26 | +0.75 | 1.27 | +0.72 | 1.18 |
| 100-300 m | 515 | +0.85 | 1.35 | +0.99 | 1.44 | +0.66 | 1.35 |
| 300-600 m | 171 | +1.85 | 2.09 | +1.74 | 2.08 | +1.52 | 1.86 |
| >600 m | 228 | +1.19 | 1.49 | +1.12 | 1.44 | +0.97 | 1.31 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 570 | -0.55 | 1.19 | -0.52 | 1.18 |
| 100-300 m | 513 | -0.71 | 1.28 | -0.55 | 1.23 |
| 300-600 m | 171 | -0.62 | 1.04 | -0.74 | 1.06 |
| >600 m | 228 | -1.12 | 1.39 | -1.19 | 1.36 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 322 | -0.84 | 1.28 | -0.81 | 1.24 |
| variable | 350 | -0.98 | 1.35 | -0.92 | 1.32 |
| couvert | 810 | -0.52 | 1.17 | -0.49 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 385 | -2.60 | 6.10 | -2.66 | 6.10 |
| 100-300 m | 55 | -4.91 | 8.21 | -3.63 | 7.86 |
| 300-600 m | 165 | +4.43 | 9.79 | +5.52 | 9.42 |
| >600 m | 165 | -3.38 | 10.15 | +1.68 | 10.70 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 331 | +0.74 | 7.48 | +0.83 | 7.10 |
| fort | 97 | -6.28 | 10.74 | +0.91 | 12.14 |
| moyen | 342 | -2.15 | 7.52 | -1.16 | 7.53 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 431 | +0.11 | 0.12 |
| faible (0,1-2) | 401 | -0.02 | 0.62 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.92** (régression sur 84 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.8 K/km** (1185 cas).
- `LAPSE_TX` ≈ **-7.3 K/km** (1482 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
