# 0404 — Crear cantantes solo desde Funciones
- Estado: Hecha
- Paso del pipeline: 5
- Depende de: 0403
- ADRs: 0029 (§3, revisado)
- Spec UX: docs/ux/06-editor.md (C1-E5, C1-E8 y C1-E14)
- Versión: 0.2.3.1 ([propuesta 041](../propuestas/041-anadir-cantantes-solo-desde-funciones.md))

## Objetivo
Que arrastrar una línea no cree por accidente un cantante.

## Criterios de aceptación
- [x] C1-E5, C1-E8 y C1-E14.

## Pruebas de feedback
- Componentes: `MenuQuienCanta.test.tsx`, `PistaSincronia.carriles.test.tsx`, `Editor.reparto.test.tsx`.
- E2E: `editor-arrastre`, `editor-reparto` y `editor-esfuerzo`.
- Manual: pasos 1.7 y 2.4 de la guía de la feature 1 de 0.2.3.

## Notas de implementación
- La acción `anadir_cantante` de `estado.ts` conserva `asignarA`, que la interfaz ya no usa.
- El menú lleva a Funciones con el foco en el nombre o, con un solo cantante, en «Repartir entre varios cantantes».
