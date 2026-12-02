# Planificación y gestión del desarrollo de software agéntico

## Resumen ejecutivo

El desarrollo agéntico no necesita necesariamente sustituir Scrum o Kanban; necesita **cambiar aquello sobre lo que se planifica y limita el trabajo**. En un equipo tradicional, la capacidad escasa es principalmente el tiempo de implementación humana. Con agentes de programación, la generación de código puede paralelizarse mucho más, mientras que pasan a ser cuellos de botella la definición de requisitos, la arquitectura, la provisión de contexto, la revisión, la integración y la verificación. Estudios recientes con profesionales señalan precisamente ese desplazamiento hacia requisitos, coordinación, revisión, evaluación y despliegue. citeturn904878view0turn533394view0

No existe todavía, a noviembre de 2026, un equivalente a Scrum plenamente consolidado y estandarizado para equipos humano‑agente. Lo que sí está apareciendo es una convergencia bastante clara alrededor de cinco ideas: **spec-driven development**, unidades pequeñas de trabajo ejecutables independientemente, grafos explícitos de dependencias, ejecución paralela aislada y gates de verificación antes de integrar. GitHub Spec Kit, Kiro, OpenSpec, BMad, Microsoft Agentic‑Agile, GitHub Agentic Engineering System y el agentic SDLC de Red Hat representan distintas versiones de esa tendencia. citeturn733123search0turn733123search5turn646970search5turn962675view3turn962675view1turn962675view0turn962675view2

Mi conclusión es que el modelo operativo más sólido actualmente es una especie de **“Kanban agéntico + especificaciones ejecutables + verificación por evidencia”**: mantener un backlog humano orientado a valor, transformar cada elemento suficientemente maduro en un contrato preciso para agentes, construir un DAG de tareas, lanzar sólo las tareas independientes en paralelo y limitar el WIP no por el número de agentes disponibles, sino por la **capacidad humana y automática de revisar e integrar su producción**. Esta es una síntesis, no una metodología estandarizada, pero encaja especialmente bien con la teoría de flujo de Kanban, con las prácticas SDD emergentes y con la evidencia disponible sobre costes de revisión. citeturn179757search1turn733123search1turn626594view1turn782023search0

## Qué es —y qué no es— el desarrollo agéntico

Conviene distinguir tres capas que en la literatura y en el marketing se mezclan con frecuencia.

| Ámbito | Pregunta central | Ejemplos |
|---|---|---|
| **Desarrollo de software mediante agentes** | ¿Cómo organiza un humano o un equipo el trabajo que ejecutan coding agents? | Codex, Claude Code, Copilot Coding Agent, Cursor, Kiro |
| **Planificación interna del agente** | ¿Cómo decide el propio agente qué pasos ejecutar? | ReAct, planners, subagentes, runtime decomposition |
| **Desarrollo de productos agénticos** | ¿Cómo diseñamos una aplicación cuyo producto contiene agentes? | Agent SDKs, AutoGen, LangGraph, OpenHands SDK |

La investigación solicitada corresponde fundamentalmente al primer nivel. La planificación interna importa porque condiciona qué tareas conviene delegar, pero un árbol de pensamiento o un planner interno **no sustituye un proceso de ingeniería del equipo**. Del mismo modo, MetaGPT, ChatDev o AgileCoder son valiosos como experimentos sobre coordinación multiagente, pero principalmente modelan “equipos de agentes” dentro de un sistema, no la gobernanza cotidiana de un equipo humano que utiliza agentes. MetaGPT codifica SOPs y roles; ChatDev organiza conversaciones entre roles especializados; AgileCoder añade sprints, Product Manager, Scrum Master, Developer y Tester. citeturn244424academia1turn244424academia2turn904878view4

La conexión sí es útil: estos trabajos muestran que los agentes funcionan mejor cuando existe **estructura explícita**. AgileCoder, por ejemplo, incorpora planificación incremental, revisión separada y un grafo de dependencias del código; sus ablaciones muestran degradación al eliminar revisión o testing, y problemas de contexto cuando se elimina el grafo de dependencias. Sus resultados siguen siendo experimentales y no demuestran que una empresa real deba adoptar exactamente su proceso. citeturn904878view4

También está apareciendo una distinción importante entre **human-in-the-loop** y **human-on-the-loop**. Red Hat describe un modelo en el que el humano valida la intención inicial y realiza controles críticos, mientras que las fases intermedias pueden progresar autónomamente; la organización monitoriza el proceso y sólo interviene cuando existen señales relevantes. Es una propuesta empresarial reciente, todavía sin validación independiente comparable a la de Scrum o Kanban. citeturn962675view2

## Metodologías y marcos que están emergiendo

La familia con más tracción práctica es **Spec-Driven Development (SDD)**. GitHub Spec Kit estructura el trabajo como `Specify → Plan → Tasks → Implement → Converge`; cada fase genera artefactos persistentes que alimentan la siguiente y sirven de contexto al agente. La idea fundamental es que la especificación deja de ser documentación secundaria y pasa a convertirse en el principal contrato entre humano y agente. citeturn733123search1turn733123search2

Kiro aplica una variante especialmente interesante para planificación: genera requisitos, diseño y `tasks.md`, construye automáticamente un **grafo de dependencias** y ejecuta las tareas independientes por “waves”. Una wave contiene tareas paralelizables; la siguiente sólo empieza cuando se satisfacen sus dependencias. Este patrón se aproxima bastante a lo que podría convertirse en el equivalente agéntico de la planificación de sprint. citeturn733123search5

OpenSpec sigue la misma dirección, con especificaciones y cambios versionados para asistentes de código. Su interés para equipos es que el cambio de requisitos y su relación con diferentes componentes queda expresado como artefactos del repositorio, en vez de depender de una conversación efímera con el modelo. citeturn646970search5

**BMad Method** va más lejos e intenta cubrir todo el ciclo: análisis, planificación, implementación y verificación. Utiliza agentes especializados de producto, arquitectura, UX, desarrollo y testing; los handoffs se realizan mediante archivos persistentes y no mediante el historial de conversación. Incluye además trazabilidad requisito→decisión arquitectónica→implementación y un gate previo a la implementación para detectar decisiones no especificadas. Es un proyecto open source con una comunidad considerable, pero sus métricas de adopción son del propio proyecto y no existe todavía evidencia experimental independiente que valide el método completo. citeturn962675view3

**Agentic‑Agile Development**, publicado por Microsoft como plantilla experimental, es probablemente la propuesta más explícitamente comparable a Agile. Propone historias “spec-first”, criterios de aceptación, ownership de archivos, waves de trabajo paralelo, gates de gobernanza y medición continua. El propio repositorio advierte que se trata de un área activa de investigación y que el comportamiento agéntico sigue siendo no determinista. citeturn962675view1

Su descomposición de ejemplo es significativa: primero identifica componentes, luego construye dependencias y finalmente agrupa historias en waves. Una base de datos o contrato compartido se implementa primero; posteriormente se lanzan en paralelo aquellas historias que sólo dependen de esa base. citeturn626594view2

**GitHub Agentic Engineering System (AES)** es más un marco organizativo que una metodología de ejecución. Modela el sistema mediante tres actividades —define, deliver y detect— y tres modos —director, performer y assessor— que pueden ser realizados por humanos o agentes según riesgo, claridad y madurez. GitHub recomienda aumentar la autonomía sólo cuando la tarea está bien acotada, el contexto es bueno y existe una vía clara de evaluación. citeturn962675view0

**Red Hat Agentic SDLC** propone `Plan → Build → Verify → …` con control humano “on the loop”, evaluaciones continuas y separación entre generación y revisión: el elemento que produce una solución no debería ser quien certifique su corrección. De nuevo, es una propuesta empresarial y no un estándar independiente. citeturn962675view2

Finalmente están los **Ralph loops**: ciclos en los que un agente recibe repetidamente una especificación o backlog, ejecuta una unidad, verifica el estado y continúa con la siguiente. Son útiles para autonomía prolongada y trabajo batch, pero un loop por sí solo es un patrón de ejecución, no una metodología de desarrollo completa. Implementaciones actuales añaden gates, routing entre agentes, revisión y recuperación para convertir ese patrón en algo más parecido a un pipeline. citeturn646970search10turn646970search19

En términos de madurez:

| Enfoque | Estado en 2026 | Evaluación |
|---|---|---|
| Scrum / Kanban | Consolidado | Décadas de uso |
| SDD como patrón | **Emergente pero muy plausible** | Múltiples implementaciones independientes |
| Spec Kit / Kiro / OpenSpec | Producción/comercial-open source | Evidencia principalmente de herramientas |
| BMad | Comunidad open source | Amplio alcance, poca validación independiente |
| GitHub AES / Red Hat Agentic SDLC | Marco empresarial emergente | Principalmente experiencia del proveedor |
| Microsoft Agentic‑Agile | Experimental | Metodología explícita, muy reciente |
| AgileCoder / MetaGPT / ChatDev | Investigación | Benchmarks experimentales |
| Ralph | Patrón operativo | Evidencia comunitaria, no metodología formal |

Esta clasificación es una síntesis basada en la naturaleza de las fuentes y en el nivel de validación publicado, no una clasificación oficial. citeturn962675view1turn962675view0turn962675view2turn904878view4

## Cómo cambia la planificación respecto a Scrum y Kanban

Scrum sigue siendo perfectamente compatible con agentes. La guía oficial continúa definiendo un Product Backlog, Sprint Goal, Sprint Backlog, Increment y Definition of Done; ninguna de esas abstracciones presupone que el trabajo tenga que escribirlo directamente una persona. citeturn143594search1turn143594search3

Lo que pierde importancia es utilizar el sprint como aproximación indirecta a la **capacidad de escritura de código**. Un humano puede lanzar varios agentes simultáneamente y herramientas como Codex, Claude Code, Cursor o Kiro soportan múltiples sesiones, subagentes o ejecuciones paralelas. Codex utiliza worktrees para aislar agentes; Claude Code también permite worktrees y fan‑out de subtareas; Kiro y Cursor mantienen dependencias mientras ejecutan pasos independientes simultáneamente. citeturn733123search9turn179757search6turn179757search7turn179757search8turn733123search5

Por eso **Kanban resulta especialmente natural**. La Guía Kanban de mayo de 2025 sigue centrando el sistema en visualizar el workflow, gestionar activamente sus elementos y optimizar el flujo. citeturn179757search1 La adaptación agéntica que propongo consiste en que el WIP crítico sea:

`Specs listas → Agentes ejecutando → Esperando verificación → Revisión humana → Integración`

y no simplemente `To do → Doing → Done`.

La consecuencia más importante es que **no conviene lanzar tantos agentes como técnicamente sea posible**. Conviene lanzar tantos como el downstream pueda validar. Esta recomendación se apoya indirectamente en la evidencia disponible: el estudio controlado de METR con herramientas de comienzos de 2025 encontró que desarrolladores expertos trabajando sobre repositorios que conocían muy bien tardaron un 19 % más con IA, y el tiempo de revisión y edición del código generado fue uno de los costes destacados. METR posteriormente señaló que los sistemas de 2026 probablemente habían mejorado sustancialmente, pero que sus nuevos datos ya no permitían estimar de forma fiable el tamaño del speedup. citeturn782023search0turn782023search1

Por tanto, una “velocidad” elevada de PRs de agentes puede ser una **métrica engañosa**. Microsoft propone medir, entre otras cosas, fidelidad spec→implementación, conflictos entre trabajos paralelos, aceptación sin rework, rondas hasta quedar limpio, defectos escapados, coste por issue y tiempo humano por feature; explícitamente desaconseja interpretar commits, líneas o volumen de PRs como productividad cuando existe paralelismo agéntico. citeturn626594view1

La investigación empírica de 2026 refuerza la necesidad de medir comportamiento real. Un estudio longitudinal de 669 desarrolladores y 103 repositorios encontró un incremento significativo en documentación y mejoras menores en disciplina de testing tras adoptar agentes; no encontró evidencia de reducción del esfuerzo productivo humano. citeturn904878view1 Otro estudio de 9.427 PRs agénticos encontró diferencias entre desarrolladores core y periféricos en cómo verificaban y aceptaban trabajo, y observó que los core developers tendían a exigir más consistentemente CI antes de integrar. citeturn566903academia8

## Prácticas que parecen especialmente importantes

La unidad básica de planificación debería ser **más contractual que una user story convencional**. Además de “como usuario quiero…”, una tarea para un agente funciona mejor si contiene objetivo, criterios observables de aceptación, restricciones negativas, interfaces afectadas, límites de archivos o componentes, tests esperados y qué no debe modificarse. Este patrón aparece explícitamente en Agentic‑Agile, Spec Kit, Kiro y BMad. citeturn962675view1turn733123search3turn733123search5turn962675view3

La descomposición debería producir un **DAG de trabajo**. Las dependencias duras —schema, interfaces, contratos, migraciones, APIs compartidas— deben resolverse antes de paralelizar los consumidores. Microsoft propone waves basadas en dependencias y ownership; Kiro calcula ese mismo tipo de grafo automáticamente. citeturn626594view2turn733123search5

El paralelismo debe acompañarse de **aislamiento**. Si dos agentes modifican los mismos archivos o conceptos simultáneamente, se crea una falsa aceleración seguida de conflictos y rework. Codex y Claude Code usan Git worktrees precisamente para separar estados de trabajo, y Microsoft Agentic‑Agile propone medir explícitamente el file-overlap entre historias concurrentes. citeturn733123search9turn179757search6turn626594view1

La revisión debería ser **asimétrica y adversarial**: un agente implementa; otro agente o herramienta verifica; el humano valida decisiones de mayor riesgo. Red Hat formaliza expresamente la separación entre generación y revisión. AgileCoder también obtiene mejores resultados al mantener una revisión estructurada en varios pasos que al colapsarla en un único prompt. citeturn962675view2turn904878view4

La gestión de contexto deja de ser una cuestión de “escribir un prompt mejor”. El contexto debe convertirse en **infraestructura versionada**: specs, ADRs, convenciones, mapas de arquitectura, instrucciones del repositorio, contratos y decisiones persistentes. Spec Kit produce artefactos entre fases; BMad conserva decisiones como archivos del repositorio; Kiro usa steering files; Claude y Cursor permiten que subagentes trabajen con contextos separados. citeturn733123search1turn962675view3turn733123search4turn179757search8

Además, no toda descomposición mejora automáticamente la eficiencia. Un estudio de 2026 sobre runtime-structured decomposition encontró que una descomposición estática podía aumentar el coste de reintentos, mientras que separar subtareas mediante control ejecutable y reintentar sólo la parte fallida redujo el coste de retry hasta un 51,7 % frente al monolito y un 73,2 % frente a la descomposición estática en sus workloads. Es evidencia sobre arquitectura interna de agentes, pero su principio se traslada bien a procesos de trabajo: **las unidades deben poder fallar y reintentarse aisladamente**. citeturn904878view3

## Flujo práctico recomendado

### Para un desarrollador individual

Mi propuesta sería un **Agentic Kanban ligero**.

Mantendría cinco estados: `Idea → Spec ready → Agent running → Verify/Review → Done`. El WIP de `Agent running` podría ser 2–4, pero `Verify/Review` debería tener un límite muy pequeño —por ejemplo 2— porque tu capacidad de comprender y validar cambios no escala al mismo ritmo que el número de agentes. La lógica deriva de Kanban y del problema observado de revisión/rework en estudios reales. citeturn179757search1turn782023search0

Ejemplo: quieres añadir autenticación mediante OAuth.

Primero crearías `spec/auth-oauth.md` con comportamiento esperado, endpoints, restricciones, errores, seguridad y criterios de aceptación. Después pedirías a un agente que produzca el plan y el DAG:

```text
A. Contratos y tipos OAuth
B. Adaptador del proveedor       depende de A
C. Persistencia de sesiones      depende de A
D. Endpoints HTTP                depende de B y C
E. Tests de integración          depende de D
```

Ejecutarías B y C en paralelo en worktrees distintos. Cada agente tendría como contexto la spec, los ADRs relevantes y sólo la parte necesaria del repositorio. Tras cada tarea exigirías lint, tests y una auto‑revisión. D sólo comenzaría cuando ambas PR anteriores estuviesen verificadas. E actuaría como comprobación del comportamiento global. El patrón coincide con waves de Kiro/Microsoft y con el aislamiento que soportan Codex y Claude Code. citeturn733123search5turn626594view2turn733123search9turn179757search6

Para cada cambio registraría sólo seis métricas: tiempo spec→merge, tiempo humano de revisión, primera aceptación sin rework, número de rondas de revisión, defectos post‑merge y coste del agente. Evitaría medir líneas de código o commits como productividad. citeturn626594view1

### Para un equipo

Para varios desarrolladores propondría conservar **Scrum en el nivel de producto** y utilizar **Agentic Kanban en el nivel de ejecución**.

El Product Owner continuaría priorizando outcomes y manteniendo el Product Backlog. Sprint Planning, cuando se utilice, elegiría objetivos y epics; pero la descomposición técnica produciría después specs y un DAG de tareas agénticas. Esto mantiene los mecanismos de inspección y adaptación de Scrum sin obligar a utilizar la capacidad tradicional como modelo de ejecución. citeturn143594search1turn143594search3

Supongamos un equipo que tiene que implementar facturación:

```text
Epic: suscripciones y facturación

Wave 0
 └─ Contratos de dominio + schema + ADR

Wave 1
 ├─ Agente A: persistencia
 ├─ Agente B: integración Stripe
 └─ Agente C: UI de administración

Wave 2
 ├─ Agente D: API de billing
 └─ Agente E: integración frontend/backend

Wave 3
 ├─ Agente F: tests end-to-end
 ├─ Agente G: security review
 └─ Humano: revisión de arquitectura y comportamiento

Release gate
 └─ CI + seguridad + criterios de aceptación + observabilidad
```

Cada tarea tendría ownership de archivos o módulos para reducir solapamiento. Los agentes implementarían en ramas/worktrees aislados. Un agente revisor podría detectar problemas mecánicos y de consistencia, pero el responsable humano conservaría la autoridad sobre cambios de contrato, seguridad, migraciones irreversibles o decisiones arquitectónicas. Esta combinación se alinea con los patrones de waves, aislamiento, assessor/performer y adversarial review de las propuestas actuales. citeturn626594view2turn962675view0turn962675view2

El Daily Scrum tampoco tendría que convertirse en “qué código escribí ayer”. Sería más útil revisar **estado del sistema de trabajo**: specs bloqueadas, agentes esperando información, PRs envejeciendo, fallos de CI recurrentes, review WIP y dependencias que están bloqueando waves. Esto es una adaptación coherente con la función inspect/adapt de Scrum y con los principios de gestión de flujo de Kanban. citeturn143594search2turn179757search1

En definitiva, la evolución probablemente no sea “Scrum para humanos → una metodología completamente nueva”, sino:

**Agile para decidir valor + SDD para expresar intención + DAG/waves para planificar agentes + Kanban para controlar capacidad de integración + CI/evals/revisión humana para demostrar corrección.**

La evidencia disponible todavía no permite afirmar que este modelo sea óptimo universalmente, pero es el patrón que mejor encaja con las implementaciones reales, la investigación académica y las experiencias empresariales publicadas hasta noviembre de 2026. citeturn566903search6turn904878view0turn962675view0turn962675view2

## Evidencia, limitaciones y grado de confianza

La principal precaución es que **la velocidad de evolución de los modelos es mayor que la de la evidencia científica**. El RCT de METR de 2025 encontró una ralentización del 19 % en un contexto concreto: 16 desarrolladores experimentados, 246 tareas y repositorios que conocían desde hacía años. METR advirtió en febrero de 2026 que los nuevos agentes probablemente producen mejores resultados, pero que los sesgos de selección de su experimento posterior hacían imposible obtener una estimación fiable del efecto actual. citeturn782023search0turn782023search1

Los estudios de repositorios de 2026 aportan datos de mayor escala, pero son observacionales: permiten saber cómo está cambiando el comportamiento, no demostrar que una determinada metodología sea causalmente mejor. citeturn904878view1turn566903academia8

También existe un problema de evaluación en la investigación multiagente. Una revisión sistemática publicada en 2026 encontró una gran heterogeneidad en métricas y abundancia de evaluaciones de sistemas completos, pero poca capacidad para atribuir mejoras a decisiones individuales de diseño. Por tanto, resultados prometedores de MetaGPT, AgileCoder u otros sistemas no equivalen todavía a evidencia de que sus procesos sean mejores para organizaciones humanas. citeturn566903search6

Por ello, la estrategia más defendible hoy no es adoptar una metodología agéntica completa como dogma, sino **instrumentar el propio proceso y experimentar**. Medir qué tipos de tarea producen ahorro real, qué specs generan menor rework, dónde aparecen cuellos de botella y qué nivel de autonomía es seguro ofrece más información que cualquier benchmark genérico. Ese enfoque coincide con la recomendación de medir outcomes y no actividad de Agentic‑Agile, con el enfoque de instrumentación organizativa de Red Hat y con la cautela metodológica de METR. citeturn626594view1turn962675view2turn782023search1

## Fuentes primarias y lecturas clave

| Fecha | Fuente | Utilidad |
|---|---|---|
| Nov. 2020 | [Scrum Guide](https://scrumguides.org/scrum-guide.html) | Referencia oficial de Scrum. citeturn143594search1 |
| May. 2025 | [The Kanban Guide](https://kanbanguides.org/the-kanban-guide/2025.5/) | Referencia actual de flujo, WIP y Kanban. citeturn179757search1 |
| Jul. 2025 | [METR — Measuring the Impact of Early‑2025 AI](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) | RCT sobre productividad real de desarrolladores. citeturn782023search0 |
| 2024 | [AgileCoder](https://arxiv.org/abs/2406.11912) | Scrum/agile aplicado experimentalmente a equipos multiagente. citeturn904878view4 |
| 2026 | [GitHub Spec Kit](https://github.github.com/spec-kit/) | Implementación madura de Spec‑Driven Development. citeturn733123search0 |
| 2026 | [Kiro Specs](https://kiro.dev/docs/specs/) | Dependencias y ejecución paralela por waves. citeturn733123search5 |
| 2026 | [Microsoft Agentic‑Agile](https://github.com/microsoft/agentic-agile-template) | Metodología explícita para equipos humano‑agente. citeturn962675view1 |
| Ago. 2026 | [GitHub Agentic Engineering System](https://github.com/resources/insights/agentic-engineering-system) | Gobernanza y asignación humano/agente a escala organizativa. citeturn962675view0 |
| Jul. 2026 | [Red Hat Agentic SDLC](https://www.redhat.com/en/blog/building-future-core-concepts-red-hats-agentic-software-development-life-cycle) | Human‑on‑the‑loop, evaluación y gates empresariales. citeturn962675view2 |
| 2026 | [BMad Method](https://bmadcode.com/method) | Metodología comunitaria de ciclo completo basada en artefactos persistentes. citeturn962675view3 |
| May. 2026 | [Runtime‑Structured Task Decomposition](https://arxiv.org/abs/2605.15425) | Evidencia experimental sobre descomposición y retry aislado. citeturn904878view3 |
| Jul. 2026 | [How Do Practitioners Build SE Agents?](https://chao-peng.github.io/publication/arxiv26practitioners/arxiv26practitioners.pdf) | Estudio mixto con 20 entrevistas y 80 encuestados sobre cambios de proceso. citeturn904878view0turn533394view0 |
| 2026 | [ESEM — Does Working with AI Agents Change How Developers Code, Test, and Review?](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.67) | Evidencia longitudinal sobre comportamiento de desarrolladores. citeturn904878view1 |