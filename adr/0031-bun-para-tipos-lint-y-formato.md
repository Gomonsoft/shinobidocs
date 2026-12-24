# 0031 — Bun para tipos, lint y formato

- Estado: Aceptado (decisión del usuario, 2026-12-23)
- Fecha: 2026-12-23
- Paso del pipeline: 0 (transversal)
- Revisa: [0007](0007-herramientas-de-desarrollo-y-calidad.md), solo en tipos, lint y formato

## Contexto
`typecheck`, `lint` y `format:check` se ejecutan antes de cerrar cada tarea y tardaban unos 68 s en el equipo Windows del usuario. Bun 1.5 trae `bun check`, `bun lint` y `bun fmt`, compatibles con `tsc`, ESLint y Prettier.

## Alternativas consideradas
Medido en Windows 11 con el mismo código (rama `version-0.2.3.1`):

| Opción | Licencia | Resultado | Decisión |
|--------|----------|-----------|----------|
| Seguir con `tsc`, ESLint y Prettier | Apache-2.0 / MIT | 18,2 s + 29,7 s + 19,8 s | Quedan como contraste en el CI |
| **`bun check`, `bun lint` y `bun fmt`** | MIT | 1,2 s + 1,9 s + 0,25 s. Mismos 4 errores de tipos y 11 de lint sembrados; mismo formato en todo el proyecto y en 2 archivos mal formateados | **Elegida** |
| `bun install` | MIT | Con caché, 19,5 s en el mejor caso frente a 18,2 s de `npm ci` | No: no mejora |
| Vitest ejecutado con Bun | MIT | 88 s frente a 114 s, con 3 fallos más que con Node | No por ahora |
| `bun test` | MIT | Unos 87 s, con 108 fallos frente a 9; parte se debe a la adaptación rápida de jsdom usada para medir | No por ahora |

## Decisión
- `bun` 1.5.0, versión exacta, como dependencia de desarrollo de `app/`. Se instala con `npm install`; no hace falta instalar Bun en el sistema.
- `typecheck`, `lint`, `format` y `format:check` usan Bun. Llevan `--no-script`: sin él, Bun ejecuta el script del proyecto con el mismo nombre.
- `allowScripts` autoriza solo el `postinstall` de `bun@1.5.0`, que coloca el binario; npm 12 lo bloquea si no. Al subir de versión, se cambia también ahí.
- `eslint.config.mjs`, `.prettierrc` y los `tsconfig` siguen siendo la única configuración. ESLint, sus plugins, Prettier y TypeScript no se desinstalan: `bun lint` usa esa configuración y sus plugins.
- `calidad:referencia` ejecuta Prettier, ESLint y `tsc`. El CI lo lanza en los tres sistemas además de Bun, hasta que el usuario decida retirarlo.
- Instalar, compilar, probar y empaquetar siguen con Node y npm.

## Consecuencias
- Positivas: las tres comprobaciones pasan a unos segundos.
- Negativas / riesgos: una herramienta más que mantener al día. Puede discrepar de ESLint, Prettier o `tsc` al actualizar cualquiera de ellos: si discrepan, manda la referencia. Mientras se mantenga el contraste, el CI tarda unos segundos más, no menos. macOS y Linux no se han medido en local; los comprueba el CI.
- Impacto en UX: ninguno. Bun no se distribuye con la app, que sigue usando el Node de Electron.

## Revisiones
- 2026-12-24: `calidad:referencia` se ejecuta solo en Linux. Coincidió con Bun en Windows, macOS y Linux en los CI de la 0.2.3.

## Fuentes
- https://bun.com/blog/bun-v1.5
- https://bun.com/docs/runtime/check · https://bun.com/docs/lint · https://bun.com/docs/format
