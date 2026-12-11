# 光学（第五版）重排版

> 来源文件：`光学（第五版）重排版.pdf` ｜ 索引版本：version-4 ｜ 第 11/14 部分

---

## 第 1271 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ F ( k ) \} = 2 \pi f ( - x ) \quad \overrightarrow { { \sf \Pi } } \quad \mathcal { F } ^ { - 1 } \{ F ( k ) \} = f ( x )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = { \mathcal { F } } ^ { - 1 } \{ F ( k ) \} = { \mathcal { F } } ^ { - 1 } \{ { \mathcal { F } } \{ f ( x ) \} \}\tag{11.8}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega t } \mathrm { d } \omega\tag{11.9}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( \omega ) = \int _ { - \infty } ^ { + \infty } f ( t ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t\tag{11.10}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ) = | F ( k ) | \mathrm { e } ^ { \mathrm { i } \phi ( k ) }\tag{11.7b}
$$

$$
F ( k ) = | F ( k ) | \mathrm { e } ^ { \mathrm { i } \phi ( k ) }\tag{11.7b}
$$

这种形式有时可能很有用[见（11.96）式]。

正如 $F ( k )$ 是 $f ( x )$ 的变换式，我们称 $f ( x )$ 为 $F ( k )$ 的逆傅里叶变换，或用符号表示

$$
f ( x ) = { \mathcal { F } } ^ { - 1 } \{ F ( k ) \} = { \mathcal { F } } ^ { - 1 } \{ { \mathcal { F } } \{ f ( x ) \} \}\tag{11.8}
$$

常常把 $f ( x )$ 和 $F ( k )$ 称为一对傅里叶变换对偶。用空间频率 $\kappa = 1 / \lambda = k / 2 \pi$ 能够将正逆傅里叶变换式写成更对称的形式。尽管如此，不论表示成什么形式，正变换式和逆变换式不会完全相同，因为指数中有一负号。结果（习题11.

结果（习题11.13），在我们现在采用的书写规则下，

$$
\mathcal { F } \{ F ( k ) \} = 2 \pi f ( - x ) \quad \overrightarrow { { \sf \Pi } } \quad \mathcal { F } ^ { - 1 } \{ F ( k ) \} = f ( x )
$$

在学习阿贝成像理论时将看到，这个关系式与以下事实相联系，即单个透镜成倒立实像。这一点常常无关紧要，特别对偶函数 $f ( x ) = f ( - x )$ ，因此可以预期，函数与其变换式之间是相当平等的。

显然，如果 $f$ 是时间函数而不是空间函数，为了得到时域中合适的变换对偶，只要把x换成 $t$ ，再把空间角频率k换成时间角频率 $\omega$ ，即

$$
f ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega t } \mathrm { d } \omega\tag{11.

9}
$$

及

$$
F ( \omega ) = \int _ { - \infty } ^ { + \infty } f ( t ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t\tag{11.10}
$$

应当指出，如果将 $f ( x )$ 写成几个函数之和，则它的变换（11.5）式显然也将是单个组分函数的变换式之和。有时可以将这作为一个简便方法，用来建立由熟悉的组分函数构成的复杂函数的变换式。图11.1使这一步骤不言自明。

---

## 第 1272 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1271

[图像描述] part08_4b704cdaa888f7b878e400fa5a5f0ac50e60cc8e75d816713531673229f3953b.jpg

该图为一维傅里叶变换示意图，横轴为波数k，纵轴为变换结果F₁(k)。图中显示一个对称的钟形曲线，峰值位于k=0处，表明原函数在空间域x上具有单一频率成分。左侧箭头标注“维变换”，暗示该图为一维傅里叶变换过程。此图直观展示：空间域中的简单周期性信号，经傅里叶变换后，在频域呈现尖锐的单峰，体现信号频谱集中性，是傅里叶变换“时域局部化对应频域全局化”的典型教学案例。

[图像描述] part08_a81ba05e1bcdae0b0a8573ea2733bfbdd65d38675bd889b41a799057d7e35236.jpg

该图为一维函数示意图，横轴为变量 x，纵轴标注“函数”及具体表达式 f₁(x)。图中 f₁(x) 以一个垂直矩形条表示，暗示其在特定 x 区间内取值非零（如脉冲函数或离散点），其余区域函数值为零。此图用于教学，意在直观说明一维函数在特定点或区间上的非零特性，常用于信号处理、概率密度或物理场分布等场景，帮助理解函数在空间或变量维度上的局域化表现。

光学（第五版）





     1272

---

## 第 1273 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1272

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_0e5d14678541aabe8a7961fe502e039e1f9bc5f40f0e8f657b42d6c72fd618f8.jpg

该图为一个示意图，展示函数 f₂(x) 在 x 轴上的分段常值分布（阶梯函数），其值在部分区间为常数，在其余区间为零。图中横轴为 x，纵轴为 f₂(x)，右侧箭头指示 x 增大方向。该图常用于教学，说明离散或分段定义的函数，如概率分布中某变量在特定区间内取值的概率密度。其核心含义是函数值在特定区间内恒定，外区间为零，体现分段常值函数的特性。

[图像描述] part08_c253c407db33bc52f5abc4c167efc2cb3db14014bb7de46024f21c436706cb80.jpg

该图为折线图，横轴为波矢 k，纵轴为 F₂(k)。图中显示 F₂(k) 在 k=0 处存在一个尖锐的峰值，其两侧为振荡衰减的包络。左上角箭头指示波矢方向。图示表达的是在 k=0 附近，F₂(k) 出现强响应，而远离该点时响应迅速衰减的物理特性，常用于描述晶体结构中特定波矢处的物理量（如结构因子或散射强度）的分布特征。图中标注 (b) 和 (67.11) 为图序号。

光学（第五版）





(67.11)





                                     1273

---

## 第 1274 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\frac { 1 } { a } \int _ { - \infty } ^ { + \infty } f ( y ) \mathrm { e } ^ { \mathrm { i } k y / a } \mathrm { d } y
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \frac { 1 } { a } } F ( k / a )
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.1一个复合函数及其傅里叶变换 例题 11.1
Context: 1273 证明：若f(x) 之傅里叶变换式为 $F ( k )$ ，则 $f ( a x )$ 之变换式为 $( 1 / a ) F ( k / a )$ ，其中 a是一个正的常量。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = C \mathrm { e } ^ { - a x ^ { 2 } }\tag{11.11}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( a x ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x
$$

图11.1一个复合函数及其傅里叶变换
例题 11.1

证明：若f(x) 之傅里叶变换式为 $F ( k )$ ，则 $f ( a x )$ 之变换式为 $( 1 / a ) F ( k / a )$ ，其中 a是一个正的常量。

解

f(ax) 的变换为

$$
\int _ { - \infty } ^ { + \infty } f ( a x ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x
$$

令 $y = a x$ ，于是 $\mathrm { d y } = a \mathrm { d x }$ ，上面的积分变为

$$
\frac { 1 } { a } \int _ { - \infty } ^ { + \infty } f ( y ) \mathrm { e } ^ { \mathrm { i } k y / a } \mathrm { d } y
$$

考虑到空间角频率现在变成 $k / a$ ，这个积分等于

$$
{ \frac { 1 } { a } } F ( k / a )
$$

即证。

高斯函数的傅里叶变换

作为上述方法的一个例子，我们考察高斯概率函数

$$
f ( x ) = C \mathrm { e } ^ { - a x ^ { 2 } }\tag{11.

11}
$$

其中， $C = \sqrt { a / \pi }$ ，a是常量。可以把这个函数设想为一个脉冲在t=0时刻的波形轮廓。这个熟悉的钟形曲线（图11.2a）在光学中经常遇到。它与各种各样的问题有密切关系，如单个光子的波包表示、 $T E M _ { 0 0 }$ 模式激光光束截面的辐照度分布，以及相干性理论中对热光的统计处理。它的傅里叶变换式 ${ \mathcal { F } } \{ f ( x ) \}$ 由计算下面的积分得到：

---

## 第 1275 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ) = \int _ { - \infty } ^ { + \infty } ( C \mathrm { e } ^ { - a x ^ { 2 } } ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x\tag{a}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ) = \int _ { - \infty } ^ { + \infty } ( C \mathrm { e } ^ { - a x ^ { 2 } } ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x\tag{a}
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.2 高斯函数及其傅里叶变换式
Context: 配方后，指数 $- a x ^ { 2 } + \mathrm { i } k x$ 变成 $- ( x { \sqrt { a } } - \mathrm { i } k / 2 { \sqrt { a } } ) ^ { 2 } - k ^ { 2 } / 4 a$ ，令 $x { \sqrt { a } } - \mathrm { i } k / 2 { \sqrt { a } } = \beta$ ，得

[图像描述] part08_3bead8519679bd7223443a606783dc8ad584ec42df003d55c28b046133f9d08b.jpg

该图为单峰对称的钟形曲线，是概率密度函数示意图，横轴为x，纵轴为f(x)。曲线峰值处标注“√(a/π)”，x轴正半轴标有“σₓ”。图中从峰值引出水平线至x=σₓ处，再垂直向下至x轴，形成矩形区域。图右侧有向右箭头。该图直观展示概率密度在x=σₓ处的取值，用于教学说明正态分布或类似分布函数的形态与关键参数关系。

$$
F ( k ) = \int _ { - \infty } ^ { + \infty } ( C \mathrm { e } ^ { - a x ^ { 2 } } ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x\tag{a}
$$



图11.2 高斯函数及其傅里叶变换式

配方后，指数 $- a x ^ { 2 } + \mathrm { i } k x$ 变成 $- ( x { \sqrt { a } } - \mathrm { i } k / 2 { \sqrt { a } } ) ^ { 2 } - k ^ { 2 } / 4 a$ ，令 $x { \sqrt { a } } - \mathrm { i } k / 2 { \sqrt { a } } = \beta$ ，得

---

## 第 1276 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ) = \mathrm { e } ^ { - k ^ { 2 } / 4 a }\tag{11.12}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ) = \frac { C } { \sqrt { a } } \mathrm { e } ^ { - k ^ { 2 } / 4 a } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \beta ^ { 2 } } \mathrm { d } \beta
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { x } , k _ { y } ) = \iint _ { - \infty } ^ { + \infty } f ( x , y ) \mathrm { e } ^ { \mathrm { i } ( k _ { x } x + k _ { y } y ) } \mathrm { d } x \mathrm { d } y\tag{11.14}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\begin{array} { r l r l } { f \left( \boldsymbol { x } \right) \xrightarrow { \mathrm { B i f } } f \left( t \right) } & { F \left( k \right) \xrightarrow { \mathrm { B i f } } F \left( \omega \right) } & { F \left( k \right) } & { F \left( \omega \right) } \\ { \xrightarrow { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \left| \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } \right| _ { 3 } ^ { \overline { { \mathbb { W } } } } \overline { { \mathbb { W } } } } & {

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x , y ) = { \frac { 1 } { ( 2 \pi ) ^ { 2 } } } \iint _ { - \infty } ^ { + \infty } F ( k _ { x } , k _ { y } ) \mathrm { e } ^ { - \mathrm { i } ( k _ { x } x + k _ { y } y ) } \mathrm { d } k _ { x } \mathrm { d } k _ { y }\tag{11.13}
$$

$$
F ( k ) = \frac { C } { \sqrt { a } } \mathrm { e } ^ { - k ^ { 2 } / 4 a } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \beta ^ { 2 } } \mathrm { d } \beta
$$

在积分表中可查出上式中定积分之值等于 $\sqrt { \pi }$ ，于是

$$
F ( k ) = \mathrm { e } ^ { - k ^ { 2 } / 4 a }\tag{11.12}
$$

这仍是一个高斯函数（图11.2b），自变量为k。函数的标准偏差之定义为函数值减小到极大值的 $\mathrm { e } ^ { - 1 / 2 } = 0 . 6 0 7$ 倍时自变量（x或k）的改变范围。于是这两条曲线的标准偏差分别为 $\sigma _ { x } =$

$1 / \sqrt { 2 a }$ 和 $\sigma _ { k } = \sqrt { 2 a }$ ，并且 $\sigma _ { x } \sigma _ { k } = 1$ 。随着a增大， $f ( x )$ 变得更窄，而 $F ( k )$ 则相反变得更宽。换句话说，脉冲长度越短，其空间频带越宽。表11.

换句话说，脉冲长度越短，其空间频带越宽。表11.1列举了傅里叶变换式的某些对称性特征。高斯函数是实数偶函数，它的傅里叶变换式也是实数偶函数。

11.2.2 二维变换

表11.1 傅里叶变换式的对称性质

$$
\begin{array} { r l r l } { f \left( \boldsymbol { x } \right) \xrightarrow { \mathrm { B i f } } f \left( t \right) } & { F \left( k \right) \xrightarrow { \mathrm { B i f } } F \left( \omega \right) } & { F \left( k \right) } & { F \left( \omega \right) } \\
 { \xrightarrow { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \left| \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } \right| _ { 3 } ^ { \overline { { \mathbb { W } } } } \overline { { \mathbb { W } } } } & { \quad \xrightarrow { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \left| \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } }

{ B i f } } \overline { { \mathbb { W } } } [ \left| \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } \overline { { \mathbb { W } } } \right| } \\
 { \xrightarrow { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] } & { \quad } & { \overline { { \mathbb { B } } } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] \overline { { \mathbb { W } } } } \\
 { \xrightarrow { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] } & { \quad } & { \mathrm { B i f } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W }

} & { \mathrm { B i f } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] \overline { { \mathbb { W } } } } \\
 { \int _ { \mathrm { B i f } } \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { B } } } ] \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] } & { \quad } &  \mathrm { B i f } \overline { { \mathbb { W } } } [ \overline { { \mathbb { W } } } ] \overline   \mathbb { W }  \end{array}
$$

迄今我们只限于讨论一维函数，但是光学中一般涉及二维信号：例如孔径上的光场或者像平面上的通量密度分布。很容易将傅里叶变换对偶推广到二维情形，这时有

$$
f ( x , y ) = { \frac { 1 } { ( 2 \pi ) ^ { 2 } } } \iint _ { - \infty } ^ { + \infty } F ( k _ { x } ,

y ) = { \frac { 1 } { ( 2 \pi ) ^ { 2 } } } \iint _ { - \infty } ^ { + \infty } F ( k _ { x } , k _ { y } ) \mathrm { e } ^ { - \mathrm { i } ( k _ { x } x + k _ { y } y ) } \mathrm { d } k _ { x } \mathrm { d } k _ { y }\tag{11.13}
$$

及

$$
F ( k _ { x } , k _ { y } ) = \iint _ { - \infty } ^ { + \infty } f ( x , y ) \mathrm { e } ^ { \mathrm { i } ( k _ { x } x + k _ { y } y ) } \mathrm { d } x \mathrm { d } y\tag{11.14}
$$

$k _ { x }$ 和 $k _ { y }$ 分别是沿x坐标轴和y坐标轴方向的空间角频率。假定我们观察由黑、白方块交替组成的瓷砖地板的像，方块的边界分别与x和y方向平行。如果地板的广度无限，那么可以用一个二维傅里叶级数表示反射光的数学分布。

如果地板的广度无限，那么可以用一个二维傅里叶级数表示反射光的数学分布。若每块瓷砖的长度为l，那么沿每一坐标轴方向的空间周期为2l，相应的空间角频率的基频将等于 $\pi / \ell$ 。要建造一个描写这幅图景的函数，肯定需要这些空间角频率的波和它们的谐波。

如果图样的大小有限，函数不再是真正的周期函数了，必须用傅里叶积分代替傅里叶级数。实际上，（11.13）式表明，函数 $f ( x , y )$ 可以由 $\exp [ - \mathrm { i } ( k _ { x } x + k _ { y } y ) ]$ 形式的基元函数的线性组合构成，每个基元函数的振幅和相位由一个复数因子 $F ( k _ { x } , k _ { y } )$ 适当加权。变换式只不过告诉你，在这一做法中每个基元分量应当取多大并取什么相位。

k _ { y } )$ 适当加权。变换式只不过告诉你，在这一做法中每个基元分量应当取多大并取什么相位。在三维情形下，基元函数的形式为 $\exp [ - \mathrm { i } ( k _ { x } x + k _ { y } y + k _ { z } z ) ]$ 或 $\exp ( - \mathrm { i } \vec { \mathbf { k } } \cdot \vec { \mathbf { r } } )$ ，它相当于一些平面。而且，若f是一波函数，即某种三维波动 $f ( \vec { \bf r } , t )$ ，这些基元分量便变成 $\exp [ ( - \mathrm { i } \vec { \mathbf { k } } \cdot \vec { \mathbf { r } } - \omega t ) ]$ 形式的平面波。换句话说，扰动可以由具有不同传播数并且在不同方向上传播的平面波的线性组合合成。同样，在二维情况下，基元函数也“朝向”不同的方向。这就是说，对于给定的一组 $k _ { x }$ 和 $k _ { y }$ 值，基元函数的指数或相位沿下面的直线取常数值：

---

## 第 1277 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
k _ { \alpha } = \sqrt { k _ { x } ^ { 2 } + k _ { y } ^ { 2 } }\tag{11.18}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\alpha = \arctan { \frac { k _ { y } } { k _ { x } } } = \arctan { \frac { \lambda _ { x } } { \lambda _ { y } } }\tag{11.16}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\lambda _ { \alpha } = \frac { 1 } { \sqrt { \lambda _ { x } ^ { - 2 } + \lambda _ { y } ^ { - 2 } } }\tag{11.17}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
y = - \frac { k _ { x } } { k _ { y } } x + \frac { A } { k _ { y } }\tag{11.15}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
k _ { x } x + k _ { y } y = { \overset { \underset { \mathrm { * } } { \mathrm { * } } } { \underset { \mathrm { * } } { \mathrm { * } } } } { \overset { \underset { \mathrm { * } } { \mathrm { * } } } { \mathrm { * } } } = A
$$

$$
k _ { x } x + k _ { y } y = { \overset { \underset { \mathrm { * } } { \mathrm { * } } } { \underset { \mathrm { * } } { \mathrm { * } } } } { \overset { \underset { \mathrm { * } } { \mathrm { * } } } { \mathrm { * } } } = A
$$

或

$$
y = - \frac { k _ { x } } { k _ { y } } x + \frac { A } { k _ { y } }\tag{11.15}
$$

这种情形类似于以下的情况：一组平面垂直于 $x y$ 平面，它们与 $x y$ 平面的交线由（11.15）式取不同的 $A$ 值给出。我们把垂直于这组直线的一个矢量叫做 $\vec { \mathbf { k } } _ { \alpha }$ ，它有两个分量 $k _ { x }$ 和 $k _ { y }$ 。图11.3对于给定的一组 $k _ { x }$ 和 $k _ { y }$ 值画出几条这样的直线，其中 $A = 0 , \pm 2 \pi$ ，±4π，..。

\pm 2 \pi$ ，±4π，..。直线的斜率等于 $- k _ { x } / k _ { y }$ 或 $- \lambda _ { y } / \lambda _ { x }$ ，而 $y$ 轴上的截距等于 $A / k _ { y } = A \lambda _ { y } / 2 \pi$ 。等相位线的取向为

$$
\alpha = \arctan { \frac { k _ { y } } { k _ { x } } } = \arctan { \frac { \lambda _ { x } } { \lambda _ { y } } }\tag{11.16}
$$

沿 $\vec { \mathbf { k } } _ { \alpha }$ 方向测量的波长或空间周期 $\lambda _ { \alpha }$ 可从图中的相似三角形求得，其中 $\lambda _ { \alpha } / \lambda _ { y } ~ =$ $\lambda _ { x } / \sqrt { \lambda _ { x } ^ { 2 } + \lambda _ { y } ^ { 2 } }$ ，于是

$$
\lambda _ { \alpha } = \frac { 1 } { \sqrt { \lambda _ { x } ^ { - 2 } + \lambda _ { y } ^ { - 2 } } }\tag{11.

17}
$$

空间角频率 $k _ { \alpha } = 2 \pi / \lambda _ { \alpha }$ 如所预期为

$$
k _ { \alpha } = \sqrt { k _ { x } ^ { 2 } + k _ { y } ^ { 2 } }\tag{11.18}
$$

---

## 第 1278 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1277 这意味着，要构建一个二维函数，除了空间频率为 $k _ { x }$ 和 $k _ { y }$ 的简谐波项之外，一般还必须将别的简谐波项包括进来，这些简谐波项的传播不沿x轴和 $_ \mathrm { y }$ 轴方向。我们即将看到这是怎样做的（第666页）。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x , y ) = \left\{ { \begin{array} { l l } { 1 } & { \sqrt { x ^ { 2 } + y ^ { 2 } } \leq a } \\
 { 0 } & { \sqrt { x ^ { 2 } + y ^ { 2 } } > a } \end{array} } \right.\tag{11.19}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\scriptstyle { \begin{array} { l } { k _ { x } = k _ { \alpha } \cos \alpha } \\
 { k _ { y } = k _ { \alpha } \sin \alpha } \\
 { x = r \cos \theta } \\
 { y = r \sin \theta } \end{array} }\tag{11.20}
$$

[图像描述] part08_0299de2f4d37760eb2663b2f475800cacdbc3d91e26553a7e36ddb37f23bc57c.jpg

这是一张二维示意图，坐标轴为x和y，原点O处有矢量$\vec{k}_\alpha$，与x轴夹角为α。图中多条斜线代表不同A值（$A=0, \pm2\pi, \pm4\pi$）的等值线，其截距与$\lambda_x, \lambda_y$相关。图中还标注了$\lambda_x, -\lambda_x, 2\lambda_x$等x轴刻度，以及$\lambda_y, 2\lambda_y$等y轴刻度。该图用于说明在特定条件下（如光学或晶体学中的布拉格衍射），波矢方向与晶格常数的关系，通过等值线展示A值随空间位置变化的规律。

这意味着，要构建一个二维函数，除了空间频率为 $k _ { x }$ 和 $k _ { y }$ 的简谐波项之外，一般还必须将别的简谐波项包括进来，这些简谐波项的传播不沿x轴和 $_ \mathrm { y }$ 轴方向。我们即将看到这是怎样做的（第666页）。

图11.3（11.15）式的几何示意图

我们暂时回到图10.7，图中画了一个孔径，并通过几种不同的方式表示离开孔径的衍射波。其中一个方式是将复杂的射出波前想象为从某一方向范围射来的平面波的叠加(图7.52)。这些平面波是傅里叶变换式的分量，它们向特定的方向射出，具有特定的空间角频率值空间频率为零的项对应于不偏转的轴向波；更高的空间频率项以越来越大的角度偏离中心轴射出。这些傅里叶分量组成了从孔径射出的衍射波场。

圆柱函数的变换式

圆柱函数

$$
f ( x ,

圆柱函数的变换式

圆柱函数

$$
f ( x , y ) = \left\{ { \begin{array} { l l } { 1 } & { \sqrt { x ^ { 2 } + y ^ { 2 } } \leq a } \\
 { 0 } & { \sqrt { x ^ { 2 } + y ^ { 2 } } > a } \end{array} } \right.\tag{11.19}
$$

（图11.4a）提供了傅里叶方法二维应用的一个重要实例。它所用的数学并非特别简单，但是这一计算与透镜和圆孔的衍射理论之间的关联，充分说明这一实例值得研究。明显的圆对称性提醒我们使用极坐标，因此令

$$
\scriptstyle { \begin{array} { l } { k _ { x } = k _ { \alpha } \cos \alpha } \\
 { k _ { y } = k _ { \alpha } \sin \alpha } \\
 { x = r \cos \theta } \\
 { y = r \sin \theta } \end{array} }\tag{11.20}
$$

这时 $\mathrm { d } x \mathrm { d } y = r \mathrm { d } r \mathrm { d } \theta$ 。变换式 ${ \mathcal { F } } \{ f ( x ) \}$ 可以写成

---

## 第 1279 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { \alpha } ) = \int _ { 0 } ^ { a } \left[ \int _ { 0 } ^ { 2 \pi } \mathrm { e } ^ { \mathrm { i } k _ { \alpha } r \cos \theta } \mathrm { d } \theta \right] r \mathrm { d } r\tag{11.22}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\frac { 1 } { k _ { \alpha } ^ { 2 } } \int _ { w = 0 } ^ { k _ { \alpha } a } J _ { 0 } ( w ) w \mathrm { d } w
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { \alpha } ) = 2 \pi \int _ { 0 } ^ { a } J _ { 0 } ( k _ { \alpha } r ) r \mathrm { d } r\tag{11.23}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { \alpha } , \alpha ) = \int _ { r = 0 } ^ { a } \left[ \int _ { \theta = 0 } ^ { 2 \pi } \mathrm { e } ^ { \mathrm { i } k _ { \alpha } r \cos ( \theta - \alpha ) } \mathrm { d } \theta \right] r \mathrm { d } r\tag{11.21}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { \alpha } ) = \frac { 2 \pi } { k _ { \alpha } ^ { 2 } } k _ { \alpha } a J _ { 1 } ( k _ { \alpha } a )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { \alpha } ) = 2 \pi a ^ { 2 } \left[ \frac { J _ { 1 } ( k _ { \alpha } a ) } { k _ { \alpha } a } \right]\tag{11.25}
$$

$$
F ( k _ { \alpha } , \alpha ) = \int _ { r = 0 } ^ { a } \left[ \int _ { \theta = 0 } ^ { 2 \pi } \mathrm { e } ^ { \mathrm { i } k _ { \alpha } r \cos ( \theta - \alpha ) } \mathrm { d } \theta \right] r \mathrm { d } r\tag{11.21}
$$

由于 $f ( x , y )$ 是圆对称的，它的变换式也必定圆对称。这意味着 $F ( k _ { \alpha } , \alpha )$ 不依赖 $\mp \alpha$ 0所以可以令 $\alpha$ 等于某个常数（我们取 $\alpha = 0 \mathrm { ~ ) }$ 使积分简化，得到

$$
F ( k _ { \alpha } ) = \int _ { 0 } ^ { a } \left[ \int _ { 0 } ^ { 2 \pi } \mathrm { e } ^ { \mathrm { i } k _ { \alpha } r \cos \theta } \mathrm { d } \theta \right] r \mathrm { d } r\tag{11.22}
$$

由（10.47）式有

$$
F ( k _ { \alpha } ) = 2 \pi \int _ { 0 } ^ { a } J _ { 0 } ( k _ { \alpha } r ) r \mathrm { d } r\tag{11.

23}
$$

$$
\frac { 1 } { k _ { \alpha } ^ { 2 } } \int _ { w = 0 } ^ { k _ { \alpha } a } J _ { 0 } ( w ) w \mathrm { d } w
$$

其中 $J _ { 0 } ( k _ { \alpha } r )$ 是零阶贝塞尔函数。引入变量变换 $k _ { \alpha } r = w$ ，我们有 $d r = k _ { \alpha } ^ { - 1 } d w$ ，因而积分变为

(11.24)

用（10.50） $\textstyle { \overrightarrow { \mathfrak { x } } } \complement$ ，傅里叶变换式取一阶贝塞尔函数形式（见图10.35），即

$$
F ( k _ { \alpha } ) = \frac { 2 \pi } { k _ { \alpha } ^ { 2 } } k _ { \alpha } a J _ { 1 } ( k _ { \alpha } a )
$$

或

$$
F ( k _ { \alpha } ) = 2 \pi a ^ { 2 } \left[ \frac { J _ { 1 } ( k _ { \alpha } a ) } { k _ { \alpha } a } \right]\tag{11.25}
$$

这个表示式（图11.4b）和圆孔的夫琅禾费衍射图样中的电场分布公式（10.

25}
$$

这个表示式（图11.4b）和圆孔的夫琅禾费衍射图样中的电场分布公式（10.51）式之间的相似当然并非偶然。

---

## 第 1280 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1279 光学（第五版）

[图像描述] part08_8a150047a6e745ac95fbf8624f8b7308cca40caa9e6a32a2d93bf904cd7081fb.jpg

该图为三维直角坐标系中的圆柱体示意图，标记为“(a)”。图中包含x、y、f(x,y)三轴，圆柱体沿z轴方向延伸，底面半径标注为“a”，高度标注为“1”。图示表达的是一个定义在单位高度、半径为a的圆柱体区域上的函数f(x,y)。该图用于教学，直观展示函数在三维空间中的定义域（圆柱体），常用于多变量函数、积分或坐标变换等数学或物理问题中，帮助理解函数在特定几何区域上的行为。

光学（第五版）





     1280

---

## 第 1281 页

[Source visual] 光学（第五版）重排版.pdf: 图11.4圆柱函数（或礼帽函数）及其变换式
Context: 1280 我们很快就会看到，在夫琅禾费衍射的情形下，孔径上的电场函数的变换式普遍等于衍射图样的电场。由于场的值是振荡的因而会变负，不容易在一张黑白图上印出光场的变化。图11.5试图作这一努力；它是越来越大的几个圆孔的二维变换式的绝对值的图示。同时对亮度作了调节，以将变换式在同一页上印出，最终它们看来很像辐照度分布。

图11.4圆柱函数（或礼帽函数）及其变换式

我们很快就会看到，在夫琅禾费衍射的情形下，孔径上的电场函数的变换式普遍等于衍射图样的电场。由于场的值是振荡的因而会变负，不容易在一张黑白图上印出光场的变化。图11.5试图作这一努力；它是越来越大的几个圆孔的二维变换式的绝对值的图示。同时对亮度作了调节，以将变换式在同一页上印出，最终它们看来很像辐照度分布。

(55.11)

---

## 第 1282 页

[Source visual] 光学（第五版）重排版.pdf: 图11.5上排是4个尺寸越来越大的圆形空间信号，下排是对应的各个圆形信号的二维傅里叶变换式透镜作为实现傅里叶变换的器件
Context: 1281 图11.6画的是一张透明片，置于一块会聚透镜的前焦面上，被一束平行光照明。这个物散射平面波，散射波由透镜收集，将平行光束会聚在其后焦面上。如果将一个屏幕置于 $\Sigma _ { t }$ 即所谓变换平面处，我们将看到其上有物的远场衍射图样。（它实质上是图10.7e的配置。

[Source visual] 光学（第五版）重排版.pdf: 图11.6置于透镜前焦点（物方焦点）的透明片衍射的光，经透镜会聚，在透镜的后焦点（像方焦点）成一远场衍射图样
Context: 图11.6画的是一张透明片，置于一块会聚透镜的前焦面上，被一束平行光照明。这个物散射平面波，散射波由透镜收集，将平行光束会聚在其后焦面上。如果将一个屏幕置于 $\Sigma _ { t }$ 即所谓变换平面处，我们将看到其上有物的远场衍射图样。（它实质上是图10.7e的配置。

（它实质上是图10.7e的配置。）换句话说，物掩模上的电场分布（叫做孔径函数）被透镜变换为远场衍射图样。虽然对大多数目的而言这个说法是对的，它却并非绝对正确。毕竟透镜并没有在一个平面上实际成像。 值得注意的是，夫琅禾费场图样对应于孔径函数的精确傅里叶变换—这一事实将在11.3.3节中更严格地进一步证实。在这里物是位于前焦面上，所有各个衍射波到达变换平面时走过实质上相等的光程长度，保持了它们的相位关系。当物从前焦面上移开时，事情就不会这样。

（它实质上是图10.7e的配置。）换句话说，物掩模上的电场分布（叫做孔径函数）被透镜变换为远场衍射图样。虽然对大多数目的而言这个说法是对的，它却并非绝对正确。毕竟透镜并没有在一个平面上实际成像。

当物从前焦面上移开时，事情就不会这样。这时将会有一个相位偏差，但是这实际上并不引起什么严重后果，因为我们一般感兴趣的是辐照度，在这里相位信息已经被平

图11.5上排是4个尺寸越来越大的圆形空间信号，下排是对应的各个圆形信号的二维傅里叶变换式透镜作为实现傅里叶变换的器件

图11.6画的是一张透明片，置于一块会聚透镜的前焦面上，被一束平行光照明。这个物散射平面波，散射波由透镜收集，将平行光束会聚在其后焦面上。如果将一个屏幕置于 $\Sigma _ { t }$ 即所谓变换平面处，我们将看到其上有物的远场衍射图样。（它实质上是图10.7e的配置。）换句话说，物掩模上的电场分布（叫做孔径函数）被透镜变换为远场衍射图样。虽然对大多数目的而言这个说法是对的，它却并非绝对正确。毕竟透镜并没有在一个平面上实际成像。

图11.

毕竟透镜并没有在一个平面上实际成像。

图11.6置于透镜前焦点（物方焦点）的透明片衍射的光，经透镜会聚，在透镜的后焦点（像方焦点）成一远场衍射图样

值得注意的是，夫琅禾费场图样对应于孔径函数的精确傅里叶变换—这一事实将在11.3.3节中更严格地进一步证实。在这里物是位于前焦面上，所有各个衍射波到达变换平面时走过实质上相等的光程长度，保持了它们的相位关系。当物从前焦面上移开时，事情就不会这样。这时将会有一个相位偏差，但是这实际上并不引起什么严重后果，因为我们一般感兴趣的是辐照度，在这里相位信息已经被平

---

## 第 1283 页

[Source visual] 光学（第五版）重排版.pdf: 图11.7三角形函数的傅里叶变换式是 $\mathrm { s i n c ^ { 2 } }$ 函数
Context: 于是，若一个不透明的物掩模上开一个圆孔（图11.5)，孔上的场将与图11.4a的礼帽相似，而其衍射场即其傅里叶变换在空间的分布，则是一个贝塞尔函数，其形状很像图11.4b。类似地，若物透明片的密度只沿一个坐标轴变化，使它的振幅透射率的轮 廓为三角形（图11.7a），则其衍射图样中电场的振幅将对应于图11.7b—三角形函数的傅里叶变换式是 sinc 函数的平方。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \delta ( x ) \mathrm { d } x = 1\tag{11.27}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta ( x ) = { \left\{ \begin{array} { l l } { 0 } & { x \neq 0 } \\
 { \infty } & { x = 0 } \end{array} \right. }\tag{11.26}
$$

均掉了，相位畸变是观测不到的。

于是，若一个不透明的物掩模上开一个圆孔（图11.5)，孔上的场将与图11.4a的礼帽相似，而其衍射场即其傅里叶变换在空间的分布，则是一个贝塞尔函数，其形状很像图11.4b。类似地，若物透明片的密度只沿一个坐标轴变化，使它的振幅透射率的轮

图11.7三角形函数的傅里叶变换式是 $\mathrm { s i n c ^ { 2 } }$ 函数

廓为三角形（图11.7a），则其衍射图样中电场的振幅将对应于图11.7b—三角形函数的傅里叶变换式是 sinc 函数的平方。

11.2.3 狄拉克δ函数

许多物理现象以很大的强度发生在非常短的时间间隔内，人们常常要讨论系统对这种激励的响应。例如，一个机械装置（如一个弹子球）将如何回应铁锤的一击？

例如，一个机械装置（如一个弹子球）将如何回应铁锤的一击？或一个给定的电路，如果输入一个短促的电流脉冲，其行为将如何？同样，我们也可以想象一些激励，它们是空间而不是时间中的陡脉冲。放置在黑暗背景中的一个明亮的小光源，实质上是一个高度局域化的二维的空间脉冲一它是辐照度的一个尖峰。这类尖峰激励的一个方便的、理想化的数学表述就是狄拉克δ函数δ(x)。这个函数除了在原点外处处为零，而在原点，函数值趋于无穷大，趋近方式是使它包围的面积保持为单位面积，即

$$
\delta ( x ) = { \left\{ \begin{array} { l l } { 0 } & { x \neq 0 } \\
 { \infty } & { x = 0 } \end{array} \right.

}\tag{11.26}
$$

$$
\int _ { - \infty } ^ { + \infty } \delta ( x ) \mathrm { d } x = 1\tag{11.27}
$$

这不是传统数学意义上的真正的函数。实际上，由于它的性质如此奇异，从1930年狄拉克（P.A.M.Dirac）引进它并使它声名显赫之后，它长期成为人们激烈争论的焦点。但是物理学家是重实效的，他们发现δ函数非常有用，不久它就变成了一个现成的工具，尽管似乎还缺乏严格的证明。δ函数的严密数学理论是在大约20年后，在20世纪50年代初，才主要由施瓦兹（L. Schwartz）发展起来。

也许应用δ函数的最基本的运算是计算积分

---

## 第 1284 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) f ( x ) \mathrm { d } x = \int _ { - \infty } ^ { + \infty } \delta ( x ^ { \prime } ) g ( x ^ { \prime } ) \mathrm { d } x ^ { \prime } = g ( 0 )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( 0 ) \int _ { - \gamma } ^ { + \gamma } \delta ( x ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) f ( x ) \mathrm { d } x = f ( x _ { 0 } )\tag{11.30}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \gamma } ^ { + \gamma } \delta ( x ) \mathrm { d } x = 1
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \delta ( x ) f ( x ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \delta ( x ) f ( x ) \mathrm { d } x = f ( 0 )\tag{11.28}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta ( x - x _ { 0 } ) = { \left\{ \begin{array} { l l } { 0 } & { x \neq x _ { 0 } } \\
 { \infty } & { x = x _ { 0 } } \end{array} \right. }\tag{11.29}
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.8代表δ函数的箭头的高度对应于函数下的面积
Context: 1283 $$
\int _ { - \infty } ^ { + \infty } \delta ( x ) f ( x ) \mathrm { d } x
$$

图11.8代表δ函数的箭头的高度对应于函数下的面积

$$
\int _ { - \infty } ^ { + \infty } \delta ( x ) f ( x ) \mathrm { d } x
$$

其中表示式 $f ( x )$ 对应任何连续函数。在原点附近从 $x = - \gamma$ 到+γ的一个小区域内，由于在 $x = 0$ 处函数连续，所以 $f ( x ) \approx f ( 0 ) \approx$ 常数。从 $x = - \infty$ 到 $x = - \gamma$ 及从 $x = + \gamma$ 到$x = + \infty$ ，积分之值为零，原因很简单，因为在这些地方δ函数之值为零。于是这个积分等于

$$
f ( 0 ) \int _ { - \gamma } ^ { + \gamma } \delta ( x ) \mathrm { d } x
$$

因为除 $x = 0$ 外在所有的x值上都有 $\delta ( x ) = 0$ ，积分区间可以任意小，即 $\gamma \to 0$ ，从（11.

27）式仍有

$$
\int _ { - \gamma } ^ { + \gamma } \delta ( x ) \mathrm { d } x = 1
$$

于是得到精确结果

$$
\int _ { - \infty } ^ { + \infty } \delta ( x ) f ( x ) \mathrm { d } x = f ( 0 )\tag{11.28}
$$

这一性质通常叫做δ函数的筛选性质，因为它将函数 $f ( x )$ 在 $x = 0$ 处之值从函数的一切其他可能值中抽出。相似地，令原点移动某一大小 $x _ { 0 }$

$$
\delta ( x - x _ { 0 } ) = { \left\{ \begin{array} { l l } { 0 } & { x \neq x _ { 0 } } \\
 { \infty } & { x = x _ { 0 } } \end{array} \right. }\tag{11.29}
$$

函数的尖峰将移到 $x = x _ { 0 }$ 而不在 $x = 0$ ，如图11.8所示。

}\tag{11.29}
$$

函数的尖峰将移到 $x = x _ { 0 }$ 而不在 $x = 0$ ，如图11.8所示。相应的筛选性质可以这样得到，令 $x - x _ { 0 } = x ^ { \prime }$ 并令 $f ( x ^ { \prime } + x _ { 0 } ) = g ( x ^ { \prime } )$ ，于是有

$$
\int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) f ( x ) \mathrm { d } x = \int _ { - \infty } ^ { + \infty } \delta ( x ^ { \prime } ) g ( x ^ { \prime } ) \mathrm { d } x ^ { \prime } = g ( 0 )
$$

因为 $g ( 0 ) = f ( x _ { 0 } )$ ，因此

$$
\int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) f ( x ) \mathrm { d } x = f ( x _ { 0 } )\tag{11.30}
$$

与其为 $\delta ( x )$ 在每一x值上的精确定义操心，还不如继续沿着规定 $\delta ( x )$ 对某一别的函数$f ( x )$ 的效应这条线索讨论下去更有成果。因此，（11.

因此，（11.28）式实际上定义了整整一组运算，这组运算对函数 $f ( x )$ 指定了一个对应的数f(0)。附带提一下，实现这个功能的运算叫做泛函。

---

## 第 1285 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { a \to \infty } \int _ { - \infty } ^ { + \infty } \delta _ { a } ( x ) f ( x ) \mathrm { d } x = f ( 0 )\tag{11.33}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\iint _ { - \infty } ^ { + \infty } \delta ( x , y ) \mathrm { d } x \mathrm { d } y = 1\tag{11.35}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta _ { a } ( x ) = \sqrt { \frac { a } { \pi } } \mathrm { e } ^ { - a x ^ { 2 } }\tag{11.31}
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.9 高斯函数的序列
Context: 的瘦而高的函数序列叫做δ序列。可以想象 $\delta ( x )$ 是这个序列当 $a \to \infty$ 的收敛极限，这个想法常常很有用，但实际上并不严格正确。这些观念到二维的推广由下面的定义给出 $$
\delta ( x , y ) = { \left\{ \begin{array} { l l } { \infty } & { x = y = 0 } \\
 { 0 } & { { \stackrel { \mathrm { H } } { \operatorname { \wedge } } } \acute { \iota } \not \mathbb { L } } \end{array} \right. }\tag{11.34}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( x , y ) \delta ( x - x _ { 0 } ) \delta ( y - y _ { 0 } ) \mathrm { d } x \mathrm { d } y = f ( x _ { 0 } , y _ { 0 } )\tag{11.36}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta _ { a } ( x ) = { \frac { a } { \pi } } \operatorname { s i n c } ( a x )\tag{11.32}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta ( x , y ) = { \left\{ \begin{array} { l l } { \infty } & { x = y = 0 } \\
 { 0 } & { { \stackrel { \mathrm { H } } { \operatorname { \wedge } } } \acute { \iota } \not \mathbb { L } } \end{array} \right. }\tag{11.34}
$$

有可能建造若干个脉冲序列，序列中每个脉冲的宽度越来越窄，同时高度越来越大，使任何一个脉冲包含的面积都是单位面积。高度为 $\mathrm { a / L }$ 而宽度为 $\mathrm { L / a }$ 的方脉冲序列（其中 $\mathrm { a } { = } 1$ $^ { 2 , 3 , \cdots ) }$ 满足这个要求；高斯函数（11.11）式的序列

$$
\delta _ { a } ( x ) = \sqrt { \frac { a } { \pi } } \mathrm { e } ^ { - a x ^ { 2 } }\tag{11.31}
$$

（见图11.9）也满足这个要求；或 sinc函数的序列

$$
\delta _ { a } ( x ) = { \frac { a } { \pi } } \operatorname { s i n c } ( a x )\tag{11.32}
$$

同样也能够满足。这类趋向于筛选性质即

$$
\operatorname* { l i m } _ { a \to \infty } \int _ { - \infty } ^ { + \infty } \delta _ { a } ( x ) f ( x ) \mathrm { d } x = f ( 0 )\tag{11.

33}
$$

的瘦而高的函数序列叫做δ序列。可以想象 $\delta ( x )$ 是这个序列当 $a \to \infty$ 的收敛极限，这个想法常常很有用，但实际上并不严格正确。这些观念到二维的推广由下面的定义给出

图 11.9 高斯函数的序列

$$
\delta ( x , y ) = { \left\{ \begin{array} { l l } { \infty } & { x = y = 0 } \\
 { 0 } & { { \stackrel { \mathrm { H } } { \operatorname { \wedge } } } \acute { \iota } \not \mathbb { L } } \end{array} \right. }\tag{11.34}
$$

及

$$
\iint _ { - \infty } ^ { + \infty } \delta ( x , y ) \mathrm { d } x \mathrm { d } y = 1\tag{11.35}
$$

筛选性质这时变为

$$
\int _ { - \infty } ^ { + \infty } f ( x , y ) \delta ( x - x _ { 0 } ) \delta ( y - y _ { 0 } ) \mathrm { d } x \mathrm { d } y = f ( x _ { 0 } , y _ { 0 } )\tag{11.36}
$$

---

## 第 1286 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta ( x - x ^ { \prime } ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } { \mathrm { e } } ^ { - { \mathrm { i } } k ( x - x ^ { \prime } ) } { \mathrm { d } } k\tag{11.38}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ \delta ( x - x _ { 0 } ) \} = \mathrm { e } ^ { \mathrm { i } k x _ { 0 } }\tag{11.40}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \int _ { - \infty } ^ { + \infty } \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \mathrm { i } k ( x - x ^ { \prime } ) } \mathrm { d } k \right] f ( x ^ { \prime } ) \mathrm { d } x ^ { \prime }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ \delta ( x - x _ { 0 } ) \} = \int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \int _ { - \infty } ^ { + \infty } \delta ( x - x ^ { \prime } ) f ( x ^ { \prime } ) \mathrm { d } x ^ { \prime }\tag{11.37}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\delta ( x ) = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \mathrm { i } k x } \mathrm { d } k = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } k\tag{11.39}
$$

δ函数的另一种表示来自傅里叶积分（11.3）式，可以把它重写为

$$
f ( x ) = \int _ { - \infty } ^ { + \infty } \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \mathrm { i } k ( x - x ^ { \prime } ) } \mathrm { d } k \right] f ( x ^ { \prime } ) \mathrm { d } x ^ { \prime }
$$

于是

$$
f ( x ) = \int _ { - \infty } ^ { + \infty } \delta ( x - x ^ { \prime } ) f ( x ^ { \prime } ) \mathrm { d } x ^ { \prime }\tag{11.37}
$$

若

$$
\delta ( x - x ^ { \prime } ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } { \mathrm { e } } ^ { - { \mathrm { i } } k ( x - x ^ { \prime } ) } { \mathrm { d } } k\tag{11.38}
$$

（11.37）式与（11.30）式相同，因为根据定义由（11.29）式有 $\delta ( x - x ^ { \prime } ) = \delta ( x ^ { \prime } - x )$ 。(11.

30）式相同，因为根据定义由（11.29）式有 $\delta ( x - x ^ { \prime } ) = \delta ( x ^ { \prime } - x )$ 。(11.38)式中的（发散）积分除了在 $x = x ^ { \prime }$ 外处处为零。显然，当 $x ^ { \prime } = 0 \ , \delta ( x ) = \delta ( - x )$ ，并且

$$
\delta ( x ) = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - \mathrm { i } k x } \mathrm { d } k = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } k\tag{11.39}
$$

这意味着，通过（11.4）式，可以把δ函数看成1的傅里叶逆变换式，即 $\delta ( x ) = \mathcal { F } ^ { 1 } \{ 1 \}$ ，因而= $\mathcal { F } \{ \delta ( x ) \} = 1$ 。

我们可以想象一个方脉冲作傅里叶变换，方脉冲变得越来越窄，越来越高，它的变换式就变得越来越宽，直到最后脉冲的宽度变成无穷小，它的变换式则变成无限宽—换句话说，变成一个常数。

位移和相移

如果δ函数的尖峰从 $x = 0$ 移到 $x = x _ { 0 }$ ，它的变换式将改变相位而不是改变振幅振幅仍然等于1。为了看出这点，我们计算

$$
{ \mathcal { F } } \{ \delta ( x - x _ { 0 } ) \} = \int _ { - \infty } ^ { + \infty } \delta ( x - x _ { 0 } ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x
$$

由筛选性质（11.30）式，上式变为

$$
{ \mathcal { F } } \{ \delta ( x - x _ { 0 } ) \} = \mathrm { e } ^ { \mathrm { i } k x _ { 0 } }\tag{11.

40}
$$

我们看到，只是相位受影响，振幅仍然是1，和 $x _ { 0 } = 0$ 时一样。整个这个过程可以更直观地理解，如果我们换到时域中去，并且想象在 $t = 0$ 时刻产生一个无限窄的脉冲（例如一个火花)。它有无穷多个频率分量，这些分量在产生时刻 $\left( t = 0 \right)$ 初始都同相。反之，假设脉冲产生在 $t _ { 0 }$ 时刻。每一频率成分仍将产生，但此时各谐波分量是在 $t = t _ { 0 }$ 时刻同相。因此，如果向后倒推，那么每个分量在 $t = 0$ 时的相位必不相同，随具体频率而定。而且我们还知道，所有这些分量叠加的结果，除在 $t _ { 0 }$ 时刻外处处为零，因此，有一个与频率有关的相移是合理的。对于空域，这个相移在（11.40）式中很明显。注意它的确随空间角频率k变化。

对于空域，这个相移在（11.40）式中很明显。注意它的确随空间角频率k变化。

所有这些都普遍适用，我们看到，一个在空间（或时间）中移动了位置的函数的傅里叶变换式是未移动的函数的变换式乘一个指数函数，指数项与相位为线性关系（习题11.17）。当我们考虑几个分开的但在别的方面完全相同的点光源的像时，变换式的这一性质将特别有兴趣。可以依靠图11.10和图7.34从图上领会这个过程。要将方波向右移动 $\pi / 4$ ，基频波必须移动 $1 / 8$ 个波长（或者说1.0mm），每一分量也必须移动同一距离（即1.0mm）。所以每一分量的相位必须移动一个专属于它的大小，以产生一个1.0mm的位移。在这里，就是每个分量的相位移动 $m \pi / 4$ 0

---

## 第 1287 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( x ) \} = \mathrm { e } ^ { \mathrm { i } k d / 2 } + \mathrm { e } ^ { - \mathrm { i } k d / 2 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( x ) \} = \sum _ { j } \mathrm { e } ^ { \mathrm { i } k x _ { j } }
$$ (11.42)

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( x ) \} = \sum _ { j } \mathrm { e } ^ { \mathrm { i } k x _ { j } }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( x ) \} = 2 \cos ( k d / 2 )\tag{11.43}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \delta [ x - ( + d / 2 ) ] + \delta [ x - ( - d / 2 ) ]
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: (11.42)

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: (c) 图11.10一个移动的方波，它表明其每个分量波的相位的相应变化特别是，若有两个δ函数，一个在 $x _ { 0 } = d / 2$ 处，另一个在 $x _ { 0 } = - d / 2$ 处，

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \sum _ { j } \delta ( x - x _ { j } )\tag{11.41}
$$

[图像描述] part08_14dd3c6cb6fda64a0ad163a092eaae13461f71a644109bcda8d404370787de32.jpg

该图为正弦波函数示意图（a），横轴为x，纵轴为f(x)，显示函数y = (4/π) sin(kx)在区间[-λ/2, λ/2]内的形态。图中通过箭头标注“π/4 相移”，表明波形向右平移π/4。函数振幅为1，周期为λ，波数k=2π/λ。图示直观展示正弦波相位移动对波形形状的影响，常用于物理或数学教学中解释波动的相位概念，帮助理解波的传播与叠加原理。

[图像描述] part08_d171cbcc79200087b54eeee42be0faf7b74bd28ff35746e4f23872cc46f4eac5.jpg

该图为示意图，展示两个正弦波函数的叠加关系。横轴为x，纵轴未标名。实线为函数 $ \frac{4}{\pi} (\sin kx + \frac{1}{3} \sin 3kx) $，虚线为 $ \frac{4}{3\pi} \sin 3kx $。图中用方框标出实线波形在 $ x = \frac{3\pi}{4} $ 处与虚线波形存在“相移”关系。图示表明，叠加后的波形（实线）在高频分量（虚线）基础上，整体呈现更复杂的振荡形态，体现了傅里叶级数中基波与高次谐波叠加形成复合波形的教学意义。图中标注“(b)”为子图标识。

[图像描述] part08_d8a8291f44cfb5ac154fdad3514c0ddcdae22af61666e75460a5ef3e2250d808.jpg

该图为傅里叶级数示意图，展示函数 f(x) = (4/π)[sin(kx) + (1/3)sin(3kx) + (1/5)sin(5kx)] 与目标函数 (4/π)sin(5kx) 的对比。横轴为 x，图中虚线为级数前几项叠加后的波形，实线为目标函数。图示表明，随着正弦项增加，级数逼近目标函数，且在 x = 5π/4 处存在相移。此图用于教学傅里叶级数的收敛性与逼近原理。

正弦函数和余弦函数

前面我们看到（图11.1），如果手头的函数可以写成各个单个函数之和，它的变换式也直接是它各个分量函数的变换式之和。若我们有一串δ函数，均匀排开像一把梳子上的齿一样，

$$
f ( x ) = \sum _ { j } \delta ( x - x _ { j } )\tag{11.41}
$$

当项数为无穷多时，常称这个周期函数为comb(x）（comb为梳之意)。无论如何，它的变换式将简单地是形如（11.40）式的项之和：

$$
\mathcal { F } \{ f ( x ) \} = \sum _ { j } \mathrm { e } ^ { \mathrm { i } k x _ { j } }
$$



(11.42)

(11.42)





(c) 图11.10一个移动的方波，它表明其每个分量波的相位的相应变化特别是，若有两个δ函数，一个在 $x _ { 0 } = d / 2$ 处，另一个在 $x _ { 0 } = - d / 2$ 处，

$$
f ( x ) = \delta [ x - ( + d / 2 ) ] + \delta [ x - ( - d / 2 ) ]
$$

和

$$
\mathcal { F } \{ f ( x ) \} = \mathrm { e } ^ { \mathrm { i } k d / 2 } + \mathrm { e } ^ { - \mathrm { i } k d / 2 }
$$

它正是

$$
\mathcal { F } \{ f ( x ) \} = 2 \cos ( k d / 2 )\tag{11.43}
$$

---

## 第 1288 页

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 如图11.11中所示。于是这样两个对称的δ函数之和的变换式是余弦函数，反之亦然。合成的函数是一个实值偶函数，变换式 ${ \mathcal { F } } ( k ) = { \mathcal { F } } ( f ( x ) )$ 也是实值偶函数。这应当使我们想起用无限窄狭缝做的杨氏实验—以后我们会回到这个问题。如果像图11.12中那样改变一个δ函数的极性，那么合成的函数是非对称的，它是奇函数。 光学（第五版）

如图11.11中所示。于是这样两个对称的δ函数之和的变换式是余弦函数，反之亦然。合成的函数是一个实值偶函数，变换式 ${ \mathcal { F } } ( k ) = { \mathcal { F } } ( f ( x ) )$ 也是实值偶函数。这应当使我们想起用无限窄狭缝做的杨氏实验—以后我们会回到这个问题。如果像图11.12中那样改变一个δ函数的极性，那么合成的函数是非对称的，它是奇函数。

(a)

---

## 第 1289 页

[Source visual] 光学（第五版）重排版.pdf: (b)图11.11两个δ函数和它们的余弦函数变换
Context: 1288 $$
f ( x ) = \delta [ x - ( + d / 2 ) ] - \delta [ x - ( - d / 2 ) ]
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( x ) \} = \mathrm { e } ^ { \mathrm { i } k d / 2 } - \mathrm { e } ^ { - \mathrm { i } k d / 2 } = 2 i \sin ( k d / 2 )\tag{11.44}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \delta [ x - ( + d / 2 ) ] - \delta [ x - ( - d / 2 ) ]
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
B ( k ) = 2 \sin ( k d / 2 )\tag{11.45}
$$

(b)图11.11两个δ函数和它们的余弦函数变换

$$
f ( x ) = \delta [ x - ( + d / 2 ) ] - \delta [ x - ( - d / 2 ) ]
$$

及

$$
\mathcal { F } \{ f ( x ) \} = \mathrm { e } ^ { \mathrm { i } k d / 2 } - \mathrm { e } ^ { - \mathrm { i } k d / 2 } = 2 i \sin ( k d / 2 )\tag{11.44}
$$

于是实数值正弦变换（11.7）式是

$$
B ( k ) = 2 \sin ( k d / 2 )\tag{11.45}
$$

它也是一个奇函数。一般而言，实值奇函数的傅里叶变换式是虚值奇函数。

---

## 第 1290 页

[Source visual] 光学（第五版）重排版.pdf: 图11.12两个δ函数和它们的实值正弦函数变换式B(k)。F(k)）如（11.44）式中所示实际上仍为虚数。任何实值奇函数的变换式为虚值奇函数（见表11.1）
Context: 1289 这引起了一件有趣的事。我们还记得，有两种不同的方法考虑复值函数的变换：或作为实部与虚部之和，从（11.7a）式出发；或作为振幅与相位项之积，从（11.7b）式出发。余弦函数和正弦函数刚好是两个相当特别的函数：前者与纯实值贡献相联系，后者与纯虚值贡献相联系。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 这引起了一件有趣的事。我们还记得，有两种不同的方法考虑复值函数的变换：或作为实部与虚部之和，从（11.7a）式出发；或作为振幅与相位项之积，从（11.7b）式出发。余弦函数和正弦函数刚好是两个相当特别的函数：前者与纯实值贡献相联系，后者与纯虚值贡献相联系。绝大多数函数，甚至简谐函数，通常都是实部和虚部的组合。例如，一个余弦函数一旦有一小的移动，则得到的新函数在典型情况下既非奇函数又非偶函数，它既有实部又有虚部。而且，它仍可表示为余弦函数的振幅谱，只是发生了相应的相移（图11.13）。

[图像描述] part08_bd287b151dc1b4515685d41ffd42b31e0c81cc8f5ca8dc545b748544126aa2ba.jpg

该图为余弦函数示意图，横轴为 x，纵轴为 f(x)。函数表达式为 f(x) = A cos(k₀(x - x₀))，振幅为 A，波峰位于 x₀。图中展示周期性波动，左右两侧以省略号表示延续。此图用于教学，直观体现简谐波的数学模型：波形沿 x 轴平移，x₀ 为波峰初始位置，A 为振幅，k₀ 为波数。关键趋势是周期性重复的正弦波形态。

绝大多数函数，甚至简谐函数，通常都是实部和虚部的组合。例如，一个余弦函数一旦有一小的移动，则得到的新函数在典型情况下既非奇函数又非偶函数，它既有实部又有虚部。而且，它仍可表示为余弦函数的振幅谱，只是发生了相应的相移（图11.13）。注意，当余弦函数移动 $\lambda / 4$ 变成正弦函数时，两个分量δ函数之间的相对相差仍为π弧度。

而且，它仍可表示为余弦函数的振幅谱，只是发生了相应的相移（图11.13）。注意，当余弦函数移动 $\lambda / 4$ 变成正弦函数时，两个分量δ函数之间的相对相差仍为π弧度。 光学（第五版）

图11.12两个δ函数和它们的实值正弦函数变换式B(k)。F(k)）如（11.44）式中所示实际上仍为虚数。任何实值奇函数的变换式为虚值奇函数（见表11.1）

这引起了一件有趣的事。我们还记得，有两种不同的方法考虑复值函数的变换：或作为实部与虚部之和，从（11.7a）式出发；或作为振幅与相位项之积，从（11.7b）式出发。余弦函数和正弦函数刚好是两个相当特别的函数：前者与纯实值贡献相联系，后者与纯虚值贡献相联系。绝大多数函数，甚至简谐函数，通常都是实部和虚部的组合。例如，一个余弦函数一旦有一小的移动，则得到的新函数在典型情况下既非奇函数又非偶函数，它既有实部又有虚部。而且，它仍可表示为余弦函数的振幅谱，只是发生了相应的相移（图11.13）。

而且，它仍可表示为余弦函数的振幅谱，只是发生了相应的相移（图11.13）。注意，当余弦函数移动 $\lambda / 4$ 变成正弦函数时，两个分量δ函数之间的相对相差仍为π弧度。

---

## 第 1291 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.13 移动后的余弦函数的谱
Context: 图11.14以总结形式展示了若干个变换式，大多是简谐函数的。注意图11.14a中和图11.14b中的函数和变换式如何组合生成图11.14d中的函数和变换式。作为一条规则，简谐函数的频谱中的两个δ函数位于k轴上，与原点的距离等于f(x)的基频空间角频率。由于任何良性周期函数可以展开为傅里叶级数，它也可表示为一组δ函数对偶的阵列，每一对偶有相应的权重，离k原点的距离等于具体的简谐分量的空间角频率—任何周期函数的频谱是分立的。周期函数中最值得注意的是 comb(x)：如图 11.15 中所示，它的变换式也是 comb函数。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1290

[图像描述] part08_7e9b6ddf8667ef569e4efb8f6643e6697565f2aba6add5d3c5a8bceb9eee4241.jpg

该图为傅里叶变换的频谱示意图，横轴为波数k，纵轴为|F(k)|（傅里叶变换幅度）。图中在k = -k₀和k = +k₀处各有一个竖直箭头，表示频谱在对称位置出现两个尖峰，幅度相等，符合实偶函数的傅里叶变换特性。图中无其他数据点或曲线，仅示意两个离散频谱分量。此图教学上用于说明周期性信号或结构在频域的离散谱特征，常用于物理或工程中分析衍射、振动或信号处理中的频谱分布。

图 11.13 移动后的余弦函数的谱

图11.14以总结形式展示了若干个变换式，大多是简谐函数的。注意图11.14a中和图11.14b中的函数和变换式如何组合生成图11.14d中的函数和变换式。作为一条规则，简谐函数的频谱中的两个δ函数位于k轴上，与原点的距离等于f(x)的基频空间角频率。由于任何良性周期函数可以展开为傅里叶级数，它也可表示为一组δ函数对偶的阵列，每一对偶有相应的权重，离k原点的距离等于具体的简谐分量的空间角频率—任何周期函数的频谱是分立的。周期函数中最值得注意的是 comb(x)：如图 11.15 中所示，它的变换式也是 comb函数。

(a)

---

## 第 1292 页

[Source visual] 光学（第五版）重排版.pdf: 图11.14某些函数和它们的变换
Context: 1291 光学（第五版）

图11.14某些函数和它们的变换

---

## 第 1293 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 图11.16中的信号类似于一个单色波，取它有单一的空间频率 $k _ { 0 }$ 。为了真的做到这一点，必须把它当作不受图中的矩形框限制，因此它实际上是一个理想化的东西，正如时域中的单色波是理想化的一 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: 图11.15（a）comb函数及其变换式；（b）移动后的comb函数及其变换式
Context: 1292 11.3 光学应用

[图像描述] part08_be31bdd90f085945e9cfca21e59a4a7c225dde508a687d43a58f48444025a110.jpg

该图为一张灰度条纹示意图，无坐标轴、文字或公式。图中呈现多条平行、等间距的明暗交替竖直条纹，亮度从左至右呈周期性变化，构成视觉上的干涉或衍射图案。此图类型为条纹示意图，主要构成是周期性明暗条纹，关键趋势是空间周期性分布。它表达的教学含义是光学中的干涉或衍射现象，常用于说明光波叠加原理，如杨氏双缝干涉或光栅衍射，直观展示波的相位差导致的强度分布。

11.3 光学应用

11.3.1 二维像

为了理解一个二维像如何从它的傅里叶分量合成得出，我们来考察图11.16。图左边受余弦调制的黑白“条纹”图样是一个空间亮度信号。它有单一的空间频率，这个空间频率可以通过沿着垂直于条纹的水平x轴对条纹扫描来决定。

取信号的振幅对应于观察到的条纹反衬度，即， $( I _ { \mathrm { { m a x } } } - I _ { \mathrm { { m i n } } } ) / ( I _ { \mathrm { { m a x } } } + I _ { \mathrm { { m i n } } } )$ 。这个图样可以相对于当前的位置向右或向左移动，而不改变其空间频率或振幅，这相当于改变正弦函数的相位。这三个量—频率、振幅和相位—能够完备地描述这个亮度图样。

图11.16中的信号类似于一个单色波，取它有单一的空间频率 $k _ { 0 }$ 。

图11.16中的信号类似于一个单色波，取它有单一的空间频率 $k _ { 0 }$ 。为了真的做到这一点，必须把它当作不受图中的矩形框限制，因此它实际上是一个理想化的东西，正如时域中的单色波是理想化的一

---

## 第 1294 页

[Source visual] 光学（第五版）重排版.pdf: (b）图11.16（a）亮度的正弦式变化；（b）它的傅里叶变换
Context: 1293 样。数学上的正弦曲线在-1和+1之间振荡，平均值为0。对于在纸上印出的正弦变化亮度图，不可能是这种情况，因为它不可能有负值。因此，这个信号里必须包含一个零频率直流项，这一项将振荡向上提升，使它不至于变负（见图11.14d）。因此，我们将在正弦变化曲线上加一个常量，这个常量如图11.14a中所示。

(b）图11.16（a）亮度的正弦式变化；（b）它的傅里叶变换

样。数学上的正弦曲线在-1和+1之间振荡，平均值为0。对于在纸上印出的正弦变化亮度图，不可能是这种情况，因为它不可能有负值。因此，这个信号里必须包含一个零频率直流项，这一项将振荡向上提升，使它不至于变负（见图11.14d）。因此，我们将在正弦变化曲线上加一个常量，这个常量如图11.14a中所示。

这个常量究竟要将正弦变化曲线向上提升多高，使得信号不再为负，由具体的正弦变化图样决定；最小的提升量（即直流项）与最大的反衬度相适应。直流分量在这里像是一片均匀的灰色背景，必须出现在所有这一类的物理像中。它在图11.14a、图11.14d和图11.17中表示为一个频率为零的尖矛。若正弦变化曲线的振幅为A，要把正弦变化曲线全部升到水平

---

## 第 1295 页

[Source visual] 光学（第五版）重排版.pdf: 图11.17 对应于空间频率为 $k _ { 0 }$ 的正弦空间信号的两个δ函数尖矛。直流项将信号往上抬使它在0与+2A之间振动绝不变负。为使变换对称， $k _ { 0 }$ 尖矛分成两个，像图11.14d中那样轴之上成为正量，这个直流尖矛必须为2πA，如图11.14d所示。
Context: 1294 早先在图7.

14d所示。
Context: 1294 早先在图7.42中介绍了画一个关于正负空间频率对称的变换式的想法。我们那样做，既是因为复数表示自动会那样做，也是因为衍射图样就是这样在直流分量两边对称的。因此，我们的正弦空间信号在频率空间里将表示为图11.14d中那样：两个δ函数尖矛位于 $\pm k _ { 0 }$ ，在直流尖矛的两边。

14d中那样：两个δ函数尖矛位于 $\pm k _ { 0 }$ ，在直流尖矛的两边。因为 $k _ { 0 }$ 分量分成了两个以使变换对称，两个非零频率的尖矛的振幅为 $2 \pi A / 2$

图11.17 对应于空间频率为 $k _ { 0 }$ 的正弦空间信号的两个δ函数尖矛。直流项将信号往上抬使它在0与+2A之间振动绝不变负。为使变换对称， $k _ { 0 }$ 尖矛分成两个，像图11.14d中那样轴之上成为正量，这个直流尖矛必须为2πA，如图11.14d所示。

早先在图7.42中介绍了画一个关于正负空间频率对称的变换式的想法。我们那样做，既是因为复数表示自动会那样做，也是因为衍射图样就是这样在直流分量两边对称的。因此，我们的正弦空间信号在频率空间里将表示为图11.14d中那样：两个δ函数尖矛位于 $\pm k _ { 0 }$ ，在直流尖矛的两边。因为 $k _ { 0 }$ 分量分成了两个以使变换对称，两个非零频率的尖矛的振幅为 $2 \pi A / 2$

二维傅里叶变换示于图11.

16的右方，其中

每一个点或像素代表一个特定的傅里叶频率分量。中心点是直流项，在物理像系统中总是有这样一项。在它的两侧有两点，它们代表了正弦变化曲线。各像素的亮度代表了各个特定空间频率的傅里叶分量的大小，虽然在图11.16b中实际看不出来。这时，信号带是竖直的，因此频谱像素沿着一条与之垂直地穿过直流中心的水平线散布。频域中的这三个像素完全等价于相关联的亮度正弦曲线；它们告诉了我们为描述空域中的这个信号所需要知道的一切知识。

若空间信号的波长有变化，变换的像素之间的间隔将反向变化：空间波长越短，即空间频率越高，像素就分得越开，但是整个图样总是关于零点对称。在图11.

在图11.18中遇到了几个信号：（a）一个频率相当低的基频 $k _ { 0 }$ ，（b）它的3次谐波 $3 k _ { 0 }$ ，（c）它的5次谐波 $5 k _ { 0 }$ ，(d)它的7次谐波 $7 k _ { 0 }$ 。每个信号在中央有一条亮带，全都同相。每个信号的3个变换像素相隔得越来越远。一个像素离变换的中心（即离中心的直流值）的距离（在变换平面的任何方向上）越大，它的空间频率就越高。空间里的一个精细图样的变换需要高频分量（离中心远的像素)。不论多么复杂，任何物理变换沿着通过其中心的直线总是对称。

---

## 第 1296 页

[Source visual] 光学（第五版）重排版.pdf: 图11.18几个亮度正弦信号和它们的傅里叶变换。空间频率的范围从基频 $k _ { 0 }$ 到3倍频、5倍频和7 倍频谐波
Context: 1295 这里，我们利用了图11.1中所示的几个函数之和的变换就是这些函数单个变换之和的事实。因此，将图11.18中所示的几个不同频率的正弦信号相加，得出图11.19中复杂的带型图样。

因此，将图11.18中所示的几个不同频率的正弦信号相加，得出图11.19中复杂的带型图样。每个复杂图样的傅里叶变换就是单个变换式之和；随着中央条纹在信号序列中越来越亮和越来越窄，直流项越来越大，虽然看出这一点很不容易。这个过程使我们想起多光束衍射，在这个过程中，随着参加衍射的光束增多，主极大变得越来越细，越来越高。

图11.18几个亮度正弦信号和它们的傅里叶变换。空间频率的范围从基频 $k _ { 0 }$ 到3倍频、5倍频和7 倍频谐波

这里，我们利用了图11.1中所示的几个函数之和的变换就是这些函数单个变换之和的事实。因此，将图11.18中所示的几个不同频率的正弦信号相加，得出图11.19中复杂的带型图样。每个复杂图样的傅里叶变换就是单个变换式之和；随着中央条纹在信号序列中越来越亮和越来越窄，直流项越来越大，虽然看出这一点很不容易。这个过程使我们想起多光束衍射，在这个过程中，随着参加衍射的光束增多，主极大变得越来越细，越来越高。

现在设单个正弦信号旋转某个角度，像图11.3中那样。图11.20中的信号的空间波长和振幅都和图11.16中的一样，不加改变。

3中那样。图11.20中的信号的空间波长和振幅都和图11.16中的一样，不加改变。斜过来的信号（仍然假设它是无界的）给出的变换和以前一样，仍是3个δ函数。与以前相同，这3个像素位于一条与信号条垂直的直线上，因此与信号旋转一个相同的角度。在上面讨论的一切情形里，如果取每个变换式（即那些δ函数）的逆变换，将会复制出原来的空间信号。

现在将图11.20a中斜过来的信号加到图11.18中的最低频信号上去。换句话说，将图11.21a和图11.21b合并，产生出图11.21c左方的图样。这个合成信号的变换式是其组成成分的单个变换式之和，即，三个水平的δ点躺在三个斜着排的δ点上。这也让我们开始知道，通过将许多在不同方向、跨越很宽的空间频率范围的正弦项相加，可以生成多么复杂的像。

我们还记得，蒙娜丽莎像及其傅里叶变换由成千上万个频率像素构成（图7.50）。考虑这个变换，画一条直线通过其中心。这条直线上任何一个像素对应于垂直于这条直线上的一个特定的正弦亮度分布，其空间频率正比于它同直流中心的距离。

所有这一切在下面从图11.22a起始的几张照片里都会发生。我们从一张爱因斯坦年轻时的照片开始，这张照片有点像素化①，先不管这个。我们想要的是表明一幅图像如何从一定的频率范围和方向范围内的空间正弦函数综合得出。这幅像的完整的傅里叶变换在图11.22b中给出。我们要逐步地做这件事，并且不做完，以造出爱因斯坦肖像的仿冒物。沿着中心的水平直线向外走，遇到的像素对应于竖直方向的频率越来越高的亮度变换正弦曲线。

沿着通过直流像素的任何一条直线都是如此，垂直于直线的是亮度按正弦变化的亮带。

---

## 第 1297 页

[Source visual] 光学（第五版）重排版.pdf: 图11.19正弦信号的组合和它们的频谱。参看图11.17，看到这里的（c）是 $1 k _ { 0 }$ 信号和 $3 k _ { 0 }$ 信号之和，（e）是 $1 k _ { 0 }$ 信号、 $3 k _ { 0 }$ 信号和 $5 k _ { 0 }$ 信号之和， ${ \bf \Pi } ( { \bf g } )$ 是 $1 k _ { 0 }$ $3 k _ { 0 }$ $5 k _ { 0 }$ 和 $7 k _ { 0 }$

\Pi } ( { \bf g } )$ 是 $1 k _ { 0 }$ $3 k _ { 0 }$ $5 k _ { 0 }$ 和 $7 k _ { 0 }$ 信号之和
Context: 1296 仅仅让30条在不同方向上有不同空间频率的亮度变化正弦曲线相加（图11.23b），就已隐约出现了一张人像，不过还很难使我们联想到这位伟人。

23b），就已隐约出现了一张人像，不过还很难使我们联想到这位伟人。尽管如此，好像还是出现了一张脸：两只眼睛，一个鼻子，甚至还能辨认出一把小胡子（图11.23a）。在傅里叶变换中加上更多项（图11.24b），就得出一幅可以清晰辨认出的爱因斯坦像（图11.24a）。

图11.19正弦信号的组合和它们的频谱。参看图11.17，看到这里的（c）是 $1 k _ { 0 }$ 信号和 $3 k _ { 0 }$ 信号之和，（e）是 $1 k _ { 0 }$ 信号、 $3 k _ { 0 }$ 信号和 $5 k _ { 0 }$ 信号之和， ${ \bf \Pi } ( { \bf g } )$ 是 $1 k _ { 0 }$ $3 k _ { 0 }$ $5 k _ { 0 }$ 和 $7 k _ { 0 }$ 信号之和

仅仅让30条在不同方向上有不同空间频率的亮度变化正弦曲线相加（图11.23b），就已隐约出现了一张人像，不过还很难使我们联想到这位伟人。尽管如此，好像还是出现了一张脸：两只眼睛，一个鼻子，甚至还能辨认出一把小胡子（图11.23a）。在傅里叶变换中加上更多项（图11.24b），就得出一幅可以清晰辨认出的爱因斯坦像（图11.24a）。

---

## 第 1298 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1297

[Source visual] 光学（第五版）重排版.pdf: (a) (b)图11.20一个斜过来的正弦信号及其傅里叶变换
Context: 光学（第五版）

[图像描述] part08_92c798a6715a46316a94c05df1af1b5763fbd007dd90f8e8e33adcef031aa9bd.jpg

该图为灰度热力图，呈现从左上至右下方向的周期性明暗条纹。图中无文字、公式、坐标轴或图例。其主要构成是均匀分布的斜向条纹，亮度在高亮与深灰间交替，形成规则干涉图案。该图表达的是光的干涉或衍射现象，常用于物理教学或材料科学中演示波的叠加原理，直观展示周期性强度分布。无额外标注或数据。

(a)
(b)图11.20一个斜过来的正弦信号及其傅里叶变换

---

## 第 1299 页

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 1298 光学（第五版）

(a)

---

## 第 1300 页

[Source visual] 光学（第五版）重排版.pdf: (b)
Context: 1299 光学（第五版）

(b)

---

## 第 1301 页

[Source visual] 光学（第五版）重排版.pdf: (c) 图11.21两个正弦信号（a）和（b）相加得出（c）和它们的傅里叶变换
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1300

[图像描述] part08_bc4b29f077479ddb59383c666ee6a04386c1ab1134f188a497f90669bf5ba9b8.jpg

该图为一张灰度图像，无任何文字、坐标轴、图例或公式。图中呈现由明暗相间的斜向条纹构成的周期性干涉图案，是典型的光的干涉或衍射现象示意图。其主要构成是沿对角线方向分布的明暗带，明带代表光强增强区，暗带代表光强减弱区，条纹间距均匀，表明相干光源产生的稳定干涉图样。该图用于直观展示波动光学中的干涉原理，教学上常用于说明光波叠加如何形成强度分布，是理解光的波动性与干涉条件的基础视觉材料。

(c)
图11.21两个正弦信号（a）和（b）相加得出（c）和它们的傅里叶变换

---

## 第 1302 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1301

[Source visual] 光学（第五版）重排版.pdf: (a) (b) 图11.22（a）爱因斯坦的一幅有些像素化的肖像。（b）这幅爱因斯坦肖像的傅里叶变换
Context: 光学（第五版）

[图像描述] part08_0a166bc7d71c31fba803852545297c3699cc69deb23ed3f1c80987f1fc1fbd12.jpg

该图为阿尔伯特·爱因斯坦的黑白肖像照，图像分辨率极低，呈像素化模糊状态，无法辨识清晰面部细节或文字。图中无坐标轴、公式、图例或文字标注。从视觉形态判断，它是一张人物肖像图，主要构成是人物头部与肩部轮廓，背景为单一暗色。该图无数据趋势或技术图表特征，其教学或技术含义在于作为历史人物的视觉标识，用于关联其科学贡献（如相对论），但图本身不承载可分析的数据或技术信息。

(a)
(b)
图11.22（a）爱因斯坦的一幅有些像素化的肖像。（b）这幅爱因斯坦肖像的傅里叶变换

---

## 第 1303 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1302

[Source visual] 光学（第五版）重排版.pdf: (a) (b)
Context: 光学（第五版）

[图像描述] part08_a619b9130ebafabf7cdb5c38fdf2d68594ae1535a6f56f48fdc5e216c54d042f.jpg

该图像因分辨率极低且严重模糊，无法辨识任何文字、公式、坐标轴、图例或明确的视觉结构。图中呈现为灰度噪点与斑块，无任何可识别的教学或技术含义。无法判断其类型（如示意图、折线图等），因缺乏可分析的视觉元素。该图不包含任何可引用的文本或数据信息，无法用于支持模型理解或作答。

(a)
(b)

---

## 第 1304 页

[Source visual] 光学（第五版）重排版.pdf: 图11.23在傅里叶变换中取30个像素（b），已能开始看到爱因斯坦像在（a）中出现
Context: 1303

[Source visual] 光学（第五版）重排版.pdf: (a) (b）图11.24在傅里叶变换中取更多像素（b），爱因斯坦像就出来了（a）
Context: 光学（第五版）

图11.23在傅里叶变换中取30个像素（b），已能开始看到爱因斯坦像在（a）中出现

(a)
(b）图11.24在傅里叶变换中取更多像素（b），爱因斯坦像就出来了（a）

---

## 第 1305 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
g ( Y , Z ) = { \mathcal { L } } \left\{ \iint _ { - \infty } ^ { + \infty } f \left( y ^ { \prime } , z ^ { \prime } \right) \delta \left( y ^ { \prime } - y \right) \delta \left( z ^ { \prime } - z \right) d y ^ { \prime } d z ^ { \prime } \right\}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
g ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } f \left( y ^ { \prime } , z ^ { \prime } \right) \mathcal { L } \left\{ \delta \left( y ^ { \prime } - y \right) \delta \left( z ^ { \prime } - z \right) \right\} d y ^ { \prime } d z ^ { \prime }\tag{11.47}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
g ( Y , Z ) = \mathcal { L } \{ f ( y , z ) \}\tag{11.46}
$$

11.3.2 线性系统

傅里叶方法提供了一个特别优美的框架，从它发展出一种对成像的描述方式。大体而言，这就是我们往下讨论的大方向，虽然为了推演要用的数学，免不了唠叨一些次要的离题话。

这个分析的关键之点是线性系统的概念，它是用其输入-输出关系来定义的。设一个输入信号 $f ( y , z )$ 通过某个光学系统后得到一个输出 $g ( Y , Z )$ 。我们称这个系统是线性的，若：

1. $f ( y , z )$ 乘一常数a后产生的输出为 $a g ( Y , Z )$

1. 当输入是两个（或多个）函数的加权和 $a f _ { 1 } ( y , z ) + b f _ { 2 } ( y , z )$ 时，输出的形式相似为$a g _ { 1 } ( Y , Z ) + b g _ { 2 } ( Y , Z )$ ，其中 $g _ { 1 } ( Y , Z )$ 和 $g _ { 2 } ( Y , Z )$ 分別是 $f _ { 1 } ( y , z )$ 和 $f _ { 2 } ( y , z )$ 产生的输出。

Z )$ 分別是 $f _ { 1 } ( y , z )$ 和 $f _ { 2 } ( y , z )$ 产生的输出。

此外，若一线性系统具有平稳性，即改变输入的位置只是改变输出的位置而不改变它的函数形式，这个线性系统是空间不变的。这句话背后的意思是，光学系统产生的输出，可以当作物上每个点引起的输出的线性叠加来处理。事实上，如果用符号 ${ \mathcal { L } } \{ \}$ 代表线性系统的运作，则输入和输出可以写成

$$
g ( Y , Z ) = \mathcal { L } \{ f ( y , z ) \}\tag{11.46}
$$

用δ函数的筛选性质（11.36）式，上式变成

$$
g ( Y , Z ) = { \mathcal { L } } \left\{ \iint _ { - \infty } ^ { + \infty } f \left( y ^ { \prime } , z ^ { \prime } \right) \delta \left( y ^ { \prime } - y \right) \delta \left( z ^ { \prime } - z \right) d y ^ { \prime } d z ^ { \prime } \right\}
$$

积分式将 $f ( y ,

z )$ 表示为基元δ函数的线性组合，每个δ函数上加权重 $f ( y ^ { \prime } , z ^ { \prime } )$ 。从第二个线性条件得，系统的算符可以等价地作用于每个基元函数；于是

$$
g ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } f \left( y ^ { \prime } , z ^ { \prime } \right) \mathcal { L } \left\{ \delta \left( y ^ { \prime } - y \right) \delta \left( z ^ { \prime } - z \right) \right\} d y ^ { \prime } d z ^ { \prime }\tag{11.47}
$$

量 $\mathcal { L } \{ \delta ( y ^ { \prime } - y ) \delta ( z ^ { \prime } - z ) \}$ 是系统对位于输入空间的 $( y ^ { \prime } , z ^ { \prime } )$ 点上的δ函数的响应——它叫脉冲响应。显然，已知一个系统的脉冲响应，则输出可以通过（11.47）式直接由输入决定。若基元光源是相于的，输入信号和输出信号必定是电场；若是非相于的，它们是通量密度。

考虑图11.25中画的自发光光源因而它是非相干光源。

考虑图11.25中画的自发光光源因而它是非相干光源。可以想象物平面 $\Sigma _ { 0 }$ 上每一点都发光，发出的光由光学系统处理。射出的光在焦平面或像平面上生成一个亮点。此外，假定物平面和像平面之间的放大率为1。这时像将和原物一样大小并且是正立的，这使它的处理暂时更容易些。注意，若放大率 $( M _ { T } )$ 大于1，像将比物大。因此，全部结构细节将更大和更宽，从而将综合出像的简谐分量的空间频率将会比物的空间频率低。例如，若物是一张按正弦规律变化的黑白线图样（一个正弦振幅光

---

## 第 1306 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.25 一个透镜系统成像
Context: 1305 栅)，它成的像的极大之间的间隔将更大，因此空间频率更低。此外，像的辐照度将会减小到 $1 / M _ { T } ^ { 2 }$ ，因为像的面积将增大到 $M _ { T } ^ { 2 }$ 倍。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathrm { d } I _ { i } ( Y , Z ) = \mathfrak { S } ( y , z ; Y , Z ) I _ { 0 } ( y , z ) \mathrm { d } y \mathrm { d } z\tag{11.48}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Y , Z ) = A \mathfrak { S } ( y _ { 0 } , z _ { 0 } ; Y , Z )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Y , Z ) = A \int _ { - \infty } ^ { + \infty } \delta ( y - y _ { 0 } ) \delta ( z - z _ { 0 } ) \mathfrak { S } ( y , z ; Y , Z ) d y d z
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Y , Z ) = \int _ { - \infty } ^ { + \infty } I _ { 0 } ( y , z ) \mathfrak { S } ( y , z ; Y , Z ) d y d z\tag{11.49}
$$

图 11.25 一个透镜系统成像

栅)，它成的像的极大之间的间隔将更大，因此空间频率更低。此外，像的辐照度将会减小到 $1 / M _ { T } ^ { 2 }$ ，因为像的面积将增大到 $M _ { T } ^ { 2 }$ 倍。

若 $I _ { 0 } ( y , z )$ 是物平面上的辐照度分布，那么位于 $( y , z )$ 点的面元 dydz 发射的辐射通量为

$I _ { 0 } ( y , z ) \mathrm { d } y \mathrm { d } z$ 。由于衍射（和可能出现的像差），这束光在像平面的有限大小面积上散开为一个模糊的亮斑，而不是聚焦到一点。辐射通量的散开在数学上用一个函数 ${ \mathfrak { S } } ( y , z ; Y , Z )$ 描写，使得从 dydz到达像点的通量密度为

$$
\mathrm { d } I _ { i } ( Y , Z ) = \mathfrak { S } ( y , z ; Y , Z ) I _ { 0 } ( y , z ) \mathrm { d } y \mathrm { d } z\tag{11.48}
$$

这就是像平面上(Y,

z ; Y , Z ) I _ { 0 } ( y , z ) \mathrm { d } y \mathrm { d } z\tag{11.48}
$$

这就是像平面上(Y,Z) 处的光斑， ${ \mathfrak { S } } ( y , z ; Y , Z )$ 叫做点扩展函数。换句话说，当光源面元 dydz 上的辐照度 $I _ { 0 } ( y , z )$ 为 $\mathrm { 1 W / m ^ { 2 } }$ 时， $\mathfrak { S } ( y , z ; Y , Z ) \mathrm { d y d z }$ 便是它在像平面上产生的辐照度分布。由于光源是非相干的，它的每个面元对通量密度的贡献相加，因此

$$
I _ { i } ( Y , Z ) = \int _ { - \infty } ^ { + \infty } I _ { 0 } ( y , z ) \mathfrak { S } ( y , z ; Y , Z ) d y d z\tag{11.49}
$$

在一个无像差的“理想”衍射置限光学系统中， ${ \mathfrak { S } } ( y , z ; Y , Z )$ 的形状对应于 $( y , z )$ 点上的点光源的衍射图样。

z ; Y , Z )$ 的形状对应于 $( y , z )$ 点上的点光源的衍射图样。显然，如果我们使输入等于中心在 $( y _ { 0 } , z _ { 0 } )$ 点的δ脉冲，则 $I _ { 0 } ( y , z ) =$ $A \delta ( y - y _ { 0 } ) \delta ( z - z _ { 0 } )$ 。这里大小为1的常量A带有所需的单位（即辐照度乘面积）。于是

$$
I _ { i } ( Y , Z ) = A \int _ { - \infty } ^ { + \infty } \delta ( y - y _ { 0 } ) \delta ( z - z _ { 0 } ) \mathfrak { S } ( y , z ; Y , Z ) d y d z
$$

因此由筛选性质

$$
I _ { i } ( Y , Z ) = A \mathfrak { S } ( y _ { 0 } , z _ { 0 } ; Y , Z )
$$

---

## 第 1307 页

[Source visual] 光学（第五版）重排版.pdf: 图11.26点扩展函数：光学系统用一个点光源输入产生的辐照度
Context: 若系统是空间不变的，点光源输入可以在物平面上移动，这除了改变它的像的位置外，不带来任何别的影响。等效地，我们也可以说任何一点 $( y , z )$ 的扩展函数相同。但实际上，扩展函数会变，不过即使如此，也可以把像平面分成许多小区域，在每个小区域里 $S$ 不明显变化，于是，若物因而其像足够小，可以认为系统是空间不变的。我们可以想象在 $\Sigma _ { i }$ 的每个高斯像点上有一个扩展函数，每一个乘一个不同的权重因子 $I _ { 0 } ( y , z )$ ，但是都有与 $( y , z )$ 无关的相同的一般形状。

z )$ ，但是都有与 $( y , z )$ 无关的相同的一般形状。由于已令放大率等于1，任何物点和共轭像点的坐标值的大小相同。 若是和相干光打交道，我们还是要考虑系统如何作用于输入的δ脉冲，但这时δ脉冲代表的是场的振幅。产生的像再一次用一个扩展函数描述，不过它是一个振幅扩展函数。对一个衍射置限的圆孔径，其振幅扩展函数与图10.36b相像。最后，我们还必须关心相干场相互作用时在像平面上将会发生的于涉。与之相反，对于非相于的物点，发生在像平面上的过程仅仅是对重叠的辐照度求和，像图11.27中对一个维度画的那样。每个点光源有自己的

点扩展函数的函数形式与一个δ脉冲输入产生的像完全相同。它就是系统的脉冲响应[比较（11.47）式和（11.49）式]，不论系统在光学上是否理想。在一个很好地校正过的系统中，δ就是中心在高斯像点的爱里辐照度分布函数（10.56）式，只差一个相乘的常数因子（图11.26)。

若系统是空间不变的，点光源输入可以在物平面上移动，这除了改变它的像的位置外，不带来任何别的影响。等效地，我们也可以说任何一点 $( y , z )$ 的扩展函数相同。但实际上，扩展函数会变，不过即使如此，也可以把像平面分成许多小区域，在每个小区域里 $S$ 不明显变化，于是，若物因而其像足够小，可以认为系统是空间不变的。我们可以想象在 $\Sigma _ { i }$ 的每个高斯像点上有一个扩展函数，每一个乘一个不同的权重因子 $I _ { 0 } ( y , z )$ ，但是都有与 $( y , z )$ 无关的相同的一般形状。

z )$ ，但是都有与 $( y , z )$ 无关的相同的一般形状。由于已令放大率等于1，任何物点和共轭像点的坐标值的大小相同。

图11.26点扩展函数：光学系统用一个点光源输入产生的辐照度

若是和相干光打交道，我们还是要考虑系统如何作用于输入的δ脉冲，但这时δ脉冲代表的是场的振幅。产生的像再一次用一个扩展函数描述，不过它是一个振幅扩展函数。对一个衍射置限的圆孔径，其振幅扩展函数与图10.36b相像。最后，我们还必须关心相干场相互作用时在像平面上将会发生的于涉。与之相反，对于非相于的物点，发生在像平面上的过程仅仅是对重叠的辐照度求和，像图11.27中对一个维度画的那样。每个点光源有自己的强度，对应于一个适当标度的δ脉冲，在像平面上，每个这样的脉冲都经由扩展函数变得轮廓不清。

一切重叠的贡献之和便是像的辐照度。

---

## 第 1308 页

[Source visual] 光学（第五版）重排版.pdf: (b) (c)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1307

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 我们还必须关心相干场相互作用时在像平面上将会发生的于涉。与之相反，对于非相于的物点，发生在像平面上的过程仅仅是对重叠的辐照度求和，像图11.27中对一个维度画的那样。每个点光源有自己的强度，对应于一个适当标度的δ脉冲，在像平面上，每个这样的脉冲都经由扩展函数变得轮廓不清。一切重叠的贡献之和便是像的辐照度。 (a) (b) (c) (d) ![](images/part08_b64859307bdc5423e5cbe8b36d85311b60

[图像描述] part08_9f0ee57c5fd73821f09aeca3fc6e96a348595aac2913b79b461c1f8bbb04ec87.jpg

该图为一维光强分布示意图，横轴为 y 轴，标注“y”，代表空间位置。图中多个竖直箭头表示光强分布，箭头高度代表光强大小。右侧最高箭头标注为 I₀，是参考强度；其余箭头高度不等，显示光强随位置变化。图中无坐标刻度、图例或公式。此图用于直观展示光强在空间上的非均匀分布，教学上用于说明光场的空间特性，如衍射、干涉或聚焦等现象中强度的局部增强与衰减。

(a)

(b)
(c)

---

## 第 1309 页

[Source visual] 光学（第五版）重排版.pdf: (d) 图11.27这里（a）首先与（b）卷积生成（c），然后与（d）卷积生成（e）。生成的图样是所有扩展开的贡献之和，如（e）中的虚线所示
Context: ${ \mathfrak { S } } ( y , z ; Y , Z )$ 对像空间和物空间变量有何种依赖关系？就其中心的位置而言，扩展函数只能依赖 $( y , z )$ 。于是 ${ \mathfrak { S } } ( y , z ; Y , Z )$ 在 $\Sigma _ { i }$ 上任意一点的值仅仅依赖于这一点离的中心所在的特定的高斯像点 $( Y = y , Z = z )$ 的距离（图11.28）。换句话说

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathfrak { S } ( y , z ; Y , Z ) = \mathfrak { S } ( Y - y , Z - z )\tag{11.50}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1308

[图像描述] part08_d9b5f0168fa3adf90de41796ad67b3658014828b6e4e999e874ce66cea9f6b20.jpg

该图为单峰对称的钟形曲线示意图，纵轴标注为 S(y, Y)，横轴无具体刻度或标签。曲线呈典型高斯分布形态，峰值位于纵轴正半轴，左右对称，两端渐近于横轴。图中未见坐标轴刻度、图例或公式。该图表达的核心教学或技术含义是：S(y, Y) 作为某概率密度函数或相似度函数，其值在中心点 y=Y 处最大，且随与中心点距离增大而单调递减，常用于描述数据分布、匹配度或信号强度等在中心处最优、边缘衰减的物理或数学现象。

(d)
图11.27这里（a）首先与（b）卷积生成（c），然后与（d）卷积生成（e）。生成的图样是所有扩展开的贡献之和，如（e）中的虚线所示

${ \mathfrak { S } } ( y , z ; Y , Z )$ 对像空间和物空间变量有何种依赖关系？就其中心的位置而言，扩展函数只能依赖 $( y , z )$ 。于是 ${ \mathfrak { S } } ( y , z ; Y , Z )$ 在 $\Sigma _ { i }$ 上任意一点的值仅仅依赖于这一点离的中心所在的特定的高斯像点 $( Y = y , Z = z )$ 的距离（图11.28）。换句话说

$$
\mathfrak { S } ( y , z ; Y , Z ) = \mathfrak { S } ( Y - y , Z - z )\tag{11.50}
$$

当物点在中心轴上 $( y = 0 \ , \ z = 0 \ )$ 时，高斯像点也在中心轴上，这时扩展函数正好是${ \mathfrak { S } } ( Y , Z )$ ，如图11.26中所示。在空间不变和非相干光的情况下

---

## 第 1310 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1309 光学（第五版）

[图像描述] part08_aebe832f37e4c9f7f3d7cddc874b13e3cd25c9f29f294e37abd32a4aba26b75f.jpg

该图为冲激函数示意图。横轴为 Y，纵轴为 δ(Y - y)。图中在 Y = y 处出现一个尖峰，其高度标注为 δ(Y - y)，表示狄拉克δ函数在该点的值。图中还标注了 Y 和 y 两水平线，以及它们的间距 (Y - y)，用于说明δ函数的定义域。该图用于直观展示δ函数在一点处无限高、面积为1的特性，是信号与系统、数学物理中描述集中点源或瞬时脉冲的核心概念图示。

光学（第五版）





     1310

---

## 第 1311 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Y , Z ) = \int _ { - \infty } ^ { + \infty } I _ { 0 } ( y , z ) S ( Y - y , Z - z ) \mathrm { d } y \mathrm { d } z\tag{11.51}
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.28 点扩展函数
Context: 1310 $$
I _ { i } ( Y , Z ) = \int _ { - \infty } ^ { + \infty } I _ { 0 } ( y , z ) S ( Y - y , Z - z ) \mathrm { d } y \mathrm { d } z\tag{11.51}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
g ( X ) = \int _ { - \infty } ^ { + \infty } f ( x ) h ( X - x ) \mathrm { d } x\tag{11.52}
$$

图 11.28 点扩展函数

$$
I _ { i } ( Y , Z ) = \int _ { - \infty } ^ { + \infty } I _ { 0 } ( y , z ) S ( Y - y , Z - z ) \mathrm { d } y \mathrm { d } z\tag{11.51}
$$

11.3.3 卷积积分

图11.27是组成物的各个点源δ函数的分布的一个一维表示。对应的像实质上是这样得到的：将一个有适当权重的点扩展函数“分到” $\Sigma _ { i }$ 上每一像点位置，然后将每一点上沿Y方向的贡献相加。这种将一个函数分到另一个函数的每一点上（并被加以权重）的过程叫做求卷积，我们说，求一个函数 $I _ { 0 } ( y )$ 与另一函数 ${ \mathfrak { S } } ( y , Y )$ 的卷积，或倒过来，求 ${ \mathfrak { S } } ( y , Y )$ 与 $I _ { 0 } ( y )$ 的卷积。

这一运算同样也可在二维进行，（11.51）式所谓的卷积积分实际上做的就是这件事。

这一运算同样也可在二维进行，（11.51）式所谓的卷积积分实际上做的就是这件事。相应的描述两个函数 $f ( x )$ 和 $h ( x )$ 的卷积的一维表示式

$$
g ( X ) = \int _ { - \infty } ^ { + \infty } f ( x ) h ( X - x ) \mathrm { d } x\tag{11.52}
$$

更容易理解些。在图11.27中，两个函数之一是一群δ脉冲，卷积运算特别容易直观摹想。我们仍然可以将任何一个函数想象为由一个“紧密堆集”的δ脉冲连续统组成，并按这种方式来处理它。现在我们来较为细致地考察一下，要实际求卷积，（11.52）式中的积分数学上应如何处理。这个过程的实质特征示于图11.29中。在输出空间某点 $X _ { 1 }$ 生成的信号 $g ( X _ { 1 } )$

---

## 第 1312 页

[Source visual] 光学（第五版）重排版.pdf: 图11.29加权的扩展函数的交叠
Context: 是存在于 $X _ { 1 }$ 点的一切交叠的单个贡献的线性叠加。换言之，光源的每一线元dx产生一个特定强度的信号 $f ( x ) \mathrm { d } x$ ，然后它被系统散开到高斯像点 $\left( X = x \right)$ 周围的一个区域里。于是 $X _ { 1 }$ 点的输出为 $\mathrm { d g } ( X _ { 1 } ) = f ( x ) h ( X _ { 1 } - x ) \mathrm { d } x$ 。积分把来自光源各个线元的所有这些贡献相加。当然，离 $\Sigma _ { \mathrm { i } }$ 上给定点越远的线元的贡献越小，因为扩展函数通常随距离加大而下降。

于是我们可以想象f(x)为一个一维辐照度分布，如图11.30中所示的一系列竖直光带。如果一维的线扩展函数 h(X－x)是图11.30d 中所示的那样，产生的像就只会是输入的有些模糊的变形（图11.30e）。 现在我们将卷积更多地当作一个数学实体来考察。实际上它是一个相当微妙的东西，它实现的过程肯定不是乍一看就一目了然的；因此，让我们从一个稍许不同的观点来研究它

是存在于 $X _ { 1 }$ 点的一切交叠的单个贡献的线性叠加。换言之，光源的每一线元dx产生一个特定强度的信号 $f ( x ) \mathrm { d } x$ ，然后它被系统散开到高斯像点 $\left( X = x \right)$ 周围的一个区域里。于是 $X _ { 1 }$ 点的输出为 $\mathrm { d g } ( X _ { 1 } ) = f ( x ) h ( X _ { 1 } - x ) \mathrm { d } x$ 。积分把来自光源各个线元的所有这些贡献相加。当然，离 $\Sigma _ { \mathrm { i } }$ 上给定点越远的线元的贡献越小，因为扩展函数通常随距离加大而下降。于是我们可以想象f(x)为一个一维辐照度分布，如图11.30中所示的一系列竖直光带。如果一维的线扩展函数 h(X－x)是图11.30d 中所示的那样，产生的像就只会是输入的有些模糊的变形（图11.30e）。

图11.

30d 中所示的那样，产生的像就只会是输入的有些模糊的变形（图11.30e）。

图11.29加权的扩展函数的交叠

现在我们将卷积更多地当作一个数学实体来考察。实际上它是一个相当微妙的东西，它实现的过程肯定不是乍一看就一目了然的；因此，让我们从一个稍许不同的观点来研究它。于是，我们将有两种考虑卷积积分的方式，我们将证明，两种方式是等效的。

---

## 第 1313 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1312 光学（第五版）

[图像描述] part08_ce694f672bb672c474216523b5177d683fd378ad9bfc6d7b563b0379c97310b5.jpg

该图由三部分组成：(a) 原始信号 f(x) 的折线图；(b) 单位冲激函数 h₁(X-x) 的示意图；(c) 信号 f(x) 与 h₁(X-x) 的卷积结果 g₁(x)。图中坐标轴为 x 和 y，图例标注 f(x)、h₁(X-x)、g₁(x)。图 (c) 显示 g₁(x) 的形状是 f(x) 与冲激函数卷积后形成的平滑响应。此图用于说明信号处理中的卷积运算原理，即输入信号与系统冲激响应的卷积得到输出响应，是理解线性时不变系统分析的基础。

光学（第五版）





     1313

---

## 第 1314 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1313

[Source visual] 光学（第五版）重排版.pdf: 图11.30在（a）中，辐照度分布被转化为一个函数f(x）。这个函数与与δ函数（b）卷积产生 $f ( x )$ 的一个复制品。与之对比，f(x)与（d）中的扩展函数 $h _ { 2 }$ 的卷积则给出一条被光滑化的曲线，由（e）中的 $g _ { 2 } ( x )$ 表示
Context: 设 h(x) 为图 11.31a 中的非对称函数。于是 $h ( - x )$ 如图11.

[图像描述] part08_a316ba71e43b91c18a2ddb77ddab3e1c45bb966843ded4b7b2113b8c0d935b18.jpg

该图为一维核函数示意图，横轴为X，纵轴为h₁(X−x)，表示以x为中心的核密度函数。图中曲线呈对称钟形，峰值位于x处，随|X−x|增大而衰减至零，典型于高斯核或类似平滑函数。此图用于说明核密度估计中，每个样本点x贡献一个局部加权函数，用于平滑数据以估计概率密度。教学上强调核函数在非参数统计、机器学习（如K近邻、SVM核）中的核心作用。

31a 中的非对称函数。于是 $h ( - x )$ 如图11.31b中所示，它移动后的形式 $h ( X - x )$ 则示于图 11.30c 中。f(x) [画在 11.30d 中] 和 $h ( x )$ 的卷积是（11.52）式给出的 $g ( X )$ 。常常把这个卷积更简洁地写成 $f ( x ) \otimes h ( x )$ 。积分只是说，对于所有x值，积函数 $f ( x ) h ( X - x )$ 之下的面积为 $g ( x )$ 。

积分只是说，对于所有x值，积函数 $f ( x ) h ( X - x )$ 之下的面积为 $g ( x )$ 。显然，只有在 $h ( X - x )$ 不为零的区间d上，即在两条曲线交叠的地方（图11.31e），乘积才不为零。在输出空间的一个特定点 $X _ { 1 }$ ，乘积函数 $f ( x ) h ( X _ { 1 } - x )$ 下的面积为 $g ( X _ { 1 } )$ 。

可以把这种相当直接的解释去同前面那种物理上更令人满意的观点联系起来，那种观点把积分看成是交叠点的贡献，如前面图11.29中画的那样。记得我们在那里说过，每个元光源在像平面上散开成一个模糊的光斑，这个光斑有扩展函数的形状。现在设

图11.30在（a）中，辐照度分布被转化为一个函数f(x）。这个函数与与δ函数（b）卷积产生 $f ( x )$ 的一个复制品。与之对比，f(x)与（d）中的扩展函数 $h _ { 2 }$ 的卷积则给出一条被光滑化的曲线，由（e）中的 $g _ { 2 } ( x )$ 表示

设 h(x) 为图 11.31a 中的非对称函数。于是 $h ( - x )$ 如图11.31b中所示，它移动后的形式 $h ( X - x )$ 则示于图 11.30c 中。f(x) [画在 11.30d 中] 和 $h ( x )$ 的卷积是（11.52）式给出的 $g ( X )$ 。常常把这个卷积更简洁地写成 $f ( x ) \otimes h ( x )$ 。积分只是说，对于所有x值，积函数 $f ( x ) h ( X - x )$ 之下的面积为 $g ( x )$ 。显然，只有在 $h ( X - x )$ 不为零的区间d上，即在两条曲线交叠的地方（图11.31e），乘积才不为零。

31e），乘积才不为零。在输出空间的一个特定点 $X _ { 1 }$ ，乘积函数 $f ( x ) h ( X _ { 1 } - x )$ 下的面积为 $g ( X _ { 1 } )$ 。可以把这种相当直接的解释去同前面那种物理上更令人满意的观点联系起来，那种观点把积分看成是交叠点的贡献，如前面图11.29中画的那样。记得我们在那里说过，每个元光源在像平面上散开成一个模糊的光斑，这个光斑有扩展函数的形状。现在设我们采用直接方法来计算图11.31e中乘积函数在 $X _ { 1 }$ 点的面积即 $g ( X _ { 1 } )$ 。以交叠区域中任何一点（比方说 $x _ { 1 }$ ）为中心的微分元dx（图 $\mathrm { 1 1 . 3 2 a ) }$ 对这个面积的贡献大小将等于 $f ( x _ { 1 } ) h ( X _ { 1 } - x _ { 1 } ) \mathrm { { d } x }$ 。

从交叠的扩展函数的方案看，同一微分元也将作完全一样的贡献。为了看出这一点，考察图11.32中的b和c。现在将它们画在输出空间里。图11.32c中画的扩展函数的“中 $\iota ( \boldsymbol { \cdot } \boldsymbol { \cdot } \boldsymbol { \cdot }$ 在 $X = x _ { 1 }$ 处。这时位于物上 $x _ { 1 }$ 处的元光源 $\mathrm { d x } _ { 1 }$ 产生出一个正比于 $f ( x _ { 1 } ) h ( X - x _ { 1 } )$ 的散开的信号，如d中所示，其中 $f ( x _ { 1 } )$ 只是一个数。这个信号的位于$X _ { 1 }$ 的一份为 $f ( x _ { 1 } ) h ( X _ { 1 } - x _ { 1 } ) \mathrm { { d } x }$ ，它的确与图11.32a中 $x _ { 1 }$ 处的 dx做的贡献完全相同。同样，图11.32a中乘积面积的每一微分元（在任何 $x = x ^ { \prime }$ 处）都有其对应物，其曲线形状与图11.

32d中的曲线相像，但是“中心”位于一个新点 $( X = x ^ { \prime } )$ 上。超出 $x = x _ { 2 }$ 以外的点没有贡献，因为它们不在图11.32a的交叠区域内，或者等当地说，因为它们离 $X _ { 1 }$ 太远，以致不能散开到 $X _ { 1 }$ ，如图 11.32e中所示。

---

## 第 1315 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 的每个脉冲扩展为一个方脉冲并求和。在图11.34中，画出了h变动时交叠面积随X的变化。两种情况下的结果都是一个三角形脉冲。 光学（第五版）

[图像描述] part08_d4e899b5a4cdc4a1d123fa88c02a46fdae1312276f1b48259aa81699f9575fc4.jpg

该图为函数 h(x) 的示意图，横轴为 x，纵轴为 h(x)，原点标记为 0。曲线呈单峰形态，从左侧 x 轴附近起始，上升至峰值后下降，最终趋于 x 轴。图中无坐标轴刻度、图例或公式。该图直观表现了函数 h(x) 在 x=0 附近存在一个最大值点，整体趋势为先增后减，常用于示意概率密度函数、响应函数或某种物理量随变量变化的非单调行为，教学上可辅助理解函数极值与单调性概念。

如果卷积的函数足够简单，那么 $g ( X )$ 根本不用进行任何计算就能大致确定。在图11.33和图11.34中，用上面讨论的两种观点示出两个相同的方脉冲的卷积。在图11.33中，组成$f ( x )$

的每个脉冲扩展为一个方脉冲并求和。在图11.34中，画出了h变动时交叠面积随X的变化。两种情况下的结果都是一个三角形脉冲。

---

## 第 1316 页

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 1315

[Source visual] 光学（第五版）重排版.pdf: (b)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: (c)
Context: $ 的每个脉冲扩展为一个方脉冲并求和。在图11.34中，画出了h变动时交叠面积随X的变化。两种情况下的结果都是一个三角形脉冲。 (a) (c) (b) 图11.31 物坐标系中卷积过程的几何诠释 ![](images/part08_00d2b694ee7f362e

(a)

(c)

(b)

---

## 第 1317 页

[Source visual] 光学（第五版）重排版.pdf: 图11.31 物坐标系中卷积过程的几何诠释
Context: e472697cea424c877289aee2eba3c.jpg) (c) (b) 图11.31 物坐标系中卷积过程的几何诠释 (a) As (b) 附带提一句，注意 $( f \otimes h ) = ( h \otimes f )$ ，这从在（11.52）式中作变量变换 $( x ^ { \prime } = X - x )$ ![](images/part08_8046fe251da3e072e291d47f0eca5e

[Source visual] 光学（第五版）重排版.pdf: (a) As (b)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1316

[图像描述] part08_a2ec8fa25e5635c2111ce8e8406fbab6fb980a38409780cff21b1e46132be2f4.jpg

该图为折线图（示意曲线图），横轴为变量 x，纵轴为函数值。图中包含两条曲线：f(x) 为平缓的波浪形曲线，h(X-x) 为在 x=X 处峰值的钟形曲线，二者在 x=X 处相交。图中标注距离 d 表示 h(X-x) 曲线的中心位置 X 与 f(x) 曲线某特征点的横向距离。此图用于说明卷积操作中核函数 h(X-x) 在输入函数 f(x) 上滑动，其峰值位置 X 与 f(x) 之间存在偏移 d，直观展示卷积运算的平移与叠加特性，常用于信号处理或神经网络卷积层的教学。图下方标注“(e)”。

图11.31 物坐标系中卷积过程的几何诠释

(a)
As
(b)

---

## 第 1318 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 附带提一句，注意 $( f \otimes h ) = ( h \otimes f )$ ，这从在（11.52）式中作变量变换 $( x ^ { \prime } = X - x )$

[Source visual] 光学（第五版）重排版.pdf: (c)
Context: 0b7af32347f701d190bd3771d70a6c86ac3c0c4b4cd.jpg) As (b) 附带提一句，注意 $( f \otimes h ) = ( h \otimes f )$ ，这从在（11.52）式中作变量变换 $( x ^ { \prime } = X - x )$ (c) (d) (e) 图 11.32 像坐标系中卷积过程的几何诠释 可以看出，小心积分限（见习题11.18）。 麻朱书中想八个一次勇气

[Source visual] 光学（第五版）重排版.pdf: (d) (e) 图 11.32 像坐标系中卷积过程的几何诠释
Context: 光学（第五版）

[图像描述] part08_8046fe251da3e072e291d47f0eca5e780be545e097e070325f334f8765c64658.jpg

该图为一维核密度估计中的核函数示意图，横轴为变量X，纵轴为函数值。图中曲线标记为 h(X - x₁)，在 x₁ 处达到峰值，表明其以 x₁ 为中心。曲线呈单峰、非负、连续，且在 x₁ 两侧逐渐衰减至零。此图用于说明核函数在统计学中作为平滑工具，通过在数据点 x₁ 处赋予权重，实现局部加权平均，从而估计概率密度。其形态是核密度估计方法的基础，教学上用于阐释非参数密度估计的核心思想。

附带提一句，注意 $( f \otimes h ) = ( h \otimes f )$ ，这从在（11.52）式中作变量变换 $( x ^ { \prime } = X - x )$



(c)

(d)
(e) 图 11.32 像坐标系中卷积过程的几何诠释

---

## 第 1319 页

[Source visual] 光学（第五版）重排版.pdf: 麻朱书中想八个一次勇气中就个测试的测试成三个一景踏果条件不贴耐性两
Context: 可以看出，小心积分限（见习题11.18）。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 8_f0e86dcd57c0214d35e0832ea39d29b8b4b599880f52e5c7dc9c8396b1372c7a.jpg) (e) 图 11.32 像坐标系中卷积过程的几何诠释 可以看出，小心积分限（见习题11.18）。 麻朱书中想八个一次勇气中就个测试的测试成三个一景踏果条件不贴耐性两 ![](images/part08_f9d0de69dda2c8561ac9ca713bc5edc527ff386028f8bf7bd88d

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_9149b309a7ffb6b5a4dada27b9e464261e1243ec2d31285d52310f9271ad8366.jpg

该图为手绘的单峰曲线示意图，纵轴标注“P(M)”，横轴无刻度或标签。曲线呈钟形，从左下方向上升至峰值后向右下方延伸，形态类似概率密度函数或能量分布曲线。图中无图例、数据点或坐标轴数值。此图可能用于示意某种分布（如统计分布、能量分布）的单峰特性，表达“在某一中心值附近概率或强度最大”的教学或技术含义，常用于概率论、物理或化学领域。

[图像描述] part08_dbdcf8f2b11a88c4430b43e0b7362ff2196f53e0bfcd3716ea15f4872d2b0b3c.jpg

该图为对比示意图，展示两个变量 x₃ 和 x₄ 在不同状态下的变化。上排表示 x₃：初始为单点，后演变为带中心标记的矩形脉冲；下排表示 x₄：初始为单点，后演变为带中心标记的矩形脉冲。图中隐含坐标轴 X 与变量关系，且两排图在右侧均出现相似脉冲结构，暗示某种映射或变换过程。该图用于说明变量从点态到脉冲态的演化，常用于教学中解释信号处理、控制系统或离散化建模中的状态转换机制。

可以看出，小心积分限（见习题11.18）。

麻朱书中想八个一次勇气中就个测试的测试成三个一景踏果条件不贴耐性两

---

## 第 1320 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1319 光学（第五版）

[图像描述] part08_b81a942d8bf7d994cd25a254dee512486daa0251ab3ee80055b4e0646aca904e.jpg

该图是示意图，展示傅里叶变换的时域与频域关系。上部为频域响应曲线（x轴为频率，y轴为幅度），呈单峰对称分布。下部三组对比图显示：时域中位置为x₅、x₆、x₇的脉冲信号，其傅里叶变换分别为对应频域中的矩形窗函数，且随着时域脉冲位置变化，频域矩形窗在频率轴上的位置同步移动。图中明确标注“2d”距离，表明时域脉冲间距与频域响应位置偏移相关。这阐释了傅里叶变换中时域平移等价于频域相位调制，是理解信号处理中时频域转换的核心概念。

光学（第五版）





     1320

---

## 第 1321 页

[Source visual] 光学（第五版）重排版.pdf: 图11.33两个高度为1.0的矩形“棚车”脉冲的卷积。我们用有限个（7个）δ函数来表示 $f ( x )$ ，以说明得出 $g ( X )$ 的步骤， $g ( X )$ 应为三角形脉冲。构成 $f ( x )$ 的位于 $x _ { 1 } , x _ { 2 } ,

构成 $f ( x )$ 的位于 $x _ { 1 } , x _ { 2 } , x _ { 3 }$ 等处的每个脉冲，散开为中心位于 $x _ { 1 } , x _ { 2 } , x _ { 3 }$ 等处的矩形信号。然后将图右边移动后的矩形竖列中每个这样的信号的面积相加以得出卷积。

然后将图右边移动后的矩形竖列中每个这样的信号的面积相加以得出卷积。注意卷积如何伸展到2d距离上
Context: 1320 光学（第五版）

图11.33两个高度为1.0的矩形“棚车”脉冲的卷积。我们用有限个（7个）δ函数来表示 $f ( x )$ ，以说明得出 $g ( X )$ 的步骤， $g ( X )$ 应为三角形脉冲。构成 $f ( x )$ 的位于 $x _ { 1 } , x _ { 2 } , x _ { 3 }$ 等处的每个脉冲，散开为中心位于 $x _ { 1 } , x _ { 2 } , x _ { 3 }$ 等处的矩形信号。然后将图右边移动后的矩形竖列中每个这样的信号的面积相加以得出卷积。注意卷积如何伸展到2d距离上

---

## 第 1322 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.34 两个方脉冲的卷积
Context: 1321 卷积的定义（11.52）式可以得到解释，我们现在将用直截了当的图解方法来求这个积分，不过先谈几个辅助概念。考虑图 11.35a 中所示的要卷积的两个空间信号 f(x）和 h(x)。注意这两个函数都是非对称的。将这两个函数通过虚的积分变量x画出。一般而言，像这样的函数以及我们前面看过的几个函数，它们在一个有限区域外处处为零，我们说这样的函数是有紧支集的。这样的函数进行卷积时，得出的卷积的宽度为两个分量函数的总宽度之和。

图 11.34 两个方脉冲的卷积

卷积的定义（11.52）式可以得到解释，我们现在将用直截了当的图解方法来求这个积分，不过先谈几个辅助概念。考虑图 11.35a 中所示的要卷积的两个空间信号 f(x）和 h(x)。注意这两个函数都是非对称的。将这两个函数通过虚的积分变量x画出。一般而言，像这样的函数以及我们前面看过的几个函数，它们在一个有限区域外处处为零，我们说这样的函数是有紧支集的。这样的函数进行卷积时，得出的卷积的宽度为两个分量函数的总宽度之和。

---

## 第 1323 页

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: d04adc95cc07.jpg) 图 11.34 两个方脉冲的卷积 卷积的定义（11.52）式可以得到解释，我们现在将用直截了当的图解方法来求这个积分，不过先谈几个辅助概念。考虑图 11.35a 中所示的要卷积的两个空间信号 f(x）和 h(x)。注意这两个函数都是非对称的。将这两个函数通过虚的积分变量x画出。一般而言，像这样的函数以及我们前面看过的几个函数，它们在一个有限区域外处处为零，我们说这样的函数是有紧支集的。这样的函数进行卷积时，得出的卷积的宽度为两个分量函数的总宽度之和。 (a) (b) ![](images/part08_8a6f6b20307a1676f1b21d929f4f6e0739a1e0ea

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_57b06cf8112dd87b6dbcbb539345439b950a46390e1facbe3476bd3bb42bde6e.jpg

该图为函数 h(x) 的示意图，横轴为 x，纵轴为 h(x)。图中显示：在 x = -1 处，h(-1) = 0.5；在 x = 3 处，h(3) = 0.5。函数值在区间 [-1, 3] 上恒为 0.5，即 h(x) = 0.5（常函数）。x = 0 处有虚线标注，但函数值未变。图示表达的教学含义是：常函数在定义域内函数值恒定，图像为平行于 x 轴的直线段。关键趋势为函数值不随 x 变化。图中文字包括：h(x)、h(-1)、h(3)、-1、0、1、2、3、0.5、x。

(a)

---

## 第 1324 页

[Source visual] 光学（第五版）重排版.pdf: (b)
Context: 1323 光学（第五版）

(b)

---

## 第 1325 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1324

[Source visual] 光学（第五版）重排版.pdf: (h)
Context: 光学（第五版）

[图像描述] part08_8a6f6b20307a1676f1b21d929f4f6e0739a1e0eabb6a108d56c91d6f08ac97ca.jpg

该图为函数图像示意图，坐标轴为x轴与y轴。图中可见标注：y轴上方有“f(x) h(-1-x)”（可能为函数表达式或题设条件），x轴下方有“g(-1) = 0”（表明函数g在x=-1处取零值）。图中未显示具体曲线或数据点，仅提供坐标轴和文字标注。此图用于教学或技术说明，意在引导理解函数图像关键点及可能的对称性或变换关系，如g(-1)=0暗示图像过点(-1,0)，f(x)与h(-1-x)可能关联函数对称性。

(h)

---

## 第 1326 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1325

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_a542ac5ca33f21295a684789316ae91bd7a54e7d50dfdc5f606f5ef56e1d6ed0.jpg

该图为直角坐标系中的面积示意图，横轴为x，纵轴标注函数表达式 f(x)h(5−x)。图中阴影区域A为一个梯形，其面积被标注为 A = g(5) = 1.66。此图用于教学，展示函数 f(x)h(5−x) 在区间上的积分（面积）可通过函数 g(x) 在 x=5 处的值求得，直观体现积分与函数关系的转换，常用于微积分中函数对称性或积分变换的教学。

[图像描述] part08_ecce69c869e6c2417aeabeff16f9613550e6dacedbd038c7afca67252e4b814f.jpg

该图为函数卷积示意图，横轴为x，标有0、1、2、3刻度。图中包含两个函数：阶梯函数h(0-x)（在x<0时为1，x≥0时为0），以及斜率为1的折线函数f(x)（从x=0到x=3）。两者在x=0处有一条虚线对称轴，其交叠区域（x=0到x=1）被阴影标出，表示卷积积分的积分区间。图示教学含义：通过函数h(0-x)与f(x)的交叠区域，直观解释卷积运算中“滑动积分”的核心思想，即输出是输入函数在不同位置与核函数的加权和。

光学（第五版）





(c)





                                     1326

---

## 第 1327 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1326

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: _a542ac5ca33f21295a684789316ae91bd7a54e7d50dfdc5f606f5ef56e1d6ed0.jpg) (d) ![](images/part08_17d5cec3612e5f29a5ce99d336c329ff165810238f2112

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_a5a988143563a0327e51d96691c0224e171ce2be130fe9439f7cd3a13ef430cf.jpg

这是一张二维坐标系下的示意图，横轴为 x，纵轴为 f(x)·h(-x)。图中在第一象限有一个阴影直角三角形，其直角顶点位于原点，斜边从原点延伸至x轴正半轴，另一直角边沿y轴正方向。图中标注“ A = g(0) = 0.33”，表示该三角形面积为0.33。该图用于说明函数 f(x)·h(-x) 的图形特征及其在 x=0 处的积分（面积）值，教学上常用于阐释卷积、信号处理或概率密度函数的对称性与面积计算。

[图像描述] part08_a723d54706d7c413094ec710a5d603474304842c3d4d1a0d13a0d7197a405b50.jpg

该图为函数图像示意图，横轴为x，纵轴为f(x)。图中显示：当x∈[0,3]时，f(x)为过原点的斜线；当x∈[3,6]时，f(x)为水平线段。在x=6处有虚线标注“x=6”。图右侧标有“h(6−x)”，表示函数关于x=3对称的镜像部分。此图用于说明函数的对称性，教学意义在于帮助理解函数图像的轴对称变换，即f(x)在x=3处对称于h(6−x)。图中可见文字：f(x)、h(6−x)、x=6、6、(i)。

[图像描述] part08_f14adb0368ca2e9ef93badb7e57cea7d76faeefae10f0c6ad037201ce0b510da.jpg

该图为直角坐标系示意图，仅显示x轴与y轴，无具体曲线或数据点。y轴上方标注函数表达式“f(x) h(6−x)”，x轴下方标注“g(6)=0”。图中未绘制任何函数图像，仅为坐标轴框架与函数标注。此图用于说明函数f(x)与h(6−x)的复合形式，以及g(6)=0的特定点值，常用于数学教学中展示函数对称性或变换关系，暗示可能涉及关于x=3的对称性。图中无坐标轴刻度、图例或数据趋势。

光学（第五版）





     1327

---

## 第 1328 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 54706d7c413094ec710a5d603474304842c3d4d1a0d13a0d7197a405b50.jpg) (d) ![](images/part08_e0d8a1cf5a09bbc9d9ec92833923939b3204392ba5c0157683a0

[Source visual] 光学（第五版）重排版.pdf: (d)
Context: 1327

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_17d5cec3612e5f29a5ce99d336c329ff165810238f211293e5bdc1237145ed1e.jpg

该图为直角坐标系中的折线图，展示函数 f(x)h(1−x) 在第一象限形成的直角三角形区域 A。x轴为横轴，标注为 x；y轴为纵轴，标注为 f(x)h(1−x)。阴影三角形区域 A 的面积被明确标注为 A = g(1) = 1.33。图示表明该区域面积与函数 g(1) 的值相等，具有数学推导或函数性质验证的教学意义。

[图像描述] part08_c8134cc1e2e874105613074b03bac38f214c85310e1b9a2aaa991edf71cff3c9.jpg

该图为函数 g(x) 的折线图，横轴为 x，纵轴为 g(x)。图中关键点标注了 g(-1)、g(1)、g(2)、g(3)、g(5)、g(6) 的值。函数值在 x=2 至 x=3 区间保持恒定（g(2)=g(3)=3），之后递减至 g(6)=0。图示用于教学，说明分段函数或具有平台期的函数行为，强调函数在特定区间内为常数、在区间端点处取值的特性，以及函数值随自变量变化的非单调趋势。

(d)

---

## 第 1329 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1328

[Source visual] 光学（第五版）重排版.pdf: (e) (f)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: _17d5cec3612e5f29a5ce99d336c329ff165810238f211293e5bdc1237145ed1e.jpg) (e) (f) 图 11.35 $f ( x )$ 和 $h ( x )$ 的卷积 $g ( x ) = f ( x ) { * h

[图像描述] part08_023b10146e97219aed0cdddaccb3c93623ed159cb15a544fa4543ba34be409eb.jpg

该图为函数图像，横轴为 x，纵轴未标注。图中展示函数 h(2−x) 在区间 [0,3] 上的图像：从 x=0 到 x=2，图为斜率为正的直线段；x=2 到 x=3，为水平线段。图中阴影区域为 x∈[1,2] 与 x∈[2,3] 两部分的组合，表示函数在该区间与 x 轴围成的面积。图下标注“2”，指代 x 轴上从 0 到 2 的长度。该图用于教学函数图像变换与积分面积计算，体现函数 h(2−x) 的对称性与分段积分思想。

[图像描述] part08_e0d8a1cf5a09bbc9d9ec92833923939b3204392ba5c0157683a0a24ecc1b33f1.jpg

该图为直角三角形示意图，位于第一象限，顶点在原点(0,0)、x轴正半轴某点及y轴正半轴某点。图中标注函数表达式为 f(x)h(2−x)，阴影区域面积A被标注为 g(2) = 3.0。图中无坐标轴刻度，但x轴箭头指示正方向。此图用于说明函数复合或变换后图形面积的计算，教学上体现函数图像变换（如对称）与面积积分的关联，通过具体数值g(2)=3.0强化概念理解。

(e)
(f)

---

## 第 1330 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1329 图 11.35 $f ( x )$ 和 $h ( x )$ 的卷积 $g ( x ) = f ( x ) { * h ( x ) }$ 。取 $f ( x )$ 和 $h ( X - x )$ 在每一点的乘积，在这些点上  
这两个函数在特定X值下都存在。乘积曲线下的面积A（图的左部）便是这个X值下 $g ( X )$ 之值我们将选择让 $h ( x )$ 扫过 $f ( x )$ 。因此，将 $h ( x )$ 相对于它的坐标 $( x = 0$ 处的竖直虚线）  
反过来，从而生成卷积积分所需的镜像 $h ( - x )$ 。为了让 $h ( - x )$ 向右运动，将它写作 $h ( X - x )$   
并参看图 11.36。

[图像描述] part08_39992aac1c200ac415cc674ce6a8d92a02fd9189351148885c09974f5ac35b2a.jpg

该图为直角坐标系中的折线图，展示函数 f(x)·h(3−x) 的图像，其值域为第一象限内一个直角三角形区域 A。三角形顶点位于原点、x轴正半轴某点及y轴正半轴某点。图中标注面积 A = g(3) = 3.0，表明该三角形面积为 3.0，且等于函数 g(3) 的值。此图用于教学，说明函数乘积 f(x)·h(3−x) 的几何意义——其在区间 [0,3] 上的积分（面积）等于 g(3)，体现函数变换与定积分的关联。

为了让 $h ( - x )$ 向右运动，将它写作 $h ( X - x )$   
并参看图 11.36。变量 X是 $h ( - x )$ 的坐标从静止点 $x = 0$ 出发的位移， $x = 0$ 是哑变量  
坐标架的原点。在图11.36的a部分，这二者（竖直虚线和 $x = 0$ 轴）紧挨着， $X ~ = ~ 0$ $h ( X - x ) = h ( 0 - x ) = h ( - x )$ 。为了检验这个机制，令 $x = - 3$

图 11.35 $f ( x )$ 和 $h ( x )$ 的卷积 $g ( x ) = f ( x ) { * h ( x ) }$ 。取 $f ( x )$ 和 $h ( X - x )$ 在每一点的乘积，在这些点上  
这两个函数在特定X值下都存在。乘积曲线下的面积A（图的左部）便是这个X值下 $g ( X )$ 之值我们将选择让 $h ( x )$ 扫过 $f ( x )$ 。因此，将 $h ( x )$ 相对于它的坐标 $( x = 0$ 处的竖直虚线）  
反过来，从而生成卷积积分所需的镜像 $h ( - x )$ 。为了让 $h ( - x )$ 向右运动，将它写作 $h ( X - x )$   
并参看图 11.36。变量 X是 $h ( - x )$ 的坐标从静止点 $x = 0$ 出发的位移， $x = 0$ 是哑变量  
坐标架的原点。在图11.36的a部分，这二者（竖直虚线和 $x = 0$ 轴）紧挨着， $X ~ = ~ 0$ $h ( X - x ) = h ( 0 - x ) = h ( - x )$ 。

为了检验这个机制，令 $x = - 3$ ，它对应于矩形函数  
的左边界（用一个小空心圆表示），并在图11.36a中考察这个位置上的 $h ( X - x )$ 。这里  
$h [ 0 - ( - 3 ) ] = h ( 0 + 3 ) = h ( 3 )$ ，并与图11.35a中为同一值（再次用小空心圆标示）；迄  
今为止数学都有效。现在将矩形向右移一个单位。即令 $X = 1$ ，像图11.36b中那样。于是  
$h ( X - x ) = h ( 1 - x )$ ，并且，比方说，若令 $x = + 2$ ，这次是对应矩形函数的右边界（用小  
实心圆标出），则 $h ( X - x ) = h ( - 1 )$ ，再次与图 11.35a 中的 $h ( x )$ 相配。于是，随着Χ增大，扫到右方，这正是我们要它做的。

回到卷积积分和图11.35上来，并继续这一过程。在图11.

回到卷积积分和图11.35上来，并继续这一过程。在图11.35b中，两个函数刚好接触，不重叠，乘积面积为 $0 \circ \ h ( X - x )$ 的用虚线表示的运动的坐标是在 $x = - 1$ 。它在固定原点0的左方1单位，因此 $X = - 1$ 。卷积 $g ( x )$ 在 $X = - 1$ 为零，不过它即将增大（见图11.35j中的 $g ( x )$ 曲线）。随着 $h ( X - x )$ 向右方移得更远，它与总是静止不动的 $f ( x )$ 重叠，见图$1 1 .

3 5 \mathrm { c } .$ 。在重叠区域的每个x值上画一条竖线，在这些竖线上找到两个函数的值。然后在每个x取这两个值之积，画乘积曲线（这时乘积曲线是在三角形的斜边上，因为 $h ( X - x )$ 的大小为1）。 $f ( x ) h ( X - x )$ 下的面积是 $g ( X )$ 在 $h ( X - x )$ 的坐标位置（竖直虚线，相继在$X = - 1$ 、0、1、2、3、4、5和6）上之值。

因为 $h ( X - x )$ 的大小不变，刚好为1.0，重叠面积，即由三角形的一部分界定的面积$f ( x )$ ，等

---

## 第 1331 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.36 X = 0、1、2 和 3 的函数 $h ( X - x )$ 。矩形脉冲向右方运动。注意 $h ( x )$ 关于原点是反过来的，变成了h(-x)
Context: 1330 于乘积曲线下的面积。在这种情形下（图11.35c)，这块面积是0.33，在图 $1 1 .

3 5 \mathrm { g }$ 中将它画在 $X = 0$ 处，因为图11.35c中 $h ( X - x )$ 的坐标是在离原点0的距离为零处。在图11.35d中，底边为2的小三角形的面积为1.33。这就是这个卷积在 $X = 1$ 处之值。在图11.35e中，X=2，乘积的面积是整个三角形的面积，即3。它将继续保持为3，直至 $h ( X - x )$ 的左边到达 $x = 0$ (图11.35f)，此后 $f ( x )$ 三角形的部分跑出左边的重叠区域，卷积逐渐在 $X = 6$ 下降到零（图11.35h）。

图 11.36 X = 0、1、2 和 3 的函数 $h ( X - x )$ 。矩形脉冲向右方运动。注意 $h ( x )$ 关于原点是反过来的，变成了h(-x)

于乘积曲线下的面积。在这种情形下（图11.35c)，这块面积是0.33，在图 $1 1 .

3 5 \mathrm { g }$ 中将它画在 $X = 0$ 处，因为图11.35c中 $h ( X - x )$ 的坐标是在离原点0的距离为零处。在图11.35d中，底边为2的小三角形的面积为1.33。这就是这个卷积在 $X = 1$ 处之值。在图11.35e中，X=2，乘积的面积是整个三角形的面积，即3。它将继续保持为3，直至 $h ( X - x )$ 的左边到达 $x = 0$ (图11.35f)，此后 $f ( x )$ 三角形的部分跑出左边的重叠区域，卷积逐渐在 $X = 6$ 下降到零（图11.35h）。

例题 11.2

考虑下图中画的函数 $f ( x )$ 和 $h ( x )$ 。用图解方法求这两个函数的卷积，说明这个过程的每一步。

---

## 第 1332 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1331 解

[图像描述] part08_4cb363ad998c0340a7c68d7ca2e2da20cb46a92b6ea20cb440fed0a118bd27a6.jpg

该图为两个并列的矩形函数示意图。左图：h(x)在x∈[-0.4, 0.4]区间内值为0.4，其余为0；右图：f(x)在x∈[-0.5, 0.5]区间内值为1.0，其余为0。两图均为单位面积为1的矩形脉冲函数，常用于信号处理或概率密度函数教学，体现分段常数函数特性。图中坐标轴标注清晰，无图例，仅通过函数名与区间定义区分。

解

由于 $f ( x )$ 和 $h ( x )$ 的卷积与 $h ( x )$ 和 $f ( x )$ 的卷积是一回事，让我们保持 $f ( x )$ 固定，让$h ( x )$ 在它上面扫过。因为这些函数是对称的， $h ( x ) = h ( - x )$ ，对函数的镜像没有什么要特别操心的。我们将以 $f ( x )$ 的纵坐标轴为中心来求卷积。我们将看到， $g ( X )$ 的图像是那条淡灰色曲线。

在图 $\mathrm { ( a ) }$ 这幅图里， $h ( X - x )$ 刚刚挨到 $f ( x )$ ，开始重叠，卷积也从这里开始；这就是说，超出该点 $( x = - 0 . 7 5 )$ 它的值就不等于0，这一点是由 $h ( X - x )$ 的横坐标位置 $( X = - 0 . 7 5 )$ 决定的。因此在（d）中的X轴上 ${ \mathrm { X } } { = } { - } 0 . 7 5$ 处画一点，卷积曲线从这里开始。

---

## 第 1333 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1332 光学（第五版）

[图像描述] part08_48968093188a4d3dd87a7769128e95645d127d959cc66a1d44cf866cdd9cc46b.jpg

该图为折线图，展示函数 $f(x)$ 与 $h(X-x)$ 的关系。横轴为 $x$，纵轴为 $f(x)$，刻度从0到1.0。$f(x)$ 在 $[-1, 0.5]$ 区间为常数1.0，在 $[0.5, 1]$ 区间为0。$h(X-x)$ 为三角形函数，峰值在 $x=-0.5$，高0.2，底边从 $x=-1$ 到 $x=0$。图中虚线标注 $X = -0.75$。该图用于说明核密度估计或卷积操作中，核函数 $h(X-x)$ 在特定点 $X$ 处的形状与目标函数 $f(x)$ 的交互，教学意义在于解释平滑或局部加权平均的数学原理。

光学（第五版）





     1333

---

## 第 1334 页

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 1333 光学（第五版）

光学（第五版）





(a)





                                     1334

---

## 第 1335 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1334

[Source visual] 光学（第五版）重排版.pdf: (b) (c) (a)
Context: 光学（第五版）

[图像描述] part08_6c74da559af3e217e296cbe4b81a0ad49a470baa63c2c72c4add694bfc1483af.jpg

该图为分段函数图像，横轴为x，纵轴为函数值（范围0至1.0）。图像由三段组成：x∈[-1, -0.5]为斜升直线，x∈[-0.5, 0.5]为水平线（值0.2），x∈[0.5, 1]为斜降直线。在x=-0.5处有垂直虚线，标注“X = -0.25”。图中阴影区域为x∈[-0.5, 0]的矩形，高度0.4，宽度0.5，面积0.2。此图用于说明分段函数的定义与积分计算，教学上帮助理解函数在不同区间表达式及面积计算。

(b)
(c)
(a)

---

## 第 1336 页

[Source visual] 光学（第五版）重排版.pdf: (d)
Context: 1335 在图（b）这幅图里， $h ( X - x )$ 已向右移动，使它的足足一半与 $f ( x )$ 重叠。图中的灰色区域由作为哑变量x的函数的逐点乘积 $f ( x ) h ( X - x )$ 围出。换句话说，在两个函数都存在的重叠区域内的x轴上的每点，画一条竖线，求每个函数在此线上的值。（比方，在 $x _ { 1 }$ 点，这两个函数值就是 $f ( x _ { 1 } )$ 和 $h ( X - x _ { 1 } )$ 。）在两个函数重叠的每一点都这么做。当然，只有在两个函数都不为零的地方乘积之值才不为零。然后画一条曲线表示乘积作为x的函数。

当然，只有在两个函数都不为零的地方乘积之值才不为零。然后画一条曲线表示乘积作为x的函数。乘积曲线下的面积（灰色区域）就是卷积在那一点的值，该点的位置由 $h ( X - x )$ 的竖轴所在位置规定。对于图（b）中的情形， $h ( X - x )$ 之值恒定为 0.5， $f ( x )$ 之值恒定为1.0，因此在-0.5至-0.25之间的每一个x值上，乘积之值为0.5。这条水平直线高0.5。因此它下面的面积为 $( 0 . 5 ) \times ( 0 . 2 5 ) = 0 . 1 2 5$ 。把这个值画在

在图（b）这幅图里， $h ( X - x )$ 已向右移动，使它的足足一半与 $f ( x )$ 重叠。图中的灰色区域由作为哑变量x的函数的逐点乘积 $f ( x ) h ( X - x )$ 围出。换句话说，在两个函数都存在的重叠区域内的x轴上的每点，画一条竖线，求每个函数在此线上的值。（比方，在 $x _ { 1 }$ 点，这两个函数值就是 $f ( x _ { 1 } )$ 和 $h ( X - x _ { 1 } )$ 。）在两个函数重叠的每一点都这么做。当然，只有在两个函数都不为零的地方乘积之值才不为零。然后画一条曲线表示乘积作为x的函数。乘积曲线下的面积（灰色区域）就是卷积在那一点的值，该点的位置由 $h ( X - x )$ 的竖轴所在位置规定。对于图（b）中的情形， $h ( X - x )$ 之值恒定为 0.5， $f ( x )$ 之值恒定为1.0，因此在-0.5至-0.

5， $f ( x )$ 之值恒定为1.0，因此在-0.5至-0.25之间的每一个x值上，乘积之值为0.5。这条水平直线高0.5。因此它下面的面积为 $( 0 . 5 ) \times ( 0 . 2 5 ) = 0 . 1 2 5$ 。把这个值画在 $X = - 0 . 5$ 上， $X = - 0 . 5$ 是 $h ( X - x )$ 的竖直轴所在的位置，我们就得到了卷积曲线的第二点（d）。不过要知道，在这个简单例子中，重叠面积和乘积面积刚好相等，这是因为 $f ( x )$ 大小不变为1。一般而言，乘积面积不会简单地等于重叠面积。

在图（c）中，灰色的乘积面积为 $( 0 . 5 ) \times ( 0 . 5 ) = 0 . 2 5$ ，我们将它画在图（d）中的卷积曲线的 X=-0.25处（这是 $h ( X - x )$ 的竖直轴位置所在）。此后将一直保持这个值，直到$h ( X - x )$ 在 $x = + 0 .

2 5$ 处开始从 $f ( x )$ 里面移出来。在此之后，它线性减小，最后变为零，其基底宽度为两个函数的宽度之和。

有若于方法对两组二维数据在物理上求卷积，现在就一些简单情况作简短介绍。设在一不透明屏上有一圆孔受到均匀照明（图11.37a），我们想要定出这个孔的孔径函数 $f ( x , y )$ 与其自身的卷积。因为 $f ( x , y )$ 是对称的，它关于任一轴的镜面反射都没有任何特别效应；只需将一个圆在另一个圆上扫过并记下每次移动后的乘积面积。我们已经看到，将两个一维的矩形脉冲卷积如何得出一个三角形脉冲。类似地，将图11.37a中的圆形“礼帽”与它自身作卷积，将产生一个有点弯曲的圆锥形辐照度图样，从中心极大值近乎直线地减弱，见图11.37b。

---

## 第 1337 页

[Source visual] 光学（第五版）重排版.pdf: (a) (b)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1336

[图像描述] part08_83dceb3b9f5cc1f3a31d3c7386b7cbe62ac3fa0a10cd5dd5b0efb1c019b4c536.jpg

该图因图像严重模糊且分辨率极低，无法辨识任何有效文字、公式、坐标轴、图例或数据趋势。图中仅可见一个模糊的白色圆形区域，内含无法识别的汉字残影（如“小为12”等），无任何可解析的图表结构或技术信息。由于缺乏可读内容，无法判断其类型或教学/技术含义。此图对纯文本模型无实际参考价值，无法用于任何信息提取或分析。

(a)
(b)

---

## 第 1338 页

[Source visual] 光学（第五版）重排版.pdf: 图11.37（a）均匀照明的圆孔；（b）圆孔与它自身的卷积在空间呈现的样子；（c）辐照度大小变化图作为一个更复杂些的例子，让我们考察图11.38a中的三点图样。

38a中的三点图样。我们想要用图解方法求这个二维信号与它自身的卷积。

实现这个过程的一个方法是：在一张纸上画由水平和竖直直线构成的方格子，将三顶明亮的“礼帽”型辐照度点光源在格子线上摆成一个L形图样（L的两画在x轴和y轴上，角点在原点）——这是 $f ( x , y )$ 。

y )$ 。格子线的间隔（一个分隔）应当与最邻近的邻点的中心至中心距离匹配。造一张完全相同的格子，在这张格子上将要构建卷积。

造一张完全相同的格子，在这张格子上将要构建卷积。现在在一片清晰透明的塑料上画相同的三点L（和前面一样，L的两画在x轴和y轴上）这是 $h ( x , y )$ 。

y )$ 。将塑料片沿着y轴翻转盖到y轴上，生成 $h ( y , X - x )$ ；这时L面向左方。再次围绕x轴翻转，生成 $h ( Y - y ,

X - x )$ ；这时L面向左方。再次围绕x轴翻转，生成 $h ( Y - y , X - x )$ ；这时L上下颠倒并面向左方，好像它环绕一个圆孔径转 $\yen 180^ { \circ }$ 似的。
Context: 1337 光学（第五版）

光学（第五版）





图11.37 （a）均匀照明的圆孔；（b）圆孔与它自身的卷积在空间呈现的样子；（c）辐照度大小变化图
  作为一个更复杂些的例子，让我们考察图11.38a 中的三点图样。我们想要用图解方法求

这个二维信号与它自身的卷积。实现这个过程的一个方法是：在一张纸上画由水平和竖直直

线构成的方格子，将三顶明亮的“礼帽”型辐照度点光源在格子线上摆成一个L 形图样（L
的两画在x 轴和y 轴上，角点在原点）——这是f(x, y) 。格子线的间隔（一个分隔）应当

与最邻近的邻点的中心至中心距离匹配。造一张完全相同的格子，在这张格子上将要构建卷

积。现在在一片清晰透明的塑料上画相同的三点L（和前面一样，L 的两画在x 轴和y 轴上）
——这是h(x, y) 。

y) 。将塑料片沿着y 轴翻转盖到y 轴上，生成h(y, X −x) ；这时L 面向左
方。再次围绕x 轴翻转，生成h(Y −y, X −x) ；这时L 上下颠倒并面向左方，好像它环绕
一个圆孔径转了180◦似的。


                                          1338

---

## 第 1339 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1338

[Source visual] 光学（第五版）重排版.pdf: (a)
Context: 光学（第五版）

[图像描述] part08_0f6bf94c54b68e360c91532a7262089e467be3446d94704fa47fc8d5cb1f08d0.jpg

该图为示意图，顶部标注函数名 f(x,y)。图中深色背景上有三个亮度较高的圆形斑点，呈“品”字形分布（上方一个，下方左右各一个）。此图直观展示二维函数 f(x,y) 在特定采样点上的值，通过亮度差异反映函数值大小。教学含义：用于说明二维函数的离散采样或图像像素表示，强调函数值在不同空间位置的分布特征。关键趋势：三个点中，上方点亮度最高，暗示该点函数值最大；下方两点亮度相近但略低。

(a)

---

## 第 1340 页

(b)图11.38（a）中所示为 $f ( x , y )$ ，它与自身的卷积 $g ( x , y )$ 示于（b）中。见图11.53将塑料片 $h ( Y - y , X - x )$ 和它的三个圆点放在纸上，使它的x轴平行于纸上的x轴，但比纸上的x轴低一些。将塑料片向右每次扫过一个刻度，记录重叠的点对的数目（实质上就是

(22.11)

面积）——开始时什么也没有。将带有 $h ( Y - y , X - x )$ 的塑料片沿y轴向上提升一格，然后再次将它向右扫。因为特定的图样(图11.38a)在x轴上和更上方，这两组点 $h ( Y - y , X - x )$ 和 $f ( x , y ) = h ( x , y )$ 只有当两个x轴共线时才开始发生重叠。于是，当两个L的尖角正好重叠时，便在卷积图的对应位置（左下方）记录下一个圆斑，峰值为1.0的辐照度图（图11.38b)。

0的辐照度图（图11.38b)。下一步，将塑料片向右再移一格，注意这时有两对点发生重叠。因此，在卷积图上进来了一个明亮的圆斑，一幅峰值为2.0的辐照度图。清晰的塑料片向右再移一格，会发生另一对点的重叠，记录下另一个峰值1.0的圆斑。这就结束了对图11.38b中最下面一行图（1.0,2.0，1.0）的讨论。

将塑料函数 $h ( Y - y , X - x )$ 在y方向再向上提一格，然后向右扫一扫。这产生了两对点重叠，在卷积图的第二行第一个位置出来了一个最大辐照度为2.0的亮斑。再移一格又使两对点重叠，在卷积图第二行出现了另一个2.0亮斑。最后，将移动的函数再次往上提一格并向右扫，有一对点发生重叠，卷积图（图11.38b）上再添一个峰值1.0的斑。

图11.39示出（11.51）式给出的两个二维函数 $I _ { 0 } ( y ,

0的斑。

图11.39示出（11.51）式给出的两个二维函数 $I _ { 0 } ( y , z )$ 和 $\mathfrak { S } ( y , z )$ 的卷积。这里乘积曲面 $I _ { 0 } ( y , z ) \mathfrak { S } ( Y - y , Z - z )$ 下的体积（即重叠区域）等 $\yen ( Y , Z )$ 处的 $I _ { \mathrm { i } } ( Y , Z )$ ；见习题11.21。

---

## 第 1341 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.39 二维空间的卷积
Context: 1340 卷积定理

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ g \} = { \mathcal { F } } \{ f \circledast h \} = { \mathcal { F } } \{ f \} \cdot { \mathcal { F } } \{ h \}\tag{11.53}
$$

图 11.39 二维空间的卷积

卷积定理

周卷的方英变的自各千举方英变的原乘四

设有两个函数 $f ( x )$ 和 $h ( x )$ ，其傅里叶变换式分别是 $\mathcal { F } \{ f ( x ) \} = F ( k )$ 和 $\mathcal { F } \{ h ( x ) \} =$ $H ( k )$ 。卷积定理说：若 $g = f \otimes h$ ，则

$$
{ \mathcal { F } } \{ g \} = { \mathcal { F } } \{ f \circledast h \} = { \mathcal { F } } \{ f \} \cdot { \mathcal { F } } \{ h \}\tag{11.53}
$$

---

## 第 1342 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
G ( k ) = \int _ { - \infty } ^ { + \infty } \left[ \int _ { - \infty } ^ { + \infty } h ( X - x ) \mathrm { e } ^ { \mathrm { i } k X } \mathrm { d } X \right] f ( x ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
G ( k ) = F ( k ) H ( k )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
G ( k ) = \int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x \int _ { - \infty } ^ { + \infty } h ( w ) \mathrm { e } ^ { \mathrm { i } k w } \mathrm { d } w
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ g \} = [ d \mathrm { s i n c } ( k d / 2 ) ] ^ { 2 }\tag{11.55}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
G ( k ) = F ( k ) H ( k )\tag{11.54}
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.40 卷积定理的图解说明
Context: 1341 或

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ f \otimes h \} = \int _ { - \infty } ^ { + \infty } g ( X ) \mathrm { e } ^ { \mathrm { i } k X } \mathrm { d } X = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { \mathrm { i } k X } \left[ \int _ { - \infty } ^ { + \infty } f ( x ) h ( X - x ) \mathrm { d } x \right] \mathrm { d } X
$$

图 11.40 卷积定理的图解说明

或

$$
G ( k ) = F ( k ) H ( k )\tag{11.54}
$$

其中 ${ \mathcal { F } } \{ g \} = G ( k )$ 。两个函数的卷积的傅里叶变换等于它们的傅里叶变换的乘积。其证明是直截了当的：

$$
{ \mathcal { F } } \{ f \otimes h \} = \int _ { - \infty } ^ { + \infty } g ( X ) \mathrm { e } ^ { \mathrm { i } k X } \mathrm { d } X = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { \mathrm { i } k X } \left[ \int _ { - \infty } ^ { + \infty } f ( x ) h ( X - x ) \mathrm { d } x \right] \mathrm { d } X
$$

于是

$$
G ( k ) = \int _ { - \infty } ^ { + \infty } \left[ \int _ { - \infty } ^ { + \infty } h ( X - x ) \mathrm { e } ^ { \mathrm { i } k X } \mathrm { d } X \right] f ( x ) \mathrm { d } x
$$

在内层积分中，若令 $\mathrm {  ~ w ~ } = \mathrm { X \mathrm {  ~ - ~ } x } ,

$ ，则 $\mathrm { d } \mathrm { X } = \mathrm { d } \mathrm { w }$ ，并且

$$
G ( k ) = \int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x \int _ { - \infty } ^ { + \infty } h ( w ) \mathrm { e } ^ { \mathrm { i } k w } \mathrm { d } w
$$

因此

$$
G ( k ) = F ( k ) H ( k )
$$

定理得证。作为它的应用的一个例子，请看图11.40。因为两个相同的方脉冲的卷积 $( f \otimes h$ ）是一个三角形脉冲 $( g )$ ，它们的变换式之积必定是g的变换式，即

$$
\mathcal { F } \{ g \} = [ d \mathrm { s i n c } ( k d / 2 ) ] ^ { 2 }\tag{11.55}
$$

作为另一个例子，我们看一个方脉冲与图11.12中两个δ函数的卷积。得出的双脉冲的变换式（图11.41）仍是单个变换式的乘积。

---

## 第 1343 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ f \cdot h \} = { \frac { 1 } { 2 \pi } } { \mathcal { F } } \{ f \} \circledast { \mathcal { F } } \{ h \}\tag{11.56}
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.41 卷积定理的一种说明 图11.42频率卷积定理的一个例子
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 图11.42很漂亮地说明了这一点。这里 $f ( x )$ 是一个无穷长的余弦函数，它与一个方脉冲$h ( x )$ 相乘，结果将f(x)截断为一个短的振荡波列g(x)。f(x)的变换是一对δ函数，方脉冲的变换是一个 sinc函数，两个变换的卷积是 $g ( x )$ 的变换。比较这个结果与（7.60）式的结果。

[图像描述] part08_f95989cfcb65b651524babd845452d70f2f82f0f6565ca7f92853ca5f1e8edaf.jpg

该图是傅里叶变换域的卷积-乘积定理示意图。上排展示时域：矩形函数 f 与尖峰函数 h 卷积（*）得 g；下排展示频域：F{f} = d·sinc(u) 与 F{h} = 2i·sin(u) 相乘得 F{g} = 2id·sin²(u)/u。图中坐标轴标注清晰，表达卷积在时域的等效性在频域表现为乘积，是信号处理中傅里叶变换的重要性质。

（11.53）式的k空间对应物（即频率卷积定理）由下式给出：

$$
{ \mathcal { F } } \{ f \cdot h \} = { \frac { 1 } { 2 \pi } } { \mathcal { F } } \{ f \} \circledast { \mathcal { F } } \{ h \}\tag{11.56}
$$

即乘积的变换式等于各自的变换式的卷积。

图11.42很漂亮地说明了这一点。这里 $f ( x )$ 是一个无穷长的余弦函数，它与一个方脉冲$h ( x )$ 相乘，结果将f(x)截断为一个短的振荡波列g(x)。f(x)的变换是一对δ函数，方脉冲的变换是一个 sinc函数，两个变换的卷积是 $g ( x )$ 的变换。比较这个结果与（7.60）式的结果。



图 11.41 卷积定理的一种说明
图11.42频率卷积定理的一个例子

---

## 第 1344 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\tilde { E } ( x , 0 ) = \sqrt { a / \pi } \mathrm { e } ^ { - a x ^ { 2 } } \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x }\tag{11.59}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\tilde { E } ( x , 0 ) = f ( x ) \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x }
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.43 高斯型波列及其傅里叶变换
Context: 要得到所要的形状的脉冲，只需调制振幅即可。假定波的轮廓不依赖于时间，可以把它写成 $$
\tilde { E } ( x , 0 ) = f ( x ) \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\tilde { E } ( x , t ) = E _ { 0 } \mathrm { e } ^ { - \mathrm { i } ( k _ { 0 } x - \omega t ) }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k ^ { \prime } ) = \int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { \mathrm { i } k ^ { \prime } x } \mathrm { d } x = F ( k - k _ { 0 } )\tag{11.58}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x } \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x\tag{11.57}
$$

高斯型波包的变换式

作为说明卷积定理的用处的另一个例子，我们来计算处于图11.43中的波包形态的光脉冲的傅里叶变换。先用一个很一般的方法。我们注意到，由于一维简谐波之形式为

$$
\tilde { E } ( x , t ) = E _ { 0 } \mathrm { e } ^ { - \mathrm { i } ( k _ { 0 } x - \omega t ) }
$$

要得到所要的形状的脉冲，只需调制振幅即可。假定波的轮廓不依赖于时间，可以把它写成

图 11.43 高斯型波列及其傅里叶变换

$$
\tilde { E } ( x , 0 ) = f ( x ) \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x }
$$

为了决定 ${ \mathcal { F } } \{ f ( x ) \mathrm { e } ^ { - i k _ { 0 } x } \}$ ，要计算

$$
\int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x } \mathrm { e } ^ { \mathrm { i } k x } \mathrm { d } x\tag{11.

57}
$$

$k ^ { \prime } = k - k _ { 0 }$ ，得到

$$
F ( k ^ { \prime } ) = \int _ { - \infty } ^ { + \infty } f ( x ) \mathrm { e } ^ { \mathrm { i } k ^ { \prime } x } \mathrm { d } x = F ( k - k _ { 0 } )\tag{11.58}
$$

换言之，若 $F ( k ) = { \mathcal { F } } \{ f ( x ) \}$ ，那么 $F ( k - k _ { 0 } ) = \mathcal { F } \{ f ( x ) \mathrm { e } ^ { - i k _ { 0 } x } \}$ 。对于图中所示的高斯 型包络（11.11）式的特殊情形， $f ( x ) = \sqrt { a / \pi } \mathrm { e } ^ { - a x ^ { 2 } }$ ，即

$$
\tilde { E } ( x , 0 ) = \sqrt { a / \pi } \mathrm { e } ^ { - a x ^ { 2 } } \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x }\tag{11.59}
$$

从前面的讨论和（11.12）式有

---

## 第 1345 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( Y , Z ) = { \frac { \mathcal { E } _ { A } \mathrm { e } ^ { \mathrm { i } ( \omega t - k R ) } } { R } } \iint _ { \mathrm { A p e r t u r e } } \mathrm { e } ^ { \mathrm { i } k ( Y y + Z z ) / R } \mathrm { d } y \mathrm { d } z\tag{11.61}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ \tilde { E } ( x , 0 ) \} = \mathrm { e } ^ { - ( k - k _ { 0 } ) ^ { 2 } / 4 a }\tag{11.60}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } A ( y , z ) \mathrm { e } ^ { \mathrm { i } k ( Y y + Z z ) / R } \mathrm { d } y \mathrm { d } z\tag{11.63}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { A } ( y , z ) = \mathcal { A } _ { 0 } ( y , z ) \mathrm { e } ^ { \mathrm { i } \phi ( y , z ) }\tag{11.62}
$$

$$
\mathcal { F } \{ \tilde { E } ( x , 0 ) \} = \mathrm { e } ^ { - ( k - k _ { 0 } ) ^ { 2 } / 4 a }\tag{11.60}
$$

这个变换式还可以用一个很不相同的方法从（11.56）式得出。这时将表示式 $\tilde { E } ( x , 0 )$ 看成两个函数 $f ( x ) = \sqrt { a / \pi } \exp ( - a x ^ { 2 } )$ 和 $h ( x ) = \exp ( - \mathrm { i } k _ { 0 } x )$ 的乘积。计算 ${ \mathcal { F } } \{ h \}$ 的一个方法是在（11.57）式中令 $f ( x ) = 1$ 。将k换成 $k - k _ { 0 }$ ，就得到1的变换式。由于 $\mathcal { F } \{ 1 \} = 2 \pi \delta ( k )$ (见习题11.4)，便有 ${ \mathcal { F } } \{ \mathrm { e } ^ { - \mathrm { i } k _ { 0 } x } \} = 2 \pi \delta ( k - k _ { 0 } )$ 。于是 $\mathcal { F } \{ \tilde { E } ( x ,

于是 $\mathcal { F } \{ \tilde { E } ( x , 0 ) \}$ 等于 $2 \pi \delta ( k - k _ { 0 } )$ 与中心在零点的高斯函数 $\exp ( - k ^ { 2 } / 4 a )$ 的卷积乘以 $1 / 2 \pi$ 。结果①仍是一个中心在 $k _ { 0 }$ 的高斯函数，即 $\mathrm { e } ^ { - ( k - k _ { 0 } ) 2 / 4 a }$ 0

11.3.4 衍射理论中的傅里叶方法

夫琅禾费衍射

傅里叶变换理论对夫琅禾费衍射机制提供了一个特别优美的深入认识。回到（10.41）式，将它改写为

$$
E ( Y , Z ) = { \frac { \mathcal { E } _ { A } \mathrm { e } ^ { \mathrm { i } ( \omega t - k R ) } } { R } } \iint _ { \mathrm { A p e r t u r e } } \mathrm { e } ^ { \mathrm { i } k ( Y y + Z z ) / R } \mathrm { d } y \mathrm { d } z\tag{11.61}
$$

这个公式适用于图10.

61}
$$

这个公式适用于图10.29，这个图画的是 $y z$ 平面上一个任意的衍射孔径，被一个单色平面波照射。量R是从孔径中心到场为 $E ( Y , Z )$ 的输出点的距离。孔径单位面积上的光源强度用 $\varepsilon _ { A }$ 表示。我们说的电场当然是随时间变的； $\mathrm { e x p i } ( \omega t - k r )$ 项表明了 $( Y , Z )$ 点的净扰动相位与孔径中心的相位的联系。 $1 / R$ 对应于场的振幅随着离孔径的距离的衰减。积分号前的相位项的意思不大，因为我们只对场的相对振幅分布感兴趣，在任何特定的输出点上的绝对相位是多少并无关紧要。因此，如果我们把自己限在输出空间中的一个小范围内，在这个范围内R基本上是个常数，那么除了 $\varepsilon _ { A }$ 外积分号前的所有系数可以归并为一个单一常数。

迄今为止都假设 $\varepsilon _ { A }$ 在整个孔径上是不变的，但情况肯定不一定是这样。确实，如果在孔径上放一块不平整又不干净的玻璃，那么从各个面元dydz出射的场的振幅和相位都可以不同。玻璃中可能存在的非均匀吸收，以及依赖于位置的光程长度，肯定会影响衍射场分布。$\varepsilon _ { A }$ 的变化，同相乘的常数因子一样，可以合并成一个单一的复数量

$$
\mathcal { A } ( y , z ) = \mathcal { A } _ { 0 } ( y , z ) \mathrm { e } ^ { \mathrm { i } \phi ( y , z ) }\tag{11.62}
$$

它称为孔径函数。孔径上场的振幅由 $A _ { 0 } ( y , z )$ 描述，而逐点的相位变化则由 $\exp [ \mathrm { i } \phi ( y , z ) ]$ 表示。因此， $\mathcal { A } _ { 0 } ( y , z ) \mathrm { d } y \mathrm { d } z$ 正比于从光源的微分元 dydz出射的衍射场。

z ) \mathrm { d } y \mathrm { d } z$ 正比于从光源的微分元 dydz出射的衍射场。将上面讲的合在一起，可以将（11.61）式重写为更一般的形式

$$
E ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } A ( y , z ) \mathrm { e } ^ { \mathrm { i } k ( Y y + Z z ) / R } \mathrm { d } y \mathrm { d } z\tag{11.63}
$$

因为孔径函数只在孔径上不等于零，积分限可以延伸到 $\pm \infty$

将给定点P处的 $\mathrm { d } E ( Y , Z )$ 想象为仿佛是一个在 $\vec { \mathbf { k } }$ 方向传播的平面波（如图11.44），其振幅由 $\boldsymbol { \mathcal { A } } ( y , z ) \mathrm { d y d z }$ 确定，将会是有帮助的。为了强调（11.63）式和（11.14）式之间的相似，让我们定义空间频率 $k _ { Y }$ 和 $k _ { Z }$ 为

---

## 第 1346 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
k _ { Z } \equiv k Z / R = k \sin \theta = k \cos \gamma\tag{11.65}
$$

[Source visual] 光学（第五版）重排版.pdf: 图 11.44 几何示意图
Context: $$
E ( k _ { Y } , k _ { Z } ) = \iint _ { - \infty } ^ { + \infty } A ( y , z ) e ^ { i ( k _ { Y } y + k _ { Z } z ) } d y d z\tag{11.66}
$$ 并得到以下关键结论：夫琅禾费衍射图样中的场分布，等于孔径上场分布（即孔径函数）的傅里叶变换式。用符号表示为

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Y } , k _ { Z } ) = { \mathcal { F } } \{ A ( y , z ) \}\tag{11.67}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
k _ { Y } \equiv k Y / R = k \sin \phi = k \cos \beta\tag{11.64}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Y } , k _ { Z } ) = \iint _ { - \infty } ^ { + \infty } A ( y , z ) e ^ { i ( k _ { Y } y + k _ { Z } z ) } d y d z\tag{11.66}
$$

$$
k _ { Y } \equiv k Y / R = k \sin \phi = k \cos \beta\tag{11.64}
$$

和

$$
k _ { Z } \equiv k Z / R = k \sin \theta = k \cos \gamma\tag{11.65}
$$

对于像平面上的每一点，有一个对应的空间频率。衍射场现在可以写为

$$
E ( k _ { Y } , k _ { Z } ) = \iint _ { - \infty } ^ { + \infty } A ( y , z ) e ^ { i ( k _ { Y } y + k _ { Z } z ) } d y d z\tag{11.66}
$$

图 11.44 几何示意图

并得到以下关键结论：夫琅禾费衍射图样中的场分布，等于孔径上场分布（即孔径函数）的傅里叶变换式。用符号表示为

$$
E ( k _ { Y } , k _ { Z } ) = { \mathcal { F } } \{ A ( y , z ) \}\tag{11.67}
$$

像平面上的场分布是孔径函数的空间频谱。于是逆变换为

(So.H.)

---

## 第 1347 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , \boldsymbol { z } ) = \mathcal { F } ^ { - 1 } \{ E ( k _ { Y } , k _ { Z } ) \}\tag{11.69}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Y } , k _ { Z } ) = \int _ { y = - b / 2 } ^ { + b / 2 } \int _ { z = - a / 2 } ^ { + a / 2 } \mathcal { A } _ { 0 } \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y + k _ { Z } z ) } \mathrm { d } y \mathrm { d } z
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A ( y , z ) = { \frac { 1 } { ( 2 \pi ) ^ { 2 } } } \iint _ { - \infty } ^ { + \infty } E ( k _ { Y } , k _ { Z } ) \mathrm { e } ^ { - \mathrm { i } ( k _ { Y } y + k _ { Z } z ) } \mathrm { d } k _ { Y } \mathrm { d } k _ { Z }\tag{11.68}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\begin{array} { r } { A ( y , z ) = \left\{ \begin{array} { l l } { \mathcal { A } _ { 0 } } & { \overset { \mathrm { \vartriangle } } { \exists } | z | \leqslant b / 2 \mathbb { H } \cdot \ v { j } } \\
 { 0 } & { \overset { \mathrm { \vartriangle } } { \exists } | z | > b / 2 \mathbb { H } \cdot \ v { j } } \end{array} \right. } \end{array}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\begin{array} { r } { E ( k _ { Z } ) = \mathcal { F } \{ \boldsymbol { A } ( z ) \} = \mathcal { A } _ { 0 } \int _ { z = - b / 2 } ^ { + b / 2 } \mathrm { e } ^ { \mathrm { i } k _ { Z } z } \mathrm { d } z } \\
 { E ( k _ { Z } ) = \mathcal { A } _ { 0 } b \mathrm { s i n c } k _ { Z } b / 2 \quad } \end{array}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Y } , k _ { Z } ) = { \mathcal { F } } \{ A ( y , z ) \}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E \left( k _ { Y } , k _ { Z } \right) = \mathcal { A } _ { 0 } b a \operatorname { s i n c } \frac { b k Y } { 2 R } \operatorname { s i n c } \frac { a k Z } { 2 R }
$$

$$
A ( y , z ) = { \frac { 1 } { ( 2 \pi ) ^ { 2 } } } \iint _ { - \infty } ^ { + \infty } E ( k _ { Y } , k _ { Z } ) \mathrm { e } ^ { - \mathrm { i } ( k _ { Y } y + k _ { Z } z ) } \mathrm { d } k _ { Y } \mathrm { d } k _ { Z }\tag{11.68}
$$

即

$$
\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , \boldsymbol { z } ) = \mathcal { F } ^ { - 1 } \{ E ( k _ { Y } , k _ { Z } ) \}\tag{11.69}
$$

像我们一再看到的那样，信号越局域化，它的变换式扩展得越宽——在二维情况下同样的结论也成立。衍射孔径越小，衍射光束的角宽度就越大，或等效地说，空间频带宽度越大。

还有一个小问题应当在这里说一下。

还有一个小问题应当在这里说一下。如果试图在远处的一个屏上实际观察夫琅禾费图样(不用透镜)，得到的将只是一个近似，真正的夫琅禾费图样是在平行光中生成，这种平行光不会在任何有效距离上会聚。这一般不会造成任何麻烦，因为实际观察的是辐照度，它同大距离上的理想分布是不可分辨的。但是，在任何虽然遥远但仍然有限距离的位置上，衍射申场的分布将和孔径函数的傅里叶变换在相位上稍有不同。由于我们甚至不能测量电场，这个问题不像是一个有实际意义的问题，今后将简单地忽视它。

单缝

作为说明这个方法的一个实例，考虑图10.15中的一条 $y$ 方向的长狭缝，它被一个平面波照明。假定在孔径上没有相位或振幅变化， $\scriptstyle A ( y , z )$ 具有方脉冲的形状：

$$
\begin{array} { r } { A ( y ,

z )$ 具有方脉冲的形状：

$$
\begin{array} { r } { A ( y , z ) = \left\{ \begin{array} { l l } { \mathcal { A } _ { 0 } } & { \overset { \mathrm { \vartriangle } } { \exists } | z | \leqslant b / 2 \mathbb { H } \cdot \ v { j } } \\
 { 0 } & { \overset { \mathrm { \vartriangle } } { \exists } | z | > b / 2 \mathbb { H } \cdot \ v { j } } \end{array} \right. } \end{array}
$$

其中 $\mathcal { A } _ { 0 }$ 不再是y和z的函数。若把它当作一个一维问题来处理，

$$
\begin{array} { r } { E ( k _ { Z } ) = \mathcal { F } \{ \boldsymbol { A } ( z ) \} = \mathcal { A } _ { 0 } \int _ { z = - b / 2 } ^ { + b / 2 } \mathrm { e } ^ { \mathrm { i } k _ { Z } z } \mathrm { d } z } \\
 { E ( k _ { Z } ) = \mathcal { A } _ { 0 } b \mathrm { s i n c } k _ { Z } b / 2 \quad } \end{array}
$$

其中的 $k _ { Z } = k \sin \theta$ ，这正是10.2.

2.1节里导出的形式。矩形孔径的远场衍射图样（10.2.4节）是狭缝衍射图样的二维对应物。令 $\scriptstyle A ( y , z )$ 在孔径上仍等于 $A _ { 0 }$ (图 10.30),

$$
E ( k _ { Y } , k _ { Z } ) = { \mathcal { F } } \{ A ( y , z ) \}
$$

$$
E ( k _ { Y } , k _ { Z } ) = \int _ { y = - b / 2 } ^ { + b / 2 } \int _ { z = - a / 2 } ^ { + a / 2 } \mathcal { A } _ { 0 } \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y + k _ { Z } z ) } \mathrm { d } y \mathrm { d } z
$$

于是

$$
E \left( k _ { Y } , k _ { Z } \right) = \mathcal { A } _ { 0 } b a \operatorname { s i n c } \frac { b k Y } { 2 R } \operatorname { s i n c } \frac { a k Z } { 2 R }
$$

正像（10.42）式中一样，其中ba是孔的面积。

杨氏实验：双缝在对杨氏实验的初次讨论中（9.

42）式中一样，其中ba是孔的面积。

杨氏实验：双缝在对杨氏实验的初次讨论中（9.3节），我们取缝的宽度为无穷小。于是孔径函数是对称的两个δ脉冲，而衍射图样中对应的场振幅是其傅里叶变换，即余弦函数。求平方后，得到图9.12的熟悉的余弦平方辐照度分布。更现实地，每个孔径实际上具有某个有限大小的形状，真实的衍射图样绝不可能这样简单。图11.45示出的是空洞是实际狭缝的情形。孔径函数 $g ( x )$ 由定下每条缝位置的δ函数构成的h(x)与对应于具体开孔的矩形脉冲f(x)作卷积而得到。由卷积定理，它们的傅里叶变换式之积就是受调制的余弦振幅函数，它代表落在像平面上的衍射场。平方后将产生预期的辐照度分布，如图10.18所示。

平方后将产生预期的辐照度分布，如图10.18所示。图上画出了一维变换式与自变量k的函数关系曲线，不过这等价于借（11.64）式之助对像空间变量来画。（同样的推理用于圆孔径将得出图12.2中的条纹图样）。

---

## 第 1348 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 有限大小的形状，真实的衍射图样绝不可能这样简单。图11.45示出的是空洞是实际狭缝的情形。孔径函数 $g ( x )$ 由定下每条缝位置的δ函数构成的h(x)与对应于具体开孔的矩形脉冲f(x)作卷积而得到。由卷积定理，它们的傅里叶变换式之积就是受调制的余弦振幅函数，它代表落在像平面上的衍射场。平方后将产生预期的辐照度分布，如图10.18所示。图上画出了一维变换式与自变量k的函数关系曲线，不过这等价于借（11.64）式之助对像空间变量来画。（同样的推理用于圆孔径将得出图12.2中的条纹图样）。 图 11.45 卷积定理的图示 三缝参看图11.

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_868810c666b195c7bad634f32aa516a68fdf5e195c5fb700ecabd8be15d0b702.jpg

这是一张矩形脉冲函数的示意图，横轴为 x，纵轴为 f(x)。函数在区间 [-b/2, b/2] 上值为 1，其余区间为 0。图中明确标注了坐标轴刻度：x轴为 -b/2、0、+b/2；y轴为 1。该图表示一个在中心对称区间内取常数值的矩形波，是信号处理与概率论中常见的基础函数模型，其面积为 b，常用于表示脉冲、窗函数或离散化近似。图示直观体现了函数的有限支撑与阶跃特性。

[图像描述] part08_ef6859b932fa52aa11d4a6909bd7ab9d4f23e90f6d3c3ec33c79f2baf1b4ee6d.jpg

该图为函数 h(x) 在 x 轴上的示意图。横轴为 x，纵轴为 h(x)，在 x = -a/2 和 x = a/2 处各有一个向上箭头，表示函数值为 1/2，其余位置函数值为0。图中无连续曲线，仅用离散箭头标示特定点的函数值。该图表达的教学含义是：函数 h(x) 是一个以原点为中心、周期为 a 的周期性函数，其在 x = ±a/2 处取值为 1/2，其余位置为 0，常用于表示脉冲或采样信号。图中可见文字：“h(x)”、“1/2”、“x”、“-a/2”、“0”、“+a/2”。

2中的条纹图样）。 图 11.45 卷积定理的图示 三缝参看图11.14d，我们清楚地看到，图中的三个δ函数的阵列的傅里叶变换将产生一个被抬升的余弦函数，升

光学（第五版）


情形。孔径函数g(x) 由定下每条缝位置的δ 函数构成的h(x) 与对应于具体开孔的矩形脉冲
f(x) 作卷积而得到。由卷积定理，它们的傅里叶变换式之积就是受调制的余弦振幅函数，它
代表落在像平面上的衍射场。平方后将产生预期的辐照度分布，如图10.18 所示。图上画出
了一维变换式与自变量k 的函数关系曲线，不过这等价于借（11.64）式之助对像空间变量来
画。（同样的推理用于圆孔径将得出图12.2 中的条纹图样）。





                                          1348

---

## 第 1349 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.45 卷积定理的图示
Context: 1348 三缝参看图11.14d，我们清楚地看到，图中的三个δ函数的阵列的傅里叶变换将产生一个被抬升的余弦函数，升高多少与零频项即位于原点的δ函数成正比。当这个δ函数的振幅是另两个的两倍大时，抬升的余弦函数之值完全为正。现在假设我们有三条理想窄的平行狭缝，受到均匀照明。其孔径函数对应于图11.46a，中间的δ函数的大小是它以前的大小的一半。因此，余弦变换式将往下降四分之一，见图11.46b。这对应于衍射电场的振幅，它的平方（图11.46c）是三缝衍射的辐照度图样。

[Source visual] 光学（第五版）重排版.pdf: 图11.46代表3条狭缝的3个相等的δ函数的傅里叶变换
Context: 三缝参看图11.14d，我们清楚地看到，图中的三个δ函数的阵列的傅里叶变换将产生一个被抬升的余弦函数，升高多少与零频项即位于原点的δ函数成正比。当这个δ函数的振幅是另两个的两倍大时，抬升的余弦函数之值完全为正。现在假设我们有三条理想窄的平行狭缝，受到均匀照明。其孔径函数对应于图11.46a，中间的δ函数的大小是它以前的大小的一半。因此，余弦变换式将往下降四分之一，见图11.46b。这对应于衍射电场的振幅，它的平方（图11.

46b。这对应于衍射电场的振幅，它的平方（图11.46c）是三缝衍射的辐照度图样。 切趾法

图 11.45 卷积定理的图示

三缝参看图11.14d，我们清楚地看到，图中的三个δ函数的阵列的傅里叶变换将产生一个被抬升的余弦函数，升高多少与零频项即位于原点的δ函数成正比。当这个δ函数的振幅是另两个的两倍大时，抬升的余弦函数之值完全为正。现在假设我们有三条理想窄的平行狭缝，受到均匀照明。其孔径函数对应于图11.46a，中间的δ函数的大小是它以前的大小的一半。因此，余弦变换式将往下降四分之一，见图11.46b。这对应于衍射电场的振幅，它的平方（图11.46c）是三缝衍射的辐照度图样。

图11.46代表3条狭缝的3个相等的δ函数的傅里叶变换

切趾法

切趾法（apodization）这个术语来自希腊文α（拿走）和πoδoσ（意思是脚）。

它的意思是抑制衍射图样的次极大（傍瓣）或“脚趾”的过程。在圆形光瞳的情况（10.2.5节），衍射图样是一个中央亮点周围环绕着许多同心环。第一个环的通量密度是中心峰值的1.75%一这个值虽小，却会带来麻烦。投射到像平面上的光的大约16%分布在各个环上。这些傍瓣的出现将使光学系统的分辨本领减小到需要用切趾法的程度，这样的情况往往在天文学和光谱学中出现。例如，天空中最亮的恒星天狼星（在大犬座中）实际上是一个双星。它的伴星是一个暗淡的白矮星，它们环绕公共质心旋转。由于极大的亮度差异 $( 1 0 ^ { 4 }$ 比1），用望远镜观察时，暗淡的伴星的像通常被主星的衍射图样的傍瓣完全掩盖。

切趾法可以用好几种方法实现，例如改变孔径的形状或改变孔径的传输特性①。从（11.66）式我们已知，衍射场分布等于 $\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , z )$ 的傅里叶变换。因此可以用改变 $A _ { 0 } ( y , z )$ 或$\phi ( y , z )$ 的办法使傍瓣发生变化。也许最简单的方法是只对 $A _ { 0 } ( y , z )$ 进行处理。这可以用适当镀膜的平板玻璃覆盖孔径（或把物镜本身适当镀膜）在物理上实现。设在yz平面内从中心沿径向向外趋向圆形光瞳的周界时，涂层越来越不透明，透射场将相应地随离开光轴的距离减小，直到在孔径周界上变成可以忽略。特别是，想象这种振幅减小遵循高斯曲线。于是$A _ { 0 } ( y , z )$ 是高斯函数，它的变换式 $E ( Y ,

于是$A _ { 0 } ( y , z )$ 是高斯函数，它的变换式 $E ( Y , Z )$ 同样也是高斯函数，从而各个光环就消失了。即使中心峰值变宽，傍瓣却的确被抑制了（图11.47）。

---

## 第 1350 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } \left( y ^ { \prime } , z ^ { \prime } \right) \mathrm { e } ^ { \mathrm { i } k ( Y y ^ { \prime } + Z z ^ { \prime } ) / R } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime } \times \sum _ { j = 1 } ^ { N } \mathrm { e } ^ { \mathrm { i } k ( Y y _ { j } + Z z _ { j } ) / R }\tag{11.71}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( Y , Z ) = \sum _ { j = 1 } ^ { N } \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } \left( y ^ { \prime } , z ^ { \prime } \right) \mathrm { e } ^ { \mathrm { i } k \left[ Y ( y _ { j } + y ^ { \prime } ) + Z ( z _ { j } + z ^ { \prime } ) \right] / R } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime }\tag{11.70}
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.47爱里图样与高斯函数的比较
Context: 审视这一过程的另一富于启发性的、吸引人的方式是认识到，更高的空间频率将会对丰富要综合的函数的细节做出贡献。早先在一维情况下曾看到（图7.34），高频是用来充填方脉冲的边角的。同样，由于 $\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , \boldsymbol { z } ) = \mathcal { F } ^ { - 1 } \{ E ( k _ { Y } , k _ { Z } ) \}$ ，孔径的尖锐边缘要求在衍射场中必定有高空间频率的可观的贡献。由此得到，使 $A _ { 0 } ( y , z )$ 逐渐减弱会减弱这些高频，而这就会抑制旁瓣。

z )$ 逐渐减弱会减弱这些高频，而这就会抑制旁瓣。 切趾法是内容更广的空间滤波技术的一个方面，在第13章将对空间滤波技术作一广泛而非数学的讨论。

审视这一过程的另一富于启发性的、吸引人的方式是认识到，更高的空间频率将会对丰富要综合的函数的细节做出贡献。早先在一维情况下曾看到（图7.34），高频是用来充填方脉冲的边角的。同样，由于 $\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , \boldsymbol { z } ) = \mathcal { F } ^ { - 1 } \{ E ( k _ { Y } , k _ { Z } ) \}$ ，孔径的尖锐边缘要求在衍射场中必定有高空间频率的可观的贡献。由此得到，使 $A _ { 0 } ( y , z )$ 逐渐减弱会减弱这些高频，而这就会抑制旁瓣。

图11.47爱里图样与高斯函数的比较

切趾法是内容更广的空间滤波技术的一个方面，在第13章将对空间滤波技术作一广泛而非数学的讨论。

阵列定理

将上面的一些想法推广到二维情况，设想有一张屏，上有N个相同的孔，如图11.

阵列定理

将上面的一些想法推广到二维情况，设想有一张屏，上有N个相同的孔，如图11.48所示。在每个孔径内相同的相对位置上，分别在位置 $( y _ { 1 } , z _ { 1 } ) , ( y _ { 2 } , z _ { 2 } ) , \cdot \cdot \cdot , ( y _ { N } , z _ { N } )$ 放置一点$O _ { 1 } , O _ { 2 } , \cdots , O _ { N }$ 。每一点作为一个本地坐标系 $( y ^ { \prime } , z ^ { \prime } )$ 的原点。于是第i个孔径的本地坐标系中的一点 $( y ^ { \prime } , z ^ { \prime } )$ 在 $( y , z )$ 坐标系中的坐标就是 $( y _ { j } + y ^ { \prime } , z _ { j } + z ^ { \prime } )$ 。在相干单色照明下，得到的像平面上某点P上的夫琅禾费衍射场 $E ( Y , Z )$ 将是每个分开的孔径在P点产生的场的叠加；换句话说，

$$
E ( Y ,

Z )$ 将是每个分开的孔径在P点产生的场的叠加；换句话说，

$$
E ( Y , Z ) = \sum _ { j = 1 } ^ { N } \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } \left( y ^ { \prime } , z ^ { \prime } \right) \mathrm { e } ^ { \mathrm { i } k \left[ Y ( y _ { j } + y ^ { \prime } ) + Z ( z _ { j } + z ^ { \prime } ) \right] / R } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime }\tag{11.70}
$$

或

$$
E ( Y , Z ) = \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } \left( y ^ { \prime } , z ^ { \prime } \right) \mathrm { e } ^ { \mathrm { i } k ( Y y ^ { \prime } + Z z ^ { \prime } ) / R } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime } \times \sum _ { j = 1 } ^ { N } \mathrm { e } ^ { \mathrm { i } k ( Y y _ { j } + Z z _ { j } ) / R }\tag{11.71}
$$

其中， $\boldsymbol { \mathcal { A } } _ { I } ( \boldsymbol { y } ^ { \prime } ,

71}
$$

其中， $\boldsymbol { \mathcal { A } } _ { I } ( \boldsymbol { y } ^ { \prime } , z ^ { \prime } )$ 是适用于每个孔的单个孔径函数。用（11.64）式和（11.65）式，可将上式改写为

---

## 第 1351 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A _ { \delta } = \sum _ { j } \delta ( y - y _ { j } ) \delta ( z - z _ { j } )\tag{11.73}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Y } , k _ { Z } ) = \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y ^ { \prime } + k _ { Z } z ^ { \prime } ) } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime } \times \sum _ { j = 1 } ^ { N } \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y _ { j } ) } \mathrm { e } ^ { \mathrm { i } ( k _ { Z } z _ { j } ) }\tag{11.72}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \left\{ \boldsymbol { A } ( y , z ) \right\} = \mathcal { F } \left\{ \boldsymbol { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \right\} \cdot \mathcal { F } \left\{ \boldsymbol { A } _ { \delta } \right\}\tag{11.74}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { A } ( y , z ) = \mathcal { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \ast A _ { \delta }\tag{11.75}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \left\{ \boldsymbol { A } ( y , z ) \right\} = \mathcal { F } \left\{ \boldsymbol { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \right\} \cdot \mathcal { F } \left\{ \boldsymbol { A } _ { \delta } \right\}\tag{11.74}
$$ 这个等式是阵列定理的一种陈述，这个定理说：许多方向相同的全同孔径阵列的夫琅禾费衍射图样中的场分布，等于单个孔径函数的傅里叶变换式（即它的衍射场分布）乘以排列成同样组态的一组点源将产生的图样（即 $A _ { \delta }$ 的变换式）。

[图像描述] part08_d088d6a02d5f5cf5919ca84c2576f4f01404649d479582e634fc6972c8d62ee2.jpg

该图为三维坐标系下的坐标变换示意图。图中包含两个坐标系：原坐标系（x, y, z）与新坐标系（x', y', z'），原点分别为 O₁ 和 Oⱼ，新坐标系相对于原坐标系平移（yⱼ, zⱼ）。三个不规则闭合曲线分别位于 O₁、O₂ 和新坐标系原点 Oⱼ 附近，代表不同空间位置的物体或区域。坐标轴标注清晰，横轴为 y，纵轴为 z。图示用于说明坐标系平移与物体空间位置关系，常用于机械、机器人或计算机视觉中描述物体在不同参考系下的姿态与位置。

$$
E ( k _ { Y } , k _ { Z } ) = \iint _ { - \infty } ^ { + \infty } \mathcal { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y ^ { \prime } + k _ { Z } z ^ { \prime } ) } \mathrm { d } y ^ { \prime } \mathrm { d } z ^ { \prime } \times \sum _ { j = 1 } ^ { N } \mathrm { e } ^ { \mathrm { i } ( k _ { Y } y _ { j } ) } \mathrm { e } ^ { \mathrm { i } ( k _ { Z } z _ { j } ) }\tag{11.72}
$$

注意上式中的积分是单个孔径函数的傅里叶变换，而和式则是下述的δ函数阵列的傅里叶变换[（11.42）式]

$$
A _ { \delta } = \sum _ { j } \delta ( y - y _ { j } ) \delta ( z - z _ { j } )\tag{11.73}
$$

既然 $E ( k _ { Y } , k _ { Z } )$ 自身是整个阵列的总孔径函数的变换式 $\mathcal { F } \{ \mathcal { A } ( y , z ) \}$ ，我们有

$$
\mathcal { F } \left\{ \boldsymbol { A } ( y ,

z ) \}$ ，我们有

$$
\mathcal { F } \left\{ \boldsymbol { A } ( y , z ) \right\} = \mathcal { F } \left\{ \boldsymbol { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \right\} \cdot \mathcal { F } \left\{ \boldsymbol { A } _ { \delta } \right\}\tag{11.74}
$$



这个等式是阵列定理的一种陈述，这个定理说：许多方向相同的全同孔径阵列的夫琅禾费衍射图样中的场分布，等于单个孔径函数的傅里叶变换式（即它的衍射场分布）乘以排列成同样组态的一组点源将产生的图样（即 $A _ { \delta }$ 的变换式）。

图 11.48 多孔径组态

这还可以从一种稍微不同的观点来看。总的孔径函数可以由单个孔径函数与合适的δ函数阵列求卷积得到，每个δ函数坐落在坐标原点 $\left( y _ { 1 } , z _ { 1 } \right) , \left( y _ { 2 } , z _ { 2 } \right)$ ，等之中的一个上。因此

$$
\mathcal { A } ( y ,

\left( y _ { 2 } , z _ { 2 } \right)$ ，等之中的一个上。因此

$$
\mathcal { A } ( y , z ) = \mathcal { A } _ { I } ( y ^ { \prime } , z ^ { \prime } ) \ast A _ { \delta }\tag{11.75}
$$

于是阵列定理直接从卷积定理（11.53）式推出。

作为一个简单例子，设想再次用沿y方向的两条狭缝做杨氏实验，狭缝宽为b，两条狭缝的间距为 $a$ 。每条狭缝单独的孔径函数都是阶跃函数，

---

## 第 1352 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( k _ { Z } ) = 2 \mathcal { A } _ { I 0 } b \mathrm { s i n c } \left( \frac { k _ { Z } b } { 2 } \right) \mathrm { c o s } \left( \frac { k _ { Z } a } { 2 } \right)
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \left[ \int _ { - \infty } ^ { + \infty } f ( t ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t \right] \mathrm { d } \omega
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ A _ { \delta } \} = 2 \cos k _ { Z } a / 2
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \left\{ \mathcal { A } _ { I } ( z ^ { \prime } ) \right\} = \mathcal { A } _ { I 0 } b \mathrm { s i n c } k _ { Z } b / 2
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A _ { I } ( z ^ { \prime } ) = \left\{ \begin{array} { l l } { \mathcal { A } _ { I 0 } } & { \triangleq | z ^ { \prime } | \leqslant b / 2 \sharp \right\} } \\
 { 0 } & { \triangleq | z ^ { \prime } | > b / 2 \sharp \big \rfloor } \end{array}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | F ( \omega ) | ^ { 2 } \mathrm { d } \omega\tag{11.76}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A _ { \delta } = \delta ( z - a / 2 ) + \delta ( z + a / 2 )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \int _ { - \infty } ^ { + \infty } f ( t ) \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { \ast } ( \omega ) \mathrm { e } ^ { + \mathrm { i } \omega t } \mathrm { d } \omega \right] \mathrm { d } t
$$

$$
A _ { I } ( z ^ { \prime } ) = \left\{ \begin{array} { l l } { \mathcal { A } _ { I 0 } } & { \triangleq | z ^ { \prime } | \leqslant b / 2 \sharp \right\} } \\
 { 0 } & { \triangleq | z ^ { \prime } | > b / 2 \sharp \big \rfloor } \end{array}
$$

于是

$$
\mathcal { F } \left\{ \mathcal { A } _ { I } ( z ^ { \prime } ) \right\} = \mathcal { A } _ { I 0 } b \mathrm { s i n c } k _ { Z } b / 2
$$

对于位 $\mathcal { F } ~ z = \pm a / 2$ 的狭缝，

$$
A _ { \delta } = \delta ( z - a / 2 ) + \delta ( z + a / 2 )
$$

由（11.

43）式

$$
\mathcal { F } \{ A _ { \delta } \} = 2 \cos k _ { Z } a / 2
$$

因而

$$
E ( k _ { Z } ) = 2 \mathcal { A } _ { I 0 } b \mathrm { s i n c } \left( \frac { k _ { Z } b } { 2 } \right) \mathrm { c o s } \left( \frac { k _ { Z } a } { 2 } \right)
$$

同早先得到的结论（图11.31）相同。得到的辐照度图样是受一个sinc函数平方衍射包络调制的一组余弦函数平方干涉条纹。

11.3.5 频谱和相关

帕塞瓦尔公式

设 $f ( x )$ 是一个有限宽度的脉冲， $F ( k )$ 是它的傅里叶变换式[(11.5)式]。回想7.8节，我们知道函数 $F ( k )$ 是 $f ( x )$ 的空间频谱的振幅。于是 $F ( k ) \mathrm { d } k$ 表示脉冲的频率在k到 $k + d k$ 之间的分量的振幅。

于是 $F ( k ) \mathrm { d } k$ 表示脉冲的频率在k到 $k + d k$ 之间的分量的振幅。因此 $| F ( k ) |$ 仿佛起着频谱振幅密度的作用，它的平方 $| F ( k ) | ^ { 2 }$ 应当正比干单位空间频率间隔内的能量。类似地，在时域中，若 $f ( t )$ 是辐射电场， $| f ( t ) | ^ { 2 }$ 便正比于辐射通量或功率，而发射的总能量则正比于 $\textstyle \int _ { 0 } ^ { \infty } | f ( t ) | ^ { 2 } \mathrm { d } t$ 。让 $F ( \omega ) = { \mathcal { F } } \{ f ( t ) \}$ ，看来 $| F ( \omega ) | ^ { 2 }$ 必定是每单位时间频率间隔内能量的量度。更精确点，让我们通过适当的傅里叶变换来计算$\textstyle \int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t$ 。因为 $| f ( t ) | ^ { 2 } = f ( t ) f ^ { * } ( t ) = f ( t ) \cdot [ { \mathcal

因为 $| f ( t ) | ^ { 2 } = f ( t ) f ^ { * } ( t ) = f ( t ) \cdot [ { \mathcal { F } } ^ { - 1 } \{ { \mathcal { F } } ( \omega ) \} ] ^ { * }$

$$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \int _ { - \infty } ^ { + \infty } f ( t ) \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { \ast } ( \omega ) \mathrm { e } ^ { + \mathrm { i } \omega t } \mathrm { d } \omega \right] \mathrm { d } t
$$

交换积分次序，得到

$$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \left[ \int _ { - \infty } ^ { + \infty } f ( t ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t \right] \mathrm { d } \omega
$$

因此

$$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm

d } t \right] \mathrm { d } \omega
$$

因此

$$
\int _ { - \infty } ^ { + \infty } | f ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | F ( \omega ) | ^ { 2 } \mathrm { d } \omega\tag{11.76}
$$

---

## 第 1353 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( t ) = \left\{ \begin{array} { l l } { 0 } & { \mathcal { N } t = - \infty \not \exists \ ! | t = 0 } \\
 { f _ { 0 } \mathrm { e } ^ { - t / 2 \tau } \cos \omega _ { 0 } t } & { \mathcal { N } t = 0 \not \exists \ ! | t = + \infty } \end{array} \right.
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
| F ( \omega ) | ^ { 2 } = \frac { f _ { 0 } ^ { 2 } } { \gamma ^ { 2 } } \frac { \gamma ^ { 2 } / 4 } { ( \omega - \omega _ { 0 } ) ^ { 2 } + \gamma ^ { 2 } / 4 }\tag{11.79}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( \omega ) = \int _ { 0 } ^ { \infty } ( f _ { 0 } \mathrm { e } ^ { - t / 2 \tau } \cos { \omega _ { 0 } t } ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t\tag{11.78}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( \omega ) = \frac { f _ { 0 } } { 2 } \left[ \frac { 1 } { 2 \tau } - i ( \omega + \omega _ { 0 } ) \right] ^ { - 1 } + \frac { f _ { 0 } } { 2 } \left[ \frac { 1 } { 2 \tau } - i ( \omega - \omega _ { 0 } ) \right] ^ { - 1 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | f ( x ) | ^ { 2 } \mathrm { d } x = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | F ( k ) | ^ { 2 } \mathrm { d } k\tag{11.77}
$$

其中 $| F ( \omega ) | ^ { 2 } = F ^ { * } ( \omega ) F ( \omega )$ 。（11.76）式叫做帕塞瓦尔（Parseval）公式。如预期的那样，总能量正比于 $| F ( \omega ) | ^ { 2 }$ 曲线下的面积，因而有时把 $| F ( \omega ) | ^ { 2 }$ 叫做功率谱或能量的谱分布。空域的相应公式为

$$
\int _ { - \infty } ^ { + \infty } | f ( x ) | ^ { 2 } \mathrm { d } x = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | F ( k ) | ^ { 2 } \mathrm { d } k\tag{11.77}
$$

洛伦兹线型

作为这些观念如何应用于实际中的一个说明，考虑图11.49中画的 $x = 0$ 处的阻尼简谐波 $f ( t )$ 。这里

$$
f ( t ) = \left\{ \begin{array} { l l } { 0 } & { \mathcal { N } t = - \infty \not \exists \ !

| t = 0 } \\
 { f _ { 0 } \mathrm { e } ^ { - t / 2 \tau } \cos \omega _ { 0 } t } & { \mathcal { N } t = 0 \not \exists \ ! | t = + \infty } \end{array} \right.
$$

每当一个量的变化率依赖于它的瞬时值时，将相当普遍地出现负指数依赖关系。在现在的情况下，可以假设原子辐射的功率按 $\left( \mathrm { e } ^ { - t / \tau } \right) ^ { 1 / 2 }$ 变化。任何时候，都把 $\tau$ 称为振动的时间常数，而 $\tau ^ { - 1 } = \gamma$ 则称为阻尼常数。f(t)的变换式为

$$
F ( \omega ) = \int _ { 0 } ^ { \infty } ( f _ { 0 } \mathrm { e } ^ { - t / 2 \tau } \cos { \omega _ { 0 } t } ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t\tag{11.

78}
$$

计算后得到

$$
F ( \omega ) = \frac { f _ { 0 } } { 2 } \left[ \frac { 1 } { 2 \tau } - i ( \omega + \omega _ { 0 } ) \right] ^ { - 1 } + \frac { f _ { 0 } } { 2 } \left[ \frac { 1 } { 2 \tau } - i ( \omega - \omega _ { 0 } ) \right] ^ { - 1 }
$$

当 $f ( t )$ 是一个原子的辐射场时，τ表示激发态的寿命（从大约1.0 ns到10 ns）。现在若我们构建功率谱 $F ( \omega ) F ^ { * } ( \omega )$ ，它将由中心在±ω0的两个峰组成，两峰相隔 $2 \omega _ { 0 }$ 。在光学频段， $\omega _ { 0 } \gg \gamma$ ，两个峰都很窄，离得很远，实际上不会交叠。两个峰的形状由图11.49中的调制包络的变换式决定，它是一条负指数曲线。峰的位置由被调制的余弦波的频率确定，存在有两个峰这一事实，则是余弦函数的频谱在这个对称的频率表示中的反映。

为了从 $F ( \omega ) F ^ { * } ( \omega )$ 决

定可观察的频谱，只需考虑正频率项，即

$$
| F ( \omega ) | ^ { 2 } = \frac { f _ { 0 } ^ { 2 } } { \gamma ^ { 2 } } \frac { \gamma ^ { 2 } / 4 } { ( \omega - \omega _ { 0 } ) ^ { 2 } + \gamma ^ { 2 } / 4 }\tag{11.79}
$$

它在 $\omega = \omega _ { 0 }$ 处有极大值 $f _ { 0 } ^ { 2 } / \gamma ^ { 2 }$ ，如图11.50所示。在半功率点 $( \omega - \omega _ { 0 } ) = \pm \gamma / 2$ $| F ( \omega ) | ^ { 2 } = f _ { 0 } ^ { 2 } / 2 \gamma ^ { 2 }$ 这是极大值的一半。两个半功率点之间的谱线宽度等于 $\gamma$

---

## 第 1354 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.49 阻尼简谐波 (a)
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1353

[图像描述] part08_da4f3adcf0c0b4b2b8e314436aefa04b9219b4494750a0769beda207002799e1.jpg

该图为振荡衰减曲线示意图，横轴为时间 t，纵轴为函数 f(t)。图中实线为振幅衰减的振荡波，虚线为指数衰减包络线 f₀e⁻ᵗ/τ，包络线标注了衰减常数 τ。图中标注 λ₀ = 2πc/ω₀，代表初始波长或周期。曲线显示振荡信号在衰减包络内振荡，振幅随时间指数衰减，频率恒定。图示说明了物理系统（如阻尼振荡或弛豫过程）中振荡与衰减的耦合行为，常用于教学解释阻尼谐振或量子跃迁弛豫过程。

光学（第五版）





图11.49 阻尼简谐波





       1354

---

## 第 1355 页

[Source visual] 光学（第五版）重排版.pdf: 图11.50（a）洛伦兹线型的共振；（b）高斯线型与洛伦兹线型的比较
Context: 1354 （11.79）式给出的曲线叫做共振曲线或洛伦兹线型。由激发态的有限寿命引起的频带宽度叫做自然线宽。

图11.50（a）洛伦兹线型的共振；（b）高斯线型与洛伦兹线型的比较

（11.79）式给出的曲线叫做共振曲线或洛伦兹线型。由激发态的有限寿命引起的频带宽度叫做自然线宽。

如果发生辐射的原子受到碰撞，它会损失能量，从而进一步缩短发射的持续时间。在这个过程中频带宽度增大，这叫做洛伦兹增宽。这时频谱仍然具有洛伦兹线型。还有，由于气体中原子的无规热运动，频带宽度将会通过多普勒效应增大。这叫做多普勒增宽，它形成高斯型频谱。高斯型频谱在 $\omega _ { 0 }$ 邻近下降得比洛伦兹线型慢，然后比后者下降更快。这些效应可以通过对高斯函数和洛伦兹函数进行卷积，使它们在数学上合在一起，得出单一频谱。

这些效应可以通过对高斯函数和洛伦兹函数进行卷积，使它们在数学上合在一起，得出单一频谱。在低气压下的气体放电中，高斯型要宽得多，一般占主导地位。

自关联和交叉关联

在信号分析包括空间信号和时间信号这门学科中，有对数据集合进行比较的重要技术：交叉关联和自关联。在时域里，交叉关联提供了对存在于两个波形（或两组数据）之间的相似性的量度，它被显示为被加于两个信号之一的时移的函数。换句话说，将一个信号越过另一个信号移动，在每个相对位置上比较这两个信号。我们更常关心的是图像，它们的关联是空域中X的函数，对应于两个函数 $f ( x )$ 与 $h ( x )$ 之积的积分，倘若它们中的一个沿x轴先移动一段距离X。常常有一个长时间持续的时间信号（比方说一个总是存在的造成模糊的噪声背景)，人们要在其中搜寻一个更短暂的特定信号。

或者，我们面前可能有一大堆数据，比方，一个城市房顶的照片，我们必须在这张照片中搜寻特定的一座建筑。

一个信号和它自身的交叉关联叫做自关联。它代表一组数据与这组数据的时间延迟（或空间移位）版本之间的相似程度。换句话说，自关联是空域中X的函数，它对应于函数f(x)

---

## 第 1356 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega \tau } \mathrm { d } \omega\tag{11.81}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ( t ) f ^ { * } ( t - \tau ) \mathrm { d } t\tag{11.84}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( t + \tau ) = \mathscr { F } ^ { - 1 } \left\{ F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega \tau } \right\}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t = \int _ { - \infty } ^ { + \infty } f ( t + \tau ) \times \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \mathrm { e } ^ { + \mathrm { i } \omega t } \mathrm { d } \omega \right] \mathrm { d } t\tag{11.80}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f h } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ^ { * } ( t ) h ( t + \tau ) d t\tag{11.85}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( \tau ) \equiv \int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t\tag{11.82}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \left[ \int _ { - \infty } ^ { + \infty } f ( t + \tau ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t \right] \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \mathcal { F } \{ f ( t + \tau ) \} \mathrm { d } \omega
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( t + \tau ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega ( t + \tau ) } \mathrm { d } \omega
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \left\{ c _ { f f } ( \tau ) \right\} = | F ( \omega ) | ^ { 2 }\tag{11.83}
$$

与其自身沿 $x$ 轴移动一个距离X后的新函数的乘积的积分。今天已有这样的光学器件，称为关联器，它实时实现这一过程。这些技术有各种各样的应用，从指纹和DNA证认到自动生产线上机器人眼的运作。

现在回到帕塞瓦尔公式的推导，全程再重复一次，但稍作修正。我们想要用与前面大致相同的方法计算 $\textstyle \int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t$ 。于是，若 $F ( \omega ) = { \mathcal { F } } \{ f ( t ) \}$

$$
\int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t = \int _ { - \infty } ^ { + \infty } f ( t + \tau ) \times \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \mathrm { e } ^ { + \mathrm { i } \omega t } \mathrm { d } \omega \right] \mathrm { d } t\tag{11.

80}
$$

改变积分次序，上式变为

$$
\frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \left[ \int _ { - \infty } ^ { + \infty } f ( t + \tau ) \mathrm { e } ^ { \mathrm { i } \omega t } \mathrm { d } t \right] \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) \mathcal { F } \{ f ( t + \tau ) \} \mathrm { d } \omega
$$

为了计算最后的积分中的变换式，注意在（11.

9）式中作变量变换后得到

$$
f ( t + \tau ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega ( t + \tau ) } \mathrm { d } \omega
$$

因而

$$
f ( t + \tau ) = \mathscr { F } ^ { - 1 } \left\{ F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega \tau } \right\}
$$

所以如上所述， ${ \mathcal { F } } \left\{ f ( t + \tau ) \right\} = F ( \omega ) e ^ { - i \omega \tau }$ ，（11.80）式变为

$$
\int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } F ^ { * } ( \omega ) F ( \omega ) \mathrm { e } ^ { - \mathrm { i } \omega \tau } \mathrm { d } \omega\tag{11.81}
$$

两边都是参量 $\tau$ 的函数。

81}
$$

两边都是参量 $\tau$ 的函数。这个公式的左边叫做f(t)的自相关，用

$$
c _ { f f } ( \tau ) \equiv \int _ { - \infty } ^ { + \infty } f ( t + \tau ) f ^ { * } ( t ) \mathrm { d } t\tag{11.82}
$$

表示，常常用符号写作 $f ( t ) \star f ^ { * } ( t )$ 。取两边的变换式，这时（11.81）式变为

$$
\mathcal { F } \left\{ c _ { f f } ( \tau ) \right\} = | F ( \omega ) | ^ { 2 }\tag{11.83}
$$

这是维纳-辛钦（Wiener-Khintchine）定理的一种形式，它使我们能够用生成函数（gen-erating function）的自关联来定出频谱。 $c _ { f f } ( \tau )$ 的这个定义适用于函数的能量有限的情形。如果情况不是这样，必须稍作改变。这个积分通过简单的变量变换(t+τ变为t)也可重新表示为

$$
c _ { f f } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ( t ) f ^ { * } ( t - \tau ) \mathrm { d } t\tag{11.

84}
$$

山

同样，函数 f(t) 和 h(t) 的交叉关联定义为

$$
c _ { f h } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ^ { * } ( t ) h ( t + \tau ) d t\tag{11.85}
$$

---

## 第 1357 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( - X ) = c _ { f f } ( X )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ^ { * } ( x - X ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ( x + X ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ^ { * } ( x + X ) \mathrm { d } x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( u - X ) f ( u ) \mathrm { d } u
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \left\{ \begin{array} { l l } { 0 } & { x < 0 } \\
 { 1 - x } & { 0 < x < 1 } \\
 { 0 } & { x > 1 } \end{array} \right.
$$

例题 11.3

若 $f ( x )$ 是空域中的实值函数，证明 $c _ { f f } ( X )$ 是一个偶函数。

解自关联函数将是一个偶函数，若 $c _ { f f } ( X )$ 等于 $c _ { f f } ( - X )$ 。于是，由（11.84）式给出的$c _ { f f } ( X )$ 出发，

$$
c _ { f f } ( X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ^ { * } ( x - X ) \mathrm { d } x
$$

并写出

$$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ^ { * } ( x + X ) \mathrm { d } x
$$

但f(x)为实数，因此

$$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( x ) f ( x + X ) \mathrm { d } x
$$

现在令 $u = x + X$ ，因此 $x = u - X$ $\mathrm { d } \mathrm { x } = \mathrm { d } \mathrm { u }$ 。

于是

$$
c _ { f f } ( - X ) = \int _ { - \infty } ^ { \infty } f ( u - X ) f ( u ) \mathrm { d } u
$$

由于u只是一个哑变量，

$$
c _ { f f } ( - X ) = c _ { f f } ( X )
$$

关联分析实质上是一种比较两个信号的手段，用来定出它们之间的相似程度。在自关联中，原来的函数在时间中移动一个τ，生成移动后的函数和未移动的函数的乘积，然后通过积分手段求这个乘积曲线下的面积（对应于重叠程度）。做这件事的一个原因是要在随机噪声背景下提取一个信号。注意，一个周期函数的自关联自身也是周期函数。

要看清上述过程每一步，对一个简单函数求自关联，比如图11.51中的 $A \sin ( \omega t + \varepsilon )$ 在这个图的每一部分，函数都移动一个值τ，生成乘积 $f ( t ) \cdot f ( t + \tau )$ ，然后计算这个乘积函数下的面积，并在图11.51e中画出。注意，对不同的ε值这个过程并无不同。

51e中画出。注意，对不同的ε值这个过程并无不同。最终结果为$\begin{array} { r } { c _ { f f } ( \tau ) = \frac { 1 } { 2 } A ^ { 2 } \cos \omega \tau } \end{array}$ ，随着τ经过 $2 \pi$ ，这个函数经历一个周期，因此它和 $f ( t )$ 的频率相同。于是，如果有一个生成自关联的过程，就能从这个过程重新构建出原来的振幅A和角频率 $\omega$

例题 11.4

求实函数 f(x)

$$
f ( x ) = \left\{ \begin{array} { l l } { 0 } & { x < 0 } \\
 { 1 - x } & { 0 < x < 1 } \\
 { 0 } & { x > 1 } \end{array} \right.
$$

的自关联函数 $c _ { f f } ( x )$ 。函数 $f ( x )$ 是一个锯齿。调节 $c _ { f f } ( x )$ 使它关于 $x = 0$ 对称，在$x = 0$ 其值等于1.0。

解令u为哑变量。用（11.85）式

---

## 第 1358 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = \int _ { - \infty } ^ { \infty } f ^ { * } ( u ) f ( u + x ) \mathrm { d } u = \int _ { 0 } ^ { 1 - x } ( 1 - u ) ( 1 - u - x ) \mathrm { d } u
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = \frac { 1 } { 3 } - \frac { x } { 2 } + \frac { x ^ { 3 } } { 6 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 在其他一切地方， $| x | > 1$ ，它等于0。 (b)

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = \int _ { 0 } ^ { 1 - x } [ ( 1 - x ) - u ( 2 - x ) + u ^ { 2 } ] \mathrm { d } u
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = ( 1 - x ) ^ { 2 } \left[ 1 - \frac { ( 2 - x ) } { 2 } + \frac { ( 1 - x ) } { 3 } \right]
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = \frac { 1 } { 3 } - \frac { | x | } { 2 } + \frac { | x ^ { 3 } | } { 6 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = ( 1 - x ) ^ { 2 } ( 1 / 3 + x / 6 )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = 1 - \frac { 3 } { 2 } \vert x \vert + \frac { 1 } { 2 } \vert x ^ { 3 } \vert
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
( 1 - u ) ( 1 - u - x ) = 1 - u - x - u + u ^ { 2 } + u x
$$

[图像描述] part08_5c485fb69ff7340463c8bba16058a780554b4fc97f0d0885fbe150712317dd18.jpg

该图为正弦函数示意图，标记为“a)”，函数表达式为 f(t) = A sin ωt。图中横轴为时间 t，纵轴为函数值，最大值为 A，最小值为 -A，零点在原点。曲线呈周期性振荡，波峰波谷对称分布，直观展示正弦波的振幅、周期与相位特征。此图用于教学，阐释简谐振动或交流电等物理量随时间作正弦变化的规律，是理解波动、信号处理等技术的基础模型。

$$
c _ { f f } ( x ) = \int _ { - \infty } ^ { \infty } f ^ { * } ( u ) f ( u + x ) \mathrm { d } u = \int _ { 0 } ^ { 1 - x } ( 1 - u ) ( 1 - u - x ) \mathrm { d } u
$$

其中 $f ^ { * } ( u ) = f ( u ) = 1 - u$ 及 $f ( u + x ) = 1 - ( u + x )$

这个式子，不论看起来多么吓人，给出了自关联函数作为x的函数。

$$
( 1 - u ) ( 1 - u - x ) = 1 - u - x - u + u ^ { 2 } + u x
$$

及

$$
c _ { f f } ( x ) = \int _ { 0 } ^ { 1 - x } [ ( 1 - x ) - u ( 2 - x ) + u ^ { 2 } ] \mathrm { d } u
$$

因此

$$
c _ { f f } ( x ) = ( 1 - x ) ^ { 2 } \left[ 1 - \frac { ( 2 - x ) } { 2 } + \frac { ( 1 - x ) } { 3 } \right]
$$

及

$$
c _ { f f } ( x ) = ( 1 - x ) ^ { 2 } ( 1 / 3 + x / 6 )
$$

由此得出

$$
c _ { f f } ( x ) = \frac { 1 } { 3 } - \frac { x } { 2 } + \frac { x ^ { 3 } } { 6 }
$$

为了使它关于 $x = 0$ 对称，把它写为

$$
c _ { f f } ( x ) = \frac { 1 } { 3 } - \frac { | x | } { 2 } + \frac { | x ^ { 3 } | } { 6 }
$$

在 $\mathrm { x } { = } 0$ 时，它的值是 $1 / 3$ ，因此将它乘以3以归一化。

在区域 $- 1 { < } \mathbf { x } { < } { + } 1$ 中，

$$
c _ { f f } ( x ) = 1 - \frac { 3 } { 2 } \vert x \vert + \frac { 1 } { 2 } \vert x ^ { 3 } \vert
$$

在其他一切地方， $| x | > 1$ ，它等于0。



(b)

---

## 第 1359 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1358 光学（第五版）

[图像描述] part08_f26d63fd2efb5cd8486826341d7d9626390d6a95127898a5bf904f7f078967a4.jpg

该图包含四个子图，均为函数 f(t) 的波形图或其自相关函数图。子图 (b)、(c)、(d) 均显示周期性振荡，振幅为 A，起始于 t=0。子图 (d) 为自相关函数 c_{ff}(0) 的图，其纵轴为 A²，横轴为时间，波形峰值为 A²，谷值为 0，且有一条虚线标注 A²/2。图 (d) 表明自相关函数在 τ=0 时达到最大值，体现了信号与其自身在时间延迟为零时的相关性最强，是自相关分析的基础。该图用于说明信号处理中自相关函数的物理意义。

光学（第五版）





     1359

---

## 第 1360 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1359 光学（第五版）

[图像描述] part08_7bbf6995f62d51cfdeb04841a57ac79e64dc2f2cea23a89b6688710ef91d077f.jpg

该图为四幅折线图，展示函数 f(t) 及其傅里叶级数截断项 c_ff(τ) 随时间 τ 的变化。上两图显示 f(t+π/2) 和 f(t+π) 的波形，横轴标 τ=π/2、τ=π，纵轴标 A。下两图显示截断项 c_ff(π/2) 和 c_ff(π) 的波形，其中 c_ff(π) 的纵轴标有 -A²/2。图示说明傅里叶级数截断后，高频分量被保留，但会产生吉布斯现象，即在不连续点附近出现振荡，且截断误差随 τ 增大而增大，最终导致能量损失。此图用于教学傅里叶分析中截断误差与吉布斯现象。

光学（第五版）





(d)





                                     1360

---

## 第 1361 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1360 光学（第五版）

[图像描述] part08_980dbb76bd5e3506810ed0fef44f87204170e9fdba214141f06ea9e79b3f4985.jpg

该图为三幅并列的正弦波示意图，用于说明周期性函数的相位平移。上图是原函数 f(t)，振幅为 A。中图是 f(t + 3π/2)，表示原函数向左平移 τ=3π/2，其零点与原函数错开。下图是 f(t) 与 f(t + 3π/2) 的叠加图，标注为 c_ff(3π/2)，展示了相位差导致的波形叠加效果。该图教学意义在于直观解释周期函数的相位平移概念及其叠加结果，常用于信号处理或波动光学中。

光学（第五版）





     1361

---

## 第 1362 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f h } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ( t ) h ( t + \tau ) \mathrm { d } t\tag{11.86}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 它显然同 f(t) 和 $h ( t )$ 的卷积的表示式相似。（11.86）式用符号可写为 $c _ { f h } ( \tau ) = f ( t ) { \star h } ( t )$ 。若 $f ( t )$ 和 $h ( t )$ 中有一个是偶函数，那么 $f ( t ) * h ( t ) = f ( t ) \star h ( t )$ ，下面马上就会看到例子。我们还记得，卷积是把函数中的一个翻转过来，然后将乘积面积（乘积曲线下的面积）加起来（图11.31）。与之相反，关联则是不翻转函数而把交叠部分相加，因此，若函数是偶函数，即 $f ( t ) = f ( - t )$ ，那么翻转（或沿对称轴折过来）后它不改变，因而两个被积函数全同。

[Source visual] 光学（第五版）重排版.pdf: 图11.51 正弦函数的自关联函数
Context: 1361 假定函数为实值，可以把 $c _ { f h } ( \tau )$ 改写为

[图像描述] part08_e1e22e2824419a0279e16404d76e13c3ddf95018ddc085d5d3ae2b9e25d5b0d9.jpg

该图为傅里叶变换示意图。左图为矩形函数 f(x)，右图为对应的傅里叶变换 F(k)，呈尖锐的钟形（类似 sinc 函数的包络）。图中箭头表示变换关系。横轴分别为自变量 x 和频率变量 k，纵轴分别为 f(x) 和 F(k)。此图直观展示：时域的有限宽矩形脉冲，其频域表现为无限宽、以零为中心的尖锐主瓣与衰减边瓣，体现“时域越窄，频域越宽”的傅里叶变换基本性质，常用于信号处理与物理教学中说明频谱特性。

为了能得到这个结果，两个函数中必须有一个是偶函数，因为 $f ( t ) { * } h ( t ) = h ( t ) { * } f ( t )$ 。因此一个方脉冲的自关联等于此脉冲和它自身的卷积，它给出一个如图11.34所示的三角形信号。从（11.83）式和图11.40也得到相同的结论。方脉冲的变换式是一个sinc函数，因此功率谱

图11.51 正弦函数的自关联函数

假定函数为实值，可以把 $c _ { f h } ( \tau )$ 改写为

$$
c _ { f h } ( \tau ) = \int _ { - \infty } ^ { + \infty } f ( t ) h ( t + \tau ) \mathrm { d } t\tag{11.86}
$$

它显然同 f(t) 和 $h ( t )$ 的卷积的表示式相似。（11.86）式用符号可写为 $c _ { f h } ( \tau ) = f ( t ) { \star h } ( t )$ 。若 $f ( t )$ 和 $h ( t )$ 中有一个是偶函数，那么 $f ( t ) * h ( t ) = f ( t ) \star h ( t )$ ，下面马上就会看到例子。我们还记得，卷积是把函数中的一个翻转过来，然后将乘积面积（乘积曲线下的面积）加起来（图11.31）。与之相反，关联则是不翻转函数而把交叠部分相加，因此，若函数是偶函数，即 $f ( t ) = f ( - t )$ ，那么翻转（或沿对称轴折过来）后它不改变，因而两个被积函数全同。

为了能得到这个结果，两个函数中必须有一个是偶函数，因为 $f ( t ) { * } h ( t ) = h ( t ) { * } f ( t )$ 。因此一个方脉冲的自关联等于此脉冲和它自身的卷积，它给出一个如图11.34所示的三角形信号。从（11.83）式和图11.40也得到相同的结论。方脉冲的变换式是一个sinc函数，因此功率谱的变化与 $\mathrm { s i n c } ^ { 2 } u$ 成正比。 $| F ( \omega ) | ^ { 2 }$ 的逆变换式即 $\mathcal { F } ^ { - 1 } \{ \mathrm { s i n c } ^ { 2 } u \}$ 就是 $c _ { f f } ( \tau )$ ，我们已经看到，它也是一个三角状脉冲（图11.52）。

---

## 第 1363 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.52 方脉冲 f(x) 的傅里叶变换式的平方 $( \mathbb { H } \mathbb { J } | F ( k ) | ^ { 2 }$ ）等于f(x)的自关联函数的傅里叶变换例题 11.5
Context: 1362 图11.53中是一个二维信号和它的自关联函数。三个亮圆是一张不透明屏上被均匀照明的圆孔。说明如何才能得出它的自关联函数。讨论它的突出特征，将它与前面图11.38中所示的卷积作比较。

图 11.52 方脉冲 f(x) 的傅里叶变换式的平方 $( \mathbb { H } \mathbb { J } | F ( k ) | ^ { 2 }$ ）等于f(x)的自关联函数的傅里叶变换例题 11.5

图11.53中是一个二维信号和它的自关联函数。三个亮圆是一张不透明屏上被均匀照明的圆孔。说明如何才能得出它的自关联函数。讨论它的突出特征，将它与前面图11.38中所示的卷积作比较。

解像前面分析图11.38时做的那样，想象你用一片清晰的塑料盖住三个小孔。画三个完全一样的点，每个孔上一个。通过L形的三个孔画x和y轴，原点在角顶的孔上。在塑料片上做同样的事。

我们要的是自关联函数，因此没有镜面反射问题(没有像的左右反转)，塑料片只是滑动。

我们要的是自关联函数，因此没有镜面反射问题(没有像的左右反转)，塑料片只是滑动。在纸上如前画坐标架，然后把塑料片按它原来的取向盖在纸上，使它最上面的点落在x轴上并处于L形三孔之左。现在将塑料函数片向右滑动，直到它的最上一点与L角上的洞叠合。在相应的位置上(即在y轴上，比自关联函数图上的原点低一分度处)，记下一个圆斑，其中心辐照度峰值为1.0。这是图11.53b中最底下一行的起始。将塑料函数片向右再滑动一个分度，出现了另一对点。于是，在自关联函数图底行（1.0，1.0）处再记录另一个辐照度峰值1.0的圆斑。

---

## 第 1364 页

[Source visual] 光学（第五版）重排版.pdf: f(x y)
Context: 1363

[Source visual] 光学（第五版）重排版.pdf: (a) (b) 图 11.53 一个二维函数 f(x, y) 和它的自关联函数。比较图 11.38
Context: 光学（第五版）

f(x y)

(a)
(b) 图 11.53 一个二维函数 f(x, y) 和它的自关联函数。比较图 11.38

---

## 第 1365 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
C _ { f h } ( \tau ) \equiv \operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } f ( t ) h ( t + \tau ) \mathrm { d } t\tag{11.87}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ C _ { f f } ( \tau ) \} = A ^ { 2 } 2 \pi \delta ( \omega )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } | f ( t ) | ^ { 2 } \mathrm { d } t
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
C _ { f f } ( \tau ) \equiv \operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } ( A ) ( A ) \mathrm { d } t = A ^ { 2 }
$$

继续这样做，将塑料函数片放在L形三孔的左边，将它在坐标架上上升一个分度，从而让二者的x轴重叠，再让它向右滑动。又有一对点出现，因此在自关联函数图的第二行左端的起始位置有一个最大辐照度为1.0的圆斑。下一步将塑料片向右再移一个分度；这时全部三个孔都重叠，产生一个光斑，位于自关联函数第二行的正中，最大辐照度为3.0。这是自关联函数的峰值，当两个函数完全匹配时发生。将塑料片函数向右再移一个分度得出一个1.0的辐照度，出现在自关联函数图中间一行（1.0，3.0，1.0）的右端。

将塑料片函数再上移一个分度在自关联函数图的第三行即最后一行上产生两个相继的1.0辐照度的圆斑（1.0，1.0）。以这种方式，L形点函数在完全相同的L形孔上扫开，生成一个二维的自关联函数。这里没有镜面反射，这个结果与图11.

这里没有镜面反射，这个结果与图11.38b的自卷积是非常不同的。

一个函数在从 $- \infty$ 到 $+ \infty$ 的积分区间上有无穷大的能量「（11.76）式]，但是仍然具有有限的平均功率

$$
\operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } | f ( t ) | ^ { 2 } \mathrm { d } t
$$

这显然是可能的。因此要定义一个除以积分区间的关联函数：

$$
C _ { f h } ( \tau ) \equiv \operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } f ( t ) h ( t + \tau ) \mathrm { d } t\tag{11.

87}
$$

例如，若 $f ( t ) = A$ (即一个常数)，它的自关联函数就是

$$
C _ { f f } ( \tau ) \equiv \operatorname* { l i m } _ { T  \infty } \frac { 1 } { 2 T } \int _ { - T } ^ { + T } ( A ) ( A ) \mathrm { d } t = A ^ { 2 }
$$

而功率谱（它是自关联函数的傅里叶变换）就变为

$$
{ \mathcal { F } } \{ C _ { f f } ( \tau ) \} = A ^ { 2 } 2 \pi \delta ( \omega )
$$

即在原点 $\left( \omega = 0 \right)$ 的单个脉冲，有时把它叫做直流项。注意，可以将 $C _ { f h } ( \tau )$ 看作两个函数乘积的时间平均，其中的一个函数平移了一个时间间隔τ。在下一章将出现 $\left. f ^ { \ast } ( t ) h ( t + \tau ) \right.$ 形式的表示式，它们是联系两个电场的相干函数。它们对分析噪声问题（例如底片的颗粒噪声）也有用。

它们对分析噪声问题（例如底片的颗粒噪声）也有用。

显然能够从一个函数的傅里叶变换式重建这个函数，但是一旦将变换式像（11.83）式中那样进行平方，就会失去有关频谱分量的正负号的信息，即它们的相对相位。同样，一个函数的自关联不包含相位信息，并且不是唯一的。为了更清楚地看出这一点，设想有多个简谐函数，其振幅和频率各不相同。改变它们的相对相位，合成的函数就会改变，其变换式亦然，但是无论如何在任何频率上的能量大小必须是常数。于是，不管合成后的波形是什么形式，其自关联函数是不变的。下面留下来作为一个习题，请读者用解析方法证明，若 $f ( t ) = A \sin ( \omega t + \epsilon )$ ，则有 $C _ { f f } ( \tau ) = ( A ^ { 2 } / 2 ) \cos \omega \tau$ ，这证实了相位信息已经丢失。

图11.54表示对两个二维空间函数进行关联处理的一种光学方法。

图11.54表示对两个二维空间函数进行关联处理的一种光学方法。每个信号各用一张照像透明片 $T _ { 1 }$ 和 $T _ { 2 }$ 上辐照度透射率的逐点变化代表。对于比较简单的信号（如方脉冲)，可以用具有合适的孔径的不透明屏代替透明相片。像的任何一点P上的辐照度由一束穿过两张透明片的平行光聚焦而得。P的坐标 $( \theta f , \varphi f )$ 由光束的取向（即角度θ和 $\varphi$ ）确定。如果两张透明片全同，那么通过第一张透明片上任何一点 $( x , y )$ [其透射率为 $g ( x , y ) ]$ 的一条光线将通过第二张透明片上对应的一点 $( x + X , y + Y )$ [透射率为 $g ( x + X , y + Y ) ]$ 。坐标的移动由 $X = \ell \theta$ 和 $Y = \ell \phi$ 给出，其中l是两张透明片的间距。因此P点的辐照度正比于 $g ( x , y )$ 的自关联，即

---

## 第 1366 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( X , Y ) = \iint _ { - \infty } ^ { + \infty } g ( x , y ) g ( x + X , y + Z ) \mathrm { d } x \mathrm { d } y\tag{11.88}
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.54两个函数的光学关联
Context: 在往下讲之前，确定我们确实很好地理解了用关联函数完成的运算的物理意义。因此，假定有一个无规的似噪声信号（例如空间一点上的涨落的辐照度或一个时变的电压或电场），如图 11.55a 中所示。 $f ( t )$ 的自关联实际上是将函数与它在另外某一时刻的值作比较。例如，取$\tau = 0$ ，积分运算是追踪信号随时间的变化，对f(t)和 $f ( t + \tau )$ 的乘积求和并求平均，这时这个乘积简单就是 $f ^ { 2 } ( t )$ 。由于在每一t值 $f ^ { 2 } ( t )$ 都为正， $C _ { f f } ( 0 )$ 将是一个相当大的数。

由于在每一t值 $f ^ { 2 } ( t )$ 都为正， $C _ { f f } ( 0 )$ 将是一个相当大的数。另一方面，将噪声同它自身移动一段时间 $+ \tau _ { 1 }$ 后之值相比较时， $C _ { f f } ( \tau _ { 1 } )$ 将会减小一些。因为总会有某些时刻 $f ( t ) f ( t + \tau _ { 1 } )$ 是正的，而在另一些时刻则是负的，因此积分之值会下降（图11.55b）。换言之，把信号相对于自身平移，就减小了以前 $( \tau = 0 )$ 在任何时刻都有的逐点相似。随着

$$
c _ { f f } ( X , Y ) = \iint _ { - \infty } ^ { + \infty } g ( x , y ) g ( x + X , y + Z ) \mathrm { d } x \mathrm { d } y\tag{11.88}
$$

整个通量密度图样叫做关联图。若两张透明片不同，像当然就代表两个函数的交叉关联。同样，若一张透明片相对于另一张旋转 $1 8 0 ^ { \circ }$ ，就能得到卷积（见图11.39）。

广泛的均匀光源

在往下讲之前，确定我们确实很好地理解了用关联函数完成的运算的物理意义。因此，假定有一个无规的似噪声信号（例如空间一点上的涨落的辐照度或一个时变的电压或电场），如图 11.55a 中所示。 $f ( t )$ 的自关联实际上是将函数与它在另外某一时刻的值作比较。例如，取$\tau = 0$ ，积分运算是追踪信号随时间的变化，对f(t)和

图11.

例如，取$\tau = 0$ ，积分运算是追踪信号随时间的变化，对f(t)和

图11.54两个函数的光学关联

$f ( t + \tau )$ 的乘积求和并求平均，这时这个乘积简单就是 $f ^ { 2 } ( t )$ 。由于在每一t值 $f ^ { 2 } ( t )$ 都为正， $C _ { f f } ( 0 )$ 将是一个相当大的数。另一方面，将噪声同它自身移动一段时间 $+ \tau _ { 1 }$ 后之值相比较时， $C _ { f f } ( \tau _ { 1 } )$ 将会减小一些。因为总会有某些时刻 $f ( t ) f ( t + \tau _ { 1 } )$ 是正的，而在另一些时刻则是负的，因此积分之值会下降（图11.55b）。换言之，把信号相对于自身平移，就减小了以前 $( \tau = 0 )$ 在任何时刻都有的逐点相似。随着这个移动量τ增大，曾经有过的一点点小关联很快就消失了，如图11.55c中所示。

随着这个移动量τ增大，曾经有过的一点点小关联很快就消失了，如图11.55c中所示。从自关联和功率谱构成傅里叶变换对偶（(11.83)式）这一事实出发，可以假定，噪声的频带愈宽，则其自关联函数愈窄。因此对于宽带噪声，即使很小一点移动也会显著减小 $f ( t )$ 和 $f ( t + \tau )$ 之间的任何相似。而且，若信号包含一群无规分布的方脉冲，可以直观看出，前面所说的相似在一段同脉冲宽度大致相当的时间里都保

---

## 第 1367 页

[Source visual] 光学（第五版）重排版.pdf: (b)
Context: 时间）越宽，关联随τ增大的减小就越慢。但是这就等于说，减小信号的带宽使 $C _ { f f } ( \tau )$ 变宽。所有这些都与前面的观察一致，即自关联中丢失了一切相位信息，这种信息在这里就相当于无规脉冲在时间中的位置。显然， $C _ { f f } ( \tau )$ 不应受脉冲沿着t的位置的影响。 光学（第五版）

持着。脉冲的宽度（持续

(a)

时间）越宽，关联随τ增大的减小就越慢。但是这就等于说，减小信号的带宽使 $C _ { f f } ( \tau )$ 变宽。所有这些都与前面的观察一致，即自关联中丢失了一切相位信息，这种信息在这里就相当于无规脉冲在时间中的位置。显然， $C _ { f f } ( \tau )$ 不应受脉冲沿着t的位置的影响。

(b)

---

## 第 1368 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.55 信号 f(t) 及其自关联
Context: 1367 非常相似，交叉关联作为相对时间移动τ 的函数，是两个不同波形 f(t) 和 h(t) 之间相似的量度。和自关联不同，现在 $\tau = 0$ 并无任何特别之处。我们仍然在每个τ值对乘积$f ( t ) h ( t + \tau )$ 求平均，通过（11.87）式得出 $C _ { f h } ( \tau )$ 。对于图11.56中所示的函数， $C _ { f h } ( \tau )$ 在$\tau = \tau _ { 1 }$ 处应当有一个正峰。

[Source visual] 光学（第五版）重排版.pdf: 图 11.56 f(t) 和 h(t) 的交叉关联
Context: 非常相似，交叉关联作为相对时间移动τ 的函数，是两个不同波形 f(t) 和 h(t) 之间相似的量度。和自关联不同，现在 $\tau = 0$ 并无任何特别之处。我们仍然在每个τ值对乘积$f ( t ) h ( t + \tau )$ 求平均，通过（11.87）式得出 $C _ { f h } ( \tau )$ 。对于图11.56中所示的函数， $C _ { f h } ( \tau )$ 在$\tau = \tau _ { 1 }$ 处应当有一个正峰。 从20世纪60年代以来，为发展能够迅速分析图像数据的光学处理器付出了巨大的努力。

从20世纪60年代以来，为发展能够迅速分析图像数据的光学处理器付出了巨大的努力。它的潜在应用范围从比较指纹到扫描文件找出某个词或短语；从屏蔽空中侦察图像到生成导弹的地形制导系统。依靠使用关联技术来实现的这种光学图像识别的一个例子示于图11.57中。照片a中所示的输入信号 $f ( x , y )$ 是某一地区的宽幅图，要在其中搜索一组特别的结构（照片b)，把这组特别结构孤立出来作为参考信号 $h ( x , y )$ 。当然，这样小的架构是很容易用眼睛直接扫描的，因此为了让事情更现实，想象输入是几百尺长的侦察照片。用光学方法对这两个

图 11.55 信号 f(t) 及其自关联

非常相似，交叉关联作为相对时间移动τ 的函数，是两个不同波形 f(t) 和 h(t) 之间相似的量度。和自关联不同，现在 $\tau = 0$ 并无任何特别之处。我们仍然在每个τ值对乘积$f ( t ) h ( t + \tau )$ 求平均，通过（11.87）式得出 $C _ { f h } ( \tau )$ 。对于图11.56中所示的函数， $C _ { f h } ( \tau )$ 在$\tau = \tau _ { 1 }$ 处应当有一个正峰。

图 11.56 f(t) 和 h(t) 的交叉关联

从20世纪60年代以来，为发展能够迅速分析图像数据的光学处理器付出了巨大的努力。它的潜在应用范围从比较指纹到扫描文件找出某个词或短语；从屏蔽空中侦察图像到生成导弹的地形制导系统。依靠使用关联技术来实现的这种光学图像识别的一个例子示于图11.57中。照片a中所示的输入信号 $f ( x ,

57中。照片a中所示的输入信号 $f ( x , y )$ 是某一地区的宽幅图，要在其中搜索一组特别的结构（照片b)，把这组特别结构孤立出来作为参考信号 $h ( x , y )$ 。当然，这样小的架构是很容易用眼睛直接扫描的，因此为了让事情更现实，想象输入是几百尺长的侦察照片。用光学方法对这两个信号进行关联的结果示于照片c中，在照片c中从关联峰立即看到，想要的那组结构

---

## 第 1369 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 的确在输入图景中存在，它的位置由峰标出。

[Source visual] 光学（第五版）重排版.pdf: (a) (c)
Context: 光学（第五版）

[图像描述] part08_34cb8282a25f6bfc8df090ffa237e5616ba64dcd133edcde8ee0a30bfccc102b.jpg

该图为灰度显微图像，无可见文字、公式、坐标轴或图例。图中呈现密集、不规则的亮暗区域，似为材料微观结构（如金属晶粒、夹杂物或缺陷），但图像分辨率低、噪点严重，无法辨识具体细节。其类型为显微结构示意图，主要构成是随机分布的块状/条状区域。因缺乏标注和可量化的数据，无法分析关键趋势或技术含义。教学或技术价值有限，仅作形态观察参考。

的确在输入图景中存在，它的位置由峰标出。



(a)
(c)

---

## 第 1370 页

[Source visual] 光学（第五版）重排版.pdf: (b）图11.57光学图像识别的一个例子。（a）输入信号，（b）参考数据，（c）关联图
Context: 1369 11.3.6 传递函数

(b）图11.57光学图像识别的一个例子。（a）输入信号，（b）参考数据，（c）关联图

11.3.6 传递函数

概念介绍

直到今日，确定光学元件或光学系统的品质的传统方法仍是评价它的分辨极限。分辨率越高，就认为系统越好。按照这种方法的精神，人们可用一个分辨靶来检验一光学系统，分辨靶由例如一系列黑白相间的平行长条组成。我们曾看到，一个物点成像为一个光斑，由点扩展函数 ${ \mathfrak { S } } ( Y , Z )$ 描述，如图11.28中所示。在非相于光照明下，这些基元通量密度图样相互交叠，线性相加，生成最后的像。点扩展函数的一维对应物是线扩展函数G(Z)，它对应于宽度为无穷小的一个（几何）线光源的像上的通量密度分布（图11.58）。由于即使一个理想完善的光学系统也受到衍射效应的限制，分辨靶（图11.59）的像将会有些模糊（见图11.30）。

59）的像将会有些模糊（见图11.30）。于是，随着靶上长条的宽度变得越来越窄，最后将达到一个限度，这时细线结构[类似于龙基刻线（Ronchiruling）1将不再可以分辨—这就是系统的分辨极限。我们可以把它看成是空间频率的截止，而每一亮条和暗条对偶构成物上的一个周期（它通常的量度方法是每毫米的线对数目）。强调这个方法缺点的一个明显类比，是直接根据上截止频率来评价一个高保真度声学系统的品质。这个方法的局限性，在引进诸如氧化铅光导摄像管、正摄像管和光导摄像管之类的探测器后变得很明显。这些摄像管具有比较粗的扫描光栅，它将透镜-摄像管系统的分辨极限定在相当低的空间频率上。因此，设计这类探测器前面的光学系统，合理的做法看来应该是，让它在这个有限的频率范围内提供最大的反衬度。

选择一个匹配的透镜系统，只考虑它本身有很高的分辨极限，显然是不必要的，也许如我们将看到的那样，甚至是有害的。显然，要是有适用于整个工作频率范围的某个优值因数，那将会更有用。

我们已将物表示为点光源的集合，每个物点都被光学系统成像为一个点扩展函数，这一份光然后卷积变成像。现在从一个不同的、虽然有关系的角度来分析像的问题。考虑物是一个输入光波的源，这个输入光波自身由平面波组成。向特定方向的传播通过(11.64)和(11.65)两式对应于空间频率特定的值。在光学系统将光从物传到像时，它如何改变每个平面波的振幅和相位？

---

## 第 1371 页

[Source visual] 光学（第五版）重排版.pdf: 图 11.58 线扩展函数
Context: 1370 $$
i ^ { \mathrm { E } } \big | \sharp \big | \big | \big | \big | \big | \big | \big | \big | \big | \mathrm { i n } \big | \big | \mathrm { m a x } - I _ { \mathrm { m i n } }\tag{11.89}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
i ^ { \mathrm { E } } \big | \sharp \big | \big | \big | \big | \big | \big | \big | \big | \big | \mathrm { i n } \big | \big | \mathrm { m a x } - I _ { \mathrm { m i n } }\tag{11.89}
$$

图 11.58 线扩展函数

$$
i ^ { \mathrm { E } } \big | \sharp \big | \big | \big | \big | \big | \big | \big | \big | \big | \mathrm { i n } \big | \big | \mathrm { m a x } - I _ { \mathrm { m i n } }\tag{11.89}
$$

作为一个简单例子，设输入为余弦函数形状的辐照度分布，它是一张受到非相于照明的透明片产生的（图11.60）。这里的输出也是一个余弦函数，不过有一些改变。调制度对应于函数相对于其平均值变化的大小除以这个平均值，它是函数的涨落从其直流背景分辨出来的难易程度的一个测度。输入的调制度是极大值1.0，但是输出调制度只有0.17。这只是我们假想的

---

## 第 1372 页

[Source visual] 光学（第五版）重排版.pdf: 图11.60一个系统输入和输出的辐照度
Context: 系统对实质上一个输入空间频率的反应—若是知道它在一切空间频率上的反应那该有多好。此外，这里的输入调制度是1.0，很容易与输出比较。一般情况下它将不是1.0，因此定义像调制度与物调制度在一切空间频率下之比为调制传递函数（Modulation Transfer Func-tion)，简写为 MTF。 图11.61是两个假设的透镜的MTF曲线的图。二者都从零频率（直流）值1.0出发，二者各自在某个空间频率上与横坐标轴相交，在这个截止频率上，系统已不再能分辨数据。若新世的左五页

[Source visual] 光学（第五版）重排版.pdf: 图 11.59 条形靶分辨率图
Context: 1371 系统对实质上一个输入空间频率的反应—若是知道它在一切空间频率上的反应那该有多好。此外，这里的输入调制度是1.0，很容易与输出比较。一般情况下它将不是1.0，因此定义像调制度与物调制度在一切空间频率下之比为调制传递函数（Modulation Transfer Func-tion)，简写为 MTF。

图 11.59 条形靶分辨率图

系统对实质上一个输入空间频率的反应—若是知道它在一切空间频率上的反应那该有多好。此外，这里的输入调制度是1.0，很容易与输出比较。一般情况下它将不是1.0，因此定义像调制度与物调制度在一切空间频率下之比为调制传递函数（Modulation Transfer Func-tion)，简写为 MTF。

图11.60一个系统输入和输出的辐照度

图11.61是两个假设的透镜的MTF曲线的图。二者都从零频率（直流）值1.0出发，二者各自在某个空间频率上与横坐标轴相交，在这个截止频率上，系统已不再能分辨数据。若新世的左五页

它们都是衍射置限透镜，这个截止频率只与衍射有关，因而只与孔径的大小有关。尽管透镜1有更高的分辨极限，但是如果同特定的探测器耦合，透镜2肯定会提供更好的工作性能。

应当指出，方条靶提供的输入信号是一系列方脉冲，像的反衬度实际上是它的傅里叶分量产生的反衬度变化的叠加。的确，下面内容中的关键点之一就是：光学元件起着线性算符的功能，将一个正弦输入变换成一

---

## 第 1373 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 个无畸变的正弦输出。尽管如此，输入和输出辐照度分布一般不会等同。例如，系统的放大率会影响输出的空间频率（以后放大率都取为1）。衍射和像差减小正弦曲线的振幅（反衬度）。最后，非对称像差（例如彗差）和光学元件的偏心使输出正弦曲线位置发生移动，它相当于引进一个相移。后面这一点在图11.13中已经考虑过，用图11.62可以更好地理解。 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: 探测器的截止空间频率（线对/mm） 图11.61 两个透镜的调制度与空间频率的关系
Context: 个无畸变的正弦输出。尽管如此，输入和输出辐照度分布一般不会等同。例如，系统的放大率会影响输出的空间频率（以后放大率都取为1）。衍射和像差减小正弦曲线的振幅（反衬度）。最后，非对称像差（例如彗差）和光学元件的偏心使输出正弦曲线位置发生移动，它相当于引进一个相移。后面这一点在图11.13中已经考虑过，用图11.62可以更好地理解。

[图像描述] part08_8128bd6fea336cd0f40b401aeac5a3e0d800915923840a2436e8fe448b6db23d.jpg

该图为示意图，纵轴为“辐照度”，横轴为“Z, z”。图中两条曲线（“物”与“理想化的像”）均为正弦波形，放大倍数为1，波形完全重合。标注显示最大辐照度为 $I_{\max}$，最小为 $I_{\min}$，DC水平为 $I_{\min}$ 与 $I_{\max}$ 的平均值。该图用于教学，说明理想光学成像系统在无畸变、无噪声下，物与像的强度分布完全一致，波形振幅对称，DC水平代表图像平均亮度，强调理想成像时物像关系的精确复制。

探测器的截止空间频率（线对/mm）
图11.61 两个透镜的调制度与空间频率的关系

个无畸变的正弦输出。尽管如此，输入和输出辐照度分布一般不会等同。例如，系统的放大率会影响输出的空间频率（以后放大率都取为1）。衍射和像差减小正弦曲线的振幅（反衬度）。最后，非对称像差（例如彗差）和光学元件的偏心使输出正弦曲线位置发生移动，它相当于引进一个相移。后面这一点在图11.13中已经考虑过，用图11.62可以更好地理解。

---

## 第 1374 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1373

[Source visual] 光学（第五版）重排版.pdf: 图 11.62 简谐输入和所得的输出
Context: 若扩展函数是对称的，像的辐照度将是一条未移动的正弦曲线，但一个非对称的扩展函数显然会把输出弄得过头一些，如图11.63中所示。不论哪种情况，不管扩展函数的形式如何，若物是简谐的，像也将是简谐的。因此，若我们想象物是由其傅里叶分量构成的，那么光学系统如何把这些单个简谐分量变换成像的相应的傅里叶分量，是这个变换过程的最本质的特征。担任这一功能的函数叫做光学传递函数（Optical Transfer Function，OTF)。它是一个依赖于空间频率的复数量，它的模量是调制传递函数（Modulation Transfer Function，MTF)，而它的相位自然是相位传递函数（Phase Transfer Function，PTF)。

[图像描述] part08_63c862ef8909e97dc812e58c365be428165c843fe8fbedbf22e6a12883cf2f91.jpg

该图为一张示意图，横轴为 Z，纵轴为辐照度。图中黑色实线标注为“衍射置限像”，呈周期性振荡波形，其振幅随 Z 增大而衰减。背景有多条浅色曲线，代表不同衍射级次的分布。图示说明了衍射受限成像系统中，成像质量随传播距离 Z 的变化趋势——衍射效应导致图像在空间上扩散，其强度（辐照度）呈现振荡性衰减。该图用于教学，揭示衍射对成像分辨率与能量分布的影响，是光学成像理论中的核心概念图。

前者是从物到像的反衬度减小在频谱上的量度，后者表示相应的相对相移。相移在共轴光学系统中只在离轴处时发生，而且我们对PTF常常不如对MTF感兴趣。虽然如此，对传递函数的每种应用都必须细心研究：有这样的情况存在，其中PTF起着关键作用。实际上，MTF已经成为一种用得很广泛的方法，用来表明从透镜、磁带和底片到望远镜、大气层和眼睛（不多举了）等各种各样光学元件和系统的

图 11.62 简谐输入和所得的输出

若扩展函数是对称的，像的辐照度将是一条未移动的正弦曲线，但一个非对称的扩展函数显然会把输出弄得过头一些，如图11.63中所示。不论哪种情况，不管扩展函数的形式如何，若物是简谐的，像也将是简谐的。因此，若我们想象物是由其傅里叶分量构成的，那么光学系统如何把这些单个简谐分量变换成像的相应的傅里叶分量，是这个变换过程的最本质的特征。担任这一功能的函数叫做光学传递函数（Optical Transfer Function，OTF)。它是一个依赖于空间频率的复数量，它的模量是调制传递函数（Modulation Transfer Function，MTF)，而它的相位自然是相位传递函数（Phase Transfer Function，PTF)。前者是从物到像的反衬度减小在频谱上的量度，后者表示相应的相对相移。相移在共轴光学系统中只在离轴处时发生，而且我们对PTF常常不如对MTF感兴趣。

相移在共轴光学系统中只在离轴处时发生，而且我们对PTF常常不如对MTF感兴趣。虽然如此，对传递函数的每种应用都必须细心研究：有这样的情况存在，其中PTF起着关键作用。实际上，MTF已经成为一种用得很广泛的方法，用来表明从透镜、磁带和底片到望远镜、大气层和眼睛（不多举了）等各种各样光学元件和系统的性能。而且，它还有这样的好处：若系统中各个独立元件的MTF已知，那么总的MTF常常就是它们的乘积。这一点不适用于透镜的级联，因为一个透镜中的像差可以补偿与它级联的别的透镜的像差，因而它们相互不是独立的。于是，如果用相机拍摄在30周/毫米下调制度为0.3的一个物，相机镜头设定在30周/毫米下之MTF为0.5，用的是在30周/毫米下MTF为0.

3的一个物，相机镜头设定在30周/毫米下之MTF为0.5，用的是在30周/毫米下MTF为0.4的底片① （如柯达Tri-X底片），那么像调制度将是$0 . 3 \times 0 . 5 \times 0 . 4 = 0 . 0 6$

---

## 第 1375 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 学元件和系统的性能。而且，它还有这样的好处：若系统中各个独立元件的MTF已知，那么总的MTF常常就是它们的乘积。这一点不适用于透镜的级联，因为一个透镜中的像差可以补偿与它级联的别的透镜的像差，因而它们相互不是独立的。于是，如果用相机拍摄在30周/毫米下调制度为0.3的一个物，相机镜头设定在30周/毫米下之MTF为0.5，用的是在30周/毫米下MTF为0.4的底片① （如柯达Tri-X底片），那么像调制度将是$0 . 3 \times 0 . 5 \times 0 . 4 = 0 .

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_14d009040d76d6076ce3c03184b721f49e9535c12f4062c7ef52927bd4f0e48d.jpg

该图为一张示意图，展示了一个单峰、对称的钟形曲线，标记为 S(Z)，横轴标注“扩展函数”。曲线在中心点达到峰值，向两侧平滑衰减至零。图中无坐标轴刻度、公式或图例。该图直观表达“扩展函数”在数学或物理模型中的典型形态，常用于描述核函数、权重分布或概率密度，其对称性与单峰特性暗示在特定点（如中心）具有最大影响或概率密度，随距离衰减。教学上用于说明函数的局部作用范围与中心对称性。

[图像描述] part08_37875957e26b6d95f1b29d32fda1985f020a961fec85ae2dd7006011d755da7a.jpg

这是一张折线图，横坐标为z，纵坐标为辐照度。图中包含一条实线曲线l₀(z)，呈对称的“山峰-山谷”形态，其谷底位于z轴中点。下方有多条实线曲线，呈对称的钟形（高斯型）分布，其峰值均位于z轴中点，且随z增大而逐渐衰减。图例标注为l₀(z)。该图用于说明在特定条件下（如非线性光学或激光物理），主场分布l₀(z)与多个子模式或模式分布的叠加关系，教学上用于阐释场分布的空间调制或模式竞争现象。

3 \times 0 . 5 \times 0 . 4 = 0 . 0 6$ 图11.63非对称扩展函数下的简谐输入和输出 更正式的讨论 我们在（11.51）式中已经看到，在空间不变性和非相干光条件下，像可以表

光学（第五版）

都必须细心研究；有这样的情况存在，其中PTF 起着关键作用。实际上，MTF 已经成为一

种用得很广泛的方法，用来表明从透镜、磁带和底片到望远镜、大气层和眼睛（不多举了）等

各种各样光学元件和系统的性能。而且，它还有这样的好处：若系统中各个独立元件的MTF

已知，那么总的MTF 常常就是它们的乘积。这一点不适用于透镜的级联，因为一个透镜中

的像差可以补偿与它级联的别的透镜的像差，因而它们相互不是独立的。于是，如果用相机

拍摄在30 周/毫米下调制度为0.3 的一个物，相机镜头设定在30 周/毫米下之MTF 为0.5，
用的是在30 周/毫米下MTF 为0.4 的底片1⃝（如柯达Tri-X 底片），那么像调制度将是
0.3 × 0.5 × 0.4 = 0.06 。





                                          1375

---

## 第 1376 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Y , Z ) = I _ { 0 } ( y , z ) \circledast \mathfrak { S } ( y , z )\tag{11.90}
$$

[Source visual] 光学（第五版）重排版.pdf: 图11.63非对称扩展函数下的简谐输入和输出
Context: 1375 我们在（11.51）式中已经看到，在空间不变性和非相干光条件下，像可以表示为物辐照度和点扩展函数的卷积，即

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { T } } ( k _ { Y } , k _ { Z } ) \equiv { \mathcal { F } } \{ \mathfrak { S } ( y , z ) \}\tag{11.92}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ I _ { i } ( Y , Z ) \} = \mathcal { F } \{ I _ { 0 } ( y , z ) \} \cdot \mathcal { F } \{ \mathfrak { S } ( y , z ) \}\tag{11.91}
$$

图11.63非对称扩展函数下的简谐输入和输出

我们在（11.51）式中已经看到，在空间不变性和非相干光条件下，像可以表示为物辐照度和点扩展函数的卷积，即

$$
I _ { i } ( Y , Z ) = I _ { 0 } ( y , z ) \circledast \mathfrak { S } ( y , z )\tag{11.90}
$$

在空间频率域中相应的说法从其傅里叶变换式得到，即

$$
\mathcal { F } \{ I _ { i } ( Y , Z ) \} = \mathcal { F } \{ I _ { 0 } ( y , z ) \} \cdot \mathcal { F } \{ \mathfrak { S } ( y , z ) \}\tag{11.91}
$$

这里用了卷积定理（11.53）式。这就是说，像辐照度分布的频谱等于物辐照度分布的频谱和扩展函数的变换式的乘积（图11.64）。因此，正是乘以 $\mathcal { F } \{ \mathfrak { S } ( y , z ) \}$ 使物的频谱发生变化，将它转换为像的频谱。换言之，是 $\mathcal { F } \{ \mathfrak { S } ( y ,

换言之，是 $\mathcal { F } \{ \mathfrak { S } ( y , z ) \}$ 将物频谱转化为像频谱。这正是OTF履行的职能，我们确实将定义非归一化的OTF为

$$
{ \mathcal { T } } ( k _ { Y } , k _ { Z } ) \equiv { \mathcal { F } } \{ \mathfrak { S } ( y , z ) \}\tag{11.92}
$$

$\mathcal { T } ( k _ { Y } , k _ { Z } )$ 的模将使物频谱的各个频率分量的振幅发生变化，它的相位当然也将适当地改变物的频谱分量的相位而得出 $\mathcal { F } \{ I _ { i } ( Y , Z ) \}$ 。注意，（11.90）式右边唯一和实际的光学系统有关的量是 $\mathfrak { S } ( y , z )$ ，因此扩展函数是OTF在空域的对应物就不奇怪了。

---

## 第 1377 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1376 光学（第五版）

[图像描述] part08_6fe2bb0e51c6d5db978e1ed70184fc2571a770d3e5118f76787bbbf6acada95f.jpg

该图为一张二维折线图，横轴为 y，纵轴为 I₀(y,z)。图中曲线呈锯齿状波动，无明显单调趋势，表明在 y 方向上的 I₀(y,z) 值存在随机或噪声干扰。图左下角箭头指示 y 轴正方向。图中无坐标刻度、图例或标注文字。此图用于示意某物理量 I₀(y,z) 沿 y 方向的分布特征，常出现在光学或信号处理领域，表达该量在空间位置 y 上的非平稳、非确定性变化，教学上可用于说明测量噪声或非理想系统中的信号波动特性。

光学（第五版）





     1377

---

## 第 1378 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1377 光学（第五版）

[图像描述] part08_0311aa305e0ca906be886268674182b97fbbe35a9e5660a3ecdca5406160cb44.jpg

该图为一示意图，纵轴标注为 S(y, z)，表示某物理量（如强度或场分布）随 y、z 坐标的变化。图中显示一个中心对称的尖锐峰（高斯型或类似分布），峰值位于原点，两侧呈快速衰减的波纹状起伏。图下方有一个向下箭头，可能指示观察方向或坐标系。此图表达的教学含义是：在特定条件下（如聚焦或干涉），某物理量在空间中呈现高度集中、中心峰值显著、边缘快速衰减的分布特征，常用于说明光学聚焦、量子态局域化或信号处理中的主瓣与旁瓣现象。

光学（第五版）





     1378

---

## 第 1379 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1378

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 光学（第五版）

[图像描述] part08_1b2b826b94c6250a11ebb8b91980d618986b66b0bb03f0d79d762ffe1810b2fa.jpg

该图为折线图，纵轴为 $I_i(Y,Z)$，横轴为 $y$。图中曲线呈波动状，随 $y$ 增加先升后降，中间有两次波谷和一次波峰，表明 $I_i$ 在 $y$ 方向非单调变化。图下方箭头指示 $y$ 轴方向。此图用于教学演示，表达在特定坐标系下，某物理量 $I_i$ 沿 $y$ 轴方向的分布特性，常用于说明光强、电场强度等随空间位置变化的非均匀分布规律。

[图像描述] part08_408c89206f488c4907941d8df558b1327817ea5f8b6e122d3dbbf9623241d7b5.jpg

该图为一条折线图，横轴标注“物之频谱”，纵轴标注“Φ{I₀}”。曲线呈单峰形态，先上升后下降，整体趋势为在某一频谱区间内先增大后减小。图中未标注具体数值、刻度或图例。此图表达的教学或技术含义是：某物理量Φ{I₀}随“物之频谱”的变化关系，常用于描述光学或信号处理中，如光强或相位在不同频率下的分布特性，其峰值位置对应该物理量响应最强的频谱区域。

光学（第五版）





     1379

---

## 第 1380 页

[Source visual] 光学（第五版）重排版.pdf: 图11.64物谱与像谱之间通过OTF表示的关系，及物辐照度与像辐照度之间通过点扩展函数表示的关系——都在非相干照明下
Context: 1379 $$
I _ { 0 } ( z ) = 1 + a \cos { ( k z z + \epsilon ) }\tag{11.93}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { 0 } ( z ) = 1 + a \cos { ( k z z + \epsilon ) }\tag{11.93}
$$

图11.64物谱与像谱之间通过OTF表示的关系，及物辐照度与像辐照度之间通过点扩展函数表示的关系——都在非相干照明下

$$
I _ { 0 } ( z ) = 1 + a \cos { ( k z z + \epsilon ) }\tag{11.93}
$$

这里为简单起见，再次用一维分布。1是直流偏置值，确保辐照度不取任何无物理意义的负值。既然 $f \otimes h = h \otimes f$ ，在这里用

---

## 第 1381 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z + a \mathcal M ( k _ { Z } ) \cos [ k _ { Z } Z + \epsilon - \Phi ( k _ { Z } ) ]\tag{11.99}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \mathcal { S } ( z ) d z + a \cos \left( k _ { Z } Z + \epsilon \right) \int _ { - \infty } ^ { + \infty } \cos k _ { Z } z \mathcal { S } ( z ) d z + a \sin \left( k _ { Z } Z + \epsilon \right) \int _ { - \infty } ^ { + \infty } \sin k _ { Z } z \mathcal { S } ( z ) d z
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
| F ( k _ { Z } ) | = [ A ^ { 2 } ( k _ { Z } ) + B ^ { 2 } ( k _ { Z } ) ] ^ { 1 / 2 }\tag{11.96}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \left\{ 1 + a \cos [ k _ { Z } ( Z - z ) + \epsilon ] \right\} S ( z ) d z
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
F ( k _ { Z } ) = A ( k _ { Z } ) + i B ( k _ { Z } )\tag{[11.7]}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
{ \mathcal { F } } \left\{ f ( z ) \right\} = \left| F ( k _ { Z } ) \right| \mathrm { e } ^ { \mathrm { i } \varphi ( k _ { Z } ) } = \left| F ( k _ { Z } ) \right| \left[ \cos \varphi + i \sin \varphi \right]
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Z ) = \mathfrak { S } ( Z ) \circledast I _ { 0 } ( z )
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \mathcal { S } ( z ) d z + \mathcal { F } _ { c } \left\{ \mathcal { S } ( z ) \right\} a \cos \left( k _ { Z } Z + \epsilon \right) + \mathcal { F } _ { s } \left\{ \mathcal { S } ( z ) \right\} a \sin \left( k _ { Z } Z + \epsilon \right)\tag{11.94}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\varphi ( k ) = \arctan \frac { B ( k _ { Z } ) } { A ( k _ { Z } ) }\tag{11.97}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \{ f ( z ) \} = \mathcal { F } _ { c } \{ f ( z ) + i \mathcal { F } _ { s } \{ f ( z ) \}\tag{11.95}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { F } \left\{ \mathfrak { S } ( z ) \right\} \equiv \mathcal { T } ( k _ { Z } ) = \mathcal { M } ( k _ { Z } ) \mathrm { e } ^ { \mathrm { i } \Phi ( k _ { Z } ) }\tag{11.98}
$$

$$
I _ { i } ( Z ) = \mathfrak { S } ( Z ) \circledast I _ { 0 } ( z )
$$

将更方便些，因此

$$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \left\{ 1 + a \cos [ k _ { Z } ( Z - z ) + \epsilon ] \right\} S ( z ) d z
$$

展开余弦项，得到

$$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \mathcal { S } ( z ) d z + a \cos \left( k _ { Z } Z + \epsilon \right) \int _ { - \infty } ^ { + \infty } \cos k _ { Z } z \mathcal { S } ( z ) d z + a \sin \left( k _ { Z } Z + \epsilon \right) \int _ { - \infty } ^ { + \infty } \sin k _ { Z } z \mathcal { S } ( z ) d z
$$

回头参考（7.57）式，我们认出上式的第二项和第三项积分分别是 $\mathfrak { S } ( z )$ 的傅里叶余弦和正弦变换式，即 $\mathcal { F } _ { c } \{ \mathfrak { S } ( z ) \}$ 和 $\mathcal { F } _ { s } \{ \mathfrak { S } ( z ) \}$ 。

于是

$$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } \mathcal { S } ( z ) d z + \mathcal { F } _ { c } \left\{ \mathcal { S } ( z ) \right\} a \cos \left( k _ { Z } Z + \epsilon \right) + \mathcal { F } _ { s } \left\{ \mathcal { S } ( z ) \right\} a \sin \left( k _ { Z } Z + \epsilon \right)\tag{11.94}
$$

还记得我们已经用得很熟的复变换式是这样定义的：

$$
\mathcal { F } \{ f ( z ) \} = \mathcal { F } _ { c } \{ f ( z ) + i \mathcal { F } _ { s } \{ f ( z ) \}\tag{11.95}
$$

或

$$
F ( k _ { Z } ) = A ( k _ { Z } ) + i B ( k _ { Z } )\tag{[11.

95}
$$

或

$$
F ( k _ { Z } ) = A ( k _ { Z } ) + i B ( k _ { Z } )\tag{[11.7]}
$$

而且，

$$
{ \mathcal { F } } \left\{ f ( z ) \right\} = \left| F ( k _ { Z } ) \right| \mathrm { e } ^ { \mathrm { i } \varphi ( k _ { Z } ) } = \left| F ( k _ { Z } ) \right| \left[ \cos \varphi + i \sin \varphi \right]
$$

其中

$$
| F ( k _ { Z } ) | = [ A ^ { 2 } ( k _ { Z } ) + B ^ { 2 } ( k _ { Z } ) ] ^ { 1 / 2 }\tag{11.96}
$$

及

$$
\varphi ( k ) = \arctan \frac { B ( k _ { Z } ) } { A ( k _ { Z } ) }\tag{11.97}
$$

用完全相同的方式，我们把这应用于OTF，把它写成

$$
\mathcal { F } \left\{ \mathfrak { S } ( z ) \right\} \equiv \mathcal { T } ( k _ { Z } ) = \mathcal { M } ( k _ { Z } ) \mathrm { e } ^ { \mathrm { i } \Phi ( k _ { Z } ) }\tag{11.

98}
$$

其中 $\mathcal { M } ( k _ { z } )$ 和 $\Phi ( k _ { z } )$ 分别是未归一化的 MTF和PTF。作为留给读者的一个习题，请证明（11.94）式可以改写成

$$
I _ { i } ( Z ) = \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z + a \mathcal M ( k _ { Z } ) \cos [ k _ { Z } Z + \epsilon - \Phi ( k _ { Z } ) ]\tag{11.99}
$$

---

## 第 1382 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
T ( k _ { Z } ) \equiv \frac { \mathcal { F } \left\{ S ( z ) \right\} } { \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z } = \mathcal { F } \left\{ S _ { n } ( z ) \right\}\tag{11.101}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
1 + a M ( k _ { Z } ) \cos [ k _ { Z } Z + \epsilon - \Phi ( k _ { Z } ) ] .
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
S _ { n } ( z ) = \frac { S ( z ) } { \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z }\tag{11.100}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 上面的讨论只是一个初步介绍，它更多的是用来打一个坚实的基础而不是建立一个完整的理论结构。还有许多别的内容需要深入探讨，例如光瞳函数的自关联与OTF之间的关系，以及由此得到的计算和测量传递函数的手段（图11.65）但是这些请读者参看文献①。 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
T ( k _ { Y } , k _ { Z } ) = M ( k _ { Y } , k _ { Z } ) \mathrm { e } ^ { \mathrm { i } \Phi ( k _ { Y } , k _ { Z } ) }\tag{11.102}
$$

[图像描述] part08_8a3636dd4c2430332d99c7f055c91c588abbd31629c2f65b2035ef64c46a141f.jpg

该图为光学系统光路示意图，展示光线穿过多个透镜元件后的传播路径。图中可见多条光线从左侧入射，经由数个透镜组后汇聚于右侧一点。底部标注“CU 11”及“24 349-A”，可能为图号或序列号。此图用于说明光学成像原理，即通过透镜组合使发散光线汇聚成像，是光学设计或物理教学中用于阐释透镜成像规律的典型示意图。图中无坐标轴、刻度或公式。

注意这个函数同输入信号 $I _ { 0 } ( z ) [ $ （11.93）式]的形式相同，这正是我们要确定的。若线扩展函数是对称的，即它是偶函数，那么 $\mathcal { F } _ { s } \{ \mathfrak { S } ( z ) \} = 0 , \ M ( k _ { Z } ) = \mathcal { F } _ { c } \{ \mathfrak { S } ( z ) \}$ ，及 $\Phi ( k _ { Z } ) = 0$ ；如我们在上一节指出的，没有相移。对于非对称的扩展函数（奇函数）， ${ \mathcal { F } } _ { s } \{ { \mathfrak { S } } ( z ) \}$ 不为零，PTF也不等于零。

现在的习惯做法是，将 $\tau ( k _ { Z } )$ 除以它在空间频率为零时的值（即 $\begin{array} { r } { \mathcal { T } ( 0 ) = \int _ { - \infty } ^ { + \infty } \mathfrak { S } ( z ) \mathrm { d } z } \end{array}$ )，以定义一组归一化的传递函数。

归一化的扩展函数为

$$
S _ { n } ( z ) = \frac { S ( z ) } { \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z }\tag{11.100}
$$

而归一化的 OTF 为

$$
T ( k _ { Z } ) \equiv \frac { \mathcal { F } \left\{ S ( z ) \right\} } { \int _ { - \infty } ^ { + \infty } S ( z ) \mathrm { d } z } = \mathcal { F } \left\{ S _ { n } ( z ) \right\}\tag{11.101}
$$

或在二维情形下为

$$
T ( k _ { Y } , k _ { Z } ) = M ( k _ { Y } , k _ { Z } ) \mathrm { e } ^ { \mathrm { i } \Phi ( k _ { Y } , k _ { Z } ) }\tag{11.102}
$$

其中 $M ( k _ { Y } , k _ { Z } ) \equiv \mathcal { M } ( k _ { Y } , k _ { Z } ) / \mathcal { T } ( 0 , 0 )$ 。因此，（11.99）式中的 $I _ { \mathrm { i } } ( Z )$ 应当正比于

$$
1 + a M ( k _ { Z } ) \cos [ k _ { Z } Z + \epsilon - \Phi ( k _ { Z } ) ] .

$$

像的调制度（11.89）式变为 $a m ( k _ { Z } )$ ，物的调制度「（11.93）式是a，二者的比值如所预期等于归一化的 $M T F = M ( k _ { Z } )$

上面的讨论只是一个初步介绍，它更多的是用来打一个坚实的基础而不是建立一个完整的理论结构。还有许多别的内容需要深入探讨，例如光瞳函数的自关联与OTF之间的关系，以及由此得到的计算和测量传递函数的手段（图11.65）但是这些请读者参看文献①。

---

## 第 1383 页

[Source visual] 光学（第五版）重排版.pdf: (b)
Context: 1382

[Source visual] 光学（第五版）重排版.pdf: (a) (c)
Context: 光学（第五版）

(b)

(a)
(c)

---

## 第 1384 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( x ) = { \left\{ \begin{array} { l l } { E _ { 0 } \sin k _ { p } x } & { | x | < L } \\
 { 0 } & { | x | > L } \end{array} \right. }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( t ) = { \left\{ \begin{array} { l l } { \cos ^ { 2 } \omega _ { p } t } & { | t | < T } \\
 { 0 } & { | t | > T } \end{array} \right. }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = { \left\{ \begin{array} { l l } { \sin ^ { 2 } k _ { p } x } & { | x | < L } \\
 { 0 } & { | x | > L } \end{array} \right. }
$$

[Source visual] 光学（第五版）重排版.pdf: (d) 图 11.65 可从计算机技术得到透镜设计信息的一个例子
Context: 1383 习题

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( t ) = E _ { 0 } \mathrm { e } ^ { - \mathrm { i } \omega _ { 0 } t } \mathrm { e } ^ { - r ^ { 2 } / 2 \tau ^ { 2 } }
$$

(d) 图 11.65 可从计算机技术得到透镜设计信息的一个例子

习题

除带星号的习题外，所有习题的答案都附在书末。

11.1 求下述函数的傅里叶变换式：

$$
E ( x ) = { \left\{ \begin{array} { l l } { E _ { 0 } \sin k _ { p } x } & { | x | < L } \\
 { 0 } & { | x | > L } \end{array} \right. }
$$

画出 ${ \mathcal { F } } \{ E ( x ) \}$ 的简图。讨论它与图11.11的关系。

$1 1 . 2 ^ { * }$ 求下述函数的傅里叶变换式：

$$
f ( x ) = { \left\{ \begin{array} { l l } { \sin ^ { 2 } k _ { p } x } & { | x | < L } \\
 { 0 } & { | x | > L } \end{array} \right. }
$$

画出它的简图。

11.3 求下述函数的傅里叶变换式：

$$
f ( t ) = { \left\{ \begin{array} { l l } { \cos ^ { 2 } \omega _ { p } t } & { | t | < T } \\
 { 0 } & { | t | > T } \end{array} \right. }

$$

画 $F ( \omega )$ 的简图，然后画出 $T \to \pm \infty$ 时它的极限形式。$1 1 . 4 ^ { * }$ 证明 $\mathcal { F } \{ 1 \} = 2 \pi \delta ( k )$

$1 1 . 5 ^ { * }$ 求函数 $f ( x ) = A \cos k _ { 0 } x$ 的傅里叶变换式。

$1 1 . 6 ^ { * }$ 考虑函数

$$
E ( t ) = E _ { 0 } \mathrm { e } ^ { - \mathrm { i } \omega _ { 0 } t } \mathrm { e } ^ { - r ^ { 2 } / 2 \tau ^ { 2 } }
$$

---

## 第 1385 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\operatorname { r e c t } \left| { \frac { x - x _ { 0 } } { a } } \right| = { \left\{ \begin{array} { l l } { 0 , } & { \left| ( x - x _ { 0 } ) / a \right| > 1 / 2 } \\
 { 1 / 2 , } & { \left| ( x - x _ { 0 } ) / a \right| = 1 / 2 } \\
 { 1 , } & { \left| ( x - x _ { 0 } ) / a \right| < 1 / 2 } \end{array} \right. }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a x ^ { 2 } + b x + c } \mathrm { d } x = \left( { \frac { \pi } { a } } \right) ^ { 1 / 2 } \mathrm { e } ^ { { \frac { 1 } { 4 } } \left( b ^ { 2 } / a \right) + c }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( \omega ) = \sqrt { 2 \pi } E _ { 0 } \tau \mathrm { e } ^ { - \tau ^ { 2 } ( \omega - \omega _ { 0 } ) ^ { 2 } / 2 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \operatorname { r e c t } \left| { \frac { x - x _ { 0 } } { a } } \right|
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ( \omega ) = \sqrt { 2 \pi } E _ { 0 } \tau \mathrm { e } ^ { - \tau ^ { 2 } ( \omega - \omega _ { 0 } ) ^ { 2 } / 2 }
$$

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.10
Context: $1 1 . 1 0 ^ { * }$ 题图 P.11.10 中有两个周期函数 $f ( x )$ 和 $h ( x )$ ，将它们相加得出 $g ( x )$ 。画 $g ( x )$ 的草图；然后画出频谱的实部和虚部，以及这三个函数每一个的振幅谱。 11.11计算题图P.11.11中的三角形脉冲的傅里叶变换式。画出你的答案的草图，在曲线上标出所有有关的值。

首先检验指数是无单位的。然后证明， $E ( t )$ 的傅里叶变换式是

$$
E ( \omega ) = \sqrt { 2 \pi } E _ { 0 } \tau \mathrm { e } ^ { - \tau ^ { 2 } ( \omega - \omega _ { 0 } ) ^ { 2 } / 2 }
$$

你可能要用到积分恒等式

$$
\int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a x ^ { 2 } + b x + c } \mathrm { d } x = \left( { \frac { \pi } { a } } \right) ^ { 1 / 2 } \mathrm { e } ^ { { \frac { 1 } { 4 } } \left( b ^ { 2 } / a \right) + c }
$$

11 $. 7 ^ { * }$ 仍想着上题，证明：下式

$$
E ( \omega ) = \sqrt { 2 \pi } E _ { 0 } \tau \mathrm { e } ^ { - \tau ^ { 2 } ( \omega - \omega _ { 0 } ) ^ { 2 } / 2 }
$$

的逆变换回到 $E ( t )$

$1 1 .

8 ^ { * }$ 证明：若 $f ( x )$ 是实值函数和偶函数，它的傅里叶变换式也是实值函数和偶函数。提示：从（11.5）式出发，用2.5节的欧拉公式，并假设 $f ( x )$ 有实部和虚部。1

11.9 若 $\mathcal { F } \{ f ( x ) \} = F ( k )$ 及 $\mathcal { F } \{ h ( x ) \} = H ( k )$ ，若a和 b是常数，求 ${ \mathcal { F } } \{ a f ( x ) + b h ( x ) \}$

$1 1 . 1 0 ^ { * }$ 题图 P.11.10 中有两个周期函数 $f ( x )$ 和 $h ( x )$ ，将它们相加得出 $g ( x )$ 。画 $g ( x )$ 的草图；然后画出频谱的实部和虚部，以及这三个函数每一个的振幅谱。

题图 P.11.10

11.11计算题图P.11.11中的三角形脉冲的傅里叶变换式。画出你的答案的草图，在曲线上标出所有有关的值。

11.

11中的三角形脉冲的傅里叶变换式。画出你的答案的草图，在曲线上标出所有有关的值。

11.12\*若 $\mathcal { F } \{ f ( x ) \} = F ( k )$ ，引入一个常数标度因子 $1 / a$ ，求 $f ( x / a )$ 傅里叶的变换式。 证明 $f ( - x )$ 的变换式为 $F ( - k )$ C

11.13\*证明傅里叶变换式 ${ \mathcal { F } } \{ f ( x ) \}$ 的傅里叶变换等于 $2 \pi f ( - x )$ ，它不是原来的傅里叶变换式的逆变换，逆变换为 $f ( x )$ 0

11.14\*常常定义矩形函数为

$$
\operatorname { r e c t } \left| { \frac { x - x _ { 0 } } { a } } \right| = { \left\{ \begin{array} { l l } { 0 , } & { \left| ( x - x _ { 0 } ) / a \right| > 1 / 2 } \\
 { 1 / 2 , } & { \left| ( x - x _ { 0 } ) / a \right| = 1 / 2 } \\
 { 1 ,

} & { \left| ( x - x _ { 0 } ) / a \right| = 1 / 2 } \\
 { 1 , } & { \left| ( x - x _ { 0 } ) / a \right| < 1 / 2 } \end{array} \right. }
$$

其中，在不连续点令函数值为 $1 / 2$ （见图 P.11.14)。求函数

$$
f ( x ) = \operatorname { r e c t } \left| { \frac { x - x _ { 0 } } { a } } \right|
$$

的傅里叶变换式。 $f ( x )$ 是一个像图11.1b中那样的方脉冲，从原点移动了一个距离 $x _ { 0 }$ C

---

## 第 1386 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.11 题图 P.11.14
Context: 11.15\*心里想着前面两道题，从 $\mathcal { F } \{ \mathrm { r e c t } ( x ) \} = \mathrm { s i n c } ( 1 / 2 k )$ 出发，证明： ${ \mathcal { F } } \{ ( 1 / 2 \pi ) \times$ $\mathrm { s i n c } ( 1 / 2 x ) \} = \mathrm { r e c t } ( k )$ ，即

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1385

[图像描述] part08_0d4e2aaadb27a74df24d786933a8d6cae2aa777d69344205400ce7259ab007c7.jpg

这是一张关于函数 f(x) 的折线图，横轴为 x，纵轴为 f(x)。图中函数在区间 [-L, +L] 上呈三角形，顶点在 (0,1)，在 x = -L 和 x = +L 处函数值为0。该图是典型的“三角窗函数”或“三角脉冲”示意图，常用于信号处理或傅里叶分析中，表示一个以原点对称、峰值为1、宽度为2L的函数。其教学意义在于直观展示分段线性函数的构造及其对称性，是理解傅里叶级数展开或滤波器设计的基础模型。

题图 P.11.11
题图 P.11.14

11.15\*心里想着前面两道题，从 $\mathcal { F } \{ \mathrm { r e c t } ( x ) \} = \mathrm { s i n c } ( 1 / 2 k )$ 出发，证明： ${ \mathcal { F } } \{ ( 1 / 2 \pi ) \times$ $\mathrm { s i n c } ( 1 / 2 x ) \} = \mathrm { r e c t } ( k )$ ，即

(7.58) 式取 $\mathrm { L = a }$ ，其中 $\mathrm { a } = 1$ 0

$1 1 . 1 6 ^ { * }$ 用（11.38）式，证明 $\mathcal { F } ^ { - 1 } \{ \mathcal { F } \{ f ( x ) \} \} = f ( x )$

$1 1 . 1 7 ^ { * }$ 已知 ${ \mathcal { F } } \{ f ( x ) \}$ ，证明 ${ \mathcal { F } } \{ f ( x - x _ { 0 } ) \}$ 与它只差一个线性的相位因子。

11.18 直接证明 $a \otimes b = b \otimes a$ 。再用卷积定理证明这个关系。

---

## 第 1387 页

[Source visual] 光学（第五版）重排版.pdf: (c) (a)
Context: $1 1 . 2 0 ^ { * }$ 考察题图 P.11.20 中的三个曲线图，解释它们说明什么。讨论 g(X)的形状是怎样产生的。为什么 $g ( X )$ 关于 X = 0 对称？ $g ( X )$ 的宽度的意义是什么？计算 $g ( X )$ 的峰值。

[Source visual] 光学（第五版）重排版.pdf: (b) 题图 P.11.20
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 面积等于每个函数下的面积的乘积。 $1 1 . 2 0 ^ { * }$ 考察题图 P.11.20 中的三个曲线图，解释它们说明什么。讨论 g(X)的形状是怎样产生的。为什么 $g ( X )$ 关于 X = 0 对称？ $g ( X )$ 的宽度的意义是什么？计算 $g ( X )$ 的峰值。 (c) (a) (b) 题图 P.11.20 11.21\*设有两个函数 $f ( x , y )$ 和 $h ( x , y )$ ，两个函数分别在 $x y$ 平面上的一个方形区域内取值1，在其他任何地方为零（见题图P.11.21)。若 $g ( X , Y )$ 是它们的卷积，画出曲线 $g ( X , 0 )$ 1

[图像描述] part08_8e3112424b4fd41281d875b87fcd8f76a6ddb2d3e9a348086d81c0edfcc62cae.jpg

这是一张折线图，横轴为 x，纵轴为 h(x)，刻度范围分别为 -1.5 至 1.5 和 0 至 1.0。图中 h(x) 是一个以 x=0 为顶点、峰值为 1.0 的三角形波形，其零点位于 x = -1.0 和 x = 1.0。该图表达的是一个在 [-1, 1] 区间内对称的三角形函数，常用于教学中展示分段线性函数、概率密度函数（如三角分布）或作为核函数（如三角核）的可视化，其核心特征是中心对称、峰值在原点、在边界处衰减至零。

11.19\*证明函数 $f ( x )$ 与 $g ( x )$ 的卷积下的面积等于每个函数下的面积的乘积。

$1 1 . 2 0 ^ { * }$ 考察题图 P.11.20 中的三个曲线图，解释它们说明什么。讨论 g(X)的形状是怎样产生的。为什么 $g ( X )$ 关于 X = 0 对称？ $g ( X )$ 的宽度的意义是什么？计算 $g ( X )$ 的峰值。

(c) (a)



(b)
题图 P.11.20

---

## 第 1388 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.21 题图 P.11.23
Context: 11.24若 $f ( x ) \otimes h ( x ) = g ( X )$ ，证明在将一个函数移动 $x _ { 0 } \overrightharpoon { \varTheta }$ ，我们得到 $f ( x - x _ { 0 } ) \otimes h ( x ) =$ $g ( X - x _ { 0 } )$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $1 1 . 2 3 ^ { * }$ 用图11.30中的方法，对题图P.11.23 中的两个函数求卷积。

[图像描述] part08_5c85f5ee8282b45e5b0841864b88d546e3bf4dda6cb27beb5ef31242fb381207.jpg

该图为二维函数 f(x, y) 的示意图，左侧为完整函数域（x轴范围-2d到2d，y轴未标刻度），右侧为在点(x,y)处沿x轴方向取长为2ℓ的局部截面。图中函数f(x,y)在区域上均匀填充，暗示其为连续分布。此图用于说明傅里叶变换中“局部化”思想：通过在空间域取一小段（2ℓ），可将其与频率域的相应频谱关联，是傅里叶分析或信号处理中“窗函数”或“局部频谱分析”的教学示意图。图中无坐标轴数值刻度，仅标注维度2d和2ℓ。

11.21\*设有两个函数 $f ( x , y )$ 和 $h ( x , y )$ ，两个函数分别在 $x y$ 平面上的一个方形区域内取值1，在其他任何地方为零（见题图P.11.21)。若 $g ( X , Y )$ 是它们的卷积，画出曲线 $g ( X , 0 )$

11.22在上题中，举出理由证明：若将h看作扩展函数，卷积在 $\lvert X \rvert \geqslant d + \ell$ 处为零。

$1 1 . 2 3 ^ { * }$ 用图11.30中的方法，对题图P.11.23 中的两个函数求卷积。

题图 P.11.21
题图 P.11.23

11.24若 $f ( x ) \otimes h ( x ) = g ( X )$ ，证明在将一个函数移动 $x _ { 0 } \overrightharpoon { \varTheta }$ ，我们得到 $f ( x - x _ { 0 } ) \otimes h ( x ) =$ $g ( X - x _ { 0 } )$

11.25\*题图P.11.25中画了单个“锯齿”函数和它的卷积。注意，卷积是非对称的—解释为什么这是合理的。为什么卷积从0开始？卷积有多宽？这与 $f ( x )$ 有什么关系？

---

## 第 1389 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 11.30\*题图P.11.30中有两个函数。用作图方法求它们的卷积并画出结果的草图。 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.25
Context: 1388 $1 1 . 2 6 ^ { * }$ 用作图方法求题图 P.11.26 中两个函数 f(x) 和 h(x) 的卷积。卷积的宽度是多少？它是对称的吗？它从何处开始？

[图像描述] part08_08b003371b8c69a7838acecc9dc55bc9b2cccac3cf1eea6a74d0d2f32a9b5d0c.jpg

该图为一个在区间 [-1, 1] 上取值为 1 的矩形函数示意图，即单位矩形函数（或矩形脉冲）。横轴为 x，纵轴为 f(x)，函数在 x ∈ [-1, 1] 时 f(x) = 1，在区间外 f(x) = 0。图中明确标注了坐标轴刻度 -1、0、1 和函数值 1。教学上，此图用于直观展示分段常数函数、信号处理中的脉冲信号或概率论中的均匀分布密度函数。其关键趋势是：在指定区间内为常数，区间外为零，体现“有界、集中、脉冲式”的特性。

题图 P.11.25

$1 1 . 2 6 ^ { * }$ 用作图方法求题图 P.11.26 中两个函数 f(x) 和 h(x) 的卷积。卷积的宽度是多少？它是对称的吗？它从何处开始？

11.27\*用解析方法证明，任何函数f(x）与一个δ函数δ(x)的卷积，生成原来的函数f(X) 。

11.28 证明 $\delta ( x - x _ { 0 } ) \otimes f ( x ) = f ( X - x _ { 0 } )$ ，并讨论这个结果的意义。画这两个有关函数的简图，并作它们的卷积。注意用一个不对称的f(x)。

11.29\*证明： $\mathscr { F } \{ f ( x ) \cos k _ { 0 } x \} = [ F ( k - k _ { 0 } ) + F ( k + k _ { 0 } ) ] / 2 \mathscr { K } \mathscr { F } \{ f ( x ) \sin k _ { 0 } x \} = [ F ( k - k _ { 0 } ) + F ( k - k _ { 0 } ) ] / 2 \mathscr { K } \mathscr { F } \{ f ( x ) \sin k _ { 0 } x \} .

$ $k _ { 0 } ) - F ( k + k _ { 0 } ) ] / 2 i$

11.30\*题图P.11.30中有两个函数。用作图方法求它们的卷积并画出结果的草图。

---

## 第 1390 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.26
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1389

[图像描述] part08_8d6b0f14ce0f15a15f70bad819839a903705c06aa1c2129069a5477325174e2d.jpg

该图为函数 h(x) 的示意图，横轴为 x，纵轴为 h(x)。图中 h(x) 在 [-2, -1] 和 [1, 2] 区间内值为 1，其余区间为 0，构成两个矩形脉冲。在 x=0 处函数值为 0，且图像在 x=0 处对称。图中未标注具体公式，但其形式为偶函数。该图常用于教学，说明分段函数、脉冲信号或离散化处理在数学与信号处理中的应用，直观展示函数在特定区间内的非零取值特性。

题图 P.11.26

---

## 第 1391 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \operatorname { r e c t } \left| { \frac { x - b } { b } } \right| + \operatorname { r e c t } \left| { \frac { x + b } { b } } \right|
$$

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.31
Context: 11.31\*用作图方法求（至少近似地求）题图P.11.30中两个函数的卷积。这个解向你提示了什么？为什么卷积是对称的？卷积的峰值相对于f(x)和h(x)在何时出现？卷积有多宽？为什么？ 11.32 求函数

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.30
Context: 1390 11.31\*用作图方法求（至少近似地求）题图P.11.30中两个函数的卷积。这个解向你提示了什么？为什么卷积是对称的？卷积的峰值相对于f(x)和h(x)在何时出现？卷积有多宽？为什么？

题图 P.11.30

11.31\*用作图方法求（至少近似地求）题图P.11.30中两个函数的卷积。这个解向你提示了什么？为什么卷积是对称的？卷积的峰值相对于f(x)和h(x)在何时出现？卷积有多宽？为什么？

题图 P.11.31

11.32 求函数

$$
f ( x ) = \operatorname { r e c t } \left| { \frac { x - b } { b } } \right| + \operatorname { r e c t } \left| { \frac { x + b } { b } } \right|
$$

的傅里叶变换式（见习题11.14）。

11.33 给出函数 $f ( x ) = \delta ( x + 3 ) + \delta ( x - 2 ) + \delta ( x - 5 )$ ，求它和任意函数 $h ( x )$ 的卷积。  
11.34\*题图P.11.34中画了两个函数。画出它们的卷积生成的函数的草图。

11.35\*题图 P.11.35 中画了一个 rect 函数（定义见前）和一个周期性的 comb 函数。对二者作卷积得出 $g ( x )$ 。

35\*题图 P.11.35 中画了一个 rect 函数（定义见前）和一个周期性的 comb 函数。对二者作卷积得出 $g ( x )$ 。画出这些函数每一个的变换与空间频率 $k / 2 \pi = 1 / \lambda$ 的关系图。核对你的结果与卷积定理是否相符。通过d标出水平轴上一切有关的点—如 $f ( x )$ 的变换式的零点。

---

## 第 1392 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.34
Context: 1391 11.36题图P.11.36在一维上显示了一个被照亮的孔径上的电场，这个孔径由几个不透明条形成的光栅构成。考虑这个电场是由周期性的方波h(x)和一个单位矩形函数f(x)的乘积生成，画出在夫琅禾费区域内得到的电场的草图。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
c _ { f f } ( x ) = \frac { 1 } { 2 } \cos k x
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
E ^ { \prime } ( Y , Z ) = \frac { 1 } { \alpha \beta } E \left( \frac { Y } { \alpha } , \frac { Z } { \beta } \right)
$$

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.36
Context: 11.36题图P.11.36在一维上显示了一个被照亮的孔径上的电场，这个孔径由几个不透明条形成的光栅构成。考虑这个电场是由周期性的方波h(x)和一个单位矩形函数f(x)的乘积生成，画出在夫琅禾费区域内得到的电场的草图。 11.37证明（对一个正入射的平面波），若孔径有一个对称中心（比如，若孔径函数是偶函数)，那么夫琅禾费情况下的衍射场也有一个对称中心。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
f ( x ) = \cos ( k x + \epsilon )
$$

题图 P.11.34

11.36题图P.11.36在一维上显示了一个被照亮的孔径上的电场，这个孔径由几个不透明条形成的光栅构成。考虑这个电场是由周期性的方波h(x)和一个单位矩形函数f(x)的乘积生成，画出在夫琅禾费区域内得到的电场的草图。

题图 P.11.36

11.37证明（对一个正入射的平面波），若孔径有一个对称中心（比如，若孔径函数是偶函数)，那么夫琅禾费情况下的衍射场也有一个对称中心。

11.38设一个给定的孔径产生夫琅禾费场衍射图样 $E ( Y , Z )$ 。证明，若改变孔径的大小，使孔径函数由 $\boldsymbol { \mathcal { A } } ( \boldsymbol { y } , z )$ 变为 $\mathcal { A } ( \alpha y , \beta z )$ ，那么新的衍射场便将是

$$
E ^ { \prime } ( Y , Z ) = \frac { 1 } { \alpha \beta } E \left( \frac { Y } { \alpha } , \frac { Z } { \beta } \right)
$$

11.

Z ) = \frac { 1 } { \alpha \beta } E \left( \frac { Y } { \alpha } , \frac { Z } { \beta } \right)
$$

11.39证明，当 $f ( t ) = A \sin ( \omega t + \varepsilon )$ ，有 $C _ { f f } ( \tau ) = ( A ^ { 2 } / 2 ) \cos \omega \tau$ ，这证实了自关联函数中相位信息的丢失。

11.40设有一条沿y方向的单缝，宽为b，其孔径函数在整条缝上是一常数，值为 $\mathcal { A } _ { 0 }$ 若现在用一个余弦函数的振幅掩模对狭缝作切趾处理（换句话说，让孔径函数从孔径中心的值 $\mathcal { A } _ { 0 }$ 按照余弦函数规律下降到 $\pm b / 2$ 处之值0)，衍射场是怎样的？

$1 1 . 4 1 ^ { * }$ 用作图方法求题图中两个函数的交叉关联 $c _ { f h } ( x )$ 。它有多宽？在x的什么值上关联有峰值 $?

c _ { f h } ( x )$ 的极大值是多大？它对称吗？[提示：让一个函数在另一个函数上滑动。1

$1 1 { : } 4 2 ^ { * }$ 考虑周期函数

$$
f ( x ) = \cos ( k x + \epsilon )
$$

其振幅为1.0， $\varepsilon$ 是一个任意相位项。证明自关联函数（归一化前）为

$$
c _ { f f } ( x ) = \frac { 1 } { 2 } \cos k x
$$

---

## 第 1393 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.41
Context: 1392 11 $. 4 3 ^ { * }$ 一个矩形脉冲从 $- { x } _ { 0 }$ 延伸到 $+ x _ { 0 }$ ，高度为1.0。画出它的自关联函数 $c _ { f f } ( X )$

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.44
Context: 11.44\*题图P.11.44中画了单个“锯齿”函数和它的自关联函数。解释为什么 $c _ { f f } ( x )$ 会关于原点对称。为什么它从-1延伸到+1？只要合适就画个草图。 11.45\*从积分的定义出发，证明 $f ( x ) \star g ( x ) = f ( x ) ^ { * } g ( - x )$ ，其中各个函数为实函数。

题图 P.11.41

11 $. 4 3 ^ { * }$ 一个矩形脉冲从 $- { x } _ { 0 }$ 延伸到 $+ x _ { 0 }$ ，高度为1.0。画出它的自关联函数 $c _ { f f } ( X )$

的草图。 $c _ { f f } ( X )$ 有多宽？它是个偶函数还是奇函数？它从何处开始（变为非零)？在何处完结？

11.44\*题图P.11.44中画了单个“锯齿”函数和它的自关联函数。解释为什么 $c _ { f f } ( x )$ 会关于原点对称。为什么它从-1延伸到+1？只要合适就画个草图。

题图 P.11.44

11.45\*从积分的定义出发，证明 $f ( x ) \star g ( x ) = f ( x ) ^ { * } g ( - x )$ ，其中各个函数为实函数。

$1 1 .

4 6 ^ { * }$ 题图 P.11.46 中有一个函数 f(x)。按比例画出它的自关联函数 $c _ { f f } ( X )$ 并标度。组成 $c _ { f f } ( X )$ 的每单个峰有多宽？

11.47\*题图 P.11.47 中所示的函数 f(x)由等间隔的δ函数的周期阵列构成，构建它的自关联函数，并讨论它是否周期函数。

11.48\*想象一个不透明屏幕上有两个小圆孔，受到均匀照明，如题图P.11.48所示。构建它的自关联函数。讨论自关联中每一个生成的光斑中的辐照度分布，标出自关联中几个光斑的相对辐照度。

讨论自关联的总体大小（与原来的函数比较）。

---

## 第 1394 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1393

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.46 题图 P.11.47
Context: 11.49\*题图P.11.49中示出一不透明掩模上的透明环。画出它的自关联函数的粗略草图，取l为你画这个函数时所用的中心到中心的间隔。

[图像描述] part08_92906af37d1fd0cf3b0aa98f737f706e11978cc81dd5520961ab195f06a416a1.jpg

这是一张示意图，展示了一个在 x 轴上以 0 为中心对称分布的离散概率密度函数 f(x)。图中三个矩形柱体高度相等，分别位于 x=0 的两侧及原点处，暗示其为离散均匀分布或类似对称分布。该图用于教学，说明概率密度函数在离散随机变量或特定离散分布下的形态，强调对称性与概率质量在几个离散点上的均匀分布特征，常用于概率论或统计学入门教学中，帮助理解离散型概率分布的可视化表现。

题图 P.11.46
题图 P.11.47

11.49\*题图P.11.49中示出一不透明掩模上的透明环。画出它的自关联函数的粗略草图，取l为你画这个函数时所用的中心到中心的间隔。

---

## 第 1395 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.48
Context: 1394 光学（第五版）

题图 P.11.48

---

## 第 1396 页

[Source visual] 光学（第五版）重排版.pdf: 题图 P.11.49
Context: 1395 11.50\*将图11.49中的函数考虑为一余弦载波乘一个指数包络。用频率卷积定理估计它的傅里叶变换式。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 11.50\*将图11.49中的函数考虑为一余弦载波乘一个指数包络。用频率卷积定理估计它的傅里叶变换式。

[Source visual] 光学（第五版）重排版.pdf: 1974.10.28
Context: 光学（第五版）

[图像描述] part08_98ab61b11add1b7c270d783b286df97bf843b373a15474d41c51dfa405908fba.jpg

该图为坐标系示意图，显示一个以O为原点的直角坐标系。横轴标记为x，纵轴标记为y，两轴在原点O处垂直相交。图中无数据点、曲线或图例，仅为坐标框架。此图用于教学或技术说明中建立数学或物理问题的坐标基准，是后续绘制函数图像、矢量分析或几何变换的基础。图中文字为“x”、“y”、“O”，无其他公式或刻度。

题图 P.11.49

11.50\*将图11.49中的函数考虑为一余弦载波乘一个指数包络。用频率卷积定理估计它的傅里叶变换式。



1974.10.28

---

## 第 1397 页

14.11.9 活圆

空分包并，遗品郑关自做空整体，如因遗物毁损而遗为的漏洞是由(2)、遗品所示中“E日于图”\*E日

---

## 第 1398 页

第 12 章 相干性理论初步

迄今为止，我们在讨论涉及波的叠加的现象时，只限于处理要么完全相干要么完全不相于的扰动。之所以这样做，主要是出于数学上的方便，因为情况往往是，物理上的极端状况是最容易用解析方法讨论的。其实，这两种极端状态更多是概念性的理想化，而不是实际的物理现实。在这对立的两极之间存在一个中间地带，现在对它讨论很多，那就是部分相于性领域。即使如此，延拓理论结构并不是一个新需求：它至少可以追溯到19世纪60年代中期，当时维尔德（E.Verdet）证明了，一个通常被认为是非相干的初级光源比如太阳，用它来照明杨氏实验（9.3节）中两个隔得很近 $( \leq 0 . 0 5 ~ \mathrm { m m } )$ 的针孔，也能产生可以观察的干涉条纹。

0 5 ~ \mathrm { m m } )$ 的针孔，也能产生可以观察的干涉条纹。但是，研究部分相干性的理论兴趣一直处于休眠状态，直到20世纪30年代才由范西特（P.H.Van Cittert）、后来又由泽尼克（F.Zernike）把它唤醒。随着技术的进步，从实质上是光频噪声发生器的传统光源发展到激光器，这个题目获得了新的动力。此外，最近发明的单光子探测器，使考察与光场的粒子特性相联系的有关过程成为可能。

当前光学相干性理论是一个极为活跃的研究领域。因此，虽然这个领域中的许多令人激动的内容超出了本书的程度，我们还是要介绍一些基本观念。

12.1 引言

前面（7.10节）我们发展了一幅非常有用的准单色光图像，把它看成一串相位无规分布的有限长度的波列（图7.47）。

47）。这样一种扰动近乎正弦扰动，虽然频率确实在某个平均值附近缓慢变化（缓慢是相对于振荡频率 $1 0 ^ { 1 5 } ~ \mathrm { H z }$ 而言）。而且，振幅同样也涨落，但是这种涨落也是比较慢的变化。组分波列存在的大致的平均时间 $\Delta t _ { c }$ 称为相干时间，由频带宽度 $\Delta v$ 的倒数给出。

把相干效应分成（尽管带些人为性）时间相干性和空间相干性（第488页）两类常常会带来方便。前者直接与光源的有限带宽有关，而后者与光源大小在空间是有限大有关。

诚然，若光是单色的， $\Delta \nu$ 将是零而 $\Delta t _ { c }$ 为无穷大，但是这当然是达不到的。然而，在一段比 $\Delta t _ { c }$ 小得多的时间间隔内，实际的波的行为实质上与它似乎是单色波一样。

实际上，相于时间就是可以在其内合理地预言光波在空间一给定点的相位的那段时间间隔。这就是时间相干性的意思，也就是说，若 $\Delta t _ { c }$ 大，波就有高度的时间相干性，反之亦然。

同一特性可以从有些不同的侧面来看。为此，设想在从一个准单色点光源引出的相同的半径上有两个分开的点 $P _ { 1 } ^ { \prime }$ 和 $P _ { 2 } ^ { \prime }$ （见图9.6)。若相干长度 $c \Delta t _ { c }$ 比 $P _ { 1 } ^ { \prime }$ 和 $P _ { 2 } ^ { \prime }$ 之间的距离 $r _ { 1 2 }$ 大得多，那么单个波列很容易伸展在整个区间上。于是 $P _ { 1 } ^ { \prime }$ 点的扰动与发生在 $P _ { 2 } ^ { \prime }$ 点的扰动高度关联。反之，如果这个纵向间距比相干长度大得多，那么在间隔 $r _ { 1 2 }$ 内排得下许多个波列，各个的相位都不相关联。

这时，空间这两点的扰动在任何时刻都将彼此无关。关联存在的程度有时换个说法叫做纵向相干性的大小。不论我们用相干时间 $\Delta t _ { c }$ 还是用相干长度 $c \Delta t _ { c }$ 来思考，这个效应都是由光源的有限带宽引起的。

---

## 第 1399 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 现在考虑更现实的情况，这时两个光波是准单色的，与图7.47中的扰动相像，它有一个有限大小的相于长度。如果再次生成乘积 $E _ { 1 } ( t ) E _ { 2 } ( t )$ ，在图12.1中看到，它随时间变化，从负值漂移到正值。因此，干涉项 $\langle E _ { 1 } ( t ) E _ { 2 } ( t ) \rangle _ { T }$ （它取平均的时间区间比波的周期长得多）即使不是零，也将会很小： $I \approx I _ { 1 } + I _ { 2 }$ 。换句话说，只要两个光波的升降没有关联，它们就不会维持一个恒定的相位关系，它们将不会完全相于，不会生成第9章中考虑的理想高反衬度干涉图样。这里要提醒大家，（11.

[图像描述] part08_84a42c73d12a8b8f2977d4d21390c363dc2dc81534eea3e2bb125a8e3c7cc2c2.jpg

该图为两组正弦波形示意图，分别标记为 E₁ 和 E₂，横轴为时间 t。E₁ 波形频率更高、振幅更小；E₂ 波形频率更低、振幅更大。两波形在时间轴上并列展示，无重叠或相位标注。图示用于说明不同频率与振幅的电磁波（或振动）特性，常用于教学中对比波的物理参数。图中无坐标刻度、图例或公式，仅通过波形形态直观呈现参数差异。

这里要提醒大家，（11.87）式表示两个函数在 $\tau = 0$ 的交叉关联。的确，若将P点在空间中移动（比方沿着杨氏实验中的观察平面移动），从而在两个光波之间引进一个相对时间延迟 $\tau$ ，那么干涉项就变成 $\langle E _ { 1 } ( t ) E _ { 2 } ( t + \tau ) \rangle _ { \mathrm {

空间相于性的概念则最常用于描写由普通光源的有限空间大小引起的效应。假设有一个经典的扩展单色光源，我们认为其上的两个点辐射源（它们之间的间隔入大）的行为是相当独立的。也就是说，它们发射的两个扰动的相位之间不存在关联。这种扩展光源一般叫做非相干光源，但是我们即将看到，这种叫法会使人产生误解。通常人们对光源自身发生什么事并没有太大兴趣，感兴趣的是在辐射场的某个遥远的区域内发生的事情。要回答的问题实际上是：光源的本性及其几何位形，同它们引起的光场中横向隔开的两点之间的相位关联有什么关系？

这使我们想起了杨氏实验，在这个实验中，一个初级单色光源S照明一块不透明屏上的两个针孔。

这两个针孔作为次级光源 $S _ { 1 }$ 和 $S _ { 2 }$ ，在远处的观察平面 $\Sigma _ { o }$ 上产生于涉条纹图样（图9.11）。我们早已知道，若S是理想点光源，那么从不透明屏上任何一组孔径 $S _ { 1 }$ 和 $S _ { 2 }$ 发出的子波将保持恒定的相对相位；它们将完全相关联因而是相于的。结果得到一组完全确定的稳定条纹，光场是空间相于的。在另一种极端情况下，若两个针孔用两个独立的热光源（即使光源的带宽很窄）照明，那么不存在关联；用现有的各种探测器观察不到于涉条纹，我们说 $S _ { 1 }$ 和 $S _ { 2 }$ 的场是非相干的。干涉条纹的产生提供了最方便的测量相干性的手段。

回到9.1节和（9.7）式的普遍考虑，可以得到对这个过程的一些深入理解。

回到9.1节和（9.7）式的普遍考虑，可以得到对这个过程的一些深入理解。想象两个向前行进的标量波 $E _ { 1 } ( t )$ 和 $E _ { 2 } ( t )$ ，它们在P点重叠，如图9.2中所示。若光是单色光并且两束光有相同的频率，那么产生的干涉图样将依赖于它们在P点的相对相位。若两个波同相，$E _ { 1 } ( t ) E _ { 2 } ( t )$ 对一切t都为正，因为两个场同时上升下降。因此， $I _ { 1 2 } = 2 \langle E _ { 1 } ( t ) E _ { 2 } ( t ) \rangle _ { T }$ 将是一个非零的正数，净辐照度Ⅰ将超过 $I _ { 1 } + I _ { 2 }$ 。

类似地，若两个光波完全反相，一个为正时另一个为负，那么乘积 $E _ { 1 } ( t ) E _ { 2 } ( t )$ 永远为负，给出一个负干涉项 $I _ { 1 2 }$ ，结果Ⅰ将小于 $I _ { 1 } + I _ { 2 }$ 在这两种情形下，两个场的乘积时刻都在振荡，但仍然要么全正要么全负，所以在时间中的平均为一非零值。

现在考虑更现实的情况，这时两个光波是准单色的，与图7.47中的扰动相像，它有一个有限大小的相于长度。如果再次生成乘积 $E _ { 1 } ( t ) E _ { 2 } ( t )$ ，在图12.1中看到，它随时间变化，从负值漂移到正值。因此，干涉项 $\langle E _ { 1 } ( t ) E _ { 2 } ( t ) \rangle _ { T }$ （它取平均的时间区间比波的周期长得多）即使不是零，也将会很小： $I \approx I _ { 1 } + I _ { 2 }$ 。

换句话说，只要两个光波的升降没有关联，它们就不会维持一个恒定的相位关系，它们将不会完全相于，不会生成第9章中考虑的理想高反衬度干涉图样。这里要提醒大家，（11.87）式表示两个函数在 $\tau = 0$ 的交叉关联。的确，若将P点在空间中移动（比方沿着杨氏实验中的观察平面移动），从而在两个光波之间引进一个相对时间延迟 $\tau$ ，那么干涉项就变成 $\langle E _ { 1 } ( t ) E _ { 2 } ( t + \tau ) \rangle _ { \mathrm { T } }$ ，它是交叉关联。相干性就是关联，在12.4节将正式给出这一结论。

---

## 第 1400 页

[Source visual] 光学（第五版）重排版.pdf: 图12.1两个重叠的E场和它们的乘积作为时间的函数。两个场的关联越少，乘积的平均值越接近于零
Context: 1399 也可以用杨氏实验，用一个有限带宽的光源来演示时间相干性效应。图12.2a显示用一台氦氖激光器照明两个小的圆形孔径得出的干涉条纹图样。在拍摄图12.2b的照片之前，在一个小孔（比如说 $S _ { 1 }$ ）上放置一块0.5mm厚的光学平板玻璃。

5mm厚的光学平板玻璃。图样的形状没有什么变化(除了位置有移动之外)，因为激光的相干长度远远大于玻璃板引入的光程差。反之，若用准直的汞弧光来重复同一实验（图12.2中的c和d)，加上玻璃板后条纹便消失。这时的相于长度很短，玻璃板引入的附加光程差已足够长，使得从两个孔来到观察平面的两个波列没有关联。

换言之，在离开 $S _ { l }$ 和 $S _ { 2 }$ 的任意两个相于波列中，离开 $S _ { 1 }$ 的那个波列在玻璃板中被延迟得那么长，使得它完全落在另一波列之后，在到达 $\Sigma _ { o }$ 时遇到来自 $S _ { 2 }$ 的一个完全不同的波列。

也可以用杨氏实验，用一个有限带宽的光源来演示时间相干性效应。图12.2a显示用一台氦氖激光器照明两个小的圆形孔径得出的干涉条纹图样。在拍摄图12.2b的照片之前，在一个小孔（比如说 $S _ { 1 }$ ）上放置一块0.5mm厚的光学平板玻璃。图样的形状没有什么变化(除了位置有移动之外)，因为激光的相干长度远远大于玻璃板引入的光程差。反之，若用准直的汞弧光来重复同一实验（图12.2中的c和d)，加上玻璃板后条纹便消失。这时的相于长度很短，玻璃板引入的附加光程差已足够长，使得从两个孔来到观察平面的两个波列没有关联。

换言之，在离开 $S _ { l }$ 和 $S _ { 2 }$ 的任意两个相于波列中，离开 $S _ { 1 }$ 的那个波列在玻璃板中被延迟得那么长，使得它完全落在另一波列之后，在到达 $\Sigma _ { o }$ 时遇到来自 $S _ { 2 }$ 的一个完全不同的波列。

---

## 第 1401 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1400

[Source visual] 光学（第五版）重排版.pdf: (a) (b)
Context: 光学（第五版）

[图像描述] part08_4a89aa065f8a559ec1cefbfb46aa82b733cf6946d04377752c344c7d2232d80d.jpg

该图为一张圆形对称的干涉条纹图，中心为亮斑，外围环绕多圈明暗相间的同心环状条纹，条纹间距由内向外逐渐变宽。图中无坐标轴、刻度、文字或公式标注。其类型为干涉图样，主要构成是中心亮斑与同心环状干涉条纹。关键趋势是条纹半径随距离中心增加而增大，表明光程差随径向距离变化。此图表达的教学含义为：光通过小孔或圆孔后发生衍射，形成艾里斑与衍射环，是波动光学中菲涅尔衍射或夫琅禾费衍射的经典示意图，用于说明光的波动性。

(a)
(b)

---

## 第 1402 页

[Source visual] 光学（第五版）重排版.pdf: (c)
Context: (d)图12.2来自一对圆形孔径的双光束干涉。（a）氦氖激光照射小孔；（b）仍用激光照射，但在一个小孔上盖了一块0.5mm厚的玻璃板；（c）用准直汞弧灯照明但不加玻璃板得到的条纹；（d）用汞弧灯并插入玻璃板，条纹就消失了

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 1401

[图像描述] part08_df2b372e440d8d7e269a8ac23bd9872f21c000d49938ca729109f4b887a5ba34.jpg

该图为圆形对称的光强分布图，呈现同心圆环状的明暗相间条纹，中心为最亮区域，向外依次为明环与暗环交替。图中无坐标轴、刻度、公式或文字标注，亦无图例。其形态为典型的圆孔衍射或圆孔成像的强度分布示意图，属于光路图/衍射图。该图直观展示了光通过圆形孔径后，因波动性产生的衍射现象，中心亮斑（艾里斑）及外围环状条纹是衍射的基本特征，用于教学说明波动光学中衍射原理。

(c)

(d)图12.2来自一对圆形孔径的双光束干涉。（a）氦氖激光照射小孔；（b）仍用激光照射，但在一个小孔上盖了一块0.5mm厚的玻璃板；（c）用准直汞弧灯照明但不加玻璃板得到的条纹；（d）用汞弧灯并插入玻璃板，条纹就消失了

在时间相干性和空间相干性这两种场合，我们实际上关心的是同一种现象，即光扰动之间的关联。即，我们普遍感兴趣的是决定光场在时空中两点上的相对涨落所产生的效应。诚然，时间相于性这个术语似乎意味着一种专属于时间的效应。然而，它既与波列在空间中的也与波列在时间中的有限大小有关，有人甚至宁肯把它叫做纵向空间相干性而不叫时间相干性。

尽管这样，它本质上的确依赖于相位在时间中的稳定性，因此我们将继续使用时间相于性这个术语。空间相干性或者也可以叫做横向空间相干性，也许这样更好理解，因为它与波阵面的概念如此紧密地相联系。因此，如果横向移开的两点在给定时刻处于同一波阵面上，我们便说这些点上的场是空间相干的（参看12.4.1节）。

---

## 第 1403 页

12.2 条纹和相干性

干涉条纹是一个容易观察到的相干性显示。若一光学装置产生条纹，涉及的光场必定是相于的，至少在某种程度上相于。本节探索如何对这种现象作定量描述。

除了相于长度和相于时间的概念之外，还有另一个概念相于面积，在概念上很有用。为了理解这个概念，考虑图12.3中简略画出的经典的双孔径装置。这两个孔径可以是两个针孔，或两条很窄的狭缝。扩展的准单色光源，从无数个独立的原子发射体发出光，假设它有均匀的辐照度和平均波长 $\overline { { \lambda } } _ { 0 }$ 。把它想象为某个热光源，如一盏白炽灯、一具放电灯或者太阳，后面跟着一个滤波器。来自热光源的辐射与噪声相似，它包含很宽的频谱和一个无规的、快速涨落的相位。

我们将光过滤，减小它的带宽，使它更易于分析，最终让它等价于窄带噪声。

这里的分析可能会使人感到一些困惑，因为一下子要讲这么多东西。这里有将发生干涉的电磁波子波，由这些子波产生的辐照度条纹（它们叫做组成条纹），以及由组成条纹重叠（没有任何相互作用）得出的实际观察到的亮带和暗带图样（最终条纹）。

光源、孔径屏幕和观察平面都隔着很大的水平距离。因此，止像我们前面看到的那样，杨氏实验的余弦函数平方图样受到由每个孔径的有限大小引起的夫琅禾费衍射的调制。这里(图 12.3)

---

## 第 1404 页

[Source visual] 光学（第五版）重排版.pdf: 图12.3一个经过滤波的热光源照明一对小孔。最后得到的辐照度条纹由部分相干的准单色光生成
Context: 1403 与以前不同的是，图中的辐照度条纹仿佛是“浮”在 $I = 0$ 线之上。它们不是像在前面研究过的理想化情形（如图9.17）中那样从零（黑暗）出发，那里假设照明是完全相于的。这里的图中的每个辐照度峰仍和以前一样处于衍射包络之下，但是每个峰比以前矮了；条纹显得没有以前清晰（黑带消失了）。

由于相于性理论都是讨论条纹的，我们说现在光场只是部分相干。

图12.3一个经过滤波的热光源照明一对小孔。最后得到的辐照度条纹由部分相干的准单色光生成

与以前不同的是，图中的辐照度条纹仿佛是“浮”在 $I = 0$ 线之上。它们不是像在前面研究过的理想化情形（如图9.17）中那样从零（黑暗）出发，那里假设照明是完全相于的。这里的图中的每个辐照度峰仍和以前一样处于衍射包络之下，但是每个峰比以前矮了；条纹显得没有以前清晰（黑带消失了）。由于相于性理论都是讨论条纹的，我们说现在光场只是部分相干。

在远处的孔径平面上的光场（简略地画在图12.4中）可以看成是一大堆独立的电磁平面波，每个波发源于光源上的一点。从光源的中心射出这样的一个子波，行经中心轴，垂直到达孔径，最后形成熟悉的（图9.

从光源的中心射出这样的一个子波，行经中心轴，垂直到达孔径，最后形成熟悉的（图9.14）杨氏条纹系统，虽然不是很清晰。但是现在有许多互不关联的波以多个方向照到孔径屏幕上，每一个都射出一个余弦平方条纹图样。每一个都侧向有一点移动，移动多少取决于角度θ，它们在观察平面 $\Sigma _ { o }$ 上都重叠在一起。我们想要能够知道，由这一大堆电磁子波引起的辐照度分布是什么样子，它如何依赖于热光源的大小、形状和位置。

---

## 第 1405 页

[Source visual] 光学（第五版）重排版.pdf: 图 12.4 点光源 S、 $\mathrm { S } '$ 和 $\mathrm { S } ^ { \ast }$ 经过杨氏双孔装置产生的辐照度条纹
Context: 1404 为了使事情一开始就得到简化，假设只存在两个光源点： $S ^ { \prime }$ 处于扩展光源的外缘，而S处于其中心。光源点S生成一幅以其在P点的零阶极大值为中心的余弦平方于涉图样。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 取 $S ^ { \prime }$ 和S起初离得很近。在图12.5a中忽略衍射，两组组分条纹几乎重叠，峰和峰叠在一起，得出一组明亮的、非常确定的图样，这组图样“浮”在 $I = 0$ 轴上。将 $S ^ { \prime }$ 横向移动离开S，将会把 $P ^ { \prime }$ 移动离开 $P$ ，并且两组余弦平方辐照度图样将进一步彼此分开。我们实际看到的最终的条纹（这一叠加的结果），将变得更不清晰，直到 $S ^ { \prime }$ 产生的辐照度峰刚好填上S产生的辐照度谷（图12.5c)。于是两组组成条纹便融合在一起，消失为一片均匀的光(见习题12.2)。

[图像描述] part08_e98c9b434fd6eecee287c5efbe191e969eea2993476833a3fb31018c5e0495e9.jpg

该图为两组正弦波形叠加示意图。上方为振幅较大的主波，下方为振幅较小的次波，两者同频同相位。叠加后形成包络线，整体波形呈现周期性振荡。图中无坐标轴、刻度、公式或文字标注。此图用于直观演示波的叠加原理，教学上强调同频同相波叠加后振幅相加，体现相干波的干涉现象，属于物理教学中的基础示意图。

光源点S生成一幅以其在P点的零阶极大值为中心的余弦平方于涉图样。而$S ^ { \prime }$ 生成的辐照度图样的中心则在从 $S ^ { \prime }$ 到 $P ^ { \prime }$ 的直线上（这里 $\mathrm { m } { = } 0 )$ ，它的亮带与此直线的角距离等于 $\theta _ { m } = m \overline { { \lambda } } _ { 0 } / a$ $P ^ { \prime }$ 的位置由 $S ^ { \prime }$ 的位置决定。这两个光源点彼此独立；来自它们的电磁波不能持续发生干涉。它们分别产生的各组组分辐照度条纹简单地堆在 $\Sigma _ { o }$ 上（图12.5)。

5c)。于是两组组成条纹便融合在一起，消失为一片均匀的光(见习题12.2)。这个极端条件在何处达到可以用来定义光的相干性，我们的分析一部分也是为了这个目的。 光学（第五版）

图 12.4 点光源 S、 $\mathrm { S } '$ 和 $\mathrm { S } ^ { \ast }$ 经过杨氏双孔装置产生的辐照度条纹

为了使事情一开始就得到简化，假设只存在两个光源点： $S ^ { \prime }$ 处于扩展光源的外缘，而S处于其中心。光源点S生成一幅以其在P点的零阶极大值为中心的余弦平方于涉图样。而$S ^ { \prime }$ 生成的辐照度图样的中心则在从 $S ^ { \prime }$ 到 $P ^ { \prime }$ 的直线上（这里 $\mathrm { m } { = } 0 )$ ，它的亮带与此直线的角距离等于 $\theta _ { m } = m \overline { { \lambda } } _ { 0 } / a$ $P ^ { \prime }$ 的位置由 $S ^ { \prime }$ 的位置决定。这两个光源点彼此独立；来自它们的电磁波不能持续发生干涉。它们分别产生的各组组分辐照度条纹简单地堆在 $\Sigma _ { o }$ 上（图12.5)。

取 $S ^ { \prime }$ 和S起初离得很近。

5)。

取 $S ^ { \prime }$ 和S起初离得很近。在图12.5a中忽略衍射，两组组分条纹几乎重叠，峰和峰叠在一起，得出一组明亮的、非常确定的图样，这组图样“浮”在 $I = 0$ 轴上。将 $S ^ { \prime }$ 横向移动离开S，将会把 $P ^ { \prime }$ 移动离开 $P$ ，并且两组余弦平方辐照度图样将进一步彼此分开。我们实际看到的最终的条纹（这一叠加的结果），将变得更不清晰，直到 $S ^ { \prime }$ 产生的辐照度峰刚好填上S产生的辐照度谷（图12.5c)。于是两组组成条纹便融合在一起，消失为一片均匀的光(见习题12.2)。这个极端条件在何处达到可以用来定义光的相干性，我们的分析一部分也是为了这个目的。

---

## 第 1406 页

[Source visual] 光学（第五版）重排版.pdf: 图12.5两组理想化的辐照度条纹的重叠显示出，随着它们的相位差得越来越多，它们变得越来越不 清晰
Context: 1405 两个子波，一个从S经 $S _ { 2 }$ 到 $\mathrm { P }$ ，另一个从S经 $S _ { 1 }$ 到P，同相到达，产生一个传统的余弦平方辐照度图样，其极大值在P点。现在假设 $S ^ { \prime }$ 碰巧处于这样的位置，使 $P ^ { \prime }$ 位于这个 $( S ^ { \prime }$ 的）辐照度图样的一个极小值上。

$S ^ { \prime }$ 在 $P ^ { \prime }$ 点产生的极大值这时刚好与 S 在这一点产生的极小值叠合。实际上，S的所有极小值这时将与 $S ^ { \prime }$ 的所有极大值重叠，完全洗掉最终的条纹系统（图12.5c）。为使此事发生，我们需要两组光场（电磁场）子波的相对相位差等于奇数倍π弧度。即，从S经 $S _ { 2 }$ 到 $\mathrm { P }$ 的子波，与从S经 $S _ { 1 }$ 到P的子波，同相到达P，正如从 $S ^ { \prime }$ 经 $S _ { 2 }$ 到 $\mathrm { P }$ 的子波，与从 $S ^ { \prime }$ 经

图12.5两组理想化的辐照度条纹的重叠显示出，随着它们的相位差得越来越多，它们变得越来越不 清晰

两个子波，一个从S经 $S _ { 2 }$ 到 $\mathrm { P }$ ，另一个从S经 $S _ { 1 }$ 到P，同相到达，产生一个传统的余弦平方辐照度图样，其极大值在P点。现在假设 $S ^ { \prime }$ 碰巧处于这样的位置，使 $P ^ { \prime }$ 位于这个 $( S ^ { \prime }$ 的）辐照度图样的一个极小值上。 $S ^ { \prime }$ 在 $P ^ { \prime }$ 点产生的极大值这时刚好与 S 在这一点产生的极小值叠合。实际上，S的所有极小值这时将与 $S ^ { \prime }$ 的所有极大值重叠，完全洗掉最终的条纹系统（图12.5c）。为使此事发生，我们需要两组光场（电磁场）子波的相对相位差等于奇数倍π弧度。

5c）。为使此事发生，我们需要两组光场（电磁场）子波的相对相位差等于奇数倍π弧度。即，从S经 $S _ { 2 }$ 到 $\mathrm { P }$ 的子波，与从S经 $S _ { 1 }$ 到P的子波，同相到达P，正如从 $S ^ { \prime }$ 经 $S _ { 2 }$ 到 $\mathrm { P }$ 的子波，与从 $S ^ { \prime }$ 经 $S _ { 1 }$ 到P的子波同相到达 $\mathrm { P }$ 一样。但是，不论两个电磁子波在P点的相位是多少，它们在 $P ^ { \prime }$ 点的相位必须差半个波长。这使得组分辐照度图样产生一个半波相对移动，将 $S ^ { \prime }$ 的每个极大值放在S的每个极小值上，反之亦然。

为了做到这一点，重新考察图12.4 并注意到，一个沿着中心 SP轴行进到达 $\Sigma _ { a }$ 的平面波，与一个沿 $S ^ { \prime } P ^ { \prime }$ 轴行进的平面波有一夹角θ。

从 $S ^ { \prime }$ 到 $P ^ { \prime }$ 的光程比从 S到P的光程要长a sinθ。随着θ变小， $S ^ { \prime }$ 趋近 S, a sin θ 趋于零。要使 P 点和 $P ^ { \prime }$ 点的电磁子波的相位彼此差π， a sin θ必须等于 $\lambda _ { 0 } / 2$ (或其奇数倍)。角度小时， $\sin \theta \approx \theta$ ，当 $\theta \approx \overline { { \lambda } } _ { 0 } / 2 a$ 时条纹消失。或更普遍地、更理想地说，当 $\theta \approx \left( m + \textstyle { \frac { 1 } { 2 } } \right) \overline { { \lambda } } _ { 0 } / a$ 时条纹消失，其中 $m = 0 , 1 , 3 , \cdots$ 。一旦最终条纹消失后，若继续将 $S ^ { \prime }$ 移动离开S，两个组成辐照度分布将再次彼此趋近，条纹将理想地再次出现，只是可能模糊一些。

让我们把以上结果应用到一个大小为 $d _ { s }$ 的线光源上，如图10.

让我们把以上结果应用到一个大小为 $d _ { s }$ 的线光源上，如图10.4中的线光源，但是组成它的点光源现在不是相干光源。在图12.4中取此光源从 $S ^ { \prime }$ 延伸到 $S ^ { \prime \prime }$ 。换种方式，也可考虑$\Sigma _ { S }$ 平面（垂直于页面）上的一个狭缝光源，其宽度为 $S ^ { \prime } S ^ { \prime \prime }$ 。正如 $S ^ { \prime }$ 和 S 在位置恰当时二者组成一个协调的对偶同时起作用，使它们单独产生的两组组成条纹变得模糊不清，也可以想象同样的过程沿着线光源逐点发生。于是，想象 $S ^ { \prime }$ 和S处于这样的位置，它们单个产生的条纹重叠在一起并消失。将一个点光源放在这条线上并刚好在 $S ^ { \prime }$ 之下，将另一个刚好放在S之下。

将一个点光源放在这条线上并刚好在 $S ^ { \prime }$ 之下，将另一个刚好放在S之下。这两个点光源也组成协调的对偶，它们单独在 $\Sigma _ { o }$ 上产生的条纹也将被洗掉。对于这条线上协调的点光源对偶，直到刚好在S上及刚好在 $S ^ { \prime \prime }$ 上的一对，情况都是如此。安排 $S ^ { \prime }$ 和 $S$ ，使它们的余弦平方辐照度条纹模糊掉，已足以让整条线光源上每个微细的点光源（除了一个）产生的组分条纹模糊。显然，若让线光源垂直于图的平面（平行于矩形孔径）移动，它就变成一个有限宽度为 $S ^ { \prime } S ^ { \prime \prime }$ 的狭缝光源，上面的论据仍然成立；条纹依然消失。当条纹消失为一片多少均匀的光斑时，光源狭缝张一个角度 $\theta _ { s } = 2 \theta$ ，因此

---

## 第 1407 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\theta _ { s } \approx \overline { { \lambda } } _ { 0 } / a\tag{12.1}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A _ { c } \approx \frac { l ^ { 2 } \overline { { \lambda } } _ { 0 } ^ { 2 } } { A _ { s } }\tag{12.3}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
d _ { c } \approx \frac { 5 0 0 \times 1 0 ^ { - 9 } \mathrm { m } } { 9 . 3 0 \times 1 0 ^ { - 3 } \mathrm { r a d } } \approx 5 . 4 \times 1 0 ^ { - 5 } \mathrm { m }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
A _ { c } \approx ( \overline { { \lambda } } _ { 0 } / \theta _ { s } ) ^ { 2 }\tag{12.2}
$$

$$
\theta _ { s } \approx \overline { { \lambda } } _ { 0 } / a\tag{12.1}
$$

要能清晰观察到条纹，在孔径平面上看，光源张的角度必须比 $\theta _ { s }$ 小得多。

一个圆形的热光源，假设它有均匀的辐照度（图12.4)，再次照亮两个针孔，针孔相隔距离 $a$ 。光源的线大小为 $d _ { s }$ ，经过滤波，因此发射平均真空波长为 $\overline { { \lambda } } _ { 0 }$ 的光。想象一个被照明的圆形区域，直径 $d _ { c } \approx a$ ，投影到 $\Sigma _ { a }$ 上，刚刚围着两个孔，这样 $d _ { c } \approx \overline { { \lambda } } _ { 0 } / \theta _ { s }$ 。小于 $d _ { c }$ 的孔径间隔将产生看得越来越清楚的条纹。因此，可以把 $d _ { c }$ 叫做横向相干距离，尽管我们的分析相当粗糙。

因此，可以把 $d _ { c }$ 叫做横向相干距离，尽管我们的分析相当粗糙。后面将讨论有关相于性理论的一种经过改进的处理，范西特-泽尼克定理和爱里衍射图样。它证实了当 $d _ { c } = 1 . 2 2 \overline { { \lambda } } _ { 0 } / \theta _ { s }$ 时条纹首次消失。 $\Sigma _ { a }$ 上被照亮的圆的直径为 $d _ { c }$ ，它的面积的数量级

$$
A _ { c } \approx ( \overline { { \lambda } } _ { 0 } / \theta _ { s } ) ^ { 2 }\tag{12.2}
$$

可以叫做相于面积（虽然即将考虑它的一个更实用一些的定义）。

2}
$$

可以叫做相于面积（虽然即将考虑它的一个更实用一些的定义）。若光源到孔径的距离为1，并且若把光源的面积 $A _ { \varepsilon }$ 简单地近似为 $d _ { s } ^ { 2 }$ ，请读者当作一个习题证明，相干面积的另一种表述是

$$
A _ { c } \approx \frac { l ^ { 2 } \overline { { \lambda } } _ { 0 } ^ { 2 } } { A _ { s } }\tag{12.3}
$$

随着离光源的距离（1）增大，相于面积增大。这是因为 $\Sigma _ { s }$ 离孔径屏幕越远，每个非相于点光源照它的光束就越窄一并且它们的组成条纹集互相隔开越少。换句话说，星星射来的光线以很小的张角射到仪器上，它们的余弦平方图样近乎峰叠峰式地叠在一起。随着光从光源传播得越远，即随着光趋于准直，相于性增大。

随着光从光源传播得越远，即随着光趋于准直，相于性增大。这是为什么通过两个离得近的针孔观看远处的街灯能够看见杨氏条纹的原因—请试试看。这也是一般不好说一个光源是相于或部分相于的原因；只有光是相于的或非相于的。

这里对横向相干长度作一些提醒是合适的，因为它基本上是一个人为的概念。不论这个概念多么有用，用时必须小心。首先它只是一个数量级大小，我们有多种方法得出它，不论孔径之一是否在中心轴上，还是这个轴在两个孔的中间，都可以引出别种表述，甚至有成倍的差异。得知对于不同形状的孔径变化还会更大，有些作者宁可用更大的面积，取 $d _ { c } = 1 .

得知对于不同形状的孔径变化还会更大，有些作者宁可用更大的面积，取 $d _ { c } = 1 . 2 2 \overline { { \lambda } } _ { 0 } / \theta _ { s }$ 为相于面积的“半径”而不是它的直径。

例题 12.1

在地球表面，太阳张的角度为0.533°。设我们对太阳光过滤，只让波长为500nm的准单色光通过，并且想要观察杨氏双针孔条纹。两个小孔最多可以相隔多远？

解：用 $d _ { c } = \overline { { \lambda } } _ { 0 } / \theta _ { \mathrm { s } }$ ，这里 $\theta _ { \mathrm { s } } = 0 . 5 3 3 ^ { \circ } = 9 . 3 0 \times 1 0 ^ { - 3 } \mathrm { r a d }$

$$
d _ { c } \approx \frac { 5 0 0 \times 1 0 ^ { - 9 } \mathrm { m } } { 9 . 3 0 \times 1 0 ^ { - 3 } \mathrm { r a d } } \approx 5 .

3 0 \times 1 0 ^ { - 3 } \mathrm { r a d } } \approx 5 . 4 \times 1 0 ^ { - 5 } \mathrm { m }
$$

小孔的间隔应当小于大约 $5 4 \mu m$ o

---

## 第 1408 页

[Source visual] 光学（第五版）重排版.pdf: 图12.6（a）小的均匀光源生成的高反衬度条纹； （b）更大的均匀光源生成的反衬度较低的条纹
Context: 光学（第五版）

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: 图12.6是图解式的总结：单个条纹的宽度与两孔中心到中心的距离成反比（9.3.1节）。最后的带条纹的光斑的总体大小反比于每个孔的大小尺度（10.2.5节）。可从图12.6a看到，一个小热光源如何产生一幅清晰的辐照度图样——亮带和暗带。移动过的组分条纹（图中示出两组）受到单个孔的夫琅禾费衍射包络的调制。最后得出的条纹稍稍“浮”在I=0轴上。反之，一个大光源（图12.6b）产生不清晰的最终条纹，随着辐照度的扩展受到一个更矮的包络调制。极亮和极暗混在一起，几乎成为一片均匀。

[图像描述] part08_d35f91670188a4664bcca9c9eaad61203f20b8fb4a9e75a89cd945e996c8b3f3.jpg

该图为示意图，展示“小星”（点源）的光干涉条纹。图中实线为高反衬度条纹，由虚线（背景噪声）叠加而成，呈现周期性振荡。右上角插图显示对应的空间干涉图样，为明暗相间的同心环状条纹。该图用于说明：当光源（小星）尺寸远小于干涉条纹尺度时，其衍射光场叠加形成清晰干涉峰，而背景噪声（虚线）被抑制，从而获得高信噪比条纹。教学意义在于阐释光学干涉中光源尺寸与条纹对比度的关系。图中标注文字：(a)、小星、高反衬度条纹。

极亮和极暗混在一起，几乎成为一片均匀。剩下的暗淡条纹“浮”在I=0轴上很高的地方。

图12.6是图解式的总结：单个条纹的宽度与两孔中心到中心的距离成反比（9.3.1节）。最后的带条纹的光斑的总体大小反比于每个孔的大小尺度（10.2.5节）。可从图12.6a看到，一个小热光源如何产生一幅清晰的辐照度图样——亮带和暗带。移动过的组分条纹（图中示出两组）受到单个孔的夫琅禾费衍射包络的调制。最后得出的条纹稍稍“浮”在I=0轴上。反之，一个大光源（图12.6b）产生不清晰的最终条纹，随着辐照度的扩展受到一个更矮的包络调制。极亮和极暗混在一起，几乎成为一片均匀。剩下的暗淡条纹“浮”在I=0轴上很高的地方。



图12.6（a）小的均匀光源生成的高反衬度条纹；
（b）更大的均匀光源生成的反衬度较低的条纹

---

## 第 1409 页

[Source visual] 光学（第五版）重排版.pdf: 图12.7来自热光源的衍射。这个图只画了散布在孔径屏幕上的许多个组分夫琅禾费衍射图样中的两个
Context: 如果光源小孔只由向前方行进的平面波照明（图10.2b），它将在一个圆锥内再发射子波，从而将夫琅禾费图样投射到远处的孔径屏上。它的主衍射峰将张一个大 角度 $\theta = \overline { { \lambda } } _ { 0 } / b$ ，这里 $b = d _ { s }$ 。显然，当 $d _ { s }$ 小时，θ大，杨氏实验的两个小孔将被相干照明，并生成余弦平方条纹。

这些容易观察到（图9.10）。

12.2.1 衍射和消失的条纹

让我们回到这种状况：来自有限大小热光源的光场是非相干光，条纹消失。这时，把光源当作有限大小的孔径所产生的衍射图样，似乎应当与余弦平方图样被洗掉有某种关系。由于产生这些条纹的光来自这个光源，而加宽光源使条纹的品质降级，这句话表面看来不是没有道理。的确，有一个很有用的表述，叫做范西特-泽尼克定理，专门讲述这一关系，我们很快就要讲到它。这个定理是高度数学的，并且有些晦涩难解，因此我们现在先打基础，以后会有回报的。

在图12.7 中屏幕 $\Sigma _ { s }$ 的左边，有一光源供给经过滤波的热光。光源屏幕上有一小孔，直径为 $d _ { s }$ ，它起着扩展光源的作用，照亮一套与图12.3很相像的杨氏实验装备。

3很相像的杨氏实验装备。可以再次把从小孔流来的光想象为一大群平面波，来自各个不同的方向一这在前面已讨论过好几次了。它们是照亮两个孔径的电磁子波，给出余弦平方条纹。

如果光源小孔只由向前方行进的平面波照明（图10.2b），它将在一个圆锥内再发射子波，从而将夫琅禾费图样投射到远处的孔径屏上。它的主衍射峰将张一个大

图12.7来自热光源的衍射。这个图只画了散布在孔径屏幕上的许多个组分夫琅禾费衍射图样中的两个

角度 $\theta = \overline { { \lambda } } _ { 0 } / b$ ，这里 $b = d _ { s }$ 。显然，当 $d _ { s }$ 小时，θ大，杨氏实验的两个小孔将被相干照明，并生成余弦平方条纹。这些容易观察到（图9.10）。

这些容易观察到（图9.10）。

以别的角度投射到光源小孔的平面波，又在孔径屏上生成衍射图样，这些图样成比例地移离中心轴。但每个宽的中心衍射峰仍将照明双孔中的两个孔，这才是重要的。在这个节骨眼上，只要 $d _ { s }$ 小，仍然有第9章讨论过的杨氏实验。

再次考虑沿中心轴方向的平面波，但这一次假设光源孔宽了，因此θ减小，中心衍射峰变窄，直到它的宽度刚刚等于a， $\Sigma _ { a }$ 上两个孔相隔的距离。当衍射图样中位于中央峰两侧（间距为a）的第一极小 $( m = \pm 1$ ）重叠在两个孔上时，此前产生的杨氏条纹必定消失。这时简单地没有来自这个中央平面波的光到达 $\Sigma _ { a }$ 上的随便哪个孔。

这时简单地没有来自这个中央平面波的光到达 $\Sigma _ { a }$ 上的随便哪个孔。那么，这个光源发出的所有别的平面波又怎样呢？它们生成完全一样的夫琅禾费图样，但是稍许移动离开中心轴一些。

---

## 第 1410 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { V } ( \vec { r } ) = \frac { 2 \sqrt { C } I _ { 2 } } { ( C + 1 ) I _ { 2 } } = \frac { 2 \sqrt { C } } { C + 1 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I = I _ { 1 } + I _ { 2 } + 2 \sqrt { I _ { 1 } I _ { 2 } } \cos \delta
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { \mathrm { m i n } } = I _ { 1 } + I _ { 2 } - 2 \sqrt { I _ { 1 } I _ { 2 } }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { V } ( \vec { r } ) \equiv \frac { I _ { \mathrm { m a x } } - I _ { \mathrm { m i n } } } { I _ { \mathrm { m a x } } + I _ { \mathrm { m i n } } }\tag{12.4}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I _ { \operatorname* { m a x } } = I _ { 1 } + I _ { 2 } + 2 \sqrt { I _ { 1 } I _ { 2 } }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { V } ( \vec { r } ) = \frac { I _ { \mathrm { m a x } } - I _ { \mathrm { m i n } } } { I _ { \mathrm { m a x } } + I _ { \mathrm { m i n } } } = 2 \frac { \sqrt { I _ { 1 } I _ { 2 } } } { \left( I _ { 1 } + I _ { 2 } \right) }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathcal { V } ( \vec { r } ) = \frac { 2 I _ { 0 } } { 2 I _ { 0 } } = 1 . 0
$$

虽然每个这样的峰都将相似地照亮至少一个孔（如图12.7中的 $S _ { 2 }$ )，但若它照亮了这个孔就一定照不到另一个孔（如图12.7中的 $S _ { 1 }$ )。这意味着，不能到达 $\Sigma _ { a }$ 上两个孔的光是非相干光，杨氏条纹将会消失。如果使光源更宽，当微弱的二级衍射极大同时到达两个孔时，条纹将会暗淡地重现。

很普遍地，在热光源的一个特定表示在一个空间区域里生成的远场衍射图样，与这个光源发出的在同一区域里的光的相干性之间，应当有一个关系（范西特-泽尼克定理讨论的正是这个关系)。

12.3 可见度

干涉量度系统产生的条纹的质量可以用可见度V定量描述。

12.3 可见度

干涉量度系统产生的条纹的质量可以用可见度V定量描述。它是迈克耳孙最先提出的，其定义为

$$
\mathcal { V } ( \vec { r } ) \equiv \frac { I _ { \mathrm { m a x } } - I _ { \mathrm { m i n } } } { I _ { \mathrm { m a x } } + I _ { \mathrm { m i n } } }\tag{12.4}
$$

它等同于（11.89）式中的调制度。这里 $I _ { m a x }$ 和 $I _ { m i n }$ 分别是条纹系统中的极大和相邻的极小对应的辐照度。

例题 12.2

回到对两个点源引起的干涉的讨论（9.14）式，证明这时可见度的最大可能值为1.0。这在何时发生？何时可见度为零？

解（9.14）式为

$$
I = I _ { 1 } + I _ { 2 } + 2 \sqrt { I _ { 1 } I _ { 2 } } \cos \delta
$$

它有一个极大值

$$
I _ { \operatorname* { m a x } } = I _ { 1 } + I _ { 2 } + 2 \sqrt { I _ { 1 } I _ { 2 }

_ { \operatorname* { m a x } } = I _ { 1 } + I _ { 2 } + 2 \sqrt { I _ { 1 } I _ { 2 } }
$$

和极小值

$$
I _ { \mathrm { m i n } } = I _ { 1 } + I _ { 2 } - 2 \sqrt { I _ { 1 } I _ { 2 } }
$$

于是两个理想光源产生的可见度为

$$
\mathcal { V } ( \vec { r } ) = \frac { I _ { \mathrm { m a x } } - I _ { \mathrm { m i n } } } { I _ { \mathrm { m a x } } + I _ { \mathrm { m i n } } } = 2 \frac { \sqrt { I _ { 1 } I _ { 2 } } } { \left( I _ { 1 } + I _ { 2 } \right) }
$$

假设 $I _ { 1 } = C I _ { 2 }$ ，其中C是一个数，于是

$$
\mathcal { V } ( \vec { r } ) = \frac { 2 \sqrt { C } I _ { 2 } } { ( C + 1 ) I _ { 2 } } = \frac { 2 \sqrt { C } } { C + 1 }
$$

容易看到，这个峰在C=1，或 $I _ { 1 } = I _ { 2 } = I _ { 0 }$ ，由此

$$
\mathcal { V } (

$I _ { 1 } = I _ { 2 } = I _ { 0 }$ ，由此

$$
\mathcal { V } ( \vec { r } ) = \frac { 2 I _ { 0 } } { 2 I _ { 0 } } = 1 . 0
$$

---

## 第 1411 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I ( Y ) = A \int _ { - w / 2 } ^ { + w / 2 } \cos ^ { 2 } \left[ { \frac { a \pi } { s \lambda } } ( Y - Y _ { 0 } ) \right] d Y _ { 0 }
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I = 4 I _ { 0 } \cos ^ { 2 } \left( \frac { Y a \pi } { s \lambda } \right)\tag{12.5}
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\mathrm { d } I = A \mathrm { d } Y _ { 0 } \cos ^ { 2 } \left[ { \frac { a \pi } { s \lambda } } ( Y - Y _ { 0 } ) \right]
$$

当 $I _ { m a x } = I _ { m i n }$ ，即，当条纹消失，回到一片均匀的光场，可见度为零。显然，观察杨氏条纹的最佳装置要求两个孔受到完全同样的照明， $I _ { 1 } = I _ { 2 }$ 0

如果我们做杨氏实验，可以再次改变两孔的间距或初级准单色热光源的大小，测量V随之的变化，把这些变化与相干性概念更正式地联系起来。依靠图12.8的帮助，可以导出通量密度分布的解析表达式 $\textcircled{1}$ 。用透镜L更有效地定位条纹图样，即，使有限大小针孔衍射的光锥更完全地交叠在 $\Sigma _ { o }$ 平面上。从9.3节得知，位于中央轴上的点光源 $\mathrm { S } '$ 会产生下式给出的通常图样：

$$
I = 4 I _ { 0 } \cos ^ { 2 } \left( \frac { Y a \pi } { s \lambda } \right)\tag{12.

5}
$$

相仿地，位于垂直于 $\overline { { S _ { 1 } S _ { 2 } } }$ 的直线上、在 $S ^ { \prime }$ 的上方或下方的点光源，会产生相同的直带条纹系统，在平行于条纹的方向上稍有移动。因此把点光源 $S ^ { \prime }$ 换成一个不相于的线光源（垂直于画面），实际上只是增加可用的光量。这一点我们大概已经知道了。相反，一个离轴点光源（如 $S ^ { \prime \prime }$ ）将产生一个以 $P ^ { \prime \prime }$ 为中心的图样， $P ^ { \prime \prime }$ 是没有孔屏时 $S ^ { \prime \prime }$ 在 $\Sigma _ { 0 }$ 上的像点。 $S ^ { \prime \prime }$ 发出的一个“球面”子波聚焦在 $P ^ { \prime \prime }$ 点；因此从 $S ^ { \prime \prime }$ 到 $P ^ { \prime \prime }$ 的所有光线走过相等的光程，所以干涉一定是相长干涉；换句话说，中心极大值出现在 $P ^ { \prime \prime }$ 点。

光程差 $\overline { { S _ { 1 } P ^ { \prime \prime } - S _ { 2 } P ^ { \prime \prime } } }$ 是位移P'P"的原因。因此， $S ^ { \prime \prime }$ 产生的条纹系统与 $S ^ { \prime }$ 产生的条纹系统全同，但相对于后者有一移动 $\overline { { P ^ { \prime } P ^ { \prime \prime } } }$ 。由于这些点光源是非相于的，在 $\Sigma _ { 0 }$ 上它们的辐照度相加而不是场振幅相加。

一个宽的准单色热光源，具有矩形孔径，宽度为b，它产生的图样可以通过求一个平行于S₁1S2的“非相干”连续线光源产生的辐照度来决定。注意，在图12.8b中，变量 $Y _ { 0 }$ 描述没有孔径平面时光源的像上任何一点的位置。在有 $\Sigma _ { a }$ 出现时，线光源的每个微分元都将贡献一个条纹系统，以它自己的像点为中心，它在 $\Sigma _ { o }$ 上离原点的距离为 $Y _ { 0 }$ 。

此外，它对通量密度图样的贡献d正比于微分线元，或更方便地说，正比于线元在 $\Sigma _ { o }$ 上的像 $d Y _ { 0 }$ 。于是，用（9.31）式， $d Y _ { 0 }$ 对总辐照度的贡献为

$$
\mathrm { d } I = A \mathrm { d } Y _ { 0 } \cos ^ { 2 } \left[ { \frac { a \pi } { s \lambda } } ( Y - Y _ { 0 } ) \right]
$$

其中A是适当的常数。这个式子与（12.5）式相似，是由小段光源产生的、以 $Y _ { 0 }$ 为中心的小辐照度的一个完整的条纹系的表示式。这一小段光源的像对应于 $Y _ { 0 }$ 处的 $d Y _ { 0 }$ 。

这一小段光源的像对应于 $Y _ { 0 }$ 处的 $d Y _ { 0 }$ 。对线光源的像的大小 $\mathrm { w }$ 积分，我们便有效地对光源积分，得到全部图样：

$$
I ( Y ) = A \int _ { - w / 2 } ^ { + w / 2 } \cos ^ { 2 } \left[ { \frac { a \pi } { s \lambda } } ( Y - Y _ { 0 } ) \right] d Y _ { 0 }
$$

经过一些直接的三角函数运算后，它变为

---

## 第 1412 页

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
I ( Y ) = { \frac { A w } { 2 } } + { \frac { A } { 2 } } { \frac { s \lambda } { a \pi } } \sin \left( { \frac { a \pi } { s \lambda } } w \right) \cos \left( 2 { \frac { a \pi } { s \lambda } } Y \right)
$$

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\frac { I ( Y ) } { \bar { I } } = 1 + \left( \frac { \sin a \pi w / s \lambda } { a \pi w / s \lambda } \right) \cos \left( 2 \frac { a \pi } { s \lambda } Y \right)\tag{12.6}
$$

[Source visual] 光学（第五版）重排版.pdf: 图12.8用一个扩展的狭缝光源做的杨氏实验。（e）简单表示具有同样空间频率的移动条纹如何重叠和组合，生成具有同样空间频率但可见度降低的净扰动（见图7.9）。

[Source visual] 光学（第五版）重排版.pdf: Source figure
Context: $$
\frac { I ( Y ) } { \bar { I } } = 1 + \operatorname { s i n c } \left( \frac { a \pi w } { s \lambda } \right) \cos \left( 2 \frac { a \pi } { s \lambda } Y \right)\tag{12.7}
$$

9）。（f）表示随着可见度减小（从上到下）条纹看起来的模样
Context: 1411 $$
I ( Y ) = { \frac { A w } { 2 } } + { \frac { A } { 2 } } { \frac { s \lambda } { a \pi } } \sin \left( { \frac { a \pi } { s \lambda } } w \right) \cos \left( 2 { \frac { a \pi } { s \lambda } } Y \right)
$$

图12.8用一个扩展的狭缝光源做的杨氏实验。（e）简单表示具有同样空间频率的移动条纹如何重叠和组合，生成具有同样空间频率但可见度降低的净扰动（见图7.9）。（f）表示随着可见度减小（从上到下）条纹看起来的模样

$$
I ( Y ) = { \frac { A w } { 2 } } + { \frac { A } { 2 } } { \frac { s \lambda } { a \pi } } \sin \left( { \frac { a \pi } { s \lambda } } w \right) \cos \left( 2 { \frac { a \pi } { s \lambda } } Y \right)
$$

辐照度围绕着平均值 $\overline { { I } } = A w / 2$ 振荡，平均值随w增大，而w又随光源狭缝的宽度增大。因此

$$
\frac { I ( Y ) } { \bar { I } } = 1 + \left( \frac { \sin a \pi w / s \lambda } { a \pi w / s \lambda } \right) \cos \left( 2 \frac { a \pi } { s \lambda } Y \right)\tag{12.

6}
$$

或

$$
\frac { I ( Y ) } { \bar { I } } = 1 + \operatorname { s i n c } \left( \frac { a \pi w } { s \lambda } \right) \cos \left( 2 \frac { a \pi } { s \lambda } Y \right)\tag{12.7}
$$

由此可得，相对辐照度的极值由下式给出：
