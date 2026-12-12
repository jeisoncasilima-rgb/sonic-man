# 🦔 SONIC-MAN · Fuga de Green Hill

Un clon de **Pac-Man con Sonic**: en vez de comer puntos, Sonic recoge **anillos**, y en vez de
comerse a los fantasmas, con cada **esmeralda del caos** se transforma en **Super Sonic** y
puede hacer *spin dash* contra los **badniks** que lo persiguen por el laberinto.

![Partida](preview.png)

## ▶️ Cómo jugar

Abre **`index.html`** con doble clic (o arrástralo a tu navegador). No hace falta servidor,
internet ni instalar nada: es un único archivo autocontenido.

### Controles

| Acción | Teclado | Móvil |
|---|---|---|
| Mover | `←` `↑` `↓` `→` o `W A S D` | deslizar el dedo sobre el tablero o la cruceta |
| Pausa | `P` o `Esc` | botón **Pausa** |
| Silencio | `M` | botón **Sonido** |
| Empezar | `Enter` | botón **JUGAR** |

### Reglas

- **Anillos** (puntos dorados): 10 puntos cada uno. Hay **280 por laberinto**.
- **Esmeralda del caos** (4 por nivel): 50 puntos y activan **Super Sonic** durante unos
  segundos: Sonic se vuelve dorado, los badniks se asustan y huyen, y puedes destruirlos
  encadenando **200 → 400 → 800 → 1600** puntos.
- **Objetos de bonus**: aparecen dos veces por nivel (a los 70 y 170 anillos) y valen de
  100 a 5000 puntos según el nivel: Aro, Chao, Flicky, Esmeralda, Escudo, Zapatos, Tails y Super Sonic.
- **Badniks**: cada uno persigue distinto (ver abajo). Si te tocan, pierdes una vida.
- **Vidas**: empiezas con 3 y ganas una extra al llegar a 10.000 puntos.
- **Niveles**: al comer los 280 anillos pasas de zona; los badniks van más rápido y el
  tiempo de Super Sonic se acorta.
- **Túnel lateral**: en la fila central puedes salir por un lado y aparecer por el otro.
- El **récord** se guarda en tu navegador.

### Los cuatro badniks

| Badnik | Color | Comportamiento |
|---|---|---|
| **Motobug** | rojo | Te persigue directo a tu casilla. Se acelera cuando quedan pocos anillos (*modo turbo*). |
| **Buzz Bomber** | amarillo | Intenta cortarte el paso apuntando 4 casillas por delante de ti. |
| **Crabmeat** | naranja | Flanquea: usa el vector entre el Motobug y dos casillas delante de ti. |
| **Caterkiller** | verde | Tímido: te busca si estás lejos y se refugia en su esquina si te acercas. |

Todos alternan entre **dispersión** (cada uno a su esquina) y **persecución**, y huyen cuando
comes una esmeralda. Se mueven por casillas siguiendo la IA clásica del arcade
(objetivo por personalidad, sin girar en sentido contrario, empate arriba ← abajo →).

## 🛠️ Detalles técnicos

- **Un solo archivo** (`index.html`): HTML + CSS + JavaScript, sin librerías ni recursos externos.
- **Laberinto 28 × 31** casillas, simétrico, verificado por *flood fill*: los 280 ítems son
  alcanzables, no hay callejones sin salida y la casa de los badniks está sellada al jugador.
- **Movimiento por rejilla** con interpolación (como el arcade), con reversa instantánea y
  ayuda de giro para que doblar en los cruces sea cómodo.
- **Gráficos generados por código** en Canvas 2D: Sonic (parado y hecho bola), los cuatro
  badniks, anillos, esmeraldas y objetos de bonus. Los muros se pre-renderizan una vez en un
  lienzo aparte con borde neón y resplandor.
- **Sonido sintetizado** con WebAudio (sin archivos de audio): *waka* de anillos, sirena de
  fondo que sube de tono según avanzas, jingles de muerte, nivel y vida extra.
- **Responsive**: se adapta al alto de la ventana; en pantallas táctiles aparece la cruceta.
- **Hook de depuración**: en la consola del navegador, `SONICMAN` da acceso al estado del
  juego (`SONICMAN.game`, `SONICMAN.player`, `SONICMAN.badniks`, `SONICMAN.setDir('up')`…).

## 📁 Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | El juego completo. |
| `README.md` | Este documento. |
| `preview.png` | Captura de una partida. |
| `preview_titulo.png` | Captura de la pantalla de título. |
