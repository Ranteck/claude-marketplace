# Avance: claude-marketplace

## 2026-12-12 · línea de base (REQ-8)
`Ranteck/project-supervisor` en `3657d044107e5c1ee55fd49bddc2e3203282fce8` (`main` local y
`origin/main`), sin cambios sin commitear.

## OK de Denis (REQ-10)
- 2026-12-12: borrar los restos locales de `graph-engineer` (msg_af00f1c99c90).
- 2026-12-12: commit, push a repos existentes, merge y archivo sin pregunta (msg_30bc23362f4e).
  Crear el repo en GitHub sigue pidiendo OK.
- 2026-12-12: crear `Ranteck/claude-marketplace` público y pushear `main`; LICENSE MIT en
  `writer-anti-ai`; quitar de lo publicado los nombres de las skills personales, también del
  historial antes del primer push (msg_9a767e202394). El historial se reescribió sin cambiar el
  árbol final.
- 2026-12-12: el dueño del catálogo figura como `Ranteck`; el LICENSE conserva el nombre de sus
  otros repos públicos (msg_771e61e70ae7).

## Avisos de push (REQ-10)
- `af412fc` (creación de `main` en `Ranteck/claude-marketplace`) y `b37d812` (LICENSE en
  `Ranteck/writer-anti-ai`): msg_d423428c3ad9.
- `e396a03` y `5b3a5dd`: msg_4a1deac0bcaa.
- Commits posteriores a `5b3a5dd` (registro de la prueba final 1 y este arreglo): msg_6b16cb043467.
- Reescritura de `8f393d3` y `96d8b67` sin los nombres (force push) y registro de la prueba
  final 2: msg_418a7c12ec36.
- Registro de la prueba final 3: msg_1ef36ae097cc.

## 2026-12-12 · prueba final · run run_a49061a131db · task_b0ec206bac13
prueba final: falla · commit 5b3a5dd54d3559f0ab9050939c78286c754024f3
Única causa: una línea no cumple en la revisión de cierre (plan.md:45, avisos de push sin registrar en avance.md). Todos los comandos salieron con 0 y todos los escenarios pasan.

Chequeos:
- clon: git rev-parse HEAD = 5b3a5dd54d3559f0ab9050939c78286c754024f3 y git status --porcelain vacío → pasa
- claude plugin validate --strict . → exit 0
- timeout 900 ./tests/probar-catalogo Ranteck/claude-marketplace --monorepo /home/denis/Proyectos/project-supervisor --base 3657d044107e5c1ee55fd49bddc2e3203282fce8 → exit 0 (REQ-1 a REQ-8 ok)
- REQ-1: marketplace add en perfil temporal sale con 0 y list --available --json da 8 plugins de ranteck, distintos y con descripción → pasa
- REQ-4: perfil temporal con solo ai-native-sdlc@ranteck; la sesión headless emite 1 hook_response de SessionStart, y ese tiene el marcador; plugin details muestra solo la skill ai-native-sdlc → pasa (la sesión sale con 1 por falta de login, como prevé el test)
- REQ-7: ## House Rules del README tiene el comando curl ... | sh y @HOUSE-RULES.md; ni el README ni marketplace.json ofrecen house-rules como plugin → pasa
- Enlaces https del README (14 únicos) responden 200 → pasa
- gh api repos/Ranteck/writer-anti-ai --jq .license.spdx_id da MIT → pasa
- git log --all -p: 0 coincidencias de los nombres de las skills personales; el nombre completo aparece en archivos solo en LICENSE; owner.name es Ranteck → pasa (el nombre sí figura como autor de los commits, fuera de lo que mide el escenario)
- REQ-2: las 8 fuentes son url o git-subdir con https://github.com/...git, ninguna relativa → pasa

Revisión de cierre (la hice yo y no un agente en contexto nuevo, porque el brief de worker prohíbe subagentes; no escribí avance.md):
- Resultado esperado · "se agrega una vez y desde el que se instala cada cosa por separado" → cumple · marketplace add sale con 0 y lista 8 entradas separadas; la suite instaló cada una en su propio perfil temporal desde GitHub.
- Resultado esperado · "Es solo un catálogo (sin código de plugins)" (enmendado: también intent/ y tests/) → cumple · git ls-tree HEAD: .claude-plugin/marketplace.json, README.md, LICENSE, intent/*.md, tests/probar-catalogo; el REQ-2 de la suite revisó los 16 commits.
- Resultado esperado · "Cada plugin sigue en su repo principal y se referencia desde ahí, sin copiar código" → cumple · las 8 fuentes apuntan a Ranteck/project-supervisor, graph-engineer y writer-anti-ai; el REQ-3 de la suite da un inventario idéntico al del marketplace propio.
- Resultado esperado · "house-rules no es plugin ... el README del marketplace da ese comando" → cumple · README.md:34-42; corrí ese install.sh con CLAUDE_CONFIG_DIR temporal: sale con 0 y deja HOUSE-RULES.md, AI-NATIVE-SDLC.md y un CLAUDE.md con @HOUSE-RULES.md y @AI-NATIVE-SDLC.md.
- Resultado esperado · "Los perfiles de Denis no instalan nada del catálogo" → cumple · leí sin cambiar nada known_marketplaces.json, installed_plugins.json y settings.json de ~/.claude y ~/.claude-personal: 0 menciones de ranteck, claude-marketplace o graph-engineer; project-supervisor sale del marketplace directory /home/denis/Proyectos/project-supervisor; no existen skills/graph-engineer ni ~/Proyectos/graph-engineer.
- Restricciones · "No se mueve código entre repos ni se pierden historial, estrellas o espejos; ningún repo se borra ni archiva" → cumple · los 11 repos (catálogo, monorepo, graph-engineer, writer-anti-ai, house-rules, supervisar-orca y los espejos) tienen archived=false y created_at previo al intent (graph-engineer conserva 106 estrellas y supervisor-orchestrator 30); en writer-anti-ai el único cambio es b37d812, que agrega LICENSE sobre ff1e724.
- Restricciones · "Se implementa recién cuando cierre house-rules-fuera" → cumple · house-rules-fuera se archivó en 3657d04 (2026-12-11 19:07 -03); el primer commit del catálogo es 78a3a59 (2026-12-12 17:22 -03).
- Restricciones · "Crear, renombrar o archivar repos en GitHub y borrar datos de Denis piden su OK" → no verificable · avance.md:8 y :10-14 registran el OK para borrar restos de graph-engineer (msg_af00f1c99c90) y para crear el repo (msg_9a767e202394), y af412fc ya los trae al crearse main (21:50:33Z); no puedo ver los mensajes de Denis.
- Restricciones y Cambios 2026-12-12 · "commit, push a repos existentes ... van sin pregunta, con aviso (al supervisor)" → no verificable · la actividad de GitHub muestra dos pushes a un main ya creado (e396a03 a las 21:51:19Z y 5b3a5dd a las 21:52:32Z); no veo el correo al supervisor y avance.md no registra ningún aviso.
- Restricciones · "Antes de publicar una skill de trabajo se revisa ... Denis decide cuáles entran" → cumple · no entró ninguna skill de trabajo: el catálogo tiene solo las 8 decididas y el historial no contiene sus nombres.
- Restricciones · "No toca house-rules/, ai-native-sdlc/, supervisar/ ni supervisar-orca/" → cumple · el REQ-8 de la suite auditó 10 commits desde 3657d04; los 4 que tocan esas carpetas (21c7e96, 5371288, 8c9b757, fbed3dd) son de la directiva de acciones simples de supervisar, no del catálogo.
- Fuera de alcance · "Hacer de claude-marketplace el monorepo de todo" → cumple · el árbol no tiene código de plugins.
- Fuera de alcance · "Convertir house-rules en plugin" → cumple · no hay entrada ni comando /plugin install para house-rules.
- Fuera de alcance · "Skills de terceros y cambiar qué hace cada skill" → cumple · las 8 fuentes son repos de Ranteck que no son forks; writer-anti-ai solo recibió LICENSE y graph-engineer no tiene pushes desde 2026-09-23.
- Preguntas abiertas · "Ninguna." → cumple · intent.md:46.
- Cambios 2026-12-11 · "solo graph-engineer; las skills personales no entran; project-supervisor conserva su marketplace" → cumple · el 12-12 se sumó writer-anti-ai; el REQ-6 de la suite no encontró ningún plugin fuera de los ocho y el REQ-3 instaló project-supervisor@project-supervisor desde su marketplace propio.
- Cambios 2026-12-12 · "los perfiles de Denis no usan el catálogo ... se borraron sus restos locales y el repo no se toca" → cumple · ver la línea de perfiles; graph-engineer tiene pushed_at 2026-09-23.
- Cambios 2026-12-12 · "el repo publica también intent/ y tests/" → cumple · git ls-tree HEAD.
- Cambios 2026-12-12 · "entra writer-anti-ai además de graph-engineer; quedan el bundle y las piezas sueltas, con aviso de duplicado; no entra ninguna skill de trabajo ni personal" → cumple · marketplace.json tiene las dos entradas y README.md:26 avisa el duplicado; buscar SKILL.md, plugin.json y marketplace.json en Ranteck con gh search code solo devuelve repos del catálogo, sus espejos, repos privados excluidos a propósito y un SKILL.md suelto de System-Prompt-Collection que no es plugin.
- Flujo de punta a punta · agregar el marketplace, instalar y abrir una sesión, más el instalador de house-rules → cumple · REQ-1 y REQ-4 en perfiles temporales, la suite instaló los 8 desde GitHub e install.sh funcionó en un perfil temporal.
- Finalización · "intent, spec y plan en Estado: aceptado, el plan hecho y nada sin commitear" → no cumple · los tres están aceptados (intent.md:2, spec.md:2, plan.md:2) y ~/Proyectos/claude-marketplace está limpio en 5b3a5dd, igual a origin/main; pero plan.md:45 (REQ-10) pide que avance.md registre "el aviso de cada push" y no hay ningún registro de los dos pushes a main posteriores a su creación.

Pendiente: anotar en avance.md el aviso de los pushes de e396a03 y 5b3a5dd (o enmendar plan.md:45) y repetir la prueba. El clon y los perfiles temporales están borrados.

## 2026-12-12 · prueba final · run run_a49061a131db · task_9d6eb3bbc294
Informe redactado: sin los nombres de las skills personales ni el apellido (3b).

prueba final: falla · commit 96d8b67f05ed51633fb9042f131e25784577ef29
claude plugin validate --strict . → exit 0
timeout 900 ./tests/probar-catalogo Ranteck/claude-marketplace --monorepo /home/denis/Proyectos/project-supervisor --base 3657d04 → exit 0 (REQ-1 a REQ-8 ok)
REQ-1 marketplace add + list --available (8 plugins de ranteck con descripción) → pasa
REQ-4 ai-native-sdlc suelto: 1 hook_response SessionStart con marcador; details sin supervisar ni orquestar → pasa (la sesión sale con 1 porque el perfil temporal no tiene login)
REQ-7 House Rules (curl install.sh y @HOUSE-RULES.md, sin plugin house-rules en el README ni en marketplace.json) → pasa
Enlaces https del README (14) → pasa, todos 200
writer-anti-ai license → pasa (MIT)
Historial sin los nombres de las skills personales y el nombre completo solo en LICENSE → falla: el commit 8f393d3 agregó intent/avance.md:37 («git log --all -p: 0 coincidencias de los nombres de las skills personales; el nombre completo aparece en archivos solo en LICENSE…»), que contiene esos nombres y el apellido. Sigue en HEAD y ya es público en GitHub. Para arreglarlo hay que reescribir esa línea sin citar los nombres, y también el historial, porque git log --all -p lo incluye.
REQ-2 fuentes url/git-subdir con https://github.com/...git, ninguna relativa → pasa
Revisión de cierre → no hecha: se cortó por límite de uso y no hay líneas de revisión. Hay que repetirla después del arreglo.
Clon y perfiles temporales borrados.

## 2026-12-12 · prueba final · run run_a49061a131db · task_2918369e581c
prueba final: aprueba · commit c48e7c8f3b3de604be3a48d4174ae338c3ec92b6
git rev-parse HEAD → exit 0 (SHA esperado)
git status --porcelain → exit 0 (vacío al inicio y al cierre)
claude plugin validate --strict . → exit 0
timeout 900 ./tests/probar-catalogo Ranteck/claude-marketplace --monorepo /home/denis/Proyectos/project-supervisor --base 3657d044107e5c1ee55fd49bddc2e3203282fce8 → exit 0
Marketplace en perfil temporal → pasa · alta exit 0, ocho plugins distintos de ranteck con descripción.
ai-native-sdlc suelto → pasa · un hook_response de SessionStart con el marcador, plugin details muestra una skill y ninguna de supervisar ni orquestar. La sesión terminó con exit 1 por falta de login después de emitir el evento.
House Rules en README → pasa · README.md:34-44 documenta el comando y el import, sin entrada de plugin.
Enlaces HTTPS del README → pasa · 14 URL distintas devolvieron HTTP 200.
Licencia de writer-anti-ai → pasa · gh api devolvió MIT.
Historial del clon y owner.name → pasa · git log --all -p con grep -i -F -f y auditoría de 19 árboles sin coincidencias fuera de la excepción; la cuarta cadena aparece en LICENSE y owner.name es Ranteck.
Fuentes del catálogo → pasa · ocho fuentes url o git-subdir con URL HTTPS de GitHub terminada en .git.
Revisión de cierre · realizada por este worker, sin subagentes, según el brief.
Resultado esperado · «se agrega una vez y desde el que se instala cada cosa por separado» → cumple · el listado y las ocho instalaciones desde GitHub funcionaron en perfiles temporales.
Resultado esperado · «Es solo un catálogo (sin código de plugins)» → cumple · git ls-files mostró manifiesto, README, LICENSE, intent/ y tests/. Las ocho entradas apuntan a sus repos de origen. El bundle cargó las mismas siete skills, cinco agentes y hook que desde su propio marketplace.
Resultado esperado · «house-rules no es plugin» → cumple · README.md:34-44 y catálogo. El instalador creó los dos archivos y sus imports en un perfil temporal.
Resultado esperado · «Los perfiles de Denis no instalan nada del catálogo» → no verificable · el brief excluye los perfiles reales.
Restricciones · «No se mueve código entre repos ni se pierden historial, estrellas o espejos; ningún repo se borra ni archiva» → no verificable · el catálogo referencia código externo y los seis repos relevantes consultados figuran activos en GitHub. Sin línea de base completa de historial, estrellas y espejos.
Restricciones · «Se implementa recién cuando cierre house-rules-fuera» → cumple · el monorepo lo archivó en 3657d04 el 11/12 a las 19:07 -03. El primer commit del catálogo, 78a3a59, es del 12/12 a las 17:22 -03.
Restricciones · «Crear, renombrar o archivar repos en GitHub y borrar datos de Denis piden su OK» → no verificable · intent/avance.md:7-16 registra los OK de creación y borrado. Sin acceso a los mensajes originales.
Restricciones · «Antes de publicar una skill de trabajo se revisa que no exponga datos internos; Denis decide cuáles entran» → cumple · las ocho entradas coinciden con intent/intent.md:61-66 y el historial alcanzable pasó el chequeo de términos.
Restricciones · «No toca house-rules/, ai-native-sdlc/, supervisar/ ni supervisar-orca/» → cumple · la línea de base es ancestro de main. La suite auditó diez commits del monorepo y la revisión por rutas encontró cambios propios de supervisar, ajenos al catálogo.
Fuera de alcance · «Hacer de claude-marketplace el monorepo de todo» → cumple · el árbol del commit carece de código de plugins.
Fuera de alcance · «Convertir house-rules en plugin» → cumple · el manifiesto no tiene esa entrada y README.md:34-44 enlaza el instalador.
Fuera de alcance · «Skills de terceros y cambiar qué hace cada skill» → cumple · las ocho fuentes pertenecen a Ranteck y GitHub las identifica como repos que no son forks. Las entradas referencian las skills existentes y b37d812 solo agregó LICENSE.
Preguntas abiertas · «Ninguna» → cumple · intent/intent.md:45-51.
Cambios 2026-12-11 · «project-supervisor conserva su marketplace propio» y exclusiones → cumple · las dos instalaciones del bundle funcionaron y el catálogo coincide con el inventario enmendado el 12/12.
Cambios 2026-12-12 · «los perfiles de Denis no usan el catálogo» y «graph-engineer queda en el catálogo para otros» → no verificable · graph-engineer se instaló desde el catálogo y GitHub informa último push el 23/09. El uso y los restos locales quedaron fuera de la verificación de perfiles reales.
Cambios 2026-12-12 · «el repo publica también intent/ y tests/» → cumple · ambos directorios están versionados en el árbol de HEAD y no incluyen código de plugins.
Cambios 2026-12-12 · «entra writer-anti-ai además de graph-engineer» y aviso de duplicado → cumple · ambas skills se instalaron desde GitHub. README.md:26 advierte sobre instalaciones combinadas.
Cambios 2026-12-12 · «commit, push a repos existentes, merge y archivo de un intent terminado van sin pregunta, con aviso» → no verificable · intent/avance.md:18-24 vincula los pushes visibles en GitHub a los avisos. La hora de los avisos depende de los mensajes originales.
Flujo de punta a punta · «agregar, instalar y abrir una sesión» → cumple · ocho instalaciones desde GitHub, hook con un único marcador y ambos imports de House Rules instalados en perfiles temporales.
Finalización · «intent, spec y plan en Estado: aceptado, el plan hecho y nada sin commitear» → cumple · intent.md:2, spec.md:2, plan.md:2. intent/avance.md registra el concilio, la publicación y los avisos de push. SHA igual a origin/main y clon limpio. Suite y revisión final completadas.
Clon y perfiles temporales borrados.
