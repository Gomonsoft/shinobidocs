# Flujo de trabajo

Un solo agente principal lleva cada tarea de principio a fin: decide, diseña, implementa y verifica. Las reglas están en `AGENTS.md` (raíz de la app) y los procedimientos, en `.claude/skills/`:

| Skill | Cuándo | Escribe en |
|---|---|---|
| `decision-tecnica` | Elegir tecnología, cambiar la arquitectura, desglosar una feature | `docs/adr/`, `docs/arquitectura.md`, `docs/tareas/` |
| `spec-ux` | Antes de crear o cambiar una vista | `docs/ux/` |
| `pruebas-y-ci` | Suite crítica, fallos del CI y guías manuales | `app/e2e/criticos/`, `docs/pruebas.md`, `docs/Test-manuales/` |

> Hasta la 0.2.3 el trabajo se repartía entre cuatro agentes (`arquitecto`, `disenador-ux`, `programador` y `qa`). Los documentos anteriores conservan esos nombres como registro histórico. Una pregunta abierta dirigida a uno de esos roles la resuelve ahora el agente principal.

## Ciclo de una feature
1. Tomarla de [backlog.md](backlog.md) y pasarla a «En curso».
2. Decidir lo técnico que falte (ADR) y escribir o actualizar la spec. Si cambia lo que se ve, primero una maqueta que aprueba el usuario.
3. Implementarla en su rama, con las pruebas de feedback mínimas ([estrategia de pruebas](pruebas.md)). Una tarea en `docs/tareas/` solo si hace falta desglosar o dejar notas.
4. Revisar el diff en un contexto nuevo (`/code-review` en Claude Code) cuando el cambio lo merezca.
5. PR a `develop`: el CI ejecuta la regresión completa; se clasifican y corrigen sus fallos.
6. Pasarla a «Hecho desde el último corte», con lo que el usuario deba probar a mano.

Los cortes de versión los decide el usuario. Cada commit, push, PR, fusión y etiqueta se pregunta antes. Detalle: [flujo de Git](workflow.md).

Las preguntas son solo para el usuario: las dudas técnicas o de interfaz las resuelve el agente y las documenta en el ADR, la spec o la tarea.

## Formato de tarea — `docs/tareas/NNNN-titulo.md`
```markdown
# NNNN — Título
- Estado: Pendiente | En curso | Bloqueada | Hecha
- Paso del pipeline: 0-6
- Depende de: NNNN, NNNN
- ADRs: 0001, 0003
- Spec UX: docs/ux/NN-vista.md (si aplica)

## Objetivo
## Criterios de aceptación
- [ ] ...
## Pruebas de feedback
- Unitarias: qué comprobar (Vitest).
- E2E: ninguna, o una spec mínima si hace falta integración real.
- Críticos: sí/no (si toca el flujo principal, `main/`, `preload/` o `shared/`).
- Manual: qué pasa a la guía de `docs/Test-manuales/`.
## Notas de implementación
(se rellenan al terminar)
```

## Formato de pregunta — `docs/preguntas/NNNN-titulo.md`
```markdown
# NNNN — Pregunta breve
- Para: usuario
- Estado: Abierta | Respondida
- Bloquea: tarea NNNN (o "no")

## Contexto
## Pregunta
## Opción provisional tomada (si no bloquea)
## Respuesta
```
