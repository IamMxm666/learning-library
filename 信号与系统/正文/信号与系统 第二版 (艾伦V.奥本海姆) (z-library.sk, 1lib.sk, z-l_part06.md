# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 6/14 部分

---

## 第 232 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) \left[ \sum _ { k = 0 } ^ { N } a _ { k } ( \mathrm { \ j } \omega ) ^ { k } \right] = X ( \mathrm { \ j } \omega ) \left[ \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { \ j } \omega ) ^ { k } \right]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } \mathcal { F } \Bigg \{ \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } \Bigg \} = \sum _ { k = 0 } ^ { M } b _ { k } \mathcal { F } \Bigg \{ \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } \Bigg \}\tag{4.75}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathcal { F } } \left\{ \sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } \right\} = { \mathcal { F } } \left\{ \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } } \right\}\tag{4.74}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { Y ( \mathrm { j } \omega ) } { X ( \mathrm { j } \omega ) } } = { \frac { \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { j } \omega ) ^ { k } } { \sum _ { k = 0 } ^ { N } a _ { k } ( \mathrm { j } \omega ) ^ { k } } }\tag{4.76}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) = H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { Y ( \mathrm { j } \omega ) } { X ( \mathrm { j } \omega ) } }\tag{4.73}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{4.72}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { \tilde { N } } a _ { k } ( \mathrm { j } \omega ) ^ { k } Y ( \mathrm { j } \omega ) = \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { j } \omega ) ^ { k } X ( \mathrm { j } \omega )
$$

4.7 由线性常系数微分方程表征的系统

在几种场合都曾经讨论过，一类特别重要而有用的连续时间线性时不变系统是其输入输出满足如下形式的线性常系数微分方程的系统：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{4.72}
$$

这一节将要讨论如何确定这样一个线性时不变系统的频率响应问题。全部讨论中都假定系统是稳定的，所以它的频率响应存在，即式(3.121)收敛。

有两种密切联系的途径可以确定由式(4.72)的微分方程所描述的线性时不变系统的频率响应 $\mathbf { \nabla } \cdot H ( \mathrm { j } \omega )$ 。

72)的微分方程所描述的线性时不变系统的频率响应 $\mathbf { \nabla } \cdot H ( \mathrm { j } \omega )$ 。其中第一个是依赖于复指数信号是线性时不变系统的特征函数这一事实，这个事实曾在3.10节分析几个简单的非理想滤波器时使用过。具体而言，若 $\boldsymbol { x } ( t ) = \mathrm { e } ^ { \mathrm { i } \omega t }$ ，那么输出就一定是$\gamma ( t ) = H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t }$ ，将这些代入式(4.72)的微分方程，并进行一些代数运算，就能解出 $H ( \mathrm { j } \omega )$ 。这一节将用另一种方法来达到同样的结果，这就是应用傅里叶变换的微分性质式(4.31)。

现考虑一个由式(4.72)表征的线性时不变系统。

31)。

现考虑一个由式(4.72)表征的线性时不变系统。根据卷积性质，

$$
Y ( \mathrm { j } \omega ) = H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )
$$

或等效为

$$
H ( \mathrm { j } \omega ) = { \frac { Y ( \mathrm { j } \omega ) } { X ( \mathrm { j } \omega ) } }\tag{4.73}
$$

其中 $X ( \mathrm { j } \omega )$ $Y ( \mathrm { j } \omega )$ 和 $H ( \mathrm { j } \omega )$ 分别是输入 ${ \pmb x } ( t )$ ，输出 $\boldsymbol { y } ( t )$ 和系统单位冲激响应 $h ( t )$ 的傅里叶变换。现在，对式(4.

现在，对式(4.72)两边取傅里叶变换，得

$$
{ \mathcal { F } } \left\{ \sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } \right\} = { \mathcal { F } } \left\{ \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } } \right\}\tag{4.74}
$$

根据式(4.26)的线性性质，上式变为

$$
\sum _ { k = 0 } ^ { N } a _ { k } \mathcal { F } \Bigg \{ \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } \Bigg \} = \sum _ { k = 0 } ^ { M } b _ { k } \mathcal { F } \Bigg \{ \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } \Bigg \}\tag{4.75}
$$

并且由微分性质式(4.

75}
$$

并且由微分性质式(4.31)，可得

$$
\sum _ { k = 0 } ^ { \tilde { N } } a _ { k } ( \mathrm { j } \omega ) ^ { k } Y ( \mathrm { j } \omega ) = \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { j } \omega ) ^ { k } X ( \mathrm { j } \omega )
$$

或者等效为

$$
Y ( \mathrm { j } \omega ) \left[ \sum _ { k = 0 } ^ { N } a _ { k } ( \mathrm { \ j } \omega ) ^ { k } \right] = X ( \mathrm { \ j } \omega ) \left[ \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { \ j } \omega ) ^ { k } \right]
$$

因此，由式(4.

73)有

$$
H ( \mathrm { j } \omega ) = { \frac { Y ( \mathrm { j } \omega ) } { X ( \mathrm { j } \omega ) } } = { \frac { \sum _ { k = 0 } ^ { M } b _ { k } ( \mathrm { j } \omega ) ^ { k } } { \sum _ { k = 0 } ^ { N } a _ { k } ( \mathrm { j } \omega ) ^ { k } } }\tag{4.76}
$$

可以看出， $H ( \mathrm { j } \omega )$ 是一个有理函数，也就是两个 $\mathbf { \Pi } ( \mathbf { j } \omega )$ 的多项式之比。其分子多项式的系数与式(4.72)右边的系数相同，分母多项式的系数就是式(4.72)左边的系数。因此，由式(4.72)表征的线性时不变系统的频率响应式(4.76)可根据该式的系数直接写出来。

式(4.72)的微分方程一般统称为N阶微分方程，因为方程中涉及到直至输出 $y ( t )$ 的第N阶导数。同时，式(4.

同时，式(4.76)中 $H ( \mathrm { j } \omega )$ 的分母也是一个(jω)的N阶多项式。

---

## 第 233 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathrm { e } ^ { - a t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \frac { 1 } { 2 } \mathsf { e } ^ { - t } u ( t ) + \frac { 1 } { 2 } \mathsf { e } ^ { - 3 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathrm { e } ^ { - t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle Y ( \mathbf { j } \omega ) = H ( \mathbf { j } \omega ) X ( \mathbf { j } \omega ) = \left[ \frac { \mathbf { j } \omega + 2 \mathbf { \Gamma } } { ( \mathbf { j } \omega + 1 ) ( \mathbf { j } \omega + 3 ) } \right] \left[ \frac { 1 } { \mathbf { j } \omega + 1 } \right] } } \\
 { { \displaystyle \qquad = \frac { \mathbf { j } \omega + 2 } { ( \mathbf { j } \omega + 1 ) ^ { 2 } ( \mathbf { j } \omega + 3 ) } } } \end{array}\tag{4.81}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \bf j } \omega ) = { \frac { \frac { 1 } { 2 } } { { \bf j } \omega + 1 } } + { \frac { \frac { 1 } { 2 } } { { \bf j } \omega + 3 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } { \boldsymbol { y } } ( t ) } { \mathrm { d } t } } + { \boldsymbol { a } } { \boldsymbol { y } } ( t ) = { \boldsymbol { x } } ( t )\tag{4.77}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \frac { ( \mathrm { j } \omega ) + 2 } { ( \mathrm { j } \omega ) ^ { 2 } + 4 ( \mathrm { j } \omega ) + 3 }\tag{4.79}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega + 2 } { ( \mathrm { j } \omega + 1 ) ( \mathrm { j } \omega + 3 ) } }\tag{4.80}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 4 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 3 y ( t ) = \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } + 2 x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + a } }\tag{4.78}
$$

例4.24 有一个稳定的线性时不变系统，由如下微分方程表征：

$$
{ \frac { \mathrm { d } { \boldsymbol { y } } ( t ) } { \mathrm { d } t } } + { \boldsymbol { a } } { \boldsymbol { y } } ( t ) = { \boldsymbol { x } } ( t )\tag{4.77}
$$

其中 $\mathbf { \delta } \mathbf { a } > \mathbf { 0 } ,$ 由式(4.76)可知，频率响应为

$$
H ( \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + a } }\tag{4.78}
$$

将该式与例4.1 的结果进行比较，可见式(4.78)就是 $\mathbf { e } ^ { - a t } u ( t )$ 的傅里叶变换。因此该系统的单位冲激响应就是

$$
h ( t ) = \mathrm { e } ^ { - a t } u ( t )
$$

例4.

因此该系统的单位冲激响应就是

$$
h ( t ) = \mathrm { e } ^ { - a t } u ( t )
$$

例4.25 有一个稳定的线性时不变系统，由如下微分方程表征：

$$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 4 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 3 y ( t ) = \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } + 2 x ( t )
$$

由式(4.76)可知，频率响应是

$$
H ( \mathrm { j } \omega ) = \frac { ( \mathrm { j } \omega ) + 2 } { ( \mathrm { j } \omega ) ^ { 2 } + 4 ( \mathrm { j } \omega ) + 3 }\tag{4.79}
$$

为了求出相应的单位冲激响应，需要求出 $H ( \mathrm { j } \omega )$ 的逆变换，这就要用到在例4.19中所用的并在附录中详细讨论的部分分式展开[具体见例A.1，其中详细地对式(4.

19中所用的并在附录中详细讨论的部分分式展开[具体见例A.1，其中详细地对式(4.79)的部分分式展开进行了计算]。作为第一步，要将式(4.79)右边的分母因式分解为较低阶项的乘积：

$$
H ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega + 2 } { ( \mathrm { j } \omega + 1 ) ( \mathrm { j } \omega + 3 ) } }\tag{4.80}
$$

然后，利用部分分式展开，求得

$$
H ( { \bf j } \omega ) = { \frac { \frac { 1 } { 2 } } { { \bf j } \omega + 1 } } + { \frac { \frac { 1 } { 2 } } { { \bf j } \omega + 3 } }
$$

这里每一项的逆变换都能从例4.24中得出，其结果是

$$
h ( t ) = \frac { 1 } { 2 } \mathsf { e } ^ { - t } u ( t ) + \frac { 1 } { 2 } \mathsf { e } ^ { - 3 t } u ( t )
$$

例4.

25所采用的求逆变换的过程，一般来说，对于变换式是两个(jω)的多项式之比的情况是适用的。特别是，可以用式(4.76)来确定任何一个由线性常系数微分方程描述的线性时不变系统的频率响应 $H ( \mathrm { j } \omega )$ ，然后利用部分分式展开来计算单位冲激响应。由于部分分式展开的结果，就把频率响应 $H ( \mathrm { j } \omega )$ 变成这样一种形式，使得其中每一项的逆变换都能够一目了然。另外，如果系统输入的傅里叶变换 $X ( \mathrm { j } \omega )$ 也是两个 $\mathbf { \Pi } ( \mathbf { j } \pmb { \omega } )$ 的多项式之比，那么 $Y ( \mathrm { j } \omega ) = H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )$ 也一定是两个(jω)的多项式之比。

在这种情况下，就可以用同样的办法来解微分方程，也就是求对输入x(t)的响应 $\gamma ( t )$ 。下面用一个例子给予说明。

例4.26 假设例 4.25 所示系统的输入是

$$
x ( t ) = \mathrm { e } ^ { - t } u ( t )
$$

那么应用式(4.80)，有

$$
\begin{array} { l } { { \displaystyle Y ( \mathbf { j } \omega ) = H ( \mathbf { j } \omega ) X ( \mathbf { j } \omega ) = \left[ \frac { \mathbf { j } \omega + 2 \mathbf { \Gamma } } { ( \mathbf { j } \omega + 1 ) ( \mathbf { j } \omega + 3 ) } \right] \left[ \frac { 1 } { \mathbf { j } \omega + 1 } \right] } } \\
 { { \displaystyle \qquad = \frac { \mathbf { j } \omega + 2 } { ( \mathbf { j } \omega + 1 ) ^ { 2 } ( \mathbf { j } \omega + 3 ) } } } \end{array}\tag{4.

81}
$$

正如附录中所指出的，这种情况，其部分分式展开应为

---

## 第 234 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A _ { 1 1 } = \frac { 1 } { 4 } , \quad A _ { 1 2 } = \frac { 1 } { 2 } , \quad A _ { 2 1 } = - \frac { 1 } { 4 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \left[ \frac { 1 } { 4 } \mathrm { e } ^ { - t } + \frac { 1 } { 2 } t \mathrm { e } ^ { - t } - \frac { 1 } { 4 } \mathrm { e } ^ { - 3 t } \right] u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) = \frac { A _ { 1 1 } } { \mathrm { j } \omega + 1 } + \frac { A _ { 1 2 } } { ( \mathrm { j } \omega + 1 ) ^ { 2 } } + \frac { A _ { 2 1 } } { \mathrm { j } \omega + 3 }\tag{4.82}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) = \frac { \frac { 1 } { 4 } } { \mathrm { j } \omega + 1 } + \frac { \frac { 1 } { 2 } } { ( \mathrm { j } \omega + 1 ) ^ { 2 } } - \frac { \frac { 1 } { 4 } } { \mathrm { j } \omega + 3 }\tag{4.83}
$$

$$
Y ( \mathrm { j } \omega ) = \frac { A _ { 1 1 } } { \mathrm { j } \omega + 1 } + \frac { A _ { 1 2 } } { ( \mathrm { j } \omega + 1 ) ^ { 2 } } + \frac { A _ { 2 1 } } { \mathrm { j } \omega + 3 }\tag{4.82}
$$

其中 $A _ { 1 1 }$ $A _ { 1 2 }$ 和 $A _ { 2 1 }$ 均是待定常数。为了确定这些常数，可以应用附录中例A.2的部分分式展开法求得为

$$
A _ { 1 1 } = \frac { 1 } { 4 } , \quad A _ { 1 2 } = \frac { 1 } { 2 } ,

\quad A _ { 1 2 } = \frac { 1 } { 2 } , \quad A _ { 2 1 } = - \frac { 1 } { 4 }
$$

于是得到

$$
Y ( \mathrm { j } \omega ) = \frac { \frac { 1 } { 4 } } { \mathrm { j } \omega + 1 } + \frac { \frac { 1 } { 2 } } { ( \mathrm { j } \omega + 1 ) ^ { 2 } } - \frac { \frac { 1 } { 4 } } { \mathrm { j } \omega + 3 }\tag{4.83}
$$

式(4.83)中每一项的逆变换都能直接得到，其中第一项和第三项与前两个例子的形式相同，而第二项的逆变换可以从表4.2中得到，或者像例4.19那样，利用微分性质的对偶性质式(4.40)，对 $1 / ( \mathrm { j } \omega + 1 )$ 进行频域微分求得。这样式(4.

40)，对 $1 / ( \mathrm { j } \omega + 1 )$ 进行频域微分求得。这样式(4.83)的逆变换为

$$
y ( t ) = \left[ \frac { 1 } { 4 } \mathrm { e } ^ { - t } + \frac { 1 } { 2 } t \mathrm { e } ^ { - t } - \frac { 1 } { 4 } \mathrm { e } ^ { - 3 t } \right] u ( t )
$$

由以上这些例子可以看到，傅里叶变换方法如何把一个由微分方程表征的线性时不变系统的问题演变为直接的代数问题，本章末习题中将用更多的例子来说明这一点。另外(见第6章)，在处理由微分方程描述的线性时不变系统时，有理变换的代数结构非常便于其频域性质的分析，并且对这类重要系统在时域和频域特性上都能得到更为透彻的认识。

4.8 小结

这一章建立了连续时间信号的傅里叶变换表示，并研究了许多很有用的性质。

4.8 小结

这一章建立了连续时间信号的傅里叶变换表示，并研究了许多很有用的性质。特别是在把一个非周期信号看成周期变得任意大时一个周期信号的极限之后，由第3章所建立的周期信号的傅里叶级数表示导出了非周期信号的傅里叶变换表示。另外，周期信号本身也可以用傅里叶变换来表示，这个傅里叶变换由发生在该周期信号各谐波频率上的冲激串所组成，并且每个冲激串的面积正比于各傅里叶级数系数。

傅里叶变换具有一系列重要性质，这些性质表达了不同的信号特性是如何反映到它们的变换中去的，并且在这一章推导并研究了其中的许多性质。在这些性质当中，有两个性质在研究信号与系统时具有特别重要的意义。第一个就是卷积性质。

在这些性质当中，有两个性质在研究信号与系统时具有特别重要的意义。第一个就是卷积性质。这个性质是复指数信号的特征函数性质的一个直接结果，并由此导致可以用系统的频率响应来表征一个线性时不变系统。这种表征是用频域的方法来分析线性时不变系统的基础，在后续各章中将继续给予讨论。具有极其重要内涵的傅里叶变换的第二个性质是相乘性质，它是频域分析方法研究采样和调制系统的基础。这些系统将在第7章和第8章中讨论。

本章还可看出，傅里叶分析方法特别适合于研究由线性常系数微分方程描述的线性时不变系统。具体而言，这种系统的频率响应能直接根据微分方程的系数来确定，并利用部分分式展开法，极易求出系统的单位冲激响应。

在下面的各章中将会发现，这些系统频率响应的代数结构对于深入分析它们的时域和频域特性极为方便。

习题

习题的第一部分属于基本题，答案在书末给出。其余三个部分属基本题、深入题和扩充题。

基本题(附答案)

4.1 利用傅里叶变换分析式(4.9)，求下列信号的傅里叶变换：

---

## 第 235 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ { \begin{array} { l l } { 0 , } & { t < - { \frac { 1 } { 2 } } } \\
 { t + { \frac { 1 } { 2 } } , } & { - { \frac { 1 } { 2 } } \leqslant t \leqslant { \frac { 1 } { 2 } } } \\
 { 1 , } & { t > { \frac { 1 } { 2 } } } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { 0 , } & { | t | > 1 } \\
 { ( t + 1 ) / 2 , } & { - 1 \leqslant t \leqslant 1 } \end{array} \right.
$$

(a) $\mathbf { e } ^ { - 2 ( t - 1 ) } u \big ( t - 1 \big )$ (b) $\mathbf { e } ^ { - 2 | t - 1 | }$

概略画出每一个傅里叶变换的模特性并给以标注。

4.2 利用傅里叶变换分析式(4.9)，求下列信号的傅里叶变换：(a) $\delta \bigl ( t + 1 \bigr ) + \delta \bigl ( t - 1 \bigr )$ (b) $\frac { \mathrm { d } } { \mathrm { d } t } \{ u ( { \bf \Omega } - 2 - t ) { \bf \Omega } + u ( t - 2 ) \bf \Omega \}$

概略画出每一个傅里叶变换的模特性并给以标注。

4.3 求下列各周期信号的傅里叶变换： (a) $\sin ( 2 \pi t + { \frac { \pi } { 4 } } )$ (b) $1 + \cos ( 6 \pi t + \frac { \pi } { 8 } )$

4.4 利用傅里叶变换综合式(4.

4 利用傅里叶变换综合式(4.8)，求下列逆变换：(a) $X _ { \iota } \left( \mathrm { j } \omega \right) = 2 \pi \delta ( \omega ) + \pi \delta ( \omega - 4 \pi ) + \pi \delta ( \omega + 4 \pi )$ (b) $X _ { 2 } ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 2 , } & { \mathrm { ~ } 0 \leqslant \omega \leqslant 2 } \\
 { - 2 , } & { \mathrm { ~ } - 2 \leqslant \omega < 0 } \\
 { 0 , } & { \mathrm { ~ } | \omega | > 2 } \end{array} \right.$

4.5 利用傅里叶变换综合式(4.

} & { \mathrm { ~ } | \omega | > 2 } \end{array} \right.$

4.5 利用傅里叶变换综合式(4.8)，求 $X ( \mathrm { j } \omega ) = \mid X ( \mathrm { j } \omega ) \mid \mathrm { e } ^ { \mathrm { j } \ll X ( \mathrm { j } \omega ) }$ 的逆变换，其中|X(jω)| = 2{u(ω + 3) − u(ω − 3)}$\Re X ( \mathrm { j } \omega ) = - \frac { 3 } { 2 } \omega + \pi$

用所得答案确定 $\pmb { x } ( t ) = \mathbf { 0 }$ 时的t值。

4.6 已知 x(t)的傅里叶变换为 $X ( \mathrm { j } \omega )$ ，试将下列各信号的傅里叶变换用X(jω)来表示。列于表4.1中的各傅里叶变换性质对解此题是有用的。

列于表4.1中的各傅里叶变换性质对解此题是有用的。(a) $x _ { 1 } \left( t \right) = x { \left( 1 - t \right) } + x { \left( - 1 - t \right) }$ (b) $x _ { 2 } \mathopen { } \mathclose \bgroup \left( t \aftergroup \egroup \right) = x \mathopen { } \mathclose \bgroup \left( 3 t - 6 \aftergroup \egroup \right)$ (c) $x _ { 3 } \left( { \mathit { t } } \right) = { \frac { \mathrm { d } ^ { 2 } } { \mathrm { d } t ^ { 2 } } } x \left( { \mathit { t } } - 1 \right)$

4.7 对于下列各傅里叶变换，根据傅里叶变换性质(见表4.1)确定对应于时域信号，是否为(i)实，虚，或都不是；(ii)偶、奇，或都不是。应该不通过求出逆变换来解此题。

应该不通过求出逆变换来解此题。(a) $X _ { 1 } ( \mathbf { j } \omega ) = u ( \omega ) - u ( \omega - 2 )$ (b) $X _ { 2 } \left( \mathbf { j } \omega \right) = \cos ( 2 \omega ) \sin \left( \frac { \omega } { 2 } \right)$ (c) $X _ { 3 } ( \mathrm { j } \omega ) = A ( \omega ) \mathrm { e } ^ { \mathrm { j } B ( \omega ) }$ ，其中 $A ( \omega ) = ( \sin 2 \omega ) / \omega$ 且 $B ( \omega ) = 2 \omega + \frac { \pi } { 2 }$ (d) $X ( \mathrm { j } \omega ) = \sum _ { k = - \infty } ^ { \infty } \bigg ( \frac { 1 } { 2 } \bigg ) ^ { 1 k ! }

\delta \bigg ( \omega - \frac { k \pi } { 4 } \bigg )$

4.8 考虑信号

$$
x ( t ) = \left\{ { \begin{array} { l l } { 0 , } & { t < - { \frac { 1 } { 2 } } } \\
 { t + { \frac { 1 } { 2 } } , } & { - { \frac { 1 } { 2 } } \leqslant t \leqslant { \frac { 1 } { 2 } } } \\
 { 1 , } & { t > { \frac { 1 } { 2 } } } \end{array} } \right.

$$

(a)利用表4.1的微分和积分性质，及表4.2中的矩形脉冲傅里叶变换对，求 $X ( \mathrm { j } \omega )$ 的闭式表示式。

(b) $g ( t ) = x ( t ) - \frac { 1 } { 2 }$ 的傅里叶变换是什么？

4.9 考虑信号

$$
x ( t ) = \left\{ \begin{array} { l l } { 0 , } & { | t | > 1 } \\
 { ( t + 1 ) / 2 , } & { - 1 \leqslant t \leqslant 1 } \end{array} \right.
$$

(a)借助于表4.1和表4.2，求X(jω)的闭式表示式。

(b)取(a)中答案的实部，证明它就是x(t)的偶部的傅里叶变换。

(c) x(t)奇部的傅里叶变换是什么?

4.10（a)借助于表4.1和表4.2，求下列信号的傅里叶变换：

---

## 第 236 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = x ( 3 t ) * h ( 3 t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega ) = \delta ( \omega ) + \delta ( \omega - \pi ) + \delta ( \omega - 5 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = t { \biggl ( } { \frac { \sin t } { \pi t } } { \biggr ) } ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) * h ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathbf { e } ^ { - | t | } \longleftrightarrow { \frac { \mathcal { F } } { 1 + \omega ^ { 2 } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = A y ( B t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { A } = \int _ { - \infty } ^ { + \infty } t ^ { 2 } \left( \frac { \sin t } { \pi t } \right) ^ { 4 } \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \bigg ( } { \frac { \sin t } { \pi t } } { \bigg ) } g ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } { \frac { \sin ( k { \frac { \pi } { 4 } } ) } { ( k { \frac { \pi } { 4 } } ) } } \delta ( t - k { \frac { \pi } { 4 } } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 4 t } { ( 1 + t ^ { 2 } ) ^ { 2 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = u ( t ) - u ( t - 2 )
$$

$$
x ( t ) = t { \biggl ( } { \frac { \sin t } { \pi t } } { \biggr ) } ^ { 2 }
$$

(b)利用帕斯瓦尔定理和上面结果，求

$$
\pmb { A } = \int _ { - \infty } ^ { + \infty } t ^ { 2 } \left( \frac { \sin t } { \pi t } \right) ^ { 4 } \mathrm { d } t
$$

的值。

4.11 已知下列关系：

$$
y ( t ) = x ( t ) * h ( t )
$$

和

$$
g ( t ) = x ( 3 t ) * h ( 3 t )
$$

并已知 ${ \pmb x } ( t )$ 的傅里叶变换是X(jω)，h(t)的傅里叶变换是 $H ( \mathrm { j } \omega )$ ，利用傅里叶变换性质证明 ${ \pmb g } ( t )$ 为

$$
g ( t ) = A y ( B t )
$$

求出A和B的值。

4.

4.12 考虑下面的傅里叶变换对：

$$
\mathbf { e } ^ { - | t | } \longleftrightarrow { \frac { \mathcal { F } } { 1 + \omega ^ { 2 } } }
$$

(a)利用恰当的傅里叶变换性质求 $t \mathbf { e } ^ { \mathbf { \alpha } ^ { - 1 t 1 } }$ 的傅里叶变换。

(b) 根据(a)的结果，再结合对偶性质，求

$$
\frac { 4 t } { ( 1 + t ^ { 2 } ) ^ { 2 } }
$$

的傅里叶变换[提示：见例4.13]。

4.13 设 ${ \boldsymbol { \mathscr { x } } } ( t )$ 的傅里叶变换为

$$
X ( \mathrm { j } \omega ) = \delta ( \omega ) + \delta ( \omega - \pi ) + \delta ( \omega - 5 )
$$

并令

$$
h ( t ) = u ( t ) - u ( t - 2 )
$$

(a) ${ \pmb x } ( t )$ 是周期的吗？

(b) ${ \pmb x } ( t ) * h ( t )$ 是周期的吗？

(b) ${ \pmb x } ( t ) * h ( t )$ 是周期的吗？

(c)两个非周期信号的卷积有可能是周期的吗？

4.14 考虑一个信号 ${ \pmb x } ( t )$ ，其傅里叶变换为 $X ( \mathrm { j } \omega )$ ，假设给出下列条件：

1. ${ \pmb x } ( t )$ 是实值且非负的。

2. $\mathcal { F } ^ { - 1 } \left\{ \left( 1 + \mathrm { j } \omega \right) X ( \mathrm { j } \omega ) \right\} = A \mathrm { e } ^ { - 2 t } u ( t )$ ，其中A与t 无关。

3. $\int _ { - \infty } ^ { \infty } \mid X ( \mathrm { j } \omega ) \mid ^ { 2 } \mathrm { d } \omega = 2 \pi$

求 ${ \pmb x } ( t )$ 的闭式表达式。

4.15 设 x(t)有傅里叶变换 $X ( \mathrm { j } \omega )$ ，假设给出下列条件：

1. ${ \pmb x } ( t )$ 为实值信号。

2.

${ \pmb x } ( t )$ 为实值信号。

2. ${ \pmb x } ( t ) = 0 , t { \leqslant } 0$

3.

$\frac { 1 } { 2 \pi } \int _ { - \infty } ^ { \infty } \mathcal { R } e \mathrm { \normalfont ~ \backslash ~ } X ( \mathrm { \normalfont ~ j } \omega ) \mathrm { \normalfont ~ \backslash ~ } \mathrm { e } ^ { \mathrm { \normalfont ~ j } \omega t } \mathrm { d } \omega = | \mathrm {  ~ \Gamma ~ } t \mathrm { \normalfont ~ | ~ } \mathrm { \normalfont ~ e } ^ { - 1 t 1 }$

求 ${ \boldsymbol { \mathscr { x } } } ( t )$ 的闭式表达式。

4.16 考虑信号

$$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } { \frac { \sin ( k { \frac { \pi } { 4 } } ) } { ( k { \frac { \pi } { 4 } } ) } } \delta ( t - k { \frac { \pi } { 4 } } )
$$

(a) 求满足

$$
x ( t ) = { \bigg ( } { \frac { \sin t } { \pi t } } { \bigg ) } g ( t )
$$

的 ${ \pmb g } ( t )$

---

## 第 237 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 0 } ( t ) = { \left\{ \begin{array} { l l } { \mathbf { e } ^ { - t } , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \nVDash \dot { \nparallel } \dot { \mathbf { E } } } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { ( \sin ^ { 2 } ( 3 \omega ) ) \cos \omega } { \omega ^ { 2 } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathbf { e } ^ { - 3 | \iota | } \sin { 2 \iota }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (j) $\sum \limits _ { n = - \infty } ^ { + \infty } e ^ { - 1 ( 1 - 2 n ) }$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + 3 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图 P4.21
Context: 4.22 对下列每一个变换求对应的连续时间信号：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left[ \mathrm { e } ^ { - \alpha t } \cos \omega _ { 0 } t \right] u ( t ) , \alpha > 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \mathrm { e } ^ { - 3 t } u ( t ) - \mathrm { e } ^ { - 4 t } u ( t )
$$

[图像描述] part02_68f52d9dc8d37ab9a31a64495a56c5c617c8c8c322512fdc5082dd8271501814.jpg

分段信号x(t)，-2至-1为-1、0至1线性升、1至2为+1平台。

(b)利用傅里叶变换的相乘性质，证明 $X ( \mathrm { j } \omega )$ 是周期的，给出一个周期内的 $X ( \mathrm { j } \omega )$

4.17 试判断下面每一种说法是对还是错的，并给出理由。

(a)一个纯虚奇函数的信号总是有一个纯虚奇函数的傅里叶变换。

(b)一个奇的傅里叶变换与一个偶的傅里叶变换的卷积总是奇的。

4.18 有一个系统的频率响应为

$$
H ( \mathrm { j } \omega ) = { \frac { ( \sin ^ { 2 } ( 3 \omega ) ) \cos \omega } { \omega ^ { 2 } } }
$$

求它的单位冲激响应。

4.

4.19 有一个因果线性时不变系统，其频率响应为

$$
H ( \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + 3 } }
$$

对于某一特定的输入x(t)，观察到该系统的输出是

$$
y ( t ) = \mathrm { e } ^ { - 3 t } u ( t ) - \mathrm { e } ^ { - 4 t } u ( t )
$$

求 ${ \pmb x } ( t )$

4.20 求习题3.20考虑的由RLC电路表示的该因果线性时不变系统的单位冲激响应。通过求该电路频率响应的逆变换来做此题。表4.1和表4.2都将有助于逆变换的求取。

基本题

4.21 求下列每一信号的傅里叶变换：

$$
\left[ \mathrm { e } ^ { - \alpha t } \cos \omega _ { 0 } t \right] u ( t ) ,

\alpha > 0
$$

$$
\mathbf { e } ^ { - 3 | \iota | } \sin { 2 \iota }
$$

(c) $x ( t ) = \left\{ { \begin{array} { l l } { 1 + \cos \pi t } \\
 { 0 , } \end{array} } \right.$ $\begin{array} { c } { { | t | \leqslant 1 } } \\
 { { } } \\
 { { | t | > 1 } } \end{array}$

(d) $\sum _ { k = 0 } ^ { \infty } \alpha ^ { k } \delta ( t - k T ) , \mid \alpha \mid < 1$

(e) $\left[ t \mathbf { e } ^ { - 2 t } \sin { 4 t } \right] u ( t )$

(f) $\textstyle { \left[ { \frac { \sin \pi t } { \pi t } } \right] } { \left[ { \frac { \sin 2 \pi ( t - 1 ) } { \pi ( t - 1 ) } } \right] }$

(g) x(t)如图 P4.21(a)所示。

(h) ${ \pmb x } ( t )$ 如图P4.21(b)所示。

21(a)所示。

(h) ${ \pmb x } ( t )$ 如图P4.21(b)所示。

$x ( t ) = \left\{ { \begin{array} { l } { { 1 - t ^ { 2 } } } \\
 { { 0 , } } \end{array} } \right.$ , 0 <t < 1(i)其他

(j) $\sum \limits _ { n = - \infty } ^ { + \infty } e ^ { - 1 ( 1 - 2 n ) }$

(b)
图 P4.21

4.22 对下列每一个变换求对应的连续时间信号：

(a) $X ( \mathrm { j } \omega ) = { \frac { 2 \sin [ 3 ( \omega - 2 \pi ) ] } { ( \omega - 2 \pi ) } }$

(b) $X ( \mathrm { j } \omega ) = \cos ( 4 \omega + \pi / 3 )$

(c)1X(jω)1的模和相位如图 P4.22(a)所示。

(d) $X ( \mathrm { j } \omega ) = 2 [ \delta ( \omega - 1 ) - \delta ( \omega + 1 ) ] + 3 [ \delta ( \omega - 2 \pi ) + \delta ( \omega + 2 \pi ) ] $

(e) X(jω)如图 P4.22(b)所示。

4.23 考虑信号 ${ \pmb x } _ { 0 } ( t )$ 为

$$
x _ { 0 } ( t ) = { \left\{ \begin{array} { l l } { \mathbf { e } ^ { - t } , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \nVDash \dot { \nparallel } \dot { \mathbf { E } } } \end{array} \right. }

$$

求图P4.23所示每一个信号的傅里叶变换。解此题时，应该能够仅需具体求出 ${ \pmb x } _ { 0 } ( { \pmb t } )$ 的变换，然后利用傅里叶变换性质来求其他的变换。

---

## 第 238 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 具体求出 ${ \pmb x } _ { 0 } ( { \pmb t } )$ 的变换，然后利用傅里叶变换性质来求其他的变换。 (a) (b) 图 P4.22 (b) (a) ![](images/part02_aa9fea231a2d32293eb3483f

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: nparallel } \dot { \mathbf { E } } } \end{array} \right. } $$ 求图P4.23所示每一个信号的傅里叶变换。解此题时，应该能够仅需具体求出 ${ \pmb x } _ { 0 } ( { \pmb t } )$ 的变换，然后利用傅里叶变换性质来求其他的变换。 (a) (b) 图 P4.22 ![](images/part02_f7ef295726795ff10622eb471023db

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.22
Context: b20f581bbef089be7bfc66bc4996dd51a9793affa73.jpg) (a) (b) 图 P4.22 (b) (a) (c) ![](images/part02_e5c7bcc91cb5940283aa982fd910a361a4

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a) (c)
Context: 95bb4c341ac554b7a5620afbc6856cb06d8eb.jpg) (b) 图 P4.22 (b) (a) (c) 图 P4.23 (d) 4.24(a)图P4.24中所示实信号有哪些(如果有)，其傅里叶变换满足下列性质中的哪一项： (1) $\mathcal { R } e \ \{ X ( \mathrm { j } \omega ) \} \ = 0$ (2) $I m \{ X ( \mathrm

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 215

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.23 (d)
Context: 4.24(a)图P4.24中所示实信号有哪些(如果有)，其傅里叶变换满足下列性质中的哪一项：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 5eff78f6fd64bbb21dc6ea8eb0b4e1c6e1a6a1e834d.jpg) (a) (b) 图 P4.22 (b) (a) (c) 图 P4.23 (d) 4.24(a)图P4.24中所示实信号有哪些(如果有)，其傅里叶变换满足

[图像描述] part02_b825b6813bbe7f3c541f8b20f581bbef089be7bfc66bc4996dd51a9793affa73.jpg

频谱|X(jω)|，-1至1间V形折线、0处触零、两端高1。

(a)

(b)

图 P4.22

(b)

(a)
(c)

图 P4.23
(d)

4.24(a)图P4.24中所示实信号有哪些(如果有)，其傅里叶变换满足下列性质中的哪一项：

(1) $\mathcal { R } e \ \{ X ( \mathrm { j } \omega ) \} \ = 0$

(2) $I m \{ X ( \mathrm { j } \omega ) \} = 0$

(3) 存在一个实数 α，使 $\mathbf { e } ^ { \mathrm { { j } } \alpha \omega } X ( \mathrm { { j } } \omega )$ 为实函数。

(4) $\int _ { - \infty } ^ { \infty } X \big ( \mathrm { j } \omega \big ) \mathrm { d } \omega = 0$

(5) $\int _ { - \infty } ^ { \infty } \omega X \big ( \mathrm { j } \omega \big ) \mathrm { d } \omega = 0$

(6) X(jω)是周期的。

(b)构造一个信号，它具有上述性质(1)，(4)和(5)，但没有其余性质。

4.25 设 X(jω)为图 P4.

(b)构造一个信号，它具有上述性质(1)，(4)和(5)，但没有其余性质。

4.25 设 X(jω)为图 P4.25 信号 x(t)的傅里叶变换：

(a) 求 $\sphericalangle X ( \mathrm { j } \omega )$

(b) 求 X(j0)

(c) 求 $\int _ { - \infty } ^ { \infty } X ( { \mathrm { j } } \omega ) \mathrm { d } \omega$

(d) 计算 $\int _ { - \infty } ^ { \infty } X ( { \mathrm { ~ j } } \omega ) { \frac { 2 \sin \omega } { \omega } } \mathrm { e } ^ { \mathrm { i } 2 \omega } \mathrm { d } \omega$

(e) 计算 $\int _ { - \infty } ^ { \infty } mid X ( \mathrm { j } \omega ) \mid ^ { 2 } \mathrm { d } \omega$

(f) 画出 ${ \mathcal { R } } e \{ X ( \mathrm { j } \omega ) \}$ 的逆变换。

注意：不必具体算出 $X ( \mathrm { j } \omega )$ 就应能完成以上全部计算。

---

## 第 239 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (3) $x ( t ) = { \mathrm { e } } ^ { - t } u ( t ) , h ( t ) = { \mathrm { e } } ^ { t } u ( - t )$ (b) 假设 $x ( t ) = \mathrm { e } ^ { - ( t - 2 ) } u \big ( t - 2 \big ) , h ( t )$ 如图P4.26所示，对这一对信号，通过证明 $\begin{array} { r } { \gamma ( \mathbf { \Omega } _ { t } ) \ = \pmb { x } ( \mathbf { \Omega } _ { t } ) \ * h ( \mathbf { \Omega } _ { t } ) } \end{array}$ 的傅里叶变换等于$H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )$ 来验证卷积性质。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } ( t ) = \sum _ { k = - \infty } ^ { \infty } x ( t - k T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 7a34f7356b24ce7b5586191e08956940a2323797b0505d3c3c8783e6248.jpg) (c) 图 P4.24 4.26（a)利用卷积性质和逆变换，用计算X(jω)和 $H ( \mathrm { j } \omega )$ 求下列

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = u ( t - 1 ) - 2 u ( t - 2 ) + u ( t - 3 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) p ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } ( t ) = \sum _ { k = - \infty } ^ { \infty } x ( t - k T )
$$ 其中 $T > 0 _ { \circ }$ $\pmb { a } _ { k }$ 记为 x(t)的傅里叶级数系数，X(jω)为 x(t)的傅里叶变换。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ^ { 2 } \mathrm { d } \omega$ (f) 画出 ${ \mathcal { R } } e \{ X ( \mathrm { j } \omega ) \}$ 的逆变换。 注意：不必具体算出 $X ( \mathrm { j } \omega )$ 就应能完成以上全部计算。 (d) (c) ![](images/part02_c8fa319a45f0c13feec3a703cba9860bfe4dbd858ff72b

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: ) \}$ 的逆变换。 注意：不必具体算出 $X ( \mathrm { j } \omega )$ 就应能完成以上全部计算。 (d) (c) ![](images/part02_990a1cdad3143ad5047f9517644402206b23a4b91d2b9c

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.24
Context: 4.26（a)利用卷积性质和逆变换，用计算X(jω)和 $H ( \mathrm { j } \omega )$ 求下列各对信号 x(t)和 h(t)的卷积：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: defdc8132f6c933efec97067aca92ba877c94ecf4cf5be803dcc6814445.jpg) (c) 图 P4.24 4.26（a)利用卷积性质和逆变换，用计算X(jω)和 $H ( \mathrm { j } \omega )$ 求下列各对信号 x(t)和 h(t)的卷积： (1) $x ( t ) = t \mathrm { e } ^ { - 2 t } u ( t ) \ : , \ : h ( t )

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( t ) = \sum _ { n = - \infty } ^ { + \infty } a _ { n } \mathrm { e } ^ { \mathrm { j } n \omega _ { 0 } t }
$$

[图像描述] part02_08ef1aabe3acdb571f62c8090ef7acbe70de889335362fcaeea0a47f856d9d02.jpg

分段梯形信号x(t)，-1至0升为高2平台、1处降至1、2处回升、3处归零。

[图像描述] part02_151362f4a07c24fde712defb6db1a3b6292cb978e6430f11bc96ca804c415b39.jpg

分段线性信号x(t)，t=-2处-1升至t=2处+1，标1与-1刻度。

[图像描述] part02_5a796bd824dc217d34fc950239e3de3cca0fdeeb0eb539eb962b4e858c691b56.jpg

矩形脉冲h(t)，t=-1至3间高度1的方脉冲，标高度1。

[图像描述] part02_6eb8edefdc8132f6c933efec97067aca92ba877c94ecf4cf5be803dcc6814445.jpg

离散冲激x(t)，t=1处高度2的向上箭头，横轴t。

[图像描述] part02_c8fa319a45f0c13feec3a703cba9860bfe4dbd858ff72b1916d49ecb9043e233.jpg

高斯钟形曲线x(t)=e^(-πt²)，t=0处峰1、两侧对称衰减。

(d)



(c)





图 P4.24

4.26（a)利用卷积性质和逆变换，用计算X(jω)和 $H ( \mathrm { j } \omega )$ 求下列各对信号 x(t)和 h(t)的卷积：

(1) $x ( t ) = t \mathrm { e } ^ { - 2 t } u ( t ) \ : , \ : h ( t ) = \mathrm { e } ^ { - 4 t } u ( t )$

(2) $x ( t ) = t \mathrm { e } ^ { - 2 t } u ( t ) \ : , \ : h ( t ) = t \mathrm { e } ^ { - 4 t } u ( t )$

(3) $x ( t ) = { \mathrm { e } } ^ { - t } u ( t ) , h ( t ) = { \mathrm { e } } ^ { t } u ( - t )$

(b) 假设 $x ( t ) = \mathrm { e } ^ { - ( t - 2 ) } u \big ( t - 2 \big ) , h ( t )$ 如图P4.26所示，对这一对信号，通过证明 $\begin{array} { r } { \gamma ( \mathbf { \Omega } _ { t } ) \ = \pmb { x } ( \mathbf { \Omega } _ { t } ) \ * h ( \mathbf { \Omega } _ { t } ) } \end{array}$ 的傅里叶变换等于$H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )$ 来验证卷积性质。

图 P4.25

4.27 考虑信号

$$
x ( t ) = u ( t - 1 ) - 2 u ( t - 2 ) + u ( t - 3 )
$$

和

$$
\tilde { x } ( t ) = \sum _ { k = - \infty } ^ { \infty } x ( t - k T )
$$

其中 $T > 0 _ { \circ }$ $\pmb { a } _ { k }$ 记为 x(t)的傅里叶级数系数，X(jω)为 x(t)的傅里叶变换。

图 P4.26

(a) 求 X(jω)的闭式表达式。

(b)求傅里叶系数 ${ \pmb { a } } _ { k }$ 的表达式，并验证 $a _ { k } = { \frac { 1 } { T } } X { \biggl ( } \mathrm { j } { \frac { 2 \pi k } { T } } { \biggr ) }$ o

4.28 (a) 设x(t)有傅里叶变换 $X ( \mathrm { j } \omega )$ ，令p(t)为基波频率 $\omega _ { 0 }$ 的周期信号，其傅里叶级数表示是

$$
p ( t ) = \sum _ { n = - \infty } ^ { + \infty } a _ { n } \mathrm { e } ^ { \mathrm { j } n \omega _ { 0 } t }
$$

求

$$
y ( t ) = x ( t ) p ( t )
$$

的傅里叶变换表示式。

(P4.28-1)

---

## 第 240 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = x _ { 1 } ( t ) \cos \left( \frac { 2 } { 3 } t \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } | \omega | \leqslant 2 } \\
 { 0 , } & { \mathrm { ~ } \Re \mathrm { \uparrow } \mathrm { / } \mathrm { t } \mathrm { / } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { 3 } ( t ) = 2 t \mathrm { e } ^ { - t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \frac { \sin ( 4 ( t - 1 ) ) } { \pi ( t - 1 ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.28
Context: (10) $p ( t )$ 为图P4.28(b)所示周期方波。 4.29 一个实值连续时间函数 x(t)有傅里叶变换 $X ( \mathrm { j } \omega )$ ，其模与相位如图P4.29(a)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { h _ { 1 } ( t ) = u ( t ) } } \\
 { { \ } } \\
 { { h _ { 2 } ( t ) = - 2 \delta ( t ) + 5 \mathrm { e } ^ { - 2 t } u ( t ) } } \end{array}
$$

(b) 设 X(jω)如图 P4.28(a)所示，对下列每一个 p(t)画出式(P4.

28-1)中 y(t)的频谱：(1) $p ( t ) = \cos ( t / 2 )$ (2) $p ( t ) = \cos t$ (3) $p ( t ) = \cos 2 t$ (4) $p ( t ) = ( \sin t ) \big ( \sin 2 t \big )$ (5) $p ( t ) = \cos 2 t - \cos t$ (6) $p ( t ) \ = \ \sum _ { n = - \infty } ^ { + \infty } \delta ( t - \pi n )$

(7) $p ( t ) \ = \ \sum _ { n = - \infty } ^ { + \infty } \delta ( t - 2 \pi n )$ (8) $p ( t ) \ = \ \sum _ { n = - \infty } ^ { + \infty } \delta ( t - 4 \pi n )$

(9) $p ( t ) ~ = ~ \sum _ { n = - \infty } ^ { + \infty } \delta ( t - 2 \pi n ) ~ - ~ \frac { 1 } { 2 } \sum _ { n = - \infty } ^ { + \infty } \delta ( t - \pi n ) ~$

(10) $p ( t )$ 为图P4.28(b)所示周期方波。

图 P4.

28(b)所示周期方波。

图 P4.28

4.29 一个实值连续时间函数 x(t)有傅里叶变换 $X ( \mathrm { j } \omega )$ ，其模与相位如图P4.29(a)所示。

函数 $x _ { a } ( t ) , x _ { b } ( t ) , x _ { c } ( t )$ 和 $\pmb { x } _ { d } \left( t \right)$ 都有傅里叶变换，它们的模都与 $X ( \mathrm { j } \omega )$ 的模完全相同，但相位不同，分别如图P4.29(b)至图P4.29(e)所示。相位函数 $X _ { a } ( \mathfrak { j } \omega )$ 和文 $X _ { b } ( \mathrm { j } \omega )$ 是通过给X(jω)附加一个线性相位而形成的;

相位函数 $\sphericalangle X _ { \mathrm { c } } ( \mathrm { j } \omega )$ 是把 $\sphericalangle X ( \mathfrak { j } \omega )$ 关于 ${ \pmb \omega } = { \bf 0 }$ 反转得来的；而 $\sphericalangle X X _ { d } ( \mathfrak { j } \omega )$ 则是把反转和附加线性相位结合在一起得到的。利用傅里叶变换性质，确定用 ${ \boldsymbol { x } } ( t )$ 表示 $x _ { a } ( t ) , x _ { b } ( t ) , x _ { c } ( t )$ 和 $| x _ { d } ( t )$ 的表示式。

4.30 假设 $g ( t ) = x ( t ) \cos t$ ，而g(t)的傅里叶变换是

$$
G ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } | \omega | \leqslant 2 } \\
 { 0 , } & { \mathrm { ~ } \Re \mathrm { \uparrow } \mathrm { / } \mathrm { t } \mathrm { / } } \end{array} \right.

} & { \mathrm { ~ } \Re \mathrm { \uparrow } \mathrm { / } \mathrm { t } \mathrm { / } } \end{array} \right.
$$

(a) 求x(t)

(b) 若有

$$
g ( t ) = x _ { 1 } ( t ) \cos \left( \frac { 2 } { 3 } t \right)
$$

试标明 ${ \pmb x } _ { 1 } \left( t \right)$ 的傅里叶变换 $X _ { 1 } ( \mathrm { j } \omega )$ 0

4.31（a）证明下面三个不同单位冲激响应的线性时不变系统：

$$
\begin{array} { l } { { h _ { 1 } ( t ) = u ( t ) } } \\
 { { \ } } \\
 { { h _ { 2 } ( t ) = - 2 \delta ( t ) + 5 \mathrm { e } ^ { - 2 t } u ( t ) } } \end{array}
$$

和

$$
h _ { 3 } ( t ) = 2 t \mathrm { e } ^ { - t } u ( t )
$$

对输入为 ${ \pmb x } ( t ) = { \cos { t } }$ 的响应全都一样。

(b)求另一个线性时不变系统的单位冲激响应，它对cos t的响应也相同。这道题说明，对cost 的响应不能唯一用来标定一个线性时不变系统。

4.32 考虑一个线性时不变系统S，其单位冲激响应为

$$
h ( t ) = { \frac { \sin ( 4 ( t - 1 ) ) } { \pi ( t - 1 ) } }
$$

---

## 第 241 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.29
Context: 4.33 一个因果线性时不变系统的输入和输出，由下列微分方程表征：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: b9a03c3c0de6661cf315449775614b512a9e1b2bbb262adaf091b4c73cb.jpg) (a) (c) (d) 图 P4.29 4.33 一个因果线性时不变系统的输入和输出，由下列微分方程表征： $$ \frac { \m

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: ight) \ = \ \frac { \sin ( 4 ( t + 1 ) ) } { \pi ( t + 1 ) } $$ $$ x _ { 4 } \left( t \right) ~ = ~ \left( { \frac { \sin 2 t } { \pi t } } \right) ^ { 2 } $$ (a) (c) ![](images/part02_7233822a5da42ac0e0b993cd036f2854ae19eaf6

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 4 } \left( t \right) ~ = ~ \left( { \frac { \sin 2 t } { \pi t } } \right) ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 4 } \left( t \right) ~ = ~ \left( { \frac { \sin 2 t } { \pi t } } \right) ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: 0699d47834b3f5d88c7b0964edfabb122a732243b4df738f7fd73.jpg) (a) (c) (d) 图 P4.29 4.33 一个因果线性时不变系统的输入和输出，由下列微分方程表征： $$ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 6 \frac { \mathrm { d } y ( t ) } {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 6 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 8 y ( t ) = 2 x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) \ = \ \sum _ { k = 0 } ^ { \infty } { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { k } \sin ( 3 k t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { ~ ( ~ c ~ ) ~ } x _ { 3 } \left( t \right) \ = \ \frac { \sin ( 4 ( t + 1 ) ) } { \pi ( t + 1 ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + { \sqrt { 2 } } { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = 2 { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } - 2 x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ~ = ~ \left( { \frac { \sin 2 t } { \pi t } } \right) ^ { 2 } $$ (a) (c) (d) ![](images/part02_17c649abdfeab949a0a92bd01b43d3c492e87ddc

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \bf \Xi } ( { \bf \Delta a } ) { \bf \Delta x } _ { 1 } ( t ) { \bf \Delta } = { \bf \cos } \left( 6 t + \frac { \pi } { 2 } \right)
$$

[图像描述] part02_5ce10b9a03c3c0de6661cf315449775614b512a9e1b2bbb262adaf091b4c73cb.jpg

钟形频谱|X(jω)|，0处峰值、两侧对称衰减。

[图像描述] part02_ed7bca02e2782a16fbda9c0a7115eb8bdb849f72d3cfaeef1debd21d54de4a7d.jpg

相位特性∠H(e^jω)，S形下降过原点，标注斜率=-α虚线。

求系统S对下面每个输入信号的输出：

$$
{ \bf \Xi } ( { \bf \Delta a } ) { \bf \Delta x } _ { 1 } ( t ) { \bf \Delta } = { \bf \cos } \left( 6 t + \frac { \pi } { 2 } \right)
$$

$$
x _ { 2 } ( t ) \ = \ \sum _ { k = 0 } ^ { \infty } { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { k } \sin ( 3 k t )
$$

$$
\mathrm { ~ ( ~ c ~ ) ~ } x _ { 3 } \left( t \right) \ = \ \frac { \sin ( 4 ( t + 1 ) ) } { \pi ( t + 1 ) }
$$

$$
x _ { 4 } \left( t \right) ~ = ~ \left( { \frac { \sin 2 t } { \pi t } } \right) ^ { 2 }
$$



(a)



(c)

(d)

图 P4.29

4.

(a)



(c)

(d)

图 P4.29

4.33 一个因果线性时不变系统的输入和输出，由下列微分方程表征：

$$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 6 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 8 y ( t ) = 2 x ( t )
$$

(a) 求该系统的单位冲激响应。

(b) 若 $\pmb { x } ( t ) = t \mathbf { e } ^ { - 2 t } \pmb { u } ( t )$ ，该系统的响应是什么？

(c) 对于由下列方程描述的因果线性时不变系统，重做(a)：

$$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + { \sqrt { 2 } } { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = 2 { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } - 2 x ( t )
$$

4.

34 一个因果稳定线性时不变系统S，有频率响应为

---

## 第 242 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega + 4 } { 6 - \omega ^ { 2 } + 5 \mathrm { j } \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { a - \mathrm { j } \omega } { a + \mathrm { j } \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { \mathrm { i } \omega _ { 0 } t } x ( t ) \xrightarrow { \mathcal { F } } X ( \mathrm { j } ( \omega - \omega _ { 0 } ) )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = [ 2 \mathrm { e } ^ { - t } - 2 \mathrm { e } ^ { - 4 t } ] u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathrm { e } ^ { - 4 t } u ( t ) - t \mathrm { e } ^ { - 4 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = X ( \mathrm { j } t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } ( t ) = x ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 4 k )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = [ { \mathrm e } ^ { - t } + { \mathrm e } ^ { - 3 t } ] u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\cos ( t / { \sqrt { 3 } } ) + \cos t + \cos { \sqrt { 3 } } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } ( t ) = g ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 4 k )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (c) 找另一个 g(t)， ${ \pmb g } ( t )$ 不同于 ${ \pmb x } ( t )$ ，而有 $$
\tilde { x } ( t ) = g ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 4 k )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t
$$

[图像描述] part02_af7ae60365768acd60d9fa3be560ba0d3ce879907e7c9c66e0163590d3ee6aeb.jpg

三角脉冲x(t)，-1至+1间三角形、0处峰1。

$$
H ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega + 4 } { 6 - \omega ^ { 2 } + 5 \mathrm { j } \omega } }
$$

（a)写出关联系统S输入 $x ( t )$ 和输出 $y ( t )$ 的微分方程。

(b) 求该系统 S的单位冲激响应h(t)。

(c) 若输入 x(t)为

$$
x ( t ) = \mathrm { e } ^ { - 4 t } u ( t ) - t \mathrm { e } ^ { - 4 t } u ( t )
$$

求系统的输出。

4.35 在本题中给出有关相位非线性变化产生的影响的几个例子。

(a)有一个连续时间线性时不变系统，其频率响应为

$$
H ( \mathrm { j } \omega ) = { \frac { a - \mathrm { j } \omega } { a + \mathrm { j } \omega } }
$$

其中 $\alpha > 0 _ { \circ }$ 问 $H ( \mathrm { j } \omega )$ 的模是什么？ $H ( \mathrm { j } \omega )$ 是什么？该系统的单位冲激响应是什么？

$H ( \mathrm { j } \omega )$ 是什么？该系统的单位冲激响应是什么？

(b) 若在(a)中， ${ \pmb a } = 1$ ，当输入为

$$
\cos ( t / { \sqrt { 3 } } ) + \cos t + \cos { \sqrt { 3 } } t
$$

时，求该系统的输出。大致画出输入和输出。

4.36 考虑一个线性时不变系统，输入 ${ \pmb x } ( t )$ 为

$$
x ( t ) = [ { \mathrm e } ^ { - t } + { \mathrm e } ^ { - 3 t } ] u ( t )
$$

响应 y(t)是

$$
y ( t ) = [ 2 \mathrm { e } ^ { - t } - 2 \mathrm { e } ^ { - 4 t } ] u ( t )
$$

(a)求系统的频率响应。

(b)确定该系统的单位冲激响应。

(c)求关联该系统输入和输出的微分方程。

深入题

4.37 考虑示于图 P4.

(c)求关联该系统输入和输出的微分方程。

深入题

4.37 考虑示于图 P4.37 的信号 x(t)，

(a) 求 x(t)的傅里叶变换 $X ( \mathrm { j } \omega )$ 0

(b) 概略画出信号

$$
\tilde { x } ( t ) = x ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 4 k )
$$

(c) 找另一个 g(t)， ${ \pmb g } ( t )$ 不同于 ${ \pmb x } ( t )$ ，而有



$$
\tilde { x } ( t ) = g ( t ) * \sum _ { k = - \infty } ^ { \infty } \delta ( t - 4 k )
$$

图 P4.37

(d) 证明：虽然 $G ( \mathrm { j } \omega )$ 不同于 $X ( \mathrm { j } \omega )$ ，但是对全部整数k有 $G { \Bigl ( } { \mathrm { { j } } } { \frac { \pi k } { 2 } } { \Bigr ) } = X { \Bigl ( } { \mathrm { { j } } } { \frac { \pi k } { 2 } } { \Bigr ) }$ 。

不必经由算出 $G ( \mathrm { j } \omega )$ 来回答此题。

4.38 设x(t)为任意信号，其傅里叶变换为 $X ( \mathrm { j } \omega )$ 。傅里叶变换的频移性质可陈述为

$$
\mathrm { e } ^ { \mathrm { i } \omega _ { 0 } t } x ( t ) \xrightarrow { \mathcal { F } } X ( \mathrm { j } ( \omega - \omega _ { 0 } ) )
$$

(a) 对分析公式

$$
X ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t
$$

施加频率偏移来证明频移性质。

(b) 利用 $\mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t }$ 的傅里叶变换，再与傅里叶变换的相乘性质结合起来证明频移性质。

4.

4.39 假设一个信号 ${ \boldsymbol { x } } ( t )$ 有傅里叶变换 $X ( \mathrm { j } \omega )$ ，现考虑另一信号 ${ \pmb g } ( t )$ ，它的形状与 $X ( \mathrm { j } \omega )$ 的形状完全相同，即

$$
g ( t ) = X ( \mathrm { j } t )
$$

---

## 第 243 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathcal { F } } \{ \delta ( t + B ) \} = { \mathrm { e } } ^ { \mathrm { j } B \omega }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = x ( t ) \cos ^ { 2 } t * { \frac { \sin t } { \pi t } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( \mathrm { j } \omega ) = 2 \pi x ( - \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 1 0 y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) z ( t - \tau ) \mathrm { d } \tau - x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } X ( \mathrm { j } \theta ) \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } Y ( \mathrm { j } ( \omega - \theta ) ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega \right] \mathrm { d } \theta
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } Y ( \mathrm { j } ( \omega - \theta ) ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega = \mathrm { e } ^ { \mathrm { j } \theta t } y ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { ( a + \mathrm { j } \omega ) ^ { n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \frac { t ^ { n - 1 } } { ( n - 1 ) ! } } \mathrm { e } ^ { - a t } u ( t ) , \qquad a > 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { g _ { 1 } ( t ) = \mathcal { R } e \{ a _ { 5 } \} \qquad \quad \widehat { * } \mathbb { 1 } \qquad g _ { 2 } ( t ) = J m \{ a _ { 5 } \} } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { g _ { 1 } ( t ) = \big \{ [ \cos ( \omega _ { 0 } t ) ] x ( t ) \big \} * h ( t ) \qquad \big \ast \mathtt { H } \qquad g _ { 2 } ( t ) = \big \{ [ \sin ( \omega _ { 0 } t ) ] x ( t ) \big \} * h ( t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k 1 0 0 t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \xrightarrow { S } g ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathcal { F } \{ \mathrm { e } ^ { \mathrm { j } B t } \} = 2 \pi \delta ( \omega - B )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = x ( t ) y ( t )
$$

(a) 证明 $: g ( t )$ 的傅里叶变换 $G ( \mathrm { j } \omega )$ 有与 $2 \pi x ( \mathbf { \theta } - { t } )$ 同样的形状，也即要证明

$$
G ( \mathrm { j } \omega ) = 2 \pi x ( - \omega )
$$

(b) 利用

$$
{ \mathcal { F } } \{ \delta ( t + B ) \} = { \mathrm { e } } ^ { \mathrm { j } B \omega }
$$

再结合(a)中的结果，证明：

$$
\mathcal { F } \{ \mathrm { e } ^ { \mathrm { j } B t } \} = 2 \pi \delta ( \omega - B )
$$

4.40利用傅里叶变换性质，用归纳法证明：

$$
x ( t ) = { \frac { t ^ { n - 1 } } { ( n - 1 ) ! } } \mathrm { e } ^ { - a t } u ( t ) , \qquad a > 0
$$

的傅里叶变换是

$$
\frac { 1 } { ( a + \mathrm { j } \omega ) ^ { n } }
$$

4.

\qquad a > 0
$$

的傅里叶变换是

$$
\frac { 1 } { ( a + \mathrm { j } \omega ) ^ { n } }
$$

4.41 本题要导出连续时间傅里叶变换的相乘性质。令 $x ( t )$ 和 $y ( t )$ 是两个连续时间信号，其傅里叶变换分别为 $X ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ 。同时，令 ${ \pmb g } ( t )$ 是 $\frac { 1 } { 2 \pi } \{ X ( \mathrm { j } \omega ) * Y ( \mathrm { j } \omega ) \}$ 的傅里叶逆变换。

(a) 证明：

$$
g ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } X ( \mathrm { j } \theta ) \left[ \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } Y ( \mathrm { j } ( \omega - \theta ) ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega \right] \mathrm { d } \theta
$$

(b) 证明：

$$
\frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } Y ( \mathrm { j } ( \omega - \theta ) ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega = \mathrm { e } ^ { \mathrm { j } \theta t } y ( t )
$$

(c)将(a)和(b)中的结果结合起来得出

$$
g ( t ) = x ( t ) y ( t )
$$

4.

42令

$$
\begin{array} { r } { g _ { 1 } ( t ) = \big \{ [ \cos ( \omega _ { 0 } t ) ] x ( t ) \big \} * h ( t ) \qquad \big \ast \mathtt { H } \qquad g _ { 2 } ( t ) = \big \{ [ \sin ( \omega _ { 0 } t ) ] x ( t ) \big \} * h ( t ) } \end{array}
$$

其中，

$$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k 1 0 0 t }
$$

是一个实值周期信号，h(t)是一个稳定的线性时不变系统的单位冲激响应。

(a) 给出某一 $\omega _ { 0 }$ 值，并在 $H ( \mathrm { j } \omega )$ 上给予任何必要的限制，以保证

$$
\begin{array} { r } { g _ { 1 } ( t ) = \mathcal { R } e \{ a _ { 5 } \} \qquad \quad \widehat { * } \mathbb { 1 } \qquad g _ { 2 } ( t ) = J m \{ a _ { 5 } \} } \end{array}
$$

(b)给出h(t)的一个例子，以使 $H ( \mathrm { j } \omega )$ 满足在(a)中所给定的限制。

$$
g ( t ) = x ( t ) \cos ^ { 2 } t * { \frac { \sin t } { \pi t } }
$$

假定x(t)是实信号，并且 $X ( \mathrm { j } \omega ) = 0 , | \omega | \geqslant 1$ 。证明存在一个线性时不变系统S，使之有

$$
x ( t ) \xrightarrow { S } g ( t )
$$

4.

| \omega | \geqslant 1$ 。证明存在一个线性时不变系统S，使之有

$$
x ( t ) \xrightarrow { S } g ( t )
$$

4.44 一个因果线性时不变系统的输入 x(t)和输出γ(t)的关系由下列方程给出：

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 1 0 y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) z ( t - \tau ) \mathrm { d } \tau - x ( t )
$$

其中 $z ( t ) = \mathrm { e } ^ { - t } u ( t ) + 3 \delta ( t )$ o

(a) 求该系统的频率响应 $H ( \mathrm { j } \omega ) = Y ( \mathrm { j } \omega ) / X ( \mathrm { j } \omega )$ 0

(b)求该系统的单位冲激响应。

---

## 第 244 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | x ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | X ( \mathrm { j } \omega ) | ^ { 2 } \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.45
Context: 基于上述结论， $\Delta ! X ( \mathrm { j } \omega _ { 0 } ) \mid ^ { 2 }$ 正比于该信号在以 $\pmb { \omega } _ { 0 }$ 为中心，带宽为Δ内的能量。为此， $\mid X ( \mathrm { j } \omega ) \mid ^ { 2 }$ 往往称为信号 ${ \pmb x } ( t )$ 的能量密度谱(energy-density spectrum)。 4.46 在4.5.1节曾讨论过用复指数载波的幅度调制来实现一个带通滤波器，对于图4.26这样的系统，若仅保留f(t)的实部，其等效带通滤波器就如图4.30所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.46
Context: $$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t
$$ 将不因h(t)在 $\pmb { t = 0 }$ 这一点置于任意有限值而改变。从而，在这种情况下，证明 $\pmb { H } ( \mathrm { j } \omega )$ 也完合由它的虚部来确定。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t
$$

4.45 在4.3.7节讨论连续时间信号的帕斯瓦尔定理时，可看到

$$
\int _ { - \infty } ^ { + \infty } | x ( t ) | ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } | X ( \mathrm { j } \omega ) | ^ { 2 } \mathrm { d } \omega
$$

表明信号中的总能量可以通过在全部频率积分 $\mid X ( \ j \omega ) \mid ^ { 2 }$ 来求得。现在考虑一个实值信号 ${ \pmb x } ( t )$ 经由图 P4.45 的理想带通滤波器处理后得输出信号 $y ( t )$ ，试将 $ { \boldsymbol { y } } ( t )$ 的能量用 $\mid X ( \mathrm { j } \omega ) \mid ^ { 2 }$ 在频率上的积分来表示。

对于足够小的Δ，以使 $\mid X ( \mathrm { j } \omega )$ 在宽度为Δ的频率区间内近似为一常数，证明该带通滤波器输出 $y ( t )$ 的能量近似正比于 $\Delta 1 X ( \mathrm { j } \omega _ { 0 } ) 1 ^ { 2 }$

基于上述结论， $\Delta ! X ( \mathrm { j } \omega _ { 0 } ) \mid ^ { 2 }$ 正比于该信号在以 $\pmb { \omega } _ { 0 }$ 为中心，带宽为Δ内的能量。为此， $\mid X ( \mathrm { j } \omega ) \mid ^ { 2 }$ 往往称为信号 ${ \pmb x } ( t )$ 的能量密度谱(energy-density spectrum)。

图 P4.45

4.46 在4.5.1节曾讨论过用复指数载波的幅度调制来实现一个带通滤波器，对于图4.26这样的系统，若仅保留f(t)的实部，其等效带通滤波器就如图4.30所示。

在图P4.

26这样的系统，若仅保留f(t)的实部，其等效带通滤波器就如图4.30所示。

在图P4.46中示出利用正弦调制和低通滤波器实现一个带通滤波器的原理图。证明该系统的输出$ { \boldsymbol { { y } } } ( t )$ 与图4.26仅保留 $\pmb { \mathcal { R e } } \{ f ( t )$ 所得到的输出是一样的。

4.47 具有实的因果单位冲激响应h(t)的连续时间线性时不变系统的频率响应 $H ( \mathrm { j } \omega )$ 的一个重要性质是$H ( \mathrm { j } \omega )$ 可完全由它的实部 $\pmb { \mathcal { R } e } \{ H ( \mathrm { j } \omega )$ 来表征。这一特性通常称为实部自满特性(real-part sufficiency)。本题所关心的是导出并研究这一特性的某些内涵。

这一特性通常称为实部自满特性(real-part sufficiency)。本题所关心的是导出并研究这一特性的某些内涵。

(a) 通过研究信号 $h ( t )$ 的偶部 $h _ { e } \left( t \right)$ 来证明实部自满特性。 $h _ { e } \left( t \right)$ 的傅里叶变换是什么？指出如何能从 $h _ { e } \left( t \right)$ 来得到h(t)。

(b)若一个因果系统频率响应的实部是Re{H(jω)} = cosω那么， $h ( t )$ 是什么？

(c) 证明：除 $\mathcal { T } \textbf { \em t } = \bf 0$ 外，对一切t值，都能够从$h ( t )$ 的奇部 $\pmb { h _ { o } } \left( t \right)$ 得到 $\boldsymbol { h } \left( \iota \right)$ 。注意，如果$h ( t )$ 在 $\pmb { t = 0 }$ 不包含任何奇异函数 $\left[ \delta \left( \mathbf { \Omega } _ { t } \right) \right.

$ $u _ { 1 } \left( t \right) , u _ { 2 } \left( t \right)$ ，等等]，那么频率响应

$$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t
$$

图 P4.46

将不因h(t)在 $\pmb { t = 0 }$ 这一点置于任意有限值而改变。从而，在这种情况下，证明 $\pmb { H } ( \mathrm { j } \omega )$ 也完合由它的虚部来确定。

扩充题

4.48 现在考虑一个实的因果单位冲激响应h(t)的系统，并假定h(t)在t=0没有任何奇异性。在习题4.47中已看到，无论 $H ( \mathrm { j } \omega )$ 的实部或虚部都能完全确定 $H ( \mathrm { j } \omega )$ 。

47中已看到，无论 $H ( \mathrm { j } \omega )$ 的实部或虚部都能完全确定 $H ( \mathrm { j } \omega )$ 。在本题将导出 $\pmb { H } ( \mathrm { j } \omega )$ 的实部 $H _ { R } ( \mathrm { j } \omega )$ 和虚部$H _ { I } ( \mathrm { j } \omega )$ 之间的明确关系。

---

## 第 245 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left. \frac { 1 } { \mathrm { j } \pi } \int _ { - \infty } ^ { + \infty } \frac { H ( \mathrm { j } \eta ) } { \omega - \eta } \mathrm { d } \eta \right.\tag{P4.48-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = h ( t ) u ( t )\tag{P4.48-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \frac { 1 } { \pi } \int _ { - \infty } ^ { + \infty } \frac { x ( \tau ) } { t - \tau } \mathrm { d } \tau\tag{P4.48-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad | \omega | < W } \\
 { 0 , } & { \quad | \omega | > W } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left| \int _ { - \infty } ^ { + \infty } f ( t , \omega ) \mathrm { d } \omega \right| \leqslant \int _ { - \infty } ^ { + \infty } \left| f ( t , \omega ) \right| \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { - \mathrm { j } , } & { \omega > 0 } \\
 { \mathrm { j } , } & { \omega < 0 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { \omega } \{ H ( \mathrm { j } \omega ) \} = H ( 0 )
$$

(a) 首先由于 $h ( t )$ 是因果的，因而可能除去 $\scriptstyle t = 0$ 以外，有

$$
h ( t ) = h ( t ) u ( t )\tag{P4.48-1}
$$

现在，因为 $h ( t )$ 在 $\pmb { t = 0 }$ 不包含任何奇异函数，所以式(P4.48-1)两边的傅里叶变换必是恒等。根据这一点再结合相乘性质。证明：

$$
H ( \mathrm { j } \omega ) = \left. \frac { 1 } { \mathrm { j } \pi } \int _ { - \infty } ^ { + \infty } \frac { H ( \mathrm { j } \eta ) } { \omega - \eta } \mathrm { d } \eta \right.\tag{P4.48-2}
$$

利用式(P4.48-2)确定用 $H _ { t } ( \mathrm { j } \omega )$ 来表示 $H _ { R } \left( \mathrm { j } \omega \right)$ 的表示式，以及用 $H _ { R } \left( \mathrm { j } \omega \right)$ 来表示 $H _ { I } ( \mathrm { j } \omega )$ 的表示式。

(b)

$$
y ( t ) = \frac { 1 } { \pi } \int _ { - \infty } ^ { + \infty } \frac { x ( \tau ) } { t - \tau } \mathrm { d } \tau\tag{P4.48-3}
$$

这种运算称为希尔伯特变换(Hilbert transform)。刚才已经看到，对一个实的因果单位冲激响应$h ( t )$ ，其傅里叶变换的实部和虚部可以互相利用希尔伯特变换来确定。

现在考虑式(P4.48-3)，并认为 $y ( t )$ 是一个线性时不变系统对输入 ${ \boldsymbol { x } } ( t )$ 的输出。证明该系统的频率响应是

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { - \mathrm { j } , } & { \omega > 0 } \\
 { \mathrm { j } , } & { \omega < 0 } \end{array} \right.
$$

(c) 信 $\Xi _ { \mathcal { I } } ^ { } \boldsymbol { x } ( t ) = \cos 3 t$ 的希尔伯特变换是什么？

4.

4.49设 $H ( \mathrm { j } \omega )$ 是一个连续时间线性时不变系统的频率响应，并假定 $H ( \mathrm { j } \omega )$ 是实偶函数且为正值。同时还假定

$$
\operatorname* { m a x } _ { \omega } \{ H ( \mathrm { j } \omega ) \} = H ( 0 )
$$

(a) 证明：(i) 单位冲激响应 $h ( t )$ 是实的。

(ii) $\operatorname* { m a x } \left\{ \mid h ( t ) \mid \right\} = h ( 0 )$

[提示:若 $\textstyle f ( t , \omega )$ 是两个变量的复函数，则

$$
\left| \int _ { - \infty } ^ { + \infty } f ( t , \omega ) \mathrm { d } \omega \right| \leqslant \int _ { - \infty } ^ { + \infty } \left| f ( t , \omega ) \right| \mathrm { d } \omega
$$

(b)在系统分析中，一个重要的概念是线性时不变系统的带宽。

\omega ) \right| \mathrm { d } \omega
$$

(b)在系统分析中，一个重要的概念是线性时不变系统的带宽。有几个不同的方式来定义带宽，但它们都与这样一个定性的和直观的概念有关，即频率响应为 $G ( \mathrm { j } \omega )$ 的系统，在 $G ( \mathfrak { j } \omega )$ 为零或较小的那些 $\pmb { \omega }$ 值上能基本“阻止”形式为 $\mathbf { e } ^ { \mathrm { i } \omega t }$ 的信号，而在 $G ( \mathrm { j } \omega )$ 较大的频带内则能够让这些复指数信号“通过”，这一频带的宽度就是带宽。这些概念在第6章将变得更为清楚。但是现在将研究带宽的一种特殊定义，这个定义对于具有上面所规定的 $\pmb { H } ( \mathrm { j } \omega )$ 特性的频率响应的系统是合适的。

具体而言，这种系统的带宽 $B _ { w }$ 的一种定义是，把高度为 $H ( \mathrm { j } 0 )$ 的一个矩形的宽度作为带宽，该矩形的面积等于 $H ( \mathrm { j } \omega )$ 下的面积。这可以用图P4.49(a)说明。注意，由于 $H ( \operatorname { j } 0 ) = \operatorname* { m a x } _ { \omega } H ( \operatorname { j } \omega )$ ，因此图中所指出的位于频带内的那些频率就是 $H ( \mathrm { j } \omega )$ 最大的那些频率。在这个图中，当然，宽度的严格选取是有点任意性的，但是已经选择了一种定义，就能够在不同的系统之间进行比较，并使时间和频率之间的一种很重要的关系更精确。

频率响应为

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad | \omega | < W } \\
 { 0 , } & { \quad | \omega | > W } \end{array} \right.

} & { \quad | \omega | < W } \\
 { 0 , } & { \quad | \omega | > W } \end{array} \right.
$$

的系统，其带宽为什么？

(c) 求出用 $H ( \mathrm { j } \omega )$ 表示带宽 $B _ { w }$ 的表示式。

(d)设s(t)代表(a)中所设定系统的阶跃响应。对一个系统的响应速率的重要度量是上升时间 $( \mathrm { \ r i s e }$ $\mathbf { { \dot { u } } m e } )$ 。与带宽一样，上升时间也是一个定性概念，从而可能导致许多数学上不同的定义，在此将使用其中的一种。直观上看，一个系统的上升时间是其阶跃响应从零上升到它的终值

---

## 第 246 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
t _ { r } = { \frac { s ( \infty ) } { h ( 0 ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { \phi } _ { z y } ( \mathrm { j } \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { \phi } _ { \pmb { \mathscr { z } } } ( \mathrm { j } \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ^ { \prime } ( t ) = h ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，我们不能独立地既要求系统有一定的上升时间，又要求有一定的带宽。例如，如果要求一个快速响应的系统(t,小)，那么式(P4.49-1)就意味着该系统必须有较大的带宽。这是一个基本的折中关系，这一点在许多系统设计中是最为核心的问题。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.49
Context: 4.50 在习题1.45和习题2.67中，曾定义并研究了相关函数的几个性质和用途。在本题中将考虑这些函数在频域的性质。设x(t)和 $y ( t )$ 是两个实信号，那么 ${ \pmb x } ( t )$ 和 $y ( t )$ 的互相关函数就定义为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi ( \mathrm { j } \omega ) = { \frac { \omega ^ { 2 } + 1 0 0 } { \omega ^ { 2 } + 2 5 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
B _ { w } t _ { r } = 2 \pi\tag{P4.49-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi ( \mathrm { j } \omega ) = { \frac { \omega ^ { 2 } + 1 0 0 } { \omega ^ { 2 } + 2 5 } }
$$ 求出两个因果稳定线性时不变系统的单位冲激响应，它们的自相关函数都等于 $\phi ( t )$ 。这两个系统中，哪一个具有因果稳定的逆系统？

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( \infty ) = \operatorname* { l i m } _ { t \to \infty } s ( t )
$$

[图像描述] part02_6e1875a56fd058ee16e69177f7493a3dc4261b6bdc0ff00d355f57cf9a21805c.jpg

低通信道响应H(jω)，钟形曲线标H(0)、带宽Bw与矩形面积标注。

[图像描述] part02_ed842a51e6eda01dfb365b6a5cd5316d91fb8e8f3033f736cc2ce015584a8514.jpg

斜坡信号x(t)，t=0至1线性升至1后陡降。

$$
s ( \infty ) = \operatorname* { l i m } _ { t \to \infty } s ( t )
$$

有多快的一种度量。因而，上升时间越小，该系统的响应就越快。对于在本题中所考虑的系统，将上升时间 $t _ { r }$ 定义为

$$
t _ { r } = { \frac { s ( \infty ) } { h ( 0 ) } }
$$

因为

$$
s ^ { \prime } ( t ) = h ( t )
$$

又因为有 $h ( 0 ) = \operatorname* { m a x } h ( t )$ 这一性质，所以可以把 $t _ { r }$ 看成这样一个时间，即：在保持s(t)的最大变化率的情况下， $\pmb { s } ( t )$ 由零上升到 $\pmb { s } ( \infty )$ 所需的时间，这就如图P4.49(b)所说明的。求用 $\pmb { H } ( \mathrm { j } \omega )$ 表示 $\scriptstyle \mathbf { \pmb { \ t } } _ { r }$ 的表达式。

求用 $\pmb { H } ( \mathrm { j } \omega )$ 表示 $\scriptstyle \mathbf { \pmb { \ t } } _ { r }$ 的表达式。

(e)将(c)和(d)的结果结合起来，证明：

$$
B _ { w } t _ { r } = 2 \pi\tag{P4.49-1}
$$

因此，我们不能独立地既要求系统有一定的上升时间，又要求有一定的带宽。例如，如果要求一个快速响应的系统(t,小)，那么式(P4.49-1)就意味着该系统必须有较大的带宽。这是一个基本的折中关系，这一点在许多系统设计中是最为核心的问题。



图 P4.49

4.50 在习题1.45和习题2.67中，曾定义并研究了相关函数的几个性质和用途。在本题中将考虑这些函数在频域的性质。

67中，曾定义并研究了相关函数的几个性质和用途。在本题中将考虑这些函数在频域的性质。设x(t)和 $y ( t )$ 是两个实信号，那么 ${ \pmb x } ( t )$ 和 $y ( t )$ 的互相关函数就定义为

$$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { + \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau
$$

类似地，也可以定义 $\phi _ { y x } \left( t \right) , \ \phi _ { x x } \left( t \right)$ 和 $\phi _ { y } \left( t \right)$ ，后两个分别称为 $x \left( t \right)$ 和 $\boldsymbol { y } \left( \boldsymbol { t } \right)$ 的自相关函数。设$\phi _ { _ { y x } } ( \mathrm { j } \omega ) , \ \phi _ { _ { y x } } ( \mathrm { j } \omega ) , \ \varPhi _ { _ { x x } } ( \mathrm { j } \omega )$ 和 $\Phi _ { y } ( \mathrm { j } \omega )$ 分别代表 $\phi _ { x y } ( t ) ,

\phi _ { y x } ( t ) , \phi _ { x x } ( t )$ 和 $\phi _ { \gamma } ( t )$ 的傅里叶变换。

$$
\pmb { \phi } _ { z y } ( \mathrm { j } \omega )
$$

$$
\pmb { \phi } _ { \pmb { \mathscr { z } } } ( \mathrm { j } \omega )
$$

(b) 求出用 $X ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ 表示 $\pmb { \phi } _ { \pmb { x } \pmb { \gamma } } ( \mathrm { j } \pmb { \omega } )$ 的表达式。

(c) 证明:对一切ω， $\pmb { \phi } _ { x x } ( \mathrm { j } \omega )$ 是非负实函数。

(d) 现在假设 $\pmb { x } ( t )$ 是一个线性时不变系统的输入， $\boldsymbol { y } ( t )$ 为输出，该系统的单位冲激响应为实数值，频率响应为 $H ( \mathrm { j } \omega )$ 。

求出用 $\pmb { \phi } _ { z z } ( \mathrm { j } \omega )$ 和 $H ( \mathrm { j } \omega )$ 表示 $\Phi _ { p } ( \mathrm { j } \omega )$ 和 $\pmb { \phi } _ { z \gamma } ( \mathrm { j } \omega )$ 的表示式。

(e) 设 ${ \pmb x } ( t )$ 如图P4.50所示，线性时不变系统的单位冲激响应为 $\mathfrak { h } ( t ) = \mathrm { e } ^ { - a t } \mathfrak { u } ( t )$

$\smash { a > 0 }$ ，利用(a)至(d)的结果计算 $\boldsymbol { \varPhi } _ { x x } \left( \mathrm { j } \omega \right) , \ \boldsymbol { \varPhi } _ { x y } \left( \mathrm { j } \omega \right)$ 和 $\Phi _ { p r } ( \mathrm { j } \omega )$ 0

(f) 假设已知函数 $\phi ( t )$ 的傅里叶变换为

$$
\phi ( \mathrm { j } \omega ) = { \frac { \omega ^ { 2 } + 1 0 0 } { \omega ^ { 2 } + 2 5 } }
$$

求出两个因果稳定线性时不变系统的单位冲激响应，它们的自相关函数都等于 $\phi ( t )$ 。这两个系统中，哪一个具有因果稳定的逆系统？

图 P4.50

---

## 第 247 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = ( 1 - { \mathrm e } ^ { - t / 2 } ) u ( t )\tag{P4.52-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \sum _ { k = 0 } ^ { \infty } \mathrm { e } ^ { - k T } \delta ( t - k T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 6 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 9 y ( t ) = { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } + 2 x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad 2 < | \omega | < 3 } \\
 { 0 , } & { \quad \mathrm { j t } 4 \mathrm { j t } \mathrm { j } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = 2 \delta ( t ) + u _ { 1 } ( t )
$$

4.51(a)考虑两个线性时不变系统，其单位冲激响应分别为 $h ( t )$ 和 ${ \pmb g } ( t )$ ，假设这两个系统是彼此互逆的，而且它们的频率响应分别记为 $H ( \mathrm { j } \omega )$ 和 $G ( \mathrm { j } \omega )$ 。试问 $H ( \mathrm { j } \omega )$ 和 $G ( \mathrm { j } \omega )$ 之间的关系是什么？

(b)有一个连续时间线性时不变系统，其频率响应为

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad 2 < | \omega | < 3 } \\
 { 0 , } & { \quad \mathrm { j t } 4 \mathrm { j t } \mathrm { j } } \end{array} \right.
$$

(i) 对该系统能够找到一个输入 ${ \pmb x } \left( { \pmb t } \right)$ ，使得输出如图P4.50所示吗？如果能，请找出这样的x(t)；若不能，请说明理由。

(ii)该系统是可逆的吗？请说明理由。

50所示吗？如果能，请找出这样的x(t)；若不能，请说明理由。

(ii)该系统是可逆的吗？请说明理由。

（c)考虑一个有回声问题的会场。正如在习题2.64中所讨论的，可以把会场的声学机理作为一个线性时不变系统来建立其模型，该系统的单位冲激响应由一冲激串组成，其中第k个冲激就对应于第k次回声。假定在此特定情况下，单位冲激响应是

$$
h ( t ) = \sum _ { k = 0 } ^ { \infty } \mathrm { e } ^ { - k T } \delta ( t - k T )
$$

其中因子 $\mathbf { e } ^ { - k T }$ 表示第k次回声的衰减。

为了获得高质量的舞台录音效果，必须对录制设备所检测到的声音进行某些处理，以消除回声的影响。在习题2.64中，曾有用卷积的方法设计此类处理器的例子(对某一个不同的声学模型)。

在习题2.64中，曾有用卷积的方法设计此类处理器的例子(对某一个不同的声学模型)。在本题中，将用频域的方法来考虑这一问题。设 $G ( \mathrm { j } \omega )$ 代表用来处理检测到的声音信号的线性时不变系统的频率响应。试选取 $G ( \mathrm { j } \omega )$ ，使得回声完全被消除，而得到的信号是原来舞台声音的准确再现。

(d) 求单位冲激响应为

$$
h ( t ) = 2 \delta ( t ) + u _ { 1 } ( t )
$$

系统的逆系统的微分方程。

(e)一个初始松弛且由下列微分方程描述的线性时不变系统：

$$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + 6 { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 9 y ( t ) = { \frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } } } + 3 { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } } + 2 x ( t )
$$

该系统的逆系统也是初始松弛的，而且也可以用一个微分方程来描述。求出描述这个逆系统的微分方程，并求出原来系统的单位冲激响应 $h ( t )$ 和它的逆系统的单位冲激响应 ${ \pmb g } ( t )$ 0

4.52 在涉及性能不完善的测量装置的问题中，往往会发现逆系统的应用。

52 在涉及性能不完善的测量装置的问题中，往往会发现逆系统的应用。例如，考虑一个测量液体温度的装置，由于测量元件(如温度计中的水银)的响应特性，系统不能对温度的变化做出瞬时响应，因此通常将它作为一个线性时不变系统来建模是合理的。假定这个装置对温度的单位阶跃响应为

$$
s ( t ) = ( 1 - { \mathrm e } ^ { - t / 2 } ) u ( t )\tag{P4.52-1}
$$

(a)设计一个补偿系统，当把测量装置的输出提供给该系统时，它产生的输出等于液体的瞬时温度。

（b）在把逆系统作为测量装置的补偿器时，常常发生的一个问题是：如果由于装置内微小而无规律的一些现象致使测量装置的实际输出包含有误差，就可能会发生很大的读数误差。

由于在实际系统中，这种误差源总是存在的，因此就必须要考虑它们。为了说明这一点，现研究一个测量装置，它的总输出可以用式(P4.52-1)所表示的测量装置的响应与干扰“噪声”信号 $n ( t )$ 之和来模拟。这样一个模型示于图P4.52(a)中，图中也包括了逆系统，该系统以测量装置的总输出作为输入。假定 $n ( t ) = \sin \omega t$ ，那么 $n ( t )$ 对逆系统的输出有什么影响？随着ω的增加，这个输出又如何变化？

(c）在(b)中所提出的问题在许多线性时不变系统分析应用中是一个很重要的问题。具体而言，要在系统的响应速度和系统抑制高频干扰的能力之间进行基本的折中。

具体而言，要在系统的响应速度和系统抑制高频干扰的能力之间进行基本的折中。在(b)中看到，这种折中意味着如果试图提高测量装置的响应速度(利用一个逆系统)，那么也就产生了一个把那些不需要的正弦信号也放大了的系统。为了进一步说明这一概念，考虑一个测量装置，它对被噪声污损了的温度变化做出瞬时响应。这个系统的响应可以用图P4.52(b)的模型来表示，即它的响应可以用理想化的测量装置的响应与污损信号 $n ( t )$ 之和表示。假如我们希望设计一个补偿系统，该系统将减慢对实际温度变化的响应，并且也衰减了噪声 $n ( t )$ 。设这个补偿系统的单位冲激响应是

---

## 第 248 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $x ( t _ { 1 } , t _ { 2 } ) = \left\{ \begin{array} { l l } { { \mathrm { e } ^ { - { \mathrm { i } t _ { 1 } } { \mathrm { i } } - { \mathrm { i } } t _ { 2 } ! } } } \\
 { { 0 , } } \end{array} \right.$ $\textstyle 0 \leqslant t _ { 1 } \leqslant 1$ 或 $\mathbf { 0 } \leqslant t _ { 2 } \leqslant 1$ (或两者兼有)(3)其他 (4) $x ( t _ { 1 } , t _ { 2 } )$ 如图 P4.53 所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( 3 ) ~ y ( t _ { 1 } , t _ { 2 } ) ~ = ~ \int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( \tau _ { 1 } , \tau _ { 2 } ) h ( t _ { 1 } - \tau _ { 1 } , t _ { 2 } - \tau _ { 2 } ) \mathrm { d } \tau _ { 1 } \mathrm { d } \tau _ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } ) = \int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( t _ { 1 } , t _ { 2 } ) \mathrm { e } ^ { - \mathrm { j } ( \omega _ { 1 } t _ { 1 } + \omega _ { 2 } t _ { 2 } ) } \mathrm { d } t _ { 1 } \mathrm { d } t _ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = a \mathrm { e } ^ { - a t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P4.52
Context: 选择 $\pmb { a }$ ，使得图P4.52(b)的总系统在对噪声 $n ( t ) = \sin \theta t$ 所产生的输出幅度不大于1/4的条件下，对温度阶跃变化的响应尽可能快。 4.53 正如在正文中所提到的，傅里叶分析方法可推广到具有两个独立变量的信号。在某些应用(如图像处理)中，这些方法所起的重要作用，就像一维傅里叶变换在其他应用中所起的作用一样。在本题中将介绍二维傅里叶变换的一些基本概念。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } ) = \frac { 2 \pi } { 4 + \mathrm { j } \omega _ { 1 } } \delta ( \omega _ { 2 } - 2 \omega _ { 1 } )
$$

[图像描述] part02_21b0916a534eb575db7b6501a0c226894659d0a669dc15760da11f1aa2641e9b.jpg

菱形阴影区示意图，坐标轴t1、t2，标注阴影区内为1、区外为0。

$$
h ( t ) = a \mathrm { e } ^ { - a t } u ( t )
$$

选择 $\pmb { a }$ ，使得图P4.52(b)的总系统在对噪声 $n ( t ) = \sin \theta t$ 所产生的输出幅度不大于1/4的条件下，对温度阶跃变化的响应尽可能快。

图 P4.52

4.53 正如在正文中所提到的，傅里叶分析方法可推广到具有两个独立变量的信号。在某些应用(如图像处理)中，这些方法所起的重要作用，就像一维傅里叶变换在其他应用中所起的作用一样。在本题中将介绍二维傅里叶变换的一些基本概念。

设 $x ( t _ { 1 } , \ t _ { 2 } )$ 是两个独立变量 $t _ { 1 }$ 和 $\mathbf { \delta } _ { t _ { 2 } }$ 的信号，其二维傅里叶变换定义为

$$
X ( \mathrm { j } \omega _ { 1 } ,

\mathrm { j } \omega _ { 2 } ) = \int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( t _ { 1 } , t _ { 2 } ) \mathrm { e } ^ { - \mathrm { j } ( \omega _ { 1 } t _ { 1 } + \omega _ { 2 } t _ { 2 } ) } \mathrm { d } t _ { 1 } \mathrm { d } t _ { 2 }
$$

(a)证明这个二重积分可以按照两个逐次一维傅里叶变换来进行，即先对t进行变换而把t2看成固定 $\pmb { t } _ { 1 }$ $t _ { 2 }$ 值，然后再对 $t _ { 2 }$ 进行变换。

(b)利用(a)的结果，求逆变换式，即用 ${ X } ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 来表示 $\boldsymbol { x } ( t _ { 1 } , \ t _ { 2 } )$ 的表达式。

\mathrm { j } \omega _ { 2 } )$ 来表示 $\boldsymbol { x } ( t _ { 1 } , \ t _ { 2 } )$ 的表达式。

(c) 求下列信号的二维傅里叶变换：

(1) $x \left( t _ { 1 } , t _ { 2 } \right) = { \mathrm e } ^ { - t _ { 1 } + 2 t _ { 2 } } u \left( t _ { 1 } - 1 \right) u \left( 2 - t _ { 2 } \right)$

$x ( t _ { 1 } , t _ { 2 } ) = \left\{ { \begin{array} { l l } { \mathbf { e } ^ { - 1 t _ { 1 } ( 1 - 1 t _ { 2 } ) } , } & { \ - 1 < t _ { 1 } \leqslant 1 } \\
 { 0 , } & { \ \sharp \sharp \sharp . }

} & { \ - 1 < t _ { 1 } \leqslant 1 } \\
 { 0 , } & { \ \sharp \sharp \sharp . } \end{array} } \right.$ 且 $- 1 \leqslant t _ { 2 } \leqslant 1$ (2)

$x ( t _ { 1 } , t _ { 2 } ) = \left\{ \begin{array} { l l } { { \mathrm { e } ^ { - { \mathrm { i } t _ { 1 } } { \mathrm { i } } - { \mathrm { i } } t _ { 2 } ! } } } \\
 { { 0 , } } \end{array} \right.$ $\textstyle 0 \leqslant t _ { 1 } \leqslant 1$ 或 $\mathbf { 0 } \leqslant t _ { 2 } \leqslant 1$ (或两者兼有)(3)其他



(4) $x ( t _ { 1 } , t _ { 2 } )$ 如图 P4.53 所示。

(5) $\mathbf { e } ^ { - | t _ { 1 } + t _ { 2 } | - | t _ { 1 } - t _ { 2 } | }$

图 P4.53

(d) 已知信号 $x ( t _ { 1 } ,

53

(d) 已知信号 $x ( t _ { 1 } , \ t _ { 2 } )$ 的二维傅里叶变换是

$$
X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } ) = \frac { 2 \pi } { 4 + \mathrm { j } \omega _ { 1 } } \delta ( \omega _ { 2 } - 2 \omega _ { 1 } )
$$

求 $x ( t _ { 1 } , \ t _ { 2 } )$ C

(e) 设 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ 和 $h ( t _ { 1 } , \ t _ { 2 } )$ 是两个信号，其二维傅里叶变换分别为 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 和 $H ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 。用$X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 和 $H ( \mathrm { j } \omega _ { 1 } ,

用$X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 和 $H ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 确定下列信号的变换：

(1) $x ( t _ { 1 } - T _ { 1 } , t _ { 2 } - T _ { 2 } )$

(2) $\pmb { x } \big ( \pmb { a } t _ { 1 } , b t _ { 2 } \big )$

$$
( 3 ) ~ y ( t _ { 1 } , t _ { 2 } ) ~ = ~ \int _ { - \infty } ^ { + \infty } \int _ { - \infty } ^ { + \infty } x ( \tau _ { 1 } , \tau _ { 2 } ) h ( t _ { 1 } - \tau _ { 1 } , t _ { 2 } - \tau _ { 2 } ) \mathrm { d } \tau _ { 1 } \mathrm { d } \tau _ { 2 }
$$

---

## 第 249 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{5.1}
$$

第5章 离散时间傅里叶变换

5.0 引言

第4章研究了连续时间傅里叶变换，并研究了这种变换的许多特性，这些特性使傅里叶分析方法在分析和理解连续时间信号与系统的性质时具有很大的价值。这一章将介绍并研究离散时间傅里叶变换，这样就完整地建立了傅里叶分析方法。

在第3章讨论傅里叶级数时，曾看到在连续时间和离散时间信号分析中存在着很多相类似的地方，并且在分析途径上也是并行的；然而，也有一些重大的差别。例如，在3.6节里，离散时间周期信号的傅里叶级数表示是一个有限项级数；而连续时间周期信号则要求用一个无穷项级数来表示。这一章将会看到，连续时间和离散时间傅里叶变换之间也存在着相应的差别。

这一章将会看到，连续时间和离散时间傅里叶变换之间也存在着相应的差别。

这一章将基本上与第4章所采用的办法相同，即充分利用连续时间和离散时间傅里叶分析之间的类似性来展开讨论。具体而言，首先为了建立离散时间非周期信号的傅里叶变换表示，而将周期信号的傅里叶级数表示进行推广，接着采用与第4章相平行的做法，分析离散时间傅里叶变换的性质和特点。这样做不仅加深了对连续时间和离散时间所共有的傅里叶分析基本概念的理解，而且还对比了它们之间的差别，以更加突出对它们各自独特性质的理解。

5.1 非周期信号的表示：离散时间傅里叶变换

5.1.1 离散时间傅里叶变换的导出

在4.1节的式(4.

1.1 离散时间傅里叶变换的导出

在4.1节的式(4.2)和图4.2中曾经看到，一个连续时间周期方波的傅里叶级数可以看成一个包络函数的采样值，并且随着这个方波周期的增大，这些样本变得愈来愈密。

这一性质就使人想到一个非周期信号 ${ \pmb x } ( t )$ 可以这样来表示，即首先产生一个周期信号 $\tilde { { \boldsymbol { x } } } \left( t \right)$ ，使 $\tilde { { \boldsymbol { x } } } \left( t \right)$ 在一个周期内等于 ${ \boldsymbol { x } } ( t )$ ，然后随着这个周期趋于无限大， $\bar { { \boldsymbol { x } } } \left( \mathbf { \boldsymbol { t } } \right)$ 就会在一个愈来愈大的时间间隔上等于 ${ \dot { \mathbf { \ b { x } } } } ( \mathbf { \ b { t } } )$ ，这样对 $\tilde { { \boldsymbol { x } } } \left( t \right)$ 的傅里叶级数表示也就收敛于 ${ \pmb x } ( t )$ 的傅里叶变换表示。在这一节，对离散时间非周期序列，为了建立它的傅里叶变换表示，将采用与在连续时间情况下完全类似的步骤进行。

考虑某一序列 ${ \pmb x } [ { \pmb n } ]$ ，它具有有限持续期；也就是说，对于某个整数 $N _ { \mathrm { I } }$ 和 $N _ { \tau }$ ，在 $- N _ { 1 } \leqslant n \leqslant N _ { 2 }$ 范围以外， $\pmb { x } \big [ \pmb { n } \big ] = \pmb { 0 } _ { \circ }$ 图5.1(a)示出这种类型的一个信号。由这个非周期信号可以构成一个周期序列 $\tilde { { \pmb x } } \left[ { \pmb n } \right]$ ，使得对 $\tilde { \boldsymbol { \mathscr { x } } } \left[ \mathcal { n } \right]$ 来说 $\pmb { x } [ \pmb { n } ]$ 是它的一个周期，如图5.1(b)所示。

1(b)所示。随着所选周期N的增大， $\tilde { \pmb { x } } \left[ \pmb { n } \right]$ 就在一个更长的时间间隔内与 ${ \pmb x } [ { \pmb n } ]$ 一样，而当 $N { \longrightarrow } \infty$ 时，对任意有限n值来说，有 ${ \tilde { \mathfrak { x } } } \left[ { \mathfrak { n } } \right] = { \mathfrak { x } } { \left[ { \mathfrak { n } } \right] }$ 0

现在来考虑 $\tilde { x } \left[ n \right]$ 的傅里叶级数表示式。由式(3.94)和式(3.95)有

$$
\tilde { x } [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{5.1}
$$

---

## 第 250 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { N } } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } )\tag{5.5}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } [ n ] = \frac { 1 } { 2 \pi } \sum _ { k = \langle N \rangle } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } \omega _ { 0 }\tag{5.7}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.1 （a）有限长序列 $\pmb { x } [ \pmb { n } ]$ ;(b) 由 ${ \dot { \pmb x } } [ { \pmb n } ]$ 构成的周期序列 $\tilde { x } \left[ \pi \right]$
Context: 因为在包括 $- N _ { \mathfrak { i } } \leqslant n \leqslant N _ { 2 }$ 区间的一个周期上 ${ \pmb x } [ { \pmb n } ] = \tilde { { \pmb x } } \left[ { \pmb n } \right]$ ，因此在式(5.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.4}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } \tilde { x } [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{5.2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } \tilde { x } [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{5.2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } [ n ] = \sum _ { k = \langle N \rangle } \frac { 1 } { N } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n }\tag{5.6}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = - N _ { 1 } } ^ { N _ { 2 } } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } = \frac { 1 } { N } \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{5.3}
$$

[图像描述] part02_1d1d5b01b247acdb939f2922c2eac7d9690a0342b4e0e5fb08f2e8227aa38548.jpg

周期脉冲串p(t)，在-ωs、0、ωs附近成组竖杆簇。

[图像描述] part02_6c6b504c8a47ed8fc1e20c920383ed8f7217a4e35bd04dab04351f025fa7d033.jpg

离散脉冲e[n]，中央小簇竖杆，横轴n。

2)中，求和区间就选在这个周期上，这样在式(5.2)的求和中就可用 ${ \pmb x } [ { \pmb n } ]$ 来代替 $\tilde { { \boldsymbol { x } } } \left[ { \boldsymbol { n } } \right]$ ，而得到

$$
a _ { k } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } \tilde { x } [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{5.2}
$$





因为在包括 $- N _ { \mathfrak { i } } \leqslant n \leqslant N _ { 2 }$ 区间的一个周期上 ${ \pmb x } [ { \pmb n } ] = \tilde { { \pmb x } } \left[ { \pmb n } \right]$ ，因此在式(5.2)中，求和区间就选在这个周期上，这样在式(5.

2)中，求和区间就选在这个周期上，这样在式(5.2)的求和中就可用 ${ \pmb x } [ { \pmb n } ]$ 来代替 $\tilde { { \boldsymbol { x } } } \left[ { \boldsymbol { n } } \right]$ ，而得到

$$
a _ { k } = \frac { 1 } { N } \sum _ { n = - N _ { 1 } } ^ { N _ { 2 } } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } = \frac { 1 } { N } \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{5.3}
$$

上式中已经考虑到在 $- N _ { 1 } \leqslant n \leqslant N _ { 2 }$ 区间以外， $\pmb { x } \big [ \pmb { n } \big ] = \pmb { 0 }$ 这一点。

现定义函数

$$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.4}
$$

可见这些系数 $\pmb { a } _ { k }$ 是正比于 $X ( { \bf e } ^ { \mathrm { j } \omega } )$ 的各样本值，即

$$
a _ { k } = { \frac { 1 } { N } } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } )\tag{5.5}
$$

其中 $\omega _ { 0 } = 2 \pi \mathcal { N }$ 用来表示频域中的样本间隔。将式(5.1)和式(5.5)组合在一起后得

$$
\tilde { x } [ n ] = \sum _ { k = \langle N \rangle } \frac { 1 } { N } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n }\tag{5.

6}
$$

因为 $\omega _ { 0 } = 2 \pi \mathcal { N }$ ，或写为 $1 / N = \omega _ { 0 } / 2 \pi$ ，所以式(5.6)又可写成

$$
\tilde { x } [ n ] = \frac { 1 } { 2 \pi } \sum _ { k = \langle N \rangle } X ( \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } \omega _ { 0 }\tag{5.7}
$$

与式(4.7)相同，随着N增加， $\pmb { \omega } _ { 0 }$ 减小，一旦 $N { \longrightarrow } \infty$ ，式(5.7)就过渡为一个积分。为了更清楚地看到这一点，把 $X ( \mathrm { { \bf ~ e } } ^ { \mathrm { { j } } \omega } ) \mathrm { { \bf ~ e } } ^ { \mathrm { { j } } \omega n }$ 画在图5.2中。根据式(5.

2中。根据式(5.4)， $X ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 对ω来说是周期的，周期为 $1 2 \pi ;$ 而 $\mathbf { e } ^ { \mathrm { j } \omega n }$ 也是以 $2 \pi$ 为周期的。所以，乘积 $X ( { \textbf { e } } ^ { \mathrm { j } \omega } ) { \textbf { e } } ^ { \mathrm { j } \omega n }$ 也一定是周期的。如图中所指出的，在式(5.7)求和中的每一项都代表了一个高为 $X ( \mathrm { ~ e ~ } ^ { \mathrm { j } k \omega _ { 0 } } ) \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n }$ ，宽为 $\omega _ { 0 }$ 的矩形面积。当 $\omega _ { 0 } {  } 0$ 时，这个求和式就演变为一个积分。再者，因为这个求和是在N个宽为 $\omega _ { 0 } = 2 \pi / N$ 的间隔内完成的，所以总的积分区间总是有一个2π的宽度。

因此，随着 $N { \longrightarrow } \infty$ ${ \tilde { x } } \left[ n \right] = x { \left[ n \right] }$ ，式(5.7)就变成

$$
x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega
$$

---

## 第 251 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.2 式(5.7)的图解说明
Context: $$
\left| X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } \right.\tag{5.9}
$$ 式(5.8)和式(5.9)是式(4.8)和式(4.9)在离散时间情况下所对应的关系。 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 称为离散时间傅里叶变换(discrete-timeFouriertransform)，这一对式子就是离散时间傅里叶变换对。式(5.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\overline { { x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \operatorname { e } ^ { \mathrm { j } \omega } ) \operatorname { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega } }\tag{5.8}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left| X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } \right.\tag{5.9}
$$

[图像描述] part02_7cedfe67d774031a2d756b00a3862e8d1c0d7ca6bf4904897ac07e47bcfa9fa1.jpg

频谱X(e^jω)，ω从-2π到2π起伏，0处主峰、π附近有标注。

式(5.8)是综合公式，而式(5.9)则是分析公式。在推导这些公式的过程中，可看出一个非周期序列是怎样被看成复指数信号的线性组合的。事实上，综合公式本身就是把序列 ${ \pmb x } [ { \pmb n } ]$ 作为一种复指数序列的线性组合来表示的，这些复指数序列在频率上是无限靠近的，其幅度是X $\left( \mathbf { e

其中，因为 $X ( { \mathrm { ~ e } } ^ { { \mathrm { j } } \omega } ) { \mathrm { e } } ^ { { \mathrm { j } } \omega n }$ 是周期的，周期为 $2 \pi ,$ ，因此积分区间可以取任何长度为2π的间隔。这样， $\begin{array} { l } { \circ } \\
 { . } \end{array}$ 就得到一对公式：

$$
\overline { { x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \operatorname { e } ^ { \mathrm { j } \omega } ) \operatorname { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega } }\tag{5.8}
$$

$$
\left| X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } \right.\tag{5.9}
$$



式(5.8)和式(5.9)是式(4.8)和式(4.9)在离散时间情况下所对应的关系。

式(5.8)和式(5.9)是式(4.8)和式(4.9)在离散时间情况下所对应的关系。 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 称为离散时间傅里叶变换(discrete-timeFouriertransform)，这一对式子就是离散时间傅里叶变换对。式(5.8)是综合公式，而式(5.9)则是分析公式。在推导这些公式的过程中，可看出一个非周期序列是怎样被看成复指数信号的线性组合的。事实上，综合公式本身就是把序列 ${ \pmb x } [ { \pmb n } ]$ 作为一种复指数序列的线性组合来表示的，这些复指数序列在频率上是无限靠近的，其幅度是X $\left( \mathbf { e } ^ { \mathbf { j } \omega } \right) \left( \mathrm { d } \omega / 2 \pi \right)$ 。

为此，与连续时间情况一样，傅里叶变换 $X ( \mathrm { { e } ^ { j \omega } } )$ 往往称为 $\boldsymbol { x } [ n ]$ 的频谱(spectrum)，因为它给出了这样的信息：${ \pmb x } [ { \pmb n } ]$ 是怎样由这些不同频率的复指数序列组成的。

值得提及的是，与连续时间情况一样，上述离散时间傅里叶变换的推导过程给我们在离散时间傅里叶级数和离散时间傅里叶变换之间提供了一种重要的关系。

特别是一个周期信号 $\tilde { { \boldsymbol { x } } } \left[ { \boldsymbol { n } } \right]$ 的傅里叶系数 $\pmb { a } _ { k }$ 可以用一个有限长序列 $\pmb { x } [ \pmb { n } ]$ 的傅里叶变换的等间隔样本来表示，这个 ${ \pmb x } [ { \pmb n } ]$ 就等于在一个周期上的 $\tilde { x } \left[ n \right]$ ，而在其余地方为零。这一点在实际的信号处理和傅里叶分析中极为重要，在习题5.41中将进一步给予讨论。

正如在推导过程中所表明的，离散时间傅里叶变换和连续时间情况相比具有许多类似之处。两者的主要差别在于离散时间变换 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的周期性和在综合公式中的有限积分区间。

这两者均来自这样一个事实(以前已经多次提到):在频率上相差2π的离散时间复指数信号是完全一样的。在3.6节已看到，对周期离散时间信号而言，这就意味着傅里叶级数系数也是周期的，并且傅里叶级数表示式是一个有限项的和式。对非周期信号而言，这就意味着 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 也是周期的(周期为$2 \pi )$ ，并且综合公式只涉及在一个频率区间内的积分，这个频率区间就是产生不同复指数信号的那个间隔，即任何 $2 \pi$ 长度的间隔。1.3.3节曾指出过 $\mathbf { e } ^ { \mathrm { i } \omega n }$ 作为 $\pmb { \omega }$ 函数的周期性的进一步结果是：${ \pmb \omega } = { \bf 0 }$ 和 $\scriptstyle { \omega = 2 }$ π都得出同一个信号。

因此，位于这些频率值或任何 $\mathbf { \pi }$ 偶数倍的 $\pmb { \omega }$ 附近都是慢变化的，从而都相应于低频率的信号；而靠近π的奇数倍的 $\pmb { \omega }$ ，在离散时间情况下都相应于高的频率。因此，在图5.3(a)中的信号 $x _ { 1 } \left[ n \right]$ [其傅里叶变换见图5.3(b)]的变化比图5.3(c)的信号 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ [其傅里叶变换见图5.3(d)]的变化要更慢一些。

---

## 第 252 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } a ^ { n } u [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = 0 } ^ { \infty } ( a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { n } = { \frac { 1 } { 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.4 例5.1 傅里叶变换的模和相位。(a) a>0;(b) a<0
Context: 230

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 图 5.4(a)示出了 ${ a > 0 }$ 时， $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的模和相位；图5.4(b)示出了 ${ \pmb a } < { \bf 0 }$ 时的模和相位。应该注意，图中所有这些函数都是周期为2π的周期函数。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 229

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a ^ { n } u [ n ] , \qquad \left| a \right| < 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: x } _ { 2 } \left[ { \pmb n } \right]$ [其傅里叶变换见图5.3(d)]的变化要更慢一些。 (a) (d) 图 5.3 （a) 离散时间信号 ${ \pmb x } _ { 1 } [ n ] ; ( { \bf b } ) ~ { \pmb x } _ { 1 } [ n ]$ 的傅里叶变换，注意 $X _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: } } $$ 图 5.4(a)示出了 ${ a > 0 }$ 时， $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的模和相位；图5.4(b)示出了 ${ \pmb a } < { \bf 0 }$ 时的模和相位。应该注意，图中所有这些函数都是周期为2π的周期函数。 图 5.4 例5.1 傅里叶变换的模和相位。(a) a>0;(b) a<0 例5.2 设 $$ x [ n ] = a ^ { | n

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ；图5.4(b)示出了 ${ \pmb a } < { \bf 0 }$ 时的模和相位。应该注意，图中所有这些函数都是周期为2π的周期函数。 图 5.4 例5.1 傅里叶变换的模和相位。(a) a>0;(b) a<0 例5.2 设 $$ x [ n ] = a ^ { | n | } , \qquad | a | < 1 $$ 该信号对于 $0 < a < 1$ 如图5.5(a)所示。它的傅里叶变换由式(5.9)可求出为 $$ \begin{ar

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 高的频率。因此，在图5.3(a)中的信号 $x _ { 1 } \left[ n \right]$ [其傅里叶变换见图5.3(b)]的变化比图5.3(c)的信号 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ [其傅里叶变换见图5.3(d)]的变化要更慢一些。 (a) (d) 图 5.3 （a) 离散时间信号 ${ \pmb x } _ { 1 } [ n ] ; ( { \bf b } ) ~ {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d) 图 5.3 （a) 离散时间信号 ${ \pmb x } _ { 1 } [ n ] ; ( { \bf b } ) ~ { \pmb x } _ { 1 } [ n ]$ 的傅里叶变换，注意 $X _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 集中在 ${ \pmb \omega } = { \bf 0 }$ $\pm 2 \pi ,

[图像描述] part02_1ece3481bfbe0fd2655908f1cc6e314e5a68564612a032265263c8e5c0129a25.jpg

频谱|X(e^jω)|，ω从-2π到2π，0处峰(1+α)、谷(1-α)呈周期起伏。

[图像描述] part02_842f0910b3f98ae414421b4f7d6f5229984a1005929886ee1c0dec5fc474ccff.jpg

离散序列x₂[n]，n=0处高正值杆、n=1处次高，两侧带小波动。

[图像描述] part02_a019b61a0476a1b0eafd99cf717d1668299f95a4fe2f593d091a1c9f93508898.jpg

频谱|X(e^jω)|，ω从-2π到2π呈双峰、0处为谷，标(1+α)、(1-α)。

[图像描述] part02_c42e5d4cc24c9c7d1b0d3dd04f92307f053d6d393030435194c67cda0acbbc8b.jpg

相位特性曲线，标arctan(ω/ωc)参考，ω从-2π到2π。

[图像描述] part02_d941a05e727fe848a10d6226bcfe5005f6c9cc68e7700970379ec5a3ce492da8.jpg

周期三角频谱Xc1(e^jω)，ω从-2π到2π呈尖三角脉冲序列。

[图像描述] part02_f1146a0ccb6da0ace211ea2fa9901913158e255dab06874fff187ebc5bcc60d1.jpg

周期频谱Xc2(e^jω)，ω从-2π到2π一排尖三角脉冲。

$ $\pm 4 \pi ,$ …附近；(c) 离散时间信 $\sharp \boldsymbol { x } _ { 2 } \left[ n \right] ; \left( \mathrm { \bf ~ d } \right) x _ { 2 } \left[ n \right]$ 的傅里叶变换，注意 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { i } \omega } \right)$ 集中在 ${ \bf \dot { \sigma } } ( \pmb { \omega } = \pmb { \Sigma } , \pmb 
Context: 5.1.

\pmb 
Context: 5.1.2 离散时间傅里叶变换举例

(a)







5.1.2 离散时间傅里叶变换举例

为了说明离散时间傅里叶变换，考虑下面几个例子。

例5.1 考虑信号

$$
x [ n ] = a ^ { n } u [ n ] , \qquad \left| a \right| < 1
$$

这时

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } a ^ { n } u [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = 0 } ^ { \infty } ( a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { n } = { \frac { 1 } { 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } } }
$$

图 5.4(a)示出了 ${ a > 0 }$ 时， $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的模和相位；图5.4(b)示出了 ${ \pmb a } < { \bf 0 }$ 时的模和相位。应该注意，图中所有这些函数都是周期为2π的周期函数。

图 5.4 例5.1 傅里叶变换的模和相位。(a) a>0;(b) a<0

---

## 第 253 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a ^ { | n | } , \qquad | a | < 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 在此情况下， $X ( \mathrm { { e } ^ { j \omega } } )$ 是实函数，对于 $\mathbf { 0 } < a < 1$ ，如图5.5(b)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = 0 } ^ { \infty } ( a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { n } + \sum _ { m = 1 } ^ { \infty } ( a \mathrm { e } ^ { \mathrm { j } \omega } ) ^ { m }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l c r } { { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \displaystyle \frac { 1 } { 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } } + \frac { a \mathrm { e } ^ { \mathrm { j } \omega } } { 1 - a \mathrm { e } ^ { \mathrm { j } \omega } } } } \\
 { { = \displaystyle \frac { 1 - a ^ { 2 } } { 1 - 2 a \cos \omega + a ^ { 2 } } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { \qquad | n | \leqslant N _ { \mathrm { I } } } \\
 { 0 , } & { \qquad | n | > N _ { \mathrm { I } } } \end{array} } \right.\tag{5.10}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \cal X } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } a ^ { \mathrm { | } n \mathrm { | } } \mathrm { e } ^ { - \mathrm { j } \omega n } } } \\
 { { \displaystyle ~ = \sum _ { n = 0 } ^ { \infty } a ^ { n } \mathrm { e } ^ { - \mathrm { j } \omega n } + \sum _ { n = - \infty } ^ { - 1 } a ^ { - n } \mathrm { e } ^ { - \mathrm { j } \omega n } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = \sum _ { n = - N _ { 1 } } ^ { N _ { 1 } } { { \mathrm { e } } ^ { - { \mathrm { j } } \omega n } }\tag{5.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.5 (a)例5.2 中的信号 $\pmb { x } [ \pmb { n } ] = \pmb { a } ^ { \mathrm { i } \pmb { n } \pmb { l } }$ ;(b) 它的傅里叶变换 $( 0 < a < 1 )$
Context: 例5.3 考虑下列矩形脉冲序列

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = { \frac { \sin \omega \left( N _ { 1 } + { \frac { 1 } { 2 } } \right) } { \sin ( \omega / 2 ) } }\tag{5.12}
$$

[图像描述] part02_0b55f618e690e671b94647f8304d18b0bdf1c0c1707a006709ad3381d55eb48e.jpg

离散频谱s[n]，n=0中央高杆簇向两侧递减呈三角包络。

[图像描述] part02_fbdd6ae083b82dd9070d7b4fb8e3cb4a017acb04f0cd12b7dd2cd9a11b53831b.jpg

频谱X(e^jω)，在-2π、0、2π处尖峰并标包络参数。

例5.2 设

$$
x [ n ] = a ^ { | n | } , \qquad | a | < 1
$$

该信号对于 $0 < a < 1$ 如图5.5(a)所示。它的傅里叶变换由式(5.9)可求出为

$$
\begin{array} { l } { { \displaystyle { \cal X } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } a ^ { \mathrm { | } n \mathrm { | } } \mathrm { e } ^ { - \mathrm { j } \omega n } } } \\
 { { \displaystyle ~ = \sum _ { n = 0 } ^ { \infty } a ^ { n } \mathrm { e } ^ { - \mathrm { j } \omega n } + \sum _ { n = - \infty } ^ { - 1 } a ^ { - n } \mathrm { e } ^ { - \mathrm { j } \omega n } } } \end{array}
$$

在上式第二个求和式中，以 $m = - n$ 置换，可得

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = 0 } ^ { \infty } ( a \mathrm { e } ^ { - \mathrm { j

( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = 0 } ^ { \infty } ( a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { n } + \sum _ { m = 1 } ^ { \infty } ( a \mathrm { e } ^ { \mathrm { j } \omega } ) ^ { m }
$$

这两个求和式都是无穷几何级数，可以用闭式表示为

$$
\begin{array} { l c r } { { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \displaystyle \frac { 1 } { 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } } + \frac { a \mathrm { e } ^ { \mathrm { j } \omega } } { 1 - a \mathrm { e } ^ { \mathrm { j } \omega } } } } \\
 { { = \displaystyle \frac { 1 - a ^ { 2 } } { 1 - 2 a \cos \omega + a ^ { 2 } } } } \end{array}
$$

在此情况下， $X ( \mathrm { { e } ^ { j \omega } } )$ 是实函数，对于 $\mathbf { 0 } < a < 1$ ，如图5.5(b)所示。





例5.

\mathrm { { e } ^ { j \omega } } )$ 是实函数，对于 $\mathbf { 0 } < a < 1$ ，如图5.5(b)所示。





例5.3 考虑下列矩形脉冲序列

$$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { \qquad | n | \leqslant N _ { \mathrm { I } } } \\
 { 0 , } & { \qquad | n | > N _ { \mathrm { I } } } \end{array} } \right.\tag{5.10}
$$

图 5.6(a)示出 $N _ { 1 } = 2$ 时的 $\pmb { x } [ \pmb { n } ]$ ，这时

$$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = \sum _ { n = - N _ { 1 } } ^ { N _ { 1 } } { { \mathrm { e } } ^ { - { \mathrm { j } } \omega n } }\tag{5.11}
$$

利用在例3.12中求式(3.

11}
$$

利用在例3.12中求式(3.104)时使用过的类似计算，可得

$$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = { \frac { \sin \omega \left( N _ { 1 } + { \frac { 1 } { 2 } } \right) } { \sin ( \omega / 2 ) } }\tag{5.12}
$$

$N _ { 1 } = 2$ 时的 $X ( \mathrm { { e } ^ { j \omega } ) }$ 如图5.6(b)所示。式(5.12)的函数是sinc函数在离散时间情况下所对应的形式(见例4.4)。这两个函数之间最重要的差别就是式(5.12)的函数是周期的，周期为 $2 \pi ,$ 而 sinc函数是非周期的。

---

## 第 254 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } < \infty\tag{5.14}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.6(a)例5.3在 $N _ { 1 } = 2$ 时的矩形脉冲序列；(b)对应的傅里叶变换
Context: 231 5.1.3 关于离散时间傅里叶变换的收敛问题

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \hat { x } } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { - W } ^ { W } X ( \mathrm { e } ^ { { \mathrm { j } } \omega } ) \mathrm { e } ^ { { \mathrm { j } } \omega n } \mathrm { d } \omega\tag{5.15}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } \left| x [ n ] \right| < \infty\tag{5.13}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \delta [ n ]
$$

图5.6(a)例5.3在 $N _ { 1 } = 2$ 时的矩形脉冲序列；(b)对应的傅里叶变换

5.1.3 关于离散时间傅里叶变换的收敛问题

尽管以上讨论都是假设 ${ \pmb x } \left[ { \pmb n } \right]$ 是任意的，但属有限长情况下得到的结论，但是式(5.8)和式(5.9)对极为广泛的一类无限长序列(例如例5.1和例5.2中的信号)也是成立的。在信号为无限长的情况下，还必须考虑分析公式(5.9)中无穷项求和的收敛问题。保证这个和式收敛而对$\pmb { x } [ \pmb { n } ]$ 所加的条件是与连续时间傅里叶变换的收敛条件直接相对应的①。

如果 ${ \pmb x } [ { \pmb n } ]$ 是绝对可和的，即

$$
\sum _ { n = - \infty } ^ { + \infty } \left| x [ n ] \right| < \infty\tag{5.13}
$$

或者，如果这个序列的能量是有限的，即

$$
\sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } < \infty\tag{5.14}
$$

那么，式(5.9)就一定收敛。

与分析公式(5.9)的情况相比，综合公式(5.8)的积分是在一个有限的积分区间内进行的，因此一般不存在收敛问题。这一点与离散时间傅里叶级数综合公式(3.94)的情况非常相像，在那里由于只涉及一个有限项和式，所以也就没有任何收敛问题存在。

94)的情况非常相像，在那里由于只涉及一个有限项和式，所以也就没有任何收敛问题存在。特别是，若用在频率范围为$| _ { \omega } | \leqslant \mathbb { W }$ 的复指数信号的积分来近似一个非周期信号 ${ \pmb x } [ { \pmb n } ]$ ，即

$$
{ \hat { x } } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { - W } ^ { W } X ( \mathrm { e } ^ { { \mathrm { j } } \omega } ) \mathrm { e } ^ { { \mathrm { j } } \omega n } \mathrm { d } \omega\tag{5.15}
$$

那么，若 $\mathbb { W } = \pi$ ，则有 ${ \hat { x } } [ n ] = x [ n ]$ 。因此，正如图3.18所示，在求离散时间傅里叶变换综合公式时，看不到任何类似于吉伯斯现象的行为存在！这一点可用下例来说明。

例5.

这一点可用下例来说明。

例5.4 令 ${ \pmb x } [ { \pmb n } ]$ 是一单位脉冲序列，即

$$
x [ n ] = \delta [ n ]
$$

这时由分析公式(5.9)极易求得

① 关于离散时间傅里叶变换收敛问题的讨论，可参阅 A. V. Oppenheim 和 R. W. Schafer 所著 Discrete-Time Signal Processing(Englewood Cliffs, NJ: Prentice-Hall, Inc. , 1989), 以及 L. R. Rabiner 和 B. Gold 所著 Theory and Application of DigitalSignal Processing(Englewood Cliffs, NJ: Prentice-Hall, Inc. , 1975)。

---

## 第 255 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: \hat { x } } [ n ]$ 的振荡频率就增加，这一点很像在连续时间情况下所观察到的；但是，另一方面，与连续时间情况相反，这些振荡的幅度相对于 $\hat { \pmb { x } } [ 0 ]$ 的幅度来说，则随着W的增大而减小，直至 $W = \pi \Theta$ ，这些振荡完全消失。 (d) ![](images/part02_c747c5c4557a519e0b6252fe09c8e5a48ab65a507a7b20ed04cf

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _981e2bb81d480e880669b1f0b6fa32af52652bfc50b91dae5e86f9cba63c25cb.jpg) 图 5.7 利用 $| { \boldsymbol { \omega } } | \leqslant \mathbb { W }$ 范围内

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: b { x } } [ 0 ]$ 的幅度来说，则随着W的增大而减小，直至 $W = \pi \Theta$ ，这些振荡完全消失。 (d) ![](images/part02_ce8194574f509d1ba2bdf8d9b671ecf017b0dec4ca19de1e2ae9

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: 对应于几个不同的W值， ${ \hat { x } } [ n ]$ 图示于图5.7中。由图可见，当W增加时，近似式 ${ \hat { x } } [ n ]$ 的振荡频率就增加，这一点很像在连续时间情况下所观察到的；但是，另一方面，与连续时间情况相反，这些振荡的幅度相对于 $\hat { \pmb { x } } [ 0 ]$ 的幅度来说，则随着W的增大而减小，直至 $W = \pi \Theta$ ，这些振荡完全消失。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \mathsf { e } } ^ { \mathsf { j } \omega _ { 0 } n }\tag{5.17}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _026d2a999a1d8db6a729b674e5f6e3409b21c9bdc173bf51acbc106754553a87.jpg) 图 5.7 利用 $| { \boldsymbol { \omega } } | \leqslant \mathbb { W }$ 范围内的复指数信号，按式(5.16)得到的一个近似单位脉冲序列。(a) $W = \pi / 4$ i(b) $\mathbb { W } = 3 \pi / 8$ ;(c) $W =

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.7 利用 $| { \boldsymbol { \omega } } | \leqslant \mathbb { W }$ 范围内的复指数信号，按式(5.16)得到的一个近似单位脉冲序列。(a) $W = \pi / 4$ i(b) $\mathbb { W } = 3 \pi / 8$ ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \hat { x } } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { - W } ^ { w } \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = { \frac { \sin W n } { \pi n } }\tag{5.16}
$$

[图像描述] part02_026d2a999a1d8db6a729b674e5f6e3409b21c9bdc173bf51acbc106754553a87.jpg

序列x̂[n]，标注W=3π/8，n=0附近有小簇竖杆。

[图像描述] part02_3bd02d1a09f0c37607f1acf966bfd13bdb7cb3580832eff07af7e9215d539b5a.jpg

离散频谱x̂[n]，W=3π/4，n=0处高度3/4竖杆及邻近小杆。

[图像描述] part02_4174bc3335db8b51623162c0f1fb96eea49abd7e5f960405b53edb0587946b9a.jpg

离散频谱x̂[n]，W=π/2，n=0处高1/2竖杆及邻近小杆。

[图像描述] part02_c747c5c4557a519e0b6252fe09c8e5a48ab65a507a7b20ed04cf1a0cf502f431.jpg

离散频谱x̂[n]，W=7π/8，n=0处高2/3竖杆及邻近小杆。

16)得到的一个近似单位脉冲序列。(a) $W = \pi / 4$ i(b) $\mathbb { W } = 3 \pi / 8$ ;(c) $W = \pi 2$ ;(d) $W = 3 \pi / 4$ ;(e) $W = 7 \pi / 8$ ;

(c) $W = \pi 2$ ;(d) $W = 3 \pi / 4$ ;(e) $W = 7 \pi / 8$ ;(f) ${ \pmb W } = \pmb { \pi } _ { \circ }$ 应注意： $\boldsymbol { \mathbb { W } } = \pi \boldsymbol { \mathbb { H } } \cdot \boldsymbol { \hat { \mathbb { x } } } \left[ \boldsymbol { n } \right] = \delta \left[ \boldsymbol { n } \right]$
Context: 5.

2 周期信号的傅里叶变换

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 1
$$

这就是说，与连续时间情况一样，单位脉冲序列的傅里叶变换在所有频率上都是相等的。如果将式(5.15)用到这个例子中来，就得到

$$
{ \hat { x } } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { - W } ^ { w } \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = { \frac { \sin W n } { \pi n } }\tag{5.16}
$$

对应于几个不同的W值， ${ \hat { x } } [ n ]$ 图示于图5.7中。

16}
$$

对应于几个不同的W值， ${ \hat { x } } [ n ]$ 图示于图5.7中。由图可见，当W增加时，近似式 ${ \hat { x } } [ n ]$ 的振荡频率就增加，这一点很像在连续时间情况下所观察到的；但是，另一方面，与连续时间情况相反，这些振荡的幅度相对于 $\hat { \pmb { x } } [ 0 ]$ 的幅度来说，则随着W的增大而减小，直至 $W = \pi \Theta$ ，这些振荡完全消失。

(d)









图 5.7 利用 $| { \boldsymbol { \omega } } | \leqslant \mathbb { W }$ 范围内的复指数信号，按式(5.16)得到的一个近似单位脉冲序列。(a) $W = \pi / 4$ i(b) $\mathbb { W } = 3 \pi / 8$ ;(c) $W = \pi 2$ ;(d) $W = 3 \pi / 4$ ;(e) $W = 7 \pi / 8$ ;

(c) $W = \pi 2$ ;(d) $W = 3 \pi / 4$ ;(e) $W = 7 \pi / 8$ ;(f) ${ \pmb W } = \pmb { \pi } _ { \circ }$ 应注意： $\boldsymbol { \mathbb { W } } = \pi \boldsymbol { \mathbb { H } } \cdot \boldsymbol { \hat { \mathbb { x } } } \left[ \boldsymbol { n } \right] = \delta \left[ \boldsymbol { n } \right]$

5.2 周期信号的傅里叶变换

与连续时间情况下相同，利用把一个周期信号的变换表示成频域中的冲激串的办法，就可以把离散时间周期信号也归并到离散时间傅里叶变换的范畴中。为了导出这种表示的形式，考虑如下信号：

$$
x [ n ] = { \mathsf { e } } ^ { \mathsf { j } \omega _ { 0 } n }\tag{5.

17}
$$

在连续时间情况下，已经看到 $\mathbf { e } ^ { \mathrm { i } \omega _ { 0 } t }$ 的傅里叶变换就是在 $\pmb { \omega } = \pmb { \omega } _ { 0 }$ 处的冲激。因此，可以期望对离散时间情况下的式(5.17)的变换，或许会有相同的结果。然而，离散时间傅里叶变换对ω来说必须是周期的，周期为 $2 \pi _ { \mathrm { o } }$ 由此可以想到，式 $( 5 . 1 7 ) x [ n ]$ 的傅里叶变换应该是在 $\omega _ { 0 } , \omega _ { 0 } \pm 2 \pi , \omega _ { 0 }$ $\pm 4 \pi ,$ …等处的冲激。事实上， $x [ n ]$ 的傅里叶变换正是如下冲激串：

---

## 第 256 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { l = - \infty } ^ { + \infty } 2 \pi \delta ( \omega - \omega _ { 0 } - 2 \pi l )\tag{5.18}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 2 \pi } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega \ = \ \mathrm { e } ^ { \mathrm { j } ( \omega _ { 0 } + 2 \pi r ) n } \ = \ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + a _ { 2 } \mathrm { e } ^ { \mathrm { j } 2 ( 2 \pi / N ) n } + \cdot \cdot \cdot + a _ { N - 1 } \mathrm { e } ^ { \mathrm { j } ( N - 1 ) ( 2 \pi / N ) n }\tag{5.21}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{5.19}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 2 \pi } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { 2 \pi } \sum _ { l = - \infty } ^ { + \infty } 2 \pi \delta ( \omega - \omega _ { 0 } - 2 \pi l ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = - \infty } ^ { + \infty } 2 \pi a _ { k } \delta \left( \omega - \frac { 2 \pi k } { N } \right)\tag{5.20}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.

sk, 1lib.sk, z-l.pdf: 图5.8 $\pmb { x } \left[ \pmb { n } \right] = \mathbf { e } ^ { \mathrm { i } \omega _ { 0 } n }$ 的傅里叶变换
Context: $$
\frac { 1 } { 2 \pi } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega \ = \ \mathrm { e } ^ { \mathrm { j } ( \omega _ { 0 } + 2 \pi r ) n } \ = \ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n }
$$ 现在考虑一个周期序列 $\boldsymbol { x } [ n ]$ ，周期为N，其傅里叶级数为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { l = - \infty } ^ { + \infty } 2 \pi \delta ( \omega - \omega _ { 0 } - 2 \pi l )\tag{5.18}
$$

如图5.8所示。为了验证该式，必须求出式(5.18)的逆变换。现将式(5.18)代入综合公式(5.8)得

$$
\frac { 1 } { 2 \pi } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { 2 \pi } \sum _ { l = - \infty } ^ { + \infty } 2 \pi \delta ( \omega - \omega _ { 0 } - 2 \pi l ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega
$$

注意，在任意一个长度为2π的积分区间内，在式(5.

18)的和式中真正包括的只有一个冲激，因此，如果所选的积分区间包含在 $\omega _ { 0 } + 2 \pi r$ 处的冲激，那么

$$
\frac { 1 } { 2 \pi } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega \ = \ \mathrm { e } ^ { \mathrm { j } ( \omega _ { 0 } + 2 \pi r ) n } \ = \ \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n }
$$

图5.8 $\pmb { x } \left[ \pmb { n } \right] = \mathbf { e } ^ { \mathrm { i } \omega _ { 0 } n }$ 的傅里叶变换

现在考虑一个周期序列 $\boldsymbol { x } [ n ]$ ，周期为N，其傅里叶级数为

$$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{5.

19}
$$

这时，傅里叶变换就是

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = - \infty } ^ { + \infty } 2 \pi a _ { k } \delta \left( \omega - \frac { 2 \pi k } { N } \right)\tag{5.20}
$$

这样，一个周期信号的傅里叶变换就能直接从它的傅里叶系数得到。

为了证明式(5.20)是对的，只要注意到式(5.19)的 ${ \pmb x } [ { \pmb n } ]$ 是式(5.17)这类信号的线性组合，因此 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换也一定是式(5.18)这类变换形式的线性组合。特别是，假设选取式(5.19)的求和区间为 $k = 0 , 1 , \cdots ,

18)这类变换形式的线性组合。特别是，假设选取式(5.19)的求和区间为 $k = 0 , 1 , \cdots , N - 1$ ，则有

$$
x [ n ] = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + a _ { 2 } \mathrm { e } ^ { \mathrm { j } 2 ( 2 \pi / N ) n } + \cdot \cdot \cdot + a _ { N - 1 } \mathrm { e } ^ { \mathrm { j } ( N - 1 ) ( 2 \pi / N ) n }\tag{5.21}
$$

${ \pmb x } [ { \pmb n } ]$ 就是如式(5.17)所示信号的线性组合，其中 $\omega _ { 0 } = 0$ ${ 2 \pi } / N$ ，4 $\pm \pi / N$ , …, $(  { N - 1 } ) 2 \pi / { N } _ { \circ }$ 所得到的傅里叶变换如图5.9所示。在图5.9(a)中示出式(5.

9所示。在图5.9(a)中示出式(5.21)右边第一项的傅里叶变换：常数序列 $a _ { 0 } = a _ { 0 } \mathbf { e } ^ { \mathrm { i } 0 n }$ 的傅里叶变换，按式(5.18)，就是 $\omega _ { 0 } = 0$ ，每个冲激的大小为 $2 \pi a _ { 0 }$ 的周期冲激串。再者，由第4章的讨论可知，这些傅里叶系数 ${ \pmb a } _ { { \pmb k } }$ 都是周期的，周期为 $N .$ ，所以有$2 \pi a _ { 0 } = 2 \pi a _ { N } = 2 \pi a _ { \scriptscriptstyle  { - N o } }$ 图 5.9(b)是式(5.21)中第二项的傅里叶变换，这里再次应用式(5.18)的结果，并且有 $2 \pi a _ { 1 } = 2 \pi a _ { N + 1 } = 2 \pi a _ { - N + 1 } \circ$ 类似地，图5.

9(c)是最后一项的傅里叶变换。最后，图 5.9(d)就是整个 $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 。应该注意，由于 $\pmb { a } _ { k }$ 的周期性， $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 就能看成发生在基波频率$2 \pi / N$ 的整倍数频率上的一串冲激，位于 $\omega = 2 \pi k / N$ 处的冲激面积是 $2 \pi a _ { k }$ 。这就是式(5.20)所表达的意思。

---

## 第 257 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \cos \omega _ { 0 } n = { \frac { 1 } { 2 } } \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } n } , \qquad \omega _ { 0 } = { \frac { 2 \pi } { 5 } }\tag{5.22}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: mega = 2 \pi k / N$ 处的冲激面积是 $2 \pi a _ { k }$ 。这就是式(5.20)所表达的意思。 (b) (d) 图5.9 一个离散时间周期信号的傅里叶变换。(a) 式(5.21)右边第一项的傅里叶变换；(b)式(5.21)第二项的傅里叶变换；(c)式(5.21)最后一项的傅里叶变换；(d)式(5.21)中 $x \left[ n \right]$ 的傅里叶变换 例5.5 考虑周期信号 $$ x [ n ] =

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.10 $\boldsymbol { x } \left[ \boldsymbol { n } \right] = \cos { \omega _ { 0 } \boldsymbol { n } }$ 的离散时间傅里叶变换
Context: $X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 以2π为周期重复，如图5.10所示。 第5 章 离散时间傅里叶变换

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d) 图5.9 一个离散时间周期信号的傅里叶变换。(a) 式(5.21)右边第一项的傅里叶变换；(b)式(5.21)第二项的傅里叶变换；(c)式(5.21)最后一项的傅里叶变换；(d)式(5.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \pi \delta \bigg ( \omega - \frac { 2 \pi } { 5 } \bigg ) + \pi \delta \bigg ( \omega + \frac { 2 \pi } { 5 } \bigg ) , \qquad - \pi \leqslant \omega < \pi\tag{5.24}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: f { \vec { e } } ^ { \mathrm { j } \omega } )$ 就能看成发生在基波频率$2 \pi / N$ 的整倍数频率上的一串冲激，位于 $\omega = 2 \pi k / N$ 处的冲激面积是 $2 \pi a _ { k }$ 。这就是式(5.20)所表达的意思。 (b) (d) 图5.9 一个离散时间周期信号的傅里叶变换。(a) 式(5.21)右边第一项的傅里叶变换；(b)式(5.21)第二项的傅里叶变

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { l = - \infty } ^ { + \infty } \pi \delta \left( \omega - \frac { 2 \pi } { 5 } - 2 \pi l \right) + \sum _ { l = - \infty } ^ { + \infty } \pi \delta \left( \omega + \frac { 2 \pi } { 5 } - 2 \pi l \right)\tag{5.23}
$$

[图像描述] part02_1da4e4f5a5f1437c4d06c58b1675e31723d64f38fb30d0b5e4fd55e30cb0db40.jpg

时域移位示意，标注(t-n1T-T0)、(τ/T0)、(t-n2T)等区间划分。

[图像描述] part02_bbb04d939e3ea3743cac8190e3a49ecfaec9c8d67f0fff694bce2a8c45411784.jpg

周期冲激串示意，标2π/T、2πn等冲激位置。

21)第二项的傅里叶变换；(c)式(5.21)最后一项的傅里叶变换；(d)式(5.21)中 $x \left[ n \right]$ 的傅里叶变换
Context: 例5.5 考虑周期信号

(b)





(d)
图5.9 一个离散时间周期信号的傅里叶变换。(a) 式(5.21)右边第一项的傅里叶变换；(b)式(5.21)第二项的傅里叶变换；(c)式(5.21)最后一项的傅里叶变换；(d)式(5.21)中 $x \left[ n \right]$ 的傅里叶变换

例5.5 考虑周期信号

$$
x [ n ] = \cos \omega _ { 0 } n = { \frac { 1 } { 2 } } \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega _ { 0 } n } , \qquad \omega _ { 0 } = { \frac { 2 \pi } { 5 } }\tag{5.22}
$$

根据式(5.

\qquad \omega _ { 0 } = { \frac { 2 \pi } { 5 } }\tag{5.22}
$$

根据式(5.18)，可立即写出

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { l = - \infty } ^ { + \infty } \pi \delta \left( \omega - \frac { 2 \pi } { 5 } - 2 \pi l \right) + \sum _ { l = - \infty } ^ { + \infty } \pi \delta \left( \omega + \frac { 2 \pi } { 5 } - 2 \pi l \right)\tag{5.23}
$$

也就是

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \pi \delta \bigg ( \omega - \frac { 2 \pi } { 5 } \bigg ) + \pi \delta \bigg ( \omega + \frac { 2 \pi } { 5 } \bigg ) , \qquad - \pi \leqslant \omega < \pi\tag{5.24}
$$

$X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 以2π为周期重复，如图5.10所示。

图5.

24}
$$

$X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 以2π为周期重复，如图5.10所示。

图5.10 $\boldsymbol { x } \left[ \boldsymbol { n } \right] = \cos { \omega _ { 0 } \boldsymbol { n } }$ 的离散时间傅里叶变换

---

## 第 258 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 2 \pi } { N } \sum _ { k = - \infty } ^ { + \infty } \delta \left( \omega - \frac { 2 \pi k } { N } \right)\tag{5.27}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { N } } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { N } }\tag{5.26}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } \delta [ n - k N ]\tag{5.25}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \mathcal { F } \{ x [ n ] \} } \\
 { x [ n ] = \mathcal { F } ^ { - 1 } \{ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \} } \\
 { x [ n ] \xleftarrow { \mathcal { F } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.11(a) 离散时间周期冲激串；(b)（a)的傅里叶变换
Context: 如图5.11(b)所示。 5.3 离散时间傅里叶变换性质

例5.6 与例4.8的周期冲激串相对应的离散时间冲激串是序列

$$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } \delta [ n - k N ]\tag{5.25}
$$

如图5.11(a)所示。这个信号的傅里叶级数系数能由式(3.95)直接算出来为

$$
a _ { k } = { \frac { 1 } { N } } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

选取求和区间为 $0 \leqslant n \leqslant N - 1$ ，有

$$
a _ { k } = { \frac { 1 } { N } }\tag{5.26}
$$

利用式(5.26)和式(5.

26}
$$

利用式(5.26)和式(5.20)，该信号的傅里叶变换就能表示为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 2 \pi } { N } \sum _ { k = - \infty } ^ { + \infty } \delta \left( \omega - \frac { 2 \pi k } { N } \right)\tag{5.27}
$$

如图5.11(b)所示。

图5.11(a) 离散时间周期冲激串；(b)（a)的傅里叶变换

5.3 离散时间傅里叶变换性质

与连续时间傅里叶变换一样，离散时间傅里叶变换的各种性质也提供了对变换本质的进一步了解，同时往往在简化一个信号的正变换和逆变换的求取上是很有用的。这一节及下面两节将考虑这些性质，并将这些性质简明扼要地综合于表5.1中。将表5.1和表4.

这一节及下面两节将考虑这些性质，并将这些性质简明扼要地综合于表5.1中。将表5.1和表4.1进行比较就会发现，连续时间和离散时傅里叶变换性质之间所呈现出的相似和差别。若某一性质的推导及陈述基本上与连续时间情况下的一样，则从简。同时，由于傅里叶级数和傅里叶变换之间的紧密关系，因此就将傅里叶变换的很多性质直接移至离散时间傅里叶级数的相应性质中。这些性质已经列于表3.2中，并在3.7节简要讨论过。

在以下的讨论中，与4.

这些性质已经列于表3.2中，并在3.7节简要讨论过。

在以下的讨论中，与4.3节一样，采用如下符号来表明一个信号及其傅里叶变换的一对关系，即

$$
\begin{array} { r } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \mathcal { F } \{ x [ n ] \} } \\
 { x [ n ] = \mathcal { F } ^ { - 1 } \{ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \} } \\
 { x [ n ] \xleftarrow { \mathcal { F } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } \end{array}
$$

---

## 第 259 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X _ { 1 } ( \mathbf { e } ^ { \ j \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { \mathrm { h p } } ( \mathrm { e } ^ { \mathrm { \it j \omega } } ) = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { \scriptsize { j } } ( \omega - \pi ) } )\tag{5.32}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } x [ n ] \longleftrightarrow { X ( \mathrm { e } ^ { \mathrm { j } ( \omega - \omega _ { 0 } ) } ) } }\tag{5.31}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X ( \mathbf { e } ^ { { \mathrm { j } } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { a x _ { 1 } [ n ] + b x _ { 2 } [ n ] \longleftrightarrow a X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) + b X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.29}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { \mathrm { h p } } ( \mathrm { e } ^ { \mathrm { \it j \omega } } ) = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { \scriptsize { j } } ( \omega - \pi ) } )\tag{5.32}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \boxed { x [ n - n _ { 0 } ] \longleftrightarrow \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } \end{array}\tag{5.30}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } [ n ] \longleftrightarrow X _ { 2 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { X ( \mathrm { e } ^ { \mathrm { i } ( \omega + 2 \pi ) } ) = X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.28}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.12(a)某一低通滤波器的频率响应；(b)将(a)的频率响应频移半个周期 $\omega = \pi$ 得到一高通滤波器的频率响应
Context: 第5 章 离散时间傅里叶变换

[图像描述] part02_7fd3effb188d3790e12a8042180c833b96121ea17169fef2d659b68da465a5bd.jpg

矩形频谱H₁₃(e^jω)，在-2π、-ω0、0附近2ω0、2π处有矩形块。

5.3.1 离散时间傅里叶变换的周期性

正如5.1节所讨论的，离散时间傅里叶变换对 $\pmb { \omega }$ 来说总是周期的，其周期为 $2 \pi$ ，即

$$
\boxed { X ( \mathrm { e } ^ { \mathrm { i } ( \omega + 2 \pi ) } ) = X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.28}
$$

这一点与连续时间傅里叶变换是不同的，一般来说，后者不是周期的。

5.3.

28}
$$

这一点与连续时间傅里叶变换是不同的，一般来说，后者不是周期的。

5.3.2 线性性质

若

$$
x _ { 1 } [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X _ { 1 } ( \mathbf { e } ^ { \ j \omega } )
$$

且

则

$$
x _ { 2 } [ n ] \longleftrightarrow X _ { 2 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

$$
\boxed { a x _ { 1 } [ n ] + b x _ { 2 } [ n ] \longleftrightarrow a X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) + b X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.29}
$$

5.3.

29}
$$

5.3.3 时移与频移性质

若

$$
x [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X ( \mathbf { e } ^ { { \mathrm { j } } \omega } )
$$

则

$$
\begin{array} { r } { \boxed { x [ n - n _ { 0 } ] \longleftrightarrow \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } \end{array}\tag{5.30}
$$

和

$$
\boxed { \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } x [ n ] \longleftrightarrow { X ( \mathrm { e } ^ { \mathrm { j } ( \omega - \omega _ { 0 } ) } ) } }\tag{5.31}
$$

将 $\pmb { x } \big [ \pmb { n } - \pmb { n } _ { 0 } \big ]$ 直接代入分析公式(5.9)即可得到式(5.30)，而将 $X ( \mathrm { ~ e ^ { j ( \omega - \omega _ { 0 } ) } ~ } )$ 代人综合公式(5.8)即可导出式(5.31)。

8)即可导出式(5.31)。

作为离散时间傅里叶变换周期性和频移性质的一个结果，就是在理想低通和理想高通离散时间滤波器之间存在的一种特别关系。

例5.7 图5.12(a)示出一个截止频率为 $\omega _ { c }$ 的低通滤波器的频率响应 $H _ { \mathrm { i p } } ( \mathrm { e } ^ { \mathrm { i } \omega } )$ ，而图5.12(b)则是将 $H _ { \mathrm { l p } } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right)$ 频移半个周期(即π)后的 $H _ { \mathrm { l p } } ( \mathbf { e } ^ { \mathrm { j } ( \omega - \pi ) } )$ 。因为在离散时间情况下，高频集中在π(或π的奇数倍)附近，所以图5.

因为在离散时间情况下，高频集中在π(或π的奇数倍)附近，所以图5.12(b)所示特性就是一个截止频率为 $\pi - \omega _ { c }$ 的理想高通滤波器，也即

$$
H _ { \mathrm { h p } } ( \mathrm { e } ^ { \mathrm { \it j \omega } } ) = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { \scriptsize { j } } ( \omega - \pi ) } )\tag{5.32}
$$



图5.12(a)某一低通滤波器的频率响应；(b)将(a)的频率响应频移半个周期 $\omega = \pi$ 得到一高通滤波器的频率响应

---

## 第 260 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \longleftrightarrow X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { g [ n ] = \delta [ n ] \overset { \mathcal { F } } { \longleftrightarrow } G ( \mathrm { e } ^ { j \omega } ) = 1 } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left[ \sum _ { m = - \infty } ^ { n } x [ m ] \stackrel { \mathcal { I } } { \longleftrightarrow } \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi X ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi k ) \right]\tag{5.39}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x [ n ] - x [ n - 1 ] \longleftrightarrow ( 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.37}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x ^ { * } [ n ] \longleftrightarrow X ^ { * } ( \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.35}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathcal { Z } } \nu \{ x [ n ] \} \longleftrightarrow { \mathcal { R } } e \{ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
O d \{ x [ n ] \} \longleftrightarrow \mathrm { j } I m \{ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
= ( - 1 ) ^ { n } h _ { 1 _ { \mathsf { P } } } [ n ]\tag{5.34}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { m = - \infty } ^ { n } x [ m ]\tag{5.38}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = X ^ { * } ( \mathrm { e } ^ { - \mathrm { j } \omega } ) \qquad x [ n ] \rlap / \lambda \mathrm { \lrcorner } \overrightarrow { \lambda \mathrm { \bf E } } \mathrm { \llcorner } \overleftarrow { \mathrm { i } \Xi } }\tag{5.36}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { \mathrm { h p } } [ n ] = \mathrm { e } ^ { \mathrm { j } \pi n } h _ { \mathrm { l p } } [ n ]\tag{5.33}
$$

由式(3.122)可知，并且在5.4节将再次讨论到，一个线性时不变系统的频率响应是该系统单位脉冲响应的傅里叶变换。于是，若 $\pmb { h } _ { \mathbf { l p } } \{ \pmb { n } \}$ 和 $\pmb { h } _ { \mathbf { h } \mathbf { p } } \left[ \pmb { n } \right]$ 分别记为图5.12(a)和图 5.12(b)的单位脉冲响应，那么式(5.32)和频移性质就意味着低通和高通滤波器有如下关系：

$$
h _ { \mathrm { h p } } [ n ] = \mathrm { e } ^ { \mathrm { j } \pi n } h _ { \mathrm { l p } } [ n ]\tag{5.33}
$$

$$
= ( - 1 ) ^ { n } h _ { 1 _ { \mathsf { P } } } [ n ]\tag{5.34}
$$

5.3.

33}
$$

$$
= ( - 1 ) ^ { n } h _ { 1 _ { \mathsf { P } } } [ n ]\tag{5.34}
$$

5.3.4 共轭与共轭对称性

若

$$
x [ n ] \longleftrightarrow X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

则

$$
\boxed { x ^ { * } [ n ] \longleftrightarrow X ^ { * } ( \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.35}
$$

同时，若 ${ \pmb x } [ { \pmb n } ]$ 是实值序列，那么其变换是共轭对称的，即

$$
\boxed { X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = X ^ { * } ( \mathrm { e } ^ { - \mathrm { j } \omega } ) \qquad x [ n ] \rlap / \lambda \mathrm { \lrcorner } \overrightarrow { \lambda \mathrm { \bf E } } \mathrm { \llcorner } \overleftarrow { \mathrm { i } \Xi } }\tag{5.

36}
$$

据此可得， $\begin{array}{c} { \mathcal { R } } e ^ { \{ { \chi } ( { \bf { e } } ^ { \mathrm { { j } } \omega } ) } \end{array}$ 是 $\pmb { \omega }$ 的偶函数，而 $\operatorname { \it { I m } } \{ X ( { \mathrm { e } } ^ { \mathrm { { j } } \omega } )$ 是 $\pmb { \omega }$ 的奇函数。同理， $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模是 $\pmb { \omega }$ 的偶函数，相角是 $\pmb { \omega }$ 的奇函数。

另外进一步可得

$$
{ \mathcal { Z } } \nu \{ x [ n ] \} \longleftrightarrow { \mathcal { R } } e \{ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \}
$$

和

$$
O d \{ x [ n ] \} \longleftrightarrow \mathrm { j } I m \{ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \}
$$

这里， $\mathbf { \mathcal { E } } \nu$ 和 $o d$ 分别表示 ${ \pmb x } [ { \pmb n } ]$ 的偶部和奇部。例如，若 ${ \pmb x } [ { \pmb n } ]$ 为实偶序列，那么其傅里叶变换也是实偶函数。例5.2的序列 $\pmb { x } \left[ \pmb { n } \right] = \pmb { a } ^ { \mathrm { i } \pmb { n } \mathrm { i } }$ 就说明了这种对称性。

5.3.5 差分与累加

离散时间情况下的累加就相应于连续时间情况下的积分。

5.3.5 差分与累加

离散时间情况下的累加就相应于连续时间情况下的积分。现在来讨论离散时间序列的累加及其逆运算，即一次差分的傅里叶变换。设 $\pmb { x } [ \pmb { n } ]$ 的傅里叶变换为 $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ ，那么根据线性和时移性质，一次差分信号 ${ \pmb x } [ n ] - { \pmb x } [ n - 1 ]$ 的傅里叶变换对就是

$$
\boxed { x [ n ] - x [ n - 1 ] \longleftrightarrow ( 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.37}
$$

再考虑信号

$$
y [ n ] = \sum _ { m = - \infty } ^ { n } x [ m ]\tag{5.

37}
$$

再考虑信号

$$
y [ n ] = \sum _ { m = - \infty } ^ { n } x [ m ]\tag{5.38}
$$

因为 $\begin{array} { r } { y \big [ { n } \big ] - y \big [ { n } - 1 \big ] = x \big [ { n } \big ] } \end{array}$ ，似乎可能得出 $\gamma [ n ]$ 的变换应为 ${ \pmb x } [ { \pmb n } ]$ 的变换被 $\left( 1 - \mathbf { e } ^ { - \mathbf { j } \omega } \right)$ 所除！但是，这只是对了一部分，与式(4.

但是，这只是对了一部分，与式(4.32)所给出的连续时间积分性质一样，除此以外，还会涉及到更多的项，其精确的关系是

$$
\left[ \sum _ { m = - \infty } ^ { n } x [ m ] \stackrel { \mathcal { I } } { \longleftrightarrow } \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi X ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi k ) \right]\tag{5.39}
$$

其中，右边的冲激串反映了累加过程中可能出现的直流或平均值。

例5.8 现利用累加性质来导出单位阶跃序列 $\pmb { x } [ \pmb { n } ] = \pmb { u } [ \pmb { n } ]$ 的傅里叶变换 $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 。

已知

$$
\begin{array} { r } { g [ n ] = \delta [ n ] \overset { \mathcal { F } } { \longleftrightarrow } G ( \mathrm { e } ^ { j \omega } ) = 1 } \end{array}
$$

---

## 第 261 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { ( k ) } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x _ { ( k ) } [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { r = - \infty } ^ { + \infty } x _ { ( k ) } [ r k ] \mathrm { e } ^ { - \mathrm { j } \omega r k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { m = - \infty } ^ { + \infty } x [ m ] \mathrm { e } ^ { - \mathrm { j } ( - \omega ) m } = X ( \mathrm { e } ^ { - \mathrm { j } \omega } )\tag{5.41}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } y [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = - \infty } ^ { + \infty } x [ - n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.40}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( a t ) \longleftrightarrow { \frac { \xi } { | a | } } X \left( { \frac { \mathrm { j } \omega } { a } } \right)\tag{5.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { m = - \infty } ^ { n } g [ m ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { ( k ) } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { r = - \infty } ^ { + \infty } x [ r ] \mathrm { e } ^ { - \mathrm { j } ( k \omega ) r } = X ( \mathrm { e } ^ { \mathrm { j } k \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { ( k ) } [ n ] = { \left\{ \begin{array} { l l } { x [ n / k ] , } & { \quad n \not = k [ { \dot { \ O } } k / { \dot { \ O | } } \not \in { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } } \\
 { 0 , } & { \quad n { \dot { \pi } } \not \to k { \dot { \ O | } } k { \dot { \ O | } } \not \in { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } } \end{array} \right. }\tag{5.44}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x [ - n ] \longleftrightarrow X ( \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.42}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { ( 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ) } G ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi G ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { \infty } \delta ( \omega - 2 \pi k ) } } \\
 { { = \displaystyle \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } + \pi \sum _ { k = - \infty } ^ { \infty } \delta ( \omega - 2 \pi k ) } } \end{array}
$$

由1.4.1节知道，单位阶跃序列就是单位脉冲序列的累加，即

$$
x [ n ] = \sum _ { m = - \infty } ^ { n } g [ m ]
$$

上式两边取傅里叶变换，并应用累加性质可得

$$
\begin{array} { l } { { \displaystyle X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { ( 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ) } G ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi G ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { \infty } \delta ( \omega - 2 \pi k ) } } \\
 { { = \displaystyle \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } + \pi \sum _ { k = - \infty } ^ { \infty } \delta ( \omega - 2 \pi k ) } } \end{array}
$$

5.3.

3.6 时间反转

设信号 ${ \pmb x } [ { \pmb n } ]$ 的频谱为 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ ，考虑 $\begin{array} { r } { y [ n ] = x [ - n ] } \end{array}$ 的变换 $Y ( \mathrm { \bf ~ e } ^ { \mathrm { \bf { j } } \omega } )$ 。由式(5.9)

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } y [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = - \infty } ^ { + \infty } x [ - n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.40}
$$

在式(5.40)中进行 $m = - n$ 置换，得

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { m = - \infty } ^ { + \infty } x [ m ] \mathrm { e } ^ { - \mathrm { j } ( - \omega ) m } = X ( \mathrm { e } ^ { - \mathrm { j } \omega } )\tag{5.

41}
$$

也即

$$
\boxed { x [ - n ] \longleftrightarrow X ( \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.42}
$$

5.3.7 时域扩展

由于离散时间信号在时间上的离散性，因此时间和频率的尺度变换性质与在连续时间情况下相比都稍许有些不同。在4.3.5节曾导出连续时间情况下的性质为

$$
x ( a t ) \longleftrightarrow { \frac { \xi } { | a | } } X \left( { \frac { \mathrm { j } \omega } { a } } \right)\tag{5.43}
$$

然而，如果试图定义一个信号 ${ \pmb x } [ { \pmb a n } ]$ ，若a不是一个整数时就遇到了困难。因此就不能用 $a < 1$ 来减慢这个信号的变化;另一方面，就是令a是一个不同于±1的整数，比如说考虑 $x [ 2 n ]$ ，这也不只是使原信号的变化加速。

因为n仅仅取整数值， $\pmb { x } [ 2 n ]$ 仅由 $x [ n ]$ 中的偶次样本所组成。

然而，若令k是一个正整数，并且定义

$$
x _ { ( k ) } [ n ] = { \left\{ \begin{array} { l l } { x [ n / k ] , } & { \quad n \not = k [ { \dot { \ O } } k / { \dot { \ O | } } \not \in { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } } \\
 { 0 , } & { \quad n { \dot { \pi } } \not \to k { \dot { \ O | } } k { \dot { \ O | } } \not \in { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } { \dot { \ O | } } } \end{array} \right. }\tag{5.44}
$$

那么，则有一个与式(5.43)相并行的结果。图5.

}\tag{5.44}
$$

那么，则有一个与式(5.43)相并行的结果。图5.13示出一个 $k = 3$ 的例子，这时的 $\pmb { x } _ { ( \pmb { k } ) } \left[ \pmb { n } \right]$ 是在${ \pmb x } [ { \pmb n } ]$ 的连续值之间插入 $\left( k - 1 \right)$ 个零值而得到的。直观上看，可以把 $\pmb { x } _ { ( k ) } \left[ \pmb { n } \right]$ 看成减慢了的 $| x [ n ] \rrangle$ o因为，除非n是k的某一倍数，也即 $n = r k$ ，否则 $\pmb { x } _ { ( k ) } \left[ \pmb { n } \right]$ 都等于0，所以 ${ \pmb x } _ { ( { \pmb k } ) } \left[ { \pmb n } \right]$ 的傅里叶变换可由下式给出：

$$
X _ { ( k ) } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x _ { ( k ) } [ n ] \mathrm

) } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x _ { ( k ) } [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { r = - \infty } ^ { + \infty } x _ { ( k ) } [ r k ] \mathrm { e } ^ { - \mathrm { j } \omega r k }
$$

再者，由于 ${ \pmb x } _ { ( { \pmb k } ) } \left[ { \pmb r } { \pmb k } \right] = { \pmb x } \left[ { \pmb r } \right]$ ，可求得

$$
X _ { ( k ) } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { r = - \infty } ^ { + \infty } x [ r ] \mathrm { e } ^ { - \mathrm { j } ( k \omega ) r } = X ( \mathrm { e } ^ { \mathrm { j } k \omega } )
$$

---

## 第 262 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: rm { { e } ^ { j \omega } ) }$ 是周期的，周期为 $2 \pi .$ ，因而 $X ( \mathrm { ~ e ~ } ^ { \mathrm { j } k \omega } )$ 也是周期的，其周期为 $2 \pi / k .$ 。图5.14示出一个矩形脉冲的例子来说明这一性质。 ![](images/part02_2bf26eb8d5a8e3d3fcbf05321c4bdbd712d186bd2f38c9326c5b

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _0c2ef7ee2188ce50ffcad2c291855ac06e87a36dc1ec4fe8ba6616b6f1ab71af.jpg) 图5.14 时域和频域之间的相反关系：当k增加时， ${ \pmb x } _ { ( { \pmb k } ) } \left[ { \pmb n } \right]$ 在时域上拉开，而其变换则在频域上压缩 例5.9 作为时域扩展性质在确定傅里叶变换应用中的一个例子，让我们来考虑图5.15(a)所示的序列 ${

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 应该注意到，当取 $k > 1$ 时，该信号在时间上被拉开了，从而在时间上就减慢了，而它的傅里叶变换就会受到压缩。例如，由于 $X ( \mathrm { { e } ^ { j \omega } ) }$ 是周期的，周期为 $2 \pi .$ ，因而 $X ( \mathrm { ~ e ~ } ^ { \mathrm { j } k \omega } )$ 也是周期的，其周期为 $2 \pi / k .$ 。图5.14示出一个矩形脉冲的例子来说明这一性质。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.14 时域和频域之间的相反关系：当k增加时， ${ \pmb x } _ { ( { \pmb k } ) } \left[ { \pmb n } \right]$ 在时域上拉开，而其变换则在频域上压缩
Context: 例5.9 作为时域扩展性质在确定傅里叶变换应用中的一个例子，让我们来考虑图5.15(a)所示的序列 ${ \pmb x } [ { \pmb n } ]$ 。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { ( 2 ) } [ n ] = { \left\{ \begin{array} { l l } { y [ n / 2 ] , } & { n ^ { } \forall j \qquad \mathrm { i } j \qquad } \\
 { 0 , } & { n ^ { } \forall j \qquad \mathrm { i } j \qquad \mathrm { i } j \qquad } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _574c0469e1d948c307810022c582a3ce795e846588cf53a217042cab6d58a05e.jpg) 图5.14 时域和频域之间的相反关系：当k增加时， ${ \pmb x } _ { ( { \pmb k } ) } \left[ { \

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = y _ { ( 2 ) } [ n ] + 2 y _ { ( 2 ) } [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { j } k \omega } )$ 也是周期的，其周期为 $2 \pi / k .$ 。图5.14示出一个矩形脉冲的例子来说明这一性质。 ![](images/part02_715b933df1338ecdf6b28ecfc9f334bf4cc04d6e47fde529c55f

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.13 在序列x[n]的每两个连续值之间插入两个零值而得到的序列 ${ \pmb x } _ { ( 3 ) } \left[ { \pmb n } \right]$
Context: 也即 (5.45)

[图像描述] part02_0c2ef7ee2188ce50ffcad2c291855ac06e87a36dc1ec4fe8ba6616b6f1ab71af.jpg

周期频谱X(e^jω)，ω从-2π到2π，0处主峰标5、±2π处高峰。

[图像描述] part02_2bf26eb8d5a8e3d3fcbf05321c4bdbd712d186bd2f38c9326c5b86e243c70173.jpg

离散序列x₁₀[n]，n=-5至5之间若干高度1的竖杆，横轴n。

[图像描述] part02_574c0469e1d948c307810022c582a3ce795e846588cf53a217042cab6d58a05e.jpg

离散序列x[n]，n=0附近4根等高竖杆。

[图像描述] part02_715b933df1338ecdf6b28ecfc9f334bf4cc04d6e47fde529c55f69cfa30eb031.jpg

周期频谱X13(e^jω)=X(e^j13ω)，ω从-π到π呈密集振荡波形。

[图像描述] part02_a7e3dad0dea8d5876a189dc4dc816e8b11b4b2ddb6b649935659d1bb53ad70ce.jpg

周期频谱Xc12(e^jω)=X(e^j12ω)，ω从-π到π密集起伏波形。

[图像描述] part02_e186aad64c03d31ae653eab51799aeff1c5e34c88c961298ad4e0cf0298a8c4d.jpg

离散序列x(n)[n]，n=0附近5根等高竖杆。

15(a)所示的序列 ${ \pmb x } [ { \pmb n } ]$ 。可以将这个序列与图5.15(b)这一较为简单的序列 $\gamma [ n ]$ 联系起来，这就是

也即

图5.13 在序列x[n]的每两个连续值之间插入两个零值而得到的序列 ${ \pmb x } _ { ( 3 ) } \left[ { \pmb n } \right]$

(5.45)

应该注意到，当取 $k > 1$ 时，该信号在时间上被拉开了，从而在时间上就减慢了，而它的傅里叶变换就会受到压缩。例如，由于 $X ( \mathrm { { e } ^ { j \omega } ) }$ 是周期的，周期为 $2 \pi .$ ，因而 $X ( \mathrm { ~ e ~ } ^ { \mathrm { j } k \omega } )$ 也是周期的，其周期为 $2 \pi / k .$ 。图5.14示出一个矩形脉冲的例子来说明这一性质。

例5.9 作为时域扩展性质在确定傅里叶变换应用中的一个例子，让我们来考虑图5.15(a)所示的序列 ${ \pmb x } [ { \pmb n } ]$ 。可以将这个序列与图5.15(b)这一较为简单的序列 $\gamma [ n ]$ 联系起来，这就是

$$
x [ n ] = y _ { ( 2 ) } [ n ] + 2 y _ { ( 2 ) } [ n - 1 ]
$$

其中，

$$
y _ { ( 2 ) } [ n ] = { \left\{ \begin{array} { l l } { y [ n / 2 ] , } & { n ^ { } \forall j \qquad \mathrm { i } j \qquad } \\
 { 0 , } & { n ^ { } \forall j \qquad \mathrm { i } j \qquad \mathrm { i } j \qquad } \end{array} \right. }
$$

---

## 第 263 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { ( 2 ) } [ n ] \longleftrightarrow \mathrm { e } ^ { - \mathrm { j } 4 \omega } \frac { \sin ( 5 \omega ) } { \sin ( \omega ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.15 （a)例5.9的信号 ${ \pmb x } [ n ] ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \mathrm { e } ^ { - \mathrm { j } 4 \omega } ( 1 + 2 \mathrm { e } ^ { - \mathrm { j } \omega } ) \left( { \frac { \sin ( 5 \omega ) } { \sin ( \omega ) } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: rac { \sin ( 5 \omega ) } { \sin ( \omega ) } } \right) $$ (a) (b) 图 5.15 （a)例5.9的信号 ${ \pmb x } [ n ] ; ( { \bf b } )$ 信号 $\pmb { \mathscr { y } } [ \pmb { n } ] : ( \mathbf { \mathscr { c } } )$ 由 $\pmb { \gamma } [ \pmb {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } } = \sum _ { n = - \infty } ^ { + \infty } - \mathrm { j } n x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 y _ { ( 2 ) } [ n - 1 ] \longleftrightarrow 2 \mathrm { e } ^ { - \mathrm { j } S \omega } \frac { \sin ( 5 \omega ) } { \sin ( \omega ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \mathrm { e } ^ { - \mathrm { j } 4 \omega } ( 1 + 2 \mathrm { e } ^ { - \mathrm { j } \omega } ) \left( { \frac { \sin ( 5 \omega ) } { \sin ( \omega ) } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: ^ { - \mathrm { j } 4 \omega } ( 1 + 2 \mathrm { e } ^ { - \mathrm { j } \omega } ) \left( { \frac { \sin ( 5 \omega ) } { \sin ( \omega ) } } \right) $$ (a) (b) 图 5.15 （a)例5.9的信号 ${ \pmb x } [ n ] ; ( { \bf b } )$ 信号 $\pmb {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \mathrm { e } ^ { - \mathrm { j } 2 \omega } { \frac { \sin ( 5 \omega / 2 ) } { \sin ( \omega / 2 ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sqrt { \sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } = \frac { 1 } { 2 \pi } \int _ { 2 \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega }\tag{5.47}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { n x [ n ] \longleftrightarrow \mathrm { j } \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } }\tag{5.46}
$$

[图像描述] part02_3a5d563273ea7991d5e8e9210831a52ca4365217d0568e26221b9b60f0a82500.jpg

序列2y₂[n-1]，n=1、3、5、7、9处高度2的竖杆。

[图像描述] part02_4c1f147b285fccace7d60f220dcf53e6ba047bb1c436c96e57f37cc14bef7ce9.jpg

序列x[n]，n=0至9为等高竖杆、n=0处标高度2。

[图像描述] part02_726ff623e3ac1876c946ff8f3aade743167f657e7f0a4e95cb7c9241e5eb0119.jpg

序列x₁₂[n]，n=0至8处等高竖杆并标高度1。

[图像描述] part02_cbd66fa121b88bb6daeecda4a0b234cb9acf02ba75cf096f7fe394059440cc02.jpg

序列y[n]，n=0至5为等高竖杆，横轴n。

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.15 （a)例5.9的信号 ${ \pmb x } [ n ] ; ( { \bf b } )$ 信号 $\pmb { \mathscr { y } } [ \pmb { n } ] : ( \mathbf { \mathscr { c } } )$ 由 $\pmb { \gamma } [ \pmb { n } ]$ 每两点之间插入一个零值所得到的信号 ${ \pmb y } _ { ( 2 ) } \left[ { \pmb n } \right] ;

( { \pmb d } )$ 信号 $\cdot 2 y _ { ( 2 ) } \left[ \pmb { n } - 1 \right]$
Context: 5.3.8 频域微分

而 ${ \pmb { y } } _ { ( 2 ) } \left[ { \pmb { n } } - 1 \right]$ 则代表 $y _ { ( 2 ) } \left[ n \right]$ 右移一个单位。信号 $\gamma _ { 2 } \left[ n \right]$ 和 $2 y _ { ( 2 ) } \left[ n - 1 \right]$ 分别示于图5.15(c)和图5.15(d)。

接下来可以看到， $\gamma [ n ] = g [ n - 2 ]$ ${ \pmb { g } } [ { \pmb { n } } ]$ 就是曾在例 5.3 中讨论过的当 $N _ { \mathrm { 1 } } = 2$ 时的矩形脉冲，并示于图 ${ \bf 5 . 6 ( a ) }$ 中。结果，根据例5.

结果，根据例5.3和时移性质，有

$$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \mathrm { e } ^ { - \mathrm { j } 2 \omega } { \frac { \sin ( 5 \omega / 2 ) } { \sin ( \omega / 2 ) } }
$$

利用时域扩展性质可得

$$
y _ { ( 2 ) } [ n ] \longleftrightarrow \mathrm { e } ^ { - \mathrm { j } 4 \omega } \frac { \sin ( 5 \omega ) } { \sin ( \omega ) }
$$

再根据线性和时移性质有

$$
2 y _ { ( 2 ) } [ n - 1 ] \longleftrightarrow 2 \mathrm { e } ^ { - \mathrm { j } S \omega } \frac { \sin ( 5 \omega ) } { \sin ( \omega ) }
$$

将以上两个结果合在一起，最后得

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \mathrm { e } ^ { - \mathrm { j } 4 \omega } ( 1 + 2 \mathrm { e } ^ { - \mathrm { j } \omega } ) \left( { \frac { \sin ( 5 \omega ) } { \sin ( \omega ) } } \right)
$$









5.

5.3.8 频域微分

设

$$
x [ n ] \ { \overset { \mathcal { F } } { \longleftrightarrow } } \ X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )
$$

如果利用分析公式(5.9) $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 的定义，并在两边对ω微分，可得

$$
{ \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } } = \sum _ { n = - \infty } ^ { + \infty } - \mathrm { j } n x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }
$$

这个式子的右边就是- $\cdot \mathbf { j } n x [ n ]$ 的傅里叶变换，因此两边各乘以j，就得

$$
\boxed { n x [ n ] \longleftrightarrow \mathrm { j } \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } }\tag{5.46}
$$

这个性质的用途将在5.4节的例5.13中说明。

46}
$$

这个性质的用途将在5.4节的例5.13中说明。

5.3.9 帕斯瓦尔定理

若 $\pmb { x } [ \pmb { n } ]$ 和 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 是一对傅里叶变换，则

$$
\sqrt { \sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } = \frac { 1 } { 2 \pi } \int _ { 2 \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega }\tag{5.47}
$$

---

## 第 264 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { \infty } | x [ n ] | ^ { 2 } = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.16 例5.10 中傅里叶变换的模和相位
Context: 由图5.16很显然可知，在-π到π上积分 $\vert X ( \mathbf { e } ^ { \mathrm { j } \omega } ) \vert ^ { 2 }$ 一定为一个有限量，所以 $\boldsymbol { x } [ n ]$ 是有限能量的。 在下面的各节中将讨论另外的几个性质。其中前两个就是卷积和相乘性质，这个很类似于4.4节和4.5节所讨论过的那些性质。第三个是对偶性质，将在5.7节中讨论。

4节和4.5节所讨论过的那些性质。第三个是对偶性质，将在5.7节中讨论。这里所考虑的对偶性不仅仅是离散时域中的对偶性，而且也考虑到存在于连续时间和离散时域之间的对偶性。

这个关系类似于式(4.43)，并且推导过程也很类似。式(5.47)左边的量就是信号 ${ \pmb x } [ { \pmb n } ]$ 中的总能量，帕斯瓦尔定理表明这个总能量可以在离散时间频率的2π区间上用积分每单位频率上的能量$X ( \mathrm { ~ e ~ } ^ { \mathrm { j } \omega } ) \mid ^ { 2 } / 2$ π来获得。与连续时间情况类似， $\mid X ( { \bf e } ^ { \mathrm { j } \omega } ) \mid ^ { 2 }$ 称为信号 ${ \pmb x } \left[ { \pmb n } \right]$ 的能量密度谱（energy-density spectrum)。同时也注意到，式(5.47)是与周期信号的帕斯瓦尔定理式(3.110)相对应的，在那里说的是：在一个周期信号中的平均功率等于它的各次谐波分量的平均功率之和。

110)相对应的，在那里说的是：在一个周期信号中的平均功率等于它的各次谐波分量的平均功率之和。

已知一个序列的傅里叶变换，就有可能根据傅里叶变换的性质来确定某一特殊的序列是否有某些不同的性质。现在用下面的例子来说明这一概念。

例5.10 考虑序列 $\boldsymbol { x } [ n ]$ ，其傅里叶变换 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 在 $- \pi \leqslant \omega \leqslant \pi$ 区间上示于图5. $1 6 _ { \circ }$ 现在想要确定在时域 ${ \pmb x } [ { \pmb n } ]$ 是否是周期的，实信号，偶信号和/或有限能量的。

首先注意到，在时域上的周期性就意味着其傅里叶变换除了在各个基波频率的整倍数频率上有可能出现冲激外，其余地方均为零。

现在 $X ( \mathbf { \vec { e } } ^ { j \omega } )$ 不是这样的，所以得出 $\lceil x \rceil n \rceil$ 不是周期的。

接下来，根据傅里叶变换的对称性知道，一个实值序列一定有一个傅里叶变换，其模是 $\pmb { \omega }$ 的偶函数，相位是ω的奇函数。对于给出的 $| X ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 1和 $\ll X ( { \bf e } ^ { \mathrm { i } \omega } )$ 来看是这样，因此 $\pmb { x } [ \pmb { n } ]$ 是实序列。

第三，若 $\boldsymbol { x } [ n ]$ 是偶函数，那么根据实信号的对称性， $X ( \mathrm { { e } ^ { j \omega } ) }$ 必须为实偶函数。然而，因为$X ( \mathrm { j } \omega ) = \lvert X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \rvert \mathrm { e } ^ { - \mathrm { j } 2 \omega } ,

X ( \mathrm { e } ^ { \mathrm { j } \omega } )$ 不是一个实值函数，因此 $\pmb { x } [ \pmb { n } ]$ 不是偶信号。

最后，为了检查是否为有限能量，可以用帕斯瓦尔定理

$$
\sum _ { n = - \infty } ^ { \infty } | x [ n ] | ^ { 2 } = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega
$$

由图5.16很显然可知，在-π到π上积分 $\vert X ( \mathbf { e } ^ { \mathrm { j } \omega } ) \vert ^ { 2 }$ 一定为一个有限量，所以 $\boldsymbol { x } [ n ]$ 是有限能量的。

图5.16 例5.10 中傅里叶变换的模和相位

在下面的各节中将讨论另外的几个性质。其中前两个就是卷积和相乘性质，这个很类似于4.4节和4.

其中前两个就是卷积和相乘性质，这个很类似于4.4节和4.5节所讨论过的那些性质。第三个是对偶性质，将在5.7节中讨论。这里所考虑的对偶性不仅仅是离散时域中的对偶性，而且也考虑到存在于连续时间和离散时域之间的对偶性。

5.4 卷积性质

4.4节曾经讨论过连续时间傅里叶变换在处理卷积运算，以及涉及在连续时间线性时不变系统应用中的重要性。在离散时间情况下也有完全相同的关系，并且这也就是离散时间傅里叶变换在表示和分析离散时间线性时不变系统时具有如此重要价值的主要原因之一。若 ${ \pmb x } [ { \pmb n } ] , { \pmb h } [ { \pmb n } ]$

---

## 第 265 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } \delta [ n - n _ { 0 } ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { \ j } \omega } ) = \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathrm { e } ^ { \mathrm { \ j } \omega } )\tag{5.49}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = X ( \mathrm { e } ^ { \mathrm { j } \omega } ) H ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.48}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \delta [ n - n _ { 0 } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] * h \{ n \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array}{c} \begin{array} { l } { { \displaystyle h [ n ] = \left. \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { - \omega _ { c } } ^ { \omega _ { c } } \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega \right.} } \\
 { { \displaystyle ~ = \frac { \sin \omega _ { c } n } { \pi n } } } \end{array}   \end{array}\tag{5.50}
$$

和 $\gamma [ n ]$ 分别为某一线性时不变系统的输入、单位脉冲响应和输出，而有

$$
y [ n ] = x [ n ] * h \{ n \}
$$

那么

$$
\boxed { Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = X ( \mathrm { e } ^ { \mathrm { j } \omega } ) H ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{5.48}
$$

其中 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) , H ( \mathrm { e } ^ { \mathrm { i } \omega } )$ 和 $Y ( \mathrm { { \bf ~ e } } ^ { \mathrm { i } \omega } )$ 分别为 ${ \pmb x } \left[ { \pmb n } \right] , ~ { \pmb h } \left[ { \pmb n } \right]$ 和 $\gamma [ n ]$ 的傅里叶变换。将式(3.122)与式(5.9)进行比较即可看出，一个离散时间线性时不变系统的频率响应，如同第一次在3.8节中所定义的，就是该系统单位脉冲响应的傅里叶变换。

式(5.

8节中所定义的，就是该系统单位脉冲响应的傅里叶变换。

式(5.48)的导出可完全与4.4节的导出过程一样来进行。尤其是，与连续时间情况相同，对$x [ n ]$ 的综合公式(5.8)可以看成将 ${ \pmb x } [ { \pmb n } ]$ 分解成一组复指数信号的线性组合，其中每个复指数信号的振幅都是无限小的，正比于 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ ，并且每一个复指数信号都是系统的特征函数。在第3章正是应用这一点证明了，一个线性时不变系统对一个周期信号响应的傅里叶级数系数就是输入的傅里叶系数乘以该系统频率响应在相应谐波频率上的值。卷积性质式(5.48)代表了这一结果对于非周期输入和输出情况下的推广，不过所用的是傅里叶变换，而不是傅里叶级数。

48)代表了这一结果对于非周期输入和输出情况下的推广，不过所用的是傅里叶变换，而不是傅里叶级数。

与连续时间情况一样，式(5.48)将两个信号的卷积转化为它们的傅里叶变换相乘这样简单的代数运算，这一点既方便于信号与系统的分析，又大大深化了一个线性时不变系统对施加于它的输入信号的响应这一问题的理解。特别是，从式(5.48)可见，频率响应 $H ( \mathbf { \vec { e } } ^ { j \omega } )$ 控制了输入的傅里叶变换在每一频率ω上复振幅的变化。

因此，在频率选择性滤波中，就要求在对应于所需的通带频率范围内 $H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \approx 1$ ，而在需要消除或大大衰减的频带内 $H ( \mathbf { \nabla } \mathbf { e } ^ { \mathrm { i } \omega } ) \approx 0$ O

5.4.1 举例

为了说明卷积性质及其他几个性质的应用，本节研究以下几个例 $\mp$ o

例5.

11 考虑一个线性时不变系统，其单位脉冲响应为

$$
h [ n ] = \delta [ n - n _ { 0 } ]
$$

它的频率响应 $H ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 就是

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } \delta [ n - n _ { 0 } ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } }
$$

因此，对于傅里叶变换为 $X ( { \mathfrak { e } } ^ { \mathrm { j } \omega } )$ 的任意输入 $\pmb { x } [ \pmb { n } ]$ ，其输出的傅里叶变换是

$$
Y ( \mathrm { e } ^ { \mathrm { \ j } \omega } ) = \mathrm { e } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathrm { e } ^ { \mathrm { \ j } \omega } )\tag{5.

49}
$$

对于这个例子， $y [ n ] = x { \bigl [ } n - n _ { 0 } { \bigr ] }$ ，式(5.49)就与时移性质相一致。同时，频率响应 $H ( { \bf e } ^ { \mathrm { j } \omega } ) =$ $\textbf { e } ^ { - \mathrm { j } w n _ { \mathrm { 0 } } }$ ，它是一个纯时移系统，对所有频率其模为1，而相移则与频率成线性关系，即 $- \omega n _ { 0 }$ O

例5.12 考虑3.9.2节介绍过的离散时间理想低通滤波器。该系统的频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 如图5.

该系统的频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 如图5. $1 7 ( \mathbf { a } )$ 所示。因为一个线性时不变系统的单位脉冲响应和频率响应是一对傅里叶变换，所以就能利用傅里叶变换的综合公式(5.8)由频率响应来确定该理想低通滤波器的单位脉冲响应。以$- \pi \leqslant \omega \leqslant \pi$ 作为积分区间，由图5.17(a)有

$$
\begin{array}{c} \begin{array} { l } { { \displaystyle h [ n ] = \left.

\frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega = \frac { 1 } { 2 \pi } \int _ { - \omega _ { c } } ^ { \omega _ { c } } \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega \right.} } \\
 { { \displaystyle ~ = \frac { \sin \omega _ { c } n } { \pi n } } } \end{array}   \end{array}\tag{5.50}
$$

$\mathbb { h } [ n ]$ 如图5.17(b)所示。

---

## 第 266 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \alpha ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A = { \frac { \alpha } { \alpha - \beta } } , B = - { \frac { \beta } { \alpha - \beta } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.17 (a)离散时间理想低通滤波器的频率响应；(b)该理想低通滤波器的单位脉冲响应
Context: 243 在图5.17中，遇到了许多同样的问题，这些问题曾在例4.18的连续时间理想低滤波器中出现过。首先，因为 $\mathbb { h } [ n ]$ 在 $\pmb { n } < \mathbf { 0 }$ 不为零，因此该理想低通滤波器不是因果的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.51}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 1 } { ( 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \beta \mathrm { e } ^ { - \mathrm { j } \omega } ) } }\tag{5.53}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = { \frac { A } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } } + { \frac { B } { 1 - \beta \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.54}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \beta ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \beta { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.52}
$$

第二，即便因果性不是一个重要的因素，也还有一些其他原因而选择用非理想滤波器来实现频率选择性滤波，这里面包括易于实现以及对时域特性的一些要求等。特别是，图5.17(b)的理想低通滤波器的单位脉冲响应是振荡型的，这一点在某些应用中是不希望有的。在这样一些情况下，必须在频域要求(如频率选择性)和时域特性(如非振荡性)之间进行某种折中。第6章将详细讨论这些问题及其有关的概念。

图5.17 (a)离散时间理想低通滤波器的频率响应；(b)该理想低通滤波器的单位脉冲响应

在图5.17中，遇到了许多同样的问题，这些问题曾在例4.18的连续时间理想低滤波器中出现过。首先，因为 $\mathbb { h } [ n ]$ 在 $\pmb { n } < \mathbf { 0 }$ 不为零，因此该理想低通滤波器不是因果的。第二，即便因果性不是一个重要的因素，也还有一些其他原因而选择用非理想滤波器来实现频率选择性滤波，这里面包括易于实现以及对时域特性的一些要求等。特别是，图5.17(b)的理想低通滤波器的单位脉冲响应是振荡型的，这一点在某些应用中是不希望有的。

在这样一些情况下，必须在频域要求(如频率选择性)和时域特性(如非振荡性)之间进行某种折中。第6章将详细讨论这些问题及其有关的概念。

下面的例子用来说明，卷积性质在卷积和的计算上也是很有用的。

例5.13 考虑一个线性时不变系统，其单位脉冲响应为

$$
h [ n ] = \alpha ^ { n } u [ n ]
$$

其中 $| \alpha | < 1$ 。假设该系统的输入是

$$
x [ n ] = \beta ^ { n } u [ n ]
$$

其中 $| \beta | < 1$ 。求 $\boldsymbol { h } [ n ]$ 和 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换，有

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.

51}
$$

和

$$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \beta { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.52}
$$

这样就有

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 1 } { ( 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \beta \mathrm { e } ^ { - \mathrm { j } \omega } ) } }\tag{5.53}
$$

和例 4.19 相同，求 $Y ( \ e ^ { \mathrm { i } \omega } )$ 的逆变换，最容易的做法就是用部分分式将 $Y ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 展开。

$Y ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 是含$\mathbf { e } ^ { - \mathrm { j } \omega }$ 的两个多项式之比，我们总是愿意将它表示成比较简单的一些项之和，这样就能直观地(或许再结合利用5.3.8节的频率微分性质)求得每一项的逆变换。对于有理变换的一般情况，其运算步骤在附录中给予讨论。对于本例，若 $\alpha \neq \beta$ ，则 $Y ( \ e ^ { \mathrm { i } \omega } )$ 的部分分式展开具有如下形式：

$$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = { \frac { A } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } } + { \frac { B } { 1 - \beta \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.54}
$$

令式(5.53)和式(5.54)的右边相等，可得

$$
A = { \frac { \alpha } { \alpha - \beta } } ,

54}
$$

令式(5.53)和式(5.54)的右边相等，可得

$$
A = { \frac { \alpha } { \alpha - \beta } } , B = - { \frac { \beta } { \alpha - \beta } }
$$

因此，根据例5.1和线性性质，凭直观可得式(5.54)的逆变换为

---

## 第 267 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = ( n + 1 ) \alpha ^ { n } u [ n ]\tag{5.58}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r } & { } & { y [ n ] = \cfrac { \alpha } { \alpha - \beta } \alpha ^ { n } u [ n ] - \cfrac { \beta } { \alpha - \beta } \beta ^ { n } u [ n ] } \\
 & { } & { \qquad = \cfrac { 1 } { \alpha - \beta } [ \alpha ^ { n + 1 } u [ n ] - \beta ^ { n + 1 } u [ n ] ] } \end{array}\tag{5.55}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { \mathrm { j } } { \alpha } \mathrm { e } ^ { \mathrm { j } \omega } \frac { \mathrm { d } } { \mathrm { d } \omega } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } \right)\tag{5.56}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
n \alpha ^ { n } u [ n ] \longleftrightarrow \mathrm { j } \frac { \mathrm { d } } { \mathrm { d } \omega } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } \right) ^ { \cdot }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { 1 } ( { \bf e } ^ { \mathrm { { \it j } } \omega } ) = X ( { \bf e } ^ { \mathrm { { \it j } } ( \omega - \pi ) } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( n + 1 ) \alpha ^ { n + 1 } u [ n + 1 ] \longleftrightarrow \mathrm { j e } ^ { \mathrm { j } \omega } { \frac { \mathrm { d } } { \mathrm { d } \omega } } \left( { \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { 1 } ( { \bf e } ^ { \mathrm { { \it j } } \omega } ) = X ( { \bf e } ^ { \mathrm { { \it j } } ( \omega - \pi ) } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { j \omega } ) = \left( { \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - j \omega } } } \right) ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图5.18(a)例5.14中的系统互联；(b)该系统的总频率响应
Context: 第5 章 离散时间傅里叶变换

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = ( n + 1 ) \alpha ^ { n } u [ n + 1 ]\tag{5.57}
$$

[图像描述] part02_db140c86eedbfdf1cd1ae21a29039a1a4d14504d70e23671c375d989f5db52ed.jpg

多速率系统方框图，含(-1)^n调制、H0/H1(z)及抽取插值符号↓2↑2。

$$
\begin{array} { r l r } & { } & { y [ n ] = \cfrac { \alpha } { \alpha - \beta } \alpha ^ { n } u [ n ] - \cfrac { \beta } { \alpha - \beta } \beta ^ { n } u [ n ] } \\
 & { } & { \qquad = \cfrac { 1 } { \alpha - \beta } [ \alpha ^ { n + 1 } u [ n ] - \beta ^ { n + 1 } u [ n ] ] } \end{array}\tag{5.55}
$$

若 ${ \pmb { \alpha } } = \pmb { \beta }$ ，则式(5.

55}
$$

若 ${ \pmb { \alpha } } = \pmb { \beta }$ ，则式(5.54)的部分分式展开式不成立，然而，这时

$$
Y ( \mathrm { e } ^ { j \omega } ) = \left( { \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - j \omega } } } \right) ^ { 2 }
$$

这就能表示成

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { \mathrm { j } } { \alpha } \mathrm { e } ^ { \mathrm { j } \omega } \frac { \mathrm { d } } { \mathrm { d } \omega } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } \right)\tag{5.56}
$$

和例4.19相同，可以利用频域微分性质式(5.

56}
$$

和例4.19相同，可以利用频域微分性质式(5.46)，再结合傅里叶变换对

$$
\alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } }
$$

得出

$$
n \alpha ^ { n } u [ n ] \longleftrightarrow \mathrm { j } \frac { \mathrm { d } } { \mathrm { d } \omega } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } \right) ^ { \cdot }
$$

为了计及因子 $\mathbf { e } ^ { \mathrm { i } \omega }$ ，可应用时移性质得到

$$
( n + 1 ) \alpha ^ { n + 1 } u [ n + 1 ] \longleftrightarrow \mathrm { j e } ^ { \mathrm { j } \omega } { \frac { \mathrm { d } } { \mathrm { d } \omega } } \left( { \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } } } \right)
$$

最后再考虑到式(5.

56)中的 $1 / \alpha$ 因子，可得

$$
y [ n ] = ( n + 1 ) \alpha ^ { n } u [ n + 1 ]\tag{5.57}
$$

值得注意的是，虽然上式的右边乘了一个起始于 $n = - 1$ 的阶跃，但是序列 $\left( n + 1 \right) \alpha ^ { n } u \left[ n + 1 \right]$ 在 $\pmb { n = 0 }$ 以前仍然为零，因为因子 $( n + 1 )$ 在 $n = \mathrm { ~ - ~ } 1$ 时为零。因此，也能换成另一种形式将$\gamma [ n ]$ 表示为

$$
y [ n ] = ( n + 1 ) \alpha ^ { n } u [ n ]\tag{5.58}
$$

下面的例子表明，卷积性质与其他傅里叶变换性质一起，在分析系统互联中往往也是很有用的。

例5.14 考虑图5.

例5.14 考虑图5.18(a)的系统，其输入为 ${ \pmb x } [ { \pmb n } ]$ ，输出为 ${ \pmb { y } } [ { \pmb { n } } ] _ { \pmb { c } }$ 频率响应为 $H _ { \mathrm { l p } } ( \mathrm { { e } } ^ { \mathrm { j } \omega } )$ 的线性时不变系统是一个截止频率为 $\pmb { \pi } ^ { / 4 }$ 的理想低通滤波器，通带内增益为1。

先考虑图5.18(a)中的上部路径。

先考虑图5.18(a)中的上部路径。信号 ${ w } _ { 1 } \left[ n \right]$ 的傅里叶变换可以通过 $( \ - 1 ) ^ { n } = \mathbf { e } ^ { \mathbf { j } \pmb { \pi } }$ 而有${ \pmb w } _ { 1 } \left[ { \pmb n } \right] = \mathrm { e } ^ { \mathrm { j } { \pmb n } \pi } { \pmb x } \left[ { \pmb n } \right]$ ，再利用频移性质而得到

$$
W _ { 1 } ( { \bf e } ^ { \mathrm { { \it j } } \omega } ) = X ( { \bf e } ^ { \mathrm { { \it j } } ( \omega - \pi ) } )
$$



图5.18(a)例5.14中的系统互联；(b)该系统的总频率响应

---

## 第 268 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = [ H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) + H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } \omega } ) ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = W _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) } } \\
 { { = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) X ( \mathrm { e } ^ { \mathrm { j } ( \omega - 2 \pi ) } ) } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) + W _ { 4 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } \\
 { ~ = [ H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) + H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } \omega } ) ] X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { 2 } ( { \mathrm e } ^ { \mathrm { j } \omega } ) = H _ { \mathrm { l p } } ( { \mathrm e } ^ { \mathrm { j } \omega } ) X ( { \mathrm e } ^ { \mathrm { j } ( \omega - \pi ) } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { 4 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = H _ { 1 { \mathrm { p } } } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } y [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = - \infty } ^ { + \infty } x _ { 1 } [ n ] x _ { 2 } [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } \left| h [ n ] \right| < \infty\tag{5.59}
$$

由卷积性质得出

$$
W _ { 2 } ( { \mathrm e } ^ { \mathrm { j } \omega } ) = H _ { \mathrm { l p } } ( { \mathrm e } ^ { \mathrm { j } \omega } ) X ( { \mathrm e } ^ { \mathrm { j } ( \omega - \pi ) } )
$$

因为 ${ \pmb w } _ { 3 } \left[ { \pmb n } \right] = \mathrm { e } ^ { j \pmb { m } } { \pmb w } _ { 2 } \left[ { \pmb n } \right]$ ，再次利用频移性质就得

$$
\begin{array} { l } { { W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = W _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) } } \\
 { { = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) X ( \mathrm { e } ^ { \mathrm { j } ( \omega - 2 \pi ) } ) } } \end{array}
$$

因为离散时间傅里叶变换总是周期的，周期为 $2 \pi .

$

$$
W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

再在图5.

18(a)的下部路径应用卷积性质，可得

$$
W _ { 4 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = H _ { 1 { \mathrm { p } } } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )
$$

根据傅里叶变换的线性性质，有

$$
\begin{array} { l } { { \displaystyle Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = W _ { 3 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) + W _ { 4 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } \\
 { ~ = [ H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) + H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } \omega } ) ] X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } \end{array}
$$

结果，图5.

18(a)整个系统的频率响应为

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = [ H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \pi ) } ) + H _ { \mathrm { l p } } ( \mathrm { e } ^ { \mathrm { j } \omega } ) ]
$$

如图5.18(b)所示。

如同在例5.7中所看到的， $H _ { \mathrm { l p } } ( \mathbf { e } ^ { \mathrm { j } ( \omega - \pi ) } )$ 是一个理想高通滤波器的频率响应。因此，整个系统既通过低频，又通过高频，而阻止这两个频带之间的频率通过。也就是说，这是一个称为具有理想带阻特性(ideal bandstop characteristic)的滤波器，其阻带范围是 $\pi / 4 < | \omega | < 3 \pi / 4$

值得提及的是，和连续时间情况相同，不是每一个线性时不变系统都有一个频率响应。

例如，单位脉冲响应 $\pmb { h } \big [ \pmb { n } \big ] = 2 ^ { n } \pmb { u } \big [ \pmb { n } \big ]$ 的线性时不变系统，对正弦输入就不是一个有限的响应，这就反映出对 $\mathbb { h } [ n ]$ 的傅里叶变换的分析公式是发散的。然而，若一个线性时不变系统是稳定的，那么由2.3.7节可知，它的单位脉响应就是绝对可和的，即

$$
\sum _ { n = - \infty } ^ { + \infty } \left| h [ n ] \right| < \infty\tag{5.59}
$$

因此，对稳定系统而言，频率响应总是收敛的。在利用傅里叶方法时，总是局限到单位脉冲响应的傅里叶变换存在的系统内。第10章将把傅里叶变换推广到z变换中，在那里就可以对频率响应不收敛的线性时不变系统应用变换法。

5.5 相乘性质

4.

5.5 相乘性质

4.5节介绍了连续时间信号的相乘性质，并通过几个例子指出了它的某些应用。对于离散时间信号也有一个类似的性质，在应用中也起着同样的作用。这一节直接来导出这一结果，并给出一个例子来说明它的应用。第7章和第8章将用相乘性质在采样和通信的范畴内进行讨论。

考虑 $\gamma [ n ]$ 等于 $x _ { 1 } \left[ n \right]$ 和 $x _ { 2 } \left[ n \right]$ 的乘积，它们的傅里叶变换分别是 $Y ( { \textbf e } ^ { \mathrm { j } \omega } ) ,

X _ { 1 } ( { \textbf e } ^ { \mathrm { j } \omega } )$ 和 $X _ { 2 } \left( \boldsymbol { \mathsf { e } } ^ { \mathrm { j } \omega } \right)$ 那么

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } y [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n } = \sum _ { n = - \infty } ^ { + \infty } x _ { 1 } [ n ] x _ { 2 } [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }
$$

或者，因为

---

## 第 269 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \mathrm { e } ^ { \mathrm { j } \theta n } \mathrm { d } \theta\tag{5.60}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \left[ \sum _ { n = - \infty } ^ { + \infty } x _ { 2 } [ n ] \mathrm { e } ^ { - \mathrm { j } ( \omega - \theta ) n } \right] \mathrm { d } \theta\tag{5.62}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x _ { 2 } [ n ] \left\{ \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \mathrm { e } ^ { \mathrm { j } \theta n } \mathrm { d } \theta \right\} \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.61}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] = \frac { \sin ( 3 \pi n / 4 ) } { \pi n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) , } & { \quad - \pi < \omega \leqslant \pi } \\
 { 0 , } & { \quad \sharp \mathcal { H } \sharp . } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } [ n ] = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left[ Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta \right]\tag{5.63}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \displaystyle \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } \widehat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta } & { } & \\ { = \displaystyle \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { \infty } \widehat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \o

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = x _ { 1 } [ n ] x _ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) ~ = ~ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta\tag{5.64}
$$

$$
x _ { 1 } [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \mathrm { e } ^ { \mathrm { j } \theta n } \mathrm { d } \theta\tag{5.60}
$$

于是有

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x _ { 2 } [ n ] \left\{ \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \mathrm { e } ^ { \mathrm { j } \theta n } \mathrm { d } \theta \right\} \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.

61}
$$

交换求和与积分次序，可得

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) \left[ \sum _ { n = - \infty } ^ { + \infty } x _ { 2 } [ n ] \mathrm { e } ^ { - \mathrm { j } ( \omega - \theta ) n } \right] \mathrm { d } \theta\tag{5.62}
$$

上式方括号内的和就是 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \left( \omega - \theta \right) } \right)$ ，结果式(5.62)就变成

$$
\left[ Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 \pi } \int _ { 2 \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta \right]\tag{5.63}
$$

式(5.

63}
$$

式(5.63)就相应于 $X _ { 1 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 和 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 的周期卷积，并且在这个式子中的积分可以在任意2π长度的区间内进行。卷积的一般形式(积分区间从-∞到 $+ \infty )$ 常称为非周期卷积，以与周期卷积相区分。周期卷积的机理最好通过例子来说明。

例5.

周期卷积的机理最好通过例子来说明。

例5.15 有一个信号 $\pmb { x } [ \pmb { n } ]$ ，它为另外的两个信号的乘积，求其傅里叶变换 $X ( \mathrm { { e } ^ { j \omega } ) }$ ，即

$$
x [ n ] = x _ { 1 } [ n ] x _ { 2 } [ n ]
$$

其中，

$$
x _ { 1 } [ n ] = \frac { \sin ( 3 \pi n / 4 ) } { \pi n }
$$

且

$$
x _ { 2 } [ n ] = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

根据式(5.63)的相乘性质知道， $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 是 $X _ { 1 } ( \mathbf { e } ^ { \mathsf { j } \omega } )$ 和 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 的周期卷积，其中式(5.63)的积分可以在任意2π长度的区间内进行。

63)的积分可以在任意2π长度的区间内进行。现选取积分区间为 $- \pi < \theta \leqslant \pi$ ，可得

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) ~ = ~ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta\tag{5.64}
$$

式(5.64)类似于非周期卷积，除了积分是限制在区间 $- \pi < \theta \leqslant \pi \mathrm { i } \dot { \mathfrak { X } } - , :$ 点外。然而，这个式子可以转换成一般的卷积，定义

$$
\hat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { X _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) ,

} & { \quad - \pi < \omega \leqslant \pi } \\
 { 0 , } & { \quad \sharp \mathcal { H } \sharp . } \end{array} \right.
$$

然后，在式(5.64)中用 ${ \hat { X } } _ { 1 } ( \mathbf { e } ^ { \mathbf { j } \theta } )$ 替代 $X _ { \mathfrak { r } } ( \mathbf { e } ^ { \mathfrak { j } \theta } )$ ，并利用1θ1 > π时 ${ \hat { X } } _ { 1 } ( \mathbf { e } ^ { \mathbf { j } \theta } )$ 为零，就有

$$
\begin{array} { r l r } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \displaystyle \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } \widehat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta } & { } & \\
 { = \displaystyle \frac { 1 } { 2 \pi } \int _ { - \infty } ^ {

( \omega - \theta ) } ) \mathrm { d } \theta } & { } & \\
 { = \displaystyle \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { \infty } \widehat { X } _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \theta } ) X _ { 2 } ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta } & { } & \end{array}
$$

因此， $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 是矩形脉冲 $\cdot ( \mathrm { { \bf e } } ^ { \mathrm { i } \omega } )$ 和周期方波 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 的非周期卷积的 $\frac { 1 } { 2 \pi }$ 倍， $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 和 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 如图5.19所示。

{ { j } } \omega } )$ 和 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 如图5.19所示。这一卷积的结果就是傅里叶变换 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ ，如图5.20所示。

---

## 第 270 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表 5.1 傅里叶变换性质
Context: 表5.1综合了离散时间傅里叶变换的若干重要性质，并指出在文中讨论它们的节号。表5.2汇总了一些基本而最重要的离散时间傅里叶变换对，其中大多数在文中的例子里都曾导出过。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.20 例 5.15 周期卷积的结果
Context: 5.6 傅里叶变换性质和基本傅里叶变换对列表

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 5.19 代表 $X _ { 1 } ( { \boldsymbol { \mathrm { e } } } ^ { \mathrm { i } \omega } )$ 的一个周期的 $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 及 $X _ { 2 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ o $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 和$X _ { 2 } \left( \mathbf { e }

[图像描述] part02_3bc55216ee3d1f6355659aa078d8ce6f16a0ca348e3fe2b03ef3c50ab9996716.jpg

教材表格截图，编号5.3.1至5.3.9的中文名称与公式对照。

表5.2汇总了一些基本而最重要的离散时间傅里叶变换对，其中大多数在文中的例子里都曾导出过。 248
Structured table: <table><tr><td rowspan=1 colspan=1>节  号         性  质       非周期信号                            傅里叶变换</td>
</tr>
<tr><td rowspan=1 colspan=1> ${ \pmb x } [ { \pmb n } ]$                                    $\begin{array} { l } { X ( \mathrm { { e } } ^ { \mathrm { { \it { j \omega } } } } ) } \\
 { Y ( \mathrm { { e } } ^ { \mathrm { { \it { j \omega } } } } ) } \end{array} \bigg \}$ 周期的，周期为 $_ { 2 \pi }$  $\gamma [ n ]$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.

} )$ o $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 和$X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 的线性卷积就相应于 $\ i X _ { 1 } ( e ^ { j \omega } )$ 和 $X _ { 2 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 的周期卷积
Context: 247

3.2              线性         $\pmb { a x } [ \pmb { n } ] + b \pmb { y } [ \pmb { n } ]$                           $a X ( \mathrm { e } ^ { \mathrm { i } \omega } ) + b Y ( \mathrm { e } ^ { \mathrm { i } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.3              时移         ${ \pmb x } \left[ { \pmb n } - { \pmb n } _ { 0 } \right]$                                $\mathbf { e _ { \theta } } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathbf { \partial } \mathbf { e } ^ { \mathrm { j } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.

3.3              频移          $\mathbf { e } ^ { \mathrm { i } \omega _ { 0 } n } { \pmb x } [ n ]$                                $X ( { \mathrm { e } } ^ { \mathrm { { j } } ( \omega - \omega _ { 0 } ) } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.4              共轭         ${ \pmb x } ^ { \star } \left[ { \pmb n } \right]$                                  $X ^ { \bullet } \left( e ^ { - j \omega } \right)$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.6            时间反转       $x [ - n ]$                                  $X ( \textbf { e } ^ { - \mathrm { i } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1> ${ \pmb x } _ { ( k ) } \left[ { \pmb n } \right] = \left\{ _ { 0 ,

} ^ { { \pmb x } \left[ { n } / { k } \right] } \right.$ ，n为k的倍数5.3.7时域扩展      $X ( e ^ { \mathrm { j } k \omega } )$ n不为k的倍数</td>
</tr>
<tr><td rowspan=1 colspan=1>5.4                卷积         ${ \pmb x } [ { \pmb n } ] * { \pmb y } [ { \pmb n } ]$                             $X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) Y ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.

5                相乘         ${ \pmb x } [ { \pmb n } ] { \pmb y } [ { \pmb n } ]$                                $\frac { 1 } { 2 \pi } { \int _ { \partial \pi } X ( \mathrm { e } ^ { \mathrm { j } \theta } ) Y ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.5            时域差分       ${ \pmb x } [ { \pmb n } ] - { \pmb x } [ { \pmb n } - 1 ]$                          $( 1 - e ^ { - \mathrm { i } \omega } ) X ( \mathrm { e } ^ { \mathrm { i } \omega } )$ </td>
</tr>
</table>

图 5.19 代表 $X _ { 1 } ( { \boldsymbol { \mathrm { e } } } ^ { \mathrm { i } \omega } )$ 的一个周期的 $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 及 $X _ { 2 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ o $\hat { X } _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 和$X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ 的线性卷积就相应于 $\ i X _ { 1 } ( e ^ { j \omega } )$ 和 $X _ { 2 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 的周期卷积

图 5.20 例 5.15 周期卷积的结果

5.6 傅里叶变换性质和基本傅里叶变换对列表

表5.1综合了离散时间傅里叶变换的若干重要性质，并指出在文中讨论它们的节号。表5.

1综合了离散时间傅里叶变换的若干重要性质，并指出在文中讨论它们的节号。表5.2汇总了一些基本而最重要的离散时间傅里叶变换对，其中大多数在文中的例子里都曾导出过。

<table><tr><td rowspan=1 colspan=1>节  号         性  质       非周期信号                            傅里叶变换</td>
</tr>
<tr><td rowspan=1 colspan=1> ${ \pmb x } [ { \pmb n } ]$                                    $\begin{array} { l } { X ( \mathrm { { e } } ^ { \mathrm { { \it { j \omega } } } } ) } \\
 { Y ( \mathrm { { e } } ^ { \mathrm { { \it { j \omega } } } } ) } \end{array} \bigg \}$ 周期的，周期为 $_ { 2 \pi }$  $\gamma [ n ]$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.

3.2              线性         $\pmb { a x } [ \pmb { n } ] + b \pmb { y } [ \pmb { n } ]$                           $a X ( \mathrm { e } ^ { \mathrm { i } \omega } ) + b Y ( \mathrm { e } ^ { \mathrm { i } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.3              时移         ${ \pmb x } \left[ { \pmb n } - { \pmb n } _ { 0 } \right]$                                $\mathbf { e _ { \theta } } ^ { - \mathrm { j } \omega n _ { 0 } } X ( \mathbf { \partial } \mathbf { e } ^ { \mathrm { j } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.3              频移          $\mathbf { e } ^ { \mathrm { i } \omega _ { 0 } n } { \pmb x } [ n ]$                                $X ( { \mathrm { e } } ^ { \mathrm { { j } } ( \omega - \omega _ { 0 } ) } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.

3.4              共轭         ${ \pmb x } ^ { \star } \left[ { \pmb n } \right]$                                  $X ^ { \bullet } \left( e ^ { - j \omega } \right)$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.6            时间反转       $x [ - n ]$                                  $X ( \textbf { e } ^ { - \mathrm { i } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1> ${ \pmb x } _ { ( k ) } \left[ { \pmb n } \right] = \left\{ _ { 0 , } ^ { { \pmb x } \left[ { n } / { k } \right] } \right.$ ，n为k的倍数5.3.7时域扩展      $X ( e ^ { \mathrm { j } k \omega } )$ n不为k的倍数</td>
</tr>
<tr><td rowspan=1 colspan=1>5.

7时域扩展      $X ( e ^ { \mathrm { j } k \omega } )$ n不为k的倍数</td>
</tr>
<tr><td rowspan=1 colspan=1>5.4                卷积         ${ \pmb x } [ { \pmb n } ] * { \pmb y } [ { \pmb n } ]$                             $X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) Y ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.5                相乘         ${ \pmb x } [ { \pmb n } ] { \pmb y } [ { \pmb n } ]$                                $\frac { 1 } { 2 \pi } { \int _ { \partial \pi } X ( \mathrm { e } ^ { \mathrm { j } \theta } ) Y ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>5.3.

3.5            时域差分       ${ \pmb x } [ { \pmb n } ] - { \pmb x } [ { \pmb n } - 1 ]$                          $( 1 - e ^ { - \mathrm { i } \omega } ) X ( \mathrm { e } ^ { \mathrm { i } \omega } )$ </td>
</tr>
</table>
表 5.1 傅里叶变换性质

---

## 第 271 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (续表)
Context: 信号与系统(第二版)
Structured table: <table><tr><td>节 号</td>
<td>性 质</td>
<td>非周期信号</td>
<td>傅里叶变换</td>
</tr>
<tr><td>5.3.5</td>
<td>累加</td>
<td> $\sum _ { k = - \infty } ^ { n } x [ k ]$ </td>
<td> $\frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi X ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi k )$ </td>
</tr>
<tr><td>5.3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表 5.2 基本傅里叶变换对
Context: 第 5 章 离散时间傅里叶变换
Structured table: <table><tr><td>信 号</td>
<td>傅里叶变换</td>
<td>傅里叶级数系数(若为周期的)</td>
</tr>
<tr><td> $\sum _ { k = \left( N \right) } a _ { k } \mathrm { e } ^ { \mathrm { j } k \left( 2 \pi \sqrt { N } \right) n }$ </td>
<td> $2 \pi \sum _ { k = - \infty } ^ { + \infty } a _ { k } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> ${

[图像描述] part02_0f162db423f7ab44388dbb436a42ec604a4eaa35fbb257d8e0d9fcce5a21913d.jpg

教材表格截图，多列中文说明与求和公式，为性质对照表。

[图像描述] part02_206fc46d4153a62e263cf5dfebb2928f68819ec4e2310462f635827cf1d5a640.jpg

教材表格截图，多列公式推导，含求和与积分表达式。

{ k = - \infty } ^ { + \infty } a _ { k } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> ${ \pmb { a } } _ { { \pmb { k } } }$  (a)  $\omega _ { 0 } = \frac { 2 \pi m } { N }$ </td>
</tr>
<tr><td> $\mathrm { e } ^ { \mathrm { i } \omega 0 ^ { n } }$ </td>
<td> $2 \pi \sum _ { t = - \infty } ^ { + \infty } \delta ( \omega - \omega _ { 0 } - 2 \pi l )$ </td>
<td> $a _ { k } = { \displaystyle \int _ { 0 } ^ { 1 } } \phantom { { | } } _ { }$   $k = m , m \pm N , m \pm 2 N ,

3.8</td>
<td>频域微分</td>
<td> $n \pmb { x } [ n ]$ </td>
<td> $\mathrm { j } \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega }$   $\int X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) = X ^ { \ast } \left( { \mathrm { \bf ~ e } } ^ { - \mathrm { i } \omega } \right)$ </td>
</tr>
<tr><td>5.3.4</td>
<td>实信号的共轭对称性</td>
<td> ${ \pmb x } [ { \pmb n } ]$  为实信号</td>
<td> ${ \mathcal { R } } e ^ { \{ \mathbf { \psi } X ( { \mathrm { e } } ^ { \mathrm { j } \omega } ) \} } = { \mathcal { R } } e ^ { \{ \mathbf { \psi } X ( { \mathrm { e } } ^ { - { \mathrm

} = { \displaystyle \int _ { 0 } ^ { 1 } } \phantom { { | } } _ { }$   $k = m , m \pm N , m \pm 2 N , \cdots$  其他  $\frac { \omega _ { 0 } } { 2 \pi } ;

_ { }$   $k = m , m \pm N , m \pm 2 N , \cdots$  其他  $\frac { \omega _ { 0 } } { 2 \pi } ;$  (b) 无理数表明信号是非周期的</td>
</tr>
<tr><td> $\cos \omega _ { 0 } n$ </td>
<td> $\pi \sum _ { t = - \infty } ^ { + \infty } \{ \delta ( \omega - \omega _ { 0 } - 2 \pi l ) + $   $\delta ( \omega + \omega _ { 0 } - 2 \pi l ) \mid$ </td>
<td> $\omega _ { 0 } = \frac { 2 \pi m } { N }$  (a)  $a _ { k } = { \left\{ \begin{array} { l l } { { \displaystyle { \frac { 1 } { 2 } } , } } & { { ~ k = \pm m , \pm m \pm N ,

^ { \mathrm { j } \omega } ) \} } = { \mathcal { R } } e ^ { \{ \mathbf { \psi } X ( { \mathrm { e } } ^ { - { \mathrm { j } } \omega } ) \} }$   $I m \} X ( \mathrm {  ~ e ~ } ^ { \mathrm { j } \omega } ) \} \ = \ - I m \mathr
m {  ~ \backslash ~ } X ( \mathrm {  ~ e ~ } ^ { - \mathrm { j } \omega } ) \}$   $1 X ( { \mathrm { ~ e } } ^ { { \mathrm { { j } } } \omega } ) \mid \ = \mid X ( { \mathrm { ~ e } } ^ { - { \mathrm { { j } } } \omega } ) \mid$   $\displaystyle \boldsymbol { \cdot } \ll \boldsymbol { X } ( \mathrm 
{ e } ^ { \mathrm { i } \omega } ) = - \ \boldsymbol { \cdot } \ll \boldsymbol { X } ( \mathrm { e } ^ { \mathrm { - \ j } \omega } )$

} } & { { ~ k = \pm m , \pm m \pm N , \pm m \pm 2 N , \cdots } } \\
 { { 0 , } } & { { \updownarrow \nmid \nmid k } } \end{array} \right. }$   $\frac { \omega _ { 0 } } { 2 \pi }$  (b) 无理数表明信号是非周期的</td>
</tr>
<tr><td> $\sin \omega _ { 0 } n$ </td>
<td>(a)  $\frac { \pi } { \mathrm { ~ j ~ } } \sum _ { l = - \infty } ^ { + \infty } \mathrm { ~ \left\{ ~ \right.}

} ^ { \mathrm { i } \omega } ) = - \ \boldsymbol { \cdot } \ll \boldsymbol { X } ( \mathrm { e } ^ { \mathrm { - \ j } \omega } )$ </td>
</tr>
<tr><td>5.3.4</td>
<td>实偶信号的对称性</td>
<td> $X [ n ]$  为实偶信号</td>
<td> $X ( \mathbf { \vec { e } } ^ { \mathrm { i } \omega } )$  为实偶</td>
</tr>
<tr><td>5.3.4</td>
<td>实奇信号的对称性</td>
<td> $X [ n ]$  为实奇信号</td>
<td> $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$  纯虚且为奇</td>
</tr>
<tr><td>5.3.

\delta ( \omega \sim \omega _ { 0 } \mathrm { ~ - ~ }  2 \pi l ) \mathrm { ~ - ~ } $   $\delta ( \omega + \omega _ { 0 } \ : - 2 \pi l ) \mid$  (b)</td>
<td> $\omega _ { 0 } = \frac { 2 \pi r } { N }$   $a _ { k } = \left\{ \begin{array} { l l } { \displaystyle \frac { 1 } { 2 \mathrm { j } } , \quad k = r , r \pm N , r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle - \frac { 1 } { 2 \mathrm { j } } , \quad k = - r , - r \pm N , - r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle 0 , \quad \ n H / \ n H } \end{array} \right.

3.4</td>
<td>实信号的 奇偶分解</td>
<td> $X _ { e } [ n ] = { \mathcal { E } } { \mathcal { \nu } } \{ x [ n ] \}$   $[ { \pmb x } [ { \pmb n } ] \nrightarrow \pmb { \mathcal { W } } \ddot { \pmb x } ]$   $X _ { o } [ n ] = O d \uparrow \times [ n ] \}$   $[ x [ n ] \nrightarrow \mathbb { Y } \nrightarrow ]$ </td>
<td> ${ \mathcal { R } } e \{ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \}$   $\mathrm { j } I m \} X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \}$ </td>
</tr>
<tr><td>5.3.

- r \pm N , - r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle 0 , \quad \ n H / \ n H } \end{array} \right.$  无理数表明信号是非周期的</td>
</tr>
<tr><td> $\boldsymbol { x } \bigl [ \mathop { n } \bigr ] = 1$ </td>
<td> $2 \pi \sum _ { i = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi l )$ </td>
<td> $\frac { \omega _ { 0 } } { 2 \pi }$   $a _ { k } = \left\{ \begin{array} { l l } { { 1 , } } & { { k = 0 , \pm N , \pm 2 N , \cdots } } \\
 { { 0 , } } & { { \sharp \sharp \sharp } } \end{array} \right.$ </td>
</tr>
</table>

3.9</td>
<td></td>
<td>非周期信号的帕斯瓦尔定理  $\sum _ { n = - \infty } ^ { + \infty } \mid x [ n ] \mid ^ { 2 } \ = \ { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } \mid X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mid ^ { 2 } \mathrm { d } \omega$ </td>
<td></td>
</tr>
</table>

<table><tr><td>节 号</td>
<td>性 质</td>
<td>非周期信号</td>
<td>傅里叶变换</td>
</tr>
<tr><td>5.3.5</td>
<td>累加</td>
<td> $\sum _ { k = - \infty } ^ { n } x [ k ]$ </td>
<td> $\frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \pi X ( \mathrm { e } ^ { \mathrm { j 0 } } ) \sum _ { k = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi k )$ </td>
</tr>
<tr><td>5.3.

3.8</td>
<td>频域微分</td>
<td> $n \pmb { x } [ n ]$ </td>
<td> $\mathrm { j } \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega }$   $\int X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) = X ^ { \ast } \left( { \mathrm { \bf ~ e } } ^ { - \mathrm { i } \omega } \right)$ </td>
</tr>
<tr><td>5.3.4</td>
<td>实信号的共轭对称性</td>
<td> ${ \pmb x } [ { \pmb n } ]$  为实信号</td>
<td> ${ \mathcal { R } } e ^ { \{ \mathbf { \psi } X ( { \mathrm { e } } ^ { \mathrm { j } \omega } ) \} } = { \mathcal { R } } e ^ { \{ \mathbf { \psi } X ( { \mathrm { e } } ^ { - { \mathrm { j } } \omega } ) \} }$   $I m \} X ( \mathrm {  ~ e ~ } ^ { \mathrm { j } \omega } ) \} \ = \ - I m \mathr
m {  ~ \backslash ~ } X (

$I m \} X ( \mathrm {  ~ e ~ } ^ { \mathrm { j } \omega } ) \} \ = \ - I m \mathr
m {  ~ \backslash ~ } X ( \mathrm {  ~ e ~ } ^ { - \mathrm { j } \omega } ) \}$   $1 X ( { \mathrm { ~ e } } ^ { { \mathrm { { j } } } \omega } ) \mid \ = \mid X ( { \mathrm { ~ e } } ^ { - { \mathrm { { j } } } \omega } ) \mid$   $\displaystyle \boldsymbol { \cdot } \ll \boldsymbol { X } ( \mathrm 
{ e } ^ { \mathrm { i } \omega } ) = - \ \boldsymbol { \cdot } \ll \boldsymbol { X } ( \mathrm { e } ^ { \mathrm { - \ j } \omega } )$ </td>
</tr>
<tr><td>5.3.4</td>
<td>实偶信号的对称性</td>
<td> $X [ n ]$  为实偶信号</td>
<td> $X ( \mathbf { \vec { e } } ^ { \mathrm { i } \omega } )$  为实偶</td>
</tr>
<tr><td>5.3.

3.4</td>
<td>实奇信号的对称性</td>
<td> $X [ n ]$  为实奇信号</td>
<td> $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$  纯虚且为奇</td>
</tr>
<tr><td>5.3.4</td>
<td>实信号的 奇偶分解</td>
<td> $X _ { e } [ n ] = { \mathcal { E } } { \mathcal { \nu } } \{ x [ n ] \}$   $[ { \pmb x } [ { \pmb n } ] \nrightarrow \pmb { \mathcal { W } } \ddot { \pmb x } ]$   $X _ { o } [ n ] = O d \uparrow \times [ n ] \}$   $[ x [ n ] \nrightarrow \mathbb { Y } \nrightarrow ]$ </td>
<td> ${ \mathcal { R } } e \{ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \}$   $\mathrm { j } I m \} X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \}$ </td>
</tr>
<tr><td>5.3.9</td>
<td></td>
<td>非周期信号的帕斯瓦尔定理

3.9</td>
<td></td>
<td>非周期信号的帕斯瓦尔定理  $\sum _ { n = - \infty } ^ { + \infty } \mid x [ n ] \mid ^ { 2 } \ = \ { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } \mid X ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mid ^ { 2 } \mathrm { d } \omega$ </td>
<td></td>
</tr>
</table>
(续表)

<table><tr><td>信 号</td>
<td>傅里叶变换</td>
<td>傅里叶级数系数(若为周期的)</td>
</tr>
<tr><td> $\sum _ { k = \left( N \right) } a _ { k } \mathrm { e } ^ { \mathrm { j } k \left( 2 \pi \sqrt { N } \right) n }$ </td>
<td> $2 \pi \sum _ { k = - \infty } ^ { + \infty } a _ { k } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> ${ \pmb { a } } _ { { \pmb { k } } }$  (a)  $\omega _ { 0 } = \frac { 2

{ N } \Big )$ </td>
<td> ${ \pmb { a } } _ { { \pmb { k } } }$  (a)  $\omega _ { 0 } = \frac { 2 \pi m } { N }$ </td>
</tr>
<tr><td> $\mathrm { e } ^ { \mathrm { i } \omega 0 ^ { n } }$ </td>
<td> $2 \pi \sum _ { t = - \infty } ^ { + \infty } \delta ( \omega - \omega _ { 0 } - 2 \pi l )$ </td>
<td> $a _ { k } = { \displaystyle \int _ { 0 } ^ { 1 } } \phantom { { | } } _ { }$   $k = m , m \pm N , m \pm 2 N , \cdots$  其他  $\frac { \omega _ { 0 } } { 2 \pi } ;

_ { }$   $k = m , m \pm N , m \pm 2 N , \cdots$  其他  $\frac { \omega _ { 0 } } { 2 \pi } ;$  (b) 无理数表明信号是非周期的</td>
</tr>
<tr><td> $\cos \omega _ { 0 } n$ </td>
<td> $\pi \sum _ { t = - \infty } ^ { + \infty } \{ \delta ( \omega - \omega _ { 0 } - 2 \pi l ) + $   $\delta ( \omega + \omega _ { 0 } - 2 \pi l ) \mid$ </td>
<td> $\omega _ { 0 } = \frac { 2 \pi m } { N }$  (a)  $a _ { k } = { \left\{ \begin{array} { l l } { { \displaystyle { \frac { 1 } { 2 } } , } } & { { ~ k = \pm m , \pm m \pm N , \pm m \pm 2 N , \cdots } } \\
 { { 0 , } } & { { \updownarrow \nmid \nmid k } } \end{array} \right.

\pm m \pm 2 N , \cdots } } \\
 { { 0 , } } & { { \updownarrow \nmid \nmid k } } \end{array} \right. }$   $\frac { \omega _ { 0 } } { 2 \pi }$  (b) 无理数表明信号是非周期的</td>
</tr>
<tr><td> $\sin \omega _ { 0 } n$ </td>
<td>(a)  $\frac { \pi } { \mathrm { ~ j ~ } } \sum _ { l = - \infty } ^ { + \infty } \mathrm { ~ \left\{ ~ \right.} \delta ( \omega \sim \omega _ { 0 } \mathrm { ~ - ~ }  2 \pi l ) \mathrm { ~ - ~ } $   $\delta ( \omega + \omega _ { 0 } \ : - 2 \pi l ) \mid$  (b)</td>
<td> $\omega _ { 0 } = \frac { 2 \pi r } { N }$   $a _ { k } = \left\{ \begin{array} { l l } { \displaystyle \frac { 1 } { 2 \mathrm { j } } , \quad k = r , r \pm N , r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle - \frac { 1 } { 2 \mathrm { j } } ,

\quad k = r , r \pm N , r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle - \frac { 1 } { 2 \mathrm { j } } , \quad k = - r , - r \pm N , - r \pm 2 N , \cdots } \\
 { \quad } \\
 { \displaystyle 0 , \quad \ n H / \ n H } \end{array} \right.$  无理数表明信号是非周期的</td>
</tr>
<tr><td> $\boldsymbol { x } \bigl [ \mathop { n } \bigr ] = 1$ </td>
<td> $2 \pi \sum _ { i = - \infty } ^ { + \infty } \delta ( \omega - 2 \pi l )$ </td>
<td> $\frac { \omega _ { 0 } } { 2 \pi }$   $a _ { k } = \left\{ \begin{array} { l l } { { 1 , } } & { { k = 0 , \pm N , \pm 2 N , \cdots } } \\
 { { 0 , } } & { { \sharp \sharp \sharp } } \end{array} \right.$ </td>
</tr>
</table>
表 5.2 基本傅里叶变换对
