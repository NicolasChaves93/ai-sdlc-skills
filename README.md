# ai-sdlc-skills

Skills, reglas, subagentes y compuertas de una fábrica de software en 7 fases, compartidas entre Claude Code y Gemini CLI.

## Estructura

| Ruta | Contenido |
|---|---|
| `skills/` | Todas las skills propias. |
| `agents/` | Subagentes de Claude Code (`code-reviewer`, `test-runner`). |
| `hooks/` | `sdlc_gates.py` y sus pruebas. |
| `AGENTS.template.md` | Reglas base de cada proyecto. |
| `agents-registry.yaml` | Qué agente ejecuta cada fase. |
| `NOTION_SCHEMA.md` | IDs, propiedades y valores de las bases de Notion. |
| `setup.sh` | Instala enlaces y copia las reglas. |

## Flujo

Gemini hace las fases 0–3 y deja la salida en `docs/specs/` y `docs/adr/` del proyecto; Claude hace las fases 4–7.

## Instalación

```bash
git clone <url-del-repo> ~/proyectos/ai-sdlc-skills
cd ~/proyectos/ai-sdlc-skills
./setup.sh                                   # enlaces en ~/.claude y ~/.gemini
```

La ruta `~/proyectos/ai-sdlc-skills` es fija: las reglas la referencian. `propuesta-comercial` solo se enlaza en Claude.

El hook se activa a mano en `~/.claude/settings.json`:

```json
{"hooks": {"PreToolUse": [{"matcher": "Write|Edit|MultiEdit|Bash",
  "hooks": [{"type": "command", "command": "python3 -I $HOME/proyectos/ai-sdlc-skills/hooks/sdlc_gates.py"}]}]}}
```

## Instalar los agentes en un proyecto

Requiere haber hecho la [instalación](#instalación) una vez en el equipo. La carpeta del proyecto debe existir. Los comandos se ejecutan desde `~/proyectos/ai-sdlc-skills`.

**1. Elige el comando**

```bash
# Proyecto nuevo o incremento con compuertas: propio (internal) o de cliente (client)
./setup.sh --init client ../mi-proyecto

# Solo las reglas, sin compuertas del incremento; admite subcarpetas
./setup.sh ../mi-proyecto ../mi-proyecto/api-x
```

`--init` recibe una sola carpeta. Para dar las reglas a las subcarpetas, ejecuta después el segundo comando.

**2. Revisa lo que quedó en el proyecto**

| Archivo | Para qué | Con |
|---|---|---|
| `AGENTS.md` | Reglas del flujo. Si había uno distinto, queda respaldo en `~/.sdlc-backup/`. | ambos |
| `CLAUDE.md` | Enlace a `AGENTS.md`. Si ya existía, no se toca: agrégale las reglas a mano. | ambos |
| `.bpmnlintrc` | Reglas de los diagramas BPMN. No reemplaza uno existente. | ambos |
| `.sdlc/state.json` | Estado y compuertas del incremento. No reemplaza uno existente. | `--init` |
| `.sdlc/active/`, `.sdlc/history/`, `docs/adr/` | Historias y diseño en curso, incrementos cerrados y decisiones. | `--init` |

**3. Ajusta el estado** (solo con `--init`): la plantilla empieza con `current_phase: 1` y `level: 2`. Cambia esos valores en `.sdlc/state.json` si el proyecto está en otro punto.

**4. Abre una sesión nueva** de Claude Code dentro del proyecto para que cargue las reglas.

Los subagentes `code-reviewer` y `test-runner` no se copian al proyecto: quedan disponibles para todos desde `~/.claude/agents`.

## Incremento por proyecto
Con `.sdlc/` creado por `--init` se activan las compuertas del incremento (estas bloquean). Sin pruebas aprobadas solo se permiten commits de documentos; la compuerta revisa la carpeta donde corre git. Sin `.sdlc/state.json` no se aplican. Son de Claude Code: Gemini no ejecuta el hook.

## Estándar de diagramas
Procesos en BPMN (reglas en `sim-template/bpmnlintrc.json`, validación con `sim-template/lint.sh`); los demás UML en draw.io. `setup.sh <proyecto>` deja `.bpmnlintrc` en el proyecto.

## Simulador
`sim-template/`: [guía de uso](sim-template/README.md) · [referencia técnica](sim-template/TECNICO.md).

## Versionamiento
`skills/git-workflow/`: ramas, commits con ID, Pull Requests y releases. Aplica a todos los proyectos.

## Compuertas del hook

Estas cuatro piden confirmación.

- Negocio antes que tecnología.
- ADR aceptado en `docs/adr/` antes del primer código.
- Niveles en orden, según `.sdlc/state.json` (o `.sdlc-state.json`).
- Freeze de 24 h, según `.sdlc-freeze`.

Pruebas: `python3 -m unittest hooks/test_sdlc_gates.py`

## Cambiar las reglas

Edita `AGENTS.template.md` y ejecuta `./setup.sh <proyecto> <subcarpetas>`. No edites las copias: se reemplazan (queda respaldo en `~/.sdlc-backup/`).
