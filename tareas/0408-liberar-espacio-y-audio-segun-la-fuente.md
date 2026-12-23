# 0408 — «Liberar espacio» y audio según la fuente
- Estado: Hecha
- Paso del pipeline: 1, 2, 4 y 6
- Depende de: ninguna
- ADRs: 0032
- Spec: ux/08 («0.2.3.1 · Almacenamiento y «Liberar espacio»»)
- Versión: 0.2.3.1

## Objetivo
Que cada canción ocupe unas cinco veces menos, también las que ya existen (propuesta 044).

## Criterios de aceptación
- [x] Una fuente con pérdida se guarda tal como llegó y sus pistas salen en Opus.
- [x] Ajustes › Almacenamiento convierte la biblioteca canción a canción (ALM-1 a ALM-4).
- [x] Copias, paquetes, forma de onda, separación y exportación admiten los dos formatos.
- [x] Prueba manual en canciones reales (usuario, 2026-12-23).

## Pruebas de feedback
- Worker: `test_audio_opus.py` (0 muestras de desfase, copia alterada rechazada), importar, separar y picos.
- App: `main/almacenamiento/servicio.test.ts`, medios, paquetes, separación y la sección de Ajustes.
- E2E: `almacenamiento.spec.ts`, con el worker real.
- Manual: `Test-manuales/0.2.3.1/todo-lo-nuevo.md`.

## Notas de implementación
- Las 21 canciones del equipo Windows pasaron la verificación, leídas sin modificarlas: 1.439 → 289 MB, unos 9 s por canción con otras pruebas en marcha.
- Una descarga real de YouTube (WebM, Opus) suena 0,5 ms antes que su FLAC, sin deriva. Separación real en CUDA desde un WebM: correcta.
- Cambios respecto a la propuesta: sin ajuste «Conservar la máxima calidad», porque nada se convierte solo; el audio de un video se pasa a Opus en vez de copiarse.
- `cancion.json` cambia su fecha de modificación al convertirse: el recordatorio de copia de seguridad cuenta esas canciones como cambiadas.
