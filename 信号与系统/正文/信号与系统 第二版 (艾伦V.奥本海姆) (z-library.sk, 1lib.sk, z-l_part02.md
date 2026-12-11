# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 2/14 部分

---

## 第 55 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { \mathrm { t } } ( t - t _ { 0 } ) = \sin { \left[ x _ { \mathrm { 1 } } \left( t - t _ { 0 } \right) \right] }\tag{1.118}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = n x [ n ]\tag{1.119}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) = x _ { 1 } ( t - t _ { 0 } )\tag{1.116}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } ( t ) = \sin \bigl [ x _ { 1 } ( t ) \bigr ]\tag{1.115}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( 2 t )\tag{1.120}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 2 } ( t ) = \sin \left[ x _ { 2 } ( t ) \right] = \sin \left[ x _ { 1 } \left( t - t _ { 0 } \right) \right]\tag{1.117}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sin \left[ x ( t ) \right]\tag{1.114}
$$

例1.14 考虑一个连续时间系统，定义如下：

$$
y ( t ) = \sin \left[ x ( t ) \right]\tag{1.114}
$$

为了确认这个系统是时不变的，就必须判定对于任何输入和任何时移 $t _ { 0 }$ ，时不变性是否成立。为此，令 ${ \pmb x } _ { 1 } ( t )$ 是系统的任一输入，并令

$$
y _ { 1 } ( t ) = \sin \bigl [ x _ { 1 } ( t ) \bigr ]\tag{1.115}
$$

是其相应的输出。然后，考虑将 ${ \pmb x } _ { 1 } ( t )$ 时移作为第二个输入：

$$
x _ { 2 } ( t ) = x _ { 1 } ( t - t _ { 0 } )\tag{1.116}
$$

对于这个输入的输出是

$$
y _ { 2 } ( t ) = \sin \left[ x _ { 2 } ( t ) \right] = \sin \left[ x _ { 1 } \left( t - t _ { 0 } \right) \right]\tag{1.117}
$$

类似地，根据式(1.

117}
$$

类似地，根据式(1.115)有

$$
y _ { \mathrm { t } } ( t - t _ { 0 } ) = \sin { \left[ x _ { \mathrm { 1 } } \left( t - t _ { 0 } \right) \right] }\tag{1.118}
$$

比较式(1.117)和式(1.118)，就可以得到 $y _ { 2 } ( t ) = y _ { 1 } ( t - t _ { 0 } )$ ，因此这个系统是时不变的。

例1.15 作为第二个例子，考虑如下离散时间系统：

$$
y [ n ] = n x [ n ]\tag{1.119}
$$

这是一个时变系统，采用上面例子那样的正规步骤就能证明它(见习题1.28)。然而，当怀疑一个系统是时变的时，通常采用的办法是找一个反例，也就是根据直观认识，找一个输入信号使时不变的条件不成立。特别是这个例子的系统代表的是一个具有时变增益的系统。

特别是这个例子的系统代表的是一个具有时变增益的系统。例如，若已知当前的输入值是1，不知道当前的时刻，就不能确定当前的输出是多少。

那么，考虑输入信号 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right] = \delta \left[ { \pmb n } \right]$ ，输出 $\scriptstyle y _ { 1 } \left[ n \right]$ 就恒为0(因为 $\pmb { n } \pmb { \delta } \big [ \pmb { n } \big ] = \pmb { 0 } )$ ，然而当输入$x _ { 2 } { \left[ \pmb { n } \right] } = \delta { \left[ \pmb { n } - 1 \right] }$ 时，输出 $y _ { 2 } \left[ n \right] = n \delta \left[ n - 1 \right] = \delta \left[ n - 1 \right]$ 。

因此，当 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 是 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 的时移时，$y _ { 2 } \left[ n \right]$ 并不是 $\scriptstyle y _ { 1 } [ n ]$ 的时移。

上面这个例子，由于系统有一个时变的增益，其结果就是一个时变的系统，而式(1.97)的系统有一个常数的增益，它就是时不变的，由式(1.91)至式(1.104)所给出的系统都是时不变系统的例子，下面再给出一个时变系统的例子。

例1.16 考虑这个系统

$$
y ( t ) = x ( 2 t )\tag{1.120}
$$

这个系统代表一个时间上的尺度变换，也就是说y(t)是x(t)的时间压缩(压缩因子是2)。直观上看，任何在输入上的时移都会受到一个因子2的压缩。这样一来这个系统就不是时不变的。

直观上看，任何在输入上的时移都会受到一个因子2的压缩。这样一来这个系统就不是时不变的。为了用一个反例来说明这一点，考虑输入 ${ \pmb x } _ { 1 } ( t )$ ，如图1.47(a)所示，结果输出 $y _ { 1 } \left( t \right)$ 如图1.47(b)所示。若将输入时移2，即 $x _ { 2 } ( t ) = x _ { 1 } ( t - 2 )$ ，如图1.47(c)所示，所得到的输出 $\ y _ { 2 } ( t ) = x _ { 2 } ( 2 t )$ 如图 1.47(d)所示 $^ \circ$ 比较图 1.47(d)和图1.47(e)，可见 $y _ { 2 } \left( t \right) \neq y _ { 1 } \left( t - 2 \right)$ ，所以这个系统不是时不变的。事实上， $y _ { 2 } ( t ) = y _ { 1 } ( t - 1 )$ ，由于系统所产生的时间压缩，输出的时移仅有时不变时应该有的一半大。

1.6.

1.6.6 线性

线性系统(连续时间或离散时间)具有的一个很重要的性质就是叠加性质，即：如果某一个输入是由几个信号的加权和组成的，那么输出也就是系统对这组信号中每一个的响应的加权和。更准确地说，令 $y _ { 1 } ( t )$ 是一个连续时间系统对输入 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应，而 $y _ { 2 } \left( t \right)$ 是对应于输入 ${ \pmb x } _ { 2 } \left( t \right)$ 的输出，那么一个线性系统就应该有：

---

## 第 56 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: t )$ 是一个连续时间系统对输入 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应，而 $y _ { 2 } \left( t \right)$ 是对应于输入 ${ \pmb x } _ { 2 } \left( t \right)$ 的输出，那么一个线性系统就应该有： (a) (b) (d) ![](images/part01_14f534910c087f59f34cef2058e57ed4be652e26

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e) 图1.47（a)例1.16 中的系统输入 ${ \pmb x } _ { 1 } \left( t \right) ; \left( { \bf b } \right)$ 对应于 ${ \pmb x } _ { 1 } ( t )$ 的输出 $y _ { 1 } \left( t \right) ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a x _ { 1 } [ n ] + b x _ { 2 } [ n ]  a y _ { 1 } [ n ] + b y _ { 2 } [ n ]\tag{1.122}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
0 = 0 \cdot x [ n ] \to 0 \cdot y [ n ] = 0\tag{1.125}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k } a _ { k } y _ { k } [ n ] = a _ { 1 } y _ { 1 } [ n ] + a _ { 2 } y _ { 2 } [ n ] + a _ { 3 } y _ { 3 } [ n ] + \cdot \cdot \cdot\tag{1.124}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: cda1df6e797e6ed290a7d9b2fdd07f187ad200fa4f9932cb4b224.jpg) (a) (b) (d) (e) 图1.47（a)例1.16 中的系统输入 ${ \pmb x } _ { 1 } \left( t \right) ; \left( { \bf b } \right)$ 对应于 ${ \pmb x } _ { 1 } ( t )$ 的输出 $y _ { 1 } \left( t \righ

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a x _ { 1 } ( t ) + b x _ { 2 } ( t )  a y _ { 1 } ( t ) + b y _ { 2 } ( t )\tag{1.121}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k } a _ { k } x _ { k } [ n ] = a _ { 1 } x _ { 1 } [ n ] + a _ { 2 } x _ { 2 } [ n ] + a _ { 3 } x _ { 3 } [ n ] + \cdots\tag{1.123}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 输入 ${ \pmb x } _ { 2 } \left( t \right)$ 的输出，那么一个线性系统就应该有： (a) (b) (d) (e) 图1.47（a)例1.16 中的系统输入 ${ \pmb x } _ { 1 } \left( t \right)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = t x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 33

[图像描述] part01_c23a514de38a6c37952d3d8afba1a8dd6bcbc92b4eb45545d23066b5fa061bc8.jpg

矩形脉冲x₂(t)=x₁(t-2)，t=0至4高度1的方脉冲。

\left( { \bf b } \right)$ 对应于 ${ \pmb x } _ { 1 } ( t )$ 的输出 $y _ { 1 } \left( t \right) ; \left( \mathbf { c } \right)$ 经移位的输人 ${ \boldsymbol { \mathscr { x } } } _ { 2 } \left( t \right) = { \boldsymbol { \mathscr { x } } } _ { 1 } \left( t - 2 \right)$ ;(d) 对应于 $\dot { { \bf x } } _ { 2 } \left( t \right)$ 的输出 $y _ { 2 } \left( \ t \right) ;

(d) 对应于 $\dot { { \bf x } } _ { 2 } \left( t \right)$ 的输出 $y _ { 2 } \left( \ t \right) ; \left( \mathbf { e } \right)$ 移位信号 ${ \boldsymbol { y } } _ { 1 } \left( { \boldsymbol { 
Context: 1. $y _ { 1 } ( t ) + y _ { 2 } ( t )$ 是对 ${ \pmb x } _ { 1 } ( { \pmb t } ) + { \pmb x } _ { 2 } ( { \pmb t } )$ 的响应；

(a)

(b)



(d)

(e)
图1.47（a)例1.16 中的系统输入 ${ \pmb x } _ { 1 } \left( t \right) ; \left( { \bf b } \right)$ 对应于 ${ \pmb x } _ { 1 } ( t )$ 的输出 $y _ { 1 } \left( t \right) ; \left( \mathbf { c } \right)$ 经移位的输人 ${ \boldsymbol { \mathscr { x } } } _ { 2 } \left( t \right) = { \boldsymbol { \mathscr { x } } } _ { 1 } \left( t - 2 \right)$ ;(d) 对应于 $\dot { { \bf x } } _ { 2 } \left( t \right)$ 的输出 $y _ { 2 } \left( \ t \right) ; \left( \mathbf { e } \right)$ 移位信号 ${ \boldsymbol { y } } _ { 1 } \left( { \boldsymbol { t } } - 2 \right)$ 。注意 ${ } ; y _ { 2 } \left( t \right) \ne y _ { 1 } \left( t - 2 \right)$ ，说明该系统不是时不变的

1.

$y _ { 1 } ( t ) + y _ { 2 } ( t )$ 是对 ${ \pmb x } _ { 1 } ( { \pmb t } ) + { \pmb x } _ { 2 } ( { \pmb t } )$ 的响应；

2. $\pmb { a } \pmb { y } _ { 1 } ( \pmb { t } )$ 是对 $\pmb { a x } _ { 1 } \left( t \right)$ 的响应，此处a为任意复常数。

上面的第一个性质称为可加性(additivity);而第二个则称为比例性(scaling)或齐次性(homo-geneity)。虽然以上都是用连续时间信号来对线性系统下的定义，但对离散时间情况也同样适用。前面所举的式(1.91)至式(1.100)、式(1.102)到式(1.104)及式(1.119)所代表的系统都是线性的;而由式(1.101)和式(1.114)所定义的系统都是非线性的。应该注意的是，一个系统可以是线性的，而不必是时不变的，像式(1.

101)和式(1.114)所定义的系统都是非线性的。应该注意的是，一个系统可以是线性的，而不必是时不变的，像式(1.119)的系统就是一例；同样，系统是时不变的却不一定是线性的，如式(1.101)和式(1.114)所代表的系统就属于这一类。

把定义一个线性系统的两个性质结合在一起，可以简单地写成：

连续时间：

$$
a x _ { 1 } ( t ) + b x _ { 2 } ( t )  a y _ { 1 } ( t ) + b y _ { 2 } ( t )\tag{1.121}
$$

离散时间：

$$
a x _ { 1 } [ n ] + b x _ { 2 } [ n ]  a y _ { 1 } [ n ] + b y _ { 2 } [ n ]\tag{1.122}
$$

其中a和b是任何复常数。而且，从线性的定义中可直接证明出：如果 ${ \pmb x } _ { k } [ { \pmb n } ]$ ，k=1,2,3，…是某一个离散时间线性系统的一组输入，其相应的输出为 $y _ { k } [ n ] ,

2,3，…是某一个离散时间线性系统的一组输入，其相应的输出为 $y _ { k } [ n ] , k = 1 , 2 , 3 , \cdots$ ，那么对这一组输入的线性组合

$$
x [ n ] = \sum _ { k } a _ { k } x _ { k } [ n ] = a _ { 1 } x _ { 1 } [ n ] + a _ { 2 } x _ { 2 } [ n ] + a _ { 3 } x _ { 3 } [ n ] + \cdots\tag{1.123}
$$

的响应就是

$$
y [ n ] = \sum _ { k } a _ { k } y _ { k } [ n ] = a _ { 1 } y _ { 1 } [ n ] + a _ { 2 } y _ { 2 } [ n ] + a _ { 3 } y _ { 3 } [ n ] + \cdot \cdot \cdot\tag{1.124}
$$

这个很重要的事实就称为叠加性质(superposition property)，对连续时间和离散时间线性系统都成立。

124}
$$

这个很重要的事实就称为叠加性质(superposition property)，对连续时间和离散时间线性系统都成立。

对于线性系统来说，叠加性质的一个直接结果就是：对于所有的时间都为零的输入，其输出也恒为零，即零输入产生零输出。例如，若有一个系统 ${ \pmb x } [ { \pmb n } ]  { \pmb y } [ { \pmb n } ]$ ，那么根据齐次性应有

$$
0 = 0 \cdot x [ n ] \to 0 \cdot y [ n ] = 0\tag{1.125}
$$

下面这些例子用来说明如何根据线性的定义来检验一个系统的线性性质。

例1.17 考虑一个系统 S，其输入x(t)和输出 $\boldsymbol { y } ( t )$ 的关系为

$$
y ( t ) = t x ( t )
$$

---

## 第 57 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } [ n ] = r [ n ]\tag{1.128}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] = r [ n ] + \mathrm { j } s [ n ]\tag{1.127}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a y _ { 1 } [ n ] = \mathrm { j } r [ n ]\tag{1.131}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x _ { 1 } ( t )  y _ { 1 } ( t ) = x _ { 1 } ^ { 2 } ( t ) } \\
 { x _ { 2 } ( t )  y _ { 2 } ( t ) = x _ { 2 } ^ { 2 } ( t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 2 } [ n ] = \mathcal { R } e \{ x _ { 2 } [ n ] \} = - s [ n ]\tag{1.130}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { x _ { 1 } ( t )  y _ { 1 } ( t ) = t x _ { 1 } ( t ) } \\
 { x _ { 2 } ( t )  y _ { 2 } ( t ) = t x _ { 2 } ( t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ^ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { x _ { 3 } ( t )  y _ { 3 } ( t ) = x _ { 3 } ^ { 2 } ( t ) } } \\
 { { { } ~ = ~ ( a x _ { 1 } ( t ) + b x _ { 2 } ( t ) ) ^ { 2 } } } \\
 { { { } ~ = ~ a ^ { 2 } x _ { 1 } ^ { 2 } ( t ) + b ^ { 2 } x _ { 2 } ^ { 2 } ( t ) + 2 a b x _ { 1 } ( t ) x _ { 2 } ( t ) } } \\
 { { { } ~ = ~ a ^ { 2 } y _ { 1 } ( t ) + b ^ { 2 } y _ { 2 } ( t ) + 2 a b x _ { 1 } ( t ) x _ { 2 } ( t ) } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \mathcal { R } } e \{ x [ n ] \}\tag{1.126}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \begin{array} { l } { y _ { 3 } ( t ) = t x _ { 3 } ( t ) } \\
 { \qquad = t ( a x _ { 1 } ( t ) + b x _ { 2 } ( t ) ) } \\
 { \qquad = a t x _ { 1 } ( t ) + b t x _ { 2 } ( t ) } \\
 { \qquad = a y _ { 1 } ( t ) + b y _ { 2 } ( t ) } \end{array} }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 3 } ( t ) = a x _ { 1 } ( t ) + b x _ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { x _ { 2 } [ n ] = \mathrm { j } x _ { 1 } [ n ] = \mathrm { j } ( r [ n ] + \mathrm { j } s [ n ] ) } } \\
 { { \mathrm { ~ } } } \\
 { { \mathrm { ~ } = - s [ n ] + \mathrm { j } r [ n ] } } \end{array}\tag{1.129}
$$

为了判断S是否是线性的，我们来考虑如下两个任意输入 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \pmb x } _ { 2 } \left( t \right)$

$$
\begin{array} { r } { x _ { 1 } ( t )  y _ { 1 } ( t ) = t x _ { 1 } ( t ) } \\
 { x _ { 2 } ( t )  y _ { 2 } ( t ) = t x _ { 2 } ( t ) } \end{array}
$$

历 ${ \pmb x } _ { 3 } \left( t \right)$ 是 $x _ { 1 } ( t )$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 的线性组合，即

$$
x _ { 3 } ( t ) = a x _ { 1 } ( t ) + b x _ { 2 } ( t )
$$

其中a和b都是任意常数。

若 ${ \pmb x } _ { 3 } \left( t \right)$ 是S的输入，那么相应的输出可以表示为

$$
{ \begin{array} { l } { y _ { 3 } ( t ) = t x _ { 3 } ( t ) } \\
 { \qquad = t ( a x _ { 1 } ( t ) + b x _ { 2 } ( t ) ) } \\
 { \qquad = a t x _ { 1 } ( t ) + b t x _ { 2 } ( t ) } \\
 { \qquad = a y _ { 1 } ( t ) + b y _ { 2 } ( t ) } \end{array} }
$$

结论就是S是线性的。

例1.18 利用前面例子的相同步骤来检验另一系统S，其输入 ${ \pmb x } ( t )$ 和输出 ${ \boldsymbol { y } } ( t )$ 的关系为

$$
y ( t ) = x ^ { 2 } ( t )
$$

定义 $x _ { 1 } ( t ) , x _ { 2 } ( t )$ 和 ${ \pmb x } _ { 3 } \left( t \right)$ 与上例一样，就有

$$
\begin{array} { r } { x _ { 1 } ( t )  y _ { 1 } ( t ) = x _ { 1

t \right)$ 与上例一样，就有

$$
\begin{array} { r } { x _ { 1 } ( t )  y _ { 1 } ( t ) = x _ { 1 } ^ { 2 } ( t ) } \\
 { x _ { 2 } ( t )  y _ { 2 } ( t ) = x _ { 2 } ^ { 2 } ( t ) } \end{array}
$$

和

$$
\begin{array} { c } { { x _ { 3 } ( t )  y _ { 3 } ( t ) = x _ { 3 } ^ { 2 } ( t ) } } \\
 { { { } ~ = ~ ( a x _ { 1 } ( t ) + b x _ { 2 } ( t ) ) ^ { 2 } } } \\
 { { { } ~ = ~ a ^ { 2 } x _ { 1 } ^ { 2 } ( t ) + b ^ { 2 } x _ { 2 } ^ { 2 } ( t ) + 2 a b x _ { 1 } ( t ) x _ { 2 } ( t ) } } \\
 { { { } ~ = ~ a ^ { 2 } y _ { 1 } ( t ) + b ^ { 2 } y _ { 2 } ( t ) + 2 a b x _ { 1 } ( t ) x _ { 2 } ( t ) } }

y _ { 1 } ( t ) + b ^ { 2 } y _ { 2 } ( t ) + 2 a b x _ { 1 } ( t ) x _ { 2 } ( t ) } } \end{array}
$$

很显然，一旦给定 $x _ { 1 } ( t ) , x _ { 2 } ( t ) , a$ 和 $b , y _ { 3 } ( t )$ 就与 $a y _ { 1 } ( t ) + b y _ { 2 } ( t )$ 不一样了。例如，若 ${ \pmb x } _ { 1 } ( { \pmb t } ) = { \pmb 1 }$ ${ \pmb x } _ { 2 } ( t ) = { \pmb 0 } , { \pmb a } = 2$ 且 $\pmb { b = 0 }$ ，那么 $\begin{array} { r } { y _ { 3 } ( t ) = \left( 2 x _ { 1 } ( t ) \right) ^ { 2 } = 4 , \ \sqrt { \eta } \ 2 y _ { 1 } ( t ) = 2 ( x _ { 1 } ( t ) ) ^ { 2 } = 2 } \end{array}$ 。结论就是系统S不是线性的。

例1.

结论就是系统S不是线性的。

例1.19 在检验一个系统的线性时，重要的是要牢记：系统必须同时满足可加性和齐次性，而信号和任何比例常数都可以是复数。为了强调这一重要性，考虑如下系统：

$$
y [ n ] = { \mathcal { R } } e \{ x [ n ] \}\tag{1.126}
$$

如习题1.29所证明的，这个系统是可加的，然而它却不满足齐次性。现在来证明这一点。

$$
x _ { 1 } [ n ] = r [ n ] + \mathrm { j } s [ n ]\tag{1.127}
$$

是一个实部为 $r [ n ]$ ，虚部为 $\pmb { s } [ \pmb { n } ]$ 的任意复输入，相应的输出就应是

$$
y _ { 1 } [ n ] = r [ n ]\tag{1.

128}
$$

现在把 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 乘以一个复数 ${ \pmb a } = { \bf j }$ ，也即考虑输入为

$$
\begin{array} { l } { { x _ { 2 } [ n ] = \mathrm { j } x _ { 1 } [ n ] = \mathrm { j } ( r [ n ] + \mathrm { j } s [ n ] ) } } \\
 { { \mathrm { ~ } } } \\
 { { \mathrm { ~ } = - s [ n ] + \mathrm { j } r [ n ] } } \end{array}\tag{1.129}
$$

对应于 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 的输出就是

$$
y _ { 2 } [ n ] = \mathcal { R } e \{ x _ { 2 } [ n ] \} = - s [ n ]\tag{1.130}
$$

它并不等于 $y _ { 1 } \left[ n \right]$ 的比例变换为

$$
a y _ { 1 } [ n ] = \mathrm { j } r [ n ]\tag{1.131}
$$

因此，这个系统违反了齐次性，所以不是线性的。

---

## 第 58 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } [ n ]  y _ { 2 } [ n ] = 2 x _ { 2 } [ n ] + 3 = 9\tag{1.134}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 0 } [ n ] = 3
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图1.48 一种增量线性系统的结构。图中 $\dot { \boldsymbol { y } } _ { 0 } \left[ \boldsymbol { t } \right]$ 是系统的零输入响应
Context: $$
x [ n ] \to 2 x [ n ]
$$ 而零输入响应为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } [ n ] - y _ { 2 } [ n ] = 2 x _ { 1 } [ n ] + 3 - \{ 2 x _ { 2 } [ n ] + 3 \} = 2 \big \{ x _ { 1 } [ n ] - x _ { 2 } [ n ] \big \}\tag{1.136}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ]  y _ { 1 } [ n ] = 2 x _ { 1 } [ n ] + 3 = 7\tag{1.133}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = 2 x [ n ] + 3\tag{1.132}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \to 2 x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 3 } [ n ] = 2 [ x _ { 1 } [ n ] + x _ { 2 } [ n ] ] + 3 = 1 3\tag{1.135}
$$

例1.20 考虑系统为

$$
y [ n ] = 2 x [ n ] + 3\tag{1.132}
$$

可以用几种方法证明这个系统不是线性的 $^ \circ$ 例如，这个系统不满足可加性。若 $\boldsymbol { x } _ { 1 } \left[ \boldsymbol { n } \right] = 2$ $\textstyle { x _ { 2 } } \left[ n \right] = 3$ ，则

$$
x _ { 1 } [ n ]  y _ { 1 } [ n ] = 2 x _ { 1 } [ n ] + 3 = 7\tag{1.133}
$$

$$
x _ { 2 } [ n ]  y _ { 2 } [ n ] = 2 x _ { 2 } [ n ] + 3 = 9\tag{1.

133}
$$

$$
x _ { 2 } [ n ]  y _ { 2 } [ n ] = 2 x _ { 2 } [ n ] + 3 = 9\tag{1.134}
$$

然而，对 ${ \pmb x } _ { 3 } \left[ { \pmb n } \right] = { \pmb x } _ { 1 } \left[ { \pmb n } \right] + { \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 的响应却是

$$
y _ { 3 } [ n ] = 2 [ x _ { 1 } [ n ] + x _ { 2 } [ n ] ] + 3 = 1 3\tag{1.135}
$$

它不等于 $y _ { 1 } \left[ n \right] + y _ { 2 } \left[ n \right] = 1 6 .$ 。另外，因为 $\pmb { x } \big [ \pmb { n } \big ] = 0$ 时 $\gamma [ n ] = 3$ ，它也不满足式(1.125)中给出的线性系统的“零输入时零输出”的性质。

这个例子中的系统是一个非线性系统似乎有些令人吃惊，因为式(1.

这个例子中的系统是一个非线性系统似乎有些令人吃惊，因为式(1.132)明明是一个线性方程；另一方面，如图1.48所示，这个系统的输出可以表示为一个线性系统的输出与另一个等于该系统的零输入响应(zero-input response)的信号之和。对于式(1.132)的系统，这个线性系统是

$$
x [ n ] \to 2 x [ n ]
$$

图1.48 一种增量线性系统的结构。图中 $\dot { \boldsymbol { y } } _ { 0 } \left[ \boldsymbol { t } \right]$ 是系统的零输入响应

而零输入响应为

$$
y _ { 0 } [ n ] = 3
$$

事实上，在连续时间和离散时间系统中大量存在的一类系统可由图1.48来表示，也就是系统的总输出由一个线性系统的响应与一个零输入响应的叠加来组成。正如在习题1.

48来表示，也就是系统的总输出由一个线性系统的响应与一个零输入响应的叠加来组成。正如在习题1.47中所指出的，这样的系统相应于一类增量线性系统(incrementally linear system)，即在连续或离散时间系统中，其响应对输入中的变化是线性的。换句话说，对增量线性系统而言，对任意两个输入的响应的差是两个输入差的线性函数(即可加的且齐次的)。例如，若 $x _ { 1 } \left[ n \right]$ 和 $x _ { 2 } \left[ n \right]$ 是由式(1.132)所表征的系统的两个输入，而 $y _ { 1 } \left[ n \right]$ 和 $y _ { 2 } [ n ]$ 是其对应的输出，那么

$$
y _ { 1 } [ n ] - y _ { 2 } [ n ] = 2 x _ { 1 } [ n ] + 3 - \{ 2 x _ { 2 } [ n ] + 3 \} = 2 \big \{ x _ { 1 } [ n ] - x _ { 2 } [ n ] \big \}\tag{1.136}
$$

1.

136}
$$

1.7 小结

本章讨论了有关连续时间与离散时间信号及系统的一些基本概念，通过几个例子说明了信号与系统的直观形象，又介绍了在全书中将用到的信号与系统的数学表示。具体而言，就是介绍了信号的图解表示和数学表示，并用这些表示讨论了自变量的变换。我们还定义和研究了在连续时间和离散时间情况下的几个基本信号，包括复指数信号、正弦信号、单位冲激和单位阶跃函数等。另外，还研究了连续时间和离散时间信号的周期性概念。

在讨论有关系统的基本概念时，引入了方框图以便于讨论系统间的互联问题，并定义了几个重要的系统性质，其中包括因果性、稳定性、时不变性和线性等性质。

本书的大部分内容都重点关注线性时不变系统，包括连续时间和离散时间系统。

本书的大部分内容都重点关注线性时不变系统，包括连续时间和离散时间系统。这类系统在系统分析和设计中起着特别重要的作用，其原因是由于实际中遇见的很多系统都可以成功地按照线性和时不变性来建模；另外，在后续的各章中将会看到，线性和时不变性可以使我们对该类系统的特性进行深入而详细地研究。

---

## 第 59 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
5 , \ - 2 , \ - 3 { \bf j } , \ \frac { 1 } { 2 } - \ { \mathrm j } \ \frac { \sqrt { 3 } } { 2 } , \ 1 + { \bf j } , \ ( 1 - { \mathrm j } ) ^ { 2 } , \ { \mathrm j } ( 1 \ - { \mathrm j } ) , \ ( 1 \ + { \mathrm j } ) / ( 1 \ - { \mathrm j } ) , \ ( \sqrt { 2 } + { \mathrm j } \ \sqrt { 2 } ) / ( 1 \ + { \mathrm j } \ \sqrt { 3 } ) \ \mathrm { o r c e t } .
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 1 - \sum _ { k = 3 } ^ { \infty } \delta [ n - 1 - k ]
$$

习题

基本题：利用本章中解例题的方式，强调应用概念和方法的技巧。

深入题：深入研究和钻研本章中内容的根本原理和实际内涵。

习题的第一部分属于基本题，答案在书末给出。接下来的两部分分别属于基本题和深入题。最后一部分为数学复习，是在复数运算和代数的基本概念方面给出一些练习题作为复习。

基本题(附答案)

1.1 用笛卡儿坐标形式(x+jy)表示下列复数。12 ejx 2e,e2,e2,e52，2e4,24,2e4,√2e-in4

1.2 用极坐标形式 $( r \mathrm { e } ^ { \mathrm { j } \theta } , ~ - \pi < \theta \leqslant \pi )$ 表示下列复数。

$$
5 , \ - 2 , \ - 3 { \bf j } ,

~ - \pi < \theta \leqslant \pi )$ 表示下列复数。

$$
5 , \ - 2 , \ - 3 { \bf j } , \ \frac { 1 } { 2 } - \ { \mathrm j } \ \frac { \sqrt { 3 } } { 2 } , \ 1 + { \bf j } , \ ( 1 - { \mathrm j } ) ^ { 2 } , \ { \mathrm j } ( 1 \ - { \mathrm j } ) , \ ( 1 \ + { \mathrm j } ) / ( 1 \ - { \mathrm j } ) , \ ( \sqrt { 2 } + { \mathrm j } \ \sqrt { 2 } ) / ( 1 \ + { \mathrm j } \ \sqrt { 3 } ) \ \mathrm { o r c e t } .
$$

1.

$$

1.3 对下列每一个信号求 $P _ { \infty }$ 和 $E _ { \infty }$ (a) $\pmb { x } _ { 1 } ( t ) = \mathbf { e } ^ { - 2 t } \pmb { u } ( t )$ (b) $x _ { 2 } \left( t \right) = \mathrm { e } ^ { \mathrm { j } \left( 2 t + \pi / 4 \right) }$ (c) $\boldsymbol { x } _ { 3 } \left( t \right) = \cos \left( t \right)$ (d) $x _ { 1 } \left[ n \right] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } u { \left[ n \right] }$ (e) $x _ { 2 } \left[ n \right] = \mathrm { e } ^ { \mathrm { j } \left( \pi / 2 n + \pi / 8 \right) }$ (f) $x _ { 3 } \left[ n \right] = \cos { \left( \frac { \pi } { 4 } n \right) }$

1.

4 设 n < -2 和 n >4 时 $\scriptstyle x [ n ] = 0$ ，对以下每个信号确定其值保证为零的n值。(a) $\pmb { x } [ n - 3 ]$ (b) $\pmb { x } [ \pmb { n } + 4 ]$ (c) $x [ { \mathbf { \Gamma } } - n ]$ (d) $x [ - n + 2 ]$ (e) ${ \pmb x } \left[ \ - { \pmb n } - 2 \right]$

1.5 设t <3 时 x(t) =0，确定以下每个信号的值保证为零的t值。 (a) $x ( 1 - t )$ (b) $x { \bigl ( } 1 - t { \bigr ) } + x { \bigl ( } 2 - t { \bigr ) }$ (c) $x ( 1 - t ) x ( 2 - t )$ (d) x(3t) (e) $x ( t / 3 )$

1.6 判断下列信号的周期性。

6 判断下列信号的周期性。 (a) $\pmb { x } _ { 1 } \left( t \right) = 2 \mathbf { e } ^ { \mathrm { j } \left( t + \pi / 4 \right) } \pmb { u } \left( t \right)$ (b) $x _ { 2 } \left[ n \right] = u \left[ n \right] + u \left[ \mathbf { \alpha } - n \right] $ (c) $x _ { 3 } [ n ] \ = \ \sum _ { k = - \infty } ^ { \infty } \ \{ \delta [ n - 4 k ] \ - \delta [ n - 1 - 4 k ] \}$

1.7 对以下每个信号求信号的偶部保证为零的所有自变量值。

7 对以下每个信号求信号的偶部保证为零的所有自变量值。(a) $x _ { 1 } \left[ n \right] = u \left[ n \right] - u \left[ n - 4 \right]$ (b) $x _ { 2 } \left( t \right) = \sin \biggl ( \frac { 1 } { 2 } t \biggr )$ (c) $x _ { 3 } [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } u { \bigl [ } n - 3 { \bigr ] }$ (d) $x _ { 4 } \left( t \right) = { { \mathrm e } ^ { - 5 t } } u \left( t + 2 \right)$

1.

8 将下列信号的实部表示成 $A \mathbf { e } ^ { - a t } \cos \left( \omega t + \phi \right)$ 的形式，其中A，a，ω和φ都是实数，A>0且 $- \pi < \phi \leqslant \pi _ { \mathrm { c } }$ (a) $x _ { 1 } ( t ) = - 2$ (b) $x _ { 2 } \left( t \right) = \sqrt { 2 } \mathrm { e } ^ { \mathrm { j } \pi / 4 } \cos \left( 3 t + 2 \pi \right)$ (c) $x _ { 3 } \left( t \right) = { \mathrm e } ^ { - t } { \sin ( 3 t + \pi ) }$ (d) $x _ { 4 } ( t ) = \mathrm { j e } ^ { ( - 2 + \mathrm { j } 1 0 0 ) t }$

1.9 判断下列信号的周期性。若是周期的，给出它的基波周期。

9 判断下列信号的周期性。若是周期的，给出它的基波周期。 (a) $x _ { 1 } \left( t \right) = \mathrm { j e } ^ { \mathrm { j } 1 0 t }$ (b) $x _ { 2 } ( t ) = \mathbf { e } ^ { ( - 1 + j ) t }$ (c) $\pmb { x } _ { 3 } \left[ \pmb { n } \right] = \mathbf { e } ^ { \mathbf { j } 7 \pmb { \pi } }$ (d) $x _ { 4 } \left[ n \right] = 3 \mathrm { e } ^ { \mathrm { j } 3 \pi ( n + 1 / 2 ) / 5 }$ (e) $x _ { 5 } \left[ n \right] = 3 \mathrm { e } ^ { \mathrm { j } 3 / 5 ( n + 1 / 2 ) }$

1.10 求信号 $x \big ( t \big ) = 2 \cos \big ( 1 0 t + 1 \big ) - \sin \big ( 4 t - 1 \big )$ 的基波周期。

1.

1.11 求信号 $\pmb { x } [ n ] = 1 + \mathrm { e } ^ { \mathrm { i } 4 \pi n / 7 } - \mathrm { e } ^ { \mathrm { i } 2 \pi n / 5 }$ 的基波周期。

1.12 考虑离散时间信号

$$
x [ n ] = 1 - \sum _ { k = 3 } ^ { \infty } \delta [ n - 1 - k ]
$$

试确定整数M和 ${ \mathbf { } } n _ { 0 }$ 的值，以使x[n]可表示为

---

## 第 60 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { S _ { \mathrm { t } } : \qquad y _ { \mathrm { l } } [ n ] = 2 x _ { \mathrm { 1 } } [ n ] + 4 x _ { \mathrm { 1 } } [ n - 1 ] } } \\
 { { S _ { \mathrm { 2 } } : \qquad y _ { \mathrm { 2 } } [ n ] = x _ { \mathrm { 2 } } [ n - 2 ] + { \cfrac { 1 } { 2 } } x _ { \mathrm { 2 } } [ n - 3 ] } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = \sum _ { k = - \infty } ^ { \infty } \delta ( t - 2 k )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = n - n _ { 0 } } ^ { n + n _ { 0 } } x [ k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = u [ M n - n _ { 0 } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = A _ { 1 } g ( t - t _ { 1 } ) + A _ { 2 } g ( t - t _ { 2 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] x [ n - 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { - 2 , } & { 1 < t < 2 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \delta ( t + 2 ) - \delta ( t - 2 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( \sin ( t ) )
$$

$$
x [ n ] = u [ M n - n _ { 0 } ]
$$

1.13 考虑连续时间信号

$$
x ( t ) = \delta ( t + 2 ) - \delta ( t - 2 )
$$

试对信号

$$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau
$$

计算 ${ \pmb E } _ { \infty }$ 值。

1.14 考虑一个周期信号

$$
x ( t ) = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant t \leqslant 1 } \\
 { - 2 , } & { 1 < t < 2 } \end{array} \right.

$$

周期为 $\pmb { T } = 2 _ { \circ }$ 这个信号的导数是“冲激串”(impulse train)

$$
g ( t ) = \sum _ { k = - \infty } ^ { \infty } \delta ( t - 2 k )
$$

周期仍为 $T = 2 \AA _ { \circ }$ 可以证明

$$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = A _ { 1 } g ( t - t _ { 1 } ) + A _ { 2 } g ( t - t _ { 2 } )
$$

求 $A _ { 1 } , \dotsc A _ { 2 }$ 和 $t _ { 2 }$ 的值。

1.

1.15 考虑一个系统 S，其输入为 ${ \pmb x } [ { \pmb n } ]$ ，输出为 $\pmb { \gamma } [ \pmb { n } ]$ ，这个系统是经由系统 $\pmb { S } _ { 1 }$ 和 $S _ { 2 }$ 级联后得到的， $S _ { 1 }$ 和 $s _ { \scriptscriptstyle 2 }$ 的输入-输出关系为

$$
\begin{array} { l } { { S _ { \mathrm { t } } : \qquad y _ { \mathrm { l } } [ n ] = 2 x _ { \mathrm { 1 } } [ n ] + 4 x _ { \mathrm { 1 } } [ n - 1 ] } } \\
 { { S _ { \mathrm { 2 } } : \qquad y _ { \mathrm { 2 } } [ n ] = x _ { \mathrm { 2 } } [ n - 2 ] + { \cfrac { 1 } { 2 } } x _ { \mathrm { 2 } } [ n - 3 ] } } \end{array}
$$

这里 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 和 $\pmb { x } _ { 2 } \left[ \pmb { n } \right]$ 都为输入信号。

(a) 求系统S的输入-输出关系。

(b) 若 $S _ { \imath }$ 和 $S _ { 2 }$ 的级联次序颠倒，即 $s _ { \mathrm { i } }$ 在后，那么系统S的输入-输出关系会改变吗？

1.16 考虑一个离散时间系统，其输入为 ${ \pmb x } [ { \pmb n } ]$ ，输出为 $\pmb { \gamma } [ \pmb { n } ]$ ，系统的输入-输出关系为

$$
y [ n ] = x [ n ] x [ n - 2 ]
$$

(a) 系统是无记忆的吗？

(b) 当输入为 $A \delta [ n ]$ ，A为任意实数或复数时，求系统输出。

(c) 系统是可逆的吗？

1.17 考虑一个连续时间系统，其输入 x(t)和输出 $\boldsymbol { y } ( t )$ 的关系为

$$
y ( t ) = x ( \sin ( t ) )
$$

(a) 该系统是因果的吗?

(b) 该系统是线性的吗？

1.

(b) 该系统是线性的吗？

1.18 考虑一个离散时间系统，其输入 $\pmb { x } [ \pmb { n } ]$ 和输出 $\gamma [ n ]$ 的关系为

$$
y [ n ] = \sum _ { k = n - n _ { 0 } } ^ { n + n _ { 0 } } x [ k ]
$$

其中， ${ \mathbf { } } n _ { 0 }$ 为某一有限正整数。

(a) 系统是线性的吗？

(b) 系统是时不变的吗？

(c) 若 ${ \pmb x } [ { \pmb n } ]$ 为有界且界定为一有限整数B，即对所有的n有 $| { \pmb x } [ { \pmb n } ] \ | < B$ 时，可以证明 $\gamma [ n ]$ 是被界定到某一有限数C，因此可以得出该系统是稳定的。试用B和 $\pmb { n } _ { 0 }$ 来表示 $C _ { \circ }$

1.19 判定下列输入-输出关系的系统是否具有线性性质、时不变性质，或两者俱有。

19 判定下列输入-输出关系的系统是否具有线性性质、时不变性质，或两者俱有。

(a) $\begin{array} { r } { y ( t ) = t ^ { 2 } x ( t - 1 ) } \end{array}$ (b) ${ \pmb y } [ n ] = { \pmb x } ^ { 2 } [ n - 2 ]$ (c) $\pmb { y } [ \pmb { n } ] = \pmb { x } [ \pmb { n } + 1 ] - \pmb { x } [ \pmb { n } - 1 ]$

(d) $y [ n ] = O d \Rdot { \vert } x ( t ) \rrangle$

---

## 第 61 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 091058680b.jpg) 图 P1.21 图 P1.22 1.23 确定并画出图P1.23所示信号的奇部和偶部，并进行标注。 图 P1.23 1.24 确定并画出图P1.24所示信号的奇部和偶部，并进行标注。 1.25 判定下列连续时间信号的周期性;若是周期的，确定它的基波周期。 (a) $\pmb { x } \big ( t \big ) = 3 \cos \big ( 4 t + \frac { \pi } { 3 } \bi

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \mathrm { e } } ^ { j 2 t } { \xrightarrow { S } } y ( t ) = { \mathrm { e } } ^ { { \mathrm { j } } 3 t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 1.23 确定并画出图P1.23所示信号的奇部和偶部，并进行标注。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.22
Context: 1.23 确定并画出图P1.23所示信号的奇部和偶部，并进行标注。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.23
Context: 1.24 确定并画出图P1.24所示信号的奇部和偶部，并进行标注。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \mathrm { e } } ^ { - { \mathrm { j } } 2 t } { \xrightarrow { S } } y ( t ) = { \mathrm { e } } ^ { - { \mathrm { j } } 3 t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图 P1.21
Context: 1.22 离散时间信号x[n]如图P1.22所示，画出下列信号并进行标注。

[图像描述] part01_1c4cadc8d9e7438cbd36bf3c79f5ca4267980e79d1e47a39725173042d0f9dee.jpg

分段折线x(t)，t=-2升至峰值、t=0处为零、t=1后保持常值1，横轴t。

[图像描述] part01_650193a8d043dec249d3971d1115cb00fd718ca1d634050e16c6e83f46991227.jpg

三角脉冲x(t)，t=0起上升、t=1处峰值1、t=2处降回零。

pdf: (b) 图 P1.21
Context: 1.22 离散时间信号x[n]如图P1.22所示，画出下列信号并进行标注。 (a) $\pmb { x } [ \pmb { n } - 4 ]$ (b) $\pmb { x } [ 3 - \pmb { n } ]$ (c) $\pmb { x } [ 3 n ]$ (d) $\pmb { x } \left[ 3 n + 1 \right]$ (e) ${ \pmb x } [ n ] { \pmb u } [ 3 - n ]$ (f) $x [ n - 2 ] \delta [ n - 2 ]$ (g) ${ \frac { 1 } { 2 } } x [ n ] + { \frac { 1 } { 2 } } { \big ( } - 1 { \big ) } ^ { n } x { \big [ } n { \big ] }$ (h) ${ \pmb x } \int \left( n - 1 \right) ^ { 2 } \mathrm { ] }$

1.20 一个连续时间线性系统S的输入为 x(t)，输出为 γ(t)，有下面的输入-输出关系：

$$
x ( t ) = { \mathrm { e } } ^ { j 2 t } { \xrightarrow { S } } y ( t ) = { \mathrm { e } } ^ { { \mathrm { j } } 3 t }
$$

$$
x ( t ) = { \mathrm { e } } ^ { - { \mathrm { j } } 2 t } { \xrightarrow { S } } y ( t ) = { \mathrm { e } } ^ { - { \mathrm { j } } 3 t }
$$

(a) 若 $x _ { \mathrm { i } } \left( t \right) = \cos \left( 2 t \right)$ ，求系统 S的输出 $y _ { 1 } \left( t \right)$

(b) 若 $x _ { 2 } \big ( t \big ) = \cos \big ( 2 \big ( t - \frac { 1 } { 2 } \big ) \big )$ ，求系统S的输出 $\gamma _ { 2 } \left( t \right)$

基本题

1.21 连续时间信号x(t)如图P1.21 所示，画出下列信号并进行标注。

21 连续时间信号x(t)如图P1.21 所示，画出下列信号并进行标注。(a) $x ( t - 1 )$ (b) $x ( 2 - t )$ (c) $x ( 2 t + 1 )$ (d) $x ( 4 - t / 2 )$ (e) $\left[ \mathbf { \boldsymbol { x } } ( t ) + \mathbf { \boldsymbol { x } } ( \mathbf { \theta } - t ) \right] \mathbf { \boldsymbol { u } } ( t )$ (f) $x ( t ) \left[ \delta \left( t + \frac { 3 } { 2 } \right) - \delta \left( t - \frac { 3 } { 2 } \right) \right]$

1.22 离散时间信号x[n]如图P1.22所示，画出下列信号并进行标注。

22 离散时间信号x[n]如图P1.22所示，画出下列信号并进行标注。 (a) $\pmb { x } [ \pmb { n } - 4 ]$ (b) $\pmb { x } [ 3 - \pmb { n } ]$ (c) $\pmb { x } [ 3 n ]$ (d) $\pmb { x } \left[ 3 n + 1 \right]$ (e) ${ \pmb x } [ n ] { \pmb u } [ 3 - n ]$ (f) $x [ n - 2 ] \delta [ n - 2 ]$ (g) ${ \frac { 1 } { 2 } } x [ n ] + { \frac { 1 } { 2 } } { \big ( } - 1 { \big ) } ^ { n } x { \big [ } n { \big ] }$ (h) ${ \pmb x } \int \left( n - 1 \right) ^ { 2 } \mathrm { ] }$

(b)
图 P1.21

图 P1.22

1.23 确定并画出图P1.23所示信号的奇部和偶部，并进行标注。

图 P1.23

1.24 确定并画出图P1.24所示信号的奇部和偶部，并进行标注。

1.25 判定下列连续时间信号的周期性;若是周期的，确定它的基波周期。

(a) $\pmb { x } \big ( t \big ) = 3 \cos \big ( 4 t + \frac { \pi } { 3 } \big )$ (b) $x ( t ) = \mathbf { e } ^ { \mathbf { j } ( \pi t - 1 ) }$ (c) $x ( t ) = \left[ \cos \left( 2 t - { \frac { \pi } { 3 } } \right) \right] ^ { 2 }$

(d) $x ( t ) = \mathcal { Z } \nu \{ \cos ( 4 \pi t ) u ( t ) \}$ (e) $\pmb { x } ( t ) = \pmb { \mathscr { Z } } \pmb { \nu } \{ \sin ( 4 \pi t ) \pmb { u } ( t ) \}$ (f) $x ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } \operatorname { e } ^ { - ( 2 t - n ) } u ( 2 t - n )$

---

## 第 62 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: { \nu } \{ \sin ( 4 \pi t ) \pmb { u } ( t ) \}$ (f) $x ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } \operatorname { e } ^ { - ( 2 t - n ) } u ( 2 t - n )$ (b) 图 P1.24 1.26 判定下列离散时间信号的周期性；若是周期的，确定它的基波周期。(a) $\pmb { x } \big [ \pmb { n } \big ] = \mathrm { s i n } \bigg ( \frac { 6 \pi } { 7 } \pmb { n } + 1 \b

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 39

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.24
Context: 1.26 判定下列离散时间信号的周期性；若是周期的，确定它的基波周期。

[图像描述] part01_b4094c7aacdbe2a9ed191b521783467955bd84421ec2a518feb27189a08f2d81.jpg

离散序列(a)，n<0为一排向下杆、n=1至4为正杆并标高度1。

pdf: 图 P1.24
Context: 1.26 判定下列离散时间信号的周期性；若是周期的，确定它的基波周期。(a) $\pmb { x } \big [ \pmb { n } \big ] = \mathrm { s i n } \bigg ( \frac { 6 \pi } { 7 } \pmb { n } + 1 \bigg )$ (b) $x { \bigl [ } n { \bigr ] } = \cos \left( { \frac { n } { 8 } } - \pi \right)$ (c) $\pmb { x } \big [ \pmb { n } \big ] = \cos \left( \frac { \pi } { 8 } \pmb { n } ^ { 2 } \right)$ (d) $\pmb { x } \big [ \pmb { n } \big ] = \cos \bigg ( \frac { \pi } { 2 } \pmb { n } \bigg ) \cos \bigg ( \frac { \pi } { 4 } \pmb { n } \bigg )$ (e) $x { \bigl

(b)

图 P1.24

1.26 判定下列离散时间信号的周期性；若是周期的，确定它的基波周期。

(a) $\pmb { x } \big [ \pmb { n } \big ] = \mathrm { s i n } \bigg ( \frac { 6 \pi } { 7 } \pmb { n } + 1 \bigg )$ (b) $x { \bigl [ } n { \bigr ] } = \cos \left( { \frac { n } { 8 } } - \pi \right)$ (c) $\pmb { x } \big [ \pmb { n } \big ] = \cos \left( \frac { \pi } { 8 } \pmb { n } ^ { 2 } \right)
$ (d) $\pmb { x } \big [ \pmb { n } \big ] = \cos \bigg ( \frac { \pi } { 2 } \pmb { n } \bigg ) \cos \bigg ( \frac { \pi } { 4 } \pmb { n } \bigg )$ (e) $x { \bigl [ } n { \bigr ] } = 2 \cos \left( { \frac { \pi } { 4 } } n \right) + \sin \left( { \frac { \pi } { 8 } } n \right) - 2 \cos \left( { \
frac { \pi } { 2 } } n + { \frac { \pi } { 6 } } \right)$

1.

27 这一章介绍了系统的几个一般性质，这就是一个系统可能是或不是：(1)无记忆的；(2)时不变的；(3)线性的；(4)因果的；(5)稳定的。

对以下连续时间系统确定哪些性质成立，哪些性质不成立，并陈述你的理由。下例中y(t)和x(t)分别为系统的输出和输入。  
(a) $y ( t ) = x { \bigl ( } t - 2 { \bigr ) } + x { \bigl ( } 2 - t { \bigr ) }$ (b) $y ( t ) = \left[ \cos ( 3 t ) \right] x ( t )$ (c) $y ( t ) \ = \ \int _ { - \infty } ^ { 2 t } x ( \tau ) \mathrm { d } \tau$   
(d) $\boldsymbol { y } ( t ) = \left\{ \begin{array} { l l } { \mathbf { 0 } , \quad } & { t < 0 } \\
 { \boldsymbol { x } ( t ) + \boldsymbol { x } ( t - 2 ) , } & { t \geq 0 } \end{array} \right.

} & { t \geq 0 } \end{array} \right.$ (e) $\gamma ( t ) = \left\{ { \begin{array} { l l } { 0 , } \\
 { x ( t ) + x ( t - 2 ) } \end{array} } \right.$ x(t) <0,x(t)≥0(f) ${ \boldsymbol { y } } ( t ) = { \boldsymbol { x } } ( t / 3 )$ (g) $\mathbf { \ } y ( t ) = \frac { \mathrm { d } x ( t ) } { \mathrm { d } t }$

1.28 对以下离散时间系统确定习题1.27中所列各个性质哪些成立，哪些不成立，并陈述你的理由。下例中y[n]和 ${ \pmb x } [ { \pmb n } ]$ 分别为系统的输出和输入。

下例中y[n]和 ${ \pmb x } [ { \pmb n } ]$ 分别为系统的输出和输入。(a) $\pmb { y } [ \pmb { n } ] = \pmb { x } [ \ - \pmb { n } ]$ (b) $y [ n ] = x { \bigl [ } n - 2 { \bigr ] } - 2 x { \bigl [ } n - 8 { \bigr ] }$ (c) $\gamma [ n ] = n x [ n ]$ (d) $\pmb { y } [ \pmb { n } ] = \pmb { \mathcal { Z } } \pmb { \nu } \{ \pmb { x } [ \pmb { n } - \mathbf { l } ] \}$ (e) $\begin{array} { r } { y [ n ] = \left\{ \begin{array} { l l } { x [ n ] , } & { n \geqslant 1 } \\
 { 0 , } & { n = 0 } \\
 { x [ n + 1 ] , } & { n \leqslant - 1 } \end{array} \right. }

} & { n = 0 } \\
 { x [ n + 1 ] , } & { n \leqslant - 1 } \end{array} \right. } \end{array}$ (f) $\begin{array} { r } { y [ n ] = \left\{ \begin{array} { l l } { x [ n ] , } & { n \geqslant 1 } \\
 { 0 , } & { n = 0 } \\
 { x [ n ] , } & { n \leqslant - } \end{array} \right. } \end{array}$ 1(g) $y [ n ] = x { \bigl [ } 4 n + 1 { \bigr ] }$

1.29 （a）证明输入 ${ \pmb x } [ { \pmb n } ]$ 和输出 $\gamma [ n ]$ 的关系为 $\gamma [ n ] = { \mathcal { R } } e \{ x [ n ] \ |$ 的离散时间系统是可加的。若其关系变为$\begin{array} { r } { y [ n ] = \mathcal { R } e ^ { \int \displaylimits | \mathrm { e } ^ { \mathrm { j } \pi n ^ { 4 } } x \left[ n \right] } } \end{array}$ 仍是可加的吗？

提示：此题中不要假设 ${ \pmb x } [ { \pmb n } ]$ 为实数。

(b)本章中讨论到一个系统的线性性质等效为既具有可加性又具有齐次性，试对下列系统确定它们的可加性和/或齐次性。对每一性质若成立请给出证明；若不成立请给出一个反例。(i) $\gamma ( t ) = \frac { 1 } { \pmb { x } ( t ) } \bigg [ \frac { \mathrm { d } \pmb { x } ( t ) } { \mathrm { d } t } \bigg ] ^ { 2 }$ (ii) $\begin{array} { r } { y [ n ] = \left\{ \begin{array} { l l } { \displaystyle \frac { x \big [ n \big ] x \big [ n - 2 \big ] } { x \big [ n - 1 \big ] } } \\
 { 0 , } \end{array} \right. }

} \end{array} \right. } \end{array}$ $\pmb { x } \big [ \pmb { n } - \pmb { 1 } \big ] \neq \pmb { 0 }$ $\scriptstyle { \pmb { x } } [ n - 1 ] = 0$

1.30 判定下列系统的可逆性。若是，求其逆系统；若不是，请找到两个输入信号，其输出是相同的。(a) $\begin{array} { r } { \gamma ( \mathbf { \sigma } _ { t } ) = \pmb { x } \big ( \mathbf { \sigma } _ { t } - \mathbf { 4 } \big ) } \end{array}$ (b) ${ \boldsymbol { y } } ( t ) = \cos [ { \boldsymbol { x } } ( t ) ]$ (c) $\gamma [ n ] = n x [ n ]$

---

## 第 63 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } [ n ] = x [ 2 n ] \textmd { H } y _ { 2 } [ n ] = \left\{ { x [ n / 2 ] } , \begin{array} { l l } { n \nearrow \infty } \\
 { 0 , } \end{array} \right. \textcircled { < } \chi _ { 1 } \nearrow \chi _ { 2 } \nearrow \chi
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c) 图 P1.31
Context: 对示于图P1.31(d)的信号 ${ \pmb x } _ { 3 } \left( t \right)$ 的响应。 (a) (b) (c) 图 P1.31 (d) ## 深入题 1.32 设x(t)是一个连续时间信号，并令 $$ y _ { 1 } ( t ) = x ( 2 t ) \textmd { H } y _ { 2 } ( t ) = x ( t / 2 ) $$ 信号 $y _ { \mathrm { 1 } }

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: 深入题

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 画出该系统对示于图P1.31(c)的信号 ${ \boldsymbol { x } } _ { 2 } \left( t \right)$ 的响应。 (b) 确定并画出上述(a) 中的系统对示于图P1.31(d)的信号 ${ \pmb x } _ { 3 } \left( t \right)$ 的响应。 (a) (b) (c) 图 P1.31 (d) ## 深入题 1.32 设x(t)是一个连续时间信号，并令 $$ y _ { 1

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } ( t ) = x ( 2 t ) \textmd { H } y _ { 2 } ( t ) = x ( t / 2 )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: (b) 确定并画出上述(a) 中的系统对示于图P1.31(d)的信号 ${ \pmb x } _ { 3 } \left( t \right)$ 的响应。

(d) $y ( t ) \ = \ \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau$ (e) $y [ n ] = { \left\{ \begin{array} { l l } { x [ n - 1 ] , } & { n \geqslant 1 } \\
 { 0 , } & { n = 0 } \\
 { x [ n ] , } & { n \leqslant - 1 } \end{array} \right.

}$ (f) $\begin{array} { r } { y [ n ] = x [ n ] x [ n - 1 ] } \end{array}$   
(g) $y [ n ] = x [ 1 - n ]$ (h) $y ( t ) \ = \ \int _ { - \infty } ^ { t } \mathrm { e } ^ { - ( t - \tau ) } x ( \tau ) \mathrm { d } \tau$ (i) $y [ n ] = \sum _ { k = - \infty } ^ { n } \left( { \frac { 1 } { 2 } } \right) ^ { n - k } x [ k ]$   
(j) $\gamma ( t ) = \frac { \mathrm { d } \boldsymbol { x } ( t ) } { \mathrm { d } t }$ (k) $\begin{array} { r } { y [ n ] = \left\{ \begin{array} { l l } { x [ n + 1 ] , } & { n \geqslant 0 } \\
 { x [ n ] , } & { n \leqslant - 1 } \end{array} \right. }

\end{array}$ (1) $\gamma ( t ) = x ( 2 t )$ $\begin{array} { l } { \displaystyle { y [ n ] = \left\{ \begin{array} { l l } { x [ n / 2 ] } \\
 { 0 , } \end{array} \right. } } \end{array}$ ，n为偶数   
(m) $\boldsymbol { y } [ n ] = \pmb { x } [ 2 n ]$ (n) n为奇数

1.31 在本题中将要说明线性时不变性质的最重要结果之一，即一旦知道了一个线性系统或线性时不变系统对某单一输入的响应，或者对若干个输入的响应，就能直接计算出对许多其他输入信号的响应。本书后续绝大部分内容都是利用这一点来建立分析与综合线性时不变系统的一些结果和方法的。

(a) 考虑一个线性时不变系统，它对示于图P1.31(a)的信号 ${ \pmb x } _ { 1 } \left( t \right)$ 的响应 ${ \boldsymbol { y } } _ { 1 } \left( t \right)$ 示于图P1.

31(b)中，确定并画出该系统对示于图P1.31(c)的信号 ${ \boldsymbol { x } } _ { 2 } \left( t \right)$ 的响应。

(b) 确定并画出上述(a) 中的系统对示于图P1.31(d)的信号 ${ \pmb x } _ { 3 } \left( t \right)$ 的响应。

(a)

(b)

(c)
图 P1.31

(d)

深入题

1.32 设x(t)是一个连续时间信号，并令

$$
y _ { 1 } ( t ) = x ( 2 t ) \textmd { H } y _ { 2 } ( t ) = x ( t / 2 )
$$

信号 $y _ { \mathrm { 1 } } \left( t \right)$ 代表 ${ \boldsymbol { x } } ( t )$ 的一种加速形式，即信号的持续期减了一半；而 $y _ { 2 } \left( t \right)$ 代表 ${ \boldsymbol { x } } ( t )$ 的一种减慢形式，即信号的持续期加倍。

考虑以下说法：

(1) 若 ${ \boldsymbol { x } } ( t )$ 是周期的，则 $y _ { 1 } \left( t \right)$ 也是周期的。

(2) 若 $y _ { \mathrm { I } } \left( t \right)$ 是周期的，则 $x ( t )$ 也是周期的。

(3) 若 ${ \boldsymbol { x } } ( t )$ 是周期的，则 $y _ { 2 } \left( t \right)$ 也是周期的。

(4) 若 $y _ { 2 } \left( t \right)$ 是周期的，则 ${ \boldsymbol { x } } ( t )$ 也是周期的。

对于以上每一种说法判断是否对。若对，确定这两个信号基波周期之间的关系；若不对，给出一个反例。

1.33 设 ${ \pmb x } [ { \pmb n } ]$ 是一个离散时间信号，并令

$$
y _ { 1 } [ n ] = x [ 2 n ] \textmd { H } y _ { 2 } [ n ] = \left\{ { x [ n / 2 ] } , \begin{array} { l l } { n \nearrow \infty } \\
 { 0 , } \end{array} \right.

\begin{array} { l l } { n \nearrow \infty } \\
 { 0 , } \end{array} \right. \textcircled { < } \chi _ { 1 } \nearrow \chi _ { 2 } \nearrow \chi
$$

信号 $ { \boldsymbol { y } } _ { 1 } \left[  { \boldsymbol { n } } \right]$ 和 $y _ { 2 } \left[ n \right]$ 分别代表 ${ \pmb x } [ { \pmb n } ]$ 的一种加速和减慢形式。然而，应该注意在离散时间下的加速和减慢与连续时间下相比有一些细微的差别。考虑以下说法：

(1) 若 $x [ n ]$ 是周期的，则 $\displaystyle y _ { 1 } \left[ n \right]$ 也是周期的。

(2) 若 $y _ { 1 } \left[ n \right]$ 是周期的，则 ${ \pmb x } [ { \pmb n } ]$ 也是周期的。

(3) 若 $\pmb { x } [ n ]$ 是周期的，则 $\gamma _ { 2 } \left[ n \right]$ 也是周期的。

(3) 若 $\pmb { x } [ n ]$ 是周期的，则 $\gamma _ { 2 } \left[ n \right]$ 也是周期的。

(4) 若 $y _ { 2 } \left[ n \right]$ 是周期的，则 $x [ n ]$ 也是周期的。

对以上每一种说法判断是否对。若对，确定这两个信号基波周期之间的关系；若不对，给出一个反例。

1.34 在本题中要研究奇偶信号的几个性质。

---

## 第 64 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
N _ { 0 } = N / \mathrm { g c d } ( m , N )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \mathrm { e } } ^ { \mathrm { j } \omega _ { 0 } t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } x ^ { 2 } ( t ) \mathrm { d } t = \int _ { - \infty } ^ { + \infty } x _ { e } ^ { 2 } ( t ) \mathrm { d } t + \int _ { - \infty } ^ { + \infty } x _ { o } ^ { 2 } ( t ) \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { e } [ n ] = { \mathcal { Z } } { \nu } \{ x [ n ] \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { T } { T _ { 0 } } } = { \frac { p } { q } }\tag{P1.36-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { g c d } ( 2 , 3 ) = 1 , \quad \operatorname* { g c d } ( 2 , 4 ) = 2 , \quad \operatorname* { g c d } ( 8 , 1 2 ) = 4
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } x ^ { 2 } [ n ] = \sum _ { n = - \infty } ^ { + \infty } x _ { e } ^ { 2 } [ n ] + \sum _ { n = - \infty } ^ { + \infty } x _ { o } ^ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \mathrm { e } ^ { \mathrm { j } m ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { o } [ n ] = O d \{ x [ n ] \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = x ( n T ) = \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n T }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } x [ n ] = 0
$$

(a) 证明：若 ${ \pmb x } [ { \pmb n } ]$ 是一个奇信号，则

$$
\sum _ { n = - \infty } ^ { + \infty } x [ n ] = 0
$$

(b) 若 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 是一个奇信号， ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 是一个偶信号，证明 $\pmb { \mathscr { x } } _ { 1 } \left[ \pmb { n } \right] \pmb { \mathscr { x } } _ { 2 } \left[ \pmb { n } \right]$ 是一个奇信号。

(c) ${ \pmb x } [ { \pmb n } ]$ 为一个任意信号，其偶部和奇部分别记为

$$
x _ { e } [ n ] = { \mathcal { Z } } { \nu } \{ x [ n ] \}
$$

和

$$
x _ { o } [ n ] = O d \{ x [ n ] \}
$$

证明：

$$
\sum _ { n = - \infty } ^ { + \infty } x ^ { 2 } [ n ] = \sum _ { n = - \infty } ^ { + \infty } x _ {

_ { n = - \infty } ^ { + \infty } x ^ { 2 } [ n ] = \sum _ { n = - \infty } ^ { + \infty } x _ { e } ^ { 2 } [ n ] + \sum _ { n = - \infty } ^ { + \infty } x _ { o } ^ { 2 } [ n ]
$$

(d) 虽然以上(a)至(c)都是针对离散时间信号的，相类似的性质对连续时间信号也成立，为此证明：

$$
\int _ { - \infty } ^ { + \infty } x ^ { 2 } ( t ) \mathrm { d } t = \int _ { - \infty } ^ { + \infty } x _ { e } ^ { 2 } ( t ) \mathrm { d } t + \int _ { - \infty } ^ { + \infty } x _ { o } ^ { 2 } ( t ) \mathrm { d } t
$$

其中 ${ \pmb x } _ { e } \left( t \right)$ 和 ${ \pmb x } _ { o } ( t )$ 分别为 ${ \pmb x } ( t )$ 的偶部和奇部。

1.

{ e } \left( t \right)$ 和 ${ \pmb x } _ { o } ( t )$ 分别为 ${ \pmb x } ( t )$ 的偶部和奇部。

1.35 考虑周期离散时间指数时间信号

$$
x [ n ] = \mathrm { e } ^ { \mathrm { j } m ( 2 \pi / N ) n }
$$

证明该信号的基波周期是

$$
N _ { 0 } = N / \mathrm { g c d } ( m , N )
$$

其中 $\operatorname* { g c d } ( m , N )$ 是 m 和 N 的最大公约数(greatest common divisor)，也就是将 m 和 N 都能约成整数的最大整数，例如

$$
\operatorname* { g c d } ( 2 , 3 ) = 1 , \quad \operatorname* { g c d } ( 2 , 4 ) = 2 , \quad \operatorname* { g c d } ( 8 , 1 2 ) = 4
$$

注意：若m，N无公因子，则 $N _ { 0 } = N _ { c }$

1.

1 2 ) = 4
$$

注意：若m，N无公因子，则 $N _ { 0 } = N _ { c }$

1.36 设 ${ \pmb x } ( t )$ 是连续时间复指数信号

$$
x ( t ) = { \mathrm { e } } ^ { \mathrm { j } \omega _ { 0 } t }
$$

基波频率为 $\omega _ { 0 }$ ，基波周期 $\pmb { T } _ { 0 } = 2 \pi / \omega _ { 0 }$ 。将x(t)取等间隔样本，得到一个离散时间信号

$$
x [ n ] = x ( n T ) = \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n T }
$$

(a) 证明：仅当 ${ \mathit { \Delta } } { \mathit { \Delta } } { \mathit { \Delta } } T / T _ { 0 }$ 为一个有理数，x[n]才是周期的，也就是说，仅当采样间隔的某一倍数是 ${ \pmb x } ( t )$ 周期的倍数时， ${ \pmb x } [ { \pmb n } ]$ 才是周期的。

(b) 假设 ${ \pmb x } [ { \pmb n } ]$ 是周期的，即有

$$
{ \frac { T } { T _ { 0 } } } = { \frac { p } { q } }\tag{P1.36-1}
$$

其中p和 q 都是整数。 $\pmb { x } [ \pmb { n } ]$ 的基波周期和基波频率是什么？将基波频率表示成 $\omega _ { 0 } T$ 的分式。

(c) 仍假设 $T / T _ { 0 }$ 满足式(P1.36-1)，确定需要多少个 ${ \pmb x } ( t )$ 的周期才能得到 $\pmb { x } [ \pmb { n } ]$ 的一个周期的样本。

1.37 很多通信系统应用中的一个重要的概念是两个信号之间的相关(correlation)。在第2章的习题中将更多地提到这一问题，并给出一些实际应用。现在，我们只对相关函数及其有关性质进行简单介绍。

现在，我们只对相关函数及其有关性质进行简单介绍。

设 ${ \pmb x } ( t )$ 和 $\boldsymbol { y } ( t )$ 是两个信号，相关函数(correlation function)定义为

$$
\phi _ { x y } ( t ) = \int _ { - \infty } ^ { \infty } x ( t + \tau ) y ( \tau ) \mathrm { d } \tau
$$

函数 $\phi _ { s x } ( t )$ 通常称为信号 ${ \pmb x } ( { \pmb t } )$ 的自相关函数(autocorrelation function)，而 $\phi _ { z y } \left( t \right)$ 则称为互相关函数(cross-correlation function)。

(a) $\phi _ { x y } ( t )$ 和 $\phi _ { y z } ( t )$ 之间是什么关系？

(b) 求 $\phi _ { \ast \ast } ( t )$ 的奇部。

---

## 第 65 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，定义 $\delta ( t )$ 或把 $\delta ( t )$ 想成 $\pmb { t } \neq \mathbf { 0 }$ 时为零， $\pmb { t = 0 }$ 时为无穷大是不够的，而宁肯用一些性质来定义冲激，诸如式(P1.38-1)那样的性质。2.5节将定义称为奇异函数(singularityfunction)的一类信号，而这些信号都是与单位冲激有关的，而且都是用它们的性质而不是它们的值来定义的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.38
Context: 第1章 信号与系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { \Delta \to 0 } u _ { \Delta } ^ { i } ( t ) = u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _05d8bcb7cbb7b56b3d0bf55cc41602b3d83ca7d9548355c6cf22ca22d0bcddaf.jpg) 图 P1.38 1.39 $\boldsymbol { u } ( t ) , \delta ( t )$ 及其他奇异函数在线性时不变系

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _6f6c98e001348bef79b293bf88ea91148e5001f7e9784fc4d584add903bfd426.jpg) 图 P1.38 1.39 $\boldsymbol { u } ( t ) , \delta ( t )$ 及其他奇异函数在线性时不变系统的研究中所起的作用是一种物理现象理想化的作用。我们将会看到，利用这些理想化会使这样的系统得到一种极其重要而又非常简单的表示。然而，在应用奇异函数时要特别小心。尤其是必须记住它们

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { \Delta } ^ { i } ( t ) = \int _ { - \infty } ^ { t } r _ { \Delta } ^ { i } ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 为奇异函数(singularityfunction)的一类信号，而这些信号都是与单位冲激有关的，而且都是用它们的性质而不是它们的值来定义的。 ![](images/part01_25afce5f4c93c7760fb9fc2dc507148883eb6954dcf834063ab0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
r _ { \Delta } ^ { 2 } ( 0 ) = r _ { \Delta } ^ { 4 } ( 0 ) = 0 , \qquad \ o p _ { \bar { 1 } } { \not = \not = \not { M } \not = 1 } \Delta
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: q \mathbf { 0 }$ 时为零， $\pmb { t = 0 }$ 时为无穷大是不够的，而宁肯用一些性质来定义冲激，诸如式(P1.38-1)那样的性质。2.5节将定义称为奇异函数(singularityfunction)的一类信号，而这些信号都是与单位冲激有关的，而且都是用它们的性质而不是它们的值来定义的。 ![](images/part01_59569ff299aec10cfe818b85a857291d4236d0dce3a2a0f03ddd

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\delta ( 2 t ) = \frac { 1 } { 2 } \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u _ { \Delta } ( t ) = \int _ { - \infty } ^ { t } \delta _ { \Delta } ( \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) = \operatorname* { l i m } _ { \Delta  0 } u _ { \Delta } ( t )\tag{P1.38-1}
$$

[图像描述] part01_05d8bcb7cbb7b56b3d0bf55cc41602b3d83ca7d9548355c6cf22ca22d0bcddaf.jpg

矩形脉冲rΔδ(t)示意图，幅度标注1/Δ，脉冲位于t=-Δ/2到Δ/2之间，横轴为t。

[图像描述] part01_4ed36c92129f0f4c8241934f3ca4b4474d7c8b416842ff5c3e551b55b815ce19.jpg

三角脉冲rΔΔ(t)，在-Δ至Δ间呈V形，中心0触底、两端高度1/Δ。

[图像描述] part01_59569ff299aec10cfe818b85a857291d4236d0dce3a2a0f03ddd2b3da6e5c7bf.jpg

双向矩形脉冲rΔδ(t)，t=0至Δ为正高2/Δ、-Δ至0为负矩形，横轴t。

[图像描述] part01_6635d10f71c8e2bea63b3e8dd1a45bb23f5162a87feed35a60c3135d2d08ee65.jpg

三角脉冲rΔ²(t)，-Δ至Δ间呈三角形、顶点在0处高度1/Δ。

[图像描述] part01_6f6c98e001348bef79b293bf88ea91148e5001f7e9784fc4d584add903bfd426.jpg

矩形脉冲rΔ²(t)，t=Δ至2Δ间高度1/Δ的方脉冲。

(c) 假设 $y ( t ) = x ( t + T )$ ，将 $\phi _ { x y } ( t )$ 和 $\phi _ { y } ( t )$ 用 $\phi _ { x x } ( t )$ 来表示。

1.38 本题将讨论单位冲激函数的几个性质。

(a) 证明

$$
\delta ( 2 t ) = \frac { 1 } { 2 } \delta ( t )
$$

提示：考察 $\delta _ { \Delta } \left( t \right)$ ，如图1.34所示。

(b)1.4节将连续时间单位冲激定义成信号 $\pmb { \delta } _ { \pmb { \Delta } } \left( \pmb { t } \right)$ 的极限，现在根据考察 $\delta _ { \Delta } ( t )$ 的性质来定义δ(t)的几性质。

例如，因为信号

$$
u _ { \Delta } ( t ) = \int _ { - \infty } ^ { t } \delta _ { \Delta } ( \tau ) \mathrm { d } \tau
$$

收敛于单位阶跃

$$
u ( t ) = \operatorname* { l i m } _ { \Delta  0 } u _ { \Delta } ( t )\tag{P1.38-1}
$$

于是就可通过如下方程：

$$
u ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau
$$

来解释 $\delta ( t )$ ，或者把 $\delta ( t )$ 看成 $u ( t )$ 的导数。

这种讨论方式很重要，因为事实上我们是想通过它的性质而不是给出在每一t时的值来定义$\delta ( t )$ 的。第2章将给出单位冲激行为的一种很简单的特性，而这个特性在线性时不变系统的研究中是极其有用的。然而，目前重点关注应用单位冲激的重要概念是为了明白它是如何表现的。为此，考虑图P1.

然而，目前重点关注应用单位冲激的重要概念是为了明白它是如何表现的。为此，考虑图P1.38 中的 $^ 6$ 个信号，证明：其中每一个信号随 $\pmb { \Delta } \xrightarrow { } \pmb { \Delta }$ 时的“表现都像一个冲激”，条件是如果令

$$
u _ { \Delta } ^ { i } ( t ) = \int _ { - \infty } ^ { t } r _ { \Delta } ^ { i } ( \tau ) \mathrm { d } \tau
$$

那么

$$
\operatorname* { l i m } _ { \Delta \to 0 } u _ { \Delta } ^ { i } ( t ) = u ( t )
$$

在每一种情况下，画出信号 $u _ { \Delta } ^ { i } \left( t \right)$ ，并给以标注。注意，

$$
r _ { \Delta } ^ { 2 } ( 0 ) = r _ { \Delta } ^ { 4 } ( 0 ) = 0 ,

注意，

$$
r _ { \Delta } ^ { 2 } ( 0 ) = r _ { \Delta } ^ { 4 } ( 0 ) = 0 , \qquad \ o p _ { \bar { 1 } } { \not = \not = \not { M } \not = 1 } \Delta
$$

因此，定义 $\delta ( t )$ 或把 $\delta ( t )$ 想成 $\pmb { t } \neq \mathbf { 0 }$ 时为零， $\pmb { t = 0 }$ 时为无穷大是不够的，而宁肯用一些性质来定义冲激，诸如式(P1.38-1)那样的性质。2.5节将定义称为奇异函数(singularityfunction)的一类信号，而这些信号都是与单位冲激有关的，而且都是用它们的性质而不是它们的值来定义的。











图 P1.38

---

## 第 66 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } f ( \sigma ) u ( \sigma ) \mathrm { d } \sigma
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \delta _ { \Delta } ( t ) \approx x ( 0 ) \delta _ { \Delta } ( t )\tag{P1.39-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname * { l i m } _ { \Delta  0 } [ u _ { \Delta } ( t ) \delta _ { \Delta } ( t ) ] = \frac { 1 } { 2 } \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname * { l i m } _ { \Delta  0 } [ u _ { \Delta } ( t ) \delta ( t ) ] = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \delta ( t ) = x ( 0 ) \delta ( t )\tag{P1.39-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = \int _ { - \infty } ^ { + \infty } u ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
. \ y [ n ] \ = \ x [ n ] \{ g [ n ] + g [ n - 1 ] \}
$$

1.39 $\boldsymbol { u } ( t ) , \delta ( t )$ 及其他奇异函数在线性时不变系统的研究中所起的作用是一种物理现象理想化的作用。我们将会看到，利用这些理想化会使这样的系统得到一种极其重要而又非常简单的表示。然而，在应用奇异函数时要特别小心。尤其是必须记住它们是理想化了的。因此，每当利用它们来完成某一计算时，都隐含着假设：这个计算所代表的是对理想化了的信号特征的精确描述。为了说明这一点，考虑下式：

$$
x ( t ) \delta ( t ) = x ( 0 ) \delta ( t )\tag{P1.39-1}
$$

该式基于如下观察：

$$
x ( t ) \delta _ { \Delta } ( t ) \approx x ( 0 ) \delta _ { \Delta } ( t )\tag{P1.39-2}
$$

将这一关系取极限，就可得到式(P1.39-1)所给出的理想化关系。

39-2}
$$

将这一关系取极限，就可得到式(P1.39-1)所给出的理想化关系。然而，更仔细地考虑式(P1.39-2)的导出，就会发现该式真正有意义的条件是 $\scriptstyle t = 0$ 时 $x ( t )$ 是连续的；否则，对于小的t，就不会有 ${ \boldsymbol { x } } ( t ) \approx { \boldsymbol { x } } ( 0 )$ 为了使这一点更为清楚，看看单位阶跃信号 $u ( t )$ 。由式(1.70)可知， $t < 0$ 时 $u ( t ) = 0 , t > 0$ 时 $u ( t ) = 1$ 但是在 $\scriptstyle t = 0$ ，它的值不确定[注意，对所有的Δ， $u _ { \Delta } ( 0 ) = 0$ ，而 $u _ { \Delta } ^ { ^ { 1 } } ( 0 ) = \frac { 1 } { 2 }$ （由习题1.38(b)所得)」。

38(b)所得)」。只要利用 $u ( t )$ 进行的计算不依赖于对 $u ( 0 )$ 的特定选取， $u ( 0 )$ 不确定这一点就不会带来特别的麻烦。例如，若f(t)是一个在 $\scriptstyle t = 0$ 时连续的信号，那么

$$
\int _ { - \infty } ^ { + \infty } f ( \sigma ) u ( \sigma ) \mathrm { d } \sigma
$$

的值就与 $u ( 0 )$ 的选择无关。另一方面，u(0)无定义这一点是有意义的，它意味着涉及奇异函数的某些计算是没有定义的。考虑试图对乘积 $u ( t ) \delta ( t )$ 定义一个值。

考虑试图对乘积 $u ( t ) \delta ( t )$ 定义一个值。为了看出这是不能定义的，只需证明

$$
\operatorname * { l i m } _ { \Delta  0 } [ u _ { \Delta } ( t ) \delta ( t ) ] = 0
$$

但是

$$
\operatorname * { l i m } _ { \Delta  0 } [ u _ { \Delta } ( t ) \delta _ { \Delta } ( t ) ] = \frac { 1 } { 2 } \delta ( t )
$$

一般来说，只要这些信号不包括位置重合的奇异点(不连续点、冲激或2.5节将介绍的其他奇异点)。定义两个信号的乘积不会有任何困难。当这些奇异点的位置重合时，乘积就没有定义。作为一个例子，证明

$$
g ( t ) = \int _ { - \infty } ^ { + \infty } u ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

与 $u ( t )$ 是恒等的。

也就是说，当 $t < 0$ 时它为零；当 $t > 0$ 时它等于1，而在 $\scriptstyle t = 0$ 时它无定义。

1.40（a）证明如果一个系统无论是可加的还是齐次的，它都有这个性质：若输入恒为零，那么输出也恒为零。

(b)确定一个系统(无论是连续时间的还是离散时间的)，它既不可加，又不齐次;但当输入恒为零时，它有零的输出。

(c)根据(a)，你能得出:若一个线性系统的输入在连续时间情况下，在 $t _ { 1 }$ 到 $t _ { 2 }$ 之间为零，或者在离散时间情况下，在 $\pmb { n } _ { 1 }$ 到 ${ \boldsymbol { n } } _ { 2 }$ 之间为零，那么在同样的时间间隔内输出也必须为零的结论吗？为什么？.

为什么？.41 考虑一个系统S，其输入 $\pmb { x } [ n ]$ 与输出 $\gamma [ n ]$ 的关系为

$$
. \ y [ n ] \ = \ x [ n ] \{ g [ n ] + g [ n - 1 ] \}
$$

(a) 若对所有的 $n , g [ n ] = 1$ ，证明S是时不变的。

(b) 若 $\boldsymbol { \mathrm { g } } \left[ \boldsymbol { n } \right] = \boldsymbol { n }$ ，证明S不是时不变的。

(c) 若 $\varrho { \left[ n \right] } = 1 + ( { \mathbf { \Gamma } } - 1 { \mathbf { \Gamma } } ) ^ { n }$ ，证明S是时不变的。

1.42(a)下列说法是对还是错？说明理由。

两个线性时不变系统的级联还是一个线性时不变系统。

(b)下列说法是对还是错？说明理由。

两个非线性系统的级联还是非线性的。

---

## 第 67 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } \left[ n \right]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b) 当 $\boldsymbol { x } [ n ] = \boldsymbol { u } [ n ]$ 时，画出输出图形。 1.47 （a）设S为一个增量线性系统， $x _ { 1 } \left[ n \right]$ 为任一输入

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.42
Context: 假设这三个系统按图P1.42级联的，求整个系统的输入-输出关系。它是线性的吗？是时不变的吗？ 1.43（a）有一个时不变系统，其输入为 $x ( t )$ ，输出为 $y ( t )$ ，证明：若 $x ( t )$ 是周期的，周期为T，则 $y ( t )$ 也是周期的，周期为 $T _ { \circ }$ 同时证明在离散时间情况下也有同样结论。

[图像描述] part01_ae8e52982d7ff30f82c9ca0ed88150594ebf180ab9246cc0d0f2eae299172931.jpg

离散系统方框图，x[n]经求和节点与y[n]=x[n-1]延时模块输出y[n]并反馈。

(c)考虑具有下列输入-输出关系的三个系统：

$\begin{array} { l } { \displaystyle { y [ n ] = \binom { x [ n / 2 ] } { 0 , } } } \end{array}$ ，n为偶数系统1：n为奇数

系统2： $\gamma [ n ] = x [ n ] + { \frac { 1 } { 2 } } x [ n - 1 ] + { \frac { 1 } { 4 } } x [ n - 2 ]$

系统3： $\gamma [ n ] = { \pmb x } [ 2 n ]$

假设这三个系统按图P1.42级联的，求整个系统的输入-输出关系。它是线性的吗？是时不变的吗？

图 P1.42

1.43（a）有一个时不变系统，其输入为 $x ( t )$ ，输出为 $y ( t )$ ，证明：若 $x ( t )$ 是周期的，周期为T，则 $y ( t )$ 也是周期的，周期为 $T _ { \circ }$ 同时证明在离散时间情况下也有同样结论。

（b)给出一个时不变系统的例子，在输入 ${ \boldsymbol { \mathscr { x } } } ( t )$ 为非周期时，输出 $\gamma ( t )$ 是周期的。

1.44（a）证明对连续时间线性系统而言，其因果性就等效于下面的说法：

对任何 $t _ { 0 }$ 和任意输入 ${ \boldsymbol { x } } ( t )$ ，若 $t < t _ { 0 }$ 时 ${ \boldsymbol { x } } ( t )$ 为零，则对应的输出 $y ( t )$ 在 $t < t _ { 0 }$ 时也必定为零。

（b）找出一个非线性系统，它满足上面的条件，但不是因果的。

(c)找出一个非线性系统，它是因果的但不满足上述条件。

（d)证明一个离散时间线性系统的可逆性就等效于下面说法：对所有的n都产生 $\gamma [ n ] = 0$ 的唯一输入是对所有的n有 $\scriptstyle { \mathbf { \mathcal { x } } } [ n ] = 0$ 对连续时间线性系统，类似的说法也成立。

(e)找出一个非线性系统，它满足(d)中的条件，但不是可逆的。

1.45 在习题1.37中介绍了相关函数的概念。在实践中往往重要的是计算相关函数 $\phi _ { h x } \left( t \right)$ ，其中h(t)是一个固定的已知函数，而x(t)可能是任何其他信号。现在要设计一个系统S，其输入为 $x ( t )$ ，输出为 $\phi _ { h x } ( t )$ o（a)S是线性的吗？是时不变的吗？是因果的吗？为什么？

(b) 如果输出的是 $\phi _ { x h } \left( t \right)$ 而不是 $\phi _ { h x } \left( t \right) , ~ \left( \mathbf { a } \right)$ 中的答案有任何变化吗？

1.46 考虑图 P1.46 的反馈系统，假设 $n < 0$ 时 $\scriptstyle { y [ n ] = 0 }$ 0

(a) 当 ${ \pmb x } [ { \pmb n } ] = \delta [ { \pmb n } ]$ 时，画出输出图形。

(b) 当 $\boldsymbol { x } [ n ] = \boldsymbol { u } [ n ]$ 时，画出输出图形。



1.47 （a）设S为一个增量线性系统， $x _ { 1 } \left[ n \right]$ 为任一输入

$$
x _ { 1 } \left[ n \right]
$$

图 P1.46

$\displaystyle y _ { 1 } \left[ n \right]$ 。现在考虑图P1.47(a)的系统，证明该系统是线性的。并且事实上 ${ \pmb x } [ { \pmb n } ]$ 和 $\gamma [ n ]$ 之间的总输入-输出关系与 $x _ { 1 } \left[ n \right]$ 的选取无关。

(b)利用(a)所得的结果，证明S可以用图1.48来表示。

(c)下面哪个系统是增量线性的？为什么？如果某一系统是增量线性的，请将线性系统L和零输入响应 $\gamma _ { 0 } [ n ]$ 或 $\boldsymbol { y } _ { 0 } \left( t \right)$ 鉴别出来，表示成图1.48的形式。

48的形式。

(i) $y [ n ] = n + x [ n ] + 2 x [ n + 4 ]$

(ii) $y [ n ] \ = \ \left\{ { { n \atop ( n - 1 ) } , 2 \ + \ \sum _ { k = - \infty } ^ { ( n - 1 ) / 2 } x [ k ] } \right.$ n为偶数，n为奇数

(iii) $y \big [ n \big ] = \{ \begin{array} { l l } { x \big [ n \big ] - x \big [ n - 1 \big ] + 3 , } & { \mathrm { ~ } \ddagger x \big [ 0 \big ] \geqslant 0 } \\
 { x \big [ n \big ] - x \big [ n - 1 \big ] - 3 } & { \mathrm { ~ } \ddagger x \big [ 0 \big ] < 0 } \end{array} \}$

(iv) 示于图P1.47(b)的系统。

(v) 示于图 P1.47(c)的系统。

---

## 第 68 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \bf e } ^ { \mathrm { j } \theta } = \cos \theta + \mathrm { j } \sin \theta
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x = \mathcal { R } e \{ z \} , \qquad y = \bar { J } m \{ z \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 这两种复数表示法之间的关系可以根据欧拉公式 $$
{ \bf e } ^ { \mathrm { j } \theta } = \cos \theta + \mathrm { j } \sin \theta
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z = x + \mathrm { j } y
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
r = | z | , \qquad \theta = \sphericalangle z
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\displaystyle { \boldsymbol { \mathit { I } } } _ { z { \mathrm { ~ = ~ } } r e ^ { \mathrm { { j } } \theta } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P1.47
Context: (d)假设一个特定的增量线性系统如图1.48所示，L记为线性系统， $y _ { 0 } [ n ]$ 记为零输入响应。证明：当且仅当L是时不变系统和 $\gamma _ { 0 } [ n ]$ 是常数时，S才是时不变的。 数学复习

[图像描述] part01_6281e7fe043668220e9dd7fbc1308dece77b68a77679a89e2ee76e432c00d753.jpg

复平面示意，横轴Re纵轴Im，点z位于第一象限，标注模r与辐角θ。

(d)假设一个特定的增量线性系统如图1.48所示，L记为线性系统， $y _ { 0 } [ n ]$ 记为零输入响应。证明：当且仅当L是时不变系统和 $\gamma _ { 0 } [ n ]$ 是常数时，S才是时不变的。

图 P1.47

数学复习

复数z可以用几种方法来表示。z的笛卡儿坐标形式为

$$
z = x + \mathrm { j } y
$$

其中 $\mathrm { j } = { \sqrt { - 1 } }$ ，x和y都是实数，且分别称为z的实部和虚部。正如早先已指出过的，也常用下列符号来表示复数的实部和虚部：

$$
x = \mathcal { R } e \{ z \} ,

正如早先已指出过的，也常用下列符号来表示复数的实部和虚部：

$$
x = \mathcal { R } e \{ z \} , \qquad y = \bar { J } m \{ z \}
$$

复数z也可以用极坐标形式表示为

$$
\displaystyle { \boldsymbol { \mathit { I } } } _ { z { \mathrm { ~ = ~ } } r e ^ { \mathrm { { j } } \theta } }
$$

其中 $\boldsymbol r > 0$ 是z的模(magnitude)，θ是z的相角(angle)或相位(phase)。它们也经常写成

$$
r = | z | , \qquad \theta = \sphericalangle z
$$

这两种复数表示法之间的关系可以根据欧拉公式



$$
{ \bf e } ^ { \mathrm { j } \theta } = \cos \theta + \mathrm { j } \sin \theta
$$

图 P1.48

来确定，也可以将z图示在复平面上来确定，如图P1.48所示。图中 $\mathcal { R } e \left\{ z \right\}$ 是坐标轴的水平轴， $\tau m \{ z \}$ 是其垂直轴。

图中 $\mathcal { R } e \left\{ z \right\}$ 是坐标轴的水平轴， $\tau m \{ z \}$ 是其垂直轴。对于这种图形表示来说，x和y就是z的笛卡儿坐标，而r和θ就是它的极坐标。

1.48 设 $z _ { 0 }$ 是一个复数，其极坐标是 $( r _ { 0 } , \theta _ { 0 } )$ ，笛卡儿坐标是 $( x _ { 0 } , y _ { 0 } )$ 。求下列复数用 $\pmb { x } _ { 0 }$ 和 $y _ { 0 }$ 的笛卡儿坐标表示式，当 $r _ { 0 } = 2 , \theta _ { 0 } = \pi / 4$ 和 $r _ { 0 } = 2 , \theta _ { 0 } = \pi 2$ 时，在复数平面上标出点 $z _ { 0 } , z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 }$ 和 $\pmb { z _ { 5 } }$ ，并示出每一点的实部和虚部。

z _ { 2 } , z _ { 3 } , z _ { 4 }$ 和 $\pmb { z _ { 5 } }$ ，并示出每一点的实部和虚部。(a) $z _ { 1 } = r _ { 0 } \mathbf { e } ^ { - \mathbf { j } \theta _ { 0 } }$ (b) $z _ { 2 } = r _ { 0 }$ (c) $z _ { 3 } = r _ { 0 } \mathrm { e } ^ { \mathrm { i } ( \theta _ { 0 } + \pi ) }$ (d) $z _ { 4 } = r _ { 0 } \mathbf { e } ^ { \mathbf { j } \left( \mathbf { \nabla } - \theta _ { 0 } + \pi \right) }$ (e) $z _ { 5 } = r _ { 0 } \mathrm { e } ^ { \mathrm { i } ( \theta _ { 0 } + 2 \pi ) }$

1.49 将下列复数用极坐标表示，并在复平面上画出它们，指出每个数的模和相角。(a) $1 + \mathrm { j } \sqrt { 3 }$ (b) -5 (c) $- 5 - 5 \mathrm { j }$ (d) $3 + 4

(a) $1 + \mathrm { j } \sqrt { 3 }$ (b) -5 (c) $- 5 - 5 \mathrm { j }$ (d) $3 + 4 \mathrm { j }$ (e) $( 1 - \mathrm { j } \sqrt { 3 } ) ^ { 3 }$ (f) $( 1 + \mathrm { j } ) ^ { 5 }$ (g) $\left( { \sqrt { 3 } } + \mathbf { j } ^ { 3 } \right) \left( 1 - \mathbf { j } \right)$ (h) $\frac { 2 - \mathrm 
{ j } ( 6 / \sqrt { 3 } ) } { 2 + \mathrm { j } ( 6 / \sqrt { 3 } ) }$ (i) $\frac { 1 + \mathrm { j } \sqrt { 3 } } { \sqrt { 3 } + \mathrm { j } }$ (j) $\mathrm { j } ( 1 + \mathrm { j } ) \mathrm { e } ^ { \mathrm { j } \pi / 6 }$ (k) $( \sqrt { 3 } + \mathrm { j } ) 2 \sqrt { 2 } \mathrm { e } ^ 
{ - \mathrm { j } \pi / 4 }$ (1) $\frac { \mathrm { e } ^ { \mathrm { j } \pi / 3 } - 1 } { 1 +

e } ^ 
{ - \mathrm { j } \pi / 4 }$ (1) $\frac { \mathrm { e } ^ { \mathrm { j } \pi / 3 } - 1 } { 1 + \mathrm { j } { \sqrt { 3 } } }$

1.50 （a)利用欧拉公式或图P1.48 求 x 和y关于r和 θ的表示式。

---

## 第 69 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = 0 } ^ { 9 } \cos \Bigl ( \frac { \pi } { 2 } n \Bigr )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z ^ { * } = x - \mathrm { \bf { j } } y = r \mathrm { \bf { e } } ^ { - \mathrm { \bf { j } } \theta }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
z = x + \mathbf { j } y = r \mathbf { e } ^ { \mathbf { j } \theta }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = 0 } ^ { \infty } \alpha ^ { n } = { \frac { 1 } { 1 - \alpha } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = 0 } ^ { \infty } n \alpha ^ { n } = { \frac { \alpha } { ( 1 - \alpha ) ^ { 2 } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = 0 } ^ { \infty } { \biggl ( } { \frac { 1 } { 2 } } { \biggr ) } ^ { n } \cos { \biggl ( } { \frac { \pi } { 2 } } n { \biggr ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = 0 } ^ { N - 1 } \alpha ^ { n } = \left\{ \begin{array} { l l } { N , \qquad \alpha = 1 } \\
 { \frac { 1 - \alpha ^ { N } } { 1 - \alpha } , \qquad \# \# \# \# \# \alpha \neq 1 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = k } ^ { \infty } \alpha ^ { n }
$$

(b)求 r和θ关于x 和γ的表示式。

(c) 若仅给出r 和 tan θ，能唯一确定 x 和 y 吗？为什么？

1.51 利用欧拉公式，导出下列关系。(a) $\cos \theta = \frac { 1 } { 2 } ( { \mathrm e } ^ { { \mathrm j } \theta } + { \mathrm e } ^ { - { \mathrm j } \theta } )$ (b) $\sin \theta = \frac { 1 } { 2 \mathrm { j } } ( \mathrm { e } ^ { \mathrm { j } \theta } - \mathrm { e } ^ { - \mathrm { j } \theta } )$ (c) $\cos ^ { 2 } \theta = \frac { 1 } { 2 } ( 1 + \cos 2 \theta )$ (d) $( \sin \theta ) \left( \sin \phi \right) = \frac { 1 } { 2 } \mathrm { { c o s } } \left( \theta - \phi \right) - \frac { 1 } { 2 } \mathrm { { c o s } } \left( \theta + \phi \right)$

(e) $\sin ( \theta + \phi ) = \sin \theta \cos \phi + \cos \theta \sin \phi$

1.

52 设z是一个复变量，即

$$
z = x + \mathbf { j } y = r \mathbf { e } ^ { \mathbf { j } \theta }
$$

$$
z ^ { * } = x - \mathrm { \bf { j } } y = r \mathrm { \bf { e } } ^ { - \mathrm { \bf { j } } \theta }
$$

试导出下列关系式，其中 $z , z _ { 1 }$ 和 ${ \pmb z } _ { 2 }$ 都是任意复数。(a) $z z ^ { \star } = r ^ { 2 }$ (b) ${ \frac { z } { z ^ { * } } } = e ^ { j 2 \theta }$ (c) $z + z ^ { * } \ = 2 \mathcal { R } e \left\{ z \right\}$ (d) $z - z ^ { * } = 2 \mathrm { j } I m \} z \}$ (e) $~ ( z _ { 1 } + z _ { 2 } ) ^ { ~ * } ~ = z _ { 1 } ^ { * } ~ + z _ { 2 } ^ { * }$ (f) $( a z _ { 1 } z _ { 2 } ) ^ { \bullet } = a z _ { 1 } ^ { \bullet } z _ { 2 } ^ { \bullet }$

}$ (f) $( a z _ { 1 } z _ { 2 } ) ^ { \bullet } = a z _ { 1 } ^ { \bullet } z _ { 2 } ^ { \bullet }$ ，其中a为任一实数(g) $\left( \frac { z _ { 1 } } { z _ { 2 } } \right) ^ { \cdot } = \frac { z _ { 1 } ^ { \star } } { z _ { 2 } ^ { \star } }$ (h) $\mathcal { R } e \left\{ \frac { z _ { 1 } } { z _ { 2 } } \right\} = \frac { 1 } { 2 } \bigg [ \frac { z _ { 1 } z _ { 2 } ^ { * } + z _ { 1 } ^ { * } z _ { 2 } } { z _ { 2 } z _ { 2 } ^ { * } } \bigg ]$

1.53 试导出下列关系式，其中 $z , z _ { 1 }$ 和 $z _ { 2 }$ 都是任意复数。

{ * } } \bigg ]$

1.53 试导出下列关系式，其中 $z , z _ { 1 }$ 和 $z _ { 2 }$ 都是任意复数。(a) $( \mathbf { e } ^ { z } ) ^ { \cdot } = \mathbf { e } ^ { z ^ { \ast } }$ (b) $z _ { 1 } z _ { 2 } ^ { * } \ + z _ { 1 } ^ { * } z _ { 2 } \ = 2 \mathcal { R } e \left\{ z _ { 1 } z _ { 2 } ^ { * } \ \right\} \ = 2 \mathcal { R } e \left\{ z _ { 1 } ^ { * } z _ { 2 } \right\}$ (c) $| z | = | z ^ { * } |$ (d) $\left\{ z _ { 1 } z _ { 2 } \right\} = \left| z _ { 1 } \right. \left\{ z _ { 2 } \right\}$ (e) ${ \mathcal { R } e } \left\{ z \right\} \leqslant \left| z \right| ,

\left\{ z _ { 2 } \right\}$ (e) ${ \mathcal { R } e } \left\{ z \right\} \leqslant \left| z \right| , I m \left\{ z \right\} \leqslant \left| z \right|$ (f) $| z _ { 1 } z _ { 2 } ^ { * } \ + z _ { 1 } ^ { * } z _ { 2 } | \leqslant 2 | z _ { 1 } z _ { 2 } |$ (g) ${ \bigl ( } \mid z _ { 1 } \mid { \bigr - } \mid z _ { 2 } \mid { \bigr ) } ^ { 2 } \leqslant \mid z _ { 1 } + z _ { 2 } \mid ^ { 2 } \leqslant { \bigl ( } \mid z _ { 1 } \mid + \mid z _ { 2 } \mid { \bigr ) } ^ { 2 }$

1.54 本题所提到的这些关系式在全书的很多场合都会用到。

(a)证明下面的表示式成立：

$$
\sum _ { n = 0 } ^ { N - 1 } \alpha ^ { n } = \left\{ \begin{array} { l l } { N ,

\qquad \alpha = 1 } \\
 { \frac { 1 - \alpha ^ { N } } { 1 - \alpha } , \qquad \# \# \# \# \# \alpha \neq 1 } \end{array} \right.
$$

该式常称为有限项和公式(finite sum formula)。

(b) 证明：若 $\mathbf { \partial } \cdot \vert \mathbf { \partial } \alpha \vert < 1$ ，则

$$
\sum _ { n = 0 } ^ { \infty } \alpha ^ { n } = { \frac { 1 } { 1 - \alpha } }
$$

该式常称无限项和公式(infinite sum formula)。

(c) 证明：若|α| <1，则

$$
\sum _ { n = 0 } ^ { \infty } n \alpha ^ { n } = { \frac { \alpha } { ( 1 - \alpha ) ^ { 2 } } }
$$

(d) 假设 $| \pmb { \alpha } | < 1$ ，求

$$
\sum _ { n = k } ^ { \infty } \alpha ^ { n }
$$

1.55 利用习题1.54的结果，求下列各和式，并将结果用笛尔儿坐标表示。

55 利用习题1.54的结果，求下列各和式，并将结果用笛尔儿坐标表示。(a) $\sum \limits _ { n = 0 } ^ { 9 } e ^ { j m / 2 }$ (b) $\sum \limits _ { n = - 2 } ^ { 7 } e ^ { j m / 2 }$ (c) $\sum \limits _ { n = 0 } ^ { \infty } ( \frac { 1 } { 2 } ) ^ { n } e ^ { \mathrm { i } m / 2 }$ (d) $\sum \limits _ { n = 1 } ^ { \infty } ( \frac { 1 } { 2 } ) ^ { n } e ^ { \mathrm { i } m / 2 }$

$$
\sum _ { n = 0 } ^ { 9 } \cos \Bigl ( \frac { \pi } { 2 } n \Bigr )
$$

$$
\sum _ { n = 0 } ^ { \infty } { \biggl ( } { \frac { 1 } { 2 } } { \biggr ) } ^ { n } \cos { \biggl ( } { \frac { \pi } { 2 } } n { \biggr ) }
$$

1.56 求下列各积分值，并将结果用笛尔儿坐标表示。

56 求下列各积分值，并将结果用笛尔儿坐标表示。(a) $\int _ { 0 } ^ { 4 } \mathrm { e } ^ { \mathrm { i } \pi / 2 } \mathrm { d } t$ (b) $\int _ { 0 } ^ { 6 } \mathrm { e } ^ { \mathrm { i } \pi / 2 } \mathrm { d } t$ (c) $\int _ { 2 } ^ { 8 } \mathrm { e } ^ { \mathrm { i } \pi / 2 } \mathrm { d } t$ (d) $\int _ { 0 } ^ { \infty } \mathrm { e } ^ { - ( 1 + \mathrm { j } ) t } \mathrm { d } t$ (e) $\int _ { 0 } ^ { \infty } \mathrm { e } ^ { - t } \mathrm { c o s } \left( t \right) \mathrm { d } t$ (f) $\int _ { 0 } ^ { \infty } \mathbf { e } ^ { - 2 t } \sin ( 3 t ) \mathrm { d } t$

---

## 第 70 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r } & { } & { x [ - 1 ] \delta [ n + 1 ] = \left\{ \begin{array} { l l } { x [ - 1 ] , } & { n = - 1 } \\
 { 0 , } & { n \neq - 1 } \end{array} \right. } \\ & { } & { x [ 0 ] \delta [ n ] = \left\{ \begin{array} { l l } { x [ 0 ] , } & { n = 0 } \\
 { 0 , } & { n \neq 0 } \end{array} \right. } \\ & { } & { x [ 1 ] \delta [ n - 1 ] = \left\{ \begin{array} { l l } { x [ 1 ] , } & { n = 1 } \\
 { 0 , } & { n \neq 1 } \end{array} \right. } \end{array}
$$

第2 章 线性时不变系统

2.0 引言

1.6节介绍并讨论了几个系统的基本性质。其中两个性质，即线性和时不变性，在信号与系统分析中是最主要的。其理由是：第一，很多物理过程都具有这两个性质，因此都能用线性时不变系统来表征;第二，可以对线性时不变系统进行详细的分析。这样既求得了对系统性质的深入理解，又提供了形成信号与系统分析核心的一整套强有力的方法。

本书的一个主要目的就是为了阐明这些性质和方法，并介绍这些方法的儿个主要应用方面。在这一章就从导出并分析一种最基本而又极为有用的线性时不变系统的表示方法入手，并引入其中一类重要的系统。

线性时不变系统之所以能够被深入分析的主要原因之一在于该类系统具有1.6.6节所说的叠加性质。

线性时不变系统之所以能够被深入分析的主要原因之一在于该类系统具有1.6.6节所说的叠加性质。这样，如果能够将线性时不变系统的输入用一组基本信号的线性组合来表示，就可以根据该系统对这些基本信号的响应，然后利用叠加性质求得整个系统的输出。

正如将在以下各节中看到的，无论在离散时间或连续时间情况下，单位冲激函数的重要特性之一就是一般信号都可以表示为延迟冲激的线性组合。这个事实，再与叠加性和时不变性结合起来，就能够用线性时不变的单位冲激响应来完全表征任何一个线性时不变系统的特性。这样一种表示，在离散时间情况下称为卷积和，在连续时间情况下称为卷积积分，这种表示方式在分析线性时不变系统时提供了极大的方便性。

在建立了卷积和与卷积积分之后，再用这些特性来分析线性时不变系统的某些其他性质。然后讨论由线性常系数微分方程所描述的连续时间系统，由线性常系数差分方程所描述的离散时间系统，在后续各章中还会不时地回到分析这两种重要的系统上来。最后，将从另一角度来审视连续时间单位冲激函数，以及与其有关的其他几个信号，以期对这些理想化的信号提供另一些认识，特别是在分析线性时不变系统方面的应用和理解上。

2.1 离散时间线性时不变系统:卷积和

2.1.1 用脉冲表示离散时间信号

如何把任何离散时间信号看成由离散时间单位脉冲构成的关键是：要把一个离散时间信号当成一串单个脉冲来想象。为了明了如何把这种直观认识变成一种数学表示式，让我们来看图2.

为了明了如何把这种直观认识变成一种数学表示式，让我们来看图2.1(a)中的信号。在该图的其余部分画出了5个时间移位并加权了的单位脉冲序列，每个脉冲的大小与xn所对应的时刻序列值相等，例如

$$
\begin{array} { r l r } & { } & { x [ - 1 ] \delta [ n + 1 ] = \left\{ \begin{array} { l l } { x [ - 1 ] , } & { n = - 1 } \\
 { 0 , } & { n \neq - 1 } \end{array} \right. } \\ & { } & { x [ 0 ] \delta [ n ] = \left\{ \begin{array} { l l } { x [ 0 ] , } & { n = 0 } \\
 { 0 , } & { n \neq 0 } \end{array} \right. } \\ & { } & { x [ 1 ] \delta [ n - 1 ] = \left\{ \begin{array} { l l } { x [ 1 ] , } & { n = 1 } \\
 { 0 , } & { n \neq 1 } \end{array} \right. } \end{array}
$$

---

## 第 71 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 0 } ^ { + \infty } \delta [ n - k ] $$ 这与1.4节所得结果式(1.67)是完全一致的。 (b) (e) ![](images/part01_7601d4b6aa5cf2e9b8052df627d76de366a8c7968e2900

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: u } } [ k ] = 0$ ,而 $k { \geqslant } 0$ 时 $u [ k ] = 1$ ，所以式(2.2)变为 $$ u [ n ] = \sum _ { k = 0 } ^ { + \infty } \delta [ n - k ] $$ 这与1.4节所得结果式(1.67)是完全一致的。 (b) ![](images/part01_bb5eeba447013309330163d648062fa901f000a8d7e004

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.1 一个离散时间信号分解为一组加权的移位脉冲之和
Context: 式(2.2)称为离散时间单位脉冲序列的筛选性质(sifting property)。因为序列 $\delta [ n - k ]$ 仅当$k = n$ 时为非零，所以在式(2.2)右边的和就把 ${ \pmb x } [ k ]$ 序列进行了筛除，而仅保留下对应于 $k = n$ 时的值。下面将利用离散时间信号这种表示来建立一个离散时间线性时不变系统的卷积和表示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } x \{ k \} \delta [ n - k ]\tag{2.2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e)
Context: 6e88a426969f23a6dd5aa8c469d89bfcfca1fa9847a193072b9a3124bd1.jpg) (b) (e) 图2.1 一个离散时间信号分解为一组加权的移位脉冲之和 式(2.2)称为离散时间单位脉冲序列的筛选性质(sifting property)。因为序列 $\delta [ n - k ]$ 仅当$k = n$ 时为非零，所以在式(2.2)右边的和就把 ${ \pmb x } [ k ]$ 序列进行了筛除

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 这与1.4节所得结果式(1.67)是完全一致的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u [ n ] = \sum _ { k = 0 } ^ { + \infty } \delta [ n - k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { x [ n ] = \cdots + x [ - 3 ] \delta [ n + 3 ] + x [ - 2 ] \delta [ n + 2 ] + x [ - 1 ] \delta [ n + 1 ] + x [ 0 ] \delta [ n ] } } \\
 { { { } } } \\
 { { + x [ 1 ] \delta [ n - 1 ] + x [ 2 ] \delta [ n - 2 ] + x [ 3 ] \delta [ n - 3 ] + \cdots } } \end{array}\tag{2.1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 8dd6b0a2d3279a2fba93f8bfb023664b23e5fdebe0c4ad45bbfcb0055df.jpg) (b) (e) 图2.1 一个离散时间信号分解为一组加权的移位脉冲之和 式(2.2)称为离散时间单位脉冲序列的筛选性质(sifting pr

[图像描述] part01_1a516ea184b49ecc604b25b1c39776bf3db220af38742b2825e1eb53ac5594f7.jpg

序列x[-1]δ[n+1]图示，n=-1处向下冲激、n=0处实心点，横轴n。

[图像描述] part01_c33dc8dd6b0a2d3279a2fba93f8bfb023664b23e5fdebe0c4ad45bbfcb0055df.jpg

序列x[n]，n=-3至-1为高正值杆、n=1、3处为负值杆。

[图像描述] part01_fcec8cb0625ba035c148cf1619f63f96fa0edad9861e0f427dc81ee616716419.jpg

序列x[0]δ[n]，n=0处高正值杆、其余为零点。

因此，图2.1中这5个序列的和就等于在 $- 2 \leqslant n \leqslant 2$ 区间内的 $\pmb { x } [ \pmb { n } ]$ 。若把这样的表示式扩大到包括更多的移位加权脉冲，就可以得到一般的表示式为

$$
\begin{array} { c } { { x [ n ] = \cdots + x [ - 3 ] \delta [ n + 3 ] + x [ - 2 ] \delta [ n + 2 ] + x [ - 1 ] \delta [ n + 1 ] + x [ 0 ] \delta [ n ] } } \\
 { { { } } } \\
 { { + x [ 1 ] \delta [ n - 1 ] + x [ 2 ] \delta [ n - 2 ] + x [ 3 ] \delta [ n - 3 ] + \cdots } } \end{array}\tag{2.1}
$$

在式(2.1)的右边，对所有的n值，只有一项是非零的，而非零项的大小就是 $\pmb { x } [ \pmb { n } ]$ 。

1)的右边，对所有的n值，只有一项是非零的，而非零项的大小就是 $\pmb { x } [ \pmb { n } ]$ 。上式写成更为紧凑的形式是

$$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } x \{ k \} \delta [ n - k ]\tag{2.2}
$$

这个式子相应于把任意一个序列表示成一串移位的单位脉冲序列 $\delta [ n - k ]$ 的线性组合，而这个线性组合式中的权因子就是 ${ \pmb x } [ k ]$ 。例如，若 ${ \pmb x } [ { \pmb n } ] = { \pmb u } [ { \pmb n } ]$ ，即单位阶跃序列。在这种情况下，因为$k < 0$ 时 ${ \bf { u } } [ k ] = 0$ ,而 $k { \geqslant } 0$ 时 $u [ k ] = 1$ ，所以式(2.2)变为

$$
u [ n ] = \sum _ { k = 0 } ^ { + \infty } \delta [ n - k ]
$$

这与1.4节所得结果式(1.

2)变为

$$
u [ n ] = \sum _ { k = 0 } ^ { + \infty } \delta [ n - k ]
$$

这与1.4节所得结果式(1.67)是完全一致的。



(b)





(e)

图2.1 一个离散时间信号分解为一组加权的移位脉冲之和

式(2.2)称为离散时间单位脉冲序列的筛选性质(sifting property)。因为序列 $\delta [ n - k ]$ 仅当$k = n$ 时为非零，所以在式(2.2)右边的和就把 ${ \pmb x } [ k ]$ 序列进行了筛除，而仅保留下对应于 $k = n$ 时的值。下面将利用离散时间信号这种表示来建立一个离散时间线性时不变系统的卷积和表示。

2.1.2 离散时间线性时不变系统的单位脉冲响应及卷积和表示

式(2.1)和式(2.

2.1.2 离散时间线性时不变系统的单位脉冲响应及卷积和表示

式(2.1)和式(2.2)筛选性质的重要性在于它把 ${ \pmb x } [ { \pmb n } ]$ 表示成一组加权的基本函数的叠加，这个极简单的基本函数就是移位单位脉冲 $\pmb { \delta } [ \pmb { n } - \pmb { k } ]$ ，其中每一个在相应于k的单一时刻点上非零，其值为1。一个线性系统对 $\pmb { x } [ \pmb { n } ]$ 的响应就是系统对这些移位脉冲中的每一个响应加权后的叠加；而且，时不变性又意味着一个时不变系统对移位单位脉冲的响应就是未被移位的单位脉冲响应的移位。将这两点结合在一起，即可得到具有线性和时不变性的离散时间系统的卷积和表示。

---

## 第 72 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ 0 ] h [ n - 0 ] + x [ 1 ] h [ n - 1 ] = 0 . 5 h [ n ] + 2 h [ n - 1 ]\tag{2.8}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] }\tag{2.6}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = h _ { 0 } [ n ]\tag{2.5}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h _ { k } [ n ]\tag{2.3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] * h [ n ]\tag{2.7}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { k } [ n ] = h _ { 0 } [ n - k ]\tag{2.4}
$$

具体而言，现在来考虑某一线性(但可能为时变的)系统对任一输入 $\boldsymbol { x } \left[ \boldsymbol { n } \right]$ 的响应。由式(2.2)可以将输入表示为一组移位单位脉冲的线性组合，令 $h _ { k } [ n ]$ 为该线性系统对移位单位脉沖 $\delta [ n - k ]$ 的响应，那么根据线性系统的叠加性质，即式(1.123)和式(1.124)，该线性系统对输人 $x [ n ]$ 的响应 $\gamma [ n ]$ 就是这些基本响应的加权线性组合，见式(2.2)。也就是说，若线性系统的输入 $\pmb { x } [ \pmb { n } ]$ 表示成式(2.2)，则输出 $\gamma [ n ]$ 就可表示为

$$
y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h _ { k } [ n ]\tag{2.3}
$$

由式(2.

3}
$$

由式(2.3)可知，如果已知一个线性系统对每一个移位单位脉冲序列的响应，那么系统对任何输入的响应都可求出。图2.2给出了一个简单的例子来说明式(2.3)的意义。图2.2(b)分别给出了该系统对 $\delta [ n + 1 ]$ $\delta [ n ]$ 和 $\pmb { \delta } [ \pmb { n } - 1 ]$ 的响应 $h _ { \scriptscriptstyle - 1 } \left[ \pmb { n } \right] , h _ { 0 } \left[ \pmb { n } \right]$ 和 $\boldsymbol { h } _ { 1 } \left[ \boldsymbol { n } \right]$ ，因为 $x [ n ]$ 可以写成$\delta [ n + 1 ]$ $\delta [ n ]$ 和δ $\dot { \mathbf { \zeta } } _ { n - 1 }$ ]的线性组合。所以根据叠加性质，对 $x [ n ]$ 的响应就可以表示成系统对这些单个移位脉冲响应的线性组合。这些单个的移位并加权了的脉冲分别于图2.

这些单个的移位并加权了的脉冲分别于图2.2(c)的左边，而其响应则示于该图的右边。图2.2(d)的左边就是真正的输入 $x [ n ]$ ，它是图2.2(c)左边各信号之和;该图的右边就是真正的输出 $\gamma [ n ]$ ，它是图2.2(c)右边各分量的叠加。由此可见，一个线性系统在时刻n的响应就是在时间上每一点的输入值所产生的各个响应在该时刻n的叠加。

一般来说，在线性系统中，对于不同的k值，其响应 $ { \boldsymbol { h } } _ { k } [ n ]$ 相互之间并不必有什么关系。但是，若该线性系统也是时不变(timeinvariant)的，那么这些对时间移位的单位脉冲的响应也全都互相移位了。

但是，若该线性系统也是时不变(timeinvariant)的，那么这些对时间移位的单位脉冲的响应也全都互相移位了。具体而言，因为 $\delta [ n - k ]$ 是 $\delta [ n ]$ 的时间移位，响应 $h _ { k } [ n ]$ 也就是 $\tilde { h } _ { 0 } [ n ]$ 的一个时移，即

$$
h _ { k } [ n ] = h _ { 0 } [ n - k ]\tag{2.4}
$$

为了简化符号，现将 $h _ { 0 } \left[ n \right]$ 的下标除掉，而定义系统单位脉冲(样本)序列响应[unit impulse(sam-$\mathbf { p l e } )$ response]为

$$
h [ n ] = h _ { 0 } [ n ]\tag{2.5}
$$

也就是说， $\boldsymbol { h } [ \boldsymbol { n } ]$ 是线性时不变系统当输入为 $\delta [ n ]$ 时的输出。那么，对线性时不变系统而言，式(2.

那么，对线性时不变系统而言，式(2.3)就变成

$$
\boxed { y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] }\tag{2.6}
$$

这个结果称为卷积和(convolution sum)或叠加和(superposition sum)，并且式(2.6)右边的运算称为 $x [ n ]$ 和 $\scriptstyle h [ n ]$ 的卷积，并用符号记为

$$
y [ n ] = x [ n ] * h [ n ]\tag{2.7}
$$

式(2.6)意味着一个很重要的结果：既然一个线性时不变系统对任意输入的响应可以用系统对单位脉冲的响应来表示，那么线性时不变系统的单位脉冲响应就完全刻画了系统的特征。

式(2.6)和前面给出的式(2.

式(2.6)和前面给出的式(2.3)的含义是类似的，不过现在情况下是线性时不变系统，由于在时刻k加入的输入 ${ \pmb x } [ k ]$ 引起的响应 ${ \pmb x } \left[ k \right] { \pmb h } \left[ { \pmb n } - { \pmb k } \right]$ 就是 $\lceil n \rceil$ 移位并经加权的结果。与前面一样，真正的输出是所有这些响应的叠加。

例2.1 考虑一个线性时不变系统，其单位脉冲响应为 $\textstyle h [ n ]$ ，输入为 ${ \pmb x } [ { \pmb n } ]$ ，如图2.3(a)所示。这时，因为仅有 ${ \boldsymbol { \mathbf { \mathit { x } } } } [ 0 ]$ 和 $\pmb { x } [ 1 ]$ 为非零，式(2.6)就简化为

$$
y [ n ] = x [ 0 ] h [ n - 0 ] + x [ 1 ] h [ n - 1 ] = 0 .

6)就简化为

$$
y [ n ] = x [ 0 ] h [ n - 0 ] + x [ 1 ] h [ n - 1 ] = 0 . 5 h [ n ] + 2 h [ n - 1 ]\tag{2.8}
$$

在求 $\gamma [ n ]$ 时仅涉及两个单位脉冲响应的移位和加权的结果，即 $0 . 5 h [ n ]$ 和 $2 h [ n - 1 ]$ 两个序列，它们分别示于图2.3(b)。在每个n值上相加这两个序列就得到 $\gamma [ n ]$ ，如图2.3(c)所示。

---

## 第 73 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _61661e0bdaa5cf8b5b58f61dc3e39717a6464d723dc210f3519ba38637734164.jpg) ![](images/part01_1ebb4088fdfbb1fbbedc4ec8696295b7bd42026378f72ba17a87

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _04083159c090834adbcc6784cba633371c259a9723a9d3ef515bd3fcf64cc5b0.jpg) ![](images/part01_f8370671b651583ab03baa4cd467bfd154ad661e23f018878b8a

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _647460749b565145047375fc52ea483fbcfa27a2776d092107f7cef4e31e5839.jpg) ![](images/part01_74edc99cd717e2f3bdfce558b310ef6351c055cf21b5ba5bce5b

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: - 1 ]\tag{2.8} $$ 在求 $\gamma [ n ]$ 时仅涉及两个单位脉冲响应的移位和加权的结果，即 $0 . 5 h [ n ]$ 和 $2 h [ n - 1 ]$ 两个序列，它们分别示于图2.3(b)。在每个n值上相加这两个序列就得到 $\gamma [ n ]$ ，如图2.3(c)所示。 ![](images/part01_545a724e7ee0b08ebe0b11014c483d07732902cdc30dc40c94a8

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _545a724e7ee0b08ebe0b11014c483d07732902cdc30dc40c94a874df622e22be.jpg) (c) ![](images/part01_abee9d3a85807728e7d7222555aee35980a8e865054fba

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _effcbd46e2ee8c7c51367d5d0921d74f9c3b76e0c2dcaa490feb30d5796e8f6f.jpg) ![](images/part01_ac2e4ffe44f10e32bf42db57c8485836cf2e399670a7b974b585

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 99cd717e2f3bdfce558b310ef6351c055cf21b5ba5bce5b3d6efa2f6df4.jpg) (c) (d) 图2.2 由式(2.3)表示的离散时间线性系统响应的图解表示 利用在每个单独输出样本上的叠加求和的结果，可以得出另一种有用的方法，即用卷积和来想象 $\gamma [ n ]$ 的计算。现在具体考虑对某个特定的n值求 $\gamma [ n ]$ 的问题。用图来展现这种计算的一种特别有用的方式是一开始

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _aacac2d854a599b93ba66882727a7974be45d1d770ca6703e05991a4d1455157.jpg) (c) ![](images/part01_c2449c8c34074039e83caf6b8c4a43973e753c99a2c309

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d) 图2.2 由式(2.3)表示的离散时间线性系统响应的图解表示
Context: 利用在每个单独输出样本上的叠加求和的结果，可以得出另一种有用的方法，即用卷积和来想象 $\gamma [ n ]$ 的计算。现在具体考虑对某个特定的n值求 $\gamma [ n ]$ 的问题。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: - 1 ]$ 两个序列，它们分别示于图2.3(b)。在每个n值上相加这两个序列就得到 $\gamma [ n ]$ ，如图2.3(c)所示。 ![](images/part01_aacac2d854a599b93ba66882727a7974be45d1d770ca6703e059

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _1ebb4088fdfbb1fbbedc4ec8696295b7bd42026378f72ba17a87bbeb472d5b4a.jpg) (c) (d) 图2.2 由式(2.3)表示的离散时间线性系统响应的图解表示 利用在每个单独输出样本上的叠加求和的结果，可以得出

[图像描述] part01_04083159c090834adbcc6784cba633371c259a9723a9d3ef515bd3fcf64cc5b0.jpg

离散序列h1[n]杆状图，横轴n；n=0处为高正向冲激，n=1附近为向下负冲激，两侧分布小黑点表示取值。

[图像描述] part01_1ebb4088fdfbb1fbbedc4ec8696295b7bd42026378f72ba17a87bbeb472d5b4a.jpg

离散脉冲x[0]δ[n]，n=0处一根向上冲激杆，两侧为零点序列，横轴n。

[图像描述] part01_545a724e7ee0b08ebe0b11014c483d07732902cdc30dc40c94a874df622e22be.jpg

序列x[-1]δ[n+1]，n=-1处向下冲激、n=0处实心点，横轴n。

[图像描述] part01_61661e0bdaa5cf8b5b58f61dc3e39717a6464d723dc210f3519ba38637734164.jpg

离散序列x[n]，n=1处高正值杆、n=-1处负值杆，其余为零点。

[图像描述] part01_647460749b565145047375fc52ea483fbcfa27a2776d092107f7cef4e31e5839.jpg

离散序列h₋₁[n]，n=0处高正值杆、n=1、2处依次降低、n=-1处负值杆。

[图像描述] part01_74edc99cd717e2f3bdfce558b310ef6351c055cf21b5ba5bce5b3d6efa2f6df4.jpg

离散序列x[0]h₀[n]，n=0处高正值杆，两侧为零点，横轴n。

[图像描述] part01_aacac2d854a599b93ba66882727a7974be45d1d770ca6703e05991a4d1455157.jpg

序列x[-1]h₋₁[n]，n=-1处高正值杆、n=0、1处负值杆。

[图像描述] part01_ac2e4ffe44f10e32bf42db57c8485836cf2e399670a7b974b5856616d10489f0.jpg

序列x[1]δ[n-1]，n=1处向上冲激杆，横轴n。

[图像描述] part01_effcbd46e2ee8c7c51367d5d0921d74f9c3b76e0c2dcaa490feb30d5796e8f6f.jpg

序列h₀[n]，n=0处高正值杆、n=-1处负值杆。

[图像描述] part01_f8370671b651583ab03baa4cd467bfd154ad661e23f018878b8a6d4590947809.jpg

序列x[1]h₁[n]，n=0处高正值杆、n=1、2处负值杆。

用图来展现这种计算的一种特别有用的方式是一开始就将信号 ${ \pmb x } \left[ { \pmb k } \right]$ 和 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 都看成k的函数，将它们相乘就得到序列$\pmb { \mathscr { g } } [ \pmb { k } ] = \pmb { x } [ \pmb { k } ] \pmb { h } [ \pmb { n } - \pmb { k } ]$ ，它可看成在每一个时刻k，输入 ${ \pmb x } [ k ]$ 对输出在时刻n做出的贡献，这样就能得出如下结论:将全部 $\pmb { g } [ k ]$ 序列中的样本值相加就是在所选定的时刻n的输出值。

由此，为了对 $\gamma [ n ]$ 计算出对所有的n时的值，就需要对每个n值重复这一过程。所

(c)

(d)
图2.2 由式(2.3)表示的离散时间线性系统响应的图解表示

利用在每个单独输出样本上的叠加求和的结果，可以得出另一种有用的方法，即用卷积和来想象 $\gamma [ n ]$ 的计算。现在具体考虑对某个特定的n值求 $\gamma [ n ]$ 的问题。

现在具体考虑对某个特定的n值求 $\gamma [ n ]$ 的问题。用图来展现这种计算的一种特别有用的方式是一开始就将信号 ${ \pmb x } \left[ { \pmb k } \right]$ 和 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 都看成k的函数，将它们相乘就得到序列$\pmb { \mathscr { g } } [ \pmb { k } ] = \pmb { x } [ \pmb { k } ] \pmb { h } [ \pmb { n } - \pmb { k } ]$ ，它可看成在每一个时刻k，输入 ${ \pmb x } [ k ]$ 对输出在时刻n做出的贡献，这样就能得出如下结论:将全部 $\pmb { g } [ k ]$ 序列中的样本值相加就是在所选定的时刻n的输出值。由此，为了对 $\gamma [ n ]$ 计算出对所有的n时的值，就需要对每个n值重复这一过程。

由此，为了对 $\gamma [ n ]$ 计算出对所有的n时的值，就需要对每个n值重复这一过程。所幸的是，对 ${ \pmb x } [  { \pmb k } ]$ 和$h [ n - k ]$ ，将它们看成k的函数，改变n值可以有一个非常简单的图解表示。下面的例子用来说明这一点，并利用前面提到的观点来求卷积和。

---

## 第 74 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 2 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 2 - k ] = 0 . 5 + 2 . 0 = 2 . 5\tag{2.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { \pmb x } [ k ]$ 对输出在时刻n做出的贡献，这样就能得出如下结论:将全部 $\pmb { g } [ k ]$ 序列中的样本值相加就是在所选定的时刻n的输出值。由此，为了对 $\gamma [ n ]$ 计算出对所有的n时的值，就需要对每个n值重复这一过程。所幸的是，对 ${ \pmb x } [ { \pmb k } ]$ 和$h [ n - k ]$ ，将它们看成k的函数，改变n值可以有一个非常简单的图解表示。下面的例子用来说明这一点，并利用前面提到的观点来求卷积和。 (a) ![](images/part01_989415a43884ea57d22039a3cab81d96608b086bb5b346

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.3（a)线性时不变系统的单位脉冲响应 $\tilde { h } [ n ]$ 及其输入 ${ \pmb x } [ n ] ; ( { \bf b } )$ 对 ${ \pmb x } [ 0 ] = 0 . 5$ 和 $\pmb { x } \left[ 1 \right] = 2$ 的响应0.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 由此，为了对 $\gamma [ n ]$ 计算出对所有的n时的值，就需要对每个n值重复这一过程。所幸的是，对 ${ \pmb x } [ { \pmb k } ]$ 和$h [ n - k ]$ ，将它们看成k的函数，改变n值可以有一个非常简单的图解表示。下面的例子用来说明这一点，并利用前面提到的观点来求卷积和。 (a) ![](images/part01_2d679f395b7f5c0f08a16a8ad063ff46c90a5851fd22b1

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: k ]$ ，将它们看成k的函数，改变n值可以有一个非常简单的图解表示。下面的例子用来说明这一点，并利用前面提到的观点来求卷积和。 (a) 图2.3（a)线性时不变系统的单位脉冲响应 $\tilde { h } [ n ]$ 及其输入 ${ \pmb x } [ n ] ; (

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 0 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 0 - k ] = 0 . 5\tag{2.9}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: d5ed3e95f7a4b560d76571e3e3cc91586519abfbd09fc92de3ebb2d4468.jpg) (a) 图2.3（a)线性时不变系统的单位脉冲响应 $\tilde { h } [ n ]$ 及其输入 ${ \pmb x } [ n ] ; ( { \bf b } )$ 对 ${ \pmb x } [ 0 ] = 0 . 5$ 和 $\pmb { x } \left[ 1 \right] = 2$ 的响应0. $5 h

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 3 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 3 - k ] = 2 . 0\tag{2.12}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 1 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 1 - k ] = 0 . 5 + 2 . 0 = 2 . 5\tag{2.10}
$$

[图像描述] part01_222a8d5ed3e95f7a4b560d76571e3e3cc91586519abfbd09fc92de3ebb2d4468.jpg

离散序列h[n]，n=0、1、2处为高度1的竖杆，其余n取值处为零，横轴n。

[图像描述] part01_790c534d0373cdee10bf18d901014b253043da7f3dd6c6adca4bc792af17bd13.jpg

序列0.5h[n]，n=0、1、2处为高度0.5的竖杆。

[图像描述] part01_989415a43884ea57d22039a3cab81d96608b086bb5b346616a50fc5ff9173774.jpg

序列2h[n-1]，n=1、2、3处高竖杆并标2，横轴n。

5$ 和 $\pmb { x } \left[ 1 \right] = 2$ 的响应0. $5 h [ n ]$ 和 $2 h [ n - 1 ]$ ；(c)总的响应 $\gamma [ n ]$ 就是(b)的和
Context: 例2.2 重新考虑例2.1中的卷积问题。序列 ${ \pmb x } [ k ]$ 示于图 $2 .

4 ( \mathsf { a } )$ ;而序列 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 看成固定n时k的函数，对于几个不同的n值的序列示于图 $2 . 4 ( \mathbf { b } ) _ { \circ }$ 在画这些序列时已经用到了这一点，就是 $h [ n - k ]$ 是单位脉冲响应 $\displaystyle h [ k ]$ 的时间反转与移位。

随着k的增加，宗量 $n - k$ 减小，这就说明了需要对 $\displaystyle h [ k ]$ 进行一个时间反转。知道了这一点，为了画出信号 $h [ n - k ]$ ，仅仅需要确定对某个特定h值的 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 值就够了，例如，在 $\pmb { k } = \pmb { n }$ 时，宗量 $\pmb { n } - \pmb { k }$ 等于 $\m

(a)





图2.3（a)线性时不变系统的单位脉冲响应 $\tilde { h } [ n ]$ 及其输入 ${ \pmb x } [ n ] ; ( { \bf b } )$ 对 ${ \pmb x } [ 0 ] = 0 . 5$ 和 $\pmb { x } \left[ 1 \right] = 2$ 的响应0. $5 h [ n ]$ 和 $2 h [ n - 1 ]$ ；(c)总的响应 $\gamma [ n ]$ 就是(b)的和

例2.2 重新考虑例2.1中的卷积问题。序列 ${ \pmb x } [ k ]$ 示于图 $2 . 4 ( \mathsf { a } )$ ;而序列 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 看成固定n时k的函数，对于几个不同的n值的序列示于图 $2 . 4 ( \mathbf { b } ) _ { \circ }$ 在画这些序列时已经用到了这一点，就是 $h [ n - k ]$ 是单位脉冲响应 $\displaystyle h [ k ]$ 的时间反转与移位。

随着k的增加，宗量 $n - k$ 减小，这就说明了需要对 $\displaystyle h [ k ]$ 进行一个时间反转。知道了这一点，为了画出信号 $h [ n - k ]$ ，仅仅需要确定对某个特定h值的 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 值就够了，例如，在 $\pmb { k } = \pmb { n }$ 时，宗量 $\pmb { n } - \pmb { k }$ 等于 $\mathbf { 0 } _ { \mathrm { o } }$ 于是，如果画出了信号$h [ - k ]$ ，只是将它右移 $n ( n > 0$ 时)，或左移 $n ( n < 0$ 时)，就得到了信号 $\pmb { h } [ \pmb { n } - \pmb { k } ]$ 。图2.4(b)画出了$n < 0 , n = 0 , 1 , 2 , 3$ 和 $\pmb { n } > 3$ 时的结果。

图2.4(b)画出了$n < 0 , n = 0 , 1 , 2 , 3$ 和 $\pmb { n } > 3$ 时的结果。

对于任何具体的n值，画出了 ${ \pmb x } [ { \pmb k } ]$ 和 $h [ n - k ]$ 之后，将这两个信号相乘并在全部k值上相加。对该例来说，对于 $n < 0$ ，由图2.4看出，因为 ${ \pmb x } \left[ { \pmb k } \right]$ 和 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 的非零值都不重合，所以$x [ k ] h [ n - k ] = 0$ ，结果就是 $\pmb { n } < \mathbf { 0 }$ 时 $\scriptstyle { y [ n ] = 0 }$ 。对于 $\pmb { n = 0 }$ ，因为序列 ${ \pmb x } [ k ]$ 与序列 $h [ 0 - k ]$ 的乘积仅有一个非零样本，其值为0.5，所以有

$$
y [ 0 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 0 - k ] = 0 .

5，所以有

$$
y [ 0 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 0 - k ] = 0 . 5\tag{2.9}
$$

序列 ${ \pmb x } [ k ]$ 与序列 $h [ 1 - k ]$ 的乘积有两个非零样本，相加之后得

$$
y [ 1 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 1 - k ] = 0 . 5 + 2 . 0 = 2 . 5\tag{2.10}
$$

类似地有

$$
y [ 2 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 2 - k ] = 0 . 5 + 2 . 0 = 2 . 5\tag{2.11}
$$

和

$$
y [ 3 ] = \sum _ { k = - \infty } ^ { \infty } x [ k ] h [ 3 - k ] = 2 .

0\tag{2.12}
$$

最后，对于 $n > 3$ ，乘积 ${ \pmb x } [ k ] h [ n - k ]$ 对于所有的k都是零，由此可得 $n > 3$ 时 $\gamma [ n ] = 0 _ { \circ }$ 所得到的输出值与例2.1中得到的相同。

---

## 第 75 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.5 例 2.3 中的信号 $\pmb { x } [ \pmb { n } ]$ 和 $\pmb { h } [ \pmb { n } ]$
Context: 于是，对于所有的n就有 第 2 章 线性时不变系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { k } , } & { 0 \leqslant k \leqslant n } \\
 { 0 , } & { \ddagger \ddagger \vdots } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版) 图2.4 对于图2.3 中信号 $\pmb { h } [ \pmb { n } ]$ 和 $\pmb { x } [ n ]$ ，式(2.6)的说明。(a)信号 ${ \pmb x } [ { \pmb k } ]$ ;(b) 将 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 看成固定n时k的函数，对于几个n值 $\left( n < 0 ; n = 0 , 1 , 2 , 3 ; n > 3 \right)$ 时的信号 $\cdot h \left[ n - k \right]$ ，这些信号都是由 $\displaystyle h [ k ]$ 的反转和移位来得出的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { k } = { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } } , \qquad n \geqslant 0\tag{2.13}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { { x } [ n ] = \alpha ^ { n } u [ n ] } } \\
 { { { h } [ n ] = u [ n ] } } \end{array}
$$

[图像描述] part01_61b81163234450213ab30bc77c45c7da81588d1bcdf476a36b083a4147e4a311.jpg

多行离散标准序列组图，含δ[n]、u[n]等及其移位与组合，横轴n。

对每个n值的 $\cdot y [ n ]$ 是将图(a) 中的 $\mathbf { \dot { x } } [ k ]$ 与图(b)中的 $h [ n - k ]$ 相乘，然后在全部k值上将乘积相加后得出的。这个例子的计算在例2.2中已详细做过

图2.4 对于图2.3 中信号 $\pmb { h } [ \pmb { n } ]$ 和 $\pmb { x } [ n ]$ ，式(2.6)的说明。(a)信号 ${ \pmb x } [ { \pmb k } ]$ ;(b) 将 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 看成固定n时k的函数，对于几个n值 $\left( n < 0 ; n = 0 , 1 , 2 , 3 ; n > 3 \right)$ 时的信号 $\cdot h \left[ n - k \right]$ ，这些信号都是由 $\displaystyle h [ k ]$ 的反转和移位来得出的。对每个n值的 $\cdot y [ n ]$ 是将图(a) 中的 $\mathbf { \dot { x } } [ k ]$ 与图(b)中的 $h [ n - k ]$ 相乘，然后在全部k值上将乘积相加后得出的。这个例子的计算在例2.2中已详细做过

例2.

这个例子的计算在例2.2中已详细做过

例2.3 已知输入 $\pmb { x } [ \pmb { n } ]$ 和单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ 为

$$
\begin{array} { l } { { { x } [ n ] = \alpha ^ { n } u [ n ] } } \\
 { { { h } [ n ] = u [ n ] } } \end{array}
$$

其中 $0 < \alpha < 1$ 。图2.5中画出了这两个信号。为了帮助我们想象并计算这两个信号的卷积，在图2.6 中已经画出了x[k]，h[ - k]， $h \left[ \mathbf { \epsilon } - 1 \mathbf { \epsilon } - k \mathbf { \epsilon } \right]$ 和 $h \left[ 1 - k \right]$ (也就是 $n = 0 , \mathit { \Theta } - 1$ 和+1时的$h [ n - k ] )$ ，以及最后对任意正n和负n值时的 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 。由这个图可知，对于 $n < 0 ,

由这个图可知，对于 $n < 0 , \ x [ \ k ]$ 和$\pmb { h } [ \pmb { n } - \pmb { k } ]$ 的非零部分没有任何重合，所以对于 $n < 0$ 而言， ${ \pmb x } \left[ { \pmb k } \right] { \pmb h } \left[ { \pmb n } - { \pmb k } \right]$ 对于所有的k值都为零，由式(2.6)可 $\hbar \pmb { n } < 0$ 时 $\scriptstyle { y [ n ] = 0 }$ 。对于 $\scriptstyle n \geqslant 0$

$$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { k } , } & { 0 \leqslant k \leqslant n } \\
 { 0 , } & { \ddagger \ddagger \vdots } \end{array} \right. }

} & { 0 \leqslant k \leqslant n } \\
 { 0 , } & { \ddagger \ddagger \vdots } \end{array} \right. }
$$

因此，对于 $\scriptstyle n \geqslant 0$

$$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { k }
$$

利用习题1.54的结果，就可写成

$$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { k } = { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } } , \qquad n \geqslant 0\tag{2.13}
$$

于是，对于所有的n就有

图 2.5 例 2.3 中的信号 $\pmb { x } [ \pmb { n } ]$ 和 $\pmb { h } [ \pmb { n } ]$

---

## 第 76 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _763499563fa0d6c6bf61fbb7e25d71abf422b6dc66119a59702113864e06df55.jpg) 图2.6 计算例2.3 卷积和的图解说明 图 2.7 例 2.3 的输出 卷积运算有时也用序列 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 沿 ${ \pmb x } [ k ]$ 的“滑动”来说明。例如，对某一n值，比如 ${ \pmb n } =

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _eda2d5b62709a90c3a01609a4294dcd0673c2cc17fd0663b1f03ae3c8a1f42b7.jpg) 图2.6 计算例2.3 卷积和的图解说明 ![](images/part01_b0cef2841767d11e412a20e299c21

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _7c6d1eb44f02b53f258738c500ce7f91bb673a95d6911ea743bca6da507c34f6.jpg) 图2.6 计算例2.3 卷积和的图解说明 图 2.7 例 2.3 的输出 卷积运算有时也用序列 $\pmb { h } \left[

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: } { 1 - \alpha } } { \bigg ) } u [ n ] $$ 信号 $\gamma [ n ]$ 如图2.7所示。 ![](images/part01_0ce3830ad049ff3b95fa068231076758c8cf2216d29ca49dd3ef

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 和 $\pmb { h } [ \pmb { n } ]$ $$ y [ n ] = { \bigg ( } { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } } { \bigg ) } u [ n ] $$ 信号 $\gamma [ n ]$ 如图2.7所示。 ![](images/part01_644b4dde4ee9dc680ab70221a721add30e56b15346e2a65f822a

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.6 计算例2.3 卷积和的图解说明 图 2.7 例 2.3 的输出
Context: 54

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \bigg ( } { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } } { \bigg ) } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号 $\gamma [ n ]$ 如图2.7所示。

[图像描述] part01_0ce3830ad049ff3b95fa068231076758c8cf2216d29ca49dd3efe64c2647c919.jpg

离散序列|h[n-k]|杆图，标注n<0，谱线集中在0点左侧，横轴为k，右侧为零点序列。

[图像描述] part01_1e21e334c208a11d93551c30bfa21232fa47b4517288e3dae132880ee5eba7da.jpg

离散序列x[-k+4]，k=0之前为一排密集竖杆，k≥0后为零点，横轴k。

[图像描述] part01_644b4dde4ee9dc680ab70221a721add30e56b15346e2a65f822abe7307eae0cb.jpg

离散序列h[n-k]，标注n>0，k<0处一排等高竖杆、k≥0为零点。

[图像描述] part01_763499563fa0d6c6bf61fbb7e25d71abf422b6dc66119a59702113864e06df55.jpg

序列h₁[-k]，k≤0处一排等高竖杆、k>0为零点。

[图像描述] part01_7c6d1eb44f02b53f258738c500ce7f91bb673a95d6911ea743bca6da507c34f6.jpg

序列h[-k]，k<0处等高竖杆、k≥0为零点。

[图像描述] part01_eda2d5b62709a90c3a01609a4294dcd0673c2cc17fd0663b1f03ae3c8a1f42b7.jpg

指数衰减序列x[k]=a^k u[k]，k≥0竖杆逐级衰减。

$$
y [ n ] = { \bigg ( } { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } } { \bigg ) } u [ n ]
$$

信号 $\gamma [ n ]$ 如图2.7所示。













图2.6 计算例2.3 卷积和的图解说明
图 2.7 例 2.3 的输出

---

## 第 77 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left\{ \begin{array} { l l } { \alpha ^ { n } , \qquad } & { 0 \leqslant n \leqslant 6 } \\
 { 0 , \qquad } & { \ddagger \dag \notin } \end{array} \right.
$$ 对于某个正的 $\pmb { \alpha } > 1$ 的值，这两个信号如图2.8所示。为了计算这两个信号的卷积，将n分成5个不同的区间来考虑比较方便，如图2.9所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left\{ \begin{array} { l l } { \alpha ^ { n } , \qquad } & { 0 \leqslant n \leqslant 6 } \\
 { 0 , \qquad } & { \ddagger \dag \notin } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { 4 } \alpha ^ { n - k }\tag{2.15}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } , \qquad } & { 0 \leqslant k \leqslant 4 } \\
 { 0 , } & { \qquad \sharp \notin \# } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } , } & { ( n - 6 ) \leqslant k \leqslant 4 } \\
 { 0 , } & { \ddagger \notin \Psi } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , \qquad } & { 0 \leqslant n \leqslant 4 } \\
 { 0 , \qquad } & { \ddagger \nmid t \nequiv } } \end{array}  \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } , \qquad } & { 0 \leqslant k \leqslant n } \\
 { 0 , } & { \qquad \ddagger 4 \notin k } \right.} \end{array}  
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { n - k }\tag{2.14}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { r = 0 } ^ { n } \alpha ^ { r } = { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \alpha ^ { n } \sum _ { k = 0 } ^ { 4 } ( \alpha ^ { - 1 } ) ^ { k } = \alpha ^ { n } { \frac { 1 - \left( \alpha ^ { - 1 } \right) ^ { 5 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { n + 1 } } { 1 - \alpha } }\tag{2.16}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = n - 6 } ^ { 4 } \alpha ^ { n - k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 区间1 对于 $\pmb { n } < \mathbf { 0 }$ ，由于 ${ \pmb x } [ k ]$ 与 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 的非零部分无任何重合，故 $\scriptstyle \left[ n \right] = 0$ 区间2 对于 $0 \leqslant n \leqslant 4$

[图像描述] part01_3070c5c86706ec74b4bb71989f06c589b5ebff294529b404abc968d650a0c5b7.jpg

离散序列x[n]，n=0至5为等高竖杆，其余n处为零点，横轴n。

[图像描述] part01_ced94f826a8f577883dfd0a8e86df72b13e158dc0b68b2660e56e5631c1ba45a.jpg

离散序列h[n]，n=0至7为正值竖杆且幅度先增后有高峰。

卷积运算有时也用序列 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 沿 ${ \pmb x } [ k ]$ 的“滑动”来说明。例如，对某一n值，比如 ${ \pmb n } = { \pmb n } _ { \bf 0 }$ 已经求得了 $\gamma [ n ]$ ，这就是说已经画出了信号 $\pmb { h } \big [ \pmb { n _ { 0 } } - \pmb { k } \big ]$ ，将它与 ${ \pmb x } [ k ]$ 相乘，并对所有的k值将乘积相加。现在想要求下一个n值，即 $\pmb { n = n _ { 0 } + 1 }$ 时的 $\gamma [ n ]$ 。

现在想要求下一个n值，即 $\pmb { n = n _ { 0 } + 1 }$ 时的 $\gamma [ n ]$ 。这时就需要画出信号 $\pmb { h } \left[ \left( n _ { 0 } + 1 \right) - k \right]$ 然而这时只需要将信号 $\pmb { h } \big [ \pmb { n } _ { 0 } - \pmb { k } \big ]$ 右移一点即可；对于接踵而来的每一个n值，继续这一过程，把$h [ n - k ]$ 一点一点地向右移，再与 ${ \pmb x } [ k ]$ 相乘，并对所有的k将全部乘积相加即可。

例2.4 作为一个深入一些的例子，考虑如下两个序列：

$$
x [ n ] = \left\{ { \begin{array} { l l } { 1 , \qquad } & { 0 \leqslant n \leqslant 4 } \\
 { 0 , \qquad } & { \ddagger \nmid t \nequiv } } \end{array}  \right.

\qquad } & { \ddagger \nmid t \nequiv } } \end{array}  \right.
$$

和

$$
h [ n ] = \left\{ \begin{array} { l l } { \alpha ^ { n } , \qquad } & { 0 \leqslant n \leqslant 6 } \\
 { 0 , \qquad } & { \ddagger \dag \notin } \end{array} \right.
$$



对于某个正的 $\pmb { \alpha } > 1$ 的值，这两个信号如图2.8所示。为了计算这两个信号的卷积，将n分成5个不同的区间来考虑比较方便，如图2.9所示。

区间1 对于 $\pmb { n } < \mathbf { 0 }$ ，由于 ${ \pmb x } [ k ]$ 与 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 的非零部分无任何重合，故 $\scriptstyle \left[ n \right] = 0$

区间2 对于 $0 \leqslant n \leqslant 4$

$$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } , \qquad } & { 0 \leqslant k \leqslant n } \\
 { 0 , } & { \qquad \ddagger 4 \notin k } \right.}

\end{array}  
$$

图 2.8 例2.4 中待卷积的信号

因此，在该区间内

$$
y [ n ] = \sum _ { k = 0 } ^ { n } \alpha ^ { n - k }\tag{2.14}
$$

利用有限项求和公式(2.13)可以求出这个和。具体 $\mathcal { F } \frac { \texttt { i } } { \texttt { i } }$ ，将式(2.14) 中的求和变量由k 置换成$r = n - k$ ，得到

$$
y [ n ] = \sum _ { r = 0 } ^ { n } \alpha ^ { r } = { \frac { 1 - \alpha ^ { n + 1 } } { 1 - \alpha } }
$$

区间3 对于 $n > 4$ ，但 $n - 6 \leqslant 0$ ，即 $4 < n \leqslant 6$ ，这时

$$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } , \qquad } & { 0 \leqslant k \leqslant 4 } \\
 { 0 , } & { \qquad \sharp \notin \# } \end{array} \right. }

$$

则在该区间内

$$
y [ n ] = \sum _ { k = 0 } ^ { 4 } \alpha ^ { n - k }\tag{2.15}
$$

再次利用式(2.13)的求和公式来求式(2.15)，为此将式(2.15)中的 $\alpha ^ { n }$ 常数因子提出来后可得

$$
y [ n ] = \alpha ^ { n } \sum _ { k = 0 } ^ { 4 } ( \alpha ^ { - 1 } ) ^ { k } = \alpha ^ { n } { \frac { 1 - \left( \alpha ^ { - 1 } \right) ^ { 5 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { n + 1 } } { 1 - \alpha } }\tag{2.16}
$$

区间4 对于 $n > 6$ ，但 ${ n - 6 } \leqslant 4$ ，即 $6 < n \leqslant 1 0$ ，这时

$$
x [ k ] h [ n - k ] = { \left\{ \begin{array} { l l } { \alpha ^ { n - k } ,

} & { ( n - 6 ) \leqslant k \leqslant 4 } \\
 { 0 , } & { \ddagger \notin \Psi } \end{array} \right. }
$$

所以

$$
y [ n ] = \sum _ { k = n - 6 } ^ { 4 } \alpha ^ { n - k }
$$

---

## 第 78 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: = { \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } } $$ ![](images/part01_8dee3ec3e3ee8f1cb494e502bda07b2bf03a1f7a252c07118e52

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { \infty } \alpha ^ { k } = { \frac { 1 } { 1 - \alpha } } , \quad 0 < | \alpha | < 1\tag{2.20}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \left\{ \begin{array} { l l } { 0 , } & { n < 0 } \\
 { \displaystyle 1 - \alpha ^ { n + 1 } , } & { 0 \leqslant n \leqslant 4 } \\
 { 1 - \alpha } & { 0 < n \leqslant 4 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { n + 1 } } { 1 - \alpha } , } & { 4 < n \leqslant 6 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } , } & { 6 < n \leqslant 1 0 } \\
 { 0 , } & { 1 0 < n } \end{array} \right. }
$$ 整个 $\gamma [ n ]$ 如图2.10所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 2 ^ { n } u [ - n ]\tag{2.17}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _8af2c2f27f63da14c2b30d763a3ba79ca8827b7a911e2dedb098fd859e0ac66e.jpg) 图2.9 例2.4卷积的图解说明 区间5 对于 $n - 6 > 4$ ，即 $n > 1 0$ ${ \pmb x } [ k ]$ 和 $\pmb { h } [ \pmb { n } - \pmb { k } ]$ 的非零部分没有任何重合，所以y[n] = 0 综合以上所得， $\gamma [ n ]$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { r = 0 } ^ { 1 0 ^ { - n } } \alpha ^ { 6 ^ { - r } } = \alpha ^ { 6 } \sum _ { r = 0 } ^ { 1 0 ^ { - n } } ( \alpha ^ { - 1 } ) ^ { r } = \alpha ^ { 6 } { \frac { 1 - \alpha ^ { n - 1 1 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _4ba574ba2489e9a23a2c91318722549677687b58d904342ee13f93e6cf9fe716.jpg) 图2.9 例2.4卷积的图解说明 区间5 对于 $n - 6 > 4$ ，即 $n > 1 0$ ${ \pmb x } [ k ]$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ^ { r } = \alpha ^ { 6 } { \frac { 1 - \alpha ^ { n - 1 1 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } } $$ ![](images/part01_262a48d56ea0fb08db3982d49515994c1ba4bb99074e3a90d8e1

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { 0 } x [ k ] h [ n - k ] = \sum _ { k = - \infty } ^ { 0 } 2 ^ { k }\tag{2.19}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.9 例2.4卷积的图解说明
Context: 区间5 对于 $n - 6 > 4$ ，即 $n > 1 0$ ${ \pmb x } [ k ]$ 和 $\pmb { h } [ \pmb { n } - \pmb { k } ]$ 的非零部分没有任何重合，所以y[n] = 0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h \{ n \} = u [ n ]\tag{2.18}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \left\{ \begin{array} { l l } { 0 , } & { n < 0 } \\
 { \displaystyle 1 - \alpha ^ { n + 1 } , } & { 0 \leqslant n \leqslant 4 } \\
 { 1 - \alpha } & { 0 < n \leqslant 4 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { n + 1 } } { 1 - \alpha } , } & { 4 < n \leqslant 6 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } , } & { 6 < n \leqslant 1 0 } \\
 { 0 , } & { 1 0 < n } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { r = 0 } ^ { 1 0 ^ { - n } } \alpha ^ { 6 ^ { - r } } = \alpha ^ { 6 } \sum _ { r = 0 } ^ { 1 0 ^ { - n } } ( \alpha ^ { - 1 } ) ^ { r } = \alpha ^ { 6 } { \frac { 1 - \alpha ^ { n - 1 1 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } }
$$

[图像描述] part01_06a60b360f73e6aace6640b8fa1ecc8729d77ae1be48ba969c32f002f29d5566.jpg

离散序列|h[n-k]|杆图，标注0≤n≤4，脉冲集中在n=-6至0区间并逐渐变化，横轴为k。

[图像描述] part01_1a30ad8953874fac0c88b51ddde15f602718453a6187a98a1acc724e9a0d4f7e.jpg

离散序列y[n]杆图，横轴n从4到10先升后降，n=6附近最高，两侧为零点。

[图像描述] part01_262a48d56ea0fb08db3982d49515994c1ba4bb99074e3a90d8e187181c855f68.jpg

离散序列|h[n-k]|杆图，标注6<n<10，脉冲集中在n=6附近，横轴k。

[图像描述] part01_4ba574ba2489e9a23a2c91318722549677687b58d904342ee13f93e6cf9fe716.jpg

离散序列|x[k]|，k=0至4处为等高竖杆，横轴k，幅度有刻度标注。

[图像描述] part01_79a014a880443226543924f7ea98d81d6b384fb9113dac31e83f530835693290.jpg

离散序列|h[n-k]|，标注4<n<6，脉冲集中在n=6附近。

[图像描述] part01_8af2c2f27f63da14c2b30d763a3ba79ca8827b7a911e2dedb098fd859e0ac66e.jpg

序列|h[n-k]|，标注n<0，脉冲集中在n=-6至0区间。

$r = k - n + 6$ ，再利用式(2.13)来求这个和式，可得

$$
y [ n ] = \sum _ { r = 0 } ^ { 1 0 ^ { - n } } \alpha ^ { 6 ^ { - r } } = \alpha ^ { 6 } \sum _ { r = 0 } ^ { 1 0 ^ { - n } } ( \alpha ^ { - 1 } ) ^ { r } = \alpha ^ { 6 } { \frac { 1 - \alpha ^ { n - 1 1 } } { 1 - \alpha ^ { - 1 } } } = { \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } }
$$

图2.9 例2.4卷积的图解说明

区间5 对于 $n - 6 > 4$ ，即 $n > 1 0$ ${ \pmb x } [ k ]$ 和 $\pmb { h } [ \pmb { n } - \pmb { k } ]$ 的非零部分没有任何重合，所以y[n] = 0

综合以上所得， $\gamma [ n ]$ 可归纳如下：

$$
y [ n ] = { \left\{ \begin{array} { l l } { 0 , } & { n < 0 } \\
 { \displaystyle 1 - \alpha ^ { n + 1 } , } & { 0 \leqslant n \leqslant 4 } \\
 { 1 - \alpha } & { 0 < n \leqslant 4 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { n + 1 } } { 1 - \alpha } , } & { 4 < n \leqslant 6 } \\
 { \displaystyle \frac { \alpha ^ { n - 4 } - \alpha ^ { 7 } } { 1 - \alpha } , } & { 6 < n \leqslant 1 0 } \\
 { 0 , } & { 1 0 < n } \end{array} \right. }
$$

整个 $\gamma [ n ]$ 如图2.10所示。

图2.10 例2.4的卷积结果

例2.5 一个线性时不变系统，其输入 ${ \pmb x } [ { \pmb n } ]$ 和单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ 如下：

$$
x [ n ] = 2 ^ { n } u [ - n ]\tag{2.17}
$$

$$
h \{ n \} = u [ n ]\tag{2.18}
$$

序列 ${ \pmb x } [ k ]$ 和 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 作为k的函数画在图2.11(a)中，注意， ${ \pmb x } [ k ]$ 对于 $k > 0$ 是零，而 $\pmb { h } [ \pmb { n } - \pmb { k } ]$ 对于 $k > n$ 是零。同时还能看到，无论n为何值，序列 ${ \pmb x } \big [ { \pmb k } \big ] { \pmb h } \big [ { \pmb n } - { \pmb k } \big ]$ 沿k轴总是有非零的样本值。

当$\scriptstyle n \geqslant 0$ 时 ${ \pmb x } [ k ] { \pmb h } [ { \pmb n } - { \pmb k } ]$ 在 ${ k { \leqslant 0 } }$ 区间内有非零的样本值，于是对 $\scriptstyle n \geqslant 0$ 就有

$$
y [ n ] = \sum _ { k = - \infty } ^ { 0 } x [ k ] h [ n - k ] = \sum _ { k = - \infty } ^ { 0 } 2 ^ { k }\tag{2.19}
$$

式(2.19)是一个无穷项的和式，可以用无限项求和公式(infinite sum formula)

$$
\sum _ { k = 0 } ^ { \infty } \alpha ^ { k } = { \frac { 1 } { 1 - \alpha } } , \quad 0 < | \alpha | < 1\tag{2.20}
$$

将式(2.19)中的求和变量由k置换为 $r = - k$ ，可得

---

## 第 79 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = - \infty } ^ { 0 } 2 ^ { k } = \sum _ { r = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { r } = { \frac { 1 } { 1 - ( 1 / 2 ) } } = 2\tag{2.21}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，对于 $n { \geqslant } 0$ $\gamma [ n ]$ 为常数2。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { l = - n } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { l } = \sum _ { m = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { m - n } = \left( { \frac { 1 } { 2 } } \right) ^ { - n } \sum _ { m = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { m } = 2 ^ { n } \cdot 2 = 2 ^ { n + 1 }\tag{2.23}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.11 （a) 例2.5 中的序列 $x [ k ]$ 和 h[n − k];(b) 输出结果 $\gamma [ n ]$
Context: 当 $n < 0$ 时，对于 $k \leqslant n , \ x [ k ] h [ n - k ]$ 有非零样本值，因此对 $n < 0$ 有

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ] h [ n - k ] = \sum _ { k = - \infty } ^ { n } 2 ^ { k }\tag{2.22}
$$

[图像描述] part01_2cb42981f62fccdde9033b63e8073ab854bb5b2404f418ed1840294b1cc77554.jpg

上下两排离散序列：上排s[k]=2u[k]-u[k-?]含1/16、1/8幅度标注，下排h[n-k]，横轴n、k。

[图像描述] part01_93fc81fc2b48a22bf46be32e2f3c910c22a9da55cb54ad1731b41e89d6ed69fe.jpg

离散序列y[n]，n=1至3为高竖杆，n=-3至-1处标1/16、1/8、1/2、1的递增杆。

$$
\sum _ { k = - \infty } ^ { 0 } 2 ^ { k } = \sum _ { r = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { r } = { \frac { 1 } { 1 - ( 1 / 2 ) } } = 2\tag{2.21}
$$

因此，对于 $n { \geqslant } 0$ $\gamma [ n ]$ 为常数2。





当 $n < 0$ 时，对于 $k \leqslant n , \ x [ k ] h [ n - k ]$ 有非零样本值，因此对 $n < 0$ 有

$$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ] h [ n - k ] = \sum _ { k = - \infty } ^ { n } 2 ^ { k }\tag{2.22}
$$

以 $l = - k$ 和 $m = l + n$ 进行变量置换，再次利用无限项求和公式(2.20)来求式(2.

22}
$$

以 $l = - k$ 和 $m = l + n$ 进行变量置换，再次利用无限项求和公式(2.20)来求式(2.22)，其结果是对于 $n < 0$ 为

$$
y [ n ] = \sum _ { l = - n } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { l } = \sum _ { m = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { m - n } = \left( { \frac { 1 } { 2 } } \right) ^ { - n } \sum _ { m = 0 } ^ { \infty } \left( { \frac { 1 } { 2 } } \right) ^ { m } = 2 ^ { n } \cdot 2 = 2 ^ { n + 1 }\tag{2.23}
$$

整个 $\gamma [ n ]$ 序列如图2.11(b)所示。

以上这些例子都说明用图解的方法来进行卷积和的计算是很有用的。

11(b)所示。

以上这些例子都说明用图解的方法来进行卷积和的计算是很有用的。另外，卷积和除了给出计算线性时不变系统响应的一种有用方法外，还给出了线性时不变系统一种极其有用的表示，借此可以对线性时不变系统的性质进行深入研究。在2.3节将讨论卷积的某些性质，并且还要研究前一章所介绍的某些系统性质，以便看看对线性时不变系统而言，这些系统性质是如何被表征的。

2.2 连续时间线性时不变系统：卷积积分

与上一节讨论并导出的结果相类似，这一节的目的也是要利用一个连续时间线性时不变系统的单位冲激响应来对系统给出完全的表征。

在离散时间情况下，导出卷积和的关键是离散时间单位脉冲的筛选性质，这就是把一个信号作为一组加权并移位的单位脉冲函数叠加的数学表示式。这样一来，直观上看也就能把离散时间系统当成对这一串单个脉冲的响应。当然，在连续时间情况下没有一个离散的输入序列。然而，正如1.4.2节所讨论的，如果把单位冲激看成它的持续期短到对任何实际物理系统已毫无意义的一个短脉冲理想化的结果，那么就能够利用这些持续期小到难以察觉的理想化脉冲，即冲激，来表示任何连续时间信号。下面将导出这种表示，并接着用与2.1节类似的方式来建立连续时间线性时不变系统的卷积积分表示。

2.2.

1节类似的方式来建立连续时间线性时不变系统的卷积积分表示。

2.2.1 用冲激表示连续时间信号

为了建立与离散时间筛选性质式(2.2)对应的连续时间下的性质，先考虑用一串脉冲或者说阶梯信号 $\hat { x } ( t )$ 来近似 $x ( t )$ ，如图2.12(a)所示。如同离散时间情况一样，对于近似式 $\hat { x } ( t )$ 来说，可以用一串延时脉冲的线性组合来表示，如图2.12(a)至图2.12(e)所示。若定义

---

## 第 80 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: _9a58e6833895306c37a377e3933dfbe9f02bb33bf0cf03169a49757bd833b032.jpg) 图2.12 一个连续时间信号的阶梯形近似 随着Δ逐近于零， $\hat { { \pmb x } } ( t )$ 将越来越近似于 ${ \pmb x } ( t )$ ，最后极限就是x(t)，因此 $$ x ( t ) = \operatorname * { l i m } _ { \Delta 0 } \

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.12 一个连续时间信号的阶梯形近似
Context: 随着Δ逐近于零， $\hat { { \pmb x } } ( t )$ 将越来越近似于 ${ \pmb x } ( t )$ ，最后极限就是x(t)，因此

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: {2.25} $$ 从图2.12中可以看到，与离散时间情况下的式(2.2)一样，式(2.25)右边的和式中对任何t值来说，只有一项为非零。 图2.12 一个连续时间信号的阶梯形近似 随着Δ逐近于零， $\hat { { \pmb x } } ( t )$ 将越来越近似于 ${

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: = - \infty } ^ { \infty } x ( k \Delta ) \delta _ { \Delta } ( t - k \Delta ) \Delta\tag{2.25} $$ 从图2.12中可以看到，与离散时间情况下的式(2.2)一样，式(2.25)右边的和式中对任何t值来说，只有一项为非零。 ![](images/part01_3151bee0c25ad8f07029b359239b5db498f668058a918ec4a93c

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau\tag{2.27}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { x } ( t ) = \sum _ { k = - \infty } ^ { \infty } x ( k \Delta ) \delta _ { \Delta } ( t - k \Delta ) \Delta\tag{2.25}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\delta _ { \Delta } ( t ) = \left\{ \begin{array} { l l } { \frac { 1 } { \Delta } , } & { 0 \leqslant t < \Delta } \\
 { 0 , } & { \ddag \dag \underline { { { \phi } } } } \end{array} \right.\tag{2.24}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 从图2.12中可以看到，与离散时间情况下的式(2.2)一样，式(2.25)右边的和式中对任何t值来说，只有一项为非零。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \operatorname * { l i m } _ { \Delta  0 } \sum _ { k = - \infty } ^ { + \infty } x ( k \Delta ) \delta _ { \Delta } ( t - k \Delta ) \Delta\tag{2.26}
$$

[图像描述] part01_2d1e290c54235654244fff08b7037229c7ad1d7a8c1b1b337c153ee88e5dca86.jpg

窄矩形脉冲x(t)δΔ(t)，标注x(0)与宽度Δ，位于t=0至Δ，横轴t。

[图像描述] part01_41cce068b3a300346508ab4a50ea7227e94329b4dbdf506eb199b38fe85c4a91.jpg

抽样脉冲x(-Δ)δΔ(t+Δ)Δ示意，在t=-Δ与0处各有一窄脉冲。

[图像描述] part01_46642847b3d9c75c25ee81389e840020c628abfe97a135f04d6079116e7eda0c.jpg

抽样脉冲x(-2Δ)δΔ(t+2Δ)Δ，位于t=-2Δ至-Δ的小矩形，横轴t。

[图像描述] part01_9a58e6833895306c37a377e3933dfbe9f02bb33bf0cf03169a49757bd833b032.jpg

钟形曲线x(t)下的矩形分割近似，标-Δ、0、Δ、2Δ至Δt，为积分近似示意。

$$
\delta _ { \Delta } ( t ) = \left\{ \begin{array} { l l } { \frac { 1 } { \Delta } , } & { 0 \leqslant t < \Delta } \\
 { 0 , } & { \ddag \dag \underline { { { \phi } } } } \end{array} \right.\tag{2.24}
$$

由于 $\Delta \delta _ { \Delta } ( t )$ 为1，则x(t)可表示成

$$
\hat { x } ( t ) = \sum _ { k = - \infty } ^ { \infty } x ( k \Delta ) \delta _ { \Delta } ( t - k \Delta ) \Delta\tag{2.25}
$$

从图2.12中可以看到，与离散时间情况下的式(2.2)一样，式(2.25)右边的和式中对任何t值来说，只有一项为非零。









图2.

图2.12 一个连续时间信号的阶梯形近似

随着Δ逐近于零， $\hat { { \pmb x } } ( t )$ 将越来越近似于 ${ \pmb x } ( t )$ ，最后极限就是x(t)，因此

$$
x ( t ) = \operatorname * { l i m } _ { \Delta  0 } \sum _ { k = - \infty } ^ { + \infty } x ( k \Delta ) \delta _ { \Delta } ( t - k \Delta ) \Delta\tag{2.26}
$$

同时，随着 $\Delta \xrightarrow { } 0$ ，式(2.26)的求和趋近为一个积分式。利用图2.13把式(2.26)用图解来表示可以看出这一变化过程。图中画出了 $x ( \tau ) , \delta _ { \Delta } ( t - \tau )$ 及其乘积。当 $\Delta \to 0$ 时，图中阴影部分的面积应趋近于 ${ \pmb x } \big ( \tau \big ) \delta _ { \Delta } \big ( t - \tau \big )$ 下的面积。

注意，图中阴影部分面积等于 $x ( m \Delta )$ ，其中 $t - \Delta < m \Delta < t _ { \circ }$ 而且，在式(2.26)中，对于该t值来说，仅有 $k = m$ 这一项是非零的，因此该式的右边部分也应等于 ${ \pmb x } ( m \Delta )$ o于是，从式(2.26)以及前面的讨论， ${ \pmb x } ( t )$ 就应为当 $\Delta \to 0$ 时，位于 ${ \pmb x } ( \tau ) \delta _ { \Delta } ( t - \tau )$ 下的面积。另外，由式(1.74)已经知道，当 $\Delta \xrightarrow [ ] { } 0$ 时， $\delta _ { \Delta } ( t )$ 的极限就是单位冲激函数 $\pmb \delta ( t )$ 。所以得

$$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau\tag{2.27}
$$

与离散时间情况一样，式(2.

27}
$$

与离散时间情况一样，式(2.27)为连续时间冲激函数的筛选性质(sifting property)。特别是，若以 ${ \pmb x } ( t ) = { \pmb u } ( t )$ 为例，因为 $\tau < 0$ 时 $u ( \tau ) = 0 , \tau { > } 0$ 时 $u ( \tau ) = 1$ ，所以式(2.27)就变成

---

## 第 81 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.14（a)任意信号 ${ \pmb x } ( \tau ) : ( { \bf b } )$ t固定，作为τ的函数的冲激 $\delta \left( t - \tau \right) : \left( \mathbf { c } \right)$ 该二信号的乘积
Context: 2.2.2 连续时间线性时不变系统的单位冲激响应及卷积积分表示

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.13 式(2.26)的图解表示
Context: \tau ) \delta ( t - \tau ) \mathrm { d } \tau = \int _ { 0 } ^ { \infty } \delta ( t - \tau ) \mathrm { d } \tau\tag{2.28} $$ 式(2.28)与1.4.2节所得结果式(1.75)是完全一致的。 图 2.13 式(2.26)的图解表示 再次提出，式(2.27)应该看成在这种意义下的一种理想化结果。这就是从任何实际情况来看，对于“足够小”的Δ来说，式(2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 再次提出，式(2.27)应该看成在这种意义下的一种理想化结果。这就是从任何实际情况来看，对于“足够小”的Δ来说，式(2.25)中 ${ \pmb x } ( t )$ 的近似基本上就是准确的 $\textsf { T } _ { \circ }$ 这样，式(2.27)就只是表示在 $\Delta$ 取为“难以觉察得到小”时式(2.25)的一种理想化结果。同时，也应该注意到，我们本来就能够利用1.4.2节讨论过的单位冲激函数的性质来直接导出式(2.27)。具体而言，如图2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { d } \tau = x ( t ) $$ 尽管这样的导出很直接，但是我们采用的由式(2.24)到式(2.27)的推导强调了与离散时间情况的类似性;特别是强调了式(2.27)把信号 ${ \pmb x } \left( { \pmb t } \right)$ 表示成了一个加权的移位冲激函数的“和”(即积分)。 图2.14（a)任意信号 ${ \pmb x } ( \tau ) : ( { \bf b } )$ t固定，作为τ的函数的冲激 $\delta \left( t - \tau \right) : \left( \mathbf { c } \right)$ 该二信号的乘积 ## 2.2.2 连续时间线性时不变系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau = \int _ { - \infty } ^ { + \infty } x ( t ) \delta ( t - \tau ) \mathrm { d } \tau = x ( t ) \int _ { - \infty } ^ { + \infty } \delta ( t - \tau ) \mathrm { d } \tau = x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 尽管这样的导出很直接，但是我们采用的由式(2.24)到式(2.27)的推导强调了与离散时间情况的类似性;特别是强调了式(2.27)把信号 ${ \pmb x } \left( { \pmb t } \right)$ 表示成了一个加权的移位冲激函数的“和”(即积分)。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) = \int _ { - \infty } ^ { + \infty } u ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau = \int _ { 0 } ^ { \infty } \delta ( t - \tau ) \mathrm { d } \tau\tag{2.28}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { y } ( t ) = \sum _ { k = - \infty } ^ { + \infty } x ( k \Delta ) \hat { h } _ { k \Delta } ( t ) \Delta\tag{2.29}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 式(2.28)与1.4.2节所得结果式(1.75)是完全一致的。

[图像描述] part01_34b8875dd38e46a39fc5e386cf880891c50e6f75a9557df50d564b977a03ed7b.jpg

阴影矩形脉冲x(t)δΔ(t-τ)，高1/Δ标mΔ、宽Δ位于t-Δ至t，t=0处另有一冲激。

[图像描述] part01_839e5da85e9730c62930fca0cd1549ab2b608892e0c1da5b872b4b2c6c06a9ad.jpg

冲激示意，左侧δ(t-τ)冲激与右侧t处高度1的箭头，横轴τ。

[图像描述] part01_a1eac198e55d2e3df1d83e1a8bf29928b53cc037199783b5baadb3ae4505d95a.jpg

光滑波形x(τ)，先降后升呈谷形，横轴τ。

[图像描述] part01_d49d1fc5715f6b290e3537f0f80ece15598f86e77040aa56399a8d159b1739cd.jpg

光滑波形x(t)，先缓降成谷再回升，横轴τ。

4.2节讨论过的单位冲激函数的性质来直接导出式(2.27)。具体而言，如图2.14(b)所示，信号 $\delta ( t - \tau )$ 是一个在τ的时间轴上，发生在 ${ \pmb \tau } = { \pmb t } ( { \pmb t }$ 固定)时的单位冲激函数。这样，信号 $x ( \tau ) \delta ( t - \tau )$ 还是看成τ的函数，就等于 $x ( t ) \delta ( t - \tau )$ (也就是一个发生在 ${ \boldsymbol { \tau } } = { \boldsymbol { t } } .$ ，面积等于 ${ \bolds

这就是从任何实际情况来看，对于“足够小”的Δ来说，式(2.25)中 ${ \pmb x } ( t )$ 的近似基本上就是准确的 $\textsf { T } _ { \circ }$ 这样，式(2.27)就只是

$$
u ( t ) = \int _ { - \infty } ^ { + \infty } u ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau = \int _ { 0 } ^ { \infty } \delta ( t - \tau ) \mathrm { d } \tau\tag{2.28}
$$

式(2.28)与1.4.2节所得结果式(1.75)是完全一致的。



图 2.13 式(2.26)的图解表示



再次提出，式(2.27)应该看成在这种意义下的一种理想化结果。这就是从任何实际情况来看，对于“足够小”的Δ来说，式(2.25)中 ${ \pmb x } ( t )$ 的近似基本上就是准确的 $\textsf { T } _ { \circ }$ 这样，式(2.27)就只是表示在 $\Delta$ 取为“难以觉察得到小”时式(2.25)的一种理想化结果。同时，也应该注意到，我们本来就能够利用1.4.2节讨论过的单位冲激函数的性质来直接导出式(2.27)。具体而言，如图2.

4.2节讨论过的单位冲激函数的性质来直接导出式(2.27)。具体而言，如图2.14(b)所示，信号 $\delta ( t - \tau )$ 是一个在τ的时间轴上，发生在 ${ \pmb \tau } = { \pmb t } ( { \pmb t }$ 固定)时的单位冲激函数。这样，信号 $x ( \tau ) \delta ( t - \tau )$ 还是看成τ的函数，就等于 $x ( t ) \delta ( t - \tau )$ (也就是一个发生在 ${ \boldsymbol { \tau } } = { \boldsymbol { t } } .$ ，面积等于 ${ \boldsymbol { \mathscr { x } } } ( t )$ 值的冲激)，如图2.14(c)所示。那么，这个信号从 $\tau = - \infty$ 到 $\tau = + \infty$ 的积分就应等于${ \pmb x } ( t )$ ,

那么，这个信号从 $\tau = - \infty$ 到 $\tau = + \infty$ 的积分就应等于${ \pmb x } ( t )$ ,也就是

$$
\int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau = \int _ { - \infty } ^ { + \infty } x ( t ) \delta ( t - \tau ) \mathrm { d } \tau = x ( t ) \int _ { - \infty } ^ { + \infty } \delta ( t - \tau ) \mathrm { d } \tau = x ( t )
$$

尽管这样的导出很直接，但是我们采用的由式(2.24)到式(2.27)的推导强调了与离散时间情况的类似性;特别是强调了式(2.27)把信号 ${ \pmb x } \left( { \pmb t } \right)$ 表示成了一个加权的移位冲激函数的“和”(即积分)。





图2.

图2.14（a)任意信号 ${ \pmb x } ( \tau ) : ( { \bf b } )$ t固定，作为τ的函数的冲激 $\delta \left( t - \tau \right) : \left( \mathbf { c } \right)$ 该二信号的乘积

2.2.2 连续时间线性时不变系统的单位冲激响应及卷积积分表示

和离散时间情况一样，上一节得出的表示就是把任意一个连续时间信号看成加权和移位脉冲的叠加。尤其是式(2.25)的近似式代表了信号 $\hat { { \pmb x } } ( t )$ 是基本脉冲信号 $\pmb { \delta } _ { \pmb { \Delta } } ( \pmb { t } )$ 的加权和移位的和。这样，一个线性系统对该信号的响应 $\hat { \boldsymbol { y } } ( t )$ 就是系统对这些 $\delta _ { \Delta } ( t )$ 加权和移位脉冲响应的叠加。

具体而言，令 $\hat { h } _ { \pmb { k } \Delta } \left( t \right)$ 为一个线性时不变系统对输入 $\delta _ { \Delta } \left( t - k \Delta \right)$ 的响应，那么由式(2.25)和叠加性质，对连续时间线性系统而言，就有

$$
\hat { y } ( t ) = \sum _ { k = - \infty } ^ { + \infty } x ( k \Delta ) \hat { h } _ { k \Delta } ( t ) \Delta\tag{2.29}
$$

---

## 第 82 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 82993a328a2e4a3ccc042d39bc6e192e32557ed0475e5ef490bf5c72072.jpg) (c) (d) (e) ![](images/part01_3f56669c78e96f32c37987440342ddb6d8028f15

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 263e626b2e037c7e332b9d99862c8a8bd2b3199b2c7bfed6f7853.jpg) (a) (b) (c) ![](images/part01_050836b91d32f8b3f8c1524fa916af539dbe441908ece9

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: bfd8e888100cc83a7c44f063146e28d47f9089a825526ddcfeedf.jpg) (c) (d) (e) (f) ![](images/part01_7fb54a51dc774b040421e06669bf05bb4c5232f7

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e) (f)
Context: 2f8b3f8c1524fa916af539dbe441908ece9be2e730806c6b7a20f.jpg) (d) (e) (f) 图2.15 由式(2.29)和式(2.30)表示的连续时间线性系统响应的图解说明 接下来要考虑的就是当Δ变成无穷小，即 $\Delta \to 0$ 时会产生什么结果。特别是，由于 ${ \boldsymbol { x } } ( t )$ 表示成式(2.26)，因此当 $\Delta \to 0$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 来解释式(2.29)。图2.15(a)是输入x(t)和它的近似值 ${ \hat { x } } ( t )$ ，而图2.15(b)至图2.15(d)则画出了x(t)中的三个加权脉冲及其响应。那么，相应于x(t)的输出 $\hat { y } ( t )$ 就应该是这些响应的叠加，如图2.15(e)所示。 (a) (b) ![](images/part01_825d201bc89bfd8e888100cc83a7c44f063146e28d47f9

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.15 由式(2.29)和式(2.30)表示的连续时间线性系统响应的图解说明
Context: 接下来要考虑的就是当Δ变成无穷小，即 $\Delta \to 0$ 时会产生什么结果。特别是，由于 ${ \boldsymbol { x } } ( t )$ 表示成式(2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: a7b549469e6c8e74adfbabc2dea082507998adc2fd9ead40a2baafb2196.jpg) (b) (c) (d) ![](images/part01_30756e174fa9a7dc9db750383e345d061060c331

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 8099c30e55e6a73a1a23dc82f191c1b59240714185492035c2afa07509d.jpg) (d) (e) (f) 图2.15 由式(2.29)和式(2.30)表示的连续时间线性系统响应的图解说明 接下来要考虑的就是当Δ变成无穷

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 式(2.29)与离散时间的式(2.3)是类似的，我们也像图2.2一样，用图2.15来解释式(2.29)。图2.15(a)是输入x(t)和它的近似值 ${ \hat { x } } ( t )$ ，而图2.15(b)至图2.15(d)则画出了x(t)中的三个加权脉冲及其响应。那么，相应于x(t)的输出 $\hat { y } ( t )$ 就应该是这些响应的叠加，如图2.15(e)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 。那么，相应于x(t)的输出 $\hat { y } ( t )$ 就应该是这些响应的叠加，如图2.15(e)所示。 (a) (b) (c) ![](images/part01_f64e98099c30e55e6a73a1a23dc82f191c1b5924071418

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \operatorname* { l i m } _ { \Delta  0 } \sum _ { k = - x } ^ { + z } x ( k \Delta ) \hat { h } _ { k \Delta } ( t ) \Delta\tag{2.30}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 166842ab3c993ea0fb96b16403faa9f503decd3e8d1344cda1478dbc304.jpg) (c) (d) ![](images/part01_85ce081d512fcf32fb93fd64aace74e87f14d83956249a

[图像描述] part01_050836b91d32f8b3f8c1524fa916af539dbe441908ece9be2e730806c6b7a20f.jpg

卷积结果x(t)✱hΔ(t)✱hΔ(t)波形，随t先上升成主峰，再衰减穿过横轴成负谷后缓慢回零。

[图像描述] part01_1b12982993a328a2e4a3ccc042d39bc6e192e32557ed0475e5ef490bf5c72072.jpg

窄矩形脉冲x(t)Δ，高度标注x(Δ)，位于0至Δ区间，横轴t。

[图像描述] part01_825d201bc89bfd8e888100cc83a7c44f063146e28d47f9089a825526ddcfeedf.jpg

脉冲响应x(Δ)hΔ(t)Δ，t=0起上升成峰后缓慢衰减，横轴t。

[图像描述] part01_85ce081d512fcf32fb93fd64aace74e87f14d83956249a16b5bf1e6d22f162ec.jpg

折线波形ŷ(t)，t=0起呈锯齿状振荡起伏，横轴t。

[图像描述] part01_9e051166842ab3c993ea0fb96b16403faa9f503decd3e8d1344cda1478dbc304.jpg

脉冲x(0)hΔ(t)Δ，t=0起升成钟形峰后衰减。

特别是，由于 ${ \boldsymbol { x } } ( t )$ 表示成式(2.26)，因此当 $\Delta \to 0$ 后 ${ \hat { x } } ( t )$ 愈逼近 ${ \boldsymbol { x } } ( t )$ ，事实上两者最终趋于一致，其结果就是对 $\hat { { \pmb x } } ( t )$ 的响应 $\hat { y } ( t )$ 一定收敛于 $y ( t )$ ，即对真正输入 $x ( t )$ 的响应，如图2.15(f)所示。

15(f)所示。此外，正如早已提到的，对于“足够小”的Δ，就考虑的系统而言， $\delta _ { \Delta } \left( t - k \Delta \right)$ 脉冲的持续期已没有任何意义，系统对这个脉冲的响应实质上与在同一时刻单位冲激的响应是一样的。这就是说，因为脉冲 $\delta _ { \Delta } \left( { \it t } - { \it k } \Delta \right)$ 当$\Delta

式(2.29)与离散时间的式(2.3)是类似的，我们也像图2.2一样，用图2.15来解释式(2.29)。图2.15(a)是输入x(t)和它的近似值 ${ \hat { x } } ( t )$ ，而图2.15(b)至图2.15(d)则画出了x(t)中的三个加权脉冲及其响应。那么，相应于x(t)的输出 $\hat { y } ( t )$ 就应该是这些响应的叠加，如图2.15(e)所示。

(a)

(b)







(c)



(d)



(e)
(f)

图2.15 由式(2.29)和式(2.30)表示的连续时间线性系统响应的图解说明

接下来要考虑的就是当Δ变成无穷小，即 $\Delta \to 0$ 时会产生什么结果。特别是，由于 ${ \boldsymbol { x } } ( t )$ 表示成式(2.

特别是，由于 ${ \boldsymbol { x } } ( t )$ 表示成式(2.26)，因此当 $\Delta \to 0$ 后 ${ \hat { x } } ( t )$ 愈逼近 ${ \boldsymbol { x } } ( t )$ ，事实上两者最终趋于一致，其结果就是对 $\hat { { \pmb x } } ( t )$ 的响应 $\hat { y } ( t )$ 一定收敛于 $y ( t )$ ，即对真正输入 $x ( t )$ 的响应，如图2.15(f)所示。此外，正如早已提到的，对于“足够小”的Δ，就考虑的系统而言， $\delta _ { \Delta } \left( t - k \Delta \right)$ 脉冲的持续期已没有任何意义，系统对这个脉冲的响应实质上与在同一时刻单位冲激的响应是一样的。

这就是说，因为脉冲 $\delta _ { \Delta } \left( { \it t } - { \it k } \Delta \right)$ 当$\Delta {  } 0$ 时相当于一个移位的单位冲激，所以对这个输入脉冲的响应 $\hat { h } _ { k \Delta } \left( t \right)$ 就成为在极限情况下的冲激响应。若令 $h _ { \tau } \left( t \right)$ 表示系统在时间t对发生于时间 $\pmb { \tau }$ 的单位冲激 $\delta ( t - \tau )$ 的响应，那么

$$
y ( t ) = \operatorname* { l i m } _ { \Delta  0 } \sum _ { k = - x } ^ { + z } x ( k \Delta ) \hat { h } _ { k \Delta } ( t ) \Delta\tag{2.30}
$$

---

## 第 83 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \mathrm { e } } ^ { - a t } u ( t ) , \quad a > 0 \quad { \vec { \ast } } { \parallel } h ( t ) = u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h _ { \tau } ( t ) \mathrm { d } \tau\tag{2.31}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( \tau ) h ( t - \tau ) = \left\{ \begin{array} { l l } { { \mathrm e } ^ { - a \tau } , } & { 0 < \tau < t } \\
 { 0 , } & { \ddag \mathrm { \# } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = h _ { 0 } ( t )\tag{2.32}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) * h ( t )\tag{2.34}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \int _ { - \tau } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau }\tag{2.33}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.16 式(2.30)和式(2.31)的图解说明
Context: 式(2.31)的意义和式(2.29)是完全类似的。因为在2.2.1节已经证明，任何输入 ${ \pmb x } ( t )$ 都可以表示为 $$
x ( t ) = \int _ { - \tau } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

随着 $\Delta \to 0$ ，右边的求和就变成一个积分，如图2.16所$\vec { \pmb { \mathcal { N } } }$ 。图中阴影部分的矩形代表式(2.30)右边和式中的一项，而随着 $\Delta \to 0$ ，这个和式就逼近于作为 $\pmb { \tau }$ 的函数的${ \pmb x } ( \tau ) h _ { \tau } ( t )$ 下的面积，因此得到

$$
y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h _ { \tau } ( t ) \mathrm { d } \tau\tag{2.31}
$$

式(2.31)的意义和式(2.29)是完全类似的。因为在2.2.1节已经证明，任何输入 ${ \pmb x } ( t )$ 都可以表示为

图2.16 式(2.30)和式(2.

因为在2.2.1节已经证明，任何输入 ${ \pmb x } ( t )$ 都可以表示为

图2.16 式(2.30)和式(2.31)的图解说明

$$
x ( t ) = \int _ { - \tau } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

直观上可以把 ${ \boldsymbol { x } } ( t )$ 看成一组加权移位的冲激函数之“和”，这里对冲激 $\delta ( t - \tau )$ 的权是 $\pmb { x } ( \tau ) \mathbf { d } \tau ,$ 借助于这种解释之后，式(2.31)就是系统对这些加权移位冲激函数响应的叠加。因此，根据线性性质，对 $\delta ( t - \tau )$ 的响应 $\pmb { h } _ { \tau } \left( t \right)$ 的权也就是 $\pmb { x } ( \tau ) \mathbf { d } \tau$

式(2.31)代表了连续时间情况下一个线性系统响应的一般形式。

31)代表了连续时间情况下一个线性系统响应的一般形式。如果系统除了是线性的，而且还是时不变的，那么 $h _ { \tau } ( t ) = h _ { 0 } ( t - \tau )$ 。这就是说，一个线性时不变系统对单位冲激 $\delta ( t - \tau )$ 的响应，就是对 $\delta ( t )$ 响应的时移。再次为了符号上的方便，略去下标，而定义单位冲激响应(unitimpulse response)h(t)为

$$
h ( t ) = h _ { 0 } ( t )\tag{2.32}
$$

也就是 $h ( t )$ 是系统对 $\delta ( t )$ 的响应。这时，式(2.31)变为

$$
\boxed { y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau }\tag{2.33}
$$

式(2.33)称为卷积积分(convolution integral)或叠加积分(superposition integral)。它是与离散时间情况下式(2.

33)称为卷积积分(convolution integral)或叠加积分(superposition integral)。它是与离散时间情况下式(2.6)的卷积和相对应的，并且表明了一个连续时间线性时不变系统的特性可以用它的单位冲激响应来刻画。两个信号 ${ \pmb x } ( t )$ 和 $h ( t )$ 的卷积，以后就表示成

$$
y ( t ) = x ( t ) * h ( t )\tag{2.34}
$$

虽然在离散时间和连续时间情况下都用同一符号\*来表示卷积，不过一般根据上下文就能区分这两种情况。

可以看到，与在离散时间情况下相同，一个连续时间线性时不变系统是完全由它的冲激响应，即对单一的基本信号单位冲激 $\delta ( t )$ 的响应来表征的，它的内涵在下一节研究连续时间和离散时间情况下卷积的几个性质和线性时不变系统的性质时将会用到。

求解卷积积分的步骤与求卷积和是十分相似的。由式(2.33)知道，在任意时刻t的输出 $| y ( t )$ 是输入的加权积分，对 $x ( \tau )$ 其权是 $h ( t - \tau )$ 。

因此，为了求出对某一给定t时的这个积分值，首先需要得到 $h \left( \mathit { t - \tau } _ { \tau } \right) \mathit { \Pi } _ { \circ } \ h \left( \mathit { t - \tau } _ { \tau } \right)$ 是τ的函数，t为某一固定值，利用 $h ( \tau )$ 的反转再加上平移 $( \mathbf { \nabla } _ { t } > 0$ 时就向右移 $t ; t < 0$ 时就向左移Itl)，就可以求得 $h ( t - \tau )$ 。然后将 $x ( \tau )$ 与 $h ( t - \tau )$ 相乘，将该乘积在 $\tau = - \infty$ 到 $\tau = + \infty$ 区间内积分就得到 $ { \boldsymbol { y } } ( t ) _ { \mathrm { ~ o ~ } }$ 下面用几个例子来予以说明。

例2.6 设某一线性时不变系统的输入为 $x ( t )$ ，其单位冲激响应为h(t)

$$
x ( t ) = { \mathrm { e } } ^ { - a t } u ( t ) ,

\quad a > 0 \quad { \vec { \ast } } { \parallel } h ( t ) = u ( t )
$$

图2.17 分别画出了 $h ( \tau ) , x ( \tau )$ 及对应于某个正值t和负值t的 $h ( t - \tau )$ 。由图中可以看出，由于$t < 0$ 时， $x ( \tau )$ 与 $h ( t - \tau )$ 的乘积为零，所以 ${ \boldsymbol { y } } ( t ) = 0 ;$ 而对 $\smash { t > 0 }$ 有

$$
x ( \tau ) h ( t - \tau ) = \left\{ \begin{array} { l l } { { \mathrm e } ^ { - a \tau } , } & { 0 < \tau < t } \\
 { 0 , } & { \ddag \mathrm { \# } } \end{array} \right.
$$

---

## 第 84 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l } & { x ( t ) = \left\{ \begin{array} { l l } { 1 , \quad } & { 0 < t < T } \\
 { 0 , \quad } & { \mathbb { H } \mathbb { H } } \end{array} \right. } \\ & { h ( t ) = \left\{ \begin{array} { l l } { t , \quad } & { 0 < t < 2 T } \\
 { 0 , \quad } & { \mathbb { H } \mathbb { H } } \end{array} \right. } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { y ( t ) = \displaystyle \int _ { 0 } ^ { t } \mathrm { e } ^ { - a \tau } \mathrm { d } \tau = \left. - \frac { 1 } { a } \mathrm { e } ^ { - a \tau } \right. _ { 0 } ^ { t } } \\
 { = \displaystyle \frac { 1 } { a } ( 1 - \mathrm { e } ^ { - a t } ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = { \frac { 1 } { a } } ( 1 - { \mathrm e } ^ { - a t } ) u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.19 例 2.7 中信号 x(τ) 和不同 t 值时的 h(t − τ)
Context: 在这种情况下，与例2.4一样，最方便的是分别在几个不同的区间内求 $\boldsymbol { y } ( t )$ 。图2.19画出了$x ( \tau )$ 及在各个有关区间内的 $h \left( t - \tau \right)$ 。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.17 例2.6 卷积积分的计算
Context: 61 由该式可算出t >0 时

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = { \frac { 1 } { a } } ( 1 - { \mathrm e } ^ { - a t } ) u ( t )
$$ 如图2.18所示。

[图像描述] part01_ba78e2dd30710a0a69c5c2f895056a5b877f979d8cd89162eb5b5226c17cdfbc.jpg

充电曲线x(t)=(1/2)(1-e^-t)u(t)，从0指数上升趋于1/2虚线。

图2.19画出了$x ( \tau )$ 及在各个有关区间内的 $h \left( t - \tau \right)$ 。不难看出，在 $t < 0$ 和 $t > 3 T$ 区间上，对所有的τ都有$x ( \tau ) h ( t - \tau ) = 0$ ，所以 $\boldsymbol { y } ( t ) = \mathbf { 0 } _ { \circ }$ 而在其他区间内，乘积 $x \left( \tau \right) h \left( t - \tau \right)$ 示于图2.20。根据图2.20，对该三个区间内的 ${ \boldsymbol { y } } ( t )$ ，这个积分值可用图解方法求出，全部y(t)为 62

图2.17 例2.6 卷积积分的计算

由该式可算出t >0 时

$$
\begin{array} { r } { y ( t ) = \displaystyle \int _ { 0 } ^ { t } \mathrm { e } ^ { - a \tau } \mathrm { d } \tau = \left. - \frac { 1 } { a } \mathrm { e } ^ { - a \tau } \right. _ { 0 } ^ { t } } \\
 { = \displaystyle \frac { 1 } { a } ( 1 - \mathrm { e } ^ { - a t } ) } \end{array}
$$

因此，对于所有的t,y(t)是

$$
y ( t ) = { \frac { 1 } { a } } ( 1 - { \mathrm e } ^ { - a t } ) u ( t )
$$



如图2.18所示。

图 2.18 例2.6的系统响应

例2.7 求以下两信号的卷积：

$$
\begin{array} { r l } & { x ( t ) = \left\{ \begin{array} { l l } { 1 , \quad } & { 0 < t < T } \\
 { 0 , \quad } & { \mathbb { H } \mathbb { H } } \end{array} \right. }

\\ & { h ( t ) = \left\{ \begin{array} { l l } { t , \quad } & { 0 < t < 2 T } \\
 { 0 , \quad } & { \mathbb { H } \mathbb { H } } \end{array} \right. }

\end{array}
$$

在这种情况下，与例2.4一样，最方便的是分别在几个不同的区间内求 $\boldsymbol { y } ( t )$ 。图2.19画出了$x ( \tau )$ 及在各个有关区间内的 $h \left( t - \tau \right)$ 。不难看出，在 $t < 0$ 和 $t > 3 T$ 区间上，对所有的τ都有$x ( \tau ) h ( t - \tau ) = 0$ ，所以 $\boldsymbol { y } ( t ) = \mathbf { 0 } _ { \circ }$ 而在其他区间内，乘积 $x \left( \tau \right) h \left( t - \tau \right)$ 示于图2.20。根据图2.20，对该三个区间内的 ${ \boldsymbol { y } } ( t )$ ，这个积分值可用图解方法求出，全部y(t)为

图 2.19 例 2.7 中信号 x(τ) 和不同 t 值时的 h(t − τ)

---

## 第 85 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t - 3 } \mathrm { e } ^ { 2 \tau } \mathrm { d } \tau = { \frac { 1 } { 2 } } \mathrm { e } ^ { 2 ( t - 3 ) }\tag{2.37}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { 0 } \mathrm { e } ^ { 2 \tau } \mathrm { d } \tau = \frac { 1 } { 2 }\tag{2.38}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.21 例2.7 中信号 $\begin{array} { r } { y ( t ) = x ( t ) * h ( t ) } \end{array}$
Context: y(t)如图2.21 所示。 例2.8 令y(t)为下列两信号的卷积：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 2.20 例2.7 中乘积 $x ( \tau ) h ( t - \tau )$ 不为零(见图2.19)的三个不同t区间的 $x ( \tau ) h ( t - \tau )$
Context: 信号与系统(第二版) $$
y ( t ) = \left\{ \begin{array} { l l } { 0 , } & { t < 0 } \\
 { \frac { 1 } { 2 } t ^ { 2 } , } & { 0 < t < T } \\
 { T t - \frac { 1 } { 2 } T ^ { 2 } ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.22 例2.8的卷积结果
Context: 第 2 章 线性时不变系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \left\{ \begin{array} { l l } { 0 , } & { t < 0 } \\
 { \frac { 1 } { 2 } t ^ { 2 } , } & { 0 < t < T } \\
 { T t - \frac { 1 } { 2 } T ^ { 2 } , } & { T < t < 2 T } \\
 { - \frac { 1 } { 2 } t ^ { 2 } + T t + \frac { 3 } { 2 } T ^ { 2 } , } & { 2 T < t < 3 T } \\
 { 0 , } & { 3 T < t } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathrm { e } ^ { 2 t } u ( - t )\tag{2.35}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 为非零，其卷积积分为 $$ y ( t ) = \int _ { - \infty } ^ { 0 } \mathrm { e } ^ { 2 \tau } \mathrm { d } \tau = \frac { 1 } { 2 }\tag{2.38} $$ 其结果 $y ( t )$ 如图2.22(b)所示。 图2.22 例2.8的卷积结果 以上这些例子及在2.1节提到的例子都表明，图解方法在求卷积积分和卷积和时都有很大的用处。 ## 2.3 线性时不变系统的性质 前面两节得出了借助于连续时间和离散时间线性时不变系统的单位冲激响应来表示这些系统的重要结论。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 其结果 $y ( t )$ 如图2.22(b)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = u ( t - 3 )\tag{2.36}
$$

[图像描述] part01_83d7b67944e550cf386ccf9be37ea80716ac797fc99d67bc92feb5b682e7dafd.jpg

信号h(t-τ)，t-3处有负矩形脉冲、t=0处高度1的冲激。

[图像描述] part01_9575f7f39bcfc23f901c32b3fc7bfb92a4e5087ba240fd9bfb23cd8160ea4024.jpg

指数信号x(τ)=e^(2τ)u(-τ)，τ<0随τ向0上升、τ=0处为1后归零。

} & { 0 < t < T } \\
 { T t - \frac { 1 } { 2 } T ^ { 2 } , } & { T < t < 2 T } \\
 { - \frac { 1 } { 2 } t ^ { 2 } + T t + \frac { 3 } { 2 } T ^ { 2 } , } & { 2 T < t < 3 T } \\
 { 0 , } & { 3 T < t } \end{array} \right.
$$

在离散时间情况下，这种表示是取卷积和的形式，而在连续时间情况

图 2.20 例2.7 中乘积 $x ( \tau ) h ( t - \tau )$ 不为零(见图2.19)的三个不同t区间的 $x ( \tau ) h ( t - \tau )$

$$
y ( t ) = \left\{ \begin{array} { l l } { 0 , } & { t < 0 } \\
 { \frac { 1 } { 2 } t ^ { 2 } , } & { 0 < t < T } \\
 { T t - \frac { 1 } { 2 } T ^ { 2 } , } & { T < t < 2 T } \\
 { - \frac { 1 } { 2 } t ^ { 2 } + T t + \frac { 3 } { 2 } T ^ { 2 } , } & { 2 T < t < 3 T } \\
 { 0 , } & { 3 T < t } \end{array} \right.
$$

y(t)如图2.21 所示。

图2.21 例2.7 中信号 $\begin{array} { r } { y ( t ) = x ( t ) * h ( t ) } \end{array}$

例2.8 令y(t)为下列两信号的卷积：

$$
x ( t ) = \mathrm { e } ^ { 2 t } u ( - t )\tag{2.

8 令y(t)为下列两信号的卷积：

$$
x ( t ) = \mathrm { e } ^ { 2 t } u ( - t )\tag{2.35}
$$

$$
h ( t ) = u ( t - 3 )\tag{2.36}
$$

信号 ${ \pmb x } ( \pmb \tau )$ 和 $h ( t - \tau )$ 作为τ的函数均画在图2.22(a)中。先观察一下，无论t为何值，这两个信号都有非零的重合区。当 $t - 3 \leqslant 0 , \ x ( \tau )$ 和 $h \left( t - \tau \right)$ 的乘积在 $- \infty < \tau < t - 3$ 时非零，其卷积积分为

$$
y ( t ) = \int _ { - \infty } ^ { t - 3 } \mathrm { e } ^ { 2 \tau } \mathrm { d } \tau = { \frac { 1 } { 2 } } \mathrm { e } ^ { 2 ( t - 3 ) }\tag{2.

37}
$$

对于 $\pmb { t } - 3 \geqslant 0$ ，在 $- \infty < \tau < 0$ 内，乘积 $x ( \tau ) h ( t - \tau )$ 为非零，其卷积积分为

$$
y ( t ) = \int _ { - \infty } ^ { 0 } \mathrm { e } ^ { 2 \tau } \mathrm { d } \tau = \frac { 1 } { 2 }\tag{2.38}
$$

其结果 $y ( t )$ 如图2.22(b)所示。





图2.22 例2.8的卷积结果

---

## 第 86 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left\{ { \begin{array} { l l l } { 1 , \qquad } & { n = 0 , 1 } \\
 { 0 , \qquad } & { \ddagger \dag \not \mathrm { t } } } \end{array}  \right.\tag{2.41}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * h [ n ] = h [ n ] * x [ n ] = \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ]\tag{2.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * h ( t ) = h ( t ) * x ( t ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau\tag{2.44}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle { \left[ y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] = x [ n ] * h [ n ] \right] } } \\
 { \displaystyle { y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau = x ( t ) * h ( t ) \Bigg \} } } \end{array}\tag{2.39}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] + x \{ n - 1 ]\tag{2.42}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { y [ n ] = ( x [ n ] + x [ n - 1 ] ) ^ { 2 } } } \\
 { { y [ n ] = \operatorname* { m a x } ( x [ n ] , x [ n - 1 ] ) } } \end{array}
$$

以上这些例子及在2.1节提到的例子都表明，图解方法在求卷积积分和卷积和时都有很大的用处。

2.3 线性时不变系统的性质

前面两节得出了借助于连续时间和离散时间线性时不变系统的单位冲激响应来表示这些系统的重要结论。在离散时间情况下，这种表示是取卷积和的形式，而在连续时间情况下是取卷积积分的形式。为方便起见，现将两者重复如下：

$$
\begin{array} { l } { \displaystyle { \left[ y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] = x [ n ] * h [ n ] \right] } } \\
 { \displaystyle { y ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau = x ( t ) * h ( t ) \Bigg \} } } \end{array}\tag{2.39}
$$

(2.

39}
$$

(2.40)

正如已经指出过的，这些表示的一种结果就是：一个线性时不变系统的特性可以完全由它的冲激响应来决定。要特别强调的是，一般来说这个结论仅对线性时不变系统成立。下面的例子将说明，一个非线性系统的单位冲激响应是不能完全表征系统的特性行为的。

例2.9 考虑一个离散时间系统，其单位冲激响应为

$$
h [ n ] = \left\{ { \begin{array} { l l l } { 1 , \qquad } & { n = 0 , 1 } \\
 { 0 , \qquad } & { \ddagger \dag \not \mathrm { t } } } \end{array}  \right.\tag{2.41}
$$

如果该系统是线性时不变的，那么式(2.41)就可完全确定系统的输入-输出关系。尤其是，将式(2.41)代入式(2.

41)就可完全确定系统的输入-输出关系。尤其是，将式(2.41)代入式(2.39)的卷积和中，可得出描述该线性时不变系统输入和输出之间的方程如下：

$$
y [ n ] = x [ n ] + x \{ n - 1 ]\tag{2.42}
$$

另一方面，却有许多非线性系统也具有由式(2.41)所表示的单位冲激响应，例如下面两个系统都有如式(2.41)所表示的单位冲激响应：

$$
\begin{array} { l } { { y [ n ] = ( x [ n ] + x [ n - 1 ] ) ^ { 2 } } } \\
 { { y [ n ] = \operatorname* { m a x } ( x [ n ] , x [ n - 1 ] ) } } \end{array}
$$

因此，如果系统是非线性的，它就不能被式(2.41)的单位冲激响应完全表征。

41)的单位冲激响应完全表征。

由线性时不变系统具有卷积和与卷积积分这种特别的表示形式入手，上面这个例子说明了这样一点，就是线性时不变系统具有一些其他系统不具备的性质。本节余下部分将研究这些性质中的几个最基本和最重要的性质。

2.3.1 交换律性质

在连续时间和离散时间情况下，卷积运算的一个基本性质是：它满足交换律(commutative)。即，在离散时间情况下有

$$
x [ n ] * h [ n ] = h [ n ] * x [ n ] = \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ]\tag{2.43}
$$

在连续时间情况下有

$$
x ( t ) * h ( t ) = h ( t ) * x ( t ) = \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau\tag{2.

44}
$$

这两个表示式通过变量置换可由式(2.39)和式(2.40)直接得到。例如，在离散时间情况下，若

---

## 第 87 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * ( h _ { 1 } [ n ] + h _ { 2 } [ n ] ) = x [ n ] * h _ { 1 } [ n ] + x [ n ] * h _ { 2 } [ n ]\tag{2.46}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) * [ h _ { 1 } ( t ) + h _ { 2 } ( t ) ]\tag{2.49}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * [ h _ { 1 } ( t ) + h _ { 2 } ( t ) ] \ : = \ : x ( t ) * h _ { 1 } ( t ) + x ( t ) * h _ { 2 } ( t )\tag{2.47}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 2 } ( t ) = x ( t ) * h _ { 2 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) * h _ { 1 } ( t ) + x ( t ) * h _ { 2 } ( t )\tag{2.48}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.23 线性时不变系统并联中卷积分配律的说明
Context: 分配律在系统互联中有一个很有用的解释。图2.23(a)所示为两个连续时间线性时不变系统的并联，图中方框内都给出了它们的单位冲激响应。这种方框图的表示法是特别方便的，并且再次强调了一个线性时不变系统是完全由它的冲激响应来表征的这一事实。 这两个系统，其单位冲激响应为 $h _ { 1 } \left( t \right)$ 和 $h _ { 2 } \left( t \right)$ ，具有相同的输入，而输出相加。因为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } ( t ) = x ( t ) * h _ { 1 } ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * h [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] = \sum _ { r = - \infty } ^ { + \infty } x [ n - r ] h [ r ] = h [ n ] * x [ n ]\tag{2.45}
$$

$r = n - k$ 或等效为 $k = n - r$ ，则式(2.39)变为

$$
x [ n ] * h [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] h [ n - k ] = \sum _ { r = - \infty } ^ { + \infty } x [ n - r ] h [ r ] = h [ n ] * x [ n ]\tag{2.45}
$$

利用这种变量置换， $\pmb { x } [ \pmb { n } ]$ 和 $\boldsymbol { h } [ \boldsymbol { n } ]$ 的作用就互换了。根据式(2.45)表明，一个输入为 $\pmb { x } [ \pmb { n } ]$ 且单位冲激响应为 $\tilde { h } [ n ]$ 的线性时不变系统的输出，与输入为 $\boldsymbol { h } [ \boldsymbol { n } ]$ 且单位冲激响应为 ${ \pmb x } [ { \pmb n } ]$ 的输出，是完全一样的。例如，在例2.

例如，在例2.4中本来就可以先将 ${ \boldsymbol { x } } [ k ]$ 反转和移位，然后将信号 $\pmb { x } [ n - k ]$ 与 $\displaystyle h [ k ]$ 相乘，最后对所有的k值将乘积相加来完成这个卷积和的计算。

式(2.44)也能依此来证明，其内涵也是相同的，即输入为 $x ( t )$ 且单位冲激响应为 $h ( t )$ 的线性时不变系统的输出，与输入为 $h ( t )$ 且单位冲激响应为 ${ \boldsymbol { x } } ( t )$ 的输出，是完全一样的。因此，在例2.7中也就可以将 $x ( t )$ 进行反转和移位，再将 $x \left( t - \tau \right)$ 与 $h ( \tau )$ 相乘，最后将乘积在 $- \infty < \tau < + \infty$ 积分来完成这个卷积积分的计算。

在有些情况下，两种形式中的一种在计算卷积时可能比另一种要容易些，即离散时间情况下的式(2.39)或式(2.43)，连续时间情况下的式(2.40)或式(2.44)，但是两者的结果总是相同的。

2.3.2 分配律性质

卷积的另一个基本性质是：它满足分配律(distributive)。具体而言，卷积可以在相加项上进行分配，即在离散时间情况下有

$$
x [ n ] * ( h _ { 1 } [ n ] + h _ { 2 } [ n ] ) = x [ n ] * h _ { 1 } [ n ] + x [ n ] * h _ { 2 } [ n ]\tag{2.46}
$$

在连续时间情况下有

$$
x ( t ) * [ h _ { 1 } ( t ) + h _ { 2 } ( t ) ] \ : = \ : x ( t ) * h _ { 1 } ( t ) + x ( t ) * h _ { 2 } ( t )\tag{2.47}
$$

这个性质也能直接给予证明。

47}
$$

这个性质也能直接给予证明。

分配律在系统互联中有一个很有用的解释。图2.23(a)所示为两个连续时间线性时不变系统的并联，图中方框内都给出了它们的单位冲激响应。这种方框图的表示法是特别方便的，并且再次强调了一个线性时不变系统是完全由它的冲激响应来表征的这一事实。

图2.23 线性时不变系统并联中卷积分配律的说明

这两个系统，其单位冲激响应为 $h _ { 1 } \left( t \right)$ 和 $h _ { 2 } \left( t \right)$ ，具有相同的输入，而输出相加。因为

$$
y _ { 1 } ( t ) = x ( t ) * h _ { 1 } ( t )
$$

且

$$
y _ { 2 } ( t ) = x ( t ) * h _ { 2 } ( t )
$$

整个图2.

23(a)的输出

$$
y ( t ) = x ( t ) * h _ { 1 } ( t ) + x ( t ) * h _ { 2 } ( t )\tag{2.48}
$$

就相应于式(2.47)的右边。图2.23(b)系统的输出为

$$
y ( t ) = x ( t ) * [ h _ { 1 } ( t ) + h _ { 2 } ( t ) ]\tag{2.49}
$$

---

## 第 88 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) * [ h _ { 1 } ( t ) * h _ { 2 } ( t ) ] \ = \ [ x ( t ) * h _ { 1 } ( t ) ] * h _ { 2 } ( t )\tag{2.59}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = ( x _ { 1 } \{ n \} + x _ { 2 } [ n ] ) * h [ n ]\tag{2.54}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) * h _ { 1 } ( t ) * h _ { 2 } ( t )\tag{2.61}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } \{ n \} = x _ { 1 } \{ n \} * h \{ n \}\tag{2.56}
$$ 且

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * ( h _ { 1 } [ n ] * h _ { 2 } [ n ] ) = ( x [ n ] * h _ { 1 } [ n ] ) * h _ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
[ x _ { 1 } [ n ] + x _ { 2 } [ n ] ] * h [ n ] = x _ { 1 } [ n ] * h [ n ] + x _ { 2 } [ n ] * h [ n ]\tag{2.50}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = y _ { 1 } [ n ] + y _ { 2 } [ n ]\tag{2.55}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 2 } [ n ] = x _ { 2 } [ n ] * h [ n ]\tag{2.57}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] * h _ { 1 } [ n ] * h _ { 2 } [ n ]\tag{2.60}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { 1 } \{ n \} = x _ { 1 } \{ n \} * h \{ n \}\tag{2.56}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = u [ n ]\tag{2.53}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] + 2 ^ { n } u [ - n ]\tag{2.52}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
[ x _ { 1 } ( t ) + x _ { 2 } ( t ) ] * h ( t ) = x _ { 1 } ( t ) * h ( t ) + x _ { 2 } ( t ) * h ( t )\tag{2.51}
$$

[图像描述] part01_4c4613a7d9b0954d002e439235a9a2d1005b8dc3045d2927a2853cf05394bbb7.jpg

离散序列x[n]杆图，n=2至7为高度约4的平台，n=0、1较低，含虚线辅助标注。

就相应于式(2.47)的左边。将式(2.47)应用于式(2.49)，再与式(2.48)的结果相比较，可得图2.23(a)和图2.23(b)的系统是完全一样的。

对于离散时间情况也有相同的解释，只要在图2.23中每个信号用相应的离散量代替即可，即 $x ( t ) , h _ { 1 } ( t ) , h _ { 2 } ( t ) , y _ { 1 } ( t ) , y _ { 2 } ( t )$ 和 $y ( t )$ 分别用 $x [ n ] , h _ { 1 } [ n ] , h _ { 2 } [ n ] , y _ { 1 } [ n ] , y _ { 2 } [ n ]$ 和 $\gamma [ n ]$ 代替。总之，由于卷积运算的分配律，线性时不变系统的并联可以用一个单一的线性时不变系统来代替，而该系统的单位冲激响应就是并联时各个单位冲激响应的和。

同时，由于交换律和分配律，就有

$$
[ x _ { 1 } [ n ] + x _ { 2 } [ n ] ] * h [ n ] = x _ { 1 } [ n ] * h [ n ] + x _ { 2 } [ n ] * h [ n ]\tag{2.50}
$$

和

$$
[ x _ { 1 } ( t ) + x _ { 2 } ( t ) ] * h ( t ) = x _ { 1 } ( t ) * h ( t ) + x _ { 2 } ( t ) * h ( t )\tag{2.51}
$$

这两个式子又说明:线性时不变系统对两个输入和的响应一定等于系统对单个输入响应的和。

下面例子还说明，由于卷积的分配律，可以利用它将一个复杂的卷积分为几个较简单的卷积。

例2.10令 $\gamma [ n ]$ 为下面两个序列的卷积：

$$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] + 2 ^ { n } u [ - n ]\tag{2.52}
$$

$$
h [ n ] = u [ n ]\tag{2.

52}
$$

$$
h [ n ] = u [ n ]\tag{2.53}
$$

注意，沿整个时间轴，序列 ${ \pmb x } [ { \pmb n } ]$ 都是非零的，因此直接来求这个卷积有些烦琐，可以用分配律性质把 $\gamma [ n ]$ 表示为两个较为简单的卷积之和来解。若令 y[n]

$x _ { 1 } \left[ n \right] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } u { \left[ n \right] }$ 和 $x _ { 2 } [ n ] = 2 ^ { n } u [ { \mathbf { \Gamma } } - n ] $ ，那么

$$
y [ n ] = ( x _ { 1 } \{ n \} + x _ { 2 } [ n ] ) * h [ n ]\tag{2.54}
$$

根据卷积的分配律，可将式(2.54)重新写成

$$
y [ n ] = y _ { 1 } [ n ] + y _ { 2 } [ n ]\tag{2.

54)重新写成

$$
y [ n ] = y _ { 1 } [ n ] + y _ { 2 } [ n ]\tag{2.55}
$$

其中

$$
y _ { 1 } \{ n \} = x _ { 1 } \{ n \} * h \{ n \}\tag{2.56}
$$



且

$$
y _ { 2 } [ n ] = x _ { 2 } [ n ] * h [ n ]\tag{2.57}
$$

式(2.56)的卷积 $\gamma _ { 1 } \left[ n \right]$ 由例 2.3 可得 $\left( \alpha = 1 / 2 \right) , \sqrt { \hbar } y _ { 2 } \left[ n \right]$ 则由例2.5求出。它们的和 $\gamma [ n ]$ 如图2.24所示。

图 2.24 例2.10的 $y [ n ] = x [ n ] * h [ n ]$

2.3.3 结合律性质

卷积的另一个重要而有用的性质是它满足结合律(associative)。

3.3 结合律性质

卷积的另一个重要而有用的性质是它满足结合律(associative)。即，在离散时间情况下有

$$
x [ n ] * ( h _ { 1 } [ n ] * h _ { 2 } [ n ] ) = ( x [ n ] * h _ { 1 } [ n ] ) * h _ { 2 } [ n ]
$$

并且在连续时间情况下有

(2.58)

$$
x ( t ) * [ h _ { 1 } ( t ) * h _ { 2 } ( t ) ] \ = \ [ x ( t ) * h _ { 1 } ( t ) ] * h _ { 2 } ( t )\tag{2.59}
$$

这个性质可以直接用求和与积分运算得到证明，习题2.43给出了证明的例子。

作为结合律的一个结果就是对于下面的表示式

$$
y [ n ] = x [ n ] * h _ { 1 } [ n ] * h _ { 2 } [ n ]\tag{2.60}
$$

和

$$
y ( t ) = x ( t ) * h _ { 1 } ( t ) * h _ { 2 } ( t )\tag{2.

60}
$$

和

$$
y ( t ) = x ( t ) * h _ { 1 } ( t ) * h _ { 2 } ( t )\tag{2.61}
$$

不存在二义性，即按照式(2.58)和式(2.59)，按什么顺序来卷积这些信号是没有关系的。

---

## 第 89 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { y [ n ] = w [ n ] * h _ { 2 } [ n ] } } \\
 { { \mathrm { ~ ~ } = \left( x [ n ] * h _ { 1 } [ n ] \right) * h _ { 2 } [ n ] } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { y [ n ] = x [ n ] * h [ n ] } } \\
 { { \qquad = x [ n ] * ( h _ { 1 } [ n ] * h _ { 2 } [ n ] ) } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.25 卷积的结合律性质及结合律与交换律性质对线性时不变系统级联的意义
Context: 将交换律与结合律结合在一起，可以发现线性时不变系统的另一个十分重要的性质。根据图2.25(a)和图2.25(b)可以得出，两个线性时不变系统级联后的冲激响应就是它们单个冲激响应的卷积。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = K \delta [ n ]\tag{2.62}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = 2 x ^ { 2 } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = 4 x ^ { 2 } [ n ]
$$

25(b)可以得出，两个线性时不变系统级联后的冲激响应就是它们单个冲激响应的卷积。因为卷积是可以交换的，所以能够用两种次序中的任一种来求 $h _ { 1 } \left[ n \right]$ 和 $h _ { 2 } \left[ n \right]$ 的卷积:这样图2.25(b)和图2.25(c)就是等效的了，再根据结合律，又依次等效到图2.25(d)中的系统。因此，图2.25(a)所示的系统和图2.25(d)所示的系统是完全等效的，但它们级联的次序却交换了。

因此，图2.25(a)所示的系统和图2.25(d)所示的系统是完全等效的，但它们级联的次序却交换了。因此，两个线性时不变系统级联后的单位冲激响应与它们在级联中的次序无关。事实上，这个结论对任意多个线性时不变系统的级联都成立，即只要关注的是整个系统的冲激响应，它们的级联次序就是无关紧要的。对于连续时间情况也有同样的结论。 值得特别强调的是，线性时不变系统级联的特性，其总系统响应与系统级联次序无关这一点对这样一类系统是很特别的。

相比之下，一般来说非线性系统的级联，要想不改变总的响应，其级联次序就不能改变。例如，有两个无记忆系统

图2.25(a)和图2.25(b)以离散时间系统为例来解释结合律的意义。在图2.25(a)中，

$$
\begin{array} { l } { { y [ n ] = w [ n ] * h _ { 2 } [ n ] } } \\
 { { \mathrm { ~ ~ } = \left( x [ n ] * h _ { 1 } [ n ] \right) * h _ { 2 } [ n ] } } \end{array}
$$

在图2.25(b)中，

$$
\begin{array} { l } { { y [ n ] = x [ n ] * h [ n ] } } \\
 { { \qquad = x [ n ] * ( h _ { 1 } [ n ] * h _ { 2 } [ n ] ) } } \end{array}
$$

根据结合律，图2.25(a)中两个系统的级联就等效于图2.25(b)中的单一系统。这一结果可以一般化到任意多个线性时不变系统的级联，并且对连续时间情况也有相同的意义和结论。

将交换律与结合律结合在一起，可以发现线性时不变系统的另一个十分重要的性质。根据图2.25(a)和图2.

根据图2.25(a)和图2.25(b)可以得出，两个线性时不变系统级联后的冲激响应就是它们单个冲激响应的卷积。因为卷积是可以交换的，所以能够用两种次序中的任一种来求 $h _ { 1 } \left[ n \right]$ 和 $h _ { 2 } \left[ n \right]$ 的卷积:这样图2.25(b)和图2.25(c)就是等效的了，再根据结合律，又依次等效到图2.25(d)中的系统。因此，图2.25(a)所示的系统和图2.25(d)所示的系统是完全等效的，但它们级联的次序却交换了。因此，两个线性时不变系统级联后的单位冲激响应与它们在级联中的次序无关。事实上，这个结论对任意多个线性时不变系统的级联都成立，即只要关注的是整个系统的冲激响应，它们的级联次序就是无关紧要的。对于连续时间情况也有同样的结论。

对于连续时间情况也有同样的结论。

图2.25 卷积的结合律性质及结合律与交换律性质对线性时不变系统级联的意义

值得特别强调的是，线性时不变系统级联的特性，其总系统响应与系统级联次序无关这一点对这样一类系统是很特别的。相比之下，一般来说非线性系统的级联，要想不改变总的响应，其级联次序就不能改变。例如，有两个无记忆系统，一个是乘以2，而另一个是将输入平方，那么先乘以2，再求平方，就得

$$
y [ n ] = 4 x ^ { 2 } [ n ]
$$

而若先求平方，再乘以2，就是

$$
y [ n ] = 2 x ^ { 2 } [ n ]
$$

因此，在级联中次序可以交换只是线性时不变系统的一种特性。事实上，如习题2.51所证明的，一般而言既要求线性，又要求时不变性，才能使这一性质成立。

2.3.

51所证明的，一般而言既要求线性，又要求时不变性，才能使这一性质成立。

2.3.4 有记忆和无记忆线性时不变系统

1.6.1节已经指出，若一个系统在任何时刻的输出仅与同一时刻的输入值有关，它就是无记忆的。由式(2.39)可见，对一个离散时间线性时不变系统来说，唯一能使这一点成立的就只有：对 $n { \not = } 0 , h [ n ] = 0$ ，这时其单位冲激响应为

$$
h [ n ] = K \delta [ n ]\tag{2.62}
$$

其中 $K = h [ 0 ]$ 是一个常数，卷积和就变为如下关系：

---

## 第 90 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] * h _ { \mathrm { l } } [ n ] = \delta [ n ]\tag{2.67}
$$ $$
h ( t ) \ast h _ { 1 } ( t ) = \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] \delta [ n - k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = K x ( t )\tag{2.64}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) \ast h _ { 1 } ( t ) = \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = K \delta ( t )\tag{2.65}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) * h _ { \mathrm { l } } ( t ) = \delta ( t )\tag{2.66}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] * h _ { \mathrm { l } } [ n ] = \delta [ n ]\tag{2.67}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t - t _ { 0 } )\tag{2.68}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { x [ n ] = x [ n ] * \delta [ n ] } } \\
 { { x ( t ) = x ( t ) * \delta ( t ) } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = K x [ n ]\tag{2.63}
$$

[图像描述] part01_0bcc5a64ba3b8a9faebec5809e37420c69fe058c6b50b18b5a52f049e7c1f565.jpg

离散系统方框图，x[n]依次经A(Ω)、H(Ω)、H(Ω)与A(Ω)模块及理想低通滤波器，输出y(t)。

$$
y [ n ] = K x [ n ]\tag{2.63}
$$

如果一个离散时间线性时不变系统，它的单位脉冲响应 $h [ n ]$ 对于 $n \neq 0$ 不全为零，这个系统就是有记忆的。由式(2.42)所给出的系统就是一个有记忆的线性时不变系统的例子，这个系统单位脉冲响应由式(2.41)给出，它在 $n = 1$ 时不等于零。

对于连续时间线性时不变系统，根据式(2.40)也能推出有关记忆和无记忆的类似性质。这就是若一个连续时间线性时不变系统 $h ( t )$ ，在 $\scriptstyle t \neq 0$ 时 $h ( t ) = 0$ ，则该系统就是无记忆的；并且这样一个无记忆的线性时不变系统具有

$$
y ( t ) = K x ( t )\tag{2.64}
$$

其单位冲激响应为

$$
h ( t ) = K \delta ( t )\tag{2.65}
$$

其中K为某一常数。

64}
$$

其单位冲激响应为

$$
h ( t ) = K \delta ( t )\tag{2.65}
$$

其中K为某一常数。

注意，若 $K = 1$ ，那么这些系统就变成恒等系统，其输出等于输入，单位冲激响应等于单位冲激。这时，卷积和与卷积积分公式就意味着

$$
\begin{array} { c } { { x [ n ] = x [ n ] * \delta [ n ] } } \\
 { { x ( t ) = x ( t ) * \delta ( t ) } } \end{array}
$$

这两个式子就是离散时间和连续时间单位冲激函数的筛选性质，即

$$
x [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] \delta [ n - k ]
$$

$$
x ( t ) = \int _ { - \infty } ^ { + \infty } x ( \tau ) \delta ( t - \tau ) \mathrm { d } \tau
$$

2.3.

3.5 线性时不变系统的可逆性

考虑冲激响应为 $h ( t )$ 的连续时间线性时不变系统，根据在1.6.2节的讨论，仅当存在一个逆系统，其与原系统级联后所产生的输出等于第一个系统的输入时，这个系统才是可逆的。而且，如果一个线性时不变系统是可逆的，那么它就有一个线性时不变的逆系统(见习题2.50)。因此，就有图2.26这样的图，给定一个系统，其冲激响应为 $h ( t )$ ，逆系统的冲激响应是 $h _ { 1 } \left( t \right)$ ，它的输出是 ${ \pmb w } ( t ) = { \pmb x } ( t )$ ,这样图2.26(a)的级联系统就与图2.26(b)的恒等系统一样。因为图 $2 .

这样图2.26(a)的级联系统就与图2.26(b)的恒等系统一样。因为图 $2 . 2 6 ( \mathrm { \mathbf a } )$ 的总冲激响应是 $h ( t ) \ast h _ { 1 } ( t )$ ，而 $h _ { 1 } \left( t \right)$ 又必须满足它是逆系统冲激响应的条件，即

$$
h ( t ) * h _ { \mathrm { l } } ( t ) = \delta ( t )\tag{2.66}
$$

类似地，在离散时间情况下，一个冲激响应为 $\displaystyle h [ n ]$ 的线性时不变系统的逆系统的冲激响应 $h _ { 1 } \left[ n \right]$ 也必须满足

$$
h [ n ] * h _ { \mathrm { l } } [ n ] = \delta [ n ]\tag{2.67}
$$

$$
h ( t ) \ast h _ { 1 } ( t ) = \delta ( t )
$$

激响应为 $h _ { 1 } \ ( \ t )$ 的系统就是冲激响应为 $\textit { h } ( \textit { t } )$ 的系统的逆系统

下面两个例子用来说明可逆性及其逆系统的构成。

例2.11 考虑一个纯时移组成的线性时不变系统

$$
y ( t ) = x ( t - t _ { 0 } )\tag{2.68}
$$

---

## 第 91 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] u [ n - k ]\tag{2.72}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ]\tag{2.73}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t - t _ { 0 } ) = x ( t ) * \delta ( t - t _ { 0 } )\tag{2.70}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { 1 } ( t ) = \delta ( t + t _ { 0 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { h [ n ] * h _ { 1 } [ n ] = u [ n ] * \{ \delta [ n ] - \delta [ n - 1 ] \} } } \\
 { { \ \qquad = u [ n ] * \delta [ n ] - u [ n ] * \delta [ n - 1 ] } } \\
 { { \ \qquad = u [ n ] - u [ n - 1 ] } } \\
 { { \ \qquad = \delta [ n ] \qquad } } \end{array}\tag{2.76}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h _ { 1 } [ n ] = \delta [ n ] - \delta [ n - 1 ]\tag{2.75}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] - x [ n - 1 ]\tag{2.74}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \delta ( t - t _ { 0 } )\tag{2.69}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) * h _ { 1 } ( t ) = \delta ( t - t _ { 0 } ) * \delta ( t + t _ { 0 } ) = \delta ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = u [ n ]\tag{2.71}
$$

若 $t _ { 0 } > 0$ 则系统是延时的；若 $t _ { 0 } < 0$ 则系统是超前的。例如，若 $t _ { 0 } > 0$ ，那么在t时刻的输出等于更早些时刻 ${ \pmb t } - { \pmb t } _ { 0 }$ 的输入值。若 $\pmb { t _ { 0 } } = \mathbf { 0 }$ ，式(2.68)就是恒等系统，因此是无记忆的；而对于其他任何$t _ { 0 }$ 值，系统都是有记忆的，因为系统所响应的输入值不在当前时刻。

令输入为 $\delta ( t )$ ，可得式(2.68)系统的单位冲激响应

$$
h ( t ) = \delta ( t - t _ { 0 } )\tag{2.69}
$$

因此，

$$
x ( t - t _ { 0 } ) = x ( t ) * \delta ( t - t _ { 0 } )\tag{2.70}
$$

即，一个信号与一个移位冲激的卷积就是该信号的移位。

70}
$$

即，一个信号与一个移位冲激的卷积就是该信号的移位。

为了从输出中恢复输入，即其逆系统要做的就是将输出再移回来，那么具有这种补偿时间移位的系统就是其逆系统，即

$$
h _ { 1 } ( t ) = \delta ( t + t _ { 0 } )
$$

那么

$$
h ( t ) * h _ { 1 } ( t ) = \delta ( t - t _ { 0 } ) * \delta ( t + t _ { 0 } ) = \delta ( t )
$$

类似地，在离散时间情况下，一个纯时移系统的单位脉冲响应为 $\delta [ n - n _ { 0 } ]$ ，这样任一信号与一个移位单位脉冲的卷积就是该信号的移位。另外，具有单位脉冲响应为 $\delta [ n - n _ { 0 } ]$ 的线性时不变系统的逆系统就是将输出朝相反方向再移位相同量的线性时不变系统，即具有单位脉冲响应为 $\delta [ n + n _ { 0 } ]$ 的线性时不变系统。

例2.12 有一个线性时不变系统，其单位脉冲响应为

$$
h [ n ] = u [ n ]\tag{2.71}
$$

利用卷积和来计算该系统对任意输入的响应：

$$
y [ n ] = \sum _ { k = - \infty } ^ { + \infty } x [ k ] u [ n - k ]\tag{2.72}
$$

因为， $n - k < 0$ 时 $u \big [ n - k \big ] = 0$ ，而 $\textstyle n - k \geq 0$ 时 $u \left[ n - k \right] = 1$ ，所以式(2.72)变成

$$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ]\tag{2.73}
$$

这就是最早在1.6.1节曾遇到的系统[见式(1.6.1)]，它是一个相加器或称累加器，将直到当前时刻的全部输入值加起来。在1.6.2节已经知道，该系统是可逆的，其逆系统由式(1.99)给出为

$$
y [ n ] = x [ n ] - x [ n - 1 ]\tag{2.

99)给出为

$$
y [ n ] = x [ n ] - x [ n - 1 ]\tag{2.74}
$$

这就是一次差分(first difference)运算。令 ${ \pmb x } [ { \pmb n } ] = \delta [ { \pmb n } ]$ ，求得该逆系统的冲激响应是

$$
h _ { 1 } [ n ] = \delta [ n ] - \delta [ n - 1 ]\tag{2.75}
$$

检查一下就会发现，式(2.71)的 $\mathbf { \delta } _ { h \left[ n \right] }$ 和式(2.75)的 $\pmb { h } _ { 1 } \big [ \pmb { n } \big ]$ 的确是一对互为可逆的线性时不变系统的冲激响应，只要证明式(2.

67)成立就能得出这一结论，由简单计算

$$
\begin{array} { l } { { h [ n ] * h _ { 1 } [ n ] = u [ n ] * \{ \delta [ n ] - \delta [ n - 1 ] \} } } \\
 { { \ \qquad = u [ n ] * \delta [ n ] - u [ n ] * \delta [ n - 1 ] } } \\
 { { \ \qquad = u [ n ] - u [ n - 1 ] } } \\
 { { \ \qquad = \delta [ n ] \qquad } } \end{array}\tag{2.76}
$$

2.3.6 线性时不变系统的因果性

1.6.3节已经介绍过因果性质，即一个因果系统的输出只取决于现在和过去的输入值。现在利用线性时不变系统的卷积和与卷积积分，可以把这一性质与线性时不变系统冲激响应的相应性质联系起来。

一个离散时间线性时不变系统若要是因果的， $\pmb { \gamma } [ \pmb { n } ]$ 就必须与 $k > n$ 的 ${ \pmb x } [ { \pmb k } ] \pmb { \mathcal { \bar { x } } }$ 关，由式(2.39)可以看出，为此乘以 ${ \pmb x } [ k ]$ 的所有系数 $\pmb { h } \left[ \pmb { n } - \pmb { k } \right]$ 对于 $k > n$ 都必须为零，那么这就要求因果离散时间线性时不变系统的冲激响应满足下面条件：

---

## 第 92 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = 0 , \qquad n < 0\tag{2.77}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| y [ n ] | \leqslant \sum _ { k = - \infty } ^ { + \infty } \big | h [ k ] \big | \big | x [ n - k ] \big |\tag{2.84}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ] h [ n - k ]\tag{2.78}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| y [ n ] | \leqslant B \sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| , \quad \vec { x } \mathrm { { J } } \mathbf { \mathcal { W } } \mathbf { \mathcal { F } } \mathbf { \mathcal { H } } \mathbf { \dot { H } } \mathbf { \dot { J } } n\tag{2.85}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau = \int _ { 0 } ^ { \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau\tag{2.81}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| y [ n ] | = \left| \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ] \right|\tag{2.83}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| x [ n ] | < B , \ x \pm E \mp \cdots \ n\tag{2.82}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { \infty } h [ k ] x [ n - k ]\tag{2.79}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = 0 , \qquad t < 0\tag{2.80}
$$

$$
h [ n ] = 0 , \qquad n < 0\tag{2.77}
$$

根据式(2.77).一个因果线性时不变系统的冲激响应在冲激出现之前必须为零，这就与因果性的直观概念相一致。更一般的情况如习题1.44所指出的，一个线性系统的因果性就等效于初始松弛(initial rest)的条件；也就是说，如果一个因果系统的输入在某个时刻点以前是零，那么其输出在那个时刻以前也必须是零。要强调的是，因果性和初始松弛条件的等效仅适合于线性系统。例如在1.6.6节所讨论的，系统 $y [ n ] = 2 x [ n ] + 3$ 不是线性的，然而它却是因果的，并且还是无记忆的。但是，在 $\pmb { x } \big [ \pmb { n } \big ] = \mathbf { 0 }$ 时， $y [ n ] = 3 { \neq } 0$ ，所以它并不满足初始松弛的条件。

对于一个因果离散时间线性时不变系统，式(2.77)的条件就意味着式(2.39)的卷积和变为

$$
y [ n ] = \sum _ { k = - \infty } ^ { n } x [ k ] h [ n - k ]\tag{2.78}
$$

而式(2.43)的另一种等效形式就为

$$
y [ n ] = \sum _ { k = 0 } ^ { \infty } h [ k ] x [ n - k ]\tag{2.79}
$$

类似地，若

$$
h ( t ) = 0 , \qquad t < 0\tag{2.80}
$$

一个连续时间线性时不变系统就是因果的，这时卷积积分由下式给出：

$$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) h ( t - \tau ) \mathrm { d } \tau = \int _ { 0 } ^ { \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau\tag{2.81}
$$

例2.

81}
$$

例2.12中的累加器 $\pmb { h } \big [ \pmb { n } \big ] = \pmb { u } \big [ \pmb { n } \big ]$ 及其逆系统 $\pmb { h } \big [ \pmb { n } \big ] = \pmb { \delta } \big [ \pmb { n } \big ] - \pmb { \delta } \big [ \pmb { n } - \pmb { 1 } \big ]$ 都满足式(2.77)，因此都是因果的。当 $\scriptstyle t _ { 0 } \geqslant 0$ 时冲激响应 $h ( t ) = \delta \bigl ( t - t _ { 0 } \bigr )$ 的纯时移系统是因果的(这时的时移是一个延时)，而当 $t _ { 0 } < 0$ 时就不是因果的(这时的时移是一个超前，说明输出可以预计将来的输入值)。

最后，虽然因果性只是系统的一个特性，但是一般也将 $\smash { n < 0 }$ 或 $t < 0$ 时为零的信号称为因果信号。这一术语来自式(2.77)和式(2.

这一术语来自式(2.77)和式(2.80)：一个线性时不变系统的因果性就等效于它的冲激响应是一个因果信号。

2.3.7 线性时不变系统的稳定性

1.6.4节曾提到，如果一个系统对于每一个有界的输入，其输出都是有界的，就称该系统是稳定的。现在来看看一个稳定的线性时不变系统应该具备什么条件。设输入 ${ \pmb x } [ { \pmb n } ]$ 是有界的，其界为B，即

$$
| x [ n ] | < B , \ x \pm E \mp \cdots \ n\tag{2.82}
$$

现在把这样一个有界的输入加到一个单位脉冲响应为 $\pmb { h } [ \pmb { n } ]$ 的线性时不变系统上，则按卷积和公式，响应输出的绝对值为

$$
| y [ n ] | = \left| \sum _ { k = - \infty } ^ { + \infty } h [ k ] x [ n - k ] \right|\tag{2.

83}
$$

因为乘积和的绝对值总不大于绝对值乘积的和，所以

$$
| y [ n ] | \leqslant \sum _ { k = - \infty } ^ { + \infty } \big | h [ k ] \big | \big | x [ n - k ] \big |\tag{2.84}
$$

由于式(2.82)的条件，对于任何n和k都有 $| x [ n - k ] | < B$ ，那么再结合式(2.84)，这就意味着

$$
| y [ n ] | \leqslant B \sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| , \quad \vec { x } \mathrm { { J } } \mathbf { \mathcal { W } } \mathbf { \mathcal { F } } \mathbf { \mathcal { H } } \mathbf { \dot { H } } \mathbf { \dot { J } } n\tag{2.85}
$$

---

## 第 93 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } \left| h [ n ] \right| = \sum _ { n = - \infty } ^ { + \infty } \left| \delta [ n - n _ { 0 } ] \right| = 1\tag{2.88}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \mathrm { d } \tau < \infty\tag{2.87}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { \infty } \left| u [ n ] \right| = \sum _ { n = 0 } ^ { \infty } u [ n ] = \infty
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| < \infty\tag{2.86}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \left| y ( t ) \right| = \left| \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau \right| } \\
 { \displaystyle \qquad \leqslant \int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \left| x ( t - \tau ) \right| \mathrm { d } \tau } \\
 { \displaystyle \qquad \leqslant B \int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \mathrm { d } \tau } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau\tag{2.90}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | h ( \tau ) | \mathrm { d } \tau = \int _ { - \infty } ^ { + \infty } | \delta ( \tau - t _ { 0 } ) | \mathrm { d } \tau = 1\tag{2.89}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau = u ( t )
$$

由式(2.85)可以得出，如果单位脉冲响应是绝对可和(absolutely summable)的，即

$$
\sum _ { k = - \infty } ^ { + \infty } \left| h [ k ] \right| < \infty\tag{2.86}
$$

那么 $\gamma [ n ]$ 就是有界的，因此系统是稳定的。式(2.86)是保证一个离散时间线性时不变系统稳定性的充分条件；事实上，这个条件也是一个必要条件。因为如习题2.49所证明的，若式(2.86)不满足，就会由一些有界的输入而产生无界的输出。由此，一个离散时间线性时不变系统的稳定性就完全等效于式(2.86)。

在连续时间情况下，利用线性时不变系统的单位冲激响应可以得出有关稳定性的类似结果。这就是，若对所有的t有 $\vert \boldsymbol { x } ( t ) \vert < B$ ，与式(2.83)至式(2.

这就是，若对所有的t有 $\vert \boldsymbol { x } ( t ) \vert < B$ ，与式(2.83)至式(2.85)类似地就有

$$
\begin{array} { l } { \displaystyle \left| y ( t ) \right| = \left| \int _ { - \infty } ^ { + \infty } h ( \tau ) x ( t - \tau ) \mathrm { d } \tau \right| } \\
 { \displaystyle \qquad \leqslant \int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \left| x ( t - \tau ) \right| \mathrm { d } \tau } \\
 { \displaystyle \qquad \leqslant B \int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \mathrm { d } \tau } \end{array}
$$

因此，若单位冲激响应是绝对可积(absolutely integrable)的，即

$$
\int _ { - \infty } ^ { + \infty } \left| h ( \tau ) \right| \mathrm { d } \tau < \infty\tag{2.87}
$$

则该系统是稳定的。与离散时间情况一样，如果式(2.

87}
$$

则该系统是稳定的。与离散时间情况一样，如果式(2.87)不满足，总能找到一些有界的输入而产生无界的输出，因此一个连续时间线性时不变系统的稳定性就完全等效于式(2.87)。下面两个例子就用式(2.86)和式(2.87)来检验系统的稳定性。

例2.13 现考虑在连续时间和离散时间情况下都是纯时移的系统。在离散时间情况下，

$$
\sum _ { n = - \infty } ^ { + \infty } \left| h [ n ] \right| = \sum _ { n = - \infty } ^ { + \infty } \left| \delta [ n - n _ { 0 } ] \right| = 1\tag{2.88}
$$

而在连续时间情况下，

$$
\int _ { - \infty } ^ { + \infty } | h ( \tau ) | \mathrm { d } \tau = \int _ { - \infty } ^ { + \infty } | \delta ( \tau - t _ { 0 } ) | \mathrm { d } \tau = 1\tag{2.

89}
$$

可以得出，这两个系统都是稳定的。这点毫不奇怪，因为一个在幅度上有界的信号，这个信号经任意时移后仍是有界的。

现在再考虑例2.12中的累加器。1.6.4节已经讨论过这是一个不稳定的系统，因为如果将一个常数输入加到一个累加器上，输出就会无界地增长；由该系统的单位脉冲响应 $u [ n ]$ 不是绝对可和的这一点也能判断该系统是不稳定的，

$$
\sum _ { n = - \infty } ^ { \infty } \left| u [ n ] \right| = \sum _ { n = 0 } ^ { \infty } u [ n ] = \infty
$$

类似地，现在来考虑积分器，它就是连续时间情况下的累加器

$$
y ( t ) = \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau\tag{2.90}
$$

这是一个不稳定的系统，其理由与累加器时完全一样，即一个常数输入会引起一个无限增长的输出。

90}
$$

这是一个不稳定的系统，其理由与累加器时完全一样，即一个常数输入会引起一个无限增长的输出。令 ${ \pmb x } ( t ) = { \pmb \delta } ( \pmb { t } )$ ，该积分器的单位冲激响应就为

$$
h ( t ) = \int _ { - \infty } ^ { t } \delta ( \tau ) \mathrm { d } \tau = u ( t )
$$

---

## 第 94 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = \int _ { - \infty } ^ { t } h ( \tau ) \mathrm { d } \tau\tag{2.93}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = s [ n ] - s [ n - 1 ]\tag{2.92}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s [ n ] = \sum _ { k = - \infty } ^ { n } h [ k ]\tag{2.91}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \frac { \mathrm { d } s ( t ) } { \mathrm { d } t } = s ^ { \prime } ( t )\tag{2.94}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s [ n ] = u [ n ] * h [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | u ( \tau ) | \mathrm { d } \tau = \int _ { 0 } ^ { + \infty } \mathrm { d } \tau = \infty
$$

以及

$$
\int _ { - \infty } ^ { + \infty } | u ( \tau ) | \mathrm { d } \tau = \int _ { 0 } ^ { + \infty } \mathrm { d } \tau = \infty
$$

因为单位冲激响应不是绝对可积的，所以系统不是稳定的。

2.3.8 线性时不变系统的单位阶跃响应

到现在为止可以看到，利用单位冲激响应来表示一个线性时不变系统，使我们能对系统的性质进行非常简洁而清晰的表征；尤其是，由于 $\textstyle h [ n ]$ 或 $h \left( t \right)$ 完全确定了一个线性时不变系统的特性，所以就有可能把稳定性和因果性之类的系统性质与 $\boldsymbol { h } [ n ]$ 或 $h ( t )$ 的性质联系起来。

除了单位冲激响应外，单位阶跃响应(unit step response)s[n]或 $s \left( t \right)$ 也常用来描述一个线性时不变系统的特性， $s [ n ]$ 或 $\pmb { s } \left( t \right)$ 是当 ${ \pmb x } [ { \pmb n } ] = { \pmb u } [ { \pmb n } ]$ 或 ${ \boldsymbol { x } } ( t ) = { \boldsymbol { u } } ( t )$ 时的系统输出响应。由于单位阶跃响应还是有不少应用，值得把它与 $\lceil n \rceil$ 或 $h ( t )$ 的关系联系起来。

由于单位阶跃响应还是有不少应用，值得把它与 $\lceil n \rceil$ 或 $h ( t )$ 的关系联系起来。根据卷积和的表示，一个离散时间线性时不变系统的阶跃响应就是单位阶跃序列与单位脉冲响应的卷积

$$
s [ n ] = u [ n ] * h [ n ]
$$

然而，根据卷积的交换律， $s [ n ] = h [ n ] * u [ n ]$ ，因此 $s [ n ]$ 可以看成输入为 $h [ n ]$ ，系统的单位脉冲响应为 $u [ n ]$ 时的响应。根据例2.12， $\boldsymbol { u } [ n ]$ 是一个累加器的单位脉冲响应，因此有

$$
s [ n ] = \sum _ { k = - \infty } ^ { n } h [ k ]\tag{2.91}
$$

根据式(2.91)和例2.12，很显然 $\textstyle h [ n ]$ 可以依据

$$
h [ n ] = s [ n ] - s [ n - 1 ]\tag{2.

12，很显然 $\textstyle h [ n ]$ 可以依据

$$
h [ n ] = s [ n ] - s [ n - 1 ]\tag{2.92}
$$

从 $\mathbf { \beta } _ { s } [ \mathbf { \gamma } _ { n } ]$ 中恢复出来。这就是说，一个离散时间线性时不变系统的单位阶跃响应是其单位脉冲响应[见式(2.91)]的求和函数。相反，一个离散时间线性时不变系统的单位脉冲响应就是其单位阶跃响应[见式(2.92)]的一次差分。

类似地，在连续时间情况下，单位冲激响应为 $h ( t )$ 的一个线性时不变系统的单位阶跃响应是$s ( t ) = u ( t ) * h ( t )$ ，它也等于一个积分器，其单位冲激响应为 $u ( t )$ ，对输入 $h ( t )$ 的响应。

这就是说，一个连续时间线性时不变系统的单位阶跃响应是其单位冲激响应的积分函数，即

$$
s ( t ) = \int _ { - \infty } ^ { t } h ( \tau ) \mathrm { d } \tau\tag{2.93}
$$

或者由式(2.93)，单位冲激响应是其单位阶跃响应的一阶导数①，即

$$
h ( t ) = \frac { \mathrm { d } s ( t ) } { \mathrm { d } t } = s ^ { \prime } ( t )\tag{2.94}
$$

因此，在连续时间和离散时间情况下，由于线性时不变系统的单位阶跃响应可由其单位冲激响应中求出来，所以单位阶跃响应也能够用来刻画线性时不变系统。在习题2.45中，将利用单位阶跃响应导出线性时不变系统类似于卷积和与卷积积分的表示式。

2.

45中，将利用单位阶跃响应导出线性时不变系统类似于卷积和与卷积积分的表示式。

2.4 用微分和差分方程描述的因果线性时不变系统

一类极为重要的连续时间系统是其输入输出关系用线性常系数微分方程(linear constant-coefficient differential equation)描述的系统。这种形式的方程可以用来描述范围广泛的系统和物理现象。例如，图1.1所示的RC电路的响应和图1.2中汽车在受到加速输入和各种摩擦力之下的运动响应，都能够通过线性常系数微分方程来描述，包括有恢复力和阻尼力的力学系统，化学反应动力学，以及其他很多方面都有类似的微分方程出现。

① 全书都采用式(2.94)的两种符号来表示一阶导数，高阶导数也将采用类似的符号。

---

## 第 95 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )\tag{2.95}
$$

相对应地，一类重要的离散时间系统是其输入输出关系用线性常系数差分方程(linearcon-stant-coefficient difference equation)描述的系统。这种形式的方程可以用来描述许多不同过程的序列行为。例如，在例1.10中可看到差分方程如何用来描述一个银行存户余款的总数，而例1.11则用来描述由微分方程表征的连续时间系统的数字仿真。差分方程也常常出现在专门用于对输入信号完成某种特定运算的离散时间系统中，例如式(1.99)所示的计算相继输入值之差的系统，以及由式(1.104)所代表的计算输入在某一区间内平均值的系统等，都是由差分方程描述的。

全书将会经常考虑和研究由线性常系数微分方程和差分方程描述的系统。这一节只是介绍这类系统在涉及微分和差分方程解法上的一些基本概念，并揭示和剖析由这类方程所描述的系统的某些性质。

在以后的各章中，将要研究其他一些信号与系统的分析方法，这些方法在分析由这类方程所描述的系统能力上，以及在理解它们的特性行为上，都提供了强有力的工具。

2.4.1 线性常系数微分方程

为了介绍由线性常系数微分方程所表征的系统的一些重要概念，考虑类似式(1.85)的一阶微分方程

$$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + 2 y ( t ) = x ( t )\tag{2.95}
$$

其中 $y ( t )$ 为系统的输出， ${ \boldsymbol { x } } ( t )$ 是其输入。例如，若将式(2.95)与微分方程式(1.84)进行对比，就会发现：如果认为 $y ( t )$ 是汽车的速度 ${ \boldsymbol { v } } ( t ) , { \boldsymbol { x } } ( t )$ 为外力f(t)，而式(1.

{ \boldsymbol { x } } ( t )$ 为外力f(t)，而式(1.84)中的参数在单位上进行归一化，以使得 $b / m = 2$ 和 $1 / m = 1$ ，那么式(2.95)就完全是该系统的响应方程。

诸如式(2.95)这样的微分方程，很重要的一点是：它们所给出的是该系统的一种隐含的特性；也就是说，它们所描述的输入和输出的关系并不是将系统输出作为输入函数的一种明确的表达式。为了得到一个明确的表达式，就必须解这个微分方程。要求得一个解，就需要比单独由这个微分方程提供的信息更多的信息。例如，当汽车一直受到 $1 ~ \mathrm { m } / \mathrm { s } ^ { 2 }$ 的固定加速持续了10s，要确定10s时的末速度，就同时需要知道正在行进中的汽车在这个间隔开始时是多快。同样道理，如果1 V的恒定电压源加在图1.

同样道理，如果1 V的恒定电压源加在图1.1的 RC上有10 s，在不知道初始电容上的电压是多少时，也无法能确定第10s时电容器上的电压是多少。

一般来说，为了求解一个微分方程，必须给定一个或多个附加条件；一旦这些条件给定，原则上就能得到一个用输入表示输出的明确的表达式。换句话说，类似式(2.95)的这样一个微分方程描述的只是系统输入和输出间的一种约束关系，但是为了完全表征系统，就必须同时给出附加条件。对于附加条件的不同选择可以导致输入和输出间的不同关系。本书的绝大部分都关注的是将微分方程用于描述因果线性时不变系统，而对这样一类系统，附加条件是取一种特殊而简单的形式。为了说明这一点，并揭示微分方程解的某些基本性质，考虑有一个特定输入信号x(t)时式(2.95)的解①。

为了说明这一点，并揭示微分方程解的某些基本性质，考虑有一个特定输入信号x(t)时式(2.95)的解①。

因为我们已经假定读者熟悉有关线性常系数微分方程的求解方法，所以在这方面的讨论比较简略。为了复习起见，现推荐一本有关常微分方程求解方面的教科书，如 G. Brikhoff 和 G. C. Rota 所著 Ordinary Differential Equations (3rded.) (New York: John Wiley and Sons, 1978),或者 W. E. Boyce 和 R. C. DiPrima 所著 Elementary Differential Equa-tions(3rd ed.

) (New York: John Wiley and Sons, 1978),或者 W. E. Boyce 和 R. C. DiPrima 所著 Elementary Differential Equa-tions(3rd ed. )(New York：John Wiley and Sons，1977)。在电路路理论方面也有很多教科书讨论微分方程的问题，如 L. O. Chua, C. A. Desoer 和 E. S. Kuh 所著 Basic Circuit Theory( New York: McGraw-Hill Book Company, 1987)。正如文中已经提到的，在下面有关章中将给出另一种非常有用的方法来解线性微分方程，而对我们来说这种解法已经够用了。另外，在本章习题中有几个涉及求解微分方程方面的练习题。

---

## 第 96 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boldsymbol { y } _ { p } ( t ) = Y \boldsymbol { \mathrm { e } } ^ { 3 t }\tag{2.99}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { p } ( t ) = { \frac { K } { 5 } } \mathrm { e } ^ { 3 t } , \quad t > 0\tag{2.103}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A s \mathrm { e } ^ { s t } + 2 A \mathrm { e } ^ { s t } = A \mathrm { e } ^ { s t } ( s + 2 ) = 0\tag{2.105}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = 0\tag{2.98}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
0 = A + { \frac { K } { 5 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y = { \frac { K } { 5 } }\tag{2.102}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
3 Y \mathrm { e } ^ { 3 t } + 2 Y \mathrm { e } ^ { 3 t } = K \mathrm { e } ^ { 3 t }\tag{2.100}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y _ { h } ( t ) = A \mathrm { e } ^ { s t }\tag{2.104}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
3 Y + 2 Y = K\tag{2.101}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A = - { \frac { K } { 5 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = A \mathrm { e } ^ { - 2 t } + \frac { K } { 5 } \mathrm { e } ^ { 3 t } , \quad t > 0\tag{2.106}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = y _ { p } ( t ) + y _ { h } ( t )\tag{2.97}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = K \mathrm { e } ^ { 3 t } u ( t )\tag{2.96}
$$

例2.14 现在考虑式(2.95)中当输入信号为

$$
x ( t ) = K \mathrm { e } ^ { 3 t } u ( t )\tag{2.96}
$$

时的解，其中K为某一实数。

式(2.96)的完全解由一个特解(particular solution) $\boldsymbol { \mathcal { Y } } _ { p }$ (t)和一个齐次解(homogeneous solution)$y _ { h } \left( t \right)$ 组成，即

$$
y ( t ) = y _ { p } ( t ) + y _ { h } ( t )\tag{2.97}
$$

这里特解 $y _ { p } \left( t \right)$ 满足式(2.95)，而 $y _ { h } \left( t \right)$ 是以下齐次微分方程的一个解：

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = 0\tag{2.98}
$$

对于像式(2.96)这样的指数输入信号，求特解的通用方法是找一个所谓的受迫晌应(forcedresponse)，即一个与输入形式相同的信号。就式(2.

就式(2.95)而言，因为 $\scriptstyle t > 0$ 时 $\boldsymbol { x } ( t ) = K \boldsymbol { \mathrm { e } } ^ { 3 t }$ ，就可以设想 $\mathbf { \nabla } _ { t > 0 }$ 时一个解的形式为

$$
\boldsymbol { y } _ { p } ( t ) = Y \boldsymbol { \mathrm { e } } ^ { 3 t }\tag{2.99}
$$

其中Y是一个待定的数。将式(2.96)和式(2.99)代入式(2.95)，对 $t > 0$ 可得

$$
3 Y \mathrm { e } ^ { 3 t } + 2 Y \mathrm { e } ^ { 3 t } = K \mathrm { e } ^ { 3 t }\tag{2.100}
$$

在式(2.100)两边消去因子 $\mathbf { e } ^ { 3 t }$ ，就得到了

$$
3 Y + 2 Y = K\tag{2.101}
$$

或者

$$
Y = { \frac { K } { 5 } }\tag{2.102}
$$

所以

$$
y _ { p } ( t ) = { \frac { K } { 5 } } \mathrm { e } ^ { 3 t } ,

102}
$$

所以

$$
y _ { p } ( t ) = { \frac { K } { 5 } } \mathrm { e } ^ { 3 t } , \quad t > 0\tag{2.103}
$$

为了求 $y _ { h } \left( t \right)$ ，假定一个解的形式为

$$
y _ { h } ( t ) = A \mathrm { e } ^ { s t }\tag{2.104}
$$

将其代入式(2.98)后给出

$$
A s \mathrm { e } ^ { s t } + 2 A \mathrm { e } ^ { s t } = A \mathrm { e } ^ { s t } ( s + 2 ) = 0\tag{2.105}
$$

根据这个方程，必须取 $s = - 2$ ，那么 $A \mathbf { e } ^ { \mathbf { \Theta } ^ { - 2 t } }$ 就是式(2.98)在选取任意A下的一个解。利用这一点和式(2.103)，对于 $t > 0$ ，式(2.97)微分方程的解就是

$$
y ( t ) = A \mathrm { e } ^ { - 2 t } + \frac { K } { 5 } \mathrm { e } ^ { 3 t } ,

\quad t > 0\tag{2.106}
$$

正如早先已经指出的，式(2.95)微分方程本身并没有唯一确定对式(2.96)的输 $\lambda \left( t \right)$ 的响应$y ( t )$ 。特别是，式(2.106)中的常数A还未确定。为了确定A的值，除微分方程式(2.95)外需要再给出一个附加条件。习题2.34已说明，不同的附加条件选取会导致不同的解 $y ( t )$ ，结果就有不同的输入和输出之间的关系。已经说过，本书的绝大部分都关注的是用微分和差分方程来描述因果线性时不变系统。所以在这种情况下附加条件要取初始松弛这种形式的条件。如同习题1.44所指出的，这就是：对于一个因果线性时不变系统，若 $t < t _ { 0 }$ 时 ${ \boldsymbol { x } } ( t ) = 0$ ，那么 $t < t _ { 0 }$ 时 $y ( t )$ 必须也等于 $0 _ { \circ }$ 由式(2.

96)可以看到，对这个例子就是 $t < 0$ 时 ${ \pmb x } ( t ) = 0$ ，初始松弛条件就意味着$t < 0$ 时 $y ( t ) = 0$ 。在式(2.106)中 $\pmb { t = 0 }$ ，以 $y ( 0 ) = 0$ 代入，得

$$
0 = A + { \frac { K } { 5 } }
$$

或者

$$
A = - { \frac { K } { 5 } }
$$

---

## 第 97 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \frac { K } { 5 } \left[ \mathrm { e } ^ { 3 t } - \mathrm { e } ^ { - 2 t } \right] u ( t )\tag{2.108}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \frac { K } { 5 } \left[ \mathrm { e } ^ { 3 t } - \mathrm { e } ^ { - 2 t } \right]\tag{2.107}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \frac { 1 } { a _ { 0 } } \sum _ { k = 0 } ^ { M } b _ { k } \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } }\tag{2.110}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{2.109}
$$

据此，对 $t > 0$ 有

$$
y ( t ) = \frac { K } { 5 } \left[ \mathrm { e } ^ { 3 t } - \mathrm { e } ^ { - 2 t } \right]\tag{2.107}
$$

而对 $t < 0$ 有 $\begin{array} { r } { y ( t ) = 0 ( } \end{array}$ 由于初始松弛)，将两者结合在一起，就得到完全解为

$$
y ( t ) = \frac { K } { 5 } \left[ \mathrm { e } ^ { 3 t } - \mathrm { e } ^ { - 2 t } \right] u ( t )\tag{2.108}
$$

由例2.14关于线性常系数微分方程及其表示的系统可以说明很重要的几点。首先，对某个输入 ${ \boldsymbol { x } } ( t )$ 的响应一般都是由一个特解和一个齐次解(即输入置于零时该微分方程的解)所组成。该齐次解往往称为系统的自然响应。简单电路和力学系统的自然响应在习题2.61和习题2.62中说明。

在例2.

简单电路和力学系统的自然响应在习题2.61和习题2.62中说明。

在例2.14中还看到，为了完全确定由式(2.95)的微分方程所描述的系统输入和输出之间的关系，就必须给出附加条件。这一事实的内涵，正如在习题2.34所说明的，就是不同的附加条件的选取会导致不同的输入输出关系。在本例中已经说明，对大部分情况，由微分方程描述的系统都采用初始松弛的条件。在这个例子中，由于 $t < 0$ 时输入为零，所以初始松弛条件就意味着初始条件 $y ( 0 ) = 0$ 。如同习题2.33所表明的，在初始松弛条件下，由式(2.95)所描述的系统就是线性时不变的，而且是因果的①。例如，如果将式(2.96)的输入乘以2，所得出的输出也是式(2.108)输出的两倍。

例如，如果将式(2.96)的输入乘以2，所得出的输出也是式(2.108)输出的两倍。

值得强调的是，初始松弛条件并不表明在某一固定时刻点上的零初始条件，而是在时间上调整这一点，以使在输入变成非零之前，响应一直为零。因此，若 ${ \mathbf { } } t \leqslant t _ { 0 }$ 时 $x \left( { t } \right) = 0$ ，那么对于由式(2.95)描述的因果线性时不变系统，就是 $t \leqslant t _ { 0 }$ 时 $y ( t ) = 0$ ，并且将用初始条件 $y \big ( t _ { 0 } \big ) = 0$ 来求解 $t > t _ { 0 }$ 时的输出。作为一个具体例子，再次考虑图1.1的电路(同时也在例1.8中讨论过)。对于这个例子来说，初始松弛等效于：直到把一个非零的电压源接入该电路为止，电容器上的电压都是零。

因此，如果准备在今天中午开始用这个电路，那么当今天中午接入这个电压源时，初始电容器电压是零；同样，如果明天中午开始用这个电路，那么当明天中午接入这个电压源时，初始电容器电压是零。

这个例子也给我们提供了某些直观认识，就是为什么初始松弛条件会使一个由线性常系数微分方程描述的系统成为时不变的。例如，如果在这个电路上完成一个实验，假定系数R和C不随时间而变化，那么由初始松弛条件开始做，就可以预期，不管这个实验是在今天做，还是在明天做，都会有相同的结果。也就是说，如果在两天里做同样一个实验，在每天的中午电路都是从初始松弛开始，那么就会有相同的响应；只是这两个响应互相有一个一天的时移罢了。

虽然用一阶微分方程式(2.

虽然用一阶微分方程式(2.95)来讨论这些问题，但是相同的概念可以直接推广到由高阶微分方程描述的系统中。一个N阶线性常系数微分方程由如下方程给出：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{2.109}
$$

阶次指的是出现在这个方程中输出 $y ( t )$ 的最高阶导数。当 $N = 0$ 时，式(2.109)就变为

$$
y ( t ) = \frac { 1 } { a _ { 0 } } \sum _ { k = 0 } ^ { M } b _ { k } \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } }\tag{2.110}
$$

① 事实上，在习题2.34中也表明，若式(2.

110}
$$

① 事实上，在习题2.34中也表明，若式(2.95)的初始条件为非零，其系统就属于增量线性的。也就是很像图1.48那样，整个系统可以看成单独由初始条件产生的响应(输入置零)和由初始条件为零时对输入的响应两者的叠加，初始条件为零时对输入的响应也就是由式(2.95)描述的因果线性时不变系统的响应。

---

## 第 98 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y \left( t _ { 0 } \right) = { \frac { \mathrm { d } y \left( t _ { 0 } \right) } { \mathrm { d } t } } = \ldots = { \frac { \mathrm { d } ^ { N - 1 } y \left( t _ { 0 } \right) } { \mathrm { d } t ^ { N - 1 } } } = 0\tag{2.112}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0\tag{2.111}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = 0\tag{2.114}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{2.113}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = { \frac { 1 } { a _ { 0 } } } \left\{ \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ] - \sum _ { k = 1 } ^ { N } a _ { k } y [ n - k ] \right\}\tag{2.115}
$$

这时， $y ( t )$ 就是输入 $x ( t )$ 及其导数的一个明确的函数。对于 $N { \geqslant } 1$ ，式(2.109)就以隐含的形式用输入来给出输出，这时这个方程的分析就以在例2.14中一阶微分方程的讨论相同的步骤进行。γ(t)的解由两部分组成:式(2.109)的特解加上如下齐次微分方程的解：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = 0\tag{2.111}
$$

这个方程的解称为该系统的自然响应(natural response)。

与一阶的情况相同，微分方程式(2.109)不能完全用输入来表征输出，而需要给出附加条件以完全确定系统的输入输出关系。

109)不能完全用输入来表征输出，而需要给出附加条件以完全确定系统的输入输出关系。这些附加条件的不同选取，同样会产生不同的输入输出关系，但本书中大多数情况在处理由微分方程描述的系统时都用初始松弛条件，即若 ${ \mathbf { } } t \leqslant t _ { 0 }$ 时 ${ \pmb x } ( t ) = { \bf 0 }$ 则假设 ${ \mathbf { } } t \leqslant t _ { 0 }$ 时 $\begin{array} { r } { y ( t ) = 0 , } \end{array}$ 。因此，对 $t > t _ { 0 }$ 的响应可以用初始条件

$$
y \left( t _ { 0 } \right) = { \frac { \mathrm { d } y \left( t _ { 0 } \right) } { \mathrm { d } t } } = \ldots = { \frac { \mathrm { d } ^ { N - 1 } y \left( t _ { 0 } \right) } { \mathrm { d } t ^ { N - 1 } } } = 0\tag{2.112}
$$

从式(2.109)的微分方程中计算出来。

112}
$$

从式(2.109)的微分方程中计算出来。在初始松弛条件下，由式(2.109)描述的系统是因果的，并且是线性时不变的。给出式(2.112)的初始条件，原则上输出 $\boldsymbol { y } ( t )$ 就能用例2.14所示的方式解出微分方程来确定，本章末有几道习题对此做进一步的说明。然而在第4章和第9章中还将讨论某些方法，对于连续时间线性时不变系统分析来说，这些方法对微分方程的求解极为方便，特别是还对分析与表征由这类方程描述的系统性质提供了强有力的工具。

2.4.2 线性常系数差分方程

和式(2.109)相对应的离散时间方程就是N阶线性常系数差分方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{2.

113}
$$

这类形式的方程可以完全按对微分方程的类似解法来求解(见习题2.32)①。具体而言， $\gamma [ n ]$ 的解可以写成一个式(2.113)的特解和一个齐次方程

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = 0\tag{2.114}
$$

解的和 $\mid _ { \circ }$ 对该齐次方程的解往往称为由式(2.113)所描述的系统的自然响应。

与连续时间情况下一样，式(2.113)不能用输入来完全表征输出。为此，必须给出某些附加条件。附加条件虽然存在很多可能的选择，都会导致不同的输入-输出关系；但在大多数情况下都用初始松弛条件给出，即若 $n < n _ { 0 }$ 时 $\pmb { x } \left[ \pmb { n } \right] = \pmb { 0 }$ ，那么 $n < n _ { 0 }$ 时 $\gamma [ n ] = 0$ 。在初始松弛条件下，由式(2.

在初始松弛条件下，由式(2.113)描述的系统就是线性时不变的，并且是因果的。

虽然全部这些性质可以直接沿着讨论微分方程的方式并行地予以建立，但是对于离散时间情况还提供了另一种途径。这来源于对式(2.113)的直接观察，式(2.113)可以重新写成如下形式：

$$
y [ n ] = { \frac { 1 } { a _ { 0 } } } \left\{ \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ] - \sum _ { k = 1 } ^ { N } a _ { k } y [ n - k ] \right\}\tag{2.115}
$$

① 关于求解线性常系数差分方程的详细论述，可见 H. Levy，F.

115}
$$

① 关于求解线性常系数差分方程的详细论述，可见 H. Levy，F. Lessman 所著 Finite Difference Equations( New York:Macmil-lan, Inc., 1961),或者 F. B. Hildebrand 所著 Finite Difference Equations and Simulations( Englewood Cliffs, NJ: Prentice-Hall，1968)。在第6章将介绍另一种方法来求解差分方程，这一方法非常便于由线性差分方程描述的线性时不变系统的分析。另外，建议读者去做一些在本章末习题中有关处理差分方程求解的题。

---

## 第 99 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 1 ] = x [ 1 ] + \frac { 1 } { 2 } y [ 0 ] = \frac { 1 } { 2 } K\tag{2.122}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \left\{ \begin{array} { l l } { { \frac { b _ { n } } { a _ { 0 } } } , } & { 0 \leqslant n \leqslant M } \\
 { 0 , } & { \Re { \mathrm { 4 } } \ast \mu } \end{array} \right. }\tag{2.117}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 0 ] = x [ 0 ] + { \frac { 1 } { 2 } } y [ - 1 ] = K\tag{2.121}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ 2 ] = x [ 2 ] + \frac { 1 } { 2 } y [ 1 ] = \left( \frac { 1 } { 2 } \right) ^ { 2 } K\tag{2.123}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ]\tag{2.119}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \sum _ { k = 0 } ^ { M } \left( { \frac { b _ { k } } { a _ { 0 } } } \right) x [ n - k ]\tag{2.116}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = x [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } K\tag{2.124}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{2.118}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = K \delta [ n ]\tag{2.120}
$$

式(2.115)就把n时刻的输出直接用以前的输入和输出值来表示;据此可立即看出需要附加条件。为了计算出 $\gamma [ n ]$ ，就需要知道 $\begin{array} { r } { y [ n - 1 ] , \cdots , y [ n - N ] } \end{array}$ ，因此如果给出了所有n时的输入和一组附加条件，如 $y [ \mathbf { \varepsilon } - N ] , y [ \mathbf { \varepsilon } - N + 1 ] , \cdots , y [ \mathbf { \varepsilon } - 1 ]$ ，那么式(2.115)就能够连续求得各 $\gamma [ n ]$ 值。

式(2.113)至式(2.115)这样形式的方程称为递归方程(recursive equation)，因为它表明利用输入和以前的输出来求输出的过程是一个递归过程。在 $N = 0$ 的特殊情况下，式(2.

在 $N = 0$ 的特殊情况下，式(2.115)就演变成

$$
y [ n ] = \sum _ { k = 0 } ^ { M } \left( { \frac { b _ { k } } { a _ { 0 } } } \right) x [ n - k ]\tag{2.116}
$$

这就是在离散时间情况下与连续时间系统式(2.110)相对应的公式。现在， $\gamma [ n ]$ 是以前的输入值和当前输入值的显函数。为此，式(2.116)称为非递归方程(nonrecursive equation)，因为没有递归地利用前面计算出来的输出值来计算当前的输出值。因此，和式(2.110)给出的系统一样，无须附加条件来确定 $\gamma [ n ]$ 。另外，式(2.116)描述了一个线性时不变系统，由直接计算，这个系统的单位脉冲响应是

$$
h [ n ] = { \left\{ \begin{array} { l l } { { \frac { b _ { n } } { a _ { 0 } } } , } & { 0 \leqslant n \leqslant M } \\
 { 0 ,

} & { 0 \leqslant n \leqslant M } \\
 { 0 , } & { \Re { \mathrm { 4 } } \ast \mu } \end{array} \right. }\tag{2.117}
$$

这就是说，式(2.116)本身就是卷积和的表示。注意，它的单位脉冲响应是有限长的；也就是说，仅仅在一个有限的时间间隔内是非零的。由于这个特点，由式(2.116)表征的系统往往称为有限脉冲响应(finite impulse response，FIR)系统。

虽然对于 $N = 0$ 的情况不要求附加条件，但是这样的条件对于 $N \geqslant 1$ 的递归情况是需要的。为了说明这类方程的求解，并对递归差分方程的性质和特性有所领悟，看一看下面这个简单例子。

例2.15 考虑如下差分方程：

$$
y [ n ] - { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]\tag{2.118}
$$

式(2.

118}
$$

式(2.118)可以表示成

$$
y [ n ] = x [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ]\tag{2.119}
$$

很容易看出，为了求得当前的输出值，需要前一个输出值 $y [ n - 1 ]$ 。因此，为开始进行递归就要求一个初始条件。

例如，假设强加给初始松弛的条件，并考虑输入为

$$
x [ n ] = K \delta [ n ]\tag{2.

例如，假设强加给初始松弛的条件，并考虑输入为

$$
x [ n ] = K \delta [ n ]\tag{2.120}
$$

这时，因为有 $n \leqslant - 1$ 时 $\scriptstyle { \mathbf {  { x } } } [ n ] = 0$ ，初始松弛条件就意味着对于 $n \leqslant - 1$ 有 $\boldsymbol { y } \left[ \boldsymbol { n } \right] = 0$ ，所以就有一个初始条件为 $\begin{array} { r } { y \big [ - 1 \big ] = 0 _ { \mathfrak { c } } } \end{array}$ 由这个初始条件出发，对 $n { \geqslant } 0$ 的各个 $\gamma [ n ]$ 值解出如下：

$$
y [ 0 ] = x [ 0 ] + { \frac { 1 } { 2 } } y [ - 1 ] = K\tag{2.121}
$$

$$
y [ 1 ] = x [ 1 ] + \frac { 1 } { 2 } y [ 0 ] = \frac { 1 } { 2 } K\tag{2.

121}
$$

$$
y [ 1 ] = x [ 1 ] + \frac { 1 } { 2 } y [ 0 ] = \frac { 1 } { 2 } K\tag{2.122}
$$

$$
y [ 2 ] = x [ 2 ] + \frac { 1 } { 2 } y [ 1 ] = \left( \frac { 1 } { 2 } \right) ^ { 2 } K\tag{2.123}
$$

$$
y [ n ] = x [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } K\tag{2.124}
$$

因为初始松弛条件，由式(2.118)表征的系统就是线性时不变的，它的输入-输出特性是完全由它

---

## 第 100 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + a y [ n - 1 ] = b x [ n ]\tag{2.126}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left( \frac { 1 } { 2 } \right) ^ { n } u [ n ]\tag{2.125}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.27 用于由式(2.126)描述的因果系统方框图表示的基本单元。(a) 相加器；(b) 乘以系数；(c) 单位延迟
Context: 这个算法可用图2.28形象化地表示出来。这就是一个反馈系统的例子，因为输出经由一个延迟并乘以一个系数反馈回来，然后与 $b x [ n ]$ 相加。反馈的存在是式(2.127)递归性质的一个直接结果。 图2.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = - a y [ n - 1 ] + b x [ n ]\tag{2.127}
$$

反馈的存在是式(2.127)递归性质的一个直接结果。 图2.28的方框图很清楚地表明这个系统要求有记忆(存储)，这样就必然需要初始条件。特别是，一个延迟就对应于一个记忆单元，因为它必须保留它的输入的前一个值。因此，这个记忆单元的初始值就可作为一个必要的初始条件提供给图2.28或式(2.127)表示的递归运算。当然，

的单位脉冲响应表征的。令 $K = 1$ ，该系统的单位脉冲响应就是

$$
h [ n ] = \left( \frac { 1 } { 2 } \right) ^ { n } u [ n ]\tag{2.125}
$$

应该注意，例2.15的因果线性时不变系统的单位脉冲响应是无限长的。事实上，如果式(2.113)中的 $N { \geqslant } 1$ ，该差分方程就是递归的，相应于这个方程的线性时不变系统再与初始松弛条件结合在一起，一定有无限长的单位脉冲响应。这类系统通常就称为无限脉冲响应(infiniteimpulseresponse，IIR)系统。

前面已经指出过，本书的大多数情况都用递归差分方程来描述和分析线性、时不变和因果的系统，因此通常都有初始松弛的假设。

第5章和第10章还要研究分析离散时间系统的其他方法，这些方法对于线性常系数差分方程的求解，以及分析由这类方程描述的系统性质，提供了更为有用和有效的手段。

2.4.3 用微分和差分方程描述的一阶系统的方框图表示

由线性常系数差分和微分方程描述的系统的一个重要的特点是：能以很简单而且很自然的方式用若于基本运算的方框图互联来表示。这样做是很有意义的。其一是给出一种形象化的表示，这有助于加深对这些系统的特性和性质的理解。另外，这种表示对于系统的仿真或实现有很大的价值。例如，本节要介绍的连续时间系统的方框图表示就是早期模拟计算机对由微分方程描述的系统仿真的基础，并且还能够直接转换为一个程序，以便在数字计算机上对这类系统进行仿真。

除此以外，离散时间差分方程的方框图表示还能为由差分方程描述的系统以数字硬件来实现提供一些简便而有效的方式。这一节将用例1.8到例1.11的一阶因果系统的方框图构成为例，说明隐含在这些方框图表示中的基本概念。习题2.57到习题2.60及第9章和第10章将考虑其他一些更为复杂的微分和差分方程描述的系统方框图的实现问题。

我们由离散时间情况入手，就是由一阶差分方程

$$
y [ n ] + a y [ n - 1 ] = b x [ n ]\tag{2.126}
$$

描述的因果系统开始。为了建立这个系统的方框图表示，注意到式(2.126)的求值要求三种基本运算：相加、乘以系数和延迟(体现 $\gamma [ n ]$ 和 $\gamma [ n - 1 ]$ 之间的关系)。因此，我们来定义三种基本网络单元，如图2.27所示。为了看出这些基本单元怎样用来表示由式(2.

因此，我们来定义三种基本网络单元，如图2.27所示。为了看出这些基本单元怎样用来表示由式(2.126)描述的因果系统，可以把这个方程重新写成一种直接计算输出 $\gamma [ n ]$ 的递归算法形式：

$$
y [ n ] = - a y [ n - 1 ] + b x [ n ]\tag{2.127}
$$

这个算法可用图2.28形象化地表示出来。这就是一个反馈系统的例子，因为输出经由一个延迟并乘以一个系数反馈回来，然后与 $b x [ n ]$ 相加。反馈的存在是式(2.127)递归性质的一个直接结果。

图2.27 用于由式(2.126)描述的因果系统方框图表示的基本单元。(a) 相加器；(b) 乘以系数；(c) 单位延迟

图2.28的方框图很清楚地表明这个系统要求有记忆(存储)，这样就必然需要初始条件。

28的方框图很清楚地表明这个系统要求有记忆(存储)，这样就必然需要初始条件。特别是，一个延迟就对应于一个记忆单元，因为它必须保留它的输入的前一个值。因此，这个记忆单元的初始值就可作为一个必要的初始条件提供给图2.28或式(2.127)表示的递归运算。当然，

---

## 第 101 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = - \frac { 1 } { a } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + \frac { b } { a } x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.31 积分器的方框图表示
Context: 这种表示形式的系统就可以用图2.29中的相加器和系数相乘器，以及由图2.31定义的积分器来实现。图2.32就是利用这些基本单元对该系统的一种方框图表示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } = b x ( t ) - a y ( t )\tag{2.130}
$$ 然后从- $\infty$ 到t积分。若假设由式(2.130)描述的系统是初始松弛的，那么 $\mathrm { d } \gamma ( t ) / \mathrm { d } t$ 从 - ∞到t 的积分就是 γ(t)，因为 $y ( \mathbf { \alpha } - \infty )$ 的值是零，结果可得

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.30 利用相加器、乘以系数和微分
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + a y ( t ) = b x ( t )\tag{2.128}
$$ 第一步就是对该系统确定一种方框图表示，先将方程改写为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.32 利用相加器、乘以系数和积分器的式(2.128)
Context: 因为积分器可以很方便地用运算放大器来实现，因此图2.32的表示就直接导致了模拟实现；确实如此，这种实现既是早期模拟计算机，又是当今模拟计算系统的基础。应该注意，在连续时间情况下，积分器就代表了该系统的记忆存储单元，若将式(2.130)的积分考虑为从某一有限点$t _ { 0 }$ 开始，或许能更加容易地看出这一点，这时

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \int _ { - z } ^ { \prime } \left\{ b x ( \tau ) - a y ( \tau ) \right\} \mathrm { d } \tau\tag{2.131}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图2.29 用于由式(2.128)描述的连续时间系统方框图表示中的一组
Context: 该方程的右边涉及三种基本运算：相加、乘以系数和微分。因此，如果如图2.29所示定义三种基本网络，那么就像离散时间系统所讨论的，可以把式(2.129)表示为这些基本运算单元的互联，如图2.30的方框图表示。 可能的基本单元。(a)相加器；(b)乘以系数；(c)微分器

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + a y ( t ) = b x ( t )\tag{2.128}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } = b x ( t ) - a y ( t )\tag{2.130}
$$

[图像描述] part01_5e4c4b8ada460fcba62ccffda440938e57dd667f44debead94970c8d6347f3a5.jpg

一阶反馈系统方框图，x(t)经求和节点与延时器D及系数-1/a反馈环输出y(t)，标dx(t)/dt。

如果由式(2.126)描述的系统是初始松弛的，存储在该记忆单元内的初始值就为零。

接下来考虑由一阶微分方程描述的因果连续时间系统：

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + a y ( t ) = b x ( t )\tag{2.128}
$$

图2.30 利用相加器、乘以系数和微分

第一步就是对该系统确定一种方框图表示，先将方程改写为

$$
y ( t ) = - \frac { 1 } { a } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + \frac { b } { a } x ( t )
$$

图2.28由式(2.126)描述的离散

(2.129)

时间系统的方框图表示

该方程的右边涉及三种基本运算：相加、乘以系数和微分。因此，如果如图2.29所示定义三种基本网络，那么就像离散时间系统所讨论的，可以把式(2.129)表示为这些基本运算单元的互联，如图2.30的方框图表示。

129)表示为这些基本运算单元的互联，如图2.30的方框图表示。

图2.29 用于由式(2.128)描述的连续时间系统方框图表示中的一组

可能的基本单元。(a)相加器；(b)乘以系数；(c)微分器

虽然后一个图是由式(2.128)描述的因果系统的一种正确表示，但是它并不是最常用的或者直接导致实际实现的表示，这是因为微分器不仅实现困难，并且对误差和噪声又极为灵敏。更为广泛应用的另一种实现是先将式(2.128)写成

$$
{ \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } = b x ( t ) - a y ( t )\tag{2.130}
$$



然后从- $\infty$ 到t积分。若假设由式(2.

130}
$$



然后从- $\infty$ 到t积分。若假设由式(2.130)描述的系统是初始松弛的，那么 $\mathrm { d } \gamma ( t ) / \mathrm { d } t$ 从 - ∞到t 的积分就是 γ(t)，因为 $y ( \mathbf { \alpha } - \infty )$ 的值是零，结果可得

$$
y ( t ) = \int _ { - z } ^ { \prime } \left\{ b x ( \tau ) - a y ( \tau ) \right\} \mathrm { d } \tau\tag{2.131}
$$

这种表示形式的系统就可以用图2.29中的相加器和系数相乘器，以及由图2.31定义的积分器来实现。图2.32就是利用这些基本单元对该系统的一种方框图表示。

图2.31 积分器的方框图表示

图2.32 利用相加器、乘以系数和积分器的式(2.128)

因为积分器可以很方便地用运算放大器来实现，因此图2.

128)

因为积分器可以很方便地用运算放大器来实现，因此图2.32的表示就直接导致了模拟实现；确实如此，这种实现既是早期模拟计算机，又是当今模拟计算系统的基础。应该注意，在连续时间情况下，积分器就代表了该系统的记忆存储单元，若将式(2.130)的积分考虑为从某一有限点$t _ { 0 }$ 开始，或许能更加容易地看出这一点，这时
