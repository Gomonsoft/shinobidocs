# 0409 — Buscador fijo, búsqueda en la letra y nueva cabecera
- Estado: Hecha
- Paso del pipeline: ninguno (Biblioteca)
- Depende de: ninguna
- ADRs: 0008, 0016
- Spec: ux/02 («Buscador fijo, resultados por letra y nueva cabecera (propuesta 045)»)
- Versión: siguiente a la 0.2.3.1 (nombre provisional, pregunta 0403)

## Objetivo
Encontrar una canción en una biblioteca grande por título, artista, álbum o un verso, sin perder el buscador de vista (propuesta 045).

## Criterios de aceptación
- [x] BUS-1: buscador y filtros visibles al bajar, sin tapar la tarjeta con el foco.
- [x] BUS-2: un verso encuentra su canción en «En la letra», sin repetir las de la rejilla.
- [x] BUS-3: una respuesta atrasada no sustituye a la del texto actual.
- [x] BUS-4: dos filas de tarjetas enteras a 1280 × 720.
- [x] BUS-5: con 1.000 canciones, menos de 100 ms por tecla.
- [ ] Prueba manual en la biblioteca real.

## Pruebas de feedback
- `shared/busqueda.test.ts`, `main/biblioteca/buscarLetra.test.ts`, `Biblioteca.letra.test.tsx`.
- E2E: `biblioteca.spec.ts` («buscador (propuesta 045)»), `temas-biblioteca.spec.ts`, `menu-contextual.spec.ts`.
- Manual: `Test-manuales/buscador-y-cabecera.md`.

## Notas de implementación
- La búsqueda en la letra se hace en main sobre las canciones ya cargadas (`biblioteca:buscarEnLetra`). Al renderer solo llega el primer verso que coincide de cada canción. Desde 3 letras, a los 150 ms.
- El campo guarda su propio texto y la rejilla se redibuja en segundo plano. Con 1.000 canciones inventadas de 50 versos (Windows, build de producción): el campo responde en 12 ms como máximo, la rejilla en 68 ms, y la letra en 0,2 s. Antes de separarlos, la primera tecla tardaba 163-195 ms (medido con otras pruebas a la vez).
- Las tarjetas fuera de la vista no se maquetan (`content-visibility`).
- Mientras se selecciona, la barra de selección ocupa la fila de filtros y «Agrupar»; el buscador sigue disponible.
- El tema de cada canción se lee en «Aplicar tema…» del ⋯; en la tarjeta solo queda «Tema no disponible».
- «Volver arriba» al cambiar de filtro no hacía nada (desplazaba un contenedor que no se mueve); ahora desplaza la página.
- El menú ⋯ que no cabe ni encima ni debajo se coloca entero dentro de la ventana en lugar de desplazarse por dentro.
- `temas-biblioteca.spec.ts` falla en este Windows al borrar su carpeta temporal (EPERM), también con el código anterior; las comprobaciones de las pruebas pasan.
