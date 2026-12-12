# Plan: claude-marketplace (desde spec.md 2026-12-11 e intent.md 2026-12-11)
Estado: aceptado (revisión 3, tras el concilio y la revisión de Fable del 2026-12-12)

## Archivos que cambian
Repo nuevo `~/Proyectos/claude-marketplace/`; ya existen sin git `intent/intent.md`,
`intent/spec.md` e `intent/plan.md`. Nuevos:
- `.claude-plugin/marketplace.json` con `name` `ranteck` (Denis, msg_77c0f78ac55c: Claude Code 2.1.346
  rechaza `claude-marketplace` como nombre reservado; el repo conserva su nombre), `description` y
  ocho entradas, cada una con `description` y fuente `url` o `git-subdir` con URL
  `https://github.com/...git` (con `owner/repo`, `/plugin` prueba SSH y no cae a HTTPS; ninguna
  fuente de texto relativa):
  - `project-supervisor`: `url` → `Ranteck/project-supervisor`.
  - `handoff-clear`, `orquestar`, `supervisar`: `git-subdir` → su carpeta del monorepo; tienen
    `plugin.json`, así que la entrada no declara componentes.
  - `ai-native-sdlc`: `git-subdir`, sin `plugin.json`; la entrada es el manifiesto:
    `skills: ["./skills/ai-native-sdlc"]` y `hooks` como objeto de eventos inline, `SessionStart`
    con matcher `startup|resume|clear|compact` y comando
    `sh "${CLAUDE_PLUGIN_ROOT}/skills/ai-native-sdlc/scripts/load-intent.sh"` (la raíz instalada
    es la carpeta, no el monorepo).
  - `jam-noctura`: `git-subdir`; `skills` con las tres carpetas (`./skills/turno-noche`,
    `./skills/despertador-limite`, `./skills/apagado-seguro`).
  - `graph-engineer`: `url` → `Ranteck/graph-engineer` (`develop`);
    `skills: ["./skills/graph-engineer"]`, sin `.claude/skills/`.
  - `writer-anti-ai`: `url` → `Ranteck/writer-anti-ai` (`master`);
    `skills: ["./anti-ai-writing-tics"]`.
- `README.md`: cada plugin con qué hace, repo e instalación; el `@` import de `house-rules`;
  aviso de no combinar `project-supervisor` con sus partes sueltas ni con su marketplace propio;
  dependencias de `supervisar` suelto (`ai-native-sdlc`, `handoff-clear`); prerrequisito Codex
  e invocación con namespace de `graph-engineer`.
- `LICENSE` (MIT), `intent/avance.md` y `tests/probar-catalogo`.

## Tests a escribir
`tests/probar-catalogo` usa un `CLAUDE_CONFIG_DIR` temporal por plugin y un cwd neutro.

| Test (comportamiento observable) | REQ que cubre |
| --- | --- |
| `claude plugin validate` pasa; el marketplace agregado lista los ocho con `description` | REQ-1 |
| Los árboles de todos los commits a publicar tienen solo las rutas permitidas; toda fuente es `url` o `git-subdir` con `https://` | REQ-2 |
| Inventario de `project-supervisor` del catálogo igual al de su marketplace propio (skills, cinco agentes, hook) | REQ-3 |
| `ai-native-sdlc` suelto: con un `intent/intent.md` ficticio con marcador, el marcador sale una sola vez en una sesión nueva; ninguna otra skill del monorepo | REQ-4 |
| Inventario exacto de `handoff-clear`, `orquestar`, `supervisar` y las tres skills de `jam-noctura`; `supervisar-orca` ausente | REQ-5 |
| `graph-engineer` trae su skill y no `invariant-check`; `writer-anti-ai` trae `anti-ai-writing-tics`; ningún plugin fuera de los ocho del catálogo, así que las skills personales quedan fuera sin nombrarlas | REQ-6 |
| El README tiene los ocho plugins, el `@` import de `house-rules` sin entrada de plugin y los avisos | REQ-7 |
| La línea de base del monorepo es ancestro de su `main` y ningún commit posterior es de este catálogo (otros intents lo avanzan) | REQ-8 |
| `avance.md` registra el OK de Denis para crear el repo y cada borrado, y el `status` que avisó cada push al supervisor, mandado antes del push que cubre | REQ-10 |

## Orden de trabajo
1. **Catálogo, README y test** (REQ-1 a 8). Worker Codex medio; commit por parte; corre
   `tests/probar-catalogo` contra el directorio local.
1b. **Sumar `writer-anti-ai`** (REQ-6, enmienda del 2026-12-12): entrada, fila del README y
   test. Worker Codex medio.
2. **Concilio** (solo lectura) y un agente nuevo que intente romperlo (6.4).
3. **Publicar** (REQ-10), con un OK por cosa: crear `Ranteck/claude-marketplace` público y
   pushear; repetir `tests/probar-catalogo` contra GitHub.
4. **Perfiles**: sin cambios (REQ-9 retirado). Los restos locales de `graph-engineer` ya se
   borraron con OK de Denis el 2026-12-12 (msg_af00f1c99c90).
5. **Prueba final** (supervisar, paso 8).

## Riesgos
- Combinar `project-supervisor` con sus partes sueltas, o con su marketplace propio, duplica
  skills y hooks, o hace que se descarten los hooks de una copia.
- `supervisar` suelto no resuelve solo las rutas de `ai-native-sdlc` ni de `handoff-clear`; con
  `supervisar` de la carpeta, Orca y Claude leen la misma copia.
- `supervisar/` y `handoff-clear/` fijan `"version": "0.1.0"`: quien los instale no recibe
  commits nuevos hasta que cambie ese valor, y la entrada no lo pisa. README lo avisa; quitarlo
  va como propuesta aparte (en `supervisar/`, cuando REQ-8 lo permita).
- Si `ai-native-sdlc` o `jam-noctura` agregan un `plugin.json`, sus entradas dejan de declarar
  componentes.
- Las fuentes siguen `main` y `develop`: quien instala recibe el último push sin revisión
  (riesgo aceptado; el mismo modelo que el marketplace propio).
- `git-subdir` necesita clon parcial; si falla, usar el espejo con `url`, tras comprobar que
  coincide con el monorepo y repetir los tests.

## Prueba
- `tests/probar-catalogo` local (paso 1) y contra GitHub (paso 3): REQ-1 a 7.
- Auditoría de los commits del monorepo desde la línea de base, en el test: REQ-8.
- `avance.md` con los OK: REQ-10.

## Cambios
- 2026-12-12: la fila REQ-10 precisa que cada push se avisa con un `status` mandado antes del
  push, para que el registro en `avance.md` no dependa de sí mismo. Origen: prueba final 1
  (task_b0ec206bac13).
