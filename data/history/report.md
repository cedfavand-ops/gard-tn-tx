# Vérification Tn/Tx – stations du Gard

43 jours, 1640 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1640 | +0.97 | 1.44 | +0.83 | 1.35 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1534 | +0.91 | 1.39 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 454 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 78 | +0.15 | 0.84 | -0.17 | 0.60 | -0.06 | 0.57 |
| couvert / vent moyen | 311 | +0.51 | 0.96 | +0.55 | 0.97 | +0.57 | 0.97 |
| dégagé / vent faible | 149 | +2.48 | 2.57 | +2.56 | 2.65 | +1.52 | 2.13 |
| dégagé / vent fort | 51 | -0.11 | 1.29 | -0.23 | 1.20 | +0.16 | 1.13 |
| dégagé / vent moyen | 225 | +0.88 | 1.49 | +0.90 | 1.53 | +0.80 | 1.45 |
| variable / vent faible | 202 | +1.47 | 1.89 | +1.58 | 1.99 | +0.99 | 1.71 |
| variable / vent fort | 22 | -0.31 | 0.73 | -0.27 | 0.55 | +0.10 | 0.56 |
| variable / vent moyen | 148 | +0.63 | 1.38 | +0.63 | 1.41 | +0.57 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 630 | +0.72 | 1.25 | +0.74 | 1.27 | +0.72 | 1.18 |
| 100-300 m | 569 | +0.85 | 1.38 | +1.00 | 1.47 | +0.66 | 1.38 |
| 300-600 m | 189 | +1.83 | 2.13 | +1.72 | 2.12 | +1.48 | 1.89 |
| >600 m | 252 | +1.21 | 1.54 | +1.14 | 1.48 | +0.99 | 1.35 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 630 | -0.59 | 1.18 | -0.56 | 1.17 |
| 100-300 m | 567 | -0.75 | 1.29 | -0.59 | 1.24 |
| 300-600 m | 189 | -0.64 | 1.07 | -0.76 | 1.09 |
| >600 m | 252 | -1.11 | 1.40 | -1.18 | 1.37 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 423 | -0.89 | 1.30 | -0.87 | 1.26 |
| variable | 372 | -0.96 | 1.33 | -0.90 | 1.30 |
| couvert | 843 | -0.54 | 1.17 | -0.51 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 427 | -2.53 | 6.12 | -2.59 | 6.11 |
| 100-300 m | 61 | -4.85 | 8.32 | -3.52 | 8.00 |
| 300-600 m | 183 | +5.07 | 10.15 | +6.32 | 9.97 |
| >600 m | 183 | -2.71 | 10.40 | +2.37 | 11.26 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 351 | +0.92 | 7.49 | +1.01 | 7.13 |
| fort | 110 | -5.12 | 11.05 | +2.03 | 12.82 |
| moyen | 393 | -1.80 | 7.73 | -0.79 | 7.81 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 545 | +0.09 | 0.09 |
| faible (0,1-2) | 439 | -0.04 | 0.59 |
| modérée (2-10) | 235 | -2.66 | 3.84 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.95** (régression sur 110 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1301 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1638 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
