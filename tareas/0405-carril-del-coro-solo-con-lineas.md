# 0405 — Carril del Coro solo con líneas de coro
- Estado: Hecha
- Paso del pipeline: 5
- Depende de: 0403
- ADRs: 0029 (§3, revisado)
- Spec UX: docs/ux/06-editor.md (C1-E8, C1-E13 y C1-E15)
- Versión: 0.2.3.1 ([propuesta 042](../propuestas/042-carril-del-coro-opcional.md))

## Objetivo
Que un dúo sin coros no gaste alto en un carril vacío.

## Criterios de aceptación
- [x] C1-E8.
- [x] Con el menú, Alt + ↓ o la franja al arrastrar se crea el primer coro.

## Pruebas de feedback
- `reparto.test.ts`, `PistaSincronia.carriles.test.tsx`, `Editor.reparto.test.tsx` («042»).
- Manual: paso 2.4 de la guía de la feature 1 de 0.2.3.

## Notas de implementación
- `carriles()` en `shared/reparto.ts` decide; no se guarda nada nuevo. En Funciones la fila «Coro · Sin líneas» sigue.
