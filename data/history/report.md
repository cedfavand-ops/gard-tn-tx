# Vérification Tn/Tx – stations du Gard

54 jours, 1952 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1952 | +1.01 | 1.51 | +0.87 | 1.41 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1846 | +0.97 | 1.47 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 515 | +0.97 | 1.33 | +1.05 | 1.37 | +0.99 | 1.33 |
| couvert / vent fort | 93 | +0.15 | 0.81 | -0.16 | 0.57 | -0.05 | 0.55 |
| couvert / vent moyen | 371 | +0.39 | 0.93 | +0.43 | 0.94 | +0.45 | 0.94 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 56 | -0.10 | 1.23 | -0.22 | 1.13 | +0.19 | 1.10 |
| dégagé / vent moyen | 256 | +0.96 | 1.54 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 258 | +1.55 | 2.04 | +1.65 | 2.14 | +1.10 | 1.85 |
| variable / vent fort | 36 | +0.17 | 1.05 | +0.14 | 0.83 | +0.46 | 0.87 |
| variable / vent moyen | 176 | +0.76 | 1.48 | +0.78 | 1.51 | +0.68 | 1.39 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 750 | +0.80 | 1.32 | +0.82 | 1.33 | +0.80 | 1.25 |
| 100-300 m | 677 | +0.94 | 1.51 | +1.08 | 1.59 | +0.73 | 1.46 |
| 300-600 m | 225 | +1.84 | 2.16 | +1.72 | 2.17 | +1.49 | 1.93 |
| >600 m | 300 | +1.11 | 1.48 | +1.04 | 1.40 | +0.90 | 1.29 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 750 | -0.62 | 1.15 | -0.59 | 1.13 |
| 100-300 m | 675 | -0.74 | 1.24 | -0.58 | 1.19 |
| 300-600 m | 225 | -0.62 | 1.04 | -0.74 | 1.06 |
| >600 m | 300 | -1.10 | 1.37 | -1.17 | 1.34 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 501 | -0.94 | 1.29 | -0.91 | 1.25 |
| variable | 470 | -0.88 | 1.25 | -0.81 | 1.22 |
| couvert | 979 | -0.56 | 1.13 | -0.53 | 1.12 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 511 | -2.79 | 6.24 | -2.85 | 6.24 |
| 100-300 m | 73 | -4.80 | 8.05 | -3.45 | 7.71 |
| 300-600 m | 219 | +4.83 | 10.78 | +6.09 | 10.51 |
| >600 m | 219 | -3.13 | 10.91 | +2.03 | 11.71 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 425 | +0.83 | 7.71 | +0.95 | 7.36 |
| fort | 135 | -5.61 | 11.96 | +1.67 | 13.40 |
| moyen | 462 | -2.16 | 7.87 | -1.21 | 7.97 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 687 | +0.09 | 0.09 |
| faible (0,1-2) | 520 | -0.05 | 0.61 |
| modérée (2-10) | 284 | -2.09 | 3.55 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.4 K/km** (1519 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1950 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
