# CLAUDE.md — Copiloto de PQRS

## Qué es
Copiloto de PQRS para *Finza*, una fintech ficticia. Proyecto final del bootcamp AI Engineer (DataPath).
El plan por fases está en `docs/plan.md` (si no existe, pídelo antes de diseñar algo grande).

## Stack
- Python 3.12, entorno con `uv` (`uv sync`, `uv run ...`)
- FastAPI, Pydantic v2, LangGraph, Postgres + pgvector, Langfuse, Docker
- Proveedor del modelo configurable (`LLM_PROVIDER`): anthropic | openai | gemini

## Reglas no negociables
1. El LLM nunca calcula plazos, días hábiles ni permisos: eso es código con pruebas.
2. Ninguna respuesta al cliente sale sin aprobación humana registrada.
3. La PII se enmascara antes de cualquier llamada al modelo.
4. Nunca leas, imprimas ni edites `.env`. Las variables nuevas van a `.env.example` con placeholder.
5. Solo datos sintéticos. Nunca datos reales de personas.
6. No copies contenido del material privado del curso; escribe código propio.

## Cómo trabajar
- Cada tarea empieza en plan mode: propón el plan y espera mi OK.
- Antes de cerrar una tarea: `uv run pytest` debe pasar. Si agregas lógica, agrega su prueba.
- Las pruebas no llaman a APIs reales: usa un modelo simulado.
- Decisiones de arquitectura relevantes → ADR corto en `docs/adr/NNN-titulo.md`.
- Commits en español con Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).
- Explica en 3-5 líneas el concepto del curso que aplica cada cambio.
