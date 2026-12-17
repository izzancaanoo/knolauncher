<p align="center">
  <img src="assets/icon.png" width="128" alt="Icono de KNOLAUNCHER">
</p>

<h1 align="center">KNOLAUNCHER</h1>

<p align="center">
  <b>Un launcher de consola para Android, pensado para las portátiles de doble pantalla como la AYN Thor.</b><br>
  Tus juegos, tus emuladores y tus apps en un único inicio que se maneja entero con el mando.
</p>

<p align="center">
  <a href="https://github.com/izzancaanoo/knolauncher-releases/releases/latest"><img alt="Descargar la última versión" src="https://img.shields.io/github/v/release/izzancaanoo/knolauncher-releases?label=descargar&style=for-the-badge&color=6B2FBF"></a>
  <img alt="Android 13 o superior" src="https://img.shields.io/badge/Android-13%2B-3A2A86?style=for-the-badge">
  <a href="https://github.com/izzancaanoo/knolauncher-releases/releases"><img alt="Descargas" src="https://img.shields.io/github/downloads/izzancaanoo/knolauncher-releases/total?style=for-the-badge&color=1B1F4B"></a>
</p>

<p align="center">
  <img src="assets/screenshots/home.png" width="90%" alt="Pantalla principal de KNOLAUNCHER">
</p>

## ¿Qué es?

KNOLAUNCHER sustituye la pantalla de inicio de Android por una interfaz de consola. Lee tus carpetas de ROMs (organizadas al estilo ES-DE), las agrupa por consola, descarga carátulas y abre cada juego directamente en el emulador que toque, en la pantalla que elijas.

En un dispositivo de **dos pantallas** cada una tiene su función: arriba se ve el juego o la ficha de lo que tienes seleccionado, y abajo están la biblioteca, el juego en curso, las apps y los widgets. En un dispositivo de **una pantalla** funciona igual de bien.

<p align="center">
  <img src="assets/screenshots/doble-pantalla.png" width="32%" alt="Diseño de doble pantalla">
  &nbsp;
  <img src="assets/screenshots/carpeta.png" width="64%" alt="Juegos de una carpeta">
</p>

## Funciones

**Biblioteca**
- Escaneo de carpetas de ROMs con estructura `roms/<sistema>/`, como ES-DE. Reconoce **34 sistemas**, de NES a Switch, pasando por PS2, Dreamcast o Wii U.
- Carpetas automáticas por consola, Favoritos, carpetas propias y dos carpetas especiales: **Android** (juegos de la Play Store) y **Emuladores**.
- Carpetas que puedes mover y ordenar como quieras, con carátula y fondo propios.
- Búsqueda con filtros por sistema.

**Emuladores**
- Abre cada juego directamente en el emulador, sin pasar por su menú.
- Incluye perfiles para RetroArch, Dolphin, PPSSPP, DuckStation, NetherSX2/AetherSX2, melonDS, DraStic, Azahar, Lime3DS, Mupen64Plus FZ, Flycast, Redream, Pizza Boy GBA, Eden y Peanuts Native, y puedes usar cualquier otra app.
- El emulador se puede elegir por juego o por sistema.
- Elige en qué pantalla se abren los juegos. También puede abrir apps de apoyo (guías, mapas…) en la otra pantalla.

**Carátulas y arte**
- Carátulas, fondos y logos de **SteamGridDB** y **ScreenScraper** (con tus propias claves) o desde tu galería.
- Encuadre ajustable por juego o carpeta: mover, hacer zoom, encajar o rellenar.
- Fondo a pantalla completa con el arte del juego, o una aurora animada con el color de la consola.

**Mientras juegas**
- Aviso de **juego abierto** en la pantalla principal. Con **X** lo cierras.
- La pantalla secundaria muestra el juego en curso, con cronómetro de la sesión, tiempo total y botones para volver, abrir el teclado o cerrar el juego.
- **Teclado en partida**: escribe en el juego desde la pantalla de abajo.
- Tiempo de juego registrado automáticamente por sesión.
- La pantalla secundaria se atenúa sola tras unos segundos sin usarla.

**Y además**
- Manejo completo con mando: glifos de botón, menús contextuales y teclado para mando.
- Widgets: reloj, batería, último juego, estadísticas, notas, notificaciones, RSS, RetroAchievements…
- Galería de capturas, efectos de sonido y música de fondo (integrada o tu propio archivo), temas y colores de acento.
- Copia de seguridad y exportación a `gamelist.xml`.
- **Actualizaciones automáticas** desde la propia app.

<p align="center">
  <img src="assets/screenshots/ajustes.png" width="90%" alt="Ajustes">
</p>

## Instalación

1. Descarga el archivo `knolauncher-x.y.z.apk` de la **[última versión](https://github.com/izzancaanoo/knolauncher-releases/releases/latest)**.
2. Ábrelo en el dispositivo y permite instalar apps de origen desconocido si te lo pide.
3. Pulsa el botón de inicio y elige **KNOLAUNCHER** como aplicación de inicio predeterminada.
4. Sigue el asistente: permisos, carpeta de ROMs y emuladores. Todo se puede cambiar después en Ajustes.

> **Requisitos:** Android 13 o superior. Probado en la AYN Thor; funciona en cualquier móvil o portátil Android.

### Actualizar

KNOLAUNCHER comprueba si hay versión nueva al volver al inicio y te ofrece instalarla. También puedes descargar el APK de aquí e instalarlo encima: no pierdes nada.

## Preguntas frecuentes

<details>
<summary><b>¿Cómo organizo mis ROMs?</b></summary>

Usa una carpeta por sistema dentro de una carpeta principal, igual que en ES-DE: `roms/nes`, `roms/snes`, `roms/psx`, `roms/switch`… Solo cuentan los archivos que están directamente dentro de cada carpeta de sistema. Las subcarpetas (DLC, actualizaciones…) se ignoran.
</details>

<details>
<summary><b>¿Cómo uso Peanuts Native para Switch?</b></summary>

1. En Peanuts: *Ajustes › Library › Add folder › Frontend*, apuntando a la carpeta `switch` de tus ROMs. Peanuts crea ahí un archivo `.nutshell` por juego.
2. Da a Peanuts el permiso de **acceso a todos los archivos**.
3. El juego tiene que aparecer como listo en la biblioteca de Peanuts.

KNOLAUNCHER abre los `.nutshell`/`.nup` siempre con Peanuts y va directo al juego.
</details>

<details>
<summary><b>No salen carátulas</b></summary>

Las carátulas se descargan de SteamGridDB o ScreenScraper, y cada servicio necesita tu propia clave o cuenta (son gratuitas). Configúralas en *Ajustes › Scraping*. También puedes poner cualquier imagen de tu galería: *Opciones (−) › Cambiar carátula*.
</details>

<details>
<summary><b>Un juego se abre con el emulador equivocado</b></summary>

Sobre el juego pulsa **−** (Opciones) y elige *Emulador para este juego* o *Emulador para el sistema*.
</details>

<details>
<summary><b>¿Qué datos recoge la app?</b></summary>

Ninguno. No hay analíticas ni cuentas propias. La biblioteca y los ajustes se quedan en tu dispositivo, y las claves de servicios externos (SteamGridDB, ScreenScraper, RetroAchievements, Discord) se guardan cifradas y solo se usan para hablar con esos servicios.
</details>

<details>
<summary><b>¿Cómo vuelvo al launcher de antes?</b></summary>

En Android: *Ajustes › Aplicaciones › Aplicaciones predeterminadas › Aplicación de inicio*. O desinstala KNOLAUNCHER.
</details>

## Novedades

Las notas de cada versión están en **[Releases](https://github.com/izzancaanoo/knolauncher-releases/releases)**.

## Problemas y sugerencias

¿Algo no funciona o echas algo en falta? Abre un **[issue](https://github.com/izzancaanoo/knolauncher-releases/issues)** e indica tu dispositivo, la versión de KNOLAUNCHER y, si puedes, una captura.

---

<p align="center"><sub>Este repositorio solo contiene las versiones publicadas de KNOLAUNCHER (APK firmados). KNOLAUNCHER no incluye juegos ni emuladores: usa tus propias copias. Las marcas y consolas mencionadas pertenecen a sus respectivos dueños.</sub></p>
