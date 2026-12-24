# 0.2.3.2 · Buscador y nueva cabecera de la Biblioteca

- Fecha: 2026-12-23
- Rama: `version-0.2.3.2` en la app y en la documentación; sale de `version-0.2.3.1`.
- Número: el usuario pidió el 2026-12-23 publicarla como *release*. Se publica como **`0.2.3`**, versión estable (antes `0.2.3-alpha.4`, instalada solo en su PC). Notas en `lanzamientos/notas/0.2.3/0.2.3.md`.
- Lo pendiente de la 0.2.3.1 (arreglos, pruebas intermitentes y preguntas) sigue en [su backlog](../0.2.3.1/backlog.md).

| Propuesta | Estado |
|---|---|
| 045 · Buscador fijo, búsqueda en la letra y nueva cabecera | **Hecha** ([0409](../../tareas/0409-buscador-y-cabecera-de-la-biblioteca.md)). Falta la prueba manual: [guía](../../Test-manuales/buscador-y-cabecera.md) |
| Mejoras del CI, primera parte | **Hecha** ([0410](../../tareas/0410-ci-mas-rapido-y-macos-latest.md)) |

## Por comprobar
- CI en macOS y Linux.
- Ensayo de instaladores desde `develop` y prueba del usuario antes de fusionar en `main` y etiquetar.

## Arreglos de pruebas del CI (2026-12-23)
- `ipc.spec.ts`: faltaba `almacenamiento` en la lista de claves del puente (0408).
- `temas-biblioteca.spec.ts` (B16): abría el menú con la vista aún desplazándose.
- `importar-lote.spec.ts:113`, intermitente desde la 0.2.3: el aviso «Se añadieron 3 canciones» tapaba «Descargar y añadir» y el puntero encima impedía que caducara. La prueba ahora lo cierra. En la app puede pasar lo mismo en una ventana baja: pendiente de decidir si los avisos deben apartarse.
- `letras.spec.ts:627` y `DialogoImportarPaquete.test.tsx`: esperan a la vista montada y al foco. Causa probable, sin reproducir en local.
- `AnadirCancion.lote.test.tsx` destapó un fallo de la app: al añadir un lote sin espacio, una consulta de espacio pedida antes y contestada tarde borraba el aviso. Corregido en `TablaLote.tsx`, con su prueba.
- `Biblioteca.seleccion.test.tsx` (CONFIRMACION_OBSOLETA): comprobaba el foco sin esperar.

## Después de publicar la 0.2.3 (decidido por el usuario, 2026-12-23 y 24)
- Retirar el canal de compilaciones de desarrollo entero.
- Retirar Linux como sistema soportado: la 0.2.3 es la última, por ahora. Se conserva una máquina Linux en el CI para las pruebas.
- Publicación: que la etiqueta deje un borrador para probar esos mismos instaladores, certificados de procedencia y Dependabot.
- E2E críticos en Windows y macOS, tras comprobar que son estables allí.
- Ajustes en GitHub (los hace el usuario): exigir `CI listo` en `main` y `develop`, y proteger `develop`.
