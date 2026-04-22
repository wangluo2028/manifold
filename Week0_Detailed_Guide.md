# Phase 0 详细阅读与练习指南（2026-04-22 起）

> **目标**：将 Tu 第1–2章的感性知识升级为严格可操作的工具箱。本文档按日拆解，包含定义、证明框架、计算细节与常见误区。

---

## 周三 4/22：光滑函数的局部分析 —— 从方向导数到导子

### 上午精读：§1.1–§2.3

#### 1. $C^\infty$ vs 解析函数（§1.1）

**核心事实**：光滑性 $\neq$ 解析性。解析函数要求在一点的 Taylor 级数在该点某邻域内收敛到函数本身，而光滑函数只要求各阶导数存在且连续。

**必会例子**：
$$
f(x) = \begin{cases} e^{-1/x^2}, & x > 0 \\ 0, & x \le 0 \end{cases}
$$
**验证步骤**：
1. 对 $x>0$，用归纳法证明 $f^{(n)}(x) = P_n(1/x) e^{-1/x^2}$，其中 $P_n$ 为多项式。
2. 证明 $\lim_{x\to 0^+} f^{(n)}(x) = 0$（指数衰减快于任何多项式增长）。
3. 由此 $f^{(n)}(0) = 0$ 对所有 $n$ 成立，故 Taylor 级数为 $0 \neq f(x)$（当 $x>0$）。

**直觉**：光滑函数可以在一点处"平坦"到任意阶，却不恒为零；解析函数不允许这种局部平坦除非恒为零。

#### 2. Taylor 定理带积分余项（§1.2）

**定理（单变量）**：若 $f\in C^{k+1}(I)$，则
$$
f(x) = \sum_{j=0}^k \frac{f^{(j)}(x_0)}{j!}(x-x_0)^j + \int_{x_0}^x \frac{f^{(k+1)}(t)}{k!}(x-t)^k\,dt.
$$

**多变量版本**：对 $f\in C^\infty(U)$，$U\subset\mathbb{R}^n$ 凸，$p\in U$，
$$
f(x) = \sum_{|\alpha|\le k} \frac{D^\alpha f(p)}{\alpha!}(x-p)^\alpha + R_{k+1}(x),
$$
其中余项 $R_{k+1}(x)$ 可写成类似于单变量积分余项的形式。

**为什么重要**：这是证明"导子由坐标函数上的作用唯一确定"的关键工具。

#### 3. 方向导数的局限（§2.1）

在 $\mathbb{R}^n$ 中，方向导数 $D_v f = \lim_{t\to 0} \frac{f(p+tv)-f(p)}{t}$ 的定义依赖两点：
- 向量加法 $p+tv$（需要 $\mathbb{R}^n$ 的线性结构）；
- 直线 $t\mapsto p+tv$（需要 $\mathbb{R}^n$ 的仿射结构）。

**推广困境**：一般流形没有全局线性结构，无法定义 $p+tv$。因此我们需要一个不依赖加法结构的切向量定义。

#### 4. 函数芽（Germ，§2.2）

**定义**：在 $p\in\mathbb{R}^n$ 处，两个光滑函数 $f,g$ 称为**等价**，若存在 $p$ 的邻域 $U$ 使得 $f|_U = g|_U$。等价类记为 $[f]_p$ 或 $f$（当上下文明确时），称为 $f$ 在 $p$ 处的**芽**。

**芽的环结构**：$C^\infty_p(\mathbb{R}^n)$ 是所有芽的集合，配备加法和乘法成为**局部环**（local ring），其唯一极大理想为 $\mathfrak{m}_p = \{[f]_p : f(p)=0\}$。

**为什么引入芽**：导子 $D$ 只关心函数在 $p$ 附近的局部行为，因此自然定义在芽的环上而非全局函数环上。

#### 5. 导子（Derivation，§2.3）—— 核心定义

**定义**：$p$ 点处的一个**导子**是一个线性映射 $D: C^\infty_p(\mathbb{R}^n) \to \mathbb{R}$，满足**Leibniz 法则**：
$$
D(fg) = D(f) \cdot g(p) + f(p) \cdot D(g), \quad \forall f,g\in C^\infty_p(\mathbb{R}^n).
$$
所有导子构成向量空间，记为 $\mathcal{D}_p(\mathbb{R}^n)$。

**关键性质**：
1. **常数为零**：$D(c) = 0$ 对任意常数 $c$。证明：取 $f=g=1$，则 $D(1) = 2D(1)$，故 $D(1)=0$，再由线性性得 $D(c)=cD(1)=0$。
2. **局部性**：若 $f$ 在 $p$ 的某邻域内为 $0$，则 $D(f)=0$。这与芽的引入一致。

#### 6. 导子 = 方向导数（§2.3 核心定理）

**定理**：$T_p(\mathbb{R}^n) \cong \mathcal{D}_p(\mathbb{R}^n)$，其中 $T_p(\mathbb{R}^n)$ 是几何切空间（曲线等价类），同构由 $v \mapsto D_v$ 给出，$D_v(f) = \left.\frac{d}{dt}\right|_{t=0} f(p+tv)$。

**证明框架**：
1. **映射定义**：对 $v\in T_p(\mathbb{R}^n)$，定义 $D_v(f) = \sum v^i \frac{\partial f}{\partial x^i}(p)$。验证 $D_v$ 满足线性性和 Leibniz 法则，故 $D_v\in\mathcal{D}_p$。
2. **单射**：若 $D_v = 0$，则对所有 $f$ 有 $\sum v^i \frac{\partial f}{\partial x^i}(p) = 0$。取 $f(x)=x^j$，得 $v^j=0$，故 $v=0$。
3. **满射**：设 $D\in\mathcal{D}_p$。对任意 $f$，由 Taylor 定理（一阶）：
   $$
   f(x) = f(p) + \sum (x^i-p^i)g_i(x), \quad g_i(p) = \frac{\partial f}{\partial x^i}(p).
   $$
   应用 $D$：$D(f) = D(f(p)) + \sum D(x^i-p^i)\cdot g_i(p) + \sum (p^i-p^i)D(g_i) = \sum D(x^i)\frac{\partial f}{\partial x^i}(p)$。
   令 $v^i = D(x^i)$，则 $D = D_v$。
4. **维数**：$\dim\mathcal{D}_p = n$，基为 $\left\{\left.\frac{\partial}{\partial x^1}\right|_p, \dots, \left.\frac{\partial}{\partial x^n}\right|_p\right\}$，对应 $\left\{\left.\frac{\partial}{\partial x^i}\right|_p(f) = \frac{\partial f}{\partial x^i}(p)\right\}$。

**核心结论**：导子定义完全不需要 $p+tv$ 这种线性结构，只依赖芽环 $C^\infty_p$ 的代数结构。因此它可以**不加修改地推广到任意光滑流形**：对 $p\in M$，定义 $T_pM = \mathcal{D}_p(M)$ 为所有导子 $D: C^\infty_p(M)\to\mathbb{R}$ 的空间。这就是**内蕴切空间**。

---

### 晚间练习

**必做题 1**：验证 $D(x^2y)$ 在 $p=(1,2)$ 处沿 $v=(3,-1)$ 的值，分别用方向导数公式和导子公式计算，确认结果一致。

**必做题 2**：证明若 $D: C^\infty_p \to \mathbb{R}$ 线性且满足 Leibniz 法则，则 $D$ 自动满足局部性（即 $f|_U=0$ 蕴含 $D(f)=0$）。

**思考**：设 $M$ 为抽象流形（没有嵌入任何欧氏空间），你如何向一个学过多元微积分的人解释"$M$ 在 $p$ 点的切向量"？（答案：想象你在 $M$ 上观察一个函数 $f$，切向量就是告诉你 $f$ 在 $p$ 点沿该方向的变化率的一个"探测器"。）

---

## 周四 4/23：多重线性代数 —— 楔积与坐标变换

### 上午精读：§3–§4

#### 1. 对偶空间与余切向量

**定义**：$V$ 是 $\mathbb{R}$ 上 $n$ 维向量空间，$V^* = \{\alpha: V\to\mathbb{R} \mid \alpha \text{ 线性}\}$ 称为**对偶空间**。

**自然配对**：$\langle \alpha, v \rangle = \alpha(v)$，$\alpha\in V^*$，$v\in V$。

**基变换**：设 $\{e_1,\dots,e_n\}$ 为 $V$ 的基，**对偶基** $\{\alpha^1,\dots,\alpha^n\}\subset V^*$ 满足 $\alpha^i(e_j) = \delta^i_j$。任意 $\alpha\in V^*$ 可写为 $\alpha = \sum \alpha(e_i)\alpha^i$。

**切空间与余切空间**：$T_p(\mathbb{R}^n)$ 的基是 $\left\{\left.\frac{\partial}{\partial x^i}\right|_p\right\}$，其对偶基记为 $\{dx^i|_p\}$，满足 $dx^i|_p\left(\left.\frac{\partial}{\partial x^j}\right|_p\right) = \delta^i_j$。

#### 2. 交错 k-线性函数（§3）

**定义**：$f: V^k \to \mathbb{R}$ 称为**k-线性**（或**多重线性**），若对每个变量都线性。若对任意 $i<j$ 有
$$
f(\dots, v_i, \dots, v_j, \dots) = -f(\dots, v_j, \dots, v_i, \dots),
$$
则称 $f$ 是**交错的**（alternating）。

**交错 k-线性函数空间**：记为 $A_k(V)$ 或 $\Lambda^k(V^*)$（若将 $V$ 等同于 $T_pM$，则这是**k-余向量**空间）。

**维数公式**：$\dim \Lambda^k(V^*) = \binom{n}{k}$。特别地，$\Lambda^n(V^*)$ 是 1 维的，$\Lambda^k(V^*) = 0$ 对 $k>n$。

**基构造**：设 $\{\alpha^1,\dots,\alpha^n\}$ 为 $V^*$ 的基，则
$$
\left\{\alpha^{i_1}\wedge\cdots\wedge\alpha^{i_k} : 1\le i_1 < \cdots < i_k \le n\right\}
$$
构成 $\Lambda^k(V^*)$ 的基，其中 $\wedge$ 是**楔积**。

#### 3. 楔积（Wedge Product，§3）

**代数定义**：对 $\alpha\in\Lambda^k(V^*)$，$\beta\in\Lambda^l(V^*)$，楔积 $\alpha\wedge\beta\in\Lambda^{k+l}(V^*)$ 定义为
$$
(\alpha\wedge\beta)(v_1,\dots,v_{k+l}) = \frac{1}{k!l!}\sum_{\sigma\in S_{k+l}} (\text{sgn}\,\sigma)\,\alpha(v_{\sigma(1)},\dots,v_{\sigma(k)})\beta(v_{\sigma(k+1)},\dots,v_{\sigma(k+l)}).
$$

**基本性质**：
1. **反交换性**：$\alpha\wedge\beta = (-1)^{kl}\beta\wedge\alpha$。
2. **结合性**：$(\alpha\wedge\beta)\wedge\gamma = \alpha\wedge(\beta\wedge\gamma)$。
3. **幂零性**：若 $\alpha\in\Lambda^k(V^*)$ 且 $k$ 为奇数，则 $\alpha\wedge\alpha = 0$。（注意：若 $k$ 为偶数，$\alpha\wedge\alpha$ 一般不为零！）

**计算规则**：
- $dx\wedge dy = -dy\wedge dx$。
- $dx\wedge dx = 0$。
- $(dx\wedge dy)\wedge dz = dx\wedge dy\wedge dz = -dy\wedge dx\wedge dz$。

#### 4. 坐标变换中的形式 pullback（§4 预览）

设坐标变换 $\phi: (x^1,\dots,x^n) \mapsto (y^1,\dots,y^n)$，则
$$
dy^j = \sum_{i=1}^n \frac{\partial y^j}{\partial x^i}\,dx^i.
$$
对 k-形式，将每个 $dy^j$ 替换为上式，展开后利用楔积性质化简。

**关键技巧**：写成矩阵 Jacobi 形式。设 $dx = (dx^1,\dots,dx^n)^T$，$dy = J\,dx$，其中 $J = \left(\frac{\partial y^j}{\partial x^i}\right)$。则
$$
dy^1\wedge\cdots\wedge dy^n = (\det J)\,dx^1\wedge\cdots\wedge dx^n.
$$
这就是**体积元的变换公式**，是积分变量替换的代数源头。

---

### 下午计算：手把手坐标变换

#### 例题：柱坐标下的 2-形式变换

柱坐标：$x = r\cos\theta$，$y = r\sin\theta$，$z = z$。

**步骤 1：计算微分**
$$
dx = \cos\theta\,dr - r\sin\theta\,d\theta, \quad dy = \sin\theta\,dr + r\cos\theta\,d\theta, \quad dz = dz.
$$

**步骤 2：计算 $dx\wedge dy$**
$$
\begin{aligned}
dx\wedge dy &= (\cos\theta\,dr - r\sin\theta\,d\theta)\wedge(\sin\theta\,dr + r\cos\theta\,d\theta) \\
&= \cos\theta\sin\theta\,dr\wedge dr + r\cos^2\theta\,dr\wedge d\theta - r\sin^2\theta\,d\theta\wedge dr - r^2\sin\theta\cos\theta\,d\theta\wedge d\theta \\
&= 0 + r\cos^2\theta\,dr\wedge d\theta + r\sin^2\theta\,dr\wedge d\theta + 0 \\
&= r\,dr\wedge d\theta.
\end{aligned}
$$
注意 $d\theta\wedge dr = -dr\wedge d\theta$，且 $dr\wedge dr = d\theta\wedge d\theta = 0$。

**结果**：$dx\wedge dy = r\,dr\wedge d\theta$。这正是极坐标面积元 $r\,dr\,d\theta$ 的楔积版本。

#### 练习：球坐标下的体积形式

球坐标：$x = r\sin\phi\cos\theta$，$y = r\sin\phi\sin\theta$，$z = r\cos\phi$。

**目标**：验证 $dx\wedge dy\wedge dz = r^2\sin\phi\,dr\wedge d\theta\wedge d\phi$。

**提示**：
1. 先算 $dx, dy, dz$ 用 $dr, d\theta, d\phi$ 表示。
2. 利用 $dx\wedge dy\wedge dz = (\det J)\,dr\wedge d\theta\wedge d\phi$，其中 $J$ 是变换的 Jacobi 矩阵。
3. 计算行列式：$\det J = r^2\sin\phi$。

---

### 晚间练习

**必做题 1**：设 $\alpha = dx + 2dy$，$\beta = dy - dz$ 为 $\mathbb{R}^3$ 上的 1-形式。计算 $\alpha\wedge\beta$、$\alpha\wedge\alpha$、$\beta\wedge\beta$。

**答案框架**：
- $\alpha\wedge\beta = (dx+2dy)\wedge(dy-dz) = dx\wedge dy - dx\wedge dz + 2dy\wedge dy - 2dy\wedge dz = dx\wedge dy - dx\wedge dz - 2dy\wedge dz$。
- $\alpha\wedge\alpha = 0$（1-形式楔积自身为零）。
- $\beta\wedge\beta = 0$。

**必做题 2**：设 $\omega = dx\wedge dy + dy\wedge dz + dz\wedge dx$ 为 $\mathbb{R}^3$ 上的 2-形式。求 $\omega\wedge dx$。

**答案框架**：$
\omega\wedge dx = dx\wedge dy\wedge dx + dy\wedge dz\wedge dx + dz\wedge dx\wedge dx = 0 + dy\wedge dz\wedge dx + 0 = dx\wedge dy\wedge dz$。
（注意：$dy\wedge dz\wedge dx = dx\wedge dy\wedge dz$ 需要两次交换。）

**必做题 3**：在 $\mathbb{R}^2$ 中从直角坐标 $(x,y)$ 到极坐标 $(r,\theta)$，将 1-形式 $\omega = x\,dx + y\,dy$ 用 $r,\theta$ 表示。

**答案**：$\omega = r\,dr$。（验证：$x\,dx + y\,dy = r\cos\theta(\cos\theta\,dr - r\sin\theta\,d\theta) + r\sin\theta(\sin\theta\,dr + r\cos\theta\,d\theta) = r\,dr$。）

---

## 周五 4/24：流形的严格定义与单位分解

### 上午精读：§5–§6

#### 1. 拓扑流形（Topological Manifold，§5）

**定义**：一个**n 维拓扑流形** $M$ 是满足以下条件的拓扑空间：
1. **Hausdorff**：任意两点有不交的开邻域。
2. **第二可数**：拓扑有可数的基。
3. **局部欧氏**：每点 $p\in M$ 有开邻域 $U$ 同胚于 $\mathbb{R}^n$ 的开子集。

**为什么需要 Hausdorff**：否则可能出现"双点"等病态现象，导致极限不唯一。
**为什么需要第二可数**：保证仿紧性（paracompactness），从而单位分解存在。

#### 2. 图册与光滑结构（§5）

**坐标卡（Chart）**：二元组 $(U,\phi)$，其中 $U\subset M$ 开，$\phi: U\to \mathbb{R}^n$ 是同胚到像集的同胚映射。

**图册（Atlas）**：一族坐标卡 $\{(U_\alpha,\phi_\alpha)\}$ 使得 $\bigcup_\alpha U_\alpha = M$。

**转移映射（Transition Map）**：对 $U_\alpha\cap U_\beta \neq \emptyset$，映射
$$
\phi_\beta\circ\phi_\alpha^{-1}: \phi_\alpha(U_\alpha\cap U_\beta) \to \phi_\beta(U_\alpha\cap U_\beta)
$$
是 $\mathbb{R}^n$ 开子集之间的同胚。

**光滑图册（Smooth Atlas）**：图册中所有转移映射都是**光滑的**（$C^\infty$）。

**极大图册（Maximal Atlas）**：一个光滑图册若包含所有与它相容的坐标卡，则称为**极大的**。一个**光滑结构**就是一个极大图册。

**光滑流形**：拓扑流形配备一个光滑结构。

#### 3. 验证光滑结构良定义的模板

要验证某图册定义了一个光滑结构，需要：
1. 坐标卡覆盖 $M$。
2. 任意两个坐标卡的转移映射是光滑的。
3. （可选，但重要）极大化：将该图册扩展为包含所有相容坐标卡的极大图册。

#### 4. $S^n$ 的光滑结构（必会例子）

**坐标卡**：用**球极投影**（stereographic projection）。设 $N = (0,\dots,0,1)$ 为北极，$S = (0,\dots,0,-1)$ 为南极。
- $U_1 = S^n\setminus\{N\}$，$\phi_1: U_1\to\mathbb{R}^n$ 为从北极投影。
- $U_2 = S^n\setminus\{S\}$，$\phi_2: U_2\to\mathbb{R}^n$ 为从南极投影。

**转移映射**：在赤道 $S^{n-1}$ 上（即 $x^{n+1}=0$），$\phi_2\circ\phi_1^{-1}(y) = y/|y|^2$（反演变换），这是光滑的（在 $\mathbb{R}^n\setminus\{0\}$ 上）。

**要点**：两个坐标卡足够覆盖 $S^n$，转移映射是有理函数，光滑性显然。

#### 5. $\mathbb{R}P^n$ 的光滑结构（必会例子）

**定义**：$\mathbb{R}P^n = (\mathbb{R}^{n+1}\setminus\{0\})/\sim$，其中 $x\sim\lambda x$（$\lambda\in\mathbb{R}\setminus\{0\}$）。等价类记为 $[x^0:\cdots:x^n]$（齐次坐标）。

**坐标卡**：对 $i=0,\dots,n$，令
$$
U_i = \{[x^0:\cdots:x^n] : x^i \neq 0\}.
$$
坐标映射 $\phi_i: U_i\to\mathbb{R}^n$ 为
$$
\phi_i([x^0:\cdots:x^n]) = \left(\frac{x^0}{x^i},\dots,\widehat{\frac{x^i}{x^i}},\dots,\frac{x^n}{x^i}\right),
$$
即去掉第 $i$ 个分量并除以 $x^i$。

**转移映射验证**：在 $U_i\cap U_j$ 上，设 $i<j$。对 $[x]\in U_i\cap U_j$，有 $x^i\neq 0$ 且 $x^j\neq 0$。则
$$
\phi_j\circ\phi_i^{-1}(y^1,\dots,y^n) = \left(\frac{y^1}{y^j},\dots,\frac{1}{y^j},\dots,\frac{y^n}{y^j}\right),
$$
其中 $y^j = x^j/x^i$。这是有理函数，分母 $y^j = x^j/x^i \neq 0$（因为在 $U_j$ 上 $x^j\neq 0$）。故转移映射光滑。

#### 6. 单位分解（Partition of Unity，§6）

**定义**：设 $\{U_\alpha\}$ 为 $M$ 的开覆盖。一族光滑函数 $\{\rho_\alpha: M\to[0,1]\}$ 称为**从属于** $\{U_\alpha\}$ 的**单位分解**，如果：
1. **局部有限**：每点 $p\in M$ 有邻域只与有限个 $\text{supp}\,\rho_\alpha$ 相交。
2. **支撑包含**：$\text{supp}\,\rho_\alpha \subset U_\alpha$。
3. **和为一**：$\sum_\alpha \rho_\alpha(p) = 1$ 对所有 $p\in M$。

**存在性定理**：任意光滑流形的任意开覆盖都存在从属于它的单位分解。

**证明思路**：
1. 利用第二可数性，将开覆盖约化为**可数**且**局部有限**的开覆盖 $\{V_i\}$。
2. 在每个 $V_i$ 上构造 bump 函数 $\psi_i\ge 0$，使得 $\psi_i > 0$ 在某紧子集 $K_i\subset V_i$ 上，且 $\{K_i\}$ 仍覆盖 $M$。
3. 定义 $\rho_i = \psi_i / \sum_j \psi_j$。由于局部有限性，分母在每点附近只有有限项非零，故分母是光滑的且恒正。

**关键作用**：单位分解是"局部到全局的胶水"。任何局部定义的对象（如局部光滑函数、局部向量场），只要在重叠处相容，就可以用单位分解粘成全局对象。

---

### 晚间练习

**必做题 1**：验证 $S^1$ 的两个坐标卡（北极投影和南极投影）的转移映射是光滑的。写出显式公式。

**答案框架**：$S^1\subset\mathbb{R}^2$，参数化为 $(\cos\theta,\sin\theta)$。
- 北极投影（去掉 $(0,1)$）：$\phi_N(\cos\theta,\sin\theta) = \frac{\cos\theta}{1-\sin\theta}$（$x$ 坐标投影到 $y=-1$）。
- 或用角度：$U_1 = S^1\setminus\{(1,0)\}$，$\phi_1(\cos\theta,\sin\theta) = \theta\in(0,2\pi)$；$U_2 = S^1\setminus\{(-1,0)\}$，$\phi_2(\cos\theta,\sin\theta) = \theta\in(-\pi,\pi)$。
- 转移映射：在 $U_1\cap U_2$（去掉两个点）上，$\phi_2\circ\phi_1^{-1}(\theta) = \theta$ 或 $\theta-2\pi$，视区域而定，都是光滑的。

**必做题 2**：在 $\mathbb{R}$ 上构造一个标准的 bump 函数 $\psi$，使得 $\psi(x)=1$ 对 $|x|\le 1$，$\psi(x)=0$ 对 $|x|\ge 2$，且 $0\le\psi\le 1$。

**构造提示**：
1. 令 $g(t) = e^{-1/t}$（$t>0$），$g(t)=0$（$t\le 0$）。这是光滑的。
2. 令 $h(t) = g(t)/(g(t)+g(1-t))$。则 $h(t)=0$ 对 $t\le 0$，$h(t)=1$ 对 $t\ge 1$，且 $0\le h\le 1$。
3. 令 $\psi(x) = h(2-|x|)$。

**必做题 3**：设 $M=S^1$，$U_1$ 为去掉东点的开半圆，$U_2$ 为去掉西点的开半圆。利用上面的 bump 函数思想，构造从属于 $\{U_1,U_2\}$ 的单位分解。

**答案框架**：
- 用角度 $\theta\in(-\pi,\pi]$ 参数化。
- 在 $U_1 = (-\pi,\pi)$ 上构造 $\psi_1(\theta)$，在 $\theta=\pm\pi$ 附近为零。
- 在 $U_2 = (0,2\pi)$（等价于 $(-\pi,0)\cup(0,\pi)$ 加上环绕）上构造 $\psi_2(\theta)$。
- 令 $\rho_1 = \psi_1/(\psi_1+\psi_2)$，$\rho_2 = \psi_2/(\psi_1+\psi_2)$。

---

## 周六 4/25：习题课 0 详解

### 习题课 0 三题完整解答框架

#### 题 1：坐标变换 —— $dx\wedge dy$ 的球坐标表示

**题目**：在 $\mathbb{R}^3$ 中，$x = r\sin\phi\cos\theta$，$y = r\sin\phi\sin\theta$，$z = r\cos\phi$。将 $dx\wedge dy$ 用 $(r,\theta,\phi)$ 表示。

**解答**：

步骤 1：计算 $dx$ 和 $dy$。
$$
\begin{aligned}
dx &= \sin\phi\cos\theta\,dr + r\cos\phi\cos\theta\,d\phi - r\sin\phi\sin\theta\,d\theta, \\
dy &= \sin\phi\sin\theta\,dr + r\cos\phi\sin\theta\,d\phi + r\sin\phi\cos\theta\,d\theta.
\end{aligned}
$$

步骤 2：展开 $dx\wedge dy$。由于 $dr\wedge dr = d\theta\wedge d\theta = d\phi\wedge d\phi = 0$，只需保留交叉项。

为简化计算，将 $dx, dy$ 视为关于 $(dr, d\phi, d\theta)$ 的线性组合：
$$
dx = a_1 dr + b_1 d\phi + c_1 d\theta, \quad dy = a_2 dr + b_2 d\phi + c_2 d\theta.
$$
其中
$$
\begin{aligned}
&a_1 = \sin\phi\cos\theta, &&b_1 = r\cos\phi\cos\theta, &&c_1 = -r\sin\phi\sin\theta, \\
&a_2 = \sin\phi\sin\theta, &&b_2 = r\cos\phi\sin\theta, &&c_2 = r\sin\phi\cos\theta.
\end{aligned}
$$

步骤 3：利用楔积的"行列式"性质。对 1-形式 $\alpha = \sum a_i dx^i$，$\beta = \sum b_j dx^j$，有
$$
\alpha\wedge\beta = \sum_{i<j} (a_i b_j - a_j b_i)\,dx^i\wedge dx^j.
$$
这恰好是二维子式的行列式。

计算各 2×2 子式：
- $dr\wedge d\phi$ 的系数：$a_1 b_2 - a_2 b_1 = r\sin\phi\cos\phi\cos\theta\sin\theta - r\sin\phi\cos\phi\sin\theta\cos\theta = 0$。
- $dr\wedge d\theta$ 的系数：$a_1 c_2 - a_2 c_1 = r\sin^2\phi\cos^2\theta + r\sin^2\phi\sin^2\theta = r\sin^2\phi$。
- $d\phi\wedge d\theta$ 的系数：$b_1 c_2 - b_2 c_1 = -r^2\sin\phi\cos\phi\sin\theta\cos\theta - r^2\sin\phi\cos\phi\sin\theta\cos\theta$... 重新算：
  $$
  b_1 c_2 = r\cos\phi\cos\theta \cdot r\sin\phi\cos\theta = r^2\sin\phi\cos\phi\cos^2\theta,
  $$
  $$
  b_2 c_1 = r\cos\phi\sin\theta \cdot (-r\sin\phi\sin\theta) = -r^2\sin\phi\cos\phi\sin^2\theta.
  $$
  所以 $b_1 c_2 - b_2 c_1 = r^2\sin\phi\cos\phi(\cos^2\theta + \sin^2\theta) = r^2\sin\phi\cos\phi$。

因此
$$
dx\wedge dy = r\sin^2\phi\,dr\wedge d\theta + r^2\sin\phi\cos\phi\,d\phi\wedge d\theta.
$$

**验证**：固定 $r=1$，则 $dx\wedge dy$ 应给出球面 $S^2$ 上的面积元在 $xy$ 平面的投影。结果中的 $r\sin^2\phi$ 对应径向与极角的耦合，$r^2\sin\phi\cos\phi$ 对应角度间的耦合。

**更简洁的验证**：利用 $dx\wedge dy\wedge dz = r^2\sin\phi\,dr\wedge d\theta\wedge d\phi$，以及 $z = r\cos\phi$，$dz = \cos\phi\,dr - r\sin\phi\,d\phi$。
由内积（interior product）或 Cartan 公式可验证上述结果的一致性。

#### 题 2：$\mathbb{R}P^n$ 的光滑结构

**解答框架已在周五精读中给出**。此处补充 $n=1$ 的显式计算。

**$\mathbb{R}P^1$ 的具体坐标**：
- $U_0 = \{[x^0:x^1] : x^0\neq 0\}$，$\phi_0([x^0:x^1]) = x^1/x^0 = t\in\mathbb{R}$。
- $U_1 = \{[x^0:x^1] : x^1\neq 0\}$，$\phi_1([x^0:x^1]) = x^0/x^1 = s\in\mathbb{R}$。

**转移映射**：
在 $U_0\cap U_1$ 上，$x^0\neq 0$ 且 $x^1\neq 0$，故 $t\neq 0$ 且 $s\neq 0$。
$$
\phi_1\circ\phi_0^{-1}(t) = \phi_1([1:t]) = \frac{1}{t} = s.
$$
映射 $t\mapsto 1/t$ 在 $\mathbb{R}\setminus\{0\}$ 上是光滑的（实解析的）。

**结论**：$\mathbb{R}P^1$ 的光滑结构由这两个坐标卡完全确定。事实上，$\mathbb{R}P^1 \cong S^1$（作为光滑流形）。

#### 题 3：$S^1$ 上的单位分解构造

**解答**：

用角度参数 $\theta\in\mathbb{R}$（模 $2\pi$）表示 $S^1$。令
- $U_1 = S^1\setminus\{(1,0)\} = \{\theta\in(0,2\pi)\}$，
- $U_2 = S^1\setminus\{(-1,0)\} = \{\theta\in(-\pi,\pi)\}$。

**Step 1：构造辅助函数**

令 $f(t) = e^{-1/t}$（$t>0$），$f(t)=0$（$t\le 0$）。定义
$$
h(t) = \frac{f(t)}{f(t)+f(1-t)}.
$$
则 $h(t)=0$ 对 $t\le 0$，$h(t)=1$ 对 $t\ge 1$，且 $0\le h\le 1$，$h$ 光滑。

**Step 2：在 $U_1$ 和 $U_2$ 上构造 bump 函数**

在 $U_1\cong(0,2\pi)$ 上，定义
$$
\psi_1(\theta) = h\left(\frac{\theta-\pi/2}{\pi}\right) \cdot h\left(\frac{3\pi/2-\theta}{\pi}\right).
$$
解释：当 $\theta\in(0,\pi/2)$，第一个因子为 0；当 $\theta\in(3\pi/2,2\pi)$，第二个因子为 0；当 $\theta\in(\pi/2,3\pi/2)$，两个因子都为 1。故 $\psi_1$ 在 $(\pi/2,3\pi/2)$ 上为 1，在 $(0,\pi/4)\cup(7\pi/4,2\pi)$ 上为 0。

类似地，在 $U_2\cong(-\pi,\pi)$ 上构造 $\psi_2$，使其在 $(-\pi/2,\pi/2)$ 上为 1，在端点附近为 0。

**Step 3：归一化**

注意到 $\psi_1(\theta) + \psi_2(\theta) > 0$ 对所有 $\theta$（因为 $\psi_1$ 在 $(\pi/2,3\pi/2)$ 为正，$\psi_2$ 在 $(-\pi/2,\pi/2)$ 为正，两者覆盖了整个 $S^1$）。

定义
$$
\rho_1(\theta) = \frac{\psi_1(\theta)}{\psi_1(\theta)+\psi_2(\theta)}, \quad \rho_2(\theta) = \frac{\psi_2(\theta)}{\psi_1(\theta)+\psi_2(\theta)}.
$$

**验证**：
1. $\rho_1,\rho_2$ 光滑：分母恒正，分子光滑。
2. $\text{supp}\,\rho_1\subset U_1$，$\text{supp}\,\rho_2\subset U_2$。
3. $\rho_1(\theta)+\rho_2(\theta) = 1$ 对所有 $\theta$。

---

### 自查问题解答框架

**问题 1**：为什么切向量定义为导子可以避免嵌入到 $\mathbb{R}^N$ 的依赖？

**答**：导子的定义只使用 $C^\infty_p(M)$ 的环结构。这个环是流形 $M$ 自身的内蕴对象：它的元素是函数芽，由 $M$ 的光滑结构决定，不需要知道 $M$ 是否嵌入在某个欧氏空间中。相比之下，方向导数的定义依赖 $p+tv$，即依赖 $\mathbb{R}^n$ 的向量加法结构，这在抽象流形上没有意义。

更具体地说：若 $M\subset\mathbb{R}^N$ 是嵌入子流形，切向量可以用 $\mathbb{R}^N$ 中的向量表示；但对于抽象流形（如 $\mathbb{R}P^n$ 没有自然嵌入），我们需要一个不依赖外围空间的定义。导子正是这样的定义。

**问题 2**：如何在两个坐标卡之间转换一个 2-形式的局部表达式？

**答**：设 $(U,x^1,\dots,x^n)$ 和 $(V,y^1,\dots,y^n)$ 为两个坐标卡，$\omega = \sum_{i<j} a_{ij}\,dx^i\wedge dx^j$ 为 $U$ 上的 2-形式。在 $U\cap V$ 上：

1. 计算 Jacobi 矩阵：$J = \left(\frac{\partial x^i}{\partial y^k}\right)$。
2. 对每个 $i$，有 $dx^i = \sum_k \frac{\partial x^i}{\partial y^k}\,dy^k$。
3. 代入：
   $$
   \omega = \sum_{i<j} a_{ij}\left(\sum_k \frac{\partial x^i}{\partial y^k}\,dy^k\right)\wedge\left(\sum_l \frac{\partial x^j}{\partial y^l}\,dy^l\right) = \sum_{k<l} b_{kl}\,dy^k\wedge dy^l,
   $$
   其中 $b_{kl} = \sum_{i<j} a_{ij}\left(\frac{\partial x^i}{\partial y^k}\frac{\partial x^j}{\partial y^l} - \frac{\partial x^i}{\partial y^l}\frac{\partial x^j}{\partial y^k}\right)$。

**问题 3**：证明任何光滑流形都存在单位分解从属于任意开覆盖。

**答**：证明分三步（概要）：

1. **约化到可数局部有限覆盖**：由于 $M$ 第二可数，任何开覆盖有可数子覆盖。利用"收缩覆盖"技术（shrinking lemma），得到局部有限的开加细 $\{V_i\}$。

2. **构造局部 bump 函数**：对每个 $V_i$，取其内的坐标卡，将 $V_i$ 对应到 $\mathbb{R}^n$ 中的开球。在 $\mathbb{R}^n$ 上构造标准 bump 函数 $\tilde{\psi}_i$，使其在某紧集 $K_i\subset V_i$ 上为正，且 $\text{supp}\,\tilde{\psi}_i\subset V_i$。通过坐标卡拉回得到 $M$ 上的 $\psi_i$。

3. **归一化**：定义 $\rho_i = \psi_i / \sum_j \psi_j$。局部有限性保证分母在每点附近只有有限项非零，故分母是光滑函数且恒正（因为 $\{K_i\}$ 覆盖 $M$，每点至少属于某个 $K_i$）。

---

## 周日 4/26：复盘与过渡

### 上午：60 分钟闭卷自测

**自测卷（请打印或在白纸上作答）**

---

**姓名/日期**：__________　　**限时 60 分钟，闭卷**

**题 1（15 分）**：写出 $T_p(\mathbb{R}^n)$ 的三种等价定义，并简述它们之间的对应关系：
- (a) 几何定义：曲线等价类
- (b) 代数定义：导子
- (c) 坐标定义：分量向量 $(v^1,\dots,v^n)$

**题 2（15 分）**：陈述单位分解定理。给定什么条件？结论是什么？"从属于开覆盖"是什么意思？

**题 3（20 分）**：验证 $\mathbb{R}P^1$ 的光滑结构：
- (a) 写出两个坐标卡 $U_0, U_1$ 和坐标映射 $\phi_0, \phi_1$。
- (b) 计算转移映射 $\phi_1\circ\phi_0^{-1}$，并验证其光滑。

**题 4（10 分）**：快速回答：
- (a) 为什么 $C^\infty$ 函数不一定解析？举一个例子并简述理由（3 句话以内）。
- (b) wedge 积的反交换性 $dx\wedge dy = -dy\wedge dx$ 对 1-形式成立。那么对 2-形式 $\alpha = dx\wedge dy$ 和 $\beta = dz\wedge dw$，$\alpha\wedge\beta$ 与 $\beta\wedge\alpha$ 的关系是什么？

**题 5（20 分）**：设 $\omega = x\,dy\wedge dz + y\,dz\wedge dx + z\,dx\wedge dy$ 为 $\mathbb{R}^3$ 上的 2-形式。
- (a) 在柱坐标 $(r,\theta,z)$ 下，将 $\omega$ 用 $r,\theta,z$ 表示。
- (b) 计算 $\omega\wedge dx$。

**题 6（20 分）**：设 $f:\mathbb{R}^2\to\mathbb{R}$，$f(x,y)=x^2+y^2$。设 $c>0$ 为正则值。
- (a) 验证 $c$ 是正则值。
- (b) 描述 $f^{-1}(c)$ 是什么流形。
- (c) 在 $p=(\sqrt{c},0)\in f^{-1}(c)$ 处，求 $T_p(f^{-1}(c))$ 作为 $T_p(\mathbb{R}^2)$ 的子空间。（提示：用导子的核。）

---

### 自测答案与评分参考

**题 1 评分**：
- 几何定义完整（5 分）：两条曲线 $\gamma_1,\gamma_2$ 等价若在某坐标卡下 $(\phi\circ\gamma_1)'(0) = (\phi\circ\gamma_2)'(0)$。
- 导子定义完整（5 分）：线性 + Leibniz 法则。
- 对应关系清晰（5 分）：$[\gamma] \mapsto D_\gamma(f) = (f\circ\gamma)'(0)$；导子 $D$ 对应向量 $(D(x^1),\dots,D(x^n))$。

**题 2 评分**：
- 条件正确（5 分）：$M$ 光滑流形，$\{U_\alpha\}$ 任意开覆盖。
- 结论完整（5 分）：存在光滑函数族 $\{\rho_\alpha\}$，局部有限、支撑在 $U_\alpha$ 内、和为 1。
- "从属于"解释（5 分）：$\text{supp}\,\rho_\alpha\subset U_\alpha$。

**题 3 评分**：
- 坐标卡正确（8 分）：$U_i = \{[x^0:x^1]:x^i\neq 0\}$，$\phi_0([1:t])=t$，$\phi_1([s:1])=s$。
- 转移映射（7 分）：$\phi_1\circ\phi_0^{-1}(t) = 1/t$，在 $\mathbb{R}\setminus\{0\}$ 上光滑。
- 验证（5 分）：说明 $t\neq 0$ 因为在 $U_0\cap U_1$ 上两个坐标都非零。

**题 4 评分**：
- (a) 例子 $e^{-1/x^2}$（$x>0$），Taylor 级数恒为 0（5 分）。
- (b) $\alpha\wedge\beta = \beta\wedge\alpha$（因为 2-形式是偶数次，$(-1)^{2\cdot 2}=1$）（5 分）。

**题 5 评分**：
- (a) 结果 $r\,dr\wedge d\theta + z\,r\,d\theta\wedge dz + r\,dz\wedge dr$... 需仔细计算（10 分）。
- (b) $\omega\wedge dx = (y\,dz\wedge dx + z\,dx\wedge dy)\wedge dx = y\,dz\wedge dx\wedge dx + z\,dx\wedge dy\wedge dx = 0 - z\,dx\wedge dx\wedge dy = 0$... 重算：
  $y\,dz\wedge dx\wedge dx = 0$，$z\,dx\wedge dy\wedge dx = -z\,dx\wedge dx\wedge dy = 0$，$x\,dy\wedge dz\wedge dx = x\,dy\wedge dz\wedge dx = x\,dx\wedge dy\wedge dz$。故 $\omega\wedge dx = x\,dx\wedge dy\wedge dz$（10 分）。

**题 6 评分**：
- (a) $df = 2x\,dx + 2y\,dy$，在 $f^{-1}(c)$ 上 $(x,y)\neq(0,0)$，故 $df\neq 0$，$c$ 是正则值（5 分）。
- (b) $f^{-1}(c)$ 是半径为 $\sqrt{c}$ 的圆 $S^1$（5 分）。
- (c) $T_p(S^1) = \ker(df_p) = \{v\in T_p(\mathbb{R}^2): df_p(v) = 0\}$。$df_p = 2\sqrt{c}\,dx$，故 $\ker(df_p) = \text{span}\{\partial/\partial y\}$（10 分）。

---

### 晚上：整理与预习

1. **批改自测卷**：对照答案，统计得分。任何低于满分的题目标记为"需复习"。

2. **建立错题本** `ErrorLog.md`：
   ```markdown
   # 流形学习错题本

   ## 2026-04-26
   - **知识点**：单位分解的归一化构造
   - **错误/卡壳点**：忘记验证分母 $\psi_1 + \psi_2$ 在全流形上恒正
   - **正确理解**：需要支撑集条件保证每点至少有一个 $\psi_i$ 非零
   - **复习日期**：2026-04-28

   ## 2026-04-26
   - **知识点**：wedge 积的符号规则
   - **错误/卡壳点**：误以为 $dx\wedge dy\wedge dz = -dy\wedge dx\wedge dz$，实际应为 $dy\wedge dx\wedge dz = -dx\wedge dy\wedge dz$
   - **正确理解**：每交换两个相邻的 1-形式，符号改变一次。从 $dy\wedge dx\wedge dz$ 到 $dx\wedge dy\wedge dz$ 需要一次交换，故差一个负号。
   - **复习日期**：2026-04-27
   ```

3. **预习 Phase 1 §8**：阅读 Tu 第3章 §8 的前 5 页（切空间的坐标无关定义），写下 3 个疑问。例如：
   - "曲线等价类"的定义是否依赖坐标卡的选择？如何验证坐标无关性？
   - 若 $M$ 是抽象流形（没有嵌入），如何直观想象 $T_pM$ 中的向量？
   - 微分 $dF_p: T_pM\to T_{F(p)}N$ 的定义中，为什么 $dF_p([\gamma]) = [F\circ\gamma]$ 是良定义的？

---

## 本周常见误区清单

| 误区 | 正确理解 |
|:---|:---|
| "光滑函数就是解析函数" | 光滑性只要求导数存在且连续，不要求 Taylor 级数收敛到函数本身。$e^{-1/x^2}$ 是标准反例。 |
| "导子定义只是方向导数的另一种写法" | 导子的意义在于它可以不加修改地推广到任何光滑流形，而方向导数依赖 $\mathbb{R}^n$ 的线性结构。 |
| "$\alpha\wedge\alpha = 0$ 对所有形式成立" | 仅当 $\alpha$ 是奇数次形式时成立。若 $\alpha$ 是 2-形式，$\alpha\wedge\alpha$ 一般不为零。 |
| "坐标变换时只替换变量，不替换微分" | 必须同时替换 $dx^i = \sum \frac{\partial x^i}{\partial y^k} dy^k$，并注意楔积的反对称性。 |
| "单位分解的存在性是平凡的" | 它需要 Hausdorff + 第二可数（仿紧性），不是自动成立的。构造中的归一化步骤是关键。 |
| "流形的光滑结构唯一" | 对维数 $\le 3$ 成立，但高维流形可以有多个互不相容的光滑结构（如 Milnor 怪球 $S^7$）。 |

---

*本指南基于 Tu《An Introduction to Manifolds》第二版整合，供 Phase 0 自学使用。*
