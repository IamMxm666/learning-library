# 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

> 来源文件：`动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 6/8 部分

---

## 第 494 页

· 在凸二次问题中，可以对动量法进行明确而详细的分析。

• 动量法的实现非常简单，但它需要我们存储额外的状态向量(动量v)。

练习

1. 使用动量超参数和学习率的其他组合，观察和分析不同的实验结果。

2. 试试梯度下降和动量法来解决一个二次问题，其中有多个特征值，即 $\begin{array} { r } { | f ( x ) = \frac { 1 } { 2 } \sum _ { i } \lambda _ { i } x _ { i } ^ { 2 } } \end{array}$ ，例如 ${ \Lambda } _ { i } = 2 ^ { - i } .$ 0绘制出x的值在初始化 $\boldsymbol { x } _ { i } = 1$ 时如何下降。

3.

推导 $\begin{array} { r } { h ( \mathbf { x } ) = \frac { 1 } { 2 } \mathbf { x } ^ { \top } \mathbf { Q } \mathbf { x } + \mathbf { x } ^ { \top } \mathbf { c } + i \mathbf { \Omega } } \end{array}$ 6的最小值和最小化器。

4. 当我们执行带动量法的随机梯度下降时会有什么变化？当我们使用带动量法的小批量随机梯度下降时会发生什么？试验参数如何？

Discussions136

11.7 AdaGrad算法

我们从有关特征学习中并不常见的问题入手。

11.7.1 稀疏特征和学习率

假设我们正在训练一个语言模型。

11.7.1 稀疏特征和学习率

假设我们正在训练一个语言模型。为了获得良好的准确性，我们大多希望在训练的过程中降低学习率，速度通常为 $\mathcal { O } ( t ^ { - \frac { 1 } { 2 } } )$ 或更低。现在讨论关于稀疏特征（即只在偶尔出现的特征）的模型训练，这对自然语言来说很常见。例如，我们看到“预先条件”这个词比“学习”这个词的可能性要小得多。但是，它在计算广告学和个性化协同过滤等其他领域也很常见。

只有在这些不常见的特征出现时，与其相关的参数才会得到有意义的更新。

只有在这些不常见的特征出现时，与其相关的参数才会得到有意义的更新。鉴于学习率下降，我们可能最终会面临这样的情况：常见特征的参数相当迅速地收敛到最佳值，而对于不常见的特征，我们仍缺乏足够的观测以确定其最佳值。换句话说，学习率要么对于常见特征而言降低太慢，要么对于不常见特征而言降低太快。解决此问题的一个方法是记录我们看到特定特征的次数，然后将其用作调整学习率。即我们可以使用大小为 $\begin{array} { r } { \eta _ { i } = \frac { \eta _ { 0 } } { \sqrt { s ( i ,

即我们可以使用大小为 $\begin{array} { r } { \eta _ { i } = \frac { \eta _ { 0 } } { \sqrt { s ( i , t ) + c } } } \end{array}$ 的学习率，而不是 $\begin{array} { r } { \eta = \frac { \eta _ { 0 } } { \sqrt { t + c } } } \end{array}$ 。在这里 $s ( i , t )$ 计下了我们截至t时观察到功能i的次数。这其实很容易实施且不产生额外损耗。

AdaGrad算法 (Duchi et al., 2011)通过将粗略的计数器 $\cdot s ( i , t )$ 替换为先前观察所得梯度的平方之和来解决这个问题。它使用 $s ( i , t + 1 ) = s ( i , t ) + \bigl ( \partial _ { i } f ( \mathbf { x } ) \bigr ) ^ { 2 }$ 来调整学习率。

t ) + \bigl ( \partial _ { i } f ( \mathbf { x } ) \bigr ) ^ { 2 }$ 来调整学习率。这有两个好处：首先，我们不再需要决定梯度何时算足够大。其次，它会随梯度的大小自动变化。通常对应于较大梯度的坐标会显著缩小，而其他梯度较小的坐标则会得到更平滑的处理。在实际应用中，它促成了计算广告学及其相关问题中非常有效的优化程序。但是，它遮盖了AdaGrad固有的一些额外优势，这些优势在预处理环境中很容易被理解。

136 https://discuss.d21.ai/t/4328

---

## 第 495 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\kappa = \frac { \Lambda _ { 1 } } { \Lambda _ { d } } .\tag{11.7.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\partial _ { \bar { \bf x } } \bar { f } ( \bar { \bf x } ) = \Lambda \bar { \bf x } + \bar { \bf c } = \Lambda \left( \bar { \bf x } - \bar { \bf x } _ { 0 } \right) ,\tag{11.7.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } ) = \bar { f } ( \bar { \mathbf { x } } ) = \frac { 1 } { 2 } \bar { \mathbf { x } } ^ { \top } \mathbf { \Lambda } \bar { \mathbf { x } } + \bar { \mathbf { c } } ^ { \top } \bar { \mathbf { x } } + b .\tag{11.7.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\tilde { \bf Q } = \mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( { \bf Q } ) { \bf Q } \mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( { \bf Q } ) .\tag{11.7.3}
$$

11.7.2 预处理

凸优化问题有助于分析算法的特点。毕竟对大多数非凸问题来说，获得有意义的理论保证很难，但是直觉和洞察往往会延续。让我们来看看最小化 $\begin{array} { r } { f ( \mathbf { x } ) = \frac { 1 } { 2 } \mathbf { x } ^ { \top } \mathbf { 0 } \mathbf { x } + \mathbf { c } ^ { \top } \mathbf { x } + } \end{array}$ b这一问题。

正如在11.

正如在11.6节中那样，我们可以根据其特征分解 $\mathbf { Q } = \mathbf { U } ^ { \top } \mathbf { A } \mathbf { U }$ 重写这个问题，来得到一个简化得多的问题，使每个坐标都可以单独解出：

$$
f ( \mathbf { x } ) = \bar { f } ( \bar { \mathbf { x } } ) = \frac { 1 } { 2 } \bar { \mathbf { x } } ^ { \top } \mathbf { \Lambda } \bar { \mathbf { x } } + \bar { \mathbf { c } } ^ { \top } \bar { \mathbf { x } } + b .\tag{11.7.1}
$$

在这里我们使用 $\begin{array} { r } { \vec { \mathrm { ~  ~ \int ~ } } { \bf x } = { \bf U } { \bf x } ,

1}
$$

在这里我们使用 $\begin{array} { r } { \vec { \mathrm { ~  ~ \int ~ } } { \bf x } = { \bf U } { \bf x } , } \end{array}$ 且因此 $\begin{array} { r } { \mathbf { c } = \mathbf { U } \mathbf { c } _ { \circ } } \end{array}$ 修改后优化器为 $\bar { \mathbf { x } } = - \mathbf { \Lambda } \mathbf { { \Lambda } } ^ { - 1 } \dot { \mathbf { 0 } }$ 且最小值为 $- \frac { 1 } { 2 } \bar { \mathbf { c } } ^ { \top } \mathbf { A } ^ { - 1 } \bar { \mathbf { c } } + b \circ$ 这样更容易计算，因为Λ是一个包含Q特征值的对角矩阵。

如果稍微扰动 $| \mathbf { c } ,$ 我们会期望在f的最小化器中只产生微小的变化。遗憾的是，情况并非如此。

$ 我们会期望在f的最小化器中只产生微小的变化。遗憾的是，情况并非如此。虽然c的微小变化导致了c同样的微小变化，但f的（以及f的）最小化器并非如此。每当特征值 $\Lambda _ { i }$ 很大时，我们只会看到 $| { \bar { x } } _ { i }$ 和f的最小值发声微小变化。相反，对小的 $\mathbf { \Lambda } _ { \Lambda _ { i } }$ 来说， $\bar { x } _ { i }$ 的变化可能是剧烈的。最大和最小的特征值之比称为优化问题的条件数(condition number)。

$$
\kappa = \frac { \Lambda _ { 1 } } { \Lambda _ { d } } .\tag{11.7.2}
$$

如果条件编号 $\cdot \kappa ^ { \prime }$ 很大，准确解决优化问题就会很难。

\tag{11.7.2}
$$

如果条件编号 $\cdot \kappa ^ { \prime }$ 很大，准确解决优化问题就会很难。我们需要确保在获取大量动态的特征值范围时足够谨慎：难道我们不能简单地通过扭曲空间来“修复”这个问题，从而使所有特征值都是1？理论上这很容易：我们只需要Q的特征值和特征向量即可将问题从x整理到z $\mathbf { \partial : } = \mathbf { \partial } \Lambda ^ { \frac { 1 } { 2 } } \mathbf { U } \mathbf { x }$ 中的一个。在新的坐标系中， $\mathbf { x } ^ { \top } \mathbf { Q x }$ 可以被简化为 $\| \mathbf { z } \| ^ { 2 }$ 。可惜，这是一个相当不切实际的想法。一般而言，计算特征值和特征向量要比解决实际问题“贵”得多。

一般而言，计算特征值和特征向量要比解决实际问题“贵”得多。

虽然准确计算特征值可能会很昂贵，但即便只是大致猜测并计算它们，也可能已经比不做任何事情好得多。  
特别是，我们可以使用0的对角线条目并相应地重新缩放它。这比计算特征值开销小的多。

$$
\tilde { \bf Q } = \mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( { \bf Q } ) { \bf Q } \mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( { \bf Q } ) .\tag{11.7.

\tag{11.7.3}
$$

在这种情况下，我们得到了 $\tilde { \bf Q } _ { i j } = { \bf Q } _ { i j } / \sqrt { { \bf Q } _ { i i } { \bf Q } _ { j j } }$ ，特别注意对于所有i， $\tilde { \bf Q } _ { i i } = 1 _ { \circ }$ 在大多数情况下，这大大简化了条件数。例如我们之前讨论的案例，它将完全消除眼下的问题，因为问题是轴对齐的。

遗憾的是，我们还面临另一个问题：在深度学习中，我们通常情况甚至无法计算目标函数的二阶导数：对于 $\mathbf { \hat { x } } \in \mathbb { R } ^ { d }$ ，即使只在小批量上，二阶导数可能也需要 $\mathcal { O } ( d ^ { 2 } )$ 空间来计算，导致几乎不可行。

AdaGrad算法巧妙的思路是，使用一个代理来表示黑塞矩阵（Hessian）的对角线，既相对易于计算又高效。

为了了解它是如何生效的，让我们来看看 $\bar { f } ( \bar { \bf x } )$ 。我们有

$$
\partial _ { \bar { \bf x } } \bar { f } ( \bar { \bf x } ) = \Lambda \bar { \bf x } + \bar { \bf c } = \Lambda \left( \bar { \bf x } - \bar { \bf x } _ { 0 } \right) ,\tag{11.7.4}
$$

其中 $\mathfrak { I } _ { \bar { \mathbf { X } } _ { 0 } }$ 是 $\cdot \bar { f }$ 的优化器。因此，梯度的大小取决于Λ和与最佳值的差值。如果 $\bar { \mathbf { x } } - \bar { \mathbf { x } } _ { 0 }$ 没有改变，那这就是我们所求的。

如果 $\bar { \mathbf { x } } - \bar { \mathbf { x } } _ { 0 }$ 没有改变，那这就是我们所求的。毕竟在这种情况下，梯度 $\bar { \partial _ { \bar { \mathbf { x } } } f } ( \bar { \mathbf { x } } )$ 的大小就足够 $\vec { \textbf { J } }$ 。由于AdaGrad算法是一种随机梯度下降算法，所以即使是在最佳值中，我们也会看到具有非零方差的梯度。因此，我们可以放心地使用梯度的方差作为黑塞矩阵比例的廉价替代。详尽的分析（要花几页解释）超出 $\vec { \textbf { J } }$ 本节的范围，请读者参考(Duchi et al., 2011)。

---

## 第 496 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { g } _ { t } = \partial _ { \mathbf { w } } l ( y _ { t } , f ( \mathbf { x } _ { t } , \mathbf { w } ) ) , } \\
 & { \mathbf { s } _ { t } = \mathbf { s } _ { t - 1 } + \mathbf { g } _ { t } ^ { 2 } , } \\
 & { \mathbf { w } _ { t } = \mathbf { w } _ { t - 1 } - \frac { \eta } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \cdot \mathbf { g } _ { t } . }

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 } .\tag{11.7.6}
$$

\end{array}\tag{11.7.5}
$$

11.7.3 算法

让我们接着上面正式开始讨论。我们使用变量 $\mathbf { \_ s } _ { t }$ 来累加过去的梯度方差，如下所示：

$$
\begin{array} { r l } & { \mathbf { g } _ { t } = \partial _ { \mathbf { w } } l ( y _ { t } , f ( \mathbf { x } _ { t } , \mathbf { w } ) ) , } \\
 & { \mathbf { s } _ { t } = \mathbf { s } _ { t - 1 } + \mathbf { g } _ { t } ^ { 2 } , } \\
 & { \mathbf { w } _ { t } = \mathbf { w } _ { t - 1 } - \frac { \eta } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \cdot \mathbf { g } _ { t } . }

\end{array}\tag{11.7.5}
$$

在这里，操作是按照坐标顺序应用。也就是说， $\mathbf { v } ^ { 2 }$ 有条目 $v _ { i \circ } ^ { 2 }$ 同样， $\scriptstyle { \frac { 1 } { \sqrt { v } } }$ 有条目 $\frac { 1 } { \sqrt { v _ { i } } }$ ，并且u·v有条目 $u _ { i } v _ { i \circ }$ 与之前一样， $\eta \mathrm { . }$ 是学习率，∈是一个为维持数值稳定性而添加的常数，用来确保我们不会除 $\downarrow \downarrow 0 _ { \circ }$ 最后，我们初始化 ${ \bf s } _ { 0 } = { \bf 0 } _ { \mathrm { { c } } }$

就像在动量法中我们需要跟踪一个辅助变量一样，在AdaGrad算法中，我们允许每个坐标有单独的学习率。

与SGD算法相比，这并没有明显增加AdaGrad的计算代价，因为主要计算用在 $l \big ( y _ { t } , f ( \mathbf { x } _ { t } , \mathbf { w } ) \big )$ 及其导数。

请注意，在 $\mathbf { \dot { s } } _ { t }$ 中累加平方梯度意味着 $\scriptstyle \mathbf { s } _ { t }$ 基本上以线性速率增长（由于梯度从最初开始衰减，实际上比线性慢一些)。这产生了一个学习率 $\mathcal { O } ( t ^ { - \frac { 1 } { 2 } } )$ )，但是在单个坐标的层面上进行了调整。对于凸问题，这完全足够 $\scriptstyle { \overrightarrow { \int \phantom { t } } } \circ$ 然而，在深度学习中，我们可能希望更慢地降低学习率。

这引出了许多AdaGrad算法的变体，我们将在后续章节中讨论它们。眼下让我们先看看它在二次凸问题中的表现如何。我们仍然以同一函数为例：

$$
f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 } .\tag{11.7.6}
$$

我们将使用与之前相同的学习率来实现AdaGrad算法，即 $\lvert \eta = 0 . 4 _ { \mathrm { c } }$ 可以看到，自变量的迭代轨迹较平滑。但由于 $\mathbf { \Delta } _ { s _ { t } }$ 的累加效果使学习率不断衰减，自变量在迭代后期的移动幅度较小。

---

## 第 497 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 我们将学习率提高到2，可以看到更好的表现。这已经表明，即使在无噪声的情况下，学习率的降低可能相当剧烈，我们需要确保参数能够适当地收敛。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.7.4 从零开始实现

[图像描述] part03_194801f803abda801a66ab90ff9a49639780c0e470eb2078215a3b10d4dd41a3.jpg

A 2D mathematical plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. The x-axis shows tick labels **0, -4, -2**; the y-axis shows **0, -1, -2, -3**. Blue contour-like curves sweep across the plot, mostly concave and opening right/up, including one passing near the origin. An orange trajectory of dots, connected by a thin orange line, moves from lower-left near approximately **(-5, -2)** toward upper-right near approximately **(-2.3, -0.1)**. Several orange dots are larger along the lower-left segment, tapering to small dots at the upper end. The image likely illustrates an iterative optimization path or trajectory over level sets/contours, but no title, legend, or equations are visible.

[图像描述] part03_ce9ed58dd04bd55d6434b7b780f2cb20a0edf4d88090a5891bd8680f4b7c40f0.jpg

The image is a 2D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **0, −1, −2, −3** on x2. Blue curved lines form nested level sets/contours of an objective function, elongated roughly horizontally. An orange optimization trajectory begins at a point near **(−5.2, −2)**, moves diagonally upward-right to about **(−3, 0)**, then proceeds horizontally right along **x2 = 0** toward the origin. Orange dots mark successive iterates, becoming denser near **x1 = 0**. Technically, this appears to illustrate an iterative optimization process—such as gradient descent—on a function with curved contours, with the trajectory approaching a minimum near the origin. No title or legend is visible.

我们将学习率提高到2，可以看到更好的表现。这已经表明，即使在无噪声的情况下，学习率的降低可能相当剧烈，我们需要确保参数能够适当地收敛。





11.7.4 从零开始实现

同动量法一样，AdaGrad算法需要对每个自变量维护同它一样形状的状态变量。



(continues on next page)

---

## 第 498 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.7.5 简洁实现

[图像描述] part03_161c3734d98ed0226eec42f0bcbfbcab60bb67dab306d14e51336449c2bbc864.jpg

A line graph plots **loss** (vertical y-axis) against **epoch** (horizontal x-axis). The y-axis ranges from **0.225 to 0.350** in increments of **0.025**; the x-axis ranges from **0.0 to 2.0** with gridlines and labeled ticks at 0.0, 0.5, 1.0, 1.5, and 2.0.

A single blue line shows loss starting near **0.267** at about epoch **0.1**, dropping sharply to roughly **0.247** by epoch **0.2**, then fluctuating slightly between about **0.244 and 0.249** through epoch **2.0**. No title or legend is visible.

Educational/technical meaning: this is a typical training-loss curve showing rapid initial improvement followed by a plateau/convergence, commonly used to monitor machine-learning model training over epochs.

(continued from previous page)



与11.5节一节中的实验相比，这里使用更大的学习率来训练模型。







11.7.5 简洁实现

我们可直接使用深度学习框架中提供的AdaGrad算法来训练模型。

---

## 第 499 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 小结

[图像描述] part03_60862be1568452a5ab9ed710a082901e6cc7cab7a10e2249f57cda0511241028.jpg

A line chart with a y-axis labeled **“loss”** (ticks: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and an x-axis labeled **“epoch”** (ticks: 0, 1, 2, 3, 4). A single blue curve begins near loss ≈0.28 just after epoch 0, drops sharply to about 0.25 by roughly epoch 0.5, then levels off near 0.245–0.247 with minor fluctuations through epoch 4. Gray gridlines are visible; there is no title or legend. Technically, it depicts a training-loss curve over epochs, showing rapid initial improvement followed by convergence/plateau, typical in machine-learning optimization.

小结

· AdaGrad算法会在单个坐标层面动态降低学习率。

· AdaGrad算法利用梯度的大小作为调整进度速率的手段：用较小的学习率来补偿带有较大梯度的坐标。

·在深度学习问题中，由于内存和计算限制，计算准确的二阶导数通常是不可行的。梯度可以作为一个有效的代理。

·如果优化问题的结构相当不均匀，AdaGrad算法可以帮助缓解扭曲。

· AdaGrad算法对于稀疏特征特别有效，在此情况下由于不常出现的问题，学习率需要更慢地降低。

· 在深度学习问题上，AdaGrad算法有时在降低学习率方面可能过于剧烈。我们将在11.10节一节讨论缓解这种情况的策略。

练习

1.

证明对于正交矩阵U和向量c，以下等式成立： $\| \mathbf { c } - \delta \| _ { 2 } = \| \mathbf { U } \mathbf { c } - \mathbf { U } \delta \| _ { 2 } \mathsf { c }$ 为什么这意味着在变量的正交变化之后，扰动的程度不会改变？

2. 尝试对函数 $f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 }$ 、以及它旋转45度后的函数即 $f ( \mathbf { x } ) = 0 . 1 ( x _ { 1 } + x _ { 2 } ) ^ { 2 } + 2 ( x _ { 1 } - x _ { 2 } ) ^ { 2 }$ 使用AdaGrad算法。它的表现会不同吗?

3.

3. 证明格什戈林圆盘定理137，其中提到，矩阵M的特征值 $\lambda _ { i }$ 在至少一个j的选项中满足 $| \lambda _ { i } - \mathbf { M } _ { j j } | ~ \leq$ $\textstyle \sum _ { k \neq j } | \mathbf { M } _ { j k }$ 的要求。

4. 关于对角线预处理矩阵 $\mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( \mathbf { M } ) \mathbf { M } \mathrm { d i a g } ^ { - \frac { 1 } { 2 } } ( \mathbf { M } )$ 的特征值，格什戈林的定理告诉了我们什么？

5. 尝试对适当的深度网络使用AdaGrad算法，例如，6.6节中应用于Fashion-MNIST的深度网络。

6. 要如何修改AdaGrad算法，才能使其在学习率方面的衰减不那么激进?

要如何修改AdaGrad算法，才能使其在学习率方面的衰减不那么激进?

Discussions¹38

137 https://en.wikipedia.org/wiki/Gershgorin\_circle\_theorem

138 https://discuss.d21.ai/t/4319

---

## 第 500 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l r } & { \mathbf { s } _ { t }  \gamma \mathbf { s } _ { t - 1 } + ( 1 - \gamma ) \mathbf { g } _ { t } ^ { 2 } , } & \\
 & { \mathbf { x } _ { t }  \mathbf { x } _ { t - 1 } - \displaystyle \frac { \eta } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \odot \mathbf { g } _ { t } . } & \end{array}\tag{11.8.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { s } _ { t } = ( 1 - \gamma ) \mathbf { g } _ { t } ^ { 2 } + \gamma \mathbf { s } _ { t - 1 } } \\
 & { \quad = ( 1 - \gamma ) \left( \mathbf { g } _ { t } ^ { 2 } + \gamma \mathbf { g } _ { t - 1 } ^ { 2 } + \gamma ^ { 2 } \mathbf { g } _ { t - 2 } + \ldots , \right) . } \end{array}\tag{11.8.2}
$$

11.8 RMSProp算法

11.7节中的关键问题之一，是学习率按预定时间表 $\mathcal { O } ( t ^ { - \frac { 1 } { 2 } } )$ 显著降低。虽然这通常适用于凸问题，但对于深度学习中遇到的非凸问题，可能并不理想。但是，作为一个预处理器，Adagrad算法按坐标顺序的适应性是非常可取的。

(Tieleman and Hinton, 2012)建议以RMSProp算法作为将速率调度与坐标自适应学习率分离的简单修复方法。

(Tieleman and Hinton, 2012)建议以RMSProp算法作为将速率调度与坐标自适应学习率分离的简单修复方法。问题在于，Adagrad算法将梯度 $\dot { \mathbf { g } } _ { t }$ 的平方累加成状态矢量 $\mathbf { s } _ { t } = \mathbf { s } _ { t - 1 } + \mathbf { g } _ { t } ^ { 2 }$ 因此，由于缺乏规范化，没有约束力， $\mathbf { s } _ { t }$ 持续增长，几乎上是在算法收敛时呈线性递增。

解决此问题的一种方法是使用 $\mathbf { s } _ { t } / t _ { \circ }$ 对 $\scriptstyle \mathbf { g } _ { t }$ 的合理分布来说，它将收敛。遗憾的是，限制行为生效可能需要很长时间，因为该流程记住了值的完整轨迹。

遗憾的是，限制行为生效可能需要很长时间，因为该流程记住了值的完整轨迹。另一种方法是按动量法中的方式使用泄漏平均值，即 $\mathbf { \delta } \mathbf { s } _ { t } \gets$ $\gamma \mathbf { s } _ { t - 1 } + ( 1 - \gamma ) \mathbf { g } _ { t } ^ { 2 }$ ，其中参数 $\gamma > 0 _ { \mathfrak { c } }$ 保持所有其它部分不变就产生了RMSProp算法。

11.8.1 算法

让我们详细写出这些方程式。

$$
\begin{array} { r l r } & { \mathbf { s } _ { t }  \gamma \mathbf { s } _ { t - 1 } + ( 1 - \gamma ) \mathbf { g } _ { t } ^ { 2 } ,

} & \\
 & { \mathbf { x } _ { t }  \mathbf { x } _ { t - 1 } - \displaystyle \frac { \eta } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \odot \mathbf { g } _ { t } . } & \end{array}\tag{11.8.1}
$$

常数 $\epsilon >$ 0通常设置为 $1 0 ^ { - 6 }$ ，以确保我们不会因除以零或步长过大而受到影响。鉴于这种扩展，我们现在可以自由控制学习率 $\dot { \bar { \iota } } _ { \eta ; }$ ，而不考虑基于每个坐标应用的缩放。就泄漏平均值而言，我们可以采用与之前在动量法中适用的相同推理。

就泄漏平均值而言，我们可以采用与之前在动量法中适用的相同推理。扩展 $\mathbf { s } _ { t }$ 定义可获得

$$
\begin{array} { r l } & { \mathbf { s } _ { t } = ( 1 - \gamma ) \mathbf { g } _ { t } ^ { 2 } + \gamma \mathbf { s } _ { t - 1 } } \\
 & { \quad = ( 1 - \gamma ) \left( \mathbf { g } _ { t } ^ { 2 } + \gamma \mathbf { g } _ { t - 1 } ^ { 2 } + \gamma ^ { 2 } \mathbf { g } _ { t - 2 } + \ldots , \right) . }

\right) . } \end{array}\tag{11.8.2}
$$

同之前在11.6节小节一样，我们使用 $\textstyle 1 + \gamma + \gamma ^ { 2 } + \dotsc , = { \frac { 1 } { 1 - \gamma } } { \mathrm { { c } } }$ 因此，权重总和标准化为1且观测值的半衰期为 $\gamma ^ { - 1 }$ 。让我们图像化各种数值的 $\mathsf { I } \gamma$ 在过去40个时间步长的权重。

---

## 第 501 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.8. RMSProp算法

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.8.2 从零开始实现

[图像描述] part03_36dd53283960bcc76967b1cdb3b5f75a3aacb16cb03140473ac71ba8060a3fd4.jpg

A 2D plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels: x1 = -4, -2, 0; x2 = -3, -2, -1, 0. Blue smooth curves form nested, contour-like level sets, mostly sweeping horizontally and curving upward on the left. An orange line connects circular markers, showing a discrete trajectory from about (-5, -2) upward/rightward to near (0, 0), then continuing nearly horizontally along x2 ≈ 0. No title or legend is visible. The image likely illustrates an iterative optimization or dynamical path relative to contour lines, converging toward a point near the origin.

[图像描述] part03_78b4700ce1b94d8653451aade48aece128b7b17fd203b67c332e838e256b7b1d.jpg

Line plot with no title or legend. The x-axis is labeled **“time”** and shows ticks **0, 10, 20, 30, 40**. The y-axis has ticks **0.0, 0.1, 0.2, 0.3** but no axis label. Four colored curves all decrease toward zero at different rates: a red curve starts highest near **0.30** and decays fastest; a green curve starts near **0.20**; an orange curve starts near **0.10**; and a blue curve starts near **0.05** and decays most slowly. The curves intersect in the early-to-middle time range, changing their relative ordering. Visually, the chart compares four exponential-like decay processes with different initial values and decay rates; the lack of a legend means the series are not individually identified.

11.8.2 从零开始实现

和之前一样，我们使用二次函数 $f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 }$ 来观察RMSProp算法的轨迹。回想在11.7节一节中，当我们使用学习率为0.4的Adagrad算法时，变量在算法的后期阶段移动非常缓慢，因为学习率衰减太快。RMSProp算法中不会发生这种情况，因为η是单独控制的。

---

## 第 502 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 484

[图像描述] part03_b57ef86e0ea5fba3d28644a95dcb2028447f4741d20d9c794fe9966aa8bf331c.jpg

A line graph plotting training **loss** on the y-axis against **epoch** on the x-axis. The y-axis tick labels are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; the x-axis tick labels are 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve begins above 0.350 near epoch 0, drops steeply to about 0.250 by epoch ~0.7, then flattens with small fluctuations, ending near 0.248 at epoch 2.0. Gray grid lines are visible. There is no title or legend. The graph illustrates model loss decreasing rapidly early in training and then plateauing, suggesting convergence.

接下来，我们在深度网络中实现RMSProp算法。





我们将初始学习率设置为0.01，加权项γ设置为0.9。也就是说，s累加了过去的1/(1－γ)=10次平方梯度观测值的平均值。

---

## 第 503 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part03_2b1d6d3b2e52b86cfdb44d1fe1a0b98e837d45be5d0b6ea1451f48fbc272a688.jpg

A line graph plotting training **loss** (vertical y-axis) against **epoch** (horizontal x-axis). The y-axis labels run from **0.225** to **0.350** in increments of **0.025**; the x-axis is labeled **0** through **4**. A blue loss curve begins above 0.350 at epoch 0, drops sharply, and reaches about **0.250** by roughly epoch 0.5. After that, the curve remains nearly flat around **0.245–0.250**, with only small fluctuations through epoch 4. Gray gridlines mark both axes. No title or legend is visible. The graph illustrates a typical model-training loss curve: rapid initial improvement followed by convergence/plateau, useful for assessing learning progress and potential saturation.

11.8.3 简洁实现

我们可直接使用深度学习框架中提供的RMSProp算法来训练模型。







小结

·RMSProp算法与Adagrad算法非常相似，因为两者都使用梯度的平方来缩放系数。

·RMSProp算法与动量法都使用泄漏平均值。但是，RMSProp算法使用该技术来调整按系数顺序的预处理器。

•在实验中，学习率需要由实验者调度。

· 系数γ决定了在调整每坐标比例时历史记录的时长。

练习

1. 如果我们设置γ = 1，实验会发生什么？为什么？

2. 旋转优化问题以最小化 $f ( \mathbf { x } ) = 0 . 1 ( x _ { 1 } + x _ { 2 } ) ^ { 2 } + 2 ( x _ { 1 } - x _ { 2 } ) ^ { 2 }$ 。收敛会发生什么？

3.

试试在真正的机器学习问题上应用RMSProp算法会发生什么，例如在Fashion-MNIST上的训练。试验不同的取值来调整学习率。

4. 随着优化的进展，需要调整γ吗？RMSProp算法对此有多敏感?

---

## 第 504 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { x } _ { t } = \mathbf { x } _ { t - 1 } - \mathbf { g } _ { t } ^ { \prime } .\tag{11.9.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g } _ { t } ^ { \prime } = \frac { \sqrt { \Delta \mathbf { x } _ { t - 1 } + \epsilon } } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \odot \mathbf { g } _ { t } ,\tag{11.9.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\Delta \mathbf { x } _ { t } = \rho \Delta \mathbf { x } _ { t - 1 } + ( 1 - \rho ) { \mathbf { g } _ { t } ^ { \prime } } ^ { 2 } ,\tag{11.9.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf s _ { t } = \rho \mathbf s _ { t - 1 } + ( 1 - \rho ) \mathbf g _ { t } ^ { 2 } . } \end{array}\tag{11.9.1}
$$

11.9 Adadelta

Adadelta是AdaGrad的另一种变体（11.7节），主要区别在于前者减少了学习率适应坐标的数量。此外，广义上Adadelta被称为没有学习率，因为它使用变化量本身作为未来变化的校准。Adadelta算法是在(Zeiler,2012)中提出的。

11.9.1 Adadelta算法

简而言之，Adadelta使用两个状态变量， $\mathbf { s } _ { t }$ 用于存储梯度二阶导数的泄露平均值， $\Delta \mathbf { x } _ { t }$ 用于存储模型本身中参数变化二阶导数的泄露平均值。请注意，为了与其他出版物和实现的兼容性，我们使用作者的原始符号和命名（没有其它真正理由让大家使用不同的希腊变量来表示在动量法、AdaGrad、RMSProp和Adadelta中用于相同用途的参数)。

以下是Adadelta的技术细 $\dagger \dagger _ { \circ }$ 鉴于参数dujour是 ${ \bf \cdot } \rho ,$ 我们获得了与11.8节类似的以下泄漏更新：

$$
\begin{array} { r } { \mathbf s _ { t } = \rho \mathbf s _ { t - 1 } + ( 1 - \rho ) \mathbf g _ { t } ^ { 2 } . } \end{array}\tag{11.9.1}
$$

与11.8节的区别在于，我们使用重新缩放的梯度 $\mathbf { \dot { g } } _ { t } ^ { \prime }$ 执行更新，即

$$
\mathbf { x } _ { t } = \mathbf { x } _ { t - 1 } - \mathbf { g } _ { t } ^ { \prime } .\tag{11.9.2}
$$

那么，调整后的梯度 $\mathbf { \dot { g } } _ { t } ^ { \prime }$ 是什么？

\tag{11.9.2}
$$

那么，调整后的梯度 $\mathbf { \dot { g } } _ { t } ^ { \prime }$ 是什么？我们可以按如下方式计算它：

$$
\mathbf { g } _ { t } ^ { \prime } = \frac { \sqrt { \Delta \mathbf { x } _ { t - 1 } + \epsilon } } { \sqrt { \mathbf { s } _ { t } + \epsilon } } \odot \mathbf { g } _ { t } ,\tag{11.9.3}
$$

其中 $\Delta \mathbf { x } _ { t - 1 }$ 是重新缩放梯度的平方 $\mathbf { \dot { g } } _ { t } ^ { \prime }$ 的泄漏平均值。

我们将 $\Delta \mathbf { x } _ { 0 }$ 初始化为0，然后在每个步骤中使用 $\mathbf { g } _ { t } ^ { \prime }$ 更新它，即

$$
\Delta \mathbf { x } _ { t } = \rho \Delta \mathbf { x } _ { t - 1 } + ( 1 - \rho ) { \mathbf { g } _ { t } ^ { \prime } } ^ { 2 } ,\tag{11.9.4}
$$

和∈（例如 $1 1 0 ^ { - 5 }$ 这样的小值）是为了保持数字稳定性而加入的。

11.9.2 代码实现

Adadelta需要为每个变量维护两个状态变量，即 $\mathbf { s } _ { t }$ 和 $\Delta \mathbf { x } _ { t \circ }$ 这将产生以下实现。



(continues on next page)

---

## 第 505 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 为了简洁实现，我们只需使用高级API中的Adadelta算法。

[图像描述] part03_a96bbf003bf360fa004e384ca66b9c8312893185a21112da9eb42a66228da07c.jpg

Line plot showing “loss” on the vertical axis versus “epoch” on the horizontal axis. The y-axis tick labels are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; the x-axis tick labels are 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve begins near/above 0.350 around epoch 0.25, falls steeply to about 0.276 at epoch 0.5, reaches roughly 0.244 near epoch 1.0, then plateaus with small fluctuations near 0.243–0.245 through epoch 2.0. Gridlines are visible. No title or legend is shown. Technically, this depicts decreasing loss over training epochs, with rapid initial improvement followed by convergence/plateau.

(continued from previous page)

对于每次参数更新，选择ρ=0.9相当于10个半衰期。由此我们得到：







为了简洁实现，我们只需使用高级API中的Adadelta算法。

---

## 第 506 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 487 小结

[图像描述] part03_7c30cb9b21c9a14c6627307b1bd279e23ad43b8a2bc6cab4596faf05238561cd.jpg

Line graph with y-axis labeled “loss” and x-axis labeled “epoch.” Y-axis ticks are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; x-axis ticks are 0, 1, 2, 3, and 4. A single blue curve starts above 0.350 near epoch 0.7, drops steeply to about 0.307 at epoch 1 and about 0.272 near epoch 1.5, then flattens, reaching roughly 0.253 at epoch 2, 0.245 at epoch 3, and about 0.243 at epoch 4. Gray gridlines are visible. No title or legend is present. Educational meaning: a typical training/optimization loss curve showing decreasing loss over epochs and eventual plateau/convergence.

小结

·Adadelta没有学习率参数。相反，它使用参数本身的变化率来调整学习率。

• Adadelta需要两个状态变量来存储梯度的二阶导数和参数的变化。

• Adadelta使用泄漏的平均值来保持对适当统计数据的运行估计。

练习

1. 调整ρ的值，会发生什么？

2. 展示如何在不使用g的情况下实现算法。为什么这是个好主意？

3. Adadelta真的是学习率为0吗？能找到Adadelta无法解决的优化问题吗?

4.

4. 将Adadelta的收敛行为与AdaGrad和RMSProp进行比较。 Discussions140

11.10 Adam算法

本章我们已经学习了许多有效优化的技术。在本节讨论之前，我们先详细回顾一下这些技术：

·在11.4节中，我们学习了：随机梯度下降在解决优化问题时比梯度下降更有效。

·在11.5节中，我们学习了：在一个小批量中使用更大的观测值集，可以通过向量化提供额外效率。这是高效的多机、多GPU和整体并行处理的关键。

·在11.6节中我们添加了一种机制，用于汇总过去梯度的历史以加速收敛。

·在11.7节中，我们通过对每个坐标缩放来实现高效计算的预处理器。

·在11.8节中，我们通过学习率的调整来分离每个坐标的缩放。

140 https://discuss.d21.ai/t/5772

---

## 第 507 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { v } _ { t }  \beta _ { 1 } \mathbf { v } _ { t - 1 } + ( 1 - \beta _ { 1 } ) \mathbf { g } _ { t } , } \\
 { \mathbf { s } _ { t }  \beta _ { 2 } \mathbf { s } _ { t - 1 } + ( 1 - \beta _ { 2 } ) \mathbf { g } _ { t } ^ { 2 } . } \end{array}\tag{11.10.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf x _ { t } \gets \mathbf x _ { t - 1 } - \mathbf g _ { t } ^ { \prime } .\tag{11.10.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g } _ { t } ^ { \prime } = \frac { \eta \hat { \mathbf { v } } _ { t } } { \sqrt { \hat { \mathbf { s } } _ { t } } + \epsilon } .\tag{11.10.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\hat { \mathbf { v } } _ { t } = \frac { \mathbf { v } _ { t } } { 1 - \beta _ { 1 } ^ { t } } \mathrm { a n d } \hat { \mathbf { s } } _ { t } = \frac { \mathbf { s } _ { t } } { 1 - \beta _ { 2 } ^ { t } } .\tag{11.10.2}
$$

Adam算法(Kingma and Ba,2014)将所有这些技术汇总到一个高效的学习算法中。不出预料，作为深度学习中使用的更强大和有效的优化算法之一，它非常受欢迎。但是它并非没有问题，尤其是(Reddi et al.,2019)表明，有时Adam算法可能由于方差控制不良而发散。在完善工作中，(Zaheer et al.,2018)给Adam算法提供了一个称为Yogi的热补丁来解决这些问题。下面我们了解一下Adam算法。

11.10.

,2018)给Adam算法提供了一个称为Yogi的热补丁来解决这些问题。下面我们了解一下Adam算法。

11.10.1 算法

Adam算法的关键组成部分之一是：它使用指数加权移动平均值来估算梯度的动量和二次矩，即它使用状态变量

$$
\begin{array} { r } { \mathbf { v } _ { t }  \beta _ { 1 } \mathbf { v } _ { t - 1 } + ( 1 - \beta _ { 1 } ) \mathbf { g } _ { t } , } \\
 { \mathbf { s } _ { t }  \beta _ { 2 } \mathbf { s } _ { t - 1 } + ( 1 - \beta _ { 2 } ) \mathbf { g } _ { t } ^ { 2 } . }

} \end{array}\tag{11.10.1}
$$

这 $\mathbb { E } \beta _ { 1 }$ 和 $\beta _ { 2 }$ 是非负加权参数。常将它们设置为 $\beta _ { 1 } = 0$ 9和 $\beta _ { 2 } = 0 . 9 9 9 .$ 。也就是说，方差估计的移动远远慢于动量估计的移动。注意，如果我们初始化 ${ \bf \dot { v } } _ { 0 } = { \bf s } _ { 0 } = 0$ 、就会获得一个相当大的初始偏差。我们可以通过使用 $\begin{array} { r } { \sum _ { i = 0 } ^ { t } \beta ^ { i } = \frac { 1 - \beta ^ { t } } { 1 - \beta } } \end{array}$ 来解决这个问题。

相应地，标准化状态变量由下式获得

$$
\hat { \mathbf { v } } _ { t } = \frac { \mathbf { v } _ { t } } { 1 - \beta _ { 1 } ^ { t } } \mathrm { a n d } \hat { \mathbf { s } } _ { t } = \frac { \mathbf { s } _ { t } } { 1 - \beta _ { 2 } ^ { t } } .\tag{11.10.2}
$$

有了正确的估计，我们现在可以写出更新方程。首先，我们以非常类似于RMSProp算法的方式重新缩放梯度以获得

$$
\mathbf { g } _ { t } ^ { \prime } = \frac { \eta \hat { \mathbf { v } } _ { t } } { \sqrt { \hat { \mathbf { s } } _ { t } } + \epsilon } .\tag{11.10.3}
$$

与RMSProp不同，我们的更新使用动量 $\hat { \mathbf { v } } _ { t }$ 而不是梯度本身。

10.3}
$$

与RMSProp不同，我们的更新使用动量 $\hat { \mathbf { v } } _ { t }$ 而不是梯度本身。此外，由于使用 $\frac { 1 } { \sqrt { \hat { \mathbf { s } } _ { t } } + \epsilon }$ 而不是 $\frac { 1 } { \sqrt { \hat { \mathbf { s } } _ { t } + \epsilon } }$ 进行缩放，两者会略有差异。前者在实践中效果略好一些，因此与RMSProp算法有所区分。通常，我们选择 $\epsilon = 1 0 ^ { - 6 }$ ，这是为了在数值稳定性和逼真度之间取得良好的平衡。

最后，我们简单更新：

$$
\mathbf x _ { t } \gets \mathbf x _ { t - 1 } - \mathbf g _ { t } ^ { \prime } .\tag{11.10.

\tag{11.10.4}
$$

回顾Adam算法，它的设计灵感很清楚：首先，动量和规模在状态变量中清晰可见，它们相当独特的定义使我们移除偏项(这可以通过稍微不同的初始化和更新条件来修正)。其次，RMSProp算法中两项的组合都非常简单。最后，明确的学习率nη使我们能够控制步长来解决收敛问题。

11.10.2 实现

从头开始实现Adam算法并不难。为方便起见，我们将时间步t存储在hyperparams字典中。除此之外，一切都很简单。

%matplotlib inline import torch

(continues on next page)

---

## 第 508 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 此外，我们可以用深度学习框架自带算法应用Adam算法，这里我们只需要传递配置参数。

[图像描述] part03_1d1c1c47895ac68aa91a8912f7d2083f10c182ac52cf63ecc0ebdc60e71784a9.jpg

A line graph plotting **“loss”** (vertical axis) against **“epoch”** (horizontal axis). The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; x-axis ticks are **0.0, 0.5, 1.0, 1.5, 2.0**. A single blue curve begins above 0.350 near epoch 0.2, falls steeply to about 0.255 by epoch 0.5, then gradually flattens near 0.245 after epoch 1.0, with a small rise near epoch 1.3. The graph has gray gridlines and no title or legend. Technically, it represents a training loss curve: rapid initial improvement followed by convergence/plateau, indicating diminishing returns during model training.

(continued from previous page)



现在，我们用以上Adam算法来训练模型，这里我们使用η=0.01的学习率。







此外，我们可以用深度学习框架自带算法应用Adam算法，这里我们只需要传递配置参数。

---

## 第 509 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.254, 0.015 sec/epoch 11.10.3 Yogi

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \pmb { \mathscr { s } } _ { t } \gets \pmb { \mathscr { s } } _ { t - 1 } + ( 1 - \beta _ { 2 } ) \pmb { \mathscr { s } } _ { t } ^ { 2 } \odot \mathrm { s g n } ( \pmb { \mathscr { s } } _ { t } ^ { 2 } - \pmb { \mathscr { s } } _ { t - 1 } ) . } \end{array}\tag{11.10.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \pmb { \mathscr { s } } _ { t } \gets \pmb { \mathscr { s } } _ { t - 1 } + \left( 1 - \beta _ { 2 } \right) \left( \mathbf { g } _ { t } ^ { 2 } - \pmb { \mathscr { s } } _ { t - 1 } \right) . } \end{array}\tag{11.10.5}
$$

[图像描述] part03_4f87111f8b22a099cc548243256c009a922f3ea5bc80f87cad952392e39ef03e.jpg

A line chart titled by axis labels only: y-axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and x-axis “epoch” (ticks 0, 1, 2, 3, 4), with a light grid. A single blue training-loss curve starts above 0.350 near epoch 0, drops steeply to about 0.260 by roughly epoch 0.5, reaches about 0.245 near epoch 0.9, shows a small spike to about 0.253 at epoch 1.0, then remains mostly flat around 0.245–0.250 through epoch 4, with minor fluctuations near epochs 3.8 and 4.0. The chart illustrates model training convergence: loss decreases rapidly early and then plateaus, indicating diminishing improvement in later epochs.

loss: 0.254, 0.015 sec/epoch



11.10.3 Yogi

Adam算法也存在一些问题：即使在凸环境下，当 $\mathbf { s } _ { t }$ 的二次矩估计值爆炸时，它可能无法收敛。(Zaheeret $a l .$ 2018)为 $\mathbf { s } _ { t }$ 提出了的改进更新和参数初始化。论文中建议我们重写Adam算法更新如下：

$$
\begin{array} { r } { \pmb { \mathscr { s } } _ { t } \gets \pmb { \mathscr { s } } _ { t - 1 } + \left( 1 - \beta _ { 2 } \right) \left( \mathbf { g } _ { t } ^ { 2 } - \pmb { \mathscr { s } } _ { t - 1 } \right) . } \end{array}\tag{11.10.

\end{array}\tag{11.10.5}
$$

每当 $\mathbf { g } _ { t } ^ { 2 }$ 具有值很大的变量或更新很稀疏时， $\mathbf { s } _ { t }$ 可能会太快地“忘记”过去的值。一个有效的解决方法是将 ${ \bf \dot { g } } _ { t } ^ { 2 } -$ $\mathbf { s } _ { t - 1 }$ 替换为 $\begin{array} { r }  \pmb { \mathrm { \vert \mathbf { g } _ { t } ^ { 2 } \odot \mathbf { s } \mathrm { g n } ( \mathbf { g } _ { t } ^ { 2 } - \mathbf { s } _ { t - 1 } ) } } \end{array}$ 。这就是Yogi更新，现在更新的规模不再取决于偏差的量。

这就是Yogi更新，现在更新的规模不再取决于偏差的量。

$$
\begin{array} { r } { \pmb { \mathscr { s } } _ { t } \gets \pmb { \mathscr { s } } _ { t - 1 } + ( 1 - \beta _ { 2 } ) \pmb { \mathscr { s } } _ { t } ^ { 2 } \odot \mathrm { s g n } ( \pmb { \mathscr { s } } _ { t } ^ { 2 } - \pmb { \mathscr { s } } _ { t - 1 } ) . } \end{array}\tag{11.10.6}
$$

论文中，作者还进一步建议用更大的初始批量来初始化动量，而不仅仅是初始的逐点估计。



(continues on next page)

---

## 第 510 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.245, 0.015 sec/epoch 小结

[图像描述] part03_abe27bbe2b3fa9337447feb6670c097cd9da13c70c08a1d43ae02c5adbdda51f.jpg

Line plot titled by axis labels only: vertical axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and horizontal axis “epoch” (ticks 0.0, 0.5, 1.0, 1.5, 2.0). A single blue curve starts above 0.350 near epoch 0.1, drops steeply to about 0.250 by epoch 0.5, then flattens and oscillates near 0.245–0.250 through epoch 2.0. Gridlines are visible. The plot represents a training/optimization loss curve, showing rapid initial decrease followed by plateau/convergence.

loss: 0.245, 0.015 sec/epoch



小结

· Adam算法将许多优化算法的功能结合到了相当强大的更新规则中。

• Adam算法在RMSProp算法基础上创建的，还在小批量的随机梯度上使用EWMA。

·在估计动量和二次矩时，Adam算法使用偏差校正来调整缓慢的启动速度。

·对于具有显著差异的梯度，我们可能会遇到收敛性问题。我们可以通过使用更大的小批量或者切换到改进的估计值st来修正它们。Yogi提供了这样的替代方案。

练习

1. 调节学习率，观察并分析实验结果。

2. 试着重写动量和二次矩更新，从而使其不需要偏差校正。

3. 收敛时为什么需要降低学习率η?

4.

收敛时为什么需要降低学习率η?

4. 尝试构造一个使用Adam算法会发散而Yogi会收敛的例子。

Discussions¹41

141 https://discuss.d21.ai/t/4331

---

## 第 511 页

11.11 学习率调度器

到目前为止，我们主要关注如何更新权重向量的优化算法，而不是它们的更新速率。然而，调整学习率通常与实际算法同样重要，有如下几方面需要考虑：

·首先，学习率的大小很重要。如果它太大，优化就会发散；如果它太小，训练就会需要过长时间，或者我们最终只能得到次优的结果。我们之前看到问题的条件数很重要（有关详细信息，请参见11.6节）。直观地说，这是最不敏感与最敏感方向的变化量的比率。

· 其次，衰减速率同样很重要。如果学习率持续过高，我们可能最终会在最小值附近弹跳，从而无法达到最优解。11.5节比较详细地讨论了这一点，在11.4节中我们则分析了性能保证。

11.5节比较详细地讨论了这一点，在11.4节中我们则分析了性能保证。简而言之，我们希望速率衰减，但要比O(t⁻)慢，这样能成为解决凸问题的不错选择。

• 另一个同样重要的方面是初始化。这既涉及参数最初的设置方式（详情请参阅4.8节），又关系到它们最初的演变方式。这被戏称为预热(warmup)，即我们最初开始向着解决方案迈进的速度有多快。一开始的大步可能没有好处，特别是因为最初的参数集是随机的。最初的更新方向可能也是毫无意义的。

· 最后,还有许多优化变体可以执行周期性学习率调整。这超出了本章的范围,我们建议读者阅读(Izmailovetal.,2018)来了解个中细节。

这超出了本章的范围,我们建议读者阅读(Izmailovetal.,2018)来了解个中细节。例如，如何通过对整个路径参数求平均值来获得更好的解。

鉴于管理学习率需要很多细节，因此大多数深度学习框架都有自动应对这个问题的工具。在本章中，我们将梳理不同的调度策略对准确性的影响，并展示如何通过学习率调度器（learningrate scheduler）来有效管理。

11.11.1 一个简单的问题

我们从一个简单的问题开始，这个问题可以轻松计算，但足以说明要义。为此，我们选择了一个稍微现代化的LeNet版本（激活函数使用relu而不是sigmoid，汇聚层使用最大汇聚层而不是平均汇聚层），并应用于Fashion-MNIST数据集。此外，我们混合网络以提高性能。

此外，我们混合网络以提高性能。由于大多数代码都是标准的，我们只介绍基础知识，而不做进一步的详细讨论。如果需要，请参阅6节进行复习。



(continues on next page)

---

## 第 512 页

(continued from previous page)



(continues on next page)

---

## 第 513 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.11.2 学习率调度器

[图像描述] part03_cae7725484c3c70332ab4a081fac3e429ccd1269a09b2f284c4fbc455dc50a4b.jpg

Line graph showing machine-learning training curves over 30 epochs. The x-axis is labeled “epoch” with ticks at 0, 5, 10, 15, 20, 25, and 30; the y-axis has ticks at 0.5, 1.0, 1.5, and 2.0. The legend lists: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.”

Train loss starts near 2.2, drops sharply in the first few epochs, then declines gradually toward about 0.2 by epoch 30. Train accuracy rises rapidly from low values to roughly 0.95 and remains nearly flat. Test accuracy starts around 0.7, rises to roughly 0.85–0.9, and then plateaus slightly below train accuracy.

The figure demonstrates fast initial learning, decreasing training loss, and a small but persistent gap between training and test accuracy, which may indicate limited generalization or mild overfitting.

(continued from previous page)

让我们来看看如果使用默认设置，调用此算法会发生什么。例如设学习率为0.3并训练30次迭代。留意在超过了某点、测试准确度方面的进展停滞时，训练准确度将如何继续提高。两条曲线之间的间隙表示过拟合。





11.11.2 学习率调度器

我们可以在每个迭代轮数（甚至在每个小批量）之后向下调整学习率。例如，以动态的方式来响应优化的进展情况。

---

## 第 514 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 现在让我们来看看这对在Fashion-MNIST数据集上的训练有何影响。我们只是提供调度器作为训练算法的额外参数。

[图像描述] part03_479cac8a5decce381980af1460831d37eec15ce4438a82e8cace7928218b4d8e.jpg

A line graph with a single blue, monotonically decreasing curve. The vertical y-axis has tick labels **0.02, 0.04, 0.06, 0.08, 0.10**; the horizontal x-axis has tick labels **0, 10, 20, 30**. No title, axis labels, legend, or equation are visible. A gray grid overlays the plot. The curve starts near **y = 0.10 at x = 0**, drops steeply at first, then flattens gradually, ending near **y ≈ 0.02 at x ≈ 29**. This visually represents a nonlinear decay or inverse-type relationship, showing rapid initial decrease followed by slower decline.

更通常而言，我们应该定义一个调度器。当调用更新次数时，它将返回学习率的适当值。让我们定义一个简单的方法，将学习率设置为η = ηo(t + 1)−1。



让我们在一系列值上绘制它的行为。





现在让我们来看看这对在Fashion-MNIST数据集上的训练有何影响。我们只是提供调度器作为训练算法的额外参数。

---

## 第 515 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 这比以前好一些：曲线比以前更加平滑，并且过拟合更小了。遗憾的是，关于为什么在理论上某些策略会导致较轻的过拟合，有一些观点认为，较小的步长将导致参数更接近零，因此更简单。但是，这并不能完全解释这种现象，因为我们并没有真正地提前停止，而只是轻柔地降低了学习率。

[图像描述] part03_458b0d8c9c6cb8cec5b56a54dcf6b8750c1163529a9be4ae02b9e07fec504fe1.jpg

Line chart of model training over 30 epochs, with a grid and no title or y-axis label. Visible axis text: x-axis “epoch” marked 0, 5, 10, 15, 20, 25, 30; y-axis ticks 0.5, 1.0, 1.5, 2.0. Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), “test acc” (dash-dot green).

The blue training-loss curve starts above 2.0 at epoch 0, drops sharply to about 0.5 by epoch 3, then declines gradually to roughly 0.3 by epoch 30. The magenta training-accuracy curve starts near 0.2, rises steeply, and plateaus around 0.85–0.9. The green test-accuracy curve appears after the first epoch, rises to about 0.85, and remains close to training accuracy with minor fluctuations.

Educational meaning: the curves show decreasing loss and increasing accuracy, indicating model learning and convergence; the small train/test accuracy gap suggests limited overfitting.

这比以前好一些：曲线比以前更加平滑，并且过拟合更小了。遗憾的是，关于为什么在理论上某些策略会导致较轻的过拟合，有一些观点认为，较小的步长将导致参数更接近零，因此更简单。但是，这并不能完全解释这种现象，因为我们并没有真正地提前停止，而只是轻柔地降低了学习率。

11.11.3 策略

虽然我们不可能涵盖所有类型的学习率调度器，但我们会尝试在下面简要概述常用的策略：多项式衰减和分段常数表。此外，余弦学习率调度在实践中的一些问题上运行效果很好。在某些问题上，最好在使用较高的学习率之前预热优化器。

在某些问题上，最好在使用较高的学习率之前预热优化器。

单因子调度器

多项式衰减的一种替代方案是乘法衰减，即 $\eta _ { t + 1 } \gets \eta _ { t }$ ·α其中 $\alpha \in ( 0 , 1 )$ 。为了防止学习率衰减到一个合理的下界之下，更新方程经常修改为 $\eta _ { t + 1 } \gets \operatorname* { m a x } ( \eta _ { \operatorname* { m i n } } , \eta _ { t } \cdot \alpha )$

---

## 第 516 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 497 接下来，我们将使用内置的调度器，但在这里仅解释它们的功能。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 这种分段恒定学习率调度背后的直觉是，让优化持续进行，直到权重向量的分布达到一个驻点。此时，我们

[图像描述] part03_893a9d92b073ab2a31c9bafbdf82379a09f708a9dfb77f9426afb70e2ffbbd1e.jpg

A line graph shows a single blue curve decaying smoothly from upper-left to lower-right. The horizontal axis has tick labels **0, 10, 20, 30, 40, 50**; the vertical axis has labels **0.0, 0.5, 1.0, 1.5**, with the curve starting near 1.8 at x = 0. A light gray grid is visible behind the plot. There is no title, legend, or axis-label text. The curve resembles exponential decay: steep decline early, then flattening toward zero as x increases. Its educational/technical meaning is a decreasing quantity over time or another independent variable, useful for illustrating exponential or asymptotic decay, though the exact function is not labeled.

[图像描述] part03_b565c3b1dc88ff95a8057f4798674a3d92eea9b52aeb0be885165484094024f2.jpg

A line plot with no title, legend, or axis labels. The x-axis has labeled ticks at 0, 10, 20, and 30. The y-axis has labeled ticks from 0.25 to 0.50 in increments of 0.05, with horizontal and vertical gridlines.

A single blue line remains flat at y = 0.50 from x = 0 to about x = 14, then drops steeply to y = 0.25 by about x = 15. It stays flat at y = 0.25 through x = 30. The graph represents a step-like or threshold function, showing an abrupt transition from 0.50 to 0.25 rather than a gradual change. Visible text/OCR: x-axis “0”, “10”, “20”, “30”; y-axis “0.25”, “0.30”, “0.35”, “0.40”, “0.45”, “0.50”.

接下来，我们将使用内置的调度器，但在这里仅解释它们的功能。

多因子调度器

训练深度网络的常见策略之一是保持学习率为一组分段的常量，并且不时地按给定的参数对学习率做乘法衰减。具体地说，给定一组降低学习率的时间点，例如s = {5,10,20}，每当t ∈ s时，降低 $\dot { \eta } _ { t + 1 }  \eta _ { t } \cdot \alpha _ { \circ }$ 假设每步中的值减半，我们可以按如下方式实现这一点。





这种分段恒定学习率调度背后的直觉是，让优化持续进行，直到权重向量的分布达到一个驻点。此时，我们

---

## 第 517 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 余弦调度器

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\eta _ { t } = \eta _ { T } + \frac { \eta _ { 0 } - \eta _ { T } } { 2 } \left( 1 + \cos ( \pi t / T ) \right)\tag{11.11.1}
$$

[图像描述] part03_b0e18a76e4389041f92a32e8f64d78a6b6f53dbb4558a847cae81102611b9f9e.jpg

A line chart of training curves over 30 epochs. The x-axis is labeled “epoch” with ticks 0, 5, 10, 15, 20, 25, 30. The unlabeled y-axis has ticks 0.5, 1.0, 1.5, and 2.0. A legend identifies three series: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (dash-dot green). The train-loss curve starts near 2.2, falls steeply in the first few epochs, then declines slowly toward about 0.2 by epoch 30. Both accuracy curves rise quickly early and then plateau near 0.9; train and test accuracy remain close. The plot has a light grid. Technically, it shows a model converging: loss decreases while training and test accuracy increase and stabilize, with little train–test gap.

才将学习率降低，以获得更高质量的代理来达到一个良好的局部最小值。下面的例子展示了如何使用这种方法产生更好的解决方案。





余弦调度器

余弦调度器是(Loshchilov andHutter, 2016)提出的一种启发式算法。它所依据的观点是：我们可能不想在一开始就太大地降低学习率，而且可能希望最终能用非常小的学习率来“改进”解决方案。这产生了一个类似于余弦的调度，函数形式如下所示，学习率的值在t $\in [ 0 , T ]$ 之间。

$$
\eta _ { t } = \eta _ { T } + \frac { \eta _ { 0 } - \eta _ { T } } { 2 } \left( 1 + \cos ( \pi t / T ) \right)\tag{11.11.

11.1}
$$

这 $\sharp \eta _ { 0 }$ 是初始学习率， $\eta _ { T }$ 是当T时的目标学习率。此外，对于t $> T ,$ 我们只需将值固定到 $| \eta _ { T }$ 而不再增加它。  
在下面的示例中，我们设置了最大更新步数T=20。



(continues on next page)

---

## 第 518 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 在计算机视觉的背景下，这个调度方式可能产生改进的结果。但请注意，如下所示，这种改进并不一定成立。

[图像描述] part03_d037233f4b244807e8cebe62e9162e2de480558da126cd50bd1b3fc0926025da.jpg

A line plot with a single blue curve on a white background and gray grid. Visible tick labels: x-axis “0”, “10”, “20”, “30”; y-axis “0.0”, “0.1”, “0.2”, “0.3”. No title or axis labels are visible.

The curve begins at approximately (0, 0.3), decreases smoothly in an S-shape, passes through about (10, 0.15), and flattens near y ≈ 0.01 after x ≈ 20. This represents a monotonic decreasing sigmoid-like function, useful for illustrating decay, survival, or transition behavior; no specific domain is labeled.

(continued from previous page)





在计算机视觉的背景下，这个调度方式可能产生改进的结果。但请注意，如下所示，这种改进并不一定成立。

---

## 第 519 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 预热

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 注意，观察前5个迭代轮数的性能，网络最初收敛得更好。

[图像描述] part03_284816d2a93009037e999b3d61aa576aac82d1adce5a0a1d3cbf658a64a1bbc7.jpg

A line graph showing training curves over 30 epochs. The x-axis is labeled “epoch” (0–30); the y-axis has no title and is ticked 0.5, 1.0, 1.5, 2.0. A legend lists: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.” The blue train-loss curve starts near 2.3, drops sharply to about 0.5 by epoch 2, then declines gradually to roughly 0.25 by epoch 30. Both accuracy curves rise quickly and plateau near 0.9: train accuracy from about 0.15 at epoch 0, and test accuracy close to but slightly below train accuracy. The graph illustrates model convergence and a small train/test accuracy gap, suggesting reasonable generalization.

[图像描述] part03_3c8dad7dda8ab0a176aa58927b749f6e872602f4bb242f1e5bb2881569de5d02.jpg

A line graph on a white background with a light gray grid. Visible text consists only of axis tick labels: x-axis “0, 10, 20, 30”; y-axis “0.0, 0.1, 0.2, 0.3”. There is no title, legend, or axis label. A single blue curve starts at approximately (0, 0), rises steeply to a peak near x ≈ 5 at y = 0.3, then decreases more gradually. It passes near y ≈ 0.22 at x = 10 and y ≈ 0.1 at x = 15, approaches a low near-zero baseline by x ≈ 20, and remains nearly flat from x ≈ 20 to 30 at about y ≈ 0.01. The graph illustrates a single-peaked, asymmetric pulse/curve with a fast rise and slower decay to an asymptote.

预热

在某些情况下，初始化参数不足以得到良好的解。这对某些高级网络设计来说尤其棘手，可能导致不稳定的优化结果。对此，一方面，我们可以选择一个足够小的学习率，从而防止一开始发散，然而这样进展太缓慢。另一方面，较高的学习率最初就会导致发散。

解决这种困境的一个相当简单的解决方法是使用预热期，在此期间学习率将增加至初始最大值，然后冷却直到优化过程结束。为了简单起见，通常使用线性递增。这引出了如下表所示的时间表。





注意，观察前5个迭代轮数的性能，网络最初收敛得更好。

---

## 第 520 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 501 预热可以应用于任何调度器，而不仅仅是余弦。有关学习率调度的更多实验和更详细讨论，请参阅(Gotmareetal.,2018)。其中，这篇论文的点睛之笔的发现：预热阶段限制了非常深的网络中参数的发散程度。这在直觉上是有道理的：在网络中那些一开始花费最多时间取得进展的部分，随机初始化会产生巨大的发散。

[图像描述] part03_e43928e8628af01710f541c0a4830cf3ffc76467b8a9f9cb70933dab1995c77e.jpg

Line graph showing machine-learning training curves over 30 epochs. Visible labels: x-axis “epoch” with ticks 0, 5, 10, 15, 20, 25, 30; y-axis ticks 0.5, 1.0, 1.5, 2.0, with no axis title. Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (dash-dot green).

The train loss starts near 2.3, drops sharply within the first epoch to below 0.8, then declines gradually to about 0.3 by epoch 30. Train accuracy starts near 0.2, jumps to roughly 0.75 by epoch 1, then rises slowly toward about 0.9. Test accuracy starts around 0.65 and plateaus near 0.85–0.9, closely tracking train accuracy with only a small late gap. A grid is present.

Educational meaning: the plot demonstrates model convergence, rapid early learning, and a small train–test accuracy gap, suggesting good generalization on this metric.

预热可以应用于任何调度器，而不仅仅是余弦。有关学习率调度的更多实验和更详细讨论，请参阅(Gotmareetal.,2018)。其中，这篇论文的点睛之笔的发现：预热阶段限制了非常深的网络中参数的发散程度。这在直觉上是有道理的：在网络中那些一开始花费最多时间取得进展的部分，随机初始化会产生巨大的发散。

小结

· 在训练期间逐步降低学习率可以提高准确性，并且减少模型的过拟合。

·在实验中，每当进展趋于稳定时就降低学习率，这是很有效的。从本质上说，这可以确保我们有效地收敛到一个适当的解，也只有这样才能通过降低学习率来减小参数的固有方差。

· 余弦调度器在某些计算机视觉问题中很受欢迎。

· 优化之前的预热期可以防止发散。

·优化在深度学习中有多种用途。对于同样的训练误差而言，选择不同的优化算法和学习率调度，除了最大限度地减少训练时间，可以导致测试集上不同的泛化和过拟合量。

练习

1. 试验给定固定学习率的优化行为。这种情况下可以获得的最佳模型是什么？

2. 如果改变学习率下降的指数，收敛性会如何改变？在实验中方便起见，使用PolyScheduler。

3. 将余弦调度器应用于大型计算机视觉问题，例如训练ImageNet数据集。与其他调度器相比，它如何影响性能?

4. 预热应该持续多长时间？

5.

4. 预热应该持续多长时间？

5. 可以试着把优化和采样联系起来吗？首先，在随机梯度朗之万动力学上使用(Welling and Teh,2011)的结果。

Discussions¹42

142 https://discuss.d21.ai/t/4334

---

## 第 521 页

计算性能

在深度学习中，数据集和模型通常都很大，导致计算量也会很大。因此，计算的性能非常重要。本章将集中讨论影响计算性能的主要因素：命令式编程、符号编程、异步计算、自动并行和多GPU计算。通过学习本章，对于前几章中实现的那些模型，可以进一步提高它们的计算性能。例如，我们可以在不影响准确性的前提下，大大减少训练时间。

12.1 编译器和解释器

目前为止，本书主要关注的是命令式编程(imperativeprogramming）。命令式编程使用诸如print、 “+”和if之类的语句来更改程序的状态。考虑下面这段简单的命令式程序：

---

## 第 522 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.1.1: 命令式编程中的数据流
Context: Python是一种解释型语言（interpreted language)。因此，当对上面的fancy\_func函数求值时，它按顺序执行函数体的操作。也就是说，它将通过对e =add(a，b)求值，并将结果存储为变量e，从而更改程序的状态。接下来的两个语句f = add(c，d)和g = add(e，f)也将执行类似地操作，即执行加法计算并将结果存储为变量。图12.1.

图12.1.1说明了数据流。 尽管命令式编程很方便，但可能效率不高。一方面原因，Python会单独执行这三个函数的调用，而没有考虑add函数在fancy\_func中被重复调用。如果在一个GPU（甚至多个GPU）上执行这些命令，那么Python解释器产生的开销可能会非常大。此外，它需要保存e和f的变量值，直到fancy\_func中的所有语句都执行完毕。这是因为程序不知道在执行语句e = add(a，b)和f = add(c，d)之后，其他部分是否会使用变量e和f。

Python是一种解释型语言（interpreted language)。因此，当对上面的fancy\_func函数求值时，它按顺序执行函数体的操作。也就是说，它将通过对e =add(a，b)求值，并将结果存储为变量e，从而更改程序的状态。接下来的两个语句f = add(c，d)和g = add(e，f)也将执行类似地操作，即执行加法计算并将结果存储为变量。图12.1.1说明了数据流。

图12.1.1: 命令式编程中的数据流

尽管命令式编程很方便，但可能效率不高。一方面原因，Python会单独执行这三个函数的调用，而没有考虑add函数在fancy\_func中被重复调用。如果在一个GPU（甚至多个GPU）上执行这些命令，那么Python解释器产生的开销可能会非常大。此外，它需要保存e和f的变量值，直到fancy\_func中的所有语句都执行完毕。

此外，它需要保存e和f的变量值，直到fancy\_func中的所有语句都执行完毕。这是因为程序不知道在执行语句e = add(a，b)和f = add(c，d)之后，其他部分是否会使用变量e和f。

12.1.1 符号式编程

考虑另一种选择符号式编程（symbolicprogramming)，即代码通常只在完全定义了过程之后才执行计算。这个策略被多个深度学习框架使用，包括Theano和TensorFlow（后者已经获得了命令式编程的扩展)。一般包括以下步骤：

1. 定义计算流程;

2. 将流程编译成可执行的程序；

3.

定义计算流程;

2. 将流程编译成可执行的程序；

3. 给定输入，调用编译好的程序执行。

这将允许进行大量的优化。首先，在大多数情况下，我们可以跳过Python解释器。从而消除因为多个更快的GPU与单个CPU上的单个Python线程搭配使用时产生的性能瓶颈。其次，编译器可以将上述代码优化和重写为 $\mathsf { p r i n t } ( ( 1 ~ + ~ 2 ) ~ + ~ ( 3 ~ + ~ 4 ) )$ 甚至print(10)。因为编译器在将其转换为机器指令之前可以看到完整的代码，所以这种优化是可以实现的。例如，只要某个变量不再需要，编译器就可以释放内存（或者从不分配内存)，或者将代码转换为一个完全等价的片段。下面，我们将通过模拟命令式编程来进一步了解符号式编程的概念。

(continues on next page)

---

## 第 523 页

(continued from previous page)





命令式（解释型）编程和符号式编程的区别如下：

•命令式编程更容易使用。在Python中，命令式编程的大部分代码都是简单易懂的。命令式编程也更容易调试，这是因为无论是获取和打印所有的中间变量值，或者使用Python的内置调试工具都更加简单;

·符号式编程运行效率更高，更易于移植。符号式编程更容易在编译期间优化代码，同时还能够将程序移植到与Python无关的格式中，从而允许程序在非Python环境中运行，避免了任何潜在的与Python解释器相关的性能问题。

---

## 第 524 页

12.1.2 混合式编程

历史上，大部分深度学习框架都在命令式编程与符号式编程之间进行选择。例如，Theano、TensorFlow（灵感来自前者)、Keras和CNTK采用了符号式编程。相反地，Chainer和PyTorch采取了命令式编程。在后来的版本更新中，TensorFlow2.0和Keras增加了命令式编程。

如上所述，PyTorch是基于命令式编程并且使用动态计算图。为了能够利用符号式编程的可移植性和效率，开发人员思考能否将这两种编程模型的优点结合起来，于是就产生了torchscript。torchscript允许用户使用纯命令式编程进行开发和调试，同时能够将大多数程序转换为符号式程序，以便在需要产品级计算性能和部署时使用。

12.1.

12.1.3 Sequential的混合式编程

要了解混合式编程的工作原理，最简单的方法是考虑具有多层的深层网络。按照惯例，Python解释器需要执行所有层的代码来生成一条指令，然后将该指令转发到CPU或GPU。对于单个的（快速的）计算设备，这不会导致任何重大问题。另一方面，如果我们使用先进的8-GPU服务器，比如AWSP3dn.24xlarge实例，Python将很难让所有的GPU都保持忙碌。在这里，瓶颈是单线程的Python解释器。让我们看看如何通过将Sequential替换为HybridSequential来解决代码中这个瓶颈。首先，我们定义一个简单的多层感知机。





通过使用torch.jit.script函数来转换模型，我们就有能力编译和优化多层感知机中的计算，而模型的计算结果保持不变。

---

## 第 525 页

我们编写与之前相同的代码，再使用torch.jit.script简单地转换模型，当完成这些任务后，网络就将得到优化(我们将在下面对性能进行基准测试)。

通过混合式编程加速

为了证明通过编译获得了性能改进，我们比较了混合编程前后执行net(x)所需的时间。让我们先定义一个度量时间的类，它在本章中在衡量（和改进）模型性能时将非常有用。



现在我们可以调用网络两次，一次使用torchscript，一次不使用torchscript。





如以上结果所示，在nn.Sequential的实例被函数torch.jit.script脚本化后，通过使用符号式编程提高了计算性能。

---

## 第 526 页

序列化

编译模型的好处之一是我们可以将模型及其参数序列化（保存）到磁盘。这允许这些训练好的模型部署到其他设备上，并且还能方便地使用其他前端编程语言。同时，通常编译模型的代码执行速度也比命令式编程更快。让我们看看save的实际功能。





小结

·命令式编程使得新模型的设计变得容易，因为可以依据控制流编写代码，并拥有相对成熟的Python软件生态。

·符号式编程要求我们先定义并且编译程序，然后再执行程序，其好处是提高了计算性能。

练习

1. 回顾前几章中感兴趣的模型，能提高它们的计算性能吗？

Discussions¹43

12.2 异步计算

今天的计算机是高度并行的系统，由多个CPU核、多个GPU、多个处理单元组成。

Discussions¹43

12.2 异步计算

今天的计算机是高度并行的系统，由多个CPU核、多个GPU、多个处理单元组成。通常每个CPU核有多个线程，每个设备通常有多个GPU，每个GPU有多个处理单元。总之，我们可以同时处理许多不同的事情，并且通常是在不同的设备上。不幸的是,Python并不善于编写并行和异步代码，至少在没有额外帮助的情况下不是好选择。归根结底，Python是单线程的，将来也是不太可能改变的。因此在诸多的深度学习框架中，MXNet和TensorFlow之类则采用了一种异步编程（asynchronous programming）模型来提高性能，而PyTorch则使用了Python自己的调度器来实现不同的性能权衡。对PyTorch来说GPU操作在默认情况下是异步的。

对PyTorch来说GPU操作在默认情况下是异步的。当调用一个使用GPU的函数时，操作会排队到特定的设备上，但不一定要等到以后才执行。这允许我们并行执行更多的计算，包括在CPU或其他GPU上的操作。

因此，了解异步编程是如何工作的，通过主动地减少计算需求和相互依赖，有助于我们开发更高效的程序。  
这能够减少内存开销并提高处理器利用率。

143 https://discuss.d21.ai/t/2788

---

## 第 527 页

12.2.1 通过后端异步处理

作为热身，考虑一个简单问题：生成一个随机矩阵并将其相乘。让我们在NumPy和PyTorch张量中都这样做，看看它们的区别。请注意，PyTorch的tensor是在GPU上定义的。





通过PyTorch的基准输出比较快了几个数量级。NumPy点积是在CPU上执行的，而PyTorch矩阵乘法是在GPU上执行的，后者的速度要快得多。但巨大的时间差距表明一定还有其他原因。默认情况下，GPU操作在PyTorch中是异步的。强制PyTorch在返回之前完成所有计算，这种强制说明了之前发生的情况：计算是由后端执行，而前端将控制权返回给了Python。

---

## 第 528 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.2.2:后端跟踪计算图中各个步骤之间的依赖关系
Context: 上面的代码片段在图12.2.2中进行了说明。每当Python前端线程执行前三条语句中的一条语句时，它只是将任务返回到后端队列。当最后一个语句的结果需要被打印出来时，Python前端线程将等待C++后端线程完成变量z的结果计算。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.2.1: 编程语言前端和深度学习框架后端
Context: 广义上说，PyTorch有一个用于与用户直接交互的前端(例如通过Python)，还有一个由系统用来执行计算的后端。如图12.2.1所示，用户可以用各种前端语言编写PyTorch程序，如Python和C++。不管使用的前端编程语言是什么，PyTorch程序的执行主要发生在C++实现的后端。

当最后一个语句的结果需要被打印出来时，Python前端线程将等待C++后端线程完成变量z的结果计算。这种设计的一个好处是Python前端线程不需要执行实际的计算。因此，不管Python的性能如何，对程序的整体性能几乎没有影响。图12.2.3演示了前端和后端如何交互。

不管使用的前端编程语言是什么，PyTorch程序的执行主要发生在C++实现的后端。由前端语言发出的操作被传递到后端执行。后端管理自己的线程，这些线程不断收集和执行排队的任务。请注意，要使其工作，后端必须能够跟踪计算图中各个步骤之间的依赖关系。因此，不可能并行化相互依赖的操作。 接下来看看另一个简单例子，以便更好地理解依赖关系图。

广义上说，PyTorch有一个用于与用户直接交互的前端(例如通过Python)，还有一个由系统用来执行计算的后端。如图12.2.1所示，用户可以用各种前端语言编写PyTorch程序，如Python和C++。不管使用的前端编程语言是什么，PyTorch程序的执行主要发生在C++实现的后端。由前端语言发出的操作被传递到后端执行。后端管理自己的线程，这些线程不断收集和执行排队的任务。请注意，要使其工作，后端必须能够跟踪计算图中各个步骤之间的依赖关系。因此，不可能并行化相互依赖的操作。

图12.2.1: 编程语言前端和深度学习框架后端

接下来看看另一个简单例子，以便更好地理解依赖关系图。

图12.2.2:后端跟踪计算图中各个步骤之间的依赖关系

上面的代码片段在图12.2.2中进行了说明。每当Python前端线程执行前三条语句中的一条语句时，它只是将任务返回到后端队列。当最后一个语句的结果需要被打印出来时，Python前端线程将等待C++后端线程完成变量z的结果计算。这种设计的一个好处是Python前端线程不需要执行实际的计算。因此，不管Python的性能如何，对程序的整体性能几乎没有影响。图12.2.3演示了前端和后端如何交互。

---

## 第 529 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.2.3: 前端和后端的交互
Context: 12.2.2 障碍器与阻塞器

图12.2.3: 前端和后端的交互

12.2.2 障碍器与阻塞器

12.2.3 改进计算

Python前端线程和C++后端线程之间的简化交互可以概括如下：

1. 前端命令后端将计算任务y = x + 1插入队列;

2. 然后后端从队列接收计算任务并执行；

3. 然后后端将计算结果返回到前端。

假设这三个阶段的持续时间分别为 $t _ { 1 } , t _ { 2 } , t _ { 3 } { \mathrm { c } }$ ，如果不使用异步编程，执行10000次计算所需的总时间约为 $1 0 0 0 0 ( t _ { 1 } + t _ { 2 } + t _ { 3 } )$ 。

如果使用异步编程，因为前端不必等待后端为每个循环返回计算结果，执行10000次计算所花费的总时间可以减少到 $t _ { 1 } + 1 0 0 0 0 t _ { 2 } + t _ { 3 }$ (假设 $1 0 0 0 0 t _ { 2 } > 9 9 9 9 t _ { 1 } )$

小结

·深度学习框架可以将Python前端的控制与后端的执行解耦，使得命令可以快速地异步插入后端、并行执行。

·异步产生了一个相当灵活的前端，但请注意：过度填充任务队列可能会导致内存消耗过多。建议对每个小批量进行同步，以保持前端和后端大致同步。

·芯片供应商提供了复杂的性能分析工具，以获得对深度学习效率更精确的洞察。

---

## 第 530 页

练习

1. 在CPU上，对本节中相同的矩阵乘法操作进行基准测试，仍然可以通过后端观察异步吗?Discussions¹44

12.3 自动并行

深度学习框架（例如，MxNet、飞桨和PyTorch）会在后端自动构建计算图。利用计算图，系统可以了解所有依赖关系，并且可以选择性地并行执行多个不相互依赖的任务以提高速度。例如，12.2节中的图12.2.2独立初始化两个变量。因此，系统可以选择并行执行它们。

通常情况下单个操作符将使用所有CPU或单个GPU上的所有计算资源。例如，即使在一台机器上有多个CPU处理器，dot操作符也将使用所有CPU上的所有核心(和线程)。这样的行为同样适用于单个GPU。因此，并行化对单设备计算机来说并不是很有用，而并行化对于多个设备就很重要了。

因此，并行化对单设备计算机来说并不是很有用，而并行化对于多个设备就很重要了。虽然并行化通常应用在多个GPU之间，但增加本地CPU以后还将提高少许性能。例如，(Hadjis et al.,2016)则把结合GPU和CPU的训练应用到计算机视觉模型中。借助自动并行化框架的便利性，我们可以依靠几行Python代码实现相同的目标。对自动并行计算的讨论主要集中在使用CPU和GPU的并行计算上，以及计算和通信的并行化内容。

请注意，本节中的实验至少需要两个GPU来运行。

请注意，本节中的实验至少需要两个GPU来运行。



12.3.1 基于GPU的并行计算

从定义一个具有参考性的用于测试的工作负载开始：下面的run函数将执行10次矩阵一矩阵乘法时需要使用的数据分配到两个变量（x\_gpu1和x\_gpu2）中，这两个变量分别位于选择的不同设备上。



现在使用函数来处理数据。通过在测量之前需要预热设备（对设备执行一次传递）来确保缓存的作用不影响最终的结果。torch.cuda.synchronize()函数将会等待一个CUDA设备上的所有流中的所有核心的计算完成。函数接受一个device参数，代表是哪个设备需要同步。如果device参数是None（默认值），它将使用current\_device()找出的当前设备。

144 https://discuss.d21.ai/t/2791

---

## 第 531 页

如果删除两个任务之间的synchronize语句，系统就可以在两个设备上自动实现并行计算。





在上述情况下，总执行时间小于两个部分执行时间的总和，因为深度学习框架自动调度两个GPU设备上的计算，而不需要用户编写复杂的代码。

12.3.2 并行计算与通信

在许多情况下，我们需要在不同的设备之间移动数据，比如在CPU和GPU之间，或者在不同的GPU之间。例如，当执行分布式优化时，就需要移动数据来聚合多个加速卡上的梯度。让我们通过在GPU上计算，然后将结果复制回CPU来模拟这个过程。



(continues on next page)

---

## 第 532 页

(continued from previous page)



这种方式效率不高。注意到当列表中的其余部分还在计算时，我们可能就已经开始将y的部分复制到CPU了。例如，当计算一个小批量的（反传）梯度时。某些参数的梯度将比其他参数的梯度更早可用。因此，在GPU仍在运行时就开始使用PCI-Express总线带宽来移动数据是有利的。在PyTorch中，to()和copy\_()等函数都允许显式的non\_blocking参数，这允许在不需要同步时调用方可以绕过同步。设置non\_blocking=True以模拟这个场景。

在GPU1上运行并复制到CPU：1.7703 sec

两个操作所需的总时间少于它们各部分操作所需时间的总和。请注意，与并行计算的区别是通信操作使用的资源：CPU和GPU之间的总线。事实上，我们可以在两个设备上同时进行计算和通信。如上所述，计算和通信之间存在的依赖关系是必须先计算y[i]，然后才能将其复制到CPU。幸运的是，系统可以在计算y[i]的同时复制y[i-1]，以减少总的运行时间。

最后，本节给出了一个简单的两层多层感知机在CPU和两个GPU上训练时的计算图及其依赖关系的例子，如图12.3.1所示。手动调度由此产生的并行程序将是相当痛苦的。这就是基于图的计算后端进行优化的优势所在。

---

## 第 533 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.3.1:在一个CPU和两个GPU上的两层的多层感知机的计算图及其依赖关系
Context: 12. 计算性能 小结

图12.3.1:在一个CPU和两个GPU上的两层的多层感知机的计算图及其依赖关系

小结

·现代系统拥有多种设备，如多个GPU和多个CPU，还可以并行地、异步地使用它们。

·现代系统还拥有各种通信资源，如PCIExpress、存储（通常是固态硬盘或网络存储）和网络带宽，为了达到最高效率可以并行使用它们。

·后端可以通过自动化地并行计算和通信来提高性能。

练习

1. 在本节定义的run函数中执行了八个操作，并且操作之间没有依赖关系。设计一个实验，看看深度学习框架是否会自动地并行地执行它们。

2. 当单个操作符的工作量足够小，即使在单个CPU或GPU上，并行化也会有所帮助。设计一个实验来验证这一点。

3.

当单个操作符的工作量足够小，即使在单个CPU或GPU上，并行化也会有所帮助。设计一个实验来验证这一点。

3. 设计一个实验，在CPU和GPU这两种设备上使用并行计算和通信。

4. 使用诸如NVIDIA的Nsight¹45之类的调试器来验证代码是否有效。

145 https://developer.nvidia.com/nsight-compute-2019\_5

---

## 第 534 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.1:每个程序员都应该知道的延迟数字
Context: 很好地理解算法和模型才可以捕获统计方面的问题，构建出具有出色性能的系统。同时，至少对底层硬件有一定的了解也是必不可少的。本节不能替代硬件和系统设计的相关课程。相反，本节的内容可以作为理解某些算法为什么比其他算法更高效以及如何实现良好吞叶量的起点。

相反，本节的内容可以作为理解某些算法为什么比其他算法更高效以及如何实现良好吞叶量的起点。一个好的设计可以很容易地在性能上造就数量级的差异，这也是后续产生的能够训练网络（例如，训练时间为1周）和无法训练网络（训练时间为3个月，导致错过截止期）之间的差异。我们先从计算机的研究开始。然后深入查看CPU和GPU。最后，再查看数据中心或云中的多台计算机的连接方式。 也可以通过图12.4.

然后深入查看CPU和GPU。最后，再查看数据中心或云中的多台计算机的连接方式。 也可以通过图12.4.1进行简单的了解，图片源自科林·斯科特的互动帖子147，在帖子中很好地概述了过去十年的进展。原始的数字是取自于杰夫迪恩的Stanford讲座148。下面的讨论解释了这些数字的一些基本原理，以及它们如何指导我们去设计算法。下面的讨论是非常笼统和粗略的。

下面的讨论是非常笼统和粗略的。很显然，它并不能代替一门完整的课程而只是为了给统计建模者提供足够的信息，让他们做出合适的设计决策。对于计算机体系结构的深入概述，建议读者参考(Hennessy and Patterson, 2011)或关于该主题

5. 设计并实验具有更加复杂的数据依赖关系的计算任务，以查看是否可以在提高性能的同时获得正确的结果。

Discussions¹46

12.4 硬件

很好地理解算法和模型才可以捕获统计方面的问题，构建出具有出色性能的系统。同时，至少对底层硬件有一定的了解也是必不可少的。本节不能替代硬件和系统设计的相关课程。相反，本节的内容可以作为理解某些算法为什么比其他算法更高效以及如何实现良好吞叶量的起点。一个好的设计可以很容易地在性能上造就数量级的差异，这也是后续产生的能够训练网络（例如，训练时间为1周）和无法训练网络（训练时间为3个月，导致错过截止期）之间的差异。我们先从计算机的研究开始。然后深入查看CPU和GPU。

我们先从计算机的研究开始。然后深入查看CPU和GPU。最后，再查看数据中心或云中的多台计算机的连接方式。

图12.4.1:每个程序员都应该知道的延迟数字

也可以通过图12.4.1进行简单的了解，图片源自科林·斯科特的互动帖子147，在帖子中很好地概述了过去十年的进展。原始的数字是取自于杰夫迪恩的Stanford讲座148。下面的讨论解释了这些数字的一些基本原理，以及它们如何指导我们去设计算法。下面的讨论是非常笼统和粗略的。很显然，它并不能代替一门完整的课程而只是为了给统计建模者提供足够的信息，让他们做出合适的设计决策。对于计算机体系结构的深入概述，建议读者参考(Hennessy and Patterson,

对于计算机体系结构的深入概述，建议读者参考(Hennessy and Patterson, 2011)或关于该主题的最新课程，例如Arste Asanovic149。

146 https://discuss.d21.ai/t/2794

147 https://people.eecs.berkeley.edu/\~rcs/research/interactive\_latency.html

148 https://static.googleusercontent.com/media/research.google.com/en//people/jeff/Stanford-DL-Nov-2010.pdf

149 http://inst.eecs.berkeley.edu/\~cs152/sp19/

---

## 第 535 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.2: 计算机组件的连接
Context: ·持久性存储设备，如磁盘驱动器、固态驱动器，在许多情况下使用高速扩展总线连接。它为系统需要的训练数据和中间检查点需要的存储提供了足够的传输速度。 如图12.4.2所示，高速扩展总线由直接连接到CPU的多个通道组成，将CPU与大多数组件（网络、GPU和存储）连接在一起。例如，AMD的Threadripper3有64个PCIe4.0通道，每个通道都能够双向传输16Gbit/s的数据。内存直接连接到CPU，总带宽高达100GB/s。

12.4.1 计算机

大多数深度学习研究者和实践者都可以使用一台具有相当数量的内存、计算资源、某种形式的加速器（如一个或者多个GPU）的计算机。计算机由以下关键部件组成：

• 一个处理器（也被称为CPU)，它除了能够运行操作系统和许多其他功能之外，还能够执行给定的程序。它通常由8个或更多个核心组成

·内存（随机访问存储，RAM）用于存储和检索计算结果，如权重向量和激活参数，以及训练数据；

• 一个或多个以太网连接，速度从1GB/s到100GB/s不等。在高端服务器上可能用到更高级的互连；

·高速扩展总线（PCIe）用于系统连接一个或多个GPU。

在高端服务器上可能用到更高级的互连；

·高速扩展总线（PCIe）用于系统连接一个或多个GPU。服务器最多有8个加速卡，通常以更高级的拓扑方式连接，而桌面系统则有1个或2个加速卡，具体取决于用户的预算和电源负载的大小；

·持久性存储设备，如磁盘驱动器、固态驱动器，在许多情况下使用高速扩展总线连接。它为系统需要的训练数据和中间检查点需要的存储提供了足够的传输速度。

图12.4.2: 计算机组件的连接

如图12.4.2所示，高速扩展总线由直接连接到CPU的多个通道组成，将CPU与大多数组件（网络、GPU和存储）连接在一起。例如，AMD的Threadripper3有64个PCIe4.0通道，每个通道都能够双向传输16Gbit/s的数据。

例如，AMD的Threadripper3有64个PCIe4.0通道，每个通道都能够双向传输16Gbit/s的数据。内存直接连接到CPU，总带宽高达100GB/s。

当我们在计算机上运行代码时，需要将数据转移到处理器上（CPU或GPU）执行计算，然后将结果从处理器移回到随机访问存储和持久存储器中。因此，为了获得良好的性能，需要确保每一步工作都能无缝链接，而不希望系统中的任何一部分成为主要的瓶颈。例如，如果不能快速加载图像，那么处理器就无事可做。同样地，如果不能快速移动矩阵到CPU（或GPU）上，那么CPU（或GPU）就会无法全速运行。最后，如果希望在网络上同步多台计算机，那么网络就不应该拖累计算速度。一种选择是通信和计算交错进行。

最后，如果希望在网络上同步多台计算机，那么网络就不应该拖累计算速度。一种选择是通信和计算交错进行。接下来将详细地介绍各个组件。

12.4.2 内存

最基本的内存主要用于存储需要随时访问的数据。目前，CPU的内存通常为DDR4150类型，每个模块提供20-25Gb/s的带宽。每个模块都有一条64位宽的总线。通常使用成对的内存模块来允许多个通道。CPU有2到4个内存通道，也就是说，它们内存带宽的峰值在40GB/s到100GB/s之间。一般每个通道有两个物理存储体(bank)。例如AMD的Zen 3 Threadripper有8个插槽。

150 https://en.wikipedia.org/wiki/DDR4\_SDRAM

---

## 第 536 页

虽然这些数字令人印象深刻，但实际上它们只能说明了一部分故事。当我们想要从内存中读取一部分内容时，需要先告诉内存模块在哪里可以找到信息。也就是说，我们需要先将地址（address）发送到RAM。然后我们可以选择只读取一条64位记录还是一长串记录。后者称为突发读取(burstread)。概括地说，向内存发送地址并设置传输大约需要100ns(细节取决于所用内存芯片的特定定时系数)，每个后续传输只需要0.2ns。总之，第一次读取的成本是后续读取的500倍！请注意，每秒最多可以执行一千万次随机读取。这说明应该尽可能地避免随机内存访问，而是使用突发模式读取和写入。

当考虑到拥有多个物理存储体时，事情就更加复杂了。

当考虑到拥有多个物理存储体时，事情就更加复杂了。每个存储体大部分时候都可以独立地读取内存。这意味着两件事。一方面，如果随机读操作均匀分布在内存中，那么有效的随机读操作次数将高达4倍。这也意味着执行随机读取仍然不是一个好主意，因为突发读取的速度也快了4倍。另一方面，由十内存对齐是64位边界，因此最好将任何数据结构与相同的边界对齐。当设置了适当的标志时，编译器基本上就是自动化151地执行对齐操作。我们鼓励好奇的读者回顾一下Zeshan Chishti关于DRAM的讲座152。

GPU内存的带宽要求甚至更高，因为它们的处理单元比CPU多得多。总的来说，解决这些问题有两种选择。

GPU内存的带宽要求甚至更高，因为它们的处理单元比CPU多得多。总的来说，解决这些问题有两种选择。首先是使内存总线变得更宽。例如，NVIDIA的RTX2080Ti有一条352位宽的总线。这样就可以同时传输更多的信息。其次，GPU使用特定的高性能内存。消费级设备，如NVIDIA的RTX和Titan系列，通常使用GDDR6153模块。它们使用截然不同的接口，直接与专用硅片上的GPU连接。这使得它们非常昂贵，通常仅限于高端服务器芯片，如NVIDIAVoltaV100系列加速卡。毫不意外的是GPU的内存通常比CPU的内存小得多，因为前者的成本更高。就目的而言，它们的性能与特征大体上是相似的，只是GPU的速度更快。

就目的而言，它们的性能与特征大体上是相似的，只是GPU的速度更快。就本书而言，我们完全可以忽略细节，因为这些技术只在调整GPU核心以获得高吞吐量时才起作用。

12.4.3 存储器

随机访问存储的一些关键特性是带宽（bandwidth）和延迟（latency)。存储设备也是如此，只是不同设备之间的特性差异可能更大。

硬盘驱动器

硬盘驱动器（harddiskdrive，HDD）已经使用了半个多世纪。简单的说，它们包含许多旋转的盘片，这些盘片的磁头可以放置在任何给定的磁道上进行读写。高端磁盘在9个盘片上可容纳高达16TB的容量。

高端磁盘在9个盘片上可容纳高达16TB的容量。硬盘的主要优点之一是相对便宜，而它们的众多缺点之一是典型的灾难性故障模式和相对较高的读取延迟。

要理解后者，请了解一个事实即硬盘驱动器的转速大约为7200RPM(每分钟转数)。它们如果转速再快些，就会由于施加在碟片上的离心力而破碎。在访问磁盘上的特定扇区时，还有一个关键问题：需要等待碟片旋转到位(可以移动磁头，但是无法对磁盘加速)。因此，可能需要8毫秒才能使用请求的数据。一种常见的描述方式是，硬盘驱动器可以以大约100IOPs（每秒输入/输出操作）的速度工作，并且在过去二十年中这个数字基本上没变。

同样糟糕的是，带宽（大约为100-200MB/s）也很难增加。毕竟，每个磁头读取一个磁道的比特因此比特率只随信息密度的平方根缩放。因此，对于非常大的数据集，HDD正迅速降级为归档存储和低级存储。

151 https://en.wikipedia.org/wiki/Data\_structure\_alignment

152 http://web.cecs.pdx.edu/\~zeshan/ece585\_lec5.pdf

153 https://en.wikipedia.org/wiki/GDDR6\_SDRAM500GB/sHBM

---

## 第 537 页

固态驱动器

固态驱动器（solid statedrives，SSD）使用闪存持久地存储信息。这允许更快地访问存储的记录。现代的固态驱动器的IOPs可以达到10万到50万，比硬盘驱动器快3个数量级。而且，它们的带宽可以达到1-3GB/s，比硬盘驱动器快一个数量级。这些改进听起来好的难以置信，而事实上受固态驱动器的设计方式，它仍然存在下面的附加条件。

·固态驱动器以块的方式（256KB或更大）存储信息。块只能作为一个整体来写入，因此需要耗费大量的时间，导致固态驱动器在按位随机写入时性能非常差。而且通常数据写入需要大量的时间还因为块必须被读取、擦除，然后再重新写入新的信息。

而且通常数据写入需要大量的时间还因为块必须被读取、擦除，然后再重新写入新的信息。如今固态驱动器的控制器和固件已经开发出了缓解这种情况的算法。尽管有了算法，写入速度仍然会比读取慢得多，特别是对于QLC（四层单元）固态驱动器。提高性能的关键是维护操作的“队列”，在队列中尽可能地优先读取和写入大的块。

·固态驱动器中的存储单元磨损得比较快(通常在几千次写入之后就已经老化了)。磨损程度保护算法能够将退化平摊到许多单元。也就是说，不建议将固态驱动器用于交换分区文件或大型日志文件。

也就是说，不建议将固态驱动器用于交换分区文件或大型日志文件。

·最后，带宽的大幅增加迫使计算机设计者将固态驱动器与PCIe总线相连接，这种驱动器称为NVMe(非易失性内存增强)，其最多可以使用4个PCIe通道。在PCIe4.0上最高可达8GB/s。

云存储

云存储提供了一系列可配置的性能。也就是说，虚拟机的存储在数量和速度上都能根据用户需要进行动态分配。建议用户在延迟太高时（例如，在训练期间存在许多小记录时）增加IOPs的配置数。

12.4.4 CPU

中央处理器（centralprocessing unit，CPU）是任何计算机的核心。

12.4.4 CPU

中央处理器（centralprocessing unit，CPU）是任何计算机的核心。它们由许多关键组件组成：处理器核心(processor cores）用于执行机器代码的；总线（bus）用于连接不同组件（注意，总线会因为处理器型号、各代产品和供应商之间的特定拓扑结构有明显不同）；缓存（cach）相比主内存实现更高的读取带宽和更低的延迟内存访问。最后，因为高性能线性代数和卷积运算常见于媒体处理和机器学习中，所以几乎所有的现代CPU都包含向量处理单元（vector processing unit）为这些计算提供辅助。

---

## 第 538 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.4: ARM Cortex A77微体系结构
Context: 每个处理器核心都由一组相当复杂的组件组成。虽然不同时代的产品和供应商的细节有所不同，但基本功能都是标准的。前端加载指令并尝试预测将采用哪条路径(例如，为了控制流)，然后将指令从汇编代码解码为微指令。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.3: Intel Skylake消费级四核CPU
Context: 519 图12.4.3描述了IntelSkylake消费级四核CPU。它包含一个集成GPU、缓存和一个连接四个核心的环总线。例如，以太网、WiFi、蓝牙、SSD控制器和USB这些外围设备要么是芯片组的一部分，要么通过PCIe直接连接到CPU。

前端加载指令并尝试预测将采用哪条路径(例如，为了控制流)，然后将指令从汇编代码解码为微指令。汇编代码通常不是处理器执行的最低级别代码，而复杂的微指令却可以被解码成一组更低级的操作然后由实际的执行核心处理。通常执行核心能够同时执行许多操作，例如，图12.4.4的ARMCortexA77核心可以同时执行多达8个操作。 520

图12.4.3: Intel Skylake消费级四核CPU

图12.4.3描述了IntelSkylake消费级四核CPU。它包含一个集成GPU、缓存和一个连接四个核心的环总线。例如，以太网、WiFi、蓝牙、SSD控制器和USB这些外围设备要么是芯片组的一部分，要么通过PCIe直接连接到CPU。

微体系结构

每个处理器核心都由一组相当复杂的组件组成。虽然不同时代的产品和供应商的细节有所不同，但基本功能都是标准的。前端加载指令并尝试预测将采用哪条路径(例如，为了控制流)，然后将指令从汇编代码解码为微指令。汇编代码通常不是处理器执行的最低级别代码，而复杂的微指令却可以被解码成一组更低级的操作然后由实际的执行核心处理。通常执行核心能够同时执行许多操作，例如，图12.

通常执行核心能够同时执行许多操作，例如，图12.4.4的ARMCortexA77核心可以同时执行多达8个操作。

图12.4.4: ARM Cortex A77微体系结构

---

## 第 539 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.5: 128位NEON矢量化
Context: 深度学习的计算量非常大。因此，为了满足机器学习的需要，CPU需要在一个时钟周期内执行许多操作。这种执行方式是通过向量处理单元实现的。这些处理单元有不同的名称:在ARM上叫做NEON,在x86上被称为AVX2154。一个常见的功能是它们能够执行单指令多数据（single instruction multiple data，SIMD）操作。图12.4.

在x86上被称为AVX2154。一个常见的功能是它们能够执行单指令多数据（single instruction multiple data，SIMD）操作。图12.4.5显示了如何在ARM上的一个时钟周期中完成8个整数加法。 根据体系结构的选择，此类寄存器最长可达512位，最多可组合64对数字。例如，我们可能会将两个数字相乘，然后与第三个数字相加，这也称为乘加融合（fused multiply-add)。Intel的OpenVino155就是使用这些处理器来获得可观的吞吐量，以便在服务器级CPU上进行深度学习。不过请注意，这个数字与GPU的能力相比则相形见绌。

不过请注意，这个数字与GPU的能力相比则相形见绌。例如，NVIDIA的RTX2080Ti拥有4352个CUDA核心，每个核心都能够在任何时候处理这样的操作。

这意味着高效的程序可以在每个时钟周期内执行多条指令，前提是这些指令可以独立执行。不是所有的处理单元都是平等的。一些专用于处理整数指令，而另一些则针对浮点性能进行了优化。为了提高吞吐量，处理器还可以在分支指令中同时执行多条代码路径，然后丢弃未选择分支的结果。这就是为什么前端的分支预测单元很重要，因为只有最有希望的路径才会被继续执行。

矢量化

深度学习的计算量非常大。因此，为了满足机器学习的需要，CPU需要在一个时钟周期内执行许多操作。这种执行方式是通过向量处理单元实现的。这些处理单元有不同的名称:在ARM上叫做NEON,在x86上被称为AVX2154。

这种执行方式是通过向量处理单元实现的。这些处理单元有不同的名称:在ARM上叫做NEON,在x86上被称为AVX2154。一个常见的功能是它们能够执行单指令多数据（single instruction multiple data，SIMD）操作。图12.4.5显示了如何在ARM上的一个时钟周期中完成8个整数加法。

图12.4.5: 128位NEON矢量化

根据体系结构的选择，此类寄存器最长可达512位，最多可组合64对数字。例如，我们可能会将两个数字相乘，然后与第三个数字相加，这也称为乘加融合（fused multiply-add)。Intel的OpenVino155就是使用这些处理器来获得可观的吞吐量，以便在服务器级CPU上进行深度学习。不过请注意，这个数字与GPU的能力相比则相形见绌。

不过请注意，这个数字与GPU的能力相比则相形见绌。例如，NVIDIA的RTX2080Ti拥有4352个CUDA核心，每个核心都能够在任何时候处理这样的操作。

缓存

考虑以下情况：我们有一个中等规模的4核心的CPU，如图12.4.3所示，运行在2GHz频率。此外，假设向量处理单元启用了256位带宽的AVX2，其IPC（指令/时钟）计数为1。进一步假设从内存中获取用于AVX2操作的指令至少需要一个寄存器。这意味着CPU每个时钟周期需要消耗4×256 bit=128 bytes的数据。除非我们能够每秒向处理器传输2 $\times 1 0 ^ { 9 } \times 1 2 8 = 2 5 6 \times 1 0 ^ { 9 }$ 字节，否则用于处理的数据将会不足。

不幸的是，这种芯片的存储器接口仅支持20-40Gb/s的数据传输，即少了一个数量级。解决方法是尽可能避免从内存中加载新数据，而是将数据放在CPU的缓存上。这就是使用缓存的地方。通常使用以下名称或概念。

·寄存器，严格来说不是缓存的一部分，用于帮助组织指令。也就是说，寄存器是CPU可以以时钟速度访问而没有延迟的存储位置。CPU有几十个寄存器，因此有效地使用寄存器取决于编译器(或程序员)。例如，C语言有一个register关键字。

154 https://en.wikipedia.org/wiki/Advanced\_Vector\_Extensions

155 https://01.org/openvinotoolkit

---

## 第 540 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.6:错误共享（图片由英特尔提供）
Context: 添加缓存是一把双刃剑。一方面，它能确保处理器核心不缺乏数据。但同时，它也增加了芯片尺寸，消耗了原本可以用来提高处理能力的面积。此外，缓存未命中的代价可能会很昂贵。考虑最坏的情况，如图12.4.6所示的错误共享(falsesharing)。

考虑最坏的情况，如图12.4.6所示的错误共享(falsesharing)。当处理器1上的线程请求数据时，内存位置缓存在处理器0上。为了满足获取需要，处理器0需要停止它正在做的事情，将信息写回主内存，然后让处理器1从内存中读取它。在此操作期间，两个处理器都需要等待。与高效的单处理器实现相比，这种代码在多个处理器上运行的速度可能要慢得多。这就是为什么缓存大小（除了物理大小之外）有实际限制的另一个原因。 12.4.5 GPU和其他加速卡

• 一级缓存是应对高内存带宽要求的第一道防线。一级缓存很小（常见的大小可能是32-64KB)，内容通常分为数据和指令。当数据在一级缓存中被找到时，其访问速度非常快，如果没有在那里找到，搜索将沿着缓存层次结构向下寻找。

·二级缓存是下一站。根据架构设计和处理器大小的不同，它们可能是独占的也可能是共享的。即它们可能只能由给定的核心访问，或者在多个核心之间共享。二级缓存比一级缓存大（通常每个核心256512KB)，而速度也更慢。此外，我们首先需要检查以确定数据不在一级缓存中，才会访问二级缓存中的内容，这会增加少量的额外延迟。

· 三级缓存在多个核之间共享，并且可以非常大。

· 三级缓存在多个核之间共享，并且可以非常大。AMD的EPYC3服务器的CPU在多个芯片上拥有高达256MB的高速缓存。更常见的数字在4-8MB范围内。

预测下一步需要哪个存储设备是优化芯片设计的关键参数之一。例如，建议以向前的方向遍历内存，因为大多数缓存算法将试图向前读取（readforward）而不是向后读取。同样，将内存访问模式保持在本地也是提高性能的一个好方法。

添加缓存是一把双刃剑。一方面，它能确保处理器核心不缺乏数据。但同时，它也增加了芯片尺寸，消耗了原本可以用来提高处理能力的面积。此外，缓存未命中的代价可能会很昂贵。考虑最坏的情况，如图12.4.6所示的错误共享(falsesharing)。

考虑最坏的情况，如图12.4.6所示的错误共享(falsesharing)。当处理器1上的线程请求数据时，内存位置缓存在处理器0上。为了满足获取需要，处理器0需要停止它正在做的事情，将信息写回主内存，然后让处理器1从内存中读取它。在此操作期间，两个处理器都需要等待。与高效的单处理器实现相比，这种代码在多个处理器上运行的速度可能要慢得多。这就是为什么缓存大小（除了物理大小之外）有实际限制的另一个原因。

图12.4.6:错误共享（图片由英特尔提供）

12.4.5 GPU和其他加速卡

毫不夸张地说，如果没有GPU，深度学习就不会成功。基于同样的原因，有理由认为GPU制造商的财富由于深度学习而显著增加。

基于同样的原因，有理由认为GPU制造商的财富由于深度学习而显著增加。这种硬件和算法的协同进化导致了这样一种情况：无论好坏，深度学习都是更可取的统计建模范式。因此，了解GPU和其他加速卡如TPU(Jouppi et al.,2017)）的具体好处是值得的。

值得注意的是，在实践中经常会有这样一个判别：加速卡是为训练还是推断而优化的。对于后者，我们只需要计算网络中的前向传播。而反向传播不需要存储中间数据。还有，我们可能不需要非常精确的计算(FP16或INT8通常就足够了)。对于前者，即训练过程中需要存储所有的中间结果用来计算梯度。

对于前者，即训练过程中需要存储所有的中间结果用来计算梯度。而且，累积梯度也需要更高的精度，以避免数值下溢(或溢出)。这意味着最低要求也是FP16(或FP16与FP32的混合精度)。所有这些都

---

## 第 541 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.7: NVIDIA Turing处理块（图片由英伟达提供）
Context: 回想一下如图12.4.5所示的矢量化。处理器核心中添加向量处理单元可以显著提高吞吐量。例如，在图12.4.5的例子中，我们能够同时执行16个操作。首先，如果我们添加的运算不仅优化了向量运算，而且优化了矩阵运算，会有什么好处？

首先，如果我们添加的运算不仅优化了向量运算，而且优化了矩阵运算，会有什么好处？稍后我们将讨论基于这个策略引入的张量核(tensorcores)。第二，如果我们增加更多的核心呢？简而言之，以上就是GPU设计决策中的两种策略。图12.4.7给出了基本处理块的概述。它包含16个整数单位和16个浮点单位。除此之外，两个张量核加速了与深度学习相关的附加操作的狭窄的子集。每个流式多处理器都由这样的四个块组成。

每个流式多处理器都由这样的四个块组成。 接下来，将12个流式多处理器分组为图形处理集群，这些集群构成了高端TU102处理器。充足的内存通道和二级缓存完善了配置。图12.4.8有相关的细节。设计这种设备的原因之一是可以根据需要独立地添加或删除模块，从而满足设计更紧凑的芯片和处理良品率问题（故障模块可能无法激活）的需要。幸运的是，在CUDA和框架代码层之下，这类设备的编程对深度学习的临时研究员隐藏得很好。

幸运的是，在CUDA和框架代码层之下，这类设备的编程对深度学习的临时研究员隐藏得很好。特别是，只要有可用的资源GPU上就可以同时执行多个程序。尽管如此，了解设备的局限性是值得

需要更快、更大的内存（HBM2或者GDDR6）和更高的处理能力。例如，NVIDIA优化了Turing156T4 GPU用于推断和V100 GPU用于训练。

回想一下如图12.4.5所示的矢量化。处理器核心中添加向量处理单元可以显著提高吞吐量。例如，在图12.4.5的例子中，我们能够同时执行16个操作。首先，如果我们添加的运算不仅优化了向量运算，而且优化了矩阵运算，会有什么好处？稍后我们将讨论基于这个策略引入的张量核(tensorcores)。第二，如果我们增加更多的核心呢？简而言之，以上就是GPU设计决策中的两种策略。图12.4.7给出了基本处理块的概述。它包含16个整数单位和16个浮点单位。

图12.4.7给出了基本处理块的概述。它包含16个整数单位和16个浮点单位。除此之外，两个张量核加速了与深度学习相关的附加操作的狭窄的子集。每个流式多处理器都由这样的四个块组成。

图12.4.7: NVIDIA Turing处理块（图片由英伟达提供）

接下来，将12个流式多处理器分组为图形处理集群，这些集群构成了高端TU102处理器。充足的内存通道和二级缓存完善了配置。图12.4.8有相关的细节。设计这种设备的原因之一是可以根据需要独立地添加或删除模块，从而满足设计更紧凑的芯片和处理良品率问题（故障模块可能无法激活）的需要。

幸运的是，在CUDA和框架代码层之下，这类设备的编程对深度学习的临时研究员隐藏得很好。特别是，只要有可用的资源GPU上就可以同时执行多个程序。尽管如此，了解设备的局限性是值得的，以避免对应的设备内存的型号不合适。

156 https://devblogs.nvidia.com/nvidia-turing-architecture-in-depth/

---

## 第 542 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.8: NVIDIA Turing架构（图片由英伟达提供）
Context: 523 最后值得一提的是张量核(tensorcore)。它们是最近增加更多优化电路趋势的一个例子，这些优化电路对深度学习特别有效。例如，TPU添加了用于快速矩阵乘法的脉动阵列(Kung,1988)，这种设计是为了支持非常小数量（第一代TPU支持数量为1）的大型操作。而张量核是另一个极端。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.4.9: NVIDIATuring架构中的张量核心（图片由英伟达提供)
Context: 最后值得一提的是张量核(tensorcore)。它们是最近增加更多优化电路趋势的一个例子，这些优化电路对深度学习特别有效。例如，TPU添加了用于快速矩阵乘法的脉动阵列(Kung,1988)，这种设计是为了支持非常小数量（第一代TPU支持数量为1）的大型操作。

1988)，这种设计是为了支持非常小数量（第一代TPU支持数量为1）的大型操作。而张量核是另一个极端。它们针对4×4和16×16矩阵之间的小型运算进行了优化，具体取决于它们的数值精度。图12.4.9给出了优化的概述。

1988)，这种设计是为了支持非常小数量（第一代TPU支持数量为1）的大型操作。而张量核是另一个极端。它们针对4×4和16×16矩阵之间的小型运算进行了优化，具体取决于它们的数值精度。图12.4.9给出了优化的概述。 显然，我们最终会在优化计算时做出某些妥协。其中之一是GPU不太擅长处理稀疏数据和中断。尽管有一些明显的例外，如Gunrock157(Wang et al.,

其中之一是GPU不太擅长处理稀疏数据和中断。尽管有一些明显的例外，如Gunrock157(Wang et al., 2016)，但GPU擅长的高带宽突发读取操作并不适合稀疏的矩阵和向量的访问模式。访问稀疏数据和处理中断这两个目标是一个积极研究的领域。例如：DGL158，一个专为图深

图12.4.8: NVIDIA Turing架构（图片由英伟达提供）

最后值得一提的是张量核(tensorcore)。它们是最近增加更多优化电路趋势的一个例子，这些优化电路对深度学习特别有效。例如，TPU添加了用于快速矩阵乘法的脉动阵列(Kung,1988)，这种设计是为了支持非常小数量（第一代TPU支持数量为1）的大型操作。而张量核是另一个极端。它们针对4×4和16×16矩阵之间的小型运算进行了优化，具体取决于它们的数值精度。图12.4.9给出了优化的概述。

图12.4.9: NVIDIATuring架构中的张量核心（图片由英伟达提供)

显然，我们最终会在优化计算时做出某些妥协。其中之一是GPU不太擅长处理稀疏数据和中断。

其中之一是GPU不太擅长处理稀疏数据和中断。尽管有一些明显的例外，如Gunrock157(Wang et al., 2016)，但GPU擅长的高带宽突发读取操作并不适合稀疏的矩阵和向量的访问模式。访问稀疏数据和处理中断这两个目标是一个积极研究的领域。例如：DGL158，一个专为图深

157 https://github.com/gunrock/gunrock

158 http://dgl.ai

---

## 第 543 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表12.4.1: 常见延迟。
Context: 表12.4.1和表12.4.2中的小结来自Eliot Eshelman163，他们将数字的更新版本保存到GitHub gist164。 159https://ws.amazon.com/ec2/instance-types/c5/10100Git/s IP
Structured table: <table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>L1 cache reference/hit</td>
<td rowspan=1 colspan=1>1.

5 ns</td>
<td rowspan=1 colspan=1>4 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Floating-point add/mult/FMA</td>
<td rowspan=1 colspan=1>1.5 ns</td>
<td rowspan=1 colspan=1>4 cycles</td>
</tr>
</table>

度学习而设计的库。

12.4.6 网络和总线

每当单个设备不足以进行优化时，我们就需要来回传输数据以实现同步处理，于是网络和总线就派上了用场。我们有许多设计参数：带宽、成本、距离和灵活性。应用的末端有WiFi，它有非常好的使用范围，非常容易使用（毕竟没有线缆)，而且还便宜，但它提供的带宽和延迟相对一般。头脑正常的机器学习研究人员都不会用它来构建服务器集群。接下来的内容中将重点关注适合深度学习的互连方式。

· PCIe,一种专用总线，用于每个通道点到点连接的高带宽需求(在16通道插槽中的PCIe4.0上高达32GB/s)，延迟时间为个位数的微秒（5μs)。PCIe链接非常宝贵。

0上高达32GB/s)，延迟时间为个位数的微秒（5μs)。PCIe链接非常宝贵。处理器拥有的数量：AMD的EPYC3有128个通道，Intel的Xeon每个芯片有48个通道；在桌面级CPU上，数字分别是20（Ryzen9）和16（Corei9)。由于GPU通常有16个通道，这就限制了以全带宽与CPU连接的GPU数量。毕竟，它们还需要与其他高带宽外围设备（如存储和以太网）共享链路。与RAM访问一样，由于减少了数据包的开销，因此更适合大批量数据传输。

·以太网，连接计算机最常用的方式。虽然它比PCIe慢得多，但它的安装成本非常低，而且具有很强的弹性，覆盖的距离也要长得多。低级服务器的典型带宽为1GBit/s。

低级服务器的典型带宽为1GBit/s。高端设备（如云中的C5实例159。这进一步增加了开销。与PCIe类似，以太网旨在连接两个设备，例如计算机和交换机。

·交换机，一种连接多个设备的方式，该连接方式下的任何一对设备都可以同时执行（通常是全带宽）点对点连接。例如，以太网交换机可能以高带宽连接40台服务器。请注意，交换机并不是传统计算机网络所独有的。甚至PCIe通道也可以是可交换的160，例如：P2实例16¹就是将大量GPU连接到主机处理器。

·NVLink，是PCIe的替代品，适用于非常高带宽的互连。它为每条链路提供高达300Gbit/s的数据传输速率。服务器GPU（Volta V100）有六个链路。而消费级GPU（RTX2080Ti）只有一个链路，运行速度也降低到100Gbit/s。

服务器GPU（Volta V100）有六个链路。而消费级GPU（RTX2080Ti）只有一个链路，运行速度也降低到100Gbit/s。建议使用NCCL162来实现GPU之间的高速数据传输。

12.4.7 更多延迟

表12.4.1和表12.4.2中的小结来自Eliot Eshelman163，他们将数字的更新版本保存到GitHub gist164。

<table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>L1 cache reference/hit</td>
<td rowspan=1 colspan=1>1.5 ns</td>
<td rowspan=1 colspan=1>4 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Floating-point add/mult/FMA</td>
<td rowspan=1 colspan=1>1.5 ns</td>
<td rowspan=1 colspan=1>4 cycles</td>
</tr>
</table>
表12.4.1: 常见延迟。
continues on next page

159https://ws.amazon.

4.1: 常见延迟。
continues on next page

159https://ws.amazon.com/ec2/instance-types/c5/10100Git/s IP

160 https://www.broadcom.com/products/pcie-switches-bridges/pcie-switches

161 https://aws.amazon.com/ec2/instance-types/p2/

162 https://github.com/NVIDIA/nccl

163 https://gist.github.com/eshelman

164 https://gist.github.com/eshelman/343a1c46cb3fba142c1afdcdeec17646

---

## 第 544 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表 12.4.1 – continued from previous page
Context: 525
Structured table: <table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>L2 cache reference/hit</td>
<td rowspan=1 colspan=1>5 ns</td>
<td rowspan=1 colspan=1>12 ~ 17 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Branch mispredict</td>
<td rowspan=1 colspan=1>6 ns</td>
<td rowspan=1 colspan=1>15 ~ 20 cycles</td>
</tr>
<tr><td rowspan=1

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表12.4.2: NVIDIA Tesla GPU的延迟.
Context: 526
Structured table: <table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>GPU Shared Memory access</td>
<td rowspan=1 colspan=1>30 ns</td>
<td rowspan=1 colspan=1>30~90 cycles (bank conflicts add latency)</td>
</tr>
<tr><td rowspan=1 colspan=1>GPU Global Memory access</td>
<td rowspan=1 colspan=1>200 ns</td>
<td rowspan=1 colspan=1>200~800

conflicts add latency)</td>
</tr>
<tr><td rowspan=1 colspan=1>GPU Global Memory access</td>
<td rowspan=1 colspan=1>200 ns</td>
<td rowspan=1 colspan=1>200~800 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Launch CUDA kernel on GPU</td>
<td rowspan=1 colspan=1>10 μs</td>
<td rowspan=1 colspan=1>Host CPU instructs GPU to start kernel</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from NVLink GPU</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>~33GB/s on NVIDIA 40GB NVLink</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCI-Express x16

colspan=1>Branch mispredict</td>
<td rowspan=1 colspan=1>6 ns</td>
<td rowspan=1 colspan=1>15 ~ 20 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (unshared cache)</td>
<td rowspan=1 colspan=1>16 ns</td>
<td rowspan=1 colspan=1>42 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (shared in another core)</td>
<td rowspan=1 colspan=1>25 ns</td>
<td rowspan=1 colspan=1>65 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Mutex lock/unlock</td>
<td rowspan=1 colspan=1>25 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (modified in another core)</td>
<td rowspan=1 colspan=1>29 ns</td>
<td rowspan=1 colspan=1>75

colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCI-Express x16 link</td>
</tr>
</table>

rowspan=1 colspan=1>L3 cache hit (modified in another core)</td>
<td rowspan=1 colspan=1>29 ns</td>
<td rowspan=1 colspan=1>75 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (on a remote CPU socket)</td>
<td rowspan=1 colspan=1>40 ns</td>
<td rowspan=1 colspan=1>100 ~ 300 cycles (40 ~ 116 ns)</td>
</tr>
<tr><td rowspan=1 colspan=1>QPI hop to a another CPU (per hop)</td>
<td rowspan=1 colspan=1>40 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>64MB memory ref.

another CPU (per hop)</td>
<td rowspan=1 colspan=1>40 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>64MB memory ref. (local CPU)</td>
<td rowspan=1 colspan=1>46 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>64MB memory ref. (remote CPU)</td>
<td rowspan=1 colspan=1>70 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>256MB memory ref.

(local CPU)</td>
<td rowspan=1 colspan=1>75 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>Intel Optane random write</td>
<td rowspan=1 colspan=1>94 ns</td>
<td rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>256MB memory ref. (remote CPU)</td>
<td rowspan=1 colspan=1>120 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>Intel Optane random read</td>
<td rowspan=1 colspan=1>305 ns</td>
<td rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 100 Gbps

colspan=1>305 ns</td>
<td rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 100 Gbps HPC fabric</td>
<td rowspan=1 colspan=1>1 μs</td>
<td rowspan=1 colspan=1>MVAPICH2 over Intel Omni-Path</td>
</tr>
<tr><td rowspan=1 colspan=1>Compress 1KB with Google Snappy</td>
<td rowspan=1 colspan=1>3 μs</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 10 Gbps ethernet</td>
<td rowspan=1 colspan=1>10 μs</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Write 4KB randomly to NVMe SSD</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1

colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Write 4KB randomly to NVMe SSD</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>DC P3608 NVMe SSD (QOS 99% is 500μs)</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from NVLink GPU</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>~33GB/s on NVIDIA 40GB NVLink</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCIe 3.

rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCIe 3.0 x16 link</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 4KB randomly from NVMe SSD</td>
<td rowspan=1 colspan=1>120 μs</td>
<td rowspan=1 colspan=1>DC P3608 NVMe SSD (QOS 99%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from NVMe SSD</td>
<td rowspan=1 colspan=1>208 μs</td>
<td rowspan=1 colspan=1>~4.

8GB/s DC P3608 NVMe SSD</td>
</tr>
<tr><td rowspan=1 colspan=1>Write 4KB randomly to SATA SSD</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>DC S3510 SATA SSD (QOS 99.9%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 4KB randomly from SATA SSD</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>DC S3510 SATA SSD (QOS 99.9%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Round trip within same datacenter</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>One-way ping is ~250μs</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from SATA SSD</td>
<td rowspan=1 colspan=1>2 ms</td>
<td

ping is ~250μs</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from SATA SSD</td>
<td rowspan=1 colspan=1>2 ms</td>
<td rowspan=1 colspan=1>~550MB/s DC S3510 SATA SSD</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from disk</td>
<td rowspan=1 colspan=1>5 ms</td>
<td rowspan=1 colspan=1>~200MB/s server HDD</td>
</tr>
<tr><td rowspan=1 colspan=1>Random Disk Access (seek+rotation)</td>
<td rowspan=1 colspan=1>10 ms</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Send packet CA-&gt;Netherlands-&gt;CA</td>
<td rowspan=1 colspan=1>150 ms</td>
<td rowspan=1 colspan=1></td>
</tr>
</table>

<table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>L2 cache reference/hit</td>
<td rowspan=1 colspan=1>5 ns</td>
<td rowspan=1 colspan=1>12 ~ 17 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Branch mispredict</td>
<td rowspan=1 colspan=1>6 ns</td>
<td rowspan=1 colspan=1>15 ~ 20 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (unshared cache)</td>
<td rowspan=1 colspan=1>16 ns</td>
<td rowspan=1 colspan=1>42 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (shared in another core)</td>
<td rowspan=1 colspan=1>25 ns</td>
<td rowspan=1 colspan=1>65 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Mutex lock/unlock</td>
<td rowspan=1 colspan=1>25 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (modified in another

lock/unlock</td>
<td rowspan=1 colspan=1>25 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (modified in another core)</td>
<td rowspan=1 colspan=1>29 ns</td>
<td rowspan=1 colspan=1>75 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>L3 cache hit (on a remote CPU socket)</td>
<td rowspan=1 colspan=1>40 ns</td>
<td rowspan=1 colspan=1>100 ~ 300 cycles (40 ~ 116 ns)</td>
</tr>
<tr><td rowspan=1 colspan=1>QPI hop to a another CPU (per hop)</td>
<td rowspan=1 colspan=1>40 ns</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>64MB memory ref. (local CPU)</td>
<td rowspan=1 colspan=1>46 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>64MB memory ref.

(remote CPU)</td>
<td rowspan=1 colspan=1>70 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>256MB memory ref. (local CPU)</td>
<td rowspan=1 colspan=1>75 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>Intel Optane random write</td>
<td rowspan=1 colspan=1>94 ns</td>
<td rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>256MB memory ref. (remote CPU)</td>
<td rowspan=1 colspan=1>120 ns</td>
<td rowspan=1 colspan=1>TinyMemBench on Broadwell E5-2690v4</td>
</tr>
<tr><td rowspan=1 colspan=1>Intel Optane random read</td>
<td rowspan=1 colspan=1>305 ns</td>
<td rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 100 Gbps HPC fabric</td>
<td

rowspan=1 colspan=1>UCSD Non-Volatile Systems Lab</td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 100 Gbps HPC fabric</td>
<td rowspan=1 colspan=1>1 μs</td>
<td rowspan=1 colspan=1>MVAPICH2 over Intel Omni-Path</td>
</tr>
<tr><td rowspan=1 colspan=1>Compress 1KB with Google Snappy</td>
<td rowspan=1 colspan=1>3 μs</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Send 4KB over 10 Gbps ethernet</td>
<td rowspan=1 colspan=1>10 μs</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Write 4KB randomly to NVMe SSD</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>DC P3608 NVMe SSD (QOS 99% is 500μs)</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from NVLink GPU</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>~33GB/s on NVIDIA

rowspan=1 colspan=1>Transfer 1MB to/from NVLink GPU</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>~33GB/s on NVIDIA 40GB NVLink</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCIe 3.0 x16 link</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 4KB randomly from NVMe SSD</td>
<td rowspan=1 colspan=1>120 μs</td>
<td rowspan=1 colspan=1>DC P3608 NVMe SSD (QOS 99%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from NVMe SSD</td>
<td rowspan=1 colspan=1>208 μs</td>
<td rowspan=1 colspan=1>~4.

8GB/s DC P3608 NVMe SSD</td>
</tr>
<tr><td rowspan=1 colspan=1>Write 4KB randomly to SATA SSD</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>DC S3510 SATA SSD (QOS 99.9%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 4KB randomly from SATA SSD</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>DC S3510 SATA SSD (QOS 99.

9%)</td>
</tr>
<tr><td rowspan=1 colspan=1>Round trip within same datacenter</td>
<td rowspan=1 colspan=1>500 μs</td>
<td rowspan=1 colspan=1>One-way ping is ~250μs</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from SATA SSD</td>
<td rowspan=1 colspan=1>2 ms</td>
<td rowspan=1 colspan=1>~550MB/s DC S3510 SATA SSD</td>
</tr>
<tr><td rowspan=1 colspan=1>Read 1MB sequentially from disk</td>
<td rowspan=1 colspan=1>5 ms</td>
<td rowspan=1 colspan=1>~200MB/s server HDD</td>
</tr>
<tr><td rowspan=1 colspan=1>Random Disk Access (seek+rotation)</td>
<td rowspan=1 colspan=1>10 ms</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td rowspan=1 colspan=1>Send packet CA-&gt;Netherlands-&gt;CA</td>
<td rowspan=1 colspan=1>150 ms</td>
<td rowspan=1 colspan=1></td>
</tr>
</table>
表 12.4.1 – continued from previous page

<table><tr><td rowspan=1

4.1 – continued from previous page

<table><tr><td rowspan=1 colspan=1>Action</td>
<td rowspan=1 colspan=1>Time</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>GPU Shared Memory access</td>
<td rowspan=1 colspan=1>30 ns</td>
<td rowspan=1 colspan=1>30~90 cycles (bank conflicts add latency)</td>
</tr>
<tr><td rowspan=1 colspan=1>GPU Global Memory access</td>
<td rowspan=1 colspan=1>200 ns</td>
<td rowspan=1 colspan=1>200~800 cycles</td>
</tr>
<tr><td rowspan=1 colspan=1>Launch CUDA kernel on GPU</td>
<td rowspan=1 colspan=1>10 μs</td>
<td rowspan=1 colspan=1>Host CPU instructs GPU to start kernel</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from NVLink GPU</td>
<td rowspan=1 colspan=1>30 μs</td>
<td rowspan=1 colspan=1>~33GB/s on NVIDIA 40GB NVLink</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80

on NVIDIA 40GB NVLink</td>
</tr>
<tr><td rowspan=1 colspan=1>Transfer 1MB to/from PCI-E GPU</td>
<td rowspan=1 colspan=1>80 μs</td>
<td rowspan=1 colspan=1>~12GB/s on PCI-Express x16 link</td>
</tr>
</table>
表12.4.2: NVIDIA Tesla GPU的延迟.

---

## 第 545 页

小结

·设备有运行开销。因此，数据传输要争取量大次少而不是量少次多。这适用于RAM、固态驱动器、网络和GPU。

·矢量化是性能的关键。确保充分了解加速器的特定功能。例如，一些Intel XeonCPU特别适用于INT8操作，NVIDIA Volta GPU擅长FP16矩阵操作，NVIDIA Turing擅长FP16、INT8和INT4操作。

• 在训练过程中数据类型过小导致的数值溢出可能是个问题(在推断过程中则影响不大)。

·数据混叠现象会导致严重的性能退化。64位CPU应该按照64位边界进行内存对齐。在GPU上建议保持卷积大小对齐，例如：与张量核对齐。

·将算法与硬件相匹配(例如，内存占用和带宽)。将命中参数装入缓存后，可以实现很大数量级的加速比。

将命中参数装入缓存后，可以实现很大数量级的加速比。

·在验证实验结果之前，建议先在纸上勾勒出新算法的性能。关注的原因是数量级及以上的差异。

· 使用调试器跟踪调试寻找性能的瓶颈。

· 训练硬件和推断硬件在性能和价格方面有不同的优点。

练习

1. 编写C语言来测试访问对齐的内存和未对齐的内存之间的速度是否有任何差异。(提示：小心缓存影响。)

2. 测试按顺序访问或按给定步幅访问内存时的速度差异。

3. 如何测量CPU上的缓存大小?

4. 如何在多个内存通道中分配数据以获得最大带宽？如果有许多小的线程，会怎么布置?

4. 如何在多个内存通道中分配数据以获得最大带宽？如果有许多小的线程，会怎么布置?

5.一个企业级硬盘正在以10000转/分的速度旋转。在最坏的情况下，硬盘读取数据所需的最短时间是多少(假设磁头几乎是瞬间移动的)？为什么2.5英寸硬盘在商用服务器上越来越流行(相对于3.5英寸硬盘和5.25英寸硬盘)?

6. 假设HDD制造商将存储密度从每平方英寸1Tbit增加到每平方英寸5 Tbit。在一个2.5英寸的硬盘上，多少信息能够存储一个环中?内轨和外轨有区别吗?

7.

7. 从8位数据类型到16位数据类型，硅片的数量大约增加了四倍，为什么？为什么NVIDIA会在其图灵GPU中添加INT4运算？

8. 在内存中向前读比向后读快多少？该数字在不同的计算机和CPU供应商之间是否有所不同？为什么？编写C代码进行实验。

9. 磁盘的缓存大小能否测量？典型的硬盘是多少？固态驱动器需要缓存吗？

10. 测量通过以太网发送消息时的数据包开销。查找UDP和TCP/IP连接之间的差异。

11. 直接内存访问允许CPU以外的设备直接向内存写入(和读取)。为什么要这样？

12. 看看TuringT4GPU的性能数字。为什么从FP16到INT8和INT4的性能只翻倍？

---

## 第 546 页

13.一个网络包从旧金山到阿姆斯特丹的往返旅行需要多长时间？提示：可以假设距离为10000公里。Discussions165

12.5 多GPU训练

到目前为止，我们讨论了如何在CPU和GPU上高效地训练模型，同时在12.3节中展示了深度学习框架如何在CPU和GPU之间自动地并行化计算和通信，还在5.6节中展示了如何使用nvidia-smi命令列出计算机上所有可用的GPU。但是我们没有讨论如何真正实现深度学习训练的并行化。是否一种方法，以某种方式分割数据到多个设备上，并使其能够正常工作呢？本节将详细介绍如何从零开始并行地训练网络，这里需要运用小批量随机梯度下降算法(详见11.5节)。

5节)。后面我还讲介绍如何使用高级API并行训练网络（请参阅12.6节)。

12.5.1 问题拆分

我们从一个简单的计算机视觉问题和一个稍稍过时的网络开始。这个网络有多个卷积层和汇聚层，最后可能有几个全连接的层，看起来非常类似于LeNet (LeCun et al., 1998)或AlexNet (Krizhevsky et al., 2012)。假设我们有多个GPU(如果是桌面服务器则有2个，AWS g4dn.12xlarge上有4个，p3.16xlarge上有8个，p2.16xlarge上有16个)。我们希望以一种方式对训练进行拆分，为实现良好的加速比，还能同时受益于简单且可重复的设计选择。毕竟，多个GPU同时增加了内存和计算能力。简而言之，对于需要分类的小批量训练数据，我们有以下选择。

毕竟，多个GPU同时增加了内存和计算能力。简而言之，对于需要分类的小批量训练数据，我们有以下选择。

第一种方法，在多个GPU之间拆分网络。也就是说，每个GPU将流入特定层的数据作为输入，跨多个后续层对数据进行处理，然后将数据发送到下一个GPU。与单个GPU所能处理的数据相比，我们可以用更大的网络处理数据。此外，每个GPU占用的显存（memoryfootprint）可以得到很好的控制，虽然它只是整个网络显存的一小部分。

然而，GPU的接口之间需要的密集同步可能是很难办的，特别是层之间计算的工作负载不能正确匹配的时候还有层之间的接口需要大量的数据传输的时候（例如：激活值和梯度，数据量可能会超出GPU总线的带宽）。

此外，计算密集型操作的顺序对拆分来说也是非常重要的，这方面的最好研究可参见(Mirhoseini et al.,2017)，其本质仍然是一个困难的问题，目前还不清楚研究是否能在特定问题上实现良好的线性缩放。综上所述，除非存框架或操作系统本身支持将多个GPU连接在一起，否则不建议这种方法。

第二种方法，拆分层内的工作。例如，将问题分散到4个GPU，每个GPU生成16个通道的数据，而不是在单个GPU上计算64个通道。对于全连接的层，同样可以拆分输出单元的数量。图12.5.1描述了这种设计，其策略用于处理显存非常小（当时为2GB）的GPU。当通道或单元的数量不太小时，使计算性能有良好的提升。

当通道或单元的数量不太小时，使计算性能有良好的提升。此外，由于可用的显存呈线性扩展，多个GPU能够处理不断变大的网络。

165https://discuss.d21.ai/t/5717

---

## 第 547 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.5.1:由于GPU显存有限，原有AlexNet设计中的模型并行
Context: 12. 计算性能 然而，我们需要大量的同步或屏障操作(barrieroperation)，因为每一层都依赖于所有其他层的结果。此外，需要传输的数据量也可能比跨GPU拆分层时还要大。因此，基于带宽的成本和复杂性，我们同样不推荐这种方法。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.5.2:在多个GPU上并行化。从左到右：原始问题、网络并行、分层并行、数据并行
Context: 最后一种方法，跨多个GPU对数据进行拆分。这种方式下，所有GPU尽管有不同的观测结果，但是执行着相同类型的工作。在完成每个小批量数据的训练之后，梯度在GPU上聚合。

在完成每个小批量数据的训练之后，梯度在GPU上聚合。这种方法最简单，并可以应用于任何情况，同步只需要在每个小批量数据处理之后进行。也就是说，当其他梯度参数仍在计算时，完成计算的梯度参数就可以开始交换。而且，GPU的数量越多，小批量包含的数据量就越大，从而就能提高训练效率。但是，添加更多的GPU并不能让我们训练更大的模型。 图12.5.2中比较了多个GPU上不同的并行方式。

但是，添加更多的GPU并不能让我们训练更大的模型。 图12.5.2中比较了多个GPU上不同的并行方式。总体而言，只要GPU的显存足够大，数据并行是最方便的。有关分布式训练分区的详细描述，请参见(Lietal.,2014)。在深度学习的早期，GPU的显存曾经是一个棘手的问题，然而如今除了非常特殊的情况，这个问题已经解决。下面我们将重点讨论数据并行性。

图12.5.1:由于GPU显存有限，原有AlexNet设计中的模型并行

然而，我们需要大量的同步或屏障操作(barrieroperation)，因为每一层都依赖于所有其他层的结果。此外，需要传输的数据量也可能比跨GPU拆分层时还要大。因此，基于带宽的成本和复杂性，我们同样不推荐这种方法。

最后一种方法，跨多个GPU对数据进行拆分。这种方式下，所有GPU尽管有不同的观测结果，但是执行着相同类型的工作。在完成每个小批量数据的训练之后，梯度在GPU上聚合。这种方法最简单，并可以应用于任何情况，同步只需要在每个小批量数据处理之后进行。也就是说，当其他梯度参数仍在计算时，完成计算的梯度参数就可以开始交换。

也就是说，当其他梯度参数仍在计算时，完成计算的梯度参数就可以开始交换。而且，GPU的数量越多，小批量包含的数据量就越大，从而就能提高训练效率。但是，添加更多的GPU并不能让我们训练更大的模型。

图12.5.2:在多个GPU上并行化。从左到右：原始问题、网络并行、分层并行、数据并行

图12.5.2中比较了多个GPU上不同的并行方式。总体而言，只要GPU的显存足够大，数据并行是最方便的。有关分布式训练分区的详细描述，请参见(Lietal.,2014)。在深度学习的早期，GPU的显存曾经是一个棘手的问题，然而如今除了非常特殊的情况，这个问题已经解决。下面我们将重点讨论数据并行性。

---

## 第 548 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.5.3:利用两个GPU上的数据，并行计算小批量随机梯度下降
Context: 假设一台机器有k个GPU。给定需要训练的模型，虽然每个GPU上的参数值都是相同且同步的，但是每个GPU都将独立地维护一组完整的模型参数。例如，图12.5.3演示了在k=2时基于数据并行方法训练模型。 一般来说，k个GPU并行训练过程如下：

12.5.2 数据并行性

假设一台机器有k个GPU。给定需要训练的模型，虽然每个GPU上的参数值都是相同且同步的，但是每个GPU都将独立地维护一组完整的模型参数。例如，图12.5.3演示了在k=2时基于数据并行方法训练模型。

图12.5.

例如，图12.5.3演示了在k=2时基于数据并行方法训练模型。

图12.5.3:利用两个GPU上的数据，并行计算小批量随机梯度下降

一般来说，k个GPU并行训练过程如下：

·在任何一次训练迭代中，给定的随机的小批量样本都将被分成k个部分，并均匀地分配到GPU上；

· 每个GPU根据分配给它的小批量子集，计算模型参数的损失和梯度；

·将k个GPU中的局部梯度聚合，以获得当前小批量的随机梯度；

· 聚合梯度被重新分发到每个GPU中；

· 每个GPU使用这个小批量随机梯度，来更新它所维护的完整的模型参数集。

在实践中请注意，当在k个GPU上训练时，需要扩大小批量的大小为k的倍数，这样每个GPU都有相同的工作量，就像只在单个GPU上训练一样。因此，在16-GPU服务器上可以显著地增加小批量数据量的大小，同时可能还需要相应地提高学习率。还请注意，7.5节中的批量规范化也需要调整，例如，为每个GPU保留单独的批量规范化参数。

下面我们将使用一个简单网络来演示多GPU训练。

---

## 第 549 页

12.5.3 简单网络

我们使用6.6节中介绍的（稍加修改的）LeNet，从零开始定义它，从而详细说明参数交换和同步。



12.5.4 数据同步

对于高效的多GPU训练，我们需要两个基本操作。首先，我们需要向多个设备分发参数并附加梯度(get\_params）。如果没有参数，就不可能在GPU上评估网络。第二，需要跨多个设备对参数求和，也就是说，需要一个allreduce函数。



(continues on next page)

---

## 第 550 页

(continued from previous page)



通过将模型参数复制到一个GPU。





由于还没有进行任何计算，因此权重参数的梯度仍然为零。假设现在有一个向量分布在多个GPU上，下面的allreduce函数将所有向量相加，并将结果广播给所有GPU。请注意，我们需要将数据复制到累积结果的设备，才能使函数正常工作。



通过在不同设备上创建具有不同值的向量并聚合它们。

---

## 第 551 页

12.5.5 数据分发

我们需要一个简单的工具函数，将一个小批量数据均匀地分布在多个GPU上。例如，有两个GPU时，我们希望每个GPU可以复制一半的数据。因为深度学习框架的内置函数编写代码更方便、更简洁，所以在4×5矩阵上使用它进行尝试。





为了方便以后复用，我们定义了可以同时拆分数据和标签的split\_batch函数。



12.5.6 训练

现在我们可以在一个小批量上实现多GPU训练。在多个GPU之间同步数据将使用刚才讨论的辅助函数allreduce和split\_and\_1oad。我们不需要编写任何特定的代码来实现并行性。因为计算图在小批量内的设备之间没有任何依赖关系，因此它是“自动地”并行执行。



(continues on next page)

---

## 第 552 页

(continued from previous page)



现在，我们可以定义训练函数。与前几章中略有不同：训练函数需要分配GPU并将所有模型参数复制到所有设备。显然，每个小批量都是使用train\_batch函数来处理多个GPU。我们只在一个GPU上计算模型的精确度，而让其他GPU保持空闲，尽管这是相对低效的，但是使用方便且代码简洁。



让我们看看在单个GPU上运行效果得有多好。首先使用的批量大小是256，学习率是0.2。

---

## 第 553 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 测试精度：0.83，3.6秒/轮，在[device(type='cuda'，index=0)，device(type='cuda'，index=1)] 小结

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part04_9c2f99deaf2670b4643bb210f5544da939d13d726835ef88fe5cbe34bc32d6d2.jpg

Line plot titled only by axis labels: y-axis “test acc” (ticks 0.2, 0.4, 0.6, 0.8) and x-axis “epoch” (ticks 2, 4, 6, 8, 10). A single blue line shows test accuracy increasing rapidly from about 0.10 at epoch 1 to about 0.62 at epoch 2 and about 0.75 at epoch 3. It dips slightly to about 0.73 at epoch 4, rises to about 0.80 at epoch 5, dips slightly near 0.79 at epoch 6, then gradually increases to about 0.83 by epoch 10. Gray gridlines are present; there is no legend or chart title. The plot illustrates model evaluation over training epochs, indicating fast initial improvement followed by plateauing with minor fluctuations.

[图像描述] part04_c5506931c3ad61518b8ce58cdfe63295c4271c68d095b27f53e59d0e35c4e53d.jpg

Line chart labeled “test acc” on the y-axis and “epoch” on the x-axis, with gridlines. Y-axis ticks: 0.2, 0.4, 0.6, 0.8; x-axis ticks: 2, 4, 6, 8, 10. A single blue line tracks test accuracy over epochs: it starts near 0.10 at epoch 1, rises sharply to about 0.62 at epoch 2 and ~0.74 at epoch 3, then gradually climbs to ~0.80 by epoch 5. It dips near epoch 6 (~0.78), recovers to ~0.82 around epochs 7–8, dips again near epoch 9 (~0.77), and ends near ~0.84 at epoch 10. The chart illustrates a machine-learning model’s test accuracy improving rapidly early in training and then largely plateauing with minor fluctuations. No title or legend is visible.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 测试精度：0.84，2.7秒/轮，在[device(type='cuda'，index=0)] 保持批量大小和学习率不变，并增加为2个GPU，我们可以看到测试精度与之前的实验基本相同。不同的GPU个数在算法寻优方面是相同的。不幸的是，这里没有任何有意义的加速：模型实在太小了；而且数据集也太小了。在这个数据集中，我们实现的多GPU训练的简单方法受到了巨大的Python开销的影响。在未来，我们将遇到更复杂的模型和更复杂的并行化方法。尽管如此，让我们看看Fashion-MNIST数据集上会发生什么。

测试精度：0.84，2.7秒/轮，在[device(type='cuda'，index=0)]



保持批量大小和学习率不变，并增加为2个GPU，我们可以看到测试精度与之前的实验基本相同。不同的GPU个数在算法寻优方面是相同的。不幸的是，这里没有任何有意义的加速：模型实在太小了；而且数据集也太小了。在这个数据集中，我们实现的多GPU训练的简单方法受到了巨大的Python开销的影响。在未来，我们将遇到更复杂的模型和更复杂的并行化方法。尽管如此，让我们看看Fashion-MNIST数据集上会发生什么。

train(num\_gpus=2, batch\_size=256, 1r=0.2)

测试精度：0.83，3.6秒/轮，在[device(type='cuda'，index=0)，device(type='cuda'，index=1)]

小结

·有多种方法可以在多个GPU上拆分深度网络的训练。拆分可以在层之间、跨层或跨数据上实现。前两者需要对数据传输过程进行严格编排，而最后一种则是最简单的策略。

·数据并行训练本身是不复杂的，它通过增加有效的小批量数据量的大小提高了训练效率。

•在数据并行中，数据需要跨多个GPU拆分，其中每个GPU执行自己的前向传播和反向传播，随后所有的梯度被聚合为一，之后聚合结果向所有的GPU广播。

---

## 第 554 页

· 小批量数据量更大时，学习率也需要稍微提高一些。

练习

1. 在k个GPU上进行训练时，将批量大小从b更改为k·b，即按GPU的数量进行扩展。

2. 比较不同学习率时模型的精确度，随着GPU数量的增加学习率应该如何扩展?

3. 实现一个更高效的allreduce函数用于在不同的GPU上聚合不同的参数？为什么这样的效率更高?

4. 实现模型在多GPU下测试精度的计算。



12.6 多GPU的简洁实现

每个新模型的并行计算都从零开始实现是无趣的。此外，优化同步工具以获得高性能也是有好处的。下面我们将展示如何使用深度学习框架的高级API来实现这一点。数学和算法与12.5节中的相同。本节的代码至少需要两个GPU来运行。

12.6.1 简单网络

让我们使用一个比12.5节的LeNet更有意义的网络，它依然能够容易地和快速地训练。我们选择的是(He etal.,2016)中的ResNet-18。因为输入的图像很小，所以稍微修改了一下。与7.6节的区别在于，我们在开始时使用了更小的卷积核、步长和填充，而且删除了最大汇聚层。



(continues on next page)

166https://discuss.d21.ai/t/2800

---

## 第 555 页

(continued from previous page)



12.6.2 网络初始化

我们将在训练回路中初始化网络。请参见4.8节复习初始化方法。



12.6.3 训练

如前所述，用于训练的代码需要执行几个基本功能才能实现高效并行：

· 需要在所有设备上初始化网络参数;

• 在数据集上迭代时，要将小批量数据分配到所有设备上；

· 跨设备并行计算损失及其梯度；

·聚合梯度，并相应地更新参数。

最后，并行地计算精确度和发布网络的最终性能。除了需要拆分和聚合数据外，训练代码与前几章的实现非常相似。

---

## 第 556 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 538

[图像描述] part04_d8d50425a11688c5c0f7f826a8cdca5d34783234d016dc9c11abd2dafbf3e2e9.jpg

A line chart titled by its axis labels only: **“test acc”** on the y-axis and **“epoch”** on the x-axis. The y-axis grid labels are **0.80**, **0.85**, and **0.90**; the x-axis tick labels are **2, 4, 6, 8, 10**. A single blue line plots test accuracy over 10 epochs. It starts near 0.833, dips to its lowest value near epoch 2 (about 0.786), then rises sharply to about 0.905 at epoch 3. It falls to about 0.881 at epochs 4–5, rises to about 0.912 at epochs 6–7, dips to about 0.887 at epoch 8, and then increases to about 0.920 at epoch 9 and about 0.925 at epoch 10. The chart illustrates model test accuracy varying across training epochs, with an early dip followed by generally higher accuracy and the final epoch showing the highest plotted value. No legend or title is visible.

接下来看看这在实践中是如何运作的。我们先在单个GPU上训练网络进行预热。

---

## 第 557 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 测试精度： 0.67，7.4秒/轮，在[device(type='cuda'， index=0)， device(type='cuda'，index=1)] 小结

[图像描述] part04_edf586c859d3a826dfedf5da8f2fe66b5346fb9813c31708e200cb4e8fa2582f.jpg

This is a line graph titled only by its axis labels: the y-axis is labeled **“test acc”** (test accuracy, ranging from about 0.4 to 0.9), and the x-axis is labeled **“epoch”** (ticks at 2, 4, 6, 8, 10). A single blue curve shows test accuracy across training epochs. It rises steeply from about **0.38 at epoch 1** to roughly **0.7 at epoch 3**, then more gradually to a peak near **0.89 at epoch 7**. After that, accuracy drops sharply to about **0.75 at epoch 8**, rebounds to about **0.84 at epoch 9**, and falls again to about **0.68 at epoch 10**. A light gray grid aids reading. Technically, the plot illustrates a model’s test-accuracy learning curve over epochs, with the post-peak volatility suggesting possible overfitting or unstable validation performance. No legend or title is visible.

接下来我们使用2个GPU进行训练。与12.5节中评估的LeNet相比，ResNet-18的模型要复杂得多。这就是显示并行化优势的地方，计算所需时间明显大于同步参数需要的时间。因为并行化开销的相关性较小，因此这种操作提高了模型的可伸缩性。



测试精度： 0.67，7.4秒/轮，在[device(type='cuda'， index=0)， device(type='cuda'，index=1)]

测试精度： 0.67，7.4秒/轮，在[device(type='cuda'， index=0)， device(type='cuda'，index=1)]



小结

· 神经网络可以在（可找到数据的）单GPU上进行自动评估。

· 每台设备上的网络需要先初始化，然后再尝试访问该设备上的参数，否则会遇到错误。

·优化算法在多个GPU上自动聚合。

练习

1. 本节使用ResNet-18，请尝试不同的迭代周期数、批量大小和学习率，以及使用更多的GPU进行计算。如果使用16个GPU（例如，在AWSp2.16xlarge实例上）尝试此操作，会发生什么？

2. 有时候不同的设备提供了不同的计算能力，我们可以同时使用GPU和CPU，那应该如何分配工作？为什么？



167 https://discuss.d21.ai/t/2803

---

## 第 558 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.1:左图是单GPU训练；右图是多GPU训练的一个变体：（1）计算损失和梯度，（2）所有梯度聚合在一个GPU上，（3）发生参数更新，并将参数重新广播给所有GPU
Context: 让我们回顾一下在分布式架构中数据并行的训练方法，因为在实践中它的实现相对简单，因此本节将排除其他内容只对其进行介绍。

由于当今的GPU拥有大量的显存，因此在实际场景中（不包括图深度学习）只有数据并行这种并行训练策略值得推荐。图图12.7.1描述了在12.5节中实现的数据并行的变体。其中的关键是梯度的聚合需要在单个GPU（GPU0）上完成，然后再将更新后的参数广播给所有GPU。 540

12.7 参数服务器

当我们从一个GPU迁移到多个GPU时，以及再迁移到包含多个GPU的多个服务器时（可能所有服务器的分布跨越了多个机架和多个网络交换机)，分布式并行训练算法也需要变得更加复杂。通过细节可以知道，一方面是不同的互连方式的带宽存在极大的区别（例如，NVLink可以通过设置实现跨6条链路的高达100GB/s的带宽，16通道的PCIe4.0提供32GB/s的带宽，而即使是高速100GbE以太网也只能提供大约10GB/s的带宽)；另一方面是期望开发者既能完成统计学习建模还精通系统和网络也是不切实际的。

参数服务器的核心思想首先是由(Smola and Narayanamurthy, 2010)在分布式隐变量模型的背景下引入的。然后，在(Ahmed et al.,

2010)在分布式隐变量模型的背景下引入的。然后，在(Ahmed et al., 2012)中描述了Push和Pull的语义，又在(Li et al., 2014)中描述了系统和开源库。下面，我们将介绍用于提高计算效率的组件。

12.7.1 数据并行训练

让我们回顾一下在分布式架构中数据并行的训练方法，因为在实践中它的实现相对简单，因此本节将排除其他内容只对其进行介绍。由于当今的GPU拥有大量的显存，因此在实际场景中（不包括图深度学习）只有数据并行这种并行训练策略值得推荐。图图12.7.1描述了在12.5节中实现的数据并行的变体。其中的关键是梯度的聚合需要在单个GPU（GPU0）上完成，然后再将更新后的参数广播给所有GPU。

图12.7.

其中的关键是梯度的聚合需要在单个GPU（GPU0）上完成，然后再将更新后的参数广播给所有GPU。

图12.7.1:左图是单GPU训练；右图是多GPU训练的一个变体：（1）计算损失和梯度，（2）所有梯度聚合在一个GPU上，（3）发生参数更新，并将参数重新广播给所有GPU

---

## 第 559 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.2:一个4路GPU服务器
Context: 这样的推断似乎是轻率和武断的，毕竟数学应该是逻辑自洽的。但是，我们处理的是如12.4节中所述的真实的物理硬件，其中不同的总线具有不同的带宽。考虑一个如12.4节中所述的真实的4路GPU服务器。如果它的连接是特别完整的，那么可能拥有一个100GbE的网卡。

考虑一个如12.4节中所述的真实的4路GPU服务器。如果它的连接是特别完整的，那么可能拥有一个100GbE的网卡。更有代表性的数字是1-10GbE范围内，其有效带宽为100MB/s到1GB/s。因为CPU的PCIe通道太少(例如，消费级的IntelCPU有24个通道)，所以无法直接与所有的GPU相连接，因此需要multiplexer168。CPU在16xGen3链路上的带宽为16GB/s，这也是每个GPU连接到交换机的速度，这意味着GPU设备之间的通信更有效。 为了便于讨论，我们假设所有梯度共需160MB。

为了便于讨论，我们假设所有梯度共需160MB。在这种情况下，将其中3个GPU的梯度发送到第4个GPU上需要30毫秒(每次传输需要10毫秒=160MB/16GB/s)。再加上30毫秒将权重向量传输回来，得到的结果是总共需要60毫秒。如果将所有的数据发送到CPU，总共需要80毫秒，其中将有40毫秒的惩罚，因为4个GPU每个都需要将数据发送到CPU。最后，假设能够将梯度分为4个部分，每个部分为40

回顾来看，选择GPU0进行聚合似乎是个很随便的决定，当然也可以选择CPU上聚合，事实上只要优化算法支持，在实际操作中甚至可以在某个GPU上聚合其中一些参数，而在另一个GPU上聚合另一些参数。例如，如果有四个与参数向量相关的梯度 $\mathbf { \dot { g } } _ { 1 } , \dots , \mathbf { g } _ { 4 }$ ，还可以一个GPU对一个 $\mathbf { g } _ { i } ( i = 1 , \ldots , 4 )$ 地进行梯度聚合。

这样的推断似乎是轻率和武断的，毕竟数学应该是逻辑自洽的。但是，我们处理的是如12.4节中所述的真实的物理硬件，其中不同的总线具有不同的带宽。考虑一个如12.4节中所述的真实的4路GPU服务器。

考虑一个如12.4节中所述的真实的4路GPU服务器。如果它的连接是特别完整的，那么可能拥有一个100GbE的网卡。更有代表性的数字是1-10GbE范围内，其有效带宽为100MB/s到1GB/s。因为CPU的PCIe通道太少(例如，消费级的IntelCPU有24个通道)，所以无法直接与所有的GPU相连接，因此需要multiplexer168。CPU在16xGen3链路上的带宽为16GB/s，这也是每个GPU连接到交换机的速度，这意味着GPU设备之间的通信更有效。

图12.7.2:一个4路GPU服务器

为了便于讨论，我们假设所有梯度共需160MB。在这种情况下，将其中3个GPU的梯度发送到第4个GPU上需要30毫秒(每次传输需要10毫秒=160MB/16GB/s)。再加上30毫秒将权重向量传输回来，得到的结果是总共需要60毫秒。

再加上30毫秒将权重向量传输回来，得到的结果是总共需要60毫秒。如果将所有的数据发送到CPU，总共需要80毫秒，其中将有40毫秒的惩罚，因为4个GPU每个都需要将数据发送到CPU。最后，假设能够将梯度分为4个部分，每个部分为40MB，现在可以在不同的GPU上同时聚合每个部分。因为PCIe交换机在所有链路之间提供全带宽操作，所以传输需要2.5×3=7.5毫秒，而不是30毫秒，因此同步操作总共需要15毫秒。简而言之，一样的参数同步操作基于不同的策略时间可能在15毫秒到80毫秒之间。图12.7.3描述了交换参数的不同策略。

168 https://www.broadcom.com/products/pcie-switches-bridges/pcie-switches

---

## 第 560 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.3: 参数同步策略
Context: 541 请注意，我们还可以使用另一个工具来改善性能：在深度网络中，从顶部到底部计算所有梯度需要一些时间，因此即使还在忙着为某些参数计算梯度时，就可以开始为准备好的参数同步梯度了。想了解详细信息可以参见 (Sergeev and Del Balso, 2018)，想知道如何操作可参考Horovod169。

图12.7.3: 参数同步策略

请注意，我们还可以使用另一个工具来改善性能：在深度网络中，从顶部到底部计算所有梯度需要一些时间，因此即使还在忙着为某些参数计算梯度时，就可以开始为准备好的参数同步梯度了。想了解详细信息可以参见 (Sergeev and Del Balso, 2018)，想知道如何操作可参考Horovod169。

12.7.2 环同步(Ring Synchronization)

当谈及现代深度学习硬件的同步问题时，我们经常会遇到大量的定制的网络连接。例如，AWSp3.16xlarge和NVIDIA DGX-2实例中的连接都使用了图12.7.4中的结构。每个GPU通过PCIe链路连接到主机CPU，该链路最多只能以16GB/s的速度运行。此外，每个GPU还具有6个NVLink连接，每个NVLink连接都能够以300Gbit/s进行双向传输。

此外，每个GPU还具有6个NVLink连接，每个NVLink连接都能够以300Gbit/s进行双向传输。这相当于每个链路每个方向约 $1 3 0 0 \div 8 \div 2 \approx 1 8 \mathrm { G B } / \mathrm { s } _ { \circ }$ 简言之，聚合的NVLink带宽明显高于PCIe带宽，问题是如何有效地使用它。

169 https://github.com/horovod/horovod

---

## 第 561 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.4:在8台V100 GPU服务器上连接NVLink（图片由英伟达提供)
Context: 12.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.4:在8台V100 GPU服务器上连接NVLink（图片由英伟达提供)
Context: 12. 计算性能 (Wang et al., 2018)的研究结果表明最优的同步策略是将网络分解成两个环，并基于两个环直接同步数据。图12.7.5描述了网络可以分解为一个具有双NVLink带宽的环（1-2-3-4-5-6-7-8-1）和一个具有常规带宽的环(1-4-6-3-5-8-2-7-1)。在这种情况下，设计一个高效的同步协议是非常重要的。

图12.7.4:在8台V100 GPU服务器上连接NVLink（图片由英伟达提供)

(Wang et al., 2018)的研究结果表明最优的同步策略是将网络分解成两个环，并基于两个环直接同步数据。图12.7.5描述了网络可以分解为一个具有双NVLink带宽的环（1-2-3-4-5-6-7-8-1）和一个具有常规带宽的环(1-4-6-3-5-8-2-7-1)。在这种情况下，设计一个高效的同步协议是非常重要的。

---

## 第 562 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.5: 将NVLink网络分解为两个环。
Context: 543 考虑下面的思维试验：给定由n个计算节点（或GPU）组成的一个环，梯度可以从第一个节点发送到第二个节点，在第二个结点将本地的梯度与传送的梯度相加并发送到第三个节点，依此类推。在n-1步之后，可以在最后访问的节点中找到聚合梯度。也就是说，聚合梯度的时间随节点数线性增长。

也就是说，聚合梯度的时间随节点数线性增长。但如果照此操作，算法是相当低效的。归根结底，在任何时候都只有一个节点在通信。如果我们将梯度分为n个块，并从节点开始同步块i，会怎么样？因为每个块的大小是1/n，所以总时间现在是 $( n - 1 ) / n \approx 1 _ { \updownarrow }$ 换句话说，当我们增大环的大小时，聚合梯度所花费的时间不会增加。这是一个相当惊人的结果。图12.7.6说明了n=4个节点上的步骤顺序。

图12.7.5: 将NVLink网络分解为两个环。

考虑下面的思维试验：给定由n个计算节点（或GPU）组成的一个环，梯度可以从第一个节点发送到第二个节点，在第二个结点将本地的梯度与传送的梯度相加并发送到第三个节点，依此类推。在n-1步之后，可以在最后访问的节点中找到聚合梯度。也就是说，聚合梯度的时间随节点数线性增长。但如果照此操作，算法是相当低效的。归根结底，在任何时候都只有一个节点在通信。如果我们将梯度分为n个块，并从节点开始同步块i，会怎么样？因为每个块的大小是1/n，所以总时间现在是 $( n - 1 ) / n \approx 1 _ { \updownarrow }$ 换句话说，当我们增大环的大小时，聚合梯度所花费的时间不会增加。

这是一个相当惊人的结果。图12.7.6说明了n=4个节点上的步骤顺序。

---

## 第 563 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.6:跨4个节点的环同步。每个节点开始向其左邻居发送部分梯度，直到在其右邻居中找到聚合的梯度
Context: 12.

计算性能 如果我们使用相同的例子，跨8个V100GPU同步160MB，我们得到的结果大约是2×160MB÷(3×18GB/s)≈6ms。这比使用PCIe总线要好，即使我们现在使用的是8个GPU。请注意，这些数字在实践中通常会差一些，因为深度学习框架无法将通信组合成大的突发传输。

图12.7.6:跨4个节点的环同步。每个节点开始向其左邻居发送部分梯度，直到在其右邻居中找到聚合的梯度

如果我们使用相同的例子，跨8个V100GPU同步160MB，我们得到的结果大约是2×160MB÷(3×18GB/s)≈6ms。这比使用PCIe总线要好，即使我们现在使用的是8个GPU。请注意，这些数字在实践中通常会差一些，因为深度学习框架无法将通信组合成大的突发传输。

注意到有一种常见的误解认为环同步与其他同步算法在本质上是不同的，实际上与简单的树算法相比其唯一的区别是同步路径稍微精细一些。

12.7.

12.7.3 多机训练

新的挑战出现在多台机器上进行分布式训练：我们需要服务器之间相互通信，而这些服务器又只通过相对较低的带宽结构连接，在某些情况下这种连接的速度可能会慢一个数量级，因此跨设备同步是个棘手的问题。毕竟，在不同机器上运行训练代码的速度会有细微的差别，因此如果想使用分布式优化的同步算法就需要同步（synchronize）这些机器。图12.7.7说明了分布式并行训练是如何发生的。

1. 在每台机器上读取一组（不同的）批量数据，在多个GPU之间分割数据并传输到GPU的显存中。基于每个GPU上的批量数据分别计算预测和梯度。

2.

来自一台机器上的所有的本地GPU的梯度聚合在一个GPU上（或者在不同的GPU上聚合梯度的某些部分)。

3. 每台机器的梯度被发送到其本地CPU中。

4. 所有的CPU将梯度发送到中央参数服务器中，由该服务器聚合所有梯度。

5. 然后使用聚合后的梯度来更新参数，并将更新后的参数广播回各个CPU中。

---

## 第 564 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.7: 多机多GPU分布式并行训练
Context: 7. 所有GPU上的参数更新完成。 以上这些操作似乎都相当简单，而且事实上它们可以在一台机器内高效地执行，但是当我们考虑多台机器时，就会发现中央的参数服务器成为了瓶颈。毕竟，每个服务器的带宽是有限的，因此对m个工作节点来说，将所有梯度发送到服务器所需的时间是 $\mathbf { \mathcal { O } } ( m )$ 。

我们也可以通过将参数服务器数量增加到n来突破这一障碍。此时，每个服务器只需要存储 $\mathcal { O } ( 1 / n )$ 个参数，因此更新和优化的总时间变为 $\mathcal { O } ( m / n )$ 。这两个数字的匹配会产生稳定的伸缩性，而不用在乎我们需要处理多少工作节点。在实际应用中，我们使用同一台机器既作为工作节点还作为服务器。设计说明请参考图12.7.8（技术细节请参考 $( \mathrm { L i } e t a l . , 2 0 1 4 ) )$ 。特别是，确保多台机器只在没有不合理延迟的情况下工作是相当困难的。

6. 更新后的参数信息发送到本地一个（或多个） $\mathrm { G P U ^ { \mathrm { r } } }$ 中。

7. 所有GPU上的参数更新完成。

图12.7.7: 多机多GPU分布式并行训练

以上这些操作似乎都相当简单，而且事实上它们可以在一台机器内高效地执行，但是当我们考虑多台机器时，就会发现中央的参数服务器成为了瓶颈。毕竟，每个服务器的带宽是有限的，因此对m个工作节点来说，将所有梯度发送到服务器所需的时间是 $\mathbf { \mathcal { O } } ( m )$ 。我们也可以通过将参数服务器数量增加到n来突破这一障碍。此时，每个服务器只需要存储 $\mathcal { O } ( 1 / n )$ 个参数，因此更新和优化的总时间变为 $\mathcal { O } ( m / n )$ 。

这两个数字的匹配会产生稳定的伸缩性，而不用在乎我们需要处理多少工作节点。在实际应用中，我们使用同一台机器既作为工作节点还作为服务器。设计说明请参考图12.7.8（技术细节请参考 $( \mathrm { L i } e t a l . , 2 0 1 4 ) )$ 。特别是，确保多台机器只在没有不合理延迟的情况下工作是相当困难的。

---

## 第 565 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 单参数服务器
Context: 12. 计算性能

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图12.7.8：上图：单参数服务器是一个瓶颈，因为它的带宽是有限的；下图：多参数服务器使用聚合带宽存储部分参数
Context: 12.7.4 键值存储

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g } _ { i } = \sum _ { k \in \mathrm { w o r k e r s } } \sum _ { j \in \mathrm { G P U s } } \mathbf { g } _ { i j k } ,\tag{12.7.1}
$$

单参数服务器

图12.7.8：上图：单参数服务器是一个瓶颈，因为它的带宽是有限的；下图：多参数服务器使用聚合带宽存储部分参数

12.7.4 键值存储

在实践中，实现分布式多GPU训练所需要的步骤绝非易事。这就是公共抽象值得使用的原因，公共抽象即重新定义具有更新语义的键一值存储（key-value store）的抽象。

在许多工作节点和许多GPU中，梯度i的计算可以定义为

$$
\mathbf { g } _ { i } = \sum _ { k \in \mathrm { w o r k e r s } } \sum _ { j \in \mathrm { G P U s } } \mathbf { g } _ { i j k } ,\tag{12.7.1}
$$

其中 $\mathbf { \ g } _ { i j k }$ 是在工作节点k的 $| \mathrm { G P U } j \rrangle$ 上拆分的梯度i的一部分。

这个运算的关键在于它是一个交换归约（commu-tativereduction)，也就是说，它把许多向量变换成一个向量，而运算顺序在完成向量变换时并不重要。这对实现我们的目标来说是非常好的，因为不需要为何时接收哪个梯度进行细粒度的控制。此外，请注意，这个操作在不同的i之间是独立的。

这就允许我们定义下面两个操作：push（用于累积梯度）和pull（用于取得聚合梯度)。因为我们有很多层，也就有很多不同的梯度集合，因此需要用一个键i来对梯度建索引。这个与Dynamo (DeCandia et al., 2007)中引入的键一值存储之间存在相似性并非巧合。它们两个定义都拥有许多相似的性质，特别是在多个服务器之间分发参数时。

它们两个定义都拥有许多相似的性质，特别是在多个服务器之间分发参数时。

键一值存储的push与pull操作描述如下：

---

## 第 566 页

·push（key，value）将特定的梯度值从工作节点发送到公共存储，在那里通过某种方式（例如，相加）来聚合值;

·pull（key，value）从公共存储中取得某种方式（例如，组合来自所有工作节点的梯度）的聚合值。通过将同步的所有复杂性隐藏在一个简单的push和pull操作背后，我们可以将统计建模人员（他们希望能够用简单的术语表达优化）和系统工程师（他们需要处理分布式同步中固有的复杂性）的关注点解耦。

小结

·同步需要高度适应特定的网络基础设施和服务器内的连接，这种适应会严重影响同步所需的时间。

·环同步对于p3和DGX-2服务器是最佳的，而对于其他服务器则未必。

· 当添加多个参数服务器以增加带宽时，分层同步策略可以工作的很好。

练习

1.

请尝试进一步提高环同步的性能吗。(提示：可以双向发送消息。）

2. 在计算仍在进行中，可否允许执行异步通信？它将如何影响性能？

3. 怎样处理在长时间运行的计算过程中丢失了一台服务器这种问题？尝试设计一种容错机制来避免重启计算这种解决方案?

Discussions¹70

170 https://discuss.d21.ai/t/5774

---

## 第 567 页

计算机视觉

近年来，深度学习一直是提高计算机视觉系统性能的变革力量。无论是医疗诊断、自动驾驶，还是智能滤波器、摄像头监控，许多计算机视觉领域的应用都与我们当前和未来的生活密切相关。可以说，最先进的计算机视觉应用与深度学习儿乎是不可分割的。有鉴于此，本章将重点介绍计算机视觉领域，并探讨最近在学术界和行业中具有影响力的方法和应用。

在6节和7节中，我们研究了计算机视觉中常用的各种卷积神经网络，并将它们应用到简单的图像分类任务中。本章开头，我们将介绍两种可以改进模型泛化的方法，即图像增广和微调，并将它们应用于图像分类。

本章开头，我们将介绍两种可以改进模型泛化的方法，即图像增广和微调，并将它们应用于图像分类。由于深度神经网络可以有效地表示多个层次的图像，因此这种分层表示已成功用于各种计算机视觉任务，例如目标检测（object detection)、语义分割(semantic segmentation）和样式迁移(style transfer)。秉承计算机视觉中利用分层表示的关键思想，我们将从物体检测的主要组件和技术开始，继而展示如何使用完全卷积网络对图像进行语义分割，然后我们将解释如何使用样式迁移技术来生成像本书封面一样的图像。最后在结束本章时，我们将本章和前几章的知识应用于两个流行的计算机视觉基准数据集。

13.1 图像增广

7.1节提到过大型数据集是成功应用深度神经网络的先决条件。

13.1 图像增广

7.1节提到过大型数据集是成功应用深度神经网络的先决条件。图像增广在对训练图像进行一系列的随机变化之后，生成相似但不同的训练样本，从而扩大了训练集的规模。此外，应用图像增广的原因是，随机改变训练样本可以减少模型对某些属性的依赖，从而提高模型的泛化能力。例如，我们可以以不同的方式裁剪图像，使感兴趣的对象出现在不同的位置，减少模型对于对象出现位置的依赖。我们还可以调整亮度、颜色等因素来降低模型对颜色的敏感度。可以说，图像增广技术对于AlexNet的成功是必不可少的。本节将讨论这项广泛应用于计算机视觉的技术。

---

## 第 568 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 大多数图像增广方法都具有一定的随机性。为了便于观察图像增广的效果，我们下面定义辅助函数apply。此函数在输入图像img上多次运行图像增广方法aug并显示所有结果。

[图像描述] part04_5fafcf7627efa1e7134876ce0f8d21609588249b24e1c271fb7d0ab3b14e8853.jpg

The image shows an orange tabby cat lying on its back/side on a dark surface, viewed from above, with legs splayed and tail curled toward the right. The cat’s head is at the left, and striped shadows or fabric lines appear below it.

The photograph is displayed with coordinate axes, likely from an image-processing or plotting library. Visible tick labels are on the y-axis: **0, 100, 200, 300**; and on the x-axis: **0, 100, 200, 300, 400**. The y-axis increases downward from 0 at the top, indicating image/pixel coordinates with an inverted vertical axis. No title, legend, or other text is visible.

Technically, this illustrates displaying an image array in a plotting environment, where the axes represent pixel positions rather than physical units.

13.1.1 常用的图像增广方法

在对常用图像增广方法的探索时，我们将使用下面这个尺寸为400×500的图像作为示例。





大多数图像增广方法都具有一定的随机性。为了便于观察图像增广的效果，我们下面定义辅助函数apply。此函数在输入图像img上多次运行图像增广方法aug并显示所有结果。



翻转和裁剪

左右翻转图像通常不会改变对象的类别。这是最早且最广泛使用的图像增广方法之一。接下来，我们使用transforms模块来创建RandomFlipLeftRight实例，这样就各有50%的几率使图像向左或向右翻转。

---

## 第 569 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _3b9953f3e93fe68d7f4f40301f0f41f9bd57346dd486b4e521902f452d24349b.jpg) ![](images/part04_823baa4dc89a4e45dfe2616775aa983801302666b0d461287562

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _eddde2e9681ec93a85e06aa4f286ea5a311b0ecc0bae2b1d5e1c465cd74a832c.jpg) 在我们使用的示例图像中，猫位于图像的中间，但并非所有图像都是这样。在6.5节中，我们解释了汇聚层可以降低卷积层对目标位置的敏感性。另外，我们

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: apply(img, torchvision.transforms.RandomVerticalFlip())

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _514e8c2e558d3b5b3a745c32f9c776f3aabae88b89cd6d9348b8582f46edec9c.jpg) 上下翻转图像不如左右图像翻转那样常用。但是，至少对于这个示例图像，上下翻转不会妨碍识别。接下来，我们创建一个RandomFlipTopBottom实例，使图像各有50%的几率向上或向下翻转。 apply(img, torchvision.transforms.RandomVerticalFlip()) ![](i

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _d113c0644751f6c07f917014ba7cb0ba6d40c49825b170413d609ffe345c399c.jpg) 上下翻转图像不如左右图像翻转那样常用。但是，至少对于这个示例图像，上下翻转不会妨碍识别。接下来，我们创建一个RandomFlipTopBot

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _e8d80204100998ce40d3fb6dc5ede4b6843bed3bf21f381372ce487080c9a020.jpg) ![](images/part04_43ad133246aa5d39347a9c49ba82cf8d58c3e073de234a1c2a9f

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: .jpg) 上下翻转图像不如左右图像翻转那样常用。但是，至少对于这个示例图像，上下翻转不会妨碍识别。接下来，我们创建一个RandomFlipTopBottom实例，使图像各有50%的几率向上或向下翻转。 apply(img, torchvision.transforms.RandomVerticalFlip()) ![](images/part04_eb1f5137053381da129ea9d568e526bc945649e05e90a467fe4c

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 在我们使用的示例图像中，猫位于图像的中间，但并非所有图像都是这样。在6.5节中，我们解释了汇聚层可以降低卷积层对目标位置的敏感性。另外，我们可以通过对图像进行随机裁剪，使物体以不同的比例出现在图像的不同位置。这也可以降低模型对目标位置的敏感性。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 像通常不会改变对象的类别。这是最早且最广泛使用的图像增广方法之一。接下来，我们使用transforms模块来创建RandomFlipLeftRight实例，这样就各有50%的几率使图像向左或向右翻转。 apply(img, torchvision.transforms.RandomHorizontalFlip()) ![](images/part04_b9f5083100fc3ec435c560f0f91108477bad177d5e4a4e57a2e5

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _b88e1f3feeb9fcea971547b77e41b2461202d05525541215b66dcf4039159e7c.jpg) ![](images/part04_e4da82327cdd3de92e265f1773564d6d10c371898fa56281b569

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 使图像向左或向右翻转。 apply(img, torchvision.transforms.RandomHorizontalFlip()) ![](images/part04_4f093584348a2dfd8e33b0c219ea4b24b9858392ec573ed69794

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 上下翻转图像不如左右图像翻转那样常用。但是，至少对于这个示例图像，上下翻转不会妨碍识别。接下来，我们创建一个RandomFlipTopBottom实例，使图像各有50%的几率向上或向下翻转。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _6b9348017651bc2a6c81c91520614a0578c2a1955e2ba776fe00b0d82b07628c.jpg) ![](images/part04_ad36b2ca21bdad3b079927f839840c82f7ad135f7e6d3cd80482

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 0%的几率向上或向下翻转。 apply(img, torchvision.transforms.RandomVerticalFlip()) ![](images/part04_2c7c2924f0ea29f14b0580444ff7a031a5b4223f535861dee963

[图像描述] part04_100457ac25f6e8ef4a80ce5b17b96a2eef652c75d1432c1800c566c174df82b3.jpg

A low-resolution, slightly blurry image of a light orange/cream-colored cat lying on its back or side on a dark, possibly blue-black surface. The cat’s head is at the left, its body extends horizontally, and its legs are splayed outward; the tail curls upward near the right side. The background is mostly dark, with some indistinct lighter streaking below the cat. A thin black border frames the image. No visible text, labels, diagrams, tables, or logos are present. The image has no clear educational or technical annotation; it primarily depicts an animal in a relaxed, exposed pose and may serve as a low-quality example image of a cat.

[图像描述] part04_2c7c2924f0ea29f14b0580444ff7a031a5b4223f535861dee963d7cadca4ce90.jpg

The image shows a fluffy, light orange and white tabby cat lying on a dark, possibly fabric-covered surface. The cat is positioned on its back or side in a relaxed, sprawling pose with its four legs splayed outward and slightly upward, resembling a "dead bug" posture. Its tail is curled towards the right side of the frame. The image is low-resolution, blurry, and appears to be an older digital photograph. 

There is no visible text, OCR, labels, or diagrams present. The image does not have a specific educational or technical meaning; it functions as a casual, candid pet photograph illustrating feline resting behavior.

[图像描述] part04_3b9953f3e93fe68d7f4f40301f0f41f9bd57346dd486b4e521902f452d24349b.jpg

A low-resolution, blurry photograph of an orange tabby cat lying on its back on a dark surface. The cat is viewed from above, with its light-colored belly exposed and all four legs splayed outward in a relaxed, sprawled pose. The head is turned to the left side of the frame, and the tail is visible near the lower right. The background is dark blue-black with indistinct vertical shapes that may be furniture or fabric. There is no visible text, label, diagram, or logo in the image. No educational or technical content is present; the main subject is simply a cat resting on its back.

[图像描述] part04_43ad133246aa5d39347a9c49ba82cf8d58c3e073de234a1c2a9f9520942a9855.jpg

The image is a low-resolution, blurry photograph of a light orange (ginger) tabby cat lying on its side or back against a dark background. The cat's legs are splayed outward in an awkward or relaxed pose. The background appears dark, possibly a textured fabric or cushion. 

There is no visible text, labels, or charts in the image. Due to the lack of text and low visual quality, its educational or technical meaning is likely limited to serving as a generic visual example for image classification, object detection, or computer vision tasks involving low-resolution inputs.

[图像描述] part04_4f093584348a2dfd8e33b0c219ea4b24b9858392ec573ed697943ea0926ba42b.jpg

Low-resolution, slightly blurry photograph of a light orange/tan tabby cat lying on its back with its belly exposed and limbs splayed. The cat’s head is at the right side of the frame; the background is dark with faint blue-gray striped patterning beneath the animal. No visible text, labels, diagrams, tables, or logos; OCR: none. Educational/technical meaning: none beyond illustrating a cat’s supine/resting posture.

[图像描述] part04_514e8c2e558d3b5b3a745c32f9c776f3aabae88b89cd6d9348b8582f46edec9c.jpg

A low-resolution, blurry photograph of a light orange tabby cat lying on its back on a dark surface. The cat’s belly is exposed, with its legs splayed and paws pointing upward/outward; the head is at the right side of the frame. The image appears slightly rotated or viewed from above. There is no visible text, OCR, labels, diagrams, tables, or logos. Its main subject is the cat’s relaxed, belly-up resting posture; it has no clear educational or technical meaning beyond serving as an illustrative animal photo.

[图像描述] part04_6b9348017651bc2a6c81c91520614a0578c2a1955e2ba776fe00b0d82b07628c.jpg

The image is a very low-resolution, blurry photograph of an orange tabby cat lying on its back or side on a dark surface, viewed from above. The cat's light orange/cream belly is visible, with its head to the left and legs splayed outward. The background is dark and indistinct. No text, labels, diagrams, logos, or tables are present. There is no educational or technical context beyond being a generic cat photo.

[图像描述] part04_823baa4dc89a4e45dfe2616775aa983801302666b0d461287562c54ec8bb7aed.jpg

A low-resolution, blurry photo of an orange tabby cat lying on its back on a dark blue or black fabric surface that has faint vertical stripes. The cat's belly is exposed, and its legs are splayed outward: one hind leg extends to the left, another to the right, and the front paws are visible at the lower left. The cat's head is partially visible on the left side of the frame. The image is cropped with a white border at the top and no visible text, labels, diagrams, or logos. It appears to be a casual pet photograph rather than an educational or technical diagram.

[图像描述] part04_ad36b2ca21bdad3b079927f839840c82f7ad135f7e6d3cd804823c3f49f494e9.jpg

The image shows an orange-and-white tabby cat lying on its back on a dark, possibly navy or black, surface. Its pale belly is fully exposed, and all four legs are splayed outward in different directions: two forelegs extend upward-left, one hind leg extends to the right, and another hind leg points toward the lower right. The cat's head is at the left edge of the frame, facing slightly away. The photo is low-resolution and blurry, with a shadowy, indistinct background and a blurred lighter area in the bottom-left corner. No text, labels, logos, tables, or diagrams are visible. The image simply depicts a domestic cat in a relaxed, defenseless-looking supine posture; it has no apparent technical or educational content beyond illustrating feline behavior/resting position.

[图像描述] part04_b88e1f3feeb9fcea971547b77e41b2461202d05525541215b66dcf4039159e7c.jpg

Low-resolution photograph of an orange tabby cat lying on a dark surface with its limbs splayed/extended; the cat is viewed from above and occupies most of the frame. The background is mostly dark, with faint bluish vertical striations or shadows near the bottom. No visible text, labels, diagrams, tables, logos, or OCR content are present. The image has no explicit educational or technical annotations; it appears to be a generic animal photo, potentially usable as a simple image-classification or illustration example, but no technical meaning is indicated.

[图像描述] part04_b9f5083100fc3ec435c560f0f91108477bad177d5e4a4e57a2e57613b1ee848b.jpg

The image is a low-resolution, blurry photograph of a light orange/cream tabby cat lying on its back or side on a dark blue-black surface. The cat’s body is stretched out, with its head at the left, legs splayed outward, and its tail curled upward near the right side. The background appears to be dark fabric or a mat with faint vertical striping. There is no visible text, OCR, labels, diagrams, tables, or logos. The image has no apparent educational or technical meaning; it simply depicts a cat resting in a relaxed, playful pose.

[图像描述] part04_d113c0644751f6c07f917014ba7cb0ba6d40c49825b170413d609ffe345c399c.jpg

This is a low-resolution, blurry image of an orange tabby cat lying on its back. The cat's belly is facing upward, and its four legs are splayed outward in a relaxed or playful posture. The cat's head is turned to the right side of the frame. The background is a dark, possibly textured surface, such as dark blue or black fabric. There is no visible text, OCR, or labels in the image. The technical quality is poor, showing significant pixelation and blur, suggesting it is a heavily compressed or older digital photograph. The educational or technical meaning is minimal; it serves as a casual depiction of feline behavior, specifically a relaxed resting pose.

[图像描述] part04_e4da82327cdd3de92e265f1773564d6d10c371898fa56281b569643b023d6bd3.jpg

This is a low-resolution photograph of an orange tabby cat lying on its back with its belly exposed and legs sprawled outward. The cat's head is turned to the right side. The background consists of a dark, textured fabric, likely a blanket, with subtle vertical ridges. 

There is no visible text, labels, or OCR present in the image. The image holds no specific educational or technical meaning; it is a casual pet photograph. In a technical context, it would be relevant for general image classification or computer vision tasks, such as identifying animal subjects, poses, or fur patterns.

[图像描述] part04_e8d80204100998ce40d3fb6dc5ede4b6843bed3bf21f381372ce487080c9a020.jpg

A low-resolution photo shows an orange/cream tabby cat lying on its back or side, stretched out with its legs extended upward and outward and its tail curled near its body. The cat’s head is turned to the left. The background is dark, with a dark blue/black surface and faint vertical light stripes visible beneath the cat. No visible text, labels, diagrams, tables, or logos are present. The image has no clear instructional or technical content; it appears to be an ordinary pet photograph.

[图像描述] part04_eb1f5137053381da129ea9d568e526bc945649e05e90a467fe4c60453cc2c9c8.jpg

The image shows a light orange tabby cat lying on its back with its belly exposed and paws splayed upward. The cat’s head is turned to the left, and its body appears relaxed in a "belly-up" pose. The background is a dark, possibly black or dark blue fabric with faint vertical ribbing or stripes. The photo is low-resolution and slightly blurry. No text, labels, diagrams, or logos are visible. It could serve as a simple visual example of a cat resting on its back.

[图像描述] part04_eddde2e9681ec93a85e06aa4f286ea5a311b0ecc0bae2b1d5e1c465cd74a832c.jpg

This is a low-resolution, blurry photograph of an orange and white tabby cat lying flat on its back with its legs splayed out in the air. The cat’s pale belly is exposed, and its limbs are extended in different directions. The background is dark and indistinct, possibly dark fabric or a carpeted floor. No text, labels, or diagrams are visible in the image. The photo appears to be a candid, amateur snapshot, likely showing a cat in a relaxed or playful pose. The image quality is poor, with significant blur and limited detail, making it difficult to discern finer features. The main subject is the cat, and the educational relevance is minimal, though it could illustrate feline resting postures or serve as an example of low-quality digital imagery.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _100457ac25f6e8ef4a80ce5b17b96a2eef652c75d1432c1800c566c174df82b3.jpg) 在我们使用的示例图像中，猫位于图像的中间，但并非所有图像都是这样。在6.5节中，我们解释了汇聚层可以降低卷积层对目标位置的敏感性。另外，我们可以通过对图像进行随机裁剪，使物体以不同的比例出现在图像的不同位置。这也可以降低模型对目标位置的敏感性。 下面的代码将随机裁剪一个面积为原始面积10%到100%的区域，该区域的

上下翻转图像不如左右图像翻转那样常用。但是，至少对于这个示例图像，上下翻转不会妨碍识别。接下来，我们创建一个RandomFlipTopBottom实例，使图像各有50%的几率向上或向下翻转。

apply(img, torchvision.transforms.RandomVerticalFlip())

在我们使用的示例图像中，猫位于图像的中间，但并非所有图像都是这样。在6.5节中，我们解释了汇聚层可以降低卷积层对目标位置的敏感性。另外，我们可以通过对图像进行随机裁剪，使物体以不同的比例出现在图像的不同位置。这也可以降低模型对目标位置的敏感性。

下面的代码将随机裁剪一个面积为原始面积10%到100%的区域，该区域的宽高比从0.5～2之间随机取值。然后,区域的宽度和高度都被缩放到200像素。在本节中(除非另有说明),a和b之间的随机数指的是在区间[a,b]中通过均匀采样获得的连续值。

shape\_aug = torchvision.transforms.RandomResizedCrop( (200, 200), scale=(0.1, 1), ratio=(0.5, 2)) apply(img, shape\_aug)

---

## 第 570 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: ),a和b之间的随机数指的是在区间[a,b]中通过均匀采样获得的连续值。 shape\_aug = torchvision.transforms.RandomResizedCrop( (200, 200), scale=(0.1, 1), ratio=(0.5, 2)) apply(img, shape\_aug) ![](images/part04_b53e88847e8993f3ef105f356a1feb52fa5dbf7ab66230ad52d1

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 551

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: apply(img, torchvision.transforms.ColorJitter( brightness=0, contrast=0, saturation=0, hue=0.5)) 552

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _a053a5ed7fbcb8ffb6b290139bdfbfc683a9fa653c0728506da788b780a9d584.jpg) ## 改变颜色 另一种增广方法是改变颜色。我们可以改变图像颜色的四个方面：亮度、对比度、饱和度和色调。在下面的示例中，我们随机更改图像的亮

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 改变颜色

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: op( (200, 200), scale=(0.1, 1), ratio=(0.5, 2)) apply(img, shape\_aug) ![](images/part04_41d1f442dafef5a40a67f7257e1c816cae311016539f21090d07

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _0fd8df0a153584e2165c78e2f3ab732ec2d5e48a7b3442b6e6aea5e7ecf4fede.jpg) ![](images/part04_4a2b7bc55a9b0fc4546f4e1d483a9544ddcc4c4a6bbf5b4869d2

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: apply(img, torchvision.transforms.ColorJitter( brightness=0.5, contrast=0, saturation=0, hue=0)) 同样，我们可以随机更改图像的色调。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _1dd15a1beb746078711a145b3bc530c674eb4ac341cd5111a834876b35103903.jpg) ![](images/part04_ff62eaafb99a9f32749c6305dba95fb1e81db028f8e898b73218

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _f9f90bcd9415fa6e160fbc7f96798de976078dc70fe72eef74fd3c7fe9bc8e90.jpg) ## 改变颜色 另一种增广方法是改变颜色。我们可以改变图像颜色的四个方面：亮度、对比度、饱和度和色调。在下面的示例中，我们随机更改图像的亮度，随机值为原始图像的50%（1－0.5）到150%（1+0.5）之间。 apply(img, torchvision.transforms.ColorJitter( brig

[图像描述] part04_0fd8df0a153584e2165c78e2f3ab732ec2d5e48a7b3442b6e6aea5e7ecf4fede.jpg

Square, low-resolution close-up image showing a blurry tan/beige surface with soft brown streaks and ridges. Dark areas appear at the top edge and lower center, possibly background or shadow. No visible text, labels, diagrams, logos, or recognizable objects are present. The image appears to be an extreme macro or cropped detail—possibly skin or another textured material—but the subject cannot be identified with certainty from the visual information alone. It has no discernible educational or technical meaning without context.

[图像描述] part04_1dd15a1beb746078711a145b3bc530c674eb4ac341cd5111a834876b35103903.jpg

The image is a blurry, low-resolution close-up photograph with no visible text, labels, diagrams, or logos. It appears to show a light orange/cream-colored cat lying down, with one limb/paw raised and angled toward the upper left, showing what may be paw pads. The background is mostly dark, with a slightly lighter brown area in the upper left corner. The cat’s head or ear is partially visible at the lower left. Because of the heavy blur and tight crop, exact anatomical details and the cat’s posture are difficult to confirm; the image has no clear educational or technical content beyond being a casual pet photograph.

[图像描述] part04_333f5049a240bf408746b37cdd1f277e10bd79acb5cd0b955937ff7b7220a1bf.jpg

The image is a 4-by-2 grid of eight small square panels showing the same cat-like animal figure against a dark background. Each panel applies a different color cast: the top row shows bluish-gray, magenta/purple, cyan/blue, and green versions; the bottom row shows bluish-gray, magenta/purple, bluish-gray, and tan/yellow versions. The animal’s pose is unchanged across panels, with visible limbs and tail. No legible text, labels, axes, tables, or logos are present. The grid likely illustrates image color augmentation or repeated image samples with altered color channels, useful for computer-vision or machine-learning examples.

[图像描述] part04_41d1f442dafef5a40a67f7257e1c816cae311016539f21090d071887cd9d8ff7.jpg

This image is a highly pixelated, low-resolution close-up of a textured, light beige or tan surface set against a dark background. The main subject dominates the upper portion, displaying a mottled, uneven texture that vaguely resembles organic material, such as skin, dough, or a microscopic view. A dark, solid band spans the bottom edge, containing indistinct, blurred white text. Due to the severe blurring and compression artifacts, the text is illegible, though it appears to be a single word or short label. The overall visual quality suggests a heavily cropped, enlarged, or degraded digital image. There are no clear educational diagrams, tables, or logos visible, making its specific technical meaning difficult to determine without external context. The image primarily serves as an example of digital pixelation or a severely low-quality visual artifact.

[图像描述] part04_4a2b7bc55a9b0fc4546f4e1d483a9544ddcc4c4a6bbf5b4869d2847e497e7fa4.jpg

A low-resolution, square-cropped photo shows an orange tabby cat lying on its back or side against a dark background. The cat’s head is at the left, tilted back with eyes closed or squinting and mouth slightly open. Its forelegs are extended—one upward and one downward—showing pale paws with pink paw pads. The cat’s body stretches to the right, with visible orange stripes. The image is blurry and pixelated, typical of small dataset images used for image-classification tasks. No visible text, labels, diagrams, tables, or logos are present.

[图像描述] part04_a053a5ed7fbcb8ffb6b290139bdfbfc683a9fa653c0728506da788b780a9d584.jpg

The image is a low-resolution, blurry photograph of an orange tabby cat lying on its side or back on a dark surface. The cat’s rounded, light-orange belly dominates the center and right side of the frame. Its head is at the left edge, facing away or slightly downward, and one front leg is stretched upward toward the upper-left corner while another leg extends toward the lower-left. The background is mostly black, with a subtly textured, possibly ribbed dark fabric visible beneath the cat in the lower portion. There is no visible text, labels, diagrams, or logos. The image has no clear educational or technical content; it simply depicts a domestic cat resting, likely intended as a casual or humorous pet photo.

[图像描述] part04_b53e88847e8993f3ef105f356a1feb52fa5dbf7ab66230ad52d1a974ad26e9c4.jpg

The image shows a low-resolution, pixelated photograph of an orange tabby cat lying on its back on a dark, slightly textured or patterned surface. The cat is in a fully relaxed, exposed pose with all four legs splayed outward in different directions, often referred to informally as a "sploot" or "dead bug" pose. A dark, indistinct object (possibly a shoe or furniture leg) is partially visible in the top left corner. 

There is no visible text or OCR in the image. Technically, this resembles a thumbnail image from a small-scale image classification dataset (such as CIFAR-10) where the goal is to identify the subject as a "cat," or it could be used as a humorous internet meme illustrating feline behavioral relaxation.

[图像描述] part04_da40f025c1132ec20059b20cf5f54c8ba942455ef6f9e62ae8aa8a2cd37ec924.jpg

The image is a grid of eight nearly identical cropped photographs arranged in two rows of four. Each panel shows the same orange-and-white tabby cat lying on its back on a dark surface, with legs extended and tail curved to the right. The frames appear very similar, with only slight differences in lighting, crop, or pose across panels. There is no visible text, OCR, labels, diagrams, tables, or logos. Technically, the grid resembles a sequence of video frames or a set of near-duplicate image variants, useful for illustrating frame sampling, image comparison, or data augmentation in computer vision. It should not be cited as containing any textual or labeled metadata.

[图像描述] part04_f9f90bcd9415fa6e160fbc7f96798de976078dc70fe72eef74fd3c7fe9bc8e90.jpg

The image is a low-resolution, blurry close-up of an orange tabby cat. The cat’s head is tilted and positioned on the left, with a visible pink inner ear and pinkish nose/mouth area. Its orange, striped body extends toward the right side of the frame. A large dark/black area occupies the upper-left and lower portions of the background. No visible text, labels, diagrams, tables, or logos are present. The image has no clear educational or technical content; it appears to be a cropped, low-quality photograph of a cat, potentially useful only as an object-recognition or image-quality example.

[图像描述] part04_ff62eaafb99a9f32749c6305dba95fb1e81db028f8e898b73218c5ddfbd81b97.jpg

This is a low-resolution, close-up image of an orange tabby cat. The cat's head is visible in the upper-left corner, with its face partially obscured and only one ear distinct. Its body extends to the right, and a single front leg or paw points toward the lower-left corner. The background is mostly black above and behind the cat, while below it there is a grayish, ribbed or striped surface, possibly fabric or a slatted chair. The image is blurry and pixelated, with no visible text, labels, diagrams, tables, or logos. It does not contain clear educational or technical information.

改变颜色

另一种增广方法是改变颜色。我们可以改变图像颜色的四个方面：亮度、对比度、饱和度和色调。在下面的示例中，我们随机更改图像的亮度，随机值为原始图像的50%（1－0.5）到150%（1+0.5）之间。

apply(img, torchvision.transforms.ColorJitter( brightness=0.5, contrast=0, saturation=0, hue=0))



同样，我们可以随机更改图像的色调。

apply(img, torchvision.transforms.ColorJitter( brightness=0, contrast=0, saturation=0, hue=0.5))

---

## 第 571 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.1. 图像增广

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 结合多种图像增广方法

[图像描述] part04_0c015f01450e7e26463d821360e5f0d2c22ae0c2c889309c931fd7459e0f7da3.jpg

A 2×4 grid of eight square image panels showing cats photographed from above, most lying or sprawled with limbs extended. Each panel has a strong false-color tint: top row includes pink/white, blue, green, and blue/white cats; bottom row includes dark blue/purple, cyan, purple, and green/white cats. Backgrounds are dark and indistinct. No visible text, labels, numbers, or OCR. The image likely illustrates color augmentation or false-color preprocessing for computer-vision datasets, showing how identical or similar cat imagery can vary in hue and crop rather than depicting natural cat coat colors.

[图像描述] part04_0e5d0ad10e2ffb4a9b9846fe626b4367ec325793a029aea9804421756dc0335a.jpg

A 2×4 grid of eight small images showing the same subject—a pale, cat-like animal lying belly-up with limbs spread—on a dark background with faint textured patterns. No legible text, labels, or OCR is visible. Each panel applies a different color tint: the top row ranges from bright yellow-green and green to muted pale green; the bottom row includes magenta/pink, olive/yellow, light cyan/blue, and red/crimson. The repeated pose and framing indicate comparison of color variants, likely illustrating image processing, false-color visualization, color filtering, or data augmentation rather than eight different animals.

我们还可以创建一个RandomColorJitter实例，并设置如何同时随机更改图像的亮度(brightness)、对比度(contrast)、饱和度(saturation)和色调(hue)。





结合多种图像增广方法

在实践中，我们将结合多种图像增广方法。比如，我们可以通过使用一个Compose实例来综合上面定义的不同的图像增广方法，并将它们应用到每个图像。

---

## 第 572 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 为了在预测过程中得到确切的结果，我们通常对训练样本只进行图像增广，且在预测过程中不使用随机操作的图像增广。在这里，我们只使用最简单的随机左右翻转。此外，我们使用ToTensor实例将一批图像转换为深度学习框架所要求的格式，即形状为（批量大小，通道数，高度，宽度）的32位浮点数，取值范围为0～1。

[图像描述] part04_4fd6d45e32d2c54d43c053aa883b8301cbf15314aba2bd196ed2c1186c5c61c8.jpg

A 4×8 grid of 32 small, low-resolution color thumbnail images with black borders; no visible text, labels, or OCR. The thumbnails show varied photographic subjects: birds, trucks/trailers, automobiles, deer, horses (some with riders), a boat/ship, cats, dogs, frogs/toads, a house/building, a person with a blue object, and aircraft/toy-like planes. Several images are blurry or pixelated. The layout and subjects strongly resemble a sample contact sheet from an image-classification dataset, likely CIFAR-10-style examples spanning classes such as airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. It can be cited as a visual grid demonstrating low-resolution training images for computer-vision classification, not as a single scene.

13.1.2 使用图像增广进行训练

让我们使用图像增广来训练模型。这里，我们使用CIFAR-10数据集，而不是我们之前使用的Fashion-MNIST数据集。这是因为Fashion-MNIST数据集中对象的位置和大小已被规范化，而CIFAR-10数据集中对象的颜色和大小差异更明显。CIFAR-10数据集中的前32个训练图像如下所示。



Downloading https://www.cs.toronto.edu/\~kriz/cifar-10-python.tar.gz to ../data/cifar-10-python.tar.gz

Downloading https://www.cs.toronto.edu/\~kriz/cifar-10-python.tar.gz to ../data/cifar-10-python.tar.gz







为了在预测过程中得到确切的结果，我们通常对训练样本只进行图像增广，且在预测过程中不使用随机操作的图像增广。在这里，我们只使用最简单的随机左右翻转。此外，我们使用ToTensor实例将一批图像转换为深度学习框架所要求的格式，即形状为（批量大小，通道数，高度，宽度）的32位浮点数，取值范围为0～1。



接下来，我们定义一个辅助函数，以便于读取图像和应用图像增广。PyTorch数据集提供的transform参数应用图像增广来转化图像。有关DataLoader的详细介绍，请参阅3.5节。

---

## 第 573 页

多GPU训练

我们在CIFAR-10数据集上训练7.6节中的ResNet-18模型。回想一下12.6节中对多GPU训练的介绍。接下来，我们定义一个函数，使用多GPU对模型进行训练和评估。





(continues on next page)

---

## 第 574 页

(continued from previous page)



现在，我们可以定义train\_with\_data\_aug函数，使用图像增广来训练模型。该函数获取所有的GPU，并使用Adam作为训练的优化算法，将图像增广应用于训练集，最后调用刚刚定义的用于训练和评估模型的train\_ch13函数。



让我们使用基于随机左右翻转的图像增广来训练模型。

---

## 第 575 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉 小结

[图像描述] part04_3eba87ae5e64a927546e96fd9d38dcf7e1ef3dd6b6685e22e1844fd4331ad8fd.jpg

A line chart plotting neural-network training metrics over 10 epochs. The x-axis is labeled **“epoch”** with ticks at 2, 4, 6, 8, and 10; the y-axis ranges from 0.0 to 1.0 in 0.2 increments. A legend identifies three curves: **“train loss”** (solid blue), **“train acc”** (dashed magenta), and **“test acc”** (dash-dot green). The blue train-loss curve falls from about 1.0 at epoch 1 to roughly 0.16 by epoch 10. The magenta train-accuracy curve rises from about 0.52 to about 0.95. The green test-accuracy curve rises from about 0.55 to about 0.86. The chart shows loss decreasing while training and test accuracy increase, with test accuracy remaining below training accuracy. A grid is visible behind the plot.

小结

· 图像增广基于现有的训练数据生成随机图像，来提高模型的泛化能力。

·为了在预测过程中得到确切的结果，我们通常对训练样本只进行图像增广，而在预测过程中不使用带随机操作的图像增广。

·深度学习框架提供了许多不同的图像增广方法，这些方法可以被同时应用。

练习

1. 在不使用图像增广的情况下训练模型：train\_with\_data\_aug(no\_aug，no\_aug)。比较使用和不使用图像增广的训练结果和测试精度。这个对比实验能支持图像增广可以减轻过拟合的论点吗？为什么?

2. 在基于CIFAR-10数据集的模型训练中结合多种不同的图像增广方法。它能提高测试准确性吗?

3. 参阅深度学习框架的在线文档。

3. 参阅深度学习框架的在线文档。它还提供了哪些其他的图像增广方法？Discussions¹71

13.2 微调

前面的一些章节介绍了如何在只有6万张图像的Fashion-MNIST训练数据集上训练模型。我们还描述了学术界当下使用最广泛的大规模图像数据集ImageNet，它有超过1000万的图像和1000类的物体。然而，我们平常接触到的数据集的规模通常在这两者之间。

假如我们想识别图片中不同类型的椅子，然后向用户推荐购买链接。一种可能的方法是首先识别100把普通椅子，为每把椅子拍摄1000张不同角度的图像，然后在收集的图像数据集上训练一个分类模型。尽管这个椅子数据集可能大于Fashion-MNIST数据集，但实例数量仍然不到ImageNet中的十分之一。

尽管这个椅子数据集可能大于Fashion-MNIST数据集，但实例数量仍然不到ImageNet中的十分之一。适合ImageNet的复杂模型可能会在这个椅子数据集上过拟合。此外，由于训练样本数量有限，训练模型的准确性可能无法满足实际要求。

171https://discuss.d21.ai/t/2829

---

## 第 576 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.2.1: 微调。
Context: 4. 在目标数据集（如椅子数据集）上训练目标模型。输出层将从头开始进行训练，而所有其他层的参数将根据源模型的参数进行微调。 当目标数据集比源数据集小得多时，微调有助于提高模型的泛化能力。

为了解决上述问题，一个显而易见的解决方案是收集更多的数据。但是，收集和标记数据可能需要大量的时间和金钱。例如，为了收集ImageNet数据集，研究人员花费了数百万美元的研究资金。尽管目前的数据收集成本已大幅降低，但这一成本仍不能忽视。

另一种解决方案是应用迁移学习（transferlearning）将从源数据集学到的知识迁移到目标数据集。例如，尽管ImageNet数据集中的大多数图像与椅子无关，但在此数据集上训练的模型可能会提取更通用的图像特征，这有助于识别边缘、纹理、形状和对象组合。这些类似的特征也可能有效地识别椅子。

13.2.1 步骤

本节将介绍迁移学习中的常见技巧:微调（fine-tuning)。

13.2.1 步骤

本节将介绍迁移学习中的常见技巧:微调（fine-tuning)。如图13.2.1所示，微调包括以下四个步骤。

1. 在源数据集（例如ImageNet数据集）上预训练神经网络模型，即源模型。

2. 创建一个新的神经网络模型，即目标模型。这将复制源模型上的所有模型设计及其参数（输出层除外)。我们假定这些模型参数包含从源数据集中学到的知识，这些知识也将适用于目标数据集。我们还假设源模型的输出层与源数据集的标签密切相关；因此不在目标模型中使用该层。

3. 向目标模型添加输出层，其输出数是目标数据集中的类别数。然后随机初始化该层的模型参数。

4.

向目标模型添加输出层，其输出数是目标数据集中的类别数。然后随机初始化该层的模型参数。

4. 在目标数据集（如椅子数据集）上训练目标模型。输出层将从头开始进行训练，而所有其他层的参数将根据源模型的参数进行微调。

图13.2.1: 微调。

当目标数据集比源数据集小得多时，微调有助于提高模型的泛化能力。

---

## 第 577 页

13.2.2 热狗识别

让我们通过具体案例演示微调：热狗识别。我们将在一个小型数据集上微调ResNet模型。该模型已在ImageNet数据集上进行了预训练。这个小型数据集包含数千张包含热狗和不包含热狗的图像，我们将使用微调模型来识别图像中是否包含热狗。

获取数据集

我们使用的热狗数据集来源于网络。该数据集包含1400张热狗的“正类”图像，以及包含尽可能多的其他食物的“负类”图像。含着两个类别的1000张图片用于训练，其余的则用于测试。

解压下载的数据集，我们获得了两个文件夹hotdog/train和hotdog/test。这两个文件夹都有hotdog（有热狗）和not-hotdog（无热狗）两个子文件夹，子文件夹内都包含相应类的图像。





我们创建两个实例来分别读取训练和测试数据集中的所有图像文件。



下面显示了前8个正类样本图片和最后8张负类样本图片。正如所看到的，图像的大小和纵横比各有不同。

---

## 第 578 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 559 在训练期间，我们首先从图像中裁切随机大小和随机长宽比的区域，然后将该区域缩放为224×224输入图像。在测试过程中，我们将图像的高度和宽度都缩放到256像素，然后裁剪中央224×224区域作为输入。此外，对于RGB（红、绿和蓝）颜色通道，我们分别标准化每个通道。具体而言，该通道的每个值减去该通道的平均值，然后将结果除以该通道的标准差。

[图像描述] part04_b5eb667cf5e1a1476af03a2b8c1e946d879604c0779097056438fd9eabeea437.jpg

A two-row grid of 16 small color photographs with no visible text, labels, or OCR. The top row shows eight images of hot dogs/sausages: the first three are hot dogs in buns with condiments; the remaining five show sausage/hot-dog links, some reddish and some split or grilled. The bottom row shows eight fruit images: three close-ups of pale fruit/flesh, including one with dark blueberries, followed by five banana images varying from tight green bunches to yellow and overripe bananas and a green banana-flower/plant cluster. The layout suggests a visual dataset sample or image-classification comparison, with categories grouped by row.

在训练期间，我们首先从图像中裁切随机大小和随机长宽比的区域，然后将该区域缩放为224×224输入图像。在测试过程中，我们将图像的高度和宽度都缩放到256像素，然后裁剪中央224×224区域作为输入。此外，对于RGB（红、绿和蓝）颜色通道，我们分别标准化每个通道。具体而言，该通道的每个值减去该通道的平均值，然后将结果除以该通道的标准差。



定义和初始化模型

我们使用在ImageNet数据集上预训练的ResNet-18作为源模型。在这里，我们指定pretrained=True以自动下载预训练的模型参数。如果首次使用此模型，则需要连接互联网才能下载。

预训练的源模型实例包含许多特征层和一个输出层fc。此划分的主要目的是促进对除输出层以外所有层的模型参数进行微调。下面给出了源模型的成员变量fc。

---

## 第 579 页

在ResNet的全局平均汇聚层后，全连接层转换为ImageNet数据集的1000个类输出。之后，我们构建一个新的神经网络作为目标模型。它的定义方式与预训练源模型的定义方式相同，只是最终层中的输出数量被设置为目标数据集中的类数(而不是1000个）。

在下面的代码中，目标模型finetune\_net中成员变量features的参数被初始化为源模型相应层的模型参数。由于模型参数是在ImageNet数据集上预训练的，并且足够好，因此通常只需要较小的学习率即可微调这些参数。

成员变量output的参数是随机初始化的，通常需要更高的学习率才能从头开始训练。假设Trainer实例中的学习率为η，我们将成员变量output中参数的学习率设置为10η。

微调模型

首先，我们定义了一个训练函数train\_fine\_tuning，该函数使用微调，因此可以多次调用。



(continues on next page)

---

## 第 580 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 为了进行比较，我们定义了一个相同的模型，但是将其所有模型参数初始化为随机值。由于整个模型需要从头开始训练，因此我们需要使用更大的学习率。

[图像描述] part04_ce6af84ecf5928f2493c0d946ab42d1b74043a9712f7c8f9751cb9816b840135.jpg

Line chart comparing training loss and train/test accuracy across epochs. The x-axis is labeled “epoch” with ticks 1–5; the y-axis ranges 0.0–1.0 in 0.2 increments but has no label. A legend lists: “train loss” (solid blue), “train acc” (magenta dashed), and “test acc” (green dash-dot). Train loss begins near 1.0 at epoch 1, drops sharply to about 0.31, fluctuates between roughly 0.25 and 0.35, peaks near 0.54 around epoch 2.5, then falls to about 0.19 by epoch 3 and remains near 0.2–0.25. Train accuracy starts around 0.72, jumps to about 0.88–0.90, dips to about 0.84 near epoch 3, then rises to about 0.94–0.95. Test accuracy stays around 0.87–0.90, dips to about 0.82 near epoch 3, then recovers to about 0.91–0.92. Training and test accuracy remain close, indicating no severe overfitting.

(continued from previous page)



我们使用较小的学习率，通过微调预训练获得的模型参数。







为了进行比较，我们定义了一个相同的模型，但是将其所有模型参数初始化为随机值。由于整个模型需要从头开始训练，因此我们需要使用更大的学习率。

---

## 第 581 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉 意料之中，微调模型往往表现更好，因为它的初始参数值更有效。

[图像描述] part04_f240721f65df264013b967202df98e1cccfa8fd2c57a3557d3c69c6920a6d603.jpg

Line chart with no title. The x-axis is labeled “epoch” (1–5); the y-axis runs from 0.0 to 1.0 in 0.2 increments. A legend identifies: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.”

Trends: train loss starts at approximately 1.0 at epoch 1, drops sharply to about 0.7, then declines steadily to roughly 0.38 by epoch 5. Train accuracy begins near 0.65, rises to about 0.78 by epoch 1.5, and plateaus around 0.80–0.82. Test accuracy starts near 0.53, increases to about 0.84 by epoch 2, and remains slightly above train accuracy through epochs 3–5, reaching about 0.84–0.85.

The chart illustrates model learning over five epochs, showing decreasing training loss and increasing training/test accuracy, with test accuracy plateauing slightly above training accuracy.

意料之中，微调模型往往表现更好，因为它的初始参数值更有效。

小结

·迁移学习将从源数据集中学到的知识迁移到目标数据集，微调是迁移学习的常见技巧。

·除输出层外，目标模型从源模型中复制所有模型设计及其参数，并根据目标数据集对这些参数进行微调。但是，目标模型的输出层需要从头开始训练。

·通常，微调参数使用较小的学习率，而从头开始训练输出层可以使用更大的学习率。

练习

1. 继续提高finetune\_net的学习率，模型的准确性如何变化?

2. 在比较实验中进一步调整finetune\_net和scratch\_net的超参数。它们的准确性还有不同吗?

3.

2. 在比较实验中进一步调整finetune\_net和scratch\_net的超参数。它们的准确性还有不同吗?

3. 将输出层finetune\_net之前的参数设置为源模型的参数，在训练期间不要更新它们。模型的准确性如何变化？提示：可以使用以下代码。



4. 事实上，ImageNet数据集中有一个“热狗”类别。我们可以通过以下代码获取其输出层中的相应权重参数，但是我们怎样才能利用这个权重参数？

---

## 第 582 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: Discussions¹72

[图像描述] part04_6c10eb1c8edc7ad44f08ce8179dcbb62236eaf6f0245715548259d66aca55b8a.jpg

A photograph on a white background shows a tan puppy with a dark muzzle on the left and a small tabby kitten with its mouth open on the right. The puppy is lying down with its front paws extended; the kitten appears to be crouching or stepping beside it. The image is displayed inside a plot with black axes. The y-axis is labeled with tick numbers **0, 100, 200, 300, 400, 500** from top to bottom, and the x-axis with **0, 200, 400, 600** from left to right. No axis titles or other text are visible. Technically, this illustrates displaying an image in a pixel-coordinate system, with the y-axis increasing downward, commonly used in plotting libraries and computer-vision/image-processing contexts.

13.3 目标检测和边界框

前面的章节（例如7.1节—7.4节）介绍了各种图像分类模型。在图像分类任务中，我们假设图像中只有一个主要物体对象，我们只关注如何识别其类别。然而，很多时候图像里有多个我们感兴趣的目标，我们不仅想知道它们的类别，还想得到它们在图像中的具体位置。在计算机视觉里，我们将这类任务称为目标检测（objectdetection）或目标识别（object recognition)。

目标检测在多个领域中被广泛使用。例如，在无人驾驶里，我们需要通过识别拍摄到的视频图像里的车辆、行人、道路和障碍物的位置来规划行进线路。机器人也常通过该任务来检测感兴趣的目标。安防领域则需要检测异常目标，如歹徒或者炸弹。

机器人也常通过该任务来检测感兴趣的目标。安防领域则需要检测异常目标，如歹徒或者炸弹。

接下来的几节将介绍几种用于目标检测的深度学习方法。我们将首先介绍目标的位置。



下面加载本节将使用的示例图像。可以看到图像左边是一只狗，右边是一只猫。它们是这张图像里的两个主要目标。





172https://discuss.d21.ai/t/2894

---

## 第 583 页

13.3.1 边界框

在目标检测中，我们通常使用边界框（boundingbox）来描述对象的空间位置。边界框是矩形的，由矩形左上角的以及右下角的x和y坐标决定。另一种常用的边界框表示方法是边界框中心的(x,y)轴坐标以及框的宽度和高度。

在这里，我们定义在这两种表示法之间进行转换的函数：box\_corner\_to\_center从两角表示法转换为中心宽度表示法，而box\_center\_to\_corner反之亦然。输入参数boxes可以是长度为4的张量，也可以是形状为（n，4）的二维张量，其中n是边界框的数量。



我们将根据坐标信息定义图像中狗和猫的边界框。图像中坐标的原点是图像的左上角，向右的方向为x轴的正方向，向下的方向为y轴的正方向。

我们可以通过转换两次来验证边界框转换函数的正确性。

---

## 第 584 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part04_fdfa84b8fba128a08b2ee366d20da1303ae2113ee150cb90a2bb254366070929.jpg

Image shows a computer-vision object-detection plot over a photo of a light-brown puppy on the left and a gray tabby kitten on the right. The puppy is enclosed by a thick blue bounding box; the kitten by a thick red bounding box. The plot axes are labeled with numeric ticks: horizontal axis 0, 200, 400, 600; vertical axis 0, 100, 200, 300, 400, 500, with 0 at the top, indicating image pixel coordinates. No title or legend is visible. The image illustrates bounding-box annotation/localization in object detection, with separate boxes identifying the two animals.

我们可以将边界框在图中画出，以检查其是否准确。画之前，我们定义一个辅助函数bbox\_to\_rect。它将边界框表示成matplotlib的边界框格式。



在图像上添加边界框之后，我们可以看到两个物体的主要轮廓基本上在两个框内。





小结

·目标检测不仅可以识别图像中所有感兴趣的物体，还能识别它们的位置，该位置通常由矩形边界框表示。

·我们可以在两种常用的边界框表示（中间，宽度，高度）和（左上，右下）坐标之间进行转换。

---

## 第 585 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
( s _ { 1 } , r _ { 1 } ) , ( s _ { 1 } , r _ { 2 } ) , \ldots , ( s _ { 1 } , r _ { m } ) , ( s _ { 2 } , r _ { 1 } ) , ( s _ { 3 } , r _ { 1 } ) , \ldots , ( s _ { n } , r _ { 1 } ) .\tag{13.4.1}
$$

练习

1. 找到另一张图像，然后尝试标记包含该对象的边界框。比较标注边界框和标注类别哪个需要更长的时间？

2.

为什么box\_corner\_to\_center和box\_center\_to\_corner的输入参数的最内层维度总是4?Discussions173

13.4 锚框

目标检测算法通常会在输入图像中采样大量的区域，然后判断这些区域中是否包含我们感兴趣的目标，并调整区域边界从而更准确地预测目标的真实边界框(ground-truth boundingbox)。不同的模型使用的区域采样方法可能不同。这里我们介绍其中的一种方法：以每个像素为中心，生成多个缩放比和宽高比（aspectratio）不同的边界框。这些边界框被称为锚框（anchorbox）我们将在13.7节中设计一个基于锚框的目标检测模型。首先，让我们修改输出精度，以获得更简洁的输出。



13.4.1 生成多个锚框

假设输入图像的高度为 $^ { 1 h ,

13.4.1 生成多个锚框

假设输入图像的高度为 $^ { 1 h , }$ 宽度为 $w _ { \circ }$ 我们以图像的每个像素为中心生成不同形状的锚框：缩放比为 $s \in ( 0 , 1 ]$ 宽高比为 $r > 0 _ { \circ }$ 那么锚框的宽度和高度分别是 $\boldsymbol { \cdot h s } \sqrt { \mathrm { \Omega } }$ 和 $\imath s / \sqrt { r } { \mathrm { { c } } }$ 请注意，当中心位置给定时，已知宽和高的锚框是确定的。

要生成多个不同形状的锚框，让我们设置许多缩放比（scale）取值 $s _ { 1 } , \ldots , s _ { n }$ 和许多宽高比（aspect ratio）取值 $\mathbf { \Delta } _ { r _ { 1 } , \dots ,

\ldots , s _ { n }$ 和许多宽高比（aspect ratio）取值 $\mathbf { \Delta } _ { r _ { 1 } , \dots , r _ { m } \circ }$ 当使用这些比例和长宽比的所有组合以每个像素为中心时，输入图像将总共有whnm个锚框。尽管这些锚框可能会覆盖所有真实边界框，但计算复杂性很容易过高。在实践中，我们只考虑包含 $_ { s _ { 1 } }$ 或 $r _ { 1 }$ 的组合：

$$
( s _ { 1 } , r _ { 1 } ) , ( s _ { 1 } , r _ { 2 } ) , \ldots , ( s _ { 1 } , r _ { m } ) , ( s _ { 2 } , r _ { 1 } ) , ( s _ { 3 } , r _ { 1 } ) , \ldots , ( s _ { n } , r _ { 1 } ) .\tag{13.4.

r _ { 1 } ) , ( s _ { 3 } , r _ { 1 } ) , \ldots , ( s _ { n } , r _ { 1 } ) .\tag{13.4.1}
$$

也就是说，以同一像素为中心的锚框的数量是 $n + m - 1 { _ { \circ } }$ 对于整个输入图像，将共生成 $w h ( n + m - 1 )$ 个锚框。上述生成锚框的方法在下面的multibox\_prior函数中实现。我们指定输入图像、尺寸列表和宽高比列表，然后此函数将返回所有的锚框。

173 https://discuss.d21.ai/t/2944

---

## 第 586 页

可以看到返回的锚框变量Y的形状是(批量大小，锚框的数量，4)。



(continues on next page)

---

## 第 587 页

(continued from previous page)



561 728



将锚框变量Y的形状更改为(图像高度，图像宽度，以同一像素为中心的锚框的数量，4)后，我们可以获得以指定像素的位置为中心的所有锚框。在接下来的内容中，我们访问以（250,250）为中心的第一个锚框。它有四个元素：锚框左上角的(x,y)轴坐标和右下角的(x,y)轴坐标。输出中两个轴的坐标各分别除以了图像的宽度和高度。





为了显示以图像中以某个像素为中心的所有锚框，定义下面的show\_bboxes函数来在图像上绘制多个边界框。



(continues on next page)

13.4. 锚框

---

## 第 588 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.4.2 交并比(IoU)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
J ( A , B ) = \frac { | A \cap B | } { | A \cup B | } .\tag{13.4.2}
$$

[图像描述] part04_34e21bb931fe5dbbe97c5070fbf30db25a2f862bcb96467920ce1efc5f964918.jpg

A plotted image of a light-brown puppy lying beside a gray tabby kitten on a white background. Colored bounding boxes are overlaid to illustrate anchor/proposal boxes in object detection, parameterized by scale `s` and aspect ratio `r`.

Visible labels (OCR):
- Cyan: `s=0.75, r=0.5`
- Blue: `s=0.75, r=1`
- Magenta: `s=0.75, r=2`
- Green: visible as `5, r=1` (likely `s=0.5, r=1`; left part obscured)
- Red: `s=0.25, r=1`

Axes show coordinates with ticks at 0, 200, 400, 600 horizontally and 200, 300, 400, 500 vertically; a `0` appears near the top-left. The boxes vary in size and aspect ratio around the puppy, with the magenta box extending over the kitten. Educational meaning: visualizing how scale and aspect-ratio parameters change bounding-box coverage.

(continued from previous page)



正如从上面代码中所看到的，变量boxes中x轴和y轴的坐标值已分别除以图像的宽度和高度。绘制锚框时，我们需要恢复它们原始的坐标值。因此，在下面定义了变量bbox\_scale。现在可以绘制出图像中所有以(250,250)为中心的锚框了。如下所示，缩放比为0.75且宽高比为1的蓝色锚框很好地围绕着图像中的狗。





13.4.2 交并比(IoU)

我们刚刚提到某个锚框“较好地”覆盖了图像中的狗。如果已知目标的真实边界框，那么这里的“好”该如何如何量化呢？直观地说，可以衡量锚框和真实边界框之间的相似性。

直观地说，可以衡量锚框和真实边界框之间的相似性。杰卡德系数（Jaccard）可以衡量两组之间的相似性。给定集合A和β，他们的杰卡德系数是他们交集的大小除以他们并集的大小：

$$
J ( A , B ) = \frac { | A \cap B | } { | A \cup B | } .\tag{13.4.2}
$$

事实上，我们可以将任何边界框的像素区域视为一组像素。通过这种方式，我们可以通过其像素集的杰卡德系数来测量两个边界框的相似性。对于两个边界框，它们的杰卡德系数通常称为交并比(intersectionoverunion，IoU)，即两个边界框相交面积与相并面积之比，如图13.4.1所示。

4.1所示。交并比的取值范围在0和1之间：0表示两个边界框无重合像素，1表示两个边界框完全重合。

---

## 第 589 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.4.1:交并比是两个边界框相交面积与相并面积之比。
Context: 13. 计算机视觉 接下来部分将使用交并比来衡量锚框和真实边界框之间、以及不同锚框之间的相似度。给定两个锚框或边界框的列表，以下box\_iou函数将在这两个列表中计算它们成对的交并比。

图13.4.1:交并比是两个边界框相交面积与相并面积之比。

接下来部分将使用交并比来衡量锚框和真实边界框之间、以及不同锚框之间的相似度。给定两个锚框或边界框的列表，以下box\_iou函数将在这两个列表中计算它们成对的交并比。



13.4.3 在训练数据中标注锚框

在训练集中，我们将每个锚框视为一个训练样本。为了训练目标检测模型，我们需要每个锚框的类别（class和偏移量（offset）标签，其中前者是与锚框相关的对象的类别，后者是真实边界框相对于锚框的偏移量。

在预测时，我们为每个图像生成多个锚框，预测所有锚框的类别和偏移量，根据预测的偏移量调整它们的位置以获得预测的边界框，最后只输出符合特定条件的预测边界框。

目标检测训练集带有真实边界框的位置及其包围物体类别的标签。要标记任何生成的锚框，我们可以参考分配到的最接近此锚框的真实边界框的位置和类别标签。下文将介绍一个算法，它能够把最接近的真实边界框

---

## 第 590 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.4.2: 将真实边界框分配给锚框。
Context: 下面用一个具体的例子来说明上述算法。如图13.4.

4.2: 将真实边界框分配给锚框。
Context: 下面用一个具体的例子来说明上述算法。如图13.4.2（左）所示，假设矩阵X中的最大值为 $x _ { 2 3 }$ ，我们将真实边界框 $B _ { 3 }$ 分配给锚框 $A _ { 2 \circ }$ 然后，我们丢弃矩阵第2行和第3列中的所有元素，在剩余元素（阴影区域）中找到最大的 $\dot { x } _ { 7 1 }$ ，然后将真实边界框 $B _ { 1 }$ 分配给锚框 $A _ { 7 }$ 。接下来，如图13.

接下来，如图13.4.2（中）所示，丢弃矩阵第7行和第1列中的所有元素，在剩余元素（阴影区域）中找到最大的 $x _ { 5 4 }$ ，然后将真实边界框 $B _ { 4 }$ 分配给锚框 $A _ { \mathrm { 5 } \mathrm { c } }$ 最后，如图13.4.

4.2（右）所示，丢弃矩阵第5行和第4列中的所有元素，在剩余元素（阴影区域）中找到最大的 $\dot { \boldsymbol { x } } _ { 9 2 }$ ，然后将真实边界框 $B _ { 2 }$ 分配给锚框 $A _ { 9 \textdegree }$ 之后，我们只需要遍历剩余的

分配给锚框。

将真实边界框分配给锚框

给定图像，假设锚框是 $A _ { 1 } , A _ { 2 } , \ldots , A _ { n _ { a } }$ ，真实边界框是 $B _ { 1 } , B _ { 2 } , \ldots , B _ { n _ { b } }$ ，其中 $n _ { a } \mathrm { ~ \geq ~ } n _ { b \mathrm { ~ \circ ~ } }$ 让我们定义一个矩阵 $\mathbf { X } \in \mathbb { R } ^ { n _ { a } \times n _ { b } }$ ，其中第i行、第j列的元素 $\boldsymbol { x } _ { i j }$ 是锚框 $A _ { i }$ 和真实边界框 $B _ { j }$ 的 $\mathrm { { I o U } _ { \mathrm { { o } } } }$ 该算法包含以下步骤。

1.

在矩阵X中找到最大的元素，并将它的行索引和列索引分别表示为 $\lvert i _ { 1 }$ 和j1。然后将真实边界框 $B _ { j _ { 1 } }$ 分配给锚框 $A _ { i _ { 1 } \circ }$ 这很直观，因为 $A _ { i _ { 1 } }$ 和 $B _ { j _ { 1 } }$ 是所有锚框和真实边界框配对中最相近的。在第一个分配完成后，丢弃矩阵中 $^ { \mathrm { f } } i _ { 1 }$ th行和 ${ | j _ { 1 } } ^ { \mathrm { t h } }$ 列中的所有元素。

2.

在矩阵X中找到剩余元素中最大的元素，并将它的行索引和列索引分别表示为 $i _ { 2 }$ 和 $j _ { 2 \mathsf { c } }$ ，我们将真实边界框 $B _ { j _ { 2 } }$ 分配给锚框 $A _ { i _ { 2 } }$ ，并丢弃矩阵中 $\lvert i _ { 2 }$ th行和 $| j _ { 2 } \rrangle$ th列中的所有元素。

3. 此时，矩阵X中两行和两列中的元素已被丢弃。我们继续，直到丢弃掉矩阵X中 $n _ { b }$ 列中的所有元素。此时已经为这 $n _ { b }$ 个锚框各自分配了一个真实边界框。

4. 只遍历剩下的 $n _ { a } - n _ { b }$ 个锚框。例如，给定任何锚框 $A _ { i } ,

只遍历剩下的 $n _ { a } - n _ { b }$ 个锚框。例如，给定任何锚框 $A _ { i } ,$ 在矩阵X的第ith行中找到与Ai的IoU最大的真实边界框 $B _ { j }$ ，只有当此 $\mathrm { I o U }$ 大于预定义的阈值时，才将 $B _ { j }$ 分配给 $A _ { i }$ o

下面用一个具体的例子来说明上述算法。如图13.4.

如图13.4.2（左）所示，假设矩阵X中的最大值为 $x _ { 2 3 }$ ，我们将真实边界框 $B _ { 3 }$ 分配给锚框 $A _ { 2 \circ }$ 然后，我们丢弃矩阵第2行和第3列中的所有元素，在剩余元素（阴影区域）中找到最大的 $\dot { x } _ { 7 1 }$ ，然后将真实边界框 $B _ { 1 }$ 分配给锚框 $A _ { 7 }$ 。接下来，如图13.4.2（中）所示，丢弃矩阵第7行和第1列中的所有元素，在剩余元素（阴影区域）中找到最大的 $x _ { 5 4 }$ ，然后将真实边界框 $B _ { 4 }$ 分配给锚框 $A _ { \mathrm { 5 } \mathrm { c } }$ 最后，如图13.4.

4.2（右）所示，丢弃矩阵第5行和第4列中的所有元素，在剩余元素（阴影区域）中找到最大的 $\dot { \boldsymbol { x } } _ { 9 2 }$ ，然后将真实边界框 $B _ { 2 }$ 分配给锚框 $A _ { 9 \textdegree }$ 之后，我们只需要遍历剩余的锚框 $A _ { 1 } , A _ { 3 } , A _ { 4 } , A _ { 6 } , A _ { 8 }$ ，然后根据阈值确定是否为它们分配真实边界框。

图13.4.2: 将真实边界框分配给锚框。

此算法在下面的assign\_anchor\_to\_bbox函数中实现。

---

## 第 591 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\left( \frac { \frac { x _ { b } - x _ { a } } { w _ { a } } - \mu _ { x } } { \sigma _ { x } } , \frac { \frac { y _ { b } - y _ { a } } { h _ { a } } - \mu _ { y } } { \sigma _ { y } } , \frac { \log \frac { w _ { b } } { w _ { a } } - \mu _ { w } } { \sigma _ { w } } , \frac { \log \frac { h _ { b } } { h _ { a } } - \mu _ { h } } { \sigma _ { h } } \right) ,\tag{13.4.3}
$$

标记类别和偏移量

现在我们可以为每个锚框标记类别和偏移量了。假设一个锚框A被分配了一个真实边界框 $B _ { \circ }$ 一方面，锚框A的类别将被标记为与B相同。另一方面，锚框A的偏移量将根据B和A中心坐标的相对位置以及这两个框的相对大小进行标记。鉴于数据集内不同的框的位置和大小不同，我们可以对那些相对位置和大小应用变换，使其获得分布更均匀且易于拟合的偏移量。这里介绍一种常见的变换。给定框A和B.中心坐标分别为 $( x _ { a } , y _ { a } ) \mathcal { \bar { H } } ( x _ { b } , y _ { b } )$ ，宽度分别为 $\scriptstyle { w _ { a } }$ 和 $w _ { b } .

y _ { b } )$ ，宽度分别为 $\scriptstyle { w _ { a } }$ 和 $w _ { b } .$ 高度分别为 $\Pi _ { a }$ 和 $\lceil h _ { b }$ ，可以将A的偏移量标记为：

$$
\left( \frac { \frac { x _ { b } - x _ { a } } { w _ { a } } - \mu _ { x } } { \sigma _ { x } } , \frac { \frac { y _ { b } - y _ { a } } { h _ { a } } - \mu _ { y } } { \sigma _ { y } } , \frac { \log \frac { w _ { b } } { w _ { a } } - \mu _ { w } } { \sigma _ { w } } , \frac { \log \frac { h _ { b } } { h _ { a } } - \mu _ { h } } { \sigma _ { h } } \right) ,\tag{13.4.3}
$$

其中常量的默认值为 $\mu _ { x } = \mu _ { y } = \mu _ { w } = \mu _ { h } = 0 ,

\tag{13.4.3}
$$

其中常量的默认值为 $\mu _ { x } = \mu _ { y } = \mu _ { w } = \mu _ { h } = 0 , \sigma _ { x } = \sigma _ { y } = 0 . 1 , \ \sigma _ { w } = \sigma _ { h } = 0 . 2 _ { \circ }$ 这种转换在下面的offset\_boxes 函数中实现。



(continues on next page)

---

## 第 592 页

(continued from previous page)

如果一个锚框没有被分配真实边界框，我们只需将锚框的类别标记为背景(background)。背景类别的锚框通常被称为负类锚框，其余的被称为正类锚框。我们使用真实边界框(1abels参数)实现以下multibox\_target函数，来标记锚框的类别和偏移量(anchors参数)。此函数将背景类别的索引设置为零，然后将新类别的整数索引递增一。

---

## 第 593 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 使用上面定义的multibox\_target函数，我们可以根据狗和猫的真实边界框，标注这些锚框的分类和偏移量。  
在这个例子中，背景、狗和猫的类索引分别为0、1和2。下面我们为锚框和真实边界框样本添加一个维度。

[图像描述] part04_a2801cdf4663be4bb267e14ea44c79de0120ce9dc01fc6108921ccdeb405edd2.jpg

The image is an object-detection diagram over a photo of a dog on the left and a cat on the right, displayed on coordinate axes roughly 0–650 horizontally and 0–550 vertically, with the y-axis origin at the top.

Visible text/labels include **“dog”**, **“cat”**, and numbered boxes **0, 1, 2, 3, 4**:
- Black boxes labeled **dog** and **cat** surround the respective animals.
- Blue box **0** covers the dog’s upper-left region.
- Green box **1** surrounds the dog’s face/head.
- Red box **2** covers the cat’s upper region.
- Purple box **3** surrounds the cat’s face.
- Cyan box **4** overlaps the cat’s body/face area.

The technical meaning is bounding-box annotation for object detection/localization: candidate or labeled regions with class names and numeric IDs plotted in image coordinates.

一个例子

下面通过一个具体的例子来说明锚框标签。我们已经为加载图像中的狗和猫定义了真实边界框，其中第一个元素是类别(0代表狗，1代表猫)，其余四个元素是左上角和右下角的 $( x , y )$ 轴坐标（范围介于0和1之间)。我们还构建了五个锚框，用左上角和右下角的坐标进行标记： $A _ { 0 } , \ldots , A _ { 4 }$ (索引从0开始)。然后我们在图像中绘制这些真实边界框和锚框。





使用上面定义的multibox\_target函数，我们可以根据狗和猫的真实边界框，标注这些锚框的分类和偏移量。  
在这个例子中，背景、狗和猫的类索引分别为0、1和2。下面我们为锚框和真实边界框样本添加一个维度。

返回的结果中有三个元素，都是张量格式。第三个元素包含标记的输入锚框的类别。

让我们根据图像中的锚框和真实边界框的位置来分析下面返回的类别标签。首先，在所有的锚框和真实边界框配对中，锚框 $A _ { 4 }$ 与猫的真实边界框的IoU是最大的。因此， $A _ { 4 }$ 的类别被标记为猫。去除包含 $A _ { 4 }$ 或猫的真实边界框的配对，在剩下的配对中，锚框 $A _ { 1 }$ 和狗的真实边界框有最大的 ${ \mathrm { I o U } } _ { \mathrm { c } }$ 因此， $A _ { 1 }$ 的类别被标记为狗。接下来，我们需要遍历剩下的三个未标记的锚框： $A _ { 0 } ,

接下来，我们需要遍历剩下的三个未标记的锚框： $A _ { 0 } , \ A _ { 2 }$ 和 $A _ { \mathrm { 3 c } }$ 对于 $A _ { 0 }$ ，与其拥有最大IoU的真实边界框的类别是狗，但IoU低于预定义的阈值(0.5)，因此该类别被标记为背景；对于 $A _ { 2 } ,$ 与其拥有最大IoU的真实边界框的类别是猫，IoU超过阈值，所以类别被标记为猫；对于 $A _ { 3 }$ 、与其拥有最大IoU的真实边界框的类别是猫，但值低于阈值，因此该类别被标记为背景。

---

## 第 594 页

返回的第二个元素是掩码（mask）变量，形状为（批量大小，锚框数的四倍）。掩码变量中的元素与每个锚框的4个偏移量一一对应。由于我们不关心对背景的检测，负类的偏移量不应影响目标函数。通过元素乘法掩码变量中的零将在计算目标函数之前过滤掉负类偏移量。

labels[1]



返回的第一个元素包含了为每个锚框标记的四个偏移值。请注意，负类锚框的偏移量被标记为零。

13.4.4 使用非极大值抑制预测边界框

在预测时，我们先为图像生成多个锚框，再为这些锚框一一预测类别和偏移量。一个预测好的边界框则根据其中某个带有预测偏移量的锚框而生成。下面我们实现了offset\_inverse函数，该函数将锚框和偏移量预测作为输入，并应用逆偏移变换来返回预测的边界框坐标。



当有许多锚框时，可能会输出许多相似的具有明显重叠的预测边界框，都围绕着同一目标。为了简化输出，我们可以使用非极大值抑制（non-maximum suppression，NMS）合并属于同一目标的类似的预测边界框。

---

## 第 595 页

以下是非极大值抑制的工作原理。对于一个预测边界框B，目标检测模型会计算每个类别的预测概率。假设最大的预测概率为p，则该概率所对应的类别B即为预测的类别。具体来说，我们将p称为预测边界框B的置信度（confidence)。在同一张图像中，所有预测的非背景边界框都按置信度降序排序，以生成列表L。然后我们通过以下步骤操作排序列表L。

1.

从L中选取置信度最高的预测边界框 $B _ { 1 }$ 作为基准，然后将所有与 $B _ { 1 }$ 的IoU超过预定阈值€的非基准预测边界框从L中移除。这时，L保留了置信度最高的预测边界框，去除了与其太过相似的其他预测边界框。简而言之，那些具有非极大值置信度的边界框被抑制了。

2. 从L中选取置信度第二高的预测边界框 $B _ { 2 }$ 作为又一个基准，然后将所有与 $B _ { 2 }$ 的IoU大于∈的非基准预测边界框从L中移除。

3.

重复上述过程，直到L中的所有预测边界框都曾被用作基准。此时，L中任意一对预测边界框的IoU都小于阈值∈；因此，没有一对边界框过于相似。

4. 输出列表L中的所有预测边界框。

以下nms函数按降序对置信度进行排序并返回其索引。



我们定义以下multibox\_detection函数来将非极大值抑制应用于预测边界框。这里的实现有点复杂，请不要担心。我们将在实现之后，马上用一个具体的例子来展示它是如何工作的。



(continues on next page)

---

## 第 596 页

(continued from previous page)



现在让我们将上述算法应用到一个带有四个锚框的具体示例中。为简单起见，我们假设预测的偏移量都是零，这意味着预测的边界框即是锚框。对于背景、狗和猫其中的每个类，我们还定义了它的预测概率。



我们可以在图像上绘制这些预测边界框和置信度。

---

## 第 597 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉 现在我们可以调用multibox\_detection函数来执行非极大值抑制，其中阈值设置为0.5。请注意，我们在示例的张量输入中添加了维度。

[图像描述] part04_56184e46384ab7289d85b0db2abc6d5165124e2b786d86f61da073806a5ae8a2.jpg

An object-detection visualization plotted on axes labeled 0–500 vertically and 0–600 horizontally. The background photo shows a light-brown puppy on the left and a gray tabby kitten on the right. Four colored bounding boxes with confidence scores are overlaid: a blue box labeled “dog=0.9,” a green box labeled “dog=0.8,” a red box labeled “dog=0.7,” and a magenta box labeled “cat=0.9.” The three dog boxes overlap heavily around the puppy, while the cat box encloses the kitten. The image illustrates detection outputs with class labels and confidence scores, including multiple overlapping detections for the same animal. Visible OCR text: “dog=0.9,” “dog=0.8,” “dog=0.7,” “cat=0.9,” plus axis tick values 0, 100, 200, 300, 400, 500 and 0, 200, 400, 600.

现在我们可以调用multibox\_detection函数来执行非极大值抑制，其中阈值设置为0.5。请注意，我们在示例的张量输入中添加了维度。

我们可以看到返回结果的形状是（批量大小，锚框的数量，6）。最内层维度中的六个元素提供了同一预测边界框的输出信息。第一个元素是预测的类索引，从0开始(0代表狗，1代表猫)，值-1表示背景或在非极大值抑制中被移除了。第二个元素是预测的边界框的置信度。其余四个元素分别是预测边界框左上角和右下角的(x,y)轴坐标(范围介于0和1之间)。





删除-1类别（背景）的预测边界框后，我们可以输出由非极大值抑制保存的最终预测边界框。

---

## 第 598 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 579 实践中，在执行非极大值抑制前，我们甚至可以将置信度较低的预测边界框移除，从而减少此算法中的计算量。我们也可以对非极大值抑制的输出结果进行后处理。例如，只保留置信度更高的结果作为最终输出。

[图像描述] part04_70878e7b1d8ea7637043b4ecaddf9683c46118a96233e554bf08616004545399.jpg

A plotting/object-detection visualization shows two animals side by side with blue bounding boxes and class-confidence labels. A light-brown puppy is on the left, enclosed by a tall blue rectangle; the label **“dog=0.9”** appears in a blue box at its upper-left corner. A gray/brown kitten with its mouth open is on the right, enclosed by a blue rectangle; the label **“cat=0.9”** appears above it. The axes show pixel-like coordinates: y-axis ticks from 0 to 500, x-axis ticks at 0, 200, 400, and 600. The image illustrates object detection output: bounding-box localization plus predicted class labels (“dog,” “cat”) and confidence scores (0.9 each).

实践中，在执行非极大值抑制前，我们甚至可以将置信度较低的预测边界框移除，从而减少此算法中的计算量。我们也可以对非极大值抑制的输出结果进行后处理。例如，只保留置信度更高的结果作为最终输出。

小结

· 我们以图像的每个像素为中心生成不同形状的锚框。

·交并比（IoU）也被称为杰卡德系数，用于衡量两个边界框的相似性。它是相交面积与相并面积的比率。

· 在训练集中，我们需要给每个锚框两种类型的标签。一个是与锚框中目标检测的类别，另一个是锚框真实相对于边界框的偏移量。

·预测期间可以使用非极大值抑制（NMS）来移除类似的预测边界框，从而简化输出。

练习

1.

在multibox\_prior函数中更改sizes和ratios的值。生成的锚框有什么变化?

2. 构建并可视化两个IoU为0.5的边界框。它们是怎样重叠的？

3. 在13.4.3节和 13.4.4节中修改变量anchors，结果如何变化?

4. 非极大值抑制是一种贪心算法，它通过移除来抑制预测的边界框。是否存在一种可能，被移除的一些框实际上是有用的？如何修改这个算法来柔和地抑制？可以参考Soft-NMS (Bodla et al., 2017)。

5. 如果非手动，非最大限度的抑制可以被学习吗？

Discussions¹74

174 https://discuss.d21.ai/t/2946

---

## 第 599 页

13.5 多尺度目标检测

在13.4节中，我们以输入图像的每个像素为中心，生成了多个锚框。基本而言，这些锚框代表了图像不同区域的样本。然而，如果为每个像素都生成的锚框，我们最终可能会得到太多需要计算的锚框。想象一个561×728的输入图像，如果以每个像素为中心生成五个形状不同的锚框，就需要在图像上标记和预测超过200万个锚框(561 × 728 × 5)。

13.5.1 多尺度锚框

减少图像上的锚框数量并不困难。比如，我们可以在输入图像中均匀采样一小部分像素，并以它们为中心生成锚框。此外，在不同尺度下，我们可以生成不同数量和不同大小的锚框。

此外，在不同尺度下，我们可以生成不同数量和不同大小的锚框。直观地说，比起较大的目标，较小的目标在图像上出现的可能性更多样。例如，1×1、1×2和2×2的目标可以分别以4、2和1种可能的方式出现在2×2图像上。因此，当使用较小的锚框检测较小的物体时，我们可以采样更多的区域，而对于较大的物体，我们可以采样较少的区域。

为了演示如何在多个尺度下生成锚框，让我们先读取一张图像。它的高度和宽度分别为561和728像素。



回想一下，在6.2节中，我们将卷积图层的二维数组输出称为特征图。通过定义特征图的形状，我们可以确定任何图像上均匀采样锚框的中心。

display\_anchors函数定义如下。

通过定义特征图的形状，我们可以确定任何图像上均匀采样锚框的中心。

display\_anchors函数定义如下。我们在特征图（fmap）上生成锚框（anchors），每个单位（像素）作为锚框的中心。由于锚框中的(x,y)轴坐标值（anchors）已经被除以特征图（fmap）的宽度和高度，因此这些值介于0和1之间，表示特征图中锚框的相对位置。

由于锚框（anchors）的中心分布于特征图（fmap）上的所有单位，因此这些中心必须根据其相对空间位置在任何输入图像上均匀分布。更具体地说，给定特征图的宽度和高度fmap\_w和fmap\_h，以下函数将均匀地对任何输入图像中fmap\_h行和fmap\_w列中的像素进行采样。

以这些均匀采样的像素为中心，将会生成大小为s（假设列表s的长度为1）且宽高比（ratios）不同的锚框。



(continues on next page)

---

## 第 600 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 然后，我们将特征图的高度和宽度减小一半，然后使用较大的锚框来检测较大的目标。当尺度设置为0.4时，一些锚框将彼此重叠。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 最后，我们进一步将特征图的高度和宽度减小一半，然后将锚框的尺度增加到0.8。此时，锚框的中心即是图像的中心。

[图像描述] part04_0bc3bf3a4445e9e710bd86d9e3b414840be69a3d7700b9f7425a7c987caedc62.jpg

A photograph of two cats—one light orange/brown and one gray/tabby—is overlaid with a regular grid of colored bounding boxes (red, green, blue, cyan, magenta). The boxes vary in size and position around evenly spaced centers across the image. The plot has inverted y-axis labels **0, 100, 200, 300, 400, 500** and x-axis labels **0, 200, 400, 600**; no other visible text is present. Technically, this resembles an object-detection visualization of anchor boxes or prior boxes: multiple candidate regions at different scales/locations tiled over an image, typically used to match objects during training in models such as Faster R-CNN, SSD, or YOLO-style detectors. The cats are partially obscured by the dense colored rectangles, illustrating how anchor proposals cover an image.

[图像描述] part04_f64972f34c29675f4802a82854df4457c823e9eaa992056701795593115b2976.jpg

A rectangular plot showing a photo of a light-brown puppy on the left and a tabby kitten on the right against a white background. The image is overlaid with several thick colored rectangular bounding boxes—red, blue, green, magenta/purple, and cyan—at different positions and scales, overlapping around the animals and image regions. The axes are visible: the vertical axis is labeled 0 at the top and 100, 200, 300, 400, 500 downward; the horizontal axis is labeled 0, 200, 400, 600. No other text or labels are visible. The image illustrates bounding-box annotations/candidate object-localization boxes in computer vision, showing how regions around objects can be marked with rectangles.

(continued from previous page)

首先，让我们考虑探测小目标。为了在显示时更容易分辨，在这里具有不同中心的锚框不会重叠：锚框的尺度设置为0.15，特征图的高度和宽度设置为4。我们可以看到，图像上4行和4列的锚框的中心是均匀分布的。





然后，我们将特征图的高度和宽度减小一半，然后使用较大的锚框来检测较大的目标。当尺度设置为0.4时，一些锚框将彼此重叠。





最后，我们进一步将特征图的高度和宽度减小一半，然后将锚框的尺度增加到0.8。此时，锚框的中心即是图像的中心。

---

## 第 601 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉 13.5.2 多尺度检测

[图像描述] part04_23340d323ab672d745c63cc55e2b6fd86d22d2fb60778b0827e8c689b6de58ab.jpg

A coordinate plot overlaid on a photo of a light-brown puppy (left) and a gray tabby kitten with its mouth open (right). The y-axis runs from 0 at top to 500 below, and the x-axis shows ticks at 0, 200, 400, and 600. A thick blue rectangle bounds both animals, roughly spanning x≈100–680 and y≈65–510. Two red vertical lines cross the image near x≈150 and x≈580; two green horizontal lines cross near y≈110 and y≈440. Visible text is limited to axis tick labels: 0, 100, 200, 300, 400, 500 on the y-axis and 0, 200, 400, 600 on the x-axis. The image illustrates image-coordinate systems and bounding-box annotation in computer vision/object detection.

13.5.2 多尺度检测

既然我们已经生成了多尺度的锚框，我们就将使用它们来检测不同尺度下各种大小的目标。下面，我们介绍一种基于CNN的多尺度目标检测方法，将在13.7节中实现。

在某种规模上，假设我们有c张形状为h×w的特征图。使用13.5.1节中的方法，我们生成了hw组锚框，其中每组都有a个中心相同的锚框。例如，在13.5.1节实验的第一个尺度上，给定10个（通道数量）4×4的特征图，我们生成了16组锚框，每组包含3个中心相同的锚框。接下来，每个锚框都根据真实值边界框来标记了类和偏移量。

接下来，每个锚框都根据真实值边界框来标记了类和偏移量。在当前尺度下，目标检测模型需要预测输入图像上hw组锚框类别和偏移量，其中不同组锚框具有不同的中心。

假设此处的c张特征图是CNN基于输入图像的正向传播算法获得的中间输出。既然每张特征图上都有hw个不同的空间位置，那么相同空间位置可以看作含有c个单元。根据6.2节中对感受野的定义，特征图在相同空间位置的c个单元在输入图像上的感受野相同：它们表征了同一感受野内的输入图像信息。因此，我们可以将特征图在同一空间位置的c个单元变换为使用此空间位置生成的a个锚框类别和偏移量。

因此，我们可以将特征图在同一空间位置的c个单元变换为使用此空间位置生成的a个锚框类别和偏移量。本质上，我们用输入图像在某个感受野区域内的信息，来预测输入图像上与该区域位置相近的锚框类别和偏移量。

当不同层的特征图在输入图像上分别拥有不同大小的感受野时，它们可以用于检测不同大小的目标。例如，我们可以设计一个神经网络，其中靠近输出层的特征图单元具有更宽的感受野，这样它们就可以从输入图像中检测到较大的目标。

简言之，我们可以利用深层神经网络在多个层次上对图像进行分层表示，从而实现多尺度目标检测。在13.7节，我们将通过一个具体的例子来说明它是如何工作的。

---

## 第 602 页

小结

·在多个尺度下，我们可以生成不同尺寸的锚框来检测不同尺寸的目标。

·通过定义特征图的形状，我们可以决定任何图像上均匀采样的锚框的中心。

· 我们使用输入图像在某个感受野区域内的信息，来预测输入图像上与该区域位置相近的锚框类别和偏移量。

·我们可以通过深入学习，在多个层次上的图像分层表示进行多尺度目标检测。

练习

1. 根据我们在7.1节中的讨论，深度神经网络学习图像特征级别抽象层次，随网络深度的增加而升级。在多尺度目标检测中，不同尺度的特征映射是否对应于不同的抽象层次？为什么？

2.

在13.5.1节中的实验里的第一个尺度（fmap\_w=4，fmap\_h=4）下，生成可能重叠的均匀分布的锚框。

3.

给定形状为 $1 \times c \times h \times w$ 的特征图变量，其中c、h和w分别是特征图的通道数、高度和宽度。怎样才能将这个变量转换为锚框类别和偏移量？输出的形状是什么？

Discussions¹75

13.6 目标检测数据集

目标检测领域没有像MNIST和Fashion-MNIST那样的小数据集。为了快速测试目标检测模型，我们收集并标记了一个小型数据集。首先，我们拍摄了一组香蕉的照片，并生成了1000张不同角度和大小的香蕉图像。然后，我们在一些背景图片的随机位置上放一张香蕉的图像。最后，我们在图片上为这些香蕉标记了边界框。

13.6.1 下载数据集

包含所有图像和CSV标签文件的香蕉检测数据集可以直接从互联网下载。

175 https://discuss.d21.ai/t/2948

---

## 第 603 页

13.6.2 读取数据集

通过read\_data\_bananas函数，我们读取香蕉检测数据集。该数据集包括一个的CSV文件，内含目标类别标签和位于左上角和右下角的真实边界框坐标。



通过使用read\_data\_bananas函数读取图像和标签，以下BananasDataset类别将允许我们创建一个自定义Dataset实例来加载香蕉检测数据集。



(continues on next page)

---

## 第 604 页

(continued from previous page)



最后，我们定义1oad\_data\_bananas函数，来为训练集和测试集返回两个数据加载器实例。对于测试集，无须按随机顺序读取它。



让我们读取一个小批量，并打印其中的图像和标签的形状。图像的小批量的形状为（批量大小、通道数、高度、宽度），看起来很眼熟：它与我们之前图像分类任务中的相同。标签的小批量的形状为（批量大小，m，5)，其中m是数据集的任何图像中边界框可能出现的最大数量。

小批量计算虽然高效，但它要求每张图像含有相同数量的边界框，以便放在同一个批量中。通常来说，图像可能拥有不同数量个边界框；因此，在达到m之前，边界框少于m的图像将被非法边界框填充。

这样，每个边界框的标签将被长度为5的数组表示。数组中的第一个元素是边界框中对象的类别，其中-1表示用于填充的非法边界框。数组的其余四个元素是边界框左上角和右下角的（x，y）坐标值（值域在0～1之间)。对于香蕉数据集而言，由于每张图像上只有一个边界框，因此m=1。

---

## 第 605 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part04_218ec42b025cfbd4f0dc3eb2d62e88ae93dc865426be42db74b408db8eafad1d.jpg

A 2×5 grid of unrelated color photographs: top row shows a rocky river and forest, sliced mango and red fruit in a basket, a green forest trail, a waterfall at night with lights, and a mountain lake reflection. Bottom row shows watermelon slices on a plate, a yellow flower, a forest waterfall, a blue bird on a flowering branch, and a brown bear by water.

Every panel contains the same overlay: a small white square outline with a yellow crescent/C-shaped symbol inside, positioned at different locations. No readable text or OCR is visible. The collage appears to demonstrate a repeated visual marker across diverse image categories, likely for image watermarking, detection, or annotation, but no labels explain its exact technical purpose.

13.6.3 演示

让我们展示10幅带有真实边界框的图像。我们可以看到在所有这些图像中香蕉的旋转角度、大小和位置都有所不同。当然，这只是一个简单的人工数据集，实践中真实世界的数据集通常要复杂得多。

小结

· 我们收集的香蕉检测数据集可用于演示目标检测模型。

·用于目标检测的数据加载与图像分类的数据加载类似。但是，在目标检测中，标签还包含真实边界框的信息，它不出现在图像分类中。

练习

1. 在香蕉检测数据集中演示其他带有真实边界框的图像。它们在边界框和目标方面有什么不同?

2.假设我们想要将数据增强（例如随机裁剪）应用于目标检测。它与图像分类中的有什么不同？提示：如果裁剪的图像只包含物体的一小部分会怎样？



176https://discuss.d21.ai/t/3202

---

## 第 606 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.7.1:单发多框检测模型主要由一个基础网络块和若干多尺度特征块串联而成。
Context: 回想一下在13.5节中，通过深度神经网络分层表示图像的多尺度目标检测的设计。由于接近图13.7.

5节中，通过深度神经网络分层表示图像的多尺度目标检测的设计。由于接近图13.7.1顶部的多尺度特征图较小，但具有较大的感受野，它们适合检测较少但较大的物体。简而言之，通过多尺度特征块单发多框检测生成不同大小的锚框，并通过预测边界框的类别和偏移量来检测大小不同的目标，因此这是一个多尺度目标检测模型。 588

13.7 单发多框检测（SSD）

在13.3节—13.6节中，我们分别介绍了边界框、锚框、多尺度目标检测和用于目标检测的数据集。现在我们已经准备好使用这样的背景知识来设计一个目标检测模型：单发多框检测（SSD）(Liu et al.,2016)。该模型简单、快速且被广泛使用。尽管这只是其中一种目标检测模型，但本节中的一些设计原则和实现细节也适用于其他模型。

13.7.1 模型

图13.7.1描述了单发多框检测模型的设计。此模型主要由基础网络组成，其后是几个多尺度特征块。基本网络用于从输入图像中提取特征，因此它可以使用深度卷积神经网络。

基本网络用于从输入图像中提取特征，因此它可以使用深度卷积神经网络。单发多框检测论文中选用了在分类层之前截断的VGG(Liu et al., 2016)，现在也常用ResNet替代。我们可以设计基础网络，使它输出的高和宽较大。这样一来，基于该特征图生成的锚框数量较多，可以用来检测尺寸较小的目标。接下来的每个多尺度特征块将上一层提供的特征图的高和宽缩小(如减半)，并使特征图中每个单元在输入图像上的感受野变得更广阔

回想一下在13.5节中，通过深度神经网络分层表示图像的多尺度目标检测的设计。由于接近图13.7.

5节中，通过深度神经网络分层表示图像的多尺度目标检测的设计。由于接近图13.7.1顶部的多尺度特征图较小，但具有较大的感受野，它们适合检测较少但较大的物体。简而言之，通过多尺度特征块单发多框检测生成不同大小的锚框，并通过预测边界框的类别和偏移量来检测大小不同的目标，因此这是一个多尺度目标检测模型。

图13.7.1:单发多框检测模型主要由一个基础网络块和若干多尺度特征块串联而成。

---

## 第 607 页

类别预测层

设目标类别的数量为q。这样一来，锚框有q+1个类别，其中0类是背景。在某个尺度下，设特征图的高和宽分别为h和w。如果以其中每个单元为中心生成a个锚框，那么我们需要对hwa个锚框进行分类。如果使用全连接层作为输出，很容易导致模型参数过多。回忆7.3节一节介绍的使用卷积层的通道来输出类别预测的方法，单发多框检测采用同样的方法来降低模型复杂度。

具体来说，类别预测层使用一个保持输入高和宽的卷积层。这样一来，输出和输入在特征图宽和高上的空间坐标一一对应。

这样一来，输出和输入在特征图宽和高上的空间坐标一一对应。考虑输出和输入同一空间坐标（x、y)：输出特征图上（x、y）坐标的通道里包含了以输入特征图（x、y）坐标为中心生成的所有锚框的类别预测。因此输出通道数为a(q +1)，其中索引为i(q +1)+ j$( 0 \leq j \leq q )$ 的通道代表了索引为i的锚框有关类别索引为j的预测。

在下面，我们定义了这样一个类别预测层，通过参数num\_anchors和num\_classes分别指定了a和q。该图层使用填充为1的3×3的卷积层。此卷积层的输入和输出的宽度和高度保持不变。

该图层使用填充为1的3×3的卷积层。此卷积层的输入和输出的宽度和高度保持不变。



边界框预测层

边界框预测层的设计与类别预测层的设计类似。唯一不同的是，这里需要为每个锚框预测4个偏移量，而不是q+1个类别。

连结多尺度的预测

正如我们所提到的，单发多框检测使用多尺度特征图来生成锚框并预测其类别和偏移量。在不同的尺度下，特征图的形状或以同一单元为中心的锚框的数量可能会有所不同。因此，不同尺度下预测输出的形状可能会有所不同。

在以下示例中，我们为同一个小批量构建两个不同比例（Y1和Y2）的特征图，其中Y2的高度和宽度是Y1的一半。以类别预测为例，假设Y1和Y2的每个单元分别生成了5个和3个锚框。进一步假设目标类别的数量为10，对

---

## 第 608 页

于特征图Y1和Y2，类别预测输出中的通道数分别为5×(10+1)=55和3×(10+1)= 33，其中任一输出的形状是(批量大小，通道数，高度，宽度)。





正如我们所看到的，除了批量大小这一维度外，其他三个维度都具有不同的尺寸。为了将这两个预测输出链接起来以提高计算效率，我们将把这些张量转换为更一致的格式。

通道维包含中心相同的锚框的预测结果。我们首先将通道维移到最后一维。因为不同尺度下批量大小仍保持不变，我们可以将预测结果转成二维的（批量大小，高×宽×通道数）的格式，以方便之后在维度1上的连结。

这样一来，尽管Y1和Y2在通道数、高度和宽度方面具有不同的大小，我们仍然可以在同一个小批量的两个不同尺度上连接这两个预测输出。



torch.Size([2, 25300])

高和宽减半块

为了在多个尺度下检测目标，我们在下面定义了高和宽减半块down\_sample\_blk，该模块将输入特征图的高度和宽度减半。事实上，该块应用了在subsec\_vgg-blocks中的VGG模块设计。更具体地说，每个高和宽减半块由两个填充为1的3×3的卷积层、以及步幅为2的2×2最大汇聚层组成。我们知道，填充为1的3×3卷积层不改变特征图的形状。

我们知道，填充为1的3×3卷积层不改变特征图的形状。但是，其后的2×2的最大汇聚层将输入特征图的高度和宽度减少了一半。对于此高和宽减半块的输入和输出特征图，因为1×2+(3－1)+(3−1)=6，所以输出中的每个单元在输入上都有一个6×6的感受野。因此，高和宽减半块会扩大每个单元在其输出特征图中的感受野。

---

## 第 609 页

在以下示例中，我们构建的高和宽减半块会更改输入通道的数量，并将输入特征图的高度和宽度减半。





基本网络块

基本网络块用于从输入图像中抽取特征。为了计算简洁，我们构造了一个小的基础网络，该网络串联3个高和宽减半块，并逐步将通道数翻倍。给定输入图像的形状为256×256，此基本网络块输出的特征图形状为32×32(256/23 = 32)。

---

## 第 610 页

完整的模型

完整的单发多框检测模型由五个模块组成。每个块生成的特征图既用于生成锚框，又用于预测这些锚框的类别和偏移量。在这五个模块中，第一个是基本网络块，第二个到第四个是高和宽减半块，最后一个模块使用全局最大池将高度和宽度都降到1。从技术上讲，第二到第五个区块都是图13.7.1中的多尺度特征块。



现在我们为每个块定义前向传播。与图像分类任务不同，此处的输出包括：CNN特征图Y；在当前尺度下根据Y生成的锚框；预测的这些锚框的类别和偏移量(基于Y)。

回想一下，在图13.7.1中，一个较接近顶部的多尺度特征块是用于检测较大目标的，因此需要生成更大的锚框。在上面的前向传播中，在每个多尺度特征块上，我们通过调用的multibox\_prior函数（见13.4节）的sizes参数传递两个比例值的列表。在下面，0.2和1.05之间的区间被均匀分成五个部分，以确定五个模块的在不同尺度下的较小值：0.2、0.37、0.54、0.71和0.88。之后，他们较大的值由√0.2×0.37=0.272、√0.37×0.54=0.447等给出。



现在，我们就可以按如下方式定义完整的模型TinySSD了。



(continues on next page)

---

## 第 611 页

(continued from previous page)



我们创建一个模型实例，然后使用它对一个256×256像素的小批量图像x执行前向传播。

如本节前面部分所示，第一个模块输出特征图的形状为32×32。回想一下，第二到第四个模块为高和宽减半块，第五个模块为全局汇聚层。由于以特征图的每个单元为中心有4个锚框生成，因此在所有五个尺度下，每个图像总共生成(322 + 162 + 82 + 42 + 1) × 4 = 5444个锚框。

---

## 第 612 页

13.7.2 训练模型

现在，我们将描述如何训练用于目标检测的单发多框检测模型。

读取数据集和初始化

首先，让我们读取13.6节中描述的香蕉检测数据集。





香蕉检测数据集中，目标的类别数为1。定义好模型后，我们需要初始化其参数并定义优化算法。

香蕉检测数据集中，目标的类别数为1。定义好模型后，我们需要初始化其参数并定义优化算法。



定义损失函数和评价函数

目标检测有两种类型的损失。第一种有关锚框类别的损失：我们可以简单地复用之前图像分类问题里一直使用的交叉熵损失函数来计算；第二种有关正类锚框偏移量的损失：预测偏移量是一个回归问题。但是，对于这个回归问题，我们在这里不使用3.1.3节中描述的平方损失，而是使用L₁范数损失，即预测值和真实值之差的绝对值。掩码变量bbox masks令负类锚框和填充锚框不参与损失的计算。最后，我们将锚框类别和偏移量的损失相加，以获得模型的最终损失函数。

我们可以沿用准确率评价分类结果。由于偏移量使用了L₁范数损失，我们使用平均绝对误差来评价边界框的预测结果。这些预测结果是从生成的锚框及其预测偏移量中获得的。

---

## 第 613 页

训练模型

在训练模型时,我们需要在模型的前向传播过程中生成多尺度锚框(anchors),并预测其类别(cls\_preds)和偏移量(bbox\_preds)。然后，我们根据标签信息Y为生成的锚框标记类别(cls\_labels)和偏移量(bbox\_labels)。最后，我们根据类别和偏移量的预测和标注值计算损失函数。为了代码简洁，这里没有评价测试数据集。



(continues on next page)

---

## 第 614 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.7.3 预测目标

[图像描述] part04_9bb6d6b83bc883a77757aafd8782f74b4e8ea13ebee526d055b1ca58c84fd031.jpg

Line graph plotting training metrics over epochs. Visible text: x-axis label “epoch” with ticks 5, 10, 15, 20; y-axis tick labels “0.005,” “0.010,” “0.015,” “0.020”; legend entries “class error” for a solid blue line and “bbox mae” for a dashed magenta line. The blue class-error line starts near 0.020 at epoch 1, drops sharply by about epoch 3 to near 0.005, then declines slowly. The dashed bbox MAE line starts around 0.0055 and decreases gradually; after the initial drop, the two curves nearly overlap and end near 0.003 at epoch 20. The grid helps compare values. Technically, this is a training diagnostic plot likely for an object-detection model, showing classification error and bounding-box mean absolute error converging over epochs.

(continued from previous page)







13.7.3 预测目标

在预测阶段，我们希望能把图像里面所有我们感兴趣的目标检测出来。在下面，我们读取并调整测试图像的大小，然后将其转成卷积层需要的四维格式。



使用下面的multibox\_detection函数，我们可以根据锚框及其预测偏移量得到预测边界框。然后，通过非极大值抑制来移除相似的预测边界框。



最后，我们筛选所有置信度不低于0.9的边界框，做为最终输出。

---

## 第 615 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part04_e87dbb8cd349118ebff7c2f971ba5b85429fbaee44d433b973d1ee53dc96b353.jpg

A brown bear stands in a grassy area beside water. The image is overlaid with four white bounding boxes highlighting digitally inserted yellow banana shapes: one near the bear’s upper right/ear area labeled **1.00**, one on the bear’s lower-left leg labeled **1.00**, one near the bear’s chest labeled **1.00**, and one over the grass at right labeled **0.98**. The plot has coordinate axes with visible tick labels **0, 50, 100, 150, 200, 250** on both axes. Educational/technical meaning: a computer-vision object-detection visualization showing bounding boxes and confidence scores; the incongruous bananas suggest a test or adversarial image used to evaluate detection model behavior.

小结

· 单发多框检测是一种多尺度目标检测模型。基于基础网络块和各个多尺度特征块，单发多框检测生成不同数量和不同大小的锚框，并通过预测这些锚框的类别和偏移量检测不同大小的目标。

· 在训练单发多框检测模型时，损失函数是根据锚框的类别和偏移量的预测及标注值计算得出的。

---

## 第 616 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x ) = \left\{ \begin{array} { l l } { ( \sigma x ) ^ { 2 } / 2 , } & { \mathrm { i f ~ } | x | < 1 / \sigma ^ { 2 } } \\
 { | x | - 0 . 5 / \sigma ^ { 2 } , } & { \mathrm { o t h e r w i s e } } \end{array} \right.\tag{13.7.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \alpha ( 1 - p _ { j } ) ^ { \gamma } \log p _ { j } .\tag{13.7.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 此外，在类别预测时，实验中使用了交叉熵损失：设真实类别 $| j |$ 的预测概率是 $p _ { j }$ ，交叉熵损失为 $- \log p _ { j \mathfrak { c } }$ 我们还可以使用焦点损失 (Lin et al., 2017)。给定超参数 $\gamma > 0 \hbar \mathbb { I } \alpha > 0 .$ ，此损失的定义为：

[图像描述] part04_3e57cfc94efb04f83996b145fc6f534792cc63bdc4f1eabe2ff6d3c061458de3.jpg

Line plot comparing three symmetric, V-shaped curves that all reach a minimum of 0 at x = 0. The legend shows: solid blue “sigma=10.0,” dashed orange “sigma=1.0,” and dash-dot green “sigma=0.5.” The vertical axis ranges from 0.0 to 2.0 in 0.5 increments; the horizontal axis is labeled at −2, −1, 0, 1, and 2. The blue curve is steepest, reaching about 2.0 at x = −2 and about 1.9 at x = 2. The orange curve is intermediate, peaking near 1.5 at x = −2 and 1.4 at x = 2. The green curve is shallowest, near 0.5 at x = −2 and 0.4 at x = 2, with a rounded minimum near 0. Educational meaning: the plot illustrates how the parameter sigma controls the steepness/magnitude of a penalty or loss function around zero.

练习

1. 能通过改进损失函数来改进单发多框检测吗？例如，将预测偏移量用到的 $L _ { ☉ }$ 范数损失替换为平滑 $\mathrm { \Delta L _ { 1 } }$ 范数损失。它在零点附近使用平方函数从而更加平滑，这是通过一个超参数σ来控制平滑区域的：

$$
f ( x ) = \left\{ \begin{array} { l l } { ( \sigma x ) ^ { 2 } / 2 , } & { \mathrm { i f ~ } | x | < 1 / \sigma ^ { 2 } } \\
 { | x | - 0 . 5 / \sigma ^ { 2 } , } & { \mathrm { o t h e r w i s e } } \end{array} \right.\tag{13.7.1}
$$

当σ非常大时，这种损失类似于 $L _ { 1 }$ 范数损失。当它的值较小时，损失函数较平滑。

此外，在类别预测时，实验中使用了交叉熵损失：设真实类别 $| j |$ 的预测概率是 $p _ { j }$ ，交叉熵损失为 $- \log p _ { j \mathfrak { c } }$ 我们还可以使用焦点损失 (Lin et al., 2017)。给定超参数 $\gamma > 0 \hbar \mathbb { I } \alpha > 0 .$ ，此损失的定义为：

$$
- \alpha ( 1 - p _ { j } ) ^ { \gamma } \log p _ { j } .\tag{13.7.2}
$$

可以看到，增大 $\cdot \gamma$ 可以有效地减少正类预测概率较大时（例如 $| p _ { j } > 0 . 5 )$ 的相对损失，因此训练可以更集中在那些错误分类的困难示例 $\mathrm { { \perp } } _ { \circ }$

---

## 第 617 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 2. 由于篇幅限制，我们在本节中省略了单发多框检测模型的一些实现细节。能否从以下几个方面进一步改进模型:

[图像描述] part04_0f3a613ff858163444f6dc6162b5d9e1bb22df1e9c92bc86e7f7723d345347a2.jpg

Line plot showing three decreasing convex curves over x from 0.0 to 1.0; y-axis ticks are 0, 1, 2, 3, 4. All curves begin near y≈4.7 at x=0 and approach 0 near x=1.0. The legend (upper right) reads: **gamma=0.0** (solid blue), **gamma=1.0** (dashed orange), and **gamma=5.0** (dash-dot green). The green curve decays fastest, orange is intermediate, and blue decays slowest. Axes have no labels or title. The plot illustrates how increasing the parameter **gamma** increases the decay rate of a function, a common technical/educational visualization of parameter-dependent exponential-like decay.

2. 由于篇幅限制，我们在本节中省略了单发多框检测模型的一些实现细节。能否从以下几个方面进一步改进模型:

1. 当目标比图像小得多时，模型可以将输入图像调大；

2. 通常会存在大量的负锚框。为了使类别分布更加平衡，我们可以将负锚框的高和宽减半；

3. 在损失函数中，给类别损失和偏移损失设置不同比重的超参数；

4.

在损失函数中，给类别损失和偏移损失设置不同比重的超参数；

4. 使用其他方法评估目标检测模型，例如单发多框检测论文(Liu et al., 2016)中的方法。Discussions177

13.8 区域卷积神经网络（R-CNN）系列

除了13.7节中描述的单发多框检测之外,区域卷积神经网络(region-based CNN或regions with CNN features,R-CNN）(Girshick et al.,2014)也是将深度模型应用于目标检测的开创性工作之一。本节将介绍R-CNN及其一系列改进方法：快速的R-CNN(Fast R-CNN）(Girshick, 2015)、更快的R-CNN(Faster R-CNN）(Ren et al.,2015)和掩码R-CNN(Mask R-CNN）(He et al.,2017)。限于篇幅，我们只着重介绍这些模型的设计思路。

---

## 第 618 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.8.1: R-CNN模型
Context: R-CNN首先从输入图像中选取若于（例如2000个）提议区域（如锚框也是一种选取方法)，并标注它们的类别和边界框(如偏移量)。(Girshick et al.,2014)然后，用卷积神经网络对每个提议区域进行前向传播以抽取其特征。接下来，我们用每个提议区域的特征来预测类别和边界框。 图13.8.1展示了R-CNN模型。具体来说，R-CNN包括以下四个步骤：

13.8.1 R-CNN

R-CNN首先从输入图像中选取若于（例如2000个）提议区域（如锚框也是一种选取方法)，并标注它们的类别和边界框(如偏移量)。(Girshick et al.,2014)然后，用卷积神经网络对每个提议区域进行前向传播以抽取其特征。接下来，我们用每个提议区域的特征来预测类别和边界框。

图13.8.1: R-CNN模型

图13.8.1展示了R-CNN模型。具体来说，R-CNN包括以下四个步骤：

1. 对输入图像使用选择性搜索来选取多个高质量的提议区域(Uijlings et al., 2013)。这些提议区域通常是在多个尺度下选取的，并具有不同的形状和大小。每个提议区域都将被标注类别和真实边界框；

2.

选择一个预训练的卷积神经网络，并将其在输出层之前截断。将每个提议区域变形为网络需要的输入尺寸，并通过前向传播输出抽取的提议区域特征；

3. 将每个提议区域的特征连同其标注的类别作为一个样本。训练多个支持向量机对目标分类，其中每个支持向量机用来判断样本是否属于某一个类别;

4.

将每个提议区域的特征连同其标注的边界框作为一个样本，训练线性回归模型来预测真实边界框。

尽管R-CNN模型通过预训练的卷积神经网络有效地抽取了图像特征，但它的速度很慢。想象一下，我们可能从一张图像中选出上千个提议区域，这需要上千次的卷积神经网络的前向传播来执行目标检测。这种庞大的计算量使得R-CNN在现实世界中难以被广泛应用。

---

## 第 619 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.8.2: Fast R-CNN模型
Context: R-CNN的主要性能瓶颈在于，对每个提议区域，卷积神经网络的前向传播是独立的，而没有共享计算。由于这些区域通常有重叠，独立的特征抽取会导致重复的计算。Fast R-CNN(Girshick,2015)对R-CNN的主要改进之一，是仅在整张图象上执行卷积神经网络的前向传播。 图13.8.2中描述了FastR-CNN模型。它的主要计算如下：

13.8.2 Fast R-CNN

R-CNN的主要性能瓶颈在于，对每个提议区域，卷积神经网络的前向传播是独立的，而没有共享计算。由于这些区域通常有重叠，独立的特征抽取会导致重复的计算。Fast R-CNN(Girshick,2015)对R-CNN的主要改进之一，是仅在整张图象上执行卷积神经网络的前向传播。

图13.8.2: Fast R-CNN模型

图13.8.2中描述了FastR-CNN模型。它的主要计算如下：

1.

与R-CNN相比，FastR-CNN用来提取特征的卷积神经网络的输入是整个图像，而不是各个提议区域。此外，这个网络通常会参与训练。设输入为一张图像，将卷积神经网络的输出的形状记为1 $\times \ c \times h _ { 1 } \times w _ { 1 }$

2.

假设选择性搜索生成了n个提议区域。这些形状各异的提议区域在卷积神经网络的输出上分别标出了形状各异的兴趣区域。然后，这些感兴趣的区域需要进一步抽取出形状相同的特征（比如指定高度 $h _ { 2 }$ 和宽度 $w _ { 2 } )$ ，以便于连结后输出。为了实现这一目标，FastR-CNN引入了兴趣区域汇聚层(RoIpooling):将卷积神经网络的输出和提议区域作为输入，输出连结后的各个提议区域抽取的特征，形状为 $n \times c \times h _ { 2 } \times w _ { 2 }$

3. 通过全连接层将输出形状变换为 $\textstyle | n \times d ,$ 其中超参数d取决于模型设计；

4.

通过全连接层将输出形状变换为 $\textstyle | n \times d ,$ 其中超参数d取决于模型设计；

4. 预测n个提议区域中每个区域的类别和边界框。更具体地说，在预测类别和边界框时，将全连接层的输出分别转换为形状 ${ \mathfrak { H } } n \times q \ ( q$ 是类别的数量）的输出和形状为n×4的输出。其中预测类别时使用softmax回归。

在Fast R-CNN中提出的兴趣区域汇聚层与 $6 . 5$ 节中介绍的汇聚层有所不同。在汇聚层中，我们通过设置汇聚窗口、填充和步幅的大小来间接控制输出形状。而兴趣区域汇聚层对每个区域的输出形状是可以直接指定的。

而兴趣区域汇聚层对每个区域的输出形状是可以直接指定的。

例如，指定每个区域输出的高和宽分别为 $h _ { 2 } \Re \mathbb { I } w _ { 2 \circ }$ 对于任何形状为 $h \times w$ 的兴趣区域窗口，该窗口将被划分为 $h _ { 2 } \times w _ { 2 }$ 子窗口网格，其中每个子窗口的大小约为 $( h / h _ { 2 } ) \times ( w / w _ { 2 } )$ 。在实践中，任何子窗口的高度和宽度都应向上取整，其中的最大元素作为该子窗口的输出。因此，兴趣区域汇聚层可从形状各异的兴趣区域中均抽取出形状相同的特征。

作为说明性示例，图13.8.

作为说明性示例，图13.8.3中提到，在4×4的输入中，我们选取了左上角3×3的兴趣区域。对于该兴趣区域，我们通过2×2的兴趣区域汇聚层得到一个2×2的输出。请注意，四个划分后的子窗口中分别含有元素0、1、4、5(5最大)；2、6(6最大)；8、9(9最大)；以及10。

---

## 第 620 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.8.3:一个2×2的兴趣区域汇聚层
Context: 601 下面，我们演示了兴趣区域汇聚层的计算方法。假设卷积神经网络抽取的特征x的高度和宽度都是4，且只有单通道。

图13.8.3:一个2×2的兴趣区域汇聚层

下面，我们演示了兴趣区域汇聚层的计算方法。假设卷积神经网络抽取的特征x的高度和宽度都是4，且只有单通道。



让我们进一步假设输入图像的高度和宽度都是40像素，且选择性搜索在此图像上生成了两个提议区域。每个区域由5个元素表示：区域目标类别、左上角和右下角的(x,y)坐标。

由于x的高和宽是输入图像高和宽的1/10,因此，两个提议区域的坐标先按spatial\_scale乘以0.1。然后，在x上分别标出这两个兴趣区域X[：，：，0:3，0:3]和X[：，：，1:4，0:4]。最后，在2×2的兴趣区域汇聚层中，每个兴趣区域被划分为子窗口网格，并进一步抽取相同形状2×2的特征。

---

## 第 621 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.8.4: Faster R-CNN 模型
Context: 为了较精确地检测目标结果，Fast R-CNN模型通常需要在选择性搜索中生成大量的提议区域。Faster R-CNN(Ren et al., 2015)提出将选择性搜索替换为区域提议网络(region proposal network)，从而减少提议区域的生成数量，并保证目标检测的精度。 图13.8.4描述了Faster R-CNN模型。与Fast R-CNN相比，Faster R-CNN只将生成提议区域的方法从选择性搜索改为了区域提议网络，模型的其余部分保持不变。具体来说，区域提议网络的计算步骤如下：

13.8.3 Faster R-CNN

为了较精确地检测目标结果，Fast R-CNN模型通常需要在选择性搜索中生成大量的提议区域。Faster R-CNN(Ren et al., 2015)提出将选择性搜索替换为区域提议网络(region proposal network)，从而减少提议区域的生成数量，并保证目标检测的精度。

图13.8.4: Faster R-CNN 模型

图13.8.4描述了Faster R-CNN模型。与Fast R-CNN相比，Faster R-CNN只将生成提议区域的方法从选择性搜索改为了区域提议网络，模型的其余部分保持不变。具体来说，区域提议网络的计算步骤如下：

1. 使用填充为1的3×3的卷积层变换卷积神经网络的输出，并将输出通道数记为c。这样，卷积神经网络为图像抽取的特征图中的每个单元均得到一个长度为c的新特征。

2.

以特征图的每个像素为中心，生成多个不同大小和宽高比的锚框并标注它们。

3.使用锚框中心单元长度为c的特征，分别预测该锚框的二元类别（含目标还是背景）和边界框。

4.

使用非极大值抑制，从预测类别为目标的预测边界框中移除相似的结果。最终输出的预测边界框即是兴趣区域汇聚层所需的提议区域。

值得一提的是，区域提议网络作为FasterR-CNN模型的一部分，是和整个模型一起训练得到的。换句话说，FasterR-CNN的目标函数不仅包括目标检测中的类别和边界框预测，还包括区域提议网络中锚框的二元类别和边界框预测。作为端到端训练的结果，区域提议网络能够学习到如何生成高质量的提议区域，从而在减少了从数据中学习的提议区域的数量的情况下，仍保持目标检测的精度。

---

## 第 622 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.8.5: Mask R-CNN 模型
Context: 如果在训练集中还标注了每个目标在图像上的像素级位置，那么Mask R-CNN (He et al., 2017)能够有效地利用这些详尽的标注信息进一步提升目标检测的精度。 如图13.8.5所示，Mask R-CNN是基于Faster R-CNN修改而来的。

如图13.8.5所示，Mask R-CNN是基于Faster R-CNN修改而来的。具体来说，Mask R-CNN将兴趣区域汇聚层替换为了兴趣区域对齐层，使用双线性插值（bilinearinterpolation）来保留特征图上的空间信息，从而更适于像素级预测。兴趣区域对齐层的输出包含了所有与兴趣区域的形状相同的特征图。它们不仅被用于预测每个兴趣区域的类别和边界框，还通过额外的全卷积网络预测目标的像素级位置。

本章的后续章节将更详细地介绍如何使用全卷积网络预测图像中像素级的语义。

13.8.4 Mask R-CNN

如果在训练集中还标注了每个目标在图像上的像素级位置，那么Mask R-CNN (He et al., 2017)能够有效地利用这些详尽的标注信息进一步提升目标检测的精度。

图13.8.5: Mask R-CNN 模型

如图13.8.5所示，Mask R-CNN是基于Faster R-CNN修改而来的。具体来说，Mask R-CNN将兴趣区域汇聚层替换为了兴趣区域对齐层，使用双线性插值（bilinearinterpolation）来保留特征图上的空间信息，从而更适于像素级预测。兴趣区域对齐层的输出包含了所有与兴趣区域的形状相同的特征图。

兴趣区域对齐层的输出包含了所有与兴趣区域的形状相同的特征图。它们不仅被用于预测每个兴趣区域的类别和边界框，还通过额外的全卷积网络预测目标的像素级位置。本章的后续章节将更详细地介绍如何使用全卷积网络预测图像中像素级的语义。

小结

· R-CNN对图像选取若干提议区域，使用卷积神经网络对每个提议区域执行前向传播以抽取其特征，然后再用这些特征来预测提议区域的类别和边界框。

·FastR-CNN对R-CNN的一个主要改进：只对整个图像做卷积神经网络的前向传播。

·FastR-CNN对R-CNN的一个主要改进：只对整个图像做卷积神经网络的前向传播。它还引入了兴趣区域汇聚层，从而为具有不同形状的兴趣区域抽取相同形状的特征。

· Faster R-CNN将Fast R-CNN中使用的选择性搜索替换为参与训练的区域提议网络，这样后者可以在减少提议区域数量的情况下仍保证目标检测的精度。

·MaskR-CNN在FasterR-CNN的基础上引入了一个全卷积网络，从而借助目标的像素级位置进一步提升目标检测的精度。

---

## 第 623 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.9.1:语义分割中图像有关狗、猫和背景的标签
Context: 在13.3节—13.8节中讨论的目标检测问题中，我们一直使用方形边界框来标注和预测图像中的目标。本节将探讨语义分割（semantic segmentation）问题，它重点关注于如何将图像分割成属于不同语义类别的区域。

本节将探讨语义分割（semantic segmentation）问题，它重点关注于如何将图像分割成属于不同语义类别的区域。与目标检测不同，语义分割可以识别并理解图像中每一个像素的内容：其语义区域的标注和预测是像素级的。图13.9.1展示了语义分割中图像有关狗、猫和背景的标签。与目标检测相比，语义分割标注的像素级的边框显然更加精细。 13.9.1 图像分割和实例分割

练习

1. 我们能否将目标检测视为回归问题(例如预测边界框和类别的概率)？可以参考YOLO模型(Redmon etal., 2016)的设计。

2. 将单发多框检测与本节介绍的方法进行比较。他们的主要区别是什么？可以参考(Zhao et al.,2019)中的图2。

讨论区178

13.9 语义分割和数据集

在13.3节—13.8节中讨论的目标检测问题中，我们一直使用方形边界框来标注和预测图像中的目标。本节将探讨语义分割（semantic segmentation）问题，它重点关注于如何将图像分割成属于不同语义类别的区域。与目标检测不同，语义分割可以识别并理解图像中每一个像素的内容：其语义区域的标注和预测是像素级的。图13.9.

图13.9.1展示了语义分割中图像有关狗、猫和背景的标签。与目标检测相比，语义分割标注的像素级的边框显然更加精细。

图13.9.1:语义分割中图像有关狗、猫和背景的标签

13.9.1 图像分割和实例分割

计算机视觉领域还有2个与语义分割相似的重要问题,即图像分割(image segmentation)和实例分割(instancesegmentation)。我们在这里将它们同语义分割简单区分一下。

·图像分割将图像划分为若干组成区域，这类问题的方法通常利用图像中像素之间的相关性。它在训练时不需要有关图像像素的标签信息，在预测时也无法保证分割出的区域具有我们希望得到的语义。以图13.9.

以图13.9.1中的图像作为输入，图像分割可能会将狗分为两个区域：一个覆盖以黑色为主的嘴和眼睛，另一个覆盖以黄色为主的其余部分身体。

· 实例分割也叫同时检测并分割(simultaneous detection and segmentation)，它研究如何识别图像中各个目标实例的像素级区域。与语义分割不同，实例分割不仅需要区分语义，还要区分不同的目标实例。例如，如果图像中有两条狗，则实例分割需要区分像素属于的两条狗中的哪一条。

178https://discuss.d21.ai/t/3207

---

## 第 624 页

13.9.2 Pascal VOC2012 语义分割数据集

最重要的语义分割数据集之一是PascalVOC2012¹79。下面我们深入了解一下这个数据集。



数据集的tar文件大约为2GB，所以下载可能需要一段时间。提取出的数据集位于../data/VOCdevkit/VOC2012。





进入路径../data/VOCdevkit/VOC2012之后，我们可以看到数据集的不同组件。ImageSets/Segmentation路径包含用于训练和测试样本的文本文件，而JPEGImages和SegmentationClass路径分别存储着每个示例的输入图像和标签。此处的标签也采用图像格式，其尺寸和它所标注的输入图像的尺寸相同。此外，标签中颜色相同的像素属于同一个语义类别。下面将read\_voc\_images函数定义为将所有输入的图像和标签读入内存。



(continues on next page)

179 http://host.robots.ox.ac.uk/pascal/VOC/voc2012/

---

## 第 625 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 接下来，我们列举RGB颜色值和类名。

[图像描述] part04_8730c0f1d0602254533122c866ef058524d83f9dbe9682934aa6378aeb31124a.jpg

The image is a 2×5 grid showing image–segmentation-mask pairs. The top row contains natural photographs; the bottom row contains corresponding color-coded masks on black backgrounds, aligned by column.

Subjects, left to right:
1. A small airplane on an airport tarmac/runway; mask shows a red airplane-like silhouette with pale outlines.
2. An older CRT computer monitor and keyboard on a desk; mask shows a blue monitor/keyboard shape.
3. A cat curled up on a grey chair; mask shows a red chair with a purple cat-shaped region inside.
4. A long-necked bird, likely a goose, outdoors; mask shows a yellow-green bird silhouette.
5. Dual computer monitors with a keyboard on a desk; mask shows a blue dual-monitor silhouette with keyboard outline.

No visible text or OCR labels are present. The image illustrates semantic/instance segmentation: photographs paired with masks that isolate object regions, useful for computer-vision training or evaluation.

下面我们绘制前5个输入图像及其标签。在标签图像中，白色和黑色分别表示边框和背景，而其他颜色则对应不同的类别。





接下来，我们列举RGB颜色值和类名。





通过上面定义的两个常量，我们可以方便地查找标签中每个像素的类索引。我们定义了voc\_colormap2label函数来构建从上述RGB颜色值到类别索引的映射，而voc\_label\_indices函数将RGB值映射到在PascalVOC2012数据集中的类别索引。

---

## 第 626 页

例如，在第一张样本图像中，飞机头部区域的类别索引为1，而背景索引为0。





预处理数据

在之前的实验，例如7.1节—7.4节中，我们通过再缩放图像使其符合模型的输入形状。然而在语义分割中，这样做需要将预测的像素类别重新映射回原始尺寸的输入图像。这样的映射可能不够精确，尤其在不同语义的分割区域。为了避免这个问题，我们将图像裁剪为固定尺寸，而不是再缩放。具体来说，我们使用图像增广中的随机裁剪，裁剪输入图像和标签的相同区域

---

## 第 627 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 自定义语义分割数据集类

[图像描述] part04_89518a63ad56c42c2aebcb6bda5ee9aaa228300bf16af6da39af0b9efb667755.jpg

The image shows a 2×5 grid with no visible text or OCR. The top row contains five photographs of a pink/red airplane on an airport tarmac, viewed from different angles and distances; background elements include pavement, buildings, and indistinct airport structures. The bottom row shows five corresponding segmentation masks on black backgrounds, each isolating the airplane as a red silhouette with a light/white outline. The masks match the airplane poses in the photos above them. The educational/technical meaning is a paired image-segmentation example: original images with ground-truth masks for training or evaluating computer-vision models to detect and segment aircraft. No labels, captions, tables, or logos are present.

自定义语义分割数据集类

我们通过继承高级API提供的Dataset类，自定义了一个语义分割数据集类VoCSegDataset。通过实现\_\_getitem\_\_函数，我们可以任意访问数据集中索引为idx的输入图像及其每个像素的类别索引。由于数据集中有些图像的尺寸可能小于随机裁剪所指定的输出尺寸，这些样本可以通过自定义的filter函数移除掉。此外，我们还定义了normalize\_image函数，从而对输入图像的RGB三个通道的值分别做标准化。



(continues on next page)

---

## 第 628 页

(continued from previous page)



读取数据集

我们通过自定义的voCSegDataset类来分别创建训练集和测试集的实例。假设我们指定随机裁剪的输出图像的形状为320×480，下面我们可以查看训练集和测试集所保留的样本个数。





设批量大小为64，我们定义训练集的迭代器。打印第一个小批量的形状会发现：与图像分类或目标检测不同这里的标签是一个三维数组。



(continues on next page)

---

## 第 629 页

(continued from previous page)



整合所有组件

最后，我们定义以下1oad\_data\_voc函数来下载并读取Pascal VOC2012语义分割数据集。它返回训练集和测试集的数据迭代器。



小结

·语义分割通过将图像划分为属于不同语义类别的区域，来识别并理解图像中像素级别的内容。

· 语义分割的一个重要的数据集叫做Pascal VOC2012。

·由于语义分割的输入图像和标签在像素上一一对应，输入图像会被随机裁剪为固定尺寸而不是缩放。
