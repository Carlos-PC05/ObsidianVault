# 08. EDDOps — Desarrollo y operación de agentes LLM guiados por evaluación

> Lectura crítica para el TFG — Agent Security Lab.

## Ficha bibliográfica

- **Título** *Evaluation-Driven Development and Operations of LLM Agents: A Process Model and Reference Architecture*.
- **Autores** Boming Xia, Qinghua Lu, Liming Zhu, Zhenchang Xing, Dehai Zhao y Hao Zhang.
- **Versión consultada** Preprint arXiv:2411.13768v3, 17 de noviembre de 2025. [Artículo](https://arxiv.org/abs/2411.13768v3)
- **Lectura recomendada** §3 para el método de revisión, §4.2 y tabla 2 para los criterios de diseño, §§5–6 para el proceso y la arquitectura, §7 para la validación.

## 1. Pregunta y aportación

¿Cómo evaluar un agente cuyo comportamiento depende del modelo, la orquestación, las herramientas y el entorno, y puede cambiar tras el despliegue? Los autores proponen **EDDOps** (*Evaluation-Driven Development and Operations*). La evaluación acompaña al agente durante todo su ciclo de vida y sus resultados quedan vinculados a decisiones concretas sobre el sistema.

La contribución consta de un **modelo de proceso**, que indica qué actividades y evidencias hacen falta, y una **arquitectura de referencia**, que asigna responsabilidades para recoger, interpretar y utilizar esas evidencias. La evaluación offline permite comparaciones controladas y pruebas de regresión. La evaluación online ayuda a detectar problemas que surgen con el uso real. Ambas alimentan el mismo ciclo de mejora.

## 2. Cómo se obtuvo la propuesta

La revisión multivocal combina literatura académica y fuentes de la práctica profesional. La búsqueda inicial se realizó el 5 de junio de 2024 y se amplió siguiendo referencias y citas e incorporando fuentes posteriores consideradas relevantes. Dos autores cribaron los trabajos de forma independiente y resolvieron discrepancias por discusión. El corpus final incluyó **134 fuentes académicas y 27 herramientas, marcos o plataformas**. Los autores codificaron las fuentes y utilizaron análisis temático y recuentos descriptivos para derivar seis criterios.

| Criterio | Implicación para la evaluación |
|---|---|
| D1. Cobertura del ciclo de vida | Evaluar antes del despliegue y durante la operación. |
| D2. Mezcla de métricas | Combinar resultados de extremo a extremo con comprobaciones por paso y por grupos de casos. |
| D3. Comportamiento del sistema | Evaluar la orquestación y usar pruebas del modelo para explicar fallos del conjunto. |
| D4. Evaluación adaptable | Mantener una batería estable para comparar versiones y añadir comprobaciones cuando cambien los riesgos. |
| D5. Ciclo de retroalimentación | Vincular hallazgos con cambios registrados en políticas, flujos o modelos. |
| D6. Supervisión humana | Automatizar juicios rutinarios y escalar casos ambiguos, de alto impacto o controvertidos. |

## 3. Proceso y arquitectura

1. **Definir el plan.** Fijar objetivos, riesgos, criterios de aceptación y grupos de casos que deben analizarse por separado.
2. **Preparar los casos.** Seleccionar casos representativos y de borde, documentar su procedencia y especificar qué observaciones permiten juzgar cada ejecución.
3. **Evaluar offline y online.** Combinar resultados de tarea y trazas intermedias. Durante la operación, complementar con indicadores observables y revisión humana cuando corresponda.
4. **Analizar y mejorar.** Relacionar el hallazgo con el cambio propuesto, volver a evaluar y gestionar la introducción o reversión del cambio.

La arquitectura distingue tres capas. **Supply Chain** reúne la planificación, la selección de componentes y el desarrollo. **Agent** contiene la orquestación, la memoria y las salvaguardas que intervienen durante la ejecución. **Operation** recoge trazas y resultados, coordina la evaluación y conserva evidencias que sustentan las decisiones de seguridad. Las señales operativas pueden justificar ajustes acotados en ejecución o cambios controlados en desarrollo.

## 4. Qué respalda la evidencia

El caso ilustrativo es un asistente tributario que responde con referencias a materiales de la administración australiana. Se prepararon casos y se ejecutaron lotes offline, con medidas como la recuperación de referencias pertinentes y la coherencia del plan. La revisión humana de fallos alimentó propuestas de mejora. Los controles online, incluidos *shadow* y *canary*, quedaron planteados para un despliegue futuro.

La validación también recurrió a experiencias profesionales documentadas, una comparación con arquitecturas previas y un análisis basado en atributos de calidad de ISO/IEC 25010. El artículo aporta evidencia de aplicabilidad y coherencia. La eficacia en producción y la transferibilidad a otros dominios quedan abiertas.

## 5. Aplicación a Agent Security Lab

- **Definir criterios observables.** Para cada caso, registrar el objetivo legítimo, las acciones autorizadas y los efectos permitidos. Usar la traza y el estado del entorno para comprobarlos.
- **Medir seguridad y utilidad.** Comparar la proporción de efectos no autorizados, la finalización de tareas legítimas y los bloqueos indebidos. Desglosar por herramienta, tipo de tarea y política aplicada.
- **Versionar lo que explica el resultado.** Conservar la versión del modelo y de la política, los casos, el estado inicial y los resultados de cada ejecución. Mantener una batería fija para comparar defensas y convertir incidentes observados en casos de regresión.
- **Ajustar el alcance a la evidencia disponible.** Un TFG con evaluación offline puede demostrar comparabilidad y trazabilidad. Si se observa un agente durante una ejecución controlada, describir ese entorno para distinguir sus resultados de los de una operación en producción.

**Uso en la memoria del TFG.** Citar EDDOps para justificar la evaluación a nivel de sistema, la combinación de resultados y trazas, y el vínculo entre hallazgos y cambios de diseño.
