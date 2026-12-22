# Vérification Tn/Tx – stations du Gard

51 jours, 1874 couples station-jour. Biais = prévision − observation (°C).

## Diagnostic de fenêtre : Tn 18 h -> 18 h UTC contre Tn de nuit (21 h -> 07 h UTC)

| fenetre | n | biais tn_model | MAE tn_model | biais tn | MAE tn |
|---|---|---|---|---|---|
| 18h-18h UTC | 1874 | +1.02 | 1.52 | +0.88 | 1.42 |

| fenetre | n | biais tn_night_model | MAE tn_night_model |
|---|---|---|---|
| nuit 21h-07h UTC | 1768 | +0.98 | 1.48 |

Si l'erreur sur 18 h-18 h est nettement plus forte que sur la nuit, le minimum du modèle tombe en soirée ou en fin de fenêtre, pas au petit matin.

## Tn par situation (conditions observées de la nuit)

| situation | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| couvert / vent faible | 489 | +0.95 | 1.32 | +1.04 | 1.36 | +0.98 | 1.33 |
| couvert / vent fort | 88 | +0.13 | 0.81 | -0.17 | 0.59 | -0.06 | 0.56 |
| couvert / vent moyen | 353 | +0.40 | 0.93 | +0.44 | 0.94 | +0.46 | 0.94 |
| dégagé / vent faible | 191 | +2.82 | 2.89 | +2.90 | 2.97 | +1.90 | 2.38 |
| dégagé / vent fort | 54 | -0.08 | 1.25 | -0.20 | 1.15 | +0.19 | 1.11 |
| dégagé / vent moyen | 255 | +0.96 | 1.55 | +0.98 | 1.58 | +0.89 | 1.51 |
| variable / vent faible | 252 | +1.57 | 2.07 | +1.66 | 2.17 | +1.10 | 1.87 |
| variable / vent fort | 33 | +0.23 | 1.07 | +0.19 | 0.85 | +0.52 | 0.91 |
| variable / vent moyen | 159 | +0.75 | 1.46 | +0.76 | 1.50 | +0.68 | 1.39 |

## Tn par classe d'altitude

| alt_cls | n | biais tn_model | MAE tn_model | biais tn_plain | MAE tn_plain | biais tn | MAE tn |
|---|---|---|---|---|---|---|---|
| <100 m | 720 | +0.80 | 1.33 | +0.82 | 1.34 | +0.80 | 1.25 |
| 100-300 m | 650 | +0.94 | 1.51 | +1.09 | 1.60 | +0.73 | 1.46 |
| 300-600 m | 216 | +1.85 | 2.19 | +1.73 | 2.19 | +1.49 | 1.94 |
| >600 m | 288 | +1.15 | 1.51 | +1.09 | 1.45 | +0.94 | 1.33 |

Colonnes : `tn_model` = valeur brute ICON ; `tn_plain` = corrigée de l'altitude seule ; `tn` = carte publiée.

## Tx par classe d'altitude

| alt_cls | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| <100 m | 720 | -0.59 | 1.14 | -0.56 | 1.13 |
| 100-300 m | 648 | -0.73 | 1.25 | -0.57 | 1.20 |
| 300-600 m | 216 | -0.61 | 1.05 | -0.73 | 1.06 |
| >600 m | 288 | -1.12 | 1.40 | -1.19 | 1.37 |

## Tx par nébulosité

| neb | n | biais tx_model | MAE tx_model | biais tx | MAE tx |
|---|---|---|---|---|---|
| dégagé | 498 | -0.94 | 1.29 | -0.91 | 1.26 |
| variable | 444 | -0.88 | 1.28 | -0.82 | 1.24 |
| couvert | 930 | -0.53 | 1.13 | -0.49 | 1.11 |

## Rafales maximales (km/h) par classe d'altitude

| alt_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| <100 m | 490 | -2.87 | 6.24 | -2.93 | 6.24 |
| 100-300 m | 70 | -4.55 | 7.94 | -3.20 | 7.65 |
| 300-600 m | 210 | +4.77 | 10.80 | +5.96 | 10.54 |
| >600 m | 210 | -3.45 | 10.75 | +1.68 | 11.53 |

## Rafales maximales par vent nocturne observé

| vent_cls | n | biais gust_model | MAE gust_model | biais gust | MAE gust |
|---|---|---|---|---|---|
| faible | 406 | +0.77 | 7.76 | +0.86 | 7.40 |
| fort | 127 | -6.28 | 11.72 | +0.96 | 13.24 |
| moyen | 447 | -2.15 | 7.83 | -1.18 | 7.92 |

`gust_model` = ICON brut ; `gust` = carte publiée (corrigée de l'exposition). Les coefficients `GUST_Z_GAIN` et `GUST_SX_GAIN` se règlent à la main sur ce tableau.

## Pluie du jour civil de demain (mm) selon le cumul observé

| pluie_obs | n | biais rain | MAE rain |
|---|---|---|---|
| sec (<0,1 mm) | 650 | +0.08 | 0.08 |
| faible (0,1-2) | 501 | -0.08 | 0.60 |
| modérée (2-10) | 262 | -2.38 | 3.69 |
| forte (>10) | 320 | -10.28 | 16.81 |

Prévision d'un seul membre d'ICON, au pixel de la station : un fort écart sur un jour d'averses est attendu.

## Réglages suggérés (à examiner, pas à appliquer à l'aveugle)

- `AMP_LST_TO_AIR` ≈ **1.10** (régression sur 144 cas de nuit calme et claire ; actuel : voir config).
- `LAPSE_TN (nuits ventées ou couvertes)` ≈ **+2.3 K/km** (1445 cas).
- `LAPSE_TX` ≈ **-7.5 K/km** (1872 cas).

À valider sur des jours mis de côté avant de modifier `src/config.py`.
