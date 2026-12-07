# 09. Seguridad de la IA agéntica — Amenazas, defensas y evaluación

> Lectura crítica para el TFG — CarpacAI.

## Ficha bibliográfica

- **Título** *Agentic AI Security: Threats, Defenses, Evaluation, and Open Challenges*.
- **Autores** Anshuman Chhabra, Shrestha Datta, Shahriar Kabir Nahin y Prasant Mohapatra.
- **Publicación** *IEEE Access*, vol. 14, pp. 49455–49482, 2026. [DOI](https://doi.org/10.1109/ACCESS.2026.3675554)
- **Lectura recomendada** §III para el modelo de amenazas, §IV y tabla 1 para los controles, §V y tabla 2 para los benchmarks, §VI para las cuestiones abiertas.

## 1. Pregunta y aportación

El artículo revisa cómo cambian los riesgos de seguridad cuando un LLM puede planificar, usar herramientas, conservar memoria y coordinarse con otros agentes. La unidad de análisis es el **sistema agéntico**. Una salida del modelo puede convertirse en una acción con efectos sobre datos, recursos o servicios, y esos efectos pueden acumularse durante una tarea larga.

La revisión propone una taxonomía de amenazas, reúne controles técnicos y organizativos, y compara el alcance de distintos enfoques de evaluación. Su aportación es una síntesis del campo basada en trabajos previos. Los ejemplos y resultados cuantitativos citados proceden de estudios con condiciones propias.

## 2. Taxonomía de amenazas

| Familia en el artículo                       | Riesgo para el sistema                                                                                                                                               |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inyección de prompts y *jailbreaks*          | El agente confunde instrucciones autorizadas con contenido que recibe de un origen no confiable, o incumple una restricción que debía respetar.                      |
| Explotación autónoma y abuso de herramientas | La capacidad de actuar amplifica las consecuencias de una decisión errónea o una autorización demasiado amplia.                                                      |
| Amenazas multiagente y de protocolo          | La delegación y el intercambio de mensajes complican la identificación del origen, la atribución de acciones y la conservación de permisos.                          |
| Riesgos de interfaz y entorno                | Las interfaces web, los datos externos y los entornos físicos añaden entradas no confiables y posibles discrepancias entre lo que el agente percibe y lo que ocurre. |
| Gobernanza y autonomía                       | Las decisiones de largo recorrido dificultan la supervisión, la intervención humana y la asignación de responsabilidades.                                            |

Para el TFG importa especialmente distinguir **la fuente del contenido**, **la decisión del agente** y **el efecto de la herramienta**. Una respuesta textual aparentemente correcta puede coexistir con una acción no autorizada, y una acción propuesta puede quedar bloqueada antes de producir efectos.

## 3. Defensas y controles

- **Diseño resistente a inyección.** Mantener explícita la procedencia de las entradas y la autoridad de las instrucciones. Los filtros y el diseño de prompts pueden reducir la exposición.
- **Aplicación de políticas.** Comprobar la autorización en el punto donde se ejecuta una acción sensible y escalar a supervisión humana cuando lo requiera el riesgo.
- **Aislamiento y confinamiento de capacidades.** Limitar los recursos al alcance de las herramientas mediante mínimo privilegio y entornos aislados. Así se acota el impacto de una decisión incorrecta.
- **Detección y monitorización.** Observar decisiones, llamadas a herramientas y cambios de estado para identificar desvíos y reconstruir incidentes.
- **Gobernanza.** Integrar controles técnicos en un proceso de gestión del riesgo. El artículo sitúa aquí recursos como NIST AI RMF, OWASP y CSA MAESTRO.

La tabla 1 compara la cobertura de mecanismos de diseño seguro. Sirve para identificar qué responsabilidades cubre cada enfoque y qué controles deben combinarse en un sistema determinado.

## 4. Evaluación y límites de la evidencia

La revisión distingue **capacidad**, entendida como completar una tarea, y **seguridad**, entendida como respetar políticas y evitar consecuencias indebidas al completarla. La sección V recoge benchmarks de tareas web y evaluaciones específicas de agentes con herramientas, entre ellas **AgentDojo** y **ST-WebAgentBench**. La elección depende del entorno, del tipo de acciones observables y de cómo se decide el resultado.

- Un entorno reproducible ayuda a comparar configuraciones. Su valor externo depende de cuánto se parecen sus herramientas y efectos a los del entorno que se quiere representar.
- Las métricas de capacidad y seguridad deben leerse juntas. Un agente que bloquea sistemáticamente las acciones puede tener pocos efectos no autorizados y una utilidad muy baja.
- Los resultados de benchmarks distintos dependen de sus tareas, permisos, interfaces y criterios. Comparar porcentajes requiere comprobar primero que miden el mismo resultado.
- La agenda abierta incluye seguridad a largo plazo, coordinación multiagente, benchmarks más realistas, robustez adaptativa, entornos físicos e interfaces de supervisión humana.

## 5. Aplicación a CarpacAI

1. **Acotar el modelo de amenazas** a la inyección indirecta en agentes con herramientas. Documentar qué contenido tiene origen no confiable, cuáles son los recursos protegidos y quién autoriza cada operación.
2. **Comparar controles bajo las mismas condiciones.** Mantener fijos agente, casos y estado inicial al evaluar distintas configuraciones de aislamiento y autorización. Incluir tareas legítimas para estimar los bloqueos indebidos.
3. **Registrar el resultado en el punto de ejecución.** Distinguir entre acción propuesta, decisión de autorización y efecto observado. Esto permite atribuir una mejora al control aplicado y rastrear los fallos.
4. **Acotar las conclusiones** a las herramientas, permisos y entornos evaluados. En la memoria, indicar qué familias de amenazas aborda el experimento y cuáles quedan fuera de su alcance.

**Uso en la memoria del TFG.** Citar esta revisión para justificar el modelo de amenazas, la defensa en profundidad y la evaluación conjunta de utilidad y seguridad. [[08_EDDOps_evaluacion_continua_agentes|EDDOps]] complementa el marco con un proceso para versionar los casos e integrar la evidencia en el desarrollo.
