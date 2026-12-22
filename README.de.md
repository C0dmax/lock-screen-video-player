# Lock Screen Video Player

🌐 [English](README.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md) | **Deutsch** | [Français](README.fr.md) | [Italiano](README.it.md) | [简体中文](README.zh.md)

> **Volle Kompatibilität mit [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Unsere Video-Ebene wird strikt unterhalb der XAML-Uhr- und Widget-Ebene von `LockApp.exe` gerendert und blendet die integrierte Flip-Clock automatisch aus, sobald `Lock Screen Clock Styler` aktiv ist — so kannst du 60-FPS-Videos + Wetter-HUD mit deiner bevorzugten benutzerdefinierten Uhr kombinieren.

All-in-one **Windows 11-Sperrbildschirm-Videoplayer** mit integrierter **HTC Sense / Frutiger Aero** Flip-Clock im Glasdesign, interaktiver Mediensteuerung sowie 3D-Wetter- und System-Telemetrie-HUD — umgesetzt als eigenständiger [Windhawk](https://windhawk.net/)-Mod ganz ohne externe Skripte.

🌐 **Website, Live-Widget-Vorschau, Support & Feedback:** https://c0dmax.github.io/lock-screen-video-player/

---

![Voll-HUD Vorschau](preview_1.webp)

![Minimal Player Bar Modus](preview_2.webp)

## Funktionen
- **Hardwarebeschleunigte 60-FPS-Video-Hintergründe:** spielt `.mp4`-, `.webm`- und `.mkv`-Videos mit Ton direkt in `LockApp.exe` ab, pausiert beim Entsperren automatisch (0 % Desktop-GPU/CPU) und merkt sich die Wiedergabeposition pro Video über Sperrungen, Playlists und Neustarts hinweg.
- **Ordner-Playlist-Modus:** Lasse **Video filename** leer, um alle Videos in `LocalState` automatisch abzuspielen (oder nach Ende eines Videos automatisch zum nächsten zu wechseln).
- **3 HUD-Anzeigemodi:**
  - **Full HUD:** plastische **HTC Sense / Frutiger Aero** Flip-Clock + 3D-Wetter- und Telemetrie-HUD.
  - **Minimal Player Bar:** kompakte Leiste unten (`Prev / Play / Next`, Suchleiste, Timer, Stummschaltung & Lautstärke), die nach 3 s Mausinaktivität abblendet und bei Bewegung wieder erscheint.
  - **Clean Ambient:** reines Vollbildvideo ohne UI und mit stummgeschaltetem Ton.
- **HTC Sense Flip-Clock & Mediensteuerung:** animierte Klappziffern, Datum in Systemsprache, Tastaturlayout- & `CAPS`-Anzeige, klickbare Suchleiste, Lautstärkeregler und Wiedergabetasten direkt auf dem Sperrbildschirm.
- **3D-Wetter & Live-Glaseffekte:** lädt 3D-Wettersymbole im HTC Sense-Stil automatisch herunter (`iamBiB/lovelace-htc-flipclock-weather`, MIT), ruft Live-Wetter & 4-Stunden-Vorhersage über Open-Meteo ab, passt die Tag/Nacht-Glastönung an und animiert Regentropfen, Blitze, Schnee, Wind und Sterne auf dem Glas.
- **PC-Telemetrie & flexibles Layout:** Live-GPU-Last/Temperatur, RAM-Auslastung, Akkustand und Netzwerkstatus. Video, Uhr oder Wetter-HUD einzeln umschalten, linke/rechte Ecke tauschen oder Widgets nach oben verschieben.
- **Kompatibilität mit Lock Screen Clock Styler:** die integrierte automatische Erkennung hält die Video-Ebene unter `WindhawkMacosGlassClockContainer` und blendet unsere Flip-Clock automatisch aus, wenn [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) aktiv ist.
- **Diagnose-Protokollierung:** optionales rotierendes Log (max. 2 MB) unter `LocalState\Logs\lsvp_debug.log` für Fehlerberichte.

## Kompatibilität
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Die Video-Ebene (`ZIndex = 0`) wird strikt unterhalb des XAML-Uhrcontainers von `LockApp.exe` (`ZIndex = 15`) gerendert. Standardmäßig (`Lock Screen Clock Styler compatibility = Auto`) wird unsere integrierte Flip-Clock automatisch ausgeblendet, um doppelte Uhren zu vermeiden — alternativ kannst du in den Mod-Einstellungen den Background/Styler-Modus erzwingen (`Always`) oder unsere Flip-Clock behalten (`Off`).

## Einrichtung
1. Installiere **Lock Screen Video Player** in [Windhawk](https://windhawk.net/) (oder kompiliere `lock-screen-video-player.wh.cpp`).
2. Öffne den Explorer oder `Win + R` und navigiere zu:
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Kopiere** (`Ctrl+C` → `Ctrl+V`, **nicht** Ausschneiden/Verschieben) deine `.mp4`-, `.webm`- oder `.mkv`-Dateien in diesen Ordner.
4. Lasse **Video filename or full path** leer, um alle Videos in `LocalState` automatisch abzuspielen, oder gib einen bestimmten Dateinamen an (z. B. `wallpaper.mp4`).
5. Drücke `Win + L`, um deinen Bildschirm zu sperren!

## Support & Feedback
- 🌐 **Projektseite & Spenden:** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Fehlerberichte & Funktionswünsche:** [Feedback-Formular](https://tally.so/r/2jrB6M) (du kannst `LocalState\Logs\lsvp_debug.log` anhängen)

## Fehlerbehebung
- **Integriertes `Administrator`-Konto:** Windows 11 deaktiviert UWP-Apps (einschließlich `LockApp.exe`) standardmäßig auf dem versteckten integrierten `Administrator`-Konto. Verwende entweder ein normales Benutzerkonto mit Administratorrechten oder aktiviere den UAC-Administratorgenehmigungsmodus für den integrierten Administrator und starte neu:
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
