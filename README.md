# 🎵 Melodía TV — Juego Musical para Smart TV LG

**Melodía TV** es una aplicación web en un único archivo ([index.html](index.html)) con HTML, CSS y JavaScript integrados, diseñada especialmente para que niños de alrededor de 9 años aprendan a leer las notas musicales en el pentagrama divirtiéndose desde el salón en una **televisión LG (webOS)**, ordenador o tablet.

---

## ✨ ¿Qué puede hacer el programa?

### 1. 🎮 Modos de juego con vidas
- **1 Jugador (Aventura Musical):**
  - El jugador cuenta con vidas en forma de corazones (`❤️`), sube de nivel a medida que acierta (*Explorador → Aprendiz → Melodía → Estrella Rock → Maestro Sinfónico*) y guarda automáticamente su **récord de puntuación** en el navegador (`localStorage`).
- **2 Jugadores (¡Duelo Musical en TV!):**
  - Modo por turnos para jugar frente a la tele pasándose el mando o pulsando en pantalla.
  - Cada jugador elige su propio **personaje/avatar** (🦊 Zorro Rock, 🐼 Panda Pop, 🦄 Uni Melodía, 🤖 Robo Synth, 🐱 Gato Jazz, 🦖 Dino Ritmo), tiene sus propias vidas, su marcador y un indicador luminoso de turno.
  - Al quedarse uno de los jugadores sin corazones, se celebra la victoria del ganador con confeti y trofeo.

### 2. 🎯 Niveles de dificultad y Claves musicales
- **🌟 Fácil:** Notas pintadas con colores mágicos (estilo *Boomwhackers*), pista de posición en el pentagrama, **4 vidas** y sin reloj de presión.
- **🔥 Normal:** Lectura real con notas negras (sin pista de color), escala ampliada, **3 vidas** y barra de tiempo generosa.
- **🚀 Experto:** Lectura rápida con reloj más veloz y **doble puntuación (x2)**.
- **Selector de Clave:** Se puede practicar en **Clave de Sol**, en **Clave de Fa**, o en modo **¡Ambas!** (mezcla aleatoria de las dos claves).

### 3. 🎉 Mecánicas divertidas para niños
- **Mascota animada ("Solcito"):** Reacciona a cada acierto, se pone gafas de sol cuando consigues una racha de fuego (`x2`, `x3`, `x4`) y anima si te equivocas.
- **Corazón extra por racha:** Si encadenas **7 aciertos seguidos** y te falta alguna vida, recuperas un corazón (`+❤️`).
- **Confeti animado** en pantalla en grandes rachas y al ganar.
- **Aprendizaje tras cada error:** Si fallas una nota, la app ilumina el botón correcto, revela el nombre sobre el pentagrama y hace sonar la nota real para ayudar a memorizarla.
- **Sonido musical real integrado (Web Audio API):** No necesita archivos MP3 ni conexión a internet; sintetiza las frecuencias reales de cada nota (`Do`, `Re`, `Mi`, `Fa`, `Sol`, `La`, `Si`) y efectos sonoros, con botón para silenciar/activar sonido.

### 4. 🎼 Guía Interactiva de Notas y Claves (Correspondencia visual y escrita)
- Sección dedicada para ver la correspondencia entre las **notas dibujadas en el pentagrama** (con su clave en SVG de alta definición) y las **notas escritas** (`DO`, `RE`, `MI`, `FA`, `SOL`, `LA`, `SI` junto a su cifrado americano `C`, `D`, `E`, `F`, `G`, `A`, `B`).
- Permite cambiar entre **Clave de Sol** y **Clave de Fa**, explicando de forma sencilla qué indica cada clave.
- Al elegir cualquier nota (en el pentagrama o en la barra inferior) se ilumina su posición, suena su tono musical y muestra un **truco de memoria** para recordarla.
- Botón **▶ Tocar Escala Completa** que reproduce y recorre automáticamente toda la escala paso a paso.
- Resumen rápido de qué notas van en las **5 líneas** y cuáles en los **4 espacios**.

---

## 📺 Controles pensados para Televisión LG (webOS)

La interfaz está adaptada a pantallas panorámicas `16:9` con botones grandes, alto contraste y borde luminoso de enfoque:

| Control en Mando LG / Teclado | Acción |
| --- | --- |
| **Flechas** (`◀ ▲ ▼ ▶`) | Mover el foco luminoso entre todos los botones de la pantalla |
| **OK / Enter** | Seleccionar el botón enfocado |
| **Puntero Magic Remote / Ratón / Táctil** | Hacer clic directamente en cualquier botón o nota del pentagrama |
| **Teclas numéricas `1` a `7`** | Responder al instante durante la partida (`1=DO`, `2=RE`, `3=MI`, `4=FA`, `5=SOL`, `6=LA`, `7=SI`) |
| **Teclas `1` a `8` (en la Guía)** | Seleccionar y escuchar cada nota de la escala |
| **Tecla `0`** | Volver a escuchar la nota actual |
| **Botón Atrás (`Back` / `Escape`)** | Regresar al menú principal |

---

## 🚀 Cómo abrirlo en tu TV LG

Al ser un único archivo HTML sin dependencias externas, tienes varias formas muy sencillas de abrirlo en el navegador web de tu televisor LG:

1. **En red local desde tu PC (la forma más rápida):**
   - Abre una terminal en la carpeta del proyecto y ejecuta un servidor local sencillo (por ejemplo, `python -m http.server 8080`).
   - En el navegador de la TV LG, escribe la dirección IP de tu ordenador seguida del puerto: `http://TU-IP-LOCAL:8080`.
2. **Alojándolo gratis en internet:**
   - Sube el archivo `index.html` a **GitHub Pages**, **Netlify Drop** o **Vercel** y guarda la dirección en los favoritos del navegador de tu TV LG para abrirlo siempre con un clic.
3. **En PC o tablet:**
   - Haz doble clic directamente sobre [index.html](index.html).
