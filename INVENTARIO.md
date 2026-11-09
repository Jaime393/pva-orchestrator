# INVENTARIO — pva-orchestrator

Repo: `Jaime393/pva-orchestrator`, rama `main`.
Leído en vivo: 2026-11-09 ~07:38 -05 (los 8 archivos, íntegros).
Fuente de los tamaños: listado de la raíz + `.github/workflows` vía `get_file_contents`, misma fecha.

## Archivos (8, 2.166 B en total)

| Archivo | Tamaño | Qué es |
|---|---|---|
| `README.md` | 354 B | Presentación: qué orquesta, cómo se usa, lista MVP 5/5 |
| `cli.py` | 751 B | El orquestador: CLI en Python con `click`, imprime los 5 pasos y escribe el dashboard |
| `pva.yml` | 659 B | Plan de 5 fases 2026–2030+ (métricas, experimentos, métodos, artefactos) |
| `pva_dashboard.json` | 167 B | Salida del CLI: phi fijo, lista de 5 repos, estado "MVP 5/5 verde" |
| `Makefile` | 49 B | Dos objetivos (`repro`, `reproduce`), ambos corren `python cli.py` |
| `.gitignore` | 9 B | Una línea: `*.tar.gz` |
| `.github/workflows/pva.yml` | 177 B | Workflow real: en cada push instala `click` y corre `python cli.py` |

## Lo que NO hay

- Sin `LICENSE`.
- Sin `tests/` ni ningún archivo de pruebas.
- Sin `requirements.txt` (el CLI necesita `click`; solo el workflow lo instala).
- Sin datos, sin logs, sin resultados de ejecución.
- Sin ningún otro directorio de código: no hay `src/`, no hay módulos.

## NO SÉ

- **NO SÉ — si el workflow corrió alguna vez con éxito.** No hay logs en el repo; las ejecuciones no se verifican desde aquí.
- **NO SÉ — si `pva_dashboard.json` se generó corriendo `cli.py` o se escribió a mano.** Su contenido es idéntico, byte a byte en valores, a lo que `cli.py` escribe; el origen no queda registrado en ningún archivo.
