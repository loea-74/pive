# P.I.V.E.

Panel de ayuda para Star Citizen, gratis y hecho por un fan. Se ve encima del juego y muestra el estado de tu nave, un mapa con marcadores, comercio, minería, salvamento, misiones y planos.

**No es oficial.** No está afiliado, respaldado ni patrocinado por Cloud Imperium Games ni Roberts Space Industries, y ellos no dan soporte sobre este programa.

![Salto cuántico en la pantalla de Vuelo](imagenes/salto.jpg)

## Qué puedes hacer

- Ver tu nave y tu piloto en vivo, con avisos de misiles, escudos, combustible y heridas.
- Seguir el salto cuántico y el aterrizaje sin cambiar de pantalla.
- Guiarte con el mapa y una brújula que se ve sobre el juego, y marcar lugares peligrosos.
- Buscar rutas de comercio, minería, salvamento, tiendas y planos.
- Comparar naves y ver qué contratos pagan más por hora.
- Hablarle: abre pantallas, contesta datos y manda una orden a la nave cuando se lo pides. Viene apagado.
- Recibir un recordatorio de ping. El ping lo mandas tú. Viene apagado.

## Así se ve

| **A pie** | **Cabina** |
| --- | --- |
| ![Pantalla del piloto a pie](imagenes/pie.jpg) | ![Las cuatro pantallas de Cabina](imagenes/cabina.jpg) |
| **Mapa** | **Brújula sobre el juego** |
| ![Mapa con el planeta Hurston](imagenes/mapa.jpg) | ![Brújula con un marcador de ejemplo](imagenes/brujula.jpg) |
| **Comercio** | **Minería** |
| ![Rutas de comercio](imagenes/comercio.jpg) | ![Escáner de minería](imagenes/mineria.jpg) |
| **Componentes** | **Controles** |
| ![Componentes de una nave](imagenes/componentes.jpg) | ![Botones para el juego](imagenes/controles.jpg) |

Son pantallas de la app con datos inventados de demostración.

## Descargar

1. Baja el archivo `PIVE-beta-….zip` de la [última versión](https://github.com/loea-74/pive/releases/latest).
2. Descomprime **toda** la carpeta en un lugar tuyo, por ejemplo Documentos.
3. Abre `LOEA-Orbital-Beta.exe`.

Necesitas Windows 10 u 11 con Microsoft Edge y el juego en ventana sin bordes. Para ver los datos de tu nave también hace falta [Node.js](https://nodejs.org) y activar la telemetría en las opciones del juego.

Windows puede avisar que no conoce al autor, porque el programa no está firmado.

## Aprende a usarlo

- [Instructivo en PDF](PIVE-instructivo.pdf): 14 páginas con imágenes y pasos cortos. Se lee aquí mismo, o lo puedes [descargar](https://github.com/loea-74/pive/releases/download/v0.4.13/PIVE-instructivo.pdf).
- [Video instructivo](https://github.com/loea-74/pive/releases/download/v0.4.11/PIVE-instructivo.mp4): 13 minutos, con [subtítulos](https://github.com/loea-74/pive/releases/download/v0.4.11/PIVE-instructivo.srt). Se descarga para verlo en tu PC. Se grabó con la 0.4.11, así que no salen los botones nuevos de brújula y opacidad.
- [Guía rápida](GUIA.md): para leerla aquí mismo.

Las imágenes y el video usan datos inventados de demostración.

## Qué no hace

- No juega por ti: cada botón o frase manda una sola orden, y solo cuando tú la pides.
- No cambia archivos del juego ni pide permisos de administrador.
- Nunca pide tu contraseña de RSI.

## Tus datos

La telemetría se queda en tu PC, con una excepción: las voces naturales. P.I.V.E. no tiene servidor.

**Voces naturales.** De fábrica habla una voz de Windows, sin Internet. Si eliges una voz natural (Ava, Dalia o Jorge), cada frase que dice P.I.V.E. se manda a Microsoft para crear el audio. Puede incluir datos de tu partida, como el lugar, el combustible o el saldo.

**Micrófono.** Las órdenes por voz vienen apagadas. Si las enciendes, el micrófono queda abierto mientras la consola exista. Windows reconoce las frases en tu PC, y P.I.V.E. no graba ni guarda el audio.

Aparte de eso, por Internet solo pide datos públicos a UEX, Star Citizen Wiki, GitHub (para saber si hay una versión nueva) y dos páginas de horarios del hangar ejecutivo. El detalle está en `LEEME.txt`, dentro del zip.

## Límites

Es una beta. Lo nuevo desde la 0.4.10 se probó casi todo con un simulador, todavía no dentro del juego. Los precios y yacimientos son de la comunidad y pueden estar atrasados. Las posiciones cerca de los planetas son aproximadas, y el relieve del mapa es dibujo propio, no el terreno real.

## Ayuda y privacidad

Escribe en [Issues](https://github.com/loea-74/pive/issues). Es una página pública: no pongas ahí datos personales ni tu frase de paso.

## Licencias

- Este programa se reparte gratis: sin cobros, anuncios ni patrocinios.
- Incluye archivos del Star Citizen SDK, copyright Cloud Imperium Games, sin modificar. Su licencia y avisos van dentro del zip, en `bridge/proto`.
- Datos: UEX Corp y Star Citizen Wiki (starcitizen.tools, CC BY-SA 4.0). Giro de los planetas: medidas de [VerseTime](https://github.com/dydrmr/VerseTime) y [Star-Citizen-Navigation](https://github.com/Valalol/Star-Citizen-Navigation).
- Star Citizen, Roberts Space Industries y Cloud Imperium son marcas de Cloud Imperium Rights LLC.
