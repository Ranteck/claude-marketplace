# Spec: claude-marketplace (desde intent.md 2026-12-11)
Estado: aceptado

## Requisitos
- REQ-1 MUST: con `/plugin marketplace add https://github.com/Ranteck/claude-marketplace.git`, el marketplace queda
  agregado y `/plugin` lista cada plugin del catálogo por separado, con nombre y descripción.
  Origen: Resultado esperado, "se agrega una vez y desde el que se instala cada cosa por separado".
- REQ-2 MUST: el repo contiene el catálogo (`.claude-plugin/marketplace.json`), el README, la
  licencia, `intent/` y `tests/`; ninguna entrada usa una ruta relativa ni copia código de otro
  repo. Origen: Resultado esperado, "Es solo un catálogo (sin código de plugins)".
- REQ-3 MUST: `project-supervisor` se instala entero desde el catálogo y queda con las mismas
  skills, agentes y hook que hoy instala su propio marketplace. Origen: Resultado esperado,
  "`project-supervisor` entero".
- REQ-4 MUST: `ai-native-sdlc` se instala suelto, con su skill y su hook de intent, leyendo la
  carpeta del monorepo, sin instalar el resto de `project-supervisor`. Origen: Resultado
  esperado, "skills sueltas (carpetas de ese monorepo, como `ai-native-sdlc`)".
- REQ-5 SHOULD: `handoff-clear`, `orquestar`, `supervisar` y `jam-noctura` se instalan sueltos
  igual que REQ-4; `supervisar-orca` no entra (es plugin de Orca, no de Claude Code). Origen: ídem.
- REQ-6 MUST: de las otras skills de Denis, la primera versión lista `graph-engineer` y
  `writer-anti-ai` (skill `anti-ai-writing-tics`); las skills personales no entran. Origen: Cambios del intent del 2026-12-12
  (msg_241bccd7a8df).
- REQ-7 MUST: el README lista cada plugin con qué hace, su repo y su comando de instalación, y
  da el comando `@` import de `house-rules` (vía `install.sh` de `Ranteck/house-rules`), sin
  listarlo como plugin. Origen: Resultado esperado, "el README del marketplace da ese comando".
- REQ-8 MUST: listar un plugin no exige cambios en `house-rules/`, `ai-native-sdlc/`,
  `supervisar/` ni `supervisar-orca/` mientras sus intents sigan abiertos; lo que falte para
  instalarlo se declara en la entrada del catálogo. Origen: Restricciones, "No toca […]".
- REQ-9: retirado el 2026-12-12 (ver Cambios).
- REQ-10 MUST: crear el repo en GitHub y borrar datos de Denis esperan su OK, uno por uno; commit,
  push a repos existentes y merge van sin pregunta, con aviso. Se implementa tras el `cierre:` de
  `house-rules-fuera`. Origen: Restricciones.

## Escenarios
- GIVEN un usuario sin el marketplace, WHEN corre `/plugin marketplace add
  https://github.com/Ranteck/claude-marketplace.git` y abre `/plugin`, THEN ve cada plugin por separado (REQ-1).
- GIVEN el marketplace agregado, WHEN instala solo `ai-native-sdlc` y abre una sesión en un
  proyecto con `intent/intent.md`, THEN el hook inyecta el intent y no hay skills de
  `supervisar` ni de `orquestar` (REQ-4).
- GIVEN `project-supervisor` instalado desde el catálogo, WHEN se compara con la instalación desde
  su marketplace propio, THEN tiene las mismas skills, agentes y hooks (REQ-3).
- GIVEN el marketplace agregado, WHEN se abre `/plugin`, THEN aparecen `graph-engineer` y
  `writer-anti-ai`, y ningún plugin fuera de los ocho del catálogo (REQ-6).
- GIVEN el README, WHEN se busca `house-rules`, THEN aparece su comando `@` import y no una
  entrada de plugin (REQ-7).

## Concerns
- Instalar `project-supervisor` entero y además `ai-native-sdlc` suelto carga la skill y el hook
  dos veces; el README tiene que avisarlo (REQ-7).
- `project-supervisor` conserva su marketplace propio, para no romper a quien ya lo instaló
  (msg_53785d339d87, 3a).
- Una entrada sin `plugin.json` en la carpeta es el manifiesto (hooks inline); si la carpeta
  agrega un `plugin.json` más adelante, la entrada tiene que dejar de declarar componentes.

## Cambios
- 2026-12-12: se retira REQ-9 ("los dos perfiles de Denis instalan desde este catálogo lo que hoy
  instalan suelto"): sus perfiles siguen cargando `project-supervisor` desde la carpeta local
  (msg_220122f2164d, 2a) y no usan `graph-engineer`, que sigue en el catálogo (REQ-6) para otros
  (msg_af00f1c99c90, c). Enmienda del intent del mismo día.
- 2026-12-12: REQ-2 admite `intent/` y `tests/` (antes: "solo el catálogo, el README y la
  licencia"), con la enmienda del intent del mismo día (msg_d3d33bf3b9fc, 3a).
- 2026-12-12: REQ-6 suma `writer-anti-ai` y excluye las skills personales, por la enmienda del intent del mismo
  día (msg_241bccd7a8df, msg_ac19fd1525c7).
- 2026-12-12: REQ-10 sigue la directiva de Denis sobre acciones simples (msg_30bc23362f4e), con
  la enmienda del intent del mismo día.
- 2026-12-12: REQ-1 y su escenario usan la URL https, la misma del README, porque `owner/repo`
  prueba SSH y `/plugin` no vuelve a HTTPS (concilio del paso 2, msg_358e9a7c18ab).
