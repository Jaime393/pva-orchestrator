# CONTENIDO — pva-orchestrator

Repo: `Jaime393/pva-orchestrator`, rama `main`.
Leído en vivo 2026-11-09 ~07:38 -05. Todos los números abajo se leyeron de los archivos del repo; ninguno se calculó fuera de él, salvo las restas de fechas que se indican.

## Qué hace

Es un CLI que **anuncia** una pipeline de 5 pasos sin ejecutar ninguno:

1. `cli.py` define una lista fija de 5 repos hermanos (`pva-lint`, `pva-docker-template`, `pva-lean-bridge`, `pva-ledger`, `pva-swarm`).
2. Por cada uno imprime `[nombre] OK — check repo https://github.com/Jaime393/{nombre}`.
3. Escribe `pva_dashboard.json` con un diccionario fijo.
4. Imprime que la "transición de fase >0.999" se alcanza **si lint=1.0**.

No hay llamadas a subprocess, no hay lectura de `pva.yml` (la opción `--config` se ignora), no hay peticiones de red, no hay lectura de los repos hermanos. La "orquestación" es imprimir 5 líneas.

## Qué afirma, y qué sostiene cada afirmación

| Afirmación (fuente) | Sostén en el repo |
|---|---|
| "MVP 5/5" (README, commit inicial, dashboard) | La lista tiene 5 nombres. Pero `pva-lint` figura como 0.5, no 1.0: la lista cuenta presencia, no cumplimiento. |
| "Transición de fase >0.999 alcanzada si lint=1.0" (`cli.py`) | Condicional. Con lint=0.5 según el propio README, la condición no se cumple. Nada en el repo mide una transición de fase. |
| `phi_global: 9158.79` (`pva.yml`) | Literal escrito. Sin cálculo ni medición que lo produzca en el repo. |
| `phi: 5478.42` (`cli.py`, `pva_dashboard.json`) | Literal escrito. Distinto de 9158.79; ningún archivo explica la diferencia. |
| "Lee pva.yml y ejecuta cada paso" (README) | Falso contra el código: `cli.py` no abre `pva.yml` y no ejecuta nada. |
| Fases 2026–2030+ con TMS, optogenética, psicodélicos (`pva.yml`) | Plan escrito. Nada de eso existe como código, experimento o resultado en este repo. |

## Números verificados

- 8 archivos, 2.166 B en total (suma de los tamaños listados por `get_file_contents`).
- 2 commits, ambos el 2026-09-10, separados por 4 h 4 min.
- 5 pasos en la lista del CLI; 5 repos en el dashboard; 5 fases en `pva.yml`.
- 0 llamadas a `subprocess` en `cli.py` (el módulo se importa y no se usa).
- 0 tests, 0 LICENSE, 0 datasets, 0 resultados de ejecución.

## Lo que falta para que orqueste de verdad

- Leer `pva.yml` (hoy la opción `--config` no hace nada).
- Ejecutar algo por paso (hoy solo imprime).
- Medir el puntaje de `pva-lint` en vez de escribir 0.5 en el README (hoy nadie lo calcula aquí).
- Un solo número phi, o una explicación de por qué hay dos.

## NO SÉ

- **NO SÉ — si los 5 repos hermanos existían y estaban vivos cuando se escribió el CLI.** El CLI solo imprime sus URLs; nunca los consulta.
- **NO SÉ — de dónde sale 5478.42 ni de dónde sale 9158.79.** Son literales en archivos distintos del mismo repo.
- **NO SÉ — qué es "pva-lint 0.5" como medición.** En este repo no hay fórmula ni cálculo que lo produzca.
