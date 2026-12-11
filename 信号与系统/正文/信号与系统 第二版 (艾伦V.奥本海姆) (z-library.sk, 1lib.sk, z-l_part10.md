# 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l

> 来源文件：`信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf` ｜ 索引版本：version-1 ｜ 第 10/14 部分

---

## 第 426 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y [ n ] = \hat { \nu } _ { 1 } \{ n ] + \hat { \nu } _ { 2 } \{ n - 1 \}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H _ { 0 } ( { \mathrm { e } } ^ { \mathrm { { \ j } } \omega } ) = \left\{ { \begin{array} { l l } { 1 , } & { | \omega | \leqslant { \frac { \pi } { 2 } } } \\
 { 0 , } & { { \frac { \pi } { 2 } } < \omega \leqslant \pi } \end{array} } \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\hat { \nu } _ { i } [ n ] = \left\{ \begin{array} { l l } { { \nu _ { i } \left[ \frac { n } { 2 } \right] , } } & { { n = 0 , \pm 2 , \pm 4 , \pm 6 , \cdot \cdot \cdot } } \\
 { { 0 , } } & { { \ddagger \nmid \mathrm { t } \mathrm { i } } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { Y ( \mathrm { e } ^ { j \omega } ) = \left\{ \begin{array} { l l } { X ( \mathrm { e } ^ { \mathrm { j } ( \omega - \frac { \pi } { 2 } ) } ) , } & { \frac { \pi } { 2 } < \omega \leqslant \frac { 3 \pi } { 4 } } \\
 { X ( \mathrm { e } ^ { \mathrm { j } ( \omega + \frac { \pi } { 2 } ) } ) , } & { - \frac { 3 \pi } { 4 } < \omega \leqslant - \frac { \pi } { 2 } } \\
 { 0 , } & { \frac { \mathcal { H } \mathcal { H } } { 4 } } \end{array} \right. } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.20
Context: 基本题

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.18
Context: 试确定在系统S中所用的 $p [ n ]$ ，以使得 ${ \pmb g } [ { \pmb n } ]$ 代表 $\nu _ { 1 } \left[ n \right]$ 和 $\nu _ { 2 } \left[ n \right]$ 的频分多路复用。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w ( t ) = \frac { 1 } { 2 } x ( t ) + \frac { 1 } { 2 } x ( t ) \cos ( 2 \omega _ { \cdot } t + 2 \theta _ { \cdot } )
$$

8.18 设 $\pmb { x } [ \pmb { n } ]$ 是一个实值序列，其傅里叶变换 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = 0 , \mathrm { } \omega \geq \pi ^ { 4 }$ ，现在想要得到一个信号 $\gamma [ n ]$ ，它的傅里叶变换在 $- \pi < \omega \leqslant \pi \vert$ 内为

$$
\begin{array} { r } { Y ( \mathrm { e } ^ { j \omega } ) = \left\{ \begin{array} { l l } { X ( \mathrm { e } ^ { \mathrm { j } ( \omega - \frac { \pi } { 2 } ) } ) , } & { \frac { \pi } { 2 } < \omega \leqslant \frac { 3 \pi } { 4 } } \\
 { X ( \mathrm { e } ^ { \mathrm { j } ( \omega + \frac { \pi } { 2 } ) } ) , } & { - \frac { 3 \pi } { 4 } < \omega \leqslant - \frac { \pi } { 2 } } \\
 { 0 , } & { \frac { \mathcal { H } \mathcal { H } } { 4 } } \end{array} \right.

} & { \frac { \mathcal { H } \mathcal { H } } { 4 } } \end{array} \right. } \end{array}
$$

图 P8.18所示的系统用于从 ${ \pmb x } [ { \pmb n } ]$ 得到 $\pmb { y } [ \pmb { n } ]$ 。试确定要使该系统正常工作，图中滤波器的频率响应$H ( \mathrm { { e } ^ { j \omega } ) }$ 必须满足什么限制。

8.19 考虑10 路任意实值序列 $\pmb { x } _ { i } [ n ] , i = 1 , 2 , \cdots ,

8.19 考虑10 路任意实值序列 $\pmb { x } _ { i } [ n ] , i = 1 , 2 , \cdots , 1 0 _ { \circ }$ 假设每 $- \pmb { x } _ { i } [ \pmb { n } ]$ 都以因子N增采样，然后用载波频率$\omega _ { i } = i \pi / 1 0$ 进行正弦幅度调制，现在再将这10路已调信号加在一起以构成频分多路复用信号，为使每一路 ${ \pmb x } _ { i } [ { \pmb n } ]$ 都能从这个频分多路复用信号 $\gamma [ N ]$ 中恢复，试确定N值。

8.

8.20 设 $\nu _ { \mathrm { 1 } } \left[ n \right]$ 和 $\nu _ { 2 } [ n ]$ 是两个通过采样(无混叠)连续时间信号而得来的序列，设

$$
y [ n ] = \hat { \nu } _ { 1 } \{ n ] + \hat { \nu } _ { 2 } \{ n - 1 \}
$$

是一个时分多路复用信号，式中i[n]，i=1，2为

$$
\hat { \nu } _ { i } [ n ] = \left\{ \begin{array} { l l } { { \nu _ { i } \left[ \frac { n } { 2 } \right] , } } & { { n = 0 , \pm 2 , \pm 4 , \pm 6 , \cdot \cdot \cdot } } \\
 { { 0 , } } & { { \ddagger \nmid \mathrm { t } \mathrm { i } } } \end{array} \right.

\cdot \cdot \cdot } } \\
 { { 0 , } } & { { \ddagger \nmid \mathrm { t } \mathrm { i } } } \end{array} \right.
$$

信号 $\pmb { y } [ \pmb { n } ]$ 由图P8.20所示的系统 S处理，得到信号 ${ \pmb g } [ { \pmb n } ]$ 。对于在S中所用的这两个滤波器，有

$$
H _ { 0 } ( { \mathrm { e } } ^ { \mathrm { { \ j } } \omega } ) = \left\{ { \begin{array} { l l } { 1 , } & { | \omega | \leqslant { \frac { \pi } { 2 } } } \\
 { 0 , } & { { \frac { \pi } { 2 } } < \omega \leqslant \pi } \end{array} } \right.
$$

试确定在系统S中所用的 $p [ n ]$ ，以使得 ${ \pmb g } [ { \pmb n } ]$ 代表 $\nu _ { 1 } \left[ n \right]$ 和 $\nu _ { 2 } \left[ n \right]$ 的频分多路复用。

图 P8.18

图 P8.20

基本题

8.21 在8.1 节和8.

图 P8.18

图 P8.20

基本题

8.21 在8.1 节和8.2节分析图8.8的正弦幅度调制和解调系统时都假设载波信号的相位 $\pmb { \theta } _ { c }$ 为零。

(a) 对于在该图中任意相位 $\pmb { \theta } _ { c }$ 的一般情况 $\mathcal { \textbf { F } }$ ，证明在解调系统中的信号可以表示成

$$
w ( t ) = \frac { 1 } { 2 } x ( t ) + \frac { 1 } { 2 } x ( t ) \cos ( 2 \omega _ { \cdot } t + 2 \theta _ { \cdot } )
$$

(b) 若 $\pmb { x } ( \pmb { t } )$ 的频谱在 $| _ { \omega } | \geqslant _ { \omega _ { M } }$ 为零，试确定 $\omega _ { \mathrm { c o } } [$ 图8.

8(b)中理想低通滤波器的截止频率]、 $\pmb { \omega } _ { c }$ (载波频率)和 $\omega _ { M }$ 三者之间的关系，以使得该低通滤波器的输出正比于 ${ \pmb x } ( t )$ 。所得答案与载波相位 $\pmb { \theta } _ { c }$ 有关吗？

8.22 图 P8.22(a)示出一个系统，其输入是 ${ \pmb x } ( t )$ ，输出是 $\boldsymbol { y } ( t )$ ，输入信号的傅里叶变换 $X ( \mathrm { j } \omega )$ 如图 P8.22(b)所示，试确定并画出 $\boldsymbol { y } ( t )$ 的频谱 $Y ( \mathbf { j } \omega )$

---

## 第 427 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { M } + \Delta \omega < \omega _ { \mathrm { c o } } < 2 \omega _ { c } + \Delta \omega - \omega _ { M }
$$ (a)证明:在解调器中低通滤波器的输出正比于 $\pmb { x } ( t ) \cos ( \Delta \omega t )$ 0

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.24
Context: (c) 在 y(t)仍正比于 $x ( t ) \cos \big ( \omega _ { c } t + \theta _ { c } \big )$ 的前提下，确定与T有关的 $\omega _ { M }$ 最大容许值。 第 8 章 通信系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = x ( t ) \cos \omega _ { c } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { M } + \Delta \omega < \omega _ { \mathrm { c o } } < 2 \omega _ { c } + \Delta \omega - \omega _ { M }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.22
Context: 信号与系统(第二版) 8.23 在8.2节中曾讨论过，在正弦幅度调制系统中调制器和解调器载波之间在相位上不同步所带来的影响，并指出，解调器的输出要受到一个相位差的余弦的衰减，尤其是当相位差为π2时，解调器输出为零。本题要说明，调制器和解调器之间频率上的同步也很重要。考虑图8.8的幅度调制和解调系统，$\pmb { \theta } _ { c } = 0$ 而解调器载波在频率上有一个变化，从而使

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
w ( t ) = y ( t ) \cos \omega _ { d } t
$$

[图像描述] part03_94878b7358441b5ec9454e66a9f582f6b29d48deba1068567e43c6d038f68bef.jpg

三角频谱X(jω)，-ωM至ωM三角形、0处峰1。

图 P8.22

8.23 在8.2节中曾讨论过，在正弦幅度调制系统中调制器和解调器载波之间在相位上不同步所带来的影响，并指出，解调器的输出要受到一个相位差的余弦的衰减，尤其是当相位差为π2时，解调器输出为零。本题要说明，调制器和解调器之间频率上的同步也很重要。考虑图8.8的幅度调制和解调系统，$\pmb { \theta } _ { c } = 0$ 而解调器载波在频率上有一个变化，从而使

$$
w ( t ) = y ( t ) \cos \omega _ { d } t
$$

其中，

$$
y ( t ) = x ( t ) \cos \omega _ { c } t
$$

将调制器和解调器之间的频率差记为 $\Delta \omega ($ 即 $\omega _ { d } - \omega _ { c } = \Delta \omega )$ 。同时假设 ${ \pmb x } ( t )$ 是带限的，而有 $X ( \mathrm { j } \omega ) = 0 ,

同时假设 ${ \pmb x } ( t )$ 是带限的，而有 $X ( \mathrm { j } \omega ) = 0 , \ | \omega | \geqslant \omega _ { M }$ ，并假定解调器中低通滤波器的截止频率 ${ \pmb { \omega } } _ { \mathrm { e } } ^ { } \mathrm { _ { \mathrm { 0 } } }$ 满足下列不等式：

$$
\omega _ { M } + \Delta \omega < \omega _ { \mathrm { c o } } < 2 \omega _ { c } + \Delta \omega - \omega _ { M }
$$



(a)证明:在解调器中低通滤波器的输出正比于 $\pmb { x } ( t ) \cos ( \Delta \omega t )$ 0

图 P8.23

(b)若x(t)的频谱如图P8.23所示，画出解调器输出的频谱。

8.24 图 P8.

23

(b)若x(t)的频谱如图P8.23所示，画出解调器输出的频谱。

8.24 图 P8.24示出一个用于正弦幅度调制的系统，其中 ${ \pmb x } ( { \pmb t } )$ 是带限的，其最高频率为 $\omega _ { M }$ ，即 $X ( \mathrm { j } \omega ) = 0$ $| \omega | > \omega _ { M \circ }$ 如图所指出的，信号s(t)是一个周期为T的周期冲激串，不过对于 $\pmb { t = 0 }$ 有一个偏移 $\Delta _ { \circ }$ 系统 $\pmb { H } ( \mathrm { j } \omega )$ 是一个带通滤波器。

(a) 若 $\Delta = 0 , \omega _ { M } = \pi / 2 T , \omega _ { l } = \pi / T$ 和 ${ \omega } _ { h } = 3 \pi { T }$ ，证明 $\cdot y ( t )$ 正比于 ${ \pmb x } ( t ) \cos { \omega _ { c } t } , ~ { \pmb \omega } _ { c } = 2 \pi { \pmb T } _ { c }$

(b) 如果 $\omega _ { M } ,

~ { \pmb \omega } _ { c } = 2 \pi { \pmb T } _ { c }$

(b) 如果 $\omega _ { M } , \omega _ { l }$ 和 ${ \pmb { \omega } } _ { h }$ 与(a)中给出的相同，但 $\Delta$ 不一定为零，证明 $\cdot y ( t )$ 正比于 $x \big ( t \big ) \cos \big ( \omega _ { c } t + \theta _ { c } \big )$ ，并用T和 $\Delta$ 来确定 ${ \pmb { \omega } } _ { c }$ 和 $\pmb { \theta } _ { c }$ o

(c) 在 y(t)仍正比于 $x ( t ) \cos \big ( \omega _ { c } t + \theta _ { c } \big )$ 的前提下，确定与T有关的 $\omega _ { M }$ 最大容许值。

图 P8.24

---

## 第 428 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { Y ( \mathrm { j } \omega ) = X ( \mathrm { j } ( \omega - \omega _ { M } ) ) , \quad \omega > 0 } } \\
 { { Y ( \mathrm { j } \omega ) = X ( \mathrm { j } ( \omega + \omega _ { M } ) ) , \quad \omega < 0 } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.26
Context: 证明：图P8.26所示系统可用于从 $\boldsymbol { y } ( t )$ 中恢复出x(t)，而无须知道调制器相位 $\pmb { \theta } _ { c }$ o 8.27 在8.2.2节中讨论过，非同步调制-解调需要加入载波信号，使得已调信号具有如下形式：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.25
Context: 8.25 在语音通信中，为了保密，最常使用的一种系统是语音加密器(speech scrambler)。正如图 P8.25(a)所说明的，该系统的输入是正常的语音信号 ${ \pmb x } ( t )$ ，而输出是加密以后的 $y ( t )$ 。信号 $\gamma ( t )$ 被发送出去，然后在接收机中解密。 假定输入至加密器的所有输入都是实信号且带限于频率 $\omega _ { M }$ ，即 $X ( \mathrm { j } \omega ) = 0 , \mid \omega \mid > \omega _ { M } ,$ 。当给定任何一个这样的输入以后，加密器就把这个输入信号的频谱变换到不同的频带内。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = [ A + x ( t ) ] \cos ( \omega _ { c } t + \theta _ { c } )\tag{P8.27-1}
$$

$ 。当给定任何一个这样的输入以后，加密器就把这个输入信号的频谱变换到不同的频带内。另外，输出信号也是实信号，且带限于同一频带，即 $Y ( \mathbf { j } \omega ) = 0 , \ | \omega | > \omega _ { M }$ 。对该加密器来说，其具体的变换算法是

8.25 在语音通信中，为了保密，最常使用的一种系统是语音加密器(speech scrambler)。正如图 P8.25(a)所说明的，该系统的输入是正常的语音信号 ${ \pmb x } ( t )$ ，而输出是加密以后的 $y ( t )$ 。信号 $\gamma ( t )$ 被发送出去，然后在接收机中解密。

图 P8.25

假定输入至加密器的所有输入都是实信号且带限于频率 $\omega _ { M }$ ，即 $X ( \mathrm { j } \omega ) = 0 , \mid \omega \mid > \omega _ { M } ,$ 。当给定任何一个这样的输入以后，加密器就把这个输入信号的频谱变换到不同的频带内。另外，输出信号也是实信号，且带限于同一频带，即 $Y ( \mathbf { j } \omega ) = 0 , \ | \omega | > \omega _ { M }$ 。对该加密器来说，其具体的变换算法是

$$
\begin{array} { l } { { Y ( \mathrm { j } \omega ) = X ( \mathrm { j } ( \omega - \omega _ { M } ) ) ,

\quad \omega > 0 } } \\
 { { Y ( \mathrm { j } \omega ) = X ( \mathrm { j } ( \omega + \omega _ { M } ) ) , \quad \omega < 0 } } \end{array}
$$

(a) 若 X(jω)如图 P8.25(b)所示，画出加密后信号 $\boldsymbol { y } ( t )$ 的频谱。

(b)利用放大器、乘法器、相加器、振荡器，以及你认为必要的无论什么类型的理想滤波器，画出这样一个理想加密器的方框图。

(c)再次利用放大器、乘法器、相加器、振荡器和各种理想滤波器，画出相应的解密器的方框图。

8.26 在8.2.

8.26 在8.2.2 节中讨论过， $\begin{array} { r } { \mathbf { \boldsymbol { y } } ( t ) = \left[ \mathbf { \boldsymbol { x } } ( t ) + A \right] \cos ( \omega _ { c } t + \mathbf { \boldsymbol { \theta } } _ { c } ) } \end{array}$ 这种形式的幅度调制信号的非同步解调要用一个包络检波器。还有另外一种解调系统，它也不要求相位同步，但要求频率同步，该系统如图P8.26方框图所示。两个低通滤波器截止频率都为 ${ \pmb { \omega } } _ { \mathfrak { c } }$ ，信号 $y ( t ) = \left[ x ( t ) + A \right] \cos \left( \omega _ { c } t + \theta _ { c } \right)$ ，其中 $\pmb { \theta } _ { c }$ 为常数但大小未知。信号 ${ \pmb x } ( t )$ 带限于 $\omega _ { M }$ ，即 $X ( \mathrm { j } \omega ) = 0 ,

信号 ${ \pmb x } ( t )$ 带限于 $\omega _ { M }$ ，即 $X ( \mathrm { j } \omega ) = 0 , \ | \omega | > \omega _ { M }$ 且 $\omega _ { M } < \omega _ { c }$ 。与利用包络检波器的要求相同，对所有的t， $[ x ( t ) + A ] > 0 _ { < }$

证明：图P8.26所示系统可用于从 $\boldsymbol { y } ( t )$ 中恢复出x(t)，而无须知道调制器相位 $\pmb { \theta } _ { c }$ o

图 P8.26

8.27 在8.2.2节中讨论过，非同步调制-解调需要加入载波信号，使得已调信号具有如下形式：

$$
y ( t ) = [ A + x ( t ) ] \cos ( \omega _ { c } t + \theta _ { c } )\tag{P8.27-1}
$$

其中，对所有t， $[ A + x ( t ) ] > 0 _ { \circ }$ 载波的存在意味着需要发射更大的功率，也表明了这种系统的低效率。

(a) 设 $x ( t ) = \cos \omega _ { M } t , \ \omega _ { M } < \omega _ { c }$ 且 $[ A + x ( t ) ] > 0$ 。对一个周期为T的周期信号 $y ( t )$ ，其平均功率定义为 $P _ { y } = ( 1 / T ) \int _ { T } y ^ { 2 } ( t ) \mathrm { d } t ,$ 。试对式(P8.27-1)的信号 ${ \boldsymbol { y } } ( t )$ 确定并画出 $P _ { y }$ 。要将答案结果表示成调制指数m的函数;调制指数定义为x(t)的最大绝对值除以 $A _ { c }$

---

## 第 429 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.28
Context: (b)若 X(jω)为纯虚数，如图P8.28(b)所示，试画出该系统的 $Y _ { 1 } ( \mathrm { j } \omega ) , Y _ { 2 } ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ ，并说明这种情况下也是仅仅保留了上边带。 8.29单边带调制最常用在点对点的语音通信中。它有很多优点，其中包括功率利用率高，带宽节省，以及对于信道中的某些随机衰落不敏感等。在双边带载波抑制(DSB/SC)系统中，调制信号的频谱在发射频谱中全部出现在两个地方。

在双边带载波抑制(DSB/SC)系统中，调制信号的频谱在发射频谱中全部出现在两个地方。单边带调制除掉了这一冗余度，因此节省频带并提高了余下的要发射频谱部分内的信(号)噪(声)比。

(b)一个幅度已调信号的传输效率定义为该信号的边带功率与信号的总功率之比。如果 $x \left( t \right) =$ $\cos \omega _ { M } t , \omega _ { M } < \omega _ { c }$ ,且 $\textstyle { \left[ A + x ( t ) \right] > 0 }$ ，作为调制指数m的函数，确定并画出已调信号的效率。

8.28 在8.4节中讨论了利用90°相移网络来实现单边带调制，并在图8.21和图8.22中具体画出了这个系统，以及为保留下边带所要求的有关频谱。

图P8.28(a)示出一个为保留上边带的对应系统。

(a) 若 X(jω)与图 8.22 中相同，试画出该系统的 $Y _ { 1 } ( \mathrm { j } \omega ) , Y _ { 2 } ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ ，并说明仅仅保留了上边带。

(b)若 X(jω)为纯虚数，如图P8.

(b)若 X(jω)为纯虚数，如图P8.28(b)所示，试画出该系统的 $Y _ { 1 } ( \mathrm { j } \omega ) , Y _ { 2 } ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ ，并说明这种情况下也是仅仅保留了上边带。

图 P8.28

8.29单边带调制最常用在点对点的语音通信中。它有很多优点，其中包括功率利用率高，带宽节省，以及对于信道中的某些随机衰落不敏感等。在双边带载波抑制(DSB/SC)系统中，调制信号的频谱在发射频谱中全部出现在两个地方。单边带调制除掉了这一冗余度，因此节省频带并提高了余下的要发射频谱部分内的信(号)噪(声)比。

图P8.29(a)示出了产生幅度调制的单边带信号的两个系统。

图P8.29(a)示出了产生幅度调制的单边带信号的两个系统。该图上部的系统可以产生保留下边带的单边带信号，而下部的系统则用于产生保留上边带的单边带信号。

(a)若X(jω)如图P8.29(b)所示，确定并画出下边带已调信号的傅里叶变换 $S ( \mathrm { j } \omega )$ 和上边带已调信号 的傅里叶变换 $R ( \mathrm { j } \omega )$ 。假定 $\omega _ { c } > \omega _ { 3 }$ o

上边带调制方案在语音通信中特别有用，因为任何实际滤波器在截止频率 ${ \pmb { \omega } } _ { c }$ 附近都有一个有限的过渡带。

由于语音信号在 ${ \pmb { \omega } } = { \pmb 0 }$ 附近(即对 $\left| \omega \right| < \omega _ { \mathrm { l } } = 2 \pi \times 4 0 ~ \mathrm { H z } )$ 没有多少能量，因此在这个区域可以容许很小的失真。

(b)产生单边带信号的另一种方法称为移相法(phase-shift method)，如图 P8.29(c)所示。证明：用这种方法产生的单边带信号正比于由图P8.29(a)的下边带调制方案所产生的信号即 $p ( t )$ 正比于$\pmb { s } ( t ) \}$ o

(c)所有以上三个AM-SSB信号都可以用图P8.29(a)右边所示的方案解调。证明：只要接收机和发射机中的振荡器相位相同，并且 ${ \pmb w } = { \pmb \omega } _ { \pmb \epsilon }$ ，那么无论接收到的信号是s(t)，r(t)还是 $p ( t )$ ，解调器的输出都是x(t)。

当接收机中的振荡器与发射机中的振荡器不同相时产生的失真称为正交失真(quadrature distortion)，在数据通信中是最令人烦恼的。

8.30 用一个脉冲串载波的幅度调制可以按图P8.30(a)建模。该系统的输出是 $q ( t )$

(a)设x(t)是一带限信号，即有 $X ( \mathrm { j } \omega ) = 0 , \ | \omega | \geqslant \pi T$ ，如图P8.30(b)所示。确定并画出 $R ( \mathrm { j } \omega )$ 和 $Q ( \mathrm { j } \omega )$ 0

(b)求最大的Δ值，使得通过一个合适的滤波器 $\pmb { M } ( \mathrm { j } \omega )$ 后有 ${ \pmb w } ( t ) = { \pmb x } ( t )$ 0

(c) 确定并画出使 ${ \pmb w } ( t ) = { \pmb x } ( t )$ 的补偿滤波器 $\pmb { M } ( \mathrm { j } \omega )$ 0

---

## 第 430 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.29 图 P8.30
Context: 8.31 设 ${ \pmb x } [ { \pmb n } ]$ 是一离散时间信号，其频谱为 $X ( \mathrm { { e } ^ { j \omega } ) }$ ，并设 $p ( t )$ 是一个频谱为 $P ( \ j \omega )$ 的连续时间脉冲函数。现形成信号y(t)为

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 407

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( t ) = { \left\{ \begin{array} { l l } { \cos 8 \pi t , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \sharp \sharp \sharp } \end{array} \right. }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: hrm { j } \omega )$ 后有 ${ \pmb w } ( t ) = { \pmb x } ( t )$ 0 (c) 确定并画出使 ${ \pmb w } ( t ) = { \pmb x } ( t )$ 的补偿滤波器 $\pmb { M } ( \mathrm { j } \omega )$ 0 (b) 图 P8.29 图 P8.30 8.31 设 ${ \pmb x } [ { \pmb n } ]$ 是一离散时间信号，

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { \pmb x } ( t )$ 的补偿滤波器 $\pmb { M } ( \mathrm { j } \omega )$ 0 (b) 图 P8.29 图 P8.30 8.31 设 ${ \pmb x } [ { \pmb n } ]$ 是一离散时间信号，其频谱为 $X ( \mathrm { { e } ^ { j \omega } ) }$ ，并设 $p ( t )$ 是一个频谱为 $P ( \ j \omega )$ 的连续时间脉冲函数

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] p ( t - n )
$$

[图像描述] part03_3d3b5c3bb35e46f08c766b744be97a101c6911521d845dd28943dfbdf190b8bc.jpg

两个正交解调方框图，含cos与sin载波、1/2增益与低通滤波。

[图像描述] part03_9ade42b238f179f32b032f3346a0d5adf20be6ec4a6510a93b0450aacbc7e5c3.jpg

复解调系统方框图，x(t)分路乘cosωct与经H(jΩ)相移后乘sinωct，求和得y(t)。

(b)



图 P8.29
图 P8.30

8.31 设 ${ \pmb x } [ { \pmb n } ]$ 是一离散时间信号，其频谱为 $X ( \mathrm { { e } ^ { j \omega } ) }$ ，并设 $p ( t )$ 是一个频谱为 $P ( \ j \omega )$ 的连续时间脉冲函数。现形成信号y(t)为

$$
y ( t ) = \sum _ { n = - \infty } ^ { + \infty } x [ n ] p ( t - n )
$$

(a) 用 $X ( \ e ^ { \mathrm { j } \omega } )$ 和 $P ( \mathrm { j } \omega )$ 确定 $Y ( \mathrm { j } \omega )$ o

(b) 如果有

$$
p ( t ) = { \left\{ \begin{array} { l l } { \cos 8 \pi t , } & { 0 \leqslant t \leqslant 1 } \\
 { 0 , } & { \sharp \sharp \sharp } \end{array} \right. }

$$

试确定 $P ( \ j \omega )$ 和 $Y ( \mathrm { j } \omega )$ 0

8.32 考虑离散时间信号 ${ \pmb x } \left[ { \pmb n } \right]$ ，其傅里叶变换如图P8.32(a)所示。该信号被一个正弦序列所调制，如图 P8.32(b)所示。

(a) 确定并画出 $\gamma [ n ]$ 的傅里叶变换 $Y ( { \boldsymbol { \mathbf { e } } } ^ { \mathrm { j } \omega } )$

---

## 第 431 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.32 (c)
Context: 8.33 现在考虑一组离散时间信号 $x _ { i } [ n ] , i = 0 , 1 , 2 , 3$ 的频分多路复用。另外，每一路 ${ \pmb x } _ { i } [ { \pmb n } ]$ 都可能占满了整个频带 $\left( \mathbf { \nabla } - \pi < \omega < \pi \right)$ ，这些信号中的每一个增采样后的正弦调制既可以用双边带技术，也可以用单边带技术来实现。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: \hat { x } } [ n ] = x [ n ] ?$ 为保证可从 $\gamma [ n ]$ 中恢复出 ${ \pmb x } [ { \pmb n } ]$ ，有必要对 $\omega _ { c }$ 和 ${ \pmb \omega } _ { \mathrm { l p } }$ 施加任何限制吗？ 图 P8.32 (c) 8.33 现在考虑一组离散时间信号 $x _ { i } [ n ] , i = 0 , 1 , 2 , 3$ 的频分多路复用。另外，每一路 ${ \pmb x } _ { i } [ { \pmb n } ]$ 都可能占满了整个频带 $\left( \mathbf { \nabla

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.34
Context: 假设 ${ \boldsymbol { x } } ( t )$ 带限， $X ( \mathrm { j } \omega ) = 0 , \ | \omega | > \omega _ { \varkappa \mathfrak { c } }$ 试确定带通滤波器的参数A， ${ \pmb { \omega } } _ { l }$ 和 $\omega _ { h }$ ，使得 $y ( t )$ 就是用 ${ \boldsymbol { x } } ( t )$ 进行幅度调制的结果，即有 $y ( t ) = x ( t ) \cos \omega _ { c } t _ { \circ }$ 如果有，试给出对 $\omega _ { c }$ 和 $\omega _ { M }$ 的必要的限制。 8.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b) 图P8.32(c)是一个解调系统，对于什么样的 $\pmb { \theta } _ { c }$ ${ \pmb { \omega } } _ { \mathbf { l } _ { p } }$ 和 $\pmb { G }$ 值，将有 ${ \hat { x } } [ n ] = x [ n ] ?$ 为保证可从 $\gamma [ n ]$ 中恢复出 ${ \pmb x } [ { \pmb n } ]$ ，有必要对 $\omega _ { c }$ 和 ${ \pmb \omega } _ { \mathrm { l p } }$ 施加任何限制吗？

[图像描述] part03_6a9ff497cf1a463bb2a0b5033bb2db5acbf78ac6912d755a980333190e93aeed.jpg

调制方框图，x[n]乘cosω2n输出y[n]。

[图像描述] part03_ff4511f561a1b42b5ea6f7433b3ea4d9baaa1a34019075dbeef209a5b676f3e4.jpg

半圆频谱X(e^jω)，-ω0至ω0间上凸半圆、0处峰1。

8.35 本题提出的这个调制-解调系统，除了在解调中用一个与 $\cos \omega _ { c } t$ 具有相同过零点的方波外，与正弦幅度调制是类似的。该系统如图P8.35(a)所示，而 $\cos \omega _ { c } t$ 与 $p ( t )$ 之间的关系如图P8.

(b)

(b) 图P8.32(c)是一个解调系统，对于什么样的 $\pmb { \theta } _ { c }$ ${ \pmb { \omega } } _ { \mathbf { l } _ { p } }$ 和 $\pmb { G }$ 值，将有 ${ \hat { x } } [ n ] = x [ n ] ?$ 为保证可从 $\gamma [ n ]$ 中恢复出 ${ \pmb x } [ { \pmb n } ]$ ，有必要对 $\omega _ { c }$ 和 ${ \pmb \omega } _ { \mathrm { l p } }$ 施加任何限制吗？





图 P8.32
(c)

8.33 现在考虑一组离散时间信号 $x _ { i } [ n ] , i = 0 , 1 , 2 , 3$ 的频分多路复用。另外，每一路 ${ \pmb x } _ { i } [ { \pmb n } ]$ 都可能占满了整个频带 $\left( \mathbf { \nabla } - \pi < \omega < \pi \right)$ ，这些信号中的每一个增采样后的正弦调制既可以用双边带技术，也可以用单边带技术来实现。

(a) 假设每一路信号 $\pmb { x } _ { i } [ n ]$ 都经过适当增采样，然后与 $\cos \left[ i ( \pi 4 ) n \right]$ 调制。为确保频分多路复用的频谱不发生任何混叠，试问对 ${ \pmb x } _ { i } [ { \pmb n } ]$ 最小的增采样量是多少？

(b) 若每一路 ${ \pmb x } _ { i } [ n ]$ 的增采样因子局限为4，如何利用单边带技术以保证频分多路复用信号没有任何混叠？提示：见习题8.17。

深入题

8.34 在讨论幅度调制系统时，调制和解调都是通过使用乘法器来完成的。由于乘法器的实现往往比较困难，因而在许多实际系统中都用一种非线性单元。本题将要说明这一基本概念。

图P8.34示出了这样一个用于幅度调制的非线性系统。

本题将要说明这一基本概念。

图P8.34示出了这样一个用于幅度调制的非线性系统。该系统由以下两部分组成：先将调制信号和载波相加再平方，然后通过带通滤波获得幅度已调信号。

假设 ${ \boldsymbol { x } } ( t )$ 带限， $X ( \mathrm { j } \omega ) = 0 , \ | \omega | > \omega _ { \varkappa \mathfrak { c } }$ 试确定带通滤波器的参数A， ${ \pmb { \omega } } _ { l }$ 和 $\omega _ { h }$ ，使得 $y ( t )$ 就是用 ${ \boldsymbol { x } } ( t )$ 进行幅度调制的结果，即有 $y ( t ) = x ( t ) \cos \omega _ { c } t _ { \circ }$ 如果有，试给出对 $\omega _ { c }$ 和 $\omega _ { M }$ 的必要的限制。

图 P8.34

8.

图 P8.34

8.35 本题提出的这个调制-解调系统，除了在解调中用一个与 $\cos \omega _ { c } t$ 具有相同过零点的方波外，与正弦幅度调制是类似的。该系统如图P8.35(a)所示，而 $\cos \omega _ { c } t$ 与 $p ( t )$ 之间的关系如图P8.35(b)所示。设输入信号 ${ \pmb x } ( t )$ 带限于最高频率 $\omega _ { M }$ ，而 $\omega _ { M } < \omega _ { c }$ ，如图P8.35(c)所示。

(a) 分别画出 z(t)， p(t)和 $y ( t )$ 的傅里叶变换 $Z ( \mathrm { j } \omega ) , P ( \mathrm { j } \omega )$ 和 $Y ( \mathrm { j } \omega )$ 的实部和虚部，并加以标注。

(b) 画出使 ${ \boldsymbol { v } } ( t ) = { \boldsymbol { x } } ( t )$ 的滤波器 $H ( \mathrm { j } \omega )$ ，并加以标注。

8.

8.36 无线电与电视信号的准确解复用(解调)通常是利用一种称为超外差接收机的系统来实现的，这等效于一种可变调谐滤波器。图P8.36(a)示出了它的基本组成系统。

(a) 输入信号 $\boldsymbol { y } ( t )$ 由已频分多路复用过的众多幅度已调信号叠加而成，所以每一路信号都占有一个不同频率的信道。现在来考虑一个这样的信道，它包括幅度已调信号 $y _ { 1 } \left( t \right) = x _ { 1 } \left( t \right) \cos \omega _ { c } t$ ，其频谱$Y _ { \mathrm { { i } } } \left( \mathrm { { j } } \omega \right)$ 如图P8.36(b)所示。现在想要利用图P8.

36(b)所示。现在想要利用图P8. $3 6 ( \mathfrak { a } )$ 所示的系统对 $y _ { 1 } \left( t \right)$ 先解复用，再解调以便恢复调制信号 ${ \pmb x } _ { 1 } \left( t \right) _ { 0 }$ 粗调谐滤波器有一个示于图P8.36(b)下部的频率响应 $H _ { 1 } ( \mathrm { j } \omega )$ 。确定输人至固定选频滤波器 $H _ { 2 } \left( \mathrm { j } \omega \right)$ 的输入信号 ${ \pmb z } ( t )$ 的频谱 $\pmb { Z } ( \mathrm { j } \omega )$ ，并对 $\omega > 0$ 画出 $\pmb { Z } ( \mathrm { j } \omega )$ 且加以标注。

(b) 固定选频滤波器是一个以频率 $\omega _ { f }$ 为中心的带通滤波器，如图P8.

(b) 固定选频滤波器是一个以频率 $\omega _ { f }$ 为中心的带通滤波器，如图P8.36(c)所 $\overline { { \overline { { \mathbf { \Omega } } } } } _ { \overline { { \mathbf { \Omega } } } }$ 希望该滤波器$H _ { 2 } ( \mathrm { j } \omega )$ 的输出是 $r ( t ) = x _ { 1 } ( t ) \cos \omega _ { f } t$ ，依据 ${ \pmb { \omega } } _ { c }$ 和 $\omega _ { M }$ ，为了保证 ${ \boldsymbol { \mathscr { x } } } _ { 1 } \left( t \right)$ 的一个不失真的频谱集中于$\omega = \omega _ { f }$ 周围， ${ \pmb { \omega } } _ { T }$ 必须满足什么约束？

(c) 图 $\mathbf { \widetilde { P 8 } . 3 6 ( c ) }$ 中，G，α和 $\beta$ 必须等于什么，才能使 $r ( t ) = x _ { 1 } \left( t \right) \cos { \omega _ { f } t ? }$

---

## 第 432 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 8b6acfd3ce37f5822f42338a7351c092e8ac62c0455fdccb8.jpg) (a) 图 P8.35 (b) 图 P8.36 8.37 现在设想用下面的方案来实现幅度调制:输入信号 ${ \pmb x } ( t )$ 与载波信号 $

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: e215114fc428a4084aeb08a43b43aafc7fd01277bdfc682f3b972a9.jpg) 图 P8.35 (b) 图 P8.36 8.37 现在设想用下面的方案来实现幅度调制:输入信号 ${ \pmb x } ( t )$ 与载波信号 $\cos \omega _ { c } t$ 相加，然后通过一个非线性器件，使输出 $ { \boldsymbol { z } } ( t )$ 与输入x(t)满足如下关系：

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 须满足什么约束？ (c) 图 $\mathbf { \widetilde { P 8 } . 3 6 ( c ) }$ 中，G，α和 $\beta$ 必须等于什么，才能使 $r ( t ) = x _ { 1 } \left( t \right) \cos { \omega _ { f } t ? }$ (a) 图 P8.35 ![](images/part03_43c878674b8219c7ef5dceab5068a18198e4a6e10b

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) 图 P8.36
Context: 410

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 409

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.35
Context: _ { 1 } \left( t \right) \cos { \omega _ { f } t ? }$ (a) 图 P8.35 ![](images/part03_635adb1556b5df8148b8e835091de5197781315fc050310441c2

[图像描述] part03_3aa64bc40834114665942e818ef6ee08e374bd76f8ce6e965627bcdbcfca1161.jpg

频谱H(jΩ)，通带为1，在(ωc-ω0)至(ωc+ω0)处有一V形陷波。

[图像描述] part03_43c878674b8219c7ef5dceab5068a18198e4a6e10bbbe5258938b19869f98204.jpg

理想低通滤波器幅频H(jω)，梯形通带高度K，标ωc±ω0/2。

[图像描述] part03_48d2c4e78e215114fc428a4084aeb08a43b43aafc7fd01277bdfc682f3b972a9.jpg

抽样原理图，含冲激串、抽样保持电路与Re(p(t))波形。

[图像描述] part03_635adb1556b5df8148b8e835091de5197781315fc050310441c29e781f7bee5c.jpg

高通滤波器幅频H2(jω)，α至β间矩形通带高度G。

(a)



图 P8.35

---

## 第 433 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( t ) = \left\{ \begin{array} { l l } { \cos \omega _ { c } t , } & { | t | < ( D / 2 ) } \\
 { 0 , } & { | t | > ( D / 2 ) } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
D < T , \omega _ { c } > > \frac { 2 \pi } { D } , \frac { 2 \pi } { T } > 2 \omega _ { M }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
i ( t ) = I _ { 0 } \mathrm { e } ^ { a \nu ( t ) } - 1 \quad ( a \not \rtimes \not \to \not \to \not \ G \not \to )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (b)带通滤波器(BPF)具有图P8.37(c)所示的参数，试确定α和 $\pmb { \beta }$ 的范围，使得r(t)就是用x(t)进行幅度调制的结果。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { z ( t ) = \mathbf { e } ^ { y ( t ) } - \mathbf { 1 } } \\
 { y ( t ) = x ( t ) + \cos { \omega _ { c } t } } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.37
Context: 8.38图P8.38(a)示出一种通信系统，该系统把一个带限信号 ${ \pmb x } ( t )$ 转换为周期性高频能量脉冲来发射。假定 $X ( \mathrm { j } \omega ) = 0 , \ | \omega | > \omega _ { M }$ ，对调制信号 $m ( t )$ 有两种可能的选择，分别用 $m _ { 1 } \left( t \right)$ 和 $m _ { 2 } \left( t \right)$ 来表示，其中$m _ { 1 } \left( t \right)$ 是周期性的正弦脉冲串，每个脉冲的持续期为D，如图P8.38(b)所示，即

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\displaystyle \mathfrak { e } ^ { y } = 1 + y + \frac { 1 } { 2 } y ^ { 2 } + \frac { 1 } { 6 } y ^ { 3 } + \cdot \cdot \cdot
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
m _ { 1 } ( t ) = \sum _ { k = - \infty } ^ { \infty } p ( t - k T )
$$

[图像描述] part03_4dc59033f8f12d3ce86a7f9e101cdb6eb3276c758d163b5fd2c4a1b6a2c634c5.jpg

调谐系统方框图(a)，x(t)经乘法器乘cosωct与z=e^-sT模块、BPF输出r(t)。

8.37 现在设想用下面的方案来实现幅度调制:输入信号 ${ \pmb x } ( t )$ 与载波信号 $\cos \omega _ { c } t$ 相加，然后通过一个非线性器件，使输出 $ { \boldsymbol { z } } ( t )$ 与输入x(t)满足如下关系：

$$
\begin{array} { l } { z ( t ) = \mathbf { e } ^ { y ( t ) } - \mathbf { 1 } } \\
 { y ( t ) = x ( t ) + \cos { \omega _ { c } t } } \end{array}
$$

如图P8.37(a)所示。这样一种非线性关系可以通过二极管的电流-电压特性来实现。

37(a)所示。这样一种非线性关系可以通过二极管的电流-电压特性来实现。若分别以i(t)和${ \pmb v } ( t )$ 代表二极管的电流和电压，则有

$$
i ( t ) = I _ { 0 } \mathrm { e } ^ { a \nu ( t ) } - 1 \quad ( a \not \rtimes \not \to \not \to \not \ G \not \to )
$$

为了研究这种非线性的效果，可以研究z(t)的频谱，看它与 $X ( \mathrm { j } \omega )$ 和 $\pmb { \omega } _ { c }$ 有何关系。为此，利用 ${ \boldsymbol { \mathbf { e } } } ^ { \boldsymbol { \mathsf { Y } } }$ 的幂级数展开，即

$$
\displaystyle \mathfrak { e } ^ { y } = 1 + y + \frac { 1 } { 2 } y ^ { 2 } + \frac { 1 } { 6 } y ^ { 3 } + \cdot \cdot \cdot
$$

(a) 若 x(t)的频谱如图P8.

37(b)所示，且 $\omega _ { c } = 1 0 0 \omega _ { 1 }$ ，利用 ${ \tt e } ^ { \tt r }$ 幂级数中的前4项，画出z(t)的频谱$\pmb { Z } ( \mathrm { j } \omega )$ ，并加以标注。

(b)带通滤波器(BPF)具有图P8.37(c)所示的参数，试确定α和 $\pmb { \beta }$ 的范围，使得r(t)就是用x(t)进行幅度调制的结果。

图 P8.37

8.38图P8.38(a)示出一种通信系统，该系统把一个带限信号 ${ \pmb x } ( t )$ 转换为周期性高频能量脉冲来发射。假定 $X ( \mathrm { j } \omega ) = 0 , \ | \omega | > \omega _ { M }$ ，对调制信号 $m ( t )$ 有两种可能的选择，分别用 $m _ { 1 } \left( t \right)$ 和 $m _ { 2 } \left( t \right)$ 来表示，其中$m _ { 1 } \left( t \right)$ 是周期性的正弦脉冲串，每个脉冲的持续期为D，如图P8.38(b)所示，即

$$
m _ { 1 } ( t ) = \sum _ { k = - \infty } ^ { \infty } p ( t - k T )
$$

其中，

$$
p ( t ) = \left\{ \begin{array} { l l } { \cos \omega _ { c } t , } & { | t | < ( D / 2 ) } \\
 { 0 , } & { | t | > ( D / 2 ) } \end{array} \right.

$$

$m _ { 2 } \left( t \right)$ 是被周期性阻断或选通了的 $\cos \omega _ { c } t$ ，即 $m _ { 2 } ( t ) = g ( t ) \cos \omega _ { c } t , g ( t )$ 如图P8.38(b)所示。假定参数T, D, ${ \pmb { \omega } } _ { c }$ 和 $\omega _ { M }$ 之间有下列关系：

$$
D < T , \omega _ { c } > > \frac { 2 \pi } { D } , \frac { 2 \pi } { T } > 2 \omega _ { M }
$$

同时假定对于 $\pmb { x } \gg 1$ $( \sin x ) / x$ 可以忽略。

确定是否对某一选定的 ${ \pmb { \omega } } _ { \mathbf { l } _ { \mathbf { p } } }$ ，无论 ${ m } _ { 1 } \left( t \right)$ 或 $m _ { 2 } \left( t \right)$ ，都将产生一个已解调信号 ${ \pmb x } ( t )$ 。

对你认为肯定的每一种情况，确定 ${ \pmb { \omega } } _ { \mathbf { l _ { p } } }$ 可容许的范围。

8.39 设想希望传送两个可能的消息中的一个，即消息 $\pmb { m _ { 0 } }$ 或消息 ${ \pmb m } _ { \parallel }$ 。为此，在长度为T的时间间隔内，发送两种频率之一的高频脉冲。注意，T与传送哪一个消息是无关的。对消息 $\pmb { m _ { 0 } }$ 将送出 $\cos \omega _ { 0 } t$ ，而对消息 ${ \pmb m } _ { 1 }$ 则送出 $\cos { \omega _ { 1 } t _ { \circ } }$ 于是，脉冲 $b \left( t \right)$ 看上去如图P8.39(a)所示。这种通信系统称为频移键控(FSK)。当高频脉冲b(t)被收到时，就要判断它是代表消息 $\pmb { m _ { 0 } }$ 还是消息 $\pmb { m } _ { 1 }$ 。为此，按图P8.39(b)的方案去实现。

---

## 第 434 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 这可能实现吗？

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.39
Context: 412

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.38
Context: 411 (a) 证明：当 $\cos \omega _ { 0 } t$ 和 $\cos \omega _ { 1 } t$ 满足关系

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } \cos { \omega _ { 0 } t } \cos { \omega _ { 1 } t } \mathrm { d } t = 0
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { 0 } ^ { T } \cos { \omega _ { 0 } t } \cos { \omega _ { 1 } t } \mathrm { d } t = 0
$$

[图像描述] part03_0634c384787cd27ba159f1d3c4bde51eea68a3ed9b745d604f5f40943d8400c1.jpg

两排已调信号m0(t)、m1(t)，不同频率调幅振荡波形，标周期T。

图 P8.38

(a) 证明：当 $\cos \omega _ { 0 } t$ 和 $\cos \omega _ { 1 } t$ 满足关系

$$
\int _ { 0 } ^ { T } \cos { \omega _ { 0 } t } \cos { \omega _ { 1 } t } \mathrm { d } t = 0
$$

时，在图P8.39(b)中两条线路的绝对值之间差别最大。

(b) 选择 $\omega _ { 0 }$ 和 ${ \pmb { \omega } } _ { 1 }$ ，使得没有一个长度为T的区间能满足

$$
\int _ { 0 } ^ { T } \cos { \omega _ { 0 } t } \cos { \omega _ { 1 } t } \mathrm { d } t = 0
$$

这可能实现吗？



图 P8.39

---

## 第 435 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { y _ { 1 } \left[ { \pmb n } \right] = x _ { 1 } \left[ { \pmb n } \right] \quad \pmb { \mathscr { H } } \mathbb { H } \quad y _ { 2 } \left[ { \pmb n } \right] = x _ { 2 } \left[ { \pmb n } \right] } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: { \pmb n } \right] \quad \pmb { \mathscr { H } } \mathbb { H } \quad y _ { 2 } \left[ { \pmb n } \right] = x _ { 2 } \left[ { \pmb n } \right] } \end{array} $$ 图 P8.40 ![](images/part03_875b154d602075c4dd3ce918c92ac94797e05c0dd6

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
P _ { 1 } \left( - \mathrm { j } \omega + \mathrm { ~ j ~ } \frac { \pi } { T _ { 1 } } \right) = - P { _ 1 } \left( \mathrm { j } \omega + \mathrm { ~ j ~ } \frac { \pi } { T _ { 1 } } \right) , 0 \leqslant \omega \leqslant \frac { \pi } { T _ { 1 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.40
Context: pmb n } \right] = x _ { 2 } \left[ { \pmb n } \right] } \end{array} $$ 图 P8.40 图 P8.41 8.42 为了避免码间干扰，在脉冲幅度调制中所用的脉冲都设计成在码间间隔 $T _ { i }$ 的

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { y _ { 1 } \left[ { \pmb n } \right] = x _ { 1 } \left[ { \pmb n } \right] \quad \pmb { \mathscr { H } } \mathbb { H } \quad y _ { 2 } \left[ { \pmb n } \right] = x _ { 2 } \left[ { \pmb n } \right] } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.41
Context: 8.42 为了避免码间干扰，在脉冲幅度调制中所用的脉冲都设计成在码间间隔 $T _ { i }$ 的整数倍上其值为零。本题将建立一类这样的脉冲，它们在 $t = k T _ { 1 } , k = \pm 1 , \pm 2 , \pm 3 , \cdots$ 都是零。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 1 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = X _ { 2 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = 0 , \qquad \omega _ { M } < \omega < 2 \pi - \omega _ { M }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: ac6bafaf13aaf48782af45a317585bbd0ad264fb361b8fffd98ea07.jpg) 图 P8.40 图 P8.41 8.42 为了避免码间干扰，在脉冲幅度调制中所用的脉冲都设计成在码间间隔 $T _ { i }$ 的整数倍上其值为零。本题将建立一类这样的脉冲，它们在 $t = k T _ { 1 } , k = \pm 1 , \pm 2 , \pm 3 , \cdots$ 都是零。 考虑一个脉冲 ${ \p

[图像描述] part03_243bee945c489e30d692a2061b782dcc6bea59c433c6ea1f103fd4998ad2fd66.jpg

复解调系统方框图，r(t)分两路乘cos与sin后经H(jΩ)输出，标复数输出。

[图像描述] part03_697bb80ceac6bafaf13aaf48782af45a317585bbd0ad264fb361b8fffd98ea07.jpg

复用系统方框图，x1(t)乘cos、x2(t)乘sin两路求和得r(t)已复用信号。

[图像描述] part03_b639320da16bd56712601cfbf5695d86d1fb35fc10cf41df6f15461065efb29b.jpg

复用系统方框图(a)，x1[n]乘cosω1n、x2[n]乘sinω1n求和得已复用信号。

8.40 在8.3节中曾讨论过利用正弦幅度调制实现频分多路复用，借以把几个信号搬移到不同的频带上，然后把它们加起来同时发送出去。本题将研究另一种称为正交多路复用(quadrature multiplexing)的概念。按此多路复用方法，如果两个载波信号的相位相差 $9 0 ^ { \circ }$ ，那么这两个信号可以同时在同一频带内传送。该多路复用系统如图P8.40(a)所示，其解复用系统如图 $\mathbf { P 8 . 4 0 ( b ) }$ 所示。

假定 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 都是带限的，其最高频率为 $\omega _ { M }$ ，即有 $X _ { 1 } \left( \mathrm { j } \omega \right) = X _ { 2 } \left( \mathrm { j } \omega \right) = 0 , \mathrm { ~ } \left| \omega \right| > \omega _ { M }$ 。

\mathrm { ~ } \left| \omega \right| > \omega _ { M }$ 。假定载波频率 ${ \pmb { \omega } } _ { c }$ 大于 $\omega _ { M }$ ，证明 ${ \bf \sigma } : { { y } _ { 1 } } \left( t \right) = { { \pmb x } _ { 1 } } \left( t \right)$ 和 ${ \boldsymbol { y } } _ { 2 } ( t ) = { \boldsymbol { x } } _ { 2 } ( t )$ o

8.41 在习题8.40中介绍了正交多路复用的概念，借此将频率相同但相位相差 $9 0 ^ { \circ }$ 的两个载波信号分别由每个信号进行调制之后，再把两者相加。与此对应的离散时间多路复用器和解复用器示于图P8.41中。

与此对应的离散时间多路复用器和解复用器示于图P8.41中。假定信号 $\pmb { x } _ { 1 } \left[ \pmb { n } \right]$ 和 ${ \pmb x } _ { 2 } \left[ { \pmb n } \right]$ 都是带限于 $\omega _ { M }$ 的，即

$$
X _ { 1 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = X _ { 2 } ( { \mathrm { e } } ^ { { \mathrm { j } } \omega } ) = 0 , \qquad \omega _ { M } < \omega < 2 \pi - \omega _ { M }
$$

(a) 确定 ${ \pmb { \omega } } _ { \pmb { c } }$ 的取值范围，使得 ${ \pmb x } _ { 1 } \left[ { \pmb n } \right]$ 和 ${ \pmb x } _ { 2 } \left[ \pmb { n } \right]$ 能够从 $r [ n ]$ 中恢复出来。

(b) 如果 ${ \pmb { \omega } } _ { \mathfrak { c } }$ 满足(a)中的条件，确定 $H ( \mathrm { { e } ^ { j \omega } ) }$ ，使得有

$$
\begin{array} { r } { y _ { 1 } \left[ { \pmb n } \right] = x _ { 1 } \left[ { \pmb n } \right] \quad \pmb { \mathscr { H } } \mathbb { H } \quad y _ { 2 } \left[ { \pmb n } \right] = x _ { 2 } \left[ { \pmb n } \right] } \end{array}
$$





图 P8.40



图 P8.41

8.42 为了避免码间干扰，在脉冲幅度调制中所用的脉冲都设计成在码间间隔 $T _ { i }$ 的整数倍上其值为零。本题将建立一类这样的脉冲，它们在 $t = k T _ { 1 } , k = \pm 1 , \pm 2 , \pm 3 , \cdots$ 都是零。

k = \pm 1 , \pm 2 , \pm 3 , \cdots$ 都是零。

考虑一个脉冲 ${ \pmb p } _ { 1 } \left( t \right)$ ，它为实偶函数，傅里叶变换为 $P _ { 1 } ( \mathrm { j } \omega )$ 。同时假定

$$
P _ { 1 } \left( - \mathrm { j } \omega + \mathrm { ~ j ~ } \frac { \pi } { T _ { 1 } } \right) = - P { _ 1 } \left( \mathrm { j } \omega + \mathrm { ~ j ~ } \frac { \pi } { T _ { 1 } } \right) , 0 \leqslant \omega \leqslant \frac { \pi } { T _ { 1 } }
$$

(a) 定义一个周期脉冲串 $\widetilde { p } _ { 1 } ( t )$ ，其傅里叶变换为

---

## 第 436 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.43
Context: 其中A和B都为实系数，那么 $\pmb { \xi } ( t )$ 就能够补偿在该信道通带内的不均匀增益。试确定A和B的值。(b)现在建议由图P8.43所示系统来实现系统S，试确定在该系统中的增益因子 $\pmb { \alpha }$ 和 $\mathbf { \nabla } ^ { \prime } \beta ^ { \mathbf { \langle } }$ 的值。 8.44 本题要研究一种均衡方法，该方法用于避免由于信道在其通带内的非线性相位而在脉冲幅度调制系统中所引起的码间干扰。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { P } _ { \mathrm { 1 } } ( \mathrm { j } \omega ) = - \tilde { P } _ { \mathrm { 1 } } \left( \mathrm { j } \omega - \mathrm { j } \frac { 2 \pi } { T _ { \mathrm { 1 } } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
G ( \mathrm { j } \omega ) = A + \mathrm { j } B \omega
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { P ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 + P _ { \mathrm { l } } ( \mathrm { j } \omega ) , } & { | \omega | \leqslant \frac { \pi } { \overline { { T } } _ { \mathrm { l } } } } \\ { P _ { \mathrm { l } } ( \mathrm { j } \omega ) , } & { \frac { \pi } { T _ { \mathrm { l } } } \leqslant | \omega | \leqslant \frac { 2 \pi } { \overline { { T } } _ { \mathrm { l } } } } \\ { 0 , } & { \frac { \ddagger _ { \mathrm { l } } ( \mathrm { j } \mathrm { j }

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \sum _ { l = - N } ^ { N } a _ { l } x ( t - l T _ { 1 } )\tag{P8.44-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = 1 0 0 0 0 \mathrm { e } ^ { - 1 0 0 0 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( k T _ { 1 } ) = \left\{ \begin{array} { l l } { { 1 , } } & { { k = 0 } } \\
 { { 0 , } } & { { k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot , \pm N } } \end{array} \right.
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { P _ { 1 } } ( \mathrm { j } \omega ) = \sum _ { m = - \infty } ^ { \infty } P _ { 1 } \left( \mathrm { j } \omega - \mathrm { j } m \frac { 4 \pi } { T _ { 1 } } \right)
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( k T _ { 1 } ) = 0 , k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\tilde { p } _ { 1 } ( t ) = 0 , \qquad t = k T , \qquad k = 0 , \pm 2 , \pm 4 , \cdots
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p _ { 1 } ( k T _ { 1 } ) = 0 , k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot
$$

$$
\tilde { P _ { 1 } } ( \mathrm { j } \omega ) = \sum _ { m = - \infty } ^ { \infty } P _ { 1 } \left( \mathrm { j } \omega - \mathrm { j } m \frac { 4 \pi } { T _ { 1 } } \right)
$$

证明：

$$
\tilde { P } _ { \mathrm { 1 } } ( \mathrm { j } \omega ) = - \tilde { P } _ { \mathrm { 1 } } \left( \mathrm { j } \omega - \mathrm { j } \frac { 2 \pi } { T _ { \mathrm { 1 } } } \right)
$$

(b)利用(a)的结果，证明:对某些T有

$$
\tilde { p } _ { 1 } ( t ) = 0 , \qquad t = k T , \qquad k = 0 , \pm 2 , \pm 4 , \cdots
$$

（c)利用上述结果，证明：

$$
p _ { 1 } ( k T _ { 1 } ) = 0 , k = \pm 1 , \pm 2 , \pm 3 ,

k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot
$$

(d) 证明：具有傅里叶变换为 $P ( \mathrm j \omega )$

$$
\begin{array} { r } { P ( \mathrm { j } \omega ) = \left\{ \begin{array} { l l } { 1 + P _ { \mathrm { l } } ( \mathrm { j } \omega ) , } & { | \omega | \leqslant \frac { \pi } { \overline { { T } } _ { \mathrm { l } } } } \\
 { P _ { \mathrm { l } } ( \mathrm { j } \omega ) , } & { \frac { \pi } { T _ { \mathrm { l } } } \leqslant | \omega | \leqslant \frac { 2 \pi } { \overline { { T } } _ { \mathrm { l } } } } \\
 { 0 , } & { \frac { \ddagger _ { \mathrm { l } } ( \mathrm { j } \mathrm { j } } { \mathrm { K } } } \end{array} \right. } \end{array}
$$

的脉冲 $p ( t )$ 也有如下性质：

$$
p ( k T _ { 1 } ) = 0 , k = \pm 1 , \pm 2 ,

k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot
$$

8.43用于脉冲幅度调制通信的某一信道的单位冲激响应为

$$
h ( t ) = 1 0 0 0 0 \mathrm { e } ^ { - 1 0 0 0 t } u ( t )
$$

假定该信道的相位特性在信道的通带内近似为线性的。通过该信道后接收到的脉冲然后用一个单位冲激响应为 ${ \pmb g } ( t )$ 的线性时不变系统S来处理，以补偿信道带宽内的不均匀增益。

(a) 证明：若 ${ \pmb g } ( t )$ 具有傅里叶变换为

$$
G ( \mathrm { j } \omega ) = A + \mathrm { j } B \omega
$$

其中A和B都为实系数，那么 $\pmb { \xi } ( t )$ 就能够补偿在该信道通带内的不均匀增益。试确定A和B的值。(b)现在建议由图P8.

试确定A和B的值。(b)现在建议由图P8.43所示系统来实现系统S，试确定在该系统中的增益因子 $\pmb { \alpha }$ 和 $\mathbf { \nabla } ^ { \prime } \beta ^ { \mathbf { \langle } }$ 的值。

图 P8.43

8.44 本题要研究一种均衡方法，该方法用于避免由于信道在其通带内的非线性相位而在脉冲幅度调制系统中所引起的码间干扰。

当一个在码间间隔 $\pmb { T } _ { 1 }$ 的整数倍点上具有过零点的脉冲通过具有非线性相位特性的信道时，接收到的脉冲可能就不再在 $\pmb { T } _ { 1 }$ 的整数倍点上过零。因此，为了避免码间干扰，将已接收脉冲通过一个置零均衡器(Zero-forcing equalizer)，强制该脉冲在 $\pmb { T } _ { 1 }$ 的整数倍点上过零。

这种均衡器产生一个新的脉冲$ { \boldsymbol { { y } } } ( t )$ ，它由加权和移位了的已接收脉冲 ${ \pmb x } ( t )$ 相加而成，即

$$
y ( t ) = \sum _ { l = - N } ^ { N } a _ { l } x ( t - l T _ { 1 } )\tag{P8.44-1}
$$

其中 ${ \pmb { a } } _ { l }$ 全为实数，并且选成使得有

$$
y ( k T _ { 1 } ) = \left\{ \begin{array} { l l } { { 1 , } } & { { k = 0 } } \\
 { { 0 , } } & { { k = \pm 1 , \pm 2 , \pm 3 , \cdot \cdot \cdot , \pm N } } \end{array} \right.
$$

---

## 第 437 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.46
Context: (c) 考虑图P8.46所示系统，图中 x(t)是“鸟声”信号，如式(P8.46-1)所给出。证明 $\mathbf { \partial } _ { : } y ( \mathbf { \nabla } _ { t } ) = X$ $( \mathrm { j } \omega _ { 0 } t ) , x ( \mathrm { j } \omega )$ 是 x(t)的傅里叶变换。 注意：图 P8.46的系统称为“鸟声”变换算法(chirp transform algorithm)，在实际中常用于获取一个信号的傅里叶变换。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s ( t ) = { \bf e } ^ { \mathrm { j } \theta ( t ) }\tag{P8.46-1}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 8.47 在8.8节中讨论了正弦载波时的同步离散时间调制和解调系统。本题要研究当相位和/或频率失去同步时的影响。图P8.47(a)示出了这个调制和解调系统，图中都指出了调制器和解调器载波之间的相位差和频率差。设频率差 $\omega _ { d } - \omega _ { c }$ 记为 $\Delta \omega$ ，相位差 $\theta _ { d } - \theta _ { c }$ 记为 $\Delta \pmb { \theta } _ { c }$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) \approx \cos \omega _ { c } t - \left( m \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right) \sin \omega _ { c } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = \cos { \left( \omega _ { c } t + m \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right) }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.47
Context: 第 8 章 通信系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } \mathbf { e } ^ { \mathrm { i } z ^ { 2 } } \mathrm { d } z = \sqrt { \frac { \pi } { 2 } } ( 1 + \mathrm { j } )
$$

[图像描述] part03_6b45988ef01b62401d4b80c77b446d0220ec4ae94423157045d893847a11d15d.jpg

调制方框图，x[n]乘cos[ω0n+θc]输出y[n]。

(a)证明：该均衡器是一个滤波器，并确定它的冲激响应。

(b) 为了说明加权值 ${ \pmb a } _ { t }$ 的选取，现考虑一个例子。若 $x \big ( 0 \tilde { T } _ { \scriptscriptstyle 1 } \big ) = 0 , x \big ( \mathrm { ~ - ~ } T _ { \scriptscriptstyle 1 } \big ) = 0 . 2 , x \big ( T _ { \scriptscriptstyle 1 } \big ) = - 0 . 2$ 和$x ( k T _ { 1 } ) = 0 , \ | k | > 1$ ,试求 $a _ { 0 } , \ a _ { 1 }$ 和 $\pmb { a } _ { - 1 }$ 的值，使得 ${ \boldsymbol { y } } ( { \mathrm { \pm } } T _ { 1 } ) = 0 ,$

8.45 利用窄带频率调制技术来传输一带限信号 ${ \pmb x } ( t )$ ，也就是说，按8.

$

8.45 利用窄带频率调制技术来传输一带限信号 ${ \pmb x } ( t )$ ，也就是说，按8.7节所定义的，调制指数 $m \ll \pi 2 _ { \mathfrak { c } }$ 在x(t)被传送到调制器之前，先进行一个处理而有 $X ( \mathrm { j } \omega ) \mid _ { _ { \omega = 0 } } = 0$ 和 $| \boldsymbol { x } ( t ) \rvert < 1 _ { \mathrm { c } }$ 这个经归一化了的x(t)现在用角调制去调制一个载波，从而形成频率调制信号

$$
y ( t ) = \cos { \left( \omega _ { c } t + m \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right) }
$$

(a) 求瞬时频率 $\omega _ { i } c$

(b) 利用式(8.44)和式(8.

44)和式(8.45)，假设窄带 $( m \ll \pi 2 )$ ，以及上面的归一化条件，证明

$$
y ( t ) \approx \cos \omega _ { c } t - \left( m \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \right) \sin \omega _ { c } t
$$

(c) 在 $\boldsymbol { y } ( t )$ 的带宽， ${ \pmb x } ( t )$ 的带宽和载波频率 ${ \pmb { \omega } } _ { \pmb { \mathscr { c } } }$ 之间有什么关系？

8.46 考虑复指数时间函数

$$
s ( t ) = { \bf e } ^ { \mathrm { j } \theta ( t ) }\tag{P8.46-1}
$$

其中 $\pmb { \theta } ( t ) = \omega _ { 0 } t ^ { 2 } / 2 _ { c }$

因为瞬时频率 $\pmb { \omega } _ { \mathrm { i } } = \mathrm { d } \pmb { \theta } / \mathrm { d } t$ 也是时间的函数，所以信号s(t)就可以当成一个频率调制信号。

特别是，因为这个信号的瞬时频率是随时间线性地扫过频谱，因此通常就称它为线性调频信号，或称“鸟声”信号。

(a) 求瞬时频率。

(b)确定并画出“鸟声”信号傅里叶变换的模和相位特性。为了计算傅里叶变换积分，你会发现，将被积函数的复指数“完全平方”，并利用如下关系：

$$
\int _ { - \infty } ^ { + \infty } \mathbf { e } ^ { \mathrm { i } z ^ { 2 } } \mathrm { d } z = \sqrt { \frac { \pi } { 2 } } ( 1 + \mathrm { j } )
$$

是有用的。

(c) 考虑图P8.46所示系统，图中 x(t)是“鸟声”信号，如式(P8.46-1)所给出。证明 $\mathbf { \partial } _ { : } y ( \mathbf { \nabla } _ { t } ) = X$ $( \mathrm { j } \omega _ { 0 } t ) ,

证明 $\mathbf { \partial } _ { : } y ( \mathbf { \nabla } _ { t } ) = X$ $( \mathrm { j } \omega _ { 0 } t ) , x ( \mathrm { j } \omega )$ 是 x(t)的傅里叶变换。

图 P8.46

注意：图 P8.46的系统称为“鸟声”变换算法(chirp transform algorithm)，在实际中常用于获取一个信号的傅里叶变换。

8.47 在8.8节中讨论了正弦载波时的同步离散时间调制和解调系统。本题要研究当相位和/或频率失去同步时的影响。图P8.47(a)示出了这个调制和解调系统，图中都指出了调制器和解调器载波之间的相位差和频率差。设频率差 $\omega _ { d } - \omega _ { c }$ 记为 $\Delta \omega$ ，相位差 $\theta _ { d } - \theta _ { c }$ 记为 $\Delta \pmb { \theta } _ { c }$



图 P8.47

---

## 第 438 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.49
Context: (b)若x(t)按(a)中所确定的是带限的，试用A和T确定图P8.49所示系统的增益。 416

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图 P8.48
Context: 8.49 在实际中，要构成在很低频率上工作的放大器往往是很困难的。因此，低频放大器一般都采用幅度调制原理，将信号搬移到较高的频段。这样的放大器称为斩波器放大器(chopper amplifier)，图P8.49给出了它的方框图。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: (d) 若 $\omega _ { M }$ 和N满足(c)中所确定的条件，试用方框图形式表明如何从 $\gamma [ n ]$ 中恢复出 x[n]。

[图像描述] part03_b4a741e5f95c2d242093aaa14b873478ad832910057bbc4f606d6bcf2123356c.jpg

调制方框图，x[n]乘p[n]（周期脉冲序列）得y[n]。

(a) 若x[n]的频谱如图P8.47(b)所示，并假定 $\Delta \omega = 0$ ，试画出 w[n]的频谱。

(b) 若 $\Delta \omega = 0$ ，证明：可以通过选择ω，使输出r[n]为 $r [ n ] = x [ n ] \cos ( \Delta \theta )$ 。特别是，若 $\Delta \theta = \pi ^ { 2 }$ r[n]是什么?

(c) 当 $\pmb { \Delta \theta } = \mathbf { 0 }$ ，且 $\pmb { w } = \pmb { \omega } _ { \pmb { \mu } } + \pmb { \Delta } \pmb { \omega }$ 时，证明输出 $r [ n ] = x [ n ] \cos ( \Delta \omega n )$ (假定 Δω 很小)。

8.48 在本题中要讨论用脉冲串作载波的离散时间幅度调制的分析。要讨论的系统如图P8.48(a)所示。

(a) 确定并画出图 P8.48(a) 中周期方波信号 ${ \pmb p } [ { \pmb n } ]$ 的离散时间傅里叶变换。

48(a) 中周期方波信号 ${ \pmb p } [ { \pmb n } ]$ 的离散时间傅里叶变换。

(b) 假设x[ n]的频谱如图 P8.48(b)所示，若 $\omega _ { M } = \pi \angle 2 N$ 且图 P8.48(a) 中的 $M = 1$ ，试画出 $\gamma [ n ]$ 的傅里叶变换 $Y ( e ^ { \mathrm { i } \omega } )$ 0

(c) 现在假设 $X ( \mathbf { e } ^ { \mathrm { i } \omega } )$ 已知带限于 $X ( \mathrm { e } ^ { \mathrm { i } \omega } ) = 0 , \omega _ { M } < \omega < 2 \pi - \omega _ { M }$ ，但其他的并未给出，对于图P8.48(a)所示的系统，确定：为使x[n]可以从 $\gamma [ n ]$ 中恢复出来，作为N的函数的最大可容许 $\omega _ { M }$ 值，并指出所得结果与M有关吗？

(d) 若 $\omega _ { M }$ 和N满足(c)中所确定的条件，试用方框图形式表明如何从 $\gamma [ n ]$ 中恢复出 x[n]。



图 P8.48

8.49 在实际中，要构成在很低频率上工作的放大器往往是很困难的。因此，低频放大器一般都采用幅度调制原理，将信号搬移到较高的频段。这样的放大器称为斩波器放大器(chopper amplifier)，图P8.49给出了它的方框图。

(a) 如果要使 y(t) 正比于 ${ \pmb x } ( t )$ (即整个系统等效为一个放大器)，试用T来确定在x(t)中容许存在的最高频率。

(b)若x(t)按(a)中所确定的是带限的，试用A和T确定图P8.49所示系统的增益。

图 P8.49

---

## 第 439 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t\tag{9.2}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { X ( s ) \triangleq \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t }\tag{9.3}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boldsymbol { y } ( t ) = H ( s ) \boldsymbol { \mathrm { e } } ^ { s t }\tag{9.1}
$$

第9章 拉普拉斯变换

9.0 引言

前面几章已经看到，傅里叶分析工具在研究涉及信号和线性时不变系统的很多问题中是极为有用的。在很大程度上，这是由于相当广泛的一类信号都能用周期复指数信号的线性组合来表示，而复指数信号又是线性时不变系统的特征函数的缘故。连续时间傅里叶变换提供了将信号表示成形如 ${ \mathfrak { e } } ^ { s t }$ ， ${ s = \mathrm { j } \omega }$ 的复指数信号的线性组合;然而，由3.2节引入的特征函数性质及其他很多结果对任意s值都是适用的，而并不是将它仅限于纯虚数的情况。这样的看法就导致了连续时间傅里叶变换的推广，称为拉普拉斯变换，这正是本章要讨论的。下一章将建立对应的离散时间的推广，称为z变换。

下一章将建立对应的离散时间的推广，称为z变换。

读者将会看到，拉普拉斯变换和z变换都有很多使傅里叶分析如此有用的性质。然而，这些变换不仅仅为那些能用傅里叶变换进行分析的信号与系统提供了另一种分析工具和分析角度，而且在一些不能应用傅里叶变换的重要方面，它们也能够应用。例如，拉普拉斯变换和z变换能用于许多不稳定系统的分析，从而在系统的稳定性或不稳定性的研究中起着重要的作用。这一事实再与拉普拉斯变换和z变换与傅里叶变换共有的代数性质组合在一起，就形成了一整套重要的系统分析工具，尤其是在第11章要讨论的反馈系统分析中更是如此。

9.

9.1 拉普拉斯变换

在第3章中已经知道，一个单位冲激响应为h(t)的线性时不变系统，对 ${ \mathfrak { e } } ^ { s t }$ 复指数输入信号的响应 y(t)是

$$
\boldsymbol { y } ( t ) = H ( s ) \boldsymbol { \mathrm { e } } ^ { s t }\tag{9.1}
$$

其中，

$$
H ( s ) = \int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t\tag{9.2}
$$

若s为虚数(即 $\pmb { s } = \mathrm { j } \pmb { \omega } )$ ，式(9.2)的积分就对应于 $h ( t )$ 的傅里叶变换。对一般的复变量s来说，式(9.2)就称为单位冲激响应 $h ( t )$ 的拉普拉斯变换(Laplace transform)。

2)就称为单位冲激响应 $h ( t )$ 的拉普拉斯变换(Laplace transform)。

一个信号x(t)的拉普拉斯变换定义如下①：

$$
\boxed { X ( s ) \triangleq \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t }\tag{9.3}
$$

应该特别注意到，这是一个自变量为s的函数，而s是在 $\mathbf { e } ^ { - \pmb { s } t }$ 中指数的复变量。复变量s一般可写成 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ ，其中 $\pmb { \sigma }$ 和ω分别是它的实部和虚部。为方便起见，常将拉普拉斯变换表示为算子$\mathcal { L } \{ \pmb { x } ( \pmb { t } )$ 形式，而把x(t)和X(s)之间的变换关系记为

① 由式(9.3)定义的变换称为双边拉普拉斯变换，以区别于将在9.

3)定义的变换称为双边拉普拉斯变换，以区别于将在9.9节中讨论的单边拉普拉斯变换。式(9.3)的双边变换涉及从-∞到+∞的积分；而单边变换和式(9.3)有类似的形式，但积分限是从0到+∞。因为我们主要讨论的是双边变换，因此一般都略去“双边”二字，仅在9.9节为了避免混淆而需要加上“双边”二字。

---

## 第 440 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \longleftrightarrow X ( s )\tag{9.4}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \sigma + \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - ( \sigma + \mathrm { j } \omega ) t } \mathrm { d } t\tag{9.7}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow \frac { 1 } { s + a } , \quad \mathcal { R } e \{ s \} > - a\tag{9.14}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \sigma + \mathrm { j } \omega ) = \frac { 1 } { ( \sigma + a ) + \mathrm { j } \omega } , \quad \sigma + a > 0\tag{9.12}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( 0 + \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + a } }\tag{9.15}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \sigma + \mathrm { j } \omega ) = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - ( \sigma + a ) t } \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.11}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { s + a } } , \quad { \mathcal { R } } e \{ s \} > - a\tag{9.13}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - ( s + a ) t } \mathrm { d } t\tag{9.10}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( { \mathrm { j } } \omega ) = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } u ( t ) \mathrm { e } ^ { - { \mathrm { j } } \omega t } \mathrm { d } t = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - { \mathrm { j } } \omega t } \mathrm { d } t = { \frac { 1 } { { \mathrm { j } } \omega + a } } , \quad a > 0\tag{9.9}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) | _ { s = \mathrm { j } \omega } _ { \mathbf \theta } = { \mathcal { F } } \{ x ( t ) \}\tag{9.6}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \sigma + \mathrm { \bf ~ j } \omega ) = \int _ { - \infty } ^ { + \infty } [ x ( t ) \mathrm { e } ^ { - \sigma t } ] \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.8}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.5}
$$

$$
x ( t ) \longleftrightarrow X ( s )\tag{9.4}
$$

当 ${ \pmb s } = \mathrm { j } { \pmb \omega }$ 时，式(9.3)就变成

$$
X ( \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.5}
$$

这就是 ${ \pmb x } ( t )$ 的傅里叶变换，即

$$
X ( s ) | _ { s = \mathrm { j } \omega } _ { \mathbf \theta } = { \mathcal { F } } \{ x ( t ) \}\tag{9.6}
$$

当复变量s不为纯虚数时，拉普拉斯变换与傅里叶变换也有一个直接的关系。为了看出这一点，将式(9.

为了看出这一点，将式(9.3)的 $\pmb { X } ( \pmb { s } )$ 中的s表示成 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ ，则有

$$
X ( \sigma + \mathrm { j } \omega ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - ( \sigma + \mathrm { j } \omega ) t } \mathrm { d } t\tag{9.7}
$$

或者

$$
X ( \sigma + \mathrm { \bf ~ j } \omega ) = \int _ { - \infty } ^ { + \infty } [ x ( t ) \mathrm { e } ^ { - \sigma t } ] \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.8}
$$

我们可以把式(9.8)的右边看成 ${ \pmb x } ( t ) { \mathbf e } ^ { - { \pmb \sigma } t }$ 的傅里叶变换。

8)的右边看成 ${ \pmb x } ( t ) { \mathbf e } ^ { - { \pmb \sigma } t }$ 的傅里叶变换。这就是说， ${ \pmb x } ( t )$ 的拉普拉斯变换可以看成 ${ \pmb x } ( t )$ 乘以一个实指数信号以后的傅里叶变换。这个实指数 $\mathbf { e } ^ { - \pmb { \sigma } t }$ 在时间上可以是衰减的，或者是增长的，这取决于 $\pmb { \sigma }$ 是正还是负的。

为了说明拉普拉斯变换，以及它与傅里叶变换的关系，考虑下面的例子。

例9.1 设信号 $\pmb { x } ( t ) = \mathbf { e } ^ { - \pmb { a } t } \pmb { u } ( t )$ ，由例4.

例9.1 设信号 $\pmb { x } ( t ) = \mathbf { e } ^ { - \pmb { a } t } \pmb { u } ( t )$ ，由例4.1，它的傅里叶变换 $X ( \mathrm { j } \omega )$ 在 $\pmb { a } > \mathbf { 0 }$ 时收敛，且为

$$
X ( { \mathrm { j } } \omega ) = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } u ( t ) \mathrm { e } ^ { - { \mathrm { j } } \omega t } \mathrm { d } t = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - { \mathrm { j } } \omega t } \mathrm { d } t = { \frac { 1 } { { \mathrm { j } } \omega + a } } , \quad a > 0\tag{9.9}
$$

根据式(9.

\quad a > 0\tag{9.9}
$$

根据式(9.3)，其拉普拉斯变换为

$$
X ( s ) = \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - ( s + a ) t } \mathrm { d } t\tag{9.10}
$$

或者，用 ${ \pmb { s } } = { \pmb { \sigma } } + \mathrm { j } { \pmb { \omega } }$

$$
X ( \sigma + \mathrm { j } \omega ) = \int _ { 0 } ^ { \infty } \mathrm { e } ^ { - ( \sigma + a ) t } \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.11}
$$

将式(9.11)与式(9.9)相比较，可以看出式(9.

11}
$$

将式(9.11)与式(9.9)相比较，可以看出式(9.11)就是 $\mathbf { e } ^ { - ( \sigma + a ) ^ { t } } u ( t )$ 的傅里叶变换，于是有

$$
X ( \sigma + \mathrm { j } \omega ) = \frac { 1 } { ( \sigma + a ) + \mathrm { j } \omega } , \quad \sigma + a > 0\tag{9.12}
$$

因为 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ 和 $\pmb { \sigma } = \pmb { \mathcal { R } } e \left\{ \pmb { s } \right\}$ ，又可等效为

$$
X ( s ) = { \frac { 1 } { s + a } } , \quad { \mathcal { R } } e \{ s \} > - a\tag{9.13}
$$

这就是

$$
\mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow \frac { 1 } { s + a } , \quad \mathcal { R } e \{ s \} > - a\tag{9.

\quad \mathcal { R } e \{ s \} > - a\tag{9.14}
$$

例如，若 ${ \pmb a } = { \pmb 0 }$ ，则 ${ \pmb x } ( t )$ 就是单位阶跃函数，其拉普拉斯变换为 $\pmb { X } ( s ) = 1 / s$ $\mathcal { R } e \left\{ s \right\} > 0$

从这个例子应该特别注意到，正如傅里叶变换不是对所有信号都收敛一样，拉普拉斯变换也可能对某些 $\pmb { \mathcal { R } e } \left\{ \pmb { s } \right\}$ 值收敛，而对另一些 $\pmb { \mathcal { R } } e \left\{ s \right\}$ 值则不收敛。在式(9.

在式(9.13)中，该拉普拉斯变换仅对 $\mathbf { \dot { \sigma } } ( \sigma = \mathcal { R } e \left\{ s \right\} > - a$ 收敛，如果 $^ { a }$ 为正值，那么 $\pmb { X } ( s )$ 就能在 ${ \pmb \sigma } = { \bf 0 }$ 求值，而得到

$$
X ( 0 + \mathrm { j } \omega ) = { \frac { 1 } { \mathrm { j } \omega + a } }\tag{9.15}
$$

---

## 第 441 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.1(a)例9.1的收敛域；(b)例9.2的收敛域
Context: 表示收敛域的一个简便方法如图9.1所示。变量s是一个复数，在图9.1上展示出的复平面，一般称为与这个复变量有关的s平面。沿水平轴是 $\pmb { \mathcal { R } e } \left\{ s \right\}$ 轴，沿垂直轴是 $I m { \big \{ } s { \big \} }$ 轴，水平轴和垂直轴有时分别称为 $\pmb { \sigma }$ 轴和jω轴。图9.1(a)的阴影部分就是对应例9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
- \mathrm { e } ^ { - a t } u ( - t ) \longleftrightarrow \frac { 1 } { s + a } , \qquad \mathcal { R } e \{ s \} < - a\tag{9.19}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = - \mathrm { e } ^ { - a t } u ( - t )\tag{9.16}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { X } ( s ) = \frac { 1 } { s + a }\tag{9.18}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = 3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t )\tag{9.20}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle X ( s ) = - \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - s t } u ( - t ) \mathrm { d } t } } \\
 { { \displaystyle \ = \ - \int _ { - \infty } ^ { 0 } \mathrm { e } ^ { - ( s + a ) t } \mathrm { d } t } } \end{array}\tag{9.17}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 比较一下式(9.14)和式(9.19)可见，对例9.1和例9.2中的两个信号，它们的拉普拉斯变换代数表示式都是一样的；然而，这个代数表示式能成立的s域却大不相同。这就说明，在给出一个信号的拉普拉斯变换时，代数表示式和该表示式能成立的变量s值的范围都应该给出。一般把使积分式(9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle { X ( s ) = \int _ { - \infty } ^ { + \infty } \biggl [ 3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t ) \biggr ] \mathrm { e } ^ { - s t } \mathrm { d } t } } \\
 { \displaystyle { = \ 3 \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - 2 t } \mathrm { e } ^ { - s t } u ( t ) \mathrm { d } t - 2 \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - t } \mathrm { e } ^ { - s t } u ( t ) \mathrm { d } t } } \end{array}\tag{9.21}
$

[图像描述] part03_e4ae42f3e4fa53f2ba83f86d8663ecb3c4eca8d9dceb7bfd51955edc12d436c3.jpg

s平面收敛域图(a)，竖条阴影带在-a右侧。

一般把使积分式(9.3)收敛的s值的范围称为拉普拉斯变换的收敛域(region of convergence)，特简记为$\scriptstyle \mathbf { R O C } _ { \circ }$ 也就是说，收敛域是由这样一些 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ 组成的，对这些s来说， ${ \pmb x } ( t ) { \bf e } ^ { - { \pmb \sigma } t }$ 的傅里叶变换收敛。随着我们深入讨论拉普拉斯变换的性质，关于收敛域将有更多的话要说。

图9.1(a)的阴影部分就是对应例9.1的收敛域；而图9.1(b)的阴影部分指出了例9.2的收敛域。

如式(9.6)所指出的，对于 ${ \pmb \sigma } = { \bf 0 }$ ，拉普拉斯变换就等于傅里叶变换，这只要将式(9.9)和式(9.15)比较一下就能看出。如果a是负的或为零，则拉普拉斯变换仍然存在，但傅里叶变换却不存在。

例9.2 为了与例9.1相比较，现考虑第二个例子。信号 ${ \pmb x } ( t )$ 为

$$
x ( t ) = - \mathrm { e } ^ { - a t } u ( - t )\tag{9.16}
$$

那么

$$
\begin{array} { l } { { \displaystyle X ( s ) = - \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - s t } u ( - t ) \mathrm { d } t } } \\
 { { \displaystyle \ = \ - \int _ { - \infty } ^ { 0 } \mathrm { e } ^ { - ( s + a ) t } \mathrm { d } t } } \end{array}\tag{9.

17}
$$

或

$$
\pmb { X } ( s ) = \frac { 1 } { s + a }\tag{9.18}
$$

对这个例子，为保证收敛，则要求 $\mathcal { R } e \left\{ s + \pmb { \alpha } \right\} < 0$ ，或者 ${ \mathcal R e } \{ s \} < - a$ ，这就是说

$$
- \mathrm { e } ^ { - a t } u ( - t ) \longleftrightarrow \frac { 1 } { s + a } , \qquad \mathcal { R } e \{ s \} < - a\tag{9.19}
$$

比较一下式(9.14)和式(9.19)可见，对例9.1和例9.2中的两个信号，它们的拉普拉斯变换代数表示式都是一样的；然而，这个代数表示式能成立的s域却大不相同。这就说明，在给出一个信号的拉普拉斯变换时，代数表示式和该表示式能成立的变量s值的范围都应该给出。一般把使积分式(9.

一般把使积分式(9.3)收敛的s值的范围称为拉普拉斯变换的收敛域(region of convergence)，特简记为$\scriptstyle \mathbf { R O C } _ { \circ }$ 也就是说，收敛域是由这样一些 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ 组成的，对这些s来说， ${ \pmb x } ( t ) { \bf e } ^ { - { \pmb \sigma } t }$ 的傅里叶变换收敛。随着我们深入讨论拉普拉斯变换的性质，关于收敛域将有更多的话要说。



图9.1(a)例9.1的收敛域；(b)例9.2的收敛域

表示收敛域的一个简便方法如图9.1所示。变量s是一个复数，在图9.1上展示出的复平面，一般称为与这个复变量有关的s平面。

1所示。变量s是一个复数，在图9.1上展示出的复平面，一般称为与这个复变量有关的s平面。沿水平轴是 $\pmb { \mathcal { R } e } \left\{ s \right\}$ 轴，沿垂直轴是 $I m { \big \{ } s { \big \} }$ 轴，水平轴和垂直轴有时分别称为 $\pmb { \sigma }$ 轴和jω轴。图9.1(a)的阴影部分就是对应例9.1的收敛域；而图9.1(b)的阴影部分指出了例9.2的收敛域。

例9.3 本例考虑的信号是两个实指数信号的和，即

$$
x ( t ) = 3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t )\tag{9.

20}
$$

于是其拉普拉斯变换的代数表示式为

$$
\begin{array} { l } { \displaystyle { X ( s ) = \int _ { - \infty } ^ { + \infty } \biggl [ 3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t ) \biggr ] \mathrm { e } ^ { - s t } \mathrm { d } t } } \\
 { \displaystyle { = \ 3 \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - 2 t } \mathrm { e } ^ { - s t } u ( t ) \mathrm { d } t - 2 \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - t } \mathrm { e } ^ { - s t } u ( t ) \mathrm { d } t } } \end{array}\tag{9.21}
$$

---

## 第 442 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 3 } { s + 2 } } - { \frac { 2 } { s + 1 } }\tag{9.22}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { e } } ^ { - ( 1 - 3 { \mathrm { j } } ) t } u ( t ) \longleftrightarrow \frac { \varDelta } { s + ( 1 - 3 { \mathrm { j } } ) } , \quad { \mathcal { R } } e \{ s \} > - 1\tag{9.27}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathrm { e } ^ { - 2 t } u ( t ) + \mathrm { e } ^ { - t } ( \cos 3 t ) u ( t )\tag{9.24}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \displaystyle \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1 } \\
 { \mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \displaystyle \frac { \mathcal { L } } { s + 2 } , \qquad \mathcal { R } e \{ s \} > - 2 } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { 1 } { s + 2 } + \frac { 1 } { 2 } \left( \frac { 1 } { s + ( 1 - 3 \mathrm { j } ) } \right) + \frac { 1 } { 2 } \left( \frac { 1 } { s + ( 1 + 3 \mathrm { j } ) } \right) , \quad \mathscr { R e } \{ s \} > - 1\tag{9.29}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\ X ( s ) = { \frac { N ( s ) } { D ( s ) } }\tag{9.31}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { 1 } { s + 2 } , \quad \mathcal { R } e \{ s \} > - 2\tag{9.26}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left[ \mathrm { e } ^ { - 2 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - ( 1 - 3 \mathrm { j } ) t } + \frac { 1 } { 2 } \mathrm { e } ^ { - ( 1 + 3 \mathrm { j } ) t } \right] u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { \mathscr { L } } { s ^ { 2 } + 3 s + 2 } , \quad \mathscr { R } e \{ s \} > - 1\tag{9.23}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { e } } ^ { - ( 1 + 3 { \mathrm { j } } ) t } u ( t ) \longleftrightarrow \frac { \cal L } { s + ( 1 + 3 { \mathrm { j } } ) } , \quad { \mathcal { R } } e \{ s \} > - 1\tag{9.28}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \ \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - 2 t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t + \frac { 1 } { 2 } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - ( 1 - 3 ) t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t + \frac { 1 } { 2 } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - ( 1 + 3 ) t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t\tag{9.25}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { e } } ^ { - 2 t } u ( t ) + { \mathrm { e } } ^ { - t } ( \cos 3 t ) u ( t ) \longleftrightarrow \frac { \mathcal { L } } { ( s ^ { 2 } + 2 s + 1 0 ) ( s + 2 ) } , \quad \mathcal { R } e \{ s \} > - 1\tag{9.30}
$$

式(9.21)中的每个积分式都与式(9.10)中的积分式具有相同的形式，这样就能利用例9.1的结果而得到

$$
X ( s ) = { \frac { 3 } { s + 2 } } - { \frac { 2 } { s + 1 } }\tag{9.22}
$$

为了确定它的收敛域，我们注意到，因为 $x ( t )$ 是两个实指数信号的和，而由式(9.21)可知，$\pmb { X } ( s )$ 是单独每一项的拉普拉斯变换之和。第一项是 $3 \mathrm { e } ^ { - 2 t } u \left( t \right)$ 的拉普拉斯变换，而第二项是$- 2 e ^ { - t } u ( t )$ 的拉普拉斯变换。由例9.1知道

$$
\begin{array} { r } { \mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \displaystyle \frac { 1 } { s + 1 } ,

1知道

$$
\begin{array} { r } { \mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \displaystyle \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1 } \\
 { \mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \displaystyle \frac { \mathcal { L } } { s + 2 } , \qquad \mathcal { R } e \{ s \} > - 2 } \end{array}
$$

于是，使这两项拉普拉斯变换都收敛的那些 $\pmb { \mathcal { R } } e \left\{ s \right\}$ 值的集合就是 $\mathcal { R } e \left\{ s \right\} > - 1$ ，这样把式(9.22)右边这两项合起来，就得到

$$
3 \mathrm { e } ^ { - 2 t } u ( t ) - 2 \mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { \mathscr { L } } { s ^ { 2 } + 3 s + 2 } , \quad \mathscr { R } e \{ s \} > - 1\tag{9.23}
$$

例9.

\quad \mathscr { R } e \{ s \} > - 1\tag{9.23}
$$

例9.4 本例要考虑实指数和复指数之和的信号为

$$
x ( t ) = \mathrm { e } ^ { - 2 t } u ( t ) + \mathrm { e } ^ { - t } ( \cos 3 t ) u ( t )\tag{9.24}
$$

利用欧拉关系，可写为

$$
x ( t ) = \left[ \mathrm { e } ^ { - 2 t } + \frac { 1 } { 2 } \mathrm { e } ^ { - ( 1 - 3 \mathrm { j } ) t } + \frac { 1 } { 2 } \mathrm { e } ^ { - ( 1 + 3 \mathrm { j } ) t } \right] u ( t )
$$

那 ${ \textit { \textbf { z } } } _ { \boldsymbol { x } \left( t \right) }$ 的拉普拉斯变换就能表示成

$$
X ( s ) = \ \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - 2 t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t + \frac { 1 } { 2 } \int _ { - \infty } ^ {

^ { - 2 t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t + \frac { 1 } { 2 } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - ( 1 - 3 ) t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t + \frac { 1 } { 2 } \int _ { - \infty } ^ { + \infty } \mathrm { e } ^ { - ( 1 + 3 ) t } u ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t\tag{9.25}
$$

式(9.25)中的每个积分都代表了在例9.1中所遇到过的拉普拉斯变换，即

$$
\mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { 1 } { s + 2 } , \quad \mathcal { R } e \{ s \} > - 2\tag{9.26}
$$

$$
{ \mathrm { e } } ^ { - ( 1 - 3 { \mathrm { j } } ) t } u ( t ) \longleftrightarrow \frac { \varDelta } { s + ( 1 - 3 { \mathrm { j } } ) } ,

\quad { \mathcal { R } } e \{ s \} > - 1\tag{9.27}
$$

$$
{ \mathrm { e } } ^ { - ( 1 + 3 { \mathrm { j } } ) t } u ( t ) \longleftrightarrow \frac { \cal L } { s + ( 1 + 3 { \mathrm { j } } ) } , \quad { \mathcal { R } } e \{ s \} > - 1\tag{9.28}
$$

为 $\daleth$ 使这三个拉普拉斯变换都同时收敛，必须有 $\mathcal { R } e \left\{ s \right\} > - 1$ ，因此x(t)的拉普拉斯变换为

$$
\frac { 1 } { s + 2 } + \frac { 1 } { 2 } \left( \frac { 1 } { s + ( 1 - 3 \mathrm { j } ) } \right) + \frac { 1 } { 2 } \left( \frac { 1 } { s + ( 1 + 3 \mathrm { j } ) } \right) , \quad \mathscr { R e } \{ s \} > - 1\tag{9.

\quad \mathscr { R e } \{ s \} > - 1\tag{9.29}
$$

或者，合并为公共分母得

$$
{ \mathrm { e } } ^ { - 2 t } u ( t ) + { \mathrm { e } } ^ { - t } ( \cos 3 t ) u ( t ) \longleftrightarrow \frac { \mathcal { L } } { ( s ^ { 2 } + 2 s + 1 0 ) ( s + 2 ) } , \quad \mathcal { R } e \{ s \} > - 1\tag{9.30}
$$

以上4个例子中的每一个，其拉普拉斯变换式都是有理的，也即都是复变量s的两个多项式之比，具有如下形式：

$$
\ X ( s ) = { \frac { N ( s ) } { D ( s ) } }\tag{9.31}
$$

其中， $N ( s )$ 和 $D ( s )$ 分别是分子多项式和分母多项式。正如在例9.3和例9.4中所见到的，只要${ \pmb x } ( t )$ 是实指数或复指数信号的线性组合， $X ( s )$ 就一定是有理的。并且，在9.

并且，在9.7节中将会看到，当线性时不变系统用线性常系数微分方程表征时，也会见到有理变换。除去一个常数因子外，在一个有理拉普拉斯变换式中，分子与分母多项式都能够用它们的根来表示，据此，在s平面内标出N(s)和D(s)根的位置，并指出收敛域，就提供了一种描述拉普拉斯变换的方便而形象的表示。例如，如果用“×”来表示式(9.23)中分母多项式的每个根的位置；用“”来表示式(9.23)中分子多项式的每个根的位置，在图9.2(a)中就展示了例9.3的拉普拉斯变换的s平面表示。图9.2(b)则是例9.4的拉普拉斯变换式分子和分母多项式的根所对应的图。每一个例子的收敛域都在相应的图上用阴影区给出。

---

## 第 443 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \delta ( t ) - { \frac { 4 } { 3 } } \mathrm { e } ^ { - t } u ( t ) + { \frac { 1 } { 3 } } \mathrm { e } ^ { 2 t } u ( t )\tag{9.32}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 对于有理拉普拉斯变换来说，因为在分子多项式的那些根上X(s)=0，故称其为X(s)的零点(zero):而在分母多项式的那些根上X(s)变成无界的，故称分母多项式的根为X(s)的极点(pole)。在有限s平面内，X(s)的零点和极点，除了一个常数因子外可以完全表征X(s)的代数表示式。通过s 平面内的极点和零点的 X(s)的表示就称为 X(s)的零-极点图(pole-zero plot)。然而，正如在例9.1和例9.2中所看到的，X(s)的代数表示式本身并不能确认该拉普拉斯变换的收敛域。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.2 (a)和(b)分别为例9.3和例9.4的拉普拉斯变换的s平面表示。图中每一个×标出相应拉普拉斯变换的一个极点位置，也就是分母多项式的一个根的位置。同理，每个〇标出一个零点，即分子多项式的一个根的位置。

[图像描述] part03_3312ff3cbfaeead3eb71b13858956a4f2ee8bc8b87cbc3a9ab4fbd830d7b09b8.jpg

s平面零极点分布图(a)，阴影网格背景，实轴负部有叉号极点。

同理，每个〇标出一个零点，即分子多项式的一个根的位置。收敛域用阴影区指出
Context: 另外，虽然不一定都需要给出一个有理变换X(s)的代数表示式，但是有时为了指明X(s)在无限远点的极点或零点，有了代数表示式倒是较为方便的。也就是说，如果分母多项式的阶次高于分子多项式的阶次，那么X(s)将随s趋于无穷大而变为零。

然而，正如在例9.1和例9.2中所看到的，X(s)的代数表示式本身并不能确认该拉普拉斯变换的收敛域。这也就是说，除了一个常数因子外，一个有理拉普拉斯变换的完全表征是由该变换的零-极点图与它的收敛域一起组成的(一般在s平面内，收敛域用阴影区表示，如图9.1和图9.2所示)。

相反，若分子多项式的阶次高于分母多项式的阶次，那么X(s)将随s趋于无穷大而变成无界。这样一种特性就可以把它们看成无穷远处的零点或极点。例如，在式(9.23)中的拉普拉斯变换的分母的阶为2，而分子的阶仅为1，所以在这种情况下，X(s)在无穷远点有一个零点。同样，在式(9.

同样，在式(9.30)中的拉普拉斯变换的分子的阶为2，而分母的阶为3，在无穷远点也有一个零点。一般来说，如果分母的阶次超出分子的阶次为h次，则X(s)在无穷远点一定有k阶零点；同理，若分子的阶次超出分母的阶次为k次，则X(s)在无穷远点一定有k阶极点。

对于有理拉普拉斯变换来说，因为在分子多项式的那些根上X(s)=0，故称其为X(s)的零点(zero):而在分母多项式的那些根上X(s)变成无界的，故称分母多项式的根为X(s)的极点(pole)。在有限s平面内，X(s)的零点和极点，除了一个常数因子外可以完全表征X(s)的代数表示式。通过s 平面内的极点和零点的 X(s)的表示就称为 X(s)的零-极点图(pole-zero plot)。然而，正如在例9.1和例9.2中所看到的，X(s)的代数表示式本身并不能确认该拉普拉斯变换的收敛域。这也就是说，除了一个常数因子外，一个有理拉普拉斯变换的完全表征是由该变换的零-极点图与它的收敛域一起组成的(一般在s平面内，收敛域用阴影区表示，如图9.1和图9.2所示)。



图9.

图9.2 (a)和(b)分别为例9.3和例9.4的拉普拉斯变换的s平面表示。图中每一个×标出相应拉普拉斯变换的一个极点位置，也就是分母多项式的一个根的位置。同理，每个〇标出一个零点，即分子多项式的一个根的位置。收敛域用阴影区指出

另外，虽然不一定都需要给出一个有理变换X(s)的代数表示式，但是有时为了指明X(s)在无限远点的极点或零点，有了代数表示式倒是较为方便的。也就是说，如果分母多项式的阶次高于分子多项式的阶次，那么X(s)将随s趋于无穷大而变为零。相反，若分子多项式的阶次高于分母多项式的阶次，那么X(s)将随s趋于无穷大而变成无界。这样一种特性就可以把它们看成无穷远处的零点或极点。例如，在式(9.

这样一种特性就可以把它们看成无穷远处的零点或极点。例如，在式(9.23)中的拉普拉斯变换的分母的阶为2，而分子的阶仅为1，所以在这种情况下，X(s)在无穷远点有一个零点。同样，在式(9.30)中的拉普拉斯变换的分子的阶为2，而分母的阶为3，在无穷远点也有一个零点。一般来说，如果分母的阶次超出分子的阶次为h次，则X(s)在无穷远点一定有k阶零点；同理，若分子的阶次超出分母的阶次为k次，则X(s)在无穷远点一定有k阶极点。

例9.5 设信号 x(t)为

$$
x ( t ) = \delta ( t ) - { \frac { 4 } { 3 } } \mathrm { e } ^ { - t } u ( t ) + { \frac { 1 } { 3 } } \mathrm { e } ^ { 2 t } u ( t )\tag{9.32}
$$

式(9.

32}
$$

式(9.32)中右边第二项和第三项的拉普拉斯变换都可由例9.1 求出，而单位冲激函数的拉普拉斯变换可直接求出为

---

## 第 444 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = 1 - \frac { 4 } { 3 } \frac { 1 } { s + 1 } + \frac { 1 } { 3 } \frac { 1 } { s - 2 } , \quad \mathcal { R e } \{ s \} > 2\tag{9.34}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.3 例9.5的零-极点图和收敛域
Context: 回顾式(9.6)，当 $\pmb { s } = \mathrm { j } \pmb { \omega }$ 时，拉普拉斯变换就是傅里叶变换。然而，如果这个拉普拉斯变换的收敛域不包括jω轴，即 $\mathcal { R } e \left\{ s \right\} = 0$ ，那么傅里叶变换就不收敛。正如从图9.3中所看到的，事实上这就是例9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \frac { ( s - 1 ) ^ { 2 } } { ( s + 1 ) ( s - 2 ) } , \quad \mathcal { R } e \{ s \} > 2\tag{9.35}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \infty\tag{9.36}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathcal { L } \{ \delta ( t ) \} = \int _ { - \infty } ^ { + \infty } \delta ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t = 1\tag{9.33}
$$

正如从图9.3中所看到的，事实上这就是例9.5的情况，与在 ${ \pmb x } ( t )$ 中 $\left( 1 / 3 \right) \mathrm { e } ^ { 2 t } u \left( t \right)$ 这一项没有傅里叶变换是一致 的。同时，从这个例子还可看到，式(9.35)中的两个零点出现在同一个s值上。一般都用零点或极点标志的重复次数来指出它们的阶数。在例9.5中有一个二阶零点在 $s = 1$ ，并且有两个一阶极点分别在 $s = - 1$ 和 $\pmb { s } = 2$ 。在这个例子中，收敛域位于最右边极点的右边。

在这个例子中，收敛域位于最右边极点的右边。一般来说，对于一个有理拉普拉斯变换，在极点位置和与一个给定的零-极点图有关的收敛域之间存在一种紧密的关系，并且一些具体的限制都与

$$
\mathcal { L } \{ \delta ( t ) \} = \int _ { - \infty } ^ { + \infty } \delta ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t = 1\tag{9.33}
$$

该结果对任何s值都成立。这就是说， $\mathcal { L } \left\{ \delta ( t ) \right\}$ 的收敛域是整个s平面。利用这个结果，再考虑到式(9.32)的其余两项，就得出

$$
X ( s ) = 1 - \frac { 4 } { 3 } \frac { 1 } { s + 1 } + \frac { 1 } { 3 } \frac { 1 } { s - 2 } , \quad \mathcal { R e } \{ s \} > 2\tag{9.34}
$$

或者

$$
X ( s ) = \frac { ( s - 1 ) ^ { 2 } } { ( s + 1 ) ( s - 2 ) } , \quad \mathcal { R } e \{ s \} > 2\tag{9.35}
$$

其中，这个收敛域是对 ${ \pmb x } ( t )$ 的三项拉普拉斯变换都收敛的s值的集合。

35}
$$

其中，这个收敛域是对 ${ \pmb x } ( t )$ 的三项拉普拉斯变换都收敛的s值的集合。该例的零-极点图及其收敛域如图9.3所示。另外，因为 $X ( s )$ 的分子、分母同阶次，所以 $\pmb { X } ( \pmb { s } )$ 无穷远点既无极点，也无零点。

回顾式(9.6)，当 $\pmb { s } = \mathrm { j } \pmb { \omega }$ 时，拉普拉斯变换就是傅里叶变换。然而，如果这个拉普拉斯变换的收敛域不包括jω轴，即 $\mathcal { R } e \left\{ s \right\} = 0$ ，那么傅里叶变换就不收敛。正如从图9.3中所看到的，事实上这就是例9.

正如从图9.3中所看到的，事实上这就是例9.5的情况，与在 ${ \pmb x } ( t )$ 中 $\left( 1 / 3 \right) \mathrm { e } ^ { 2 t } u \left( t \right)$ 这一项没有傅里叶变换是一致

图9.3 例9.5的零-极点图和收敛域

的。同时，从这个例子还可看到，式(9.35)中的两个零点出现在同一个s值上。一般都用零点或极点标志的重复次数来指出它们的阶数。在例9.5中有一个二阶零点在 $s = 1$ ，并且有两个一阶极点分别在 $s = - 1$ 和 $\pmb { s } = 2$ 。在这个例子中，收敛域位于最右边极点的右边。

在这个例子中，收敛域位于最右边极点的右边。一般来说，对于一个有理拉普拉斯变换，在极点位置和与一个给定的零-极点图有关的收敛域之间存在一种紧密的关系，并且一些具体的限制都与 ${ \pmb x } ( t )$ 的时域性质密切有关。下一节将说明这些限制和有关的性质。

9.2 拉普拉斯变换收敛域

从前面的讨论已经看到，拉普拉斯变换的全部特性不仅要求 $\pmb { X } ( \pmb { \mathscr { s } } )$ 的代数表示式，而且还应该伴随着收敛域的说明。这一点在例9.1和例9.2中体现得最为明显：两个很不相同的信号能够有完全相同的 $X ( s )$ 代数表示式，因此它们的拉普拉斯变换只有靠收敛域才能区分。这一节将说明对各种信号在收敛域上的某些具体限制。

这一节将说明对各种信号在收敛域上的某些具体限制。读者将会看到，理解了这些限制往往使我们仅仅从$\pmb { X } ( s )$ 的代数表示式和 ${ \pmb x } ( t )$ 在时域中的某些一般特征，就能明确地给出或构成收敛域。

这一性质来自于这样一个事实： $\pmb { X } ( s )$ 的收敛域是由这样一些 ${ \pmb s } = { \pmb \sigma } + \mathrm { j } { \pmb \omega }$ 所组成的，在那里${ \pmb x } ( t ) { \bf e } ^ { - { \pmb \sigma } t }$ 的傅里叶变换收敛，也就是说， ${ \pmb x } ( t )$ 的拉普拉斯变换的收敛域是由这样一些s值组成的，对于这些s值， ${ \pmb x } ( t ) { \mathbf e } ^ { - { \pmb \sigma } t }$ 是绝对可积的①，即

$$
\int _ { - \infty } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \infty\tag{9.36}
$$

因为这个条件只与 $\pmb { \sigma }$ ，即s的实部有关，所以就得到性质1。

① 对拉普拉斯变换及其数学性质的更完整和正规的讨论，其中包括收敛性，可参阅 E.

① 对拉普拉斯变换及其数学性质的更完整和正规的讨论，其中包括收敛性，可参阅 E. D. Rainville 所著 The Laplacc Transform:An Introduction(New York:Macmillan, 1963),以及 R. V. Churchill 和 J. W. Brown 所著 Complex Variables and Applications (5thed.)(NewYork:McGraw-Hill，1990)。注意，绝对可积条件就是在4.1节讨论傅里叶变换收敛时的狄里赫利条件之一。

---

## 第 445 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T _ { 1 } } ^ { T _ { 2 } } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \mathrm { e } ^ { - \sigma T _ { 2 } } \int _ { T _ { 1 } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t\tag{9.40}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.5（a)有限持续期信号乘以衰减指数；(b)有限持续期信号乘以增长指数
Context: ① 对拉普拉斯变换及其数学性质的更完整和正规的讨论，其中包括收敛性，可参阅 E. D. Rainville 所著 The Laplacc Transform:An Introduction(New York:Macmillan, 1963),以及 R. V. Churchill 和 J. W. Brown 所著 Complex Variables and Applications (5thed.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \left\{ \begin{array} { l l } { \mathrm { e } ^ { - a t } , \qquad } & { 0 < t < T } \\
 { 0 , } & { \ddagger \ddagger \vphantom { \frac { t } { t } } } \end{array} \right.\tag{9.41}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T _ { \parallel } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \mathrm { e } ^ { - \sigma T _ { \parallel } } \int _ { T _ { \parallel } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t\tag{9.39}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T _ { 1 } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t < \infty\tag{9.37}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.4 有限持续期信号
Context: 这个结果背后的直观性由图9.4和图9.5可以想到。也就是说，一个有限持续期的信号具有这个性质，它在某一有限区间之外都是零，如图9.4所示。在图9.5(a)中画出了图9.4这样的 ${ \pmb x } ( t )$ 乘以一个衰减的指数函数，而在图9.5(b)中则画出同一类型的信号乘以一个增长的指数函数。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T _ { 1 } } ^ { T _ { 2 } } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \infty\tag{9.38}
$$

5(b)中则画出同一类型的信号乘以一个增长的指数函数。因 为， ${ \pmb x } ( t )$ 为非零的区间是有限长的，所以指数加权永远不会无界，这样x(t)的可积性不会由于这个指数加权而破坏就是合情合理的了。

)(NewYork:McGraw-Hill，1990)。注意，绝对可积条件就是在4.1节讨论傅里叶变换收敛时的狄里赫利条件之一。 性质2 对有理拉普拉斯变换来说，收敛域内不包括任何极点。

图9.5（a)有限持续期信号乘以衰减指数；(b)有限持续期信号乘以增长指数

性质2 对有理拉普拉斯变换来说，收敛域内不包括任何极点。

这个性质，在到目前为止所研究的例子中都能很容易地看出。因为，在一个极点处，X(s)为无限大，式(9.3)的积分显然在极点处不收敛，所以收敛域内不能包括属于极点的s值。

性质3 如果x(t)是有限持续期，并且是绝对可积的，那么收敛域就是整个s平面。

这个结果背后的直观性由图9.4和图9.5可以想到。也就是说，一个有限持续期的信号具有这个性质，它在某一有限区间之外都是零，如图9.4所示。在图9.5(a)中画出了图9.4这样的 ${ \pmb x } ( t )$ 乘以一个衰减的指数函数，而在图9.

在图9.5(a)中画出了图9.4这样的 ${ \pmb x } ( t )$ 乘以一个衰减的指数函数，而在图9.5(b)中则画出同一类型的信号乘以一个增长的指数函数。因

图9.4 有限持续期信号

为， ${ \pmb x } ( t )$ 为非零的区间是有限长的，所以指数加权永远不会无界，这样x(t)的可积性不会由于这个指数加权而破坏就是合情合理的了。

性质3的一个更加正规的证明如 $F$ :假设x(t)是绝对可积的，所以有

$$
\int _ { T _ { 1 } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t < \infty\tag{9.

37}
$$

对于在收敛域内的 ${ \pmb { s } } = { \pmb { \sigma } } + \mathrm { \bf j } { \pmb { \omega } }$ ，就要求 ${ \pmb x } ( t ) { \bf e } ^ { - { \pmb \sigma } t }$ 是绝对可积的，即

$$
\int _ { T _ { 1 } } ^ { T _ { 2 } } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \infty\tag{9.38}
$$

式(9.37)表明当 $\mathcal { R } e \left\{ s \right\} = \sigma = 0$ 时的s平面在收敛域内。对于 $\sigma > 0 ,

37)表明当 $\mathcal { R } e \left\{ s \right\} = \sigma = 0$ 时的s平面在收敛域内。对于 $\sigma > 0 , \mathrm { ~ e ~ } ^ { - \sigma t }$ 在 ${ \pmb x } ( t )$ 为非零的区间内的最大值是 $\mathbf { e } ^ { - \sigma ^ { T } }$ ，因此可以写成

$$
\int _ { T _ { \parallel } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \mathrm { e } ^ { - \sigma T _ { \parallel } } \int _ { T _ { \parallel } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t\tag{9.39}
$$

因为式(9.39)的右边是有界的，所以左边也就是有界的；因此当 $\mathcal { R } e \left\{ s \right\} > 0$ 时的s平面必须也在收敛域内。

依类似的证明方法，若 ${ \pmb \sigma } < { \bf 0 }$ ，那么

$$
\int _ { T _ { 1 } } ^ { T _ { 2 } } | x ( t ) | \mathrm { e } ^ { - \sigma t } \mathrm { d } t < \mathrm { e } ^ { - \sigma T _ { 2 } } \int _ { T _ { 1 } } ^ { T _ { 2 } } \left| x ( t ) \right| \mathrm { d } t\tag{9.40}
$$

${ \pmb x } ( t ) { \mathbf e } ^ { - { \pmb \sigma } t }$ 也是绝对可积的。因此，收敛域包括整个s平面。

例9.6 设 ${ \pmb x } ( t )$ 为

$$
x ( t ) = \left\{ \begin{array} { l l } { \mathrm { e } ^ { - a t } , \qquad } & { 0 < t < T } \\
 { 0 , } & { \ddagger \ddagger \vphantom { \frac { t } { t } } } \end{array} \right.\tag{9.41}
$$

那么其傅里叶变换

---

## 第 446 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r l r } {  { \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 1 } t } \mathrm { d } t } } \\ & { } & { \qquad \quad \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { e } ^ { - ( \sigma _ { 1 } - \sigma _ { 0 } ) t } \mathrm { d } t } \\ & { } & { \qquad \leqslant \mathrm { e } ^ { - ( \sigma _ { 1 } - \sigma _ { 0 } ) T _ { 1 } } \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ {

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \int _ { 0 } ^ { T } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - s t } \mathrm { d } t = { \frac { 1 } { s + a } } [ 1 - \mathrm { e } ^ { - ( s + a ) T } ]\tag{9.42}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { s \to - a } X ( s ) = \operatorname* { l i m } _ { s \to - a } \left[ { \frac { { \frac { \mathrm { d } } { \mathrm { d } s } } ( 1 - { \mathrm e } ^ { - ( s + a ) T } ) } { { \frac { \mathrm { d } } { \mathrm { d } s } } ( s + a ) } } \right] = \operatorname* { l i m } _ { s \to - a } T { \mathrm e } ^ { - a T } { \mathrm e } ^ { - s T }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { X } ( - \pmb { a } ) = \pmb { T }\tag{9.43}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { d } t < \infty\tag{9.44}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { T _ { 1 } } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { d } t < \infty\tag{9.45}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 在x(t)为非零的区间上，保证指数型权函数是有界的，认识到这一点很重要，上面的讨论主要依据这一事实 ${ \bf \nabla } _ { : \bf x } ( t )$ 是有限持续期的。下面两个性质要讨论有关这一结果的一种变形，即 ${ \pmb x } ( t )$ 具有的有限范围仅仅在正时间或负时间方向上。 若在某有限时间 $T _ { 1 }$ 之前， ${ \pmb x } ( t ) = 0$ ，则称该信号为右边 $( \mathrm { \ r i g h t { - s i d e } } )$ 信号，如图9.6所示。

[图像描述] part03_b7d9d5e4739930bc18a7228e2cc2aa9390b8799fd6a53d44ce3e9f026fab0a00.jpg

教材文字段落性质4，说明x(t)为纯实数偶函数时的频谱特性。

6所示。对于这样一个信号，有可能不存在任何s值，使其拉普拉斯变换收敛。一个例子就是 ${ \pmb x } ( t ) = { \bf e } ^ { t ^ { 2 } } { \pmb u } ( t )$ 。然而，假如拉普拉斯变换对某一 $\pmb { \sigma }$ 值收敛，比如 $\pmb { \sigma } _ { 0 }$ ，那么
Structured table: <table><tr><td>性质4 如果  ${ \pmb x } ( t )$  全部s值都一定在收敛域内。</td>
<td>是右边信号，并且  $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  这条线位于收敛域内，那么  ${ \mathcal R e } \{ s \} > \sigma _ { 0 }$  的</td>
</tr>
</table>

$$
X ( s ) = \int _ { 0 } ^ { T } \mathrm { e } ^ { - a t } \mathrm { e } ^ { - s t } \mathrm { d } t = { \frac { 1 } { s + a } } [ 1 - \mathrm { e } ^ { - ( s + a ) T } ]\tag{9.42}
$$

在这个例子中，因为 ${ \boldsymbol { x } } ( t )$ 是有限长的，由性质3，其收敛域就是整个s平面。在式(9.42)中，形式上好像 $X ( s )$ 有一个极点在 $\pmb { s } = - \pmb { a }$ ，而这与根据性质3与收敛域由整个s平面所组成是不一致的。然而，事实上式(9.42)的代数表示式在 $\pmb { s } = - \pmb { a }$ 都是分子和分母的零点！

然而，事实上式(9.42)的代数表示式在 $\pmb { s } = - \pmb { a }$ 都是分子和分母的零点！为了确定 $\ s = \ - \ a$ 处的X(s)值，可以应用洛必达法则而得

$$
\operatorname* { l i m } _ { s \to - a } X ( s ) = \operatorname* { l i m } _ { s \to - a } \left[ { \frac { { \frac { \mathrm { d } } { \mathrm { d } s } } ( 1 - { \mathrm e } ^ { - ( s + a ) T } ) } { { \frac { \mathrm { d } } { \mathrm { d } s } } ( s + a ) } } \right] = \operatorname* { l i m } _ { s \to - a } T { \mathrm e } ^ { - a T } { \mathrm e } ^ { - s T }
$$

所以

$$
\pmb { X } ( - \pmb { a } ) = \pmb { T }\tag{9.

43}
$$

在x(t)为非零的区间上，保证指数型权函数是有界的，认识到这一点很重要，上面的讨论主要依据这一事实 ${ \bf \nabla } _ { : \bf x } ( t )$ 是有限持续期的。下面两个性质要讨论有关这一结果的一种变形，即 ${ \pmb x } ( t )$ 具有的有限范围仅仅在正时间或负时间方向上。

<table><tr><td>性质4 如果  ${ \pmb x } ( t )$  全部s值都一定在收敛域内。

<table><tr><td>性质4 如果  ${ \pmb x } ( t )$  全部s值都一定在收敛域内。</td>
<td>是右边信号，并且  $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  这条线位于收敛域内，那么  ${ \mathcal R e } \{ s \} > \sigma _ { 0 }$  的</td>
</tr>
</table>

若在某有限时间 $T _ { 1 }$ 之前， ${ \pmb x } ( t ) = 0$ ，则称该信号为右边 $( \mathrm { \ r i g h t { - s i d e } } )$ 信号，如图9.6所示。对于这样一个信号，有可能不存在任何s值，使其拉普拉斯变换收敛。一个例子就是 ${ \pmb x } ( t ) = { \bf e } ^ { t ^ { 2 } } { \pmb u } ( t )$ 。

一个例子就是 ${ \pmb x } ( t ) = { \bf e } ^ { t ^ { 2 } } { \pmb u } ( t )$ 。然而，假如拉普拉斯变换对某一 $\pmb { \sigma }$ 值收敛，比如 $\pmb { \sigma } _ { 0 }$ ，那么

$$
\int _ { - \infty } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { d } t < \infty\tag{9.44}
$$

或者，因为x(t)是右边信号，可等效为

$$
\int _ { T _ { 1 } } ^ { + \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { d } t < \infty\tag{9.45}
$$

如果 $\pmb { \sigma } _ { 1 } > \pmb { \sigma } _ { \pmb { 0 } }$ ，由于随 $t  + \infty \mathrm { ~ , ~ e ~ } ^ { - \sigma _ { i } t }$ 衰减得比 $\ e ^ { - \sigma _ { \phi } \prime }$ 快，如图9.

~ e ~ } ^ { - \sigma _ { i } t }$ 衰减得比 $\ e ^ { - \sigma _ { \phi } \prime }$ 快，如图9.7所示，那么 $\pmb { x } ( t ) \mathbf { e } ^ { - \pmb { \sigma } _ { 1 } t }$ 也就一定绝对可积。

正规一些，可以说，由于 $\pmb { \sigma } _ { 1 } > \pmb { \sigma } _ { 0 }$ ，而有

$$
\begin{array} { r l r } {  { \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 1 } t } \mathrm { d } t } } \\
 & { } & { \qquad \quad \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { e } ^ { - ( \sigma _ { 1 } - \sigma _ { 0 } ) t } \mathrm { d } t } \\
 & { } & { \qquad \leqslant \mathrm { e } ^ { - ( \sigma _ { 1 } - \sigma _ { 0 } ) T _ { 1 } } \int _ { T _ { 1 } } ^ { \infty } | x ( t ) | \mathrm { e } ^ { - \sigma _ { 0 } t } \mathrm { d } t } \end{array}\tag{9.46}
$$

因为 $T _ { \imath }$ 是有限值，根据式(9.45)，在式(9.

46}
$$

因为 $T _ { \imath }$ 是有限值，根据式(9.45)，在式(9.46)不等式的右边就是有限的，所以 $\pmb { x } ( t ) \mathbf { e } ^ { - \pmb { \sigma } _ { 1 } t }$ 就是绝对可积的。

应该注意到，在以上的证明中明显依赖这一事实 $\mathbf { \partial } : x ( t )$ 是右边信号。因而即使 $\pmb { \sigma } _ { 1 } > \pmb { \sigma } _ { 0 }$ ，随着$t \longrightarrow - \infty \mathrm { ~ , ~ e ~ } ^ { - \sigma , t }$ 发散快于 $\mathbf { e } ^ { - \sigma _ { 0 } t }$ ，但是由于 $t < T _ { 1 }$ 时 $x ( t ) = 0 , x ( t ) \mathrm { e } ^ { - \sigma _ { i } t }$ 在负的时间轴方向也不能无界地增长。

x ( t ) \mathrm { e } ^ { - \sigma _ { i } t }$ 在负的时间轴方向也不能无界地增长。同时，在这种情况下，如果有某一点s在收敛域内，那么所有位于这个s点右边的点，也就是所有具有更大实部的点，都在收敛域内。为此，这时一般就说收敛域是在右半平面(right-half plane)。

性质5 如果 ${ \pmb x } ( t )$ 是左边信号，并且 $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$ 这条线位于收敛域内，那么 ${ \mathcal R e } \{ s \} < \sigma _ { 0 }$ 的全部s值也一定在收敛域内。

---

## 第 447 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.6 右边信号
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.8 左边信号
Context: 若在某一有限时间 $T _ { 2 }$ 以后， ${ \pmb x } ( t ) = { \bf 0 }$ ，则称该信号为左边(left-sided)信号，如图9.8所示。这个性质的证明和直观性完全与性质4所做的类似。同时，对于一个左边信号，如果有某一点s在收敛域内，那么所有位于这个s点左边的点也都在收敛域内。因此一般就说收敛域是在左半平面(left-half plane)。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.9 双边信号分成右边信号和左边信号之和。(a)双边信号 $x ( t ) \ : ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 一个双边(two-sided)信号就是对 $\pmb { t } > \pmb { 0 }$ 和 $t < 0$ 都具有无限范围的信号，如图9.9(a)所示。对于这样一个信号，其收敛域可以这样求出：选取任一时间 $\pmb { T _ { 0 } }$ ，然而将 ${ \pmb x } ( t )$ 分成右边信号 ${ \pmb x } _ { R } \left( t \right)$ 和左边信号 ${ \pmb x } _ { \pmb L } ( t )$ 之和，如图9.9(b)和图9.9(c)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 一个双边(two-sided)信号就是对 $\pmb { t } > \pmb { 0 }$ 和 $t < 0$ 都具有无限范围的信号，如图9.9(a)所示。对于这样一个信号，其收敛域可以这样求出：选取任一时间 $\pmb { T _ { 0 } }$ ，然而将 ${ \pmb x } ( t )$ 分成右边信号 ${ \pmb x } _ { R } \left( t \right)$ 和左边信号 ${ \pmb x } _ { \pmb L } ( t )$ 之和，如图9.9(b)和图9.9(c)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: < \sigma _ { L }$ ，因而这两半平面有某些重合。如果不是这种情况，那么即使 ${ \pmb x } _ { R } \left( t \right)$ 和 ${ \pmb x } _ { L } \left( { \pmb t } \right)$ 的拉普拉斯变换存在，x(t)的拉普拉斯变换也不存在。 图9.9 双边信号分成右边信号和左边信号之和。(a)双边信号 $x ( t ) \ : ; ( \mathrm { b } ) \ : t < T _ { 0 }$ 等于零，而 $\dot { \iota } > T _ { 0 }$ 等于x(t)的右边信号； $( \mathbf { \nabla } \math

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.7 若x(t) 是右边信号，而 $\pmb { x } \left( \textbf { \em t } \right) \textbf { e } ^ { - \sigma _ { 0 } t }$ 是绝对可 积的，那么 $x \left( \mathrm { \Delta } t \right) { \mathrm { e } } ^ { - \sigma _ { 1 } t } ,

[图像描述] part03_b71b378bfee00611cf157640d7d173f18980127d17fc3e330779f76d7cbadf84.jpg

教材文字段落性质6，说明x(t)为实信号时X(jω)的共轭对称性质。

[图像描述] part03_df19787970a9f47b7040862fdabac5ac11adf76433eb968c6c5911970c7e3bae.jpg

光滑波形x(t)，中央隆起后衰减，标-T0与0。

[图像描述] part03_eccfb063c11d312a73c68f354f0f09e832d19586ad802ccc9a2a5e9a4b4825ce.jpg

波形xa(t)，从T0处阶跃上升后波动衰减趋稳(b)。

( \mathrm { b } ) \ : t < T _ { 0 }$ 等于零，而 $\dot { \iota } > T _ { 0 }$ 等于x(t)的右边信号； $( \mathbf { \nabla } \mathbf { c } ) \ t > T _ { 0 }$ 等于零，而 $\mathit { t } < T _ { 0 }$ 等于x(t)的左边信号
Context: 第9 章 拉普拉斯变换

\sigma _ { 1 } > \sigma _ { 0 }$ 也一定绝对可积
Context: 若在某一有限时间 $T _ { 2 }$ 以后， ${ \pmb x } ( t ) = { \bf 0 }$ ，则称该信号为左边(left-sided)信号，如图9.8所示。这个性质的证明和直观性完全与性质4所做的类似。同时，对于一个左边信号，如果有某一点s在收敛域内，那么所有位于这个s点左边的点也都在收敛域内。

9(b)和图9.9(c)所示。 ${ \pmb x } ( { \pmb t } )$ 的拉普拉斯变换的收敛域就是能使${ \pmb x } _ { R } ( t )$ 和 ${ \pmb x } _ { L } ( t )$ 两者的拉普拉斯变换都收敛的区域。根据性质4，对于某 $\pmb { \sigma } _ { R }$ 值， $\mathcal { L } \left\{ \boldsymbol { x } _ { R } ( t ) \right.

9(b)和图9.9(c)所示。 ${ \pmb x } ( { \pmb t } )$ 的拉普拉斯变换的收敛域就是能使${ \pmb x } _ { R } ( t )$ 和 ${ \pmb x } _ { L } ( t )$ 两者的拉普拉斯变换都收敛的区域。根据性质4，对于某 $\pmb { \sigma } _ { R }$ 值， $\mathcal { L } \left\{ \boldsymbol { x } _ { R } ( t ) \right.$ 的收敛域由 ${ \mathcal { R }

因此一般就说收敛域是在左半平面(left-half plane)。

$ 的收敛域由 ${ \mathcal { R } 
Structured table: <table><tr><td>性质6 如果x(t)是双边信号，并且 由s平面的一条带状区域组成，直线</td>
<td> $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  这条线位于收敛域内，那么收敛域就一定  $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  位于带中。</td>
</tr>
</table>

图9.6 右边信号

图9.7 若x(t) 是右边信号，而 $\pmb { x } \left( \textbf { \em t } \right) \textbf { e } ^ { - \sigma _ { 0 } t }$ 是绝对可 积的，那么 $x \left( \mathrm { \Delta } t \right) { \mathrm { e } } ^ { - \sigma _ { 1 } t } , \sigma _ { 1 } > \sigma _ { 0 }$ 也一定绝对可积

若在某一有限时间 $T _ { 2 }$ 以后， ${ \pmb x } ( t ) = { \bf 0 }$ ，则称该信号为左边(left-sided)信号，如图9.8所示。这个性质的证明和直观性完全与性质4所做的类似。同时，对于一个左边信号，如果有某一点s在收敛域内，那么所有位于这个s点左边的点也都在收敛域内。因此一般就说收敛域是在左半平面(left-half plane)。

图9.

因此一般就说收敛域是在左半平面(left-half plane)。

图9.8 左边信号

<table><tr><td>性质6 如果x(t)是双边信号，并且 由s平面的一条带状区域组成，直线</td>
<td> $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  这条线位于收敛域内，那么收敛域就一定  $\mathcal { R } e \left\{ s \right\} = \sigma _ { 0 }$  位于带中。</td>
</tr>
</table>

一个双边(two-sided)信号就是对 $\pmb { t } > \pmb { 0 }$ 和 $t < 0$ 都具有无限范围的信号，如图9.9(a)所示。

9(a)所示。对于这样一个信号，其收敛域可以这样求出：选取任一时间 $\pmb { T _ { 0 } }$ ，然而将 ${ \pmb x } ( t )$ 分成右边信号 ${ \pmb x } _ { R } \left( t \right)$ 和左边信号 ${ \pmb x } _ { \pmb L } ( t )$ 之和，如图9.9(b)和图9.9(c)所示。 ${ \pmb x } ( { \pmb t } )$ 的拉普拉斯变换的收敛域就是能使${ \pmb x } _ { R } ( t )$ 和 ${ \pmb x } _ { L } ( t )$ 两者的拉普拉斯变换都收敛的区域。根据性质4，对于某 $\pmb { \sigma } _ { R }$ 值， $\mathcal { L } \left\{ \boldsymbol { x } _ { R } ( t ) \right.

$ 的收敛域由 ${ \mathcal { R } } e \left\{ s \right\} > \sigma _ { R }$ 的半平面组成；而根据性质5，对于某 $\pmb { \sigma } _ { L }$ 值， $\pmb { \mathcal { L } } \{ \pmb { x } _ { L } ( t )$ 的收敛域由 $\mathcal { R } e \left\{ s \right\} < \sigma _ { L }$ 的半平面组成。 $\mathcal { L } \{ \pmb { x } ( t )$ 的收敛域就是这两个半平面的重叠部分，如图9.10所示。当然，这里假设 $\sigma _ { R } < \sigma _ { L }$ ，因而这两半平面有某些重合。如果不是这种情况，那么即使 ${ \pmb x } _ { R } \left( t \right)$ 和 ${ \pmb x } _ { L } \left( { \pmb t } \right)$ 的拉普拉斯变换存在，x(t)的拉普拉斯变换也不存在。

图9.9 双边信号分成右边信号和左边信号之和。(a)双边信号 $x ( t ) \ : ; ( \mathrm { b } ) \ : t < T _ { 0 }$ 等于零，而 $\dot { \iota } > T _ { 0 }$ 等于x(t)的右边信号； $( \mathbf { \nabla } \mathbf { c } ) \ t > T _ { 0 }$ 等于零，而 $\mathit { t } < T _ { 0 }$ 等于x(t)的左边信号

---

## 第 448 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { + b t } u ( - t ) \longleftrightarrow \frac { \mathcal { L } } { s - b } , \quad \mathcal { R } e \{ s \} < + b\tag{9.50}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.12 例9.7的零-极点图及其收敛域
Context: 426

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c) (b) (a)
Context: 425

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - b t } u ( t ) \longleftrightarrow \frac { 1 } { s + b } , \quad \mathcal { R } e \{ s \} > - b\tag{9.49}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.11 $b > 0$ 和 $b < 0$ 时的信号 $x ( t ) = \mathbf { e } ^ { - b \mathrm { i } t \mathrm { i } }$
Context: 是 $\pmb { \mathcal { R } } e \left\{ s \right\}$ 增加和 $\pmb { \mathcal { R } e } \left\{ \pmb { s } \right\}$ 减小)都是被极点所界定的，或者延伸到无限远。事实上，对有理拉普拉斯变换来说，下面这个性质总是成立的。 图9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: \dot { \iota } > T _ { 0 }$ 等于x(t)的右边信号； $( \mathbf { \nabla } \mathbf { c } ) \ t > T _ { 0 }$ 等于零，而 $\mathit { t } < T _ { 0 }$ 等于x(t)的左边信号 (c) (b) (a) 图9.10 (a)图9.9中 ${ \pmb x } _ { R } ( t )$ 的收敛域；(b)图9.9中 ${ \pmb x } _ { L } ( t )$ 的收敛域； $\mathbf { \Psi } ( \mathbf { c } ) \mathbf { \Psi } \mathbf { \Psi }

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathtt { e } ^ { - b | t | }\tag{9.47}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - b | t | } \ \overset { \mathcal { L } } { \longleftrightarrow } \ \frac { 1 } { s + b } - \frac { 1 } { s - b } = \frac { - 2 b } { s ^ { 2 } - b ^ { 2 } } , \quad - b < \mathcal { R } e \{ s \} < + b\tag{9.51}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 一个信号要么没有拉普拉斯变换，否则就一定属于由性质3到性质6这4类情况中的某一种。于是对具有某一拉普拉斯变换的信号而言，收敛域一定是整个s平面(有限长信号)、某一左半平面(左边信号)、某一右半平面(右边信号)或者一条带状收敛域(双边信号)这4种中的一种。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.10 (a)图9.9中 ${ \pmb x } _ { R } ( t )$ 的收敛域；(b)图9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathrm { e } ^ { - b t } u ( t ) + \mathrm { e } ^ { + b t } u ( - t )\tag{9.48}
$$

[图像描述] part03_7b6ab0d5d317ded0374d9179a25ea470800be91f096d62c5a906b437d2b3935b.jpg

s平面收敛域图，阴影区在σ1右侧。

[图像描述] part03_dcca56ce54e6afe3fc98a4786de9083707ced4ded9dbd47ed0f2ea7f51b3d1b9.jpg

双边指数脉冲e^(-b|t|)，0处峰1、两侧对称衰减，标b>0。

9中 ${ \pmb x } _ { R } ( t )$ 的收敛域；(b)图9.9中 ${ \pmb x } _ { L } ( t )$ 的收敛域； $\mathbf { \Psi } ( \mathbf { c } ) \mathbf { \Psi } \mathbf { \Psi } \mathbf { \Psi } \mathbf { \Psi } ( t ) =$ $\boldsymbol { x } _ { R } \left( \ t \right) \ + \boldsymbol { x } _ { L } \left( \ t \right)$ 的收敛域，这里假定(a)和(b)中的收敛域有重叠
Context: 例9.

在所有已经讨论过的例题中，收敛域都有一个另外的性质：收敛域在每一个方向上(也就是 $\pmb { \mathcal { R } } e \left\{ s \right\}$ 增加和 $\pmb { \mathcal { R } e } \left\{ \pmb { s } \right\}$ 减小)都是被极点所界定的，或者延伸到无限远。事实上，对有理拉普拉斯变换来说，下面这个性质总是成立的。

事实上，对有理拉普拉斯变换来说，下面这个性质总是成立的。 图9.11 $b > 0$ 和 $b < 0$ 时的信号 $x ( t ) = \mathbf { e } ^ { - b \mathrm { i } t \mathrm { i } }$ 图9.12 例9.7的零-极点图及其收敛域 性质7 如果 $x ( t )$ 的拉普拉斯变换X(s)是有理的，那么它的收

7 设x(t)为

(c)
(b)
(a)



图9.10 (a)图9.9中 ${ \pmb x } _ { R } ( t )$ 的收敛域；(b)图9.9中 ${ \pmb x } _ { L } ( t )$ 的收敛域； $\mathbf { \Psi } ( \mathbf { c } ) \mathbf { \Psi } \mathbf { \Psi } \mathbf { \Psi } \mathbf { \Psi } ( t ) =$ $\boldsymbol { x } _ { R } \left( \ t \right) \ + \boldsymbol { x } _ { L } \left( \ t \right)$ 的收敛域，这里假定(a)和(b)中的收敛域有重叠

例9.7 设x(t)为

$$
x ( t ) = \mathtt { e } ^ { - b | t | }\tag{9.47}
$$

对于 $b > 0$ 和 $b < 0$ 均如图9.11所示。因为这是一个双边信号，可将它分为右边信号和左边信号之和，即

$$
x ( t ) = \mathrm { e } ^ { - b t } u ( t ) + \mathrm { e } ^ { + b t } u ( - t )\tag{9.48}
$$

由例 9.

48}
$$

由例 9.1 有

$$
\mathrm { e } ^ { - b t } u ( t ) \longleftrightarrow \frac { 1 } { s + b } , \quad \mathcal { R } e \{ s \} > - b\tag{9.49}
$$

由例 9.2 有

$$
\mathrm { e } ^ { + b t } u ( - t ) \longleftrightarrow \frac { \mathcal { L } } { s - b } , \quad \mathcal { R } e \{ s \} < + b\tag{9.50}
$$

虽然，式(9.48)中每一单独项的拉普拉斯变换都有一个收敛域，但如果 $b \leqslant 0$ ，就没有公共的收敛域，于是对这样一些b值， ${ \boldsymbol { x } } ( t )$ 就没有拉普拉斯变换。如果 $.

如果 $. b > 0$ 则 ${ \pmb x } ( t )$ 的拉普拉斯变换是

$$
\mathrm { e } ^ { - b | t | } \ \overset { \mathcal { L } } { \longleftrightarrow } \ \frac { 1 } { s + b } - \frac { 1 } { s - b } = \frac { - 2 b } { s ^ { 2 } - b ^ { 2 } } , \quad - b < \mathcal { R } e \{ s \} < + b\tag{9.51}
$$

相应的零-极点图如图9.12所示，阴影区所指为收敛域。

一个信号要么没有拉普拉斯变换，否则就一定属于由性质3到性质6这4类情况中的某一种。于是对具有某一拉普拉斯变换的信号而言，收敛域一定是整个s平面(有限长信号)、某一左半平面(左边信号)、某一右半平面(右边信号)或者一条带状收敛域(双边信号)这4种中的一种。

在所有已经讨论过的例题中，收敛域都有一个另外的性质：收敛域在每一个方向上(也就是 $\pmb { \mathcal { R } } e \left\{ s \right\}$ 增加和 $\pmb { \mathcal { R } e } \left\{ \pmb { s } \right\}$ 减小)都是被极点所界定的，或者延伸到无限远。事实上，对有理拉普拉斯变换来说，下面这个性质总是成立的。



图9.11 $b > 0$ 和 $b < 0$ 时的信号 $x ( t ) = \mathbf { e } ^ { - b \mathrm { i } t \mathrm { i } }$

图9.12 例9.7的零-极点图及其收敛域

---

## 第 449 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } }\tag{9.52}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.13（a)例9.8的零-极点图；(b)对应于右边信号的收敛域；
Context: 13(c)对应于一个左边信号，而图9.13(d)则对应于一个双边信号。后面这两个信号中没有一个有傅里叶变换，因为它们的收敛域都不包括jω轴。 图9.13（a)例9.8的零-极点图；(b)对应于右边信号的收敛域； (c)对应于左边信号的收敛域；(d)对应于双边信号的收敛域 ## 9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 中所指出的，与这个代数表示式有关的有三种可能的收敛域，对应着三种不同的信号。与图9.13(b)零-极点图有关的是右边信号。因为收敛域包括jω轴，所以该信号的傅里叶变换收敛。图9.13(c)对应于一个左边信号，而图9.13(d)则对应于一个双边信号。后面这两个信号中没有一个有傅里叶变换，因为它们的收敛域都不包括jω轴。 图9.13（a)例9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \sigma + \mathrm { ~ j } \omega ) = { \mathcal { F } } \{ x ( t ) \mathrm { e } ^ { - \sigma t } \} = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \sigma t } \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.53}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 其零-极点图如图9.13(a)所示。正如在图9.13(b)\~图9.13(d)中所指出的，与这个代数表示式有关的有三种可能的收敛域，对应着三种不同的信号。与图9.13(b)零-极点图有关的是右边信号。因为收敛域包括jω轴，所以该信号的傅里叶变换收敛。图9.13(c)对应于一个左边信号，而图9.13(d)则对应于一个双边信号。后面这两个信号中没有一个有傅里叶变换，因为它们的收敛域都不包括jω轴。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 9.3 拉普拉斯逆变换

[图像描述] part03_8f3ed77e352495b4dfef617674b8ea09c2aaf18ff11277541511ae31ef2423b5.jpg

s平面收敛域图(b)，竖条阴影带，负实轴处叉号极点。

[图像描述] part03_e561cc9def51ffd410e25fff73aade4cb2795cb66b95f4a880d1e8ccdb1992ca.jpg

s平面极点图，负实轴上两个叉号极点。

[图像描述] part03_f3c84799141bd378e137d4a01ad79e58d82b3e52e02e59055f0186f5943fec9c.jpg

s平面收敛域图，竖条阴影带，负实轴处两叉号极点。

图9.13（a)例9.8的零-极点图；(b)对应于右边信号的收敛域； (c)对应于左边信号的收敛域；(d)对应于双边信号的收敛域 #

3 拉普拉斯逆变换 9.1节讨论了把一个信号的拉普拉斯变换看成该信号经指数加权后的傅里叶变换；也就是说，将s表示成 $\pmb { s } = \pmb { \sigm

性质7 如果 $x ( t )$ 的拉普拉斯变换X(s)是有理的，那么它的收敛域是被极点所界定的或延伸到无限远。另外，在收敛域内不包含 $X ( s )$ 的任何极点。

对于这一性质的正规证明有些烦琐，但它基本上是由于如下事实的一个结果：一个具有有理拉普拉斯变换的信号均由指数信号的线性组合构成，并且根据例9.1和例9.2，该线性组合中的每一项变换的收敛域一定有这一性质。作为性质7的一个结果，再与性质4和性质5结合在一起就有如下性质。

性质8 如果 ${ \pmb x } ( t )$ 的拉普拉斯变换 $X ( s )$ 是有理的，那么若 ${ \pmb x } ( t )$ 是右边信号，则其收敛域在s平面上位于最右边极点的右边;

若 ${ \pmb x } ( t )$ 是左边信号，则其收敛域在s平面上位于最左边极点的左边。

为了说明不同的收敛域如何与相同的零-极点图相联系，考虑下面这个例子。

例9.8 设有一拉普拉斯变换代数表示式为

$$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } }\tag{9.52}
$$

其零-极点图如图9.13(a)所示。正如在图9.13(b)\~图9.13(d)中所指出的，与这个代数表示式有关的有三种可能的收敛域，对应着三种不同的信号。与图9.13(b)零-极点图有关的是右边信号。因为收敛域包括jω轴，所以该信号的傅里叶变换收敛。图9.13(c)对应于一个左边信号，而图9.13(d)则对应于一个双边信号。

图9.13(c)对应于一个左边信号，而图9.13(d)则对应于一个双边信号。后面这两个信号中没有一个有傅里叶变换，因为它们的收敛域都不包括jω轴。





图9.13（a)例9.8的零-极点图；(b)对应于右边信号的收敛域；

图9.13（a)例9.8的零-极点图；(b)对应于右边信号的收敛域；



9.3 拉普拉斯逆变换

9.1节讨论了把一个信号的拉普拉斯变换看成该信号经指数加权后的傅里叶变换；也就是说，将s表示成 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ ，一个信号 ${ \boldsymbol { \mathscr { x } } } ( t )$ 的拉普拉斯变换是

$$
X ( \sigma + \mathrm { ~ j } \omega ) = { \mathcal { F } } \{ x ( t ) \mathrm { e } ^ { - \sigma t } \} = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - \sigma t } \mathrm { e } ^ { - \mathrm { j } \omega t } \mathrm { d } t\tag{9.53}
$$

---

## 第 450 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { s + 1 } } - { \frac { 1 } { s + 2 } }\tag{9.62}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x ( t ) = \frac { 1 } { 2 \pi \mathrm { j } } \int _ { \sigma - \mathrm { j } \infty } ^ { \sigma + \mathrm { j } \infty } X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s }\tag{9.56}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \sum _ { i = 1 } ^ { m } { \frac { A _ { i } } { s + a _ { i } } }\tag{9.57}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \mathrm { e } ^ { - \sigma t } = { \mathcal { F } } ^ { - 1 } \{ X ( \sigma + \mathrm { j } \omega ) \} = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } X ( \sigma + \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega\tag{9.54}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.58}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
A = [ ( s + 1 ) X ( s ) ] \vert _ { s = - 1 } = 1\tag{9.60}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
B = [ ( s + 2 ) X ( s ) ] | _ { s = - 2 } = - 1\tag{9.61}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } X ( \sigma + \mathrm { j } \omega ) \mathrm { e } ^ { ( \sigma + \mathrm { j } \omega ) t } \mathrm { d } \omega\tag{9.55}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { A } { s + 1 } } + { \frac { B } { s + 2 } }\tag{9.59}
$$

其中， $\mathbf { \nabla } _ { s } = \sigma + \mathrm { j } \omega$ 在收敛域中。可以利用式(4.9)的傅里叶逆变换关系对式(9.53)求逆变换为

$$
x ( t ) \mathrm { e } ^ { - \sigma t } = { \mathcal { F } } ^ { - 1 } \{ X ( \sigma + \mathrm { j } \omega ) \} = { \frac { 1 } { 2 \pi } } \int _ { - \infty } ^ { + \infty } X ( \sigma + \mathrm { j } \omega ) \mathrm { e } ^ { \mathrm { j } \omega t } \mathrm { d } \omega\tag{9.54}
$$

或者将两边各乘以 $\mathbf { e } ^ { \sigma ^ { t } }$ ，可得

$$
x ( t ) = \frac { 1 } { 2 \pi } \int _ { - \infty } ^ { + \infty } X ( \sigma + \mathrm { j } \omega ) \mathrm { e } ^ { ( \sigma + \mathrm { j } \omega ) t } \mathrm { d } \omega\tag{9.

55}
$$

这就是说，可以这样从拉普拉斯变换中来恢复 ${ \pmb x } ( t )$ :在收敛域内，将 $\pmb { \sigma }$ 固定不变，在ω从-∞到$+ \infty$ 变化的这一组 $\pmb { s } = \pmb { \sigma } + \mathrm { j } \pmb { \omega }$ 值上按式(9.55)求值。若将变量在式(9.55)中从 $\pmb { \omega }$ 改变为s，并利用 $\pmb { \sigma }$ 是常数这一点，可以将该式的意义更为突出，并对根据 $X ( s )$ 恢复 ${ \pmb x } ( t )$ 有更深刻的认识。

因为 $\pmb { \sigma }$ 是常数，所以 $\mathrm { d } s = \mathrm { j } \mathrm { d } \omega$ ，可得拉普拉斯逆变换的基本关系式为

$$
\boxed { x ( t ) = \frac { 1 } { 2 \pi \mathrm { j } } \int _ { \sigma - \mathrm { j } \infty } ^ { \sigma + \mathrm { j } \infty } X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s }\tag{9.56}
$$

上式说明， $x ( t )$ 可以用一个复指数信号的加权积分来表示。式(9.56)的积分路径是在s平面内对应于满足 $\mathcal { R } e \left\{ s \right\} = \sigma$ 的全部s点的这条直线，该直线平行于 $\mathrm { j } \omega$ 轴。再者，在收敛域内可以选取任何这样一条直线；也就是说，在收敛域内可以选取任何 $\pmb { \sigma }$ 值，而使 $X ( \sigma + \mathrm { j } \omega )$ 收敛。

对于一般的 $X ( s )$ 来说，这个积分的求值要求利用复平面的围线积分(在此不讨论)。然而，对于有理变换，求其拉普拉斯逆变换不必直接计算式(9.56)，而可以像在第4章求傅里叶逆变换所做的那样，采用部分分式展开的办法。这一过程基本上就是把一个有理代数表示式展开成低阶次项的线性组合。

例如，假设没有重阶极点，并假设分母多项式的阶高于分子多项式的阶，那么 $X ( s )$ 就可以展开为如下形式：

$$
X ( s ) = \sum _ { i = 1 } ^ { m } { \frac { A _ { i } } { s + a _ { i } } }\tag{9.57}
$$

根据 $X ( s )$ 的收敛域，该式中每一项的收敛域都能推演出来，然后由例9.1和例9.2，每一项的拉普拉斯逆变换都可被确定。在式(9.

1和例9.2，每一项的拉普拉斯逆变换都可被确定。在式(9.57)中每一项 $A _ { i } / ( s + a _ { i } )$ 的逆变换都有两种可能的选择，若收敛域位于极点 $\pmb { s } = - \pmb { a } _ { i }$ 的右边，那么这一项的逆变换就是 $A _ { i } \mathbf { e } ^ { - a _ { i } t } u ( t )$ ，是一个右边信号；若收敛域位于极点 $\mathbf { \boldsymbol { s } } ~ = ~ - ~ \mathbf { \boldsymbol { a } } _ { i }$ 的左边，那么这一项的逆变换就是 $- A _ { i } \mathbf { e } ^ { \mathbf { \alpha } ^ { - } a _ { i } t } u \left( \mathbf { \alpha } - t \right)$ ，是一个左边信号。将式(9.57)中每一项的逆变换相加，就得到 $X ( s )$ 的逆变换。详细过程最好通过几个例子来给出。

例9.

57)中每一项的逆变换相加，就得到 $X ( s )$ 的逆变换。详细过程最好通过几个例子来给出。

例9.9 设有 $X ( s )$ 为

$$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.58}
$$

为了求它的逆变换，先对它进行部分分式展开为

$$
X ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { A } { s + 1 } } + { \frac { B } { s + 2 } }\tag{9.59}
$$

根据附录A介绍的办法，将式(9.59)两边各乘以 $\left( s + 1 \right) \left( s + 2 \right)$ 。

59)两边各乘以 $\left( s + 1 \right) \left( s + 2 \right)$ 。然后令两边s的同阶次项的系数相等，可求出系数A和 $B _ { \circ }$ 另一种方法是利用下列关系：

$$
A = [ ( s + 1 ) X ( s ) ] \vert _ { s = - 1 } = 1\tag{9.60}
$$

$$
B = [ ( s + 2 ) X ( s ) ] | _ { s = - 2 } = - 1\tag{9.61}
$$

由此， $X ( s )$ 的部分分式展开式为

$$
X ( s ) = { \frac { 1 } { s + 1 } } - { \frac { 1 } { s + 2 } }\tag{9.62}
$$

---

## 第 451 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { c } { s + 2 } , \qquad \mathcal { R } e \{ s \} > - 2\tag{9.64}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
[ { \bf e } ^ { - t } - { \bf e } ^ { - 2 t } ] u ( t ) \longleftrightarrow \frac { 1 } { ( s + 1 ) ( s + 2 ) } , \qquad { \mathcal R e } \{ s \} > - 1\tag{9.65}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
- \mathrm { e } ^ { - t } u ( - t ) \longleftrightarrow \frac { \cal L } { s + 1 } , \quad { \mathcal R } e \{ s \} < - 1\tag{9.66}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
- \mathrm { e } ^ { - 2 t } u ( - t ) \xrightarrow { \mathcal { L } } \frac { 1 } { s + 2 } , \quad \mathcal { R } e \{ s \} < - 2\tag{9.67}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.14 例9.8的 X(s)的部分分式展开式中每一项收敛域的构成。(a) X(s)的零-极点图和收敛域；(b)在s = -1的极点及其收敛域；(c)在s = -2的极点及其收敛域
Context: 由例9.1和例9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 信号与系统(第二版)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = [ - \mathfrak { e } ^ { - t } + \mathfrak { e } ^ { - 2 t } ] u ( - t ) \longleftrightarrow \frac { L } { ( s + 1 ) ( s + 2 ) } , \quad \mathscr { R e } \{ s \} < - 2\tag{9.68}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.63}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: s + 2 ) X ( s ) ] | _ { s = - 2 } = - 1\tag{9.61} $$ 由此， $X ( s )$ 的部分分式展开式为 $$ X ( s ) = { \frac { 1 } { s + 1 } } - { \frac { 1 } { s + 2 } }\tag{9.62} $$ 图9.14 例9.8的 X(s)的部分分式展开式中每一项收敛域的构成。(a) X(s)的零-极点图和收敛域；(b)在s = -1的极点及其收敛域；(c)在s = -2的极点及其收敛域 由例9.1和例9.

[图像描述] part03_84b3641723a9b031d9394301eb3c58fb92bd5dd3cb0c41695fd98b9f91202935.jpg

s平面收敛域图(a)，竖条阴影带，标-χ2、-χ1处极点。

[图像描述] part03_e3c2692cd8ce2bca1c4b1a4a7db916396979cb6cc8524fa3581cb5b1394b7dc1.jpg

s平面收敛域图(b)，竖条阴影带，负实轴处叉号极点。

1和例9.2可知，根据收敛域是位于极点的左边还是右边，对于 $1 / ( s + a )$ 都有两种可能的逆变换，因此就需要确定与式(9.62)中每个一次项有关的收敛域。这个可以参照9.2节建立的收敛域性质来完成。因为X(s)的收敛域是 $\mathcal { R } e \left\{ s \right\} > - 1$ ，那么式(9.62)中的每一项的收敛域都应包括 $\mathcal { R } e \left\{ s \right\} > - 1$ 。

62)中的每一项的收敛域都应包括 $\mathcal { R } e \left\{ s \right\} > - 1$ 。然后，对于每一项来说，其收敛域就可以向左或向右(或向两边)延伸，直到被一个极点所界定或至无限远为止，如图9.14所示。图9.14(a)是由式(9.58)给出的X(s)的零-极点图和收敛域，而图9.14(b)和图9.14(c)就是式(9.62)中每一项的零-极点图及其收敛域。

1和例9.2可知，根据收敛域是位于极点的左边还是右边，对于 $1 / ( s + a )$ 都有两种可能的逆变换，因此就需

14(b)和图9.14(c)就是式(9.62)中每一项的零-极点图及其收敛域。总的收敛域在图中用阴影区表示。由图9.14(c)所代表的这一项，其收敛域还可以向左延伸如图示，直至被一个极点所界定。

图9.14 例9.8的 X(s)的部分分式展开式中每一项收敛域的构成。(a) X(s)的零-极点图和收敛域；(b)在s = -1的极点及其收敛域；(c)在s = -2的极点及其收敛域

由例9.1和例9.2可知，根据收敛域是位于极点的左边还是右边，对于 $1 / ( s + a )$ 都有两种可能的逆变换，因此就需要确定与式(9.62)中每个一次项有关的收敛域。这个可以参照9.2节建立的收敛域性质来完成。因为X(s)的收敛域是 $\mathcal { R } e \left\{ s \right\} > - 1$ ，那么式(9.62)中的每一项的收敛域都应包括 $\mathcal { R } e \left\{ s \right\} > - 1$ 。

62)中的每一项的收敛域都应包括 $\mathcal { R } e \left\{ s \right\} > - 1$ 。然后，对于每一项来说，其收敛域就可以向左或向右(或向两边)延伸，直到被一个极点所界定或至无限远为止，如图9.14所示。图9.14(a)是由式(9.58)给出的X(s)的零-极点图和收敛域，而图9.14(b)和图9.14(c)就是式(9.62)中每一项的零-极点图及其收敛域。总的收敛域在图中用阴影区表示。由图9.14(c)所代表的这一项，其收敛域还可以向左延伸如图示，直至被一个极点所界定。

因为收敛域位于这两个极点的右边，所以正如在图9.14(b)和图9.

因为收敛域位于这两个极点的右边，所以正如在图9.14(b)和图9.14(c)中所看到的，这两个单独项中的每一项的收敛域也就应在各自极点的右边，结果根据前一节的性质8可知，它们都对应于右边信号。由例9.1，式(9.62)中每一项的逆变换就是

$$
\mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.63}
$$

$$
\mathrm { e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { c } { s + 2 } , \qquad \mathcal { R } e \{ s \} > - 2\tag{9.64}
$$

由此可得

$$
[ { \bf e } ^ { - t } - { \bf e } ^ { - 2 t } ] u ( t ) \longleftrightarrow \frac { 1 } { ( s + 1 ) ( s + 2 ) } , \qquad { \mathcal R e } \{ s \} > - 1\tag{9.65}
$$

例9.

\qquad { \mathcal R e } \{ s \} > - 1\tag{9.65}
$$

例9.10 现在假设X(s)的代数表示式仍由式(9.58)给出，但收敛域是在 $\mathcal { R } e \left\{ s \right\} < - 2$ 的左半平面。X(s)的部分分式展开仅与它的代数表示式有关，所以式(9.62)仍然不变。然而，由于这个新的收敛域位于两个极点的左边，所以式(9.62)中每一项的收敛域也都必须位于极点的左边。这就是说，对应于极点 $s = - 1$ 这一项的收敛域是 $\mathcal { R } e \left\{ s \right\} < - 1$ ;而对应于极点 $s = - 2$ 这一项的收敛域是 $\mathcal { R } e \left\{ s \right\} < - 2$ 。那么，根据例9.2就有

$$
- \mathrm { e } ^ { - t } u ( - t ) \longleftrightarrow \frac { \cal L } { s + 1 } ,

那么，根据例9.2就有

$$
- \mathrm { e } ^ { - t } u ( - t ) \longleftrightarrow \frac { \cal L } { s + 1 } , \quad { \mathcal R } e \{ s \} < - 1\tag{9.66}
$$

$$
- \mathrm { e } ^ { - 2 t } u ( - t ) \xrightarrow { \mathcal { L } } \frac { 1 } { s + 2 } , \quad \mathcal { R } e \{ s \} < - 2\tag{9.67}
$$

所以有

$$
x ( t ) = [ - \mathfrak { e } ^ { - t } + \mathfrak { e } ^ { - 2 t } ] u ( - t ) \longleftrightarrow \frac { L } { ( s + 1 ) ( s + 2 ) } , \quad \mathscr { R e } \{ s \} < - 2\tag{9.68}
$$

例9.11 最后，假设式(9.58)的 $X ( s )$ ，其收敛域是 $- 2 < \mathcal { R } e \left\{ s \right\} < - 1$ ，这时收敛域在$s = - 1$ 极点的左边，所以这一项对应于式(9.

66)的左边信号；而收敛域在 $s = - 2$ 极点的右边，所

---

## 第 452 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = M { \frac { \prod _ { i = 1 } ^ { R } ( s - \beta _ { i } ) } { \prod _ { j = 1 } ^ { P } ( s - \alpha _ { j } ) } }\tag{9.70}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.15 分别代表复数 $s _ { 1 } , - a$ 和${ \bf \Xi } ( s _ { 1 } ~ - a )$ 的向量 ${ \bf { \vec { s } } } _ { 1 } ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \frac { 1 } { s + \frac { 1 } { 2 } } , ~ \mathcal { R } e \{ s \} > - \frac { 1 } { 2 }\tag{9.71}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega + 1 / 2 }\tag{9.72}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = - { \mathrm e } ^ { - t } u ( - t ) - { \mathrm e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { L } { ( s + 1 ) ( s + 2 ) } , \quad - 2 < \mathcal { R } e \{ s \} < - 1\tag{9.69}
$$

- a$ 和${ \bf \Xi } ( s _ { 1 } ~ - a )$ 的向量 ${ \bf { \vec { s } } } _ { 1 } , - { \bf { \vec { a } } }$ 和${ \pmb s } _ { 1 } \mathrm { ~ \pmb ~ - ~ } { \pmb a }$ 的复平面表示
Context: 地说，求拉普拉斯在任意s点上的值的几何求值法。

为了建立这一方法，首先考虑只有单个零点的拉普拉斯变换[即$X ( s ) = ( s - a )$ ]在某一给定的s，如 ${ \pmb s } = { \pmb s } _ { 1 }$ 处求值。这个代数表示式 $\mathbf { \beta _ { 1 } } \textrm { -- } \mathbf { \alpha } a$ 是两个复数的和，一个是 $\pmb { s } _ { 1 }$ ，另一个是 $- \pmb { a } $ 它们中的每一个都能在复平面内用一个向量来表示，如图9.

15所示。然后，代表这个复数 ${ \bf \Xi } ( s _ { 1 } - a )$ 的向量就是向量 ${ \pmb S } _ { 1 }$ 和 $- \pmb { a }$ 之和;在图9.15中可以看出，这个向量就是从 ${ \mathfrak { s } } = { \mathfrak { a } }$ 这个零点到点 $s _ { 1 }$ 的向量 $\pmb { s } _ { 1 } - \pmb { a } _ { \cir

以这一项对应于式(9.64)的右边信号。将两者合在一起求得

$$
x ( t ) = - { \mathrm e } ^ { - t } u ( - t ) - { \mathrm e } ^ { - 2 t } u ( t ) \longleftrightarrow \frac { L } { ( s + 1 ) ( s + 2 ) } , \quad - 2 < \mathcal { R } e \{ s \} < - 1\tag{9.69}
$$

正如在附录A中所讨论的，当 $X ( s )$ 有重阶极点，或者分母的阶次不高于分子的阶次时，部分分式展开式中除了在例9.9到例9.11中考虑的一次项外，还应包括其他项。到9.5节，当讨论完拉普拉斯变换的性质以后，还将讨论其他一些拉普拉斯变换对，连同拉普拉斯变换的性质一起，就能将例9.9所给出的求逆变换的方法推广到任意有理变换中去。

9.4 由零-极点图对傅里叶变换进行几何求值

在9.

9.4 由零-极点图对傅里叶变换进行几何求值

在9.1节已经看到，一个信号的傅里叶变换就是拉普拉斯变换在jω轴上的求值。这一节将讨论由与一个有理拉普拉斯变换有关的零-极点图来求傅里叶变换的一种求值方法，并且更一般

地说，求拉普拉斯在任意s点上的值的几何求值法。为了建立这一方法，首先考虑只有单个零点的拉普拉斯变换[即$X ( s ) = ( s - a )$ ]在某一给定的s，如 ${ \pmb s } = { \pmb s } _ { 1 }$ 处求值。这个代数表示式 $\mathbf { \beta _ { 1 } } \textrm { -- } \mathbf { \alpha } a$ 是两个复数的和，一个是 $\pmb { s } _ { 1 }$ ，另一个是 $- \pmb { a } $ 它们中的每一个都能在复平面内用一个向量来表示，如图9.15所示。

15所示。然后，代表这个复数 ${ \bf \Xi } ( s _ { 1 } - a )$ 的向量就是向量 ${ \pmb S } _ { 1 }$ 和 $- \pmb { a }$ 之和;在图9.15中可以看出，这个向量就是从 ${ \mathfrak { s } } = { \mathfrak { a } }$ 这个零点到点 $s _ { 1 }$ 的向量 $\pmb { s } _ { 1 } - \pmb { a } _ { \circ }$ 这样， $X ( s _ { 1 } )$ 的模就是这个向量的长度，而相位就是这个向量对于实轴的角度。

如果 $X ( s )$ 在 ${ \pmb s } = { \pmb a }$ 是一个极点，即X $( s ) = 1 / ( s - a )$ ，那么 $X ( s )$ 的分母就是上面讨论的同一向量，这时 $X ( s _ { 1 } )$ 的模是该向量(从极点 ${ \textit { \textbf { s } } } = a$ 到${ \pmb s } = { \pmb s } _ { 1 }$ 点)长度的倒数(reciprocal)，而相位则是该向量相对于实轴角度的负值(negative)。

图9.15 分别代表复数 $s _ { 1 } , - a$ 和${ \bf \Xi } ( s _ { 1 } ~ - a )$ 的向量 ${ \bf { \vec { s } } } _ { 1 } ,

- a$ 和${ \bf \Xi } ( s _ { 1 } ~ - a )$ 的向量 ${ \bf { \vec { s } } } _ { 1 } , - { \bf { \vec { a } } }$ 和${ \pmb s } _ { 1 } \mathrm { ~ \pmb ~ - ~ } { \pmb a }$ 的复平面表示

一个更一般的有理拉普拉斯变换是由上述讨论的零点和极点项的乘积所组成的，也就是说，一个有理拉普拉斯变换可以因式分解成

$$
X ( s ) = M { \frac { \prod _ { i = 1 } ^ { R } ( s - \beta _ { i } ) } { \prod _ { j = 1 } ^ { P } ( s - \alpha _ { j } ) } }\tag{9.70}
$$

为了求取 $X ( s )$ 在 $s = s _ { 1 }$ 的值，乘积中的每一项都可用一个从零点或极点到 $s _ { 1 }$ 点的向量来表示。

那么， $X ( s _ { 1 } )$ 的模就是各零点向量(从各个零点到 $s _ { 1 }$ 的向量)长度乘积的M倍被各极点向量(从各个极点到 $s _ { 1 }$ 的向量)长度的积相除，而复数 $\pmb { X } ( s _ { 1 } )$ 的相角则是这些零点向量相角的和减去这些极点向量相角的和。如果在式(9.70)中比例因子M是负的，则对应有一个附加相角 $\scriptstyle \mathfrak { \pi } _ { \circ }$ 如果 $X ( s )$ 有多阶极点或零点(或均有)，即相应于某些 $\pmb { \alpha } _ { i }$ 或/和 $\beta _ { i }$ 是相等的，那么这些多阶极点或零点向量的长度和相角在 $X ( s _ { \mathfrak { i } } )$ 中都应包括相应的倍数(等于极点或零点的阶)。

例9.

例9.12 有一X(s)为

$$
X ( s ) = \frac { 1 } { s + \frac { 1 } { 2 } } , ~ \mathcal { R } e \{ s \} > - \frac { 1 } { 2 }\tag{9.71}
$$

傅里叶变换为 $X ( s ) \mid _ { s = \mathrm { j } \omega }$ ，故该例的傅里叶变换就是

$$
X ( \mathrm { j } \omega ) = \frac { 1 } { \mathrm { j } \omega + 1 / 2 }\tag{9.72}
$$

---

## 第 453 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \frac { 1 } { \tau } \mathrm { e } ^ { - t / \tau } u ( t )\tag{9.75}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.17 式(9.76)一阶系统的零-极点图
Context: 从极点向量随 $\pmb { \omega }$ 变化的规律来看，很明显其频率响应 $H ( \mathrm { j } \omega )$ 的模随 $\pmb { \omega }$ 增加而单调下降，而 $H ( \mathrm { j } \omega )$ 则单调地从0下降到- $\cdot \pi ^ { \prime 2 }$ ，如图9.18中该系统的伯德图所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \frac { 1 } { s \tau + 1 } , \qquad \mathcal { R } e \{ s \} > - \frac { 1 } { \tau }\tag{9.76}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| X ( \mathrm { j } \omega ) | ^ { 2 } = \frac { 1 } { \omega ^ { 2 } + ( 1 / 2 ) ^ { 2 } }\tag{9.73}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.16 例9.12的零-极点图。 $\mid X ( \ j \omega ) \mid$ 就是图示向量长度的倒数，X(jω)是向量相角的负值
Context: $$
\Re X ( \mathrm { j } \omega ) = - \arcsin 2 \omega\tag{9.74}
$$ 傅里叶变换几何确定的价值往往在于近似观察整

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re X ( \mathrm { j } \omega ) = - \arcsin 2 \omega\tag{9.74}
$$

18中该系统的伯德图所示。同时也注意到，当 $\omega = 1 / \tau$ 时，极点向量的实部和虚部相等，从而频率响应的模从它在 ${ \pmb \omega } = { \bf 0 }$ 时的最大值下降了 $1 / \sqrt { 2 }$ ，或近似下降3 $\mathbf { d B }$ ;而此时频率响应的相位是 $\scriptstyle \mathtt { \cdot } \pi ^ { / 4 }$ 值。这与6.5.1节讨论一阶系统时所得结论相一致，在那里就将 $\omega = 1 / \tau$ 称为3 $\mathbf { d B } _ { \mathbf { \delta } }$ 点或转折频率，也就是 $H (

X(s)的零-极点图如图9.16所示。为了用几何法确定傅里叶变换，在图中构造了一个极点向量。傅里叶变换在频率 $\pmb { \omega }$ 处的模，就是从极点到虚轴上jω点向量长度的倒数， $\mathcal { F }$ 傅里叶变换的相位就是该向量相角的负值。由图9.16，从几何上可写出

$$
| X ( \mathrm { j } \omega ) | ^ { 2 } = \frac { 1 } { \omega ^ { 2 } + ( 1 / 2 ) ^ { 2 } }\tag{9.73}
$$

和

$$
\Re X ( \mathrm { j } \omega ) = - \arcsin 2 \omega\tag{9.74}
$$

图9.16 例9.12的零-极点图。 $\mid X ( \ j \omega ) \mid$ 就是图示向量长度的倒数，X(jω)是向量相角的负值

傅里叶变换几何确定的价值往往在于近似观察整

体特性。例如，在图9.

例如，在图9.16中很快能看出，极点向量的长度随ω的增加而单调增加，因此傅里叶变换的模将随 $\pmb { \omega }$ 的增加而单调下降。由零-极点图对傅里叶变换特性得出一般性结论的能力，下面会用一阶和二阶系统作为例子进一步说明。

9.4.1 一阶系统

作为例9.12的一般化，现在来考虑曾在6.5.1节较详细讨论过的一阶系统。这类系统的单位冲激响应是

$$
h ( t ) = \frac { 1 } { \tau } \mathrm { e } ^ { - t / \tau } u ( t )\tag{9.75}
$$

它的拉普拉斯变换就是

$$
H ( s ) = \frac { 1 } { s \tau + 1 } , \qquad \mathcal { R } e \{ s \} > - \frac { 1 } { \tau }\tag{9.76}
$$

其零-极点图如图9.17所示。

76}
$$

其零-极点图如图9.17所示。从该图可以看到，极点向量的长度在 $\omega = 0$ 最短，并随 $\pmb { \omega }$ 增加而单调增加；同时，极点向量的相角随 $\pmb { \omega }$ 从0增加到 $\infty$ 而单调地从0增加到 $\pi / 2$ 0

从极点向量随 $\pmb { \omega }$ 变化的规律来看，很明显其频率响应 $H ( \mathrm { j } \omega )$ 的模随 $\pmb { \omega }$ 增加而单调下降，而 $H ( \mathrm { j } \omega )$ 则单调地从0下降到- $\cdot \pi ^ { \prime 2 }$ ，如图9.18中该系统的伯德图所示。同时也注意到，当 $\omega = 1 / \tau$ 时，极点向量的实部和虚部相等，从而频率响应的模从它在 ${ \pmb \omega } = { \bf 0 }$ 时的最大值下降了

图9.17 式(9.

17 式(9.76)一阶系统的零-极点图

$1 / \sqrt { 2 }$ ，或近似下降3 $\mathbf { d B }$ ;而此时频率响应的相位是 $\scriptstyle \mathtt { \cdot } \pi ^ { / 4 }$ 值。这与6.5.1节讨论一阶系统时所得结论相一致，在那里就将 $\omega = 1 / \tau$ 称为3 $\mathbf { d B } _ { \mathbf { \delta } }$ 点或转折频率，也就是 $H ( \mathrm { j } \omega )$ 1伯德图的直线近似在斜率上有一个转折处的频率。在6.5.1节也已看到，时间常数控制了一阶系统的响应速度，而现在看到，这样一个系统在 $s = - 1 / \tau$ 的极点在负实轴上，它到原点的距离就是该时间常数的倒数。

从图示效果也能看到，时间常数，或者等效地说 $H ( s )$ 极点位置的变化如何改变一阶系统的特性。

从图示效果也能看到，时间常数，或者等效地说 $H ( s )$ 极点位置的变化如何改变一阶系统的特性。特别是，极点越朝左半平面移，系统的转折频率，或有效截止频率就会增加；同时，由式(9.75)和图6.19都可看到，极点向左移动对应于时间常数τ的减小，结果单位冲激响应就衰减得更快，而阶跃响应则有一个更快的上升时间。极点位置的实部和系统响应速度之间的这一关系一般总是成立的，即远离 $\mathrm { j } \omega$ 轴的那些极点，总是对应于单位冲激响应中的那些快速响应项。

---

## 第 454 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( \mathrm { j } \omega ) = \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega ) ^ { 2 } + 2 \zeta \omega _ { n } ( \mathrm { j } \omega ) + \omega _ { n } ^ { 2 } }\tag{9.78}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { \omega _ { n } ^ { 2 } } { s ^ { 2 } + 2 \zeta \omega _ { n } s + \omega _ { n } ^ { 2 } } } = { \frac { \omega _ { n } ^ { 2 } } { ( s - c _ { 1 } ) ( s - c _ { 2 } ) } }\tag{9.79}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t )\tag{9.77}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.18 一阶系统的频率响应
Context: 9.4.2 二阶系统

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 431

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { l } { c _ { 1 } = - \zeta \omega _ { n } + \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \\
 { c _ { 2 } = - \zeta \omega _ { n } - \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \\
 { M = \displaystyle \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } } } \end{array}
$$

[图像描述] part03_8b7a461cb62b657f370186db25062ab84a321e97330833af484b0ce20ce174da.jpg

相位曲线∠H(jω)，标渐近近似，从0降至约-3π/4。

[图像描述] part03_ad3a9b841f528214906d7caa91802b8820dbf885b92c4785715cc30e7bd39f2e.jpg

幅频20log|H(jω)|，标3dB点与渐近近似，滚降。

9.4.2 二阶系统

下面来讨论二阶系统，该系统也曾在6.5.2节较为详细地讨论过。对于这类系统的单位冲激响应和频率响应，曾分别由式(6.37)和式(6.33)给出为

$$
h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t )\tag{9.

77}
$$

其中，

$$
\begin{array} { l } { c _ { 1 } = - \zeta \omega _ { n } + \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \\
 { c _ { 2 } = - \zeta \omega _ { n } - \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \\
 { M = \displaystyle \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } } } \end{array}
$$

且

$$
H ( \mathrm { j } \omega ) = \frac { \omega _ { n } ^ { 2 } } { ( \mathrm { j } \omega ) ^ { 2 } + 2 \zeta \omega _ { n } ( \mathrm { j } \omega ) + \omega _ { n } ^ { 2 } }\tag{9.

78}
$$

单位冲激响应的拉普拉斯变换是

$$
H ( s ) = { \frac { \omega _ { n } ^ { 2 } } { s ^ { 2 } + 2 \zeta \omega _ { n } s + \omega _ { n } ^ { 2 } } } = { \frac { \omega _ { n } ^ { 2 } } { ( s - c _ { 1 } ) ( s - c _ { 2 } ) } }\tag{9.79}
$$

若 $\zeta > 1$ 时， $c _ { 1 }$ 和 $\pmb { c _ { 2 } }$ 都是实数，因此两个极点都位于实轴上，如图9.19(a)所示。 $\zeta > 1$ 的情况实质上就是如9.4.1节讨论的两个一次项的乘积。

19(a)所示。 $\zeta > 1$ 的情况实质上就是如9.4.1节讨论的两个一次项的乘积。因此在这种情况下， $H ( \mathrm { j } \omega )$ 随着1ω|的增加而单调下降，而 $\sphericalangle H ( \mathrm { j } \omega )$ 则由 ${ \pmb \omega } = { \bf 0 }$ 时为0变到 $\omega \to \infty$ 时的 $- \ \pi _ { \circ }$ 这点可从图9.19(a)得到证实，因为这两个极点中的每一个到点 $\mathrm { j } \omega$ 的向量长度都随 $\pmb { \omega }$ 的增加而单调增加，而每个极点向量的相角则随 $\pmb { \omega }$ 从0到 $\infty$ 的增加相应地从0增加到 ${ \pmb { \pi } } / 2 .$ 。同时也注意到，随着 $\pmb { \zeta }$ 的增加，一个极点移向$\mathrm { j } \omega$ 轴(这就是在单位冲激响应中衰减较慢的一项);

而另一个极点则移向左半平面(这就是在单位冲激响应中衰减较快的一项)。于是，在大的 $\pmb { \zeta }$ 值下，正是紧靠 $\mathbf { j } \omega$ 轴的这一极点支配着系统的响应。同样，从图9.19(b)所示的在 $\zeta \gg 1$ 下的极点向量来考虑，在低的频率部分，紧靠jω轴的极点向量的长度和相角随ω的变化，比远离 $\mathrm { j } \omega$ 轴的极点向量灵敏得多，所以在低频区域，频率响应特性主要受紧靠jω轴极点的影响。

---

## 第 455 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 离 $\mathrm { j } \omega$ 轴的极点向量灵敏得多，所以在低频区域，频率响应特性主要受紧靠jω轴极点的影响。 (a) (b) (d) 图9.19 (a) $\zeta > 1$ 时二阶系统的零-极点图；(b) $\zeta \gg 1$ 时的极点向量；(c) $0 < \zeta < 1$ 时二阶系统的零-极点图； $( \mathrm { ~ d ~ } ) 0 < \zeta < 1$ 时， $\omega = \om

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: omega$ 轴的这一极点支配着系统的响应。同样，从图9.19(b)所示的在 $\zeta \gg 1$ 下的极点向量来考虑，在低的频率部分，紧靠jω轴的极点向量的长度和相角随ω的变化，比远离 $\mathrm { j } \omega$ 轴的极点向量灵敏得多，所以在低频区域，频率响应特性主要受紧靠jω轴极点的影响。 (a) (b) (d) 图9.19 (a) $\zeta > 1$ 时二阶系统的零-极点图；(b) $\zeta \gg 1$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b) (d) 图9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 较慢的一项);而另一个极点则移向左半平面(这就是在单位冲激响应中衰减较快的一项)。于是，在大的 $\pmb { \zeta }$ 值下，正是紧靠 $\mathbf { j } \omega$ 轴的这一极点支配着系统的响应。同样，从图9.

[图像描述] part03_2ce3b8a935a0eba5a2af6c5bc0ebbd844789ca375e454db11718d41b3765ceca.jpg

s平面极点图，负实轴上有叉号极点，靠近原点处有标注。

[图像描述] part03_7222f5178ddd9400c7643ef70d513d32985d2d7ac72fb6631664906a8e976fb5.jpg

s平面极点图，负实轴-ω0处极点，标注2ω0√(ζ²-1)。

sk, 1lib.sk, z-l.pdf: (b) (d) 图9.19 (a) $\zeta > 1$ 时二阶系统的零-极点图；(b) $\zeta \gg 1$ 时的极点向量；(c) $0 < \zeta < 1$ 时二阶系统的零-极点图； $( \mathrm { ~ d ~ } ) 0 < \zeta < 1$ 时， $\omega = \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } }$ 和 $\omega = \omega ,

同样，从图9.19(b)所示的在 $\zeta \gg 1$ 下的极点向量来考虑，在低的频率部分，紧靠jω轴的极点向量的长度和相角随ω的变化，比远离 $\mathrm { j } \omega$ 轴的极点向量灵敏得多，所以在低频区域，频率响应特性主要受紧靠jω轴极点的影响。 (a) (b) ![](images/part03_615fd8abf52027509611dab9394a32c126d35196

$ $\sqrt { 1 - \zeta ^ { 2 } } \pm \zeta \omega ,$ 的极点向量
Context: 对于 $0 < \zeta < 1 , c _ { \mathrm { l } }$ 和 $\mathbf { \boldsymbol { c } } _ { 2 }$ 都是复数，所以零-极点图如图9.19(c)所示。相应地，单位冲激响应和阶跃响应都有振荡的部分。

19(c)所示。相应地，单位冲激响应和阶跃响应都有振荡的部分。应该注意到，这两个极点发生在复数共轭的位置上。事实上，由9.5.5节的讨论可知，对于一个实值信号，复数极点(和零点)总是共轭成对地出现的。

事实上，由9.5.5节的讨论可知，对于一个实值信号，复数极点(和零点)总是共轭成对地出现的。从这个图上，特别是当 $\pmb { \zeta }$ 较小时，这些极点很靠近jω轴，随着ω接近于 $\omega _ { n } \ \sqrt { 1 - \zeta ^ { 2 } }$ ，频率响应特性主要由第二象限内的这个极点所决定。

尤其是，在 $\omega = \omega , \ \sqrt { 1 - \zeta ^ { 2 } }$ 处，这个极点向量的长度有一个最小值，因此可以定性地预期到，频率响应的模在该频率附近应有一个峰值。由于有其他极点的存在，峰值不是真正出现在 $\omega = \omega _ { n } \ \sqrt { 1 - \zeta ^ { 2 }

(a)

(b)
(d)
图9.19 (a) $\zeta > 1$ 时二阶系统的零-极点图；(b) $\zeta \gg 1$ 时的极点向量；(c) $0 < \zeta < 1$ 时二阶系统的零-极点图； $( \mathrm { ~ d ~ } ) 0 < \zeta < 1$ 时， $\omega = \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } }$ 和 $\omega = \omega ,$ $\sqrt { 1 - \zeta ^ { 2 } } \pm \zeta \omega ,$ 的极点向量

对于 $0 < \zeta < 1 , c _ { \mathrm { l } }$ 和 $\mathbf { \boldsymbol { c } } _ { 2 }$ 都是复数，所以零-极点图如图9.19(c)所示。相应地，单位冲激响应和阶跃响应都有振荡的部分。应该注意到，这两个极点发生在复数共轭的位置上。事实上，由9.5.5节的讨论可知，对于一个实值信号，复数极点(和零点)总是共轭成对地出现的。

事实上，由9.5.5节的讨论可知，对于一个实值信号，复数极点(和零点)总是共轭成对地出现的。从这个图上，特别是当 $\pmb { \zeta }$ 较小时，这些极点很靠近jω轴，随着ω接近于 $\omega _ { n } \ \sqrt { 1 - \zeta ^ { 2 } }$ ，频率响应特性主要由第二象限内的这个极点所决定。尤其是，在 $\omega = \omega , \ \sqrt { 1 - \zeta ^ { 2 } }$ 处，这个极点向量的长度有一个最小值，因此可以定性地预期到，频率响应的模在该频率附近应有一个峰值。由于有其他极点的存在，峰值不是真正出现在 $\omega = \omega _ { n } \ \sqrt { 1 - \zeta ^ { 2 } }$ 处，而是在略比它小一点的频率上。图9.

图9.20(a)对于 $\omega _ { \mathrm { { n } } } = 1$ 和几个不同的 $\pmb { \zeta }$ 值，给出了频率响应的模，显然在极点附近有一个所期望的特性。当然，这与6.5.2节对二阶系统进行的分析是一致的。

---

## 第 456 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.20 $0 < \zeta < 1$ 时二阶系统的频率响应。（a）模特性；(b）相位特性
Context: $\pmb { \zeta }$ 固定而改变 ${ \pmb { \omega } } _ { \pmb { n } }$ ，在上面的讨论中仅改变了频率坐标的尺度，也就是说， $| \textbf { \em H } ( \mathrm { j } \omega )$ 1和$\sphericalangle H ( \mathrm { j } \omega )$ 仅仅取决于 ${ \pmb \omega } \mathrm { / } \omega _ { n }$ 。从图9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 对于 $\pmb { \omega } _ { n } = 1$ 和几个不同的 $\pmb { \zeta }$ 值，该二阶系统的相位特性如图9.20(b)所示。由图9.19(d)可以看到，第二象限极点向量的相角在频率 $\pmb { \omega }$ 由 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } - \zeta \omega _ { n }$ 变到 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } }$ 再变到 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } + \zeta \omega _ { n }$ 的过程中，由 $- \pi 4$ 到0再到 $\pi / 4$ 内变化 $^ { ,

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } - \zeta \omega _ { n } < \omega < \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } + \zeta \omega _ { n }
$$

[图像描述] part03_8e5240a8fe359daa0b989c0f4797e02e91c8b174e173dd188e82eba8c4e51675.jpg

幅频|H(jω)|，ω=0附近尖锐双峰，标ζ=0.1至0.4多条曲线。

从图9.19(c)中也很容易确定，当保持 ${ \pmb { \omega } } _ { \pmb { n } }$ 不变而变化 $\pmb { \zeta }$ 时，这些极点和系统特性是如何随 $\pmb { \zeta }$ 而改变的。因为 $\cos \theta = \zeta$ ，所以这两个极点就沿着半径为 $\omega _ { n }$ 的半圆移动。当 $\zeta = 0$ 时，这两个极点都在虚轴上，这就对应于在时域中单位冲激响应是无衰减的正弦振荡。随着 $\pmb { \zeta }$ 从0增加到1，这

\circ }$ 对于较小的 $\pmb { \zeta }$ 值，第三象限极点向量的相角在这个频率范围内的变化很小，其结果就是在这个频率间隔上， $\sphericalangle H ( \mathrm { j } \omega )$ 就有一个 $\scriptstyle \

因此，对于 $0 < \zeta < 1$ ，这个二阶系统是一个非理想的带通滤波器，参数 $\zeta$ 控制着频率响应的尖锐程度和峰值宽度。从图9.19(d)的几何性质也可看到，当频率ω在 $\omega _ { n } { \sqrt { 1 - \zeta ^ { 2 } } } .$ 上下各增减一个 $\smash { \zeta \omega _ { p } }$ 的值时，第二象限极点向量的长度对于 $\omega = \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } }$ 处的最小值来说就增加了 ${ \sqrt { 2 } } \cdot$ 倍。

这样，对于小的 $\pmb { \zeta }$ 值来说，远在第三象限的极点，其影响可以忽略， $| H ( \mathrm { j } \omega )$ 1在频率范围

$$
\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } - \zeta \omega _ { n } < \omega < \omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } + \zeta \omega _ { n }
$$

内就在其峰值 $1 / { \sqrt { 2 } } .$ 之内。若定义相对带宽B为这个频率间隔(即 $2 \zeta \omega _ { n } )$ 除以自然频率 ${ \pmb { \omega } } _ { \pmb { n } }$ ，则有$B = 2 \zeta$

因此， $\pmb { \zeta }$ 越接近于零，频率响应的峰值就越尖锐，峰值宽度就越窄。另外，B就是在6.5.

另外，B就是在6.5.2节定义的二阶系统品质因数 $Q$ 值的倒数，因此随着品质因数的增加，相对带宽减小，滤波器的频率选择性就越强。

对于 $\pmb { \omega } _ { n } = 1$ 和几个不同的 $\pmb { \zeta }$ 值，该二阶系统的相位特性如图9.20(b)所示。由图9.19(d)可以看到，第二象限极点向量的相角在频率 $\pmb { \omega }$ 由 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } - \zeta \omega _ { n }$ 变到 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } }$ 再变到 $\omega _ { n } \sqrt { 1 - \zeta ^ { 2 } } + \zeta \omega _ { n }$ 的过程中，由 $- \pi 4$ 到0再到 $\pi / 4$ 内变化 $^ { ,

\circ }$ 对于较小的 $\pmb { \zeta }$ 值，第三象限极点向量的相角在这个频率范围内的变化很小，其结果就是在这个频率间隔上， $\sphericalangle H ( \mathrm { j } \omega )$ 就有一个 $\scriptstyle \mathtt { \mathtt { \mathtt { \ m } } } 2$ 的急剧变化。这就是在图9.20(b)中所指出的。



图9.20 $0 < \zeta < 1$ 时二阶系统的频率响应。（a）模特性；(b）相位特性

$\pmb { \zeta }$ 固定而改变 ${ \pmb { \omega } } _ { \pmb { n } }$ ，在上面的讨论中仅改变了频率坐标的尺度，也就是说， $| \textbf { \em H } ( \mathrm { j } \omega )$ 1和$\sphericalangle H ( \mathrm { j } \omega )$ 仅仅取决于 ${ \pmb \omega } \mathrm { / } \omega _ { n }$ 。从图9.

从图9.19(c)中也很容易确定，当保持 ${ \pmb { \omega } } _ { \pmb { n } }$ 不变而变化 $\pmb { \zeta }$ 时，这些极点和系统特性是如何随 $\pmb { \zeta }$ 而改变的。因为 $\cos \theta = \zeta$ ，所以这两个极点就沿着半径为 $\omega _ { n }$ 的半圆移动。当 $\zeta = 0$ 时，这两个极点都在虚轴上，这就对应于在时域中单位冲激响应是无衰减的正弦振荡。随着 $\pmb { \zeta }$ 从0增加到1，这两个极点仍为复数，并移向左半平面，而且从原点到这两个极点的向量长度保持为常数 $\omega _ { n }$ 。随着极点的实部变得更负，有关的时间响应随 $\pmb { t } \longrightarrow \infty$ 衰减得更快。

随着极点的实部变得更负，有关的时间响应随 $\pmb { t } \longrightarrow \infty$ 衰减得更快。同时，正如已经看到的，随着 $\pmb { \zeta }$ 从0增加到1的过程，频率响应的相对带宽也随着增加，频率响应的尖锐程度渐渐降低，频率选择性变差。

---

## 第 457 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re H ( \mathrm { j } \omega ) = \pi - 2 \theta _ { 2 }\tag{9.80}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.21（a)全通系统的零-极点图； $( \dot { \mathbf { b } } )$ 全通系统频率响应的模和相位特性
Context: $H ( \mathrm { j } \omega )$ 的模和相位特性均如图9.21(b)所示。 9.5 拉普拉斯变换的性质

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } ( t ) \longleftrightarrow X _ { 1 } ( s ) , \mathtt { R O C } \not \in I _ { \partial R _ { 1 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\Re H ( \mathrm { j } \omega ) = \pi - 2 \arctan \left( \frac { \omega } { a } \right)\tag{9.81}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { a x _ { 1 } ( t ) + b x _ { 2 } ( t ) \longleftrightarrow a X _ { 1 } ( s ) + b X _ { 2 } ( s ) , \mathrm { R O C } \overleftrightarrow { \mathfrak { u } } \dag \mathbb { H } \left. R _ { 1 } \cap R _ { 2 } \right\} }\tag{9.82}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) \longleftrightarrow X _ { 2 } ( s ) , \mathrm { R O C } \varkappa \sharp R _ { 2 }
$$

9.4.3 全通系统

作为利用频率响应几何求值的最后一个例子，我们来考虑一个系统，其单位冲激响应的拉普拉斯变换有如图9.21(a)所示的零-极点图。由该图可明显看出，沿着jω轴的任何一点，其极点向量和零点向量的长度都是相等的，因而频率响应的模是一个常数而与频率无关。这样的系统称为全通系统(all-pass system)，因为它等增益(或等衰减)地通过所有频率。频率响应的相位是$\pmb { \theta } _ { 1 } - \pmb { \theta } _ { 2 }$ ，或者因为 $\pmb { \theta } _ { 1 } = \pmb { \pi } - \pmb { \theta } _ { 2 }$ ，所以

$$
\Re H ( \mathrm { j } \omega ) = \pi - 2 \theta _ { 2 }\tag{9.80}
$$

由图9.

80}
$$

由图9.21(a)可知， $\theta _ { 2 } = \arctan ( \omega / a )$ ，因此

$$
\Re H ( \mathrm { j } \omega ) = \pi - 2 \arctan \left( \frac { \omega } { a } \right)\tag{9.81}
$$

$H ( \mathrm { j } \omega )$ 的模和相位特性均如图9.21(b)所示。

图9.21（a)全通系统的零-极点图； $( \dot { \mathbf { b } } )$ 全通系统频率响应的模和相位特性

9.5 拉普拉斯变换的性质

在傅里叶变换的应用中，主要依赖于4.3节所获得的一组性质。这一节，将考虑相应的一组拉普拉斯变换的性质。很多结果的导出都和傅里叶变换中相应性质的导出是类似的，因此这里不进行详细推导，有些将在本章末习题中作为课后作业(见习题9.52至习题9.54)。

9.5.

52至习题9.54)。

9.5.1 线性性质

若

$$
x _ { 1 } ( t ) \longleftrightarrow X _ { 1 } ( s ) , \mathtt { R O C } \not \in I _ { \partial R _ { 1 } }
$$

且

$$
x _ { 2 } ( t ) \longleftrightarrow X _ { 2 } ( s ) , \mathrm { R O C } \varkappa \sharp R _ { 2 }
$$

则

$$
\boxed { a x _ { 1 } ( t ) + b x _ { 2 } ( t ) \longleftrightarrow a X _ { 1 } ( s ) + b X _ { 2 } ( s ) , \mathrm { R O C } \overleftrightarrow { \mathfrak { u } } \dag \mathbb { H } \left. R _ { 1 } \cap R _ { 2 } \right\} }\tag{9.82}
$$

正如所指出的，X(s)的收敛域至少是 $R _ { 1 }$ 和 $R _ { 2 }$ 的相交，这个交可以是空的；若是这样， $\pmb { X } ( s )$ 就没有收敛域，即 ${ \pmb x } ( t )$ 不存在拉普拉斯变换。例如，例9.7中式(9.

例如，例9.7中式(9.47)的 ${ \pmb x } ( t )$ ，在 $b > 0$ 时 $X ( s )$ 的收敛域就是在和式中这两项收敛域的交。若 $b < 0$ 则在 $R _ { 1 }$ 和 $R _ { 2 }$ 中没有公共点，即这个交是空的，因此 ${ \boldsymbol { x } } ( t )$ 就没有拉普拉斯变换。X(s)的收敛域也可能比这个“交”大。作为一个简单例子，在式(9.82)中，若 ${ \pmb x } _ { 1 } ( t ) = { \pmb x } _ { 2 } ( t )$ 且 $\mathbf { a } = - b$ ，则有 ${ \pmb x } ( t ) = { \bf 0 }$ ，因此 $\pmb { X } ( s ) = \mathbf { 0 }$ ，这样X(s)的收敛域就是整个s平面。

---

## 第 458 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (b)
Context: \left\{ s \right\} > - 1 _ { \circ }$ 然而，因为收敛域总是被一个极点或无限远点所界定，对这个例子来说， $\pmb { X } ( s )$ 的收敛域就能够再向左延伸，直至被 $s = - 2$ 的极点所界定为止，这就是由于在 $s = - 1$ 零极点抵消的结果。 (a) (b) (c) 图9.22 例9.13的零-极点图和收敛域。（a) $X _ { 1 } \left( s \right) ; \left( \mathbf { b } \right)$ 1 $X _ { 2 } \left( s \right) ; \left( \mathbf { c } \right)

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (a)
Context: 由此，在 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 的线性组合中，在 $s = - 1$ 的极点被 $s = - 1$ 的零点所抵消。 $X ( s ) = X _ { 1 } ( s )$ $- X _ { 2 } \left( s \right)$ 的零-极点图如图9.22(c)所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = x _ { 1 } ( t ) - x _ { 2 } ( t )\tag{9.83}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 2 } ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.85}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: (c) 图9.22 例9.13的零-极点图和收敛域。（a) $X _ { 1 } \left( s \right) ; \left( \mathbf { b } \right)$ 1 $X _ { 2 } \left( s \right) ;

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { s + 1 } } - { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { s + 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { 1 } { s + 2 } }\tag{9.86}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x ( t - t _ { 0 } ) \longleftrightarrow { \mathrm { ~ e } } ^ { - s t _ { 0 } } X ( s ) , \quad \mathrm { R O C } = R }\tag{9.87}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 1 } ( s ) = { \frac { 1 } { s + 1 } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.84}
$$

\left( \mathbf { b } \right)$ 1 $X _ { 2 } \left( s \right) ; \left( \mathbf { c } \right) X _ { 1 } \left( s \right) - X _ { 2 } \left( s \right) _ { \circ } X _ { 1 } \left( s \right) -$ $X _ { 2 } \left( s \right)$ 的收敛域包括 $R _ { 1 }$ 和 $R _ { 2 }$ 的交，这个交可以延伸到被极点 $s = - 2$ 界定为止
Context: 9.5.2 时移性质

$X ( s ) = X _ { 1 } ( s )$ $- X _ { 2 } \left( s \right)$ 的零-极点图如图9.22(c)所示。 $\pmb { { \cal X } } _ { 1 } \left( s \right)$ 和 $X _ { 2 } ( s )$ 的收敛域的交是 $\mathcal { R } e \left\{ s \right\} > - 1 _ { \circ }$ 然而，因为收敛域总是被一个极点或无限远点所界定，对这个例子来说， $\pmb { X } ( s )$ 的收敛域就能够再向左延伸，直至被 $s = - 2$ 的极点所界定为止，这就是由于在 $s = - 1$ 零极点抵消的结果。

与一些项的线性组合相联系的收敛域，总可以利用在9.2节得到的关于收敛域的性质来构成。具体而言，根据这些单项收敛域的公共相交部分(假定各单项收敛域有相交部分)，就能找到一条线或一个带状区域在这个线性组合的收敛域中，然后将其向右延伸( $\mathcal { R } e \left\{ s \right\}$ 增加)和向左延伸 $\langle \mathcal { R } e \left\{ s \right\}$ 减小)，直到最近的极点(这个极点也可能在无限远)为止。

例9.13 这个例子要说明一个由信号的线性组合构成的信号，其拉普拉斯变换的收敛域有时可能会延伸到超过这些单项收敛域的交。考虑信号

$$
x ( t ) = x _ { 1 } ( t ) - x _ { 2 } ( t )\tag{9.

考虑信号

$$
x ( t ) = x _ { 1 } ( t ) - x _ { 2 } ( t )\tag{9.83}
$$

其中 ${ \pmb x } _ { 1 } ( t )$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 的拉普拉斯变换分别是

$$
X _ { 1 } ( s ) = { \frac { 1 } { s + 1 } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.84}
$$

和

$$
X _ { 2 } ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.85}
$$

$X _ { \mathfrak { i } } \left( s \right)$ 和 $X _ { 2 } \left( s \right)$ 的零-极点图及收敛域如图9.22(a)和图9.22(b)所示。由式(9.

22(a)和图9.22(b)所示。由式(9.82)知

$$
X ( s ) = { \frac { 1 } { s + 1 } } - { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { s + 1 } { ( s + 1 ) ( s + 2 ) } } = { \frac { 1 } { s + 2 } }\tag{9.86}
$$

由此，在 ${ \pmb x } _ { 1 } \left( t \right)$ 和 ${ \pmb x } _ { 2 } \left( t \right)$ 的线性组合中，在 $s = - 1$ 的极点被 $s = - 1$ 的零点所抵消。 $X ( s ) = X _ { 1 } ( s )$ $- X _ { 2 } \left( s \right)$ 的零-极点图如图9.22(c)所示。

$X ( s ) = X _ { 1 } ( s )$ $- X _ { 2 } \left( s \right)$ 的零-极点图如图9.22(c)所示。 $\pmb { { \cal X } } _ { 1 } \left( s \right)$ 和 $X _ { 2 } ( s )$ 的收敛域的交是 $\mathcal { R } e \left\{ s \right\} > - 1 _ { \circ }$ 然而，因为收敛域总是被一个极点或无限远点所界定，对这个例子来说， $\pmb { X } ( s )$ 的收敛域就能够再向左延伸，直至被 $s = - 2$ 的极点所界定为止，这就是由于在 $s = - 1$ 零极点抵消的结果。

(a)

(b)

(c)
图9.22 例9.13的零-极点图和收敛域。（a) $X _ { 1 } \left( s \right) ; \left( \mathbf { b } \right)$ 1 $X _ { 2 } \left( s \right) ;

（a) $X _ { 1 } \left( s \right) ; \left( \mathbf { b } \right)$ 1 $X _ { 2 } \left( s \right) ; \left( \mathbf { c } \right) X _ { 1 } \left( s \right) - X _ { 2 } \left( s \right) _ { \circ } X _ { 1 } \left( s \right) -$ $X _ { 2 } \left( s \right)$ 的收敛域包括 $R _ { 1 }$ 和 $R _ { 2 }$ 的交，这个交可以延伸到被极点 $s = - 2$ 界定为止

9.5.2 时移性质

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

则

$$
\boxed { x ( t - t _ { 0 } ) \longleftrightarrow { \mathrm { ~ e } } ^ { - s t _ { 0 } } X ( s ) , \quad \mathrm { R O C } = R }\tag{9.87}
$$

---

## 第 459 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( - t ) \ \longleftrightarrow \ X ( - s ) , \quad { \mathrm { R O C } } = - R\tag{9.91}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \mathtt { R O C } = R
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { \mathrm { e } ^ { s _ { 0 } t } \boldsymbol { x } ( t ) } \ \xleftarrow { \mathcal { L } } \ \boldsymbol { X } ( s - s _ { 0 } ) , \quad \mathrm { R O C } = \boldsymbol { R } + \ \mathcal { R e } \{ s _ { 0 } \}\tag{9.88}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 这就是说， $\pmb { X } \big ( s - s _ { 0 } \big )$ 的收敛域是 $X ( s )$ 的收敛域平移一个 $\mathcal { R } e \left\{ s _ { 0 } \right\}$ 。于是，对位于R中的任何一个s值， $s + \mathcal { R } e \{ s _ { 0 } \}$ 的值一定在 $R _ { 1 }$ 中，如图9.23所示。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x ( a t ) \ \longleftrightarrow \ \frac { 1 } { | a | } X \left( \frac { s } { a } \right) , \quad \mathrm { R O C } \ R _ { 1 } = | a | R }\tag{9.90}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.23 s域平移在收敛域上的影响。(a) X(s)的收敛域；(b) $X ( s - s _ { 0 } )$ 的收敛域
Context: 式(9.88)的一个重要的特殊情况是当 ${ \pmb s } _ { 0 } = \mathrm { j } { \pmb \omega } _ { 0 }$ 时，也就是当一个信号 ${ \pmb x } ( t )$ 用来调制一个周期复指数信号 $\mathbf { e } ^ { j \omega _ { \mathrm { o } } t }$ 时，式(9.88)就变成

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } x ( t ) \longleftrightarrow X ( s - \mathrm { j } \omega _ { 0 } ) , \quad \mathrm { R O C } = R\tag{9.89}
$$

[图像描述] part03_4a355fcb261ad31faab3835a14ba1f1d18badf5f142ff0aeb6841f4e1af4382c.jpg

s平面收敛域图(a)，阴影竖条带标示ROC，标r1、r2与极点叉号。

23所示。应该注意，如果X(s)有一个极点或零点在s$\pmb { = } \pmb { a }$ ，那么 $\pmb { X } ( s - s _ { 0 } )$ 就有一个极点或零点在 $\mathscr { s } - \mathscr { s } _ { 0 } = \mathscr { a }$ ，也就是 $\pmb { s } = \pmb { a } + \pmb { s } _ { 0 }$ 0

9.5.3 s域平移

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

则

$$
\boxed { \mathrm { e } ^ { s _ { 0 } t } \boldsymbol { x } ( t ) } \ \xleftarrow { \mathcal { L } } \ \boldsymbol { X } ( s - s _ { 0 } ) , \quad \mathrm { R O C } = \boldsymbol { R } + \ \mathcal { R e } \{ s _ { 0 } \}\tag{9.88}
$$

这就是说， $\pmb { X } \big ( s - s _ { 0 } \big )$ 的收敛域是 $X ( s )$ 的收敛域平移一个 $\mathcal { R } e \left\{ s _ { 0 } \right\}$ 。于是，对位于R中的任何一个s值， $s + \mathcal { R } e \{ s _ { 0 } \}$ 的值一定在 $R _ { 1 }$ 中，如图9.23所示。

23所示。应该注意，如果X(s)有一个极点或零点在s$\pmb { = } \pmb { a }$ ，那么 $\pmb { X } ( s - s _ { 0 } )$ 就有一个极点或零点在 $\mathscr { s } - \mathscr { s } _ { 0 } = \mathscr { a }$ ，也就是 $\pmb { s } = \pmb { a } + \pmb { s } _ { 0 }$ 0



图9.23 s域平移在收敛域上的影响。(a) X(s)的收敛域；(b) $X ( s - s _ { 0 } )$ 的收敛域

式(9.88)的一个重要的特殊情况是当 ${ \pmb s } _ { 0 } = \mathrm { j } { \pmb \omega } _ { 0 }$ 时，也就是当一个信号 ${ \pmb x } ( t )$ 用来调制一个周期复指数信号 $\mathbf { e } ^ { j \omega _ { \mathrm { o } } t }$ 时，式(9.

88)就变成

$$
\mathrm { e } ^ { \mathrm { j } \omega _ { 0 } t } x ( t ) \longleftrightarrow X ( s - \mathrm { j } \omega _ { 0 } ) , \quad \mathrm { R O C } = R\tag{9.89}
$$

式(9.89)的右边可以看成在s平面内平行于实轴的一个平移，这就是说，若 ${ \pmb x } ( t )$ 的拉普拉斯变换在 ${ s } = a$ 有一个极点或零点，那么 ${ \mathbf e } ^ { \mathrm { j } \omega _ { 0 } \iota } { \pmb x } ( \iota )$ 就在 $\begin{array} { r } { s = a + \mathrm { j } \omega _ { 0 } } \end{array}$ 有一个极点或零点。

9.5.4 时域尺度变换

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \mathtt { R O C } = R
$$

则

$$
\boxed { x ( a t ) \ \longleftrightarrow \ \frac { 1 } { | a | } X \left( \frac { s } { a } \right) ,

\quad \mathrm { R O C } \ R _ { 1 } = | a | R }\tag{9.90}
$$

这就是说，对于在R中的任何s值[见图 $9 , 2 4 ( \mathrm { \pmb a } ) ] , \pmb { a } \cdot \boldsymbol { s }$ 的值一定位于 $R _ { 1 }$ 中，如图9.24(b)所示，这里 $\mathbf { 0 } < a < 1$ 。注意，对于 $0 < a < 1 , X ( s )$ 的收敛域要变为原来的a倍，如图9.24(b)所示；而对于${ \pmb a } > { \pmb 1 }$ ，收敛域要扩展为原来的a倍。另外，式(9.90)还意味着，若a为负，收敛域就要进行倒置再加一个尺度变换。特别是，如图9.

90)还意味着，若a为负，收敛域就要进行倒置再加一个尺度变换。特别是，如图9.24(c)所示，该图是对应于 $- 1 < a < 0$ 的情况， $1 / | a | \ X ( s / a )$ 的收敛域涉及关于 $\mathrm { j } \omega$ 轴的反转，再加上一个 $1 / | a |$ 因子的收敛域大小的变化。因此， ${ \boldsymbol { x } } ( t )$ 的时间反转就形成收敛域的反转，即

$$
x ( - t ) \ \longleftrightarrow \ X ( - s ) , \quad { \mathrm { R O C } } = - R\tag{9.91}
$$

---

## 第 460 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = X ^ { \ast } ( s ^ { \ast } ) \quad x ( t ) \nrightarrow k \nrightarrow k\tag{9.94}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 因子的收敛域大小的变化。因此， ${ \boldsymbol { x } } ( t )$ 的时间反转就形成收敛域的反转，即 $$ x ( - t ) \ \longleftrightarrow \ X ( - s ) , \quad { \mathrm { R O C } } = - R\tag{9.91} $$ 图9.24 时域尺度变换在收敛域上的影响。(a) X(s)的收敛域；(b) $0 < a < 1$ (1/1al)X(s/a)的收敛域; $( \mathrm { \bf ~ c } ) - 1 < a < 0$ ,(1/1a|)X(s/a)的收敛域 ## 9.5.5 共轭 若 $$ x ( t ) \ \l

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x _ { 1 } ( t ) * x _ { 2 } ( t ) \longleftrightarrow X _ { 1 } ( s ) X _ { 2 } ( s ) , \quad \mathrm { R O C } \not \in \not \equiv \not { R } _ { 1 } \wedge \cap R _ { 2 } }\tag{9.95}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 2 } ( t ) \longleftrightarrow X _ { 2 } ( s ) , \qquad \mathrm { R O C } = R _ { 2 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x _ { 1 } ( t ) \longleftrightarrow X _ { 1 } ( s ) , \qquad \mathrm { R O C } = R _ { 1 }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { x ^ { * } ( t ) \ \longleftrightarrow \ X ^ { * } ( s ^ { * } ) , \quad \mathtt { R O C } = R }\tag{9.93}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 437

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 2 } ( s ) = \frac { s + 2 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.97}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \mathtt { R O C } = R\tag{9.92}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X _ { 1 } ( s ) = { \frac { s + 1 } { s + 2 } } , \qquad \mathcal { R } e \{ s \} > - 2\tag{9.96}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.24 时域尺度变换在收敛域上的影响。(a) X(s)的收敛域；(b) $0 < a < 1$ (1/1al)X(s/a)的收敛域; $( \mathrm { \bf ~ c } ) - 1 < a < 0$ ,(1/1a|)X(s/a)的收敛域
Context: 9.5.5 共轭

[图像描述] part03_58f8890e0f3771e80a908a559381a6009e1b771dc3c71a75d975d9dfa85d1099.jpg

s平面收敛域图(a)，竖条阴影带标RTC，标a+r2、a-r1。

[图像描述] part03_a8d924127cdc1284058a1693c2c0dcbc32c4b1d7b85a466a438adc2def06cb00.jpg

s平面收敛域图(a)，竖条阴影带，标r1、r2。

图9.24 时域尺度变换在收敛域上的影响。(a) X(s)的收敛域；(b) $0 < a < 1$ (1/1al)X(s/a)的收敛域; $( \mathrm { \bf ~ c } ) - 1 < a < 0$ ,(1/1a|)X(s/a)的收敛域

9.5.5 共轭

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \mathtt { R O C } = R\tag{9.92}
$$

则

$$
\boxed { x ^ { * } ( t ) \ \longleftrightarrow \ X ^ { * } ( s ^ { * } ) , \quad \mathtt { R O C } = R }\tag{9.93}
$$

因此

$$
X ( s ) = X ^ { \ast } ( s ^ { \ast } ) \quad x ( t ) \nrightarrow k \nrightarrow k\tag{9.

93}
$$

因此

$$
X ( s ) = X ^ { \ast } ( s ^ { \ast } ) \quad x ( t ) \nrightarrow k \nrightarrow k\tag{9.94}
$$

因此，若 ${ \pmb x } ( t )$ 为实函数并且若X(s)有一个极点或零点在 $\pmb { s } = \pmb { s } _ { 0 }$ ，即如果 $\pmb { X } ( s )$ 在 ${ \pmb s } = { \pmb s } _ { 0 }$ 无界或为零，那么 $X ( s )$ 也一定有一个复数共轭的 $\pmb { s } = \pmb { s _ { 0 } } ^ { * }$ 的极点或零点。例如，例9.4中的实信号 ${ \pmb x } ( t )$ 的拉普拉斯变换X(s)就有共轭成对极点 $\mathscr { s } = 1 \pm 3 \mathrm { j }$ 和零点 $s = ( ~ - 5 \pm \mathrm { j } ~ \sqrt { 7 1 } ) / 2$ o

9.5.6 卷积性质

若

$$
x _ { 1 } ( t ) \longleftrightarrow X _ { 1 } ( s ) ,

5.6 卷积性质

若

$$
x _ { 1 } ( t ) \longleftrightarrow X _ { 1 } ( s ) , \qquad \mathrm { R O C } = R _ { 1 }
$$

且

$$
x _ { 2 } ( t ) \longleftrightarrow X _ { 2 } ( s ) , \qquad \mathrm { R O C } = R _ { 2 }
$$

那么

$$
\boxed { x _ { 1 } ( t ) * x _ { 2 } ( t ) \longleftrightarrow X _ { 1 } ( s ) X _ { 2 } ( s ) , \quad \mathrm { R O C } \not \in \not \equiv \not { R } _ { 1 } \wedge \cap R _ { 2 } }\tag{9.95}
$$

因此，和9.5.

95}
$$

因此，和9.5.1节的线性性质一样， $\pmb { X } _ { 1 } ( s ) \pmb { X } _ { 2 } ( s )$ 的收敛域包括 $X _ { \mathfrak { i } } \left( s \right)$ 和 $X _ { 2 } \left( s \right)$ 的收敛域的相交部分，如果在乘积中有零极点相消，那么 $\pmb { X } _ { 1 } ( s ) \pmb { X } _ { 2 } ( s )$ 的收敛域也可以比它们的相交部分大。例如，若

$$
X _ { 1 } ( s ) = { \frac { s + 1 } { s + 2 } } , \qquad \mathcal { R } e \{ s \} > - 2\tag{9.96}
$$

且

$$
X _ { 2 } ( s ) = \frac { s + 2 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.97}
$$

那么 $X _ { 1 } ( s ) X _ { 2 } ( s ) = 1$ ，它的收敛域就是整个s平面。

---

## 第 461 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = { \frac { 1 } { 2 \pi \mathbf { j } } } \int _ { \sigma - { \mathrm { j } } \infty } ^ { \sigma + { \mathrm { j } } \infty } X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } X ( s ) } { \mathrm { d } s } = \int _ { - \infty } ^ { + \infty } ( - t ) x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - a t } u ( t ) \ \longleftrightarrow \ \frac { \mathcal { L } } { s + a } , \quad \quad \mathcal { R } e \{ s \} > - a
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = \frac { 1 } { 2 \pi \mathrm { j } } \int _ { \sigma - \mathrm { j } \infty } ^ { \sigma + \mathrm { j } \infty } s X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s\tag{9.99}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = t \mathrm { e } ^ { - a t } u ( t )\tag{9.101}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } \ \longleftrightarrow \ s X ( s ) , \qquad \mathrm { R O C } \ \overleftrightarrow { \mathrm { d } } \ddagger { R } }\tag{9.98}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \qquad \operatorname { R O C } = R
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\boxed { - t x ( t ) \ \longleftrightarrow \ \frac { \mathrm { d } X ( s ) } { \mathrm { d } s } , \qquad \mathrm { R O C } = R }\tag{9.100}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
t \mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow - \frac { \mathrm { d } } { \mathrm { d } s } \left[ \frac 1 { s + a } \right] = \frac 1 { ( s + a ) ^ { 2 } } , \qquad \mathcal { R } e \{ s \} > - a\tag{9.102}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \qquad \operatorname { R O C } = R
$$

正如在第4章中所看到的，傅里叶变换中的卷积性质在线性时不变系统的分析中起着很重要的作用。在9.7节和9.8节中，也将利用拉普拉斯变换的卷积性质来分析线性时不变系统，更具体一些就是分析由线性常系数微分方程所表征的系统。

9.5.7 时域微分

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \qquad \operatorname { R O C } = R
$$

则

$$
\boxed { \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } \ \longleftrightarrow \ s X ( s ) , \qquad \mathrm { R O C } \ \overleftrightarrow { \mathrm { d } } \ddagger { R } }\tag{9.98}
$$

将式(9.

\qquad \mathrm { R O C } \ \overleftrightarrow { \mathrm { d } } \ddagger { R } }\tag{9.98}
$$

将式(9.56)的逆变换式两边对t微分，就可得到这个性质，即设

$$
x ( t ) = { \frac { 1 } { 2 \pi \mathbf { j } } } \int _ { \sigma - { \mathrm { j } } \infty } ^ { \sigma + { \mathrm { j } } \infty } X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s
$$

那么就有

$$
\frac { \mathrm { d } x ( t ) } { \mathrm { d } t } = \frac { 1 } { 2 \pi \mathrm { j } } \int _ { \sigma - \mathrm { j } \infty } ^ { \sigma + \mathrm { j } \infty } s X ( s ) \mathrm { e } ^ { s t } \mathrm { d } s\tag{9.99}
$$

可见， $\mathrm { d } \boldsymbol { x } ( t )$ /dt 就是 $s X ( s )$ 的逆变换。

99}
$$

可见， $\mathrm { d } \boldsymbol { x } ( t )$ /dt 就是 $s X ( s )$ 的逆变换。 $s X ( s )$ 的收敛域包括 $X ( s )$ 的收敛域，并且如果 $X ( s )$ 中有一个 $\mathbf { \nabla } \cdot \mathbf { s } = 0$ 的一阶极点被乘以s抵消了，还可以比 $\pmb { X } ( s )$ 的收敛域更大。例如，若 ${ \pmb x } ( t ) = { \pmb u } ( t )$ ，那么X$( s ) = 1 / s$ ，收敛域是 $\mathcal { R } e \left\{ s \right\} > 0$ ，而 ${ \pmb x } ( t )$ 的导数是一个单位冲激函数 $\delta ( t )$ ，它的拉普拉斯变换是1，而且收敛域是整个s平面。

9.5.8 s域微分

将式(9.

9.5.8 s域微分

将式(9.3)的拉普拉斯变换，即

$$
X ( s ) = \int _ { - \infty } ^ { + \infty } x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t
$$

两边对s微分，得到

$$
\frac { \mathrm { d } X ( s ) } { \mathrm { d } s } = \int _ { - \infty } ^ { + \infty } ( - t ) x ( t ) \mathrm { e } ^ { - s t } \mathrm { d } t
$$

因此，若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \qquad \operatorname { R O C } = R
$$

则

$$
\boxed { - t x ( t ) \ \longleftrightarrow \ \frac { \mathrm { d } X ( s ) } { \mathrm { d } s } , \qquad \mathrm { R O C } = R }\tag{9.100}
$$

下面两个例子用来说明这个性质的应用。

例9.14 求下面 ${ \boldsymbol { x } } ( t )$ 的拉普拉斯变换

$$
x ( t ) = t \mathrm { e } ^ { - a t } u ( t )\tag{9.

101}
$$

因为

$$
\mathrm { e } ^ { - a t } u ( t ) \ \longleftrightarrow \ \frac { \mathcal { L } } { s + a } , \quad \quad \mathcal { R } e \{ s \} > - a
$$

因此由式(9.100)可得

$$
t \mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow - \frac { \mathrm { d } } { \mathrm { d } s } \left[ \frac 1 { s + a } \right] = \frac 1 { ( s + a ) ^ { 2 } } , \qquad \mathcal { R } e \{ s \} > - a\tag{9.102}
$$

---

## 第 462 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau = u ( t ) * x ( t )\tag{9.107}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = [ 2 t \mathrm { e } ^ { - t } - \mathrm { e } ^ { - t } + 3 \mathrm { e } ^ { - 2 t } ] u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \boxed { \displaystyle \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \longleftrightarrow \displaystyle \frac { \mathcal { L } } { s } X ( s ) , \qquad \mathrm { R O C ~ f i g ~ f i g } \ R \cap \{ \mathcal { R } e \{ s \} > 0 \} } } \end{array}\tag{9.106}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) \longleftrightarrow \frac { c } { s } , \qquad \mathcal { R } e \{ s \} > 0\tag{9.108}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = \frac { 2 s ^ { 2 } + 5 s + 5 } { ( s + 1 ) ^ { 2 } ( s + 2 ) } , \qquad \mathcal { R } e \{ s \} > - 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { t ^ { 2 } } 2 \mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow \frac { 1 } { ( s + a ) ^ { 3 } } , \qquad \mathcal { R } e \{ s \} > - a\tag{9.103}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
u ( t ) * x ( t ) \ \longleftrightarrow \ { \frac { 1 } { s } } X ( s )\tag{9.109}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 2 } { ( s + 1 ) ^ { 2 } } } - { \frac { 1 } { ( s + 1 ) } } + { \frac { 3 } { s + 2 } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.105}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \frac { t ^ { n - 1 } } { ( n - 1 ) ! } } \mathrm { e } ^ { - a t } u ( t ) \ \longleftrightarrow \ { \frac { 1 } { ( s + a ) ^ { n } } } , \qquad { \mathcal { R } } e \{ s \} > - a\tag{9.104}
$$

事实上，反复利用式(9.100)，可得

$$
\frac { t ^ { 2 } } 2 \mathrm { e } ^ { - a t } u ( t ) \longleftrightarrow \frac { 1 } { ( s + a ) ^ { 3 } } , \qquad \mathcal { R } e \{ s \} > - a\tag{9.103}
$$

或更一般的形式为

$$
{ \frac { t ^ { n - 1 } } { ( n - 1 ) ! } } \mathrm { e } ^ { - a t } u ( t ) \ \longleftrightarrow \ { \frac { 1 } { ( s + a ) ^ { n } } } , \qquad { \mathcal { R } } e \{ s \} > - a\tag{9.104}
$$

下一个例子要说明，当将部分分式展开用于求一个具有重阶极点的有理函数的逆变换时，这个特殊的拉普拉斯变换对是特别有用的。

例9.15 考虑下面的拉普拉斯变换 $X ( s )$

$$
X ( s ) = \frac { 2 s ^ { 2 } + 5 s + 5 } { ( s + 1 ) ^ { 2 } ( s + 2 ) } ,

\qquad \mathcal { R } e \{ s \} > - 1
$$

将附录A 中介绍的部分分式展开法应用于 $X ( s )$ ，可写成

$$
X ( s ) = { \frac { 2 } { ( s + 1 ) ^ { 2 } } } - { \frac { 1 } { ( s + 1 ) } } + { \frac { 3 } { s + 2 } } , \qquad { \mathcal { R } } e \{ s \} > - 1\tag{9.105}
$$

因为收敛域在极点 $s = - 1$ 和 $s = - 2$ 的右边，所以每一项逆变换都是一个右边信号，再应用式(9.14)和式(9.104)，可得逆变换为

$$
x ( t ) = [ 2 t \mathrm { e } ^ { - t } - \mathrm { e } ^ { - t } + 3 \mathrm { e } ^ { - 2 t } ] u ( t )
$$

9.5.9 时域积分

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) ,

5.9 时域积分

若

$$
x ( t ) \ \longleftrightarrow \ X ( s ) , \quad \quad \mathtt { R O C } = R
$$

则

$$
\begin{array} { r } { \boxed { \displaystyle \int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau \longleftrightarrow \displaystyle \frac { \mathcal { L } } { s } X ( s ) , \qquad \mathrm { R O C ~ f i g ~ f i g } \ R \cap \{ \mathcal { R } e \{ s \} > 0 \} } } \end{array}\tag{9.106}
$$

这个性质是9.5.7节所述微分性质的逆性质，利用9.5.6节的卷积性质可以将它导出，即

$$
\int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } \tau = u ( t ) * x ( t )\tag{9.107}
$$

由例9.1，若 ${ \pmb a } = { \bf 0 }$ ，则有

$$
u ( t ) \longleftrightarrow \frac { c } { s } , \qquad \mathcal { R } e \{ s \} > 0\tag{9.

\qquad \mathcal { R } e \{ s \} > 0\tag{9.108}
$$

根据卷积性质有

$$
u ( t ) * x ( t ) \ \longleftrightarrow \ { \frac { 1 } { s } } X ( s )\tag{9.109}
$$

它的收敛域应包括 $\pmb { X } ( \pmb { s } )$ 的收敛域和式(9.108)中 $\boldsymbol { u } \left( t \right)$ 拉普拉斯变换收敛域的相交，这就是式(9.106)给出的收敛域结果。

9.5.10 初值定理与终值定理

若 $t < 0 ,

106)给出的收敛域结果。

9.5.10 初值定理与终值定理

若 $t < 0 , \ x ( t ) = 0$ ，并且在 $\pmb { t = 0 }$ 时， ${ \pmb x } ( t )$ 不包含冲激或高阶奇异函数，在这些特别限制下，就可以直接从拉普拉斯变换式中计算出初值 ${ \pmb x } ( { \bf 0 } ^ { + } )$ ，即当t从正值方向趋于0时 ${ \pmb x } ( t )$ 的值，以及终值，即 $\pmb { t }  \infty$ 时的x(t)值。

---

## 第 463 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( 0 ^ { + } ) = \operatorname* { l i m } _ { s \to \infty } s X ( s )\tag{9.110}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { s \to \infty } s X ( s ) = \operatorname* { l i m } _ { s \to \infty } { \frac { 2 s ^ { 3 } + 5 s ^ { 2 } + 1 2 s } { s ^ { 3 } + 4 s ^ { 2 } + 1 4 s + 2 0 } } = 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表 9.1 拉普拉斯变换性质
Context: 表9.1综合了本节中所得到的全部性质，在9.7节将拉普拉斯变换用于线性时不变系统的分析和表征时，会用到很多这些性质。正如已在几个例子中所说明的，拉普拉斯变换及其收敛域的各种性质，都能为一个信号及其变换提供大量的信息，而这些无论是在表征信号方面，还是校核一个计算的结果方面，都是有用的。在9.7节和9.8节及本章末的习题中，将给出应用这些性质的其他一些例子。 9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { t \to \infty } x ( t ) = \operatorname* { l i m } _ { s \to 0 } s X ( s )\tag{9.111}
$$

[图像描述] part03_c70c477fcae5a433301c89fc494b7c5f4dc5247a64f2a37c89a4768984c8297e.jpg

教材表格截图，编号8.3.x的序号、性质、序列与变换对照。

9.6 常用拉普拉斯变换对
Structured table: <table><tr><td>节次</td>
<td>性 质</td>
<td>信 号</td>
<td>拉普拉斯变换</td>
<td>收敏域</td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } ( t )$   ${ \pmb x } _ { 1 } \left( t \right)$ </td>
<td> $\pmb { X } ( s )$   $X _ { 1 } \left( s \right)$ </td>
<td>R  $R _ { 1 }$ </td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } _ { 2 } \left( t \right)$ </td>
<td> $X _ { 2 } \left( s \right)$ </td>
<td> $R _ { 2 }$ </td>
</tr>
<tr><td>9.5.

5.1</td>
<td>线性</td>
<td> $a x _ { 1 } ( t ) + b x _ { 2 } ( t )$ </td>
<td> $a \overline { { { X } } } _ { 1 } \overline { { { ( s ) } } } + b \overline { { { X } } } _ { 2 } \overline { { { ( s ) } } }$ </td>
<td>至少  $R _ { 1 } \cap R _ { 2 }$ </td>
</tr>
<tr><td>9.5.2</td>
<td>时移</td>
<td> ${ \pmb x } ( \pmb t - { t } _ { 0 } )$ </td>
<td> $\mathbf { e } ^ { - s t _ { 0 } } X ( s )$ </td>
<td>R</td>
</tr>
<tr><td>9.5.

5.3</td>
<td>s 域平移</td>
<td> $\mathbf { e } ^ { \bullet } \mathbf { 0 } ^ { t } \pmb { x } ( t )$ </td>
<td> $X ( s - s _ { 0 } )$ </td>
<td>R的平移，即若  $\left( s - s _ { 0 } \right)$  在R</td>
</tr>
<tr><td>9.5.4</td>
<td>时域尺度变换</td>
<td> ${ \pmb x } ( { \pmb a t } )$ </td>
<td> $\frac { 1 } { \mid a \mid } X \left( \frac { s } { a } \right)$ </td>
<td>中，则s就位于收敛域中  $\pmb { R } / a$  ，即若  $\pmb { s } / a$  在R中，则s</td>
</tr>
<tr><td>9.5.

5.5</td>
<td>共轭</td>
<td> ${ \pmb x } ^ { * } \left( t \right)$ </td>
<td> $X ^ { \bullet } \left( s ^ { \bullet } \right)$ </td>
<td>就位于收敛域中 R</td>
</tr>
<tr><td>9.5.6</td>
<td>卷积</td>
<td> ${ \pmb x } _ { 1 } \left( t \right) * { \pmb x } _ { 2 } \left( t \right)$ </td>
<td> $\pmb { X } _ { 1 } \left( s \right) \pmb { X } _ { 2 } \left( s \right)$ </td>
<td>至少  ${ \pmb R } _ { 1 } \cap { \pmb R } _ { 2 }$ </td>
</tr>
<tr><td>9.5.

5.7</td>
<td>时域微分</td>
<td> $\frac { \mathrm { d } } { \mathrm { d } t } { \boldsymbol { x } } ( t )$ </td>
<td> $s X ( s )$ </td>
<td>至少 R</td>
</tr>
<tr><td>9.5.8</td>
<td>s 域微分</td>
<td> $- t x ( t )$ </td>
<td> $\frac { \mathrm { d } } { \mathrm { d } s } \pmb { X } ( s )$ </td>
<td>R</td>
</tr>
<tr><td>9.5.

5.9</td>
<td>时域积分</td>
<td> $\int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } ( \tau )$ </td>
<td> $\frac { 1 } { s } \pmb { X } ( s )$ </td>
<td>至少  $R \cap \left\{ \mathcal { R } e ^ { \{ \mathbf { \Upsilon } _ { s } \} } > 0 \right\}$ </td>
</tr>
<tr><td>9.5.10</td>
<td colspan="4">初值定理和终值定理 若  $\scriptstyle t < 0 , x ( t ) = 0$  且在t=0不包括任何冲激或高阶奇异函数，则 x(0⁺) = limsX(s) s→∞</td>
</tr>
</table>

初值定理(initial-value theorem)

$$
x ( 0 ^ { + } ) = \operatorname* { l i m } _ { s \to \infty } s X ( s )\tag{9.110}
$$

终值定理(final-value theorem)

$$
\operatorname* { l i m } _ { t \to \infty } x ( t ) = \operatorname* { l i m } _ { s \to 0 } s X ( s )\tag{9.111}
$$

这些结果的导出留在习题9.53中考虑。

例9.16 初值定理与终值定理在验证一个信号的拉普拉斯变换计算结果的正确性方面很有用。例如，考虑例9.4中的信号 ${ \pmb x } ( t )$ ，由式(9.24)可见 ${ \pmb x } ( 0 ^ { + } ) = 2$ ，同时利用式(9.

24)可见 ${ \pmb x } ( 0 ^ { + } ) = 2$ ，同时利用式(9.29)可求出

$$
\operatorname* { l i m } _ { s \to \infty } s X ( s ) = \operatorname* { l i m } _ { s \to \infty } { \frac { 2 s ^ { 3 } + 5 s ^ { 2 } + 1 2 s } { s ^ { 3 } + 4 s ^ { 2 } + 1 4 s + 2 0 } } = 2
$$

这与式(9.110)的初值定理是一致的。

9.5.11 性质列表

表9.1综合了本节中所得到的全部性质，在9.7节将拉普拉斯变换用于线性时不变系统的分析和表征时，会用到很多这些性质。正如已在几个例子中所说明的，拉普拉斯变换及其收敛域的各种性质，都能为一个信号及其变换提供大量的信息，而这些无论是在表征信号方面，还是校核一个计算的结果方面，都是有用的。在9.7节和9.

在9.7节和9.8节及本章末的习题中，将给出应用这些性质的其他一些例子。

<table><tr><td>节次</td>
<td>性 质</td>
<td>信 号</td>
<td>拉普拉斯变换</td>
<td>收敏域</td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } ( t )$   ${ \pmb x } _ { 1 } \left( t \right)$ </td>
<td> $\pmb { X } ( s )$   $X _ { 1 } \left( s \right)$ </td>
<td>R  $R _ { 1 }$ </td>
</tr>
<tr><td></td>
<td></td>
<td> ${ \pmb x } _ { 2 } \left( t \right)$ </td>
<td> $X _ { 2 } \left( s \right)$ </td>
<td> $R _ { 2 }$ </td>
</tr>
<tr><td>9.5.

5.1</td>
<td>线性</td>
<td> $a x _ { 1 } ( t ) + b x _ { 2 } ( t )$ </td>
<td> $a \overline { { { X } } } _ { 1 } \overline { { { ( s ) } } } + b \overline { { { X } } } _ { 2 } \overline { { { ( s ) } } }$ </td>
<td>至少  $R _ { 1 } \cap R _ { 2 }$ </td>
</tr>
<tr><td>9.5.2</td>
<td>时移</td>
<td> ${ \pmb x } ( \pmb t - { t } _ { 0 } )$ </td>
<td> $\mathbf { e } ^ { - s t _ { 0 } } X ( s )$ </td>
<td>R</td>
</tr>
<tr><td>9.5.3</td>
<td>s 域平移</td>
<td> $\mathbf { e } ^ { \bullet } \mathbf { 0 } ^ { t } \pmb { x } ( t )$ </td>
<td> $X ( s - s _ { 0 } )$ </td>
<td>R的平移，即若  $\left( s - s _ { 0 } \right)$  在R</td>
</tr>
<tr><td>9.5.

5.4</td>
<td>时域尺度变换</td>
<td> ${ \pmb x } ( { \pmb a t } )$ </td>
<td> $\frac { 1 } { \mid a \mid } X \left( \frac { s } { a } \right)$ </td>
<td>中，则s就位于收敛域中  $\pmb { R } / a$  ，即若  $\pmb { s } / a$  在R中，则s</td>
</tr>
<tr><td>9.5.5</td>
<td>共轭</td>
<td> ${ \pmb x } ^ { * } \left( t \right)$ </td>
<td> $X ^ { \bullet } \left( s ^ { \bullet } \right)$ </td>
<td>就位于收敛域中 R</td>
</tr>
<tr><td>9.5.

5.6</td>
<td>卷积</td>
<td> ${ \pmb x } _ { 1 } \left( t \right) * { \pmb x } _ { 2 } \left( t \right)$ </td>
<td> $\pmb { X } _ { 1 } \left( s \right) \pmb { X } _ { 2 } \left( s \right)$ </td>
<td>至少  ${ \pmb R } _ { 1 } \cap { \pmb R } _ { 2 }$ </td>
</tr>
<tr><td>9.5.7</td>
<td>时域微分</td>
<td> $\frac { \mathrm { d } } { \mathrm { d } t } { \boldsymbol { x } } ( t )$ </td>
<td> $s X ( s )$ </td>
<td>至少 R</td>
</tr>
<tr><td>9.5.8</td>
<td>s 域微分</td>
<td> $- t x ( t )$ </td>
<td> $\frac { \mathrm { d } } { \mathrm { d } s } \pmb { X } ( s )$ </td>
<td>R</td>
</tr>
<tr><td>9.5.

5.9</td>
<td>时域积分</td>
<td> $\int _ { - \infty } ^ { t } x ( \tau ) \mathrm { d } ( \tau )$ </td>
<td> $\frac { 1 } { s } \pmb { X } ( s )$ </td>
<td>至少  $R \cap \left\{ \mathcal { R } e ^ { \{ \mathbf { \Upsilon } _ { s } \} } > 0 \right\}$ </td>
</tr>
<tr><td>9.5.10</td>
<td colspan="4">初值定理和终值定理 若  $\scriptstyle t < 0 , x ( t ) = 0$  且在t=0不包括任何冲激或高阶奇异函数，则 x(0⁺) = limsX(s) s→∞</td>
</tr>
</table>
表 9.1 拉普拉斯变换性质

9.6 常用拉普拉斯变换对

正如9.

1 拉普拉斯变换性质

9.6 常用拉普拉斯变换对

正如9.3节所指出的，把X(s)分解成较简单的一些项的线性组合，拉普拉斯逆变换往往很容易求得，因为这些简单项的拉普拉斯变换可以直接写出来，或者极易求得。表9.2列出了若干常用的拉普拉斯变换对。第1对直接由式(9.3)得到。第2对和第6对可由例9.1分别以 $\pmb { a } = \mathbf { 0 }$ 和${ \pmb a } = { \pmb \alpha }$ 代入求出。利用微分性质，由例9.14可得变换对 $4 \textdegree$ 在变换对4的基础上，利用9.5.3节的性质可得变换对 $\mathbf { 8 } _ { \circ }$ 变换对3,5,7和9分别在变换对2，4，6和8的基础上，再结合9.5.

5,7和9分别在变换对2，4，6和8的基础上，再结合9.5.4节的时域尺度变换性质，以 $a = - 1$ 代入而得出。类似地，变换对10到16都可以利用表9.1的有关性质，在前面那些变换对的基础上导得(见习题9.55)。

---

## 第 464 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 表9.2 基本函数的拉普拉斯变换
Context: 9.7 用拉普拉斯变换分析与表征线性时不变系统
Structured table: <table><tr><td>变换对</td>
<td>信 号</td>
<td>变 换</td>
<td>收敛域</td>
</tr>
<tr><td>1</td>
<td> $\delta ( t )$ </td>
<td>1</td>
<td>全部s</td>
</tr>
<tr><td>2</td>
<td> $\boldsymbol { u } ( t )$ </td>
<td> $\frac { 1 } { s }$ </td>
<td> $\mathcal { R } e \{ s \} > 0$ </td>
</tr>
<tr><td>3</td>
<td> $- { \pmb u } ( { \bf \mu }

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( s ) = H ( s ) X ( s )\tag{9.112}
$$

[图像描述] part03_3384b850518aae0931b95cd7aeeaacaa371eaf6b6be71ea17d0607fdad2a4b96.jpg

教材表格截图，多行序列编号与公式对照。

$\mathcal { R } e \{ s \} > 0$ </td>
</tr>
<tr><td>3</td>
<td> $- { \pmb u } ( { \bf \mu } - { \pmb t } )$ </td>
<td> $\frac { 1 } { s }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < 0$ </td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td>4</td>
<td> ${ \frac { t ^ { n - 1 } } { ( n - 1 ) ! } } u ( t )$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>5</td>
<td> $- \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! } u ( \mathbf { \Sigma } -

u ( \mathbf { \Sigma } - t )$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < 0$ </td>
</tr>
<tr><td>6</td>
<td> ${ \mathfrak { e } } ^ { - a \mathfrak { k } } u ( t )$ </td>
<td> $\frac { 1 } { s + a }$ </td>
<td> ${ \mathcal { R } } e \ \{ s \} > - a$ </td>
</tr>
<tr><td>7</td>
<td> $- \ e ^ { - a t } u ( \mathbf { \Sigma } - t )$ </td>
<td> $\frac { 1 } { s + a }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < - a$ </td>
</tr>
<tr><td>8</td>
<td> ${ \frac { t ^ { n - 1 } } { \left( n - 1

\left\{ s \right\} < - a$ </td>
</tr>
<tr><td>8</td>
<td> ${ \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! } } \mathbf { e } ^ { - a t } u ( t )$ </td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td> $\frac { 1 } { ( s + a ) ^ { n } }$ </td>
<td> ${ \mathcal { R } } e \ | \ s \ \rangle \ - { \pmb a }$ </td>
</tr>
<tr><td>9</td>
<td> $- { \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! } } \mathrm { e } ^ { - a t } u \left( \mathbf { \Sigma } - t \right)$ </td>
<td> $\frac { 1 } { ( s + a ) ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{

{ \Sigma } - t \right)$ </td>
<td> $\frac { 1 } { ( s + a ) ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < - a$ </td>
</tr>
<tr><td>10</td>
<td> $\delta ( t - T )$ </td>
<td> $\ e ^ { - s T }$ </td>
<td>全部s</td>
</tr>
<tr><td>11</td>
<td> $\left[ \cos \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { s } { s ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>12</td>
<td> $\left[ \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { \omega _ { 0 } } { s ^ { 2 } + \omega _

$\left[ \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { \omega _ { 0 } } { s ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>13</td>
<td> $\left[ \mathbf { e } ^ { - \omega } \mathbf { c o s } \omega _ { 0 } t \right] { u } ( t )$ </td>
<td> $\frac { s + a } { ( s + a ) ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> ${ \mathcal { R } e } \left\{ s \right\} > - a$ </td>
</tr>
<tr><td>14</td>
<td> $\left[ \mathrm { e } ^ { - a t } \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td>

$\left[ \mathrm { e } ^ { - a t } \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { \omega _ { 0 } } { \left( s + a \right) ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> ${ \mathcal { R } e } \left\{ s \right\} > - a$ </td>
</tr>
<tr><td>15</td>
<td> $u _ { n } \left( t \right) = \frac { \mathrm { d } ^ { n } \delta ( t ) } { \mathrm { d } t ^ { n } }$ </td>
<td> $s ^ { n }$ </td>
<td>全部s</td>
</tr>
<tr><td>16</td>
<td> $u _ { - n } ( t ) = \underbrace { \mu ( t ) * \dots * u ( t ) } _ { n \not \delta }$ </td>
<td> $\frac { 1 } { s ^ { n } }$

( t ) = \underbrace { \mu ( t ) * \dots * u ( t ) } _ { n \not \delta }$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
</table>

<table><tr><td>变换对</td>
<td>信 号</td>
<td>变 换</td>
<td>收敛域</td>
</tr>
<tr><td>1</td>
<td> $\delta ( t )$ </td>
<td>1</td>
<td>全部s</td>
</tr>
<tr><td>2</td>
<td> $\boldsymbol { u } ( t )$ </td>
<td> $\frac { 1 } { s }$ </td>
<td> $\mathcal { R } e \{ s \} > 0$ </td>
</tr>
<tr><td>3</td>
<td> $- { \pmb u } ( { \bf \mu } - { \pmb t } )$ </td>
<td> $\frac { 1 } { s }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < 0$ </td>
</tr>
<tr><td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr><td>4</td>
<td> ${ \frac { t ^ { n - 1 } } { ( n - 1 ) ! }

} u ( t )$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>5</td>
<td> $- \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! }

u ( \mathbf { \Sigma } - t )$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < 0$ </td>
</tr>
<tr><td>6</td>
<td> ${ \mathfrak { e } } ^ { - a \mathfrak { k } } u ( t )$ </td>
<td> $\frac { 1 } { s + a }$ </td>
<td> ${ \mathcal { R } } e \ \{ s \} > - a$ </td>
</tr>
<tr><td>7</td>
<td> $- \ e ^ { - a t } u ( \mathbf { \Sigma } - t )$ </td>
<td> $\frac { 1 } { s + a }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < - a$ </td>
</tr>
<tr><td>8</td>
<td> ${ \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! }

} \mathbf { e } ^ { - a t } u ( t )$ </td>
<td></td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td> $\frac { 1 } { ( s + a ) ^ { n } }$ </td>
<td> ${ \mathcal { R } } e \ | \ s \ \rangle \ - { \pmb a }$ </td>
</tr>
<tr><td>9</td>
<td> $- { \frac { t ^ { n - 1 } } { \left( n - 1 \right) ! } } \mathrm { e } ^ { - a t } u \left( \mathbf { \Sigma } - t \right)$ </td>
<td> $\frac { 1 } { ( s + a ) ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} < - a$ </td>
</tr>
<tr><td>10</td>
<td> $\delta ( t - T )$ </td>
<td> $\ e ^ { - s T }$ </td>
<td>全部s</td>
</tr>
<tr><td>11</td>
<td> $\left[ \cos \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { s } { s ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> $\mathcal { R } e

u ( t )$ </td>
<td> $\frac { s } { s ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>12</td>
<td> $\left[ \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { \omega _ { 0 } } { s ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
<tr><td>13</td>
<td> $\left[ \mathbf { e } ^ { - \omega } \mathbf { c o s } \omega _ { 0 } t \right] { u } ( t )$ </td>
<td> $\frac { s + a } { ( s + a ) ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> ${ \mathcal { R } e } \left\{ s \right\} > - a$ </td>
</tr>
<tr><td>14</td>
<td> $\left[ \mathrm { e } ^ { - a t } \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac {

$\left[ \mathrm { e } ^ { - a t } \sin \omega _ { 0 } t \right] u ( t )$ </td>
<td> $\frac { \omega _ { 0 } } { \left( s + a \right) ^ { 2 } + \omega _ { 0 } ^ { 2 } }$ </td>
<td> ${ \mathcal { R } e } \left\{ s \right\} > - a$ </td>
</tr>
<tr><td>15</td>
<td> $u _ { n } \left( t \right) = \frac { \mathrm { d } ^ { n } \delta ( t ) } { \mathrm { d } t ^ { n } }$ </td>
<td> $s ^ { n }$ </td>
<td>全部s</td>
</tr>
<tr><td>16</td>
<td> $u _ { - n } ( t ) = \underbrace { \mu ( t ) * \dots * u ( t ) } _ { n \not \delta }$ </td>
<td> $\frac { 1 } { s ^ { n } }$ </td>
<td> $\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
</table>
表9.2 基本函数的拉普拉斯变换

9.

$\mathcal { R } e \left\{ s \right\} > 0$ </td>
</tr>
</table>
表9.2 基本函数的拉普拉斯变换

9.7 用拉普拉斯变换分析与表征线性时不变系统

拉普拉斯变换的重要应用之一是对线性时不变系统的分析与表征。对于线性时不变系统，拉普拉斯变换的作用直接来自于卷积性质(见9.5.6节)。根据这一性质就可以得到，一个线性时不变系统输入和输出的拉普拉斯变换是通过乘以系统单位冲激响应的拉普拉斯变换联系起来的，即

$$
Y ( s ) = H ( s ) X ( s )\tag{9.112}
$$

其中， $X ( s ) , Y ( s )$ 和 $H ( s )$ 分别是系统输入、输出和单位冲激响应的拉普拉斯变换。式(9.112)是与傅里叶变换场合的式(4.56)相对应的。

式(9.112)是与傅里叶变换场合的式(4.56)相对应的。事实上，当 ${ \pmb s } = \mathrm { j } { \pmb \omega }$ 时，式(9.112)拉普拉斯变换中的每一项都变成相应的傅里叶变换，这样式(9.112)就完全相当于式(4.56)。另外，根据3.2节关于线性时不变系统对复指数信号响应的讨论，若一个线性时不变系统的输入是 ${ \pmb x } ( t ) = { \pmb e } ^ { s t }$ ，那么其输出就一定是 $H ( s ) e ^ { s t }$ ;也就是说， $\mathbf { e } ^ { s t }$ 是系统的一个特征函数，而其特征值就等于单位冲激响应的拉普拉斯变换。

---

## 第 465 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathsf { e } ^ { - | t | }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { \mathcal { L } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.116}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.114}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\pmb { h } ( t ) = \textnormal { \texttt { e } } ^ { - t } \pmb { u } ( t )\tag{9.113}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \frac { - 2 } { s ^ { 2 } - 1 } , \qquad - 1 < { \mathcal { R } } e \{ s \} < + 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \frac { { \mathrm e } ^ { s } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.115}
$$

当 ${ \pmb s } = \mathrm { j } { \pmb \omega }$ 时， $H ( s )$ 就是这个线性时不变系统的频率响应。在拉普拉斯变换的范畴内，一般称$H ( s )$ 为系统函数或转移函数(transferfunction)。线性时不变系统的很多性质都与系统函数(sys-tem function)在s平面的特性密切有关。下面将通过几个重要的系统性质和几类重要系统来说明这一点。

9.7.1 因果性

对于一个因果线性时不变系统，其单位冲激响应在 $t < 0$ 时为零，因此是一个右边信号，这样根据9.2节的讨论，可见有

应该强调的是，相反的结论未必是成立的。如例9.19所说明的，位于最右边极点的右边的收敛域并不保证系统是因果的，它只保证单位冲激响应是右边的。然而，如果H(s)是有理的，那么如例9.17和例9.

然而，如果H(s)是有理的，那么如例9.17和例9.18所表明的，只须看它的收敛域是否是右半平面的，就能确定该系统是否是因果的，从而有

对于一个具有有理系统函数的系统来说，系统的因果性就等效于收敛域位于最右边极点的右边的右半平面。

例9.17 有一个系统，其单位冲激响应为

$$
\pmb { h } ( t ) = \textnormal { \texttt { e } } ^ { - t } \pmb { u } ( t )\tag{9.113}
$$

因为 $t < 0 , h ( t ) = 0$ ，所以该系统是因果的。同时它的系统函数由例9.1可得

$$
H ( s ) = \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.

1可得

$$
H ( s ) = \frac { 1 } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.114}
$$

在这种情况下，系统函数是有理的，并且收敛域在最右边极点的右边，这就与具有有理系统函数的系数的因果性等效于收敛域位于最右边极点的右边的结论相一致。

例9.18 有一个系统，其单位冲激响应为

$$
h ( t ) = \mathsf { e } ^ { - | t | }
$$

因为 $t < 0 , h ( t ) \neq 0$ ，所以该系统是非因果的。同时它的系统函数由例9.7有

$$
H ( s ) = \frac { - 2 } { s ^ { 2 } - 1 } , \qquad - 1 < { \mathcal { R } } e \{ s \} < + 1
$$

因此，H(s)是有理的，但收敛域不在最右边极点的右边，这与系统的非因果性是一致的。

例9.

例9.19 考虑如下系统函数：

$$
H ( s ) = \frac { { \mathrm e } ^ { s } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.115}
$$

对于该系统，其收敛域位于最右边极点的右边，因此单位冲激响应必须是右边的。为了确定它的单位冲激响应，首先利用例9.1的结果

$$
\mathrm { e } ^ { - t } u ( t ) \longleftrightarrow \frac { \mathcal { L } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.116}
$$

接下来，根据9.5.2 节的时移性质[见式(9.87)]，在式(9.115)中的因子 ${ \pmb e } ^ { \pmb { \mathscr { s } } }$ 可以认为是

---

## 第 466 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \biggl ( \frac { 2 } { 3 } \mathrm { e } ^ { - t } + \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } \biggr ) u ( t )\tag{9.120}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { s - 1 } { ( s + 1 ) ( s - 2 ) } }\tag{9.119}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = { \mathrm { e } } ^ { - ( t + 1 ) } u ( t + 1 )\tag{9.118}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = - \left( \frac { 2 } { 3 } \mathrm { e } ^ { - t } + \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } \right) u ( - t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
{ \mathrm { e } } ^ { - ( t + 1 ) } u ( t + 1 ) \longleftrightarrow \frac { \mathsf { c } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.117}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \frac { 2 } { 3 } \mathrm { e } ^ { - t } u ( t ) - \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } u ( - t )
$$

式(9.116)中时间函数的移位，那么

$$
{ \mathrm { e } } ^ { - ( t + 1 ) } u ( t + 1 ) \longleftrightarrow \frac { \mathsf { c } } { s + 1 } , \qquad \mathcal { R } e \{ s \} > - 1\tag{9.117}
$$

所以系统的单位冲激响应是

$$
h ( t ) = { \mathrm { e } } ^ { - ( t + 1 ) } u ( t + 1 )\tag{9.118}
$$

它在 $- 1 < t < 0$ 不等于零，所以系统不是因果的。这个例子可以作为一个提示：因果性确实意味着收敛域位于最右边极点的右边，但是相反的结论一般是不成立的，除非系统函数是有理的。

可以用完全类似的方式来处理有关反因果性的概念。如果系统的单位冲激响应在 $\smash { t > 0 }$ $\mathbf { \boldsymbol { h } } ( t ) = 0$ ，就说该系统是反因果(anticausal)的。

因为在这种情况下， $h ( t )$ 是左边信号，由9.2节知道，系统函数 $H ( s )$ 的收敛域就必须是某个左半平面。同样，一般来说其相反的结论是不成立的；也就是说，如果 $H ( s )$ 的收敛域是某个左半平面，那么我们所知道的只是 $h ( t )$ 是左边的。然而，如果 $H ( s )$ 是有理的，那么收敛域位于最左边极点的左边就等效于系统是反因果的。

9.7.2 稳定性

H(s)的收敛域也可以与系统的稳定性联系起来。正如2.3.7节曾提到的，一个线性时不变系统的稳定性等效于它的单位冲激响应是绝对可积的，这时单位冲激响应的傅里叶变换收敛(见4.4节)。

4节)。因为一个信号的傅里叶变换就等于拉普拉斯变换沿 $\mathrm { j } \omega$ 轴求值，所以就有

当且仅当系统函数 $H ( s )$ 的收敛域包括jω轴，即 $\mathcal { R } e \{ s \} = 0$ 时，一个线性时不变系统就是稳定的。

例9.20 考虑一个线性时不变系统，其系统函数为

$$
H ( s ) = { \frac { s - 1 } { ( s + 1 ) ( s - 2 ) } }\tag{9.119}
$$

因为没有给出收敛域，那么根据9.2节的讨论知道，存在几种不同的收敛域，就会有几种不同的单位冲激响应与式(9.119)给出的 $H ( s )$ 代数表示式相联系。然而，如果有关于系统的因果性或稳定性方面的信息，那么适当的收敛域还是能被确定的。例如，若系统已知是因果的，那么收敛域一定为图9.

例如，若系统已知是因果的，那么收敛域一定为图9.25(a)所示，这时的单位冲激响应就是

$$
h ( t ) = \biggl ( \frac { 2 } { 3 } \mathrm { e } ^ { - t } + \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } \biggr ) u ( t )\tag{9.120}
$$

注意，这种收敛域的选择并未包括 $\mathrm { j } \omega$ 轴，因此对应的系统是不稳定的。只要看看 $h ( t )$ 不是绝对可积的就能得出这个结果。另一方面，若系统已知是稳定的，那么收敛域就如图9.25(b)所示，相应的单位冲激响应是

$$
h ( t ) = \frac { 2 } { 3 } \mathrm { e } ^ { - t } u ( t ) - \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } u ( - t )
$$

这是绝对可积的。最后，收敛域为图9.

最后，收敛域为图9.25(c)所示，这时的单位冲激响应为

$$
h ( t ) = - \left( \frac { 2 } { 3 } \mathrm { e } ^ { - t } + \frac { 1 } { 3 } \mathrm { e } ^ { 2 t } \right) u ( - t )
$$

系统是反因果的，而且是不稳定的。

---

## 第 467 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
c _ { 1 } = - \zeta \omega _ { n } + \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 }\tag{9.123}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { \omega _ { n } ^ { 2 } } { s ^ { 2 } + 2 \zeta \omega _ { n } s + \omega _ { n } ^ { 2 } } } = { \frac { \omega _ { n } ^ { 2 } } { ( s - c _ { 1 } ) ( s - c _ { 2 } ) } }\tag{9.122}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \frac { 1 } { s - 2 } , \qquad \mathcal { R } e \{ s \} > 2
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { \pmb { h } ( t ) = \mathrm { e } ^ { 2 t } \pmb { u } ( t ) } \end{array}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.25 例9.20所示系统函数(极点为s = -1和s =2，零点在s =1)的几种可能收敛域。(a)因果不稳定系统；(b)非因果稳定系统；(c)反因果不稳定系统
Context: 对于一种特别而重要的系统，稳定性可以很简单地用极点的位置来表征。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 9.115)的系统函数不是有理的，而它的单位冲激响应式(9.118)是绝对可积的，这就表明系统是稳定的。然而，对于具有有理系统函数的系统，其稳定性很容易用系统的极点来说明。例如，对于图9.25的零-极点图，稳定性就对应于收敛域的选择要在两个极点之间，以使 $\mathrm { j } \omega$ 轴位于收敛域内。 图9.25 例9.20所示系统函数(极点为s = -1和s =2，零点在s =1)的几种可能收敛域。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: 当然，一个系统是稳定(或不稳定)的，而有一个非有理的系统函数，这完全是可能的。例如，式(9.115)的系统函数不是有理的，而它的单位冲激响应式(9.118)是绝对可积的，这就表明系统是稳定的。然而，对于具有有理系统函数的系统，其稳定性很容易用系统的极点来说明。例如，对于图9.25的零-极点图，稳定性就对应于收敛域的选择要在两个极点之间，以使 $\mathrm { j } \omega$ 轴位于收敛域内。

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t )\tag{9.121}
$$

[图像描述] part03_d22ffdd8588cd27ce577240f4c3a9e999a49c0a8d697a14b0f9066587c92d69b.jpg

s平面收敛域图，竖条阴影带，实轴标2处极点。

[图像描述] part03_d73ca24c2e7c0e8f9ac145c1810a87894b9a20c1f7e4c1e6b436c986dbfa97bb.jpg

s平面收敛域图(a)，竖条阴影带，-1、2处极点。

具体而言，考虑一个因果线性时不变系统，具有有理系统函数 $H ( s )$ ，因为系统是因果的，收敛域就在最右边极点的右边，因此这个系统若是稳定的，即收敛域包括 $\mathrm { j } \omega$ 轴， $H ( s )$ 的最右边的极点就必须位于 $\mathrm { j } \omega$ 轴的左边，即

图9.25 例9.20所示系统函数(极点为s = -1和s =2，零点在s =1)的几种可能收敛域。(a)因果不稳定系统；(b)非因果稳定系统；(c)反因果不稳定系统 对于一种特别而重要的系统，稳定性可以很简单地用极点的位置来表征。具体而言，考虑一个因果线性时不变系统，具有有理系统函数 $H ( s )$ ，因为

当然，一个系统是稳定(或不稳定)的，而有一个非有理的系统函数，这完全是可能的。例如，式(9.115)的系统函数不是有理的，而它的单位冲激响应式(9.118)是绝对可积的，这就表明系统是稳定的。然而，对于具有有理系统函数的系统，其稳定性很容易用系统的极点来说明。例如，对于图9.25的零-极点图，稳定性就对应于收敛域的选择要在两个极点之间，以使 $\mathrm { j } \omega$ 轴位于收敛域内。





图9.25 例9.20所示系统函数(极点为s = -1和s =2，零点在s =1)的几种可能收敛域。(a)因果不稳定系统；(b)非因果稳定系统；(c)反因果不稳定系统

对于一种特别而重要的系统，稳定性可以很简单地用极点的位置来表征。

具体而言，考虑一个因果线性时不变系统，具有有理系统函数 $H ( s )$ ，因为系统是因果的，收敛域就在最右边极点的右边，因此这个系统若是稳定的，即收敛域包括 $\mathrm { j } \omega$ 轴， $H ( s )$ 的最右边的极点就必须位于 $\mathrm { j } \omega$ 轴的左边，即

当且仅当 $H ( s )$ 的全部极点都位于s平面的左半平面时，也即全部极点都有负实部时，一个具有有理系统函数 $H ( s )$ 的因果系统才是稳定的。

例9.21 再次考虑例9.17的因果系统，式(9.113)的单位冲激响应是绝对可积的，因此该系统是稳定的。与此相一致的是，由式(9.114)给出的 $H ( s )$ ，其极点在 $s = - 1$ ，它在s平面的左半平面。

114)给出的 $H ( s )$ ，其极点在 $s = - 1$ ，它在s平面的左半平面。与此相反，单位冲激响应为

$$
\begin{array} { r } { \pmb { h } ( t ) = \mathrm { e } ^ { 2 t } \pmb { u } ( t ) } \end{array}
$$

的因果系统是不稳定的，因为h(t)不是绝对可积的。同时，在这种情况下

$$
H ( s ) = \frac { 1 } { s - 2 } , \qquad \mathcal { R } e \{ s \} > 2
$$

系统有一个极点在 $\scriptstyle { \mathfrak { s } } = 2$ ，它位于s平面的右半平面。

例9.22 考虑曾在9.4.2 节和6.5.2 节讨论过的因果二阶系统，单位冲激响应和系统函数分别是

$$
h ( t ) = M [ \mathrm { e } ^ { c _ { 1 } t } - \mathrm { e } ^ { c _ { 2 } t } ] u ( t )\tag{9.

121}
$$

和

$$
H ( s ) = { \frac { \omega _ { n } ^ { 2 } } { s ^ { 2 } + 2 \zeta \omega _ { n } s + \omega _ { n } ^ { 2 } } } = { \frac { \omega _ { n } ^ { 2 } } { ( s - c _ { 1 } ) ( s - c _ { 2 } ) } }\tag{9.122}
$$

其中，

$$
c _ { 1 } = - \zeta \omega _ { n } + \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 }\tag{9.123}
$$

---

## 第 468 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 3 y ( t ) = x ( t )\tag{9.126}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
s Y ( s ) + 3 Y ( s ) = X ( s )\tag{9.127}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: 图9.26 $\zeta < 0$ 时，一个因果二阶系统的极点位置和收敛域
Context: 在图9.19中，已经标出了 $\zeta > 0$ 时的极点位置。在图9.26中标出的是 $\zeta < 0$ 时的极点位置。从后面这个图及式(9.124)和式(9.125)都很容易看出，对于 $\zeta < 0$ ，两个极点都有正的实部，结果对于 $\zeta < 0$ ，这个因果的二阶系统不可能是稳定的。这个结果在式(9.

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { 1 } { s + 3 } }\tag{9.128}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { Y ( s ) } { X ( s ) } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{9.131}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\begin{array} { r } { c _ { 2 } = - \xi \omega _ { n } - \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \end{array}\tag{9.124}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
M = \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } }\tag{9.125}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = \mathsf { e } ^ { - 3 t } u ( t )\tag{9.129}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
h ( t ) = - \mathrm { e } ^ { - 3 t } u ( - t )\tag{9.130}
$$

这个结果在式(9.121)中也是显然的，因为 $\mathcal { R } e \{ \begin{array} { l } { c _ { 1 } \{ \begin{array} { l } { > 0 } \end{array}  } \end{array}$ 和 $\mathcal { R } e \left\{ c _ { 2 } \right\} > 0$ 每一项都随t的增加而呈指数增长，因此h(t)不可能是绝对可积的。 9.7.3 由线性常系数微分方程表征的线性时不变系统

$$
\begin{array} { r } { c _ { 2 } = - \xi \omega _ { n } - \omega _ { n } \sqrt { \zeta ^ { 2 } - 1 } } \end{array}\tag{9.124}
$$

$$
M = \frac { \omega _ { n } } { 2 \sqrt { \zeta ^ { 2 } - 1 } }\tag{9.125}
$$

在图9.19中，已经标出了 $\zeta > 0$ 时的极点位置。在图9.26中标出的是 $\zeta < 0$ 时的极点位置。从后面这个图及式(9.124)和式(9.125)都很容易看出，对于 $\zeta < 0$ ，两个极点都有正的实部，结果对于 $\zeta < 0$ ，这个因果的二阶系统不可能是稳定的。这个结果在式(9.

这个结果在式(9.121)中也是显然的，因为 $\mathcal { R } e \{ \begin{array} { l } { c _ { 1 } \{ \begin{array} { l } { > 0 } \end{array}  } \end{array}$ 和 $\mathcal { R } e \left\{ c _ { 2 } \right\} > 0$ 每一项都随t的增加而呈指数增长，因此h(t)不可能是绝对可积的。

图9.26 $\zeta < 0$ 时，一个因果二阶系统的极点位置和收敛域

9.7.3 由线性常系数微分方程表征的线性时不变系统

4.7节已经讨论过利用傅里叶变换来得到一个由线性常系数微分方程表征的线性时不变系统的频率响应，而用不着首先解出单位冲激响应或时域解。用完全类似的方式，拉普拉斯变换的性质也能用来直接求得一个由线性常系统微分方程所表征系统的系统函数。下面的例子用来说明这一过程。

例9.

下面的例子用来说明这一过程。

例9.23 考虑一个线性时不变系统，其输入 x(t)和输出 $y \left( t \right)$ 满足如下线性常系数微分方程：

$$
\frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 3 y ( t ) = x ( t )\tag{9.126}
$$

在式(9.126)两边应用拉普拉斯变换，并分别用9.5.1节的线性性质和9.5.7节的微分性质，即式(9.82)和式(9.98)，可得代数方程

$$
s Y ( s ) + 3 Y ( s ) = X ( s )\tag{9.127}
$$

因为由式(9.112)知系统函数是

$$
H ( s ) = { \frac { Y ( s ) } { X ( s ) } }
$$

可得该系统的系统函数是

$$
H ( s ) = { \frac { 1 } { s + 3 } }\tag{9.128}
$$

这样就给出了系统函数的代数表示式，但没有收敛域。事实上，正如在2.

128}
$$

这样就给出了系统函数的代数表示式，但没有收敛域。事实上，正如在2.4节所讨论的，微分方程本身并不能完全表征这个线性时不变系统，有不同的单位冲激响应都与这个微分方程相吻合。如果除了这个微分方程之外，还知道系统是因果的，那么就可以推断出收敛域在最右边极点的右边，在这个例子中就对应于 $\mathcal { R } e \left\{ s \right\} > - 3$ ;如果已知系统是反因果的，那么收敛域就是Re$\left\{ s \right\} < - 3 \ 。$ 在因果的情况下，相应的单位冲激响应是

$$
h ( t ) = \mathsf { e } ^ { - 3 t } u ( t )\tag{9.129}
$$

而在反因果的情况下则是

$$
h ( t ) = - \mathrm { e } ^ { - 3 t } u ( - t )\tag{9.130}
$$

在例9.

130}
$$

在例9.23中，由微分方程得到 $H ( s )$ 的过程可以应用到更一般的情况。考虑如下形式的线性常系数微分方程：

$$
\sum _ { k = 0 } ^ { N } a _ { k } { \frac { \mathrm { d } ^ { k } y ( t ) } { \mathrm { d } t ^ { k } } } = \sum _ { k = 0 } ^ { M } b _ { k } { \frac { \mathrm { d } ^ { k } x ( t ) } { \mathrm { d } t ^ { k } } }\tag{9.131}
$$

---

## 第 469 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } = 0\tag{9.134}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
R C { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + L C { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + y ( t ) = x ( t )\tag{9.136}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { 1 / L C } { s ^ { 2 } + ( R / L ) s + ( 1 / L C ) } }\tag{9.137}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\left( \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } \right) Y ( s ) = \left( \sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } \right) X ( s )\tag{9.132}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } = 0\tag{9.135}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
x ( t ) = \mathsf { e } ^ { - 3 t } u ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = \left\{ \frac { \displaystyle \left\{ \sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } \right\} } { \displaystyle \left\{ \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } \right\} } \right.\tag{9.133}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { 1 / L C } { s ^ { 2 } + ( R / L ) s + ( 1 / L C ) } }\tag{9.137}
$$ 正如在习题9.64 中所指出，如果R，L 和 C 的值全是正的，该系统函数的极点就全具有负的实部，因此该系统一定是稳定的。

[图像描述] part03_e37a4b1d2363b4fd5ddef74825b414fb7c6e2f6ad5a7f52b29ad710d5b4dad35.jpg

RLC串联电路图，电源x(t)经电阻R、电感L、电容C，输出y(t)取电容端。

在上式两边进行拉普拉斯变换，并反复应用线性和微分性质，可得

$$
\left( \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } \right) Y ( s ) = \left( \sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } \right) X ( s )\tag{9.132}
$$

或者

$$
H ( s ) = \left\{ \frac { \displaystyle \left\{ \sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } \right\} } { \displaystyle \left\{ \sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } \right\} } \right.\tag{9.133}
$$

因此，一个由微分方程表征的系统，其系统函数总是有理的，它的零点就是如下方程的解：

$$
\sum _ { k = 0 } ^ { M } b _ { k } s ^ { k } = 0\tag{9.134}
$$

而它的极点就是如下方程的解：

$$
\sum _ { k = 0 } ^ { N } a _ { k } s ^ { k } = 0\tag{9.

135}
$$

和前面的讨论一样，式(9.133)并没有包括 $H ( s )$ 收敛域的说明，因为该线性常系数微分方程本身没有限制收敛域。然而，如果给出系统有关稳定性或因果性的附加说明，收敛域就可以被推演出来。例如，如果在系统中强加上初始松弛的条件，它就是因果的，那么收敛域就一定位于最右边极点的右边。

例9.24一个RLC电路，若其电容器上的电压和电感线圈中的电流最初都是零，就构成了一个可用线性常系数微分方程描述的线性时不变系统。现考虑图9.27中的串联RLC电路。设跨于电压源的电压是输入信号 ${ \pmb x } ( t )$ ，跨于电容器上的电压是输出信号 $y ( t )$ 。

设跨于电压源的电压是输入信号 ${ \pmb x } ( t )$ ，跨于电容器上的电压是输出信号 $y ( t )$ 。令在电阻、电感和电容器上的电压之和等于电源电压，就得到

$$
R C { \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } } + L C { \frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } } + y ( t ) = x ( t )\tag{9.136}
$$

应用式(9.133)，可得

$$
H ( s ) = { \frac { 1 / L C } { s ^ { 2 } + ( R / L ) s + ( 1 / L C ) } }\tag{9.137}
$$

137}
$$



正如在习题9.64 中所指出，如果R，L 和 C 的值全是正的，该系统函数的极点就全具有负的实部，因此该系统一定是稳定的。

图 9.27 串联 RLC 电路

9.7.4 系统特性与系统函数的关系举例

已经看到，诸如因果性和稳定性之类的系统性质，都能直接与系统函数及其特性联系起来。事实上，已经给出的拉普拉斯变换的每一个性质都能以这种方式用于将系统特性与系统函数联系起来。这一节将用几个例子来说明这一点。

例9.25 假设已知一个线性时不变系统的输入是

$$
x ( t ) = \mathsf { e } ^ { - 3 t } u ( t )
$$

那么其输出就是

---

## 第 470 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } + 3 x ( t )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { p ( s ) } { ( s + 2 ) ( s - 4 ) } } = { \frac { p ( s ) } { s ^ { 2 } - 2 s - 8 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
Y ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { Y ( s ) } { X ( s ) } } = { \frac { s + 3 } { ( s + 1 ) ( s + 2 ) } } = { \frac { s + 3 } { s ^ { 2 } + 3 s + 2 } }
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { s \to \infty } s H ( s ) = \operatorname* { l i m } _ { s \to \infty } { \frac { s ^ { 2 } q ( s ) } { s ^ { 2 } - 2 s - 8 } } = 4\tag{9.138}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
X ( s ) = { \frac { 1 } { s + 3 } } , \qquad \mathcal { R } e \{ s \} > - 3
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
p ( s ) = s q ( s )
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
y ( t ) = [ \mathrm { e } ^ { - t } - \mathrm { e } ^ { - 2 t } ] u ( t )
$$

$$
y ( t ) = [ \mathrm { e } ^ { - t } - \mathrm { e } ^ { - 2 t } ] u ( t )
$$

现在要证明，根据这些认识就能确定该系统的系统函数，并且由此还可以立即推断出系统的其他性质。

将 ${ \pmb x } ( t )$ 和 $ { \boldsymbol { y } } ( t )$ 分别取拉普拉斯变换得

$$
X ( s ) = { \frac { 1 } { s + 3 } } , \qquad \mathcal { R } e \{ s \} > - 3
$$

和

$$
Y ( s ) = { \frac { 1 } { ( s + 1 ) ( s + 2 ) } } , \qquad { \mathcal { R } } e \{ s \} > - 1
$$

由式(9.112)可以得到

$$
H ( s ) = { \frac { Y ( s ) } { X ( s ) } } = { \frac { s + 3 } { ( s + 1 ) ( s + 2 ) } } = { \frac { s + 3 } { s ^ { 2 } + 3 s + 2 } }
$$

而且，还可以确定系统函数的收敛域。由9.5.

由9.5.6节的卷积性质知道， $Y ( s )$ 的收敛域至少必须包括X(s)和 $H ( s )$ 的收敛域相交部分。检查一下 $H ( s )$ 的收敛域的三种可能情况(即极点 $s = - 2$ 的左边，极点-2和极点-1之间，以及极点 $s = - 1$ 的右边)，可见只有 ${ \mathcal R e } \left\{ s \right\} > - 1$ 一种选择才能与 $\pmb { X } ( s )$ 和 $Y ( s )$ 的收敛域相符。因为这个收敛域就是 $H ( s )$ 的最右边极点的右边，因此可得$H ( s )$ 是因果的。又因为 $H ( s )$ 的两个极点都有负的实部，所以系统又是稳定的。再者，根据式(9.131)和式(9.

再者，根据式(9.131)和式(9.133)之间的关系，还能给出下列微分方程：

$$
\frac { \mathrm { d } ^ { 2 } y ( t ) } { \mathrm { d } t ^ { 2 } } + 3 \frac { \mathrm { d } y ( t ) } { \mathrm { d } t } + 2 y ( t ) = \frac { \mathrm { d } x ( t ) } { \mathrm { d } t } + 3 x ( t )
$$

与初始松弛条件一起来表征这个系统。

例9.26 假定关于某个线性时不变系统已知下列条件信息：

1. 系统是因果的。

2. 系统函数是有理的，且仅有两个极点在 $s = - 2$ 和 $\pmb { s } = 4$ o

3. 若 ${ \boldsymbol { x } } ( t ) = 1$ ，则 $\boldsymbol { y } ( t ) = 0$ 0

4. 单位冲激响应在 ${ \pmb t = } { \pmb 0 } ^ { + }$ 时的值是 $4 \textdegree$

根据以上信息，我们想要确定该系统的系统函数。

根据条件1和条件2可知，系统是不稳定的(因为系统是因果的，而又有一个实部为正的极点在 $s = 4 )$ ，并且系统函数具有如下形式：

$$
H ( s ) = { \frac { p ( s ) } { ( s + 2 ) ( s - 4 ) } } = { \frac { p ( s ) } { s ^ { 2 } - 2 s - 8 } }
$$

其中 $p ( s )$ 是一个s的多项式。由于对输入 $x ( t ) = 1 = { \mathrm { e } } ^ { 0 \cdot t }$ 的响应 $\boldsymbol { y } ( t )$ 必须等于 $H ( 0 ) \cdot { \mathrm e } ^ { 0 \cdot t } =$ $H ( 0 )$ ，因此由条件3可得 $p ( 0 ) = 0$ ，也就是说 $p ( s )$ 必定有一个根在 $\pmb { \mathscr { s } } = \pmb { 0 }$ ，于是 $p ( s )$ 就应具有

$$
p ( s ) = s q ( s )
$$

其中 $q ( s )$ 是另一个s多项式。

最后，根据条件4和9.5.

最后，根据条件4和9.5.10节中的初值定理，可知

$$
\operatorname* { l i m } _ { s \to \infty } s H ( s ) = \operatorname* { l i m } _ { s \to \infty } { \frac { s ^ { 2 } q ( s ) } { s ^ { 2 } - 2 s - 8 } } = 4\tag{9.138}
$$

当 $\pmb { s } \longrightarrow \infty$ 时， $s H ( s )$ 的分子和分母中s的最高阶次项起支配作用，从而在求式(9.138)中是仅仅起作用的项；再者，若分子的阶次比分母的阶次高，那么这个极限一定发散。因此，对于这个极限要能得到一个有限的非零值，只有 $s H ( s )$ 是分子分母同阶次的情况下才有可能。现在已经知道分母阶次为2，因此要使式(9.

现在已经知道分母阶次为2，因此要使式(9.138)能成立， $q ( s )$ 必须是一个常数，即 $\pmb q ( s ) = \pmb K _ { \circ }$ 这个常数可以按如下求出：

---

## 第 471 页

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
| B ( \mathrm { j } \omega ) | ^ { 2 } = \frac { 1 } { 1 + ( \mathrm { j } \omega / \mathrm { j } \omega _ { c } ) ^ { 2 N } }\tag{9.140}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
\operatorname* { l i m } _ { s  \infty } { \frac { K s ^ { 2 } } { s ^ { 2 } - 2 s - 8 } } = \operatorname* { l i m } _ { s  \infty } { \frac { K s ^ { 2 } } { s ^ { 2 } } } = K\tag{9.139}
$$

[Source visual] 信号与系统 第二版 (艾伦V.奥本海姆) (z-library.sk, 1lib.sk, z-l.pdf: Source figure
Context: $$
H ( s ) = { \frac { 4 s } { ( s + 2 ) ( s - 4 ) } }
$$

$$
\operatorname* { l i m } _ { s  \infty } { \frac { K s ^ { 2 } } { s ^ { 2 } - 2 s - 8 } } = \operatorname* { l i m } _ { s  \infty } { \frac { K s ^ { 2 } } { s ^ { 2 } } } = K\tag{9.139}
$$

令式(9.138)和式(9.139)相等，可见 $K = 4$ ，因此

$$
H ( s ) = { \frac { 4 s } { ( s + 2 ) ( s - 4 ) } }
$$

例9.27 考虑一个稳定的因果系统，其单位冲激响应为h(t)，系统函数为H(s)。假定H(s)是有理的，有一个极点在 $s = - 2$ ，原点没有零点，其余的极点和零点位置都不知道。对于下列每一种说法，判断是否能肯定地说是对的，是否能肯定地说是错的，或者说由于条件不充分而无法确认它的真实性。

(a) $\mathcal { F } \{ h ( t ) \mathbf { e } ^ { 3 t } \}$ 收敛。

(a) $\mathcal { F } \{ h ( t ) \mathbf { e } ^ { 3 t } \}$ 收敛。

(b) $\int _ { - \infty } ^ { + \infty } h ( t ) \mathrm { d } t = 0$

(c) th(t)是一个稳定因果系统的单位冲激响应。

(d) dh(t)/dt 在它的拉普拉斯变换中至少有一个极点。

(e) h(t) 是有限持续期的。

(f) $H ( s ) = H ( \mathbf { \delta } - s )$

(g) $\operatorname* { l i m } _ { s \to \infty } H ( s ) = 2 _ { \circ }$

(a)是错的。因为 $\mathcal { F } \{ h ( t ) { \mathrm { e } } ^ { 3 t } \}$ 相应于 h(t)的拉普拉斯变换在 s = -3 的值，如果这个值收敛，那就意味着 $s = - 3$ 在收敛域内。但是，一个稳定因果系统的收敛域总是在它的全部极点的右边， $\sqrt { n } \ s = - 3$ 不在极点 $s = - 2$ 的右边。

(b)也是错的。因为这等于说 $H ( 0 ) = 0$ ，可是已知H(s)在原点没有零点。

(c)这个说法是对的。按表9.1所列的根据9.5.8节得到的性质，th(t)的拉普拉斯变换与H(s)有相同的收敛域，而H(s)的收敛域包括jω轴，因此对应的系统是稳定的。同时，对于 $t < 0$ $\pmb { h } ( t ) = \mathbf { 0 }$ ，这意味着对于 $t < 0$ 也有 $t h ( t ) = 0$ ，因此th(t)代表的是一个因果系统的单位冲激响应。

(d)这个说法也是对的。因为根据表9.1，dh(t)/dt 的拉普拉斯变换为 $s H ( s )$ ，而乘以一个s并没有消去在 $s = - 2$ 的极点。

(e)是错的。

(e)是错的。如果h(t)是有限持续期的，它的拉普拉斯变换的收敛域就必须是整个s平面，然而 H(s)在 $s = - 2$ 已经有极点。

(f)也是错的。倘若这是对的，那么因为H(s)在s = -2有一个极点，那就必须在s =2 也有一个极点；而对于一个稳定因果系统，其全部极点都一定位于s平面的左半平面，这是相矛盾的。

(g)这个说法的真假由给出的条件无法肯定。因为这种情况要求 $H ( s )$ 分子分母同阶次，但是缺乏足够的条件来判断H(s)是否属于这种情况。

9.7.5 巴特沃思滤波器

在例6.3中曾简要介绍过称为巴特沃思滤波器的一类应用广泛的线性时不变系统。

3中曾简要介绍过称为巴特沃思滤波器的一类应用广泛的线性时不变系统。这类滤波器有几个性质，其中包括这类滤波器中的每一种频率响应的模特性，在实际实现中颇具吸引力。作为拉普拉斯变换应用的进一步说明，这一节将用拉普拉斯变换技术从频率响应模特性的要求中确定巴特沃思滤波器的系统函数。

一个N阶低通巴特沃思滤波器频率响应的模平方是

$$
| B ( \mathrm { j } \omega ) | ^ { 2 } = \frac { 1 } { 1 + ( \mathrm { j } \omega / \mathrm { j } \omega _ { c } ) ^ { 2 N } }\tag{9.140}
$$
