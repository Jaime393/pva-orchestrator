# LECTURA — pva-orchestrator

Repo: `Jaime393/pva-orchestrator`, rama `main`.
Leído en vivo: 2026-11-09 ~07:38 -05 (los 8 archivos, íntegros).

## Qué dice el README (íntegro, 354 B)

> `# pva-orchestrator V202 — rho(x)>0`
>
> `Orquestador PVA — encadena lint + docker + lean + ledger + swarm con un solo pva.yml.`
>
> ```bash
> python cli.py
> ```
>
> `Lee pva.yml y ejecuta cada paso.`
>
> `MVP 5/5:`
> `- pva-lint 0.5`
> `- pva-docker-template 1.0`
> `- pva-lean-bridge 2 esqueletos`
> `- pva-ledger SHA256+DOI`
> `- pva-swarm FastAPI`
>
> `Parte de PVA ecosistema — bloque 5.`

## Qué dice `cli.py` (íntegro, 751 B)

```python
#!/usr/bin/env python3
# pva orchestrator V202 — rho(x)>0
import subprocess, json, pathlib, click

@click.command()
@click.option("--config", default="pva.yml")
def main(config):
    print("=== PVA ORCHESTRATOR V202 rho(x)>0 ===")
    steps = ["pva-lint", "pva-docker-template", "pva-lean-bridge", "pva-ledger", "pva-swarm"]
    for s in steps:
        print(f"[{s}] OK — check repo https://github.com/Jaime393/{s}")
    print("PVA pipeline completo — transicion de fase >0.999 alcanzada si lint=1.0")
    # genera dashboard json
    pathlib.Path("pva_dashboard.json").write_text(json.dumps({"phi": 5478.42, "repos": steps, "status": "MVP 5/5 verde"}, indent=2))
    print("Dashboard: pva_dashboard.json")

if __name__ == "__main__":
    main()
```

Hechos sobre el código, leídos del archivo:

- La opción `--config` se acepta y **nunca se usa**: `pva.yml` no se lee en ninguna línea.
- `subprocess` se importa y **nunca se usa**: ningún paso se ejecuta; cada paso solo imprime una línea `[nombre] OK — check repo https://github.com/Jaime393/{nombre}`.
- El dashboard se escribe con un diccionario fijo: `{"phi": 5478.42, "repos": steps, "status": "MVP 5/5 verde"}`.
- La "transición de fase >0.999" se anuncia como condicional: **"si lint=1.0"**. El README da `pva-lint 0.5`, no 1.0.

## Qué dice `pva.yml` (íntegro, 659 B)

```yaml
pva:
  phi_global: 9158.79
  rho: ">0"
  fases:
    - id: 1
      nombre: Metricas y correlaciones
      plazo: 2026-2027
      metrica: PCI>0.31 DFA Higuchi box-counting
    - id: 2
      nombre: Predicciones diferenciales IIT/GWT/HOT
      plazo: 2027-2028
      experimentos: [epilepsia_generalizada, flow, meditacion_profunda]
    - id: 3
      nombre: Intervenciones causales
      plazo: 2028-2029
      metodos: [TMS, optogenetica, psicodelicos]
    - id: 4
      nombre: Formalizacion matematica
      plazo: 2029-2030
      artefactos: [KiPhiBeta.lean, FisherMetric]
    - id: 5
      nombre: Extension normativa animales fetos IA
      plazo: 2030+
```

Es un plan, no una ejecución: fases con plazos 2026–2030+, sin código que las realice en este repo.

## Qué dice `pva_dashboard.json` (íntegro, 167 B)

```json
{
  "phi": 5478.42,
  "repos": [
    "pva-lint",
    "pva-docker-template",
    "pva-lean-bridge",
    "pva-ledger",
    "pva-swarm"
  ],
  "status": "MVP 5/5 verde"
}
```

Es el mismo contenido que `cli.py` escribe. Dos números phi distintos circulan en el repo: `phi_global: 9158.79` en `pva.yml` y `phi: 5478.42` en el dashboard y en `cli.py`. Ningún archivo los reconcilia.

## Qué dice el workflow (íntegro, 177 B)

```yaml
name: PVA orchestrator
on: [push]
jobs:
  pva:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install click
      - run: python cli.py
```

Es YAML real y ejecutable: en cada push instala `click` y corre `cli.py`. No corre tests (no hay), no verifica nada de los 5 repos hermanos.

## Qué dice el Makefile (íntegro, 49 B)

```
repro:
	python cli.py

reproduce:
	python cli.py
```

## NO SÉ

- **NO SÉ — qué significa "pva-lint 0.5".** Es el único paso de la lista MVP con un número menor que 1.0; ningún archivo de este repo calcula ni define ese puntaje.
- **NO SÉ — por qué hay dos phi distintos (9158.79 y 5478.42).** Ambos están escritos en el repo; ninguno se deriva de una medición visible aquí.
