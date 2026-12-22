# Lock Screen Video Player

🌐 [English](README.md) | [Español](README.es.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | **Italiano** | [简体中文](README.zh.md)

> **Piena compatibilità con [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Il nostro livello video viene renderizzato rigorosamente sotto il livello XAML dell’orologio e dei widget di `LockApp.exe`, nascondendo automaticamente il Flip Clock integrato quando `Lock Screen Clock Styler` è attivo così da poter abbinare video a 60 FPS + HUD meteo al tuo orologio personalizzato preferito.

Lettore video tutto-in-uno per la **schermata di blocco di Windows 11** con orologio a palette **HTC Sense / Frutiger Aero** in vetro spesso integrato, controlli multimediali interattivi e HUD 3D di meteo e telemetria di sistema — realizzato come mod [Windhawk](https://windhawk.net/) autonoma senza script esterni.

🌐 **Sito web, anteprima live dei widget, supporto e feedback:** https://c0dmax.github.io/lock-screen-video-player/

---

![Anteprima HUD completo](preview_1.webp)

![Modalità barra minima](preview_2.webp)

## Funzionalità
- **Sfondo video a 60 FPS con accelerazione hardware:** riproduce video `.mp4`, `.webm` e `.mkv` con audio dentro `LockApp.exe`, mette in pausa automaticamente allo sblocco (0% GPU/CPU sul desktop) e ricorda la posizione di riproduzione di ogni video tra blocchi, playlist e riavvii.
- **Modalità playlist da cartella:** lascia vuoto **Video filename** per riprodurre automaticamente tutti i video in `LocalState` (o passare automaticamente al video successivo al termine di quello attuale).
- **3 modalità di visualizzazione HUD:**
  - **Full HUD:** orologio a palette volumetrico **HTC Sense / Frutiger Aero** + HUD 3D di meteo e telemetria.
  - **Minimal Player Bar:** capsula inferiore compatta (`Prev / Play / Next`, barra di avanzamento, timer, muto e volume) che si attenua automaticamente dopo 3 s di inattività del mouse e si riattiva al movimento.
  - **Clean Ambient:** sfondo video puro a schermo intero con tutta l’interfaccia nascosta e audio disattivato.
- **Orologio a palette HTC Sense e controlli media:** cifre a palette animate, data nella lingua di sistema, indicatori di layout tastiera e `CAPS`, barra di avanzamento cliccabile, cursore del volume e pulsanti direttamente sulla schermata di blocco.
- **Meteo 3D ed effetti live sul vetro:** scarica automaticamente le icone meteo 3D HTC Sense (`iamBiB/lovelace-htc-flipclock-weather`, MIT), recupera meteo live e previsioni a 4 ore tramite Open-Meteo, adatta la tinta giorno/notte e anima gocce di pioggia, fulmini, neve, vento e stelle sul vetro.
- **Telemetria PC e layout flessibile:** carico/temperatura GPU in tempo reale, uso RAM, batteria e stato di rete. Attiva separatamente video, orologio o HUD meteo, scambia gli angoli sinistro/destro o sposta i widget in alto.
- **Compatibilità con Lock Screen Clock Styler:** il rilevamento automatico integrato mantiene il livello video sotto `WindhawkMacosGlassClockContainer` e nasconde automaticamente il nostro Flip Clock quando [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) è attivo.
- **Log diagnostico:** log rotativo opzionale (max 2 MB) salvato in `LocalState\Logs\lsvp_debug.log` per le segnalazioni di bug.

## Compatibilità
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Il livello video (`ZIndex = 0`) viene renderizzato rigorosamente sotto il contenitore XAML dell’orologio di `LockApp.exe` (`ZIndex = 15`). Per impostazione predefinita (`Lock Screen Clock Styler compatibility = Auto`), il nostro Flip Clock integrato si nasconde automaticamente per evitare orologi duplicati — oppure puoi forzare la modalità Background/Styler (`Always`) o mantenere il nostro Flip Clock (`Off`) nelle impostazioni della mod.

## Installazione
1. Installa **Lock Screen Video Player** in [Windhawk](https://windhawk.net/) (oppure compila `lock-screen-video-player.wh.cpp`).
2. Apri Esplora file o `Win + R` e vai su:
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Copia** (`Ctrl+C` → `Ctrl+V`, **non** Tagliare/Spostare) i tuoi file `.mp4`, `.webm` o `.mkv` in quella cartella.
4. Lascia vuoto **Video filename or full path** per riprodurre automaticamente tutti i video in `LocalState`, oppure inserisci un nome file specifico (es. `wallpaper.mp4`).
5. Premi `Win + L` per bloccare lo schermo e goderti il risultato!

## Supporto e feedback
- 🌐 **Pagina del progetto e donazioni:** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Segnalazione bug e richieste:** [Modulo di feedback](https://tally.so/r/2jrB6M) (puoi allegare `LocalState\Logs\lsvp_debug.log`)

## Risoluzione dei problemi
- **Account integrato `Administrator`:** Per impostazione predefinita Windows 11 disattiva le app UWP (incluso `LockApp.exe`) sull’account nascosto `Administrator`. Usa un normale account utente con privilegi di amministratore oppure abilita la modalità di approvazione amministratore UAC per l’Administrator integrato e riavvia:
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
