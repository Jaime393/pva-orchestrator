# FAMILIA — pva-orchestrator

Repo: `Jaime393/pva-orchestrator`, rama `main`.
Leído en vivo 2026-11-09 ~07:38 -05.

## Ecosistema PVA (7 repos, todos Jaime393)

El README de este repo lo ubica como "bloque 5" del ecosistema PVA. Los 5 repos que encadena, en el orden del CLI y del README:

| # | Repo hermano | Papel según este repo | Estado conocido (SÉ, 2026-11-09) |
|---|---|---|---|
| 1 | `pva-lint` | Linter, puntaje 0.5 | Minado en la misma ola 4 (tanda 2, en curso a la fecha de esta lectura). Head 2026-09-10. |
| 2 | `pva-docker-template` | Plantilla Docker, puntaje 1.0 | Minado ola 4 tanda 1, empujado `12f88404`: su CSV tiene 7 filas pero su `data/README` afirma 221. Head 2026-09-10. |
| 3 | `pva-lean-bridge` | Puente LaTeX → Lean 4, "2 esqueletos" | Minado en la misma ola 4 (tanda 2). Head 2026-09-10. |
| 4 | `pva-ledger` | Registro inmutable, SHA256+DOI | Minado en la misma ola 4 (tanda 2). Head 2026-09-10. |
| 5 | `pva-swarm` | Validación adversarial, FastAPI | Minado en la misma ola 4 (tanda 2). Head 2026-09-10. |

Los 7 repos PVA comparten la marca V202, la firma `rho(x)>0` y el head 2026-09-10 (los 7 nacieron o se tocaron por última vez ese día, según el censo de commits del 2026-11-09).

## El séptimo: `pva-api`

`pva-api` (V202/V203, FastAPI o stdlib, endpoints `/api/phi`, `/api/oraculo`, `/api/publish`, "Phi 9158.79") **no aparece** en la lista de pasos de este orquestador, ni en su README, ni en su dashboard, ni en `pva.yml`. Es el único repo PVA que el orquestador no encadena. El número 9158.79 sí coincide: es el `phi_global` de `pva.yml` aquí y el "Phi 9158.79" del README de `pva-api`.

## Relaciones hacia MIU

- Ningún archivo de este repo cita repos MIU fuera de PVA (no menciona `miu-agents`, `FranBot`, `MIU`, `miu-portable-skills` ni el Grimorio).
- El `pva.yml` nombra artefactos `KiPhiBeta.lean` y `FisherMetric` (fase 4, 2029–2030): el primero coincide con el nombre del puente de `pva-lean-bridge` ("Ki Phi Beta"); el segundo no tiene archivo en este repo.
- La métrica de la fase 1 ("PCI>0.31 DFA Higuchi box-counting") no se define ni se mide en ningún archivo del repo.

## Lo que el orquestador NO hace con su familia

- No verifica que los 5 repos existan (solo imprime sus URLs).
- No lee sus resultados (no hay lectura de ningún archivo hermano).
- No encadena `pva-api`, el séptimo repo PVA.
- No ejecuta `pva-lint` ni ningún otro paso (no hay llamadas a subprocess).

## NO SÉ

- **NO SÉ — por qué `pva-api` queda fuera de la cadena.** No hay nota ni comentario que lo explique; su phi (9158.79) es el mismo que el `phi_global` de este repo.
- **NO SÉ — si la cadena de 5 pasos llegó a correrse alguna vez contra los repos reales.** El workflow solo corre `cli.py`, y `cli.py` no toca la red.
- **NO SÉ — qué es el "bloque 5"** más allá de la etiqueta del README: no hay un mapa de bloques en este repo.
