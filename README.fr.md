# Lock Screen Video Player

🌐 [English](README.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | **Français** | [Italiano](README.it.md) | [简体中文](README.zh.md)

> **Compatibilité totale avec [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) :** Notre couche vidéo est affichée strictement sous la couche XAML de l’horloge et des widgets de `LockApp.exe`, masquant automatiquement le Flip Clock intégré lorsque `Lock Screen Clock Styler` est actif afin de combiner vidéo 60 FPS + HUD météo avec votre horloge personnalisée favorite.

Lecteur vidéo tout-en-un pour **l’écran de verrouillage de Windows 11** avec une horloge à volets **HTC Sense / Frutiger Aero** en verre épais intégrée, des contrôles multimédias interactifs et un HUD météo 3D & télémétrie système — conçu comme un mod [Windhawk](https://windhawk.net/) autonome sans aucun script externe.

🌐 **Site web, aperçu en direct, soutien & retours :** https://c0dmax.github.io/lock-screen-video-player/

---

![Aperçu HUD complet](preview_1.webp)

![Mode barre minimale](preview_2.webp)

## Fonctionnalités
- **Fond d’écran vidéo 60 FPS accéléré par matériel :** lit les vidéos `.mp4`, `.webm` et `.mkv` avec audio dans `LockApp.exe`, se met en pause automatiquement au déverrouillage (0 % GPU/CPU sur le bureau) et mémorise la position de lecture de chaque vidéo entre les verrouillages, playlists et redémarrages.
- **Mode playlist par dossier :** laissez **Video filename** vide pour lire automatiquement toutes les vidéos dans `LocalState` (ou passer automatiquement à la vidéo suivante à la fin de la lecture en cours).
- **3 modes d’affichage du HUD :**
  - **Full HUD :** horloge à volets volumétrique **HTC Sense / Frutiger Aero** + HUD météo 3D et télémétrie.
  - **Minimal Player Bar :** capsule inférieure compacte (`Prev / Play / Next`, barre de lecture, minuteur, muet & volume) qui s’atténue automatiquement après 3 s d’inactivité de la souris et se réveille au mouvement.
  - **Clean Ambient :** vidéo plein écran pure avec toute l’interface masquée et l’audio coupé.
- **Horloge à volets HTC Sense et contrôles média :** chiffres à volets animés, date dans la langue système, indicateurs de clavier et `CAPS`, barre de lecture cliquable, curseur de volume et boutons directement sur l’écran de verrouillage.
- **Météo 3D et effets en direct sur verre :** télécharge automatiquement les icônes météo 3D HTC Sense (`iamBiB/lovelace-htc-flipclock-weather`, MIT), récupère la météo en direct et les prévisions sur 4 heures via Open-Meteo, adapte la teinte jour/nuit et anime gouttes de pluie, éclairs, neige, vent et étoiles sur le verre.
- **Télémétrie PC et disposition flexible :** charge/température GPU en direct, utilisation RAM, batterie et état réseau. Activez séparément vidéo, horloge ou HUD météo, inversez les coins gauche/droite ou placez les widgets en haut.
- **Compatibilité avec Lock Screen Clock Styler :** la détection automatique intégrée maintient la couche vidéo sous `WindhawkMacosGlassClockContainer` et masque automatiquement notre Flip Clock lorsque [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) est actif.
- **Journalisation de diagnostic :** journal rotatif optionnel (max 2 Mo) enregistré dans `LocalState\Logs\lsvp_debug.log` pour les rapports de bugs.

## Compatibilité
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) :** La couche vidéo (`ZIndex = 0`) s’affiche strictement sous le conteneur XAML de l’horloge de `LockApp.exe` (`ZIndex = 15`). Par défaut (`Lock Screen Clock Styler compatibility = Auto`), notre Flip Clock intégré se masque automatiquement pour éviter les doublons — vous pouvez aussi forcer le mode Background/Styler (`Always`) ou conserver notre Flip Clock (`Off`) dans les paramètres du mod.

## Installation
1. Installez **Lock Screen Video Player** dans [Windhawk](https://windhawk.net/) (ou compilez `lock-screen-video-player.wh.cpp`).
2. Ouvrez l’Explorateur ou `Win + R` et accédez à :
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Copiez** (`Ctrl+C` → `Ctrl+V`, **ne pas** Couper/Déplacer) vos fichiers `.mp4`, `.webm` ou `.mkv` dans ce dossier.
4. Laissez **Video filename or full path** vide pour lire automatiquement toutes les vidéos dans `LocalState`, ou indiquez un nom de fichier précis (ex. `wallpaper.mp4`).
5. Appuyez sur `Win + L` pour verrouiller votre écran et profiter !

## Soutien et retours
- 🌐 **Page du projet et dons :** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Rapports de bugs et suggestions :** [Formulaire de retours](https://tally.so/r/2jrB6M) (vous pouvez joindre `LocalState\Logs\lsvp_debug.log`)

## Dépannage
- **Compte intégré `Administrator` :** Windows 11 désactive par défaut les applications UWP (y compris `LockApp.exe`) sur le compte intégré masqué `Administrator`. Utilisez soit un compte utilisateur standard avec droits administrateur, soit activez le mode d’approbation administrateur UAC pour l’administrateur intégré et redémarrez :
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
