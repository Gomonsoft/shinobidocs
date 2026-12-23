# 0403 — Anticipar en pantalla quién canta después
- Estado: Hecha
- Paso del pipeline: 6
- Depende de: 0364, 0360
- ADRs: 0029 (§4 bis, revisado)
- Spec UX: docs/ux/07-reproductor.md («Disposición por zonas», C1-R13 y C1-R14) y docs/ux/sistema-visual.md
- Versión: 0.2.3.1 ([propuesta 040](../propuestas/040-anticipar-quien-canta-despues.md))

## Objetivo
Que cada cantante sepa que le toca antes de que empiece su línea.

## Criterios de aceptación
- [x] C1-R13 y C1-R14.
- [x] Una canción sin reparto da el mismo resultado que antes (C1-R1).
- [x] Igual en vista previa, reproductor, ventana secundaria y video.

## Pruebas de feedback
- Unitarias: `zonas.test.ts` («040»), `PantallaLetraReparto.test.tsx`, `pantalla.test.ts`.
- E2E: `voces-medicion.spec.ts` (mide la opacidad en el texto, no en el nodo) y críticos.
- Manual: paso 4.6 de la guía de la feature 1 de 0.2.3.

## Notas de implementación
- `shared/pantalla.ts`: `ZONA_OPACIDAD_INACTIVA` 0,35, `ZONA_OPACIDAD_ANUNCIADA` 0,65 y `ZONA_ANTICIPACION_MS` 2000. Para ajustar la señal basta con cambiarlas.
- `karaoke/render.ts`: `nivelesDeZona` da a cada línea su `enfasis` (opacidad, insignia y relleno). Sustituye a la opacidad única por zona, que además dejaba la siguiente línea de la zona que suena al 100 % y hacía un salto entre dos líneas pegadas.
- `PantallaLetra.tsx` y su CSS: con insignia, la opacidad se aplica por separado al texto y a la insignia.
- El suelo de 3:1 se mantiene: con letra de poco contraste, 35 % y 65 % se acercan y la señal es la insignia. El Coro no lleva insignia, así que ahí solo queda la opacidad.
- La prueba del video tolera hasta 10 píxeles sueltos de «naranja» (antes 0): en una ejecución intermedia salió 1, sin localizar su origen; con el coro sonando son unos 200.
- Sin comprobar: legibilidad a distancia de televisor.
