# Convenciones Matemáticas, Signos y Notación Unificada

**Propósito:** Evitar colisiones notacionales entre los 11 textos base del programa y las notas de referencia (`Metodos Matemáticos 1` y `Análisis Matemático II`). Toda lectura, diapositiva, tarea y laboratorio debe adherirse estrictamente a este diccionario.

---

## 1. Teoría de Grupos y Acciones (Carter vs. García Ariza)

| Concepto | Convención Oficial del Proyecto | Contraste con Bibliografía |
| :--- | :--- | :--- |
| **Orden de composición** | **Derecha a izquierda** para funciones, permutaciones, matrices y compuertas cuánticas: $(f \circ g)(x) = f(g(x))$, $(1\,2)(2\,3) = (1\,2\,3)$, $(R_2 R_1)\vec{v} = R_2(R_1\vec{v})$, $U_2 U_1 \ket{\psi}$. | Igual a García Ariza (`Simetrías/05`) y Nielsen & Chuang. Carter (*Visual Group Theory*) a veces lee palabras de izquierda a derecha: en clase traducimos explícitamente toda secuencia de Carter a acción izquierda sobre vértices/vectores. |
| **Grafos de Cayley** | Seguir la flecha de color $g$ desde el vértice $x$ representa la acción izquierda $x \mapsto g \cdot x$. | Mantiene compatibilidad directa entre caminos en el grafo y productos matriciales $G x$. |
| **Grupos finitos estándar** | $\Cyc_n$: grupo cíclico de orden $n$ (notación multiplicativa). $\Z_n = \Z/n\Z$: grupo cíclico aditivo módulo $n$. $\Dih_n$: grupo diédrico de simetrías del $n$-ágono regular (**orden $2n$**). $\Sym_n$: grupo simétrico de orden $n!$. $\Alt_n$: grupo alternante. | En algunos textos de álgebra $D_{2n}$ denota orden $2n$; aquí fijamos **$\Dih_n$ = orden $2n$** (como Carter) y se declara en el primer uso. |
| **Signo de permutaciones** | $\sgn: \Sym_n \to \{+1, -1\}$ homomorfismo de paridad; conectado directamente con el símbolo de Levi-Civita $\epsilon_{i_1 \dots i_n}$. | Unifica `Carter` con `Modulo_00` (Semana 02). |

---

## 2. Álgebra Lineal, Cuaterniones y Análisis en $\R^n$

1. **Espacio Afín y Transformaciones:**
   - Par afín $(A, V, +)$ con traslación libre y transitiva: $Q - P \in V$.
   - **Transformaciones activas por defecto:** $\vec{v}' = R\vec{v}$ rota el objeto físico respecto a ejes fijos; cuando se use punto de vista pasivo (cambio de base), se indicará explícitamente ($[v'] = R^T[v]$).
   - **Alerta frente a Kai S. Lam (*Classical Mechanics*, Cap. 1, Ecs. 1.6–1.10):** Lam introduce rotaciones inicialmente en forma *pasiva* sobre la base ($e_i = a_i{}^j e'_j$), coloca en $(a_j{}^i)$ el índice *inferior* como fila y el *superior* como columna, y multiplica vectores fila por la izquierda. En este programa mantenemos siempre el **punto de vista activo sobre vectores columna** ($\vec{v}' = A\vec{v}$), con índice superior como fila e índice inferior como columna ($A^i{}_j$).
2. **Derivada Total y Matriz Jacobiana (Pérez de la Rosa):**
   - Para $f: U \subseteq \R^n \to \R^m$ diferenciable en $a \in U$, la derivada $Df(a): \R^n \to \R^m$ es la **aplicación lineal** que aproxima localmente a $f$:
     $$f(a + h) = f(a) + Df(a)\,h + o(\|h\|), \qquad \bigl(Df(a)\bigr)^i{}_j = \left.\frac{\partial f^i}{\partial x^j}\right|_a.$$
   - Regla de la cadena: $D(g \circ f)(a) = Dg(f(a))\,Df(a)$.
3. **Complejos y Cuaterniones como Matrices $2\times 2$ (García Ariza):**
   - **Complejos ($\C$):**
     $$z = a + ib \;\longleftrightarrow\; M(z) = \begin{pmatrix} a & -b \\ b & a \end{pmatrix}, \qquad \det M(z) = |z|^2, \qquad M(z)^T = M(\bar{z}).$$
     En particular, $\U(1) = \{z \in \C : |z|=1\} \cong \SO(2)$.
   - **Cuaterniones ($\Quat$):** Base $\{1, i, j, k\}$ con $i^2 = j^2 = k^2 = ijk = -1$. Escribiendo $q = z + jw$ ($z, w \in \C$):
     $$q = z + jw \;\longleftrightarrow\; N(z, w) = \begin{pmatrix} z & -\bar{w} \\ w & \bar{z} \end{pmatrix}, \qquad N^\dagger N = (|z|^2 + |w|^2)I = (\det N)\,I.$$
   - **Acción adjunta $\SU(2) \to \SO(3)$:** $\R^3$ se encaja como cuaterniones imaginarios puros ($u = u_1 i + u_2 j + u_3 k \leftrightarrow P \in \mathfrak{su}(2)$ con $\Tr(P)=0, P^\dagger = -P$), y un cuaternión unitario $U \in \SU(2)$ rota mediante cambio de base unitario: $P' = U^\dagger P U$ (en física cuántica equivale a la representación de espín $1/2$ con matrices hermíticas de Pauli $\sigma_a$ mediante $H_{\vec{u}} = \vec{u}\cdot\vec{\sigma} = iP$).

---

## 3. Cálculo Exterior, Hodge y Electromagnetismo Pre-Métrico

1. **Vectores Tangentes y 1-Formas:**
   - Base coordenada de $T_p\Manifold$: $\left.\frac{\partial}{\partial x^i}\right|_p \equiv \partial_i$. Base dual de $T^*_p\Manifold$: $\{\extd x^i\}$ con $\extd x^i(\partial_j) = \delta^i{}_j$.
   - Isomorfismos musicales inducidos por la métrica $g_{ij}$: $(v^\flat)_i = g_{ij}v^j$, $(\alpha^\sharp)^i = g^{ij}\alpha_j$, $\nabla f = (\extd f)^\sharp$.
2. **Producto Cuña y Evaluación Bilineal (Sin Factores $1/k!$):**
   - Para 1-formas $\alpha, \beta$ y vectores $u, v$:
     $$(\alpha \wedge \beta)(u, v) = \alpha(u)\beta(v) - \alpha(v)\beta(u).$$
     En coordenadas cartesianas de $\R^2$: $(\extd x \wedge \extd y)(u, v) = u^x v^y - u^y v^x$, representada matricialmente por $J_0 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
   - En general para $k$ 1-formas: $(\alpha^1 \wedge \dots \wedge \alpha^k)(v_1, \dots, v_k) = \det\bigl[\alpha^i(v_j)\bigr]$ (convención de Spivak / Bachman / Fortney). En particular, para cualquier transformación lineal $A: V \to V$ ($\dim V = n$) y $\phi \in \Lambda^n(V^*)$, el *pullback* satisface la definición intrínseca de determinante $A^*\phi = (\det A)\,\phi$ (**Lam**, Cap. 2, Ec. 2.47).
   - **Alerta frente a Kai S. Lam (Cap. 2 y Cap. 39, Ec. 39.3):** Lam incluye un factor $\frac{1}{r!}$ al evaluar $r$-formas sobre vectores, por ejemplo $(\alpha \wedge \beta)(\xi, \eta) = \frac{1}{2}\bigl(\alpha(\xi)\beta(\eta) - \alpha(\eta)\beta(\xi)\bigr)$. Al traducir desarrollos de Lam a este curso se omite el factor $\frac{1}{k!}$.
3. **Derivada Exterior y Contracción:**
   - $\extd(\alpha \wedge \beta) = \extd\alpha \wedge \beta + (-1)^{\deg\alpha}\,\alpha \wedge \extd\beta$, con $\extd^2 = 0$.
   - Contracción interior: $(\iprod_X \omega)(Y_1, \dots, Y_{k-1}) = \omega(X, Y_1, \dots, Y_{k-1})$.
   - Fórmula mágica de Cartan: $\Lie_X \omega = \extd(\iprod_X \omega) + \iprod_X(\extd\omega)$.
   - **Marcos móviles y conexión gauge clásica (Lam Caps. 4, 9, 24):** Para un marco móvil $\vec{e}' = g\,\vec{e}$ con $\extd\vec{e} = \omega\,\vec{e}$, la matriz de 1-formas de conexión transforma como $\omega' = (\extd g)g^{-1} + g\,\omega\,g^{-1}$ (si el marco es ortonormal, $\omega^T = -\omega$).
4. **Estrella de Hodge ($\hodge$):**
   - Definida en dimensión $n$ por $\alpha \wedge \hodge\beta = \langle \alpha, \beta \rangle_g\,\mathrm{vol}_g$, donde $\mathrm{vol}_g = \sqrt{|\det g|}\,\extd x^1 \wedge \dots \wedge \extd x^n$.
   - En $\R^2$ euclidiano: $\hodge\extd x = \extd y$, $\hodge\extd y = -\extd x$ ($\hodge^2 = -1$ en 1-formas).
   - En $\R^3$ euclidiano: $\hodge\extd x = \extd y \wedge \extd z$ (cíclico) y $\hodge^2 = +\id$ en todas las $k$-formas.
5. **Electromagnetismo Pre-Métrico (Burke + Hehl & Obukhov):**
   - **Signatura del espacio-tiempo de Minkowski** (cuando se introduzca la métrica al final de M05): $(-, +, +, +)$ (convención relativista estándar en geometría diferencial).
   - **Formas ordinarias** (orientación interna): potencial 1-forma $A$, fuerza de campo 2-forma $F = \extd A$. Ley homogénea libre de métrica: $\extd F = 0$.
   - **Formas torcidas / impares** (orientación externa, denotadas con tilde `\twform{...}`): excitación electromagnética 2-forma torcida $\twform{G}$, corriente eléctrica 3-forma torcida $\twform{J}$. Ley inhomogénea libre de métrica: $\extd\twform{G} = \twform{J}$.
   - **Relación constitutiva del vacío** (donde entra la métrica): $\twform{G} = \hodge F$ (con unidades geométricas $c=1, \varepsilon_0=\mu_0=1$ en desarrollos teóricos, indicando explícitamente factores SI cuando se resuelvan ejemplos físicos).

---

## 4. Mecánica Clásica Simpléctica (Arnold / José & Saletan vs. Lam)

| Objeto | Convención Oficial | Notas de Coherencia |
| :--- | :--- | :--- |
| **1-forma de Liouville** | $\canform = \sum_{i=1}^n p_i\,\extd q^i$ | Vive en el fibrado cotangente $\TstarQ$. |
| **2-forma simpléctica** | $\sympform = -\extd\canform = \sum_{i=1}^n \extd q^i \wedge \extd p_i$ | Matriz simpléctica canónica en base $(q, p)$: $J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$. *Ojo con Lam (Cap. 39, Ec. 39.1):* define $\omega_{\text{Lam}} = \extd p_i \wedge \extd q^i = -\sympform$ (además del factor $\frac{1}{2}$ en evaluación); aquí fijamos el signo de Arnold para que $\sympform = \extd q \wedge \extd p$ coincida en $\R^2$ con la orientación $\extd x \wedge \extd y$. |
| **Campo hamiltoniano $X_H$** | $\iprod_{X_H}\sympform = \extd H$ | Produce exactamente $\dot{q}^i = \frac{\partial H}{\partial p_i}$, $\dot{p}_i = -\frac{\partial H}{\partial q^i}$. |
| **Corchete de Poisson** | $\poisson{f}{g} \equiv \sympform(X_f, X_g) = X_f[g] = -X_g[f]$ | En coordenadas canónicas: $\sum_i \left(\frac{\partial f}{\partial q^i}\frac{\partial g}{\partial p_i} - \frac{\partial f}{\partial p_i}\frac{\partial g}{\partial q^i}\right)$, y $\dot{f} = \poisson{f}{H}$. |
| **1-forma de Poincaré-Cartan** | $\poincarecartan = \sum_{i=1}^n p_i\,\extd q^i - H(q, p, t)\,\extd t$ | Las trayectorias físicas pertenecen al núcleo $\iprod_{\dot{\gamma}}(\extd\poincarecartan) = 0$. |

---

## 5. Teoría Cuántica e Información Cuántica

1. **Producto Interno y Notación de Dirac:**
   - $\braket{\psi}{\phi}$ es **lineal en el segundo argumento ($\ket{\phi}$)** y **conjugado-lineal en el primero ($\bra{\psi}$)**.
   - Para operador $A$, su adjunto hermítico $A^\dagger$ cumple $\braket{\psi}{A\phi} = \braket{A^\dagger \psi}{\phi}$.
2. **Esfera de Bloch y Qubits:**
   - $\ket{0} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ corresponde al polo Norte ($+z$) de la esfera de Bloch; $\ket{1} = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ al polo Sur ($-z$).
   - Estado puro parametrizado: $\ket{\psi(\theta, \phi)} = \cos(\theta/2)\ket{0} + e^{i\phi}\sin(\theta/2)\ket{1}$.
   - Estado mixto (matriz de densidad): $\rho = \frac{1}{2}(I + \vec{r}\cdot\vec{\sigma})$ con $\|\vec{r}\| \le 1$.
3. **Fases Geométricas (Lam):**
   - Ecuación de Schrödinger: $i\hbar\frac{\extd}{\extd t}\ket{\psi} = H\ket{\psi}$ (en unidades de información cuántica se fija $\hbar = 1$ indicándolo explícitamente).
   - **Conexión de Berry (1-forma real):** $A = i\braket{\psi(R)}{\extd\psi(R)}$.
   - **Curvatura de Berry (2-forma):** $F = \extd A$, con fase geométrica $\gamma(C) = \oint_C A = \iint_\Sigma F$.

---

## 6. Macros Obligatorias en `Common/course_macros.sty`

| Dominio | Usar siempre | Nunca escribir a mano |
| :--- | :--- | :--- |
| Conjuntos | `\R`, `\C`, `\Z`, `\N`, `\Q`, `\Quat`, `\CP^n`, `\RiemannSphere` | `\mathbb{R}`, `\mathbf{R}` |
| Grupos | `\Cyc_n`, `\Dih_n`, `\Sym_n`, `\SO(3)`, `\SU(2)`, `\U(1)`, `\SE(3)`, `\Sp(2n)` | `\text{SO}(3)`, `SO(3)` inconsistente |
| Cartan & Hodge | `\extd`, `\iprod_X`, `\Lie_X`, `\hodge`, `\pb`, `\pf`, `\flatm`, `\sharpm` | `d` en itálicas para diferencial exterior (`d\omega`), `*` para Hodge |
| EM Pre-Métrico | `\twform{G}`, `\twform{J}` | Símbolos ad hoc distintos en cada semana |
| Simpléctica | `\canform`, `\sympform`, `\poincarecartan`, `\poisson{f}{g}` | `\{f, g\}` sin `\left...\right` |
| Cuántica | `\ket{\psi}`, `\bra{\phi}`, `\braket{\psi}{\phi}`, `\ketbra{\psi}{\psi}`, `\ox`, `\Tr` | `|0>`, `\langle\psi|\phi\rangle` manual |
| Énfasis | `\eqbox{...}`, `\term{...}`, `\termb{...}` | `\boxed{...}` |
