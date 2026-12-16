# 3 - Diffusion vidéo en direct (OFDM) avec USRP

## Objectif
Diffuser en **direct** la vidéo d'une webcam (avec ou sans audio) via une liaison radio **OFDM** entre deux USRP B210, et l'afficher en temps réel côté réception.

## Fichiers
| Fichier | Rôle |
|---|---|
| `tx_video_live.grc` | Émetteur OFDM : reçoit un flux vidéo MPEG-TS par **UDP (port 1235)** |
| `tx_video_audio_live.grc` | Émetteur OFDM **autonome** : capture webcam + micro avec FFmpeg (H.264/AAC), aperçu local sans son |
| `rx_video_live.grc` | Récepteur OFDM : démodule et renvoie le flux par **UDP vers le port 1234** |

## Schéma général
```
Webcam ─► FFmpeg ─► UDP 1235 ─► [tx_video_live] ═══ radio 2.437 GHz ═══► [rx_video_live] ─► UDP 1234 ─► ffplay
                                (ou tx_video_audio_live : capture intégrée)
```

## Paramètres de la liaison (à garder identiques TX/RX)
| Paramètre | Valeur |
|---|---|
| Fréquence | 2.437 GHz |
| Fréquence d'échantillonnage | 600 kHz |
| OFDM | FFT 64, préfixe cyclique 16, 48 sous-porteuses de données, 4 pilotes |
| En-tête | BPSK |
| Données | QPSK |
| Paquet | 376 octets (2 paquets MPEG-TS de 188) + CRC32 |
| Mode test | `Video Mode` / `BER Test Mode` (séquence pseudo-aléatoire pour mesurer le BER) |

Le récepteur fait : synchronisation (Schmidl & Cox), correction de fréquence, estimation de canal, égalisation, vérification CRC32, puis envoi UDP.

## Prérequis
- Windows, GNU Radio 3.10, UHD, 2 × USRP B210
- **FFmpeg** et **ffplay** installés et ajoutés au `PATH`

## Utilisation avec `tx_video_live` + `rx_video_live`

### Étape 0 : tester d'abord la webcam en local (optionnel)
Fenêtre PowerShell 1, envoi de la webcam sur le port **1237** :
```powershell
ffmpeg -f dshow -i video="HD WebCam" -vf "scale=320:240,fps=25" -c:v mpeg1video -b:v 500k -maxrate 500k -bufsize 1000k -g 12 -an -f mpegts "udp://127.0.0.1:1237?pkt_size=1316"
```
Fenêtre PowerShell 2, lecture :
```powershell
ffplay -window_title "Ma webcam en direct" "udp://127.0.0.1:1237"
```
Si la vidéo s'affiche, la webcam et FFmpeg fonctionnent.

### Étape 1 : émission
1. Lancer `tx_video_live.grc`.
2. Envoyer la vidéo **vers le port 1235**, celui qui est écouté par le GRC (même commande qu'à l'étape 0, en remplaçant `1237` par `1235` dans l'URL) :
```powershell
ffmpeg -f dshow -i video="HD WebCam" -vf "scale=320:240,fps=25" -c:v mpeg1video -b:v 500k -maxrate 500k -bufsize 1000k -g 12 -an -f mpegts "udp://127.0.0.1:1235?pkt_size=1316"
```
> Le nom de la webcam (`HD WebCam`) dépend de la machine. Lister les périphériques avec :
> `ffmpeg -list_devices true -f dshow -i dummy`

### Étape 2 : réception
1. Sur l'ordinateur récepteur, lancer `rx_video_live.grc`.
2. Lancer la lecture à faible latence :
```powershell
ffplay -fflags nobuffer -flags low_delay -window_title "Reception video SDR" "udp://127.0.0.1:1234"
```

## Variante avec audio : `tx_video_audio_live.grc`
- Plus besoin de lancer FFmpeg à la main : le bloc Python intégré capture la **webcam et le micro** (DirectShow), encode en H.264 + AAC (≈ 200 kb/s vidéo + 32 kb/s audio) et ouvre un aperçu local **muet**.
- Les champs `camera` et `microphone` du bloc sont vides : la détection est automatique (premier périphérique trouvé). Sinon, y écrire les noms exacts.
- Côté réception : mêmes `rx_video_live.grc` et même commande `ffplay` (le son est lu à la réception).

## Conseils
- Gain TX : commencer bas, augmenter progressivement. Gain RX par défaut : 17 dB.
- Toujours régler la **même fréquence d'échantillonnage** des deux côtés.
- Si l'image saccade : réduire le débit vidéo ou augmenter la fréquence d'échantillonnage.
- Émettre à faible puissance, antennes proches ou atténuateur, pour ne pas perturber le Wi-Fi (2.4 GHz).
