# 5 - Signaux satellites NOAA et Meteor (émission + réception SatDump)

## Objectif
Rejouer des enregistrements de satellites météo avec la USRP B210 (émission), puis les **recevoir et décoder avec SatDump** pour valider toute la chaîne de la station sol, sans attendre un vrai passage.

## Fichiers
| Fichier | Signal | Source |
|---|---|---|
| `trans1.grc` | **NOAA** (APT, FM) | fichier audio `.wav` |
| `trans.grc` | **Meteor** (LRPT) | enregistrement IQ `.cf32` |

## Récupérer le signal NOAA
Enregistrement `11-13-00_137874kHz.wav` (NOAA, 137.874 MHz) :
https://www.dropbox.com/scl/fi/zi5d8bev7xlkscrrxcaus/11-13-00_137874kHz.wav?rlkey=rn1vqgdg5l995dlkk61yj4qb0&e=1&dl=0

Le placer par exemple dans `C:\Users\<nom>\Downloads\satellite\`, puis indiquer ce fichier dans le bloc **WAV File Source** de `trans1.grc`.

## Chaîne `trans1.grc` (NOAA)
```
WAV File Source ► Rational Resampler (×100) ► ×1 ► Modulateur FM (sensibilité 0.0969)
   ├► USRP Sink
   └► Spectre (QT GUI Frequency Sink)
```
| Paramètre | Valeur |
|---|---|
| Fréquence d'échantillonnage | 1 102 500 Hz |
| Fréquence d'émission | 2.462 GHz |
| Gain TX | 10 |
| Horloge maître B210 | 44.1 MHz |

> Le rééchantillonneur multiplie par 100 : le `.wav` doit donc être à **11 025 Hz** pour obtenir 1 102 500 Hz. S'il a un autre taux, adapter `interp`.

## Chaîne `trans.grc` (Meteor)
```
File Source (.cf32) ► ×0.2 ├► USRP Sink
                           └► Spectre
```
| Paramètre | Valeur |
|---|---|
| Fréquence d'échantillonnage | 222 222 Hz (celle de l'enregistrement) |
| Fréquence d'émission | 2.462 GHz |
| Gain TX | 30 |

Indiquer le chemin du fichier `meteor.cf32` dans le bloc File Source.

## Réception avec SatDump
1. Émission : lancer `trans1.grc` (ou `trans.grc`).
2. Sur la machine réceptrice, ouvrir **SatDump** → *Live processing* → source **USRP**.
3. Régler la **fréquence sur 2.462 GHz** et le **samplerate** adapté au signal.
4. Choisir le pipeline :
   - NOAA → **NOAA APT**
   - Meteor → **Meteor LRPT** (M2-x)
5. Ajuster le gain RX jusqu'à obtenir une bonne qualité, puis lancer le décodage.
6. L'image reçue doit apparaître. Contrôler d'abord l'antenne avec le projet 1 (`test_antenne`).

## Remarques
- Émettre avec une **puissance minimale**, antennes proches ou atténuateur (bande 2.4 GHz partagée avec le Wi-Fi).
- Adapter les chemins Windows des fichiers à votre machine.
