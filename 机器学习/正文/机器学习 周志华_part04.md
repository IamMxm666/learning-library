# 机器学习 周志华

> 来源文件：`机器学习 周志华.pdf` ｜ 索引版本：version-2 ｜ 第 4/5 部分

---

## 第 268 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( y _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } \mathrm { ~ . ~ }\tag{11.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( y _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } + \lambda \| \pmb { w } \| _ { 1 } .\tag{11.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( \ b { y } _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } + \lambda \| \pmb { w } \| _ { 2 } ^ { 2 } .
$$

若有运行时间限制，则有可能给不出解.

11.4 嵌入式选择与 $\mathsf { L } _ { 1 }$ 正则化

在过滤式和包裹式特征选择方法中，特征选择过程与学习器训练过程有明显的分别；与此不同，嵌入式特征选择是将特征选择过程与学习器训练过程融为一体，两者在同一个优化过程中完成，即在学习器训练过程中自动地进行了特征选择.

给定数据集 $D = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { m } , y _ { m } ) \}$ ，其中 $\pmb { x } \in \mathbb { R } ^ { d } , y \in \mathbb { R }$ . 我们考虑最简单的线性回归模型，以平方误差为损失函数，则优化目标为

$$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( y _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } \mathrm { ~ .

~ }\tag{11.5}
$$

正则化参见6.4节.

当样本特征很多，而样本数相对较少时，式(11.5)很容易陷入过拟合.为了缓解过拟合问题，可对式(11.5) 引入正则化项. 若使用 $\mathrm { L } _ { 2 }$ 范数正则化，则有

(11.6)

岭回归最初由A.Tikhonov 在 1943 年发表于《苏联科学院院刊》，因此亦称“Tikhonov回归”，而 $\mathsf { L } _ { 2 }$ 正则化亦称“Tikhonov 正则化”.

$$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( \ b { y } _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } + \lambda \| \pmb { w } \| _ { 2 } ^ { 2 } .
$$

直译为“最小绝对收缩选择算子”，由于比较拗口，因此一般直接称LASSO.

$$

直译为“最小绝对收缩选择算子”，由于比较拗口，因此一般直接称LASSO.

其中正则化参数 $\lambda > 0 .$ 式(11.6)称为“岭回归”(ridge regression)[Tikhonovand Arsenin, 1977],通过引入 $\mathrm { L _ { 2 } }$ 范数正则化，确能显著降低过拟合的风险.

事实上，对w施加“稀疏约束”(即希望 $\pmb { w }$ 的非零分量尽可能少)最自然的是使用 $\mathsf { L } _ { 0 }$ 范数，但 L0范数不连续，难以优化求解，因此常使用 $\mathsf { L } _ { 1 }$ 范数来近似.

那么，能否将正则化项中的 $\mathrm { L _ { 2 } }$ 范数替换为 $\mathrm { L } _ { p }$ 范数呢？答案是肯定的． 若令 $p = 1$ ，即采用 $\mathrm { L _ { 1 } }$ 范数，则有

$$
\operatorname* { m i n } _ { \pmb { w } } \sum _ { i = 1 } ^ { m } ( y _ { i } - \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } ) ^ { 2 } + \lambda \| \pmb { w } \| _ { 1 } .\tag{11.7}
$$

其中正则化参数 $\lambda > 0$ 式(11.7)称为 LASSO (Least Absolute Shrinkage andSelection Operator) [Tibshirani, 1996]).

$\mathrm { L } _ { 1 }$ 范数和 $\mathrm { L _ { 2 } }$ 范数正则化都有助于降低过拟合风险，但前者还会带来一个额外的好处：它比后者更易于获得“稀疏”(sparse)解，即它求得的w会有更少的非零分量.

为了理解这一点，我们来看一个直观的例子：假定x仅有两个属性，于是无论式(11.6)还是(11.7)解出的ω都只有两个分量，即 $w _ { 1 } , w _ { 2 } .$ 我们将其作为两个坐标轴，然后在图中绘制出式(11.6)与(11.7)的第一项的“等值线”，即在$( w _ { 1 } , w _ { 2 } )$ 空间中平方误差项取值相同的点的连线，再分别绘制出 $\mathrm { L _ { 1 } }$ 范数与 $\mathrm { L _ { 2 } }$ 范数的等值线，即在 $( w _ { 1 } , w _ { 2 } )$ 空间中 $\mathrm { L _ { 1 } }$ 范数取值相同的点的连线，以及 $\mathrm { L _ { 2 } }$ 范数取值相同的点的连线，如图11.2所示. 式(11.6) 与(11.7)的解要在平方误差项与正则化项之间折中，即出现在图中平方误差项等值线与正则化项等值线相交处.

由图11.2可看出，采用 $\mathrm { L _ { 1 } }$ 范数时平方误差项等值线与正则化项等值线的交点常出现在坐标轴上，即 $w _ { 1 }$ 或 $w _ { 2 }$ 为 $0 ,$ 而在采用 $\mathrm { L _ { 2 } }$ 范数时，两者的交点常出现在某个象限中，即 $w _ { 1 }$ 或 $w _ { 2 }$ 均非 $0 ;$ 换言之，采用 $\mathrm { L _ { 1 } }$ 范数比 $\mathrm { L _ { 2 } }$ 范数更易于得到稀疏解.

---

## 第 269 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\| \nabla f ( { \pmb x } ^ { \prime } ) - \nabla f ( { \pmb x } ) \right\| _ { 2 } ^ { 2 } \leqslant L \left\| { \pmb x } ^ { \prime } - { \pmb x } \right\| _ { 2 } ^ { 2 } ( \forall { \pmb x } , { \pmb x } ^ { \prime } ) ,\tag{11.9}
$$

[Source visual] 机器学习 周志华.pdf: 图 11.2 $\mathrm { L _ { 1 } }$ 正则化比 $\mathrm { L _ { 2 } }$ 正则化更易于得到稀疏解
Context: 第11 章 特征选择与稀疏学习

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { x } } f ( \pmb { x } ) + \lambda \| \pmb { x } \| _ { 1 } \ ,\tag{11.8}
$$

图 11.2 $\mathrm { L _ { 1 } }$ 正则化比 $\mathrm { L _ { 2 } }$ 正则化更易于得到稀疏解



即选择出对应于 $_ w$ 之非 零分量的特征.

注意到w取得稀疏解意味着初始的 $d$ 个特征中仅有对应着 $\pmb { w }$ 的非零分量的特征才会出现在最终模型中，于是，求解 $\mathrm { L _ { 1 } }$ 范数正则化的结果是得到了仅采用一部分初始特征的模型；换言之，基于 $\mathrm { L _ { 1 } }$ 正则化的学习方法就是一种嵌入式特征选择方法，其特征选择过程与学习器训练过程融为一体，同时完成

$\mathrm { L _ { 1 } }$ 正则化问题的求解可使用近端梯度下降(Proximal Gradient Descent,简称 PGD) [Boyd and Vandenberghe, 2004].

具体来说，令 ∇ 表示微分算子，对优化目标

$$
\operatorname* { m i n } _ { \pmb { x } } f ( \pmb { x } ) + \lambda \| \pmb { x } \| _ { 1 } \ ,\tag{11.8}
$$

若 $f ( { \pmb x } )$ 可导，且 $\nabla f$ 满足 L-Lipschitz 条件，即存在常数 $L > 0$ 使得

$$
\left\| \nabla f ( { \pmb x } ^ { \prime } ) - \nabla f ( { \pmb x } ) \right\| _ { 2 } ^ { 2 } \leqslant L \left\| { \pmb x } ^ { \prime } - { \pmb x } \right\| _ { 2 } ^ { 2 } ( \forall { \pmb x } , { \pmb x } ^ { \prime } ) ,\tag{11.9}
$$

---

## 第 270 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb x } _ { k + 1 } = { \pmb x } _ { k } - \frac { 1 } { L } \nabla f ( { \pmb x } _ { k } ) \ .\tag{11.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \hat { f } ( \pmb { x } ) \simeq f ( \pmb { x } _ { k } ) + \langle \nabla f ( \pmb { x } _ { k } ) , \pmb { x } - \pmb { x } _ { k } \rangle + \frac { L } { 2 } \| \pmb { x } - \pmb { x } _ { k } \| ^ { 2 } } \\
 { \displaystyle = \frac { L } { 2 } \left\| \pmb { x } - \left( \pmb { x } _ { k } - \frac { 1 } { L } \nabla f ( \pmb { x } _ { k } ) \right) \right\| _ { 2 } ^ { 2 } + \mathrm { c o n s t } , } \end{array}\tag{11.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb x } _ { k + 1 } = \underset { { \pmb x } } { \arg \operatorname* { m i n } } \frac { L } { 2 } \left\| { \pmb x } - \left( { \pmb x } _ { k } - \frac { 1 } { L } \nabla f ( { \pmb x } _ { k } ) \right) \right\| _ { 2 } ^ { 2 } + \lambda \| { \pmb x } \| _ { 1 } ,\tag{11.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pmb { x } _ { k + 1 } = \underset { \pmb { x } } { \arg \operatorname* { m i n } } \frac { L } { 2 } \| \pmb { x } - \pmb { z } \| _ { 2 } ^ { 2 } + \lambda \| \pmb { x } \| _ { 1 } .\tag{11.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
x _ { k + 1 } ^ { i } = \left\{ \begin{array} { l l } { z ^ { i } - \lambda / L , } & { \lambda / L < z ^ { i } \ ; } \\
 { 0 , } & { | z ^ { i } | \leqslant \lambda / L \ ; } \\
 { z ^ { i } + \lambda / L , } & { z ^ { i } < - \lambda / L \ , } \end{array} \right.\tag{11.14}
$$

则在 $\scriptstyle { \pmb x } _ { k }$ 附近可将 $f ( { \pmb x } )$ 通过二阶泰勒展式近似为

$$
\begin{array} { l } { \displaystyle \hat { f } ( \pmb { x } ) \simeq f ( \pmb { x } _ { k } ) + \langle \nabla f ( \pmb { x } _ { k } ) , \pmb { x } - \pmb { x } _ { k } \rangle + \frac { L } { 2 } \| \pmb { x } - \pmb { x } _ { k } \| ^ { 2 } } \\
 { \displaystyle = \frac { L } { 2 } \left\| \pmb { x } - \left( \pmb { x } _ { k } - \frac { 1 } { L } \nabla f ( \pmb { x } _ { k } ) \right) \right\| _ { 2 } ^ { 2 } + \mathrm { c o n s t } , } \end{array}\tag{11.10}
$$

其中 const 是与 x 无关的常数， $\langle \cdot , \cdot \rangle$ 表示内积.显然，式(11.

10}
$$

其中 const 是与 x 无关的常数， $\langle \cdot , \cdot \rangle$ 表示内积.显然，式(11.10)的最小值在如下${ \pmb x } _ { k + 1 }$ 获得:

$$
{ \pmb x } _ { k + 1 } = { \pmb x } _ { k } - \frac { 1 } { L } \nabla f ( { \pmb x } _ { k } ) \ .\tag{11.11}
$$

于是，若通过梯度下降法对 $f ( { \pmb x } )$ 进行最小化，则每一步梯度下降迭代实际上等价于最小化二次函数 $\hat { f } ( { \pmb x } )$ ．将这个思想推广到式(11.8)，则能类似地得到其每一步迭代应为

$$
{ \pmb x } _ { k + 1 } = \underset { { \pmb x } } { \arg \operatorname* { m i n } } \frac { L } { 2 } \left\| { \pmb x } - \left( { \pmb x } _ { k } - \frac { 1 } { L } \nabla f ( { \pmb x } _ { k } ) \right) \right\| _ { 2 } ^ { 2 } + \lambda \| { \pmb x } \| _ { 1 } ,\tag{11.

\tag{11.12}
$$

即在每一步对f(x)进行梯度下降迭代的同时考虑 $\mathrm { L } _ { 1 }$ 范数最小化.

对于式(11.12)，可先计算 $\begin{array} { r } { z = x _ { k } - \frac { 1 } { L } \nabla f ( x _ { k } ) } \end{array}$ ，然后求解

$$
\pmb { x } _ { k + 1 } = \underset { \pmb { x } } { \arg \operatorname* { m i n } } \frac { L } { 2 } \| \pmb { x } - \pmb { z } \| _ { 2 } ^ { 2 } + \lambda \| \pmb { x } \| _ { 1 } .\tag{11.13}
$$

习题11.8.

令 $x ^ { i }$ 表示x的第i个分量，将式(11.13)按分量展开可看出，其中不存在 $x ^ { i } x ^ { j }$ $( i \neq j )$ 这样的项，即x的各分量互不影响，于是式(11.13)有闭式解

$$
x _ { k + 1 } ^ { i } = \left\{ \begin{array} { l l } { z ^ { i } - \lambda / L , } & { \lambda / L < z ^ { i } \ ; } \\
 { 0 , } & { | z ^ { i } | \leqslant \lambda / L \ ; } \\
 { z ^ { i } + \lambda / L , } & { z ^ { i } < - \lambda / L \ , } \end{array} \right.\tag{11.14}
$$

其中 $x _ { k + 1 } ^ { i }$ 与 $z ^ { i }$ 分别是 ${ \pmb x } _ { k + 1 }$ 与 $_ { z }$ 的第 i 个分量. 因此，通过 PGD 能使 LASSO和其他基于 $\mathrm { L _ { 1 } }$ 范数最小化的方法得以快速求解.

因此，通过 PGD 能使 LASSO和其他基于 $\mathrm { L _ { 1 } }$ 范数最小化的方法得以快速求解.

11.5 稀疏表示与字典学习

不妨把数据集D考虑成一个矩阵，其每行对应于一个样本，每列对应于一个特征．特征选择所考虑的问题是特征具有“稀疏性”，即矩阵中的许多列与当前学习任务无关，通过特征选择去除这些列，则学习器训练过程仅需在较小

---

## 第 271 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \mathbf { B } , \alpha _ { i } } \sum _ { i = 1 } ^ { m } \| \pmb { x } _ { i } - \mathbf { B } \pmb { \alpha } _ { i } \| _ { 2 } ^ { 2 } + \lambda \sum _ { i = 1 } ^ { m } \| \pmb { \alpha } _ { i } \| _ { 1 } ,\tag{11.15}
$$

模型涉及的输入因素减少了，模型所建立的“输入-输出”关系会更清晰.

的矩阵上进行，学习任务的难度可能有所降低，涉及的计算和存储开销会减少学得模型的可解释性也会提高.

这里为了用汉语来举例说明，我们回避了分词问题，仅谈论汉字.

现在我们来考虑另一种稀疏性：D所对应的矩阵中存在很多零元素，但这些零元素并不是以整列、整行形式存在的．在不少现实应用中我们会遇到这样的情形，例如在文档分类任务中，通常将每个文档看作一个样本，每个字(词)作为一个特征，字(词)在文档中出现的频率或次数作为特征的取值；换言之，D所对应的矩阵的每行是一个文档，每列是一个字(词)，行、列交汇处就是某字(词)在某文档中出现的频率或次数.那么，这个矩阵有多少列呢？以汉语为例，《康熙字典》中有47035个汉字，这意味着该矩阵可有4万多列，即便仅考虑《现代汉语常用字表》中的汉字，该矩阵也有3500列.然而，给定一个文档，相当多的字是不出现在这个文档中的，于是矩阵的每一行都有大量的零元素;对不同的文档，零元素出现的列往往很不相同.

当样本具有这样的稀疏表达形式时，对学习任务来说会有不少好处，例如线性支持向量机之所以能在文本数据上有很好的性能，恰是由于文本数据在使用上述的字频表示后具有高度的稀疏性，使大多数问题变得线性可分，同时，稀疏样本并不会造成存储上的巨大负担，因为稀疏矩阵已有很多高效的存储方法

那么，若给定数据集D是稠密的，即普通非稀疏数据，能否将其转化为“稀疏表示”(sparse representation)形式，从而享有稀疏性所带来的好处呢？需注意的是，我们所希望的稀疏表示是“恰当稀疏”，而不是“过度稀疏”．仍以汉语文档为例，基于《现代汉语常用字表》得到的可能是恰当稀疏，即其稀疏性足以让学习任务变得简单可行；而基于《康熙字典》则可能是过度稀疏，与前者相比，也许并未给学习任务带来更多的好处.

字典亦称“码书” (codebook).

显然，在一般的学习任务中(例如图像分类)并没有《现代汉语常用字表》可用，我们需学习出这样一个“字典”．为普通稠密表达的样本找到合适的字典，将样本转化为合适的稀疏表示形式，从而使学习任务得以简化，模型复杂度得以降低，通常称为“字典学习”(dictionarylearning)，亦称“稀疏编码”(sparsecoding).这两个称谓稍有差别，“字典学习”更侧重于学得字典的过程，而“稀疏编码”则更侧重于对样本进行稀疏表达的过程．由于两者通常是在同一个优化求解过程中完成的，因此下面我们不做进一步区分，笼统地称为字典学习.

给定数据集 $\{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \ldots , \pmb { x } _ { m } \}$ ，字典学习最简单的形式为

$$
\operatorname* { m i n } _ { \mathbf { B } , \alpha _ { i } } \sum _ { i = 1 } ^ { m } \| \pmb { x } _ { i } - \mathbf { B } \pmb { \alpha } _ { i } \| _ { 2 } ^ { 2 } + \lambda \sum _ { i = 1 } ^ { m } \| \pmb { \alpha } _ { i } \| _ { 1 } ,\tag{11.15}
$$

参见 6.3 节和12.4 节.

字典学习亦称“码书学 习”(codebook learning).

---

## 第 272 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \operatorname* { m i n } _ { { \bf B } } \left\| { \bf X } - { \bf B } { \bf A } \right\| _ { F } ^ { 2 } = \operatorname* { m i n } _ { b _ { i } } \left\| { \bf X } - \sum _ { j = 1 } ^ { k } b _ { j } \alpha ^ { j } \right\| _ { F } ^ { 2 } } } \\ { ~ } \\ { { \displaystyle \operatorname* { m i n } _ { { \bf B } _ { i } } \left\| { \bf X } - \sum _ { j \neq i } ^ { m _ { j } } b _ { j } \alpha ^ { j } \right. } - b _ { i } \alpha ^ { i } \Bigg \| _ { F

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \mathbf { B } } \| \mathbf { X } - \mathbf { B A } \| _ { F } ^ { 2 } ,\tag{11.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \alpha _ { i } } \| \pmb { x } _ { i } - \mathbf { B } \pmb { \alpha } _ { i } \| _ { 2 } ^ { 2 } + \lambda \| \pmb { \alpha } _ { i } \| _ { 1 } \ .\tag{11.16}
$$

其中 $\mathbf { B } \in \mathbb { R } ^ { d \times k }$ 为字典矩阵，k称为字典的词汇量，通常由用户指定， $\mathbf { \boldsymbol { \alpha } } _ { i } \in \mathbb { R } ^ { k }$ 则是样本 $\pmb { x } _ { i } \in \mathbb { R } ^ { d }$ 的稀疏表示. 显然，式(11.15)的第一项是希望由 ${ \pmb { \alpha } } _ { i }$ 能很好地重构 ${ \mathbf { } } x _ { i } ,$ 第二项则是希望 ${ \pmb { \alpha } } _ { i }$ 尽量稀疏.

与LASSO相比，式(11.15)显然麻烦得多，因为除了类似于式(11.7)中 w的${ \bf { \alpha } } _ { \bf { { \alpha } } } \mathbf { { \alpha } } _ { \bf { { \alpha } } }$ 还需学习字典矩阵 B. 不过，受LASSO的启发，我们可采用变量交替优化的策略来求解式(11.15).

首先在第一步，我们固定住字典 $\mathbf { B } ,$ 若将式(11.

首先在第一步，我们固定住字典 $\mathbf { B } ,$ 若将式(11.15)按分量展开，可看出其中不涉及 $\alpha _ { i } ^ { u } \alpha _ { i } ^ { v } \left( u \neq v \right)$ 这样的交叉项，于是可参照LASSO的解法求解下式，从而为每个样本 $\mathbf { \alpha } _ { \mathbf { \alpha } _ { \mathbf { \beta } } } \mathbf { \alpha } _ { \mathbf { \alpha } _ { \mathbf { \beta } } } \mathbf { \alpha } _ { \mathbf { \alpha } _ { \mathbf { \beta } } } \mathbf { \alpha } _ { \mathbf { \alpha } _ { \mathbf { \beta } } } \mathbf { \alpha } _ { \mathbf { \beta } _ { \mathbf { \alpha } } }$ 找到相应的 ${ \bf { \alpha } } _ { \alpha } \mathrm { : : }$

$$
\operatorname* { m i n } _ { \alpha _ { i } } \| \pmb { x } _ { i } - \mathbf { B } \pmb { \alpha } _ { i } \| _ { 2 } ^ { 2 } + \lambda \| \pmb { \alpha } _ { i } \| _ { 1 } \ .\tag{11.

\tag{11.16}
$$

在第二步，我们固定住 ${ \pmb { \alpha } } _ { i }$ 来更新字典B, 此时可将式(11.15)写为

$$
\operatorname* { m i n } _ { \mathbf { B } } \| \mathbf { X } - \mathbf { B A } \| _ { F } ^ { 2 } ,\tag{11.17}
$$

其中 $\mathbf { X } = ( \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } ) \in \mathbb { R } ^ { d \times m } , \mathbf { A } = ( \alpha _ { 1 } , \alpha _ { 2 } , \dots , \alpha _ { m } ) \in \mathbb { R } ^ { k \times m }$ $\| \cdot \| _ { F }$ 是矩阵的 Frobenius 范数. 式(11.17)有多种求解方法，常用的有基于逐列更新策略的 KSVD [Aharon et al., 2006].

式(11.17)有多种求解方法，常用的有基于逐列更新策略的 KSVD [Aharon et al., 2006]. 令 $\pmb { b } _ { i }$ 表示字典矩阵B的第i列， $\alpha ^ { i }$ 表示稀疏矩阵A的第i行，式(11.17)可重写为

$$
\begin{array} { l } { { \displaystyle \operatorname* { m i n } _ { { \bf B } } \left\| { \bf X } - { \bf B } { \bf A } \right\| _ { F } ^ { 2 } = \operatorname* { m i n } _ { b _ { i } } \left\| { \bf X } - \sum _ { j = 1 } ^ { k } b _ { j } \alpha ^ { j } \right\| _ { F } ^ { 2 } } } \\
 { ~ } \\
 { { \displaystyle \operatorname* { m i n } _ { { \bf B } _ { i } } \left\| { \bf X } - \sum _ { j \neq i } ^ { m _ { j } } b _ { j } \alpha ^ { j } \right. }

- b _ { i } \alpha ^ { i } \Bigg \| _ { F } ^ { 2 } } \\
 { ~ } \\
 { { \displaystyle ~ = \operatorname* { m i n } _ { b _ { i } } \left\| { \bf E } _ { i } - b _ { i } \alpha ^ { i } \right\| _ { F } ^ { 2 } } ~ . } \end{array}\tag{11.18}
$$

在更新字典的第i列时，其他各列都是固定的，因此 $\begin{array} { r } { \mathbf { E } _ { i } = \sum _ { j \neq i } { b } _ { j } \pmb { \alpha } ^ { j } } \end{array}$ 是固定的，于是最小化式(11.

18)原则上只需对 $\mathbf { E } _ { i }$ 进行奇异值分解以取得最大奇异值所对应的正交向量．然而，直接对 $\mathbf { E } _ { i }$ 进行奇异值分解会同时修改 $\mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } } \mathbf { { \delta } } _ { \mathbf { { \delta } } }$ 和 $\alpha ^ { i } ,

$ 从而可能破坏 A 的稀疏性． 为避免发生这种情况，KSVD 对 $\mathbf { E } _ { i }$ 和 $\pmb { \alpha } ^ { i }$ 进行专门处理：$\alpha ^ { i }$ 仅保留非零元素， $\mathbf { E } _ { i }$ 则仅保留 $\mathbf { \delta } _ { \pmb { b } _ { i } }$ 与 $\alpha ^ { i }$ 的非零元素的乘积项，然后再进行奇异值分解，这样就保持了第一步所得到的稀疏性.

---

## 第 273 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pmb { y } = \pmb { \Phi } \pmb { \Psi } \pmb { s } = \mathbf { A } \pmb { s } \ ,\tag{11.20}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { { \pmb y } = \Phi { \pmb x } \ , } \end{array}\tag{11.19}
$$

初始化字典矩阵B之后反复迭代上述两步，最终即可求得字典B和样本$\mathbf { { x } } _ { i }$ 的稀疏表示 $\mathbf { \alpha } _ { \mathbf { \alpha } _ { 2 } } \mathbf { . }$ 在上述字典学习过程中，用户能通过设置词汇量k的大小来控制字典的规模，从而影响到稀疏程度.

奈奎斯特采样定理提供了信号恢复的充分条件而非必要条件.

奈奎斯特采样定理提供了信号恢复的充分条件而非必要条件.

11.6 压缩感知

在现实任务中，我们常希望根据部分信息来恢复全部信息.例如在数据通讯中要将模拟信号转换为数字信号，根据奈奎斯特(Nyquist)采样定理，令采样频率达到模拟信号最高频率的两倍，则采样后的数字信号就保留了模拟信号的全部信息；换言之，由此获得的数字信号能精确重构原模拟信号.然而，为了便于传输、存储，在实践中人们通常对采样的数字信号进行压缩，这有可能损失一些信息，而在信号传输过程中，由于信道出现丢包等问题，又可能损失部分信息．那么，接收方基于收到的信号，能否精确地重构出原信号呢？压缩感知(compressed sensing) [Donoho, 2006; Candès et al., 2006] 为解决此类问题提供了新的思路.

${ \pmb y }$ 亦称“测量值”

假定有长度为m的离散信号 ${ \mathbf { * } } ,$ 不妨假定我们以远小于奈奎斯特采样定理要求的采样率进行采样，得到长度为n的采样后信号 ${ \pmb { y } } , n \ll m ,$ 即

$$
\begin{array} { r } { { \pmb y } = \Phi { \pmb x } \ , } \end{array}\tag{11.19}
$$

其中 $\ b { \Phi } \in \mathbb { R } ^ { n \times m }$ 是对信号x的测量矩阵，它确定了以什么频率进行采样以及如何将采样样本组成采样后的信号.

在已知离散信号x和测量矩阵Φ时要得到测量值y很容易，然而，若将测量值和测量矩阵传输出去，接收方能还原出原始信号x吗？

一般来说，答案是 $^ { \prime \prime } \mathrm { N o } ^ { \prime \prime }$ ，这是由于 $n \ll m ,$ 因此 ${ \pmb y } ,$ ${ \mathbf { * } } ,$ $\Phi$ 组成的式(11.19)是一个欠定方程，无法轻易求出数值解.

假定x本身不是稀疏的.

现在不妨假设存在某个线性变换 $\Psi \in \mathbb { R } ^ { m \times m }$ ，使得x可表示为 $\Psi s ,$ 于是 $\pmb { y }$ 可表示为

$$
\pmb { y } = \pmb { \Phi } \pmb { \Psi } \pmb { s } = \mathbf { A } \pmb { s } \ ,\tag{11.20}
$$

其中 $\mathbf { A } = \Phi \bar { \Psi } \in \mathbb { R } ^ { n \times m }$ .于是，若能根据 $\pmb { y }$ 恢复出 $^ { \pmb { s } , }$ 则可通过 $\pmb { x } = \pmb { \Psi } \pmb { s }$ 来恢复出信号 x.

粗看起来式(11.20)没有解决任何问题，因为式(11.20)中恢复信号s这个逆问题仍是欠定的．然而有趣的是，若s具有稀疏性，则这个问题竟能很好地得以解决！这是因为稀疏性使得未知因素的影响大为减少.此时式(11.20)中的Ψ称为稀疏基，而A的作用则类似于字典，能将信号转换为稀疏表示.

亦称 compressive sensing.

---

## 第 274 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( 1 - \delta _ { k } ) \| \pmb { s } \| _ { 2 } ^ { 2 } \leqslant \| \mathbf { A } _ { k } \pmb { s } \| _ { 2 } ^ { 2 } \leqslant ( 1 + \delta _ { k } ) \| \pmb { s } \| _ { 2 } ^ { 2 } ,\tag{11.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r c l } { { } } & { { } } & { { \underset { \pmb { s } } { \operatorname * { m i n } } } } & { { \parallel \pmb { s } \parallel _ { 1 } } } \\
 { { } } & { { } } & { { } } \\
 { { } } & { { } } & { { \mathrm { s . t . } } } & { { \pmb { y } = \mathbf { A } \pmb { s } ~ . } } \end{array}\tag{11.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \underset { \pmb { \mathscr { s } } } { \operatorname* { m i n } } \_ { \pmb { \mathscr { s } } } \| _ { 0 } \quad \quad } \\
 { \quad \mathrm { s . t . } \quad \pmb { \mathscr { y } } = \mathbf { A \mathscr { s } } . } \end{array}\tag{11.22}
$$

事实上，在很多应用中均可获得具有稀疏性的 ${ \pmb s } ,$ 例如图像或声音的数字信号通常在时域上不具有稀疏性，但经过傅里叶变换、余弦变换、小波变换等处理后却会转化为频域上的稀疏信号.

显然，与特征选择、稀疏表示不同，压缩感知关注的是如何利用信号本身所具有的稀疏性，从部分观测样本中恢复原信号.通常认为，压缩感知分为“感知测量”和“重构恢复”这两个阶段.“感知测量”关注如何对原始信号进行处理以获得稀疏样本表示，这方面的内容涉及傅里叶变换、小波变换以及11.5节介绍的字典学习、稀疏编码等，不少技术在压缩感知提出之前就已在信号处理等领域有很多研究；“重构恢复”关注的是如何基于稀疏性从少量观测中恢复原信号，这是压缩感知的精髓，当我们谈到压缩感知时，通常是指该部分.

压缩感知的相关理论比较复杂，下面仅简要介绍一下“限定等距性”(Restricted Isometry Property, 简称 RIP) [Candès, 2008].

对大小为 $\boldsymbol { n } \times \boldsymbol { m } \left( \boldsymbol { n } \ll \boldsymbol { m } \right)$ 的矩阵 $\mathbf { A } ,$ 若存在常数 $\delta _ { k } \in ( 0 , 1 )$ 使得对于任意向量s和 A的所有子矩阵 $\mathbf { A } _ { k } \in \mathbb { R } ^ { n \times k }$ 有

$$
( 1 - \delta _ { k } ) \| \pmb { s } \| _ { 2 } ^ { 2 } \leqslant \| \mathbf { A } _ { k } \pmb { s } \| _ { 2 } ^ { 2 } \leqslant ( 1 + \delta _ { k } ) \| \pmb { s } \| _ { 2 } ^ { 2 } ,\tag{11.21}
$$

则称 A 满足 k 限定等距性(k-RIP). 此时可通过下面的优化问题近乎完美地从$\pmb { y }$ 中恢复出稀疏信号 $^ { \pmb { s } , }$ 进而恢复出x：

$$
\begin{array} { r } { \underset { \pmb { \mathscr { s } } } { \operatorname* { m i n } } \_ { \pmb { \mathscr { s } } } \| _ { 0 } \quad \quad } \\
 { \quad \mathrm { s . t . }

t . } \quad \pmb { \mathscr { y } } = \mathbf { A \mathscr { s } } . } \end{array}\tag{11.22}
$$

然而，式(11.22)涉及 $\mathrm { L } _ { 0 }$ 范数最小化，这是个NP难问题.值得庆幸的是. $\mathrm { L _ { 1 } }$ 范数最小化在一定条件下与 $\mathrm { L } _ { 0 }$ 范数最小化问题共解 [Candès et al., 2006]，于 是实际上只需关注

$$
\begin{array} { r c l } { { } } & { { } } & { { \underset { \pmb { s } } { \operatorname * { m i n } } } } & { { \parallel \pmb { s } \parallel _ { 1 } } } \\
 { { } } & { { } } & { { } } \\
 { { } } & { { } } & { { \mathrm { s . t . } } } & { { \pmb { y } = \mathbf { A } \pmb { s } ~ . } } \end{array}\tag{11.23}
$$

这样，压缩感知问题就可通过 $\mathbf { L _ { 1 } }$ 范数最小化问题求解，例如式(11.23)可转化为

---

## 第 275 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \operatorname* { m i n } _ { \mathbf { X } } ~ \mathrm { r a n k } ( \mathbf { X } ) } \\
 { \displaystyle \mathrm { s . t . } ~ \ ( \mathbf { X } ) _ { i j } = ( \mathbf { A } ) _ { i j } , ~ ( i , j ) \in \Omega , } \end{array}\tag{11.24}
$$

[Source visual] 机器学习 周志华.pdf: 表11.1 客户对书的喜好程度评分
Context: 基于部分信息来恢复全部信息的技术在许多现实任务中有重要应用．例如网上书店通过收集读者在网上对书的评价，可根据读者的读书偏好来进行新书推荐，从而达到定向广告投放的效果.显然，没有哪位读者读过所有的书，也没有哪本书被所有读者读过，因此，网上书店所搜集到的仅有部分信息.例如表11.1给出了四位读者的网上评价信息，这里评价信息经过处理，形成了“喜好程度”评分(5分最高). 由于读者仅对读过的书给出评价，因此表中出现了很多未知项“?”.

那么，能否将表11.1中通过读者评价得到的数据当作部分信号，基于压缩感知的思想恢复出完整信号呢？
Structured table: <table><tr><td></td>
<td>《笑傲江湖》</td>
<td>《万历十五年》</td>
<td>《人间词话》</td>
<td>《云海玉弓缘》</td>
<td>《人类的故事》</td>
</tr>
<tr><td>赵大</td>
<td>5</td>
<td>?</td>
<td>?</td>
<td>3</td>
<td>2</td>
</tr>
<tr><td>钱二</td>
<td>?</td>
<td>5</td>
<td>3</td>
<td>?</td>
<td>5</td>
</tr>
<tr><td>孙三</td>
<td>5</td>
<td>3</td>
<td>?</td>
<td>?</td>
<td>?</td>
</tr>
<tr><td>李四</td>
<td>3</td>
<td>?</td>
<td>5</td>
<td>4</td>
<td>?</td>
</tr>
</table>

LASSO的等价形式再通过近端梯度下降法求解，即使用“基寻踪去噪”(BasisPursuit De-Noising) [Chen et al., 1998].

这是一个典型的“协同过滤”(collaborative filter-ing)任务.

基于部分信息来恢复全部信息的技术在许多现实任务中有重要应用．例如网上书店通过收集读者在网上对书的评价，可根据读者的读书偏好来进行新书推荐，从而达到定向广告投放的效果.显然，没有哪位读者读过所有的书，也没有哪本书被所有读者读过，因此，网上书店所搜集到的仅有部分信息.例如表11.1给出了四位读者的网上评价信息，这里评价信息经过处理，形成了“喜好程度”评分(5分最高). 由于读者仅对读过的书给出评价，因此表中出现了很多未知项“?”.

由于读者仅对读过的书给出评价，因此表中出现了很多未知项“?”.

<table><tr><td></td>
<td>《笑傲江湖》</td>
<td>《万历十五年》</td>
<td>《人间词话》</td>
<td>《云海玉弓缘》</td>
<td>《人类的故事》</td>
</tr>
<tr><td>赵大</td>
<td>5</td>
<td>?</td>
<td>?</td>
<td>3</td>
<td>2</td>
</tr>
<tr><td>钱二</td>
<td>?</td>
<td>5</td>
<td>3</td>
<td>?</td>
<td>5</td>
</tr>
<tr><td>孙三</td>
<td>5</td>
<td>3</td>
<td>?</td>
<td>?</td>
<td>?</td>
</tr>
<tr><td>李四</td>
<td>3</td>
<td>?</td>
<td>5</td>
<td>4</td>
<td>?</td>
</tr>
</table>
表11.1 客户对书的喜好程度评分

那么，能否将表11.1中通过读者评价得到的数据当作部分信号，基于压缩感知的思想恢复出完整信号呢？

1中通过读者评价得到的数据当作部分信号，基于压缩感知的思想恢复出完整信号呢？

我们知道，能通过压缩感知技术恢复欠采样信号的前提条件之一是信号有稀疏表示．读书喜好数据是否存在稀疏表示呢？答案是肯定的.一般情形下，读者对书籍的评价取决于题材、作者、装帧等多种因素，为简化讨论，假定表11.1中的读者喜好评分仅与题材有关.《笑傲江湖》和《云海玉弓缘》是武侠小说，《万历十五年》和《人类的故事》是历史读物，《人间词话》属于诗词文学.一般来说，相似题材的书籍会有相似的读者，若能将书籍按题材归类则题材总数必然远远少于书籍总数，因此从题材的角度来看，表11.1中反映出的信号应该是稀疏的.于是，应能通过类似压缩感知的思想加以处理.

1中反映出的信号应该是稀疏的.于是，应能通过类似压缩感知的思想加以处理.

矩阵补全(matrix completion) 技术 [Candès and Recht, 2009] 可用于解决这个问题，其形式为

$$
\begin{array} { l } { \displaystyle \operatorname* { m i n } _ { \mathbf { X } } ~ \mathrm { r a n k } ( \mathbf { X } ) } \\
 { \displaystyle \mathrm { s . t . } ~ \ ( \mathbf { X } ) _ { i j } = ( \mathbf { A } ) _ { i j } , ~ ( i , j ) \in \Omega , } \end{array}\tag{11.24}
$$

其中，X 表示需恢复的稀疏信号;rank(X)表示矩阵 X 的秩; A 是如表 11.1的

亦称“低秩矩阵恢复”

---

## 第 276 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\| { \bf X } \| _ { * } = \sum _ { j = 1 } ^ { \operatorname* { m i n } \{ m , n \} } \sigma _ { j } ( { \bf X } ) \ ,\tag{11.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \underset { \mathbf { x } } { \operatorname* { m i n } } ~ \lVert \mathbf { X } \rVert _ { * } } \\
 & { \mathrm { s . t . } ~ ( \mathbf { X } ) _ { i j } = ( \mathbf { A } ) _ { i j } , ~ ( i , j ) \in \Omega . } \end{array}\tag{11.26}
$$

读者评分矩阵这样的已观测信号；Ω是A中非 $" ? "$ 元素 $( \mathbf { A } ) _ { i j }$ 的下标 $( i , j )$ 集合. 式(11.24)的约束项明确指出，恢复出的矩阵中 $( \mathbf { X } ) _ { i j }$ 应当与已观测到的 对应元素相同.

与式(11.22)相似，式(11.24)也是一个 NP·难问题.

与式(11.22)相似，式(11.24)也是一个 NP·难问题. 注意到 rank(X) 在集合$\{ \mathbf { X } \in \mathbb { R } ^ { m \times n } : \| \mathbf { X } \| _ { F } ^ { 2 } \leqslant 1 \}$ 上的凸包是 X的“核范数”(nuclear norm):

$$
\| { \bf X } \| _ { * } = \sum _ { j = 1 } ^ { \operatorname* { m i n } \{ m , n \} } \sigma _ { j } ( { \bf X } ) \ ,\tag{11.25}
$$

其中 $\sigma _ { j } ( { \bf X } )$ 表示X的奇异值，即矩阵的核范数为矩阵的奇异值之和，于是可通过最小化矩阵核范数来近似求解式(11.24)，即

$$
\begin{array} { r l } & { \underset { \mathbf { x } } { \operatorname* { m i n } } ~ \lVert \mathbf { X } \rVert _ { * } } \\
 & { \mathrm { s . t . } ~ ( \mathbf { X } ) _ { i j } = ( \mathbf { A } ) _ { i j } , ~ ( i , j ) \in \Omega . } \end{array}\tag{11.26}
$$

SDP 参见附录 B.3.

\end{array}\tag{11.26}
$$

SDP 参见附录 B.3.

式(11.26)是一个凸优化问题，可通过半正定规划(Semi-Definite Programming，简称SDP)求解．理论研究表明，在满足一定条件时，若A的秩为 $r , n \ll m ,$ 则只需观察到 $O ( m r \log ^ { 2 } m )$ 个元素就能完美恢复出 A [Recht, 2011].

11.7 阅读材料

特征选择是机器学习中研究最早的分支领域之一，早期研究主要是按特征子集“生成与搜索-评价”过程进行．在子集生成与搜索方面引入了很多人工智能搜索技术，如分支限界法 [Narendra and Fukunaga, 1977]、浮动搜索法[Pudil et al., 1994]等;在子集评价方面则采用了很多源于信息论的准则，如信息熵、AIC (Akaike Information Criterion) [Akaike, 1974] 等. [Blum andLangley,1997]对子集评价准则进行了讨论，[Forman, 2003]则进行了很多实验比较.

[Blum andLangley,1997]对子集评价准则进行了讨论，[Forman, 2003]则进行了很多实验比较.

早期特征选择方法主要是过滤式的，包裹式方法出现稍晚[Kohavi andJohn, 1997]，嵌入式方法事实上更晚 [Weston et al., 2003]， 但由于决策树算法在构建树的同时也可看作进行了特征选择，因此嵌入式方法也可追溯到ID3[Quinlan, 1986]. 有很多文献对特征选择方法的性能进行了实验比较 [Yangand Pederson, 1997; Jain and Zongker, 1997]. 更多关于特征选择的内容可参阅 [Guyon and Elisseeff, 2003; Liu et al., 2010]，以及专门关于特征选择的书籍

核范数亦称“迹范数” (trace norm).

---

## 第 277 页

[Liu and Motoda, 1998, 2007].

LARS (Least Angle RegresSion) [Efron et al., 2004] 是一种嵌入式特征选择方法，它基于线性回归平方误差最小化，每次选择一个与残差相关性最大的特征. LASSO [Tibshirani, 1996] 可通过对 LARS 稍加修改而实现. 在LASSO 基础上进一步发展出考虑特征分组结构的 Group LASSO [Yuan andLin, 2006]、考虑特征序结构的 Fused LASSO [Tibshirani et al., 2005] 等变体.由于凸性不严格，LASSO类方法可能产生多个解，该问题通过弹性网(ElasticNet) 得以解决 [Zou and Hastie, 2005].

对字典学习与稀疏编码[Aharon et al., 2006]，除了通过控制字典规模从而影响稀疏性，有时还希望控制字典的“结构”，例如假设字典具有“分组结构”，即同一个分组内的变量或同为非零，或同为零．这样的性质称为“分组稀疏性”(group sparsity),相应的稀疏编码方法则称为分组稀疏编码(groupsparse coding) [Bengio et al., 2009]. 稀疏编码和分组稀疏编码在图像特征抽取方面有很多应用，可参阅 [Mairal et al., 2008; Wang et al., 2010].

压缩感知[Donoho, 2006; Candès et al.,2006] 直接催生了人脸识别的鲁棒主成分分析 [Candès et al., 2011] 和基于矩阵补全的协同过滤 [Rechtet al., 2010]. [Baraniuk, 2007]是关于压缩感知的一个简短介绍.

[Baraniuk, 2007]是关于压缩感知的一个简短介绍. 将 $\mathrm { L } _ { 0 }$ 范数最小化转化为 $\mathrm { L } _ { 1 }$ 范数最小化后，常用求解方法除了转化为LASSO的基寻踪去噪，还可使用基寻踪(Basis Pursuit) [Chen et al.，1998]、匹配寻踪 (Matching Pursuit )[Mallat and Zhang, 1993] 等. [Liu and Ye, 2009] 使用投影法快速求解稀疏学习问题，并提供了一个稀疏学习程序包SLEP(http://www.yelab.net/software/SLEP/).

直译为“最小角回归”通常直接称 LARS.

仍以汉语文档为例，一个概念可能由多个字词来表达，这些字词就构成了一个分组；若这个概念在文档中没有出现，则这整个分组所对应的变量都将为零.

---

## 第 278 页

习题

西瓜数据集 3.0 见 p.84表 4.3.

11.1试编程实现 Relief算法，并考察其在西瓜数据集 3.0上的运行结果.

11.2试写出 Relief-F 的算法描述.

11.3Relief算法是分别考察每个属性的重要性. 试设计一个能考虑每一对属性重要性的改进算法.

11.4 试为 LVW设计一个改进算法，即便有运行时间限制，该算法也一定能给出解.

11.5 结合图 11.2, 试举例说明 $\mathrm { L } _ { 1 }$ 正则化在何种情形下不能产生稀疏解.

11.6试析岭回归与支持向量机的联系.

11.7 试述直接求解 $\mathrm { L } _ { 0 }$ 范数正则化会遇到的困难.

11.8试给出求解 $\mathbf { L } _ { 1 }$ 范数最小化问题中的闭式解(11.14)的详细推导过程.

11.9试述字典学习与压缩感知对稀疏性利用的异同.

11. $\mathbf { 1 0 ^ { * } }$ 试改进式(11.15)，以学习出具有分组稀疏性的字典.

---

## 第 279 页

参考文献

Aharon, M., M. Elad, and A. Bruckstein. (2006). "K-SVD: An algorithm for designing overcomplete dictionaries for sparse representation."IEEE Transactions on Image Processing, 54(11):4311–4322.
Akaike, H. (1974). "A new look at the statistical model identification." IEEE Transactions on Automatic Control, 19(6):716–723.
Baraniuk, R. G. (2007). "Compressive sensing." IEEE Signal Processing Magazine, 24(4):118–121.
Bengio, S., F. Pereira, Y. Singer, and D. Strelow. (2009). "Group sparse coding." In Advances in Neural Information Processing Systems 22 (NIPS) (Y. Bengio, D. Schuurmans, J. D. Lafferty, C. K. I. Williams, and A. Culotta, eds.), 82–89, MIT Press, Cambridge, MA.
Blum, A. and P. Langley. (1997). "Selection of relevant features and examples in machine learning." Artificial Intelligence, 97(1-2):245–271.
Boyd, S. and L. Vandenberghe. (2004). Convex Optimization. Cambridge University Press, Cambridge, UK.
Candès, E. J. (2008). "The restricted isometry property and its implications for compressed sensing." Comptes Rendus Mathematique, 346(9-10):589–592.
Candès, E. J., X. Li, Y. Ma, and J. Wright. (2011).

Comptes Rendus Mathematique, 346(9-10):589–592.
Candès, E. J., X. Li, Y. Ma, and J. Wright. (2011). "Robust principal component analysis?" Journal of the ACM, 58(3):Article 11.
Candès, E. J. and B. Recht. (2009). "Exact matrix completion via convex optimization." Foundations of Computational Mathematics, 9(6):717–772.
Candès, E. J., J. Romberg, and T. Tao. (2006). "Robust uncertainty principles: Exact signal reconstruction from highly incomplete frequency information." IEEE Transactions on Information Theory, 52(2):489–509.
Chen, S. S., D. L. Donoho, and M. A. Saunders. (1998). "Atomic decomposition by basis pursuit." SIAM Journal on Scientific Computing, 20(1):33–61.
Donoho, D. L. (2006). "Compressed sensing." IEEE Transactions on Information Theory, 52(4):1289–1306.
Efron, B., T. Hastie, I. Johnstone, and R. Tibshirani. (2004). "Least angle regression." Annals of Statistics, 32(2):407–499.

---

## 第 280 页

Forman, G. (2003). "An extensive empirical study of feature selection metrics for text classification." Journal of Machine Learning Research, 3:1289–1305.
Guyon, I. and A. Elisseeff. (2003). “An introduction to variable and feature selection." Journal of Machine Learning Research, 3:1157–1182.
Jain, A. and D. Zongker. (1997). "Feature selection: Evaluation, application, and small sample performance." IEEE Transactions on Pattern Analysis and Machine Intelligence, 19(2):153–158.
Kira, K. and L. A. Rendell. (1992). "The feature selection problem: Traditional methods and a new algorithm." In Proceedings of the 10th National Conference on Artificial Intelligence (AAAI), 129–134, San Jose, CA.
Kohavi, R. and G. H. John. (1997). "Wrappers for feature subset selection." Artificial Intelligence, 97(1-2):273–324.
Kononenko, I. (1994). "Estimating attributes: Analysis and extensions of RE-LIEF." In Proceedings of the 7th European Conference on Machine Learning (ECML), 171–182, Catania, Italy.
Liu, H. and H. Motoda. (1998). Feature Selection for Knowledge Discovery and Data Mining. Kluwer, Boston, MA.
Liu, H. and H. Motoda. (2007). Computational Methods of Feature Selection. Chapman & Hall/CRC, Boca Raton, FL
Liu, H., H. Motoda, R. Setiono, and Z. Zhao.

(2007). Computational Methods of Feature Selection. Chapman & Hall/CRC, Boca Raton, FL
Liu, H., H. Motoda, R. Setiono, and Z. Zhao. (2010). "Feature selection: An ever evolving frontier in data mining." In Proceedings of the 4th Workshop on Feature Selection in Data Mining (FSDM), 4–13, Hyderabad, India.
Liu, H. and R. Setiono. (1996). "Feature selection and classification — a probabilistic wrapper approach." In Proceedings of the 9th International Conference on Industrial and Engineering Applications of Artificial Intelligence and Expert Systems (IEA/AIE), 419–424, Fukuoka, Japan.
Liu, J. and J. Ye. (2009). "Efficient Euclidean projections in linear time." In Proceedings of the 26th International Conference on Machine Learning (ICML), 657–664, Montreal, Canada.
Mairal, J., M. Elad, and G. Sapiro. (2008). "Sparse representation for color image restoration." IEEE Transactions on Image Processing, 17(1):53–69.
Mallat, S. G. and Z. F. Zhang. (1993). "Matching pursuits with time-frequency

---

## 第 281 页

dictionaries." IEEE Transactions on Signal Processing, 41(12):3397–3415.
Narendra, P. M. and K. Fukunaga. (1977). "A branch and bound algorithm for feature subset selection." IEEE Transactions on Computers, C-26(9): 917-922.
Pudil, P., J. Novovičová, and J. Kittler. (1994). "Floating search methods in feature selection." Pattern Recognition Letters, 15(11):1119–1125.
Quinlan, J. R. (1986). "Induction of decision trees." Machine Learning, 1(1): 81-106.
Recht, B. (2011). “A simpler approach to matrix completion." Journal of Machine Learning Research, 12:3413–3430.
Recht, B., M. Fazel, and P. Parrilo. (2010). "Guaranteed minimum-rank solutions of linear matrix equations via nuclear norm minimization." SIAM Review, 52(3):471–501.
Tibshirani, R. (1996). "Regression shrinkage and selection via the LASSO." Journal of the Royal Statistical Society - Series B, 58(1):267–288.
Tibshirani, R., M. Saunders, S. Rosset, J. Zhu, and K. Knight. (2005). "Sparsity and smoothness via the fused LASSO." Journal of the Royal Statistical Society - Series B, 67(1):91–108.
Tikhonov, A. N. and V. Y. Arsenin, eds. (1977). Solution of Ill-Posed Problems.

Tikhonov, A. N. and V. Y. Arsenin, eds. (1977). Solution of Ill-Posed Problems. Winston, Washington, DC.
Wang, J., J. Yang, K. Yu, F. Lv, T. Huang, and Y. Gong. (2010). "Localityconstrained linear coding for image classification." In Proceedings of the IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR), 3360–3367, San Francisco, CA.
Weston, J., A. Elisseff, B. Schölkopf, and M. Tipping. (2003). "Use of the zero norm with linear models and kernel methods." Journal of Machine Learning Research, 3:1439–1461.
Yang, Y. and J. O. Pederson. (1997). "A comparative study on feature selection in text categorization." In Proceedings of the 14th International Conference on Machine Learning (ICML), 412–420, Nashville, TN.
Yuan, M. and Y. Lin. (2006). "Model selection and estimation in regression with grouped variables." Journal of the Royal Statistical Society - Series B,

---

## 第 282 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 斯坦尼斯拉夫·乌拉姆(Stanislaw Ulam，1909-1984)是著名的波兰犹太裔数学家，在遍历论、数论、集合论等方面都有重要贡献，“乌拉姆数列”就是以他的名字命名的. 乌拉姆出生于奥匈帝国利沃夫，1933年在波兰利沃夫理工学院获得数学博士学位，然后于1935年应冯·诺伊曼

[图像描述] part02_8e0d3ce274a24ca26d591d35decff35785aeceda06ce2f5a8c4c80795bf8444a.jpg

黑白男性正面肖像：人物发际线较高、留小胡子，身穿深色西装并系领带，浅色背景，面部光影对比明显，照片四周有细黑框。

68(1):49–67.
Zou, H. and T. Hastie. (2005). "Regularization and variable selection via the elastic net." Journal of the Royal Statistical Society - Series B, 67(2):301– 320.

休息一会儿

小故事：蒙特卡罗方法与斯坦尼斯拉夫·乌拉姆

斯坦尼斯拉夫·乌拉姆(Stanislaw Ulam，1909-1984)是著名的波兰犹太裔数学家，在遍历论、数论、集合论等方面都有重要贡献，“乌拉姆数列”就是以他的名字命名的.

乌拉姆出生于奥匈帝国利沃夫，1933年在波兰利沃夫理工学院获得数学博士学位，然后于1935年应冯·诺伊曼

的邀请到普林斯顿高等研究院访问，1940年他在威斯康星大学麦迪逊分校获得教职，翌年加入美国籍．1943年起他参与“曼哈顿计划”并做出重大贡献；当前世界上绝大部分核武器所使用的设计方案“泰勒-乌拉姆方案”就是以他和“氢弹之父”爱德华·泰勒的名字命名的.

冯·诺伊曼和爱德华·泰勒都出生在匈牙利.

冯·诺伊曼和爱德华·泰勒都出生在匈牙利.

世界上最早的通用电子计算机之一ENIAC在发明后即被用于曼哈顿计划，乌拉姆敏锐地意识到在计算机的帮助下，可通过重复数百次模拟过程的方式来对概率变量进行统计估计.冯·诺伊曼立即认识到这个想法的重要性并给予支持．1947年乌拉姆提出这种统计方法并用于计算核裂变的连锁反应. 由于乌拉姆常说他的叔叔又在蒙特卡罗赌场输钱了，因此他的同事NicolasMetropolis 戏称该方法为“蒙特卡罗”，不料却流传开去.

蒙特卡罗方法的著名代表 Metropolis-Hasting 算法是以他的名字命名的.

利沃夫(Lviv)在历史上先属于波兰，1867—1918年属于奥匈帝国，第一次世界大战后回归波兰1939年划入前苏联的乌克兰，现为乌克兰利沃夫州首府.

---

## 第 283 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
d ( h _ { 1 } , h _ { 2 } ) = P _ { { \pmb x } \sim \mathcal { D } } \big ( h _ { 1 } ( { \pmb x } ) \neq h _ { 2 } ( { \pmb x } ) \big ) .\tag{12.3}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\widehat { E } ( h ; D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { I } \big ( h ( \pmb { x } _ { i } ) \neq y _ { i } \big ) \ .\tag{12.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( h ; \mathcal { D } ) = P _ { x \sim \mathcal { D } } \big ( h ( \pmb { x } ) \neq y \big ) \ ,\tag{12.1}
$$

第 12 章 计算学习理论

12.1 基础知识

顾名思义，计算学习理论(computational learning theory)研究的是关于通过“计算”来进行“学习”的理论，即关于机器学习的理论基础，其目的是分析学习任务的困难本质，为学习算法提供理论保证，并根据分析结果指导算法设计.

给定样例集 $D = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , . . . , ( \pmb { x } _ { m } , y _ { m } ) \} , \pmb { x } _ { i } \in \mathcal { X } ,$ 本章主要讨论二分类问题，若无特别说明， $y _ { i } \in \mathcal { V } = \{ - 1 , + 1 \}$ ．假设χ中的所有样本服从一个隐含未知的分布 $\mathcal { D } , D$ 中所有样本都是独立地从这个分布上采样而得，即独立同分布(independent and identically distributed，简称 i.i.d.) 样本.

样本.

令h 为从 χ 到 γ的一个映射，其泛化误差为

$$
E ( h ; \mathcal { D } ) = P _ { x \sim \mathcal { D } } \big ( h ( \pmb { x } ) \neq y \big ) \ ,\tag{12.1}
$$

h在D上的经验误差为

$$
\widehat { E } ( h ; D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { I } \big ( h ( \pmb { x } _ { i } ) \neq y _ { i } \big ) \ .\tag{12.2}
$$

由于D是D的独立同分布采样，因此h的经验误差的期望等于其泛化误差．在上下文明确时，我们将 $E ( h ; \mathcal { D } )$ 和 $\widehat E ( h ; D )$ 分别简记为 $E ( h )$ 和 $\widehat { E } ( h )$ .令€为 $E ( h )$ 的上限，即 $E ( h ) \leqslant \epsilon ;$ 我们通常用∈表示预先设定的学得模型所应满足的误差要求，亦称“误差参数”.

本章后面部分将研究经验误差与泛化误差之间的逼近程度.若h在数据集D上的经验误差为 $^ { 0 , }$ 则称h与D一致，否则称其与D不一致.对任意两个映射 $h _ { 1 } , h _ { 2 } \in \mathcal { X }  \mathcal { Y }$ ，可通过其“不合”(disagreement)来度量它们之间的差别:

$$
d ( h _ { 1 } , h _ { 2 } ) = P _ { { \pmb x } \sim \mathcal { D } } \big ( h _ { 1 } ( { \pmb x } ) \neq h _ { 2 } ( { \pmb x } ) \big ) .\tag{12.3}
$$

我们会用到几个常用不等式：

---

## 第 284 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( \left| \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } - \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { E } ( x _ { i } ) \right| \geqslant \epsilon \right) \leqslant 2 \exp ( - 2 m \epsilon ^ { 2 } ) \ .\tag{12.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { s u p } _ { x _ { 1 } , \ldots , x _ { m } , x _ { i } ^ { \prime } } | f ( x _ { 1 } , \ldots , x _ { m } ) - f ( x _ { 1 } , \ldots , x _ { i - 1 } , x _ { i } ^ { \prime } , x _ { i + 1 } , \ldots , x _ { m } ) | \leqslant c _ { i } ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( | f \left( x _ { 1 } , \ldots , x _ { m } \right) - \mathbb { E } \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) \right) | \geqslant \epsilon \right) \leqslant 2 \exp \left( { \frac { - 2 \epsilon ^ { 2 } } { \sum _ { i } c _ { i } ^ { 2 } } } \right)\tag{12.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f \bigl ( \mathbb { E } ( x ) \bigr ) \leqslant \mathbb { E } \bigl ( f ( x ) \bigr ) \ .\tag{12.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } - \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { E } ( x _ { i } ) \geqslant \epsilon \right) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) - \mathbb { E } \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) \right) \geqslant \epsilon \right) \leqslant \exp \left( \frac { - 2 \epsilon ^ { 2 } } { \sum _ { i } c _ { i } ^ { 2 } } \right) ,\tag{12.7}
$$

● Jensen 不等式: 对任意凸函数 $f ( x )$ ，有

$$
f \bigl ( \mathbb { E } ( x ) \bigr ) \leqslant \mathbb { E } \bigl ( f ( x ) \bigr ) \ .\tag{12.4}
$$

● Hoeffding 不等式 [Hoeffding, 1963]: 若 $x _ { 1 } , x _ { 2 } , \ldots , x _ { m }$ 为 m 个独立随机变量，且满足 $0 \leqslant x _ { i } \leqslant 1$ ，则对任意 $\epsilon > 0 ,$ 有

$$
P \left( \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } - \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { E } ( x _ { i } ) \geqslant \epsilon \right) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.

\tag{12.5}
$$

$$
P \left( \left| \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } - \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { E } ( x _ { i } ) \right| \geqslant \epsilon \right) \leqslant 2 \exp ( - 2 m \epsilon ^ { 2 } ) \ .\tag{12.6}
$$

● McDiarmid 不等式 [McDiarmid, 1989]:若 $x _ { 1 } , x _ { 2 } , \ldots , x _ { m }$ 为 m 个独立随机变量，且对任意 $1 \leqslant i \leqslant m ,$ 函数 f 满足

$$
\operatorname* { s u p } _ { x _ { 1 } , \ldots , x _ { m } , x _ { i } ^ { \prime } } | f ( x _ { 1 } , \ldots , x _ { m } ) - f ( x _ { 1 } , \ldots , x _ { i - 1 } , x _ { i } ^ { \prime } , x _ { i + 1 } , \ldots , x _ { m } ) | \leqslant c _ { i } ,
$$

则对任意 $\epsilon > 0 .$ 有

$$
P \left( f \left( x _ { 1 } , \ldots ,

$$

则对任意 $\epsilon > 0 .$ 有

$$
P \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) - \mathbb { E } \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) \right) \geqslant \epsilon \right) \leqslant \exp \left( \frac { - 2 \epsilon ^ { 2 } } { \sum _ { i } c _ { i } ^ { 2 } } \right) ,\tag{12.7}
$$

$$
P \left( | f \left( x _ { 1 } , \ldots , x _ { m } \right) - \mathbb { E } \left( f \left( x _ { 1 } , \ldots , x _ { m } \right) \right) | \geqslant \epsilon \right) \leqslant 2 \exp \left( { \frac { - 2 \epsilon ^ { 2 } } { \sum _ { i } c _ { i } ^ { 2 } } } \right)\tag{12.8}
$$

12.2 PAC学习

计算学习理论中最基本的是概率近似正确(Probably ApproximatelyCorrect，简称 PAC)学习理论 [Valiant，1984].“概率近似正确”这个名字看起来有点古怪，我们稍后再解释.

“概率近似正确”这个名字看起来有点古怪，我们稍后再解释.

令c表示“概念”(concept)，这是从样本空间χ到标记空间γ的映射，它决定示例 x的真实标记y，若对任何样例 $^ { y , }$ $( { \pmb x } , y )$ $c ( { \pmb x } ) = { \pmb y }$ 成立，则称c为目标概念；所有我们希望学得的目标概念所构成的集合称为“概念类”(conceptclass), 用符号 C 表示.

学习算法C的假设空间不是1.3节所讨论的学习任务本身对应的假设空间.

给定学习算法 ${ \mathfrak { L } } ,$ 它所考虑的所有可能概念的集合称为“假设空间”(hypothesis space)，用符号 H表示. 由于学习算法事先并不知道概念类的真实存在，因此和C通常是不同的，学习算法会把自认为可能的目标概念集中起来构成 ${ \mathcal { H } } ,$ 对 $h \in \mathcal { H } ,$ 由于并不能确定它是否真是目标概念，因此称为“假设”(hypothesis).

显然，假设 h也是从样本空间 χ到标记空间 γ的映射.

---

## 第 285 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( E ( h ) \leqslant \epsilon ) \geqslant 1 - \delta \ ,\tag{12.9}
$$

若目标概念 $c \in { \mathcal { H } } ,$ 则中存在假设能将所有示例按与真实标记一致的方式完全分开，我们称该问题对学习算法£是“可分的”(separable)，亦称“一致的”(consistent)；若 $c \notin \mathcal { H } ,$ 则中不存在任何假设能将所有示例完全正确分开，称该问题对学习算法Σ是“不可分的”(non-separable)，亦称“不一致的”(non-consistent).

给定训练集 $D ,$ 我们希望基于学习算法£学得的模型所对应的假设h尽可能接近目标概念c.

读者可能会问：为什么不是希望精确地学到目标概念c呢？这是由于机器学习过程受到很多因素的制约，例如我们获得的训练集D往往仅包含有限数量的样例，因此，通常会存在一些在D上“等效”的假设，学习算法对它们无法区别；再如，从分布D采样得到D的过程有一定偶然性，可以想象，即便对同样大小的不同训练集，学得结果也可能有所不同.因此，我们是希望以比较大的把握学得比较好的模型，也就是说，以较大的概率学得误差满足预设上限的模型；这就是“概率”“近似正确”的含义.形式化地说，令δ表示置信度，可定义：

一般来说，训练样例越少，采样偶然性越大.

定义 12.1 PAC 辨识 (PAC Identify): 对 $0 < \epsilon , \delta < 1$ ，所有 $c \in { \mathcal { C } }$ 和分布$\mathcal { D } ,$ 若存在学习算法 ${ \mathfrak { L } } ,$ 其输出假设 $h \in \mathcal { H }$ 满足

$$
P ( E ( h ) \leqslant \epsilon ) \geqslant 1 - \delta \ ,\tag{12.9}
$$

则称学习算法Σ能从假设空间中PAC辨识概念类C.

这样的学习算法£ 能以较大的概率(至少1- δ) 学得目标概念 c的近似(误差最多为 ∈). 在此基础上可定义：

样例数目 m 与误差 e、置信度δ、数据本身的复杂度 $\mathsf { s i z e } ( \pmb { x } )$ 、目标概念的复杂度 size(c) 都有关.

定义 12.2 PAC 可学习 (PAC Learnable): 令 m 表示从分布 D 中独立同分布采样得到的样例数目， $0 < \epsilon , \delta < 1$ ，对所有分布 $\mathcal { D } ,$ 若存在学习算法C和多项式函数 $\mathrm { p o l y } ( \cdot , \cdot , \cdot , \cdot )$ ，使得对于任何 $m \geqslant \mathrm { p o l y } ( 1 / \epsilon , 1 / \delta , \mathrm { s i z e } ( x ) , \mathrm { s i z e } ( c ) )$ , L能从假设空间  中 PAC辨识概念类 ${ \mathcal { C } } ,$ 则称概念类C对假设空间 而言是PAC可学习的，有时也简称概念类C是PAC可学习的.

对计算机算法来说，必然要考虑时间复杂度，于是:

参见1.4节.

---

## 第 286 页

定义 12.3 PAC 学习算法(PAC Learning Algorithm): 若学习算法 Σ 使概念类C为 PAC 可学习的，且C的运行时间也是多项式函数 $\mathrm { \ p o l y } ( 1 / \epsilon , 1 / \delta , $ $\mathrm { s i z e } ( { \pmb x } ) , \mathrm { s i z e } ( c ) )$ ，则称概念类 C 是高效 PAC 可学习(efficiently PAC learnable)的，称 C 为概念类C的 PAC 学习算法.

假定学习算法C处理每个样本的时间为常数，则£的时间复杂度等价于样本复杂度.于是，我们对算法时间复杂度的关心就转化为对样本复杂度的关心：

定义 12.4 样本复杂度 (Sample Complexity):满足 PAC 学习算法 C 所需的 $m \geqslant \mathrm { p o l y } ( 1 / \epsilon , 1 / \delta , \mathrm { s i z e } ( x ) , \mathrm { s i z e } ( c ) )$ 中最小的 $^ { m , }$ 称为学习算法C的样本复杂度.

显然，PAC学习给出了一个抽象地刻画机器学习能力的框架，基于这个框架能对很多重要问题进行理论探讨，例如研究某任务在什么样的条件下可学得较好的模型？某算法在什么样的条件下可进行有效的学习？需多少训练样例才能获得较好的模型？

PAC 学习中一个关键因素是假设空间的复杂度.包含了学习算法所有可能输出的假设，若在PAC学习中假设空间与概念类完全相同，即 $\mathcal { H } = \mathcal { C } ,$ 这称为“恰PAC 可学习”(properly PAC learnable);直观地看，这意味着学习算法的能力与学习任务“恰好匹配”．然而，这种让所有候选假设都来自概念类的要求看似合理，但却并不实际，因为在现实应用中我们对概念类C通常一无所知，更别说获得一个假设空间与概念类恰好相同的学习算法.

显然，更重要的是研究假设空间与概念类不同的情形，即 $\mathcal { H } \neq \mathcal { C } .$ 一般而言，越大，其包含任意目标概念的可能性越大，但从中找到某个具体目标概念的难度也越大.|H|有限时，我们称为“有限假设空间”，否则称为“无限假设空间”.

12.3 有限假设空间

12.3.1 可分情形

可分情形意味着目标概念c属于假设空间 $\mathcal { H } ,$ 即 $c \in \mathcal { H } .$ 给定包含 m 个样例的训练集 $D ,$ 如何找出满足误差参数的假设呢？

容易想到一种简单的学习策略:既然D中样例标记都是由目标概念c赋予的，并且c存在于假设空间中，那么，任何在训练集D上出现标记错误的假设肯定不是目标概念c.于是，我们只需保留与D一致的假设，剔除与D不一致的假设即可.若训练集D足够大，则可不断借助D中的样例剔除不一致的假设，直到中仅剩下一个假设为止，这个假设就是目标概念 $c .$ 通常情形下，由于训练集规模有限，假设空间中可能存在不止一个与D一致的“等效”假设，对这些等效假设，无法根据D来对它们的优劣做进一步区分.

---

## 第 287 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { c } { { P \big ( h ( { \pmb x } ) = y \big ) = 1 - P \big ( h ( { \pmb x } ) \not = y \big ) } } \\
 { { { } } } \\
 { { = 1 - E ( h ) } } \\
 { { { } } } \\
 { { < 1 - \epsilon ~ . } } \end{array}\tag{12.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
| \mathcal { H } | e ^ { - m \epsilon } \leqslant \delta \ ,\tag{12.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
m \geqslant \frac { 1 } { \epsilon } \big ( \ln | \mathcal { H } | + \ln \frac { 1 } { \delta } \big ) .\tag{12.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { P \big ( ( h ( \pmb { x } _ { 1 } ) = y _ { 1 } ) \land \dotsc \land ( h ( \pmb { x } _ { m } ) = y _ { m } ) \big ) = \big ( 1 - P \left( h \left( \pmb { x } \right) \neq y \right) \big ) ^ { m } } \\
 { < ( 1 - \epsilon ) ^ { m } \ . } \end{array}\tag{12.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { P \big ( h \in \mathcal { H } : E ( h ) > \epsilon \wedge \widehat { E } ( h ) = 0 \big ) < | \mathcal { H } | ( 1 - \epsilon ) ^ { m } } \\
 { < | \mathcal { H } | e ^ { - m \epsilon } , } \end{array}\tag{12.12}
$$

到底需多少样例才能学得目标概念 $c$ 的有效近似呢？对PAC学习来说，只要训练集D的规模能使学习算法£以概率1-δ找到目标假设的∈近似即可.

我们先估计泛化误差大于 $\epsilon$ 但在训练集上仍表现完美的假设出现的概率.假定h的泛化误差大于 $\epsilon ,$ 对分布D上随机采样而得的任何样例 $( { \pmb x } , y )$ ，有

$$
\begin{array} { c } { { P \big ( h ( { \pmb x } ) = y \big ) = 1 - P \big ( h ( { \pmb x } ) \not = y \big ) } } \\
 { { { } } } \\
 { { = 1 - E ( h ) } } \\
 { { { } } } \\
 { { < 1 - \epsilon ~ . }

} \end{array}\tag{12.10}
$$

由于D包含m个从D独立同分布采样而得的样例，因此，h与D表现一致的概率为

$$
\begin{array} { r } { P \big ( ( h ( \pmb { x } _ { 1 } ) = y _ { 1 } ) \land \dotsc \land ( h ( \pmb { x } _ { m } ) = y _ { m } ) \big ) = \big ( 1 - P \left( h \left( \pmb { x } \right) \neq y \right) \big ) ^ { m } } \\
 { < ( 1 - \epsilon ) ^ { m } \ . } \end{array}\tag{12.11}
$$

我们事先并不知道学习算法会输出中的哪个假设，但仅需保证泛化误差大于 $\epsilon ,$ 且在训练集上表现完美的所有假设出现概率之和不大于δ即可：

$$
\begin{array} { r } { P \big ( h \in \mathcal { H } : E ( h ) > \epsilon \wedge \widehat { E } ( h ) = 0 \big ) < | \mathcal { H } | ( 1 - \epsilon ) ^ { m } } \\
 { < | \mathcal { H } | e ^ { - m \epsilon } , } \end{array}\tag{12.12}
$$

令式(12.

} \end{array}\tag{12.12}
$$

令式(12.12)不大于 $\delta ,$ 即

$$
| \mathcal { H } | e ^ { - m \epsilon } \leqslant \delta \ ,\tag{12.13}
$$

可得

$$
m \geqslant \frac { 1 } { \epsilon } \big ( \ln | \mathcal { H } | + \ln \frac { 1 } { \delta } \big ) .\tag{12.14}
$$

由此可知，有限假设空间都是PAC可学习的，所需的样例数目如式(12.14)所示，输出假设h的泛化误差随样例数目的增多而收敛到0,收敛速率为 $\begin{array} { r } { O ( \frac { 1 } { m } ) } \end{array}$

---

## 第 288 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\widehat E ( h ) - \sqrt { \frac { \ln { ( 2 / \delta ) } } { 2 m } } \leqslant E ( h ) \leqslant \widehat E ( h ) + \sqrt { \frac { \ln { ( 2 / \delta ) } } { 2 m } } \ .\tag{12.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { P \Big ( \vert E ( h ) - \widehat { E } ( h ) \vert \geqslant \epsilon \Big ) \leqslant 2 \exp ( - 2 m \epsilon ^ { 2 } ) \ . } \end{array}\tag{12.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \Big ( \big | E ( h ) - \widehat { E } ( h ) \big | \leqslant \sqrt { \frac { \ln { | \mathcal { H } | } + \ln ( 2 / \delta ) } { 2 m } } \Big ) \geqslant 1 - \delta ~ .\tag{12.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\sum _ { h \in { \mathcal H } } P \big ( \vert E ( h ) - { \widehat E } ( h ) \vert > \epsilon \big ) \leqslant 2 \vert { \mathcal H } \vert \exp ( - 2 m \epsilon ^ { 2 } ) ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad P \big ( \exists h \in \mathcal { H } : \left| E ( h ) - \widehat { E } ( h ) \right| > \epsilon \big ) } \\ & { = P \Big ( \big ( \left| E _ { h _ { 1 } } - \widehat { E } _ { h _ { 1 } } \right| > \epsilon \big ) \vee \ldots \vee \big ( \left| E _ { h _ { | \mathcal { H } | } } - \widehat { E } _ { h _ { | \mathcal { H } | } } \right| > \epsilon \big ) \Big ) } \\ & { \leqslant \displaystyle \sum _ { h \in \mathcal { H } } P \big ( \left| E ( h ) - \widehat {

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( \widehat { E } ( h ) - E ( h ) \geqslant \epsilon \right) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \big ( E ( h ) - \widehat { E } ( h ) \geqslant \epsilon \big ) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.16}
$$

12.3.2 不可分情形

对较为困难的学习问题，目标概念c往往不存在于假设空间中．假定对于任何 $h \in \mathcal { H } , \widehat { E } ( h ) \neq 0 .$ ，也就是说，中的任意一个假设都会在训练集上出现或多或少的错误. 由 Hoeffding不等式易知:

引理 12.1 若训练集 D 包含m个从分布D上独立同分布采样而得的样例， $0 < \epsilon < 1$ ，则对任意 $h \in \mathcal { H } ,$ 有

$$
P \left( \widehat { E } ( h ) - E ( h ) \geqslant \epsilon \right) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.15}
$$

$$
P \big ( E ( h ) - \widehat { E } ( h ) \geqslant \epsilon \big ) \leqslant \exp ( - 2 m \epsilon ^ { 2 } ) \ ,\tag{12.16}
$$

$$
\begin{array} { r } { P \Big ( \vert E ( h ) - \widehat { E } ( h ) \vert \geqslant \epsilon \Big ) \leqslant 2 \exp ( - 2 m \epsilon ^ { 2 } ) \ . }

\end{array}\tag{12.17}
$$

推论12.1 若训练集 D 包含 m个从分布 D上独立同分布采样而得的样例， $0 < \epsilon < 1$ ，则对任意 $h \in { \mathcal { H } } ,$ 式(12.18)以至少1－δ的概率成立：

$$
\widehat E ( h ) - \sqrt { \frac { \ln { ( 2 / \delta ) } } { 2 m } } \leqslant E ( h ) \leqslant \widehat E ( h ) + \sqrt { \frac { \ln { ( 2 / \delta ) } } { 2 m } } \ .\tag{12.18}
$$

推论12.1表明，样例数目m较大时，h的经验误差是其泛化误差很好的近似. 对于有限假设空间，我们有

定理12.1 若为有限假设空间， $0 < \delta < 1$ ，则对任意 $h \in \mathcal H$ 有

$$
P \Big ( \big | E ( h ) - \widehat { E } ( h ) \big | \leqslant \sqrt { \frac { \ln { | \mathcal { H } | } + \ln ( 2 / \delta ) } { 2 m } } \Big ) \geqslant 1 - \delta ~ .\tag{12.19}
$$

证明令 $h _ { 1 } ,

\tag{12.19}
$$

证明令 $h _ { 1 } , h _ { 2 } , \ldots , h _ { | \mathcal { H } | }$ 表示假设空间中的假设，有

$$
\begin{array} { r l } & { \quad P \big ( \exists h \in \mathcal { H } : \left| E ( h ) - \widehat { E } ( h ) \right| > \epsilon \big ) } \\
 & { = P \Big ( \big ( \left| E _ { h _ { 1 } } - \widehat { E } _ { h _ { 1 } } \right| > \epsilon \big ) \vee \ldots \vee \big ( \left| E _ { h _ { | \mathcal { H } | } } - \widehat { E } _ { h _ { | \mathcal { H } | } } \right| > \epsilon \big ) \Big ) } \\
 & { \leqslant \displaystyle \sum _ { h \in \mathcal { H } } P \big ( \left| E ( h ) - \widehat { E } ( h ) \right| > \epsilon \big ) ~ , } \end{array}
$$

由式(12.17)可得

$$
\sum _ { h \in { \mathcal H } } P \big ( \vert E ( h ) - { \widehat E } ( h ) \vert > \epsilon \big ) \leqslant 2 \vert { \mathcal H } \vert \exp ( - 2 m \epsilon ^ { 2 } ) ~ ,

$$

---

## 第 289 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h | _ { D } = { \big \{ } \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m } \right) \right) { \big \} } .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { P \big ( E ( h ) - \underset { h ^ { \prime } \in \mathcal { H } } { \operatorname* { m i n } } E ( h ^ { \prime } ) \leqslant \epsilon \big ) \geqslant 1 - \delta \ , } \end{array}\tag{12.20}
$$

于是，令 $\delta = 2 | \mathcal { H } | \exp ( - 2 m \epsilon ^ { 2 } )$ 即可得式(12.19).

即在H的所有假设中找出最好的一个.

显然，当c∉时，学习算法Σ无法学得目标概念c的∈近似.但是，当假设空间给定时，其中必存在一个泛化误差最小的假设，找出此假设的∈近似也不失为一个较好的目标.中泛化误差最小的假设是 $\begin{array} { r } { \mathbf { a r g m i n } _ { h \in \mathcal { H } } E ( h ) } \end{array}$ 于是，以此为目标可将PAC学习推广到c∉的情况，这称为“不可知学习”(agnostic learning).相应的，我们有

定义 12.5 不可知 PAC 可学习(agnostic PAC learnable): 令 m 表示从分布D中独立同分布采样得到的样例数目， $0 ~ < ~ \epsilon , ~ \delta ~ < ~ 1$ ，对所有分布D，若存在学习算法C和多项式函数 $\mathrm { \ p o l y ( \cdot , \cdot , \cdot ,

~ \delta ~ < ~ 1$ ，对所有分布D，若存在学习算法C和多项式函数 $\mathrm { \ p o l y ( \cdot , \cdot , \cdot , \cdot ) }$ ，使得对于任何$m \geqslant \mathrm { p o l y } ( 1 / \epsilon , 1 / \delta , \mathrm { s i z e } ( x ) , \mathrm { s i z e } ( c ) )$ ，£能从假设空间 中输出满足式(12.20)的假设 h:

$$
\begin{array} { r } { P \big ( E ( h ) - \underset { h ^ { \prime } \in \mathcal { H } } { \operatorname* { m i n } } E ( h ^ { \prime } ) \leqslant \epsilon \big ) \geqslant 1 - \delta \ , } \end{array}\tag{12.20}
$$

则称假设空间是不可知PAC可学习的.

} \end{array}\tag{12.20}
$$

则称假设空间是不可知PAC可学习的.

与PAC可学习类似，若学习算法的运行时间也是多项式函数$\mathrm { p o l y } ( 1 / \epsilon , 1 / \delta , \ \mathrm { s i z e } ( x ) , \mathrm { s i z e } ( c ) )$ ，则称假设空间 是高效不可知 PAC 可学习的，学习算法则称为假设空间的不可知PAC学习算法，满足上述要求的最小 m称为学习算法Σ的样本复杂度.

12.4 VC维

现实学习任务所面临的通常是无限假设空间，例如实数域中的所有区间、 $\mathbb { R } ^ { d }$ 空间中的所有线性超平面．欲对此种情形的可学习性进行研究，需度量假设空间的复杂度.最常见的办法是考虑假设空间的“VC维”(Vapnik-Chervonenkis dimension) [Vapnik and Chervonenkis, 1971].

介绍 VC 维之前，我们先引入几个概念：增长函数(growth function)、对分(dichotomy)和打散(shattering).

介绍 VC 维之前，我们先引入几个概念：增长函数(growth function)、对分(dichotomy)和打散(shattering).

给定假设空间和示例集 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } \}$ ，H 中每个假设 h 都能对D中示例赋予标记，标记结果可表示为

$$
h | _ { D } = { \big \{ } \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m } \right) \right) { \big \} } .
$$

---

## 第 290 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Pi _ { \mathcal { H } } ( m ) = \operatorname* { m a x } _ { \{ \pmb { x } _ { 1 } , \dots , \pmb { x } _ { m } \} \subseteq \mathcal { X } } \left| \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , \dots , h \left( \pmb { x } _ { m } \right) \right) \vert h \in \mathcal { H } \right\} \right| .\tag{12.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { V C } ( \mathcal { H } ) = \operatorname* { m a x } \{ m : \Pi _ { \mathcal { H } } ( m ) = 2 ^ { m } \} \ .\tag{12.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \big ( \big | E ( h ) - \widehat { E } ( h ) \big | > \epsilon \big ) \leqslant 4 \Pi _ { \mathcal { H } } ( 2 m ) \exp \big ( - \frac { m \epsilon ^ { 2 } } { 8 } \big ) .\tag{12.22}
$$

例如，对二分类问题，若D中只有2个示例，则赋予标记的可能结果只有4种；若有3个示例，则可能结果有8种.

N为自然数域.

随着m的增大，中所有假设对D中的示例所能赋予标记的可能结果数也会增大.

定义 12.6 对所有 $m \in \mathbb { N } ,$ 假设空间的增长函数 $\Pi _ { \mathcal { H } } ( m )$ 为

$$
\Pi _ { \mathcal { H } } ( m ) = \operatorname* { m a x } _ { \{ \pmb { x } _ { 1 } , \dots , \pmb { x } _ { m } \} \subseteq \mathcal { X } } \left| \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , \dots , h \left( \pmb { x } _ { m } \right) \right) \vert h \in \mathcal { H } \right\} \right| .\tag{12.21}
$$

增长函数 $\Pi _ { \mathcal { H } } ( m )$ 表示假设空间对m个示例所能赋予标记的最大可能结果数.显然，对示例所能赋予标记的可能结果数越大，的表示能力越强对学习任务的适应能力也越强.

显然，对示例所能赋予标记的可能结果数越大，的表示能力越强对学习任务的适应能力也越强.因此，增长函数描述了假设空间的表示能力，由此反映出假设空间的复杂度.我们可利用增长函数来估计经验误差与泛化误差之间的关系：

定理 12.2 对假设空间 $\mathcal { H } , m \in \mathbb { N } , 0 < \epsilon < 1$ 和任意 $h \in \mathcal H$ 有

证明过程参阅[Vapnik and Chervonenkis, 1971].

$$
P \big ( \big | E ( h ) - \widehat { E } ( h ) \big | > \epsilon \big ) \leqslant 4 \Pi _ { \mathcal { H } } ( 2 m ) \exp \big ( - \frac { m \epsilon ^ { 2 } } { 8 } \big ) .\tag{12.22}
$$

每个假设会把D中示例分为两类，因此称为对分.

假设空间中不同的假设对于D中示例赋予标记的结果可能相同，也可能不同；尽管可能包含无穷多个假设，但其对D中示例赋予标记的可能结果数是有限的：对m个示例，最多有2m个可能结果.对二分类问题来说，中的假设对D中示例赋予标记的每种可能结果称为对D的一种“对分”．若假设空间能实现示例集D上的所有对分，即 $\Pi _ { \mathcal { H } } ( m ) = 2 ^ { m }$ ，则称示例集D能被假设空间“打散”.

现在我们可以正式定义VC维了：

定义12.7 假设空间 的 VC维是能被打散的最大示例集的大小，即

$$
\mathrm { V C } ( \mathcal { H } ) = \operatorname* { m a x } \{ m : \Pi _ { \mathcal { H } } ( m ) = 2 ^ { m } \} \ .\tag{12.23}
$$

${ \mathrm { V C } } ( { \mathcal { H } } ) = d$ 表明存在大小为d的示例集能被假设空间打散.注意：这并不意味着所有大小为d的示例集都能被假设空间打散.细心的读者可能已发现，VC维的定义与数据分布D无关！因此，在数据分布未知时仍能计算出假设空间 的 V 维.

通常这样来计算的VC维:若存在大小为d的示例集能被打散，但不存在任何大小为 $d + 1$ 的示例集能被 打散，则 的 VC 维是 d. 下面给出两个计算 VC 维的例子:

---

## 第 291 页

[Source visual] 机器学习 周志华.pdf: (a)示例集大小为3
Context: 例12.2 二维实平面上的线性划分：令表示二维实平面上所有线性划分构成的集合， $\chi = \mathbb { R } ^ { 2 }$ 由图12.1可知，存在大小为3的示例集可被打散，但不存在大小为4的示例集可被打散.于是，二维实平面上所有线性划分构成的假设空间 的 VC 维为 3.

[Source visual] 机器学习 周志华.pdf: 图 12.1 二维实平面上所有线性划分构成的假设空间的 VC 维为 3
Context: 由定义12.7可知，VC维与增长函数有密切联系，引理12.2给出了二者之间的定量关系 [Sauer, 1972]:

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Pi _ { \mathcal { H } } ( m ) \leqslant \sum _ { i = 0 } ^ { d } { \binom { m } { i } } \ .\tag{12.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathcal { H } _ { | D } = \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m } \right) \right) \big | h \in \mathcal { H } \right\} , } \\
 & { \mathcal { H } _ { | D ^ { \prime } } = \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m - 1 } \right) \right) \big | h \in \mathcal { H } \right\} . } \end{array}
$$

例 12.1 实数域中的区间 a,b]：令 H 表示实数域中所有闭区间构成的集合 $\{ h _ { [ a , b ] } : a , b \in \mathbb { R } , a \leqslant b \} , \ x = \mathbb { R }$ 对 $x \in { \mathcal { X } } ,$ 若 $x \in [ a , b ]$ ，则 $h _ { [ a , b ] } ( x ) = + 1$ 否则 $h _ { [ a , b ] } ( x ) = - 1$ 令 $x _ { 1 } = 0 . 5 , x _ { 2 } = 1 .

5 , x _ { 2 } = 1 . 5 ,$ 则假设空间中存在假设$\{ h _ { [ 0 , 1 ] } , h _ { [ 0 , 2 ] } , h _ { [ 1 , 2 ] } , h _ { [ 2 , 3 ] } \}$ 将 $\{ x _ { 1 } , x _ { 2 } \}$ 打散，所以假设空间的 VC维至少为 $^ { 2 ; }$ 对任意大小为3的示例集 $\{ x _ { 3 } , x _ { 4 } , x _ { 5 } \}$ ，不妨设 $x _ { 3 } < x _ { 4 } < x _ { 5 }$ ，则中不存在任何假设 $h _ { [ a , b ] }$ 能实现对分结果 $\{ ( x _ { 3 } , + ) , ( x _ { 4 } , - ) , ( x _ { 5 } , + ) \}$ . 于是，的 VC 维为 2.

于是，的 VC 维为 2.

例12.2 二维实平面上的线性划分：令表示二维实平面上所有线性划分构成的集合， $\chi = \mathbb { R } ^ { 2 }$ 由图12.1可知，存在大小为3的示例集可被打散，但不存在大小为4的示例集可被打散.于是，二维实平面上所有线性划分构成的假设空间 的 VC 维为 3.

(a)示例集大小为3

图 12.1 二维实平面上所有线性划分构成的假设空间的 VC 维为 3

由定义12.7可知，VC维与增长函数有密切联系，引理12.2给出了二者之间的定量关系 [Sauer, 1972]:

亦称“Sauer引理”

引理 12.2 若假设空间  的 VC 维为 $d ,$ 则对任意 $m \in$ N有

$$
\Pi _ { \mathcal { H } } ( m ) \leqslant \sum _ { i = 0 } ^ { d } { \binom { m } { i } } \ .\tag{12.24}
$$

证明 由数学归纳法证明.

当 m = 1, d = 0 或 d = 1 时，定理成立.假设定理对 $( m - 1 , d - 1 )$ 和 $( m \textrm { -- } 1 , d )$ 成立. 令 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \pmb { . . . }

令 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \pmb { . . . } , \pmb { x } _ { m } \}$ $\boldsymbol { D } ^ { \prime } = \{ \boldsymbol { x } _ { 1 } , \boldsymbol { x } _ { 2 } , \ldots , \boldsymbol { x } _ { m - 1 } \}$ 2

$$
\begin{array} { r l } & { \mathcal { H } _ { | D } = \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m } \right) \right) \big | h \in \mathcal { H } \right\} , } \\
 & { \mathcal { H } _ { | D ^ { \prime } } = \left\{ \left( h \left( \pmb { x } _ { 1 } \right) , h \left( \pmb { x } _ { 2 } \right) , \ldots , h \left( \pmb { x } _ { m - 1 } \right) \right) \big | h \in \mathcal { H } \right\} . }

\end{array}
$$

任何假设 $h \in \mathcal H$ 对 ${ \pmb x } _ { m }$ 的分类结果或为+1，或为-1，因此任何出现在

---

## 第 292 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\vert \mathcal { H } _ { \vert D ^ { \prime } } \vert \leqslant \Pi _ { \mathcal { H } } ( m - 1 ) \leqslant \sum _ { i = 0 } ^ { d } { \binom { m - 1 } { i } } \ .\tag{12.26}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { | \mathcal { H } _ { | D } | = | \mathcal { H } _ { | D ^ { \prime } } | + | \mathcal { H } _ { D ^ { \prime } | D } | \ . } \end{array}\tag{12.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle | \mathcal { H } _ { | D | } | \leqslant \sum _ { i = 0 } ^ { d } { \binom { m - 1 } { i } } + \sum _ { i = 0 } ^ { d - 1 } { \binom { m - 1 } { i } } } \\
 { \displaystyle \qquad = \sum _ { i = 0 } ^ { d } \left( { \binom { m - 1 } { i } } + { \binom { m - 1 } { i - 1 } } \right) } \\
 { \displaystyle \qquad = \sum _ { i = 0 } ^ { d } { \binom { m } { i } } \ , } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\binom { m - 1 } { - 1 } = 0 .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Pi _ { \mathcal { H } } ( m ) \leqslant \big ( \frac { e \cdot m } { d } \big ) ^ { d } .\tag{12.28}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\vert \mathcal { H } _ { D ^ { \prime } \vert D } \vert \leqslant \Pi _ { \mathcal { H } } ( m - 1 ) \leqslant \sum _ { i = 0 } ^ { d - 1 } { \binom { m - 1 } { i } } \ .\tag{12.27}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathcal { H } _ { D ^ { \prime } \mid D } = \bigr \{ ( y _ { 1 } , y _ { 2 } , \dotsc , y _ { m - 1 } ) \in \mathcal { H } _ { | D ^ { \prime } } \mid \exists h , h ^ { ' } \in \mathcal { H } , } \\
 & { \qquad \quad \ : \bigr ( h ( \pmb { x } _ { i } ) = h ^ { ' } ( \pmb { x } _ { i } ) = y _ { i } \bigr ) \wedge \bigr ( h ( \pmb { x } _ { m } ) \neq h ^ { ' } ( \pmb { x } _ { m } ) \bigr ) , 1 \leqslant i \leqslant m - 1 \bigr \} \ . } \end{array}
$$

$\mathcal { H } _ { | D ^ { \prime } }$ 中的串都会在 $\mathcal { H } _ { | D }$ 中出现一次或两次．令 $\mathcal { H } _ { D ^ { \prime } | D }$ 表示在 $\mathcal { H } _ { | D }$ 中出现两次$\mathcal { H } _ { | D ^ { \prime } | }$ 中串组成的集合，即

$$
\begin{array} { r l } & { \mathcal { H } _ { D ^ { \prime } \mid D } = \bigr \{ ( y _ { 1 } , y _ { 2 } , \dotsc , y _ { m - 1 } ) \in \mathcal { H } _ { | D ^ { \prime } } \mid \exists h , h ^ { ' } \in \mathcal { H } , } \\
 & { \qquad \quad \ : \bigr ( h ( \pmb { x } _ { i } ) = h ^ { ' } ( \pmb { x } _ { i } ) = y _ { i } \bigr ) \wedge \bigr ( h ( \pmb { x } _ { m } ) \neq h ^ { ' } ( \pmb { x } _ { m } ) \bigr ) , 1 \leqslant i \leqslant m - 1 \bigr \} \ . }

\end{array}
$$

考虑到 $\mathcal { H } _ { D ^ { \prime } | D }$ 中的串在 $\mathcal { H } _ { | D }$ 中出现了两次，但在 $\mathcal { H } _ { | D ^ { \prime } | }$ 中仅出现了一次，有

$$
\begin{array} { r } { | \mathcal { H } _ { | D } | = | \mathcal { H } _ { | D ^ { \prime } } | + | \mathcal { H } _ { D ^ { \prime } | D } | \ . } \end{array}\tag{12.25}
$$

$D ^ { ' }$ 的大小为m-1,由假设可得

$$
\vert \mathcal { H } _ { \vert D ^ { \prime } } \vert \leqslant \Pi _ { \mathcal { H } } ( m - 1 ) \leqslant \sum _ { i = 0 } ^ { d } { \binom { m - 1 } { i } } \ .\tag{12.26}
$$

令 $Q$ 表示能被 $\mathcal { H } _ { D ^ { \prime } | D }$ 打散的集合，由 $\mathcal { H } _ { D ^ { \prime } | D }$ 定义可知 $Q \cup \{ { \pmb x } _ { m } \}$ 必能被$\mathcal { H } _ { | D }$ 打散.

由于 $\mathcal { H }$ 的 VC 维为 $d ,$ 因此 $\mathcal { H } _ { D ^ { \prime } | D }$ 的 VC 维最大为 $d - 1 ,$ 于是有

$$
\vert \mathcal { H } _ { D ^ { \prime } \vert D } \vert \leqslant \Pi _ { \mathcal { H } } ( m - 1 ) \leqslant \sum _ { i = 0 } ^ { d - 1 } { \binom { m - 1 } { i } } \ .\tag{12.27}
$$

由式(12.25)\~(12.27)可得

$$
\binom { m - 1 } { - 1 } = 0 .

$$

$$
\begin{array} { l } { \displaystyle | \mathcal { H } _ { | D | } | \leqslant \sum _ { i = 0 } ^ { d } { \binom { m - 1 } { i } } + \sum _ { i = 0 } ^ { d - 1 } { \binom { m - 1 } { i } } } \\
 { \displaystyle \qquad = \sum _ { i = 0 } ^ { d } \left( { \binom { m - 1 } { i } } + { \binom { m - 1 } { i - 1 } } \right) } \\
 { \displaystyle \qquad = \sum _ { i = 0 } ^ { d } { \binom { m } { i } } \ , } \end{array}
$$

由集合D的任意性，引理12.2得证.

从引理12.2可计算出增长函数的上界：

推论 12.2 若假设空间  的 VC 维为 $d ,$ 则对任意整数 $m \geqslant d$ 有

e为自然常数.

$$
\Pi _ { \mathcal { H } } ( m ) \leqslant \big ( \frac { e \cdot m } { d } \big ) ^ { d } .\tag{12.28}
$$

---

## 第 293 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \left( E ( h ) - \widehat { E } ( h ) \leqslant \sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta } } { m } } \right) \geqslant 1 - \delta \ .\tag{12.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\epsilon = \sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta } } { m } } ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \Pi _ { \mathfrak { N } } ( m ) \leqslant \displaystyle \sum _ { i = 1 } ^ { d } \binom { m } { i } } & { } \\ & { \leqslant \displaystyle \sum _ { i = 2 } ^ { d } \binom { m } { i } \left( \frac { \langle m \rangle } { 2 } \right) ^ { d - 1 } } \\ & { = \displaystyle \binom { m } { i } \frac { \langle m \rangle } { 2 } + \frac { \langle m \rangle } { 4 } \left( \frac { \langle m \rangle } { 2 } \right) ^ { d } } \\ & { \leqslant \left( \frac { m } { d } \right) ^ { d

证明

$$
\begin{array} { r l } { \Pi _ { \mathfrak { N } } ( m ) \leqslant \displaystyle \sum _ { i = 1 } ^ { d } \binom { m } { i } } & { } \\
 & { \leqslant \displaystyle \sum _ { i = 2 } ^ { d } \binom { m } { i } \left( \frac { \langle m \rangle } { 2 } \right) ^ { d - 1 } } \\
 & { = \displaystyle \binom { m } { i } \frac { \langle m \rangle } { 2 } + \frac { \langle m \rangle } { 4 } \left( \frac { \langle m \rangle } { 2 } \right) ^ { d } } \\
 & { \leqslant \left( \frac { m } { d } \right) ^ { d - 1 } \frac { \langle m \rangle } { 4 } \left( \frac { m } { i } \right) ^ { 2 } } \\
 & { = \left( \frac { m } { d } \right) ^ { d } \displaystyle \sum _ { i = 1 } ^ { d } \left( \frac { m } { i } \right) ^ { 2 } } \\
 & { = \displaystyle \binom { m } { d } ^ { 3 } \left( 1 + \frac { d } { m } \right) ^ { m } } \\
 & { \leqslant \left( \frac { \langle m \rangle } { d } \right) ^ { d } }

1 + \frac { d } { m } \right) ^ { m } } \\
 & { \leqslant \left( \frac { \langle m \rangle } { d } \right) ^ { d } } \end{array}
$$

根据推论12.2和定理 12.2 可得基于 VC 维的泛化误差界：

定理 12.3 若假设空间  的 VC 维为 $d ,$ 则对任意 $m > d , 0 < \delta < 1$ 和$h \in \mathcal H$ 有

$$
P \left( E ( h ) - \widehat { E } ( h ) \leqslant \sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta } } { m } } \right) \geqslant 1 - \delta \ .\tag{12.

\tag{12.29}
$$

证明令 $\begin{array} { r } { 4 \Pi _ { \mathcal { H } } ( 2 m ) \exp ( - \frac { m \epsilon ^ { 2 } } { 8 } ) \leqslant 4 ( \frac { 2 e m } { d \cdot } ) ^ { d } \exp ( - \frac { m \epsilon ^ { 2 } } { 8 } ) = \delta _ { \mathrm { r } } } \end{array}$ 解得

$$
\epsilon = \sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta } } { m } } ~ ,
$$

代入定理 12.2,于是定理12.3 得证.

由定理12.3可知，式(12.29)的泛化误差界只与样例数目m有关，收敛速率为 $\begin{array} { r } { O ( \frac { 1 } { \sqrt { m } } ) } \end{array}$ ，与数据分布 D 和样例集 D无关. 因此，基于 VC维的泛化误差界是分布无关(distribution-free)、数据独立(data-independent)的.

---

## 第 294 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\sqrt { \frac { ( \ln 2 / \delta ^ { \prime } ) } { 2 m } } = { \frac { \epsilon } { 2 } } \ ,\tag{12.32}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( g ) = \operatorname* { m i n } _ { h \in \mathcal H } E ( h ) \ .\tag{12.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P \Big ( E ( h ) - \widehat { E } ( \dot { h } ) \leqslant \frac { \epsilon } { 2 } \Big ) \geqslant 1 - \frac { \delta } { 2 } \ . 
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle E ( h ) - E ( g ) \leqslant { \widehat E } ( h ) + \frac { \epsilon } { 2 } - \left( { \widehat E } ( g ) - \frac { \epsilon } { 2 } \right) } \\
 { \displaystyle \qquad = { \widehat E } ( h ) - { \widehat E } ( g ) + \epsilon } \\
 { \displaystyle \qquad \leqslant \epsilon } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \widehat E } ( h ) = \operatorname* { m i n } _ { h ^ { \prime } \in \mathcal H } { \widehat E } ( h ^ { \prime } ) \ ,\tag{12.30}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\delta ^ { ' } = \frac { \delta } { 2 } ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\widehat { E } ( g ) - \frac { \epsilon } { 2 } \leqslant E ( g ) \leqslant \widehat { E } ( g ) + \frac { \epsilon } { 2 }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta ^ { \prime } } } { m } } = \frac { \epsilon } { 2 } ~ ,\tag{12.34}
$$

令h表示学习算法Σ输出的假设，若h满足

$$
{ \widehat E } ( h ) = \operatorname* { m i n } _ { h ^ { \prime } \in \mathcal H } { \widehat E } ( h ^ { \prime } ) \ ,\tag{12.30}
$$

则称 Σ为满足经验风险最小化(Empirical Risk Minimization，简称 ERM) 原则的算法.我们有下面的定理

定理 12.4 任何 VC 维有限的假设空间  都是(不可知) PAC 可学习的.

证明 假设£为满足经验风险最小化原则的算法，h为学习算法£输出的假设.令g表示中具有最小泛化误差的假设，即

$$
E ( g ) = \operatorname* { m i n } _ { h \in \mathcal H } E ( h ) \ .\tag{12.31}
$$

$$
\delta ^ { ' } = \frac { \delta } { 2 } ~ ,
$$

$$
\sqrt { \frac { ( \ln 2 / \delta ^ { \prime } ) } { 2 m } } = { \frac { \epsilon } { 2 } } \ ,\tag{12.32}
$$

由推论 12.1 可知

$$
\widehat { E } ( g ) - \frac { \epsilon } { 2 } \leqslant E ( g ) \leqslant \widehat { E } ( g ) + \frac { \epsilon } { 2 }
$$

至少以 $1 - \delta / 2$ 的概率成立. 令

$$
\sqrt { \frac { 8 d \ln \frac { 2 e m } { d } + 8 \ln \frac { 4 } { \delta ^ { \prime } } } { m } } = \frac { \epsilon } { 2 } ~ ,\tag{12.34}
$$

则由定理 12.3 可知

$$
P \Big ( E ( h ) - \widehat { E } ( \dot { h } ) \leqslant \frac { \epsilon } { 2 } \Big ) \geqslant 1 - \frac { \delta } { 2 } \ .

$$

从而可知

$$
\begin{array} { l } { \displaystyle E ( h ) - E ( g ) \leqslant { \widehat E } ( h ) + \frac { \epsilon } { 2 } - \left( { \widehat E } ( g ) - \frac { \epsilon } { 2 } \right) } \\
 { \displaystyle \qquad = { \widehat E } ( h ) - { \widehat E } ( g ) + \epsilon } \\
 { \displaystyle \qquad \leqslant \epsilon } \end{array}
$$

---

## 第 295 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\underset { h \in \mathcal { H } } { \mathrm { a r g m a x } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } y _ { i } h ( \pmb { x } _ { i } ) \mathrm { ~ . ~ }\tag{12.37}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { c } { { \displaystyle \widehat E ( h ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { I } ( h ( x _ { i } ) \neq y _ { i } ) } } \\
 { { \displaystyle ~ = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { 1 - y _ { i } h ( x _ { i } ) } { 2 } ~ } } \\
 { { \displaystyle ~ = \frac { 1 } { 2 } - \frac { 1 } { 2 m } \sum _ { i = 1 } ^ { m } y _ { i } h ( x _ { i } ) ~ , } } \end{array}\tag{12.36}
$$

以至少1-δ的概率成立. 由式(12.32)和(12.34)可以解出 $m ,$ 再由的任意性可知定理12.4得证.

12.5 Rademacher复杂度

12.4节提到，基于VC维的泛化误差界是分布无关、数据独立的，也就是说，对任何数据分布都成立.这使得基于VC维的可学习性分析结果具有一定的“普适性”；但从另一方面来说，由于没有考虑数据自身，基于VC维得到的泛化误差界通常比较“松”，对那些与学习问题的典型情况相差甚远的较“坏”分布来说尤其如此.

这个名字是为了纪念德国数学家H. Rademach-er (1892–1969).

Rademacher 复杂度(Rademacher complexity) 是另一种刻画假设空间复杂度的途径，与VC维不同的是，它在一定程度上考虑了数据分布.

给定训练集 $D = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { m } ,

y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { m } , y _ { m } ) \}$ ，假设h的经验误差为

$$
\begin{array} { c } { { \displaystyle \widehat E ( h ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \mathbb { I } ( h ( x _ { i } ) \neq y _ { i } ) } } \\
 { { \displaystyle ~ = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { 1 - y _ { i } h ( x _ { i } ) } { 2 } ~ } } \\
 { { \displaystyle ~ = \frac { 1 } { 2 } - \frac { 1 } { 2 m } \sum _ { i = 1 } ^ { m } y _ { i } h ( x _ { i } ) ~ , } } \end{array}\tag{12.36}
$$

其中 $\textstyle { \frac { 1 } { m } } \sum _ { i = 1 } ^ { m } y _ { i } h ( { \pmb x } _ { i } )$ 体现了预测值 $h ( \pmb { x } _ { i } )$ 与样例真实标记 $y _ { i }$ 之间的一致性，若对于所有 $i \in \{ 1 , 2 , \dots ,

2 , \dots , m \}$ 都有 $h ( \pmb { x } _ { i } ) = y _ { i }$ ，则 $\textstyle { \frac { 1 } { m } } \sum _ { i = 1 } ^ { m } y _ { i } h ( { \pmb x } _ { i } )$ 取最大值1. 也就是说，经验误差最小的假设是

$$
\underset { h \in \mathcal { H } } { \mathrm { a r g m a x } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } y _ { i } h ( \pmb { x } _ { i } ) \mathrm { ~ . ~ }\tag{12.37}
$$

然而，现实任务中样例的标记有时会受到噪声影响，即对某些样例 $( { \pmb x } _ { i } , y _ { i } )$ 其 $y _ { i }$ 或许已受到随机因素的影响，不再是 $\pmb { x } _ { i }$ 的真实标记. 在此情形 ${ \mathrm { ~ \mathsf ~ { ~ F ~ } ~ } } _ { : }$ 选择假设空间中在训练集上表现最好的假设，有时还不如选择中事先已考虑了随机噪声影响的假设.

考虑随机变量 $\sigma _ { i } ,$ 它以0.5的概率取值-1,0.5的概率取值+1，称为

---

## 第 296 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R _ { m } ( \mathcal { F } ) = \mathbb { E } _ { Z \subseteq \mathcal { Z } : | Z | = m } \Big [ \widehat { R } _ { Z } ( \mathcal { F } ) \Big ] \ .\tag{12.41}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { s u p } _ { h \in \mathcal { H } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } h ( \pmb { x } _ { i } ) \ .\tag{12.38}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\widehat { R } _ { Z } ( \mathcal { F } ) = \mathbb { E } _ { \pmb { \sigma } } \Big [ \operatorname* { s u p } _ { f \in \mathcal { F } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } f ( z _ { i } ) \Big ] \ .\tag{12.40}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } _ { \pmb { \sigma } } \Big [ \operatorname* { s u p } _ { h \in \mathcal { H } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } h ( \pmb { x } _ { i } ) \Big ] \mathrm { ~ , ~ }\tag{12.39}
$$

Rademacher 随机变量. 基于 $\sigma _ { i } ,$ 可将式(12.37)重写为

H是无限假设空间，有可能取不到最大值，因此使用上确界代替最大值.

$$
\operatorname* { s u p } _ { h \in \mathcal { H } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } h ( \pmb { x } _ { i } ) \ .\tag{12.38}
$$

考虑中的所有假设，对式(12.38)取期望可得

$$
\mathbb { E } _ { \pmb { \sigma } } \Big [ \operatorname* { s u p } _ { h \in \mathcal { H } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } h ( \pmb { x } _ { i } ) \Big ] \mathrm { ~ , ~ }\tag{12.39}
$$

其中 $\pmb { \sigma } = \{ \sigma _ { 1 } , \sigma _ { 2 } , . . . , \sigma _ { m } \}$ .

. . , \sigma _ { m } \}$ . 式(12.39)的取值范围是[0,1]，它体现了假设空间的表达能力，例如，当 $| \mathcal { H } | = 1$ 时，中仅有一个假设，这时可计算出式(12.39) 的值为 $0 ;$ 当 $| \mathcal { H } | = 2 ^ { m }$ 且能打散 D时，对任意 $\pmb { \sigma }$ 总有一个假设使得 $h ( \pmb { x } _ { i } ) = \sigma _ { i } ~ ( i = 1 , 2 , . . . , m )$ ,这时可计算出式(12.39)的值为1.

考虑实值函数空间 F：Z → R. 令 $Z = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { m } \}$ ，其中 $z _ { i } \in { \mathcal { Z } } ,$ 将式(12.39)中的χ和 替换为 Z和 $\mathcal { F }$ 可得

定义 12.

$ 将式(12.39)中的χ和 替换为 Z和 $\mathcal { F }$ 可得

定义 12.8 函数空间 F 关于 Z的经验 Rademacher 复杂度

$$
\widehat { R } _ { Z } ( \mathcal { F } ) = \mathbb { E } _ { \pmb { \sigma } } \Big [ \operatorname* { s u p } _ { f \in \mathcal { F } } \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \sigma _ { i } f ( z _ { i } ) \Big ] \ .\tag{12.40}
$$

经验Rademacher复杂度衡量了函数空间F与随机噪声在集合Z中的相关性.通常我们希望了解函数空间F在Z上关于分布D的相关性，因此，对所有从D独立同分布采样而得的大小为m的集合Z求期望可得

定义 12.9 函数空间 F 关于 Z 上分布 D 的 Rademacher 复杂度

$$
R _ { m } ( \mathcal { F } ) = \mathbb { E } _ { Z \subseteq \mathcal { Z } : | Z | = m } \Big [ \widehat { R } _ { Z } ( \mathcal { F } ) \Big ] \ .\tag{12.

\tag{12.41}
$$

基于 Rademacher 复杂度可得关于函数空间 F的泛化误差界 [Mohri et al.2012]:

定理 12.5 对实值函数空间 ${ \mathcal { F } } \colon { \mathcal { Z } } \to [ 0 , 1 ] ,$ 根据分布D从Z中独立同分布采样得到示例集 $Z = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { m } \} , z _ { i } \in \mathcal { Z } , 0 < \delta < 1$ ，对任意 $f \in { \mathcal { F } } _ { : }$ 以

---

## 第 297 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { c } { { \Phi ( Z ) - \Phi ( Z ^ { ' } ) \leqslant \displaystyle \frac { 1 } { m } \ : , } } \\
 { { \leqslant \Phi ( Z ) - \Phi ( Z ^ { ' } ) | \leqslant \displaystyle \frac { 1 } { m } \ : . } } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \widehat E _ { Z } ( f ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) ~ } , } \\
 { { \displaystyle \Phi ( Z ) = \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } \big [ f \big ] - \widehat E _ { Z } ( f ) ~ } , } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } \big [ f ( z ) \big ] \leqslant \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) + 2 R _ { m } ( \mathcal { F } ) + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.42}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } \big [ f ( z ) \big ] \leqslant \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) + 2 \widehat { R } _ { Z } ( \mathcal { F } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } \ .\tag{12.43}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } {  { \Phi ( Z ^ { \prime } ) - \Phi ( Z ) = \Big ( \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } [ f ] - \widehat { E } _ { Z ^ { \prime } } ( f ) \Big ) - \Big ( \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } [ f ] - \widehat { E } _ { Z } ( f ) \Big ) } } \\ & { \leqslant \operatorname* { s u p } _ { f \in \mathcal { F } } \widehat { E } _ { Z } ( f ) - \widehat { E } _ { Z ^ { \prime } } ( f ) } \\ & { = \operatorname* { s u p }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Phi ( Z ) \leqslant \mathbb { E } _ { Z } [ \Phi ( Z ) ] + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } }\tag{12.44}
$$

至少1-δ的概率有

$$
\mathbb { E } \big [ f ( z ) \big ] \leqslant \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) + 2 R _ { m } ( \mathcal { F } ) + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.42}
$$

$$
\mathbb { E } \big [ f ( z ) \big ] \leqslant \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) + 2 \widehat { R } _ { Z } ( \mathcal { F } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } \ .\tag{12.43}
$$

证明令

$$
\begin{array} { l } { { \displaystyle \widehat E _ { Z } ( f ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( z _ { i } ) ~ } , } \\
 { { \displaystyle \Phi ( Z ) = \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } \big [ f \big ] - \widehat E _ { Z } ( f ) ~ } ,

} \end{array}
$$

同时，令 $Z ^ { ' }$ 为只与 $Z$ 有一个示例不同的训练集，不妨设 $z _ { m } \in Z$ 和 $\pmb { z } _ { m } ^ { \prime } \in { Z } ^ { \prime }$ 为不同示例，可得

$$
\begin{array} { r l } {  { \Phi ( Z ^ { \prime } ) - \Phi ( Z ) = \Big ( \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } [ f ] - \widehat { E } _ { Z ^ { \prime } } ( f ) \Big ) - \Big ( \operatorname* { s u p } _ { f \in \mathcal { F } } \mathbb { E } [ f ] - \widehat { E } _ { Z } ( f ) \Big ) } } \\
 & { \leqslant \operatorname* { s u p } _ { f \in \mathcal { F } } \widehat { E } _ { Z } ( f ) - \widehat { E } _ { Z ^ { \prime } } ( f ) } \\
 & { = \operatorname* { s u p } _ { f \in \mathcal { F } } \frac { f ( z _ { m } ) - f ( z _ { m } ^ { \prime } ) } { m } } \\
 & { \leqslant \frac { 1 } { m } . }

} \end{array}
$$

同理可得

$$
\begin{array} { c } { { \Phi ( Z ) - \Phi ( Z ^ { ' } ) \leqslant \displaystyle \frac { 1 } { m } \ : , } } \\
 { { \leqslant \Phi ( Z ) - \Phi ( Z ^ { ' } ) | \leqslant \displaystyle \frac { 1 } { m } \ : . } } \end{array}
$$

根据 McDiarmid 不等式(12.7)可知，对任意 $\delta \in ( 0 , 1 )$

$$
\Phi ( Z ) \leqslant \mathbb { E } _ { Z } [ \Phi ( Z ) ] + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } }\tag{12.44}
$$

---

## 第 298 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Phi ( Z ) \leqslant 2 \widehat { R } _ { Z } ( \mathcal { F } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }\tag{12.46}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R _ { m } ( \mathcal { F } ) \leqslant \widehat { R } _ { Z } ( \mathcal { F } ) + \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }\tag{12.45}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \mathbb { E } _ { z } \| \Phi ( z ) \| _ { 2 } - \mathbb { E } _ { \mathbb { E } _ { \phi } } \Big [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \Big ( \| \bar { x } _ { z } \| ^ { 2 } \Big ) \Big ] } & { } \\ & { = \mathbb { E } _ { \phi } \Big [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \Big ( \mathbb { E } _ { \phi } ( f ) - \bar { E } _ { z } ( f ) \Big ) \Big ] } \\ & { \quad \quad \quad \quad \quad \quad \quad \

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Phi ( Z ) \leqslant \mathbb { E } _ { Z } [ \Phi ( Z ) ] + \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }
$$

以至少1-δ的概率成立. 下面来估计 $\mathbb { E } _ { Z } [ \Phi ( Z ) ]$ 的上界：

利用 Jensen 不等式(12.4) 和上确界函数的凸性.

$$
\begin{array} { r l } { \mathbb { E } _ { z } \| \Phi ( z ) \| _ { 2 } - \mathbb { E } _ { \mathbb { E } _ { \phi } } \Big [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \Big ( \| \bar { x } _ { z } \| ^ { 2 } \Big ) \Big ] } & { } \\
 & { = \mathbb { E } _ { \phi } \Big [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \Big ( \mathbb { E } _ { \phi } ( f ) - \bar { E } _ { z } ( f ) \Big ) \Big ] } \\
 & { \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad }  \\
 & { \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad } \\
 & { = \mathbb { E } _ { z

\quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad } \\
 & { = \mathbb { E } _ { z } \mathbb { E } _ { z } \bigg [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \frac { \displaystyle \hat { E } _ { z } ( f ) - \bar { E } _ { z } ( f ) } { \mathrm { e x } ^ { \lambda } } \Big ] \Big [ \left( f \frac { \bar { x } _ { z } } { t \mathrm { e } ^ { \lambda } } \right) - \frac { \bar { x } _ { z } ( f ) } { t \mathrm { e x } ^ { \lambda } } \Big ] } \\
 & { = \mathbb { E } _ { z } \mathbb { E } _ { z } \bigg [ \frac { \operatorname* { m a x } } { t \mathrm { e } ^ { \lambda } } \frac { 1 } { t \mathrm { e x } ^ { \lambda } } \frac { \displaystyle \hat { E } _ { z } ( f ) } { \mathrm { e x } ^ { \lambda } } \bigg ] \Big [ \left( f _ { z } ^ { \lambda } \right) - f ( \bar { x } _ { z } ) \Big ] \bigg ] } \\
 & { \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad

- f ( \bar { x } _ { z } ) \Big ] \bigg ] } \\
 & { \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad \quad } \\
 &  \quad = \mathbb { E } _ { \phi } \mathcal { L } _  \phi  \end{array}
$$

$\sigma _ { i } \xrightarrow { \mathrm { ~ E ~ } } - \sigma _ { i }$ 分布相同.

至此，式(12.42)得证. 由定义12.9可知，改变Z中的一个示例对 $\widehat { R } _ { Z } ( \mathcal { F } )$ 的值所造成的改变最多为 $1 / m .$ 由McDiarmid 不等式(12.7)可知，

$$
R _ { m } ( \mathcal { F } ) \leqslant \widehat { R } _ { Z } ( \mathcal { F } ) + \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }\tag{12.45}
$$

以至少 $1 - \delta / 2$ 的概率成立.

再由式(12.44)可知，

$$
\Phi ( Z ) \leqslant \mathbb { E } _ { Z } [ \Phi ( Z ) ] + \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }
$$

以至少 $1 - \delta / 2$ 的概率成立. 于是，

$$
\Phi ( Z ) \leqslant 2 \widehat { R } _ { Z } ( \mathcal { F } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } }\tag{12.46}
$$

以至少1－δ的概率成立. 至此，式(12.43)得证.

需注意的是，定理12.5 中的函数空间 F是区间[0,1]上的实值函数，因此定理12.5只适用于回归问题.对二分类问题，我们有下面的定理：

---

## 第 299 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f _ { h } ( z ) = f _ { h } ( x , y ) = \mathbb { I } ( h ( x ) \neq y ) ~ ,\tag{12.49}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( h ) \leqslant \widehat { E } ( h ) + R _ { m } ( \mathcal { H } ) + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.47}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \widehat { N } _ { \mathbf { Z } } ( \widehat { T } _ { N } ) = \mathbf { E } _ { \mathbf { e } } [ \underset { N \leq t \leq n } { \operatorname* { s u p } } [ \underset { m = 1 } { \overset { N } { \sum } } \underset { m = 1 } { \overset { N } { \sum } } \underset { m = 1 } { \overset { N } { \sum } } d ( \widehat { \mathbf { x } } _ { \mathbf { i } } ( \mathbf { x } _ { \mathbf { i } } , \mathbf { y } _ { t } ) ) ] , } \\ & { = \mathbf { E } _ { \mathbf { e } } [ \u

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R _ { m } ( \mathcal { F _ { H } } ) = \frac 1 2 R _ { m } ( \mathcal { H } ) \ .\tag{12.51}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( h ) \leqslant \widehat { E } ( h ) + \widehat { R } _ { D } ( \mathcal { H } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } \ .\tag{12.48}
$$

定理 12.6 对假设空间 $\mathcal { H } \colon \mathcal { X } \to \{ - 1 , + 1 \}$ ，根据分布 D 从 χ 中独立同分布采样得到示例集 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } \} , \pmb { x } _ { i } \in \pmb { \mathcal { X } } , 0 < \delta < 1$ ，对任意 $h \in \mathcal { H } ,$ 以至少1－δ的概率有

$$
E ( h ) \leqslant \widehat { E } ( h ) + R _ { m } ( \mathcal { H } ) + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.47}
$$

$$
E ( h ) \leqslant \widehat { E } ( h ) + \widehat { R } _ { D } ( \mathcal { H } ) + 3 \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } \ .\tag{12.48}
$$

证明 对二分类问题的假设空间，令 $\mathcal { Z } = \mathcal { X } \times \{ - 1 , + 1 \}$ ，则中的假设h变形为

$$
f _ { h } ( z ) = f _ { h } ( x ,

+ 1 \}$ ，则中的假设h变形为

$$
f _ { h } ( z ) = f _ { h } ( x , y ) = \mathbb { I } ( h ( x ) \neq y ) ~ ,\tag{12.49}
$$

于是就可将值域为 {-1,+1} 的假设空间  转化为值域为 [0,1] 的函数空间$\mathcal { F } _ { \mathcal { H } } = \{ f _ { h } : h \in \mathcal { H } \}$ .由定义12.8,有

$$
\begin{array} { r l } { \widehat { N } _ { \mathbf { Z } } ( \widehat { T } _ { N } ) = \mathbf { E } _ { \mathbf { e } } [ \underset { N \leq t \leq n } { \operatorname* { s u p } } [ \underset { m = 1 } { \overset { N } { \sum } } \underset { m = 1 } { \overset { N } { \sum } } \underset { m = 1 } { \overset { N } { \sum } } d ( \widehat { \mathbf { x } } _ { \mathbf { i } } ( \mathbf { x } _ { \mathbf { i } } , \mathbf { y } _ { t } ) ) ] ,

\mathbf { y } _ { t } ) ) ] , } \\
 & { = \mathbf { E } _ { \mathbf { e } } [ \underset { k \leq n } { \operatorname* { s u p } } \frac { 1 } { \underset { m = 1 } { \overset { N } { \sum } } } \underset { m = 1 } { \overset { N } { \sum } } d ( k ( \mathbf { x } _ { \mathbf { i } } ) ,

\neq \mathbf { y } _ { \mathbf { i } } ) ] } \\
 & { = \mathbf { E } _ { \mathbf { e } } [ \underset { 0 \leq t \leq n } { \operatorname* { s u p } } \frac { 1 } { \underset { m = 1 } { \overset { N } { \sum } } } \underset { m = 1 } { \overset { N } { \sum } } d ( \frac { 1 } { k ( \mathbf { x } _ { \mathbf { i } } ) } ) ] } \\
 & { - \frac { 1 } { 2 } T _ { \mathbf { e } } [ \underset { m = 1 } { \overset { N } { \sum } } \underset { k \leq n } { \overset { N } { \sum } } d ( \frac { 1 } { k ( \mathbf { x } _ { \mathbf { i } } ) } ) \underset { m = 1 } { \overset { N } { \sum } } [ - ( \mathbf { y } _ { \mathbf { i } } ^ { n } ,

\mathbf { k } ( \mathbf { x } _ { \mathbf { i } } ) ) ]  } \\
 &   - \frac { 1 } { 2 } \mathbf { E } _ { \mathbf { e } } [ \underset { m = 1 } { \overset { N } { \sum } } \underset { m = 1 } { \overset { N } { \sum } } ( - ( \mathbf { y } _ { \mathbf { i } } ^ { n } , \mathbf { k } ( \mathbf { x } _ { \mathbf { i } } ) ) ) ] \end{array}
$$

-yiσi与σi分布相同.

(12.50)

对式(12.50)求期望后可得

$$
R _ { m } ( \mathcal { F _ { H } } ) = \frac 1 2 R _ { m } ( \mathcal { H } ) \ .\tag{12.51}
$$

由定理 12.5和式(12.50)\~(12.51)，定理 12.6 得证.

---

## 第 300 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( h ) \leqslant \widehat { E } ( h ) + \sqrt { \frac { 2 d \ln \frac { e m } { d } } { m } } + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.53}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R _ { m } ( \mathcal { H } ) \leqslant \sqrt { \frac { 2 \ln \Pi _ { \mathcal { H } } ( m ) } { m } } .\tag{12.52}
$$

定理12.6 给出了基于Rademacher 复杂度的泛化误差界. 与定理12.3对比可知，基于 VC 维的泛化误差界是分布无关、数据独立的，而基于Rademacher复杂度的泛化误差界(12.47)与分布D有关，式(12.48)与数据D有关. 换言之，基于Rademacher复杂度的泛化误差界依赖于具体学习问题上的数据分布，有点类似于为该学习问题“量身定制”的，因此它通常比基于VC维的泛化误差界更紧一些.

值得一提的是，关于Rademacher复杂度与增长函数，有如下定理:

证明过程参阅 [Mohri et al., 2012].

值得一提的是，关于Rademacher复杂度与增长函数，有如下定理:

证明过程参阅 [Mohri et al., 2012].

定理 12.7 假设空间 H 的 Rademacher复杂度 $R _ { m } ( { \mathcal { H } } )$ 与增长函数$\Pi _ { \mathcal { H } } ( m )$ 满足

$$
R _ { m } ( \mathcal { H } ) \leqslant \sqrt { \frac { 2 \ln \Pi _ { \mathcal { H } } ( m ) } { m } } .\tag{12.52}
$$

由式(12.47)，(12.52)和推论 12.2 可得

$$
E ( h ) \leqslant \widehat { E } ( h ) + \sqrt { \frac { 2 d \ln \frac { e m } { d } } { m } } + \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } ,\tag{12.53}
$$

也就是说，我们从Rademacher复杂度和增长函数能推导出基于VC 维的泛化误差界.

12.6 稳定性

无论是基于 VC 维还是Rademacher复杂度来推导泛化误差界，所得到的结果均与具体学习算法无关，对所有学习算法都适用．这使得人们能够脱离具体学习算法的设计来考虑学习问题本身的性质，但在另一方面，若希望获得与算法有关的分析结果，则需另辟蹊径.稳定性(stability分析是这方面一个值得关注的方向.

顾名思义，算法的“稳定性”考察的是算法在输入发生变化时，输出是否会随之发生较大的变化.学习算法的输入是训练集，因此下面我们先定义训练集的两种变化.

给定 $D = \left\{ z _ { 1 } = ( x _ { 1 } , y _ { 1 } ) , z _ { 2 } = ( x _ { 2 } , y _ { 2 } ) , \ldots , z _ { m } = ( x _ { m } , y _ { m } ) \right\} , x _ { i } \in \mathcal { X }$ 是来自分布D的独立同分布示例 $y _ { i } = \{ - 1 , + 1 \}$ .对假设空间 H： $\mathcal { X }  \{ - 1 , + 1 \}$ 和学习算法 ${ \mathfrak { L } } ,$ 令 $\mathfrak { L } _ { D } \in \mathcal { H }$ 表示基于训练集D从假设空间中学得的假设.考虑D的以下变化：

---

## 第 301 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad \left| \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { i } } , z ) \right| } \\
 & { \leqslant \left| \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \right| + \left| \ell ( \mathfrak { L } _ { D ^ { i } } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \right| } \\
 & { \leqslant 2 \beta \ , } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\widehat { \ell } ( \mathfrak { L } , D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \ell ( \mathfrak { L } _ { D } , z _ { i } ) \ .\tag{12.55}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
D ^ { i } = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { i - 1 } , z _ { i } ^ { ' } , z _ { i + 1 } , \ldots , z _ { m } \} ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \cal D } ^ { \backslash i } = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { i - 1 } , z _ { i + 1 } , \ldots , z _ { m } \} ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \ell ( \mathfrak { L } , \mathcal { D } ) = \mathbb { E } _ { { \pmb x } \in \mathcal { X } , z = ( { \pmb x } , { \pmb y } ) } \left[ \ell ( \mathfrak { L } _ { D } , z ) \right] \ . } \end{array}\tag{12.54}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \big | \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \big | \leqslant \beta , \ i = 1 , 2 , \ldots , m , } \end{array}\tag{12.57}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell _ { l o o } ( \mathfrak { L } , D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z _ { i } ) \ .\tag{12.56}
$$

• $D ^ { \backslash i }$ 表示移除D中第i个样例得到的集合

$$
{ \cal D } ^ { \backslash i } = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { i - 1 } , z _ { i + 1 } , \ldots , z _ { m } \} ,
$$

● $D ^ { i }$ 表示替换D 中第i个样例得到的集合

$$
D ^ { i } = \{ z _ { 1 } , z _ { 2 } , \ldots , z _ { i - 1 } , z _ { i } ^ { ' } , z _ { i + 1 } , \ldots , z _ { m } \} ,
$$

其中 $\pmb { z } _ { i } ^ { \prime } = ( \pmb { x } _ { i } ^ { \prime } , y _ { i } ^ { \prime } ) , \pmb { x } _ { i } ^ { \prime }$ 服从分布D并独立于D.

损失函数 $\ell ( \mathfrak { L } _ { D } ( \pmb { x } ) , y ) : y \times y \to \mathbb { R } ^ { + }$ 刻画了假设 $\mathfrak { L } _ { D }$ 的预测标记 $\mathfrak { L } _ { D } ( \pmb { x } )$ 与真实标记 $_ y$ 之间的差别，简记为 $\ell ( \mathfrak { L } _ { D } , z )$ .下面定义关于假设 $\mathfrak { L } _ { D }$ 的几种损失.

· 泛化损失

$$
\begin{array} { r } { \ell ( \mathfrak { L } , \mathcal { D } ) = \mathbb { E } _ { { \pmb x } \in \mathcal { X } , z = ( { \pmb x } , { \pmb y } ) } \left[ \ell ( \mathfrak { L } _ { D } , z ) \right] \ . } \end{array}\tag{12.54}
$$

• 经验损失

$$
\widehat { \ell } ( \mathfrak { L } , D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \ell ( \mathfrak { L } _ { D } , z _ { i } ) \ .\tag{12.

z _ { i } ) \ .\tag{12.55}
$$

• 留一(leave-one-out)损失

$$
\ell _ { l o o } ( \mathfrak { L } , D ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z _ { i } ) \ .\tag{12.56}
$$

下面定义算法的均匀稳定性(uniform stability):

定义 12.10 对任何 $\pmb { x } \in \mathcal { X } , z = ( \pmb { x } , y )$ ，若学习算法C满足

$$
\begin{array} { r } { \big | \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \big | \leqslant \beta , \ i = 1 , 2 , \ldots , m , } \end{array}\tag{12.57}
$$

则称C关于损失函数l满足 $\beta \mathrm { - }$ 均匀稳定性.

m , } \end{array}\tag{12.57}
$$

则称C关于损失函数l满足 $\beta \mathrm { - }$ 均匀稳定性.

显然，若算法C关于损失函数l满足 $\beta \mathrm { - }$ 均匀稳定性，则有

$$
\begin{array} { r l } & { \quad \left| \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { i } } , z ) \right| } \\
 & { \leqslant \left| \ell ( \mathfrak { L } _ { D } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \right| + \left| \ell ( \mathfrak { L } _ { D ^ { i } } , z ) - \ell ( \mathfrak { L } _ { D ^ { \backslash i } } , z ) \right| } \\
 & { \leqslant 2 \beta \ , } \end{array}
$$

---

## 第 302 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell ( \mathfrak { L } , \mathcal { D } ) \lesssim \widehat { \ell } ( \mathfrak { L } , D ) + \frac { 2 } { m } + \big ( 4 + M \big ) \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } \ .\tag{12.60}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant { \widehat { \ell } } ( \mathfrak { L } , D ) + 2 \beta + { \left( 4 m \beta + M \right) } \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } }  \ ,\tag{12.58}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant \ell _ { l o o } ( \mathfrak { L } , D ) + \beta + \left( 4 m \beta + M \right) \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } \ .\tag{12.59}
$$

也就是说，移除示例的稳定性包含替换示例的稳定性.

若损失函数l有界，即对所有D和 $\pmb { z } = ( \pmb { x } , \pmb { y } )$ 有 $0 \leqslant l ( \mathfrak { L } _ { D } , z ) \leqslant M$ ，则有[Bousquet and Elisseeff, 2002]:

证明过程参阅 [Bousquet and Elisseeff, 2002].

定理12.8 给定从分布D上独立同分布采样得到的大小为m的示例集$D ,$ 若学习算法C满足关于损失函数l的 $\beta -$ 均匀稳定性，且损失函数l的上界为 $M , 0 < \delta < 1$ ，则对任意 $m \geqslant 1$ ，以至少1-δ的概率有

$$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant { \widehat { \ell } } ( \mathfrak { L } , D ) + 2 \beta + { \left( 4 m \beta + M \right) } \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } }  \ ,\tag{12.58}
$$

$$
\ell ( \mathfrak { L } ,

\tag{12.58}
$$

$$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant \ell _ { l o o } ( \mathfrak { L } , D ) + \beta + \left( 4 m \beta + M \right) \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } \ .\tag{12.59}
$$

定理12.8给出了基于稳定性分析推导出的学习算法£学得假设的泛化误差界． 从式(12.58)可看出，经验损失与泛化损失之间差别的收敛率为 $\beta \sqrt { m } ;$ 若$\beta = O ( \textstyle { \frac { 1 } { m } } )$ ，则可保证收敛率为 $\begin{array} { r } { O ( \frac { 1 } { \sqrt { m } } ) } \end{array}$ . 与定理12.3和定理12.6 比较可知，这与基于 VC 维和 Rademacher 复杂度得到的收敛率一致.

需注意，学习算法的稳定性分析所关注的是 $\left| \widehat { \ell } ( \mathfrak { L } , D ) - \ell ( \mathfrak { L } ,

D ) - \ell ( \mathfrak { L } , \mathcal { D } ) \right|$ ，而假设空间复杂度分析所关注的是 $\begin{array} { r } { \operatorname* { s u p } _ { h \in \mathcal { H } } { \left| \widehat { E } ( h ) - E ( h ) \right| } ; } \end{array}$ 也就是说，稳定性分析不必考虑假设空间中所有可能的假设，只需根据算法自身的特性(稳定性)来讨论输出假设 $\mathfrak { L } _ { D }$ 的泛化误差界．那么，稳定性与可学习性之间有什么关系呢？

首先，必须假设 $\beta \sqrt { m }  0 ,$ 这样才能保证稳定的学习算法C具有一定的泛化能力，即经验损失收敛于泛化损失，否则可学习性无从谈起．为便于计算，我们假定 $\begin{array} { r } { \beta = \frac { 1 } { m } } \end{array}$ ，代入式(12.58)可得

$$
\ell ( \mathfrak { L } , \mathcal { D } ) \lesssim \widehat { \ell } ( \mathfrak { L } ,

58)可得

$$
\ell ( \mathfrak { L } , \mathcal { D } ) \lesssim \widehat { \ell } ( \mathfrak { L } , D ) + \frac { 2 } { m } + \big ( 4 + M \big ) \sqrt { \frac { \ln ( 1 / \delta ) } { 2 m } } \ .\tag{12.60}
$$

最小化经验误差和最小化经验损失有时并不相同，这是由于存在某些病态的损失函数l使得最小化经验损失并不是最小化经验误差．为简化讨论，本章假定最小化经验损失的同时会最小化经验误差.

对损失函数 $\ell ,$ 若学习算法£所输出的假设满足经验损失最小化，则称算法Σ 满足经验风险最小化(Empirical Risk Minimization) 原则，简称算法是 ERM的．关于学习算法的稳定性和可学习性，有如下定理：

定理 12.9 若学习算法 $\mathfrak { L }$ 是ERM 且稳定的，则假设空间可学习.

证明令 $g$ 表示中具有最小泛化损失的假设，即

---

## 第 303 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell ( g , \mathcal { D } ) = \operatorname* { m i n } _ { h \in \mathcal { H } } \ell ( h , \mathcal { D } ) .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant \widehat { \ell } ( \mathfrak { L } , D ) + \frac { \epsilon } { 2 }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\epsilon ^ { ' } = \frac { \epsilon } { 2 } ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \ell ( \mathfrak { L } , \mathcal { D } ) - \ell ( g , \mathcal { D } ) \leqslant \widehat { \ell } ( \mathfrak { L } , D ) + \displaystyle \frac { \epsilon } { 2 } - \left( \widehat { \ell } ( g , D ) - \frac { \epsilon } { 2 } \right) } & { } \\
 { \leqslant \widehat { \ell } ( \mathfrak { L } , D ) - \widehat { \ell } ( g , D ) + \epsilon } & { } \\
 { \leqslant \epsilon } & { } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left| \ell ( g , \mathcal { D } ) - \widehat { \ell } ( g , D ) \right| \leqslant \frac { \epsilon } { 2 }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { 2 } { m } + \left( 4 + M \right) \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } = \frac { \epsilon } { 2 } ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \delta } { 2 } = 2 \exp \left( - 2 m ( \epsilon ^ { ' } ) ^ { 2 } \right) ,
$$

$$
\ell ( g , \mathcal { D } ) = \operatorname* { m i n } _ { h \in \mathcal { H } } \ell ( h , \mathcal { D } ) .
$$

再令

$$
\epsilon ^ { ' } = \frac { \epsilon } { 2 } ~ ,
$$

$$
\frac { \delta } { 2 } = 2 \exp \left( - 2 m ( \epsilon ^ { ' } ) ^ { 2 } \right) ,
$$

由 Hoeffding 不等式(12.6)可知，当 $\begin{array} { r } { m \geqslant \frac { 2 } { \epsilon ^ { 2 } } \ln \frac { 4 } { \delta } } \end{array}$ 时，

$$
\left| \ell ( g , \mathcal { D } ) - \widehat { \ell } ( g , D ) \right| \leqslant \frac { \epsilon } { 2 }
$$

以至少 $1 - \delta / 2$ 的概率成立. 令式(12.60)中

$$
\frac { 2 } { m } + \left( 4 + M \right) \sqrt { \frac { \ln ( 2 / \delta ) } { 2 m } } = \frac { \epsilon } { 2 } ~ ,

$$

解得 $\begin{array} { r } { m = O \left( \frac { 1 } { \epsilon ^ { 2 } } \ln \frac { 1 } { \delta } \right) } \end{array}$ 使

$$
\ell ( \mathfrak { L } , \mathcal { D } ) \leqslant \widehat { \ell } ( \mathfrak { L } , D ) + \frac { \epsilon } { 2 }
$$

以至少 $1 - \delta / 2$ 的概率成立.从而可得

$$
\begin{array} { r l } { \ell ( \mathfrak { L } , \mathcal { D } ) - \ell ( g , \mathcal { D } ) \leqslant \widehat { \ell } ( \mathfrak { L } , D ) + \displaystyle \frac { \epsilon } { 2 } - \left( \widehat { \ell } ( g , D ) - \frac { \epsilon } { 2 } \right) } & { } \\
 { \leqslant \widehat { \ell } ( \mathfrak { L } , D ) - \widehat { \ell } ( g , D ) + \epsilon } & { } \\
 { \leqslant \epsilon } & { } \end{array}
$$

以至少1-δ的概率成立.定理12.9得证.

定理12.9得证.

对上面这个定理读者也许会纳闷，为什么学习算法的稳定性能导出假设空间的可学习性？学习算法和假设空间是两码事呀.事实上，要注意到稳定性与假设空间并非无关，由稳定性的定义可知两者通过损失函数l联系起来

12.7 阅读材料

[Valiant,1984]提出 PAC学习，由此产生了“计算学习理论”这个机器学习的分支领域. [Kearns and Vazirani, 1994] 是一本很好的入门教材. 该领域最重要的学术会议是国际计算学习理论会议(COLT).

---

## 第 304 页

VC 维由 [Vapnik and Chervonenkis, 1971] 提出，它的出现使研究无限假设空间的复杂度成为可能. Sauer 引理由于 [Sauer, 1972]而命名，但[Vapnikand Chervonenkis, 1971]和 [Shelah，1972] 也分别独立地推导出了该结果. 本章主要讨论了二分类问题，对多分类问题，可将 VC 维扩展为 Natarajan 维[Natarajan, 1989; Ben-David et al., 1995].

Rademacher 复杂度最早被 [Koltchinskii and Panchenko, 2000] 引入机器 学习，由 [Bartlett and Mendelson, 2003] 而受到重视. [Bartlett et al., 2002] 提 出了局部 Rademacher复杂度，对噪声数据可推导出更紧的泛化误差界.

[Bartlett et al., 2002] 提 出了局部 Rademacher复杂度，对噪声数据可推导出更紧的泛化误差界.

机器学习算法稳定性分析方面的研究始于 [Bousquet and Elisseeff, 2002]的工作，此后很多学者对稳定性与可学习性之间的关系进行了讨论，[Mukherjeeet al., 2006] 和 [Shalev-Shwartz et al., 2010] 证明了 ERM 稳定性与 ERM 可学习性之间的等价关系;但并非所有学习算法都是ERM的，因此 [Shalev-Shwartzet al., 2010] 进一步研究了 AERM (Asymptotical Empirical Risk Minimization)稳定性与可学习性之间的关系.

本章介绍的内容都是关于确定性(deterministic)学习问题，即对于每个示例x都有一个确定的标记y与之对应;大多数监督学习都属于确定性学习问题.但还有一种随机性(stochastic)学习问题，其中示例的标记可认为是属性的后验概率函数，而不再是简单确定地属于某一类.随机性学习问题的泛化误差界分析可参见 [Devroye et al., 1996].

VC 维的名字就来自两位作者的姓氏缩写.

---

## 第 305 页

习题

12.1 试证明 Jensen不等式(12.4).

12.2 试证明引理 12.1.

提示：令 $\delta = 2 e ^ { - 2 m \epsilon ^ { 2 } }$

12.3 试证明推论 12.1.

12.4试证明： $\mathbb { R } ^ { d }$ 空间中线性超平面构成的假设空间的 VC维是 d+1.

12.5试计算决策树桩假设空间的 VC 维.

12.6 试证明：决策树分类器的假设空间 VC维可以为无穷大.

12.7 试证明：最近邻分类器的假设空间 VC维为无穷大.

12.8 试证明常数函数 c 的 Rademacher 复杂度为 0.

12.8 试证明常数函数 c 的 Rademacher 复杂度为 0.

12.9 给定函数空间 $\mathcal { F } _ { 1 } , ~ \mathcal { F } _ { 2 } ,$ 试证明 Rademacher 复杂度 $R _ { m } ( \mathcal { F } _ { 1 } + \mathcal { F } _ { 2 } ) \leq$ $R _ { m } ( { \mathcal { F } } _ { 1 } ) + R _ { m } ( { \mathcal { F } } _ { 2 } )$

12.10\* 考虑定理12.8,试讨论通过交叉验证法来估计学习算法泛化能力的合理性.

---

## 第 306 页

参考文献

Bartlett, P. L., O. Bousquet, and S. Mendelson. (2002). "Localized Rademacher complexities." In Proceedings of the 15th Annual Conference on Learning Theory (COLT), 44–58, Sydney, Australia.
Bartlett, P. L. and S. Mendelson. (2003). "Rademacher and Gaussian complexities: Risk bounds and structural results." Journal of Machine Learning Research, 3:463–482.
Ben-David, S., N. Cesa-Bianchi, D. Haussler, and P. M. Long. (1995). "Characterizations of learnability for classes of $\{ 0 , \ldots , n \}$ -valued functions." Journal of Computer and System Sciences, 50(1):74–86.
Bousquet, O. and A. Elisseeff. (2002). "Stability and generalization." Journal of Machine Learning Research, 2:499–526.
Devroye, L., L. Gyorfi, and G. Lugosi, eds. (1996). A Probabilistic Theory of Pattern Recognition. Springer, New York, NY.
Hoeffding, W. (1963). "Probability inequalities for sums of bounded random variables." Journal of the American Statistical Association, 58(301):13–30.
Kearns, M. J. and U. V. Vazirani. (1994). An Introduction to Computational Learning Theory. MIT Press, Cambridge, MA.
Koltchinskii, V. and D. Panchenko. (2000). "Rademacher processes and bounding the risk of function learning."

An Introduction to Computational Learning Theory. MIT Press, Cambridge, MA.
Koltchinskii, V. and D. Panchenko. (2000). "Rademacher processes and bounding the risk of function learning." In High Dimensional Probability II (E. Giné, D. M. Mason, and J. A. Wellner, eds.), 443–457, Birkhäuser Boston, Cambridge, MA.
McDiarmid, C. (1989). "On the method of bounded differences." Surveys in Combinatorics, 141(1):148–188.
Mohri, M., A. Rostamizadeh, and A. Talwalkar, eds. (2012). Foundations of Machine Learning. MIT Press, Cambridge, MA.
Mukherjee, S., P. Niyogi, T. Poggio, and R. M. Rifkin. (2006). "Learning theory: Stability is sufficient for generalization and necessary and sufficient for consistency of empirical risk minimization." Advances in Computational Mathematics, 25(1-3):161–193.
Natarajan, B. K. (1989). “On learning sets and functions." Machine Learning, 4(1):67–97.

---

## 第 307 页

Sauer, N. (1972). "On the density of families of sets." Journal of Combinatorial Theory - Series A, 13(1):145–147.
Shalev-Shwartz, S., O. Shamir, N. Srebro, and K. Sridharan. (2010). "Learnability, stability and uniform convergence." Journal of Machine Learning Research, 11:2635–2670.
Shelah, S. (1972). “A combinatorial problem; stability and order for models and theories in infinitary languages." Pacific Journal of Mathematics, 41 (1):247–261.
Valiant, L. G. (1984). "A theory of the learnable." Communications of the ACM, 27(11):1134–1142.
Vapnik, V. N. and A. Chervonenkis. (1971). "On the uniform convergence of relative frequencies of events to their probabilities." Theory of Probability and Its Applications, 16(2):264–280.

---

## 第 308 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 计算机科学的绝大多数分支领域中都既有理论研究，也有应用研究，但当人们说到“理论计算机科学”时，通常是指一个特定的研究领域— TCS (Theoretical ComputerScience)，它可看作计算机科学与数学的交叉，该领域中最著名的问题是“P?=NP”.

[图像描述] part02_51f21f95ecd039b09374f8f3cfce315947bebc3706e541294d59b0d70b61c1dc.jpg

黑白男性半身肖像：人物戴眼镜、面带微笑，穿浅色衬衫并系深色领带，深色背景，头发较短，照片四周有细黑边框。

计算学习理论是机器学习的一个分支，它可认为是机器学习与理论计算机科学的交叉．提起计算学习理论，就必然要谈到英国计算机科学家莱斯利·维利昂特(Leslie G. Valiant， 1949): 维利昂特先后在剑桥大学国王学院、帝国理工学院学习，1974年在华威大学获计算机科学博士学位，此后曾在卡耐基梅隆大学、利兹大学和爱丁堡大学任教，1982年来到哈佛大学任计算机与应用数学讲席教授.

1984年他在《ACM通讯》发表了论文“A theory of thelearnable”.这篇论文首次提出了PAC学习，从而开创了计算学习理论的研究.2010年ACM授予维利昂特图灵奖，以表彰他对PAC学习理论的开创性贡献，以及他对枚举和计算代数复杂性等其他一些理论计算机科学问题的重要贡献.颁奖词特别指出，维利昂特在1984年发表的论文创立了计算

休息一会儿

小故事：计算学习理论之父莱斯利·维利昂特

计算机科学的绝大多数分支领域中都既有理论研究，也有应用研究，但当人们说到“理论计算机科学”时，通常是指一个特定的研究领域— TCS (Theoretical ComputerScience)，它可看作计算机科学与数学的交叉，该领域中最著名的问题是“P?=NP”.



计算学习理论是机器学习的一个分支，它可认为是机器学习与理论计算机科学的交叉．提起计算学习理论，就必然要谈到英国计算机科学家莱斯利·维利昂特(Leslie G. Valiant， 1949): 维利昂特先后在剑桥大学国王学院、帝国理工学院学习，1974年在华威大学获计算机科学博士学位，此后曾在卡耐基梅隆大学、利兹大学和爱丁堡大学任教，1982年来到哈佛大学任计算机与应用数学讲席教授.

1984年他在《ACM通讯》发表了论文“A theory of thelearnable”.这篇论文首次提出了PAC学习，从而开创了计算学习理论的研究.2010年ACM授予维利昂特图灵奖，以表彰他对PAC学习理论的开创性贡献，以及他对枚举和计算代数复杂性等其他一些理论计算机科学问题的重要贡献.颁奖词特别指出，维利昂特在1984年发表的论文创立了计算学习理论这个研究领域，使机器学习有了坚实的数学基础，扫清了学科发展的障碍．《ACM新闻》 则 以 “ACM Turing Award Goes to Innovator in Machine Learning" 为题对这位机器学习领域首位图灵奖得主的功绩大加褒扬.

---

## 第 309 页

第 13章 半监督学习

13.1 未标记样本

我们在丰收季节来到瓜田，满地都是西瓜，瓜农抱来三四个瓜说这都是好瓜，然后再指着地里的五六个瓜说这些还不好，还需再生长若干天.基于这些信息，我们能否构建一个模型，用于判别地里的哪些瓜是已该采摘的好瓜？显然可将瓜农告诉我们的好瓜、不好的瓜分别作为正例和反例来训练一个分类器.然而，只用这不到十个瓜做训练样本，有点太少了吧？能不能把地里的那些瓜也用上呢？

形式化地看，我们有训练样本集 ${ D _ { l } } = \left\{ { ( { \pmb x } _ { 1 } , y _ { 1 } ) , ( { \pmb x } _ { 2 } , y _ { 2 } ) , \dots , ( { \pmb x } _ { l } , y _ { l } ) } \right\}$ ，这l个样本的类别标记(即是否好瓜)已知，称为“有标记”(labeled)样本;

y _ { l } ) } \right\}$ ，这l个样本的类别标记(即是否好瓜)已知，称为“有标记”(labeled)样本;此外，还有 $D _ { u } = \{ \pmb { x } _ { l + 1 } , \pmb { x } _ { l + 2 } , . . . , \pmb { x } _ { l + u } \} , l \ll u ,$ 这u个样本的类别标记未知(即不知是否好瓜)，称为“未标记”(unlabeled)样本．若直接使用传统监督学习技术，则仅有 $D _ { l }$ 能用于构建模型， $D _ { u }$ 所包含的信息被浪费了；另一方面，若 $D _ { l }$ 较小，则由于训练样本不足，学得模型的泛化能力往往不佳.那么，能否在构建模型的过程中将 $D _ { u }$ 利用起来呢?

一个简单的做法，是将 $D _ { u }$ 中的示例全部标记后用于学习.这就相当于请瓜农把地里的瓜全都检查一遍，告诉我们哪些是好瓜，哪些不是好瓜，然后再用于模型训练．显然，这样做需耗费瓜农大量时间和精力.有没有“便宜”一点的办法呢?

例如基于 $D _ { l }$ 训练一个SVM，挑选距离分类超平面最近的未标记样本来进行查询.

例如基于 $D _ { l }$ 训练一个SVM，挑选距离分类超平面最近的未标记样本来进行查询.

我们可以用 $D _ { l }$ 先训练一个模型，拿这个模型去地里挑一个瓜，询问瓜农好不好，然后把这个新获得的有标记样本加入 $D _ { l }$ 中重新训练一个模型，再去挑瓜，……这样，若每次都挑出对改善模型性能帮助大的瓜，则只需询问瓜农比较少的瓜就能构建出比较强的模型，从而大幅降低标记成本．这样的学习方式称为“主动学习”(active learning)，其目标是使用尽量少的“查询”(query)来获得尽量好的性能

即尽量少向瓜农询问.

显然，主动学习引入了额外的专家知识，通过与外界的交互来将部分未标记样本转变为有标记样本．若不与专家交互，没有获得额外信息，还能利用未标记样本来提高泛化性能吗？

答案是 $^ { 6 6 } \mathrm { Y e s } !

^ { 5 }$ ，有点匪夷所思？

---

## 第 310 页

[Source visual] 机器学习 周志华.pdf: 图13.1 未标记样本效用的例示.右边的灰色点表示未标记样本
Context: 事实上，未标记样本虽未直接包含标记信息，但若它们与有标记样本是从同样的数据源独立同分布采样而来，则它们所包含的关于数据分布的信息对建立模型将大有裨益．图13.1给出了一个直观的例示.若仅基于图中的一个正例和一个反例，则由于待判别样本恰位于两者正中间，大体上只能随机猜测；若能观察到图中的未标记样本，则将很有把握地判别为正例. 让学习器不依赖外界交互、自动地利用未标记样本来提升学习性能，就是半监督学习(semi-supervised learning).

半监督学习的现实需求非常强烈，因为在现实应用中往往能容易地收集到大量未标记样本，而获取“标记”却需耗费人力、物力．例如，在进行计算机辅助医学影像分析时，可以从医院获得大量医学影像，但若希望医学专家把影像中的病灶全都标识出来则是不现实的.“有标记数据少，未标记数据多”这个现象在互联网应用中更明显，例如在进行网页推荐时需请用户标记出感兴趣的网页，但很少有用户愿花很多时间来提供标记，因此，有标记网页样本少，但互联网上存在无数网页可作为未标记样本来使用．半监督学习恰是提供了一条利用“廉价”的未标记样本的途径.

事实上，未标记样本虽未直接包含标记信息，但若它们与有标记样本是从同样的数据源独立同分布采样而来，则它们所包含的关于数据分布的信息对建立模型将大有裨益．图13.1给出了一个直观的例示.若仅基于图中的一个正例和一个反例，则由于待判别样本恰位于两者正中间，大体上只能随机猜测；若能观察到图中的未标记样本，则将很有把握地判别为正例.

图13.1 未标记样本效用的例示.右边的灰色点表示未标记样本

让学习器不依赖外界交互、自动地利用未标记样本来提升学习性能，就是半监督学习(semi-supervised learning).

半监督学习的现实需求非常强烈，因为在现实应用中往往能容易地收集到大量未标记样本，而获取“标记”却需耗费人力、物力．例如，在进行计算机辅助医学影像分析时，可以从医院获得大量医学影像，但若希望医学专家把影像中的病灶全都标识出来则是不现实的.“有标记数据少，未标记数据多”这个现象在互联网应用中更明显，例如在进行网页推荐时需请用户标记出感兴趣的网页，但很少有用户愿花很多时间来提供标记，因此，有标记网页样本少，但互联网上存在无数网页可作为未标记样本来使用．半监督学习恰是提供了一条利用“廉价”的未标记样本的途径.

要利用未标记样本，必然要做一些将未标记样本所揭示的数据分布信息与类别标记相联系的假设.最常见的是“聚类假设”(cluster assumption)，即假设数据存在簇结构，同一个簇的样本属于同一个类别.图13.1就是基于聚类假设来利用未标记样本，由于待预测样本与正例样本通过未标记样本的“撮合”聚在一起，与相对分离的反例样本相比，待判别样本更可能属于正类.半监督学习中另一种常见的假设是“流形假设”(manifold assumption)，即假设数据分布在一个流形结构上,邻近的样本拥有相似的输出值.“邻近”程度常用“相似”程度来刻画，因此，流形假设可看作聚类假设的推广，但流形假设对输出值没有限制，因此比聚类假设的适用范围更广，可用于更多类型的学习任务.事实上，无论聚类假设还是流形假设，其本质都是“相似的样本拥有相似的输出”这个基本假设.

“流形”概念是流形学 习的基础，参见10.5节.

聚类假设考虑的是类别标记，通常用于分类任务.

---

## 第 311 页

[Source visual] 机器学习 周志华.pdf: 图13.2 主动学习、(纯)半监督学习、直推学习
Context: 半监督学习可进一步划分为纯(pure)半监督学习和直推学习(transductivelearning)，前者假定训练数据中的未标记样本并非待预测的数据，而后者则假定学习过程中所考虑的未标记样本恰是待预测数据，学习的目的就是在这些未标记样本上获得最优泛化性能.换言之，纯半监督学习是基于“开放世界”假设，希望学得模型能适用于训练过程中未观察到的数据；而直推学习是基于“封闭世界”假设，仅试图对学习过程中观察到的未标记数据进行预测图13.

2直观地显示出主动学习、纯半监督学习、直推学习的区别.需注意的是，纯半监督学习和直推学习常合称为半监督学习，本书也采取这一态度，在需专门区分时会特别说明. 13.2 生成式方法

半监督学习可进一步划分为纯(pure)半监督学习和直推学习(transductivelearning)，前者假定训练数据中的未标记样本并非待预测的数据，而后者则假定学习过程中所考虑的未标记样本恰是待预测数据，学习的目的就是在这些未标记样本上获得最优泛化性能.换言之，纯半监督学习是基于“开放世界”假设，希望学得模型能适用于训练过程中未观察到的数据；而直推学习是基于“封闭世界”假设，仅试图对学习过程中观察到的未标记数据进行预测图13.2直观地显示出主动学习、纯半监督学习、直推学习的区别.需注意的是，纯半监督学习和直推学习常合称为半监督学习，本书也采取这一态度，在需专门区分时会特别说明.

图13.2 主动学习、(纯)半监督学习、直推学习

13.2 生成式方法

EM 算法参见 7.6 节.

生成式方法(generative methods)是直接基于生成式模型的方法. 此类方法假设所有数据(无论是否有标记)都是由同一个潜在的模型“生成”的．这个假设使得我们能通过潜在模型的参数将未标记数据与学习目标联系起来，而未标记数据的标记则可看作模型的缺失参数，通常可基于EM算法进行极大似然估计求解．此类方法的区别主要在于生成式模型的假设，不同的模型假设将产生不同的方法.

---

## 第 312 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \boldsymbol { \Theta } = i \mid \boldsymbol { x } ) = \frac { \alpha _ { i } \cdot p ( \boldsymbol { x } \mid \mu _ { i } , \boldsymbol { \Sigma } _ { i } ) } { \displaystyle \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \boldsymbol { x } \mid \mu _ { i } , \boldsymbol { \Sigma } _ { i } ) }\tag{13.3}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { f ( \pmb { x } ) = \underset { j \in \mathscr { y } } { \arg \operatorname* { m a x } } p ( y = j \mid \pmb { x } ) } \\ & { \quad \quad = \underset { j \in \mathscr { y } } { \arg \operatorname* { m a x } } \ \underset { i = 1 } { \overset { N } { \sum } } p ( y = j , \Theta = i \mid \pmb { x } ) } \\ & { \quad \quad = \underset { j \in \mathscr { Y } } { \arg \operatorname* { m a x } } \ \underset { i = 1 } { \overset { N } { \sum } } p ( y = j \mid \Theta = i , \p

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \pmb { x } ) = \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \pmb { x } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) \ ,\tag{13.1}
$$

这个假设意味着混合成分与类别之间一一对应.

给定样本 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { { x } } } } ,$ 其真实类别标记为 $y \in \mathcal { V }$ 其中 $\mathcal { Y } = \{ 1 , 2 , \dots , N \}$ 为所有可能的类别.假设样本由高斯混合模型生成，且每个类别对应一个高斯混合成分．换言之，数据样本是基于如下概率密度生成：

$$
p ( \pmb { x } ) = \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \pmb { x } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) \ ,\tag{13.1}
$$

其中，混合系数 $\begin{array} { r } { \alpha _ { i } \geqslant 0 , \sum _ { i = 1 } ^ { N } \alpha _ { i } = 1 ; p ( { \pmb x } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) } \end{array}$ 是样本 x属于第i个高斯混合成分的概率； $\pmb { \mu _ { i } }$ 和 $\Sigma _ { i }$ 为该高斯混合成分的参数.

高斯混合模型参见 9.4节.

高斯混合模型参见 9.4节.

令 $\pmb { f } ( \pmb { x } ) \in \mathcal { y }$ 表示模型 $f$ 对 x的预测标记， $\Theta \in \{ 1 , 2 , \ldots , N \}$ 表示样本x隶属的高斯混合成分．由最大化后验概率可知

$$
\begin{array} { r l } & { f ( \pmb { x } ) = \underset { j \in \mathscr { y } } { \arg \operatorname* { m a x } } p ( y = j \mid \pmb { x } ) } \\
 & { \quad \quad = \underset { j \in \mathscr { y } } { \arg \operatorname* { m a x } } \ \underset { i = 1 } { \overset { N } { \sum } } p ( y = j , \Theta = i \mid \pmb { x } ) } \\
 & { \quad \quad = \underset { j \in \mathscr { Y } } { \arg \operatorname* { m a x } } \ \underset { i = 1 } { \overset { N } { \sum } } p ( y = j \mid \Theta = i , \pmb { x } ) \cdot p ( \Theta = i \mid \pmb { x } ) \ , } \end{array}\tag{13.

\pmb { x } ) \cdot p ( \Theta = i \mid \pmb { x } ) \ , } \end{array}\tag{13.2}
$$

其中

$$
p ( \boldsymbol { \Theta } = i \mid \boldsymbol { x } ) = \frac { \alpha _ { i } \cdot p ( \boldsymbol { x } \mid \mu _ { i } , \boldsymbol { \Sigma } _ { i } ) } { \displaystyle \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \boldsymbol { x } \mid \mu _ { i } , \boldsymbol { \Sigma } _ { i } ) }\tag{13.3}
$$

为样本x由第i个高斯混合成分生成的后验概率 $p ( y = j \mid \Theta = i , \pmb { x } )$ 为x由第i个高斯混合成分生成且其类别为 $j$ 的概率.由于假设每个类别对应一个高斯混合成分，因此 $p ( y = j \mid \Theta = i , \pmb { x } )$ 仅与样本 x所属的高斯混合成分有关，可用 $p ( y = j \mid \Theta = i )$ 代替.

不失一般性，假定第 $_ { i }$ 个类别对应于第i个高斯混合成分，即 $p ( y = j ~ \vert ~ \Theta = i ) = 1$ 当且仅当 $i = j ,$ 否则 $p ( y = j \mid \Theta = i ) = 0$

不难发现，式(13.2)中估计 $p ( y = j \mid \Theta = i , \pmb { x } )$ 需知道样本的标记，因此仅能使用有标记数据；而 $p ( \Theta = i \mid \pmb { x } )$ 不涉及样本标记，因此有标记和未标记数据均可利用，通过引入大量的未标记数据，对这一项的估计可望由于数据量的增长而更为准确，于是式(13.2)整体的估计可能会更准确.由此可清楚地看出未标记数据何以能辅助提高分类模型的性能.

给定有标记样本集 $D _ { l } = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { l } , y _ { l } ) \}$ 和未标记样本集

---

## 第 313 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \mu _ { i } = \displaystyle \frac { 1 } { \sum _ { x _ { j } \in D _ { w } } \gamma _ { \beta } + l _ { i } } \left( \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { j i x } { x _ { j } } + \displaystyle \sum _ { ( x _ { j } , y ) \in D _ { l } \setminus \cup J _ { \beta } = i } x _ { j } \right) \ , } \\ { \displaystyle \sum _ { i = \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { \beta } + l _ { i } } \left( \displaystyle \sum _ { x _ { j } \in D

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\gamma _ { j i } = \frac { \alpha _ { i } \cdot p ( \pmb { x } _ { j } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) } { \displaystyle \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \pmb { x } _ { j } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) } ~ ;\tag{13.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l r } {  { L L ( D _ { l } \cup D _ { u } ) = \sum _ { ( \pm _ { j } , y _ { j } ) \in D _ { l } } \ln ( \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( x _ { j } \mid \mu _ { i } , \Sigma _ { i } ) \cdot p ( y _ { j } \mid \Theta = i , x _ { j } ) ) } } \\
 & { } & { \qquad + \displaystyle \sum _ { x _ { j } \in D _ { u } } \ln ( \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( x _ { j } \mid \mu _ { i } , \Sigma _ { i } ) ) ~ . } \end{array}\tag{3.4}
$$

半监督学习中通常假设未标记样本数远大于有标记样本数，虽然此假设实际并非必须.

$D _ { u } = \{ \pmb { x } _ { l + 1 } , \pmb { x } _ { l + 2 } , \dots , \pmb { x } _ { l + u } \} , l \ll u , l + u = m$ .假设所有样本独立同分布，且都是由同一个高斯混合模型生成的.用极大似然法来估计高斯混合模型的参数$\{ ( \alpha _ { i } , \pmb { \mu _ { i } } , \pmb { \Sigma _ { i } } ) \ | \ 1 \leqslant i \leqslant N \} , D _ { l } \cup D _ { u }$ 的对数似然是

$$
\begin{array} { r l r } {  { L L ( D _ { l } \cup D _ { u } ) = \sum _ { ( \pm _ { j } , y _ { j } ) \in D _ { l } } \ln ( \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( x _ { j } \mid \mu _ { i } , \Sigma _ { i } ) \cdot p ( y _ { j } \mid \Theta = i ,

\Sigma _ { i } ) \cdot p ( y _ { j } \mid \Theta = i , x _ { j } ) ) } } \\
 & { } & { \qquad + \displaystyle \sum _ { x _ { j } \in D _ { u } } \ln ( \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( x _ { j } \mid \mu _ { i } , \Sigma _ { i } ) ) ~ . } \end{array}\tag{3.4}
$$

高斯混合模型聚类的EM 算法参见 9.4 节.

式(13.4)由两项组成：基于有标记数据 $D _ { l }$ 的有监督项和基于未标记数据 $D _ { u }$ 的无监督项.显然，高斯混合模型参数估计可用EM算法求解，迭代更新式如下：

● E步：根据当前模型参数计算未标记样本 $\mathbf { \Delta } _ { \pmb { x } _ { j } }$ 属于各高斯混合成分的概率

可通过有标记数据对模型参数进行初始化.

$$
\gamma _ { j i } = \frac { \alpha _ { i } \cdot p ( \pmb { x } _ { j } \mid \pmb { \mu } _ { i } ,

$$
\gamma _ { j i } = \frac { \alpha _ { i } \cdot p ( \pmb { x } _ { j } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) } { \displaystyle \sum _ { i = 1 } ^ { N } \alpha _ { i } \cdot p ( \pmb { x } _ { j } \mid \pmb { \mu } _ { i } , \pmb { \Sigma } _ { i } ) } ~ ;\tag{13.5}
$$

● M步：基于 $\gamma _ { j i }$ 更新模型参数，其中 $l _ { i }$ 表示第i类的有标记样本数目

$$
\begin{array} { l } { \mu _ { i } = \displaystyle \frac { 1 } { \sum _ { x _ { j } \in D _ { w } } \gamma _ { \beta } + l _ { i } } \left( \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { j i x } { x _ { j } } + \displaystyle \sum _ { ( x _ { j } , y ) \in D _ { l } \setminus \cup J _ { \beta } = i } x _ { j } \right) \ ,

y ) \in D _ { l } \setminus \cup J _ { \beta } = i } x _ { j } \right) \ , } \\
 { \displaystyle \sum _ { i = \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { \beta } + l _ { i } } \left( \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { j i } ( x _ { j } - \mu _ { i } ) ( x _ { j } - \mu _ { i } ) ^ { \mathrm { T } } \right. } \\
 { \displaystyle \left. + \displaystyle \sum _ { ( x _ { j } , y ) \in D _ { l } \setminus \cup J _ { \beta } = i } ( x _ { j } - \mu _ { i } ) ( x _ { j } - \mu _ { i } ) ^ { \mathrm { T } } \right) } \\
 { \displaystyle a _ { i } = \displaystyle \frac { 1 } { m } \left( \displaystyle \sum _ { x _ { j } \in D _ { w } } \gamma _ { \beta } a _ { i } + l _ { i } \right) \ . } \end{array}\tag{13.6}
$$

(13.7)

(13.8)

以上过程不断迭代直至收敛，即可获得模型参数.然后由式(13.3)和(13.2)就能对样本进行分类.

将上述过程中的高斯混合模型换成混合专家模型 [Miller and Uyar,1997]、朴素贝叶斯模型[Nigam et al., 2000]等即可推导出其他的生成式半监督学习方法.此类方法简单，易于实现，在有标记数据极少的情形下往往比其他方法性能更好．然而，此类方法有一个关键：模型假设必须准确，即假设的生成式模型必须与真实数据分布吻合；否则利用未标记数据反倒会降低泛化性能[Cozman and Cohen, 2002]. 遗憾的是，在现实任务中往往很难事先做出准确的模型假设，除非拥有充分可靠的领域知识

---

## 第 314 页

[Source visual] 机器学习 周志华.pdf: 图13.3 半监督支持向量机与低密度分隔（“+”“”分别表示有标记的正、反例，灰色点表示未标记样本)
Context: 半监督支持向量机 (Semi-Supervised Support Vector Machine，简称S3VM)是支持向量机在半监督学习上的推广．在不考虑未标记样本时，支持向量机试图找到最大间隔划分超平面，而在考虑未标记样本后，S3VM试图找到能将两类有标记样本分开，且穿过数据低密度区域的划分超平面，如图 13.3所示，这里的基本假设是“低密度分隔”(low-density separation)，显然，这是聚类假设在考虑了线性超平面划分后的推广.

半监督支持向量机中最著名的是 TSVM (Transductive Support VectorMachine) [Joachims，1999]. 与标准 SVM一样，TSVM 也是针对二分类问题的学习方法. TSVM试图考虑对未标记样本进行各种可能的标记指派(labelassignment)，即尝试将每个未标记样本分别作为正例或反例，然后在所有这些结果中，寻求一个在所有样本(包括有标记样本和进行了标记指派的未标记样本)上间隔最大化的划分超平面.一旦划分超平面得以确定，未标记样本的最终标记指派就是其预测结果.

13.3 半监督SVM

半监督支持向量机 (Semi-Supervised Support Vector Machine，简称S3VM)是支持向量机在半监督学习上的推广．在不考虑未标记样本时，支持向量机试图找到最大间隔划分超平面，而在考虑未标记样本后，S3VM试图找到能将两类有标记样本分开，且穿过数据低密度区域的划分超平面，如图 13.3所示，这里的基本假设是“低密度分隔”(low-density separation)，显然，这是聚类假设在考虑了线性超平面划分后的推广.

图13.3 半监督支持向量机与低密度分隔（“+”“”分别表示有标记的正、反例，灰色点表示未标记样本)

半监督支持向量机中最著名的是 TSVM (Transductive Support VectorMachine) [Joachims，1999]. 与标准 SVM一样，TSVM 也是针对二分类问题的学习方法.

与标准 SVM一样，TSVM 也是针对二分类问题的学习方法. TSVM试图考虑对未标记样本进行各种可能的标记指派(labelassignment)，即尝试将每个未标记样本分别作为正例或反例，然后在所有这些结果中，寻求一个在所有样本(包括有标记样本和进行了标记指派的未标记样本)上间隔最大化的划分超平面.一旦划分超平面得以确定，未标记样本的最终标记指派就是其预测结果.

SVM 参见第 6章.

---

## 第 315 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \underset { w , b , \hat { y } , \xi } { \operatorname* { m i n } } ~ \frac { 1 } { 2 } \| w \| _ { 2 } ^ { 2 } + C _ { l } \displaystyle \sum _ { i = 1 } ^ { l } \xi _ { i } + C _ { u } \displaystyle \sum _ { i = l + 1 } ^ { m } \xi _ { i } } \\ { \mathrm { s . t . } ~ y _ { i } ( w ^ { \mathrm { T } } x _ { i } + b ) \geqslant 1 - \xi _ { i } , ~ i = 1 , 2 , \ldots , l , } \\ { \displaystyle \hat { y } _ { i } ( w ^ { \mathrm { T } } x _ { i } + b ) \geqs

形式化地说，给定 $D _ { l } = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , . . .

. . , ( \pmb { x } _ { l } , y _ { l } ) \}$ 和 $D _ { u } = \{ \pmb { x } _ { l + 1 }$ $\pmb { x } _ { l + 2 } , \dotsc , \pmb { x } _ { l + u } \}$ ，其中 $y _ { i } \in \{ - 1 , + 1 \} , l \ll u , l + u = m$ TSVM的学习目标是为 $D _ { u }$ 中的样本给出预测标记 $\pmb { \hat { y } } = ( \hat { y } _ { l + 1 } , \hat { y } _ { l + 2 } , \dots , \hat { y } _ { l + u } ) , \hat { y } _ { i } \in \{ - 1 , + 1 \}$ ，使得

$$
\begin{array} { l } { \displaystyle \underset { w , b , \hat { y } , \xi } { \operatorname* { m i n } } ~ \frac { 1 } { 2 } \| w \| _ { 2 } ^ { 2 } + C _ { l } \displaystyle \sum _ { i = 1 } ^ { l } \xi _ { i } + C _ { u } \displaystyle \sum _ { i = l + 1 } ^ { m } \xi _ { i } } \\
 { \mathrm { s . t . }

t . } ~ y _ { i } ( w ^ { \mathrm { T } } x _ { i } + b ) \geqslant 1 - \xi _ { i } , ~ i = 1 , 2 , \ldots , l , } \\
 { \displaystyle \hat { y } _ { i } ( w ^ { \mathrm { T } } x _ { i } + b ) \geqslant 1 - \xi _ { i } , ~ i = l + 1 , l + 2 , \ldots , m , } \\
 { ~ \xi _ { i } \geqslant 0 , ~ i = 1 , 2 , \ldots , m , } \end{array}\tag{13.9}
$$

其中， $( { \pmb w } , b )$ 确定了一个划分超平面; $\pmb { \xi }$ 为松弛向量， $\xi _ { i } ( i = 1 , 2 , \dots , l )$ 对应于有标记样本， $\xi _ { i } ( i = l + 1 , l + 2 , \ldots , m )$ 对应于未标记样本; $C _ { l }$ 与 $C _ { u }$ 是由用户指定的用于平衡模型复杂度、有标记样本与未标记样本重要程度的折中参数.

显然，尝试未标记样本的各种标记指派是一个穷举过程，仅当未标记样本很少时才有可能直接求解．在一般情形下，必须考虑更高效的优化策略

TSVM采用局部搜索来迭代地寻找式(13.9)的近似解．具体来说，它先利用有标记样本学得一个 SVM，即忽略式(13.9)中关于 $D _ { u }$ 与 $\hat { \pmb y }$ 的项及约束.

然后，利用这个 SVM 对未标记数据进行标记指派(label assignment)，即将 SVM预测的结果作为“伪标记”(pseudo-label)赋予未标记样本.此时 $\hat { \pmb y }$ 成为已知，将其代入式(13.9)即得到一个标准SVM问题，于是可求解出新的划分超平面和松弛向量；注意到此时未标记样本的伪标记很可能不准确，因此 $C _ { u }$ 要设置为比$C _ { l }$ 小的值，使有标记样本所起作用更大.接下来，TSVM找出两个标记指派为异类且很可能发生错误的未标记样本，交换它们的标记，再重新基于式(13.9)求解出更新后的划分超平面和松弛向量，然后再找出两个标记指派为异类且很可能发生错误的未标记样本，……标记指派调整完成后，逐渐增大 $C _ { u }$ 以提高未标记样本对优化目标的影响，进行下一轮标记指派调整，直至 $C _ { u } = C _ { l }$ 为止.

此时求解得到的SVM不仅给未标记样本提供了标记，还能对训练过程中未见的示例进行预测. TSVM的算法描述如图13.4所示.

类别不平衡问题及式(13.10)的缘由见3.6节.

在对未标记样本进行标记指派及调整的过程中，有可能出现类别不平衡问题，即某类的样本远多于另一类，这将对SVM的训练造成困扰.为了减轻类别不平衡性所造成的不利影响，可对图13.4的算法稍加改进：将优化目标中的 $C _ { u }$ 项拆分为 $C _ { u } ^ { + }$ 与 $C _ { u } ^ { - }$ 两项，分别对应基于伪标记而当作正、反例使用的未标记样本，并在初始化时令

---

## 第 316 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C _ { u } ^ { + } = { \frac { u _ { - } } { u _ { + } } } C _ { u } ^ { - } \ ,\tag{13.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { y } _ { j }
$$

$$
\hat { y } _ { j }
$$



$$
C _ { u } ^ { + } = { \frac { u _ { - } } { u _ { + } } } C _ { u } ^ { - } \ ,\tag{13.10}
$$

其中 $u _ { + }$ 与 $u _ { - }$ 为基于伪标记而当作正、反例使用的未标记样本数.

在图13.4算法的第6-10行中，若存在一对未标记样本 $\pmb { x } _ { i }$ 与xi，其标记 ${ \pmb x } _ { j } ,$ 指派 $\hat { y } _ { i }$ 与 $\hat { y } _ { j }$ 不同，且对应的松弛变量满足 $\xi _ { i } + \xi _ { j } > 2 ,$ 则意味着 $\hat { y } _ { i }$ 与 $\hat { y } _ { j }$ 很可能是错误的，需对二者进行交换后重新求解式(13.9)，这样每轮迭代后均可使式(13.9)的目标函数值下降.

显然，搜寻标记指派可能出错的每一对未标记样本进行调整，是一个涉及巨大计算开销的大规模优化问题.因此，半监督SVM研究的一个重点是如何设计出高效的优化求解策略，由此发展出很多方法，如基于图核(graphkernel)函数梯度下降的 LDS [Chapelle and Zien, 2005]、基于标记均值估计的meanS3VM [Li et al., 2009] 等.

13.4 图半监督学习

给定一个数据集，我们可将其映射为一个图，数据集中每个样本对应于图中一个结点，若两个样本之间的相似度很高(或相关性很强)，则对应的结点之间存在一条边，边的“强度”(strength)正比于样本之间的相似度(或相关性).

我们可将有标记样本所对应的结点想象为染过色，而未标记样本所对应的结点尚未染色.于是，半监督学习就对应于“颜色”在图上扩散或传播的过程．由于一个图对应了一个矩阵，这就使得我们能基于矩阵运算来进行半监督学习算法的推导与分析.

收敛性证明参阅[Joachims, 1999].

---

## 第 317 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle E ( f ) = \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( { \bf W } ) _ { i j } \left( f ( { \bf x } _ { i } ) - f ( { \bf x } _ { j } ) \right) ^ { 2 } } \ ~ } \\ { { \displaystyle ~ = \frac { 1 } { 2 } ~ \left( \sum _ { i = 1 } ^ { m } d _ { i } f ^ { 2 } ( { \bf x } _ { i } ) + \sum _ { j = 1 } ^ { m } d _ { j } f ^ { 2 } ( { \bf x } _ { j } ) - 2 \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( { \bf W } ) _ { i j } f ( { \bf

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \mathbf { W } ) _ { i j } = \left\{ \begin{array} { l l } { \exp \left( \frac { - \| \mathbf { x } _ { i } - \mathbf { x } _ { j } \| _ { 2 } ^ { 2 } } { 2 \sigma ^ { 2 } } \right) , } & { \mathrm { ~ i f ~ } i \neq j ~ ; } \\
 { 0 ~ , } & { \mathrm { ~ o t h e r w i s e ~ , } } \end{array} \right.\tag{13.11}
$$

给定 $D _ { l } = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { l } , y _ { l } ) \}$ 和 $D _ { u } = \{ \pmb { x } _ { l + 1 } , \pmb { x } _ { l + 2 } , \ldots , \pmb { x } _ { l + u } \}$ $l \ll u , l + u = m$ .我们先基于 $D _ { l } \cup D _ { u }$ 构建一个图 $G = ( V , E )$ ，其中结点集 $V = \left\{ \pmb { x } _ { 1 } , \ldots , \pmb { x } _ { l } , \pmb { x } _ { l + 1 } , \ldots , \pmb { x } _ { l + u } \right\}$ ，边集 E 可表示为一个亲和矩阵(affinitymatrix),常基于高斯函数定义为

$$
( \mathbf { W } ) _ { i j } = \left\{ \begin{array} { l l } { \exp \left( \frac { - \| \mathbf { x } _ { i } - \mathbf { x } _ { j } \| _ { 2 } ^ { 2 } } { 2 \sigma ^ { 2 } } \right) ,

} & { \mathrm { ~ i f ~ } i \neq j ~ ; } \\
 { 0 ~ , } & { \mathrm { ~ o t h e r w i s e ~ , } } \end{array} \right.\tag{13.11}
$$

其中 $i , j \in \{ 1 , 2 , \dots , m \} , \sigma > 0$ 是用户指定的高斯函数带宽参数

假定从图 $G = ( V , E )$ 将学得一个实值函数 $f : V \to \mathbb { R } .$ ，其对应的分类规则为： $y _ { i } = \operatorname { s i g n } ( f ( \pmb { x } _ { i } ) ) , y _ { i } \in \{ - 1 , + 1 \}$ ．直观上看，相似的样本应具有相似的标记，于是可定义关于 f 的“能量函数”(energy function) [Zhu et al., 2003]:

能量函数最小化时即得到最优结果.

$$
\begin{array} { l } { { \displaystyle E ( f ) = \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( { \bf W } ) _ { i j } \left( f ( { \bf x } _ { i } ) - f ( { \bf x } _ { j } ) \right) ^ { 2 } } \ ~ } \\
 { { \displaystyle ~ = \frac {

f ( { \bf x } _ { i } ) - f ( { \bf x } _ { j } ) \right) ^ { 2 } } \ ~ } \\
 { { \displaystyle ~ = \frac { 1 } { 2 } ~ \left( \sum _ { i = 1 } ^ { m } d _ { i } f ^ { 2 } ( { \bf x } _ { i } ) + \sum _ { j = 1 } ^ { m } d _ { j } f ^ { 2 } ( { \bf x } _ { j } ) - 2 \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( { \bf W } ) _ { i j } f ( { \bf x } _ { i } ) f ( { \bf x } _ { j } ) \right) } } \\
 { { \displaystyle ~ = \sum _ { i = 1 } ^ { m } d _ { i } f ^ { 2 } ( { \bf x } _ { i } ) - \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( { \bf W } ) _ { i j } f ( { \bf x } _ { i } ) f ( { \bf x } _ { j } ) } } \\
 { { \displaystyle ~ = f ^ { \mathrm { T } } ( { \bf D } - { \bf W } ) f ~ } , ~ } \ { \mathrm { ( 1 : ) } }  \end{array}\tag{.

= f ^ { \mathrm { T } } ( { \bf D } - { \bf W } ) f ~ } , ~ } \ { \mathrm { ( 1 : ) } }  \end{array}\tag{.12}
$$

其中 $\textbf { \textit { f } } = \ ( f _ { l } ^ { \mathrm { T } } \ f _ { u } ^ { \mathrm { T } } ) ^ { \mathrm { T } } , \quad f _ { l } \ = \ \big ( f ( x _ { 1 } ) ; f ( x _ { 2 } ) ; \ldots ; f ( x _ { l } ) \big ) , \ f _ { u } \ = \ \big ( f ( x _ { l + 1 } ) ; f ( x _ { 2 } ) \big ) .$ $f ( \pmb { x } _ { l + 2 } ) ; \ldots ; f ( \pmb { x } _ { l + u } ) )$ 分别为函数f在有标记样本与未标记样本上的预测结果$\mathbf { D } = \mathrm { d i a g } ( d _ { 1 } , d _ { 2 } , \dots ,

d _ { 2 } , \dots , d _ { l + u } )$ 是一个对角矩阵，其对角元素 $\begin{array} { r } { d _ { i } = \sum _ { j = 1 } ^ { l + u } ( \mathbf { W } ) _ { i j } } \end{array}$ 为矩阵W的第i行元素之和

W为对称矩阵，因此 $d _ { i }$ 亦为 W 第 i列元素之和.

具有最小能量的函数f在有标记样本上满足 $f ( \pmb { x } _ { i } ) = y _ { i } ( i = 1 , 2 , . . . , l )$ 在未标记样本上满足 $\begin{array} { r } { \Delta f = 0 , } \end{array}$ 其中 $\Delta = \mathbf { D } - \mathbf { W }$ 为拉普拉斯矩阵(Laplacianmatrix).

以第l行与第l列为界，采用分块矩阵表示方式: $\mathbf { W } = \left[ \begin{array} { l l } { \mathbf { W } _ { l l } } & { \mathbf { W } _ { l u } } \\
 { \mathbf { W } _ { u l } } & { \mathbf { W } _ { u u } } \end{array} \right]$ $\mathbf { D } = \left[ \begin{array} { c c } { \mathbf { D } _ { l l } } & { \mathbf { 0 } _ { l u } } \\
 { \mathbf { 0 } _ { u l } } & { \mathbf { D } _ { u u } } \end{array} \right]$ ，则式(13.12)可重写为

---

## 第 318 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { { \mathbf { \it f } } _ { u } = ( { \mathbf { D } } _ { u u } ( { \mathbf { I } } - { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u u } ) ) ^ { - 1 } { \mathbf { W } } _ { u l } { \mathbf { \mathit { f } } } _ { l } } \\ & { \quad = ( { \mathbf { I } } - { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u u } ) ^ { - 1 } { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u l } { \mathbf { \mathit { f } } } _ { l } } \\ & { \quad = ( {

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { P } = \mathbf { D } ^ { - 1 } \mathbf { W } = [ \mathbf { D } _ { l l } ^ { - 1 } \quad \mathbf { 0 } _ { l u } ] [ \mathbf { W } _ { l l } \quad \mathbf { W } _ { l u } ] } \\ & { \quad \quad \quad } \\ & { \quad \quad = [ \mathbf { D } _ { l l } ^ { - 1 } \mathbf { W } _ { l l } \quad \mathbf { D } _ { l l } ^ { - 1 } \mathbf { W } _ { l u } ] } \\ & { \quad \quad \quad \quad \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u l } \quad \mathbf { D } _

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pmb { f } _ { u } = ( \mathbf { D } _ { u u } - \mathbf { W } _ { u u } ) ^ { - 1 } \mathbf { W } _ { u l } \pmb { f } _ { l } \ .\tag{13.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array}{c} \begin{array} { r l } & { E ( f ) = ( f _ { l } ^ { \mathrm { T } } f _ { u } ^ { \mathrm { T } } ) \left( \left[ \begin{array} { l l } { \mathbf { D } _ { l l } } & { \mathbf { 0 } _ { l u } } \\
 { \mathbf { 0 } _ { u l } } & { \mathbf { D } _ { u u } } \end{array} \right] - \left[ \mathbf { W } _ { l l }  \right\right)} & { \mathbf { W } _ { l u } } \\ { \mathbf { W } _ { u l } } & { \mathbf { W } _ { u u } } \end{array}]  \Bigg [ f _ { u } \Bigg ]  \\ & { \quad \quad = f _

$$
\begin{array}{c} \begin{array} { r l } & { E ( f ) = ( f _ { l } ^ { \mathrm { T } } f _ { u } ^ { \mathrm { T } } ) \left( \left[ \begin{array} { l l } { \mathbf { D } _ { l l } } & { \mathbf { 0 } _ { l u } } \\
 { \mathbf { 0 } _ { u l } } & { \mathbf { D } _ { u u } } \end{array} \right] - \left[ \mathbf { W } _ { l l }  \right\right)} & { \mathbf { W } _ { l u } } \\ { \mathbf { W } _ { u l } } & { \mathbf { W } _ { u u } } \end{array}]  \Bigg [ f _ { u } \Bigg ]  \\ & { \quad \quad = f _ { l } ^ { \mathrm { T } } ( \mathbf { D } _ { l l } - \mathbf { W } _ { u l } ) f _ { l } - 2 f _ { u } ^ { \mathrm { T } } \mathbf { W } _ { u l } f _ { l } + f _ { u } ^ { \mathrm { T } } ( \mathbf { D } _ { u u } - \mathbf { W } _ { u u } ) f _ { u } \ . }

\end{array}\tag{13.13}
$$

(13.14)

由 $\begin{array} { r } { \frac { \partial E ( f ) } { \partial f _ { u } } = \mathbf { 0 } } \end{array}$ 可得

$$
\pmb { f } _ { u } = ( \mathbf { D } _ { u u } - \mathbf { W } _ { u u } ) ^ { - 1 } \mathbf { W } _ { u l } \pmb { f } _ { l } \ .\tag{13.15}
$$

$$
\begin{array} { r l } & { \mathbf { P } = \mathbf { D } ^ { - 1 } \mathbf { W } = [ \mathbf { D } _ { l l } ^ { - 1 } \quad \mathbf { 0 } _ { l u } ] [ \mathbf { W } _ { l l } \quad \mathbf { W } _ { l u } ] } \\
 & { \quad \quad \quad } \\
 & { \quad \quad = [ \mathbf { D } _ { l l } ^ { - 1 } \mathbf { W } _ { l l } \quad \mathbf { D } _ { l l } ^ { - 1 } \mathbf { W } _ { l u } ] } \\
 & { \quad \quad \quad \quad \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u l } \quad \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u u } ] \ , } \end{array}\tag{13.16}
$$

即 $\mathbf { P } _ { u u } = \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u u } , \mathbf { P } _ { u l } = \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u l }$ ，则式(13.

\mathbf { P } _ { u l } = \mathbf { D } _ { u u } ^ { - 1 } \mathbf { W } _ { u l }$ ，则式(13.15)可重写为

$$
\begin{array} { r l } & { { \mathbf { \it f } } _ { u } = ( { \mathbf { D } } _ { u u } ( { \mathbf { I } } - { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u u } ) ) ^ { - 1 } { \mathbf { W } } _ { u l } { \mathbf { \mathit { f } } } _ { l } } \\
 & { \quad = ( { \mathbf { I } } - { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u u } ) ^ { - 1 } { \mathbf { D } } _ { u u } ^ { - 1 } { \mathbf { W } } _ { u l } { \mathbf { \mathit { f } } } _ { l } } \\
 & { \quad = ( { \mathbf { I } } - { \mathbf { P } } _ { u u } ) ^ { - 1 } { \mathbf { P } } _ { u l } \dot { \mathbf { f } } _ { l } ~ . }

} \end{array}\tag{13.17}
$$

于是，将 $D _ { l }$ 上的标记信息作为 ${ \pmb f } _ { l } = ( y _ { 1 } ; y _ { 2 } ; . . . ; y _ { l } )$ 代入式(13.17)，即可利用求得的 $f _ { u }$ 对未标记样本进行预测.

上面描述的是一个针对二分类问题的标记传播(label propagation)方法，下面来看一个适用于多分类问题的标记传播方法 [Zhou et al., 2004].

假定 $y _ { i } \in \mathcal { D } ,$ 仍基于 $D _ { l } \cup D _ { u }$ 构建一个图 $G ~ = ~ ( V , E )$ ，其中结点集 $V ~ = ~ \{ \pmb { x } _ { 1 } , \ldots , \pmb { x } _ { l } , \ldots , \pmb { x } _ { l + u } \}$ ，边集E所对应的W仍使用式(13.11)，对角矩阵 $\mathbf { D } = \mathrm { d i a g } ( d _ { 1 } , d _ { 2 } , \dots ,

11)，对角矩阵 $\mathbf { D } = \mathrm { d i a g } ( d _ { 1 } , d _ { 2 } , \dots , d _ { l + u } )$ 的对角元素 $\begin{array} { r } { d _ { i } = \sum _ { j = 1 } ^ { l + u } ( \mathbf { W } ) _ { i j } } \end{array}$ .定义一个 $( l + u ) \times | \mathcal { V } |$ 的非负标记矩阵 $\mathbf { F } = ( \mathbf { F } _ { 1 } ^ { \mathrm { T } } , \mathbf { F } _ { 2 } ^ { \mathrm { T } } , \ldots , \mathbf { F } _ { l + u } ^ { \mathrm { T } } ) ^ { \mathrm { T } }$ ，其第i行元素$\mathbf { F } _ { i } = ( ( \mathbf { F } ) _ { i 1 } , ( \mathbf { F } ) _ { i 2 } , \ldots ,

( \mathbf { F } ) _ { i 2 } , \ldots , ( \mathbf { F } ) _ { i | \mathcal { V } | } )$ 为示例 $\mathbf { \Delta } _ { \mathbf { \mathcal { X } } _ { i } }$ 的标记向量，相应的分类规则为：$y _ { i } = \arg \operatorname* { m a x } _ { 1 \leqslant j \leqslant | \mathcal { Y } | } ( \mathbf { F } ) _ { i j }$

对 $i = 1 , 2 , \ldots , m , j = 1 , 2 , \ldots , | \mathcal { V } |$ ，将F初始化为

---

## 第 319 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { F } ^ { * } = \operatorname* { l i m } _ { t \to \infty } \mathbf { F } ( t ) = ( 1 - \alpha ) ( \mathbf { I } - \alpha \mathbf { S } ) ^ { - 1 } \mathbf { Y } ,\tag{13.20}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { F } ( 0 ) = ( \mathbf { Y } ) _ { i j } = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { i f ~ } ( 1 \leqslant i \leqslant l ) \land ( y _ { i } = j ) ; } \\
 { 0 , } & { \mathrm { o t h e r w i s e . } } \end{array} \right.\tag{13.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\cdot \operatorname* { m i n } _ { \mathbf { F } } \frac { 1 } { 2 } \left( \sum _ { i , j = 1 } ^ { l + u } ( \mathbf { W } ) _ { i j } \left\| \frac { 1 } { \sqrt { d _ { i } } } \mathbf { F } _ { i } - \frac { 1 } { \sqrt { d _ { j } } } \mathbf { F } _ { j } \right\| ^ { 2 } \right) + \mu \sum _ { i = 1 } ^ { l } \| \mathbf { F } _ { i } - \mathbf { Y } _ { i } \| ^ { 2 } ,\tag{13.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { F } ( t + 1 ) = \alpha \mathbf { S } \mathbf { F } ( t ) + ( 1 - \alpha ) \mathbf { Y } , ^ { \cdot }\tag{13.19}
$$

$$
\mathbf { F } ( 0 ) = ( \mathbf { Y } ) _ { i j } = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { i f ~ } ( 1 \leqslant i \leqslant l ) \land ( y _ { i } = j ) ; } \\
 { 0 , } & { \mathrm { o t h e r w i s e . } } \end{array} \right.\tag{13.18}
$$

显然，Y的前l行就是l个有标记样本的标记向量.

基于W构造一个标记传播矩阵 $\textbf { S } = \textbf { D } ^ { - \frac { 1 } { 2 } } \mathbf { W } \mathbf { D } ^ { - \frac { 1 } { 2 } }$ ，其中 $\begin{array} { r l } { \mathbf { D } ^ { - { \frac { 1 } { 2 } } } } & { { } = } \end{array}$ $\begin{array} { r } { \mathrm { d i a g } \left( \frac { 1 } { \sqrt { d _ { 1 } } } , \frac { 1 } { \sqrt { d _ { 2 } } } , . . .

. . , \frac { 1 } { \sqrt { d _ { l + u } } } \right) } \end{array}$ ，于是有迭代计算式

$$
\mathbf { F } ( t + 1 ) = \alpha \mathbf { S } \mathbf { F } ( t ) + ( 1 - \alpha ) \mathbf { Y } , ^ { \cdot }\tag{13.19}
$$

其中 $\alpha \in ( 0 , 1 )$ 为用户指定的参数，用于对标记传播项 SF(t) 与初始化项Y的重要性进行折中. 基于式(13.19)迭代至收敛可得

$$
\mathbf { F } ^ { * } = \operatorname* { l i m } _ { t \to \infty } \mathbf { F } ( t ) = ( 1 - \alpha ) ( \mathbf { I } - \alpha \mathbf { S } ) ^ { - 1 } \mathbf { Y } ,\tag{13.20}
$$

由 $\mathbf { F } ^ { \ast }$ 可获得 $D _ { u }$ 中样本的标记 $( \hat { y } _ { l + 1 } , \hat { y } _ { l + 2 } , \dots , \hat { y } _ { l + u } )$ . 算法描述如图13.5所示.

算法描述如图13.5所示.



事实上，图 13.5 的算法对应于正则化框架 [Zhou et al., 2004]

$$
\cdot \operatorname* { m i n } _ { \mathbf { F } } \frac { 1 } { 2 } \left( \sum _ { i , j = 1 } ^ { l + u } ( \mathbf { W } ) _ { i j } \left\| \frac { 1 } { \sqrt { d _ { i } } } \mathbf { F } _ { i } - \frac { 1 } { \sqrt { d _ { j } } } \mathbf { F } _ { j } \right\| ^ { 2 } \right) + \mu \sum _ { i = 1 } ^ { l } \| \mathbf { F } _ { i } - \mathbf { Y } _ { i } \| ^ { 2 } ,\tag{13.21}
$$

---

## 第 320 页

其中 $\mu > 0$ 为正则化参数.当 $\textstyle \mu = { \frac { 1 - \alpha } { \alpha } }$ 时，式(13.21)的最优解恰为图13.5算法的迭代收敛解 $\mathbf { F } ^ { * }$ •

式(13.21)右边第二项是迫使学得结果在有标记样本上的预测与真实标记尽可能相同，而第一项则迫使相近样本具有相似的标记，显然，它与式(13.12)都是基于半监督学习的基本假设，不同的是式(13.21)考虑离散的类别标记，而式(13.12)则是考虑输出连续值.

图半监督学习方法在概念上相当清晰，且易于通过对所涉矩阵运算的分析来探索算法性质．但此类算法的缺陷也相当明显．首先是在存储开销上，若样本数为 $O ( m )$ ，则算法中所涉及的矩阵规模为 $O ( m ^ { 2 } )$ ，这使得此类算法很难直接处理大规模数据；另一方面，由于构图过程仅能考虑训练样本集，难以判知新样本在图中的位置，因此，在接收到新样本时，或是将其加入原数据集对图进行重构并重新进行标记传播，或是需引入额外的预测机制，例如将 $D _ { l }$ 和经标记传播后得到标记的 $D _ { u }$ 合并作为训练集，另外训练一个学习器例如支持向量机来对新样本进行预测.

13.5 基于分歧的方法

与生成式方法、半监督SVM、图半监督学习等基于单学习器利用未标记数据不同，基于分歧的方法(disagreement-based methods)使用多学习器，而学习器之间的“分歧”(disagreement)对未标记数据的利用至关重要.

“协同训练”(co-training) [Blum and Mitchell, 1998] 是此类方法的重要代表，它最初是针对“多视图”(multi-view)数据设计的，因此也被看作“多视图学习”(multi-view learning)的代表.在介绍协同训练之前，我们先看看什么是多视图数据.

在不少现实应用中，一个数据对象往往同时拥有多个“属性集”(attributeset)，每个属性集就构成了一个“视图”(view).

在不少现实应用中，一个数据对象往往同时拥有多个“属性集”(attributeset)，每个属性集就构成了一个“视图”(view). 例如对一部电影来说，它拥有多个属性集：图像画面信息所对应的属性集、声音信息所对应的属性集、字幕信息所对应的属性集、甚至网上的宣传讨论所对应的属性集等．每个属性集都可看作一个视图．为简化讨论，暂且仅考虑图像画面属性集所构成的视图和声音属性集所构成的视图.于是，一个电影片段可表示为样本 $( \langle x ^ { 1 } , x ^ { 2 } \rangle , y )$ ，其中$\mathbf { \Delta } _ { \mathbf { \mathcal { X } } } \varepsilon ^ { i }$ 是样本在视图i中的示例，即基于该视图属性描述而得的属性向量，不妨假定 $\scriptstyle { \pmb x } ^ { 1 }$ 为图像视图中的属性向量， $\scriptstyle { \pmb x } ^ { 2 }$ 为声音视图中的属性向量；y是标记，假定是电影的类型，例如“动作片”、“爱情片”等.

$( \langle x ^ { 1 } , x ^ { 2 } \rangle , y )$ 这样的数据就是多视图数据.

disagreement 亦称 diversity.

---

## 第 321 页

假设不同视图具有“相容性”(compatibility)，即其所包含的关于输出空间γ的信息是一致的：令 $\mathcal { V } ^ { 1 }$ 表示从图像画面信息判别的标记空间， $\mathcal { V } ^ { 2 }$ 表示从声音信息判别的标记空间，则有 $\mathcal { V } = \mathcal { V } ^ { 1 } = \mathcal { V } ^ { 2 }$ ，例如两者都是{爱情片，动作片}，而不能是 $\mathcal { V } ^ { 1 } =$ {爱情片，动作片}而 $\mathcal { V } ^ { 2 } =$ {文艺片，惊悚片}.

在此假设下，显式地考虑多视图有很多好处.仍以电影为例，某个片段上有两人对视，仅凭图像画面信息难以分辨其类型，但此时若从声音信息听到“我爱你”，则可判断出该片段很可能属于“爱情片”；另一方面，若仅凭图像画面信息认为“可能是动作片”，仅凭声音信息也认为“可能是动作片”，则当两者一起考虑时就有很大的把握判别为“动作片”．显然，在“相容性”基础上，不同视图信息的“互补性”会给学习器的构建带来很多便利.

协同训练正是很好地利用了多视图的“相容互补性”．假设数据拥有两个充分(sufficient)且条件独立视图，“充分”是指每个视图都包含足以产生最优学习器的信息，“条件独立”则是指在给定类别标记条件下两个视图独立.在此情形下，可用一个简单的办法来利用未标记数据：首先在每个视图上基于有标记样本分别训练出一个分类器，然后让每个分类器分别去挑选自己“最有把握的”未标记样本赋予伪标记，并将伪标记样本提供给另一个分类器作为新增的有标记样本用于训练更新……这个“互相学习、共同进步”的过程不断迭代进行，直到两个分类器都不再发生变化，或达到预先设定的迭代轮数为止.算法描述如图13.6所示. 若在每轮学习中都考察分类器在所有未标记样本上的分类置信度，会有很大的计算开销，因此在算法中使用了未标记样本缓冲池[Blum and Mitchell, 1998].

分类置信度的估计则因基学习算法 £而异， 例如若使用朴素贝叶斯分类器，则可将后验概率转化为分类置信度;若使用支持向量机，则可将间隔大小转化为分类置信度.

协同训练过程虽简单，但令人惊讶的是，理论证明显示出，若两个视图充分且条件独立，则可利用未标记样本通过协同训练将弱分类器的泛化性能提升到任意高[Blum and Mitchell, 1998]. 不过，视图的条件独立性在现实任务中通常很难满足，因此性能提升幅度不会那么大，但研究表明，即便在更弱的条件下，协同训练仍可有效地提升弱分类器的性能[周志华，2013].

协同训练算法本身是为多视图数据而设计的，但此后出现了一些能在单视图数据上使用的变体算法，它们或是使用不同的学习算法 [Goldman and Zhou,2000]，或使用不同的数据采样 [Zhou and Li, 2005b]，甚至使用不同的参数设置[Zhou and Li, 2005a]来产生不同的学习器，也能有效地利用未标记数据来提升性能.后续理论研究发现，此类算法事实上无需数据拥有多视图，仅需弱学习器之间具有显著的分歧(或差异)，即可通过相互提供伪标记样本的方式来提升泛化性能[周志华，2013]；不同视图、不同算法、不同数据采样、不同参数设置等，都仅是产生差异的渠道，而非必备条件.

弱分类器参见第8章.

例如电影画面与声音显然不会是条件独立的.

单视图数据即仅有一个属性集合的常见数据.

---

## 第 322 页

基于分歧的方法只需采用合适的基学习器，就能较少受到模型假设、损失函数非凸性和数据规模问题的影响，学习方法简单有效、理论基础相对坚实、适用范围较为广泛.为了使用此类方法，需能生成具有显著分歧、性能尚可的多个学习器，但当有标记样本很少，尤其是数据不具有多视图时，要做到这一点并不容易，需有巧妙的设计.

因此，该类方法被称为“基于分歧的方法”.

---

## 第 323 页

13.6 半监督聚类

聚类是一种典型的无监督学习任务，然而在现实聚类任务中我们往往能获得一些额外的监督信息，于是可通过半监督聚类(semi-supervised clustering)来利用监督信息以获得更好的聚类效果.

聚类任务中获得的监督信息大致有两种类型.第一种类型是“必连”(must-link)与“勿连”(cannot-link)约束，前者是指样本必属于同一个簇，后者是指样本必不属于同一个簇;第二种类型的监督信息则是少量的有标记样本.

约束 k 均值 (Constrained k-means) 算法 [Wagstaff et al., 2001] 是利用第一类监督信息的代表.给定样本集 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \ldots , \pmb { x } _ { m } \}$ 以及“必连”关系



参见10.6节.

初始化 k 个空簇.

更新均值向量.

---

## 第 324 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \mathcal { M } = \{ ( { \pmb x } _ { 4 } , { \pmb x } _ { 2 5 } ) , ( { \pmb x } _ { 2 5 } , { \pmb x } _ { 4 } ) , ( { \pmb x } _ { 1 2 } , { \pmb x } _ { 2 0 } ) , ( { \pmb x } _ { 2 0 } , { \pmb x } _ { 1 2 } ) , ( { \pmb x } _ { 1 4 } , { \pmb x } _ { 1 7 } ) , ( { \pmb x } _ { 1 7 } , { \pmb x } _ { 1 4 } ) \} , } \\ { \mathcal { C } = \{ ( { \pmb x } _ { 2 } , { \pmb x } _ { 2 1 } ) , ( { \pmb x } _ { 2 1 } , { \pmb x } _ { 2 } ) , ( { \pmb x } _ { 1 3 } , { \pmb x

[Source visual] 机器学习 周志华.pdf: (c) 第 3 轮迭代后
Context: 均值算法在不同迭代轮数后的聚类结果.经5轮迭代后均值向量不再发生变化(与第4轮迭代相同)，于是得到最终聚类结果 (a) 第 1 轮迭代后 (c) 第 3 轮迭代后 (b) 第 2 轮迭代后 (d) 第 4 轮迭代后 图 13.8 西瓜数据集 4.0 上约束 k 均值算法(k = 3) 在各轮迭代后的结果. 样本点与均值向量分别用 $" \bullet \bullet \bullet$ 与“+”表示，必连约束和勿连约束分别用实线段与虚线段表

[Source visual] 机器学习 周志华.pdf: Source figure
Context: } $$ 设聚类簇数 $k = 3 .$ 随机选取样木 $x _ { 6 } , x _ { 1 2 } , x _ { 2 7 }$ 作为初始均值向量，图13.8显示出约束k均值算法在不同迭代轮数后的聚类结果.经5轮迭代后均值向量不再发生变化(与第4轮迭代相同)，于是得到最终聚类结果 (a) 第 1 轮迭代后 (c) 第 3 轮迭代后 (b) 第 2 轮迭代后 (d) 第 4 轮迭代后 图 13.8 西瓜数据集 4.0 上约束 k 均

[Source visual] 机器学习 周志华.pdf: (a) 第 1 轮迭代后
Context: 设聚类簇数 $k = 3 .$ 随机选取样木 $x _ { 6 } , x _ { 1 2 } , x _ { 2 7 }$ 作为初始均值向量，图13.8显示出约束k均值算法在不同迭代轮数后的聚类结果.经5轮迭代后均值向量不再发生变化(与第4轮迭代相同)，于是得到最终聚类结果

[Source visual] 机器学习 周志华.pdf: (b) 第 2 轮迭代后 (d) 第 4 轮迭代后 图 13.8 西瓜数据集 4.0 上约束 k 均值算法(k = 3) 在各轮迭代后的结果. 样本点与均值向量分别用 $" \bullet \bullet \bullet$ 与“+”表示，必连约束和勿连约束分别用实线段与虚线段表示，红色虚线显示出簇划分.
Context: 308

[图像描述] part02_99e875175aeaec885a686efb3255ba0a00356a46c42fa85bde66b41f5c332482.jpg

二维散点图：横轴标注「密度」，刻度约 0.1 至 0.9；纵轴标注「含糖率」，刻度约 0.1 至 0.8。图中散布若干黑色实心点，叠加多个红色折线多边形区域，并有一个红色加号标记，用于表示不同区域对样本点的覆盖。

k 均值算法见 9.4.1 节.

集合M和“勿连”关系集合 ${ \mathcal { C } } , \left( { \pmb { x } } _ { i } , { \pmb { x } } _ { j } \right) \in { \mathcal { M } }$ 表示 $\scriptstyle { \mathbf { { \vec { x } } } } _ { i }$ 与 $\mathbf { \boldsymbol { x } } _ { j }$ 必属于同簇，$( { \pmb x } _ { i } , { \pmb x } _ { j } ) \in \mathcal { C }$ 表示 $\mathbf { \delta } _ { \mathbf { \mathcal { X } } _ { i } }$ 与 $\mathbf { \boldsymbol { x } } _ { j }$ 必不属于同簇．该算法是k均值算法的扩展，它在聚类过程中要确保M与C中的约束得以满足，否则将返回错误提示，算法如图13.7所示.

见 p.202 表 9.1.

以西瓜数据集4.0为例，令样本 $\pmb { x } _ { 4 }$ 与 $x _ { 2 5 } , x _ { 1 2 }$ 与 $x _ { 2 0 } ,

x _ { 1 2 }$ 与 $x _ { 2 0 } , x _ { 1 4 }$ 与 $\mathbf { { x } } _ { 1 7 }$ 之间存在必连约束， $\mathbf { x } _ { 2 }$ 与 $x _ { 2 1 } , \pmb { x } _ { 1 3 }$ 与 ${ \pmb x } _ { 2 3 } , { \pmb x } _ { 1 9 }$ 与 $\mathbf { x } _ { 2 3 }$ 之间存在勿连约束，即

$$
\begin{array} { r } { \mathcal { M } = \{ ( { \pmb x } _ { 4 } , { \pmb x } _ { 2 5 } ) , ( { \pmb x } _ { 2 5 } , { \pmb x } _ { 4 } ) , ( { \pmb x } _ { 1 2 } , { \pmb x } _ { 2 0 } ) , ( { \pmb x } _ { 2 0 } , { \pmb x } _ { 1 2 } ) , ( { \pmb x } _ { 1 4 } , { \pmb x } _ { 1 7 } ) , ( { \pmb x } _ { 1 7 } , { \pmb x } _ { 1 4 } ) \} , } \\
 { \mathcal { C } = \{ ( { \pmb x } _ { 2 } ,

{ \pmb x } _ { 1 4 } ) \} , } \\
 { \mathcal { C } = \{ ( { \pmb x } _ { 2 } , { \pmb x } _ { 2 1 } ) , ( { \pmb x } _ { 2 1 } , { \pmb x } _ { 2 } ) , ( { \pmb x } _ { 1 3 } , { \pmb x } _ { 2 3 } ) , ( { \pmb x } _ { 2 3 } , { \pmb x } _ { 1 3 } ) , ( { \pmb x } _ { 1 9 } , { \pmb x } _ { 2 3 } ) , ( { \pmb x } _ { 2 3 } , { \pmb x } _ { 1 9 } ) \} . } \end{array}
$$

设聚类簇数 $k = 3 .$ 随机选取样木 $x _ { 6 } , x _ { 1 2 } , x _ { 2 7 }$ 作为初始均值向量，图13.8显示出约束k均值算法在不同迭代轮数后的聚类结果.经5轮迭代后均值向量不再发生变化(与第4轮迭代相同)，于是得到最终聚类结果

---

## 第 325 页

此处样本标记指簇标记(cluster label)，不是类别标记 (class label).

第二种监督信息是少量有标记样本. 给定样本集 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } \}$ 假定少量的有标记样本为 $\begin{array} { r } { S = \bigcup _ { j = 1 } ^ { k } S _ { j } \subset D , } \end{array}$ 其中 $S _ { j } \neq \emptyset$ 为隶属于第j个聚类簇的样本．这样的监督信息利用起来很容易：直接将它们作为“种子”，用它们初始化k均值算法的k个聚类中心，并且在聚类簇迭代更新过程中不改变种子样本的簇隶属关系. 这样就得到了约束种子 k 均值(Constrained Seedk-means) 算法 [Basu et al., 2002], 其算法描述如图 13.9 所示.

---

## 第 326 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
S _ { 1 } = \{ { \bf x } _ { 4 } , { \bf x } _ { 2 5 } \} , ~ S _ { 2 } = \{ { \bf x } _ { 1 2 } , { \bf x } _ { 2 0 } \} , ~ S _ { 3 } = \{ { \bf x } _ { 1 4 } , { \bf x } _ { 1 7 } \} .
$$

[Source visual] 机器学习 周志华.pdf: (d) 第 4 轮迭代后 图 13.10 西瓜数据集 4.0 上约束种子 k 均值算法(k = 3) 在各轮迭代后的结果. 样本点与均值向量分别用 ${ } ^ { 6 6 } \bullet ^ { 9 9 }$ 与“+”表示，种子样本点为红色，红色虚线显示出簇划分.
Context: 310

[Source visual] 机器学习 周志华.pdf: (c) 第 3 轮迭代后
Context: 7 } , x _ { 2 1 } \} . } \end{array} $$ (a) 第 1 轮迭代后 (b) 第 2 轮迭代后 (c) 第 3 轮迭代后 (d) 第 4 轮迭代后 图 13.10 西瓜数据集 4.0 上约束种子 k 均值算法(k = 3) 在各轮迭代后的结果. 样本点与均值向量分别用 ${ } ^ { 6 6 } \bullet ^ { 9 9 }$ 与“+”表示，种子样本点为红色，红色虚线显示出簇划分. 许多集成

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { C _ { 1 } = \{ x _ { 1 } , x _ { 2 } , x _ { 4 } , x _ { 2 2 } , x _ { 2 3 } , x _ { 2 4 } , x _ { 2 5 } , x _ { 2 6 } , x _ { 2 7 } , x _ { 2 8 } , x _ { 2 9 } , x _ { 3 0 } \} ; } \\ & { C _ { 2 } = \{ x _ { 6 } , x _ { 7 } , x _ { 8 } , x _ { 1 0 } , x _ { 1 1 } , x _ { 1 2 } , x _ { 1 5 } , x _ { 1 8 } , x _ { 1 9 } , x _ { 2 0 } \} ; } \\ & { C _ { 3 } = \{ x _ { 3 } , x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } , x _ { 1 6 } , x _ { 1 7 } ,

[Source visual] 机器学习 周志华.pdf: (b) 第 2 轮迭代后
Context: & { C _ { 3 } = \{ x _ { 3 } , x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } , x _ { 1 6 } , x _ { 1 7 } , x _ { 2 1 } \} . } \end{array} $$ (a) 第 1 轮迭代后 (b) 第 2 轮迭代后 (c) 第 3 轮迭代后 (d) 第 4 轮迭代后 图 13.10 西瓜数据集 4.0 上约束种子

[Source visual] 机器学习 周志华.pdf: (a) 第 1 轮迭代后
Context: $$
\begin{array} { r l } & { C _ { 1 } = \{ x _ { 1 } , x _ { 2 } , x _ { 4 } , x _ { 2 2 } , x _ { 2 3 } , x _ { 2 4 } , x _ { 2 5 } , x _ { 2 6 } , x _ { 2 7 } , x _ { 2 8 } , x _ { 2 9 } , x _ { 3 0 } \} ; } \\ & { C _ { 2 } = \{ x _ { 6 } , x _ { 7 } , x _ { 8 } , x _ { 1 0 } , x _ { 1 1 } , x _ { 1 2 } , x _ { 1 5 } , x _ { 1 8 } , x _ { 1 9 } , x _ { 2 0 } \} ; } \\ & { C _ { 3 } = \{ x _ { 3 } , x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } ,

x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } , x _ { 1 6 } , x _ { 1 7 } , x _ { 2 1 } \}

x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } , x _ { 1 6 } , x _ { 1 7 } , x _ { 2 1 } \}

仍以西瓜数据集4.0为例，假定作为种子的有标记样本为

$$
S _ { 1 } = \{ { \bf x } _ { 4 } , { \bf x } _ { 2 5 } \} , ~ S _ { 2 } = \{ { \bf x } _ { 1 2 } , { \bf x } _ { 2 0 } \} , ~ S _ { 3 } = \{ { \bf x } _ { 1 4 } , { \bf x } _ { 1 7 } \} .
$$

以这三组种子样本的平均向量作为初始均值向量，图13.10显示出约束种子k均值算法在不同迭代轮数后的聚类结果.经4轮迭代后均值向量不再发生变化(与第3轮迭代相同)，于是得到最终聚类结果

$$
\begin{array} { r l } & { C _ { 1 } = \{ x _ { 1 } , x _ { 2 } , x _ { 4 } , x _ { 2 2 } , x _ { 2 3 } , x _ { 2 4 } , x _ { 2 5 } , x _ { 2 6 } , x _ { 2 7 } , x _ { 2 8 } , x _ { 2 9 } , x _ { 3 0 } \} ;

x _ { 2 6 } , x _ { 2 7 } , x _ { 2 8 } , x _ { 2 9 } , x _ { 3 0 } \} ; } \\
 & { C _ { 2 } = \{ x _ { 6 } , x _ { 7 } , x _ { 8 } , x _ { 1 0 } , x _ { 1 1 } , x _ { 1 2 } , x _ { 1 5 } , x _ { 1 8 } , x _ { 1 9 } , x _ { 2 0 } \} ; } \\
 & { C _ { 3 } = \{ x _ { 3 } , x _ { 5 } , x _ { 9 } , x _ { 1 3 } , x _ { 1 4 } , x _ { 1 6 } , x _ { 1 7 } , x _ { 2 1 } \} . } \end{array}
$$

---

## 第 327 页

许多集成学习研究者认为：只要能使用多个学习器即可将弱学习器性能提升到极高，无须使用未标记样本：许多半监督学习研究者认为：只要能使用未标记样本即可将弱学习器性能提升到极高，无须使用多学习器.但这两种看法都有其局限.

13.7 阅读材料

半监督学习的研究一般认为始于 [Shahshahani and Landgrebe, 1994]，该领域在二十世纪末、二十一世纪初随着现实应用中利用未标记数据的巨大需求涌现而蓬勃发展.国际机器学习大会(ICML)从2008年开始评选“十年最佳论文”，在短短6年中，半监督学习四大范型(paradigm)中基于分歧的方法、半监督 SVM、图半监督学习的代表性工作先后于 2008 年 [Blum and Mitchell,1998]、2009 年 [Joachims, 1999]、2013 年 [Zhu et al., 2003] 获奖.

生成式半监督学习方法出现最早[Shahshahani and Landgrebe, 1994]. 由于需有充分可靠的领域知识才能确保模型假设不至于太坏，因此该范型后来主要是在具体的应用领域加以研究.

半监督SVM的目标函数非凸，有不少工作致力于减轻非凸性造成的不利影响，例如使用连续统(continuation)方法，从优化一个简单的凸目标函数开始，逐步变形为非凸的 S3VM 目标函数 [Chapelle et al., 2006a]; 使用确定性退火(deterministic annealing)过程，将非凸问题转化为一系列凸优化问题，然后由易到难地顺序求解 [Sindhwani et al., 2006];利用 CCCP 方法优化非凸函数[Collobert et al., 2006] 等.

最早的图半监督学习方法 [Blum and Chawla, 2001] 直接基于聚类假设，将学习目标看作找出图的最小割(mincut).

对此类方法来说，图的质量极为重要，13.4节的高斯距离图以及k近邻图、∈近邻图都较为常用，此外已有一些关于构图的研究 [Wang and Zhang, 2006; Jebara et al., 2009], 基于图核(graphkernel)的方法也与此有密切联系 [Chapelle et al., 2003].

基于分歧的方法起源于协同训练，最初设计是仅选取一个学习器用于预测[Blum and Mitchell, 1998]. 三体训练(tri-training)使用三个学习器，通过“少数服从多数”来产生伪标记样本，并将学习器进行集成 [Zhou and Li, 2005b].后续研究进一步显示出将学习器集成起来更有助于性能提升，并出现了使用更多学习器的方法．更为重要的是，这将集成学习与半监督学习这两个长期独立发展的领域联系起来[Zhou,2009]. 此外，这些方法能容易地用于多视图数据，并可自然地与主动学习进行结合[周志华，2013].

此外，这些方法能容易地用于多视图数据，并可自然地与主动学习进行结合[周志华，2013].

[Belkin et al., 2006]在半监督学习中提出了流形正则化(manifold regular-ization)框架，直接基于局部光滑性假设对定义在有标记样本上的损失函数进行正则化，使学得的预测函数具有局部光滑性.

半监督学习在利用未标记样本后并非必然提升泛化性能，在有些情形下甚至会导致性能下降．对生成式方法，其成因被认为是模型假设不准确[Cozmanand Cohen, 2002]，因此需依赖充分可靠的领域知识来设计模型. 对半监督SVM，其成因被认为是训练数据中存在多个“低密度划分”，而学习算法有可能做出不利的选择; S4VM [Li and Zhou, 2015] 通过优化最坏情形性能来综合利用多个低密度划分，提升了此类技术的安全性.更一般的“安全”(safe)半监督学习仍是一个未决问题.

k近邻图和 ∈近邻图参见10.5.1 节.

---

## 第 328 页

本章主要介绍了半监督分类和聚类，但半监督学习已普遍用于各类机器学习任务，例如在半监督回归 [Zhou and Li, 2005a]、降维 [Zhang et al., 2007] 等方面都有相关研究. 更多关于半监督学习的内容可参见 [Chapelle et al., 2006b;Zhu, 2006]， [Zhou and Li, 2010; 周志华， 2013] 专门介绍了基于分歧的方法.[Settles, 2009]是一个关于主动学习的介绍.

这里的“安全”是指利用未标记样本后，能确保泛化性能至少不差于仅利用有标记样本.

---

## 第 329 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \pmb { x } \mid \pmb { \theta } ) = \sum _ { i = 1 } ^ { k } \alpha _ { i } \cdot p ( \pmb { x } \mid \pmb { \theta } _ { i } ) \ ,\tag{13.22}
$$

习题

13.1 试推导出式(13.5)\~(13.8).

13.2试基于朴素贝叶斯模型推导出生成式半监督学习算法.

13.3假设数据由混合专家(mixture of experts)模型生成，即数据是基于 k个成分混合而得的概率密度生成:

$$
p ( \pmb { x } \mid \pmb { \theta } ) = \sum _ { i = 1 } ^ { k } \alpha _ { i } \cdot p ( \pmb { x } \mid \pmb { \theta } _ { i } ) \ ,\tag{13.22}
$$

其中 $\pmb { \theta } = \{ \pmb { \theta } _ { 1 } , \pmb { \theta } _ { 2 } , \ldots , \pmb { \theta } _ { k } \}$ 是模型参数， $p ( \pmb { x } \mid \pmb { \theta } _ { i } )$ 是第i个混合成分的概率密度，混合系数 $\begin{array} { r } { \alpha _ { i } \geqslant 0 , \sum _ { i = 1 } ^ { k } \alpha _ { i } = 1 } \end{array}$ .假设每个混合成分对应一个类别，但每个类别可包含多个混合成分．试推导相应的生成式半监督学习算法.

从网上下载或自己编程实现TSVM算法，选择两个UCI数据集，将其中30%的样例用作测试样本，10%的样例用作有标记样本，60%的样例用作无标记样本，分别训练出利用无标记样本的TSVM以及仅利用有标记样本的 SVM，并比较其性能.

13.5 对未标记样本进行标记指派与调整的过程中有可能出现类别不平衡问题，试给出考虑该问题后的改进TSVM算法.

13.6\* TSVM对未标记样本进行标记指派与调整的过程涉及很大的计算开销，试设计一个高效的改进算法.

13.7\* 试设计一个能对新样本进行分类的图半监督学习方法.

13.8 自训练(self-training)是一种比较原始的半监督学习方法:它先在有标记样本上学习，然后用学得分类器对未标记样本进行判别以获得其伪标记，再在有标记与伪标记样本的合集上重新训练，如此反复.试析该方法有何缺陷.

13.9\* 给定一个数据集，假设其属性集包含两个视图，但事先并不知道哪些属性属于哪个视图，试设计一个算法将这两个视图分离出来.

13.10 试为图13.7算法的第10行写出违约检测算法(用于检测是否有约束未被满足).

UCI 数据集见 13.4 http://archive.ics.uci.edu/ml/.

---

## 第 330 页

参考文献

周志华.(2013).“基于分歧的半监督学习.”自动化学报,39(11):1871–1878.
Basu, S., A. Banerjee, and R. J. Mooney. (2002). "Semi-supervised clustering by seeding." In Proceedings of the 19th International Conference on Machine Learning (ICML), 19–26, Sydney, Australia.
Belkin, M., P. Niyogi, and V. Sindhwani. (2006). "Manifold regularization: A geometric framework for learning from labeled and unlabeled examples." Journal of Machine Learning Research, 7:2399–2434.
Blum, A. and S. Chawla. (2001). "Learning from labeled and unlabeled data using graph mincuts." In Proceedings of the 18th International Conference on Machine Learning (ICML), 19–26, Williamston, MA.
Blum, A. and T. Mitchell. (1998). "Combining labeled and unlabeled data with co-training." In Proceedings of the 11th Annual Conference on Computational Learning Theory (COLT), 92–100, Madison, WI.
Chapelle, O., M. Chi, and A. Zien. (2006a). "A continuation method for semisupervised SVMs." In Proceedings of the 23rd International Conference on Machine Learning (ICML), 185–192, Pittsburgh, PA.
Chapelle, O., B. Schölkopf, and A. Zien, eds. (2006b). Semi-Supervised Learning. MIT Press, Cambridge, MA.

Chapelle, O., B. Schölkopf, and A. Zien, eds. (2006b). Semi-Supervised Learning. MIT Press, Cambridge, MA.
Chapelle, O., J. Weston, and B. Schölkopf. (2003). "Cluster kernels for semisupervised learning." In Advances in Neural Information Processing Systems 15 (NIPS) (S. Becker, S. Thrun, and K. Obermayer, eds.), 585–592, MIT Press, Cambridge, MA.
Chapelle, O. and A. Zien. (2005). "Semi-supervised learning by low density separation." In Proceedings of the 10th International Workshop on Artificial Intelligence and Statistics (AISTATS), 57–64, Savannah Hotel, Barbados.
Collobert, R., F. Sinz, J. Weston, and L. Bottou. (2006). "Trading convexity for scalability." In Proceedings of the 23rd International Conference on Machine Learning (ICML), 201–208, Pittsburgh, PA.
Cozman, F. G. and I. Cohen. (2002). "Unlabeled data can degrade classification performance of generative classifiers." In Proceedings of the 15th International Conference of the Florida Artificial Intelligence Research Society

---

## 第 331 页

(FLAIRS), 327–331, Pensacola, FL.
Goldman, S. and ·Y. Zhou. (2000). "Enhancing supervised learning with unlabeled data." In Proceedings of the 17th International Conference on Machine Learning (ICML), 327–334, San Francisco, CA.
Jebara, T., J. Wang, and S. F. Chang. (2009). "Graph construction and bmatching for semi-supervised learning." In Proceedings of the 26th International Conference on Machine Learning (ICML), 441–448, Montreal, Canada.
Joachims, T. (1999). "Transductive inference for text classification using support vector machines." In Proceedings of the 16th International Conference on Machine Learning (ICML), 200–209, Bled, Slovenia.
Li, Y.-F., J. T. Kwok, and Z.-H. Zhou. (2009). "Semi-supervised learning using label mean." In Proceedings of the 26th International Conference on Machine Learning (ICML), 633–640, Montreal, Canada.
Li, Y.-F. and Z.-H. Zhou. (2015). "Towards making unlabeled data never hurt." IEEE Transactions on Pattern Analysis and Machine Intelligence, 37(1): 175-188.
Miller, D. J. and H. S. Uyar. (1997). “A mixture of experts classifier with learning based on both labelled and unlabelled data." In Advances in Neural Information Processing Systems 9 (NIPS) (M. Mozer, M. I. Jordan, and T. Petsche, eds.), 571–577, MIT Press, Cambridge, MA.

In Advances in Neural Information Processing Systems 9 (NIPS) (M. Mozer, M. I. Jordan, and T. Petsche, eds.), 571–577, MIT Press, Cambridge, MA.
Nigam, K., A. McCallum, S. Thrun, and T. Mitchell. (2000). "Text classification from labeled and unlabeled documents using EM." Machine Learning, 39(2-3):103-134.
Settles, B. (2009). “Active learning literature survey." Technical Report 1648, Department of Computer Sciences, University of Wisconsin at Madison, Wisconsin, WI. http://pages.cs.wisc.edu/\~bsettles/ pub/settles.activelearning.pdf.
Shahshahani, B. and D. Landgrebe. (1994). "The effect of unlabeled samples in reducing the small sample size problem and mitigating the Hughes phenomenon." IEEE Transactions on Geoscience and Remote Sensing, 32(5): 1087–1095.

---

## 第 332 页

Sindhwani, V., S. S. Keerthi, and O. Chapelle. (2006). "Deterministic annealing for semi-supervised kernel machines." In Proceedings of the 23rd International Conference on Machine Learning (ICML), 123–130, Pittsburgh, PA.
Wagstaff, K., C. Cardie, S. Rogers, and S. Schrödl. (2001). “Constrained k-means clustering with background knowledge." In Proceedings of the 18th International Conference on Machine Learning (ICML), 577–584, Williamstown, MA.
Wang, F. and C. Zhang. (2006). "Label propagation through linear neighborhoods." In Proceedings of the 23rd International Conference on Machine Learning (ICML), 985–992, Pittsburgh, PA.
Zhang, D., Z.-H. Zhou, and S. Chen. (2007). "Semi-supervised dimensionality reduction." In Proceedings of the 7th SIAM International Conference on Data Mining (SDM), 629–634, Minneapolis, MN.
Zhou, D., O. Bousquet, T. N. Lal, J. Weston, and B. Schölkopf. (2004). "Learning with local and global consistency." In Advances in Neural Information Processing Systems 16 (NIPS) (S. Thrun, L. Saul, and B. Schölkopf, eds.), 284–291, MIT Press, Cambridge, MA.
Zhou, Z.-H. (2009). "When semi-supervised learning meets ensemble learning." In Proceedings of the 8th International Workshop on Multiple Classifier Systems, 529–538, Reykjavik, Iceland.

Zhou, Z.-H. (2009). "When semi-supervised learning meets ensemble learning." In Proceedings of the 8th International Workshop on Multiple Classifier Systems, 529–538, Reykjavik, Iceland.
Zhou, Z.-H. and M. Li. (2005a). "Semi-supervised regression with co-training." In Proceedings of the 19th International Joint Conference on Artificial Intelligence (IJCAI), 908–913, Edinburgh, Scotland.
Zhou, Z.-H. and M. Li. (2005b). "Tri-training: Exploiting unlabeled data using three classifiers." IEEE Transactions on Knowledge and Data Engineering, 17(11):1529–1541.
Zhou, Z.-H. and M. Li. (2010). "Semi-supervised learning by disagreement." Knowledge and Information Systems, 24(3):415–439.
Zhu, X. (2006). "Semi-supervised learning literature survey." Technical Report 1530, Department of Computer Sciences, University of Wisconsin at Madison, Madison, WI. http://www.cs.wisc.edu/\~jerryzhu/pub/ssl\_survey.pdf.
Zhu, X., Z. Ghahramani, and J. Lafferty. (2003). "Semi-supervised learning

---

## 第 333 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: “流形”(manifold)这个名字源于德语Mannig-faltigkeit，是伟大的德国数学家伯恩哈德·黎曼(BernhardRiemann，1826—1866)提出的，其译名则是我国拓扑学奠基人江泽涵先生借鉴文天祥《正气歌》“天地有正气，杂然赋流形”而来，可能是由于光滑流形恰与“气”相似，整体上看可流动、变形. 黎曼出生于德国汉诺威的布列斯伦茨(Breselenz)，幼年时就展现出惊人的数学天赋.1846年父亲送他到哥廷根大学攻读神学，在旁听了高斯关于最小二乘法的讲座后，他决定转攻数学，并在高斯指导下于1851年获博士学位.

[图像描述] part02_8df7cc989d9b06508cb75c356432bad0f8d9274d08b4b37014f3ac1b62347ca5.jpg

黑白男性半身肖像：人物头顶头发稀少、留浓密络腮胡，穿深色西装与领结，正面朝向镜头，深色背景，照片四周有黑色边框。

期间有两年他在柏林大学学习，受到了雅可比、狄利克雷等大数学家的影响.1853年，高斯让黎曼在几何学基础方面准备一个报告，以便取得哥廷根大学的教职；1854年，黎曼做了“论作为几何基础的假设”的著名演讲，这个报告开创了黎曼几何，提出了黎曼积分，并首次使用了Mannigfaltigkeit这个词．此后黎曼一直在哥廷根大学任教，并在1859年接替去世的狄利克雷担任数学教授.

using Gaussian fields and harmonic functions." In Proceedings of the 20th International Conference on Machine Learning (ICML), 912–919, Washington, DC.

休息一会儿

小故事：流形与伯恩哈德·黎曼

“流形”(manifold)这个名字源于德语Mannig-faltigkeit，是伟大的德国数学家伯恩哈德·黎曼(BernhardRiemann，1826—1866)提出的，其译名则是我国拓扑学奠基人江泽涵先生借鉴文天祥《正气歌》“天地有正气，杂然赋流形”而来，可能是由于光滑流形恰与“气”相似，整体上看可流动、变形.

黎曼出生于德国汉诺威的布列斯伦茨(Breselenz)，幼年时就展现出惊人的数学天赋.1846年父亲送他到哥廷根大学攻读神学，在旁听了高斯关于最小二乘法的讲座后，他决定转攻数学，并在高斯指导下于1851年获博士学位.期间有两年他在柏林大学学习，受到了雅可比、狄利克雷等大数学家的影响.1853年，高斯让黎曼在几何学基础方面准备一个报告，以便取得哥廷根大学的教职；1854年，黎曼做了“论作为几何基础的假设”的著名演讲，这个报告开创了黎曼几何，提出了黎曼积分，并首次使用了Mannigfaltigkeit这个词．此后黎曼一直在哥廷根大学任教，并在1859年接替去世的狄利克雷担任数学教授.

传统的德国大学中一个系只有一位“教授”，相当于系主任.

传统的德国大学中一个系只有一位“教授”，相当于系主任. 高斯长期担任哥廷根大学数学教授，1855年他去世后由狄利克雷接任.

7个千禧年数学难题中已被证明的“庞加莱猜想”直接与流形有关：任何一个单连通、闭的三维流形一定同胚于一个三维球面.

黎曼是黎曼几何的创立者、复变函数论的奠基人，并对微积分、解析数论、组合拓扑、代数几何、数学物理方法均做出了开创性贡献，他的工作直接影响了近百年数学的发展，许多杰出的数学家前赴后继地努力论证黎曼断言过的定理.1900年希尔伯特列出的23个世纪数学问题与2000年美国克雷数学研究所列出的7个千禧年数学难题中，有一个问题是相同的，这就是黎曼1859年因当选院士而提交给柏林科学院的文章中提出的“黎曼猜想”．这是关于黎曼ζ函数非平凡零点的猜想.目前已有不同数学分支的千余个数学命题以黎曼猜想为前提，若黎曼猜想正确，它们将全部升格为定理.一个猜想联系了如此多不同数学分支、如此多命题，在数学史上是极为罕见的，因此它被公认为当前最重要的数学难题.

---

## 第 334 页

[Unsearchable PDF page 334]

---

## 第 335 页

第 14 章 概率图模型

14.1 隐马尔可夫模型

基于学习器进行预测，例如根据纹理、颜色、根蒂等信息判断一个瓜是否为好瓜就是在做推断；但推断远超出预测范畴，例如在吃到一个不见根蒂的好瓜时，“由果溯因”逆推其根蒂的状态也是推断.

机器学习最重要的任务，是根据一些已观察到的证据(例如训练样本)来对感兴趣的未知变量(例如类别标记)进行估计和推测.概率模型(probabilisticmodel)提供了一种描述框架，将学习任务归结于计算变量的概率分布.在概率模型中，利用已知变量推测未知变量的分布称为“推断”(inference)，其核心是如何基于可观测变量推测出未知变量的条件分布.具体来说，假定所关心的变量集合为 $\boldsymbol { Y } ,$ 可观测变量集合为 $O ,$ 其他变量的集合为 $R ,$ “生成式”(generative)模型考虑联合分布 $P ( \boldsymbol { Y } ,

$ 其他变量的集合为 $R ,$ “生成式”(generative)模型考虑联合分布 $P ( \boldsymbol { Y } , \boldsymbol { R } , \boldsymbol { O } )$ ，“判别式”(discriminative)模型考虑条件分布 $P ( Y , R \mid O )$ ．给定一组观测变量值，推断就是要由 $P ( \boldsymbol { Y } , \boldsymbol { R } , \boldsymbol { O } )$ 或 $P ( Y , R \mid O )$ 得到条件概率分布 $P ( Y \mid O )$

直接利用概率求和规则消去变量R显然不可行，因为即便每个变量仅有两种取值的简单问题，其复杂度已至少是 $O ( 2 ^ { | Y | + | R | } )$ .另一方面，属性变量之间往往存在复杂的联系，因此概率模型的学习，即基于训练样本来估计变量分布的参数往往相当困难.为了便于研究高效的推断和学习算法，需有一套能简洁紧凑地表达变量间关系的工具.

为了便于研究高效的推断和学习算法，需有一套能简洁紧凑地表达变量间关系的工具.

若变量间存在显式的因果关系，则常使用贝叶斯网；若变量间存在相关性，但难以获得显式的因果关系，则常使用马尔可夫网.

概率图模型(probabilistic graphical model)是一类用图来表达变量相关关系的概率模型．它以图为表示工具，最常见的是用一个结点表示一个或一组随机变量，结点之间的边表示变量间的概率相关关系，即“变量关系图”．根据边的性质不同，概率图模型可大致分为两类:第一类是使用有向无环图表示变量间的依赖关系，称为有向图模型或贝叶斯网(Bayesian network);第二类是使用无向图表示变量间的相关关系，称为无向图模型或马尔可夫网(Markovnetwork).

静态贝叶斯网参见7.5 节.

静态贝叶斯网参见7.5 节.

隐马尔可夫模型(Hidden Markov Model, 简称 HMM)是结构最简单的动态贝叶斯网(dynamic Bayesian network),这是一种著名的有向图模型，主要用于时序数据建模，在语音识别、自然语言处理等领域有广泛应用.

如图14.1所示，隐马尔可夫模型中的变量可分为两组． 第一组是状态变量$\{ y 1 , y _ { 2 } , \ldots , y _ { n } \}$ ，其中 $y _ { i } \in \mathcal { V }$ 表示第 $i$ 时刻的系统状态.通常假定状态变量是隐藏的、不可被观测的，因此状态变量亦称隐变量(hidden variable).

第二组是观测变量 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ ，其中 $x _ { i } \in \mathcal X$ 表示第i时刻的观测值.在隐马尔可夫模型中，系统通常在多个状态 $\{ s _ { 1 } , s _ { 2 } , \ldots , s _ { N } \}$ 之间转换，因此状态变量 $y _ { i }$ 的取值范围(称为状态空间)通常是有N个可能取值的离散空间. 观测变量 $x _ { i }$ 可以是离散型也可以是连续型，为便于讨论，我们仅考虑离散型观测变量，并假定其取值范围χ为 $\left\{ o _ { 1 } , o _ { 2 } , \dots , o _ { M } \right\}$

---

## 第 336 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { 1 } , y _ { 1 } , \dots , x _ { n } , y _ { n } ) { \mathrm { . } } = P ( y _ { 1 } ) P ( x _ { 1 } \mid y _ { 1 } ) \prod _ { i = 2 } ^ { n } P ( y _ { i } \mid y _ { i - 1 } ) P ( x _ { i } \mid y _ { i } ) ~ .\tag{14.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\cdot b _ { i j } = P ( x _ { t } = o _ { j } \mid y _ { t } = s _ { i } ) , \qquad 1 \leqslant i \leqslant N , 1 \leqslant j \leqslant M
$$

[Source visual] 机器学习 周志华.pdf: 图 14.1 隐马尔可夫模型的图结构
Context: 如图14.1所示，隐马尔可夫模型中的变量可分为两组． 第一组是状态变量$\{ y 1 , y _ { 2 } , \ldots , y _ { n } \}$ ，其中 $y _ { i } \in \mathcal { V }$ 表示第 $i$ 时刻的系统状态.通常假定状态变量是隐藏的、不可被观测的，因此状态变量亦称隐变量(hidden variable).

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
a _ { i j } = P ( y _ { t + 1 } = s _ { j } \mid y _ { t } = s _ { i } ) ~ , ~ 1 \leqslant i , j \leqslant N ,
$$

第二组是观测变量 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ ，其中 $x _ { i } \in \mathcal X$ 表示第i时刻的观测值.在隐马尔可夫模型中，系统通常在多个状态 $\{ s _ { 1 } , s _ { 2 } , \ldots , s _ { N } \}$ 之间转换，因此状态变量 $y _ { i }$ 的取值范围(称为状态空间)通常是有N个可能取值的离散空间. 观测变量 $x _ { i }$ 可以是离散型也可以是连续型，为便于讨论，我们仅考虑离散型观测变量，并假定其取值范围χ为 $\left\{ o _ { 1 } , o _ { 2 }

图 14.1 隐马尔可夫模型的图结构



图14.1中的箭头表示了变量间的依赖关系.在任一时刻，观测变量的取值仅依赖于状态变量，即 ${ \boldsymbol { x } } _ { t }$ 由 ${ \boldsymbol { y } } _ { t }$ 确定，与其他状态变量及观测变量的取值无关.同时，t 时刻的状态 ${ \boldsymbol { y } } _ { t }$ 仅依赖于 t - 1 时刻的状态 $_ { { y t - 1 } }$ 与其余 $n - 2$ 个状态无关.这就是所谓的“马尔可夫链”(Markov chain)，即：系统下一时刻的状态仅由当前状态决定，不依赖于以往的任何状态．基于这种依赖关系，所有变量的联合概率分布为

$$
P ( x _ { 1 } , y _ { 1 } , \dots , x _ { n } , y _ { n } ) { \mathrm { . }

} = P ( y _ { 1 } ) P ( x _ { 1 } \mid y _ { 1 } ) \prod _ { i = 2 } ^ { n } P ( y _ { i } \mid y _ { i - 1 } ) P ( x _ { i } \mid y _ { i } ) ~ .\tag{14.1}
$$

除了结构信息，欲确定一个隐马尔可夫模型还需以下三组参数：

·状态转移概率：模型在各个状态间转换的概率，通常记为矩阵 $\mathbf { A } =$ $\left[ a _ { i j } \right] _ { N \times N } ,$ 其中

$$
a _ { i j } = P ( y _ { t + 1 } = s _ { j } \mid y _ { t } = s _ { i } ) ~ , ~ 1 \leqslant i , j \leqslant N ,
$$

表示在任意时刻 $^ { t , }$ 若状态为 $s _ { i } ,$ 则在下一时刻状态为 $s _ { j }$ 的概率.

输出观测概率:模型根据当前状态获得各个观测值的概率，通常记为矩阵$\mathbf { B } = [ b _ { i j } ] _ { N \times M }$ 其中

$$
\cdot b _ { i j } = P ( x _ { t } = o _ { j } \mid y _ { t } = s _ { i } ) , \qquad 1 \leqslant i \leqslant N , 1 \leqslant j \leqslant M
$$

表示在任意时刻 $\mid t ,$ 若状态为 $s _  i , $ 则观测值 $o _ { j }$ 被获取的概率.

·初始状态概率：模型在初始时刻各状态出现的概率，通常记为 $\pi =$

所谓“现在决定未来”

---

## 第 337 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pi _ { i } = P ( y _ { 1 } = s _ { i } ) , \qquad 1 \leqslant i \leqslant N
$$

$( \pi _ { 1 } , \pi _ { 2 } , \ldots , \pi _ { N } )$ 其中

$$
\pi _ { i } = P ( y _ { 1 } = s _ { i } ) , \qquad 1 \leqslant i \leqslant N
$$

表示模型的初始状态为 $s _ { i }$ 的概率.

通过指定状态空间γ、观测空间χ和上述三组参数，就能确定一个隐马尔可夫模型，通常用其参数 $\lambda = [ \mathbf { A } , \mathbf { B } , \pmb { \pi } ]$ 来指代.给定隐马尔可夫模型λ，它按如下过程产生观测序列 $\{ x _ { 1 } , x _ { 2 } , . . .

. . , x _ { n } \}$ ..

(1) 设置 $t = 1$ ，并根据初始状态概率 $\pmb { \pi }$ 选择初始状态 $_ { y _ { 1 } ; }$

(2) 根据状态 $y _ { t }$ 和输出观测概率B 选择观测变量取值 $\boldsymbol { x } _ { t } ;$

(3) 根据状态 $y _ { t }$ 和状态转移矩阵A转移模型状态，即确定 $_ { y _ { t + 1 } }$

(4) 若 $t < n ,$ 设置 $t = t + 1$ ，并转到第(2)步，否则停止.

其中 $y _ { t } \in \{ s _ { 1 } , s _ { 2 } , . . . , s _ { N } \}$ 和 $x _ { t } \in \{ o _ { 1 } , o _ { 2 } , \ldots , o _ { M } \}$ 分别为第t时刻的状态和观测值.

在实际应用中，人们常关注隐马尔可夫模型的三个基本问题：

● 给定模型 $\begin{array} { r } { \lambda \ = \ [ { \bf A } , { \bf B } , \pi ] ,

{ \bf B } , \pi ] , } \end{array}$ 如何有效计算其产生观测序列 $\begin{array} { r l } { \mathbf { x } } & { { } = } \end{array}$ $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ 的概率 $P ( \mathbf { x } \mid \lambda ) \ ?$ 换言之，如何评估模型与观测序列之间的匹配程度？

● 给定模型 $\lambda = [ \mathbf { A } , \mathbf { B } , \pmb { \pi } ]$ 和观测序列 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ ，如何找到与此观测序列最匹配的状态序列 $\mathbf { y } = \left\{ y _ { 1 } , y _ { 2 } , \ldots , y _ { n } \right\} ?$ 换言之，如何根据观测序列推断出隐藏的模型状态？

● 给定观测序列 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ ，如何调整模型参数 $\lambda = [ \mathbf { A } , \mathbf { B } ,

x _ { 2 } , \ldots , x _ { n } \}$ ，如何调整模型参数 $\lambda = [ \mathbf { A } , \mathbf { B } , \pmb { \pi } ]$ 使得该序列出现的概率 $P ( \mathbf { x } \mid \lambda )$ 最大？换言之，如何训练模型使其能最好地描述观测数据?

换言之，如何训练模型使其能最好地描述观测数据?

上述问题在现实应用中非常重要．例如许多任务需根据以往的观测序列$\left\{ x _ { 1 } , x _ { 2 } , \dotsc , x _ { n - 1 } \right\}$ 来推测当前时刻最有可能的观测值 ${ \boldsymbol { x } } _ { n } ,$ 这显然可转化为求取概率 $P ( \mathbf { x } \mid \lambda )$ ，即上述第一个问题；在语音识别等任务中，观测值为语音信号，隐藏状态为文字，目标就是根据观测信号来推断最有可能的状态序列(即对应的文字)，即上述第二个问题；在大多数现实应用中，人工指定模型参数已变得越来越不可行，如何根据训练样本学得最优的模型参数，恰是上述第三个问题.值得庆幸的是，基于式(14.1)的条件独立性，隐马尔可夫模型的这三个问题均能被高效求解.

---

## 第 338 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { x } ) = \frac { 1 } { Z } \prod _ { Q \in \mathcal { C } } \psi _ { Q } ( \mathbf { x } _ { Q } ) ,\tag{14.2}
$$

[Source visual] 机器学习 周志华.pdf: 图14.2 一个简单的马尔可夫随机场
Context: 图14.2显示出一个简单的马尔可夫随机场. 对于图中结点的一个子集，若其中任意两结点间都有边连接，则称该结点子集为一个“团”(clique). 若在一个团中加入另外任何一个结点都不再形成团，则称该团为“极大团”(maximalclique)；换言之，极大团就是不能被其他团所包含的团.

例如，在图14.2中，$\{ x _ { 1 } , x _ { 2 } \} , \{ x _ { 1 } , x _ { 3 } \} , \{ x _ { 2 } , x _ { 4 } \} , \{ x _ { 2 } , x _ { 5 } \} , \{ x _ { 2 } , x _ { 6 } \} , \{ x _ { 3 } , x _ { 5 } \} , \{ x _ { 5 } , x _ { 6 } \}$ 和 $\{ x _ { 2 } , x _ { 5 } , x _ { 6 } \}$ 都是团，并且除了 $\{ x _ { 2 } , x _ { 5 } \} , \{ x _ { 2 } , x _ { 6 } \}$ 和 $\{ x _ { 5 } , x _ {

14.2 马尔可夫随机场

马尔可夫随机场(Markov Random Field,简称 MRF)是典型的马尔可夫网，这是一种著名的无向图模型．图中每个结点表示一个或一组变量，结点之间的边表示两个变量之间的依赖关系.马尔可夫随机场有一组势函数(potentialfunctions)，亦称“因子”(factor)，这是定义在变量子集上的非负实函数，主要用于定义概率分布函数.

图14.2显示出一个简单的马尔可夫随机场. 对于图中结点的一个子集，若其中任意两结点间都有边连接，则称该结点子集为一个“团”(clique). 若在一个团中加入另外任何一个结点都不再形成团，则称该团为“极大团”(maximalclique)；换言之，极大团就是不能被其他团所包含的团.

例如，在图14.2中，$\{ x _ { 1 } , x _ { 2 } \} , \{ x _ { 1 } , x _ { 3 } \} , \{ x _ { 2 } , x _ { 4 } \} , \{ x _ { 2 } , x _ { 5 } \} , \{ x _ { 2 } , x _ { 6 } \} , \{ x _ { 3 } , x _ { 5 } \} , \{ x _ { 5 } , x _ { 6 } \}$ 和 $\{ x _ { 2 } , x _ { 5 } , x _ { 6 } \}$ 都是团，并且除了 $\{ x _ { 2 } , x _ { 5 } \} , \{ x _ { 2 } , x _ { 6 } \}$ 和 $\{ x _ { 5 } , x _ { 6 } \}$ 之外都是极大团；但是，因为 $x _ { 2 }$ 和 $x _ { 3 }$ 之间缺乏连接， $\{ x _ { 1 } , x _ { 2 } , x _ { 3 } \}$ 并不构成团．显然，每个结点至少出现在一个极大团中.

图14.

图14.2 一个简单的马尔可夫随机场

在马尔可夫随机场中，多个变量之间的联合概率分布能基于团分解为多个因子的乘积，每个因子仅与一个团相关.具体来说，对于 $^ n$ 个变量$\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { n } \}$ ，所有团构成的集合为 ${ \mathcal { C } } ,$ 与团 $Q \in { \mathcal { C } }$ 对应的变量集合记为$\mathbf { x } _ { Q }$ ，则联合概率 $P ( \mathbf { x } )$ 定义为

$$
P ( \mathbf { x } ) = \frac { 1 } { Z } \prod _ { Q \in \mathcal { C } } \psi _ { Q } ( \mathbf { x } _ { Q } ) ,\tag{14.

\tag{14.2}
$$

其中 $\psi _ { Q }$ 为与团 $Q$ 对应的势函数，用于对团 $Q$ 中的变量关系进行建模， $z =$ $\textstyle \sum _ { \mathbf { x } } \prod _ { Q \in { \mathcal { C } } } \psi _ { Q } ( \mathbf { x } _ { Q } )$ 为规范化因子，以确保 $P ( \mathbf { x } )$ 是被正确定义的概率.在实际应用中，精确计算Z通常很困难，但许多任务往往并不需获得Z的精确值.

---

## 第 339 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { x } ) = \frac { 1 } { Z ^ { * } } \prod _ { Q \in { \mathcal C } ^ { * } } \psi _ { Q } ( \mathbf { x } _ { Q } ) \ ,\tag{14.3}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( { \bf x } ) = \frac { 1 } { Z } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \psi _ { 1 3 } ( x _ { 1 } , x _ { 3 } ) \psi _ { 2 4 } ( x _ { 2 } , x _ { 4 } ) \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \psi _ { 2 5 6 } ( x _ { 2 } , x _ { 5 } , x _ { 6 } ) \ ,
$$

[Source visual] 机器学习 周志华.pdf: 图 14.3 结点集 A 和 B 被结点集 C 分离
Context: 也就是说，图 14.3 中若令 A, B 和 C 对应的变量集分别为 $\mathbf { x } _ { A } , \mathbf { x } _ { B }$ 和 $\mathbf { x } _ { C } ,$ 则 $\mathbf { x } _ { A }$ 和 $\mathbf { x } _ { B }$ 在给定 $\mathbf { x } _ { C }$ 的条件下独立，记为 $\mathbf { x } _ { A } \perp \mathbf { x } _ { B } \mid \mathbf { x } _ { C }$ 14.2 马尔可夫随机场

显然，若变量个数较多，则团的数目将会很多(例如，所有相互连接的两个变量都会构成团)，这就意味着式(14.2)会有很多乘积项，显然会给计算带来负担. 注意到若团 $Q$ 不是极大团，则它必被一个极大团 $Q ^ { * }$ 所包含，即 $\mathbf { x } _ { Q } \subseteq \mathbf { x } _ { Q ^ { * } }$ 这意味着变量 $\mathbf { x } _ { Q }$ 之间的关系不仅体现在势函数 $\psi _ { Q }$ 中，还体现在 $\psi _ { Q ^ { * } }$ 中.

于是，联合概率 $P ( \mathbf { x } )$ 可基于极大团来定义.假定所有极大团构成的集合为 ${ \mathcal { C } } ^ { * }$ ，则有

$$
P ( \mathbf { x } ) = \frac { 1 } { Z ^ { * } } \prod _ { Q \in { \mathcal C } ^ { * } } \psi _ { Q } ( \mathbf { x } _ { Q } ) \ ,\tag{14.3}
$$

其中 $\begin{array} { r } { Z ^ { * } = \sum _ { \mathbf { x } } \prod _ { Q \in \mathcal { C } ^ { * } } \psi _ { Q } ( \mathbf { x } _ { Q } ) } \end{array}$ 为规范化因子.

例如图14.2 中 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots ,$ ${ { x } _ { 6 } } \}$ ，联合概率分布 $P ( \mathbf { x } )$ 定义为

$$
P ( { \bf x } ) = \frac { 1 } { Z } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \psi _ { 1 3 } ( x _ { 1 } , x _ { 3 } ) \psi _ { 2 4 } ( x _ { 2 } , x _ { 4 } ) \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \psi _ { 2 5 6 } ( x _ { 2 } , x _ { 5 } , x _ { 6 } ) \ ,
$$

其中，势函数 $\psi _ { 2 5 6 } ( x _ { 2 } , x _ { 5 } , x _ { 6 } )$ 定义在极大团 $\{ x _ { 2 } , x _ { 5 } , x _ { 6 } \}$ 上，由于它的存在，使我们不再需为团 $\{ x _ { 2 } , x _ { 5 } \} , \{ x _ { 2 } , x _ { 6 } \}$ 和 $\{ x _ { 5 } , x _ { 6 } \}$ 构建势函数.

参见7.5.1节.

参见7.5.1节.

在马尔可夫随机场中如何得到“条件独立性”呢？同样借助“分离”的概念，如图14.3所示，若从结点集A中的结点到B中的结点都必须经过结点集C中的结点，则称结点集 A 和 B 被结点集 C 分离， C 称为“分离集”(separating$\mathbf { s e t } )$ .对马尔可夫随机场，有

● “全局马尔可夫性”(global Markov property):给定两个变量子集的分离集，则这两个变量子集条件独立.

也就是说，图 14.3 中若令 A, B 和 C 对应的变量集分别为 $\mathbf { x } _ { A } , \mathbf { x } _ { B }$ 和 $\mathbf { x } _ { C } ,$ 则 $\mathbf { x } _ { A }$ 和 $\mathbf { x } _ { B }$ 在给定 $\mathbf { x } _ { C }$ 的条件下独立，记为 $\mathbf { x } _ { A } \perp \mathbf { x } _ { B } \mid \mathbf { x } _ { C }$

图 14.3 结点集 A 和 B 被结点集 C 分离

---

## 第 340 页

[Source visual] 机器学习 周志华.pdf: 图 14.4 图 14.3 的简化版
Context: 下面我们做一个简单的验证. 为便于讨论，我们令图 14.3 中的A, B 和 C分别对应单变量 $x _ { A } , x _ { B }$ 和 $x _ { C } ,$ 于是图 14.3 简化为图 14.4. 对于图14.4，由式(14.2)可得联合概率

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { A } , x _ { B } , x _ { C } ) = \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C } ) \psi _ { B C } ( x _ { B } , x _ { C } ) \ .\tag{14.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { P ( x _ { A } \mid x _ { C } ) = \displaystyle { \frac { P ( x _ { A } , x _ { C } ) } { P ( x _ { C } ) } = \frac { \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } , x _ { B } ^ { \prime } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } ^ { \prime } , x _ { B } ^ { \prime } , x _ { C } ) } } } } \\ { { \displaystyle { = \frac { \sum _ { x _ { B } ^ { \prime } } \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { P ( x _ { A } , x _ { B } \mid x _ { C } ) = \cfrac { P ( x _ { A } , x _ { B } , x _ { C } ) } { P ( x _ { C } ) } = \cfrac { P ( x _ { A } , x _ { B } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } ^ { \prime } , x _ { B } ^ { \prime } , x _ { C } ) } } \\ & { \qquad = \cfrac { \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C } ) \psi _ { B C } ( x _ { B } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { A } , x _ { B } \mid x _ { C } ) = P ( x _ { A } \mid x _ { C } ) P ( x _ { B } \mid x _ { C } ) ~ ,\tag{14.7}
$$

下面我们做一个简单的验证. 为便于讨论，我们令图 14.3 中的A, B 和 C分别对应单变量 $x _ { A } , x _ { B }$ 和 $x _ { C } ,$ 于是图 14.3 简化为图 14.4.

图 14.4 图 14.3 的简化版

对于图14.4，由式(14.2)可得联合概率

$$
P ( x _ { A } , x _ { B } , x _ { C } ) = \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C } ) \psi _ { B C } ( x _ { B } , x _ { C } ) \ .\tag{14.4}
$$

基于条件概率的定义可得

$$
\begin{array} { r l } & { P ( x _ { A } , x _ { B } \mid x _ { C } ) = \cfrac { P ( x _ { A } , x _ { B } , x _ { C } ) } { P ( x _ { C } ) } = \cfrac { P ( x _ { A } , x _ { B } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } ^ { \prime } , x _ { B } ^ { \prime } ,

x _ { B } ^ { \prime } , x _ { C } ) } } \\
 & { \qquad = \cfrac { \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C } ) \psi _ { B C } ( x _ { B } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } \frac { 1 } { Z } \psi _ { A C } ( x _ { A } ^ { \prime } , x _ { C } ) \psi _ { B C } ( x _ { B } ^ { \prime } , x _ { C } ) } } \\
 & { \qquad = \cfrac { \psi _ { A C } ( x _ { A } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \psi _ { A C } ( x _ { A } ^ { \prime } , x _ { C } ) } \cdot \cfrac { \psi _ { B C } ( x _ { B } , x _ { C } ) } { \sum _ { x _ { B } ^ { \prime } } \psi _ { B C } ( x _ { B } ^ { \prime } , x _ { C } ) } \ . } \end{array}\tag{14.5}
$$

$$
\begin{array} { l } { { P ( x _ { A } \mid x _ { C } ) = \displaystyle { \frac { P ( x _ { A } ,

5}
$$

$$
\begin{array} { l } { { P ( x _ { A } \mid x _ { C } ) = \displaystyle { \frac { P ( x _ { A } , x _ { C } ) } { P ( x _ { C } ) } = \frac { \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } , x _ { B } ^ { \prime } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } P ( x _ { A } ^ { \prime } , x _ { B } ^ { \prime } , x _ { C } ) } } } } \\
 { { \displaystyle { = \frac { \sum _ { x _ { B } ^ { \prime } } \frac { 1 } { Z } \psi _ { A C } ( x _ { A } , x _ { C } ) \psi _ { B C } ( x _ { B } ^ { \prime } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \sum _ { x _ { B } ^ { \prime } } \frac { 1 } { Z } \psi _ { A C } ( x _ { A } ^ { \prime } , x _ { C } ) \psi _ { B C } ( x _ { B } ^ { \prime } , x _ { C } ) } } } } \\
 { { \displaystyle { = \frac { \psi _ { A C } ( x _ { A } ,

x _ { C } ) } } } } \\
 { { \displaystyle { = \frac { \psi _ { A C } ( x _ { A } , x _ { C } ) } { \sum _ { x _ { A } ^ { \prime } } \psi _ { A C } ( x _ { A } ^ { \prime } , x _ { C } ) } } . } } \end{array}\tag{14.6}
$$

由式(14.5)和(14.6)可知

$$
P ( x _ { A } , x _ { B } \mid x _ { C } ) = P ( x _ { A } \mid x _ { C } ) P ( x _ { B } \mid x _ { C } ) ~ ,\tag{14.7}
$$

即 $x _ { A }$ 和 $x _ { B }$ 在给定 $x _ { C }$ 时条件独立.

由全局马尔可夫性可得到两个很有用的推论：

● 局部马尔可夫性(local Markov property):给定某变量的邻接变量，则该

---

## 第 341 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
H _ { Q } ( \mathbf { x } _ { Q } ) = \sum _ { u , v \in Q , u \ne v } \alpha _ { u v } x _ { u } x _ { v } + \sum _ { v \in Q } \beta _ { v } x _ { v } \ ,\tag{14.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\psi _ { B C } ( x _ { B } , x _ { C } ) = { \left\{ \begin{array} { l l } { 0 . 2 , } & { { \mathrm { i f ~ } } x _ { B } = x _ { C } ; } \\
 { 1 . 3 , } & { { \mathrm { o t h e r w i s e ~ } } , } \end{array} \right. }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\psi _ { A C } ( x _ { A } , x _ { C } ) = { \left\{ \begin{array} { l l } { 1 . 5 , } & { { \mathrm { i f ~ } } x _ { A } = x _ { C } ; } \\
 { 0 . 1 , } & { { \mathrm { o t h e r w i s e ~ } } , } \end{array} \right. }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\psi _ { Q } ( \mathbf { x } _ { Q } ) = e ^ { - H _ { Q } ( \mathbf { x } _ { Q } ) } \ .\tag{14.8}
$$

某变量的所有邻接变量组成的集合称为该变量的“马尔可夫毯”(Markovblanket).

变量条件独立于其他变量．形式化地说，令V为图的结点集， $n ( v )$ 为结点v在图上的邻接结点， $n ^ { * } ( v ) = n ( v ) \cup \{ v \}$ ，有 $\mathbf { x } _ { v } \perp \mathbf { x } _ { V \setminus n ^ { * } ( v ) } \mid \mathbf { x } _ { n ( v ) }$

● 成对马尔可夫性(pairwise Markov property):给定所有其他变量，两个非邻接变量条件独立. 形式化地说，令图的结点集和边集分别为V和 $\textstyle E ,$ 对图中的两个结点u和 $v ,$ 若 $\left.

形式化地说，令图的结点集和边集分别为V和 $\textstyle E ,$ 对图中的两个结点u和 $v ,$ 若 $\left. u , v \right.$ ∉ $E ,$ 则 $\mathbf { x } _ { u } \perp \mathbf { x } _ { v } \mid \mathbf { x } _ { V \backslash \langle u , v \rangle }$

现在我们来考察马尔可夫随机场中的势函数．显然，势函数 $\psi _ { Q } ( \mathbf { x } _ { Q } )$ 的作用是定量刻画变量集 $\mathbf { x } _ { Q }$ 中变量之间的相关关系，它应该是非负函数，且在所偏好的变量取值上有较大函数值.例如，假定图14.4中的变量均为二值变量，若势函数为

$$
\psi _ { A C } ( x _ { A } , x _ { C } ) = { \left\{ \begin{array} { l l } { 1 . 5 , } & { { \mathrm { i f ~ } } x _ { A } = x _ { C } ; } \\
 { 0 . 1 , } & { { \mathrm { o t h e r w i s e ~ } } , } \end{array} \right. }

1 , } & { { \mathrm { o t h e r w i s e ~ } } , } \end{array} \right. }
$$

$$
\psi _ { B C } ( x _ { B } , x _ { C } ) = { \left\{ \begin{array} { l l } { 0 . 2 , } & { { \mathrm { i f ~ } } x _ { B } = x _ { C } ; } \\
 { 1 . 3 , } & { { \mathrm { o t h e r w i s e ~ } } , } \end{array} \right. }
$$

则说明该模型偏好变量 $x _ { A }$ 与 $x _ { C }$ 拥有相同的取值， $x _ { B }$ 与 $x _ { C }$ 拥有不同的取值;换言之，在该模型中 $x _ { A }$ 与 $x _ { C }$ 正相关， $x _ { B }$ 与 $x _ { C }$ 负相关. 结合式(14.2)易知，令$x _ { A }$ 与 $x _ { C }$ 相同且 $x _ { B }$ 与 $x _ { C }$ 不同的变量值指派将取得较高的联合概率.

为了满足非负性，指数函数常被用于定义势函数，即

$$
\psi _ { Q } ( \mathbf { x } _ { Q } ) = e ^ { - H _ { Q } ( \mathbf { x } _ { Q } ) } \ .\tag{14.8}
$$

$H _ { Q } ( \mathbf { x } _ { Q } )$ 是一个定义在变量 $\mathbf { x } _ { Q }$ 上的实值函数，常见形式为

$$
H _ { Q } ( \mathbf { x } _ { Q } ) = \sum _ { u , v \in Q , u \ne v } \alpha _ { u v } x _ { u } x _ { v } + \sum _ { v \in Q } \beta _ { v } x _ { v } \ ,\tag{14.9}
$$

其中 $\alpha _ { u v }$ 和 $\beta _ { v }$ 是参数.上式中的第二项仅考虑单结点，第一项则考虑每一对结点的关系.

14.3 条件随机场

条件随机场可看作给定 观测值的马尔可夫随机场， 也可看作对率回归的扩展： 对率回归参见3.3节.

条件随机场(Conditional Random Field, 简称 CRF) 是一种判别式无向图模型.14.1节提到过，生成式模型是直接对联合分布进行建模，而判别式模型则是对条件分布进行建模.前面介绍的隐马尔可夫模型和马尔可夫随机场都是生成式模型，而条件随机场则是判别式模型.

---

## 第 342 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( y _ { v } \mid \mathbf { x } , \mathbf { y } _ { V \backslash \{ v \} } ) = P ( y _ { v } \mid \mathbf { x } , \mathbf { y } _ { n ( v ) } ) ,\tag{14.10}
$$

[Source visual] 机器学习 周志华.pdf: 图14.5 自然语言处理中的词性标注和语法分析任务
Context: 条件随机场试图对多个变量在给定观测值后的条件概率进行建模.具体来说，若令 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , . . . , x _ { n } \}$ 为观测序列， $\mathbf { y } = \{ y _ { 1 } , y _ { 2 } , . . .

[Source visual] 机器学习 周志华.pdf: 图14.6 链式条件随机场的图结构
Context: 理论上来说，图G可具有任意结构，只要能表示标记变量之间的条件独立性关系即可．但在现实应用中，尤其是对标记序列建模时，最常用的仍是图14.6所示的链式结构，即“链式条件随机场”(chain-structured CRF). 下面我们主要讨论这种条件随机场. 326

. . , x _ { n } \}$ 为观测序列， $\mathbf { y } = \{ y _ { 1 } , y _ { 2 } , . . . , y _ { n } \}$ 为与之相应的标记序列，则条件随机场的目标是构建条件概率模型 $P ( \mathbf { y } \mid \mathbf { x } )$ .需注意的是，标记变量y可以是结构型变量，即其分量之间具有某种相关性．例如在自然语言处理的词性标注任务中，观测数据为语句(即单词序列)，标记为相应的词性序列，具有线性序列结构，如图14.5(a)所示；在语法分析任务中，输出标记则是语法树，具有树形结构，如图14.5(b)所示.

令 $G = \langle V , E \rangle$ 表示结点与标记变量y中元素一一对应的无向图， $y _ { v }$ 表示与结点υ对应的标记变量， $n ( v )$ 表示结点υ的邻接结点，若图G的每个变量 $y _

条件随机场试图对多个变量在给定观测值后的条件概率进行建模.具体来说，若令 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , . . . , x _ { n } \}$ 为观测序列， $\mathbf { y } = \{ y _ { 1 } , y _ { 2 } , . . . , y _ { n } \}$ 为与之相应的标记序列，则条件随机场的目标是构建条件概率模型 $P ( \mathbf { y } \mid \mathbf { x } )$ .需注意的是，标记变量y可以是结构型变量，即其分量之间具有某种相关性．例如在自然语言处理的词性标注任务中，观测数据为语句(即单词序列)，标记为相应的词性序列，具有线性序列结构，如图14.5(a)所示；在语法分析任务中，输出标记则是语法树，具有树形结构，如图14.5(b)所示.

图14.5 自然语言处理中的词性标注和语法分析任务

令 $G = \langle V , E \rangle$ 表示结点与标记变量y中元素一一对应的无向图， $y _ { v }$ 表示与结点υ对应的标记变量， $n ( v )$ 表示结点υ的邻接结点，若图G的每个变量 $y _ { v }$ 都满足马尔可夫性，即

$$
P ( y _ { v } \mid \mathbf { x } , \mathbf { y } _ { V \backslash \{ v \} } ) = P ( y _ { v } \mid \mathbf { x } , \mathbf { y } _ { n ( v ) } ) ,\tag{14.10}
$$

则 $( \mathbf { y } , \mathbf { x } )$ 构成一个条件随机场.

理论上来说，图G可具有任意结构，只要能表示标记变量之间的条件独立性关系即可．但在现实应用中，尤其是对标记序列建模时，最常用的仍是图14.6所示的链式结构，即“链式条件随机场”(chain-structured CRF). 下面我们主要讨论这种条件随机场.

图14.6 链式条件随机场的图结构

---

## 第 343 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
t _ { j } ( y _ { i + 1 } , y _ { i } , \mathbf { x } , i ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { i f ~ } y _ { i + 1 } = [ P ] , y _ { i } = [ V ] \mathrm { ~ a n d ~ } x _ { i } = \mathrm { u n o c k ^ { \prime } } ; } \\
 { 0 , } & { \mathrm { o t h e r w i s e } , } \end{array} \right.
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
s _ { k } ( y _ { i } , \mathbf { x } , i ) = { \left\{ \begin{array} { l l } { 1 , } & { { \mathrm { i f ~ } } y _ { i } = [ V ] { \mathrm { ~ a n d ~ } } x _ { i } = { \mathrm { ~ } } ^ { \mathrm { c } } { \mathrm { k n o c k } } ^ { \mathrm { \prime } } ; } \\
 { 0 , } & { { \mathrm { o t h e r w i s e , } } } \end{array} \right. }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { y } \mid \mathbf { x } ) = \frac { 1 } { Z } \exp \left( \sum _ { j } \sum _ { i = 1 } ^ { n - 1 } \lambda _ { j } t _ { j } ( y _ { i + 1 } , y _ { i } , \mathbf { x } , i ) + \sum _ { k } \sum _ { i = 1 } ^ { n } \mu _ { k } s _ { k } ( y _ { i } , \mathbf { x } , i ) \right) \ ,\tag{14.11}
$$

与马尔可夫随机场定义联合概率的方式类似，条件随机场使用势函数和图结构上的团来定义条件概率 $P ( \mathbf { y } \mid \mathbf { x } )$ . 给定观测序列 $\mathbf { x } ,$ 图14.6所示的链式条件随机场主要包含两种关于标记变量的团，即单个标记变量 $\{ y _ { i } \}$ 以及相邻的标记变量 $\{ y _ { i - 1 } , y _ { i } \}$ .选择合适的势函数，即可得到形如式(14.2)的条件概率定义.在条件随机场中，通过选用指数势函数并引入特征函数(feature function)，条件概率被定义为

$$
P ( \mathbf { y } \mid \mathbf { x } ) = \frac { 1 } { Z } \exp \left( \sum _ { j } \sum _ { i = 1 } ^ { n - 1 } \lambda _ { j } t _ { j } ( y _ { i + 1 } , y _ { i } , \mathbf { x } , i ) + \sum _ { k } \sum _ { i = 1 } ^ { n } \mu _ { k } s _ { k } ( y _ { i } , \mathbf { x } , i ) \right) \ ,\tag{14.

\mathbf { x } , i ) \right) \ ,\tag{14.11}
$$

其中 $t _ { j } ( y _ { i + 1 } , y _ { i } , \mathbf { x } , i )$ 是定义在观测序列的两个相邻标记位置上的转移特征函数(transition feature function)，用于刻画相邻标记变量之间的相关关系以及观测序列对它们的影响， $s _ { k } ( y _ { i } , \mathbf { x } , i )$ 是定义在观测序列的标记位置i上的状态特征函数(status feature function),用于刻画观测序列对标记变量的影响， $\lambda _ { j }$ 和 $\mu _ { k }$ 为参数，Z为规范化因子，用于确保式(14.11)是正确定义的概率.

11)是正确定义的概率.

显然，要使用条件随机场，还需定义合适的特征函数.特征函数通常是实值函数，以刻画数据的一些很可能成立或期望成立的经验特性.以图14.5(a)的词性标注任务为例，若采用转移特征函数

$$
t _ { j } ( y _ { i + 1 } , y _ { i } , \mathbf { x } , i ) = \left\{ \begin{array} { l l } { 1 , } & { \mathrm { i f ~ } y _ { i + 1 } = [ P ] , y _ { i } = [ V ] \mathrm { ~ a n d ~ } x _ { i } = \mathrm { u n o c k ^ { \prime } } ; } \\
 { 0 , } & { \mathrm { o t h e r w i s e } , } \end{array} \right.

$$

则表示第i个观测值 $x _ { i }$ 为单词 $^ { 6 6 } \mathrm { k n o c k } ^ { 3 3 }$ 时，相应的标记 $y _ { i }$ 和 $y _ { i + 1 }$ 很可能分别为[V]和 $[ P ]$ .若采用状态特征函数

$$
s _ { k } ( y _ { i } , \mathbf { x } , i ) = { \left\{ \begin{array} { l l } { 1 , } & { { \mathrm { i f ~ } } y _ { i } = [ V ] { \mathrm { ~ a n d ~ } } x _ { i } = { \mathrm { ~ } } ^ { \mathrm { c } } { \mathrm { k n o c k } } ^ { \mathrm { \prime } } ; } \\
 { 0 , } & { { \mathrm { o t h e r w i s e , } } } \end{array} \right. }
$$

则表示观测值 $x _ { i }$ 为单词“knock”时，它所对应的标记很可能为[V].

$$

则表示观测值 $x _ { i }$ 为单词“knock”时，它所对应的标记很可能为[V].

对比式(14.11)和(14.2)可看出，条件随机场和马尔可夫随机场均使用团上的势函数定义概率，两者在形式上没有显著区别；但条件随机场处理的是条件概率，而马尔可夫随机场处理的是联合概率.

---

## 第 344 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { x } _ { F } \mid \mathbf { x } _ { E } ) = \frac { P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) } { P ( \mathbf { x } _ { E } ) } = \frac { P ( \mathbf { x } _ { E } , \dot { \mathbf { x } _ { F } } ) } { \sum _ { \mathbf { x } _ { F } } P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) } \ ,\tag{14.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { x } _ { E } ) = \sum _ { \mathbf { x } _ { F } } P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) \ .\tag{14.13}
$$

14.4学习与推断

基于概率图模型定义的联合概率分布，我们能对目标变量的边际分布(marginal distribution)或以某些可观测变量为条件的条件分布进行推断. 条件分布我们已经接触过很多，例如在隐马尔可夫模型中要估算观测序列x在给定参数λ下的条件概率分布.边际分布则是指对无关变量求和或积分后得到结果，例如在马尔可夫网中，变量的联合分布被表示成极大团的势函数乘积，于是，给定参数Θ求解某个变量x的分布，就变成对联合分布中其他无关变量进行积分的过程，这称为“边际化”(marginalization).

贝叶斯学派认为未知参数与其他变量一样，都是随机变量，因此参数估计和变量推断能统一在推断框架下进行. 但频率主义学派对此并不认同.

但频率主义学派对此并不认同.

对概率图模型，还需确定具体分布的参数，这称为参数估计或参数学习问题，通常使用极大似然估计或最大后验概率估计求解.但若将参数视为待推测的变量，则参数估计过程和推断十分相似，可以“吸收”到推断问题中．因此下面我们只讨论概率图模型的推断方法.

具体来说，假设图模型所对应的变量集 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ 能分为 $\mathbf { x } _ { E }$ 和$\mathbf { x } _ { F }$ 两个不相交的变量集，推断问题的目标就是计算边际概率 $P ( { \bf x } _ { F } )$ 或条件概率 $P ( \mathbf { x } _ { F } \mid \mathbf { x } _ { E } )$ .由条件概率定义有

$$
P ( \mathbf { x } _ { F } \mid \mathbf { x } _ { E } ) = \frac { P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) } { P ( \mathbf { x } _ { E } ) } = \frac { P ( \mathbf { x } _ { E } ,

\mathbf { x } _ { F } ) } { P ( \mathbf { x } _ { E } ) } = \frac { P ( \mathbf { x } _ { E } , \dot { \mathbf { x } _ { F } } ) } { \sum _ { \mathbf { x } _ { F } } P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) } \ ,\tag{14.12}
$$

其中联合概率 $P ( { \bf x } _ { E } , { \bf x } _ { F } )$ 可基于概率图模型获得，因此，推断问题的关键就是如何高效地计算边际分布，即

$$
P ( \mathbf { x } _ { E } ) = \sum _ { \mathbf { x } _ { F } } P ( \mathbf { x } _ { E } , \mathbf { x } _ { F } ) \ .\tag{14.13}
$$

概率图模型的推断方法大致可分为两类.第一类是精确推断方法，希望能计算出目标变量的边际分布或条件分布的精确值;遗憾的是，一般情形下，此类算法的计算复杂度随着极大团规模的增长呈指数增长，适用范围有限.

第二类是近似推断方法，希望在较低的时间复杂度下获得原问题的近似解;此类方法在现实任务中更常用．本节介绍两种代表性的精确推断方法，下一节介绍近似推断方法.

14.4.1 变量消去

精确推断的实质是一类动态规划算法，它利用图模型所描述的条件独立性来削减计算目标概率值所需的计算量.变量消去法是最直观的精确推断算法

---

## 第 345 页

[Source visual] 机器学习 周志华.pdf: 图14.7 变量消去法及其对应的消息传递过程
Context: 假定推断目标是计算边际概率 $P ( x _ { 5 } )$ ．显然，为了完成此目标，只需通过加法消去变量 $\{ x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } \}$ ，即

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 4 } } \sum _ { x _ { 3 } } \sum _ { x _ { 2 } } \sum _ { x _ { 1 } } P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) } } \\
 { { \displaystyle \quad = \sum _ { x _ { 4 } } \sum _ { x _ { 3 } } \sum _ { x _ { 2 } } \sum _ { x _ { 1 } } P ( x _ { 1 } ) P ( x _ { 2 } \mid x _ { 1 } ) P ( x _ { 3 } \mid x _ { 2 } ) P ( x _ { 4 } \mid x _ { 3 } ) P ( x _ { 5 } \mid x _ { 3 } ) . } } \end{array}\tag{14.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) } } \\ { { ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) } } \\ { { ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) m _ { 4 3 } ( x _ { 3 } ) } } \\ { { ~ = m _ { 3 5 } ( x _ { 5 } ) ~ . }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 我们先以图14.7(a)中的有向图模型为例来介绍其工作流程.

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) \sum _ { x _ { 2 } } P ( x _ { 3 } \mid x _ { 2 } ) \sum _ { x _ { 1 } } P ( x _ { 1 } ) P ( x _ { 2 } \mid x _ { 1 } ) } } \\ { { \displaystyle ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) \sum _ { x _ { 2 } } P ( x _ { 3 } \mid x _ { 2 } ) m _ { 1 2 } ( x _ { 2 } ) ~ , ~

[图像描述] part02_ce7716f91c259ee96549b238879c38ef35784f9fd87a41eab026f6d394add334.jpg

贝叶斯网络结构示意图：五个圆形节点 x1 至 x5，x1 指向 x2、x2 指向 x3，x3 再分别指向 x4 与 x5，箭头表示变量间的依赖关系；图下方标注「(a) 贝叶斯网络结构」。

也是构建其他精确推断算法的基础.

我们先以图14.7(a)中的有向图模型为例来介绍其工作流程.



图14.7 变量消去法及其对应的消息传递过程

假定推断目标是计算边际概率 $P ( x _ { 5 } )$ ．显然，为了完成此目标，只需通过加法消去变量 $\{ x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } \}$ ，即

基于有向图模型所描述的条件独立性.

$$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 4 } } \sum _ { x _ { 3 } } \sum _ { x _ { 2 } } \sum _ { x _ { 1 } } P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) } } \\
 { { \displaystyle \quad = \sum _ { x _ { 4 } } \sum _ { x _ { 3 } } \sum _ { x _ { 2 } } \sum _ { x _ { 1 } } P ( x _ { 1 } ) P ( x _ { 2 } \mid x _ { 1 } ) P ( x _ { 3 } \mid x _ { 2 } ) P ( x _ { 4 } \mid x _ { 3 } ) P ( x _ { 5 } \mid x _ { 3 } ) . }

} \end{array}\tag{14.14}
$$

不难发现，若采用 $\{ x _ { 1 } , x _ { 2 } , x _ { 4 } , x _ { 3 } \}$ 的顺序计算加法，则有

$$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) \sum _ { x _ { 2 } } P ( x _ { 3 } \mid x _ { 2 } ) \sum _ { x _ { 1 } } P ( x _ { 1 } ) P ( x _ { 2 } \mid x _ { 1 } ) } } \\
 { { \displaystyle ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) \sum _ { x _ { 2 } } P ( x _ { 3 } \mid x _ { 2 } ) m _ { 1 2 } ( x _ { 2 } ) ~ , ~ ( 1 4 . } } \end{array}\tag{15}
$$

其中 $m _ { i j } ( x _ { j } )$ 是求加过程的中间结果，下标i表示此项是对 $x _ { i }$

$m _ { i j } ( x _ { j } )$ 是求加过程的中间结果，下标i表示此项是对 $x _ { i }$ 求加的结果，下标 $j$ 表示此项中剩下的其他变量．显然， $m _ { i j } ( x _ { j } )$ 是关于 $x _ { j }$ 的函数．不断执行此过程可得

$$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) } } \\
 { { ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 3 } ) } } \\
 { { ~ = \sum _ { x _ { 3 } } P ( x _ { 5 } \mid x _ { 3 } ) m _ { 2 3 } ( x _ { 3 } ) m _ { 4 3 } ( x _ { 3 } ) } } \\
 { { ~ = m _ { 3 5 } ( x _ { 5 } ) ~ . }

x _ { 3 } ) m _ { 4 3 } ( x _ { 3 } ) } } \\
 { { ~ = m _ { 3 5 } ( x _ { 5 } ) ~ . } } \end{array}\tag{14.16}
$$

---

## 第 346 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) = \frac { 1 } { Z } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) \psi _ { 3 4 } ( x _ { 3 } , x _ { 4 } ) \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \ ,\tag{14.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \frac { 1 } { Z } \sum _ { x _ { 3 } } \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \sum _ { x 4 } \psi _ { 3 4 } ( x _ { 3 } , x _ { 4 } ) \sum _ { x _ { 2 } } \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) \sum _ { x _ { 1 } } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \sum _ { x _ { 2 } } \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) } } \\ { { \displaystyle ~ = \frac { 1 } { Z } \sum _ { x _ { 3 } } \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \sum _ { x

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
m _ { i j } ( x _ { j } ) = \sum _ { x _ { i } } \psi ( x _ { i } , x _ { j } ) \prod _ { k \in n ( i ) \backslash j } m _ { k i } ( x _ { i } )\tag{14.19}
$$

·显然，最后的 $m _ { 3 5 } ( x _ { 5 } )$ 是关于 $x _ { 5 }$ 的函数，仅与变量 $x _ { 5 }$ 的取值有关.

事实上，上述方法对无向图模型同样适用．不妨忽略图 $\mathbf { 1 4 . 7 ( a ) }$ 中的箭头，将其看作一个无向图模型，有

$$
P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) = \frac { 1 } { Z } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) \psi _ { 3 4 } ( x _ { 3 } , x _ { 4 } ) \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \ ,\tag{14.17}
$$

其中Z为规范化因子．边际分布 $P ( x _ { 5 } )$ 可这样计算:

$$
\begin{array} { l } { { \displaystyle P ( x _ { 5 } ) = \frac { 1 } { Z } \sum _ { x _ { 3 } } \psi _ { 3 5 } ( x _ { 3 } ,

x _ { 5 } ) \sum _ { x 4 } \psi _ { 3 4 } ( x _ { 3 } , x _ { 4 } ) \sum _ { x _ { 2 } } \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) \sum _ { x _ { 1 } } \psi _ { 1 2 } ( x _ { 1 } , x _ { 2 } ) \sum _ { x _ { 2 } } \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) } } \\
 { { \displaystyle ~ = \frac { 1 } { Z } \sum _ { x _ { 3 } } \psi _ { 3 5 } ( x _ { 3 } , x _ { 5 } ) \sum _ { x _ { 4 } } \psi _ { 3 4 } ( x _ { 3 } , x _ { 4 } ) \sum _ { x _ { 2 } } \psi _ { 2 3 } ( x _ { 2 } , x _ { 3 } ) m _ { 1 2 } ( x _ { 2 } ) } } \\
 { { \displaystyle ~ = ~ \cdots ~ } } \\
 { { \displaystyle ~ = \frac { 1 } { Z } m _ { 3 5 } ( x _ { 5 } ) ~ . }

} } \end{array} ~ .\tag{18}
$$

显然，通过利用乘法对加法的分配律，变量消去法把多个变量的积的求和问题，转化为对部分变量交替进行求积与求和的问题.这种转化使得每次的求和与求积运算限制在局部，仅与部分变量有关，从而简化了计算

变量消去法有一个明显的缺点：若需计算多个边际分布，重复使用变量消去法将会造成大量的冗余计算. 例如在图14.7(a)的贝叶斯网上，假定在计算 $P ( x _ { 5 } )$ 之外还希望计算 $P ( x _ { 4 } )$ ，若采用 $\{ x _ { 1 } , x _ { 2 } , x _ { 5 } , x _ { 3 } \}$ 的顺序，则 $m _ { 1 2 } ( x _ { 2 } )$ 和$m _ { 2 3 } ( x _ { 3 } )$ 的计算是重复的.

14.4.2 信念传播

亦称 Sum-Product 算法.

14.4.2 信念传播

亦称 Sum-Product 算法.

信念传播(Belief Propagation)算法将变量消去法中的求和操作看作一个消息传递过程，较好地解决了求解多个边际分布时的重复计算问题.具体来说，变量消去法通过求和操作

$$
m _ { i j } ( x _ { j } ) = \sum _ { x _ { i } } \psi ( x _ { i } , x _ { j } ) \prod _ { k \in n ( i ) \backslash j } m _ { k i } ( x _ { i } )\tag{14.19}
$$

消去变量 $x _ { i } ,$ 其中 $n ( i )$ 表示结点 $x _ { i }$ 的邻接结点．在信念传播算法中，这个操作被看作从 $x _ { i }$ 向 $x _ { j }$ 传递了一个消息 $m _ { i j } ( x _ { j } )$ .这样，式(14.15)和(14.16)所描述的变量消去过程就能描述为图14.7(b)所示的消息传递过程.不难发现，每次消息传递操作仅与变量 $x _ { i }$ 及其邻接结点直接相关，换言之，消息传递相关的计算被

---

## 第 347 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { i } ) \propto \prod _ { k \in n ( i ) } m _ { k i } ( x _ { i } ) \ .\tag{14.20}
$$

[Source visual] 机器学习 周志华.pdf: (a) 消息传向根结点
Context: 例如在图 $\phantom { - } 1 4 . 7 ( \mathrm { a } )$ 中，令 $x _ { 1 }$ 为根结点，则 $x _ { 4 }$ 和 $x _ { 5 }$ 为叶结点. 以上两步消息传递的过程如图14.8所示.此时图的每条边上都有方向不同的两条消息，基于这些消息和式(14.20)即可获得所有变量的边际概率.

[Source visual] 机器学习 周志华.pdf: 图 14.8 信念传播算法图示
Context: 14.5 近似推断

限制在图的局部进行.

在信念传播算法中，一个结点仅在接收到来自其他所有结点的消息后才能向另一个结点发送消息，且结点的边际分布正比于它所接收的消息的乘积，即

$$
P ( x _ { i } ) \propto \prod _ { k \in n ( i ) } m _ { k i } ( x _ { i } ) \ .\tag{14.20}
$$

例如在图 14.7(b) 中，结点 $x _ { 3 }$ 要向 $\scriptstyle { \boldsymbol { \mathscr { x } } } _ { 5 }$ 发送消息，必须事先收到来自结点 $x _ { 2 }$ 和$x _ { 4 }$ 的消息，且传递到 $\scriptstyle x _ { 5 }$ 的消息 $m _ { 3 5 } ( x _ { 5 } )$ 恰为概率 $P ( x _ { 5 } )$

若图结构中没有环，则信念传播算法经过两个步骤即可完成所有消息传递，进而能计算所有变量上的边际分布：

● 指定一个根结点，从所有叶结点开始向根结点传递消息，直到根结点收到所有邻接结点的消息;

● 从根结点开始向叶结点传递消息，直到所有叶结点均收到消息.

例如在图 $\phantom { - } 1 4 . 7 ( \mathrm { a } )$ 中，令 $x _ { 1 }$ 为根结点，则 $x _ { 4 }$ 和 $x _ { 5 }$ 为叶结点. 以上两步消息传递的过程如图14.8所示.此时图的每条边上都有方向不同的两条消息，基于这些消息和式(14.20)即可获得所有变量的边际概率.

(a) 消息传向根结点

图 14.8 信念传播算法图示

14.5 近似推断

精确推断方法通常需要很大的计算开销，因此在现实应用中近似推断方法更为常用. 近似推断方法大致可分为两大类: 第一类是采样(sampling)，通过使用随机化方法完成近似;第二类是使用确定性近似完成近似推断，典型代表为变分推断(variational inference).

14.5.1 MCMC采样

在很多任务中，我们关心某些概率分布并非因为对这些概率分布本身感兴趣，而是要基于它们计算某些期望，并且还可能进一步基于这些期望做出决策例如对图 $1 4 .

7 ( \mathrm { a } )$ 的贝叶斯网，进行推断的目的可能是为了计算变量 $x _ { 5 }$ 的期望.若直接计算或逼近这个期望比推断概率分布更容易，则直接操作无疑将使推断问题的求解更为高效

---

## 第 348 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } _ { p } [ f ] = \int f ( x ) p ( x ) d x ~ ,\tag{14.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( A ) = \int _ { A } p ( x ) d x \ .\tag{14.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\tilde { p } ( f ) = \frac { 1 } { N } \sum _ { i = 1 } ^ { N } f ( \mathbf { x } _ { i } ) \ .\tag{14.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( f ) = \mathbb { E } _ { p } \left[ f ( X ) \right] = \int _ { x } f ( x ) p ( x ) d x \ .\tag{14.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { f } = \frac { 1 } { N } \sum _ { i = 1 } ^ { N } f ( x _ { i } ) \mathrm { ~ , ~ }\tag{14.22}
$$

采样法正是基于这个思路.具体来说，假定我们的目标是计算函数 $f ( x )$ 在概率密度函数 $p ( x )$ 下的期望

若x是离散变量，则把积分换做求和即可.

$$
\mathbb { E } _ { p } [ f ] = \int f ( x ) p ( x ) d x ~ ,\tag{14.21}
$$

或 $p ( x )$ 的相关分布.

则可根据 $p ( x )$ 抽取一组样本 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ ，然后计算 $f ( x )$ 在这些样本上的均值

$$
\hat { f } = \frac { 1 } { N } \sum _ { i = 1 } ^ { N } f ( x _ { i } ) \mathrm { ~ , ~ }\tag{14.22}
$$

以此来近似目标期望 $\mathbb { E } [ f ]$ .若样本 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ 独立，基于大数定律，这种通过大量采样的办法就能获得较高的近似精度.问题的关键是如何采样．对概率图模型来说，就是如何高效地基于图模型所描述的概率分布来获取样本.

概率图模型中最常用的采样技术是马尔可夫链蒙特卡罗(Markov ChainMonte Carlo, 简称 MCMC)方法.

给定连续变量 $x \in X$ 的概率密度函数 $p ( x )$ x在区间 A 中的概率可计算为

$$
P ( A ) = \int _ { A } p ( x ) d x \ .\tag{14.23}
$$

若有函数 $f : X \mapsto \mathbb { R } ,$ 则可计算 $f ( x )$ 的期望

$$
p ( f ) = \mathbb { E } _ { p } \left[ f ( X ) \right] = \int _ { x } f ( x ) p ( x ) d x \ .\tag{14.24}
$$

若 $_ x$ 不是单变量而是一个高维多元变量 $\mathbf { x } ,$ 且服从一个非常复杂的分布，则对式(14.24)求积分通常很困难. 为此， MCMC 先构造出服从 $p$ 分布的独立同分布随机变量 $\mathbf { x } _ { 1 } , \mathbf { x } _ { 2 } , \ldots , \mathbf { x } _ { N }$ ，再得到式(14.24)的无偏估计

$$
\tilde { p } ( f ) = \frac { 1 } { N } \sum _ { i = 1 } ^ { N } f ( \mathbf { x } _ { i } ) \ .\tag{14.

\tag{14.25}
$$

然而，若概率密度函数 $p ( \mathbf { x } )$ 很复杂，则构造服从 $p$ 分布的独立同分布样本也很困难.MCMC方法的关键就在于通过构造“平稳分布为p的马尔可夫链”来产生样本:若马尔可夫链运行时间足够长(即收敛到平稳状态)，则此时产出的样本x近似服从于分布 $p$ .如何判断马尔可夫链到达平稳状态呢？假定平稳马尔可夫链T的状态转移概率(即从状态x转移到状态 $\mathbf { x } ^ { \prime }$ 的概率)为 $T ( \mathbf { x } ^ { \prime } \mid \mathbf { x } )$ t时刻状态的分布为 $p ( \mathbf { x } ^ { t } )$ ，则若在某个时刻马尔可夫链满足平稳条件

---

## 第 349 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \mathbf { x } ^ { t } ) T ( \mathbf { x } ^ { t - 1 } \mid \mathbf { x } ^ { t } ) = p ( \mathbf { x } ^ { t - 1 } ) T ( \mathbf { x } ^ { t } \mid \mathbf { x } ^ { t - 1 } ) ,\tag{14.26}
$$

$$
p ( \mathbf { x } ^ { t } ) T ( \mathbf { x } ^ { t - 1 } \mid \mathbf { x } ^ { t } ) = p ( \mathbf { x } ^ { t - 1 } ) T ( \mathbf { x } ^ { t } \mid \mathbf { x } ^ { t - 1 } ) ,\tag{14.26}
$$

则 $p ( \mathbf { x } )$ 是该马尔可夫链的平稳分布，且马尔可夫链在满足该条件时已收敛到平稳状态.

也就是说，MCMC方法先设法构造一条马尔可夫链，使其收敛至平稳分布恰为待估计参数的后验分布，然后通过这条马尔可夫链来产生符合后验分布的样本，并基于这些样本来进行估计.这里马尔可夫链转移概率的构造至关重要不同的构造方法将产生不同的MCMC算法

Metropolis-Hastings 算法是由 N. Metropolis 等人1953 年提出 [Metropoliset al., 1953]， 此后 W. K.Hastings 将其推广到一般形式[Hastings，1970]，因此而得名.

Metropolis-Hastings (简称 MH) 算法是 MCMC 的重要代表.

Metropolis-Hastings (简称 MH) 算法是 MCMC 的重要代表. 它基于“拒绝采样”(reject sampling) 来逼近平稳分布 $p .$ 如图14.9所示，算法每次根据上一轮采样结果 $\mathbf { x } ^ { t - 1 }$ 来采样获得候选状态样本 $\mathbf { x } ^ { * }$ ，但这个候选样本会以一定的概率被“拒绝”掉.假定从状态 $\mathbf { x } ^ { t - 1 }$ 到状态 $\mathbf { x } ^ { * }$ 的转移概率为 $Q ( \mathbf { x } ^ { * }$ \_$\mathbf { x } ^ { t - 1 } ) A ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } )$ ，其中 $Q ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } )$ 是用户给定的先验概率， $A ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } )$ 是$\mathbf { x } ^ { * }$ 被接受的概率.

若 $\mathbf { x } ^ { * }$ 最终收敛到平稳状态，则根据式(14.26)有

(14.27)

重复足够多次以达到平稳分布.

根据式(14.28).



实践中常会丢弃前面若布后产生的才是希望得图 14.9 Metropolis-Hastings 算法

---

## 第 350 页

[Source visual] 机器学习 周志华.pdf: (a) 普通变量关系图
Context: 在学习变分推断之前，我们先介绍概率图模型一种简洁的表示方法—盘式记法(plate notation) [Buntine，1994].图 14.10 给出了一个简单的例子.图 14.10(a)表示 N 个变量 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ 均依赖于其他变量z. 在图14.10(b)中，相互独立的、由相同机制生成的多个变量被放在一个方框(盘)内，并在方框中标出类似变量重复出现的个数 $N ;$ 方框可以嵌套．通常用阴影标注出已知的、能观察到的变量，如图14.10中的变量x.在很多学习任务中，对属性变量使用盘式记法将使得图表示非常简洁.

[Source visual] 机器学习 周志华.pdf: (b) 盘式记法 图 14.10 盘式记法的例示
Context: 334

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\overset { \cdot } { A } ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } ) = \operatorname* { m i n } \left( 1 , \frac { p ( \mathbf { x } ^ { * } ) Q ( \mathbf { x } ^ { t - 1 } \mid \mathbf { x } ^ { * } ) } { p ( \mathbf { x } ^ { t - 1 } ) Q ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } ) } \right) .\tag{14.28}
$$

于是，为了达到平稳状态，只需将接受率设置为

$$
\overset { \cdot } { A } ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } ) = \operatorname* { m i n } \left( 1 , \frac { p ( \mathbf { x } ^ { * } ) Q ( \mathbf { x } ^ { t - 1 } \mid \mathbf { x } ^ { * } ) } { p ( \mathbf { x } ^ { t - 1 } ) Q ( \mathbf { x } ^ { * } \mid \mathbf { x } ^ { t - 1 } ) } \right) .\tag{14.28}
$$

参见7.5.3节.

吉布斯采样(Gibbs sampling)有时被视为 MH 算法的特例，它也使用马尔可夫链获取样本，而该马尔可夫链的平稳分布也是采样的目标分布 $p ( \mathbf { x } )$ .具体来说，假定 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ ，目标分布为 $p ( \mathbf { x } )$ ，在初始化x的取值后，通过循环执行以下步骤来完成采样:

(1)随机或以某个次序选取某变量 $x _ { i } ;$

(2) 根据 x 中除 $x _ { i }$ 外的变量的现有取值，计算条件概率 $p ( x _ { i } \mid \mathbf { x } _ { \bar { i } } )$ ，其中$\mathbf { x } _ { \bar { i } } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { i - 1 } , x _ { i + 1 } , \ldots , x _ { N } \}$ i

(3) 根据 $p ( x _ { i } \mid \mathbf { x } _ { \bar { i } } )$ 对变量 $\scriptstyle x _ { i }$ 采样，用采样值代替原值.

14.5.2 变分推断

变分推断通过使用已知简单分布来逼近需推断的复杂分布，并通过限制近似分布的类型，从而得到一种局部最优、但具有确定解的近似后验分布.

在学习变分推断之前，我们先介绍概率图模型一种简洁的表示方法—盘式记法(plate notation) [Buntine，1994].图 14.10 给出了一个简单的例子.图 14.10(a)表示 N 个变量 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ 均依赖于其他变量z. 在图14.10(b)中，相互独立的、由相同机制生成的多个变量被放在一个方框(盘)内，并在方框中标出类似变量重复出现的个数 $N ;$ 方框可以嵌套．通常用阴影标注出已知的、能观察到的变量，如图14.10中的变量x.在很多学习任务中，对属性变量使用盘式记法将使得图表示非常简洁.

(a) 普通变量关系图

(b) 盘式记法
图 14.10 盘式记法的例示
