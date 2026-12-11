# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 7/14 部分

---

## 第 272 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f [ m ] = \frac { 1 } { N } \sum _ { r = \langle N \rangle } g [ r ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) m }\tag{5.65}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (续表)
Context: 249 5.7 对偶性
Structured table: <table><tr><td>信 号</td>
<td>傅里叶变换</td>
<td colspan="2">傅里叶级数系数(若为周期的)</td>
</tr>
<tr><td>周期方波</td>
<td></td>
<td></td>
<td> $a _ { k } = \frac { \sin \bigg [ \frac { \left( 2 \pi k / N \right) \left( N _ { 1 } + \frac { 1 } { 2 } \right) } { N \sin \left[ 2 \pi k / 2 N \right] } \bigg ] } { N \sin \left[ 2 \pi k / 2 N \right] } ,$ </td>
</tr>
<tr><td> $x [ n ] = \left\{ { \begin{array} { l l } { 1 ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f [ k ] = { \frac { 1 } { N } } \sum _ { n = \langle N \rangle } g [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

[图像描述] part02_3b39978ec4c49795527d6ed173966749fbd8cca08230269a74e8e79a1f9ee7f2.jpg

教材表格截图，多列公式推导含求和与复指数，为变换性质表。

$ </td>
</tr>
<tr><td> $x [ n ] = \left\{ { \begin{array} { l l } { 1 , \ } & { | n | \leqslant N _ { 1 } } \\
 { 0 , \ } & { N _ { 1 } < | n | \leqslant N / 2 } \end{array} } \right.$ </td>
<td> $2 \pi \sum _ { k = - \infty } ^ { + \infty } a _ { k } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> $k \neq 0 , \pm N , \pm 2 N , \cdots$ </td>
<td></td>
</tr>
<tr><td> ${ \pmb x } { \left[ { \pmb n } + { \pmb N } \right] } = { \pmb x } { \left[ { \pmb n } \right] }$  和</td>
<td></td>
<td> $a _ { k } = \frac { 2 N _ { 1 } + 1 } { N } , k = 0 , \pm N ,

k = 0 , \pm N , \pm 2 N , \cdots$ </td>
<td></td>
</tr>
<tr><td> $\sum _ { k = - \infty } ^ { + \infty } \delta [ n - k N ]$ </td>
<td> $\frac { 2 \pi } { N } \sum _ { k = - \infty } ^ { + \infty } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> $a _ { k } = \frac { 1 } { N }$  ，对全部k</td>
<td></td>
</tr>
<tr><td> $a ^ { n } u [ n ] , \mid a \mid < 1$ </td>
<td> $\frac { 1 } { 1 - a \mathbf { e } ^ { \mathrm { - j } \omega } }$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $x [ n ] \left\{ { \begin{array} { l l } { 1 , } & { \ | n | \leqslant N _ { 1 } } \\
 { 0 ,

} & { \ | n | \leqslant N _ { 1 } } \\
 { 0 , } & { \ | n | > N _ { 1 } } \end{array} } \right.$ </td>
<td> $\frac { \sin [ \omega ( N _ { 1 } + \frac { 1 } { 2 } ) ] } { \sin ( \omega / 2 ) }$ </td>
<td></td>
<td></td>
</tr>
<tr><td> ${ \frac { \sin W _ { n } } { \pi n } } = { \frac { W } { \pi } } \mathrm { s i n c } \bigg ( { \frac { W _ { n } } { \pi } } \bigg )$ </td>
<td> $X ( \omega ) = \left\{ { \begin{array} { l l } { 1 , } & { \ 0 \leqslant | \omega | \leqslant \mathbb { W } } \\
 { 0 , } & { \ \mathbb { W } < | \omega | \leqslant \pi } \end{array} } \right.$

} & { \ \mathbb { W } < | \omega | \leqslant \pi } \end{array} } \right.$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $0 < \mathbb { W } < \pi$ </td>
<td> $X ( \omega )$  周期的，周期为  $2 \pi$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $\delta [ n ]$ </td>
<td>1</td>
<td>一</td>
<td></td>
</tr>
<tr><td> $\pmb { u } [ \pmb { n } ]$ </td>
<td> $\frac { 1 } { 1 - \mathrm { e } ^ { - j \omega } } + \sum _ { k = - \infty } ^ { + \infty } \pi \delta ( \omega - 2 \pi k )$ </td>
<td>一</td>
<td></td>
</tr>
<tr><td> $\delta [ n - n _ { 0 } ]$ </td>
<td> $\tt { e } ^ { - \mathrm { { j } } \omega \pi _ { 0 } }$

$\delta [ n - n _ { 0 } ]$ </td>
<td> $\tt { e } ^ { - \mathrm { { j } } \omega \pi _ { 0 } }$ </td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td>二</td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td> $\left( n + 1 \right) a ^ { n } u { \left[ \ n \right] } , \ \left| a \right| < 1$ </td>
<td> $\frac { 1 } { ( 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } }$ </td>
<td>一</td>
<td></td>
</tr>
</table>

<table><tr><td>信 号</td>
<td>傅里叶变换</td>
<td colspan="2">傅里叶级数系数(若为周期的)</td>
</tr>
<tr><td>周期方波</td>
<td></td>
<td></td>
<td> $a _ { k } = \frac { \sin \bigg [ \frac { \left( 2 \pi k / N \right) \left( N _ { 1 } + \frac { 1 } { 2 } \right) } { N \sin \left[ 2 \pi k / 2 N \right] } \bigg ] } { N \sin \left[ 2 \pi k / 2 N \right] } ,$ </td>
</tr>
<tr><td> $x [ n ] = \left\{ { \begin{array} { l l } { 1 , \ } & { | n | \leqslant N _ { 1 } } \\
 { 0 , \ } & { N _ { 1 } < | n | \leqslant N / 2 } \end{array} } \right.$ </td>
<td> $2 \pi \sum _ { k = - \infty } ^ { + \infty } a _ { k } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> $k \neq 0 ,

\pm N , \pm 2 N , \cdots$ </td>
<td></td>
</tr>
<tr><td> ${ \pmb x } { \left[ { \pmb n } + { \pmb N } \right] } = { \pmb x } { \left[ { \pmb n } \right] }$  和</td>
<td></td>
<td> $a _ { k } = \frac { 2 N _ { 1 } + 1 } { N } , k = 0 , \pm N , \pm 2 N , \cdots$ </td>
<td></td>
</tr>
<tr><td> $\sum _ { k = - \infty } ^ { + \infty } \delta [ n - k N ]$ </td>
<td> $\frac { 2 \pi } { N } \sum _ { k = - \infty } ^ { + \infty } \delta \Big ( \omega - \frac { 2 \pi k } { N } \Big )$ </td>
<td> $a _ { k } = \frac { 1 } { N }$  ，对全部k</td>
<td></td>
</tr>
<tr><td> $a ^ { n } u [ n ] ,

\mid a \mid < 1$ </td>
<td> $\frac { 1 } { 1 - a \mathbf { e } ^ { \mathrm { - j } \omega } }$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $x [ n ] \left\{ { \begin{array} { l l } { 1 , } & { \ | n | \leqslant N _ { 1 } } \\
 { 0 , } & { \ | n | > N _ { 1 } } \end{array} } \right.$ </td>
<td> $\frac { \sin [ \omega ( N _ { 1 } + \frac { 1 } { 2 } ) ] } { \sin ( \omega / 2 ) }$ </td>
<td></td>
<td></td>
</tr>
<tr><td> ${ \frac { \sin W _ { n } } { \pi n } } = { \frac { W } { \pi } } \mathrm { s i n c } \bigg ( { \frac { W _ { n } } { \pi } } \bigg )$ </td>
<td> $X ( \omega ) = \left\{ { \begin{array} { l l } { 1 , } & { \ 0 \leqslant | \omega | \leqslant \mathbb { W } } \\
 { 0 ,

} & { \ 0 \leqslant | \omega | \leqslant \mathbb { W } } \\
 { 0 , } & { \ \mathbb { W } < | \omega | \leqslant \pi } \end{array} } \right.

$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $0 < \mathbb { W } < \pi$ </td>
<td> $X ( \omega )$  周期的，周期为  $2 \pi$ </td>
<td></td>
<td></td>
</tr>
<tr><td> $\delta [ n ]$ </td>
<td>1</td>
<td>一</td>
<td></td>
</tr>
<tr><td> $\pmb { u } [ \pmb { n } ]$ </td>
<td> $\frac { 1 } { 1 - \mathrm { e } ^ { - j \omega } } + \sum _ { k = - \infty } ^ { + \infty } \pi \delta ( \omega - 2 \pi k )$ </td>
<td>一</td>
<td></td>
</tr>
<tr><td> $\delta [ n - n _ { 0 } ]$ </td>
<td> $\tt { e } ^ { - \mathrm { { j } } \omega \pi _ { 0 } }$ </td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td>二</td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td> $\left( n + 1 \right) a ^ { n } u { \left[ \ n \right] } ,

\ \left| a \right| < 1$ </td>
<td> $\frac { 1 } { ( 1 - a \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } }$ </td>
<td>一</td>
<td></td>
</tr>
</table>
(续表)

5.7 对偶性

在讨论连续时间傅里叶变换时，已经观察到在分析公式(4.9)和综合公式(4.8)之间有某种对称性或对偶性存在，然而对离散时间傅里叶变换而言，分析公式(5.9)和综合公式(5.8)之间却不存在相应的对偶性。但是，在离散时间傅里叶级数公式(3.94)和公式(3.95)之间却存在一种对偶关系，这将在5.7.1节中进行讨论。另外，在离散时间傅里叶变换和连续时间傅里叶级数之间也存在一种对偶关系，这一关系将在5.7.2节中讨论。

5.7.

7.2节中讨论。

5.7.1 离散时间傅里叶级数的对偶性

因为一个周期信号 $x [ n ]$ 的傅里叶级数系数 ${ \pmb a } _ { k }$ 本身就是一个周期序列，我们就能将这个序列$\pmb { a } _ { k }$ 展开成傅里叶级数。离散时间傅里叶级数的对偶性质意味着周期序列 ${ \pmb a } _ { k }$ 的傅里叶级数系数是$( 1 / N ) \pmb { x } \big [ - \pmb { n } \big ]$ 的值(也就是说正比于原信号在时间反转后的值)。为了更仔细地看出这一点，现考虑两个周期均为N的周期序列，这两个序列通过下列和式联系起来：

$$
f [ m ] = \frac { 1 } { N } \sum _ { r = \langle N \rangle } g [ r ] \mathrm { e } ^ { - \mathrm { j } r ( 2 \pi / N ) m }\tag{5.

65}
$$

如果令 $\pmb { m } = \pmb { k }$ 和 $\mathbf { \nabla } _ { \boldsymbol { r } } = \pmb { n }$ ，则式(5.65)就变成

$$
f [ k ] = { \frac { 1 } { N } } \sum _ { n = \langle N \rangle } g [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

---

## 第 273 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { | n | \leqslant 2 } \\
 { 0 , } & { 2 < | n | \leqslant 4 } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { r = \langle N \rangle } x [ r ] y [ n - r ] \longleftrightarrow N a _ { k } b _ { k }\tag{5.70}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { \mathrm { j } m ( 2 \pi / N ) n } x [ n ] \stackrel { \mathcal { F } S } { \longleftrightarrow } a _ { k - m }\tag{5.69}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] \longleftrightarrow a _ { k }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n - n _ { 0 } ] \longleftrightarrow { a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n _ { 0 } } }\tag{5.68}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f [ n ] = \sum _ { k = \langle N \rangle } { \frac { 1 } { N } } g [ - k ] \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] y [ n ] \ { \overset { { \mathcal { F S } } } { \longleftrightarrow } } \ \sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }\tag{5.71}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] \stackrel { { \mathcal { F S } } } { \longleftrightarrow } f [ k ]\tag{5.66}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
f [ n ] \longleftrightarrow \frac { 1 } { N } g [ - k ]\tag{5.67}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \{ \begin{array} { l l } { \displaystyle \frac { 1 } { 9 } \frac { \sin ( 5 \pi k / 9 ) } { \sin ( \pi k / 9 ) } , \quad } & { k \Re \not \in 9 \not  9 \not  3 \not  3 \not \in } \\
 { \displaystyle 5 } \\
 { \displaystyle \overline { { 9 } } , } & { k \Re \not \in 9 \not  3 \not  3 \not  4 } \end{array} 
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
b _ { k } = \frac { 1 } { 9 } \sum _ { n = - 2 } ^ { 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } 2 \pi n k / 9 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left\{ \begin{array} { l l } { \displaystyle \frac { 1 } { 9 } \frac { \sin ( 5 \pi n / 9 ) } { \sin ( \pi n / 9 ) } , } & { \quad n \Re \Re \Re \Re \left\{ \frac { 1 } { 9 } \frac { 1 } { \sin ^ { 3 } \alpha } \Re \right. } \\
 { \displaystyle \frac { 5 } { 9 } , } & { \quad n \Re \Re \left. \Re \left\{ \frac { 1 } { 9 } \right\} \right\} \frac { 1 } { \cos ^ { 3 } \alpha } \Re } \end{array} \right.\tag{5.72}
$$

将该式与式(3.95)比较可知，序列 $\textstyle f [ k ]$ 就相应于信号 $\varrho [ n ]$ 的傅里叶级数系数。也就是说，如果对一个周期离散时间信号和它的傅里叶级数系数采用在第3章所引人的记法：

$$
x [ n ] \longleftrightarrow a _ { k }
$$

那么，通过式(5.65)相联系的两个周期序列就满足

$$
g [ n ] \stackrel { { \mathcal { F S } } } { \longleftrightarrow } f [ k ]\tag{5.66}
$$

另一方面，若令 $m = n$ 和 $r = - k$ ，则式(5.65)就变为

$$
f [ n ] = \sum _ { k = \langle N \rangle } { \frac { 1 } { N } } g [ - k ] \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n }
$$

将该式与式(3.

94)比较可知， $( 1 / N ) _ { \mathbf { \delta g } } [ - k ]$ 就相应于f[n]的傅里叶级数的系数序列，即

$$
f [ n ] \longleftrightarrow \frac { 1 } { N } g [ - k ]\tag{5.67}
$$

与连续时间情况下一样，这一对偶性意味着：离散时间傅里叶级数的每个性质都有对应的一个对偶关系存在。例如，参照表3.2，如下一对性质就是对偶的：

$$
x [ n - n _ { 0 } ] \longleftrightarrow { a _ { k } \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n _ { 0 } } }\tag{5.68}
$$

$$
\mathrm { e } ^ { \mathrm { j } m ( 2 \pi / N ) n } x [ n ] \stackrel { \mathcal { F } S } { \longleftrightarrow } a _ { k - m }\tag{5.

69}
$$

同理，从该表可以提取的另一对对偶关系如下：

$$
\sum _ { r = \langle N \rangle } x [ r ] y [ n - r ] \longleftrightarrow N a _ { k } b _ { k }\tag{5.70}
$$

$$
x [ n ] y [ n ] \ { \overset { { \mathcal { F S } } } { \longleftrightarrow } } \ \sum _ { l = \langle N \rangle } a _ { l } b _ { k - l }\tag{5.71}
$$

对于离散时间傅里叶级数的性质除了上述结果以外，对偶性还常常用以简化涉及求取傅里叶级数表示式的复杂计算上。这一点将用如下例子给予说明。

例5.16 考虑周期为 $N = 9$ 的如下周期信号：

$$
x [ n ] = \left\{ \begin{array} { l l } { \displaystyle \frac { 1 } { 9 } \frac { \sin ( 5 \pi n / 9 ) } { \sin ( \pi n / 9 ) } ,

} & { \quad n \Re \Re \Re \Re \left\{ \frac { 1 } { 9 } \frac { 1 } { \sin ^ { 3 } \alpha } \Re \right. } \\
 { \displaystyle \frac { 5 } { 9 } , } & { \quad n \Re \Re \left.

} \\
 { \displaystyle \frac { 5 } { 9 } , } & { \quad n \Re \Re \left. \Re \left\{ \frac { 1 } { 9 } \right\} \right\} \frac { 1 } { \cos ^ { 3 } \alpha } \Re } \end{array} \right.\tag{5.72}
$$

第3章曾求得一个矩形方波的傅里叶系数在形式上与式(5.72)很相像。由对偶性使人想到，${ \pmb x } [ { \pmb n } ]$ 的傅里叶系数也一定具有矩形方波的形式。为了更仔细地看出这点，令 ${ \pmb g } [ { \pmb n } ]$ 是一个周期为$N = 9$ 的周期方波，而有

$$
g [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { | n | \leqslant 2 } \\
 { 0 , } & { 2 < | n | \leqslant 4 } \end{array} \right. }

$$

$\varrho [ n ]$ 的傅里叶级数系数 $b _ { k }$ 可由例 3.12 确定为

$$
b _ { k } = \{ \begin{array} { l l } { \displaystyle \frac { 1 } { 9 } \frac { \sin ( 5 \pi k / 9 ) } { \sin ( \pi k / 9 ) } , \quad } & { k \Re \not \in 9 \not  9 \not  3 \not  3 \not \in } \\
 { \displaystyle 5 } \\
 { \displaystyle \overline { { 9 } } , } & { k \Re \not \in 9 \not  3 \not  3 \not  4 } \end{array} 
$$

对于 $\pmb { g } [ \pmb { n } ]$ 的傅里叶级数分析公式(3.95)，现在可以写成

$$
b _ { k } = \frac { 1 } { 9 } \sum _ { n = - 2 } ^ { 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } 2 \pi n k / 9 }
$$

---

## 第 274 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \left\{ \begin{array} { l l } { 1 / 9 , } & { | k | \leqslant 2 } \\
 { 0 , } & { 2 < | k | \leqslant 4 } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \frac { 1 } { 9 } \sum _ { k ^ { \prime } = - 2 } ^ { 2 } \mathrm { e } ^ { + \mathrm { j } 2 \pi n k ^ { \prime } / 9 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { T } \int _ { T } x ( t ) \mathbf { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{5.76}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{5.75}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x \{ n \} = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.74}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 9 } } \sum _ { k = - 2 } ^ { 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } 2 \pi n k / 9 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega\tag{5.73}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g ( t ) = \left\{ \begin{array} { l l } { 1 , \qquad | t | \leqslant T _ { 1 } } \\
 { 0 , \qquad } & { T _ { 1 } < | t | \leqslant \pi } \end{array} \right.
$$

将变量h和n的名称互换，并令 $\pmb { x } [ \pmb { n } ] = \pmb { b } _ { k }$ ，求得

$$
x [ n ] = { \frac { 1 } { 9 } } \sum _ { k = - 2 } ^ { 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } 2 \pi n k / 9 }
$$

再在右边和式中令 $k ^ { \prime } = - k$ ，得到

$$
x [ n ] = \frac { 1 } { 9 } \sum _ { k ^ { \prime } = - 2 } ^ { 2 } \mathrm { e } ^ { + \mathrm { j } 2 \pi n k ^ { \prime } / 9 }
$$

最后，将因子1/9移至求和号里面，可见这个式子的右边就具有对 $x [ n ]$ 的综合公式(3.94)的形式，据此得出 $x [ n ]$ 的傅里叶系数就是

$$
a _ { k } = \left\{ \begin{array} { l l } { 1 / 9 , } & { | k | \leqslant 2 } \\
 { 0 ,

} & { | k | \leqslant 2 } \\
 { 0 , } & { 2 < | k | \leqslant 4 } \end{array} \right.
$$

当然这是周期的，周期 $N = 9$ O

5.7.2 离散时间傅里叶变换和连续时间傅里叶级数之间的对偶性

除了离散时间傅里叶级数的对偶性以外，在离散时间傅里叶变换和连续时间傅里叶级数之间也存在着一种对偶关系。现在让我们将连续时间傅里叶级数公式(3.38)和公式(3.39)与离散时间傅里叶变换公式(5.8)和公式(5.9)进行比较。为方便起见，将这些公式重新写出如下：

$$
x [ n ] = { \frac { 1 } { 2 \pi } } \int _ { 2 \pi } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { j } \omega n } \mathrm { d } \omega\tag{5.

73}
$$

$$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] \mathrm { e } ^ { - \mathrm { j } \omega n }\tag{5.74}
$$

$$
x ( t ) = \sum _ { k = - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } t }\tag{5.75}
$$

$$
a _ { k } = \frac { 1 } { T } \int _ { T } x ( t ) \mathbf { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t\tag{5.76}
$$

可以注意到，式(5.73)和式(5.76)很相像，式(5.74)和式(5.75)也很类似。事实上，可以将式(5.73)和式(5.74)看成周期性频率响应 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 的傅里叶级数表示。

74)看成周期性频率响应 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 的傅里叶级数表示。特别是，因为 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 是$\pmb { \omega }$ 的周期函数，周期为 $2 \pi ,$ 它就有一个用成谐波关系的周期指数函数的加权和的傅里叶级数表示，所有这些成谐波关系的周期指数函数都有一个公共周期 $2 \pi _ { \mathrm { o } }$ 也就是说， $X ( \mathrm { { e } ^ { j \omega } } )$ 能够表示成信号 $\mathrm { e } ^ { \mathrm { i } \omega n } , n = 0 , \pm 1 , \pm 2$ ，…的加权和的傅里叶级数。由式(5.74)可见，在这个展开式中的第n次傅里叶系数（也即与 $\mathbf { e } ^ { \mathrm { j } \omega n }$ 相乘的系数）是 $x \left[ { \begin{array} { l } { - n } \end{array} } \right]$ 。

再者，因为 $X \left( \mathrm { { e } } ^ { \mathrm { { j } } \omega } \right)$ 的周期是 $2 \pi$ ，所以式(5.73)也就能够看成对傅里叶级数系数 $x [ n ]$ 的傅里叶级数的分析公式，也就是在式(5.74)中$X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 的表示式里与 $\textbf { e } ^ { - \mathrm { i } \omega n }$ 相乘的系数。这一对偶关系的应用最好用一个例子来说明。

例5.

这一对偶关系的应用最好用一个例子来说明。

例5.17 可以利用离散时间傅里叶变换综合公式和连续时间傅里叶级数分析公式之间的对偶性来求下面序列的离散时间傅里叶变换：

$$
x \{ n \} = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

为了利用对偶性，首先必须要确认一个周期 $T = 2 \pi$ 的连续时间信号 $g ( t )$ ，其傅里叶系数 $a _ { k } = x [ k ]$ o由例3.5 知道， $g ( t )$ 是一个周期为 $2 \pi ($ 或者等效为基波频率 $\omega _ { 0 } = 1 )$ 的周期性方波，

$$
g ( t ) = \left\{ \begin{array} { l l } { 1 , \qquad | t | \leqslant T _ { 1 } } \\
 { 0 , \qquad } & { T _ { 1 } < | t | \leqslant \pi } \end{array} \right.
$$

---

## 第 275 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表5.3 傅里叶级数与傅里叶变换综合
Context: 表5.3简要地综合了连续和离散时间信号的傅里叶级数和傅里叶变换表示式，同时也指出了每一种情况下的对偶关系。 5.8 由线性常系数差分方程表征的系统
Structured table: <table><tr><td rowspan="2"></td>
<td colspan="2">连续时间</td>
<td colspan="2">离散时间</td>
</tr>
<tr><td>时 域</td>
<td>频 域</td>
<td>时 域</td>
<td>频 域</td>
</tr>
<tr><td>傅里叶级数</td>
<td> $x (

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \sin { \big ( } \pi n / 2 { \big ) } } { \pi n } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } n \omega } \mathrm { d } \omega\tag{5.77}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = { \frac { \sin ( k T _ { 1 } ) } { k \pi } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{5.78}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \left\{ \begin{array} { l l } { 1 , } & { \quad | \omega | \leqslant \pi / 2 } \\
 { 0 , } & { \quad \pi / 2 < | \omega | \leqslant \pi } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \sin \left( \pi k / 2 \right) } { \pi k } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } g ( t ) \mathrm { e } ^ { - \mathrm { j } k t } \mathrm { d } t = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } k t } \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \sin { \big ( } \pi n / 2 { \big ) } } { \pi n } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { \mathrm { j } n \omega } \mathrm { d } \omega
$$

[图像描述] part02_36ff7e980e242a4a0e6476cde938608aabe1044d87199541f4e6284dc1b2ba1e.jpg

教材表格截图，密集中文说明与公式，为性质对照表。

域</td>
<td>时 域</td>
<td>频 域</td>
</tr>
<tr><td>傅里叶级数</td>
<td> $x ( \iota ) \ = \ \sum _ { k \ = \ - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } \iota }$  连续时间，在时间上是周 期的</td>
<td> $a _ { k } ~ = ~ { \frac { 1 } { T _ { 0 } } } \int _ { T _ { 0 } } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t$  周期的</td>
<td> ${ \pmb x } \left[ \frac { } { } { } { \pmb n } \right] ~ = ~ \sum _ { k = \sqrt { N } } a _ { k } \mathrm { e } ^ { \mathrm { i

\frac { } { } { } { \pmb n } \right] ~ = ~ \sum _ { k = \sqrt { N } } a _ { k } \mathrm { e } ^ { \mathrm { i } k ( 2 \pi \pmb { \imath } N ) { \pmb n } }$  的</td>
<td> $a _ { k } \ = \ \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }$  离散频率，在频率上是非离散时间。在时间上是周期离散频率，在频率上是周 期的</td>
</tr>
<tr><td></td>
<td></td>
<td>7</td>
<td>对</td>
<td>←对 偶→</td>
</tr>
<tr><td colspan="3">傅里叶变换

偶→</td>
</tr>
<tr><td colspan="3">傅里叶变换 连续时间，在时间上是非连续频率，在频率上是非离散时间，在时间上是非周连续频率，在频率上是周</td>
<td> $x ( t ) \ = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } X ( \mathrm { i } \omega ) \mathrm { e } ^ { \mathrm { i } \omega } \mathrm { d } \omega \quad X ( \mathrm { j } \omega ) \ = \ \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega } \mathrm
 { d } t \qquad x \left[ n \right] \ = { \frac { 1 } { 2 \pi } } \int _ { \mathbb { Z } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e }

\ = { \frac { 1 } { 2 \pi } } \int _ { \mathbb { Z } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { i } \omega } \mathrm { d } \omega \quad X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \ = \ \sum _ { n = - \infty } ^ { + \infty } x \
left[ n \right] \mathrm { e } ^ { - \mathrm { j } \omega }$ </td>
<td></td>
</tr>
</table>

那么， ${ \boldsymbol { g } } ( t )$ 的傅里叶级数系数是

$$
a _ { k } = { \frac { \sin ( k T _ { 1 } ) } { k \pi } }
$$

这样，若取 $T _ { 1 } = \pi / 2$ ，就有 $\mathbf { \Delta } \mathbf { a } _ { k } = \pmb { x } [ k ]$ 。

这时， ${ \pmb g } ( t )$ 的分析公式是

$$
{ \frac { \sin \left( \pi k / 2 \right) } { \pi k } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } g ( t ) \mathrm { e } ^ { - \mathrm { j } k t } \mathrm { d } t = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } k t } \mathrm { d } t
$$

将h写为n，t写为 $\pmb { \omega }$ ，则有

$$
{ \frac { \sin { \big ( } \pi n / 2 { \big ) } } { \pi n } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { - \mathrm { j } n \omega } \mathrm { d } \omega\tag{5.

77}
$$

在上式两边以-n代换 n，并注意到 sinc函数是偶函数，得出

$$
{ \frac { \sin { \big ( } \pi n / 2 { \big ) } } { \pi n } } = { \frac { 1 } { 2 \pi } } \int _ { - \pi / 2 } ^ { \pi / 2 } ( 1 ) \mathrm { e } ^ { \mathrm { j } n \omega } \mathrm { d } \omega
$$

上式的右边具有 $\pmb { x } [ \pmb { n } ]$ 的傅里叶变换综合公式的形式，这里

$$
X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \left\{ \begin{array} { l l } { 1 , } & { \quad | \omega | \leqslant \pi / 2 } \\
 { 0 , } & { \quad \pi / 2 < | \omega | \leqslant \pi } \end{array} \right.
$$

表5.3简要地综合了连续和离散时间信号的傅里叶级数和傅里叶变换表示式，同时也指出了每一种情况下的对偶关系。

<table><tr><td rowspan="2"></td>
<td

<table><tr><td rowspan="2"></td>
<td colspan="2">连续时间</td>
<td colspan="2">离散时间</td>
</tr>
<tr><td>时 域</td>
<td>频 域</td>
<td>时 域</td>
<td>频 域</td>
</tr>
<tr><td>傅里叶级数</td>
<td> $x ( \iota ) \ = \ \sum _ { k \ = \ - \infty } ^ { + \infty } a _ { k } \mathrm { e } ^ { \mathrm { j } k \omega _ { 0 } \iota }$  连续时间，在时间上是周 期的</td>
<td> $a _ { k } ~ = ~ { \frac { 1 } { T _ { 0 } } } \int _ { T _ { 0 } } x ( t ) \mathrm { e } ^ { - \mathrm { j } k \omega _ { 0 } t } \mathrm { d } t$  周期的</td>
<td> ${ \pmb x } \left[ \frac { } { } { } { \pmb n } \right] ~ = ~ \sum _ { k = \sqrt { N } } a _ { k } \mathrm { e } ^ { \mathrm { i } k ( 2 \pi \pmb { \imath } N ) { \pmb n } }$

{ k = \sqrt { N } } a _ { k } \mathrm { e } ^ { \mathrm { i } k ( 2 \pi \pmb { \imath } N ) { \pmb n } }$  的</td>
<td> $a _ { k } \ = \ \frac { 1 } { N } \sum _ { n = \langle N \rangle } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }$  离散频率，在频率上是非离散时间。在时间上是周期离散频率，在频率上是周 期的</td>
</tr>
<tr><td></td>
<td></td>
<td>7</td>
<td>对</td>
<td>←对 偶→</td>
</tr>
<tr><td colspan="3">傅里叶变换 连续时间，在时间上是非连续频率，在频率上是非离散时间，在时间上是非周连续频率，在频率上是周</td>
<td> $x ( t ) \ = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } X ( \mathrm { i } \omega ) \mathrm { e } ^ { \mathrm { i } \omega } \mathrm { d } \omega \quad X ( \mathrm { j }

} ^ { + \infty } X ( \mathrm { i } \omega ) \mathrm { e } ^ { \mathrm { i } \omega } \mathrm { d } \omega \quad X ( \mathrm { j } \omega ) \ = \ \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega } \mathrm
 { d } t \qquad x \left[ n \right] \ = { \frac { 1 } { 2 \pi } } \int _ { \mathbb { Z } } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \mathrm { e } ^ { \mathrm { i } \omega } \mathrm { d } \omega \quad X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \ = \ \sum _ { n = - \infty } ^ { + \infty } x \
left[ n \right] \mathrm { e } ^ { - \mathrm { j } \omega }$ </td>
<td></td>
</tr>
</table>
表5.3 傅里叶级数与傅里叶变换综合

5.

- \mathrm { j } \omega }$ </td>
<td></td>
</tr>
</table>
表5.3 傅里叶级数与傅里叶变换综合

5.8 由线性常系数差分方程表征的系统

对一个线性时不变系统而言，其输出 $\gamma [ n ]$ 和输入 $\pmb { x } [ \pmb { n } ]$ 之间的线性常系数差分方程一般具有如下形式：

$$
\sum _ { k = 0 } ^ { N } a _ { k } y [ n - k ] = \sum _ { k = 0 } ^ { M } b _ { k } x [ n - k ]\tag{5.78}
$$

由这样的差分方程描述的系统是十分重要而有用的一类系统。这一节将利用离散时间傅里叶变换的几个性质导出由这样一个方程所描述的线性时不变系统的频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 。所采用的方法与4.7节讨论的由线性常系数微分方程所描述的连续时间线性时不变系统是紧密并行的。

---

## 第 276 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = 0 } ^ { M } b _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } X ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 4 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } - { \frac { 2 } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.87}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - a { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.82}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } = { \frac { \sum _ { k = 0 } ^ { M } b _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } } { \sum _ { k = 0 } ^ { N } a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } } }\tag{5.80}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { Y ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) } { X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) } }\tag{5.79}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = a ^ { n } u [ n ]\tag{5.83}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 3 } { 4 } } y [ n - 1 ] + { \frac { 1 } { 8 } } y [ n - 2 ] = 2 x [ n ]\tag{5.84}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - a y [ n - 1 ] = x [ n ]\tag{5.81}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \frac { 2 } { 1 - \frac { 3 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } + \frac { 1 } { 8 } \mathrm { e } ^ { - \mathrm { j } 2 \omega } }\tag{5.85}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 2 } { ( 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.86}
$$

有两种方法来确定 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 。其中的第一种是曾在3.11节对几个简单的差分方程所说明的，这就是利用复指数是线性时不变系统特征函数这一事实来求。若 ${ \pmb x } \left[ { \pmb n } \right] = \mathbf { e } ^ { \mathrm { i } \omega { \pmb n } }$ 是一个线性时不变系统的输入，那么其输出就一定具有 $H ( \mathbf { e } ^ { \mathrm { { j } } \omega } ) \mathbf { e } ^ { \mathrm { { j } } \omega n }$ 这种形式。将这些表达式代入式(5.78)，并做一些代数运算就可以解出 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 。这一节将采用第二种途径，利用离散时间傅里叶变换的卷积、线性和时移性质来求。设 $X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) \mathrm { \bf ~ ,

设 $X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) \mathrm { \bf ~ , } Y ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } )$ 和 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 分别为输入 ${ \pmb x } [ { \pmb n } ]$ 、输出 $\gamma [ n ]$ 和单位脉冲响应 $h [ n ]$ 的傅里叶变换，那么离散时间傅里叶变换的卷积性质就意味着有

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { Y ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) } { X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) } }\tag{5.79}
$$

在式(5.

79}
$$

在式(5.78)两边应用傅里叶变换，并利用线性和时移性质，可得

$$
\sum _ { k = 0 } ^ { N } a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = 0 } ^ { M } b _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } X ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

或者等效为

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } } = { \frac { \sum _ { k = 0 } ^ { M } b _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } } { \sum _ { k = 0 } ^ { N } a _ { k } \mathrm { e } ^ { - \mathrm { j } k \omega } } }\tag{5.80}
$$

将式(5.80)与式(4.

80}
$$

将式(5.80)与式(4.76)进行比较可见，与连续时间情况下一样， $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 是两个多项式的比，但是在离散时间情况下，这些多项式的变量是 $\mathrm { ~ e ~ } ^ { - \mathrm { j } \omega } .$ 。分子多项式的系数就是出现在式(5.78)右边的系数，而分母多项式的系数就是式(5.78)左边的系数。因此，由式(5.78)表征的线性时不变系统的频率响应就能够凭直观写出来。

式(5.78)的差分方程一般称为N阶差分方程，因为它涉及输出 $\gamma [ n ]$ 直到N步的延迟。同时式(5.80) $H ( \mathrm { { e } ^ { \mathrm { { j } } \omega } ) }$ 的分母也是 $\mathbf { e } ^ { - \mathrm { j } \omega }$ 的N阶多项式。

例5.

例5.18 考虑一个因果线性时不变系统，其差分方程为

$$
y [ n ] - a y [ n - 1 ] = x [ n ]\tag{5.81}
$$

其中 $| \mathbf { \em a } | < 1$ 。由式(5.80)，该系统的频率响应是

$$
H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { 1 - a { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }\tag{5.82}
$$

将式(5.82)与例 5.1 比较可知，它就是序列 ${ \pmb a } ^ { \prime } { \pmb u } [ { \pmb n } ]$ 的傅里叶变换。因此，该系统的单位脉冲响应是

$$
h [ n ] = a ^ { n } u [ n ]\tag{5.83}
$$

例5.

因此，该系统的单位脉冲响应是

$$
h [ n ] = a ^ { n } u [ n ]\tag{5.83}
$$

例5.19 考虑一个因果线性时不变系统，其差分方程为

$$
y [ n ] - { \frac { 3 } { 4 } } y [ n - 1 ] + { \frac { 1 } { 8 } } y [ n - 2 ] = 2 x [ n ]\tag{5.84}
$$

由式(5.80)可知，频率响应是

$$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \frac { 2 } { 1 - \frac { 3 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } + \frac { 1 } { 8 } \mathrm { e } ^ { - \mathrm { j } 2 \omega } }\tag{5.85}
$$

为求单位脉冲响应，第一步是要将式(5.

85}
$$

为求单位脉冲响应，第一步是要将式(5.85)的分母因式分解为

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 2 } { ( 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) }\tag{5.86}
$$

$H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 就能按部分分式展开，如同附录中的例A.3那样，展开的结果为

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 4 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } - { \frac { 2 } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.87}
$$

---

## 第 277 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { B _ { 1 1 } } { 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } } + \frac { B _ { 1 2 } } { ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } } + \frac { B _ { 2 1 } } { 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } }\tag{5.90}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
B _ { 1 1 } = - 4 , \quad B _ { 1 2 } = - 2 , \quad B _ { 2 1 } = 8
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = 4 \left( \frac { 1 } { 2 } \right) ^ { n } u [ n ] - 2 \left( \frac { 1 } { 4 } \right) ^ { n } u [ n ]\tag{5.88}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 4 } } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left[ \frac { 2 } { ( 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) } \right] \left[ \frac { 1 } { 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } } \right] } } \\ { { = \displaystyle \frac { 2 } { ( 1 - \f

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \left\{ - 4 \left( \frac { 1 } { 4 } \right) ^ { n } - 2 ( n + 1 ) \left( \frac { 1 } { 4 } \right) ^ { n } + 8 \left( \frac { 1 } { 2 } \right) ^ { n } \right\} u [ n ]\tag{5.92}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - { \frac { 4 } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } - { \frac { 2 } { ( 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } } } + { \frac { 8 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.91}
$$

其中每一项的逆变换都可凭直观写出，其结果为

$$
h [ n ] = 4 \left( \frac { 1 } { 2 } \right) ^ { n } u [ n ] - 2 \left( \frac { 1 } { 4 } \right) ^ { n } u [ n ]\tag{5.88}
$$

在例5.19中所采用的步骤与在连续时间情况下所用的是相同的。具体而言，在将 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 利用部分分式方法展开以后，就能凭直观求得每一项的逆变换。这一方法可用于由线性常系数差分方程所描述的任何线性时不变系统的频率响应，以确定该系统的单位脉冲响应。

这一方法可用于由线性常系数差分方程所描述的任何线性时不变系统的频率响应，以确定该系统的单位脉冲响应。同时，正如下面这个例子将要说明的，若这样的系统输入的傅里叶变换 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 也是 $\mathbf { e } ^ { - \mathrm { j } \omega }$ 的多项式之比，那么$Y ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 也一定是 $\mathbf { e } ^ { - \mathrm { j } \omega }$ 的多项式之比。这时可用同样的办法求得系统对输入 $\pmb { x } [ \pmb { n } ]$ 的响应 $\gamma [ n ]$ o

例5.20 考虑例5.19的线性时不变系统，并设系统输入为

$$
x [ n ] = \left( { \frac { 1 } { 4 } } \right) ^ { n } u [ n ]
$$

利用式(5.80)和例 5.1 或例 5.

80)和例 5.1 或例 5.18，可得

$$
\begin{array} { l } { { \displaystyle Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left[ \frac { 2 } { ( 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) } \right] \left[ \frac { 1 } { 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } } \right] } } \\
 { { = \displaystyle \frac { 2 } { ( 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } } } } \end{array}\tag{5.

89}
$$

如同在附录中给出的，这种情况下的部分分式展开式是

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { B _ { 1 1 } } { 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } } + \frac { B _ { 1 2 } } { ( 1 - \frac { 1 } { 4 } \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } } + \frac { B _ { 2 1 } } { 1 - \frac { 1 } { 2 } \mathrm { e } ^ { - \mathrm { j } \omega } }\tag{5.90}
$$

其中常数 $B _ { \mathfrak { n } } \mathcal { B } _ { \mathfrak { n } 2 }$ 和 $B _ { 2 1 }$ 可用附录中给出的方法求出 $^ \circ$ 这个特定的展开式在附录例A.4 中详细地列出来了，所得到的值是

$$
B _ { 1 1 } = - 4 , \quad B _ { 1 2 } = - 2 ,

4 中详细地列出来了，所得到的值是

$$
B _ { 1 1 } = - 4 , \quad B _ { 1 2 } = - 2 , \quad B _ { 2 1 } = 8
$$

这样

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - { \frac { 4 } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } - { \frac { 2 } { ( 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } } } + { \frac { 8 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } }\tag{5.91}
$$

上式第一项和第三项与在例5.19中所遇到的形式相同， $\hslash$ 第二项与在例5.13中所见过的一样。无论由这些例子，还是根据表5.2，都能将式(5.

13中所见过的一样。无论由这些例子，还是根据表5.2，都能将式(5.91)中的每一项求逆变换， $\hslash$ 得出

$$
y [ n ] = \left\{ - 4 \left( \frac { 1 } { 4 } \right) ^ { n } - 2 ( n + 1 ) \left( \frac { 1 } { 4 } \right) ^ { n } + 8 \left( \frac { 1 } { 2 } \right) ^ { n } \right\} u [ n ]\tag{5.92}
$$

5.9 小结

这一章和第4章并行地研究了离散时间信号的傅里叶变换，并考察了它的许多重要性质。贯穿整章，我们已经看到连续时间和离散时间傅里叶分析之间有很多类似之处，同时也看到了某些重要的差别。例如，在离散时间情况下，傅里叶级数和傅里叶变换之间的关系非常类似于在连续时间情况下两者之间的关系。

尤其是，由离散时间傅里叶级数表示导出非周期信号的离散时间傅里叶变换的过程与在连续时间情况下所对应的过程几乎完全一样。再者，连续时间傅里叶变换的很多性质都能在离散时间情况下找到相对应的性质。但另一方面，与连续时间情况相比，一个非周期信号的离散时间傅里叶变换总是周期的，且周期为 $2 \pi _ { \circ }$ 除了上述这些异同点之外，本章还讨论了连续时间和离散时间信号的傅里叶表示之间的对偶关系。

---

## 第 278 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A ( \omega ) = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant | \omega | \leqslant \frac { \pi } { 8 } } \\
 { 0 , } & { \frac { \pi } { 8 } < | \omega | \leqslant \pi } \end{array} \right. \qquad B ( \omega ) = - \frac { 3 \omega } { 2 } + \pi
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { x } [ \pmb { n } ] = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } \left( \frac { \sin \frac { 3 } { 2 } \omega } { \sin \frac { \omega } { 2 } } \right) + 5 \pi \delta ( \omega ) , \quad - \pi < \omega \leqslant \pi
$$

连续时间和离散时间傅里叶分析之间最重要的类同之处还在于它们在分析和表示信号及在线性时不变系统中的应用。具体而言，卷积性质提供了线性时不变系统频域分析的基础。我们已经看到了这一途径在第3章至第5章滤波问题的讨论，以及在研究由线性常系数微分及差分方程所描述的系统中的某些应用。并且，第6章更详细地研究滤波和时域与频域的关系问题时，将会对此有更进一步的了解。另外，连续时间和离散时间情况下的相乘性质则是第7章研究采样和第8章讨论通信系统问题的基础。

习题

习题的第一部分属于基本题，答案在书末给出。其余三个部分属于基本题、深入题和扩充题。基本题(附答案)

5.1 利用傅里叶变换分析公式(5.

基本题(附答案)

5.1 利用傅里叶变换分析公式(5.9)，计算下列傅里叶变换：(a) $\left( { \frac { 1 } { 2 } } \right) ^ { n - 1 } u [ n - 1 ]$ (b) $\left( { \frac { 1 } { 2 } } \right) ^ { \vert n - 1 \vert }$

概略画出每个傅里叶变换在一个周期内的模，并给以标注。

5.2 利用傅里叶变换分析公式(5.9)，计算下列傅里叶变换：(a) $\delta [ n - 1 ] + \delta [ n + 1 ]$ (b) $\pmb { \delta } [ \pmb { n } + 2 ] - \pmb { \delta } [ \pmb { n } - 2 ]$ 概略画出每个傅里叶变换在一个周期内的模，并给以标注。

5.3 对于 $- \pi \leqslant \omega < \pi ,

5.3 对于 $- \pi \leqslant \omega < \pi ,$ 求下列周期信号的傅里叶变换： (a) $\sin ( \frac { \pi } { 3 } n + \frac { \pi } { 4 } )$ (b) $2 + \cos ( \frac { \pi } { 6 } n + \frac { \pi } { 8 } )$

5.4 利用傅里叶变换的综合公式(5.8)求下列逆变换：(a) $X _ { 1 } ( \mathrm { e } ^ { \mathrm { i } \omega } ) ~ = ~ \sum _ { k = - \infty } ^ { \infty } \bigg \{ 2 \pi \delta ( \omega - 2 \pi k ) ~ + \pi \delta \bigg ( \omega - \frac { \pi } { 2 } ~ - 2 \pi k \bigg ) + \pi \delta \bigg ( \omega + \frac { \pi } { 2 } ~ - 2 \pi k \bigg ) \bigg \}$ (b) $X _ { 2 } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) \ = \ \left\{ { 2 } { \bf j } ,

\qquad 0 \ < \omega \leqslant \pi \right.$

5.5 利用傅里叶变换的综合公式(5.8)，求 $X \left( { \mathrm { e } } ^ { { \mathrm { j } } \omega } \right) = \vert X \left( { \mathrm { e } } ^ { { \mathrm { j } } \omega } \right) \vert { \mathrm { e } } ^ { { \mathrm { j } } \ast X \left( { \mathrm { e } } { \mathrm { j } } \omega \right) }$ 的逆变换，其中$\left| X ( \mathrm { e } ^ { \mathrm { j } \omega } ) \right| = \left\{ \begin{array} { l l } { 1 , } & { 0 \leqslant \left| \omega \right| < \frac { \pi } { 4 } } \\
 { 0 , } & { \frac { \pi } { 4 } \leqslant \left| \omega \right| \leqslant \pi } \end{array} \right. \qquad \ll X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - \frac { 3 \omega } { 2 }$

$$
\pmb { x } [ \pmb { n } ] = 0
$$

5.

6 已知 $x [ n ]$ 有傅里叶变换 $X ( \mathrm { e } ^ { \mathrm { i } \omega } )$ ，用 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 表示下列信号的傅里叶变换。可以利用表5.1的傅里叶变换性质来做。(a) ${ \pmb x } _ { 1 } \left[ { \pmb n } \right] = { \pmb x } \left[ 1 - { \pmb n } \right] + { \pmb x } \left[ - 1 - { \pmb n } \right]$ (b) $x _ { 2 } [ n ] = { \frac { x ^ { \ast } [ - n ] + x [ n ] } { 2 } }$ (c) ${ \pmb x } _ { 3 } \left[ { \pmb n } \right] = \left( { \pmb n } - 1 \right) ^ { 2 } { \pmb x } { \left[ { \pmb n } \right] }$

5.7 对于下面每个傅里叶变换，利用傅里叶变换性质(见表5.

7 对于下面每个傅里叶变换，利用傅里叶变换性质(见表5.1)，确定对应的时域信号是否是(i)实信号、虚信号，或均不是；(ii)偶信号、奇信号，或均不是。解本题时无须求出任何逆变换。(a) $X _ { 1 } \left( { \mathrm { e } } ^ { { \mathrm { i } } \omega } \right) { \mathrm { ~ = ~ } } { \mathrm { e } } ^ { - { \mathrm { j } } \omega } \sum _ { k = 1 } ^ { 1 0 } \left( \sin k \omega \right)$ (b) $X _ { 2 } ( \mathrm { e } ^ { \mathrm { i } \omega } ) \ = \ \mathrm { j } \mathrm { s i n } ( \omega ) \mathrm { c o s } ( \mathsf { S } \omega )$ (c) $X _ { 3 } \left( \mathrm { e } ^ { j \omega } \right) \ = A ( \omega ) \ + \mathrm { e } ^ { \mathrm { j } B ( \omega ) }$ ，其中

$$
A ( \omega ) = \left\{ \begin{array} { l l } { 1 ,

} & { 0 \leqslant | \omega | \leqslant \frac { \pi } { 8 } } \\
 { 0 , } & { \frac { \pi } { 8 } < | \omega | \leqslant \pi } \end{array} \right. \qquad B ( \omega ) = - \frac { 3 \omega } { 2 } + \pi
$$

5.8 借助于表5.1 和表5.2，当 $X ( \mathbf { \vec { e } } ^ { \mathrm { i } \omega } )$ 为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \frac { 1 } { 1 - \mathrm { e } ^ { - \mathrm { j } \omega } } \left( \frac { \sin \frac { 3 } { 2 } \omega } { \sin \frac { \omega } { 2 } } \right) + 5 \pi \delta ( \omega ) , \quad - \pi < \omega \leqslant \pi
$$

求 $\pmb { x } [ n ]$ O

---

## 第 279 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \frac { - 1 2 + 5 \mathrm { e } ^ { - \mathrm { j } \omega } } { 1 2 - 7 \mathrm { e } ^ { - \mathrm { j } \omega } + \mathrm { e } ^ { - \mathrm { j } 2 \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \left( { \frac { \sin { \frac { \pi } { 4 } } n } { \pi n } } \right) ^ { 2 } * \left( { \frac { \sin \omega _ { c } n } { \pi n } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \left( \frac { \sin \omega _ { c } n } { \pi n } \right) ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathsf { e } } ^ { \mathsf { j } 0 } ) = \sum _ { n = - \infty } ^ { \infty } x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( { \mathsf { e } } ^ { { \mathsf { j } } \pi } ) = { \frac { \mathsf { i } } { 2 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \left( { \frac { \sin { \frac { \pi } { 4 } } n } { \pi n } } \right) ^ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = x _ { ( 2 ) } [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A = \sum _ { n = 0 } ^ { \infty } n \left( { \frac { 1 } { 2 } } \right) ^ { n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = 0 } ^ { 3 } { \frac { ( 1 / 2 ) ^ { k } } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } ( \omega - \pi / 2 k ) } } }
$$

5.9 对某一特殊的 $\boldsymbol { x } [ n ]$ ，其傅里叶变换为 $X ( \mathrm { e } ^ { \mathrm { j } \omega } )$ ，已知下面四个条件：

1. $x [ n ] = 0 , n > 0$

2. $\pmb { x } [ n ] > 0$

3. $I m \{ X ( { \bf e } ^ { \mathrm { j } \omega } ) \} = \sin \omega - \sin 2 \omega$

4. $\frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } \mid x ( \mathrm { e } ^ { i \omega } ) \mid ^ { 2 } \mathrm { d } \omega = 3$

求 $\pmb { x } [ \pmb { n } ]$

5.10 利用表5.1 和表5.2，并结合

$$
X ( { \mathsf { e } } ^ { \mathsf { j } 0 } ) = \sum _ { n = - \infty } ^ { \infty } x [ n ]
$$

确定

$$
A = \sum _ { n = 0 } ^ { \infty } n \left( { \frac { 1 } { 2 } } \right) ^ { n }
$$

的数值。

5.

5.11 考虑一个信号 ${ \pmb g } ^ { \left[ n \right] }$ ，其傅里叶变换为 $G ( \mathbf { e } ^ { \mathrm { { j } \omega } } )$ ，假设

$$
g [ n ] = x _ { ( 2 ) } [ n ]
$$

其中信号 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换为 $X ( \mathrm { { e } ^ { j \omega } } )$ 。试确定某一实数α， $0 < \alpha < 2 \pi$ ，并有 $G \big ( \mathrm { e } ^ { \mathrm { i } \omega } \big ) = G \big ( \mathrm { e } ^ { \mathrm { j } ( \omega - \alpha ) } \big )$ 0

5.

12 设

$$
y [ n ] = \left( { \frac { \sin { \frac { \pi } { 4 } } n } { \pi n } } \right) ^ { 2 } * \left( { \frac { \sin \omega _ { c } n } { \pi n } } \right)
$$

其中\*表示卷积，且 $\mid \omega _ { c } \mid \leqslant \pi _ { \circ }$ 试对 $\omega _ { c }$ 确定一个较严格的限制，以保证

$$
y [ n ] = \left( { \frac { \sin { \frac { \pi } { 4 } } n } { \pi n } } \right) ^ { 2 }
$$

5.

13 一个单位脉冲响应为 $h _ { 1 } \left[ n \right] = { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { n } u { \left[ { n  } }\right]$ 的线性时不变系统与另一单位脉冲响应为 $\displaystyle h _ { 2 } \left[ n \right]$ 的因果线性时不变系统并联，并联后的频率响应为

$$
H ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \frac { - 1 2 + 5 \mathrm { e } ^ { - \mathrm { j } \omega } } { 1 2 - 7 \mathrm { e } ^ { - \mathrm { j } \omega } + \mathrm { e } ^ { - \mathrm { j } 2 \omega } }
$$

求 $\pmb { h } _ { 2 } \left[ n \right]$

5.14 假设一个单位脉冲响应为 $\pmb { h } [ \pmb { n } ]$ ，频率响应为 $H ( \mathrm { { e } ^ { \dot { \mu } \upsilon } } )$ 的线性时不变系统S，具有下列条件：

1.

$( \frac { 1 } { 4 } ) ^ { n } u [ n ] {  } g [ n ]$ ，其中 $\scriptstyle { g [ n ] = 0 , n \geq 2 }$ 且 $\pmb { n } < \mathbf { 0 }$

2. $H ( \mathbf { e } ^ { \mathrm { { j } } \pi / 2 } ) = 1$

3.

$H ( \mathrm { \mathbf { e } } ^ { \mathrm { i } \omega } ) = H ( \mathrm { \mathbf { e } } ^ { \mathrm { i } ( \omega - \pi ) } )$

求 $\displaystyle h [ n ]$

5.15 设 $Y ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 的逆变换是

$$
y [ n ] = \left( \frac { \sin \omega _ { c } n } { \pi n } \right) ^ { 2 }
$$

其中 $0 < \omega _ { c } < \pi _ { \circ }$ 试确定 $\pmb { \omega } _ { c }$ 的值，以保证

$$
Y ( { \mathsf { e } } ^ { { \mathsf { j } } \pi } ) = { \frac { \mathsf { i } } { 2 } }
$$

5.16 有一个信号的傅里叶变换是

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \sum _ { k = 0 } ^ { 3 } { \frac { ( 1 / 2 ) ^ { k } } { 1 - { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } ( \omega - \pi / 2 k ) } } }
$$

---

## 第 280 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = g [ n ] q [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left( \frac { 4 } { 5 } \right) ^ { n } u [ n ] \longrightarrow n \left( \frac { 4 } { 5 } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathbf { a } ) \mathbf { \nabla } x [ n ] = u [ n - 2 ] - u [ n - 6 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \frac { 1 } { 5 - 4 \cos ( 2 \pi t ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
~ ( { \bf b } ) ~ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) ~ = 1 + 3 \mathrm { e } ^ { - \mathrm { i } \omega } + 2 \mathrm { e } ^ { - \mathrm { i } 2 \omega } - 4 \mathrm { e } ^ { - \mathrm { i } 3 \omega } + \mathrm { e } ^ { - \mathrm { i } 1 0 \omega }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathbf { h } ) ~ x [ n ] = \sin \biggl ( \frac { 5 \pi } { 3 } n \biggr ) + \cos \biggl ( \frac { 7 \pi } { 3 } n \biggr )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a ^ { | n | } \overset { \mathcal { I } } { \longleftrightarrow } \frac { 1 - a ^ { 2 } } { 1 - 2 a \cos { \omega } + a ^ { 2 } } , | a | < 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 1 } { 6 } } y [ n - 1 ] - { \frac { 1 } { 6 } } y [ n - 2 ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathbf { c } ) \ x [ \ n ] = { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { | n | } u { \big [ } - n - 2 { \big ] }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { ( ~ e ) } } \ x { \bigl [ } n { \bigr ] } = \left( { \frac { 1 } { 2 } } \right) ^ { | n | } \cos \left( { \frac { \pi } { 8 } } { \bigl ( } n - 1 { \bigr ) } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x { \bigl [ } n { \bigr ] } = \sin { \biggl ( } { \frac { \pi } { 2 } } n { \biggr ) } + \cos { \bigl ( } n { \bigr ) }
$$

可以证明

$$
x [ n ] = g [ n ] q [ n ]
$$

其中 $\pmb { \theta } ^ { \left[ n \right] }$ 具有 ${ \pmb { \alpha } } ^ { n } { \pmb u } [ { \pmb n } ]$ 形式， $\pmb q [ \pmb n ]$ 是周期为N的周期信号。

(a)求α的值。

(b)求N的值。

(c $\mathbf { \partial } ) \pmb { x } [ \pmb { n } ]$ 是实序列吗？

5.17 信号 $\pmb { x } [ \pmb { n } ] = ( \pmb { \mathrm { \Sigma } } - 1 ) ^ { \pmb { n } }$ 有一基波周期为2，傅里叶级数系数为 $\pmb { a } _ { k }$ ，利用对偶性求基波周期为2的信号$\smash { \pmb { g } [ \pmb { n } ] = \pmb { a } _ { n } }$ 的傅里叶级数系数 $\boldsymbol { b } _ { k }$

5.

18 已知

$$
a ^ { | n | } \overset { \mathcal { I } } { \longleftrightarrow } \frac { 1 - a ^ { 2 } } { 1 - 2 a \cos { \omega } + a ^ { 2 } } , | a | < 1
$$

利用对偶性求下面周期 $\pmb { T } = 1$ 的连续时间信号的傅里叶级数系数：

$$
x ( t ) = { \frac { 1 } { 5 - 4 \cos ( 2 \pi t ) } }
$$

5.19 考虑一个因果稳定线性时不变系统S，其输入 ${ \pmb x } [ { \pmb n } ]$ 和输出 $\boldsymbol { y } [ \pmb { n } ]$ 通过如下二阶差分方程所关联：

$$
y [ n ] - { \frac { 1 } { 6 } } y [ n - 1 ] - { \frac { 1 } { 6 } } y [ n - 2 ] = x [ n ]
$$

(a) 求该系统 S 的频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { i } \omega } )$ )。

(b)求系统 S的单位脉冲响应 $\pmb { h } [ \pmb { n } ]$ o

5.20 有一因果稳定线性时不变系统S，具有如下性质：

$$
\left( \frac { 4 } { 5 } \right) ^ { n } u [ n ] \longrightarrow n \left( \frac { 4 } { 5 } \right) ^ { n } u [ n ]
$$

(a) 求该系统的频率响应 $H ( { \mathfrak { e } } ^ { \mathrm { i } \omega } )$ 0

(b)求该系统的差分方程。

基本题

5.21 计算下列信号的傅里叶变换：

$$
( \mathbf { a } ) \mathbf { \nabla } x [ n ] = u [ n - 2 ] - u [ n - 6 ]
$$

(b) $x [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { - n } u [ - n - 1 ]$

$$
( \mathbf { c } ) \ x [ \ n ] = { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { | n | } u { \big [ } - n - 2 { \big

x [ \ n ] = { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { | n | } u { \big [ } - n - 2 { \big ] }
$$

(d) $\pmb { x } \big [ \pmb { n } \big ] = 2 ^ { n } \mathrm { s i n } \bigg ( \frac { \pi } { 4 } \pmb { n } \bigg ) \pmb { u } \big [ - \pmb { n } \big ]$

$$
{ \mathrm { ( ~ e ) } } \ x { \bigl [ } n { \bigr ] } = \left( { \frac { 1 } { 2 } } \right) ^ { | n | } \cos \left( { \frac { \pi } { 8 } } { \bigl ( } n - 1 { \bigr ) } \right)
$$

(f) $\begin{array} { r } { x [ n ] = \biggl \{ \underset { 0 , } { \overset { n } { \scriptscriptstyle } } \biggr \} } \end{array}$ -3≤n≤3其他

$$
x { \bigl [ } n { \bigr ] } = \sin { \biggl ( } { \frac { \pi } { 2 } } n { \biggr ) } + \cos { \bigl ( } n

\bigl [ } n { \bigr ] } = \sin { \biggl ( } { \frac { \pi } { 2 } } n { \biggr ) } + \cos { \bigl ( } n { \bigr ) }
$$

$$
( \mathbf { h } ) ~ x [ n ] = \sin \biggl ( \frac { 5 \pi } { 3 } n \biggr ) + \cos \biggl ( \frac { 7 \pi } { 3 } n \biggr )
$$

(i) ${ \pmb x } [ n ] = { \pmb x } [ n - 6 ]$ 和 ${ \pmb x } [ { \pmb n } ] = { \pmb u } [ { \pmb n } ] - { \pmb u } [ { \pmb n } - { \pmb 5 } ]$ $0 \leqslant n \leqslant 5$

(j) $\pmb { x } \big [ \pmb { n } \big ] = \big ( \pmb { n } - 1 \big ) \bigg ( \frac { 1 } { 3 } \bigg ) ^ { | \pmb { n } | }$ (k) $x [ n ] = { \bigg ( } { \frac { \sin ( \pi n / 5 ) } { \pi n } } { \bigg ) } \mathrm { c o s } { \bigg ( } {

n ] = { \bigg ( } { \frac { \sin ( \pi n / 5 ) } { \pi n } } { \bigg ) } \mathrm { c o s } { \bigg ( } { \frac { 7 \pi } { 2 } } n { \bigg ) }$

5.22下列是各离散时间信号的傅里叶变换，求相应于每一变换的信号。

(a) $X ( \mathbf { e } ^ { \mathrm { i } \omega } ) = \left\{ \begin{array} { l l } { 1 , } & { \displaystyle { \frac { \pi } { 4 } } \leqslant \mathsf { l } \omega | \leqslant \frac { 3 \pi } { 4 } } \\
 { 0 , } & { \displaystyle { \frac { 3 \pi } { 4 } } \leqslant \mathsf { l } \omega | \leqslant \pi , \displaystyle 0 \leqslant \mathsf { l } \omega | < \frac { \pi } { 4 } } \end{array} \right.

\displaystyle 0 \leqslant \mathsf { l } \omega | < \frac { \pi } { 4 } } \end{array} \right.$

$$
~ ( { \bf b } ) ~ X ( \mathrm { e } ^ { \mathrm { i } \omega } ) ~ = 1 + 3 \mathrm { e } ^ { - \mathrm { i } \omega } + 2 \mathrm { e } ^ { - \mathrm { i } 2 \omega } - 4 \mathrm { e } ^ { - \mathrm { i } 3 \omega } + \mathrm { e } ^ { - \mathrm { i } 1 0 \omega }
$$

(c) $X ( \mathrm { e } ^ { j \omega } ) = \mathrm { e } ^ { - j \omega / 2 } ,

\qquad - \pi \leqslant \omega \leqslant \pi$

(d) $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = \cos ^ { 2 } \omega + \sin ^ { 2 } 3 \omega$

(e) $X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) = \sum _ { k = - \infty } ^ { \infty } ( { \mathrm { \bf ~ - ~ } } 1 ) ^ { k } \delta \Big ( \omega - \frac { \pi } { 2 } k \Big )$

(f) $X ( { \mathrm { ~ e } } ^ { \mathrm { { j } } \omega } ) = { \frac { { \mathrm { ~ e } } ^ { - { \mathrm { { j } } } \omega } - { \frac { 1 } { 5 } } } { 1 - { \frac { 1 } { 5 } } { \mathrm { { e } } } ^ { - { \mathrm { { j } } } \omega } } }$

---

## 第 281 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.23
Context: (e)求并画出傅里叶变换为 ${ \mathcal { R } } e \{ { \boldsymbol { x } } ( \omega )$ 的信号。   
(f)求 (i) $\int _ { - \pi } ^ { \pi } \mid X ( e ^ { j \omega } ) \mid ^ { 2 } \mathrm { d } \omega$ (ii) $\int _ { - \pi } ^ { \pi } \left| \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } \right| ^ { 2 } \mathrm { d } \omega$ 5.24 试判定下列各信号，其傅里叶变换有哪一个(如果有)满足下面每一个条件：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = [ B ( \omega ) + A ( \omega ) \mathrm { e } ^ { \mathrm { j } \omega } ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = A ( \omega ) + \mathrm { j } B ( \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\alpha = { \frac { \displaystyle \sum _ { n = - \infty } ^ { \infty } n x _ { 1 } [ n ] } { \displaystyle \sum _ { n = - \infty } ^ { \infty } x _ { 1 } [ n ] } }
$$

(g) $X ( { \mathrm { \bf ~ e } } ^ { \mathrm { i } \omega } ) = { \frac { 1 - { \frac { 1 } { 3 } } { \mathrm { e } } ^ { - \mathrm { i } \omega } } { 1 - { \frac { 1 } { 4 } } { \mathrm { e } } ^ { - \mathrm { i } \omega } - { \frac { 1 } { 8 } } { \mathrm { e } } ^ { - 2 \mathrm { i } \omega } } }$ (h) $X ( { \mathrm { e } } ^ { { \mathrm { i } } \omega } ) = { \frac { 1 - { \bigg ( } { \frac { 1 } { 3 } } { \bigg ) } ^ { 6 } { \mathrm { e } } ^ { - { \mathrm { j } } 6 \omega } } { 1 - { \frac { 1 } { 3 } } { \mathrm { e } } ^ { - { \mathrm { j } } \omega } } }$

5.23 设 $X ( \mathrm { { e } ^ { j \omega } ) }$ 是图 P5.

23 设 $X ( \mathrm { { e } ^ { j \omega } ) }$ 是图 P5.23 所示的 $\pmb { x } [ \pmb { n } ]$ 信号的傅里叶变换，不经求出 $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 完成下列计算：(a)求 $X ( { \bf e } ^ { { \bf { \tilde { \mu } } } _ { 0 } } )$ (b)求 $\mathfrak { X } X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ (c)求 $\int _ { - \pi } ^ { \pi } \boldsymbol { X } ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { d } \omega$ (d)求 $X ( \mathbf { e } ^ { \mathsf { i } \pi } )$

(e)求并画出傅里叶变换为 ${ \mathcal { R } } e \{ { \boldsymbol { x } } ( \omega )$ 的信号。

(f)求 (i) $\int _ { - \pi } ^ { \pi } \mid X ( e ^ { j \omega } ) \mid ^ { 2 } \mathrm { d } \omega$ (ii) $\int _ { - \pi } ^ { \pi } \left| \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } \right| ^ { 2 } \mathrm { d } \omega$

图 P5.23

5.24 试判定下列各信号，其傅里叶变换有哪一个(如果有)满足下面每一个条件：

1. ${ \mathcal { R } } e \left\{ X ( { \mathrm { e } } ^ { { \dot { \mu } } \omega } ) \right\} = 0$

2. $I m \{ X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) \} = 0$

3. 存在一个实数 α，使得 $\mathbf { e } ^ { \mathrm { j } \omega \omega } X ( \mathbf { \sigma e } ^ { \mathrm { j } \omega } )$ 为实的。

4.

$\int _ { - \pi } ^ { \pi } X \big ( \mathrm { e } ^ { j \omega } \big ) \mathrm { d } \omega = 0$

5. $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 是周期的。

6. $X ( { \bf e } ^ { \bf j 0 } ) = \bf 0$   
(a) $\pmb { x } [ \pmb { n } ]$ 如图P5.24(a)所示。 (b) $\pmb { x } [ \pmb { n } ]$ 如图P5.24(b)所示。 (c) $x [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } u [ n ]$ (d) $\pmb { x } \big [ \pmb { n } \big ] = \bigg ( \frac { 1 } { 2 } \bigg ) ^ { | n | } .

$   
(e) $\pmb { x } \big [ \pmb { n } \big ] = \pmb { \delta } \big [ \pmb { n } - 1 \big ] + \pmb { \delta } \big [ \pmb { n } + 2 \big ]$ (f) ${ \pmb x } \left[ { \pmb n } \right] = \delta \left[ { \pmb n } - 1 \right] + \delta \left[ { \pmb n } + 3 \right]$ (g) $\pmb { x } [ n ] \pmb { \operatorname { \hphantom { - } } } \mathbf { \hat { \eta } } [ \mathbf { \eta } ] \mathbf { E } \mathbf { \tilde { \eta } } [ \mathbf { \hat { P 5 . } } 2 \mathbf { 4 } ( \mathbf { \mu } \mathbf { c } )$ 所示。 (h) $\pmb { x } [ \pmb { n } ]$ 如图P5.24(d)所示。 (i) $\pmb { x } \big [ \pmb { n } \big ] = \pmb { \delta } \big [ \pmb { n } - 1 \big ] - \pmb { \delta } \big [ \pmb { n } + 1 \big ]$

5.

25 考虑图P5.25的信号，设该信号的傅里叶变换用笛卡儿坐标写出为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = A ( \omega ) + \mathrm { j } B ( \omega )
$$

试画出对应于变换为

$$
Y ( \mathrm { e } ^ { \mathrm { i } \omega } ) = [ B ( \omega ) + A ( \omega ) \mathrm { e } ^ { \mathrm { j } \omega } ]
$$

的时间信号。

5.26 设 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 的傅里叶变换 $X _ { 1 } ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 如图 P5.26(a)所示。

(a) 考虑信号 $\pmb { x } _ { 2 } [ n ]$ ，其傅里叶变换 $X _ { 2 } \left( \mathbf { e } ^ { \mathrm { j } \omega } \right)$ 如图P5.

26(b)所示，试用 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 来表示 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 提示：首先用 $X _ { 1 } ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 来表示 $X _ { 2 } \left( \mathbf { e } ^ { \mathbf { j } \omega } \right)$ ，然后利用傅里叶变换性质。

(b) ${ \pmb x } _ { 3 } \left[ { \pmb n } \right]$ 的傅里叶变换 $X _ { 3 } \left( \mathrm { e } ^ { \mathrm { j } \omega } \right)$ 如图 P5.26(c)所示，对 ${ \pmb x } _ { 3 } \left[ { \pmb n } \right]$ 重做(a)。

(c) 设

$$
\alpha = { \frac { \displaystyle \sum _ { n = - \infty } ^ { \infty } n x _ { 1 } [ n ] } { \displaystyle \sum _ { n = - \infty } ^ { \infty } x _ { 1 } [ n ] } }
$$

---

## 第 282 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \frac { \sin ( \pi n / 6 ) } { \pi n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.25
Context: 5.27 (a) 设 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换为 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ ，如图P5.27所示。对于下列每 $- p [ n ]$ ，概略画出$w [ n ] = x [ n ] p [ n ]$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 概略画出 $X _ { 4 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.24
Context: _87a2112ebdc6d3b5b938cc86427e7fc09760ea1c51355761f8ee65482896a4f0.jpg) 图 P5.24 图 P5.25 5.27 (a) 设 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换为 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ ，如图P5.27所示。对于下列每 $- p [ n ]$ ，概略画出$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: \right] * h \left[ n \right]$ ，其中 $$ h [ n ] = { \frac { \sin ( \pi n / 6 ) } { \pi n } } $$ 概略画出 $X _ { 4 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 0 图 P5.24 ![](images/part02_5fa7e8d142fb0db57132ac596beccea73e42ea2cfd

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: } $$ 概略画出 $X _ { 4 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 0 图 P5.24 图 P5.25 5.27 (a) 设 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换为 $X

[图像描述] part02_87a2112ebdc6d3b5b938cc86427e7fc09760ea1c51355761f8ee65482896a4f0.jpg

离散序列s[n]，n=0至4高度递减竖杆，标1/4、1/2、2等。

[图像描述] part02_c9e87be707a3348290e73bdf7d04e4d8d0b1e1cce767887b9061e043c31bb1ba.jpg

离散序列d[n]，正负交替竖杆成组，横轴n。

[图像描述] part02_e22a8fbdbddefc7e4053553cc9b3570b052adb05e6658298c29d97b12e59d452.jpg

序列x[n]，n=0处高2正值杆、n=1次高、n=-1、-2处负值杆。

这个α量是信号 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 的重心，通常称为 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 的延迟时间(delay time)。求α(做该题无须首先明确地求出 ${ \pmb x } _ { 1 } \{ { \pmb n } \} )$ 0

(d) 考虑信号 $x _ { 4 } \left[ n \right] = x _ { 1 } \left[ n \right] * h \left[ n \right]$ ，其中

$$
h [ n ] = { \frac { \sin ( \pi n / 6 ) } { \pi n } }
$$

概略画出 $X _ { 4 } ( \mathbf { e } ^ { \mathbf { j } \omega } )$ 0

图 P5.24

图 P5.25

5.27 (a) 设 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换为 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ ，如图P5.27所示。对于下列每 $- p [ n ]$ ，概略画出$w [ n ] = x [ n ] p [ n ]$

的傅里叶变换。

---

## 第 283 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 的线性时不变系统中，求对应于(a)中所选 $p [ n ]$ 的输出 $\gamma [ n ]$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.26 图 P5.27
Context: 5.28 已知信号 ${ \pmb x } [ { \pmb n } ]$ 和 $\pmb { g } [ \pmb { n } ]$ 分别有傅里叶变换 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 和 $G ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 。另外， $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 和 $G ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 之间的关系如下：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: bol { w } [ \boldsymbol { n } ]$ 作为输入加到一个单位脉冲响应为 $$ h [ n ] = { \frac { \sin ( \pi n / 2 ) } { \pi n } } $$ 的线性时不变系统中，求对应于(a)中所选 $p [ n ]$ 的输出 $\gamma [ n ]$ (a) (b) (c) 图 P5.26 ![](images/part02_3ec4416cb45eb6d758c33fe9

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { 2 \pi } \int _ { - \pi } ^ { + \pi } X ( \mathrm { e } ^ { \mathrm { i } \theta } ) G ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta = 1 + \mathrm { e } ^ { - \mathrm { j } \omega }\tag{P5.28-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 923d1fd4c316e7aa2bb0eee795dd0aa186e3d2b1600595cb88108.jpg) (a) (b) (c) 图 P5.26 图 P5.27 5.28 已知信号 ${ \pmb x } [ { \pmb n } ]$ 和 $\pmb { g } [ \pmb { n } ]$ 分别有傅里叶变换 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a) (b)
Context: \pi n } } $$ 的线性时不变系统中，求对应于(a)中所选 $p [ n ]$ 的输出 $\gamma [ n ]$ (a) (b) (c) 图 P5.26 图 P5.27 5.28 已知信号 ${ \pmb x } [ { \pmb n } ]$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

[图像描述] part02_0edfcf3ebcb923d1fd4c316e7aa2bb0eee795dd0aa186e3d2b1600595cb88108.jpg

实部频谱Re{X(e^jω)}，在-π/3至π/3间呈梯形平台高度1、其余为零。

[图像描述] part02_41d68125a7db796333271b46116e88e857412313f1237379346122cc2b103ebf.jpg

虚部频谱Im{X(e^jω)}，-π/3至0为+1平台、0至π/3为-1平台。

(i) $p [ { \pmb n } ] = \cos \pi n$ (ii) $p [ n ] = \cos ( \pi n / 2 )$ (iii) $p [ n ] = \sin \bigl ( \pi n / 2 \bigr )$

(iv) $p [ n ] \ = \ \sum _ { k = - \infty } ^ { \infty } \delta [ n - 2 k ]$ (v) $p [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta { \left[ n - 4 k \right] }$

(b)假设(a)中的信号 $\boldsymbol { w } [ \boldsymbol { n } ]$ 作为输入加到一个单位脉冲响应为

$$
h [ n ] = { \frac { \sin ( \pi n / 2 ) } { \pi n } }
$$

的线性时不变系统中，求对应于(a)中所选 $p [ n ]$ 的输出 $\gamma [ n ]$





(a)
(b)

(c)

图 P5.26
图 P5.27

5.

(a)
(b)

(c)

图 P5.26
图 P5.27

5.28 已知信号 ${ \pmb x } [ { \pmb n } ]$ 和 $\pmb { g } [ \pmb { n } ]$ 分别有傅里叶变换 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 和 $G ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 。另外， $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 和 $G ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 之间的关系如下：

$$
\frac { 1 } { 2 \pi } \int _ { - \pi } ^ { + \pi } X ( \mathrm { e } ^ { \mathrm { i } \theta } ) G ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta = 1 + \mathrm { e } ^ { - \mathrm { j } \omega }\tag{P5.

28-1}
$$

(a) 若 $x [ n ] = ( { \mathbf { \Gamma } } - 1 ) ^ { n }$ ，求 $\varrho [ n ]$ ，使其傅里叶变换 $G ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 满足式(P5.28-1)。对于 $\mathbf { \delta } _ { g \left[ n \right] }$ 还存在其他可能的解吗？

(b) 若 $x [ n ] = { \bigg ( } { \frac { 1 } { 2 } } { \bigg ) } ^ { n } u [ n ]$ ，重做(a)。

5.

5.29（a)考虑一个离散时间线性时不变系统，其单位脉冲响应为

$$
h [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ]
$$

利用傅里叶变换求在下列各输入信号下的响应：

(i) $x [ n ] = { \bigg ( } { \frac { 3 } { 4 } } { \bigg ) } ^ { n } u [ n ]$ (ii) $\pmb { x } \big [ \pmb { n } \big ] = \big ( \pmb { n } + 1 \big ) \bigg ( \frac { 1 } { 4 } \bigg ) ^ { n } \pmb { u } \big [ \pmb { n } \big ]$ (iii) $x [ n ] = ( - 1 ) ^ { n }$

---

## 第 284 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \frac { W } { \pi } } { \mathrm { s i n c } } \left( { \frac { W t } { \pi } } \right) = { \frac { \sin W t } { \pi t } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 3 \mathrm { e } ^ { \mathrm { j } \omega } + 1 - \mathrm { e } ^ { - \mathrm { j } \omega } + 2 \mathrm { e } ^ { - \mathrm { j } 3 \omega } } } \\
 { { \nonumber } } \\
 { { H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - \mathrm { e } ^ { \mathrm { j } \omega } + 2 \mathrm { e } ^ { - 2 \mathrm { j } \omega } + \mathrm { e } ^ { \mathrm { j } 4 \omega } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \frac { \sin ( \pi n / 3 ) } { \pi n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sin \left( { \frac { \pi n } { 8 } } \right) - 2 \cos \left( { \frac { \pi n } { 4 } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.30
Context: (iii) $x [ n ] = ( { \mathbf { \Gamma } } - 1 ) ^ { n }$ 乘以图 P5.30 所示的方波。(iv) ${ \pmb x } \left[ { \pmb n } \right] = \delta \left[ { \pmb n } + 1 \right] + \delta \left[ { \pmb n } - 1 \right]$ 5.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \frac { W } { \pi } } \mathrm { s i n c } \left( { \frac { W n } { \pi } } \right) = { \frac { \mathrm { s i n } W n } { \pi n } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left[ \left( { \frac { 1 } { 2 } } \right) ^ { n } \cos \left( { \frac { \pi n } { 2 } } \right) \right] u [ n ]
$$

31 有一个单位脉冲响应为 $\pmb { h } [ \pmb { n } ]$ ，频率响应为 $H ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的线性时不变系统S，当 $- \pi \leqslant \omega _ { 0 } \leqslant \pi$ 时具有如下特性：$\cos \omega _ { 0 } n \longrightarrow \omega _ { 0 } \cos \omega _ { 0 } n$

(b) 假设

$$
h [ n ] = \left[ \left( { \frac { 1 } { 2 } } \right) ^ { n } \cos \left( { \frac { \pi n } { 2 } } \right) \right] u [ n ]
$$

利用傅里叶变换求在下列各输入信号下的响应：

(i) ${ \pmb x } [ n ] = \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n } { \pmb u } [ n ]$ (ii) ${ \pmb x } [ n ] = \cos ( \pi { \pmb n } / 2 )$

(c) 设 $\pmb { x } [ \pmb { n } ]$ 和 $\pmb { h } [ \pmb { n } ]$ 的傅里叶变换为

$$
\begin{array} { l } { { X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 3 \mathrm { e } ^ { \mathrm { j } \omega } + 1 - \mathrm { e } ^ { - \mathrm { j } \omega } + 2 \mathrm { e } ^ { - \mathrm { j } 3 \omega } } } \\
 { { \nonumber } } \\
 { { H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - \mathrm { e } ^

- \mathrm { j } 3 \omega } } } \\
 { { \nonumber } } \\
 { { H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = - \mathrm { e } ^ { \mathrm { j } \omega } + 2 \mathrm { e } ^ { - 2 \mathrm { j } \omega } + \mathrm { e } ^ { \mathrm { j } 4 \omega } } } \end{array}
$$

求 $y [ n ] = x [ n ] * h [ n ] ,$

5.30 第4章曾指出过，单位冲激响应为

$$
h ( t ) = { \frac { W } { \pi } } { \mathrm { s i n c } } \left( { \frac { W t } { \pi } } \right) = { \frac { \sin W t } { \pi t } }
$$

的连续时间线性时不变系统在线性时不变系统分析中起着很重要的作用。

同样正确的是，单位脉冲响应为

$$
h [ n ] = { \frac { W } { \pi } } \mathrm { s i n c } \left( { \frac { W n } { \pi } } \right) = { \frac { \mathrm { s i n } W n } { \pi n } }
$$

的离散时间线性时不变系统在线性时不变系统分析中也起着重要的作用。

(a)求并画出单位脉冲响应为 $\mathbb { h } [ n ]$ 的系统的频率响应。

(b) 考虑信号

$$
x [ n ] = \sin \left( { \frac { \pi n } { 8 } } \right) - 2 \cos \left( { \frac { \pi n } { 4 } } \right)
$$

假定该信号是具有下列单位脉冲响应的线性时不变系统的输入，求每种情况的输出。

(i) $h [ n ] = { \frac { \sin ( \pi n / 6 ) } { \pi n } }$ (ii) $h [ n ] = { \frac { \sin ( \pi n / 6 ) } { \pi n } } + { \frac { \sin ( \pi n / 2 ) } { \pi n } }$ (iii) $h [ n ] = { \frac { \sin ( \pi n / 6 ) \sin ( \pi n / 3 ) } { \pi ^ { 2 } n ^ { 2 } } }$ (iv) $h [ n ] = { \frac { \sin ( \pi n / 6 ) \sin ( \pi n / 3 ) } { \pi n } }$

(c)考虑单位脉冲响应为

$$
h [ n ] = { \frac { \sin ( \pi n / 3 ) } { \pi n } }
$$

的线性时不变系统，求对下列各输入信号下的输出：

(i) $\pmb { x } [ \pmb { n } ]$ 为图P5.30所示的方波。

30所示的方波。 (ii) ${ \pmb x } \big [ { \pmb n } \big ] = \sum _ { k = - \infty } ^ { \infty } \delta \big [ { \pmb n } - { \pmb 8 } k \big ]$

(iii) $x [ n ] = ( { \mathbf { \Gamma } } - 1 ) ^ { n }$ 乘以图 P5.30 所示的方波。(iv) ${ \pmb x } \left[ { \pmb n } \right] = \delta \left[ { \pmb n } + 1 \right] + \delta \left[ { \pmb n } - 1 \right]$

图 P5.30

5.

30

5.31 有一个单位脉冲响应为 $\pmb { h } [ \pmb { n } ]$ ，频率响应为 $H ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 的线性时不变系统S，当 $- \pi \leqslant \omega _ { 0 } \leqslant \pi$ 时具有如下特性：$\cos \omega _ { 0 } n \longrightarrow \omega _ { 0 } \cos \omega _ { 0 } n$

(a) 求 $H ( \mathrm { { e } } ^ { \mathrm { { \dot { \mu } \nu } } } )$ O (b) 求 $\pmb { h } [ \pmb { n } ]$

5.

32设 $\boldsymbol { h } _ { 1 } \left[ n \right]$ 和 $\pmb { h } _ { 2 } \left[ \pmb { n } \right]$ 是因果线性时不变系统的单位脉冲响应，相应的频率响应是 $H _ { 1 } \left( \mathrm { { e } } ^ { \mathrm { { j } } \omega } \right)$ 和 $H _ { 2 } ( \mathbf { e } ^ { \mathrm { j } \omega } )$ ，在这些条件下，下面的式子一般来说是对还是不对？陈述理由。

---

## 第 285 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - a y [ n - 1 ] = b x [ n ] + x [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) | = 1 , \mathbb { X } { \notin } { \widehat { \pmb { \mathrm { e } } } } ^ { { \mathrm { j } } \omega } 
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 2 - \mathrm { e } ^ { - \mathrm { j } \omega } } { 1 + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } \quad { \overrightarrow { \mathrm { 1 / } } } \quad H _ { 2 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 1 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } + { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } 2 \omega } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathrm { ~ e } } ^ { \mathrm { { j } } \omega } ) = { \frac { 1 - { \cfrac { 1 } { 4 } } { \mathrm { e } } ^ { - \mathrm { { j } } \omega } } { 1 + { \cfrac { 1 } { 2 } } { \mathrm { e } } ^ { - \mathrm { { j } } \omega } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left[ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 1 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega \right] \left[ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 2 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega \right] = { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 1 } ( \mathrm { e } ^ { j \omega } ) H _ { 2 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega
$$

$$
\left[ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 1 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega \right] \left[ { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 2 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega \right] = { \frac { 1 } { 2 \pi } } \int _ { - \pi } ^ { \pi } H _ { 1 } ( \mathrm { e } ^ { j \omega } ) H _ { 2 } ( \mathrm { e } ^ { j \omega } ) \mathrm { d } \omega
$$

5.33 考虑一个因果线性时不变系统，其差分方程为

$$
y [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]
$$

(a)求该系统的频率响应 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$

(b)在下列输入时求系统响应：

(i) ${ \pmb x } [ n ] = \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n } {

)$

(b)在下列输入时求系统响应：

(i) ${ \pmb x } [ n ] = \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n } { \pmb u } [ n ]$ (ii) ${ \pmb x } \big [ { \pmb n } \big ] = \bigg ( - \frac { 1 } { 2 } \bigg ) ^ { n } { \pmb u } \big [ { \pmb n } \big ]$ (iii) ${ \pmb x } \big [ { \pmb n } \big ] = { \pmb \delta } \big [ { \pmb n } \big ] + \frac { 1 } { 2 } { \pmb \delta } \big [ { \pmb n } - 1 \big ]$ (iv) ${ \pmb x } \big [ { \pmb n } \big ] = \delta \big [ { \pmb n } \big ] - \frac { 1 } { 2 } \delta \big [ { \pmb n } - { \bf 1 } \big ]$

(c)在输入具有下列傅里叶变换时，求系统响应：

$$
X ( { \mathrm { ~ e } } ^ { \mathrm { { j } } \omega } ) = { \frac { 1 - { \cfrac { 1 } { 4 } } { \mathrm

( { \mathrm { ~ e } } ^ { \mathrm { { j } } \omega } ) = { \frac { 1 - { \cfrac { 1 } { 4 } } { \mathrm { e } } ^ { - \mathrm { { j } } \omega } } { 1 + { \cfrac { 1 } { 2 } } { \mathrm { e } } ^ { - \mathrm { { j } } \omega } } }
$$

(ii) $X ( { \mathrm { ~ e } } ^ { \mathrm { { j } } \omega } ) = { \frac { 1 + { \cfrac { 1 } { 2 } } { \mathrm { e } } ^ { - \mathrm { { j } } \omega } } { 1 - { \cfrac { 1 } { 4 } } { \mathrm { e } } ^ { - { \mathrm { { j } } } \omega } } }$

(iii) $X ( { \mathrm { \bf ~ e } } ^ { \mathrm { j } \omega } ) = { \frac { 1 } { \left( 1 - { \frac { 1 } { 4 } } { \mathrm { e } } ^ { - \mathrm { j } \omega } \right) \left( 1 + { \frac { 1 } { 2 } } { \mathrm { e } } ^ { - \mathrm { j } \omega } \right) } }$ (iv) $X ( \mathrm

\left( 1 + { \frac { 1 } { 2 } } { \mathrm { e } } ^ { - \mathrm { j } \omega } \right) } }$ (iv) $X ( \mathrm { ~ e } ^ { \mathrm { i } \omega } ) = 1 + 2 \mathrm { e } ^ { - 3 \mathrm { j } \omega }$

5.

(iv) $X ( \mathrm { ~ e } ^ { \mathrm { i } \omega } ) = 1 + 2 \mathrm { e } ^ { - 3 \mathrm { j } \omega }$

5.34 考虑一个由两个线性时不变系统级联组成的系统，这两个系统的频率响应为

$$
H _ { 1 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 2 - \mathrm { e } ^ { - \mathrm { j } \omega } } { 1 + { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } } } \quad { \overrightarrow { \mathrm { 1 / } } } \quad H _ { 2 } ( \mathrm { e } ^ { \mathrm { j } \omega } ) = { \frac { 1 } { 1 - { \frac { 1 } { 2 } } \mathrm { e } ^ { - \mathrm { j } \omega } + { \frac { 1 } { 4 } } \mathrm { e } ^ { - \mathrm { j } 2 \omega } } }
$$

（a)求描述整个系统的差分方程。

(b)求整个系统的单位脉冲响应。

5.

(b)求整个系统的单位脉冲响应。

5.35 一个因果线性时不变系统由如下差分方程所描述：

$$
y [ n ] - a y [ n - 1 ] = b x [ n ] + x [ n - 1 ]
$$

其中a为实数，且 $| a | < 1$

（a)找一个b值，使该系统的频率响应满足

$$
| H ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) | = 1 , \mathbb { X } { \notin } { \widehat { \pmb { \mathrm { e } } } } ^ { { \mathrm { j } } \omega } 
$$

因为对任何ω值的输入 $e ^ { \mathrm { i } \omega n }$ 都不衰减，所以这类系统称为全通系统。利用该b值解余下的问题。

(b) 粗略画出 $a = 1 / 2$ 时的 $\chi H ( \mathrm { e } ^ { \mathrm { i } \omega } ) ,

(b) 粗略画出 $a = 1 / 2$ 时的 $\chi H ( \mathrm { e } ^ { \mathrm { i } \omega } ) , 0 { \leqslant } \omega { \leqslant } \pi _ { \circ }$

(c) 粗略画出 $a = - 1 / 2$ 时的 $\chi H ( \mathrm { e } ^ { j \omega } ) , 0 { \leqslant } \omega { \leqslant } \pi _ { o }$

(d) 当 $a = - { \frac { 1 } { 2 } }$ 时，系统的输入 ${ \pmb x } [ { \pmb n } ]$ 为

$$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ]
$$

求出并画出该系统的输出。由这个例子可见，一个非线性相移对信号造成的影响明显不同于-个线性相移所引起的信号的时移。

5.36(a)设 $\displaystyle h [ n ]$ 和 $\varrho [ n ]$ 是两个互逆的离散时间线性时不变系统的单位脉冲响应，并且都是稳定的。

问这两个系统频率响应之间是什么关系？

(b)考虑由下列各差分方程描述的因果线性时不变系统，在每一种情况下，求逆系统的单位脉冲响应和表征该逆系统的差分方程。

(i) $y [ n ] = x [ n ] - { \frac { 1 } { 4 } } x [ n - 1 ]$

(ii) $y [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ]$

---

## 第 286 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \int _ { 0 } ^ { \pi } \{ B ( \omega ) \cos \omega + C ( \omega ) \sin \omega \} \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } X ( \mathrm { e } ^ { \mathrm { j } 2 \pi k / N } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\gamma [ n ] + { \frac { 5 } { 4 } } y [ n - 1 ] - { \frac { 1 } { 8 } } y [ n - 2 ] = x { \left[ { n  } }\right]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + y [ n - 1 ] + { \frac { 1 } { 4 } } y [ n - 2 ] = x [ n - 1 ] - { \frac { 1 } { 2 } } x [ n - 2 ]\tag{P5.36-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } = \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = { \left\{ \begin{array} { l l } { { \tilde { x } } [ n ] , } & { n _ { 0 } \leqslant n \leqslant n _ { 0 } + N - 1 } \\
 { 0 , } & { { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ i f ~ } } { \mathrm { ~ i f ~ } } } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { i i i } } { \mathrm { ) } } ~ y [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ] - { \frac { 1 } { 4 } } x [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( { \mathrm { i v } } ) \ y [ n ] + { \frac { 5 } { 4 } } y [ n - 1 ] \ - { \frac { 1 } { 8 } } y [ n - 2 ] = x [ n ] - { \frac { 1 } { 4 } } x [ n - 1 ] - { \frac { 1 } { 8 } } x [ n - 2 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.36
Context: 该系统的逆系统是什么？证明：逆系统是非因果的。试找出另一个因果线性时不变系统，它是由式(P5.36-1)描述的系统的“逆再加延时”，也即找一个因果线性时不变系统，使得图P5.36中的输出 $w [ n ]$ 等于 $\pmb { x } [ \pmb { n } - 1 ]$ 0 深入题

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { n = \infty } ^ { + \infty } x [ n ] z ^ { * } [ n ] = \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } X ( \mathrm { e } ^ { j \omega } ) Z ^ { * } ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { d } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] * h [ n ] \ \{ \stackrel { \mathcal { F } } { \longrightarrow } \ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) H ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y \big [ n \big ] + \frac { 5 } { 4 } y \big [ n - 1 \big ] - \frac { 1 } { 8 } y \big [ n - 2 \big ] = x \big [ n \big ] - \frac { 1 } { 2 } x \big [ n - 1 \big ]
$$

$$
{ \mathrm { i i i } } { \mathrm { ) } } ~ y [ n ] + { \frac { 1 } { 2 } } y [ n - 1 ] = x [ n ] - { \frac { 1 } { 4 } } x [ n - 1 ]
$$

$$
( { \mathrm { i v } } ) \ y [ n ] + { \frac { 5 } { 4 } } y [ n - 1 ] \ - { \frac { 1 } { 8 } } y [ n - 2 ] = x [ n ] - { \frac { 1 } { 4 } } x [ n - 1 ] - { \frac { 1 } { 8 } } x [ n - 2 ]
$$

$$
y \big [ n \big ] + \frac { 5 } { 4 } y \big [ n - 1 \big ] - \frac { 1 } { 8 } y \big [ n - 2 \big ] = x \big [ n \big ] - \frac { 1 } { 2 } x \big [ n - 1 \big ]
$$

$$
\gamma [ n ] + { \frac { 5 } { 4 } } y [ n - 1 ] - { \frac { 1 } { 8 } } y [ n - 2 ] = x { \left[ { n  }

+ { \frac { 5 } { 4 } } y [ n - 1 ] - { \frac { 1 } { 8 } } y [ n - 2 ] = x { \left[ { n  } }\right]
$$

(c)考虑由下列差分方程所描述的因果离散时间线性时不变系统

$$
y [ n ] + y [ n - 1 ] + { \frac { 1 } { 4 } } y [ n - 2 ] = x [ n - 1 ] - { \frac { 1 } { 2 } } x [ n - 2 ]\tag{P5.36-1}
$$

该系统的逆系统是什么？证明：逆系统是非因果的。试找出另一个因果线性时不变系统，它是由式(P5.36-1)描述的系统的“逆再加延时”，也即找一个因果线性时不变系统，使得图P5.36中的输出 $w [ n ]$ 等于 $\pmb { x } [ \pmb { n } - 1 ]$ 0

图 P5.36

深入题

5.37 设 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 是 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换。

37 设 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 是 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换。利用 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 导出下列信号傅里叶变换表示式(没有假设 $\pmb { x } [ n ]$ 是实序列）。(a) ${ \mathcal { R } } e \{ { \boldsymbol { x } } [ n ] \}$ (b) $x ^ { * } \left[ - n \right]$ (c) ${ \mathcal { E } } { \nu } \{ { x } [ n ] \}$

5.

38 设 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 是一实信号 $\pmb { x } [ \pmb { n } ]$ 的傅里叶变换，证明 $\mathbf { \partial } : x [ n ]$ 可以写成

$$
x [ n ] = \int _ { 0 } ^ { \pi } \{ B ( \omega ) \cos \omega + C ( \omega ) \sin \omega \} \mathrm { d } \omega
$$

提示：找出利用 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 来表示 $B ( \omega )$ 和 $C ( \omega )$ 的表示式。

5.39 导出卷积性质

$$
x [ n ] * h [ n ] \ \{ \stackrel { \mathcal { F } } { \longrightarrow } \ X ( \mathrm { e } ^ { \mathrm { j } \omega } ) H ( \mathrm { e } ^ { \mathrm { j } \omega } )
$$

5.40 $x [ n ]$ 和 $\displaystyle h [ n ]$ 是两个信号，并令 $y [ n ] = x [ n ] * h [ n ]$ 。

40 $x [ n ]$ 和 $\displaystyle h [ n ]$ 是两个信号，并令 $y [ n ] = x [ n ] * h [ n ]$ 。试对 $\boldsymbol { y } [ 0 ]$ 写出两个表示式：一个利用 ${ \pmb x } [ { \pmb n } ]$ 和$\displaystyle h [ n ]$ (直接用卷积和);另一个用 $X ( \mathbf { e } ^ { \mathrm { j } \omega } )$ 和 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ (用傅里叶变换的卷积性质)。

然后，选择一个恰当的 $\textstyle h [ n ]$ ，利用这两个表示式导出帕斯瓦尔定理，即

$$
\sum _ { n = - \infty } ^ { + \infty } | x [ n ] | ^ { 2 } = \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | ^ { 2 } \mathrm { d } \omega
$$

用类似的方式，导出下面帕斯瓦尔定理的一般形式：

$$
\sum _ { n = \infty } ^ { + \infty } x [ n ] z ^ { * } [ n ] = \frac { 1 } { 2 \pi } \int _ { - \pi } ^ { \pi } X ( \mathrm { e } ^ { j \omega } ) Z ^ { * } ( \mathrm { e } ^ { \mathrm { i } \omega } ) \mathrm { d } \omega
$$

5.

41令 $\tilde { x } \left[ n \right]$ 是一个周期为N的周期信号，另一有限长信号 $\pmb { x } [ \pmb { n } ]$ 通过下式与 $\tilde { \alpha } \left[ n \right]$ 关联：

$$
x [ n ] = { \left\{ \begin{array} { l l } { { \tilde { x } } [ n ] , } & { n _ { 0 } \leqslant n \leqslant n _ { 0 } + N - 1 } \\
 { 0 , } & { { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ i f ~ } } { \mathrm { ~ i f ~ } } } \end{array} \right. }

}
$$

其中 $n _ { 0 }$ 为某整数。也就是说， $x [ n ]$ 等于一个周期上的 $\tilde { \boldsymbol { x } } \left[ \boldsymbol { n } \right]$ ，而在其余地方均为零。

(a)若 $\tilde { \boldsymbol { x } } \left[ \boldsymbol { n } \right]$ 的傅里叶级数系数为 $a _ { k } , \pmb { x } [ \pmb { n } ]$ 的傅里叶变换为 $X ( ~ { \mathfrak { e } } ^ { \mathrm { j } \omega } )$ 。证明：

$$
a _ { k } = \frac { 1 } { N } X ( \mathrm { e } ^ { \mathrm { j } 2 \pi k / N } )
$$

且与 $n _ { 0 }$ 的值无关。

(b)考虑下面两个信号：

---

## 第 287 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = p [ n ] x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p [ n ] = { \bf e } ^ { \mathrm { j } \omega _ { 0 } n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] \ = \ w ( n T )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\nu [ n ] = { \frac { ( \mathrm { e } ^ { - \mathrm { j } \pi n } x [ n ] ) + x [ n ] } { 2 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = u [ n ] - u [ n - 5 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } [ n ] = \sum _ { k = - \infty } ^ { \infty } x [ n - k N ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left. \frac { 1 } { 2 \pi } \int _ { < 2 \pi > } X ( \mathrm { e } ^ { \mathrm { j } \theta } ) P ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ 2 n ] = \nu [ 2 n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
g [ n ] = x [ 2 n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w ( t ) = \cos \left( { \frac { \pi t } { 3 T } } \right) + \sin \left( { \frac { \pi t } { 2 T } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } [ n ] = \cos \left( { \frac { \pi n } { 3 } } \right) + \sin \left( { \frac { \pi n } { 2 } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( { \mathrm { e } } ^ { { \mathrm { } } \omega } ) = V ( { \mathrm { e } } ^ { { \mathrm { } } { \mathrm { } } \omega / 2 } )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } [ n ] = w ( n T - \alpha ) \vec { \mathcal { H } } \mathbb { I } \ x _ { 3 } [ n ] = w ( n T - \beta )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = X ( { \mathrm { e } } ^ { { \mathrm { j } } ( \omega - \omega _ { 0 } ) } )
$$

$$
x [ n ] = u [ n ] - u [ n - 5 ]
$$

$$
\tilde { x } [ n ] = \sum _ { k = - \infty } ^ { \infty } x [ n - k N ]
$$

其中N为一个正整数。令 ${ \pmb a } _ { k }$ 为 $\tilde { { \boldsymbol { x } } } \left[ { \boldsymbol { n } } \right]$ 的傅里叶系数， $X ( \mathrm { { e } } ^ { \mathrm { { i } } \omega } )$ 为 ${ \pmb x } [ { \pmb n } ]$ 的傅里叶变换，

(i) 求 $X ( \mathrm { { e } ^ { j \omega } ) }$ 的闭式表示式。

(ii)利用(i)的结果，求傅里叶系数 ${ \pmb { a } } _ { { \pmb k } }$ 的表示式。

5.42 本题将导出作为相乘性质的一种特殊情况的离散时间傅里叶变换的频移性质。

5.42 本题将导出作为相乘性质的一种特殊情况的离散时间傅里叶变换的频移性质。令 ${ \pmb x } [ { \pmb n } ]$ 为任意离散时间信号，其傅里叶变换为 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ ，并令

$$
g [ n ] = \mathrm { e } ^ { \mathrm { j } \omega _ { 0 } n } x [ n ]
$$

(a) 求出并画出下面信号的傅里叶变换：

$$
p [ n ] = { \bf e } ^ { \mathrm { j } \omega _ { 0 } n }
$$

(b）傅里叶变换的相乘性质有

$$
g [ n ] = p [ n ] x [ n ]
$$

$$
G ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left. \frac { 1 } { 2 \pi } \int _ { < 2 \pi > } X ( \mathrm { e } ^ { \mathrm { j } \theta } ) P ( \mathrm { e } ^ { \mathrm { j } ( \omega - \theta ) } ) \mathrm { d } \theta \right.

$$

求出这个积分以证明

$$
G ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = X ( { \mathrm { e } } ^ { { \mathrm { j } } ( \omega - \omega _ { 0 } ) } )
$$

5.43令 $x [ n ]$ 的傅里叶变换为 $X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ ，并令

$$
g [ n ] = x [ 2 n ]
$$

它的傅里叶变换是 $G ( \mathbf { \vec { e } } ^ { \mathrm { i } \omega } )$ 。在本题中要导出 $G ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 和 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 之间的关系。

(a) 设

$$
\nu [ n ] = { \frac { ( \mathrm { e } ^ { - \mathrm { j } \pi n } x [ n ] ) + x [ n ] } { 2 } }
$$

试用 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 表示 ${ \pmb v } [ { \pmb n } ]$

2 } }
$$

试用 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 表示 ${ \pmb v } [ { \pmb n } ]$ 的傅里叶变换 $V ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 0

(b)注意到，当n为奇数时， $\pmb { v } \{ \pmb { n } \} = \pmb { 0 }$ ，证明 $\pmb { v } [ 2 n ]$ 的傅里叶变换等于 $V ( \mathrm { e } ^ { \mathrm { i } \frac { \omega } { 2 } } )$

(c) 证明

$$
x [ 2 n ] = \nu [ 2 n ]
$$

于是就有

$$
G ( { \mathrm { e } } ^ { { \mathrm { } } \omega } ) = V ( { \mathrm { e } } ^ { { \mathrm { } } { \mathrm { } } \omega / 2 } )
$$

现在利用(a)的结果；用 $X ( \mathbf { e } ^ { j \omega } )$ 来表示 $G ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ o

5.

$X ( \mathbf { e } ^ { j \omega } )$ 来表示 $G ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ o

5.44（a)令

$$
x _ { 1 } [ n ] = \cos \left( { \frac { \pi n } { 3 } } \right) + \sin \left( { \frac { \pi n } { 2 } } \right)
$$

是一个信号， ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 的傅里叶变换记为 $X _ { 1 } ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ ，画出 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 和具有下列傅里叶变换的信号：

(i) $X _ { 2 } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) = X _ { 1 } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) \mathrm { e } ^ { \mathrm { i } \omega } , \mathrm { } \left.

\mathrm { } \left. \mathrm { } \right| \omega \} < \pi$ (ii) $X _ { 3 } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) = X _ { 1 } \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) \mathrm { e } ^ { - \mathrm { i } 3 \omega / 2 } , \ \left| \omega \right| < \pi$

(b) 令

$$
w ( t ) = \cos \left( { \frac { \pi t } { 3 T } } \right) + \sin \left( { \frac { \pi t } { 2 T } } \right)
$$

是一个连续时间信号。可以注意到， ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 可以看成 $\pmb { w } ( t )$ 的等间隔采样的序列，即

$$
x _ { 1 } [ n ] \ = \ w ( n T )
$$

证明

$$
x _ { 2 } [ n ] = w ( n T - \alpha ) \vec { \mathcal { H } } \mathbb { I } \ x _ { 3 } [ n ] = w ( n T - \beta )
$$

并给出α和 $\beta$ 的值。

由此可以得出， $\pmb { x } _ { 2 } \left[ n \right]$ 和 ${ \pmb x } _ { 3 } \left[ { \pmb n } \right]$ 也都是 ${ \pmb w } ( t )$ 的等间隔样本序列。

5.45 考虑一个离散时间信号 $\pmb { x } [ \pmb { n } ]$ ，其傅里叶变换如图P5.45所示。试画出下面连续时间信号，并进行标注：

---

## 第 288 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 3 } ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } O d ( x [ n ] ) \{ \mathrm { e } ^ { \mathrm { i } ( 2 \pi / 8 ) n t } 
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 4 } \left( t \right) \ = \ \sum _ { n = - \infty } ^ { \infty } \mathcal { R } e \left\{ x \left[ n \right] \right\} \mathrm { e } ^ { \mathrm { i } \left( 2 \pi \nu \delta \right) n t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { ( 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } ) ^ { r } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( n + 1 ) \alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { ( 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.45
Context: 5.46 在例 5.1 中已证明 $\vec { \textbf { J } }$ ，对 $| \alpha | < 1$ 有

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] - { \frac { 5 } { 4 } } y [ n - 1 ] + 2 w [ n ] - 2 w [ n - 1 ] = - { \frac { 5 } { 3 } } x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \frac { ( n + r - 1 ) ! } { n ! ( r - 1 ) ! } \alpha ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \pmb x } _ { 1 } \left( t \right) ~ = ~ \sum _ { n = - \infty } ^ { \infty } { \pmb x } \left[ \tilde { n } \right] \mathrm { e } ^ { \mathrm { i } \left( 2 \pi / 1 0 \right) \pi t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 2 X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \mathrm { e } ^ { - \mathrm { j } \omega } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) - { \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] + { \frac { 1 } { 4 } } y [ n - 1 ] + w [ n ] + { \frac { 1 } { 2 } } w [ n - 1 ] = { \frac { 2 } { 3 } } x [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } x \big [ - \ n \big ] \mathrm { e } ^ { \mathrm { i } ( 2 \pi 1 0 ) n t }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 4 } \left( t \right) \ = \ \sum _ { n = - \infty } ^ { \infty } \mathcal { R } e \left\{ x \left[ n \right] \right\} \mathrm { e } ^ { \mathrm { i } \left( 2 \pi \nu \delta \right) n t }
$$

[图像描述] part02_2af9a78736bbd2796f112f1cd7311944ad77ab0492b26209b79679f5a5a5b137.jpg

周期锯齿频谱Re{H(e^jω)}，在-2π、0、2π附近呈斜坡锯齿状。

$$
{ \pmb x } _ { 1 } \left( t \right) ~ = ~ \sum _ { n = - \infty } ^ { \infty } { \pmb x } \left[ \tilde { n } \right] \mathrm { e } ^ { \mathrm { i } \left( 2 \pi / 1 0 \right) \pi t }
$$

$$
x _ { 2 } ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } x \big [ - \ n \big ] \mathrm { e } ^ { \mathrm { i } ( 2 \pi 1 0 ) n t }
$$

$$
x _ { 3 } ( t ) \ = \ \sum _ { n = - \infty } ^ { \infty } O d ( x [ n ] ) \{ \mathrm { e } ^ { \mathrm { i } ( 2 \pi / 8 ) n t } 
$$

$$
x _ { 4 } \left( t \right) \ = \ \sum _ { n = - \infty } ^ { \infty } \mathcal { R } e \left\{ x \left[ n \right] \right\} \mathrm { e } ^ { \mathrm { i } \left( 2 \pi \nu \delta \right) n t }
$$

图 P5.45

5.46 在例 5.1 中已证明 $\vec { \textbf { J } }$ ，对 $| \alpha | < 1$ 有

$$
\alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } }
$$

（a)利用傅里叶变换性质，证明

$$
( n + 1 ) \alpha ^ { n } u [ n ] \longleftrightarrow \frac { 1 } { ( 1 - \alpha \mathrm { e } ^ { - \mathrm { j } \omega } ) ^ { 2 } }
$$

(b) 用归纳法证明

$$
X ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = { \frac { 1 } { ( 1 - \alpha { \mathrm { e } } ^ { - { \mathrm { j } } \omega } ) ^ { r } } }
$$

的傅里叶逆变换是

$$
x [ n ] = \frac { ( n + r - 1 ) ! } { n ! ( r - 1 ) ! } \alpha ^ { n } u [ n ]
$$

5.47判定下列说法是对还是错，并陈述理由。

{ n ! ( r - 1 ) ! } \alpha ^ { n } u [ n ]
$$

5.47判定下列说法是对还是错，并陈述理由。下列每一条陈述中， ${ \pmb x } [ { \pmb n } ]$ 与 $X ( \mathrm { { e } ^ { j \omega } } )$ 为一对傅里叶变换：

(a) 若 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = X ( \mathrm { e } ^ { \mathrm { i } ( \omega - 1 ) } )$ ，则 $x [ n ] = 0 , \ \left| n \right| > 0$

(b) 若 $X ( { \mathrm { \Large ~ e } } ^ { \mathrm { i } \omega } ) = X ( { \mathrm { \Large ~ e } } ^ { \mathrm { i } ( \omega - \pi ) } )$ ，则 $x [ n ] = 0 , \ \left| n \right| > 0$

(c) 若 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = X ( \mathrm { e } ^ { \mathrm { i } \omega / 2 } )$ ，则 $x [ n ] = 0 ,

\ \left| n \right| > 0$

(d) 若 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = X ( \mathrm { e } ^ { \mathrm { i } 2 \omega } )$ ，则 ${ \pmb x } [ n ] = 0 , \ | n | > 0$

5.48 已知一个离散时间线性时不变的因果系统，其输入为 $x [ n ]$ ，输出为 $\gamma [ n ]$ 。该系统由下面一对差分方程所表征：

$$
y [ n ] + { \frac { 1 } { 4 } } y [ n - 1 ] + w [ n ] + { \frac { 1 } { 2 } } w [ n - 1 ] = { \frac { 2 } { 3 } } x [ n ]
$$

$$
y [ n ] - { \frac { 5 } { 4 } } y [ n - 1 ] + 2 w [ n ] - 2 w [ n - 1 ] = - { \frac { 5 } { 3 } } x [ n ]
$$

其中 $\pmb { w } [ \pmb { n } ]$ 是一个中间信号。

(a)求该系统的频率响应和单位脉冲响应。

(a)求该系统的频率响应和单位脉冲响应。

(b)对该系统找出单一的关联 $\pmb { x } [ \pmb { n } ]$ 和 $\gamma [ n ]$ 的差分方程。

5.49（a）有一个离散时间系统，其输入为 ${ \pmb x } [ { \pmb n } ]$ ，输出为 $\gamma [ n ]$ 。它们的傅里叶变换由下式所关联：

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = 2 X ( \mathrm { e } ^ { \mathrm { j } \omega } ) + \mathrm { e } ^ { - \mathrm { j } \omega } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) - { \frac { \mathrm { d } X ( \mathrm { e } ^ { \mathrm { j } \omega } ) } { \mathrm { d } \omega } }
$$

(i) 该系统是线性的吗？陈述理由。

(ii) 曲该系统是时不变的吗？陈述理由。

(iii) 若 ${ \pmb x } [ { \pmb n } ] = \delta [ { \pmb n } ]$ ，问 $\gamma [ n ]$ 是什么？

---

## 第 289 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.51
Context: 求一个关联该系统输入和输出的线性常系数差分方程。 (b)图P5.51 示出一个因果线性时不变系统的方框图实现。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \mathcal { R e } \{ H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \} = 1 + \alpha \cos 2 \omega , \qquad \alpha \mathrm { H j } \ddot { 3 } \dot { 5 } \mathrm { t } ^ { \mathrm { \scriptsize { 3 } } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] - { \frac { 1 } { 4 } } \left( { \frac { 1 } { 2 } } \right) ^ { n - 1 } u [ n - 1 ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( { \mathrm { e } } ^ { \mathrm { { j } } \omega } ) = \int _ { \omega - \pi / 4 } ^ { \omega + \pi / 4 } X ( { \mathrm { e } } ^ { \mathrm { { j } } \omega } ) \mathrm { { d } } \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = \left( \frac 1 2 \right) ^ { n } u [ n ] + \frac 1 2 \left( \frac 1 4 \right) ^ { n } u [ n ]
$$

（b)考虑一个离散时间系统，其输出的傅里叶变换 $Y ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 与输入的变换 $X ( \mathrm { { e } ^ { j \omega } ) }$ 关系如下：

$$
Y ( { \mathrm { e } } ^ { \mathrm { { j } } \omega } ) = \int _ { \omega - \pi / 4 } ^ { \omega + \pi / 4 } X ( { \mathrm { e } } ^ { \mathrm { { j } } \omega } ) \mathrm { { d } } \omega
$$

找出用 $x [ n ]$ 来表示 $\gamma [ n ]$ 的表示式。

5.

5.50（a）假设想要设计一个离散时间线性时不变系统具有如下性质：若输入是

$$
x [ n ] = \left( { \frac { 1 } { 2 } } \right) ^ { n } u [ n ] - { \frac { 1 } { 4 } } \left( { \frac { 1 } { 2 } } \right) ^ { n - 1 } u [ n - 1 ]
$$

那么，输出就是

$$
y [ n ] = \left( { \frac { 1 } { 3 } } \right) ^ { n } u [ n ]
$$

(i) 求具有上述性质的离散时间线性时不变系统的单位脉冲响应和频率响应。

(ii) 求表征该系统 $\pmb { x } [ n ]$ 和 $y [ n ]$ 的差分方程。

(ii) 求表征该系统 $\pmb { x } [ n ]$ 和 $y [ n ]$ 的差分方程。

(b)假定有一系统，它对输入 $\left( n + 2 \right) \left( 1 / 2 \right) { } ^ { n } u { \left[ n \right] }$ 的响应是 $( 1 / 4 ) ^ { n } u [ n ]$

问：若该系统的输出是δ[ $n \big ] - \big ( - 1 / 2 \big ) ^ { n } u \big [ n \big ]$ ，输入该是什么？

5.51(a)考虑一个离散时间系统，其单位脉冲响应为

$$
h [ n ] = \left( \frac 1 2 \right) ^ { n } u [ n ] + \frac 1 2 \left( \frac 1 4 \right) ^ { n } u [ n ]
$$

求一个关联该系统输入和输出的线性常系数差分方程。

图 P5.51

(b)图P5.51 示出一个因果线性时不变系统的方框图实现。

(i) 求关联该系统 ${ \pmb x } [ { \pmb n } ]$ 和 $y [ n ]$ 的差分方程。

(i) 求关联该系统 ${ \pmb x } [ { \pmb n } ]$ 和 $y [ n ]$ 的差分方程。

(ii) 该系统的频率响应是什么？

(ii)求该系统的单位脉冲响应。

5.52(a)设 $\boldsymbol { h } [ n ]$ 是一个实因果离散时间线性时不变系统，证明该系统可由它的频率响应的实部完全表征。提示：证明 $h [ n ]$ 如何由 ${ \mathcal { Z } } { \nu } \{ h [ n ]$ 恢复， ${ \mathcal { F V } } \{ \hbar [ n ] \}$ 的傅里叶变换是什么？

这就是与习题4.47中讨论的连续时间因果线性时不变系统的实部自满性质在离散时间下相对应的关系。

(b) 设 $\textstyle h [ n ]$ 为实因果系统，若

$$
\begin{array} { r } { \mathcal { R e } \{ H ( \mathrm { e } ^ { \mathrm { j } \omega } ) \} = 1 + \alpha \cos 2 \omega ,

\qquad \alpha \mathrm { H j } \ddot { 3 } \dot { 5 } \mathrm { t } ^ { \mathrm { \scriptsize { 3 } } } } \end{array}
$$

求 $\boldsymbol { h } [ \boldsymbol { n } ]$ 和 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 0

(c) 证明： $\boldsymbol { h } [ \boldsymbol { n } ]$ 完全可由 $I m \{ H ( \mathrm { e } ^ { \mathrm { j } \omega } )$ 和 $\boldsymbol { h } [ 0 ]$ 恢复。

(d)找出两个实因果线性时不变系统，其频率响应的虚部都等于sin $\omega _ { \circ }$

扩充题

5.53 在信号与系统的分析与综合中，离散时间方法应用的急剧增加，其原因之一就是由于对离散时间序列实现傅里叶分析的高效算法的出现。

这些方法的核心是一种与离散时间傅里叶分析关系紧密，而又非常适合于应用数字计算机或以数字硬件实现的技术，称为有限长序列的离散傅里叶变换(DFT)。

设 $\pmb { x } [ \pmb { n } ]$ 是一有限长信号，即存在某一整数 $N _ { 1 }$ ，在 $0 \leqslant n \leqslant N _ { \mathrm { ~ t ~ } } - 1$ 以外，有

---

## 第 290 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 1 } \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / 4 ) } \right) = X _ { 2 } \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / 4 ) } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { \langle N \rangle } \tilde { x } [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P5.53
Context: 因此，有限长信号既可以看成由所给的有限个非零值所表征，也能看成由它的有限个离散时间傅里叶变换值 ${ \tilde { X } } [ k ]$ 来确定。离散时间傅里叶变换的第二个重要特点是对于它的计算有一个称为快速傅里叶变换(FFT)的极快的算法(见习题5.54对这一极为重要方法的介绍)。同时，由于它与离散时间傅里叶级数和变换之间的密切关系，离散时间傅里叶变换本身就有一些傅里叶分析的重要特性。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
a _ { k } = \frac { 1 } { N } \sum _ { n = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{P5.53-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { x } [ n ] = x [ n ] , \qquad 0 \leqslant n \leqslant N - 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { X } [ k ] = \frac { 1 } { N } X \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / N ) } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = 0 } ^ { N - 1 } \tilde { X } [ k ] \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } , \qquad n = 0 , 1 , \cdots , N - 1\tag{P5.53-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { X } [ k ] = a _ { k } = \frac { 1 } { N } \sum _ { n = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } , \qquad k = 0 , 1 , \cdots , N - 1\tag{P5.53-2}
$$

(a) 假设 $N \geqslant N _ { ! }$ ，证明

$$
x [ n ] = 0
$$

另外，令 $x [ n ]$ 的傅里叶变换是 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 。现在可以构成一个周期信号 $\tilde { x } \left[ n \right] , \tilde { x } \left[ n \right]$ 在一个周期内等于$x [ n ]$ 。也即，令 $N \geqslant N _ { \iota }$ 是一个已知的整数，并令 $\tilde { \mathcal { X } } \left[ \mathcal { n } \right]$ 的周期为N，使之有

$$
\tilde { x } [ n ] = x [ n ] ,

\qquad 0 \leqslant n \leqslant N - 1
$$

$\tilde { x } \left[ n \right]$ 的傅里叶级数系数为

$$
a _ { k } = \frac { 1 } { N } \sum _ { \langle N \rangle } \tilde { x } [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }
$$

选取求和区间，以便在该区间内有 ${ \tilde { x } } \left[ n \right] = x { \left[ n \right] }$ ，于是可得

$$
a _ { k } = \frac { 1 } { N } \sum _ { n = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n }\tag{P5.53-1}
$$

由式(P5.53-1)定义的系数就构成了 $\boldsymbol { x } [ n ]$ 的离散时间傅里叶变换。 $\pmb { x } [ \pmb { n } ]$ 的离散时间傅里叶变换通常记为X $[ k ]$ 。

$\pmb { x } [ \pmb { n } ]$ 的离散时间傅里叶变换通常记为X $[ k ]$ 。并定义为

$$
\tilde { X } [ k ] = a _ { k } = \frac { 1 } { N } \sum _ { n = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } , \qquad k = 0 , 1 , \cdots , N - 1\tag{P5.53-2}
$$

离散时间傅里叶变换的重要性来自于几个原因。第一，原先的有限长信号可以从它的离散时间傅里叶变换恢复，具体而言，

$$
x [ n ] = \sum _ { k = 0 } ^ { N - 1 } \tilde { X } [ k ] \mathrm { e } ^ { \mathrm { j } k ( 2 \pi / N ) n } , \qquad n = 0 , 1 , \cdots , N - 1\tag{P5.

\qquad n = 0 , 1 , \cdots , N - 1\tag{P5.53-3}
$$

因此，有限长信号既可以看成由所给的有限个非零值所表征，也能看成由它的有限个离散时间傅里叶变换值 ${ \tilde { X } } [ k ]$ 来确定。离散时间傅里叶变换的第二个重要特点是对于它的计算有一个称为快速傅里叶变换(FFT)的极快的算法(见习题5.54对这一极为重要方法的介绍)。同时，由于它与离散时间傅里叶级数和变换之间的密切关系，离散时间傅里叶变换本身就有一些傅里叶分析的重要特性。

图 P5.53

(a) 假设 $N \geqslant N _ { !

图 P5.53

(a) 假设 $N \geqslant N _ { ! }$ ，证明

$$
\tilde { X } [ k ] = \frac { 1 } { N } X \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / N ) } \right)
$$

其中 $\tilde { X } [ k ]$ 是 $x [ n ]$ 的离散时间傅里叶变换。也就是说，离散时间傅里叶变换就相应于 $X ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 每隔$2 \pi / N$ 所取的样本值。式(P5.53-3)可以导出结论 $\therefore x [ n ]$ 能唯一地由 $X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 的这些样本值来表示。

(b) 现在考虑每隔 $2 \pi / M , M < N _ { 1 }$ 所取的 $X ( \mathbf { e } ^ { \mathrm { { j } } \omega } )$ 的样本值。取得这些样本值所对应的序列就不仅是一个长度为 $N _ { \imath }$ 的序列。

取得这些样本值所对应的序列就不仅是一个长度为 $N _ { \imath }$ 的序列。为了说明这一点，现考虑两个信号 $x _ { 1 } [ n ]$ 和 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ ，如图P5.53所示，证明：若取 $M = 4$ ，则对所有的k值有

$$
X _ { 1 } \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / 4 ) } \right) = X _ { 2 } \left( \mathrm { e } ^ { \mathrm { j } ( 2 \pi k / 4 ) } \right)
$$

5.54 正如习题5.53所指出的，有许多实际上很重要的问题，都希望计算离散时间信号的离散时间傅里叶变换。通常，这些信号的持续期很长，在这种情况下，使用高效的算法是非常重要的。

通常，这些信号的持续期很长，在这种情况下，使用高效的算法是非常重要的。使用计算机化的技术分析信号显著增长的原因之一就是出现了一种高效算法，这就是用来计算有限长序列离散时间傅里叶变换的所谓快速傅里叶变换算法。本题将讨论快速傅里叶变换的基本原理。

殳 $x [ n ]$ 是一个在区间 $0 \leqslant n \leqslant N _ { 1 } - 1$ 以外为零的信号，对于 $N \geqslant N _ { 1 } , \ x [ n ]$ 的N点离散时间傅里叶变换

---

## 第 291 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { X } [ k ] = \frac { 1 } { N } \sum _ { k = 0 } ^ { N - 1 } x [ n ] W _ { N } ^ { n k }\tag{P5.54-2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \tilde { F } \left[ k + \frac { N } { 2 } \right] = \tilde { F } [ k ] } } } \\
 { { \displaystyle { \tilde { G } \left[ k + \frac { N } { 2 } \right] = \tilde { G } [ k ] } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { X } [ k ] = \frac { 1 } { N } \sum _ { k = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } , k = 0 , 1 , \cdots , N - 1\tag{P5.54-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \tilde { X } [ k ] = \frac { 1 } { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } f [ n ] W _ { N / 2 } ^ { n k } + \frac { 1 } { N } W _ { N } ^ { k } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } g [ n ] W _ { N / 2 } ^ { n k } } } \\
 { { \mathrm { } = \frac { 1 } { 2 } \tilde { F } [ k ] + \frac { 1 } { 2 } W _ { N } ^ { k } \tilde { G } [ k ] , k = 0 , 1 , \cdots , N - 1 } } \end{array}\tag{P5.54-3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \tilde { F } [ k ] = \sum _ { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } f [ n ] W _ { N / 2 } ^ { n k } } } \\
 { { \displaystyle \tilde { G } [ k ] = \sum _ { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } g [ n ] W _ { N / 2 } ^ { n k } } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
W _ { N } =  { \mathrm { \Large ~ e } } ^ { -  { \mathrm { j } } 2 \pi / N }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p [ n ] = x [ n ] w [ n ]
$$

可为

$$
\tilde { X } [ k ] = \frac { 1 } { N } \sum _ { k = 0 } ^ { N - 1 } x [ n ] \mathrm { e } ^ { - \mathrm { j } k ( 2 \pi / N ) n } , k = 0 , 1 , \cdots , N - 1\tag{P5.54-1}
$$

为了方便，将式(P5.54-1)改写为

$$
\tilde { X } [ k ] = \frac { 1 } { N } \sum _ { k = 0 } ^ { N - 1 } x [ n ] W _ { N } ^ { n k }\tag{P5.54-2}
$$

其中，

$$
W _ { N } =  { \mathrm { \Large ~ e } } ^ { -  { \mathrm { j } } 2 \pi / N }
$$

(a) 计算 $\tilde { X } [ k ]$ 的一个方法是直接计算式(P5.54-2)。对这种计算的复杂程度的一种有用度量是所需复数乘法的总数。证明，对 $k = 0 , 1 , \cdots , N - 1$ ，直接计算式(P5.

证明，对 $k = 0 , 1 , \cdots , N - 1$ ，直接计算式(P5.54-2)所需的复数乘法次数是 $N ^ { 2 }$ 假定 ${ \pmb x } [ { \pmb n } ]$ 是复数，且所需的 $\mathbb { W } _ { N } ^ { n k }$ 值已经预先计算出来，并存放在一张表中。为简单起见，不计如下情况：对于某些n和k的值， $\mathbb { W } _ { N } ^ { n k }$ 等于±1或±j，因而严格说来并不需要全都做复数乘法。

(b)假设N是偶数。令 $f [ n ] = x [ 2 n ]$ 表示 ${ \pmb x } [ { \pmb n } ]$ 的偶数下标样本，令 $\begin{array} { r } { g \big [ n \big ] = x \big [ 2 n + 1 \big ] } \end{array}$ 表示 ${ \pmb x } [ { \pmb n } ]$ 的奇数下标样本。

(i) 证明 $\cdot f [ n ]$ 和 ${ \pmb g } [ { \pmb n } ]$ 在区间 $0 \leqslant n \leqslant \left( N / 2 \right) - 1$ 以外是零。

(ii) 证明 $\scriptstyle : x [ n ]$ 的N点离散时间傅里叶变换 $\tilde { X } [ k ]$ 可以表示为

$$
\begin{array} { l } { { \displaystyle \tilde { X } [ k ] = \frac { 1 } { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } f [ n ] W _ { N / 2 } ^ { n k } + \frac { 1 } { N } W _ { N } ^ { k } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } g [ n ] W _ { N / 2 } ^ { n k } } } \\
 { { \mathrm { } = \frac { 1 } { 2 } \tilde { F } [ k ] + \frac { 1 } { 2 } W _ { N } ^ { k } \tilde { G } [ k ] , k = 0 , 1 , \cdots , N - 1 } } \end{array}\tag{P5.

k = 0 , 1 , \cdots , N - 1 } } \end{array}\tag{P5.54-3}
$$

其中，

$$
\begin{array} { l } { { \displaystyle \tilde { F } [ k ] = \sum _ { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } f [ n ] W _ { N / 2 } ^ { n k } } } \\
 { { \displaystyle \tilde { G } [ k ] = \sum _ { N } \sum _ { n = 0 } ^ { ( N / 2 ) - 1 } g [ n ] W _ { N / 2 } ^ { n k } } } \end{array}
$$

（iii）证明：对所有k，有

$$
\begin{array} { l } { { \displaystyle { \tilde { F } \left[ k + \frac { N } { 2 } \right] = \tilde { F } [ k ] } } } \\
 { { \displaystyle { \tilde { G } \left[ k + \frac { N } { 2 } \right] = \tilde { G } [ k ] } } } \end{array}
$$

注意： $\tilde { F } [ k ] , k = 0 , 1 , \cdots , ( N / 2 ) - 1$ ，和 $\tilde { G } [ K ] ,

k = 0 , 1 , \cdots , ( N / 2 ) - 1$ ，和 $\tilde { G } [ K ] , k = 0 , 1 , \cdots , ( N / 2 ) - 1$ 分别是 $f [ n ]$ 和$\varrho [ n ]$ 的 $( N / 2 )$ 点离散时间傅里叶变换。因此，式(P5.54-3)表明， $x [ n ]$ 的长度为N点的离散时间傅里叶变换可以用两个长度为 $( N / 2 )$ 的离散时间傅里叶变换来计算。

(iv) 当根据式(P5.54-3)，通过先计算 $\tilde { F } \left[ k \right]$ 和 $\tilde { G } [ k ]$ 来计算 $\tilde { X } [ k ] , k = 0 , 1 , \cdots , N - 1$ 时，确定所需的复数乘法次数。有关做乘法时的假定与 $\textbf { ( a ) }$ 相同，且不计入式 $\left( \mathbf { P 5 } . 5 4 - 3 \right)$ 中乘 $1 / 2$ 量的运算。

5 4 - 3 \right)$ 中乘 $1 / 2$ 量的运算。]

（c）若像N一样， $N / 2$ 还是偶数，则fn]和 $\pmb { \theta } ^ { \left[ n \right] }$ 都可以被分解为偶数下标和奇数下标的样本序列。因此，它们的离散时间傅里叶变换可以利用与式(P5.54-3)中相同的步骤来计算。进而，若N是2的整数幂，就可以继续重复这一过程，从而有效地节省计算时间。当N为32，256，1024和4096时，用这个过程来做，大约各需要多少次复数乘法？试将此方法与 $\mathbf { \Psi } ( \mathfrak { a } )$ 中的直接计算法进行比较。

5.55 本题将介绍“加窗”的概念，它无论在线性时不变系统的设计，还是在信号的频谱分析中都非常重要。

55 本题将介绍“加窗”的概念，它无论在线性时不变系统的设计，还是在信号的频谱分析中都非常重要。“加窗”就是把信号 xn $x [ n ]$ 乘以一个有限长的窗口信号 $w [ n ]$ 的一种运算，也就是

$$
p [ n ] = x [ n ] w [ n ]
$$

注意， $p [ n ]$ 也是有限长的。

---

## 第 292 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - k ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w [ n ] = \left\{ \begin{array} { l l } { \frac 1 2 [ 1 + \cos ( \pi n / M ) ] , \quad } & { - M \leqslant n \leqslant M } \\
 { 0 , \quad } & { \ddagger \# \xlongequal { } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \omega \vert < \pi / 4 } \\
 { 0 , } & { \pi / 4 < \mathrm { } \mathrm { } \mathrm { } \vert \omega \vert \leqslant \pi } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p [ n ] = { \left\{ \begin{array} { l l } { x [ n ] , } & { - M \leqslant n \leqslant M } \\
 { 0 , } & { { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } \mathrm { ~ } } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w [ n ] = { \left\{ \begin{array} { l l } { 1 - { \frac { | n | } { M + 1 } } , } & { \quad - M \leqslant n \leqslant M } \\
 { 0 , } & { \quad { \mathfrak { H } } \notin { \mathfrak { L } } } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { - M \leqslant n \leqslant M } \\
 { 0 , } & { \nVDash 4 4 \notin \quad } \right.} \end{array}\tag{P5.55-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p [ n ] = x [ n ] w [ n ]
$$

在频谱分析中，加窗的重要性来自于：在大量应用场合，人们总是希望计算被测信号的傅里叶变换。由于在实际中只能在有限时间区间(即时窗)上测得信号 ${ \pmb x } [ { \pmb n } ]$ ，因而对频谱分析来说，实际可利用的信号是

$$
p [ n ] = { \left\{ \begin{array} { l l } { x [ n ] , } & { - M \leqslant n \leqslant M } \\
 { 0 , } & { { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } { \mathrm { ~ } } \mathrm { ~ } } \end{array} \right. }

$$

其中 $- M \leqslant n \leqslant M$ 就是时窗。于是

$$
p [ n ] = x [ n ] w [ n ]
$$

这里 $w [ n ]$ 是矩形窗，即

$$
w [ n ] = { \left\{ \begin{array} { l l } { 1 , } & { - M \leqslant n \leqslant M } \\
 { 0 , } & { \nVDash 4 4 \notin \quad } \right.} \end{array}\tag{P5.55-1}
$$

“加窗”在线性时不变系统设计中也起着重要的作用。具体而言，由于种种原因例如快速傅里叶变换算法的潜在应用；见习题P5.

具体而言，由于种种原因例如快速傅里叶变换算法的潜在应用；见习题P5.54]，需要设计一个具有有限长脉冲响应的系统，以便达到某种要求的信号处理目的；也就是说，往往从所需的频率响应 $H ( { \mathfrak { e } } ^ { \mathrm { j } \omega } )$ 开始，它的逆变换 $\pmb { h } [ n ]$ 是一个无限长(或至少是非常长)的单位脉冲响应，而要求构成一个有限长单位脉冲响应 $\varrho [ n ]$ ，使它的傅里叶变换 $G ( \mathbf { \vec { e } } ^ { \mathrm { j } w } )$ 充分地逼近 $H ( { \mathfrak { e } } ^ { \mathrm { j } \omega } )$ 。

选择 $\varrho [ n ]$ 的一般方法是找一个窗函数 $w [ n ]$ ，使 $\boldsymbol { h } [ \boldsymbol { n } ] \boldsymbol { w } [ \boldsymbol { n } ]$ 的傅里叶变换满足所需的 $G ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 的指标要求。

很明显，将一个信号加窗对所得到的频谱是会有影响的，本题将说明这种影响。

(a)为了对加窗的效果加深理解，现用式(P5.55-1)所给的矩形窗对信号

$$
x [ n ] = \sum _ { k = - \infty } ^ { \infty } \delta [ n - k ]
$$

进行加窗。

(i) $X ( \mathrm { { e } ^ { j \omega } } )$ 是什么？

(ii) 当 $M = 1$ 时，概略画出 ${ \pmb p } [ n ] = { \pmb x } [ { \pmb n } ] { \pmb w } [ { \pmb n } ]$ 的变换。

(iii)当 $M = 1 0$ 时，重做(ii)。

(iii)当 $M = 1 0$ 时，重做(ii)。

(b) 考虑一个信号 $\pmb { x } [ \pmb { n } ]$ ，其傅里叶变换为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { ~ } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \mathrm { } \omega \vert < \pi / 4 } \\
 { 0 , } & { \pi / 4 < \mathrm { } \mathrm { } \mathrm { } \vert \omega \vert \leqslant \pi } \end{array} \right.
$$

设 $P [ n ] = x [ n ] w [ n ]$ ，其中 $\boldsymbol { w } [ \boldsymbol { n } ]$ 是式(P5.55-1)的矩形窗。

55-1)的矩形窗。对 $M = 4$ ，8和16，大致画出 $P ( \mathbf { e } ^ { \mathrm { i } \omega } )$ （c）应用矩形窗的一个问题是它在变换 $P ( \mathbf { \vec { e } } ^ { \mathrm { { \tilde { \mu } \omega } } } )$ 中引入了起伏(这一点与吉伯斯现象直接有关)。由于这个原因，人们又研究了其他各种窗口信号，这些窗口信号不是陡峭变化的，也就是说，它们从0到1的变化要比矩形窗的陡峭变化平缓得多。这样做是为了利用进一步平滑 $X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ ，从而增加一点失真作为代价来减小 $P ( \mathrm { \bf ~ e } ^ { \mathrm { i } \omega } )$ 中的起伏。

为了说明上面这一点，考虑(b)中所描述的信号 ${ \pmb x } [ { \pmb n } ]$ ，并设 $p [ n ] = x { \bigl [ } n { \bigr ] } w { \bigl [ } n { \bigr ] }$ ，这里 $\boldsymbol { w } [ \boldsymbol { n } ]$ 是三角形窗或巴特利特(Bartlett)窗，即

$$
w [ n ] = { \left\{ \begin{array} { l l } { 1 - { \frac { | n | } { M + 1 } } , } & { \quad - M \leqslant n \leqslant M } \\
 { 0 , } & { \quad { \mathfrak { H } } \notin { \mathfrak { L } } } \end{array} \right. }

} & { \quad { \mathfrak { H } } \notin { \mathfrak { L } } } \end{array} \right. }
$$

对于 $M = 4$ ，8和16，大致画出 ${ \pmb p } [ { \pmb n } ] = { \pmb x } [ { \pmb n } ] { \pmb w } [ { \pmb n } ]$ 的傅里叶变换。

提示:注意三角形信号可作为矩形信号与它自身的卷积得到，这会导致 ${ \pmb { W } } ( { \bf { e } } ^ { \mathrm { { j } } \omega } )$ 一个方便的表达式。

(d) 设 $p [ n ] = x [ n ] w [ n ]$ ，其中 $\pmb { w } [ \pmb { n } ]$ 是一个升余弦信号，称为海宁(Hanning)窗，即

$$
w [ n ] = \left\{ \begin{array} { l l } { \frac 1 2 [ 1 + \cos ( \pi n / M ) ] , \quad } & { - M \leqslant n \leqslant M } \\
 { 0 , \quad } & { \ddagger \# \xlongequal { } } \end{array} \right.

$$

对于 $M = 4$ ，8和16，大致画出 $P ( \mathbf { e } ^ { \mathrm { i } \omega } )$

5.56设 ${ \pmb x } [ { \pmb m } , { \pmb n } ]$ 是一个信号，它是两个独立的离散变量m和n的函数。和一维的情况，以及与在习题4.53中处理的连续时间情况相类似，可以定义 $x [ m , n ]$ 的二维傅里叶变换为

---

## 第 293 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x [ m , n ] = a [ m ] b [ n ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
( \mathrm { \bf ~ v i } ) \quad x \big [ m , n \big ] = \sin \biggr ( \frac { \pi n } { 3 } + \frac { 2 \pi m } { 5 } \biggl )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega _ { 1 } } , \mathrm { e } ^ { \mathrm { j } \omega _ { 2 } } ) = \left\{ \begin{array} { l l } { 1 , } & { 0 < | \omega _ { 1 } | \leqslant \pi / 4 \ Z \ \& \ 0 < | \omega _ { 2 } | \leqslant \pi / 2 } \\
 { 0 , } & { \pi / 4 < | \omega _ { 1 } | < \pi \ Z \ \pi / 2 < | \omega _ { 2 } | < \pi } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { j \omega _ { 1 } } , \mathrm { e } ^ { \mathrm { j } \omega _ { 2 } } ) = \sum _ { n = - \infty } ^ { \infty } \sum _ { m = - \infty } ^ { \infty } x [ m , n ] \mathrm { e } ^ { - \mathrm { j } ( \omega _ { 1 } m + \omega _ { 2 } n ) }\tag{P5.56-1}
$$

$$
X ( \mathrm { e } ^ { j \omega _ { 1 } } , \mathrm { e } ^ { \mathrm { j } \omega _ { 2 } } ) = \sum _ { n = - \infty } ^ { \infty } \sum _ { m = - \infty } ^ { \infty } x [ m , n ] \mathrm { e } ^ { - \mathrm { j } ( \omega _ { 1 } m + \omega _ { 2 } n ) }\tag{P5.56-1}
$$

(a)证明：式(P5.56-1)可以按照两个逐次的一维傅里叶变换来计算，即先对m变换，而认为n是固定的;然后再对n变换。利用这一结果，确定用 $X ( \textrm { e } ^ { \mathrm { j } \omega _ { 1 } } , \textrm { e } ^ { \mathrm { j } \omega _ { 2 } } )$ 表示 $x [ m , n ]$ 的表达式。

(b) 假设

$$
x [ m , n ] = a [ m ] b [ n ]
$$

其中 $a [ m ]$ 和 $\boldsymbol { b } [ n ]$ 都是一个独立变量的函数。

n ] = a [ m ] b [ n ]
$$

其中 $a [ m ]$ 和 $\boldsymbol { b } [ n ]$ 都是一个独立变量的函数。设 $A ( { \mathfrak { e } } ^ { \mathrm { j } \omega } )$ 和 $B ( \boldsymbol { \mathrm { e } } ^ { \mathrm { j } \omega } )$ 分别代表 $a [ m ]$ 和b$[ n ]$ 的傅里叶变换，试用 $A ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 和 $B ( \mathrm { { \bf ~ e } } ^ { \mathrm { j } \omega } )$ 来表示 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega _ { 1 } } , \mathrm { { e } } ^ { \mathrm { { j } } \omega _ { 2 } } )$ o

(c)求下列信号的二维傅里叶变换：

(i) $x [ m , n ] = \delta [ m - 1 ] \delta [ n + 4 ]$

(ii) $x [ m , n ] = \Big ( \frac { 1 } { 2 } \Big ) ^ { n - m } u \big [ n - 2 \big ] u \big [ - m \big ]$

(iii) $x \big [ m ,

n \big ] = \bigg ( \frac { 1 } { 2 } \bigg ) ^ { n } \cos \big ( 2 \pi m / 3 \big ) u \big [ n \big ]$

$x [ m , n ] = { \binom { 1 } { 0 } } \cdot \sharp < m < 2$ 和 $- 4 < n < 4$ (iv)

(v) $\begin{array} { l } { \displaystyle { \alpha [ m , n ] = \binom { 1 } { 0 , } } } \end{array}$ −2 + n <m <2 + n 和 $- 4 < n < 4$ 其他

$$
( \mathrm { \bf ~ v i } ) \quad x \big [ m , n \big ] = \sin \biggr ( \frac { \pi n } { 3 } + \frac { 2 \pi m } { 5 } \biggl )
$$

(d) 已知信号 ${ \pmb x } [ { \pmb m } , { \pmb n } ]$ 的傅里叶变换为

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega _ { 1 } } , \mathrm { e } ^ { \mathrm { j } \omega _ { 2 } } ) = \left\{ \begin{array} { l l } { 1 ,

\mathrm { e } ^ { \mathrm { j } \omega _ { 2 } } ) = \left\{ \begin{array} { l l } { 1 , } & { 0 < | \omega _ { 1 } | \leqslant \pi / 4 \ Z \ \& \ 0 < | \omega _ { 2 } | \leqslant \pi / 2 } \\
 { 0 , } & { \pi / 4 < | \omega _ { 1 } | < \pi \ Z \ \pi / 2 < | \omega _ { 2 } | < \pi } \end{array} \right.
$$

求 ${ \pmb x } [ m , n ]$ 0

(e) 设 ${ \pmb x } [ { \pmb m } , { \pmb n } ]$ 和 $\pmb { h } [ \pmb { m } , \pmb { n } ]$ 是两个信号，它们的二维傅里叶变换分别为 $X ( \mathrm { ~ e } ^ { \mathrm { i } \omega _ { 1 } } , \mathrm { ~ e } ^ { \mathrm { i } \omega _ { 2 } } )$ 和 $H ( \mathrm { \mathbf { e } } ^ { \mathrm { i } \omega _ { 1 } } ,

\mathrm { \mathbf { e } } ^ { \mathrm { i } \omega _ { 2 } } )$ 试用 $X ( \mathrm { e } ^ { \mathrm { i } \omega _ { 1 } } , \mathrm { e } ^ { \mathrm { i } \omega _ { 2 } } )$ 和 $H ( \mathrm { { e } } ^ { \mathrm { i } \omega _ { 1 } } , \mathrm { { e } } ^ { \mathrm { { i } } \omega _ { 2 } } )$ 表示下列信号的傅里叶变换式：

(i) $x [ m , n ] \mathrm { e } ^ { \dot { \mu } \omega _ { 1 } m } \mathrm { e } ^ { \dot { \mu } \omega _ { 2 } n }$

$\gamma [ m , n ] = { \binom { x [ k , r ] } { 0 , } }$ ，若 $m = 2 k$ 且 $\scriptstyle n = 3 r$ (ii)若m不是2的倍数，或n不是3的倍数

(iii) $y [ m , n ] = x [ m , n ] h [ m , n ]$

---

## 第 294 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega ) = | X ( \mathrm { j } \omega ) | \mathrm { e } ^ { \mathrm { j } \pm X ( \mathrm { j } \omega ) }\tag{6.1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 1 + \frac { 1 } { 2 } \cos ( 2 \pi t + \phi _ { 1 } ) + \cos ( 4 \pi t + \phi _ { 2 } ) + \frac { 2 } { 3 } \cos ( 6 \pi t + \phi _ { 3 } )\tag{6.3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | \mathrm { e } ^ { \mathrm { j } \ll X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{6.2}
$$

第6章 信号与系统的时域和频域特性

6.0 引言

对于一个线性时不变系统来说，除了通过卷积的时域特性外，利用系统频率响应的频域特性是另一种可供选择的表示方法。在线性时不变系统分析中，由于时域中的微分(差分)方程和卷积运算在频域都变成了代数运算，所以利用频域往往特别方便。再说像频率选择性滤波这样一些概念在频域是很容易而目能很直接地被想象到的。然而，在系统设计中，对频域和时域的要求一般都有一些考虑。例如，正如在例4.18和例5.12的一些简单讨论，本章将要详细说明，在一个频率选择性滤波器的单位冲激响应上存在的显著振荡特性可能是我们不希望的，因此需要在一个滤波器的频率选择性上做些牺牲，以满足在单位冲激响应上所要求的容限。

在实际中，类似这样的情况是一个普遍规律，而不是一种个别的例外。因为，在大量的应用中，对于一个系统，既从频域又从时域方面提出或限定了一定的特性要求，而往往这些又是互相矛盾的要求。所以，在系统设计和分析中，将时域特性与频域特性联系起来并给以权衡考虑是很必要的。介绍这些方面的问题和关系就是本章的主题。

6.1 傅里叶变换的模和相位表示

正如前几章讨论过的，一般来说，傅里叶变换是复数值的，并且可以用它的实部和虚部，或者用它的模和相位来表示。连续时间傅里叶变换 $X ( \mathrm { j } \omega )$ 的模-相表示是

$$
X ( \mathrm { j } \omega ) = | X ( \mathrm { j } \omega ) | \mathrm { e } ^ { \mathrm { j } \pm X ( \mathrm { j } \omega ) }\tag{6.

1}
$$

类似地，离散时间傅里叶变换 $X ( \mathrm { { e } ^ { j \omega } ) }$ 的模-相表示是

$$
X ( \mathrm { e } ^ { \mathrm { j } \omega } ) = | X ( \mathrm { e } ^ { \mathrm { j } \omega } ) | \mathrm { e } ^ { \mathrm { j } \ll X ( \mathrm { e } ^ { \mathrm { j } \omega } ) }\tag{6.2}
$$

下面在叙述和说明有关模-相表示的几个问题上，大多数都集中在连续时间情况来讨论，但是这些基本要点对离散时间系统都是同样适用的。

从傅里叶变换综合公式(4.8)来看， $X ( \mathrm { j } \omega )$ 本身就可以看成信号 ${ \pmb x } ( t )$ 的一种分解，即把信号${ \boldsymbol { \mathscr { x } } } ( t )$ 分解成不同频率的复指数之“和”。事实上，正如4.3.

事实上，正如4.3.7节讨论过的， $\mid X ( \mathrm { j } \omega ) \mid ^ { 2 }$ 可以看成${ \pmb x } ( t )$ 的能谱密度；这就是说， $\mid X ( \mathrm { \ j } \omega ) \mid ^ { 2 } \mathrm { d } \omega / 2 \pi \overline { { \mathsf { A } } }$ 了以认为是信号 ${ \boldsymbol { x } } ( t )$ 中位于频率由 $\pmb { \omega }$ 到 ${ \pmb { \omega } } + \mathrm { d } { \pmb { \omega } }$ 之间这样一个无限小的频带内所占有的能量。因此，模 $\mid X ( \mathrm { j } \omega )$ 所描述的是一个信号的基本频率含量，也即给出的是组成 $x ( t )$ 的各复指数信号相对振幅的信息。例如，如果在频率为零附近一个小的频带范围以外 $\mid X ( \mathrm { j } \omega ) \mid = 0$ ，那么 ${ \boldsymbol { x } } ( t )$ 所呈现的仅是相当低的频率振荡。

另一方面，相位角 $X ( \mathrm { j } \omega )$ 不影响各个频率分量的大小，但提供的是有关这些复指数信号的相对相位信息。由文 $X ( \mathrm { j } \omega )$ 所代表的相位关系对信号 $x ( t )$ 的本质属性有显著的影响，因此一般包含了信号的大量信息。尤其是，依赖于什么样的相位函数，即使模函数保持不变也能得出看上去很不相同的信号。例如，再来考虑图3.3所表明的例子。这时，一艘船遭遇到三种波串叠加后的波浪袭击，其中每一种都可以模拟为一个正弦信号。在这些正弦波的幅度保持不变的条件，根据它们的相对相位关系，其和的大小可能很小或者很大。因此，对于这艘船来说，相位的寓意就常明显了。

因此，对于这艘船来说，相位的寓意就常明显了。作为相位影响的另一个例子，考虑下面的信号：

$$
x ( t ) = 1 + \frac { 1 } { 2 } \cos ( 2 \pi t + \phi _ { 1 } ) + \cos ( 4 \pi t + \phi _ { 2 } ) + \frac { 2 } { 3 } \cos ( 6 \pi t + \phi _ { 3 } )\tag{6.3}
$$

图3.4 曾示出过该信号 ${ \boldsymbol { x } } ( t )$ 在 $\phi _ { 1 } = \phi _ { 2 } = \phi _ { 3 } = 0$ 时的情况。在图6.1中，分别选择了另外几个不同的相位关系，画出了各个相位情况下的 $\boldsymbol { x } ( t )$ 。该图说明，不同的相对相位关系使得到的信号很不相同。

---

## 第 295 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathcal { F } \{ \boldsymbol { x } ( - t ) \} = X ( - \mathrm { j } \omega ) = \big | X ( \mathrm { j } \omega ) \big | \mathrm { e } ^ { - \mathrm { j } \mathcal { Z } X ( \mathrm { j } \omega ) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 6.1 选择不同的 $\phi _ { 1 }$ ， $\phi _ { 2 }$ 和 $\phi _ { 3 }$ ，由式(6.

sk, z-l.pdf: 图 6.1 选择不同的 $\phi _ { 1 }$ ， $\phi _ { 2 }$ 和 $\phi _ { 3 }$ ，由式(6.3)给出的信号 $\begin{array} { r } { \mathbf { \sigma } _ { \mathbf { \sigma } } ( t ) \mathbf { \sigma } _ { \circ } ( \mathbf { a } ) \mathbf { \sigma } \phi _ { 1 } = \phi _ { 2 } = \phi _ { 3 } = \mathbf { 0 } ; } \end{array}$ ( b) φ1 = 4 rad , φ2 = 8 rad , φ₃ = 1 2 rad ;

} \end{array}$ ( b) φ1 = 4 rad , φ2 = 8 rad , φ₃ = 1 2 rad ; (c) φ1 = 6 rad , $\phi _ { 2 } ~ =$ −2.7 rad,φ3 = 0.93 rad;(d) φ1 = 1. 2 rad,φ2 = 4. 1 rad,φ3 = − 7.02 rad
Context: 这就是说，一个倒过来放的句子其频谱的模函数与原句子的模函数是一样的，而相位函数则反相。显然，这样的相位变化对录制信号的可理解性会有很大的影响。

显然，这样的相位变化对录制信号的可理解性会有很大的影响。 说明相位重要性及其影响的第二个例子是在研究图像信号时发现的。第3章已简要介绍了一些，一幅黑白照片可以认为是一个具有两个独立变量的信号 $x \left( t _ { 1 } ,

\ t _ { 2 } \right)$ ，其中 $\pmb { t } _ { 1 }$ 表示照片上一个点的水平坐标， $t _ { 2 }$ 是它的垂直坐标，而 $x \left( \mathbf { \ } t _ { 1 } \mathrm { ~ , ~ } t _ { 2 } \right)$ 代表在点 $\left( \boldsymbol { t } _ { 1 } , \ \boldsymbol { t } _ { 2 } \right)$ 上图像的亮度。这幅图像的傅里叶变换 $X ( \mathrm { j } \omega _ { 1 } ,

这幅图像的傅里叶变换 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 代表了将图像信号分解成形为 $\mathb

一般来说，X(iω)的相位函数的变化会导致信号x(t)时域特性的改变。在某些情况下，相位失真可能很重要，而在另一些情况下，也可能不重要。例如，听觉系统一个众所周知的特性是对相位相对不灵敏，具体而言，如果某个元音信号的傅里叶变换受到一些失真，而使相位发生变化，但模没有改变，这样虽然在时域中的波形看起来可能会有很大的不同，但这一影响在感觉上是可忽略的。尽管那些影响单个音调信号的轻微相位失真不会导致对整个语音信号的可理解性，但是语言上严重的相位失真肯定就不是那样了。作为一个极端的例子，若x(t)是录制在磁带上的一句话，那么x(-t)就代表把这个句子倒过来放。根据表4.

根据表4.1，假设x(t)是实值信号，那么x(-t)的频谱是

$$
\mathcal { F } \{ \boldsymbol { x } ( - t ) \} = X ( - \mathrm { j } \omega ) = \big | X ( \mathrm { j } \omega ) \big | \mathrm { e } ^ { - \mathrm { j } \mathcal { Z } X ( \mathrm { j } \omega ) }
$$

这就是说，一个倒过来放的句子其频谱的模函数与原句子的模函数是一样的，而相位函数则反相。显然，这样的相位变化对录制信号的可理解性会有很大的影响。

图 6.1 选择不同的 $\phi _ { 1 }$ ， $\phi _ { 2 }$ 和 $\phi _ { 3 }$ ，由式(6.3)给出的信号 $\begin{array} { r } { \mathbf { \sigma } _ { \mathbf { \sigma } } ( t ) \mathbf { \sigma } _ { \circ } ( \mathbf { a } ) \mathbf { \sigma } \phi _ { 1 } = \phi _ { 2 } = \phi _ { 3 } = \mathbf { 0 } ;

} \end{array}$ ( b) φ1 = 4 rad , φ2 = 8 rad , φ₃ = 1 2 rad ; (c) φ1 = 6 rad , $\phi _ { 2 } ~ =$ −2.7 rad,φ3 = 0.93 rad;(d) φ1 = 1. 2 rad,φ2 = 4. 1 rad,φ3 = − 7.02 rad

说明相位重要性及其影响的第二个例子是在研究图像信号时发现的。第3章已简要介绍了一些，一幅黑白照片可以认为是一个具有两个独立变量的信号 $x \left( t _ { 1 } , \ t _ { 2 } \right)$ ，其中 $\pmb { t } _ { 1 }$ 表示照片上一个点的水平坐标， $t _ { 2 }$ 是它的垂直坐标，而 $x \left( \mathbf { \ } t _ { 1 } \mathrm { ~ , ~ } t _ { 2 } \right)$ 代表在点 $\left( \boldsymbol { t } _ { 1 } , \ \boldsymbol { t } _ { 2 } \right)$ 上图像的亮度。

\ \boldsymbol { t } _ { 2 } \right)$ 上图像的亮度。这幅图像的傅里叶变换 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 代表了将图像信号分解成形为 $\mathbf { e } ^ { \mathrm { i } \omega _ { 1 } \varepsilon _ { \nu } } \mathbf { e } ^ { \mathrm { i } \omega _ { 2 } \varepsilon _ { 2 } }$ 这样的复指数信号的组合，这两个复指数信号体现了 $x \left( t _ { 1 } , \mathbf { } _ { t _ { 2 } } \right)$ 在两个坐标方向的每一个方向上，以不同的频率所呈现的空间变化。有关二维傅里叶分析的若干基本知识在习题4.53和习题5.56中均介绍过。

看一幅图像最重要的信息是图像边缘和那些高对比度的区域。

53和习题5.56中均介绍过。

看一幅图像最重要的信息是图像边缘和那些高对比度的区域。从直观上看，在一幅图像上最大和最小强度的地方就是这些不同频率的复指数信号发生同相位的地方。因此，可以想到一幅图像的傅里叶变换的相位包含了图像中的大部分信息，尤其是关于边缘方面的信息。为了证实这一点，现将图1.4的照片重新印在图6.2(a)中，图6.2(b)是图6.2(a)所示照片的二维傅里叶变换的模，图中水平坐标是ω1，垂直坐标是ω2，在图中 ${ \pmb \omega } _ { 1 }$ $\pmb { \omega } _ { 2 }$ $\mathbf { \Psi } ( \pmb { \omega } _ { 1 } , \pmb { \omega } _ { 2 } )$ 这一点的亮度正比于图6.2(a)照片的傅里叶变换 $X ( \mathrm { j } \omega _ { 1 } ,

2(a)照片的傅里叶变换 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 的模 $\mid X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 1的大小。类似地，图6.2(c)画出的则是$X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 的相位。现在取图6.2(b)的模特性，而把相位特性人为地全部置于零相位，利用这组模-相特性求逆变换而得到的结果就是图6.2(d)。图6.2(e)则正相反，是保持原相位特性不变，即图6.2(c)，而置 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 的模全都为1时所得到的逆变换结果。最后，图6.2(f)则是用图6.2(c)的相位特性，而用另一幅完全不同的照片「见图6.

最后，图6.2(f)则是用图6.2(c)的相位特性，而用另一幅完全不同的照片「见图6.2(g)的傅里叶变换的模特性，经逆变换后得到的一幅照片！这几张图清楚地说明了相位在图像的表示中多么重要。

---

## 第 296 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (d)
Context: f2917dd678dbecf128d560d43d2b953d525be5f0e4071db.jpg) (a) (b) (c) (d) (e) (f) ![](images/part02_8f96e6029b8cb05d2038b3dba59d3bfb2e

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (f)
Context: 48ccf672556ac0dbebb858a6f091405872c0b1a1ee62642.jpg) (c) (d) (e) (f) (g) 图6.2 (a)示于图1.4的照片；(b)图(a)二维傅里叶变换的模；(c)图(a)傅里叶变换的相位；(d)傅里叶变换的模与图(b)相同，而相位为零的照片；(e)傅里叶变换的模为1，相位与图(c)相同的照片；(f)相位与图(c)相同，模为图(g)照片的傅里叶变换的模所得的照片 ## 6.2

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (g) 图6.2 (a)示于图1.4的照片；(b)图(a)二维傅里叶变换的模；(c)图(a)傅里叶变换的相位；(d)傅里叶变换的模与图(b)相同，而相位

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: { 1 } , \mathrm { j } \omega _ { 2 } )$ 的模全都为1时所得到的逆变换结果。最后，图6.2(f)则是用图6.2(c)的相位特性，而用另一幅完全不同的照片「见图6.2(g)的傅里叶变换的模特性，经逆变换后得到的一幅照片！这几张图清楚地说明了相位在图像的表示中多么重要。 (a) (b) (c) (d) ![](images/part02_b0a8df452bf6cd8e64f0bdf6a40c50d484

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (e)
Context: c632df066d3d73a0d303ee0fefc55fed59d1f08190955ff.jpg) (b) (c) (d) (e) (f) (g) 图6.2 (a)示于图1.4的照片；(b)图(a)二维傅里叶变换的模；(c)图(a)傅里叶变换的相位；

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 零相位，利用这组模-相特性求逆变换而得到的结果就是图6.2(d)。图6.2(e)则正相反，是保持原相位特性不变，即图6.2(c)，而置 $X ( \mathrm { j } \omega _ { 1 } , \mathrm { j } \omega _ { 2 } )$ 的模全都为1时所得到的逆变换结果。最后，图6.2(f)则是用图6.2(c)的相位特性，而用另一幅完全不同的照片「见图6.2(g)的傅里叶变换的模特性，经逆变换后得到的一幅照片！这几张图清楚地说明了相位在图像的表示中多么重要。 (a) (b) (c) !

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 片「见图6.2(g)的傅里叶变换的模特性，经逆变换后得到的一幅照片！这几张图清楚地说明了相位在图像的表示中多么重要。 (a) (b) (c) (d) (e) ![](images/part02_28b896923842ee2f521b8ad6ad0098394e

叶变换的模；(c)图(a)傅里叶变换的相位；(d)傅里叶变换的模与图(b)相同，而相位为零的照片；(e)傅里叶变换的模为1，相位与图(c)相同的照片；(f)相位与图(c)相同，模为图(g)照片的傅里叶变换的模所得的照片

(c)相同的照片；(f)相位与图(c)相同，模为图(g)照片的傅里叶变换的模所得的照片
Context: 274

[](images/part02_11ae56f7d0da612f9bc482387e75e83f30

(a)

(b)

(c)

(d)

(e)

(f)

(g)
图6.2 (a)示于图1.4的照片；(b)图(a)二维傅里叶变换的模；(c)图(a)傅里叶变换的相位；(d)傅里叶变换的模与图(b)相同，而相位为零的照片；(e)傅里叶变换的模为1，相位与图(c)相同的照片；(f)相位与图(c)相同，模为图(g)照片的傅里叶变换的模所得的照片

---

## 第 297 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t - t _ { 0 } )\tag{6.9}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \left| H ( \mathrm { j } \omega ) \right| = 1 , \langle H ( \mathrm { j } \omega ) = - \omega t _ { 0 } } \end{array}\tag{6.8}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\big | Y ( \mathrm { j } \omega ) \big | = \big | H ( \mathrm { j } \omega ) \big | \big | X ( \mathrm { j } \omega ) \big |\tag{6.5}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.7}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re Y ( \mathrm { j } \omega ) = \Re H ( \mathrm { j } \omega ) + \Re X ( \mathrm { j } \omega )\tag{6.6}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } )\tag{6.4}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) = H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )
$$

6.2 线性时不变系统频率响应的模和相位表示

根据连续时间傅里叶变换的卷积性质，一个线性时不变系统的输入和输出的傅里叶变换$X ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ 是由如下关系联系起来的：

$$
Y ( \mathrm { j } \omega ) = H ( \mathrm { j } \omega ) X ( \mathrm { j } \omega )
$$

其中 $H ( \mathrm { j } \omega )$ 是系统的频率响应，也即系统单位冲激响应的傅里叶变换。

类似地，在离散时间情况下，一个频率响应为 $H ( \mathbf { \vec { e } } ^ { \mathrm { j } \omega } )$ 的线性时不变系统，其输入和输出的傅里叶变换 $X ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 和 $Y ( \mathrm { { e } } ^ { \mathrm { { j } } \omega } )$ 的关系是

$$
Y ( \mathrm { e } ^ { \mathrm { j } \omega } ) = H ( \mathrm { e } ^ { \mathrm { j } \omega } ) X ( \mathrm { e } ^ { \mathrm { j } \omega } )\tag{6.4}
$$

因此，一个线性时不变系统对输入的作用就是改变信号中每一频率分量的复振幅。利用模-相表示来看，就能更详细地明了这个作用的性质。具体而言，在连续时间情况下，

$$
\big | Y ( \mathrm { j } \omega ) \big | = \big | H ( \mathrm { j } \omega ) \big | \big | X ( \mathrm { j } \omega ) \big |\tag{6.

5}
$$

且

$$
\Re Y ( \mathrm { j } \omega ) = \Re H ( \mathrm { j } \omega ) + \Re X ( \mathrm { j } \omega )\tag{6.6}
$$

在离散时间情况下有完全类似的关系。从式(6.5)可见，一个线性时不变系统对输入傅里叶变换模特性的作用就是将其乘以系统频率响应的模，为此， $1 H ( \mathrm { j } \omega ) \mid$ (或 $\mid H ( \mathrm { \bf e } ^ { \mathrm { j } \omega } ) \mid \rangle$ 一般称为系统的增益(gain)。同时，由式(6.6)可见，由线性时不变系统将输入的相位 $X ( \mathrm { j } \omega )$ 变化成在它基础上附加了一个相位 $\sphericalangle H ( \mathrm { j } \omega )$ ，因此 $H ( \mathrm { j } \omega )$ 一般就称为系统的相移(phase shift)。

系统的相移可以改变输入信号中各分量之间的相对相位关系，这样即使系统的增益对所有频率都为常数的情况下，也有可能在输入的时域特性上产生很大的变化。如果，系统对输入的改变是以一种有意义的方式进行的，那么这种在模和相位上的变化可能都是我们所希望的；否则，就是不希望有的。在后一种情况下，式(6.5)和式(6.6)的影响一般称为幅度和相位失真(distortion)。下面将给出几个概念和方法，以便更完整地了解这些影响。

6.2.1 线性与非线性相位

当相移是ω的线性函数时，相移在时域中的作用就有一个非常直接的解释。考虑频率响应为

$$
H ( \mathrm { j } \omega ) = \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.

考虑频率响应为

$$
H ( \mathrm { j } \omega ) = \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.7}
$$

的连续时间线性时不变系统，它有单位增益和线性相位，即

$$
\begin{array} { r } { \left| H ( \mathrm { j } \omega ) \right| = 1 , \langle H ( \mathrm { j } \omega ) = - \omega t _ { 0 } } \end{array}\tag{6.8}
$$

如同在例4.15中所指出的，具有这种频率响应特性的系统所产生的输出就是输入的时移，即

$$
y ( t ) = x ( t - t _ { 0 } )\tag{6.9}
$$

在离散时间情况下，当线性相位的斜率是一个整数时，其产生的效果与连续时间情况下是类似的。具体而言，由例5.

具体而言，由例5.11可知，具有线性相位函数 $- \omega n _ { 0 }$ 的频率响应 $\mathrm { ~ e ~ } ^ { - \mathrm { j } \omega n _ { \circ } }$ 的线性时不变系统所产生的输出就是输入的简单移位，即 $\begin{array} { r } { y \big [ { n } \big ] = x \big [ { n } - { n } _ { 0 } \big ] , } \end{array}$ 。因此，具有整数斜率的线性相位就相应于 $\dot { \mathbf { \theta } } _ { \mathbf { \pmb { x } } } [ \mathbf { \theta } _ { \pmb { n } } ]$ 一个整数样本的移位。当相位特性的斜率不是一个整数时，其在时域中的效果就要稍微更复杂一些，这个留待7.5节讨论。大致说来，这一效果是序列值包络的时移，但这些序列值本身可能要改变。

5节讨论。大致说来，这一效果是序列值包络的时移，但这些序列值本身可能要改变。

虽然线性相移对一个信号产生的变化是很简单并很容易理解和想象的，但是如果输入信号受到的是一个 $\pmb { \omega }$ 的非线性函数的相移，那么在输入中各不同频率的复指数分量都将以某种方式移位，从而在它们的相对相位上发生变化。当这些复指数再次叠加在一起时，就会得到一个看起来与输入信号有很大不同的信号。这一点将以连续时间情况为例，用图6.3给予说明。

---

## 第 298 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { 3 } ( \mathrm { j } \omega ) = H _ { 2 } ( \mathrm { j } \omega ) \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { 2 } \left( \mathrm { j } \omega \right) = \mathrm { e } ^ { \mathrm { j } \pm H _ { 2 } \left( \mathrm { j } \omega \right) }\tag{6.10}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: a )$ 再附加一个线性相移项，即 $$ H _ { 3 } ( \mathrm { j } \omega ) = H _ { 2 } ( \mathrm { j } \omega ) \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.11} $$ (b) 图6.3（a)作为输入加到几个频率响应模为1的系统上的信号；(b)具有线性相位的系统的响应；(c)具有非线性相位的系统的响应；

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { 3 } ( \mathrm { j } \omega ) = H _ { 2 } ( \mathrm { j } \omega ) \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.3（a)作为输入加到几个频率响应模为1的系统上的信号；(b)具有线性相位的系统的响应；(c)具有非线性相位的系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个线性相移项的系统响应
Context: 因此，图6.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.11} $$ (b) 图6.3（a)作为输入加到几个频率响应模为1的系统上的信号；(b)具有线性相位的系统的响应；(c)具有非线性相位的系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个线性相移项的系统响应 因此，图6.3(d)的输出也可看成 $H _ { 2 } ( \mathrm { j } \omega )$ 系统的输

[图像描述] part02_a7f533d87f82fc10df60fe83143215fedef0ffaa62f5e6aefeab1b9c12af2660.jpg

钟形脉冲(a)，t=0处单峰、两侧快速衰减。

[图像描述] part02_fe8a1015b5ec981e056b18d0e1b5d178e83404e9d24406fb37a9a375d4921a05.jpg

冲激响应h(t)，先正峰后大负谷，再缓慢从负值趋于零。

3(d)的输出也可看成 $H _ { 2 } ( \mathrm { j } \omega )$ 系统的输出再级联一个时移系统，所以图6.3(c)和图6.3(d)的波形就是通过一个单一的时移联系起来的。

在图6.3(a)中画出了一个信号，该信号作为输入分别加到三个不同的系统上。图6.3(b)表示的是当系统频率响应具有 $H _ { 1 } ( \mathrm { j } \omega ) = \mathrm { e } ^ { - \mathrm { j } \omega \varepsilon _ { 0 } }$ 时的输出，它就等于输入延时 $t _ { 0 }$ 秒。图6.3(c)展示的是系统的增益为1，具有非线性相位特性的系统输出，也即

$$
H _ { 2 } \left( \mathrm { j } \omega \right) = \mathrm { e } ^ { \mathrm { j } \pm H _ { 2 } \left( \mathrm { j } \omega \right) }\tag{6.10}
$$

其中文 $H _ { 2 } ( \mathrm { j } \omega )$ 是ω的非线性函数。图6.

10}
$$

其中文 $H _ { 2 } ( \mathrm { j } \omega )$ 是ω的非线性函数。图6.3(d)是另一个具有非线性相移的系统的输出，这时的频率响应的相移是 $H _ { 2 } ( \mathrm { j } \omega )$ 再附加一个线性相移项，即

$$
H _ { 3 } ( \mathrm { j } \omega ) = H _ { 2 } ( \mathrm { j } \omega ) \mathrm { e } ^ { - \mathrm { j } \omega t _ { 0 } }\tag{6.11}
$$



(b)



图6.3（a)作为输入加到几个频率响应模为1的系统上的信号；(b)具有线性相位的系统的响应；(c)具有非线性相位的系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个线性相移项的系统响应

因此，图6.3(d)的输出也可看成 $H _ { 2 } ( \mathrm { j } \omega )$ 系统的输出再级联一个时移系统，所以图6.3(c)和图6.3(d)的波形就是通过一个单一的时移联系起来的。

图6.

3(c)和图6.3(d)的波形就是通过一个单一的时移联系起来的。

图6.4用以说明在离散时间情况下，线性和非线性相移产生的影响。同样，图6.4(a)是分别加到三个不同的线性时不变系统的输入，这三个系统增益都为1，即 $\vert H (  { \mathbf { e } } ^ { \mathrm { j } \omega } ) \vert = 1$ 。图6.4其余部分都是相应的输出信号。图6.4(b)是系统具有线性相位，且斜率为-5的系统输出，所以输出就等于输入时延 $5 \textdegree$ 与图6.4(c)和图6.4(d)有关的系统相移都是非线性的，但是这两个相位函数之差是一个具有整数斜率的线性相移，所以图6.4(c)和图6.4(d)的信号就是通过一个时移联系起来的。

应该提及的是，在图6.3和图6.4所举的例子中考虑的系统都具有单位增益，这样输入信号傅里叶变换的模通过这些系统时都没有改变。

4所举的例子中考虑的系统都具有单位增益，这样输入信号傅里叶变换的模通过这些系统时都没有改变。为此，这样的系统一般称为全通(all-pass)系统。一个全通系统的特性是完全由它的相位特性决定的。当然，一般的线性时不变系统$H ( \mathrm { j } \omega )$ 或 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ 既会在幅度上(通过增益 ${ | H ( \mathrm { j } \omega ) }$ 或 $\{ H ( { \bf \vec { e } } ^ { \dot { \tilde { \mu } } \omega } ) \mid \}$ ，也会在相位上(可能线性或不是线性的)给予影响。

---

## 第 299 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tau ( \omega ) = - \frac { \mathrm { d } } { \mathrm { d } \omega } \{ \llangle H ( \mathrm { j } \omega ) \}\tag{6.14}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \prod _ { i = 1 } ^ { 3 } H _ { i } ( \mathrm { j } \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( \mathrm { j } \omega ) \simeq X ( \mathrm { j } \omega ) | H ( \mathrm { j } \omega ) | \mathrm { e } ^ { - \mathrm { j } \phi } \mathrm { e } ^ { - \mathrm { j } \omega \alpha }\tag{6.13}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.4 （a)作为输入加到几个频率响应模为1的系统上的信号；(b)斜率为-5的线性相位系统的响应；(c)非线性相位系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个具有整数斜率的线性相移项的系统响应
Context: 6.2.2 群时延

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { \dot { \tilde { \mu } } \omega } ) \mid \}$ ，也会在相位上(可能线性或不是线性的)给予影响。 图6.4 （a)作为输入加到几个频率响应模为1的系统上的信号；(b)斜率为-5的线性相位系统的响应；(c)非线性相位系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个具有整数斜率的线性相移项的系统响应 ## 6.2.2 群时延 如同6.2.1节讨论过的，具有线性相位特性的系统有一个特别简单的意义，这就

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re H ( \mathrm { j } \omega ) \simeq - \phi - \omega \alpha\tag{6.12}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: omega } )$ 既会在幅度上(通过增益 ${ | H ( \mathrm { j } \omega ) }$ 或 $\{ H ( { \bf \vec { e } } ^ { \dot { \tilde { \mu } } \omega } ) \mid \}$ ，也会在相位上(可能线性或不是线性的)给予影响。 图6.4 （a)作为输入加到几个频率响应模为1的系统上的信号；(b)斜率为-5的线性相位系统的响应；(c)非线性相位系统的响应；(d)相位

[图像描述] part02_add6d5ee653afd9cd37a6d5fb60e895d62e2ac40410bac5ac7547ce74ad3c05a.jpg

离散序列(a)，n=0附近高低递减的竖杆簇。

[图像描述] part02_cb2ec3715c3ac722c70bbf743b4bc7e9febaac91e3fca67b4f1e4f470de645d1.jpg

离散序列(c)，n=0右侧为递减正竖杆、左侧为负竖杆。

[图像描述] part02_f725c3a3f20aa747a05a691929058c264411f3eae3372bab177222b276ad5417.jpg

离散序列(b)，n=5附近几根高低不等竖杆。

图6.4 （a)作为输入加到几个频率响应模为1的系统上的信号；(b)斜率为-5的线性相位系统的响应；(c)非线性相位系统的响应；(d)相位特性为(c)的系统的非线性相位外加一个具有整数斜率的线性相移项的系统响应

6.2.2 群时延

如同6.2.1节讨论过的，具有线性相位特性的系统有一个特别简单的意义，这就是时移。事实上，根据式(6.8)和式(6.9)，相位特性的斜率就是时移的大小。也就是说，在连续时间情况下，若 $H ( \mathrm { j } \omega ) = - \omega t _ { 0 }$ ，那么系统给出的时移就是 $- \mathrm { \Delta } t _ { 0 }$ ，或者等效地说延时 $t _ { 0 }$ 。

类似地，在离散时间情况下， $H ( { \mathrm { e } } ^ { { \mathrm { i } } \omega } ) = - \omega n _ { 0 }$ 就对应于一个 $\scriptstyle n _ { 0 }$ 的时延。

时延的概念能够很自然地直接推广到包括非线性相位特性的情况。设想想要检查一个连续时间线性时不变系统的相位对于一个窄带输入信号所产生的效果，该窄带输入 ${ \pmb x } ( { \pmb t } )$ 的傅里叶变换在以 ${ \pmb { \omega } } = { \pmb { \omega } } _ { 0 }$ 为中心的一个很小的频率范围以外都是零或非常小 $\bullet _ { \circ }$ 将这一频带取得很小，就可以将该系统的相位特性在这个频带内准确地用线性关系来近似，即

$$
\Re H ( \mathrm { j } \omega ) \simeq - \phi - \omega \alpha\tag{6.

12}
$$

这样就有

$$
Y ( \mathrm { j } \omega ) \simeq X ( \mathrm { j } \omega ) | H ( \mathrm { j } \omega ) | \mathrm { e } ^ { - \mathrm { j } \phi } \mathrm { e } ^ { - \mathrm { j } \omega \alpha }\tag{6.13}
$$

因此，这个系统对于窄带输入信号傅里叶变换的近似效果就由如下部分组成：对应于 $\mid H ( \mathrm { j } \omega )$ 1的幅度成形部分，乘以一个总的恒定复数因子 $\mathbf { e } ^ { - \mathrm { j } \phi }$ 以及对应于延时α秒的线性相移项 $\mathbf { e } ^ { - \mathrm { j } \omega \alpha }$ 。这个时延称为在 $\mathbf { \omega } _ { \omega } = \mathbf { \omega } _ { \omega _ { 0 } }$ 的群时延(group delay)，因为它代表了以 $\pmb { \omega } = \pmb { \omega } _ { 0 }$ 为中心一个很小的频带或很少的一组频率上所受到的有效公共时延。

在每个频率上的群时延就等于在那个频率上相位特性斜率的负值，即群时延定义为

$$
\tau ( \omega ) = - \frac { \mathrm { d } } { \mathrm { d } \omega } \{ \llangle H ( \mathrm { j } \omega ) \}\tag{6.14}
$$

群时延的概念也可直接用到离散时间系统中。下面的例子将说明非线性群时延对一个信号的影响。

例6.1 考虑一个全通系统的单位冲激响应，该系统的群时延是频率的函数。本例所用系统的频率响应 $H ( \mathrm { j } \omega )$ 由三个因式的乘积构成，即

$$
H ( \mathrm { j } \omega ) = \prod _ { i = 1 } ^ { 3 } H _ { i } ( \mathrm { j } \omega )
$$

---

## 第 300 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { f _ { 1 } \simeq 5 0 \ : \mathrm { H z } } \\
 { f _ { 2 } \simeq 1 5 0 \ : \mathrm { H z } } \\
 { f _ { 3 } \simeq 3 0 0 \ : \mathrm { H z } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re H ( \mathrm { j } \omega ) = \sum _ { i = 1 } ^ { 3 } \Re H _ { i } ( \mathrm { j } \omega )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l } & { H _ { i } ( \mathrm { j } \omega ) = \displaystyle \frac { 1 + \left( \mathrm { j } \omega / \omega _ { i } \right) ^ { 2 } - 2 \mathrm { j } \zeta _ { i } \left( \omega / \omega _ { i } \right) } { 1 + \left( \mathrm { j } \omega / \omega _ { i } \right) ^ { 2 } + 2 \mathrm { j } \zeta _ { i } \left( \omega / \omega _ { i } \right) } } \\ & { \left\{ \begin{array} { l l } { \omega _ { \mathrm { 1 } } = 3 1 \mathrm { S ~ r a d / s } , \quad } & { \zeta _ { \mathrm {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tau ( \omega ) = - \frac { \mathrm { d } } { \mathrm { d } \omega } \{ \llangle \lbrack { H ( \mathrm { j } \omega ) } \rbrack \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\ll H _ { i } ( \mathrm { j } \omega ) = - 2 \arctan \left[ \frac { 2 \zeta _ { i } \left( \omega / \omega _ { i } \right) } { 1 - \left( \omega / \omega _ { i } \right) ^ { 2 } } \right]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\big | H \big ( \mathrm { j } \omega \big ) \big | = 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { i } = 2 \pi f _ { i }
$$

其中，

$$
\begin{array} { r l } & { H _ { i } ( \mathrm { j } \omega ) = \displaystyle \frac { 1 + \left( \mathrm { j } \omega / \omega _ { i } \right) ^ { 2 } - 2 \mathrm { j } \zeta _ { i } \left( \omega / \omega _ { i } \right) } { 1 + \left( \mathrm { j } \omega / \omega _ { i } \right) ^ { 2 } + 2 \mathrm { j } \zeta _ { i } \left( \omega / \omega _ { i } \right) } } \\
 & { \left\{ \begin{array} { l l } { \omega _ { \mathrm { 1 } } = 3 1 \mathrm { S ~ r a d / s } , \quad } & { \zeta _ { \mathrm { 1 } } = 0 . 0 6 6 } \\
 { \omega _ { \mathrm { 2 } } = 9 4 3 \mathrm { r a d / s } , \quad } & { \zeta _ { \mathrm { 2 } } = 0 .

0 3 3 } \\
 { \omega _ { \mathrm { 3 } } = 1 8 8 8 \mathrm { r a d / s } , \quad } & { \zeta _ { \mathrm { 3 } } = 0 . 0 5 8 } \end{array} \right. } \end{array}\tag{6.

0 5 8 } \end{array} \right. } \end{array}\tag{6.15}
$$

将以弧度/秒(rad/s)计的频率 $\omega _ { i }$ 用以赫兹(Hz)计的频率 $f _ { i }$ 来表示，通常较为有利，即

$$
\omega _ { i } = 2 \pi f _ { i }
$$

这样就有

$$
\begin{array} { l } { f _ { 1 } \simeq 5 0 \ : \mathrm { H z } } \\
 { f _ { 2 } \simeq 1 5 0 \ : \mathrm { H z } } \\
 { f _ { 3 } \simeq 3 0 0 \ : \mathrm { H z } } \end{array}
$$

因为每一 $H _ { i } ( \mathrm { j } \omega )$ 的分子就是对应分母的复数共轭，所以有 $\vert { H _ { i } } ( \mathrm { j } \omega ) \vert = 1$ ，这样就可以得出

$$
\big | H \big ( \mathrm { j } \omega \big ) \big | = 1
$$

每一 $H _ { i } ( \mathrm { j } \omega )$ 的相位由式(6.

15)确定为

$$
\ll H _ { i } ( \mathrm { j } \omega ) = - 2 \arctan \left[ \frac { 2 \zeta _ { i } \left( \omega / \omega _ { i } \right) } { 1 - \left( \omega / \omega _ { i } \right) ^ { 2 } } \right]
$$

和

$$
\Re H ( \mathrm { j } \omega ) = \sum _ { i = 1 } ^ { 3 } \Re H _ { i } ( \mathrm { j } \omega )
$$

如果将文 $H ( \mathrm { j } \omega )$ 的值限制在-π到π之间，就得到所谓主值相位(principal-phase)函数(也就是将相位以2π取模数)，如图6.5(a)所示，图中画出的是相位与以Hz计的频率的关系图。要注意，这个函数包括了在各个频率上的2π大小的几个不连续点，使得该相位函数在这些点上是不可微分的。

要注意，这个函数包括了在各个频率上的2π大小的几个不连续点，使得该相位函数在这些点上是不可微分的。然而，在任何频率上将这个相位值加上或减去任何2π的整倍数，原来的频率响应仍旧未变，因此在主值相位的各个部分适当地加上或减去这样的2π整倍数值，就得到图6.5(b)所示展开的相位特性。作为频率函数的群时延现在就可计算为

$$
\tau ( \omega ) = - \frac { \mathrm { d } } { \mathrm { d } \omega } \{ \llangle \lbrack { H ( \mathrm { j } \omega ) } \rbrack \}
$$

其中文 $[ H ( \mathrm { j } \omega )$ ]代表对应于H(jω)的展开后的相位特性。 $\pmb { \tau } ( \pmb { \omega } )$ 如图6.5(c)所示。由图可以看出，在邻近50 Hz频率处，其延时要比邻近150 Hz或300 Hz 处的频率延时要大。

5(c)所示。由图可以看出，在邻近50 Hz频率处，其延时要比邻近150 Hz或300 Hz 处的频率延时要大。这个非恒定群时延的效果也能够由该线性时不变系统的单位冲激响应[见图6.5(d)]定性地观察到。回想一下， $\mathcal { F } \{ \delta ( t ) \} = 1$ ，因此冲激函数频谱的每一频率分量在时间上是全部对准的，以使各频率分量组合起来可形成一个冲激；当然，这是在时间上高度集中了的。因此该全通系统具有非恒定群时延，所以在输入中的不同频率就被延时了不同的量。这个现象称为弥散(dispersion)。在本例中，群时延在50 Hz处最大，因此可预期单位冲激响应的后面部分就会在接近50Hz的较低频率上振荡。这点在图6.5(d)中显而易见。

例6.

这点在图6.5(d)中显而易见。

例6.2 在评价交换式电信网的传输性能时，非恒定群时延在所考虑的诸因素中是很重要的一种。在涉及横跨美国大陆各地的一项调查中①，AT & T/Bell System发表了各种类别长途电话的群时延特性。图6.6显示了其中两类的研究结果。特别是，图6.6(a)所示的是每一类长途电话群时延的非恒定部分；也即对每一类来说，对所有频率都有一个公共的恒定时延(这就相应于时延特性的最小值)，将这部分从时延特性上减去，将所得到的差示于图6.6(a)中。这样，图6.6(a)中的每一条曲线就代表在每一类里长途电话的各个频率分量所受到的附加时延(超过公共恒定时延的部分)。图中曲线分别为短距离(0\~289.68 km)和中距离(289.

图中曲线分别为短距离(0\~289.68 km)和中距离(289.68 km\~1166.77 km直线)长途电话的结果。由图可见，群时延作为频率的函数在1700Hz最小，并在此点向两边移开都单调增加。

① 见 F. P. Duffy 和 T. W. Thatcher, Jr 所著 Analog Transmission Performance on the Switched Telecommunications Network (Bell System Technical Journal, Vol. 50, no. 4, April, 1971) 。

---

## 第 301 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c)
Context: 。这一点是与图6.6(a)对应的群时延特性相符的。图6.7(b)说明的是对应于中距离长途电话单位冲激响应的同一现象。 (a) (b) (c) 图6.5 例6.1中全通系统的相位，群时延和单位冲激响应。（a)主值相位；(b)展开的相位特性；(c)群时延；(d)单位冲激响应。这些量都是以Hz计的频率绘出的 ![](images/part02_b476306923cce20fc8654e486b07b5260dea191e8fd1ff0b2724

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.5 例6.1中全通系统的相位，群时延和单位冲激响应。（a)主值相位；(b)展开的相位特性；(c)群时延；(d)单位冲激响应。这些量都是以Hz计的频率绘出的
Context: 第6章 信号与系统的时域和频域特性

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 把图 6.6(a)的群时延特性与 AT & T/Bell System 调查报告所报道的频率响应的模特性图 6.6(b)结合起来，就可以得到示于图6.7中的单位冲激响应。图6.7(a)对应于短距离类的单位冲激响应。该响应中的很低和很高频率分量都出现得比中间频率范围内的分量更早。这一点是与图6.6(a)对应的群时延特性相符的。图6.7(b)说明的是对应于中距离长途电话单位冲激响应的同一现象。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: 的频率响应的模特性图 6.6(b)结合起来，就可以得到示于图6.7中的单位冲激响应。图6.7(a)对应于短距离类的单位冲激响应。该响应中的很低和很高频率分量都出现得比中间频率范围内的分量更早。这一点是与图6.6(a)对应的群时延特性相符的。图6.7(b)说明的是对应于中距离长途电话单位冲激响应的同一现象。 (a) (b) (c) 图6.5 例6.1中全通系统的相位，群时延和单位冲激响应。

[图像描述] part02_09da44532df14ac9d2173d0c324a0351c06137e731e0b26dfd5e273b0a2535e4.jpg

频谱曲线，横轴频率0至400，在50、150、250附近有三个峰值。

[图像描述] part02_7ef131a2c69cbe21add6693f3e430da8a7d8b32388e7c49ae278972359dfd6d2.jpg

阻尼振荡响应h[n]，横轴0至0.2，初期剧烈振荡后衰减趋于稳定值。

[图像描述] part02_cd53a7ccd0b5871709d6d923e033ae6caa4c6f8849652a2a28a43c332f2b8976.jpg

幅频曲线（频率0至400Hz），在50、150、300处有深谷。

[图像描述] part02_f1c221486b6e8bd253b4996c9b4e31481076eb77fa05025ec933dad917dcde9a.jpg

幅频曲线（频率0至400），阶梯式下降，在50、150、300处转折。

(a) (b) (c) 图6.5 例6.1中全通系统的相位，群时延和单位冲激响应。（a)主值相位；(b)展开的相位特性；(c)群时延；(d

把图 6.6(a)的群时延特性与 AT & T/Bell System 调查报告所报道的频率响应的模特性图 6.6(b)结合起来，就可以得到示于图6.7中的单位冲激响应。图6.7(a)对应于短距离类的单位冲激响应。该响应中的很低和很高频率分量都出现得比中间频率范围内的分量更早。这一点是与图6.6(a)对应的群时延特性相符的。图6.7(b)说明的是对应于中距离长途电话单位冲激响应的同一现象。

---

## 第 302 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: _7ef131a2c69cbe21add6693f3e430da8a7d8b32388e7c49ae278972359dfd6d2.jpg) 图6.5 例6.1中全通系统的相位，群时延和单位冲激响应。（a)主值相位；(b)展开的相位特性；(c)群时延；(d)单位冲激响应。这些量都是以Hz计的频率绘出的 (a) (b) 图6.6（a)群时延的非恒定部分；(b)在交换式电信网中短距离和中距离长途电话频率响应的模[引自Duffy和Thatcher的文章]。这些量都是对于频率(Hz)画出的。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图6.7 与图6.6的群时延和模特性有关的单位冲激响应。(a) 对应于短距离类长途电话的单位冲激响应；(b)对应于中距离类长途电话的单位冲激响应
Context: 280

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 279

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.

[图像描述] part02_2b2632df7e65b1c023a3c93421b02a371ba3548bd08fe1c18a40aa415f718887.jpg

幅频曲线（频率0至5000），标注通带、中频带、阻频带分区及-25纵轴。

[图像描述] part02_57fa68a66f85b8815e6a466001baafae77a37f450d0e019de105ee5e5f213756.jpg

阻尼振荡响应曲线，横轴时间0至10ms，振荡衰减趋于零。

[图像描述] part02_b476306923cce20fc8654e486b07b5260dea191e8fd1ff0b272469488a16cee6.jpg

U形曲线图，纵轴0至7000、横轴0至3500，标注阻带与通带区间。

[图像描述] part02_c8285c955c63acc6416b5f0282f238e677d50b787faf296ac2387eb683f24b42.jpg

阻尼振荡响应h[n]，横轴时间0至10ms，初期振荡后衰减。

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.6（a)群时延的非恒定部分；(b)在交换式电信网中短距离和中距离长途电话频率响应的模[引自Duffy和Thatcher的文章]。

这些量都是对于频率(Hz)画出的。另外，在实际中一般频率响应的模都用单位为分贝(dB)的对数标尺作图，即图6.

6(b)中对应于短距离和中距离长途电话频率响应的模画出$2 0 \log _ { 1 0 } | H ( \mathrm { j } \omega ) | _ { \mathrm { ~ o ~ } }$ 对频率响应的模采用对数标尺的问题将在6.2.

这些量都是对于频率(Hz)画出的。另外，在实际中一般频率响应的模都用单位为分贝(dB)的对数标尺作图，即图6.6(b)中对应于短距离和中距离长途电话频率响应的模画出$2 0 \log _ { 1 0 } | H ( \mathrm { j } \omega ) | _ { \mathrm { ~ o ~ } }$ 对频率响应的模采用对数标尺的问题将

2.3节中详细讨论 (a)
Context: 群时延的非恒定部分；(b)在交换式电信网中短距离和中距离长途电话频率响应的模[引自Duffy和Thatcher的文章]。这些量都是对于频率(Hz)画出的。

这些量都是对于频率(Hz)画出的。另外，在实际中一般频率响应的模都用单位为分贝(dB)的对数标尺作图，即图6.

6(b)中对应于短距离和中距离长途电话频率响应的模画出$2 0 \log _ { 1 0 } | H ( \mathrm { j } \omega ) | _ { \mathrm { ~ o ~ } }$ 对频率响应的模采用对数标尺的问题将在6.2.

2.3节中详细讨论 (a) (b) 图6.7 与图6.6的群时延和模特性有关的单位冲激响应。

7 与图6.6的群时延和模特性有关的单位冲激响应。(a) 对应于短距离类长途电话的单位冲激响应；(b)对应于中距离类长途电话的单位冲激响应 ## 6.2.

2.3 对数模和相位图 用极坐标形式来展现连续时间和离散时间傅里叶变换和系统频率响应时，对傅里叶变换的模采用对数尺度往往很方便。这样

[Unsearchable PDF page 302]

---

## 第 303 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.8 一个典型的伯德图(注意， $\pmb { \omega }$ 是用对数坐标画出的)
Context: 在连续时间情况下，应用对数频率坐标有几个优点。例如，它常常可以比线性频率坐标展示宽得多的频率范围。另外，在对数频率坐标上，一种特定的响应曲线的形状不会因频率的加权而改变(见习题6.30)。再者，对于由微分方程描述的连续时间线性时不变系统来说，对数模对于对数频率的近似图往往很容易通过利用渐近线绘出。6.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 对于连续时间系统，采用对数频率坐标也是很通常的，而且是有用的。 $2 0 \log _ { 1 0 } 1 H ( \mathrm { j } \omega )$ 1和$\sphericalangle H ( \mathrm { j } \omega )$ 对于 $\log _ { 1 0 } ( \omega )$ 的图称为伯德图(Bode)。图6.8是一个典型的伯德图例子。应该注意，正如4.3.3节所讨论的，如果 $h ( t )$ 是实函数，那么 $| H ( \mathrm { j } \omega )$ 1是 $\pmb { \omega }$ 的偶函数，而 $\sphericalangle H ( \mathrm { j } \omega )$ 是 $\pmb { \omega }$ 的奇函数。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\log \left| Y ( \mathrm { j } \omega ) \right| = \log \left| H ( \mathrm { j } \omega ) \right| + \log \left| X ( \mathrm { j } \omega ) \right|\tag{6.16}
$$

[图像描述] part02_39150811bd910a80470dd4e117c366e5c2b0981a97953dc2cf21d04312489c98.jpg

相位曲线∠H(jω)，随频率从0陡降至约-90度后平稳。

[图像描述] part02_6115030eccfc6e5e44e258135f210a9de780414e67197b78b2645976ff64a796.jpg

幅频20log|H(jω)|，对数频率至1000，10附近小峰后线性滚降。

6.5节将通过对一阶和二阶连续时间系统建立简单的分段线性近似的伯德图来说明这一点。

由于这个原因，负 $\pmb { \omega }$ 部分的图就是多余的了，它可以立即由正 $\pmb { \omega }$ 部分的图来得到。因此，画出频率响应特性在 $\omega > 0$ 对于 $\log _ { 1 0 } ( \omega )$ 的图就足够了，如图6.8所

6.2.3 对数模和相位图

用极坐标形式来展现连续时间和离散时间傅里叶变换和系统频率响应时，对傅里叶变换的模采用对数尺度往往很方便。这样做的主要原因之一可以由式(6.5)和式(6.6)看出，这两式都将一个线性时不变系统输出的模和相位与输入和频率响应的模和相位联系在一起。可以注意到，相位关系是相加的，而模的关系则涉及 $\mid H ( \mathrm { j } \omega )$ 1和 $\mid X ( \mathrm { j } \omega )$ 1的相乘。因此，如果傅里叶变换的模是在一个对数幅度尺度上展示的，那么式(6.5)就会有一个相加的关系，即

$$
\log \left| Y ( \mathrm { j } \omega ) \right| = \log \left| H ( \mathrm { j } \omega ) \right| + \log \left| X ( \mathrm { j } \omega ) \right|\tag{6.16}
$$

在离散时间情况下也有完全一样的表示式。

16}
$$

在离散时间情况下也有完全一样的表示式。

因此，如果有一幅输入的傅里叶变换和一个线性时不变系统频率响应的对数模和相位图，那么输出的傅里叶变换就可以将两者的对数模图相加，相位图相加来得到。同样，由于线性时不变系统级联的频率响应就是各个频率响应的乘积，因此一个级联系统的总频率响应的对数模和相位图就可以分别将相应的各部分系统的图相加而求得。另外，在一个对数标尺上展现傅里叶变换的模还能在一个较宽的动态范围上将细节显示出来。例如，在线性标尺上，具有很大衰减的频率选择性滤波器阻带内的模特性细节一般是不明显的，而在一个对数标尺上它就非常明显。

一般所采用的对数标尺是以 $2 0 \log _ { 1 0 }$ 为单位的，称为分贝①(decibels，缩写为dB)。因此，0dB就对应于频率响应的模等于1，20 dB就对应于10倍的增益，-20dB相应于衰减0.1，等等。另外，6dB就近似地对应于2倍增益，记住这个值通常很有用。

对于连续时间系统，采用对数频率坐标也是很通常的，而且是有用的。 $2 0 \log _ { 1 0 } 1 H ( \mathrm { j } \omega )$ 1和$\sphericalangle H ( \mathrm { j } \omega )$ 对于 $\log _ { 1 0 } ( \omega )$ 的图称为伯德图(Bode)。图6.8是一个典型的伯德图例子。应该注意，正如4.3.

图6.8是一个典型的伯德图例子。应该注意，正如4.3.3节所讨论的，如果 $h ( t )$ 是实函数，那么 $| H ( \mathrm { j } \omega )$ 1是 $\pmb { \omega }$ 的偶函数，而 $\sphericalangle H ( \mathrm { j } \omega )$ 是 $\pmb { \omega }$ 的奇函数。由于这个原因，负 $\pmb { \omega }$ 部分的图就是多余的了，它可以立即由正 $\pmb { \omega }$ 部分的图来得到。因此，画出频率响应特性在 $\omega > 0$ 对于 $\log _ { 1 0 } ( \omega )$ 的图就足够了，如图6.8所示。





在连续时间情况下，应用对数频率坐标有几个优点。例如，它常常可以比线性频率坐标展示宽得多的频率范围。另外，在对数频率坐标上，一种特定的响应曲线的形状不会因频率的加权而改变(见习题6.30)。

另外，在对数频率坐标上，一种特定的响应曲线的形状不会因频率的加权而改变(见习题6.30)。再者，对于由微分方程描述的连续时间线性时不变系统来说，对数模对于对数频率的近似图往往很容易通过利用渐近线绘出。6.5节将通过对一阶和二阶连续时间系统建立简单的分段线性近似的伯德图来说明这一点。

① 这一特殊单位选择和术语decibels的来源可以追溯到系统中功率比的定义。因为一个信号傅里叶变换的模平方可以看成在一个信号中每单位频率内的能量或功率，那么一个系统频率响应的模平方IH(jω)1²或H(e)1²就可以认为是一个线性时不变系统输入和输出之间的功率比。

为了纪念电话的发明人 Alexander Graham Bell，引入bel 来表示功率比中10倍的因子，而decibel则用来表示在一个对数坐标上这个因子的十分之一(这样，具有1dB功率比的10个系统级联就会产生1 bel的功率放大)。因此。10log101H(jω)1²就是频率响应为H(jω)的功率放大的deci-bels(分贝)数，这就等于20log10IH(jω)1的模的放大倍数。

---

## 第 304 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { 1 , \qquad | \omega | \leqslant \omega _ { c } } \\
 { 0 , \qquad \omega _ { c } < | \omega | \leqslant \pi } \end{array} \right.\tag{6.18}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad \left| \omega \right| \leqslant \omega _ { c } } \\
 { 0 , } & { \quad \left| \omega \right| > \omega _ { c } } \end{array} \right.\tag{6.17}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.9一个离散时间频率响应 $H ( \mathbf { \vec { e } } ^ { \dot { \mu } \nu } )$ 的模和相位的典型作图表示
Context: 在离散时间情况下，傅里叶变换和频率响应的模常常也是用dB来表示的，其理由与在连续时间情况下相同。

然而，在离散时间情况下对数频率坐标一般是不用的，因为这时要考虑的频率范围总是有限的，并且对微分方程所具有的优点(也即线性渐近线)对差分方程不适用。图6.9示出一个典型的离散时间频率响应的模和相位图。图中作为 $\pmb { \omega }$ 的函数画出了 $H ( \mathrm { { e } ^ { j \omega } ) }$ (弧度)和$| H ( \mathbf { e } ^ { \mathrm { } ^ { \mathrm { } j \omega } } ) \mid [ \mathbf { d B }$ ，即 $2 0 \log _ { 1 0 } { \mid H ( \mathrm { e } ^ { j \omega } ) \mid } ]$ 。

注意，对实值的 $\mathbb { h } [ n ]$ ，仅需画出 $0 \leqslant \omega \leqslant \pi$ 范围的 $H ( \mathbf { \vec { e } } ^ { \m

在离散时间情况下，傅里叶变换和频率响应的模常常也是用dB来表示的，其理由与在连续时间情况下相同。然而，在离散时间情况下对数频率坐标一般是不用的，因为这时要考虑的频率范围总是有限的，并且对微分方程所具有的优点(也即线性渐近线)对差分方程不适用。图6.9示出一个典型的离散时间频率响应的模和相位图。图中作为 $\pmb { \omega }$ 的函数画出了 $H ( \mathrm { { e } ^ { j \omega } ) }$ (弧度)和$| H ( \mathbf { e } ^ { \mathrm { } ^ { \mathrm { } j \omega } } ) \mid [ \mathbf { d B }$ ，即 $2 0 \log _ { 1 0 } { \mid H ( \mathrm { e } ^ { j \omega } ) \mid } ]$ 。

注意，对实值的 $\mathbb { h } [ n ]$ ，仅需画出 $0 \leqslant \omega \leqslant \pi$ 范围的 $H ( \mathbf { \vec { e } } ^ { \mathrm { { j } } \omega } )$ ，因为在这种情况下，傅里叶变换的对称性质意味着利用 $\vert I \left( \mathrm { e } ^ { \mathrm { i } \omega } \right) \vert = \vert I \left( \mathrm { e } ^ { - \mathrm { j } \omega } \right)$ 1和文 $H (  { \mathrm { e } } ^ { - \mathrm { j } \omega } ) = - \Sigma H (  { \mathrm { e } } ^ { \mathrm { j } \omega } )$ 的关系，就能计算出 $- \pi { \leqslant } \omega { \leqslant } 0$ 范围内的 $H ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 。再者，由于 $H ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 的周期性，无须考虑 $| \omega | > \pi$ 时的值。

图6.

图6.9一个离散时间频率响应 $H ( \mathbf { \vec { e } } ^ { \dot { \mu } \nu } )$ 的模和相位的典型作图表示

正如在这一节曾强调过的，对数坐标往往是有用的而且是重要的。然而，也有许多情况应用线性坐标很方便。例如，在讨论理想滤波器时，频率响应的模在某些频带上是一个非零常数，而在其他频带上则是零，这时线性坐标就更为合适。因此，对傅里叶变换模的表示，既介绍了线性的，又介绍了对数的作图表示，今后将根据使用方便而择其一。

6.

6.3 理想频率选择性滤波器的时域特性

第3章介绍了频率选择性滤波器，即按所选频率响应的线性时不变系统，它几乎没有衰减或很小衰减地通过一个或几个频带范围的信号，而阻止或大大衰减掉在这些频带以外的频率分量。如后在第3章至第5章所讨论的，在频率选择性滤波的应用中，出现了几个重要的问题，并且这些问题都直接与频率选择性滤波器的特性有关。这一节将从另一角度来看看这样的滤波器及其性质。这里将把注意力集中放在低通滤波器上，对于其他类型的频率选择性滤波器，如高通或带通滤波器，非常类似的一些概念和结果也都成立(见习题6.5，习题6.6，习题6.26和习题6.38)。

5，习题6.6，习题6.26和习题6.38)。

第3章已提到，一个连续时间理想低通滤波器具有如下形式的频率响应：

$$
H ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 , } & { \quad \left| \omega \right| \leqslant \omega _ { c } } \\
 { 0 , } & { \quad \left| \omega \right| > \omega _ { c } } \end{array} \right.\tag{6.17}
$$

如图6.10(a)所示。同样，一个离散时间理想低通滤波器的频率响应为

$$
H ( \mathrm { e } ^ { \mathrm { j } \omega } ) = \left\{ \begin{array} { l l } { 1 , \qquad | \omega | \leqslant \omega _ { c } } \\
 { 0 , \qquad \omega _ { c } < | \omega | \leqslant \pi } \end{array} \right.\tag{6.18}
$$

如图6.10(b)所示，它对ω是周期的。由式(6.17)和式(6.18)，或者从图6.

\tag{6.18}
$$

如图6.10(b)所示，它对ω是周期的。由式(6.17)和式(6.18)，或者从图6.10中可以看到，理想低通滤波器具有极好的频率选择性。也就是说，它们无衰减地通过低于截止频率 $\omega _ { c }$ (包括 $\pmb { \omega } _ { c }$ 中)的所有频率，而完全阻掉阻带(即高于 $\pmb { \omega } _ { c } \big )$ 内的所有频率。再者，这些滤波器具有零相位特性，所以它们不会引入相位失真。

---

## 第 305 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \frac { \sin \omega _ { c } t } { \pi t } }\tag{6.19}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.10 (a)一个连续时间理想低通滤波器的频率响应；(b)一个离散时间理想低通滤波器的频率响应
Context: 在6.2节中已经看到，即使信号频谱的模不被系统改变，非线性相位特性也能导致一个信号的时域特性有很大的变化。因此一个模(magnitude)特性如式(6.17)或式(6.18)所示的滤波器，具有非线性相位，在某些应用中还是可能产生一些不希望有的效果。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h [ n ] = { \frac { \sin \omega _ { c } n } { \pi n } }\tag{6.20}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.11 具有线性相位特性的连续时间理想低通滤波器
Context: 在例4.18和例5.12中，曾求出过理想低通滤波器的单位冲激(脉冲)响应。对应于式(6.17)滤波器的单位冲激响应是

17)或式(6.18)所示的滤波器，具有非线性相位，在某些应用中还是可能产生一些不希望有的效果。另一方面，在通带内具有线性相位的理想滤波器，如图6.11所示，相对于零相位特性的理想低通滤波器的响应来说，仅引入一个单一的时移。

在6.2节中已经看到，即使信号频谱的模不被系统改变，非线性相位特性也能导致一个信号的时域特性有很大的变化。因此一个模(magnitude)特性如式(6.17)或式(6.18)所示的滤波器，具有非线性相位，在某些应用中还是可能产生一些不希望有的效果。另一方面，在通带内具有线性相位的理想滤波器，如图6.11所示，相对于零相位特性的理想低通滤波器的响应来说，仅引入一个单一的时移。

图6.10 (a)一个连续时间理想低通滤波器的频率响应；(b)一个离散时间理想低通滤波器的频率响应

图6.11 具有线性相位特性的连续时间理想低通滤波器

在例4.18和例5.12中，曾求出过理想低通滤波器的单位冲激(脉冲)响应。对应于式(6.

18和例5.12中，曾求出过理想低通滤波器的单位冲激(脉冲)响应。对应于式(6.17)滤波器的单位冲激响应是

$$
h ( t ) = { \frac { \sin \omega _ { c } t } { \pi t } }\tag{6.19}
$$

如图6.12(a)所示。类似地，与式(6.18)所示离散时间理想滤波器对应的单位脉冲响应是

$$
h [ n ] = { \frac { \sin \omega _ { c } n } { \pi n } }\tag{6.20}
$$

如图6.12(b)所示，其中 $\omega _ { c } = \pi \mathcal { A }$ 。如果式(6.17)和式(6.18)这两个理想频率响应中的任何一个再附加上线性相位特性，那么单位冲激响应就只是延时一个等于该相位特性斜率的负值的量，对于连续时间单位冲激响应的情况就如图6.13所示。

13所示。应当注意，无论是在连续时间还是离散时间情况下，滤波器的通带宽度都是正比于 $\omega _ { c }$ 的，而单位冲激响应的主瓣宽度都是正比于 $\mathbf { 1 } / \omega _ { c }$ 的 $\mathrm { ~ \ : ~ } _ { \circ }$ 当滤波器的带宽增加时，单位冲激响应就变得愈来愈窄；反之亦然，这个是与在第4章和第5章讨论过的时间和频率之间的相反关系一致的。

连续时间和离散时间理想低通滤波器的单位阶跃响应s(t)和 $\pmb { s } [ \pmb { n } ]$ 如图6.14所示。在两种情况下都可以看到，阶跃响应所表现出的几个特性可能都是我们不希望有的。

14所示。在两种情况下都可以看到，阶跃响应所表现出的几个特性可能都是我们不希望有的。特别是，对于这些滤波器其阶跃响应都有比它们最后稳态值大的超量，并且呈现出称为振铃(ringing)的振荡行为。另外，回忆一下，阶跃响应就是单位冲激响应的积分或求和，即

---

## 第 306 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 283

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 和 $\pmb { s } [ \pmb { n } ]$ 如图6.14所示。在两种情况下都可以看到，阶跃响应所表现出的几个特性可能都是我们不希望有的。特别是，对于这些滤波器其阶跃响应都有比它们最后稳态值大的超量，并且呈现出称为振铃(ringing)的振荡行为。另外，回忆一下，阶跃响应就是单位冲激响应的积分或求和，即 图6.12 (a)图6.10(a)的连续时间理想低通滤波器的单位冲激响应；(b)图6.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.12 (a)图6.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 跃响应都有比它们最后稳态值大的超量，并且呈现出称为振铃(ringing)的振荡行为。另外，回忆一下，阶跃响应就是单位冲激响应的积分或求和，即 图6.12 (a)图6.10(a)的连续时间理想低通滤波器的单位冲激响应；(b)图6.10(b)的离散时间理想低通滤波器在 $\omega _ { c } ~ = ~ \pi / 4$ 时的单位脉冲响应 图6.13 模和相位特性如图6.11所示的理想低通滤波器的单位冲激响应 图6.14 (a)连续时间理想低

[图像描述] part02_55decb165b90e21896a64f70d91f30c925d8d48b3ded9df1a73c18c3ef22d619.jpg

上下两图：上为阶跃响应含超调振荡趋于1，下为h(t)型序列振荡。

[图像描述] part02_90e2866a6588b4dc2dce46a21049e39d834209475d2230c9fda8ab17b832b2b5.jpg

抽样函数h(t)，中央主峰标π/T0、两侧为衰减旁瓣。

[图像描述] part02_f34441f41113c8755056a87ad2bfae16d7b90107d1bc3a0fd4726b6f75881ca4.jpg

序列h[n]，n=0附近密集高杆簇呈钟形。

奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.12 (a)图6.10(a)的连续时间理想低通滤波器的单位冲激响应；(b)图6.

10(b)的离散时间理想低通滤波器在 $\omega _ { c } ~ = ~ \pi / 4$ 时的单位脉冲响应 图6.13 模和相位特性如图6.

13 模和相位特性如图6.11所示的理想低通滤波器的单位冲激响应 图6.

14 (a)连续时间理想低通滤波器的阶跃响应；(b)离散时间理想低通滤波器的阶跃响应
Context: 284

12 (a)图6.10(a)的连续时间理想低通滤波器的单位冲激响应；(b)图6.10(b)的离散时间理想低通滤波器在 $\omega _ { c } ~ = ~ \pi / 4$ 时的单位脉冲响应 ![](images/part02_b11a89d66cd0353150189fef41c2f47ca3c07

图6.12 (a)图6.10(a)的连续时间理想低通滤波器的单位冲激响应；(b)图6.10(b)的离散时间理想低通滤波器在 $\omega _ { c } ~ = ~ \pi / 4$ 时的单位脉冲响应
图6.13 模和相位特性如图6.11所示的理想低通滤波器的单位冲激响应
图6.14 (a)连续时间理想低通滤波器的阶跃响应；(b)离散时间理想低通滤波器的阶跃响应

---

## 第 307 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s [ n ] = \sum _ { m = - \infty } ^ { n } h [ m ]
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.15 稍微有些重叠的两个频谱
Context: 信号不总是位于完全分隔开的频带上。图6.15或许是一种典型的情况，这里两个信号的频谱稍微有些重叠。在这样一种情况下，或许愿意在两个信号的保真度上进行一些权衡，例如滤波器保留 $x _ { 1 } \left( t \right)$ ，而对$x _ { 2 } \left( t \right)$ 中的频率分量给予衰减。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = \int _ { - \infty } ^ { t } h ( \tau ) \mathrm { d } \tau
$$

当过滤具有重叠频谱的混合信号时，我们宁肯希望有一个从通带到阻带具有渐渐过渡特性的滤波器。 另一个原因就是考虑到理想低通滤波器的阶跃响应问题(见图6.14)。在连续时间和离散时间两种情况下，阶跃响应都渐渐地趋近一个等于阶跃值的恒定值。然而，在跳变点附近呈现过冲(超量)和振荡。在某些情况下，这种时域特性是不希望的。

$$
s ( t ) = \int _ { - \infty } ^ { t } h ( \tau ) \mathrm { d } \tau
$$

$$
s [ n ] = \sum _ { m = - \infty } ^ { n } h [ m ]
$$

因为理想滤波器的单位冲激响应其主瓣是从 $- \pi \omega _ { c }$ 延伸到 $+ \pi \omega _ { c }$ ，所以阶跃响应就在这个时间间隔内其值发生最显著的变化。也就是说，阶跃响应的所谓上升时间(risetime)也就反比于相关滤波器的带宽。这个上升时间也是该滤波器响应时间的一种大致度量。

6.4 非理想滤波器的时域和频域特性讨论

理想滤波器的特性在实际中不一定总是所要求的。例如，在许多滤波问题中，要进行分离的

信号不总是位于完全分隔开的频带上。图6.

例如，在许多滤波问题中，要进行分离的

信号不总是位于完全分隔开的频带上。图6.15或许是一种典型的情况，这里两个信号的频谱稍微有些重叠。在这样一种情况下，或许愿意在两个信号的保真度上进行一些权衡，例如滤波器保留 $x _ { 1 } \left( t \right)$ ，而对$x _ { 2 } \left( t \right)$ 中的频率分量给予衰减。当过滤具有重叠频谱的混合信号时，我们宁肯希望有一个从通带到阻带具有渐渐过渡特性的滤波器。

图6.15 稍微有些重叠的两个频谱

另一个原因就是考虑到理想低通滤波器的阶跃响应问题(见图6.14)。在连续时间和离散时间两种情况下，阶跃响应都渐渐地趋近一个等于阶跃值的恒定值。

在连续时间和离散时间两种情况下，阶跃响应都渐渐地趋近一个等于阶跃值的恒定值。然而，在跳变点附近呈现过冲(超量)和振荡。在某些情况下，这种时域特性是不希望的。

退一步说，即使在某些情况下，需要一个理想的频率选择性滤波器特性，它们也是不可能实现的。例如，根据式(6.18)和式(6.19)及图6.12，很显然理想低通滤波器是非因果的，而当滤波必须实时来完成时，因果性就是一个必要的限制，因此就需要对理想特性进行一个因果的近似。在滤波器特性方面要再进一步考虑，进行一些折中，即实现它的难易程度。

在滤波器特性方面要再进一步考虑，进行一些折中，即实现它的难易程度。一般来讲，若对一个理想频率选择特性愈逼近或实现得愈接近，那么其复杂程度和付出的代价就愈高，而无论该滤波器是用一些什么基本元件构成的。例如，在连续时间情况下的电阻器、电容器和运算放大器等，在离散时间情况下如寄存器、乘法器和加法器等。在很多场合下，或许并不需要一个精密的滤波器，往往一个简单的滤波器就足够了。

基于上述原因，非理想滤波器具有很大的实际意义，而且它们的特性常常在频域和时域两方面都用几个参数来标定。

首先，由于理想频率选择性滤波器的模特性是不能实现的，或者是不需要的，因此更可取的是在滤波器的通带和阻带特性上容许有某些灵活性，以及相对于理想滤波器的陡峭的过渡带来说，容许在通带和阻带之间有一个渐渐的过渡特性。例如，在低通滤波器情况下，通带内在单位增益上可以有某些偏离;阻带内在零增益上也可以有某些偏离；以及在通带边缘和阻带边缘之间容许有一个过渡带存在。因此，对一个连续时间低通滤波器的特性要求常常是要求滤波器频率响应的模限制在图6.16的非阴影区之内。

16的非阴影区之内。在该图中，偏离单位增益的 $\pm \delta _ { 1 }$ ，就是可容许的通带偏离，而$\delta _ { 2 }$ 就是可容许的阻带偏离，分别称为通带起伏(passbandripple)（或波纹)和阻带起伏(stopbandripple)(或波纹)。 $\omega _ { p }$ 和 $\omega _ { s }$ 分别称为通带边缘(passband edge)和阻带边缘(stopband edge)。从 $\omega _ { p }$ 到 $\omega _ { s }$ 的频率范围就是从通带到阻带的过渡，称为过渡带(transitionband)。以上所讨论的概念和定义也适用于离散时间低通滤波器，以及其他连续时间和离散时间频率选择性滤波器。

在频域除了模特性的要求外，在某些情况下，相位特性的要求也很重要。尤其是，一个在通

---

## 第 308 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.16低通滤波器模特性的容限。可容许的通带波纹是 $\delta _ { \imath }$ ，阻带波纹是 $\pmb { \delta } _ { 2 }$ 。图中虚线指出一种可能的频率响应模特性，它们位于所给容限之内
Context: 为了控制时域特性，一般都将指标要求放在一个滤波器的阶跃响应上。现用图6.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.17 一个连续时间低通滤波器的阶跃响应，图中指出上升时间 $\scriptstyle \mathbf { \pmb { t } } ,

[图像描述] part02_a48003883322c009a5a298ec2ab94da7dcf5b3602f8828e8994b9e65d1f8536b.jpg

滤波器容差图|H(jω)|，通带1±δ1、过渡带ωp至ωs、阻带δ2。

[图像描述] part02_a784314f91d30d4a9ce3b98e07f76515d51717f7bc79f185b119ffac583e1a95.jpg

阶跃响应s(t)，从0上升超调后振荡衰减趋于稳态，标注2Ts区间。

$ ，超量 $\pmb { \Delta }$ ，振荡频率 ${ \pmb { \omega } } _ { r }$ 和建立时间 $t _ { s \circ } t _ { s }$ 即阶跃响应位于其终值±δ内所需要的时间
Context: 对于非理想低通滤波器来说，可以看到在过渡带的宽度(频域特性)与阶跃响应的建立时间(时域持性)之间可能有一种折中。下面这个例子用来说明这种折中。 例6.

现用图6.17来给予说明。在阶跃响应中往往关心的一个量是上升时间 $t _ { r }$ ，也就是阶跃响应上升到它的终值所需的时间。另外，在阶跃响应上有无振荡也很重要。如果这样的振荡存在，那么就由三个其他的量来表征这些振荡的性质，它们是：超过阶跃响应终值的超量 $\Delta$ ，振荡频率 $\omega _ { r }$ 和建立时间 $t ,

下面这个例子用来说明这种折中。 例6.3 现在来考虑两个具体的低通滤波器，它们都有一个截止频率为 $5 0 0 ~ \mathrm { H z } _ { \circ }$ 每一个滤波器都有一个五阶的有理频率响应和一个实值的单位冲激响应。这两个滤波器都是特殊类型的，一个称为巴特沃思(Butterworth)滤波器，另一个是椭圆滤波器。

\circ \ ^ { t } \mathscr { s }$ 代表阶跃响应位于偏离终值容许范围内所要求的时间。 对于非理想低通滤波器来说，可以看到在过渡带的宽度(频域特性)与阶跃响应的建立时间(时域持性)之间可能有一种折中。下面这个例子用来说明这种折中。

这两类滤波器在实际中常常被采用。

带内线性或接近线性相位的特性往往是我们所希望的。

为了控制时域特性，一般都将指标要求放在一个滤波器的阶跃响应上。现用图6.17来给予说明。在阶跃响应中往往关心的一个量是上升时间 $t _ { r }$ ，也就是阶跃响应上升到它的终值所需的时间。另外，在阶跃响应上有无振荡也很重要。如果这样的振荡存在，那么就由三个其他的量来表征这些振荡的性质，它们是：超过阶跃响应终值的超量 $\Delta$ ，振荡频率 $\omega _ { r }$ 和建立时间 $t , \circ \ ^ { t } \mathscr { s }$ 代表阶跃响应位于偏离终值容许范围内所要求的时间。

对于非理想低通滤波器来说，可以看到在过渡带的宽度(频域特性)与阶跃响应的建立时间(时域持性)之间可能有一种折中。下面这个例子用来说明这种折中。



例6.3 现在来考虑两个具体的低通滤波器，它们都有一个截止频率为 $5 0 0 ~ \mathrm { H z } _ { \circ }$ 每一个滤波器都有一个五阶的有理频率响应和一个实值的单位冲激响应。这两个滤波器都是特殊类型的，一个称为巴特沃思(Butterworth)滤波器，另一个是椭圆滤波器。这两类滤波器在实际中常常被采用。

这两个滤波器频率响应的模(对频率以Hz为计量单位作出)如图6.

这两个滤波器频率响应的模(对频率以Hz为计量单位作出)如图6.18(a)所示 $\mathit { \Pi } _ { \circ }$ 现以下述标准取每个滤波器的过渡带：以截止频率500 Hz为中心，使频率响应的模既不在偏离1的0.05以内(通带波纹)，又不在偏离0的0.05以内(阻带波纹)的范围。由图6.18(a)可见，巴特沃思滤波器的过渡带宽于椭圆滤波器的过渡带。

椭圆滤波器所具有的较窄的过渡带所付出的代价可由图6.18(b)看到，该图示出了这两个滤波器的阶跃响应。由图可见，椭圆滤波器阶跃响应中的振荡比巴特沃思滤波器显著得多，特别是椭圆滤波器阶跃响应的建立时间要更长一些。

滤波器时域和频域特性之间的折中，以及诸如复杂度和成本之间的折中之类问题的考虑，成为滤波器设计方面的核心领域。下面几节以及章末的几个习题，会给出其他几个线性时不变系统和滤波器及其时域和频域特性的例子。

---

## 第 309 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.18 具有相同通带和阻带波纹，相同截止频率的五阶巴特沃思滤波器和五阶椭圆滤波器的例子。(a)频率响应的模特性；(b)阶跃响应
Context: 6.5 一阶与二阶连续时间系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega \tau + 1 }\tag{6.22}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \frac { 1 } { \tau } \mathrm { e } ^ { - t / \tau } u ( t )\tag{6.23}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tau { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = x ( t )\tag{6.21}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版)

[图像描述] part02_030dff0d810c6b12ad5b29fe398af974a10579841a7f3dd16715aeec50dde25c.jpg

阶跃响应对比曲线，标注理想滤波器与巴特沃斯滤波器，时间0至20ms。

[图像描述] part02_a1a971dd445a99f4ab983da4bb3bd4541111debbe604d7c931886eba78e7cfb0.jpg

幅频响应对比曲线，标注椭圆滤波器与巴特沃斯滤波器，频率0至2000Hz。

6.5 一阶与二阶连续时间系统

由线性常系数微分方程描述的线性时不变系统，在实际中具有很大的重要性，这是因为很多物理系统都可以用这样的方程来建模，并且这种类型的系统往往又很容易实现。有很多实际理由表明，高阶系统总是常常由一阶和二阶系统以级联或并联的形式来实现或表示的。因此，一阶和二阶系统的性质在分析、设计和理解高阶系统的时域和频域特性方面起着重要作用。这一节将详细讨论连续时间系统中的这些低阶系统，6.6节将讨论离散时间系统中的这些低阶系统。

6.5.1 一阶连续时间系统

对于一个一阶系统，其微分方程往往表示成下列形式：

$$
\tau { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + y ( t ) = x ( t )\tag{6.

21}
$$

其中 $\pmb { \tau }$ 是一个系数，它的意义下面就会清楚。相应的一阶系统的频率响应是

$$
H ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega \tau + 1 }\tag{6.22}
$$

其单位冲激响应为

$$
h ( t ) = \frac { 1 } { \tau } \mathrm { e } ^ { - t / \tau } u ( t )\tag{6.23}
$$

---

## 第 310 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq 0 , \qquad \omega \ll 1 / \tau\tag{6.26}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 这些都分别绘于图6.19(a)和图6.19(b)中。参数τ称为系统的时间常数(time constant)，它控制着一阶系统响应的快慢。例如，如图6.19所示，当 $t = \tau$ 时，冲激响应衰减到 $\scriptstyle t = 0$ 时的 $1 / \mathbf { e }$ 倍，而阶跃响应则离终值1还有 $1 / \mathrm { e }$ 。因此，当τ减小时，冲激响应衰减得就更快，而阶跃响应上升的时间就更短；也就是说，阶跃响应朝最终值就上升得更加陡峭了。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.20 一个一阶连续时间系统的伯德图
Context: 注意，由式(6.26)和式(6.27)所表示的这两条渐近线在 $\log _ { 1 0 } \left( \omega \right) = - \log _ { 1 0 } \left( \tau \right)$ 这一点，也即$\omega = 1 / \tau$ 这一点是相等的。由图来看，这就意味着两条渐近线应在 $\omega = 1 / \tau$ 相交，这样就提供了对数模特性图的一种直线近似。这就是，对于 $\omega \leqslant 1 / \tau$ $2 0 \log _ { 1 0 } \mid H ( \mathrm { j } \omega ) \mid = 0$ ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = h ( t ) * u ( t ) = [ 1 - \mathrm { e } ^ { - t / \tau } ] u ( t )\tag{6.24}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r } { { 2 } 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq - 2 0 \log _ { 1 0 } ( \omega \tau ) } \\
 { = - 2 0 \log _ { 1 0 } ( \omega ) - 2 0 \log _ { 1 0 } ( \tau ) , } & { } & { \omega \gg 1 / \tau } \end{array}\tag{6.27}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 换句话说，一阶系统其对数模特性在低频和高频域的渐近线都是直线。低频渐近线由式(6.26)给出]就是一条0dB线；而高频渐近线由式(6.27)给出相应于在 $| H ( \mathrm { j } \omega )$ 1上每隔十倍频程有20dB的衰减，有时这就称为“每十倍频程 $2 0 \ \mathrm { d B } ^ { \prime \prime }$ 渐近线。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 1 0 \log _ { 1 0 } [ ( \omega \tau ) ^ { 2 } + 1 ]\tag{6.25}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.19 一阶连续时间系统。（a)单位冲激响应；(b)阶跃响应
Context: 图6.20画出了式(6.22)频率响应的伯德图。这幅图体现了使用对数频率坐标的一个优点，这就是没有多大困难就可以得到一阶系统一个很有用的近似伯德图。为此，先检查一下频率响应的对数模特性，由式(6.22)可得

[图像描述] part02_7e32df48144c599c06f13b39827ebeba2afcc605e549cc38676eb5df925f5bf1.jpg

指数衰减h(t)，t=0处峰值随t衰减，虚线标τ。

[图像描述] part02_aebcfc5a79f0fddabfe08244ed6c0b29c4c01f11da62e8dfa51bb59b4cb4513c.jpg

相位曲线∠H(jω)，标渐近近似，从0降至约-π/2。

[图像描述] part02_d03fae4d2c59e562f67d8806a44e33a5ad39f92df127db529479da2b8fb0df55.jpg

幅频20log|H(jω)|，0.1/τ后滚降，标3dB点与渐近近似。

[图像描述] part02_f02f1f89770bf5905fdd55bf5d94d978488ebf746a9aec2ae46d82d41d499015.jpg

充电曲线s(t)，指数上升趋于1，虚线标τ与1-1/e。

注意，一阶系统的阶跃响应不会出现任何振荡。

而对于 $\omega \geqslant 1 / \tau$ ，则由

系统的阶跃响应为

$$
s ( t ) = h ( t ) * u ( t ) = [ 1 - \mathrm { e } ^ { - t / \tau } ] u ( t )\tag{6.24}
$$

这些都分别绘于图6.19(a)和图6.19(b)中。参数τ称为系统的时间常数(time constant)，它控制着一阶系统响应的快慢。例如，如图6.19所示，当 $t = \tau$ 时，冲激响应衰减到 $\scriptstyle t = 0$ 时的 $1 / \mathbf { e }$ 倍，而阶跃响应则离终值1还有 $1 / \mathrm { e }$ 。因此，当τ减小时，冲激响应衰减得就更快，而阶跃响应上升的时间就更短；也就是说，阶跃响应朝最终值就上升得更加陡峭了。注意，一阶系统的阶跃响应不会出现任何振荡。





图6.20画出了式(6.22)频率响应的伯德图。

图6.20画出了式(6.22)频率响应的伯德图。这幅图体现了使用对数频率坐标的一个优点，这就是没有多大困难就可以得到一阶系统一个很有用的近似伯德图。为此，先检查一下频率响应的对数模特性，由式(6.22)可得

$$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 1 0 \log _ { 1 0 } [ ( \omega \tau ) ^ { 2 } + 1 ]\tag{6.25}
$$

从该式可见，对于 $\omega \tau \ll 1$ ，对数模近似为零；而对于 $\omega \tau \gg 1$ ，对数模就近似为 $\log _ { 1 0 } \left( \omega \right)$ 的线性函数。也就是说

$$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq 0 , \qquad \omega \ll 1 / \tau\tag{6.

\qquad \omega \ll 1 / \tau\tag{6.26}
$$

和

$$
\begin{array} { r l r } { { 2 } 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq - 2 0 \log _ { 1 0 } ( \omega \tau ) } \\
 { = - 2 0 \log _ { 1 0 } ( \omega ) - 2 0 \log _ { 1 0 } ( \tau ) , } & { } & { \omega \gg 1 / \tau } \end{array}\tag{6.27}
$$

换句话说，一阶系统其对数模特性在低频和高频域的渐近线都是直线。低频渐近线由式(6.26)给出]就是一条0dB线；而高频渐近线由式(6.27)给出相应于在 $| H ( \mathrm { j } \omega )$ 1上每隔十倍频程有20dB的衰减，有时这就称为“每十倍频程 $2 0 \ \mathrm { d B } ^ { \prime \prime }$ 渐近线。

注意，由式(6.26)和式(6.27)所表示的这两条渐近线在 $\log _ { 1 0 } \left( \omega \right) = - \log _ { 1 0 } \left( \tau \right)$ 这一点，也即$\omega = 1 / \tau$ 这一点是相等的。由图来看，这就意味着两条渐近线应在 $\omega = 1 / \tau$ 相交，这样就提供了对数模特性图的一种直线近似。这就是，对于 $\omega \leqslant 1 / \tau$ $2 0 \log _ { 1 0 } \mid H ( \mathrm { j } \omega ) \mid = 0$ ;而对于 $\omega \geqslant 1 / \tau$ ，则由

---

## 第 311 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H \left( \mathrm { j } \frac { 1 } { \tau } \right) \right| = - 1 0 \log _ { 1 0 } ( 2 ) \simeq - 3 ~ \mathrm { d B }\tag{6.28}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathcal { X } H ( \mathrm { j } \omega ) = - \arctan { ( \omega \tau ) } } \\
 & { ~ \simeq \left\{ \begin{array} { l l } { 0 , } & { \omega \leqslant 0 . 1 / \tau } \\
 { - ( \pi / 4 ) [ \log _ { 1 0 } ( \omega \tau ) + 1 ] , } & { 0 . 1 / \tau \leqslant \omega \leqslant 1 0 / \tau } \\
 { - \pi / 2 , } & { \omega \geqslant 1 0 / \tau } \end{array} \right. } \end{array}\tag{6.29}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tau h ( t ) = \mathrm { e } ^ { - t / \tau } u ( t ) , \quad H ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega \tau + 1 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
m { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } = x ( t ) - k y ( t ) - b { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 2 \zeta \omega _ { n } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + \omega _ { n } ^ { 2 } y ( t ) = \omega _ { n } ^ { 2 } x ( t )\tag{6.31}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
- { \frac { 0 . 1 } { \tau } } \leqslant \omega \leqslant { \frac { 1 0 } { \tau } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hbar { \Bigg ( } { \bf j } { \frac { \hbar } { \tau } } { \Bigg ) } = - { \frac { \pi } { 4 } }\tag{6.30}
$$

式(6.27)给出。在图6.20中用虚线画出了这一近似。由于在 $\omega = 1 / \tau$ 这一点，近似特性的斜率发生变化，因此这一点往往就称为转折频率(break frequency)。同时，由式(6.25)可知，在$\omega = 1 / \tau$ 这一点，式中对数内的两项[ $( \omega \tau ) ^ { 2 }$ 和1]相等，所以在这一点模的实际值为

$$
2 0 \log _ { 1 0 } \left| H \left( \mathrm { j } \frac { 1 } { \tau } \right) \right| = - 1 0 \log _ { 1 0 } ( 2 ) \simeq - 3 ~ \mathrm { d B }\tag{6.28}
$$

由于这个原因， $\omega = 1 / \tau$ 这一点有时又称为3dB点。从该图还可以看到，直线近似的伯德图仅在转折频率附近有明显的误差。

从该图还可以看到，直线近似的伯德图仅在转折频率附近有明显的误差。因此，如果希望得到更准确一些的伯德图，仅仅需要在转折频率附近对近似进行一些修正。

对文 $H ( \mathrm { j } \omega )$ 也能求得一个有用的直线近似式为

$$
\begin{array} { r l } & { \mathcal { X } H ( \mathrm { j } \omega ) = - \arctan { ( \omega \tau ) } } \\
 & { ~ \simeq \left\{ \begin{array} { l l } { 0 , } & { \omega \leqslant 0 . 1 / \tau } \\
 { - ( \pi / 4 ) [ \log _ { 1 0 } ( \omega \tau ) + 1 ] , } & { 0 . 1 / \tau \leqslant \omega \leqslant 1 0 / \tau } \\
 { - \pi / 2 , } & { \omega \geqslant 1 0 / \tau } \end{array} \right. }

\end{array}\tag{6.29}
$$

可以注意到这条近似特性作为 $\log _ { 1 0 } ( \omega )$ 的函数，在

$$
- { \frac { 0 . 1 } { \tau } } \leqslant \omega \leqslant { \frac { 1 0 } { \tau } }
$$

范围内是线性下降的(从0到 $- \pi ( 2 )$ ，也就是说在转折频率上下各有一个十倍频程的范围内。同时，在 $\omega \ll 1 / \tau$ 时， $\sphericalangle H ( \mathrm { j } \omega )$ 的准确渐近值是零，而当 $\omega \gg 1 / \tau$ 时， $\sphericalangle H ( \mathrm { j } \omega )$ 的准确渐近值就是$- \pi / 2$ 。再者，在转折频率 $\omega = 1 / \tau$ 处，文 $H ( \mathrm { j } \omega )$ 的近似值与真正值是一致的，其值为

$$
\hbar { \Bigg ( } { \bf j } { \frac { \hbar } { \tau } } { \Bigg ) } = - { \frac { \pi } { 4 } }\tag{6.

30}
$$

这条渐近近似线也画在图6.20中。由图6.20可以看出，如果需要一幅更准确一点的 $\sphericalangle H ( \mathrm { j } \omega )$ 图，可以修正这条直线近似，以得到一条更准确一点的 $\sphericalangle H ( \mathrm { j } \omega )$ 图。

从这个一阶系统可以再次看到时间和频率之间的相反关系。当τ减小时，就加速了系统的时间响应，即 $h ( t )$ 变得更向原点压缩，阶跃响应的上升时间就减小了；与此同时，转折频率升高，即 $\mid { \cal H } ( \mathrm { j } \omega ) \mid \approx 1$ 的频率范围更宽， $H ( \mathrm { j } \omega )$ 就变宽了。这一点也可以将单位冲激响应乘以τ而从$\tau h ( t )$ 和 $H ( \mathrm { j } \omega )$ 之间的关系中看出：

$$
\tau h ( t ) = \mathrm { e } ^ { - t / \tau } u ( t ) ,

\quad H ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega \tau + 1 }
$$

于是， $\tau h ( t )$ 是 $t / \tau$ 的函数，而 $H ( \mathrm { j } \omega )$ 是 $\omega \tau$ 的函数。因此从这一点可以看出，改变τ在本质上等效于在时间和频率上给予一个尺度的变化。

6.5.2 二阶连续时间系统

二阶系统的线性常系数微分方程的一般形式可表示为

$$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 2 \zeta \omega _ { n } \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + \omega _ { n } ^ { 2 } y ( t ) = \omega _ { n } ^ { 2 } x ( t )\tag{6.31}
$$

这种形式的方程可以在很多物理系统中见到，其中包括 $R L C$ 电路及图6.21所示的力学系统，该力学系统由弹簧、质量m和黏性阻尼器或减震器组成。

21所示的力学系统，该力学系统由弹簧、质量m和黏性阻尼器或减震器组成。在图中，输入是外力 ${ \bf \nabla } _ { { \pmb x } } ( { \pmb t } )$ ，输出是物体从某一平衡位置的位移 ${ \bf \nabla } \cdot { \bf { \nabla } } y ( t )$ 。该系统的运动方程是

$$
m { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } = x ( t ) - k y ( t ) - b { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } }
$$

---

## 第 312 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega - c _ { 1 } ) ( \mathrm { j } \omega - c _ { 2 } ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { n } = { \sqrt { \frac { k } { m } } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \frac { 1 } { \left( \mathrm { j } \omega / \omega _ { n } \right) ^ { 2 } + 2 \zeta \left( \mathrm { j } \omega / \omega _ { n } \right) + 1 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega + \omega _ { n } ) ^ { 2 } } }\tag{6.38}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \begin{array} { r } { h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t ) } \end{array} } \end{array}\tag{6.37}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = { \frac { M } { \mathrm { j } \omega - c _ { 1 } } } - { \frac { M } { \mathrm { j } \omega - c _ { 2 } } }\tag{6.35}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + \left( { \frac { b } { m } } \right) { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + \left( { \frac { k } { m } } \right) y ( t ) = { \frac { 1 } { m } } x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { n } = { \sqrt { \frac { k } { m } } }
$$ (6.32)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { c } { { c _ { 1 } = - \xi \omega _ { n } + \omega _ { n } \sqrt { \xi ^ { 2 } - 1 } } } \\
 { { c _ { 2 } = - \xi \omega _ { n } - \omega _ { n } \sqrt { \xi ^ { 2 } - 1 } } } \end{array}\tag{6.34}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
M = \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } }\tag{6.36}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega ) ^ { 2 } + 2 \zeta \omega _ { n } ( \mathrm { j } \omega ) + \omega _ { n } ^ { 2 } }\tag{6.33}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \omega _ { n } ^ { 2 } t \mathrm { e } ^ { - \omega _ { n } t } u ( t )\tag{6.39}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\zeta = \frac { b } { 2 \sqrt { k m } }
$$

[图像描述] part02_7eb96a5034496fa974b123f0e6f2016fde48aff63389ba08d0739a9d24f82339.jpg

弹簧-质量-阻尼机械系统图，弹簧k与阻尼器b连接质量m，标输入力x(t)与输出位移y(t)。

或者

$$
{ \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + \left( { \frac { b } { m } } \right) { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + \left( { \frac { k } { m } } \right) y ( t ) = { \frac { 1 } { m } } x ( t )
$$

将上式与式(6.31)进行比较，若定义该系统的

$$
\omega _ { n } = { \sqrt { \frac { k } { m } } }
$$



(6.32)

图6.21 由弹簧、减震器及一个连接

和

$$
\zeta = \frac { b } { 2 \sqrt { k m } }
$$

着它们的可移动质量和一个固定支撑组成的二阶系统

那么，除了在 ${ \pmb x } ( t )$ 上有一个尺度变化因子1/k外，该系统的运动方程就化简为式(6.31)。

由式(6.

31)。

由式(6.31)所代表的二阶系统的频率响应是

$$
H ( \mathrm { j } \omega ) = \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega ) ^ { 2 } + 2 \zeta \omega _ { n } ( \mathrm { j } \omega ) + \omega _ { n } ^ { 2 } }\tag{6.33}
$$

将 $H ( \mathrm { j } \omega )$ 的分母因式化后，得

$$
H ( \mathrm { j } \omega ) = { \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega - c _ { 1 } ) ( \mathrm { j } \omega - c _ { 2 } ) } }
$$

其中，

$$
\begin{array} { c } { { c _ { 1 } = - \xi \omega _ { n } + \omega _ { n } \sqrt { \xi ^ { 2 } - 1 } } } \\
 { { c _ { 2 } = - \xi \omega _ { n } - \omega _ { n } \sqrt { \xi ^ { 2 } - 1 } } } \end{array}\tag{6.

34}
$$

若 $\zeta \neq 1$ ，则 $\pmb { c } _ { 1 } \neq \pmb { c } _ { 2 }$ ，进行部分分式展开得到

$$
H ( \mathrm { j } \omega ) = { \frac { M } { \mathrm { j } \omega - c _ { 1 } } } - { \frac { M } { \mathrm { j } \omega - c _ { 2 } } }\tag{6.35}
$$

其中，

$$
M = \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } }\tag{6.36}
$$

由式(6.35)，系统的单位冲激响应为

$$
\begin{array} { r } { \begin{array} { r } { h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t ) } \end{array} } \end{array}\tag{6.

37}
$$

如果 $\zeta = 1$ ，则 $\pmb { c } _ { 1 } = \pmb { c } _ { 2 } = - \pmb { \omega } _ { n }$ ，这时有

$$
H ( \mathrm { j } \omega ) = { \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega + \omega _ { n } ) ^ { 2 } } }\tag{6.38}
$$

由表4.2可得，此时的单位冲激响应为

$$
h ( t ) = \omega _ { n } ^ { 2 } t \mathrm { e } ^ { - \omega _ { n } t } u ( t )\tag{6.39}
$$

由式(6.37)和式(6.39)可注意到， $\mathbf { } h ( t ) / \omega _ { n }$ 是 $\omega _ { n } t$ 的函数。另外，式(6.

37)和式(6.39)可注意到， $\mathbf { } h ( t ) / \omega _ { n }$ 是 $\omega _ { n } t$ 的函数。另外，式(6.33)还可写成

$$
H ( \mathrm { j } \omega ) = \frac { 1 } { \left( \mathrm { j } \omega / \omega _ { n } \right) ^ { 2 } + 2 \zeta \left( \mathrm { j } \omega / \omega _ { n } \right) + 1 }
$$

由这里可以看到，频率响应 $H ( \mathrm { j } \omega )$ 是 ${ \pmb \omega } \mathord { \left/ { \vphantom { \ d } } \right.

\kern - delimiterspace } { \pmb \omega } _ { n }$ 的函数，因此改变 ${ \pmb { \omega } } _ { \pmb { n } }$ 实质上与一个时间和频率的尺度变换是一致的。

参数 $\pmb { \zeta }$ 称为阻尼系数(damping ratio)， ${ \pmb { \omega } } _ { \pmb { n } }$ 称为无阻尼自然频率(undamped natural frequency)。这些术语的意义会随着对二阶系统单位冲激响应和阶跃响应研究的深入，而愈渐明确。首先由式(6.35)看出，当 $\mathbf { 0 } < \pmb { \zeta } < 1$ 时， $\pmb { c _ { 1 } }$ 和 $\mathbf { { c } } _ { 2 }$ 都是复数，因此可以将式(6.37)的单位冲激响应写成

---

## 第 313 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = [ 1 - \mathrm { e } ^ { - \omega _ { n } t } - \omega _ { n } t \mathrm { e } ^ { - \omega _ { n } t } ] u ( t )\tag{6.42}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.22 不同阻尼系数 $\pmb { \zeta }$ 下的二阶系统响应。（a)单位冲激响应；(b)阶跃响应
Context: 第6章 信号与系统的时域和频域特性

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 在几个不同的 $\pmb { \zeta }$ 值下，二阶系统的阶跃响应，绘于图6.22(b)。从该图可以看出，在欠阻尼情况下，阶跃响应既有超量(overshoot)(即阶跃响应超过它的终值)，又呈现出振荡。当 $\zeta = 1$ 时，阶跃响应是在没有超量的情况下所能得到的最快的响应(也即最短的上升时间)，从而有最短的建立时间。随着 $\pmb { \zeta }$ 的增加(超过1)，响应愈来愈慢，这一点可以从式(6.34)和式(6.41)看出。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = h ( t ) * u ( t ) = \left\{ 1 + M \left[ { \frac { \mathrm { e } ^ { c _ { 1 } t } } { c _ { 1 } } } - { \frac { \mathrm { e } ^ { c _ { 2 } t } } { c _ { 2 } } } \right] \right\} u ( t )\tag{6.41}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { h ( t ) = \displaystyle \frac { \omega _ { n } \mathrm { e } ^ { - \zeta \omega _ { n } t } } { 2 \mathrm { j } \sqrt { 1 - \zeta ^ { 2 } } } \{ \exp [ \mathrm { j } ( \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } ) t ] - \exp [ - \mathrm { j } ( \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } ) t ] \} u ( t ) \nonumber } } \\ { { \mathrm { } = \displaystyle \frac { \omega _ { n } \mathrm { e } ^ { - \zeta \omega _ { n } t } } { \sqrt { 1 - \zeta ^ { 2 } } } [ \sin ( \omega _

34)和式(6.41)看出。随着 $\pmb { \zeta }$ 的增加， $c _ { 1 }$ 的模越来越小，而 $c _ { 2 }$ 的模则增大，因此虽然与 $\mathbf { e } ^ { c _ { 2 } t }$ 有关的时间常数 $\left( 1 / 1 c _ { 2 } \mid \right)$ 减小了，但与 $\mathbf { e } ^ { c _ { 1 } t }$ 有关的时间常数 $( 1 / | c _ { 1 } | )$ 增大了。结果，在式(6.41)中涉及 $\boldsymbol { \mathbf { e } }

$$
\begin{array} { l } { { h ( t ) = \displaystyle \frac { \omega _ { n } \mathrm { e } ^ { - \zeta \omega _ { n } t } } { 2 \mathrm { j } \sqrt { 1 - \zeta ^ { 2 } } } \{ \exp [ \mathrm { j } ( \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } ) t ] - \exp [ - \mathrm { j } ( \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } ) t ] \} u ( t ) \nonumber } } \\
 { { \mathrm { } = \displaystyle \frac { \omega _ { n } \mathrm { e } ^ { - \zeta \omega _ { n } t } } { \sqrt { 1 - \zeta ^ { 2 } } } [ \sin ( \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } ) t ] u ( t ) } } \end{array}\tag{6.40}
$$

因此，对于 $0 < \zeta < 1$ ，二阶系统的单位冲激响应就是一个衰减的振荡。这时系统称为欠阻尼的(underdamped)。

这时系统称为欠阻尼的(underdamped)。如果 $\zeta > 1$ ，则 $c _ { 1 }$ 和 $c _ { 2 }$ 都是实数，并且是负的，单位冲激响应就是两个衰减的指数之差，这时系统称为过阻尼的(overdamped)。当 $\zeta = 1$ 时， $c _ { 1 } = c _ { 2 }$ ，这时系统称为临界阻尼的(critically damped)。二阶系统在不同 $\pmb { \zeta }$ 值下的单位冲激响应(乘以 $1 / \omega _ { n } )$ 如图6.22(a)所示。

对于 $\zeta \neq 1$ ，二阶系统的阶跃响应可由式(6.

22(a)所示。

对于 $\zeta \neq 1$ ，二阶系统的阶跃响应可由式(6.37)算出，其表达式是

$$
s ( t ) = h ( t ) * u ( t ) = \left\{ 1 + M \left[ { \frac { \mathrm { e } ^ { c _ { 1 } t } } { c _ { 1 } } } - { \frac { \mathrm { e } ^ { c _ { 2 } t } } { c _ { 2 } } } \right] \right\} u ( t )\tag{6.41}
$$

对于 $\zeta = 1$ ，利用式(6.39)可得

$$
s ( t ) = [ 1 - \mathrm { e } ^ { - \omega _ { n } t } - \omega _ { n } t \mathrm { e } ^ { - \omega _ { n } t } ] u ( t )\tag{6.42}
$$

在几个不同的 $\pmb { \zeta }$ 值下，二阶系统的阶跃响应，绘于图6.22(b)。

42}
$$

在几个不同的 $\pmb { \zeta }$ 值下，二阶系统的阶跃响应，绘于图6.22(b)。从该图可以看出，在欠阻尼情况下，阶跃响应既有超量(overshoot)(即阶跃响应超过它的终值)，又呈现出振荡。当 $\zeta = 1$ 时，阶跃响应是在没有超量的情况下所能得到的最快的响应(也即最短的上升时间)，从而有最短的建立时间。随着 $\pmb { \zeta }$ 的增加(超过1)，响应愈来愈慢，这一点可以从式(6.34)和式(6.41)看出。

34)和式(6.41)看出。随着 $\pmb { \zeta }$ 的增加， $c _ { 1 }$ 的模越来越小，而 $c _ { 2 }$ 的模则增大，因此虽然与 $\mathbf { e } ^ { c _ { 2 } t }$ 有关的时间常数 $\left( 1 / 1 c _ { 2 } \mid \right)$ 减小了，但与 $\mathbf { e } ^ { c _ { 1 } t }$ 有关的时间常数 $( 1 / | c _ { 1 } | )$ 增大了。结果，在式(6.41)中涉及 $\boldsymbol { \mathbf { e } } ^ { c _ { 1 } t }$ 的这一项要用一个较长的时间衰减到零，因此正是与该项有关的时间常数决定了阶跃响应的建立时间。于是，对于大的 $\pmb { \zeta }$ 值，阶跃响应就要用较长的时间才能建立起来。

于是，对于大的 $\pmb { \zeta }$ 值，阶跃响应就要用较长的时间才能建立起来。用弹簧-减震器这个力学系统的例子来说，当衰减系数b增大，使 $\pmb { \zeta }$ 超过临界值1时[见式(6.33)]，该质量的运动变得愈来愈迟纯。

(a)

图6.22 不同阻尼系数 $\pmb { \zeta }$ 下的二阶系统响应。（a)单位冲激响应；(b)阶跃响应

---

## 第 314 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因此，对数模特性的低频渐近线是0 dB线，而高频渐近线则有一个每隔十倍频程-40 dB的斜率；也就是说，当ω每增加10倍时， $\mid H ( \mathrm { j } \omega )$ I就下降40dB。另外，两条渐近线在 ${ \boldsymbol { \omega } } = { \boldsymbol { \omega } } _ { n }$ 处相交。因此得出，对 $\omega \leqslant \omega _ { n }$ ，可以利用式(6.44)给出的近似，对对数模特性求得一个直线渐近近似。为此， $\omega _ { n }$ 称为二阶系统的转折频率。近似特性用虚线也画在图6.23中。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 1 0 \log _ { 1 0 } \left\{ \bigg [ 1 - \bigg ( \frac { \omega } { \omega _ { n } } \bigg ) ^ { 2 } \bigg ] ^ { 2 } + 4 \zeta ^ { 2 } \bigg ( \frac { \omega } { \omega _ { n } } \bigg ) ^ { 2 } \right\}\tag{6.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq \left\{ \begin{array} { l l } { 0 , \qquad } & { \omega \ll \omega _ { n } } \\
 { - 4 0 \log _ { 1 0 } \omega + 4 0 \log _ { 1 0 } \omega _ { n } , \qquad } & { \omega \gg \omega _ { n } } \end{array} \right.\tag{6.44}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图6.23 在几个不同阻尼系数ζ值下，二阶系统的伯德图
Context: 另外，也能求得 $\sphericalangle H ( \mathrm { j } \omega )$ 的一个直线近似， $\sphericalangle H ( \mathrm { j } \omega )$ 的准确表示式可由式(6.33)得到

[图像描述] part02_2910d669eb2ab59d44607bd9b0283594c925e91c3cda9d92e3a8303af31207b8.jpg

滤波器幅频曲线20log|H(jΩ)|，标ζ=0.1、0.4、1、5多条曲线，低频平坦后滚降。

[图像描述] part02_fb0b45188e96055f2f8a90ec28d8c5f7850446635c6c71e0945c156596056d8e.jpg

相位曲线∠H(jω)，标ζ=0.1、0.4、1、5等阻尼比及渐近线。

最后，正如已经说过的，ω。的值本质上只是控制响应h(t)和s(t)的时间尺度。例如，在欠 $\omega _ { n }$ 阻尼情况下，ω。愈大，作为t的函数的单位冲激响应在时间上更为压缩，并且h(t)和s(t)中的振 $\omega _ { n }$ 荡频率就更高。事实上，从式(6.40)中可以看到，h(t)和s(t)中的振荡频率是 $\omega _ { n } \ \sqrt { 1 - \zeta ^ { 2 } }$ ，它就是随着 $\omega _ { n }$ 增加而增加的。然而，应当注意，这个频率明显地与阻尼系数有关，而且不等于(而是小于) ${ \pmb { \omega } } _ { \pmb { n } }$ ，除非在 $\zeta = 0$ 的无阻尼情况下，才等于 $\omega _ { n }$ 。由于这个原因，传统上就把这个参数 $\omega _ { n }$ 称为无阻尼自然频率。

由于这个原因，传统上就把这个参数 $\omega _ { n }$ 称为无阻尼自然频率。对于上述弹簧-减震器的例子来说，就是当减震器不存在时，该质量的振荡频率就等于 $\omega _ { n }$ ，而当加入减震器后，振荡频率下降。

在图6.23中画出了由式(6.33)给出的频率响应对于几个不同ζ值的伯德图。和一阶系统中一样，由对数频率坐标导出对数模特性的高、低频率的线性渐近线。具体而言，由式(6.

和一阶系统中一样，由对数频率坐标导出对数模特性的高、低频率的线性渐近线。具体而言，由式(6.33)可得

$$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 1 0 \log _ { 1 0 } \left\{ \bigg [ 1 - \bigg ( \frac { \omega } { \omega _ { n } } \bigg ) ^ { 2 } \bigg ] ^ { 2 } + 4 \zeta ^ { 2 } \bigg ( \frac { \omega } { \omega _ { n } } \bigg ) ^ { 2 } \right\}\tag{6.43}
$$

从这个表示式可以导出高、低频率两条线性渐近线为

$$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| \simeq \left\{ \begin{array} { l l } { 0 , \qquad } & { \omega \ll \omega _ { n } } \\
 { - 4 0 \log _ { 1 0 } \omega + 4 0 \log _ { 1 0 } \omega _ { n } ,

\qquad } & { \omega \gg \omega _ { n } } \end{array} \right.\tag{6.44}
$$

因此，对数模特性的低频渐近线是0 dB线，而高频渐近线则有一个每隔十倍频程-40 dB的斜率；也就是说，当ω每增加10倍时， $\mid H ( \mathrm { j } \omega )$ I就下降40dB。另外，两条渐近线在 ${ \boldsymbol { \omega } } = { \boldsymbol { \omega } } _ { n }$ 处相交。因此得出，对 $\omega \leqslant \omega _ { n }$ ，可以利用式(6.44)给出的近似，对对数模特性求得一个直线渐近近似。为此， $\omega _ { n }$ 称为二阶系统的转折频率。近似特性用虚线也画在图6.23中。





另外，也能求得 $\sphericalangle H ( \mathrm { j } \omega )$ 的一个直线近似， $\sphericalangle H ( \mathrm { j } \omega )$ 的准确表示式可由式(6.33)得到

---

## 第 315 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = 1 + 2 \zeta \left( { \frac { \mathrm { j } \omega } { \omega _ { n } } } \right) + \left( { \frac { \mathrm { j } \omega } { \omega _ { n } } } \right) ^ { 2 }\tag{6.50}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left| H ( \mathrm { j } \omega _ { \mathrm { m a x } } ) \right| = \frac { 1 } { 2 \zeta \sqrt { 1 - \zeta ^ { 2 } } }\tag{6.48}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathcal { * } H ( \mathrm { j } \omega ) = - \arctan \left( \frac { 2 \zeta ( \omega / \omega _ { n } ) } { 1 - ( \omega / \omega _ { n } ) ^ { 2 } } \right)\tag{6.45}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = 1 + \mathrm { j } \omega \tau\tag{6.49}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { \mathrm { m a x } } = \omega _ { n } \sqrt { 1 - 2 \zeta ^ { 2 } }\tag{6.47}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \mathcal { X } H ( \mathbf { j } \omega ) \simeq \left\{ \begin{array} { l l } { 0 , \qquad } & { \omega \leqslant 0 . 1 \omega _ { n } } \\
 { - \frac { \pi } { 2 } \left[ \log _ { 1 0 } \left( \frac { \omega } { \omega _ { n } } \right) + 1 \right] , \qquad } & { 0 . 1 \omega _ { n } \leqslant \omega \leqslant 1 0 \omega _ { n } } \\
 { - \pi , \qquad } & { \omega \geqslant 1 0 \omega _ { n } } \end{array} \right. } \end{array}\tag{6.46}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 2 0 \log _ { 1 0 } \left| \frac { 1 } { H ( \mathrm { j } \omega ) } \right|
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re H ( \mathrm { j } \omega _ { n } ) = - \frac { \pi } { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Q = { \frac { 1 } { 2 5 } }
$$

$$
\mathcal { * } H ( \mathrm { j } \omega ) = - \arctan \left( \frac { 2 \zeta ( \omega / \omega _ { n } ) } { 1 - ( \omega / \omega _ { n } ) ^ { 2 } } \right)\tag{6.45}
$$

对文 $H ( \mathrm { j } \omega )$ 的近似式是

$$
\begin{array} { r } { \mathcal { X } H ( \mathbf { j } \omega ) \simeq \left\{ \begin{array} { l l } { 0 , \qquad } & { \omega \leqslant 0 . 1 \omega _ { n } } \\
 { - \frac { \pi } { 2 } \left[ \log _ { 1 0 } \left( \frac { \omega } { \omega _ { n } } \right) + 1 \right] , \qquad } & { 0 . 1 \omega _ { n } \leqslant \omega \leqslant 1 0 \omega _ { n } } \\
 { - \pi , \qquad } & { \omega \geqslant 1 0 \omega _ { n } } \end{array} \right. } \end{array}\tag{6.46}
$$

它也画在图6.

\end{array}\tag{6.46}
$$

它也画在图6.23中 $^ \circ$ 注意，在转折频率 $\omega = \omega _ { n }$ 处，近似值和真正值又相等，且为

$$
\Re H ( \mathrm { j } \omega _ { n } ) = - \frac { \pi } { 2 }
$$

对于二阶系统，其渐近线式(6.44)和式(6.46)与 $\pmb { \zeta }$ 无关，而 $\mid H ( \mathrm { j } \omega )$ 1和文 $H ( \mathrm { j } \omega )$ 的真正图形变化肯定是与 $\pmb { \zeta }$ 有关的，注意到这一点是很重要的。因为如果要想在一个渐近近似的特性上画出准确的图(特别是在转折频率附近)，就必须考虑到这一点，才能把一张近似图修改得与真正的图更为一致。这个差别在 $\pmb { \zeta }$ 值较小时最为明显;

这个差别在 $\pmb { \zeta }$ 值较小时最为明显;特别是，在这种情况下，真正的对数模特性在 $\omega = \omega _ { n }$ 附近有一个峰值。事实上，利用式(6.43)直接计算可以证明，当 $\zeta < \sqrt { 2 } / 2 { \approx } 0 . 7 0 7$ 时， $\mid H ( \mathrm { j } \omega )$ 1在

$$
\omega _ { \mathrm { m a x } } = \omega _ { n } \sqrt { 1 - 2 \zeta ^ { 2 } }\tag{6.47}
$$

处有一个最大值，其值为

$$
\left| H ( \mathrm { j } \omega _ { \mathrm { m a x } } ) \right| = \frac { 1 } { 2 \zeta \sqrt { 1 - \zeta ^ { 2 } } }\tag{6.48}
$$

然而，对于 $\zeta > 0 . 7 0 7$ $H ( \mathrm { j } \omega )$ 从 ${ \pmb { \omega } } = { \bf 0 }$ 开始，随 $\pmb { \omega }$ 的增加而单调衰减。

$H ( \mathrm { j } \omega )$ 可能有一个峰值这一点在设计频率选择性滤波器和选频放大器中是非常重要的。在某些应用中，可能想要设计这样一种电路，使其频率响应的模在某一给定频率上有一个陡峭的尖峰，从而能在某一较窄的频率范围内，对一些正弦信号提供选频性放大。这种电路用品质因数(quality) $Q$ 来衡量峰值的尖锐程度。对于一个由式(6.31)描述的二阶电路， $Q$ 通常取为

$$
Q = { \frac { 1 } { 2 5 } }
$$

并且由图6.23和式(6.48)可见，这个定义有这样的性质：系统中阻尼愈小， $| H ( \mathrm { j } \omega )$ 中的峰值就愈尖锐。

6.5.

6.5.3 有理型频率响应的伯德图

本节一开始曾指出过，一阶和二阶系统都能用来作为基本单元，以构成更复杂的，具有有理型频率响应的线性时不变系统。本节给出的伯德图基本上提供了为构成任何一个有理型频率响应的伯德图所需的全部信息。具体而言，这一节已经讨论了由式(6.22)和式(6.33)给出的频率响应的伯德图。另外，对于具有如下频率响应形式：

$$
H ( \mathrm { j } \omega ) = 1 + \mathrm { j } \omega \tau\tag{6.49}
$$

和

$$
H ( \mathrm { j } \omega ) = 1 + 2 \zeta \left( { \frac { \mathrm { j } \omega } { \omega _ { n } } } \right) + \left( { \frac { \mathrm { j } \omega } { \omega _ { n } } } \right) ^ { 2 }\tag{6.50}
$$

的伯德图(见图6.20和图6.

50}
$$

的伯德图(见图6.20和图6.23)就能很快得到，因为

$$
2 0 \log _ { 1 0 } \left| H ( \mathrm { j } \omega ) \right| = - 2 0 \log _ { 1 0 } \left| \frac { 1 } { H ( \mathrm { j } \omega ) } \right|
$$
