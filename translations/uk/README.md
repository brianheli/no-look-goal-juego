# Ucraniano (uk) para SoundBall Fútbol 5

Propuesta de traducción para [la versión 0.28.0](https://github.com/brianheli/no-look-goal-juego/releases/tag/v0.28.0). El objetivo es que se pueda elegir **Українська** junto al español y al inglés. Estos archivos son recursos para integrar en el proyecto de Godot. El juego distribuido conserva su comportamiento actual.

## Textos para el lector de pantalla

- [uk.json](uk.json) contiene las 5.038 entradas de la tabla principal. Cada clave es la frase de origen en español y cada valor es la traducción al ucraniano.
- [adicionales.json](adicionales.json) reúne otras 210 cadenas, entre ellas nombres de países, clásicos, clasificaciones y avisos de la interfaz. Se pueden añadir a la misma tabla. Los dos archivos no tienen claves en común.
- [interfaz.json](interfaz.json) recoge 33 referencias agrupadas por módulo. Requieren revisión manual, en particular el selector de idioma, la guía y las voces.

Los archivos usan UTF-8. Conviene conservar los espacios al principio y al final de las frases y el orden de las variables, incluidas `%s`, `%d`, `%02d`, `%%` y `{jugador}`.

La prueba local utilizó la opción inglesa. Para la versión oficial proponemos registrar `uk` por separado. En `interfaz.json` las claves inglesas indican qué función cumple la etiqueta nueva. Por ejemplo, la referencia `English` identifica el lugar donde añadir la opción `Українська`. Hay que conservar la opción inglesa. La referencia a `SoundBall UK.html` también debe adaptarse a la ruta que se elija para la guía.

## Voces

[voces.json](voces.json) relaciona 1.128 grabaciones con los eventos de la versión 0.28.0. Hay 135 grabaciones nuevas respecto a la 0.27.0. Todos los WAV son mono, PCM de 16 bits a 22.050 Hz.

Cada entrada contiene la ruta relativa del WAV (`file`), la ruta de referencia del juego (`source_slot`), el personaje o rol (`speaker`), el evento (`event`), la variante (`take`), el texto (`text_uk`), la duración en segundos (`duration_s`) y el indicador de novedad (`new_in_028`).

Los sufijos de los archivos corresponden a las voces de referencia originales. Tanto `narrador_en` como `narrador_uk` contienen audio ucraniano en esta carpeta. El segundo sufijo identifica la variante británica en el juego original. Conviene mantener ambos narradores disponibles y resolver las rutas desde la carpeta del idioma.

Se pueden escuchar estas tres muestras.

- [Guía que indica la derecha](wav/guia/guia_en_derecha_1.wav)
- [Compañero que pide el balón](wav/comp1/comp1_en_aqui_2.wav)
- [Narración de un partido bajo la lluvia](wav/narrador_en/narrador_en_clima_lluvia_1.wav)

Para los dos avisos antiguos `voz_voy` y `voz_mia` se pueden usar [el aviso de entrada](wav/comp1/comp1_en_voy_1.wav) y [el aviso del portero](wav/portero/portero_en_mia_1.wav). Las locuciones individuales de nombres, apellidos y clubes conservan la pronunciación del juego original.

Son grabaciones previas a la mezcla. En la adaptación local se aplicaron +3,5 dB a las voces de campo y +2,5 dB a los comentarios y anuncios, con limitación suave de picos. Es importante que se sigan distinguiendo el balón y los pasos.

## Procedencia y pruebas

La traducción se preparó con asistencia de IA. Las voces se generaron con Piper y el modelo [uk_UA-ukrainian_tts-medium](https://huggingface.co/rhasspy/piper-voices/tree/main/uk/uk_UA/ukrainian_tts/medium). La narración se adaptó al tiempo disponible en cada evento.

En una compilación local se comprobó la carga del menú, la consulta de las 5.248 entradas de texto y la selección de los 1.128 clips. En esta propuesta se han ajustado las indicaciones de idioma y actualización para una integración oficial. Se han verificado los marcadores, los espacios y los archivos de audio. Quedan pendientes las pruebas en partidas completas, los modos en línea y la revisión con jugadores ucranianos.
