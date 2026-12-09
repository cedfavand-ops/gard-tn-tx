# Vérification Tn/Tx – stations du Gard

38 jours, 1510 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1510 | +0.98 | 1.43 | +0.84 | 1.34 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1404 | +0.94 | 1.37 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 451 | +1.04 | 1.35 | +1.13 | 1.40 | +1.07 | 1.37 |
| couvert / vent fort | 66 | +0.21 | 0.73 | -0.17 | 0.50 | -0.04 | 0.46 |
| couvert / vent moyen | 295 | +0.51 | 0.93 | +0.55 | 0.94 | +0.57 | 0.94 |
| dégagé / vent faible | 127 | +2.45 | 2.56 | +2.53 | 2.63 | +1.40 | 2.09 |
| dégagé / vent fort | 37 | -0.21 | 1.26 | -0.34 | 1.11 | +0.04 | 1.09 |
| dégagé / vent moyen | 181 | +0.96 | 1.50 | +0.98 | 1.55 | +0.88 | 1.45 |
| variable / vent faible | 197 | +1.47 | 1.90 | +1.57 | 2.00 | +1.01 | 1.73 |
| variable / vent fort | 17 | -0.20 | 0.70 | -0.25 | 0.49 | +0.18 | 0.56 |
| variable / vent moyen | 139 | +0.60 | 1.38 | +0.60 | 1.41 | +0.55 | 1.33 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 580 | +0.72 | 1.25 | +0.75 | 1.26 | +0.72 | 1.17 |
| 100-300 m | 524 | +0.85 | 1.35 | +0.99 | 1.43 | +0.66 | 1.34 |
| 300-600 m | 174 | +1.88 | 2.11 | +1.76 | 2.10 | +1.54 | 1.87 |
| >600 m | 232 | +1.26 | 1.54 | +1.19 | 1.49 | +1.03 | 1.36 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 580 | -0.55 | 1.18 | -0.52 | 1.17 |
| 100-300 m | 522 | -0.69 | 1.28 | -0.54 | 1.23 |
| 300-600 m | 174 | -0.61 | 1.04 | -0.73 | 1.06 |
| >600 m | 232 | -1.15 | 1.42 | -1.23 | 1.39 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 343 | -0.84 | 1.27 | -0.81 | 1.23 |
| variable | 353 | -0.97 | 1.35 | -0.91 | 1.32 |
| couvert | 812 | -0.52 | 1.17 | -0.48 | 1.16 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 392 | -2.58 | 6.06 | -2.64 | 6.06 |
| 100-300 m | 56 | -5.01 | 8.25 | -3.74 | 7.89 |
| 300-600 m | 168 | +4.33 | 9.68 | +5.40 | 9.32 |
| >600 m | 168 | -3.48 | 10.12 | +1.52 | 10.64 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 337 | +0.68 | 7.43 | +0.77 | 7.05 |
| fort | 97 | -6.28 | 10.74 | +0.91 | 12.14 |
| moyen | 350 | -2.20 | 7.48 | -1.22 | 7.48 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 443 | +0.11 | 0.11 |
| faible (0,1-2) | 415 | -0.02 | 0.61 |
| modérée (2-10) | 231 | -2.63 | 3.83 |
| forte (>10) | 280 | -10.34 | 17.60 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **0.97** (régression sur 94 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.5 K/km** (1198 cas).
- `LAPSE_TX` ≈ **-7.1 K/km** (1508 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
