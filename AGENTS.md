# Tesis de Maestría — Instrucciones del Espacio de Trabajo

Este repositorio separa los **productos oficiales de la tesis** (en la raíz) del **entorno de trabajo del agente** (en `THESIS-ARCHITECT/`).

## Estructura
- **Raíz (`./`)**: documentos institucionales y entregables oficiales de la UAO (`Anteproyecto de grado.docx`, `Formato_Anteproyecto_Maestría IA y CD v2 (2).docx`, `Plantilla-Unica-Word-Biblioteca-UAO.docx`, y futuras versiones finales aprobadas). **No modificar ni sobrescribir sin aprobación explícita.**
- **`.agents/`**: reglas persistentes (`rules/`) y habilidades (`skills/`) cargadas automáticamente para este workspace.
- **`THESIS-ARCHITECT/`**: entorno de investigación, borradores (`thesis/drafts/`), decisiones (`decisions/`), literatura y trazabilidad (`research/`), contexto (`knowledge/`) y código del pipeline (`project/`).

## Reglas centrales
Antes de iniciar cualquier tarea de investigación, redacción o desarrollo:
1. Lee `THESIS-ARCHITECT/AGENTS.md` y `THESIS-ARCHITECT/knowledge/PROJECT_CONTEXT.md`.
2. Trabaja todos los borradores, análisis y código dentro de `THESIS-ARCHITECT/` (salvo aprobación explícita para mover un entregable final a la raíz).
3. Sigue las reglas activas en `.agents/rules/` (autonomía supervisada, integridad académica, verificación de fuentes, metodología y estándares de redacción).
