# 1 - test_antenne : test de l'antenne avant SatDump

## Objectif
Vérifier que l'antenne et la USRP B210 reçoivent correctement **avant** de lancer la réception satellite avec **SatDump** (NOAA / Meteor, bande 137 MHz).

## Fichier
- `test_antenne.grc`

## Principe
```
USRP B210 (source) ──► Spectre (QT GUI Frequency Sink)
                  └──► Cascade (QT GUI Waterfall Sink)
```

## Paramètres principaux
| Paramètre | Valeur |
|---|---|
| Matériel | USRP B210 (`type=b200`), antenne `RX2` |
| Fréquence centrale | curseur de 70 MHz à 200 MHz (défaut 100 MHz) |
| Gain RX | curseur de 0 à 76 dB (défaut 40 dB) |
| Fréquence d'échantillonnage | 2 MS/s |
| Affichage | spectre (moyenné) + waterfall |

## Utilisation
1. Brancher l'antenne sur le port **RX2** de la B210.
2. Ouvrir `test_antenne.grc` dans GNU Radio Companion et lancer (▶).
3. Régler la fréquence avec le curseur, par exemple **137.9 MHz** (NOAA / Meteor).
4. Ajuster le gain RX jusqu'à voir clairement le bruit de fond sans saturation.
5. Contrôles possibles :
   - Une station FM (88-108 MHz) doit apparaître comme un pic net : l'antenne fonctionne.
   - Au passage d'un satellite, une trace doit apparaître dans le waterfall autour de 137 MHz.
6. Si tout est bon, passer à SatDump.

## Prérequis
- GNU Radio 3.10 avec les drivers UHD
- USRP B210 connectée en USB 3
