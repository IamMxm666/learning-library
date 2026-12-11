# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 4/14 部分

---

## 第 145 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
e _ { N } ( t ) = x ( t ) - x _ { N } ( t ) = x ( t ) - \sum _ { k = - N } ^ { + N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.48}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { N } ( t ) = \sum _ { k = - N } ^ { N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.47}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{3.50}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
E _ { N } = \int _ { T } | e _ { N } ( t ) | ^ { 2 } \mathrm { d } t\tag{3.49}
$$

3.4 傅里叶级数的收敛

虽然欧拉和拉格朗日对例3.3和例3.4的结果一直是很满意的，但是他们都反对例3.5的情况。因为例3.5中x(t)是不连续的，而每个谐波分量却都是连续的。另一方面，傅里叶研究了同一个例子，并且认为方波的傅里叶级数表示也是对的。事实上，傅里叶坚持的是任何周期信号都能用傅单叶级数表示！虽然这一点并不完全正确，但傅单叶级数的确能用于表示相当广泛的一类周期信号，其中包括周期方波和其他本书将要涉及并在实际中很重要的一些周期信号。

为了对所给的周期方波例子有更进一步的理解，并更为一般地看看傅里叶级数表示的有效性问题，先来研究一个周期信号 ${ \boldsymbol { x } } ( t )$ 用成谐波关系的有限项复指数信号的线性组合来近似的问题；也就是说，用下列有限项级数：

$$
x _ { N } ( t ) = \sum _ { k = - N } ^ { N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.47}
$$

来近似 $x ( t )$ 的问题。令 $e _ { N } ( t )$ 为近似误差

$$
e _ { N } ( t ) = x ( t ) - x _ { N } ( t ) = x ( t ) - \sum _ { k = - N } ^ { + N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.48}
$$

为了确定近似的程度，需要对近似误差的大小给出一种定量的度量。

48}
$$

为了确定近似的程度，需要对近似误差的大小给出一种定量的度量。所采用的标准是在一个周期内误差的能量：

$$
E _ { N } = \int _ { T } | e _ { N } ( t ) | ^ { 2 } \mathrm { d } t\tag{3.49}
$$

在习题3.66中已证明，要使误差能量最小，对式(3.47)各系数的特别选取是

$$
a _ { k } = { \frac { 1 } { T } } \int _ { T } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{3.50}
$$

把式(3.50)和式(3.39)进行比较可以发现，这与确定傅里叶级数系数的表示式是一致的。

50}
$$

把式(3.50)和式(3.39)进行比较可以发现，这与确定傅里叶级数系数的表示式是一致的。由此得到：如果 ${ \pmb x } ( t )$ 能展开成傅里叶级数，那么当把这一无穷项级数在所要求的某一项处截断时，这就是仅用成谐波关系的有限项复指数来近似 ${ \pmb x } ( { \pmb t } )$ 的最佳近似。随着N的增加，附加上新的项，$\scriptstyle { E _ { N } }$ 减小。事实上，如果 ${ \boldsymbol { x } } ( t )$ 有一个傅里叶级数展开式，那么随着N→∞， ${ \cal { E } } _ { N }$ 的极限就是零。

现在再回到这样一个问题上来，即一个周期信号 ${ \boldsymbol { x } } ( t )$ 什么时候才确实具有一个傅里叶级数的表示。当然，对于任何周期信号，总是能用式(3.

当然，对于任何周期信号，总是能用式(3.39)求得一组傅里叶系数。然而，在某些情况下式(3.39)的积分可能不收敛；也就是说，对某些 ${ \pmb a } _ { { \pmb k } }$ 求得的值可能是无穷大。而且，即使从式(3.39)求得的全部系数都是有限值，当把这些系数代入式(3.38)中时，所得到的无限项级数也可能不收敛于原来的信号x(t)。

所幸的是，对大部分周期性信号而言不存在任何收敛上的困难。例如，全部连续的周期信号都有一个傅里叶级数表示，使其近似误差能量 $\scriptstyle { E _ { N } }$ 随着N趋于无穷大而趋于零。这一点对很多不连续信号也是对的。由于考虑包括像以上讨论的方波这样一些不连续信号是很有用的，因此值得对收敛问题进行稍许详细一些的研究。

有两类稍微有些不同的条件，如果一个周期信号满足这些条件，就能保证该信号能用傅里叶级数来表示。在讨论这些问题时，我们不打算给出完整的数学证明，更为严谨的讨论可以从很多有关傅里叶分析的教科书中找到①。

① 例如，可参阅 R. V. Churchill 所著 Fourier Series and Boundary Value Problems. 3rd ed. (New York: McGraw-Hill BookCompany, 1978), W. Kaplan所著 Operational Methods for Linear Systems ( Reading, MA: Addison-Wesley PublishingCompany，1962)，以及在 110 页脚注中提及的 Dym 和 McKean的书。

---

## 第 146 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left| a _ { k } \right| \leqslant { \frac { 1 } { T } } \int _ { T } \left| x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \right| \mathrm { d } t = { \frac { 1 } { T } } \int _ { T } \left| x ( t ) \right| \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } | x ( t ) | ^ { 2 } \mathrm { d } t < \infty\tag{3.51}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \frac { 1 } { t } , \quad 0 < t \leqslant 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } \left| x ( t ) \right| \mathrm { d } t < \infty\tag{3.56}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } | e ( t ) | ^ { 2 } \mathrm { d } t = 0\tag{3.54}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } \left\{ x ( t ) \right\} \mathrm { d } t < \infty
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
e ( t ) = x ( t ) - \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.53}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } \ell }\tag{3.55}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { N } ( t ) = \sum _ { k = - N } ^ { + N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.52}
$$

可以用傅里叶级数表示的一类周期信号 ${ \pmb x } ( t )$ 是它在一个周期内能量有限的信号，即

$$
\int _ { T } | x ( t ) | ^ { 2 } \mathrm { d } t < \infty\tag{3.51}
$$

当满足这一条件时，就能保证由式(3.39)求得的各系数 ${ \pmb a } _ { \pmb k }$ 是有限值。进一步，若令 ${ \pmb x } _ { N } \left( t \right)$ 是对${ \pmb x } ( t )$ 的近似，而 ${ \pmb x } _ { N } ( t )$ 是用 $| k | \leqslant N$ 时的这些系数得到的，即

$$
x _ { N } ( t ) = \sum _ { k = - N } ^ { + N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.52}
$$

那么就能保证近似误差中的能量 ${ \cal { E } } _ { N } [$ 由式(3.

52}
$$

那么就能保证近似误差中的能量 ${ \cal { E } } _ { N } [$ 由式(3.49)定义]，随着所增加的项数愈来愈多，即N趋于无穷大而收敛于零。这也就是说，如果定义一个误差函数为

$$
e ( t ) = x ( t ) - \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.53}
$$

那么就有

$$
\int _ { T } | e ( t ) | ^ { 2 } \mathrm { d } t = 0\tag{3.54}
$$

正如在本节末尾的一个例子中将看到的，式(3.54)并不意味着信号 ${ \boldsymbol { x } } ( t )$ 和它的傅里叶级数表示

$$
\sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } \ell }\tag{3.

55}
$$

在每一个t值上都相等，而只表示两者没有任何能量上的差别。

当 ${ \pmb x } ( t )$ 在一个周期内具有有限能量时就保证收敛，这在实际中是很有用的。这时式(3.54)代表的是 ${ \pmb x } ( t )$ 和它的傅里叶级数表示之间没有能量上的差别。因为实际系统都是对信号能量做出响应，从这个角度讲， ${ \pmb x } ( t )$ 和它的傅里叶级数表示就是不可区分的了。由于要研究的大多数周期信号在一个周期内的能量都是有限的，因此它们都有傅里叶级数的表示。然后，狄里赫利得到了另一组条件，这组条件对于我们所关注的信号也基本上都能满足。

然后，狄里赫利得到了另一组条件，这组条件对于我们所关注的信号也基本上都能满足。这组条件除了在某些对${ \boldsymbol { \mathscr { x } } } ( t )$ 不连续的孤立的t值外，保证 ${ \pmb x } ( t )$ 等于它的傅里叶级数表示；而在那些 ${ \pmb x } ( t )$ 不连续的点上，式(3.55)的无穷级数收敛于不连续点两边值的平均值。

狄里赫利条件如下所示。

条件1，在任何周期内， ${ \pmb x } ( t )$ 必须绝对可积(absolutely integrable)，即

$$
\int _ { T } \left| x ( t ) \right| \mathrm { d } t < \infty\tag{3.

56}
$$

与平方可积条件相同，这一条件保证了每一系数 $\pmb { a } _ { k }$ 都是有限值，因为

$$
\left| a _ { k } \right| \leqslant { \frac { 1 } { T } } \int _ { T } \left| x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \right| \mathrm { d } t = { \frac { 1 } { T } } \int _ { T } \left| x ( t ) \right| \mathrm { d } t
$$

所以，如果

$$
\int _ { T } \left\{ x ( t ) \right\} \mathrm { d } t < \infty
$$

则 $| a _ { k } | < \infty$ 。不满足狄里赫利第一条件的周期信号可以举例如下：

$$
x ( t ) = \frac { 1 } { t } , \quad 0 < t \leqslant 1
$$

也就是说，x(t)是周期的，周期为1。这个信号如图3.8(a)所示。

---

## 第 147 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 0 < t \leqslant 1\tag{3.57} $$ 如图3.8(b)所示。对此函数，其周期 $T = 1$ ，有 $$ \int _ { 0 } ^ { 1 } \left| x ( t ) \right| \mathrm { d } t < 1 $$ 然而，它在一个周期内有无限多的最大点和最小点。 图3.8 不满足狄里赫利条件的信号。(a)信号 $x ( t ) = 1 / t , 0 < t { \leqslant } 1 _ { \circ }$ 周期为1(该信号违反狄里赫利条件1)；(b)由式(3.57)定义的周期信号，它不满足条件2;(c)周期为8的一个周期信号，它不满足条件3。该信号 ${ \bf

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 然而，它在一个周期内有无限多的最大点和最小点。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sin { \left( \frac { 2 \pi } { t } \right) } , \quad 0 < t \leqslant 1\tag{3.57}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.8 不满足狄里赫利条件的信号。(a)信号 $x ( t ) = 1 / t ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { 1 } \left| x ( t ) \right| \mathrm { d } t < 1
$$

[图像描述] part01_07db229038f4547a2632518752d2c43710dc9e8d26684e8af5af7fbecf6986cf.jpg

连续信号x(t)波形，横轴t标有1、2；正弦振荡段与高频密集振荡段交替出现，幅度有起伏。

[图像描述] part01_1bd3848e54f0220edbe77b7d3736a56bf86bf32874a0600375b461f164331c45.jpg

周期奇异波形x(t)，在t=-1、0、1、2处有虚线渐近线，曲线分支向下发散。

sk, 1lib.sk, z-l.pdf: 图3.8 不满足狄里赫利条件的信号。(a)信号 $x ( t ) = 1 / t , 0 < t { \leqslant } 1 _ { \circ }$ 周期为1(该信号违反狄里赫利条件1)；(b)由式(3.57)定义的周期信号，它不满足条件2;

57)定义的周期信号，它不满足条件2;(c)周期为8的一个周期信号，它不满足条件3。

该信号 ${ \bf \nabla } \cdot { \bf \nabla } _ { { \pmb x } } ( { \pmb \ t } )$ 的值在区间 $0 \leqslant t < 8$ 内，随着从t到8的距离减半， $\boldsymbol { x } \left( \begin{array} { l } { t } \end{array} \right)$ 的值也减半，即 $x ( t ) = 1 ,

0 \leqslant t < 4 ; x ( t ) = 1 / 2 , 4 \leqslant t < 6 ; x ( t ) = 1 / 4 , 6 \leqslant t < 7 ; x ( t ) = 1 / 8 , 7 \leqslant t < 7 .

x ( t ) = 1 / 4 , 6 \leqslant t < 7 ; x ( t ) = 1 / 8 , 7 \leqslant t < 7 . 5$ ;等等
Context: 条件3在 ${ \boldsymbol { x } } ( t )$ 的任何有限区间内，只有有限个不连续点，而且在这些不连续点上，函数是有限值。

条件2 在任意有限区间内， ${ \pmb x } ( t )$ 具有有限个起伏变化；也就是说，在任何单个周期内， ${ \boldsymbol { x } } ( t )$ 的最大值和最小值的数目有限。

满足条件1而不满足条件2的一个函数是

$$
x ( t ) = \sin { \left( \frac { 2 \pi } { t } \right) } , \quad 0 < t \leqslant 1\tag{3.57}
$$

如图3.8(b)所示。对此函数，其周期 $T = 1$ ，有

$$
\int _ { 0 } ^ { 1 } \left| x ( t ) \right| \mathrm { d } t < 1
$$

然而，它在一个周期内有无限多的最大点和最小点。

图3.8 不满足狄里赫利条件的信号。(a)信号 $x ( t ) = 1 / t , 0 < t { \leqslant } 1 _ { \circ }$ 周期为1(该信号违反狄里赫利条件1)；(b)由式(3.57)定义的周期信号，它不满足条件2;(c)周期为8的一个周期信号，它不满足条件3。该信号 ${ \bf \nabla } \cdot { \bf \nabla } _ { { \pmb x } } ( { \pmb \ t } )$ 的值在区间 $0 \leqslant t < 8$ 内，随着从t到8的距离减半， $\boldsymbol { x } \left( \begin{array} { l } { t } \end{array} \right)$ 的值也减半，即 $x ( t ) = 1 , 0 \leqslant t < 4 ; x ( t ) = 1 / 2 , 4 \leqslant t < 6 ; x ( t ) = 1 / 4 , 6 \leqslant t < 7 ; x ( t ) = 1 / 8 , 7 \leqslant t < 7 . 5$ ;

5$ ;等等

条件3在 ${ \boldsymbol { x } } ( t )$ 的任何有限区间内，只有有限个不连续点，而且在这些不连续点上，函数是有限值。

不满足条件3的例子如图3.8(c)所示。这个信号 ${ \boldsymbol { x } } ( t )$ 的周期 $T = 8$ ，它是这样组成的：后一个阶梯的高度和宽度都是前一个阶梯的一半。可见 $x ( t )$ 在一个周期内的面积不会超过8，即满足条件1。但是不连续点的数目却是无穷多个，从而不满足条件3。

由图3.8给出的例子可知，一个不满足狄里赫利条件的信号，一般来说在自然界中都属于比较反常的信号，结果在实际场合不会出现。因此，傅里叶级数的收敛问题对本书要讨论的问题不具有特别重要的意义。

因此，傅里叶级数的收敛问题对本书要讨论的问题不具有特别重要的意义。对于一个不存在任何间断点的周期信号而言，傅里叶级数收敛，并且在每一点上该级数都等于原来的信号 ${ \boldsymbol { x } } ( t )$ 。对于在一个周期内存在有限数目不连续点的周期信号而言，除去那些孤立的不连续点外，其余所有点上傅里叶级数都等于原来的 ${ \pmb x } ( t )$ ；而在那些孤立的不连续点上，傅里叶级数收敛于不连续点处的值的平均值。在这种情况下，原来信号和它的傅里叶级数表示之间没有任何能量上的差别。因此，两者从所有实际目的来看可以认为是一样的；具体而言，因为两者只是在一些孤立点上有差异，所以两者在任意区间内的积分是一样的。

为此，在卷积的意义下，两者的特性是一样的，因而从线性时不变系统分析的角度来看，两个信号完全是一致的。

---

## 第 148 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，方波的傅里叶级数表示式的平方误差，如式(3.53)和式(3.54)所示，其面积也是零。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: t _ { 1 } }$ ，可以保证 $$ \operatorname* { l i m } _ { N \to \infty } x _ { N } ( t _ { 1 } ) = x ( t _ { 1 } ) $$ 因此，方波的傅里叶级数表示式的平方误差，如式(3.53)和式(3.54)所示，其面积也是零。 ![](images/part01_fdf7633c1e337a820ec8018b1adcb3b04672b2234b11b1ab5db4

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { N \to \infty } x _ { N } ( t _ { 1 } ) = x ( t _ { 1 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ) = x ( t _ { 1 } ) $$ 因此，方波的傅里叶级数表示式的平方误差，如式(3.53)和式(3.54)所示，其面积也是零。 图3.9 方波傅里叶级数表示的收敛：吉伯斯现象。图中对几个N值画出了有限项近似 $x _ { N } \left( \begin{arra

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _25363314652cb8e6295df18ff4ae0ada16d119df5478195211ad98ee8cb53b28.jpg) 图3.9 方波傅里叶级数表示的收敛：吉伯斯现象。图中对几个N值画出了有限项近似 $x _ { N } \left( \begin{array} { c c } { t } \end{array} \right) = \sum _ { k = - N } ^ { N } a _ { k } \mathrm { e }

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.9 方波傅里叶级数表示的收敛：吉伯斯现象。

[图像描述] part01_25363314652cb8e6295df18ff4ae0ada16d119df5478195211ad98ee8cb53b28.jpg

升余弦型曲线x_N(t)，N=1，在-T1至T1间呈拱形峰并叠加矩形窗，横轴t。

[图像描述] part01_5275aa108b5663d127fc446b8c306569eae127cb78f5aa2dc0442e6853ec246c.jpg

升余弦曲线x_N(t)，N=3，在-T1至T1间呈双峰拱形并叠加矩形窗函数。

[图像描述] part01_a37a55330523f22954dc5db260b84f59c9c15040c50aa2276bb597e0187b73b9.jpg

升余弦曲线x_N(t)，N=7，在-T1至T1间呈多孔起伏拱形并叠加矩形窗。

[图像描述] part01_cbe021f8375b13d2b5a9dfcb6d2fc7d0c1f8c9eb90e2847dc434297035228d0d.jpg

升余弦曲线x_N(t)，N=19，在-T1至T1间呈平顶带波纹拱形并叠加矩形窗。

sk, 1lib.sk, z-l.pdf: 图3.9 方波傅里叶级数表示的收敛：吉伯斯现象。图中对几个N值画出了有限项近似 $x _ { N } \left( \begin{array} { c c } { t } \end{array} \right) = \sum _ { k = - N } ^ { N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }$ 的波形
Context: 126

为了进一步理解对一个具有不连续点的周期信号，其傅里叶级数是如何收敛的，我们还是回到方波的例子。1898年①，美国物理学家米切尔森(AlbertMichelson)制作了一台谐波分析仪。该仪器可以计算任何一个周期信号 ${ \boldsymbol { \mathscr { x } } } \left( t \right)$ 的傅里叶级数截断后的近似式(3.52)，其中N可以算到$8 0 _ { \circ }$ 米切尔森用了很多函数来测试他的仪器，结果发现 ${ \boldsymbol x } _ { N } ( t )$ 都和 ${ \boldsymbol { x } } ( t )$ 非常一致。然而当他测试方波信号时，他得到了一个令他吃惊的重要结果！于是他根据这一结果而怀疑他的仪器是否有不完善的地方。他将这一问题写了一封信给著名的数学物理学家吉伯斯(Josiah Gibbs)，吉伯斯研究了这一结果，并于1899年发表了他的看法。

米切尔森所观察到的现象可以用图3.9来说明。图中，设x(t)是一个对称方波 $( T = 4 T _ { \mathfrak { r } } )$ 画出了对应几个N值时 ${ \pmb x } _ { N } \left( t \right)$ 的波形，并且在每一种情况下，都将部分和的结果套在原来的方波上，以便比较。因为方波满足狄里赫利条件，因此随着 $N \to \infty \ , \ x _ { N } ( t )$ 在不连续点的极限应该是不连续点处的平均值。从图3.9可以看到确实如此，因为对于任意的N来说， $x _ { N } \left( t \right)$ 在不连续点都具有这个平均值。

9可以看到确实如此，因为对于任意的N来说， $x _ { N } \left( t \right)$ 在不连续点都具有这个平均值。而且，对任何其他的t，例如 ${ \pmb t = t _ { 1 } }$ ，可以保证

$$
\operatorname* { l i m } _ { N \to \infty } x _ { N } ( t _ { 1 } ) = x ( t _ { 1 } )
$$

因此，方波的傅里叶级数表示式的平方误差，如式(3.53)和式(3.54)所示，其面积也是零。









图3.9 方波傅里叶级数表示的收敛：吉伯斯现象。图中对几个N值画出了有限项近似 $x _ { N } \left( \begin{array} { c c } { t } \end{array} \right) = \sum _ { k = - N } ^ { N } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }$ 的波形

① 用于这个例子的材料取自110页脚注中提及的Lanczos的著作。

---

## 第 149 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } a _ { k } } \\
 { y ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } b _ { k } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z ( t ) = A x ( t ) + B y ( t ) \overset { \mathcal { F S } } { \longleftrightarrow } c _ { k } = A a _ { k } + B b _ { k }\tag{3.58}
$$

对于这个例子，米切尔森所观察到的有趣现象是在不连续点附近部分和 ${ \mathfrak { x } } _ { N } \left( t \right)$ 所呈现的起伏，而且这个起伏的峰值大小似乎不随N的增大而下降！吉伯斯证明：情况确实是这样，而且也应该是这样。若不连续点处的高度是1，则部分和所呈现的峰值的最大值是1.09，即有9%的超量。无论N取多大，这个超量不变。对这个现象必须给予正确的解释！如前所述，对任何一个给定的t，例如 $t = t _ { 1 }$ ，部分和将会收敛于 $x ( t _ { 1 } )$ 的真正值，而在不连续点处将收敛于不连续点两边信号值之和的一半。然而，当 $t _ { 1 }$ 取得越接近不连续点时，为了把误差减小到低于某一给定值，N就必须取得越大。

于是，随着N的增加，部分和的起伏就向不连续点处压缩，但是对任何有限的N值，起伏的峰值大小保持不变，这就是吉伯斯现象(Gibbsphenomenon)。这个现象的含义是：一个不连续信号 $x ( t )$ 的傅里叶级数的截断近似 ${ \boldsymbol x } _ { N } ( t )$ ，一般来说，在接近不连续点处将呈现高频起伏和超量。而且，若在实际情况下利用这样一个近似式，就应该选择足够大的N，以保证这些起伏拥有的总能量可以忽略。当然，在极限情况下，我们知道近似误差的能量是零，而且一个不连续信号(如方波)的傅里叶级数表示是收敛的。

3.

3.5 连续时间傅里叶级数性质

前面曾提到过，傅里叶级数表示具有一系列重要的性质，这些性质对于在概念上深入理解这样的表示是很有用的；并且，它们还有助于简化求取很多信号傅里叶级数的复杂性。表3.1中综合列出了这些性质，其中几个性质将放在本章末习题中去考虑。第4章讨论傅里叶变换时将看到，大部分性质都可以从对应的连续时间傅里叶变换的性质中推演出来。所以这里只限于几个性质的讨论，以此来说明这些性质是如何被导出、解释和应用的。

下面从表3.

所以这里只限于几个性质的讨论，以此来说明这些性质是如何被导出、解释和应用的。

下面从表3.1中挑选出的几个性质的讨论都用一种简便的符号来表明一个周期信号及其傅里叶级数之间的关系，即假设 ${ \boldsymbol { \mathscr { x } } } \left( t \right)$ 是一个周期信号，周期为 $T ,$ 基波频率 $\omega _ { 0 } = 2 \pi / T _ { \circ }$ 那么，若${ \boldsymbol { x } } ( t )$ 的傅里叶级数系数记为 $\pmb { a } _ { k }$ ，则用

$$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

来表示一个周期信号及其傅里叶级数系数的一对关系。

3.5.

3.5.1 线性性质

令 ${ \pmb x } ( t )$ 和 $y ( t )$ 为两个周期信号，周期为T，它们的傅里叶级数系数分别为 $\pmb { a } _ { k }$ 和 $b _ { k }$ ，即

$$
\begin{array} { r } { x ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } a _ { k } } \\
 { y ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } b _ { k } } \end{array}
$$

因为 ${ \pmb x } ( t )$ 和 $y ( t )$ 具有相同的周期 $T .

$ ，因此极易得出这两个信号的任意线性组合也一定是周期的，且周期为 $\scriptstyle { { T _ { \circ } } }$ 而且， $x ( t )$ 和 $\boldsymbol { y } ( t )$ 的线性组合 $z ( t ) = A x ( t ) + B y ( t )$ 的傅里叶级数系数 $c _ { k }$ 由 ${ \boldsymbol { x } } ( t )$ 和$y ( t )$ 的傅里叶级数系数的同一线性组合给出，即

$$
z ( t ) = A x ( t ) + B y ( t ) \overset { \mathcal { F S } } { \longleftrightarrow } c _ { k } = A a _ { k } + B b _ { k }\tag{3.58}
$$

根据式(3.39)可以直接证明这一点。同时可以看到，线性性质很容易推广到具有相同周期T的任意多个信号的线性组合中去。

3.5.

同时可以看到，线性性质很容易推广到具有相同周期T的任意多个信号的线性组合中去。

3.5.2 时移性质

当给一个周期信号 $x ( t )$ 以某个 $t _ { 0 }$ 时移时，该信号的周期T保持不变，所得到的信号 $\gamma ( t ) =$ $x \big ( t - t _ { 0 } \big )$ 的傅里叶级数系数 $b _ { k }$ 可以表示为

---

## 第 150 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \frac { 1 } { T } \int _ { T } x ( t - t _ { 0 } ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{3.59}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( - t ) \xrightarrow { \mathcal { F S } } a _ { - k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \frac { 1 } { T } \int _ { T } x ( \tau ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } ( \tau + t _ { 0 } ) } \mathrm { d } \tau = \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } \frac { 1 } { T } \int _ { T } x ( \tau ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } \tau } \mathrm { d } \tau } \\ { \displaystyle = \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } a _ { k } = \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( - t ) = \sum _ { m = - \infty } ^ { \infty } a _ { - m } \mathrm { e } ^ { \mathrm { j } m 2 \pi t / T }\tag{3.62}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( \alpha t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( \alpha \omega _ { 0 } ) t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t - t _ { 0 } ) \overset { \mathcal { F } S } { \longleftrightarrow } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } a _ { k } = \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / T ) t _ { 0 } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( - t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { - \mathrm { j } k 2 \pi t / T }\tag{3.61}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = a _ { - k }\tag{3.63}
$$

$$
b _ { k } = \frac { 1 } { T } \int _ { T } x ( t - t _ { 0 } ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{3.

59}
$$

$\tau = t - t _ { 0 }$ ，并注意到新的变量τ也是在某一T的区间内变化的，于是可得

$$
\begin{array} { l } { \displaystyle \frac { 1 } { T } \int _ { T } x ( \tau ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } ( \tau + t _ { 0 } ) } \mathrm { d } \tau = \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } \frac { 1 } { T } \int _ { T } x ( \tau ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } \tau } \mathrm { d } \tau } \\
 { \displaystyle = \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } a _ { k } = \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / T ) t _ { 0 } } a _ { k } } \end{array}\tag{3.60}
$$

其中 $\pmb { a } _ { k }$ 就是 ${ \boldsymbol { x } } ( t )$ 的第k个傅里叶级数系数。

60}
$$

其中 $\pmb { a } _ { k }$ 就是 ${ \boldsymbol { x } } ( t )$ 的第k个傅里叶级数系数。也就是说，若

$$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

那么

$$
x ( t - t _ { 0 } ) \overset { \mathcal { F } S } { \longleftrightarrow } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } a _ { k } = \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / T ) t _ { 0 } } a _ { k }
$$

这个性质的一个结果就是：当一个周期信号在时间上移位时，它的傅里叶级数系数的模保持不变，即 $\mid b _ { k } \mid = \mid a _ { k } \mid$ 0

3.5.

5.3 时间反转

当一个周期信号 ${ \boldsymbol { x } } ( t )$ 经过时间反转后，其周期T仍然保持不变，为了确定 $\boldsymbol { y } ( t ) = \boldsymbol { x } ( \mathbf { \delta } - t )$ 的傅里叶级数系数，先看一下时间反转对综合公式(3.38)所带来的影响：

$$
x ( - t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { - \mathrm { j } k 2 \pi t / T }\tag{3.61}
$$

进行变量置换 $k = - m$ ，得

$$
y ( t ) = x ( - t ) = \sum _ { m = - \infty } ^ { \infty } a _ { - m } \mathrm { e } ^ { \mathrm { j } m 2 \pi t / T }\tag{3.62}
$$

可见上式的右边就具有对 ${ \pmb x } ( { \bf \beta } - t )$ 的傅里叶级数展开形式，其傅里叶级数系数 $\boldsymbol { b } _ { k }$ 就是

$$
b _ { k } = a _ { - k }\tag{3.

63}
$$

这就是说，若

$$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

那么

$$
x ( - t ) \xrightarrow { \mathcal { F S } } a _ { - k }
$$

换句话说，施加于连续时间信号上的时间反转会导致其对应的傅里叶级数系数序列的时间反转。时间反转性质的一种结果是：若 ${ \pmb x } ( t )$ 为偶函数，即 ${ \pmb x } ( { \bf \lambda } - t ) = { \pmb x } ( t )$ ，则其傅里叶级数系数也为偶，即 ${ \pmb { a } } _ { - { \pmb { k } } } =$ $\pmb { a } _ { k }$ ;类似地，若 ${ \boldsymbol { x } } ( t )$ 为奇函数，即 $x ( \mathbf { \partial } - t ) = - x ( t )$ ，则其傅里叶级数系数也为奇，即 $\pmb { a } _ { - k } = - \pmb { a } _ { k }$ o

3.5.

5.4 时域尺度变换

时域尺度变换是一种运算。一般来说，这种运算会改变被变换的信号的周期。如果x(t)是周期的，周期为 $T ,$ 基波频率 ${ \omega _ { 0 } } = 2 \pi \ T$ ，那么 ${ \pmb x } ( \alpha t )$ ，α为一个正实数，就是一个周期为 $\mathit { T } \alpha$ 且基波频率为 $\alpha \omega _ { 0 }$ 的周期信号。因为时间尺度运算是直接加在 ${ \pmb x } ( t )$ 的每一次谐波分量上的，所以能很容易得出，这些谐波分量中每一个的傅里叶系数仍是相同的。也就是说，若 $\textbf { \em x } ( \textbf { \em t } )$ 具有式(3.

也就是说，若 $\textbf { \em x } ( \textbf { \em t } )$ 具有式(3.38)的傅里叶级数表示，那么

$$
x ( \alpha t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( \alpha \omega _ { 0 } ) t }
$$

就是 ${ \pmb x } ( \pmb { \alpha } t )$ 的傅里叶级数表示。要强调的是，虽然傅里叶系数没有改变，但由于基波频率变化了，傅里叶级数表示却改变了。

---

## 第 151 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) y ( t ) \longleftrightarrow h _ { k } = \sum _ { l = - \infty } ^ { \infty } a _ { l } b _ { k - l }\tag{3.64}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { T } \int _ { T } \left| a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \right| ^ { 2 } \mathrm { d } t = \frac { 1 } { T } \int _ { T } | a _ { k } | ^ { 2 } \mathrm { d } t = | a _ { k } | ^ { 2 }\tag{3.68}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { - k } = a _ { k } ^ { * }\tag{3.66}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { T } \int _ { T } | x ( t ) | ^ { 2 } \mathrm { d } t = \sum _ { k = - \infty } ^ { + \infty } | a _ { k } | ^ { 2 }\tag{3.67}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } \ a _ { k } } \\
 { y ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } \ b _ { k } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ^ { * } ( t ) \xrightarrow { \mathcal { F S } } a _ { - k } ^ { * }\tag{3.65}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| a _ { k } | = | a _ { - k } |
$$

3.5.5 相乘

假设x(t)和γ(t)是两个周期为 $\pmb { T }$ 的周期信号，且有

$$
\begin{array} { r } { x ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } \ a _ { k } } \\
 { y ( t ) \longleftrightarrow \overset { \mathcal { F S } } { \longleftrightarrow } \ b _ { k } } \end{array}
$$

因为乘积 ${ \pmb x } ( t ) { \pmb y } ( t )$ 也是周期的，周期为 $T _ { \ast }$ 就可以将它展开成傅里叶级数，而其傅里叶级数系数$\boldsymbol { h } _ { k }$ 可以用 ${ \boldsymbol { \mathscr { x } } } ( t )$ 和 $\boldsymbol { y } ( t )$ 的傅里叶系数来表示，结果是

$$
x ( t ) y ( t ) \longleftrightarrow h _ { k } = \sum _ { l = - \infty } ^ { \infty } a _ { l } b _ { k - l }\tag{3.64}
$$

导出上面关系的一种办法(见习题3.

64}
$$

导出上面关系的一种办法(见习题3.46)就是将 ${ \pmb x } ( t )$ $y ( t )$ 的傅里叶级数表示式相乘，并注意到在这个乘积中的第k次谐波分量一定有一个系数是具有 $a _ { l } b _ { k }$ 形式的项之和。可以看出，式(3.64)右边的和式可以看成代表x(t)的傅里叶系数序列与代表 $y ( t )$ 的傅里叶系数序列的离散时间卷积。

3.5.6 共轭及共轭对称

将一个周期信号 ${ \boldsymbol { x } } ( t )$ 取它的复数共轭，在它的傅里叶级数系数上就会有复数共轭并进行时间反转的结果，即若

$$
x ( t ) \xrightarrow { \mathcal { F S } } a _ { k }
$$

那么

$$
x ^ { * } ( t ) \xrightarrow { \mathcal { F S } } a _ { - k } ^ { * }\tag{3.65}
$$

将式(3.

65}
$$

将式(3.38)两边各取复数共轭，并在求和中以-k代替 $\pmb { k }$ ，就很容易证明这个性质。

当 ${ \pmb x } ( t )$ 为实函数时，可以从这个性质导出一些很有用的结果。这时，由式(3.65)可以看出，由于 ${ \pmb x } ( t ) = { \pmb x } ^ { * } \left( t \right)$ ，傅里叶级数系数就一定是共轭对称(conjugate symmetric)的，即

$$
a _ { - k } = a _ { k } ^ { * }\tag{3.66}
$$

如前在式(3.29)中所见。这样，对于实信号的傅里叶级数系数的模、相位、实部和虚部，又依次意味着各种对称性质(均列于表3.1中)。例如，若 ${ \boldsymbol { \mathscr { x } } } ( t )$ 为实信号，由式(3.

1中)。例如，若 ${ \boldsymbol { \mathscr { x } } } ( t )$ 为实信号，由式(3.66)看出， ${ \pmb { a } } _ { \mathbf { 0 } }$ 就为实数，且有

$$
| a _ { k } | = | a _ { - k } |
$$

同时，若 ${ \boldsymbol { x } } ( t )$ 为实偶函数，那么由3.5.3节可知 $a _ { k } = a _ { - k } ,$ 。然而，根据式(3.66)又有 $a _ { k } ^ { * } = a _ { - k }$ ，所以 $\pmb { a } _ { k } = \pmb { a } _ { k } ^ { * }$ 。这就是说，若 ${ \boldsymbol { x } } ( t )$ 为实偶函数，那么它的傅里叶级数系数也为实偶函数。类似地，若${ \pmb x } ( t )$ 为实奇函数，那么它的傅里叶级数系数为纯虚奇函数。

类似地，若${ \pmb x } ( t )$ 为实奇函数，那么它的傅里叶级数系数为纯虚奇函数。由此，例如 $x ( t )$ 为实奇函数，则 $\begin{array} { r } { { \pmb a } _ { 0 } = { \bf 0 } , } \end{array}$ 傅里叶级数的对称性质将在习题3.42中进一步讨论。

3.5.7 连续时间周期信号的帕斯瓦尔定理

正如在习题3.46中所证明的，连续时间周期信号的帕斯瓦尔定理是

$$
\frac { 1 } { T } \int _ { T } | x ( t ) | ^ { 2 } \mathrm { d } t = \sum _ { k = - \infty } ^ { + \infty } | a _ { k } | ^ { 2 }\tag{3.67}
$$

其中 ${ \pmb a } _ { { \pmb k } }$ 是 ${ \pmb x } ( t )$ 的傅里叶级数系数，T是该信号的周期。

式(3.

式(3.67)的左边是周期信号 ${ \pmb x } ( { \pmb t } )$ 在一个周期内的平均功率(也就是单位时间内的能量)，而同时有

$$
\frac { 1 } { T } \int _ { T } \left| a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } \right| ^ { 2 } \mathrm { d } t = \frac { 1 } { T } \int _ { T } | a _ { k } | ^ { 2 } \mathrm { d } t = | a _ { k } | ^ { 2 }\tag{3.68}
$$

---

## 第 152 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表3.1 连续时间傅里叶级数性质
Context: 在表3.1中列出了连续时间傅里叶级数的全部重要性质。 3.5.9 举例
Structured table: <table><tr><td>性 质</td>
<td>节</td>
<td>号</td>
<td>周期信号</td>
<td>傅里叶级数系数</td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } ( t ) { \dag } $   $_ { y ( t ) } \}$ </td>
<td>周期为 T,  ${ \omega _ { 0 } } = 2 \pi \mathcal { T }$ </td>
<td> $\pmb { a } _ { k }$ </td>
</tr>
<tr><td>线性</td>
<td>3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = x ( t - 1 ) - 1 / 2\tag{3.69}
$$

[图像描述] part01_4d242eaf890b6ecb174ab6ad98bd5284cc6af5ebfe52968d79ad262297bbd17d.jpg

教材表格截图，含中文文字与公式的多列对照表，字迹较小细节不可辨。

5.1</td>
<td>基本频率  $\pmb { A x } ( t ) + \pmb { B y } ( t )$ </td>
<td></td>
<td> $\boldsymbol { b } _ { k }$   $A a _ { k } + B b _ { k }$ </td>
</tr>
<tr><td>时移</td>
<td>3.5.

5.2</td>
<td> ${ \pmb x } ( \pmb t - \pmb t _ { 0 } )$ </td>
<td></td>
<td> $a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } = a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi T ) t _ { 0 } }$ </td>
</tr>
<tr><td>频移</td>
<td></td>
<td> $\mathrm { e } ^ { \mathrm { j } { \cal M } \omega _ { 0 } t } x ( t ) = \mathrm { e } ^ { \mathrm { j } { \cal M } ( 2 \pi T ) t } x ( t )$ </td>
<td></td>
<td> ${ \pmb { a } } _ { { \pmb { k } } - M }$ </td>
</tr>
<tr><td>共轭</td>
<td>3.5.

5.6</td>
<td> ${ \pmb x } ^ { \ast } \left( \pmb { t } \right)$ </td>
<td></td>
<td> $\pmb { a } _ { - } ^ { * } { } _ { \pmb { k } }$ </td>
</tr>
<tr><td>时间反转</td>
<td>3.5.3</td>
<td> ${ \pmb x } ( { \bf \beta } - { t } )$ </td>
<td></td>
<td> ${ \pmb { a } } _ { - k }$ </td>
</tr>
<tr><td>时域尺度变换</td>
<td>3.5.4</td>
<td> ${ \pmb x } ( \alpha t ) ,

5.4</td>
<td> ${ \pmb x } ( \alpha t ) , \alpha > 0 ($ </td>
<td>周期为  ${ \pmb T } / \alpha )$ </td>
<td> $\pmb { \alpha } _ { k }$ </td>
</tr>
<tr><td>周期卷积</td>
<td></td>
<td> $\int _ { T } x ( \tau ) y ( t - \tau ) \mathrm { d } \tau$ </td>
<td></td>
<td> $T _ { a _ { k } } b _ { k }$ </td>
</tr>
<tr><td>相乘</td>
<td>3.5.5</td>
<td> ${ \pmb x } ( t ) { \pmb y } ( t )$ </td>
<td></td>
<td> $\sum _ { l = - \infty } ^ { + \infty } a _ { l } b _ { k - l }$ </td>
</tr>
<tr><td>微分</td>
<td></td>
<td> $\frac { \mathrm { d }  { \boldsymbol { { x } } }

l } b _ { k - l }$ </td>
</tr>
<tr><td>微分</td>
<td></td>
<td> $\frac { \mathrm { d }  { \boldsymbol { { x } } } ( t ) } { \mathrm { d } t }$ </td>
<td></td>
<td> $\mathrm { j } k \omega _ { 0 } a _ { k } = \mathrm { j } k \frac { 2 \pi } { T } a _ { k }$ </td>
</tr>
<tr><td>积分</td>
<td></td>
<td> $\int _ { - \infty } ^ { t } x ( t ) \mathrm { d } t$  (仅当</td>
<td> $\pmb { a } _ { 0 } = \mathbf { 0 }$  才为有限值且为周期的)</td>
<td> ${ \bigg ( } { \frac { 1 } { { \mathrm { j } } k \omega _ { 0 } } } { \bigg ) } a _ { k } = { \bigg ( } { \frac { 1 } {

\frac { 1 } { { \mathrm { j } } k \omega _ { 0 } } } { \bigg ) } a _ { k } = { \bigg ( } { \frac { 1 } { { \mathrm { j } } k ( 2 \pi / T ) } } { \bigg ) } a _ { k }$ </td>
</tr>
<tr><td>实信号的共轭对称性 3.5.

} } k ( 2 \pi / T ) } } { \bigg ) } a _ { k }$ </td>
</tr>
<tr><td>实信号的共轭对称性 3.5.6</td>
<td></td>
<td> ${ \pmb x } ( t )$  为实信号</td>
<td></td>
<td> $\int ^ { a _ { k } } = a _ { - k } ^ { * }$   $\mathcal { R } e \ { \left| \ a _ { k } \right| } \ = \mathcal { R } e \ { \left| \ a _ { - k } \right| }$   $I m  \mid a _ { k } \} \ = \ - I m  \mid a _ { \mathrm { ~ - ~ } k } \}$   $\mid a _ { k } \mid = \mid a _ { { \scriptscriptstyle - k } } \mid$ </td>
</tr>
<tr><td>实偶信号 实奇信号</td>
<td>3.5.6 3.5.

5.6 3.5.6</td>
<td> $\pmb { x } ( t )$ </td>
<td>为实偶信号 x(t)为实奇信号</td>
<td>4  $\dot { } a _ { k } = - \dot { } \mathfrak { X } a _ { - k }$   ${ \pmb a } _ { { \pmb k } }$  为实偶函数  ${ \pmb a } _ { k }$  为纯虚奇函数</td>
<td></td>
</tr>
<tr><td>实信号的奇偶分解</td>
<td></td>
<td></td>
<td> $\begin{array} { r l r } { \int x _ { \epsilon } \left( t \right) = \mathcal { Z } \nu \left\{ x ( t ) \right\} } & { { } } & { \left[ x ( t ) \mathcal { A } \mathcal { Z } \mathcal { Z } \left.

\overline { { \vec { \Xi } } } \cdot \frac { \Xi } { \mathcal { T } } \right. \right] } \end{array}$ </td>
<td> $\pmb { \mathcal { R } e } \{ \pmb { a } _ { k } \}$ </td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td> $l _ { x _ { o } } ( t ) = O d \smash { \left. x ( t ) \right. }

x ( t ) \right. } \qquad \smash { \left[ x ( t ) \right] \mathstrut } \forall j \ddag \bigl \lbrack \overrightarrow { \Xi } ^ { \star } \bigr \rbrack$ </td>
<td> $\mathrm { j } I m \{ a _ { k } \}$ </td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td>周期信号的帕斯瓦尔定理  ${ \frac { 1 } { T } } { \int _ { T } 1 \ x ( t ) \ | \ ^ { 2 } \mathrm { d } t } \ = \ \sum _ { k = - \infty } ^ { + \infty } \ | \ a _ { k } \ | \ ^ { 2 }$ </td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

所以 $| a _ { k } | ^ { 2 }$ 就是x(t)中第k次谐波的平均功率。于是，帕斯瓦尔定理所说的就是：一个周期信号的总平均功率等于它的全部谐波分量的平均功率之和。

3.5.8 连续时间傅里叶级数性质列表

在表3.1中列出了连续时间傅里叶级数的全部重要性质。

<table><tr><td>性 质</td>
<td>节</td>
<td>号</td>
<td>周期信号</td>
<td>傅里叶级数系数</td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } ( t ) { \dag } $   $_ { y ( t ) } \}$ </td>
<td>周期为 T,  ${ \omega _ { 0 } } = 2 \pi \mathcal { T }$ </td>
<td> $\pmb { a } _ { k }$ </td>
</tr>
<tr><td>线性</td>
<td>3.5.

5.1</td>
<td>基本频率  $\pmb { A x } ( t ) + \pmb { B y } ( t )$ </td>
<td></td>
<td> $\boldsymbol { b } _ { k }$   $A a _ { k } + B b _ { k }$ </td>
</tr>
<tr><td>时移</td>
<td>3.5.2</td>
<td> ${ \pmb x } ( \pmb t - \pmb t _ { 0 } )$ </td>
<td></td>
<td> $a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t _ { 0 } } = a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi T ) t _ { 0 } }$ </td>
</tr>
<tr><td>频移</td>
<td></td>
<td> $\mathrm { e } ^ { \mathrm { j } { \cal M } \omega _ { 0 } t } x ( t ) = \mathrm { e } ^ { \mathrm { j } { \cal M } ( 2 \pi T ) t } x ( t )$ </td>
<td></td>
<td> ${ \pmb { a } } _ { { \pmb { k } } - M }$ </td>
</tr>
<tr><td>共轭</td>
<td>3.5.

5.6</td>
<td> ${ \pmb x } ^ { \ast } \left( \pmb { t } \right)$ </td>
<td></td>
<td> $\pmb { a } _ { - } ^ { * } { } _ { \pmb { k } }$ </td>
</tr>
<tr><td>时间反转</td>
<td>3.5.3</td>
<td> ${ \pmb x } ( { \bf \beta } - { t } )$ </td>
<td></td>
<td> ${ \pmb { a } } _ { - k }$ </td>
</tr>
<tr><td>时域尺度变换</td>
<td>3.5.4</td>
<td> ${ \pmb x } ( \alpha t ) , \alpha > 0 ($ </td>
<td>周期为  ${ \pmb T } / \alpha )$ </td>
<td> $\pmb { \alpha } _ { k }$ </td>
</tr>
<tr><td>周期卷积</td>
<td></td>
<td> $\int _ { T } x ( \tau ) y ( t - \tau ) \mathrm { d } \tau$ </td>
<td></td>
<td> $T _ { a _ { k } } b _ { k }$ </td>
</tr>
<tr><td>相乘</td>
<td>3.5.5</td>
<td> ${ \pmb x } ( t ) { \pmb y

5.5</td>
<td> ${ \pmb x } ( t ) { \pmb y } ( t )$ </td>
<td></td>
<td> $\sum _ { l = - \infty } ^ { + \infty } a _ { l } b _ { k - l }$ </td>
</tr>
<tr><td>微分</td>
<td></td>
<td> $\frac { \mathrm { d }  { \boldsymbol { { x } } } ( t ) } { \mathrm { d } t }$ </td>
<td></td>
<td> $\mathrm { j } k \omega _ { 0 } a _ { k } = \mathrm { j } k \frac { 2 \pi } { T } a _ { k }$ </td>
</tr>
<tr><td>积分</td>
<td></td>
<td> $\int _ { - \infty } ^ { t } x ( t ) \mathrm { d } t$  (仅当</td>
<td> $\pmb { a } _ { 0 } = \mathbf { 0 }$  才为有限值且为周期的)</td>
<td> ${ \bigg ( } { \frac { 1 } { { \mathrm { j } } k \omega _ { 0 } } } { \bigg ) } a _ { k } = { \bigg ( } { \frac { 1 } { { \mathrm { j } } k ( 2 \pi / T ) } } {

0 } } } { \bigg ) } a _ { k } = { \bigg ( } { \frac { 1 } { { \mathrm { j } } k ( 2 \pi / T ) } } { \bigg ) } a _ { k }$ </td>
</tr>
<tr><td>实信号的共轭对称性 3.5.6</td>
<td></td>
<td> ${ \pmb x } ( t )$  为实信号</td>
<td></td>
<td> $\int ^ { a _ { k } } = a _ { - k } ^ { * }$   $\mathcal { R } e \ { \left| \ a _ { k } \right| } \ = \mathcal { R } e \ { \left| \ a _ { - k } \right| }$   $I m  \mid a _ { k } \} \ = \ - I m  \mid a _ { \mathrm { ~ - ~ } k } \}$   $\mid a _ { k } \mid = \mid a _ { { \scriptscriptstyle - k } } \mid$ </td>
</tr>
<tr><td>实偶信号 实奇信号</td>
<td>3.5.6 3.5.

5.6 3.5.6</td>
<td> $\pmb { x } ( t )$ </td>
<td>为实偶信号 x(t)为实奇信号</td>
<td>4  $\dot { } a _ { k } = - \dot { } \mathfrak { X } a _ { - k }$   ${ \pmb a } _ { { \pmb k } }$  为实偶函数  ${ \pmb a } _ { k }$  为纯虚奇函数</td>
<td></td>
</tr>
<tr><td>实信号的奇偶分解</td>
<td></td>
<td></td>
<td> $\begin{array} { r l r } { \int x _ { \epsilon } \left( t \right) = \mathcal { Z } \nu \left\{ x ( t ) \right\} } & { { } } & { \left[ x ( t ) \mathcal { A } \mathcal { Z } \mathcal { Z } \left. \overline { { \vec { \Xi } } } \cdot \frac { \Xi } { \mathcal { T } } \right.

\overline { { \vec { \Xi } } } \cdot \frac { \Xi } { \mathcal { T } } \right. \right] } \end{array}$ </td>
<td> $\pmb { \mathcal { R } e } \{ \pmb { a } _ { k } \}$ </td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td> $l _ { x _ { o } } ( t ) = O d \smash { \left. x ( t ) \right. }

x ( t ) \right. } \qquad \smash { \left[ x ( t ) \right] \mathstrut } \forall j \ddag \bigl \lbrack \overrightarrow { \Xi } ^ { \star } \bigr \rbrack$ </td>
<td> $\mathrm { j } I m \{ a _ { k } \}$ </td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td>周期信号的帕斯瓦尔定理  ${ \frac { 1 } { T } } { \int _ { T } 1 \ x ( t ) \ | \ ^ { 2 } \mathrm { d } t } \ = \ \sum _ { k = - \infty } ^ { + \infty } \ | \ a _ { k } \ | \ ^ { 2 }$ </td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>
表3.1 连续时间傅里叶级数性质

3.5.9 举例

在求取一个已知信号的傅里叶系数时，可以利用列于表3.

5.9 举例

在求取一个已知信号的傅里叶系数时，可以利用列于表3.1中的这些傅里叶级数性质，绕过一些繁杂的代数运算。下面用三个例子来说明这一点。最后一个例子用来说明，如何用一个信号的性质来详细地表征该信号。

例3.6 信号 ${ \pmb g } ( t )$ 的基波周期是4，如图3.10所示。本可以用分析公式(3.39)直接求 $g ( t )$ 的傅里叶级数表示式，现在利用 ${ \pmb g } ( t )$ 与例 3.5 中对称周期方波 ${ \pmb x } ( t )$ 的关系来求。由例3.5可见，$T = 4 , \ T _ { \scriptscriptstyle 1 } = 1$ 而

$$
g ( t ) = x ( t - 1 ) - 1 / 2\tag{3.69}
$$

根据表3.

69}
$$

根据表3.1 中的时移性质，若x(t)的傅里叶级数系数为 ${ \pmb a } _ { { \pmb k } }$ ，那么x(t-1)的傅里叶系数 $b _ { k }$ 就是

---

## 第 153 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.10 例 3.6 中的周期信号
Context: $$
d _ { k } = { \left\{ \begin{array} { l l } { a _ { k } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , } & { \quad k \neq 0 } \\
 { a _ { 0 } - { \frac { 1 } { 2 } } , } & { \quad k = 0 } \end{array} \right. }
$$ 再将式中的 $\pmb { a } _ { k }$ 用式(3.45)和式(3.46)的表示式代入，可得

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
d _ { k } = { \left\{ \begin{array} { l l } { a _ { k } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , } & { \quad k \neq 0 } \\
 { a _ { 0 } - { \frac { 1 } { 2 } } , } & { \quad k = 0 } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boldsymbol b _ { \boldsymbol k } = a _ { \boldsymbol k } \mathrm e ^ { - \mathrm j \boldsymbol k \pi / 2 }\tag{3.70}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
d _ { k } = { \left\{ \begin{array} { l l } { { \frac { \sin ( \pi k / 2 ) } { k \pi } } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , } & { \quad k \neq 0 } \\
 { 0 , } & { \quad k = 0 } \end{array} \right. }\tag{3.72}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
q ( t ) = x ( t + T _ { 1 } ) - x ( t - T _ { 1 } )\tag{3.77}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
e _ { k } = \frac { 2 d _ { k } } { \mathrm { j } k \pi } = \frac { 2 \sin ( \pi k / 2 ) } { \mathrm { j } ( k \pi ) ^ { 2 } } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , \quad k \neq 0\tag{3.74}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { T } } \int _ { - T / 2 } ^ { T / 2 } \delta ( t ) \mathrm { e } ^ { - \mathrm { j } k 2 \pi t / T } \mathrm { d } t = { \frac { 1 } { T } }\tag{3.76}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } \delta ( t - k T )\tag{3.75}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { k } = \left\{ \begin{array} { l l } { { 0 , } } & { { k \neq 0 } } \\
 { { - \frac { 1 } { 2 } , } } & { { k = 0 } } \end{array} \right.\tag{3.71}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.11 例3.7 中的三角波信号
Context: 例3.7 考虑一个周期为 $T = 4$ 的三角波信号 ${ \boldsymbol { x } } ( t )$ ，其基波频率 $\omega _ { 0 } = \pi / 2$ ，如图3.11所示。这个信号的导数就是例3.6中的 ${ \pmb g } ( t )$ 。将 $\mathbf { \dot { g } } ( t )$ 的傅里叶系数记为 $d _ { k } , \pmb { x } ( t )$ 的傅里叶系数记为 $\boldsymbol { e } _ { k }$ ，根据表3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
d _ { k } = \mathbf j k ( \pi / 2 ) \mathbf e _ { k }\tag{3.73}
$$

\pmb { x } ( t )$ 的傅里叶系数记为 $\boldsymbol { e } _ { k }$ ，根据表3.1的微分性质，有 $$
d _ { k } = \mathbf j k ( \pi / 2 ) \mathbf e _ { k }\tag{3.73}
$$

$$
\boldsymbol b _ { \boldsymbol k } = a _ { \boldsymbol k } \mathrm e ^ { - \mathrm j \boldsymbol k \pi / 2 }\tag{3.70}
$$

在 $g \left( t \right)$ 中直流偏移，即式(3.69)右边的$- \frac { 1 } { 2 }$ 这一项的傅里叶系数 $\pmb { c } _ { \pmb { k } }$ 是

$$
c _ { k } = \left\{ \begin{array} { l l } { { 0 , } } & { { k \neq 0 } } \\
 { { - \frac { 1 } { 2 } , } } & { { k = 0 } } \end{array} \right.\tag{3.71}
$$

利用表3.1的线性性质， ${ \pmb g } ( t )$ 的傅里叶系数$d _ { k }$ 可表示为

$$
d _ { k } = { \left\{ \begin{array} { l l } { a _ { k } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , } & { \quad k \neq 0 } \\
 { a _ { 0 } - { \frac { 1 } { 2 } } ,

} & { \quad k \neq 0 } \\
 { a _ { 0 } - { \frac { 1 } { 2 } } , } & { \quad k = 0 } \end{array} \right. }
$$

图 3.10 例 3.6 中的周期信号

再将式中的 $\pmb { a } _ { k }$ 用式(3.45)和式(3.46)的表示式代入，可得

$$
d _ { k } = { \left\{ \begin{array} { l l } { { \frac { \sin ( \pi k / 2 ) } { k \pi } } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , } & { \quad k \neq 0 } \\
 { 0 , } & { \quad k = 0 } \end{array} \right. }\tag{3.72}
$$

例3.7 考虑一个周期为 $T = 4$ 的三角波信号 ${ \boldsymbol { x } } ( t )$ ，其基波频率 $\omega _ { 0 } = \pi / 2$ ，如图3.11所示。这个信号的导数就是例3.6中的 ${ \pmb g } ( t )$ 。

11所示。这个信号的导数就是例3.6中的 ${ \pmb g } ( t )$ 。将 $\mathbf { \dot { g } } ( t )$ 的傅里叶系数记为 $d _ { k } , \pmb { x } ( t )$ 的傅里叶系数记为 $\boldsymbol { e } _ { k }$ ，根据表3.1的微分性质，有

图 3.11 例3.7 中的三角波信号

$$
d _ { k } = \mathbf j k ( \pi / 2 ) \mathbf e _ { k }\tag{3.73}
$$

除去 ${ \pmb k } = { \pmb 0 }$ 外，上式可用来用 $d _ { k }$ 表示 $e _ { k }$ 。具体而言，由式(3.72)

$$
e _ { k } = \frac { 2 d _ { k } } { \mathrm { j } k \pi } = \frac { 2 \sin ( \pi k / 2 ) } { \mathrm { j } ( k \pi ) ^ { 2 } } \mathrm { e } ^ { - \mathrm { j } k \pi / 2 } , \quad k \neq 0\tag{3.

\quad k \neq 0\tag{3.74}
$$

对于 $\pmb { k } = 0$ ，用在一个周期内x(t)所包含的面积除以周期长度得到 $e _ { 0 } = 1 / 2$ o

例3.8 现在来考察一个周期冲激串的傅里叶级数表示的某些性质。在第7章讨论采样时，这种信号及其利用复指数的表示将起着重要的作用。周期为T的冲激串可表示如下式：

$$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } \delta ( t - k T )\tag{3.75}
$$

如图3.12(a)所示。为了求傅里叶级数系数 ${ \pmb a } _ { \pmb k }$ ，可用式(3.39)，并选取积分区间为- $T / 2 \leqslant t \leqslant$ $_ { T / 2 }$ ，以避开在积分上下限处发生冲激。

在该积分区间内， ${ \pmb x } ( t )$ 就与δ(t)一样，所以有

$$
a _ { k } = { \frac { 1 } { T } } \int _ { - T / 2 } ^ { T / 2 } \delta ( t ) \mathrm { e } ^ { - \mathrm { j } k 2 \pi t / T } \mathrm { d } t = { \frac { 1 } { T } }\tag{3.76}
$$

换句话说，该冲激串的全部傅里叶系数都是一样的；并且这些系数都是实数，对于h来说还是偶函数。这也正是我们预料中的。因为根据表3.1，任何实的偶信号(就像现在的冲激串)其傅里叶系数本该就是实的和偶的。

冲激串与类似于例3.6中的方波信号 $g ( t )$ 还有一种直接的关系。图3.12(b)重复了一种方波信号。 $g ( t )$ 的导数就是图3.

图3.12(b)重复了一种方波信号。 $g ( t )$ 的导数就是图3.12(c)所示的信号 $q \left( t \right)$ ，可以将 $q \left( t \right)$ 表示为两个经移位了的冲激串x(t)之差，即

$$
q ( t ) = x ( t + T _ { 1 } ) - x ( t - T _ { 1 } )\tag{3.77}
$$

利用傅里叶级数性质，就可以计算出 $q ( t )$ 和 $g ( t )$ 的傅里叶级数系数，而无须经由傅里叶级数分析公式直接计算。首先，根据时移性质和线性性质，由式(3.77)，q(t)的傅里叶级数系数 $b _ { k }$ 可以

---

## 第 154 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 式(3.80)和式(3.79)分别与在例3.5中导出的式(3.42)和式(3.44)是一样的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $c _ { 0 }$ 就是 $g ( t )$ 在一个周期内的平均值，由图3.12(b)凭直观就可求出为 $$ c _ { 0 } = \frac { 2 T _ { 1 } } { T }\tag{3.80} $$ 式(3.80)和式(3.79)分别与在例3.5中导出的式(3.42)和式(3.44)是一样的。 图3.12（a) 周期冲激串；(b)周期方波；(c)图(b)中周期方波的导数 下面的例子用来说明表3.1中很多性质的应用。 例3.9 假设关于某一信号x(t)给出下列条件： 1. $x ( t )$ 是一个实信号。 2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \textrm { e } ^ { \mathrm { j } k \omega _ { 0 } T _ { 1 } } a _ { k } - \textrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { 1 } } a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \mathrm { ~ j } k \omega _ { 0 } c _ { k }\tag{3.78}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { 0 } = \frac { 2 T _ { 1 } } { T }\tag{3.80}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = { \frac { 1 } { T } } [ \mathrm { e } ^ { j k \omega _ { 0 } T _ { 1 } } - \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { 1 } } ] = { \frac { 2 \mathrm { j } \sin ( k \omega _ { 0 } T _ { 1 } ) } { T } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { k } = \frac { b _ { k } } { \mathrm { j } k \omega _ { 0 } } = \frac { 2 \mathrm { j } \sin ( k \omega _ { 0 } T _ { 1 } ) } { \mathrm { j } k \omega _ { 0 } T } = \frac { \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \pi } , \quad k \neq 0\tag{3.79}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.12（a) 周期冲激串；(b)周期方波；(c)图(b)中周期方波的导数
Context: 下面的例子用来说明表3.1中很多性质的应用。

[图像描述] part01_168f74ffbfd2026ca5d23ed3754a253fcc9284e02157bcf132ed072951e0a29c.jpg

周期冲激串p(t)，在t=-T、0、T等处有向上箭头冲激，横轴t，属周期信号示意。

[图像描述] part01_44a9000cced4a5f8b49f6a5f1e95eacf38b9cc5831e4c3d4d36afef95a5f20ca.jpg

周期矩形脉冲串，在t=-τ、0、τ处有方脉冲，标注τ/2与ξ(0)，横轴t。

$x ( t )$ 是一个实信号。 2. $x ( t )$ 是周期的，周期为 $T = 4$ ，它的傅里叶级数系数是 $\pm

用 x(t)的傅里叶系数 $\boldsymbol { a } _ { k }$ 表示为

$$
b _ { k } = \textrm { e } ^ { \mathrm { j } k \omega _ { 0 } T _ { 1 } } a _ { k } - \textrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { 1 } } a _ { k }
$$

其中 $\omega _ { \mathrm { 0 } } = 2 \pi / T _ { \mathrm { \circ } }$ 利用式(3.76)，就有

$$
b _ { k } = { \frac { 1 } { T } } [ \mathrm { e } ^ { j k \omega _ { 0 } T _ { 1 } } - \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } T _ { 1 } } ] = { \frac { 2 \mathrm { j } \sin ( k \omega _ { 0 } T _ { 1 } ) } { T } }
$$

最后，因为 q(t)是 $g ( t )$ 的导数，所以由表3.1的微分性质，直接写出

$$
b _ { k } = \mathrm { ~ j } k \omega _ { 0 } c _ { k }\tag{3.

1的微分性质，直接写出

$$
b _ { k } = \mathrm { ~ j } k \omega _ { 0 } c _ { k }\tag{3.78}
$$

其中 $c _ { k }$ 是 $g ( t )$ 的傅里叶级数系数。于是

$$
c _ { k } = \frac { b _ { k } } { \mathrm { j } k \omega _ { 0 } } = \frac { 2 \mathrm { j } \sin ( k \omega _ { 0 } T _ { 1 } ) } { \mathrm { j } k \omega _ { 0 } T } = \frac { \sin ( k \omega _ { 0 } T _ { 1 } ) } { k \pi } , \quad k \neq 0\tag{3.79}
$$

其中用到 $\omega _ { 0 } T = 2 \pi _ { \circ }$ 注意，式(3.79)对 $\boldsymbol { k } \neq 0$ 成立，因为由式(3.78)，当 $k = 0$ 时无法解得 $c _ { 0 }$ 。然$\bar { \mathsf { m } }$ $c _ { 0 }$ 就是 $g ( t )$ 在一个周期内的平均值，由图3.

然$\bar { \mathsf { m } }$ $c _ { 0 }$ 就是 $g ( t )$ 在一个周期内的平均值，由图3.12(b)凭直观就可求出为

$$
c _ { 0 } = \frac { 2 T _ { 1 } } { T }\tag{3.80}
$$

式(3.80)和式(3.79)分别与在例3.5中导出的式(3.42)和式(3.44)是一样的。

80}
$$

式(3.80)和式(3.79)分别与在例3.5中导出的式(3.42)和式(3.44)是一样的。





图3.12（a) 周期冲激串；(b)周期方波；(c)图(b)中周期方波的导数

下面的例子用来说明表3.1中很多性质的应用。

例3.9 假设关于某一信号x(t)给出下列条件：

1. $x ( t )$ 是一个实信号。

2. $x ( t )$ 是周期的，周期为 $T = 4$ ，它的傅里叶级数系数是 $\pmb { a } _ { k }$ o

3. $a _ { k } = 0 , \ \left| k \right| > 1$ O

4. 傅里叶系数为 $b _ { k } = \mathbf { e } ^ { - \mathrm { i } \pi k / 2 } a _ { - k }$ 的信号是奇信号。

---

## 第 155 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = x [ n + N ]\tag{3.84}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| b _ { 1 } | ^ { 2 } + | b _ { - 1 } | ^ { 2 } = 1 / 2\tag{3.83}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } + ( a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } ) ^ { * } \ = a _ { 0 } + 2 \mathcal { R } e \{ a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } \}\tag{3.81}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { k } [ n ] = \mathrm { e } ^ { \mathrm { i } k \omega _ { 0 } n } = \mathrm { e } ^ { \mathrm { i } k ( 2 \pi / N ) n } , ~ k = 0 , \pm 1 , \pm 2 , \cdots\tag{3.85}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
5 . ~ { \frac { 1 } { 4 } } \int _ { 4 } ~ \vert ~ x ( t ) \vert ^ { 2 } \mathrm { d } t = 1 / 2 _ { \circ }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 4 } \int _ { 4 } | x ( - t + 1 ) | ^ { 2 } \mathrm { d } t = 1 / 2\tag{3.82}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } + a _ { - 1 } \mathrm { e } ^ { - \mathrm { j } \pi t / 2 }
$$

$$
5 . ~ { \frac { 1 } { 4 } } \int _ { 4 } ~ \vert ~ x ( t ) \vert ^ { 2 } \mathrm { d } t = 1 / 2 _ { \circ }
$$

现在要证明，以上所给条件，除了一个正负号可供选择外，足以将信号 $x ( t )$ 确定。根据条件3，${ \boldsymbol { x } } ( t )$ 至多只有三个非零的傅里叶系数 $\pmb { a } _ { k }$ ，即 $a _ { 0 } , \ a _ { 1 }$ 和 $\pmb { a } _ { \bot 1 }$ 。然后，因为 $x \left( \mathit { t } \right)$ 的基波频率 $\omega _ { 0 } =$ $2 \pi / 4 = \pi / 2$ ，于是

$$
x ( t ) = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } + a _ { - 1 } \mathrm { e } ^ { - \mathrm { j } \pi t / 2 }
$$

又由条件1，x(t)为实信号，利用表3.

1中的对称性质可得 $\scriptstyle a _ { 0 }$ 为实数，且 $\pmb { a } _ { 1 } = \pmb { a } _ { \textrm { - } 1 } ^ { * }$ 。这样就有

$$
x ( t ) = a _ { 0 } + a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } + ( a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } ) ^ { * } \ = a _ { 0 } + 2 \mathcal { R } e \{ a _ { 1 } \mathrm { e } ^ { \mathrm { j } \pi t / 2 } \}\tag{3.81}
$$

现在来确定由条件4给出的傅里叶系数为 $b _ { k }$ 的信号。根据表3.1的时间反转性质， $\textbf { \em a } _ { - k }$ 就对应于信号 $x { \big ( } - t { \big ) }$ 。

1的时间反转性质， $\textbf { \em a } _ { - k }$ 就对应于信号 $x { \big ( } - t { \big ) }$ 。另外，时移性质又指出，第h次傅里叶系数乘以 $\mathbf { e } ^ { - \mathrm { j } k \pi / 2 } = \mathbf { e } ^ { - \mathrm { j } k \omega _ { 0 } }$ 就相应于信号向右移1(即以t-1代替t)。这样就可得出，系数 $b _ { k }$ 对应于信号 $x { \bigl ( } - { \bigl ( } t - 1 { \bigr ) } { \bigr ) } = x { \bigl ( } - t + 1 { \bigr ) }$ ；又根据条件4，它必须为奇信号。因为x(t)为实信号， $- x { \bigl ( } \mathbf { \nabla } - t + 1 { \bigr ) }$ 也必须为实信号。根据表3.

根据表3.1， $x { \bigl ( } \ - t + 1 { \bigr ) }$ 的傅里叶系数一定为纯虚数，而且为奇函数，于是 $b _ { 0 } = 0$ 和 $b _ { - 1 } = - b _ { 1 }$ 。由于时间反转和时移运算都不可能改变每个周期内的平均功率，所以条件5即使在 $x ( t )$ 被 $x { \bigl ( } - t + 1 { \bigr ) }$ 替代后仍然成立，即

$$
\frac { 1 } { 4 } \int _ { 4 } | x ( - t + 1 ) | ^ { 2 } \mathrm { d } t = 1 / 2\tag{3.82}
$$

现在利用帕斯瓦尔定理可得

$$
| b _ { 1 } | ^ { 2 } + | b _ { - 1 } | ^ { 2 } = 1 / 2\tag{3.83}
$$

在式(3.

83}
$$

在式(3.83)中以 $b _ { 1 } = - b _ { - 1 }$ 代入，可得 $\mid b _ { 1 } \mid = 1 / 2 _ { \circ }$ 因为已知 $b _ { 1 }$ 也为纯虚数，所以 $b _ { 1 }$ 一定为 $\mathrm { j } / 2$ 或者-j/2。

现在，可以把加在 $b _ { 0 }$ 和 $b _ { \imath }$ 上的这些条件转移到加在 $\pmb { a } _ { 0 }$ 和 ${ \pmb a } _ { 1 }$ 上的等效条件。首先。因为$b _ { 0 } = 0$ ，条件4就意味着 $a _ { 0 } = 0$ ；当k=1时，这一条件就意味着 $a _ { 1 } = { \mathrm e } ^ { - { \mathrm j } { \pi } / { 2 } } b _ { { \scriptscriptstyle - 1 } } = { \mathrm - } { \mathrm j } b _ { { \scriptscriptstyle - 1 } } = { \mathrm j } b _ { { \scriptscriptstyle 1 } }$ 。

据此，若取 $b _ { \mathrm { 1 } } = \mathrm { j } / 2$ ，那么 $a _ { 1 } = - 1 / 2$ ，由式(3.81)， $x ( t ) = - \cos ( \pi t / 2 )$ ;若取 $b _ { 1 } = - \mathrm { j } / 2$ ，那么 $a _ { 1 } = 1 / 2$ $x ( t ) = \cos ( \pi t / 2 )$ 0

3.6 离散时间周期信号的傅里叶级数表示

本节讨论离散时间周期信号的傅里叶级数表示。虽然这一讨论采用了与3.3节的讨论完全并行的方式进行，但是它们之间有一些很重要的差别。特别是，一个离散时间周期信号的傅里叶级数是有限项级数，而在连续时间周期信号情况下是一个无穷级数。其结果就是在离散时间情况下不存在曾在3.4节讨论的数学上的收敛问题。

3.6.

其结果就是在离散时间情况下不存在曾在3.4节讨论的数学上的收敛问题。

3.6.1 成谐波关系的复指数信号的线性组合

正如第1章所定义的，一个离散时间信号 $\boldsymbol { x } [ n ]$ ，若有

$$
x [ n ] = x [ n + N ]\tag{3.84}
$$

就是一个周期为N的周期信号。基波周期就是使式(3.84)成立的最小正整数N，而 $\omega _ { 0 } = 2 \pi / N$ 就是基波频率。例如，复指数 $\mathbf { e } ^ { \mathrm { j } ( 2 \pi / N ) n }$ 是周期的，周期为 $N _ { \circ }$ 而且，由下式

$$
\phi _ { k } [ n ] = \mathrm { e } ^ { \mathrm { i } k \omega _ { 0 } n } = \mathrm { e } ^ { \mathrm { i } k ( 2 \pi / N ) n } , ~ k = 0 , \pm 1 , \pm 2 , \cdots\tag{3.

~ k = 0 , \pm 1 , \pm 2 , \cdots\tag{3.85}
$$

给出的所有离散时间复指数信号的集合都是周期的，且周期为 $N _ { \mathrm { ~ o ~ } } \ \phi _ { k } [ n ]$ 中的全部信号，其基波频率都是 $2 \pi / N$ 的倍数，因此它们之间是成谐波关系的。

1.3.3节曾提到，由式(3.85)给出的信号集中只有N个信号是不相同的，这是由于在频率上相

---

## 第 156 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle x [ 0 ] = \sum _ { k = \langle N \rangle } a _ { k } } } \\
 { { \displaystyle x [ 1 ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } 2 \pi k / N } } } \\
 { { \displaystyle \qquad \vdots \qquad } } \\
 { { \displaystyle x [ N - 1 ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } 2 \pi k ( N - 1 ) / N } } } \end{array}\tag{3.89}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n } = \sum _ { n = \langle N \rangle } \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } ( k - r ) ( 2 \pi / N ) n }\tag{3.91}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k } a _ { k } \phi _ { k } [ n ] = \sum _ { k } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } = \sum _ { k } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.87}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { k } [ n ] = \phi _ { k + r N } [ n ]\tag{3.86}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = \langle N \rangle } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } = \left\{ \begin{array} { l l } { N , } & { k = 0 , \pm N , \pm 2 N , \cdots } \\
 { 0 , } & { \ddag \mathrm { \# } \mathrm { i } \underline { { \mathrm { f } } } } \end{array} \right.\tag{3.90}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \phi _ { k } [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } k \omega _ { 0 } n } = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } k ( 2 \pi / N ) n }\tag{3.88}
$$

差2π的整倍数的离散时间复指数信号都是一样的;具体而言， $\phi _ { 0 } \left[ n \right] = \phi _ { \scriptscriptstyle N } \left[ n \right] , \phi _ { 1 } \left[ n \right] = \phi _ { \scriptscriptstyle N + 1 } \left[ n \right]$ ，以及一般关系为

$$
\phi _ { k } [ n ] = \phi _ { k + r N } [ n ]\tag{3.86}
$$

这就是说，当k变化一个N的整倍数时，就得到一个完全一样的序列。这一点与连续时间情况是不同的，在那里由式(3.24)定义的信号 $\phi _ { k } \left( t \right)$ 全都是不相同的。

现在我们希望利用式(3.

24)定义的信号 $\phi _ { k } \left( t \right)$ 全都是不相同的。

现在我们希望利用式(3.85)中的序列 $\phi _ { k } \left[ n \right]$ 的线性组合来表示更为一般的周期序列，这样一个线性组合就有如下形式：

$$
x [ n ] = \sum _ { k } a _ { k } \phi _ { k } [ n ] = \sum _ { k } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } = \sum _ { k } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.87}
$$

序列 $\phi _ { k } [ n ]$ 只在k的N个相继值的区间上是不同的，因此式(3.87)的求和仅仅需要包括N项。于是，式(3.87)的求和是当k在N个相继整数的区间上变化时，从任意k值开始对k进行的。

于是，式(3.87)的求和是当k在N个相继整数的区间上变化时，从任意k值开始对k进行的。为了指出这一点，特将求和限表示成 $\pmb { k } = \langle N \rangle$ ，即

$$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \phi _ { k } [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } k \omega _ { 0 } n } = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } k ( 2 \pi / N ) n }\tag{3.88}
$$

例如，k既可以取 $k = 0 , 1 , 2 , \cdots , N - 1$ ，也可以取 $k = 3 , 4 , \cdots , N + 2$ ，等等，无论怎样取法，由于式(3.86)的关系存在，式(3.88)右边的求和都是一样的。式(3.88)称为离散时间傅里叶级数，而系数 $\pmb { a } _ { k }$ 则称为傅里叶级数系数。

88)称为离散时间傅里叶级数，而系数 $\pmb { a } _ { k }$ 则称为傅里叶级数系数。

3.6.2 周期信号傅里叶级数表示的确定

假设一个周期序列 ${ \pmb x } [ { \pmb n } ]$ ，其周期为 $N _ { \mathrm { o } }$ 现在想确定， $\pmb { x } [ \pmb { n } ]$ 能否表示成式(3.88)的形式？如果可以，那么这些系数 ${ \pmb a } _ { { \pmb k } }$ 是什么？这个问题实质上就是要求得一组线性联立方程的解。如果对式(3.

这个问题实质上就是要求得一组线性联立方程的解。如果对式(3.88)在 ${ \pmb x } [ { \pmb n } ]$ 的一个周期内对n的N个连续的值进行求值，则有

$$
\begin{array} { l } { { \displaystyle x [ 0 ] = \sum _ { k = \langle N \rangle } a _ { k } } } \\
 { { \displaystyle x [ 1 ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } 2 \pi k / N } } } \\
 { { \displaystyle \qquad \vdots \qquad } } \\
 { { \displaystyle x [ N - 1 ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { i } 2 \pi k ( N - 1 ) / N } } } \end{array}\tag{3.89}
$$

这样，式(3.89)就表示当k在N个连续整数值变化时，对应于N个未知系数 $\pmb { a } _ { k }$ 的N个线性方程。

89)就表示当k在N个连续整数值变化时，对应于N个未知系数 $\pmb { a } _ { k }$ 的N个线性方程。可以证明，这N个方程是线性独立的，因此可以利用已知的 $\pmb { x } [ \pmb { n } ]$ 值求得系数 ${ \pmb { a } } _ { k } ,$ 。在习题3.32中考虑的一个例子就是用式(3.89)解出这组联立方程来得到这些傅里叶级数的系数。然而，以下采用与连续时间情况下并行的方法，有可能利用 ${ \pmb x } [ { \pmb n } ]$ 来求得 ${ \pmb a } _ { { \pmb k } }$ 的一个闭式表示式。

导出这一结果的基础是在习题3.54中所证明的如下事实：

$$
\sum _ { n = \langle N \rangle } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } = \left\{ \begin{array} { l l } { N , } & { k = 0 , \pm N , \pm 2 N , \cdots } \\
 { 0 ,

} & { k = 0 , \pm N , \pm 2 N , \cdots } \\
 { 0 , } & { \ddag \mathrm { \# } \mathrm { i } \underline { { \mathrm { f } } } } \end{array} \right.\tag{3.90}
$$

式(3.90)所说明的是：一个周期复指数序列的值在整个一个周期内求和，除非该复指数是某一常数，否则其和为零。

现在再来考虑式(3.88)的傅里叶级数表示式。在该式两边各乘以 $\mathbf { e } ^ { - \mathrm { j } r ( 2 \sqrt { N } ) n }$ ，然后在N项上求和，得到

$$
\sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n } = \sum _ { n = \langle N \rangle } \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } ( k - r ) ( 2 \pi / N ) n }\tag{3.91}
$$

---

## 第 157 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = a _ { k + N }\tag{3.98}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sin \omega _ { 0 } n\tag{3.99}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n } = \sum _ { k = \langle N \rangle } a _ { k } \sum _ { n = \langle N \rangle } \mathrm { e } ^ { \mathrm { j } ( k - r ) ( 2 \pi / N ) n }\tag{3.92}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { 0 } = \frac { 2 \pi } { N }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { r } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n }\tag{3.93}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a _ { 1 } \phi _ { 1 } [ n ] + a _ { 2 } \phi _ { 2 } [ n ] + \cdot \cdot \cdot + a _ { N } \phi _ { N } [ n ]\tag{3.97}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x [ n ] = \qquad \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } }\tag{3.94}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } n } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{3.95}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a _ { 0 } \phi _ { 0 } [ n ] + a _ { 1 } \phi _ { 1 } [ n ] + \cdot \cdot \cdot + a _ { N - 1 } \phi _ { N - 1 } [ n ]\tag{3.96}
$$

交换上式右边的求和次序得

$$
\sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n } = \sum _ { k = \langle N \rangle } a _ { k } \sum _ { n = \langle N \rangle } \mathrm { e } ^ { \mathrm { j } ( k - r ) ( 2 \pi / N ) n }\tag{3.92}
$$

根据式(3.90)的恒等关系，式(3.92)右边内层对n求和为零，除非 $\left( k - r \right)$ 为零或N的整倍数。因此，如果把r值的变化范围选成与外层求和k值的变化范围一样，而在该范围内选择τ值，那么式(3.92)右边最内层的求和，在 $k = r$ 时就等于 $N ;$ 在 $k \neq r$ 时就等于 $\mathbf { 0 } _ { \circ }$ 因此，式(3.

$ 在 $k \neq r$ 时就等于 $\mathbf { 0 } _ { \circ }$ 因此，式(3.92)右边就演变为 $N a _ { r }$ ，于是有

$$
a _ { r } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) n }\tag{3.93}
$$

这样，就求得一个傅里叶级数系数的闭式表示式，离散时间傅里叶级数对就为

$$
\boxed { x [ n ] = \qquad \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } n } = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } }\tag{3.

94}
$$

$$
a _ { k } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } n } = \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{3.95}
$$

这两个公式对离散时间周期信号所起的作用，与式(3.38)和式(3.39)对连续时间周期信号所起的作用完全一样，其中式(3.94)就是综合公式，而式(3.95)则是分析(analysis)公式。和连续时间情况一样，离散时间傅里叶级数系数以 $\scriptstyle a _ { k }$ 往往也称为 ${ \pmb x } [ { \pmb n } ]$ 的频谱系数(spectral coefficient)。这些系数说明了 $\mathbf { \hat { x } } [ n ]$ 可分解成N个成谐波关系的复指数信号之和。

再回到式(3.

再回到式(3.88)，我们看到若从0到N-1范围内取k，则有

$$
x [ n ] = a _ { 0 } \phi _ { 0 } [ n ] + a _ { 1 } \phi _ { 1 } [ n ] + \cdot \cdot \cdot + a _ { N - 1 } \phi _ { N - 1 } [ n ]\tag{3.96}
$$

类似地，若从1到N范围内取k，则有

$$
x [ n ] = a _ { 1 } \phi _ { 1 } [ n ] + a _ { 2 } \phi _ { 2 } [ n ] + \cdot \cdot \cdot + a _ { N } \phi _ { N } [ n ]\tag{3.97}
$$

由式(3.86)知道， $\pmb { \phi } _ { 0 } \left[ \pmb { n } \right] = \pmb { \phi } _ { N } \left[ \pmb { n } \right]$ ，因此只要把式(3.96)和式(3.97)进行比较，就可以得出$a _ { 0 } = a _ { N } ,$ 。类似地，若k取任何一组N个相连的整数，利用式(3.

$ 。类似地，若k取任何一组N个相连的整数，利用式(3.86)，就一定有

$$
a _ { k } = a _ { k + N }\tag{3.98}
$$

这就是说，假设考虑的k值多于N个，那么 $\pmb { a } _ { k }$ 的值必定以N为周期，周期性重复。详细地说明这一点是很重要的 $^ { 1 } \circ$ 特别是，因为只有N个不同的复指数(周期均为N)，所以离散时间傅里叶级数表示式就是一个N项的有限级数。因此，如果在定义傅里叶级数式(3.94)的N个连续k值上，固定这N个连续h值，就一定能由式(3.95)求得N个傅里叶系数。另一方面，常常为了方便而要利用不同的一组N个k值，把式(3.94)看成在任意N个顺序k值上求和是很有用的。

94)看成在任意N个顺序k值上求和是很有用的。由于这个缘故，有时把 ${ \pmb a } _ { k }$ 也看成定义在全部k值上的一个序列，而在傅里叶级数表示式中仅仅利用其中某N个连续序列值。此外，因为随着k值的变化，由式(3.86)， $\phi _ { k } [ n ]$ 值必然以周期N周期性重复，根据式(3.98)， $\pmb { a } _ { k }$ 值也必然以周期N周期性重复。现用下面的例子来说明这一点。

例3.10 考虑信号

$$
x [ n ] = \sin \omega _ { 0 } n\tag{3.99}
$$

该信号与例3.3中的连续时间信号 $x ( t ) = \sin \omega _ { 0 } t$ 是对应的。仅当 $2 \pi \omega _ { 0 }$ 是一个整数，或整数的比时， $\pmb { x } [ \pmb { n } ]$ 才是周期的。

仅当 $2 \pi \omega _ { 0 }$ 是一个整数，或整数的比时， $\pmb { x } [ \pmb { n } ]$ 才是周期的。在 $2 \pi \omega _ { 0 }$ 是一个整数N，即

$$
\omega _ { 0 } = \frac { 2 \pi } { N }
$$

的情况下， $\pmb { x } [ \pmb { n } ]$ 是周期的，其基波周期为N，这时所得到的结果与连续时间情况下的结果完全类

---

## 第 158 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { 0 } = \frac { 2 \pi M } { N }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 + \sin { \left( \frac { 2 \pi } { N } \right) } n + 3 \cos { \left( \frac { 2 \pi } { N } \right) } n + \cos { \left( \frac { 4 \pi } { N } n + \frac { \pi } { 2 } \right) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.14 $\pmb { x } [ n ] = \sin 3 ( 2 \pi 5 ) \pi$ 的傅里叶系数
Context: 由该式可以直接确定 $a _ { \scriptscriptstyle M } = \left( \mathrm { 1 / 2 j } \right) , a _ { \scriptscriptstyle - M } = \left( \mathrm { ~ - 1 / 2 j } \right)$ ，而在一个长度为N的周期内，其余系数均为$\mathbf { 0 } _ { \mathrm { ~ o ~ } }$ 以 $M = 3$ 和 $N = 5$ 为例的傅里叶系数示于图3.14中。图中再次表明这些系数的周期性。例如，对于 $N = 5 ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 } = \frac { 1 } { 2 \mathrm { j } } , \quad a _ { - 1 } = - \frac { 1 } { 2 \mathrm { j } }\tag{3.101}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { \mathrm { j } M ( 2 \pi / N ) n } - { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { - \mathrm { j } M ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 + { \frac { 1 } { 2 \mathrm { j } } } [ \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } - \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } ] + { \frac { 3 } { 2 } } [ \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } ] + { \frac { 1 } { 2 } } [ \mathrm { e } ^ { \mathrm { j } ( 4 \pi n / N + \pi / 2 ) } + \mathrm { e } ^ { - \mathrm { j } ( 4 \pi n / N + \pi / 2 ) } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.13 $\pmb { x } [ n ] = \sin ( 2 \pi / 5 )$ n的傅里叶系数
Context: 其余系数均为 $0 _ { \circ }$ 如同前面所说的，这些系数以N为周期重复，所以 $a _ { N + 1 } = 1 / 2 \mathrm { j }$ $\mathbf { \delta } _ { a _ { N - 1 } } = \mathbf { \delta } _ { - } 1 / 2 \mathrm { j }$ 0对于这个例子， $N = 5$ 时，其傅里叶级数的系数示于图3.13中。图中指出，这些系数是周期性重复的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 2 \mathbf { j } } } \mathbf { e } ^ { \mathbf { j } ( 2 \pi / N ) n } - { \frac { 1 } { 2 \mathbf { j } } } \mathbf { e } ^ { - \mathbf { j } ( 2 \pi / N ) n }\tag{3.100}
$$

13中。图中指出，这些系数是周期性重复的。然而，在综合公式(3.94)中仅仅用到其中一个周期内的系数。 现在考虑 $2 \pi \omega _ { 0 }$ 为两个整数之比，即当

14中。图中再次表明这些系数的周期性。例如，对于 $N = 5 , a _ { 2 } = a _ { \scriptscriptstyle - 3 }$ ，在该例中就等于 $( \mathbf { \varepsilon } - \mathbf { 1 } / 2 \mathbf { j } )$ 。然而，应该注意到，在长度为5的任意周期内，仅有两个非零的傅里叶系数，因此在综合公式中仅有两个非零项。 例3.11 考虑如下信号：

似。把信号展开为两个复指数信号之和，可得

$$
x [ n ] = { \frac { 1 } { 2 \mathbf { j } } } \mathbf { e } ^ { \mathbf { j } ( 2 \pi / N ) n } - { \frac { 1 } { 2 \mathbf { j } } } \mathbf { e } ^ { - \mathbf { j } ( 2 \pi / N ) n }\tag{3.100}
$$

将它与式(3.94)进行比较，可直接得到

$$
a _ { 1 } = \frac { 1 } { 2 \mathrm { j } } , \quad a _ { - 1 } = - \frac { 1 } { 2 \mathrm { j } }\tag{3.101}
$$

其余系数均为 $0 _ { \circ }$ 如同前面所说的，这些系数以N为周期重复，所以 $a _ { N + 1 } = 1 / 2 \mathrm { j }$ $\mathbf { \delta } _ { a _ { N - 1 } } = \mathbf { \delta } _ { - } 1 / 2 \mathrm { j }$ 0对于这个例子， $N = 5$ 时，其傅里叶级数的系数示于图3.13中。

13中。图中指出，这些系数是周期性重复的。然而，在综合公式(3.94)中仅仅用到其中一个周期内的系数。

图3.13 $\pmb { x } [ n ] = \sin ( 2 \pi / 5 )$ n的傅里叶系数

现在考虑 $2 \pi \omega _ { 0 }$ 为两个整数之比，即当

$$
\omega _ { 0 } = \frac { 2 \pi M } { N }
$$

时的情况。假定M和N没有公共因子， $x [ n ]$ 就有一个基波周期为 $N _ { \circ }$ 再将 $x [ n ]$ 展开为两个复指数之和

$$
x [ n ] = { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { \mathrm { j } M ( 2 \pi / N ) n } - { \frac { 1 } { 2 \mathrm { j } } } \mathrm { e } ^ { - \mathrm { j } M ( 2 \pi / N ) n }
$$

由该式可以直接确定 $a _ { \scriptscriptstyle M } = \left( \mathrm { 1 / 2 j } \right) ,

a _ { \scriptscriptstyle - M } = \left( \mathrm { ~ - 1 / 2 j } \right)$ ，而在一个长度为N的周期内，其余系数均为$\mathbf { 0 } _ { \mathrm { ~ o ~ } }$ 以 $M = 3$ 和 $N = 5$ 为例的傅里叶系数示于图3.14中。图中再次表明这些系数的周期性。例如，对于 $N = 5 , a _ { 2 } = a _ { \scriptscriptstyle - 3 }$ ，在该例中就等于 $( \mathbf { \varepsilon } - \mathbf { 1 } / 2 \mathbf { j } )$ 。然而，应该注意到，在长度为5的任意周期内，仅有两个非零的傅里叶系数，因此在综合公式中仅有两个非零项。

图3.14 $\pmb { x } [ n ] = \sin 3 ( 2 \pi 5 ) \pi$ 的傅里叶系数

例3.

图3.14 $\pmb { x } [ n ] = \sin 3 ( 2 \pi 5 ) \pi$ 的傅里叶系数

例3.11 考虑如下信号：

$$
x [ n ] = 1 + \sin { \left( \frac { 2 \pi } { N } \right) } n + 3 \cos { \left( \frac { 2 \pi } { N } \right) } n + \cos { \left( \frac { 4 \pi } { N } n + \frac { \pi } { 2 } \right) }
$$

这个信号是周期的，其周期为N，与例3.

10类似，将 ${ \pmb x } [ { \pmb n } ]$ 直接展开成复指数形式，得到

$$
x [ n ] = 1 + { \frac { 1 } { 2 \mathrm { j } } } [ \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } - \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } ] + { \frac { 3 } { 2 } } [ \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } ] + { \frac { 1 } { 2 } } [ \mathrm { e } ^ { \mathrm { j } ( 4 \pi n / N + \pi / 2 ) } + \mathrm { e } ^ { - \mathrm { j } ( 4 \pi n / N + \pi / 2 ) } ]
$$

相应项归并后，可得

---

## 第 159 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { a _ { 0 } = 1 } } \\
 { { \displaystyle a _ { 1 } = \frac { 3 } { 2 } + \frac { 1 } { 2 { \bf j } } = \frac { 3 } { 2 } - \frac { 1 } { 2 } ; } } \\
 { { \displaystyle a _ { - 1 } = \frac { 3 } { 2 } - \frac { 1 } { 2 { \bf j } } = \frac { 3 } { 2 } + \frac { 1 } { 2 } { \bf j } } } \\
 { { \displaystyle a _ { 2 } = \frac { 1 } { 2 } { \bf j } } } \\
 { { \displaystyle a _ { - 2 } = - \frac { 1 } { 2 } { \bf j } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.15（a)例3.11的傅里叶级数系数的实部和虚部；(b)同一系数的模和相位
Context: 在这个例子中，可注意到对所有的k值， $\mathbf { \boldsymbol { a } } _ { \mathbf { \boldsymbol { - } } \mathbf { \boldsymbol { k } } } = \mathbf { \boldsymbol { a } } _ { \boldsymbol { k } } ^ { * }$ 。事实上，只要 $x [ n ]$ 是实序列，这个关系总是成立的。这一性质与3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = - N _ { 1 } } ^ { N _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{3.102}
$$

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 + \bigg ( \frac { 3 } { 2 } + \frac { 1 } { 2 \mathbf { j } } \bigg ) \mathbf { e } ^ { \mathbf { j } ( 2 \pi / N ) n } + \bigg ( \frac { 3 } { 2 } - \frac { 1 } { 2 \mathbf { j } } \bigg ) \mathbf { e } ^ { - \mathbf { j } ( 2 \pi / N ) n } + \bigg ( \frac { 1 } { 2 } \mathbf { e } ^ { \mathbf { j } \pi / 2 } \bigg ) \mathbf { e } ^ { \mathbf { j } 2 ( 2 \pi / N ) n } + \bigg ( \frac { 1 } { 2 } \mathbf { e } ^ { - \mathbf { j } \pi / 2 } \bigg ) \mathbf { e } ^ { - \mathbf { j }

事实上，只要 $x [ n ]$ 是实序列，这个关系总是成立的。这一性质与3.3节对连续时间周期信号讨论的性质是一致的；并且与连续时间情况下的一样，这一点就意味着，对于一个实周期序列的离散时间傅里叶级数，可有两种等效的表达形式。这些形式与连续时间傅里叶级数的两种表示，即式(3.31)和式(3.32)是很类似的，在习题3.52中将对此进行讨论。对于我们的讨论目的，由式(3.94)和式(3.

32)是很类似的，在习题3.52中将对此进行讨论。对于我们的讨论目的，由式(3.94)和式(3.95)给出的傅里叶级数的指数表达式尤为方便，今后将毫无例外地使用这一形式。 例3.12 在这个例子中，考虑图3.16的离散时间周期方波序列，可以利用式(3.95)求其傅里叶级数。由于在 $\cdot N _ { 1 } \leqslant n \

$$
x [ n ] = 1 + \bigg ( \frac { 3 } { 2 } + \frac { 1 } { 2 \mathbf { j } } \bigg ) \mathbf { e } ^ { \mathbf { j } ( 2 \pi / N ) n } + \bigg ( \frac { 3 } { 2 } - \frac { 1 } { 2 \mathbf { j } } \bigg ) \mathbf { e } ^ { - \mathbf { j } ( 2 \pi / N ) n } + \bigg ( \frac { 1 } { 2 } \mathbf { e } ^ { \mathbf { j } \pi / 2 } \bigg ) \mathbf { e } ^ { \mathbf { j } 2 ( 2 \pi / N ) n } + \bigg ( \frac { 1 } { 2 } \mathbf { e } ^ { - \mathbf { j } \pi / 2 } \bigg ) \mathbf { e } ^ { - \mathbf { j } 2 ( 2 \pi / N ) n }
$$

因此，该例的傅里叶级数系数为

$$
\begin{array} { l } { { a _ { 0 } = 1 } } \\
 { { \displaystyle a _ { 1 } = \frac { 3 } { 2 } + \frac { 1 } { 2 {

{ l } { { a _ { 0 } = 1 } } \\
 { { \displaystyle a _ { 1 } = \frac { 3 } { 2 } + \frac { 1 } { 2 { \bf j } } = \frac { 3 } { 2 } - \frac { 1 } { 2 } ; } } \\
 { { \displaystyle a _ { - 1 } = \frac { 3 } { 2 } - \frac { 1 } { 2 { \bf j } } = \frac { 3 } { 2 } + \frac { 1 } { 2 } { \bf j } } } \\
 { { \displaystyle a _ { 2 } = \frac { 1 } { 2 } { \bf j } } } \\
 { { \displaystyle a _ { - 2 } = - \frac { 1 } { 2 } { \bf j } } } \end{array}
$$

对于综合公式(3.94)求和间隔内其余的k值， $\scriptstyle a _ { k } = 0 ,$ 。

94)求和间隔内其余的k值， $\scriptstyle a _ { k } = 0 ,$ 。再次指出，这些傅里叶系数是周期的，其周期为 $N _ { \circ }$ 例如， $a _ { N } = 1$ $a _ { 3 N - 1 } = \frac { 3 } { 2 } + \frac { 1 } { 2 } \mathrm { j }$ 及 $a _ { 2 \mathrm { ~ - ~ } N } = \frac { 1 } { 2 } \mathrm { j }$ ，等等。在图3.15(a)中，以 $N = 1 0$ 为例，画出了这些系数的实部和虚部，而图3.15(b)则是同一组系数的模和相位。

在这个例子中，可注意到对所有的k值， $\mathbf { \boldsymbol { a } } _ { \mathbf { \boldsymbol { - } } \mathbf { \boldsymbol { k } } } = \mathbf { \boldsymbol { a } } _ { \boldsymbol { k } } ^ { * }$ 。事实上，只要 $x [ n ]$ 是实序列，这个关系总是成立的。这一性质与3.

事实上，只要 $x [ n ]$ 是实序列，这个关系总是成立的。这一性质与3.3节对连续时间周期信号讨论的性质是一致的；并且与连续时间情况下的一样，这一点就意味着，对于一个实周期序列的离散时间傅里叶级数，可有两种等效的表达形式。这些形式与连续时间傅里叶级数的两种表示，即式(3.31)和式(3.32)是很类似的，在习题3.52中将对此进行讨论。对于我们的讨论目的，由式(3.94)和式(3.95)给出的傅里叶级数的指数表达式尤为方便，今后将毫无例外地使用这一形式。

图3.15（a)例3.11的傅里叶级数系数的实部和虚部；(b)同一系数的模和相位

例3.12 在这个例子中，考虑图3.16的离散时间周期方波序列，可以利用式(3.95)求其傅里叶级数。

12 在这个例子中，考虑图3.16的离散时间周期方波序列，可以利用式(3.95)求其傅里叶级数。由于在 $\cdot N _ { 1 } \leqslant n \leqslant N _ { 1 }$ 内有 $\scriptstyle { \mathbf { x } } [ n ] = 1 ,$ 所以将式(3.95)的求和区间选在包括- $N _ { 1 } \leqslant n \leqslant N _ { 1 }$ 这一范围内是特别有利的。这时就可将式(3.95)表示为

$$
a _ { k } = \frac { 1 } { N } \sum _ { n = - N _ { 1 } } ^ { N _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{3.102}
$$

---

## 第 160 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: $$
 \begin{array} { r l }   \gamma ^ { \bullet , t 1 } | | | \hat { | | } | | \hat { | | } | _ { { \mathbf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.16 离散时间周期方波序列
Context: 在图3.17(a)至图3.17(c)中，对于 $2 N _ { 1 } + 1 = 5$ ，当N=10，20和40时的 $\pmb { a } _ { k }$ 示于图中。 3.4节讨论连续时间傅里叶级数的收敛问题时，我们曾以对称周期方波信号为例，并看到随着取的项数趋于无限多，式(3.52)中的有限项和是如何收敛于方波信号的。尤其是在不连续点处观察到吉伯斯现象，随着所考虑的项数的增加，部分和的起伏(见图3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { m = 0 } ^ { 2 N _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) ( m - N _ { 1 } ) } = \frac { 1 } { N } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) N _ { 1 } } \sum _ { m = 0 } ^ { 2 N _ { \mathrm { t } } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) m }\tag{3.103}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
 \begin{array} { r l }   \gamma ^ { \bullet , t 1 } | | | \hat { | | } | | \hat { | | } | _ { { \mathbf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { a _ { k } = \displaystyle \frac { 1 } { N } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) N _ { 1 } } \left( \displaystyle \frac { 1 - \mathrm { e } ^ { - \mathrm { j } k 2 \pi ( 2 N _ { 1 } + 1 ) / N } } { 1 - \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) } } \right) } } \\ { { = \displaystyle \frac { 1 } { N } \displaystyle \frac { \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 2 N ) } [ \mathrm { e } ^ { \mathrm { j } k 2 \pi ( N _ { 1 } + 1 / 2 ) / N } - \math

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 2 N _ { 1 } + 1 } { N } , \quad k = 0 , \pm N , \pm 2 N , \cdots\tag{3.105}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { x } [ n ] = \sum _ { k = - M } ^ { M } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.106}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 作图。

[图像描述] part01_03173784efa2b33db682e4b8b5205eb92fd92ed2ef962fb2d1f8d07eafa8bcdf.jpg

离散时间振荡脉冲序列波形，横轴n(t)，多组周期重复的窄脉冲簇，幅度呈衰减与起伏，属信号时域示意图。

[图像描述] part01_df372b07e93f52a94104a60f334bb1a61031f3e4622347e66d0e9bf314e68fe6.jpg

周期密集竖杆谱线图，横轴n从-40至40，标1/8等刻度。

9)愈来愈向不连续点处压缩，但起伏峰值的大小与部分和中的项数无关而保持不变。现在来研究一个相类似的离散时间方波序列的部分和序列。为了方便起见，先假定周期N为奇数。用图3.16的例子，取$N = 9 , 2 N _ { 1 } + 1 = 5$ ，并对几个不同的M值，在图3.18中对如下信号[n]

历 $m = n + N _ { 1 }$ ，可见式(3.102)就变为

$$
a _ { k } = \frac { 1 } { N } \sum _ { m = 0 } ^ { 2 N _ { 1 } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) ( m - N _ { 1 } ) } = \frac { 1 } { N } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) N _ { 1 } } \sum _ { m = 0 } ^ { 2 N _ { \mathrm { t } } } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) m }\tag{3.103}
$$

式(3.103)的和是一个几何级数的前 $( 2 N _ { 1 } + 1 )$ 项之和，利用习题1.54所得的结果，可以求出为

$$
\begin{array} { l } { { a _ { k } = \displaystyle \frac { 1 } { N } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) N _ { 1 } } \left( \displaystyle \frac { 1 - \mathrm { e } ^ { - \mathrm { j } k 2 \pi ( 2 N _ { 1 }

/ N ) N _ { 1 } } \left( \displaystyle \frac { 1 - \mathrm { e } ^ { - \mathrm { j } k 2 \pi ( 2 N _ { 1 } + 1 ) / N } } { 1 - \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) } } \right) } } \\
 { { = \displaystyle \frac { 1 } { N } \displaystyle \frac { \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 2 N ) } [ \mathrm { e } ^ { \mathrm { j } k 2 \pi ( N _ { 1 } + 1 / 2 ) / N } - \mathrm { e } ^ { - \mathrm { j } k 2 \pi ( N _ { 1 } + 1 / 2 ) / N } ] } { \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 2 N ) } [ \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / 2 N ) } - \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 2 N ) } ] } } } \\
 { { = \displaystyle \frac { 1 } { N } \displaystyle \frac { \sin [ 2 \pi k ( N _ { 1 } + 1 / 2 ) / N ] } {

} \\
 { { = \displaystyle \frac { 1 } { N } \displaystyle \frac { \sin [ 2 \pi k ( N _ { 1 } + 1 / 2 ) / N ] } { \sin ( \pi k / N ) } , \quad k \ne 0 , \pm N , \pm 2 N , \cdots . } } \end{array}\tag{3.104}
$$

且

$$
a _ { k } = \frac { 2 N _ { 1 } + 1 } { N } , \quad k = 0 , \pm N , \pm 2 N , \cdots\tag{3.105}
$$

在图3.17(a)至图3.17(c)中，对于 $2 N _ { 1 } + 1 = 5$ ，当N=10，20和40时的 $\pmb { a } _ { k }$ 示于图中。

图3.16 离散时间周期方波序列

3.4节讨论连续时间傅里叶级数的收敛问题时，我们曾以对称周期方波信号为例，并看到随着取的项数趋于无限多，式(3.52)中的有限项和是如何收敛于方波信号的。

52)中的有限项和是如何收敛于方波信号的。尤其是在不连续点处观察到吉伯斯现象，随着所考虑的项数的增加，部分和的起伏(见图3.9)愈来愈向不连续点处压缩，但起伏峰值的大小与部分和中的项数无关而保持不变。现在来研究一个相类似的离散时间方波序列的部分和序列。为了方便起见，先假定周期N为奇数。用图3.16的例子，取$N = 9 , 2 N _ { 1 } + 1 = 5$ ，并对几个不同的M值，在图3.18中对如下信号[n]

$$
\hat { x } [ n ] = \sum _ { k = - M } ^ { M } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.106}
$$

作图。





$$
 \begin{array} { r l }   \gamma ^ { \bullet , t 1 } | | | \hat { | | } | | \hat { | | } | _ { { \mathbf { l i }

t 1 } | | | \hat { | | } | | \hat { | | } | _ { { \mathbf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf {
 l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { l i } _ {
 \mathsf { l i } _ { l i } _ { \mathsf { l i } _ { l } _ { l } _ { \mathsf { l i } _ { l } _ { l } } } } } } } } } } } } } } } } } } }

\mathsf { l i } _ { l } _ { l } _ { \mathsf { l i } _ { l } _ { l } } } } } } } } } } } } } } } } } } } } } } } } } } } } \\
 {  \langle \mathbf { { c } }  } } & { (  \begin{array} { l } { \mathbf { \backslash } } \\
 { \mathbf { c } } \end{array} } | | | \hat { | } | \mathbf { l i _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { 
l i } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } } _ { \mathsf { l i } _ { \mathsf { l i } _ { \mathsf { l i } } _ { \mathsf { l i } _ { \mathsf { l i } _ } _ { \mathsf { l i } _ { \mathsf { l i } _ { } } } } } } } }

} } _ { \mathsf { l i } _ { \mathsf { l i } _ } _ { \mathsf { l i } _ { \mathsf { l i } _ { } } } } } } } } } } } } } } } } } } } } } \\\ {  \begin{array} { l } { \mathbf { \
backslash } } \\
 { \mathbf { c } \quad } \end{array} | } | \mathbf { l i } | | | \mathbf  l i _  \mathsf { l i } _  \mathsf { l i } \end{array}
$$

图3.17 例3.12 周期方波序列的傅里叶级数系数。图中 $N _ { \pmb { a } _ { k } }$ 是在 $2 N _ { \mathrm { 1 } } + 1 = 5$ 时分别对三种N值画出的。(a) $N = 1 0$ ; (b) $N = 2 0$ ;(c ) N = 40

---

## 第 161 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { x } [ n ] = \sum _ { k = - M + 1 } ^ { M } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.107}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: M=3
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: x[n]
Context: 7 例3.12 周期方波序列的傅里叶级数系数。图中 $N _ { \pmb { a } _ { k } }$ 是在 $2 N _ { \mathrm { 1 } } + 1 = 5$ 时分别对三种N值画出的。(a) $N = 1 0$ ; (b) $N = 2 0$ ;(c ) N = 40 M=3 x[n] x[n] [n] 图3.18 图3.16中的周期方波序列的部分和表示，即式(3.106)和式(3.107)，在 $N = 9$ 和

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: [n] 图3.18 图3.16中的周期方波序列的部分和表示，即式(3.106)和式(3.107)，在 $N = 9$ 和$2 N _ { \uparrow } + 1 = 5$ 时对应于几个不同M值时的波形。(a)M =1;(b) M=2;(c)M=3;(d)M=4
Context: 由图3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: x[n]
Context: 三种N值画出的。(a) $N = 1 0$ ; (b) $N = 2 0$ ;(c ) N = 40 M=3 x[n] x[n] [n] 图3.18 图3.16中的周期方波序列的部分和表示，即式(3.106)和式(3.107)，在 $N = 9$ 和$2 N _ { \uparrow } + 1 = 5$ 时对应于几个不同M值时的波形。(a)M =1;(b) M=2;(c)M=3;(d)M=4 由图3.18可见，对于 $M = 4$ ，

[图像描述] part01_825975b5e1757dec0a8391929bd6b598571e15521739e98a221ec680f6dc560f.jpg

离散周期冲激序列δ[n]，M=3，n=-18至18上在0及±6、±12等处有竖杆簇。

[图像描述] part01_92f5bcbe1cb87116cf524c5a41808884133f3507c2e1fce860342233cb0711dc.jpg

离散序列(b)，n=-18至18上按周期成组的竖杆簇。

[图像描述] part01_9d7cea25790e51aae16d2d0a5b6022cdb0d9effccd1f105a148215b9acef15e9.jpg

周期离散序列(d)，n=-18至18分组竖杆，中心段稀疏。

[图像描述] part01_b34bda4b91a0c6159856477ac8f03667b28d5511f359d8688d2abebca4928003.jpg

离散序列(c)，n=-18至18周期分组的竖杆簇。

(a)M =1;(b) M=2;(c)M=3;(d)M=4
Context: 由图3.18可见，对于 $M = 4$ ，部分和 ${ \hat { x } } [ n ] = x { \left[ n \right] }$ 。可见，与连续时间情况相比，这里不存在任何收敛问题，也没有吉伯斯现象。事实上，一般来讲离散时间傅里叶级数不存在任何收敛问题。

事实上，一般来讲离散时间傅里叶级数不存在任何收敛问题。究其原因，依赖于这样一个事实：任何离散时间周期序列 ${ \pmb x } [ { \pmb n } ]$ 完全是由有限个参数(即N个)来表征的，这就是在一个周期内的N个序列值。傅里叶级数分析公式(3.95)只是把这N个参数变换为一组等效的N个傅里叶系数值；而综合公式(3.

95)只是把这N个参数变换为一组等效的N个傅里叶系数值；而综合公式(3.94)则告诉我们如何利用一个有限项级数来恢复原来的序列值。因此，若N为奇数，而我们取 $M = ( N - 1 ) / 2$ ，那么式(3.106)中的和就完全包括了N项，于是由综合公式就能得到 ${ \hat { x } } [ n ] = x [ n ]$ 。类似地，若N为偶数，可以令

由图3.18可见，对于 $M = 4$ ，部分和 ${ \hat { x } } [ n ] = x { \left[ n \right] }$ 。可见，与连续时间情况相比，这里不存在任何收敛问题，也没有吉伯斯现象。事实上，一般来讲离散时间傅里叶级数不存在任何收敛问题。究其原因，依赖于这样一个事实：任何离散时间周期序列 ${ \pmb x } [ { \pmb n } ]$ 完全是由有限个参数(即N个)来表征的，这就是在一个周期内的N个序列值。傅里叶级数分析公式(3.95)只是把这N个参数变换为一组等效的N个傅里叶系数值；而综合公式(3.94)则告诉我们如何利用一个有限项级数来恢复原来的序列值。因此，若N为奇数，而我们取 $M = ( N - 1 ) / 2$ ，那么式(3.

因此，若N为奇数，而我们取 $M = ( N - 1 ) / 2$ ，那么式(3.106)中的和就完全包括了N项，于是由综合公式就能得到 ${ \hat { x } } [ n ] = x [ n ]$ 。类似地，若N为偶数，可以令

$$
\hat { x } [ n ] = \sum _ { k = - M + 1 } ^ { M } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.107}
$$

那么，在 $M = N / 2$ 时，这个和式仍由N项组成，由式(3.94)仍可得出 ${ \hat { x } } [ n ] = x [ n ]$ 的结论。

相比之下，一个连续时间周期信号在单个周期内有连续取值问题，这就要求用无限多个傅里叶系数来表示它。因此，式(3.52)中没有任何一个部分和可以得到真正的 ${ \pmb x } ( t )$ 值。这样，就像3.

因此，式(3.52)中没有任何一个部分和可以得到真正的 ${ \pmb x } ( t )$ 值。这样，就像3.4节所讨论的，随着项数趋于无穷多而考虑求极限的问题时，收敛问题就自然产生了。

3.7 离散时间傅里叶级数性质

离散时间和连续时间傅里叶级数性质之间存在着很大的相似性。将列于表3.2的离散时间傅里叶级数的性质与表3.1的性质进行对比很容易就能证实这一点。

---

## 第 162 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \longleftrightarrow a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表3.2 离散时间傅里叶级数性质
Context: 139 上述大部分性质的导出与对应的连续时间傅里叶级数性质的导出是很类似的，并且其中的几个将在本章末的习题中考虑。另外，在第5章中将会看到，大部分性质都能够从离散时间傅里叶变换相应的性质中推论出来。因此，在下面的各小节中将只限于讨论与连续时间情况相比有重要差别的几个性质。

[图像描述] part01_a4d0cf05a8e5e0fd5302bfc2be7d2b9db04a3fe1992af3b9fd231c6580f42766.jpg

教材表格截图，多列中文与数学公式，为傅立叶变换性质对照表。

因此，在下面的各小节中将只限于讨论与连续时间情况相比有重要差别的几个性质。同时，用一些例子来说明离散时间傅里叶级数性质在建立一些概念和简化许多周期序列的傅里叶级数的复杂性方面的一些用处。
Structured table: <table><tr><td>性 质</td>
<td>周期信号</td>
<td></td>
<td>傅里叶级数系数</td>
</tr>
<tr><td></td>
<td> ${ \pmb x } [ { \pmb n } ] _ { 1 }$  周期为  ${ \pmb y } [ { \pmb n } ] \big ]$  基本频率</td>
<td> $N ,$   $\omega _ { 0 } = 2 \pi \mathcal { N }$ </td>
<td> $\left. \begin{array} { c }

$   $\omega _ { 0 } = 2 \pi \mathcal { N }$ </td>
<td> $\left. \begin{array} { c } { { a _ { k } } } \\
 { { } } \\
 { { b _ { k } } } \end{array} \right\}$  周期的，周期为N</td>
</tr>
<tr><td>线性</td>
<td> $A x [ n ] + B y [ n ]$ </td>
<td></td>
<td> $A a _ { k } + B b _ { k }$ </td>
</tr>
<tr><td>时移</td>
<td> ${ \pmb x } [ { \pmb n } - { \pmb n } _ { 0 } ]$ </td>
<td></td>
<td> $a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi \ : N ) \ : n _ { 0 } }$ </td>
</tr>
<tr><td>频移</td>
<td> $\mathrm { e } ^ { \mathrm { j } M ( 2

\pi \ : N ) \ : n _ { 0 } }$ </td>
</tr>
<tr><td>频移</td>
<td> $\mathrm { e } ^ { \mathrm { j } M ( 2 \sigma N ) n } x \big [ n \big ]$ </td>
<td></td>
<td> $\pmb { a } _ { k \mathrm { ~ } \mathrm { ~ } \mathrm { ~ } \ M }$ </td>
</tr>
<tr><td>共轭</td>
<td> $x ^ { * } \left[ n \right]$ </td>
<td></td>
<td> $a _ { \scriptscriptstyle - k } ^ { \scriptscriptstyle * }$ </td>
</tr>
<tr><td>时间反转</td>
<td> $x [ { \mathbf { \Gamma } } - { \pmb { n } } ]$ </td>
<td></td>
<td> $\pmb { a } _ { \mathrm { ~ } - \pmb { k } }$ </td>
</tr>
<tr><td>时域尺度变换</td>
<td> $x _ { (

$\pmb { a } _ { \mathrm { ~ } - \pmb { k } }$ </td>
</tr>
<tr><td>时域尺度变换</td>
<td> $x _ { ( m ) } \left[ n \right] = \left\{ { \begin{array} { l l } { x { \left[ n / m \right] } } \\
 { 0 , } \end{array} } \right.$ </td>
<td>，若 n 是m的倍数</td>
<td> ${ \frac { 1 } { m } } a _ { k } ,$  (看成周期的，周期为  $m N )$ </td>
</tr>
<tr><td>周期卷积</td>
<td> $\sum _ { r = \sqrt { N _ { \rangle } } } \pmb { x } [ r ] \pmb { y } [ \pmb { n } - \pmb { r } ]$ </td>
<td>若 n 不是 m 的倍数</td>
<td> $N a _ { k } b _ { k }$

y } [ \pmb { n } - \pmb { r } ]$ </td>
<td>若 n 不是 m 的倍数</td>
<td> $N a _ { k } b _ { k }$ </td>
</tr>
<tr><td>相乘</td>
<td> ${ \pmb x } [ { \pmb n } ] { \pmb y } \{ { \pmb n } \}$ </td>
<td></td>
<td> $\sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }$ </td>
</tr>
<tr><td>一阶差分</td>
<td> ${ \pmb x } [ n ] - { \pmb x } [ n - 1 ]$ </td>
<td></td>
<td> $\left( 1 - \mathbf { e } ^ { - \mathbf { j } k ( 2 \pi N ) } \right) a _ { k }$ </td>
</tr>
<tr><td>求和</td>
<td> $\sum _ { k = - \infty } ^ { n } x [ k ]$

N ) } \right) a _ { k }$ </td>
</tr>
<tr><td>求和</td>
<td> $\sum _ { k = - \infty } ^ { n } x [ k ]$  仅当  ${ \pmb a } _ { 0 } = { \pmb 0 }$ </td>
<td>才为有限</td>
<td> ${ \biggl ( } { \frac { 1 } { 1 - { \mathrm { e } } ^ { - { \mathrm { j } } k ( 2 \pi N ) } } } { \biggr ) } a _ { k }$ </td>
</tr>
<tr><td>实信号的共轭对称性</td>
<td>值且为周期的  $x [ n ]$  为实信号</td>
<td></td>
<td> $\int ^ { a _ { k } } = a _ { - k } ^ { \ast }$   $\mathcal { R } e \ \{ \boldsymbol { a } _ { k } \} \ = \mathcal { R } e \ \{

} = a _ { - k } ^ { \ast }$   $\mathcal { R } e \ \{ \boldsymbol { a } _ { k } \} \ = \mathcal { R } e \ \{ \boldsymbol { a } _ { \mathrm { ~ - ~ } k } \}$   $I m \{ a _ { k } \} = - I m \{ a _ {  k } \}$ </td>
</tr>
<tr><td>实偶信号</td>
<td></td>
<td></td>
<td> $\mid a _ { k } \mid = \mid a _ { { \scriptscriptstyle - k } } \mid$   $\bigcup { \bf \Phi } _ { { \bf \Phi } } \mathbf { a } _ { k } = - \pounds { \bf \Phi } _ { { \bf \Phi } } \mathbf { a } _ { \mathrm { \Phi } - k }$ </td>
</tr>
<tr><td>实奇信号</td>
<td> $\pmb { x } [ \pmb { n } ]$

a } _ { \mathrm { \Phi } - k }$ </td>
</tr>
<tr><td>实奇信号</td>
<td> $\pmb { x } [ \pmb { n } ]$  为实偶信号  ${ \pmb x } [ { \pmb n } ]$  为实奇信号</td>
<td></td>
<td> ${ a } _ { k }$  为实偶数  ${ \pmb a } _ { { \pmb k } }$  为纯虚奇数</td>
</tr>
<tr><td>实信号的奇偶分解</td>
<td> $\lceil x _ { e } \left[ n \right] = { \mathcal { Z } } { \nu } \{ x [ n ] \} \qquad [ x [ n ]$ </td>
<td>为实]</td>
<td> $\pmb { \mathcal { R } e } \{ \pmb { a } _ { k } \}$ </td>
</tr>
<tr><td></td>
<td> $\left\{ { { x

$\pmb { \mathcal { R } e } \{ \pmb { a } _ { k } \}$ </td>
</tr>
<tr><td></td>
<td> $\left\{ { { x } _ { o } } [ n ] = O d \right\} x [ n ] \left\| \left[ \begin{array} { l l } { \mathbf { \sigma } [ x [ n ] } \end{array} \right] \right.$ </td>
<td>为实]</td>
<td> $\mathrm { j } I m \{ a _ { k } \}$ </td>
</tr>
<tr><td></td>
<td>周期信号的帕斯瓦尔定理  $\frac { 1 } { N } = \sum _ { n = \langle N \rangle } \mid x [ n ] \mid ^ { 2 } = \sum _ { k = \langle N \rangle } \mid a _ { k } \mid ^ { 2 }$ </td>
<td></td>
<td></td>
</tr>
</table>

<table><tr><td>性 质</td>
<td>周期信号</td>
<td></td>
<td>傅里叶级数系数</td>
</tr>
<tr><td></td>
<td> ${ \pmb x } [ { \pmb n } ] _ { 1 }$  周期为  ${ \pmb y } [ { \pmb n } ] \big ]$  基本频率</td>
<td> $N ,$   $\omega _ { 0 } = 2 \pi \mathcal { N }$ </td>
<td> $\left. \begin{array} { c } { { a _ { k } } } \\
 { { } } \\
 { { b _ { k } } } \end{array} \right\}$  周期的，周期为N</td>
</tr>
<tr><td>线性</td>
<td> $A x [ n ] + B y [ n ]$ </td>
<td></td>
<td> $A a _ { k } + B b _ { k }$ </td>
</tr>
<tr><td>时移</td>
<td> ${ \pmb x } [ { \pmb n } - { \pmb n } _ { 0 } ]$ </td>
<td></td>
<td> $a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi \ : N ) \ : n _ { 0 } }$

]$ </td>
<td></td>
<td> $a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi \ : N ) \ : n _ { 0 } }$ </td>
</tr>
<tr><td>频移</td>
<td> $\mathrm { e } ^ { \mathrm { j } M ( 2 \sigma N ) n } x \big [ n \big ]$ </td>
<td></td>
<td> $\pmb { a } _ { k \mathrm { ~ } \mathrm { ~ } \mathrm { ~ } \ M }$ </td>
</tr>
<tr><td>共轭</td>
<td> $x ^ { * } \left[ n \right]$ </td>
<td></td>
<td> $a _ { \scriptscriptstyle - k } ^ { \scriptscriptstyle * }$ </td>
</tr>
<tr><td>时间反转</td>
<td> $x [ { \mathbf { \Gamma } } - { \pmb { n } } ]$ </td>
<td></td>
<td> $\pmb { a } _ { \mathrm { ~ } - \pmb { k } }$ </td>
</tr>
<tr><td>时域尺度变换</td>
<td> $x _ { ( m ) } \left[ n \right] = \left\{ { \begin{array} { l l } { x { \left[ n / m \right] } } \\
 { 0 ,

$x _ { ( m ) } \left[ n \right] = \left\{ { \begin{array} { l l } { x { \left[ n / m \right] } } \\
 { 0 , } \end{array} } \right.$ </td>
<td>，若 n 是m的倍数</td>
<td> ${ \frac { 1 } { m } } a _ { k } ,$  (看成周期的，周期为  $m N )$ </td>
</tr>
<tr><td>周期卷积</td>
<td> $\sum _ { r = \sqrt { N _ { \rangle } } } \pmb { x } [ r ] \pmb { y } [ \pmb { n } - \pmb { r } ]$ </td>
<td>若 n 不是 m 的倍数</td>
<td> $N a _ { k } b _ { k }$ </td>
</tr>
<tr><td>相乘</td>
<td> ${ \pmb x } [ { \pmb n } ] { \pmb y } \{ { \pmb n } \}$ </td>
<td></td>
<td> $\sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }$ </td>
</tr>
<tr><td>一阶差分</td>
<td> ${ \pmb x } [ n ] - { \pmb x } [ n - 1 ]$

{ k - l }$ </td>
</tr>
<tr><td>一阶差分</td>
<td> ${ \pmb x } [ n ] - { \pmb x } [ n - 1 ]$ </td>
<td></td>
<td> $\left( 1 - \mathbf { e } ^ { - \mathbf { j } k ( 2 \pi N ) } \right) a _ { k }$ </td>
</tr>
<tr><td>求和</td>
<td> $\sum _ { k = - \infty } ^ { n } x [ k ]$  仅当  ${ \pmb a } _ { 0 } = { \pmb 0 }$ </td>
<td>才为有限</td>
<td> ${ \biggl ( } { \frac { 1 } { 1 - { \mathrm { e } } ^ { - { \mathrm { j } } k ( 2 \pi N ) } } } { \biggr ) } a _ { k }$ </td>
</tr>
<tr><td>实信号的共轭对称性</td>
<td>值且为周期的  $x [ n ]$  为实信号</td>
<td></td>
<td> $\int ^ { a _ { k } } = a _ { - k } ^ { \ast }$   $\mathcal { R } e \ \{ \boldsymbol { a } _ { k } \} \ = \mathcal { R

a _ { k } } = a _ { - k } ^ { \ast }$   $\mathcal { R } e \ \{ \boldsymbol { a } _ { k } \} \ = \mathcal { R } e \ \{ \boldsymbol { a } _ { \mathrm { ~ - ~ } k } \}$   $I m \{ a _ { k } \} = - I m \{ a _ {  k } \}$ </td>
</tr>
<tr><td>实偶信号</td>
<td></td>
<td></td>
<td> $\mid a _ { k } \mid = \mid a _ { { \scriptscriptstyle - k } } \mid$   $\bigcup { \bf \Phi } _ { { \bf \Phi } } \mathbf { a } _ { k } = - \pounds { \bf \Phi } _ { { \bf \Phi } } \mathbf { a } _ { \mathrm { \Phi } - k }$ </td>
</tr>
<tr><td>实奇信号</td>
<td> $\pmb { x } [ \pmb { n } ]$  为实偶信号  ${ \pmb x } [ { \pmb n } ]$  为实奇信号</td>
<td></td>
<td> ${ a } _ { k }$  为实偶数  ${ \pmb a } _ { { \pmb k } }$

为实奇信号</td>
<td></td>
<td> ${ a } _ { k }$  为实偶数  ${ \pmb a } _ { { \pmb k } }$  为纯虚奇数</td>
</tr>
<tr><td>实信号的奇偶分解</td>
<td> $\lceil x _ { e } \left[ n \right] = { \mathcal { Z } } { \nu } \{ x [ n ] \} \qquad [ x [ n ]$ </td>
<td>为实]</td>
<td> $\pmb { \mathcal { R } e } \{ \pmb { a } _ { k } \}$ </td>
</tr>
<tr><td></td>
<td> $\left\{ { { x } _ { o } } [ n ] = O d \right\} x [ n ] \left\| \left[ \begin{array} { l l } { \mathbf { \sigma } [ x [ n ] } \end{array} \right] \right.

d \right\} x [ n ] \left\| \left[ \begin{array} { l l } { \mathbf { \sigma } [ x [ n ] } \end{array} \right] \right.$ </td>
<td>为实]</td>
<td> $\mathrm { j } I m \{ a _ { k } \}$ </td>
</tr>
<tr><td></td>
<td>周期信号的帕斯瓦尔定理  $\frac { 1 } { N } = \sum _ { n = \langle N \rangle } \mid x [ n ] \mid ^ { 2 } = \sum _ { k = \langle N \rangle } \mid a _ { k } \mid ^ { 2 }$ </td>
<td></td>
<td></td>
</tr>
</table>
表3.2 离散时间傅里叶级数性质

上述大部分性质的导出与对应的连续时间傅里叶级数性质的导出是很类似的，并且其中的几个将在本章末的习题中考虑。另外，在第5章中将会看到，大部分性质都能够从离散时间傅里叶变换相应的性质中推论出来。

另外，在第5章中将会看到，大部分性质都能够从离散时间傅里叶变换相应的性质中推论出来。因此，在下面的各小节中将只限于讨论与连续时间情况相比有重要差别的几个性质。同时，用一些例子来说明离散时间傅里叶级数性质在建立一些概念和简化许多周期序列的傅里叶级数的复杂性方面的一些用处。

与连续时间情况相同，下面将用一种简便的符号来表示一个周期信号和它的傅里叶级数系数之间的关系。若 ${ \pmb x } [ { \pmb n } ]$ 是一个周期信号，周期为 $N$ ，其傅里叶级数系数记为 ${ \pmb a } _ { k }$ ，那么就写成

$$
x [ n ] \longleftrightarrow a _ { k }
$$

3.7.1 相乘

傅里叶级数表示的相乘性质是体现出连续时间和离散时间情况之间性质有差别的例子。

由表3.1知道，两个周期为T的连续时间信号的乘积还是一个周期为T的周期信号，它的傅里叶级 $T$ 数系数序列就是被乘的这两个信号的傅里叶级数系数序列的卷积。在离散时间情况下，假设

---

## 第 163 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] - x [ n - 1 ] \longleftrightarrow ( 1 - \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) } ) a _ { k }\tag{3.109}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] y [ n ] \longleftrightarrow d _ { k } = \sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }\tag{3.108}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x [ n ] \longleftrightarrow \cdots \ : a _ { k } } \\
 { y [ n ] \longleftrightarrow \ : b _ { k } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \ { \overset { \mathcal { F S } } { \longleftrightarrow } } \ a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { 1 } { N } } \sum _ { n = \langle N \rangle } | x [ n ] | ^ { 2 } = \sum _ { k = \langle N \rangle } | a _ { k } | ^ { 2 }\tag{3.110}
$$

和

$$
\begin{array} { r } { x [ n ] \longleftrightarrow \cdots \ : a _ { k } } \\
 { y [ n ] \longleftrightarrow \ : b _ { k } } \end{array}
$$

都是周期的，且周期为N，那么乘积 ${ \bf \Phi } _ { , { \pmb x } } [ { \pmb n } ] { \pmb y } [ { \pmb n } ]$ 也是一个周期为N的周期序列。由习题3.57所证明的，它的傅里叶系数 $d _ { k }$ 为

$$
x [ n ] y [ n ] \longleftrightarrow d _ { k } = \sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }\tag{3.108}
$$

除了求和变量现在要限制在N个连续的样本区间以外，式(3.108)就类似于卷积的定义。正如习题3.57所指出的，求和可以在任何l的相继N个值上进行。

108)就类似于卷积的定义。正如习题3.57所指出的，求和可以在任何l的相继N个值上进行。这种类型的运算称为两个周期的傅里叶系数序列之间的周期卷积(periodic convolution)，而求和变量从- $\infty$ 到∞的这种卷积和的形式有时就称为非周期卷积(aperiodic convolution)，以区别于周期卷积。

3.7.2 一次差分

与连续时间傅里叶级数的微分性质相并列的是离散时间序列的一次差分运算，其定义为$x [ n ] - x [ n - 1 ]$ 。若 $x \{ n \}$ 是周期的，周期为N，那么 $\gamma [ n ]$ 也是周期的，周期为N，因为将 ${ \pmb x } [ { \pmb n } ]$ 移位，或者把 ${ \pmb x } [ { \pmb n } ]$ 与另一个周期为N的周期信号进行线性组合，总是得到一个周期为N的周期信号。

同样，若

$$
x [ n ] \ { \overset { \mathcal { F S } } { \longleftrightarrow } } \ a _ { k }
$$

则对应于 $x [ n ]$ 一次差分的傅里叶系数可表示成

$$
x [ n ] - x [ n - 1 ] \longleftrightarrow ( 1 - \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) } ) a _ { k }\tag{3.109}
$$

利用表3.2的时移和线性性质，这是很容易得到的。在求一次差分的傅里叶级数系数比求原序列的傅里叶系数更容易时，常常使用这个性质(见习题3.31)。

3.7.3 离散时间周期信号的帕斯瓦尔定理

习题3.57已经指出，离散时间周期信号的帕斯瓦尔定理是

$$
{ \frac { 1 } { N } } \sum _ { n = \langle N \rangle } | x [ n ] | ^ { 2 } = \sum _ { k = \langle N \rangle } | a _ { k } | ^ { 2 }\tag{3.

110}
$$

其中 $\pmb { a } _ { k }$ 是 $x [ n ]$ 的傅里叶级数系数，N是周期。和连续时间情况相同，上式左边是 ${ \pmb x } [ { \pmb n } ]$ 在一个周期内的平均功率，而 $\mid a _ { k } \mid ^ { 2 }$ 是 $x [ n ]$ 的第k次谐波的平均功率。据此，帕斯瓦尔定理再一次表明：一个周期信号的平均功率等于它的所有谐波分量的平均功率之和。当然，在离散时间中只有N个不同的谐波分量。同时，由于 $\pmb { a } _ { k }$ 也是周期的，周期为N，所以式(3.110)右边的求和可以在任何k的N个相继值上进行。

3.7.4 举例

这一小节将给出几个例子来说明如何利用离散时间傅里叶级数的性质来表征离散时间周期信号，以及计算它们的傅里叶级数表示式。具体而言，列于表3.

具体而言，列于表3.2的这些性质可用于简化求取一个给定信号的傅里叶级数系数的过程。首先，这涉及到利用其他信号来表示这个给定信号，而前者的傅里叶级数系数是已知的，或者是比较容易求得的，然后利用表3.2就可以利用其表示给定信号的傅里叶级数系数。例3.13就是这种应用的例子。例3.14则用来说明根据某些部分信息来确定一个序列。例3.15说明表3.2中周期卷积性质的应用。

---

## 第 164 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.19(a)例3.13的周期序列 ${ \pmb x } [ { \pmb n } ]$ ，表示为(b)和(c)之和；(b)方波序列 $\mathbf { x } _ { 1 } \left[ \pmb { n } \right]$ ;(c)直流序列 $\left| x _ { 2 } \left[ n \right] \right.$
Context: (3.114) 例3.14 关于某一序列 $\pmb { x } [ \pmb { n } ]$ 给出如下条件：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \left\{ \begin{array} { l l } { { 1 \sin ( 3 \pi k / 5 ) } } \\
 { { \overline { { 5 } } \ \frac { \sin ( \pi k / 5 ) } { \sin ( \pi k / 5 ) } , } } \\
 { { 3 } } \\
 { { \overline { { 5 } } , } } \end{array} \right. \quad k \neq 0 , \pm 5 , \pm 1 0 , \cdots .\tag{3.112}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = b _ { k } + c _ { k }\tag{3.111}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { 0 } = \frac { 1 } { 5 } \sum _ { n = 0 } ^ { 4 } x _ { 2 } [ n ] = 1\tag{3.113}
$$

例3.13 现在来考虑求图3.19(a)的 $\pmb { x } [ \pmb { n } ]$ 的傅里叶级数系数 ${ \pmb a } _ { k }$ 的问题。该序列有一个基波周期为 ${ \pmb 5 } _ { \circ } ~ { \pmb x } [ { \pmb n } ]$ 可以看成由图3.19(b)的方波序列 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 与图3.19(c)的直流序列 $\pmb { x } _ { 2 } \left[ \pmb { n } \right]$ 之和。现将 $\pmb { x } _ { 1 } \left[ \pmb { n } \right]$ 的傅里叶级数系数记为 $b _ { k } , \pmb { x } _ { 2 } [ \pmb { n } ]$ 的傅里叶级数系数记为 $\pmb { c } _ { k }$ ，利用表3.2的线性性质可以得出

$$
a _ { k } = b _ { k } + c _ { k }\tag{3.111}
$$

由例3.

$1 2 ( N _ { \mathfrak { r } } = 1$ 和N=5)可知，相应于 $x _ { 1 } \left[ n \right]$ 的 $b _ { k }$ 可以表示为

$$
b _ { k } = \left\{ \begin{array} { l l } { { 1 \sin ( 3 \pi k / 5 ) } } \\
 { { \overline { { 5 } } \ \frac { \sin ( \pi k / 5 ) } { \sin ( \pi k / 5 ) } , } } \\
 { { 3 } } \\
 { { \overline { { 5 } } , } } \end{array} \right. \quad k \neq 0 , \pm 5 , \pm 1 0 , \cdots .\tag{3.112}
$$

序列 $x _ { 2 } \left[ n \right]$ 仅有一个直流值，它由零次傅里叶级数系数表示为

$$
c _ { 0 } = \frac { 1 } { 5 } \sum _ { n = 0 } ^ { 4 } x _ { 2 } [ n ] = 1\tag{3.

113}
$$

因为离散时间傅里叶级数系数是周期的，所以当h为5的整倍数时， $\scriptstyle { c _ { k } = 1 _ { \circ } \ x _ { 2 } \left[ n \right] }$ 其余的系数都必须为零，因为 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 仅包含一个直流分量。将 $\boldsymbol { b } _ { k }$ 和 $\pmb { c } _ { \pmb { k } }$ 的表示式代入式(3.111)可求得

(3.114)

图3.19(a)例3.13的周期序列 ${ \pmb x } [ { \pmb n } ]$ ，表示为(b)和(c)之和；(b)方波序列 $\mathbf { x } _ { 1 } \left[ \pmb { n } \right]$ ;(c)直流序列 $\left| x _ { 2 } \left[ n \right] \right.$

例3.14 关于某一序列 $\pmb { x } [ \pmb { n } ]$ 给出如下条件：

1. $\pmb { x } [ \pmb { n } ]$ 是周期的，周期 $N = 6$ 0

2.

$\pmb { x } [ \pmb { n } ]$ 是周期的，周期 $N = 6$ 0

2. $\sum _ { n = 0 } ^ { 5 } x \left[ n \right] \ = 2$ 0

3. $\sum _ { n = 2 } ^ { 7 } \left( \frac { \mathbf { \partial } } { \mathbf { \partial } } - 1 \right) ^ { n } x \left[ \mathbf { \nabla } n \right] \ = \ 1 _ { \circ }$

4.

在满足上述三个条件的所有信号中， ${ \pmb x } [ { \pmb n } ]$ 具有在每个周期内最小的功率。

试求 ${ \pmb x } [ { \pmb n } ]$ 。将 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶级数系数记为 ${ \pmb a } _ { k }$ ，根据条件2，可以得出 $a _ { 0 } = 1 / 3 ,$ 注意， $( \mathbf { \partial } - \mathbf { 1 } ) ^ { n } =$ $\mathbf { e } ^ { - \mathbf { j } \overline { { \boldsymbol { \pi } } } } = \mathbf { e } ^ { - \mathbf { j } ( 2 \pi / 6 ) 3 \boldsymbol { n } }$ ，由条件3可得 $a _ { 3 } = 1 / 6 ,$ 。根据帕斯瓦尔定理(见表3.2)， $\pmb { x } [ \pmb { n } ]$ 的平均功率是

---

## 第 165 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w [ n ] = \sum _ { r = \langle N \rangle } x [ r ] y [ n - r ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w \{ n \} = \sum _ { r = \langle \gamma \rangle } x [ r ] x [ n - r ] = \sum _ { r = - 3 } ^ { 3 } x [ r ] x [ n - r ]\tag{3.118}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { k } = { \frac { \sin ^ { 2 } ( 3 \pi k / 7 ) } { 7 \sin ^ { 2 } ( \pi k / 7 ) } }\tag{3.117}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.20 满足例3.14 所给条件的序列 x[n]
Context: 如图3.20所示。 例3.15 这个例子在已知一个傅里叶级数系数代数表示式的情况下，要求确定一个周期序列，并画出它。在这个过程中也将用到离散时间傅里叶级数的周期卷积性质(见表3.2)。如该表所示及习题3.58所证明的，若 ${ \pmb x } [ { \pmb n } ]$ 和y[n]都是周期为N的周期序列，则信号

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = a _ { 0 } + a _ { 3 } \mathrm { e } ^ { \mathrm { j } \pi n } = ( 1 / 3 ) + ( 1 / 6 ) ( - 1 ) ^ { n }\tag{3.116}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w [ n ] = \sum _ { r = - 3 } ^ { 3 } { \hat { x } } [ r ] x [ n - r ] = \sum _ { r = - \infty } ^ { + \infty } { \hat { x } } [ r ] x [ n - r ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
P = \sum _ { k = 0 } ^ { 5 } | a _ { k } | ^ { 2 }\tag{3.115}
$$

$$
P = \sum _ { k = 0 } ^ { 5 } | a _ { k } | ^ { 2 }\tag{3.115}
$$

因为每一个非零系数都在P中提供一个正的量，又因为 $\pmb { a } _ { 0 }$ 和 ${ \pmb a } _ { 3 }$ 的值已经确定，所以要使P最小，就只有选 $a _ { 1 } = a _ { 2 } = a _ { 4 } = a _ { 5 } = 0$ ，这样就得到

$$
x [ n ] = a _ { 0 } + a _ { 3 } \mathrm { e } ^ { \mathrm { j } \pi n } = ( 1 / 3 ) + ( 1 / 6 ) ( - 1 ) ^ { n }\tag{3.116}
$$

如图3.20所示。

图3.20 满足例3.14 所给条件的序列 x[n]

例3.15 这个例子在已知一个傅里叶级数系数代数表示式的情况下，要求确定一个周期序列，并画出它。在这个过程中也将用到离散时间傅里叶级数的周期卷积性质(见表3.2)。

在这个过程中也将用到离散时间傅里叶级数的周期卷积性质(见表3.2)。如该表所示及习题3.58所证明的，若 ${ \pmb x } [ { \pmb n } ]$ 和y[n]都是周期为N的周期序列，则信号

$$
w [ n ] = \sum _ { r = \langle N \rangle } x [ r ] y [ n - r ]
$$

也是周期为N的周期序列。这里，求和可以在任意r的N个相继值上进行；另外， ${ \pmb w } [ { \pmb n } ]$ 的傅里叶级数系数等于 $N _ { _ { a _ { * } b _ { * } } }$ ，其中 ${ \pmb { a } } _ { \pmb { k } }$ 和 $\boldsymbol { b } _ { k }$ 分别为 ${ \pmb x } [ { \pmb n } ]$ 和y[n]的傅里叶系数。

现在假设已被告知，某一信号 ${ \pmb w } \left[ { \pmb n } \right]$ 是周期的，其基波周期 $N = 7$ ，而且它的傅里叶级数系数为

$$
c _ { k } = { \frac { \sin ^ { 2 } ( 3 \pi k / 7 ) } { 7 \sin ^ { 2 } ( \pi k / 7 ) } }\tag{3.117}
$$

由此式可观察到 $c _ { k } = 7 d _ { k } ^ { 2 }$ ，其中 $d _ { k }$ 就是如例3.12 中的方波 $\pmb { x } [ \pmb { n } ]$ ，在 $N _ { 1 } = 1$ 和 $N = 7$ 时的傅里叶级数系数序列。利用周期卷积性质，可见

$$
w \{ n \} = \sum _ { r = \langle \gamma \rangle } x [ r ] x [ n - r ] = \sum _ { r = - 3 } ^ { 3 } x [ r ] x [ n - r ]\tag{3.

118}
$$

其中，在最后的等式中已将求和区间选为 $- 3 \leqslant r \leqslant 3$ 。除了求和必须限定在一个有限区间内这一点外，对于求卷积的“先乘再加”的方法在这里也是适用的。事实上，若定义另一信号 ${ \hat { x } } [ n ]$ ，它在 $- 3 \leqslant n \leqslant 3$ 内就等于 $x [ n ]$ ，而在这区间以外全是零，就可将式(3.118)转换成一般的卷积，由式(3.118)可得

$$
w [ n ] = \sum _ { r = - 3 } ^ { 3 } { \hat { x } } [ r ] x [ n - r ] = \sum _ { r = - \infty } ^ { + \infty } { \hat { x } } [ r ] x [ n - r ]
$$

也就是说， ${ \pmb w } [ { \pmb n } ]$ 是 ${ \hat { x } } [ n ]$ 和x[n]的非周期卷积。

序列 ${ \pmb x } [ r ]$ ，x[r]和 ${ \pmb x } \left[ { \pmb n } - { \pmb r } \right]$ 分别图示于图3.21(a)至图3.21(c)中，由该图可立即计算出$w [ n ]$ ，这就是 $w \big [ 0 \big ] = 3 , w \big [ - 1 \big ] = w \big [ 1 \big ] = 2 , w \big [ - 2 \big ] = w \big [ 2 \big ] = 1$ ，以及 ${ \pmb w } \left[ \begin{array} { l } { - 3 } \end{array} \right] = { \pmb w } \left[ \ 3 \right] = { \pmb 0 }$ 。因为 ${ \pmb w } [ { \pmb n } ]$ 是周期的，周期为7，所以可以将 ${ \pmb w } [ { \pmb n } ] \bar { \pmb { \ v } } _ { 1 }$ 出，如图3.21(d)所示。

---

## 第 166 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: \left[ \ 3 \right] = { \pmb 0 }$ 。因为 ${ \pmb w } [ { \pmb n } ]$ 是周期的，周期为7，所以可以将 ${ \pmb w } [ { \pmb n } ] \bar { \pmb { \ v } } _ { 1 }$ 出，如图3.21(d)所示。 (a) (b) (c) 图3.21 (a)例3.15 中的方波序列 ${ \pmb x } [ { \pmb r } ]$ ;(b)序列x

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.21 (a)例3.15 中的方波序列 ${ \pmb x } [ { \pmb r } ]$ ;(b)序列x[r]， $- 3 \leqslant r \leqslant 3$ 时 $\hat { \pmb x } [ \pmb r ] = \pmb { x } [ \pmb r ]$ ，对于其余 $r ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( z ) = \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k }\tag{3.120}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{3.121}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 143

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: { \pmb n } ] \bar { \pmb { \ v } } _ { 1 }$ 出，如图3.21(d)所示。 (a) (b) (c) 图3.21 (a)例3.15 中的方波序列 ${ \pmb x } [ { \pmb r } ]$ ;(b)序列x[r]， $- 3 \leqslant r \leqslant 3$ 时 $\hat { \pmb x } [ \pmb r ] = \pmb { x } [ \pmb r ]$ ，对于其余

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.119}
$$

[图像描述] part01_5cff7974bc7c1786e9cd00b1354f7a3f584dd96819cbfeafef0f2c6e9bedd006.jpg

稀疏离散点序列，仅n=-1、0、1处有短竖杆，其余为零点，横轴t。

[图像描述] part01_6a6dec832d6adddf9df5d195b7b9755128893f8334e66c064fd7a73dd9296b2d.jpg

离散序列|x[n]|，n=-7至7分布不规则竖杆，个别标注幅值。

[图像描述] part01_b77fcd2d4ffa7866cbcb2145f1afd0758427ebc171820a6d58a41daed7f51832.jpg

周期冲激串δ(t)，等间隔竖杆标高度1，横轴τ，标-2至3刻度。

[图像描述] part01_c2736695a6bc71aea941449c993e5157fb3b28c72924cd7abc20a454e10fd964.jpg

离散冲激序列，在若干n处有竖杆，标注n-1+kN的周期性。

\hat { x } \lbrack r \rbrack = 0 ;$ (c) 序列x[n−r];(d) 序列w[n]等于x[n]与其本身的周期卷积,也等于x[n]与 $\lceil x \rceil n \rceil$ 的非周期卷积
Context: 3.8 傅里叶级数与线性时不变系统

3.8 傅里叶级数与线性时不变系统

从前面几节已经看出，傅里叶级数表示可以用来构造任何离散时间周期信号，以及在实践中具有重要意义的几乎所有连续时间周期信号。另外，在3.2节中也看到，一个线性时不变系统对一组复指数信号的线性组合的响应具有特别简单的形式。具体而言，在连续时间情况下，若 $x ( t ) = \mathbf { e } ^ { s t }$ 是一个连续时间线性时不变系统的输入，那么其输出就为 $\boldsymbol { y } ( t ) = H ( s ) \mathbf { e } ^ { s t }$ ，其中， $H ( s )$ 由式(3.6)

$$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) \mathrm { e } ^ { - s \tau } \mathrm { d } \tau\tag{3.119}
$$

给出，其中 $h ( \tau )$ 是该线性时不变系统的单位冲激响应。

119}
$$

给出，其中 $h ( \tau )$ 是该线性时不变系统的单位冲激响应。

类似地，若 $\boldsymbol { x } \left[ \boldsymbol { n } \right] = \boldsymbol { z } ^ { n }$ 是一个离散时间线性时不变系统的输入，那么其输出就为 $\gamma [ n ] =$ $H ( z ) z ^ { n } , H ( z )$ 由式(3.10)

$$
H ( z ) = \sum _ { k = - \infty } ^ { + \infty } h [ k ] z ^ { - k }\tag{3.120}
$$

给出，其中 $\displaystyle h [ k ]$ 是该线性时不变系统的单位脉冲响应。

当s或z 是一般复数时， $H ( s )$ 和 $H ( z )$ 就称为该系统的系统函数(system function)。对于连续时间信号与系统而言，本章和下一章都将注意力放在 $\mathcal { R } e \left\{ s \right\} = 0$ 这一特殊情况，这样 $s = \mathrm { j } \omega ,

\mathbf { e } ^ { s t }$ 就具有 $\mathbf { e } ^ { \mathrm { i } \omega t }$ 的形式。这个输入是在频率ω上的一个复指数。具有 $s = \mathrm { j } \omega$ 形式的系统函数[即 $H ( \mathrm { j } \omega )$ 被看成 $\pmb { \omega }$ 的函数]就称为该系统的频率响应(frequency response)，它由下式给出：

$$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{3.121}
$$

类似地，对于离散时间信号与系统而言，本章和第5章都将集中在 $| z | = 1$ 的 z值上，这样

---

## 第 167 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathrm { e } ^ { - t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.123}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } h [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{3.122}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sum _ { k = - 3 } ^ { + 3 } b _ { k } \mathrm { e } ^ { \mathrm { j } k 2 \pi t }\tag{3.126}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c c } { { b _ { 0 } = 1 } } \\ { { b _ { 1 } = \displaystyle \frac { 1 } { 4 } \biggl ( \frac { 1 } { 1 + \mathrm { j } 2 \pi } \biggr ) , \enspace } } & { { b _ { - 1 } = \displaystyle \frac { 1 } { 4 } \biggl ( \frac { 1 } { 1 - \mathrm { j } 2 \pi } \biggr ) } } \\ { { b _ { 2 } = \displaystyle \frac { 1 } { 2 } \biggl ( \frac { 1 } { 1 + \mathrm { j } 4 \pi } \biggr ) , \enspace } } & { { b _ { - 2 } = \displaystyle \frac { 1 } { 2 } \biggl ( \frac { 1 } { 1 - \mathrm { j

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - \tau } \mathrm { e } ^ { - \mathrm { j } \omega \tau } \mathrm { d } \tau \ = \ - \frac { 1 } { 1 + \mathrm { j } \omega } \mathrm { e } ^ { - \tau } \mathrm { e } ^ { - \mathrm { j } \omega \tau } \Bigg \vert _ { 0 } ^ { \infty } = \frac { 1 } { 1 + \mathrm { j } \omega }\tag{3.125}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sum _ { k = - x } ^ { + \infty } a _ { k } H ( \mathrm { j } k \omega _ { 0 } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.124}
$$

$z = { \mathrm { e } } ^ { { \mathrm { i } } \omega } , { \mathrm { } } z ^ { n }$ 就具有 $\mathrm { e } ^ { \mathrm { j } \omega n }$ 的形式。对z局限在 $z = \mathbf { e } ^ { \mathrm { i } \omega }$ 形式的系统函数H(z)称为该系统的频率响应，它由下式给出：

$$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } h [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{3.122}
$$

利用系统的频率响应来表示一个线性时不变系统，对 $\mathbf { e } ^ { \mathrm { i } \omega t }$ (连续时间)或 $\mathbf { e } ^ { \mathrm { j } \omega \pi }$ (离散时间)这种形式的复指数信号的响应是特别简单的；而且，由于线性时不变系统具有叠加性质，因此一个线性时不变系统对复指数信号线性组合的响应也同样简单和容易表示。

到第4章和第5章，读者将会看到如何把这些概念与连续时间和离散时间傅里叶变换结合起来，以分析线性时不变系统对非周期信号的响应。这一章的余下部分，作为首次接触这些重要的概念和结果，将集中在周期信号方面来解释和理解这一概念。

首先考虑连续时间情况。令 ${ \boldsymbol { x } } ( t )$ 为一个周期信号，其傅里叶级数表示为

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.123}
$$

假定将该信号加入单位冲激响应为 $h ( t )$ 的线性时不变系统作为它的输入，因为在式(3.123)中每一个复指数信号都是该系统的特征函数，在式(3.

123)中每一个复指数信号都是该系统的特征函数，在式(3.13)中以 $\mathbf { \sigma } _ { S _ { k } } = \mathrm { j } k \omega _ { 0 }$ 代入，那么其输出就是

$$
y ( t ) = \sum _ { k = - x } ^ { + \infty } a _ { k } H ( \mathrm { j } k \omega _ { 0 } ) \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{3.124}
$$

于是 $y ( t )$ 也是周期的，且与 ${ \boldsymbol { x } } ( t )$ 有相同的基波频率。而且，若 $\left\{ a _ { k } \right\}$ 是输入 $x ( t )$ 的一组傅里叶级数系数，那么 $\{ a _ { k } H ( \mathrm { j } k \omega _ { 0 } )$ 就是输出 $y ( t )$ 的一组傅里叶级数系数；这就是说，线性时不变系统的作用就是通过乘以相应频率点上的频率响应值来逐个改变输入信号的每一个傅里叶系数。

例3.

例3.16 假设例3.2 中讨论的周期信号 ${ \pmb x } ( t )$ 是某个线性时不变系统的输入信号，该系统的单位冲激响应是

$$
h ( t ) = \mathrm { e } ^ { - t } u ( t )
$$

为了计算输出 $\boldsymbol { y } ( t )$ 的傅里叶级数系数，就是首先求频率响应

$$
H ( \mathrm { j } \omega ) = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - \tau } \mathrm { e } ^ { - \mathrm { j } \omega \tau } \mathrm { d } \tau \ = \ - \frac { 1 } { 1 + \mathrm { j } \omega } \mathrm { e } ^ { - \tau } \mathrm { e } ^ { - \mathrm { j } \omega \tau } \Bigg \vert _ { 0 } ^ { \infty } = \frac { 1 } { 1 + \mathrm { j } \omega }\tag{3.125}
$$

利用式(3.124)和式(3.

125}
$$

利用式(3.124)和式(3.125)，考虑到本例中 $\omega _ { 0 } = 2 \pi$ ，因此可得

$$
y ( t ) = \sum _ { k = - 3 } ^ { + 3 } b _ { k } \mathrm { e } ^ { \mathrm { j } k 2 \pi t }\tag{3.126}
$$

由于 $\begin{array} { r } { \boldsymbol { b } _ { k } = \boldsymbol { a } _ { k } H ( \mathrm { j } k 2 \pi ) } \end{array}$ ，所以

$$
\begin{array} { c c } { { b _ { 0 } = 1 } } \\
 { { b _ { 1 } = \displaystyle \frac { 1 } { 4 } \biggl ( \frac { 1 } { 1 + \mathrm { j } 2 \pi } \biggr ) ,

\enspace } } & { { b _ { - 1 } = \displaystyle \frac { 1 } { 4 } \biggl ( \frac { 1 } { 1 - \mathrm { j } 2 \pi } \biggr ) } } \\
 { { b _ { 2 } = \displaystyle \frac { 1 } { 2 } \biggl ( \frac { 1 } { 1 + \mathrm { j } 4 \pi } \biggr ) , \enspace } } & { { b _ { - 2 } = \displaystyle \frac { 1 } { 2 } \biggl ( \frac { 1 } { 1 - \mathrm { j } 4 \pi } \biggr ) } } \\
 { { b _ { 3 } = \displaystyle \frac { 1 } { 3 } \biggl ( \frac { 1 } { 1 + \mathrm { j } 6 \pi } \biggr ) , \enspace } } & { { b _ { - 3 } = \displaystyle \frac { 1 } { 3 } \biggl ( \frac { 1 } { 1 - \mathrm { j } 6 \pi } \biggr ) } } \end{array}\tag{3.

127}
$$

应该注意， $\boldsymbol { y } ( t )$ 一定是实值信号，因为 $y ( t )$ 是 ${ \boldsymbol { x } } ( t )$ 和 $h ( t )$ 的卷积，而这两个都是实信号。检查一下式(3.127)，并注意到 $b _ { k } ^ { * } \ = b _ { - k }$ 就能证明这一点。因此， $\boldsymbol { y } \left( \boldsymbol { t } \right)$ 也能够表示成式(3.31)和式(3.32)两种形式，即

---

## 第 168 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } } } = r \mathrm { e } ^ { \mathrm { j } \theta }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = \sum _ { n = 0 } ^ { \infty } \alpha ^ { n } { \mathrm { e } } ^ { - { \mathrm { j } } \omega n } = \sum _ { n = 0 } ^ { \infty } \left( \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } \right) ^ { n }\tag{3.133}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\therefore b _ { k } = D _ { k } \mathrm { e } ^ { \mathrm { j } \theta _ { k } } = E _ { k } + \mathrm { j } F _ { k } , \quad k = 1 , 2 , 3\tag{3.130}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = \langle N \rangle } a _ { k } H ( \mathrm { e } ^ { \mathrm { j } 2 \pi k / N } ) \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.131}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 2 } } \mathrm { e } ^ { \mathsf { j } ( 2 \pi / N ) n } + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathsf { j } ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = 1 + 2 \sum _ { k = 1 } ^ { 3 } D _ { k } \cos { ( 2 \pi k t + \theta _ { k } ) }\tag{3.128}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{3.134}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle y [ n ] = \frac { 1 } { 2 } H \Big ( \mathrm { e } ^ { \mathrm { j } 2 \pi / N } \Big ) \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + \frac { 1 } { 2 } H \Big ( \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } \Big ) \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } } } \\ { { \displaystyle \qquad = \frac { 1 } { 2 } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } } \right) \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = 1 + 2 \sum _ { k = 1 } ^ { 3 } [ E _ { k } \cos 2 \pi k t - F _ { k } \sin 2 \pi k t ]\tag{3.129}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \cos \left( { \frac { 2 \pi n } { N } } \right)\tag{3.132}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l l } { { { \cal D } _ { 1 } = \displaystyle \left| b _ { 1 } \right| = \displaystyle \frac { 1 } { 4 \sqrt { 1 + 4 \pi ^ { 2 } } } , ~ } } & { { ~ \theta _ { 1 } = \displaystyle \# b _ { 1 } = - \arctan { ( 2 \pi ) } } } \\ { { { } } } & { { { } } } \\ { { { \cal E } _ { 1 } = \displaystyle \mathcal { R } e \{ b _ { 1 } \} = \displaystyle \frac { 1 } { 4 ( 1 + 4 \pi ^ { 2 } ) } , ~ } } & { { ~ F _ { 1 } = \displaystyle \mathit { I m } \{ b _ { 1 } \} = - \displaystyle \frac {

$$
y ( t ) = 1 + 2 \sum _ { k = 1 } ^ { 3 } D _ { k } \cos { ( 2 \pi k t + \theta _ { k } ) }\tag{3.128}
$$

或者

$$
y ( t ) = 1 + 2 \sum _ { k = 1 } ^ { 3 } [ E _ { k } \cos 2 \pi k t - F _ { k } \sin 2 \pi k t ]\tag{3.129}
$$

其中，

$$
\therefore b _ { k } = D _ { k } \mathrm { e } ^ { \mathrm { j } \theta _ { k } } = E _ { k } + \mathrm { j } F _ { k } , \quad k = 1 , 2 , 3\tag{3.130}
$$

这些系数都能直接由式(3.127)求出，例如：

$$
\begin{array} { l l } { { { \cal D } _ { 1 } = \displaystyle \left| b _ { 1 } \right| = \displaystyle \frac { 1 } { 4 \sqrt { 1 + 4 \pi ^ { 2 } } } ,

~ } } & { { ~ \theta _ { 1 } = \displaystyle \# b _ { 1 } = - \arctan { ( 2 \pi ) } } } \\
 { { { } } } & { { { } } } \\
 { { { \cal E } _ { 1 } = \displaystyle \mathcal { R } e \{ b _ { 1 } \} = \displaystyle \frac { 1 } { 4 ( 1 + 4 \pi ^ { 2 } ) } , ~ } } & { { ~ F _ { 1 } = \displaystyle \mathit { I m } \{ b _ { 1 } \} = - \displaystyle \frac { \pi } { 2 ( 1 + 4 \pi ^ { 2 } ) } } } \end{array}
$$

在离散时间情况下，一个线性时不变系统的输出与输入傅里叶级数系数之间的关系完全是与式(3.123)和式(3.124)相并列的。

123)和式(3.124)相并列的。具体而言，令 ${ \pmb x } [ { \pmb n } ]$ 为一个周期信号，其傅里叶级数表示为

$$
x [ n ] = \sum _ { k = \langle N \rangle } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }
$$

若将该信号加入单位脉冲响应为 $\boldsymbol { h } \left[ \boldsymbol { n } \right]$ 的线性时不变系统作为它的输入，那么按式(3.16)，以$z _ { k } = \mathbf { e } ^ { \mathbf { j } k ( 2 \pi / N ) }$ 代入，输出就是

$$
y [ n ] = \sum _ { k = \langle N \rangle } a _ { k } H ( \mathrm { e } ^ { \mathrm { j } 2 \pi k / N } ) \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }\tag{3.

131}
$$

于是 $\gamma [ n ]$ 也是周期的，且与 ${ \pmb x } [ { \pmb n } ]$ 有相同的周期， $\gamma [ n ]$ 的第k个傅里叶系数就是输入的第k个傅里叶系数与该系统在对应频率点上的频率响应值 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } 2 \mathrm { { m } } t / N } )$ 的乘积。

例3.17 考虑一个线性时不变系统，其单位脉冲响应 $h [ n ] = \alpha ^ { n } u [ n ]$ $1 < \alpha < 1$ ，输入为

$$
x [ n ] = \cos \left( { \frac { 2 \pi n } { N } } \right)\tag{3.132}
$$

和例3.

132}
$$

和例3.10相同， $x [ n ]$ 能写成傅里叶级数形式

$$
x [ n ] = { \frac { 1 } { 2 } } \mathrm { e } ^ { \mathsf { j } ( 2 \pi / N ) n } + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathsf { j } ( 2 \pi / N ) n }
$$

同时，由式(3.122)

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = \sum _ { n = 0 } ^ { \infty } \alpha ^ { n } { \mathrm { e } } ^ { - { \mathrm { j } } \omega n } = \sum _ { n = 0 } ^ { \infty } \left( \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } \right) ^ { n }\tag{3.133}
$$

利用习题1.54 的结果，该几何级数收敛为

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{3.

134}
$$

利用式(3.131)，得到输出的傅里叶级数为

$$
\begin{array} { l } { { \displaystyle y [ n ] = \frac { 1 } { 2 } H \Big ( \mathrm { e } ^ { \mathrm { j } 2 \pi / N } \Big ) \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + \frac { 1 } { 2 } H \Big ( \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } \Big ) \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } } } \\
 { { \displaystyle \qquad = \frac { 1 } { 2 } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } } \right) \mathrm { e } ^ { \mathrm { j } ( 2 \pi / N ) n } + \frac { 1 } { 2 } \left( \frac { 1 } { 1 - \alpha \mathrm { e } ^ { \mathrm { j } 2 \pi / N } } \right) \mathrm { e } ^ { - \mathrm { j } ( 2 \pi / N ) n } } } \end{array}\tag{3.

135}
$$

若写成下式：

$$
{ \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / N } } } = r \mathrm { e } ^ { \mathrm { j } \theta }
$$

那么式(3.135)就化简为

---

## 第 169 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = r \cos \left( \frac { 2 \pi } { N } n + \theta \right)\tag{3.136}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / 4 } } = \frac { 1 } { 1 + \alpha \mathrm { j } } = \frac { 1 } { \sqrt { 1 + \alpha ^ { 2 } } } \mathrm { e } ^ { \mathrm { j } ( - \arctan ( \alpha ) ) } 
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { \sqrt { 1 + \alpha ^ { 2 } } } } \cos \left( { \frac { \pi n } { 2 } } - \arctan ( \alpha ) \right)
$$

$$
y [ n ] = r \cos \left( \frac { 2 \pi } { N } n + \theta \right)\tag{3.136}
$$

例如，若 $N = 4$ ，则

$$
\frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } 2 \pi / 4 } } = \frac { 1 } { 1 + \alpha \mathrm { j } } = \frac { 1 } { \sqrt { 1 + \alpha ^ { 2 } } } \mathrm { e } ^ { \mathrm { j } ( - \arctan ( \alpha ) ) } 
$$

因此

$$
y [ n ] = { \frac { 1 } { \sqrt { 1 + \alpha ^ { 2 } } } } \cos \left( { \frac { \pi n } { 2 } } - \arctan ( \alpha ) \right)
$$

应该注意，对于诸如式(3.124)和式(3.131)这样的表示式，若使其有意义，式(3.121)和式(3.122)中的频率响应 $H ( \mathrm { j } \omega )$ 和 $H ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 就必须是有明确定义，而且是有限的。

在第4章和第5章中将会看到，如果考虑中的线性时不变系统是稳定的，就属于这种情况。例如，在例3.16中的线性时不变系统，它的冲激响应 $h ( t ) = \mathbf { e } ^ { - t } u ( t )$ 是稳定的，该系统就有一个明确定义的频率响应如式(3.125)所给出。另一方面，冲激响应为 $h ( t ) = \mathbf { e } ^ { - t } u ( t )$ 的线性时不变系统是不稳定的;这一点由式(3.121)的积分， $H ( \mathrm { j } \omega )$ 对任何ω值都发散而极易得到证实。类似地，例3.17中的线性时不变系统，其单位脉冲响 $\vec { \mathcal { W } } h \big [ n \big ] = \alpha ^ { n } u \big [ n \big ]$ ，对于 $\vert \alpha \vert < 1$ 就是稳定的，而且有一个如式(3.

134)所给出的频率响应；然而，若 $| \alpha | > 1$ ，该系统就是不稳定的，式(3.133)的求和将不收敛。

3.9 滤波

在各种不同的应用中，改变一个信号中各频率分量的相对大小，或者全部消除某些频率分量之类的要求，常常是颇受关注的，这样一种过程称为滤波(filter)。用于改变频谱形状的线性时不变系统往往称为频率成形滤波器(frequency-shapingfilter)。专门设计成基本上无失真地通过某些频率，而显著地衰减掉或消除掉另一些频率的系统称为频率选择性滤波器(frequency-selectivefilter)。正如式(3.124)和式(3.131)已指出的，一个线性时不变系统输出的傅单叶级数系数就是输入的这些系数乘以该系统的频率响应。

131)已指出的，一个线性时不变系统输出的傅单叶级数系数就是输入的这些系数乘以该系统的频率响应。因此，滤波就能够通过恰当地选取系统的频率响应，利用线性时不变系统很方便地予以实现；并且频域的方法为检验这一重要的应用领域提供了理想的工具。这一节和下面两节将首先通过几个例子来看看滤波方面的问题。

3.9.1 频率成形滤波器

经常应用频率成形滤波器的场合是在音响系统中。例如，在这类系统中一般都包含有线性时不变滤波器，以让听众可以改变声音中高低频分量的相对大小。这些滤波器就相应于线性时不变系统，而它们的频率响应能够通过操纵音调控制来改变。

这些滤波器就相应于线性时不变系统，而它们的频率响应能够通过操纵音调控制来改变。同时，在高保真度的音响系统中为了补偿扬声器的频率响应特性，往往在前置放大器中还包括一个所谓的均衡滤波器。这些级联的滤波器合在一起称为音响系统的均衡或均衡器电路。图3.22示出一个用于一组特殊音频扬声器系统的三级均衡器电路。图中每一级频率响应的模都是以“对数-对数”坐标作图的，即模取$2 0 \log _ { 1 0 } | H ( \mathrm { j } \omega )$ 1，单位为分贝(dB)。频率轴以对数尺度标出，单位是赫兹 $\mathbf { H } \mathbf { z } ( \omega / 2 \pi )$ 。6.2.3节将会更详细地讨论到，频率响应的模用这种对数展示的形式很普遍，而且很有用。

图3.

3节将会更详细地讨论到，频率响应的模用这种对数展示的形式很普遍，而且很有用。

图3.22的三部分合在一起形成的均衡电路，其设计目的是为了补偿扬声器和听音室的频率响应，并允许听音者能够控制整个频率响应。特别是由于这三个系统是级联的，而每一个系统都将一个复指数的输入 $K \mathrm { e } ^ { \mathrm { j } \omega t }$ 乘以在那个频率上的该系统的频率响应，所以这三个系统级联后的总频率响应就是这三个频率响应的乘积。示于图3.22(a)和图3.22(b)的前两个滤波器共同组成系统的控制级，因为这两个滤波器的频率特性可以由听者来调节；而示于图3.22(c)的第三个滤波器是均衡级，它有如图所示的固定频率响应。图3.

22(c)的第三个滤波器是均衡级，它有如图所示的固定频率响应。图3.22(a)的滤波器是一个低频滤波器，它由一个双位开关来控制，可以给出图中指出的两种频率响应中的一种。在控制级中的第二个滤波器有两个连续可调的滑动开关，用以在图3.22(b)所指出的范围内改变频率响应。

---

## 第 170 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: $ 乘以在那个频率上的该系统的频率响应，所以这三个系统级联后的总频率响应就是这三个频率响应的乘积。示于图3.22(a)和图3.22(b)的前两个滤波器共同组成系统的控制级，因为这两个滤波器的频率特性可以由听者来调节；而示于图3.22(c)的第三个滤波器是均衡级，它有如图所示的固定频率响应。图3.22(a)的滤波器是一个低频滤波器，它由一个双位开关来控制，可以给出图中指出的两种频率响应中的一种。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 频率特性可以由听者来调节；而示于图3.22(c)的第三个滤波器是均衡级，它有如图所示的固定频率响应。图3.22(a)的滤波器是一个低频滤波器，它由一个双位开关来控制，可以给出图中指出的两种频率响应中的一种。在控制级中的第二个滤波器有两个连续可调的滑动开关，用以在图3.22(b)所指出的范围内改变频率响应。 (a) (b) (c) 图3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c) 图3.22 用于一组特殊音频扬声器系统中的均衡器电路频率响应的模特性，图中示出为$2 0 \log _ { 1 0 } \mid H ( \mathrm { ~ j } \omega )$ 1，单位dB。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { { \cal H } ( \mathrm { j } \omega ) = \mathrm { j } \omega } \end{array}\tag{3.137}
$$

[图像描述] part01_31254b5e1a9e3671265fdbc530c6051361abb6ae822f1ae4c794ee14f27a08c4.jpg

幅频特性曲线，纵轴x(jΩ)分贝、横轴对数频率，标注开关位置1、开关位置2两条曲线。

[图像描述] part01_5e678ab99d2e2a8ad6d81e2d17606c180d439443492328656450ef812977c62b.jpg

滤波器幅频曲线（对数频率横轴），标注上限与下限两条起伏曲线，纵轴分贝刻度。

[图像描述] part01_d5352efbb7b10bb09639cd6506b1007c51123de2baa7005c01162b41dd23a50a.jpg

幅频曲线（对数频率横轴20Hz至20），纵轴分贝，呈起伏谷形。

(a）用双位开关控制的低频滤波器；(b）连续可调成形滤波器频率响应的上、下限特性范围；(c)均衡器级的固定频率响应
Context: 常见的还有另一类频率成形滤波器，其输出为输入的导数，即 $\boldsymbol { y } ( t ) = \mathrm { d } \boldsymbol { x } ( t ) /

22(b)所指出的范围内改变频率响应。 (a) (b) (c) 图3.22 用于一组特殊音频扬声器系统中的均衡器电路频率响应的模特性，图中示出为$2 0 \log _ { 1 0 } \mid H ( \mathrm { ~ j } \omega )$ 1，单位dB。(a）用双位开关控制的低频滤波器；(b）连续可调成形滤波器频率响应的上、下限特性范围；(

$\boldsymbol { y } ( t ) = \mathrm { d } \boldsymbol { x } ( t ) / \mathrm { d } t ,

在控制级中的第二个滤波器有两个连续可调的滑动开关，用以在图3.22(b)所指出的范围内改变频率响应。 (a) (b) (c) 图3.22 用于一组特殊音频扬声器系统中的均衡器电路频率响应的模特性，图中示出为$2 0 \log _

{ x } ( t ) / \mathrm { d } t ,$ 在 ${ \pmb x } ( t )$ 为$x ( t ) = \mathbf { e } ^ { \mathrm { j } \omega t }$ 的情况下， $y ( t )$ 也一定为 $\gamma ( \mathbf { \boldsymbol { \mathbf { \mathit { t } } } } ) = \mathrm { j } \omega \mathrm { e } ^ { \mathrm { j } \omega t }$ ，由此其频率响应就为

常见的还有另一类频率成形滤波器，其输出为输入的导数，即 $\boldsymbol { y } ( t ) = \mathrm { d } \boldsymbol { x } ( t ) / \mathrm { d } t ,$ 在 ${ \pmb x } ( t )$ 为$x ( t ) = \mathbf { e } ^ { \mathrm { j } \omega t }$ 的情况下， $y ( t )$ 也一定为 $\gamma ( \mathbf { \boldsymbol { \mathbf { \mathit { t } } } } ) = \mathrm { j } \omega \mathrm { e } ^ { \mathrm { j } \omega t }$ ，由此其频率响应就为

$$
\begin{array} { r } { { \cal H } ( \mathrm { j } \omega ) = \mathrm { j } \omega } \end{array}\tag{3.137}
$$

一个微分滤波器的频率响应如图3.23所示。因为 $H ( \mathrm { j } \omega )$ 一般为复数(在该例子中尤为如此)，所以在图上展示 $H ( \mathrm { j } \omega )$ 时，就把 $| H ( \mathrm { j } \omega )$ 1和文 $H ( \mathrm { j } \omega )$ 的图分别画出来。

这个频率响应的形状就意味着：对复指数输入 $\mathbf { e } ^ { \mathrm { i } \omega t }$ 来说，较大的ω值将有较大的放大;其结果就是微分滤波器在增强信号中的快速变化部分时或在信号快速变换中是有用的。

---

## 第 171 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.24 微分滤波器在一幅图像上的效果。(a)两幅原始图像；(b)用微分滤波器处理该原始图像的结果
Context: 第3章 周期信号的傅里叶级数表示

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 微分滤波器经常应用的一种目的是在图像处理中用于边缘的增晰。一幅黑白图像可以认为是一个二维的“连续时间”信号 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ ，这里 $t _ { 1 }$ 和 $t _ { 2 }$ 分别是水平与垂直坐标，而 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ 是图像的亮度。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.23 具有输出是输入的导数的特性的滤波器的频率响应特性
Context: 信号与系统(第二版) 微分滤波器经常应用的一种目的是在图像处理中用于边缘的增晰。一幅黑白图像可以认为是一个二维的“连续时间”信号 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ ，这里 $t _ { 1 }$ 和 $t _ { 2 }$ 分别是水平与垂直坐标，而 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ 是图像的亮度。

[图像描述] part01_a6b8b868a4e9cb5d0b71d8249295b54e878fc1b5faf53005702cbe86f833efbe.jpg

灰度照片，为瀑布水流景观的黑白图像，作为图像素材示例。

\ t _ { 2 } \right)$ 是图像的亮度。如果图像在水平和垂直方向上周期性重复，就能用由复指数 $\mathbf { e } ^ { \mathrm { j } \omega _ { 1 } t _ { 1 } }$ 与 eω乘积的和所构成的二维傅里叶级数来表示它(见习题3.70)， $\mathrm { e } ^ { \mathrm { j } \omega _ { \ast } t }$ 与e表示在两个坐标方向的每一方向上以可能不同的频率振荡，在某一特定方向上亮度的慢变化用该方向较低的谐波分量来表示。例如，考虑在一幅图像沿垂直方向亮度急剧变化的某一边缘。

\ t _ { 2 } \right)$ 是图像的亮度。如果图像在水平和垂直方向上周期性重复，就能用由复指数 $\mathbf { e } ^ { \mathrm { j } \omega _ { 1 } t _ { 1 } }$ 与 eω乘积的和所构成的二维傅里叶级数来表示它(见习题3.70)， $\mathrm { e } ^ { \mathrm { j } \omega _ { \ast } t }$ 与e表示在两个坐标方向的每一方向上以可能不同的频率振荡，在某一特定方向上亮度的慢变化用该方向较低的谐波分量来表示。例如，考虑在一幅图像沿垂直方向亮度急剧变化的某一边缘。

例如，考虑在一幅图像沿垂直方向亮度急剧变化的某一边缘。因为沿着这条边缘亮度是不变或变化很缓慢的，在垂直方向这条边缘的频率分量就集中在低频域；相反，因为

例如，考虑在一幅图像沿垂直方向亮度急剧变化的某一边缘。因为沿着这条边缘亮度是不变或变化很缓慢的，在垂直方向这条边缘的频率分量就集

图3.23 具有输出是输入的导数的特性的滤波器的频率响应特性

微分滤波器经常应用的一种目的是在图像处理中用于边缘的增晰。一幅黑白图像可以认为是一个二维的“连续时间”信号 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ ，这里 $t _ { 1 }$ 和 $t _ { 2 }$ 分别是水平与垂直坐标，而 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ 是图像的亮度。如果图像在水平和垂直方向上周期性重复，就能用由复指数 $\mathbf { e } ^ { \mathrm { j } \omega _ { 1 } t _ { 1 } }$ 与 eω乘积的和所构成的二维傅里叶级数来表示它(见习题3.

70)， $\mathrm { e } ^ { \mathrm { j } \omega _ { \ast } t }$ 与e表示在两个坐标方向的每一方向上以可能不同的频率振荡，在某一特定方向上亮度的慢变化用该方向较低的谐波分量来表示。例如，考虑在一幅图像沿垂直方向亮度急剧变化的某一边缘。因为沿着这条边缘亮度是不变或变化很缓慢的，在垂直方向这条边缘的频率分量就集中在低频域；相反，因为跨过这条边缘在亮度上有一个陡峭的变化，在水平方向这条边缘的频率分量就集中在较高的频域。图3.24说明了一个二维等效微分器在图像上的效果①。图3.24(a)是两幅原始图像，而图3.

图3.24说明了一个二维等效微分器在图像上的效果①。图3.24(a)是两幅原始图像，而图3.24(b)则是用该滤波器处理的结果，因为在图像边缘处的导数比亮度随距离缓慢变化区域的导数要大，所以该滤波器的效果就使得边缘增晰。



图3.24 微分滤波器在一幅图像上的效果。(a)两幅原始图像；(b)用微分滤波器处理该原始图像的结果

① 图3.24(b)中的每一幅图像是图3.24(a)中对应图像的二维梯度的模，这里f(x，γ)的梯度定义为∂x ∂y

---

## 第 172 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { 2 } } ( x [ n ] + x [ n - 1 ] )\tag{3.138}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 } [ 1 + \mathrm { e } ^ { - \mathrm { j } \omega } ] = \mathrm { e } ^ { - \mathrm { j } \omega / 2 } \cos ( \omega / 2 )\tag{3.139}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = H ( \mathrm { e } ^ { \mathrm { j } \cdot 0 } ) K \mathrm { e } ^ { \mathrm { j } \omega 0 \cdot n } = K = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = H ( \mathrm { e } ^ { \mathrm { j } \pi } ) K \mathrm { e } ^ { \mathrm { j } \pi \cdot n } = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图3.25 离散时间线性时不变系统 $y { \big [ } n { \big ] } = { \frac { 1 } { 2 } } { \big ( } x { \big [ } n { \big ] } + x { \big [ } n - 1 { \big ] } { \big ) }$ 的频率响应的(a)模和(b)相位
Context: 150

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，这个系统就将一个信号的长期不变值从它的高频起伏中区分开来。这就代表了频率选择性滤波的第一个例子，在下面的小节中还将更详细地关注这一问题。

[图像描述] part01_cdfdb1489f707ffea9f456419c94020b52b292041f6eb878e2d6ab35dc66b8aa.jpg

幅频响应|H(e^jω)|，ω从-π到π呈半圆拱形、0处峰值1。

离散时间线性时不变系统也能找到一些很广泛的应用领域。其中很多都涉及通过通用或专用数字处理器实现的离散时间系统的应用，以处理连续时间信号(在第7章将较深入地讨论这一论题)。另外，包括人口统计学中的数据和股票市场平均值之类的经济数据序列在内的时间序列信息的分析，一般都涉及离散时间滤波器的应用。往往长期变化(相应于低频)与短期变化(相应于高频)相比具有不同的意义，分别分析这些分量是很有用的。将这些分量重新给予相对的加权，一般是用离散时间滤波器来完成的。

作为简单离散时间滤波器的一个例子，现考虑一个线性时不变系统，它在输入值上连续取两点的平均：

$$
y [ n ] = { \frac { 1 } { 2 } } ( x [ n ] + x [ n - 1 ] )\tag{3.

138}
$$

在这一情况下， $h \left[ n \right] = \frac { 1 } { 2 } \big ( \delta \big [ n \big ] + \delta \big [ n - 1 \big ] \big )$ ，由式(3.122)可知该系统的频率响应是

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 } [ 1 + \mathrm { e } ^ { - \mathrm { j } \omega } ] = \mathrm { e } ^ { - \mathrm { j } \omega / 2 } \cos ( \omega / 2 )\tag{3.139}
$$

$H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模示于图3.25(a)， $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 示于图3.25(b)。1.3.3节已讨论过，离散时间复指数的低频域发生在 $\omega = 0 , \pm 2 \pi , \pm 4 \pi , \cdots$ 附近，而高频域在 $\omega = \pm \pi , \pm 3 \pi , \cdots$ 附近。

\pm 4 \pi , \cdots$ 附近，而高频域在 $\omega = \pm \pi , \pm 3 \pi , \cdots$ 附近。由于 $\mathbf { e } ^ { \mathrm { j } ( \omega + 2 \pi ) n } = \mathrm { e } ^ { \mathrm { j } \omega n }$ 所以在离散时间情况下仅仅需要考虑ω的某一2π区间，以覆盖整个不同的离散时间频率范围。结果是，任何离散时间频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 一定是周期的，周期为 $2 \pi _ { \circ }$ 其实这一结果也能直接从式(3.122)推导出来。

对于由式(3.138)和式(3.139)定义的这个特殊滤波器，由图3.

122)推导出来。

对于由式(3.138)和式(3.139)定义的这个特殊滤波器，由图3.25(a)可见， $\mid H ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 1在 ${ \boldsymbol { \omega } } = \mathbf { 0 }$ 附近是比较大的，随着ω朝π方向增加而减小，这就表明了在高频域比在低频域有较多的衰减。

例如，若该系统的输入是常数，也就是具有零频率的复指数 $x [ n ] = K \mathrm { e } ^ { \mathrm { i } 0 \cdot n } = K$ ，那么输出就一定是

$$
y [ n ] = H ( \mathrm { e } ^ { \mathrm { j } \cdot 0 } ) K \mathrm { e } ^ { \mathrm { j } \omega 0 \cdot n } = K = x [ n ]
$$

另一方面，若输入是高频信号 $x [ n ] = K \mathrm { e } ^ { \mathrm { i } \pi n } = K ( { \it \Delta \phi } - 1 ) ^ { n }$ ，那么输出将是

$$
y [ n ] = H ( \mathrm { e } ^ { \mathrm { j } \pi } ) K \mathrm { e } ^ { \mathrm { j } \pi \cdot n } = 0
$$

因此，这个系统就将一个信号的长期不变值从它的高频起伏中区分开来。这就代表了频率选择性滤波的第一个例子，在下面的小节中还将更详细地关注这一问题。

这就代表了频率选择性滤波的第一个例子，在下面的小节中还将更详细地关注这一问题。



(b)
图3.25 离散时间线性时不变系统 $y { \big [ } n { \big ] } = { \frac { 1 } { 2 } } { \big ( } x { \big [ } n { \big ] } + x { \big [ } n - 1 { \big ] } { \big ) }$ 的频率响应的(a)模和(b)相位

---

## 第 173 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } | \omega | \leqslant \omega _ { c } } \\
 { 0 , } & { \mathrm { ~ } | \omega | > \omega _ { c } } \end{array} \right.\tag{3.140}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.26 理想低通滤波器的频率响应
Context: 图3.27(a)是一个截止频率为 $\omega _ { c }$ 的理想连 续时间高通滤波器的频率响应，而图3.27(b)则是一个下截止频率为 $\omega _ { c 1 }$ ，上截止频率为 $\omega _ { c 2 }$ 的理想连续时间带通滤波器的频率响应。可以注意到，每一种滤波器的特性对于 $\scriptstyle { \omega = 0 }$ 都是对称的，因此看起来对高通和带通滤波器好像有两个通带！

这其实是由于我们采用了复指数信号 $\mathbf { e } ^ { \mathrm { j } \omega t }$ ，而不是采用正弦信号 sin ωt 和 cos ωt 的结果。因为 $\mathrm { e } ^ { \mathrm { j } \omega t } = \cos \omega t + \mathrm { j } \sin \omega t$ 和 $\mathrm { ~ e ~ } ^ { - \mathrm { j } \omega t } = \cos \omega t - \mathrm { j } \sin \omega t$ ，

3.9.2 频率选择性滤波器

频率选择性滤波器是一类专门用于完全地或近似地选取某些频带范围内的信号和除掉其他频带范围内信号的滤波器。频率选择性滤波器的应用极为广泛。例如，在一个音频录制系统中，如果噪声比录制的音乐或声音的频率更高，就可以通过频率选择性滤波器将噪声滤除掉。频率选择性滤波器的另一类重要应用是在通信系统中。正如第8章要详细讨论的，幅度调制(AM)系统的基础就是利用许多频率选择性滤波器，把来自不同信源的各种待发送的信号，安排在彼此分开的频带内，然后组合起来一起发送；而在接收端，还是利用这类滤波器从这单一信道内提取出各路信号。用于划分信道的频率选择性滤波器和用于调节音质的频率成形滤波器(如图3.

用于划分信道的频率选择性滤波器和用于调节音质的频率成形滤波器(如图3.22所示的均衡器），是构成所有家用收音机和电视接收机的一个主要部分。

频率选择性不只是在应用中受到关注，由于它的普遍意义，已经产生了一组被广泛接受的术语，用来描述频率选择性滤波器的特性。特别是，尽管应用的不同，一个频率选择性滤波器通过的频率特性有很大的变化，但是几种基本类型的滤波器还是被广泛采用，并且已被赋予了一些名称来标明它们的功能。例如，一个低通滤波器(lowpassfilter)就是通过低频(即在 $\omega = 0$ 附近的频率)，而衰减或阻止较高频率的滤波器。

一个高通滤波器(highpassfilter)就是通过高频而衰减或阻止较低频率的滤波器；带通滤波器(bandpass filter)就是通过某一频带范围，而衰减掉既高于又低于所要通过的这段频带的滤波器。在每一种情况下，截止频率(cutofffrequency)都是用来定义那些边界频率的，以标明要通过的频率与要阻止的频率之间的边界，也就是在通带(passband)和阻带(stopband)内频率的边界。

在定义和评价一个频率选择性滤波器的性能时会出现很多问题。在通带内这个滤波器在所通过的频率上效果究竟怎么样？在阻带内这个滤波器在衰减的频率上又衰减到什么程度？在靠近截止频率附近过渡带(也就是由通带内接近无失真到阻带内大的衰减这一过渡区)有多陡峭？

其中的每一个问题都涉及到一个真实的频率选择性滤波器的特性与一个理想滤波器特性之间的比较。一个理想频率选择性滤波器(ideal frequency-selective filter)是这样一种滤波器，它无失真地通过一组频率上的复指数信号，并全部阻止掉所有其他频率的信号。例如，一个截止频率为 $\omega _ { c }$ 的连续时间理想低通滤波器(ideal lowpass filter)就是一个线性时不变系统，它通过ω位于 $- \omega _ { c } \leqslant$

$\omega \leqslant \omega _ { c }$ 内的复指数信号 $\mathbf { e } ^ { \mathrm { j } \omega t }$ ，而阻止掉所有其他频率的信号。这就是说，一个连续时间理想低通滤波器的频率响应是

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } | \omega | \leqslant \omega _ { c } } \\
 { 0 ,

} & { \mathrm { ~ } | \omega | \leqslant \omega _ { c } } \\
 { 0 , } & { \mathrm { ~ } | \omega | > \omega _ { c } } \end{array} \right.\tag{3.140}
$$

如图3.26所示。

图3.27(a)是一个截止频率为 $\omega _ { c }$ 的理想连

图3.26 理想低通滤波器的频率响应

续时间高通滤波器的频率响应，而图3.27(b)则是一个下截止频率为 $\omega _ { c 1 }$ ，上截止频率为 $\omega _ { c 2 }$ 的理想连续时间带通滤波器的频率响应。可以注意到，每一种滤波器的特性对于 $\scriptstyle { \omega = 0 }$ 都是对称的，因此看起来对高通和带通滤波器好像有两个通带！这其实是由于我们采用了复指数信号 $\mathbf { e } ^ { \mathrm { j } \omega t }$ ，而不是采用正弦信号 sin ωt 和 cos ωt 的结果。

因为 $\mathrm { e } ^ { \mathrm { j } \omega t } = \cos \omega t + \mathrm { j } \sin \omega t$ 和 $\mathrm { ~ e ~ } ^ { - \mathrm { j } \omega t } = \cos \omega t - \mathrm { j } \sin \omega t$ ，两个这样的复指数就组成了在同一频率 $\pmb { \omega }$ 的正弦信号。为此，通常在定义理想滤波器时都用图3.26和图3.27所示的对称频率响应特性。

完全以相似的方式，可以定义出相应的一组离散时间理想频率选择性滤波器，其频率响应如图3.28所示。图3.28(a)是一个理想离散时间低通滤波器，图3.28(b)是一个理想高通滤波器，而图3.28(c)则是一个理想带通滤波器。

28(b)是一个理想高通滤波器，而图3.28(c)则是一个理想带通滤波器。应该注意到，正如前面所讨论过的，连续时间和离散时间理想滤波器的特性之差异在于：对离散时间滤波器来说，频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 一定是周期的，周期为2π，其低频在π的偶数倍附近，而高频在π的奇数倍附近。

---

## 第 174 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 一组离散时间理想频率选择性滤波器，其频率响应如图3.28所示。图3.28(a)是一个理想离散时间低通滤波器，图3.28(b)是一个理想高通滤波器，而图3.28(c)则是一个理想带通滤波器。应该注意到，正如前面所讨论过的，连续时间和离散时间理想滤波器的特性之差异在于：对离散时间滤波器来说，频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 一定是周期的，周期为2π，其低频在π的偶数倍附近，而高频在π的奇数倍附近。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.28 离散时间理想频率选择性滤波器。(a)低通；(b)高通；(c)带通
Context: 在许多情况下，理想滤波器在很多应用中描述理想化系统的构成时很有用。然而，实际上它们又是不可实现的，只能近似地实现。再者，即便它们可以被实现，理想滤波器的某些特性使其对于某些特殊应用并不适合；事实上，一个非理想的滤波器或许更为可取。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.27 (a)理想高通滤波器的频率响应；(b)理想带通滤波器的频率响应
Context: 通滤波器。应该注意到，正如前面所讨论过的，连续时间和离散时间理想滤波器的特性之差异在于：对离散时间滤波器来说，频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 一定是周期的，周期为2π，其低频在π的偶数倍附近，而高频在π的奇数倍附近。 图3.

[图像描述] part01_4c72431ff6cfb938a168fc27aa346ba84fd36869db12709289966e72f9b75e95.jpg

理想带阻滤波器频率响应H(jω)，在-ωc至ωc间为零、通带为1，横轴ω。

图3.27 (a)理想高通滤波器的频率响应；(b)理想带通滤波器的频率响应 图3.28 离散时间理想频率选择性滤波器。(a)低通；(b)高通；(c)带通 在许多情况下，理想滤波器在很多应用中描述理想化系统的构成时很有用。然而，实际上它们又是不可实现的，只能近似地实现。再者，即便它们可以被实现，理想滤波器的某些

图3.27 (a)理想高通滤波器的频率响应；(b)理想带通滤波器的频率响应 图3.28 离散时间理想频率选择性滤波器。(a)低通；(b

图3.27 (a)理想高通滤波器的频率响应；(b)理想带通滤波器的频率响应

图3.28 离散时间理想频率选择性滤波器。(a)低通；(b)高通；(c)带通

在许多情况下，理想滤波器在很多应用中描述理想化系统的构成时很有用。然而，实际上它们又是不可实现的，只能近似地实现。再者，即便它们可以被实现，理想滤波器的某些特性使其对于某些特殊应用并不适合；事实上，一个非理想的滤波器或许更为可取。

滤波包含着很多专题内容，其中包括设计与实现。

滤波包含着很多专题内容，其中包括设计与实现。尽管我们不会深入探究滤滤器设计方法方面的一些细节问题，但是在本章的余下部分和下面各章都将见到连续时间和离散时间滤波器的几个例子，并且将建立有关形成这一重要工程学科的一些概念和方法。

3.10 用微分方程描述的连续时间滤波器举例

在许多应用中，频率选择性滤波器是用线性常系数微分或差分方程描述的线性时不变系统来实现的。这有许多理由，例如很多具有滤波作用的物理系统都是由微分或差分方程表征的。这方面的一个很好的例子就是将在第6章研究的汽车减震系统，在某种程度上这个系统的设计就是为了滤掉由道路表面不平坦引起的高频颠簸和起伏。

利用由微分或差分方程描述的滤波器的第二个原因是，它们能很方便地用模拟硬件或数字硬件来实现。另外，由微分或差分方程描述的系统提供了一个极为广泛而灵活的设计空间，例如它可以得到一个很近似于理想的滤波器，或具有所要求的其他特性的滤波器。本节和下一节将研究几个例子，用以说明如何利用微分和差分方程来实现连续时间和离散时间频率选择性滤波器。在第4章到第6章中还会见到这类滤波器的其他一些例子，并且一定会对使此类滤波器如此有用的一些性质得到更深入的理解。

---

## 第 175 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C \frac { \mathrm { d } } { \mathrm { d } t } [ H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } ] + H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \mathrm { e } ^ { \mathrm { j } \omega t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \frac { 1 } { 1 + R C \mathrm { j } \omega } \mathrm { e } ^ { \mathrm { j } \omega t }\tag{3.144}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { 1 } { 1 + R C \mathrm { j } \omega } }\tag{3.145}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 该例的频率响应 $H ( \mathrm { j } \omega )$ 的模和相位如图3.30所示。应该注意到，在频率 $\scriptstyle { \pmb { \omega } } = { \bf 0 }$ 附近，$\vert H ( \mathrm { j } \omega ) \vert \approx 1$ ;而在较大的ω值时(正值或负值)， $| H ( \mathrm { j } \omega )$ I显著较小，实际上就是随1ω|的增加而平缓地减小。因此，这一简单的RC滤波器，在以 ${ \boldsymbol v } _ { c } ( t )$ 为输出的情况下就是一个非理想的低通滤波器。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C { \bf j } \omega { \cal H } ( { \bf j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } + { \cal H } ( { \bf j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \mathrm { e } ^ { \mathrm { j } \omega t }\tag{3.143}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C \frac { \mathrm { d } } { \mathrm { d } t } [ H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } ] + H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \mathrm { e } ^ { \mathrm { j } \omega t }
$$ (3.142)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.30 图 3.29的 RC电路以v(t)为输出时的频率响应的(a)模和(b) 相位图
Context: 第3章 周期信号的傅里叶级数表示

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C \frac { \mathrm { d } \nu _ { c } ( t ) } { \mathrm { d } t } + \nu _ { c } ( t ) = \nu _ { s } ( t )\tag{3.141}
$$

[图像描述] part01_9d35ff2dc61aa6ff608f18547b44c73176c3061f788e106fa1c0b21b1796724f.jpg

幅频响应|H(jω)|钟形曲线，中心ωc处峰值，标1/ωc等刻度。

[图像描述] part01_d13b70b3cdd5f88b778d5b70cc1b0dc4c0ca298969fea3b30b4266826cd438db.jpg

RC电路图，电源vs(t)串联电阻R与电容C，标vR(t)与vC(t)极性。

3.10.1 简单 RC 低通滤波器

电路广泛用于实现连续时间滤波功能。其中最简单的一个例子就是示于图3.29的一阶RC电路，图中电压源 $v _ { s } \left( t \right)$ 是系统的输入。这个电路既能用来实现低通滤波，又能用来实现高通滤波，这取决于以什么作为输出信号。假定取电容器上的电压 $v _ { c } \left( t \right)$ 作为输出，这时输出电压与输入电压就由下列线性常系数微分方程所关联：

$$
R C \frac { \mathrm { d } \nu _ { c } ( t ) } { \mathrm { d } t } + \nu _ { c } ( t ) = \nu _ { s } ( t )\tag{3.141}
$$

假定系统为最初松弛的，由式(3.141)描述的系统就是线性时不变的。

141}
$$

假定系统为最初松弛的，由式(3.141)描述的系统就是线性时不变的。为了确定频率响应 $H ( \mathrm { j } \omega )$ ，根据定义，当输入电压 $v _ { s } \left( { \mathbf { \Omega } } _ { t } \right) = { \mathbf { e } } ^ { \mathrm { j } \omega t }$ 时，输出电压一定是 $v _ { c } \left( { t } \right) = H \left( { \mathrm { j } \omega } \right) \mathrm { e } ^ { \mathrm { i } \omega t }$ ，将这些代入式(3.141)，可得

$$
R C \frac { \mathrm { d } } { \mathrm { d } t } [ H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } ] + H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \mathrm { e } ^ { \mathrm { j } \omega t }
$$



(3.142)

图 3.

(3.142)

图 3.29 一阶 RC 滤波器

或者

$$
R C { \bf j } \omega { \cal H } ( { \bf j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } + { \cal H } ( { \bf j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \mathrm { e } ^ { \mathrm { j } \omega t }\tag{3.143}
$$

由此可直接得出

$$
H ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } = \frac { 1 } { 1 + R C \mathrm { j } \omega } \mathrm { e } ^ { \mathrm { j } \omega t }\tag{3.144}
$$

或

$$
H ( \mathrm { j } \omega ) = { \frac { 1 } { 1 + R C \mathrm { j } \omega } }\tag{3.145}
$$

该例的频率响应 $H ( \mathrm { j } \omega )$ 的模和相位如图3.30所示。应该注意到，在频率 $\scriptstyle { \pmb { \omega } } = { \bf 0 }$ 附近，$\vert H ( \mathrm { j } \omega ) \vert \approx 1$ ;

而在较大的ω值时(正值或负值)， $| H ( \mathrm { j } \omega )$ I显著较小，实际上就是随1ω|的增加而平缓地减小。因此，这一简单的RC滤波器，在以 ${ \boldsymbol v } _ { c } ( t )$ 为输出的情况下就是一个非理想的低通滤波器。



图3.30 图 3.29的 RC电路以v(t)为输出时的频率响应的(a)模和(b) 相位图

---

## 第 176 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.31 (a) τ = RC的一阶 RC 低通滤波器的单位冲激响应；(b)该滤波器的阶跃响应
Context: 3.10.2 简单 RC 高通滤波器

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 两者都示于图3.31中，图中 ${ \pmb \tau } = { \pmb R } { \pmb C } _ { \mathrm { c } }$ 将图3.30和图3.31进行对比，可以看到一种基本的折中。这就是:假如希望让滤波器仅仅通过很低的一些频率，那么由图3.30(a)可知1/RC必须要小，或者等效为RC要大，以使那些不需要的频率有足够大的衰减；然而，由图3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = [ 1 - \mathrm { e } ^ { - t / R C } ] u ( t )\tag{3.147}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\nu _ { r } ( t ) = \operatorname { e } ^ { - t / R C } u ( t )\tag{3.150}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega R C } { 1 + \mathrm { j } \omega R C } }\tag{3.149}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \frac { 1 } { R C } } \mathrm { e } ^ { - t / R C } u ( t )\tag{3.146}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C \frac { \mathrm { d } \nu _ { r } ( t ) } { \mathrm { d } t } + \nu _ { r } ( t ) = R C \frac { \mathrm { d } \nu _ { s } ( t ) } { \mathrm { d } t }\tag{3.148}
$$

[图像描述] part01_38f6cbce7ff4da71c1092be00608025f01fdb460d59cec42a2d698740c070174.jpg

指数充电曲线s(t)，由0上升渐近于1，虚线标注时间常数τ及1-1/e位置。

[图像描述] part01_4221359bb201e11e0423e74e8fde0bcf85518b533e344ecbdcf4b8e6e6bcdf10.jpg

指数衰减h(t)，t=0处峰值为1/τ√(2/π)，随t单调衰减，虚线标τ位置。

31(b)可知，RC一旦变大，阶跃响应就得用较长的时间才能达到它的长期稳态值 $1 _ { \circ }$ 这就是说，该系统对阶跃输入的响应是缓慢的。相反，如果希望有较快的阶跃响应，就需要较小的RC值，这就意味着该滤波器将通过较高的频率。这种在频域和时域特性之间的折中是线性时不变系统和滤波器的分析与设计中出现的典型问题。这就是第6章将要详细讨论的一个主题。

为了初步了解滤波器设计中涉及的一些折中和权衡等问题，简要考虑一下该电路的时域特性，尤其是由式(3.141)描述的系统单位冲激响应是

$$
h ( t ) = { \frac { 1 } { R C } } \mathrm { e } ^ { - t / R C } u ( t )\tag{3.146}
$$

它的单位阶跃响应是

$$
s ( t ) = [ 1 - \mathrm { e } ^ { - t / R C } ] u ( t )\tag{3.147}
$$

两者都示于图3.31中，图中 ${ \pmb \tau } = { \pmb R } { \pmb C } _ { \mathrm { c } }$ 将图3.30和图3.31进行对比，可以看到一种基本的折中。这就是:假如希望让滤波器仅仅通过很低的一些频率，那么由图3.30(a)可知1/RC必须要小，或者等效为RC要大，以使那些不需要的频率有足够大的衰减；然而，由图3.

31(b)可知，RC一旦变大，阶跃响应就得用较长的时间才能达到它的长期稳态值 $1 _ { \circ }$ 这就是说，该系统对阶跃输入的响应是缓慢的。相反，如果希望有较快的阶跃响应，就需要较小的RC值，这就意味着该滤波器将通过较高的频率。这种在频域和时域特性之间的折中是线性时不变系统和滤波器的分析与设计中出现的典型问题。这就是第6章将要详细讨论的一个主题。





3.10.2 简单 RC 高通滤波器

将RC电路的输出选为电阻两端的电压是另一种选择输出的方式。这时，关联输入和输出的微分方程是

$$
R C \frac { \mathrm { d } \nu _ { r } ( t ) } { \mathrm { d } t } + \nu _ { r } ( t ) = R C \frac { \mathrm { d } \nu _ { s } ( t ) } { \mathrm { d } t }\tag{3.

148}
$$

求这个系统的频率响应 $G ( \mathrm { j } \omega )$ 完全可以和前面讨论的情况一样，即若 $v _ { s } \left( \ t \right) \ = { \mathrm { e } } ^ { \mathrm { i } \omega t }$ ，就一定有$v _ { r } ( t ) = G ( \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t }$ ，将它们代入式(3.148)并稍许进行代数演算，可得

$$
G ( \mathrm { j } \omega ) = { \frac { \mathrm { j } \omega R C } { 1 + \mathrm { j } \omega R C } }\tag{3.149}
$$

图3.32所示为这个系统频率响应的模和相位。由图可见，该系统衰减掉较低的频率，而让较高的频率通过；也就是对于 $| \omega | \gg 1 / R C$ 的频率有最小的衰减。这就是说，该系统是一个非理想的高通滤波器。

这就是说，该系统是一个非理想的高通滤波器。

与低通滤波器的情况类似，电路参数既控制了该高通滤波器的频率响应，又控制了它的时间响应特性。例如，考虑该滤波器的阶跃响应，由图3.29可见 $v _ { r } \left( \ t \right) \ = v _ { s } \left( \ t \right) \ - v _ { c } \left( \ t \right)$ ，因此若 $v _ { s } \left( t \right) =$ $u ( t )$ ，则 ${ \boldsymbol { v } } _ { c } ( t )$ 就由式(3.147)给出。结果，该高通滤波器的阶跃响应是

$$
\nu _ { r } ( t ) = \operatorname { e } ^ { - t / R C } u ( t )\tag{3.150}
$$

如图3.33所示。结果是，因为随着RC的增加，响应变得更为迟钝，即阶跃响应要用较长的时间才能达到它的长期稳态值零。另外，由图3.

另外，由图3.32看出，增大RC(即减小1/RC)，在频率响应上的影响就是将通带朝着更低的频率方向扩展。

---

## 第 177 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.33 τ = RC 的一阶 RC 高通滤波器的阶跃响应
Context: 由本节的两个例子看到，一个简单RC电路，根据所选取的不同输出变量，既能作为一个高通滤波器的粗略近似，又能作为一个低通滤波器的粗略近似。习题3.71曾提到，由一个质量块和一个机械式减震器组成的简单机械系统，也能作为由类似的一阶微分方程所描述的低通或高通滤波器。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 3.32 图 3.29 以 v,(t)作为输出的 RC 电路频率响应的(a) 模和(b) 相位图
Context: name { e } ^ { - t / R C } u ( t )\tag{3.150} $$ 如图3.33所示。结果是，因为随着RC的增加，响应变得更为迟钝，即阶跃响应要用较长的时间才能达到它的长期稳态值零。另外，由图3.32看出，增大RC(即减小1/RC)，在频率响应上的影响就是将通带朝着更低的频率方向扩展。 图 3.32 图 3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版)

[图像描述] part01_e40c26de0ee0dae30ae3bbdabdf3316ecfdaabcb04d5d21defc6c7235bfff3f1.jpg

幅频曲线|H(e^jω)|，在±ωc处触零成V形谷、两侧趋近于1。

由于它们过于简单，这些电的和机械的滤波器例子都没有从通带到阻带的陡峭过渡区；事实上，这里仅有一个参数(在电路的情况下就是RC)，既要控制系统的频率响应，又要控制系统的时间响应特性，勉为其难而不可兼顾。设计更加复杂的滤波器，就需要利用更多的储能元件(在电的滤波器中就是电容和电感，在机械滤波器中就是弹簧和减震装置)，这样就得到了由高阶微分方程所描述的滤波器。

图 3.32 图 3.29 以 v,(t)作为输出的 RC 电路频率响应的(a) 模和(b) 相位图 图 3.33 τ = RC 的一阶 RC 高通滤波器的阶跃响应 由本节的两个例子看到，一个简单RC电路，根据所选取的不同输出变量，既能作为一个高通滤波器的粗略近似，又能作为一个低通滤波器的粗略近似。习题3.7

这样的滤波器在特性上能提供更多的灵活性，譬如通带到阻带的陡峭过渡区，或者对时间响应和频率响应之间的折中有更多的控制等。

图 3.32 图 3.29 以 v,(t)作为输出的 RC 电路频率响应的(a) 模和(b) 相位图

图 3.33 τ = RC 的一阶 RC 高通滤波器的阶跃响应

由本节的两个例子看到，一个简单RC电路，根据所选取的不同输出变量，既能作为一个高通滤波器的粗略近似，又能作为一个低通滤波器的粗略近似。习题3.71曾提到，由一个质量块和一个机械式减震器组成的简单机械系统，也能作为由类似的一阶微分方程所描述的低通或高通滤波器。由于它们过于简单，这些电的和机械的滤波器例子都没有从通带到阻带的陡峭过渡区；事实上，这里仅有一个参数(在电路的情况下就是RC)，既要控制系统的频率响应，又要控制系统的时间响应特性，勉为其难而不可兼顾。

设计更加复杂的滤波器，就需要利用更多的储能元件(在电的滤波器中就是电容和电感，在机械滤波器中就是弹簧和减震装置)，这样就得到了由高阶微分方程所描述的滤波器。这样的滤波器在特性上能提供更多的灵活性，譬如通带到阻带的陡峭过渡区，或者对时间响应和频率响应之间的折中有更多的控制等。

3.11 用差分方程描述的离散时间滤波器举例

与连续时间情况相同，由线性常系数差分方程描述的离散时间滤波器，在实践中也具有很大的重要性。由于离散时间系统能有效地用专用或通用数字系统来实现，由差分方程描述的滤波器在实际中被广泛地采用。

当研究由差分方程描述的离散时间滤波器时，正如信号与系统分析的各个方面，与连续时间情况相比，它们既有很多类似性，又有一些重要的差异。特别是，由差分方程描述的离散时间线性时不变系统既可以是递归的，从而具有无限脉冲响应(infiniteimpulseresponse，IIR)，又可以是非递归的，从而具有有限脉冲响应(finite impulse response，FIR)。前者是与上节讨论的由微分方程描述的连续时间系统直接对应的：而后者在数字系统中也具有很大的实际意义。针对一个特定的设计目标，在实现的难易程度，滤波器的阶次或者复杂性等方面，这两类滤波器都各有明显的优点和缺点。这一节只限于递归和非递归滤波器的几个简单例子。

这一节只限于递归和非递归滤波器的几个简单例子。第5章和第6章将通过另外的方法和工具，对这些系统的性质进行更详细的分析和理解。

---

## 第 178 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } - a H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega ( n - 1 ) } = \mathrm { e } ^ { \mathrm { j } \omega n }\tag{3.152}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
[ 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } ] H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } = \mathrm { e } ^ { \mathrm { j } \omega n }\tag{3.153}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.34 式(3.151)中一阶递归离散时间滤波器的频率响应。(a) $\pmb { a } = \pmb { 0 } . 6 ; ( \mathbf { b } )$ $a = - 0 . 6$
Context: 156

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 增加，衰减加大。对于负的a值，该系统是一个高通滤波器，通过 $\omega = \pi$ 附近的频率，而衰减掉较低的频率。事实上，对于任何正的 $a < 1$ ，该系统都近似为一个低通滤波器；而对任何负的 $a > - 1$ ，该系统都近似为一个高通滤波器。这里1a控制了该滤波器通带的宽度，随着la的减小，带宽愈宽。 图3.34 式(3.151)中一阶递归离散时间滤波器的频率响应。(a) $\pmb { a } = \pmb { 0 } . 6 ; (

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - a y [ n - 1 ] = x [ n ]\tag{3.151}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $a = 0 , 6$ 和 $a = - 0 . 6$ 时 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模和相位分别示于图3.34(a)和图3.34(b)中。可以看到，对于正的a值，式(3.151)的差分方程表现为一个低通滤波器，其在 ${ \pmb \omega } = { \bf 0 }$ 附近的低频域有最小的衰减，而随着ω朝 $\omega = \pi .$ 增加，衰减加大。对于负的a值，该系统是一个高通滤波器，通过 $\omega = \pi$ 附近的频率，而衰减掉较低的频率。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 个低通滤波器；而对任何负的 $a > - 1$ ，该系统都近似为一个高通滤波器。这里1a控制了该滤波器通带的宽度，随着la的减小，带宽愈宽。 图3.34 式(3.151)中一阶递归离散时间滤波器的频率响应。(a) $\pmb { a } = \pmb { 0 } . 6 ; ( \mathbf { b } )$ $a = - 0 . 6$ 与连续时间情况的例子一样，在时域和频域特性之间仍有一个折中问题。由式(3.151)描述的系统的单位脉冲响应是 $

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - a { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{3.154}
$$

[图像描述] part01_6ad7fb2a0a25bb12604a818931b46f261c56b67744649673b95b164c47500dae.jpg

幅频曲线|H(e^jω)|，ω从-π到π呈双峰，两端约2、中心最低约1。

[图像描述] part01_b25a7cc0456279ab68a99e4e0cc74af3d9bd88b5f9a33553f34cf96e891e1585.jpg

幅频响应|H(e^jω)|，ω从-π到π，0处尖峰高2、两侧降至约1。

[图像描述] part01_efe2e1a91651310eeb0b500afda64e49a9fb57dbc86d08ea34fdb44407dc3c9f.jpg

相位特性曲线∠H(e^jω)，过原点的S形曲线，标±π/2与±π刻度。

对于负的a值，该系统是一个高通滤波器，通过 $\omega = \pi$ 附近的频率，而衰减掉较低的频率。事实上，对于任何正的 $a < 1$ ，该系统都近似为一个低通滤波器；而对任何负的 $a > - 1$ ，该系统都近似为一个高通滤波器。这里1a控制了该滤波器通带的宽度，随着la的减小，带宽愈宽。

3.11.1 一阶递归离散时间滤波器

与3.10节讨论的一阶滤波器相对应的离散时间滤波器是由一阶差分方程所描述的线性时不变系统

$$
y [ n ] - a y [ n - 1 ] = x [ n ]\tag{3.151}
$$

根据复指数信号的特征函数性质知道，若 ${ \pmb x } \left[ { \pmb n } \right] = { \bf e } ^ { { \mathrm { i } } \omega { \pmb n } }$ ，则 $y [ n ] = H ( \mathbf { e } ^ { \mathsf { j } \omega } ) \mathrm { e } ^ { \mathsf { j } \omega n }$ ，其中 $H ( \mathbf { \vec { e } } ^ { j \omega } )$ 是该系统的频率响应。将这些代入式(3.

将这些代入式(3.151)，得

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } - a H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega ( n - 1 ) } = \mathrm { e } ^ { \mathrm { j } \omega n }\tag{3.152}
$$

或者

$$
[ 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } ] H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } = \mathrm { e } ^ { \mathrm { j } \omega n }\tag{3.153}
$$

于是

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - a { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{3.154}
$$

$a = 0 , 6$ 和 $a = - 0 .

154}
$$

$a = 0 , 6$ 和 $a = - 0 . 6$ 时 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模和相位分别示于图3.34(a)和图3.34(b)中。可以看到，对于正的a值，式(3.151)的差分方程表现为一个低通滤波器，其在 ${ \pmb \omega } = { \bf 0 }$ 附近的低频域有最小的衰减，而随着ω朝 $\omega = \pi .$ 增加，衰减加大。对于负的a值，该系统是一个高通滤波器，通过 $\omega = \pi$ 附近的频率，而衰减掉较低的频率。事实上，对于任何正的 $a < 1$ ，该系统都近似为一个低通滤波器；而对任何负的 $a > - 1$ ，该系统都近似为一个高通滤波器。这里1a控制了该滤波器通带的宽度，随着la的减小，带宽愈宽。

图3.34 式(3.151)中一阶递归离散时间滤波器的频率响应。(a) $\pmb { a } = \pmb { 0 } . 6 ; ( \mathbf { b } )$ $a = - 0 . 6$

---

## 第 179 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = a ^ { n } u [ n ]\tag{3.155}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { 3 } } ( x [ n - 1 ] + x [ n ] + x [ n + 1 ] )\tag{3.158}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 3 } [ \mathrm { e } ^ { \mathrm { j } \omega } + 1 + \mathrm { e } ^ { - \mathrm { j } \omega } ] = \frac { 1 } { 3 } ( 1 + 2 \cos \omega )\tag{3.159}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - N } ^ { M } b _ { k } x [ n - k ]\tag{3.157}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s [ n ] = { \frac { 1 - a ^ { n + 1 } } { 1 - a } } u [ n ]\tag{3.156}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { N + M + 1 } } \sum _ { k = - N } ^ { M } x [ n - k ]\tag{3.160}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \frac { 1 } { 3 } [ \delta [ n + 1 ] + \delta [ n ] + \delta [ n - 1 ] ]
$$

与连续时间情况的例子一样，在时域和频域特性之间仍有一个折中问题。由式(3.151)描述的系统的单位脉冲响应是

$$
h [ n ] = a ^ { n } u [ n ]\tag{3.155}
$$

阶跃响应 $s [ n ] = u [ n ] * h [ n ]$ 是

$$
s [ n ] = { \frac { 1 - a ^ { n + 1 } } { 1 - a } } u [ n ]\tag{3.156}
$$

从上两式可看到，1a也控制着单位脉冲响应和阶跃响应趋向它们长期稳态值的速度。较小的$| \pmb { a } |$ 值会有较快的响应，所以滤波器也就具有较宽的通带宽度。与微分方程一样，高阶递归差分方程能够给出较陡峭的滤波器特性，并且在时域和频域特性的均衡上也能提供更大的灵活性。

最后应注意，由式(3.

最后应注意，由式(3.155)可知，用式(3.151)描述的系统在 $| \mathbf { \nabla } _ { a } | \geqslant 1$ 时是不稳定的，于是它对复指数的输入没有一个有限的响应。正如先前曾提到过的，基于傅里叶方法和频域分析都集中在对复指数具有有限响应的系统上，所以，像式(3.151)这样的例子都限制在稳定系统的范畴内。

3.11.2 非递归离散时间滤波器

一个有限脉冲响应非递归差分方程的一般形式是

$$
y [ n ] = \sum _ { k = - N } ^ { M } b _ { k } x [ n - k ]\tag{3.

157}
$$

这就是输出 $\gamma [ n ]$ 是 ${ \pmb x } [ { \pmb n } - { \pmb M } ]$ 到 ${ \pmb x } \big [ { \pmb n } + { \pmb N } \big ]$ 的 $\left( N + M + 1 \right)$ 个值的加权平均(weighted average)，其加权系数为 $b _ { k }$ 。这种形式的系统可以满足很广泛的一些滤波要求，其中包括频率选择性滤波器。

这类滤波器常用的一个例子是移动平均滤波器，这时对任意n，如 $\scriptstyle n _ { 0 }$ 的输出 $\boldsymbol { y } [ \pmb { n } ]$ ，就是在${ \pmb n } _ { 0 }$ 点附近 $\pmb { x } [ \pmb { n } ]$ 的平均。它的基本思想就是局部平均，输入中的快速变化的高频分量被平均掉，而低频变化部分得到保留，这就相应于将原始序列进行平滑或低通滤波。一个简单的两点移动平均曾在3.

一个简单的两点移动平均曾在3.9节作过简要介绍，见式(3.138)。稍许再复杂一点的例子是三点移动平均滤波器，其形式为

$$
y [ n ] = { \frac { 1 } { 3 } } ( x [ n - 1 ] + x [ n ] + x [ n + 1 ] )\tag{3.158}
$$

每一输出 $\gamma [ n ]$ 是三个连续输入值的平均。这时

$$
h [ n ] = \frac { 1 } { 3 } [ \delta [ n + 1 ] + \delta [ n ] + \delta [ n - 1 ] ]
$$

根据式(3.122)，相应的频率响应是

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 3 } [ \mathrm { e } ^ { \mathrm { j } \omega } + 1 + \mathrm { e } ^ { - \mathrm { j } \omega } ] = \frac { 1 } { 3 } ( 1 + 2 \cos \omega )\tag{3.159}
$$

$H ( \mathbf { \vec { e } } ^ { j \omega } )$ 的模如图3.35所示。

159}
$$

$H ( \mathbf { \vec { e } } ^ { j \omega } )$ 的模如图3.35所示。可见，虽然和一阶递归滤波器相同，从通带到阻带没有陡峭的过渡带，但该滤波器仍具有低通滤波器的一般特性。

在式(3.158)的三点移动平均滤波器中，没有任何参数可供变化以调节有效截止频率，作为这类移动平均滤波器的一般化，可以考虑在 $\left( N + M + 1 \right)$ 个相邻点上求平均，即利用如下形式的差分方程：

$$
y [ n ] = { \frac { 1 } { N + M + 1 } } \sum _ { k = - N } ^ { M } x [ n - k ]\tag{3.160}
$$

---

## 第 180 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.36 式(3.162)中低通移动平均滤波器频率响应的模特性。(a) $M = N = 1 6$ (b) $M = N = 3 2$
Context: 通过调节平均窗口 $N + M + 1$ 的大小，就可以改变截止频率。例如，对于 $\pmb { M } + \pmb { N } + \pmb { 1 } = 3 3$ 和 $M + N$ $+ 1 = 6 5$ $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模分别如图3.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { N + M + 1 } \mathrm { e } ^ { \mathrm { j } \omega \{ ( N - M ) / 2 \} } \frac { \sin [ \omega ( M + N + 1 ) / 2 ] } { \sin ( \omega / 2 ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 式(3.161)的求和可用类似于例3.12的方法求得为 $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { N + M + 1 } \mathrm { e } ^ { \mathrm { j } \omega \{ ( N - M ) / 2 \} } \frac { \sin [ \omega ( M + N + 1 ) / 2 ] } { \sin ( \omega / 2 ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 } [ 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ] = \mathrm { j } \mathrm { e } ^ { \mathrm { j } \omega / 2 } \sin ( \omega / 2 )\tag{3.164}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { N + M + 1 } \sum _ { k = - N } ^ { M } \mathrm { e } ^ { - \mathrm { j } \omega k }\tag{3.161}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { x [ n ] - x [ n - 1 ] } { 2 } }\tag{3.163}
$$

[图像描述] part01_4fe3ddce0cbd7f6630527e8c0e86a5aa8250de983876be55f1c61e2fdb7ca1be.jpg

幅频曲线|H(e^jω)|，ω从-2π到2π，0处主峰标1/√3、±π处为谷、±2π处次峰。

36(a)和图3.36(b)所示。 非递归滤波器也能用于实现高通滤波。为此，再用一个简单例子，考虑如下差分方程：

相应的单位脉冲响应就是一个矩形脉冲，即 $\pmb { h } \big [ \pmb { n } \big ] = 1 / \big ( N$ $+ M + 1 )$ $- N \leqslant n \leqslant M$ ;对于其他n值， $\pmb { h } \left[ \pmb { n } \right] = \pmb { 0 }$ 。该滤波器的频率响应是

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { N + M + 1 } \sum _ { k = - N } ^ { M } \mathrm { e } ^ { - \mathrm { j } \omega k }\tag{3.161}
$$

式(3.161)的求和可用类似于例3.12的方法求得为



$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { N + M + 1 } \mathrm { e } ^ { \mathrm { j } \omega \{ ( N - M ) / 2 \} } \frac { \sin [ \omega ( M + N + 1 ) / 2 ] } { \sin ( \omega / 2 ) }
$$

图3.

35 一个三点移动平均低通滤波器频率响应的模特性

(3.162)

通过调节平均窗口 $N + M + 1$ 的大小，就可以改变截止频率。例如，对于 $\pmb { M } + \pmb { N } + \pmb { 1 } = 3 3$ 和 $M + N$ $+ 1 = 6 5$ $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的模分别如图3.36(a)和图3.36(b)所示。

图3.36 式(3.162)中低通移动平均滤波器频率响应的模特性。(a) $M = N = 1 6$ (b) $M = N = 3 2$

非递归滤波器也能用于实现高通滤波。为此，再用一个简单例子，考虑如下差分方程：

$$
y [ n ] = { \frac { x [ n ] - x [ n - 1 ] } { 2 } }\tag{3.163}
$$

这个系统在输入信号近似不变时， $\gamma [ n ]$ 的值就接近于零。

163}
$$

这个系统在输入信号近似不变时， $\gamma [ n ]$ 的值就接近于零。对于从一个样本到另一个样本变化很大的输入信号来说，可以预期 $\gamma [ n ]$ 会有较大的输出值。因此，由式(3.163)所描述的系统可近似表示一种高通过滤的作用：对慢变化的低频分量进行衰减；对于快变化的较高频率分量几乎无衰减地给予通过。为了更仔细地看出这一点，需要看看系统的频率响应。这时， $h [ n ] = \frac 1 2 \{ \delta [ n ] -$ ${ \pmb \delta } [ n - 1 ] \}$ ，直接利用式(3.122)，可得

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 2 } [ 1 - \mathrm { e } ^ { - \mathrm { j } \omega } ] = \mathrm { j } \mathrm { e } ^ { \mathrm { j } \omega / 2 } \sin ( \omega / 2 )\tag{3.164}
$$

图3.

164}
$$

图3.37 中画出了 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 的模特性，指出该简单系统可近似表示一个高通滤波器，尽管从通带到阻带的过渡非常平缓。若考虑更为一般的非递归滤波器，就能够实现具有更为陡峭过渡区的各种低通、高通和其他频率选择性滤波器。

因为任何有限冲激响应系统的冲激响应都是有限长的，即由式(3.157)， $\begin{array} { r } { h [ n ] = b _ { n } } \end{array}$

---

## 第 181 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图3.37 一个简单高通滤波器的频率响应
Context: $- N \leqslant n \leqslant M$ ；对于其他n值 $\pmb { h } \left[ \pmb { n } \right] = \pmb { 0 } )$ ，因此无论怎样选取 $b _ { n }$ ，它总是绝对可加的，所以这种类型的所有滤波器都是稳定的。同时，若$N > 0$ ，由式(3.157)给出的系统就是非因果的，因为γn要依赖于输入的未来值。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 } = a _ { - 1 } = 2 , \qquad a _ { 3 } = a _ { - 3 } ^ { * } = 4 \mathrm { j }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = 0 } ^ { \infty } A _ { k } \cos ( \omega _ { k } t + \phi _ { k } )
$$

同时，若$N > 0$ ，由式(3.157)给出的系统就是非因果的，因为γn要依赖于输入的未来值。在先前信号已被录制而要进行事后处理的应用中，因果性不是一个必要的限制，因此可以使用$N > 0$ 的滤波器。在另外的情形下，如涉及很多实时处理，因果性就是必要的了，这时必须取 $N { \leqslant } 0$ 0 3.12 小结

$- N \leqslant n \leqslant M$ ；对于其他n值 $\pmb { h } \left[ \pmb { n } \right] = \pmb { 0 } )$ ，因此无论怎样选取 $b _ { n }$ ，它总是绝对可加的，所以这种类型的所有滤波器都是稳定的。同时，若$N > 0$ ，由式(3.157)给出的系统就是非因果的，因为γn要依赖于输入的未来值。在先前信号已被录制而要进行事后处理的应用中，因果性不是一个必要的限制，因此可以使用$N > 0$ 的滤波器。在另外的情形下，如涉及很多实时处理，因果性就是必要的了，这时必须取 $N { \leqslant } 0$ 0

图3.37 一个简单高通滤波器的频率响应

3.

37 一个简单高通滤波器的频率响应

3.12 小结

本章对连续时间和离散时间系统引入并建立了傅里叶级数表示，而且利用这些表示初步涉及了信号与系统分析方法中的一个重要应用领域滤波。在3.2节中已经提到过，利用傅里叶级数的主要原因就是由于复指数信号是线性时不变系统的特征函数的关系。由3.3节到3.7节已经看到，任何具有实际意义的周期信号都可以表示成一个傅里叶级数，也就是成谐波关系的复指数信号的加权和，并与被表示的信号具有相同的周期。另外还看到，傅里叶级数表示具有许多重要的性质，这些性质体现了信号的各种特征如何反映到它们的傅里叶级数系数中。

傅里叶级数最重要的性质之一是复指数特征函数性质的一个直接结果，这就是：若一个周期信号加到一个线性时不变系统上，那么输出也一定是周期的，且与输入信号的周期相同；并且，输出的每一个傅里叶系数就是对应的输入傅里叶系数乘以复指数，该复指数的值是相应于傅里叶系数的那个频率的函数。这一频率函数是该线性时不变系统的表征，称为该系统的频率响应。考察系统的频率响应就能直接导得利用线性时不变系统对信号进行过滤的思想，这是一个具有很多应用的概念，其中几个本章已进行了介绍。一个重要的应用是有关频率选择性滤波的概念，也就是利用线性时不变系统通过某些给定频带的频率，而阻止或显著衰减掉其余频率的概念。

本章还介绍了理想频率选择性滤波器的概念，并给出了由线性常系数微分和差分方程描述的频率选择性滤波器的几个例子。

在建立傅里叶分析方法并在应用中利用这些方法进行正确评价等方面，本章是一个开端。在后续各章将继续这一论题，以建立连续时间和离散时间非周期信号的傅里叶变换表示，并且不仅在滤波方面，也会在傅里叶方法其他的一些重要应用领域进行较为深入的介绍。

习题

习题的第一部分属于基本题，答案在书末给出。其余三个部分分别属于基本题、深入题和扩充题。基本题(附答案)

3.1 有一个实值连续时间周期信 $\sharp _ { \pmb { x } } ( \pmb { t } )$ ，其基波周期 $\pmb { T } = \pmb { 8 } ,

\pmb { x } ( \pmb { t } )$ 的非零傅里叶级数系数是

$$
a _ { 1 } = a _ { - 1 } = 2 , \qquad a _ { 3 } = a _ { - 3 } ^ { * } = 4 \mathrm { j }
$$

试将x(t)表示成如下形式：

$$
x ( t ) = \sum _ { k = 0 } ^ { \infty } A _ { k } \cos ( \omega _ { k } t + \phi _ { k } )
$$

---

## 第 182 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T } ^ { 2 T } x ( t ) \mathrm { d } t = 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = 1 , { } ~ a _ { 2 } = a _ { - 2 } ^ { * } = \mathrm { e } ^ { \mathrm { j } \pi / 4 } , { } ~ a _ { 4 } = a _ { - 4 } ^ { * } = 2 \mathrm { e } ^ { \mathrm { j } \pi / 3 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 2 + \cos \left( \frac { 2 \pi } { 3 } t \right) + 4 \sin \left( \frac { 5 \pi } { 3 } t \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { m = - \infty } ^ { \infty } \{ 4 \delta [ n - 4 m ] + 8 \delta [ n - 1 - 4 m ] \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) = x _ { 1 } ( 1 - t ) + x _ { 1 } ( t - 1 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = A _ { 0 } + \sum _ { k = 1 } ^ { \infty } A _ { k } \sin ( \omega _ { k } n + \phi _ { k } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { 1 . 5 , } & { 0 \leqslant t < 1 } \\
 { - 1 . 5 , } & { 1 \leqslant t < 2 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle x _ { 1 } ( t ) = \sum _ { k = 0 } ^ { 1 0 0 } { \left( \frac { 1 } { 2 } \right) ^ { k } \mathrm { e } ^ { \mathrm { j } k \frac { 2 \pi } { 5 0 } t } } } \\ { \displaystyle x _ { 2 } ( t ) = \sum _ { k = - 1 0 0 } ^ { 1 0 0 } { \cos ( k \pi ) \mathrm { e } ^ { \mathrm { j } k \frac { 2 \pi } { 5 0 } t } } } \\ { \displaystyle x _ { 3 } ( t ) = \sum _ { k = - 1 0 0 } ^ { 1 0 0 } { \mathrm { j } \sin \left( \frac { k \pi } { 2 } \right) \mathrm { e } ^ { \m

3.2 有一个实值离散时间周期信号 ${ \pmb x } [ { \pmb n } ]$ ，其基波周期 $N = 5 , \ x [ n ]$ 的非零傅里叶级数系数是

$$
a _ { 0 } = 1 , { } ~ a _ { 2 } = a _ { - 2 } ^ { * } = \mathrm { e } ^ { \mathrm { j } \pi / 4 } , { } ~ a _ { 4 } = a _ { - 4 } ^ { * } = 2 \mathrm { e } ^ { \mathrm { j } \pi / 3 }
$$

试将 $x [ n ]$ 表示成如下形式：

$$
x [ n ] = A _ { 0 } + \sum _ { k = 1 } ^ { \infty } A _ { k } \sin ( \omega _ { k } n + \phi _ { k } )
$$

3.

3 对下面的连续时间周期信号

$$
x ( t ) = 2 + \cos \left( \frac { 2 \pi } { 3 } t \right) + 4 \sin \left( \frac { 5 \pi } { 3 } t \right)
$$

求基波频率 $\omega _ { 0 }$ 和傅里叶级数系数 $\pmb { a } _ { k }$ ，以表示成

$$
x ( t ) = \sum _ { k = - \infty } ^ { \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

3.4 利用傅里叶级数分析式(3.39)，计算下列连续时间周期信号

$$
x ( t ) = \left\{ \begin{array} { l l } { 1 . 5 , } & { 0 \leqslant t < 1 } \\
 { - 1 . 5 , } & { 1 \leqslant t < 2 } \end{array} \right.
$$

(基波频率 $\omega _ { 0 } = \pi )$ 的系数 ${ \pmb { a } } _ { k } .$

3.

$$

(基波频率 $\omega _ { 0 } = \pi )$ 的系数 ${ \pmb { a } } _ { k } .$

3.5 设 ${ \pmb x } _ { 1 } \left( t \right)$ 为连续时间周期信号，其基波频率为 ${ \pmb \omega } _ { 1 }$ ，傅里叶系数为 ${ \pmb a } _ { k }$ ，已知

$$
x _ { 2 } ( t ) = x _ { 1 } ( 1 - t ) + x _ { 1 } ( t - 1 )
$$

问 ${ \boldsymbol { x } } _ { 2 } \left( t \right)$ 的基波频率 ${ \pmb { \omega } } _ { 2 }$ 与 ${ \pmb \omega } _ { 1 }$ 是什么关系？求 ${ \pmb x } _ { 2 } \left( t \right)$ 的傅里叶级数系数 $b _ { k }$ 与系数 $\pmb { a } _ { k }$ 之间的关系。可以使用列于表3.1中的性质。

3.

3.6 有三个连续时间周期信号，其傅里叶级数表示如下：

$$
\begin{array} { l } { \displaystyle x _ { 1 } ( t ) = \sum _ { k = 0 } ^ { 1 0 0 } { \left( \frac { 1 } { 2 } \right) ^ { k } \mathrm { e } ^ { \mathrm { j } k \frac { 2 \pi } { 5 0 } t } } } \\
 { \displaystyle x _ { 2 } ( t ) = \sum _ { k = - 1 0 0 } ^ { 1 0 0 } { \cos ( k \pi ) \mathrm { e } ^ { \mathrm { j } k \frac { 2 \pi } { 5 0 } t } } } \\
 { \displaystyle x _ { 3 } ( t ) = \sum _ { k = - 1 0 0 } ^ { 1 0 0 } { \mathrm { j } \sin \left( \frac { k \pi } { 2 } \right) \mathrm { e } ^ { \mathrm { j } k \frac { 2 \pi } { 5 0 } t } } } \end{array}
$$

利用傅里叶级数性质帮助回答下列问题：

(a)三个信号中哪些是实值的？

(b)哪些信号是偶函数？

3.7 假定周期信号 ${ \boldsymbol { x } } ( t )$ 的基波周期为 $T _ { \ast }$ 傅里叶系数为 $\pmb { a } _ { k }$ ，在各种情况下，与直接计算 ${ \pmb a } _ { k }$ 相比，都是求$g ( t ) = \mathrm { d } x ( t ) / \mathrm { d } t$ 的傅里叶级数系数 $b _ { k }$ 更容易。现在已知

$$
\int _ { T } ^ { 2 T } x ( t ) \mathrm { d } t = 2
$$

试利用 $b _ { k }$ 和T求 $\pmb { a } _ { k }$ 的表示式。利用表3.1的性质有助于求得这个表示式。

3.8 现对一个信号 $x ( t )$ 给出如下信息：

1. x(t)是实奇函数。

2. x(t)是周期的，周期 $\pmb { T } = 2$ ，傅里叶系数为 $\pmb { a } _ { k }$ o

3. 对 $\mid k \mid > 1 , a _ { k } = 0 _ { i }$

4.

对 $\mid k \mid > 1 , a _ { k } = 0 _ { i }$

4. $\frac { 1 } { 2 } \int _ { 0 } ^ { 2 } \mid x ( t ) \mid ^ { 2 } \mathrm { d } t \ : = \ : 1$

试确定两个不同的信号都满足这些条件。

3.9 利用分析式(3.95)求下面的周期信号在一个周期内的傅里叶级数系数值：

$$
x [ n ] = \sum _ { m = - \infty } ^ { \infty } \{ 4 \delta [ n - 4 m ] + 8 \delta [ n - 1 - 4 m ] \}
$$

---

## 第 183 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant t < 4 } \\
 { - 1 , } & { 4 \leqslant t < 8 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = a _ { 3 } = { \frac { 1 } { 2 } } a _ { 1 } = { \frac { 1 } { 2 } } a _ { 2 } = 1 , \quad b _ { 0 } = b _ { 1 } = b _ { 2 } = b _ { 3 } = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \cos \left( { \frac { 5 \pi } { 2 } } n + { \frac { \pi } { 4 } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 3 } \left[ n \right] ~ = ~ \sum _ { k = - \infty } ^ { \infty } \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n - 4 k } u \left[ n - 4 k \right]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - 4 k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l } & { S _ { 1 } : \mathrm { e } ^ { \mathrm { i } 5 t } \longrightarrow t \mathrm { e } ^ { \mathrm { i } 5 t } } \\
 & { S _ { 2 } : \mathrm { e } ^ { \mathrm { i } 5 t } \longrightarrow \mathrm { e } ^ { \mathrm { j } 5 ( t - 1 ) } } \\
 & { S _ { 3 } : \mathrm { e } ^ { \mathrm { j } 5 t } \longrightarrow \cos ( 5 t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } \left[ n \right] = ( { \mathbf { \Gamma } } - 1 ) ^ { n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } \left[ n \right] = 1 + \sin ( \frac { 3 \pi } { 8 } n + \frac { \pi } { 4 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \left| \omega \right| \leqslant 1 0 0 } \\
 { 0 , } & { \left| \omega \right| > 1 0 0 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 5 } = \mathrm { j } , { a _ { 1 6 } } = 2 \mathrm { j } , { a _ { 1 7 } } = 3 \mathrm { j }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] \longleftrightarrow a _ { k } , x _ { 2 } [ n ] \longleftrightarrow b _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) { \overset { S } { \longrightarrow } } y ( t ) = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t = { \frac { \sin ( 4 \omega ) } { \omega } }
$$

3.10令 $\boldsymbol { x } [ n ]$ 是一个实奇周期信号，周期 $N = 7$ ，傅里叶系数为 $\scriptstyle a _ { k }$ ，已知

$$
a _ { 1 5 } = \mathrm { j } , { a _ { 1 6 } } = 2 \mathrm { j } , { a _ { 1 7 } } = 3 \mathrm { j }
$$

确定 $a _ { 0 } \ : , \ : \ : a _ { - 1 } \ : , \ : \ : a _ { - 2 }$ 和 $\pmb { a } _ {  3 }$ 的值。

3.11 现对一个信号 ${ \pmb x } [ { \pmb n } ]$ 给出如下信息：

$\pmb { x } [ \pmb { n } ]$ 是实偶信号。

2. ${ \pmb x } [ { \pmb n } ]$ 的周期 $N = 1 0$ ，傅里叶系数为 ${ \pmb a } _ { { \pmb k } }$ o

3. ${ \pmb a } _ { 1 1 } = 5 ,$

4.

${ \pmb a } _ { 1 1 } = 5 ,$

4. $\frac { 1 } { 1 0 } \sum _ { n = 0 } ^ { 9 } \mid x [ n ] \mid ^ { 2 } = 5 0 _ { \circ }$

证明 $: x [ n ] = A \cos ( B n + C )$ ，并给出常数A，B和C的值。

3.12 序列 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 和 $x _ { 2 } \left[ n \right]$ 都有一个周期 $N = 4$ ，对应的傅里叶系数是

$$
x _ { 1 } [ n ] \longleftrightarrow a _ { k } , x _ { 2 } [ n ] \longleftrightarrow b _ { k }
$$

其中，

$$
a _ { 0 } = a _ { 3 } = { \frac { 1 } { 2 } } a _ { 1 } = { \frac { 1 } { 2 } } a _ { 2 } = 1 , \quad b _ { 0 } = b _ { 1 } = b _ { 2 } = b _ { 3 } = 1
$$

利用表3.

\quad b _ { 0 } = b _ { 1 } = b _ { 2 } = b _ { 3 } = 1
$$

利用表3.1中的相乘性质，确定信号 ${ \pmb g } [ { \pmb n } ] = { \pmb x } _ { 1 } \left[ { \pmb n } \right] { \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 的傅里叶级数系数 $\pmb { c } _ { k } \mathrm { ~ .

~ }$

3.13 考虑一个连续时间线性时不变系统，其频率响应是

$$
H ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { \infty } h ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t = { \frac { \sin ( 4 \omega ) } { \omega } }
$$

若输入至该系统的信号是一个周期信号 ${ \pmb x } ( t )$ ，即

$$
x ( t ) = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant t < 4 } \\
 { - 1 , } & { 4 \leqslant t < 8 } \end{array} \right.

$$

周期 $\pmb { T } = \pmb { 8 }$ ，求系统的输出 $y ( t )$

3.14 当一个频率响应为 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 的线性时不变系统，其输入为如下冲激串时，

$$
x [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - 4 k ]
$$

其输出为

$$
y [ n ] = \cos \left( { \frac { 5 \pi } { 2 } } n + { \frac { \pi } { 4 } } \right)
$$

求 $H ( \mathrm { { e } } ^ { \mathrm { { j } } k \pi / 2 } )$ 在 $k = 0 , 1$ ，2和3时的值。

3.15 考虑一个连续时间理想低通滤波器S，其频率响应是

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \left| \omega \right| \leqslant 1 0 0 } \\
 { 0 , } & { \left| \omega \right| > 1 0 0 } \end{array} \right.

$$

当该滤波器的输入是基波周期 $T = \pi / 6$ 且傅里叶级数系数为 ${ \pmb a } _ { k }$ 的信号 ${ \boldsymbol { x } } ( t )$ 时，发现有

$$
x ( t ) { \overset { S } { \longrightarrow } } y ( t ) = x ( t )
$$

试问什么k值才能保证 $a _ { k } = 0 \mathrm { ? }$

3.16 对于下列周期输入，求示于图P3.16的滤波器的输出：

$$
x _ { 1 } \left[ n \right] = ( { \mathbf { \Gamma } } - 1 ) ^ { n }
$$

$$
x _ { 2 } \left[ n \right] = 1 + \sin ( \frac { 3 \pi } { 8 } n + \frac { \pi } { 4 } )
$$

$$
x _ { 3 } \left[ n \right] ~ = ~ \sum _ { k = - \infty } ^ { \infty } \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n - 4 k } u \left[ n - 4 k \right]
$$

3.17 有三个连续时间系统 $s _ { 1 } ,

17 有三个连续时间系统 $s _ { 1 } , s _ { 2 }$ 和 $S _ { 3 }$ ，它们对复指数输入 $\mathbf { e } ^ { \mathrm { j } \mathsf { s } _ { t } }$ 的响应分别给出如下：

$$
\begin{array} { r l } & { S _ { 1 } : \mathrm { e } ^ { \mathrm { i } 5 t } \longrightarrow t \mathrm { e } ^ { \mathrm { i } 5 t } } \\
 & { S _ { 2 } : \mathrm { e } ^ { \mathrm { i } 5 t } \longrightarrow \mathrm { e } ^ { \mathrm { j } 5 ( t - 1 ) } } \\
 & { S _ { 3 } : \mathrm { e } ^ { \mathrm { j } 5 t } \longrightarrow \cos ( 5 t ) } \end{array}
$$

对每一系统，确定根据所给出的信息能否充分肯定地得出该系统不是线性时不变的结论？

---

## 第 184 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathsf { e } ^ { - t } , \qquad - 1 < t < 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { S _ { 1 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow \mathrm { e } ^ { \mathrm { j } \pi n / 2 } u [ n ] } \\
 { S _ { 2 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow \mathrm { e } ^ { \mathrm { j } 3 \pi n / 2 } } \\
 { S _ { 3 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow 2 \mathrm { e } ^ { \mathrm { j } 5 \pi n / 2 } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P3.16
Context: 161 3.18 有三个离散时间系统 $s _ { 1 } , s _ { 2 }$ 和 $s _ { \scriptscriptstyle 3 }$ ，它们对复指数输入 $\mathbf { e } ^ { \mathrm { i } \pi \nu 2 }$ 的响应分别给出如下：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P3.19
Context: (c) 若 ${ \pmb x } ( t ) = \sin ( { t } )$ ，求输出 $\boldsymbol { y } ( t )$ 0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { \sin \pi t , } & { 0 \leqslant t \leqslant 2 } \\
 { 0 , } & { 2 < t \leqslant 4 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = 0 } ^ { \infty } A _ { k } \cos ( w _ { k } t + \phi _ { k } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P3.20
Context: 基本题

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 1 } = a _ { - 1 } ^ { * } = \mathrm { j } , \quad a _ { 5 } = a _ { - 5 } = 2
$$

图 P3.16

3.18 有三个离散时间系统 $s _ { 1 } , s _ { 2 }$ 和 $s _ { \scriptscriptstyle 3 }$ ，它们对复指数输入 $\mathbf { e } ^ { \mathrm { i } \pi \nu 2 }$ 的响应分别给出如下：

$$
\begin{array} { l } { S _ { 1 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow \mathrm { e } ^ { \mathrm { j } \pi n / 2 } u [ n ] } \\
 { S _ { 2 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow \mathrm { e } ^ { \mathrm { j } 3 \pi n / 2 } } \\
 { S _ { 3 } : \mathrm { e } ^ { \mathrm { j } \pi n / 2 } \longrightarrow 2 \mathrm { e } ^ { \mathrm { j } 5 \pi n / 2 } } \end{array}
$$

对每一系统，确定根据所给出的信息能否充分肯定地得出该系统不是线性时不变的结论？

3.19 由图P3.

3.19 由图P3.19所示的RL电路实现的因果线性时不变系统，电流源输出电流为输入x(t)，系统的输出是流经电感线圈的电流γ(t)。

(a) 求关联 x(t)和 y(t)的微分方程。

(b) 求系统对输入为 ${ \pmb x } ( \pmb t ) = { \mathbf e } ^ { \mathrm { i } \omega t }$ 的系统频率响应。

(c) 若 ${ \pmb x } ( t ) = \cos ( t )$ ，求输出 y(t)。

3.20 由图P3.20所示的RLC 电路实现的因果线性时不变系统，x(t)为输入电压，跨于电容器上的电压取为该系统的输出 y(t)。

(a) 求关联 x(t)和 y(t)的微分方程。

(b) 求系统对输入为 $\pmb { x } ( t ) = \mathbf { e } ^ { \mathrm { i } \omega t }$ 的系统频率响应。

(c) 若 ${ \pmb x } ( t ) = \sin ( { t } )$ ，求输出 $\boldsymbol { y } ( t )$ 0

图 P3.19

图 P3.20

基本题

3.

19

图 P3.20

基本题

3.21 有一个连续时间周期信号x(t)是实值信号，其基波周期T=8，x(t)的非零傅里叶级数系数为

$$
a _ { 1 } = a _ { - 1 } ^ { * } = \mathrm { j } , \quad a _ { 5 } = a _ { - 5 } = 2
$$

试将 x(t)表示为如下形式：

$$
x ( t ) = \sum _ { k = 0 } ^ { \infty } A _ { k } \cos ( w _ { k } t + \phi _ { k } )
$$

3.22 求下面信号的傅里叶级数表示：

(a) 示于图 P3.22(a)至图 P3.22(f)的每一个 x(t)。

(b) x(t)的周期为2，且

$$
x ( t ) = \mathsf { e } ^ { - t } , \qquad - 1 < t < 1
$$

(c) x(t)的周期为4，且

$$
x ( t ) = \left\{ \begin{array} { l l } { \sin \pi t , } & { 0 \leqslant t \leqslant 2 } \\
 { 0 ,

} & { 0 \leqslant t \leqslant 2 } \\
 { 0 , } & { 2 < t \leqslant 4 } \end{array} \right.
$$

---

## 第 185 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = A _ { 0 } + \sum _ { k = 1 } ^ { \infty } A _ { k } \sin ( \omega _ { k } n + \phi _ { k } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ { \begin{array} { l l } { t , } & { 0 \leqslant t \leqslant 1 } \\
 { 2 - t , } & { 1 \leqslant t \leqslant 2 } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { 0 } = 2 , \quad a _ { 2 } = a _ { - 2 } ^ { * } = 2 \mathrm { e } ^ { \mathrm { j } \pi / 6 } , \quad a _ { 4 } = a _ { - 4 } ^ { * } = \mathrm { e } ^ { \mathrm { j } \frac { \pi } { 3 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \left\{ \begin{array} { l l } { 2 , } & { k = 0 } \\
 { \operatorname { j } ( { \frac { 1 } { 2 } } ) ^ { \left| k \right| } , } & { { \mathfrak { H } } ( 4 ) ^ { \left| \sharp \right| } } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { x ( t ) = \cos ( 4 \pi t ) } \\
 { y ( t ) = \sin ( 4 \pi t ) } \\
 { z ( t ) = x ( t ) y ( t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b) 求 y(t)的傅里叶级数系数。 (c)利用(a)和(b)的结果，按照连续时间傅里叶级数的相乘性质，

[图像描述] part02_dceba4f6837af064c5ca552a446e7205d0338f16b20b71ac405e9b299bbd2b18.jpg

多行波形分解示意，含锯齿波、三角波及其离散冲激与阶梯近似。

3.23 给出下面周期为4的各连续时间信号的傅里叶级数系数，求每一个$x ( t )$ 信号：

(a) $a _ { k } = \left\{ { \begin{array} { l } { 0 , } \\
 { ( { \bf j } ) ^ { k } \ { \frac { \sin k \pi / 4 } { k \pi } } , } \end{array} } \right.$ 其他 k=0

(b) $a _ { k } = \left( \begin{array} { l } { - 1 } \end{array} \right) ^ { k } \frac { \sin { k \pi } / 8 } { 2 k \pi } , \quad a _ { 0 } = \frac { 1 } { 1 6 }$

$a _ { k } = { \displaystyle \int _ { 0 } ^ { \mathrm { j } k } }$ |k| <3(c)其他

$a _ { k } = { \left\{ \begin{array} { l l } { 1 , } & { k } \\
 { 2 , } & { k } \end{array} \right.

}$ 为偶数(d)为奇数

3.24 令

$$
x ( t ) = \left\{ { \begin{array} { l l } { t , } & { 0 \leqslant t \leqslant 1 } \\
 { 2 - t , } & { 1 \leqslant t \leqslant 2 } \end{array} } \right.

$$

是一个基波周期 $T = 2$ 的周期信号，傅里叶系数为 ${ \pmb a } _ { k }$ C

(a) 求 ${ \pmb a } _ { 0 } \mathrm {  ~ c ~ }$

(b) 求 $\mathbf { d } \pmb { x } ( \pmb { t } ) / \mathbf { d } \pmb { t }$ 的傅里叶级数表示。

(c)利用(b)的结果和连续时间傅里叶级数的微分性质求 x(t)的傅里叶级数系数。

3.25 下面三个连续时间周期信号的基波周期 $T = 1 / 2$

$$
\begin{array} { l } { x ( t ) = \cos ( 4 \pi t ) } \\
 { y ( t ) = \sin ( 4 \pi t ) } \\
 { z ( t ) = x ( t ) y ( t ) } \end{array}
$$

(a) 求 x(t)的傅里叶级数系数。

(b) 求 y(t)的傅里叶级数系数。

(c)利用(a)和(b)的结果，按照连续时间傅里叶级数的相乘性质，

图 P3.22

求 $z ( t ) = x ( t ) y ( t )$ 的傅里叶级数系数。

(d) 通过直接将z(t)展开成三角函数的形式，求z(t)的傅里叶级数系数，并与(c)的结果进行比较。3.26 设x(t)是一个周期信号，其傅里叶级数系数是

$$
a _ { k } = { \left\{ \begin{array} { l l } { 2 , } & { k = 0 } \\
 { \operatorname { j } ( { \frac { 1 } { 2 } } ) ^ { \left| k \right| } , } & { { \mathfrak { H } } ( 4 ) ^ { \left| \sharp \right| } } \end{array} \right. }
$$

利用傅里叶级数性质回答下列问题：

(a) x(t)是实的吗?

(b) x(t)是偶的吗?

(c) dx(t)/dt 是偶的吗?

(b) x(t)是偶的吗?

(c) dx(t)/dt 是偶的吗?

3.27 有一个实值离散时间周期信号x[n]，基波周期 $N = 5 , x [ n ]$ 的非零傅里叶级数系数是

$$
a _ { 0 } = 2 , \quad a _ { 2 } = a _ { - 2 } ^ { * } = 2 \mathrm { e } ^ { \mathrm { j } \pi / 6 } , \quad a _ { 4 } = a _ { - 4 } ^ { * } = \mathrm { e } ^ { \mathrm { j } \frac { \pi } { 3 } }
$$

试将x[n]表示成如下形式：

$$
x [ n ] = A _ { 0 } + \sum _ { k = 1 } ^ { \infty } A _ { k } \sin ( \omega _ { k } n + \phi _ { k } )
$$

---

## 第 186 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P3.29
Context: (a) ${ a _ { k } } \ = \ \cos \bigg ( \frac { k \pi } { 4 } \bigg ) + \sin \bigg ( \frac { 3 k \pi } { 4 } \bigg )$ (b) $a _ { k } \ = \ \left\{ { \begin{array} { l l } { \sin \left( { \frac { k \pi } { 3 } } \right) , } & { 0 \leqslant k \leqslant 6 } \\
 { 0 , } & { k \in 7 } \end{array} } \right.$ 3.30 考虑下面三个基波周期为6的离散时间信号：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 - \sin { \frac { \pi n } { 4 } } , \qquad 0 \leqslant n \leqslant 3
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 163 3.28 对下面每一个离散时间周期信号，求其傅里叶级数系数，并画出每一组系数 ${ \pmb a } _ { k }$ 的模和相位。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 + \cos \left( { \frac { 2 \pi } { 6 } } n \right) , \qquad y [ n ] = \sin \left( { \frac { 2 \pi } { 6 } } n + { \frac { \pi } { 4 } } \right) , \qquad z [ n ] = x [ n ] y [ n ]
$$

[图像描述] part02_6cdb36a08422afaf685f982913e1eb56734f764e0f734779343334d0efcc5e1d.jpg

多行离散序列s[k]、s[n]及其移位，n从-18至18的分组竖杆。

3.28 对下面每一个离散时间周期信号，求其傅里叶级数系数，并画出每一组系数 ${ \pmb a } _ { k }$ 的模和相位。

(a) 图 P3.28(a)至图 P3.28(c) 中的每一个 x[n]。

(b) $\pmb { x } \big [ \pmb { n } \big ] = \sin \big ( 2 \pi n / 3 \big ) \cos \big ( \pi n / 2 \big )$

(c) ${ \pmb x } [ { \pmb n } ]$ 的周期为4，且有

$$
x [ n ] = 1 - \sin { \frac { \pi n } { 4 } } , \qquad 0 \leqslant n \leqslant 3
$$

(d) $\pmb { x } [ \pmb { n } ]$ 的周期为12，且有

图 P3.28

3.

28

3.29 下面每一种情况都给出了周期为8的某一信号的傅里叶级数系数，求各 $\pmb { x } [ \pmb { n } ]$

(a) ${ a _ { k } } \ = \ \cos \bigg ( \frac { k \pi } { 4 } \bigg ) + \sin \bigg ( \frac { 3 k \pi } { 4 } \bigg )$ (b) $a _ { k } \ = \ \left\{ { \begin{array} { l l } { \sin \left( { \frac { k \pi } { 3 } } \right) , } & { 0 \leqslant k \leqslant 6 } \\
 { 0 , } & { k \in 7 } \end{array} } \right.$

图 P3.29

3.30 考虑下面三个基波周期为6的离散时间信号：

$$
x [ n ] = 1 + \cos \left( { \frac { 2 \pi } { 6 } } n \right) , \qquad y [ n ] = \sin \left( { \frac { 2 \pi } { 6 } } n + { \frac { \pi } { 4 } } \right) ,

\qquad y [ n ] = \sin \left( { \frac { 2 \pi } { 6 } } n + { \frac { \pi } { 4 } } \right) , \qquad z [ n ] = x [ n ] y [ n ]
$$

(a) 求 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶级数系数。

(b) 求 $\gamma [ n ]$ 的傅里叶级数系数。

(c) 利用(a)和(b)的结果，并按照离散时间傅里叶级数的相乘性质，求 ${ \pmb z } [ { \pmb n } ] = { \pmb x } [ { \pmb n } ] { \pmb y } [ { \pmb n } ]$ 的傅里叶级数系数。

(d)通过直接求值，求z[n]的傅里叶级数系数，并将结果与(c)进行比较。

---

## 第 187 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \begin{array} { r l } { ( \mathbf { a } ) ~ x ( t ) ~ = ~ \cos 2 \pi t } & { \ \mathrm { ( } \mathbf { b } ) ~ x ( t ) ~ = ~ \sin 4 \pi t + \cos ( 6 \pi t + \pi ^ { \prime } 4 ) } \end{array} } 
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \left( { \bf { a } } \right) x \left( t \right) = \sum _ { n = - \infty } ^ { + \infty } \delta ( t - n ) } } \\
 { { \displaystyle \left( { \bf { b } } \right) x \left( t \right) = \sum _ { n = - \infty } ^ { + \infty } \left( { { { - 1 } }  ^ { n } } \delta ( t - n ) } } \en\right)d{array} \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \tt e } ^ { - 4 | t | }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = 0 } ^ { 3 } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / 4 ) n }\tag{P3.32-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \left| \omega \right| \geqslant 2 5 0 } \\
 { 0 , } & { \ddag \dag \dag \dag } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } } { \mathrm { d } t } } y ( t ) + 4 y ( t ) = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { 1 } { 4 } } \sum _ { n = 0 } ^ { 3 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 4 ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 3.35 考虑一个连续时间线性时不变系统S，其频率响应是 $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \left| \omega \right| \geqslant 2 5 0 } \\
 { 0 , } & { \ddag \dag \dag \dag } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 7 } \\
 { 0 , } & { 8 \leqslant n \leqslant 9 } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = x [ n ] - x [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P3.32
Context: $$
x [ n ] = \sum _ { k = 0 } ^ { 3 } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / 4 ) n }\tag{P3.32-1}
$$ 在正文中曾提到，求这个傅里叶级数系数的一种办法就是将式(P3.32-1)当成含4个未知数 $( a _ { 0 } , a _ { 1 }$ $\pmb { a } _ { 2 }$ 和 ${ a } _ { 3 } )$ 的一组(4个)线性方程 $( n = 0 , 1 , 2 , 3 )$ 来对待。

[图像描述] part02_b3c6b6b9cc97e7e7f413169f7226939a5ef46d975a9fbe6f22baa9c299b554c3.jpg

周期矩形脉冲s(t)，宽度约1/4周期、高度1，标1/T。

3.31 令

$$
x [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 7 } \\
 { 0 , } & { 8 \leqslant n \leqslant 9 } \end{array} \right. }
$$

是一个基波周期N=10的周期信号，傅里叶级数系数为 $\pmb { a } _ { k }$ ，同时令

$$
g [ n ] = x [ n ] - x [ n - 1 ]
$$

(a) 证明 $\varrho [ n ]$ 的基波周期也为10。

(b) 求 $\pmb { g } [ n ]$ 的傅里叶级数系数。

(c) 利用 $\varrho [ n ]$ 的傅里叶级数系数和表3.2中的一次差分性质求 $a _ { k } , k { \neq } 0 _ { \circ }$

3.32 考虑图 P3.32的信号 x[n]，它是周期的，周期 $N = 4 ,

k { \neq } 0 _ { \circ }$

3.32 考虑图 P3.32的信号 x[n]，它是周期的，周期 $N = 4 ,$ 该信号的离散时间傅里叶级数表示式为

$$
x [ n ] = \sum _ { k = 0 } ^ { 3 } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / 4 ) n }\tag{P3.32-1}
$$

图 P3.32

在正文中曾提到，求这个傅里叶级数系数的一种办法就是将式(P3.32-1)当成含4个未知数 $( a _ { 0 } , a _ { 1 }$ $\pmb { a } _ { 2 }$ 和 ${ a } _ { 3 } )$ 的一组(4个)线性方程 $( n = 0 , 1 , 2 , 3 )$ 来对待。

(a)明确写出这4个方程，并用任何标准方法直接解这4个联立方程组，以求得该4个未知数(首先一定要将上面的复指数化简成最简形式)。

（b）利用离散时间傅里叶级数分析公式

$$
a _ { k } = { \frac { 1 } { 4 } } \sum _ { n = 0 } ^ { 3 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / 4 ) n }
$$

直接计算 $\pmb { a } _ { k }$ ，并验证你的答案。

3.33 考虑一个因果连续时间线性时不变系统，其输入 ${ \boldsymbol { x } } ( t )$ 和输出y(t)由下列微分方程所关联：

$$
{ \frac { \mathrm { d } } { \mathrm { d } t } } y ( t ) + 4 y ( t ) = x ( t )
$$

在下面两种输入下，求输出 $y ( t )$ 的傅里叶级数表示：

$$
{ \begin{array} { r l } { ( \mathbf { a } ) ~ x ( t ) ~ = ~ \cos 2 \pi t } & { \ \mathrm { ( } \mathbf { b } ) ~ x ( t ) ~ = ~ \sin 4 \pi t + \cos ( 6 \pi t + \pi ^ { \prime } 4 ) } \end{array} } 
$$

3.

34 考虑一个连续时间线性时不变系统，其单位冲激响应为

$$
h ( t ) = { \tt e } ^ { - 4 | t | }
$$

对下列各输入情况下，求输出 $\boldsymbol { y } ( t )$ 的傅里叶级数表示：

$$
\begin{array} { l } { { \displaystyle \left( { \bf { a } } \right) x \left( t \right) = \sum _ { n = - \infty } ^ { + \infty } \delta ( t - n ) } } \\
 { { \displaystyle \left( { \bf { b } } \right) x \left( t \right) = \sum _ { n = - \infty } ^ { + \infty } \left( { { { - 1 } }  ^ { n } } \delta ( t - n ) } } \en\right)d{array} \end{array}
$$

(c) x(t)为如图 P3.34 所示的周期性方波。

3.35 考虑一个连续时间线性时不变系统S，其频率响应是

34 所示的周期性方波。

3.35 考虑一个连续时间线性时不变系统S，其频率响应是



$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \left| \omega \right| \geqslant 2 5 0 } \\
 { 0 , } & { \ddag \dag \dag \dag } \end{array} \right.
$$

图 P3.34

当输入到该系统的信号 ${ \pmb x } ( t )$ 的基波周期 $T = \pi / 7$ ，傅里叶级数系数为 ${ \pmb a } _ { k }$ 时，发现输 $\ ! \Psi ( t ) = x ( t )$ 。问对于什么样的k值，才有 $\pmb { a } _ { k } = 0 ?$

---

## 第 188 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \pmb x } \big ( 3 t - 1 \big )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 2 } \\
 { - 1 , } & { - 2 \leqslant n \leqslant - 1 } \\
 { 0 , } & { \Re { \mathrm { 4 } } \# } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \left\{ \begin{array} { l l } { 1 , } & { { \left| \omega \right| } \leqslant { \frac { \pi } { 8 } } } \\
 { 0 , } & { { \frac { \pi } { 8 } } < { \left| \omega \right| } < \pi } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { n = 0 , \pm 1 } \\
 { 0 , } & { n = \pm 2 , \pm 3 } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 4 } } y [ n - 1 ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { | n | }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } \delta [ n - 4 k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathrm { \bf ~ b } ) \ x \big [ n \big ] \ = \ \cos \bigg ( \frac { \pi } { 4 } n \bigg ) + 2 \cos \bigg ( \frac { \pi } { 2 } n \bigg )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t }\tag{P3.43-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \pmb x } \big ( 3 t - 1 \big )
$$

3.36 考虑一个因果离散时间线性时不变系统，其输 $\lambda x [ n ]$ 和输出 $\gamma [ n ]$ 由下列差分方程所关联：

$$
y [ n ] - { \frac { 1 } { 4 } } y [ n - 1 ] = x [ n ]
$$

在下面两种输入下，求输出 $\gamma [ n ]$ 的傅里叶级数表示：

(a) $x [ n ] \ = \ \sin \biggl ( \frac { 3 \pi } { 4 } n \biggr )$

$$
( \mathrm { \bf ~ b } ) \ x \big [ n \big ] \ = \ \cos \bigg ( \frac { \pi } { 4 } n \bigg ) + 2 \cos \bigg ( \frac { \pi } { 2 } n \bigg )
$$

3.

37 考虑一个离散时间线性时不变系统，其单位脉冲响应为

$$
h [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { | n | }
$$

在下面两种输入下，求输出 $\gamma [ n ]$ 的傅里叶级数表示：

(a) $x [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - 4 k ]$

(b) ${ \pmb x } [ { \pmb n } ]$ 是周期的，周期为6，且有

$$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { n = 0 , \pm 1 } \\
 { 0 , } & { n = \pm 2 , \pm 3 } \end{array} } \right.

} & { n = 0 , \pm 1 } \\
 { 0 , } & { n = \pm 2 , \pm 3 } \end{array} } \right.
$$

3.38 考虑一个离散时间线性时不变系统，其单位脉冲响应为

$$
h [ n ] = \left\{ { \begin{array} { l l } { 1 , } & { 0 \leqslant n \leqslant 2 } \\
 { - 1 , } & { - 2 \leqslant n \leqslant - 1 } \\
 { 0 , } & { \Re { \mathrm { 4 } } \# } \end{array} } \right.

$$

已知系统的输入是

$$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } \delta [ n - 4 k ]
$$

求输出 $\gamma [ n ]$ 的傅里叶级数系数。

3.39 考虑一个离散时间线性时不变系统S，其频率响应是

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \left\{ \begin{array} { l l } { 1 , } & { { \left| \omega \right| } \leqslant { \frac { \pi } { 8 } } } \\
 { 0 , } & { { \frac { \pi } { 8 } } < { \left| \omega \right| } < \pi } \end{array} \right. }
$$

试证明：若该系统的输入 $\pmb { x } [ \pmb { n } ]$ 具有周期 $N = 3$ ，则输出 $\gamma [ n ]$ 在每个周期内仅有一个非零傅里叶级数系数。

深入题

3.

深入题

3.40 令x(t)为一个周期信号，基波周期为T，傅里叶级数系数为ak，利用a导出下列各信号的傅里叶级数系数： $T ,$ $\pmb { a } _ { k }$ ${ \pmb a } _ { k }$ (a) $x { \big ( } t - t _ { 0 } { \big ) } \ + x { \big ( } t + t _ { 0 } { \big ) }$ (b) ${ \mathcal { F } } { \nu } \{ { \pmb x } ( t ) \}$ (c) ${ \mathcal { R } } e \{ { \boldsymbol { x } } ( t ) \ \}$ (d) $\frac { \mathrm { d } ^ { 2 } x ( t ) } { \mathrm { d } t ^ { 2 } }$

$$
{ \pmb x } \big ( 3 t - 1 \big )
$$

$$
{ \pmb x } \big ( 3 t - 1 \big )
$$

3.41 关于一个周期为3和傅里叶系数为a的连续时间周期信号，给出下列信息： $\pmb { a } _ { k }$ 1. $a _ { k } = a _ { k + 2 }$ 2.

$a _ { k } = a _ { k + 2 }$ 2. $\mathbf { \Delta } a _ { k } = a _ { - k }$ 3. $\int _ { - 0 , 5 } ^ { 0 . 5 } x ( t ) \mathrm { d } t = 1$ 4. $\int _ { 1 } ^ { 2 } x ( t ) \mathrm { d } t = 2$ 试确定 ${ \pmb x } ( t )$

3.42 令 x(t)是一个基波周期为 T，傅里叶级数系数为 ak的实值信号。 $T ,$ $\pmb { a } _ { k }$

(a) 证明 ${ \bf { \sigma } } : { { a } _ { k } } = { { a } _ { - k } ^ { * } }$ ，并且 $\pmb { a } _ { 0 }$ 一定为实数。

(b) 证明:若 ${ \pmb x } ( t )$ 为偶函数，则它的傅里叶级数系数一定为实偶函数。

(b) 证明:若 ${ \pmb x } ( t )$ 为偶函数，则它的傅里叶级数系数一定为实偶函数。

(c) 证明:若 ${ \pmb x } ( t )$ 为奇函数，则它的傅里叶级数系数是虚数且为奇函数， ${ { a } _ { 0 } } = 0 _ { \circ }$

(d) 证明 $\bullet \pmb { x } ( t )$ 偶部的傅里叶系数等于 $\mathcal { R } e \{ \pmb { a } _ { k } \}$ 0

(e) 证明 $\mathbf { \sigma } _ { : x } ( \mathbf { \sigma } _ { t } )$ 奇部的傅里叶系数等于 $\mathrm { j } I m \{ a _ { k } \}$ 0

3.43 (a)一个周期为T的连续时间周期信号 ${ \pmb x } ( t )$ ，若在其傅里叶级数表示式

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / T ) t }\tag{P3.

43-1}
$$

中，对全部非零的偶整数k，有 $\pmb { a } _ { k } = 0$ ，则称 ${ \boldsymbol { x } } ( t )$ 是奇谐(odd-harmonic)的。

---

## 第 189 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = 4 ( a _ { 0 } + d _ { 0 } ) + 2 \sum _ { k = 1 } ^ { \infty } \biggl \{ \left[ B _ { k } + \frac { 1 } { 2 } E _ { k } \right] \cos \left( \frac { 2 \pi k t } { 3 } \right) + F _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } , \quad y ( t ) = \sum _ { k = - \infty } ^ { + \infty } b _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{P3.46-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
O d \{ x ( t ) \} = \sum _ { k = - \infty } ^ { + \infty } \beta _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } [ B _ { k } \cos k \omega _ { 0 } t - C _ { k } \sin k \omega _ { 0 } t ]\tag{P3.45-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = - x \left( t + { \frac { T } { 2 } } \right)\tag{P3.43-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathcal { Z } \mathcal { V } \{ x ( t ) \} = \sum _ { k = - \infty } ^ { + \infty } \alpha _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } \biggl [ B _ { k } \cos \left( \frac { 2 \pi k t } { 3 } \right) - C _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr ] } } \\
 { { \displaystyle z ( t ) = d _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } \biggl [ E _ { k } \cos \left( \frac { 2 \pi k t } { 3 } \right) - F _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr ] } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = t , \qquad 0 < t < 1
$$

(i)证明:若x(t)是奇谐的，则有

$$
x ( t ) = - x \left( t + { \frac { T } { 2 } } \right)\tag{P3.43-2}
$$

(ii)证明:若x(t)满足式(P3.43-2)，则它是奇谐的。

(b)假设x(t)是一个周期为2的奇谐周期信号，且有

$$
x ( t ) = t , \qquad 0 < t < 1
$$

画出x(t)并求出它的傅里叶级数系数。

(c)类似地，可以把在式(P3.43-1)中，当k为奇数时 $\pmb { a } _ { k } = 0$ 的函数定义为偶谐信号。试问，T可能是这种信号的基波周期吗？试陈述理由。

(d)更一般的情况是证明:若出现下面两种情况之一，则T是式(P3.43-1)中x(t)的基波周期：

(1) ${ \pmb a } _ { 1 }$ 或 ${ \pmb { a } } _ { - 1 }$ 为非零。

(2)存在两个没有公共因子的整数k和l，使 $\pmb { a } _ { k }$ 和 $\pmb { a } _ { l }$ 都是非零的。

3.44 假设关于信号x(t)给出如下信息：

1. x(t)是实信号。

2.x(t)是周期的，周期T为6，傅里叶系数为 $\pmb { a } _ { k }$

3. 对于k=0和 $k > 2$ ，有 $\pmb { a } _ { k } = \pmb { 0 }$

4. $x ( t ) = - x \big ( t - 3 \big )$

5. $\frac { 1 } { 6 } \int _ { - 3 } ^ { 3 } \mid x ( t ) \mid ^ { 2 } \mathrm { d } t = \frac { 1 } { 2 } \circ$

6. ${ \pmb a } _ { 1 }$ 是正实数。

证明 $: x ( t ) = A \cos ( B t + C )$ ，并求常数A，B和 $C _ { \circ }$

3.45设 ${ \pmb x } ( t )$ 是一实周期信号，其正弦-余弦形式[见式(3.

45设 ${ \pmb x } ( t )$ 是一实周期信号，其正弦-余弦形式[见式(3.32)]的傅里叶级数表示为

$$
x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } [ B _ { k } \cos k \omega _ { 0 } t - C _ { k } \sin k \omega _ { 0 } t ]\tag{P3.45-1}
$$

(a) 求 $x ( t )$ 的偶部和奇部的指数形式的傅里叶级数表示；也就是利用式(P3.

45-1}
$$

(a) 求 $x ( t )$ 的偶部和奇部的指数形式的傅里叶级数表示；也就是利用式(P3.45-1)的系数求下列两式中的 $\alpha _ { k }$ 和 $\beta _ { k }$ …

$$
\mathcal { Z } \mathcal { V } \{ x ( t ) \} = \sum _ { k = - \infty } ^ { + \infty } \alpha _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

$$
O d \{ x ( t ) \} = \sum _ { k = - \infty } ^ { + \infty } \beta _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }
$$

(b) 在(a)中 $\pmb { \alpha } _ { k }$ 和α-k之间是什么关系？ $\beta _ { k }$ 和 $\beta$ 之间是什么关系？

(c) 假设信号 ${ \boldsymbol { x } } ( t )$ 和z(t)如图P3.45所示，它的正弦-余弦形式的级数表示式为

$$
\begin{array} { l } { { \displaystyle x ( t ) = a _ {

45所示，它的正弦-余弦形式的级数表示式为

$$
\begin{array} { l } { { \displaystyle x ( t ) = a _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } \biggl [ B _ { k } \cos \left( \frac { 2 \pi k t } { 3 } \right) - C _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr ] } } \\
 { { \displaystyle z ( t ) = d _ { 0 } + 2 \sum _ { k = 1 } ^ { \infty } \biggl [ E _ { k } \cos \left( \frac { 2 \pi k t } { 3 } \right) - F _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr ] } } \end{array}
$$

试画出信号

$$
y ( t ) = 4 ( a _ { 0 } + d _ { 0 } ) + 2 \sum _ { k = 1 } ^ { \infty } \biggl \{ \left[ B _ { k } + \frac { 1 } { 2 } E _ { k } \right] \cos \left( \frac { 2 \pi k t } { 3 }

\{ \left[ B _ { k } + \frac { 1 } { 2 } E _ { k } \right] \cos \left( \frac { 2 \pi k t } { 3 } \right) + F _ { k } \sin \left( \frac { 2 \pi k t } { 3 } \right) \biggr \}
$$

3.46 在本题中，要导出连续时间傅里叶级数的两个重要性质：相乘性质和帕斯瓦尔定理。令 ${ \pmb x } ( t )$ 和 $y ( t )$ 是两个周期为 $T _ { 0 }$ 的连续时间周期信号，其傅里叶级数表示为

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t } , \quad y ( t ) = \sum _ { k = - \infty } ^ { + \infty } b _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{P3.46-1}
$$

(a) 证明信号
