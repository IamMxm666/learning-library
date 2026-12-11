# 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

> 来源文件：`动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 3/8 部分

---

## 第 95 页

·整个样本空间的概率为1，即 $P ( S ) = 1$

·对于互斥（mutually exclusive）事件（对于所有i $\neq j$ 都有 $\mathcal { A } _ { i } \cap \mathcal { A } _ { j } = \emptyset )$ 的任意一个可数序列 $\ A _ { 1 } , A _ { 2 } , . . . ,$ 序列中任意一个事件发生的概率等于它们各自发生的概率之和，即 $\begin{array} { r } { P ( \bigcup _ { i = 1 } ^ { \infty } \mathcal { A } _ { i } ) = \sum _ { i = 1 } ^ { \infty } P ( \mathcal { A } _ { i } ) _ { \mathfrak { c } } } \end{array}$

以上也是概率论的公理，由科尔莫戈罗夫于1933年提出。

有了这个公理系统，我们可以避免任何关于随机性的哲学争论；相反，我们可以用数学语言严格地推理。例如，假设事件 $\mathcal { A } _ { 1 }$ 为整个样本空间，且当所有i>1时的 $\mathcal { A } _ { i } = \emptyset$ ，那么我们可以证明 $P ( \varnothing ) = 0$ ，即不可能发生事件的概率是 $0 _ { \circ }$

随机变量

在我们掷骰子的随机实验中，我们引入了随机变量（randomvariable）的概念。随机变量几乎可以是任何数量，并且它可以在随机实验的一组可能性中取一个值。考虑一个随机变量X，其值在掷骰子的样本空间 $\boldsymbol { S } = \{ 1 , 2 , 3 , 4 , 5 , 6 \}$ 中。

2 , 3 , 4 , 5 , 6 \}$ 中。我们可以将事件“看到一个5”表示为 $\{ X = 5 \}$ 或 $X = 5$ ，其概率表示为 $P ( \{ X =$ 5})或 $P ( X = 5 )$ 。通过 $P ( X = a )$ ，我们区分了随机变量X和X可以采取的值(例如a)。然而，这可能会导致繁琐的表 $\overline { { \overline { { \prime } } \mathrm { J } \mathrm { s } } } _ { \circ }$ 为了简化符号，一方面，我们可以将 $P ( X )$ 表示为随机变量X上的分布(distribution)：分布告诉我们X获得某一值的概率。另一方面，我们可以简单用 $P ( a )$ 表示随机变量取值a的概率。由于概率论中的事件是来自样本空间的一组结果，因此我们可以为随机变量指定值的可取范围。

由于概率论中的事件是来自样本空间的一组结果，因此我们可以为随机变量指定值的可取范围。例如， $P ( 1 \leq X \leq 3 )$ 表示事件 $\left\{ 1 \leq X \leq 3 \right\}$ ，即 $\{ X = 1 , 2 , \mathrm { o r } , 3 \}$ 的概率。等价地， $P ( 1 \leq X \leq 3 )$ 表示随机变量X从{1,2,3}中取值的概率。

请注意，离散（discrete）随机变量（如骰子的每一面）和连续（continuous）随机变量（如人的体重和身高）之间存在微妙的区别。现实生活中，测量两个人是否具有完全相同的身高没有太大意义。如果我们进行足够精确的测量，最终会发现这个星球上没有两个人具有完全相同的身高。

如果我们进行足够精确的测量，最终会发现这个星球上没有两个人具有完全相同的身高。在这种情况下，询问某人的身高是否落入给定的区间，比如是否在1.79米和1.81米之间更有意义。在这些情况下，我们将这个看到某个数值的可能性量化为密度(density)。高度恰好为1.80米的概率为0，但密度不是0。在任何两个不同高度之间的区间，我们都有非零的概率。在本节的其余部分中，我们将考虑离散空间中的概率。连续随机变量的概率可以参考深度学习数学附录中随机变量4²的一节。

2.6.2 处理多个随机变量

很多时候，我们会考虑多个随机变量。比如，我们可能需要对疾病和症状之间的关系进行建模。

比如，我们可能需要对疾病和症状之间的关系进行建模。给定一个疾病和一个症状，比如“流感”和“咳嗽”，以某个概率存在或不存在于某个患者身上。我们需要估计这些概率以及概率之间的关系，以便我们可以运用我们的推断来实现更好的医疗服务。

再举一个更复杂的例子：图像包含数百万像素，因此有数百万个随机变量。在许多情况下，图像会附带一个标签（1abel)，标识图像中的对象。我们也可以将标签视为一个随机变量。我们甚至可以将所有元数据视为随机变量，例如位置、时间、光圈、焦距、ISO、对焦距离和相机类型。所有这些都是联合发生的随机变量。

所有这些都是联合发生的随机变量。当我们处理多个随机变量时，会有若干个变量是我们感兴趣的。

42 https://d2l.ai/chapter\_appendix-mathematics-for-deep-learning/random-variables.html

---

## 第 96 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( B ) = \sum _ { A } P ( A , B ) ,\tag{2.6.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( A \mid B ) = { \frac { P ( B \mid A ) P ( A ) } { P ( B ) } } .\tag{2.6.1}
$$

联合概率

第一个被称为联合概率（joint probability） $P ( A = a , B = b )$ 。给定任意值a和b，联合概率可以回答： $A =$ a和B =b同时满足的概率是多少？请注意，对于任何a和b的取值 $P ( A = a , B = b ) \leq P ( A = a )$ 。这点是确定的，因为要同时发生 $A = a$ 和B = b, A = a就必须发生， $B = b$ 也必须发生(反之亦然)。因此 $A = a \mathfrak { F } \mathbb { H } B = \mathfrak { i }$ 6同时发生的可能性不大于 $A = a$ 或是 $B = b$ 单独发生的可能性。

条件概率

联合概率的不等式带给我们一个有趣的比率： $\begin{array} { r } { 0 \leq \frac { P ( A = a ,

条件概率

联合概率的不等式带给我们一个有趣的比率： $\begin{array} { r } { 0 \leq \frac { P ( A = a , B = b ) } { P ( A = a ) } \leq 1 \circ } \end{array}$ 我们称这个比率为条件概率(conditionalprobability)，并用 $P ( B = b \mid A = a )$ 表示它：它是 $B = b \sharp ^ { \sharp }$ 概率，前提是 $A = a$ 已发生。

贝叶斯定理

使用条件概率的定义，我们可以得出统计学中最有用的方程之一：Bayes定理 $( \mathrm { { B a y e s } } ^ { \prime }$ theorem)。根据乘法法则（multiplication rule）可得到 $P ( A , B ) = P ( B \mid A ) P ( A )$ 。根据对称性，可得到 $P ( A ,

B ) = P ( B \mid A ) P ( A )$ 。根据对称性，可得到 $P ( A , B ) = P ( A \mid B ) P ( B )$ o假设 $P ( B ) > 0$ ，求解其中一个条件变量，我们得到

$$
P ( A \mid B ) = { \frac { P ( B \mid A ) P ( A ) } { P ( B ) } } .\tag{2.6.1}
$$

请注意，这里我们使用紧凑的表示法：其中 $P ( A , B )$ 是一个联合分布(joint distribution)， $P ( A \mid B )$ 是一个条件分布(conditional distribution)。这种分布可以在给定值 $A = a , B = b .$ 上进行求值。

边际化

为了能进行事件概率求和，我们需要求和法则(sumrule)，即B的概率相当于计算A的所有可能选择，并将所有选择的联合概率聚合在一起：

$$
P ( B ) = \sum _ { A } P ( A , B ) ,\tag{2.6.2}
$$

这也称为边际化（marginalization）。

B ) ,\tag{2.6.2}
$$

这也称为边际化（marginalization）。边际化结果的概率或分布称为边际概率（marginal probability）或边际分布(marginal distribution)。

独立性

另一个有用属性是依赖（dependence）与独立（independence)。如果两个随机变量A和B是独立的，意味着事件A的发生跟B事件的发生无关。在这种情况下，统计学家通常将这一点表述为 $A \perp B _ { \circ }$ 根据贝叶斯定理，马上就能同样得到 $P ( A \mid B ) = P ( A )$ 。在所有其他情况下，我们称A和B依赖。比如，两次连续抛出一个骰子的事件是相互独立的。

在所有其他情况下，我们称A和B依赖。比如，两次连续抛出一个骰子的事件是相互独立的。相比之下，灯开关的位置和房间的亮度并不是（因为可能存在灯泡坏掉、电源故障，或者开关故障)。

由于 $\textstyle \cdot P ( A \mid B ) = { \frac { P ( A , B ) } { P ( B ) } } = P ( A )$ 等价于 $P ( A , B ) = P ( A ) P ( B )$ ，因此两个随机变量是独立的，当且仅当两个随机变量的联合分布是其各自分布的乘积。同样地，给定另一个随机变量C时，两个随机变量A和B是条件独立的(conditionally independent)，当且仅当 $P ( A ,

同样地，给定另一个随机变量C时，两个随机变量A和B是条件独立的(conditionally independent)，当且仅当 $P ( A , B \mid C ) = P ( A \mid C ) P ( B \mid C ) _ { \mathrm { \scriptsize { ( \it { A \mid } C ) } } }$ 。这个情况表示为 $A \perp B \mid C _ { \circ }$

---

## 第 97 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表2.6.2: 条件概率为 $P ( D _ { 2 } \mid H )$
Context: 患者在收到这样可怕的消息后应该怎么办？很可能，患者会要求医生进行另一次测试来确定病情。第二个测试具有不同的特性，它不如第一个测试那么精确，如表2.6.2所示。 不幸的是，第二次测试也显示阳性。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \begin{array} { r l } & { \quad P ( H = 1 \mid D _ { 1 } = 1 ) } \\
 & { = { \frac { P ( D _ { 1 } = 1 \mid H = 1 ) P ( H = 1 ) } { P ( D _ { 1 } = 1 ) } } . } \\
 & { = 0 . 1 3 0 6 } \end{array} }\tag{2.6.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表2.6.1: 条件概率为 $P ( D _ { 1 } \mid H )$
Context: 我们实战演练一下！假设一个医生对患者进行艾滋病病毒（HIV）测试。这个测试是相当准确的，如果患者健康但测试显示他患病，这个概率只有1%；如果患者真正感染HIV，它永远不会检测不出。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { ~ P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 0 ) } \\
 & { = P ( D _ { 1 } = 1 \mid H = 0 ) P ( D _ { 2 } = 1 \mid H = 0 ) } \\
 & { = 0 . 0 0 0 3 , } \end{array}\tag{2.6.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad P ( D _ { 1 } = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , H = 0 ) + P ( D _ { 1 } = 1 , H = 1 ) } \\
 & { = P ( D _ { 1 } = 1 \mid H = 0 ) P ( H = 0 ) + P ( D _ { 1 } = 1 \mid H = 1 ) P ( H = 1 ) } \\
 & { = 0 . 0 1 1 4 8 5 . } \end{array}\tag{2.6.3}
$$

6.2所示。 不幸的是，第二次测试也显示阳性。让我们通过假设条件独立性来计算出应用Bayes定理的必要概率：
Structured table: <table><tr><td rowspan=1 colspan=1>条件概率</td>
<td rowspan=1 colspan=1> $H = 1$ </td>
<td rowspan=1 colspan=1> $H = 0$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 2 } = 1 \mid H )$ </td>
<td rowspan=1 colspan=1>0.98</td>
<td rowspan=1 colspan=1>0.03</td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 2 } = 0 \mid H )$ </td>
<td rowspan=1 colspan=1>0.

我们使用 $D _ { 1 }$ 来表示诊断结果(如果阳性，则为1，如果阴性，则为0)，H来表示感染艾滋病病毒的状态(如果阳性，则为1，如果阴性，则为0)。在表2.6.1中列出了这样的条件概率。 请注意，每列的加和都是1(但每行的加和不是)，因为条件概率需要总和为1，就像概率一样。让我们计算如果测试出来呈阳性，患者感染HIV的概率，即 $P ( H = 1 \mid D _ { 1 } = 1 )$ 。

让我们计算如果测试出来呈阳性，患者感染HIV的概率，即 $P ( H = 1 \mid D _ { 1 } = 1 )$ 。显然，这将取决于疾病有多常见，因为它会影响错误警报的数量。假设人口总体是相当健康的，例如 $P ( H = 1 ) = 0 .

假设人口总体是相当健康的，例如 $P ( H = 1 ) = 0 . 0 0 1 5 \circ$ 为了应用贝叶斯定理，我们需要运用边际化和乘法法则来确定
Structured table: <table><tr><td rowspan=1 colspan=1>条件概率</td>
<td rowspan=1 colspan=1> $H = 1$ </td>
<td rowspan=1 colspan=1> $H = 0$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 1 } = 1 \mid H )$ </td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>0.

03</td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 2 } = 0 \mid H )$ </td>
<td rowspan=1 colspan=1>0.02</td>
<td rowspan=1 colspan=1>0.97</td>
</tr>
</table>

01</td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 1 } = 0 \mid H )$ </td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0.99</td>
</tr>
</table>

应用

我们实战演练一下！假设一个医生对患者进行艾滋病病毒（HIV）测试。这个测试是相当准确的，如果患者健康但测试显示他患病，这个概率只有1%；如果患者真正感染HIV，它永远不会检测不出。我们使用 $D _ { 1 }$ 来表示诊断结果(如果阳性，则为1，如果阴性，则为0)，H来表示感染艾滋病病毒的状态(如果阳性，则为1，如果阴性，则为0)。在表2.6.1中列出了这样的条件概率。

在表2.6.1中列出了这样的条件概率。

<table><tr><td rowspan=1 colspan=1>条件概率</td>
<td rowspan=1 colspan=1> $H = 1$ </td>
<td rowspan=1 colspan=1> $H = 0$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 1 } = 1 \mid H )$ </td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>0.01</td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 1 } = 0 \mid H )$ </td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0.99</td>
</tr>
</table>
表2.6.1: 条件概率为 $P ( D _ { 1 } \mid H )$

请注意，每列的加和都是1(但每行的加和不是)，因为条件概率需要总和为1，就像概率一样。

让我们计算如果测试出来呈阳性，患者感染HIV的概率，即 $P ( H = 1 \mid D _ { 1 } = 1 )$ 。显然，这将取决于疾病有多常见，因为它会影响错误警报的数量。假设人口总体是相当健康的，例如 $P ( H = 1 ) = 0 . 0 0 1 5 \circ$ 为了应用贝叶斯定理，我们需要运用边际化和乘法法则来确定

$$
\begin{array} { r l } & { \quad P ( D _ { 1 } = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , H = 0 ) + P ( D _ { 1 } = 1 , H = 1 ) } \\
 & { = P ( D _ { 1 } = 1 \mid H = 0 ) P ( H = 0 ) + P ( D _ { 1 } = 1 \mid H = 1 ) P ( H = 1 ) } \\
 & { = 0 .

0 1 1 4 8 5 . } \end{array}\tag{2.6.3}
$$

因此，我们得到

$$
{ \begin{array} { r l } & { \quad P ( H = 1 \mid D _ { 1 } = 1 ) } \\
 & { = { \frac { P ( D _ { 1 } = 1 \mid H = 1 ) P ( H = 1 ) } { P ( D _ { 1 } = 1 ) } } . } \\
 & { = 0 . 1 3 0 6 } \end{array} }\tag{2.6.4}
$$

换句话说，尽管使用了非常准确的测试，患者实际上患有艾滋病的几率只有13.06%。正如我们所看到的，概率可能是违反直觉的。

患者在收到这样可怕的消息后应该怎么办？很可能，患者会要求医生进行另一次测试来确定病情。

很可能，患者会要求医生进行另一次测试来确定病情。第二个测试具有不同的特性，它不如第一个测试那么精确，如表2.6.2所示。

<table><tr><td rowspan=1 colspan=1>条件概率</td>
<td rowspan=1 colspan=1> $H = 1$ </td>
<td rowspan=1 colspan=1> $H = 0$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 2 } = 1 \mid H )$ </td>
<td rowspan=1 colspan=1>0.98</td>
<td rowspan=1 colspan=1>0.03</td>
</tr>
<tr><td rowspan=1 colspan=1> $P ( D _ { 2 } = 0 \mid H )$ </td>
<td rowspan=1 colspan=1>0.02</td>
<td rowspan=1 colspan=1>0.97</td>
</tr>
</table>
表2.6.2: 条件概率为 $P ( D _ { 2 } \mid H )$

不幸的是，第二次测试也显示阳性。

6.2: 条件概率为 $P ( D _ { 2 } \mid H )$

不幸的是，第二次测试也显示阳性。让我们通过假设条件独立性来计算出应用Bayes定理的必要概率：

$$
\begin{array} { r l } & { ~ P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 0 ) } \\
 & { = P ( D _ { 1 } = 1 \mid H = 0 ) P ( D _ { 2 } = 1 \mid H = 0 ) } \\
 & { = 0 . 0 0 0 3 , } \end{array}\tag{2.6.5}
$$

---

## 第 98 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
E [ X ] = \sum _ { x } x P ( X = x ) .\tag{2.6.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { V a r } [ X ] = E \left[ ( X - E [ X ] ) ^ { 2 } \right] = E [ X ^ { 2 } ] - E [ X ] ^ { 2 } .\tag{2.6.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { V a r } [ f ( x ) ] = E \left[ \left( f ( x ) - E [ f ( x ) ] \right) ^ { 2 } \right] .\tag{2.6.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { P ( H = 1 \mid D _ { 1 } = 1 , D _ { 2 } = 1 ) } \\
 { \displaystyle = \frac { P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) P ( H = 1 ) } { P ( D _ { 1 } = 1 , D _ { 2 } = 1 ) } } \\
 { \displaystyle = 0 . 8 3 0 7 . } \end{array}\tag{2.6.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { { P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) } } \\
 & { { = P ( D _ { 1 } = 1 \mid H = 1 ) P ( D _ { 2 } = 1 \mid H = 1 ) } } \\
 & { { = 0 . 9 8 . } } \end{array}\tag{2.6.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
E _ { x \sim P } [ f ( x ) ] = \sum _ { x } f ( x ) P ( x ) .\tag{2.6.10}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad P ( D _ { 1 } = 1 , D _ { 2 } = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , D _ { 2 } = 1 , H = 0 ) + P ( D _ { 1 } = 1 , D _ { 2 } = 1 , H = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 0 ) P ( H = 0 ) + P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) P ( H = 1 ) } \\
 & { = 0 . 0 0 1 7 6 9 5 5 . } \end{array}\tag{2.6.7}
$$

$$
\begin{array} { r l } & { { P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) } } \\
 & { { = P ( D _ { 1 } = 1 \mid H = 1 ) P ( D _ { 2 } = 1 \mid H = 1 ) } } \\
 & { { = 0 . 9 8 . }

9 8 . } } \end{array}\tag{2.6.6}
$$

现在我们可以应用边际化和乘法规则：

$$
\begin{array} { r l } & { \quad P ( D _ { 1 } = 1 , D _ { 2 } = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , D _ { 2 } = 1 , H = 0 ) + P ( D _ { 1 } = 1 , D _ { 2 } = 1 , H = 1 ) } \\
 & { = P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 0 ) P ( H = 0 ) + P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) P ( H = 1 ) } \\
 & { = 0 . 0 0 1 7 6 9 5 5 . }

0 0 1 7 6 9 5 5 . } \end{array}\tag{2.6.7}
$$

最后，鉴于存在两次阳性检测，患者患有艾滋病的概率为

$$
\begin{array} { c } { P ( H = 1 \mid D _ { 1 } = 1 , D _ { 2 } = 1 ) } \\
 { \displaystyle = \frac { P ( D _ { 1 } = 1 , D _ { 2 } = 1 \mid H = 1 ) P ( H = 1 ) } { P ( D _ { 1 } = 1 , D _ { 2 } = 1 ) } } \\
 { \displaystyle = 0 . 8 3 0 7 . } \end{array}\tag{2.6.8}
$$

也就是说，第二次测试使我们能够对患病的情况获得更高的信心。尽管第二次检验比第一次检验的准确性要低得多，但它仍然显著提高我们的预测概率。

2.

尽管第二次检验比第一次检验的准确性要低得多，但它仍然显著提高我们的预测概率。

2.6.3 期望和方差

为了概括概率分布的关键特征，我们需要一些测量方法。一个随机变量X的期望（expectation，或平均值(average))表示为

$$
E [ X ] = \sum _ { x } x P ( X = x ) .\tag{2.6.9}
$$

当函数f(x)的输入是从分布P中抽取的随机变量时，f(x)的期望值为

$$
E _ { x \sim P } [ f ( x ) ] = \sum _ { x } f ( x ) P ( x ) .\tag{2.6.10}
$$

在许多情况下，我们希望衡量随机变量X与其期望值的偏置。

\tag{2.6.10}
$$

在许多情况下，我们希望衡量随机变量X与其期望值的偏置。这可以通过方差来量化

$$
\operatorname { V a r } [ X ] = E \left[ ( X - E [ X ] ) ^ { 2 } \right] = E [ X ^ { 2 } ] - E [ X ] ^ { 2 } .\tag{2.6.11}
$$

方差的平方根被称为标准差(standarddeviation)。随机变量函数的方差衡量的是：当从该随机变量分布中采样不同值x时，函数值偏离该函数的期望的程度：

$$
\operatorname { V a r } [ f ( x ) ] = E \left[ \left( f ( x ) - E [ f ( x ) ] \right) ^ { 2 } \right] .\tag{2.6.12}
$$

---

## 第 99 页

小结

· 我们可以从概率分布中采样。

·我们可以使用联合分布、条件分布、Bayes定理、边缘化和独立性假设来分析多个随机变量。

·期望和方差为概率分布的关键特征的概括提供了实用的度量形式。

练习

1. 进行m= 500组实验，每组抽取n =10个样本。改变m和n，观察和分析实验结果。

2. 给定两个概率为P(A)和P(B)的事件，计算P(A∪B)和P(A∩B)的上限和下限。(提示：使用友元图43来展示这些情况。)

3. 假设我们有一系列随机变量，例如A、B和C，其中B只依赖于A，而C只依赖于B，能简化联合概率P(A,B,C)吗？(提示：这是一个马尔可夫链44。)

4.

在2.6.2节中，第一个测试更准确。为什么不运行第一个测试两次，而是同时运行第一个和第二个测试?Discussions45

2.7 查阅文档

由于篇幅限制，本书不可能介绍每一个PyTorch函数和类。API文档、其他教程和示例提供了本书之外的大量文档。本节提供了一些查看PyTorch API的指导。

2.7.1 查找模块中的所有函数和类

为了知道模块中可以调用哪些函数和类，可以调用dir函数。例如，我们可以查询随机数生成模块中的所有属性：

import torch

print(dir(torch.distributions))



(continues on next page)

43 https://en.wikipedia.org/wiki/Venn\_diagram

44 https://en.wikipedia.org/wiki/Markov\_chain

45 https://discuss.d2l.ai/t/1762

---

## 第 100 页

通常可以忽略以“\_\_”（双下划线）开始和结束的函数，它们是Python中的特殊对象，或以单个“\_”（单下划线）开始的函数，它们通常是内部函数。根据剩余的函数名或属性名，我们可能会猜测这个模块提供了各种生成随机数的方法，包括从均匀分布（uniform)、正态分布（normal）和多项分布（multinomial）中采样。

2.7.2 查找特定函数和类的用法

有关如何使用给定函数或类的更具体说明，可以调用help函数。例如，我们来查看张量ones函数的用法。







Returns a tensor filled with the scalar value 1, with the shape defined by the variable argument size.



Keyword arguments:

---

## 第 101 页

Example::



从文档中，我们可以看到ones函数创建一个具有指定形状的新张量，并将所有元素值设置为1。下面来运行一个快速测试来确认这一解释：

torch.ones(4)

tensor([1., 1., 1., 1.])

在Jupyter记事本中，我们可以使用?指令在另一个浏览器窗口中显示文档。例如，1ist?指令将创建与help(list)指令几乎相同的内容，并在新的浏览器窗口中显示它。此外，如果我们使用两个问号，如list??，将显示实现该函数的Python代码。

---

## 第 102 页

小结

· 官方文档提供了本书之外的大量描述和示例。

· 可以通过调用dir和help函数或在Jupyter记事本中使用?和??查看API的用法文档。

练习

1. 在深度学习框架中查找任何函数或类的文档。请尝试在这个框架的官方网站上找到文档。Discussions46

46 https://discuss.d21.ai/t/1765

---

## 第 103 页

线性神经网络

在介绍深度神经网络之前，我们需要了解神经网络训练的基础知识。本章我们将介绍神经网络的整个训练过程，包括：定义简单的神经网络架构、数据处理、指定损失函数和如何训练模型。为了更容易学习，我们将从经典算法—线性神经网络开始，介绍神经网络的基础知识。经典统计学习技术中的线性回归和softmax回归可以视为线性神经网络，这些知识将为本书其他部分中更复杂的技术奠定基础。

3.1 线性回归

回归（regression）是能为一个或多个自变量与因变量之间关系建模的一类方法。在自然科学和社会科学领域，回归经常用来表示输入和输出之间的关系。

在自然科学和社会科学领域，回归经常用来表示输入和输出之间的关系。

在机器学习领域中的大多数任务通常都与预测（prediction）有关。当我们想预测一个数值时，就会涉及到回归问题。常见的例子包括：预测价格（房屋、股票等）、预测住院时间（针对住院病人等）、预测需求（零售销量等)。但不是所有的预测都是回归问题。在后面的章节中，我们将介绍分类问题。分类问题的目标是预测数据属于一组类别中的哪一个。

---

## 第 104 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\hat { y } = w _ { 1 } x _ { 1 } + \ldots + w _ { d } x _ { d } + b .\tag{3.1.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\widehat { \boldsymbol { y } } = \mathbf { w } ^ { \top } \mathbf { x } + b .\tag{3.1.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \mathrm { p r i c e } } = w _ { { \mathrm { a r e a } } } \cdot { \mathrm { a r e a } } + w _ { { \mathrm { a g e } } } \cdot { \mathrm { a g e } } + b .\tag{3.1.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\hat { \mathbf { y } } = \mathbf { X } \mathbf { w } + b\tag{3.1.4}
$$

3.1.1 线性回归的基本元素

线性回归（linearregression）可以追溯到19世纪初，它在回归的各种标准工具中最简单而且最流行。线性回归基于几个简单的假设：首先，假设自变量x和因变量 $y .$ 之间的关系是线性的，即y可以表示为x中元素的加权和，这里通常允许包含观测值的一些噪声；其次，我们假设任何噪声都比较正常，如噪声遵循正态分布。

为了解释线性回归，我们举一个实际的例子：我们希望根据房屋的面积（平方英尺）和房龄（年）来估算房屋价格（美元）。为了开发一个能预测房价的模型，我们需要收集一个真实的数据集。

为了开发一个能预测房价的模型，我们需要收集一个真实的数据集。这个数据集包括了房屋的销售价格、面积和房龄。在机器学习的术语中，该数据集称为训练数据集（trainingdata set）或训练集(training set)。每行数据（比如一次房屋交易相对应的数据）称为样本（sample)，也可以称为数据点（datapoint）或数据样本（datainstance）。我们把试图预测的目标（比如预测房屋价格）称为标签（label）或目标（target)。预测所依据的自变量（面积和房龄）称为特征（feature）或协变量（covariate）。

通常，我们使用n来表示数据集中的样本数。对索引为i的样本，其输入表示为 $\mathbf { x } ^ { ( i ) } = [ x _ { 1 } ^ { ( i ) } ,

对索引为i的样本，其输入表示为 $\mathbf { x } ^ { ( i ) } = [ x _ { 1 } ^ { ( i ) } , x _ { 2 } ^ { ( i ) } ] ^ { \top }$ ，其对应的标签是 $\cdot y ^ { ( i ) }$

线性模型

线性假设是指目标（房屋价格）可以表示为特征（面积和房龄）的加权和，如下面的式子：

$$
{ \mathrm { p r i c e } } = w _ { { \mathrm { a r e a } } } \cdot { \mathrm { a r e a } } + w _ { { \mathrm { a g e } } } \cdot { \mathrm { a g e } } + b .\tag{3.1.1}
$$

(3.1.1)中的 ${ w _ { \mathrm { a r e a } } \mathfrak { F } \sharp w _ { \mathrm { a g e } } }$ 称为权重（weight)，权重决定了每个特征对我们预测值的影响。

6称为偏置（bias)、偏移量（offset）或截距（intercept)。偏置是指当所有特征都取值为0时，预测值应该为多少。即使现实中不会有任何房子的面积是0或房龄正好是0年，我们仍然需要偏置项。如果没有偏置项，我们模型的表达能力将受到限制。严格来说，(3.1.1)是输入特征的一个仿射变换(affinetransformation)。仿射变换的特点是通过加权和对特征进行线性变换(linear transformation)，并通过偏置项来进行平移(translation)。

给定一个数据集，我们的目标是寻找模型的权重w和偏置b，使得根据模型做出的预测大体符合数据里的真实价格。输出的预测值由输入特征通过线性模型的仿射变换决定，仿射变换由所选权重和偏置确定。

输出的预测值由输入特征通过线性模型的仿射变换决定，仿射变换由所选权重和偏置确定。

而在机器学习领域，我们通常使用的是高维数据集，建模时采用线性代数表示法会比较方便。当我们的输入包含d个特征时，我们将预测结果y（通常使用“尖角”符号表示y的估计值）表示为：

$$
\hat { y } = w _ { 1 } x _ { 1 } + \ldots + w _ { d } x _ { d } + b .\tag{3.1.2}
$$

将所有特征放到向量 $\mathbf { x \in }$ Rd中，并将所有权重放到向量 $\mathbf { w } \in$ Rd中，我们可以用点积形式来简洁地表达模型：

$$
\widehat { \boldsymbol { y } } = \mathbf { w } ^ { \top } \mathbf { x } + b .\tag{3.1.3}
$$

在(3.1.

\tag{3.1.3}
$$

在(3.1.3)中，向量x对应于单个数据样本的特征。用符号表示的矩阵 $\mathbf { \dot { x } } \in \mathbb { R } ^ { n \times d }$ 可以很方便地引用我们整个数据集的n个样本。其中，X的每一行是一个样本，每一列是一种特征。

对于特征集合X，预测值y $\in \mathbb { R } ^ { n }$ 可以通过矩阵-向量乘法表示为：

$$
\hat { \mathbf { y } } = \mathbf { X } \mathbf { w } + b\tag{3.1.4}
$$

---

## 第 105 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图3.1.1: 用线性模型拟合数据。
Context: 常数 $\cdot \frac { 1 } { 2 }$ 不会带来本质的差别，但这样在形式上稍微简单一些(因为当我们对损失函数求导后常数系数为1)。由于训练数据集并不受我们控制，所以经验误差只是关于模型参数的函数。为了进一步说明，来看下面的例子。我们为一维情况下的回归问题绘制图像，如图3.1.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } l ^ { ( i ) } ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \frac { 1 } { 2 } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) ^ { 2 } .\tag{3.1.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { w } ^ { * } , b ^ { * } = \underset { \mathbf { w } , b } { \mathrm { a r g m i n } } \ L ( \mathbf { w } , b ) .\tag{3.1.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
l ^ { ( i ) } ( \mathbf { w } , b ) = \frac { 1 } { 2 } \left( \hat { y } ^ { ( i ) } - y ^ { ( i ) } \right) ^ { 2 } .\tag{3.1.5}
$$

为了进一步说明，来看下面的例子。我们为一维情况下的回归问题绘制图像，如图3.1.1所示。 由于平方误差函数中的二次方项，估计值 $\hat { \boldsymbol y } ^ { ( i ) }$ 和观测值 $\dot { \boldsymbol { y } } ^ { ( i ) }$ 之间较大的差异将导致更大的损失。为了度量模型在整个数据集上的质量，我们需计算在训练集 $\mathbf { \nabla } \cdot n \mathbf { \nabla }$ 个样本上的损失均值(也等价于求和)。

这个过程中的求和将使用广播机制（广播机制在2.1.3节中有详细介绍）。给定训练数据特征x和对应的已知标签y，线性回归的目标是找到一组权重向量w和偏置b：当给定从x的同分布中取样的新样本特征时，这组权重向量和偏置能够使得新样本预测标签的误差尽可能小。

虽然我们相信给定x预测 $\rvert \boldsymbol { y }$ 的最佳模型会是线性的，但我们很难找到一个有n个样本的真实数据集，其中对于所有的 $1 \leq i \leq n , \ y ^ { ( i ) }$ 完全等于 $\mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b _ { \circ }$ 无论我们使用什么手段来观察特征x和标签v，都可能会出现少量的观测误差。

因此，即使确信特征与标签的潜在关系是线性的，我们也会加入一个噪声项来考虑观测误差带来的影响。

在开始寻找最好的模型参数（modelparameters）w和b之前，我们还需要两个东西：（1）一种模型质量的度量方式；（2）一种能够更新模型以提高模型预测质量的方法。

损失函数

在我们开始考虑如何用模型拟合(fit)数据之前，我们需要确定一个拟合程度的度量。损失函数(1ossfunction)能够量化目标的实际值与预测值之间的差距。通常我们会选择非负数作为损失，且数值越小表示损失越小，完美预测时的损失为0。回归问题中最常用的损失函数是平方误差函数。

回归问题中最常用的损失函数是平方误差函数。当样本i的预测值 $\ y _ { \hat { y } } ( i )$ ，其相应的真实标签为 $\boldsymbol y ^ { ( i ) }$ 时，平方误差可以定义为以下公式：

$$
l ^ { ( i ) } ( \mathbf { w } , b ) = \frac { 1 } { 2 } \left( \hat { y } ^ { ( i ) } - y ^ { ( i ) } \right) ^ { 2 } .\tag{3.1.5}
$$

常数 $\cdot \frac { 1 } { 2 }$ 不会带来本质的差别，但这样在形式上稍微简单一些(因为当我们对损失函数求导后常数系数为1)。由于训练数据集并不受我们控制，所以经验误差只是关于模型参数的函数。为了进一步说明，来看下面的例子。我们为一维情况下的回归问题绘制图像，如图3.1.1所示。

图3.1.

我们为一维情况下的回归问题绘制图像，如图3.1.1所示。

图3.1.1: 用线性模型拟合数据。

由于平方误差函数中的二次方项，估计值 $\hat { \boldsymbol y } ^ { ( i ) }$ 和观测值 $\dot { \boldsymbol { y } } ^ { ( i ) }$ 之间较大的差异将导致更大的损失。为了度量模型在整个数据集上的质量，我们需计算在训练集 $\mathbf { \nabla } \cdot n \mathbf { \nabla }$ 个样本上的损失均值(也等价于求和)。

$$
L ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } l ^ { ( i ) } ( \mathbf { w } ,

b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } l ^ { ( i ) } ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \frac { 1 } { 2 } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) ^ { 2 } .\tag{3.1.6}
$$

在训练模型时，我们希望寻找一组参数 $( \mathbf { w } ^ { * } , b ^ { * } )$ ，这组参数能最小化在所有训练样本上的总损失。如下式：

$$
\mathbf { w } ^ { * } , b ^ { * } = \underset { \mathbf { w } , b } { \mathrm { a r g m i n } } \ L ( \mathbf { w } , b ) .\tag{3.1.7}
$$

3.1. 线性回归

---

## 第 106 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
( \mathbf { w } , b ) \gets ( \mathbf { w } , b ) - \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \partial _ { ( \mathbf { w } , b ) } l ^ { ( i ) } ( \mathbf { w } , b ) .\tag{3.1.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { w } ^ { * } = ( \mathbf { X } ^ { \top } \mathbf { X } ) ^ { - 1 } \mathbf { X } ^ { \top } \mathbf { y } .\tag{3.1.8}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { { \bf w }  { \bf w } - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \partial _ { { \bf w } } l ^ { ( i ) } ( { \bf w } , b ) = { \bf w } - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } { \bf x } ^ { ( i ) } ( { \bf w } ^ { \top } { \bf x } ^ { ( i ) } + b - y ^ { ( i ) } ) , \ } } \\ { { \displaystyle b  b - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \p

解析解

线性回归刚好是一个很简单的优化问题。与我们将在本书中所讲到的其他大部分模型不同，线性回归的解可以用一个公式简单地表达出来，这类解叫作解析解(analyticalsolution)。首先，我们将偏置b合并到参数w中，合并方法是在包含所有参数的矩阵中附加一列。我们的预测问题是最小化 $\| \mathbf { y } - \mathbf { X } \mathbf { w } \| ^ { 2 }$ 。这在损失平面上只有一个临界点，这个临界点对应于整个区域的损失极小点。将损失关于w的导数设为0，得到解析解：

$$
\mathbf { w } ^ { * } = ( \mathbf { X } ^ { \top } \mathbf { X } ) ^ { - 1 } \mathbf { X } ^ { \top } \mathbf { y } .\tag{3.1.

\tag{3.1.8}
$$

像线性回归这样的简单问题存在解析解，但并不是所有的问题都存在解析解。解析解可以进行很好的数学分析，但解析解对问题的限制很严格，导致它无法广泛应用在深度学习里。

随机梯度下降

即使在我们无法得到解析解的情况下，我们仍然可以有效地训练模型。在许多任务上，那些难以优化的模型效果要更好。因此，弄清楚如何训练这些难以优化的模型是非常重要的。

本书中我们用到一种名为梯度下降（gradientdescent）的方法，这种方法几乎可以优化所有深度学习模型。  
它通过不断地在损失函数递减的方向上更新参数来降低误差。

它通过不断地在损失函数递减的方向上更新参数来降低误差。

梯度下降最简单的用法是计算损失函数（数据集中所有样本的损失均值）关于模型参数的导数（在这里也可以称为梯度)。但实际中的执行可能会非常慢：因为在每一次更新参数之前，我们必须遍历整个数据集。因此，我们通常会在每次需要计算更新的时候随机抽取一小批样本，这种变体叫做小批量随机梯度下降(minibatchstochastic gradient descent)。

在每次迭代中，我们首先随机抽样一个小批量B，它是由固定数量的训练样本组成的。然后，我们计算小批量的平均损失关于模型参数的导数(也可以称为梯度)。

然后，我们计算小批量的平均损失关于模型参数的导数(也可以称为梯度)。最后，我们将梯度乘以一个预先确定的正数η，并从当前参数的值中减掉。

我们用下面的数学公式来表示这一更新过程(∂表示偏导数)：

$$
( \mathbf { w } , b ) \gets ( \mathbf { w } , b ) - \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \partial _ { ( \mathbf { w } , b ) } l ^ { ( i ) } ( \mathbf { w } , b ) .\tag{3.1.9}
$$

总结一下，算法的步骤如下：（1）初始化模型参数的值，如随机初始化；（2）从数据集中随机抽取小批量样本且在负梯度的方向上更新参数，并不断迭代这一步骤。

对于平方损失和仿射变换，我们可以明确地写成如下形式:

$$
\begin{array} { l } { { { \bf w }  { \bf w } - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \partial _ { { \bf w } } l ^ { ( i ) } ( { \bf w } , b ) = { \bf w } - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } { \bf x } ^ { ( i ) } ( { \bf w } ^ { \top } { \bf x } ^ { ( i ) } + b - y ^ { ( i ) } ) , \ } } \\
 { { \displaystyle b  b - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \partial _ { b } l ^ { ( i ) } ( { \bf w } ,

b ) = b - \displaystyle \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } ( { \bf w } ^ { \top } { \bf x } ^ { ( i ) } + b - y ^ { ( i ) } ) .

\ } } \end{array}\tag{3.1.10}
$$

公式(3.1.10)中的w和x都是向量。在这里，更优雅的向量表示法比系数表示法 $( \hslash \mathbb { H } w _ { 1 } , w _ { 2 } , \hdots , w _ { d } )$ 更具可读性。|B|表示每个小批量中的样本数，这也称为批量大小(batch size)。η表示学习率(learning rate)。批量大小和学习率的值通常是手动预先指定，而不是通过模型训练得到的。这些可以调整但不在训练过程中更新的参数称为超参数（hyperparameter)。调参（hyperparameter tuning）是选择超参数的过程。超参数通常是我们根据训练迭代结果来调整的，而训练迭代结果是在独立的验证数据集（validationdataset）上评估得到的。

---

## 第 107 页

在训练了预先确定的若于迭代次数后（或者直到满足某些其他停止条件后），我们记录下模型参数的估计值表示为w. $\hat { b } _ { \circ }$ 但是，即使我们的函数确实是线性的且无噪声，这些估计值也不会使损失函数真正地达到最小值。因为算法会使得损失向最小值缓慢收敛，但却不能在有限的步数内非常精确地达到最小值。

线性回归恰好是一个在整个域中只有一个最小值的学习问题。但是对像深度神经网络这样复杂的模型来说，损失平面上通常包含多个最小值。深度学习实践者很少会去花费大力气寻找这样一组参数，使得在训练集上的损失达到最小。

深度学习实践者很少会去花费大力气寻找这样一组参数，使得在训练集上的损失达到最小。事实上，更难做到的是找到一组参数，这组参数能够在我们从未见过的数据上实现较低的损失，这一挑战被称为泛化(generalization)。

用模型进行预测

给定“已学习”的线性回归模型 $\hat { \mathbf { w } } ^ { \top } \mathbf { x } + \hat { b } ,$ 现在我们可以通过房屋面积 $x _ { 1 }$ 和房龄 $x _ { 2 }$ 来估计一个（未包含在训练数据中的）新房屋价格。给定特征估计目标的过程通常称为预测（prediction）或推断（inference）。

本书将尝试坚持使用预测这个词。

给定特征估计目标的过程通常称为预测（prediction）或推断（inference）。

本书将尝试坚持使用预测这个词。虽然推断这个词已经成为深度学习的标准术语，但其实推断这个词有些用词不当。在统计学中，推断更多地表示基于数据集估计参数。当深度学习从业者与统计学家交谈时，术语的误用经常导致一些误解。

3.1.2 矢量化加速

在训练我们的模型时，我们经常希望能够同时处理整个小批量的样本。为了实现这一点，需要我们对计算进行矢量化，从而利用线性代数库，而不是在Python中编写开销高昂的for循环。

为了实现这一点，需要我们对计算进行矢量化，从而利用线性代数库，而不是在Python中编写开销高昂的for循环。



为了说明矢量化为什么如此重要，我们考虑对向量相加的两种方法。我们实例化两个全为1的10000维向量。  
在一种方法中，我们将使用Python的for循环遍历向量；在另一种方法中，我们将依赖对+的调用。



由于在本书中我们将频繁地进行运行时间的基准测试，所以我们定义一个计时器：

---

## 第 108 页

现在我们可以对工作负载进行基准测试。

首先，我们使用for循环，每次执行一位的加法。



或者，我们使用重载的+运算符来计算按元素的和。



(continues on next page)

---

## 第 109 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
p ( x ) = { \frac { 1 } { \sqrt { 2 \pi \sigma ^ { 2 } } } } \exp \left( - { \frac { 1 } { 2 \sigma ^ { 2 } } } ( x - \mu ) ^ { 2 } \right) .\tag{3.1.11}
$$

(continued from previous page)





结果很明显，第二种方法比第一种方法快得多。矢量化代码通常会带来数量级的加速。另外，我们将更多的数学运算放到库中，而无须自己编写那么多的计算，从而减少了出错的可能性。

3.1.3 正态分布与平方损失

接下来，我们通过对噪声分布的假设来解读平方损失目标函数。

正态分布和线性回归之间的关系很密切。正态分布（normal distribution），也称为高斯分布（Gaussiandistribution），最早由德国数学家高斯（Gauss）应用于天文学研究。

简单的说，若随机变量x具有均值μ和方差σ²(标准差σ)，其正态分布概率密度函数如下：

$$
p ( x ) = { \frac { 1 } { \sqrt { 2 \pi \sigma ^ { 2 } } } } \exp \left( - { \frac { 1 } { 2 \sigma ^ { 2 } } } ( x - \mu ) ^ { 2 } \right) .\tag{3.1.11}
$$

下面我们定义一个Python函数来计算正态分布。



我们现在可视化正态分布。



3.1. 线性回归

---

## 第 110 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = \mathbf { w } ^ { \top } \mathbf { x } + b + \epsilon ,\tag{3.1.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 91 就像我们所看到的，改变均值会产生沿x轴的偏移，增加方差将会分散分布、降低其峰值。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( \mathbf { y } \mid \mathbf { X } ) = \prod _ { i = 1 } ^ { n } p ( y ^ { ( i ) } | \mathbf { x } ^ { ( i ) } ) .\tag{3.1.14}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( y \mid \mathbf { x } ) = { \frac { 1 } { \sqrt { 2 \pi \sigma ^ { 2 } } } } \exp \left( - { \frac { 1 } { 2 \sigma ^ { 2 } } } ( y - \mathbf { w } ^ { \top } \mathbf { x } - b ) ^ { 2 } \right) .\tag{3.1.13}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \log P ( \mathbf { y } \mid \mathbf { X } ) = \sum _ { i = 1 } ^ { n } { \frac { 1 } { 2 } } \log ( 2 \pi \sigma ^ { 2 } ) + { \frac { 1 } { 2 \sigma ^ { 2 } } } \left( y ^ { ( i ) } - \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } - b \right) ^ { 2 } .\tag{3.1.15}
$$

[图像描述] part01_4558bb5c0def4fb797bf54ee78687d673cac26ac5c01483ea99b31c769f33ba9.jpg

A line plot of three Gaussian/normal probability density curves. The x-axis is labeled **x** and the y-axis **p(x)**; gridlines are visible. Legend entries: **mean 0, std 1** (solid blue), **mean 0, std 2** (dashed magenta), and **mean 3, std 1** (dash-dot green). The blue curve peaks at x = 0 with p(x) ≈ 0.4; the magenta curve also centers at x = 0 but is lower and wider, peaking around p(x) ≈ 0.2; the green curve peaks at x = 3 with p(x) ≈ 0.4. The plot illustrates how the mean shifts a normal distribution horizontally and standard deviation controls its spread/height: larger std gives a wider, lower density. Visible OCR/text: “mean 0, std 1,” “mean 0, std 2,” “mean 3, std 1,” “p(x),” and “x.”

就像我们所看到的，改变均值会产生沿x轴的偏移，增加方差将会分散分布、降低其峰值。

均方误差损失函数（简称均方损失）可以用于线性回归的一个原因是：我们假设了观测中包含噪声，其中噪声服从正态分布。噪声正态分布如下式：

$$
y = \mathbf { w } ^ { \top } \mathbf { x } + b + \epsilon ,\tag{3.1.12}
$$

其中， $\epsilon \sim \mathcal { N } ( 0 ,

\tag{3.1.12}
$$

其中， $\epsilon \sim \mathcal { N } ( 0 , \sigma ^ { 2 } )$

因此，我们现在可以写出通过给定的x观测到特定y的似然(likelihood)：

$$
P ( y \mid \mathbf { x } ) = { \frac { 1 } { \sqrt { 2 \pi \sigma ^ { 2 } } } } \exp \left( - { \frac { 1 } { 2 \sigma ^ { 2 } } } ( y - \mathbf { w } ^ { \top } \mathbf { x } - b ) ^ { 2 } \right) .\tag{3.1.13}
$$

现在，根据极大似然估计法，参数w和6的最优值是使整个数据集的似然最大的值：

$$
P ( \mathbf { y } \mid \mathbf { X } ) = \prod _ { i = 1 } ^ { n } p ( y ^ { ( i ) } | \mathbf { x } ^ { ( i ) } ) .\tag{3.1.

\tag{3.1.14}
$$

根据极大似然估计法选择的估计量称为极大似然估计量。虽然使许多指数函数的乘积最大化看起来很困难，但是我们可以在不改变目标的前提下，通过最大化似然对数来简化。由于历史原因，优化通常是说最小化而不是最大化。我们可以改为最小化负对数似然一 $\cdot \log P ( \mathbf { y } \mid \mathbf { X } )$ 。

我们可以改为最小化负对数似然一 $\cdot \log P ( \mathbf { y } \mid \mathbf { X } )$ 。由此可以得到的数学公式是：

$$
- \log P ( \mathbf { y } \mid \mathbf { X } ) = \sum _ { i = 1 } ^ { n } { \frac { 1 } { 2 } } \log ( 2 \pi \sigma ^ { 2 } ) + { \frac { 1 } { 2 \sigma ^ { 2 } } } \left( y ^ { ( i ) } - \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } - b \right) ^ { 2 } .\tag{3.1.15}
$$

现在我们只需要假设σ是某个固定常数就可以忽略第一项，因为第一项不依赖于 $\dot { \mathbf { w } }$ 和b。现在第二项除了常数 $\cdot \frac { 1 } { \sigma ^ { 2 } }$ 外，其余部分和前面介绍的均方误差是一样的。

幸运的是，上面式子的解并不依赖于 $\varpi _ { \mathfrak { c } }$ ，因此，在高斯噪声的假设下，最小化均方误差等价于对线性模型的极大似然估计。

3.1.4 从线性回归到深度网络

到目前为止，我们只谈论了线性模型。尽管神经网络涵盖了更多更为丰富的模型，我们依然可以用描述神经网络的方式来描述线性模型，从而把线性模型看作一个神经网络。首先，我们用“层”符号来重写这个模型。

---

## 第 111 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图3.1.3: 真实的神经元。
Context: 线性回归发明的时间（1795年）早于计算神经科学，所以将线性回归描述为神经网络似乎不合适。当控制学家、神经生物学家沃伦·麦库洛奇和沃尔特·皮茨开始开发人工神经元模型时，他们为什么将线性模型作为一个起点呢？我们来看一张图片图3.1.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图3.1.2: 线性回归是一个单层神经网络。
Context: 深度学习从业者喜欢绘制图表来可视化模型中正在发生的事情。在图3.1.2中，我们将线性回归模型描述为一个神经网络。需要注意的是，该图只显示连接模式，即只显示每个输入如何连接到输出，隐去了权重和偏置的值。 在图3.1.2所示的神经网络中，输入为 $x _ { 1 } , \ldots ,

我们来看一张图片图3.1.3：这是一张由树突（dendrites，输入终端）、细胞核（nucleus，CPU）组成的生物神经元图片。轴突（axon，输出线）和轴突端子（axonterminal，输出端子）通过突触（synapse）与其他神经元连接。 神经网络图

在图3.1.2所示的神经网络中，输入为 $x _ { 1 } , \ldots , x _ { d } .$ 因此输入层中的输入数（或称为特征维度，feature dimen-sionality）为d。网络的输出为o1，因此输出层中的输出数是1。需要注意的是，输入值都是已经给定的，并且只有一个计算神经元。由于模型重点在发生计算的地方，所以通常我们在计算层数时不考虑输入层。也就是说，图3.1.2中神经网络的层数为1。我们可以将线性回归模型视为仅由单个人工神经元组成的神经网络，或称为单层神经网络。

深度学习从业者喜欢绘制图表来可视化模型中正在发生的事情。在图3.1.2中，我们将线性回归模型描述为一个神经网络。需要注意的是，该图只显示连接模式，即只显示每个输入如何连接到输出，隐去了权重和偏置的值。

图3.1.2: 线性回归是一个单层神经网络。

在图3.1.2所示的神经网络中，输入为 $x _ { 1 } , \ldots , x _ { d } .$ 因此输入层中的输入数（或称为特征维度，feature dimen-sionality）为d。网络的输出为o1，因此输出层中的输出数是1。需要注意的是，输入值都是已经给定的，并且只有一个计算神经元。由于模型重点在发生计算的地方，所以通常我们在计算层数时不考虑输入层。也就是说，图3.1.2中神经网络的层数为1。

也就是说，图3.1.2中神经网络的层数为1。我们可以将线性回归模型视为仅由单个人工神经元组成的神经网络，或称为单层神经网络。

对于线性回归，每个输入都与每个输出（在本例中只有一个输出）相连，我们将这种变换（图3.1.2中的输出层）称为全连接层（fully-connectedlayer）或称为稠密层（denselayer)。下一章将详细讨论由这些层组成的网络。

生物学

线性回归发明的时间（1795年）早于计算神经科学，所以将线性回归描述为神经网络似乎不合适。当控制学家、神经生物学家沃伦·麦库洛奇和沃尔特·皮茨开始开发人工神经元模型时，他们为什么将线性模型作为一个起点呢？我们来看一张图片图3.1.

我们来看一张图片图3.1.3：这是一张由树突（dendrites，输入终端）、细胞核（nucleus，CPU）组成的生物神经元图片。轴突（axon，输出线）和轴突端子（axonterminal，输出端子）通过突触（synapse）与其他神经元连接。

图3.1.3: 真实的神经元。

---

## 第 112 页

树突中接收到来自其他神经元（或视网膜等环境传感器）的信息 $. x _ { i 0 }$ 该信息通过突触权重 $w _ { i }$ 来加权，以确定输入的影响（即，通过 $x _ { i } w _ { i }$ 相乘来激活或抑制)。来自多个源的加权输入以加权和 $\begin{array} { r } { | y = \sum _ { i } x _ { i } w _ { i } + } \end{array}$ 6的形式汇聚在细胞核中，然后将这些信息发送到轴突 $: y$ 中进一步处理，通常会通过 $\sigma ( y )$ 进行一些非线性处理。之后，它要么到达目的地(例如肌肉)，要么通过树突进入另一个神经元。

之后，它要么到达目的地(例如肌肉)，要么通过树突进入另一个神经元。

当然，许多这样的单元可以通过正确连接和正确的学习算法拼凑在一起，从而产生的行为会比单独一个神经元所产生的行为更有趣、更复杂，这种想法归功于我们对真实生物神经系统的研究。

当今大多数深度学习的研究几乎没有直接从神经科学中获得灵感。我们援引斯图尔特·罗素和彼得·诺维格在他们的经典人工智能教科书 Artificial Intelligence:A Modern Approach (Russell and Norvig, 2016) 中所说的:虽然飞机可能受到鸟类的启发，但几个世纪以来，鸟类学并不是航空创新的主要驱动力。

同样地，如今在深度学习中的灵感同样或更多地来自数学、统计学和计算机科学。

小结

·机器学习模型中的关键要素是训练数据、损失函数、优化算法，还有模型本身。

· 矢量化使数学表达上更简洁，同时运行的更快。

· 最小化目标函数和执行极大似然估计等价。

· 线性回归模型也是一个简单的神经网络。

练习

1. 假设我们有一些数据 $x _ { 1 } , \ldots , x _ { n } \in \mathbb { R } _ { \mathsf { \Gamma } }$ 我们的目标是找到一个常数b，使得最小化 $\begin{array} { r } { \sum _ { i } ( x _ { i } - b ) ^ { 2 } , } \end{array}$

1. 找到最优值6的解析解。

2. 这个问题及其解与正态分布有什么关系?

2.

找到最优值6的解析解。

2. 这个问题及其解与正态分布有什么关系?

2. 推导出使用平方误差的线性回归优化问题的解析解。为了简化问题，可以忽略偏置b（我们可以通过向X添加所有值为1的一列来做到这一点)。

1. 用矩阵和向量表示法写出优化问题(将所有数据视为单个矩阵，将所有目标值视为单个向量)。

2. 计算损失对w的梯度。

3. 通过将梯度设为0、求解矩阵方程来找到解析解。

4. 什么时候可能比使用随机梯度下降更好？这种方法何时会失效？

3.

什么时候可能比使用随机梯度下降更好？这种方法何时会失效？

3. 假定控制附加噪声 $\dot { \epsilon } \vert$ 的噪声模型是指数分布。也就是说， $\begin{array} { r } { p ( \epsilon ) = \frac { 1 } { 2 } \exp ( - | \epsilon | ) } \end{array}$

1. 写出模型— $\log P ( \mathbf { y } \mid \mathbf { X } )$ 下数据的负对数似然。

2. 请试着写出解析解。

3. 提出一种随机梯度下降算法来解决这个问题。哪里可能出错？（提示：当我们不断更新参数时，在驻点附近会发生什么情况）请尝试解决这个问题。

---

## 第 113 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { y } = \mathbf { X } \mathbf { w } + b + \epsilon .\tag{3.2.1}
$$

3.2 线性回归的从零开始实现

在了解线性回归的关键思想之后，我们可以开始通过代码来动手实现线性回归了。在这一节中，我们将从零开始实现整个方法，包括数据流水线、模型、损失函数和小批量随机梯度下降优化器。虽然现代的深度学习框架几乎可以自动化地进行所有这些工作，但从零开始实现可以确保我们真正知道自己在做什么。同时，了解更细致的工作原理将方便我们自定义模型、自定义层或自定义损失函数。在这一节中，我们将只使用张量和自动求导。在之后的章节中，我们会充分利用深度学习框架的优势，介绍更简洁的实现方式。

3.2.1 生成数据集

为了简单起见，我们将根据带有噪声的线性模型构造一个人造数据集。我们的任务是使用这个有限样本的数据集来恢复这个模型的参数。我们将使用低维数据，这样可以很容易地将其可视化。在下面的代码中，我们生成一个包含1000个样本的数据集，每个样本包含从标准正态分布中采样的2个特征。我们的合成数据集是一个矩阵X ∈ R1000×2。

我们使用线性模型参数 $\mathbf { w } = [ 2 , - 3 . 4 ] ^ { \top } , ~ b = 4 .

4 ] ^ { \top } , ~ b = 4 . 2$ 和噪声项∈生成数据集及其标签：

$$
\mathbf { y } = \mathbf { X } \mathbf { w } + b + \epsilon .\tag{3.2.1}
$$

∈可以视为模型预测和标签时的潜在观测误差。在这里我们认为标准假设成立，即∈服从均值为0的正态分布。  
为了简化问题，我们将标准差设为0.01。下面的代码生成合成数据集。

---

## 第 114 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 3.2.2 读取数据集

[图像描述] part01_3b6768d1cfc17b2b0ce406d2e0fcc1c17abde5aa03d82c4725da62fee3f261e0.jpg

Scatter plot with blue dots on a white background, showing a strong negative linear relationship: values are high on the upper-left and low on the lower-right. No title, axis labels, legend, or OCR text are visible besides tick labels. The x-axis has ticks at **−2, 0, 2**; the y-axis has ticks at **−10, −5, 0, 5, 10, 15**. The points span roughly x ≈ −3.5 to 3.5 and y ≈ −10 to 18, with noticeable spread around the downward trend. Technically, it illustrates negative correlation/covariation, useful for discussing scatterplots, trend direction, and linear association.

注意，features中的每一行都包含一个二维数据样本，1abels中的每一行都包含一维标签值（一个标量)。





通过生成第二个特征features[:，1]和1abels的散点图，可以直观观察到两者之间的线性关系。





3.2.2 读取数据集

回想一下，训练模型时要对数据集进行遍历，每次抽取一小批量样本，并使用它们来更新我们的模型。由于这个过程是训练机器学习算法的基础，所以有必要定义一个函数，该函数能打乱数据集中的样本并以小批量方式获取数据。

在下面的代码中，我们定义一个data\_iter函数，该函数接收批量大小、特征矩阵和标签向量作为输入，生成大小为batch\_size的小批量。每个小批量包含一组特征和标签。

通常，我们利用GPU并行运算的优势，处理合理大小的“小批量”。每个样本都可以并行地进行模型计算，且每个样本损失函数的梯度也可以被并行计算。GPU可以在处理几百个样本时，所花费的时间不比处理一个样

---

## 第 115 页

本时多太多。

我们直观感受一下小批量运算：读取第一个小批量数据样本并打印。每个批量的特征维度显示批量大小和输入特征数。同样的，批量的标签形状与batch\_size相等。



当我们运行迭代时，我们会连续地获得不同的小批量，直至遍历完整个数据集。上面实现的迭代对教学来说很好，但它的执行效率很低，可能会在实际问题上陷入麻烦。例如，它要求我们将所有数据加载到内存中，并执行大量的随机内存访问。在深度学习框架中实现的内置迭代器效率要高得多，它可以处理存储在文件中的数据和数据流提供的数据。

---

## 第 116 页

3.2.3 初始化模型参数

在我们开始用小批量随机梯度下降优化我们的模型参数之前，我们需要先有一些参数。在下面的代码中，我们通过从均值为0、标准差为0.01的正态分布中采样随机数来初始化权重，并将偏置初始化为0。

在初始化参数之后，我们的任务是更新这些参数，直到这些参数足够拟合我们的数据。每次更新都需要计算损失函数关于模型参数的梯度。有了这个梯度，我们就可以向减小损失的方向更新每个参数。因为手动计算梯度很枯燥而且容易出错，所以没有人会手动计算梯度。我们使用2.5节中引入的自动微分来计算梯度。

3.2.4 定义模型

接下来，我们必须定义模型，将模型的输入和参数同模型的输出关联起来。回想一下，要计算线性模型的输出，我们只需计算输入特征X和模型权重w的矩阵-向量乘法后加上偏置b。注意，上面的Xw是一个向量，而6是一个标量。回想一下2.1.3节中描述的广播机制：当我们用一个向量加一个标量时，标量会被加到向量的每个分量上。

3.2.5 定义损失函数

因为需要计算损失函数的梯度，所以我们应该先定义损失函数。这里我们使用3.1节中描述的平方损失函数。  
在实现中，我们需要将真实值y的形状转换为和预测值y\_hat的形状相同。

3.2.6 定义优化算法

正如我们在3.1节中讨论的，线性回归有解析解。尽管线性回归有解析解，但本书中的其他模型却没有。这里我们介绍小批量随机梯度下降。

在每一步中，使用从数据集中随机抽取的一个小批量，然后根据参数计算损失的梯度。接下来，朝着减少损失的方向更新我们的参数。下面的函数实现小批量随机梯度下降更新。该函数接受模型参数集合、学习速率和批量大小作为输入。每一步更新的大小由学习速率1r决定。因为我们计算的损失是一个批量样本的总和，所以我们用批量大小(batch\_size）来规范化步长，这样步长大小就不会取决于我们对批量大小的选择。

---

## 第 117 页

3.2.7 训练

现在我们已经准备好了模型训练所有需要的要素，可以实现主要的训练过程部分了。理解这段代码至关重要。因为从事深度学习后，相同的训练过程几乎一遍又一遍地出现。在每次迭代中，我们读取一小批量训练样本，并通过我们的模型来获得一组预测。计算完损失后，我们开始反向传播，存储每个参数的梯度。最后，我们调用优化算法sgd来更新模型参数。

概括一下，我们将执行以下循环：

· 初始化参数

·重复以下训练，直到完成

在每个迭代周期（epoch）中，我们使用data\_iter函数遍历整个数据集，并将训练数据集中所有样本都使用一次(假设样本数能够被批量大小整除)。这里的迭代周期个数num\_epochs和学习率1r都是超参数，分别设为3和0.03。设置超参数很棘手，需要通过反复试验进行调整。我们现在忽略这些细节，以后会在11节中详细介绍。

---

## 第 118 页

因为我们使用的是自己合成的数据集，所以我们知道真正的参数是什么。因此，我们可以通过比较真实参数和通过训练学到的参数来评估训练的成功程度。事实上，真实参数和通过训练学到的参数确实非常接近。

注意，我们不应该想当然地认为我们能够完美地求解参数。在机器学习中，我们通常不太关心恢复真正的参数，而更关心如何高度准确预测参数。幸运的是，即使是在复杂的优化问题上，随机梯度下降通常也能找到非常好的解。其中一个原因是，在深度网络中存在许多参数组合能够实现高度精确的预测。

小结

·我们学习了深度网络是如何实现和优化的。在这一过程中只使用张量和自动微分，不需要定义层或复杂的优化器。

·这一节只触及到了表面知识。在下面的部分中，我们将基于刚刚介绍的概念描述其他模型，并学习如何更简洁地实现其他模型。

练习

1. 如果我们将权重初始化为零，会发生什么。算法仍然有效吗？

2.

如果我们将权重初始化为零，会发生什么。算法仍然有效吗？

2. 假设试图为电压和电流的关系建立一个模型。自动微分可以用来学习模型的参数吗?

3. 能基于普朗克定律48使用光谱能量密度来确定物体的温度吗？

4. 计算二阶导数时可能会遇到什么问题？这些问题可以如何解决？

5. 为什么在squared\_loss函数中需要使用reshape函数?

6. 尝试使用不同的学习率，观察损失函数值下降的快慢。

7. 如果样本个数不能被批量大小整除，data\_iter函数的行为会有什么变化?

Discussions⁴9

48 https://en.wikipedia.org/wiki/Planck%27s\_law

49 https://discuss.d2l.ai/t/1778

---

## 第 119 页

3.3 线性回归的简洁实现

在过去的几年里，出于对深度学习强烈的兴趣，许多公司、学者和业余爱好者开发了各种成熟的开源框架。这些框架可以自动化基于梯度的学习算法中重复性的工作。在3.2节中，我们只运用了：（1）通过张量来进行数据存储和线性代数；（2）通过自动微分来计算梯度。实际上，由于数据迭代器、损失函数、优化器和神经网络层很常用，现代深度学习库也为我们实现了这些组件。

本节将介绍如何通过使用深度学习框架来简洁地实现3.2节中的线性回归模型。

3.3.1 生成数据集

与3.2节中类似，我们首先生成数据集。

3.3.2 读取数据集

我们可以调用框架中现有的API来读取数据。我们将features和1abels作为API的参数传递，并通过数据迭代器指定batch\_size。此外，布尔值is\_train表示是否希望数据迭代器对象在每个迭代周期内打乱数据。





使用data\_iter的方式与我们在3.2节中使用data\_iter函数的方式相同。为了验证是否正常工作，让我们读取并打印第一个小批量样本。与3.2节不同，这里我们使用iter构造Python迭代器，并使用next从迭代器中获取第一项。

---

## 第 120 页

3.3.3 定义模型

当我们在3.2节中实现线性回归时，我们明确定义了模型参数变量，并编写了计算的代码，这样通过基本的线性代数运算得到输出。但是，如果模型变得更加复杂，且当我们几乎每天都需要实现模型时，自然会想简化这个过程。这种情况类似于为自己的博客从零开始编写网页。做一两次是有益的，但如果每个新博客就需要工程师花一个月的时间重新开始编写网页，那并不高效。

对于标准深度学习模型，我们可以使用框架的预定义好的层。这使我们只需关注使用哪些层来构造模型，而不必关注层的实现细节。我们首先定义一个模型变量net，它是一个Sequential类的实例。Sequential类将多个层串联在一起。

我们首先定义一个模型变量net，它是一个Sequential类的实例。Sequential类将多个层串联在一起。当给定输入数据时，Sequential实例将数据传入到第一层，然后将第一层的输出作为第二层的输入，以此类推。在下面的例子中，我们的模型只包含一个层，因此实际上不需要Sequential。但是由于以后几乎所有的模型都是多层的，在这里使用Sequential会让你熟悉“标准的流水线”。

回顾图3.1.2中的单层网络架构，这一单层被称为全连接层(fully-connected layer)，因为它的每一个输入都通过矩阵-向量乘法得到它的每个输出。

在PyTorch中，全连接层在Linear类中定义。值得注意的是，我们将两个参数传递到nn.Linear中。

在PyTorch中，全连接层在Linear类中定义。值得注意的是，我们将两个参数传递到nn.Linear中。第一个指定输入特征形状，即2，第二个指定输出特征形状，输出特征形状为单个标量，因此为1。

\# nn是神经网络的缩写from torch import nn

(continues on next page)

---

## 第 121 页

3.3.4 初始化模型参数

在使用net之前，我们需要初始化模型参数。如在线性回归模型中的权重和偏置。深度学习框架通常有预定义的方法来初始化参数。在这里，我们指定每个权重参数应该从均值为0、标准差为0.01的正态分布中随机采样，偏置参数将初始化为零。

正如我们在构造nn.Linear时指定输入和输出尺寸一样，现在我们能直接访问参数以设定它们的初始值。我们通过net[0]选择网络中的第一个图层，然后使用weight.data和bias.data方法访问参数。我们还可以使用替换方法normal\_和fill\_来重写参数值。





3.3.5 定义损失函数

计算均方误差使用的是MSELoss类，也称为平方L₂范数。默认情况下，它返回所有样本损失的平均值。

3.3.6 定义优化算法

小批量随机梯度下降算法是一种优化神经网络的标准工具，PyTorch在optim模块中实现了该算法的许多变种。当我们实例化一个SGD实例时，我们要指定优化的参数（可通过net.parameters()从我们的模型中获得)以及优化算法所需的超参数字典。小批量随机梯度下降只需要设置1r值，这里设置为0.03。

---

## 第 122 页

3.3.7 训练

通过深度学习框架的高级API来实现我们的模型只需要相对较少的代码。我们不必单独分配参数、不必定义我们的损失函数，也不必手动实现小批量随机梯度下降。当我们需要更复杂的模型时，高级API的优势将大大增加。当我们有了所有的基本组件，训练过程代码与我们从零开始实现时所做的非常相似。

回顾一下：在每个迭代周期里，我们将完整遍历一次数据集(train\_data)，不停地从中获取一个小批量的输入和相应的标签。对于每一个小批量，我们会进行以下步骤：

· 通过调用net(X)生成预测并计算损失1(前向传播)。

· 通过进行反向传播来计算梯度。

· 通过调用优化器来更新模型参数。

· 通过进行反向传播来计算梯度。

· 通过调用优化器来更新模型参数。

为了更好的衡量训练效果，我们计算每个迭代周期后的损失，并打印它来监控训练过程。





下面我们比较生成数据集的真实参数和通过有限数据训练获得的模型参数。要访问参数，我们首先从net访问所需的层，然后读取该层的权重和偏置。正如在从零开始实现中一样，我们估计得到的参数与生成数据的真实参数非常接近。

---

## 第 123 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
l ( y , y ^ { \prime } ) = \left\{ \begin{array} { l l } { \displaystyle | y - y ^ { \prime } | - \frac { \sigma } { 2 } } & { \mathrm { ~ i f ~ } | y - y ^ { \prime } | > \sigma } \\
 { \frac { 1 } { 2 \sigma } ( y - y ^ { \prime } ) ^ { 2 } } & { \mathrm { ~ \AE ~ } \mathbf { \overrightarrow { E } } ^ { \prime } | \mathbf { \overrightarrow { H } } \mathbf { \overrightarrow { M } } } \end{array} \right.\tag{3.3.1}
$$

小结

• 我们可以使用PyTorch的高级API更简洁地实现模型。

·在PyTorch中，data模块提供了数据处理工具，nn模块定义了大量的神经网络层和常见损失函数。

·我们可以通过\_结尾的方法将参数替换，从而初始化参数。

练习

1. 如果将小批量的总损失替换为小批量损失的平均值，需要如何更改学习率？

2.

如果将小批量的总损失替换为小批量损失的平均值，需要如何更改学习率？

2. 查看深度学习框架文档，它们提供了哪些损失函数和初始化方法？用Huber损失代替原损失，即

$$
l ( y , y ^ { \prime } ) = \left\{ \begin{array} { l l } { \displaystyle | y - y ^ { \prime } | - \frac { \sigma } { 2 } } & { \mathrm { ~ i f ~ } | y - y ^ { \prime } | > \sigma } \\
 { \frac { 1 } { 2 \sigma } ( y - y ^ { \prime } ) ^ { 2 } } & { \mathrm { ~ \AE ~ } \mathbf { \overrightarrow { E } } ^ { \prime } | \mathbf { \overrightarrow { H } } \mathbf { \overrightarrow { M } } } \end{array} \right.\tag{3.3.1}
$$

3. 如何访问线性回归的梯度?

如何访问线性回归的梯度?

Discussions⁵0

3.4 softmax回归

在3.1节中我们介绍了线性回归。随后，在3.2节中我们从头实现线性回归。然后，在3.3节中我们使用深度学习框架的高级API简洁实现线性回归。

回归可以用于预测多少的问题。比如预测房屋被售出价格，或者棒球队可能获得的胜场数，又或者患者住院的天数。

事实上，我们也对分类问题感兴趣：不是问“多少”，而是问“哪一个”：

· 某个电子邮件是否属于垃圾邮件文件夹?

· 某个用户可能注册或不注册订阅服务？

·某个图像描绘的是驴、狗、猫、还是鸡？

·某人接下来最有可能看哪部电影？

通常，机器学习实践者用分类这个词来描述两个有微妙差别的问题：1.我们只对样本的“硬性”类别感兴趣即属于哪个类别；2.我们希望得到“软性”类别，即得到属于每个类别的概率。这两者的界限往往很模糊。其中的一个原因是：即使我们只关心硬类别，我们仍然使用软类别的模型。

50 https://discuss.d21.ai/t/1781

---

## 第 124 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图3.4.1: softmax回归是一种单层神经网络
Context: 我们可以用神经网络图图3.4.1来描述这个计算过程。与线性回归一样，softmax回归也是一个单层神经网络。  
由于计算每个输出 $\mathsf { I o } _ { 1 }$ 、 $o _ { 2 }$ 和 $o _ { 3 }$ 取决于所有输 $\lambda x _ { 1 } , \ x _ { 2 } ,

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y \in \{ ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) , ( 0 , 0 , 1 ) \} .\tag{3.4.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { o _ { 1 } = x _ { 1 } w _ { 1 1 } + x _ { 2 } w _ { 1 2 } + x _ { 3 } w _ { 1 3 } + x _ { 4 } w _ { 1 4 } + b _ { 1 } , } \\
 & { o _ { 2 } = x _ { 1 } w _ { 2 1 } + x _ { 2 } w _ { 2 2 } + x _ { 3 } w _ { 2 3 } + x _ { 4 } w _ { 2 4 } + b _ { 2 } ,

\ x _ { 2 } , \ x _ { 3 }$ 和 $\lceil x _ { 4 }$ ，所以softmax回归的输出层也是全连接层。 为了更简洁地表达模型，我们仍然使用线性代数符号。通过向量形式表达为 $\mathbf { 0 } = \mathbf { W } \mathbf { X } + \mathbf { b }$ ，这是一种更适合数学和编写代码的形式。由此，我们已经将所有权重放到一个3×4矩阵中。对于给定数据样本的特征x，我们的输出是由权重与输入特征进行矩阵-向量乘法再加上偏置b得到的。

} \\
 & { o _ { 3 } = x _ { 1 } w _ { 3 1 } + x _ { 2 } w _ { 3 2 } + x _ { 3 } w _ { 3 3 } + x _ { 4 } w _ { 3 4 } + b _ { 3 } . } \end{array}\tag{3.4.2}
$$

3.4.1 分类问题

我们从一个图像分类问题开始。假设每次输入是一个2×2的灰度图像。我们可以用一个标量表示每个像素值，每个图像对应四个特征 $x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 \circ }$ 此外，假设每个图像属于类别“猫”“鸡”和“狗”中的一个。

接下来，我们要选择如何表示标签。我们有两个明显的选择：最直接的想法是选择 $\prime \in \{ 1 , 2 , 3 \}$ ，其中整数分别代表{狗，猫，鸡}。这是在计算机上存储此类信息的有效方法。如果类别间有一些自然顺序，比如说我们试图预测{婴儿，儿童，青少年，青年人，中年人，老年人}，那么将这个问题转变为回归问题，并且保留这种格式是有意义的。

但是一般的分类问题并不与类别之间的自然顺序有关。幸运的是，统计学家很早以前就发明了一种表示分类数据的简单方法：独热编码（one-hot encoding)。独热编码是一个向量，它的分量和类别一样多。类别对应的分量设置为1，其他所有分量设置为0。在我们的例子中，标签y将是一个三维向量，其中(1,0,0)对应于“猫”、(0,1,0)对应于“鸡”、(0,0,1)对应于“狗”：

$$
y \in \{ ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) , ( 0 , 0 , 1 ) \} .\tag{3.4.1}
$$

3.4.2 网络架构

为了估计所有可能类别的条件概率，我们需要一个有多个输出的模型，每个类别对应一个输出。

4.2 网络架构

为了估计所有可能类别的条件概率，我们需要一个有多个输出的模型，每个类别对应一个输出。为了解决线性模型的分类问题，我们需要和输出一样多的仿射函数(affinefunction)。每个输出对应于它自己的仿射函数。在我们的例子中，由于我们有4个特征和3个可能的输出类别，我们将需要12个标量来表示权重（带下标的ω)，3个标量来表示偏置(带下标的b)。下面我们为每个输入计算三个未规范化的预测 $\mathrm { ( l o g i t ) } \colon o _ { 1 } , \phantom { } o _ { 2 } \ddag \mathrm { H } o _ { 3 } \mathrm { ,

\phantom { } o _ { 2 } \ddag \mathrm { H } o _ { 3 } \mathrm { , }$

$$
\begin{array} { r l } & { o _ { 1 } = x _ { 1 } w _ { 1 1 } + x _ { 2 } w _ { 1 2 } + x _ { 3 } w _ { 1 3 } + x _ { 4 } w _ { 1 4 } + b _ { 1 } , } \\
 & { o _ { 2 } = x _ { 1 } w _ { 2 1 } + x _ { 2 } w _ { 2 2 } + x _ { 3 } w _ { 2 3 } + x _ { 4 } w _ { 2 4 } + b _ { 2 } , } \\
 & { o _ { 3 } = x _ { 1 } w _ { 3 1 } + x _ { 2 } w _ { 3 2 } + x _ { 3 } w _ { 3 3 } + x _ { 4 } w _ { 3 4 } + b _ { 3 } . } \end{array}\tag{3.4.

} \end{array}\tag{3.4.2}
$$

我们可以用神经网络图图3.4.1来描述这个计算过程。与线性回归一样，softmax回归也是一个单层神经网络。  
由于计算每个输出 $\mathsf { I o } _ { 1 }$ 、 $o _ { 2 }$ 和 $o _ { 3 }$ 取决于所有输 $\lambda x _ { 1 } , \ x _ { 2 } , \ x _ { 3 }$ 和 $\lceil x _ { 4 }$ ，所以softmax回归的输出层也是全连接层。

图3.4.1: softmax回归是一种单层神经网络

为了更简洁地表达模型，我们仍然使用线性代数符号。通过向量形式表达为 $\mathbf { 0 } = \mathbf { W } \mathbf { X } + \mathbf { b }$ ，这是一种更适合数学和编写代码的形式。由此，我们已经将所有权重放到一个3×4矩阵中。

由此，我们已经将所有权重放到一个3×4矩阵中。对于给定数据样本的特征x，我们的输出是由权重与输入特征进行矩阵-向量乘法再加上偏置b得到的。

---

## 第 125 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\hat { \mathbf { y } } = \mathrm { s o f t m a x } ( \mathbf { o } ) \quad \not \equiv \Psi \quad \hat { y } _ { j } = \frac { \exp ( o _ { j } ) } { \sum _ { k } \exp ( o _ { k } ) }\tag{3.4.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { a r g m a x } _ { j } { \hat { y } } _ { j } = \operatorname { a r g m a x } _ { j } o _ { j } .\tag{3.4.4}
$$

3.4.3 全连接层的参数开销

正如我们将在后续章节中看到的，在深度学习中，全连接层无处不在。然而，顾名思义，全连接层是“完全”连接的，可能有很多可学习的参数。具体来说，对于任何具有d个输入和q个输出的全连接层，参数开销为 $\mathcal { O } ( d q )$ 这个数字在实践中可能高得令人望而却步。幸运的是，将d个输入转换为 $\jmath _ { q } .$ 个输出的成本可以减少到 $\begin{array} { r } { \mathcal { O } ( \frac { d q } { n } ) } \end{array}$ ，其中超参数 $\tan$ 可以由我们灵活指定，以在实际应用中平衡参数节约和模型有效性(Zhang et al., 2021)。

3.4.4 softmax运算

现在我们将优化参数以最大化观测数据的概率。

, 2021)。

3.4.4 softmax运算

现在我们将优化参数以最大化观测数据的概率。为了得到预测结果，我们将设置一个阈值，如选择具有最大概率的标签。

我们希望模型的输出 $\hat { y } _ { j }$ 可以视为属于类j的概率，然后选择具有最大输出值的类别 $\mathsf { a r g m a x } _ { j } y _ { j }$ 作为我们的预测。例如，如果y1、 $\hat { y } _ { 2 }$ 和 $\hat { y } _ { 3 }$ 分别为0.1、0.8和0.1，那么我们预测的类别是2，在我们的例子中代表“鸡”。

然而我们能否将未规范化的预测o直接视作我们感兴趣的输出呢？答案是否定的。因为将线性层的输出直接视为概率时存在一些问题：一方面，我们没有限制这些输出数字的总和为1。

答案是否定的。因为将线性层的输出直接视为概率时存在一些问题：一方面，我们没有限制这些输出数字的总和为1。另一方面，根据输入的不同，它们可以为负值。这些违反了2.6节中所说的概率基本公理。

要将输出视为概率，我们必须保证在任何数据上的输出都是非负的且总和为1。此外，我们需要一个训练的目标函数，来激励模型精准地估计概率。例如，在分类器输出0.5的所有样本中，我们希望这些样本是刚好有一半实际上属于预测的类别。这个属性叫做校准（calibration)。

这个属性叫做校准（calibration)。

社会科学家邓肯·卢斯于1959年在选择模型（choicemodel）的理论基础上发明的softmax函数正是这样做的：softmax函数能够将未规范化的预测变换为非负数并且总和为1，同时让模型保持可导的性质。为了完成这一目标，我们首先对每个未规范化的预测求幂，这样可以确保输出非负。为了确保最终输出的概率值总和为1，我们再让每个求幂后的结果除以它们的总和。如下式：

$$
\hat { \mathbf { y } } = \mathrm { s o f t m a x } ( \mathbf { o } ) \quad \not \equiv \Psi \quad \hat { y } _ { j } = \frac { \exp ( o _ { j } ) } { \sum _ { k } \exp ( o _ { k } ) }\tag{3.4.

4.3}
$$

这里，对于所有的 $\mathrm { \ J } j$ 总有 $0 \leq \hat { y } _ { j } \leq 1 \mathrm { _ c }$ 因此，可以视为一个正确的概率分布。softmax运算不会改变未规范化的预测 ${ \bf | o , \bar { \Lambda } ^ { \prime } }$ 之间的大小次序，只会确定分配给每个类别的概率。因此，在预测过程中，我们仍然可以用下式来选择最有可能的类别。

$$
\operatorname { a r g m a x } _ { j } { \hat { y } } _ { j } = \operatorname { a r g m a x } _ { j } o _ { j } .\tag{3.4.4}
$$

尽管softmax是一个非线性函数，但softmax回归的输出仍然由输入特征的仿射变换决定。因此，softmax回归是一个线性模型(linear model)。

---

## 第 126 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
l ( \mathbf { y } , \hat { \mathbf { y } } ) = - \sum _ { j = 1 } ^ { q } y _ { j } \log \hat { y } _ { j } .\tag{3.4.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( \mathbf { Y } \mid \mathbf { X } ) = \prod _ { i = 1 } ^ { n } P ( \mathbf { y } ^ { ( i ) } \mid \mathbf { x } ^ { ( i ) } ) .\tag{3.4.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \log P ( \mathbf { Y } \mid \mathbf { X } ) = \sum _ { i = 1 } ^ { n } - \log P ( \mathbf { y } ^ { ( i ) } \mid \mathbf { x } ^ { ( i ) } ) = \sum _ { i = 1 } ^ { n } l ( \mathbf { y } ^ { ( i ) } , { \hat { \mathbf { y } } } ^ { ( i ) } ) ,\tag{3.4.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \bf 0 } = { \bf X } { \bf W } + { \bf b } } , } \\
 { { \hat { \bf Y } = \mathrm { s o f t m a x } ( { \bf 0 } ) } . } \end{array}\tag{3.4.5}
$$

3.4.5 小批量样本的矢量化

为了提高计算效率并且充分利用GPU，我们通常会对小批量样本的数据执行矢量计算。假设我们读取了一个批量的样本X，其中特征维度（输入数量）为 $^ { \cdot } d ,$ 批量大小为 $\scriptstyle { n _ { 0 } }$ 此外，假设我们在输出中有 $\dot { \mathbf { \zeta } } _ { q ^ { \prime } }$ 个类别。

那么小批量样本的特征为X $\mathbf { \Psi } _ { \cdot } \in \mathbb { R } ^ { n \times d }$ ，权重为 $\mathbf { W } \in \mathbb { R } ^ { d \times q }$ ，偏置为 $ { \mathbf { b } } \in \mathbb { R } ^ { 1 \times q } \circ$ softmax回归的矢量计算表达式为：

$$
\begin{array} { l } { { \displaystyle { \bf 0 } = { \bf X } { \bf W } + { \bf b } } , } \\
 { { \hat { \bf Y } = \mathrm { s o f t m a x } ( { \bf 0 } ) } . } \end{array}\tag{3.4.5}
$$

相对于一次处理一个样本，小批量样本的矢量化加快了XW的矩阵-向量乘法。

4.5}
$$

相对于一次处理一个样本，小批量样本的矢量化加快了XW的矩阵-向量乘法。由于X中的每一行代表一个数据样本，那么softmax运算可以按行（rowwise）执行：对于o的每一行，我们先对所有项进行幂运算，然后通过求和对它们进行标准化。在(3.4.5)中，XW+b的求和会使用广播机制，小批量的未规范化预测0和输出概率Y都是形状为 $| n \times$ q的矩阵。

3.4.6 损失函数

接下来，我们需要一个损失函数来度量预测的效果。我们将使用最大似然估计，这与在线性回归(3.1.3节)中的方法相同。

对数似然

softmax函数给出了一个向量y，我们可以将其视为“对给定任意输入x的每个类的条件概率”。

3节)中的方法相同。

对数似然

softmax函数给出了一个向量y，我们可以将其视为“对给定任意输入x的每个类的条件概率”。例如， $\hat { y } _ { 1 } { = } P ( y =$ 猫 $| { \textbf { x } } ) _ { \mathtt { c } }$ 假设整个数据集 $\{ \mathbf { X } , \mathbf { Y } \}$ 具有n个样本，其中索引i的样本由特征向量 $\mathbf { \dot { x } } ^ { ( i ) }$ 和独热标签向量 $\mathbf { \cdot y } ^ { ( i ) }$ 组成。我们可以将估计值与实际值进行比较：

$$
P ( \mathbf { Y } \mid \mathbf { X } ) = \prod _ { i = 1 } ^ { n } P ( \mathbf { y } ^ { ( i ) } \mid \mathbf { x } ^ { ( i ) } ) .\tag{3.4.

\tag{3.4.6}
$$

根据最大似然估计，我们最大化 $P ( \mathbf { Y } \mid \mathbf { X } )$ ，相当于最小化负对数似然：

$$
- \log P ( \mathbf { Y } \mid \mathbf { X } ) = \sum _ { i = 1 } ^ { n } - \log P ( \mathbf { y } ^ { ( i ) } \mid \mathbf { x } ^ { ( i ) } ) = \sum _ { i = 1 } ^ { n } l ( \mathbf { y } ^ { ( i ) } , { \hat { \mathbf { y } } } ^ { ( i ) } ) ,\tag{3.4.7}
$$

其中，对于任何标签y和模型预测y，损失函数为：

$$
l ( \mathbf { y } , \hat { \mathbf { y } } ) = - \sum _ { j = 1 } ^ { q } y _ { j } \log \hat { y } _ { j } .\tag{3.4.8}
$$

在本节稍后的内容会讲到，(3.4.

\tag{3.4.8}
$$

在本节稍后的内容会讲到，(3.4.8)中的损失函数通常被称为交叉熵损失(cross-entropyloss)。由于y是一个长度为q的独热编码向量，所以除了一个项以外的所有项j都消失 $\scriptstyle { \overrightarrow { \Gamma } } _ { \circ }$ 由于所有 $\hat { y } _ { j }$ 都是预测的概率，所以它们的对数永远不会大于0。因此，如果正确地预测实际标签，即如果实际标签 $P ( \mathbf { y } \mid \mathbf { x } ) = 1$ ，则损失函数不能进一步最小化。注意，这往往是不可能的。例如，数据集中可能存在标签噪声（比如某些样本可能被误标)，或输入特征没有足够的信息来完美地对每一个样本分类。

---

## 第 127 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\partial _ { o _ { j } } l ( { \bf y } , \hat { { \bf y } } ) = \frac { \exp ( o _ { j } ) } { \sum _ { k = 1 } ^ { q } \exp ( o _ { k } ) } - y _ { j } = \mathrm { s o f t m a x } ( { \bf 0 } ) _ { j } - y _ { j } .\tag{3.4.10}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
H [ P ] = \sum _ { j } - P ( j ) \log P ( j ) .\tag{3.4.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { l ( { \bf y } , { \hat { \bf y } } ) = - \sum _ { j = 1 } ^ { q } y _ { j } \log \frac { { \exp ( { { \boldsymbol \sigma } _ { j } } ) } } { \sum _ { k = 1 } ^ { q } \exp ( { { \boldsymbol \sigma } _ { k } } ) } } } \ ~ } \\ { { \displaystyle ~ = \sum _ { j = 1 } ^ { q } y _ { j } \log \sum _ { k = 1 } ^ { q } \exp ( { { \boldsymbol \sigma } _ { k } } ) - \sum _ { j = 1 } ^ { q } y _ { j } \sigma _ { j } } \ ~ } \\ { { \displaystyle ~ = \log \sum _ { k

由于softmax和相关的损失函数很常见，因此我们需要更好地理解它的计算方式。将(3.4.3)代入损失(3.4.8)中。利用softmax的定义，我们得到：

$$
\begin{array} { l } { { \displaystyle { l ( { \bf y } ,

3)代入损失(3.4.8)中。利用softmax的定义，我们得到：

$$
\begin{array} { l } { { \displaystyle { l ( { \bf y } , { \hat { \bf y } } ) = - \sum _ { j = 1 } ^ { q } y _ { j } \log \frac { { \exp ( { { \boldsymbol \sigma } _ { j } } ) } } { \sum _ { k = 1 } ^ { q } \exp ( { { \boldsymbol \sigma } _ { k } } ) } } } \ ~ } \\
 { { \displaystyle ~ = \sum _ { j = 1 } ^ { q } y _ { j } \log \sum _ { k = 1 } ^ { q } \exp ( { { \boldsymbol \sigma } _ { k } } ) - \sum _ { j = 1 } ^ { q } y _ { j } \sigma _ { j } } \ ~ } \\
 { { \displaystyle ~ = \log \sum _ { k = 1 } ^ { q } \exp ( { { \boldsymbol \sigma } _ { k } } ) - \sum _ { j = 1 } ^ { q } y _ { j } \sigma _ { j } } . }

} \end{array}\tag{3.4.9}
$$

考虑相对于任何未规范化的预测 $| o _ { j } |$ 的导数，我们得到：

$$
\partial _ { o _ { j } } l ( { \bf y } , \hat { { \bf y } } ) = \frac { \exp ( o _ { j } ) } { \sum _ { k = 1 } ^ { q } \exp ( o _ { k } ) } - y _ { j } = \mathrm { s o f t m a x } ( { \bf 0 } ) _ { j } - y _ { j } .\tag{3.4.10}
$$

换句话说，导数是我们softmax模型分配的概率与实际发生的情况（由独热标签向量表示）之间的差异。从这个意义上讲，这与我们在回归中看到的非常相似，其中梯度是观测值 $\mathrm { i } y$ 和估计值y之间的差异。

这不是巧合，在任何指数族分布模型中(参见本书附录中关于数学分布的一节51)，对数似然的梯度正是由此得出的。这使梯度计算在实践中变得容易很多。

交叉熵损失

现在让我们考虑整个结果分布的情况，即观察到的不仅仅是一个结果。对于标签y，我们可以使用与以前相同的表示形式。唯一的区别是，我们现在用一个概率向量表示，如(0.1,0.2,0.7)，而不是仅包含二元项的向量(0,0,1)。我们使用(3.4.8)来定义损失l，它是所有标签分布的预期损失值。此损失称为交叉熵损失(cross-entropyloss)，它是分类问题最常用的损失之一。本节我们将通过介绍信息论基础来理解交叉熵损失。

本节我们将通过介绍信息论基础来理解交叉熵损失。如果想了解更多信息论的细节，请进一步参考本书附录中关于信息论的一节52。

3.4.7 信息论基础

信息论（informationtheory）涉及编码、解码、发送以及尽可能简洁地处理信息或数据。

熵

信息论的核心思想是量化数据中的信息内容。在信息论中，该数值被称为分布P的熵(entropy)。可以通过以下方程得到：

$$
H [ P ] = \sum _ { j } - P ( j ) \log P ( j ) .\tag{3.4.11}
$$

信息论的基本定理之一指出，为了对从分布p中随机抽取的数据进行编码，我们至少需要 $H [ P ]$ “纳特(nat)”对其进行编码。

“纳特”相当于比特(bit)，但是对数底为e而不是 $2 _ { \circ }$ 因此，一个纳特是 $\begin{array} { r } { \frac { 1 } { \log ( 2 ) } \approx 1 } \end{array}$ .44比特。

51https://d2l.ai/chapter\_appendix-mathematics-for-deep-learning/distributions.html

52 https://d2l.ai/chapter\_appendix-mathematics-for-deep-learning/information-theory.html

---

## 第 128 页

信息量

压缩与预测有什么关系呢？想象一下，我们有一个要压缩的数据流。如果我们很容易预测下一个数据，那么这个数据就很容易压缩。为什么呢？举一个极端的例子，假如数据流中的每个数据完全相同，这会是一个非常无聊的数据流。由于它们总是相同的，我们总是知道下一个数据是什么。所以，为了传递数据流的内容，我们不必传输任何信息。也就是说，“下一个数据是 $\mathbf { \nabla \cdot x } \mathbf { \vec { x } } ^ { \mathbf { \vec { , } \vec { , } \vec { } \vec { } } }$ 这个事件毫无信息量。

但是，如果我们不能完全预测每一个事件，那么我们有时可能会感到“惊异”。

但是，如果我们不能完全预测每一个事件，那么我们有时可能会感到“惊异”。克劳德·香农决定用信息量1 $\begin{array} { r } { \begin{array} { r } { 0 \mathrm { g } \frac { 1 } { P ( j ) } = - \log P ( j ) } \end{array} } \end{array}$ 来量化这种惊异程度。在观察一个事件j时，并赋予它（主观）概率 $P ( j )$ 。当我们赋予一个事件较低的概率时，我们的惊异会更大，该事件的信息量也就更大。在(3.4.11)中定义的熵，是当分配的概率真正匹配数据生成过程时的信息量的期望。

重新审视交叉熵

如果把熵 $H ( P )$ 想象为“知道真实概率的人所经历的惊异程度”，那么什么是交叉熵？交叉熵从 $P \not \exists \ !

交叉熵从 $P \not \exists \ ! \boldsymbol { \mathrm { l } } Q$ ，记为 $H ( P , Q )$ 。我们可以把交叉熵想象为“主观概率为Q的观察者在看到根据概率P生成的数据时的预期惊异”。当 $P = Q$ 时，交叉熵达到最低。在这种情况下，从P到Q的交叉熵是 $H ( P , P ) = H ( P )$ o

简而言之，我们可以从两方面来考虑交叉熵分类目标：（i）最大化观测数据的似然；（ii）最小化传达标签所需的惊异。

3.4.8 模型预测和评估

在训练softmax回归模型后，给出任何样本特征，我们可以预测每个输出类别的概率。通常我们使用预测概率最高的类别作为输出类别。如果预测与实际类别（标签）一致，则预测是正确的。

通常我们使用预测概率最高的类别作为输出类别。如果预测与实际类别（标签）一致，则预测是正确的。在接下来的实验中，我们将使用精度（accuracy）来评估模型的性能。精度等于正确预测数与预测总数之间的比率。

小结

• softmax运算获取一个向量并将其映射为概率。

• softmax回归适用于分类问题，它使用了softmax运算中输出类别的概率分布。

· 交叉熵是一个衡量两个概率分布之间差异的很好的度量，它测量给定模型编码数据所需的比特数。

练习

1. 我们可以更深入地探讨指数族与softmax之间的联系。

1. 计算softmax交叉熵损失l(y, )的二阶导数。

2. 计算softmax(o)给出的分布方差，并与上面计算的二阶导数匹配。

2.

计算softmax(o)给出的分布方差，并与上面计算的二阶导数匹配。

2. 假设我们有三个类发生的概率相等，即概率向量是 $\left( { \frac { 1 } { 3 } } , { \frac { 1 } { 3 } } , { \frac { 1 } { 3 } } \right)$

1. 如果我们尝试为它设计二进制代码，有什么问题？

---

## 第 129 页

2. 请设计一个更好的代码。提示：如果我们尝试编码两个独立的观察结果会发生什么？如果我们联合编码n个观测值怎么办？

3. softmax是对上面介绍的映射的误称（虽然深度学习领域中很多人都使用这个名字)。真正的softmax被$\overleftrightarrow { \pi } \times \mathcal { X } \mathcal { Y } \mathrm { R e a l S o f t M a x } ( a , b ) = \log ( \exp ( a ) + \exp ( b ) ) \mathrm { , }$

1. 证明 $\mathsf { | R e a l S o f t M a x } ( a , b ) > \mathsf { m a x } ( a , b ) .$ 0

2. 证明 $\vert \lambda ^ { - 1 } \mathrm { R e a l S o f t M a x } ( \lambda a , \lambda b ) > \mathrm { m a x } ( a , b )$ 成立，前提是 $\lambda > 0 _ { \circ }$

3.

证明对于λ → ∞，有 $\lambda ^ { - 1 } \mathrm { R e a l S o f t M a x } ( \lambda a , \lambda b ) \to \operatorname* { m a x } ( a , b ) ,$

4. soft-min会是什么样子?

5. 将其扩展到两个以上的数字。



3.5 图像分类数据集

MNIST数据集(LeCun et al.,1998)是图像分类中广泛使用的数据集之一，但作为基准数据集过于简单。我们将使用类似但更复杂的Fashion-MNIST数据集 (Xiao et al., 2017)。



3.5.1 读取数据集

我们可以通过框架中的内置函数将Fashion-MNIST数据集下载并读取到内存中。

---

## 第 130 页

Fashion-MNIST由10个类别的图像组成，每个类别由训练数据集（traindataset）中的6000张图像和测试数据集（testdataset）中的1000张图像组成。因此，训练集和测试集分别包含60000和10000张图像。测试数据集不会用于训练，只用于评估模型性能。



(60000, 10000)

每个输入图像的高度和宽度均为28像素。数据集由灰度图像组成，其通道数为1。为了简洁起见，本书将高度h像素、宽度w像素图像的形状记为h×w或（h,w)。

torch.Size([1, 28, 28])

Fashion-MNIST中包含的10个类别，分别为t-shirt（T恤)、trouser（裤子）、pullover（套衫)、dress（连衣裙)、coat(外套）、sandal(凉鞋)、shirt（衬衫)、sneaker(运动鞋）、bag（包）和ankle boot(短靴)。以下函数用于在数字标签索引及其文本名称之间进行转换。



我们现在可以创建一个函数来可视化这些样本。



(continues on next page)

---

## 第 131 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 3.5.2 读取小批量

[图像描述] part01_190da517d70657f70271763c9d20e6e1d1242bee6d9f4890571cf3b7b9d382b1.jpg

A 2×9 grid of 18 low-resolution clothing-item thumbnails, rendered as yellow-green silhouettes/edges on a dark purple background with a heatmap-like colormap. Each image has a category label above it.

Row 1 labels, left to right: “ankle boot,” “t-shirt,” “t-shirt,” “dress,” “t-shirt,” “pullover,” “sneaker,” “pullover,” “sandal.”

Row 2 labels, left to right: “sandal,” “t-shirt,” “ankle boot,” “sandal,” “sandal,” “sneaker,” “ankle boot,” “trouser,” “t-shirt.”

The thumbnails show footwear (boots, sandals, sneakers), tops (t-shirts, pullovers), a dress, and trousers. This appears to be a sample visualization from a fashion-image classification dataset such as Fashion-MNIST, illustrating labeled examples used for training or evaluating machine-learning models. Some labels may be dataset annotations; there is no other visible text or branding.

以下是训练数据集中前几个样本的图像及其相应的标签。





3.5.2 读取小批量

为了使我们在读取训练集和测试集时更容易，我们使用内置的数据迭代器，而不是从零开始创建。回顾一下，在每次迭代中，数据加载器每次都会读取一小批量数据，大小为batch\_size。通过内置数据迭代器，我们可以随机打乱了所有样本，从而无偏见地读取小批量。



我们看一下读取训练数据所需的时间。





3.5. 图像分类数据集

---

## 第 132 页

3.5.3 整合所有组件

现在我们定义load\_data\_fashion\_mnist函数，用于获取和读取Fashion-MNIST数据集。这个函数返回训练集和验证集的数据迭代器。此外，这个函数还接受一个可选参数resize，用来将图像大小调整为另一种形状。



下面，我们通过指定resize参数来测试load\_data\_fashion\_mnist函数的图像大小调整功能。

下面，我们通过指定resize参数来测试load\_data\_fashion\_mnist函数的图像大小调整功能。





我们现在已经准备好使用Fashion-MNIST数据集，便于下面的章节调用来评估各种分类算法。

小结

· Fashion-MNIST是一个服装分类数据集，由10个类别的图像组成。我们将在后续章节中使用此数据集来评估各种分类算法。

·我们将高度h像素，宽度w像素图像的形状记为h×w或 $( h , w )$ o

·数据迭代器是获得更高性能的关键组件。依靠实现良好的数据迭代器，利用高性能计算来避免减慢训练过程。

---

## 第 133 页

练习

1. 减少batch\_size（如减少到1）是否会影响读取性能?

2. 数据迭代器的性能非常重要。当前的实现足够快吗？探索各种选择来改进它。

3. 查阅框架的在线API文档。还有哪些其他数据集可用？



3.6 softmax回归的从零开始实现

就像我们从零开始实现线性回归一样,我们认为softmax回归也是重要的基础，因此应该知道实现softmax回归的细节。本节我们将使用刚刚在3.5节中引入的Fashion-MNIST数据集，并设置数据迭代器的批量大小为256。

3.6.1 初始化模型参数

和之前线性回归的例子一样，这里的每个样本都将用固定长度的向量表示。原始数据集中的每个样本都是28×28的图像。本节将展平每个图像，把它们看作长度为784的向量。在后面的章节中，我们将讨论能够利用图像空间结构的特征，但现在我们暂时只把每个像素位置看作一个特征。

回想一下，在softmax回归中，我们的输出与类别一样多。因为我们的数据集有10个类别，所以网络输出维度为10。因此，权重将构成一个784×10的矩阵，偏置将构成一个1×10的行向量。与线性回归一样，我们将使用正态分布初始化我们的权重w，偏置初始化为0。



54 https://discuss.d21.ai/t/1787

---

## 第 134 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathsf { s o f t m a x } ( \mathbf { X } ) _ { i j } = \frac { \exp ( \mathbf { X } _ { i j } ) } { \sum _ { k } \exp ( \mathbf { X } _ { i k } ) } .\tag{3.6.1}
$$

3.6.2 定义softmax操作

在实现softmax回归模型之前，我们简要回顾一下sum运算符如何沿着张量中的特定维度工作。如2.3.6节和2.3.6节所述，给定一个矩阵x，我们可以对所有元素求和（默认情况下)。也可以只求同一个轴上的元素，即同一列（轴0）或同一行（轴1)。如果x是一个形状为(2，3)的张量，我们对列进行求和，则结果将是一个具有形状(3,)的向量。当调用sum运算符时，我们可以指定保持在原始张量的轴数，而不折叠求和的维度。这将产生一个具有形状(1，3)的二维张量。

回想一下，实现softmax由三个步骤组成：

1. 对每个项求幂（使用exp);

2. 对每一行求和（小批量中每个样本是一行)，得到每个样本的规范化常数；

3. 将每一行除以其规范化常数，确保结果的和为1。

在查看代码之前，我们回顾一下这个表达式：

$$
\mathsf { s o f t m a x } ( \mathbf { X } ) _ { i j } = \frac { \exp ( \mathbf { X } _ { i j } ) } { \sum _ { k } \exp ( \mathbf { X } _ { i k } ) } .\tag{3.6.1}
$$

分母或规范化常数，有时也称为配分函数（其对数称为对数-配分函数)。该名称来自统计物理学55中一个模拟粒子群分布的方程。

正如上述代码，对于任何随机输入，我们将每个元素变成一个非负数。此外，依据概率原理，每行总和为1。



55https://en.wikipedia.org/wiki/Partition\_function\_(statistical\_mechanics)

---

## 第 135 页

注意，虽然这在数学上看起来是正确的，但我们在代码实现中有点草率。矩阵中的非常大或非常小的元素可能造成数值上溢或下溢，但我们没有采取措施来防止这点。

3.6.3 定义模型

定义softmax操作后，我们可以实现softmax回归模型。下面的代码定义了输入如何通过网络映射到输出。注意，将数据传递到模型之前，我们使用reshape函数将每张原始图像展平为向量。

3.6.4 定义损失函数

接下来，我们实现3.4节中引入的交叉熵损失函数。这可能是深度学习中最常见的损失函数，因为目前分类问题的数量远远超过回归问题的数量。

回顾一下，交叉熵采用真实标签的预测概率的负对数似然。这里我们不使用Python的for循环迭代预测（这往往是低效的)，而是通过一个运算符选择所有元素。下面，我们创建一个数据样本y\_hat，其中包含2个样本在3个类别的预测概率，以及它们对应的标签y。有了y，我们知道在第一个样本中，第一类是正确的预测；而在第二个样本中，第三类是正确的预测。然后使用y作为y\_hat中概率的索引，我们选择第一个样本中第一个类的概率和第二个样本中第三个类的概率。

现在我们只需一行代码就可以实现交叉熵损失函数。

---

## 第 136 页

3.6.5 分类精度

给定预测概率分布y\_hat，当我们必须输出硬预测（hardprediction）时，我们通常选择预测概率最高的类。许多应用都要求我们做出选择。如Gmail必须将电子邮件分类为“Primary（主要邮件）”、“Social（社交邮件)”“Updates（更新邮件)”或“Forums（论坛邮件)”。Gmail做分类时可能在内部估计概率，但最终它必须在类中选择一个。

当预测与标签分类y一致时，即是正确的。分类精度即正确预测数量与总预测数量之比。虽然直接优化精度可能很困难(因为精度的计算不可导)，但精度通常是我们最关心的性能衡量标准，我们在训练分类器时几乎总会关注它。

为了计算精度，我们执行以下操作。

为了计算精度，我们执行以下操作。首先，如果y\_hat是矩阵，那么假定第二个维度存储每个类的预测分数。我们使用argmax获得每行中最大元素的索引来获得预测类别。然后我们将预测类别与真实y元素进行比较。由于等式运算符“==”对数据类型很敏感，因此我们将y\_hat的数据类型转换为与y的数据类型一致。结果是一个包含0（错）和1（对）的张量。最后，我们求和会得到正确预测的数量。

结果是一个包含0（错）和1（对）的张量。最后，我们求和会得到正确预测的数量。



我们将继续使用之前定义的变量y\_hat和y分别作为预测的概率分布和标签。可以看到，第一个样本的预测类别是2（该行的最大元素为0.6，索引为2)，这与实际标签0不一致。第二个样本的预测类别是2（该行的最大元素为0.5，索引为2)，这与实际标签2一致。因此，这两个样本的分类精度率为0.5。



0.5

同样，对于任意数据迭代器data\_iter可访问的数据集，我们可以评估在任意模型net的精度。



(continues on next page)

---

## 第 137 页

(continued from previous page)



这里定义一个实用程序类Accumulator，用于对多个变量进行累加。在上面的evaluate\_accuracy函数中，我们在Accumulator实例中创建了2个变量，分别用于存储正确预测的数量和预测的总数量。当我们遍历数据集时，两者都将随着时间的推移而累加。



由于我们使用随机权重初始化net模型，因此该模型的精度应接近于随机猜测。例如在有10个类别情况下的精度为0.1。

0.0625

3.6.6 训练

在我们看过3.2节中的线性回归实现，softmax回归的训练过程代码应该看起来非常眼熟。在这里，我们重构训练过程的实现以使其可重复使用。首先，我们定义一个函数来训练一个迭代周期。请注意，updater是更新模型参数的常用函数，它接受批量大小作为参数。它可以是d21.sgd函数，也可以是框架的内置优化函数。



(continues on next page)

---

## 第 138 页

(continued from previous page)

在展示训练函数的实现之前，我们定义一个在动画中绘制数据的实用程序类Animator，它能够简化本书其余部分的代码。

---

## 第 139 页

(continued from previous page)



接下来我们实现一个训练函数，它会在train\_iter访问到的训练数据集上训练一个模型net。该训练函数将会运行多个迭代周期(由num\_epochs指定)。在每个迭代周期结束时，利用test\_iter访问到的测试数据集对模型进行评估。我们将利用Animator类来可视化训练进度。



作为一个从零开始的实现，我们使用3.2节中定义的小批量随机梯度下降来优化模型的损失函数，设置学习率为0.1。

---

## 第 140 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 122

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 3.6.7 预测

[图像描述] part01_800ab74dc0c1ee7d9fcacc8a436dbb63c970138e2d9f61c4c38265233c1918e2.jpg

A row of six low-resolution clothing images shown as green/yellow heatmap silhouettes on a dark purple background, likely from a Fashion-MNIST-style classification task. Above each image are two lines of text, probably true and predicted labels. OCR/text, left to right: “ankle boot / ankle boot,” “pullover / pullover,” “trouser / trouser,” “trouser / trouser,” “shirt / shirt,” “trouser / trouser.” The images depict, respectively, a side-view ankle boot, a long-sleeved pullover with a visible “Lee” logo, two pairs of trousers, a long-sleeved shirt, and a third pair of trousers. The matching label pairs suggest correct classifications; the heatmap coloring highlights garment shapes for technical/visual analysis.

[图像描述] part01_81b6f6186b68b4d3cbcfb0f3bb28e95fa5a4e9d7bc3753de85d54816d7ccf142.jpg

Line chart of training metrics over 10 epochs. X-axis labeled “epoch” with ticks 2, 4, 6, 8, 10; y-axis has numeric ticks 0.4, 0.6, 0.8 and no title. Gridlines are visible. Legend entries: “train loss” (solid blue line), “train acc” (dashed magenta line), and “test acc” (dash-dot green line). Train loss starts near 0.78, drops sharply to about 0.57 by epoch 2, then declines gradually to about 0.45 by epoch 10. Train accuracy starts near 0.76, rises to about 0.81 by epoch 2, then plateaus around 0.83–0.86. Test accuracy starts near 0.80, plateaus around 0.81, and ends near 0.85, closely tracking train accuracy. Educational meaning: the plot shows learning curves—loss decreasing while train/test accuracy rise and stabilize, with no obvious train/test accuracy gap in the displayed epochs.

现在，我们训练模型10个迭代周期。请注意，迭代周期（num\_epochs）和学习率（1r）都是可调节的超参数。  
通过更改它们的值，我们可以提高模型的分类精度。





3.6.7 预测

现在训练已经完成，我们的模型已经准备好对图像进行分类预测。给定一系列图像，我们将比较它们的实际标签（文本输出的第一行）和模型预测（文本输出的第二行）。

---

## 第 141 页

小结

·借助softmax回归，我们可以训练多分类的模型。

·训练softmax回归循环模型与训练线性回归模型非常相似：先读取数据，再定义模型和损失函数，然后使用优化算法训练模型。大多数常见的深度学习模型都有类似的训练过程。

练习

1. 本节直接实现了基于数学定义softmax运算的softmax函数。这可能会导致什么问题？提示：尝试计算exp(50)的大小。

2. 本节中的函数cross\_entropy是根据交叉熵损失函数的定义实现的。它可能有什么问题？提示：考虑对数的定义域。

3. 请想一个解决方案来解决上述两个问题。

4. 返回概率最大的分类标签总是最优解吗？例如，医疗诊断场景下可以这样做吗？

5.

返回概率最大的分类标签总是最优解吗？例如，医疗诊断场景下可以这样做吗？

5. 假设我们使用softmax回归来预测下一个单词，可选取的单词数目过多可能会带来哪些问题?Discussions56

3.7 softmax回归的简洁实现

在3.3节中，我们发现通过深度学习框架的高级API能够使实现

线性回归变得更加容易。同样，通过深度学习框架的高级API也能更方便地实现softmax回归模型。本节如在3.6节中一样，继续使用Fashion-MNIST数据集，并保持批量大小为256。





56https://discuss.d21.ai/t/1789

---

## 第 142 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { \hat { y } _ { j } = \cfrac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) \exp \left( \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp \left( o _ { k } - \operatorname* { m a x } \left( o _ { k } \right) \right) \exp \left( \operatorname* { m a x } \left( o _ { k } \right) \right) } } \\ { = \cfrac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp

3.7.1 初始化模型参数

如我们在3.4节所述，softmax回归的输出层是一个全连接层。因此，为了实现我们的模型，我们只需在Sequential中添加一个带有10个输出的全连接层。同样，在这里Sequential并不是必要的，但它是实现深度模型的基础。我们仍然以均值0和标准差0.01随机初始化权重。



3.7.2 重新审视Softmax的实现

在前面 $3 . 6$ 节的例子中，我们计算了模型的输出，然后将此输出送入交叉熵损失。从数学上讲，这是一件完全合理的事情。

从数学上讲，这是一件完全合理的事情。然而，从计算角度来看，指数可能会造成数值稳定性问题

回想一下，softmax函数 $\begin{array} { r } { { \hat { \boldsymbol { y } } } _ { j } = \frac { \exp \left( \boldsymbol { o } _ { j } \right) } { \sum _ { k } \exp \left( \boldsymbol { o } _ { k } \right) } } \end{array}$ ，其中 $\hat { y } _ { j }$ 是预测的概率分布。 $o _ { j }$ 是未规范化的预测o的第j个元素。如果 $_ { O k }$ 中的一些数值非常大，那么 $\boldsymbol { \cdot } \mathrm { e x p } ( o _ { k } )$ 可能大于数据类型容许的最大数字，即上溢(overflow)。这将使分母或分子变为inf（无穷大)，最后得到的是0、inf或nan(不是数字）的 $\hat { y } _ { j }$ 。

这将使分母或分子变为inf（无穷大)，最后得到的是0、inf或nan(不是数字）的 $\hat { y } _ { j }$ 。在这些情况下，我们无法得到一个明确定义的交叉熵值。

解决这个问题的一个技巧是：在继续softmax计算之前，先从所有 $O _ { k }$ 中减去 $\cdot \mathbf { m a x } ( o _ { k } )$ 。

这里可以看到每个 $o _ { k }$ 按常数进行的移动不会改变softmax的返回值：

$$
\begin{array} { l } { \hat { y } _ { j } = \cfrac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) \exp \left( \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp \left( o _ { k } - \operatorname* { m a x } \left( o _ { k } \right) \right) \exp \left( \operatorname* { m a x } \left( o _ { k } \right) \right) } } \\
 { = \cfrac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp \left( o _ { k } - \operatorname* { m a x } \left( o _ { k } \right) \right) } . } \end{array}\tag{3.7.

} \end{array}\tag{3.7.1}
$$

在减法和规范化步骤之后，可能有些 ${ \dot { \boldsymbol { \cdot } } } o _ { j } - \operatorname* { m a x } ( { \boldsymbol { o } } _ { k } )$ 具有较大的负值。由于精度受限， $\exp ( o _ { j } - \operatorname* { m a x } ( o _ { k } ) )$ 将有接近零的值，即下溢(underflow)。这些值可能会四舍五入为零，使 $\hat { y } _ { j }$ 为零，并且使得 $\log ( \hat { y } _ { j } )$ 的值为 $- \mathrm { i } \mathsf { n } \mathsf { f } _ { \circ }$ 反向传播几步后，我们可能会发现自己面对一屏幕可怕的nan结果。

尽管我们要计算指数函数，但我们最终在计算交叉熵损失时会取它们的对数。

尽管我们要计算指数函数，但我们最终在计算交叉熵损失时会取它们的对数。通过将softmax和交叉熵结合在一起，可以避免反向传播过程中可能会困扰我们的数值稳定性问题。如下面的等式所示，我们避免计

---

## 第 143 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 和以前一样，这个算法使结果收敛到一个相当高的精度，而且这次的代码比之前更精简了。

[图像描述] part01_3cd614a97706e98aaf073bd57c3abbddad511808549596768ef869fa45fe2f1e.jpg

Line plot with x-axis labeled “epoch” (ticks 2, 4, 6, 8, 10) and an unlabeled y-axis (ticks 0.4, 0.6, 0.8). Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), “test acc” (dash-dot green). The blue train-loss curve falls sharply from about 0.78 at epoch 1 to about 0.58 at epoch 2, then declines gradually to about 0.45 by epoch 10. Both accuracy curves rise from about 0.75–0.76 and plateau near 0.82–0.83; train accuracy is slightly above test accuracy. Educational meaning: a model is converging, with decreasing training loss and increasing train/test accuracy; the small train–test accuracy gap suggests limited overfitting and reasonable generalization.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \log \left( \hat { y } _ { j } \right) = \log \left( \frac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp \left( o _ { k } - \operatorname* { m a x } \left( o _ { k } \right) \right) } \right) } \\ { = \log \left( \exp ( o _ { j } - \operatorname* { m a x } ( o _ { k } ) ) \right) - \log \left( \sum _ { k } \exp ( o _ { k } - \operatorname* { m a x } ( o _ { k } ) ) \right) } \\ { = o _ { j } - \ope

算 $\mathbf { \dot { e } x p } ( o _ { j } - \mathfrak { m a x } ( o _ { k } ) )$ ，而可以直接使用 $o _ { j } \mathrm { ~ - ~ } \operatorname* { m a x } ( o _ { k } )$ ，因为log(exp(·))被抵消 $\overrightarrow { \mathrm { ~ J ~ } } _ { \mathrm { ~ c ~ } }$

$$
\begin{array} { l } { \displaystyle \log \left( \hat { y } _ { j } \right) = \log \left( \frac { \exp \left( o _ { j } - \operatorname* { m a x } \left( o _ { k } \right) \right) } { \sum _ { k } \exp \left( o _ { k } - \operatorname* { m a x } \left( o _ { k } \right) \right) } \right) } \\
 { = \log \left( \exp ( o _ { j } - \operatorname* { m a x } ( o _ { k } ) ) \right) - \log \left( \sum _ { k } \exp ( o _ { k } - \operatorname* { m a x } ( o

{ m a x } ( o _ { k } ) ) \right) - \log \left( \sum _ { k } \exp ( o _ { k } - \operatorname* { m a x } ( o _ { k } ) ) \right) } \\
 { = o _ { j } - \operatorname* { m a x } ( o _ { k } ) - \log \left( \sum _ { k } \exp ( o _ { k } - \operatorname* { m a x } ( o _ { k } ) ) \right) . } \end{array}\tag{3.7.2}
$$

我们也希望保留传统的softmax函数，以备我们需要评估通过模型输出的概率。但是，我们没有将softmax概率传递到损失函数中，而是在交叉熵损失函数中传递未规范化的预测，并同时计算softmax及其对数，这是一种类似“LogSumExp技巧”57的聪明方式。

3.7.3 优化算法

在这里，我们使用学习率为0.1的小批量随机梯度下降作为优化算法。这与我们在线性回归例子中的相同，这说明了优化器的普适性。



3.7.4 训练

接下来我们调用3.6节中定义的训练函数来训练模型。





和以前一样，这个算法使结果收敛到一个相当高的精度，而且这次的代码比之前更精简了。

57 https://en.wikipedia.org/wiki/LogSumExp

---

## 第 144 页

小结

·使用深度学习框架的高级API，我们可以更简洁地实现softmax回归。

·从计算的角度来看，实现softmax回归比较复杂。在许多情况下，深度学习框架在这些著名的技巧之外采取了额外的预防措施，来确保数值的稳定性。这使我们避免了在实践中从零开始编写模型时可能遇到的陷阱。

练习

1. 尝试调整超参数，例如批量大小、迭代周期数和学习率，并查看结果。

2. 增加迭代周期的数量。为什么测试精度会在一段时间后降低？我们怎么解决这个问题?Discussions58

58 https://discuss.d21.ai/t/1793

---

## 第 145 页

多层感知机

在本章中，我们将第一次介绍真正的深度网络。最简单的深度网络称为多层感知机。多层感知机由多层神经元组成，每一层与它的上一层相连，从中接收输入；同时每一层也与它的下一层相连，影响当前层的神经元。当我们训练容量较大的模型时，我们面临着过拟合的风险。因此，本章将从基本的概念介绍开始讲起，包括过拟合、欠拟合和模型选择。为了解决这些问题，本章将介绍权重衰减和暂退法等正则化技术。我们还将讨论数值稳定性和参数初始化相关的问题，这些问题是成功训练深度网络的关键。在本章的最后，我们将把所介绍的内容应用到一个真实的案例：房价预测。

在本章的最后，我们将把所介绍的内容应用到一个真实的案例：房价预测。关于模型计算性能、可伸缩性和效率相关的问题，我们将放在后面的章节中讨论。

4.1 多层感知机

在3节中，我们介绍了softmax回归（3.4节），然后我们从零开始实现了softmax回归（3.6节），接着使用高级API实现了算法(3.7节)，并训练分类器从低分辨率图像中识别10类服装。在这个过程中，我们学习了如何处理数据，如何将输出转换为有效的概率分布，并应用适当的损失函数，根据模型参数最小化损失。我们已经在简单的线性模型背景下掌握了这些知识，现在我们可以开始对深度神经网络的探索，这也是本书主要涉及的一类模型。

---

## 第 146 页

4.1.1 隐藏层

我们在3.1.1节中描述了仿射变换，它是一种带有偏置项的线性变换。首先，回想一下如图3.4.1中所示的softmax回归的模型架构。该模型通过单个仿射变换将我们的输入直接映射到输出，然后进行softmax操作。如果我们的标签通过仿射变换后确实与我们的输入数据相关，那么这种方法确实足够了。但是，仿射变换中的线性是一个很强的假设。

线性模型可能会出错

例如，线性意味着单调假设：任何特征的增大都会导致模型输出的增大(如果对应的权重为正)，或者导致模型输出的减小(如果对应的权重为负)。有时这是有道理的。例如，如果我们试图预测一个人是否会偿还贷款。

有时这是有道理的。例如，如果我们试图预测一个人是否会偿还贷款。我们可以认为，在其他条件不变的情况下，收入较高的申请人比收入较低的申请人更有可能偿还贷款。但是虽然收入与还款概率存在单调性，但它们不是线性相关的。收入从0增加到5万，可能比从100万增加到105万带来更大的还款可能性。处理这一问题的一种方法是对我们的数据进行预处理，使线性变得更合理，如使用收入的对数作为我们的特征。

然而我们可以很容易找出违反单调性的例子。例如，我们想要根据体温预测死亡率。对体温高于37摄氏度的人来说，温度越高风险越大。然而，对体温低于37摄氏度的人来说，温度越高风险就越低。

然而，对体温低于37摄氏度的人来说，温度越高风险就越低。在这种情况下，我们也可以通过一些巧妙的预处理来解决问题。例如，我们可以使用与37摄氏度的距离作为特征。

但是，如何对猫和狗的图像进行分类呢？增加位置(13,17)处像素的强度是否总是增加（或降低）图像描绘狗的似然？对线性模型的依赖对应于一个隐含的假设，即区分猫和狗的唯一要求是评估单个像素的强度。在一个倒置图像后依然保留类别的世界里，这种方法注定会失败。

与我们前面的例子相比，这里的线性很荒谬，而且我们难以通过简单的预处理来解决这个问题。

与我们前面的例子相比，这里的线性很荒谬，而且我们难以通过简单的预处理来解决这个问题。这是因为任何像素的重要性都以复杂的方式取决于该像素的上下文(周围像素的值)。我们的数据可能会有一种表示，这种表示会考虑到我们在特征之间的相关交互作用。在此表示的基础上建立一个线性模型可能会是合适的，但我们不知道如何手动计算这么一种表示。对于深度神经网络，我们使用观测数据来联合学习隐藏层表示和应用于该表示的线性预测器。

在网络中加入隐藏层

我们可以通过在网络中加入一个或多个隐藏层来克服线性模型的限制，使其能处理更普遍的函数关系类型。要做到这一点，最简单的方法是将许多全连接层堆叠在一起。

要做到这一点，最简单的方法是将许多全连接层堆叠在一起。每一层都输出到上面的层，直到生成最后的输出。我们可以把前L－1层看作表示，把最后一层看作线性预测器。这种架构通常称为多层感知机（multilayerperceptron)，通常缩写为 $M L P _ { \circ }$ 下面，我们以图的方式描述了多层感知机（图4.1.1)。

---

## 第 147 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.1.1：一个单隐藏层的多层感知机，具有5个隐藏单元
Context: 4. 多层感知机 这个多层感知机有4个输入，3个输出，其隐藏层包含5个隐藏单元。输入层不涉及任何计算，因此使用此网络产生输出只需要实现隐藏层和输出层的计算。因此，这个多层感知机中的层数为2。注意，这两个层都是全连接的。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { H } = \mathbf { X } \mathbf { W } ^ { ( 1 ) } + \mathbf { b } ^ { ( 1 ) } , } \\
 { \mathbf { 0 } = \mathbf { H } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) } . } \end{array}\tag{4.1.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \bf 0 } = ( { \bf X } { \bf W } ^ { ( 1 ) } + { \bf b } ^ { ( 1 ) } ) { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 2 ) } = { \bf X } { \bf W } ^ { ( 1 ) } { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 1 ) } { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 2 ) } = { \bf X } { \bf W } + { \bf b } .\tag{4.1.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { H } = \sigma ( \mathbf { X } \mathbf { W } ^ { ( 1 ) } + \mathbf { b } ^ { ( 1 ) } ) , } \\
 & { \mathbf { 0 } = \mathbf { H } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) } . } \end{array}\tag{4.1.3}
$$

因此，这个多层感知机中的层数为2。注意，这两个层都是全连接的。每个输入都会影响隐藏层中的每个神经元，而隐藏层中的每个神经元又会影响输出层中的每个神经元。然而，正如3.4.3节所说，具有全连接层的多层感知机的参数开销可能会高得令人望而却步。即使在不改变输入或输出大小的情况下，可能在参数节约和模型有效性之间进行权衡(Zhang et al.,2021)。

图4.1.1：一个单隐藏层的多层感知机，具有5个隐藏单元

这个多层感知机有4个输入，3个输出，其隐藏层包含5个隐藏单元。输入层不涉及任何计算，因此使用此网络产生输出只需要实现隐藏层和输出层的计算。因此，这个多层感知机中的层数为2。注意，这两个层都是全连接的。每个输入都会影响隐藏层中的每个神经元，而隐藏层中的每个神经元又会影响输出层中的每个神经元。然而，正如3.4.3节所说，具有全连接层的多层感知机的参数开销可能会高得令人望而却步。即使在不改变输入或输出大小的情况下，可能在参数节约和模型有效性之间进行权衡(Zhang et al.,2021)。

即使在不改变输入或输出大小的情况下，可能在参数节约和模型有效性之间进行权衡(Zhang et al.,2021)。

从线性到非线性

同之前的章节一样，我们通过矩阵 $\mathbf { \bar { x } } \in \mathbb { R } ^ { n \times d }$ 来表示n个样本的小批量，其中每个样本具有d个输入特征。对于具有h个隐藏单元的单隐藏层多层感知机，用 $\mathbf { H } \in \mathbb { R } ^ { n \times h }$ 表示隐藏层的输出，称为隐藏表示（hiddenrepresentations)。在数学或代码中，H也被称为隐藏层变量（hidden-layer variable）或隐藏变量（hiddenvariable)。

在数学或代码中，H也被称为隐藏层变量（hidden-layer variable）或隐藏变量（hiddenvariable)。因为隐藏层和输出层都是全连接的，所以我们有隐藏层权重 $\mathbf { W } ^ { ( 1 ) } \in \mathbb { R } ^ { d \times h }$ 和隐藏层偏置 ${ \bf b } ^ { ( 1 ) } \in \mathbb { R } ^ { 1 \times h }$ 以及输出层权重 $\mathbf { W } ^ { ( 2 ) } \in \mathbb { R } ^ { h \times q }$ 和输出层偏置 ${ \bf b } ^ { ( 2 ) } \in \mathbb { R } ^ { 1 \times q } ,$ 。形式上，我们按如下方式计算单隐藏层多层感知机的输出 $\mathbf { 0 } \in \mathbb { R } ^ { n \times q }$

$$
\begin{array} { r } { \mathbf { H } = \mathbf { X } \mathbf { W } ^ { ( 1 ) } + \mathbf { b } ^ { ( 1 ) } ,

} \\
 { \mathbf { 0 } = \mathbf { H } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) } . } \end{array}\tag{4.1.1}
$$

注意在添加隐藏层之后，模型现在需要跟踪和更新额外的参数。可我们能从中得到什么好处呢？在上面定义的模型里，我们没有好处！原因很简单：上面的隐藏单元由输入的仿射函数给出，而输出（softmax操作前只是隐藏单元的仿射函数。仿射函数的仿射函数本身就是仿射函数，但是我们之前的线性模型已经能够表示任何仿射函数。

我们可以证明这一等价性，即对于任意权重值，我们只需合并隐藏层，便可产生具有参数 $\mathbf { W } = \mathbf { W } ^ { ( 1 ) } \mathbf { W } ^ { ( 2 ) }$ 和b = $\mathbf { b } ^ { ( 1 ) } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) }$ 的等价单层模型：

$$
{ \bf 0 } = ( { \bf X } { \bf W } ^ { ( 1 ) } + { \bf b } ^ { ( 1 ) } ) { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 2 ) } = { \bf X } { \bf W } ^ { ( 1 ) } { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 1 ) } { \bf W } ^ { ( 2 ) } + { \bf b } ^ { ( 2 ) } = { \bf X } { \bf W } + { \bf b } .\tag{4.1.

\tag{4.1.2}
$$

为了发挥多层架构的潜力，我们还需要一个额外的关键要素：在仿射变换之后对每个隐藏单元应用非线性的激活函数（activationfunction）σ。激活函数的输出（例如， $\sigma _ { \circ }$ $\sigma ( \cdot ) )$ 被称为活性值（activations)。一般来说，有了激活函数，就不可能再将我们的多层感知机退化成线性模型：

$$
\begin{array} { r l } & { \mathbf { H } = \sigma ( \mathbf { X } \mathbf { W } ^ { ( 1 ) } + \mathbf { b } ^ { ( 1 ) } ) , } \\
 & { \mathbf { 0 } = \mathbf { H } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) } . } \end{array}\tag{4.1.3}
$$

---

## 第 148 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathrm { R e L U } ( x ) = \operatorname* { m a x } ( x , 0 ) .\tag{4.1.4}
$$

由十X中的每一行对应十小批量中的一个样本，出于记号习惯的考量，我们定义非线性函数σ也以按行的方式作用于其输入，即一次计算一个样本。我们在3.4.5节中以相同的方式使用了softmax符号来表示按行操作。但是本节应用于隐藏层的激活函数通常不仅按行操作，也按元素操作。这意味着在计算每一层的线性部分之后，我们可以计算每个活性值，而不需要查看其他隐藏单元所取的值。对于大多数激活函数都是这样。

对于大多数激活函数都是这样。

为了构建更通用的多层感知机，我们可以继续堆叠这样的隐藏层，例如 $\mathbf { H } ^ { ( 1 ) } = \sigma _ { 1 } ( \mathbf { X W } ^ { ( 1 ) } + \mathbf { b } ^ { ( 1 ) } )$ 和H $^ { ( 2 ) } =$ $\sigma _ { 2 } \big ( \mathbf { H } ^ { ( 1 ) } \mathbf { W } ^ { ( 2 ) } + \mathbf { b } ^ { ( 2 ) } \big )$ ，一层叠一层，从而产生更有表达能力的模型。

通用近似定理

多层感知机可以通过隐藏神经元，捕捉到输入之间复杂的相互作用，这些神经元依赖于每个输入的值。我们可以很容易地设计隐藏节点来执行任意计算。例如，在一对输入上进行基本逻辑操作，多层感知机是通用近似器。

我们可以很容易地设计隐藏节点来执行任意计算。例如，在一对输入上进行基本逻辑操作，多层感知机是通用近似器。即使是网络只有一个隐藏层，给定足够的神经元和正确的权重，我们可以对任意函数建模，尽管实际中学习该函数是很困难的。神经网络有点像C语言。C语言和任何其他现代编程语言一样，能够表达任何可计算的程序。但实际上，想出一个符合规范的程序才是最困难的部分。

而且，虽然一个单隐层网络能学习任何函数，但并不意味着我们应该尝试使用单隐藏层网络来解决所有问题。事实上，通过使用更深（而不是更广）的网络，我们可以更容易地逼近许多函数。我们将在后面的章节中进行更细致的讨论。

4.1.

我们将在后面的章节中进行更细致的讨论。

4.1.2 激活函数

激活函数（activationfunction）通过计算加权和并加上偏置来确定神经元是否应该被激活，它们将输入信号转换为输出的可微运算。大多数激活函数都是非线性的。由于激活函数是深度学习的基础，下面简要介绍一些常见的激活函数。

由于激活函数是深度学习的基础，下面简要介绍一些常见的激活函数。



ReLU函数

最受欢迎的激活函数是修正线性单元（Rectifiedlinear unit，ReLU)，因为它实现简单，同时在各种预测任务中表现良好。ReLU提供了一种非常简单的非线性变换。给定元素x，ReLU函数被定义为该元素与0的最大值：

$$
\mathrm { R e L U } ( x ) = \operatorname* { m a x } ( x , 0 ) .\tag{4.1.4}
$$

通俗地说，ReLU函数通过将相应的活性值设为0，仅保留正元素并丢弃所有负元素。为了直观感受一下，我们可以画出函数的曲线图。正如从图中所看到，激活函数是分段线性的。

---

## 第 149 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathrm { p R e L U } ( x ) = \operatorname* { m a x } ( 0 , x ) + \alpha \operatorname* { m i n } ( 0 , x ) .\tag{4.1.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 使用ReLU的原因是，它求导表现得特别好：要么让参数消失，要么让参数通过。这使得优化表现得更好，并且ReLU减轻了困扰以往神经网络的梯度消失问题(稍后将详细介绍)。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4.

[图像描述] part01_3b52457e5a26ae49f51dbd81c5866b78ac2cbf99e6ef03dfb18982461f5f5803.jpg

The image combines partial Python/PyTorch code fragments with a plot labeled **“grad of relu.”** Visible code text includes `_like(x), retain_graph=True)` and `x.grad, 'x', 'grad of relu', figsize=(5, 2.5))`.

The plot’s x-axis is labeled **x** and spans approximately −8 to 8; the y-axis is labeled **grad of relu** and spans 0.0 to 1.0 in increments of 0.2. A blue step function is flat at **0.0** for all negative x values, jumps vertically at **x = 0**, and remains flat at **1.0** for positive x values. Gridlines are present.

Educational meaning: this depicts the gradient/derivative of the ReLU activation function, which is 0 for negative inputs and 1 for positive inputs. At x = 0 the plot shows a sharp vertical transition, reflecting that ReLU is not differentiable there in the usual sense.

[图像描述] part01_adf896aa644b7c2d6859e1521f3e62799d00f6b6d896aac957b49949583f488a.jpg

The image is a plot of the Rectified Linear Unit (ReLU) function, labeled **“relu(x)”** on the vertical axis and **“x”** on the horizontal axis. Gridlines and axis ticks are visible: x-axis ticks at **−8, −6, −4, −2, 0, 2, 4, 6, 8**; y-axis ticks at **0, 2, 4, 6, 8**.

A single blue line shows the piecewise function: for negative x values, the line is flat at **relu(x) = 0**; at x = 0 it turns upward; for positive x values, it rises linearly as **relu(x) = x**, reaching approximately y = 8 at x = 8. The graph has a sharp corner at the origin.

Educationally, this illustrates the ReLU activation function commonly used in neural networks: it outputs zero for negative inputs and the input value itself for nonnegative inputs.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4. 多层感知机 当输入为负时，ReLU函数的导数为0，而当输入为正时，ReLU函数的导数为1。注意，当输入值精确等于0时，ReLU函数不可导。在此时，我们默认使用左侧的导数，即当输入为0时导数为0。我们可以忽略这种情况，因为输入可能永远都不会是0。这里引用一句古老的谚语，“如果微妙的边界条件很重要，我们很可能是在研究数学而非工程”，这个观点正好适用于这里。下面我们绘制ReLU函数的导数。

当输入为负时，ReLU函数的导数为0，而当输入为正时，ReLU函数的导数为1。注意，当输入值精确等于0时，ReLU函数不可导。在此时，我们默认使用左侧的导数，即当输入为0时导数为0。我们可以忽略这种情况，因为输入可能永远都不会是0。这里引用一句古老的谚语，“如果微妙的边界条件很重要，我们很可能是在研究数学而非工程”，这个观点正好适用于这里。下面我们绘制ReLU函数的导数。

使用ReLU的原因是，它求导表现得特别好：要么让参数消失，要么让参数通过。这使得优化表现得更好，并且ReLU减轻了困扰以往神经网络的梯度消失问题(稍后将详细介绍)。

注意，ReLU函数有许多变体，包括参数化ReLU(Parameterized ReLU，pReLU)函数(He et al., 2015)。该变体为ReLU添加了一个线性项，因此即使参数是负的，某些信息仍然可以通过：

$$
\mathrm { p R e L U } ( x ) = \operatorname* { m a x } ( 0 , x ) + \alpha \operatorname* { m i n } ( 0 , x ) .\tag{4.1.5}
$$

---

## 第 150 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathrm { s i g m o i d } ( x ) = \frac { 1 } { 1 + \exp ( - x ) } .\tag{4.1.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: sigmoid函数的导数为下面的公式：

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { d } { d x } } \operatorname { s i g m o i d } ( x ) = { \frac { \exp ( - x ) } { ( 1 + \exp ( - x ) ) ^ { 2 } } } = \operatorname { s i g m o i d } ( x ) \left( 1 - \operatorname { s i g m o i d } ( x ) \right) .\tag{4.1.7}
$$

[图像描述] part01_99c60eee10a9b89b06c4caf1e97681889f7687128721e577b2af5c1e82a6316f.jpg

The image shows a Matplotlib-style line plot of the sigmoid function on a grid. A cropped code fragment at the top reads: `detach(), 'x', 'sigmoid(x)', figsize=(5, 2.5))`. The x-axis is labeled **x** with ticks from −8 to 8 in increments of 2. The y-axis is labeled **sigmoid(x)** with ticks from 0.0 to 1.0 in increments of 0.2. A blue S-shaped curve passes through approximately (0, 0.5), approaches 0.0 as x becomes very negative, and approaches 1.0 as x becomes very positive; it is steepest near x = 0. The plot illustrates the logistic/sigmoid function, commonly used in machine learning to map real-valued inputs to a probability-like range between 0 and 1.

sigmoid函数

对于一个定义域在R中的输入，sigmoid函数将输入变换为区间(0,1)上的输出。因此，sigmoid通常称为挤压函数（squashing function)：它将范围（-inf, inf）中的任意输入压缩到区间 $( 0 , 1 )$ 中的某个值：

$$
\mathrm { s i g m o i d } ( x ) = \frac { 1 } { 1 + \exp ( - x ) } .\tag{4.1.6}
$$

在最早的神经网络中，科学家们感兴趣的是对“激发”或“不激发”的生物神经元进行建模。因此，这一领域的先驱可以一直追溯到人工神经元的发明者麦卡洛克和皮茨，他们专注于阈值单元。阈值单元在其输入低于某个阈值时取值0，当输入超过阈值时取值1。

阈值单元在其输入低于某个阈值时取值0，当输入超过阈值时取值1。

当人们逐渐关注到到基于梯度的学习时，sigmoid函数是一个自然的选择，因为它是一个平滑的、可微的阈值单元近似。当我们想要将输出视作二元分类问题的概率时，sigmoid仍然被广泛用作输出单元上的激活函数(sigmoid可以视为softmax的特例)。然而，sigmoid在隐藏层中已经较少使用，它在大部分时候被更简单、更容易训练的ReLU所取代。在后面关于循环神经网络的章节中，我们将描述利用sigmoid单元来控制时序信息流的架构。

下面，我们绘制sigmoid函数。注意，当输入接近0时，sigmoid函数接近线性变换。

下面，我们绘制sigmoid函数。注意，当输入接近0时，sigmoid函数接近线性变换。





sigmoid函数的导数为下面的公式：

$$
{ \frac { d } { d x } } \operatorname { s i g m o i d } ( x ) = { \frac { \exp ( - x ) } { ( 1 + \exp ( - x ) ) ^ { 2 } } } = \operatorname { s i g m o i d } ( x ) \left( 1 - \operatorname { s i g m o i d } ( x ) \right) .\tag{4.1.7}
$$

sigmoid函数的导数图像如下所示。注意，当输入为0时，sigmoid函数的导数达到最大值0.25；而输入在任一方向上越远离0点时，导数越接近0。

---

## 第 151 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: tanh函数的导数是：

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { d } { d x } } \operatorname { t a n h } ( x ) = 1 - \operatorname { t a n h } ^ { 2 } ( x ) .\tag{4.1.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { t a n h } ( x ) = { \frac { 1 - \exp ( - 2 x ) } { 1 + \exp ( - 2 x ) } } .\tag{4.1.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4. 多层感知机 tanh函数

[图像描述] part01_06e4c3c8061f21788d2b840c8b38a54ba705c6206f6f6af3bd7089830f95cc75.jpg

The image is a line plot of the hyperbolic tangent function. The horizontal axis is labeled **x**, with ticks from **−8 to 8** in steps of 2. The vertical axis is labeled **tanh(x)**, with ticks at **−1.0, −0.5, 0.0, 0.5, and 1.0**. A gray grid is visible. The blue curve has an S-shape: it approaches **y = −1** as x becomes more negative, passes through the origin **(0, 0)**, and approaches **y = 1** as x becomes more positive. It is an odd sigmoid function with horizontal asymptotes at −1 and 1, commonly used as an activation function in neural networks and for bounded transformations. No title or legend is present.

[图像描述] part01_ff0142161a49c07795e91e33ac77f17b6191f8631e02fd09881e23101cfb61c9.jpg

A line plot titled by its axis labels: the y-axis reads **“grad of sigmoid”** with ticks from **0.00 to 0.25** in 0.05 increments; the x-axis is labeled **“x”** with ticks **−8, −6, −4, −2, 0, 2, 4, 6, 8**. A single blue, symmetric bell-shaped curve peaks at **x = 0, y = 0.25** and approaches **0** as |x| grows toward 8. A gray grid is visible.

Educational/technical meaning: the curve depicts the derivative of the sigmoid function, σ′(x)=σ(x)(1−σ(x)), which has a maximum of 0.25 at x=0. It illustrates the “vanishing gradient” behavior of sigmoid activations: gradients become very small for large positive or negative inputs, relevant to neural-network training.

tanh函数

与sigmoid函数类似，tanh(双曲正切)函数也能将其输入压缩转换到区间(-1,1)上。tanh函数的公式如下：

$$
\operatorname { t a n h } ( x ) = { \frac { 1 - \exp ( - 2 x ) } { 1 + \exp ( - 2 x ) } } .\tag{4.1.8}
$$

下面我们绘制tanh函数。注意，当输入在0附近时，tanh函数接近线性变换。函数的形状类似于sigmoid函数，不同的是tanh函数关于坐标系原点中心对称。

tanh函数的导数是：

$$
{ \frac { d } { d x } } \operatorname { t a n h } ( x ) = 1 - \operatorname { t a n h } ^ { 2 } ( x ) .\tag{4.1.9}
$$

tanh函数的导数图像如下所示。当输入接近0时，tanh函数的导数接近最大值1。与我们在sigmoid函数图像中看到的类似，输入在任一方向上越远离0点，导数越接近0。



(continues on next page)

---

## 第 152 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: y.backward(torch.ones\_like(x),retain\_graph=True) d21.plot(x.detach(), x.grad, 'x', 'grad of tanh', figsize=(5, 2.5)) 总结一下，我们现在了解了如何结合非线性函数来构建具有更强表达能力的多层神经网络架构。顺便说一句，这些知识已经让你掌握了一个类似于1990年左右深度学习从业者的工具。

[图像描述] part01_437cd08ed5ac23d12c625893d4be1c994faacb682ad45dfeba3a43383ed2bced.jpg

A 2D line plot showing the gradient (derivative) of the tanh function. The vertical y-axis is labeled “grad of tanh” and ranges from 0.0 to 1.0 in increments of 0.2. The horizontal x-axis is labeled “x” and ranges from approximately −8 to 8 with ticks every 2 units. A single blue curve is symmetric about x = 0, peaks at (0, 1.0), and decays smoothly toward 0.0 as |x| increases, becoming nearly flat beyond about x = ±4. Gray grid lines are visible. The plot illustrates that the derivative of tanh is largest at zero and approaches zero for large positive or negative inputs, relevant to gradient behavior and saturation in neural networks.

顺便说一句，这些知识已经让你掌握了一个类似于1990年左右深度学习从业者的工具。在某些方面，你比在20世纪90年代工作的任何人都有优势，因为你可以利用功能强大的开源深度学习框架，只需几行代码就可以快速构建模型，而以前训练这些网络需要研究人员编写数千行的C或Fortran代码。

y.backward(torch.ones\_like(x),retain\_graph=True) d21.plot(x.detach(), x.grad, 'x', 'grad of tanh', figsize=(5, 2.5))

总结一下，我们现在了解了如何结合非线性函数来构建具有更强表达能力的多层神经网络架构。顺便说一句，这些知识已经让你掌握了一个类似于1990年左右深度学习从业者的工具。在某些方面，你比在20世纪90年代工作的任何人都有优势，因为你可以利用功能强大的开源深度学习框架，只需几行代码就可以快速构建模型，而以前训练这些网络需要研究人员编写数千行的C或Fortran代码。

小结

·多层感知机在输出层和输入层之间增加一个或多个全连接隐藏层，并通过激活函数转换隐藏层的输出。

·常用的激活函数包括ReLU函数、sigmoid函数和tanh函数。

练习

1. 计算pReLU激活函数的导数。

2.

计算pReLU激活函数的导数。

2. 证明一个仅使用ReLU（或pReLU）的多层感知机构造了一个连续的分段线性函数。

3. 证明tanh(x) + 1 = 2 sigmoid(2x)。

4. 假设我们有一个非线性单元，将它一次应用于一个小批量的数据。这会导致什么样的问题？

---

## 第 153 页

4.2 多层感知机的从零开始实现

我们已经在4.1节中描述了多层感知机（MLP），现在让我们尝试自己实现一个多层感知机。为了与之前softmax回归（3.6节）获得的结果进行比较，我们将继续使用Fashion-MNIST图像分类数据集（3.5节)。

4.2.1 初始化模型参数

回想一下，Fashion-MNIST中的每个图像由28×28=784个灰度像素值组成。所有图像共分为10个类别。忽略像素之间的空间结构，我们可以将每个图像视为具有784个输入特征和10个类的简单分类数据集。首先，我们将实现一个具有单隐藏层的多层感知机，它包含256个隐藏单元。注意，我们可以将这两个变量都视为超参数。通常，我们选择2的若于次幂作为层的宽度。因为内存在硬件中的分配和寻址方式，这么做往往可以在计算上更高效。

我们用几个张量来表示我们的参数。注意，对于每一层我们都要记录一个权重矩阵和一个偏置向量。跟以前一样，我们要为损失关于这些参数的梯度分配内存。

---

## 第 154 页

4.2.2 激活函数

为了确保我们对模型的细节了如指掌，我们将实现ReLU激活函数，而不是直接调用内置的relu函数。



4.2.3 模型

因为我们忽略了空间结构，所以我们使用reshape将每个二维图像转换为一个长度为num\_inputs的向量。只需几行代码就可以实现我们的模型。



4.2.4 损失函数

由于我们已经从零实现过softmax函数（3.6节），因此在这里我们直接使用高级API中的内置函数来计算softmax和交叉熵损失。回想一下我们之前在3.7.2节中对这些复杂问题的讨论。我们鼓励感兴趣的读者查看损失函数的源代码，以加深对实现细节的了解。

4.2.5 训练

幸运的是，多层感知机的训练过程与softmax回归的训练过程完全相同。可以直接调用d21包的train\_ch3函数（参见3.6节），将迭代周期数设置为10，并将学习率设置为0.1.

---

## 第 155 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: d21.predict\_ch3(net, test\_iter) 小结

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4. 多层感知机 为了对学习到的模型进行评估，我们将在一些测试数据上应用这个模型。

[图像描述] part01_52b2b8d2ece454878fb435039d9aa4dc358d16a49627a94cea01c2de0e1d0b15.jpg

Six side-by-side heatmap-style panels on dark purple backgrounds show clothing silhouettes in yellow/green. Each panel has two visible text labels above it: “ankle boot” / “sneaker”; “pullover” / “pullover”; “trouser” / “trouser”; “trouser” / “trouser”; “shirt” / “shirt”; “trouser” / “trouser.” The first panel shows a boot silhouette but is labeled differently at top and bottom; the second shows a pullover with dark logo-like marks on the chest; the remaining panels show trousers or a shirt with matching labels. The image likely illustrates classification or model-prediction comparisons, possibly true vs. predicted labels, using saliency/feature-map silhouettes for apparel categories.

[图像描述] part01_ab9446a4efa67764d7b8d97d0a7880024aa8696ab2b55c0b6c6a7dca0cf39cbb.jpg

Line graph showing training and test metrics over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the y-axis has unlabeled ticks at 0.4, 0.6, and 0.8. A legend identifies three curves: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (green dash-dot). Train loss starts above 0.8, drops sharply to about 0.6 by epoch 2, then declines gradually to about 0.38 by epoch 10. Train accuracy rises from about 0.64 at epoch 1 to about 0.79 at epoch 2, then plateaus near 0.86–0.87. Test accuracy rises from about 0.75 to about 0.84–0.85, with a slight dip near epoch 8, remaining close to but slightly below train accuracy. The plot illustrates standard model learning curves: decreasing loss and plateauing accuracy with little train–test gap.

为了对学习到的模型进行评估，我们将在一些测试数据上应用这个模型。

d21.predict\_ch3(net, test\_iter)



小结

·手动实现一个简单的多层感知机是很容易的。然而如果有大量的层，从零开始实现多层感知机会变得很麻烦（例如，要命名和记录模型的参数)。

练习

1. 在所有其他参数保持不变的情况下，更改超参数num\_hiddens的值，并查看此超参数的变化对结果有何影响。确定此超参数的最佳值。

2. 尝试添加更多的隐藏层，并查看它对结果有何影响。

3.

尝试添加更多的隐藏层，并查看它对结果有何影响。

3. 改变学习速率会如何影响结果？保持模型架构和其他超参数（包括轮数）不变，学习率设置为多少会带来最好的结果？

4.通过对所有超参数（学习率、轮数、隐藏层数、每层的隐藏单元数）进行联合优化，可以得到的最佳结果是什么？

5. 描述为什么涉及多个超参数更具挑战性。

6. 如果想要构建多个超参数的搜索方法，请想出一个聪明的策略。

---

## 第 156 页

4.3 多层感知机的简洁实现

本节将介绍通过高级API更简洁地实现多层感知机。



4.3.1 模型

与softmax回归的简洁实现（3.7节）相比，唯一的区别是我们添加了2个全连接层（之前我们只添加了1个全连接层)。第一层是隐藏层，它包含256个隐藏单元，并使用了ReLU激活函数。第二层是输出层。



训练过程的实现与我们实现softmax回归时完全相同，这种模块化设计使我们能够将与模型架构有关的内容独立出来。

---

## 第 157 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4. 多层感知机 小结

[图像描述] part01_6b4afa35428dc8150ae8bc3b89f567824c574129e91837f4d4e8f88a48dc7d0c.jpg

Line chart showing machine-learning training curves over 10 epochs. Axes: x-axis labeled “epoch” with ticks 2, 4, 6, 8, 10; y-axis has ticks 0.4, 0.6, 0.8. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Blue train loss drops sharply from above 0.8 at epoch 1 to about 0.6 at epoch 2, then declines gradually to roughly 0.38 by epoch 10. Magenta train accuracy rises from about 0.63 at epoch 1 to near 0.79 at epoch 2, then slowly increases to about 0.86 by epoch 10. Green test accuracy starts near 0.75, rises to roughly 0.81–0.82 by epochs 3–4, and plateaus around 0.84–0.85 through epoch 10. A grid is visible. The chart illustrates decreasing training loss and increasing/plateauing training and test accuracy, indicating learning and convergence.

小结

· 我们可以使用高级API更简洁地实现多层感知机。

·对于相同的分类问题，多层感知机的实现与softmax回归的实现相同，只是多层感知机的实现里增加了带有激活函数的隐藏层。

练习

1. 尝试添加不同数量的隐藏层(也可以修改学习率)，怎么样设置效果最好?

2. 尝试不同的激活函数，哪个效果最好？

3. 尝试不同的方案来初始化权重，什么方法效果最好？Discussions61

4.4 模型选择、欠拟合和过拟合

作为机器学习科学家，我们的目标是发现模式(pattern)。但是，我们如何才能确定模型是真正发现了一种泛化的模式，而不是简单地记住了数据呢？

但是，我们如何才能确定模型是真正发现了一种泛化的模式，而不是简单地记住了数据呢？例如，我们想要在患者的基因数据与痴呆状态之间寻找模式，其中标签是从集合{痴呆，轻度认知障碍，健康}中提取的。因为基因可以唯一确定每个个体(不考虑双胞胎)，所以在这个任务中是有可能记住整个数据集的。

我们不想让模型只会做这样的事情：“那是鲍勃！我记得他！他有痴呆症！”。原因很简单：当我们将来部署该模型时，模型需要判断从未见过的患者。只有当模型真正发现了一种泛化模式时，才会作出有效的预测。

只有当模型真正发现了一种泛化模式时，才会作出有效的预测。

更正式地说，我们的目标是发现某些模式，这些模式捕捉到了我们训练集潜在总体的规律。如果成功做到了这点，即使是对以前从未遇到过的个体，模型也可以成功地评估风险。如何发现可以泛化的模式是机器学习的根本问题。

困难在于，当我们训练模型时，我们只能访问数据中的小部分样本。最大的公开图像数据集包含大约一百万张图像。而在大部分时候，我们只能从数千或数万个数据样本中学习。在大型医院系统中，我们可能会访问数十万份医疗记录。当我们使用有限的样本时，可能会遇到这样的问题：当收集到更多的数据时，会发现之前找到的明显关系并不成立。

当我们使用有限的样本时，可能会遇到这样的问题：当收集到更多的数据时，会发现之前找到的明显关系并不成立。

61https://discuss.d21.ai/t/1802

---

## 第 158 页

将模型在训练数据上拟合的比在潜在分布中更接近的现象称为过拟合(overfitting)，用于对抗过拟合的技术称为正则化(regularization)。在前面的章节中，有些读者可能在用Fashion-MNIST数据集做实验时已经观察到了这种过拟合现象。在实验中调整模型架构或超参数时会发现：如果有足够多的神经元、层数和训练迭代周期，模型最终可以在训练集上达到完美的精度，此时测试集的准确性却下降了。

4.4.1 训练误差和泛化误差

为了进一步讨论这一现象，我们需要了解训练误差和泛化误差。训练误差（trainingerror）是指，模型在训练数据集上计算得到的误差。

训练误差（trainingerror）是指，模型在训练数据集上计算得到的误差。泛化误差（generalizationerror）是指，模型应用在同样从原始样本的分布中抽取的无限多数据样本时，模型误差的期望。

问题是，我们永远不能准确地计算出泛化误差。这是因为无限多的数据样本是一个虚构的对象。在实际中，我们只能通过将模型应用于一个独立的测试集来估计泛化误差，该测试集由随机选取的、未曾在训练集中出现的数据样本构成。

下面的三个思维实验将有助于更好地说明这种情况。假设一个大学生正在努力准备期末考试。一个勤奋的学生会努力做好练习，并利用往年的考试题目来测试自己的能力。

一个勤奋的学生会努力做好练习，并利用往年的考试题目来测试自己的能力。尽管如此，在过去的考试题目上取得好成绩并不能保证他会在真正考试时发挥出色。例如，学生可能试图通过死记硬背考题的答案来做准备。他甚至可以完全记住过去考试的答案。另一名学生可能会通过试图理解给出某些答案的原因来做准备。在大多数情况下，后者会考得更好。

类似地，考虑一个简单地使用查表法来回答问题的模型。如果允许的输入集合是离散的并且相当小，那么也许在查看许多训练样本后，该方法将执行得很好。但当这个模型面对从未见过的例子时，它表现的可能比随机猜测好不到哪去。

但当这个模型面对从未见过的例子时，它表现的可能比随机猜测好不到哪去。这是因为输入空间太大了，远远不可能记住每一个可能的输入所对应的答案。例如，考虑28×28的灰度图像。如果每个像素可以取256个灰度值中的一个，则有256784个可能的图像。这意味着指甲大小的低分辨率灰度图像的数量比宇宙中的原子要多得多。即使我们可能遇到这样的数据，我们也不可能存储整个查找表。

最后，考虑对掷硬币的结果（类别0：正面，类别1：反面）进行分类的问题。假设硬币是公平的，无论我们想出什么算法，泛化误差始终是 $\cdot \frac { 1 } { 2 }$ 。然而，对于大多数算法，我们应该期望训练误差会更低(取决于运气)。

然而，对于大多数算法，我们应该期望训练误差会更低(取决于运气)。考虑数据集{0，1，1，1，0，1}。我们的算法不需要额外的特征，将倾向于总是预测多数类，从我们有限的样本来看，它似乎是1占主流。在这种情况下，总是预测类1的模型将产生 $\frac { 1 } { 3 }$ 的误差，这比我们的泛化误差要好得多。当我们逐渐增加数据量，正面比例明显偏离 $\ddots$ 的可能性将会降低，我们的训练误差将与泛化误差相匹配。

---

## 第 159 页

统计学习理论

由于泛化是机器学习中的基本问题，许多数学家和理论家毕生致力于研究描述这一现象的形式理论。在同名定理（eponymoustheorem）62中，格里文科和坎特利推导出了训练误差收敛到泛化误差的速率。在一系列开创性的论文中，Vapnik和Chervonenkis63将这一理论扩展到更一般种类的函数。这项工作为统计学习理论奠定了基础。

在我们目前已探讨、并将在之后继续探讨的监督学习情景中，我们假设训练数据和测试数据都是从相同的分布中独立提取的。这通常被称为独立同分布假设(i.i.d. assumption)，这意味着对数据进行采样的过程没有进行“记忆”。

assumption)，这意味着对数据进行采样的过程没有进行“记忆”。换句话说，抽取的第2个样本和第3个样本的相关性，并不比抽取的第2个样本和第200万个样本的相关性更强。

要成为一名优秀的机器学习科学家需要具备批判性思考能力。假设是存在漏洞的，即很容易找出假设失效的情况。如果我们根据从加州大学旧金山分校医学中心的患者数据训练死亡风险预测模型，并将其应用于马萨诸塞州综合医院的患者数据，结果会怎么样？这两个数据的分布可能不完全一样。此外，抽样过程可能与时间有关。比如当我们对微博的主题进行分类时，新闻周期会使得正在讨论的话题产生时间依赖性，从而违反独立性假设。

有时候我们即使轻微违背独立同分布假设，模型仍将继续运行得非常好。比如，我们有许多有用的工具已经应用于现实，如人脸识别、语音识别和语言翻译。毕竟，几乎所有现实的应用都至少涉及到一些违背独立同分布假设的情况。

有些违背独立同分布假设的行为肯定会带来麻烦。比如，我们试图只用来自大学生的人脸数据来训练一个人脸识别系统，然后想要用它来监测疗养院中的老人。这不太可能有效，因为大学生看起来往往与老年人有很大的不同。

在接下来的章节中，我们将讨论因违背独立同分布假设而引起的问题。

在接下来的章节中，我们将讨论因违背独立同分布假设而引起的问题。目前，即使认为独立同分布假设是理所当然的，理解泛化性也是一个困难的问题。此外，能够解释深层神经网络泛化性能的理论基础，也仍在继续困扰着学习理论领域最伟大的学者们。

当我们训练模型时，我们试图找到一个能够尽可能拟合训练数据的函数。但是如果它执行地“太好了”，而不能对看不见的数据做到很好泛化，就会导致过拟合。这种情况正是我们想要避免或控制的。深度学习中有许多启发式的技术旨在防止过拟合。

这种情况正是我们想要避免或控制的。深度学习中有许多启发式的技术旨在防止过拟合。

模型复杂性

当我们有简单的模型和大量的数据时，我们期望泛化误差与训练误差相近。当我们有更复杂的模型和更少的样本时，我们预计训练误差会下降，但泛化误差会增大。模型复杂性由什么构成是一个复杂的问题。一个模型是否能很好地泛化取决于很多因素。例如，具有更多参数的模型可能被认为更复杂，参数有更大取值范围的模型可能更为复杂。通常对于神经网络，我们认为需要更多训练迭代的模型比较复杂，而需要早停（earlystopping）的模型（即较少训练迭代周期）就不那么复杂。

我们很难比较本质上不同大类的模型之间（例如，决策树与神经网络）的复杂性。就目前而言，一条简单的经验法则相当有用：统计学家认为，能够轻松解释任意事实的模型是复杂的，而表达能力有限但仍能很好地解释数据的模型可能更有现实用途。在哲学上，这与波普尔的科学理论的可证伪性标准密切相关：如果一个理论能拟合数据，且有具体的测试可以用来证明它是错误的，那么它就是好的。这一点很重要，因为所有的统计估计都是事后归纳。也就是说，我们在观察事实之后进行估计，因此容易受到相关谬误的影响。目前，我们将把哲学放在一边，坚持更切实的问题。

62https://en.wikipedia.

目前，我们将把哲学放在一边，坚持更切实的问题。

62https://en.wikipedia.org/wiki/Glivenko%E2%80%93Cantelli\_theorem

63 https://en.wikipedia.org/wiki/Vapnik%E2%80%93Chervonenkis\_theory

---

## 第 160 页

本节为了给出一些直观的印象，我们将重点介绍几个倾向于影响模型泛化的因素。

1. 可调整参数的数量。当可调整参数的数量（有时称为自由度）很大时，模型往往更容易过拟合。

2. 参数采用的值。当权重的取值范围较大时，模型可能更容易过拟合。

3. 训练样本的数量。即使模型很简单，也很容易过拟合只包含一两个样本的数据集。而过拟合一个有数百万个样本的数据集则需要一个极其灵活的模型。

4.4.2 模型选择

在机器学习中，我们通常在评估几个候选模型后选择最终的模型。这个过程叫做模型选择。有时，需要进行比较的模型在本质上是完全不同的(比如，决策树与线性模型)。

有时，需要进行比较的模型在本质上是完全不同的(比如，决策树与线性模型)。又有时，我们需要比较不同的超参数设置下的同一类模型。

例如，训练多层感知机模型时，我们可能希望比较具有不同数量的隐藏层、不同数量的隐藏单元以及不同的激活函数组合的模型。为了确定候选模型中的最佳模型，我们通常会使用验证集。

验证集

原则上，在我们确定所有的超参数之前，我们不希望用到测试集。如果我们在模型选择过程中使用测试数据，可能会有过拟合测试数据的风险，那就麻烦大了。如果我们过拟合了训练数据，还可以在测试数据上的评估来判断过拟合。但是如果我们过拟合了测试数据，我们又该怎么知道呢？

因此，我们决不能依靠测试数据进行模型选择。

但是如果我们过拟合了测试数据，我们又该怎么知道呢？

因此，我们决不能依靠测试数据进行模型选择。然而，我们也不能仅仅依靠训练数据来选择模型，因为我们无法估计训练数据的泛化误差。

在实际应用中，情况变得更加复杂。虽然理想情况下我们只会使用测试数据一次，以评估最好的模型或比较一些模型效果，但现实是测试数据很少在使用一次后被丢弃。我们很少能有充足的数据来对每一轮实验采用全新测试集。

解决此问题的常见做法是将我们的数据分成三份，除了训练和测试数据集之外，还增加一个验证数据集（validationdataset)，也叫验证集(validation set)。但现实是验证数据和测试数据之间的边界模糊得令人担忧。

但现实是验证数据和测试数据之间的边界模糊得令人担忧。除非另有明确说明，否则在这本书的实验中，我们实际上是在使用应该被正确地称为训练数据和验证数据的数据集，并没有真正的测试数据集。因此，书中每次实验报告的准确度都是验证集准确度，而不是测试集准确度。

---

## 第 161 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\hat { y } = \sum _ { i = 0 } ^ { d } x ^ { i } w _ { i }\tag{4.4.1}
$$

K折交叉验证

当训练数据稀缺时，我们甚至可能无法提供足够的数据来构成一个合适的验证集。这个问题的一个流行的解决方案是采用K折交叉验证。这里，原始训练数据被分成K个不重叠的子集。然后执行K次模型训练和验证.每次在K－1个子集上进行训练，并在剩余的一个子集（在该轮中没有用于训练的子集）上进行验证。最后通过对K次实验的结果取平均来估计训练和验证误差。

4.4.3 欠拟合还是过拟合？

当我们比较训练和验证误差时，我们要注意两种常见的情况。首先，我们要注意这样的情况：训练误差和验证误差都很严重，但它们之间仅有一点差距。

首先，我们要注意这样的情况：训练误差和验证误差都很严重，但它们之间仅有一点差距。如果模型不能降低训练误差，这可能意味着模型过于简单（即表达能力不足)，无法捕获试图学习的模式。此外，由于我们的训练和验证误差之间的泛化误差很小，我们有理由相信可以用一个更复杂的模型降低训练误差。这种现象被称为欠拟合(underfitting)。

另一方面，当我们的训练误差明显低于验证误差时要小心，这表明严重的过拟合(overfitting)。注意，过拟合并不总是一件坏事。特别是在深度学习领域，众所周知，最好的预测模型在训练数据上的表现往往比在保留（验证）数据上好得多。

最终，我们通常更关心验证误差，而不是训练误差和验证误差之间的差距。

是否过拟合或欠拟合可能取决于模型复杂性和可用训练数据集的大小，这两个点将在下面进行讨论。

模型复杂性

为了说明一些关于过拟合和模型复杂性的经典直觉，我们给出一个多项式的例 $\vec { \mathcal { F } } _ { \circ }$ 给定由单个特征x和对应实数标签y组成的训练数据，我们试图找到下面的d阶多项式来估计标签y。

$$
\hat { y } = \sum _ { i = 0 } ^ { d } x ^ { i } w _ { i }\tag{4.4.

$$
\hat { y } = \sum _ { i = 0 } ^ { d } x ^ { i } w _ { i }\tag{4.4.1}
$$

这只是一个线性回归问题，我们的特征是x的幂给出的，模型的权重是 $w _ { i }$ 给出的，偏置是 $w _ { 0 }$ 给出的（因为对于所有的x都有 $x ^ { 0 } = 1 )$ 。由于这只是一个线性回归问题，我们可以使用平方误差作为我们的损失函数。

高阶多项式函数比低阶多项式函数复杂得多。高阶多项式的参数较多，模型函数的选择范围较广。因此在固定训练数据集的情况下，高阶多项式函数相对于低阶多项式的训练误差应该始终更低（最坏也是相等）。

事实上，当数据样本包含了x的不同值时，函数阶数等于数据样本数量的多项式函数可以完美拟合训练集。在图4.4.1中，我们直观地描述了多项式的阶数和欠拟合与过拟合之间的关系。

---

## 第 162 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.4.1:模型复杂度对欠拟合和过拟合的影响
Context: 143 数据集大小

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = 5 + 1 . 2 x - 3 . 4 \frac { x ^ { 2 } } { 2 ! } + 5 . 6 \frac { x ^ { 3 } } { 3 ! } + \epsilon \mathrm { w h e r e } \epsilon \sim \mathcal { N } ( 0 , 0 . 1 ^ { 2 } ) .\tag{4.4.2}
$$

图4.4.1:模型复杂度对欠拟合和过拟合的影响

数据集大小

另一个重要因素是数据集的大小。训练数据集中的样本越少，我们就越有可能（且更严重地）过拟合。随着训练数据量的增加，泛化误差通常会减小。此外，一般来说，更多的数据不会有什么坏处。对十固定的任务和数据分布，模型复杂性和数据集大小之间通常存在关系。给出更多的数据，我们可能会尝试拟合一个更复杂的模型。能够拟合更复杂的模型可能是有益的。如果没有足够的数据，简单的模型可能更有用。对于许多任务，深度学习只有在有数千个训练样本时才优于线性模型。

对于许多任务，深度学习只有在有数千个训练样本时才优于线性模型。从一定程度上来说，深度学习目前的生机要归功于廉价存储、互联设备以及数字化经济带来的海量数据集。

4.4.4 多项式回归

我们现在可以通过多项式拟合来探索这些概念。

生成数据集

给定x，我们将使用以下三阶多项式来生成训练和测试数据的标签：

$$
y = 5 + 1 . 2 x - 3 . 4 \frac { x ^ { 2 } } { 2 ! } + 5 . 6 \frac { x ^ { 3 } } { 3 ! } + \epsilon \mathrm { w h e r e } \epsilon \sim \mathcal { N } ( 0 , 0 . 1 ^ { 2 } ) .\tag{4.4.2}
$$

噪声项∈服从均值为0目标准差为0.1的正态分布。在优化的过程中，我们通常希望避免非常大的梯度值或损失值。这就是我们将特征从x调整为 $\textstyle { \frac { x ^ { i } } { i ! } }$ 的原因，这样可以避免很大的i带来的特别大的指数值。我们将为训练集和测试集各生成100个样本。

---

## 第 163 页

同样，存储在poly\_features中的单项式由gamma函数重新缩放，其中Γ(n) =(n-1)!。从生成的数据集中查看一下前2个样本，第一个值是与偏置相对应的常量特征。

---

## 第 164 页

对模型进行训练和测试

首先让我们实现一个函数来评估模型在给定数据集上的损失。



现在定义训练函数。

---

## 第 165 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 线性函数拟合(欠拟合)

[图像描述] part01_58db3dfa351e71490ab32b1b1625174c1e251af2b4a9dcfa6479bcd61bd61fbb.jpg

A line plot of machine-learning loss versus training epoch. The y-axis is labeled **loss** and uses a logarithmic scale, with ticks **10⁻³, 10⁻², 10⁻¹, 10⁰, 10¹, 10²**. The x-axis is labeled **epoch**, with ticks **100, 200, 300, 400**. A legend identifies **train** as a solid blue line and **test** as a dashed magenta line. Both curves drop steeply at first and then flatten; the train loss stays below the test loss for most of the plot, and the two nearly converge near epoch 400 at about **10⁻²**. Gridlines are visible. The chart illustrates training and test/validation loss curves, showing decreasing loss over time and a persistent but narrowing train–test gap.

三阶多项式函数拟合(正常)

我们将首先使用三阶多项式函数，它与数据生成函数的阶数相同。结果表明，该模型能有效降低训练损失和测试损失。学习到的模型参数也接近真实值w = [5,1.2, -3.4,5.6]。







线性函数拟合(欠拟合)

让我们再看看线性函数拟合，减少该模型的训练损失相对困难。在最后一个迭代周期完成后，训练损失仍然很高。当用来拟合非线性模式（如这里的三阶多项式函数）时，线性模型容易欠拟合。



weight:[[3.4049764 3.9939284]]

---

## 第 166 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 147 高阶多项式函数拟合(过拟合)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 在接下来的章节中，我们将继续讨论过拟合问题和处理这些问题的方法，例如权重衰减和dropout。

[图像描述] part01_159d3403a589b62b89d041ffe20fad14b1bc43caf5cc895ef473a7b7e1db7a4b.jpg

Line plot titled by axis labels only: **“loss”** on the y-axis and **“epoch”** on the x-axis. The y-axis uses a logarithmic scale with tick labels **10⁻³, 10⁻², 10⁻¹, 10⁰, 10¹, 10²**; x-axis ticks are **100, 200, 300, 400**. A grid is visible. The legend shows a solid blue line labeled **“train”** and a dashed magenta line labeled **“test.”** Both curves start high and drop sharply within the first few epochs, then plateau: the training loss is lower, flattening near **10¹** (slightly below), while test loss is higher and flatter near slightly above **10¹**. The plot is a typical machine-learning learning curve showing loss versus training epoch, indicating rapid early convergence and a persistent but modest train–test gap.

[图像描述] part01_ffe9964778e7c3adf59dbc48e91dbe385990ad4717d739334c3cbf9979e78cb1.jpg

The image is a line graph plotting **loss** (vertical axis, logarithmic scale from \(10^{-3}\) to \(10^{2}\)) against **epoch** (horizontal axis, labeled at 250, 500, 750, 1000, 1250, and 1500). A legend shows two curves: solid blue **train** and dashed magenta/purple **test**. Both losses fall sharply early and then flatten gradually; the train loss remains below the test loss throughout, with a persistent gap at later epochs. The graph visualizes machine-learning training and generalization behavior: the blue line is training loss, the dashed line is test/validation loss, and the log scale makes the long-term plateau visible. Visible text/OCR includes “loss,” “epoch,” “train,” “test,” “10²,” “10¹,” “10⁰,” “10⁻¹,” “10⁻²,” “10⁻³,” and the epoch tick labels.

高阶多项式函数拟合(过拟合)

现在，让我们尝试使用一个阶数过高的多项式来训练模型。在这种情况下，没有足够的数据用于学到高阶系数应该具有接近于零的值。因此，这个过于复杂的模型会轻易受到训练数据中噪声的影响。虽然训练损失可以有效地降低，但测试损失仍然很高。结果表明，复杂模型对数据造成了过拟合。







在接下来的章节中，我们将继续讨论过拟合问题和处理这些问题的方法，例如权重衰减和dropout。

---

## 第 167 页

小结

· 欠拟合是指模型无法继续减少训练误差。过拟合是指训练误差远小于验证误差。

• 由于不能基于训练误差来估计泛化误差，因此简单地最小化训练误差并不一定意味着泛化误差的减小。机器学习模型需要注意防止过拟合，即防止泛化误差过大。

· 验证集可以用于模型选择，但不能过于随意地使用它。

· 我们应该选择一个复杂度适当的模型，避免使用数量不足的训练样本。

练习

1. 这个多项式回归问题可以准确地解出吗？提示：使用线性代数。

2. 考虑多项式的模型选择。

1.

这个多项式回归问题可以准确地解出吗？提示：使用线性代数。

2. 考虑多项式的模型选择。

1. 绘制训练损失与模型复杂度（多项式的阶数）的关系图。观察到了什么？需要多少阶的多项式才能将训练损失减少到0?

2. 在这种情况下绘制测试的损失图。

3. 生成同样的图，作为数据量的函数。

3. 如果不对多项式特征x进行标准化(1/i!)，会发生什么事情？能用其他方法解决这个问题吗?

4. 泛化误差可能为零吗?

Discussions64

4.5 权重衰减

前一节我们描述了过拟合的问题，本节我们将介绍一些正则化模型的技术。我们总是可以通过去收集更多的训练数据来缓解过拟合。

我们总是可以通过去收集更多的训练数据来缓解过拟合。但这可能成本很高，耗时颇多，或者完全超出我们的控制，因而在短期内不可能做到。假设我们已经拥有尽可能多的高质量数据，我们便可以将重点放在正则化技术上。

回想一下，在多项式回归的例子（4.4节）中，我们可以通过调整拟合多项式的阶数来限制模型的容量。实际上，限制特征的数量是缓解过拟合的一种常用技术。然而，简单地丢弃特征对这项工作来说可能过于生硬。我们继续思考多项式回归的例子，考虑高维输入可能发生的情况。多项式对多变量数据的自然扩展称为单项式(monomials)，也可以说是变量幂的乘积。单项式的阶数是幂的和。

多项式对多变量数据的自然扩展称为单项式(monomials)，也可以说是变量幂的乘积。单项式的阶数是幂的和。例如， $x _ { 1 } ^ { 2 } x _ { 2 }$ 和 $\lceil x _ { 3 } x _ { 5 } ^ { 2 }$ 都是3次单项式。

注意，随着阶数d的增长，带有阶数d的项数迅速增加。给定k个变量，阶数为d的项的个数为 $\binom { k - 1 + d } { k - 1 }$ ,即 $C _ { k - 1 + d } ^ { k - 1 } =$ $\frac { ( k - 1 + d ) ! } { ( d ) ! ( k - 1 ) !

即 $C _ { k - 1 + d } ^ { k - 1 } =$ $\frac { ( k - 1 + d ) ! } { ( d ) ! ( k - 1 ) ! }$ 。因此即使是阶数上的微小变化，比如从2到3，也会显著增加我们模型的复杂性。仅仅通过简单的限制特征数量(在多项式回归中体现为限制阶数)，可能仍然使模型在过简单和过复杂中徘徊，我们需要一个更细粒度的工具来调整函数的复杂性，使其达到一个合适的平衡位置。##范数与权重衰减

在2.3.10节中，我们已经描述 $\overrightarrow { \Gamma } L _ { 2 }$ 范数和 $L _ { 1 }$ 范数，它们是更为一般的 $L _ { p }$ 范数的特殊情况。

64https://discuss.d21.ai/t/1806

---

## 第 168 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { w } \gets ( 1 - \eta \lambda ) \mathbf { w } - \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \mathbf { x } ^ { ( i ) } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) .\tag{4.5.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L ( \mathbf { w } , b ) + \frac { \lambda } { 2 } \| \mathbf { w } \| ^ { 2 } ,\tag{4.5.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \frac { 1 } { 2 } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) ^ { 2 } .\tag{4.5.1}
$$

在训练参数化机器学习模型时，权重衰减（weightdecay）是最广泛使用的正则化的技术之一，它通常也被称为 $L _ { 2 }$ 正则化。这项技术通过函数与零的距离来衡量函数的复杂度，因为在所有函数f中，函数 $\boldsymbol { \cdot } \boldsymbol { f } = 0$ (所有输入都得到值0）在某种意义上是最简单的。但是我们应该如何精确地测量一个函数和零之间的距离呢？没有一个正确的答案。事实上，函数分析和巴拿赫空间理论的研究，都在致力于回答这个问题。

一种简单的方法是通过线性函数 $f ( \mathbf { x } ) = \mathbf { w } ^ { \top } \mathbf { x }$ 中的权重向量的某个范数来度量其复杂性，例如 $\| \mathbf { w } \| ^ { 2 }$ 。

要保证权重向量比较小，最常用方法是将其范数作为惩罚项加到最小化损失的问题中。将原来的训练目标最小化训练标签上的预测损失，调整为最小化预测损失和惩罚项之和。现在，如果我们的权重向量增长的太大，我们的学习算法可能会更集中于最小化权重范数|w|2。这正是我们想要的。让我们回顾一下3.1节中的线性回归例子。我们的损失由下式给出：

$$
L ( \mathbf { w } , b ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \frac { 1 } { 2 } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) ^ { 2 } .\tag{4.5.

\tag{4.5.1}
$$

回想一下， $\mathbf { x } ^ { ( i ) }$ 是样本i的特征， $\boldsymbol y ^ { ( i ) }$ 是样本i的标签， $( { \bf w } , b )$ 是权重和偏置参数。为了惩罚权重向量的大小，我们必须以某种方式在损失函数中添加 $\| \mathbf { w } \|$ 12，但是模型应该如何平衡这个新的额外惩罚的损失？实际上，我们通过正则化常数λ来描述这种权衡，这是一个非负超参数，我们使用验证数据拟合：

$$
L ( \mathbf { w } , b ) + \frac { \lambda } { 2 } \| \mathbf { w } \| ^ { 2 } ,\tag{4.5.2}
$$

对于 $\lambda = 0 ,$ ，我们恢复了原来的损失函数。对于 $\backslash > 0 _ { i }$ ，我们限制 $\left\| \mathbf { w } \right\|$ 的大小。

$ ，我们恢复了原来的损失函数。对于 $\backslash > 0 _ { i }$ ，我们限制 $\left\| \mathbf { w } \right\|$ 的大小。这里我们仍然除以2：当我们取一个二次函数的导数时，2和 $1 / 2$ 会抵消，以确保更新表达式看起来既漂亮又简单。为什么在这里我们使用平方范数而不是标准范数(即欧几里得距离)？我们这样做是为了便于计算。通过平方 $L _ { 2 }$ 范数，我们去掉平方根，留下权重向量每个分量的平方和。这使得惩罚的导数很容易计算：导数的和等于和的导数。

此外，为什么我们首先使用 $L _ { 2 }$ 范数，而不是 $L _ { 1 }$ 范数。事实上，这个选择在整个统计领域中都是有效的和受欢迎的。

事实上，这个选择在整个统计领域中都是有效的和受欢迎的。 $L _ { 2 }$ 正则化线性模型构成经典的岭回归（ridgeregression）算法， $L _ { 1 }$ 正则化线性回归是统计学中类似的基本模型，通常被称为套索回归（lasso regression)。使用 $L _ { 2 }$ 范数的一个原因是它对权重向量的大分量施加了巨大的惩罚。这使得我们的学习算法偏向于在大量特征上均匀分布权重的模型。在实践中，这可能使它们对单个变量中的观测误差更为稳定。相比之下， $L _ { 1 }$ 惩罚会导致模型将权重集中在一小部分特征上，而将其他权重清除为零。这称为特征选择(feature selection)，这可能是其他场景下需要的。

使用与(3.1.

这称为特征选择(feature selection)，这可能是其他场景下需要的。

使用与(3.1.10)中的相同符号， $L _ { 2 }$ 正则化回归的小批量随机梯度下降更新如下式：

$$
\mathbf { w } \gets ( 1 - \eta \lambda ) \mathbf { w } - \frac { \eta } { | \mathcal { B } | } \sum _ { i \in \mathcal { B } } \mathbf { x } ^ { ( i ) } \left( \mathbf { w } ^ { \top } \mathbf { x } ^ { ( i ) } + b - y ^ { ( i ) } \right) .\tag{4.5.3}
$$

根据之前章节所讲的，我们根据估计值与观测值之间的差异来更新 ${ \bf w } _ { \mathrm { o } }$ 然而，我们同时也在试图将w的大小缩小到零。这就是为什么这种方法有时被称为权重衰减。

这就是为什么这种方法有时被称为权重衰减。我们仅考虑惩罚项，优化算法在训练的每一步衰减权重。与特征选择相比，权重衰减为我们提供了一种连续的机制来调整函数的复杂度。较小的λ值对应较少约束的 $\mathbf { w }$ ，而较大的λ值对w的约束更大。

是否对相应的偏置6²进行惩罚在不同的实践中会有所不同，在神经网络的不同层中也会有所不同。通常，网络输出层的偏置项不会被正则化。

---

## 第 169 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = 0 . 0 5 + \sum _ { i = 1 } ^ { d } 0 . 0 1 x _ { i } + \epsilon \mathrm { w h e r e } \epsilon \sim \mathcal { N } ( 0 , 0 . 0 1 ^ { 2 } ) .\tag{4.5.4}
$$

4.5.1 高维线性回归

我们通过一个简单的例子来演示权重衰减。



首先，我们像以前一样生成一些数据，生成公式如下：

$$
y = 0 . 0 5 + \sum _ { i = 1 } ^ { d } 0 . 0 1 x _ { i } + \epsilon \mathrm { w h e r e } \epsilon \sim \mathcal { N } ( 0 , 0 . 0 1 ^ { 2 } ) .\tag{4.5.4}
$$

我们选择标签是关于输入的线性函数。标签同时被均值为0，标准差为0.01高斯噪声破坏。为了使过拟合的效果更加明显，我们可以将问题的维数增加到d=200，并使用一个只包含20个样本的小训练集。

4.5.2 从零开始实现

下面我们将从头开始实现权重衰减，只需将 $L _ { 2 }$ 的平方惩罚添加到原始目标函数中。

初始化模型参数

首先，我们将定义一个函数来随机初始化模型参数。

---

## 第 170 页

定义L2范数惩罚

实现这一惩罚最方便的方法是对所有项求平方后并将它们求和。



定义训练代码实现

下面的代码将模型拟合训练数据集，并在测试数据集上进行评估。从3节以来，线性网络和平方损失没有变化，所以我们通过d21.1inreg和d21.squared\_loss导入它们。唯一的变化是损失现在包括了惩罚项。



忽略正则化直接训练

我们现在用1ambd =0禁用权重衰减后运行这个代码。注意，这里训练误差有了减少，但测试误差没有减少，这意味着出现了严重的过拟合。

---

## 第 171 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4. 多层感知机 使用权重衰减

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: w的L2范数是：0.3556520938873291 4.5.3 简洁实现

[图像描述] part01_c6d6db56e8ef864baf3b9526b2cae9bcfdc57ee5a4384f6db492ff9515f4e2a2.jpg

Line plot with a logarithmic y-axis labeled “loss” and x-axis labeled “epochs.” Visible y-axis ticks are \(10^2\), \(10^0\), \(10^{-2}\), and \(10^{-4}\); x-axis ticks are 20, 40, 60, 80, 100. A solid blue line labeled “train” decreases steadily on the log scale from roughly \(10^{1.5}\) near epoch 10 to about \(10^{-5}\) at epoch 100. A dashed purple horizontal line labeled “test” remains near \(10^2\) across epochs. A legend in the lower left shows “train” as a blue solid line and “test” as a purple dashed line. The grid is visible. Educational meaning: training loss falls exponentially with epochs, while test loss stays constant and much higher, suggesting poor generalization or an unchanging evaluation metric.

[图像描述] part01_df022f637fd771c3f507ec075e08d5774180ec49e814fd59159cfad632fd3a67.jpg

A line chart titled by axis labels only: y-axis “loss” on a logarithmic scale with ticks \(10^{-2}, 10^0, 10^2\); x-axis “epochs” with ticks 20, 40, 60, 80, 100. Legend: solid blue line = “train,” dashed magenta line = “test.”

The blue training-loss curve begins near \(10^1\) and falls steeply, reaching roughly \(10^{-3}\) and flattening after about 50 epochs. The magenta test-loss curve starts near \(10^2\) and decreases steadily on the log scale to about \(10^{-1}\) at 100 epochs, without flattening. The chart shows a large train–test gap, with training loss much lower than test loss, indicating poorer test/generalization performance despite continued improvement in test loss. It is a typical machine-learning learning curve on a semilog plot.

使用权重衰减

下面，我们使用权重衰减来运行代码。注意，在这里训练误差增大，但测试误差减小。这正是我们期望从正则化中得到的效果。

train(lambd=3)

w的L2范数是：0.3556520938873291

4.5.3 简洁实现

由于权重衰减在神经网络优化中很常用，深度学习框架为了便于我们使用权重衰减，将权重衰减集成到优化算法中，以便与任何损失函数结合使用。此外，这种集成还有计算上的好处，允许在不增加任何额外的计算开销的情况下向算法中添加权重衰减。由于更新的权重衰减部分仅依赖于每个参数的当前值，因此优化器必须至少接触每个参数一次。

在下面的代码中，我们在实例化优化器时直接通过weight\_decay指定weight decay超参数。默认情况下，Py-Torch同时衰减权重和偏移。这里我们只为权重设置了weight\_decay，所以偏置参数b不会衰减。

---

## 第 172 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 154

[图像描述] part01_61996d22a6bb0f7331a09e7095f1f8a9e2fb2b6d7b90d04f356fb6f1a732ceb4.jpg

A line chart titled by its axes only: x-axis “epochs” (ticks 20–100) and y-axis “loss” on a logarithmic scale (ticks \(10^0, 10^{-3}, 10^{-6}, 10^{-9}\)). A legend shows a solid blue line labeled “train” and a dashed magenta line labeled “test.” The training loss decreases steeply from above \(10^0\) at early epochs to below \(10^{-9}\) by epoch 100. The test loss remains a flat dashed horizontal line near the top of the plot, apparently above \(10^0\), across all epochs. The chart illustrates a large and growing train–test gap: training loss approaches zero while test loss does not improve, a common visualization of overfitting or poor generalization in machine-learning training curves.

这些图看起来和我们从零开始实现权重衰减时的图相同。然而，它们运行得更快，更容易实现。对于更复杂的问题，这一好处将变得更加明显。

---

## 第 173 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part01_15dbd013b765fa1e758401a98a93de8d7c425806b4707b157e4a300c4e93b40c.jpg

Line plot of **loss** (y-axis, logarithmic scale labeled 10², 10⁰, 10⁻²) versus **epochs** (x-axis, ticks 20, 40, 60, 80, 100), with a grid. Legend: **train** = solid blue line; **test** = dashed magenta line. The train loss falls steeply from early epochs and plateaus near the bottom after roughly epoch 35–40. The test loss starts near 10² and decreases steadily across the shown epochs, remaining much higher than train loss at epoch 100. The plot illustrates training versus test loss over time on a log scale, showing a large and persistent train–test generalization gap; no title is visible.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: w的L2范数：0.3890590965747833 到目前为止，我们只接触到一个简单线性函数的概念。此外，由什么构成一个简单的非线性函数可能是一个更复杂的问题。例如，再生核希尔伯特空间（RKHS）65允许在非线性环境中应用为线性函数引入的工具。不幸的是，基于RKHS的算法往往难以应用到大型、高维的数据。在这本书中，我们将默认使用简单的启发式方法，即在深层网络的所有层上应用权重衰减。

w的L2范数：0.3890590965747833



到目前为止，我们只接触到一个简单线性函数的概念。此外，由什么构成一个简单的非线性函数可能是一个更复杂的问题。例如，再生核希尔伯特空间（RKHS）65允许在非线性环境中应用为线性函数引入的工具。不幸的是，基于RKHS的算法往往难以应用到大型、高维的数据。在这本书中，我们将默认使用简单的启发式方法，即在深层网络的所有层上应用权重衰减。

小结

· 正则化是处理过拟合的常用方法：在训练集的损失函数中加入惩罚项，以降低学习到的模型的复杂度。

· 保持模型简单的一个特别的选择是使用 $L _ { 2 }$ 惩罚的权重衰减。

· 保持模型简单的一个特别的选择是使用 $L _ { 2 }$ 惩罚的权重衰减。这会导致学习算法更新步骤中的权重衰减。

· 权重衰减功能在深度学习框架的优化器中提供。

·在同一训练代码实现中，不同的参数集可以有不同的更新行为。

练习

1. 在本节的估计问题中使用λ的值进行实验。绘制训练和测试精度关于λ的函数。观察到了什么？

2. 使用验证集来找到最佳值 $\displaystyle \lambda _ { \circ }$ 它真的是最优值吗？这有关系吗?

3. 如果我们使用 $\sum _ { i } | w _ { i } \rrangle$ 作为我们选择的惩罚 $( L _ { 1 }$ 正则化)，那么更新方程会是什么样子?

4.

4. 我们知道 $\lVert \mathbf { w } \rVert ^ { 2 } = \mathbf { w } ^ { \top } \mathbf { w } _ { \mathfrak { c } }$ 能找到类似的矩阵方程吗（见2.3.10节中的Frobenius范数)？

5. 回顾训练误差和泛化误差之间的关系。除了权重衰减、增加训练数据、使用适当复杂度的模型之外，还能想出其他什么方法来处理过拟合？

65 https://en.wikipedia.org/wiki/Reproducing\_kernel\_Hilbert\_space

---

## 第 174 页

6. 在贝叶斯统计中，我们使用先验和似然的乘积，通过公式 $P ( w \mid x ) \propto P ( x \mid w ) P ( w )$ 得到后验。如何得到带正则化的 $P ( w ) ?$

Discussions66

4.6 暂退法 (Dropout)

在4.5节中，我们介绍了通过惩罚权重的 $L _ { 2 }$ 范数来正则化统计模型的经典方法。在概率角度看，我们可以通过以下论证来证明这一技术的合理性：我们已经假设了一个先验，即权重的值取自均值为0的高斯分布。更直观的是，我们希望模型深度挖掘特征，即将其权重分散到许多特征中，而不是过于依赖少数潜在的虚假关联。

4.6.

4.6.1 重新审视过拟合

当面对更多的特征而样本不足时，线性模型往往会过拟合。相反，当给出更多样本而不是特征，通常线性模型不会过拟合。不幸的是，线性模型泛化的可靠性是有代价的。简单地说，线性模型没有考虑到特征之间的交互作用。对于每个特征，线性模型必须指定正的或负的权重，而忽略其他特征。

泛化性和灵活性之间的这种基本权衡被描述为偏差-方差权衡(bias-variancetradeoff)。线性模型有很高的偏差：它们只能表示一小类函数。然而，这些模型的方差很低：它们在不同的随机数据样本上可以得出相似的结果。

深度神经网络位于偏差-方差谱的另一端。

深度神经网络位于偏差-方差谱的另一端。与线性模型不同，神经网络并不局限于单独查看每个特征，而是学习特征之间的交互。例如，神经网络可能推断“尼日利亚”和“西联汇款”一起出现在电子邮件中表示垃圾邮件，但单独出现则不表示垃圾邮件。

即使我们有比特征多得多的样本，深度神经网络也有可能过拟合。2017年，一组研究人员通过在随机标记的图像上训练深度网络。这展示了神经网络的极大灵活性，因为人类很难将输入和随机标记的输出联系起来.但通过随机梯度下降优化的神经网络可以完美地标记训练集中的每一幅图像。想一想这意味着什么？

想一想这意味着什么？假设标签是随机均匀分配的，并且有10个类别，那么分类器在测试数据上很难取得高于10%的精度，那么这里的泛化差距就高达90%，如此严重的过拟合。

深度网络的泛化性质令人费解，而这种泛化性质的数学基础仍然是悬而未决的研究问题。我们鼓励喜好研究理论的读者更深入地研究这个主题。本节，我们将着重对实际工具的探究，这些工具倾向于改进深层网络的泛化性。

66 https://discuss.d21.ai/t/1808

---

## 第 175 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
h ^ { \prime } = \left\{ { \begin{array} { l l } { 0 } & { \nparallel \nparallel \nwarrow 3 \nparallel p } \\
 { \qquad h } & { \nparallel \nparallel ^ { \prime } \nparallel ^ { \ast } \rule { 0 ex } { 5 ex } } \end{array} } \right.\tag{4.6.1}
$$

4.6.2 扰动的稳健性

在探究泛化性之前，我们先来定义一下什么是一个“好”的预测模型？我们期待“好”的预测模型能在未知的数据上有很好的表现：经典泛化理论认为，为了缩小训练和测试性能之间的差距，应该以简单的模型为目标。简单性以较小维度的形式展现，我们在4.4节讨论线性模型的单项式函数时探讨了这一点。此外，正如我们在4.5节中讨论权重衰减 $\left( \boldsymbol { L _ { 2 } } \boldsymbol { \overline { { \mathrm { I E } } } } \boldsymbol { \mathfrak { M } } \boldsymbol { \| \mathcal { H } } \right)$ 时看到的那样，参数的范数也代表了一种有用的简单性度量。

简单性的另一个角度是平滑性，即函数不应该对其输入的微小变化敏感。例如，当我们对图像进行分类时，我们预计向像素添加一些随机噪声应该是基本无影响的。1995年，克里斯托弗·毕晓普证明了具有输入噪声的训练等价于Tikhonov正则化(Bishop,1995)。这项工作用数学证实了“要求函数光滑”和“要求函数对输入的随机噪声具有适应性”之间的联系。

然后在2014年，斯里瓦斯塔瓦等人(Srivastava et al., 2014)就如何将毕晓普的想法应用于网络的内部层提出了一个想法：在训练过程中，他们建议在计算后续层之前向网络的每一层注入噪声。

因为当训练一个有多层的深层网络时，注入噪声只会在输入-输出映射上增强平滑性。

这个想法被称为暂退法(dropout)。暂退法在前向传播过程中，计算每一内部层的同时注入噪声，这已经成为训练神经网络的常用技术。这种方法之所以被称为暂退法，因为我们从表面上看是在训练过程中丢弃（dropout)一些神经 $\scriptstyle { \overline { { \pi } } } _ { \circ }$ 在整个训练过程的每一次迭代中，标准暂退法包括在计算下一层之前将当前层中的一些节点置零。

需要说明的是，暂退法的原始论文提到了一个关于有性繁殖的类比：神经网络过拟合与每一层都依赖于前一层激活值相关，称这种情况为“共适应性”。作者认为，暂退法会破坏共适应性，就像有性生殖会破坏共适应的基因一样。

那么关键的挑战就是如何注入这种噪声。一种想法是以一种无偏向（unbiased）的方式注入噪声。这样在固定住其他层时，每一层的期望值等于没有噪音时的值。

在毕晓普的工作中，他将高斯噪声添加到线性模型的输入中。在每次训练迭代中，他将从均值为零的分布∈～${ \mathcal { N } } ( 0 , \sigma ^ { 2 } )$ 采样噪声添加到输 ${ \displaystyle \lambda ,

\sigma ^ { 2 } )$ 采样噪声添加到输 ${ \displaystyle \lambda , } \mathbf { x } ,$ 从而产生扰动点 ${ \bf x } ^ { \prime } = { \bf x } + \epsilon { \bf \Delta }$ ，预期是 $E [ \mathbf { x } ^ { \prime } ] = \mathbf { x } _ { \mathrm { { c } } }$

在标准暂退法正则化中，通过按保留（未丢弃）的节点的分数进行规范化来消除每一层的偏差。换言之，每个中间活性值h以暂退概率p由随机变量h'′替换，如下所示:

$$
h ^ { \prime } = \left\{ { \begin{array} { l l } { 0 } & { \nparallel \nparallel \nwarrow 3 \nparallel p } \\
 { \qquad h } & { \nparallel \nparallel ^ { \prime } \nparallel ^ { \ast } \rule { 0 ex } { 5 ex } } \end{array} } \right.\tag{4.6.

\tag{4.6.1}
$$

根据此模型的设计，其期望值保持不变，即 $E [ h ^ { \prime } ] = h _ { \tt c }$

4.6.3 实践中的暂退法

回想一下图4.1.1中带有1个隐藏层和5个隐藏单元的多层感知机。当我们将暂退法应用到隐藏层，以p的概率将隐藏单元置为零时，结果可以看作一个只包含原始神经元子集的网络。比如在图4.6.1中，删除了 $h _ { 2 }$ 和 $\mathrm { { I } } h _ { 5 }$ 因此输出的计算不再依赖 $\mp h _ { 2 } \Re { h _ { 5 } }$ ，并且它们各自的梯度在执行反向传播时也会消失。这样，输出层的计算不能过度依赖于 $h _ { 1 } , \ldots , h _ { 5 }$ 的任何一个元素。

---

## 第 176 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.6.1: dropout前后的多层感知机
Context: 157 通常，我们在测试时不用暂退法。给定一个训练好的模型和一个新的样本，我们不会丢弃任何节点，因此不需要标准化。然而也有一些例外：一些研究人员在测试时使用暂退法，用于估计神经网络预测的“不确定性”：如果通过许多不同的暂退法遮盖后得到的预测结果都是一致的，那么我们可以说网络发挥更稳定。

图4.6.1: dropout前后的多层感知机

通常，我们在测试时不用暂退法。给定一个训练好的模型和一个新的样本，我们不会丢弃任何节点，因此不需要标准化。然而也有一些例外：一些研究人员在测试时使用暂退法，用于估计神经网络预测的“不确定性”：如果通过许多不同的暂退法遮盖后得到的预测结果都是一致的，那么我们可以说网络发挥更稳定。

4.6.4 从零开始实现

要实现单层的暂退法函数，我们从均匀分布U[0,1]中抽取样本，样本数与这层神经网络的维度一致。然后我们保留那些对应样本大于p的节点，把剩下的丢弃。

然后我们保留那些对应样本大于p的节点，把剩下的丢弃。

在下面的代码中，我们实现dropout\_layer函数，该函数以dropout的概率丢弃张量输入x中的元素，如上所述重新缩放剩余部分：将剩余部分除以1.0-dropout。



我们可以通过下面几个例子来测试dropout\_layer函数。我们将输入x通过暂退法操作，暂退概率分别为0、0.5和1。

---

## 第 177 页

定义模型参数

同样，我们使用3.5节中引入的Fashion-MNIST数据集。我们定义具有两个隐藏层的多层感知机，每个隐藏层包含256个单元。



定义模型

我们可以将暂退法应用于每个隐藏层的输出(在激活函数之后），并且可以为每一层分别设置暂退概率：常见的技巧是在靠近输入层的地方设置较低的暂退概率。下面的模型将第一个和第二个隐藏层的暂退概率分别设置为0.2和0.5，并且暂退法只在训练期间有效。



(continues on next page)

---

## 第 178 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 160

[图像描述] part01_beec8815ccbff692c9af3fe557a6a00dab0c84d3101f7b57a9fd88b414d324ba.jpg

Line chart showing a model’s training and test performance over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the y-axis has ticks at 0.4, 0.6, and 0.8, with a grid.

Legend text/OCR:
- “train loss” — solid blue line
- “train acc” — dashed magenta line
- “test acc” — dash-dot green line

Curves: train loss starts near 0.86, drops sharply to about 0.52 by epoch 2, then declines gradually to about 0.32 by epoch 10. Train accuracy starts near 0.68, rises to about 0.80 by epoch 2, then reaches about 0.88. Test accuracy starts near 0.80, dips slightly around epoch 2, then gradually rises to about 0.86 with minor fluctuations.

Technical meaning: training diagnostics for a classification model; loss decreases while accuracy increases, with train accuracy slightly above test accuracy, indicating good learning and only a small generalization gap.

(continued from previous page)

训练和测试

这类似于前面描述的多层感知机训练和测试。

---

## 第 179 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 4.6. 暂退法(Dropout)

[图像描述] part01_b6a977e6c56b17ec9876ecc16f34e760470bb1941120d8b95229279e98dc5eb5.jpg

Line graph (no title) showing model learning curves over 10 epochs. X-axis label: “epoch” with ticks 2, 4, 6, 8, 10. Y-axis has ticks 0.4, 0.6, 0.8 but no label; gridlines are visible. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Train loss starts above 0.9 at epoch 1, drops sharply to about 0.57 by epoch 2, then declines gradually to about 0.34 by epoch 10. Train accuracy starts near 0.58, rises steeply to about 0.79 at epoch 2, then plateaus around 0.87–0.88. Test accuracy starts around 0.74, rises to about 0.8 by epoch 2 and generally tracks train accuracy, reaching roughly 0.86–0.87 with a small dip near epoch 8.

Technically, the plot illustrates convergence: loss decreases while training and test accuracy improve and stabilize, with test accuracy close to train accuracy, suggesting little overfitting.

4.6.5 简洁实现

对于深度学习框架的高级API，我们只需在每个全连接层之后添加一个Dropout层，将暂退概率作为唯一的参数传递给它的构造函数。在训练时，Dropout层将根据指定的暂退概率随机丢弃上一层的输出（相当于下一层的输入)。在测试时，Dropout层仅传递数据。



接下来，我们对模型进行训练和测试。

---

## 第 180 页

小结

· 暂退法在前向传播过程中，计算每一内部层的同时丢弃一些神经元。

·暂退法可以避免过拟合，它通常与控制权重向量的维数和大小结合使用的。

·暂退法将活性值h替换为具有期望值h的随机变量。

· 暂退法仅在训练期间使用。

练习

1. 如果更改第一层和第二层的暂退法概率，会发生什么情况？具体地说，如果交换这两个层，会发生什么情况？设计一个实验来回答这些问题，定量描述该结果，并总结定性的结论。

2. 增加训练轮数，并将使用暂退法和不使用暂退法时获得的结果进行比较。

3.

增加训练轮数，并将使用暂退法和不使用暂退法时获得的结果进行比较。

3. 当应用或不应用暂退法时，每个隐藏层中激活值的方差是多少？绘制一个曲线图，以显示这两个模型的每个隐藏层中激活值的方差是如何随时间变化的。

4. 为什么在测试时通常不使用暂退法?

5. 以本节中的模型为例，比较使用暂退法和权重衰减的效果。如果同时使用暂退法和权重衰减，会发生什么情况？结果是累加的吗？收益是否减少(或者说更糟)？它们互相抵消了吗？

6. 如果我们将暂退法应用到权重矩阵的各个权重，而不是激活值，会发生什么？

7.

如果我们将暂退法应用到权重矩阵的各个权重，而不是激活值，会发生什么？

7. 发明另一种用于在每一层注入随机噪声的技术，该技术不同于标准的暂退法技术。尝试开发一种在Fashion-MNIST数据集（对于固定架构）上性能优于暂退法的方法。

Discussions67

4.7 前向传播、反向传播和计算图

我们已经学习了如何用小批量随机梯度下降训练模型。然而当实现该算法时，我们只考虑了通过前向传播(forwardpropagation）所涉及的计算。在计算梯度时，我们只调用了深度学习框架提供的反向传播函数，而不知其所以然。

梯度的自动计算（自动微分）大大简化了深度学习算法的实现。

梯度的自动计算（自动微分）大大简化了深度学习算法的实现。在自动微分之前，即使是对复杂模型的微小调整也需要手工重新计算复杂的导数，学术论文也不得不分配大量页面来推导更新规则。本节将通过一些基本的数学和计算图，深入探讨反向传播的细节。首先，我们将重点放在带权重衰减（L₂正则化）的单隐藏层多层感知机上。

67 https://discuss.d21.ai/t/1813

---

## 第 181 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { h } = \phi ( \mathbf { z } ) .\tag{4.7.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L = l ( \mathbf { o } , y ) .\tag{4.7.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { 0 } = \mathbf { W } ^ { ( 2 ) } \mathbf { h } . } \end{array}\tag{4.7.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { { \bf z } = { \bf W } ^ { ( 1 ) } { \bf x } , } \end{array}\tag{4.7.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
J = L + s .\tag{4.7.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
s = \frac { \lambda } { 2 } \left( \| \mathbf { W } ^ { ( 1 ) } \| _ { F } ^ { 2 } + \| \mathbf { W } ^ { ( 2 ) } \| _ { F } ^ { 2 } \right) ,\tag{4.7.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.7.1: 前向传播的计算图
Context: 绘制计算图有助于我们可视化计算中操作符和变量的依赖关系。图4.7.1是与上述简单网络相对应的计算图，其中正方形表示变量，圆圈表示操作符。左下角表示输入，右上角表示输出。注意显示数据流的箭头方向主要是向右和向上的。 4.7. 前向传播、反向传播和计算图

4.7.1 前向传播

前向传播（forwardpropagation或forwardpass）指的是：按顺序（从输入层到输出层）计算和存储神经网络中每层的结果。

我们将一步步研究单隐藏层神经网络的机制，为了简单起见，我们假设输入样本是 $\mathbf { x } \in \mathbb { R } ^ { d }$ ，并且我们的隐藏层不包括偏置项。这里的中间变量是：

$$
\begin{array} { r } { { \bf z } = { \bf W } ^ { ( 1 ) } { \bf x } , } \end{array}\tag{4.7.1}
$$

其中 $\mathbf { W } ^ { ( 1 ) } \in \mathbb { R } ^ { h \times d }$ 是隐藏层的权重参数。

7.1}
$$

其中 $\mathbf { W } ^ { ( 1 ) } \in \mathbb { R } ^ { h \times d }$ 是隐藏层的权重参数。将中间变 $\frac { \sinh } { \operatorname { E x } } \in \mathbb { R } ^ { h }$ 通过激活函数φ后，我们得到长度为h的隐藏激活向量:

$$
\mathbf { h } = \phi ( \mathbf { z } ) .\tag{4.7.2}
$$

隐藏变量h也是一个中间变量。假设输出层的参数只有权重 $\mathbf { W } ^ { ( 2 ) } \in \mathbb { R } ^ { q \times h }$ ，我们可以得到输出层变量，它是一个长度为 $\boldsymbol { \vert q }$ 的向量：

$$
\begin{array} { r } { \mathbf { 0 } = \mathbf { W } ^ { ( 2 ) } \mathbf { h } . } \end{array}\tag{4.7.3}
$$

假设损失函数为l，样本标签为 $\mid y ,

} \end{array}\tag{4.7.3}
$$

假设损失函数为l，样本标签为 $\mid y ,$ 我们可以计算单个数据样本的损失项，

$$
L = l ( \mathbf { o } , y ) .\tag{4.7.4}
$$

根据 $L _ { 2 }$ 正则化的定义，给定超参数λ，正则化项为

$$
s = \frac { \lambda } { 2 } \left( \| \mathbf { W } ^ { ( 1 ) } \| _ { F } ^ { 2 } + \| \mathbf { W } ^ { ( 2 ) } \| _ { F } ^ { 2 } \right) ,\tag{4.7.5}
$$

其中矩阵的Frobenius范数是将矩阵展平为向量后应用的 $L _ { 2 }$ 范数。最后，模型在给定数据样本上的正则化损失为：

$$
J = L + s .\tag{4.7.6}
$$

在下面的讨论中，我们将J称为目标函数（objective function)。

4.

\tag{4.7.6}
$$

在下面的讨论中，我们将J称为目标函数（objective function)。

4.7.2 前向传播计算图

绘制计算图有助于我们可视化计算中操作符和变量的依赖关系。图4.7.1是与上述简单网络相对应的计算图，其中正方形表示变量，圆圈表示操作符。左下角表示输入，右上角表示输出。注意显示数据流的箭头方向主要是向右和向上的。

图4.7.1: 前向传播的计算图

---

## 第 182 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial J } { \partial \mathbf { h } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { 0 } } , \frac { \partial \mathbf { 0 } } { \partial \mathbf { h } } \right) = \mathbf { W } ^ { ( 2 ) } ^ { \top } \frac { \partial J } { \partial \mathbf { 0 } } .\tag{4.7.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial J } { \partial \mathbf { 0 } } } = \operatorname { p r o d } \left( { \frac { \partial J } { \partial L } } , { \frac { \partial L } { \partial \mathbf { 0 } } } \right) = { \frac { \partial L } { \partial \mathbf { 0 } } } \in \mathbb { R } ^ { q } .\tag{4.7.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial { \boldsymbol { Z } } } { \partial { \boldsymbol { \mathsf { X } } } } } = \operatorname { p r o d } \left( { \frac { \partial { \boldsymbol { Z } } } { \partial { \boldsymbol { \mathsf { Y } } } } } , { \frac { \partial { \boldsymbol { \mathsf { Y } } } } { \partial { \boldsymbol { \mathsf { X } } } } } \right) .\tag{4.7.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial J } { \partial \mathbf { z } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { h } } , \frac { \partial \mathbf { h } } { \partial \mathbf { z } } \right) = \frac { \partial J } { \partial \mathbf { h } } \odot \boldsymbol { \phi } ^ { \prime } \left( \mathbf { z } \right) .\tag{4.7.13}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial s } { \partial \mathbf { W } ^ { ( 1 ) } } = \lambda \mathbf { W } ^ { ( 1 ) } \mathbf { \Lambda } \mathrm { a n d } \frac { \partial s } { \partial \mathbf { W } ^ { ( 2 ) } } = \lambda \mathbf { W } ^ { ( 2 ) } .\tag{4.7.10}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial J } { \partial L } } = 1 \mathrm { a n d } { \frac { \partial J } { \partial s } } = 1 .\tag{4.7.8}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial J } { \partial \mathbf { W } ^ { ( 1 ) } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { z } } , \frac { \partial \mathbf { z } } { \partial \mathbf { W } ^ { ( 1 ) } } \right) + \mathrm { p r o d } \left( \frac { \partial J } { \partial s } , \frac { \partial s } { \partial \mathbf { W } ^ { ( 1 ) } } \right) = \frac { \partial J } { \partial \mathbf { z } } \mathbf { x } ^ { \top } + \lambda \mathbf { W } ^ { ( 1 ) } .\tag{4.7.14}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial J } { \partial { \bf W } ^ { ( 2 ) } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial { \bf 0 } } , \frac { \partial { \bf 0 } } { \partial { \bf W } ^ { ( 2 ) } } \right) + \mathrm { p r o d } \left( \frac { \partial J } { \partial s } , \frac { \partial s } { \partial { \bf W } ^ { ( 2 ) } } \right) = \frac { \partial J } { \partial { \bf 0 } } { \bf h } ^ { \top } + \lambda { \bf W } ^ { ( 2 ) } .\tag{4.7.11}
$$

4.7.3 反向传播

反向传播（backwardpropagation或backpropagation）指的是计算神经网络参数梯度的方法。简言之，该方法根据微积分中的链式规则，按相反的顺序从输出层到输入层遍历网络。该算法存储了计算某些参数梯度时所需的任何中间变量(偏导数)。假设我们有函数 $\begin{array} { r } { \{ \mathsf { Y } = f ( \mathsf { X } ) \mathcal { \bar { H } } \mathsf { I } Z = g ( \mathsf { Y } ) } \end{array}$ ，其中输入和输出X,Y,Z是任意形状的张量。

Y,Z是任意形状的张量。利用链式法则，我们可以计算z关于x的导数

$$
{ \frac { \partial { \boldsymbol { Z } } } { \partial { \boldsymbol { \mathsf { X } } } } } = \operatorname { p r o d } \left( { \frac { \partial { \boldsymbol { Z } } } { \partial { \boldsymbol { \mathsf { Y } } } } } , { \frac { \partial { \boldsymbol { \mathsf { Y } } } } { \partial { \boldsymbol { \mathsf { X } } } } } \right) .\tag{4.7.7}
$$

在这里，我们使用prod运算符在执行必要的操作（如换位和交换输入位置）后将其参数相乘。对于向量，这很简单，它只是矩阵-矩阵乘法。对于高维张量，我们使用适当的对应项。运算符prod指代了所有的这些符号。

回想一下，在计算图图4.7.

对于高维张量，我们使用适当的对应项。运算符prod指代了所有的这些符号。

回想一下，在计算图图4.7.1中的单隐藏层简单网络的参数是 $\mathbf { W } ^ { ( 1 ) }$ 和 $\mathbf { \mathbf { \mathbf { W } } } ^ { ( 2 ) }$ 。反向传播的目的是计算梯度 ${ \partial J } / { \partial { \bf W } ^ { ( 1 ) } }$ 和 ${ \partial J } / { \partial { \bf W } ^ { ( 2 ) } } { _ { \odot } }$ ，为此，我们应用链式法则，依次计算每个中间变量和参数的梯度。计算的顺序与前向传播中执行的顺序相反，因为我们需要从计算图的结果开始，并朝着参数的方向努力。第一步是计算目标函数 $J = L + \varepsilon$ 相对于损失项L和正则项s的梯度。

第一步是计算目标函数 $J = L + \varepsilon$ 相对于损失项L和正则项s的梯度。

$$
{ \frac { \partial J } { \partial L } } = 1 \mathrm { a n d } { \frac { \partial J } { \partial s } } = 1 .\tag{4.7.8}
$$

接下来，我们根据链式法则计算目标函数关于输出层变量o的梯度：

$$
{ \frac { \partial J } { \partial \mathbf { 0 } } } = \operatorname { p r o d } \left( { \frac { \partial J } { \partial L } } , { \frac { \partial L } { \partial \mathbf { 0 } } } \right) = { \frac { \partial L } { \partial \mathbf { 0 } } } \in \mathbb { R } ^ { q } .\tag{4.7.

\tag{4.7.9}
$$

接下来，我们计算正则化项相对于两个参数的梯度：

$$
\frac { \partial s } { \partial \mathbf { W } ^ { ( 1 ) } } = \lambda \mathbf { W } ^ { ( 1 ) } \mathbf { \Lambda } \mathrm { a n d } \frac { \partial s } { \partial \mathbf { W } ^ { ( 2 ) } } = \lambda \mathbf { W } ^ { ( 2 ) } .\tag{4.7.10}
$$

现在我们可以计算最接近输出层的模型参数的梯度 ${ \partial J } / { \partial { \bf W } ^ { ( 2 ) } } \in \mathbb { R } ^ { q \times h } .$ 。使用链式法则得出：

$$
\frac { \partial J } { \partial { \bf W } ^ { ( 2 ) } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial { \bf 0 } } ,

\frac { \partial { \bf 0 } } { \partial { \bf W } ^ { ( 2 ) } } \right) + \mathrm { p r o d } \left( \frac { \partial J } { \partial s } , \frac { \partial s } { \partial { \bf W } ^ { ( 2 ) } } \right) = \frac { \partial J } { \partial { \bf 0 } } { \bf h } ^ { \top } + \lambda { \bf W } ^ { ( 2 ) } .\tag{4.7.11}
$$

为了获得关于 $\mathbf { W } ^ { ( 1 ) }$ 的梯度，我们需要继续沿着输出层到隐藏层反向传播。关于隐藏层输出的梯度δ ${ \partial J / \partial \mathbf { h } } \in$ Rh由下式给出：

$$
\frac { \partial J } { \partial \mathbf { h } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { 0 } } ,

\frac { \partial \mathbf { 0 } } { \partial \mathbf { h } } \right) = \mathbf { W } ^ { ( 2 ) } ^ { \top } \frac { \partial J } { \partial \mathbf { 0 } } .\tag{4.7.12}
$$

由于激活函数φ是按元素计算的，计算中间变量z的梯度8 ${ \boldsymbol { J } } / \partial \mathbf { z } \in \mathbb { R } ^ { h }$ 需要使用按元素乘法运算符，我们用表示：

$$
\frac { \partial J } { \partial \mathbf { z } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { h } } , \frac { \partial \mathbf { h } } { \partial \mathbf { z } } \right) = \frac { \partial J } { \partial \mathbf { h } } \odot \boldsymbol { \phi } ^ { \prime } \left( \mathbf { z } \right) .\tag{4.7.

\tag{4.7.13}
$$

最后，我们可以得到最接近输入层的模型参数的梯度 ${ \partial J } / { \partial { \bf W } ^ { ( 1 ) } } \in \mathbb { R } ^ { h \times d } \circ$ 根据链式法则，我们得到：

$$
\frac { \partial J } { \partial \mathbf { W } ^ { ( 1 ) } } = \mathrm { p r o d } \left( \frac { \partial J } { \partial \mathbf { z } } , \frac { \partial \mathbf { z } } { \partial \mathbf { W } ^ { ( 1 ) } } \right) + \mathrm { p r o d } \left( \frac { \partial J } { \partial s } , \frac { \partial s } { \partial \mathbf { W } ^ { ( 1 ) } } \right) = \frac { \partial J } { \partial \mathbf { z } } \mathbf { x } ^ { \top } + \lambda \mathbf { W } ^ { ( 1 ) } .\tag{4.7.14}
$$

---

## 第 183 页

4.7.4 训练神经网络

在训练神经网络时，前向传播和反向传播相互依赖。对于前向传播，我们沿着依赖的方向遍历计算图并计算其路径上的所有变量。然后将这些用于反向传播，其中计算顺序与计算图的相反。

以上述简单网络为例：一方面，在前向传播期间计算正则项(4.7.5)取决于模型参数W(1)和W(2)的当前值。它们是由优化算法根据最近迭代的反向传播给出的。另一方面，反向传播期间参数(4.7.11)的梯度计算，取决于由前向传播给出的隐藏变量h的当前值。

因此，在训练神经网络时，在初始化模型参数后，我们交替使用前向传播和反向传播，利用反向传播给出的梯度来更新模型参数。

注意，反向传播重复利用前向传播中存储的中间值，以避免重复计算。带来的影响之一是我们需要保留中间值，直到反向传播完成。这也是训练比单纯的预测需要更多的内存（显存）的原因之一。此外，这些中间值的大小与网络层的数量和批量的大小大致成正比。因此，使用更大的批量来训练更深层次的网络更容易导致内存不足（out ofmemory）错误。

小结

· 前向传播在神经网络定义的计算图中按顺序计算和存储中间变量，它的顺序是从输入层到输出层。

·反向传播按相反的顺序（从输出层到输入层）计算和存储神经网络的中间变量和参数的梯度。

· 在训练深度学习模型时，前向传播和反向传播是相互依赖的。

· 在训练深度学习模型时，前向传播和反向传播是相互依赖的。

· 训练比预测需要更多的内存。

练习

1. 假设一些标量函数x的输入X是n×m矩阵。f相对于x的梯度维数是多少?

2. 向本节中描述的模型的隐藏层添加偏置项(不需要在正则化项中包含偏置项)。

1. 画出相应的计算图。

2. 推导正向和反向传播方程。

3. 计算本节所描述的模型，用于训练和预测的内存占用。

4.假设想计算二阶导数。计算图发生了什么？预计计算需要多长时间？

5. 假设计算图对当前拥有的GPU来说太大了。

1. 请试着把它划分到多个GPU上。

2.

假设计算图对当前拥有的GPU来说太大了。

1. 请试着把它划分到多个GPU上。

2. 与小批量训练相比，有哪些优点和缺点？

Discussions68

68https://discuss.d21.ai/t/5769

---

## 第 184 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { h } ^ { ( l ) } = f _ { l } ( \mathbf { h } ^ { ( l - 1 ) } ) \mathbb { E } | \mathbb { H } \mathbf { \theta } = f _ { L } \circ . . . \circ f _ { 1 } ( \mathbf { x } ) .\tag{4.8.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\partial _ { \mathbf { W } ^ { ( l ) } } \mathbf { 0 } = \underbrace { \partial _ { \mathbf { h } ^ { ( L - 1 ) } } \mathbf { h } ^ { ( L ) } } _ { \mathbf { M } ^ { ( L ) } \stackrel { \mathrm { d e f } } { = } } \cdot \cdot \cdot \cdot \underbrace { \partial _ { \mathbf { h } ^ { ( l ) } } \mathbf { h } ^ { ( l + 1 ) } } _ { \mathbf { M } ^ { ( l + 1 ) } \stackrel { \mathrm { d e f } } { = } } \underbrace { \partial _ { \mathbf { W } ^ { ( l ) } } \mathbf { h } ^ { ( l ) } } _ { \mathbf { v

4.8 数值稳定性和模型初始化

到目前为止，我们实现的每个模型都是根据某个预先指定的分布来初始化模型的参数。有人会认为初始化方案是理所当然的，忽略了如何做出这些选择的细节。甚至有人可能会觉得，初始化方案的选择并不是特别重要。相反，初始化方案的选择在神经网络学习中起着举足轻重的作用，它对保持数值稳定性至关重要。此外这些初始化方案的选择可以与非线性激活函数的选择有趣的结合在一起。我们选择哪个函数以及如何初始化参数可以决定优化算法收敛的速度有多快。糟糕选择可能会导致我们在训练时遇到梯度爆炸或梯度消失。本节将更详细地探讨这些主题，并讨论一些有用的启发式方法。

本节将更详细地探讨这些主题，并讨论一些有用的启发式方法。这些启发式方法在整个深度学习生涯中都很有用。

4.8.1 梯度消失和梯度爆炸

考虑一个具有L层、输入x和输出o的深层网络。每一层l由变换 $f _ { l }$ 定义，该变换的参数为权重 $\mathbf { W } ^ { ( l ) }$ ，其隐藏变量是 $\mathbf { h } ^ { ( l ) }$ (令 $\mathbf { h } ^ { ( 0 ) } = \mathbf { x } )$ 。我们的网络可以表示为：

$$
\mathbf { h } ^ { ( l ) } = f _ { l } ( \mathbf { h } ^ { ( l - 1 ) } ) \mathbb { E } | \mathbb { H } \mathbf { \theta } = f _ { L } \circ . . . \circ f _ { 1 } ( \mathbf { x } ) .\tag{4.8.

\tag{4.8.1}
$$

如果所有隐藏变量和输入都是向量，我们可以将o关于任何一组参数 $\mathbf { W } ^ { ( l ) }$ 的梯度写为下式：

$$
\partial _ { \mathbf { W } ^ { ( l ) } } \mathbf { 0 } = \underbrace { \partial _ { \mathbf { h } ^ { ( L - 1 ) } } \mathbf { h } ^ { ( L ) } } _ { \mathbf { M } ^ { ( L ) } \stackrel { \mathrm { d e f } } { = } } \cdot \cdot \cdot \cdot \underbrace { \partial _ { \mathbf { h } ^ { ( l ) } } \mathbf { h } ^ { ( l + 1 ) } } _ { \mathbf { M } ^ { ( l + 1 ) } \stackrel { \mathrm { d e f } } { = } } \underbrace { \partial _ { \mathbf { W } ^ { ( l ) } } \mathbf { h } ^ { ( l ) } } _ { \mathbf { v } ^ { ( l ) } \stackrel { \mathrm { d e f } } { = } } .\tag{4.

\tag{4.8.2}
$$

换言之，该梯度是 $L - l ^ { . }$ 个矩阵 $\mathbf { M } ^ { ( L ) } \cdot \ldots \cdot \mathbf { M } ^ { ( l + 1 ) }$ 与梯度向量 $\mathbf { v } ^ { ( l ) }$ 的乘积。因此，我们容易受到数值下溢问题的影响，当将太多的概率乘在一起时，这些问题经常会出现。在处理概率时，一个常见的技巧是切换到对数空间，即将数值表示的压力从尾数转移到指数。不幸的是，上面的问题更为严重：最初，矩阵 $\mathbf { \mathbf { \mathbf { M } } } ^ { ( l ) }$ 可能具有各种各样的特征值。他们可能很小，也可能很大；他们的乘积可能非常大，也可能非常小。

他们可能很小，也可能很大；他们的乘积可能非常大，也可能非常小。

不稳定梯度带来的风险不止在于数值表示；不稳定梯度也威胁到我们优化算法的稳定性。我们可能面临一些问题。要么是梯度爆炸（gradientexploding）问题：参数更新过大，破坏了模型的稳定收敛；要么是梯度消失（gradient vanishing）问题：参数更新过小，在每次更新时几乎不会移动，导致模型无法学习。

梯度消失

曾经sigmoid函数1 $\cdot / ( 1 + \exp ( - x ) )$ （4.1节提到过）很流行，因为它类似于阈值函数。由于早期的人工神经网络受到生物神经网络的启发，神经元要么完全激活要么完全不激活（就像生物神经元）的想法很有吸引力。

然而，它却是导致梯度消失问题的一个常见的原因，让我们仔细看看sigmoid函数为什么会导致梯度消失。



(continues on next page)

---

## 第 185 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part02_1e209c644b165d9e6f1f8aba855bf66bdcba65c9be507ebaa5b238f091c717a5.jpg

Line graph comparing a sigmoid function and its gradient. The legend labels the solid blue curve “sigmoid” and the dashed magenta curve “gradient.” The x-axis runs from approximately −7.5 to 7.5; the y-axis runs from 0.0 to 1.0. The sigmoid curve is S-shaped, rising from near 0 at negative x, crossing 0.5 at x = 0, and approaching 1.0 at positive x. The gradient curve is bell-shaped, peaking at about 0.25 at x = 0 and decaying toward 0 on both sides. Gridlines and axis tick labels (−7.5, −5.0, −2.5, 0.0, 2.5, 5.0, 7.5 and 0.0–1.0) are visible. Technically, this illustrates the sigmoid activation function and its derivative, showing that gradients are largest near zero and vanish at saturation.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: (continued from previous page) 正如上图，当sigmoid函数的输入很大或是很小时，它的梯度都会消失。此外，当反向传播通过许多层时，除非我们在刚刚好的地方，这些地方sigmoid函数的输入接近于零，否则整个乘积的梯度可能会消失。当我们的网络有很多层时，除非我们很小心，否则在某一层可能会切断梯度。事实上，这个问题曾经困扰着深度网络的训练。因此，更稳定的ReLU系列函数已经成为从业者的默认选择（虽然在神经科学的角度看起来不太合理)。

(continued from previous page)



正如上图，当sigmoid函数的输入很大或是很小时，它的梯度都会消失。此外，当反向传播通过许多层时，除非我们在刚刚好的地方，这些地方sigmoid函数的输入接近于零，否则整个乘积的梯度可能会消失。当我们的网络有很多层时，除非我们很小心，否则在某一层可能会切断梯度。事实上，这个问题曾经困扰着深度网络的训练。因此，更稳定的ReLU系列函数已经成为从业者的默认选择（虽然在神经科学的角度看起来不太合理)。

梯度爆炸

相反，梯度爆炸可能同样令人烦恼。为了更好地说明这一点，我们生成100个高斯随机矩阵，并将它们与某个初始矩阵相乘。

为了更好地说明这一点，我们生成100个高斯随机矩阵，并将它们与某个初始矩阵相乘。对于我们选择的尺度（方差σ²=1)，矩阵乘积发生爆炸。当这种情况是由于深度网络的初始化所导致时，我们没有机会让梯度下降优化器收敛。





(continues on next page)

---

## 第 186 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
o _ { i } = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } w _ { i j } x _ { j } .\tag{4.8.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array}{c} \begin{array} { r l } { \mathsf { t e n s o r } ( [ [ - 2 . 1 8 9 7 \mathrm { e } + 2 6 , } & { 8 . 8 3 0 8 \mathrm { e } + 2 6 , } \\ { \mathsf { [ } 1 . 3 1 1 \mathrm { \theta } \mathrm { e } + 2 6 , } & { - 5 . 2 8 7 \mathrm { \theta } \mathrm { e } + 2 6 , } \\ { \mathsf { [ } - 1 .

2 8 7 \mathrm { \theta } \mathrm { e } + 2 6 , } \\ { \mathsf { [ } - 1 . 6 \mathsf { 0 } 8 \mathrm { \theta } \mathrm { e } + 2 6 , } & { 6 . 4 5 5 \mathrm { \theta } \mathrm { e } + 2 6 , } \\ { \mathsf { [ } - 1 . 6 \mathsf { 0 } 4 3 \mathrm { e } + 2 5 , } & { -

$$
\begin{array}{c} \begin{array} { r l } { \mathsf { t e n s o r } ( [ [ - 2 . 1 8 9 7 \mathrm { e } + 2 6 , } & { 8 . 8 3 0 8 \mathrm { e } + 2 6 , } \\
 { \mathsf { [ } 1 . 3 1 1 \mathrm { \theta } \mathrm { e } + 2 6 , } & { - 5 . 2 8 7 \mathrm { \theta } \mathrm { e } + 2 6 , } \\
 { \mathsf { [ } - 1 . 6 \mathsf { 0 } 8 \mathrm { \theta } \mathrm { e } + 2 6 , } & { 6 . 4 5 5 \mathrm { \theta } \mathrm { e } + 2 6 , } \\
 { \mathsf { [ } - 1 . 6 \mathsf { 0 } 4 3 \mathrm { e } + 2 5 , } & { - 1 . 2 4 7 9 \mathrm { e } + 2 6 , } \end{array} ] . 1 .

2 4 7 9 \mathrm { e } + 2 6 , } \end{array} ] . 1 . 4 4 8 5 \mathrm { e } + 2 6 ,  & { 1 . 7 \mathrm { \theta } 1 9 \mathrm { e } + 2 6 ] , } \\ { \mathsf { [ } 3 . 8 9 4 3 \mathrm { e } + 2 5 , } & { - 1 . 2 4 7 9 \mathrm { e } + 2 6 , } \end{array}
$$

打破对称性

神经网络设计中的另一个问题是其参数化所固有的对称性。假设我们有一个简单的多层感知机，它有一个隐藏层和两个隐藏单 $\overline { { \overline { { \pi } } } } _ { \circ }$ 在这种情况下，我们可以对第一层的权重 $\mathbf { W } ^ { ( 1 ) }$ 进行重排列，并且同样对输出层的权重进行重排列，可以获得相同的函数。

第一个隐藏单元与第二个隐藏单元没有什么特别的区别。换句话说，我们在每一层的隐藏单元之间具有排列对称性。

假设输出层将上述两个隐藏单元的多层感知机转换为仅一个输出单 $\scriptstyle { \overline { { \pi } } } _ { \circ }$ 想象一下，如果我们将隐藏层的所有参数初始化为 $\mathbf { W } ^ { ( 1 ) } = c ,$ c为常量，会发生什么？在这种情况下，在前向传播期间，两个隐藏单元采用相同的输入和参数，产生相同的激活，该激活被送到输出单元。在反向传播期间，根据参数 $\mathbf { W } ^ { ( 1 }$ )对输出单元进行微分，得到一个梯度，其元素都取相同的值。

因此，在基于梯度的迭代（例如，小批量随机梯度下降）之后$\mathbf { W } ^ { ( 1 ) }$ 的所有元素仍然采用相同的值。这样的迭代永远不会打破对称性，我们可能永远也无法实现网络的表达能力。隐藏层的行为就好像只有一个单元。请注意，虽然小批量随机梯度下降不会打破这种对称性，但暂退法正则化可以。

4.8.2 参数初始化

解决（或至少减轻）上述问题的一种方法是进行参数初始化，优化期间的注意和适当的正则化也可以进一步提高稳定性。

默认初始化

在前面的部分中，例如在3.3节中，我们使用正态分布来初始化权重值。如果我们不指定初始化方法，框架将使用默认的随机初始化方法，对于中等难度的问题，这种方法通常很有效。

如果我们不指定初始化方法，框架将使用默认的随机初始化方法，对于中等难度的问题，这种方法通常很有效。

Xavier初始化

让我们看看某些没有非线性的全连接层输出(例如，隐藏变量) $o _ { i }$ 的尺度分布。对于该层 $n _ { \mathrm { i n } }$ 输入 $x _ { j }$ 及其相关权重 $.

对于该层 $n _ { \mathrm { i n } }$ 输入 $x _ { j }$ 及其相关权重 $. w _ { i j }$ ，输出由下式给出

$$
o _ { i } = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } w _ { i j } x _ { j } .\tag{4.8.3}
$$

权重 $w _ { i j }$ 都是从同一分布中独立抽取的。此外，让我们假设该分布具有零均值和方差 $\sigma ^ { 2 } { } _ { c }$ 。请注意，这并不意味着分布必须是高斯的，只是均值和方差需要存在。现在，让我们假设层 $\cdot x _ { j }$ 的输入也具有零均值和方差 $\gamma ^ { 2 }$ ，并

---

## 第 187 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
U \left( - \sqrt { \frac { 6 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } , \sqrt { \frac { 6 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } \right) .\tag{4.8.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle E [ o _ { i } ] = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } x _ { j } ] } \\
 { = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ] E [ x _ { j } ] } \\
 { = 0 , } \end{array}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { 1 } { 2 } ( n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } ) \sigma ^ { 2 } = 1 \frac { \sharp \hat { \chi } _ { \perp } ^ { \pm } } { \sharp \hat { \chi } _ { \perp } ^ { \pm } } \textcircled { \times } \hat { \textmd f } \overline { { \textmd f } } { \textcircled { \times } } = \sqrt { \frac { 2 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } .\tag{4.8.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \mathrm { V a r } [ o _ { i } ] = E [ o _ { i } ^ { 2 } ] - ( E [ o _ { i } ] ) ^ { 2 } } } \\
 { { \displaystyle \quad = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ^ { 2 } x _ { j } ^ { 2 } ] - 0 } } \\
 { { \displaystyle \quad = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ^ { 2 } ] E [ x _ { j } ^ { 2 } ] } } \\
 { { \displaystyle \quad = n _ { \mathrm { i n } } \sigma ^ { 2 } \gamma ^ { 2 } . }

} \end{array}\tag{4.8.

且它们独立于 $\dot { w } _ { i j }$ 并且彼此独立。在这种情况下，我们可以按如下方式计算 $\dot { . } o _ { i }$ 的平均值和方差：

$$
\begin{array} { l } { \displaystyle E [ o _ { i } ] = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } x _ { j } ] } \\
 { = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ] E [ x _ { j } ] } \\
 { = 0 ,

} \end{array}
$$

$$
\begin{array} { l } { { \displaystyle \mathrm { V a r } [ o _ { i } ] = E [ o _ { i } ^ { 2 } ] - ( E [ o _ { i } ] ) ^ { 2 } } } \\
 { { \displaystyle \quad = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ^ { 2 } x _ { j } ^ { 2 } ] - 0 } } \\
 { { \displaystyle \quad = \sum _ { j = 1 } ^ { n _ { \mathrm { i n } } } E [ w _ { i j } ^ { 2 } ] E [ x _ { j } ^ { 2 } ] } } \\
 { { \displaystyle \quad = n _ { \mathrm { i n } } \sigma ^ { 2 } \gamma ^ { 2 } . } } \end{array}\tag{4.8.

} } \end{array}\tag{4.8.4}
$$

保持方差不变的一种方法是设置 $n _ { \mathrm { i n } } \sigma ^ { 2 } = 1 _ { \mathrm { c } }$ 现在考虑反向传播过程，我们面临着类似的问题，尽管梯度是从更靠近输出的层传播的。使用与前向传播相同的推断，我们可以看到，除非 $\dot { \iota } _ { \sf { 0 u t } } \sigma ^ { 2 } = 1$ ，否则梯度的方差可能会增大，其中 $n _ { \mathrm { o u t } }$ 是该层的输出的数量。这使得我们进退两难：我们不可能同时满足这两个条件。

这使得我们进退两难：我们不可能同时满足这两个条件。相反，我们只需满足：

$$
\frac { 1 } { 2 } ( n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } ) \sigma ^ { 2 } = 1 \frac { \sharp \hat { \chi } _ { \perp } ^ { \pm } } { \sharp \hat { \chi } _ { \perp } ^ { \pm } } \textcircled { \times } \hat { \textmd f } \overline { { \textmd f } } { \textcircled { \times } } = \sqrt { \frac { 2 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } .\tag{4.8.5}
$$

这就是现在标准且实用的Xavier初始化的基础，它以其提出者(Glorot and Bengio, 2010)第一作者的名字命名。

2010)第一作者的名字命名。通常，Xavier初始化从均值为零，方差 $\begin{array} { r } { \sigma ^ { 2 } = \frac { 2 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } \end{array}$ 的高斯分布中采样权重。我们也可以将其改为选择从均匀分布中抽取权重时的方差。注意均匀分布 $U ( - a , a )$ 的方差为 ${ \frac { a ^ { 2 } } { 3 } } ,$ 。将 $\frac { a ^ { 2 } } { 3 }$ 代入到 $| \sigma ^ { \ i }$ 的条件中，将得到初始化值域：

$$
U \left( - \sqrt { \frac { 6 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } , \sqrt { \frac { 6 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } \right) .\tag{4.8.

\sqrt { \frac { 6 } { n _ { \mathrm { i n } } + n _ { \mathrm { o u t } } } } \right) .\tag{4.8.6}
$$

尽管在上述数学推理中，“不存在非线性”的假设在神经网络中很容易被违反，但Xavier初始化方法在实践中被证明是有效的。

额外阅读

上面的推理仅仅触及了现代参数初始化方法的皮毛。深度学习框架通常实现十几种不同的启发式方法。此外，参数初始化一直是深度学习基础研究的热点领域。其中包括专门用于参数绑定(共享）、超分辨率、序列模型和其他情况的启发式算法。例如，Xiao等人演示了通过使用精心设计的初始化方法(Xiao et al.,2018)，可以无须架构上的技巧而训练10000层神经网络的可能性。

,2018)，可以无须架构上的技巧而训练10000层神经网络的可能性。

如果有读者对该主题感兴趣，我们建议深入研究本模块的内容，阅读提出并分析每种启发式方法的论文，然后探索有关该主题的最新出版物。也许会偶然发现甚至发明一个聪明的想法，并为深度学习框架提供一个实现。

---

## 第 188 页

小结

·梯度消失和梯度爆炸是深度网络中常见的问题。在参数初始化时需要非常小心，以确保梯度和参数可以得到很好的控制。

· 需要用启发式的初始化方法来确保初始梯度既不太大也不太小。

· ReLU激活函数缓解了梯度消失问题，这样可以加速收敛。

· 随机初始化是保证在进行优化前打破对称性的关键。

·Xavier初始化表明，对于每一层，输出的方差不受输入数量的影响，任何梯度的方差不受输出数量的影响。

练习

1. 除了多层感知机的排列对称性之外，还能设计出其他神经网络可能会表现出对称性且需要被打破的情况吗？

2. 我们是否可以将线性回归或softmax回归中的所有权重参数初始化为相同的值？

3.

我们是否可以将线性回归或softmax回归中的所有权重参数初始化为相同的值？

3. 在相关资料中查找两个矩阵乘积特征值的解析界。这对确保梯度条件合适有什么启示？

4. 如果我们知道某些项是发散的，我们能在事后修正吗？看看关于按层自适应速率缩放的论文(Youet al.,2017)。

Discussions69

4.9 环境和分布偏移

前面我们学习了许多机器学习的实际应用，将模型拟合各种数据集。然而，我们从来没有想过数据最初从哪里来？以及我们计划最终如何处理模型的输出？通常情况下，开发人员会拥有一些数据且急于开发模型，而不关注这些基本问题。

许多失败的机器学习部署（即实际应用）都可以追究到这种方式。

许多失败的机器学习部署（即实际应用）都可以追究到这种方式。有时，根据测试集的精度衡量，模型表现得非常出色。但是当数据分布突然改变时，模型在部署中会出现灾难性的失败。更隐蔽的是，有时模型的部署本身就是扰乱数据分布的催化剂。举一个有点荒谬却可能真实存在的例子。假设我们训练了一个贷款申请人违约风险模型，用来预测谁将偿还贷款或违约。这个模型发现申请人的鞋子与违约风险相关（穿牛津鞋申请人会偿还，穿运动鞋申请人会违约)。

此后，这个模型可能倾向于向所有穿着牛津鞋的申请人发放贷款，并拒绝所有穿着运动鞋的申请人。

这种情况可能会带来灾难性的后果。首先，一旦模型开始根据鞋类做出决定，顾客就会理解并改变他们的行为。不久，所有的申请者都会穿牛津鞋，而信用度却没有相应的提高。总而言之，机器学习的许多应用中都存在类似的问题：通过将基于模型的决策引入环境，我们可能会破坏模型。

69 https://discuss.d21.ai/t/1818

---

## 第 189 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.9.1:区分猫和狗的训练数据
Context: 考虑一下区分猫和狗的问题：训练数据包括图4.9.1中的图像。 在测试时，我们被要求对图4.9.2中的图像进行分类。

虽然我们不可能在一节中讨论全部的问题，但我们希望揭示一些常见的问题，并激发批判性思考，以便及早发现这些情况，减轻灾难性的损害。有些解决方案很简单（要求“正确”的数据），有些在技术上很困难（实施强化学习系统)，还有一些解决方案要求我们完全跳出统计预测，解决一些棘手的、与算法伦理应用有关的哲学问题。

4.9.1 分布偏移的类型

首先，我们考虑数据分布可能发生变化的各种方式，以及为挽救模型性能可能采取的措施。在一个经典的情景中，假设训练数据是从某个分布 $\dot { p } _ { S } ( { \bf x } ,

在一个经典的情景中，假设训练数据是从某个分布 $\dot { p } _ { S } ( { \bf x } , y )$ 中采样的，但是测试数据将包含从不同分布 ${ \bf \dot { \rho } } _ { p _ { T } } ( { \bf x } , y )$ 中抽取的未标记样本。一个清醒的现实是：如果没有任何关于 $\dot { \cdot } _ { p _ { S } }$ 和 $\lceil p _ { T }$ 之间相互关系的假设，学习到一个分类器是不可能的。

考虑一个二元分类问题：区分狗和猫。

考虑一个二元分类问题：区分狗和猫。如果分布可以以任意方式偏移，那么我们的情景允许病态的情况，即输入的分布保持不变： $p _ { S } ( \mathbf { x } ) = p _ { T } ( \mathbf { x } )$ ，但标签全部翻转： $p _ { S } ( y | \mathbf { x } ) = 1 - p _ { T } ( y | \mathbf { x } )$ 。换言之，如果将来所有的“猫”现在都是狗，而我们以前所说的“狗”现在是猫。而此时输入 $\setminus p ( \mathbf { x } )$ 的分布没有任何改变，那么我们就不可能将这种情景与分布完全没有变化的情景区分开。

幸运的是，在对未来我们的数据可能发生变化的一些限制性假设下，有些算法可以检测这种偏移，甚至可以动态调整，提高原始分类器的精度。

协变量偏移

在不同分布偏移中，协变量偏移可能是最为广泛研究的。这里我们假设：虽然输入的分布可能随时间而改变，但标签函数（即条件分布 $P ( \boldsymbol { y } \mid \mathbf { x } ) )$ 没有改变。统计学家称之为协变量偏移(covariate shift)，因为这个问题是由于协变量（特征）分布的变化而产生的。虽然有时我们可以在不引用因果关系的情况下对分布偏移进行推断，但在我们认为x导致y的情况下，协变量偏移是一种自然假设。

考虑一下区分猫和狗的问题：训练数据包括图4.9.1中的图像。

图4.9.1:区分猫和狗的训练数据

在测试时，我们被要求对图4.9.2中的图像进行分类。

---

## 第 190 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.9.2:区分猫和狗的测试数据
Context: 171 训练集由真实照片组成，而测试集只包含卡通图片。假设在一个与测试集的特征有着本质不同的数据集上进行训练，如果没有方法来适应新的领域，可能会有麻烦。

图4.9.2:区分猫和狗的测试数据

训练集由真实照片组成，而测试集只包含卡通图片。假设在一个与测试集的特征有着本质不同的数据集上进行训练，如果没有方法来适应新的领域，可能会有麻烦。

标签偏移

标签偏移(labelshift)描述了与协变量偏移相反的问题。这里我们假设标签边缘概率P(y)可以改变，但是类别条件分布 $P ( \mathbf { x } \mid y )$ 在不同的领域之间保持不变。当我们认为y导致x时，标签偏移是一个合理的假设。例如，预测患者的疾病，我们可能根据症状来判断，即使疾病的相对流行率随着时间的推移而变化。

标签偏移在这里是恰当的假设，因为疾病会引起症状。在另一些情况下，标签偏移和协变量偏移假设可以同时成立。例如当标签是确定的，即使v导致x，协变量偏移假设也会得到满足。有趣的是，在这些情况下，使用基于标签偏移假设的方法通常是有利的。这是因为这些方法倾向于包含看起来像标签（通常是低维）的对象，而不是像输入（通常是高维的）对象。

概念偏移

我们也可能会遇到概念偏移(conceptshift)：当标签的定义发生变化时，就会出现这种问题。这听起来很奇怪—一只猫就是一只猫，不是吗？然而，其他类别会随着不同时间的用法而发生变化。

然而，其他类别会随着不同时间的用法而发生变化。精神疾病的诊断标准、所谓的时髦、以及工作头衔等等，都是概念偏移的日常映射。事实证明，假如我们环游美国，根据所在的地理位置改变我们的数据来源，我们会发现关于“软饮”名称的分布发生了相当大的概念偏移，如图4.9.3所示。

---

## 第 191 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.9.3: 美国软饮名称的概念偏移
Context: 4. 多层感知机 如果我们要建立一个机器翻译系统， $P ( y \mid \mathbf { x } )$ 的分布可能会因我们的位置不同而得到不同的翻译。这个问题可能很难被发现。所以，我们最好可以利用在时间或空间上逐渐发生偏移的知识。

图4.9.3: 美国软饮名称的概念偏移

如果我们要建立一个机器翻译系统， $P ( y \mid \mathbf { x } )$ 的分布可能会因我们的位置不同而得到不同的翻译。这个问题可能很难被发现。所以，我们最好可以利用在时间或空间上逐渐发生偏移的知识。

4.9.2 分布偏移示例

在深入研究形式体系和算法之前，我们可以讨论一些协变量偏移或概念偏移可能并不明显的具体情况。

医学诊断

假设我们想设计一个检测癌症的算法，从健康人和病人那里收集数据，然后训练算法。它工作得很好，有很高的精度，然后我们得出了已经准备好在医疗诊断上取得成功的结论。请先别着急。

请先别着急。

收集训练数据的分布和在实际中遇到的数据分布可能有很大的不同。这件事在一个不幸的初创公司身上发生过，我们中的一些作者几年前和他们合作过。他们正在研究一种血液检测方法，主要针对一种影响老年男性的疾病，并希望利用他们从病人身上采集的血液样本进行研究。然而，从健康男性身上获取血样比从系统中已有的病人身上获取要困难得多。作为补偿，这家初创公司向一所大学校园内的学生征集献血，作为开发测试的健康对照样本。然后这家初创公司问我们是否可以帮助他们建立一个用十检测疾病的分类器。

然后这家初创公司问我们是否可以帮助他们建立一个用十检测疾病的分类器。

正如我们向他们解释的那样，用近乎完美的精度来区分健康和患病人群确实很容易。然而，这可能是因为受试者在年龄、激素水平、体力活动、饮食、饮酒以及其他许多与疾病无关的因素上存在差异。这对检测疾病的分类器可能并不适用。这些抽样可能会遇到极端的协变量偏移。此外，这种情况不太可能通过常规方法加以纠正。简言之，他们浪费了一大笔钱。

---

## 第 192 页

自动驾驶汽车

对于一家想利用机器学习来开发自动驾驶汽车的公司，一个关键部件是“路沿检测器”。由于真实的注释数据获取成本很高，他们想出了一个“聪明”的想法：将游戏渲染引擎中的合成数据用作额外的训练数据。这对从渲染引擎中抽取的“测试数据”非常有效，但应用在一辆真正的汽车里真是一场灾难。正如事实证明的那样，路沿被渲染成一种非常简单的纹理。更重要的是，所有的路沿都被渲染成了相同的纹理，路沿检测器很快就学习到了这个“特征”。

当美军第一次试图在森林中探测坦克时，也发生了类似的事情。

当美军第一次试图在森林中探测坦克时，也发生了类似的事情。他们在没有坦克的情况下拍摄了森林的航拍照片，然后把坦克开进森林，拍摄了另一组照片。使用这两组数据训练的分类器似乎工作得很好。不幸的是分类器仅仅学会了如何区分有阴影的树和没有阴影的树：第一组照片是在清晨拍摄的，而第二组是在中午拍摄的。

非平稳分布

当分布变化缓慢并且模型没有得到充分更新时，就会出现更微妙的情况：非平稳分布（nonstationarydistri-bution)。

以下是一些典型例子：

·训练一个计算广告模型，但却没有经常更新（例如，一个2009年训练的模型不知道一个叫iPad的不知名新设备刚刚上市);

·建立一个垃圾邮件过滤器，它能很好地检测到所有垃圾邮件。但是，垃圾邮件发送者们变得聪明起来，制造出新的信息，看起来不像我们以前见过的任何垃圾邮件：

·建立一个产品推荐系统，它在整个冬天都有效，但圣诞节过后很久还会继续推荐圣诞帽。

更多轶事

·建立一个人脸检测器，它在所有基准测试中都能很好地工作，但是它在测试数据上失败了：有问题的例子是人脸充满了整个图像的特写镜头(训练集中没有这样的数据)。

·为美国市场建立了一个网络搜索引擎，并希望将其部署到英国。

· 通过在一个大的数据集来训练图像分类器，其中每一个大类的数量在数据集近乎是平均的，比如1000个类别，每个类别由1000个图像表示。但是将该系统部署到真实世界中，照片的实际标签分布显然是不均匀的。

4.9.3 分布偏移纠正

正如我们所讨论的，在许多情况下训练和测试分布 $P ( \mathbf { x } , y )$ 是不同的。在一些情况下，我们很幸运，不管协变量、标签或概念如何发生偏移，模型都能正常工作。在另一些情况下，我们可以通过运用策略来应对这种偏移，从而做得更好。本节的其余部分将着重于应对这种偏移的技术细节。

---

## 第 193 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( z = 1 \mid \mathbf { x } ) = { \frac { p ( \mathbf { x } ) } { p ( \mathbf { x } ) + q ( \mathbf { x } ) } } { \mathrm { ~ a n d ~ h e n c e ~ } } { \frac { P ( z = 1 \mid \mathbf { x } ) } { P ( z = - 1 \mid \mathbf { x } ) } } = { \frac { p ( \mathbf { x } ) } { q ( \mathbf { x } ) } } .\tag{4.9.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\int \int l ( f ( \mathbf { x } ) , y ) p ( y \mid \mathbf { x } ) p ( \mathbf { x } ) d \mathbf { x } d y = \int \int l ( f ( \mathbf { x } ) , y ) q ( y \mid \mathbf { x } ) q ( \mathbf { x } ) { \frac { p ( \mathbf { x } ) } { q ( \mathbf { x } ) } } \ d \mathbf { x } d y .\tag{4.9.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname* { m i n i m i z e } _ { f } { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } \beta _ { i } l ( f ( \mathbf { x } _ { i } ) , y _ { i } ) .\tag{4.9.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
E _ { p ( \mathbf { x } , y ) } [ l ( f ( \mathbf { x } ) , y ) ] = \int \int l ( f ( \mathbf { x } ) , y ) p ( \mathbf { x } , y ) d \mathbf { x } d y .\tag{4.9.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname* { m i n i m i z e } _ { f } { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } l ( f ( \mathbf { x } _ { i } ) , y _ { i } ) ,\tag{4.9.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\beta _ { i } \ { \stackrel { \mathrm { d e f } } { = } } \ { \frac { p ( \mathbf { x } _ { i } ) } { q ( \mathbf { x } _ { i } ) } } .\tag{4.9.4}
$$

经验风险与实际风险

首先我们反思一下在模型训练期间到底发生了什么？训练数据 $\left\{ ( \mathbf { x } _ { 1 } , y _ { 1 } ) , \dotsc , ( \mathbf { x } _ { n } , y _ { n } ) \right\}$ 的特征和相关的标签经过迭代，在每一个小批量之后更新模型f的参数。为了简单起见，我们不考虑正则化，因此极大地降低了训练损失:

$$
\operatorname* { m i n i m i z e } _ { f } { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } l ( f ( \mathbf { x } _ { i } ) , y _ { i } ) ,\tag{4.9.1}
$$

其中l是损失函数，用来度量：给定标签 $y _ { i }$ ，预测 $f ( \mathbf { x } _ { i } )$ 的“糟糕程度”。

统计学家称(4.9.1)中的这一项为经验风险。经验风险（empiricalrisk）是为了近似真实风险（truerisk)，整个训练数据上的平均损失，即从其真实分布 $\dot { \boldsymbol { p } } ( \mathbf { x } , y )$ 中抽取的所有数据的总体损失的期望值：

$$
E _ { p ( \mathbf { x } , y ) } [ l ( f ( \mathbf { x } ) , y ) ] = \int \int l ( f ( \mathbf { x } ) , y ) p ( \mathbf { x } , y ) d \mathbf { x } d y .\tag{4.9.2}
$$

然而在实践中，我们通常无法获得总体数据。因此，经验风险最小化即在(4.9.1)中最小化经验风险，是一种实用的机器学习策略，希望能近似最小化真实风险。

9.1)中最小化经验风险，是一种实用的机器学习策略，希望能近似最小化真实风险。

协变量偏移纠正

假设对于带标签的数据 $\left( \mathbf { x } _ { i } , y _ { i } \right)$ ，我们要评估 $P ( y \mid \mathbf { x } )$ 。然而观测值 ${ \bf \dot { x } } _ { i }$ 是从某些源分布 $q ( \mathbf { x } )$ 中得出的，而不是从目标分布 $\mathbf { \dot { \rho } } _ { p } ( \mathbf { x } ) ^ { \vert }$ 中得出的。幸运的是，依赖性假设意味着条件分布保持不变，即： $p ( y \mid \mathbf { x } ) = q ( y \mid \mathbf { x } )$ 。

如果源分布 $\dot { \mathbf { \boldsymbol { q } } } ( \mathbf { \boldsymbol { x } } )$ 是“错误的”，我们可以通过在真实风险的计算中，使用以下简单的恒等式来进行纠正：

$$
\int \int l ( f ( \mathbf { x } ) , y ) p ( y \mid \mathbf { x } ) p ( \mathbf { x } ) d \mathbf { x } d y = \int \int l ( f ( \mathbf { x } ) , y ) q ( y \mid \mathbf { x } ) q ( \mathbf { x } ) { \frac { p ( \mathbf { x } ) } { q ( \mathbf { x } ) } } \ d \mathbf { x } d y .\tag{4.9.

\tag{4.9.3}
$$

换句话说，我们需要根据数据来自正确分布与来自错误分布的概率之比，来重新衡量每个数据样本的权重：

$$
\beta _ { i } \ { \stackrel { \mathrm { d e f } } { = } } \ { \frac { p ( \mathbf { x } _ { i } ) } { q ( \mathbf { x } _ { i } ) } } .\tag{4.9.4}
$$

将权重 $\beta _ { i }$ 代入到每个数据样本 $\left( \mathbf { x } _ { i } , y _ { i } \right)$ 中，我们可以使用”加权经验风险最小化“来训练模型：

$$
\operatorname* { m i n i m i z e } _ { f } { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } \beta _ { i } l ( f ( \mathbf { x } _ { i } ) , y _ { i } ) .\tag{4.9.5}
$$

由于不知道这个比率，我们需要估计它。

y _ { i } ) .\tag{4.9.5}
$$

由于不知道这个比率，我们需要估计它。有许多方法都可以用，包括一些花哨的算子理论方法，试图直接使用最小范数或最大熵原理重新校准期望算子。对十任意一种这样的方法，我们都需要从两个分布中抽取样本：“真实”的分布 ${ \dot { \boldsymbol { p } } } ,$ 通过访问测试数据获取；训练集 $^ { \cdot q , }$ 通过人工合成的很容易获得。请注意，我们只需要特征x $\sim p ( { \bf x } )$ ，不需要访问标签 $y \sim p ( y )$

在这种情况下，有一种非常有效的方法可以得到几乎与原始方法一样好的结果：对数几率回归（1ogisticregression)。这是用于二元分类的softmax回归（见3.4节）的一个特例。

这是用于二元分类的softmax回归（见3.4节）的一个特例。综上所述，我们学习了一个分类器来区分从 $\mathbf { \nabla } \cdot p ( \mathbf { x } )$ 抽取的数据和从 $\scriptstyle \mathbf { \nabla } \cdot q ( \mathbf { x } )$ 抽取的数据。如果无法区分这两个分布，则意味着相关的样本可能来自这两个分布中的任何一个。另一方面，任何可以很好区分的样本都应该相应地显著增加或减少权重。

为了简单起见，假设我们分别从 $\mathbf { \nabla } \cdot p ( \mathbf { x } )$ 和 $\operatorname { I } q ( \mathbf { x } )$ 两个分布中抽取相同数量的样本。

现在用z标签表示：从p抽取的数据为1，从 $\backprime 9 \div$ 抽取的数据为 $- 1 \phantom { + }$ 然后，混合数据集中的概率由下式给出

$$
P ( z = 1 \mid \mathbf { x } ) = { \frac { p ( \mathbf { x } ) } { p ( \mathbf { x } ) + q ( \mathbf { x } ) } } { \mathrm { ~ a n d ~ h e n c e ~ } } { \frac { P ( z = 1 \mid \mathbf { x } ) } { P ( z = - 1 \mid \mathbf { x } ) } } = { \frac { p ( \mathbf { x } ) } { q ( \mathbf { x } ) } } .\tag{4.9.6}
$$

---

## 第 194 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\beta _ { i } = \frac { 1 / ( 1 + \exp ( - h ( \mathbf { x } _ { i } ) ) ) } { \exp ( - h ( \mathbf { x } _ { i } ) ) / ( 1 + \exp ( - h ( \mathbf { x } _ { i } ) ) ) } = \exp ( h ( \mathbf { x } _ { i } ) ) .\tag{4.9.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\beta _ { i } \ { \stackrel { \mathrm { d e f } } { = } } \ { \frac { p ( y _ { i } ) } { q ( y _ { i } ) } } .\tag{4.9.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\int \int l ( f ( \mathbf { x } ) , y ) p ( \mathbf { x } \mid y ) p ( y ) d \mathbf { x } d y = \int \int l ( f ( \mathbf { x } ) , y ) q ( \mathbf { x } \mid y ) q ( y ) { \frac { p ( y ) } { q ( y ) } } d \mathbf { x } d y .\tag{4.9.8}
$$

因此，如果我们使用对数几率回归方法，其中 $\begin{array} { r } { P ( z = 1 \mid \mathbf { x } ) = \frac { 1 } { 1 + \exp ( - h ( \mathbf { x } ) ) } } \end{array}$ (h是一个参数化函数)，则很自然有：

$$
\beta _ { i } = \frac { 1 / ( 1 + \exp ( - h ( \mathbf { x } _ { i } ) ) ) } { \exp ( - h ( \mathbf { x } _ { i } ) ) / ( 1 + \exp ( - h ( \mathbf { x } _ { i } ) ) ) } = \exp ( h ( \mathbf { x } _ { i } ) ) .\tag{4.9.7}
$$

因此，我们需要解决两个问题：第一个问题是关于区分来自两个分布的数据；第二个问题是关于(4.9.5)中的加权经验风险的最小化问题。在这个问题中，我们将对其中的项加权 $.

\beta _ { i } ,$ C

现在，我们来看一下完整的协变量偏移纠正算法。假设我们有一个训练集 $\left\{ ( \mathbf { x } _ { 1 } , y _ { 1 } ) , \dotsc , ( \mathbf { x } _ { n } , y _ { n } ) \right\}$ 和一个未标记的测试集 $\{ \mathbf { u } _ { 1 } , \hdots , \mathbf { u } _ { m } \}$ 。对于协变量偏移，我们假设1 $\leq i \leq n \dot { \mathbb { H } } \mathbb { M } _ { 1 }$ 来自某个源分布， $\mathbf { u } _ { i }$ 来自目标分布。以下是纠正协变量偏移的典型算法：

1.

生成一个二元分类训练集： $\{ ( \mathbf { x } _ { 1 } , - 1 ) , \ldots , ( \mathbf { x } _ { n } , - 1 ) , ( \mathbf { u } _ { 1 } , 1 ) , \ldots , ( \mathbf { u } _ { m } , 1 ) \}$ O

2. 用对数几率回归训练二元分类器得到函数 $h _ { \circ }$

3. 使用 $\beta _ { i } = \exp ( h ( \mathbf { x } _ { i } ) )$ 或更好的 $\beta _ { i } = \operatorname* { m i n } ( \exp ( h ( \mathbf { x } _ { i } ) ) , c )$ （c为常量）对训练数据进行加权。

4. 使用权重 $\beta _ { i }$ 进行(4.9.5) 中 $\left\{ ( \mathbf { x } _ { 1 } , y _ { 1 } ) , \dotsc , ( \mathbf { x } _ { n } , y _ { n } ) \right\}$ 的训练。

y _ { 1 } ) , \dotsc , ( \mathbf { x } _ { n } , y _ { n } ) \right\}$ 的训练。

请注意，上述算法依赖于一个重要的假设：需要目标分布(例如，测试分布)中的每个数据样本在训练时出现的概率非零。如果我们找到 $p ( \mathbf { x } ) > 0 1 \underline { { \boxplus } } q ( \mathbf { x } )$ =0的点，那么相应的重要性权重会是无穷大。

标签偏移纠正

假设我们处理的是k个类别的分类任务。使用4.9.3节中相同符号，q和p中分别是源分布（例如训练时的分布)和目标分布（例如测试时的分布）。假设标签的分布随时间变化： $q ( y ) \neq p ( y )$ ，但类别条件分布保持不变：$q ( \mathbf { x } \mid y ) = p ( \mathbf { x } \mid y )$ 。

如果源分布 $\dot { \boldsymbol { q } } ( y )$ 是“错误的”，我们可以根据(4.9.2)中定义的真实风险中的恒等式进行更正：

$$
\int \int l ( f ( \mathbf { x } ) , y ) p ( \mathbf { x } \mid y ) p ( y ) d \mathbf { x } d y = \int \int l ( f ( \mathbf { x } ) , y ) q ( \mathbf { x } \mid y ) q ( y ) { \frac { p ( y ) } { q ( y ) } } d \mathbf { x } d y .\tag{4.9.8}
$$

这里，重要性权重将对应于标签似然比率

$$
\beta _ { i } \ { \stackrel { \mathrm { d e f } } { = } } \ { \frac { p ( y _ { i } ) } { q ( y _ { i } ) } } .\tag{4.9.

\tag{4.9.9}
$$

标签偏移的一个好处是，如果我们在源分布上有一个相当好的模型，那么我们可以得到对这些权重的一致估计，而不需要处理周边的其他维度。在深度学习中，输入往往是高维对象(如图像)，而标签通常是低维（如类別)。

为了估计目标标签分布，我们首先采用性能相当好的现成的分类器(通常基于训练数据进行训练)，并使用验证集（也来自训练分布）计算其混淆矩阵。混淆矩阵C是一个k×k矩阵，其中每列对应于标签类别，每行对应于模型的预测类别。每个单元格的值 $c _ { i j }$ 是验证集中，真实标签为 $\mid j$ ，而我们的模型预测为i的样本数量所占的比例。

现在，我们不能直接计算目标数据上的混淆矩阵，因为我们无法看到真实环境下的样本的标签，除非我们再搭建一个复杂的实时标注流程。然而，我们所能做的是将所有模型在测试时的预测取平均数，得到平均模型输出 $u ( \hat { \mathbf { y } } ) \in \mathbb { R } ^ { k }$ ，其中第i个元素 $\mu ( \hat { y } _ { i } )$ 是我们模型预测测试集中i的总预测分数。

---

## 第 195 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { C } p ( \mathbf { y } ) = \mu ( \hat { \mathbf { y } } ) ,\tag{4.9.10}
$$

结果表明，如果我们的分类器一开始就相当准确，并且目标数据只包含我们以前见过的类别，以及如果标签偏移假设成立(这里最强的假设)， 我们就可以通过求解一个简单的线性系统来估计测试集的标签分布

$$
\mathbf { C } p ( \mathbf { y } ) = \mu ( \hat { \mathbf { y } } ) ,\tag{4.9.10}
$$

因为作为一个估计， $\begin{array} { r } { \sum _ { j = 1 } ^ { k } c _ { i j } p ( y _ { j } ) = \mu ( \hat { y } _ { i } ) } \end{array}$ 对所有1 $\leq i \leq k \hbar \emptyset \dot { \chi } \dot { \nu }$ ，其中 $p ( y _ { j } )$ 是k维标签分布向量 ${ \bf \dot { \boldsymbol { p } } } ( { \bf \dot { \bf y } } )$ 的第 $\Game$ 元素。

如果我们的分类器一开始就足够精确，那么混淆矩阵C将是可逆的，进而我们可以得到一个 ${ \widetilde { \cal H } } { \widetilde { \cal H } } _ { \widetilde { \cal F } } p ( { \bf y } ) =$ $\mathbf { C } ^ { - 1 } \mu ( \hat { \mathbf { y } } )$ o

因为我们观测源数据上的标签，所以很容易估计分布 $q ( y ) ,$ 。那么对于标签为 $\boldsymbol { I y } _ { i }$ 的任何训练样本i，我们可以使用我们估计的 $| p ( y _ { i } ) / q ( y _ { i } )$ 比率来计算权重 $\mathrm { . } \beta _ { i }$ ，并将其代入(4.9.5)中的加权经验风险最小化中。

概念偏移纠正

概念偏移很难用原则性的方式解决。

5)中的加权经验风险最小化中。

概念偏移纠正

概念偏移很难用原则性的方式解决。例如，在一个问题突然从“区分猫和狗”偏移为“区分白色和黑色动物”的情况下，除了从零开始收集新标签和训练，别无妙方。幸运的是，在实践中这种极端的偏移是罕见的。相反，通常情况下，概念的变化总是缓慢的。

相反，通常情况下，概念的变化总是缓慢的。比如下面是一些例子：

·在计算广告中，新产品推出后，旧产品变得不那么受欢迎 $\scriptstyle { \overline { { \int _ { \circ } } } }$ 这意味着广告的分布和受欢迎程度是逐渐变化的，任何点击率预测器都需要随之逐渐变化；

·由于环境的磨损，交通摄像头的镜头会逐渐退化，影响摄像头的图像质量；

· 新闻内容逐渐变化(即新新闻的出现）。

在这种情况下，我们可以使用与训练网络相同的方法，使其适应数据的变化。换言之，我们使用新数据更新现有的网络权重，而不是从头开始训练。

4.9.

换言之，我们使用新数据更新现有的网络权重，而不是从头开始训练。

4.9.4 学习问题的分类法

有了如何处理分布变化的知识，我们现在可以考虑机器学习问题形式化的其他方面。

批量学习

在批量学习（batchlearning）中，我们可以访问一组训练特征和标签 $\left\{ ( \mathbf { x } _ { 1 } , y _ { 1 } ) , \dotsc , ( \mathbf { x } _ { n } , y _ { n } ) \right\}$ ，我们使用这些特性和标签训练 $f ( \mathbf { x } )$ 。然后，我们部署此模型来对来自同一分布的新数据 $\mathbf { \Phi } ( \mathbf { x } , y )$ 进行评分。例如，我们可以根据猫和狗的大量图片训练猫检测器。

y )$ 进行评分。例如，我们可以根据猫和狗的大量图片训练猫检测器。一旦我们训练了它，我们就把它作为智能猫门计算视觉系统的一部分，来控制只允许猫进入。然后这个系统会被安装在客户家中，基本再也不会更新。

---

## 第 196 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \mathrm { m o d e l ~ } } f _ { t } \longrightarrow \mathrm { d a t a } { \bf x } _ { t } \longrightarrow { \mathrm { e s t i m a t e ~ } } f _ { t } ( { \bf x } _ { t } ) \longrightarrow { \mathrm { o b s e r v a t i o n ~ } } y _ { t } \longrightarrow { \mathrm { l o s s ~ } } l ( y _ { t } , f _ { t } ( { \bf x } _ { t } ) ) \longrightarrow { \mathrm { m o d e l ~ } } f _ { t + 1 }\tag{4.9.11}
$$

在线学习

除了“批量”地学习，我们还可以单个“在线”学习数据 $( \mathbf { x } _ { i } , y _ { i } ) _ { \mathsf { c } }$ 更具体地说，我们首先观测到x，然后我们得出一个估计值 $f ( \mathbf { x } _ { i } )$ ，只有当我们做到这一点后，我们才观测到 $\rvert _ { y _ { i \mathrm { o } } }$ 然后根据我们的决定，我们会得到奖励或损失。许多实际问题都属于这一类。例如，我们需要预测明天的股票价格，这样我们就可以根据这个预测进行交易。在一天结束时，我们会评估我们的预测是否盈利。换句话说，在在线学习（onlinelearning）中，我们有以下的循环。在这个循环中，给定新的观测结果，我们会不断地改进我们的模型。

在这个循环中，给定新的观测结果，我们会不断地改进我们的模型。

$$
{ \mathrm { m o d e l ~ } } f _ { t } \longrightarrow \mathrm { d a t a } { \bf x } _ { t } \longrightarrow { \mathrm { e s t i m a t e ~ } } f _ { t } ( { \bf x } _ { t } ) \longrightarrow { \mathrm { o b s e r v a t i o n ~ } } y _ { t } \longrightarrow { \mathrm { l o s s ~ } } l ( y _ { t } , f _ { t } ( { \bf x } _ { t } ) ) \longrightarrow { \mathrm { m o d e l ~ } } f _ { t + 1 }\tag{4.9.11}
$$

老虎机

老虎机（bandits）是上述问题的一个特例。虽然在大多数学习问题中，我们有一个连续参数化的函数 $\cdot f$ (例如，一个深度网络)。但在一个老虎机问题中，我们只有有限数量的手臂可以拉动。也就是说，我们可以采取的行动是有限的。

但在一个老虎机问题中，我们只有有限数量的手臂可以拉动。也就是说，我们可以采取的行动是有限的。对于这个更简单的问题，可以获得更强的最优性理论保证，这并不令人惊讶。我们之所以列出它，主要是因为这个问题经常被视为一个单独的学习问题的情景。

控制

在很多情况 ${ \mathrm { \sf ~ F } } ,$ 环境会记住我们所做的事。不一定是以一种对抗的方式，但它会记住，而且它的反应将取决于之前发生的事情。例如，咖啡锅炉控制器将根据之前是否加热锅炉来观测到不同的温度。在这种情况下，PID（比例一积分一微分）控制器算法是一个流行的选择。

在这种情况下，PID（比例一积分一微分）控制器算法是一个流行的选择。同样，一个用户在新闻网站上的行为将取决于之前向她展示的内容（例如，大多数新闻她只阅读一次)。许多这样的算法形成了一个环境模型，在这个模型中，他们的行为使得他们的决策看起来不那么随机。近年来，控制理论（如PID的变体）也被用于自动调整超参数，以获得更好的解构和重建质量，提高生成文本的多样性和生成图像的重建质量(Shao et al.,2020)。

强化学习

强化学习（reinforcementlearning）强调如何基于环境而行动，以取得最大化的预期利益。国际象棋、围棋、西洋双陆棋或星际争霸都是强化学习的应用实例。

国际象棋、围棋、西洋双陆棋或星际争霸都是强化学习的应用实例。再比如，为自动驾驶汽车制造一个控制器，或者以其他方式对自动驾驶汽车的驾驶方式做出反应(例如，试图避开某物体，试图造成事故，或者试图与其合作)。

考虑到环境

上述不同情况之间的一个关键区别是：在静止环境中可能一直有效的相同策略，在环境能够改变的情况下可能不会始终有效。例如，一个交易者发现的套利机会很可能在他开始利用它时就消失了。环境变化的速度和方式在很大程度上决定了我们可以采用的算法类型。例如，如果我们知道事情只会缓慢地变化，就可以迫使任何估计也只能缓慢地发生改变。

例如，如果我们知道事情只会缓慢地变化，就可以迫使任何估计也只能缓慢地发生改变。如果我们知道环境可能会瞬间发生变化，但这种变化非常罕见，我们就可以在使用算法时考虑到这一点。当一个数据科学家试图解决的问题会随着时间的推移而发生变化时，这些类型的知识至关重要。

---

## 第 197 页

4.9.5 机器学习中的公平、责任和透明度

最后，重要的是，当我们部署机器学习系统时，不仅仅是在优化一个预测模型，而通常是在提供一个会被用来（部分或完全）进行自动化决策的工具。这些技术系统可能会通过其进行的决定而影响到每个人的生活。

从考虑预测到决策的飞跃不仅提出了新的技术问题，而且还提出了一系列必须仔细考虑的伦理问题。如果我们正在部署一个医疗诊断系统，我们需要知道它可能适用于哪些人群，哪些人群可能无效。忽视对一个亚群体的幸福的可预见风险可能会导致我们执行劣质的护理水平。

忽视对一个亚群体的幸福的可预见风险可能会导致我们执行劣质的护理水平。此外，一旦我们规划整个决策系统，我们必须退后一步，重新考虑如何评估我们的技术。在这个视野变化所导致的结果中，我们会发现精度很少成为合适的衡量标准。例如，当我们将预测转化为行动时，我们通常会考虑到各种方式犯错的潜在成本敏感性。举个例子：将图像错误地分到某一类别可能被视为种族歧视，而错误地分到另一个类别是无害的，那么我们可能需要相应地调整我们的阈值，在设计决策方式时考虑到这些社会价值。我们还需要注意预测系统如何导致反馈循环。

我们还需要注意预测系统如何导致反馈循环。例如，考虑预测性警务系统，它将巡逻人员分配到预测犯罪率较高的地区。很容易看出一种令人担忧的模式是如何出现的：

1. 犯罪率高的社区会得到更多的巡逻；

2. 因此，在这些社区中会发现更多的犯罪行为，输入可用于未来迭代的训练数据；

3. 面对更多的积极因素，该模型预测这些社区还会有更多的犯罪；

4.下一次迭代中，更新后的模型会更加倾向于针对同一个地区，这会导致更多的犯罪行为被发现等等。

下一次迭代中，更新后的模型会更加倾向于针对同一个地区，这会导致更多的犯罪行为被发现等等。

通常，在建模纠正过程中，模型的预测与训练数据耦合的各种机制都没有得到解释，研究人员称之为“失控反馈循环”的现象。此外，我们首先要注意我们是否解决了正确的问题。比如，预测算法现在在信息传播中起着巨大的中介作用，个人看到的新闻应该由他们喜欢的Facebook页面决定吗？这些只是在机器学习职业生涯中可能遇到的令人感到“压力山大”的道德困境中的一小部分。

小结

·在许多情况下，训练集和测试集并不来自同一个分布。这就是所谓的分布偏移。

小结

·在许多情况下，训练集和测试集并不来自同一个分布。这就是所谓的分布偏移。

·真实风险是从真实分布中抽取的所有数据的总体损失的预期。然而，这个数据总体通常是无法获得的。经验风险是训练数据的平均损失，用于近似真实风险。在实践中，我们进行经验风险最小化。

·在相应的假设条件下，可以在测试时检测并纠正协变量偏移和标签偏移。在测试时，不考虑这种偏移可能会成为问题。

· 在某些情况下，环境可能会记住自动操作并以令人惊讶的方式做出响应。

· 在某些情况下，环境可能会记住自动操作并以令人惊讶的方式做出响应。在构建模型时，我们必须考虑到这种可能性，并继续监控实时系统，并对我们的模型和环境以意想不到的方式纠缠在一起的可能性持开放态度。

---

## 第 198 页

练习

1. 当我们改变搜索引擎的行为时会发生什么？用户可能会做什么？广告商呢?

2. 实现一个协变量偏移检测器。提示：构建一个分类器。

3. 实现协变量偏移纠正。

4. 除了分布偏移，还有什么会影响经验风险接近真实风险的程度？

Discussions70

4.10实战Kaggle比赛：预测房价

之前几节我们学习了一些训练深度网络的基本工具和网络正则化的技术(如权重衰减、暂退法等)。本节我们将通过Kaggle比赛，将所学知识付诸实践。Kaggle的房价预测比赛是一个很好的起点。此数据集由BartdeCock于2011年收集(DeCock,

Kaggle的房价预测比赛是一个很好的起点。此数据集由BartdeCock于2011年收集(DeCock,2011)，涵盖了2006-2010年期间亚利桑那州埃姆斯市的房价。这个数据集是相当通用的，不会需要使用复杂模型架构。它比哈里森和鲁宾菲尔德的波士顿房价7¹数据集要大得多，也有更多的特征。

本节我们将详细介绍数据预处理、模型设计和超参数选择。通过亲身实践，你将获得一手经验，这些经验将有益数据科学家的职业成长。

4.10.1 下载和缓存数据集

在整本书中，我们将下载不同的数据集，并训练和测试模型。这里我们实现几个函数来方便下载数据。

1 下载和缓存数据集

在整本书中，我们将下载不同的数据集，并训练和测试模型。这里我们实现几个函数来方便下载数据。首先，我们建立字典DATA\_HUB，它可以将数据集名称的字符串映射到数据集相关的二元组上，这个二元组包含数据集的url和验证文件完整性的sha-1密钥。所有类似的数据集都托管在地址为DATA\_URL的站点上。



下面的download函数用来下载数据集，将数据集缓存在本地目录（默认情况下为../data）中，并返回下载文件的名称。如果缓存目录中已经存在此数据集文件，并且其sha-1与存储在DATA\_HUB中的相匹配，我们将使用缓存的文件，以避免重复的下载。

70 https://discuss.d21.ai/t/1822

71https://archive.ics.uci.edu/ml/machine-learning-databases/housing/housing.names

---

## 第 199 页

我们还需实现两个实用函数：一个将下载并解压缩一个zip或tar文件，另一个是将本书中使用的所有数据集从DATA\_HUB下载到缓存目录中。

---

## 第 200 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.10.2: 房价预测比赛页面
Context: https://www.kaggle.com/c/house-prices-advanced-regression-techniques 72 https://www.kaggle.com

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.10.1: Kaggle网站
Context: Kaggle72是一个当今流行举办机器学习比赛的平台，每场比赛都以至少一个数据集为中心。许多比赛有赞助方，他们为获胜的解决方案提供奖金。该平台帮助用户通过论坛和共享代码进行互动，促进协作和竞争。

该平台帮助用户通过论坛和共享代码进行互动，促进协作和竞争。虽然排行榜的追逐往往令人失去理智：有些研究人员短视地专注于预处理步骤，而不是考虑基础性问题。但一个客观的平台有巨大的价值：该平台促进了竞争方法之间的直接定量比较，以及代码共享。这便于每个人都可以学习哪些方法起作用，哪些没有起作用。如果我们想参加Kaggle比赛，首先需要注册一个账户（见图4.10.1)。 在房价预测比赛页面（如图4.10.

如果我们想参加Kaggle比赛，首先需要注册一个账户（见图4.10.1)。 在房价预测比赛页面（如图4.10.2所示）的“Data”选项卡下可以找到数据集。我们可以通过下面的网址提交预测，并查看排名：

4.10.2 Kaggle

Kaggle72是一个当今流行举办机器学习比赛的平台，每场比赛都以至少一个数据集为中心。许多比赛有赞助方，他们为获胜的解决方案提供奖金。该平台帮助用户通过论坛和共享代码进行互动，促进协作和竞争。虽然排行榜的追逐往往令人失去理智：有些研究人员短视地专注于预处理步骤，而不是考虑基础性问题。但一个客观的平台有巨大的价值：该平台促进了竞争方法之间的直接定量比较，以及代码共享。这便于每个人都可以学习哪些方法起作用，哪些没有起作用。如果我们想参加Kaggle比赛，首先需要注册一个账户（见图4.10.1)。

图4.10.

如果我们想参加Kaggle比赛，首先需要注册一个账户（见图4.10.1)。

图4.10.1: Kaggle网站

在房价预测比赛页面（如图4.10.2所示）的“Data”选项卡下可以找到数据集。我们可以通过下面的网址提交预测，并查看排名：

https://www.kaggle.com/c/house-prices-advanced-regression-techniques

图4.10.2: 房价预测比赛页面

72 https://www.kaggle.com

---

## 第 201 页

4.10.3 访问和读取数据集

注意，竞赛数据分为训练集和测试集。每条记录都包括房屋的属性值和属性，如街道类型、施工年份、屋顶类型、地下室状况等。这些特征由各种数据类型组成。例如，建筑年份由整数表示，屋顶类型由离散类别表示其他特征由浮点数表示。这就是现实让事情变得复杂的地方：例如，一些数据完全丢失了，缺失值被简单地标记为“NA”。每套房子的价格只出现在训练集中(毕竟这是一场比赛)。我们将希望划分训练集以创建验证集，但是在将预测结果上传到Kaggle之后，我们只能在官方测试集中评估我们的模型。在图4.10.2中，“Data”选项卡有下载数据的链接。

开始之前，我们将使用pandas读入并处理数据，这是我们在2.

在图4.10.2中，“Data”选项卡有下载数据的链接。

开始之前，我们将使用pandas读入并处理数据，这是我们在2.2节中引入的。因此，在继续操作之前，我们需要确保已安装pandas。幸运的是，如果我们正在用Jupyter阅读该书，可以在不离开笔记本的情况下安装pandas。



为方便起见，我们可以使用上面定义的脚本下载并缓存Kaggle房屋数据集。



我们使用pandas分别加载包含训练数据和测试数据的两个CSV文件。





训练数据集包括1460个样本，每个样本80个特征和1个标签，而测试数据集包含1459个样本，每个样本80个特征。

---

## 第 202 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
x  { \frac { x - \mu } { \sigma } } ,\tag{4.10.1}
$$

让我们看看前四个和最后两个特征，以及相应标签（房价）。





我们可以看到，在每个样本中，第一个特征是ID，这有助于模型识别每个训练样本。虽然这很方便，但它不携带任何用于预测的信息。因此，在将数据提供给模型之前，我们将其从数据集中删除。



4.10.4 数据预处理

如上所述，我们有各种各样的数据类型。在开始建模之前，我们需要对数据进行预处理。首先，我们将所有缺失的值替换为相应特征的平均值。然后，为了将所有特征放在一个共同的尺度上，我们通过将特征重新缩放到零均值和单位方差来标准化数据：

$$
x  { \frac { x - \mu } { \sigma } } ,\tag{4.10.1}
$$

其中μ和σ分别表示均值和标准差。

\tag{4.10.1}
$$

其中μ和σ分别表示均值和标准差。现在，这些特征具有零均值和单位方差，即 $\begin{array} { r } { E [ \frac { x - \mu } { \sigma } ] = \frac { \mu - \mu } { \sigma } = 0 \# \mathbb { H } E [ ( x - } \end{array}$ $\mu ) ^ { 2 } ] = ( \sigma ^ { 2 } + \mu ^ { 2 } ) - 2 \mu ^ { 2 } + \mu ^ { 2 } = \sigma ^ { 2 } { \mathrm { _ { c } } }$ 直观地说，我们标准化数据有两个原因：首先，它方便优化。其次，因为我们不知道哪些特征是相关的，所以我们不想让惩罚分配给一个特征的系数比分配给其他任何特征的系数更大。

---

## 第 203 页

接下来，我们处理离散值。这包括诸如“MSZoning”之类的特征。我们用独热编码替换它们，方法与前面将多类别标签转换为向量的方式相同（请参见3.4.1节）。例如，“MSZoning”包含值“RL”和“Rm”。我们将创建两个新的指示器特征“MSZoning\_RL”和“MSZoning\_RM”，其值为0或1。根据独热编码，如果“MSZoning”的原始值为“RL”，则：“MSZoning\_RL”为1，“MSZoning\_RM”为0。pandas软件包会自动为我们实现这一点。



(2919, 331)

可以看到此转换会将特征的总数量从79个增加到331个。最后，通过values属性，我们可以从pandas格式中提取NumPy格式，并将其转换为张量表示用于训练。

4.10.5 训练

首先，我们训练一个带有损失平方的线性模型。显然线性模型很难让我们在竞赛中获胜，但线性模型提供了一种健全性检查，以查看数据中是否存在有意义的信息。如果我们在这里不能做得比随机猜测更好，那么我们很可能存在数据处理错误。如果一切顺利，线性模型将作为基线（baseline）模型，让我们直观地知道最好的模型有超出简单的模型多少。



房价就像股票价格一样，我们关心的是相对数量，而不是绝对数量。

房价就像股票价格一样，我们关心的是相对数量，而不是绝对数量。因此，我们更关心相对误差 $\frac { y - \hat { y } } { y }$ ，而不是绝对误差 $\dot { y } - \hat { y } _ { \mathrm { o } }$ 例如，如果我们在俄亥俄州农村地区估计一栋房子的价格时，假设我们的预测偏差了10万美元，然而那里一栋典型的房子的价值是12.5万美元，那么模型可能做得很糟糕。另一方面，如果我们在加州豪宅区的预测出现同样的10万美元的偏差，（在那里，房价中位数超过400万美元）这可能是一个不错的预测

解决这个问题的一种方法是用价格预测的对数来衡量差异。

事实上，这也是比赛中官方用来评价提交质量的误差指标。即将δ for |log y − log û| ≤ δ 转换为 $\begin{array} { r } { e ^ { - \delta } \leq \frac { \hat { y } } { y } \leq e ^ { \delta _ { \circ } } } \end{array}$ 这使得预测价格的对数与真实标签价格的对数

---

## 第 204 页

之间出现以下均方根误差：



(4.10.2)



与前面的部分不同，我们的训练函数将借助Adam优化器（我们将在后面章节更详细地描述它）。Adam优化器的主要吸引力在于它对初始学习率不那么敏感。



4.10.6 K折交叉验证

本书在讨论模型选择的部分（4.4节）中介绍了K折交叉验证，它有助于模型选择和超参数调整。我们首先需要定义一个函数，在K折交叉验证过程中返回第i折的数据。具体地说，它选择第i个切片作为验证数据，其余部分作为训练数据。注意，这并不是处理数据的最有效方法，如果我们的数据集大得多，会有其他解决办法。



(continues on next page)

---

## 第 205 页

(continued from previous page)

当我们在K折交叉验证中训练K次后，返回训练和验证误差的平均值。



4.10.7 模型选择

在本例中，我们选择了一组未调优的超参数，并将其留给读者来改进模型。找到一组调优的超参数可能需要时间，这取决于一个人优化了多少变量。有了足够大的数据集和合理设置的超参数，K折交叉验证往往对多次测试具有相当的稳定性。然而，如果我们尝试了不合理的超参数，我们可能会发现验证效果不再代表真正的误差。

---

## 第 206 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 请注意，有时一组超参数的训练误差可能非常低，但K折交叉验证的误差要高得多，这表明模型过拟合了。在整个训练过程中，我们希望监控训练误差和验证误差这两个数字。较少的过拟合可能表明现有数据可以支撑一个更强大的模型，较大的过拟合可能意味着我们可以通过正则化技术来获益。

[图像描述] part02_9dc54ddfc11843b5f3c9b3caa289cc4c915d8aa9f9835b28659a67f1f4200167.jpg

Line plot of model error versus training time. The y-axis is labeled **“rmse”** on a logarithmic scale, with a visible tick at **10⁰**. The x-axis is labeled **“epoch”** with ticks at **20, 40, 60, 80, 100**. A legend in the upper right identifies a solid blue curve as **“train”** and a dashed purple/magenta curve as **“valid.”**

Both curves fall steeply at first and flatten after roughly 60 epochs, indicating decreasing root mean squared error over training. The train and validation curves nearly overlap for most of the plot; after about 60 epochs, the dashed validation curve lies slightly below the solid training curve. Grid lines are visible. There is no title. Technical meaning: a learning-curve plot comparing training and validation RMSE across epochs, useful for assessing convergence and the train–validation gap.

请注意，有时一组超参数的训练误差可能非常低，但K折交叉验证的误差要高得多，这表明模型过拟合了。在整个训练过程中，我们希望监控训练误差和验证误差这两个数字。较少的过拟合可能表明现有数据可以支撑一个更强大的模型，较大的过拟合可能意味着我们可以通过正则化技术来获益。

4.10.8 提交Kaggle预测

既然我们知道应该选择什么样的超参数，我们不妨使用所有数据对其进行训练（而不是仅使用交叉验证中使用的1-1/K的数据)。然后，我们通过这种方式获得的模型可以应用于测试集。将预测保存在CSV文件中可以简化将结果上传到Kaggle的过程。



(continues on next page)

---

## 第 207 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 接下来，如图4.10.3中所示，我们可以提交预测到Kaggle上，并查看在测试集上的预测与实际房价（标签）的比较情况。步骤非常简单。

[图像描述] part02_0a81ad46ca4b02e59b5c8d934bd750d7590c3dad9e31808bd468def37a000db1.jpg

A line plot with a blue curve showing model error over training. The x-axis is labeled “epoch” with ticks at 20, 40, 60, 80, and 100. The y-axis is labeled “log rmse” and includes the tick label “10^0”; it uses a logarithmic-style vertical scale. A light grid is visible.

The curve starts high near the left edge (epoch 0), decreases steeply through early epochs, then gradually flattens, forming a low plateau from roughly epoch 60 to 100. There is no title or legend. The plot indicates that log root mean squared error decreases with training and converges after about 60 epochs.

(continued from previous page)



如果测试集上的预测与K倍交叉验证过程中的预测相似，那就是时候把它们上传到Kaggle了。下面的代码将生成一个名为submission.csv的文件。







接下来，如图4.10.3中所示，我们可以提交预测到Kaggle上，并查看在测试集上的预测与实际房价（标签）的比较情况。步骤非常简单。

·登录Kaggle网站，访问房价预测竞赛页面。

•点击“Submit Predictions”或“Late Submission”按钮（在撰写本文时，该按钮位于右侧)。

• 点击页面底部虚线框中的“Upload Submission File”按钮，选择要上传的预测文件。

• 点击页面底部的“Make Submission”按钮，即可查看结果。

---

## 第 208 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4.10.3: 向Kaggle提交数据
Context: 189 小结

图4.10.3: 向Kaggle提交数据

小结

· 真实数据通常混合了不同的数据类型，需要进行预处理。

·常用的预处理方法：将实值数据重新缩放为零均值和单位方法；用均值替换缺失值。

·将类别特征转化为指标特征，可以使我们把这个特征当作一个独热向量来对待。

· 我们可以使用K折交叉验证来选择模型并调整超参数。

· 对数对于相对误差很有用。

练习

1. 把预测提交给Kaggle，它有多好？

2. 能通过直接最小化价格的对数来改进模型吗？如果试图预测价格的对数而不是价格，会发生什么？

3. 用平均值替换缺失值总是好主意吗？提示：能构造一个不随机丢失值的情况吗？

4.

用平均值替换缺失值总是好主意吗？提示：能构造一个不随机丢失值的情况吗？

4. 通过K折交叉验证调整超参数，从而提高Kaggle的得分。

5. 通过改进模型（例如，层、权重衰减和dropout）来提高分数。

6. 如果我们没有像本节所做的那样标准化连续的数值特征，会发生什么？Discussions73

73 https://discuss.d21.ai/t/1824

---

## 第 209 页

5

深度学习计算

除了庞大的数据集和强大的硬件，优秀的软件工具在深度学习的快速发展中发挥了不可或缺的作用。从2007年发布的开创性的Theano库开始，灵活的开源工具使研究人员能够快速开发模型原型，避免了我们使用标准组件时的重复工作，同时仍然保持了我们进行底层修改的能力。随着时间的推移，深度学习库已经演变成提供越来越粗糙的抽象。就像半导体设计师从指定晶体管到逻辑电路再到编写代码一样，神经网络研究人员已经从考虑单个人工神经元的行为转变为从层的角度构思网络，通常在设计架构时考虑的是更粗糙的块(block)。

之前我们已经介绍了一些基本的机器学习概念，并慢慢介绍了功能齐全的深度学习模型。在上一章中，我们从零开始实现了多层感知机的每个组件，然后展示了如何利用高级API轻松地实现相同的模型。为了易于学习，我们调用了深度学习库，但是跳过了它们工作的细节。在本章中，我们将深入探索深度学习计算的关键组件，即模型构建、参数访问与初始化、设计自定义层和块、将模型读写到磁盘，以及利用GPU实现显著的加速。这些知识将使读者从深度学习“基础用户”变为“高级用户”。虽然本章不介绍任何新的模型或数据集，但后面的高级模型章节在很大程度上依赖于本章的知识。

5.

5.1 层和块

之前首次介绍神经网络时，我们关注的是具有单一输出的线性模型。在这里，整个模型只有一个输出。注意，单个神经网络（1）接受一些输入；（2）生成相应的标量输出；（3）具有一组相关参数（parameters），更新这些参数可以优化某目标函数。

然后，当考虑具有多个输出的网络时，我们利用矢量化算法来描述整层神经元。像单个神经元一样，层（1）接受一组输入，（2）生成相应的输出，（3）由一组可调整参数描述。当我们使用softmax回归时，一个单层本身就是模型。然而，即使我们随后引入了多层感知机，我们仍然可以认为该模型保留了上面所说的基本架构。

对于多层感知机而言，整个模型及其组成层都是这种架构。

对于多层感知机而言，整个模型及其组成层都是这种架构。整个模型接受原始输入(特征），生成输出（预测)，并包含一些参数(所有组成层的参数集合)。同样，每个单独的层接收输入(由前一层提供)，生成输出(到下一层的输入)，并且具有一组可调参数，这些参数根据从下一层反向传播的信号进行更新。

---

## 第 210 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5.1.1：多个层被组合成块，形成更大的模型
Context: 为了实现这些复杂的网络，我们引入了神经网络块的概念。块（block）可以描述单个层、由多个层组成的组件或整个模型本身。使用块进行抽象的一个好处是可以将一些块组合成更大的组件，这一过程通常是递归的，如图5.1.1所示。

使用块进行抽象的一个好处是可以将一些块组合成更大的组件，这一过程通常是递归的，如图5.1.1所示。通过定义代码来按需生成任意复杂度的块，我们可以通过简洁的代码实现复杂的神经网络。 从编程的角度来看，块由类（class）表示。它的任何子类都必须定义一个将其输入转换为输出的前向传播函数，并且必须存储任何必需的参数。注意，有些块不需要任何参数。最后，为了计算梯度，块必须具有反向传播函数。在定义我们自己的块时，由于自动微分（在2.

最后，为了计算梯度，块必须具有反向传播函数。在定义我们自己的块时，由于自动微分（在2.5节中引入）提供了一些后端实现，我们只需要考虑前向传播函数和必需的参数。

事实证明，研究讨论“比单个层大”但“比整个模型小”的组件更有价值。例如，在计算机视觉中广泛流行的ResNet-152架构就有数百层，这些层是由层组（groups oflayers）的重复模式组成。这个ResNet架构赢得了2015年ImageNet和COCO计算机视觉比赛的识别和检测任务(He et al.,2016)。目前ResNet架构仍然是许多视觉任务的首选架构。在其他的领域，如自然语言处理和语音，层组以各种重复模式排列的类似架构现在也是普遍存在。

为了实现这些复杂的网络，我们引入了神经网络块的概念。块（block）可以描述单个层、由多个层组成的组件或整个模型本身。

块（block）可以描述单个层、由多个层组成的组件或整个模型本身。使用块进行抽象的一个好处是可以将一些块组合成更大的组件，这一过程通常是递归的，如图5.1.1所示。通过定义代码来按需生成任意复杂度的块，我们可以通过简洁的代码实现复杂的神经网络。

图5.1.1：多个层被组合成块，形成更大的模型

从编程的角度来看，块由类（class）表示。它的任何子类都必须定义一个将其输入转换为输出的前向传播函数，并且必须存储任何必需的参数。注意，有些块不需要任何参数。最后，为了计算梯度，块必须具有反向传播函数。在定义我们自己的块时，由于自动微分（在2.5节中引入）提供了一些后端实现，我们只需要考虑前向传播函数和必需的参数。

5节中引入）提供了一些后端实现，我们只需要考虑前向传播函数和必需的参数。

在构造自定义块之前，我们先回顾一下多层感知机（4.3节）的代码。下面的代码生成一个网络，其中包含一个具有256个单元和ReLU激活函数的全连接隐藏层，然后是一个具有10个隐藏单元且不带激活函数的全连接输出层。

---

## 第 211 页

在这个例子中，我们通过实例化nn.Sequential来构建我们的模型，层的执行顺序是作为参数传递的。简而言之，nn.Sequential定义了一种特殊的Module，即在PyTorch中表示一个块的类，它维护了一个由Module组成的有序列表。注意，两个全连接层都是Linear类的实例，Linear类本身就是Module的子类。另外，到目前为止，我们一直在通过net(X)调用我们的模型来获得模型的输出。这实际上是net.\_\_call\_\_(X)的简写。这个前向传播函数非常简单：它将列表中的每个块连接在一起，将每个块的输出作为下一个块的输入。

5.1.1 自定义块

要想直观地了解块是如何工作的，最简单的方法就是自己实现一个。在实现我们自定义块之前，我们简要总结一下每个块必须提供的基本功能。

1.

将输入数据作为其前向传播函数的参数。

2. 通过前向传播函数来生成输出。请注意，输出的形状可能与输入的形状不同。例如，我们上面模型中的第一个全连接的层接收一个20维的输入，但是返回一个维度为256的输出。

3. 计算其输出关于输入的梯度，可通过其反向传播函数进行访问。通常这是自动发生的。

4. 存储和访问前向传播计算所需的参数。

5. 根据需要初始化模型参数。

在下面的代码片段中，我们从零开始编写一个块。它包含一个多层感知机，其具有256个隐藏单元的隐藏层和一个10维输出层。注意，下面的MLP类继承了表示块的类。我们的实现只需要提供我们自己的构造函数(Python中的\_\_init\_\_函数）和前向传播函数。

---

## 第 212 页

我们首先看一下前向传播函数，它以x作为输入，计算带有激活函数的隐藏表示，并输出其未规范化的输出值。在这个MLP实现中，两个层都是实例变量。要了解这为什么是合理的，可以想象实例化两个多层感知机(net1和net2)，并根据不同的数据对它们进行训练。当然，我们希望它们学到两种不同的模型。

接着我们实例化多层感知机的层，然后在每次调用前向传播函数时调用这些层。注意一些关键细节：首先，我们定制的\_\_init\_\_函数通过super().\_\_init\_\_()调用父类的\_\_init\_\_函数，省去了重复编写模版代码的痛苦。然后，我们实例化两个全连接层，分别为self.hidden和self.out。

然后，我们实例化两个全连接层，分别为self.hidden和self.out。注意，除非我们实现一个新的运算符，否则我们不必担心反向传播函数或参数初始化，系统将自动生成这些。

我们来试一下这个函数：

我们来试一下这个函数：





块的一个主要优点是它的多功能性。我们可以子类化块以创建层（如全连接层的类）、整个模型（如上面的MLP类）或具有中等复杂度的各种组件。我们在接下来的章节中充分利用了这种多功能性，比如在处理卷积神经网络时。

5.1.2 顺序块

现在我们可以更仔细地看看Sequential类是如何工作的，回想一下Sequential的设计是为了把其他模块串起来。为了构建我们自己的简化的MySequential，我们只需要定义两个关键函数：

1. 一种将块逐个追加到列表中的函数；

2. 一种前向传播函数，用于将输入按追加块的顺序传递给块组成的“链条”。

下面的MySequential类提供了与默认Sequential类相同的功能。



(continues on next page)

---

## 第 213 页

(continued from previous page)



\_\_init\_\_函数将每个模块逐个添加到有序字典\_modules中。读者可能会好奇为什么每个Module都有一个\_modules属性？以及为什么我们使用它而不是自己定义一个Python列表？简而言之，\_modules的主要优点是：在模块的参数初始化过程中，系统知道在\_modules字典中查找需要初始化参数的子块。

当MySequential的前向传播函数被调用时，每个添加的块都按照它们被添加的顺序执行。现在可以使用我们的MySequential类重新实现多层感知机。





请注意，MySequential的用法与之前为Sequential类编写的代码相同(如4.3节中所述)。

5.1.3 在前向传播函数中执行代码

Sequential类使模型构造变得简单，允许我们组合新的架构，而不必定义自己的类。然而，并不是所有的架构都是简单的顺序架构。

然而，并不是所有的架构都是简单的顺序架构。当需要更强的灵活性时，我们需要定义自己的块。例如，我们可能希望在前向传播函数中执行Python的控制流。此外，我们可能希望执行任意的数学运算，而不是简单地依赖预定义的神经网络层。

到目前为止，我们网络中的所有操作都对网络的激活值及网络的参数起作用。然而，有时我们可能希望合并既不是上一层的结果也不是可更新参数的项，我们称之为常数参数（constantparameter)。例如，我们需要一个计算函数f(x,w) =c·wTx的层，其中x是输入，w是参数，c是某个在优化过程中没有更新的指定常量。因此我们实现了一个FixedHiddenMLP类，如下所示：



(continues on next page)

---

## 第 214 页

(continued from previous page)

在这个FixedHiddenMLP模型中，我们实现了一个隐藏层，其权重（self.rand\_weight）在实例化时被随机初始化，之后为常量。这个权重不是一个模型参数，因此它永远不会被反向传播更新。然后，神经网络将这个固定层的输出通过一个全连接层。

注意，在返回输出之前，模型做了一些不寻常的事情：它运行了一个while循环，在L₁范数大于1的条件下，将输出向量除以2，直到它满足条件为止。最后，模型返回了x中所有项的和。注意，此操作可能不会常用于在任何实际任务中，我们只展示如何将任意代码集成到神经网络计算的流程中。





我们可以混合搭配各种组合块的方法。在下面的例子中，我们以一些想到的方法嵌套块。



tensor(0.2183, grad\_fn=<SumBackward0>)

---

## 第 215 页

5.1.4 效率

读者可能会开始担心操作效率的问题。毕竟，我们在一个高性能的深度学习库中进行了大量的字典查找、代码执行和许多其他的Python代码。Python的问题全局解释器锁74是众所周知的。在深度学习环境中，我们担心速度极快的GPU可能要等到CPU运行Python代码后才能运行另一个作业。

小结

• 一个块可以由许多层组成；一个块可以由许多块组成。

· 块可以包含代码。

· 块负责大量的内部处理，包括参数初始化和反向传播。

· 层和块的顺序连接由Sequential块处理。

练习

1. 如果将MySequential中存储块的方式更改为Python列表，会出现什么样的问题?

2.

如果将MySequential中存储块的方式更改为Python列表，会出现什么样的问题?

2. 实现一个块，它以两个块为参数，例如net1和net2，并返回前向传播中两个网络的串联输出。这也被称为平行块。

3. 假设我们想要连接同一网络的多个实例。实现一个函数，该函数生成同一个块的多个实例，并在此基础上构建更大的网络。

Discussions75

5.2 参数管理

在选择了架构并设置了超参数后，我们就进入了训练阶段。此时，我们的目标是找到使损失函数最小化的模型参数值。经过训练后，我们将需要使用这些参数来做出未来的预测。此外，有时我们希望提取参数，以便在其他环境中复用它们，将模型保存下来，以便它可以在其他软件中执行，或者为了获得科学的理解而进行检查。

之前的介绍中，我们只依靠深度学习框架来完成训练的工作，而忽略了操作参数的具体细节。本节，我们将介绍以下内容：

·访问参数，用于调试、诊断和可视化；

· 参数初始化；

· 在不同模型组件间共享参数。

我们首先看一下具有单隐藏层的多层感知机。

74 https://wiki.python.org/moin/GlobalInterpreterLock

75 https://discuss.d21.ai/t/1827

---

## 第 216 页

5.2.1 参数访问

我们从已有模型中访问参数。当通过Sequential类定义模型时，我们可以通过索引来访问模型的任意层。这就像模型是一个列表一样，每层的参数都在其属性中。如下所示，我们可以检查第二个全连接层的参数。

输出的结果告诉我们一些重要的事情：首先，这个全连接层包含两个参数，分别是该层的权重和偏置。两者都存储为单精度浮点数(float32)。注意，参数名称允许唯一标识每个参数，即使在包含数百个层的网络中也是如此。

目标参数

注意，每个参数都表示为参数类的一个实例。要对参数执行任何操作，首先我们需要访问底层的数值。有几种方法可以做到这一点。有些比较简单，而另一些则比较通用。下面的代码从第二个全连接层（即第三个神经网络层）提取偏置，提取后返回的是一个参数类实例，并进一步访问该参数的值。

---

## 第 217 页

参数是复合的对象，包含值、梯度和额外信息。这就是我们需要显式参数值的原因。除了值之外，我们还可以访问每个参数的梯度。在上面这个网络中，由于我们还没有调用反向传播，所以参数的梯度处于初始状态。



True

一次性访问所有参数

当我们需要对所有参数执行操作时，逐个访问它们可能会很麻烦。当我们处理更复杂的块（例如，嵌套块）时，情况可能会变得特别复杂，因为我们需要递归整个树来提取每个子块的参数。下面，我们将通过演示来比较访问第一个全连接层的参数和访问所有层。





这为我们提供了另一种访问网络参数的方式，如下所示。

这为我们提供了另一种访问网络参数的方式，如下所示。





从嵌套块收集参数

让我们看看，如果我们将多个块相互嵌套，参数命名约定是如何工作的。我们首先定义一个生成块的函数（可以说是“块工厂”)，然后将这些块组合到更大的块中。



(continues on next page)

5.2. 参数管理

---

## 第 218 页

设计了网络后，我们看看它是如何工作的。





(continued from previous page)

(continues on next page)

---

## 第 219 页

因为层是分层嵌套的，所以我们也可以像通过嵌套列表索引一样访问它们。下面，我们访问第一个主要的块中、第二个子块的第一层的偏置项。

5.2.2 参数初始化

知道了如何访问参数后，现在我们看看如何正确地初始化参数。我们在4.8节中讨论了良好初始化的必要性。深度学习框架提供默认随机初始化，也允许我们创建自定义初始化方法，满足我们通过其他规则实现初始化权重。

默认情况下，PyTorch会根据一个范围均匀地初始化权重和偏置矩阵，这个范围是根据输入和输出维度计算出的。PyTorch的nn.init模块提供了多种预置初始化方法。

内置初始化

让我们首先调用内置的初始化器。下面的代码将所有权重参数初始化为标准差为0.01的高斯随机变量，且将偏置参数设置为0。





我们还可以将所有参数初始化为给定的常数，比如初始化为1。



(continues on next page)

5.2. 参数管理

---

## 第 220 页

(continued from previous page)





我们还可以对某些块应用不同的初始化方法。例如，下面我们使用Xavier初始化方法初始化第一个神经网络层，然后将第三个神经网络层初始化为常量值42。





自定义初始化

有时，深度学习框架没有提供我们需要的初始化方法。在下面的例子中，我们使用以下的分布为任意权重参数w定义初始化方法：



(5.2.1)

同样，我们实现了一个my\_init函数来应用到net。



(continues on next page)

---

## 第 221 页

注意，我们始终可以直接设置参数。





5.2.3 参数绑定

有时我们希望在多个层间共享参数：我们可以定义一个稠密层，然后使用它的参数来设置另一个层的参数。





这个例子表明第三个和第五个神经网络层的参数是绑定的。它们不仅值相等，而且由相同的张量表示。因此，

---

## 第 222 页

如果我们改变其中一个参数，另一个参数也会改变。这里有一个问题：当参数绑定时，梯度会发生什么情况？答案是由于模型参数包含梯度，因此在反向传播期间第二个隐藏层（即第三个神经网络层）和第三个隐藏层（即第五个神经网络层）的梯度会加在一起。

小结

·我们有几种方法可以访问、初始化和绑定模型参数。

· 我们可以使用自定义初始化方法。

练习

1. 使用5.1节中定义的FancyMLP模型，访问各个层的参数。

2. 查看初始化模块文档以了解不同的初始化方法。

3. 构建包含共享参数层的多层感知机并对其进行训练。在训练过程中，观察模型各层的参数和梯度。

4. 为什么共享参数是个好主意？

Discussions76

5.

为什么共享参数是个好主意？

Discussions76

5.3 延后初始化

到目前为止，我们忽略了建立网络时需要做的以下这些事情：

·我们定义了网络架构，但没有指定输入维度。

· 我们添加层时没有指定前一层的输出维度。

·我们在初始化参数时，甚至没有足够的信息来确定模型应该包含多少参数。

有些读者可能会对我们的代码能运行感到惊讶。毕竟，深度学习框架无法判断网络的输入维度是什么。这里的诀窍是框架的延后初始化(defersinitialization)，即直到数据第一次通过模型传递时，框架才会动态地推断出每个层的大小。

在以后，当使用卷积神经网络时，由于输入维度（即图像的分辨率）将影响每个后续层的维数，有了该技术将更加方便。

现在我们在编写代码时无须知道维度是什么就可以设置参数，这种能力可以大大简化定义和修改模型的任务。接下来，我们将更深入地研究初始化机制。

76https://discuss.d21.ai/t/1829

---

## 第 223 页

5.3.1 实例化网络

首先，让我们实例化一个多层感知机。

此时，因为输入维数是未知的，所以网络不可能知道输入层权重的维数。因此，框架尚未初始化任何参数，我们通过尝试访问以下参数进行确认。

接下来让我们将数据通过网络，最终使框架初始化参数。

一旦我们知道输入维数是20，框架可以通过代入值20来识别第一层权重矩阵的形状。识别出第一层的形状后，框架处理第二层，依此类推，直到所有形状都已知为止。注意，在这种情况下，只有第一层需要延迟初始化但是框架仍是按顺序初始化的。等到知道了所有的参数形状，框架就可以初始化参数。

等到知道了所有的参数形状，框架就可以初始化参数。

小结

·延后初始化使框架能够自动推断参数形状，使修改模型架构变得容易，避免了一些常见的错误。

·我们可以通过模型传递数据，使框架最终初始化参数。

练习

1. 如果指定了第一层的输入尺寸，但没有指定后续层的尺寸，会发生什么？是否立即进行初始化?

2. 如果指定了不匹配的维度会发生什么？

3.

2. 如果指定了不匹配的维度会发生什么？

3. 如果输入具有不同的维度，需要做什么？提示：查看参数绑定的相关内容。

Discussions77

5.4 自定义层

深度学习成功背后的一个因素是神经网络的灵活性：我们可以用创造性的方式组合不同的层，从而设计出适用于各种任务的架构。例如，研究人员发明了专门用于处理图像、文本、序列数据和执行动态规划的层。有时我们会遇到或要自己发明一个现在在深度学习框架中还不存在的层。在这些情况下，必须构建自定义层。本节将展示如何构建自定义层。

77 https://discuss.d21.ai/t/5770

---

## 第 224 页

5.4.1 不带参数的层

首先，我们构造一个没有任何参数的自定义层。回忆一下在5.1节对块的介绍，这应该看起来很眼熟。下面的CenteredLayer类要从其输入中减去均值。要构建它，我们只需继承基础层类并实现前向传播功能。



让我们向该层提供一些数据，验证它是否能按预期工作。





现在，我们可以将层作为组件合并到更复杂的模型中。



作为额外的健全性检查，我们可以在向该网络发送随机数据后，检查均值是否为0。由于我们处理的是浮点数，因为存储精度的原因，我们仍然可能会看到一个非常小的非零数。

---

## 第 225 页

5.4.2 带参数的层

以上我们知道了如何定义简单的层，下面我们继续定义具有参数的层，这些参数可以通过训练进行调整。我们可以使用内置函数来创建参数，这些函数提供一些基本的管理功能。比如管理访问、初始化、共享、保存和加载模型参数。这样做的好处之一是：我们不需要为每个自定义层编写自定义的序列化程序。

现在，让我们实现自定义版本的全连接层。回想一下，该层需要两个参数，一个用于表示权重，另一个用于表示偏置项。在此实现中，我们使用修正线性单元作为激活函数。该层需要输入参数：in\_units和units，分别表示输入数和输出数。



接下来，我们实例化MyLinear类并访问其模型参数。





我们可以使用自定义层直接执行前向传播计算。





我们还可以使用自定义层构建模型，就像使用内置的全连接层一样使用自定义层。



5.4. 自定义层

---

## 第 226 页

小结

·我们可以通过基本层类设计自定义层。这允许我们定义灵活的新层，其行为与深度学习框架中的任何现有层不同。

·在自定义层定义完成后，我们就可以在任意环境和网络架构中调用该自定义层。

·层可以有局部参数，这些参数可以通过内置函数创建。

练习

1. 设计一个接受输入并计算张量降维的层，它返回 $\begin{array} { r } { y _ { k } = \sum _ { i , j } W _ { i j k } x _ { i } x _ { j } , } \end{array}$

2.

设计一个返回输入数据的傅立叶系数前半部分的层。

Discussions78

5.5 读写文件

到目前为止，我们讨论了如何处理数据，以及如何构建、训练和测试深度学习模型。然而，有时我们希望保存训练的模型，以备将来在各种环境中使用（比如在部署中进行预测)。此外，当运行一个耗时较长的训练过程时，最佳的做法是定期保存中间结果，以确保在服务器电源被不小心断掉时，我们不会损失几天的计算结果。因此，现在是时候学习如何加载和存储权重向量和整个模型了。

5.5.1 加载和保存张量

对于单个张量,我们可以直接调用1oad和save函数分别读写它们这两个函数都要求我们提供一个名称,save要求将要保存的变量作为输入。

我们现在可以将存储在文件中的数据读回内存。

78 https://discuss.d21.ai/t/1835

---

## 第 227 页

我们可以存储一个张量列表，然后把它们读回内存。





我们甚至可以写入或读取从字符串映射到张量的字典。当我们要读取或写入模型中的所有权重时，这很方便。

5.5.2 加载和保存模型参数

保存单个权重向量（或其他张量）确实有用，但是如果我们想保存整个模型，并在以后加载它们，单独保存每个向量则会变得很麻烦。毕竟，我们可能有数百个参数散布在各处。因此，深度学习框架提供了内置函数来保存和加载整个网络。需要注意的一个重要细节是，这将保存模型的参数而不是保存整个模型。例如，如果我们有一个3层多层感知机，我们需要单独指定架构。因为模型本身可以包含任意代码，所以模型本身难以序列化。因此，为了恢复模型，我们需要用代码生成架构，然后从磁盘加载参数。让我们从熟悉的多层感知机开始尝试一下。



(continues on next page)

5.5. 读写文件

---

## 第 228 页

(continued from previous page)



接下来，我们将模型的参数存储在一个叫做“mlp.params”的文件中。



为了恢复模型，我们实例化了原始多层感知机模型的一个备份。这里我们不需要随机初始化模型参数，而是直接读取文件中存储的参数。





由于两个实例具有相同的模型参数，在输入相同的x时，两个实例的计算结果应该相同。让我们来验证一下。





小结

• save和load函数可用于张量对象的文件读写。

· 我们可以通过参数字典保存和加载网络的全部参数。

·保存架构必须在代码中完成，而不是在参数中完成。

---

## 第 229 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 5. 深度学习计算 练习
Structured table: <table><tr><td>Fri Aug 18 06:58:06 2023</td>
</tr>
<tr><td>NVIDIA-SMI 470.161.03 Driver Version: 470.161.03 CUDA Version: 11.7 一</td>
</tr>
<tr><td>+</td>
</tr>
<tr><td>GPU Name Persistence-M| Bus-Id Disp.A | Volatile Uncorr. ECC I</td>
</tr>
<tr><td>Fan Temp Perf Pwr:Usage/Cap| Memory-Usage | GPU-Util Compute M. I</td>
</tr>
<tr><td>1 1 I MIG M.

[图像描述] part02_67f62b2cebeecfc2660122b662642f9e936f156870f99ba8c15c485614992759.jpg

The image is an `nvidia-smi` terminal/table output dated **Fri Aug 18 06:58:06 2023**, showing **NVIDIA-SMI 470.161.03**, **Driver Version: 470.161.03**, and **CUDA Version: 11.7**.

It lists three GPUs, all labeled **Tesla V100-SXM2...**, with Persistence-M **Off**, Disp.A **Off**, ECC uncorrected errors **0**, fan **N/A**, and MIG **N/A**.

- **GPU 0**: Bus-Id `00000000:00:1B.0`; **41C**, **P0**, **42W / 300W**, memory **0MiB / 16160MiB**, GPU-Util **0%**, Compute M. **Default**.
- **GPU 1**: Bus-Id `00000000:00:1C.0`; **44C**, **P0**, **113W / 300W**, memory **1456MiB / 16160MiB**, GPU-Util **53%**, **Default**.

I</td>
</tr>
<tr><td>1 1 I MIG M. I</td>
</tr>
<tr><td>1 0 Tesla V100-SXM2... Off 00000000:00:1B.0 Off | 0</td>
</tr>
<tr><td>|N/A 41C P0 42W / 300W I 0MiB / 16160MiB | 0% Default |</td>
</tr>
<tr><td></td>
</tr>
<tr><td>I 一 一 N/AI</td>
</tr>
<tr><td>+ 十</td>
</tr>
<tr><td>1 1 Tesla V100-SXM2... Off 1 00000000:00:1C.

- **GPU 2**: Bus-Id `00000000:00:1D.0`; **43C**, **P0**, **120W / 300W**, memory **1358MiB / 16160MiB**, GPU-Util **55%**, **Default**.

Technical meaning: a system-monitoring snapshot of GPU temperature, power draw, memory usage, and utilization for three NVIDIA Tesla V100 GPUs.

.. Off 1 00000000:00:1C.0 Off 1 0</td>
</tr>
<tr><td>N/A 44C P0 113W / 300W I 1456MiB / 16160MiB I 53% Default |</td>
</tr>
<tr><td>一 一 I N/AI</td>
</tr>
<tr><td>X</td>
</tr>
<tr><td>1 2 Tesla V100-SXM2.. Off 」 00000000:00:1D.0 Off 1 0</td>
</tr>
<tr><td>N/A 43C P0 120W / 300W I 1358MiB / 16160MiB I 55% Default |</td>
</tr>
</table>

<table><tr><td>Fri Aug 18 06:58:06 2023</td>
</tr>
<tr><td>NVIDIA-SMI 470.161.03 Driver Version: 470.161.03 CUDA Version: 11.7 一</td>
</tr>
<tr><td>+</td>
</tr>
<tr><td>GPU Name Persistence-M| Bus-Id Disp.A | Volatile Uncorr. ECC I</td>
</tr>
<tr><td>Fan Temp Perf Pwr:Usage/Cap| Memory-Usage | GPU-Util Compute M. I</td>
</tr>
<tr><td>1 1 I MIG M. I</td>
</tr>
<tr><td>1 0 Tesla V100-SXM2... Off 00000000:00:1B.0 Off | 0</td>
</tr>
<tr><td>|N/A 41C P0 42W / 300W I 0MiB / 16160MiB | 0% Default |</td>
</tr>
<tr><td></td>
</tr>
<tr><td>I 一 一 N/AI</td>
</tr>
<tr><td>+ 十</td>
</tr>
<tr><td>1 1 Tesla V100-SXM2... Off 1 00000000:00:1C.

.. Off 1 00000000:00:1C.0 Off 1 0</td>
</tr>
<tr><td>N/A 44C P0 113W / 300W I 1456MiB / 16160MiB I 53% Default |</td>
</tr>
<tr><td>一 一 I N/AI</td>
</tr>
<tr><td>X</td>
</tr>
<tr><td>1 2 Tesla V100-SXM2.. Off 」 00000000:00:1D.0 Off 1 0</td>
</tr>
<tr><td>N/A 43C P0 120W / 300W I 1358MiB / 16160MiB I 55% Default |</td>
</tr>
</table>
(continues on next page)

练习

1. 即使不需要将经过训练的模型部署到不同的设备上，存储模型参数还有什么实际的好处？

2. 假设我们只想复用网络的一部分，以将其合并到不同的网络架构中。比如想在一个新的网络中使用之前网络的前两层，该怎么做？

3.

如何同时保存网络架构和参数？需要对架构加上什么限制?

Discussions79

5.6 GPU

在表1.5.1中,我们回顾了过去20年计算能力的快速增长。简而言之，自2000年以来，GPU性能每十年增长1000倍。本节，我们将讨论如何利用这种计算性能进行研究。首先是如何使用单个GPU，然后是如何使用多个GPU和多个服务器(具有多个GPU)。

我们先看看如何使用单个NVIDIA GPU进行计算。首先，确保至少安装了一个NVIDIA GPU。然后，下载NVIDIA驱动和CUDA80并按照提示设置适当的路径。当这些准备工作完成，就可以使用nvidia-smi命令来查看显卡信息。

!nvidia-smi

79 https://discuss.d21.ai/t/1839

80 https://developer.nvidia.com/cuda-downloads

---

## 第 230 页

(continued from previous page)



在PyTorch中，每个数组都有一个设备（device），我们通常将其称为环境（context）。默认情况下，所有变量和相关的计算都分配给CPU。有时环境可能是GPU。当我们跨多个服务器部署作业时，事情会变得更加棘手。通过智能地将数组分配给环境，我们可以最大限度地减少在设备之间传输数据的时间。例如，当在带有GPU的服务器上训练神经网络时，我们通常希望模型的参数在GPU上。

要运行此部分中的程序，至少需要两个GPU。注意，对大多数桌面计算机来说，这可能是奢侈的，但在云中很容易获得。例如可以使用AWSEC2的多GPU实例。本书的其他章节大都不需要多个GPU，而本节只是为了展示数据如何在不同的设备之间传递。

5.6.1 计算设备

我们可以指定用于存储和计算的设备，如CPU和GPU。

5.6.1 计算设备

我们可以指定用于存储和计算的设备，如CPU和GPU。默认情况下，张量是在内存中创建的，然后使用CPU计算它。

在PyTorch中，CPU和GPU可以用torch.device('cpu')和torch.device('cuda')表示。应该注意的是，cpu设备意味着所有物理CPU和内存，这意味着PyTorch的计算将尝试使用所有CPU核心。然而，gpu设备只代表一个卡和相应的显存。如果有多个GPU，我们使用torch.device(f'cuda:{i}'）来表示第i块GPU(i从0开始)。另外，cuda:0和cuda是等价的。



我们可以查询可用gpu的数量。

---

## 第 231 页

现在我们定义了两个方便的函数，这两个函数允许我们在不存在所需所有GPU的情况下运行代码。





5.6.2 张量与GPU

我们可以查询张量所在的设备。默认情况下，张量是在CPU上创建的。





需要注意的是，无论何时我们要对多个项进行操作，它们都必须在同一个设备上。例如，如果我们对两个张量求和，我们需要确保两个张量都位于同一个设备上，否则框架将不知道在哪里存储结果，甚至不知道在哪里执行计算。

---

## 第 232 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5.6.1:复制数据以在同一设备上执行操作
Context: 如果我们要计算X+Y，我们需要决定在哪里执行这个操作。例如，如图5.6.1所示，我们可以将x传输到第二个GPU并在那里执行操作。不要简单地x加上Y，因为这会导致异常，运行时引擎不知道该怎么做：它在同一设备上找不到数据会导致失败。由于Y位于第二个GPU上，所以我们需要将x移到那里，然后才能执行相加运算。

存储在GPU上

有几种方法可以在GPU上存储张量。例如，我们可以在创建张量时指定存储设备。接下来，我们在第一个gpu上创建张量变量X。在GPU上创建的张量只消耗这个GPU的显存。我们可以使用nvidia-smi命令查看显存使用情况。一般来说，我们需要确保不创建超过GPU显存限制的数据。





假设我们至少有两个GPU，下面的代码将在第二个GPU上创建一个随机张量。

假设我们至少有两个GPU，下面的代码将在第二个GPU上创建一个随机张量。





复制

如果我们要计算X+Y，我们需要决定在哪里执行这个操作。例如，如图5.6.1所示，我们可以将x传输到第二个GPU并在那里执行操作。不要简单地x加上Y，因为这会导致异常，运行时引擎不知道该怎么做：它在同一设备上找不到数据会导致失败。由于Y位于第二个GPU上，所以我们需要将x移到那里，然后才能执行相加运算。

图5.6.1:复制数据以在同一设备上执行操作

---

## 第 233 页

现在数据在同一个GPU上(z和Y都在)，我们可以将它们相加。





假设变量z已经存在于第二个GPU上。如果我们还是调用z.cuda(1)会发生什么？它将返回z，而不会复制并分配新内存。



True

旁注

人们使用GPU来进行机器学习，因为单个GPU相对运行速度快。但是在设备（CPU、GPU和其他机器）之间传输数据比计算慢得多。这也使得并行化变得更加困难，因为我们必须等待数据被发送（或者接收），然后才能继续进行更多的操作。这就是为什么拷贝操作要格外小心。根据经验，多个小操作比一个大操作糟糕得多。此外，一次执行几个操作比代码中散布的许多单个操作要好得多。如果一个设备必须等待另一个设备才能执行其他操作，那么这样的操作可能会阻塞。

如果一个设备必须等待另一个设备才能执行其他操作，那么这样的操作可能会阻塞。这有点像排队订购咖啡，而不像通过电话预先订购：当客人到店的时候，咖啡已经准备好了。

最后，当我们打印张量或将张量转换为NumPy格式时，如果数据不在内存中，框架会首先将其复制到内存中，这会导致额外的传输开销。更糟糕的是，它现在受制于全局解释器锁，使得一切都得等待Python完成。

5.6.3 神经网络与GPU

类似地，神经网络模型可以指定设备。下面的代码将模型参数放在GPU上。



在接下来的几章中，我们将看到更多关于如何在GPU上运行模型的例子，因为它们将变得更加计算密集。  
当输入为GPU上的张量时，模型将在同一GPU上计算结果。

---

## 第 234 页

让我们确认模型参数存储在同一个GPU上。





总之，只要所有的数据和参数都在同一个设备上，我们就可以有效地学习模型。在下面的章节中，我们将看到几个这样的例子。

小结

·我们可以指定用于存储和计算的设备，例如CPU或GPU。默认情况下，数据在主内存中创建，然后使用CPU进行计算。

·深度学习框架要求计算的所有输入数据都在同一设备上，无论是CPU还是GPU。

·不经意地移动数据可能会显著降低性能。一个典型的错误如下：计算GPU上每个小批量的损失，并在命令行中将其报告给用户(或将其记录在NumPyndarray中)时，将触发全局解释器锁，从而使所有GPU阻塞。最好是为GPU内部的日志分配内存，并且只移动较大的日志。

练习

1.

尝试一个计算量更大的任务，比如大矩阵的乘法，看看CPU和GPU之间的速度差异。再试一个计算量很小的任务呢?

2. 我们应该如何在GPU上读写模型参数？

3. 测量计算1000个100×100矩阵的矩阵乘法所需的时间，并记录输出矩阵的Frobenius范数，一次记录一个结果，而不是在GPU上保存日志并仅传输最终结果。

4. 测量同时在两个GPU上执行两个矩阵乘法与在一个GPU上按顺序执行两个矩阵乘法所需的时间。提示：应该看到近乎线性的缩放。

Discussions⁸1

81https://discuss.d21.ai/t/1841

---

## 第 235 页

卷积神经网络

在前面的章节中，我们遇到过图像数据。这种数据的每个样本都由一个二维像素网格组成，每个像素可能是一个或者多个数值，取决于是黑白还是彩色图像。到目前为止，我们处理这类结构丰富的数据的方式还不够有效。我们仅仅通过将图像数据展平成一维向量而忽略了每个图像的空间结构信息，再将数据送入一个全连接的多层感知机中。因为这些网络特征元素的顺序是不变的，因此最优的结果是利用先验知识，即利用相近像素之间的相互关联性，从图像数据中学习得到有效的模型。

本章介绍的卷积神经网络（convolutional neural network，CNN）是一类强大的、为处理图像数据而设计的神经网络。

本章介绍的卷积神经网络（convolutional neural network，CNN）是一类强大的、为处理图像数据而设计的神经网络。基于卷积神经网络架构的模型在计算机视觉领域中已经占主导地位，当今几乎所有的图像识别、目标检测或语义分割相关的学术竞赛和商业应用都以这种方法为基础。

现代卷积神经网络的设计得益于生物学、群论和一系列的补充实验。卷积神经网络需要的参数少于全连接架构的网络，而且卷积也很容易用GPU并行计算。因此卷积神经网络除了能够高效地采样从而获得精确的模型还能够高效地计算。久而久之，从业人员越来越多地使用卷积神经网络。

久而久之，从业人员越来越多地使用卷积神经网络。即使在通常使用循环神经网络的一维序列结构任务上(例如音频、文本和时间序列分析).卷积神经网络也越来越受欢迎。通过对卷积神经网络一些巧妙的调整，也使它们在图结构数据和推荐系统中发挥作用。

在本章的开始，我们将介绍构成所有卷积网络主干的基本元素。这包括卷积层本身、填充（padding）和步幅(stride）的基本细节、用于在相邻区域汇聚信息的汇聚层（pooling)、在每一层中多通道（channel）的使用，以及有关现代卷积网络架构的仔细讨论。

在本章的最后，我们将介绍一个完整的、可运行的LeNet模型：这是第一个成功应用的卷积神经网络，比现代深度学习兴起时间还要早。在下一章中，我们将深入研究一些流行的、相对较新的卷积神经网络架构的完整实现，这些网络架构涵盖了现代从业者通常使用的大多数经典技术。
