# 0407 — Bun para tipos, lint y formato
- Estado: Hecha
- Paso del pipeline: 0
- Depende de: ninguna
- ADRs: 0031 (revisa 0007)
- Versión: 0.2.3.1

## Objetivo
Que las comprobaciones previas a cerrar una tarea tarden segundos.

## Criterios de aceptación
- [x] `typecheck`, `lint`, `format` y `format:check` usan Bun 1.5.0 y se instalan con `npm install`.
- [x] Fallan con un archivo con errores y pasan en el proyecto.
- [x] Prettier, ESLint y `tsc` siguen disponibles en `calidad:referencia` y el CI los ejecuta.
- [ ] El CI pasa en Windows, macOS y Linux con Bun.

## Pruebas de feedback
- Unitarias, E2E y manual: ninguna; no cambia el código de la app.

## Notas de implementación
- Medido con los scripts de npm en Windows: tipos 1,6 s, lint 2,1 s y formato 0,6 s.
- Falta ver el primer CI con Bun: se marca el último criterio cuando pase.
