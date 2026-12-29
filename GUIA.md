# Guía rápida de P.I.V.E.

P.I.V.E. es gratis, lo hizo un fan y está en beta. No es oficial ni está afiliado a Cloud Imperium Games.

Con imágenes y pasos cortos: [instructivo en PDF](PIVE-instructivo.pdf), 14 páginas. También lo puedes [descargar](https://github.com/loea-74/pive/releases/download/v0.4.13/PIVE-instructivo.pdf).

Si prefieres verlo, está el [video instructivo](https://github.com/loea-74/pive/releases/download/v0.4.11/PIVE-instructivo.mp4) con sus [subtítulos](https://github.com/loea-74/pive/releases/download/v0.4.11/PIVE-instructivo.srt).

## 1. Instalar

1. Baja el zip de la [última versión](https://github.com/loea-74/pive/releases/latest).
2. Descomprime **toda** la carpeta, por ejemplo en Documentos.
3. Abre `LOEA-Orbital-Beta.exe`. Sale esta ventana, el controlador. Toca **Abrir overlay**.

<img src="imagenes/ctl.jpg" width="420" alt="Controlador de P.I.V.E.">

Necesitas Windows 10 u 11 con Microsoft Edge. Para ver los datos de tu nave también hace falta [Node.js](https://nodejs.org), que es gratis. Pon el juego en ventana sin bordes para ver P.I.V.E. encima.

Windows puede avisar que no conoce al autor, porque el programa no está firmado.

## 2. Conocerlo sin abrir el juego

En el primer botón del menú, toca **Recorrer todo sin el juego**. Son 20 pasos con datos inventados.

## 3. Ver los datos de tu nave

Se hace una sola vez:

1. En el juego abre el menú de opciones, entra a **Comunicaciones, FOIP, VR y Head Tracking** y baja hasta el final.
2. Pon **Telemetría del juego** en **Sí**.
3. Toca el botón de **Telemetría del juego: clave de acceso**: el juego la copia.
4. Pégala en el controlador de P.I.V.E., donde se llama frase de paso, y toca **Conectar telemetría**.

![Opciones de telemetría en el juego](imagenes/telemetria.jpg)

Si tu juego está en inglés, la pestaña es **Comms, FOIP, VR & Head Tracking** y las opciones son **Game Telemetry**, **Game Telemetry Actions** y **Game Telemetry Passphrase**.

La clave se guarda cifrada en tu PC. No la compartas con nadie. Si tocas **Regenerar**, tienes que pegar la nueva.

Si también quieres mandar órdenes a la nave desde P.I.V.E., pon **Acciones de telemetría del juego** en **Sí**. Las órdenes vienen apagadas también en P.I.V.E., y cada clic o frase manda una sola.

## 4. Qué hay en cada pantalla

| Pantalla | Para qué sirve |
| --- | --- |
| A pie / Vuelo | Cambia sola. A pie ves tu traje y tu salud. En Vuelo ves la nave, el salto cuántico y la ayuda al aterrizar |
| Mapa | Buscar lugares, armar rutas, guardar marcadores y avisar de peligro |
| Componentes | Las piezas de cada nave, dónde se compran, y comparar naves |
| Controles | Botones grandes para las acciones del juego. Puedes hacer los tuyos |
| Comercio | Rutas de compra y venta según tu bodega y tu dinero |
| Minería | Qué mineral marca tu escáner, dónde buscarlo y dónde refinar |
| Salvamento | Cuánto vale lo que recoges y dónde venderlo |
| Compra y Planos | Dónde se vende cada cosa, y qué materiales pide fabricarla |
| Contratos | Cuánto pagan y qué reputación dan |
| Sesión | Tiempo jugado, ganancias y temporizadores |

![Las cuatro pantallas de Cabina](imagenes/cabina.jpg)

Con la lupa, o **Ctrl+K**, encuentras cualquier cosa.

## 5. Cosas útiles

- **Brújula:** elige un marcador en el Mapa y toca **Guíame**. Se ve sobre el juego. Para verla siempre, toca el botón de brújula en la barra: marca también tus marcadores del planeta y tu contrato, si su texto nombra un lugar del mapa. Con el juego cerrado crea un marcador de prueba.
- **Opacidad:** con el círculo mitad claro de la barra aclaras u oscureces la consola.
- **Voz:** enciende el micrófono, di «Jarvis» y una orden, todo seguido: «Jarvis, abre el mapa». La lista está en Configuración › Glosario de voz.
- **Varios monitores:** en el controlador, toca **Pantallas** y elige qué ver en cada uno.
- **Actualizar:** en el controlador, toca **Buscar versión**. Nunca se actualiza sin que tú lo pidas.

![Brújula con un marcador de ejemplo](imagenes/brujula.jpg)

## Si algo falla

Escribe en [Issues](https://github.com/loea-74/pive/issues) qué estabas haciendo, con una captura. Es una página pública: tapa tus datos personales y nunca pongas tu frase de paso.

Los precios los reporta la comunidad y pueden estar atrasados. Lo nuevo se probó casi todo con un simulador, todavía no dentro del juego.
