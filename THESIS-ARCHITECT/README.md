# THESIS-ARCHITECT

Entorno supervisado de asistencia a la investigación, escritura académica y desarrollo tecnológico de la tesis de maestría.

## Configuración inicial
- Modelo principal: Gemini (según disponibilidad en Antigravity).
- Autonomía: supervisada.
- Prioridad bibliográfica: publicaciones recientes (2022–2026), complementadas con fuentes fundacionales.
- Investigador responsable: John Restrepo Aparicio.
- Institución: Universidad Autónoma de Occidente (UAO).

## Inicio
1. Abre esta carpeta como proyecto en Antigravity.
2. Copia los tres documentos originales de la UAO en `knowledge/source_documents/`.
3. Lee `AGENTS.md` y `knowledge/PROJECT_CONTEXT.md`.
4. Ejecuta el prompt de `prompts/01_bootstrap_audit.md`.
5. Revisa el informe producido antes de autorizar cualquier modificación.

## Política de seguridad
No incorporar datos personales, financieros o confidenciales de emprendedores en servicios externos sin autorización institucional. Trabajar inicialmente con datos anonimizados o sintéticos.

## Estructura
- `.agent/rules/`: reglas persistentes.
- `.agent/skills/`: procedimientos reutilizables.
- `knowledge/`: contexto y documentos fuente.
- `research/`: literatura, evidencias y referencias.
- `thesis/`: borradores y capítulos.
- `project/`: arquitectura, código, experimentos y evaluación.
- `decisions/`: decisiones y retroalimentación del director.
- `prompts/`: encargos operativos.
