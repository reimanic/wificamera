# wificamera (Cámara de Vigilancia Wi-Fi)

[Español](#español) | [English](#english)

---

<a name="español"></a>
## 🇪🇸 Español

**wificamera** es una aplicación Android desarrollada en **Kotlin** con **Jetpack Compose** y **CameraX** que convierte cualquier teléfono Android en desuso en una cámara de vigilancia local con transmisión de video y audio en tiempo real a través de tu propia red Wi-Fi, sin servidores externos ni suscripciones.

### ✨ Características principales
- **Modo Cámara (Transmisor) y Modo Servidor (Receptor)** en la misma aplicación.
- **Descubrimiento automático (NSD / ZeroConf)** de cámaras en la red local y conexión manual por dirección IP.
- **Video y audio en tiempo real** mediante sockets TCP (`CameraX` con salida `RGBA_8888` y audio PCM de 16 bits a `44.1 kHz`).
- **3 niveles de calidad / ancho de banda**: Alto (100%), Medio (50%) y Bajo (25%).
- **Seguridad local**: contraseña persistente de 6 dígitos (autogenerada o personalizable) y nombre/ubicación personalizada para cada cámara.
- **Multilenguaje integrado**: Español e Inglés.
- **Verificación automática de actualizaciones** al iniciar la app contra el sitio web oficial.
- **Web oficial incluida (`web/`)**: página en PHP bilingüe (ES/EN) con historial de cambios, contador de descargas, endpoint JSON (`version.php`) y controlador de descargas (`download.php`) con protección anti-DoS (límite de tasa por IP y token temporal de sesión).

### 📋 Requisitos
- **Android**: 7.0 (API 24) o superior.
- **Red**: Ambos dispositivos (transmisor y receptor) conectados a la misma red Wi-Fi local.
- **Permisos**: Cámara, micrófono y estado de Wi-Fi/red local.

### 🌐 Sitio web y descarga
- Web oficial: https://lightcoral-turtle-139270.hostingersite.com/wificamera

### 💛 Apoyar el proyecto
Si esta aplicación te resulta útil, puedes apoyar su desarrollo mediante PayPal (`reimg1981@gmail.com`).

---

<a name="english"></a>
## 🇺🇸 English

**wificamera** is an Android application built with **Kotlin**, **Jetpack Compose**, and **CameraX** that turns any spare Android phone into a local Wi-Fi surveillance camera with real-time video and audio streaming over your own local network—no external servers or subscriptions required.

### ✨ Key Features
- **Camera Mode (Transmitter) & Server Mode (Receiver)** in a single app.
- **Automatic camera discovery (NSD / ZeroConf)** on the local network, plus manual IP connection.
- **Real-time video and audio** over local TCP sockets (`CameraX` `RGBA_8888` frames and 16-bit PCM audio at `44.1 kHz`).
- **3 quality / bandwidth levels**: High (100%), Medium (50%), and Low (25%).
- **Local privacy**: persistent 6-digit password (auto-generated or customizable) and custom camera location name.
- **Built-in localization**: Spanish and English.
- **Automatic update check** on app launch against the official website.
- **Companion PHP website (`web/`)**: bilingual (ES/EN) landing page with changelog, download counter, JSON version endpoint (`version.php`), and DoS-protected download handler (`download.php` with per-IP rate limiting and session tokens).

### 📋 Requirements
- **Android**: 7.0 (API 24) or higher.
- **Network**: Both devices (transmitter and receiver) connected to the same local Wi-Fi network.
- **Permissions**: Camera, microphone, and Wi-Fi/network state.

### 🌐 Website & Download
- Official site: https://lightcoral-turtle-139270.hostingersite.com/wificamera

### 💛 Support
If you find this app useful, you can support its development via PayPal (`reimg1981@gmail.com`).
