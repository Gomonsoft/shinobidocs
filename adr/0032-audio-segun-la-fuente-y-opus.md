# 0032 — Audio según la fuente y Opus

- Estado: Aceptado (decisión del usuario, 2026-12-23)
- Fecha: 2026-12-23
- Pasos del pipeline: 1, 2, 4 y 6
- Revisa: [0003](0003-fuente-de-audio.md), [0004](0004-separacion-voz-instrumental.md), [0006](0006-persistencia-y-modelo-de-datos.md), [0015](0015-linea-de-tiempo-y-picos-de-voz.md) y [0027](0027-copia-de-seguridad-paquete-de-cancion-y-exportar-lrc.md), solo en el formato del audio

## Contexto
Una canción ocupa unos 68 MB porque sus tres audios se guardan en FLAC, aunque la fuente (YouTube, MP3) ya tuviera pérdida. Las medidas están en la propuesta [044](../propuestas/044-canciones-que-ocupan-menos.md).

## Alternativas consideradas

| Opción | Por canción | Decisión |
|---|---|---|
| FLAC con compresión máxima | 66 MB | No: apenas ahorra |
| Borrar la mezcla | 41 MB | No: impide volver a separar y oír «Original» |
| AAC a 192 kbps | 17 MB | No: ocupa más que Opus |
| **Opus a 160 kbps** | 14 MB | **Elegida**: libre, ya incluida en el worker (`libopus` de PyAV), sin desfase, y el usuario no distinguió las muestras a ciegas |

## Decisión
- **Mezcla.** Fuente sin pérdida: FLAC, como hasta ahora. Fuente con pérdida que Chromium reproduce (MP3, AAC en M4A, Opus o Vorbis en WebM u Ogg, hasta dos canales): el archivo tal como llegó, `fuente/mezcla.<ext>`. Otra fuente con pérdida, un video o un archivo dañado: Opus. De un video no se copia la pista sin recomprimir: al cambiarla de contenedor puede desplazarse respecto a las pistas.
- **Voz e instrumental.** Siguen a la mezcla: FLAC si es FLAC, Opus si no. El worker decodifica la mezcla a un FLAC temporal para separar.
- **Nada se convierte solo.** Una canción en FLAC se queda en FLAC hasta que la persona usa «Liberar espacio», que también convierte las de fuente sin pérdida. Así no hace falta el ajuste «Conservar la máxima calidad» de la propuesta.
- **«Liberar espacio»** (`main/almacenamiento/`): una canción cada vez. El worker (`comprimir-audio`) codifica, vuelve a decodificar y compara duración y contenido alineado; main escribe `cancion.json` y solo entonces borra los FLAC. Espera a que terminen las copias de seguridad y no toca canciones en uso. Al arrancar se borran los restos de un cierre a mitad.
- **Rutas.** `cancion.json` guarda la ruta real; no cambia su esquema. El renderer sigue pidiendo el nombre lógico `.flac` a `shinobi-media://` y main sirve el archivo que haya con su tipo MIME. La lista blanca sigue siendo cerrada.
- **Paquetes.** Un `.shinobi` con audio que no es FLAC lleva `version_formato: 2`: las versiones anteriores responden «es de una versión más nueva». Con solo FLAC sigue siendo la 1.

## Consecuencias
- Unas cinco veces menos espacio en canciones nuevas de YouTube o MP3 y en las convertidas.
- Las versiones anteriores de la app no reproducen estas canciones. No hay vuelta atrás salvo con una copia de seguridad.
- Al abrir una canción, decodificar tarda unos 0,65 s por pista en vez de 0,2 s.
- El WebM de YouTube suena 0,5 ms antes que sus pistas, constante e inaudible.

## Referencias
- https://opus-codec.org/ · https://pyav.org/ · propuesta 044
