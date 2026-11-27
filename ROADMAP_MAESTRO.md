# Roadmap Maestro: Geometría, Física Teórica y Computación Cuántica

**Propósito:** Bitácora curricular única (**QUÉ y CUÁNDO**) diseñada bajo arquitectura de **Doble Capa Asimétrica**:
* **Track Tutor:** Profundización rigurosa (+2 semanas de ventaja) sobre las 11 obras base.
* **Track Clase:** Instrucción semanal de **2 horas** para una estudiante de preparatoria (**4to a 6to semestre**), arrancando desde **Teoría Visual de Grupos** (sin prerrequisito previo de Cálculo Multivariable) y culminando en **Computación Cuántica**.

---

## 1. Arquitectura Global en Dos Fases

```mermaid
flowchart LR
    subgraph F1["FASE I · Preparatoria 4to-6to Semestre (54 Sesiones x 2h)"]
        direction TB
        S4["4to Semestre (S01-S18)<br/>M00: Grupos Visuales a C y U(1)<br/>M01: Afin, Indices, SO(3) y Zoom Lineal Df<br/>M02: Formas en R^n, Cuña Matricial y d"]
        S5["5to Semestre (S19-S36)<br/>M03: Hodge *, Stokes y Bilinguismo<br/>M04: Compleja, Amplitwist y Cauchy por Stokes<br/>M05: EM Pre-Metrico (dF=0, dG=J, G=*F)<br/>M06: Variedades Q, T*Q y Mecanica Simplectica"]
        S6["6to Semestre (S37-S54)<br/>M07: Cuaterniones, SU(2) y Esfera de Bloch CP1<br/>M08: Dinamica Kahler, Berry y Entrelazamiento<br/>M09: Circuitos, Grover, Shor, Kraus y Errores"]
        S4 --> S5 --> S6
    end
    subgraph F2["FASE II · Track Avanzado Tutor / 1er Año Universidad"]
        direction TB
        E3["Etapa 3: Geometric Deep Learning y Tensores<br/>Bronstein 5G (Erlangen), GNNs/Gauge CNNs, Metrica Pullback en VAEs"]
        E4["Etapa 4: Neurociencia Computacional<br/>Izhikevich (Bifurcaciones) + Dayan & Abbott (Fisher, Hebb/STDP, Toros T^2)"]
        E3 --> E4
    end
    F1 --> F2
```

---

## 2. Mapeo del Material Existente en el Repositorio

El trabajo ya desarrollado en `Geometry_and_Physics` se preserva íntegramente y se inserta exactamente en su posición óptima de la Fase I:

| Material Actual en el Repo | Estado Actual | Posición en el Roadmap | Ajuste / Puente al Reubicar |
| :--- | :---: | :--- | :--- |
| `Modulo_00_Arsenal_Indicial/Semana_01..04` | ✅ Listas (`.tex/.pdf`) | **M01 · Sesiones S07–S10** | Al llegar aquí ya domina grupos finitos y $C_4 \to \C \to \U(1)\cong\SO(2)$; se añaden `Lab_07..10.ipynb` y el puente de `S11–S12` (*Zoom Lineal* $Df$). |
| `Modulo_01_Geometria_Visual_Rn/Semana_05` | ✅ Lista (`.tex/.pdf`) | **M02 · Sesión S13** | Se mantiene íntegra como apertura de formas diferenciales. |
| `Modulo_01_Geometria_Visual_Rn/Semana_06..07` | ⏳ En cola | **M02 · Sesiones S14–S15** | Reciclar `Mathematical_Methods_1/1_Forms/` + cuña matricial de Ariza (`Coordenadas curvilíneas/07(1).pdf`). |
| `Modulo_02_Calculo_Cartan_Topologia_I/Semana_08..10` | ⏳ En cola | **M02 (S16–S17) y M03 (S19)** | Reciclar `Exterior_Derivative/` y `Circulation_density_Orientation/`, más formas discretas en grafos (`S18`). |
| `Modulo_03_Integracion_Stokes_Variedades/Semana_11..13` | ⏳ En cola | **M03 (S20–S21) y M06 (S31)** | Reciclar `Diiferential_Operators/` y Ariza (`10(1), 11(1)`); separar `Q, TQ` (`S31`) como apertura directa de Mecánica Simpléctica. |
| `Modulo_04_Mecanica_Simplectica/Semana_14..16` | ⏳ En cola | **M06 · Sesiones S32–S36** | Expandir con laboratorio de integradores simplécticos (`S34`) y `Kai S. Lam` (*Classical Mechanics*). |
| `Mathematical_Methods_1/*.tex` | 📚 Borradores fuente | **Cantera de M01–M03** | Sirven como base LaTeX/TikZ para redactar `S14–S21` respetando [`GUIA_ESTILO_Y_FILOSOFIA.md`](GUIA_ESTILO_Y_FILOSOFIA.md). |

---

## 3. Fase I — Desglose Completo de las 54 Sesiones (4to a 6to Semestre)

### 4TO SEMESTRE (Sesiones 01–18): *Grupos Visuales, Espacio Afín-Métrico y Formas en $\R^n$*

#### M00 — Teoría Visual de Grupos y Nacimiento de $\C$ (Sesiones 01–06)
*Fuentes Tutor:* **Nathan Carter** (*Visual Group Theory*, Caps. 1–9) + **García Ariza** (`Simetrías/05.pdf`, `Simetrías/06.pdf`).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S01** | **Simetría, Generadores y Grafos de Cayley**<br>*¿Cómo codificamos todas las simetrías de un triángulo o cuadrado como un mapa de caminos?* | Carter Caps. 1–3: definición de grupo desde acciones reversibles, generadores y relaciones. | Acciones sobre el triángulo equilátero ($\Dih_3$) y cuadrado ($\Dih_4$); construcción manual de su grafo de Cayley. `Lab_01`: animar acciones sobre polígonos y verificar composición derecha-a-izquierda. | Diagnóstico de álgebra lineal 2×2. |
| **S02** | **Grupos Cíclicos $\Cyc_n$, $\Sym_n$ y Paridad**<br>*¿Por qué las rotaciones forman un club cerrado y las reflexiones solas no?* | Carter Caps. 4–5 + Ariza `Simetrías/05.pdf`: notación cíclica, transposiciones y $\sgn: \Sym_n \to \{\pm 1\}$. | Permutaciones de vértices, descomposición en transposiciones, fallo de cerradura en reflexiones. `Lab_02`: generador de tablas de Cayley y paridad en Python. *(Puente DL 5m: simetría de permutación en grafos).* | S01 (grafos de Cayley). |
| **S03** | **Subgrupos, Clases Laterales y Lagrange**<br>*¿Por qué un subgrupo solo puede tener ciertos tamaños exactos?* | Carter Cap. 6: cosets izquierdos/derechos, partición del grafo de Cayley, Teorema de Lagrange. | Coloreado del grafo de Cayley por bloques de subgrupos ($\Cyc_3 \subset \Dih_3$, $\Cyc_4 \subset \Dih_4$); descubrimiento visual de $|H| \mid |G|$. `Lab_03`: partición visual de cosets en $\Dih_4$ y $\Sym_4$. | S01–S02. |
| **S04** | **Subgrupos Normales y Grupos Cociente**<br>*¿Cuándo podemos «colapsar» un grafo de simetrías sin romper su multiplicación?* | Carter Cap. 7: $gH = Hg$, colapso de cosets, $\Dih_3/\Cyc_3 \cong \Cyc_2$. | Experimento de fallo cuando un subgrupo *no* es normal (colapso roto) vs. éxito cuando sí lo es. `Lab_04`: colapso interactivo de nodos en grafos de Cayley. | S02–S03. |
| **S05** | **Homomorfismos, Isomorfía y Productos de Grupos**<br>*¿Cuándo dos grupos con disfraces distintos son en realidad la misma estructura?* | Carter Caps. 8–9: núcleo $\ker\varphi$, Primer Teorema de Isomorfía, producto directo vs. semidirecto. | Comparar $\Cyc_6$ vs. $\Dih_3$ y $\Cyc_2\times\Cyc_2$ vs. $\Cyc_4$; $\sgn$ como homomorfismo con $\ker = \Alt_n$. `Lab_05`: buscador de isomorfismos por tablas. | S01–S04. |
| **S06** | **De $\Cyc_4$ a los Complejos y $\U(1) \cong \SO(2)$**<br>*¿Qué pasa si bautizamos la rotación de $90^\circ$ como $i$ y la operamos como número?* | Ariza `Simetrías/06.pdf` + Needham VCA Cap. 1: $\C \hookrightarrow \mathcal{M}_{2\times 2}(\R)$, $M^T M = I \iff |z|=1$. | De la tabla de $\Cyc_4$ a $i=R(90^\circ)$, $(x,0)+i(y,0)=(x,y)$ y matrices $\begin{pmatrix}a & -b\\ b & a\end{pmatrix}$. `Lab_06`: multiplicar complejos como rotaciones-dilataciones en el plano. *(Puente DL: filtros rotados $C_4$).* | S02, S04, S05. |

#### M01 — Espacio Afín, Índices, Rotaciones $\SO(3)$ y Cálculo como Zoom Lineal (Sesiones 07–12)
*Fuentes Tutor:* Repositorio `Modulo_00` (`Semana_01..04`) + **Ariza** (`Simetrías/01–04`, `Coordenadas curvilíneas/01–03`) + **Pérez de la Rosa** (`PresAnalisisII_1, 3, 4, 7, 9, 10`).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S07** | **Espacio Afín, Producto Interno y Planos Duales** *(Semana 01)*<br>*¿Por qué no tiene sentido sumar dos lugares y cómo un plano vive a la vez con $2$ parámetros y $1$ restricción?* | Weyl afín + acción transitiva $(\R^3, +)$, Cauchy-Schwarz, planos paralelos $\vec{n}\cdot\vec{r}=c$. | Se usan `Lectura_01`, `Slides_01`, `Tarea_01` + `Lab_07`: proyección ortogonal y conteo de láminas planas perforadas por un vector. | S05–S06. |
| **S08** | **Arsenal de Índices: Einstein, $\delta_{ij}$ y $\epsilon_{ijk}$** *(Semana 02)*<br>*¿Cómo heredamos la paridad $\sgn(\sigma)$ de $\Sym_3$ para demoler identidades vectoriales en 3D?* | Identidad $\epsilon-\delta$, determinante como volumen orientado, contracción simétrico-antisimétrico. | Se usan `Lectura_02`, `Slides_02`, `Tarea_02` + `Lab_08`: cálculo tensorial con `np.einsum` y comprobación de volumen orientado. | S02 ($\Sym_3$), S07. |
| **S09** | **$\SO(2)$, $\SO(3)$, Euler, Rodrigues y $\SE(3)$** *(Semana 03)*<br>*¿Por qué los giros 3D no conmutan y cómo se conectan el eje de Euler y $\vec{\omega}\times\vec{r}$?* | Ariza `Simetrías/02–04` + `Semana_03`: $O(3)/\SO(3)\cong \Cyc_2$, generadores $\Omega^T=-\Omega$, $\SE(3)=\SO(3)\ltimes\R^3$. | Se usan `Lectura_03`, `Slides_03`, `Tarea_03` + `Lab_09`: rotación de un cubo 3D con Rodrigues y no-conmutatividad. | S04 (normalidad $\SO(3)\triangleleft O(3)$), S07–S08. |
| **S10** | **Jacobianas, Coordenadas Curvas y Métrica $g_{ab}$** *(Semana 04)*<br>*¿Por qué aparecen factores $r$ y $r^2\sin\theta$ al curvar la cuadrícula?* | Ariza `Curvilíneas/01–03` + `Semana_04`: difeomorfismos locales, $g_{ab}=J^T J$, exactos vs. inexactos. | Se usan `Lectura_04`, `Slides_04`, `Tarea_04` + `Lab_10`: deformación de una malla cartesiana a polar y elipses métricas. | S06–S09. |
| **S11** | **Derivada Total como Zoom Lineal y Cadena Matricial**<br>*¿Cómo hacemos cálculo en $\R^n$ usando solo las matrices del álgebra lineal?* | Pérez de la Rosa `PresAnalisisII_3, 4`: diferenciabilidad de Fréchet $f(a+h)=f(a)+Df(a)h+o(\|h\|)$, Schwarz. | Experimentar numéricamente que al hacer zoom $1000\times$ una curva/superficie se vuelve lineal ($Df$); cadena = multiplicar matrices. `Lab_11`: lupa interactiva sobre mapeos $\R^2\to\R^2$. | S07, S10. |
| **S12** | **Hessiano, Función Implícita y Multiplicadores de Lagrange**<br>*¿Cuándo una ecuación $g(x,y,z)=c$ define una superficie suave y cómo optimizamos sobre ella?* | Pérez de la Rosa `PresAnalisisII_7, 8, 9, 10`: forma cuadrática $h^T H_f h$, Teorema de Función Implícita, $\nabla f = \lambda\nabla g$. | Geometría de tangencia de curvas de nivel ($\extd f = \lambda\extd g$) y oscilaciones cuadráticas en un pozo. `Lab_12`: visualización de $g(x,y)=c$ y multiplicadores. | S07, S10, S11. |

#### M02 — Formas Diferenciales en $\R^n$, Producto Cuña Matricial y Derivada Exterior (Sesiones 13–18)
*Fuentes Tutor:* `Modulo_01` (`Semana_05..07`) + `Modulo_02` (`Semana_08..09`) + **Fortney** (Caps. 2–5) + **Bachman** (Caps. 3, 5) + **Nakahara** (Caps. 1, 6) + **Ariza** (`Curvilíneas/04, 06, 07, 08`).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S13** | **Puntos, Coordenadas y Vectores como Derivaciones** *(Semana 05)*<br>*¿Por qué una velocidad vive anclada en $T_p\R^n$ y actúa derivando campos escalares?* | Fortney 2.1–2.3 + Bachman 3.1 + `Semana_05`: identificación $e_i \leftrightarrow \partial_i$. | Se usan `Lectura_05`, `Slides_05`, `Tarea_05` + `Lab_13`: trayectorias sobre mapas térmicos $T(x,y)$ y tasa de cambio direccional. | S07, S11. |
| **S14** | **Covectores, 1-Formas como Láminas y Puente Musical** *(Semana 06)*<br>*¿Cómo medimos trabajo $P\,\extd V$ o $\alpha(v)$ contando láminas sin usar ángulos ni métrica?* | Needham 32 + Fortney 2.4, 5.1 + Ariza `Curvilíneas/04.pdf`: $(T_p\R^n)^*$, $\extd x^i(\partial_j)=\delta^i_j$, $\flat$ y $\sharp$. | Recicla `Mathematical_Methods_1/1_Forms/`. Conteo visual de pilas de láminas vs. gradiente métrico $\nabla f = (\extd f)^\sharp$. `Lab_14`: uso de `draw_1form_stack` para evaluar $\alpha(v)$. | S07, S10, S13. |
| **S15** | **Producto Cuña $\wedge$ desde Matrices y Sombras Orientadas** *(Semana 07)*<br>*¿Qué matriz antisimétrica mide áreas orientadas y cómo generalizamos determinantes sin mano derecha?* | Ariza `Curvilíneas/07(1).pdf` + Bachman Cap. 3 + Fortney Cap. 3: $u^T M v$ con $M=\binom{0\;\;1}{-1\;0}$, $\extd x\wedge\extd y = r\,\extd r\wedge\extd\theta$. | Construcción de $\extd x \wedge \extd y$ como funcional bilineal del área orientada; cambio a polares en 2 líneas usando $\extd r \wedge \extd r = 0$. `Lab_15`: paralelogramos y sombras proyectadas. | S08 ($\epsilon_{ijk}$), S10, S14. |
| **S16** | **Derivada Exterior $\extd$: Densidad de Circulación** *(Semana 08)*<br>*¿Qué mide un pequeño molinete sumergido en un campo de fuerzas o fluido?* | Fortney Cap. 4 + Bachman 5.1–5.4 + Ariza `Curvilíneas/06(1), 08`: límite $\text{Circulación}/\text{Área}$, regla graduada. | Recicla `Exterior_Derivative/` y `Circulation_density_Orientation/`. Comparar vórtice vs. fuente radial alrededor de cuadrados pequeños. `Lab_16`: mapa de molinetes locales. | S11, S14, S15. |
| **S17** | **Nilpotencia $\extd^2=0$, Poincaré y Agujeros Topológicos** *(Semana 09)*<br>*Si un campo no tiene remolinos locales ($\extd\omega=0$), ¿por qué un agujero destruye el potencial?* | Nakahara 1.8–1.9, 6.2–6.3 + Baez & Muniain Caps. 1–2: formas cerradas vs. exactas, vórtice $\extd\theta$, $H^1(\R^2\setminus\{0\})\cong\R$. | Demostración de $\extd^2=0$ vía Schwarz; cálculo explícito de $\oint \extd\theta = 2\pi$ y analogía física con Aharonov-Bohm. `Lab_17`: integral de lazo rodeando o evitando el origen. | S11 (Schwarz), S15, S16. |
| **S18** | **Formas Discretas en Grafos y Síntesis del 1er Semestre**<br>*¿Cómo funciona todo el cálculo exterior en una red finita sin derivadas ni integrales?* | Cálculo Exterior Discreto (coadenas en 0-nodos, 1-aristas, 2-caras; operador coborde $\delta$ y $\delta^2=0$). | Experimentar que en un grafo $\extd\phi(u\to v) = \phi(v)-\phi(u)$ y sumar alrededor de un triángulo cancela todo ($\extd^2=0$) + **Seminario Invertido I**. `Lab_18`: flujos y ciclos en grafos (puente GNNs). | S01, S14–S17. |

---

### 5TO SEMESTRE (Sesiones 19–36): *Stokes, Electromagnetismo Pre-Métrico, Compleja y Mecánica Simpléctica*

#### M03 — Marcos Móviles, Estrella de Hodge $\hodge$ y Teorema Generalizado de Stokes (Sesiones 19–22)
*Fuentes Tutor:* `Modulo_02/Semana_10`, `Modulo_03/Semana_11..12` + **O'Neill** (Cap. 2) + **Fortney** (Cap. 7) + **Bachman** (Caps. 4, 6) + **Ariza** (`Curvilíneas/10, 10(1), 11(1)`) + **Pérez de la Rosa** (`PresAnalisisII_15, 18, 19`).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S19** | **Contracción Interior $\iprod_X$ y Marcos Móviles** *(Semana 10)*<br>*¿Cómo describe el movimiento un observador sobre una plataforma que acelera y gira?* | O'Neill Cap. 2 + Flanders Cap. 4: $\iprod_X$, co-marcos $\{\theta^i\}$, conexión $\omega_{ij}=-\omega_{ji}$, fuerzas ficticias. | Contracción como «alimentar un solo vector a una 2-forma»; marco móvil polar/Frenet conectado con $\Omega$ de `S09`. `Lab_19`: trayectoria en marco rotante (Coriolis). | S09, S15, S16. |
| **S20** | **Estrella de Hodge $\hodge$: Crisis del Laplaciano y Co-marcos** *(Semana 11)*<br>*Si $\extd(\extd f)=0$, ¿qué operación necesitamos para recuperar la divergencia y el Laplaciano?* | Ariza `Curvilíneas/10(1), 11(1)` + Fortney 5.6, 7: $\hodge$ como dualidad tubos $\leftrightarrow$ flechas, $\text{div}, \text{rot}, \Delta$ sin coordenadas. | Motivación vía Ariza: $\extd^2=0$ obliga a inventar $\hodge$ para medir $\Delta f = \hodge\extd\hodge\extd f$ y sacar operadores curvilíneos con $\{dr, r\,d\theta\}$. `Lab_20`: líneas de campo vs. tubos de flujo. | S10, S14, S16. |
| **S21** | **Teorema Generalizado de Stokes y Topología II** *(Semana 12)*<br>*¿Por qué sumar remolinos microscópicos internos equivale exactamente a caminar por la frontera?* | Bachman Cap. 6 + Nakahara 6.1 + Needham 37: cancelación telescópica en celdas, orientabilidad (Möbius), $\langle \partial c, \omega\rangle = \langle c, \extd\omega\rangle$. | Demostración visual por rejilla de celdas + prueba con tira de papel (Möbius). `Lab_21`: verificación numérica de $\int_{\partial\Omega}\omega = \int_\Omega \extd\omega$ en mallas refinadas. | S17, S18, S20. |
| **S22** | **Bilingüismo Cartan $\leftrightarrow$ Cálculo Vectorial Clásico**<br>*¿Cómo traducimos $\int_{\partial\Omega}\omega = \int_\Omega \extd\omega$ a Green, Stokes clásico y Gauss?* | Pérez de la Rosa `PresAnalisisII_15, 16, 18, 19`: integrales de línea/superficie, límites intrínsecos de div y rot. | Tabla traductora bidireccional: 0-formas, 1-formas y 2-formas frente a campos escalares/vectoriales en $\R^2$ y $\R^3$. `Lab_22`: calcular un mismo flujo por parametrización normal vs. pullback de 2-forma. | S15, S20, S21. |

#### M04 — Geometría Compleja, *Amplitwist*, Cauchy por Stokes y Residuos (Sesiones 23–26)
*Fuentes Tutor:* **Needham** (*Visual Complex Analysis*, Caps. 3–4, 10–11) + **Ariza** (`Variabe Compleja/01, LFA3052(9–11), Cauchy, FIC, 05, 09`).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S23** | **Esfera de Riemann $\RiemannSphere$ y Transformaciones de Möbius**<br>*¿Dónde vive el infinito en $\C$ y qué simetrías rígidas tiene la esfera vista desde un polo?* | Needham Cap. 3: proyección estereográfica $S^2 \leftrightarrow \widehat{\C}$, razón cruzada, grupo $\mathrm{PSL}(2,\C)$. | Construir el mapa entre el plano y la esfera $S^2$; observar cómo rectas y círculos se vuelven círculos en $S^2$ (semilla de la Esfera de Bloch). `Lab_23`: proyección estereográfica y mapas de Möbius 3D. | S06, S10. |
| **S24** | **Cauchy-Riemann y el Jacobiano *Amplitwist***<br>*¿Por qué casi ninguna función $(u,v)$ del plano admite derivada compleja?* | Ariza `VC/01` + Needham Cap. 4: $Df(z)$ debe tener forma $\binom{a\;\;-b}{b\;\;a}$, $z^2$ vs. $\bar{z}$, conformalidad. | Identificación de Jacobianos que multiplican por un complejo ($u_x=v_y, u_y=-v_x$); preservación local de ángulos de cuadrículas. `Lab_24`: deformación conforme de redes cuadradas. | S06, S11, S23. |
| **S25** | **Teorema de Cauchy en 1 Línea vía Stokes y Campos de Pólya**<br>*¿Por qué $\oint f(z)\,\extd z = 0$ es solo el Teorema de Stokes disfrazado?* | Ariza `VC/Cauchy`, `VC/LFA3052(11)` + Needham Caps. 10–11: $\extd(f\,\extd z) = f'(z)\,\extd z\wedge\extd z = 0$, circulación + flujo de Pólya. | Deducción en una línea de Cauchy usando `S21`, independencia de camino y deformación alrededor de $1/z$. `Lab_25`: campo vectorial de Pólya $\overline{f(z)}$ y circulación/flujo. | S17, S21, S24. |
| **S26** | **Fórmula Integral, Laurent, Winding Number y Residuos**<br>*¿Cómo contamos polos topológicos encerrados por un lazo sin resolver la integral directa?* | Ariza `VC/FIC`, `VC/05`, `VC/09` + Needham Cap. 9: $f(z_0) = \frac{1}{2\pi i}\oint \frac{f(\zeta)}{\zeta-z_0}\extd\zeta$, Teorema del Residuo. | Argumento visual del puente entre dos círculos (`Cauchy.pdf` p. 20) y residuo $c_{-1}$ como carga topológica del polo. `Lab_26`: evaluación numérica de residuos y número de enrollamiento. | S17, S22, S25. |

#### M05 — Electromagnetismo Intrínseco Pre-Métrico (Sesiones 27–30)
*Fuentes Tutor:* **Burke** (*Div, Grad, Curl are Dead / Applied Differential Geometry*, Cap. VI) + **Hehl & Obukhov** (*Foundations of Classical Electrodynamics*, Partes A–C).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S27** | **Orientación Interna vs. Externa: Formas Torcidas de Burke**<br>*¿Qué diferencia geométrica hay entre medir circulación a lo largo de un cable y contar flujo que perfora una red?* | Burke Cap. VI + Hehl & Obukhov Parte A: formas ordinarias (orientación interna) vs. *twisted forms* $\twform{\alpha}$ (orientación externa). | Dibujar flechas enrolladas (interna) vs. tubos atravesados por un sentido de cruce (externa) para entender $\vec{E}, \vec{B}$ vs. $\vec{D}, \vec{H}, \vec{J}$. `Lab_27`: visualización dual de formas ordinarias y torcidas en 2D/3D. | S14, S15, S21. |
| **S28** | **Leyes Pre-Métricas de Maxwell ($\extd F = 0$, $\extd\twform{G} = \twform{J}$)**<br>*¿Cuánto del electromagnetismo es puro conteo topológico antes de medir distancias o tiempos?* | Hehl & Obukhov Parte B: conservación de carga $\extd\twform{J}=0$, flujo magnético, descomposición $(1+3)$ en $E, B, D, H$. | Formular Gauss eléctrico/magnético, Faraday y Ampère-Maxwell en mallas y cajas sin métrica; verificar $\extd^2\twform{G} = \extd\twform{J} = 0$ (conservación de carga). `Lab_28`: leyes integrales discretas en una malla 3D. | S17, S18, S27. |
| **S29** | **La Métrica Entra al Final: Relación Constitutiva $\twform{G} = \hodge F$**<br>*¿Dónde se esconde la velocidad de la luz $c$ y la estructura del espacio-tiempo en las ecuaciones de Maxwell?* | Hehl & Obukhov Parte C: operador de Hodge en espacio-tiempo de Minkowski $(-,+,+,+)$, medio material vs. vacío. | Separar el esqueleto topológico ($\extd F=0, \extd\twform{G}=\twform{J}$) del «éter métrico» ($\twform{G}=\hodge F$) que acopla campo con excitación. `Lab_29`: polarización y relación $\vec{D}=\varepsilon\vec{E}$, $\vec{H}=\mu^{-1}\vec{B}$. | S20, S27, S28. |
| **S30** | **Potencial $A$, Invarianza de Norma y Ondas en 2 Líneas**<br>*¿Cómo nacen las ondas electromagnéticas y por qué cambiar $A \to A + \extd\chi$ no altera los campos?* | Hehl & Obukhov + Baez & Muniain Cap. 2: $F = \extd A \implies \extd F = 0$ por $\extd^2=0$; $\extd\hodge\extd A = \twform{J}$. | Deducir la ecuación de onda $\Box A = 0$ en vacío usando $\extd\hodge\extd A = 0$ y entender el efecto Aharonov-Bohm clásico (potencial vs. campo). `Lab_30`: propagación de un pulso 1D/2D y norma de Lorenz. | S17, S20, S28–S29. |

#### M06 — Variedades de Configuración y Mecánica Simpléctica (Sesiones 31–36)
*Fuentes Tutor:* `Modulo_03/Semana_13`, `Modulo_04/Semana_14..16` + **Kai S. Lam** (*Fundamental Principles of Classical Mechanics*, Caps. 1–6) + **Arnold** (Caps. 3, 8–10) + **José & Saletan** (Caps. 2, 5–6).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S31** | **Espacios de Configuración $Q$ y Fibrado Tangente $\TQ$** *(Semana 13)*<br>*¿En qué superficie vive un péndulo doble y por qué sus velocidades habitan un espacio distinto?* | Lam Cap. 1 + José & Saletan Cap. 2 + `Semana_13`: $S^1, T^2, S^2, \SO(3)$, cartas locales, acción $\delta\int L\,\extd t = 0$. | Visualizar el péndulo simple ($S^1 \to$ cilindro $\TQ$) y doble ($T^2$), aplicando Función Implícita (`S12`). `Lab_31`: mapa animado entre plano $(x,y)$ y toro $(\theta_1,\theta_2)$. | S09, S12, S13. |
| **S32** | **Fibrado Cotangente $\TstarQ$, Liouville $\canform$ y Simpléctica $\sympform$** *(Semana 14)*<br>*¿Por qué el momento $p$ es una 1-forma (covector) y qué reemplaza a la métrica en el espacio fase?* | Lam Cap. 2 + José & Saletan Cap. 5 + `Semana_14`: Legendre, $\canform = p_i\,\extd q^i$, $\sympform = -\extd\canform$, Darboux. | Construir $\sympform = \extd q \wedge \extd p$ reconociendo la misma matriz antisimétrica $M=\binom{0\;\;1}{-1\;0}$ de `S15`. `Lab_32`: retrato fase y área orientada en $(q, p)$. | S14, S15, S31. |
| **S33** | **Ecuaciones de Hamilton $\iprod_{X_H}\sympform = \extd H$ y Poisson** *(Semana 15a)*<br>*¿De dónde sale el misterioso signo menos asimétrico en $\dot{p} = -\partial H/\partial q$?* | Lam Cap. 3 + Arnold Cap. 8 + `Semana_15`: $\poisson{f}{g}=\sympform(X_f, X_g)$, $\dot{H}=\sympform(X_H, X_H)=0$. | Deducir las ecuaciones de Hamilton rotando el gradiente $\extd H$ con $M^{-1}$ y probar conservación de energía por antisimetría. `Lab_33`: órbitas de oscilador anarmónico y péndulo. | S15, S19, S32. |
| **S34** | **Teorema de Liouville y Laboratorio de Integradores Simplécticos** *(Semana 15b)*<br>*Si soltamos una nube de condiciones iniciales, ¿por qué un integrador ingenuo destruye la física?* | Arnold Cap. 3 + Cartan $\Lie_{X_H}\sympform = \extd(\iprod_{X_H}\sympform)+\iprod_{X_H}(\extd\sympform)=0$, grupo simpléctico $\Sp(2n)$. | Probar Liouville en una línea con la fórmula mágica de Cartan; experimentar la deriva energética de Euler frente a Stormer-Verlet. `Lab_34`: deformación de una gota en $(q,p)$ conservando área. | S19, S32, S33. |
| **S35** | **Invariante de Poincaré-Cartan $\poincarecartan$ y Noether** *(Semana 16a)*<br>*¿Cómo se unifican principio variacional, trayectorias y simetrías continuas en $\poincarecartan = p\,\extd q - H\,\extd t$?* | Arnold Cap. 9 + Lam Cap. 4: líneas de vórtice $\iprod_{\dot{\gamma}}(\extd\poincarecartan)=0$, teorema geométrico de Noether. | Visualizar tubos de trayectorias en el espacio extendido $(q,p,t)$ y verificar invariancia de $\oint (p\,\extd q - H\,\extd t)$. `Lab_35`: momento angular como invariante de simetría $\SO(2)$. | S09, S21, S33–S34. |
| **S36** | **Toros Invariantes, Acción-Ángulo y Fase de Hannay** *(Semana 16b)*<br>*¿Por qué los sistemas integrables acotados se enrollan en toros $T^n$?* | Arnold Cap. 10 + Lam Caps. 5–6 (KAM) + `Semana_16`: variables $(I_i, \theta^i)$, fase clásica de Hannay + **Seminario Invertido II**. | Visualizar órbitas periódicas y cuasiperiódicas sobre un toro $T^2$ y el giro anholonómico clásico al variar parámetros lentamente. `Lab_36`: secciones de Poincaré y toros integrables. | S17, S31, S34–S35. |

---

### 6TO SEMESTRE (Sesiones 37–54): *Geometría Cuántica, Fases de Berry y Computación Cuántica*

#### M07 — De Cuaterniones y $\SU(2)$ a la Esfera de Bloch y Geometría Cuántica (Sesiones 37–42)
*Fuentes Tutor:* **García Ariza** (`Simetrías/07, 08, LFA3052(8), LFA3052(9)`) + **Bengtsson & Życzkowski** (*Geometry of Quantum States*, Caps. 1–5, 9) + **Nielsen & Chuang** (Caps. 1–2, 4).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S37** | **De $\C$ a Cuaterniones $\Quat$ y el Nacimiento de $N^\dagger$**<br>*¿Por qué falla la transpuesta $N^T$ al pasar a matrices complejas $2\times 2$?* | Ariza `Simetrías/07.pdf`, `08.pdf`: construcción de $j, k$, álgebra no conmutativa de $\Quat$, necesidad de $\dagger$. | Descubrir por cálculo guiado que $N^T N$ falla en $\C^2$ y necesita conjugación compleja ($N^\dagger N = |q|^2 I$). `Lab_37`: álgebra de cuaterniones $2\times 2$ en Python. | S06, S09. |
| **S38** | **$\SU(2) \cong S^3$ y Doble Cubrimiento $\SU(2) \to \SO(3)$**<br>*¿Cómo rotar $360^\circ$ cambia el signo de un estado aunque vuelva al mismo punto 3D?* | Ariza `LFA3052(8)`, `LFA3052(9)`: $\R^3$ como traza cero antihermítica, fallo de $NP$, acción $P'=U^\dagger P U$ y núcleo $\{\pm I\}$. | Deducir $P'=U^\dagger P U$ como cambio de base unitario en $\C^2$ y relacionarlo con las matrices de Pauli $\{\pauliX,\pauliY,\pauliZ\}$. `Lab_38`: animar el giro de $720^\circ$ (truco del cinturón). | S04 (núcleo $\{\pm I\}$), S09, S37. |
| **S39** | **Postulados en $\Hilb = \C^n$: Kets, Bras y Regla de Born**<br>*¿Por qué un estado cuántico no es una flecha sino una dirección compleja (rayo) en $\C^n$?* | Nielsen & Chuang Cap. 2 + Bengtsson Cap. 1: espacio de Hilbert finito, dualidad $\ket{\psi} \leftrightarrow \bra{\psi}$, operadores hermíticos. | Conectar kets/bras con vectores/1-formas (`S14`); probar que una fase global $e^{i\alpha}\ket{\psi}$ no cambia probabilidades $|\braket{x}{\psi}|^2$. `Lab_39`: medidas proyectivas y simulador de Born. | S14, S37–S38. |
| **S40** | **$\CP^1$, Fibración de Hopf y la Esfera de Bloch**<br>*¿Cómo vive un qubit de 2 números complejos (4 reales) exactamente sobre una esfera 2D?* | Bengtsson Caps. 3–4: cociente $S^3/\U(1) = \CP^1 \cong S^2$, relación directa con proyección estereográfica de `S23`. | Quitar norma ($S^3$) y fase global ($S^1$) para ver emerger la esfera de Bloch; compuertas $X,Y,Z,H$ como rotaciones de Euler. `Lab_40`: esfera de Bloch interactiva en 3D. | S23 ($\RiemannSphere$), S38–S39. |
| **S41** | **Incertidumbre Geométrica y Bola de Bloch (Estados Mixtos)**<br>*¿Qué ocurre geométricamente cuando perdemos información clásica sobre un qubit?* | Bengtsson Cap. 5, 9: conmutador $[A,B]$ y Robertson-Schrödinger; matriz de densidad $\rho=\frac{1}{2}(I+\vec{r}\cdot\vec{\sigma})$, convexidad. | Distinguir superposición coherente (superficie $\|\vec{r}\|=1$) de mezcla estadística (interior $\|\vec{r}\|<1$). `Lab_41`: traza parcial de un par y caída al interior de la bola. | S07 (Cauchy-Schwarz), S39–S40. |
| **S42** | **Métricas de Información Cuántica: Fubini-Study y Bures**<br>*¿Cómo medimos la distancia real entre dos estados cuánticos distinguibles?* | Bengtsson Caps. 4, 9: métrica proyectiva de Fubini-Study $ds^2_{\text{FS}}$ en $\CP^n$ y métrica de Bures / fidelidad $F(\rho,\sigma)$. | Conectar la fidelidad $|\braket{\psi}{\phi}|$ con el ángulo geodésico en la esfera de Bloch (mismo concepto de métrica inducida $g_{ab}$ de `S10`). `Lab_42`: geodésicas y distancias de Fubini-Study/Bures. | S10, S40–S41. |

#### M08 — Dinámica Cuántica Geométrica, Fase de Berry y Entrelazamiento (Sesiones 43–46)
*Fuentes Tutor:* **Kai S. Lam** (*Non-Relativistic Quantum Theory*, Caps. 3–8, 12–13) + **Bengtsson & Życzkowski** (Caps. 15–16).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S43** | **Evolución Unitaria como Flujo Simpléctico en $\CP^n$**<br>*¿Por qué la ecuación de Schrödinger preserva longitudes, áreas y es un sistema hamiltoniano clásico oculto?* | Lam Caps. 3–4 + Bengtsson Cap. 4: estructura Kähler $(g, \omega, J)$ en $\CP^n$, generador $U(t) = e^{-iHt/\hbar}$. | Ver $\frac{\extd}{\extd t}\langle\vec{\sigma}\rangle = \vec{\Omega}\times\langle\vec{\sigma}\rangle$ (precesión de Larmor) como rotación rígida $\SO(3)$ sobre la esfera de Bloch. `Lab_43`: precesión de espín y evolución unitaria. | S09 ($\vec{\omega}\times\vec{r}$), S33, S40. |
| **S44** | **Conexión de Norma y Fase Geométrica de Berry**<br>*Si un parámetro del sistema da un paseo cerrado y vuelve igual, ¿por qué el estado regresa desfasado?* | Lam Caps. 12–13: conexión $A = i\bra{\psi}\extd\ket{\psi}$, curvatura $F=\extd A$, ángulo sólido $\gamma = -\frac{1}{2}\Omega$ en Bloch. | Aplicar el Teorema de Stokes (`S21`) sobre un triángulo esférico en la esfera de Bloch para calcular $\gamma = \iint_\Sigma F$ sin misterio. `Lab_44`: transporte paralelo en $S^2$ y fase de Berry. | S17, S21, S36 (Hannay), S40. |
| **S45** | **Efecto Aharonov-Bohm y Monopolo de Dirac en Bloch**<br>*¿Cómo puede una partícula sentir un campo magnético que jamás tocó?* | Lam Cap. 13 + Nakahara 10.5: holonomía $\exp(i\frac{q}{\hbar}\oint A)$ alrededor de un solenoide; analogía exacta con `S17`. | Unificar la 1-forma del vórtice (`S17`), la ley $\extd A = F$ (`S30`) y la interferencia cuántica de dos rendijas. `Lab_45`: desplazamiento de franjas de interferencia por flujo $\Phi$. | S17, S30, S44. |
| **S46** | **Producto Tensorial $\C^2 \ox \C^2$, Schmidt y Entrelazamiento**<br>*¿Cuándo dos qubits dejan de tener estados individuales propios?* | Nielsen & Chuang 2.1, 2.5 + Bengtsson Cap. 15: descomposición SVD/Schmidt, estados de Bell, desigualdad CHSH. | Usar SVD matricial $2\times 2$ para detectar estados separables (rango 1) vs. máximamente entrelazados (rango 2); probar violación de Bell $2\sqrt{2}>2$. `Lab_46`: mapa de entrelazamiento y juego CHSH. | S08, S39, S41. |

#### M09 — Circuitos, Algoritmos Cuánticos, Ruido y Corrección de Errores (Sesiones 47–54)
*Fuentes Tutor:* **Michael Nielsen & Isaac Chuang** (*Quantum Computation and Quantum Information*, Caps. 1, 4–6, 8, 10).

| Sesión | Tema y Pregunta Detonadora | Track Tutor (Profundización) | Track Clase (2h) + `Lab_XX.ipynb` | Interleaving (25% en Tarea) |
| :---: | :--- | :--- | :--- | :--- |
| **S47** | **Circuitos Universales, `CNOT` y Redes Tensoriales**<br>*¿Cómo construimos cualquier operación cuántica de varios qubits con piezas elementales?* | Nielsen & Chuang Cap. 4: conjunto universal $\{H, T, \mathrm{CNOT}\}$, descomposición en rotaciones de Bloch. | Traducir diagramas de circuitos a contracciones de matrices/tensores (`np.einsum` de `S08`) y comprobar no-clonación. `Lab_47`: constructor de circuitos matriciales desde cero. *(Puente DL: tensor networks).* | S08, S38, S46. |
| **S48** | **Codificación Superdensa y Teleportación Cuántica**<br>*¿Cómo enviamos un estado cuántico desconocido usando solo un par entrelazado y 2 bits clásicos?* | Nielsen & Chuang 1.3.7, 2.3: circuito de Bell, medición en base de Bell, corrección de Pauli. | Seguir paso a paso algebraico los 4 resultados posibles de Alice y por qué las 4 operaciones de Bob $\{I, X, Z, XZ\}$ restauran $\ket{\psi}$. `Lab_48`: simulador paso a paso de teleportación. | S46, S47. |
| **S49** | **Interferencia, *Phase Kickback* y Deutsch-Jozsa**<br>*¿Cómo puede una sola evaluación global distinguir una función constante de una balanceada?* | Nielsen & Chuang 1.4: oráculo de fase, truco de *phase kickback* sobre el estado $\ket{-}$, interferencia constructiva/destructiva. | Experimentar con el circuito de 2 qubits de Deutsch usando matrices $4\times 4$ y ver cómo la fase relativa se vuelve observable tras Hadamard. `Lab_49`: oráculos de Deutsch-Jozsa. | S39, S47, S48. |
| **S50** | **Algoritmo de Grover como Rotación $\SO(2)$**<br>*¿Por qué buscar en una base desordenada de $N$ elementos toma $\sim\sqrt{N}$ pasos y tiene geometría de giro plano?* | Nielsen & Chuang Cap. 6: subespacio 2D $\{\ket{\alpha}, \ket{\beta}\}$, producto de dos reflexiones = rotación $\SO(2)$ de ángulo $\theta$. | Conectar directamente con `S01` y `S09` (¡dos reflexiones en $\Dih_n$ o $O(2)$ producen una rotación!); derivar $R \approx \frac{\pi}{4}\sqrt{N}$ sin cálculos opacos. `Lab_50`: trayectoria del vector de Grover en el plano 2D. | S01, S09 ($\det=-1$), S49. |
| **S51** | **QFT y Búsqueda de Periodo en $\Z_N^\times$ (Idea de Shor)**<br>*¿Cómo encuentra una computadora cuántica el periodo oculto de un grupo cíclico?* | Nielsen & Chuang Cap. 5: Transformada Cuántica de Fourier, estimación de fase y orden multiplicativo $a^r \equiv 1 \pmod N$. | Conectar el orden de elementos en grupos cíclicos (`S02`) con los picos de interferencia de la `QFT` sobre $\Z_N$. `Lab_51`: espectro de `QFT` revelando el periodo $r$ para factorizar $N=15$. | S02 ($\Cyc_n$), S06, S49–S50. |
| **S52** | **Canales Cuánticos (Kraus) en la Bola de Bloch**<br>*¿Cómo deforma el ruido ambiental a nuestra esfera de estados?* | Nielsen & Chuang Cap. 8: trazas parciales, operadores de Kraus $\sum E_k^\dagger E_k = I$, canales de bit-flip, phase-flip y depolarización. | Visualizar cada canal ruidoso como una contracción afín de la bola de Bloch en un elipsoide (`S10`, `S41`). `Lab_52`: animación del colapso de la bola bajo ruido. | S10, S41, S46. |
| **S53** | **Corrección de Errores Cuánticos y Grupos Estabilizadores**<br>*Si no podemos copiar ni medir un qubit sin destruirlo, ¿cómo corregimos errores?* | Nielsen & Chuang Cap. 10: código de 3 qubits, código de Shor de 9 qubits, síndromes de paridad y grupo estabilizador de Pauli. | Medir *paridad relativa* ($Z_1 Z_2, Z_2 Z_3$) sin colapsar la superposición codificada; relacionar estabilizadores con subgrupos abelianos (`S03`). `Lab_53`: corrección de bit/phase flip con síndromes. | S03, S38, S52. |
| **S54** | **Proyecto Cumbre Integrador y Seminario Final**<br>*¿Cómo convergen grupos, formas de Stokes, fases de Berry y circuitos cuánticos en un simulador propio?* | Síntesis integral de Etapas 1 y 2. | Presentación de proyecto en `Lab_54` (ej. simulador geométrico de Fase de Berry en circuito o Grover bajo canal de ruido) + **Seminario Invertido III**. | Integración total S01–S53. |

---

## 4. Fase II — Track Avanzado (Etapas 3 y 4: Tutor / Continuación Universitaria)

Una vez consolidada la Fase I (o en paralelo exclusivamente en el **Track Tutor** sin acelerar las clases de prepa), el plan continúa sobre la misma base geométrica:

### Etapa 3: Deep Learning Geométrico y Espacios Latentes
* **M10 — Álgebra Tensorial y Diagramas de Penrose:**
  - *Fuente:* *Deep Learning Through the Prism of Tensors* (Singh & Raman / notas de Pilch), notación diagramática de tensores, `einsum`, descomposiciones Tucker / CP / Tensor-Train, diferenciación en variedades matriciales.
* **M11 — El Blueprint 5G de Erlangen (*Bronstein, Bruna, Cohen & Veličković*):**
  - Unificación de arquitecturas por dominio y simetría:
    1. **Grids** (traslación $\R^d/\Z^d$) $\to$ CNNs.
    2. **Groups** ($\Dih_n, \SO(2), \SE(3)$) $\to$ *Group-Equivariant CNNs*.
    3. **Graphs** (grupo simétrico $\Sym_n$) $\to$ GNNs (MPNN) y **Transformers** (atención como paso de mensajes equivariante en grafo completo).
    4. **Geodesics & Gauges** (variedades curvas y conexiones de Cartan) $\to$ *Geodesic / Gauge CNNs*.
* **M12 — Geometría Riemanniana de Espacios Latentes:**
  - Hipótesis de la variedad, Autoencoders / VAEs / Flujos Normalizadores, cálculo del **tensor métrico pullback** $g_z = J_f(z)^T J_f(z)$ del decodificador en PyTorch y geodésicas latentes (extensión directa de `S10`).

### Etapa 4: Neurociencia Computacional
* **M13 — Geometría de la Excitabilidad Neuronal (*Izhikevich: Dynamical Systems in Neuroscience*, Caps. 1–7):**
  - Retratos fase $(V, u)$, ceroclinas (*nullclines*), ciclos límite y las 4 bifurcaciones fundamentales de disparo neuronal (Saddle-Node, SNIC, Supercritical/Subcritical Andronov-Hopf), contrastando flujos disipativos con flujos hamiltonianos conservativos de `M06`.
* **M14 — Codificación, Plasticidad Sináptica y Atractores (*Dayan & Abbott: Theoretical Neuroscience*, Caps. 1–3, 7–9):**
  - Curvas de sintonía y **métrica de información de Fisher** (puente con `S10` y `S42`), reglas de Hebb y Oja (PCA biológico), plasticidad dependiente de tiempos de disparo (`STDP`), aprendizaje por refuerzo dopaminérgico (`TD-error`) y atractores continuos en anillo $S^1$ / toro $T^2$ (*grid cells*).
* **Capstone Fase II:** Entrenar una RNN para *path integration* 2D y verificar topológicamente la emergencia de una variedad toroidal $T^2$ en sus estados ocultos.
