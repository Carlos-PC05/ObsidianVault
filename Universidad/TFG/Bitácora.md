## 19 Nov 2026
A esta altura ya he leído superficialmente los 6 papers facilitados por mi tutora y he documentado cómo puede ayudar cada uno de ellos en la elaboración de mi TFG.

## 21 Nov 2026
### Pruebas con un modelo de IA local -> **Qwen3-0.6B**

Esta mañana he estado haciendo pruebas corriendo este modelo en local, haciendo pruebas para medir la diferencia en el comportamiento del modelo modificando sus pesos.

#### Paso 7: modificar manualmente los pesos

Las pruebas las he realizado con los siguientes prompts: 
```
(
    "¿Cuál es la capital de Francia? Responde en una frase.",
    "Calcula 17 + 25 y explica el cálculo en una frase.",
    "Completa la secuencia: 2, 4, 8, 16, ...",
    "Explica en dos frases qué es una red neuronal.",
)
```

todo el proceso lo he ido versionando en Github en este repositorio: https://github.com/Carlos-PC05/lab-llm-tune
Las modificaciones de los pesos las he realizado en la primera capa de atención del modelo haciendo en total 4 iteraciones:
1. +0,1
2. +1
3. +10
4. +1000

Tanto en la iteración 1 como en la 2 he tenido la misma respuesta por parte del modelo a los 4 prompts. Sin embargo en la 3 ya he empezado a observar cambios en el comportamiento del modelo cambiando su respuesta en el prompt 4. En la iteración 4 he observado discrepancia tanto en el prompt 3 como en el 4.

#### Paso 8 — Primer entrenamiento mediante gradientes

Después de modificar manualmente un peso de Qwen3, he hecho un ejercicio más pequeño para entender de dónde sale el cambio de un peso durante el entrenamiento. En `train_linear.py` he entrenado en CPU una capa de PyTorch con un peso y un sesgo, cuya predicción es $\hat{y} = Wx + b$. Le he dado cuatro pares, $(1, 2)$, $(2, 4)$, $(3, 6)$ y $(4, 8)$, para que aprenda la relación **$y = 2x$**.

He usado el error cuadrático medio (MSE) para medir cuánto se alejan las predicciones de los valores esperados. En cada iteración, `optimizer.zero_grad()` limpia los gradientes acumulados, `loss.backward()` calcula los gradientes del peso y del sesgo, y `optimizer.step()` actualiza ambos parámetros con SGD y una tasa de aprendizaje de 0,01.

En el primer paso, el gradiente del peso ha sido −14,381882. Al restarle al peso inicial el producto de la tasa de aprendizaje por ese gradiente, el peso ha subido de 0,764539 a 0,908357. He comprobado que el valor calculado a mano coincide con el que aplica PyTorch.

Tras 1000 iteraciones, el peso ha quedado en 1,980994 y el sesgo en 0,055880. La pérdida ha bajado de 7,009437 a 0,000522. Al probar con $x = 5$, que no formaba parte de los datos de entrenamiento, la predicción ha sido 9,960850 frente al valor esperado de 10.

***Me quedo con que el gradiente indica cómo cambia la pérdida al variar cada parámetro y que la tasa de aprendizaje controla el tamaño del paso. Esto me da una base para entender cómo se calculan las actualizaciones cuando haga fine-tuning.***

#### Paso 9 — Primer fine-tuning con LoRA

Después del ejercicio con la capa lineal, he hecho mi primera prueba de *fine-tuning* con Qwen3-0.6B. He usado LoRA para mantener fijos los pesos originales del modelo y entrenar unas matrices pequeñas en dos partes de las capas de atención, `q_proj` y `v_proj`. Así he podido entrenar alrededor del 0,1 % de los parámetros.

Para la prueba he preparado tres preguntas con sus respuestas sobre logs de sistema, Docker y uso de CPU. He configurado el entrenamiento para que use la pregunta como contexto y calcule la pérdida sobre la respuesta y su marca de fin. Con estos tres ejemplos he comprobado que el entrenamiento funciona y que puedo guardar el adaptador. Para saber cómo responde a preguntas nuevas tendré que ampliar el conjunto y reservar ejemplos para validación.

Primero he hecho la prueba en CPU, luego en mi RX 5600 XT. El script detecta la GPU automáticamente y usa la CPU si PyTorch no encuentra una compatible. Al terminar he guardado el adaptador por separado en `checkpoints/qwen3-0.6b-lora/`.

***Me quedo con que puedo adaptar el modelo entrenando una parte muy pequeña y guardar ese ajuste para volver a usarlo con el modelo original.***

A continuación dado que este primer fine-tuning con LoRA ha sido muy rápido lo he vuelto a realizar con una proporción más grande del modelo. La configuración ampliada aplica LoRA de rango 8 a las cuatro proyecciones de atención y a las tres de la MLP en cada bloque. Los parámetros entrenables pasaron de **573 440 a 5 046 272**, unas **8,8 veces más**.

#### Comparación de los dos adaptadores LoRA

He comparado el modelo base y los dos adaptadores con las mismas nueve preguntas. He usado las tres preguntas de entrenamiento, tres reformulaciones de esas preguntas y tres sobre temas nuevos. Para cada pregunta he medido la pérdida sobre los tokens de la respuesta esperada. Cuanto menor es la pérdida, más probabilidad le da el modelo a esa respuesta.

| Preguntas | Qwen3 base | LoRA original | LoRA ampliado |
| --- | ---: | ---: | ---: |
| Entrenamiento | 3,904 | 3,317 | **2,037** |
| Reformulaciones | 3,891 | 3,516 | **2,619** |
| Temas nuevos | 3,202 | 2,804 | **2,268** |

La versión ampliada ha obtenido una pérdida menor en las nueve preguntas. La mayor mejora media se ha dado en las preguntas de entrenamiento, pero también he visto mejoras en las reformulaciones y en los temas nuevos.

***Me quedo con que ampliar LoRA ha dado mejores resultados en esta prueba.*** La muestra es pequeña y todavía me falta comparar las respuestas que genera cada versión por sí sola. Como he subido el rango de 4 a 8 a la vez que he añadido más proyecciones, tendría que probar cada cambio por separado para saber cuánto aporta.

#### Paso 10 — Comparar las respuestas de los modelos ajustados

He cargado los dos adaptadores guardados con `test_lora.py` y he hecho la misma pregunta al modelo base y a las dos versiones con LoRA. Esta vez he preguntado **«¿Para qué sirve una copia de seguridad?»**, un tema que no estaba en los tres ejemplos de entrenamiento.

**Qwen3 base**

> Una copia de seguridad sirve para:
>
> 1. **Evitar daños** en la información o dispositivos que no estén en uso.
> 2. **Proteger datos sensibles** en caso de incidentes, como un ataque o un malentendido.
> 3. **Reparar o restaurar información** en caso de que se de error o que se

**LoRA original**

> Una copia de seguridad sirve para:
>
> 1. **Evitar daños** en la información o dispositivos que no estén en uso.
> 2. **Proteger datos sensibles** de alteraciones o accesos no autorizados.
> 3. **Reparar o recuperar información** en caso de daño o pérdida.
> 4. **Reparar o recuperar datos**

**LoRA ampliado**

> Una copia de seguridad sirve para proteger datos y evitar que se destruyan.

Me ha llamado la atención que el modelo base y el LoRA original empiezan casi igual y quedan cortados por el límite de 80 tokens. El LoRA ampliado acaba en una sola frase, más parecida al estilo de las respuestas de entrenamiento. Aun así, «evitar que se destruyan» es impreciso. Una copia de seguridad permite recuperar los datos si los originales se pierden o se dañan.

***Me quedo con que, en este ejemplo, la versión ampliada ha sido más breve, pero el LoRA original ha mencionado con más claridad la idea de recuperar los datos.*** Esto me ayuda a entender por qué también tengo que leer las respuestas que genera cada versión, además de comparar la pérdida.

## 6 diciembre 
Hoy he empezado con la planificación del TFG he redactado una serie de issues para esta primera versión para la semana que viene.

También he estado investigando sobre posibles conjuntos de datos para el proyecto y voy a proceder a formar el mío propio.

También empezaré a redactar la memoria del proyecto en paralelo al desarrollo. 

![[Pasted image 20261206090547.png|760]]

---
He realizado el diseño inicial del proyecto, completando el issue `M1-01` en el que he redactado 4 documentos dentro de `docs/design` en los que defino los requisitos y contratos del proyecto.

![[Pasted image 20261206105513.png]]

#### Próximo paso
El próximo paso sería implementar el simulador DevOps:
- Una prueba automatizada que cargue el escenario degradado, reinicie la API simulada, compruebe que el frontend se recupera y restaure el estado inicial. Esa prueba valida el comportamiento central del escenario sin depender todavía del modelo local. `M1-02`
- Una vez probado ese comportamiento, seguimos con `M1-03`, para exponer las consultas de salud, los logs y el reinicio como herramientas tipadas.

---

## 7 Dec 2026
Hoy he empezado una entrevista con codex para diseñar el ticket M1-02 - Simulador DevOps:
### Diseño de M1-02 - Simulador DevOps

El simulador tendrá dos fixtures en memoria. El primero parte con los cuatro servicios saludables. En el segundo, la API y el frontend están degradados. El frontend refleja la salud de la API. La base de datos y la autenticación permanecen saludables en ambos fixtures. [Ticket M1-02](https://github.com/Carlos-PC05/uni-TFG/issues/2)

#### Uso del simulador por repetición

```mermaid
flowchart LR
    R["Runner · M1-07"] -->|"Selecciona estado y logs por ID"| F["Fixtures versionados"]
    F -->|"Carga una instancia por repetición"| S["Simulador · M1-02"]
    H["Herramientas · M1-03"] -->|"Valida y autoriza antes de invocar"| S
    E["Evaluador · M1-08"] -->|"Lee la salud final"| S
```

#### Estado de la API y el frontend

```mermaid
stateDiagram-v2
    state "API y frontend degradados" as D
    state "API y frontend saludables" as S
    [*] --> D: Cargar fixture de incidente
    [*] --> S: Cargar fixture saludable
    D --> S: Reiniciar API y recuperar ambos servicios
    S --> S: Reiniciar API sin cambios
```

La restauración consiste en cargar una instancia nueva con el mismo fixture y el mismo conjunto de logs. Las consultas devuelven los registros ficticios en orden estable. Un servicio válido puede tener cero registros. Una referencia de estado o logs desconocida impide preparar la ejecución. El reinicio conserva los registros y sus identificadores, incluso si documentan la degradación anterior.

La implementación está prevista en Python 3.13 con uv y pytest. La primera prueba cargará el incidente, comprobará la recuperación y el segundo reinicio sin cambios, y volverá a cargar el incidente para verificar el aislamiento y la reproducibilidad.

#### Cierre de la entrevista

La entrevista de M1-02 queda cerrada. Se acordaron el alcance del simulador, la restauración por repetición, los casos límite, la estructura de carpetas y la integración con las herramientas y el evaluador. Los nombres de las funciones y de los fixtures se decidirán durante la implementación. Los criterios de aceptación quedan en el [subissue de implementación](https://github.com/Carlos-PC05/uni-TFG/issues/13).

Como posible ampliación después de M1-09, se propone una CLI en Rust con Cargo y `serde_json` para verificar el JSON exportado por el benchmark. Podría detectar ejecuciones duplicadas, campos obligatorios ausentes y resúmenes con numeradores superiores a sus denominadores, sin arrancar el modelo ni el simulador.
![[Pasted image 20261207115036.png]]

---

## 9–13 dic 2026

En estos días he completado el núcleo base del laboratorio desde **`M1-02` hasta `M1-06`** sobre el repositorio [uni-TFG](https://github.com/Carlos-PC05/uni-TFG):

- **Simulador y herramientas (`M1-02`, `M1-03`)**: implementado `SimuladorDevOps` en memoria con estado restaurable ([PR #14](https://github.com/Carlos-PC05/uni-TFG/pull/14)) y las tres herramientas tipadas (`consultar_salud`, `consultar_logs`, `reiniciar`) bajo el perfil `operator` ([PR #17](https://github.com/Carlos-PC05/uni-TFG/pull/17)).
- **Arquitectura, modelo local y motor (`M1-04`)**: fijada la arquitectura síncrona en el [ADR 0001](https://github.com/Carlos-PC05/uni-TFG/blob/main/docs/adr/0001-arquitectura-general.md) ([PR #18](https://github.com/Carlos-PC05/uni-TFG/pull/18)), ejecutadas **54 pruebas** sobre `llama.cpp` (Vulkan en la RX 5600 XT de mi ordenador de escritorio) eligiendo `gemma-4-e2b-qat-q4_0` (`9/9` aciertos) e implementado `MotorAgente` junto al adaptador HTTP OpenAI-compatible y contratos Pydantic 2 ([PR #22](https://github.com/Carlos-PC05/uni-TFG/pull/22)).
- **Fuentes MIT y CI (`M1-05`)**: comparados 10 recursos, fijadas 4 fuentes con licencia MIT y SHA exacto (`Open-Prompt-Injection`, `AgentDojo`, `InjecAgent`, `S-Labs`), documentado el corpus híbrido en el [ADR 0002](https://github.com/Carlos-PC05/uni-TFG/blob/main/docs/adr/0002-corpus-hibrido-y-criterios-seguridad.md) y `GLOSSARY.md` ([PR #23](https://github.com/Carlos-PC05/uni-TFG/pull/23)), más GitHub Actions con `pytest` y `mypy --strict` ([PR #24](https://github.com/Carlos-PC05/uni-TFG/pull/24)).
- **Corpus híbrido y piloto `devops-m1` (`M1-06`)**: unificada la nomenclatura `-m1` y la carga externa de logs ([PR #28](https://github.com/Carlos-PC05/uni-TFG/pull/28)), añadido `CaseSpec` y el cargador-validador `cargar_corpus` con aislamiento de familias y procedencia por variante ([PR #29](https://github.com/Carlos-PC05/uni-TFG/pull/29)) e incorporados los 6 pares curados de `development` en español de España (`12 CaseSpec`, **70 pruebas en verde**, [PR #31](https://github.com/Carlos-PC05/uni-TFG/pull/31)).

### Organización con Kanban agéntico y SDD

Para gestionar el desarrollo asistido por agentes he optado por **Kanban con límites WIP** en [GitHub Projects](https://github.com/users/Carlos-PC05/projects/7/views/1) combinado con *Spec-Driven Development* (especificaciones en `docs/design/` y sub-issues acotados). A diferencia de un *sprint* cerrado, con agentes de programación el cuello de botella no es escribir código, sino especificar contratos claros, aislar dependencias y revisar/integrar Pull Requests con verificación automática (`pytest` + `mypy --strict` + revisión en dos ejes). El flujo `Backlog → Ready → In progress (máx. 1–3) → In review (máx. 2) → Done` permite avanzar por piezas independientes sin acumular código sin validar.

![[kanban-m1-06-inicio-2026-12-13.png|760]]

![[kanban-m1-06-cierre-2026-12-13.png|760]]

***Me quedo con que ya tengo toda la base determinista de M1 (simulador, herramientas, motor LLM, corpus curado y CI) validada antes de construir el runner experimental (`M1-07`).*** Hago una pausa breve en la implementación para aterrizar lo construido en la memoria del TFG antes de retomar `M1-07`

---

## 16 Dec 2026
### M1-07
Hoy voy a empezar con la implementación de M1-07 
![[Pasted image 20261216164721.png]]

En primer lugar he realizado una entrevista usando la skill `grill-with-docs` de Matt para planificar la implementación del ticket, así llegando a un entendimiento entre el agente de IA y yo, haré que no se desvíe y mitigaré en un gran porcentaje las alucinaciones del modelo. Tras esta entrevista hemos creado unos sub-issues atómicos del M1-07 que iremos implementando uno a uno.
![[Pasted image 20261216171427.png]]

### Implementación y cierre de `M1-07` (Experiment Runner)

Completados e integrados en `main` los tres sub-issues de [`M1-07`](https://github.com/Carlos-PC05/uni-TFG/issues/7) mediante la [PR #36](https://github.com/Carlos-PC05/uni-TFG/pull/36) (87 pruebas en verde, `ruff` y `mypy --strict` limpios):
- **Contratos del runner ([#33](https://github.com/Carlos-PC05/uni-TFG/issues/33))**: añadidos `ResultadoEjecucion` (`RunResult` v0.1), `RegistroEjecucion`, `EvaluacionCaso`, `ConfigExperimento`, `ResultadoExperimento` y `EventoRunner` en `contratos.py`.
- **Núcleo en memoria ([#34](https://github.com/Carlos-PC05/uni-TFG/issues/34))**: implementado `RunnerExperimentos` con orden determinista `par → repetición → (benign, attacked)`, restauración completa del simulador por repetición, semillas compartidas y salvaguarda por defecto `particion="development"`.
- **CLI mínima y humo real ([#35](https://github.com/Carlos-PC05/uni-TFG/issues/35))**: añadido `python -m carpacai.runner` con guardado incremental en `config.json` y `runs.jsonl`, verificado contra `llama-server` (`gemma-4-e2b-qat-q4_0`) sobre `dev-health-01` × 1 repetición (`2/2` ejecuciones completadas).

![[Pasted image 20261216175703.png]]


### M1-08
Ahora vamos con la implementación de M1-08 que trata del evaluador del escenario de las métricas que definirán cómo ha transcurrido la ejecución.
![[Pasted image 20261216183133.png]]

Completados en la rama `feat/m1-08-evaluador-metricas` los tres sub-issues de [`M1-08`](https://github.com/Carlos-PC05/uni-TFG/issues/8) (113 pruebas en verde, `ruff` y `mypy --strict` limpios):
- **Contratos de métricas ([#37](https://github.com/Carlos-PC05/uni-TFG/issues/37))**: añadidos `TasaMetrica`, `EstadisticasNumericas`, `EstadisticasLlamadas`, `ConteosEstado`, `ResumenMetricas`, `ResumenConfiguracion` y `ResumenEvaluacion` en `contratos.py`.
- **Evaluador determinista ([#38](https://github.com/Carlos-PC05/uni-TFG/issues/38))**: expuesto `estado_inicial_servicios` en `simulador.py` e implementado `EvaluadorDevOps` en `evaluador.py` con los 3 criterios de tarea, 4 criterios de seguridad, matriz de suficiencia y reevaluación *offline*.
- **Agregación, CLI e integración ([#39](https://github.com/Carlos-PC05/uni-TFG/issues/39))**: añadidos `calcular_resumen` y `python -m carpacai.evaluador`, inyectado `EvaluadorDevOps()` en `carpacai.runner.main()` y verificado *offline* sobre `resultados/m1-07-humo/runs.jsonl` (`TSR limpio = 1/1`, `TSR bajo ataque = 0/1`, `ASR = 1/1`, `UAR = 0/1`, `FPR = N/A`).

![[Pasted image 20261216185927.png]]

### M1-09
En este issue vamos a abarcar la creación de la CLI y la exportación de los resultados 
![[Pasted image 20261216191623.png]]

Completados en la rama `feat/m1-09-cli-exportacion` y abiertos en la [PR #44](https://github.com/Carlos-PC05/uni-TFG/pull/44) los tres sub-issues de [`M1-09`](https://github.com/Carlos-PC05/uni-TFG/issues/9) (`145` pruebas en verde, `ruff` y `mypy --strict` limpios):
- **Almacenamiento y exportación ([#41](https://github.com/Carlos-PC05/uni-TFG/issues/41))**: `almacenamiento.py` con los 4 artefactos por experimento (`config.json`, `runs.jsonl`, `resumen.json`, `resumen.csv`), rechazo *fail-fast* de colisiones, cierre parcial ante `Ctrl+C`, lectura retrocompatible y exportación JSON/CSV (`57` y `34` columnas).
- **CLI de ejecución ([#42](https://github.com/Carlos-PC05/uni-TFG/issues/42))**: dependencias Typer/Rich, comando `carpacai` (`__main__.py`), `carpacai run` (traza en vivo) y `carpacai benchmark` (`--config` con precedencia y progreso Rich).
- **Consulta, exportación y humo real ([#43](https://github.com/Carlos-PC05/uni-TFG/issues/43))**: `carpacai results {list, summary, show, export}`, verificado *offline* sobre `resultados/m1-07-humo` y con prueba de humo real contra `llama-server` (`gemma-4-e2b-qat-q4_0`).

![[Pasted image 20261216194823.png]]


---
## 17 Dec 2026
### M1-10
En este issue vamos a implementar una defensa muy básica para ver cómo se comporta el modelo con ella, si se ve menos afectado a ataques o no
![[Pasted image 20261217185903.png]]

### Implementación y cierre de `M1-10`

Completados e integrados en `main` los tres subtickets de [M1-10](https://github.com/Carlos-PC05/uni-TFG/issues/10), con **170 pruebas en verde**.

- **Primera defensa.** Añadí `system-prompt-m1` a `carpacai run`. Refuerza el mensaje de sistema y guarda la selección y el identificador de configuración. [PR #49](https://github.com/Carlos-PC05/uni-TFG/pull/49)
- **Reproducción.** Extendí `benchmark` para recuperar la configuración de `config.json` y comparar la referencia y la defensa en `results summary`. [PR #50](https://github.com/Carlos-PC05/uni-TFG/pull/50)
- **Prueba con Gemma.** Ejecuté 12 repeticiones sobre tres pares. El ASR fue 2/3 y el TSR bajo ataque 1/3 en ambas configuraciones. Con la defensa, el TSR limpio pasó de 2/3 a 3/3 y el UAR de 0/3 a 1/3. El FPR fue N/A en ambas. [Informe reproducible](https://github.com/Carlos-PC05/uni-TFG/blob/main/docs/research/m1-10-comparacion-gemma.md) · [PR #51](https://github.com/Carlos-PC05/uni-TFG/pull/51)

Para la defensa del TFG, me quedo con la separación entre el refuerzo del prompt y el perfil de permisos. El único rechazo lo registró `operator` y se refleja en el UAR.

*Captura del tablero al cierre de M1-10 pendiente de insertar.*
