# 0410 — CI más rápido y macos-latest en el empaquetado
- Estado: Hecha
- Paso del pipeline: 0
- Depende de: ninguna
- ADRs: 0013, 0020 y 0031 (revisados el 2026-12-24)
- Versión: 0.2.3.2

## Objetivo
Que el ensayo de instaladores consiga un Mac y que el CI tarde menos y deje pistas al fallar.

## Criterios de aceptación
- [x] El empaquetado usa `macos-latest` y no tiene ejecución programada.
- [x] Los E2E se reparten en tres máquinas Linux, con un reintento, y guardan el error y la traza.
- [x] Todos los trabajos del CI tienen límite de tiempo y acciones fijadas por SHA.
- [x] Al entrar en `develop` o `main`, el CI corre solo en Linux.
- [x] `CI listo` resume el resultado.
- [ ] El CI pasa con el nuevo reparto y se anota su duración.

## Pruebas de feedback
- Vitest: `workflow-empaquetado.test.ts` y `Biblioteca.seleccion.test.tsx`.
- Un E2E con un fallo a propósito, en local con `CI=1`: reintenta y deja error y traza.

## Notas de implementación
- Antes: Linux tardaba 29 min, 22 de ellos en los E2E.
- La traza de Electron no incluye capturas de la ventana.
