# 044 — Canciones que ocupan menos en el disco

- Estado: Aceptada
- Origen: usuario (2026-12-23), con medidas en su biblioteca
- Fecha: 2026-12-23
- Relacionadas: ADR [0003](../adr/0003-fuente-de-audio.md), [0004](../adr/0004-separacion-voz-instrumental.md), [0006](../adr/0006-persistencia-y-modelo-de-datos.md) y [0027](../adr/0027-copia-de-seguridad-paquete-de-cancion-y-exportar-lrc.md); propuesta [035](035-ajustes-almacenamiento-y-estado-del-motor.md)

## Problema
Una canción ocupa unos 68 MB (17 MB por minuto): la mezcla, la voz y el instrumental se guardan en FLAC. Cien canciones son unos 7 GB. Si la fuente es YouTube o un MP3, el audio ya venía comprimido y el FLAC de la mezcla no mejora su calidad: solo ocupa más.

## Propuesta
El formato depende de la fuente (idea del usuario):

| Fuente | Mezcla | Voz e instrumental |
|---|---|---|
| **Con pérdida** (YouTube, MP3, M4A, OGG, Opus) | El archivo tal como llegó, sin recomprimir | Opus a 160 kbps desde la separación, también en el editor |
| **Sin pérdida** (FLAC, WAV) | FLAC en borrador; Opus a 160 kbps al marcarla como lista | Igual que la mezcla |

- Un ajuste «Conservar la máxima calidad» mantiene FLAC en las fuentes sin pérdida.
- «Liberar espacio» convierte, solo a petición, las canciones que ya existen (sección siguiente). Su descarga original no se conservó: la mezcla pasa a Opus. No se puede deshacer; el FLAC se borra después de comprobar que los archivos nuevos se decodifican y duran lo mismo.
- De un video solo se guarda la pista de audio, sin recomprimirla.

## «Liberar espacio» para bibliotecas existentes
Pedido por el usuario (2026-12-23): tiene otro equipo con bastantes canciones y poco disco, y quiere pasarlas todas a Opus desde la app.

- **Dónde:** Ajustes › Almacenamiento (sección de la propuesta [035](035-ajustes-almacenamiento-y-estado-del-motor.md); de ella solo se toma esto y el espacio que ocupan las canciones).
- **Antes de empezar:** canciones que se convertirán, espacio que ocupan, ahorro y tiempo estimados, y el aviso de que no se puede deshacer y de que las versiones anteriores de la app no las abrirán. Ofrece hacer antes una copia de seguridad en otro disco. Se confirma una vez.
- **Con el disco casi lleno:** convierte **una canción cada vez** y borra sus FLAC antes de pasar a la siguiente. Solo necesita libre lo que ocupa una canción en Opus (unos 15 MB) más un margen, y el espacio crece según avanza. Si no cabe ni una, lo dice y no toca nada.
- **Por canción:** escribe los Opus con nombre temporal, comprueba que se decodifican y duran lo mismo, actualiza `cancion.json` de forma atómica y solo entonces borra los FLAC. Si algo falla, esa canción se queda como estaba y se sigue con las demás.
- **Se puede parar y continuar**, también tras cerrar la app o un apagón: cada canción está entera en un formato o en el otro. Al volver, limpia los temporales y sigue con las que faltan.
- **No toca** letra, tiempos, cantantes ni estilo. Salta las canciones en uso (abiertas, sonando, separándose o exportándose) y las deja para el final o para otra vez.
- **Al terminar:** cuánto se liberó y qué canciones no se pudieron convertir, con el motivo.
- También por canción o por selección desde la Biblioteca: fuera de la primera entrega.

## Medidas (2026-12-23)
Copias temporales de 6 canciones terminadas (3:56 de media), Windows:

| Por canción | Mezcla | Instrumental | Voz | Total |
|---|---|---|---|---|
| Hoy, FLAC | 26,4 MB | 22,1 MB | 19,2 MB | 67,7 MB |
| FLAC, compresión máxima | 25,9 | 21,6 | 18,2 | 65,7 |
| Opus 128 kbps | 3,8 | 4,0 | 3,5 | 11,4 |
| **Opus 160 kbps** | 4,8 | 5,0 | 4,3 | **14,1** |
| Opus 192 kbps | 5,7 | 6,0 | 5,1 | 16,8 |

- **Sincronía.** Frente al FLAC, medida por correlación: 0 muestras de desfase con PyAV en Opus, WebM, M4A y MP3. En Electron, 0 en Opus, M4A y MP3, y 0,5 ms de adelanto constante en WebM con Opus (el formato habitual de YouTube). Sin deriva a lo largo de la canción.
- **«Ajustar los silencios».** Con la voz en Opus, mismos resultados: 79 líneas, 27 sin silencio, 2 cortes, 6 huecos largos y error medio de 557 ms frente a 558.
- **Carga en el editor.** Decodificar una pista tarda unos 0,65 s en vez de 0,2 s a 44,1 kHz.
- **Conversión.** Unos 6 s de procesador por canción (tres pistas) en el equipo de Windows: 100 canciones, unos 10 minutos.
- **Mezcla + voz.** Restar la voz a la mezcla no da el instrumental guardado (diferencia de −10 a −14 dB): hacen falta las tres pistas.

Los WebM, M4A y MP3 se generaron desde el FLAC; una descarga real de YouTube (WebM con Opus) dio después lo mismo: 0,5 ms constantes. Calidad percibida: el usuario comparó a ciegas voz e instrumental de 3 canciones (fragmentos de 20 s, FLAC frente a Opus a 160 kbps) y no notó diferencias.

## Valor y coste
- Valor: unas cinco veces menos espacio para todas las personas que usan la app; copias de seguridad y paquetes más pequeños en la misma proporción.
- Coste estimado: L. Importación, YouTube, separación, picos, `medios.ts`, rutas de `cancion.json`, copias y paquetes, exportación de video, semilla y pruebas. Hoy las rutas `*.flac` están fijas en main, renderer y worker. Necesita un ADR que revise 0003, 0004, 0006 y 0027.
- Riesgos:
  - Las versiones anteriores de la app no abrirán las canciones nuevas ni sus paquetes.
  - Volver a separar desde un Opus recomprimido (canciones ya existentes) parte de algo menos de calidad.
  - La separación exige hoy FLAC de 16 bits: necesitaría un archivo temporal mientras trabaja.

## Preguntas para el usuario
1. ¿Suena igual la voz y el instrumental a 160 kbps? **Respondida (2026-12-23): no nota diferencias.** Se queda en 160 kbps.
2. ¿En 0.2.3.1 o en la versión siguiente? **Respondida (2026-12-23): ya, en la 0.2.3.1.**

## Decisión
Aceptada por el usuario el 2026-12-23 («inicia con esta feature, implementala»). Hecha en la tarea [0408](../tareas/0408-liberar-espacio-y-audio-segun-la-fuente.md) con el [ADR 0032](../adr/0032-audio-segun-la-fuente-y-opus.md). Dos diferencias con lo propuesto: no hay ajuste «Conservar la máxima calidad», porque nada se convierte sin pedirlo, y el audio de un video se pasa a Opus en vez de copiarse.
