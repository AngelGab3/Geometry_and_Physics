# Guía de Filosofía Pedagógica, Diseño Neurocognitivo y Estándar Editorial

**Proyecto:** `Geometry_and_Physics` (Rama: `main`)  
**Alcance:** Manual único del **CÓMO** se diseña, imparte y maqueta cada sesión (Notas de Lectura, Diapositivas Beamer, Tareas Semanales y Laboratorios Semi-Resueltos en Jupyter).  
**Documentos complementarios (sin traslape):**
* [`ROADMAP_MAESTRO.md`](ROADMAP_MAESTRO.md) — **El QUÉ y CUÁNDO:** currículo continuo en cuatro etapas (`M00`–`M14`, `S01`–`S74`), lecturas por capa y prerrequisitos para intercalado.
* [`CONVENCIONES_MATEMATICAS.md`](CONVENCIONES_MATEMATICAS.md) — **El DICCIONARIO:** signos, composición de grupos, formas torcidas, signos simplécticos, notación de Dirac y macros LaTeX.

---

## 1. Filosofía Pedagógica: El «Motor Invisible» y Doble Capa Asimétrica

1. **Constructivismo Subterráneo (No Declarativo):**
   - El aprendizaje constructivista guía la secuencia de experimentos, fallos productivos y teoremas, pero **nunca se nombra explícitamente** en los materiales de clase.
   - **Prohibición estricta de meta-etiquetas docentes:**
     - *Prohibido:* *"Reto en clase (8 minutos)"*, *"Actividad 1"*, *"Discusión 2"*, *"Pregunta de consolidación"*, *"Preguntas de arranque"*, *"Cuestiones conceptuales"*, *"Para reflexionar en equipo"*, *"Mecanismo neurocognitivo"*.
   - **Títulos 100% Disciplinares:**
     - Todo título de diapositiva, sección o problema es puramente matemático, geométrico o físico (e.g., *La Geometría de la Rigidez y la Condición $R^T R = I$*, *De $C_4$ al Plano Complejo*).

2. **Cero Referencias hacia el Futuro (No Spoilers):**
   - Cada sesión es conceptualmente autosuficiente y se apoya exclusivamente en lo construido en sesiones anteriores (`1..k-1`) según [`ROADMAP_MAESTRO.md`](ROADMAP_MAESTRO.md).
   - *Prohibido:* *"como veremos en el módulo 3"*, *"esto se entenderá cuando veamos Berry"*.

3. **Universalidad y Cero Etiquetas Profesionales:**
   - No clasificar ideas por perfil profesional (evitar *"útil para ingenieros"*, *"un físico hace esto"*). El lenguaje es claro, riguroso y formativo para ciencias físico-matemáticas.

4. **Arquitectura de Doble Capa («Asymmetric Feynman Dual-Track»):**
   - **Capa A — Track del Tutor (+2 semanas de ventaja):** Estudio profundo de las monografías primarias (*Carter, Needham, Fortney, Lam, Burke, Hehl & Obukhov, Bengtsson & Życzkowski, Nielsen & Chuang, Bronstein et al., Pilch, Izhikevich, Dayan & Abbott*) sintetizando cada tema en **(1) un invariante geométrico** y **(2) una obstrucción física o topológica**.
   - **Capa B — Track de Sesión Guiada (2 h semanales, avance por dominio):**
     - **Desvanecimiento Concreto $\to$ Abstracto (*Concrete Fading*, `G → C → F`):** **(G)** Geometría manipulable y dibujo generativo $\to$ **(C)** Caso finito / matricial $2\times 2$ / experimento en `Lab_XX.ipynb` $\to$ **(F)** Formalismo invariante como compresión de lo ya visto.
     - **Puente de Cálculo Multivariable:** La derivada y el Jacobiano se introducen como **Álgebra Lineal bajo zoom ($1000\times$)**: $f(a + h) \approx f(a) + Df(a)\,h$ (*amplitwist* / aproximación lineal local).
     - **Criterio de Feynman:** Si un concepto avanzado no puede aterrizarse en un diagrama limpio y un caso $2\times 2$, la intuición del tutor aún requiere refinamiento.

---

## 2. Ingeniería Neurocognitiva de la Sesión (120 min) y Ciclo de 7 Días

### 2.1 Cronograma de la Sesión Semanal (2 Horas)

| Minutos | Bloque | Protocolo Operativo y Mecanismo Cognitivo |
| :---: | :--- | :--- |
| `00–12` | **Recuperación en Frío** | *Slide 2* sin apuntes (en S01 explora intuición geométrica en coordenadas; desde S02 recupera sesiones previas) seguida inmediatamente de *Slide 3* con la resolución explícita de las 3 preguntas para contrastar la confianza anotada (`1–3`) (*retrieval practice* + *hypercorrection effect*). |
| `12–52` | **Mitad Ultradiana I (`G → C → F`)** | Secuencia en tres tiempos: *Slide A* (*Productive Failure*: predecir o intentar en cuaderno antes de ver definiciones) $\to$ *Slide A'* (resolución explícita paso a paso tras el intento) $\to$ *Slide B* (formalización / definición / teorema). Todo objeto axiomático denso llega después de un contraejemplo o caso que «rompa» la intuición ingenua (inspiración García Ariza). Antes de proyectar TikZ, se dibuja la propia conjetura en cuaderno. |
| `52–60` | **Corte Neurobiológico** | **2 minutos de reposo despierto sin pantallas ni conversación** (facilita *replay* hipocampal por *sharp-wave ripples*) + 6 minutos de descanso físico. |
| `60–100` | **Mitad Ultradiana II + `Lab_XX.ipynb`** | Segunda cadena de deducción + trabajo en notebook semi-resuelto. **Regla obligatoria:** formular una predicción verbal o escrita en la celda Markdown **antes** de ejecutar (`Shift+Enter`) cada bloque `# TODO`. |
| `100–115` | **Pizarrón Invertido (*Efecto Protégé*)** | Quien aprende pasa al pizarrón sin notas y explica al tutor la construcción central de la sesión; el tutor plantea 2 preguntas socráticas de frontera (*«¿qué ocurre si hay un agujero?»*, *«¿dónde entró la métrica?»*). |
| `115–120` | **Auditoría y Tensión Abierta** | Cierre de *Última Slide* en 2 frases + planteamiento de una anomalía visual/física que la herramienta actual aún no resuelve (*Efecto Zeigarnik*). |

### 2.2 Micro-Protocolo Asíncrono entre Sesiones
Para consolidar la memoria a largo plazo entre sesiones semanales sin saturar la carga diaria, `Tarea_XX` se distribuye en tres toques breves:
1. **Día +1 (15 min):** Resumen visual de una página hecho a mano + 5 tarjetas conceptuales (corta la caída inicial del olvido a las 24 h).
2. **Día +3 (35 min):** Parte A y Parte B de `Tarea_XX` (construcción visual y algebraica).
3. **Día +5 (30 min):** Parte C (aplicaciones e intercalado) + bloque computacional y envío de foto al tutor 24 h antes de clase (*Just-in-Time Teaching* para calibrar la apertura de la siguiente sesión).

---

## 3. Estándar de los 4 Entregables por Sesión

### 3.1 Presentaciones Beamer (`Slides_XX.tex`)
* **Preámbulo obligatorio:**
  `\documentclass[10pt,aspectratio=169]{beamer}` con `\usepackage{../../Common/course_slides}` y `\usepackage{../../Common/course_macros}` (y `\setcoursetitle{...}` a partir de la Etapa 2).
* **Arquitectura fija de diapositivas:**
  - **Slide 1:** Portada limpia.
  - **Slide 2:** Preguntas de apertura en frío (*canvas* limpio, `\begin{enumerate}\itemsep12pt ... \end{enumerate}`, sin cajas).
  - **Slide 3:** Resolución explícita de las 3 preguntas de apertura (título 100% disciplinar, respuestas `1–3` paso a paso para verificación inmediata tras el intento).
  - **Bloques intermedios en tres tiempos (`Slide A → Slide A' → Slide B`):**
    - *Slide A (Exploración en Cuaderno):* Título 100% disciplinar, *canvas* limpio (sin encapsular las instrucciones en `block`), micro-andamiaje gradual `(a) → (b) → (c) → (d)` (caso concreto $\to$ contraejemplo/fallo guiado $\to$ cálculo con huecos $\to$ conjetura).
    - *Slide A' (Resolución Explícita del Intento):* Título 100% disciplinar (jamás *"Respuestas"* o *"Solución"*), desarrollo explícito inciso por inciso `(a)–(d)` mostrando los cálculos, contraejemplos o cadenas exactas recién intentadas por quien estudia antes de abstraer.
    - *Slide B (Formalización y Síntesis):* Definiciones formales, teoremas o leyes generales en bloques minimalistas `tcolorbox`, ecuaciones clave con `\eqbox{...}`, y diagramas TikZ limpios con `\slidefig{...}{...}`.
  - **Última Slide:** Auditoría de cierre (*canvas* limpio con 3 preguntas de reconstrucción y frontera abierta).
* **Calidad tipográfica:**
  - **0 errores** y **0 advertencias de `Overfull \vbox`** tras **doble compilación** con `pdflatex`.
  - Nunca usar acentos vectoriales sobre letras griegas (`\vec{\varepsilon}` falla en fuentes Beamer; usar `\vec{e}` o matrices).
  - En TikZ, desplazar etiquetas para garantizar cero solapamiento y usar `\slidefig` o `\par` antes del pie.

### 3.2 Notas de Estudio (`Lectura_XX.tex`)
* **Preámbulo obligatorio:** `article` `11pt, letterpaper` con `\usepackage{../../Common/course_notes}` y `\usepackage{../../Common/course_macros}`.
* **Encabezado:** `\lectureheader{MÓDULO XX}{SESIÓN YY}{Título}{Subtítulo}`. En página 1 se suprime la barra superior (`plain`).
* **Cajas editoriales (equilibrio intuición $\leftrightarrow$ rigor):**
  - `intuitionbox`: Motivaciones físicas, heurísticas visuales y contrastes conceptuales.
  - `infobox`: Definiciones formales y propiedades estructurales (claridad analítica rigurosa estilo Pérez de la Rosa).
  - `theorembox`: Enunciados formales y demostraciones completas.
  - `examplebox`: Cálculos explícitos resueltos paso a paso.
  - Ecuaciones clave destacadas con `\eqbox{...}` (evitar `\boxed{...}` crudo).

### 3.3 Tareas Semanales (`Tarea_XX.tex`)
* **Preámbulo y encabezado:** `\assignmentheader{MÓDULO XX}{SESIÓN YY}{Título de la Tarea}`.
* **Contenedor obligatorio de problemas:** `\begin{problembox}{Problema k: Título}` ... `\end{problembox}` (incluye automáticamente el marcador `Confianza: [ 1 · 2 · 3 ]`).
* **Distribución cognitiva obligatoria (`60 / 25 / 15`):**
  - **60% — Práctica del tema actual (Partes A y B):** Construcción geométrica/dibujo generativo + demostración o cálculo estructurado.
  - **25% — Práctica intercalada (*Interleaving*, Parte C):** Problemas de sesiones de hace 2–4 semanas mezclados **sin indicar qué técnica o teorema aplicar**, entrenando discriminación conceptual.
  - **15% — Exploración visual/computacional (Parte D):** Conexión directa con las predicciones de `Lab_XX.ipynb`.

### 3.4 Micro-Laboratorios Jupyter (`Lab_XX.ipynb`)
* **Identidad visual:** La primera celda de código ejecuta siempre:
  ```python
  import sys; sys.path.append("../../Common")
  from lab_style import apply_course_style, setup_2d_axes, draw_vec2d, draw_polygon2d
  apply_course_style()
  ```
* **Diseño semi-resuelto (80% / 20%):**
  - El 80% del código de graficación, mallas e interactividad viene listo.
  - La estudiante completa **máximo 3 bloques `# TODO`** de 3–6 líneas cada uno (operaciones matriciales, transformaciones, formas discretas o compuertas cuánticas).
  - Cada bloque `# TODO` va precedido por una celda Markdown de **Predicción antes de ejecutar** y seguido de una verificación automática (`assert` o comparación numérica).
  - Puede incluir al final una **cápsula opcional de 5 minutos** que conecte el invariante del día con Deep Learning Geométrico o Sistemas Dinámicos.

---

## 4. Estructura de Directorios y Protocolo de Trabajo

Para que todos los archivos `.tex` resuelvan `\usepackage{../../Common/...}` sin errores, toda carpeta de sesión/semana **debe mantenerse exactamente a 2 niveles de profundidad** respecto a la raíz del repositorio:

```text
Geometry_and_Physics/
├── ROADMAP_MAESTRO.md
├── GUIA_ESTILO_Y_FILOSOFIA.md
├── CONVENCIONES_MATEMATICAS.md
├── Common/
│   ├── course_macros.sty
│   ├── course_notes.sty
│   ├── course_slides.sty
│   ├── lab_style.py
│   └── templates/
│       ├── Template_Slides.tex
│       ├── Template_Lectura.tex
│       ├── Template_Tarea.tex
│       └── Template_Lab.ipynb
└── Modulo_XX_.../
    └── Sesion_YY_.../ (o Semana_YY_.../ en módulos previos)
        ├── Lectura_YY.tex / .pdf
        ├── Slides_YY.tex  / .pdf
        ├── Tarea_YY.tex   / .pdf
        └── Lab_YY.ipynb
```

### Checklist antes de cerrar cualquier sesión nueva o editada
1. Verificar que los `.tex` compilan dos veces con `pdflatex`, **0 errores** y **0 `Overfull \vbox`**.
2. Inspeccionar visualmente las páginas con diagramas TikZ y ecuaciones `\eqbox`.
3. Validar que `Lab_YY.ipynb` ejecuta de principio a fin sin errores y usa `Common/lab_style.py`.
4. Eliminar archivos auxiliares (`rm -f *.aux *.log *.nav *.out *.snm *.toc *.vrb`).
