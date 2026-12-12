# Intención: claude-marketplace (marketplace personal de Denis)
Autor: Denis · Estado: aceptado · Fecha: 2026-12-11

## Problema
Cada cosa de Denis se instala distinto (`project-supervisor` con su propio marketplace, las otras
skills con symlinks) y nadie más puede elegir qué instalar: "I just want to implement the
marketplace where everyone who wants can implement project supervisor or even another skill like
Marketplace does in Claude Code."

## Resultado esperado
- Un repo nuevo, `Ranteck/claude-marketplace`, que se agrega una vez y desde el que se instala
  cada cosa por separado: "I can install AI native SDLC, also house rules, or maybe project
  supervisor, or another one what I have."
- Es solo un catálogo (sin código de plugins), con un `marketplace.json` y un README: "I just want to act as a marketplace
  where you can select whatever you want. In this case, skills or project supervisor or
  whatever." Cada plugin sigue en su repo principal y se referencia desde ahí, sin copiar código:
  `project-supervisor` entero, skills sueltas (carpetas de ese monorepo, como `ai-native-sdlc`) y
  otras skills de Denis.
- `house-rules` no es plugin: sus reglas se instalan con el `@` import (`install.sh` de
  `Ranteck/house-rules`) y el README del marketplace da ese comando. Denis: "What I want is
  implement the @ symbol in the main skill known as house rules."
- Los perfiles de Denis no instalan nada del catálogo: `project-supervisor` sigue desde su
  carpeta local y `graph-engineer` ya no lo usa.

## Usuarios y sistemas afectados
Quien agregue el marketplace; Denis lo mantiene. Toca el repo nuevo y, solo para que se puedan
instalar, los repos que lista.

## Restricciones
- No se mueve código entre repos ni se pierden historial, estrellas o espejos; ningún repo se
  borra ni archiva.
- Se implementa recién cuando cierre `house-rules-fuera`.
- Crear, renombrar o archivar repos en GitHub y borrar datos de Denis piden su OK, uno por uno;
  commit, push a repos existentes, merge y archivar un intent terminado van sin pregunta, con aviso.
- Antes de publicar una skill de trabajo se revisa que no
  exponga datos internos; Denis decide cuáles entran.
- No toca `house-rules/`, `ai-native-sdlc/`, `supervisar/` ni `supervisar-orca/` de
  `project-supervisor` mientras sus intents estén abiertos.

## Fuera de alcance
- Hacer de `claude-marketplace` el monorepo de todo.
- Convertir `house-rules` en plugin.
- Skills de terceros y cambiar qué hace cada skill.

## Preguntas abiertas
Ninguna.

## Cambios
- 2026-12-11: preguntas abiertas resueltas. La primera versión lista, de las otras skills, solo
  `graph-engineer`; las skills personales son de uso
  personal y no entran (msg_3149209fd548). `project-supervisor` conserva su marketplace propio
  (msg_53785d339d87, 3a). Anotado con OK de Denis (msg_220122f2164d, 3a).
- 2026-12-12: los perfiles de Denis no usan el catálogo. Siguen cargando `project-supervisor`
  desde la carpeta local (msg_220122f2164d, 2a) y `graph-engineer` queda en el catálogo para
  otros, pero Denis ya no lo usa ("In Marketplace you can keep it"); se borraron sus restos
  locales y el repo no se toca (msg_af00f1c99c90, c). Reemplaza "Denis usa el marketplace en sus
  dos perfiles en lugar de las instalaciones sueltas de hoy".
- 2026-12-12: el repo publica también `intent/` y `tests/`, sin código de plugins; antes decía
  "Es solo un catálogo, un `marketplace.json` y un README". Fable: sin versionar se pierden con el
  clon y `tests/probar-catalogo` es lo único que detecta una entrada rota. Aprobado
  (msg_d3d33bf3b9fc, 3a).
- 2026-12-12: el catálogo apunta a todas las skills que Denis desarrolla, con sugerencias sobre lo
  que repite `project-supervisor`. Denis: "in my marketplace should be my entire catalog of my
  skills, what I develop. Also should be suggestions whether any catalog repeats in my project
  supervisor" (msg_7d4f438619cd). Tras el inventario decidió (msg_241bccd7a8df): entra
  `writer-anti-ai` además de `graph-engineer`; quedan el bundle y las piezas sueltas, con aviso
  de duplicado en el README; no entra ninguna skill de trabajo ni personal
  (msg_ac19fd1525c7). Lo demás de Ranteck no es instalable en Claude Code.
- 2026-12-12: commit, push a repos existentes, merge y archivo de un intent terminado van sin
  pregunta, con aviso al supervisor; crear, renombrar o archivar repos y borrar datos de Denis
  siguen pidiendo OK. Directiva de Denis (msg_30bc23362f4e); antes decía "Crear el repo,
  pushear, mergear y borrar piden el OK de Denis, uno por uno".
