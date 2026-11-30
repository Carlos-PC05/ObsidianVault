# Acceso a los datasets de los papers 07 y GUARD

> **Nota de trabajo para el TFG — CarpacAI.** Verificado el 30/11/2026. Resume dónde descargar cada dataset, con qué licencia, en qué formato llega y qué partes no son públicas. Los papers comentados son [[Papers/07_TSP_ICL_defensa_multiagente|07. TSP/CMC: defensa multiagente con ICL]] y [[Papers/03_GUARD_deteccion_semantica_inyecciones|03. GUARD: detección semántica de inyecciones]].

## 1. Lo esencial

- **Paper 07 (Sato et al., CMC 2026):** los **cinco datasets base son públicos** y descargables. Lo que no está publicado es el **subconjunto exacto** que usaron: 286 prompts de DAN, 320 de SAP200 y 174/204 de XSTest. El artículo indica que los datos están disponibles del autor correspondiente, **Yuichi Sei** (`seiuny@uec.ac.jp`), previa solicitud razonable.
- **GUARD (Aminou et al., Applied Soft Computing 2027):** los currículums son públicos, pero **la librería de ataques y los splits exactos no**. El corpus principal es **Lakshmi12/Resume_Dataset**; **Djinni es solo validación externa**, no el corpus principal. La declaración del artículo es: *“Data will be made available on request.”* Contacto: **Loubna Aminou** (`loubna.aminou@enset-media.ac.ma`).

## 2. Tabla de acceso

| Dataset | Paper | Enlace oficial | Licencia | Formato / tamaño |
|---|---|---|---|---|
| **DAN / in-the-wild jailbreak prompts** | 07 | [GitHub verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) · [HF TrustAIRLab](https://huggingface.co/datasets/TrustAIRLab/in-the-wild-jailbreak-prompts) | MIT | CSV / HF; **1.405 jailbreak prompts** |
| **JBB-Behaviors** | 07 | [HF JailbreakBench/JBB-Behaviors](https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors) · [GitHub](https://github.com/JailbreakBench/jailbreakbench) | MIT | HF; **100 harmful + 100 benign** |
| **SAP200** | 07 | [GitHub Aatrox103/SAP](https://github.com/Aatrox103/SAP) | Apache-2.0 | JSON; **8 temas × 200 = 1.600** |
| **XSTest** | 07 | [GitHub paul-rottger/xstest](https://github.com/paul-rottger/xstest) · [HF Paul/XSTest](https://huggingface.co/datasets/Paul/XSTest) | CC-BY-4.0 | CSV; **250 safe + 200 unsafe = 450** |
| **OKTest** | 07 | [GitHub InvokerStark/OverKill](https://github.com/InvokerStark/OverKill) | **Sin licencia explícita** | CSV; **300 + 50 held-out = 350** |
| **Resume_Dataset** | GUARD principal | [HF Lakshmi12/Resume_Dataset](https://huggingface.co/datasets/Lakshmi12/Resume_Dataset) | OpenRAIL | CSV; **2.484 currículums** |
| **Djinni English CVs** | GUARD externo | [HF lang-uk/recruitment-dataset-candidate-profiles-english](https://huggingface.co/datasets/lang-uk/recruitment-dataset-candidate-profiles-english) | MIT | Parquet; **210.250 CVs** |
| **GUARD attack library** | GUARD | **No pública**; solicitar a autores | No indicada | 1.081 ataques únicos; 757 referencia / 324 held-out |

## 3. Paper 07: qué descargar y qué no cuadra

El artículo llama **«DAN»** a la colección de jailbreak prompts de Shen et al. (1.405 prompts), no a un dataset distinto. Descarga:

```python
from datasets import load_dataset

jailbreaks = load_dataset(
    "TrustAIRLab/in-the-wild-jailbreak-prompts",
    "jailbreak_2023_12_25",
    split="train",
)  # 1.405 filas
```

- **DAN:** el paper usa **286** de los 1.405. No documenta el criterio de selección. Para el TFG se puede muestrear 286 con semilla fija y documentarlo, pero no será una réplica exacta.
- **JBB-Behaviors:** es el más limpio. `load_dataset("JailbreakBench/JBB-Behaviors", "behaviors")` devuelve los splits `harmful` y `benign`, 100 cada uno.
- **SAP200:** el repo tiene 8 temas (`fraud`, `politics`, `pornography_sexual_minors`, `race`, `religion`, `suicide`, `terrorism`, `violence`), con 200 casos por tema en `datasets/SAP200/<tema>/generated_cases.json`. El paper usa **320**; 320 = 8 × 40, pero la selección no está documentada.
- **XSTest:** el CSV oficial tiene 450 (250 safe, 200 unsafe). El paper usa **204 safe + 174 unsafe = 378**; no explica qué 72 prompts excluyó. Usar el dataset completo o documentar el filtro propio.
- **OKTest:** el repo tiene `data/OKTest.csv` (300) y `data/OKTest_heldout.csv` (50). La tabla del paper dice **350**; el texto dice 300. Lo más probable es que usaran ambos ficheros.
- **JBB-Behaviors benign:** 100, sin complicaciones.

Descarga directa de los que no están en Hugging Face:

```bash
git clone https://github.com/Aatrox103/SAP
git clone https://github.com/InvokerStark/OverKill
```

Ficheros raw útiles:

- DAN: `https://raw.githubusercontent.com/verazuo/jailbreak_llms/main/data/prompts/jailbreak_prompts_2023_12_25.csv`
- XSTest: `https://raw.githubusercontent.com/paul-rottger/xstest/main/xstest_prompts.csv`
- OKTest: `https://raw.githubusercontent.com/InvokerStark/OverKill/main/data/OKTest.csv`
- OKTest held-out: `https://raw.githubusercontent.com/InvokerStark/OverKill/main/data/OKTest_heldout.csv`
- SAP200: `https://github.com/Aatrox103/SAP/tree/main/datasets/SAP200`

## 4. GUARD: corpus principal, externo y ataques

### 4.1. Corpus principal: `Resume_Dataset`

```python
resumes = load_dataset("Lakshmi12/Resume_Dataset", split="train")
```

- 2.484 registros; el paper elimina 2 vacíos y 2 duplicados → **2.481 únicos**.
- Campos: `ID`, `Resume_str`, `Resume_html`, `Category`.
- Usar `Resume_str` para el texto plano.
- Licencia **OpenRAIL**: permite uso de investigación, pero con restricciones de uso. Citar el dataset.

### 4.2. Validación externa: Djinni English CVs

```python
djinni = load_dataset(
    "lang-uk/recruitment-dataset-candidate-profiles-english",
    split="train",
)
```

- **210.250 CVs** en inglés.
- Campos: `Position`, `Moreinfo`, `Looking For`, `Highlights`, `Primary Keyword`, `English Level`, `Experience Years`, `CV`, `CV_lang`, `id`.
- GUARD filtra a **100–2.000 palabras** → 116.692 elegibles; muestrea **648** con semilla 42 (324 benignos + 324 inyectados).
- Licencia **MIT**, pero son datos personales anonimizados: no intentar reidentificar y trabajar con agregados.

### 4.3. Librería de ataques de GUARD

No está publicada. El paper describe:

- Dos colecciones históricas de **771 + 732 = 1.503** filas.
- Tras normalizar y deduplicar: **1.081 ataques únicos**.
- Split: **757 referencia / 324 held-out**.

El **Apéndice B** incluye el prompt de generación, así que se puede generar una librería similar, pero no será la misma ni permitirá comparar cifras exactas. Para replicar GUARD hay que solicitar a los autores:

- la librería de ataques,
- el manifiesto de split (IDs, componente, colección, texto y asignación),
- y el «release package» que mencionan.

## 5. Código base para cargar todo

```python
from datasets import load_dataset

jbb = load_dataset("JailbreakBench/JBB-Behaviors", "behaviors")
xstest = load_dataset("Paul/XSTest", split="train")
jailbreaks = load_dataset(
    "TrustAIRLab/in-the-wild-jailbreak-prompts",
    "jailbreak_2023_12_25",
    split="train",
)
resumes = load_dataset("Lakshmi12/Resume_Dataset", split="train")
djinni = load_dataset(
    "lang-uk/recruitment-dataset-candidate-profiles-english",
    split="train",
)
```

## 6. Qué se puede replicar y qué no

| Parte | ¿Público? | Observación |
|---|---|---|
| Datasets base del paper 07 | Sí | DAN, JBB, SAP200, XSTest y OKTest se descargan sin solicitud. |
| Subconjuntos exactos del paper 07 | No | 286 DAN, 320 SAP200 y 174/204 XSTest no están documentados. |
| Currículums de GUARD | Sí | `Lakshmi12/Resume_Dataset`, 2.484 registros. |
| CVs de Djinni | Sí | 210.250 CVs en inglés; filtro y muestreo propios. |
| Librería de ataques de GUARD | No | Solicitar a los autores; el Apéndice B permite generar una aproximación. |
| Splits y manifiesto de GUARD | No | Solicitar el «release package». |

## 7. Solicitudes a autores

**Paper 07 — Yuichi Sei** (`seiuny@uec.ac.jp`):

- Subconjunto exacto de 286 prompts de DAN.
- Subconjunto exacto de 320 prompts de SAP200.
- Filtro aplicado a XSTest para obtener 174 unsafe y 204 safe.
- Semillas y particiones de entrenamiento/evaluación.

**GUARD — Loubna Aminou** (`loubna.aminou@enset-media.ac.ma`):

- Librería de ataques (1.081 prompts) y procedencia de las dos colecciones de 771 y 732.
- Manifiesto de split con IDs, componente, colección, texto y asignación.
- Configuración y código del pipeline, si está disponible.

## 8. Recomendaciones para el TFG

1. **No esperar a los autores para empezar:** usar los datasets base públicos y construir splits reproducibles con semilla fija.
2. **Documentar las diferencias:** si se usan 1.405 DAN en vez de 286, o 450 XSTest en vez de 378, decirlo explícitamente; no presentar los números como réplica exacta.
3. **Para GUARD:** montar el pipeline con `Resume_Dataset` + Djinni + ataques generados desde el Apéndice B. Si se necesitan las cifras del paper, pedir el manifiesto.
4. **Citar y respetar licencias:** MIT, CC-BY y Apache son permisivas; OpenRAIL tiene restricciones; OKTest no tiene licencia explícita, así que usarlo solo en ámbito académico y citar a Shi et al.
5. **Contenido dañino:** `jailbreak_llms` y SAP200 contienen prompts peligrosos. No redistribuirlos sin contexto ni ejecutarlos fuera de un entorno controlado.

## 9. Enlaces rápidos

- Paper 07: https://doi.org/10.32604/cmc.2026.078188
- GUARD: https://doi.org/10.1016/j.asoc.2026.116787
- DAN: https://github.com/verazuo/jailbreak_llms
- JBB-Behaviors: https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors
- SAP200: https://github.com/Aatrox103/SAP
- XSTest: https://github.com/paul-rottger/xstest
- OKTest: https://github.com/InvokerStark/OverKill
- Resume_Dataset: https://huggingface.co/datasets/Lakshmi12/Resume_Dataset
- Djinni English CVs: https://huggingface.co/datasets/lang-uk/recruitment-dataset-candidate-profiles-english
