# RustStore — Tienda Oficial de Apps en Rust

Colección de aplicaciones nativas de escritorio hechas en **Rust** (streaming, audio, música, utilidades y gaming), con **instalación en 1 clic** y **actualizaciones automáticas en vivo**.

## Cómo empezar (Recomendado)

1. **Descargá el Launcher [`RustStore.exe` v1.0.0](https://github.com/AgustinMilesi/ruststore-releases/releases/download/ruststore-client-v1.0.0/RustStore.exe)** (7.83 MB).
2. Abrí `RustStore.exe` (no requiere instalador). Si aparece **Windows SmartScreen** ("Windows protegió su PC"), hacé clic en **"Más información" → "Ejecutar de todas formas"** (pasa con todos los `.exe` independientes sin certificado comercial pago).
3. Elegí las apps que quieras en la pestaña **Tienda** y tocá **Instalar en Launcher**.
4. **Actualizaciones en vivo**: cada vez que se publique una mejora o arreglo en cualquier app (o en el propio `RustStore.exe`), te aparece el botón **Actualizar** automáticamente dentro de la tienda — no hace falta volver a pedir links ni bajar nada a mano.

> **Portal Web en vivo (sin instalar launcher):** [https://agustinmilesi.github.io/ruststore-releases/](https://agustinmilesi.github.io/ruststore-releases/)

---

## Tabla rápida de descargas

| App | Categoría | Versión | Paquete | Descarga directa |
|---|---|---|---|---|
| **DeckOS** | Streaming | `v0.1.0` | .ZIP completo | [Descargar (5.68 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/deckos-v0.1.0/deckos-v0.1.0.zip) |
| **RustTube PNG** | Streaming | `v0.1.0` | .ZIP completo | [Descargar (2.87 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rusttube-png-v0.1.0/rusttube-png-v0.1.0.zip) |
| **RustCam Studio** | Streaming | `v0.1.0` | .ZIP completo | [Descargar (4.04 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rustcam-studio-v0.1.0/rustcam-studio-v0.1.0.zip) |
| **TikTok Live Hub** | Streaming | `v1.0.0` | .ZIP completo | [Descargar (7.93 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/tiktok-live-hub-v1.0.0/tiktok-live-hub-v1.0.0.zip) |
| **Iniciar Directo** | Utilidades | `v1.0.0` | .EXE directo | [Descargar (4.10 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/iniciar-directo-v1.0.0/iniciar-directo.exe) |
| **Actualizar AGY** | Utilidades | `v1.0.0` | .EXE directo | [Descargar (4.19 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/actualizar-agy-v1.0.0/actualizar-agy.exe) |
| **Apagar PC** | Utilidades | `v1.0.0` | .EXE directo | [Descargar (4.11 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/apagar-pc-v1.0.0/apagar-pc.exe) |
| **Bot Fort** | Gaming | `v1.0.0` | .EXE directo | [Descargar (4.17 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/bot-fort-v1.0.0/bot-fort.exe) |
| **YouTube Music RS** | Música | `v0.4.1` | .ZIP completo | [Descargar (18.45 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/ytm-rs-v0.4.1/ytm-rs-v0.4.1.zip) |
| **whatRust** | Comunicación | `v0.7.1` | .EXE directo | [Descargar (6.73 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/whatrust-v0.7.1/whatrust.exe) |
| **Spotifast** | Música | `v0.17.3` | .EXE directo | [Descargar (35.07 MB)](https://github.com/AgustinMilesi/ruststore-releases/releases/download/spotifast-v0.17.3/spotifast.exe) |

---

## Guía paso a paso para que cada app ande perfecto

### DeckOS (`deckos-host.exe`)
_Convierte cualquier celular Android en una consola táctil de macros y telemetría (CPU/GPU/RAM/Red) para Windows vía ADB o Wi-Fi. Incluye deckos-host.exe, cliente APK y agentes._

**Requisitos:**
- Windows 10/11 (64-bit)
- Celular Android (USB con Depuración USB o mismo Wi-Fi)
- ADB (Platform Tools) si querés conexión por cable USB

**Cómo instalar y hacerla andar:**
1. Instalá DeckOS desde RustStore (o descomprimí el .ZIP completo en una carpeta sin borrar el APK ni los agentes).
2. Abrí `deckos-host.exe` en tu PC. Si aparece el aviso de Firewall de Windows, permití el acceso en Red Privada (usa TCP :8765 y UDP :8766 para autodescubrimiento).
3. Conectá tu celular Android por USB con 'Depuración USB' activada y tocá 'Configurar Celular' dentro de DeckOS para instalar `deckos-client.apk` y crear el túnel USB sin lag.
4. Alternativa Wi-Fi: pasá `deckos-client.apk` al celular, instalalo manualmente y conectá ambos dispositivos al mismo Wi-Fi: se detectan solos.
5. Opcional (solo celulares con root/Magisk): los archivos `deckos-agent-*` habilitan el cuidado de batería automático (límite 80%).

- Descarga directa (`v0.1.0`): [deckos-v0.1.0.zip](https://github.com/AgustinMilesi/ruststore-releases/releases/download/deckos-v0.1.0/deckos-v0.1.0.zip) (5.68 MB)
- Solo ejecutable: [deckos-host.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/deckos-v0.1.0/deckos-host.exe) (3.39 MB)
- SHA-256 (`deckos-host.exe`): `985cb139b306eb20703f6129e41f00d647f63b8354f37a1021150ff57a0fba47`

### RustTube PNG (`rusttube-png.exe`)
_Motor PNGTuber ultra-liviano en Rust con detección de voz en tiempo real y driver de cámara virtual propia (rusttube_vcam.dll) para OBS, Discord y TikTok._

**Requisitos:**
- Windows 10/11 (64-bit)
- Permisos de Administrador (1 sola vez) para registrar la cámara virtual
- Micrófono configurado en Windows

**Cómo instalar y hacerla andar:**
1. Instalá RustTube PNG desde RustStore (o descomprimí TODO el .ZIP en una carpeta fija; NO muevas `rusttube_vcam.dll` después de registrarla).
2. PASO OBLIGATORIO (1 sola vez): hacé clic en el botón 'Ejecutar script de configuración' de RustStore o ejecutá `instalar_camara_admin.bat` y aceptá el cartel de Administrador. Esto registra `rusttube_vcam.dll` en Windows.
3. Reiniciá OBS Studio, Discord o TikTok LIVE Studio.
4. Abrí `rusttube-png.exe`, cargá tus imágenes de avatar (boca cerrada / boca abierta / parpadeo), elegí tu micrófono y ajustá el umbral de voz.
5. En OBS/Discord/TikTok agregá una cámara y elegí 'RustTube Virtual Camera'.
6. Si algún día querés quitar la cámara virtual del sistema, ejecutá `desinstalar_camara.bat`.

- Descarga directa (`v0.1.0`): [rusttube-png-v0.1.0.zip](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rusttube-png-v0.1.0/rusttube-png-v0.1.0.zip) (2.87 MB)
- Solo ejecutable: [rusttube-png.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rusttube-png-v0.1.0/rusttube-png.exe) (5.19 MB)
- SHA-256 (`rusttube-png.exe`): `1e265212ef1066c8998fe7e799fbb01f70bb0a89d79e3cb8d2fa6e7946378b12`

### RustCam Studio (`rustcam-studio.exe`)
_Transmite la cámara del celular a tu PC por red local con decodificación H.264/JPEG de baja latencia y cámara virtual DirectShow (rustcam_vcam.dll)._

**Requisitos:**
- Windows 10/11 (64-bit)
- Permisos de Administrador (1 sola vez) para registrar la cámara virtual
- PC y celular conectados a la misma red Wi-Fi

**Cómo instalar y hacerla andar:**
1. Instalá RustCam Studio desde RustStore (o descomprimí el .ZIP completo en una carpeta fija).
2. PASO OBLIGATORIO (1 sola vez): tocá 'Ejecutar script de configuración' o corré `instalar_camara_admin.bat` como Administrador para registrar `rustcam_vcam.dll`.
3. Abrí `rustcam-studio.exe` y permití el acceso en el Firewall de Windows (Red Privada) cuando lo pida.
4. Escaneá el código QR que muestra RustCam Studio desde el navegador de tu celular (aceptá el certificado local HTTPS si el navegador pregunta y otorgá permiso de cámara).
5. Reiniciá OBS / Discord / TikTok LIVE Studio y elegí 'RustCam Studio Virtual Camera'.
6. Para desinstalar el driver virtual en el futuro, ejecutá `desinstalar_camara.bat`.

- Descarga directa (`v0.1.0`): [rustcam-studio-v0.1.0.zip](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rustcam-studio-v0.1.0/rustcam-studio-v0.1.0.zip) (4.04 MB)
- Solo ejecutable: [rustcam-studio.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/rustcam-studio-v0.1.0/rustcam-studio.exe) (7.44 MB)
- SHA-256 (`rustcam-studio.exe`): `28100f7a3aeb9d8f339b4a0011b5e78c6fe854dbe109634fc543b554e3766ca3`

### TikTok Live Hub (`tiktok-live-hub.exe`)
_Centro de control completo para directos en TikTok: alertas interactivas, sonidos, overlays web en vivo, bridge y motor TTS con loquendo-worker32.exe._

**Requisitos:**
- Windows 10/11 (64-bit)
- Node.js 18+ (solo si usás el bridge de eventos de TikTok Live)
- Voces SAPI5 32-bit / Loquendo instaladas en Windows (opcional para TTS Loquendo)

**Cómo instalar y hacerla andar:**
1. Instalá TikTok Live Hub desde RustStore (o descomprimí el .ZIP manteniendo juntas las carpetas `public/`, `bridge/`, `assets/` y `loquendo-worker32.exe`).
2. Para conectar tu chat de TikTok Live en vivo: instalá Node.js 18+, abrí una terminal en la subcarpeta `bridge/` y ejecutá `npm install` (1 sola vez).
3. Abrí `tiktok-live-hub.exe`, escribí tu usuario de TikTok (sin @) y tocá Conectar.
4. En OBS Studio / TikTok LIVE Studio agregá una 'Fuente de Navegador' apuntando a la URL de overlay que muestra la app.
5. Para TTS con voces Loquendo: `loquendo-worker32.exe` usa las voces SAPI5 32-bit instaladas en Windows (por ejemplo Jorge/Diego). Si no tenés Loquendo, igual podés usar voces de Windows/online.

- Descarga directa (`v1.0.0`): [tiktok-live-hub-v1.0.0.zip](https://github.com/AgustinMilesi/ruststore-releases/releases/download/tiktok-live-hub-v1.0.0/tiktok-live-hub-v1.0.0.zip) (7.93 MB)
- Solo ejecutable: [tiktok-live-hub.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/tiktok-live-hub-v1.0.0/tiktok-live-hub.exe) (10.77 MB)
- SHA-256 (`tiktok-live-hub.exe`): `a24dcd2f00a7f5f24c395274fdf809e13120a18222bf788d89d55065997528a6`

### Iniciar Directo (`iniciar-directo.exe`)
_Abre o cierra en un clic todas las aplicaciones de tu flujo de transmisión en vivo con indicadores de estado en tiempo real._

**Requisitos:**
- Windows 10/11 (64-bit)
- Sin dependencias externas (.EXE portable)

**Cómo instalar y hacerla andar:**
1. Descargá o instalá `iniciar-directo.exe` desde RustStore.
2. Si Windows SmartScreen muestra advertencia la primera vez: clic en 'Más información' -> 'Ejecutar de todas formas'.
3. Abrí la app para lanzar o cerrar en un clic tus herramientas de directo (TikTok Live Hub, YouTube Music RS, TikTok LIVE Studio y RustTube PNG).
4. Nota: este lanzador usa las rutas estándar del pack de streaming (`E:\Things\...` y TikTok LIVE Studio en Archivos de Programa).

- Descarga directa (`v1.0.0`): [iniciar-directo.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/iniciar-directo-v1.0.0/iniciar-directo.exe) (4.10 MB)
- SHA-256 (`iniciar-directo.exe`): `c250886ef8b2b4e0dd85e3f14156c96f1ec2ba06c0af893dc49f14dafa578966`

### Actualizar AGY (`actualizar-agy.exe`)
_Herramienta ligera en Rust para comprobar, descargar y aplicar actualizaciones de Antigravity con progreso visual._

**Requisitos:**
- Windows 10/11 (64-bit)
- Conexión a internet

**Cómo instalar y hacerla andar:**
1. Instalá o descargá `actualizar-agy.exe` (es 100% portable, no requiere instalación extra).
2. Ejecutalo: comprueba automáticamente si hay una nueva versión disponible de Antigravity.
3. Si hay actualización, seguí el botón de descarga/instalación directamente desde la ventana (cerrá Antigravity antes de aplicar el reemplazo).

- Descarga directa (`v1.0.0`): [actualizar-agy.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/actualizar-agy-v1.0.0/actualizar-agy.exe) (4.19 MB)
- SHA-256 (`actualizar-agy.exe`): `957f2bb0edb8c8cd44009093480a2dd78084a9287208b0438464b4440a4ab10c`

### Apagar PC (`apagar-pc.exe`)
_Programa el apagado, suspensión o apagado instantáneo de monitores de Windows desde una interfaz oscura y veloz en Rust._

**Requisitos:**
- Windows 10/11 (64-bit)
- Sin dependencias externas (.EXE portable)

**Cómo instalar y hacerla andar:**
1. Instalá o descargá `apagar-pc.exe` — es un único ejecutable portable listo para usar.
2. Elegí los minutos/horas del temporizador y tocá Iniciar para programar el apagado automático (podés cancelarlo en cualquier momento).
3. También incluye botón directo para apagar las pantallas sin suspender la PC (ideal para dejar descargando juegos de noche).

- Descarga directa (`v1.0.0`): [apagar-pc.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/apagar-pc-v1.0.0/apagar-pc.exe) (4.11 MB)
- SHA-256 (`apagar-pc.exe`): `8279317ab9571de36e8e99224d801961fefc1b8c39f4c5a97144f9a42ddbc38d`

### Bot Fort (`bot-fort.exe`)
_Utilidad nativa con SendInput Win32 para automatizar acciones y mantener actividad en Fortnite sin sobrecargar el sistema._

**Requisitos:**
- Windows 10/11 (64-bit)
- Ejecutar como Administrador si el juego corre con permisos elevados

**Cómo instalar y hacerla andar:**
1. Instalá o descargá `bot-fort.exe` (ejecutable único portable).
2. Si el juego está abierto con permisos de Administrador, abrí `bot-fort.exe` haciendo clic derecho -> 'Ejecutar como administrador' para que Windows permita el envío de teclas (`SendInput`).
3. Configurá los intervalos/acciones en la ventana y usá la tecla de pausa/detener cuando quieras retomar el control manual.

- Descarga directa (`v1.0.0`): [bot-fort.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/bot-fort-v1.0.0/bot-fort.exe) (4.17 MB)
- SHA-256 (`bot-fort.exe`): `ed71aa3650c288692fa2e58de97191f2311361ca4642ca8e5933f457f3a51236`

### YouTube Music RS (`ytm-rs.exe`)
_Reproductor nativo de YouTube Music compilado en Rust con Discord Rich Presence, controles multimedia y el tema Clarity personalizado._

**Requisitos:**
- Windows 10/11 (64-bit)
- Microsoft Edge WebView2 Runtime (ya incluido en Windows 11 y casi todos los Windows 10)

**Cómo instalar y hacerla andar:**
1. Instalá YouTube Music RS desde RustStore (o descomprimí TODO el .ZIP en una carpeta: es importante mantener `WebView2Loader.dll`, `libgcc_s_seh-1.dll`, `libstdc++-6.dll` y `libwinpthread-1.dll` junto a `ytm-rs.exe`).
2. Abrí `ytm-rs.exe` e iniciá sesión con tu cuenta de Google/YouTube Music la primera vez.
3. Gracias a `portable.txt`, tu sesión y ajustes se guardan en una subcarpeta `data/` al lado del ejecutable.
4. Si al abrir pide WebView2 (raro en Windows 10 viejo), descargá 'Microsoft Edge WebView2 Runtime Evergreen' gratis desde Microsoft.

- Descarga directa (`v0.4.1`): [ytm-rs-v0.4.1.zip](https://github.com/AgustinMilesi/ruststore-releases/releases/download/ytm-rs-v0.4.1/ytm-rs-v0.4.1.zip) (18.45 MB)
- Solo ejecutable: [ytm-rs.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/ytm-rs-v0.4.1/ytm-rs.exe) (37.09 MB)
- SHA-256 (`ytm-rs.exe`): `5ab60ff2c652f3afced2da932ac3ce74d78e58d50996d94aebed2a9d8daf9699`

### whatRust (`whatrust.exe`)
_Cliente de escritorio minimalista y rápido para WhatsApp escrito en Rust. Sincronizable o actualizable importando nuevos .exe en vivo._

**Requisitos:**
- Windows 10/11 (64-bit)
- Microsoft Edge WebView2 Runtime (incluido en Windows 10/11)

**Cómo instalar y hacerla andar:**
1. Instalá o descargá `whatrust.exe` desde RustStore (ejecutable único portable).
2. Abrilo y escaneá el código QR desde WhatsApp en tu celular (Dispositivos vinculados -> Vincular un dispositivo).
3. Tu sesión queda guardada automáticamente para próximos inicios.

- Descarga directa (`v0.7.1`): [whatrust.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/whatrust-v0.7.1/whatrust.exe) (6.73 MB)
- SHA-256 (`whatrust.exe`): `859688e9095cd9f1858665cccd4af979eb94a9dc55ffcdf916cfbd5a0661d874`

### Spotifast (`spotifast.exe`)
_Reproductor nativo alternativo para Spotify con bajo consumo de RAM. Listo para descarga directa y actualización en vivo._

**Requisitos:**
- Windows 10/11 (64-bit)
- Cuenta de Spotify

**Cómo instalar y hacerla andar:**
1. Instalá o descargá `spotifast.exe` desde RustStore (ejecutable único portable).
2. Abrilo e iniciá sesión con tu cuenta de Spotify.
3. Si Windows SmartScreen pregunta la primera vez, clic en 'Más información' -> 'Ejecutar de todas formas'.

- Descarga directa (`v0.17.3`): [spotifast.exe](https://github.com/AgustinMilesi/ruststore-releases/releases/download/spotifast-v0.17.3/spotifast.exe) (35.07 MB)
- SHA-256 (`spotifast.exe`): `218e6907be488b8fd25db87cb7ee73544ad0bd9c0a0215140a72cabe8e8f3284`

---

## Problemas frecuentes y soluciones

- **Windows SmartScreen bloquea el `.exe`**: Es normal en software compilado de forma independiente. Clic en **Más información** → **Ejecutar de todas formas**.
- **No aparece la cámara virtual en OBS/Discord (`RustTube PNG` / `RustCam Studio`)**: Ejecutá `instalar_camara_admin.bat` como Administrador (o usá el botón **Instalar cámara virtual** dentro de RustStore) y luego reiniciá OBS/Discord.
- **Error al actualizar una app instalada**: Cerrá la app primero antes de tocar **Actualizar** (Windows bloquea archivos `.exe`/`.dll` mientras están abiertos).
- **Error de WebView2 en `YouTube Music RS` o `whatRust`**: Instalá el runtime oficial gratuito *Microsoft Edge WebView2 Evergreen*.
