# Lock Screen Video Player

🌐 [English](README.md) | [Español](README.es.md) | **Português** | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Italiano](README.it.md) | [简体中文](README.zh.md)

> **Compatibilidade total com [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** Nossa camada de vídeo é renderizada estritamente abaixo da camada XAML de relógio e widgets do `LockApp.exe`, ocultando automaticamente o Flip Clock integrado quando o `Lock Screen Clock Styler` está ativo para que você combine vídeo a 60 FPS + HUD de clima com seu relógio personalizado favorito.

Reprodutor de vídeo completo para a **tela de bloqueio do Windows 11** com um relógio flip **HTC Sense / Frutiger Aero** de vidro espesso integrado, controles de mídia interativos e HUD 3D de clima e telemetria do sistema — desenvolvido como um mod autônomo do [Windhawk](https://windhawk.net/) sem scripts externos.

🌐 **Site, prévia ao vivo, suporte e feedback:** https://c0dmax.github.io/lock-screen-video-player/

---

![Prévia HUD completo](preview_1.webp)

![Modo barra mínima](preview_2.webp)

## Recursos
- **Papel de parede em vídeo a 60 FPS com aceleração por hardware:** reproduz vídeos `.mp4`, `.webm` e `.mkv` com áudio dentro do `LockApp.exe`, pausa automaticamente ao desbloquear (0% de GPU/CPU na área de trabalho) e lembra a posição de reprodução de cada vídeo entre bloqueios, playlists e reinicializações.
- **Modo playlist por pasta:** deixe **Video filename** vazio para reproduzir automaticamente todos os vídeos em `LocalState` (ou avançar automaticamente para o próximo vídeo ao terminar o atual).
- **3 modos de exibição do HUD:**
  - **Full HUD:** relógio flip volumétrico **HTC Sense / Frutiger Aero** + HUD 3D de clima e telemetria.
  - **Minimal Player Bar:** cápsula inferior compacta (`Prev / Play / Next`, barra de progresso, temporizador, mudo e volume) que escurece automaticamente após 3 s de inatividade do mouse e acorda ao mover.
  - **Clean Ambient:** vídeo em tela cheia puro com toda a interface oculta e áudio silenciado.
- **Relógio flip HTC Sense e controles de mídia:** dígitos flip animados, data no idioma do sistema, indicadores de layout de teclado e `CAPS`, barra de progresso clicável, controle de volume e botões de reprodução direto na tela de bloqueio.
- **Clima 3D e efeitos ao vivo no vidro:** baixa automaticamente ícones de clima 3D HTC Sense (`iamBiB/lovelace-htc-flipclock-weather`, MIT), busca clima ao vivo e previsão de 4 horas via Open-Meteo, adapta a tonalidade dia/noite e anima gotas de chuva, raios, neve, vento e estrelas no vidro.
- **Telemetria do PC e layout flexível:** carga e temperatura da GPU ao vivo, uso de RAM, bateria e status da rede. Ative vídeo, relógio ou HUD de clima separadamente, troque os cantos esquerdo/direito ou mova os widgets para o topo.
- **Compatibilidade com Lock Screen Clock Styler:** a detecção automática integrada mantém a camada de vídeo abaixo de `WindhawkMacosGlassClockContainer` e oculta nosso Flip Clock automaticamente quando o [Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler) está ativo.
- **Log de diagnóstico:** log rotativo opcional (máx. 2 MB) salvo em `LocalState\Logs\lsvp_debug.log` para relatos de bugs.

## Compatibilidade
- **[Lock Screen Clock Styler](https://windhawk.net/mods/lock-screen-clock-styler):** A camada de vídeo (`ZIndex = 0`) é renderizada estritamente abaixo do contêiner XAML do relógio do `LockApp.exe` (`ZIndex = 15`). Por padrão (`Lock Screen Clock Styler compatibility = Auto`), nosso Flip Clock integrado é ocultado automaticamente para não haver relógios duplicados — ou você pode forçar o modo Background/Styler (`Always`) ou manter nosso Flip Clock (`Off`) nas configurações do mod.

## Instalação
1. Instale o **Lock Screen Video Player** no [Windhawk](https://windhawk.net/) (ou compile o `lock-screen-video-player.wh.cpp`).
2. Abra o Explorador de Arquivos ou `Win + R` e acesse:
   ```text
   %LocalAppData%\Packages\Microsoft.LockApp_cw5n1h2txyewy\LocalState
   ```
3. **Copie** (`Ctrl+C` → `Ctrl+V`, **não** Recortar/Mover) seus arquivos `.mp4`, `.webm` ou `.mkv` para essa pasta.
4. Deixe **Video filename or full path** vazio para reproduzir automaticamente todos os vídeos em `LocalState`, ou informe um arquivo específico (ex.: `wallpaper.mp4`).
5. Pressione `Win + L` para bloquear a tela e aproveitar!

## Suporte e feedback
- 🌐 **Página do projeto e doações:** https://c0dmax.github.io/lock-screen-video-player/
- 🐛 **Relato de bugs e sugestões:** [Formulário de feedback](https://tally.so/r/2jrB6M) (você pode anexar `LocalState\Logs\lsvp_debug.log`)

## Solução de problemas
- **Conta integrada `Administrator`:** Por padrão, o Windows 11 desativa aplicativos UWP (incluindo `LockApp.exe`) na conta oculta `Administrator`. Use uma conta de usuário comum com privilégios de administrador ou ative o Modo de Aprovação de Administrador do UAC para o Administrator integrado e reinicie:
  ```powershell
  reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v FilterAdministratorToken /t REG_DWORD /d 1 /f
  ```
