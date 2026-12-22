# Lock Screen Video Player

🌐 [English](README.md) | **Español** | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [简体中文](README.zh.md)

> **Compatibilidad total con [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Nuestra capa de video se renderiza estrictamente debajo de la capa XAML de reloj y widgets de `LockApp.exe`, ocultando automáticamente el Flip Clock integrado cuando `Lock Screen Clock Styler` está activo para que puedas combinar video a 60 FPS + HUD de clima con tu reloj personalizado favorito.

Reproductor de video todo en uno para la **pantalla de bloqueo de Windows 11** con un reloj abatible **HTC Sense / Frutiger Aero** de cristal grueso integrado, controles multimedia interactivos y un HUD 3D de clima y telemetría del sistema — creado como un mod autónomo de [Windhawk](https://windhawk.net/) sin scripts externos.

🌐 **Sitio web, vista previa en vivo, soporte y comentarios:** https://c0dmax.github.io/lock-screen-video-player/

---

![Vista previa HUD completo](preview_1.webp)

![Modo barra mínima](preview_2.webp)

## Funciones
- **Fondo de video a 60 FPS con aceleración por hardware:** reproduce videos `.mp4`, `.webm` y `.mkv` con audio dentro de `LockApp.exe`, se pausa automáticamente al desbloquear (0 % de GPU/CPU en el escritorio) y recuerda la posición de reproducción de cada video entre bloqueos, listas y reinicios.
- **Modo de lista por carpeta:** deja **Video filename** vacío para reproducir automáticamente todos los videos en `LocalState` (o avanzar al siguiente video cuando termine el actual).
- **3 modos de visualización del HUD:**
  - **Full HUD:** reloj abatible volumétrico **HTC Sense / Frutiger Aero** + HUD 3D de clima y telemetría.
  - **Minimal Player Bar:** cápsula inferior compacta (`Prev / Play / Next`, barra de progreso, temporizador, silencio y volumen) que se atenúa automáticamente tras 3 s de inactividad del ratón y se activa al moverlo.
  - **Clean Ambient:** fondo de video puro a pantalla completa con toda la interfaz oculta y audio silenciado.
- **Reloj abatible HTC Sense y controles multimedia:** dígitos abatibles animados, fecha en el idioma del sistema, indicadores de distribución de teclado y `CAPS`, barra de progreso interactiva, control de volumen y botones de reproducción directamente en la pantalla de bloqueo.
- **Clima 3D y efectos en vivo sobre cristal:** descarga automáticamente iconos de clima 3D HTC Sense (`iamBiB/lovelace-htc-flipclock-weather`, MIT), obtiene clima en vivo y pronóstico de 4 horas mediante Open-Meteo, adapta el tinte día/noche y anima gotas de lluvia, rayos, nieve, viento y estrellas sobre el cristal.
- **Telemetría del PC y diseño flexible:** carga y temperatura de GPU en vivo, uso de RAM, estado de batería e indicadores de red. Activa por separado video, reloj o HUD de clima, intercambia esquinas izquierda/derecha o mueve los widgets arriba.
- **Compatibilidad con Lock Screen Clock Styler:** la detección automática integrada mantiene la capa de video debajo de `WindhawkMacosGlassClockContainer` y oculta nuestro Flip Clock automáticamente cuando [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) está activo.
- **Registro de diagnóstico:** registro rotativo opcional (máx. 2 MB) guardado en `LocalState\Logs\lsvp_debug.log` para reportes de errores.

## Compatibilidad
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** La capa de video (`ZIndex = 0`) se renderiza estrictamente debajo del contenedor XAML del reloj de `LockApp.exe` (`ZIndex = 15`). Por defecto (`Lock Screen Clock Styler compatibility = Auto`), nuestro Flip Clock integrado se oculta automáticamente para evitar relojes duplicados — o puedes forzar el modo Background/Styler (`Always`) o mantener nuestro Flip Clock (`Off`) en la configuración del mod.

## Instalación
1. Instala **Lock Screen Video Player** en [Windhawk](https://windhawk.net/) (o compila `lock-screen-video-player.wh.cpp`).
2. Abre el Explorador o pulsa `Win + R` y navega a:
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Copia** (`Ctrl+C` → `Ctrl+V`, **no** Cortar/Mover) tus archivos `.mp4`, `.webm` o `.mkv` en esa carpeta.
4. Deja **Video filename or full path** vacío para reproducir automáticamente todos los videos de `LocalState`, o escribe un nombre de archivo concreto (por ejemplo, `wallpaper.mp4`).
5. Pulsa `Win + L` para bloquear tu pantalla y disfrutar.

## Soporte y comentarios
- 🌐 **Página del proyecto y donaciones:** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Reporte de errores y sugerencias:** [Formulario de comentarios](https://tally.so/r/2jrB6M) (puedes adjuntar `LocalState\Logs\lsvp_debug.log`)

## Solución de problemas
- **Cuenta integrada `Administrator`:** Windows 11 desactiva por defecto las aplicaciones UWP (incluido `LockApp.exe`) en la cuenta oculta `Administrator`. Usa una cuenta de usuario normal con privilegios de administrador o habilita el modo de aprobación de administrador de UAC para la cuenta integrada y reinicia:
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
