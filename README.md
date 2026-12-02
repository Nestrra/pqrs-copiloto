# Copiloto de PQRS

Copiloto que recibe las PQRS (peticiones, quejas, reclamos y sugerencias) de una empresa, las clasifica, calcula su vencimiento en días hábiles, reúne la evidencia de los sistemas internos y redacta una respuesta con citas que un analista aprueba antes de enviar.

> Proyecto final del bootcamp **AI Engineer** de DataPath. La empresa del caso, *Finza*, es ficticia y todos los datos son sintéticos.

## Estado

| Fase | Módulo | Estado |
| --- | --- | --- |
| 1 · Clasificar, fechar y diseñar | M1–M2 | 🚧 En curso |
| 2 · RAG de políticas | M3 | ⏳ |
| 3 · Agente con aprobación humana | M4 | ⏳ |
| 4 · MCP, A2A y CrewAI | M5 | ⏳ |
| 5 · Harness | M6 | ⏳ |
| 6 · Seguridad, observabilidad y evals | M7 | ⏳ |
| 7 · Despliegue en la nube | M8 | ⏳ |
| 8 · Demo Day | M9 | ⏳ |

## Principios

- El modelo propone; el código calcula plazos y permisos.
- Ninguna respuesta sale sin aprobación humana.
- La PII se enmascara antes de llegar al modelo.
- Cada fase cierra con su métrica medida.

## Stack

Python · FastAPI · Pydantic · LangGraph · Postgres + pgvector · Langfuse · Docker

## Licencia

MIT
