# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 3/14 部分

---

## 第 102 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } { \boldsymbol { y } } ( t ) } { \mathrm { d } t } } + 2 { \boldsymbol { y } } ( t ) = { \boldsymbol { x } } ( t )\tag{2.136}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = x ( t ) * \delta ( t )\tag{2.133}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.33 由式(2.135)定义的信号 $r _ { \Delta } ( t )$
Context: 那么 $r _ { \Delta } ( t )$ 就如图2.33所示 $\mathit { \Pi } _ { \circ }$ 若将 $\delta ( t )$ 解释为 $\delta _ { \Delta } \left( t \right)$ 在$\Delta {  } 0$ 下的极限，那么由于式(2.134)， $\boldsymbol { r } _ { \Delta } \left( t \right)$ $\Delta \to 0$ 时的极限也一定是一个单位冲激。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = y \left( t _ { 0 } \right) + \int _ { t _ { 0 } } ^ { t } \left[ b x ( \tau ) - a y ( \tau ) \right] \mathrm { d } \tau\tag{2.132}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\delta ( t ) = \delta ( t ) * \delta ( t )\tag{2.134}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
r _ { \Delta } ( t ) = \delta _ { \Delta } ( t ) * \delta _ { \Delta } ( t )\tag{2.135}
$$

134)， $\boldsymbol { r } _ { \Delta } \left( t \right)$ $\Delta \to 0$ 时的极限也一定是一个单位冲激。同样，还能证明 $r _ { \Delta } \left( \mathbf { \nabla } _ { t } \right)$ \* $\boldsymbol { r } _ { \Delta } ( t )$ 或者 $r _ { \Delta } \left( \mathit { t } \right) \ * \delta _ { \Delta } \left( \mathit { t } \right)$ 等在 $\Delta \to 0$ 时都是单位冲激！由此可见，如果将单位冲激定义为某信号的极

$$
y ( t ) = y \left( t _ { 0 } \right) + \int _ { t _ { 0 } } ^ { t } \left[ b x ( \tau ) - a y ( \tau ) \right] \mathrm { d } \tau\tag{2.132}
$$

式(2.132)清楚地表明： $\cdot y ( t )$ 的表征要求有一个初始条件，即 $\gamma ( t _ { 0 } )$ 值，这个值就是积分器在 $t _ { 0 }$ 时刻存储的值。

尽管我们只是说明了最简单的一阶微分和差分方程的方框图构成，但是对高阶系统同样可以构成这样的方框图表示，这些都对系统的直观认识和各种可能的实现提供了有价值的启示。习题2.58和习题2.60将给出高阶系统方框图实现的例子。

2.

习题2.58和习题2.60将给出高阶系统方框图实现的例子。

2.5 奇异函数

这一节将从另一角度来审视连续时间单位冲激函数，以便对这一重要的理想化信号得到进一步的认识，并据此介绍一组与之相关的称为奇异函数(singularityfunction)的信号。特别是在1.4.2节中曾提到，一个连续时间单位冲激可以看成一个脉冲的理想化，它的持续期“足够短”，以至于它的形状和持续期已不具有任何实际意义；也就是说，就所关心的任何特定线性时不变系统的响应来说，在这个脉冲下的全部面积可认为是瞬间已经加上的。

这一节首先给出一个具体的例子来说明这是什么意思，然后利用这个例子的意义来说明单位冲激和其他奇异函数应用的关键在于：线性时不变系统对这些理想化信号的响应是如何表征的；也就是说，本质上这些信号如何借助于它们与其他信号在卷积意义下的特性来定义的。

2.5.1 作为理想化短脉冲的单位冲激

根据式(2.27)的筛选性质，单位冲激δ(t)是恒等系统的单位冲激响应，即对任意信号 ${ \pmb x } ( t )$ 有

$$
x ( t ) = x ( t ) * \delta ( t )\tag{2.133}
$$

因此，如果取 ${ \pmb x } ( t ) = { \pmb \delta } ( \pmb { t } )$ ，就有

$$
\delta ( t ) = \delta ( t ) * \delta ( t )\tag{2.134}
$$

式(2.

134}
$$

式(2.134)是单位冲激的一个基本性质，并且对于将单位冲激理解为一个理想化的脉冲时，它还有一个重要的隐含意义。例如，如1.4.2节所论及的，设想将 $\delta ( t )$ 看成一个短形脉冲的极限形式，令 $\pmb { \delta } _ { \pmb { \Delta } } ( \pmb { t } )$ 相应于图1.34所定义的矩形脉冲，并设

$$
r _ { \Delta } ( t ) = \delta _ { \Delta } ( t ) * \delta _ { \Delta } ( t )\tag{2.135}
$$

那么 $r _ { \Delta } ( t )$ 就如图2.33所示 $\mathit { \Pi } _ { \circ }$ 若将 $\delta ( t )$ 解释为 $\delta _ { \Delta } \left( t \right)$ 在$\Delta {  } 0$ 下的极限，那么由于式(2.134)， $\boldsymbol { r } _ { \Delta } \left( t \right)$ $\Delta \to 0$ 时的极限也一定是一个单位冲激。

134)， $\boldsymbol { r } _ { \Delta } \left( t \right)$ $\Delta \to 0$ 时的极限也一定是一个单位冲激。同样，还能证明 $r _ { \Delta } \left( \mathbf { \nabla } _ { t } \right)$ \* $\boldsymbol { r } _ { \Delta } ( t )$ 或者 $r _ { \Delta } \left( \mathit { t } \right) \ * \delta _ { \Delta } \left( \mathit { t } \right)$ 等在 $\Delta \to 0$ 时都是单位冲激！由此可见，如果将单位冲激定义为某信号的极限形式，那么事实上就存在着无限多个看起来很不相同的信号，但在极限之下其表现都像一个冲激。

图 2.33 由式(2.135)定义的信号 $r _ { \Delta } ( t )$

上面一段中关键一句话是“其表现都像一个冲激”。

33 由式(2.135)定义的信号 $r _ { \Delta } ( t )$

上面一段中关键一句话是“其表现都像一个冲激”。

正如已经指出过的，这里所指的意思是一个线性时不变系统对所有这些信号的响应在本质上都是一样的，只要这个脉冲“足够短”，即Δ“足够小”。下面这个例子用来阐明这一概念。 $\Delta ^ { * }$

例2.16 现在考虑由一阶微分方程描述的线性时不变系统

$$
{ \frac { \mathrm { d } { \boldsymbol { y } } ( t ) } { \mathrm { d } t } } + 2 { \boldsymbol { y } } ( t ) = { \boldsymbol { x } } ( t )\tag{2.136}
$$

---

## 第 103 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 响应是 $\mathbf { e } ^ { - 2 t } u ( t ) \textcircled { 1 }$ (a) (b) (c) (d) (e) 图2.34 单位冲激作为一个持续期“足够短”的脉冲理想化的解释，只要关心的是线性时不变系统对这个脉冲的

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e) 图2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 0 y ( t ) = x ( t )\tag{2.137}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: baa0cd34d33c16114c130a22beebef3d9e5f70fae3ab94c.jpg) (a) (b) (c) (d) (e) 图2.34 单位冲激作为一个持续期“足够短”的脉冲理想化的解释，只要关心的是线性时不变系统对这个脉冲的响应，这个脉冲就可认为是瞬间已经加上了的。(a)由式(2.136)给出的因果线性时不变系统对 $\delta _ { \Delta } \left( \mathbf { \nabla } _

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 它是初始松弛的。图2.34画出了对几个不同的Δ值，该系统对 $\delta _ { \Delta } ( t ) , r _ { \Delta } ( t ) , r _ { \Delta } ( t ) * \delta _ { \Delta } ( t )$ 和$r _ { \Delta } ( t ) * r _ { \Delta } ( t )$ 的响应。对于较大的Δ，这些信号的响应明显不相同。然而，对于足够小的Δ而言，这些响应实质上是无法区分的，以至于对所有这些信号都以相同的方式“表现”出来。另外，正如在图2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: \left( \mathbf { \Lambda } _ { t } \right)$ 。因为这些信号中的每一个随$\Delta \to 0$ ，其极限都是单位冲激，所以就得出该系统的冲激响应是 $\mathbf { e } ^ { - 2 t } u ( t ) \textcircled { 1 }$ (a) (b) (c) (d) ![](images/part01_20b485323e532f7a58abbe001f30e89f46

[图像描述] part01_205c41c8c868dfdc5c54cc9847457ee7ec6e6fe4ff41aff75c9bc78b88344d46.jpg

三条衰减响应曲线，标注Δ=0.0025、0.1、0.25，标题为对x(t)=δ1(t)✱rΔ(t)的响应。

[图像描述] part01_20b485323e532f7a58abbe001f30e89f46272afe616eeea333b5630d2b913022.jpg

指数衰减曲线h(t)=e^-2t u(t)，t=0处取峰值1，随t单调衰减趋近于零。

[图像描述] part01_4b6f62e9b0fe8abd2764a1cfefaf87452f885390e24933fe178d2a7039d5b217.jpg

四条响应曲线标注Δ=0.0025、0.1、0.25，标题为对x(t)=rΔ(t)✱rΔ(t)的响应。

[图像描述] part01_92998aedbbdc9fd42baa0cd34d33c16114c130a22beebef3d9e5f70fae3ab94c.jpg

三条响应曲线标Δ=0.0025、0.1、0.25，标题为对x(t)=δΔ(t)的响应。

[图像描述] part01_cc3c70754cff09e59461923e365fb2b39df75e49afaf4240a20d00ca58e4d3f5.jpg

三条响应曲线标Δ=0.0025、0.1、0.25，标题为对x(t)=rΔ(t)的响应。

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e) 图2.34 单位冲激作为一个持续期“足够短”的脉冲理想化的解释，只要关心的是线性时不变系统对这个脉冲的响应，这个脉冲就可认为是瞬间已经加上了的。

(a)由式(2.136)给出的因果线性时不变系统对 $\delta _ { \Delta } \left( \mathbf { \nabla } _ { t } \right)$ 的响应，其中 $\Delta = 0 . 2 5 , 0 . 1$ 和0.0025；(b)同一系统在各相同Δ 值时对 ${ \bf \dot { r } } _ { \Delta } \left( t \right)$

1$ 和0.0025；(b)同一系统在各相同Δ 值时对 ${ \bf \dot { r } } _ { \Delta } \left( t \right)$ 的响应；(c)对 $\delta _ { \Delta } \left( t \right) * r _ { \Delta } \left( t \right)$ 的响应；(d)对 $\dot { \boldsymbol { r } } _ { \Delta } ( t ) * \boldsymbol { r } _

另外，正如在图2.34中所看到的，全部这些响应的极限形式就是 $\mathbf { e } ^ { - 2 t } u \left( \mathbf { \Lambda } _ { t } \right)$ 。因为这些信号中的每一个随$\Delta \to 0$ ，其极限都是单位冲激，所以就得出该系统的冲激响应是 $\mathbf { e } ^ { - 2 t } u ( t ) \textcircled { 1 }$

* r _ { \Delta } \left( t \right)$ 的响应；(d)对 $\dot { \boldsymbol { r } } _ { \Delta } ( t ) * \boldsymbol { r } _ { \Delta } ( t )$ 的响应；(e)该系统的单位冲激响应 $h \left( \mathbf { \Lambda 
Context: 要强调的重要一点是，我们所指的 $^ { * } \Delta$

$h \left( \mathbf { \Lambda 
Context: 要强调的重要一点是，我们所指的 $^ { * } \Delta$ 足够小”是与特定的线性时不变系统有关的。为此，图2.35画出了对下面一阶微分方程所给出的因果线性时不变系统，在不同的 $\Delta$ 下，该系统对这些脉冲的响应。

它是初始松弛的。图2.34画出了对几个不同的Δ值，该系统对 $\delta _ { \Delta } ( t ) , r _ { \Delta } ( t ) , r _ { \Delta } ( t ) * \delta _ { \Delta } ( t )$ 和$r _ { \Delta } ( t ) * r _ { \Delta } ( t )$ 的响应。对于较大的Δ，这些信号的响应明显不相同。然而，对于足够小的Δ而言，这些响应实质上是无法区分的，以至于对所有这些信号都以相同的方式“表现”出来。另外，正如在图2.34中所看到的，全部这些响应的极限形式就是 $\mathbf { e } ^ { - 2 t } u \left( \mathbf { \Lambda } _ { t } \right)$ 。因为这些信号中的每一个随$\Delta \to 0$ ，其极限都是单位冲激，所以就得出该系统的冲激响应是 $\mathbf { e } ^ { - 2 t } u ( t ) \textcircled { 1 }$

要强调的重要一点是，我们所指的 $^ { * } \Delta$ 足够小”是与特定的线性时不变系统有关的。为此，图2.35画出了对下面一阶微分方程所给出的因果线性时不变系统，在不同的 $\Delta$ 下，该系统对这些脉冲的响应。

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 0 y ( t ) = x ( t )\tag{2.137}
$$

由图2.35可见，这时为了使得这些响应之间，以及这些响应与该系统单位冲激响应 $h ( t ) =$ $\mathbf { e } ^ { - 2 0 t } u ( t )$ 之间成为不可区分的，就需要更小的Δ值。因此尽管对这两个系统而言，所谓的 $^ { * } \Delta$ 足够小”是不同的，但是对两者而言，总能找到这些Δ足够小的值。

那么单位冲激就是对所有系统来说其持续期都足够小的那么一个短脉冲的理想化结果。

① 第4章和第9章将讨论用更简单的方法来确定由线性常系数微分方程描述的因果线性时不变系统的单位冲激响应。

---

## 第 104 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: bf { e } ^ { - 2 0 t } u ( t )$ 之间成为不可区分的，就需要更小的Δ值。因此尽管对这两个系统而言，所谓的 $^ { * } \Delta$ 足够小”是不同的，但是对两者而言，总能找到这些Δ足够小的值。那么单位冲激就是对所有系统来说其持续期都足够小的那么一个短脉冲的理想化结果。 (a) (b) (c) (d) ![](images/part01_7611e488a999f4cb45f340e25f2c9b4aff

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: 46c3d054fa1c1982b9b06243cf6935a5bc9a5195e5316db.jpg) (a) (b) (c) (d) (e) 图2.35 找一个“足够小”的Δ值取决于这些输入所作用的系统。(a)由式(2.137)给出的因果线性时不变系统对 $\mathbf { \widehat { \mathbf { \delta } } } \mathbf { \delta } \mathbf { \delta } \mathb

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: ① 第4章和第9章将讨论用更简单的方法来确定由线性常系数微分方程描述的因果线性时不变系统的单位冲激响应。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e) 图2.35 找一个“足够小”的Δ值取决于这些输入所作用的系统。(a)由式(2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = x ( t ) * \delta ( t )\tag{2.138}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 是对两者而言，总能找到这些Δ足够小的值。那么单位冲激就是对所有系统来说其持续期都足够小的那么一个短脉冲的理想化结果。 (a) (b) (c) (d) (e) 图2.35 找一个“足够小”的Δ值取决于这些输入所作用的系统。(a)由式(2.137)给出的因果线性时

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { 1 = x ( t ) = x ( t ) * \delta ( t ) = \delta ( t ) * x ( t ) = \displaystyle \int _ { - \infty } ^ { + \infty } \delta ( \tau ) x ( t - \tau ) \mathrm { d } \tau } } \\
 { { = \displaystyle \int _ { - \infty } ^ { + \infty } \delta ( \tau ) \mathrm { d } \tau } } \end{array}
$$

[图像描述] part01_0d5838fa3c72621b7f694db9817bdde84e244226511eeb46b124d03004c5cd62.jpg

三条衰减响应曲线，分别标注Δ=0.00025、0.01、0.025，纵轴幅值、横轴t至0.2，标题为对x(t)=rΔ(t)的响应。

[图像描述] part01_60917881b377d07b223df565d0555be1876a33142c8ecc8313994a788dcb859e.jpg

四条响应曲线标Δ=0.00025、0.01、0.025，标题为对x(t)=δΔ(t)✱rΔ(t)的响应。

[图像描述] part01_6ecad77deb8c8121846c3d054fa1c1982b9b06243cf6935a5bc9a5195e5316db.jpg

三条响应曲线标Δ=0.00025、0.01、0.025，标题为对x(t)=δΔ(t)✱δ1(t)的响应。

[图像描述] part01_7611e488a999f4cb45f340e25f2c9b4aff9a5899915c7f626c9898be82439e8b.jpg

指数衰减h(t)=e^-2t u(t)，t=0处为1，随t衰减，横轴t至0.2。

[图像描述] part01_ca2f7a3acbbdb50d20c75b3e0753dde1e4ef281cf2ca73b7fa6248bbaabfe7f3.jpg

三条响应曲线标Δ=0.0025、0.1、0.025，标题为对x(t)=δΔ(t)✱rΔ(t)的响应。

sk, z-l.pdf: (e) 图2.35 找一个“足够小”的Δ值取决于这些输入所作用的系统。(a)由式(2.137)给出的因果线性时不变系统对 $\mathbf { \widehat { \mathbf { \delta } } } \mathbf { \delta } \mathbf { \delta } \mathbf { \delta } \mathbf { \delta } \mathbf { \delta } \delta \mathbf { \delta } \mathbf { \delta } \left( \mathbf { \delta } \mathbf { \delta } \mathbf { \delta } \right)$ 的响应，其中 $\pmb { \Delta } = \mathbf { 0 } .

0 2 5 , \mathbf { 0 } . 0 1$ 和0.00025；(b)对 $\dot { \mathbf { \rho } } _ { r _ { \Delta } } ( t )$ 的响应；(c)对 $\mathbf { \ddot { \delta } } \m
Context: 2.5.2 通过卷积定义单位冲激

2.5.2 通过卷积定义单位冲激

正如前面例子所说明的，对于足够小的Δ，信号 $\delta _ { \Delta } ( t ) , r _ { \Delta } ( t ) , r _ { \Delta } ( t ) * \delta _ { \Delta } ( t )$ 及 $r _ { \Delta } ( t ) * r _ { \Delta } ( t )$ 当它们作用于一个线性时不变系统时，其表现全像是冲激。事实上，还有很多其他的信号，对这一点也是对的。所以就想到应该借助于一个线性时不变系统对它的响应如何来考虑单位冲激。虽然，通常一个函数或者信号总是用它在自变量每一点的值来定义的，但是单位冲激主要考虑的不是在每个t值时它怎么样，而是在卷积的意义下它有何作为。因此从线性系统分析的角度，可以用另一种办法将单位冲激定义为这样的信号，即当它加到一个线性时不变系统上时，就产生了冲激响应。

这就是，定义δ(t)为一个信号，其对任何x(t)有

$$
x ( t ) = x ( t ) * \delta ( t )\tag{2.138}
$$

在这种意义下， $\delta _ { \Delta } \left( t \right)$ 和 $r _ { \Delta } ( t )$ 等这些信号都对应一些短脉冲，持续期随Δ→0而逐渐消失，因为如果用这些信号代替δ(t)后，在极限之下，式(2.138)仍然成立，那么这些信号在极限之下的表现全像一个单位冲激。

根据式(2.138)的运算定义(operational definition)可以得到所需的有关单位冲激的全部性质。

根据式(2.138)的运算定义(operational definition)可以得到所需的有关单位冲激的全部性质。例如，若令 $\mathbf { \dot { \mathbf { \sigma } } } _ { \mathbf { \mathcal { X } } } ( \mathbf { \Psi } _ { t } ) = 1$ (对所有的t)，则

$$
\begin{array} { l } { { 1 = x ( t ) = x ( t ) * \delta ( t ) = \delta ( t ) * x ( t ) = \displaystyle \int _ { - \infty } ^ { + \infty } \delta ( \tau ) x ( t - \tau ) \mathrm { d } \tau } } \\
 { { = \displaystyle \int _ { - \infty } ^ { + \infty } \delta ( \tau ) \mathrm { d } \tau } } \end{array}
$$

所以单位冲激的面积为1。

---

## 第 105 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } g ( \tau ) f ( 0 ) \delta ( \tau ) \mathrm { d } \tau = g ( 0 ) f ( 0 )\tag{2.141}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } = x ( t ) * u _ { 2 } ( t )\tag{2.145}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } g ( \tau ) f ( \tau ) \delta ( \tau ) \mathrm { d } \tau = g ( 0 ) f ( 0 )\tag{2.140}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = x ( t ) * u _ { 1 } ( t )\tag{2.144}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f ( t ) \delta ( t ) = f ( 0 ) \delta ( t )\tag{2.142}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( 0 ) = \int _ { - \infty } ^ { + \infty } g ( \tau ) \delta ( \tau ) \mathrm { d } \tau\tag{2.139}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } }\tag{2.143}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( - t ) = g ( - t ) * \delta ( t ) = \int _ { - \infty } ^ { + \infty } g ( \tau - t ) \delta ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( \tau ) = x ( t - \tau )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) ~ = ~ g ( 0 ) ~ = \int _ { - \infty } ^ { + \infty } g ( \tau ) \delta ( \tau ) \mathrm { d } \tau ~ = ~ \int _ { - \infty } ^ { + \infty } x ( t - \tau ) \delta ( \tau ) \mathrm { d } \tau
$$

有时也用另一种完全等效的 $\delta ( t )$ 运算定义。为了求得另一种形式，取任意信号 ${ \pmb g } ( t )$ ，将其反转得到 $g { \big ( } - t { \big ) }$ ，然后再与 $\delta ( t )$ 求卷积。由式(2.138)，有

$$
g ( - t ) = g ( - t ) * \delta ( t ) = \int _ { - \infty } ^ { + \infty } g ( \tau - t ) \delta ( \tau ) \mathrm { d } \tau
$$

对于 $\scriptstyle t = 0$ ，得

$$
g ( 0 ) = \int _ { - \infty } ^ { + \infty } g ( \tau ) \delta ( \tau ) \mathrm { d } \tau\tag{2.139}
$$

因此，由式(2.138)给出的 $\delta ( t )$ 的运算定义就包含了式(2.139);另一方面，式(2.139)也隐含着有式(2.138)。为此，令 $x ( t )$ 为一个已知信号，固定某一时间t，定义

$$
g ( \tau ) = x ( t - \tau )
$$

则由式(2.

139)就有

$$
x ( t ) ~ = ~ g ( 0 ) ~ = \int _ { - \infty } ^ { + \infty } g ( \tau ) \delta ( \tau ) \mathrm { d } \tau ~ = ~ \int _ { - \infty } ^ { + \infty } x ( t - \tau ) \delta ( \tau ) \mathrm { d } \tau
$$

这就是式(2.138)。因此，式(2.139)是单位冲激的一个等效的运算定义；这就是说：单位冲激是这样一种信号，当它与某一信号 ${ \pmb { g } } ( t )$ 相乘并在 $- \infty$ 到 $+ \infty$ 上积分时，其结果就是 $g ( 0 )$

因为我们主要关心的是线性时不变系统，因此也就关心的是卷积。所以由式(2.138)给出的$\delta ( t )$ 的特性是大多数情况下乐意采用的。然而，在确定单位冲激的其他性质时，式(2.139)也是有用的。例如，考虑信号 $f ( t ) \delta ( t )$ 。

然而，在确定单位冲激的其他性质时，式(2.139)也是有用的。例如，考虑信号 $f ( t ) \delta ( t )$ 。这里 $f ( t )$ 是另一个信号，那么由式(2.139)有

$$
\int _ { - \infty } ^ { + \infty } g ( \tau ) f ( \tau ) \delta ( \tau ) \mathrm { d } \tau = g ( 0 ) f ( 0 )\tag{2.140}
$$

另一方面，若考虑信号f(0)δ(t)，可见

$$
\int _ { - \infty } ^ { + \infty } g ( \tau ) f ( 0 ) \delta ( \tau ) \mathrm { d } \tau = g ( 0 ) f ( 0 )\tag{2.141}
$$

比较式(2.140)至式(2.

141}
$$

比较式(2.140)至式(2.141)，可发现对于 $\mathbf { \nabla } \cdot f ( \mathbf { \nabla } _ { t } ) \delta ( \mathbf { \nabla } _ { t } )$ 和 $f ( 0 ) \delta ( t )$ 这两个信号，当它们与任一信号${ \pmb g } ( t )$ 相乘之后，再从 $- \infty$ 到 $+ \infty$ 积分，它们的表现是完全一样的。结果，利用信号的这种运算定义，可得

$$
f ( t ) \delta ( t ) = f ( 0 ) \delta ( t )\tag{2.142}
$$

这就是曾在1.4.2节用另外的方法导出的一个性质，见式(1.76)。

2.5.3 单位冲激偶和其他奇异函数

单位冲激是一类称为奇异函数(singularity function)的信号中的一种，其中每一种信号都是借助于它在卷积运算中的特性来定义的。

考虑输出是输入的导数的线性时不变系统，即

$$
y ( t ) = { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } }\tag{2.143}
$$

这个系统的单位冲激响应是单位冲激的导数，称为单位冲激偶(unit doublet) $u _ { 1 } \left( t \right)$ 。根据线性时不变系统的卷积表示，对任何信号 $x ( t )$ 应有

$$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = x ( t ) * u _ { 1 } ( t )\tag{2.144}
$$

与式(2.138)作为 $\delta ( t )$ 的运算定义一样，我们要将式(2.144)取为 $u _ { 1 } \left( t \right)$ 的运算定义。

138)作为 $\delta ( t )$ 的运算定义一样，我们要将式(2.144)取为 $u _ { 1 } \left( t \right)$ 的运算定义。同理，也能依此定义 $\delta ( t )$ 的二阶导数 $u _ { 2 } \left( t \right)$ ，取输入的二阶导数的线性时不变系统的冲激响应为

$$
{ \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } = x ( t ) * u _ { 2 } ( t )\tag{2.145}
$$

---

## 第 106 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * \frac { \mathrm { d } \delta _ { \Delta } ( t ) } { \mathrm { d } t } = \frac { x ( t ) - x ( t - \Delta ) } { \Delta } \approx \frac { \mathrm { d } x ( t ) } { \mathrm { d } t }\tag{2.151}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } \delta _ { \Delta } ( t ) } { \mathrm { d } t } = \frac { 1 } { \Delta } [ \delta ( t ) - \delta ( t - \Delta ) ]\tag{2.150}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { 0 = \displaystyle \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = x ( t ) * u _ { 1 } ( t ) = \int _ { - \infty } ^ { + \infty } u _ { 1 } ( \tau ) x ( t - \tau ) \mathrm { d } \tau } \\
 { \displaystyle = \int _ { - \infty } ^ { + \infty } u _ { 1 } ( \tau ) \mathrm { d } \tau } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } g ( \tau - t ) u _ { 1 } ( \tau ) \mathrm { d } \tau = g ( - t ) * u _ { 1 } ( t ) = \frac { \mathrm { d } g ( - t ) } { \mathrm { d } t } = - g ^ { \prime } ( - t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
- g ^ { \prime } ( 0 ) = \int _ { - \infty } ^ { + \infty } g ( \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau\tag{2.149}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { k } ( t ) = \underbrace { u _ { 1 } ( t ) * \cdot \cdot \cdot * u _ { 1 } ( t ) } _ { k \mathcal { K } }\tag{2.148}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } = { \frac { \mathrm { d } } { \mathrm { d } t } } \left( { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } \right) = x ( t ) * u _ { 1 } ( t ) * u _ { 1 } ( t )\tag{2.146}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { 2 } ( t ) = u _ { 1 } ( t ) * u _ { 1 } ( t )\tag{2.147}
$$

由式(2.144)，可见

$$
{ \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } = { \frac { \mathrm { d } } { \mathrm { d } t } } \left( { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } \right) = x ( t ) * u _ { 1 } ( t ) * u _ { 1 } ( t )\tag{2.146}
$$

因此，

$$
u _ { 2 } ( t ) = u _ { 1 } ( t ) * u _ { 1 } ( t )\tag{2.147}
$$

一般情况下， $k > 0$ 时， $u _ { k } \left( t \right)$ 就是 $\delta ( t )$ 的k次导数，因此是一个取输入k次导数系统的单位冲激响应。因为该系统可以由k个微分器级联得到，所以就有

$$
u _ { k } ( t ) = \underbrace { u _ { 1 } ( t ) * \cdot \cdot \cdot * u _ { 1 } ( t ) } _ { k \mathcal { K } }\tag{2.

148}
$$

与单位冲激一样，这些奇异函数中的每一个，其性质都能由它的运算定义导出。例如，若考虑常数信号 ${ \boldsymbol { x } } ( t ) = 1$ ，可得

$$
\begin{array} { l } { 0 = \displaystyle \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = x ( t ) * u _ { 1 } ( t ) = \int _ { - \infty } ^ { + \infty } u _ { 1 } ( \tau ) x ( t - \tau ) \mathrm { d } \tau } \\
 { \displaystyle = \int _ { - \infty } ^ { + \infty } u _ { 1 } ( \tau ) \mathrm { d } \tau } \end{array}
$$

所以单位冲激偶的面积为零。

而且，若考虑信号 $g ( \mathbf { \epsilon } - t )$ 与 $u _ { 1 } \left( t \right)$ 卷积，得

$$
\int _ { - \infty } ^ { + \infty } g ( \tau - t ) u _ { 1 } ( \tau ) \mathrm { d } \tau = g ( - t ) * u _ { 1 } ( t ) = \frac { \mathrm { d } g ( - t ) } { \mathrm { d } t } = - g ^ { \prime } ( - t )
$$

对于 $\scriptstyle t = 0$ ，得出

$$
- g ^ { \prime } ( 0 ) = \int _ { - \infty } ^ { + \infty } g ( \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau\tag{2.149}
$$

用类似的道理可以导得 $u _ { 1 } ( t )$ 及高阶奇异函数的有关性质，在习题2.69中将研究它们的几个性质。

和单位冲激一样，这些奇异函数中的每一个都可以与一些短脉冲相联系。

和单位冲激一样，这些奇异函数中的每一个都可以与一些短脉冲相联系。例如，因为单位冲激偶就是单位冲激的导数，因此就可以将单位冲激偶认为是面积为1的短脉冲导数的理想化。考虑图1.34的短脉冲 $\delta _ { \Delta } ( t )$ ，随着 $\Delta \to 0$ ，这个脉冲的表现像一个冲激，那么可以期望它的导数随着$\Delta \to 0$ ，其表现也应该像一个冲激偶。如同在习题2.72所证明的， $\mathrm { d } \delta _ { \Delta } ( \iota )$ /dt 就是如图 2.

如同在习题2.72所证明的， $\mathrm { d } \delta _ { \Delta } ( \iota )$ /dt 就是如图 2.36 所画的那样：它由一个发生在 $\pmb { t = 0 }$ 的面积为 $+ 1 / \Delta$ 的单位冲激，与紧随其后的发生在 $\pmb { t } = \pmb { \Delta }$ 的面积为$- 1 / \Delta$ 的单位冲激所组成，即

$$
\frac { \mathrm { d } \delta _ { \Delta } ( t ) } { \mathrm { d } t } = \frac { 1 } { \Delta } [ \delta ( t ) - \delta ( t - \Delta ) ]\tag{2.150}
$$

这样，利用式(2.70)的 $x ( t ) \ast \delta ( t - t _ { 0 } ) = x \big ( t - t _ { 0 } \big )$ ，求得

$$
x ( t ) * \frac { \mathrm { d } \delta _ { \Delta } ( t ) } { \mathrm { d } t } = \frac { x ( t ) - x ( t - \Delta ) } { \Delta } \approx \frac { \mathrm { d } x ( t ) } { \mathrm { d } t }\tag{2.

151}
$$

随着 $\Delta \xrightarrow { } 0$ ，式中的这个近似变得愈来愈准确。将式(2.151)与式(2.144)比较后可见， $\mathrm { d } \delta _ { \Delta } \left( \iota \right) / \mathrm { d } \iota$ 随着 $\Delta \to 0$ ，其表现确实像一个单位冲激偶。

除了单位冲激各不同阶导数的这些奇异函数之外，还能定义代表单位冲激函数连续多次积分的一些信号。正如在例2.13中所看到的，单位阶跃是一个积分器的单位冲激响应：

$$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

因此，

---

## 第 107 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { d } \delta _ { \Delta } ( \iota )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) * u _ { 1 } ( t ) = \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle x ( t ) * u _ { - 2 } ( t ) = x ( t ) * u ( t ) * u ( t ) } } \\
 { { \displaystyle \qquad = \left( \int _ { - \infty } ^ { t } x ( \sigma ) \mathrm { d } \sigma \right) * u ( t ) } } \\
 { { \displaystyle \qquad = \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } x ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau } } \end{array}\tag{2.156}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 同理，也能定义由两个积分器的级联所组成的系统，它的单位冲激响应记为 ${ \pmb u } _ { - 2 } \left( t \right)$ ，这就是一个积分器的单位冲激响应 $u ( t )$ 与自身的卷积： $$
u _ { - 2 } ( t ) = u ( t ) \ast u ( t ) = \int _ { - \infty } ^ { t } u ( \tau ) \mathrm { d } \tau\tag{2.154}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ast u ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau\tag{2.153}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.37 单位斜坡函数
Context: ${ \pmb x } ( t )$ 与 $u _ { - 3 } ( t ) , u _ { - 4 } ( t ) , \cdots$ 的卷积就相应产生 ${ \pmb x } ( t )$ 的高阶积分。式(2.157)的积分也能直接像式(2.155)所做的那样求出来(见习题2.73)，得到 $$
u _ { - k } ( t ) = { \frac { t ^ { k - 1 } } { ( k - 1 ) ! } } u ( t )\tag{2.158}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\delta ( t ) = u _ { 0 } ( t )\tag{2.159}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - k } ( t ) = { \frac { t ^ { k - 1 } } { ( k - 1 ) ! } } u ( t )\tag{2.158}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau\tag{2.152}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - k } ( t ) = \underbrace { u ( t ) * \cdots * u ( t ) } _ { k \mathcal { K } } = \int _ { - \infty } ^ { t } u _ { - ( k - 1 ) } ( \tau ) \mathrm { d } \tau\tag{2.157}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) = u _ { - 1 } ( t )\tag{2.160}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - 2 } ( t ) = t u ( t )\tag{2.155}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - 2 } ( t ) = u ( t ) \ast u ( t ) = \int _ { - \infty } ^ { t } u ( \tau ) \mathrm { d } \tau\tag{2.154}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - 1 } ( t ) \ast u _ { 1 } ( t ) = u _ { 0 } ( t )\tag{2.161}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\delta _ { \Delta }
$$

[图像描述] part01_5facee69978758b37bb22842d5642215be3a7f4a5f91a13664c1bb867f5c791a.jpg

导数波形dδΔ(t)/dt，t=0处向上冲激1/Δ、t=Δ处向下冲激-1/Δ。

$$
u ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau\tag{2.152}
$$

从而就有 $u ( t )$ 的如下运算定义：

$$
x ( t ) \ast u ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau\tag{2.153}
$$

同理，也能定义由两个积分器的级联所组成的系统，它的单位冲激响应记为 ${ \pmb u } _ { - 2 } \left( t \right)$ ，这就是一个积分器的单位冲激响应 $u ( t )$ 与自身的卷积：

$$
u _ { - 2 } ( t ) = u ( t ) \ast u ( t ) = \int _ { - \infty } ^ { t } u ( \tau ) \mathrm { d } \tau\tag{2.154}
$$

图 2.36 图 1.34 中短矩形脉冲

$$
\delta _ { \Delta }
$$

$$
\mathrm { d } \delta _ { \Delta } ( \iota )
$$

因为 ${ \pmb t } < { \bf 0 }$ 时 $u ( t ) = 0 , t > 0$ 时 $u ( t ) = 1$ ，所以

$$
u _ { - 2 } ( t ) = t u ( t )\tag{2.155}
$$

这个信号称为单位斜坡函数(unit ramp function)如图 2. 37所示。同时根据式(2. 153)和式(2.154),

37所示。同时根据式(2. 153)和式(2.154), $u _ { - 2 } ( t )$ 的特性也能在卷积的形式下得到一个运算定义：

$$
\begin{array} { l } { { \displaystyle x ( t ) * u _ { - 2 } ( t ) = x ( t ) * u ( t ) * u ( t ) } } \\
 { { \displaystyle \qquad = \left( \int _ { - \infty } ^ { t } x ( \sigma ) \mathrm { d } \sigma \right) * u ( t ) } } \\
 { { \displaystyle \qquad = \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } x ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau } } \end{array}\tag{2.

156}
$$

以类似的方式可以将δ(t)的高阶积分定义为多个积分器级联的单位冲激响应：

$$
u _ { - k } ( t ) = \underbrace { u ( t ) * \cdots * u ( t ) } _ { k \mathcal { K } } = \int _ { - \infty } ^ { t } u _ { - ( k - 1 ) } ( \tau ) \mathrm { d } \tau\tag{2.157}
$$

${ \pmb x } ( t )$ 与 $u _ { - 3 } ( t ) , u _ { - 4 } ( t ) , \cdots$ 的卷积就相应产生 ${ \pmb x } ( t )$ 的高阶积分。式(2.157)的积分也能直接像式(2.155)所做的那样求出来(见习题2.73)，得到

图 2.37 单位斜坡函数

$$
u _ { - k } ( t ) = { \frac { t ^ { k - 1 } } { ( k - 1 ) ! } } u ( t )\tag{2.

} u ( t )\tag{2.158}
$$

因此，不像 $\delta ( t )$ 的各阶导数那样，单位冲激的连续多次积分仍是在每个t值都有定义的函数，见式(2.158)，与它们在卷积定义下的特性一样。

对 $\delta ( t )$ 和 $u ( t )$ 有时也需要用另一种符号，即

$$
\delta ( t ) = u _ { 0 } ( t )\tag{2.159}
$$

$$
u ( t ) = u _ { - 1 } ( t )\tag{2.

159}
$$

$$
u ( t ) = u _ { - 1 } ( t )\tag{2.160}
$$

利用这一符号， $\pmb { k } > \mathbf { 0 }$ 时 $u _ { k } \mathopen { } \mathclose \bgroup \left( t \aftergroup \egroup \right)$ ，就记为k个微分器级联的单位冲激响应， $u _ { 0 } \left( t \right)$ 就是恒等系统的单位冲激响应，而 $k < 0$ 时 $u _ { k } \mathopen { } \mathclose \bgroup \left( t \aftergroup \egroup \right)$ 就是Ikl个积分器级联的单位冲激响应。而且，因为微分器是积分器的逆系统，

$$
u ( t ) * u _ { 1 } ( t ) = \delta ( t )
$$

或者用另一种符号表示：

$$
u _ { - 1 } ( t ) \ast u _ { 1 } ( t ) = u _ { 0 } ( t )\tag{2.161}
$$

---

## 第 108 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left( \frac { 1 } { 2 } \right) ^ { n - 1 } \left\{ u [ n + 3 ] - u [ n - 1 0 ] \right\}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { k } ( t ) \ast u _ { r } ( t ) = u _ { k + r } ( t )\tag{2.162}
$$

由式(2.148)、式(2.157)和式(2.161)可见，更为一般的情况是对任何整数k和r，有

$$
u _ { k } ( t ) \ast u _ { r } ( t ) = u _ { k + r } ( t )\tag{2.162}
$$

若k和r都是正的，式(2.162)就是k个微分器的级联，再接着r个微分器， $\vec { \pmb { \jmath } } ^ { \pmb { x } }$ 生的输出就是输入的 $( k + r )$ 次微分。类似地，如果k和τ都是负的，那就是1k个积分器的级联，再跟着另外的 $| r |$ 个积分器。若k是负的，而r为正的，则是Ik个积分器的级联，再跟着r个微分器，整个系统就等效于:若 $k + r < 0$ 则 $\mid k + r \mid$ 个积分器级联;若 $k + r > 0$ 则 $k + r$ 个微分器级联；或者，若 $k + r = 0$ 则是一个恒等系统。

若 $k + r > 0$ 则 $k + r$ 个微分器级联；或者，若 $k + r = 0$ 则是一个恒等系统。因此，利用在卷积意义下的特性来定义奇异函数，就能够相对容易地对它们进行运算，并直接用它们对线性时不变系统的意义来予以解释。这是本书主要关注的问题，因此我们在本节所给出的有关奇异函数的运算定义对此目的已经是足够 $\daleth ^ { \textregistered }$

2.6 小结

这一章研究了线性时不变系统(包括离散时间和连续时间系统)的一些很重要的表示。在离散时间情况下，把离时间信号表示成一组移位的单位脉冲的加权和，并据此导出了对离散时间线性时不变系统响应的卷积和表示。

在连续时间情况下，类似地把连续时间信号表示成移位的单位冲激函数的加权积分，并据此导出了对连续时间线性时不变系统响应的卷积积分表示。这些表示方法是极为重要的，因为这样就可以利用系统的单位冲激响应来计算系统对任何输入信号的响应。此外，2.3节还提供了一种分析线性时不变系统性质的方法。特别是这一方法把包括因果性和稳定性在内的线性时不变系统性质与单位冲激响应的对应性质联系起来。最后，2.5节讨论了卷积意义下连续时间单位冲激函数及其有关的奇异函数的意义，这些讨论和阐述在线性时不变系统分析中特别有用。

一类重要的连续时间系统是由线性常系数微分方程描述的系统，在离散时间情况下对应的就是由线性常系数差分方程描述的系统，它们都起着重要的作用。2.

2.4节分析了简单的微分和差分方程的例子，并讨论了由这类方程描述的系统的一些性质。尤其是，由线性常系数微分和差分方程描述的系统再与初始松弛的条件结合起来，它们就是因果的，并且是线性时不变的。在后续各章中将建立其他方法，这些方法将大大方便于对这类系统的分析。

习题

习题的第一部分属于基本题，答案在书末给出。其余三部分分属基本题、深入题和扩充题。

扩充题介绍一些超出本章内容的应用、概念或方法。

基本题(附答案)

2.1 设 $x [ n ] = \delta [ n ] + 2 \delta [ n - 1 ] - \delta [ n - 3 ]$ 和 $h \big [ n \big ] = 2 \delta \big [ n + 1 \big ] + 2 \delta \big [ n - 1 \big ]$ ，计算并画出下列各卷积。

(a) $y _ { 1 } \left[ n \right] = x { \left[ { n } \right] } * h { \left[ { n } \right] }$ (b) $y _ { 2 } \left[ n \right] = x { \left[ n + 2 \right] } * h \left[ n \right]$ (c) $y _ { 3 } \left[ n \right] = x { \left[ { n } \right] } * h { \left[ { n + 2 } \right] }$

2.2 考虑信号

$$
h [ n ] = \left( \frac { 1 } { 2 } \right) ^ { n - 1 } \left\{ u [ n + 3 ] - u [ n - 1 0 ] \right\}
$$

将A和B用n来表示，以使下式成立：

① 正如第Ⅰ章中提到的，关于奇异函数的问题一直在数学领域内进行着大量的研究，其中把奇异函数称为广义函数和分配理论。本节所采用的方法是沿袭1.4节脚注给出的参考文献的严格途径进行的。

---

## 第 109 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n - k ] = { \left\{ \begin{array} { l l } { ( { \frac { 1 } { 2 } } ) ^ { n - k - 1 } , } & { A \leqslant k \leqslant B } \\
 { 0 , } & { { \frac { } { \ast } } 4 4 \notin B } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ { \begin{array} { l l } { t + 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { 2 - t , } & { 1 < t \leqslant 2 } \\
 { 0 , } & { \ddagger \nmid \nparallel } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \delta ( t + 2 ) + 2 \delta ( t + 1 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t - \tau ) = \left\{ \begin{array} { l l } { \mathrm { e } ^ { - 2 ( t - \tau ) } , } & { \tau < A } \\
 { 0 , } & { A < \tau < B } \\
 { \mathrm { e } ^ { 2 ( t - \tau ) } , } & { B < \tau } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n - 2 } u [ n - 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 9 } \\
 { 0 , } & { \Re \notin \# L } \end{array} \right. } \quad \boxed { \} } \quad h [ n ] = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant N } \\
 { 0 , } & { \Re \notin \# L } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 3 \leqslant n \leqslant 8 } \\
 { 0 , } & { \Re \qag \# } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ { \begin{array} { l l } { 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \Re \# \# } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] g [ n - 2 k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 4 ] = 5 , y [ 1 4 ] = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = u [ n + 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathrm { e } ^ { 2 t } u ( - t + 4 ) + \mathrm { e } ^ { - 2 t } u ( t - 5 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 4 \leqslant n \leqslant 1 5 } \\
 { 0 , } & { \Re \dag \# } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { - n } u [ - n - 1 ] \quad \mathrm { ~ \textmu ~ { ~ } ~ } h [ n ] = u [ n - 1 ]
$$

$$
h [ n - k ] = { \left\{ \begin{array} { l l } { ( { \frac { 1 } { 2 } } ) ^ { n - k - 1 } , } & { A \leqslant k \leqslant B } \\
 { 0 , } & { { \frac { } { \ast } } 4 4 \notin B } \end{array} \right. }
$$

2.3 已知输入 $\pmb { x } [ \pmb { n } ]$ 和单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ 为

$$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n - 2 } u [ n - 2 ]
$$

$$
h [ n ] = u [ n + 2 ]
$$

确定并画出输出 $y [ n ] = x [ n ] * h [ n ]$

2.4 计算并画出 $y [ n ] = x [ n ] * h [ n ]$ ，其中

$$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 3 \leqslant n \leqslant 8 } \\
 { 0 , } & { \Re \qag \# } \end{array} \right. }

$$

$$
h [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 4 \leqslant n \leqslant 1 5 } \\
 { 0 , } & { \Re \dag \# } \end{array} \right. }
$$

2.5 设

$$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 9 } \\
 { 0 , } & { \Re \notin \# L } \end{array} \right. } \quad \boxed { \} } \quad h [ n ] = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant N } \\
 { 0 , } & { \Re \notin \# L } \end{array} \right.
$$

其中 $N { \leqslant } 9$ ，是一个整数。已知 $y [ n ] = x [ n ] * h [ n ]$ 且

$$
y [ 4 ] = 5 , y [ 1 4 ] = 0
$$

试求N的值。

2.

y [ 1 4 ] = 0
$$

试求N的值。

2.6 计算并画出卷积 $y [ n ] = x [ n ] * h [ n ]$ ，其中

$$
x [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { - n } u [ - n - 1 ] \quad \mathrm { ~ \textmu ~ { ~ } ~ } h [ n ] = u [ n - 1 ]
$$

2.

7 一个线性系统 S的输入 ${ \pmb x } [ { \pmb n } ]$ 输出 $\pmb { y } [ \pmb { n } ]$ 之间有如下关系：

$$
y [ n ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] g [ n - 2 k ]
$$

其中 $\pmb { g } [ \pmb { n } ] = \pmb { u } [ \pmb { n } ] - \pmb { u } [ \pmb { n } - 4 ]$

(a) 当 ${ \pmb x } [ { \pmb n } ] = { \pmb \delta } [ { \pmb n } - { \pmb 1 } ]$ 时，求 $\gamma [ n ]$ o

(b) 当 ${ \dot { x } } { \mathord { [ { / { \vphantom { [ { n } } ] } }  \kern - delimiterspace } { n } } ]  = \delta { \mathord { [ { \vphantom { [ { n - 2 } ] } }  \kern - delimiterspace } { n - 2 } ] }$ 时，求 $\gamma [ n ]$

(c) S是线性时不变的吗？

(d) 当 $\pmb { x } [ \pmb { n } ] = \pmb { u } [ \pmb { n } ]$ 时，求 $\gamma [ n ]$ 0

2.8 确定并概略画出下列两个信号的卷积：

$$
x ( t ) = \left\{ { \begin{array} { l l } { t + 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { 2 - t , } & { 1 < t \leqslant 2 } \\
 { 0 , } & { \ddagger \nmid \nparallel } \end{array} } \right.

} & { 1 < t \leqslant 2 } \\
 { 0 , } & { \ddagger \nmid \nparallel } \end{array} } \right.
$$

$$
h ( t ) = \delta ( t + 2 ) + 2 \delta ( t + 1 )
$$

2.9 令

$$
h ( t ) = \mathrm { e } ^ { 2 t } u ( - t + 4 ) + \mathrm { e } ^ { - 2 t } u ( t - 5 )
$$

确定A和B，使之有

$$
h ( t - \tau ) = \left\{ \begin{array} { l l } { \mathrm { e } ^ { - 2 ( t - \tau ) } , } & { \tau < A } \\
 { 0 , } & { A < \tau < B } \\
 { \mathrm { e } ^ { 2 ( t - \tau ) } , } & { B < \tau } \end{array} \right.
$$

2.10 假设

$$
x ( t ) = \left\{ { \begin{array} { l l } { 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \Re \# \# } \end{array} } \right.

$$

且 $h ( t ) = x ( t / \alpha )$ ，其中 $0 < \alpha \leqslant 1$ 0

(a) 求出并画出 $y ( t ) = x ( t ) * h ( t )$ 0

(b) 若 $\mathbf { d } \gamma ( \mathbf { \pmb { t } } ) / \mathbf { d } \pmb { t }$ 仅含有三个不连续点，α值为多少？

2.11令

---

## 第 110 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \mathrm { e } ^ { - t } u ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 3 k )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { 4 } } y [ n - 1 ] + x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = u ( t - 3 ) - u ( t - 5 ) \quad \mathrm { ~ H ~ } \quad h ( t ) = \mathrm { e } ^ { - 3 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \bigg ( } { \frac { 1 } { 5 } } { \bigg ) } ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \tt e } ^ { - t } \cos ( 3 t ) u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } } { \mathrm { d } t } } y ( t ) + 4 y ( t ) = x ( t )\tag{P2. 17-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $S _ { 2 }$ :因果线性时不变系统， ${ \pmb y } \big [ { \pmb n } \big ] = { \pmb \alpha } { \pmb y } \big [ { \pmb n } - { \pmb 1 } \big ] + \beta { \pmb w } \big [ { \pmb n } \big ]$ $\pmb { x } [ \pmb { y } ]$ 与 $\gamma [ n ]$ 的关系由下面的差分方程给出：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = - \frac { 1 } { 8 } y [ n - 2 ] + \frac { 3 } { 4 } y [ n - 1 ] + x [ n ]
$$

[图像描述] part01_f2386de60f09c6cb696f2c3f57e3d8101ce85e286ba544ee35cda36b965bc65f.jpg

系统级联方框图，x[n]经S₁得w[n]再经S₂输出y[n]。

$$
x ( t ) = u ( t - 3 ) - u ( t - 5 ) \quad \mathrm { ~ H ~ } \quad h ( t ) = \mathrm { e } ^ { - 3 t } u ( t )
$$

(a) 计算 $y ( t ) = x ( t ) * h ( t )$ o

(b) 计算 $g ( t ) = ( \mathrm { d } x ( { t } ) / \mathrm { d } t ) * h ( t )$ o

(c) ${ \pmb g } ( t )$ 与y(t)有什么关系?

2.12令

$$
y ( t ) = \mathrm { e } ^ { - t } u ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 3 k )
$$

证明 $\ \cdot \ y ( t ) = A \mathbf { e } ^ { - t } , 0 \leqslant t < 3$ ，并求出A值。

2.

0 \leqslant t < 3$ ，并求出A值。

2.13 考虑一个离散时间系统 $S _ { 1 }$ ，其单位脉冲响应为

$$
h [ n ] = { \bigg ( } { \frac { 1 } { 5 } } { \bigg ) } ^ { n } u [ n ]
$$

(a) 求整数 A 以满足 $\pmb { h } \big [ \pmb { n } \big ] - A \pmb { h } \big [ \pmb { n } - 1 \big ] = \pmb { \delta } \big [ \pmb { n } \big ]$

(b)利用(a)的结果，求 $\pmb { S } _ { 1 }$ 的逆系统 $S _ { z }$ 是线性时不变的单位脉冲响应 $\pmb { g } [ \pmb { n } ]$

2.14 下面的单位冲激响应中哪些对应于稳定的线性时不变系统？

14 下面的单位冲激响应中哪些对应于稳定的线性时不变系统？

(a) $h _ { 1 } \left( t \right) = { \bf e } ^ { - \left( 1 - 2 { \bf j } \right) t } u { \left( t \right) }$ (b) $h _ { 2 } ( t ) = { \tt e } ^ { - t } { \cos } { \left( 2 t \right) } u ( t )$

2.15 下面的单位脉冲响应中哪些对应于稳定的线性时不变系统？

(a) $h _ { 1 } \left[ n \right] = n \cos { \left( \frac { \pi } { 4 } n \right) } u \left[ n \right]$ (b) $h _ { 2 } \left[ n \right] = 3 ^ { n } u \left[ { \bf \alpha } - n + 1 0 { \bf \alpha } \right]$

2.16 对下列各说法，判断是对还是错。

(a) 若 $n < N _ { \mathrm { \ell } }$ 时 $\pmb { x } \big [ \pmb { n } \big ] = 0$ 且 $n < N _ { 2 }$ 时

N _ { \mathrm { \ell } }$ 时 $\pmb { x } \big [ \pmb { n } \big ] = 0$ 且 $n < N _ { 2 }$ 时 $\pmb { h } \big [ \pmb { n } \big ] = \pmb { 0 }$ ，那么 $\pmb { n } < N _ { 1 } + N _ { 2 }$ 时 $x { \bigl [ } n { \bigr ] } * h { \bigl [ } n { \bigr ] } = 0$

(b) 若 $y [ n ] = x [ n ] * h [ n ]$ ，则y $n - 1 ] = x { \left[ { n - 1 } \right] } * h { \left[ { n - 1 } \right] }$ 0

(c) 若 $y ( t ) = x ( t ) * h ( t )$ ，则 $y ( \mathbf { \theta } - t ) = x ( \mathbf { \theta } - t ) * h ( \mathbf { \theta } - t )$ 0

(d) 若 $t > T _ { 1 }$ 时 $\pmb { x } ( t ) = \mathbf { 0 }$ 且 $t > T _ { 2 }$ 时 $h ( t ) = 0$ ，则 $t > T _ { 1 } + T _ { 2

= \mathbf { 0 }$ 且 $t > T _ { 2 }$ 时 $h ( t ) = 0$ ，则 $t > T _ { 1 } + T _ { 2 }$ 时 $x ( t ) * h ( t ) = 0 ,$

2.17 考虑一个线性时不变系统，其输入 ${ \bf \nabla } _ { \pmb { x } } ( \pmb { t } )$ 和输出 $\boldsymbol { y } ( t )$ 由下面的微分方程描述：

$$
{ \frac { \mathrm { d } } { \mathrm { d } t } } y ( t ) + 4 y ( t ) = x ( t )\tag{P2. 17-1}
$$

并且系统满足初始松弛的条件。

(a) 若 $x ( t ) = \mathbf { e } ^ { ( { - 1 + 3 } \mathrm { j } ) t } u ( t )$ ，求 $\gamma ( t ) _ { \mathrm { ~ c ~ } }$

(b) 注意到式(P2.

17-1)对 ${ \mathcal { R } } e \{ { \boldsymbol { x } } ( t ) \}$ 与 ${ \mathcal { R } } e \{ { \boldsymbol { y } } ( t ) \}$ 的关系也满足，若

$$
x ( t ) = { \tt e } ^ { - t } \cos ( 3 t ) u ( t )
$$

求该线性时不变系统的输出 $\boldsymbol { y } ( t )$ 0

2.18 考虑一个因果线性时不变系统，其输入 $\pmb { x } [ \pmb { n } ]$ 和输出 $\gamma [ n ]$ 由下面的差分方程给出：

$$
y [ n ] = { \frac { 1 } { 4 } } y [ n - 1 ] + x [ n ]
$$

若 ${ \pmb x } [ { \pmb n } ] = { \pmb \delta } [ { \pmb n } - 1 ]$ ，求 $\gamma [ n ]$ 0

2.19 考虑图 P2.

19 考虑图 P2.19 所示的两个系统 $S _ { \imath }$ 和 $S _ { 2 }$ 的级联：

$s _ { \mathfrak { r } }$ :因果线性时不变系统， ${ \pmb w } \big [ { \pmb n } \big ] = \frac { 1 } { 2 } { \pmb w } \big [ { \pmb n } - { \bf 1 } \big ] + { \pmb x } \big [ { \pmb n } \big ]$

$S _ { 2 }$ :因果线性时不变系统， ${ \pmb y } \big [ { \pmb n } \big ] = { \pmb \alpha } { \pmb y } \big [ { \pmb n } - { \pmb 1 } \big ] + \beta { \pmb w } \big [ { \pmb n } \big ]$

$\pmb { x } [ \pmb { y } ]$ 与 $\gamma [ n ]$ 的关系由下面的差分方程给出：

图 P2.19

$$
y [ n ] = - \frac { 1 } { 8 } y [ n - 2 ] + \frac { 3 } { 4 } y [ n - 1 ] + x [ n ]
$$

(a) 求α和 $\beta _ { \circ }$

(b) 给出 $S _ { \imath }$ 和 $S _ { z }$ 级联后的单位脉冲响应。

2.20 求下列积分。

---

## 第 111 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left( \mathbf { c } \right) \int _ { - \varepsilon } ^ { \varepsilon } u _ { 1 } \left( 1 - \tau \right) \cos ( 2 \pi \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 503ce15f6cbddfa1c374462fd6cc7f510e0eaef044123cec262a9.jpg) (a) (b) 图 P2.22 2.23 设h(t)是如图P2.23(a)所示的三角脉冲，x(t)为图P2.23(b)所示的单位冲激串，即 $$ x

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.21
Context: 2.22 对以下各对波形求单位冲激响应为h(t)的线性时不变系统对输入 x(t)的响应γ(t)，并概略画出结果。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (e) x(t) 和 h(t)如图 P2.22(c)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \pmb x } { \left[ \pmb n \right] } = { \pmb h } { \left[ \pmb n \right] } = \pmb { \alpha } ^ { n } { \pmb u } { \left[ \pmb n \right] }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { { \pmb x } } [ n ] = \alpha ^ { n } { \pmb u } [ n ] } \\
 { { { \pmb h } } [ n ] = \beta ^ { n } { \pmb u } [ n ] } \end{array} \biggr \} \alpha \not \simeq \beta
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { 2 } [ n ] = u [ n ] - u [ n - 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (d) x[n]和 h[n]如图 P2.21 所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 2.23 设h(t)是如图P2.23(a)所示的三角脉冲，x(t)为图P2.23(b)所示的单位冲激串，即

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } \delta ( t - k T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: h \big ( t \big ) = \mathrm { e } ^ { 2 t } u \big ( 1 - t \big )$ (c) x(t)和 h(t)如图P2.22(a)所示。 (d) x(t) 和 h(t) 如图 P2.22(b)所示。 (e) x(t) 和 h(t)如图 P2.22(c)所示。 (a) (b) ![](images/part01_e0ee11ad9664e06154c8fb313f01aa6f50d9699f

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { s } \sin ( 2 \pi t ) \delta ( t + 3 ) \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 。 (d) x(t) 和 h(t) 如图 P2.22(b)所示。 (e) x(t) 和 h(t)如图 P2.22(c)所示。 (a) (b) 图 P2.22 ![](images/part01_555cb810efdbd791bfb3e019de7328dd7fc4

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { ( ~ c ) } \ x \big [ { n } \big ] = \bigg ( \ - \frac { 1 } { 2 } \bigg ) ^ { n } u \big [ { n } - 4 \big ] \ , \ h \big [ { n } \big ] = 4 ^ { n } u \big [ 2 - n \big ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { \infty } u _ { 0 } \left( t \right) \cos \left( t \right) \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.22
Context: 3809930c4f91e4990903ba22c8488d8ac4d288df1e60fbe3c4761.jpg) (a) (b) 图 P2.22 2.23 设h(t)是如图P2.23(a)所示的三角脉冲，x(t)为图P2.23(b)所示的单位冲激串，即 $$ x ( t ) = \sum _ { k = - \infty } ^ { + \infty } \delta ( t - k T ) $$ 对下列T值，求出并画出 $\begin

[图像描述] part01_1b9ad728a2e503ce15f6cbddfa1c374462fd6cc7f510e0eaef044123cec262a9.jpg

sinπt的一个周期波形x(t)，横轴t从0到2，先正半周后负半周，标注为一个周期。

[图像描述] part01_3e734e560c33b1618d9884eb924fbc1a23f2b6437f2f1d64e0c1a51d19039adc.jpg

离散序列x[n]，n=0至5为等高竖杆并标高度1，两侧为零点，横轴n。

[图像描述] part01_555cb810efdbd791bfb3e019de7328dd7fc44e1c0bd1d07681ed1f118a52d349.jpg

三角形脉冲h(t)，t=0处高度1，随t线性下降到t=1处归零。

[图像描述] part01_b310a964b036f6f0cb50cf95c5c5e6352942eb124ee509f6c967fb101f852cea.jpg

直线波形x(t)=at+b，标注截距b与斜率a，横轴t。

$$
\int _ { - \infty } ^ { \infty } u _ { 0 } \left( t \right) \cos \left( t \right) \mathrm { d } t
$$

$$
\int _ { 0 } ^ { s } \sin ( 2 \pi t ) \delta ( t + 3 ) \mathrm { d } t
$$

$$
\left( \mathbf { c } \right) \int _ { - \varepsilon } ^ { \varepsilon } u _ { 1 } \left( 1 - \tau \right) \cos ( 2 \pi \tau ) \mathrm { d } \tau
$$

基本题

2.

21 计算下列各对信号的卷积 $y [ n ] = x [ n ] * h [ n ]$ o

$$
\begin{array} { l } { { { \pmb x } } [ n ] = \alpha ^ { n } { \pmb u } [ n ] } \\
 { { { \pmb h } } [ n ] = \beta ^ { n } { \pmb u } [ n ] } \end{array} \biggr \} \alpha \not \simeq \beta
$$

$$
{ \pmb x } { \left[ \pmb n \right] } = { \pmb h } { \left[ \pmb n \right] } = \pmb { \alpha } ^ { n } { \pmb u } { \left[ \pmb n \right] }
$$

$$
\mathrm { ( ~ c ) } \ x \big [ { n } \big ] = \bigg ( \ - \frac { 1 } { 2 } \bigg ) ^ { n } u \big [ { n } - 4 \big ] \ , \ h \big [ { n } \big ] = 4 ^ { n } u \big [ 2 - n \big ]
$$

(d) x[n]和 h[n]如图 P2.21 所示。

\ h \big [ { n } \big ] = 4 ^ { n } u \big [ 2 - n \big ]
$$

(d) x[n]和 h[n]如图 P2.21 所示。



图 P2.21

2.22 对以下各对波形求单位冲激响应为h(t)的线性时不变系统对输入 x(t)的响应γ(t)，并概略画出结果。

(a) $x ( t ) = { \mathrm { e } } ^ { - \alpha t } u ( t ) , h ( t ) = { \mathrm { e } } ^ { - \beta t } u ( t )$ (分别在 $\alpha \neq \beta$ 和 ${ \pmb { \alpha } } = \pmb { \beta }$ 时完成)

(b) $x ( t ) = u \big ( t \big ) - 2 u \big ( t - 2 \big ) + u \big ( t - 5 \big ) , h \big ( t \big ) = \mathrm { e } ^ { 2 t } u \big ( 1 - t \big )$

(c) x(t)和 h(t)如图P2.22(a)所示。

(d) x(t) 和 h(t) 如图 P2.22(b)所示。

(e) x(t) 和 h(t)如图 P2.22(c)所示。



(a)

(a)



(b)

图 P2.22



2.23 设h(t)是如图P2.23(a)所示的三角脉冲，x(t)为图P2.23(b)所示的单位冲激串，即

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } \delta ( t - k T )
$$

对下列T值，求出并画出 $\begin{array} { r } { y ( t ) = x ( t ) * h ( t ) } \end{array}$

(a) T =4 (b) T=2 (c) T=3/2 (d) T = 1

2.24 考虑图P2.24(a)中的三个因果线性时不变系统的级联，单位脉冲响应 $ { \boldsymbol { h } } _ { 2 }  { \left[ \pmb { n } \right] }$ 为

$$
h _ { 2 } [ n ] = u [ n ] - u [ n - 2 ]
$$

整个系统的单位脉冲响应如图P2.24(b)所示。

24(b)所示。

(a) 求 $\boldsymbol { h } _ { 1 } \left[ n \right]$ 0

(b)求整个系统对输入 ${ \pmb x } { \left[ \pmb n \right] } = \delta { \left[ \pmb n \right] } - \delta { \left[ \pmb n - 1 \right] }$ 的响应。

---

## 第 112 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A _ { \nu } = \int _ { - \infty } ^ { + \infty } \nu ( t ) \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 3 ^ { n } u [ - n - 1 ] + \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ] \textmd { \textmu } h [ n ] = \left( { \frac { 1 } { 4 } } \right) ^ { n } u [ n + 3 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.23 图 P2.24
Context: 2.25 令信号

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A _ { y } = A _ { x } A _ { h }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 89

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] * h [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _ { 1 } \left[ n \right]$ 0 (b)求整个系统对输入 ${ \pmb x } { \left[ \pmb n \right] } = \delta { \left[ \pmb n \right] } - \delta { \left[ \pmb n - 1 \right] }$ 的响应。 图 P2.23 图 P2.24 ## 2.25 令信号 $$ y [ n ] = x [ n ] * h [ n ] $$ 其中 $$ x [ n ] = 3 ^ { n } u [ - n - 1 ] + \left( { \frac { 1 } { 3 } } \right) ^ { n } u [

[图像描述] part01_79c89127622e2d9b098834deb666730ceeb23b8f33a98c6ba4c34ab32f4af783.jpg

三角脉冲h(t)，t=-1升起、0处峰1、t=1降回零。

[图像描述] part01_df5070b8d54b8b5f602ccd58e0c6c7be822f2da118ed9a9357a08474e72e15a9.jpg

周期冲激串x(t)，在t=-2T、-T、0、T、2T处向上冲激箭头，标1/T。

图 P2.23
图 P2.24

2.25 令信号

$$
y [ n ] = x [ n ] * h [ n ]
$$

其中

$$
x [ n ] = 3 ^ { n } u [ - n - 1 ] + \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ] \textmd { \textmu } h [ n ] = \left( { \frac { 1 } { 4 } } \right) ^ { n } u [ n + 3 ]
$$

(a) 不利用卷积的分配律性质求 $\gamma [ n ]$

（b)利用卷积的分配律性质求 $\gamma [ n ]$ 0

2.26 考虑求 $y [ n ] = x _ { 1 } \left[ n \right] * x _ { 2 } \left[ n \right] * x _ { 3 } \left[ n \right]$ 的值，其中 $x _ { 1 } \left[ { \mathsf { \Omega } } n \right] = ( 0 . 5 ) ^ { n } u \left[ { \mathsf { \Omega } } n \right] ,

5 ) ^ { n } u \left[ { \mathsf { \Omega } } n \right] , \ x _ { 2 } \left[ { \mathsf { \Omega } } n \right] = \mathbf { \dot { u } } \left[ { \mathsf { \Omega } } n + 3 \right]$ 且 $x _ { 3 } \left[ n \right] =$ δ $\pmb { n } ] - \delta [ \pmb { n } - 1 ]$ o

(a) 求卷积 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right] * { \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 0

(b) 将(a)的结果与 ${ \pmb x } _ { 3 } \left[ n \right]$ 卷积，以求 $\gamma [ n ]$ o

(c) 求卷积 ${ \pmb x } _ { 2 } \left[ n \right] * { \pmb x } _ { 3 } \left[ { \pmb n } \right]$

(d) 将(c)的结果与 $\pmb { x } _ { 1 } \left[ \pmb { n } \right]$ 卷积，以求 $\gamma [ n ]$

2.

27 定义一个连续时间信号v(t)下的面积为

$$
A _ { \nu } = \int _ { - \infty } ^ { + \infty } \nu ( t ) \mathrm { d } t
$$

证明：若 $y ( t ) = x ( t ) * h ( t )$ ，则

$$
A _ { y } = A _ { x } A _ { h }
$$

2.28 下面均为离散时间线性时不变系统的单位脉冲响应，试判定每一系统是否是因果和/或稳定的。陈述理由。(a) $h [ n ] = \bigg ( \frac { 1 } { 5 } \bigg ) ^ { n } u [ n ]$ (b) $h [ n ] = ( 0 .

(a) $h [ n ] = \bigg ( \frac { 1 } { 5 } \bigg ) ^ { n } u [ n ]$ (b) $h [ n ] = ( 0 . 8 ) ^ { n } u [ n + 2 ]$ (c) $h \left[ { \pmb n } \right] = { \bigg ( } \frac { 1 } { 2 } { \bigg ) } ^ { n } u \left[ { \bf \alpha } - { \pmb n } \right]$ (d) $h \big [ { \pmb n } \big ] = \big ( { \pmb 5 } \big ) ^ { \pmb { n } } { \pmb u } \big [ 3 - { \pmb n } \big ]$ (e) $h \big [ \boldsymbol { n } \big ] = \bigg ( - \frac { 1 } { 2 } \bigg ) ^ { n } u \big [ \boldsymbol { n } \big ] + \big ( 1 . 0 1 \big ) ^ { n } u \big [ \boldsymbol { n } - 1 \big ]$ (f) $h \big [ \boldsymbol { n } \big ] = \bigg ( - \frac { 1 } { 2 } \bigg ) ^ { n } u \big [ \boldsymbol { n } \big ] + \big ( 1 .

0 1 \big ) ^ { n } u \big [ 1 - \boldsymbol { n } \big ]$ (g) $h [ n ] = n { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { n } u { \big [ } n - 1 { \big ] }$

2.29下面均为连续时间线性时不变系统的单位冲激响应，试判定每一系统是否是因果和/或稳定的。陈述理由。(a) $h ( t ) = { \bf e } ^ { - 4 t } u ( t - 2 )$ (b) $h ( t ) = \mathbf { e } ^ { - 6 t } u ( 3 - t )$ (c) $h ( t ) = \mathbf { e } ^ { - 2 t } u \big ( t + 5 0 \big )$ (d) $h ( t ) = \mathrm { e } ^ { 2 t } u \big ( - 1 - t \big )$ (e) $h ( t ) = \mathbf { e } ^ { - 6 | t | }$ (f) $h ( t ) = t \mathrm { e } ^ { - t } u ( t )$

---

## 第 113 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { p } [ n ] - { \frac { 1 } { 2 } } y _ { p } [ n - 1 ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )\tag{P2.33-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + 2 y [ n - 1 ] = x [ n ] + 2 x [ n - 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 设 $$
x [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]\tag{P2.32-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]\tag{P2.32-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r l } & { } & { x _ { 1 } ( t ) = 0 , } & & { t < t _ { 1 } } \\
 & { } & { x _ { 2 } ( t ) = 0 , } & & { t < t _ { 2 } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { h } [ n ] - { \frac { 1 } { 2 } } y _ { h } [ n - 1 ] = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = A \left( { \frac { 1 } { 2 } } \right) ^ { n } + B \left( { \frac { 1 } { 3 } } \right) ^ { n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { h } [ n ] = A { \binom { 1 } { 2 } } ^ { n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + 2 y [ n - 1 ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{P2.32-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { ~ ( ~ g ~ ) ~ } h ( t ) = \big ( 2 \mathbf { e } ^ { - t } - \mathbf { e } ^ { ( t - 1 0 0 ) / 1 0 0 } \big ) u ( t )
$$

[图像描述] part01_65d634fb9c9b73ed0b0c243763c66b2a3a2339f9d125abc570a9d12dcb92f5c8.jpg

离散序列x[n]，n=-1至3有竖杆标幅度1、2、3，n=0处最高。

$$
\mathrm { ~ ( ~ g ~ ) ~ } h ( t ) = \big ( 2 \mathbf { e } ^ { - t } - \mathbf { e } ^ { ( t - 1 0 0 ) / 1 0 0 } \big ) u ( t )
$$

2.30 考虑一阶差分方程

$$
y [ n ] + 2 y [ n - 1 ] = x [ n ]
$$

并设系统初始松弛，即若 $n < n _ { 0 }$ 时 $\scriptstyle { \mathbf { \mathfrak { x } } } [ n ] = 0$ ，则 $n < n _ { 0 }$ 时 $\gamma [ n ] = 0$ ，求该系统的单位脉冲响应。可以将该方程重新安排成将 $\gamma [ n ]$ 用 $\gamma [ n - 1 ]$ 和 $\pmb { x } [ \pmb { n } ]$ 来表示求解，这样依次得出 $y [ 0 ] , y [ 1 ] , y [ 1 2 ] , \cdots { \frac { \not  } { - 1 } }$ a

2.

y [ 1 ] , y [ 1 2 ] , \cdots { \frac { \not  } { - 1 } }$ a

2.31 考虑一个初始松弛的线性时不变系统，其差分方程为

$$
y [ n ] + 2 y [ n - 1 ] = x [ n ] + 2 x [ n - 2 ]
$$

利用递归过程求该系统对图P2.31所示的输入 $\pmb { x } [ \pmb { n } ]$ 的响应。

2.32 考虑一个差分方程

$$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{P2.32-1}
$$

设



$$
x [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]\tag{P2.32-2}
$$

图 P2.31

假定解 $y [ n ]$ 由式(P2.

32-2}
$$

图 P2.31

假定解 $y [ n ]$ 由式(P2.32-1)的一个特解 $\gamma _ { p } [ n ]$ 和一个满足下列方程：

$$
y _ { h } [ n ] - { \frac { 1 } { 2 } } y _ { h } [ n - 1 ] = 0
$$

的齐次解 $\boldsymbol { y } _ { h } \left[ n \right]$ 组成，

(a) 证明，齐次解 $y _ { h } \left[ n \right]$ 为

$$
y _ { h } [ n ] = A { \binom { 1 } { 2 } } ^ { n }
$$

(b) 求得的特解 $\gamma _ { p } [ n ]$ 满足

$$
y _ { p } [ n ] - { \frac { 1 } { 2 } } y _ { p } [ n - 1 ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]
$$

假设 $\scriptstyle y _ { p } [ n ]$ 具有形式为 $B { \left( \frac { 1 } { 3 } \right) } ^ { n } , n { \geqslant } 0$ ，将其代入以上方程以确定B值。

n { \geqslant } 0$ ，将其代入以上方程以确定B值。

(c)假设由式(P2.32-1)给出的线性时不变系统初始松弛，其输入为式(P2.32-2)所示。因为 $\pmb { n } < \mathbf { 0 }$ 时$\pmb { x } \big [ \pmb { n } \big ] = \mathbf { 0 }$ ，所以就有 $\pmb { n } < \mathbf { 0 }$ 时 $\pmb { y } [ \pmb { n } ] = \pmb { 0 } _ { \pmb { \mathrm { c } } }$ 同时，根据上面的(a)和(b)， $\scriptstyle n \geq$ 时 $\gamma [ n ]$ 就为

$$
y [ n ] = A \left( { \frac { 1 } { 2 } } \right) ^ { n } + B \left( { \frac { 1 } { 3 } } \right) ^ { n }
$$

为了求出未知常数A，必须在 $\scriptstyle n \geqslant 0$ 给出某一个 $\gamma [ n ]$ 的值。利用初始松弛条件和式(P2.32-1)及式(P2.

利用初始松弛条件和式(P2.32-1)及式(P2.32-2)确定 $\Im [ 0 ]$ ，根据这个值确定 $A _ { \circ }$ 这样计算，就会得到差分方程式(P2.32-1)在初始松弛条件下，当输入 ${ \pmb x } [ { \pmb n } ]$ 由式(P2.32-2)给出时的解。

2.33 一个系统的输入 ${ \pmb x } ( t )$ 和输出 $y ( t )$ 满足如下一阶微分方程：

$$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )\tag{P2.33-1}
$$

同时系统也满足初始松弛条件。

33-1}
$$

同时系统也满足初始松弛条件。

(a)(i) 当输入 $\pmb { x } _ { 1 } ( t ) = \mathbf { e } ^ { 3 t } \pmb { u } ( t )$ 时，求系统输出 $\boldsymbol { y } _ { 1 } \left( t \right)$

(ii) 当输入 $x _ { 2 } ( t ) = \mathrm { e } ^ { 2 t } u ( t )$ 时，求系统输出 $y _ { 2 } \left( t \right)$ o

(iii) 当输入 $x _ { 3 } ( t ) = \alpha \mathrm { e } ^ { 3 t } u ( t ) + \beta \mathrm { e } ^ { 2 t } u ( t )$ 时， $\pmb { \alpha }$ 和 $\beta$ 是实数，求系统输出 $y _ { 3 } \left( t \right)$ 。

证明： $\mathbf { \dot { y } _ { 3 } } \left( \ t \right) \mathbf { \dot { \eta } } =$ $\alpha y _ { 1 } \left( t \right) + \beta y _ { 2 } \left( t \right)$ 0

(iv) 现在令 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 为任意信号，且

$$
\begin{array} { r l r l } & { } & { x _ { 1 } ( t ) = 0 , } & & { t < t _ { 1 } } \\
 & { } & { x _ { 2 } ( t ) = 0 , } & & { t < t _ { 2 } } \end{array}
$$

---

## 第 114 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathbf { b } ) \ x _ { 2 } ( t ) = { \left\{ \begin{array} { l l } { 0 , \ } & { t < - 1 } \\
 { 1 , \ } & { t > - 1 } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 3 } ( t ) = \alpha y _ { 1 } ( t ) + \beta y _ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 2 } ( t ) = y _ { 1 } ( t - T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } y [ n - 1 ] + x [ n ]
$$

设 $y _ { 1 } \left( t \right)$ 是系统对输入 ${ \pmb x } _ { 1 } \left( t \right)$ 的输出， $y _ { 2 } ( t )$ 是系统对输入 ${ \pmb x } _ { 2 } ( t )$ 的输出， $y _ { 3 } \left( t \right)$ 是对 $x _ { 3 } ( t ) = \alpha x _ { 1 } ( t ) +$ $\beta { { \alpha } _ { 2 } } \left( t \right)$ 的输出，证明：

$$
y _ { 3 } ( t ) = \alpha y _ { 1 } ( t ) + \beta y _ { 2 } ( t )
$$

因此可得该系统是线性的。

(b)(i) 当 $\mathbf { \boldsymbol { x } } _ { 1 } \left( t \right) = K \mathbf { \mathrm { e } } ^ { 2 t } \mathbf { \boldsymbol { u } } ( t )$ 时，求系统输出 $y _ { 1 } \left( t \right)$

(ii)当 $x _ { 2 } \left( t \right) = K \mathrm { e } ^ { 2 \left( t - T \right) } u \left( t - T \right)$ 时，求系统输出 $y _ { 2 } \left( t \right) ,

$ 并证明 $: y _ { 2 } \left( t \right) = y _ { 1 } \left( t - T \right)$ 0

(iii) 现在设 ${ \boldsymbol { x } } _ { 1 } \left( t \right)$ 是任意信号，且有 $t < t _ { 0 }$ 时 ${ \pmb x } _ { 1 } \left( t \right) = { \bf 0 }$ ，令 $y _ { 1 } \left( t \right)$ 是系统对输入 ${ \boldsymbol { x } } _ { 1 } \left( t \right)$ 的输出，$\gamma _ { 2 } \left( t \right)$ 是系统对 $x _ { 2 } \left( t \right) = x _ { 1 } \left( t - T \right)$ 的输出，证明：

$$
y _ { 2 } ( t ) = y _ { 1 } ( t - T )
$$

因此可得该系统是时不变的。再与(a)所得结论联系起来，所给系统是线性时不变的。因为系统满足初始松弛条件，所以它也是因果的。

2.34 初始松弛的条件相应于在输入信号所加入时刻的零附加条件。

2.34 初始松弛的条件相应于在输入信号所加入时刻的零附加条件。本题要证明，如果附加条件是非零的，或者它总是在某一固定时刻给出，而不考虑输入信号何时加入，那么相应的系统就不可能是线性时不变的。考虑一个系统，其输入 ${ \boldsymbol { x } } ( t )$ 和输出 $y ( t )$ 满足式(P2.33-1)的一阶微分方程。

（a)给定附加条件 $y ( 1 ) = 1$ ，用一个反例证明：系统不是线性的。

(b)给定附加条件 $y ( 1 ) = 1$ ，用一个反例证明：系统不是时不变的。

（c)给定附加条件 $y ( 1 ) = 1$ ，证明：系统是增量线性的。

(d)给定附加条件 $y ( 1 ) = 0$ ，证明：系统是线性的，但不是时不变的。

（e)给定附加条件 $y ( 0 ) + y ( 4 ) = 0$ ，证明：系统是线性的，但不是时不变的。

2.

（e)给定附加条件 $y ( 0 ) + y ( 4 ) = 0$ ，证明：系统是线性的，但不是时不变的。

2.35 在前一个题中看到，在某一固定时刻应用附加条件，而不考虑输入信号加入的时刻，会导致相应的系统不是时不变的。本题将研究固定时刻的附加条件对系统因果性的影响。现考虑一个系统的输入$x ( t )$ 和输出 $\boldsymbol { y } ( t )$ 满足式(P2.33-1)给出的一阶微分方程。假设与该微分方程有关的附加条件是 $y ( 0 ) =$ $0 _ { \circ }$ 求系统对下列两个输入的系统输出：

(a) $x _ { 1 } \left( t \right) = 0$ ，对所有t

$$
( \mathbf { b } ) \ x _ { 2 } ( t ) = { \left\{ \begin{array} { l l } { 0 , \ } & { t < - 1 } \\
 { 1 , \ } & { t > - 1 } \end{array} \right. }

\ } & { t < - 1 } \\
 { 1 , \ } & { t > - 1 } \end{array} \right. }
$$

凭直观观察，若 $y _ { 1 } \left( t \right)$ 是对输入 ${ \pmb x } _ { 1 } \left( t \right)$ 的输出， $y _ { 2 } \left( t \right)$ 是对 ${ \pmb x } _ { 2 } \left( t \right)$ 的输出，那么即使 $x _ { 1 } \left( t \right)$ 和 ${ \boldsymbol x } _ { 2 } \left( t \right)$ 在 $t < - 1$ 时是完全一样的， $y _ { 1 } \left( t \right)$ 和 $y _ { 2 } \left( t \right)$ 在 $t < - 1$ 时也是不同的。以这一点作为证明的基础来得出所给系统不是因果的。

2.

以这一点作为证明的基础来得出所给系统不是因果的。

2.36 考虑一个离散时间系统，其输入 $\pmb { x } [ \pmb { n } ]$ 和输出 $\gamma [ n ]$ 的关系由下列差分方程给出：

$$
y [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } y [ n - 1 ] + x [ n ]
$$

(a)证明：若该系统满足初始松弛条件，即若 $n < n _ { 0 }$ 时 $\scriptstyle { \mathbf {  { x } } } [ n ] = 0$ ，则 $n < n _ { 0 }$ 时 $\gamma [ n ] = 0$ ，那么该系统是线性和时不变的。

（b）证明，若系统不满足初始松弛条件，而是利用附加条件 $\gamma [ n ] = 0$ ，那么它不是因果的。提示：利用类似于习题2.35的证明方法。

2.37 考虑一个系统其输入和输出关系由式(P2.

提示：利用类似于习题2.35的证明方法。

2.37 考虑一个系统其输入和输出关系由式(P2.33-1)的一阶微分方程给出，假定系统满足初始松弛条件，即若 $t > t _ { 0 }$ 时 ${ \pmb x } ( t ) = { \bf 0 }$ ，则 $t > t _ { 0 }$ 时 $\begin{array} { r } { y ( t ) = 0 , } \end{array}$ 证明：该系统不是因果的。提示：对该系统考虑两个输入，${ \boldsymbol { x } } _ { \mathrm { 1 } } \left( t \right) = 0$ 和 $x _ { 2 } { \mathit { \ ( t ) } } = \mathbf { e } ^ { t } { \mathit { ( u ( t ) - u ( t - 1 ) ) } }$ ，其输出分别为 $\boldsymbol { y } _ { 1 } \left( t \right)$ 和 $\gamma _ { 2 } \left( t \right)$ ，然后证明：对于 $t < 0$ 有 $y _ { 1 } \left( t \right) \neq$ $y _ { 2 } \left( t \right)$ o

2.

38 对于由下列差分方程描述的因果线性时不变系统，画出它们的方框图表示。

(a) $y [ n ] = { \frac { 1 } { 3 } } y [ n - 1 ] + { \frac { 1 } { 2 } } x [ n ]$ (b) $y [ n ] = { \frac { 1 } { 3 } } y [ n - 1 ] + x [ n - 1 ]$

2.39 对于由下列微分方程描述的因果线性时不变系统，画出它们的方框图表 $\vec { \mathcal { P } } _ { \textsc { i } }$ (a) $y ( t ) = - \left( \frac { 1 } { 2 } \right) \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 4 x ( t )$ (b) $\frac { \mathrm { d } \gamma ( t ) } { \mathrm { d } t } + 3 \gamma ( t ) = x ( t )$

---

## 第 115 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( \sigma ) g ( t - \tau - \sigma ) \mathrm { d } \tau \mathrm { d } \sigma
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } \left\{ u [ n + 2 ] - u [ n - 2 ] \right\}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.40
Context: (b)利用(a)的结果，再与卷积性质结合起来，求一个序列$h [ n ]$ ，使之满足 $$
x [ n ] * h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } \left\{ u [ n + 2 ] - u [ n - 2 ] \right\}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = u ( t + 0 . 5 ) - u ( t - 0 . 5 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b)考虑两个线性时不变系统，其单位脉冲响应 $\pmb { h } _ { 1 } \left[ \pmb { n } \right]$ 和 $ h _ { 2 } [ n ]$ 分别如图P2.43(a)所示。这两个系统按图 P2.43(b)级联，令 ${ \pmb x } [ { \pmb n } ] = { \pmb u } [ { \pmb n } ]$ o

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathrm { e } ^ { \mathrm { i } \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \alpha ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.43
Context: 第 2 章 线性时不变系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
[ x ( t ) * h ( t ) ] * g ( t ) = x ( t ) * [ h ( t ) * g ( t ) ]\tag{P2.43-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t } \mathrm { e } ^ { - ( t - \tau ) } x ( \tau - 2 ) \mathrm { d } \tau
$$

[图像描述] part01_832762b6c0ad96bfe730ddeeb2931780a3f31abc5e99e5005f02daec25d11409.jpg

序列h₁[n]=(-1/2)^n u[n]，n≥0处正负交替递减竖杆，标1/2、-1/4。

深入题

2.40（a)考虑一个线性时不变系统，其输入和输出关系通过如下方程联系：

$$
y ( t ) = \int _ { - \infty } ^ { t } \mathrm { e } ^ { - ( t - \tau ) } x ( \tau - 2 ) \mathrm { d } \tau
$$

求该系统的单位冲激响应h(t)?

(b)当输入x(t)如图P2.40所示时，求系统的响应。

2.41 有一个信号

$$
x [ n ] = \alpha ^ { n } u [ n ]
$$

(a) 画出 ${ \pmb g } \big [ { \pmb n } \big ] = { \pmb x } \big [ { \pmb n } \big ] - \pmb { \alpha } { \pmb x } \big [ { \pmb n } - { \pmb 1 } \big ]$ 0

(b)利用(a)的结果，再与卷积性质结合起来，求一个序列$h [ n ]$ ，使之满足

图 P2.40

$$
x [ n ] * h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } \left\{ u [ n + 2 ] - u [ n - 2 ] \right\}
$$

2.42 假定信号

$$
x ( t ) = u ( t + 0 . 5 ) - u ( t - 0 .

5 ) - u ( t - 0 . 5 )
$$

与下列信号h(t)卷积：

$$
h ( t ) = \mathrm { e } ^ { \mathrm { i } \omega _ { 0 } t }
$$

(a) 确定一个 ${ \pmb \omega } _ { 0 }$ 值，保证 $y ( 0 ) = 0$ ，其中 $\begin{array} { r } { y ( t ) = x ( t ) * h ( t ) } \end{array}$ 0

(b)你认为上述答案是唯一的吗？

2.43 卷积的一个重要性质是满足结合律，本题将验证并说明这个性质。

(a) 证明

$$
[ x ( t ) * h ( t ) ] * g ( t ) = x ( t ) * [ h ( t ) * g ( t ) ]\tag{P2.43-1}
$$

利用式(P2.43-1)两边都等于

$$
\int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( \sigma ) g ( t - \tau - \sigma ) \mathrm { d } \tau \mathrm { d } \sigma
$$

来证明。

(b)考虑两个线性时不变系统，其单位脉冲响应 $\pmb { h } _ { 1 } \left[ \pmb { n } \right]$ 和 $ h _ { 2 } [ n ]$ 分别如图P2.43(a)所示。这两个系统按图 P2.43(b)级联，令 ${ \pmb x } [ { \pmb n } ] = { \pmb u } [ { \pmb n } ]$ o



图 P2.43

---

## 第 116 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 2.45(a)证明，若一个线性时不变系统对x(t)的响应是输出y(t)，则该系统对 $$
x ^ { \prime } ( t ) = { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ^ { \prime } ( t ) = \operatorname* { l i m } _ { h \to 0 } { \frac { x ( t ) - x ( t - h ) } { h } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \delta [ n ] - a \delta [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (iii)利用图P2.45所示的系统来解。 (b)说明下列关系的正确性：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { 1 } [ n ] = \sin 8 n \textrm { \textmu } h _ { 2 } [ n ] = a ^ { n } u [ n ] , | a | < 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ast h ( t ) = 0 , | t | > T _ { 3 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { ( i i ) } } \quad y ( t ) \ = \ \left( \int _ { - \infty } ^ { t } x ( \tau ) { \mathrm { d } } \tau \right) * h ^ { \prime } ( t ) \ = \ \int _ { - \infty } ^ { t } \left[ x ^ { \prime } ( \tau ) * h ( \tau ) \right] { \mathrm { d } } \tau \ = \ x ^ { \prime } ( t ) * \left( \int _ { - \infty } ^ { t } h ( \tau ) { \mathrm { d } } \tau \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ^ { \prime } ( t ) = { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 0 , \lvert t \rvert > T _ { 1 } \mathrm { ~ H ~ } h ( t ) = 0 , \lvert t \rvert > T _ { 2 }
$$

[图像描述] part01_0959f11676db5f7c1a004fd15f39e25f0b768a52eaf0220f76e29d3da367698f.jpg

矩形脉冲h(t)，t=-2至-1间高度1的方脉冲，另在t=6处有一窄脉冲，横轴为t。

[图像描述] part01_85bcafd0d74d76eaa813e22d64183064920584ff3a8f32b62626d4f79c6739ba.jpg

系统级联方框图，x(t)经h₁(t)与h₂(t)两模块串联输出y(t)。

(i) 先计算 ${ \pmb w } [ { \pmb n } ] = { \pmb x } [ { \pmb n } ] \ast { \pmb h } _ { 1 } [ { \pmb n } ]$ ，然后再计算 $y [ n ] = w [ n ] * h _ { 2 } [ n ]$ ，也就是按 $\boldsymbol { y } [ \boldsymbol { n } ] = [ \boldsymbol { x } [ \boldsymbol { n } ] \ast$ $h _ { 1 } \left[ n \right] \mathrm { ] } * h _ { 2 } \left[ n \right]$ 来求 $y [ n ]$

(ii) 先将 $\displaystyle h _ { 1 } \left[ n \right]$ 和 $h _ { 2 } [ n ]$ 卷积，得出 ${ \pmb g } \left[ { \pmb n } \right] = h _ { 1 } \left[ { \pmb n } \right] * h _ { 2 } \left[ { \pmb n } \right]$ ，然后再将 ${ \pmb x } [ { \pmb n } ]$ 与 ${ \pmb { g } } [ { \pmb { n } } ]$ 卷积，求出 $y [ n ] = x [ n ] * \left[ h _ { 1 } \left[ \thinspace n \right] * h

[ { \pmb { n } } ]$ 卷积，求出 $y [ n ] = x [ n ] * \left[ h _ { 1 } \left[ \thinspace n \right] * h _ { 2 } \left[ \thinspace n \right] \right] .$ 0

(i)\~(ii)的结果应该相同，这就说明了离散时间卷积的结合律性质。

(c)再次考虑图P2.43(b)所示两个线性时不变系统的级联，这时

$$
h _ { 1 } [ n ] = \sin 8 n \textrm { \textmu } h _ { 2 } [ n ] = a ^ { n } u [ n ] , | a | < 1
$$

输入是

$$
x [ n ] = \delta [ n ] - a \delta [ n - 1 ]
$$

求输出 $\gamma [ n ]$ 。提示：利用卷积性质的结合律和交换律将大大方便此题的求解。

2.44（a)若

$$
x ( t ) = 0 , \lvert t \rvert > T _ { 1 } \mathrm { ~ H ~ } h ( t ) = 0 ,

2.44（a)若

$$
x ( t ) = 0 , \lvert t \rvert > T _ { 1 } \mathrm { ~ H ~ } h ( t ) = 0 , \lvert t \rvert > T _ { 2 }
$$

则

$$
x ( t ) \ast h ( t ) = 0 , | t | > T _ { 3 }
$$

$T _ { 3 }$ 是某个正数。试用 $T _ { \imath }$ 和 $T _ { 2 }$ 来表示 $T _ { 3 }$ o

(b)一个离散时间线性时不变系统的输入为 ${ \pmb x } [ { \pmb n } ]$ ，单位脉冲响应为 $\boldsymbol { h } \left[ \boldsymbol { n } \right]$ ，且输出为 $\gamma [ n ]$ 。

若已知$h [ n ]$ 在 $N _ { 0 } \leqslant n \leqslant N _ { 1 }$ 区间以外都是零，而已知 ${ \pmb x } \left[ { \pmb n } \right]$ 在 $N _ { 2 } \leqslant n \leqslant N _ { 3 }$ 区间以外都是零，那么输出$\gamma [ n ]$ 除了在某一区间 $N _ { 4 } \leqslant n \leqslant N _ { 5 }$ 内，在其余地方也都是零。

(i) 利用 $N _ { 0 } , N _ { 1 } , N _ { 2 }$ 和 $N _ { 3 }$ 来求出 $N _ { 4 }$ 和 $N _ { 5 }$ o

(ii) 若间隔 $N _ { 0 } \leqslant n \leqslant N _ { 1 }$ 长度为 $M _ { h } ,

N _ { 2 } \leqslant n \leqslant N _ { 3 }$ 长度为 $M _ { x }$ ，而 $N _ { 4 } \leqslant n \leqslant N _ { 5 }$ 长度为 $M _ { y }$ ，试用 $M _ { h }$ 和$M _ { x }$ 来表示 $M _ { y }$

(c)考虑一个离散时间线性时不变系统，它具有这么一个特点，即若对全部 $n { \geqslant } 1 0 , ~ x \left[ ~ n \right] = 0$ ，则对所有的 $n \geqslant 1 5$ 都有 $\scriptstyle { y [ n ] = 0 }$ 。系统单位脉冲响应 $h [ n ]$ 必须满足什么条件才有此特性？

(d)有一个线性时不变系统的单位冲激响应如图P2.44所示。为了确定y(0)，必须要知道在什么一个区间上的 $x ( t ) ?$

2.45(a)证明，若一个线性时不变系统对x(t)的响应是输出y(t)，则该系统对

45(a)证明，若一个线性时不变系统对x(t)的响应是输出y(t)，则该系统对



$$
x ^ { \prime } ( t ) = { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } }
$$

的响应是 $y ^ { \prime } ( t )$ 。做这道题有三种不同的方法：

图 P2.44

(i) 直接由线性和时不变性，并根据

$$
x ^ { \prime } ( t ) = \operatorname* { l i m } _ { h \to 0 } { \frac { x ( t ) - x ( t - h ) } { h } }
$$

（ii)通过将卷积积分取微分来解。

(iii)利用图P2.45所示的系统来解。



(b)说明下列关系的正确性：

(i) $y ^ { \prime } ( t ) = x ( t ) * h ^ { \prime } ( t )$

图 P2.

(b)说明下列关系的正确性：

(i) $y ^ { \prime } ( t ) = x ( t ) * h ^ { \prime } ( t )$

图 P2.45

$$
{ \mathrm { ( i i ) } } \quad y ( t ) \ = \ \left( \int _ { - \infty } ^ { t } x ( \tau ) { \mathrm { d } } \tau \right) * h ^ { \prime } ( t ) \ = \ \int _ { - \infty } ^ { t } \left[ x ^ { \prime } ( \tau ) * h ( \tau ) \right] { \mathrm { d } } \tau \ = \ x ^ { \prime } ( t ) * \left( \int _ { - \infty } ^ { t } h ( \tau ) { \mathrm { d } } \tau \right)
$$

提示:利用本题(a)中(iii)题的方框图和 ${ \pmb u } _ { 1 } \left( t \right) \ast { \pmb u } _ { - 1 } \left( t \right) = \delta \left( t \right)$ ，这些都很容易证明。

(c)一个线性时不变系统对输入 $\boldsymbol { x } ( t ) = \mathrm { e } ^ { - 5 t } \boldsymbol { u } ( t )$ 的响应为 $\boldsymbol { y } ( t ) = \sin \omega _ { 0 } t$ ，用本题的(a)的结果，会有助于确定该系统的单位冲激响应。

(d) 令s(t)是一个连续时间线性时不变系统的单位阶跃响应，利用(b)的结果，推出对输入x(t)的响应y(t)为

1·

---

## 第 117 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } \longrightarrow - 3 y ( t ) + \mathrm { e } ^ { - 2 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| < \infty
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ^ { \prime } ( \tau ) u ( t - \tau ) \mathrm { d } \tau\tag{P2.45-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = ( { \mathrm e } ^ { - 3 t } - 2 { \mathrm e } ^ { - 2 t } + 1 ) u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \left| s ( t ) \right| \mathrm { d } t < \infty
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \longrightarrow y ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { + \infty } x ^ { \prime } ( \tau ) s ( t - \tau ) \mathrm { d } \tau\tag{P2.45-1}
$$

sk, z-l.pdf: 图 P2.47
Context: 输入x(t) 单位冲激响应 h(t) (a) ${ \boldsymbol { x } } ( t ) = 2 x _ { 0 } ( t )$ h(t) =h0(t) (b) $x ( t ) = x _ { 0 } ( t ) - x _ { 0 } ( t - 2 )$ h(t) = h0(t) (c) $x ( t ) = x _ { 0 } \big ( t - 2 \big )$ h(t) =h0(t+1) (d) ${ \boldsymbol x } ( t ) = { \boldsymbol x } _ { 0 } ( \mathbf { \theta } - t )$ h(t) =h0(t) (e) ${ \boldsymbol { x } } ( t ) = { \boldsymbol { x } } _ { 0 } ( \mathbf { \theta } - t )$ h(t) = h0(−t) (f) ${ \boldsymbol { x } } ( t ) = { \boldsymbol { x } } _ { 0 } ^ { \prime } \left(

$$
y ( t ) = \int _ { - \infty } ^ { + \infty } x ^ { \prime } ( \tau ) s ( t - \tau ) \mathrm { d } \tau\tag{P2.45-1}
$$

同时证明

$$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ^ { \prime } ( \tau ) u ( t - \tau ) \mathrm { d } \tau\tag{P2.45-2}
$$

(e) 利用式(P2.45-1)求单位阶跃响应为

$$
s ( t ) = ( { \mathrm e } ^ { - 3 t } - 2 { \mathrm e } ^ { - 2 t } + 1 ) u ( t )
$$

的线性时不变系统对输入 ${ \boldsymbol { x } } { \big ( } t { \big ) } = \mathbf { e } ^ { t } { \boldsymbol { u } } { \big ( } t { \big ) }$ 的响应。

(f) 令 $s [ n ]$ 为一个离散时间线性时不变系统的单位阶跃响应，在离散时间情况下与式(P2.45-1)和式(P2.45-2)对应的是什么？

2.

45-1)和式(P2.45-2)对应的是什么？

2.46 考虑一个线性时不变系统S和一个信号 $x ( t ) = 2 \mathrm { e } ^ { - 3 t } u ( t - 1 )$ ，若

$$
x ( t ) \longrightarrow y ( t )
$$

且

$$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } \longrightarrow - 3 y ( t ) + \mathrm { e } ^ { - 2 t } u ( t )
$$

求系统S的单位冲激响应 $h ( t )$ C

2.47 已知单位冲激响应为 $h _ { 0 } \left( t \right)$ 的某一线性时不变系统，当输入为 ${ \boldsymbol x } _ { 0 } \left( t \right)$ 时，输出为 $y _ { 0 } \left( t \right)$ ，如图 P2.47 所示。

47 所示。现在给出下列一组输入和线性时不变系统的单位冲激响应：

输入x(t) 单位冲激响应 h(t) (a) ${ \boldsymbol { x } } ( t ) = 2 x _ { 0 } ( t )$ h(t) =h0(t) (b) $x ( t ) = x _ { 0 } ( t ) - x _ { 0 } ( t - 2 )$ h(t) = h0(t) (c) $x ( t ) = x _ { 0 } \big ( t - 2 \big )$ h(t) =h0(t+1) (d) ${ \boldsymbol x } ( t ) = { \boldsymbol x } _ { 0 } ( \mathbf { \theta } - t )$ h(t) =h0(t) (e) ${ \boldsymbol { x } } ( t ) = { \boldsymbol { x } } _ { 0 } ( \mathbf { \theta } - t )$ h(t) = h0(−t) (f) ${ \boldsymbol { x } } ( t ) = { \boldsymbol { x } } _ { 0 } ^ { \prime } \left( \tau \right)$ h(t) = h0(t)

图 P2.

47

这里 $\pmb { x } _ { 0 } ^ { \prime } \left( t \right)$ 和 $h _ { 0 } ^ { \prime } \left( t \right)$ 分别为 ${ \pmb x } _ { 0 } ( t )$ 和 $h _ { 0 } \left( t \right)$ 的一阶导数。

在每一种情况下，判断当输入为x(t)，系统的单位冲激响应为h(t)时，有无足够的信息来确定输出y(t)。如果有可能确定 $ { \boldsymbol { y } } ( t )$ ，请准确地画出 $y ( t )$ ，并在图上标明数值。

2.48 判断下面有关线性时不变系统的说法是对还是错，并陈述理由。

$$
h ( t )
$$

(b)一个因果线性时不变系统的逆系统总是因果的。

(c) 若 $\mid h [ n ] \mid \leqslant K ($ 对每一个n)，K为某已知数，则以 $\scriptstyle h [ n ]$ 作为单位脉冲响应的线性时不变系统是稳定的。

(d)若一个离散时间线性时不变系统的单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ 为有限长的，则系统是稳定的。

(e)若一个线性时不变系统是因果的，它就是稳定的。

(f)一个非因果线性时不变系统与一个因果线性时不变系统级联，必定是非因果的。

(g)当且仅当一个连续时间线性时不变系统的单位阶跃响应s(t)是绝对可积的，即

$$
\int _ { - \infty } ^ { + \infty } \left| s ( t ) \right| \mathrm { d } t < \infty
$$

该系统就是稳定的。

(h)当且仅当一个离散时间线性时不变系统的单位阶跃响应 $s [ n ]$ 在 $n < 0$ 时为零，该系统就是因果的。

2.

2.49 本章中已证明，若 $\tilde { h } [ n ]$ 是绝对可和的，即

$$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| < \infty
$$

那么具有单位脉冲响应为 $\tilde { h } [ n ]$ 的线性时不变系统就是稳定的。这意味着绝对可和是稳定性的充分条

---

## 第 118 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \left| x [ n ] \right| \leqslant B \quad \forall \pm \frac { \pm \beta } { \mathsf { E } } \sharp \beta n } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z [ n ] = n w [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0\tag{P2.53-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } ( k + 1 ) \alpha ^ { k } = { \frac { \mathrm { d } } { \mathrm { d } \alpha } } \sum _ { k = 0 } ^ { N + 1 } \alpha ^ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.51
Context: 重新按(a)的要求计算。 2.52 考虑一个离散时间线性时不变系统，其单位脉冲响应为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left\{ { \begin{array} { l l } { 0 , } & { { \widehat { \mathbb { E } } } ^ { \ast } h [ - n ] = 0 } \\
 { { \frac { h [ - n ] } { \left| h [ - n ] \right| } } , } & { { \widehat { \mathbb { H } } } ^ { \ast } h [ - n ] \neq 0 } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.50
Context: (a) 考虑两个离散时间系统 A 和 B，其中系统 A 是线性时不变 y(t)一个线性时不变系统，其单位脉冲响应h[n] = x(t) 系统A 系统B x(t)$( 1 / 2 ) ^ { n } u [ n ]$ ，系统B是线性的，但是时变的。 具体而言，若 $\boldsymbol { w } [ n ]$ 是系统B的输入，其输出是

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = ( n + 1 ) \alpha ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z [ n ] = w [ n ] + 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| = \infty
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s [ n ] = \left[ { \frac { 1 } { ( \alpha - 1 ) ^ { 2 } } } - { \frac { \alpha } { ( \alpha - 1 ) ^ { 2 } } } \alpha ^ { n } + { \frac { \alpha } { ( \alpha - 1 ) } } ( n + 1 ) \alpha ^ { n } \right] u [ n ]
$$

件。本题将证明它也是一个必要条件。现考虑一个线性时不变系统，它的单位脉冲响应 $\boldsymbol { h } \left[ \boldsymbol { n } \right]$ 不是绝对可和的，即

$$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| = \infty
$$

(a)假定这个系统的输入是

$$
x [ n ] = \left\{ { \begin{array} { l l } { 0 , } & { { \widehat { \mathbb { E } } } ^ { \ast } h [ - n ] = 0 } \\
 { { \frac { h [ - n ] } { \left| h [ - n ] \right| } } , } & { { \widehat { \mathbb { H } } } ^ { \ast } h [ - n ] \neq 0 } \end{array} } \right.
$$

这个输入信号代表了一个有界的输入吗？

$$

这个输入信号代表了一个有界的输入吗？若是，什么是最小的B，使得

$$
\begin{array} { r } { \left| x [ n ] \right| \leqslant B \quad \forall \pm \frac { \pm \beta } { \mathsf { E } } \sharp \beta n } \end{array}
$$

(b)对这一特选的输入求 $\scriptstyle n = 0$ 时的输出。这个结果能证明绝对可和是稳定性必要条件这一论点吗？

(c)用相同的方法证明：当且仅当单位冲激响应是绝对可积的时，一个连续时间线性时不变系统就是稳定的。

2.50 图P2.50所示为两个系统的级联，其中第一个系统A 是线性时不变的，而第二个系统B是系统A的逆系统。设 $y _ { 1 } \left( t \right)$ 是系统A对 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应， $y _ { 2 } \left( t \right)$ 是系统A对 ${ \pmb x } _ { 2 } \left( t \right)$ 的响应。

(a) 若输入为 $a y _ { 1 } \left( t \right) + b y _ { 2 } \left( t \right)$ ，a和b都是常数，求系统B的响应。

(b) 若输入为 $y _ { 1 } \left( t - \tau \right)$ ，求系统B的响应。

2.51在本章已经看到，两个线性时不变系统的级联其总的输入-输出关系与它们在级联中的次序没有关系。这一交换律性质都依赖于这两个系统的线性和时不变性。在本题中要说明这一点。

(a) 考虑两个离散时间系统 A 和 B，其中系统 A 是线性时不变 y(t)一个线性时不变系统，其单位脉冲响应h[n] = x(t) 系统A 系统B x(t)$( 1 / 2 ) ^ { n } u [ n ]$ ，系统B是线性的，但是时变的。

图 P2.50

具体而言，若 $\boldsymbol { w } [ n ]$ 是系统B的输入，其输出是

$$
z [ n ] = n w [ n ]
$$

分别计算图P2.51(a)和图P2.

51(a)和图P2.51(b)两个级联系统的单位脉冲响应，证明这两个系统不具备交换律性质。

(b) 将图 P2.51 的两个级联系统中的系统 B 代之以输入 ${ \pmb w } [ { \pmb n } ]$ 和输出 ${ z } [ n ]$ 满足下列关系的系统：

$$
z [ n ] = w [ n ] + 2
$$

重新按(a)的要求计算。

图 P2.51

2.52 考虑一个离散时间线性时不变系统，其单位脉冲响应为

$$
h [ n ] = ( n + 1 ) \alpha ^ { n } u [ n ]
$$

其中 $| \alpha | < 1$ 。

证明：该系统的单位阶跃响应是

$$
s [ n ] = \left[ { \frac { 1 } { ( \alpha - 1 ) ^ { 2 } } } - { \frac { \alpha } { ( \alpha - 1 ) ^ { 2 } } } \alpha ^ { n } + { \frac { \alpha } { ( \alpha - 1 ) } } ( n + 1 ) \alpha ^ { n } \right] u [ n ]
$$

提示：利用下面的等式：

$$
\sum _ { k = 0 } ^ { N } ( k + 1 ) \alpha ^ { k } = { \frac { \mathrm { d } } { \mathrm { d } \alpha } } \sum _ { k = 0 } ^ { N + 1 } \alpha ^ { k }
$$

2.53（a）有齐次微分方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0\tag{P2.53-1}
$$

---

## 第 119 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = 0\tag{P2.54-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \textbf { v i } } ) \ { \frac { \mathrm { d } ^ { 2 } { \boldsymbol { y } } ( { \boldsymbol { t } } ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } { \boldsymbol { y } } ( { \boldsymbol { t } } ) } { \mathrm { d } t } } + 5 { \boldsymbol { y } } ( { \boldsymbol { t } } ) = 0 , \ { \boldsymbol { y } } ( 0 ) = 1 , \ { \boldsymbol { y } } ^ { \prime } ( 0 ) = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \textbf { ( v ) } } \ { \frac { \mathrm { d } ^ { 3 } y ( t ) } { \mathrm { d } t ^ { 3 } } } + { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } - { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } - y ( t ) = 0 , \ y ( 0 ) = 1 , \ y ^ { \prime } ( 0 ) = 1 , \ y ^ { \prime \prime } ( 0 ) = - 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i } } \mathbf { v } ) \quad { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = 0 , \ y ( 0 ) = 1 , \ y ^ { \prime } ( 0 ) = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( s ) = a _ { N } ( s - s _ { 1 } ) ^ { \sigma _ { 1 } } ( s - s _ { 2 } ) ^ { \sigma _ { 2 } } \cdot \cdot \cdot ( s - s _ { r } ) ^ { \sigma _ { r } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( z ) = a _ { 0 } ( z - z _ { \mathrm { I } } ) ^ { \sigma _ { 1 } } \cdot \cdot \cdot ( z - z _ { r } ) ^ { \sigma _ { r } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( s ) = \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } = 0\tag{P2.53-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { \sigma } _ { 1 } + \pmb { \sigma } _ { 2 } + \cdots + \pmb { \sigma } _ { r } = \pmb { N }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } { \frac { \mathrm { d } ^ { k } ( A t \mathrm { e } ^ { s t } ) } { \mathrm { d } t ^ { k } } } = A p ( s ) t \mathrm { e } ^ { s t } + A { \frac { \mathrm { d } p ( s ) } { \mathrm { d } s } } \mathrm { e } ^ { s t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i i i } } ) \ { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = 0 , \ y ( 0 ) = 0 , \ y ^ { \prime } ( 0 ) = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { i = 1 } ^ { r } \sum _ { j = 0 } ^ { \sigma _ { i } - 1 } A _ { i j } t ^ { j } \mathrm { e } ^ { s _ { i } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } z ^ { - k } = 0\tag{P2.54-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathrm { i } ) \quad \frac { \mathrm { d } ^ { 2 } \boldsymbol { y } ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } \boldsymbol { y } ( t ) } { \mathrm { d } t } + 2 \boldsymbol { y } ( t ) = 0 , \boldsymbol { y } ( 0 ) = 0 , \boldsymbol { y } ^ { \prime } ( 0 ) = 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left( \mathrm { i i } \right) \quad \frac { \mathrm { d } ^ { 2 } \boldsymbol { y } ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } \boldsymbol { y } ( t ) } { \mathrm { d } t } + 2 \boldsymbol { y } ( t ) = 0 , \boldsymbol { y } ( 0 ) = 1 , \boldsymbol { y } ^ { \prime } ( 0 ) = - 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( z ) = \sum _ { k = 0 } ^ { N } a _ { k } z ^ { N - k } = 0\tag{P2.54-3}
$$

证明：若 $s _ { 0 }$ 是方程

$$
p ( s ) = \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } = 0\tag{P2.53-2}
$$

的一个解，则 $A e ^ { s _ { 0 } t }$ 是式(P2.53-1)的一个解，其中A是任意复常数。

(b) 式(P2.53-2)的多项式 $p ( s )$ 可以根据方程的根 $s _ { 1 } , \cdots , s _ { r }$ 进行因式分解为

$$
p ( s ) = a _ { N } ( s - s _ { 1 } ) ^ { \sigma _ { 1 } } ( s - s _ { 2 } ) ^ { \sigma _ { 2 } } \cdot \cdot \cdot ( s - s _ { r } ) ^ { \sigma _ { r } }
$$

其中 $\boldsymbol { s } _ { i }$ 是式(P2.53-2)的互异根，而 $\pmb { \sigma } _ { i }$ 是重根数(即在解中每个根出现的次数)。

53-2)的互异根，而 $\pmb { \sigma } _ { i }$ 是重根数(即在解中每个根出现的次数)。应该有

$$
\pmb { \sigma } _ { 1 } + \pmb { \sigma } _ { 2 } + \cdots + \pmb { \sigma } _ { r } = \pmb { N }
$$

一般来说，若 $\pmb { \sigma } _ { i } > 1$ ，那么不仅 $A \mathrm { e } ^ { s _ { i } t }$ 是式(P2.53-1)的一个解，而且 $A t ^ { \mathrm { j } } \mathbf { e } ^ { s , t }$ 也是它的解，只要j是整数且 $\mathbf { 0 } { \leqslant } j { \leqslant } { \pmb { \sigma } } _ { i } - 1$ 。为了说明这一点，证明：若 $\sigma _ { i } = 2$ ，那么 $A t e ^ { s _ { i } t }$ 就是式(P2.53-1)的一个解。

53-1)的一个解。

提示：证明，若s是某任意复数，则

$$
\sum _ { k = 0 } ^ { N } { \frac { \mathrm { d } ^ { k } ( A t \mathrm { e } ^ { s t } ) } { \mathrm { d } t ^ { k } } } = A p ( s ) t \mathrm { e } ^ { s t } + A { \frac { \mathrm { d } p ( s ) } { \mathrm { d } s } } \mathrm { e } ^ { s t }
$$

因此，式(P2.53-1)的最一般解是

$$
\sum _ { i = 1 } ^ { r } \sum _ { j = 0 } ^ { \sigma _ { i } - 1 } A _ { i j } t ^ { j } \mathrm { e } ^ { s _ { i } t }
$$

其中 $A _ { i j }$ 是任意复常数。

(c)用给出的附加条件解下列齐次微分方程。

(c)用给出的附加条件解下列齐次微分方程。

$$
( \mathrm { i } ) \quad \frac { \mathrm { d } ^ { 2 } \boldsymbol { y } ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } \boldsymbol { y } ( t ) } { \mathrm { d } t } + 2 \boldsymbol { y } ( t ) = 0 , \boldsymbol { y } ( 0 ) = 0 , \boldsymbol { y } ^ { \prime } ( 0 ) = 2
$$

$$
\left( \mathrm { i i } \right) \quad \frac { \mathrm { d } ^ { 2 } \boldsymbol { y } ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } \boldsymbol { y } ( t ) } { \mathrm { d } t } + 2 \boldsymbol { y } ( t ) = 0 , \boldsymbol { y } ( 0 ) = 1 ,

\boldsymbol { y } ( 0 ) = 1 , \boldsymbol { y } ^ { \prime } ( 0 ) = - 1
$$

$$
( { \mathrm { i i i } } ) \ { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = 0 , \ y ( 0 ) = 0 , \ y ^ { \prime } ( 0 ) = 0
$$

$$
( { \mathrm { i } } \mathbf { v } ) \quad { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = 0 , \ y ( 0 ) = 1 ,

\ y ( 0 ) = 1 , \ y ^ { \prime } ( 0 ) = 1
$$

$$
{ \textbf { ( v ) } } \ { \frac { \mathrm { d } ^ { 3 } y ( t ) } { \mathrm { d } t ^ { 3 } } } + { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } - { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } - y ( t ) = 0 , \ y ( 0 ) = 1 , \ y ^ { \prime } ( 0 ) = 1 , \ y ^ { \prime \prime } ( 0 ) = - 2
$$

$$
( { \textbf { v i } } ) \ { \frac { \mathrm { d } ^ { 2 } { \boldsymbol { y } } ( { \boldsymbol { t } } ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } { \boldsymbol { y } } ( { \boldsymbol { t } } ) } { \mathrm { d } t } } + 5 { \boldsymbol { y } } ( { \boldsymbol { t } } ) = 0 , \ { \boldsymbol { y } } ( 0 ) = 1 ,

\ { \boldsymbol { y } } ( 0 ) = 1 , \ { \boldsymbol { y } } ^ { \prime } ( 0 ) = 1
$$

2.54（a) 考虑齐次差分方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = 0\tag{P2.54-1}
$$

证明：若 $z _ { 0 }$ 是方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } z ^ { - k } = 0\tag{P2.54-2}
$$

的一个解，则 $A z _ { 0 } ^ { n }$ 就是式(P2.54-1)的一个解，其中A为任意常数。

(b)由于现在对仅有非负幂的z多项式操作起来比较方便，所以将式(P2.54-2)的两边各乘以 $z ^ { N }$ ，可得

$$
p ( z ) = \sum _ { k = 0 } ^ { N } a _ { k } z ^ { N - k } = 0\tag{P2.

54-3}
$$

p(z)多项式可以因式分解为

$$
p ( z ) = a _ { 0 } ( z - z _ { \mathrm { I } } ) ^ { \sigma _ { 1 } } \cdot \cdot \cdot ( z - z _ { r } ) ^ { \sigma _ { r } }
$$

其中 $z _ { 1 } , \cdots , z _ { r }$ 为 $p ( z )$ 的各互异根。

证明：若 $\gamma [ n ] = n z ^ { n - 1 }$ 则

---

## 第 120 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A \frac { n ! } { r ! ( n - r ) ! } z ^ { n - r }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y \left[ n \right] + \frac { 3 } { 4 } y \left[ n - 1 \right] + \frac { 1 } { 8 } y \left[ n - 2 \right] = 0 ; y \left[ 0 \right] = 1 , y \left[ - 1 \right] = - 6
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \longrightarrow \left[ \begin{array} { c } { { z [ n ] = x [ n ] + 2 x [ n - 1 ] } } \\
 { { } } \end{array} \right] \stackrel { z [ n ] } { \longrightarrow } \left[ \begin{array} { c } { { y [ n ] - \frac { 1 } { 2 } y [ n - 1 ] = z [ n ] } } \\
 { { } } \end{array} \right] \longrightarrow s [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ] + 2 x [ n - 1 ]\tag{P2.55-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = { \frac { \operatorname { d } p ( z ) } { \operatorname { d } z } } z ^ { n - N } + ( n - N ) p ( z ) z ^ { n - N - 1 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \longrightarrow \left[ \underbrace { w [ n ] - \frac { 1 } { 2 } w [ n - 1 ] = x [ n ] } _ { ( \mathrm { b } ) } \right] \underbrace { w [ n ] } _ { ( \mathrm { b } ) } \left[ \begin{array} { l } { { y [ n ] = w [ n ] + 2 w [ n - 1 ] } } \\
 { { \ z [ n ] = w [ n ] } } \end{array} \right] \longrightarrow p [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i } } { \mathrm { } } { \mathrm { } } { \mathrm { } } ) \quad { y } { \left[ { n } \right] } - { \frac { \sqrt { 2 } } { 2 } } { y } { \left[ { n - 1 } \right] } + { \frac { 1 } { 4 } } { y } { \left[ { n - 2 } \right] } = 0 , { y } { \left[ { 0 } \right] } = 0 , { y } { \left[ { \begin{array} { l } { - 1 } \end{array} } \right] } = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{P2.55-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { m = - \infty } ^ { + \infty } h [ n - m ] x [ m ]\tag{P2.55-3}
$$

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = { \frac { \operatorname { d } p ( z ) } { \operatorname { d } z } } z ^ { n - N } + ( n - N ) p ( z ) z ^ { n - N - 1 }
$$

利用上面的结果，证明：若 $\sigma _ { i } = 2$ ，则 $A z _ { i } ^ { n }$ 和 $B n z _ { i } ^ { n - 1 }$ 都是式(P2.54-1)的解，其中A和 B 为任意复常数。更一般的情况是可以利用相同的过程证明：若 $\sigma _ { i } > 1$ ，则

$$
A \frac { n ! } { r ! ( n - r ) ! } z ^ { n - r }
$$

是式(P2.54-1)的一个解， $r = 0 , 1 , \cdots , \sigma _ { i } - 1 \mathbb { D } _ { \ast }$

(c)用给出的附加条件解下列齐次差分方程。

\cdots , \sigma _ { i } - 1 \mathbb { D } _ { \ast }$

(c)用给出的附加条件解下列齐次差分方程。

$$
y \left[ n \right] + \frac { 3 } { 4 } y \left[ n - 1 \right] + \frac { 1 } { 8 } y \left[ n - 2 \right] = 0 ; y \left[ 0 \right] = 1 , y \left[ - 1 \right] = - 6
$$

(ii) $y [ n ] - 2 y [ n - 1 ] + y [ n - 2 ] = 0 ; y [ 0 ] = 1 , y [ 1 ] = 0$

(iii) $y [ n ] - 2 y [ n - 1 ] + y [ n - 2 ] = 0 ; y [ 0 ] = 1 ,

y [ 1 ] = 0$

(iii) $y [ n ] - 2 y [ n - 1 ] + y [ n - 2 ] = 0 ; y [ 0 ] = 1 , y [ 1 0 ] = 2 1$

$$
( { \mathrm { i } } { \mathrm { } } { \mathrm { } } { \mathrm { } } ) \quad { y } { \left[ { n } \right] } - { \frac { \sqrt { 2 } } { 2 } } { y } { \left[ { n - 1 } \right] } + { \frac { 1 } { 4 } } { y } { \left[ { n - 2 } \right] } = 0 , { y } { \left[ { 0 } \right] } = 0 , { y } { \left[ { \begin{array} { l } { - 1 } \end{array} } \right] } = 1
$$

2.55本章中讨论了一种解线性常系数差分方程的方法，而在习题2.30中又给了另一种解法。

55本章中讨论了一种解线性常系数差分方程的方法，而在习题2.30中又给了另一种解法。如果已进行了初始松弛假设，由该差分方程描述的系统就是线性时不变和因果的，那么原则上就能利用这两种方法中的任何一种来确定系统的单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ 。第5章将讨论另一种方法，可以更简洁地确定$\pmb { h } [ \pmb { n } ]$ 。本题还将介绍另一种方法，这种方法基本上表明， $\mathbf { \delta } h \left[ { \boldsymbol { n } } \right]$ 可以通过在适当的初始条件下解齐次方程来确定。

（a)考虑系统初始松弛，并由下列方程描述：

$$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{P2.55-1}
$$

假设 ${ \pmb x } [ { \pmb n } ] = \pmb { \delta } [ { \pmb n } ] ,

55-1}
$$

假设 ${ \pmb x } [ { \pmb n } ] = \pmb { \delta } [ { \pmb n } ] , { \pmb y } [ \mathbf { 0 } ]$ 是什么？对于 $n { \geqslant } 1 , h [ n ]$ 满足什么样的方程和怎样的附加条件？解出这个方程就求得 $\boldsymbol { h } [ \boldsymbol { n } ]$ 的一个闭式表达式。

（b）接下来考虑该线性时不变系统，初始松弛且由下列差分方程描述：

$$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ] + 2 x [ n - 1 ]\tag{P2.55-2}
$$

这个系统作为两个初始松弛的线性时不变系统的级联，如图P2.55(a)所示。由于线性时不变系统的性质，可以颠倒级联中系统的次序，就得到另一种表示，如图P2.55(b)所示。据此，利用(a)的结果来确定由式(P2.55-2)给出的系统单位脉冲响应。

55(b)所示。据此，利用(a)的结果来确定由式(P2.55-2)给出的系统单位脉冲响应。

$$
x [ n ] \longrightarrow \left[ \begin{array} { c } { { z [ n ] = x [ n ] + 2 x [ n - 1 ] } } \\
 { { } } \end{array} \right] \stackrel { z [ n ] } { \longrightarrow } \left[ \begin{array} { c } { { y [ n ] - \frac { 1 } { 2 } y [ n - 1 ] = z [ n ] } } \\
 { { } } \end{array} \right] \longrightarrow s [ n ]
$$

$$
x [ n ] \longrightarrow \left[ \underbrace { w [ n ] - \frac { 1 } { 2 } w [ n - 1 ] = x [ n ] } _ { ( \mathrm { b } ) } \right] \underbrace { w [ n ] } _ { ( \mathrm { b } ) } \left[ \begin{array} { l } { { y [ n ] = w [ n ] + 2 w [ n - 1 ] } } \\
 { { \ z [ n ] = w [ n ] } } \end{array} \right] \longrightarrow p [ n ]
$$

图 P2.

55

(c)再考虑(a)中的系统， $\pmb { h } \left[ \pmb { n } \right]$ 记为它的单位脉冲响应。利用证明式(P2.55-3)满足差分方程式(P2.55-1)来证明对任意输入 $\pmb { x } [ \pmb { n } ]$ 的响应 $\gamma [ n ]$ 事实上可由下面的卷积和给出：

$$
y [ n ] = \sum _ { m = - \infty } ^ { + \infty } h [ n - m ] x [ m ]\tag{P2.55-3}
$$

① 此处用了阶乘的符号，即k!=k(k-1)(k-2)…(2)(1)，在这里0!定义为1。

---

## 第 121 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = x ( t )\tag{P2.56-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { + \infty } h ( t - \tau ) x ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{P2.55-5}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = x [ n ]\tag{P2.554}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( 0 ^ { - } ) = { \frac { \mathrm { d } y } { \mathrm { d } t } } ( 0 ^ { - } ) = \cdots = { \frac { \mathrm { d } ^ { N - 1 } y } { \mathrm { d } t ^ { N - 1 } } } ( 0 ^ { - } ) = 0\tag{P2.564}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = x ( t )\tag{P2.56-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( 0 ^ { + } ) - y ( 0 ^ { - } ) + 2 \int _ { 0 ^ { - } } ^ { 0 ^ { + } } y ( \tau ) \mathrm { d } \tau = \int _ { 0 ^ { - } } ^ { 0 ^ { + } } \delta ( \tau ) \mathrm { d } \tau = 1\tag{P2.56-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i v } } ) y [ n ] - ( { \sqrt { 3 } } / 2 ) y [ n - 1 ] + { \frac { 1 } { 4 } } y [ n - 2 ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = 0
$$

(d)考虑一个初始松弛并由下列差分方程描述的线性时不变系统：

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = x [ n ]\tag{P2.554}
$$

假定 $\mathbf { \delta } _ { a _ { 0 } \neq 0 }$ ，若 ${ \pmb x } \left[ { \pmb n } \right] = { \pmb \delta } \left[ { \pmb n } \right]$ ，y[0]是什么？利用这个结果，列出齐次方程和系统单位脉冲响应必须满足的初始条件。

接下来考虑由差分方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{P2.55-5}
$$

描述的因果线性时不变系统。将这个系统的单位脉冲响应用由式(P2.55-4)给出的线性时不变系统的单位脉冲响应来表示。

(e)还有另一种方法来确定由式(P2.

55-4)给出的线性时不变系统的单位脉冲响应来表示。

(e)还有另一种方法来确定由式(P2.55-5)描述的线性时不变系统的单位脉冲响应。已知初始松弛，这种情况下即 $y { \left[ \begin{array} { l } { - N } \end{array} \right] } = y { \left[ \begin{array} { l } { - N + 1 } \end{array} \right] } = \cdots = y { \left[ \begin{array} { l } { - 1 } \end{array} \right] } = 0$ ，当 ${ \pmb x } [ { \pmb n } ] = \delta [ { \pmb n } ]$ 时，用递归运算解式(P2.55-5)，求得 ${ \boldsymbol { \mathscr { y } } } [ 0 ] , \cdots , { \boldsymbol { \mathscr { y } } } [ M ] .$ 对 $n { \geqslant } M , h [ n ]$ 满足什么方程？对这个方程合适的初始条件是什么？

$ 对 $n { \geqslant } M , h [ n ]$ 满足什么方程？对这个方程合适的初始条件是什么？

(f) 利用(d)和(e)中所讨论的任一种方法，求由下列方程描述的因果线性时不变系统的单位脉冲响应。

(i) $y [ n ] - y [ n - 2 ] = x [ n ]$

(ii) $y [ n ] - y [ n - 2 ] = x [ n ] + 2 x [ n - 1 ]$

(iii) $\gamma [ n ] - \gamma [ n - 2 ] = 2 x [ n ] - 3 x [ n - 4 ]$

$$
( { \mathrm { i v } } ) y [ n ] - ( { \sqrt { 3 } } / 2 ) y [ n - 1 ] + { \frac { 1 } { 4 } } y [ n - 2 ] = x [ n ]
$$

2.56 本题和上题一样是对连续时间系统讨论一种求单位冲激响应的办法。

56 本题和上题一样是对连续时间系统讨论一种求单位冲激响应的办法。下面将再次看到，对于一个具有初始松弛条件的，由线性常系数微分方程描述的线性时不变系统，求 $\pmb { t } > \mathbf { 0 }$ 时单位冲激响应 $h ( t )$ 的问题，转变为解一个具有适当初始条件的齐次方程问题。

(a)考虑初始松弛并由下面的微分方程描述的线性时不变系统：

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = x ( t )\tag{P2.56-1}
$$

设 ${ \pmb x } ( t ) = { \pmb \delta } ( \pmb { t } )$ 。为了在单位冲激加入以后立即确定 $\boldsymbol { y } ( t )$ 的值，可以考虑将式(P2.

为了在单位冲激加入以后立即确定 $\boldsymbol { y } ( t )$ 的值，可以考虑将式(P2.56-1)从 ${ \pmb { t } = } \pmb { 0 } ^ { - }$ 到 $\mathbf { \partial } \mathbf { \cdot } \mathbf { \partial } \mathbf { \eta } = \mathbf { 0 } \mathbf { \cdot } \mathbf { \partial }$ (也就是从冲激“刚刚加入之前”到“刚刚加入之后”)积分，可得

$$
y ( 0 ^ { + } ) - y ( 0 ^ { - } ) + 2 \int _ { 0 ^ { - } } ^ { 0 ^ { + } } y ( \tau ) \mathrm { d } \tau = \int _ { 0 ^ { - } } ^ { 0 ^ { + } } \delta ( \tau ) \mathrm { d } \tau = 1\tag{P2.

56-2}
$$

因为系统初始松弛，以及 $t < 0$ 时 ${ \pmb x } \left( { \pmb t } \right) = { \pmb 0 }$ ，所以 $\gamma ( 0 ^ { - } \mathbf { \sigma } ) \mathbf { \varepsilon } = \mathbf { 0 } _ { \circ }$ 为了满足式(P2.56-2)，必须有$y ( 0 ^ { + } ) = 1$ 。因为 $\pmb { \ell } > \mathbf { 0 }$ 时 ${ \pmb x } ( t ) = { \bf 0 }$ ，因此系统的单位冲激响应就是齐次微分方程

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = 0
$$

在初始条件 $y ( 0 ^ { + } ) = 1$ 下的解。解这个微分方程可以求得该系统的单位冲激响应 $h ( t )$ 。

解这个微分方程可以求得该系统的单位冲激响应 $h ( t )$ 。证明

$$
y ( t ) = \int _ { - \infty } ^ { + \infty } h ( t - \tau ) x ( \tau ) \mathrm { d } \tau
$$

对任何输入x(t)都满足式(P2.56-1)，就可验证所得结果。

(b)为了把前面的论据一般化，现考虑初始松弛并由下面的微分方程描述的线性时不变系统：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = x ( t )\tag{P2.56-3}
$$

设 ${ \pmb x } ( t ) = { \pmb \delta } ( t )$ 。

56-3}
$$

设 ${ \pmb x } ( t ) = { \pmb \delta } ( t )$ 。因为 ${ \pmb t } < { \bf 0 }$ 时 $\pmb { x } ( t ) = \mathbf { 0 }$ ，所以初始松弛条件就意味着

$$
y ( 0 ^ { - } ) = { \frac { \mathrm { d } y } { \mathrm { d } t } } ( 0 ^ { - } ) = \cdots = { \frac { \mathrm { d } ^ { N - 1 } y } { \mathrm { d } t ^ { N - 1 } } } ( 0 ^ { - } ) = 0\tag{P2.564}
$$

将式(P2.56-3)两边从 ${ \pmb { t } = } { \bf 0 } ^ { - }$ 到 $t = 0 ^ { + }$ 积分，并应用式(P2.56-4)，采用类似于在(a)中所用的证明

---

## 第 122 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 y [ n ] - y [ n - 1 ] + y [ n - 3 ] = x [ n ] - 5 x [ n - 4 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 2 } : y _ { 2 } [ n ] = - a y _ { 2 } [ n - 1 ] + x _ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } \gamma ( \mathit { t } ) } { \mathrm { d } \mathit { t } } + 2 \gamma ( \mathit { t } ) = 3 \frac { \mathrm { d } \alpha ( \mathit { t } ) } { \mathrm { d } \mathit { t } } + x ( \mathit { t } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = - a y [ n - 1 ] + b _ { 0 } x [ n ] + b _ { 1 } x [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \longrightarrow \left[ \begin{array} { c } { { \displaystyle \prod _ { k = 0 } ^ { N } a _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } = x ( t ) } } \\ { { \displaystyle k = 0 ^ { \sum } a _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } = x ( t ) \left[ \Biggl . \frac { w ( t ) } { k = 0 } \sum _ { k = 0 } ^ { M } b _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } \right] \Biggl . - x ( t ) } } \end{a

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( 0 ^ { + } ) = { \frac { \mathrm { d } y } { \mathrm { d } t } } ( 0 ^ { + } ) = \cdots = { \frac { \mathrm { d } ^ { N - 2 } y } { \mathrm { d } t ^ { N - 2 } } } ( 0 ^ { + } ) = 0\tag{P2.56-5a}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { r = 0 } ^ { M - N } \alpha _ { r } u _ { r } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i i } } ) { \frac { \mathrm { d } ^ { 2 } y \left( t \right) } { \mathrm { d } t ^ { 2 } } } + 5 { \frac { \mathrm { d } y \left( t \right) } { \mathrm { d } t } } + 6 y \left( t \right) = { \frac { \mathrm { d } ^ { 3 } x \left( t \right) } { \mathrm { d } t ^ { 3 } } } + 2 { \frac { \mathrm { d } ^ { 2 } x \left( t \right) } { \mathrm { d } t ^ { 2 } } } + 4 { \frac { \mathrm { d } x \left( t \right) } { \mathrm { d } t } } + 3 x \left( t \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } ^ { N - 1 } y } { \mathrm { d } t ^ { N - 1 } } ( 0 ^ { + } ) = \frac 1 { a ^ { N } }\tag{P2.56-5b}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 1 } : y _ { 1 } [ n ] = b _ { 0 } x _ { 1 } [ n ] + b _ { 1 } x _ { 1 } [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{P2.56-6}
$$

方式，可以证明所得方程满足：

$$
y ( 0 ^ { + } ) = { \frac { \mathrm { d } y } { \mathrm { d } t } } ( 0 ^ { + } ) = \cdots = { \frac { \mathrm { d } ^ { N - 2 } y } { \mathrm { d } t ^ { N - 2 } } } ( 0 ^ { + } ) = 0\tag{P2.56-5a}
$$

和

$$
\frac { \mathrm { d } ^ { N - 1 } y } { \mathrm { d } t ^ { N - 1 } } ( 0 ^ { + } ) = \frac 1 { a ^ { N } }\tag{P2.56-5b}
$$

这样，对于 $\scriptstyle t > 0$ 的系统单位冲激响应就可以用式(P2.

56-5b}
$$

这样，对于 $\scriptstyle t > 0$ 的系统单位冲激响应就可以用式(P2.56-5)的初始条件，解下面的齐次方程求出：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0
$$

(c)考虑由下面的微分方程描述的因果线性时不变系统：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{P2.56-6}
$$

将该系统的单位冲激响应用(b)系统的单位冲激响应来表示。提示:考察图P2.56。

56-6}
$$

将该系统的单位冲激响应用(b)系统的单位冲激响应来表示。提示:考察图P2.56。

$$
x ( t ) \longrightarrow \left[ \begin{array} { c } { { \displaystyle \prod _ { k = 0 } ^ { N } a _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } = x ( t ) } } \\
 { { \displaystyle k = 0 ^ { \sum } a _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } = x ( t ) \left[ \Biggl . \frac { w ( t ) } { k = 0 } \sum _ { k = 0 } ^ { M } b _ { k } \frac { \mathrm { d } ^ { k } w ( t ) } { \mathrm { d } t ^ { k } } \right] \Biggl . - x ( t ) } } \end{array} \right] .
$$

图 P2.56

(d)应用在(b)和(c)中所说的步骤，求由下列微分方程描述的初始松弛的线性时不变系统的单位冲激响应。

$$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )
$$

$$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 2 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )
$$

(e)利用(b)和(c)中所得的结果，推论:若在式(P2.56-6)中 $M \geqslant N$ ，那么单位冲激响应h(t)一定在$\scriptstyle t = 0$ 处含有奇异函数项。特别是 $h ( t )$ 一定包含有形式为

$$
\sum _ { r = 0 } ^ { M - N } \alpha _ { r } u _ { r } ( t )
$$

的项，其中 $\alpha _ { r }$ 是常数，而 ${ \boldsymbol u } _ { r } \left( t \right)$ 是2.5节所定义的奇异函数。

5节所定义的奇异函数。

(f)求由下列微分方程描述的因果线性时不变系统的单位冲激响应。

(f)求由下列微分方程描述的因果线性时不变系统的单位冲激响应。

$$
\frac { \mathrm { d } \gamma ( \mathit { t } ) } { \mathrm { d } \mathit { t } } + 2 \gamma ( \mathit { t } ) = 3 \frac { \mathrm { d } \alpha ( \mathit { t } ) } { \mathrm { d } \mathit { t } } + x ( \mathit { t } )
$$

$$
( { \mathrm { i i } } ) { \frac { \mathrm { d } ^ { 2 } y \left( t \right) } { \mathrm { d } t ^ { 2 } } } + 5 { \frac { \mathrm { d } y \left( t \right) } { \mathrm { d } t } } + 6 y \left( t \right) = { \frac { \mathrm { d } ^ { 3 } x \left( t \right) } { \mathrm { d } t ^ { 3 } } } + 2 { \frac { \mathrm { d } ^ { 2 } x \left( t \right) } { \mathrm { d } t ^ { 2 } } } + 4 { \frac { \mathrm { d } x \left( t \right) } { \mathrm { d } t } } + 3 x \left( t \right)
$$

2.

57 考虑一个因果线性时不变系统S，其输入 $\boldsymbol { x } [ n ]$ 和输出 $\gamma [ n ]$ 由下列差分方程给出：

$$
y [ n ] = - a y [ n - 1 ] + b _ { 0 } x [ n ] + b _ { 1 } x [ n - 1 ]
$$

(a) 证明，系统 S 可以由 $S _ { \imath }$ 和 $S _ { 2 }$ 两个因果线性时不变系统的级联构成， $S _ { \mathrm { 1 } }$ 和 $S _ { 2 }$ 的输入-输出关系分别为

$$
S _ { 1 } : y _ { 1 } [ n ] = b _ { 0 } x _ { 1 } [ n ] + b _ { 1 } x _ { 1 } [ n - 1 ]
$$

$$
S _ { 2 } : y _ { 2 } [ n ] = - a y _ { 2 } [ n - 1 ] + x _ { 2 } [ n ]
$$

(b) 画出 $S _ { \imath }$ 的方框图表示。

(c) 画出 $S _ { 2 }$ 的方框图表示。

(c) 画出 $S _ { 2 }$ 的方框图表示。

(d) 将 S的方框图表示画成 $S _ { \mathrm { 1 } }$ 的方框图表示紧跟着 $S _ { 2 }$ 的方框图表示的级联。

(e) 将 S的方框图表示画成 $S _ { 2 }$ 的方框图表示紧跟着 $S _ { \mathrm { { l } } }$ 的方框图表示的级联。

(f)证明：在(e)中得到的S方框图表示中，2个单位延迟单元可以合并成1个单位延迟单元。这样所得的方框图称为S的直接Ⅱ型实现；而在(d)和(e)中得到的方框图称为S的直接Ⅰ型实现。

2.58 考虑一个因果线性时不变系统S，其输入 ${ \pmb x } [ { \pmb n } ]$ 和输出 $\gamma [ n ]$ 由下列差分方程给出：

$$
2 y [ n ] - y [ n - 1 ] + y [ n - 3 ] = x [ n ] - 5 x [ n - 4 ]
$$

---

## 第 123 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 1 } : y _ { 1 } ( t ) = C x _ { 1 } ( t ) + D { \int _ { - \infty } ^ { t } } x _ { 1 } ( \tau ) \mathrm { d } \tau + E { \int _ { - \infty } ^ { t } } \left( { \int _ { - \infty } ^ { \tau } } x _ { 1 } ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 2 } : y _ { 2 } [ n ] = { \frac { 1 } { 2 } } y _ { 2 } [ n - 1 ] - { \frac { 1 } { 2 } } y _ { 2 } [ n - 3 ] + x _ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 1 } : 2 y _ { 1 } [ n ] = x _ { 1 } [ n ] - 5 x _ { 1 } [ n - 4 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = A { \int _ { - \infty } ^ { t } y ( \tau ) \mathrm { d } \tau } + B x ( t ) + C { \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 1 } : y _ { 1 } ( t ) = B x _ { 1 } ( t ) + C \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
C x ( t ) + D { \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau } + E { \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } x ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + a _ { 0 } y ( t ) = b _ { 0 } x ( t ) + b _ { 1 } \frac { \mathrm { d } x ( t ) } { \mathrm { d } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = A \int _ { - \infty } ^ { t } y ( \tau ) \mathrm { d } \tau + B \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } y ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau +
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 2 } : y _ { 2 } ( t ) = A { \int } _ { - \infty } ^ { t } y _ { 2 } ( \tau ) \mathrm { d } \tau + x _ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
S _ { 2 } : y _ { 2 } ( t ) = A { \int } _ { - \infty } ^ { t } y _ { 2 } ( \tau ) \mathrm { d } \tau + B { \int } _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } y _ { 2 } ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau + x _ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 2 } { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + a _ { 1 } { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + a _ { 0 } y ( t ) = b _ { 0 } x ( t ) + b _ { 1 } { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } + b _ { 2 } { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } }
$$

(a) 证明：系统S 可以由 $S _ { \imath }$ 和 $S _ { 2 }$ 两个因果线性时不变系统的级联构成， $s _ { \mathfrak { r } }$ 和 $S _ { 2 }$ 的输入-一输出关系分别为

$$
S _ { 1 } : 2 y _ { 1 } [ n ] = x _ { 1 } [ n ] - 5 x _ { 1 } [ n - 4 ]
$$

$$
S _ { 2 } : y _ { 2 } [ n ] = { \frac { 1 } { 2 } } y _ { 2 } [ n - 1 ] - { \frac { 1 } { 2 } } y _ { 2 } [ n - 3 ] + x _ { 2 } [ n ]
$$

(b) 画出 $S _ { 1 }$ 的方框图表示。

(c) 画出 $S _ { z }$ 的方框图表示。

(d)将 S的方框图表示画成 $s _ { \scriptscriptstyle 1 }$ 的方框图表示紧跟着 $S _ { 2 }$ 的方框图表示的级联。

(e) 将 S的方框图表示画成 $S _ { 2 }$ 的方框图表示紧跟着 $S _ { 1 }$ 的方框图表示的级联。

(f)证明:在(e)中得到的S方框图表示中，4个延迟单元可以合并成3个。这样所得到的方框图称为S的直接Ⅱ型实现;而在(d)和(e)中得到的方框图称为S的直接1型实现。

2.

而在(d)和(e)中得到的方框图称为S的直接1型实现。

2.59 考虑一个因果线性时不变系统S，其输入 x(t)和输出 y(t)由下列微分方程给出：

$$
a _ { 1 } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + a _ { 0 } y ( t ) = b _ { 0 } x ( t ) + b _ { 1 } \frac { \mathrm { d } x ( t ) } { \mathrm { d } t }
$$

(a) 证明

$$
y ( t ) = A { \int _ { - \infty } ^ { t } y ( \tau ) \mathrm { d } \tau } + B x ( t ) + C { \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau }
$$

并用常数 $a _ { 0 } , a _ { 1 } ,

a _ { 1 } , b _ { 0 }$ 和 $b _ { 1 }$ 来表示常数A，B和 $C _ { \circ }$

(b)证明S可以认为是下面两个因果线性时不变系统的级联：

$$
S _ { 1 } : y _ { 1 } ( t ) = B x _ { 1 } ( t ) + C \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

$$
S _ { 2 } : y _ { 2 } ( t ) = A { \int } _ { - \infty } ^ { t } y _ { 2 } ( \tau ) \mathrm { d } \tau + x _ { 2 } ( t )
$$

(c) 画出 $S _ { \mathrm { r } }$ 的方框图表示。

(d) 画出 $S _ { 2 }$ 的方框图表示。

(e) 将S的方框图表示画成 $S _ { \mathfrak { i } }$ 的方框图表示紧跟着 $S _ { 2 }$ 的方框图表示的级联。

(f) 将 S的方框图表示画成 $S _ { 2 }$ 的方框图表示紧跟着 $S _ { \nu }$ 的方框图表示的级联。

(g)证明：在(f)中2个积分器可以合并成1个。这样所得到的方框图称为S的直接Ⅱ型实现；而在(e)和(f)中所得到的方框图称为S的直接Ⅰ型实现。

2.60 考虑一个因果线性时不变系统 $s ,$ 其输入 ${ \pmb x } ( t )$ 和输出 $y ( t )$ 由下列微分方程给出：

$$
a _ { 2 } { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + a _ { 1 } { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + a _ { 0 } y ( t ) = b _ { 0 } x ( t ) + b _ { 1 } { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } + b _ { 2 } { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 }

t ) } { \mathrm { d } t } } + b _ { 2 } { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } }
$$

(a) 证明

$$
y ( t ) = A \int _ { - \infty } ^ { t } y ( \tau ) \mathrm { d } \tau + B \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } y ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau +
$$

$$
C x ( t ) + D { \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau } + E { \int _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } x ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau }
$$

并用常数 $a _ { 0 } \ : , \ : a _ { 1 } \ : , \ : a _ { 2 } \ : , \ : b _ { 0 } \ : , \ : b _ { 1 }$ 和 $b _ { 2 }$ 来表示常数A，B，C,

D和 $\scriptstyle { E _ { \circ } }$

(b)证明：S可以认为是下面两个因果线性时不变系统的级联：

$$
S _ { 1 } : y _ { 1 } ( t ) = C x _ { 1 } ( t ) + D { \int _ { - \infty } ^ { t } } x _ { 1 } ( \tau ) \mathrm { d } \tau + E { \int _ { - \infty } ^ { t } } \left( { \int _ { - \infty } ^ { \tau } } x _ { 1 } ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau
$$

$$
S _ { 2 } : y _ { 2 } ( t ) = A { \int } _ { - \infty } ^ { t } y _ { 2 } ( \tau ) \mathrm { d } \tau + B { \int } _ { - \infty } ^ { t } \left( \int _ { - \infty } ^ { \tau } y _ { 2 } ( \sigma ) \mathrm { d } \sigma \right) \mathrm { d } \tau + x _ { 2 } ( t )
$$

(c) 画出 $s _ { i }$ 的方框图表示。

---

## 第 124 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.61
Context: 2.62(a)在图P2.62(a)所示的力学系统中，作用于质量上的力 x(t)代表输入，而该质量的位移 y(t)代表输出。求关联x(t)和y(t)的微分方程。证明：该系统的自然响应是周期的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 1 } \mathrm { e } ^ { \mathrm { i } 2 \iota } + K _ { 2 } \mathrm { e } ^ { - \mathrm { i } 2 \iota } \big \}$ ，给出a的值。 (iii)因为电压和电流都是实数，证明：该系统的自然响应为一个衰减的正弦振荡。 图 P2.61 2.62(a)在图P2.62(a)所示的力学系统中，作用于质量上的力 x(t)代表输入，而该质量的位移 y(t)代表输出。求关联x(t)和y(t)的微分方程。证明：该系统的自然响应是周期的。 (b) 考虑图P2.62(b)，其中外力x(t)是输入，速度γ(t)是输出。小车的质量是 $\mathb

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (iii)因为电压和电流都是实数，证明：该系统的自然响应为一个衰减的正弦振荡。

[图像描述] part01_c82e30c6a72be360dedfe75918e9f13758de60f6f5328ac5e09b7c9ec68f43ad.jpg

RC电路图，电压源x(t)串联R=1Ω与C=1F，输出y(t)取自电容两端。

[图像描述] part01_cba116e3d24fda7e64d86578a244791e1d69b5834eec38bdea15b66347dc8177.jpg

RLC电路图，电压源经L=1H电感与C=1F电容，输出y(t)取电容端。

(d) 画出 $S _ { 2 }$ 的方框图表示。

(e)将S的方框图表示画成 $s _ { t }$ 的方框图表示紧跟着 $s _ { z }$ 的方框图表示的级联。

(f) 将S的方框图表示画成 $S _ { z }$ 的方框图表示紧跟着 $s _ { \iota }$ 的方框图表示的级联。

(g)证明；在(f)中4个积分器可以合并成2个。这样所得到的方框图称为S的直接Ⅱ型实现；而在(e)和(f)中所得到的方框图称为S的直接Ⅰ型实现。

扩充题

2.61(a)图P2.61(a)中，x(t)是输入电压，电容器上的电压y(t)是该系统的输出。

(i) 求联系 x(t)和γ(t)的微分方程。

(i) 求联系 x(t)和γ(t)的微分方程。

(ii)证明由(i)得出的微分方程的齐次解的形式为 $K _ { 1 } \mathrm { e } ^ { \mathrm { i } \omega _ { 1 } t } + K _ { 2 } \mathrm { e } ^ { \mathrm { i } \omega _ { 2 } t }$ ，给出 $\omega _ { 1 }$ 和 $\omega _ { 2 }$ 的值。

(iii)因为电压和电流都为实数，证明：系统的自然响应是正弦的。

(b)图P2.61(b)中， ${ \boldsymbol { \mathscr { x } } } ( t )$ 是输入电压，电容器上的电压y(t)是系统的输出。

(i) 求关联 x(t)和 y(t)的微分方程。

(ii)证明该系统的自然响应的形式为 $K e ^ { \mathbf { \xi } ^ { - } { \pmb { a } } t }$ ，给出a的值。

(c) 图 P2.61(c)中的 x(t)是输入电压，电容器上的电压 $y ( t )$ 是系统输出。

(c) 图 P2.61(c)中的 x(t)是输入电压，电容器上的电压 $y ( t )$ 是系统输出。

(i) 求关联x(t)和y(t)的微分方程。

(ii) 证明由(i)得出的微分方程的齐次解的形式为 $e ^ { - a t } \big \{ K _ { 1 } \mathrm { e } ^ { \mathrm { i } 2 \iota } + K _ { 2 } \mathrm { e } ^ { - \mathrm { i } 2 \iota } \big \}$ ，给出a的值。

(iii)因为电压和电流都是实数，证明：该系统的自然响应为一个衰减的正弦振荡。





图 P2.61

2.62(a)在图P2.62(a)所示的力学系统中，作用于质量上的力 x(t)代表输入，而该质量的位移 y(t)代表输出。求关联x(t)和y(t)的微分方程。证明：该系统的自然响应是周期的。

(b) 考虑图P2.62(b)，其中外力x(t)是输入，速度γ(t)是输出。

证明：该系统的自然响应是周期的。

(b) 考虑图P2.62(b)，其中外力x(t)是输入，速度γ(t)是输出。小车的质量是 $\mathbf { \nabla } m$ ，而运动摩擦系数是$\pmb { \rho } _ { \circ }$ 证明：该系统的自然响应随时间增加而衰减。

(c) 在图P2.62(c)所示的力学系统中，作用于质量上的力 x(t)代表输入，而该质量的位移y(t)代表输出。

(i) 求关联 x(t) 和 y(t)的微分方程。

(ii) 证明由(i)得出的微分方程的齐次解的形式为 $\mathrm { e } ^ { - \alpha } \lbrace K _ { 1 } \mathrm { e } ^ { j \iota } + K _ { 2 } \mathrm { e } ^ { - \mathrm { j } \iota } \rbrace$ ，给出a的值。

(iii)因为力和位移都是实数，证明：该系统的自然响应是一个衰减的正弦振荡。

---

## 第 125 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.62
Context: 信号与系统(第二版) 2.63 以每月支付D美元的办法偿还一笔100000美元的抵押贷款。利息(按月复利)是按每年末偿还金额12%计息的。例如，第一个月，总的欠款等于

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\ S 1 0 0 0 0 0 + { \bigg ( } { \frac { 0 . 1 2 } { 1 2 } } { \bigg ) } \ S 1 0 0 0 0 0 = \ S 1 0 1 0 0 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - \gamma y [ n - 1 ] = - D , \qquad n \geqslant 1\tag{P2.63-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 0 ] = \$ 10000
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \sum _ { k = 0 } ^ { \infty } h _ { k } \delta ( t - k T )\tag{P2.64-1}
$$

图 P2.62

2.63 以每月支付D美元的办法偿还一笔100000美元的抵押贷款。利息(按月复利)是按每年末偿还金额12%计息的。例如，第一个月，总的欠款等于

$$
\ S 1 0 0 0 0 0 + { \bigg ( } { \frac { 0 . 1 2 } { 1 2 } } { \bigg ) } \ S 1 0 0 0 0 0 = \ S 1 0 1 0 0 0
$$

现在的问题是要确定D，以使得在某一规定时间内，贷款全部还清，留下的余额为零。

（a）为了拟定这个问题，令 $\gamma [ n ]$ 记为第n个月支付后余下的未付欠款。假设贷款是在第0月借的，第1个月开始每月偿还。证明y[n]满足下列差分方程：

$$
y [ n ] - \gamma y [ n - 1 ] = - D , \qquad n \geqslant 1\tag{P2.

\qquad n \geqslant 1\tag{P2.63-1}
$$

初始条件为

$$
y [ 0 ] = \$ 10000
$$

其中γ是一个常数。确定γ的值。

(b)解(a)中的差分方程，求出 $\scriptstyle n \geqslant 0$ 时的 $\gamma [ n ]$ 0

提示:式(P2.63-1)的特解是一个常数Y，求出Y的值，并将 $n \geqslant 1$ 时的 $\gamma [ n ]$ 表示成特解与齐次解的和。通过式(P2.63-1)直接计算y[1]，定出齐次解中的未知常数，并与你的解进行比较。

(c)若该抵押贷款要在30年内(即每月支付D美元，共付360个月)偿清，求所需要的D值。

（d)在30年内总共付给银行的金额是多少？

(e)银行为什么要发放贷款？

2.64 逆系统的一个重要应用是希望消除某种类型的失真。其中一个很好的例子就是从声音信号中消除回音的问题。

64 逆系统的一个重要应用是希望消除某种类型的失真。其中一个很好的例子就是从声音信号中消除回音的问题。例如，如果某一礼堂有明显的回音，那么一个初始的声音冲激之后将会跟着一些衰减了的原声音冲激，它们在空间间隔上都是有规律分布开的。因此，对这一现象常常使用的模型是一个线性时不变系统，该系统的冲激响应由一个冲激串组成，即

$$
h ( t ) = \sum _ { k = 0 } ^ { \infty } h _ { k } \delta ( t - k T )\tag{P2.64-1}
$$

其中，T表示回波发生的间隔， $h _ { k }$ 表示由初始声音冲激产生的第k次回波的增益因子。

(a) 假定 ${ \pmb x } ( t )$ 代表原声音信号(比如由某一乐队发出的音乐)，而 $y ( t ) = x ( t ) * h ( t )$ 是实际听到的未经回音消除处理的信号。为了消除由回音引入的失真，假定用拾音器检测 $y ( t )$ ，并把获得的信号转换成电信号，仍然用 $y ( t )$ 表示这个信号，因为它代表了与该声音信号等价的电信号，并且经由声-电转换系统可从一处传至其他地方。

重要的是，由式(P2.64-1)给定的冲激响应的系统是可逆的。因此，可以找到一个线性时不变系统，使它的冲激响应g(t)满足

---

## 第 126 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - k N ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x y } [ n ] = \sum _ { m = - \infty } ^ { + \infty } x [ m + n ] y [ m ] \quad { \hat { \mathcal { H } } } \mathbb { I } \quad \phi _ { y x } [ n ] = \sum _ { m = - \infty } ^ { + \infty } y [ m + n ] x [ m ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x _ { i } x _ { j } } [ n ] , \qquad i \neq j , i , j = 1 , 2 , 3 , 4
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) * g ( t ) = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \sum _ { k = 0 } ^ { \infty } \ h _ { k } \delta [ n - k N ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x x } [ n ] = \sum _ { m = - \infty } ^ { + \infty } x [ m + n ] x [ m ] \vec { \mathrm {  ~ \ p i l ~ } } \phi _ { y y } [ n ] = \sum _ { m = - \infty } ^ { + \infty } y [ m + n ] y [ m ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.64
Context: $$
h [ n ] = \sum _ { k = 0 } ^ { \infty } \ h _ { k } \delta [ n - k N ]
$$ 的线性时不变系统是可逆的，而且有一个线性时不

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = \sum _ { k = 0 } ^ { \infty } g _ { k } \delta ( t - k T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = \sum _ { k = 0 } ^ { \infty } g _ { k } \delta [ n - k N ]
$$

$$
y ( t ) * g ( t ) = x ( t )
$$

于是按此方法处理电信号 $y ( t )$ ，然后再变换成声音信号，就能消除令人烦恼的回音。

所要求的冲激响应 $g ( t )$ 也是一个冲激串：

$$
g ( t ) = \sum _ { k = 0 } ^ { \infty } g _ { k } \delta ( t - k T )
$$

求各个 ${ \pmb { \beta } } _ { \pmb { k } }$ 所必须满足的代数方程组，并用 $h _ { k }$ 解出 ${ \pmb { \mathit { g } } } _ { 0 } , { \pmb { \mathit { g } } } _ { 1 }$ 和 ${ \pmb { \mathit { g } } } _ { 2 }$

(b) 假设 $h _ { 0 } = 1 , h _ { 1 } = 1 / 2$ ，而当 $_ { i \geqslant 2 }$ 时所有的 $\pmb { h } _ { i } = \pmb { 0 }$ ，这时， $g ( t )$ 是什么？

(c)回波产生器的一个很好的模型如图P2.

(c)回波产生器的一个很好的模型如图P2.64所示。所以，每一个回波都代表了被延迟T秒并乘以比例因子 $\pmb { \alpha }$ 后被反馈回来的 $y ( t )$ 。由于回波总是衰减了的，所以 $0 < \alpha < 1$ 0

(i) 该系统的单位冲激响应是什么？假定系统初始松弛，即若 $t < 0$ 时 ${ \pmb x } \left( { \pmb t } \right) = { \bf 0 }$ ，则 $t < 0$ 时$\gamma ( \pmb { t } ) = \mathbf { 0 } _ { \mathrm { c } }$

(ii)证明：若 $0 < \alpha < 1$ 则系统是稳定的;若 $\pmb { \alpha } > 1$ 则系统是不稳定的。

(ii) 这时 $\pmb { \theta } ^ { ( t ) }$ 是什么？用相加器、系数相乘器和T秒延迟单元构成这个逆系统。

用相加器、系数相乘器和T秒延迟单元构成这个逆系统。

(d)由于一直在考虑连续时间情况下的应用，所以讨论就以连续时间系统来进行。但是，同样的一般概念在离散时间情况下也是成立的，也就是说，单位脉冲响应为

$$
h [ n ] = \sum _ { k = 0 } ^ { \infty } \ h _ { k } \delta [ n - k N ]
$$

图 P2.64

的线性时不变系统是可逆的，而且有一个线性时不

变系统作为它的逆系统，其单位脉冲响应是

$$
g [ n ] = \sum _ { k = 0 } ^ { \infty } g _ { k } \delta [ n - k N ]
$$

不难验证， ${ \pmb { \mathit { \varepsilon } } } _ { \pmb { \mathit { \varepsilon } } } ^ { \pmb { \mathcal { \mathstrut } } } _ { \pmb { \mathit { \varepsilon } } }$ 段满足与(a)中同样的代数方程组。

现在考虑单位脉冲响应为

$$
h [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - k N ]
$$

的离散时间线性时不变系统。该系统是不可逆的。试找出能够产生同样输出的两个输入。

2.65 在习题1.45中，介绍并研究了连续时间信号相关函数的某些基本性质。离散时间信号的相关函数基本上也具有与连续时间信号相关函数相同的性质，并且两者在很多应用中都是极为重要的(如在习题2.66和习题2.67中所讨论的)。本题将介绍离散时间相关函数，并研究它的几个性质。

令 ${ \pmb x } [ { \pmb n } ]$ 和 $\gamma [ n ]$ 是两个实数值的离散时间信号。 ${ \pmb x } [ { \pmb n } ]$ 和 $\gamma [ n ]$ 的自相关函数(autocorrelation function)$\left. \phi _ { \pi } [ n ] \right.

${ \pmb x } [ { \pmb n } ]$ 和 $\gamma [ n ]$ 的自相关函数(autocorrelation function)$\left. \phi _ { \pi } [ n ] \right.$ 和 $\phi _ { \gamma \gamma } [ n ]$ 分别定义如下：

$$
\phi _ { x x } [ n ] = \sum _ { m = - \infty } ^ { + \infty } x [ m + n ] x [ m ] \vec { \mathrm {  ~ \ p i l ~ } } \phi _ { y y } [ n ] = \sum _ { m = - \infty } ^ { + \infty } y [ m + n ] y [ m ]
$$

而互相关函数(cross-correlation function)则由下式给出：

$$
\phi _ { x y } [ n ] = \sum _ { m = - \infty } ^ { + \infty } x [ m + n ] y [ m ] \quad { \hat { \mathcal { H } } } \mathbb { I } \quad \phi _ { y x } [ n ] = \sum _ { m = - \infty } ^ { + \infty } y [ m + n ] x [ m ]
$$

与连续时间情况下相同，这些函数也具有某些对称特性。

具体而言， $\phi _ { { \pmb x } \pmb \chi } \left[ { \pmb n } \right]$ 和 $\phi _ { \gamma \gamma } [ n ]$ 是偶函数，而$\phi _ { x y } [ n ] = \phi _ { y z } [ { \bf \epsilon } - n ]$ O

(a) 对图 P2.65 所示信号 ${ \pmb x } _ { 1 } \left[ n \right] , { \pmb x } _ { 2 } \left[ n \right] , { \pmb x } _ { 3 } \left[ { \pmb n } \right]$ 和 ${ \pmb x } _ { 4 } \left[ n \right]$ 计算自相关序列。

(b)对图 P2.65 所示的 $x _ { i } [ n ] , i = 1 , 2 , 3 , 4$ 计算互相关序列

$$
\phi _ { x _ { i } x _ { j } } [ n ] , \qquad i \neq j , i , j = 1 , 2 , 3 , 4
$$

---

## 第 127 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau\tag{P2.67-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.66
Context: 2.66 设图 P2.66 中的 $h _ { 1 } \left( t \right) , h _ { 2 } \left( t \right)$ 和 $h _ { 3 } \left( t \right)$ 是三个线性时不变系统的单位冲激响应。这三个信号称为沃尔什函数(Walshfunction)。由于沃尔什函数很容易用数字逻辑电路产生，而且与这些函数中的每一个相乘都可以用一种极性倒换开关的简单方式来实现，因此具有很大的实际意义。 (a)确定并草拟出一个连续时间信号 $x _ { 1 } ( t )$ ，使它具有如下性质：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { i j } ( t ) = x _ { i } ( t ) * h _ { j } ( t ) , \ i \ne j
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x x } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) x ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.65
Context: (d) 设 $h [ n ] = x _ { 1 } \left[ n \right] , x _ { 1 } \left[ n \right]$ 示于图P2.65中，并设单位脉冲响应为 $\mathbb { h } [ n ]$ 的线性时不变系统，当输入 ${ \pmb x } [ { \pmb n } ]$ 也等于 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 时的输出为y[n]。利用(c)的结果，计算 $\phi _ { x y } [ n ]$ 和 $\phi _ { y y } [ n ]$ o 2.66 设图 P2.66 中的 $h _ { 1 } \left( t \right) ,

66 设图 P2.66 中的 $h _ { 1 } \left( t \right) , h _ { 2 } \left( t \right)$ 和 $h _ { 3 } \left( t \right)$ 是三个线性时不变系统的单位冲激响应。这三个信号称为沃尔什函数(Walshfunction)。由于沃尔什函数很容易用数字逻辑电路产生，而且与这些函数中的每一个相乘都可以用一种极性倒换开关的简单方式来实现，因此具有很大的实际意义。

(c) 设 $\pmb { x } [ \pmb { n } ]$ 是单位脉冲响应为 $\textstyle h [ n ]$ 的线性时不变系统的输入，相应的输出为 $\boldsymbol { y } \left[ \boldsymbol { n } \right]$ 。求用 $\phi _ { \ast x } \left[ n \right]$ 和$\pmb { h } [ \pmb { n } ]$ 表示 $\phi _ { x y } [ n ]$ 和 $\phi _ { y } [ n ]$ 的表达式。说明怎样能够把 $\phi _ { x y } \left[ n \right]$ 和 $\phi _ { \gamma } [ n ]$ 看成以 $\phi _ { \pi } ( n ]$ 作为输人时，线性时不变系统的输出。提示：要通过明确地给出这两个系统的单位脉冲响应来做此题。

(d) 设 $h [ n ] = x _ { 1 } \left[ n \right] , x _ { 1 } \left[ n \right]$ 示于图P2.

(d) 设 $h [ n ] = x _ { 1 } \left[ n \right] , x _ { 1 } \left[ n \right]$ 示于图P2.65中，并设单位脉冲响应为 $\mathbb { h } [ n ]$ 的线性时不变系统，当输入 ${ \pmb x } [ { \pmb n } ]$ 也等于 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 时的输出为y[n]。利用(c)的结果，计算 $\phi _ { x y } [ n ]$ 和 $\phi _ { y y } [ n ]$ o

图 P2.65

2.66 设图 P2.66 中的 $h _ { 1 } \left( t \right) , h _ { 2 } \left( t \right)$ 和 $h _ { 3 } \left( t \right)$ 是三个线性时不变系统的单位冲激响应。这三个信号称为沃尔什函数(Walshfunction)。由于沃尔什函数很容易用数字逻辑电路产生，而且与这些函数中的每一个相乘都可以用一种极性倒换开关的简单方式来实现，因此具有很大的实际意义。

图 P2.

图 P2.66

(a)确定并草拟出一个连续时间信号 $x _ { 1 } ( t )$ ，使它具有如下性质：

(i) ${ \pmb x } _ { 1 } \left( t \right)$ 是实信号。

(ii) $t < 0$ 时 $\pmb { x } _ { 1 } \left( t \right) = 0 _ { \circ }$

(iii) $\pmb { t } \geqslant 0$ 时 $\mid x _ { 1 } \left( t \right) \mid \leqslant 1$

(iv) $y _ { 1 } \left( t \right) = x _ { 1 } \left( t \right) * h ( t )$ 在 t =4时尽可能大。

(b) 对 ${ \pmb x } _ { 2 } \left( t \right)$ 和 ${ \pmb x } _ { 3 } \left( t \right)$ 重做(a)，并使 $y _ { 2 } ( t ) = x _ { 2 } ( t ) * h _ { 2 } ( t )$ 和 $y _ { 3 } ( t ) = x _ { 3 } ( t ) * h _ { 3 } ( t )$ 的值在 $\pmb { t = 4 }$ 时尽可能大。

(c)当i,

(c)当i,j=1，2,3时，在t=4处

$$
y _ { i j } ( t ) = x _ { i } ( t ) * h _ { j } ( t ) , \ i \ne j
$$

的值是什么？

具有单位冲激响应为 $h _ { i } ( t )$ 的系统，对信号 ${ \pmb x } _ { i } ( t )$ 来说称为匹配滤波器(matched filter)。这是因为，为了产生最大的输出信号，系统的单位冲激响应已对信号 ${ \pmb x } _ { i } ( t )$ 进行了“调谐”。在下题中，将把匹配滤波器的概念与连续时间信号相关函数的概念联系起来。

2.67 两个连续时间实信号 $x ( t )$ 和γ(t)的互相关函数是

$$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau\tag{P2.

67-1}
$$

在上式中令 $\boldsymbol { y } ( t ) = \boldsymbol { x } ( t )$ 就可以得到一个信号x(t)的自相关函数

$$
\phi _ { x x } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) x ( \tau ) \mathrm { d } \tau
$$

---

## 第 128 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图 P2.67
Context: (c) 在(b)中所确定的系统就是信号 ${ \pmb x } ( t )$ 的匹配滤波器。匹配波波器的这个定义与习题2.66中介绍的定义是等同的，关于这一点可由下面看出：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
M X X = \angle E X X - \angle E X X - \angle E X X\tag{P2.67-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } h ^ { 2 } ( t ) \mathrm { d } t = M ,
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { b } ^ { a } u ( t ) \nu ( t ) \mathrm { d } t \leqslant \left[ \int _ { a } ^ { b } u ^ { 2 } ( t ) \mathrm { d } t \right] ^ { 1 / 2 } \left[ \int _ { a } ^ { b } \nu ^ { 2 } ( t ) \mathrm { d } t \right] ^ { 1 / 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b)设x(t)是一个已知信号，并假定 ${ \pmb x } ( t )$ 为有限持续期，即 $t < 0$ 和 ${ \dot { t } } > T$ 时 ${ \pmb x } ( t ) = { \bf 0 } ,$ 求一个线性时不变系统的单位冲激响应，使该系统当输入为x(t)时，输出为 $\phi _ { x x } ( t - T )$ 0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ${ \pmb x } ( t )$ 为有限持续期，即 $t < 0$ 和 ${ \dot { t } } > T$ 时 ${ \pmb x } ( t ) = { \bf 0 } ,$ 求一个线性时不变系统的单位冲激响应，使该系统当输入为x(t)时，输出为 $\phi _ { x x } ( t - T )$ 0 (a) (b) 图 P2.67 (c) 在(b)中所确定的系统就是信号 ${ \pmb x } ( t )$ 的匹配滤波器。匹配

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 求一个线性时不变系统的单位冲激响应，使该系统当输入为x(t)时，输出为 $\phi _ { x x } ( t - T )$ 0 (a) (b) 图 P2.67 (c) 在(b)中所确定的系统就是信号 ${ \pmb x } ( t )$ 的匹配滤波器。匹配波波器的这个定义与习题2.66中介绍的定义是等同的，关于这一点可由下面看出： 设 ${ \pmb x } ( t )$ 与(b)中相同， $y ( t )$ 是一个具有实单位冲激响应h(t

[图像描述] part01_d648c78075952fd3dce929c496fce248569c2ab9930e8ea386c5e5ed45c0aba7.jpg

三角脉冲x₁(t)，t=0起线性升至t=2处峰值1后陡降。

[图像描述] part01_dc3916b76741bebce0c03917cf8f2b13d105a2352d980609c1830e311c46505d.jpg

分段矩形信号x₂(t)，0至3为+1、3至5为-1、5至6为+1、6至7为-1。

(a) 对图 $\mathbf { \rho } _ { \mathbf { { P } } 2 . 6 7 \left( \mathbf { \rho } \mathbf { a } \right) }$ 中的 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \boldsymbol { x } } _ { 2 } \left( t \right)$ 分别计算它们的自相关函数。

(b)设x(t)是一个已知信号，并假定 ${ \pmb x } ( t )$ 为有限持续期，即 $t < 0$ 和 ${ \dot { t } } > T$ 时 ${ \pmb x } ( t ) = { \bf 0 } ,$ 求一个线性时不变系统的单位冲激响应，使该系统当输入为x(t)时，输出为 $\phi _ { x x } ( t - T )$ 0





(a)

(b)
图 P2.67

(c) 在(b)中所确定的系统就是信号 ${ \pmb x } ( t )$ 的匹配滤波器。匹配波波器的这个定义与习题2.

匹配波波器的这个定义与习题2.66中介绍的定义是等同的，关于这一点可由下面看出：

设 ${ \pmb x } ( t )$ 与(b)中相同， $y ( t )$ 是一个具有实单位冲激响应h(t)的线性时不变系统对x(t)的响应。假设 $\mathbf { \chi } _ { t < 0 }$ 和 $t > T$ 时 $h ( t ) = 0 ,$ 。证明：在约束条件

$$
\int _ { 0 } ^ { T } h ^ { 2 } ( t ) \mathrm { d } t = M ,
$$

$$
M X X = \angle E X X - \angle E X X - \angle E X X\tag{P2.67-2}
$$

下，使 $y ( T )$ 为最大的h(t)就是(b)中所确定的单位冲激响应乘以一个标量因子。

67-2}
$$

下，使 $y ( T )$ 为最大的h(t)就是(b)中所确定的单位冲激响应乘以一个标量因子。提示:对任意两个信号u(t)和v(t)，施瓦兹(Schwartz)不等式表明

$$
\int _ { b } ^ { a } u ( t ) \nu ( t ) \mathrm { d } t \leqslant \left[ \int _ { a } ^ { b } u ^ { 2 } ( t ) \mathrm { d } t \right] ^ { 1 / 2 } \left[ \int _ { a } ^ { b } \nu ^ { 2 } ( t ) \mathrm { d } t \right] ^ { 1 / 2 }
$$

利用这一关系可求得 $y ( T )$ 的界。

(d)由式(P2.67-2)给出的约束条件只是对单位冲激响应给出了一个尺度，因为M的增加只不过改变(c)中提到的标量乘数。因此可以看出，在(b)和(c)中特别选取的h(t)就是为了产生最大输出而与信号x(t)达到了匹配。

因此可以看出，在(b)和(c)中特别选取的h(t)就是为了产生最大输出而与信号x(t)达到了匹配。正如将要指出的，这在很多应用中是极为重要的性质。

在通信问题中，人们往往都愿意发送信息含量尽可能少的那种信号。例如，如果某一复杂的消息编成一串二进制数的序列，就可想象一个系统，该系统是一比特接着一比特地发送这条信息。每一比特都可以通过发送一种信号来传送，例如：如果这个比特是0，就发信号 ${ \boldsymbol { x } } _ { 0 } ( t )$ ;如果是1就发不同的信号 ${ \pmb x } _ { 1 } ( t )$ 。

如果是1就发不同的信号 ${ \pmb x } _ { 1 } ( t )$ 。这时，接收这些信号的系统必须能够辨别出已经接收到的是 ${ \pmb x } _ { 0 } \left( t \right)$ ，还是 $\pmb { x } _ { 1 } \left( t \right)$ 直观看来，在接收装置中必须有两个系统，一个对 ${ \pmb x } _ { 0 } ( t )$ “调谐”，另一个对 ${ \pmb x } _ { 1 } \left( t \right) ^ { \ast }$ 调谐”。这里所指的“调谐”就是对某信号“调谐”的系统在接收到该信号后，系统会产生一个大的输出。当一个特定信号被接收时，系统能产生一个大的输出的这种性质正是匹配滤波器所具有的。

实际上，在信号发送和接收过程中，失真和干扰总是存在的。因此，就希望匹配波波器对与其相匹配的输入信号的响应和其他被传送信号的响应之间有最大的差别。为了说明这一点。

为了说明这一点。考虑图 P2.67(b) 中的两个信号 ${ \pmb x } _ { 0 } ( t )$ 和 ${ \pmb x } _ { 1 } \left( t \right)$ 。设 $L _ { 0 }$ 表示对 ${ \pmb x } _ { 0 } ( t )$ 匹配的滤波器， $L _ { 1 }$ 表示对 ${ \pmb x } _ { 1 } \left( t \right)$ 匹配的滤波器。

(i) 分别概略画出 $L _ { 0 }$ 和 $L _ { 1 }$ 各自对 ${ \pmb x } _ { 0 } ( t )$ 和 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应。

---

## 第 129 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { k } [ n ] = \underbrace { u _ { - 1 } [ n ] * u _ { - 1 } [ n ] * \dots * u _ { - 1 } [ n ] } _ { | k | \mathcal { K } } , \ k < 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { k } [ n ] = \underbrace { u _ { 1 } [ n ] * u _ { 1 } [ n ] * \dots * u _ { 1 } [ n ] } _ { k \mathrm { \normalfont : } j \mathrm { \normalfont : } } , k > 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * u [ n ] = \sum _ { m = - \infty } ^ { \infty } x [ m ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } g ( \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau = - g ^ { \prime } ( 0 )\tag{P2.69-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f ( t ) u _ { 1 } ( t ) = f ( 0 ) u _ { 1 } ( t ) - f ^ { \prime } ( 0 ) \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * u _ { 1 } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t - \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau = x ^ { \prime } ( t )\tag{P2.69-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \alpha p ( t - t _ { 0 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - 1 } [ n ] = u [ n ] \dot { \ast } \mathfrak { h } u _ { 0 } [ n ] = \delta \{ n \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * \delta [ n ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x p } ( t _ { 0 } ) = \operatorname* { m a x } _ { t } \phi _ { x p } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { p p } ( 0 ) = \operatorname* { m a x } _ { t } \phi _ { p p } ( t )
$$

(ii) 比较这些响应在 $t = 4$ 时的值。在 $L _ { 0 }$ 对 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应和 $L _ { 1 }$ 对 ${ \boldsymbol { x } } _ { 0 } \left( t \right)$ 的响应在 $\pmb { t = 4 }$ 两者都为零时，如何改变 ${ \pmb x } _ { 0 } ( t )$ 以使接收机更容易区分开 ${ \pmb x } _ { 0 } ( t )$ 和 $\pmb { x } _ { 1 } \left( t \right) \mathinner { ? }$

2.68 匹配滤波器和相关函数起着重要作用的另一个应用是雷达系统。雷达的基本原理是向目标发送的电磁脉冲被目标反射而回到发送端，反射波的延时与目标距离成正比。在理想情况下，被接收的信号只不过是时移了的，并在大小上可能有些变化的原发送信号。

在理想情况下，被接收的信号只不过是时移了的，并在大小上可能有些变化的原发送信号。

设 $p ( t )$ 是发出的原脉冲，证明

$$
\phi _ { p p } ( 0 ) = \operatorname* { m a x } _ { t } \phi _ { p p } ( t )
$$

也说是 $\phi _ { p p } ( 0 )$ 是从 $\phi _ { p p } ( t )$ 中取到的最大值。利用这一关系推论：若发送端接收到的回波为

$$
x ( t ) = \alpha p ( t - t _ { 0 } )
$$

其中α为一个正常数，那么

$$
\phi _ { x p } ( t _ { 0 } ) = \operatorname* { m a x } _ { t } \phi _ { x p } ( t )
$$

提示：利用施瓦兹不等式。

因此，简单的雷达测距系统工作方式就是基于利用一个对发送波形 $p ( t )$ 匹配的匹配滤波器，并记录下该系统的输出达到最大值时的时刻来完成的。

2.69 2.

2.69 2.5 节曾将单位冲激偶用如下方程来表征：

$$
x ( t ) * u _ { 1 } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t - \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau = x ^ { \prime } ( t )\tag{P2.69-1}
$$

其中x(t)为任意信号。并据此导出了如下关系：

$$
\int _ { - \infty } ^ { + \infty } g ( \tau ) u _ { 1 } ( \tau ) \mathrm { d } \tau = - g ^ { \prime } ( 0 )\tag{P2.69-2}
$$

(a)通过证明式(P2.69-2)包含有式(P2.69-1)来证明式(P2.69-2)是 $u _ { 1 } \left( t \right)$ 的一种等效表示。

69-2)包含有式(P2.69-1)来证明式(P2.69-2)是 $u _ { 1 } \left( t \right)$ 的一种等效表示。

提示：固定t，定义信号 ${ \pmb g } ( \tau ) = { \pmb x } ( t - \tau )$ 0

因此看到，单位冲激或单位冲激偶用在卷积意义下的表现如何来表征，与当它和任意信 $\mathbf { \Pi } _ { 5 g \left( t \right) }$ 相乘之后在积分意义下的表现如何来表征是等价的。事实上，正如2.5节所指出的，这些运算定义的等效性对所有信号，特别是对所有奇异函数都是成立的。

(b)设f(t)是一个已知信号，证明

$$
f ( t ) u _ { 1 } ( t ) = f ( 0 ) u _ { 1 } ( t ) - f ^ { \prime } ( 0 ) \delta ( t )
$$

(通过证明等式两边具有相同的运算定义来证明)。

(c) $\int _ { - \infty } ^ { + \infty } x \left( \tau \right) u _ { 2 } \left( t \right) \mathrm { d } \tau$ 的值是什么？

对 $f ( t ) u _ { 2 } ( t )$ 找一个类似于(b)中对 $f ( t ) u _ { 1 } ( t )$ 的表示式。

2.70 用类似于连续时间奇异函数的方法，可以定义一组离散时间信号。具体而言，令

$$
u _ { - 1 } [ n ] = u [ n ] \dot { \ast } \mathfrak { h } u _ { 0 } [ n ] = \delta \{ n \}
$$

并定义

$$
u _ { k } [ n ] = \underbrace { u _ { 1 } [ n ] * u _ { 1 } [ n ] * \dots * u _ { 1 } [ n ] } _ { k \mathrm { \normalfont : } j \mathrm { \normalfont : } } , k > 0
$$

和

$$
u _ { k } [ n ] = \underbrace { u _ { - 1 } [ n ] * u _ { - 1 } [ n ] * \dots * u _ { - 1 } [ n ] } _ { | k | \mathcal { K } } ,

\ k < 0
$$

注意到

$$
x [ n ] * \delta [ n ] = x [ n ]
$$

$$
x [ n ] * u [ n ] = \sum _ { m = - \infty } ^ { \infty } x [ m ]
$$

---

## 第 130 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * u _ { 1 } [ n ] = x [ n ] - x [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 , \quad \forall \dag \Sigma \dag \mathcal { F } \dag \Xi \dag \mathcal { H } \dag \mathcal { t } \dag t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { k } [ n ] = { \frac { ( - 1 ) ^ { n } k ! } { n ! ( k - n ) ! } } [ u [ n ] - u [ n - k - 1 ] ]\tag{P2.70-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - ( k + 1 ) } [ n ] - u _ { - ( k + 1 ) } [ n - 1 ] = u _ { - k } [ n ]\tag{P2.70-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - k } [ n ] = \frac { ( n + k - 1 ) ! } { n ! ( k - 1 ) ! } u [ n ]\tag{P2.70-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * [ g ( t ) * h ( t ) ] = [ x ( t ) * g ( t ) ] * h ( t ) = [ x ( t ) * h ( t ) ] * g ( t )\tag{P2.71-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P2.71
Context: (iii) 先将x(t)与 $\boldsymbol { u } ( t )$ 卷积，再把结果与 $u _ { 1 } \left( t \right)$ 卷积。 (b) 当

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \boldsymbol { x } } ( t ) = { \mathbf { e } } ^ { - t } } \\
 { { \boldsymbol { h } } ( t ) = { \mathbf { e } } ^ { - t } { \boldsymbol { u } } ( t ) } \\
 { { \boldsymbol { g } } ( t ) = { \boldsymbol { u } } _ { 1 } ( t ) + \delta ( t ) } \end{array}
$$

和

$$
x [ n ] * u _ { 1 } [ n ] = x [ n ] - x [ n - 1 ]
$$

(a) 求 $\sum _ { m = \infty } ^ { \infty } x [ m ] u _ { 1 }$ [m]的值。

(b) 证明： $. x [ n ] u _ { 1 } [ n ] = x [ 0 ] u _ { 1 } [ n ] - [ x [ 1 ] - x [ 0 ] ] \delta [ n - 1 ] = x [ 1 ] u _ { 1 } [ n ] - [ x [ 1 ] - x [ 0 ] ] \delta [ n ] _ { \mathrm { o u t } }$

(c) 概略画出信号 ${ \pmb u } _ { 2 } \left[ n \right]$ 和 ${ \pmb u } _ { 3 } \left[ n \right]$ 0

(d) 画出 $\pmb { u } _ { - 2 } \left[ n \right]$ 和 ${ \pmb u } _ { - 3 } \left[ { \pmb n } \right]$ o

(e) 证明：一般对 $k > 0$ ，有

$$
u _ { k } [ n ] = { \frac { ( - 1 ) ^ { n } k ! } { n ! ( k - n ) ! }

{ n ! ( k - n ) ! } } [ u [ n ] - u [ n - k - 1 ] ]\tag{P2.70-1}
$$

提示：用归纳法。由 $\mathbf { \eta } ( \mathbf { c } )$ 很明显，当 $\pmb { k } = 2$ 和3时， $u _ { k } \left[ n \right]$ 满足式(P2.70-1);然后假定对 ${ \pmb u } _ { k } \left[ \pmb { n } \right]$ 式(P2.70-1)成立，再用 ${ \pmb u } _ { { \pmb k } } \left[ n \right]$ 写出 $u _ { k + 1 } \left[ n \right]$ ，并证明对 $u _ { k + 1 } \left[ n \right]$ ，等式也是成立的。

(f) 证明：一般对 $\pmb { k } > \mathbf { 0 }$ ，有

$$
u _ { - k } [ n ] = \frac { ( n + k - 1 ) ! } { n ! ( k - 1 ) ! } u [ n ]\tag{P2.70-2}
$$

提示：再次应用归纳法。

{ n ! ( k - 1 ) ! } u [ n ]\tag{P2.70-2}
$$

提示：再次应用归纳法。注意

$$
u _ { - ( k + 1 ) } [ n ] - u _ { - ( k + 1 ) } [ n - 1 ] = u _ { - k } [ n ]\tag{P2.70-3}
$$

然后假定式(P2.70-2)对 $\pmb { u } _ { - k } [ \pmb { n } ]$ 成立，利用式(P2.70-3)证明它对 $\pmb { u } _ { - ( \pmb { k } + 1 ) } \left[ \pmb { n } \right]$ 也是正确的。

2.71 这一章已经利用了使线性时不变系统分析大为简化的几个性质和概念。本题中对其中两个性质进行比较深入的讨论。我们将要看到，在某些很特殊的情况下，应用这些性质时必须倍加细心，因为这些性质不是无条件成立的。

(a)卷积(无论对连续时间还是离散时间情况)的一个基本而重要的性质是结合律性质，即如果 ${ \pmb x } ( \mathbf { \sigma } _ { t } )$ h(t)和 ${ \pmb g } ( t )$ 是三个信号，那么

$$
x ( t ) * [ g ( t ) * h ( t ) ] = [ x ( t ) * g ( t ) ] * h ( t ) = [ x ( t ) * h ( t ) ] * g ( t )\tag{P2.71-1}
$$

只要这三个表示式都有确切的定义并且是有限的，这个关系一般都成立。因为现实中一般都属于这种情况，所以在应用时无须评注或进行什么假定。然而，在某些情况下却不是这样。例如，考虑图P2.71所示的系统，取 $h ( t ) = u _ { 1 } ( t ) , g ( t ) = u ( t )$ ，比较这个系统对输入

$$
x ( t ) = 1 ,

g ( t ) = u ( t )$ ，比较这个系统对输入

$$
x ( t ) = 1 , \quad \forall \dag \Sigma \dag \mathcal { F } \dag \Xi \dag \mathcal { H } \dag \mathcal { t } \dag t
$$

的响应。根据式(P2.71-1)所建议的三种不同方法，并根据图P2.71来做。

(i) 先将两个冲激响应卷积，再把所得结果与 ${ \pmb x } ( t )$ 卷积。

(ii) 先将 ${ \pmb x } ( t )$ $u _ { 1 } \left( t \right)$ 卷积，再把结果与 $u ( t )$ 卷积。

(iii) 先将x(t)与 $\boldsymbol { u } ( t )$ 卷积，再把结果与 $u _ { 1 } \left( t \right)$ 卷积。

图 P2.

图 P2.71

(b) 当

$$
\begin{array} { l } { { \boldsymbol { x } } ( t ) = { \mathbf { e } } ^ { - t } } \\
 { { \boldsymbol { h } } ( t ) = { \mathbf { e } } ^ { - t } { \boldsymbol { u } } ( t ) } \\
 { { \boldsymbol { g } } ( t ) = { \boldsymbol { u } } _ { 1 } ( t ) + \delta ( t ) } \end{array}
$$

时，重做(a)。

(c) 对

---

## 第 131 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) * g ( t ) = \delta ( t )\tag{P2.71-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left| \displaystyle \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right| < \infty\tag{P2.71-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { - k } ( t ) = \frac { t ^ { k - 1 } } { ( k - 1 ) ! } u ( t ) , \qquad k = 1 , 2 , 3 \cdot \cdot ,
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } } { \mathrm { d } t } } \delta _ { \Delta } ( t ) = { \frac { 1 } { \Delta } } [ \delta ( t ) - \delta ( t - \Delta ) ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \begin{array} { l } { \displaystyle x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } } \\
 { \displaystyle h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] } \\
 { \displaystyle g [ n ] = \delta [ n ] - { \frac { 1 } { 2 } } \delta [ n - 1 ] } \end{array} }
$$

$$
{ \begin{array} { l } { \displaystyle x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } } \\
 { \displaystyle h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] } \\
 { \displaystyle g [ n ] = \delta [ n ] - { \frac { 1 } { 2 } } \delta [ n - 1 ] } \end{array} }
$$

重做(a)。

因此，一般来说，当且仅当式(P2.71-1)中的三个表达式都有意义(即用线性时不变系统来解释有意义)时，卷积的结合律性质才成立。例如，在 $\bf ( \tilde { a } )$ 中先对一个常数微分，然后再积分是有意义的；而先对常数从 $t = - \infty$ 积分，然后再微分却无意义，这是因为在这种情况下结合律性质被破坏了。与上述讨论密切相关的是逆系统的问题。

与上述讨论密切相关的是逆系统的问题。现考虑单位冲激响应 $\pmb { h } ( t ) = \pmb { u } ( t )$ 的线性时不变系统。如同在(a)中看到的，有一些输入，比如 $x ( t ) =$ 非零常数，使该系统对它们的输出为无穷大。因此，研究把这种输出取逆来恢复输入的问题就毫无意义了。然而，如果只限于讨论产生有限输出的输入，也即满足

$$
\left| \displaystyle \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right| < \infty\tag{P2.71-2}
$$

的那些输入，那么该系统仍是可逆的，并且单位冲激响应为 $u _ { 1 } \left( t \right)$ 的线性时不变系统就是它的逆系统。

(d) 证明：冲激响应为 $u _ { 1 } \left( t \right)$ 的线性时不变系统是不可逆的。

(d) 证明：冲激响应为 $u _ { 1 } \left( t \right)$ 的线性时不变系统是不可逆的。

提示：找出两个不同的输入，它们在所有时间上都产生零输出。

然而，若将输入限于满足式(P2.71-2)的输入，试证明该系统是可逆的。

提示：在习题1.44中已证明，除 ${ \boldsymbol { x } } ( t ) = 0$ 以外，没有其他任何输入能在全部时间内产生零输出，这个线性时不变系统就是可逆的。能有两个都满足式(P2.71-2)的输入 ${ \boldsymbol { x } } ( t )$ ，当它们与 $u _ { 1 } \left( t \right)$ 卷积时产生的响应都恒等于零吗？

在本题中业已说明的可归纳如下：

(i) 如果 $x ( t ) , h ( t )$ 和 $g ( t )$ 是三个信号，且 $x ( t ) * g ( t ) ,

h ( t )$ 和 $g ( t )$ 是三个信号，且 $x ( t ) * g ( t ) , x ( t ) * h ( t )$ 和 $h ( t ) * g ( t )$ 全都有确切的定义，而且是有限值，则结合律，即式(P2.71-1)成立。

(ii) 设 $h ( t )$ 是一个线性时不变系统的单位冲激响应，并假设第二个系统的单位冲激响应 $g ( t )$ 有如下性质：

$$
h ( t ) * g ( t ) = \delta ( t )\tag{P2.71-3}
$$

那么由(i)，对所有输 $\lambda _ { \lambda } ( t )$ ，当 $x ( t ) * h ( t )$ 和 ${ \boldsymbol { x } } ( t ) * g ( t )$ 都有确切定义且为有限值时，图P2.71所示系统的两种级联所起的作用都相当于恒等系统，因此这两个系统可互相认为是另一个系统的逆系统。例如，若 $h ( t ) = u ( t ) , g ( t ) = u _ { 1 } ( t )$ ，只要限定输入满足式(P2.

例如，若 $h ( t ) = u ( t ) , g ( t ) = u _ { 1 } ( t )$ ，只要限定输入满足式(P2.71-2)，就可认为这两个系统互为逆系统。

因此可以看出，只要涉及的所有卷积都是有限的，那么式(P2.71-1)的结合律性质和由式(P2.71-3)给出的线性时不变逆系统的定义都是正确的。由于在任何实际问题中确实都是这种情况，一般在应用这些性质时都无须加以评注或者限制。应该指出:尽管大多数讨论都是以连续时间信号和系统为例的，但是相同的结论在离散时间情况下也能得到，(c)中就是一个例证。

2.

2.72 设 $\delta _ { \Delta } \left( t \right)$ 为 $0 < t \leqslant \Delta$ 条件下的高为 $\frac { 1 } { \Delta }$ 的矩形脉冲，证明

$$
{ \frac { \mathrm { d } } { \mathrm { d } t } } \delta _ { \Delta } ( t ) = { \frac { 1 } { \Delta } } [ \delta ( t ) - \delta ( t - \Delta ) ]
$$

2.73 用归纳法证明：

$$
u _ { - k } ( t ) = \frac { t ^ { k - 1 } } { ( k - 1 ) ! } u ( t ) , \qquad k = 1 , 2 , 3 \cdot \cdot ,
$$

---

## 第 132 页

第3章 周期信号的傅里叶级数表示

3.0 引言

通过第2章所建立的卷积和来表示、分析线性时不变系统，基于将信号表示成一组移位单位冲激的线性组合。第3章至第5章将讨论信号与线性时不变系统的另一种表示。和第2章一样，讨论的出发点仍是将信号表示成一组基本信号的线性组合，不过这时所用的基本信号是复指数，所得到的表示就是连续时间和离散时间傅里叶级数和傅里叶变换。读者将会看到，这些表示法也能够用来构成范围相当广泛而有用的一类信号。

这样就可以按照在第2章所做的那样来处理，即根据叠加性质，线性时不变系统对任意一个由这些基本信号线性组合而成的输入信号的响应，就是系统对这些基本信号单个响应的线性组合。

在第2章中，这些单个响应皆为单位脉冲(或冲激)响应的移位，这样就导出了卷积和或卷积积分。这一章将会发现，线性时不变系统对复指数信号的响应也具有一种特别简单的形式，这样就提供了另一种非常方便的线性时不变系统表示法，以及另一种线性时不变系统的分析方法，从而对系统的性质求得更为深入的了解。

这一章集中讨论连续时间和离散时间周期信号的傅里叶级数表示，到第4章和第5章再把这种分析推广到非周期的有限能量信号的傅里叶变换表示中。这两者合在一起就为分析、设计和理解信号与线性时不变系统提供了一种最有力和最重要的方法。这一章及后面的各章还把相当大的注意力放在研究傅里叶方法的应用上。

这一章及后面的各章还把相当大的注意力放在研究傅里叶方法的应用上。

为了对下面各章节要详细讨论的一些概念和问题有较深入的理解，下一节先对傅里叶分析方法进行简短的历史回顾。

3.1 历史回顾

傅里叶分析方法的建立有过一段漫长的历史，涉及到很多人的工作和许多不同物理现象的研究①。利用“三角函数和”(即，成谐波关系的正弦和余弦函数或周期复指数函数的和)的概念来描述周期性过程至少可以追溯到古巴比伦人时代，当时他们利用这一想法来预测天体运动②。这一问题的近代历史始于1748年欧拉对振动弦的研究工作。图3.1画出了弦振动的前几个标准振荡模式。

图3.1画出了弦振动的前几个标准振荡模式。如果用f(t，x)来表示弦在时间t和沿着弦的某一横向距离x处的垂直偏离，则对任意固定时刻t来说，所有这些振荡模式均为x的正弦函数，并成谐波关系。欧拉得出的结论是：如果在某一时刻振动弦的形状是这些标准振荡模的线性组合，那么在其后任何时刻，振动弦的形状也都是这些振荡模的线性组合。另外欧拉还证明了：在该线性组合中，其后面时间的加权系数可以直接从前面时间的加权系数中导得。与此同时，欧拉还完成了相同的计算形式，这一点将在下一节导出有关三角函数和的一个性质中看到，这些性质使三角函数和的概念在线性时不变系统分析中变得十分有用。

具体而言，如果一个线性时不变系统的输入可以表示为周期复指数或正弦信号的线性组合，则输出也一定能表示成这种形式；并且输出线性组合中的加权系数直接与输入中对应的系数有关。

① 本文提到的有关历史材料取自以下文献：I. Grattan-Guiness 所著 Joseph Fourier,1768 - 1830(Cambridge，MA:TheMITPress, 1972) ;G. F. Simmons 所著 Differential Equations: With Applications and Historical Notes (New York: McGraw-HillBook Company, 1972) ;C. Lanczos 所著 Discourse on Fourier Series( London: Oliver and Boyd, 1966); R. E. Edwards 所著Fourier Series :A Modern Introduction(New York:Springer-Verlag, 2nd ed., 1970) ; A. D. Aleksandrov, A. N. Kolmogorov 和M. A. Lavrent'ev 所著 Mathematics: Its Content,Methods， and Meaning(S. H. Gould 译第二卷，K.

A. Lavrent'ev 所著 Mathematics: Its Content,Methods， and Meaning(S. H. Gould 译第二卷，K. Hirsch 译第三卷)(Cambridge，MA：TheMIT Press，1969)。在上述文献中，Grattan-Guiness的书中提供了有关傅里叶生平和贡献的最为全面的论述。在本章的另外几个地方引用了以上其余几种文献的材料。

② H. Dym 和 H. P. McKean 所著 Fourier Series and Integrals (New York: Academic Press，1972)。该书及上面提到的Simmons的书也包括了关于振动弦问题的讨论及其在傅里叶分析发展过程中所起的作用。

---

## 第 133 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.2 傅里叶
Context: 除了在数学方面的研究外，傅里叶还有一段活跃的政治生涯。 第3章 周期信号的傅里叶级数表示

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.1 振动弦的标准振荡模(实线是在某一瞬时t，每一个振荡模的波形)
Context: 显然，除非很多有用信号都能用复指数的线性组合来表示，否则上面所讨论的性质就不会特别有用。在18世纪中期，这一点曾是激烈争论的主题。1753年，伯努利(D.Bernoulli)曾经声称：一根弦的实际运动都可以用标准振荡模的线性组合来表示。

Bernoulli)曾经声称：一根弦的实际运动都可以用标准振荡模的线性组合来表示。但是，他并没有继续从数学上深入探求，并且当时他的想法也并未被广泛接受。事实上，欧拉本人后来也抛弃了三角级数的想法，并且在1759年拉格朗日(J. L. Lagrange)也曾强烈批评使用三角级数来研究振动弦运动的主张。他反对的论据是基于他自己的信念，即不可能用三角级数来表示一个具有间断点的函数。

他反对的论据是基于他自己的信念，即不可能用三角级数来表示一个具有间断点的函数。因为振动弦的波形是由拨动弦而引起的(即把弦绷紧再松开)，所以拉格朗日认为三角级数的应用范围非常有限。

图3.1 振动弦的标准振荡模(实线是在某一瞬时t，每一个振荡模的波形)

显然，除非很多有用信号都能用复指数的线性组合来表示，否则上面所讨论的性质就不会特别有用。在18世纪中期，这一点曾是激烈争论的主题。1753年，伯努利(D.Bernoulli)曾经声称：一根弦的实际运动都可以用标准振荡模的线性组合来表示。但是，他并没有继续从数学上深入探求，并且当时他的想法也并未被广泛接受。事实上，欧拉本人后来也抛弃了三角级数的想法，并且在1759年拉格朗日(J. L. Lagrange)也曾强烈批评使用三角级数来研究振动弦运动的主张。他反对的论据是基于他自己的信念，即不可能用三角级数来表示一个具有间断点的函数。

他反对的论据是基于他自己的信念，即不可能用三角级数来表示一个具有间断点的函数。因为振动弦的波形是由拨动弦而引起的(即把弦绷紧再松开)，所以拉格朗日认为三角级数的应用范围非常有限。

正是在这种多少有些敌意和怀疑的处境下，傅里叶(Jean Bap-tiste Joseph Fourier，见图 3.2)约于半个世纪后提出了他自己的想法。傅里叶于1768年3月21日生于法国奥克斯雷，到他加入这场有关三角级数论战的时候，他已有了相当的阅历。他当时进行研究所处的境遇使他的很多贡献(特别是以他的名字命名的级数和变换)更是令人难忘。

他的重大发现虽然在他自己的有生之年没有得到完全的承认，但却对数学这门学科的发展产生了深刻的影响，并在极为广泛的科学和工程领域内一直具有并仍然继续具有很大的价值。

除了在数学方面的研究外，傅里叶还有一段活跃的政治生涯。

图3.2 傅里叶

---

## 第 134 页

事实上，就在法国大革命后的那些年里，他的一些活动几乎导致他的垮台。他曾经两次差一点走上了断头台。其后，傅里叶又成为波拿巴(NapoleonBonaparte)的伙伴而跟随着他远征埃及(在此期间，傅里叶搜集了后来作为他的“埃及学”论文基础的有关资料)。1802年他被波拿巴任命为法国某一地区的行政长官，就在任职行政长官的期间，傅里叶构思了关于三角级数的想法。

热的传播和扩散现象是导致傅里叶研究成果的实际物理背景。在当时数学物理学领域中大多数前人的研究已经涉及理论力学和天体力学的背景下，这一问题本身就是十分有意义的一步。

到了1807年，傅里叶已经完成了一项研究，他发现在表示一个物体的温度分布时，成谐波关系的正弦函数级数是非常有用的。另外，他还断言：“任何”周期信号都可以用这样的级数来表示。虽然在这一问题上他的论述很有意义，但隐藏在这一问题后面的很多基本概念已经被其他科学家们所发现；同时，傅里叶的数学证明也不是很完善。后来于1829年，狄里赫利(P.L.Dirichlet)给出了若干精确的条件，在这些条件下，一个周期信号才可以用一个傅里叶级数表示①。因此，傅里叶实际上并没有对傅里叶级数的数学理论做出什么贡献。然而，他确实洞察出这个级数表示法的潜在威力，并且在很大程度上正是由于他的工作和断言，才大大激励和推动了傅里叶级数问题的深入研究。

另外，傅里叶在这一问题上的研究成果比他的任何先驱者都大大前进了一步，这指的是他还得出了关于非周期信号的表示不是成谐波关系的正弦信号的加权和，而是不全成谐波关系的正弦信号的加权积分。这就是第4章和第5章所关注的从傅里叶级数到傅里叶积分(或变换)的推广。和傅里叶级数一样，傅里叶变换仍然是分析线性时不变系统的最强有力的工具之一。

当时指定了4位著名的数学家和科学家来评审1807年傅里叶的论文，其中3位，即拉克劳克斯(S. F.Lacroix)、孟济(G. Monge)和拉普拉斯(P.S. Laplace)，赞成发表傅里叶的论文，而第4位拉格朗日仍然顽固地坚持他于50年前就已经提出过的关于拒绝接受三角级数的论点。

由于拉格朗日的强烈反对，傅里叶的论文从未公开发表过。为了使他的研究成果能让法兰西研究院接受并发表，在经过了几次其他的尝试以后，傅里叶才把他的成果以另一种方式出现在“热的分析理论”这本书中②。这本书出版于1822年，也即比他最初想在法兰西研究院宣读自己的研究成果晚15年！

直到傅里叶的晚年，他才得到了某种应有的承认！但是，对他来说最有意义的称赞是他的研究成果已经在数学、科学和工程等如此众多的领域内产生的巨大影响。傅里叶级数和积分的分析在很多数学问题中都留下了足迹，积分理论、点集拓扑和特征函数展开等仅是这方面的几个例子③。

再者，除了最初在振动问题和传热问题中的研究外，在科学和工程领域中有大量的其他问题，正弦信号(以及由此得出的傅里叶级数和变换)在其中起着很重要的作用。例如，在描述行星运动和反映地球气候的周期性变化中，很自然地会出现正弦信号；交流电源产生的正弦电压和电流；以及我们将要看到的，傅里叶分析方法能够用来分析线性时不变系统的响应，比如一个电路对正弦输入的响应等。同时，如图3.3所示，海浪也是由不同波长的正弦波的线性组合所组成的;无线电台和电视台发射的信号都是正弦的；以及依据傅里叶分析可以给出任何文本的快速阅读，等等。总之，正弦信号和傅里叶分析方法的应用范围远远超出以上所列举的这几个例子。

① S. D.

① S. D. 泊松(S. D. Poisson)和 A. L. 柯西(A. L. Gauchy)早在1829 年以前就得出了关于傅里叶级数的收敛条件，但是狄里赫利对前人的结果进行了很有意义的推广。因此，通常都认为狄里赫利是第一个以严密的方式给出傅里叶级数收敛条件的人。

② 参见 J. B. J. Fourier 所著 The Analytical Theory of Heat( A. Freeman 译)(New York: Dover, 1955)。

③ 关于傅里叶的工作在数学方面的更多影响，可参阅 W. A. Coppel 的文章 J. B. Fourier—On the occasion of His Two Hun-dredth Birthday,发表于 American Mathematical Monthly, 76(1969), 468-83。

---

## 第 135 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.3 遭遇到三种波列叠加袭击的船只。这三种波各有不同的波长，当这些波处于互相增强的情况时，可以形成一个很大的波浪。

这三种波各有不同的波长，当这些波处于互相增强的情况时，可以形成一个很大的波浪。在更为严峻的海浪下，可以形成由图中虚线指出的一个巨大的波浪。这种情况是否出现决定于这些分量的相对相位
Context: ③ 关于傅里叶的工作在数学方面的更多影响，可参阅 W. A. Coppel 的文章 J. B.

A. Coppel 的文章 J. B. Fourier—On the occasion of His Two Hun-dredth Birthday,发表于 American Mathematical Monthly, 76(1969), 468-83。 前一自然段中提及的许多应用，以及傅里叶和他的同伴们在数学物理学方面的最初研究，都是集中在连续时间内的现象。

与此同时，离散时间信号与系统的傅里叶分析方法，却有着它们自己不同的历史根基，并且也有众多的应用领域。尤其是，离散时间概念和方法是数值分析这门学科的基础。

尤其是，离散时间概念和方法是数值分析这门学科的基础。用于处理离散点集以产生数值近似的有关内插、积分和微分等方面的公式，远在17世纪的牛顿时代就被研究过。

另外，在已知一组天体观察数据序列下，预测某一天体运动的问题在18世纪和19世纪曾吸引着包括高斯(Gauss)在内的许多著名科学家和数学家从事调和时间序列的研究，从而为大量的初始工作能在离散时间信号与系统下完成提供了第二个舞台。

图3.3 遭遇到三种波列叠加袭击的船只。这三种波各有不同的波长，当这些波处于互相增强的情况时，可以形成一个很大的波浪。在更为严峻的海浪下，可以形成由图中虚线指出的一个巨大的波浪。这种情况是否出现决定于这些分量的相对相位

前一自然段中提及的许多应用，以及傅里叶和他的同伴们在数学物理学方面的最初研究，都是集中在连续时间内的现象。与此同时，离散时间信号与系统的傅里叶分析方法，却有着它们自己不同的历史根基，并且也有众多的应用领域。尤其是，离散时间概念和方法是数值分析这门学科的基础。

尤其是，离散时间概念和方法是数值分析这门学科的基础。用于处理离散点集以产生数值近似的有关内插、积分和微分等方面的公式，远在17世纪的牛顿时代就被研究过。另外，在已知一组天体观察数据序列下，预测某一天体运动的问题在18世纪和19世纪曾吸引着包括高斯(Gauss)在内的许多著名科学家和数学家从事调和时间序列的研究，从而为大量的初始工作能在离散时间信号与系统下完成提供了第二个舞台。

在20世纪60年代中期，一种称为快速傅里叶变换(FFT)的算法被引入。这一算法在1965年被库利(Cooley)和图基(Tukey)独立地发现，其实它也有相当长的历史。事实上，这一算法在高斯的手稿中已能找到①。

事实上，这一算法在高斯的手稿中已能找到①。之所以它成为重要的近代发现，是由于快速傅里叶变换被证明非常适合于高效的数字实现，并且它将计算变换所需的时间减少了几个数量级。有了这一算法，在利用离散时间傅里叶级数和变换时的许多有兴趣而过去认为不切实际的想法突然变得实际起来，并且使离散时间信号与系统分析技术的发展加速向前迈进。

由这样一个很长历史的发展所涌现出的，对于连续时间和离散时间信号与系统分析来说，是一个强有力而严谨的分析体系，并有着极为广泛的现有和潜在的应用范围。这一章和后续几章将建立这个体系中的一些基本方法，并研究其中某些重要的内涵。

3.2 线性时不变系统对复指数信号的响应

正如在3.

3.2 线性时不变系统对复指数信号的响应

正如在3.0节已经指出的，在研究线性时不变系统时，将信号表示成基本信号的线性组合是很有利的，但这些基本信号应该具有以下两个性质：

1.

由这些基本信号能够构成相当广泛的一类有用信号；

2.线性时不变系统对每一个基本信号的响应应该十分简单，以使系统对任意输入信号的响应有一个很方便的表示式。

傅里叶分析的很多重要价值都来自于这一点，即连续和离散时间复指数信号集都具有上述两个性质，即连续时间的e和离散时间的z”信号，其中s和z都是复数。在本章的后续各节和下面两章将详细研究第一个性质。这一节集中在第二个性质上，并且以此说明在线性时不变系统分析中应用傅里叶级数和傅里叶变换的缘由。

在研究线性时不变系统时，复指数信号的重要性在于这样一个事实，即一个线性时不变系统

① M. T. Heideman, D. H. Johnson 和 C. S. Burrus 的文章 Gauss and the History of the Fast Fourier Transform, 发表于 TheIEEE ASSP Magazine I(1984), 14-21 页。

---

## 第 136 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = z ^ { n }\tag{3.7}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { i \not \subseteq \underline { { \zeta } } \underline { { \phi } } _ { \mathcal { X } } ^ { + } \mathbb { H } \cdot \underline { { \uparrow } } | \widetilde { \mathbb { H } } \underline { { \uparrow } } \qquad \mathrm { e } ^ { s t } \longrightarrow H ( s ) \mathrm { e } ^ { s t } } \end{array}\tag{3.1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( z ) = \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k }\tag{3.10}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \mathrm { e } ^ { s t } \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.4}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = H ( z ) z ^ { n }\tag{3.9}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle y [ n ] = \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ] } } \\
 { { \displaystyle \ = \ \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { n - k } = z ^ { n } \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k } } } \end{array}\tag{3.8}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle y ( t ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau } } \\
 { { \displaystyle \qquad = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { s ( t - \tau ) } \mathrm { d } \tau } } \end{array}\tag{3.3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \begin{array} { c c } { \overrightarrow { \vert \mathbf { Z } \vert } \stackrel { \mathrm { 4 4 } } { \mathrm { H } } ( \mathsf { H } \cdot \mathsf { J } | \overrightarrow { \vert \mathbf { H } } ] : } & { \qquad z ^ { n } \longrightarrow H ( z ) z ^ { n } } \end{array} } \end{array}\tag{3.2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = H ( s ) \mathbf { e } ^ { s t }\tag{3.5}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.6}
$$

对复指数信号的响应也是同样一个复指数信号，不同的只是在幅度上的变化；也就是说：

$$
\begin{array} { r } { i \not \subseteq \underline { { \zeta } } \underline { { \phi } } _ { \mathcal { X } } ^ { + } \mathbb { H } \cdot \underline { { \uparrow } } | \widetilde { \mathbb { H } } \underline { { \uparrow } } \qquad \mathrm { e } ^ { s t } \longrightarrow H ( s ) \mathrm { e } ^ { s t } } \end{array}\tag{3.1}
$$

$$
\begin{array} { r } { \begin{array} { c c } { \overrightarrow { \vert \mathbf { Z } \vert } \stackrel { \mathrm { 4 4 } } { \mathrm { H } } ( \mathsf { H } \cdot \mathsf { J } | \overrightarrow { \vert \mathbf { H } } ] : } & { \qquad z ^ { n } \longrightarrow H ( z ) z ^ { n } } \end{array} } \end{array}\tag{3.2}
$$

其中 $H ( s )$ 或 $H ( z )$ 是一个复振幅因子，一般来说是复变量s或z的函数。

2}
$$

其中 $H ( s )$ 或 $H ( z )$ 是一个复振幅因子，一般来说是复变量s或z的函数。一个信号，若系统对该信号的输出响应仅是一个常数(可能是复数)乘以输入，则称该信号为系统的特征函数(eigenfunc-tion)，而幅度因子称为系统的特征值(eigenvalue)。

为了证明复指数确实是线性时不变系统的特征函数，现考虑一个单位冲激响应为 $h \left( t \right)$ 的连续时间线性时不变系统。

对任意输入 ${ \pmb x } ( t )$ ，可由卷积积分来确定输出，因此若 $x ( t ) = \mathbf { e } ^ { s t }$ ，则有

$$
\begin{array} { l } { { \displaystyle y ( t ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau } } \\
 { { \displaystyle \qquad = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { s ( t - \tau ) } \mathrm { d } \tau } } \end{array}\tag{3.3}
$$

$\mathbf { e } ^ { s ( t - \tau ) }$ 可写为 $\mathbf { e } ^ { s t } \mathbf { e } ^ { - s \tau }$ ，而 $\boldsymbol { \mathsf { e } } ^ { s t }$ 可以从积分号内移出来。这样式(3.3)变成

$$
y ( t ) = \mathrm { e } ^ { s t } \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.

4}
$$

假定式(3.4)右边的积分收敛，于是系统对 $\mathbf { e } ^ { s t }$ 的响应就为

$$
y ( t ) = H ( s ) \mathbf { e } ^ { s t }\tag{3.5}
$$

其中 $H ( s )$ 是一个复常数，其值决定于s，并且它与系统单位冲激响应的关系为

$$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.6}
$$

从而证明了复指数是线性时不变系统的特征函数；对某一给定的s值，常数H(s)就是与特征函数$\mathbf { e } ^ { s t }$ 有关的特征值。

可以用完全并行的方式证明，复指数序列也是离散时间线性时不变系统的特征函数；这就是说，单位脉冲响应为 $\pmb { h } [ \pmb { n } ]$ 的线性时不变系统，其输入序列为

$$
x [ n ] = z ^ { n }\tag{3.

7}
$$

其中z为某一复数。由卷积和可以确定系统的输出为

$$
\begin{array} { l } { { \displaystyle y [ n ] = \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ] } } \\
 { { \displaystyle \ = \ \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { n - k } = z ^ { n } \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k } } } \end{array}\tag{3.8}
$$

假定式(3.8)右边的求和收敛，可见若输入 ${ \pmb x } [ { \pmb n } ]$ 是如式(3.7)给出的复指数，那么输出就是同一复指数乘以一个常数。该常数决定于z的值，即

$$
y [ n ] = H ( z ) z ^ { n }\tag{3.9}
$$

其中，

$$
H ( z ) = \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k }\tag{3.

9}
$$

其中，

$$
H ( z ) = \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k }\tag{3.10}
$$

结果和连续时间情况一样，复指数是离散时间线性时不变系统的特征函数；对于某一给定的z值，常数H(z)就是与特征函数 $z ^ { n }$ 有关的特征值。

对于线性时不变系统分析来说，把一个更为一般的信号借助于特征函数来分解的有效性，可用一个例子来说明。令 ${ \boldsymbol { \mathscr { x } } } ( t )$ 为三个复指数信号的线性组合，即

---

## 第 137 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { a _ { 1 } \mathrm { e } ^ { s _ { 1 } t } \longrightarrow a _ { 1 } H ( s _ { 1 } ) \mathrm { e } ^ { s _ { 1 } t } } \\
 { a _ { 2 } \mathrm { e } ^ { s _ { 2 } t } \longrightarrow a _ { 2 } H ( s _ { 2 } ) \mathrm { e } ^ { s _ { 2 } t } } \\
 { a _ { 3 } \mathrm { e } ^ { s _ { 3 } t } \longrightarrow a _ { 3 } H ( s _ { 3 } ) \mathrm { e } ^ { s _ { 3 } t } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k } a _ { k } H ( z _ { k } ) z _ { k } ^ { n }\tag{3.16}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 1 } \mathrm { e } ^ { s _ { 1 } t } + a _ { 2 } \mathrm { e } ^ { s _ { 2 } t } + a _ { 3 } \mathrm { e } ^ { s _ { 3 } t }\tag{3.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t - 3 )\tag{3.17}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \mathrm { e } ^ { \mathsf { j } 2 ( t - 3 ) } = \mathrm { e } ^ { - \mathsf { j } 6 } \mathrm { e } ^ { \mathsf { j } 2 t }\tag{3.18}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k } a _ { k } z _ { k } ^ { n }\tag{3.15}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boldsymbol { x } ( t ) = \sum _ { k } a _ { k } \mathrm { e } ^ { s _ { k } t }\tag{3.13}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sum _ { k } a _ { k } H ( s _ { k } ) \mathrm { e } ^ { s _ { k } t }\tag{3.14}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = a _ { 1 } H ( s _ { 1 } ) \mathrm { e } ^ { s _ { 1 } t } + a _ { 2 } H ( s _ { 2 } ) \mathrm { e } ^ { s _ { 2 } t } + a _ { 3 } H ( s _ { 3 } ) \mathrm { e } ^ { s _ { 3 } t }\tag{3.12}
$$

$$
x ( t ) = a _ { 1 } \mathrm { e } ^ { s _ { 1 } t } + a _ { 2 } \mathrm { e } ^ { s _ { 2 } t } + a _ { 3 } \mathrm { e } ^ { s _ { 3 } t }\tag{3.11}
$$

根据特征函数的性质，系统对其中每一个分量的响应分别是

$$
\begin{array} { r } { a _ { 1 } \mathrm { e } ^ { s _ { 1 } t } \longrightarrow a _ { 1 } H ( s _ { 1 } ) \mathrm { e } ^ { s _ { 1 } t } } \\
 { a _ { 2 } \mathrm { e } ^ { s _ { 2 } t } \longrightarrow a _ { 2 } H ( s _ { 2 } ) \mathrm { e } ^ { s _ { 2 } t } } \\
 { a _ { 3 } \mathrm { e } ^ { s _ { 3 } t } \longrightarrow a _ { 3 } H ( s _ { 3 } ) \mathrm { e } ^ { s _ { 3 } t } } \end{array}
$$

再根据叠加性质，和的响应就是响应的和，因而

$$
y ( t ) = a _ { 1 } H ( s _ { 1 } )

( t ) = a _ { 1 } H ( s _ { 1 } ) \mathrm { e } ^ { s _ { 1 } t } + a _ { 2 } H ( s _ { 2 } ) \mathrm { e } ^ { s _ { 2 } t } + a _ { 3 } H ( s _ { 3 } ) \mathrm { e } ^ { s _ { 3 } t }\tag{3.12}
$$

更一般地说，在连续时间情况下，式(3.5)与叠加性质结合在一起就意味着:将信号表示成复指数的线性组合，就会导致一个线性时不变系统响应的方便表达式。具体而言，若一个连续时间线性时不变系统的输入表示成复指数的线性组合，即

$$
\boldsymbol { x } ( t ) = \sum _ { k } a _ { k } \mathrm { e } ^ { s _ { k } t }\tag{3.13}
$$

那么输出就一定是

$$
y ( t ) = \sum _ { k } a _ { k } H ( s _ { k } ) \mathrm { e } ^ { s _ { k } t }\tag{3.

14}
$$

对于离散时间情况，完全类似地，若一个离散时间线性时不变系统的输入表示成复指数的线性组合，即

$$
x [ n ] = \sum _ { k } a _ { k } z _ { k } ^ { n }\tag{3.15}
$$

那么输出就一定是

$$
y [ n ] = \sum _ { k } a _ { k } H ( z _ { k } ) z _ { k } ^ { n }\tag{3.16}
$$

换句话说，对于连续时间和离散时间来说，如果一个线性时不变系统的输入能够表示成复指数的线性组合，那么系统的输出也能够表示成相同复指数信号的线性组合；并且在输出表示式中的每一个系数可以用输入中相应的系数 ${ \pmb a } _ { k }$ 分别与特征函数 $\mathbf { e } ^ { s _ { k } t }$ 或 $z _ { k } ^ { n }$ 有关的系统特征值 $H ( s _ { k } )$ 或$H ( z _ { k } )$ 相乘来求得。

欧拉在振动弦问题的研究中发现的正是这一事实，高斯及其他学者在时间序列分析中所用的也是这一点。这就促使傅里叶及其后的其他人考虑这样一个问题：究竟有多大范围的信号可以用复指数的线性组合来表示?！在下面几节中将对周期信号来研究这个问题，次序是先连续后离散。到第4章和第5章再把这些表示式推广到非周期信号中去。一般来说，在式(3.1)到式(3.16)中的s和z都可以是任意复数，但傅里叶分析仅限于这些变量的特殊形式。在连续时间情况下仅涉及s的纯虚部值，即 ${ s = \mathrm { j } \omega }$ ，因此仅考虑 $\mathbf { e } ^ { \mathrm { j } \omega t }$ 形式的复指数。

类似地，在离散时间情况下仅限于单位振幅的z值，即 $z = \mathbf { e } ^ { \mathrm { i } \omega }$ ，因此仅考虑 $\mathbf { e } ^ { \mathrm { i } \omega n }$ 形式的复指数。

例3.1 作为式(3.5)和式(3.6)的一个解释，考虑输入 ${ \pmb x } ( t )$ 和输出 $\boldsymbol { y } ( t )$ 的时延为3的线性时不变系统，即

$$
y ( t ) = x ( t - 3 )\tag{3.17}
$$

若该系统的输入是复指数信号 $x ( t ) = \mathrm { e } ^ { \mathrm { j } 2 t }$ ，那么由式(3.17)有

$$
y ( t ) = \mathrm { e } ^ { \mathsf { j } 2 ( t - 3 ) } = \mathrm { e } ^ { - \mathsf { j } 6 } \mathrm { e } ^ { \mathsf { j } 2 t }\tag{3.18}
$$

正如我们能想到的，式(3.18)具有与式(3.

18}
$$

正如我们能想到的，式(3.18)具有与式(3.5)相同的形式，因为 $\mathbf { e } ^ { \mathrm { i } 2 t }$ 是一个特征函数，有关的特征值是 $H ( \mathrm { j } 2 ) = \mathbf { e } ^ { - \mathrm { j } 6 }$ 。对这个例子可以直接来验证式(3.6)。根据式(3.17)，该系统的单位冲激响应是 $h ( t ) = \delta ( t - 3 )$ ，将其代入式(3.6)后可得

---

## 第 138 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = x ( t + T ) , x \forall \Sigma ^ { } \forall \Sigma ^ { } \forall H ^ { } \forall t\tag{3.21}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \cos \omega _ { 0 } t\tag{3.22}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t }\tag{3.25}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { y ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 4 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 4 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 7 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 7 ( t - 3 ) } } } \\
 { { \mathrm { ~ } = \cos ( 4 ( t - 3 ) ) + \cos ( 7 ( t - 3 ) ) } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \int _ { - \infty } ^ { + \infty } \delta ( \tau - 3 ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau = \mathrm { e } ^ { - 3 s }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { k } ( t ) = \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t } , \quad k = 0 , \pm 1 , \pm 2 , \cdots\tag{3.24}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \cos ( 4 ( t - 3 ) ) + \cos ( 7 ( t - 3 ) )\tag{3.19}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \tt e } ^ { \mathrm { j } \omega _ { 0 } t }\tag{3.23}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { y ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 1 2 } \mathrm { e } ^ { \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 1 2 } \mathrm { e } ^ { - \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 2 1 } \mathrm { e } ^ { \mathrm { j } 7 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 2 1 } \mathrm { e } ^ { - \mathrm { j } 7 t } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 7 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 7 t } } \end{array}\tag{3.20}
$$

$$
H ( s ) = \int _ { - \infty } ^ { + \infty } \delta ( \tau - 3 ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau = \mathrm { e } ^ { - 3 s }
$$

所以 $H ( \mathrm { j } 2 ) = \mathbf { e } ^ { - \mathbf { j } 6 }$ 0

以输入信号为 $x ( t ) = \cos ( 4 t ) + \cos ( 7 t )$ 作为第二个例子，用以说明式(3.11)和式(3.12)。根据式(3.17)， $y ( t )$ 当然就为

$$
y ( t ) = \cos ( 4 ( t - 3 ) ) + \cos ( 7 ( t - 3 ) )\tag{3.19}
$$

为了说明这也就是式(3.

19}
$$

为了说明这也就是式(3.12)的结果，可以先用欧拉关系将x(t)展开为

$$
\begin{array} { r } { x ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 7 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 7 t } } \end{array}\tag{3.20}
$$

根据式(3.11)和式(3.12)，有

$$
\begin{array} { r } { y ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 1 2 } \mathrm { e } ^ { \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 1 2 } \mathrm { e } ^ { - \mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 2 1 } \mathrm { e } ^ { \mathrm { j }

\mathrm { j } 4 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 2 1 } \mathrm { e } ^ { \mathrm { j } 7 t } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 2 1 } \mathrm { e } ^ { - \mathrm { j } 7 t } } \end{array}
$$

或者

$$
\begin{array} { l } { { y ( t ) = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 4 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 4 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 7 ( t - 3 ) } + \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } 7 ( t - 3 ) } } } \\
 { { \mathrm { ~ } = \cos ( 4 ( t - 3 ) ) + \cos ( 7 ( t - 3 ) ) } } \end{array}
$$

对于这个简单例子来说， $x ( t )$ 中的每一个周期指数分量 $( \hbar \sigma \frac { 1 } {

) ) } } \end{array}
$$

对于这个简单例子来说， $x ( t )$ 中的每一个周期指数分量 $( \hbar \sigma \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } 4 t } )$ 乘以相应的特征值 $\left( { \dot { \bf x } } \right) \Pi ( { \bf j } 4 ) =$ $\mathbf { e } ^ { - \mathrm { j } \mathrm { i } 2 } )$ ，引起了该输入分量的时延为 $3 _ { \circ }$ 很显然，在这种情况下，凭直观观察就可以用式(3.19)来确定 $y ( t )$ ，而无须使用式(3.11)和式(3.12)。然而，下文中将会看到，寄寓在式(3.11)和式(3.12)中的一般特性不仅可以用来计算更复杂的线性时不变系统响应，而且还提供了线性时不变系统分析和频域表示的基础。

3.3 连续时间周期信号的傅里叶级数表示

3.3.

3.3 连续时间周期信号的傅里叶级数表示

3.3.1 成谐波关系的复指数信号的线性组合

正如在第1章中所定义的，如果一个信号是周期的，那么对所有的t，存在某个正值的 $T ,$ 有

$$
x ( t ) = x ( t + T ) , x \forall \Sigma ^ { } \forall \Sigma ^ { } \forall H ^ { } \forall t\tag{3.21}
$$

${ \pmb x } ( t )$ 的基波周期就是满足式(3.21)的最小非零正值 $T _ { \ast }$ 而 ${ \omega _ { 0 } } = 2 \pi \mathrm { \Omega } T$ 称为基波频率。

在第1章中还介绍了两个基本周期信号，即正弦信号

$$
x ( t ) = \cos \omega _ { 0 } t\tag{3.22}
$$

和周期复指数信号

$$
x ( t ) = { \tt e } ^ { \mathrm { j } \omega _ { 0 } t }\tag{3.

22}
$$

和周期复指数信号

$$
x ( t ) = { \tt e } ^ { \mathrm { j } \omega _ { 0 } t }\tag{3.23}
$$

这两个信号都是周期的，而且其基波频率为 $\omega _ { 0 }$ ，基波周期 $T = 2 \pi \omega _ { 0 }$ 。与式(3.23)有关的成谐波关系(harmonically related)的复指数信号集就是

$$
\phi _ { k } ( t ) = \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t } , \quad k = 0 , \pm 1 , \pm 2 , \cdots\tag{3.24}
$$

这些信号中的每一个都有一个基波频率，它是 $\omega _ { 0 }$ 的倍数。因此每一个信号对周期T来说都是周期的(虽然，对 $| k | \geqslant 2$ 来说， $\phi _ { k } \left( t \right)$ 的基波周期是 $\pmb { T }$ 的约数)。

于是，一个由成谐波关系的复指数线性组合形成的信号

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t }\tag{3.25}
$$

对 $T$ 来说也是周期的。在式(3.25)中， $k = 0$ 这一项就是一个常数， $k = + 1$ 和 $k = - 1$ 这两项都有基波频率等于 $\omega _ { 0 }$ ，两者合在一起称为基波分量(fundamental component)或称为一次谐波分量(firstharmonic component)。k = +2 和 k = -2 这两项也是周期的，其周期是基波分量周期的 1/2(或者说频率是基波频率的两倍)，称为二次谐波分量(second harmonic component)。一般来说， $k = + N$ 和 k = -N的分量称为第 N次谐波分量。

---

## 第 139 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + { \frac { 1 } { 2 } } \cos 2 \pi t + \cos 4 \pi t + { \frac { 2 } { 3 } } \cos 6 \pi t\tag{3.28}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.4 例3.2中的x(t)作为成谐波关系的正弦信号的线性组合来构成的图解说明
Context: 图3.4中用图解的方法说明了x(t)是如何由这些谐波分量构成的。 第3章 周期信号的傅里叶级数表示

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - 3 } ^ { + 3 } a _ { k } \mathrm { e } ^ { \mathrm { j } k 2 \pi t }\tag{3.26}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + \frac { 1 } { 4 } ( \mathrm { e } ^ { \mathrm { j } 2 \pi t } + \mathrm { e } ^ { - \mathrm { j } 2 \pi t } ) + \frac { 1 } { 2 } ( \mathrm { e } ^ { \mathrm { j } 4 \pi t } + \mathrm { e } ^ { - \mathrm { j } 4 \pi t } ) + \frac { 1 } { 3 } ( \mathrm { e } ^ { \mathrm { j } 6 \pi t } + \mathrm { e } ^ { - \mathrm { j } 6 \pi t } )\tag{3.27}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = 1 , \qquad a _ { 1 } = a _ { - 1 } = \frac 1 4 , \qquad a _ { 2 } = a _ { - 2 } = \frac 1 2 , \qquad a _ { 3 } = a _ { - 3 } = \frac 1 3
$$

一个周期信号表示成式(3.25)的形式，就称为傅里叶级数(Fourier series)表示。在研究这一表示法的性质以前，先来看一个例子。

例3.2 有一个周期信号x(t)的基波频率为2π，写成式(3.25)的形式为

$$
x ( t ) = \sum _ { k = - 3 } ^ { + 3 } a _ { k } \mathrm { e } ^ { \mathrm { j } k 2 \pi t }\tag{3.26}
$$

其中，

$$
a _ { 0 } = 1 , \qquad a _ { 1 } = a _ { - 1 } = \frac 1 4 , \qquad a _ { 2 } = a _ { - 2 } = \frac 1 2 , \qquad a _ { 3 } = a _ { - 3 } = \frac 1 3
$$

将式(3.

\qquad a _ { 3 } = a _ { - 3 } = \frac 1 3
$$

将式(3.26)中具有同一基波频率的谐波分量合在一起，重新写成

$$
x ( t ) = 1 + \frac { 1 } { 4 } ( \mathrm { e } ^ { \mathrm { j } 2 \pi t } + \mathrm { e } ^ { - \mathrm { j } 2 \pi t } ) + \frac { 1 } { 2 } ( \mathrm { e } ^ { \mathrm { j } 4 \pi t } + \mathrm { e } ^ { - \mathrm { j } 4 \pi t } ) + \frac { 1 } { 3 } ( \mathrm { e } ^ { \mathrm { j } 6 \pi t } + \mathrm { e } ^ { - \mathrm { j } 6 \pi t } )\tag{3.27}
$$

再用欧拉关系，x(t)可写为

$$
x ( t ) = 1 + { \frac { 1 } { 2 } } \cos 2 \pi t + \cos 4 \pi t + { \frac { 2 } { 3 } } \cos 6 \pi t\tag{3.28}
$$

图3.

28}
$$

图3.4中用图解的方法说明了x(t)是如何由这些谐波分量构成的。

图3.4 例3.2中的x(t)作为成谐波关系的正弦信号的线性组合来构成的图解说明

---

## 第 140 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } [ B _ { k } \cos k \omega _ { 0 } t - C _ { k } \sin k \omega _ { 0 } t ]\tag{3.32}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { - k } ^ { * } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } [ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } + a _ { k } ^ { * } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = B _ { k } + \mathrm { j } C _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } [ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } + a _ { - k } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } 2 \mathcal { R } e \{ A _ { k } \mathrm { e } ^ { \mathrm { j } ( k \omega _ { 0 } t + \theta _ { k } ) } \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } 2 \mathcal { R } e \{ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \}\tag{3.30}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } ^ { * } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } ^ { * } = a _ { - k }\tag{3.29}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = A _ { k } { \mathrm { e } } ^ { \mathrm { j } \theta _ { k } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } A _ { k } \cos ( k \omega _ { 0 } t + \theta _ { k } )\tag{3.31}
$$

式(3.28)是实周期信号傅里叶级数的另一种表示形式的例子。具体而言，若 ${ \boldsymbol { \mathscr { x } } } ( t )$ 是一个实信号，而且能表示成式(3.25)的形式，那么因为 ${ \boldsymbol { x } } ^ { * } \left( t \right) = { \boldsymbol { x } } { \left( t \right) }$ ，所以就有

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } ^ { * } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t }
$$

在该求和式中，以-k代替k，则有

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { - k } ^ { * } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

将此式与式(3.25)进行比较，则要求 $a _ { k } = a _ { - k } ^ { * }$ ，或者

$$
a _ { k } ^ { * } = a _ { - k }\tag{3.29}
$$

注意，例3.

29}
$$

注意，例3.2就属于这种情况，在那里 $\pmb { a } _ { k }$ 还是实数，且有 $\pmb { a } _ { k } = \pmb { a } _ { - k \textnormal { \pmb { \alpha } } }$

为导出傅里叶级数的另一种形式，首先将式(3.25)的求和重新写成

$$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } [ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } + a _ { - k } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } ]
$$

由式(3.

29)，以 $\pmb { a } _ { k } ^ { * }$ 取代 $\pmb { a } _ { - \pmb { k } }$ ，上式变为

$$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } [ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } + a _ { k } ^ { * } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } ]
$$

因为在括号内的两项互为共轭，于是

$$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } 2 \mathcal { R } e \{ a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \}\tag{3.30}
$$

若将 ${ \pmb a } _ { k }$ 以极坐标形式给出为

$$
a _ { k } = A _ { k } { \mathrm { e } } ^ { \mathrm { j } \theta _ { k } }
$$

那么式(3.

30)就可写成

$$
x ( t ) = a _ { 0 } + \sum _ { k = 1 } ^ { \infty } 2 \mathcal { R } e \{ A _ { k } \mathrm { e } ^ { \mathrm { j } ( k \omega _ { 0 } t + \theta _ { k } ) } \}
$$

这就是

$$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } A _ { k } \cos ( k \omega _ { 0 } t + \theta _ { k } )\tag{3.31}
$$

式(3.31)就是在连续时间情况下，对实周期信号常常见到的傅里叶级数的表示式。若将 ${ \pmb { a } } _ { k }$ 以笛卡儿坐标形式表示，则可以得到另一种表示形式。令

$$
a _ { k } = B _ { k } + \mathrm { j } C _ { k }
$$

其中 $\boldsymbol { B } _ { k }$ 和 $C _ { k }$ 都是实数。于是式(3.

于是式(3.30)可改写为

$$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } [ B _ { k } \cos k \omega _ { 0 } t - C _ { k } \sin k \omega _ { 0 } t ]\tag{3.32}
$$

在例3.2中，由于 $\pmb { a } _ { k }$ 全都是实数，所以 $\pmb { a } _ { k } = \pmb { A } _ { k } = \pmb { B } _ { k }$ 。因此，式(3.31)和式(3.32)这两个表示式最后都变成如式(3.28)那样的形式。

由此可见，对实周期函数来说，按式(3.25)所给出的复指数形式的傅里叶级数，在数学上就等效为式(3.31)和式(3.32)这两种形式之一，即都是三角函数的表示式。尽管式(3.31)和式(3.32)这两种形式是最普遍采用的傅里叶级数表示式①，但是式(3.

尽管式(3.31)和式(3.32)这两种形式是最普遍采用的傅里叶级数表示式①，但是式(3.25)的复指数表示式对于我们要讨论的问题来说，却是特别方便的。所以今后将几乎毫无例外地采用这种傅里叶级数表示式。

---

## 第 141 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \left[ \int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t \right]\tag{3.34}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } \mathbf { e } ^ { { \mathbf { j } } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = { \left\{ \begin{array} { l l } { T , } & { k = n } \\
 { 0 , } & { k \neq n } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = \int _ { 0 } ^ { T } \cos ( k - n ) \omega _ { 0 } t \mathrm { d } t + \mathrm { ~ j ~ } \int _ { 0 } ^ { T } \sin ( k - n ) \omega _ { 0 } t \mathrm { d } t\tag{3.35}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = { \left\{ \begin{array} { l l } { T , } & { k = n } \\
 { 0 , } & { k \neq n } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { n } = { \frac { 1 } { T } } \int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t\tag{3.36}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t }\tag{3.33}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t = \int _ { 0 } ^ { T } \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { n } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t\tag{3.37}
$$

式(3.29)的关系是与傅里叶级数有关的诸多性质之一。这些性质无论在计算上，或是对本质问题的了解上都是非常有用的。3.5节将把大部分重要的性质集中在一起列出，其中几个性质的导出将在本章末习题中考虑。4.3节将在傅里叶变换这样一个更为广泛的范围内讨论它的大部分性质。

3.3.2 连续时间周期信号傅里叶级数表示的确定

假设一个给定的周期信号能表示成式(3.25)的级数形式，这就需要一种办法来确定这些系数 $a _ { k } ,$ 。将式(3.

25)的级数形式，这就需要一种办法来确定这些系数 $a _ { k } ,$ 。将式(3.25)两边各乘以 $\mathbf { e } ^ { - \mathrm { j } n \omega _ { \mathrm { 0 } } t }$ ，可得

$$
x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t }\tag{3.

33}
$$

将上式两边从0到 $\scriptstyle { T = 2 \pi \omega _ { 0 } }$ 对t积分，有

$$
\int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t = \int _ { 0 } ^ { T } \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t
$$

这里 $\pmb { T }$ 是 ${ \boldsymbol { x } } ( t )$ 的基波周期，以上就是在该周期内积分。

将上式右边的积分和求和次序交换后得

$$
\int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \left[ \int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t \right]\tag{3.34}
$$

式(3.34)右边括号内的积分是很容易的，为此利用欧拉关系可得

$$
\int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = \int _ { 0 } ^ { T } \cos ( k - n ) \omega _ { 0 } t \mathrm { d } t + \mathrm { ~ j ~ } \int _ { 0 } ^ { T } \sin ( k - n ) \omega _ { 0 } t \mathrm { d } t\tag{3.35}
$$

对于 $k \neq n ,

35}
$$

对于 $k \neq n , \cos ( k - n ) \omega _ { 0 } t$ 和 $\sin ( k - n ) \omega _ { 0 } t$ 都是周期函数，其基波周期为 $T / \left| k - n \right|$ 。现在做的积分是在T区间内进行的，而T又一定是它们的基波周期 $\left( \mathop { T } / | \ : k - n \ : | \ : \right)$ 的整倍数。由于积分可以看成被积函数在积分区间内所包括的面积，所以式(3.35)右边的两个积分对于 $k \neq n$ 来说，其值为0;而对 $k = n$ ，式(3.35)左边的被积函数是1，所以其积分值为 $\scriptstyle { { T _ { \circ } } }$ 综合上述得到

$$
\int _ { 0 } ^ { T } \mathrm { e } ^ { \mathrm { j } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = { \left\{ \begin{array} { l l } { T , } & { k = n } \\
 { 0 ,

} & { k = n } \\
 { 0 , } & { k \neq n } \end{array} \right. }
$$

这样式(3.34)的右边就化为 $T _ { \boldsymbol { a } _ { n } }$ 。因此有

$$
a _ { n } = { \frac { 1 } { T } } \int _ { 0 } ^ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t\tag{3.36}
$$

该式给出了确定系数的关系式。另外，在求式(3.35)时仅仅用到这一点，即积分是在一个T的间隔内进行，而该 $\boldsymbol { T }$ 又是 $\cos ( k - n ) \omega _ { 0 } t$ 和 $\sin \left( \boldsymbol { k } - \boldsymbol { n } \right) \omega _ { 0 } t$ 周期的整倍数。

因此，如果在任意 $_ { T }$ 的间隔求积分，结果一定是相同的；这就是说，若以 $\int _ { \tau }$ 表示在任何一个T间隔内的积分，则应该有

$$
\int _ { T } \mathbf { e } ^ { { \mathbf { j } } ( k - n ) \omega _ { 0 } t } \mathrm { d } t = { \left\{ \begin{array} { l l } { T , } & { k = n } \\
 { 0 , } & { k \neq n } \end{array} \right. }
$$

因此

$$
a _ { n } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } n \omega _ { 0 } t } \mathrm { d } t\tag{3.37}
$$

① 事实上，在傅里叶最初的工作中用的就是由式(3.32)给出的傅里叶级数的正弦-余弦形式。

---

## 第 142 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { \begin{array} { c } { { \begin{array} { r l } { x ( t ) = } & { { } \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \displaystyle \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t } } \end{array} } } \end{array} }\tag{3.38}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + \left( 1 + { \frac { 1 } { 2 \mathbf { j } } } \right) \operatorname { e } ^ { \mathrm { i } \omega _ { 0 } t } + \left( 1 - { \frac { 1 } { 2 \mathbf { j } } } \right) \operatorname { e } ^ { - \mathrm { j } \omega _ { 0 } t } + \left( { \frac { 1 } { 2 } } \mathbf { e } ^ { \mathrm { j } ( \pi / 4 ) } \right) \operatorname { e } ^ { \mathrm { j } 2 \omega _ { 0 } t } + \left( { \frac { 1 } { 2 } } \mathbf { e } ^ { - \mathrm { j } ( \pi / 4 ) } \right) \operatorname { e } ^ {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { a _ { 1 } = \displaystyle \frac { 1 } { 2 \mathrm { j } } , \qquad a _ { - 1 } = - \displaystyle \frac { 1 } { 2 \mathrm { j } } } } \\
 { { a _ { k } = 0 , \qquad k \neq + 1 \neq - 1 } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sin \omega _ { 0 } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = \frac { 1 } { T } \int _ { T } x ( t ) \mathrm { d } t\tag{3.40}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + \frac { 1 } { 2 \mathbf { j } } [ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } - \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t } ] + [ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } + \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t } ] + \frac { 1 } { 2 } [ \mathrm { e } ^ { \mathrm { j } ( 2 \omega _ { 0 } t + \pi / 4 ) } + \mathrm { e } ^ { - \mathrm { j } ( 2 \omega _ { 0 } t + \pi / 4 ) } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / T ) t } \mathrm { d } t\tag{3.39}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + \sin \omega _ { 0 } t + 2 \cos \omega _ { 0 } t + \cos \left( 2 \omega _ { 0 } t + \frac { \pi } { 4 } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sin \omega _ { 0 } t = { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } - { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t }
$$

上述过程可归纳如下：如果 $x ( t )$ 有一个傅里叶级数表示式，即 $x ( t )$ 能表示成一组成谐波关系的复指数信号的线性组合，如式(3.25)所示，那么傅里叶级数中的系数就由式(3.37)所确定。这一对关系式就定义为一个周期连续时间信号的傅里叶级数：

$$
\boxed { \begin{array} { c } { { \begin{array} { r l } { x ( t ) = } & { { } \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } = \displaystyle \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t } } \end{array} } } \end{array} }\tag{3.

38}
$$

$$
a _ { k } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / T ) t } \mathrm { d } t\tag{3.39}
$$

其中分别给出了用基波频率 $\omega _ { 0 }$ 和基波周期T表示的傅里叶级数的等效表示式。式(3.38)称为综合(synthesis)公式，而式(3.39)则称为分析(analysis)公式。系数{ $a _ { k } \mathrm  \large ~ \}$ 往往称为 ${ \boldsymbol { x } } ( t )$ 的傅里叶数级系数(Fourier series coefficients)或称为 $x ( t )$ 的频谱系数(spectral coefficients)①。这些复数系数是对信号x(t)中的每一个谐波分量大小的度量。系数 $a _ { 0 }$ 就是x(t)中的直流或常数分量，由式(3.

系数 $a _ { 0 }$ 就是x(t)中的直流或常数分量，由式(3.39)以k=0 代入可得

$$
a _ { 0 } = \frac { 1 } { T } \int _ { T } x ( t ) \mathrm { d } t\tag{3.40}
$$

这就是x(t)在一个周期内的平均值。

式(3.38)和式(3.39)在18世纪中叶对欧拉和拉格朗日来说都是熟悉的，然而他们两人都放弃了这条分析途径，而没有去研究这样一个问题：究竟有多大一类的周期信号可以表示成这种形式？在下一节讨论这个问题之前，先举几个例子来说明傅里叶级数的展开。

例3.3 考虑信号

$$
x ( t ) = \sin \omega _ { 0 } t
$$

其基波频率为 $\omega _ { 0 } \mathrm { { : } }$ 确定该信号x(t)的傅里叶级数系数的一个方法是利用式(3.

39)，但是在该例这样简单的情况下，只要将 $x ( t )$ 直接展开成复指数的线性组合，就能凭直观确定傅里叶级数的系数，即将 $\sin \omega _ { 0 } t$ 表示成

$$
\sin \omega _ { 0 } t = { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } - { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t }
$$

将上式与式(3.38)比较可得

$$
\begin{array} { l } { { a _ { 1 } = \displaystyle \frac { 1 } { 2 \mathrm { j } } , \qquad a _ { - 1 } = - \displaystyle \frac { 1 } { 2 \mathrm { j } } } } \\
 { { a _ { k } = 0 , \qquad k \neq + 1 \neq - 1 } } \end{array}
$$

例3.

\qquad k \neq + 1 \neq - 1 } } \end{array}
$$

例3.4 令

$$
x ( t ) = 1 + \sin \omega _ { 0 } t + 2 \cos \omega _ { 0 } t + \cos \left( 2 \omega _ { 0 } t + \frac { \pi } { 4 } \right)
$$

$x ( t )$ 的基波频率是 $\omega _ { 0 }$ 。和例3.3一样，将x(t)直接展开成复指数的形式，则有

$$
x ( t ) = 1 + \frac { 1 } { 2 \mathbf { j } } [ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } - \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t } ] + [ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } + \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } t } ] + \frac { 1 } { 2 } [ \mathrm { e } ^ { \mathrm { j } ( 2 \omega _ { 0 } t + \pi / 4 ) } + \mathrm { e } ^ { - \mathrm { j } ( 2 \omega _ { 0 } t + \pi / 4 ) }

\omega _ { 0 } t + \pi / 4 ) } + \mathrm { e } ^ { - \mathrm { j } ( 2 \omega _ { 0 } t + \pi / 4 ) } ]
$$

将相应项归并后可得

$$
x ( t ) = 1 + \left( 1 + { \frac { 1 } { 2 \mathbf { j } } } \right) \operatorname { e } ^ { \mathrm { i } \omega _ { 0 } t } + \left( 1 - { \frac { 1 } { 2 \mathbf { j } } } \right) \operatorname { e } ^ { - \mathrm { j } \omega _ { 0 } t } + \left( { \frac { 1 } { 2 } } \mathbf { e } ^ { \mathrm { j } ( \pi / 4 ) } \right) \operatorname { e } ^ { \mathrm { j } 2 \omega _ { 0 } t } + \left( { \frac { 1 } { 2 } } \mathbf { e } ^ { - \mathrm { j } ( \pi / 4 ) } \right) \operatorname { e } ^ { - \mathrm { j } 2 \omega _ { 0 } t }
$$

由此可得该例的傅里叶级数系数为

$$
a _ { 0 } =

} ^ { - \mathrm { j } 2 \omega _ { 0 } t }
$$

由此可得该例的傅里叶级数系数为

$$
a _ { 0 } = 1
$$

①“频谱系数”这一术语是从光的分解中借用来的，光通过分光镜分解出一组谱线，这组谱线就是光在不同频率下的各个基本分量，每一条谱线的强度就是在整个光的能量中，该谱线频率所占有的分量。

---

## 第 143 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 在图3.5上用条线图表示出 $\pmb { a } _ { k }$ 的幅度和相位。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { - 1 } = \left( 1 - { \frac { 1 } { 2 \mathrm { j } } } \right) = 1 + { \frac { 1 } { 2 } } \mathrm { j }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { T } \int _ { - T _ { 1 } } ^ { T _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t = - \left. \frac { 1 } { \mathrm { j } k \omega _ { 0 } T } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \right| _ { - T _ { \mathrm { b } } } ^ { T _ { 1 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 2 } = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } ( \pi / 4 ) } = \frac { \sqrt { 2 } } { 4 } ( 1 + \mathrm { j } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = \frac { 1 } { T } \int _ { - T _ { 1 } } ^ { T _ { 1 } } \mathrm { d } t = \frac { 2 T _ { 1 } } { T }\tag{3.42}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { 1 , \ } & { | t | < T _ { 1 } } \\
 { 0 , \ } & { T _ { 1 } < | t | < T / 2 } \end{array} \right.\tag{3.41}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.6 周期性方波
Context: 这个信号是在本书中经常遇到的。该信号的基波周期是T，基波频率就为 $\omega _ { 0 } = 2 \pi / T _ { c }$ 现在用式(3.39)来确定x(t)的傅里叶级数系数。由于x(t)对于t=0是对称的，因此在一个周期内积分取积分区间为 $- T / 2 \leqslant t < T / 2$ 最为方便。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { { \displaystyle a _ { - 2 } = \frac { 1 } { 2 } { \mathrm e } ^ { - { \mathrm j } ( \pi / 4 ) } = \frac { \sqrt { 2 } } { 4 } ( 1 - { \mathrm j } ) } } } \\
 { { { a _ { k } = 0 , \qquad \left| k \right| > 2 } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 } = \left( 1 + { \frac { 1 } { 2 \mathrm { j } } } \right) = 1 - { \frac { 1 } { 2 } } \mathrm { j }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.5 例3.4中信号的傅里叶系数的幅度和相位
Context: 例3.5 图3.6所示为一个周期性方波，在一个周期内定义如下：

[图像描述] part01_12ceebb7f9f5034ada70099e8d85788ba383322db25087b462dee7113ea4620c.jpg

离散谱线|x[k]|图，横轴k从-3到3，谱线集中在k=-2至2，k=0与1附近谱线最高。

$$
a _ { 1 } = \left( 1 + { \frac { 1 } { 2 \mathrm { j } } } \right) = 1 - { \frac { 1 } { 2 } } \mathrm { j }
$$

$$
a _ { - 1 } = \left( 1 - { \frac { 1 } { 2 \mathrm { j } } } \right) = 1 + { \frac { 1 } { 2 } } \mathrm { j }
$$

$$
a _ { 2 } = \frac { 1 } { 2 } \mathrm { e } ^ { \mathrm { j } ( \pi / 4 ) } = \frac { \sqrt { 2 } } { 4 } ( 1 + \mathrm { j } )
$$

$$
\begin{array} { l } { { { \displaystyle a _ { - 2 } = \frac { 1 } { 2 } { \mathrm e } ^ { - { \mathrm j } ( \pi / 4 ) } = \frac { \sqrt { 2 } } { 4 } ( 1 - { \mathrm j } ) } } } \\
 { { { a _ { k } = 0 , \qquad \left| k \right| > 2 } } } \end{array}
$$

在图3.5上用条线图表示出 $\pmb { a } _ { k }$ 的幅度和相位。



图3.

图3.5 例3.4中信号的傅里叶系数的幅度和相位

例3.5 图3.6所示为一个周期性方波，在一个周期内定义如下：

$$
x ( t ) = \left\{ \begin{array} { l l } { 1 , \ } & { | t | < T _ { 1 } } \\
 { 0 , \ } & { T _ { 1 } < | t | < T / 2 } \end{array} \right.\tag{3.41}
$$

这个信号是在本书中经常遇到的。该信号的基波周期是T，基波频率就为 $\omega _ { 0 } = 2 \pi / T _ { c }$

图 3.6 周期性方波

现在用式(3.39)来确定x(t)的傅里叶级数系数。由于x(t)对于t=0是对称的，因此在一个周期内积分取积分区间为 $- T / 2 \leqslant t < T / 2$ 最为方便。

首先，对 $k = 0$ 有

$$
a _ { 0 } = \frac { 1 } { T } \int _ { - T _ { 1 } } ^ { T _ { 1 } } \mathrm { d } t = \frac { 2 T _ { 1 } } { T }\tag{3.42}
$$

前面已经提到， $\scriptstyle a _ { 0 }$ 代表 $x ( t )$ 的平均值。在本例中它代表在一个周期内信号 $x ( t ) = 1$ 时所占的比例。对 $k \neq 0$ 有

$$
a _ { k } = \frac { 1 } { T } \int _ { - T _ { 1 } } ^ { T _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t = - \left. \frac { 1 } { \mathrm { j } k \omega _ { 0 } T } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \right| _ { - T _ { \mathrm { b } } } ^ { T _ { 1 } }
$$

或重写为下式：

---

## 第 144 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = \frac { 1 } { 2 }\tag{3.46}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } =  \frac { 2 } { k \omega _ { 0 } T } [ \frac { \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } T _ { \parallel } } - \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { \parallel } } } { 2 \mathrm { j } } ]\tag{3.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.7 在某一固定的 $T _ { 1 }$ 值和几个不同的T值时，周期性方波傅里叶级数系数$T _ { \mathbf { \lambda } } \mathbf { \boldsymbol { a } } _ { k }$ 的图。(a) $T = 4 T _ { 1 }$ ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { a _ { 1 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { a _ { 3 } ~ = ~ a _ { - 3 } ~ = ~ - { \displaystyle \frac { 1 } { 3 \pi } } } } \\
 { { { } } } \\
 { { { } } } \\
 { { a _ { 5 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { \vdots } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 2 \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \omega _ { 0 } T } = \frac { \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \pi } , \quad k \neq 0\tag{3.44}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { \sin ( \pi k / 2 ) } { k \pi } , \quad k \neq 0\tag{3.45}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 121 $$
a _ { k } =  \frac { 2 } { k \omega _ { 0 } T } [ \frac { \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } T _ { \parallel } } - \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { \parallel } } } { 2 \mathrm { j } } ]\tag{3.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { a _ { 1 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { a _ { 3 } ~ = ~ a _ { - 3 } ~ = ~ - { \displaystyle \frac { 1 } { 3 \pi } } } } \\
 { { { } } } \\
 { { { } } } \\
 { { a _ { 5 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { \vdots } } \end{array}
$$

[图像描述] part01_f9db8c4d795734a293657e63df36e78916a0510f09dad5542d260378391cbeb9.jpg

稀疏窄脉冲序列，0附近有几根密集竖杆，横轴n。

[图像描述] part01_fe61409ed5ad0c956f7742909c3bedd189f24eeeeb9ee0a87868b236debd437f.jpg

离散谱线，0附近有若干高低不等竖杆，横轴k。

(a) $T = 4 T _ { 1 }$ ;(b) $T = 8 T _ { \imath }$ ;(c) $T = 1 6 T _ { \mathrm { l } }$ 。这些系数都是包络$( \ 2 \sin \omega T _ { 1 } ) / \omega$ 的等间隔样本，样本间隔为 ${ 2 \pi } T T$ ，随T的增加而减小
Context: 122

$$
a _ { k } =  \frac { 2 } { k \omega _ { 0 } T } [ \frac { \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } T _ { \parallel } } - \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { \parallel } } } { 2 \mathrm { j } } ]\tag{3.43}
$$

上式括号内就是 $\sin { k \omega _ { 0 } T _ { 1 } }$ ，系数 $\pmb { a } _ { k }$ 就能表示成

$$
a _ { k } = \frac { 2 \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \omega _ { 0 } T } = \frac { \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \pi } , \quad k \neq 0\tag{3.44}
$$

在此用到 $\omega _ { 0 } T = 2 \pi$ 这一关系。

在图3.7中，画出了在某一固定的 $T _ { \parallel }$ 值和几个不同的T值下傅里叶级数系数的条线图。

7中，画出了在某一固定的 $T _ { \parallel }$ 值和几个不同的T值下傅里叶级数系数的条线图。对这个例子来说，傅里叶系数是实数，所以用一个图就能表示。当然，在更一般的情况下，它们是复数，需要两个图来分别表示每个系数的实部和虚部，或模与相位。当 $T = 4 T _ { 1 }$ 时， ${ \boldsymbol { x } } ( t )$ 是一个一半为0，一半为1的方波，这时 $\omega _ { 0 } T _ { 1 } = \pi 2$ ，由式(3.44)

$$
a _ { k } = \frac { \sin ( \pi k / 2 ) } { k \pi } , \quad k \neq 0\tag{3.45}
$$

而

$$
a _ { 0 } = \frac { 1 } { 2 }\tag{3.46}
$$

根据式(3.

45}
$$

而

$$
a _ { 0 } = \frac { 1 } { 2 }\tag{3.46}
$$

根据式(3.45)，当h为偶数且非零时， $ { \boldsymbol { a } } _ { k } = 0$ ，同时，sin(πk/2)当k为奇数时，相继在±1之间交替变化，因此

$$
\begin{array} { c } { { a _ { 1 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { a _ { 3 } ~ = ~ a _ { - 3 } ~ = ~ - { \displaystyle \frac { 1 } { 3 \pi } } } } \\
 { { { } } } \\
 { { { } } } \\
 { { a _ { 5 } ~ = ~ { \displaystyle \alpha } ~ } } \\
 { { { } } } \\
 { { \vdots } } \end{array}
$$

图3.7 在某一固定的 $T _ { 1 }$ 值和几个不同的T值时，周期性方波傅里叶级数系数$T _ { \mathbf { \lambda } } \mathbf { \boldsymbol { a } } _ { k }$ 的图。(a) $T = 4 T _ { 1 }$ ;(b) $T = 8 T _ { \imath }$ ;(c) $T = 1 6 T _ { \mathrm { l } }$ 。这些系数都是包络$( \ 2 \sin \omega T _ { 1 } ) / \omega$ 的等间隔样本，样本间隔为 ${ 2 \pi } T T$ ，随T的增加而减小
