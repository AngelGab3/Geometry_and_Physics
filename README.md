# Geometría y Física

<div align="center">
  <img src="assets/hero_banner.png" alt="Geometría y Física — De Simetrías Visuales a Computación Cuántica" width="100%">
  <br>
  <p><i>"Comprender la geometría antes del cálculo; escribir el formalismo como compresión de una imagen ya dominada."</i></p>
</div>

## Filosofía y Especificaciones

Programa abierto y progresivo en física teórica, geometría moderna, computación cuántica, *deep learning* geométrico y neurociencia computacional, estructurado bajo una arquitectura de **doble capa asimétrica**: un **Track Tutor** basado en monografías primarias (+2 semanas de ventaja) acoplado a un **Track Sesión Guiada** de 2 horas semanales regido estrictamente por **dominio conceptual (*mastery-based*)** y sin sujeción a calendarios semestrales. Todo el material sigue un constructivismo implícito (`G -> C -> F`: geometría manipulable, caso finito o computacional, y formalismo invariante como síntesis final).

* **Arquitectura:** Doble capa asimétrica (*Track Tutor* +2 semanas / *Track Sesión* semanal de 2 h por dominio)
* **Estructura Curricular:** 4 etapas continuas (`M00`–`M14`, `S01`–`S74`), con hitos de cierre autocontenidos desde Mecánica y EM Intrínseco (`Etapa I`) hasta Neurociencia Computacional (`Etapa IV`)
* **Paleta Editorial:** Papel cálido `#FBF8F1`, tinta `#1A1A1A`, acentos `#E65C00` y `#1B365D` (lectura sin fatiga visual)
* **Entorno Técnico:** LaTeX (`pdflatex`, Beamer 16:9, `tcolorbox`, TikZ) y Python (`NumPy`, `Matplotlib`, `Jupyter`)

---

## Documentación Rectora

| Documento | Función | Alcance |
| :--- | :--- | :--- |
| [`ROADMAP_MAESTRO.md`](ROADMAP_MAESTRO.md) | **El QUÉ y CUÁNDO** | Secuencia continua de las 4 etapas (`M00`–`M14`, `S01`–`S74`), lecturas por capa y mapeo al repositorio. |
| [`GUIA_ESTILO_Y_FILOSOFIA.md`](GUIA_ESTILO_Y_FILOSOFIA.md) | **El CÓMO** | Pedagogía *Motor Invisible*, cronograma neurocognitivo de 120 minutos, protocolo `Día +1/+3/+5` y estándar `60/25/15`. |
| [`CONVENCIONES_MATEMATICAS.md`](CONVENCIONES_MATEMATICAS.md) | **El DICCIONARIO** | Composición de grupos, grafos de Cayley, signos de Cartan y Hodge, formas torcidas, simpléctica, Dirac y macros LaTeX. |

---

## Galería y Sistema Editorial

### Cadencia de Tres Tiempos (Beamer 16:9)

Cada bloque teórico se organiza en tres diapositivas consecutivas: una **Slide A** de lienzo limpio donde se conjetura y deduce en cuaderno antes de introducir definiciones, una **Slide A'** con la resolución explícita inciso por inciso tras el intento, y una **Slide B** con la formalización rigurosa, ecuaciones destacadas y diagramas en TikZ.

<table align="center">
  <tr>
    <th width="50%">Slide A · Deducción en Cuaderno</th>
    <th width="50%">Slide B · Formalización Estructural</th>
  </tr>
  <tr>
    <td width="50%"><img src="assets/slide01_deduccion.png" alt="Slide 01 Deducción en Cuaderno"></td>
    <td width="50%"><img src="assets/slide01_resolucion.png" alt="Slide 01 Formalización Estructural"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/slide04_deduccion.png" alt="Slide 04 Deducción en Cuaderno"></td>
    <td width="50%"><img src="assets/slide04_resolucion.png" alt="Slide 04 Formalización Estructural"></td>
  </tr>
</table>

### Notas de Estudio y Problemas Calibrados

Las lecturas semanales (`course_notes.sty`) unifican intuición física y rigor analítico sobre papel cálido, mientras que las tareas (`problembox`) integran un marcador metacognitivo de confianza (`Confianza: [1 · 2 · 3]`) bajo distribución `60% tema actual / 25% intercalado / 15% cómputo`.

<table align="center">
  <tr>
    <th width="50%">Lectura · Notas y Diagramas TikZ</th>
    <th width="50%">Tarea · Problemas con Calibración</th>
  </tr>
  <tr>
    <td width="50%"><img src="assets/lectura01_foliaciones.png" alt="Lectura 01 Foliaciones"></td>
    <td width="50%"><img src="assets/tarea01_calibrada.png" alt="Tarea 01 Calibrada"></td>
  </tr>
</table>

---

## Arquitectura Curricular

### Punto de Partida y Ritmo por Dominio

El programa parte exclusivamente de álgebra elemental, trigonometría, coordenadas en $\mathbb{R}^2/\mathbb{R}^3$ y mecánica newtoniana básica. El cálculo multivariable no se asume como requisito previo: se construye internamente como linealización local bajo zoom ($Df$), junto con la notación indicial, los grupos de simetría, las formas diferenciales, la topología física y los espacios de Hilbert.

El avance está regido por **dominio conceptual** y no por calendarios escolares: cada etapa cierra un edificio teórico completo por derecho propio. En particular, la **Etapa I** culmina en el electromagnetismo pre-métrico y la mecánica simpléctica (`S36`), funcionando como primer hito autocontenido antes de pasar a la teoría cuántica (`Etapa II`), el *deep learning* geométrico (`Etapa III`) y la neurociencia computacional (`Etapa IV`).

### Mapa Modular Completo (Etapas I–IV)

| Etapa | Módulo | Sesiones | Dominio Temático | Invariantes y Objetos Centrales |
| :---: | :---: | :---: | :--- | :--- |
| **I** | **M00** | `S01–S06` | Teoría Visual de Grupos | Grafos de Cayley, $D_n$, $S_n$, cocientes, $\mathbb{C} \hookrightarrow \mathcal{M}_{2\times 2}(\mathbb{R})$ y $U(1) \cong SO(2)$ |
| **I** | **M01** | `S07–S12` | Espacio Afín, Índices y Cálculo $Df$ | Weyl afín, $\delta_{ij}/\epsilon_{ijk}$, $SO(3)$, métrica $g = J^TJ$ y zoom lineal $Df$ |
| **I** | **M02** | `S13–S18` | Formas en $\mathbb{R}^n$ y Derivada Exterior | Láminas de 1-formas, cuña $\wedge$, derivada exterior $d$, $d^2=0$, de Rham y grafos |
| **I** | **M03** | `S19–S22` | Hodge, Marcos Móviles y Stokes | Contracción $\iota_X$, co-marcos, estrella de Hodge $\star$, Stokes en celdas y bilingüismo |
| **I** | **M04** | `S23–S26` | Geometría Compleja y Residuos | Esfera de Riemann $\widehat{\mathbb{C}}$, *amplitwist*, Cauchy vía Stokes, Pólya y residuos |
| **I** | **M05** | `S27–S30` | Electromagnetismo Pre-Métrico | Formas torcidas, leyes topológicas $dF=0$, $d\tilde{G}=\tilde{J}$ y relación $\tilde{G}=\star F$ |
| **I** | **M06** | `S31–S36` | Variedades y Mecánica Simpléctica | Fibrados $TQ$ y $T^*Q$, forma $\omega = -d\theta$, Poisson, Liouville y toros de Arnold |
| **II** | **M07** | `S37–S42` | Cuaterniones, $SU(2)$ y Esfera de Bloch | Doble cubrimiento $SU(2) \to SO(3)$, $\mathbb{C}P^1 \cong S^2$, densidad $\rho$ y Fubini-Study |
| **II** | **M08** | `S43–S46` | Dinámica Kähler, Berry y Entrelazamiento | Flujo simpléctico en $\mathbb{C}P^n$, holonomía de Berry, Aharonov-Bohm, Schmidt y CHSH |
| **II** | **M09** | `S47–S54` | Computación Cuántica y Errores | Circuitos $\{H, T, \mathrm{CNOT}\}$, Grover en $SO(2)$, QFT/Shor, Kraus y estabilizadores |
| **III** | **M10** | `S55–S58` | Álgebra Tensorial y Variedades Matriciales | Diagramas de Penrose, `einsum`, SVD/Tucker, gradientes en $\SO(n)$ y equivariancia |
| **III** | **M11** | `S59–S62` | Programa de Erlangen (`5G`) | *Grids, Groups, Graphs, Geodesics & Gauges*, *G-CNNs*, GNNs y Transformers |
| **III** | **M12** | `S63–S66` | Espacios Latentes y Modelos Generativos | Variedad de datos, VAEs/Flujos, métrica pullback $g_z = J_f^T J_f$ y geodésicas latentes |
| **IV** | **M13** | `S67–S70` | Excitabilidad Neuronal y Bifurcaciones | Retratos fase $(V, u)$, ceroclinas, separatrices y bifurcaciones Saddle-Node / SNIC / Hopf |
| **IV** | **M14** | `S71–S74` | Codificación, Plasticidad y Atractores | Métrica de Fisher, reglas de Hebb/Oja, `STDP`, `TD-error` y toros $T^2$ en *grid cells* |

---

## Estado Actual de Módulos en el Repositorio

La estructura de directorios en `Modulo_00` a `Modulo_06` alberga el desarrollo de la **Etapa I** (`S01–S36` en el `ROADMAP_MAESTRO.md`), manteniendo exactamente 2 niveles de profundidad para los estilos compartidos en `Common/`:

| Módulo | Sesión / Semana | Posición Roadmap | Tema Central | Carpeta | Estado |
| :--- | :---: | :---: | :--- | :--- | :---: |
| [**Módulo 00**](Modulo_00_Grupos_Visuales/README.md) | `01` | `S01` | Simetría, Generadores y Grafos de Cayley | [`Sesion_01`](Modulo_00_Grupos_Visuales/Sesion_01_Simetria_Generadores_Cayley) | Publicado |
| [**Módulo 00**](Modulo_00_Grupos_Visuales/README.md) | `02` | `S02` | Grupos Cíclicos $C_n$, $S_n$ y Paridad | [`Sesion_02`](Modulo_00_Grupos_Visuales/Sesion_02_Ciclicos_Permutaciones_Paridad) | Publicado |
| [**Módulo 00**](Modulo_00_Grupos_Visuales/README.md) | `03` | `S03` | Subgrupos, Clases Laterales y Lagrange | [`Sesion_03`](Modulo_00_Grupos_Visuales/Sesion_03_Subgrupos_Cosets_Lagrange) | Publicado |
| [**Módulo 01**](Modulo_01_Arsenal_Indicial/README.md) | `01` | `S07` | Geometría de Vectores, Proyecciones, Rectas y Planos | [`Semana_01`](Modulo_01_Arsenal_Indicial/Semana_01_Geometria_Vectores_Rectas_Planos) | Publicado |
| [**Módulo 01**](Modulo_01_Arsenal_Indicial/README.md) | `02` | `S08` | Notación de Einstein, $\delta_{ij}$, Levi-Civita $\epsilon_{ijk}$ y Determinantes | [`Semana_02`](Modulo_01_Arsenal_Indicial/Semana_02_Einstein_Kronecker_LeviCivita) | Publicado |
| [**Módulo 01**](Modulo_01_Arsenal_Indicial/README.md) | `03` | `S09` | El Grupo de Rotaciones $SO(2)$, $SO(3)$ y Traslaciones | [`Semana_03`](Modulo_01_Arsenal_Indicial/Semana_03_Rotaciones_SO2_SO3_Traslaciones) | Publicado |
| [**Módulo 01**](Modulo_01_Arsenal_Indicial/README.md) | `04` | `S10` | Matrices Jacobianas, Coordenadas Curvas y Métrica $g_{ij}$ | [`Semana_04`](Modulo_01_Arsenal_Indicial/Semana_04_Jacobianas_Curvilineas_Metrica) | Publicado |
| [**Módulo 02**](Modulo_02_Formas_Diferenciales_Rn/README.md) | `05` | `S13` | Puntos, Coordenadas y Vectores como Derivaciones | [`Semana_05`](Modulo_02_Formas_Diferenciales_Rn/Semana_05_Puntos_Coordenadas_Vectores) | Publicado |
| [**Módulo 02**](Modulo_02_Formas_Diferenciales_Rn/README.md) | `06` | `S14` | Covectores, 1-Formas como Láminas e Isomorfismos Musicales | [`Semana_06`](Modulo_02_Formas_Diferenciales_Rn/Semana_06_Covectores_1Formas_Laminas) | En preparación |
| [**Módulo 02**](Modulo_02_Formas_Diferenciales_Rn/README.md) | `07` | `S15` | Álgebra Exterior: El Producto Cuña ($\wedge$) y Áreas Orientadas | [`Semana_07`](Modulo_02_Formas_Diferenciales_Rn/Semana_07_Wedge_Areas_Orientadas) | En preparación |
| [**Módulo 02**](Modulo_02_Formas_Diferenciales_Rn/README.md) | `08` | `S16` | Derivada Exterior $d$: Densidad de Circulación | [`Semana_08`](Modulo_02_Formas_Diferenciales_Rn/Semana_08_Derivada_Exterior_Circulacion) | En preparación |
| [**Módulo 02**](Modulo_02_Formas_Diferenciales_Rn/README.md) | `09` | `S17` | Nilpotencia $d^2=0$, Lema de Poincaré y Topología I | [`Semana_09`](Modulo_02_Formas_Diferenciales_Rn/Semana_09_Nilpotencia_Poincare_Topologia) | En preparación |
| [**Módulo 03**](Modulo_03_Hodge_Marcos_Stokes/README.md) | `10` | `S19` | Contracción Interior ($\iota_X$) y Marcos Móviles | [`Semana_10`](Modulo_03_Hodge_Marcos_Stokes/Semana_10_Contraccion_Marcos_Moviles) | En preparación |
| [**Módulo 03**](Modulo_03_Hodge_Marcos_Stokes/README.md) | `11` | `S20` | Integración de Formas y Estrella de Hodge ($\star$) | [`Semana_11`](Modulo_03_Hodge_Marcos_Stokes/Semana_11_Hodge_Integracion_Formas) | En preparación |
| [**Módulo 03**](Modulo_03_Hodge_Marcos_Stokes/README.md) | `12` | `S21` | Teorema Generalizado de Stokes y Topología II | [`Semana_12`](Modulo_03_Hodge_Marcos_Stokes/Semana_12_Stokes_Celdas_Topologia_II) | En preparación |
| [**Módulo 04**](Modulo_04_Geometria_Compleja/README.md) | `—` | `S23–S26` | Geometría Compleja, *Amplitwist*, Cauchy por Stokes y Residuos | [`Modulo_04`](Modulo_04_Geometria_Compleja) | En preparación |
| [**Módulo 05**](Modulo_05_Electromagnetismo_PreMetrico/README.md) | `—` | `S27–S30` | Electromagnetismo Intrínseco Pre-Métrico | [`Modulo_05`](Modulo_05_Electromagnetismo_PreMetrico) | En preparación |
| [**Módulo 06**](Modulo_06_Mecanica_Simplectica/README.md) | `13` | `S31` | Espacios de Configuración ($Q$) y Fibrado Tangente $TQ$ | [`Semana_13`](Modulo_06_Mecanica_Simplectica/Semana_13_Espacios_Configuracion_TQ) | En preparación |
| [**Módulo 06**](Modulo_06_Mecanica_Simplectica/README.md) | `14` | `S32` | Cotangente $T^*Q$, Forma de Liouville $\theta$ y Simpléctica $\omega$ | [`Semana_14`](Modulo_06_Mecanica_Simplectica/Semana_14_Cotangente_Liouville_FormaSimplectica) | En preparación |
| [**Módulo 06**](Modulo_06_Mecanica_Simplectica/README.md) | `15` | `S33–S34` | Dinámica Hamiltoniana, Corchetes de Poisson y Teorema de Liouville | [`Semana_15`](Modulo_06_Mecanica_Simplectica/Semana_15_Hamilton_Poisson_Liouville) | En preparación |
| [**Módulo 06**](Modulo_06_Mecanica_Simplectica/README.md) | `16` | `S35–S36` | Poincaré-Cartan, Toros Invariantes de Arnold y Fases Geométricas | [`Semana_16`](Modulo_06_Mecanica_Simplectica/Semana_16_PoincareCartan_Toros_Futuro) | En preparación |

---

## Bibliografía Estructural

| Etapa | Obra de Referencia | Función en el Programa |
| :--- | :--- | :--- |
| **1 · Grupos y Compleja** | **Nathan Carter**, *Visual Group Theory* | Grafos de Cayley, subgrupos normales, cocientes e isomorfismos visuales. |
| **1 · Grupos y Compleja** | **Tristan Needham**, *Visual Complex Analysis* | *Amplitwist*, esfera de Riemann, campos de Pólya y Cauchy por geometría de flujo. |
| **1 · Formas y Cálculo** | **Jon Pierre Fortney**, *A Visual Introduction to Differential Forms* | Pilas de láminas, panales de 2-formas, tubos de flujo y estrella de Hodge. |
| **1 · Formas y Cálculo** | **David Bachman**, *A Geometric Approach to Differential Forms* | 1-formas como medidores de proyección y Stokes por cancelación en celdas. |
| **1 · Clásica y EM** | **Kai S. Lam**, *Fundamental Principles of Classical Mechanics* | Álgebra exterior, marcos móviles de Cartan, fases gauge clásicas (Foucault / cuerpo deformable), variedades simplécticas, Darboux y toros KAM. |
| **1 · Clásica y EM** | **William L. Burke**; **F. W. Hehl & Y. N. Obukhov** | Electromagnetismo pre-métrico mediante formas ordinarias y torcidas ($dF=0$, $dG=J$). |
| **2 · Cuántica** | **Kai S. Lam**, *Non-Relativistic Quantum Theory* | Espacios de Hilbert, grupos $SU(2)/SU(n)$ y fases geométricas de Berry y Aharonov-Bohm. |
| **2 · Cuántica** | **Ingemar Bengtsson & Karol Życzkowski**, *Geometry of Quantum States* | Espacios proyectivos $\mathbb{C}P^n$, esfera de Bloch, Fubini-Study, Bures y entrelazamiento. |
| **2 · Computación** | **Michael Nielsen & Isaac Chuang**, *Quantum Computation and Quantum Information* | Circuitos universales, algoritmos cuánticos, canales ruidosos y corrección de errores. |
| **3 · Deep Learning** | **Bronstein, Bruna, Cohen & Veličković**, *Geometric Deep Learning* | Unificación de arquitecturas (CNNs, GNNs, Transformers) desde el Programa de Erlangen. |
| **3 · Deep Learning** | **Maksymilian Pilch**, *Deep Learning Through the Prism of Tensors* | Álgebra tensorial y geometría de espacios latentes en modelos generativos. |
| **4 · Neurociencia** | **Eugene M. Izhikevich**; **P. Dayan & L. F. Abbott** | Retratos fase y bifurcaciones neuronales, codificación, plasticidad sináptica y atractores. |

---

## Estructura del Repositorio y Uso

```text
Geometry_and_Physics/
├── ROADMAP_MAESTRO.md                # Currículo continuo en 4 etapas (M00-M14)
├── GUIA_ESTILO_Y_FILOSOFIA.md        # Pedagogía, neurocognición y estándar editorial
├── CONVENCIONES_MATEMATICAS.md       # Signos, notación y macros LaTeX canónicas
├── assets/                           # Banner principal y capturas del sistema editorial
├── Common/                           # Estilos compartidos, lab_style.py y plantillas
│   ├── course_macros.sty
│   ├── course_notes.sty
│   ├── course_slides.sty
│   ├── lab_style.py
│   └── templates/
└── Modulo_00 .. Modulo_06/           # Carpetas por sesión/semana (Lectura, Slides, Tarea, Lab)
```

### Componentes en `Common/`

| Archivo | Función |
| :--- | :--- |
| [`Common/course_notes.sty`](Common/course_notes.sty) | Tipografía y entornos `infobox`, `intuitionbox`, `examplebox`, `theorembox` y `problembox`. |
| [`Common/course_slides.sty`](Common/course_slides.sty) | Plantilla Beamer 16:9 con bloques `tcolorbox` minimalistas y helper `\slidefig`. |
| [`Common/course_macros.sty`](Common/course_macros.sty) | Macros para grupos, Cartan, simpléctica, formas torcidas, Dirac y `\eqbox`. |
| [`Common/lab_style.py`](Common/lab_style.py) | Tema editorial `#FBF8F1 / #E65C00 / #1B365D` y utilidades geométricas en `matplotlib`. |
| [`Common/templates/`](Common/templates) | Esqueletos `Template_Slides.tex`, `Template_Lectura.tex`, `Template_Tarea.tex` y `Template_Lab.ipynb`. |

### Compilación y Ejecución Local

Cada documento LaTeX debe compilarse en **doble pasada** desde su carpeta semanal para resolver referencias cruzadas y encabezados Beamer:

```bash
# 1. Clonar el repositorio
git clone https://github.com/AngelGab3/Geometry_and_Physics.git

# 2. Compilar lectura, diapositivas y tarea de una sesión
cd Modulo_00_Grupos_Visuales/Sesion_01_Simetria_Generadores_Cayley
pdflatex Lectura_01.tex && pdflatex Lectura_01.tex
pdflatex Slides_01.tex && pdflatex Slides_01.tex
pdflatex Tarea_01.tex && pdflatex Tarea_01.tex

# 3. Abrir o ejecutar los laboratorios semi-resueltos
jupyter lab Common/templates/Template_Lab.ipynb
```
