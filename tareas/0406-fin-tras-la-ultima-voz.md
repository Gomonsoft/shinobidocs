# 0406 — Fin de línea tras la última voz
- Estado: Hecha
- Paso del pipeline: 5
- Depende de: 0403
- ADRs: 0018 (§6.1, revisado)
- Spec UX: docs/ux/06-editor.md (AS4 y `edi.silencios.explicacion`)
- Versión: 0.2.3.1 ([propuesta 043](../propuestas/043-fin-de-linea-tras-la-ultima-voz-antes-del-inicio-siguiente.md))

## Objetivo
Que «Ajustar los silencios» no corte la voz que sigue a una pausa dentro de la línea.

## Criterios de aceptación
- [x] Pausas de menos de 2 s se saltan si vuelve voz de 300 ms o más.
- [x] «Ver las líneas» marca las que saltaron una pausa.
- [x] Medida en las canciones de Windows antes de implementarla.

## Pruebas de feedback
- `silencios.test.ts` («pausas interiores»), `DialogoAjustarSilencios.test.tsx`, `servicio.test.ts` de la preparación.
- E2E: `editor.spec.ts` («ajustar los silencios»).

## Notas de implementación
- La usan también la preparación automática y «Fin al final de la voz» de la revisión guiada.
- No cambia las canciones ya ajustadas: hay que volver a pulsar «Ajustar los silencios».

Medido el 2026-12-23 en las canciones de Windows (copia temporal; solo cifras):

| Referencia | Regla | Error medio | Cortes > 150 ms | Cortes > 1 s |
|---|---|---|---|---|
| 2 canciones con fines corregidos a mano (25 líneas) | Anterior | 774 ms | 4 | 4 |
| | E2 | 226 ms | 0 | 0 |
| 15 canciones, todos los fines disponibles (427 líneas) | Anterior | 474 ms | 18 | 15 |
| | E2 | 514 ms | 9 | 5 |
| 4 canciones con palabras hechas a mano (39 líneas) | Anterior | 264 ms | 1 | 1 |
| | E2 | 340 ms | 0 | 0 |

Corta menos, a cambio de dejar sin ajustar 43 de 191 líneas (la voz llega a la línea siguiente): conservan su fin automático y el error medio general sube. De 23 huecos con espera se pierden 7. La referencia de las 15 canciones mezcla fines importados y ajustados por la app.
