# Vérification Tn/Tx – stations du Gard

28 jours, 1250 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1250 | +0.86 | 1.33 | +0.74 | 1.25 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1144 | +0.82 | 1.25 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 375 | +0.83 | 1.18 | +0.92 | 1.22 | +0.87 | 1.20 |
| couvert / vent fort | 65 | +0.20 | 0.73 | -0.17 | 0.51 | -0.04 | 0.47 |
| couvert / vent moyen | 283 | +0.51 | 0.92 | +0.54 | 0.93 | +0.57 | 0.93 |
| dégagé / vent faible | 81 | +2.48 | 2.59 | +2.59 | 2.68 | +1.29 | 2.16 |
| dégagé / vent fort | 30 | -0.32 | 1.34 | -0.44 | 1.17 | -0.10 | 1.16 |
| dégagé / vent moyen | 148 | +0.86 | 1.50 | +0.89 | 1.56 | +0.77 | 1.44 |
| variable / vent faible | 134 | +1.66 | 1.96 | +1.76 | 2.06 | +1.17 | 1.75 |
| variable / vent fort | 14 | -0.22 | 0.76 | -0.27 | 0.51 | +0.13 | 0.58 |
| variable / vent moyen | 120 | +0.61 | 1.38 | +0.63 | 1.42 | +0.53 | 1.31 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 480 | +0.61 | 1.17 | +0.64 | 1.18 | +0.62 | 1.09 |
| 100-300 m | 434 | +0.76 | 1.28 | +0.91 | 1.36 | +0.60 | 1.29 |
| 300-600 m | 144 | +1.70 | 1.95 | +1.58 | 1.93 | +1.41 | 1.78 |
| >600 m | 192 | +1.10 | 1.40 | +1.02 | 1.33 | +0.85 | 1.19 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 480 | -0.52 | 1.20 | -0.49 | 1.19 |
| 100-300 m | 432 | -0.66 | 1.28 | -0.51 | 1.24 |
| 300-600 m | 144 | -0.60 | 1.03 | -0.72 | 1.05 |
| >600 m | 192 | -0.93 | 1.24 | -1.01 | 1.20 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 257 | -0.87 | 1.29 | -0.83 | 1.23 |
| variable | 268 | -0.96 | 1.32 | -0.90 | 1.28 |
| couvert | 723 | -0.44 | 1.15 | -0.41 | 1.14 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 322 | -2.67 | 6.49 | -2.72 | 6.49 |
| 100-300 m | 46 | -4.91 | 8.86 | -3.52 | 8.58 |
| 300-600 m | 138 | +4.93 | 10.54 | +6.11 | 10.01 |
| >600 m | 138 | -3.34 | 10.50 | +2.35 | 10.98 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 251 | +1.29 | 8.33 | +1.32 | 7.79 |
| fort | 91 | -6.60 | 10.63 | +0.80 | 11.92 |
| moyen | 302 | -1.95 | 7.76 | -0.90 | 7.75 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 285 | +0.16 | 0.16 |
| faible (0,1-2) | 313 | +0.04 | 0.74 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.88** (régression sur 54 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+1.6 K/km** (1044 cas).
- `LAPSE_TX` ≈ **-7.9 K/km** (1248 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
