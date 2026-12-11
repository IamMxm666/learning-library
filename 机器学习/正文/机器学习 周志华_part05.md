# 机器学习 周志华

> 来源文件：`机器学习 周志华.pdf` ｜ 索引版本：version-2 ｜ 第 5/5 部分

---

## 第 351 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \mathbf { x } \mid \Theta ) = \prod _ { i = 1 } ^ { N } \sum _ { \mathbf { z } } p ( x _ { i } , \mathbf { z } \mid \Theta ) ,\tag{14.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { K L } ( q \parallel p ) = - \int q ( \mathbf { z } ) \ln \frac { p ( \mathbf { z } \mid \mathbf { x } ) } { q ( \mathbf { z } ) } \mathrm { d } \mathbf { z } ~ .\tag{14.34}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ln p ( \mathbf { x } \mid \Theta ) = \sum _ { i = 1 } ^ { N } \ln \left\{ \sum _ { \mathbf { z } } p ( x _ { i } , \mathbf { z } \mid \Theta ) \right\} ,\tag{14.30}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathcal { L } ( q ) = \int q ( \mathbf { z } ) \ln \left\{ \frac { p ( \mathbf { x } , \mathbf { z } ) } { q ( \mathbf { z } ) } \right\} \mathrm { d } \mathbf { z } \ ,\tag{14.33}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l r } {  { \Theta ^ { t + 1 } = \arg \operatorname* { m a x } _ { \Theta } \mathcal { Q } ( \boldsymbol { \Theta } ; \boldsymbol { \Theta } ^ { t } ) } } \\
 & { } & { = \arg \operatorname* { m a x } _ { \mathbf { \Theta } _ { \mathbf { z } } } \sum _ { p ( \mathbf { z } \mid \mathbf { x } , \boldsymbol { \Theta } ^ { t } ) \ln p ( \mathbf { x } , \mathbf { z } \mid \boldsymbol { \Theta } ) \ . } } \end{array}\tag{14.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ln p ( \mathbf { x } ) = \mathcal { L } ( q ) + \mathrm { K L } ( q \parallel p ) ,\tag{14.32}
$$

变分推断使用的近似分布需具有良好的数值性质，通常是基于连续型变量的概率密度函数来刻画的.

在图14.10(b)中，所有能观察到的变量x的联合分布的概率密度函数是

$$
p ( \mathbf { x } \mid \Theta ) = \prod _ { i = 1 } ^ { N } \sum _ { \mathbf { z } } p ( x _ { i } , \mathbf { z } \mid \Theta ) ,\tag{14.29}
$$

所对应的对数似然函数为

$$
\ln p ( \mathbf { x } \mid \Theta ) = \sum _ { i = 1 } ^ { N } \ln \left\{ \sum _ { \mathbf { z } } p ( x _ { i } , \mathbf { z } \mid \Theta ) \right\} ,\tag{14.30}
$$

其中 $\mathbf { x } = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { N } \}$ ，Θ 是 x 与 z 服从的分布参数.

一般来说，图14.10所对应的推断和学习任务主要是由观察到的变量x来估计隐变量z和分布参数变量 $\Theta ,$ 即求解 $p ( \mathbf { z } \mid \mathbf { x } , \Theta )$ 和Θ.

EM 算法参见 7.6 节.

概率模型的参数估计通常以最大化对数似然函数为手段.对式(14.30)可使用EM算法:在E步，根据t时刻的参数 $\Theta ^ { t }$ 对 $p ( \mathbf { z } \mid \mathbf { x } , \Theta ^ { t } )$ 进行推断，并计算联合似然函数 $p ( \mathbf { x } , \mathbf { z } \mid \Theta )$ ；在M步，基于E步的结果进行最大化寻优，即对关于变量 $\Theta$ 的函数 $\mathcal { Q } ( \Theta ; \Theta ^ { t } )$ 进行最大化从而求取

$$
\begin{array} { r l r } {  { \Theta ^ { t + 1 } = \arg \operatorname* { m a x } _ { \Theta } \mathcal { Q } ( \boldsymbol { \Theta } ; \boldsymbol { \Theta } ^ { t } ) } } \\
 & { } & { = \arg \operatorname* { m a x } _ { \mathbf { \Theta } _ { \mathbf { z } } } \sum _ { p ( \mathbf { z } \mid \mathbf { x } , \boldsymbol { \Theta } ^ { t } ) \ln p ( \mathbf { x } , \mathbf { z } \mid \boldsymbol { \Theta } ) \ . }

} \end{array}\tag{14.31}
$$

式(14.31)中的 $\mathcal { Q } ( \Theta ; \Theta ^ { t } )$ 实际上是对数联合似然函数 $\ln p ( \mathbf { x } , \mathbf { z } \mid \boldsymbol { \Theta } )$ 在分布$p ( \mathbf { z } \mid \mathbf { x } , \Theta ^ { t } )$ 下的期望，当分布 $p ( \mathbf { z } \mid \mathbf { x } , \Theta ^ { t } )$ 与变量z的真实后验分布相等时，$\mathcal { Q } ( \Theta ; \Theta ^ { t } )$ 近似于对数似然函数.于是，EM算法最终可获得稳定的参数 $\Theta ,$ 而隐变量z的分布也能通过该参数获得.

需注意的是， $p ( \mathbf { z } \mid \mathbf { x } , \Theta ^ { t } )$ 未必是隐变量z服从的真实分布，而只是一个近似分布.若将这个近似分布用 $q ( \mathbf { z } )$ 表示，则不难验证

$$
\ln p ( \mathbf { x } ) = \mathcal { L } ( q ) + \mathrm { K L } ( q \parallel p ) ,\tag{14.32}
$$

其中

$$
\mathcal { L } ( q ) = \int q ( \mathbf { z } ) \ln \left\{ \frac { p ( \mathbf { x } , \mathbf { z } ) } { q ( \mathbf { z } ) } \right\} \mathrm { d } \mathbf { z } \ ,\tag{14.33}
$$

KL 散度，参见附录 C.3.

$$
\mathrm { K L } ( q \parallel p ) = - \int q ( \mathbf { z } ) \ln \frac { p ( \mathbf { z } \mid \mathbf { x } ) } { q ( \mathbf { z } ) } \mathrm { d } \mathbf { z } ~ .\tag{14.34}
$$

---

## 第 352 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
q ( \mathbf { z } ) = \prod _ { i = 1 } ^ { M } q _ { i } ( \mathbf { z } _ { i } ) ,\tag{14.35}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ln \tilde { p } ( { \bf x } , { \bf z } _ { j } ) = \mathbb { E } _ { i \ne j } \left[ \ln p ( { \bf x } , { \bf z } ) \right] + \mathrm { c o n s t } \ ,\tag{14.37}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ln q _ { j } ^ { * } ( \mathbf { z } _ { j } ) = \mathbb { E } _ { i \neq j } \left[ \ln p ( \mathbf { x } , \mathbf { z } ) \right] + \mathrm { c o n s t } \ ,\tag{14.39}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
q _ { j } ^ { * } ( \mathbf { z } _ { j } ) = \frac { \exp { \left( \mathbb { E } _ { i \neq j } \left[ \ln p \left( \mathbf { x } , \mathbf { z } \right) \right] \right) } } { \int \exp { \left( \mathbb { E } _ { i \neq j } \left[ \ln p \left( \mathbf { x } , \mathbf { z } \right) \right] \right) } \mathrm { d } \mathbf { z } _ { j } } \ .\tag{14.40}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } _ { i \neq j } \left[ \ln p ( \mathbf { x } , \mathbf { z } ) \right] = \int \ln p ( \mathbf { x } , \mathbf { z } ) \prod _ { i \neq j } q _ { i } \mathrm { d } \mathbf { z } _ { i } ~ .\tag{14.38}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \mathcal { L } } ( q ) = \int \prod _ { i } q _ { i } \left\{ \ln p ( { \bf x } , { \bf z } ) - \sum _ { i } \ln q _ { i } \right\} \mathrm { d } { \bf z } } \ ~ } \\ { { \displaystyle ~ = \int q _ { j } \left\{ \int \ln p ( { \bf x } , { \bf z } ) \prod _ { i \neq j } q _ { i } \mathrm { d } { \bf z } _ { i } \right\} \mathrm { d } { \bf z } _ { j } - \int q _ { j } \ln q _ { j } \mathrm { d } { \bf z } _ { j } + \mathrm { c o n s t } } \ ~ } \\ { { \d

然而在现实任务中，E步对 $p ( \mathbf { z } \mid \mathbf { x } , \Theta ^ { t } )$ 的推断很可能因z模型复杂而难以进行，此时可借助变分推断.通常假设z服从分布

$$
q ( \mathbf { z } ) = \prod _ { i = 1 } ^ { M } q _ { i } ( \mathbf { z } _ { i } ) ,\tag{14.35}
$$

为简化表述，这里将$q _ { i } ( { \bf z } _ { i } )$ 简写为 qi.

即假设复杂的多变量z可拆解为一系列相互独立的多变量 $\mathbf { z } _ { i }$ 更重要的是，可以令 $q _ { i }$ 分布相对简单或有很好的结构，例如假设 $q _ { i }$ 为指数族(exponentialfamily)分布，此时有

const 是一个常数.

$$
\begin{array} { l } { { \displaystyle { \mathcal { L } } ( q ) = \int \prod _ { i } q _ { i } \left\{ \ln p ( { \bf x } ,

{ \bf z } ) - \sum _ { i } \ln q _ { i } \right\} \mathrm { d } { \bf z } } \ ~ } \\
 { { \displaystyle ~ = \int q _ { j } \left\{ \int \ln p ( { \bf x } , { \bf z } ) \prod _ { i \neq j } q _ { i } \mathrm { d } { \bf z } _ { i } \right\} \mathrm { d } { \bf z } _ { j } - \int q _ { j } \ln q _ { j } \mathrm { d } { \bf z } _ { j } + \mathrm { c o n s t } } \ ~ } \\
 { { \displaystyle ~ = \int q _ { j } \ln \tilde { p } ( { \bf x } , { \bf z } _ { j } ) \mathrm { d } { \bf z } _ { j } - \int q _ { j } \ln q _ { j } \mathrm { d } { \bf z } _ { j } + \mathrm { c o n s t } } , } \end{array}\tag{14.36}
$$

其中

$$
\ln \tilde { p } ( { \bf x } , { \bf z } _ { j } ) = \mathbb { E } _ { i \ne j } \left[ \ln p ( { \bf x } , { \bf z } ) \right] + \mathrm { c o n s t } \ ,\tag{14.

{ \bf z } ) \right] + \mathrm { c o n s t } \ ,\tag{14.37}
$$

$$
\mathbb { E } _ { i \neq j } \left[ \ln p ( \mathbf { x } , \mathbf { z } ) \right] = \int \ln p ( \mathbf { x } , \mathbf { z } ) \prod _ { i \neq j } q _ { i } \mathrm { d } \mathbf { z } _ { i } ~ .\tag{14.38}
$$

我们关心的是 $q _ { j } .$ ，因此可固定 $q _ { i \neq j }$ 再对 $\mathcal { L } ( q )$ 进行最大化，可发现式(14.36)等于 $- \mathrm { K L } \left( q _ { j } \parallel \tilde { p } ( \mathbf { x } , \mathbf { z } _ { j } ) \right)$ ，即当 $q _ { j } = \tilde { p } ( \mathbf x , \mathbf z _ { j } )$ 时 $\mathcal { L } ( q )$ 最大.

\mathbf z _ { j } )$ 时 $\mathcal { L } ( q )$ 最大. 于是可知变量子集 $\mathbf { z } _ { j }$ 所服从的最优分布 $q _ { j } ^ { * }$ 应满足

$$
\ln q _ { j } ^ { * } ( \mathbf { z } _ { j } ) = \mathbb { E } _ { i \neq j } \left[ \ln p ( \mathbf { x } , \mathbf { z } ) \right] + \mathrm { c o n s t } \ ,\tag{14.39}
$$

即

$$
q _ { j } ^ { * } ( \mathbf { z } _ { j } ) = \frac { \exp { \left( \mathbb { E } _ { i \neq j } \left[ \ln p \left( \mathbf { x } , \mathbf { z } \right) \right] \right) } } { \int \exp { \left( \mathbb { E } _ { i \neq j } \left[ \ln p \left( \mathbf { x } , \mathbf { z } \right) \right] \right) } \mathrm { d } \mathbf { z } _ { j } } \ .\tag{14.40}
$$

换言之，在式(14.35)这个假设下，变量子集 $\mathbf { z } _ { j }$ 最接近真实情形的分布由式(14.40)给出.

显然，基于式(14.35)的假设，通过恰当地分割独立变量子集 $\mathbf { z } _ { j }$ 并选择 $q _ { i }$ 服从的分布， $\mathbb { E } _ { i \neq j } \left[ \ln p ( \mathbf { x } , \mathbf { z } ) \right]$ 往往有闭式解，这使得基于式(14.40)能高效地对隐变量 z进行推断.事实上，由式(14.38)可看出，对变量 $\mathbf { z } _ { j }$ 分布 $q _ { j } ^ { * }$ 进行估计时融合了 $\mathbf { z } _ { j }$ 之外的其他 $\mathbf { z } _ { i \neq j }$ 的信息，这是通过联合似然函数1 $\scriptstyle \mathbf { n } p ( \mathbf { x } , \mathbf { z } )$ 在 $\mathbf { z } _ { j }$ 之外的隐变量分布上求期望得到的，因此亦称“平均场”(meanfield)方法.

---

## 第 353 页

在实践中使用变分法时，最重要的是考虑如何对隐变量进行拆解，以及假设各变量子集服从何种分布，在此基础上套用式(14.40)的结论再结合EM算法即可进行概率图模型的推断和参数估计．显然，若隐变量的拆解或变量子集的分布假设不当，将会导致变分法效率低、效果差.

14.6 话题模型

话题模型(topic model)是一族生成式有向图模型，主要用于处理离散型的数据(如文本集合)，在信息检索、自然语言处理等领域有广泛应用．隐狄利克雷分配模型(Latent Dirichlet Allocation,简称 LDA)是话题模型的典型代表.

我们先来了解一下话题模型中的几个概念:词(word)、文档(document)和话题(topic).具体来说，“词”是待处理数据的基本离散单元，例如在文本处理任务中，一个词就是一个英文单词或有独立意义的中文词．“文档”是待处理的数据对象，它由一组词组成，这些词在文档中是不计顺序的，例如一篇论文、一个网页都可看作一个文档；这样的表示方式称为“词袋”(bag-of-words).数据对象只要能用词袋描述，就可使用话题模型．“话题”表示一个概念，具体表示为一系列相关的词，以及它们在该概念下出现的概率.

形象地说，如图14.11所示，一个话题就像是一个箱子，里面装着在这个概念下出现概率较高的那些词．不妨假定数据集中一共包含K个话题和T篇文档，文档中的词来自一个包含N个词的词典． 我们用T个N维向量 $\mathbf { W } = \{ \pmb { w } _ { 1 } , \pmb { w } _ { 2 } , \dots , \pmb { w } _ { T } \}$ 表示数据集(即文档集合)，K个N维向量 $\beta _ { k }$ $( k = 1 , 2 , \ldots , K )$ 表示话题，其中 ${ \pmb w } _ { t } \in \mathbb { R } ^ { N }$ 的第 n 个分量 $w _ { t , n }$ 表示文档 t 中词n的词频， $\beta _ { k } \in \mathbb { R } ^ { N }$ 的第 $_ n$ 个分量 $\beta _ { k , n }$ 表示话题 k 中词 n 的词频.

通常需对词频做一些处理，例如去除“停用词表”中的词等.

通常需对词频做一些处理，例如去除“停用词表”中的词等.

在现实任务中可通过统计文档中出现的词来获得词频向量 ${ \pmb w } _ { i } \ ( i \ =$ $1 , 2 , \ldots , T )$ ，但通常并不知道这组文档谈论了哪些话题，也不知道每篇文档与哪些话题有关.LDA从生成式模型的角度来看待文档和话题.具体来说，LDA认为每篇文档包含多个话题，不妨用向量 $\Theta _ { t } \in \mathbb { R } ^ { K }$ 表示文档t中所包含的每个话题的比例， $\Theta _ { t , k }$ 即表示文档t中包含话题k的比例，进而通过下面的步骤由话题“生成”文档t:

(1) 根据参数为 α的狄利克雷分布随机采样一个话题分布 $\Theta _ { t } ;$

(2) 按如下步骤生成文档中的 N 个词：

mean 指期望，field 则是指分布.

例如若把图像中的小块看作“词”，则可将图像表示为词袋，于是话题模型也可用于图像数据.

例如若把图像中的小块看作“词”，则可将图像表示为词袋，于是话题模型也可用于图像数据.

狄利克雷分布参见附录 C.1.6.

---

## 第 354 页

[Source visual] 机器学习 周志华.pdf: 图 14.11 LDA 的文档生成过程示意图
Context: 狄利克雷分布参见附录 C.1.6. (a) 根据 $\Theta _ { t }$ 进行话题指派，得到文档t 中词n的话题 $z _ { t , n } ;$

[Source visual] 机器学习 周志华.pdf: 图 14.12 LDA 的盘式记法图
Context: 图14.12描述了LDA的变量关系，其中文档中的词频 $w _ { t , n }$ 是唯一的已观测变量，它依赖于对这个词进行的话题指派 $z _ { t , n } ,$ 以及话题所对应的词频 $\beta _ { k } ;$ 同时，话题指派 $z _ { t , n }$ 依赖于话题分布 $\Theta _ { t } , \Theta _ { t }$ 依赖于狄利克雷分布的参数 $\alpha ,$ 而话题词频则依赖于参数 $\eta$ 于是，LDA模型对应的概率分布为

图 14.11 LDA 的文档生成过程示意图

(a) 根据 $\Theta _ { t }$ 进行话题指派，得到文档t 中词n的话题 $z _ { t , n } ;$

(b) 根据指派的话题所对应的词频分布 $\beta _ { k }$ 随机采样生成词.

图14.11演示出根据以上步骤生成文档的过程. 显然，这样生成的文档自然地以不同比例包含多个话题(步骤1),文档中的每个词来自一个话题(步骤2b)，而这个话题是依据话题比例产生的(步骤2a).

图14.12描述了LDA的变量关系，其中文档中的词频 $w _ { t , n }$ 是唯一的已观测变量，它依赖于对这个词进行的话题指派 $z _ { t , n } ,$ 以及话题所对应的词频 $\beta _ { k } ;$ 同时，话题指派 $z _ { t , n }$ 依赖于话题分布 $\Theta _ { t } , \Theta _ { t }$ 依赖于狄利克雷分布的参数 $\alpha ,$ 而话题词频则依赖于参数 $\eta$

图 14.12 LDA 的盘式记法图

于是，LDA模型对应的概率分布为

---

## 第 355 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L L ( \alpha , \pmb { \eta } ) = \sum _ { t = 1 } ^ { T } \ln p ( \pmb { w } _ { t } \mid \pmb { \alpha } , \pmb { \eta } ) ~ .\tag{14.43}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle p ( \mathbf W , \mathbf z , \boldsymbol \beta , \boldsymbol \Theta \mid \alpha , \boldsymbol \eta ) = } \\
 { \displaystyle \qquad \prod _ { t = 1 } ^ { T } p ( \Theta _ { t } \mid \alpha ) \prod _ { i = 1 } ^ { K } p ( \beta _ { k } \mid \boldsymbol \eta ) \left( \prod _ { n = 1 } ^ { N } P ( w _ { t , n } \mid z _ { t , n } , \beta _ { k } ) P ( z _ { t , n } \mid \Theta _ { t } ) \right) , } \end{array}\tag{14.41}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \mathbf { z } , \beta , \Theta \mid \mathbf { W } , \alpha , \pmb { \eta } ) = \frac { p ( \mathbf { W } , \mathbf { z } , \beta , \Theta \mid \alpha , \pmb { \eta } ) } { p ( \mathbf { W } \mid \alpha , \pmb { \eta } ) } \ .\tag{14.44}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \boldsymbol { \Theta } _ { t } \mid \alpha ) = \frac { \Gamma ( \sum _ { k } \alpha _ { k } ) } { \prod _ { k } \Gamma ( \alpha _ { k } ) } \prod _ { k } \boldsymbol { \Theta } _ { t , k } ^ { \alpha _ { k } - 1 } ~ ,\tag{14.42}
$$

$$
\begin{array} { l } { \displaystyle p ( \mathbf W , \mathbf z , \boldsymbol \beta , \boldsymbol \Theta \mid \alpha , \boldsymbol \eta ) = } \\
 { \displaystyle \qquad \prod _ { t = 1 } ^ { T } p ( \Theta _ { t } \mid \alpha ) \prod _ { i = 1 } ^ { K } p ( \beta _ { k } \mid \boldsymbol \eta ) \left( \prod _ { n = 1 } ^ { N } P ( w _ { t , n } \mid z _ { t , n } , \beta _ { k } ) P ( z _ { t , n } \mid \Theta _ { t } ) \right) , } \end{array}\tag{14.41}
$$

其中 $p ( \Theta _ { t } \mid { \pmb { \alpha } } )$ 和 $p ( \beta _ { k } \mid \eta )$ 通常分别设置为以α和 $\pmb { \eta }$ 为参数的 K维和N维狄利克雷分布，例如

$$
p ( \boldsymbol { \Theta } _ { t } \mid \alpha ) = \frac { \Gamma ( \sum _ { k } \alpha _ { k } ) } { \prod _ { k } \Gamma ( \alpha _ { k } ) } \prod _ { k } \boldsymbol { \Theta } _ { t , k } ^ { \alpha _ { k } - 1 } ~ ,\tag{14.42}
$$

参见附录 C.1.5.

其中 $\Gamma ( \cdot )$ 是 Gamma 函数. 显然， α 和 η 是模型式(14.41) 中待确定的参数.

训练文档集对应的词频

给定训练数据 $\mathbf { W } = \{ w _ { 1 } , w _ { 2 } , \ldots , w _ { T } \}$ ，LDA的模型参数可通过极大似然法估计，即寻找 $\pmb { \alpha }$ 和 $\pmb { \eta }$ 以最大化对数似然

$$
L L ( \alpha , \pmb { \eta } ) = \sum _ { t = 1 } ^ { T } \ln p ( \pmb { w } _ { t } \mid \pmb { \alpha } , \pmb { \eta } ) ~ .\tag{14.43}
$$

但由于 $p ( \pmb { w } _ { t } \mid \pmb { \alpha } , \pmb { \eta } )$ 不易计算，式(14.43)难以直接求解，因此实践中常采用变分法来求取近似解.

若模型已知，即参数α和 $\pmb { \eta }$ 已确定，则根据词频 $w _ { t , n }$ 来推断文档集所对应的话题结构(即推断 $\Theta _ { t } , \beta _ { k }$ 和 $z _ { t , n } )$ 可通过求解

$$
p ( \mathbf { z } , \beta , \Theta \mid \mathbf { W } , \alpha , \pmb { \eta } ) = \frac { p ( \mathbf { W } , \mathbf { z } , \beta , \Theta \mid \alpha , \pmb { \eta } ) } { p ( \mathbf { W } \mid \alpha , \pmb { \eta } ) } \ .\tag{14.44}
$$

然而由于分母上的 $p ( \mathbf { W } \mid \alpha , \eta )$ 难以获取，式(14.44)难以直接求解，因此在实践中常采用吉布斯采样或变分法进行近似推断.

14.7 阅读材料

概率图模型方面已经有专门的书籍如 [Koller and Friedman, 2009].

[Pearl, 1982] 倡导了贝叶斯网的研究，[Pearl, 1988] 对这方面的早期研究工作进行了总结.

马尔可夫随机场由 [Geman and Geman, 1984] 提出. 现实应用中使用的模型经常是贝叶斯网与马尔可夫随机场的结合.隐马尔可夫模型及其在语音识别中的应用可参阅 [Rabiner, 1989]. 条件随机场由 [Lafferty et al.,2001] 提出，更多的内容可参阅 [Sutton and McCallum, 2012].

---

## 第 356 页

信念传播算法最早由[Pearl，1986] 作为精确推断技术提出，后来衍生出多种近似推断算法．对一般的带环图，信念传播算法需在初始化、消息传递等环节进行调整，由此形成了迭代信念传播算法(Loopy Belief Propagation)[Murphy et al., 1999]，但其理论性质尚不清楚，这方面的进展可参阅 [Mooijand Kappen, 2007; Weiss, 2000]. 有些带环图可先用“因子图”(factor graph)[Kschischang et al., 2001] 描述，再转化为因子树(factor tree) 进行信念传播. 对任意图结构的信念传播已有一些研究 [Lauritzen and Spiegelhalter, 1988]. 近来随着并行计算技术的发展，信念传播的并行加速实现受到关注，例如[Gonzalezet al., 2009] 提出 $\tau _ { \epsilon }$ 近似推断的概念并设计出多核并行信念传播算法，其时间开销随内核数的增加而线性降低.

概率图模型的建模和推断，尤其是变分推断在20世纪90年代中期逐步发展成熟，[Jordan，1998]对这个阶段的主要成果进行了总结．关于变分推断的更多内容可参阅 [Wainwright and Jordan, 2008].

图模型带来的一大好处是使得人们能直观、快速地针对具体任务定义模型. LDA [Blei et al., 2003] 是这方面的重要代表，由它产生了很多变体， 关于这方面的内容可参阅[Blei, 2012]. 概率图模型的一个发展方向是使得模型的结构能对数据有一定的自适应能力，即“非参数化”(non-parametric)方法，例如层次化狄利克雷过程模型 [Teh et al., 2006]、无限隐特征模型 [Ghahramani andGriffiths, 2006] 等.

话题模型包含了多种模型，其中有些并不采用贝叶斯学习方法，例如PLSA(概率隐语义分析)[Hofmann, 2001]，它是 LSA(隐语义分析)的概率扩展.

蒙特卡罗方法是二十世纪四十年代产生的一类基于概率统计理论、使用随机数来解决问题的数值计算方法，MCMC是马尔可夫链与蒙特卡罗方法的结合，最早由[Pearl, 1987]引入贝叶斯网推断.关于MCMC在概率推断中的应用可参阅 [Neal, 1993]，更多关于 MCMC 的内容可参阅 [Andrieu et al., 2003;Gilks et al., 1996].

“非参数化”指参数的数目无须事先指定，是贝叶斯学习方法的重要发展.贝叶斯学习参见 p.164.LSA 是 SVD 在文本数据上的变体.参见 p.266.

---

## 第 357 页

习题

14.1试用盘式记法表示条件随机场和朴素贝叶斯分类器.

14.2 试证明图模型中的局部马尔可夫性：给定某变量的邻接变量，则该变量条件独立于其他变量.

14.3试证明图模型中的成对马尔可夫性：给定其他所有变量，则两个非邻接变量条件独立.

14.4试述在马尔可夫随机场中为何仅需对极大团定义势函数.

14.5比较条件随机场和对率回归，试析其异同.

14.6 试证明变量消去法的计算复杂度随图模型中极大团规模的增长而呈 指数增长，但随结点数的增长未必呈指数增长.

14.7吉布斯采样可看作MH算法的特例，但吉布斯采样中未使用“拒绝采样”策略，试述这样做的好处.

14.8平均场是一种近似推断方法. 考虑式(14.32)，试析平均场方法求解的近似问题与原问题的差异，以及实践中如何选择变量服从的先验分布.

考虑式(14.32)，试析平均场方法求解的近似问题与原问题的差异，以及实践中如何选择变量服从的先验分布.

14.9\* 从网上下载或自己编程实现LDA，试分析金庸作品《天龙八部》中每十回的话题演变情况.

14.10\* 试设计一个无须事先指定话题数目的LDA改进算法.

---

## 第 358 页

参考文献

Andrieu, C., N. De Freitas, A. Doucet, and M. I. Jordan. (2003). "An introduction to MCMC for machine learning." Machine Learning, 50(1-2):5–43.
Blei, D. M. (2012). "Probabilisitic topic models." Communications of the ACM, 55(4):77–84.
Blei, D. M., A. Ng, and M. I. Jordan. (2003). "Latent Dirichlet allocation." Journal of Machine Learning Research, 3:993–1022.
Buntine, W. (1994). "Operations for learning with graphical models." Journal of Artificial Intelligence Research, 2:159–225.
Geman, S. and D. Geman. (1984). "Stochastic relaxation, Gibbs distributions, and the Bayesian restoration of images." IEEE Transactions on Pattern Analysis and Machine Intelligence, 6(6):721–741.
Ghahramani, Z. and T. L. Griffiths. (2006). "Infinite latent feature models and the Indian buffet process." In Advances in Neural Information Processing Systems 18 (NIPS) (Y. Weiss, B. Schölkopf, and J. C. Platt, eds.), 475–482, MIT Press, Cambridge, MA.
Gilks, W. R., S. Richardson, and D. J. Spiegelhalter. (1996). Markov Chain Monte Carlo in Practice. Chapman & Hall/CRC, Boca Raton, FL.
Gonzalez, J. E., Y. Low, and C. Guestrin.

(1996). Markov Chain Monte Carlo in Practice. Chapman & Hall/CRC, Boca Raton, FL.
Gonzalez, J. E., Y. Low, and C. Guestrin. (2009). "Residual splash for optimally parallelizing belief propagation." In Proceedings of the 12th International Conference on Artificial Intelligence and Statistics (AISTATS), 177-184, Clearwater Beach, FL.
Hastings, W. K. (1970). "Monte Carlo sampling methods using Markov chains and their applications." Biometrica, 57(1):97–109.
Hofmann, T. (2001). "Unsupervised learning by probabilistic latent semantic analysis."Machine Learning, 42(1):177–196.
Jordan, M. I., ed. (1998). Learning in Graphical Models. Kluwer, Dordrecht, The Netherlands.
Koller, D. and N. Friedman. (2009). Probabilistic Graphical Models: Principles and Techniques. MIT Press, Cambridge, MA.
Kschischang, F. R., B. J. Frey, and H.-A. Loeliger. (2001). "Factor graphs and the sum-product algorithm." IEEE Transactions on Information Theory, 47

---

## 第 359 页

(2):498–519.
Lafferty, J. D., A. McCallum, and F. C. N. Pereira. (2001). "Conditional random fields: Probabilistic models for segmenting and labeling sequence data." In Proceedings of the 18th International Conference on Machine Learning (ICML), 282–289, Williamstown, MA.
Lauritzen, S. L. and D. J. Spiegelhalter. (1988). "Local computations with probabilities on graphical structures and their application to expert systems." Journal of the Royal Statistical Society - Series B, 50(2):157–224.
Metropolis, N., A. W. Rosenbluth, M. N. Rosenbluth, A. H. Teller, and E. Teller. (1953). "Equations of state calculations by fast computing machines." Journal of Chemical Physics, 21(6):1087–1092.
Mooij, J. M. and H. J. Kappen. (2007). "Sufficient conditions for convergence of the sum-product algorithm." IEEE Transactions on Information Theory, 53(12):4422–4437.
Murphy, K. P., Y. Weiss, and M. I. Jordan. (1999). "Loopy belief propagation for approximate inference: An empirical study."In Proceedings of the 15th Conference on Uncertainty in Artificial Intelligence (UAI), 467-475, Stockholm, Sweden.
Neal, R. M. (1993). "Probabilistic inference using Markov chain Monte Carlo methods." Technical Report CRG-TR-93-1, Department of Computer Science, University of Toronto.
Pearl, .J. (1982).

"Probabilistic inference using Markov chain Monte Carlo methods." Technical Report CRG-TR-93-1, Department of Computer Science, University of Toronto.
Pearl, .J. (1982). "Asymptotic properties of minimax trees and game-searching procedures." In Proceedings of the 2nd National Conference on Artificial Intelligence (AAAI), Pittsburgh, PA.
Pearl, J. (1986). "Fusion, propagation and structuring in belief networks." Artificial Intelligence, 29(3):241–288.
Pearl, J. (1987). "Evidential reasoning using stochastic simulation of causal models."Artificial Intelligence, 32(2):245–258.
Pearl, J. (1988). Probabilistic Reasoning in Intelligent Systems: Networks of Plausible Inference. Morgan Kaufmann, San Francisco, CA.
Rabiner, L. R. (1989). “A tutorial on hidden Markov model and selected applications in speech recognition." Proceedings of the IEEE, 77(2):257–286.

---

## 第 360 页

Sutton, C. and A. McCallum. (2012). "An introduction to conditional random fields." Foundations and Trends in Machine Learning, 4(4):267–373.
Teh, Y. W., M. I. Jordan, M. J. Beal, and D. M. Blei. (2006). "Hierarchical Dirichlet processes." Journal of the American Statistical Association, 101 (476):1566–1581.
Wainwright, M. J. and M. I. Jordan. (2008). "Graphical models, exponential families, and variational inference." Foundations and Trends in Machine Learning, 1(1-2):1–305.
Weiss, Y. (2000). "Correctness ·of local probability propagation in graphical models with loops." Neural Computation, 12(1):1-41.

---

## 第 361 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 说起概率图模型，就必然要谈到犹太裔美国计算机科学家朱迪亚·珀尔(Judea Pearl，1936— ). 珀尔出生于特拉维夫，1960年他在以色列理工学院电子工程本科毕业后来到美国，在Rutgers大学和布鲁克林理工学院分别获得物理学硕士和电子工程博士学位. 1965年博士毕业后进入 RCA 研究实验室从事超导存储方面的工作，1970年到加州大学洛杉矶分校任教至今.

[图像描述] part03_dbd3454c927ecf3e9c4fb76f4d4b2d5533a9855c64a2d0a8a28f5df5fd119126.jpg

黑白男性半身肖像：人物戴眼镜、留胡须、头发略凌乱，面带微笑，穿深色上衣，浅色背景，照片四周有细黑边框。

休息一会儿

小故事：概率图模型奠基人朱迪亚·珀尔

说起概率图模型，就必然要谈到犹太裔美国计算机科学家朱迪亚·珀尔(Judea Pearl，1936— ). 珀尔出生于特拉维夫，1960年他在以色列理工学院电子工程本科毕业后来到美国，在Rutgers大学和布鲁克林理工学院分别获得物理学硕士和电子工程博士学位. 1965年博士毕业后进入 RCA



研究实验室从事超导存储方面的工作，1970年到加州大学洛杉矶分校任教至今.

研究实验室从事超导存储方面的工作，1970年到加州大学洛杉矶分校任教至今.

早期的主流人工智能研究专注于以逻辑为基础来进行形式化和推理，但这样很难定量地对不确定性事件进行表达和处理．珀尔在二十世纪七十年代将概率方法引入人工智能，开创了贝叶斯网的研究，提出了信念传播算法，催生了概率图模型这一大类技术，他还以贝叶斯网为工具开创了因果推理方面的研究由于对人工智能中概率与因果推理的重大贡献，他获得2011年图灵奖，此前他已获ACM与 AAAI联合颁发的 2003年艾伦·纽厄尔奖.ACM评价珀尔在人工智能领域的贡献已扩展到诸多学科领域，“使统计学、心理学、医学以及社会科学中因果性的理解产生了革命性的变化”.2011年珀尔还获得科学哲学领域最高奖拉卡托斯奖.

艾伦·纽厄尔奖是奖励那些拓宽了计算机科学。或架设了计算机科学与其他学科桥梁的卓越科学家，该奖以图灵奖得主、人工智能先驱 Allen Newell(1927-1992)命名. 机器学习界的另一位著名学者Michael Jordan 在 2009 年获该奖.

珀尔之子丹尼尔是《华尔街日报》驻南亚记者，“9·11”事件后他在巴基斯坦追踪报道激进武装组织时被绑架审讯并残忍地斩首，此事震惊世界．珀尔此后筹办了丹尼尔·珀尔基金会，并参与了很多致力于促进世界民族和平共处的活动.

参阅1.5节.

---

## 第 362 页

[Unsearchable PDF page 362]

---

## 第 363 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ddagger \boxed  | \mathfrak { A } | \mathfrak { A } | ] . : \ddagger \jmath \mathbb { A }  ( \mathcal { H } \overrightarrow { \mathfrak { L } \overrightarrow { \mathfrak { H } } } = \sharp \sharp \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { L } \mathfrak { H } } ) \wedge ( \mathbb { H } \overrightarrow { \mathfrak { F } } \overrightarrow { \mathfrak { H } } \big | \overline { { \mathfrak { S } } } = \mathbb { H } \breve { \mathfrak { G } } ] \ ;
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\oplus  \mathbf { f } _ { 1 } \land \mathbf { f } _ { 2 } \land \cdots \land \mathbf { f } _ { L } \ ,\tag{15.1}
$$

第15章 规则学习

所有预测模型在广义上都可称为一个或一组“规则”，但规则学习中的“规则”是狭义的，事实上约定俗成地省略了“逻辑”二字.

15.1 基本概念

机器学习中的“规则”(rule)通常是指语义明确、能描述数据分布所隐含的客观规律或领域概念、可写成“若……，则……”形式的逻辑规则[Fürnkranz et al., 2012]. “规则学习”(rule learning)是从训练数据中学习出一组能用于对未见示例进行判别的规则.

形式化地看，一条规则形如.

$$
\oplus  \mathbf { f } _ { 1 } \land \mathbf { f } _ { 2 } \land \cdots \land \mathbf { f } _ { L } \ ,\tag{15.1}
$$

在数理逻辑中“文字”专指原子公式(atom)及其否定.

其中逻辑蕴含符号“←”右边部分称为“规则体”(body)，表示该条规则的前提，左边部分称为“规则头”(head)，表示该条规则的结果.规则体是由逻辑文字(literal) $\mathbf { f } _ { k }$ 组成的合取式(conjunction)，其中合取符号 $^ { 6 6 } \wedge ^ { 9 9 }$ 用来表示“并且”．每个文字 $\mathbf { f } _ { k }$ 都是对示例属性进行检验的布尔表达式，例如“(色泽=乌黑)”或“¬(根蒂=硬挺)”．L是规则体中逻辑文字的个数，称为规则的长度.规则头的“⊕”同样是逻辑文字，一般用来表示规则所判定的目标类别或概念，例如“好瓜”．这样的逻辑规则也被称为“if-then规则”.

与神经网络、支持向量机这样的“黑箱模型”相比，规则学习具有更好的可解释性，能使用户更直观地对判别过程有所了解．另一方面，数理逻辑具有极强的表达能力，绝大多数人类知识都能通过数理逻辑进行简洁的刻画和表达.例如“父亲的父亲是爷爷”这样的知识不易用函数式描述，而用一阶逻辑则可方便地写为“爷爷(X,Y) ←父亲(X,Z)∧父亲 $( Z , Y ) ^ { \dag }$ ，因此，规则学习能更自然地在学习过程中引入领域知识.此外，逻辑规则的抽象描述能力在处理一些高度复杂的AI任务时具有显著的优势，例如在问答系统中有时可能遇到非常多、甚至无穷种可能的答案，此时若能基于逻辑规则进行抽象表述或者推理，则将带来极大的便利

假定我们从西瓜数据集学得规则集合 $\mathcal { R }$

$$
\ddagger \boxed  | \mathfrak { A } | \mathfrak { A } | ] .

: \ddagger \jmath \mathbb { A }  ( \mathcal { H } \overrightarrow { \mathfrak { L } \overrightarrow { \mathfrak { H } } } = \sharp \sharp \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { L } \mathfrak { H } } ) \wedge ( \mathbb { H } \overrightarrow { \mathfrak { F } } \overrightarrow { \mathfrak { H } } \big | \overline { { \mathfrak { S } } } = \mathbb { H } \breve { \mathfrak { G } } ] \ ;
$$

---

## 第 364 页

规则2:¬好瓜←(纹理=模糊).

规则1的长度为2,它通过判断两个逻辑文字的赋值(valuation)来对示例进行判别.符合该规则的样本(例如西瓜数据集2.0中的样本1)称为被该规则“覆盖”(cover). 需注意的是，被规则1覆盖的样本是好瓜，但没被规则1覆盖的未必不是好瓜；只有被规则2这样以“¬好瓜”为头的规则覆盖的才不是好瓜.

显然，规则集合中的每条规则都可看作一个子模型，规则集合是这些子模型的一个集成.当同一个示例被判别结果不同的多条规则覆盖时，称发生了“冲突”(conflict)，解决冲突的办法称为“冲突消解”(conflict resolution).

常用的冲突消解策略有投票法、排序法、元规则法等．投票法是将判别相同的规则数最多的结果作为最终结果.排序法是在规则集合上定义一个顺序，在发生冲突时使用排序最前的规则；相应的规则学习过程称为“带序规则”(orderedrule)学习或“优先级规则”(priority rule)学习.元规则法是根据领域知识事先设定一些“元规则”(meta-rule)，即关于规则的规则，例如“发生冲突时使用长度最小的规则”，然后根据元规则的指导来使用规则集.

此外，从训练集学得的规则集合也许不能覆盖所有可能的未见示例，例如前述规则集合R无法对“根蒂=蜷缩”、“脐部=稍凹”且“纹理=清晰”的示例进行判别；这种情况在属性数目很多时常出现.因此，规则学习算法通常会设置一条“默认规则”(default rule)，由它来处理规则集合未覆盖的样本;例如为R增加一条默认规则：“未被规则1，2覆盖的都不是好瓜”.

从形式语言表达能力而言，规则可分为两类：“命题规则”(propositionalrule)和“一阶规则”(first-order rule). 前者是由“原子命题”(propositionalatom)和逻辑连接词“与”(∧)、“或”(∨)、“非”(¬)和“蕴含”(←)构成的简单陈述句；例如规则集R就是一个命题规则集，“根蒂=蜷缩”“脐部=凹陷”都是原子命题.后者的基本成分是能描述事物的属性或关系的“原子公式”(atomic formula)，例如表达父子关系的谓词(predicate)“父亲(X,Y)”就是原子公式，再如表示加一操作“σ(X) = X +1”的函数“σ(X)”也是原子公式.

Y)”就是原子公式，再如表示加一操作“σ(X) = X +1”的函数“σ(X)”也是原子公式.如果进一步用谓词“自然数(X)”表示X是自然数，“∀X”表示“对于任意X成立”，“∃Y”表示“存在Y使之成立”，那么“所有自然数加1都是自然数”就可写作“∀X∃Y(自然数(Y) ←自然数(X)∧(Y = σ(X)))”，或更简洁的“∀X(自然数(σ(X))←自然数(X))”．这样的规则就是一阶规则，其中X和Y称为逻辑变量，“∀”“∃”分别表示“任意”和“存在”，用于限定变量的取值范围，称为“量词”(quantifier).显然，一阶规则能表达复杂的关系，因此也被称为“关系型规则”(relational rule). 以西瓜数据为例，若我们简单地把属性当作谓词来定义示例与属性值之间的关系，则命题规则集R可改写为一阶规则集 $\mathcal { R } ^ { \prime }$

西瓜数据集 2.0 见 p.76表 4.1.

集成学习参见第8章.

集成学习参见第8章.

亦称“缺省规则”，可认为是一种特殊的元规则.

---

## 第 365 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ddagger { | \mathfrak { A } | \mathfrak { A } | } \mathfrak { 2 } \colon \lnot { \sharp } \mathbb { F } \mathbb { A } ( X )  \mathfrak { L } \mathfrak { X } \sharp \mathbb { E } ( X , \sharp \sharp \sharp ) \ .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\twoheadrightarrow \mathbb { A }  ( \not \subseteq \mathbb { A } \twoheadrightarrow \mathbb { \breve { A } } ^ { \ Z } { \gg } ) .
$$

规则1:好瓜(X)←根蒂(X,蜷缩)∧ 脐部 $( X ,$ 凹陷)；

$$
\ddagger { | \mathfrak { A } | \mathfrak { A } | } \mathfrak { 2 } \colon \lnot { \sharp } \mathbb { F } \mathbb { A } ( X )  \mathfrak { L } \mathfrak { X } \sharp \mathbb { E } ( X , \sharp \sharp \sharp ) \ .
$$

显然，从形式语言系统的角度来看，命题规则是一阶规则的特例，因此一阶规则的学习比命题规则要复杂得多.

15.2 序贯覆盖

规则学习的目标是产生一个能覆盖尽可能多的样例的规则集．最直接的做法是“序贯覆盖”(sequential covering)，即逐条归纳：在训练集上每学到一条规则，就将该规则覆盖的训练样例去除，然后以剩下的训练样例组成训练集重复上述过程.由于每次只处理一部分数据，因此也被称为“分治”(separate-and-conquer)策略.

我们以命题规则学习为例来考察序贯覆盖法．命题规则的规则体是对样例属性值进行评估的布尔函数，如“色泽=青绿”“含糖率 $\leqslant 0 . 2 \AA ^ { \prime \prime }$ 等，规则头是样例类别.序贯覆盖法的关键是如何从训练集学出单条规则.显然，对规则学习目标 $\oplus ,$ 产生一条规则就是寻找最优的一组逻辑文字来构成规则体.这是一个搜索问题.形式化地说，给定正例集合与反例集合，学习任务是基于候选文字集合 $\mathcal { F } = \left\{ \mathbf { f } _ { k } \right\}$ 来生成最优规则r. 在命题规则学习中，候选文字是形如 ${ } ^ { * * } R ($ 属性 $\therefore$ 属性值 $_ { i , j } )$ ”的布尔表达式，其中属性 $\vdots _ { i }$ 表示样例第i 个属性，属性值 $^ { i , j }$ 表示属性 $\dot { \cdot } i$ 的第 $j$ 个候选值， $R ( x , y )$ 则是判断x、 $_ y$ 是否满足关系 R的二元布尔函数.

最简单的做法是从空规则“⊕←”开始，将正例类别作为规则头，再逐个遍历训练集中的每个属性及取值，尝试将其作为逻辑文字增加到规则体中，若能使当前规则体仅覆盖正例，则由此产生一条规则，然后去除已被覆盖的正例并基于剩余样本尝试生成下一条规则.

p.80 表 4.2 上半部分.

以西瓜数据集2.0训练集为例，首先根据第1个样例生成文字“好瓜”和“色泽=青绿”加入规则，得到

$$
\twoheadrightarrow \mathbb { A }  ( \not \subseteq \mathbb { A } \twoheadrightarrow \mathbb { \breve { A } } ^ { \ Z } { \gg } ) .
$$

---

## 第 366 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pm \infty , \pm \infty , \pm \infty ) \cup \{ 4 : \pm \infty , \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \} \mathbb { H } = \Re \mathbb { H } \backslash \{ 4 : \pm \} \mathbb { H } \backslash \Big ) .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
4 7 \mathbb { A }  ( \sharp , \sharp \sharp = \sharp , \sharp ) \wedge ( \sharp \sharp \sharp = \sharp \sharp ^ { \sharp } \sharp ) .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\sharp \sharp \pi  ( \sharp , \sharp \sharp = \sharp \sharp ) \wedge ( \varkappa \sharp \sharp = \sharp \sharp \sharp \sharp ) .
$$

为简便起见，本章后续部分不考虑否定形式的逻辑文字，即仅以f为候选文字，不考虑¬f.

这条规则覆盖样例1,6,10和17，其中有两个正例和两个反例，不符合“当前规则仅覆盖正例”的条件.于是，我们尝试将该命题替换为基于属性“色泽”形成的其他原子命题，例如“色泽=乌黑”；然而在这个数据集上，这样的操作不能产生符合条件的规则.于是我们回到“色泽=青绿”，尝试增加一个基于其他属性的原子命题，例如“根蒂=蜷缩”：

$$
4 7 \mathbb { A }  ( \sharp , \sharp \sharp = \sharp , \sharp ) \wedge ( \sharp \sharp \sharp = \sharp \sharp ^ { \sharp } \sharp ) .
$$

该规则仍覆盖了反例17.于是我们将第二个命题替换为基于该属性形成的其他原子命题，例如“根蒂=稍蜷”：

$$
\sharp \sharp \pi  ( \sharp , \sharp \sharp = \sharp \sharp ) \wedge ( \varkappa \sharp \sharp = \sharp \sharp \sharp \sharp ) .

$$

这条规则不覆盖任何反例，虽然它仅覆盖一个正例，但已满足“当前规则仅覆盖正例”的条件.因此我们保留这条规则并去除它覆盖的样例6,然后将剩下的9个样例用作训练集．如此继续，我们将得到：

规则1:好瓜←(色泽=青绿)∧(根蒂=稍蜷);

规则2:好瓜←(色泽=青绿) ∧(敲声=浊响);

规则3:好瓜←(色泽=乌黑)∧(根蒂=蜷缩);

$$
\pm \infty , \pm \infty , \pm \infty ) \cup \{ 4 : \pm \infty , \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \infty \} \cup \{ 4 : \pm \} \mathbb { H } = \Re \mathbb { H } \backslash \{ 4 : \pm \} \mathbb { H } \backslash \Big ) .

$$

这个规则集覆盖了所有正例，未覆盖任何反例，这就是序贯覆盖法学得的结果

例如不含任何属性的空规则，它覆盖所有样例，就是一条比较一般的规则.

例如直接以某样例的属性取值形成规则，该规则仅覆盖此样例，就是一条比较特殊的规则.

上面这种基于穷尽搜索的做法在属性和候选值较多时会由于组合爆炸而不可行．现实任务中一般有两种策略来产生规则：第一种是“自顶向下”(top-down)，即从比较一般的规则开始，逐渐添加新文字以缩小规则覆盖范围，直到满足预定条件为止；亦称为“生成-测试”(generate-then-test)法，是规则逐渐“特化”(specialization)的过程.第二种策略是“自底向上”(bottom-up)，即从比较特殊的规则开始，逐渐删除文字以扩大规则覆盖范围，直到满足条件为止；亦称为“数据驱动”(data-driven)法，是规则逐渐“泛化”(generalization)的过程.

第一种策略是覆盖范围从大往小搜索规则，第二种策略则相反；前者通常更容易产生泛化性能较好的规则，而后者则更适合于训练样本较少的情形，此外，前者对噪声的鲁棒性比后者要强得多．因此，在命题规则学习中通常使用第一种策略，而第二种策略在一阶规则学习这类假设空

---

## 第 367 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
4 7 \mathbb { A }  ( \sharp , \sharp = \sharp , \sharp ) \wedge ( \sharp \sharp ^ { \ast } = \sharp \sharp ^ { \ast } ] .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\# \mathbb { F } \mathbb { A }  ( \# \mathbb { A } \mathbb { \# } = \mathbb { \breve { \to } } \mathbb { \frac { \mathbb { B } \mathbb { H } } { \cdots } } ) .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 下面以西瓜数据集2.0训练集为例来展示自顶向下的规则生成方法.首先从空规则“好瓜←”开始，逐一将“属性=取值”作为原子命题加入空规则进行考察．假定基于训练集准确率来评估规则的优劣， $n / m$ 表示加入某命题后新规则在训练集上的准确率，其中m为覆盖的样例总数，n为覆盖的正例数．如图15.1所示，经过第一轮评估，“色泽=乌黑”和“脐部=凹陷”都达到了最高准确率3/4. 图15.1 在西瓜数据集2.0训练集上“自顶向下”生成单条规则

[图像描述] part03_ded2bd3bee8d4784afa3162b8b7e28ce28499a971e78ccf203313902fa2f6adb.jpg

规则学习示例：上方两个方框分别标「第一轮候选」与「第二轮候选」，左侧列出色泽、根蒂、敲声、纹理、脐部、触感等属性取值及 (2/4)、(3/4)、(3/5)、(4/6) 等计数，右侧为第二轮候选条目，底部文字说明两轮之后生成单条规则「好瓜←(色泽=乌黑)∧(根蒂=蜷缩)」。

间非常复杂的任务上使用较多.

下面以西瓜数据集2.0训练集为例来展示自顶向下的规则生成方法.首先从空规则“好瓜←”开始，逐一将“属性=取值”作为原子命题加入空规则进行考察．假定基于训练集准确率来评估规则的优劣， $n / m$ 表示加入某命题后新规则在训练集上的准确率，其中m为覆盖的样例总数，n为覆盖的正例数．如图15.1所示，经过第一轮评估，“色泽=乌黑”和“脐部=凹陷”都达到了最高准确率3/4.



图15.1 在西瓜数据集2.0训练集上“自顶向下”生成单条规则

将属性次序最靠前的逻辑文字“色泽=乌黑”加入空规则，得到

$$
\# \mathbb { F } \mathbb { A }  ( \# \mathbb { A } \mathbb { \# } = \mathbb { \breve { \to } } \mathbb { \frac { \mathbb { B } \mathbb { H } } { \cdots } } ) .

$$

然后，对上面这条规则覆盖的样例，通过第二轮评估可发现，将图15.1中的五个逻辑文字加入规则后都能达到100%准确率，我们将覆盖样例最多、且属性次序最靠前的逻辑文字“根蒂=蜷缩”加入规则，于是得到结果

$$
4 7 \mathbb { A }  ( \sharp , \sharp = \sharp , \sharp ) \wedge ( \sharp \sharp ^ { \ast } = \sharp \sharp ^ { \ast } ] .
$$

规则生成过程中涉及一个评估规则优劣的标准，在上面的例子中使用的标准是:先考虑规则准确率，准确率相同时考虑覆盖样例数，再相同时考虑属性次序.现实应用中可根据具体任务情况设计适当的标准.

---

## 第 368 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { L R S } = 2 \cdot \left( \hat { m } _ { + } \log _ { 2 } \frac { \left( \frac { \hat { m } _ { + } } { \hat { m } _ { + } + \hat { m } _ { - } } \right) } { \left( \frac { m _ { + } } { m _ { + } + m _ { - } } \right) } + \hat { m } _ { - } \log _ { 2 } \frac { \left( \frac { \hat { m } _ { - } } { \hat { m } _ { + } + \hat { m } _ { - } } \right) } { \left( \frac { m _ { - } } { m _ { + } + m _ { - } } \right) } \right) \ ,\tag{15.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\# \mathbb { F } \mathbb { A } \gets ( \mathbb { B } \mathbb { F } \mathbb { H } \mathbb { S } = \mathbb { H } \mathbb { F } \mathbb { H } ) \wedge ( \mathbb { H } \mathbb { R } ^ { \ast \ast } = \mathbb { H } \mathbb { H } ^ { \ast } \mathbb { H } ^ { \ast } ) .
$$

此外，在上面的例子中每次仅考虑一个“最优”文字，这通常过于贪心，易陷入局部最优.为缓解这个问题，可采用一些相对温和的做法，例如采用“集束搜索”(beam search)，即每轮保留最优的 b个逻辑文字，在下一轮均用于构建候选集，再把候选集中最优的b个留待再下一轮使用. 图15.1中若采用 $b = 2$ 的集束搜索，则第一轮将保留准确率为 $3 / 4$ 的两个逻辑文字，在第二轮评估后就能获得下面这条规则，其准确率仍为100%，但是覆盖了3个正例：

$$
\# \mathbb { F } \mathbb { A } \gets ( \mathbb { B } \mathbb { F } \mathbb { H } \mathbb { S } = \mathbb { H } \mathbb { F } \mathbb { H } ) \wedge ( \mathbb { H } \mathbb { R } ^ { \ast \ast } = \mathbb { H } \mathbb { H } ^ { \ast } \mathbb { H } ^ { \ast } ) .

$$

由于序贯覆盖法简单有效，几乎所有规则学习算法都以它为基本框架．它能方便地推广到多分类问题上，只需将每类分别处理即可：当学习关于第c类的规则时，将所有属于类别c的样本作为正例，其他类别的样本作为反例

15.3 剪枝优化

决策树剪枝参见 4.3节.

规则生成本质上是一个贪心搜索过程，需有一定的机制来缓解过拟合的风险，最常见的做法是剪枝(pruning). 与决策树相似，剪枝可发生在规则生长过程中，即“预剪枝”，也可发生在规则产生后，即“后剪枝”．通常是基于某种性能度量指标来评估增/删逻辑文字前后的规则性能，或增/删规则前后的规则集性能，从而判断是否要进行剪枝.

剪枝还可借助统计显著性检验来进行.

剪枝还可借助统计显著性检验来进行. 例如 CN2 算法 [Clark and Niblett,1989在预剪枝时，假设用规则集进行预测必须显著优于直接基于训练样例集后验概率分布进行预测. 为便于计算，CN2使用了似然率统计量(LikelihoodRatio Statistics, 简称 LRS). 令 $m _ { + } , m _ { - }$ 分别表示训练样例集中的正、反例数目， $\hat { m } _ { + } ,

令 $m _ { + } , m _ { - }$ 分别表示训练样例集中的正、反例数目， $\hat { m } _ { + } , \hat { m } _ { - }$ 分别表示规则(集)覆盖的正、反例数目，则有

$$
\mathrm { L R S } = 2 \cdot \left( \hat { m } _ { + } \log _ { 2 } \frac { \left( \frac { \hat { m } _ { + } } { \hat { m } _ { + } + \hat { m } _ { - } } \right) } { \left( \frac { m _ { + } } { m _ { + } + m _ { - } } \right) } + \hat { m } _ { - } \log _ { 2 } \frac { \left( \frac { \hat { m } _ { - } } { \hat { m } _ { + } + \hat { m } _ { - } } \right) } { \left( \frac { m _ { - } } { m _ { + } + m _ { - } } \right) } \right) \ ,\tag{15.2}
$$

这实际上是一种信息量指标，衡量了规则(集)覆盖样例的分布与训练集经验分布的差别:LRS越大，说明采用规则(集)进行预测与直接使用训练集正、反例比率进行猜测的差别越大;

LRS越小，说明规则(集)的效果越可能仅是偶然现象. 在数据量比较大的现实任务中，通常设置为在 LRS很大(例如 0.99)时 CN2算法才停止规则(集)生长.

统计显著性检验参见 2.4节.

---

## 第 369 页

规则学习中常称为“生 长集”(growing set)和 “剪枝集”(pruning set).

后剪枝最常用的策略是“减错剪枝”(Reduced Error Pruning， 简称 REP)[Brunk and Pazzani, 1991]，其基本做法是: 将样例集划分为训练集和验证集，从训练集上学得规则集R后进行多轮剪枝，在每一轮穷举所有可能的剪枝操作，包括删除规则中某个文字、删除规则结尾文字、删除规则尾部多个文字、删除整条规则等，然后用验证集对剪枝产生的所有候选规则集进行评估，保留最好的那个规则集进行下一轮剪枝，如此继续，直到无法通过剪枝提高验证集上的性能为止.

基于IREP\*生成规则集.

REP 剪枝通常很有效 [Brunk and Pazzani, 1991]， 但其复杂度是 $O ( m ^ { 4 } )$ m 为训练样例数目.

IREP (Incremental REP) [Fürnkranz and Widmer, 1994]将复杂度降到 $O ( m \log ^ { 2 } m )$ ，其做法是：在生成每条规则前，先将当前样例集划分为训练集和验证集，在训练集上生成一条规则 $\mathbf { r } ,$ 立即在验证集上对其进行REP剪枝，得到规则 $\mathbf { r } { } ^ { \prime } ;$ 将 $\mathbf { r } ^ { \prime }$ 覆盖的样例去除，在更新后的样例集上重复上述过程. 显然，REP是针对规则集进行剪枝，而IREP仅对单条规则进行剪枝因此后者比前者更高效.

后处理.  
去除已被覆盖的样例.

RIPPER 全 称 Repeat-ed Incremental Pruning toProduce Error Reduction,WEKA中的实现称为JRIP.

图 15.2 中重复次数取值k时亦称 RIPPERk，例如RIPPER5 意味着 k = 5.

若将剪枝机制与其他一些后处理手段结合起来对规则集进行优化，则往往能获得更好的效果.

若将剪枝机制与其他一些后处理手段结合起来对规则集进行优化，则往往能获得更好的效果. 以著名的规则学习算法 RIPPER [Cohen， 1995] 为例，其泛化性能超过很多决策树算法，而且学习速度也比大多数决策树算法更快，奥妙就在于将剪枝与后处理优化相结合.

RIPPER算法描述如图15.2所示. 它先使用 IREP\*剪枝机制生成规则集 R. IREP\* [Cohen, 1995]是 IREP 的改进，主要是以 $\frac { { \hat { m } } _ { + } + ( m _ { -- } - { \hat { m } } _ { - } ) } { m _ { + } + m _ { - } }$ 取代了IREP使用的准确率作为规则性能度量指标，在剪枝时删除规则尾部的多个文字，并在最终得到规则集之后再进行一次IREP剪枝．RIPPER中的后处理机制是为了在剪枝的基础上进一步提升性能.对R中的每条规则 $\mathbf { r } _ { i } ,$ RIPPER为它产生两个变体：

---

## 第 370 页

● $\mathbf { r } _ { i } ^ { \prime }$ ：基于 $\mathbf { r } _ { i }$ 覆盖的样例，用 $\mathrm { I R E P ^ { * } }$ 重新生成一条规则 $\mathbf { r } _ { i } ^ { \prime } ,$ 该规则称为替 换规则(replacement rule);

● $\mathbf { r } _ { i } ^ { \prime \prime }$ ：对 $\mathbf { r } _ { i }$ 增加文字进行特化，然后再用 $\mathrm { I R E P ^ { * } }$ 剪枝生成一条规则 $\mathbf { r } _ { i } ^ { \prime \prime } ,$ 该规则称为修订规则(revised rule).

接下来，把 $\mathbf { r } _ { i } ^ { \prime }$ 和 $\mathbf { r } _ { i } ^ { \prime \prime }$ 分别与 $\mathcal { R }$ 中除 $\mathbf { r } _ { i }$ 之外的规则放在一起，组成规则集 $\mathcal { R } ^ { \prime }$ 和$\mathcal { R } ^ { \prime \prime }$ 将它们与R一起进行比较，选择最优的规则集保留下来.这就是图15.2中算法第4行所做的操作.

为什么RIPPER的优化策略会有效呢？原因很简单：最初生成R的时候，规则是按序生成的，每条规则都没有对其后产生的规则加以考虑，这样的贪心算法本质常导致算法陷入局部最优;RIPPER的后处理优化过程将R中的所有规则放在一起重新加以优化，恰是通过全局的考虑来缓解贪心算法的局部性，从而往往能得到更好的效果 [Fürnkranz et al., 2012].

15.4 一阶规则学习

受限于命题逻辑表达能力，命题规则学习难以处理对象之间的“关系”(relation)，而关系信息在很多任务中非常重要.例如，我们在现实世界挑选西瓜时，通常很难把水果摊上所有西瓜的特征用属性值描述出来，因为我们很难判断：色泽看起来多深才叫“色泽青绿”？敲起来声音多低才叫“敲声沉闷”？比较现实的做法是将西瓜进行相互比较，例如，“瓜1的颜色比瓜2更深，并且瓜1的根蒂比瓜2更蜷”，因此“瓜1比瓜2更好”．然而，这已超越了命题逻辑的表达能力，需用一阶逻辑表示，并且要使用一阶规则学习.

对西瓜数据，我们不妨定义：

● 色泽深度：乌黑 > 青绿 > 浅白;

● 根蒂蜷度：蜷缩 > 稍蜷 > 硬挺;

● 敲声沉度：沉闷 > 浊响 >清脆;

●纹理清晰度：清晰>稍糊 >模糊：

●脐部凹陷度：凹陷>稍凹 > 平坦；

● 触感硬度：硬滑 > 软粘

---

## 第 371 页

[Source visual] 机器学习 周志华.pdf: 表 15.1 西瓜数据集 5.0
Context: 括号内数字对应于 p.80表4.2中的样例编号. 于是，西瓜数据集2.0训练集就转化为表15.1的西瓜数据集 5.0. 这样的数据直接描述了样例间的关系，称为“关系数据”(relational data)，其中由原样本属性转化而来的“色泽更深”“根蒂更蜷”等原子公式称为“背景知识”(background knowledge)，而由样本类别转化而来的关于“更好”“¬更好”的原子公式称为关系数据样例(examples). 从西瓜数据集5.0可学出这样的一阶规则：
Structured table: <table><tr><td>色泽更深(2,1) 色泽更深(2, 16)</td>
<td>色泽更深(2,6) 色泽更深(2,

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \forall X , \forall Y ) ( \exists \sharp \sharp \sharp ( X , Y ) \gets \# \sharp \sharp \sharp \sharp ( X , Y ) \wedge \mathbb { B } \tilde { \Sigma } \sharp [ \mathbb { H } ( X , Y ) ) \ : .
$$

1) 色泽更深(2, 16)</td>
<td>色泽更深(2,6) 色泽更深(2,17)</td>
<td>色泽更深(2, 10) 色泽更深(3,1)</td>
<td>色泽更深(2,14) 色泽更深(3,6)</td>
</tr>
<tr><td>色泽更深(15, 16) 根蒂更蜷(1, 6)</td>
<td>色泽更深(15,17) 根蒂更蜷(1,7)</td>
<td>色泽更深(17,14) 根蒂更蜷(1,10)</td>
<td>色泽更深(17,16) 根蒂更蜷(1,14)</td>
</tr>
<tr><td>根蒂更蜷(17,7) 敲声更沉(2,1)</td>
<td>根蒂更蜷(17,10) 敲声更沉(2, 3)</td>
<td>根蒂更蜷(17,

1)</td>
<td>根蒂更蜷(17,10) 敲声更沉(2, 3)</td>
<td>根蒂更蜷(17, 14) 敲声更沉(2,6)</td>
<td>根蒂更蜷(17,15) 敲声更沉(2,7)</td>
</tr>
<tr><td>敲声更沉(17,7)</td>
<td>敲声更沉(17,10)</td>
<td>敲声更沉(17,15)</td>
<td>敲声更沉(17, 16)</td>
</tr>
<tr><td>纹理更清(1,7) 纹理更清(15,14)</td>
<td>纹理更清(1,14)</td>
<td>纹理更清(1, 16)</td>
<td>纹理更清(1,17)</td>
</tr>
<tr><td>脐部更凹(1, 6) 脐部更凹(15, 10)</td>
<td>纹理更清(15, 16) 脐部更凹(1,7)</td>
<td>纹理更清(15,

10)</td>
<td>纹理更清(15, 16) 脐部更凹(1,7)</td>
<td>纹理更清(15,17) 脐部更凹(1,10)</td>
<td>纹理更清(17,16) 脐部更凹(1,15)</td>
</tr>
</table>

括号内数字对应于 p.80表4.2中的样例编号.

<table><tr><td>色泽更深(2,1) 色泽更深(2, 16)</td>
<td>色泽更深(2,6) 色泽更深(2,17)</td>
<td>色泽更深(2, 10) 色泽更深(3,1)</td>
<td>色泽更深(2,14) 色泽更深(3,6)</td>
</tr>
<tr><td>色泽更深(15, 16) 根蒂更蜷(1, 6)</td>
<td>色泽更深(15,17) 根蒂更蜷(1,7)</td>
<td>色泽更深(17,14) 根蒂更蜷(1,10)</td>
<td>色泽更深(17,16) 根蒂更蜷(1,14)</td>
</tr>
<tr><td>根蒂更蜷(17,7) 敲声更沉(2,1)</td>
<td>根蒂更蜷(17,10) 敲声更沉(2, 3)</td>
<td>根蒂更蜷(17, 14) 敲声更沉(2,6)</td>
<td>根蒂更蜷(17,15) 敲声更沉(2,

14) 敲声更沉(2,6)</td>
<td>根蒂更蜷(17,15) 敲声更沉(2,7)</td>
</tr>
<tr><td>敲声更沉(17,7)</td>
<td>敲声更沉(17,10)</td>
<td>敲声更沉(17,15)</td>
<td>敲声更沉(17, 16)</td>
</tr>
<tr><td>纹理更清(1,7) 纹理更清(15,14)</td>
<td>纹理更清(1,14)</td>
<td>纹理更清(1, 16)</td>
<td>纹理更清(1,17)</td>
</tr>
<tr><td>脐部更凹(1, 6) 脐部更凹(15, 10)</td>
<td>纹理更清(15, 16) 脐部更凹(1,7)</td>
<td>纹理更清(15,17) 脐部更凹(1,10)</td>
<td>纹理更清(17,16) 脐部更凹(1,15)</td>
</tr>
</table>
表 15.1 西瓜数据集 5.0

于是，西瓜数据集2.0训练集就转化为表15.1的西瓜数据集 5.0.

0

于是，西瓜数据集2.0训练集就转化为表15.1的西瓜数据集 5.0. 这样的数据直接描述了样例间的关系，称为“关系数据”(relational data)，其中由原样本属性转化而来的“色泽更深”“根蒂更蜷”等原子公式称为“背景知识”(background knowledge)，而由样本类别转化而来的关于“更好”“¬更好”的原子公式称为关系数据样例(examples). 从西瓜数据集5.0可学出这样的一阶规则：

$$
( \forall X , \forall Y ) ( \exists \sharp \sharp \sharp ( X , Y ) \gets \# \sharp \sharp \sharp \sharp ( X , Y ) \wedge \mathbb { B } \tilde { \Sigma } \sharp [ \mathbb { H } ( X , Y ) ) \ : .

$$

显然，一阶规则仍是式(15.1)的形式，但其规则头、规则体都是一阶逻辑表达式，“更好(,·)”、“根蒂更蜷(·,·)”、“脐部更凹(·,)”是关系描述所对应的谓词，个体对象“瓜1”、“瓜2”被逻辑变量“X”、“Y”替换.全称量词“∀”表示该规则对所有个体对象都成立；通常，在一阶规则中所有出现的变量都被全称量词限定，因此下面我们在不影响理解的情况下将省略量词部分.

分隔线上半部分为背景知识，下半部分为样例.

这样的规则亦称为一阶逻辑子句(clause).

---

## 第 372 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\overrightarrow { \sf E H F } ( X , Y )  ~ .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \nexists { \bf \# } { \bf \# } \mathbb { F } ( X , Y )  { \bf \# } \mathbb { H } ( X , Z ) \land { \bf \# } \mathbb { H } ( Z , Y ) . }
$$

一阶规则有强大的表达能力，例如它能简洁地表达递归概念，如

$$
{ \nexists { \bf \# } { \bf \# } \mathbb { F } ( X , Y )  { \bf \# } \mathbb { H } ( X , Z ) \land { \bf \# } \mathbb { H } ( Z , Y ) . }
$$

统计学习一般是基于“属性-值”表示，这与命题逻辑表示等价；此类学习可统称为“基于命题表示的学习”.

一阶规则学习能容易地引入领域知识，这是它相对于命题规则学习的另一大优势.在命题规则学习乃至一般的统计学习中，若欲引入领域知识，通常有两种做法：在现有属性的基础上基于领域知识构造出新属性，或基于领域知识设计某种函数机制(例如正则化)来对假设空间加以约束．然而，现实任务中并非所有的领域知识都能容易地通过属性重构和函数约束来表达.例如，假定获得了包含某未知元素的化合物X，欲通过试验来发现它与已知化合物Y的反应方程式.

例如，假定获得了包含某未知元素的化合物X，欲通过试验来发现它与已知化合物Y的反应方程式.我们可多次重复试验，测出每次结果中化合物的组分含量．虽然我们对反应中的未知元素性质一无所知，但知道一些普遍成立的化学原理，例如金属原子一般产生离子键、氢原子之间一般都是共价键等，并且也了解已知元素间可能发生的反应.有了这些领域知识，重复几次试验后就不难学出X和Y的反应方程式，还可能推测出X的性质、甚至发现新的分子和元素.类似这样的领域知识充斥在日常生活与各类任务中，但在基于命题表示的学习中加以利用却非常困难.

FOIL (First-Order Inductive Learner) [Quinlan, 1990] 是著名的一阶规则学习算法，它遵循序贯覆盖框架且采用自顶向下的规则归纳策略，与15.2节中的命题规则学习过程很相似.但由于逻辑变量的存在，FOIⅡL在规则生成时需考虑不同的变量组合.例如在西瓜数据集5.0上，对“更好(X,Y)”这个概念，最初的空规则是

$$
\overrightarrow { \sf E H F } ( X , Y )  ~ .
$$

接下来要考虑数据中所有其他谓词以及各种变量搭配作为候选文字.新加入的文字应包含至少一个已出现的变量，否则没有任何实质意义.在这个例子中考虑下列候选文字：

色泽更深(X,Y)，色泽更深(Y,X)，色泽更深(X,Z)，色泽更深(Z,X),

色泽更深(Y,Z)，色泽更深(Z,Y)，色泽更深(X,X)，色泽更深(Y,Y)，

根蒂更蜷(X,Y),

敲声更沉(X,Y),

---

## 第 373 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Re { \not \downarrow } \vec { \mathcal { H } } ( X , Y )  \Re { \not \downarrow } \overline { { \not \mp \not \exists } } \deg { \not \propto } ( X , Y ) .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { F . G a i n } = \hat { m } _ { + } \times \left( \log _ { 2 } \frac { \hat { m } _ { + } } { \hat { m } _ { + } + \hat { m } _ { - } } - \log _ { 2 } \frac { m _ { + } } { m _ { + } + m _ { - } } \right) \ ,\tag{15.3}
$$

FOIL使用 $\ " \mathrm { F O I L }$ 增益”(FOIL gain)来选择文字:

$$
\mathrm { F . G a i n } = \hat { m } _ { + } \times \left( \log _ { 2 } \frac { \hat { m } _ { + } } { \hat { m } _ { + } + \hat { m } _ { - } } - \log _ { 2 } \frac { m _ { + } } { m _ { + } + m _ { - } } \right) \ ,\tag{15.3}
$$

决策树的信息增益参见4.2.1 节.

其中， $\hat { m } _ { + } , \hat { m } _ { - }$ 分别为增加候选文字后新规则所覆盖的正、反例数; $m _ { + } , m _ { - }$ 为原规则覆盖的正、反例数.FOIL增益与决策树使用的信息增益不同，它仅考虑正例的信息量，并且用新规则覆盖的正例数作为权重：这是由于关系数据中正例数往往远少于反例数，因此通常对正例应赋予更多的关注.

这实质上与类别不平衡性有关，参见3.6节.

这实质上与类别不平衡性有关，参见3.6节.

在西瓜数据集5.0的例子中，只需给初始的空规则体加入“色泽更深 $( X , Y ) ^ { \mathfrak { n } }$ 或“脐部更凹 $( X , Y ) ^ { \prime \prime }$ ，新规则就能覆盖16个正例和2个反例，所对应的FOIL增益为候选最大值 $1 6 \times ( \log _ { 2 } { \frac { 1 6 } { 1 8 } } - \log _ { 2 } { \frac { 2 5 } { 5 0 } } ) = 1 3 . 2 8$ 假定前者被选中，则得到

$$
\Re { \not \downarrow } \vec { \mathcal { H } } ( X , Y )  \Re { \not \downarrow } \overline { { \not \mp \not \exists } } \deg { \not \propto } ( X , Y ) .
$$

该规则仍覆盖2个反例：“更好(15,1)”与“更好 $( 1 5 , 6 ) ^ { \prime \prime }$ .

$$

该规则仍覆盖2个反例：“更好(15,1)”与“更好 $( 1 5 , 6 ) ^ { \prime \prime }$ . 于是， FOIL 像命题规则学习那样继续增加规则体长度，最终生成合适的单条规则加入规则集.此后，FOIL使用后剪枝对规则集进行优化.

若允许将目标谓词作为候选文字加入规则体，则FOIL能学出递归规则;若允许将否定形式的文字¬f作为候选，则往往能得到更简洁的规则集

FOIL可大致看作命题规则学习与归纳逻辑程序设计之间的过渡，其自顶向下的规则生成过程不能支持函数和逻辑表达式嵌套，因此规则表达能力仍有不足；但它是把命题规则学习过程通过变量替换等操作直接转化为一阶规则学习，因此比一般归纳逻辑程序设计技术更高效

15.5 归纳逻辑程序设计

归纳逻辑程序设计 (Inductive Logic Programming, 简称 ILP) 在一阶规则学习中引入了函数和逻辑表达式嵌套.一方面，这使得机器学习系统具备了更为强大的表达能力；另一方面，ILP可看作用机器学习技术来解决基于背景知识的逻辑程序(logic program)归纳，其学得的“规则”可被 PROLOG 等逻辑程序设计语言直接使用.

然而，函数和逻辑表达式嵌套的引入也带来了计算上的巨大挑战.例如，给定一元谓词P和一元函数 $^ { , f , }$ 它们能组成的文字有 P(X), P(f(X)),

---

## 第 374 页

$P ( f ( f ( X ) ) )$ 等无穷多个，这就使得规则学习过程中可能的候选原子公式有无穷多个.若仍采用命题逻辑规则或FOIL学习那样自顶向下的规则生成过程则在增加规则长度时将因无法列举所有候选文字而失败．实际困难还不止这些，例如计算FOⅡL增益需对规则覆盖的全部正反例计数，而在引入函数和逻辑表达式嵌套之后这也变得不可行.

15.5.1 最小一般泛化

归纳逻辑程序设计采用自底向上的规则生成策略，直接将一个或多个正例所对应的具体事实(grounded fact)作为初始规则，再对规则逐步进行泛化以增加其对样例的覆盖率.泛化操作可以是将规则中的常量替换为逻辑变量，也可以是删除规则体中的某个文字.

以西瓜数据集5.0为例，为简便起见，暂且假定“更好(X,Y)”仅决定于(X,Y)取值相同的关系，正例“更好(1,10)”和“更好(1,15)”所对应的初始规则分别为

这里的数字是瓜的编号

更好(1,10) ← 根蒂更蜷(1,10)∧ 声音更沉(1,10) ∧ 脐部更凹(1,10)

∧触感更硬(1,10);

更好(1,15) ← 根蒂更蜷(1,15) ∧ 脐部更凹(1,15) ∧ 触感更硬(1,15).

显然，这两条规则只对应了特殊的关系数据样例，难以具有泛化能力．因此，我们希望把这样的“特殊”规则转变为更“一般”的规则.为达到这个目的，最基础的技术是“最小一般泛化”(Least General Generalization，简称LGG) [Plotkin, 1970].

给定一阶公式 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 } ,$ LGG先找出涉及相同谓词的文字，然后对文字中每个位置的常量逐一进行考察，若常量在两个文字中相同则保持不变，记为 $\operatorname { L G G } ( t , t ) = t ;$ 否则将它们替换为同一个新变量，并将该替换应用于公式的所有其他位置：假定这两个不同的常量分别为 $s , \ t ,$ 新变量为 $V ,$ 则记为$\operatorname { L G G } ( s , t ) = V$ ，并在以后所有出现 $\operatorname { L G G } ( s , t )$ 的位置用 V来代替.

例如对上面例子中的两条规则，先比较“更好(1,10)”和“更好(1,15)”，由于文字中常量“10”≠“15”，因此将它们都替换为 $\boldsymbol { Y } ,$ 并在 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 }$ 中将其余位置上成对出现的“10”和“15”都替换为 $\boldsymbol { Y } ,$ 得到

更好(1, Y) ←根蒂更蜷 $( 1 , Y ) \wedge$ 声音更沉(1,10)∧ 脐部更凹(1,Y)

∧触感更硬(1,Y);

---

## 第 375 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Re \Re { \mathcal { Y } ( 1 , Y ) }  \# \mathbb { K } \mathbb { H } \mathbb { H } ( 1 , Y ) \land \mathbb { H } \mathbb { H } [ \mathbb { H } ] ( 1 , Y ) \land \mathbb { H } \mathbb { H } \mathbb { H } ( 1 , Y ) .\tag{15.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \mathbb { H } \mathcal { Y } ( X , Y _ { 2 } ) \gets \mathbb { H } \mathbb { K } \mathbb { H } \mathbb { H } ^ { \mathbb { H } } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\wedge \sharp \sharp \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \wedge \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \ ,\tag{15.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \underline { { \sharp } } } \sharp \sharp ( 2 , 1 0 ) \gets \sharp \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \wedge \hbar \sharp \sharp \sharp \underline { { \vrule h \ d _ { 0 } ^ { * } \ d \varphi \ d _ { 0 } ^ { * } \ d _ { 1 } \ d _ { 0 } ^ { * } } } ( 2 , 1 0 ) \wedge \frac { \sharp \sharp } { \lVert \nabla \ j \rVert _ { L ^ { 1 } } ^ { 2 } } \lVert \underline { { \sharp } } \underline { { \sharp } } \underline { { \sharp } } \underline { { \varphi } } \rVert _ { 2 } ( 2 ,

更好(1, Y) ←根蒂更蜷(1,Y) ∧ 脐部更凹(1, Y) ∧ 触感更硬(1,Y).

然后， LGG 忽略 $\mathbf { r } _ { 1 }$ 和 ${ \bf r } _ { 2 }$ 中不含共同谓词的文字，因为若LGG 包含某条公式所没有的谓词，则LGG无法特化为那条公式.容易看出，在这个例子中需忽略“声音更沉(1,10)”这个文字，于是得到的LGG为

$$
\Re \Re { \mathcal { Y } ( 1 , Y ) }  \# \mathbb { K } \mathbb { H } \mathbb { H } ( 1 , Y ) \land \mathbb { H } \mathbb { H } [ \mathbb { H } ] ( 1 , Y ) \land \mathbb { H } \mathbb { H } \mathbb { H } ( 1 , Y ) .\tag{15.4}
$$

式(15.4)仅能判断瓜1是否比其他瓜更好.为了提升其泛化能力，假定另有一条关于瓜2的初始规则

$$
{ \underline { { \sharp } } } \sharp \sharp ( 2 , 1 0 ) \gets \sharp \sharp \sharp \sharp \sharp \sharp \sharp ( 2 ,

1 0 ) \gets \sharp \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \wedge \hbar \sharp \sharp \sharp \underline { { \vrule h \ d _ { 0 } ^ { * } \ d \varphi \ d _ { 0 } ^ { * } \ d _ { 1 } \ d _ { 0 } ^ { * } } } ( 2 , 1 0 ) \wedge \frac { \sharp \sharp } { \lVert \nabla \ j \rVert _ { L ^ { 1 } } ^ { 2 } } \lVert \underline { { \sharp } } \underline { { \sharp } } \underline { { \sharp } } \underline { { \varphi } } \rVert _ { 2 } ( 2 , 1 0 )
$$

$$
\wedge \sharp \sharp \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \wedge \sharp \sharp \sharp \sharp \sharp \sharp ( 2 , 1 0 ) \ ,\tag{15.5}
$$

于是可求取式(15.4)与(15.5)的LGG.

5)的LGG. 注意到文字“更好(2,10)”和“更好 $( 1 , Y ) ^ { \prime \prime }$ 的对应位置同时出现了常量“10”与变量“Y”，于是可令$\operatorname { L G G } ( 1 0 , Y ) = Y _ { 2 } ,$ 并将所有 $^ { \dprime } { 1 0 ^ { \dprime } }$ 与 ${ } ^ { \prime \prime } Y ^ { \prime \prime }$ 成对出现的位置均替换为 $Y _ { 2 } .$ 最后，令 $\operatorname { L G G } ( 2 , 1 ) = X$ 并删去谓词不同的文字，就得到如下这条不包含常量的一般规则：

$$
\begin{array} { r } { \mathbb { H } \mathcal { Y } ( X , Y _ { 2 } ) \gets \mathbb { H } \mathbb { K } \mathbb { H } \mathbb { H } ^ { \mathbb { H } } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) \wedge \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } ( X , Y _ { 2 } ) . }

\end{array}
$$

参阅 [Lavrač and Dze-roski， 1993] 第 3 章.

上面的例子中仅考虑了肯定文字，未使用“¬”符号.实际上LGG还能进行更复杂的泛化操作.此外，上面还假定“更好 $( X , Y ) ^ { \mathfrak { n } }$ 的初始规则仅包含变量同为(X,Y)的关系，而背景知识中往往包含其他一些有用的关系，因此许多ILP 系统采用了不同的初始规则选择方法. 最常用的是 RLGG (Relative LeastGeneral Generalization) [Plotkin，1971]，它在计算 LGG 时考虑所有的背景知识，将样例 e的初始规则定义为 $e \gets K ,$ 其中K是背景知识中所有原子的合取.

容易证明，LGG 是能特化为 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 }$ 的所有一阶公式中最特殊的一个：不存在既能特化为 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 } .$ 也能泛化为它们的LGG的一阶公式 $\mathbf { r } { ' } .$

在归纳逻辑程序设计中，获得LGG之后，可将其看作单条规则加入规则集，最后再用前几节介绍的技术进一步优化，例如对规则集进行后剪枝等.

15.5.2 逆归结

在逻辑学中，“演绎”(deduction)与“归纳”(induction)是人类认识世界的两种基本方式.大致来说，演绎是从一般性规律出发来探讨具体事物，而归纳

---

## 第 376 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = C _ { 1 } \cdot C _ { 2 } \ .\tag{15.8}
$$

[Source visual] 机器学习 周志华.pdf: 图 15.3 归结原理例示
Context: 图15.3给出了归结原理的一个直观例示. 与上面的过程相反，逆归结研究的是在已知C和某个 $C _ { i }$ 的情况下如何得到 $C _ { j } ( i \neq j )$ . 假定已知 C和 $C _ { 1 }$ 求 $C _ { 2 }$ 则由式(15.7)，该过程可表述为

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = ( C _ { 1 } - \{ L \} ) \stackrel { . } { \vee } ( C _ { 2 } - \{ \lnot L \} ) ,\tag{15.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( A \vee B ) - \{ B \} = A ,\tag{15.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C _ { 2 } = ( C - ( C _ { 1 } - \{ L \} ) ) \vee \{ \lnot L \} .\tag{15.9}
$$

十九世纪英国政治经济学家和哲学家 W. S.Jevons通过数理方法论证，最早明确指出归纳是演绎的逆过程.

则是从个别事物出发概括出一般性规律.一般数学定理证明是演绎实践的代表，而机器学习显然是属于归纳的范畴. 1965 年，逻辑学家J. A. Robinson提出，一阶谓词演算中的演绎推理能用一条十分简洁的规则描述，这就是数理逻辑中著名的归结原理(resolution principle) [Robinson, 1965]. 二十多年后，计算机科学家 S. Muggleton 和 W. Buntine 针对归纳推理提出了“逆归结”(inverseresolution) [Muggleton and Buntine, 1988], 这对归纳逻辑程序设计的发展起到了重要作用.

基于归结原理，我们可将貌似复杂的逻辑规则与背景知识联系起来化繁为简；而基于逆归结，我们可基于背景知识来发明新的概念和关系.下面我们先以较为简单的命题演算为例，来看看归结、逆归结是怎么回事.

假定两个逻辑表达式 $C _ { 1 }$ 和 $C _ { 2 }$ 成立，且分别包含了互补项 $L _ { 1 }$ 与 $\boldsymbol { L _ { 2 } } ;$ 不失一般性，令 $L = L _ { 1 } = \neg L _ { 2 } , C _ { 1 } = A \lor L , C _ { 2 } = B \lor \neg L$ .归结原理告诉我们，通过演绎推理能消去L而得到“归结项” $C = A \vee B$ 若定义析合范式的删除操作

$$
( A \vee B ) - \{ B \} = A ,\tag{15.6}
$$

则归结过程可表述为

$$
C = ( C _ { 1 } - \{ L \} ) \stackrel { . }

{ \vee } ( C _ { 2 } - \{ \lnot L \} ) ,\tag{15.7}
$$

简记为

$$
C = C _ { 1 } \cdot C _ { 2 } \ .\tag{15.8}
$$

图15.3给出了归结原理的一个直观例示.

图 15.3 归结原理例示

与上面的过程相反，逆归结研究的是在已知C和某个 $C _ { i }$ 的情况下如何得到 $C _ { j } ( i \neq j )$ . 假定已知 C和 $C _ { 1 }$ 求 $C _ { 2 }$ 则由式(15.7)，该过程可表述为

$$
C _ { 2 } = ( C - ( C _ { 1 } - \{ L \} ) ) \vee \{ \lnot L \} .\tag{15.9}
$$

---

## 第 377 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\# \sharp \mathbb { K } ( \mathrm { i d e n t i f i c a t i o n } ) : \qquad \cdot \qquad \frac { p \gets A \wedge B \quad p \gets A \wedge q } { q \gets B \quad p \gets A \wedge q } .\tag{15.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\# ! \downarrow \langle \chi _ { ( \mathrm { a b s o r p t i o n } ) } : \qquad \begin{array} { c c } { { \qquad } } & { { \qquad \frac { p  A \land B } { p  q \land B } \quad q  A } } \\
 { { \qquad } } & { { \qquad \frac { 1 } { p  q \land B } \quad q  A } } \end{array} .\tag{15.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\vert \rlap / \hbar \sharp \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } \mathbb { H } \mathrm { \sf 4 } \mathrm { 2 ( i n t e r - c o n s t r u c t i o n ) } : \quad \frac { p  A \land B \quad q  A \land C } { p  r \land B \quad r  A \quad q  r \land C } .\tag{15.13}
$$

在逻辑推理实践中如何实现逆归结呢？[Muggleton, 1995]定义了四种完备的逆归结操作.若以规则形式 $p  q$ 等价地表达 $p \lor \neg q ,$ 并假定用小写字母表示逻辑文字、大写字母表示合取式组成的逻辑子句，则这四种操作是：

$$
\# ! \downarrow \langle \chi _ { ( \mathrm { a b s o r p t i o n } ) } : \qquad \begin{array} { c c } { { \qquad } } & { { \qquad \frac { p  A \land B } { p  q \land B } \quad q  A } } \\
 { { \qquad } } & { { \qquad \frac { 1 } { p  q \land B } \quad q  A } } \end{array} .\tag{15.10}
$$

$$
\# \sharp \mathbb { K } ( \mathrm { i d e n t i f i c a t i o n } ) : \qquad \cdot \qquad \frac { p \gets A \wedge B \quad p \gets A \wedge q } { q \gets B \quad p \gets A \wedge q } .\tag{15.11}
$$

$$
\vert \rlap / \hbar \sharp \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A }

\rlap / \hbar \sharp \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt
 { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A }
 \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \math
tt {

{ C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \math
tt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C
 } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { C } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt { A } \mathtt \mathtt { A } \mathtt { A } \mathtt { A } \mathtt \mathtt { A } \
mathtt { A } \mathtt { A } \mathtt \mathtt { A } \mathtt { A } \mathtt \mathtt { C } \mathtt { A } \mathtt \mathtt { A } \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt {

{ C } \mathtt { A } \mathtt \mathtt { A } \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \ma
thtt { A } \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \mathtt \mathtt { A } \mathtt \math
tt\tag{15.12}
$$

$$
\mathbb { E } \mathbb { H } \mathrm { \sf 4 } \mathrm { 2 ( i n t e r - c o n s t r u c t i o n ) } : \quad \frac { p  A \land B \quad q  A \land C } { p  r \land B \quad r  A \quad q  r \land C } .\tag{15.

\tag{15.13}
$$

读作“X推出 $Y ^ { \ast }$

这里我们用 $\textstyle { \frac { X } { Y } }$ 表示X蕴含Y，在数理逻辑里写作 $X \vdash Y$ 上述规则中，X的子句或是Y的归结项，或是Y的某个子句的等价项；而Y中出现的新逻辑文字则可看作通过归纳学到的新命题.

归结、逆归结都能容易地扩展为一阶逻辑形式：与命题逻辑的主要不同之处是，一阶逻辑的归结、逆归结通常需进行合一置换操作.

“置换”(substitution)是用某些项来替换逻辑表达式中的变量. 例如用 $\theta = \{ 1 / X , 2 / Y \}$ 置换 $^ {  } C =$ 色泽更深(X,Y) ∧ 敲声更沉 $( X , Y ) ^ { \prime \prime }$ 可得到${ } ^ { \iint } C ^ { \prime } = C \theta =$ 色泽更深(1,2) ∧敲声更沉 $\left( 1 , 2 \right) ^ { \prime \prime }$ ，其中 $\{ X , Y \}$ 称为θ的作用域(domain).

与代数中的置换类似，一阶逻辑中也有“复合置换”和“逆置换”．例如先用 $\theta = \{ Y / X \}$ 将X替换为Y，再用 $\lambda = \{ 1 / Y \}$ 将Y替换为1,这样的复合操作记为 $\theta \circ \lambda ; \theta$ 的逆置换则记为 $\theta ^ { - 1 } = \{ X / Y \}$

“合一”(unification)是用一种变量置换令两个或多个逻辑表达式相等． 例如对 $^ {  } A =$ 色泽更深 $( 1 , X ) ^ { \dprime }$ 和 $^ { 6 6 } =$ 色泽更深 $( Y , 2 ) ^ { \prime \prime }$ ，可用 $\theta =$ $\{ 2 / X , 1 / Y \}$ 使 ${ } ^ { \iint } A \theta = B \theta =$ 色泽更深 $( 1 , 2 ) ^ { \dprime }$ ；此时称A和B 是“可合一的”(unifiable)，称 θ为A和B的“合一化子”(unifier).若δ是一组一阶逻辑表达式W的合一化子，且对W的任意合一化子θ均存在相应的置换λ使$\theta = \delta \circ \lambda ,

$ 则称δ为W的“最一般合一置换”或“最一般合一化子”(mostgeneral unifier，简记为 MGU)，这是归纳逻辑程序中最重要的概念之一. 例如“色泽更深 $( 1 , Y ) ^ { \prime \prime }$ 和“色泽更深 $( X , Y ) ^ { \prime \prime }$ 能被 $\theta _ { 1 } = \{ 1 / X \} , \theta _ { 2 } = \{ 1 / X , 2 / Y \}$ $\theta _ { 3 } = \left\{ 1 / Z , Z / X \right\}$ 合一，但仅有 $\theta _ { 1 }$ 是它们的 MGU.

一阶逻辑进行归结时，需利用合一操作来搜索互补项 $L _ { 1 }$ 和 $L _ { 2 }$ .对两个一阶逻辑表达式 $C _ { 1 } = A \lor L _ { 1 }$ 和 $C _ { 2 } = B \lor L _ { 2 } ,$ 若存在合一化子θ使 $L _ { 1 } \theta = \lnot L _ { 2 } \theta$

---

## 第 378 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { C _ { 1 } = \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X )  \mathfrak { H } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X ) \wedge \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X ) ; } \\ & { C _ { 2 } = \overrightarrow { \mathfrak { H } } \overrightarrow { \mat

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( C _ { 1 } - \{ L _ { 1 } \} ) \phi _ { 1 } \vdash C \ ,\tag{15.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C ^ { \prime } = \Re \# \vec { \mathcal { H } } ( 1 , Z )  \Re \not \equiv \not { \mathcal { H } } \mathbb { E } \mathbb { E } \mathbb { E } ( 1 , Z ) \wedge q ( M , N ) \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C _ { 2 } = ( C - ( C _ { 1 } - \{ L _ { 1 } \} ) \theta _ { 1 } \lor \{ \lnot L _ { 1 } \theta _ { 1 } \} ) \theta _ { 2 } ^ { - 1 } .\tag{15.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = ( C _ { 1 } - \{ L _ { 1 } \} ) \theta \lor ( C _ { 2 } - \{ L _ { 2 } \} ) \theta \ .\tag{15.14}
$$

则可对其进行归结：

$$
C = ( C _ { 1 } - \{ L _ { 1 } \} ) \theta \lor ( C _ { 2 } - \{ L _ { 2 } \} ) \theta \ .\tag{15.14}
$$

类似的，可利用合一化子对式(15.9)进行扩展得到一阶逻辑的逆归结． 基于式(15.8),定义 $C _ { 1 } = C / C _ { 2 }$ 和 $C _ { 2 } = C / C _ { 1 }$ 为“归结商”(resolution quotient)，于是，逆归结的目标就是在已知C和 $C _ { 1 }$ 时求出归结商 $C _ { 2 }$ 对某个 $L _ { 1 } \in C _ { 1 }$ ，假定 $\phi _ { 1 }$ 是一个置换，它能使

对 $C = A \lor B ,$ 有 $A \vdash C$ 与∃B $( C = A \lor B )$ 等价.

$$
( C _ { 1 } - \{ L _ { 1 } \} ) \phi _ { 1 } \vdash C \ ,\tag{15.15}
$$

这里 $\phi _ { 1 }$ 的作用域是 $C _ { 1 }$ 中所有变量，记为 $\mathrm { v a r s } ( C _ { 1 } )$ ，其作用是使 $C _ { 1 } - \{ L _ { 1 } \}$ 与$C$ 中的对应文字能合一.

令 $\phi _ { 2 }$ 为作用域是 $\operatorname { v a r s } ( L _ { 1 } ) - \operatorname { v a r s } ( C _ { 1 } - \{ L _ { 1 } \} )$ 的置换， $L _ { 2 }$ 为归结商 $C _ { 2 }$ 中将被消去的文字， $\theta _ { 2 }$ 是以 $\mathrm { v a r s } ( L _ { 2 } )$ 为作用域的置换， $\phi _ { 2 }$ 与 $\phi _ { 1 }$ 共同作用于 $L _ { 1 } ,$ 使得 $\lnot L _ { 1 } \phi _ { 1 } \circ \phi _ { 2 } = L _ { 2 } \theta _ { 2 }$ 于是 $\phi _ { 1 } \circ \phi _ { 2 } \circ \theta _ { 2 }$ 为 $\neg L _ { 1 }$ 与 $L _ { 2 }$ 的 MGU.

将前两步的复合置换 $\phi _ { 1 } \circ \phi _ { 2 }$ 记为 $\theta _ { 1 }$ ，用 $\theta _ { 2 } ^ { - 1 }$ 表示 $\theta _ { 2 }$ 的逆置换，则有$( \neg L _ { 1 } \theta _ { 1 } ) \theta _ { 2 } ^ { - 1 } = L _ { 2 }$ .于是，类似于式(15.9)，一阶逆归结是

$$
C _ { 2 } = ( C - ( C _ { 1 } - \{ L _ { 1 } \} ) \theta _ { 1 } \lor \{ \lnot L _ { 1 } \theta _ { 1 } \} ) \theta _ { 2 } ^ { - 1 } .\tag{15.16}
$$

在一阶情形下 $L _ { 1 }$ 、 $L _ { 2 }$ 、 $\theta _ { 1 }$ 和 $\theta _ { 2 }$ 的选择通常都不唯一，这时需通过一些其他的判断标准来取舍，例如覆盖率、准确率、信息熵等.

以西瓜数据集5.0为例，假定我们通过一些步骤已得到规则

$$
\begin{array} { r l } & { C _ { 1 } = \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X )  \mathfrak { H } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X ) \wedge \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , X ) ; } \\
 & { C _ { 2 } = \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { H } } ( 1 , Y )  \mathfrak { H } \overrightarrow { \mathfrak { H } } \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { H } } ( 1 , Y ) \wedge \overrightarrow { \mathfrak { m } } \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { L } } \overrightarrow { \mathfrak { H } } ( 1 , Y ) . }

\end{array}
$$

容易看出它们是 ${ } ^ { \omega } p \gets A \land B ^ { \prime \prime }$ 和 ${ } ^ { \omega } p \gets A \land C ^ { \prime \prime }$ 的形式，于是可使用内构操作式(15.12) 来进行逆归结． 由于 $C _ { 1 } , C _ { 2 }$ 中的谓词都是二元的，为保持新规则描述信息的完整性，我们创造一个新的二元谓词 $q ( M , N )$ ，并根据式(15.12)得到

$$
C ^ { \prime } = \Re \# \vec { \mathcal { H } } ( 1 , Z )  \Re \not \equiv \not { \mathcal { H } } \mathbb { E } \mathbb { E } \mathbb { E } ( 1 , Z ) \wedge q ( M , N ) \ ,
$$

式(15.12) 中横线下方的另两项分别是 $C _ { 1 } / C ^ { \prime }$ 和 $C _ { 2 } / C ^ { \prime }$ 的归结商．对 $C _ { 1 } / C ^ { \prime }$ 容易发现 $C ^ { \prime }$ 中通过归结消去 $L _ { 1 }$ 的选择可以有“一根蒂更蜷 $( 1 , Z ) ^ { \dprime }$ 和$\ " \neg q ( M ,

Z ) ^ { \dprime }$ 和$\ " \neg q ( M , N ) \ "$ ．q是新发明的谓词，迟早需学习一条新规则 $^ { \boldsymbol { \omega } } q ( \boldsymbol { M } , \boldsymbol { N } ) \gets ? ^ { \boldsymbol { \mathfrak { n } } }$ 来定义它；根据奥卡姆剃刀原则，同等描述能力下学得的规则越少越好，因此我们将 $\neg q ( M , N )$ 作为 $L _ { 1 }$ .由式(15.16)，存在解: $L _ { 2 } \ = \ q ( 1 , S )$ $\phi _ { 1 } = \{ X / Z \} , \ \phi _ { 2 } = \{ 1 / M , X / N \} , \ \theta _ { 2 } = \{ X / S \}$ ． 通过简单的演算即可求出归结商为 $^ { \alpha } q ( 1 , S ) $ 纹理更清 $( 1 , S ) ^ { \prime \prime }$ 类似地可求出 $C _ { 2 } / C ^ { \prime }$ 的归结商$^ { \mathfrak { a } } q ( 1 , T )$ ←敲声更沉(1,T)”.

---

## 第 379 页

逆归结的一大特点是能自动发明新谓词，这些新谓词可能对应于样例属性和背景知识中不存在的新知识，对知识发现与精化有重要意义.但自动发明的新谓词究竟对应于什么语义，例如 $" q "$ 意味着“更新鲜”？“更甜”？“更多日晒”？……这只能通过使用者对任务领域的进一步理解才能明确.

上面的例子中我们只介绍了如何基于两条规则进行逆归结．在现实任务中，ILP系统通常先自底向上生成一组规则，然后再结合最小一般泛化与逆归结做进一步学习.

15.6 阅读材料

规则学习是“符号主义学习”(symbolism learning)的主要代表，是最早开始研究的机器学习技术之一 [Michalski, 1983]. [Fürnkranz et al., 2012] 对规则学习做了比较全面的总结.

[Fürnkranz et al., 2012] 对规则学习做了比较全面的总结.

序贯覆盖是规则学习的基本框架，最早在 [Michalski, 1969] 的 AQ 中被提出，AQ 后来发展成一个算法族，其中比较著名的有 AQ15 [Michalski et al.,1986]、AQ17-HCI [Wnek and Michalski,1994] 等. 受计算能力的制约，早期AQ在学习时只能随机挑选一对正反例作为种子开始训练，样例选择的随机性导致 AQ 学习效果不稳定. PRISM [Cendrowska, 1987]解决了这个问题，该算法最早采用自顶向下搜索，并显示出规则学习与决策树学习相比的优点：决策树试图将样本空间划分为不重叠的等价类，而规则学习并不强求这一点，因此后者学得的模型能有更低的复杂度.虽然PRISM的性能不如 AQ，因此在当时反响不大，但今天来看，它是规则学习领域发展的重要一步.

CN2 [Clark and Niblett, 1989] 采用集束搜索，是最早考虑过拟合问题的规则学习算法. [Fürnkranz, 1994]显示出后剪枝在缓解规则学习过拟合中的优势.RIPPER[Cohen, 1995]是命题规则学习技术的高峰，它融合了该领域的许多技巧，使规则学习在与决策树学习的长期竞争中首次占据上风，作者主页上的C语言RIPPER版本至今仍代表着命题规则学习的最高水平.

关系学习的研究一般认为始于[Winston,1970]；由于命题规则学习很难完成此类任务，一阶规则学习开始得以发展.FOIL通过变量替换等操作把命题规则学习转化为一阶规则学习，该技术至今仍有使用，例如2010年卡耐基梅隆大学开展的“永动语言学习”(Never-Ending Language Learning，简称 NELL)计划即采用FOIL 来学习自然语言中的语义关系[Carlson et al., 2010].

很多文献将所有的一阶规则学习方法都划入归纳逻辑程序设计的范畴，本书则是作了更为严格的限定.

奥卡姆剃刀原则参见1.4 节.

AQ 是 Algorithm Quasi-optimal 的缩写.

决策树的每个叶结点对应一个等价类.

WEKA 中有 PRISM 的实现.

RIPPER 达到了比 C4.5决策树既快又好的效果.

---

## 第 380 页

[Muggleton，1991]提出了“归纳逻辑程序设计”(ILP)这个术语，在GOLEM [Muggleton and Feng, 1990] 中克服了许多从命题逻辑过渡到一阶逻辑学习的困难，并确立了自底向上归纳的ILP框架． 最小一般泛化(LGG)最早由 [Plotkin, 1970] 提出, GOLEM 则使用了 RLGG. PROGOL [Muggleton,1995] 将逆归结改进为逆蕴含(inverse entailment)并取得了更好效果. 新谓词发明方面近年有一些新进展 [Muggleton and Lin, 2013]. 由于 ILP 学得的规则几乎能直接被 PROLOG 等逻辑程序解释器调用，而 PROLOG 在专家系统中常被使用，因此ILP成为连接机器学习与知识工程的重要桥梁.PROGOL[Muggleton, 1995] 和 ALEPH [Srinivasan, 1999] 是应用广泛的 ILP 系统，其基本思想已在本章关于 ILP 的部分有所体现.

Datalog [Ceri et al., 1989] 则对数据库领域产生了很大影响，例如甚至影响了 SQL 1999 标准和 IBM DB2. ILP方面的重要读物有 [Muggleton, 1992; Lavrač and Dzeroski, 1993]，并且有专门的国际归纳逻辑程序设计会议(ILP).

ILP复杂度很高，虽在生物数据挖掘和自然语言处理等任务中取得一些成功 [Bratko and Muggleton, 1995]，但问题规模稍大就难以处理，因此，这方面的研究在统计学习兴起后受到一定抑制.近年来随着机器学习技术进入更多应用领域，在富含结构信息和领域知识的任务中，逻辑表达的重要性逐渐凸显出来，因此出现了一些将规则学习与统计学习相结合的努力，例如试图在归纳逻辑程序设计中引入概率模型的“概率归纳逻辑程序设计”(probabilisticILP) [De Raedt et al.,

, 2008]、给贝叶斯网中的结点赋予逻辑意义的“关系贝叶斯网”(relational Bayesian network) [Jaeger, 2002]等.事实上，将关系学习与统计学习相结合是机器学习发展的一大趋势，而概率归纳逻辑程序设计是其中的重要代表，其他重要代表还有概率关系模型 [Friedman et al.,1999]、贝叶斯逻辑程序(Bayesian Logic Program) [Kersting et al., 2000]、马尔可夫逻辑网(Markovlogic network) [Richardson and Domingos, 2006] 等，统称为“统计关系学习”(statistical relational learning) [Getoor and Taskar, 2007].

知识工程与专家系统参见1.5节.

---

## 第 381 页

西瓜数据集 2.0 见 p.76表4.1.

习题

15.1对西瓜数据集2.0,允许使用否定形式的文字，试基于自顶向下的策略学出命题规则集.

15.2 对西瓜数据集2.0，在学习过程中可通过删去文字、将常量替换为变量来进行规则泛化，试基于自底向上的策略学出命题规则集.

15.3 从网上下载或自已编程实现 RIPPER 算法，并在西瓜数据集2.0 上学出规则集.

15.4 规则学习也能对缺失数据进行学习. 试模仿决策树的缺失值处理方法，基于序贯覆盖在西瓜数据集2.0α上学出命题规则集.

15.5从网上下载或自己编程实现 RIPPER算法，允许使用否定形式的文字，在西瓜数据集5.0上学出一阶规则集.

15.6对西瓜数据集5.0,试利用归纳逻辑程序学习概念“更坏 $( X , Y ) ^ { \prime \prime }$

15.7试证明：对于一阶公式 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 } ,$ 不存在既能特化为 $\mathbf { r } _ { 1 }$ 和 $\mathbf { r } _ { 2 }$ 、也能泛化为它们的LGG的一阶公式 $\mathbf { r } { ' } .$

15.8 试生成一个西瓜数据集 5.0的LGG 集合.

15.9\*一阶原子公式是一种递归定义的公式，形如 $P ( t _ { 1 } , t _ { 2 } , \ldots , t _ { n } )$ ，其中 $P$ 是谓词或函数符号， $t _ { i }$ 称为“项”，可以是逻辑常量、变量或者其他原子公式. 对一阶原子公式 $E _ { i }$ 的集合 $S = \{ E _ { 1 } , E _ { 2 } , \dots , E _ { n } \}$ ，试设计一个算法求解其MGU.

15.10\*基于序贯覆盖的规则学习算法在学习下一条规则前，会将已被当前规则集所覆盖的样例从训练集中删去．这种贪心策略使得后续学习过程仅需关心以往未覆盖的样例，在判定规则覆盖率时不需考虑前后规则间的相关性；但该策略使得后续学习过程所能参考的样例越来越少.试设计一种不删除样例的规则学习算法.

西瓜数据集 2.0α见 p.86表 4.4.

在S 无法合一时输出“无解”.

---

## 第 382 页

参考文献

Bratko, I. and S. Muggleton. (1995). "Applications of inductive logic programming." Communicantions of the ACM, 38(11):65–70.
Brunk, C. A. and M. J. Pazzani. (1991). “An investigation of noise-tolerant relational concept learning algorithms." In Proceedings of the 8th International Workshop on Machine Learning (IWML), 389–393, Evanston, IL.
Carlson, A., J. Betteridge, B. Kisiel, B. Settles, E. R. Hruschka, and T. M. Mitchell. (2010). "Toward an architecture for never-ending language learning." In Proceedings of the 24th AAAI Conference on Artificial Intelligence (AAAI), 1306–1313, Atlanta, GA.
Cendrowska, J. (1987). "PRISM: An algorithm for inducing modular rules." International Journal of Man-Machine Studies, 27(4):349–370.
Ceri, S., G. Gottlob, and L. Tanca. (1989). "What you always wanted to know about Datalog (and never dared to ask)."IEEE Transactions on Knowledge and Data Engineering, 1(1):146–166.
Clark, P. and T. Niblett. (1989). "The CN2 induction algorithm." Machine Learning, 3(4):261–283.
Cohen, W. W. (1995). "Fast effective rule induction." In Proceedings of the 12th International Conference on Machine Learning (ICML), 115–123, Tahoe, CA.

Cohen, W. W. (1995). "Fast effective rule induction." In Proceedings of the 12th International Conference on Machine Learning (ICML), 115–123, Tahoe, CA.
De Raedt, L., P. Frasconi, K. Kersting, and S. Muggleton, eds. (2008). Probabilistic Inductive Logic Programming: Theory and Applications. Springer, Berlin.
Friedman, N., L. Getoor, D. Koller, and A Pfeffer. (1999). "Learning probabilistic relational models." In Proceedings of the 16th International Joint Conference on Artificial Intelligence (IJCAI), 1300–1307, Stockholm, Sweden.
Fürnkranz, J. (1994). “Top-down pruning in relational learning." In Proceedings of the 11th European Čonference on Artificial Intelligence (ECAI), 453– 457, Amsterdam, The Netherlands.
Fürnkranz, J., D. Gamberger, and N. Lavrač. (2012). Foundations of Rule Learning. Springer, Berlin.

---

## 第 383 页

Fürnkranz, J. and G. Widmer. (1994). "Incremental reduced error pruning." In Proceedings of the 11th International Conference on Machine Learning (ICML), 70–77, New Brunswick, NJ.
Getoor, L. and B. Taskar. (2007). Introduction to Statistical Relational Learning. MIT Press, Cambridge, MA.
Jaeger, M. (2002). "Relational Bayesian networks: A survey." Electronic Transactions on Artificial Intelligence, 6:Article 15.
Kersting, K., L. De Raedt, and S. Kramer. (2000). "Interpreting Bayesian logic programs." In Proceedings of the AAAI'2000 Workshop on Learning Statistical Models from Relational Data, 29–35, Austin, TX.
Lavrač, N. and S. Dzeroski. (1993). Inductive Logic Programming: Techniques and Applications. Ellis Horwood, New York, NY.
Michalski, R. S. (1969). "On the quasi-minimal solution of the general covering problem." In Proceedings of the 5th International Symposium on Information Processing (FCIP), volume A3, 125–128, Bled, Yugoslavia.
Michalski, R. S. (1983). "A theory and methodology of inductive learning." In Machine Learning: An Artificial Intelligence Approach (R. S. Michalski, J. Carbonell, and T. Mitchell, eds.), 111–161, Tioga, Palo Alto, CA.
Michalski, R. S., I. Mozetic, J. Hong, and N. Lavrač. (1986).

), 111–161, Tioga, Palo Alto, CA.
Michalski, R. S., I. Mozetic, J. Hong, and N. Lavrač. (1986). "The multi-purpose incremental learning system AQ15 and its testing application to three medical domains." In Proceedings of the 5th National Conference on Artificial Intelligence (AAAI), 1041–1045, Philadelphia, PA.
Muggleton, S. (1991). "Inductive logic programming." New Generation Computing, 8(4):295–318.
Muggleton, S., ed. (1992). Inductive Logic Programming. Academic Press, Lon-don, UK.
Muggleton, S. (1995). "Inverse entailment and Progol." New Generation Computing, 13(3-4):245–286.
Muggleton, S. and W. Buntine. (1988). "Machine invention of first order predicates by inverting resolution." In Proceedings of the 5th International Workshop on Machine Learning (IWML), 339–352, Ann Arbor, MI.
Muggleton, S. and C. Feng. (1990). "Efficient induction of logic programs."

---

## 第 384 页

In Proceedings of the 1st International Workshop on Algorithmic Learning Theory (ALT), 368–381, Tokyo, Japan.
Muggleton, S. and D. Lin. (2013). "Meta-interpretive learning of higher-order dyadic datalog: Predicate invention revisited." In Proceedings of the 23rd International Joint Conference on Artificial Intelligence (IJCAI), 1551–1557, Beijing, China.
Plotkin, G. D. (1970). "A note on inductive generalization." In Machine Intelligence 5 (B. Meltzer and D. Mitchie, eds.), 153–165, Edinburgh University Press, Edinburgh, Scotland.
Plotkin, G. D. (1971). "A further note on inductive generalization." In Machine Intelligence 6 (B. Meltzer and D. Mitchie, eds.), 107–124, Edinburgh University Press, Edinburgh, Scotland.
Quinlan, J. R. (1990). "Learning logical definitions from relations." Machine Learning, 5(3):239–266
Richardson, M. and P. Domingos. (2006). "Markov logic networks." Machine Learning, 62(1-2):107–136.
Robinson, J. A. (1965). "A machine-oriented logic based on the resolution principle." Journal of the ACM, 12(1):23–41.
Srinivasan,A.(1999)."The Aleph manual." http://www.cs.ox.ac.uk/activities/ machlearn/Aleph/aleph.html.
Winston, P. H. (1970). Learning structural descriptions from examples. Ph.D. thesis, Department of Electrical Engineering, MIT, Cambridge, MA.

Winston, P. H. (1970). Learning structural descriptions from examples. Ph.D. thesis, Department of Electrical Engineering, MIT, Cambridge, MA.
Wnek, J. and R. S. Michalski. (1994). "Hypothesis-driven constructive induction in AQ17-HCI: A method and experiments." Machine Learning, 2(14): 139-168.

---

## 第 385 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: AQ系列算法是规则学习研究早期的重要成果，主要发明人是机器学习先驱、美籍波兰裔科学家雷萨德·迈克尔斯基 (Ryszard S. Michalski, 1937—2007). 迈克尔斯基出生在波兰卡鲁兹，1969年在波兰获得计算机科学博士学位，同年在南斯拉夫布莱德(Bled，现属斯

[图像描述] part03_af23d76ecc88f1ffb568936dc8e599689ab97614611f7075bb6c6410ec12b69d.jpg

黑白男性半身肖像：人物短发、肤色较深，身穿深色西装并系浅色领带，正面朝向镜头，背景为浅色网点，照片四周有粗黑边框。

休息一会儿

小故事：机器学习先驱雷萨德·迈克尔斯基

AQ系列算法是规则学习研究早期的重要成果，主要发明人是机器学习先驱、美籍波兰裔科学家雷萨德·迈克尔斯基 (Ryszard S. Michalski, 1937—2007).



迈克尔斯基出生在波兰卡鲁兹，1969年在波兰获得计算机科学博士学位，同年在南斯拉夫布莱德(Bled，现属斯

洛文尼亚)举行的 FCIP 会议上发表了 AQ. 1970 年他前往美国 UIUC 任教，此后在美国进一步发展了AQ系列算法．迈克尔斯基是机器学习领域的主要奠基人之一.1980 年他与 J. G. Carbonell、T.

Mitchell一起在卡耐基梅隆大学组织了第一次机器学习研讨会，1983、1985年又组织了第二、三次，这个系列研讨会后来发展成国际机器学习会议(ICML)；1983年，迈克尔斯基作为第一主编出版了《机器学习：一种人工智能途径》这本机器学习史上里程碑性质的著作；1986 年Machine Learning 创刊，迈克尔斯基是最初的三位编辑之一. 1988年他将研究组迁到乔治梅森大学，使该校成为机器学习早期发展的一个重镇.

卡鲁兹(Kalusz)在历史上先后属于波兰、俄罗斯、德国、乌克兰等国.

参见1.5节.

---

## 第 386 页

[Unsearchable PDF page 386]

---

## 第 387 页

[Source visual] 机器学习 周志华.pdf: 图 16.1 强化学习图示
Context: 我们考虑一下如何种西瓜．种瓜有许多步骤，从一开始的选种，到定期浇水、施肥、除草、杀虫，经过一段时间才能收获西瓜．通常要等到收获后，我们才知道种出的瓜好不好.若将得到好瓜作为辛勤种瓜劳动的奖赏，则在种瓜过程中当我们执行某个操作(例如，施肥)时，并不能立即获得这个最终奖赏，甚至难以判断当前操作对最终奖赏的影响，仅能得到一个当前反馈(例如，瓜苗看起来更健壮了).

我们需多次种瓜，在种瓜过程中不断摸索，然后才能总结出较好的种瓜策略.这个过程抽象出来，就是“强化学习”(reinforcement learning). 图16.1给出了强化学习的一个简单图示. 强化学习任务通常用马尔可夫决策过程(Markov Decision Process， 简称 MDP)来描述: 机器处于环境 E 中，状态空间为X，其中每个状态 $x \in X$ 是机器感知到的环境的描述，如在种瓜任务上这就是当前瓜苗长势的描述;机器能采取的动作构成了动作空间A，如种瓜过程中有浇水、施不同的肥、使用不同的农药等多种可供选择的动作；若某个动作 $a \in A$ 作用在当前状态x上，则潜在的转移函数P将使得环境从当前状态按某种

第16 章 强化学习

16.1 任务与奖赏

我们考虑一下如何种西瓜．种瓜有许多步骤，从一开始的选种，到定期浇水、施肥、除草、杀虫，经过一段时间才能收获西瓜．通常要等到收获后，我们才知道种出的瓜好不好.若将得到好瓜作为辛勤种瓜劳动的奖赏，则在种瓜过程中当我们执行某个操作(例如，施肥)时，并不能立即获得这个最终奖赏，甚至难以判断当前操作对最终奖赏的影响，仅能得到一个当前反馈(例如，瓜苗看起来更健壮了). 我们需多次种瓜，在种瓜过程中不断摸索，然后才能总结出较好的种瓜策略.这个过程抽象出来，就是“强化学习”(reinforcement learning).

图 16.1 强化学习图示

图16.1给出了强化学习的一个简单图示.

图 16.1 强化学习图示

图16.1给出了强化学习的一个简单图示. 强化学习任务通常用马尔可夫决策过程(Markov Decision Process， 简称 MDP)来描述: 机器处于环境 E 中，状态空间为X，其中每个状态 $x \in X$ 是机器感知到的环境的描述，如在种瓜任务上这就是当前瓜苗长势的描述;

机器能采取的动作构成了动作空间A，如种瓜过程中有浇水、施不同的肥、使用不同的农药等多种可供选择的动作；若某个动作 $a \in A$ 作用在当前状态x上，则潜在的转移函数P将使得环境从当前状态按某种概率转移到另一个状态，如瓜苗状态为缺水，若选择动作浇水，则瓜苗长势会发生变化，瓜苗有一定的概率恢复健康，也有一定的概率无法恢复；在转移到另一个状态的同时，环境会根据潜在的“奖赏”(reward)函数R反馈给机器一个奖赏，如保持瓜苗健康对应奖赏+1，瓜苗凋零对应奖赏-10，最终种出了好瓜对应奖赏+100.综合起来，强化学习任务对应了四元组 $E = \langle X , A , P ,

综合起来，强化学习任务对应了四元组 $E = \langle X , A , P , R \rangle$ 其中 $P : X \times A \times X \mapsto$ R指定了状态转移概率， $R : X \times A \times X \mapsto$ R指定了奖赏；在有的应用中，奖赏函数可能仅与状态转移有关，即 $R : X \times X \mapsto$ R.

图16.2给出了一个简单例子：给西瓜浇水的马尔可夫决策过程.该任务中只有四个状态(健康、缺水、溢水、凋亡)和两个动作(浇水、不浇水)，在每一步转移后，若状态是保持瓜苗健康则获得奖赏1,瓜苗缺水或溢水奖赏为-1,这时通过浇水或不浇水可以恢复健康状态，当瓜苗凋亡时奖赏是最小值-100且无法恢复.图中箭头表示状态转移，箭头旁的 $a , p , r$ 分别表示导致状态转移的动作、转移概率以及返回的奖赏．容易看出，最优策略在“健康”状态选择动作“浇水”、在“溢水”状态选择动作“不浇水”、在“缺水”状态选择动作“浇水”、在“凋亡”状态可选择任意动作.

亦称“再励学习”.

---

## 第 388 页

[Source visual] 机器学习 周志华.pdf: 图 16.2 给西瓜浇水问题的马尔可夫决策过程
Context: 亦称“再励学习”.

图 16.2 给西瓜浇水问题的马尔可夫决策过程



需注意“机器”与“环境”的界限，例如在种西瓜任务中，环境是西瓜生长的自然世界；在下棋对弈中，环境是棋盘与对手；在机器人控制中，环境是机器人的躯体与物理世界．总之，在环境中状态的转移、奖赏的返回是不受机器控制的，机器只能通过选择要执行的动作来影响环境，也只能通过观察转移后的状态和返回的奖赏来感知环境.

机器要做的是通过在环境中不断地尝试而学得一个“策略”(policy)π，根据这个策略，在状态x下就能得知要执行的动作 $a = \pi ( x )$ ，例如看到瓜苗状态是缺水时，能返回动作“浇水”．策略有两种表示方法：一种是将策略表示为函数 $\pi : X \mapsto A ,$ 确定性策略常用这种表示；另一种是概率表示π： $X \times A \mapsto$ R,随机性策略常用这种表示， $\pi ( x ,

随机性策略常用这种表示， $\pi ( x , a )$ 为状态x下选择动作a的概率，这里必须有$\begin{array} { r } { \sum _ { a } \pi ( x , a ) = 1 } \end{array}$

策略的优劣取决于长期执行这一策略后得到的累积奖赏，例如某个策略使得瓜苗枯死，它的累积奖赏会很小，另一个策略种出了好瓜，它的累积奖赏会很大.在强化学习任务中，学习的目的就是要找到能使长期累积奖赏最大化的策略.长期累积奖赏有多种计算方式，常用的有“T步累积奖赏”E[ $\scriptstyle \sum _ { t = 1 } ^ { T }$ rt]和“γ折扣累积奖赏”E $\textstyle \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } r _ { t + 1 } ]$ ，其中 $r _ { t }$ 表示第t步获得的奖赏值，E表示对所有随机变量求期望

---

## 第 389 页

读者也许已经感觉到强化学习与监督学习的差别.若将这里的“状态”对应为监督学习中的“示例”、“动作”对应为“标记”，则可看出，强化学习中的“策略”实际上就相当于监督学习中的“分类器”(当动作是离散的)或“回归器”(当动作是连续的)，模型的形式并无差别.但不同的是，在强化学习中并没有监督学习中的有标记样本(即“示例-标记”对)，换言之，没有人直接告诉机器在什么状态下应该做什么动作，只有等到最终结果揭晓，才能通过“反思”之前的动作是否正确来进行学习.因此，强化学习在某种意义上可看作具有“延迟标记信息”的监督学习问题.

16.2 K-摇臂赌博机

16.2.1 探索与利用

与一般监督学习不同，强化学习任务的最终奖赏是在多步动作之后才能观察到，这里我们不妨先考虑比较简单的情形：最大化单步奖赏，即仅考虑一步操作.需注意的是，即便在这样的简化情形下，强化学习仍与监督学习有显著不同，因为机器需通过尝试来发现各个动作产生的结果，而没有训练数据告诉机器应当做哪个动作

欲最大化单步奖赏需考虑两个方面：一是需知道每个动作带来的奖赏，二是要执行奖赏最大的动作.若每个动作对应的奖赏是一个确定值，那么尝试一遍所有的动作便能找出奖赏最大的动作.然而，更一般的情形是，一个动作的奖赏值是来自于一个概率分布，仅通过一次尝试并不能确切地获得平均奖赏值.

实际上，单步强化学习任务对应了一个理论模型，即“K-摇臂赌博机”(Karmed bandit). 如图 16.3 所示，K-摇臂赌博机有 K 个摇臂，赌徒在投入一个硬币后可选择按下其中一个摇臂，每个摇臂以一定的概率吐出硬币，但这个概率赌徒并不知道.赌徒的目标是通过一定的策略最大化自己的奖赏，即获得最多的硬币.

若仅为获知每个摇臂的期望奖赏，则可采用“仅探索”(exploration-only)法:将所有的尝试机会平均分配给每个摇臂(即轮流按下每个摇臂)，最后以每个摇臂各自的平均吐币概率作为其奖赏期望的近似估计.若仅为执行奖赏最大的动作，则可采用“仅利用”(exploitation-only)法:按下目前最优的(即到目前为止平均奖赏最大的)摇臂，若有多个摇臂同为最优，则从中随机选取一个显然，“仅探索”法能很好地估计每个摇臂的奖赏，却会失去很多选择最优摇臂的机会；“仅利用”法则相反，它没有很好地估计摇臂期望奖赏，很可能经常选不到最优摇臂．因此，这两种方法都难以使最终的累积奖赏最大化

亦称“K-摇臂老虎 机”.

---

## 第 390 页

[Source visual] 机器学习 周志华.pdf: 图 16.3 K-摇臂赌博机图示
Context: 亦称“K-摇臂老虎 机”.

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q ( k ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } v _ { i } \ .\tag{16.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q _ { n } ( k ) = { \frac { 1 } { n } } { \big ( } ( n - 1 ) \times Q _ { n - 1 } ( k ) + v _ { n } { \big ) }\tag{16.2}
$$

图 16.3 K-摇臂赌博机图示



事实上，“探索”(即估计摇臂的优劣)和“利用”(即选择当前最优摇臂)这两者是矛盾的，因为尝试次数(即总投币数)有限，加强了一方则会自然削弱另一方，这就是强化学习所面临的“探索-利用窘境”(Exploration-Exploitation dilemma). 显然，欲累积奖赏最大，则必须在探索与利用之间达成较好的折中.

16.2.2 e-贪心

ε-贪心法基于一个概率来对探索和利用进行折中：每次尝试时，以∈的概率进行探索，即以均匀概率随机选取一个摇臂；以1－∈的概率进行利用，即选择当前平均奖赏最高的摇臂(若有多个，则随机选取一个).

令 $Q ( k )$ 记录摇臂k的平均奖赏．若摇臂k被尝试了n次，得到的奖赏为$v _ { 1 } , v _ { 2 } , \ldots , v _ { n } ,

v _ { 2 } , \ldots , v _ { n } ,$ 则平均奖赏为

$$
Q ( k ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } v _ { i } \ .\tag{16.1}
$$

若直接根据式(16.1)计算平均奖赏，则需记录n个奖赏值.显然，更高效的做法是对均值进行增量式计算，即每尝试一次就立即更新 $Q ( k )$ .不妨用下标来表示尝试的次数，初始时 $Q _ { 0 } ( k ) = 0$ 对于任意的 $n \geqslant 1$ ，若第n-1次尝试后的平均奖赏为 $Q _ { n - 1 } ( k )$ ，则在经过第n次尝试获得奖赏 $v _ { n }$ 后，平均奖赏应更新为

$$
Q _ { n } ( k ) = { \frac { 1 } { n } } { \big ( } ( n - 1 ) \times Q _ { n - 1 } ( k ) + v _ { n } { \big ) }\tag{16.2}
$$

---

## 第 391 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
= Q _ { n - 1 } ( k ) + { \frac { 1 } { n } } { \big ( } v _ { n } - Q _ { n - 1 } ( k ) { \big ) } \ .\tag{16.3}
$$

$$
= Q _ { n - 1 } ( k ) + { \frac { 1 } { n } } { \big ( } v _ { n } - Q _ { n - 1 } ( k ) { \big ) } \ .\tag{16.3}
$$

这样，无论摇臂被尝试多少次都仅需记录两个值:已尝试次数n-1和最近平均奖赏 $Q _ { n - 1 } ( k )$ . ∈-贪心算法描述如图16.4所示.

若摇臂奖赏的不确定性较大，例如概率分布较宽时，则需更多的探索，此时需要较大的∈值；若摇臂的不确定性较小，例如概率分布较集中时，则少量的尝试就能很好地近似真实奖赏，此时需要的∈较小．通常令∈取一个较小的常数如0.1或0.01. 然而，若尝试次数非常大，那么在一段时间后，摇臂的奖赏都能很好地近似出来，不再需要探索，这种情形下可让∈随着尝试次数的增加而逐渐减小，例如令 $\epsilon = 1 / \sqrt { t }$

16.2.3 Softmax

Softmax算法基于当前已知的摇臂平均奖赏来对探索和利用进行折中．若各摇臂的平均奖赏相当，则选取各摇臂的概率也相当；若某些摇臂的平均奖赏明显高于其他摇臂，则它们被选取的概率也明显更高.

---

## 第 392 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( k ) = \frac { e ^ { \frac { Q ( k ) } { \tau } } } { \displaystyle { \sum _ { i = 1 } ^ { K } e ^ { \frac { Q ( i ) } { \tau } } } } ,\tag{16.4}
$$

Softmax算法中摇臂概率的分配是基于 Boltzmann 分布

$$
P ( k ) = \frac { e ^ { \frac { Q ( k ) } { \tau } } } { \displaystyle { \sum _ { i = 1 } ^ { K } e ^ { \frac { Q ( i ) } { \tau } } } } ,\tag{16.4}
$$

其中，Q(i) 记录当前摇臂的平均奖赏; $\tau > 0$ 称为“温度”，τ越小则平均奖赏高的摇臂被选取的概率越高. τ趋于0时 Softmax将趋于“仅利用”，τ趋于无穷大时 Softmax则将趋于“仅探索”.Softmax算法描述如图16.5所示.



e-贪心算法与 Softmax算法孰优孰劣，主要取决于具体应用． 为了更直观地观察它们的差别，考虑一个简单的例子：假定2-摇臂赌博机的摇臂1以0.4的概率返回奖赏1,以0.6 的概率返回奖赏 $0 ;$ 摇臂2以0.2的概率返回奖赏1，以0.8的概率返回奖赏0.

图16.6显示了不同算法在不同参数下的平均累积奖赏，其中每条曲线对应于重复1000次实验的平均结果.可以看出，Softmax$( \tau = 0 . 0 1 )$ 的曲线与“仅利用”的曲线几乎重合.

对于离散状态空间、离散动作空间上的多步强化学习任务，一种直接的办法是将每个状态上动作的选择看作一个K-摇臂赌博机问题，用强化学习任务的累积奖赏来代替K-摇臂赌博机算法中的奖赏函数，即可将赌博机算法用于每个状态：对每个状态分别记录各动作的尝试次数、当前平均累积奖赏等信息，基于赌博机算法选择要尝试的动作.然而这样的做法有很多局限，因为它没

第 4 行中式(16.4)的参数.Q(i) 和 count(i) 分别记录摇臂i的平均奖赏和选中次数.本次尝试的奖赏值.式(16.2)更新平均奖赏.

---

## 第 393 页

[Source visual] 机器学习 周志华.pdf: 图16.6 不同算法在2-摇臂赌博机上的性能比较
Context: 16.4节将讨论模型未知 情形. 有考虑强化学习任务马尔可夫决策过程的结构．在16.3节将会看到，若能有效考虑马尔可夫决策过程的特性，则可有更聪明的办法.

16.4节将讨论模型未知 情形.



有考虑强化学习任务马尔可夫决策过程的结构．在16.3节将会看到，若能有效考虑马尔可夫决策过程的特性，则可有更聪明的办法.

16.3 有模型学习

考虑多步强化学习任务，暂且先假定任务对应的马尔可夫决策过程四元组$E = \langle X , A , P , R \rangle$ 均为已知，这样的情形称为“模型已知”，即机器已对环境进行了建模，能在机器内部模拟出与环境相同或近似的状况．在已知模型的环境中学习称为“有模型学习”(model-based learning).此时，对于任意状态 $x , x ^ { \prime }$ 和动作 $^ { a , }$ 在x状态下执行动作a转移到 $x ^ { \prime }$ 状态的概率 $P _ { x  x ^ { \prime } } ^ { a }$ 是已知的，该转移所带来的奖赏 $R _ { x  x ^ { \prime } } ^ { a }$ 也是已知的．为便于讨论，不妨假设状态空间X和动作空间A均为有限.

16.3.1 策略评估

在模型已知时，对任意策略π能估计出该策略带来的期望累积奖赏．令函数 $V ^ { \pi } ( x )$ 表示从状态x出发，使用策略π所带来的累积奖赏；函数 $Q ^ { \pi } ( x , a )$ 表示从状态x出发，执行动作a后再使用策略π带来的累积奖赏．这里的$V ( \cdot )$ 称为“状态值函数”(state value function)， $Q ( \cdot )$ 称为“状态-动作值函数”(state-action value function)，分别表示指定“状态”上以及指定“状态-动作”上的累积奖赏

---

## 第 394 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
V _ { \gamma } ^ { \pi } ( x ) = \sum _ { a \in A } \pi ( x , a ) \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ^ { \pi } ( x ^ { \prime } ) \big ) .\tag{16.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \left\{ Q _ { T } ^ { \pi } ( x , a ) = \mathbb { E } _ { \pi } [ \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x , a _ { 0 } = a ] ; \right. } \\
 { \left. Q _ { \gamma } ^ { \pi } ( x , a ) = \mathbb { E } _ { \pi } [ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } r _ { t + 1 } \mid x _ { 0 } = x , a _ { 0 } = a ] . \right. } \end{array}\tag{16.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle V _ { T } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \displaystyle \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] } \ ~ } \\ { { \displaystyle ~ = \mathbb { E } _ { \pi } \left[ \displaystyle \frac { 1 } { T } r _ { 1 } + \frac { T - 1 } { T } \frac { 1 } { T - 1 } \sum _ { t = 2 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] } \ ~ } \\ { { \displaystyle ~ = \sum _ { a \in A } \pi ( x , a ) \sum _ { x ^ { \prime } \i

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { V _ { T } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] , } & { T \xrightarrow { 1 } \mathbb { E } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } ; } \\ { V _ { \gamma } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } r _ { t + 1 } \mid x _ { 0 } = x \right] , } & { \gamma \nrightarrow \mathrm {

由累积奖赏的定义，有状态值函数

$$
\left\{ \begin{array} { l l } { V _ { T } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] , } & { T \xrightarrow { 1 } \mathbb { E } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } ; } \\
 { V _ { \gamma } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } r _ { t + 1 } \mid x _ { 0 } = x \right] , } & { \gamma \nrightarrow \mathrm { f f } \dag [ \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } \mathbb { H } ; ] _ { \mathbb { H } } ^ { \mathbb { H } } . }

\end{array} \right.\tag{16.5}
$$

为叙述简洁，后面在涉及上述两种累积奖赏时，就不再说明奖赏类别，读者从上下文应能容易地判知.令 $x _ { 0 }$ 表示起始状态， $a _ { 0 }$ 表示起始状态上采取的第一个动作;对于 $_ T$ 步累积奖赏，用下标t表示后续执行的步数．我们有状态-动作值函数

$$
\begin{array} { r } { \left\{ Q _ { T } ^ { \pi } ( x , a ) = \mathbb { E } _ { \pi } [ \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x , a _ { 0 } = a ] ; \right. } \\
 { \left. Q _ { \gamma } ^ { \pi } ( x , a ) = \mathbb { E } _ { \pi } [ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } r _ { t + 1 } \mid x _ { 0 } = x , a _ { 0 } = a ] . \right. } \end{array}\tag{16.6}
$$

这样的递归等式称为Bellman 等式.

\right. } \end{array}\tag{16.6}
$$

这样的递归等式称为Bellman 等式.

由于MDP具有马尔可夫性质，即系统下一时刻的状态仅由当前时刻的状态决定，不依赖于以往任何状态，于是值函数有很简单的递归形式.对于 $_ T$ 步累积奖赏有

动作-状态全概率展开.

$$
\begin{array} { l } { { \displaystyle V _ { T } ^ { \pi } ( x ) = \mathbb { E } _ { \pi } \left[ \displaystyle \frac { 1 } { T } \sum _ { t = 1 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] } \ ~ } \\
 { { \displaystyle ~ = \mathbb { E } _ { \pi } \left[ \displaystyle \frac { 1 } { T } r _ { 1 } + \frac { T - 1 } { T } \frac { 1 } { T - 1 } \sum _ { t = 2 } ^ { T } r _ { t } \mid x _ { 0 } = x \right] } \ ~ } \\
 { { \displaystyle ~ = \sum _ { a \in A } \pi ( x ,

a ) \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \left( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } \mathbb { E } _ { \pi } \left[ \displaystyle \frac { 1 } { T - 1 } \sum _ { t = 1 } ^ { T - 1 } r _ { t } \mid x _ { 0 } = x ^ { \prime } \right] \right) } \ ~ } \\
 { { \displaystyle ~ = \sum _ { a \in A } \pi ( x , a ) \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \left( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } V _ { T \ - 1 } ^ { \pi } ( x ^ { \prime } ) \right) } \ ~ . }

} \end{array}
$$

类似的，对于 $\gamma$ 折扣累积奖赏有

$$
V _ { \gamma } ^ { \pi } ( x ) = \sum _ { a \in A } \pi ( x , a ) \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ^ { \pi } ( x ^ { \prime } ) \big ) .\tag{16.8}
$$

需注意的是，正是由于P和R已知，才可以进行全概率展开

读者可能已发现，用上面的递归等式来计算值函数，实际上就是一种动态规划算法.

对于 $V _ { T } ^ { \pi } .$ ，可设想递归一直进行下去，直到最初的起点；换言之，从值函数的初始值 $V _ { 0 } ^ { \pi }$ 出发，通过一次迭代能计算出每个状态的单步奖赏 $V _ { 1 } ^ { \pi }$ ，进而从单步奖赏出发，通过一次迭代计算出两步累积奖赏 $V _ { 2 } ^ { \pi }$ …图16.7中算法遵循了上述流程，对于T步累积奖赏，只需迭代T轮就能精确地求出值函数.

---

## 第 395 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { x \in X } | V ( x ) - V ^ { \prime } ( x ) | < \theta \ .\tag{16.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pi ^ { * } = \arg \operatorname* { m a x } _ { \pi } \sum _ { x \in X } V ^ { \pi } ( x ) .\tag{16.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ Q _ { T } ^ { \pi } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( { \textstyle \frac { 1 } { T } } R _ { x \to x ^ { \prime } } ^ { a } + { \textstyle \frac { T - 1 } { T } } V _ { T - 1 } ^ { \pi } ( x ^ { \prime } ) \big ) ; \begin{array} { r l } & { } \\ & { } \\ { Q _ { \gamma } ^ { \pi } ( x , a ) = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V _ {

参见习题16.2.

对于 $V _ { \gamma } ^ { \pi }$ ，由于 $\gamma ^ { t }$ 在t很大时趋于 $0 ,$ 因此也能使用类似的算法，只需将图16.7算法的第3行根据式(16.8)进行替换.此外，由于算法可能会迭代很多次，因此需设置一个停止准则.常见的是设置一个阈值 $\theta ,$ 若在执行一次迭代后值函数的改变小于θ则算法停止；相应的，图16.7算法第4行中的 $t = T + 1$ 需替换为

$$
\operatorname* { m a x } _ { x \in X } | V ( x ) - V ^ { \prime } ( x ) | < \theta \ .\tag{16.9}
$$

有了状态值函数V，就能直接计算出状态-动作值函数

$$
\left\{ Q _ { T } ^ { \pi } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( { \textstyle \frac { 1 } { T } } R _ { x \to x ^ { \prime } } ^ { a } + { \textstyle \frac { T - 1 } { T } } V _ { T - 1 } ^ { \pi } ( x ^ { \prime } ) \big ) ;

\begin{array} { r l } & { } \\
 & { } \\
 { Q _ { \gamma } ^ { \pi } ( x , a ) = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ^ { \pi } ( x ^ { \prime } ) \big ) . } \end{array} \right.\tag{16.10}
$$

16.3.2 策略改进

对某个策略的累积奖赏进行评估后，若发现它并非最优策略，则当然希望对其进行改进．理想的策略应能最大化累积奖赏

$$
\pi ^ { * } = \arg \operatorname* { m a x } _ { \pi } \sum _ { x \in X } V ^ { \pi } ( x ) .\tag{16.11}
$$

---

## 第 396 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } {  { V ^ { \pi } ( x ) \leqslant Q ^ { \pi } ( x , \pi ^ { \prime } ( x ) ) } } \\ & { = \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } ( R _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } + \gamma V ^ { \pi } ( x ^ { \prime } ) ) } \\ & { \leqslant \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } ( R _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } + \gamma Q ^ { \pi } ( x ^ { \prime }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \left\{ \begin{array} { l l } { V _ { T } ^ { * } ( x ) = \displaystyle \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } V _ { T - 1 } ^ { * } ( x ^ { \prime } ) \big ) ; } \\ { V _ { \gamma } ^ { * } ( x ) = \displaystyle \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a }

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\forall x \in X : V ^ { * } ( x ) = V ^ { \pi ^ { * } } ( x ) .\tag{16.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { \displaystyle Q _ { T } ^ { * } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } \operatorname* { m a x } _ { a ^ { \prime } \in A } Q _ { T - 1 } ^ { * } ( x ^ { \prime } , a ^ { \prime } ) ) ; } \\ { \displaystyle Q _ { \gamma } ^ { * } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
V ^ { * } ( x ) = \operatorname* { m a x } _ { a \in A } Q ^ { \pi ^ { * } } ( x , a ) .\tag{16.14}
$$

一个强化学习任务可能有多个最优策略，最优策略所对应的值函数 $V ^ { * }$ 称为最优值函数，即

$$
\forall x \in X : V ^ { * } ( x ) = V ^ { \pi ^ { * } } ( x ) .\tag{16.12}
$$

注意，当策略空间无约束时式(16.12)的 $V ^ { * }$ 才是最优策略对应的值函数，例如对离散状态空间和离散动作空间，策略空间是所有状态上所有动作的组合，共有$| A | ^ { | X | }$ 种不同的策略.若策略空间有约束，则违背约束的策略是“不合法”的，即便其值函数所取得的累积奖赏值最大，也不能作为最优值函数.

由于最优值函数的累积奖赏值已达最大，因此可对前面的Bellman等式(16.7)和(16.8)做一个改动，即将对动作的求和改为取最优：

$$
\begin{array} { r } { \left\{ \begin{array} { l l } { V _ { T } ^ { * } ( x ) = \displaystyle \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } V _ { T - 1 } ^ { * } ( x ^ { \prime } ) \big ) ; } \\
 { V _ { \gamma } ^ { * } ( x ) = \displaystyle \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } \big ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ^ { * } ( x ^ { \prime } ) \big ) . } \end{array} \right. }

\end{array} \right. } \end{array}\tag{16.13}
$$

换言之，

$$
V ^ { * } ( x ) = \operatorname* { m a x } _ { a \in A } Q ^ { \pi ^ { * } } ( x , a ) .\tag{16.14}
$$

代入式(16.10)可得最优状态-动作值函数

$$
\left\{ \begin{array} { l l } { \displaystyle Q _ { T } ^ { * } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( \frac { 1 } { T } R _ { x \to x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } \operatorname* { m a x } _ { a ^ { \prime } \in A } Q _ { T - 1 } ^ { * } ( x ^ { \prime } , a ^ { \prime } ) ) ; } \\
 { \displaystyle Q _ { \gamma } ^ { * } ( x , a ) = \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma \operatorname* { m a x } _ { a ^ { \prime } \in A } Q _ { \gamma } ^ { * } ( x ^ { \prime } , a ^ { \prime } ) ) . } \end{array} \right.

\end{array} \right.\tag{16.15}
$$

上述关于最优值函数的等式，称为最优Bellman等式，其唯一解是最优值函数

最优 Bellman等式揭示了非最优策略的改进方式:将策略选择的动作改变为当前最优的动作.显然，这样的改变能使策略更好.不妨令动作改变后对应的策略为 $\pi ^ { \prime } ,$ 改变动作的条件为 $Q ^ { \pi } ( x , \pi ^ { \prime } ( x ) ) \geqslant V ^ { \pi } ( x )$ ，以 $\gamma$ 折扣累积奖赏为例，由式(16.10)可计算出递推不等式

$$
\begin{array} { r l } {  { V ^ { \pi } ( x ) \leqslant Q ^ { \pi } ( x ,

10)可计算出递推不等式

$$
\begin{array} { r l } {  { V ^ { \pi } ( x ) \leqslant Q ^ { \pi } ( x , \pi ^ { \prime } ( x ) ) } } \\
 & { = \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } ( R _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } + \gamma V ^ { \pi } ( x ^ { \prime } ) ) } \\
 & { \leqslant \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } ( R _ { x  x ^ { \prime } } ^ { \pi ^ { \prime } ( x ) } + \gamma Q ^ { \pi } ( x ^ { \prime } , \pi ^ { \prime } ( x ^ { \prime } ) ) ) } \\
 & { = \ldots . } \end{array} .
$$

---

## 第 397 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
= V ^ { \pi ^ { \prime } } ( x ) .\tag{16.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pi ^ { \prime } ( x ) = \underset { a \in A } { \arg \operatorname* { m a x } } Q ^ { \pi } ( x , a ) ,\tag{16.17}
$$

$$
= V ^ { \pi ^ { \prime } } ( x ) .\tag{16.16}
$$

值函数对于策略的每一点改进都是单调递增的，因此对于当前策略 $\pi ,$ 可放心地将其改进为

$$
\pi ^ { \prime } ( x ) = \underset { a \in A } { \arg \operatorname* { m a x } } Q ^ { \pi } ( x , a ) ,\tag{16.17}
$$

直到 $\pi ^ { \prime }$ 与 $\pi$ 一致、不再发生变化，此时就满足了最优Bellman等式，即找到了最优策略.

16.3.3 策略迭代与值迭代

由前两小节我们知道了如何评估一个策略的值函数，以及在策略评估后如何改进至获得最优策略.显然，将这两者结合起来即可得到求解最优解的方法从一个初始策略(通常是随机策略)出发，先进行策略评估，然后改进策略，评估改进的策略，再进一步改进策略，…不断迭代进行策略评估和改进，直到策略收敛、不再改变为止.这样的做法称为“策略迭代”(policy iteration).

图16.8给出的算法描述，就是在基于T步累积奖赏策略评估的基础上，加

---

## 第 398 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\forall x \in X : V ^ { \prime } ( x ) = \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( R _ { x  x ^ { \prime } } ^ { a } + \gamma V ( x ^ { \prime } ) ) .\tag{16.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\{ \begin{array} { l } { { V _ { T } ( x ) = \mathrm { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( \frac { 1 } { T } R _ { x  x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } V _ { T - 1 } ( x ^ { \prime } ) ) ; } } \\
 { { V _ { \gamma } ( x ) = \mathrm { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( R _ { x  x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ( x ^ { \prime } ) ) . } } \end{array}\tag{16.1

参见习题16.3.

入策略改进而形成的策略迭代算法．类似的，可得到基于γ折扣累积奖赏的策略迭代算法．策略迭代算法在每次改进策略后都需重新进行策略评估，这通常比较耗时.

由式(16.16)可知，策略改进与值函数的改进是一致的，因此可将策略改进视为值函数的改善，即由式(16.13)可得

$$
\{ \begin{array} { l } { { V _ { T } ( x ) = \mathrm { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( \frac { 1 } { T } R _ { x  x ^ { \prime } } ^ { a } + \frac { T - 1 } { T } V _ { T - 1 } ( x ^ { \prime } ) ) ; } } \\
 { { V _ { \gamma } ( x ) = \mathrm { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( R _ { x  x ^ { \prime } } ^ { a } + \gamma V _ { \gamma } ( x ^ { \prime } ) ) . }

} \end{array}\tag{16.18}
$$

于是可得到值迭代(value iteration)算法，如图 16.9 所示.



若采用γ折扣累积奖赏，只需将图16.9算法中第3行替换为

$$
\forall x \in X : V ^ { \prime } ( x ) = \operatorname* { m a x } _ { a \in A } \sum _ { x ^ { \prime } \in X } P _ { x  x ^ { \prime } } ^ { a } ( R _ { x  x ^ { \prime } } ^ { a } + \gamma V ( x ^ { \prime } ) ) .\tag{16.19}
$$

从上面的算法可看出，在模型已知时强化学习任务能归结为基于动态规划的寻优问题.与监督学习不同，这里并未涉及到泛化能力，而是为每一个状态找到最好的动作.

16.4 免模型学习

在现实的强化学习任务中，环境的转移概率、奖赏函数往往很难得知，甚

---

## 第 399 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
< x _ { 0 } , a _ { 0 } , r _ { 1 } , x _ { 1 } , a _ { 1 } , r _ { 2 } , \ldots , x _ { T - 1 } , a _ { T - 1 } , r _ { T } , x _ { T } > ,
$$

亦称“无模型学习”

至很难知道环境中一共有多少状态.若学习算法不依赖于环境建模，则称为“免模型学习”(model-free learning),这比有模型学习要困难得多.

16.4.1 蒙特卡罗强化学习

在免模型情形下，策略迭代算法首先遇到的问题是策略无法评估，这是由于模型未知而导致无法做全概率展开．此时，只能通过在环境中执行选择的动作，来观察转移的状态和得到的奖赏．受K摇臂赌博机的启发，一种直接的策略评估替代方法是多次“采样”，然后求取平均累积奖赏来作为期望累积奖赏的近似，这称为蒙特卡罗强化学习．由于采样必须为有限次数，因此该方法更适合于使用T步累积奖赏的强化学习任务.

蒙特卡罗方法参见14.7节；14.5.1节中使用过马尔可夫链蒙特卡罗方法.

蒙特卡罗方法参见14.7节；14.5.1节中使用过马尔可夫链蒙特卡罗方法.

另一方面，策略迭代算法估计的是状态值函数V，而最终的策略是通过状态-动作值函数 $Q$ 来获得．当模型已知时，从V到 $Q$ 有很简单的转换方法，而当模型未知时，这也会出现困难.于是，我们将估计对象从V转变为 $Q ,$ 即估计每一对“状态-动作”的值函数.

此外，在模型未知的情形下，机器只能是从一个起始状态(或起始状态集合)开始探索环境，而策略迭代算法由于需对每个状态分别进行估计，因此在这种情形下无法实现．例如探索种瓜的过程只能从播下种子开始，而不能任意选择种植过程中的一个状态开始．因此，我们只能在探索的过程中逐渐发现各个状态并估计各状态-动作对的值函数.

综合起来，在模型未知的情形下，我们从起始状态出发，使用某种策略进行采样，执行该策略T步并获得轨迹

$$
< x _ { 0 } , a _ { 0 } , r _ { 1 } , x _ { 1 } , a _ { 1 } , r _ { 2 } , \ldots , x _ { T - 1 } , a _ { T - 1 } , r _ { T } , x _ { T } > ,
$$

然后，对轨迹中出现的每一对状态-动作，记录其后的奖赏之和，作为该状态-动作对的一次累积奖赏采样值.多次采样得到多条轨迹后，将每个状态-动作对的累积奖赏采样值进行平均，即得到状态-动作值函数的估计.

可以看出，欲较好地获得值函数的估计，就需要多条不同的采样轨迹.然而，我们的策略有可能是确定性的，即对于某个状态只会输出一个动作，若使用这样的策略进行采样，则只能得到多条相同的轨迹.这与K摇臂赌博机的“仅利用”法面临相同的问题，因此可借鉴探索与利用折中的办法，例如使用∈-贪心法，以∈的概率从所有动作中均匀随机选取一个，以1-∈的概率选取当前最优动作.我们将确定性的策略π称为“原始策略”，在原始策略上使用∈-贪心法的策略记为

---

## 第 400 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pi ^ { \epsilon } ( x ) = \left\{ \begin{array} { l l } { { \pi ( x ) , } } & { { \downarrow \lambda \Re \lambda ^ { \pm } \nonumber 1 - \epsilon ; } } \\ { { A \mp \lambda \downarrow \lambda ^ { \epsilon } \Im \lambda ^ { \epsilon } ) \nonumber \mathrm { i g } \nonumber 1 \Im \lambda ^ { \pm } \Im \mathrm { t } \mathcal { K } \langle \rangle \delta \rangle \mathcal { I } \dag , } } & { { \downarrow \lambda \downarrow \lambda ^ { \mp } \delta \mathcal { E } \nonumber \epsilon . } } \end{arra

$$
\pi ^ { \epsilon } ( x ) = \left\{ \begin{array} { l l } { { \pi ( x ) , } } & { { \downarrow \lambda \Re \lambda ^ { \pm } \nonumber 1 - \epsilon ; } } \\
 { { A \mp \lambda \downarrow \lambda ^ { \epsilon } \Im \lambda ^ { \epsilon } ) \nonumber \mathrm { i g } \nonumber 1 \Im \lambda ^ { \pm } \Im \mathrm { t } \mathcal { K } \langle \rangle \delta \rangle \mathcal { I } \dag , } } & { { \downarrow \lambda \downarrow \lambda ^ { \mp } \delta \mathcal { E } \nonumber \epsilon . } } \end{array} \right.\tag{16.20}
$$

假定只有一个最优动作.

对于最大化值函数的原始策略 $\pi = \arg \operatorname* { m a x } _ { a } Q ( x , a )$ ，其 $\epsilon \mathrm { - }$ 贪心策略 $\pi ^ { \epsilon }$ 中，当前最优动作被选中的概率是 $1 - \epsilon + \frac { \epsilon } { | A | }$ ，而每个非最优动作被选中的概率是 $\frac { \epsilon } { | A | }$ 于是，每个动作都有可能被选取，而多次采样将会产生不同的采样轨迹.

与策略迭代算法类似，使用蒙特卡罗方法进行策略评估后，同样要对策略进行改进：前面在讨论策略改进时利用了式(16.16)揭示的单调性，通过换入当前最优动作来改进策略.对于任意原始策略 $\pi ,$ 其 $\epsilon \mathrm { - }$ 贪心策略 $\pi ^ { \epsilon }$ 仅是将€的概率均匀分配给所有动作，因此对于最大化值函数的原始策略 $\pi ^ { \prime } ,$ 同样有$Q ^ { \pi } ( x , \pi ^ { \prime } ( x ) ) \geqslant V ^ { \pi } ( x )$ ，于是式(16.16)仍成立，即可以使用同样方法来进行策略改进.

图16.10给出了上述过程的算法描述，这里被评估与被改进的是同一个策略，因此称为“同策略”(on-policy)蒙特卡罗强化学习算法.算法中奖赏均值采用增量式计算，每采样出一条轨迹，就根据该轨迹涉及的所有“状态-动作”对来对值函数进行更新.

对每一个状态-动作对.

对每一个状态-动作对.  
计算轨迹中的累积奖赏.  
式(16.2)更新平均奖赏.



默认均匀概率选取动作.采样第 s 条轨迹.

---

## 第 401 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ f ] = \int _ { x } p ( x ) f ( x ) \mathrm { d } x \ ,\tag{16.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \mathbb { E } } [ f ] = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( x ) \mathrm { ~ . ~ }\tag{16.22}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q ( x , a ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { P _ { i } ^ { \pi } } { P _ { i } ^ { \pi ^ { \prime } } } r _ { i } \ ,\tag{16.26}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ f ] = \int _ { x } q ( x ) \frac { p ( x ) } { q ( x ) } f ( x ) \mathrm { d } x \mathrm { ~ . ~ }\tag{16.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ^ { \pi } = \prod _ { i = 0 } ^ { T - 1 } \pi ( x _ { i } , a _ { i } ) P _ { x _ { i }  x _ { i + 1 } } ^ { a _ { i } } ~ .\tag{16.27}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \mathbb { E } } [ f ] = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { p ( x _ { i } ^ { \prime } ) } { q ( x _ { i } ^ { \prime } ) } f ( x _ { i } ^ { \prime } ) ~ .\tag{16.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q ( x , a ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } r _ { i } \ .\tag{16.25}
$$

同策略蒙特卡罗强化学习算法最终产生的是∈-贪心策略.然而，引入∈-贪心是为了便于策略评估，在使用策略时并不需要∈-贪心；实际上我们希望改进的是原始(非∈-贪心)策略.那么，能否仅在策略评估时引入∈-贪心，而在策略改进时却改进原始策略呢？

这其实是可行的.不妨用两个不同的策略 $\pi$ 和 $\pi ^ { \prime }$ 来产生采样轨迹，两者的区别在于每个“状态-动作对”被采样的概率不同.一般的，函数 $f$ 在概率分布$_ p$ 下的期望可表达为

$$
\mathbb { E } [ f ] = \int _ { x } p ( x ) f ( x ) \mathrm { d } x \ ,\tag{16.21}
$$

可通过从概率分布 $p$ 上的采样 $\{ x _ { 1 } , x _ { 2 } , \ldots ,

\tag{16.21}
$$

可通过从概率分布 $p$ 上的采样 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { m } \}$ 来估计 $f$ 的期望，即

$$
\hat { \mathbb { E } } [ f ] = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } f ( x ) \mathrm { ~ . ~ }\tag{16.22}
$$

若引入另一个分布 $q ,$ 则函数 $f$ 在概率分布 $p$ 下的期望也可等价地写为

$$
\mathbb { E } [ f ] = \int _ { x } q ( x ) \frac { p ( x ) } { q ( x ) } f ( x ) \mathrm { d } x \mathrm { ~ . ~ }\tag{16.23}
$$

这样基于一个分布的采样来估计另一个分布下的期望，称为重要性采样(importance sampling).

上式可看作 ${ \frac { p ( x ) } { q ( x ) } } f ( x )$ 在分布 $q$ 下的期望，因此通过在 $q$ 上的采样 $\{ x _ { 1 } ^ { \prime } .$ $x _ { 2 } ^ { \prime } , \ldots ,

$ $x _ { 2 } ^ { \prime } , \ldots , x _ { m } ^ { \prime } \}$ 可估计为

$$
\hat { \mathbb { E } } [ f ] = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { p ( x _ { i } ^ { \prime } ) } { q ( x _ { i } ^ { \prime } ) } f ( x _ { i } ^ { \prime } ) ~ .\tag{16.24}
$$

回到我们的问题上来，使用策略 $\pi$ 的采样轨迹来评估策略 $\pi ,$ 实际上就是对累积奖赏估计期望

$$
Q ( x , a ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } r _ { i } \ .\tag{16.25}
$$

若改用策略 $\pi ^ { \prime }$ 的采样轨迹来评估策略 $\pi ,$ 则仅需对累积奖赏加权，即

$$
Q ( x , a ) = \frac { 1 } { m } \sum _ { i = 1 } ^ { m } \frac { P _ { i } ^ { \pi } } { P _ { i } ^ { \pi ^ { \prime } } } r _ { i } \ ,\tag{16.

\tag{16.26}
$$

其中 $P _ { i } ^ { \pi }$ 和 $P _ { i } ^ { \pi ^ { \prime } }$ 分别表示两个策略产生第i条轨迹的概率.对于给定的一条轨迹 $\langle x _ { 0 } , a _ { 0 } , r _ { 1 } , \dots , x _ { T - 1 } , a _ { T - 1 } , r _ { T } , x _ { T } \rangle$ ，策略 $\pi$ 产生该轨迹的概率为

$$
P ^ { \pi } = \prod _ { i = 0 } ^ { T - 1 } \pi ( x _ { i } , a _ { i } ) P _ { x _ { i }  x _ { i + 1 } } ^ { a _ { i } } ~ .\tag{16.27}
$$

---

## 第 402 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \frac { P ^ { \pi } } { P ^ { \pi ^ { \prime } } } } = \prod _ { i = 0 } ^ { T - 1 } { \frac { \pi ( x _ { i } , a _ { i } ) } { \pi ^ { \prime } ( x _ { i } , a _ { i } ) } } \ .\tag{16.28}
$$

虽然这里用到了环境的转移概率 $P _ { x _ { i }  x _ { i + 1 } } ^ { a _ { i } } ;$ 但式(16.24)中实际只需两个策略概率的比值

$$
{ \frac { P ^ { \pi } } { P ^ { \pi ^ { \prime } } } } = \prod _ { i = 0 } ^ { T - 1 } { \frac { \pi ( x _ { i } , a _ { i } ) } { \pi ^ { \prime } ( x _ { i } , a _ { i } ) } } \ .\tag{16.28}
$$

若 $\pi$ 为确定性策略而 $\pi ^ { \prime }$ 是 $\pi$ 的 ∈-贪心策略，则 $\pi ( x _ { i } , a _ { i } )$ 始终为1, $\pi ^ { \prime } ( x _ { i } , a _ { i } )$ 为 $\frac { \epsilon } { | A | }$ 或 $1 - \epsilon + { \frac { \epsilon } { | A | } }$ ，于是就能对策略π进行评估了．图16.11给出了“异策略”(off-policy)蒙特卡罗强化学习算法的描述.

16.4.2 时序差分学习

蒙特卡罗强化学习算法通过考虑采样轨迹，克服了模型未知给策略估计造成的困难.此类算法需在完成一个采样轨迹后再更新策略的值估计，而前面介绍的基于动态规划的策略迭代和值迭代算法在每执行一步策略后就进行值函数更新.两者相比，蒙特卡罗强化学习算法的效率低得多，这里的主要问题是蒙特卡罗强化学习算法没有充分利用强化学习任务的MDP结构.时序差分(Temporal Difference，简称 TD)学习则结合了动态规划与蒙特卡罗方法的思想，能做到更高效的免模型学习.

蒙特卡罗强化学习算法的本质，是通过多次尝试后求平均来作为期望累积奖赏的近似，但它在求平均时是“批处理式”进行的，即在一个完整的采样轨迹完成后再对所有的状态-动作对进行更新．实际上这个更新过程能增量式进行．对于状态-动作对 $( x , a )$ ，不妨假定基于t个采样已估计出值函数$\begin{array} { r } { Q _ { t } ^ { \pi } ( x , a ) = \frac { 1 } { t } \sum _ { i = 1 } ^ { t } r _ { i } , } \end{array}$ 则在得到第 $t + 1$ 个采样 $r _ { t + 1 }$ 时，类似式(16.3)，有

---

## 第 403 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q _ { t + 1 } ^ { \pi } ( x , a ) = Q _ { t } ^ { \pi } ( x , a ) + \frac { 1 } { t + 1 } \big ( r _ { t + 1 } - Q _ { t } ^ { \pi } ( x , a ) \big ) .\tag{16.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q _ { t + 1 } ^ { \pi } ( x , a ) = Q _ { t } ^ { \pi } ( x , a ) + \alpha ( R _ { x  x ^ { \prime } } ^ { a } + \gamma Q _ { t } ^ { \pi } ( x ^ { \prime } , a ^ { \prime } ) - Q _ { t } ^ { \pi } ( x , a ) ) ,\tag{16.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { Q ^ { \pi } ( x , a ) = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V ^ { \pi } ( x ^ { \prime } ) ) } } \\ { { \mathrm { ~ } = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma \displaystyle \sum _ { a ^ { \prime } \in A } \pi ( x ^ { \prime } , a ^ { \prime } ) Q ^ { \pi } ( x ^ { \prime } , a ^ { \pri

$$
Q _ { t + 1 } ^ { \pi } ( x , a ) = Q _ { t } ^ { \pi } ( x , a ) + \frac { 1 } { t + 1 } \big ( r _ { t + 1 } - Q _ { t } ^ { \pi } ( x , a ) \big ) .\tag{16.29}
$$

显然，只需给 $Q _ { t } ^ { \pi } ( x , a )$ 加上增量 $\begin{array} { r } { \frac { 1 } { t + 1 } ( r _ { t + 1 } - Q _ { t } ^ { \pi } ( x , a ) ) } \end{array}$ 即可.更一般的，将 $\scriptstyle { \frac { 1 } { t + 1 } }$ 替换为系数 $\alpha _ { t + 1 }$ ，则可将增量项写作 $\alpha _ { t + 1 } ( r _ { t + 1 } - Q _ { t } ^ { \pi } ( x , a ) )$ ．在实践中通常令$\alpha _ { t }$ 为一个较小的正数值 $\alpha ,$ 若将 $Q _ { t } ^ { \pi } ( x ,

$ 若将 $Q _ { t } ^ { \pi } ( x , a )$ 展开为每步累积奖赏之和，则可看出系数之和为1，即令 $\alpha _ { t } = \alpha$ 不会影响 $Q _ { t }$ 是累积奖赏之和这一性质．更新步长 $\alpha$ 越大，则越靠后的累积奖赏越重要.

以 $\gamma$ 折扣累积奖赏为例，利用动态规划方法且考虑到模型未知时使用状态-动作值函数更方便，由式(16.10)有

$$
\begin{array} { l } { { Q ^ { \pi } ( x , a ) = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma V ^ { \pi } ( x ^ { \prime } ) ) } } \\
 { { \mathrm { ~ } = \displaystyle \sum _ { x ^ { \prime } \in X } P _ { x \to x ^ { \prime } } ^ { a } ( R _ { x \to x ^ { \prime } } ^ { a } + \gamma \displaystyle \sum _ { a ^ { \prime } \in A } \pi ( x ^ { \prime } , a ^ { \prime } ) Q ^ { \pi } ( x ^ { \prime } , a ^ { \prime } ) ) . }

} \end{array}\tag{16.30}
$$

通过增量求和可得

$$
Q _ { t + 1 } ^ { \pi } ( x , a ) = Q _ { t } ^ { \pi } ( x , a ) + \alpha ( R _ { x  x ^ { \prime } } ^ { a } + \gamma Q _ { t } ^ { \pi } ( x ^ { \prime } , a ^ { \prime } ) - Q _ { t } ^ { \pi } ( x , a ) ) ,\tag{16.31}
$$

其中 $x ^ { \prime }$ 是前一次在状态x执行动作a后转移到的状态， $a ^ { \prime }$ 是策略 $\pi$ 在 $x ^ { \prime }$ 上选择的动作.

使用式(16.31)，每执行一步策略就更新一次值函数估计，于是得到图16.12的算法.该算法由于每次更新值函数需知道前一步的状态(state)、前一步的动作(action)、奖赏值(reward)、当前状态(state)、将要执行的动作(action)，由此得名为 Sarsa 算法 [Rummery and Niranjan, 1994]. 显然， Sarsa 是一个同策略算法，算法中评估(第6行)、执行(第 5行)的均为 ∈-贪心策略.

将这几个英文单词的首字母连起来.

将这几个英文单词的首字母连起来.

将 Sarsa修改为异策略算法，则得到图16.13 描述的 $\mathrm { Q } \mathrm { - }$ 学习(Q-learning)算法 [Watkins and Dayan, 1992]，该算法评估(第 6 行)的是 ∈-贪心策略，而执行(第5行)的是原始策略.

---

## 第 404 页

16.5 值函数近似

前面我们一直假定强化学习任务是在有限状态空间上进行，每个状态可用一个编号来指代;值函数则是关于有限状态的“表格值函数”(tabular valuefunction)，即值函数能表示为一个数组，输入i 对应的函数值就是数组元素i的值，且更改一个状态上的值不会影响其他状态上的值.然而，现实强化学习任务所面临的状态空间往往是连续的，有无穷多个状态.这该怎么办呢？

单步执行策略.原始策略的∈-贪心策略.式(16.31)更新值函数.

---

## 第 405 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle - \frac { \partial E _ { \theta } } { \partial \theta } = \mathbb { E } _ { { \pmb x } \sim \pi } \left[ 2 \big ( V ^ { \pi } ( { \pmb x } ) - V _ { \theta } ( { \pmb x } ) \big ) \frac { \partial V _ { \theta } ( { \pmb x } ) } { \partial \theta } \right] } } \\
 { { \displaystyle ~ = \mathbb { E } _ { { \pmb x } \sim \pi } \left[ 2 \big ( V ^ { \pi } ( { \pmb x } ) - V _ { \theta } ( { \pmb x } ) \big ) \ : { \pmb x } \right] ~ , } } \end{array}\tag{16.3

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
V _ { \pmb \theta } ( \pmb x ) = \pmb \theta ^ { \mathrm { T } } \pmb x \ ,\tag{16.32}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \pmb { \theta } = \pmb { \theta } + \alpha ( r + \gamma V _ { \pmb { \theta } } ( \pmb { x } ^ { \prime } ) - V _ { \pmb { \theta } } ( \pmb { x } ) ) \pmb { x } } \\
 & { ~ = \pmb { \theta } + \alpha ( r + \gamma \pmb { \theta } ^ { \mathrm { T } } \pmb { x } ^ { \prime } - \pmb { \theta } ^ { \mathrm { T } } \pmb { x } ) \pmb { x } \ , } \end{array}\tag{16.36}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E _ { \pmb \theta } = \mathbb { E } _ { \pmb { x } \sim \pi } \left[ \left( V ^ { \pi } \left( \pmb { x } \right) - V _ { \pmb \theta } \left( \pmb { x } \right) \right) ^ { 2 } \right] \mathrm { ~ , ~ }\tag{16.33}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\pmb \theta = \pmb \theta + \alpha \big ( V ^ { \pi } ( \pmb x ) - V _ { \pmb \theta } ( \pmb x ) \big ) \ \pmb x \ .\tag{16.35}
$$

一个直接的想法是对状态空间进行离散化，将连续状态空间转化为有限离散状态空间，然后就能使用前面介绍的方法求解．遗憾的是，如何有效地对状态空间进行离散化是一个难题，尤其是在对状态空间进行探索之前.

实际上，我们不妨直接对连续状态空间的值函数进行学习.假定状态空间为 n维实数空间 $X = \mathbb { R } ^ { n }$ ，此时显然无法用表格值函数来记录状态值.先考虑简单情形，即值函数能表达为状态的线性函数[Busoniu et al., 2010]

$$
V _ { \pmb \theta } ( \pmb x ) = \pmb \theta ^ { \mathrm { T } } \pmb x \ ,\tag{16.32}
$$

其中x为状态向量， $\pmb \theta$ 为参数向量.由于此时的值函数难以像有限状态那样精确记录每个状态的值，因此这样值函数的求解被称为值函数近似(valuefunction approximation).

我们希望通过式(16.32)学得的值函数尽可能近似真实值函数 $V ^ { \pi }$ ，近似程度常用最小二乘误差来度量：

$$
E _ { \pmb \theta } = \mathbb { E } _ { \pmb { x } \sim \pi } \left[ \left( V ^ { \pi } \left( \pmb { x } \right) - V _ { \pmb \theta } \left( \pmb { x } \right) \right) ^ { 2 } \right] \mathrm { ~ , ~ }\tag{16.33}
$$

其中 $\mathbb { E } _ { \pmb { x } \sim \pi }$ 表示由策略π所采样而得的状态上的期望.

为了使误差最小化，采用梯度下降法，对误差求负导数

$$
\begin{array} { l } { { \displaystyle - \frac { \partial E _ { \theta } } { \partial \theta } = \mathbb { E } _ { { \pmb x } \sim \pi } \left[ 2 \big ( V ^ { \pi } ( { \pmb x } ) - V _ { \theta } ( { \pmb x } ) \big ) \frac { \partial V _ { \theta } ( { \pmb x } ) } { \partial \theta } \right] } } \\
 { { \displaystyle ~ = \mathbb { E } _ { { \pmb x } \sim \pi } \left[ 2 \big ( V ^ { \pi } ( { \pmb x } ) - V _ { \theta } ( { \pmb x } ) \big ) \ : { \pmb x } \right] ~ , } } \end{array}\tag{16.34}
$$

于是可得到对于单个样本的更新规则

$$
\pmb \theta = \pmb \theta + \alpha \big ( V ^ { \pi } ( \pmb x ) - V _ { \pmb \theta } ( \pmb x ) \big ) \ \pmb x \ .\tag{16.

\tag{16.35}
$$

我们并不知道策略的真实值函数 $V ^ { \pi }$ ，但可借助时序差分学习，基于$V ^ { \pi } ( { \pmb x } ) = r + \gamma V ^ { \pi } ( { \pmb x } ^ { \prime } )$ 用当前估计的值函数代替真实值函数，即

$$
\begin{array} { r l } & { \pmb { \theta } = \pmb { \theta } + \alpha ( r + \gamma V _ { \pmb { \theta } } ( \pmb { x } ^ { \prime } ) - V _ { \pmb { \theta } } ( \pmb { x } ) ) \pmb { x } } \\
 & { ~ = \pmb { \theta } + \alpha ( r + \gamma \pmb { \theta } ^ { \mathrm { T } } \pmb { x } ^ { \prime } - \pmb { \theta } ^ { \mathrm { T } } \pmb { x } ) \pmb { x } \ , } \end{array}\tag{16.36}
$$

---

## 第 406 页

其中 $\mathbf { x } ^ { \prime }$ 是下一时刻的状态.

需注意的是，在时序差分学习中需要状态-动作值函数以便获取策略.这里一种简单的做法是令θ作用于表示状态和动作的联合向量上，例如给状态向量增加一维用于存放动作编号，即将式(16.32)中的x替换为(x;a)；另一种做法是用0/1对动作选择进行编码得到向量 $\pmb { a } = ( 0 ; \dots ; 1 ; \dots ; 0 )$ ，其中“1”表示该动作被选择，再将状态向量与其合并得到(x; a)，用于替换式(16.32)中的 x. 这样就使得线性近似的对象为状态-动作值函数.

基于线性值函数近似来替代Sarsa算法中的值函数，即可得到图16.14的线性值函数近似Sarsa算法.类似地可得到线性值函数近似Q-学习算法.显然可以容易地用其他学习方法来代替式(16.32)中的线性学习器，例如通过引入核方法实现非线性值函数近似.

16.6 模仿学习

亦称“学徒学习” (apprenticeship learning), “示范学习”(learning from demonstration), “观 察学习”(learning by watching)；与机器学习早 期的“示教学习”有直接 联系，参见1.5节.

在强化学习的经典任务设置中，机器所能获得的反馈信息仅有多步决策后的累积奖赏，但在现实任务中，往往能得到人类专家的决策过程范例，例如在种瓜任务上能得到农业专家的种植过程范例．从这样的范例中学习，称为“模仿学习”(imitation learning).

---

## 第 407 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\rho ^ { \pi } = \mathbb { E } \left[ \sum _ { { t = 0 } } ^ { + \infty } \gamma ^ { t } R ( { \boldsymbol { \mathbf { x } } } _ { t } ) \mid \pi \right] = \mathbb { E } \left[ \sum _ { { t = 0 } } ^ { + \infty } \gamma ^ { t } { \boldsymbol { \mathbf { w } } } ^ { \mathrm { T } } { \boldsymbol { \mathbf { x } } } _ { t } \mid \pi \right]
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\tau _ { i } = \langle s _ { 1 } ^ { i } , a _ { 1 } ^ { i } , s _ { 2 } ^ { i } , a _ { 2 } ^ { i } , \ldots , s _ { n _ { i } + 1 } ^ { i } \rangle ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
D = \left\{ \left( s _ { 1 } , a _ { 1 } \right) , \left( s _ { 2 } , a _ { 2 } \right) , \ldots , \left( s _ { \sum _ { i = 1 } ^ { m } n _ { i } } , a _ { \sum _ { i = 1 } ^ { m } n _ { i } } \right) \right\} ,
$$

16.6.1 直接模仿学习

强化学习任务中多步决策的搜索空间巨大，基于累积奖赏来学习很多步之前的合适决策非常困难，而直接模仿人类专家的“状态-动作对”可显著缓解这一困难，我们称其为“直接模仿学习”.

假定我们获得了一批人类专家的决策轨迹数据 $\{ \tau _ { 1 } , \tau _ { 2 } , \ldots , \tau _ { m } \}$ ，每条轨迹包含状态和动作序列

$$
\tau _ { i } = \langle s _ { 1 } ^ { i } , a _ { 1 } ^ { i } , s _ { 2 } ^ { i } , a _ { 2 } ^ { i } , \ldots , s _ { n _ { i } + 1 } ^ { i } \rangle ,
$$

其中 $n _ { i }$ 为第i条轨迹中的转移次数.

有了这样的数据，就相当于告诉机器在什么状态下应选择什么动作，于是可利用监督学习来学得符合人类专家决策轨迹数据的策略.

我们可将所有轨迹上的所有“状态-动作对”抽取出来，构造出一个新的数据集合

$$
D = \left\{ \left( s _ { 1 } , a _ { 1 } \right) , \left( s _ { 2 } , a _ { 2 } \right) , \ldots , \left( s _ { \sum _ { i = 1 } ^ { m } n _ { i } } , a _ { \sum _ { i = 1 } ^ { m } n _ { i } } \right) \right\} ,
$$

即把状态作为特征，动作作为标记；然后，对这个新构造出的数据集合D使用分类(对于离散动作)或回归(对于连续动作)算法即可学得策略模型． 学得的这个策略模型可作为机器进行强化学习的初始策略，再通过强化学习方法基于环境反馈进行改进，从而获得更好的策略.

16.6.2 逆强化学习

在很多任务中，设计奖赏函数往往相当困难，从人类专家提供的范例数据中反推出奖赏函数有助于解决该问题，这就是逆强化学习(inverse reinforce-ment learning) [Abbeel and Ng, 2004].

在逆强化学习中，我们知道状态空间X、动作空间A，并且与直接模仿学习类似，有一个决策轨迹数据集 $\{ \tau _ { 1 } , \tau _ { 2 } , \dots , \tau _ { m } \}$ .逆强化学习的基本思想是：欲使机器做出与范例一致的行为，等价于在某个奖赏函数的环境中求解最优策略，该最优策略所产生的轨迹与范例数据一致.换言之，我们要寻找某种奖赏函数使得范例数据是最优的，然后即可使用这个奖赏函数来训练强化学习策略.

不妨假设奖赏函数能表达为状态特征的线性函数，即 $R ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x }$ 于是，策略π的累积奖赏可写为

$$
\rho ^ { \pi } = \mathbb { E } \left[ \sum _ { { t = 0 } } ^ { + \infty } \gamma ^ { t } R ( { \boldsymbol { \mathbf { x } } } _ { t } ) \mid \pi \right] = \mathbb { E } \left[ \sum _ { { t = 0 } } ^ { + \infty } \gamma ^ { t } { \boldsymbol { \mathbf { w } } } ^ { \mathrm { T } } { \boldsymbol { \mathbf { x } } } _ { t } \mid \pi \right]
$$

---

## 第 408 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \pmb { w } ^ { * } = \underset { \pmb { w } } { \arg \operatorname* { m a x } } } & { \underset { \pi } { \operatorname* { m i n } } \pmb { w } ^ { \mathrm { T } } ( \bar { \pmb { x } } ^ { * } - \bar { \pmb { x } } ^ { \pi } ) } \\
 { \mathrm { s . t . } } & { \| \pmb { w } \| \leqslant 1 } \end{array}\tag{16.39}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ { \pmb w } ^ { * } } ^ { \mathrm { T } } { \bar { \pmb x } ^ { * } } - { { \pmb w } ^ { * } } ^ { \mathrm { T } } { \bar { \pmb x } ^ { \pi } } = { { \pmb w } ^ { * } } ^ { \mathrm { T } } ( { \bar { \pmb x } ^ { * } } - { \bar { \pmb x } ^ { \pi } } ) \geqslant 0 \ .\tag{16.38}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \bf \Omega } = { \pmb w } ^ { \mathrm { T } } \mathbb { E } \left[ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } { \pmb x } _ { t } \mid { \boldsymbol \pi } \right] ,\tag{16.37}
$$

$$
{ \bf \Omega } = { \pmb w } ^ { \mathrm { T } } \mathbb { E } \left[ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } { \pmb x } _ { t } \mid { \boldsymbol \pi } \right] ,\tag{16.37}
$$

即状态向量加权和的期望与系数ω的内积.

将状态向量的期望E $\textstyle \left[ \sum _ { t = 0 } ^ { + \infty } \gamma ^ { t } \pmb { x } _ { t } \mid \pi \right]$ 简写为 $\bar { \pmb x } ^ { \pi }$ .注意到获得 ${ \bar { \pmb x } } ^ { \pi }$ 需求取期望．我们可使用蒙特卡罗方法通过采样来近似期望，而范例轨迹数据集恰可看作最优策略的一个采样，于是，可将每条范例轨迹上的状态加权求和再平均，记为 $\bar { \pmb { x } } ^ { * }$ .

对于最优奖赏函数 $R ( { \pmb x } ) = { \pmb w } ^ { * \mathrm { T } } { \pmb x }$ 和任意其他策略产生的 ${ \bar { \pmb x } } ^ { \pi }$ ，有

$$
{ { \pmb w } ^ { * } } ^ { \mathrm { T } } { \bar { \pmb x } ^ { * } } - { { \pmb w } ^ { * } } ^ { \mathrm { T } } { \bar { \pmb x } ^ { \pi } } = { { \pmb w } ^ { * } } ^ { \mathrm { T } } ( { \bar { \pmb x } ^ { * } } - { \bar { \pmb x } ^ { \pi } } ) \geqslant 0 \ .\tag{16.38}
$$

若能对所有策略计算出 $( \bar { \pmb x } ^ { * } - \bar { \pmb x } ^ { \pi } )$ ，即可解出

$$
\begin{array} { r l } { \pmb { w } ^ { * } = \underset { \pmb { w } } { \arg \operatorname* { m a x } } } & { \underset { \pi } { \operatorname* { m i n } } \pmb { w } ^ { \mathrm { T } } ( \bar { \pmb { x } } ^ { * } - \bar { \pmb { x } } ^ { \pi } ) } \\
 { \mathrm { s .

t . } } & { \| \pmb { w } \| \leqslant 1 } \end{array}\tag{16.39}
$$

显然，我们难以获得所有策略，一个较好的办法是从随机策略开始，迭代地求解更好的奖赏函数，基于奖赏函数获得更好的策略，直至最终获得最符合范例轨迹数据集的奖赏函数和策略，如图16.15算法所示.注意在求解更好的奖赏函数时，需将式(16.39)中对所有策略求最小改为对之前学得的策略求最小.

---

## 第 409 页

16.7 阅读材料

强化学习专门书籍中最著名的是 [Sutton and Barto, 1998]. [Gosavi, 2003]从优化的角度来讨论强化学习，[Whiteson,2010]则侧重于介绍基于演化算法搜索的强化学习方法. [Mausam and Kolobov, 2012] 从马尔可夫决策过程的视角介绍强化学习，[Sigaud and Buffet, 2010]覆盖了很多内容，包括本章未介绍的部分可观察马尔可夫决策过程 (Partially Observable MDP, 简称 POMDP)、策略梯度法等. 基于值函数近似的强化学习可参阅 [Busoniu et al., 2010].

欧洲强化学习研讨会(EWRL)是专门性的强化学习系列研讨会，多学科强化学习与决策会议(RLDM)则是从2013年开始的新会议.

[Kaelbling et al., 1996] 是一个较早的强化学习综述，[Kober et al., 2013; Deisenroth et al., 2013]则综述了强化学习在机器人领域的应用.

[Kuleshov and Precup, 2000] 和 [Vermorel and Mohri, 2005] 介绍了多种 K-摇臂赌博机算法并进行了比较．多摇臂赌博机模型在统计学领域有大量研 究 [Berry and Fristedt, 1985]，近年来在“在线学习”(online learning)、“对 抗学习”(adversarial learning)等方面有广泛应用，[Bubeck and Cesa-Bianchi, 2012]对其“悔界”(regret bound)分析方面的结果进行了综述.

时序差分(TD)学习最早是 A. Samuel 在他著名的跳棋工作中提出，[Sutton，1988] 提出了 TD(λ) 算法，由于 [Tesauro, 1995] 基于 TD(λ) 研制的TD-Gammon程序在西洋双陆棋上达到人类世界冠军水平而使TD学习备受关注.

Q-学习算法是 [Watkins and Dayan, 1992] 提出， Sarsa 则是在 Q-学习算法基础上的改进 [Rummery and Niranjan, 1994]. TD 学习近年来仍有改进和推广，例如广义 TD 学习 [Ueno et al.,2011]、使用资格迹(eligibility traces)的TD 学习 [Geist and Scherrer, 2014]等. [Dann et al., 2014] 对 TD 学习中的策略评估方法进行了比较.

模仿学习被认为是强化学习提速的重要手段 [Lin, 1992; Price and Boutili-er, 2003], 在机器人领域被广泛使用 [Argall et al., 2009]. [Abbeel and Ng, 2004;Langford and Zadrozny, 2005] 提出了逆强化学习方法.

在运筹学与控制论领域，强化学习方面的研究被称为“近似动态规划”(approximate dynamic programming),可参阅 [Bertsekas, 2012].

“后悔”(regret)是指在不确定性条件下的决策与确定性条件下的决策所获得的奖赏间的差别.

Samuel 跳棋工作参见p.22.

---

## 第 410 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
Q ( k ) + \sqrt { \frac { 2 \ln n } { n _ { k } } } ,
$$

习题

16.1 用于 K-摇臂赌博机的 UCB (Upper Confidence Bound, 上置信界)方法每次选择 $Q ( k ) + U C ( k )$ 最大的摇臂，其中 Q(k) 为摇臂 k 当前的平均奖赏， UC(k) 为置信区间. 例如

$$
Q ( k ) + \sqrt { \frac { 2 \ln n } { n _ { k } } } ,
$$

其中n为已执行所有摇臂的总次数， $n _ { k }$ 为已执行摇臂k的次数.试比较 UCB 方法与 ∈-贪心法和 Softmax 方法的异同.

16.2 借鉴图 16.7, 试写出基于 $\gamma$ 折扣奖赏函数的策略评估算法.

16.3借鉴图16.8,试写出基于 γ折扣奖赏函数的策略迭代算法.

16.4 在没有MDP模型时，可以先学习 MDP模型(例如使用随机策略进行采样，从样本中估计出转移函数和奖赏函数)，然后再使用有模型强化学习方法.试述该方法与免模型强化学习方法的优缺点.

16.5 试推导出 Sarsa 算法的更新公式(16.31).

16.5 试推导出 Sarsa 算法的更新公式(16.31).

16.6试借鉴图16.14 给出线性值函数近似 Q-学习算法.

16.7 线性值函数近似在实践中往往有较大误差. 试结合BP神经网络，将线性值函数近似 Sarsa算法推广为使用神经网络近似的 Sarsa算法.

16.8 试结合核方法，将线性值函数近似 Sarsa算法推广为使用核函数的非线性值函数近似 Sarsa算法.

16.9对于目标驱动(goal-directed)的强化学习任务，目标是到达某一状态，例如将汽车驾驶到预定位置.试为这样的任务设置奖赏函数，并讨论不同奖赏函数的作用(例如每一步未达目标的奖赏为0、-1或1).

16.10\*与传统监督学习不同，直接模仿学习在不同时刻所面临的数据分布可能不同.试设计一个考虑不同时刻数据分布变化的模仿学习算法.

---

## 第 411 页

参考文献

Abbeel, P. and A. Y. Ng. (2004). "Apprenticeship learning via inverse reinforcement learning." In Proceedings of the 21st International Conference on Machine Learning (ICML), Banff, Canada.
Argall, B. D., S. Chernova, M. Veloso, and B. Browning. (2009). “A survey of robot learning from demonstration." Robotics and Autonomous Systems, 57(5):469–483.
Berry, D. and B. Fristedt. (1985). Bandit Problems. Chapman & Hall/CRC, London, UK.
Bertsekas, D. P. (2012). Dynamic Programming and Optimal Control: Approximate Dynamic Programming, 4th edition. Athena Scientific, Nashua, NH.
Bubeck, S. and N. Cesa-Bianchi. (2012). "Regret analysis of stochastic and nonstochastic multi-armed bandit problems." Foundations and Trends in Machine Learning, 5(1):1–122.
Busoniu, L., R. Babuska, B. De Schutter, and D. Ernst. (2010). Reinforcement Learning and Dynamic Programming Using Function Approximators. Chapman & Hall/CRC Press, Boca Raton, FL.
Dann, C., G. Neumann, and J. Peters. (2014). "Policy evaluation with temporal differences: A survey and comparison." Journal of Machine Learning Research, 15:809–883.
Deisenroth, M. P., G. Neumann, and J. Peters. (2013). "A survey on policy search for robotics."

Journal of Machine Learning Research, 15:809–883.
Deisenroth, M. P., G. Neumann, and J. Peters. (2013). "A survey on policy search for robotics." Foundations and Trends in Robotics, 2(1-2):1–142.
Geist, M. and B. Scherrer. (2014). "Off-policy learning with eligibility traces: A survey." Journal of Machine Learning Research, 15:289–333.
Gosavi, A. (2003). Simulation-Based Optimization: Parametric Optimization Techniques and Reinforcement Learning. Kluwer, Norwell, MA.
Kaelbling, L. P., M. L. Littman, and A. W. Moore. (1996). "Reinforcement learning: A survey." Journal of Artificial Intelligence Research, 4:237–285.
Kober, J., J. A. Bagnell, and J. Peters. (2013). "Reinforcement learning in robotics: A survey." International Journal on Robotics Research, 32(11): 1238-1274.
Kuleshov, V. and D. Precup. (2000). “Algorithms for the multi-armed bandit

---

## 第 412 页

problem." Journal of Machine Learning Research, 1:1–48.
Langford, J. and B. Zadrozny. (2005). "Relating reinforcement learning performance to classification performance."In Proceedings of the 22nd International Conference on Machine Learning (ICML), 473–480, Bonn, Germany.
Lin, L.-J. (1992). "Self-improving reactive agents based on reinforcement learning, planning and teaching." Machine Learning, 8(3-4):293–321.
Mausam and A. Kolobov. (2012). Planning with Markov Decision Processes: An AI Perspective. Morgan & Claypool, San Rafael, CA.
Price, B. and C. Boutilier. (2003). “Accelerating reinforcement learning through implicit imitation." Journal of Artificial Intelligence Research, 19: 569–629.
Rummery, G. A. and M. Niranjan. (1994). "On-line Q-learning using connectionist systems." Technical Report CUED/F-INFENG/TR 166, Engineering Department, Cambridge University, Cambridge, UK.
Sigaud, O. and O. Buffet. (2010). Markov Decision Processes in Artificial Intelligence. Wiley, Hoboken, NJ.
Sutton, R. S. (1988). "Learning to predict by the methods of temporal differences."Machine Learning, 3(1):9–44.
Sutton, R. S. and A. G. Barto. (1998). Reinforcement Learning: An Introduction. MIT Press, Cambridge, MA.
Tesauro, G. (1995). "Temporal difference learning and TD-Gammon."

(1998). Reinforcement Learning: An Introduction. MIT Press, Cambridge, MA.
Tesauro, G. (1995). "Temporal difference learning and TD-Gammon." Communications of the ACM, 38(3):58–68.
Ueno, T., S. Maeda, M. Kawanabe, and S. Ishii. (2011). "Generalized TD learning." Journal of Machine Learning Research, 12:1977–2020.
Vermorel, J. and M. Mohri. (2005). "Multi-armed bandit algorithms and empirical evaluation." In Proceedings of the 16th European Conference on Machine Learning (ECML), 437–448, Porto, Portugal.
Watkins, C. J. C. H. and P. Dayan. (1992). "Q-learning." Machine Learning, 8 (3-4):279–292.
Whiteson, S. (2010). Adaptive Representations for Reinforcement Learning Springer, Berlin.

---

## 第 413 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 安德烈·安德烈维奇·马尔可夫(Andrey AndreyevichMarkov，1856—1922)是著名俄罗斯数学家、圣彼得堡数学学派代表性人物，在概率论、数论、函数逼近论、微分方程等方面有重要贡献. 马尔可夫出生在莫斯科东南的梁赞(Ryazan)，17岁时

[图像描述] part03_937c8e971d8022b6099aec301439f359efa6b0d8dacde2bc3773680f5573387e.jpg

黑白年轻男性半身肖像：人物头发较深且略卷、留胡须，身穿深色西装与浅色衬衫，面部朝向画面一侧，背景为深色网点，照片四周有细黑框。

休息一会儿

小故事：马尔可夫决策过程与安德烈·马尔可夫

安德烈·安德烈维奇·马尔可夫(Andrey AndreyevichMarkov，1856—1922)是著名俄罗斯数学家、圣彼得堡数学学派代表性人物，在概率论、数论、函数逼近论、微分方程等方面有重要贡献.



马尔可夫出生在莫斯科东南的梁赞(Ryazan)，17岁时

切比雪夫在圣彼得堡大学培养出马尔可夫、李亚普诺夫、柯尔金、格拉维等著名数学家，还影响了圣彼得堡大学之外的很多数学家. 圣彼得堡学派标志着俄罗斯数学走到了世界前沿.

圣彼得堡学派标志着俄罗斯数学走到了世界前沿.

独立发现了一种线性常微分方程的解法，引起了圣彼得堡大学几位数学家的注意．1874年他考入圣彼得堡大学数学系，1878年毕业并留校任教，1884年获博士学位，导师是圣彼得堡学派领袖、著名数学家切比雪夫.此后马尔可夫一直在圣彼得堡大学任教．马尔可夫在早期主要是沿着切比雪夫开创的方向，改进和完善了大数定律和中心极限定理，但他最重要的工作无疑是开辟了随机过程这个领域.他在1906—1912年间提出了马尔可夫链，开创了对马尔可夫过程的研究.

他在1906—1912年间提出了马尔可夫链，开创了对马尔可夫过程的研究.现实世界里小到分子的布朗运动、大到传染病流行过程，马尔可夫过程几乎无所不在．在他的名著《概率演算》中，马尔可夫是以普希金的长诗《叶甫根尼·奥涅金》中元、辅音字母变化的规律为例来展示马尔可夫链的性质.马尔可夫决策过程是马尔可夫过程与确定性动态规划的结合，基本思想在二十世纪五十年代出现，此时马尔可夫已去世三十多年了.

马尔可夫的儿子也叫安德烈·安德烈维奇·马尔可夫(1903—1979)，也是著名数学家，数理逻辑中的“马尔可夫原则”(Markov Principle)、“马尔可夫规则”(Markov Rule)，理论计算机科学中图灵完备的“马尔可夫算法”等，是以小马尔可夫的名字命名的．马尔可夫的弟弟弗拉基米尔·安德烈维奇·马尔可夫(1871—1897)也是一位数学家，“马尔可夫兄弟不等式”就是以他和哥哥安德烈的名字命名的.

---

## 第 414 页

[Unsearchable PDF page 414]

---

## 第 415 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { t r } ( \mathbf { A } \mathbf { B } ) = \operatorname { t r } ( \mathbf { B } \mathbf { A } ) \ ,\tag{A.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \mathbf { A } ^ { \mathrm { T } } ) ^ { - 1 } = ( \mathbf { A } ^ { - 1 } ) ^ { \mathrm { T } } ,\tag{A.3}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \mathbf { A } \mathbf { B } ) ^ { - 1 } = \mathbf { B } ^ { - 1 } \mathbf { A } ^ { - 1 } \mathbf { \Psi } .\tag{A.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \mathbf { A B } ) ^ { \mathrm { T } } = \mathbf { B } ^ { \mathrm { T } } \mathbf { A } ^ { \mathrm { T } } \mathbf { \Psi } .\tag{A.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { t r } ( \mathbf { A } + \mathbf { B } ) = \operatorname { t r } ( \mathbf { A } ) + \operatorname { t r } ( \mathbf { B } ) \ ,\tag{A.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
( \mathbf { A } + \mathbf { B } ) ^ { \mathrm { T } } = \mathbf { A } ^ { \mathrm { T } } + \mathbf { B } ^ { \mathrm { T } } \ ,\tag{A.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { t r } ( \mathbf { A } \mathbf { B } \mathbf { C } ) = \operatorname { t r } ( \mathbf { B } \mathbf { C } \mathbf { A } ) = \operatorname { t r } ( \mathbf { C } \mathbf { A } \mathbf { B } ) \ .\tag{A.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname * { d e t } ( \mathbf { A } ) = \sum _ { { \pmb \sigma } \in S _ { n } } \operatorname { p a r } ( { \pmb \sigma } ) A _ { 1 \sigma _ { 1 } } A _ { 2 \sigma _ { 2 } } \ldots A _ { 1 \sigma _ { n } } \ ,\tag{A.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } ) = \operatorname { t r } ( \mathbf { A } ) ~ ,\tag{A.5}
$$

附 录

A 矩阵

A.1 基本演算

记实矩阵 $\mathbf { A } \in \mathbb { R } ^ { m \times n }$ 第i行第 $j$ 列的元素为 $( \mathbf { A } ) _ { i j } = A _ { i j }$ .矩阵 A 的转置(transpose)记为 $\mathbf { A } ^ { \mathrm { T } } , ( \mathbf { A } ^ { \mathrm { T } } ) _ { i j } = A _ { j i }$ .显然，

$$
( \mathbf { A } + \mathbf { B } ) ^ { \mathrm { T } } = \mathbf { A } ^ { \mathrm { T } } + \mathbf { B } ^ { \mathrm { T } } \ ,\tag{A.1}
$$

$$
( \mathbf { A B } ) ^ { \mathrm { T } } = \mathbf { B } ^ { \mathrm { T } } \mathbf { A } ^ { \mathrm { T } } \mathbf { \Psi } .\tag{A.2}
$$

常直接用I表示单位阵.

对于矩阵 $\mathbf { A } \in \mathbb { R } ^ { m \times n }$ ，若 m = n 则称为 n 阶方阵.

对于矩阵 $\mathbf { A } \in \mathbb { R } ^ { m \times n }$ ，若 m = n 则称为 n 阶方阵. 用 ${ \bf { I } } _ { n }$ 表示 n阶单位阵，方阵A的逆矩阵 ${ \bf A } ^ { - 1 }$ 满足 $\mathbf { A } \mathbf { A } ^ { - 1 } = \mathbf { A } ^ { - 1 } \mathbf { A } = \mathbf { I }$ 不难发现，

$$
( \mathbf { A } ^ { \mathrm { T } } ) ^ { - 1 } = ( \mathbf { A } ^ { - 1 } ) ^ { \mathrm { T } } ,\tag{A.3}
$$

$$
( \mathbf { A } \mathbf { B } ) ^ { - 1 } = \mathbf { B } ^ { - 1 } \mathbf { A } ^ { - 1 } \mathbf { \Psi } .\tag{A.4}
$$

对于n阶方阵A，它的迹(trace)是主对角线上的元素之和，即 $\operatorname { t r } ( \mathbf { A } ) \ =$ $\textstyle \sum _ { i = 1 } ^ { n } A _ { i i }$ .

迹有如下性质：

$$
\operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } ) = \operatorname { t r } ( \mathbf { A } ) ~ ,\tag{A.5}
$$

$$
\operatorname { t r } ( \mathbf { A } + \mathbf { B } ) = \operatorname { t r } ( \mathbf { A } ) + \operatorname { t r } ( \mathbf { B } ) \ ,\tag{A.6}
$$

$$
\operatorname { t r } ( \mathbf { A } \mathbf { B } ) = \operatorname { t r } ( \mathbf { B } \mathbf { A } ) \ ,\tag{A.7}
$$

$$
\operatorname { t r } ( \mathbf { A } \mathbf { B } \mathbf { C } ) = \operatorname { t r } ( \mathbf { B } \mathbf { C } \mathbf { A } ) = \operatorname { t r } ( \mathbf { C } \mathbf { A } \mathbf { B } ) \ .\tag{A.

\tag{A.8}
$$

n 阶方阵 A 的行列式(determinant)定义为

$$
\operatorname * { d e t } ( \mathbf { A } ) = \sum _ { { \pmb \sigma } \in S _ { n } } \operatorname { p a r } ( { \pmb \sigma } ) A _ { 1 \sigma _ { 1 } } A _ { 2 \sigma _ { 2 } } \ldots A _ { 1 \sigma _ { n } } \ ,\tag{A.9}
$$

其中 $S _ { n }$ 为所有 n 阶排列(permutation)的集合，par(σ)的值为-1 或 +1 取决于 $\pmb { \sigma } = ( \sigma _ { 1 } , \sigma _ { 2 } , \ldots , \sigma _ { n } )$ 为奇排列或偶排列，即其中出现降序的次数为奇数或偶

---

## 第 416 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { d e t } ( \mathbf { A } ^ { n } ) = \operatorname* { d e t } ( \mathbf { A } ) ^ { n } ~ .\tag{A.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left( \frac { \partial \mathbf { a } } { \partial x } \right) _ { i } = \frac { \partial a _ { i } } { \partial x } \mathrm { ~ , ~ }\tag{A.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \operatorname* { d e t } ( { \bf A } ^ { \mathrm { T } } ) = \operatorname* { d e t } ( { \bf A } ) \ , } \end{array}\tag{A.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left( \frac { \partial x } { \partial a } \right) _ { i } = \frac { \partial x } { \partial a _ { i } } \ .\tag{A.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { d e t } ( \mathbf { A } ) = \operatorname* { d e t } { \binom { A _ { 1 1 } } { A _ { 2 1 } } } \ A _ { 1 2 } ) = A _ { 1 1 } A _ { 2 2 } - A _ { 1 2 } A _ { 2 1 } \ .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left( \frac { \partial { \bf A } } { \partial x } \right) _ { i j } = \frac { \partial A _ { i j } } { \partial x } \mathrm { ~ , ~ }\tag{A.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\| \mathbf { A } \| _ { F } = \left( \operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } \mathbf { A } ) \right) ^ { 1 / 2 } = \left( \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { n } A _ { i j } ^ { 2 } \right) ^ { 1 / 2 } ~ .\tag{A.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \operatorname* { d e t } ( c \mathbf { A } ) = c ^ { n } \operatorname* { d e t } ( \mathbf { A } ) \ , } \end{array}\tag{A.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \mathrm { d e t } ( { \bf A } { \bf B } ) = \mathrm { d e t } ( { \bf A } ) \mathrm { d e t } ( { \bf B } ) , } \end{array}\tag{A.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \operatorname* { d e t } ( { \bf A } ^ { - 1 } ) = \operatorname* { d e t } ( { \bf A } ) ^ { - 1 } ~ , } \end{array}\tag{A.13}
$$

数，例如(1,3,2)中降序次数为1，(1,4,3,2)中降序次数为2. 对于单位阵，有$\begin{array} { r } { \operatorname* { d e t } ( \mathbf { I } ) = 1 } \end{array}$ .对于2阶方阵，有

$$
\operatorname* { d e t } ( \mathbf { A } ) = \operatorname* { d e t } { \binom { A _ { 1 1 } } { A _ { 2 1 } } } \ A _ { 1 2 } ) = A _ { 1 1 } A _ { 2 2 } - A _ { 1 2 } A _ { 2 1 } \ .
$$

n阶方阵 A的行列式有如下性质：

$$
\begin{array} { r } { \operatorname* { d e t } ( c \mathbf { A } ) = c ^ { n } \operatorname* { d e t } ( \mathbf { A } ) \ , } \end{array}\tag{A.10}
$$

$$
\begin{array} { r } { \operatorname* { d e t } ( { \bf A } ^ { \mathrm { T } } ) = \operatorname* { d e t } ( { \bf A } ) \ , } \end{array}\tag{A.

} \end{array}\tag{A.11}
$$

$$
\begin{array} { r } { \mathrm { d e t } ( { \bf A } { \bf B } ) = \mathrm { d e t } ( { \bf A } ) \mathrm { d e t } ( { \bf B } ) , } \end{array}\tag{A.12}
$$

$$
\begin{array} { r } { \operatorname* { d e t } ( { \bf A } ^ { - 1 } ) = \operatorname* { d e t } ( { \bf A } ) ^ { - 1 } ~ , } \end{array}\tag{A.13}
$$

$$
\operatorname* { d e t } ( \mathbf { A } ^ { n } ) = \operatorname* { d e t } ( \mathbf { A } ) ^ { n } ~ .\tag{A.14}
$$

矩阵 $\mathbf { A } \in \mathbb { R } ^ { m \times n }$ 的·Frobenius 范数定义为

$$
\| \mathbf { A } \| _ { F } = \left( \operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } \mathbf { A } ) \right) ^ { 1 / 2 } = \left( \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { n } A _ { i j } ^ { 2 } \right) ^ { 1 / 2 } ~ .\tag{A.

\tag{A.15}
$$

容易看出，矩阵的 Frobenius范数就是将矩阵张成向量后的 $\mathrm { L } _ { 2 }$ 范数.

A.2 导数

向量 a 相对于标量 x 的导数(derivative)，以及 x 相对于 a的导数都是向量，其第i个分量分别为

$$
\left( \frac { \partial \mathbf { a } } { \partial x } \right) _ { i } = \frac { \partial a _ { i } } { \partial x } \mathrm { ~ , ~ }\tag{A.16}
$$

$$
\left( \frac { \partial x } { \partial a } \right) _ { i } = \frac { \partial x } { \partial a _ { i } } \ .\tag{A.17}
$$

类似的，矩阵A对于标量x的导数，以及x对于A的导数都是矩阵，其第i行第j列上的元素分别为

$$
\left( \frac { \partial { \bf A } } { \partial x } \right) _ { i j } = \frac { \partial A _ { i j } } { \partial x } \mathrm { ~ , ~ }\tag{A.18}
$$

---

## 第 417 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \mathrm { t r } ( \mathbf { A } \mathbf { B } ) } { \partial \mathbf { A } } = \mathbf { B } ^ { \mathrm { T } } .\tag{A.26}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left( \nabla ^ { 2 } f \left( \pmb { x } \right) \right) _ { i j } = \frac { \partial ^ { 2 } f ( \pmb { x } ) } { \partial x _ { i } \partial x _ { j } } \ .\tag{A.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \mathrm { t r } ( \mathbf { A } ) } { \partial \mathbf { A } } = \mathbf { I } \ ,\tag{A.28}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } \mathbf { B } ) } { \partial \mathbf { A } } = \mathbf { B } \ ,\tag{A.27}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial { { \pmb x } ^ { \mathrm { T } } } { \pmb a } } { \partial { \pmb x } } = \frac { \partial { \pmb a } ^ { \mathrm { T } } { \pmb x } } { \partial { \pmb x } } = { \pmb a } \ ,\tag{A.22}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left( \frac { \partial x } { \partial { \bf A } } \right) _ { i j } = \frac { \partial x } { \partial A _ { i j } } .\tag{A.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \frac { \partial { \bf A } ^ { - 1 } } { \partial x } } = - { \bf A } ^ { - 1 } { \frac { \partial { \bf A } } { \partial x } } { \bf A } ^ { - 1 } .\tag{A.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \operatorname { t r } ( \mathbf { A } \mathbf { B } \mathbf { A } ^ { \mathrm { T } } ) } { \partial \mathbf { A } } = \mathbf { A } ( \mathbf { B } + \mathbf { B } ^ { \mathrm { T } } ) .\tag{A.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial { \bf A } { \bf B } } { \partial x } = \frac { \partial { \bf A } } { \partial x } { \bf B } + { \bf A } \frac { \partial { \bf B } } { \partial x } .\tag{A.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \mathrm { t r } ( \mathbf { A } \mathbf { B } ) } { \partial A _ { i j } } = B _ { j i } \ ,\tag{A.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \bigl ( } \nabla f \left( \mathbf { x } \right) { \bigr ) } _ { i } = { \frac { \partial f ( \mathbf { x } ) } { \partial x _ { i } } } \ ,\tag{A.20}
$$

$$
\left( \frac { \partial x } { \partial { \bf A } } \right) _ { i j } = \frac { \partial x } { \partial A _ { i j } } .\tag{A.19}
$$

对于函数 ${ f } ( { \pmb x } )$ ，假定其对向量的元素可导，则 $\pmb { f } ( \pmb { x } )$ 关于x的一阶导数是一个向量，其第i个分量为

$$
{ \bigl ( } \nabla f \left( \mathbf { x } \right) { \bigr ) } _ { i } = { \frac { \partial f ( \mathbf { x } ) } { \partial x _ { i } } } \ ,\tag{A.20}
$$

$\ b { f } ( \ b { x } )$ 关于 x的二阶导数是称为海森矩阵(Hessian matrix)的一个方阵，其第 i行第 $j$ 列上的元素为

$$
\left( \nabla ^ { 2 } f \left( \pmb { x } \right) \right) _ { i j } = \frac { \partial ^ { 2 } f ( \pmb { x } ) } { \partial x _ { i } \partial x _ { j } } \ .\tag{A.21}
$$

向量和矩阵的导数满足乘法法则(product rule)

a相对于x为常向量.

$$
\frac { \partial { { \pmb x } ^ { \mathrm { T } } } { \pmb a } } { \partial { \pmb x } } = \frac { \partial { \pmb a } ^ { \mathrm { T } } { \pmb x } } { \partial { \pmb x } } = { \pmb a } \ ,\tag{A.22}
$$

$$
\frac { \partial { \bf A } { \bf B } } { \partial x } = \frac { \partial { \bf A } } { \partial x } { \bf B } + { \bf A } \frac { \partial { \bf B } } { \partial x } .\tag{A.23}
$$

由 $\mathbf { A } ^ { - 1 } \mathbf { A } = \mathbf { I }$ 和式(A.23)，逆矩阵的导数可表示为

$$
{ \frac { \partial { \bf A } ^ { - 1 } } { \partial x } } = - { \bf A } ^ { - 1 } { \frac { \partial { \bf A } } { \partial x } } { \bf A } ^ { - 1 } .\tag{A.24}
$$

若求导的标量是矩阵A的元素，则有

$$
\frac { \partial \mathrm { t r } ( \mathbf { A } \mathbf { B } ) } { \partial A _ { i j } } = B _ { j i } \ ,\tag{A.

\tag{A.25}
$$

$$
\frac { \partial \mathrm { t r } ( \mathbf { A } \mathbf { B } ) } { \partial \mathbf { A } } = \mathbf { B } ^ { \mathrm { T } } .\tag{A.26}
$$

进而有

$$
\frac { \partial \operatorname { t r } ( \mathbf { A } ^ { \mathrm { T } } \mathbf { B } ) } { \partial \mathbf { A } } = \mathbf { B } \ ,\tag{A.27}
$$

$$
\frac { \partial \mathrm { t r } ( \mathbf { A } ) } { \partial \mathbf { A } } = \mathbf { I } \ ,\tag{A.28}
$$

$$
\frac { \partial \operatorname { t r } ( \mathbf { A } \mathbf { B } \mathbf { A } ^ { \mathrm { T } } ) } { \partial \mathbf { A } } = \mathbf { A } ( \mathbf { B } + \mathbf { B } ^ { \mathrm { T } } ) .\tag{A.29}
$$

---

## 第 418 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial f ( \boldsymbol { x } ) } { \partial \boldsymbol { x } } = \frac { \partial g \left( h \left( \boldsymbol { x } \right) \right) } { \partial h ( \boldsymbol { x } ) } \cdot \frac { \partial h ( \boldsymbol { x } ) } { \partial \boldsymbol { x } } \mathrm { ~ . ~ }\tag{A.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \| \mathbf { A } \| _ { F } ^ { 2 } } { \partial \mathbf { A } } = \frac { \partial \operatorname { t r } ( \mathbf { A } \mathbf { A } ^ { \mathrm { T } } ) } { \partial \mathbf { A } } = 2 \mathbf { A } ~ .\tag{A.30}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \bf A } = { \bf U } { \bf \Sigma } { \bf V } ^ { \mathrm { T } } \mathrm { ~ , ~ }\tag{A.33}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \underset { \widetilde { \mathbf { A } } \in \mathbb { R } ^ { m \times n } } { \operatorname* { m i n } } } & { \| \mathbf { A } - \widetilde { \mathbf { A } } \| _ { F } } \\
 & { } \\
 { \mathrm { s . t . } } & { \mathrm { r a n k } ( \widetilde { \mathbf { A } } ) = k \ . } \end{array}\tag{A.34}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { c } { \displaystyle \frac { \partial } { \partial x } ( \mathbf { A } x - b ) ^ { \mathrm { T } } \mathbf { W } ( \mathbf { A } x - b ) = \frac { \partial ( \mathbf { A } x - b ) } { \partial x } \cdot 2 \mathbf { W } ( \mathbf { A } x - b ) } \\
 { = 2 \mathbf { A } \mathbf { W } ( \mathbf { A } x - b ) . } \end{array}\tag{A.32}
$$

由式(A.15)和(A.29)有

$$
\frac { \partial \| \mathbf { A } \| _ { F } ^ { 2 } } { \partial \mathbf { A } } = \frac { \partial \operatorname { t r } ( \mathbf { A } \mathbf { A } ^ { \mathrm { T } } ) } { \partial \mathbf { A } } = 2 \mathbf { A } ~ .\tag{A.30}
$$

链式法则(chain rule)是计算复杂导数时的重要工具. 简单地说，若函数 f是 $g$ 和h的复合，即 $f ( x ) = g \left( h \left( x \right) \right)$ ，则有

$$
\frac { \partial f ( \boldsymbol { x } ) } { \partial \boldsymbol { x } } = \frac { \partial g \left( h \left( \boldsymbol { x } \right) \right) } { \partial h ( \boldsymbol { x } ) } \cdot \frac { \partial h ( \boldsymbol { x } ) } { \partial \boldsymbol { x } } \mathrm { ~ .

~ }\tag{A.31}
$$

例如在计算下式时，将Ax-b看作一个整体可简化计算：

$$
\begin{array} { c } { \displaystyle \frac { \partial } { \partial x } ( \mathbf { A } x - b ) ^ { \mathrm { T } } \mathbf { W } ( \mathbf { A } x - b ) = \frac { \partial ( \mathbf { A } x - b ) } { \partial x } \cdot 2 \mathbf { W } ( \mathbf { A } x - b ) } \\
 { = 2 \mathbf { A } \mathbf { W } ( \mathbf { A } x - b ) . }

\end{array}\tag{A.32}
$$

A.3 奇异值分解

任意实矩阵 $\mathbf { A } \in \mathbb { R } ^ { m \times n }$ 都可分解为

$$
{ \bf A } = { \bf U } { \bf \Sigma } { \bf V } ^ { \mathrm { T } } \mathrm { ~ , ~ }\tag{A.33}
$$

其中， $\mathbf { U } \in \mathbb { R } ^ { m \times m }$ 是满足 ${ \bf U } ^ { \mathrm { T } } { \bf U } = { \bf I }$ 的 $_ m$ 阶酉矩阵(unitary matrix); $\mathbf { V } \in \mathbb { R } ^ { n \times n }$ 是满足 $\mathbf { v } ^ { \mathrm { T } } \mathbf { V } = \mathbf { I }$ 的 n 阶酉矩阵; $\pmb { \Sigma } \in \mathbb { R } ^ { m \times n }$ 是 $m \times n$ 的矩阵，其中 $( \pmb { \Sigma } ) _ { i i } = \sigma _ { i }$ 且其他位置的元素均为 $0 , \sigma _ { i }$ 为非负实数且满足 $\sigma _ { 1 } \geqslant \sigma _ { 2 } \geqslant . . .

. . \geqslant 0 .$

常将奇异值按降序排列以确保∑的唯一性.

当A 为对称正定矩阵时，奇异值分解与特征值分解结果相同.

式(A.33)中的分解称为奇异值分解(Singular Value Decomposition，简称SVD)，其中 U 的列向量 $\pmb { u } _ { i } \in \mathbb { R } ^ { m }$ 称为 A 的左奇异向量(left-singular vector)，V 的列向量 $\pmb { v } _ { i } \in \mathbb { R } ^ { n }$ 称为 A 的右奇异向量(right-singular vector)， $\sigma _ { i }$ 称为奇异值(singular value). 矩阵 A 的秩(rank)就等于非零奇异值的个数.

矩阵 A 的秩(rank)就等于非零奇异值的个数.

奇异值分解有广泛的用途，例如对于低秩矩阵近似(low-rank matrix ap-proximation)问题，给定一个秩为 r的矩阵 A，欲求其最优 k 秩近似矩阵 $\widetilde { \mathbf { A } } .$ $k \leqslant r ,$ 该问题可形式化为

$$
\begin{array} { r l } { \underset { \widetilde { \mathbf { A } } \in \mathbb { R } ^ { m \times n } } { \operatorname* { m i n } } } & { \| \mathbf { A } - \widetilde { \mathbf { A } } \| _ { F } } \\
 & { } \\
 { \mathrm { s . t . } } & { \mathrm { r a n k } ( \widetilde { \mathbf { A } } ) = k \ . } \end{array}\tag{A.34}
$$

---

## 第 419 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L ( { \bf { x } } , \lambda ) = f ( { \bf { x } } ) + \lambda g ( { \bf { x } } ) \ ,\tag{B.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\nabla f ( { \pmb x } ^ { * } ) + \lambda \nabla g ( { \pmb x } ^ { * } ) = 0 ,\tag{B.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { A } _ { k } = \mathbf { U } _ { k } \pmb { \Sigma } _ { k } \mathbf { V } _ { k } ^ { \mathrm { T } }\tag{A.35}
$$

奇异值分解提供了上述问题的解析解:对矩阵A进行奇异值分解后，将矩阵Σ中的 $r - k$ 个最小的奇异值置零获得矩阵 $\Sigma _ { k } ,$ 即仅保留最大的k个奇异值,则

$$
\mathbf { A } _ { k } = \mathbf { U } _ { k } \pmb { \Sigma } _ { k } \mathbf { V } _ { k } ^ { \mathrm { T } }\tag{A.35}
$$

就是式(A.34)的最优解，其中 $\mathbf { U } _ { k }$ 和 $\mathbf { V } _ { k }$ 分别是式(A.33)中的前k列组成的矩阵. 这个结果称为 Eckart-Young-Mirsky 定理.

B优化

B.1 拉格朗日乘子法

拉格朗日乘子法(Lagrange multipliers)是一种寻找多元函数在一组约束下的极值的方法.通过引入拉格朗日乘子，可将有d个变量与k个约束条件的最优化问题转化为具有 $d + k$ 个变量的无约束优化问题求解.

先考虑一个等式约束的优化问题.假定x为d维向量，欲寻找x的某个取值 $\pmb { x } ^ { * }$ ，使目标函数 $\ b { f } ( \ b { x } )$ 最小且同时满足 $g ( { \pmb x } ) = 0$ 的约束.从几何角度看，该问题的目标是在由方程 $\pmb { g } ( \pmb { x } ) = 0$ 确定的d-1维曲面上寻找能使目标函数 $\pmb { f } ( \pmb { x } )$ 最小化的点，此时不难得到如下结论：

函数等值线与约束曲面相切.

可通过反证法证明：若梯度 $\nabla f ( { \pmb x } ^ { * } )$ 与约束曲面不正交，则仍可在约束曲面上移动该点使函数值进一步下降.

● 对于约束曲面上的任意点 ${ \pmb x } ,$ 该点的梯度 $\nabla g ( { \pmb x } )$ 正交于约束曲面;

● 在最优点 $\pmb { x } ^ { * }$ ，目标函数在该点的梯度 $\nabla f ( { \pmb x } ^ { * } )$ 正交于约束曲面.

由此可知，在最优点 $\pmb { x } ^ { * }$ ，如附图B.1所示，梯度 $\nabla g ( { \pmb x } )$ 和 $\nabla f ( { \pmb x } )$ 的方向必相同或相反，即存在 $\lambda \neq 0$ 使得

$$
\nabla f ( { \pmb x } ^ { * } ) + \lambda \nabla g ( { \pmb x } ^ { * } ) = 0 ,\tag{B.1}
$$

对等式约束，入可能为正也可能为负.

λ称为拉格朗日乘子．定义拉格朗日函数

$$
L ( { \bf { x } } , \lambda ) = f ( { \bf { x } } ) + \lambda g ( { \bf { x } } ) \ ,\tag{B.2}
$$

不难发现，将其对x的偏导数 $\nabla _ { \pmb { x } } L ( \pmb { x } , \lambda )$ 置零即得式(B.1)，同时，将其对λ的偏导数 $\nabla _ { \lambda } L ( { \pmb x } , \lambda )$ 置零即得约束条件 $g ( { \pmb x } ) = 0 .$ 于是，原约束优化问题可转化为对拉格朗日函数 $L ( { \pmb x } , \lambda )$ 的无约束优化问题

---

## 第 420 页

[Source visual] 机器学习 周志华.pdf: (a) 等式约束
Context: 403

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l l } { \displaystyle \operatorname* { m i n } _ { \begin{array} { l } { x } \\
 { } \\
 { \mathrm { s . t . } } \end{array} } f ( { \boldsymbol x } ) } \\ { \displaystyle } \\ { g _ { j } ( { \boldsymbol x } ) \leqslant 0 } & { ( j = 1 , \ldots , n ) . } \end{array}\tag{B.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { g ( \pmb { x } ) \leqslant 0 ; } \\
 { \lambda \geqslant 0 ; } \\
 { \mu _ { j } g _ { j } ( \pmb { x } ) = 0 . } \end{array} \right.\tag{B.3}
$$

[Source visual] 机器学习 周志华.pdf: (b) 不等式约束 附图B.1 拉格朗日乘子法的几何含义：在(a)等式约束 $g ( { \pmb x } ) = 0$ 或(b)不等式约束$g ( \pmb { x } ) \leqslant 0 \top$ ，最小化目标函数 $f ( { \pmb x } )$ .

红色曲线表示 $g ( { \pmb x } ) = 0$ 构成的曲面，而其围成的阴影区域表示 $g ( { \pmb x } ) < 0$
Context: 现在考虑不等式约束 $g ( \pmb { x } ) \ \leqslant \ 0$ ，如附图B.1所示，此时最优点 $\scriptstyle { \pmb { x } } ^ { * }$ 或在$g ( \pmb { x } ) ~ < ~ 0$ 的区域中，或在边界 $g ( { \pmb x } ) = 0$ 上.

对于 $g ( \pmb { x } ) < 0$ 的情形，约束$g ( { \pmb x } ) \leqslant 0$ 不起作用，可直接通过条件 $\nabla f ( { \boldsymbol { x } } ) = 0$ 来获得最优点；这等价于将λ置零然后对 $\nabla _ { \boldsymbol { x } } L ( \boldsymbol { x } , \lambda )$ 置零得到最优点.

\lambda )$ 置零得到最优点. $g ( { \pmb x } ) = 0$ 的情形类似于上面等式约束的分析，但需注意的是，此时 $\nabla f ( x ^ { * } )$ 的方向必与 $\nabla g ( { \pmb x } ^ { * } )$ 相反，即存在常数$\l

(a) 等式约束

(b) 不等式约束
附图B.1 拉格朗日乘子法的几何含义：在(a)等式约束 $g ( { \pmb x } ) = 0$ 或(b)不等式约束$g ( \pmb { x } ) \leqslant 0 \top$ ，最小化目标函数 $f ( { \pmb x } )$ .红色曲线表示 $g ( { \pmb x } ) = 0$ 构成的曲面，而其围成的阴影区域表示 $g ( { \pmb x } ) < 0$

现在考虑不等式约束 $g ( \pmb { x } ) \ \leqslant \ 0$ ，如附图B.1所示，此时最优点 $\scriptstyle { \pmb { x } } ^ { * }$ 或在$g ( \pmb { x } ) ~ < ~ 0$ 的区域中，或在边界 $g ( { \pmb x } ) = 0$ 上.对于 $g ( \pmb { x } ) < 0$ 的情形，约束$g ( { \pmb x } ) \leqslant 0$ 不起作用，可直接通过条件 $\nabla f ( { \boldsymbol { x } } ) = 0$ 来获得最优点；这等价于将λ置零然后对 $\nabla _ { \boldsymbol { x } } L ( \boldsymbol { x } ,

\lambda )$ 置零得到最优点. $g ( { \pmb x } ) = 0$ 的情形类似于上面等式约束的分析，但需注意的是，此时 $\nabla f ( x ^ { * } )$ 的方向必与 $\nabla g ( { \pmb x } ^ { * } )$ 相反，即存在常数$\lambda > 0$ 使得 $\nabla f ( { \pmb x } ^ { * } ) + \lambda \nabla g ( { \pmb x } ^ { * } ) = 0$ .整合这两种情形，必满足 $\lambda g ( \pmb { x } ) = 0 .$ 因此，在约束 $g ( \pmb { x } ) \leqslant 0$ 下最小化 $f ( { \pmb x } )$ ，可转化为在如下约束下最小化式(B.2)的拉格朗日函数：

$$
\left\{ \begin{array} { l l } { g ( \pmb { x } ) \leqslant 0 ; } \\
 { \lambda \geqslant 0 ; } \\
 { \mu _ { j } g _ { j } ( \pmb { x } ) = 0 . } \end{array} \right.\tag{B.3}
$$

式(B.3)称为 Karush-Kuhn-Tucker (简称KKT)条件.

\end{array} \right.\tag{B.3}
$$

式(B.3)称为 Karush-Kuhn-Tucker (简称KKT)条件.

上述做法可推广到多个约束.考虑具有m个等式约束和n个不等式约束，且可行域 $\mathbb { D } \subset \mathbb { R } ^ { d }$ 非空的优化问题

$$
\begin{array} { l l } { \displaystyle \operatorname* { m i n } _ { \begin{array} { l } { x } \\
 { } \\
 { \mathrm { s . t . } } \end{array} } f ( { \boldsymbol x } ) } \\ { \displaystyle } \\ { g _ { j } ( { \boldsymbol x } ) \leqslant 0 } & { ( j = 1 , \ldots , n ) . } \end{array}\tag{B.4}
$$

引入拉格朗日乘子 $\pmb { \lambda } = ( \lambda _ { 1 } , \lambda _ { 2 } , \ldots , \lambda _ { m } ) ^ { \operatorname { T } }$ 和 $\pmb { \mu } = ( \mu _ { 1 } , \mu _ { 2 } , \ldots , \mu _ { n } ) ^ { \mathrm { T } }$ ，相应的拉格

---

## 第 421 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \Gamma ( \lambda , \pmb { \mu } ) = \operatorname* { i n f } _ { \pmb { x } \in \mathbb { D } } L ( \pmb { x } , \lambda , \pmb { \mu } ) } \\
 { \displaystyle = \operatorname* { i n f } _ { \pmb { x } \in \mathbb { D } } \left( f ( \pmb { x } ) + \sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( \pmb { x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( \pmb { x } ) \right) } \end{array}\tag{B.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Gamma ( \lambda , \mu ) \leqslant p ^ { * } \ ,\tag{B.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { g _ { j } ( { \pmb x } ) \leqslant 0 ; } \\
 { \mu _ { j } \geqslant 0 ; } \\
 { \mu _ { j } g _ { j } ( { \pmb x } ) = 0 . } \end{array} \right.\tag{B.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( { \pmb x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( { \pmb x } ) \leqslant 0 \ ,\tag{B.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L ( { \pmb x } , \lambda , \mu ) = f ( { \pmb x } ) + \sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( { \pmb x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( { \pmb x } ) \ ,\tag{B.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Gamma ( \lambda , \mu ) = \operatorname* { i n f } _ { x \in \mathbb { D } } L ( x , \lambda , \mu ) \leqslant L ( { \tilde { x } } , \lambda , \mu ) \leqslant f ( { \tilde { x } } ) .\tag{B.9}
$$

朗日函数为

$$
L ( { \pmb x } , \lambda , \mu ) = f ( { \pmb x } ) + \sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( { \pmb x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( { \pmb x } ) \ ,\tag{B.5}
$$

由不等式约束引入的KKT 条件 $( j = 1 , 2 , \ldots , n )$ 为

$$
\left\{ \begin{array} { l l } { g _ { j } ( { \pmb x } ) \leqslant 0 ; } \\
 { \mu _ { j } \geqslant 0 ; } \\
 { \mu _ { j } g _ { j } ( { \pmb x } ) = 0 . } \end{array} \right.\tag{B.6}
$$

一个优化问题可以从两个角度来考察，即“主问题”(primal problem)和“对偶问题”(dual problem).

对主问题(B.4)，基于式(B.5)，其拉格朗日“对偶函数”(dual function) Γ : $\mathbb { R } ^ { m } \times \mathbb { R } ^ { n } \mapsto$ R定义为

在推导对偶问题时，常通过将拉格朗日乘子$\mathbf { } L ( \pmb { x } , \lambda , \mu )$ 对x求导并令导数为 0，来获得对偶函数的表达形式.

$\pmb { \mu } \succeq 0$ 表示 $\pmb { \mu }$ 的分量均为非负.

$$
\begin{array} { l } { \displaystyle \Gamma ( \lambda , \pmb { \mu } ) = \operatorname* { i n f } _ { \pmb { x } \in \mathbb { D } } L ( \pmb { x } , \lambda , \pmb { \mu } ) } \\
 { \displaystyle = \operatorname* { i n f } _ { \pmb { x } \in \mathbb { D } } \left( f ( \pmb { x } ) + \sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( \pmb { x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( \pmb { x } ) \right) } \end{array}\tag{B.

7}
$$

若 ${ \tilde { \pmb x } } \in \mathbb { D }$ 为主问题(B.4)可行域中的点，则对任意 $\pmb { \mu } \succeq 0$ 和λ都有

$$
\sum _ { i = 1 } ^ { m } \lambda _ { i } h _ { i } ( { \pmb x } ) + \sum _ { j = 1 } ^ { n } \mu _ { j } g _ { j } ( { \pmb x } ) \leqslant 0 \ ,\tag{B.8}
$$

进而有

$$
\Gamma ( \lambda , \mu ) = \operatorname* { i n f } _ { x \in \mathbb { D } } L ( x , \lambda , \mu ) \leqslant L ( { \tilde { x } } , \lambda , \mu ) \leqslant f ( { \tilde { x } } ) .\tag{B.9}
$$

若主问题(B.4)的最优值为 $p ^ { * }$ ，则对任意 $\pmb { \mu } \succeq 0$ 和λ都有

$$
\Gamma ( \lambda , \mu ) \leqslant p ^ { * } \ ,\tag{B.10}
$$

即对偶函数给出了主问题最优值的下界.显然，这个下界取决于 $\pmb { \mu }$ 和λ的值.

10}
$$

即对偶函数给出了主问题最优值的下界.显然，这个下界取决于 $\pmb { \mu }$ 和λ的值.于是，一个很自然的问题是:基于对偶函数能获得的最好下界是什么？这就引出了优化问题

---

## 第 422 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \operatorname* { m i n } _ { \boldsymbol { x } } ~ \frac { 1 } { 2 } \boldsymbol { x } ^ { \mathrm { T } } \mathbf { Q } \boldsymbol { x } + \boldsymbol { c } ^ { \mathrm { T } } \boldsymbol { x } } \\
 { \mathrm { s . t . } ~ \mathbf { A } \boldsymbol { x } \leqslant \boldsymbol { b } , } \end{array}\tag{B.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname * { m a x } _ { \lambda , \mu } \Gamma ( \lambda , \mu ) \mathrm { s . t . } \mu \succeq 0 .\tag{B.11}
$$

$$
\operatorname * { m a x } _ { \lambda , \mu } \Gamma ( \lambda , \mu ) \mathrm { s . t . } \mu \succeq 0 .\tag{B.11}
$$

式(B.11)就是主问题(B.4)的对偶问题，其中λ和 $\pmb { \mu }$ 称为“对偶变量”(dualvariable). 无论主问题(B.4)的凸性如何，对偶问题(B.11)始终是凸优化问题.

无论主问题(B.4)的凸性如何，对偶问题(B.11)始终是凸优化问题.

考虑式(B.11)的最优值 $d ^ { * }$ ，显然有 $d ^ { * } \leqslant p ^ { * }$ ，这称为“弱对偶性”(weakduality)成立；若 $d ^ { * } = p ^ { * }$ ，则称为“强对偶性”(strong duality)成立，此时由对偶问题能获得主问题的最优下界．对于一般的优化问题，强对偶性通常不成立但是,若主问题为凸优化问题，如式(B.4)中 ${ f } ( { \pmb x } )$ 和 $| g _ { j } ( \pmb { x } )$ 均为凸函数， $h _ { i } ( \pmb { x } )$ 为仿射函数，且其可行域中至少有一点使不等式约束严格成立，则此时强对偶性成立．值得注意的是，在强对偶性成立时，将拉格朗日函数分别对原变量和对偶变量求导，再并令导数等于零，即可得到原变量与对偶变量的数值关系．于是对偶问题解决了，主问题也就解决了.

这称为 Slater 条件.

这称为 Slater 条件.

B.2 二次规划

二次规划(Quadratic Programming，简称 QP)是一类典型的优化问题，包括凸二次优化和非凸二次优化.在此类问题中，目标函数是变量的二次函数，而约束条件是变量的线性不等式.

非标准二次规划问题中可以包含等式约束.注意到等式约束能用两个不等式约束来代替；不等式约束可通过增加松弛变量的方式转化为等式约束.

假定变量个数为 $d ,$ 约束条件的个数为 $m ,$ 则标准的二次规划问题形如

$$
\begin{array} { l } { \displaystyle \operatorname* { m i n } _ { \boldsymbol { x } } ~ \frac { 1 } { 2 } \boldsymbol { x } ^ { \mathrm { T } } \mathbf { Q } \boldsymbol { x } + \boldsymbol { c } ^ { \mathrm { T } } \boldsymbol { x } } \\
 { \mathrm { s . t . }

t . } ~ \mathbf { A } \boldsymbol { x } \leqslant \boldsymbol { b } , } \end{array}\tag{B.12}
$$

其中 x 为 d 维向量， $\mathbf { Q } \in \mathbb { R } ^ { d \times d }$ 为实对称矩阵， $\mathbf { A } \in \mathbb { R } ^ { m \times d }$ 为实矩阵， $\pmb { b } \in \mathbb { R } ^ { m }$ 和$\pmb { c } \in \mathbb { R } ^ { d }$ 为实向量， $\mathbf { A } { \boldsymbol { \mathbf { \mathit { x } } } } \leqslant b$ 的每一行对应一个约束.

若 $\mathbf { Q }$ 为半正定矩阵，则式(B.12)目标函数是凸函数，相应的二次规划是凸二次优化问题；此时若约束条件 $\mathbf { A } { \boldsymbol { \mathbf { \mathit { x } } } } \leqslant b$ 定义的可行域不为空，且目标函数在此可行域有下界，则该问题将有全局最小值.若Q为正定矩阵，则该问题有唯一的全局最小值.若Q为非正定矩阵，则式(B.12)是有多个平稳点和局部极小点的 NP 难问题.

常用的二次规划解法有椭球法(ellipsoidmethod)、内点法(interiorpoint)、增广拉格朗日法(augmented Lagrangian)、梯度投影法(gradient pro-jection)等.若 $\mathbf { Q }$ 为正定矩阵，则相应的二次规划问题可由椭球法在多项式时间内求解.

---

## 第 423 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( \mathbf { x } ^ { t + 1 } ) < f ( \mathbf { x } ^ { t } ) , \ t = 0 , 1 , 2 , \ldots\tag{B.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \begin{array} { l } { \operatorname* { m i n } _ { \mathbf { X } } \mathbf { C } \cdot \mathbf { X } } \\
 { \mathrm { s . t . } \mathbf { A } _ { i } \cdot \mathbf { X } = b _ { i } \ , \ i = 1 , 2 , \ldots , m } \\
 { \mathbf { X } \succeq 0 \ . } \end{array} }\tag{B.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { C } \cdot \mathbf { X } = \sum _ { i = 1 } ^ { d } \sum _ { j = 1 } ^ { d } C _ { i j } X _ { i j } \ ,\tag{B.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { f ( \pmb { x } + \Delta \pmb { x } ) \simeq f ( \pmb { x } ) + \Delta \pmb { x } ^ { \mathrm { T } } \nabla f ( \pmb { x } ) \ , } \end{array}\tag{B.16}
$$

B.3 半正定规划

半正定规划(Semi-Definite Programming，简称SDP)是一类凸优化问题其中的变量可组织成半正定对称矩阵形式，且优化问题的目标函数和约束都是这些变量的线性函数

给定 $d \times d$ 的对称矩阵X、 $\mathbf { C } ,$

$$
\mathbf { C } \cdot \mathbf { X } = \sum _ { i = 1 } ^ { d } \sum _ { j = 1 } ^ { d } C _ { i j } X _ { i j } \ ,\tag{B.13}
$$

若 $\mathbf { A } _ { i } \left( i = 1 , 2 , \ldots , m \right)$ 也是 $d \times d$ 的对称矩阵， $b _ { i } ( i = 1 , 2 , \dots , m )$ 为m个实数，则半正定规划问题形如

$$
{ \begin{array} { l } { \operatorname* { m i n } _ { \mathbf { X } } \mathbf { C } \cdot \mathbf { X } } \\
 { \mathrm { s . t . } \mathbf { A } _ { i } \cdot \mathbf { X } = b _ { i } \ , \ i = 1 , 2 , \ldots , m } \\
 { \mathbf { X } \succeq 0 \ . }

\end{array} }\tag{B.14}
$$

${ \bf x } \succeq 0$ 表示X半正定.

半正定规划与线性规划都拥有线性的目标函数和约束，但半正定规划中的约束 $\mathbf { X } \succeq 0$ 是一个非线性、非光滑约束条件.在优化理论中，半正定规划具有一定的一般性，能将几种标准的优化问题(如线性规划、二次规划)统一起来

常见的用于求解线性规划的内点法经过少许改造即可求解半正定规划问题，但半正定规划的计算复杂度较高，难以直接用于大规模问题.

B.4 梯度下降法

一阶方法仅使用目标函数的一阶导数，不利用其高阶导数.

梯度下降法(gradient descent)是一种常用的一阶(first-order)优化方法，是求解无约束优化问题最简单、最经典的方法之一.

梯度下降法(gradient descent)是一种常用的一阶(first-order)优化方法，是求解无约束优化问题最简单、最经典的方法之一.

考虑无约束优化问题 $\mathrm { m i n } _ { \pmb { x } } f ( \pmb { x } )$ ，其中 ${ f } ( { \pmb x } )$ 为连续可微函数．若能构造一个序列 $\mathbf { x } ^ { 0 } , \mathbf { x } ^ { 1 } , \mathbf { x } ^ { 2 } , .$ ..满足

$$
f ( \mathbf { x } ^ { t + 1 } ) < f ( \mathbf { x } ^ { t } ) , \ t = 0 , 1 , 2 , \ldots\tag{B.15}
$$

则不断执行该过程即可收敛到局部极小点. 欲满足式(B.15)，根据泰勒展式有

$$
\begin{array} { r } { f ( \pmb { x } + \Delta \pmb { x } ) \simeq f ( \pmb { x } ) + \Delta \pmb { x } ^ { \mathrm { T } } \nabla f ( \pmb { x } ) \ , } \end{array}\tag{B.16}
$$

---

## 第 424 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta \pmb { x } = - \gamma \nabla f ( \pmb { x } ) \ ,\tag{B.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( { \pmb x } ^ { 0 } ) \geqslant f ( { \pmb x } ^ { 1 } ) \geqslant f ( { \pmb x } ^ { 2 } ) \geqslant . . .\tag{B.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
x _ { i } ^ { t + 1 } = \underset { y \in \mathbb { R } } { \arg \operatorname* { m i n } } ~ f ( x _ { 1 } ^ { t + 1 } , \ldots , x _ { i - 1 } ^ { t + 1 } , y , x _ { i + 1 } ^ { t } , \ldots , x _ { d } ^ { t } ) ~ .\tag{B.18}
$$

于是，欲满足 $f ( { \pmb x } + \Delta { \pmb x } ) < f ( { \pmb x } )$ ，可选择

$$
\Delta \pmb { x } = - \gamma \nabla f ( \pmb { x } ) \ ,\tag{B.17}
$$

每步的步长 $\gamma _ { t }$ 可不同.

其中步长 $\gamma$ 是一个小常数.这就是梯度下降法.

L-Lipschitz条件是指对于任意 ${ \pmb x } ,$ 存在常数L使得 $\| \nabla f ( \pmb { x } ) \| \leqslant L$ 成立.

若目标函数 $\pmb { f } ( \pmb { x } )$ 满足一些条件，则通过选取合适的步长，就能确保通过梯度下降收敛到局部极小点．例如若 ${ f } ( { \pmb x } )$ 满足 L-Lipschitz 条件，则将步长设置为1/(2L)即可确保收敛到局部极小点．当目标函数为凸函数时，局部极小点就对应着函数的全局最小点，此时梯度下降法可确保收敛到全局最优解.

当目标函数 ${ f } ( { \pmb x } )$ 二阶连续可微时，可将式(B.16)替换为更精确的二阶泰勒展式，这样就得到了牛顿法(Newton's method). 牛顿法是典型的二阶方法，其迭代轮数远小于梯度下降法．但牛顿法使用了二阶导数 $\nabla ^ { 2 } f ( { \pmb x } )$ ，其每轮迭代中涉及到海森矩阵(A.21)的求逆，计算复杂度相当高，尤其在高维问题中几乎不可行．若能以较低的计算代价寻找海森矩阵的近似逆矩阵，则可显著降低计算开销，这就是拟牛顿法(quasi-Newton method).

B.5 坐标下降法

求解极大值问题时亦称 “坐标上升法”(coordinate ascent).

坐标下降法(coordinate descent)是一种非梯度优化方法，它在每步迭代中沿一个坐标方向进行搜索，通过循环使用不同的坐标方向来达到目标函数的局部极小值.

不妨假设目标是求解函数 ${ f } ( { \pmb x } )$ 的极小值，其中 $\pmb { x } = ( x _ { 1 } , x _ { 2 } , \ldots , x _ { d } ) ^ { \mathrm { T } } \in$ $\mathbb { R } ^ { d }$ 是一个d维向量.

从初始点 $\pmb { x } ^ { 0 }$ 开始，坐标下降法通过迭代地构造序列$\mathbf { x } ^ { 0 } , \mathbf { x } ^ { 1 } , \mathbf { x } ^ { 2 } , .$ .来求解该问题， $\mathbf { \delta } _ { \pmb { x } ^ { t + 1 } }$ 的第i个分量 $x _ { i } ^ { t + 1 }$ 构造为

$$
x _ { i } ^ { t + 1 } = \underset { y \in \mathbb { R } } { \arg \operatorname* { m i n } } ~ f ( x _ { 1 } ^ { t + 1 } , \ldots , x _ { i - 1 } ^ { t + 1 } , y , x _ { i + 1 } ^ { t } , \ldots , x _ { d } ^ { t } ) ~ .\tag{B.18}
$$

通过执行此操作，显然有

$$
f ( { \pmb x } ^ { 0 } ) \geqslant f ( { \pmb x } ^ { 1 } ) \geqslant f ( { \pmb x } ^ { 2 } ) \geqslant . .

. .\tag{B.19}
$$

与梯度下降法类似，通过迭代执行该过程，序列 ${ \pmb x } ^ { 0 } , { \pmb x } ^ { 1 } , { \pmb x } ^ { 2 } , . .$ .能收敛到所期望的局部极小点或驻点(stationary point).

坐标下降法不需计算目标函数的梯度，在每步迭代中仅需求解一维搜索问题，对于某些复杂问题计算较为简便.但若目标函数不光滑，则坐标下降法有可能陷入非驻点(non-stationary point).

---

## 第 425 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ x ] = { \frac { a + b } { 2 } } ~ ;\tag{C.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x \mid \mu ) = \operatorname { B e r n } ( x \mid \mu ) = \mu ^ { x } ( 1 - \mu ) ^ { 1 - x } ~ ;\tag{C.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ x ] = { \frac { ( b - a ) ^ { 2 } } { 1 2 } } ~ .\tag{C.3}
$$

[Source visual] 机器学习 周志华.pdf: 附图C.1 均匀分布的概率密度函数
Context: 均匀分布(uniform distribution)是关于定义在区间 $[ a , b ] ( a < b )$ 上连续变量的简单概率分布，其概率密度函数如附图C.1所示. $$
p ( x \mid a , b ) = \operatorname { U } ( x \mid a , b ) = { \frac { 1 } { b - a } } ~ ;\tag{C.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( x \mid a , b ) = \operatorname { U } ( x \mid a , b ) = { \frac { 1 } { b - a } } ~ ;\tag{C.1}
$$

C 概率分布

C.1 常见概率分布

本节简要介绍几种常见概率分布.对于每种分布，我们将给出概率密度函数以及期望 E[·]、方差 var[·]和协方差 $\mathsf { c o v } [ \cdot , \cdot ]$ 等几个主要的统计量.

C.1.1 均匀分布

这里仅介绍连续均匀分布.

均匀分布(uniform distribution)是关于定义在区间 $[ a , b ] ( a < b )$ 上连续变量的简单概率分布，其概率密度函数如附图C.1所示.

$$
p ( x \mid a , b ) = \operatorname { U } ( x \mid a , b ) = { \frac { 1 } { b - a } } ~ ;\tag{C.1}
$$

$$
\mathbb { E } [ x ] = { \frac { a + b } { 2 } } ~ ;\tag{C.2}
$$

$$
\operatorname { v a r } [ x ] = { \frac { ( b - a ) ^ { 2 } } { 1 2 } } ~ .\tag{C.3}
$$

不难发现，若变量x服从均匀分布 $\mathrm { U } ( x \mid 0 , 1 )$ 且 $a < b ,$ 则 $a + ( b - a ) x$ 服从均匀分布 $\mathrm { U } ( { \boldsymbol { x } } \mid a , b )$

C.1.2 伯努利分布

以瑞士数学家雅各布.伯努利(Jacob Bernoulli,1654-1705)的名字命名.

伯努利分布(Bernoulli distribution)是关于布尔变量 $x \in \{ 0 , 1 \}$ 的概率分布，其连续参数 $\mu \in [ 0 , 1 ]$ 表示变量 x = 1 的概率.

$$
P ( x \mid \mu ) = \operatorname { B e r n } ( x \mid \mu ) = \mu ^ { x } ( 1 - \mu ) ^ { 1 - x } ~ ;\tag{C.4}
$$

---

## 第 426 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ x _ { i } ] = \mu _ { i } ( 1 - \mu _ { i } ) ~ ;\tag{C.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ x ] = N \mu ( 1 - \mu ) ~ .\tag{C.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ x _ { i } ] = \mu _ { i } \ ;\tag{C.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ x ] = \mu \ ;
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ m _ { i } ] = N \mu _ { i } \ ;\tag{C.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ x ] = N \mu \ ;\tag{C.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { c o v } [ x _ { j } , x _ { i } ] = \mathbb { I } [ j = i ] \ \mu _ { i } \ .\tag{C.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( m \mid N , \mu ) = \mathrm { { B i n } } ( m \mid N , \mu ) = { \binom { N } { m } } \mu ^ { m } ( 1 - \mu ) ^ { N - m } ~ ;\tag{C.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r c l } { { } } & { { } } & { { P ( m _ { 1 } , m _ { 2 } , \ldots , m _ { d } \mid N , \mu ) = \mathrm { M u l t } ( m _ { 1 } , m _ { 2 } , \ldots , m _ { d } \mid N , \mu ) } } \\
 { { } } & { { } } & { { } } \\
 { { \therefore } } & { { } } & { { = { \frac { N ! } { m _ { 1 } ! m _ { 2 } ! \ \ldots \ m _ { d } ! } } \displaystyle \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { m _ { i } } \ ; } } \end{array}\tag{C.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ x ] = \mu ( 1 - \mu ) ~ .\tag{C.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \pmb { x } \mid \dot { \pmb { \mu } } ) = \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { x _ { i } } ~ ;\tag{C.10}
$$

$$
\mathbb { E } [ x ] = \mu \ ;
$$

$$
\operatorname { v a r } [ x ] = \mu ( 1 - \mu ) ~ .\tag{C.5}
$$

(C.6)

C.1.3 二项分布

二项分布(binomial distribution)用以描述 N次独立的伯努利实验中有 $m$ 次成功(即x=1)的概率，其中每次伯努利实验成功的概率为 $\mu \in [ 0 , 1 ]$

$$
P ( m \mid N , \mu ) = \mathrm { { B i n } } ( m \mid N , \mu ) = { \binom { N } { m } } \mu ^ { m } ( 1 - \mu ) ^ { N - m } ~ ;\tag{C.7}
$$

$$
\mathbb { E } [ x ] = N \mu \ ;\tag{C.8}
$$

$$
\operatorname { v a r } [ x ] = N \mu ( 1 - \mu ) ~ .\tag{C.9}
$$

对于参数 $\scriptstyle \mu ,$ 二项分布的共轭先验分布是贝塔分布. 共轭分布参见 C.2.

C.1.4 多项分布

当N =1时，二项分布退化为伯努利分布.

共轭分布参见 C.2.

C.1.4 多项分布

当N =1时，二项分布退化为伯努利分布.

若将伯努利分布由单变量扩展为d维向量 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { { x } } } } ,$ 其中 $x _ { i } \in \{ 0 , 1 \}$ 且 $\Sigma _ { i = 1 } ^ { d } x _ { i } =$ 1, 并假设 $x _ { i }$ 取1的概率为 $\begin{array} { r } { \mu _ { i } \in [ 0 , 1 ] , \sum _ { i = 1 } ^ { d } \mu _ { i } = 1 } \end{array}$ ，则将得到离散概率分布

对于参数 ${ \pmb \mu } ,$ 多项分布的共轭先验分布是狄利克雷分布.共轭分布参见C.2.

$$
P ( \pmb { x } \mid \dot { \pmb { \mu } } ) = \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { x _ { i } } ~ ;\tag{C.10}
$$

$$
\mathbb { E } [ x _ { i } ] = \mu _ { i } \ ;\tag{C.11}
$$

$$
\operatorname { v a r } [ x _ { i } ] = \mu _ { i } ( 1 - \mu _ { i } ) ~ ;\tag{C.12}
$$

$$
\mathrm { c o v } [ x _ { j } , x _ { i } ] = \mathbb { I } [ j = i ] \ \mu _ { i } \ .\tag{C.13}
$$

在此基础上扩展二项分布则得到多项分布(multinomial distribution)，它描述了在N次独立实验中有 $m _ { i }$ 次 $x _ { i } = 1$ 的概率.

$$
\begin{array} { r c l } { { } } & { { } } & { { P ( m _ { 1 } , m _ { 2 } , \ldots , m _ { d } \mid N , \mu ) = \mathrm { M u l t } ( m _ { 1 } , m _ { 2 } , \ldots , m _ { d } \mid N , \mu ) } } \\
 { { } } & { { } } & { { } } \\
 { { \therefore } } & { { } } & { { = { \frac { N ! } { m _ { 1 } ! m _ { 2 } ! \ \ldots \ m _ { d } ! } } \displaystyle \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { m _ { i } } \ ; } } \end{array}\tag{C.14}
$$

$$
\mathbb { E } [ m _ { i } ] = N \mu _ { i } \ ;\tag{C.15}
$$

---

## 第 427 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
B ( a , b ) = \frac { \Gamma ( a ) \Gamma ( b ) } { \Gamma ( a + b ) } .\tag{C.22}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { c o v } [ m _ { j } , m _ { i } ] = - N \mu _ { j } \mu _ { i } ~ .\tag{C.17}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \mu \mid a , b ) = \mathrm { B e t a } ( \mu \mid a , b ) = { \frac { \Gamma ( a + b ) } { \Gamma ( a ) \Gamma ( b ) } } \mu ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
= \frac { 1 } { B ( a , b ) } { \mu } ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 } ;\tag{C.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ \mu ] = { \frac { a b } { ( a + b ) ^ { 2 } ( a + b + 1 ) } } ~ ,\tag{C.20}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { v a r } [ m _ { i } ] = N \mu _ { i } ( 1 - \mu _ { i } ) ;\tag{C.16}
$$

[Source visual] 机器学习 周志华.pdf: 附图C.2 贝塔分布的概率密度函数
Context: 贝塔分布(Beta distribution)是关于连续变量 $\mu \in [ 0 , 1 ]$ 的概率分布，它由两个参数 $a > 0$ 和 $b > 0$ 确定，其概率密度函数如附图C.2所示. $$
p ( \mu \mid a , b ) = \mathrm { B e t a } ( \mu \mid a , b ) = { \frac { \Gamma ( a + b ) } { \Gamma ( a ) \Gamma ( b ) } } \mu ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Gamma ( a ) = \int _ { 0 } ^ { + \infty } t ^ { a - 1 } e ^ { - t } \mathrm { d t } ~ ,\tag{C.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ \mu ] = \frac { a } { a + b } ~ ;\tag{C.19}
$$

$$
\mathrm { v a r } [ m _ { i } ] = N \mu _ { i } ( 1 - \mu _ { i } ) ;\tag{C.16}
$$

$$
\mathrm { c o v } [ m _ { j } , m _ { i } ] = - N \mu _ { j } \mu _ { i } ~ .\tag{C.17}
$$

C.1.5 贝塔分布

贝塔分布(Beta distribution)是关于连续变量 $\mu \in [ 0 , 1 ]$ 的概率分布，它由两个参数 $a > 0$ 和 $b > 0$ 确定，其概率密度函数如附图C.2所示.

$$
p ( \mu \mid a , b ) = \mathrm { B e t a } ( \mu \mid a , b ) = { \frac { \Gamma ( a + b ) } { \Gamma ( a ) \Gamma ( b ) } } \mu ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 }
$$

$$
= \frac { 1 } { B ( a , b ) } { \mu } ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 } ;\tag{C.18}
$$

$$
\mathbb { E } [ \mu ] = \frac { a } { a + b } ~ ;\tag{C.19}
$$

$$
\operatorname { v a r } [ \mu ] = { \frac { a b } { ( a + b ) ^ { 2 } ( a + b + 1 ) } } ~ ,\tag{C.20}
$$

其中 $\Gamma ( a )$ 为 Gamma 函数

$$
\Gamma ( a ) = \int _ { 0 } ^ { + \infty } t ^ { a - 1 } e ^ { - t } \mathrm { d t } ~ ,\tag{C.21}
$$

$B ( a , b )$ 为 Beta 函数

$$
B ( a , b ) = \frac { \Gamma ( a ) \Gamma ( b ) } { \Gamma ( a + b ) } .\tag{C.22}
$$

---

## 第 428 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { p ( { \pmb x } \mid { \pmb \mu } , { \pmb \Sigma } ) = { \mathcal N } ( { \pmb x } \mid { \pmb \mu } , { \pmb \Sigma } ) } \\
 { \mathrm { ~ \ ~ \ } } \\
 { \mathrm { \ ~ \ } = \displaystyle \frac { \cdot { \bf \mu } 1 } { \sqrt { ( 2 \pi ) ^ { d } \mathrm { d e t } ( { \pmb \Sigma } ) } } \exp \left\{ - \frac { 1 } { 2 } ( { \pmb x } - { \pmb \mu } ) ^ { \mathrm { T } } { \pmb \Sigma } ^ { - 1 } ( { \pmb x } - { \pmb \mu } ) \right\} ~ ; } \end{array}\tag{C.30}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { c o v } [ \mu _ { j } , \mu _ { i } ] = \frac { \alpha _ { j } \alpha _ { i } } { \hat { \alpha } ^ { 2 } ( \hat { \alpha } + 1 ) } \ .\tag{C.26}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ \mu _ { i } ] = \frac { \alpha _ { i } } { \hat { \alpha } } \ ;\tag{C.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { v a r } [ x ] = \sigma ^ { 2 } ~ .\tag{C.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( \pmb { \mu } \mid \pmb { \alpha } ) = \mathrm { D i r } ( \pmb { \mu } \mid \pmb { \alpha } ) = \frac { \Gamma ( \hat { \alpha } ) } { \Gamma ( \alpha _ { 1 } ) \ldots \Gamma ( \alpha _ { i } ) } \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { \alpha _ { i } - 1 } \ ;\tag{C.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { v a r } [ \mu _ { i } ] = { \frac { \alpha _ { i } ( \hat { \alpha } - \alpha _ { i } ) } { \hat { \alpha } ^ { 2 } ( \hat { \alpha } + 1 ) } } ~ ;\tag{C.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( x \mid \mu , \sigma ^ { 2 } ) = { \mathcal { N } } ( x \mid \mu , \sigma ^ { 2 } ) = { \frac { 1 } { { \sqrt { 2 \pi \sigma ^ { 2 } } } } } \exp \left\{ - { \frac { ( x - \mu ) ^ { 2 } } { 2 \sigma ^ { 2 } } } \right\} ~ ;\tag{C.27}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ x ] = \mu \ ;\tag{C.28}
$$

当 $a = b = 1$ 时，贝塔分布退化为均匀分布.

C.1.6 狄利克雷分布

以德国数学家狄利克雷(1805—1859)的名字命名.

狄利克雷分布(Dirichlet distribution) 是关于一组 d 个连续变量 $\mu _ { i } \in [ 0 , 1 ]$ 的概率分布， $\textstyle \sum _ { i = 1 } ^ { d } \mu _ { i } = 1$ 令 $\pmb { \mu } = ( \mu _ { 1 } ; \mu _ { 2 } ; . . . ; \mu _ { d } )$ ，参数 $\pmb { \alpha } = ( \alpha _ { 1 } ; \alpha _ { 2 } ; \ldots ; \alpha _ { d } )$ $\begin{array} { r } { \alpha _ { i } > 0 , \hat { \alpha } = \sum _ { i = 1 } ^ { d } \alpha _ { i } . }

\end{array}$

$$
p ( \pmb { \mu } \mid \pmb { \alpha } ) = \mathrm { D i r } ( \pmb { \mu } \mid \pmb { \alpha } ) = \frac { \Gamma ( \hat { \alpha } ) } { \Gamma ( \alpha _ { 1 } ) \ldots \Gamma ( \alpha _ { i } ) } \prod _ { i = 1 } ^ { d } \mu _ { i } ^ { \alpha _ { i } - 1 } \ ;\tag{C.23}
$$

$$
\mathbb { E } [ \mu _ { i } ] = \frac { \alpha _ { i } } { \hat { \alpha } } \ ;\tag{C.24}
$$

$$
\mathrm { v a r } [ \mu _ { i } ] = { \frac { \alpha _ { i } ( \hat { \alpha } - \alpha _ { i } ) } { \hat { \alpha } ^ { 2 } ( \hat { \alpha } + 1 ) } } ~ ;\tag{C.25}
$$

$$
\mathrm { c o v } [ \mu _ { j } , \mu _ { i } ] = \frac { \alpha _ { j } \alpha _ { i } } { \hat { \alpha } ^ { 2 } ( \hat { \alpha } + 1 ) } \ .\tag{C.26}
$$

当 $d = 2$ 时，狄利克雷分布退化为贝塔分布.

C.1.7 高斯分布

高斯分布(Gaussian distribution)亦称正态分布(normal distribution)，是应用最为广泛的连续概率分布.

σ为标准差.

σ为标准差.

对于单变量 $x \in ( - \infty , \infty )$ ，高斯分布的参数为均值 $\mu \in ( - \infty , \infty )$ 和方差$\sigma ^ { 2 } > 0 .$ 附图C.3给出了在几组不同参数下高斯分布的概率密度函数

$$
p ( x \mid \mu , \sigma ^ { 2 } ) = { \mathcal { N } } ( x \mid \mu , \sigma ^ { 2 } ) = { \frac { 1 } { { \sqrt { 2 \pi \sigma ^ { 2 } } } } } \exp \left\{ - { \frac { ( x - \mu ) ^ { 2 } } { 2 \sigma ^ { 2 } } } \right\} ~ ;\tag{C.27}
$$

$$
\mathbb { E } [ x ] = \mu \ ;\tag{C.28}
$$

$$
\operatorname { v a r } [ x ] = \sigma ^ { 2 } ~ .\tag{C.29}
$$

对于 $d$ 维向量 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { x } } } ,$ 多元高斯分布的参数为d维均值向量 $\pmb { \mu }$ 和 $d \times d$ 的对称 正定协方差矩阵Σ.

$$
\begin{array} { l } { p ( { \pmb x } \mid { \pmb \mu } , { \pmb \Sigma } ) = { \mathcal N } ( { \pmb x } \mid { \pmb \mu } , { \pmb \Sigma } ) } \\
 { \mathrm { ~ \ ~ \ } } \\
 { \mathrm { \ ~ \ } = \displaystyle \frac { \cdot { \bf \mu } 1 } { \sqrt { ( 2 \pi ) ^ { d } \mathrm { d e t } ( { \pmb \Sigma } ) } } \exp \left\{ - \frac { 1 } { 2 } ( { \pmb x } - { \pmb \mu } ) ^ { \mathrm { T } } { \pmb \Sigma } ^ { - 1 } ( { \pmb x } - { \pmb \mu } ) \right\} ~ ; } \end{array}\tag{C.30}
$$

---

## 第 429 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbb { E } [ \boldsymbol { x } ] = \boldsymbol { \mu } :\tag{C.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \mathrm { c o v } [ \pmb { x } ] = \pmb { \Sigma } . } \end{array}\tag{C.32}
$$

[Source visual] 机器学习 周志华.pdf: 附图C.3 高斯分布的概率密度函数
Context: 附 录 $$
\mathbb { E } [ \boldsymbol { x } ] = \boldsymbol { \mu } :\tag{C.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { { \cal F } ( \mu \mid X ) \propto \mathrm { B e t a } ( \mu \mid a , b ) P ( X \mid \mu ) } } \\ { { \ \ = \displaystyle \frac { \mu ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 } } { B ( a , b ) } \mu ^ { m \bar { x } } ( 1 - \mu ) ^ { m - m \bar { x } } } } \\ { { \ \displaystyle = \frac { 1 } { B ( a + m \bar { x } , b + m - m \bar { x } ) } \mu ^ { a + m \bar { x } - 1 } ( 1 - \mu ) ^ { b + m - m \bar { x } - 1 } } } \\ { { \ \displaystyle = \mathrm { B e t a } ( \mu \mid a ^

附图C.3 高斯分布的概率密度函数

$$
\mathbb { E } [ \boldsymbol { x } ] = \boldsymbol { \mu } :\tag{C.31}
$$

$$
\begin{array} { r } { \mathrm { c o v } [ \pmb { x } ] = \pmb { \Sigma } . } \end{array}\tag{C.32}
$$

C.2 共轭分布

假设变量x服从分布 $P ( x \mid \Theta )$ ，其中Θ为参数， $X = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { m } \}$ 为变量 $x$ 的观测样本，假设参数Θ服从先验分布Ⅱ(Θ). 若由先验分布 $\Pi ( \Theta )$ 和抽样分布 $P ( X \mid \Theta )$ 决定的后验分布 $F ( \Theta \mid X )$ 与Ⅱ(Θ)是同种类型的分布，则称先验分布Ⅱ(Θ)为分布 $P ( x \mid \Theta )$ 或 $P ( X \mid \Theta )$ 的共轭分布(conjugate distribution).

例如，假设 $x \sim \operatorname { B e r n } ( x \mid \mu ) , X = \{ x _ { 1 } , x _ { 2 } , \ldots ,

例如，假设 $x \sim \operatorname { B e r n } ( x \mid \mu ) , X = \{ x _ { 1 } , x _ { 2 } , \ldots , x _ { m } \}$ 为观测样本，x为观测样本的均值， $\mu \sim \operatorname { B e t a } ( \mu \mid a , b )$ ，其中 $a , b$ 为已知参数，则 $\mu$ 的后验分布

$$
\begin{array} { l } { { { \cal F } ( \mu \mid X ) \propto \mathrm { B e t a } ( \mu \mid a , b ) P ( X \mid \mu ) } } \\
 { { \ \ = \displaystyle \frac { \mu ^ { a - 1 } ( 1 - \mu ) ^ { b - 1 } } { B ( a , b ) } \mu ^ { m \bar { x } } ( 1 - \mu ) ^ { m - m \bar { x } } } } \\
 { { \ \displaystyle = \frac { 1 } { B ( a + m \bar { x } , b + m - m \bar { x } ) } \mu ^ { a + m \bar { x } - 1 } ( 1 - \mu ) ^ { b + m - m \bar { x } - 1 } } } \\
 { { \ \displaystyle = \mathrm { B e t a } ( \mu \mid a ^ { \prime } , b ^ { \prime } ) ~ , } } \end{array}\tag{C.

b ^ { \prime } ) ~ , } } \end{array}\tag{C.33}
$$

这里仅考虑高斯分布方差已知、均值服从先验的情形.

亦为贝塔分布，其中 $a ^ { \prime } = a + m { \bar { x } } , b ^ { \prime } = b + m - m { \bar { x } }$ ，这意味着贝塔分布与伯努利分布共轭.类似可知，多项分布的共轭分布是狄利克雷分布，而高斯分布的共轭分布仍是高斯分布.

---

## 第 430 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { K L } ( P \| Q ) \geqslant 0 \ ,\tag{C.35}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { K L } ( P \| Q ) = \int _ { - \infty } ^ { \infty } p ( x ) \log \frac { p ( x ) } { q ( x ) } \mathrm { d } x ~ ,\tag{C.34}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \mathrm { K L } ( P \| Q ) = \int _ { - \infty } ^ { \infty } p ( x ) \log p ( x ) \mathrm { d } x - \int _ { - \infty } ^ { \infty } p ( \dot { x } ) \log q ( x ) \mathrm { d } x } \ ~ } \\
 { { \displaystyle ~ = - H ( P ) + H ( P , Q ) ~ } , } \end{array}\tag{C.37}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { K L } ( P \| Q ) \neq \mathrm { K L } ( Q \| P ) \ ,\tag{C.36}
$$

先验分布反映了某种先验信息，后验分布既反映了先验分布提供的信息、又反映了样本提供的信息.当先验分布与抽样分布共轭时，后验分布与先验分布属于同种类型，这意味着先验信息与样本提供的信息具有某种同一性.于是，若使用后验分布作为进一步抽样的先验分布，则新的后验分布仍将属于同种类型. 因此，共轭分布在不少情形下会使问题得以简化. 例如在式(C.33)的例子中，对服从伯努利分布的事件X使用贝塔先验分布，则贝塔分布的参数值$^ a$ 和b可视为对伯努利分布的真实情况(事件发生和不发生)的预估.随着“证据”(样本)的不断到来，贝塔分布的参数值从 $a , b$ 变化为 $a + m { \bar { x } } , b + m - m { \bar { x } }$ 且 $a / ( a + b )$ 将随着m的增大趋近于伯努利分布的真实参数值x.

显然，使用共轭先验之后，只需调整a和b这两个预估值即可方便地进行模型更新.

C.3 KL散度

KL散度(Kullback-Leibler divergence)，亦称相对熵(relative entropy)或信息散度(information divergence)，可用于度量两个概率分布之间的差异. 给定两个概率分布 P和 $Q ,$ 二者之间的KL散度定义为

这里假设两个分布均为连续型概率分布；对于离散型概率分布，只需将定义中的积分替换为对所有离散值遍历求和.

$$
\mathrm { K L } ( P \| Q ) = \int _ { - \infty } ^ { \infty } p ( x ) \log \frac { p ( x ) } { q ( x ) } \mathrm { d } x ~ ,\tag{C.34}
$$

其中 $p ( x )$ 和 $q ( x )$ 分别为P和 $Q$ 的概率密度函数.

KL散度满足非负性，即

$$
\mathrm { K L } ( P \| Q ) \geqslant 0 \ ,\tag{C.35}
$$

当且仅当 $P = Q$ 时 ${ \mathrm { K L } } ( P \| Q ) = 0$ 但是，KL散度不满足对称性，即

$$
\mathrm { K L } ( P \| Q ) \neq \mathrm { K L } ( Q \| P ) \ ,\tag{C.36}
$$

度量应满足四个基本性 质，参见9.3节.

因此，KL散度不是一个度量(metric).

若将KL散度的定义(C.34)展开，可得

$$
\begin{array} { l } { { \displaystyle \mathrm { K L } ( P \| Q ) = \int _ { - \infty } ^ { \infty } p ( x ) \log p ( x ) \mathrm { d } x - \int _ { - \infty } ^ { \infty } p ( \dot { x } ) \log q ( x ) \mathrm { d } x } \ ~ } \\
 { { \displaystyle ~ = - H ( P ) + H ( P , Q ) ~ } , } \end{array}\tag{C.37}
$$

其中 $H ( P )$ 为熵(entropy), $H ( P , Q )$ 为 P 和 Q 的交叉熵(cross entropy).

在信息论中，熵H(P)表示对来自P的随机变量进行编码所需的最小字节数，而交叉熵 $H ( P , Q )$ 则表示使用基于Q的编码对来自P的变量进行编码所需的字节数. 因此，KL散度可认为是使用基于Q的编码对来自P的变量进行编码所需的“额外”字节数；显然，额外字节数必然非负，当且仅当 $P = Q$ 时额外字节数为零.

---

## 第 431 页

[Unsearchable PDF page 431]

---

## 第 432 页

[Unsearchable PDF page 432]

---

## 第 433 页

后 记

写作本书的主因，是2016年准备在南京大学开设“机器学习”课.十五年前笔者曾主张开设此课，但那时国内对机器学习闻之不多，不少人听到这个名字的第一反应是“学习什么机器？”学校估计学生兴趣不大，于是笔者开设了“数据挖掘”这门名字听上去就觉得很有用的课.被评为省优秀研究生课程后，又给本科生单开了一门“数据挖掘导论”．这两门课很受欢迎，选修学生很多，包括不少外来蹭听生．虽然课上有一多半其实在讲机器学习，但笔者仍一直希望专开一门机器学习课，因笔者以为机器学习迟早会变成计算机学科的基础内容.

图灵奖得主E.W.Dijkstra曾说“计算机科学并不仅是关于计算机，就像天文学并不仅是关于望远镜”.正如天文学早期的研究关注如何制造望远镜，计算机科学早期研究是在关注如何令计算机运转，到了今天，建造强大的天文望远镜虽仍重要，但天文学更要紧的是“用”望远镜来开展研究.类似地，计算机科学发展至今，也该到了从关注“造”计算机转入更关注“用”计算机来认识和改造世界的阶段，其中最重要的无疑是用计算机对数据进行分析，因为这是计算的主要目的，而这就离不开机器学习.十多年前在国内某次重要论坛上笔者刚抛出此观点就被专家迎头指斥，但今日来看，甚至很多计算机学科外人士都已对机器学习的重大价值津津乐道，现在才开设机器学习基础课似乎已有点嫌晚了.

1995年在南大图书馆偶然翻看了《机器学习：通往人工智能的途径》，这算是笔者接触机器学习的开始．那时机器学习在国内问津者寥，甚至连科研人员申请基金项目也无合适代码方向可报周边无专家可求教，又因国内科研经费匮乏而几无国际交流，加之学校尚无互联网和电子文献库能看到的最新文献仅是两年前出版且页数不全的某IEEE汇刊……可谓举步维艰，经历的困惑和陷阱不可胜数．笔者切身体会到，入门阶段接触的书籍是何等重要，对自学者尤甚.一本好书能让人少走许多弯路，材料不佳则后续要花费数倍精力方能纠偏.中文书当然要国人自己来写．虽已不需靠“写书出名”，且深知写教科书极耗时间精力，但踌躇后笔者仍决定动手写这本书，唯望为初学者略尽绵薄之力.

有人说“一千个人眼中就有一千个哈姆雷特”，一个学科何尝不是如此.之所以不欲使用市面上流行的教科书(主要是英文的)，除了觉得对大多数中国学生来说中文教科书更便于学习，另一个原因则是希望从笔者自己的视角来展现机器学习.

2013年中开始规划提纲，由此进入了焦躁的两年.该写哪些内容、先写什么后写什么、从哪个角度写、写到什么程度，总有千丝万缕需考虑.及至写作进行，更是战战兢兢，深恐不慎误人子弟.写书难，写教科书更难.两年下来，甘苦自知.子曰：“取乎其上，得乎其中；取乎其中，得乎其下”，且以顶级的态度，出一本勉强入得方家法眼之书.

---

## 第 434 页

本书贯穿以西瓜为例，一则因为瓜果中笔者尤喜西瓜，二则因为西瓜在笔者所生活的区域有个有趣的蕴义.朋友小聚、请客吃饭，菜已全而主未知，或馔未齐而人待走，都挺尴尬.于是聪明人发明了“潜规则”：席终上西瓜.无论整盘抑或小碟，宾主见瓜至，则心领神会准备起身，皆大欢喜.久而久之，无论菜肴价格贵贱、场所雅鄙，宴必有西瓜.若将宴席比作(未来)应用系统，菜肴比作所涉技术，则机器学习好似那必有的西瓜，它可能不是最“高大上”的，但却是离不了的、没用上总觉得不甘心的.

本书写作过程从材料搜集，到习题设计，再到阅读校勘，都得到了笔者的很多学生、同事和学术界朋友的支持和帮助，在此谨列出他们的姓名以致谢意(姓氏拼音序)：陈松灿，戴望州，高阳，高尉，黄圣君，黎铭，李楠，李武军，李宇峰，钱超，王魏，王威廉，吴建鑫，徐淼，俞扬，詹德川，张利军，张敏灵，朱军.书稿在LAMDA组学生2015年暑期讨论班上试讲，高斌斌、郭翔宇、李绍园、钱鸿、沈芷玉、叶翰嘉、张腾等同学又帮助发现了许多笔误.特别感谢李楠把笔者简陋的手绘图转变为精致的插图，俞扬帮助调整排版格式和索引，刘冲把笔者对封面设计的想法具体表现出来.

中国计算机学会终身成就奖得主、中国科学院院士陆汝钤先生是我国人工智能事业的开拓者之一，他在1988年和1996年出版的《人工智能》(上、下册)曾给予笔者很多启发．承蒙陆老师厚爱在百忙中为本书作序，不胜惶恐之至.陆老师在序言中提出的问题很值得读者在本书之后的进阶学习与研究中深思.

感谢清华大学出版社薛慧老师为本书出版所做的努力.十二年前笔者入选国家杰出青年科学基金时薛老师即邀著书，笔者以年纪尚轻、学力未逮婉辞.十年前“机器学习及其应用”研讨会(MLA)从陆汝铃院士肇始的复旦大学智能信息处理重点实验室移师南京，参会人数从复旦最初的20人，发展到2010年400余人，此后在清华、复旦、西电达800余人，今年再回南大竟至1300余人，场面热烈.

MLA倡导“学术至上、其余从简”，不搞繁文缛节，参会免费．但即便如此，仍有很多感兴趣的师生因旅费不菲而难以参加.于是笔者提议每两年以《机器学习及其应用》为题出版一本报告选集以飨读者．这个主意得到了薛老师、陆老师以及和笔者一起长期组织MLA、去年因病去世的王珏老师的大力支持．此类专业性学术文集销量不大，出版社多半要贴钱.笔者曾跟薛老师说，自著的第一本中文书必交由薛老师在清华出版，或可稍为出版社找补.转眼《机器学习及其应用》系列已出到第六本，薛老师或以为十年前是玩笑话，某日告之书快完稿时她蓦然惊喜.

最后要感谢笔者的家人，本书几乎耗尽了两年来笔者所有的节假日和空闲时间.写作时垂髫犬子常跑来案边，不是问“爸爸去哪儿？”而是看几眼然后问“爸爸你又写了几页？”为了给他满意的答复，笔者埋头努力.

周志华

2015年11月于南京渐宽斋

---

## 第 435 页

0/1损失函数，130,147  
5×2交叉验证，41  
e-贪心，374  
AdaBoost, 173  
ART网络，108  
Bagging, 178  
Bellman等式，380  
Boltzmann分布，111  
Boltzmann机, 111  
Boosting, 173, 190  
BP算法，101  
BP网络，101  
C4.5决策树，78,83  
CART决策树，79  
ECOC, 64  
Elman网络， 111  
EM算法, 162, 208, 295, 335  
F1., 32  
Fisher判别分析，60  
Friedman检验，42  
Frobenius 范数，400  
Hoeffding不等式，192, 268  
hinge损失，130  
ID3决策树，75  
ILP, 357, 364















Jensen不等式，268

K-摇臂赌博机,373  
KKT条件, 124, 132, 135  
KL散度, 335, 414  
Kohonen网络，109  
k折交叉验证，26  
k近邻，225  
k均值算法，202,218  
L1正则化，253  
L2正则化，253

索 引

LASSO, 252, 261  
Lipschitz条件，253  
LVQ, 204, 218  
M-P神经元模型，97  
McDiarmid不等式，268  
MCMC, 331  
McNemar检验，41  
MDP, 371  
Mercer定理，137, 139  
MH算法，333  
MvM, 63



Nemenyi后续检验，43

OvO, 63  
OvR, 63  
P-R曲线， 31  
PAC辨识，269  
PAC可学习，269  
PAC学习算法，270  
PCA, 229



Q-学习,387, 393

Rademacher复杂度，279  
RBF网络，108  
ReLU, 114  
RIPPER, 353  
RKHS, 128  
ROC曲线， 33, 46  
S3VM, 298  
Sarsa 算法, 387, 390  
Sigmoid函数, 58, 98, 102  
Softmax, 375  
SOM网络，109  
Stacking, 184  
SVM, 123  
TD学习, 386, 393  
Tikhonov正则化，252  
VC维,273,274  
V型结构，158







WEKA, 16

---

## 第 436 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: WEKA, 16 420
Structured table: <table><tr><td rowspan=6 colspan=6>奥卡姆剃刀，7,17                                查询，293查准率，30版本空间，5                                      差异性度量，187半监督聚类,240,307                            超父，155半监督学习，293,294                            成对马尔可夫性，325半监督支持向量机，298                         冲突消解，348半朴素贝叶斯分类器，154                       重采样，177半正定规划，407                                 重赋权，177包裹式特征选择，250                            簇，3,197包外估计，27,179                               错误率，23,29贝塔分布，411贝叶斯定理，148                                 打散，273贝叶斯分类器，164                               带序规则，348贝叶斯风险，147                                 代价，35,

[图像描述] part03_4240ecf311c0d5a3a053ddeef9ad2f097c8361edd12bbacd51ff537edf54aa41.jpg

一栏密集的小字文本，每行为一条中文术语并附点线与右侧页码数字，整体竖向排列、字号很小，属于书末索引页的局部截图，具体条目难以逐条辨认。

47贝叶斯决策论，147                              代价矩阵，35贝叶斯模型平均，185                            代价敏感，36,67贝叶斯网，156,319,339                         代价曲线，36单隐层网络，101</td>
</tr>
<tr><td rowspan=1 colspan=1>重采样，177</td>
</tr>
<tr><td rowspan=2 colspan=2>贝叶斯定</td>
</tr>
<tr><td rowspan=1 colspan=2>定理，</td>
</tr>
<tr><td rowspan=1 colspan=3>贝叶斯分类器</td>
</tr>
<tr><td rowspan=2 colspan=5>贝叶斯学器，14</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>贝叶斯最优分类器，147</td>
<td rowspan=2 colspan=1>道德图，158等度量映射，234</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=5>本真低维空间，232</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=5>本真距离，234必连约束，239,

307                              低维嵌入，226</td>
<td rowspan=1 colspan=1>低密度分隔，298</td>
</tr>
<tr><td></td>
<td rowspan=3 colspan=5>边际独立性，158                                 低秩矩阵近似，402边际分布，328                                   狄利克雷分布，412边际化，158,328                                 递归神经网络，111</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=2 colspan=5>编码矩阵，65                                    独立同分布，3,267变分推断，334                                    独依赖估计，154度量学习，237</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>变分推，32</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=2 colspan=5>标记，2                                           端正图，158标记传播，302标记空间，3</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>，302对比散度,

112</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>表格值函数，388</td>
<td rowspan=1 colspan=1>对率函数，58</td>
</tr>
<tr><td rowspan=4 colspan=6>对率回归,58,132, 325对率损失，130对偶函数，405不可分，269,272                                 对偶问题，123,405不可知PAC可学习，273                         对数几率函数，58,98不一致，269                                      对数几率回归，57对数似然，59,149参数估计，54                                     对数线性回归，56参数调节，28                                     多变量决策树，88,92参数空间，106                                    多标记学习，68策略，372                                         多层前馈神经网络，100策略迭代，381                                    多分类，3测地线距离，234                                 多分类器系统，171测试， 3                                           多分类学习，63测试样本，3                                      多核学习，140层次聚类，214                                   多视图学习，240,

304查全率，30                                       多维缩放，227</td>
</tr>
<tr><td rowspan=2 colspan=4>表示学利分，，49</td>
</tr>
<tr><td rowspan=1 colspan=1>数题,123, 405</td>
</tr>
<tr><td rowspan=1 colspan=1>率回，58,98</td>
</tr>
</table>

<table><tr><td rowspan=6 colspan=6>奥卡姆剃刀，7,17                                查询，293查准率，30版本空间，5                                      差异性度量，187半监督聚类,240,307                            超父，155半监督学习，293,294                            成对马尔可夫性，325半监督支持向量机，298                         冲突消解，348半朴素贝叶斯分类器，154                       重采样，177半正定规划，407                                 重赋权，177包裹式特征选择，250                            簇，3,197包外估计，27,179                               错误率，23,29贝塔分布，411贝叶斯定理，148                                 打散，273贝叶斯分类器，164                               带序规则，348贝叶斯风险，147                                 代价，35,47贝叶斯决策论，147                              代价矩阵，35贝叶斯模型平均，185                            代价敏感，36,67贝叶斯网，156,319,

67贝叶斯网，156,319,339                         代价曲线，36单隐层网络，101</td>
</tr>
<tr><td rowspan=1 colspan=1>重采样，177</td>
</tr>
<tr><td rowspan=2 colspan=2>贝叶斯定</td>
</tr>
<tr><td rowspan=1 colspan=2>定理，</td>
</tr>
<tr><td rowspan=1 colspan=3>贝叶斯分类器</td>
</tr>
<tr><td rowspan=2 colspan=5>贝叶斯学器，14</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>贝叶斯最优分类器，147</td>
<td rowspan=2 colspan=1>道德图，158等度量映射，234</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=5>本真低维空间，232</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=5>本真距离，234必连约束，239,307                              低维嵌入，226</td>
<td rowspan=1 colspan=1>低密度分隔，298</td>
</tr>
<tr><td></td>
<td rowspan=3 colspan=5>边际独立性，158                                 低秩矩阵近似，402边际分布，328                                   狄利克雷分布，412边际化，158,

328                                 递归神经网络，111</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=2 colspan=5>编码矩阵，65                                    独立同分布，3,267变分推断，334                                    独依赖估计，154度量学习，237</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>变分推，32</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=2 colspan=5>标记，2                                           端正图，158标记传播，302标记空间，3</td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>，302对比散度,112</td>
<td rowspan=1 colspan=1></td>
</tr>
<tr><td></td>
<td rowspan=1 colspan=4>表格值函数，388</td>
<td rowspan=1 colspan=1>对率函数，58</td>
</tr>
<tr><td rowspan=4 colspan=6>对率回归,58,132, 325对率损失，130对偶函数，405不可分，269,272                                 对偶问题，123,405不可知PAC可学习，273                         对数几率函数，58,98不一致，269                                      对数几率回归，57对数似然，59,

405不可知PAC可学习，273                         对数几率函数，58,98不一致，269                                      对数几率回归，57对数似然，59,149参数估计，54                                     对数线性回归，56参数调节，28                                     多变量决策树，88,92参数空间，106                                    多标记学习，68策略，372                                         多层前馈神经网络，100策略迭代，381                                    多分类，3测地线距离，234                                 多分类器系统，171测试， 3                                           多分类学习，63测试样本，3                                      多核学习，140层次聚类，214                                   多视图学习，240,304查全率，30                                       多维缩放，227</td>
</tr>
<tr><td rowspan=2 colspan=4>表示学利分，，49</td>
</tr>
<tr><td rowspan=1 colspan=1>数题,123, 405</td>
</tr>
<tr><td rowspan=1 colspan=1>率回，58,98</td>
</tr>
</table>

---

## 第 437 页

多项分布，410  
多样性，172  
多样性度量，187  
多元线性回归，55  
二次规划，406  
二分类，3  
二项分布，410  
二项检验，38  
发散,113  
罚函数法，133  
反向传播算法，101  
泛化,3,121,350  
泛化误差，23,267  
非参数化方法，340  
非度量距离，201  
非线性降维，232  
非线性可分，99  
分层采样，25  
分而治之，74  
分类,3  
分歧，185,304  
风险，147  
符号主义，10,363  
概率近似正确，268  
概率模型，206,319  
概率图模型，156,319  
概念类，268  
概念学习，4,17  
感知机，98  
高斯分布，412  
高斯核，128  
高斯混合,206,296  
割平面法，139  
个体学习器，171  
功能神经元，99  
共轭分布，413  
关系学习，363  
广义δ规则，115  
广义瑞利商，61  
广义线性模型，57  
规范化，36,183  
规则，347  
规则学习，347  
归结商，362  
归纳，359  
归纳逻辑程序设计，357,

183  
规则，347  
规则学习，347  
归结商，362  
归纳，359  
归纳逻辑程序设计，357,36  
归纳偏好，6  
归纳学习，4,11  
归一化，36  
过采样，67  
过滤式特征选择，249  
过拟合,23, 104, 191, 352  
过配，23  
行列式，399  
豪斯多夫距离，220  
核范数，260  
核方法，137  
核函数，126  
核化，137,232  
核化线性降维，232  
核技巧，127  
核矩阵，128, 138, 233  
核线性判别分析，137  
核主成分分析，232  
合一，361  
宏F1, 32  
宏查全率，32  
宏查准率，32  
后剪枝，79,352  
划分超平面，121,298  
划分选择，75,92  
话题模型，337  
回归,3  
汇合，114  
混合属性，201  
混合专家,191, 313  
混淆矩阵，30  
基尼指数，79  
基学习器，171  
基学习算法，171  
基于分歧的方法，304  
基于能量的模型，111  
机械学习，11  
迹,

399  
迹范数，260  
激活函数，98  
吉布斯采样，161,334  
极大似然法，59, 149,297  
极大似然估计，149,328  
集成修剪，191  
集成学习，171,311  
急切学习，225  
级联相关，110  
挤压函数，98  
几率.58  
盘式记法， 334  
判别式模型，148,325  
判定树，73  
偏差-方差分解，44,177  
偏好，6  
平方损失，54  
平衡点，31  
平均场，337  
平均法，225  
平稳分布，161  
朴素贝叶斯分类器，150  
奇异值分解，231,

402  
恰PAC可学习，270  
迁移学习，17  
嵌入式特征选择，252  
欠采样，67  
欠拟合，23  
欠配，23  
强化学习，371  
切比雪夫距离，200  
亲和矩阵，301  
权共享，113  
全局马尔可夫性，323  
全局散度矩阵，62  
全局最小，106  
缺省规则，348  
缺失值，85  
人工神经网络，97  
人工智能，10  
冗余特征，247  
软间隔，129  
软间隔支持向量机，131  
弱学习器，171  
熵，415  
上采样，67  
深度学习，113  
神经网络，97  
神经元，97  
生成式模型，148,295,325  
胜者通吃，108  
时间复杂度，269  
时序差分学习,386, 393  
示教学习，11  
示例，2  
势函数，322  
视图，304  
收敛，99  
受限 Boltzmann 机， 112  
属性,

386, 393  
示教学习，11  
示例，2  
势函数，322  
视图，304  
收敛，99  
受限 Boltzmann 机， 112  
属性,2  
属性空间，2  
属性子集，189  
数据集，2  
数据挖掘，14  
数据预处理，247  
数值属性，200  
似然，148  
似然率，352  
松弛变量，130  
随机森林，179  
随机子空间，189  
探索-利用窘境，374  
特化，350  
特征，2,247  
特征工程，114  
特征向量，2  
特征选择，247  
特征学习，114  
梯度下降，102,254,389,407  
替代函数，58  
替代损失，130  
条件独立性假设，150,305  
条件风险，147  
条件随机场，325  
同父，158  
统计关系学习，364  
统计学习，12,139  
投票法，172,225  
图半监督学习，300  
推断，319  
微F1,32  
微查全率，32  
微查准率，32  
维数约简，227  
维数灾难，227,

32  
微查全率，32  
微查准率，32  
维数约简，227  
维数灾难，227,247  
未标记样本，293  
稳定基学习器，189  
稳定性，284  
无导师学习，3  
无关特征，247  
无监督学习，3,197  
无监督逐层训练，113  
无序属性，200  
勿连约束，239,307  
误差,23  
误差-分歧分解，185

---

## 第 438 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 421 422
Structured table: <table><tr><td>计算学习理论，267 加权距离，201 加权平均，182,225 加权投票，183,225 加性模型，173 假设，2,269 假设检验，37 假设空间，268 监督学习，3 间隔，122 简单平均，182 剪枝,79,352 奖赏，371 降维，227 交叉验证成对t检验，40 交叉验证法，26 交叉熵，415 街区距离，200 阶跃函数，57,98 结构风险，133 近端梯度下降，253,259 近邻成分分析，238 近似动态规划，393 近似推断，161,328,331 精度，23,29 精确推断，161,328 经验风险，133 经验风险最小化，278 经验误差，23,

[图像描述] part03_68b077bdcd9da1c98177a0b8263e77f2c9ca8133e2467c3a0b65fe1640efa7c8.jpg

两栏密集的小字索引文本，每栏由中文术语、点线引导符和右侧页码组成，字号很小、行距紧密，是书末索引页的局部截图，具体条目大多无法清晰辨认。

331 精度，23,29 精确推断，161,328 经验风险，133 经验风险最小化，278 经验误差，23,267 径向基函数，108 竞争型学习，108 纠错输出码，64 局部极小，106 局部马尔可夫性，324 局部线性嵌入，235 矩阵补全，259 聚类,3,197 聚类集成，219 聚类假设，294 距离度量，199 距离度量学习，201,237 卷积神经网络，113 决策树，73,363 决策树桩，82</td>
<td>可解释性，115,191 可塑性-稳定性窘境，109 拉格朗日乘子法，403 拉普拉斯修正，153 拉斯维加斯方法，251 懒惰学习，154,225,240 累积误差逆传播，105 类比学习，11 类别不平衡，66,299 类间散度矩阵，61,

225,240 累积误差逆传播，105 类比学习，11 类别不平衡，66,299 类间散度矩阵，61,138 类内散度矩阵，61,138 离散化，83 离散属性，200 联系函数，57 连接权，101,104 连接主义，10 连续属性，200 链式法则，103,402 列联表，41,187 列名属性，200 岭回归，252 留出法，25 流形假设，240，294 流形学习，234 流形正则化，240 逻辑文字，347 码书学习，255 马尔可夫决策过程，371 马尔可夫链，161,320 马尔可夫随机场，322</td>
</tr>
</table>

<table><tr><td>计算学习理论，267 加权距离，201 加权平均，182,225 加权投票，183,225 加性模型，173 假设，2,269 假设检验，37 假设空间，268 监督学习，3 间隔，122 简单平均，182 剪枝,79,352 奖赏，371 降维，227 交叉验证成对t检验，40 交叉验证法，26 交叉熵，415 街区距离，200 阶跃函数，57,98 结构风险，133 近端梯度下降，253,259 近邻成分分析，238 近似动态规划，393 近似推断，161,328,331 精度，23,29 精确推断，161,328 经验风险，133 经验风险最小化，278 经验误差，23,267 径向基函数，108 竞争型学习，108 纠错输出码，64 局部极小，106 局部马尔可夫性，324 局部线性嵌入，235 矩阵补全，259 聚类,3,197 聚类集成，219 聚类假设，294 距离度量，199 距离度量学习，201,

3,197 聚类集成，219 聚类假设，294 距离度量，199 距离度量学习，201,237 卷积神经网络，113 决策树，73,363 决策树桩，82</td>
<td>可解释性，115,191 可塑性-稳定性窘境，109 拉格朗日乘子法，403 拉普拉斯修正，153 拉斯维加斯方法，251 懒惰学习，154,225,240 累积误差逆传播，105 类比学习，11 类别不平衡，66,299 类间散度矩阵，61,138 类内散度矩阵，61,138 离散化，83 离散属性，200 联系函数，57 连接权，101,104 连接主义，10 连续属性，200 链式法则，103,402 列联表，41,187 列名属性，200 岭回归，252 留出法，25 流形假设，240，294 流形学习，234 流形正则化，240 逻辑文字，347 码书学习，255 马尔可夫决策过程，371 马尔可夫链，161,320 马尔可夫随机场，322</td>
</tr>
</table>

---

## 第 439 页

[Unsearchable PDF page 439]

---

## 第 440 页

误差逆传播，101

稀疏编码，255

稀疏表示,67,255

隐变量，162, 319  
隐狄利克雷分配模型，337  
隐马尔可夫模型，319  
硬间隔，129  
优先级规则，348  
有标记样本，293  
有导师学习，3  
有模型学习，377  
有限假设空间，270  
有向分离，158  
有效性指标，197  
有序属性，200  
预剪枝，79,352  
阈值，97，104  
阈值逻辑单元，98  
阈值移动，67  
元规则，348  
原型聚类，202  
原子命题，348

信念传播，330,340

再励学习，371

信息增益，75,248

信息熵，75

学习率，99 召回率，30

学习器，2 真相，2

学习向量量化，204 振荡，99

训练集，2 正则化，56,105,133

训练误差，23 证据，148

训练样本，2

压缩感知，257 支持向量机，123

哑结点，99 支持向量展式，127

验证集，28,105 值迭代，382

样本,

105 值迭代，382

样本,2 值函数近似，388

样本复杂度，270 指数损失,130,173

样例，2 置信度，38

一阶规则，348 主成分分析，229

一致性，140 主动学习，293

遗传算法，107 状态-动作值函数，377

异常检测，219 状态值函数，377

因子,322 准确率，30

---

## 第 441 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 机器学习 索 引
Structured table: <table><tr><td>子集评价，248 子集搜索，248 子空间，189,227 自适应谐振理论，108 自助采样法，178</td>
<td>总体代价，36 最近邻分类器，225 最小二乘法，54,72</td>
</tr>
</table>

[图像描述] part03_104d49c13b32ed525d9de2d9d89b89029290f214ba249ebe4ff8565b7e69a66e.jpg

两列中文索引条目与页码：左列可见「子集评价, 249」「子集搜索, 248」「子空间, 189, 227」「自助采样法, 178」「自助法, 27」「字典学习, 255」等；右列可见「总体代价, 36」「最近邻分类器, 225」「最小二乘法, 54, 72」「最小描述长度, 159」「坐标下降, 163, 408」等，条目后均为逗号加页码。

<table><tr><td>子集评价，248 子集搜索，248 子空间，189,227 自适应谐振理论，108 自助采样法，178</td>
<td>总体代价，36 最近邻分类器，225 最小二乘法，54,72</td>
</tr>
</table>
