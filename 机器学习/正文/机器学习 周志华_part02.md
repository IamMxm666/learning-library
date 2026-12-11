# 机器学习 周志华

> 来源文件：`机器学习 周志华.pdf` ｜ 索引版本：version-2 ｜ 第 2/5 部分

---

## 第 100 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
T _ { a } = \left\{ \frac { a ^ { i } + a ^ { i + 1 } } { 2 } \ : | \ : 1 \leqslant i \leqslant n - 1 \right\} \ : ,\tag{4.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { { \mathrm { G a i n } ( D , a ) } = \underset { t \in { \cal T } _ { a } } { \operatorname* { m a x } } ~ \mathrm { G a i n } ( D , a , t ) } \\
 & { \quad \quad \quad = \underset { t \in { \cal T } _ { a } } { \operatorname* { m a x } } ~ \mathrm { E n t } ( D ) - { \displaystyle \sum _ { \lambda \in \{ - , + \} } \frac { | D _ { t } ^ { \lambda } | } { | D | } } \mathrm { E n t } ( D _ { t } ^ { \lambda } ) ~ , } \end{array}\tag{4.8}
$$

[Source visual] 机器学习 周志华.pdf: 表 4.3 西瓜数据集 3.0
Context: 作为一个例子，我们在表4.1的西瓜数据集2.0上增加两个连续属性“密度”和“含糖率”，得到表4.3所示的西瓜数据集3.0.下面我们用这个数据集来生成一棵决策树. 84
Structured table: <table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>1</td>
<td>青绿</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.697</td>
<td>0.

697</td>
<td>0.460</td>
<td>是</td>
</tr>
<tr><td>2</td>
<td>乌黑</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.774</td>
<td>0.376</td>
<td>是</td>
</tr>
<tr><td>3</td>
<td>乌黑</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.634</td>
<td>0.264</td>
<td>是</td>
</tr>
<tr><td>4</td>
<td>青绿</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.608</td>
<td>0.

608</td>
<td>0.318</td>
<td>是</td>
</tr>
<tr><td>5</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.556</td>
<td>0.215</td>
<td>是</td>
</tr>
<tr><td>6</td>
<td>青绿</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.403</td>
<td>0.237</td>
<td>是</td>
</tr>
<tr><td>7</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.481</td>
<td>0.

481</td>
<td>0.149</td>
<td>是</td>
</tr>
<tr><td>8</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.437</td>
<td>0.211</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.666</td>
<td>0.091</td>
<td></td>
</tr>
<tr><td>10</td>
<td>青绿</td>
<td>硬挺</td>
<td>清脆</td>
<td>清晰</td>
<td>平坦</td>
<td>软粘</td>
<td>0.243</td>
<td>0.

243</td>
<td>0.267</td>
<td>否否</td>
</tr>
<tr><td>11</td>
<td>浅白</td>
<td>硬挺</td>
<td>清脆</td>
<td>模糊</td>
<td>平坦</td>
<td>硬滑</td>
<td>0.245</td>
<td>0.057</td>
<td>否</td>
</tr>
<tr><td>12</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>模糊</td>
<td>平坦</td>
<td>软粘</td>
<td>0.343</td>
<td>0.099</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td>青绿</td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.639</td>
<td>0.

639</td>
<td>0.161</td>
<td>否</td>
</tr>
<tr><td>14</td>
<td>浅白</td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.657</td>
<td>0.198</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.360</td>
<td>0.370</td>
<td>否</td>
</tr>
<tr><td>16</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>模糊</td>
<td>平坦</td>
<td>硬滑</td>
<td>0.593</td>
<td>0.

593</td>
<td>0.042</td>
<td>否</td>
</tr>
<tr><td>17</td>
<td>青绿</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.719</td>
<td>0.103</td>
<td>否</td>
</tr>
</table>

$$
T _ { a } = \left\{ \frac { a ^ { i } + a ^ { i + 1 } } { 2 } \ : | \ : 1 \leqslant i \leqslant n - 1 \right\} \ : ,\tag{4.7}
$$

可将划分点设为该属性在训练集中出现的不大于中位点的最大值，从而使得最终决策树使用的划分点都在训练集中出现过[Quinlan, 1993].

即把区间 $[ a ^ { i } , a ^ { i + 1 } )$ 的中位点 $\frac { a ^ { i } + a ^ { i + 1 } } { 2 }$ 作为候选划分点，然后，我们就可像离散属性值一样来考察这些划分点，选取最优的划分点进行样本集合的划分.例如，可对式(4.2)稍加改造:

$$
\begin{array} { r l } & { { \mathrm { G a i n } ( D , a ) } = \underset { t \in { \cal T } _ { a } } { \operatorname* { m a x } } ~ \mathrm { G a i n } ( D , a ,

a ) } = \underset { t \in { \cal T } _ { a } } { \operatorname* { m a x } } ~ \mathrm { G a i n } ( D , a , t ) } \\
 & { \quad \quad \quad = \underset { t \in { \cal T } _ { a } } { \operatorname* { m a x } } ~ \mathrm { E n t } ( D ) - { \displaystyle \sum _ { \lambda \in \{ - , + \} } \frac { | D _ { t } ^ { \lambda } | } { | D | } } \mathrm { E n t } ( D _ { t } ^ { \lambda } ) ~ , } \end{array}\tag{4.8}
$$

其中 $\mathrm { G a i n } ( D , a , t )$ 是样本集D基于划分点t二分后的信息增益.于是，我们就可选择使 $\mathrm { G a i n } ( D , a , t )$ 最大化的划分点.

作为一个例子，我们在表4.1的西瓜数据集2.0上增加两个连续属性“密度”和“含糖率”，得到表4.3所示的西瓜数据集3.0.下面我们用这个数据集来生成一棵决策树.

<table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>1</td>
<td>青绿</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.697</td>
<td>0.460</td>
<td>是</td>
</tr>
<tr><td>2</td>
<td>乌黑</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.774</td>
<td>0.376</td>
<td>是</td>
</tr>
<tr><td>3</td>
<td>乌黑</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.634</td>
<td>0.

634</td>
<td>0.264</td>
<td>是</td>
</tr>
<tr><td>4</td>
<td>青绿</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.608</td>
<td>0.318</td>
<td>是</td>
</tr>
<tr><td>5</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.556</td>
<td>0.215</td>
<td>是</td>
</tr>
<tr><td>6</td>
<td>青绿</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.403</td>
<td>0.237</td>
<td>是</td>
</tr>
<tr><td>7</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.481</td>
<td>0.

481</td>
<td>0.149</td>
<td>是</td>
</tr>
<tr><td>8</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.437</td>
<td>0.211</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.666</td>
<td>0.091</td>
<td></td>
</tr>
<tr><td>10</td>
<td>青绿</td>
<td>硬挺</td>
<td>清脆</td>
<td>清晰</td>
<td>平坦</td>
<td>软粘</td>
<td>0.243</td>
<td>0.267</td>
<td>否否</td>
</tr>
<tr><td>11</td>
<td>浅白</td>
<td>硬挺</td>
<td>清脆</td>
<td>模糊</td>
<td>平坦</td>
<td>硬滑</td>
<td>0.245</td>
<td>0.

245</td>
<td>0.057</td>
<td>否</td>
</tr>
<tr><td>12</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>模糊</td>
<td>平坦</td>
<td>软粘</td>
<td>0.343</td>
<td>0.099</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td>青绿</td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.639</td>
<td>0.161</td>
<td>否</td>
</tr>
<tr><td>14</td>
<td>浅白</td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.657</td>
<td>0.198</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>清晰</td>
<td>稍凹</td>
<td>软粘</td>
<td>0.360</td>
<td>0.

360</td>
<td>0.370</td>
<td>否</td>
</tr>
<tr><td>16</td>
<td>浅白</td>
<td>蜷缩</td>
<td>浊响</td>
<td>模糊</td>
<td>平坦</td>
<td>硬滑</td>
<td>0.593</td>
<td>0.042</td>
<td>否</td>
</tr>
<tr><td>17</td>
<td>青绿</td>
<td>蜷缩</td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>0.719</td>
<td>0.103</td>
<td>否</td>
</tr>
</table>
表 4.3 西瓜数据集 3.0

---

## 第 101 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { G a i n } ( D , \sharp { \tt S t r a i r } ) = 0 . 1 4 1 ; \mathrm { G a i n } ( D , \sharp \chi \sharp ) = 0 . 3 8 1 ;
$$

[Source visual] 机器学习 周志华.pdf: 图4.8 在西瓜数据集3.0上基于信息增益生成的决策树
Context: 于是，“纹理”被选作根结点划分属性，此后结点划分过程递归进行，最终生成如图4.8所示的决策树. 例如在父结点上使用了“密度≤0.381”，不会禁止在子结点上使用“密度 ${ \leqslant } 0 . 2 9 4 ^ { \prime \prime }$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { G a i n } ( D , \sharp , \sharp ) = 0 . 1 0 9 ; \operatorname { G a i n } ( D , \sharp \sharp { \frac { \partial { \bf t } } { \partial \mathrm { f } \mathrm { f } } } ) = 0 . 1 4 3 ;
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { G a i n } ( D , { \frac { \imath / } { \imath ! } } | { \mathbb { X } } ) = 0 . 2 6 2 ; \operatorname { G a i n } ( D , { \frac { \imath / } { \imath ! } } { \mathbb { W } } { \frac { * } { * } } ) = 0 . 3 4 9 .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { G a i n } ( D , \sharp \sharp \sharp ) = 0 . 2 8 9 ; \ : \ : \operatorname { G a i n } ( D , \sharp \sharp , \sharp ) = 0 . 0 0 6 ;
$$

对属性“密度”，在决策树学习开始时，根结点包含的17个训练样本在该属性上取值均不同. 根据式(4.7)，该属性的候选划分点集合包含16个候选值： $T _ { \ddagger \notin \dot { h } ^ { \epsilon } } = \{ 0 . 2 4 4 , 0 . 2 9 4 , 0 . 3 5 1 , 0 . 3 8 1 , 0 . 4 2 0 , 0 . 4 5 9 , 0 . 5 1 8 ,$ 0.574, 0.600, 0.621, 0.636, 0.648, 0.661, 0.681, 0.708, 0.746}. 由式(4.8) 可计算出属性“密度”的信息增益为0.262,对应于划分点0.381.

对属性“含糖率”，其候选划分点集合也包含16个候选值： $T _ { \widehat { \sf B } } \ast \ast \ast \ast =$ {0.049, 0.074, 0.095, 0.101, 0.126, 0.155, 0.179, 0.204, 0.213, 0.226, 0.250, 0.265,0.292, 0.344, 0.373, 0.418}.

类似的，根据式(4.8)可计算出其信息增益为 0.349,对应于划分点0.126.

再由4.2.1节可知，表4.3的数据上各属性的信息增益为

$$
\operatorname { G a i n } ( D , \sharp , \sharp ) = 0 . 1 0 9 ; \operatorname { G a i n } ( D , \sharp \sharp { \frac { \partial { \bf t } } { \partial \mathrm { f } \mathrm { f } } } ) = 0 . 1 4 3 ;
$$

$$
\mathrm { G a i n } ( D , \sharp { \tt S t r a i r } ) = 0 . 1 4 1 ; \mathrm { G a i n } ( D , \sharp \chi \sharp ) = 0 . 3 8 1 ;
$$

$$
\operatorname { G a i n } ( D , \sharp \sharp \sharp ) = 0 . 2 8 9 ; \ : \ : \operatorname { G a i n } ( D , \sharp \sharp , \sharp ) = 0 . 0 0 6 ;
$$

$$
\operatorname { G a i n } ( D , { \frac { \imath / } { \imath ! } } | { \mathbb { X } } ) = 0 . 2 6 2 ; \operatorname { G a i n } ( D , { \frac { \imath / } { \imath ! }

} | { \mathbb { X } } ) = 0 . 2 6 2 ; \operatorname { G a i n } ( D , { \frac { \imath / } { \imath ! } } { \mathbb { W } } { \frac { * } { * } } ) = 0 . 3 4 9 .
$$

于是，“纹理”被选作根结点划分属性，此后结点划分过程递归进行，最终生成如图4.8所示的决策树.

图4.8 在西瓜数据集3.0上基于信息增益生成的决策树

例如在父结点上使用了“密度≤0.381”，不会禁止在子结点上使用“密度 ${ \leqslant } 0 . 2 9 4 ^ { \prime \prime }$

需注意的是，与离散属性不同，若当前结点划分属性为连续属性，该属性还可作为其后代结点的划分属性.

4.4.2 缺失值处理

现实任务中常会遇到不完整样本，即样本的某些属性值缺失.例如由于诊测成本、隐私保护等因素，患者的医疗数据在某些属性上的取值(如HIV测试结果)未知；尤其是在属性数目较多的情况下，往往会有大量样本出现缺失值.如果简单地放弃不完整样本，仅使用无缺失值的样本来进行学习，显然是对数据信息极大的浪费．例如，表4.4是表4.1中的西瓜数据集2.0出现缺失值的版本，如果放弃不完整样本，则仅有编号{4,7,14,16}的4个样本能被使用．显然，有必要考虑利用有缺失属性值的训练样例来进行学习.

---

## 第 102 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\tilde { p } _ { k } = \frac { \sum _ { \pmb { x } \in \tilde { D } _ { k } } w _ { \pmb { x } } } { \sum _ { \pmb { x } \in \tilde { D } } w _ { \pmb { x } } } ~ ( 1 \leqslant k \leqslant | \mathscr { V } | ) ~ ,\tag{4.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\rho = \frac { \sum _ { { \pmb x } \in { \tilde { D } } } w _ { \pmb x } } { \sum _ { { \pmb x } \in D } w _ { \pmb x } } \ ,\tag{4.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\tilde { r } _ { v } = \frac { \sum _ { \pmb { x } \in \tilde { D } ^ { v } } w _ { \pmb { x } } } { \sum _ { \pmb { x } \in \tilde { D } } w _ { \pmb { x } } } \quad ( 1 \leqslant v \leqslant V ) .\tag{4.11}
$$

[Source visual] 机器学习 周志华.pdf: 表 4.4 西瓜数据集 2.0α
Context: 我们需解决两个问题：(1)如何在属性值缺失的情况下进行划分属性选择？(2) 给定划分属性,若样本在该属性上的值缺失,如何对样本进行划分？
Structured table: <table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>好瓜</td>
</tr>
<tr><td>1 2</td>
<td>乌黑</td>
<td>蜷缩 蜷缩</td>
<td>浊响 沉闷</td>
<td>清晰 清晰 清晰</td>
<td>凹陷 凹陷 凹陷</td>
<td>硬滑 硬滑</td>
<td>是 是 是</td>
</tr>
<tr><td>3 4 5</td>
<td>乌黑

凹陷</td>
<td>硬滑 硬滑</td>
<td>是 是 是</td>
</tr>
<tr><td>3 4 5</td>
<td>乌黑 青绿</td>
<td>蜷缩 蜷缩 蜷缩</td>
<td>沉闷 浊响</td>
<td>清晰 清晰</td>
<td>凹陷 凹陷</td>
<td>硬滑 硬滑</td>
<td>是 是</td>
</tr>
<tr><td>6</td>
<td>青绿</td>
<td>稍蜷 稍蜷</td>
<td>浊响 浊响</td>
<td>清晰 稍糊</td>
<td>稍凹</td>
<td>软粘 软粘</td>
<td>是 是</td>
</tr>
<tr><td>7 8</td>
<td>乌黑 乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td></td>
<td>稍凹</td>
<td>

蜷</td>
<td>浊响</td>
<td></td>
<td>稍凹</td>
<td>硬滑</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>乌黑</td>
<td></td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>10</td>
<td>青绿</td>
<td>硬挺</td>
<td>清脆</td>
<td></td>
<td>平坦</td>
<td>软粘</td>
<td>否</td>
</tr>
<tr><td>11<

平坦</td>
<td>软粘</td>
<td>否</td>
</tr>
<tr><td>11</td>
<td>浅白</td>
<td>硬挺</td>
<td>清脆</td>
<td>模糊</td>
<td>平坦</td>
<td></td>
<td></td>
</tr>
<tr><td>12</td>
<td>浅白</td>
<td>蜷缩</td>
<td></td>
<td>模糊</td>
<td>平坦</td>
<td>软粘</td>
<td>否否</td>
</tr>
<tr><td></td>
<td></td>
<td>稍蜷</td>
<td>浊响

tr>
<tr><td></td>
<td></td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td></td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>凹陷</td>
<td></td>
<td></td>
</tr>
<tr><td>14</td>
<td>浅白</td>
<td></td>
<td>浊响</td>
<td>清晰</td>
<td></td>
<td>硬滑<

td>
<td>浊响</td>
<td>清晰</td>
<td></td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>模糊</td>
<td></td>
<td>软粘</td>
<td></td>
</tr>
<tr><td>16</td>
<td>浅白</td>
<td>蜷缩</td>
<td></td>
<td></td>
<td>平坦</td>
<td>硬滑</td>
<td>否否否</td>
</tr>
<tr><td>17</td>

<td>硬滑</td>
<td>否否否</td>
</tr>
<tr><td>17</td>
<td>青绿</td>
<td></td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td></td>
</tr>
</table>

<table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>好瓜</td>
</tr>
<tr><td>1 2</td>
<td>乌黑</td>
<td>蜷缩 蜷缩</td>
<td>浊响 沉闷</td>
<td>清晰 清晰 清晰</td>
<td>凹陷 凹陷 凹陷</td>
<td>硬滑 硬滑</td>
<td>是 是 是</td>
</tr>
<tr><td>3 4 5</td>
<td>乌黑 青绿</td>
<td>蜷缩 蜷缩 蜷缩</td>
<td>沉闷 浊响</td>
<td>清晰 清晰</td>
<td>凹陷 凹陷</td>
<td>硬滑 硬滑</td>
<td>是 是</td>
</tr>
<tr><td>6</td>
<td>青绿</td>
<td>稍蜷 稍蜷</td>
<td>浊响 浊响</td>
<td>清晰 稍糊</td>
<td>稍凹</td>
<td>软粘 软粘</td>
<td>是 是</td>
</tr>
<tr><td>7

稍糊</td>
<td>稍凹</td>
<td>软粘 软粘</td>
<td>是 是</td>
</tr>
<tr><td>7 8</td>
<td>乌黑 乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td></td>
<td>稍凹</td>
<td>硬滑</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>乌黑</td>
<td></td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>10</td>
<td>青绿</td>
<td>硬挺</td>
<td>清脆</td>
<td></td>
<td>平坦</td>
<td>软粘</td>
<td>否</td>
</tr>
<tr><td>11</td>
<td

<td>软粘</td>
<td>否</td>
</tr>
<tr><td>11</td>
<td>浅白</td>
<td>硬挺</td>
<td>清脆</td>
<td>模糊</td>
<td>平坦</td>
<td></td>
<td></td>
</tr>
<tr><td>12</td>
<td>浅白</td>
<td>蜷缩</td>
<td></td>
<td>模糊</td>
<td>平坦</td>
<td>软粘</td>
<td>否否</td>
</tr>
<tr><td></td>
<td></td>
<td>稍蜷</td>
<td>浊响</td>
<td>稍糊</td>
<td>凹陷</td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td><

d>硬滑</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td></td>
<td>稍蜷</td>
<td>沉闷</td>
<td>稍糊</td>
<td>凹陷</td>
<td></td>
<td></td>
</tr>
<tr><td>14</td>
<td>浅白</td>
<td></td>
<td>浊响</td>
<td>清晰</td>
<td></td>
<td>硬滑</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>乌黑</td>
<td>稍蜷</td>
<td>浊响</td>
<td>模糊</td>
<td></td>
<td>软粘</td>
<td></td>
</tr>
<tr><td>16</td>
<td>浅白</td>
<t

>
<td></td>
</tr>
<tr><td>16</td>
<td>浅白</td>
<td>蜷缩</td>
<td></td>
<td></td>
<td>平坦</td>
<td>硬滑</td>
<td>否否否</td>
</tr>
<tr><td>17</td>
<td>青绿</td>
<td></td>
<td>沉闷</td>
<td>稍糊</td>
<td>稍凹</td>
<td>硬滑</td>
<td></td>
</tr>
</table>
表 4.4 西瓜数据集 2.0α

我们需解决两个问题：(1)如何在属性值缺失的情况下进行划分属性选择？(2) 给定划分属性,若样本在该属性上的值缺失,如何对样本进行划分？

给定训练集D和属性 $^ { a ,

若样本在该属性上的值缺失,如何对样本进行划分？

给定训练集D和属性 $^ { a , }$ 令 $\tilde { D }$ 表示D 中在属性 $^ a$ 上没有缺失值的样本子集． 对问题(1), 显然我们仅可根据 $\tilde { D }$ 来判断属性 a的优劣.

显然我们仅可根据 $\tilde { D }$ 来判断属性 a的优劣. 假定属性 a有 V 个可取值 $\{ a ^ { 1 } , a ^ { 2 } , \ldots , a ^ { V } \}$ ，令 ${ \tilde { D } } ^ { v }$ 表示 $\tilde { D }$ 中在属性a上取值为 $a ^ { v }$ 的样本子集， $\tilde { D } _ { k }$ 表示 $\tilde { D }$ 中属于第 k类 $( k = 1 , 2 , \ldots , | \mathcal { V } | )$ 的样本子集，则显然有 $\begin{array} { r } { \tilde { D } = \bigcup _ { k = 1 } ^ { | \mathcal { V } | } \tilde { D } _ { k } , } \end{array}$ $\begin{array} { r } { \tilde { D } = \bigcup _ { v = 1 } ^ { V } \tilde { D } ^ { v } } \end{array}$ .假定我们为每个样本x赋予一个权重 $w _ { { \pmb x } } ,$ 并定义

在决策树学习开始阶段，根结点中各样本的权重初始化为1.

$$
\rho = \frac { \sum _ { { \pmb x } \in { \tilde { D } } } w _ { \pmb x } } { \sum _ { { \pmb x } \in D } w _ { \pmb x } } \ ,\tag{4.9}
$$

$$
\tilde { p } _ { k } = \frac { \sum _ { \pmb { x } \in \tilde { D } _ { k } } w _ { \pmb { x } } } { \sum _ { \pmb { x } \in \tilde { D } } w _ { \pmb { x } } } ~ ( 1 \leqslant k \leqslant | \mathscr { V } | ) ~ ,\tag{4.10}
$$

$$
\tilde { r } _ { v } = \frac { \sum _ { \pmb { x } \in \tilde { D } ^ { v } } w _ { \pmb { x } } } { \sum _ { \pmb { x } \in \tilde { D } } w _ { \pmb { x } } } \quad ( 1 \leqslant v \leqslant V ) .\tag{4.11}
$$

---

## 第 103 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { E n t } ( \tilde { D } ^ { 1 } ) = - \left( \frac { 2 } { 4 } \log _ { 2 } \frac { 2 } { 4 } + \frac { 2 } { 4 } \log _ { 2 } \frac { 2 } { 4 } \right) = 1 . 0 0 0 ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { E n t } ( \tilde { D } ^ { 2 } ) = - \left( \frac { 4 } { 6 } \log _ { 2 } \frac { 4 } { 6 } + \frac { 2 } { 6 } \log _ { 2 } \frac { 2 } { 6 } \right) = 0 . 9 1 8 ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { E n t } ( \tilde { D } ) = - \sum _ { k = 1 } ^ { | \mathcal { V } | } \tilde { p } _ { k } \log _ { 2 } \tilde { p } _ { k } .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathrm { G a i n } ( D , a ) = \rho \times \mathrm { G a i n } ( \tilde { D } , a ) } \\
 & { \quad \quad \quad : = \rho \times \left( \mathrm { E n t } \left( \tilde { D } \right) - \displaystyle \sum _ { v = 1 } ^ { V } \tilde { r } _ { v } \mathrm { E n t } \left( \tilde { D } ^ { v } \right) \right) ~ , } \end{array}\tag{4.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \mathrm { E n t } ( \tilde { D } ) = - \sum _ { k = 1 } ^ { 2 } \tilde { p } _ { k } \log _ { 2 } \tilde { p } _ { k } } \\
 { = - \left( \frac { 6 } { 1 4 } \log _ { 2 } \frac { 6 } { 1 4 } + \frac { 8 } { 1 4 } \log _ { 2 } \frac { 8 } { 1 4 } \right) = 0 . 9 8 5 . } \end{array}
$$

直观地看，对属性 $a , \rho$ 表示无缺失值样本所占的比例， $\tilde { p } _ { k }$ 表示无缺失值样本中第 k类所占的比例， $\tilde { r } _ { v }$ 则表示无缺失值样本中在属性a上取值 $a ^ { v }$ 的样本所占的比例.显然， $\begin{array} { r } { \sum _ { k = 1 } ^ { | \mathcal { V } | } \widetilde { p } _ { k } = 1 , \sum _ { v = 1 } ^ { V } \widetilde { r } _ { v } = 1 } \end{array}$

基于上述定义，我们可将信息增益的计算式(4.2)推广为

$$
\begin{array} { r l } & { \mathrm { G a i n } ( D , a ) = \rho \times \mathrm { G a i n } ( \tilde { D } , a ) } \\
 & { \quad \quad \quad : = \rho \times \left( \mathrm { E n t } \left( \tilde { D } \right) - \displaystyle \sum _ { v = 1 } ^ { V } \tilde { r } _ { v } \mathrm { E n t } \left( \tilde { D } ^ { v } \right) \right) ~ , } \end{array}\tag{4.12}
$$

其中由式(4.

} \end{array}\tag{4.12}
$$

其中由式(4.1)，有

$$
\operatorname { E n t } ( \tilde { D } ) = - \sum _ { k = 1 } ^ { | \mathcal { V } | } \tilde { p } _ { k } \log _ { 2 } \tilde { p } _ { k } .
$$

对问题(2)，若样本x在划分属性a上的取值已知，则将x划入与其取值对应的子结点，且样本权值在子结点中保持为 $w _ { x }$ .若样本 x 在划分属性 $^ a$ 上的取值未知，则将x同时划入所有子结点，且样本权值在与属性值 $a ^ { v }$ 对应的子结点中调整为 $\tilde { r } _ { v } \cdot w _ { x } ;$ 直观地看，这就是让同一个样本以不同的概率划入到不同的

子结点中去.

C4.5 算法使用了上述解决方案 [Quinlan, 1993]. 下面我们以表 4.4 的数据集为例来生成一棵决策树.

在学习开始时，根结点包含样本集 $D$ 中全部17个样例，各样例的权值均为1.

在学习开始时，根结点包含样本集 $D$ 中全部17个样例，各样例的权值均为1. 以属性“色泽”为例，该属性上无缺失值的样例子集 $\tilde { D }$ 包含编号为{2,3,4,6,7,8,9,10,11,12,14,15,16,17}的14个样例.显然， $\tilde { D }$ 的信息熵为

$$
\begin{array} { l } { \displaystyle \mathrm { E n t } ( \tilde { D } ) = - \sum _ { k = 1 } ^ { 2 } \tilde { p } _ { k } \log _ { 2 } \tilde { p } _ { k } } \\
 { = - \left( \frac { 6 } { 1 4 } \log _ { 2 } \frac { 6 } { 1 4 } + \frac { 8 } { 1 4 } \log _ { 2 } \frac { 8 } { 1 4 } \right) = 0 . 9 8 5 . }

9 8 5 . } \end{array}
$$

令 $\tilde { D } ^ { 1 } , \tilde { D } ^ { 2 }$ 与 ${ \tilde { D } } ^ { 3 }$ 分别表示在属性“色泽”上取值为“青绿”“乌黑”以及“浅白”的样本子集，有

$$
\operatorname { E n t } ( \tilde { D } ^ { 1 } ) = - \left( \frac { 2 } { 4 } \log _ { 2 } \frac { 2 } { 4 } + \frac { 2 } { 4 } \log _ { 2 } \frac { 2 } { 4 } \right) = 1 . 0 0 0 ~ ,
$$

$$
\mathrm { E n t } ( \tilde { D } ^ { 2 } ) = - \left( \frac { 4 } { 6 } \log _ { 2 } \frac { 4 } { 6 } + \frac { 2 } { 6 } \log _ { 2 } \frac { 2 } { 6 } \right) = 0 . 9 1 8 ~ ,
$$

---

## 第 104 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { G a i n } ( D , \# \# ) \mathbb { \# } ) = 0 . 2 5 2 ; \mathrm { G a i n } ( D , \# \mathbb { Z } _ { \mathbb H } ^ { \# } ) = 0 . 1 7 1 ;
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathrm { G a i n } ( \tilde { D } , \mathcal { \sharp } \check { \sharp } \check { \Psi } ) = \mathrm { E n t } ( \tilde { D } ) - \displaystyle \sum _ { v = 1 } ^ { 3 } \tilde { r } _ { v } \mathrm { E n t } ( \tilde { D } ^ { v } ) } \\
 & { \qquad = 0 . 9 8 5 - \left( \frac { 4 } { 1 4 } \times 1 . 0 0 0 + \frac { 6 } { 1 4 } \times 0 . 9 1 8 + \frac { 4 } { 1 4 } \times 0 . 0 0 0 \right) } \\
 & { \qquad = 0 . 3 0 6 \ . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { G a i n } ( D , \sharp \sharp \sharp ) = 0 . 2 8 9 ; \ : \ : \ : \operatorname { G a i n } ( D , \sharp \sharp , \sharp \sharp ) = 0 . 0 0 6 .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathtt { G a i n } ( D , \sharp , \sharp ) = \rho \times \mathtt { G a i n } _ { \langle } \tilde { D } , \overleftrightarrow { \sharp } , \lVert \ast \rVert = \frac { 1 4 } { 1 7 } \times 0 . 3 0 6 = 0 . 2 5 2 \ .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { G a i n } ( D , \sharp { \sharp \sharp \sharp } ) = 0 . 1 4 5 ; \ : \ : \ : \mathrm { G a i n } ( D , \sharp \chi \sharp \sharp ) = 0 . 4 2 4 ;
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { E n t } ( \tilde { D } ^ { 3 } ) = - \left( \frac { 0 } { 4 } \log _ { 2 } \frac { 0 } { 4 } + \frac { 4 } { 4 } \log _ { 2 } \frac { 4 } { 4 } \right) = 0 . 0 0 0 ~ ,
$$

$$
\mathrm { E n t } ( \tilde { D } ^ { 3 } ) = - \left( \frac { 0 } { 4 } \log _ { 2 } \frac { 0 } { 4 } + \frac { 4 } { 4 } \log _ { 2 } \frac { 4 } { 4 } \right) = 0 . 0 0 0 ~ ,
$$

因此，样本子集 $\tilde { D }$ 上属性“色泽”的信息增益为

$$
\begin{array} { r l } & { \mathrm { G a i n } ( \tilde { D } , \mathcal { \sharp } \check { \sharp } \check { \Psi } ) = \mathrm { E n t } ( \tilde { D } ) - \displaystyle \sum _ { v = 1 } ^ { 3 } \tilde { r } _ { v } \mathrm { E n t } ( \tilde { D } ^ { v } ) } \\
 & { \qquad = 0 . 9 8 5 - \left( \frac { 4 } { 1 4 } \times 1 . 0 0 0 + \frac { 6 } { 1 4 } \times 0 . 9 1 8 + \frac { 4 } { 1 4 } \times 0 . 0 0 0 \right) } \\
 & { \qquad = 0 . 3 0 6 \ . }

0 0 0 \right) } \\
 & { \qquad = 0 . 3 0 6 \ . } \end{array}
$$

于是，样本集D上属性“色泽”的信息增益为

$$
\mathtt { G a i n } ( D , \sharp , \sharp ) = \rho \times \mathtt { G a i n } _ { \langle } \tilde { D } , \overleftrightarrow { \sharp } , \lVert \ast \rVert = \frac { 1 4 } { 1 7 } \times 0 . 3 0 6 = 0 . 2 5 2 \ .
$$

类似地可计算出所有属性在D上的信息增益：

$$
\mathrm { G a i n } ( D , \# \# ) \mathbb { \# } ) = 0 . 2 5 2 ; \mathrm { G a i n } ( D , \# \mathbb { Z } _ { \mathbb H } ^ { \# } ) = 0 . 1 7 1 ;
$$

$$
\mathrm { G a i n } ( D , \sharp { \sharp \sharp \sharp } ) = 0 . 1 4 5 ; \ : \ : \ : \mathrm { G a i n } ( D , \sharp \chi \sharp \sharp ) = 0 . 4 2 4 ;
$$

$$
\operatorname { G a i n } ( D , \sharp \sharp \sharp ) = 0 .

4 2 4 ;
$$

$$
\operatorname { G a i n } ( D , \sharp \sharp \sharp ) = 0 . 2 8 9 ; \ : \ : \ : \operatorname { G a i n } ( D , \sharp \sharp , \sharp \sharp ) = 0 . 0 0 6 .
$$

“纹理”在所有属性中取得了最大的信息增益，被用于对根结点进行划分.划分结果是使编号为{1,2,3,4,5,6,15}的样本进入“纹理=清晰”分支，编号为 {7,9,13,14,17} 的样本进入“纹理=稍糊”分支，而编号为 {11,12,16} 的样本进入“纹理=模糊”分支，且样本在各子结点中的权重保持为1. 需注意的是，编号为{8}的样本在属性“纹理”上出现了缺失值，因此它将同时进入三$\frac { 7 } { 1 5 }$ 和 $\frac { 3 } { 1 5 }$ 编号为 {10} 的样本有类似划分结果.

上述结点划分过程递归执行，最终生成的决策树如图4.9所示

4.5 多变量决策树

若我们把每个属性视为坐标空间中的一个坐标轴，则d个属性描述的样本就对应了d维空间中的一个数据点，对样本分类则意味着在这个坐标空间中寻找不同类样本之间的分类边界.决策树所形成的分类边界有一个明显的特点：轴平行(axis-parallel)，即它的分类边界由若干个与坐标轴平行的分段组成.

---

## 第 105 页

[Source visual] 机器学习 周志华.pdf: 图 4.9 在西瓜数据集 2.0α上基于信息增益生成的决策树
Context: 第4章决策树 以表4.5中的西瓜数据3.0α为例，将它作为训练集可学得图4.10所示的决策树，这棵树所对应的分类边界如图4.11所示.

[Source visual] 机器学习 周志华.pdf: 表 4.5 西瓜数据集 3.0α
Context: 西瓜数据集 3.0α是由表 4.3 的西瓜数据集 3.0 忽略离散属性而得. 显然，分类边界的每一段都是与坐标轴平行的.这样的分类边界使得学习结果有较好的可解释性，因为每一段划分都直接对应了某个属性取值.但在学习任务的真实分类边界比较复杂时，必须使用很多段划分才能获得较好的近似，如图4.12所 ${ \bar { \overline { { \mathbf { \Lambda } } } } } _ { \mathbf { \overline { { J } } } { \bar { \mathbf { v } } } } ;

$ 此时的决策树会相当复杂，由于要进行大量的属性测试，预测时间开销会很大
Structured table: <table><tr><td>编号</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>1</td>
<td>0.697</td>
<td>0.460</td>
<td>是</td>
</tr>
<tr><td>2</td>
<td>0.774</td>
<td>0.376</td>
<td>是</td>
</tr>
<tr><td>3</td>
<td>0.634</td>
<td>0.264</td>
<td>是</td>
</tr>
<tr><td>4</td>
<td>0.608</td>
<td>0.318</td>
<td>是</td>
</tr>
<tr><td>5</td>
<td>0.556</td>
<td>0.215</td>
<td>是</td>
</tr>
<tr><td>6</td>
<td>0.403</td>
<td>0.237</td>
<td>是</td>
</tr>
<tr><td>7</td>
<td>0.481</td>
<td>0.

403</td>
<td>0.237</td>
<td>是</td>
</tr>
<tr><td>7</td>
<td>0.481</td>
<td>0.149</td>
<td>是</td>
</tr>
<tr><td>8</td>
<td>0.437</td>
<td>0.211</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>0.666</td>
<td>0.091</td>
<td>否</td>
</tr>
<tr><td>10</td>
<td>0.243</td>
<td>0.267</td>
<td>否</td>
</tr>
<tr><td>11</td>
<td>0.245</td>
<td>0.057</td>
<td>否</td>
</tr>
<tr><td>12</td>
<td>0.343</td>
<td>0.099</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td>0.639</td>
<td>0.161</td>
<td>否</td>
</tr>
<tr><td>14</td>
<td>0.657</td>
<td>0.198</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>0.360</td>
<td>0.

657</td>
<td>0.198</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>0.360</td>
<td>0.370</td>
<td>否</td>
</tr>
<tr><td>16</td>
<td>0.593</td>
<td>0.042</td>
<td>否</td>
</tr>
<tr><td>17</td>
<td>0.719</td>
<td>0.103</td>
<td>否</td>
</tr>
</table>

图 4.9 在西瓜数据集 2.0α上基于信息增益生成的决策树

以表4.5中的西瓜数据3.0α为例，将它作为训练集可学得图4.10所示的决策树，这棵树所对应的分类边界如图4.11所示.

西瓜数据集 3.0α是由表 4.3 的西瓜数据集 3.0 忽略离散属性而得.

<table><tr><td>编号</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>1</td>
<td>0.697</td>
<td>0.460</td>
<td>是</td>
</tr>
<tr><td>2</td>
<td>0.774</td>
<td>0.376</td>
<td>是</td>
</tr>
<tr><td>3</td>
<td>0.634</td>
<td>0.264</td>
<td>是</td>
</tr>
<tr><td>4</td>
<td>0.608</td>
<td>0.318</td>
<td>是</td>
</tr>
<tr><td>5</td>
<td>0.556</td>
<td>0.215</td>
<td>是</td>
</tr>
<tr><td>6</td>
<td>0.403</td>
<td>0.

556</td>
<td>0.215</td>
<td>是</td>
</tr>
<tr><td>6</td>
<td>0.403</td>
<td>0.237</td>
<td>是</td>
</tr>
<tr><td>7</td>
<td>0.481</td>
<td>0.149</td>
<td>是</td>
</tr>
<tr><td>8</td>
<td>0.437</td>
<td>0.211</td>
<td>是</td>
</tr>
<tr><td>9</td>
<td>0.666</td>
<td>0.091</td>
<td>否</td>
</tr>
<tr><td>10</td>
<td>0.243</td>
<td>0.267</td>
<td>否</td>
</tr>
<tr><td>11</td>
<td>0.245</td>
<td>0.057</td>
<td>否</td>
</tr>
<tr><td>12</td>
<td>0.343</td>
<td>0.099</td>
<td>否</td>
</tr>
<tr><td>13</td>
<td>0.639</td>
<td>0.161</td>
<td>否</td>
</tr>
<tr><td>14</td>
<td>0.657</td>
<td>0.198</td>
<td>否</td>
</tr>
<tr><td>15</td>
<td>0.360</td>
<td>0.370</td>
<td>否</td>
</tr>
<tr><td>16</td>
<td>0.593</td>
<td>0.

360</td>
<td>0.370</td>
<td>否</td>
</tr>
<tr><td>16</td>
<td>0.593</td>
<td>0.042</td>
<td>否</td>
</tr>
<tr><td>17</td>
<td>0.719</td>
<td>0.103</td>
<td>否</td>
</tr>
</table>
表 4.5 西瓜数据集 3.0α

显然，分类边界的每一段都是与坐标轴平行的.这样的分类边界使得学习结果有较好的可解释性，因为每一段划分都直接对应了某个属性取值.但在学习任务的真实分类边界比较复杂时，必须使用很多段划分才能获得较好的近似，如图4.12所 ${ \bar { \overline { { \mathbf { \Lambda } } } } } _ { \mathbf { \overline { { J } } } { \bar { \mathbf { v } } } } ;$ 此时的决策树会相当复杂，由于要进行大量的属性测试，预测时间开销会很大

---

## 第 106 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 89

[Source visual] 机器学习 周志华.pdf: 图 4.10 在西瓜数据集 3.0α 上生成的决策树 图 4.11 图 4.10 决策树对应的分类边界
Context: \mathbf { \Lambda } } } } } _ { \mathbf { \overline { { J } } } { \bar { \mathbf { v } } } } ;$ 此时的决策树会相当复杂，由于要进行大量的属性测试，预测时间开销会很大 图 4.10 在西瓜数据集 3.0α 上生成的决策树 图 4.11 图 4.10 决策树对应的分类边界 这样的多变量决策树亦 称“斜决策树”(oblique decision tree). 若能使用斜的划分边界，如图4.12中红色线段所示，则决策树模型将大为简化.

[图像描述] part01_5aab1745a85e1349a2e30286877dfe0922f1cb5d029a8493e0ede33127795acc.jpg

一棵决策树示意图，节点为阈值判别式：根节点「含糖率 ≤ 0.126?」，其下依次出现「密度 ≤ 0.381?」「含糖率 ≤ 0.205?」「密度 ≤ 0.560?」等判别，分支标注「是」「否」，叶节点为椭圆框「坏瓜」与「好瓜」。

若能使用斜的划分边界，如图4.12中红色线段所示，则决策树模型将大为简化.“多变量决策树”(multivariate decision tree)就是能实现这样的“斜划分”甚至更复杂划分的决策树，以实现斜划分的多变量决策树为例，在此类决策树中，非叶结点不再是仅对某个属性，而是对属性的线性组合进行测试；换言之，每个非叶结点是一个形如 $\begin{ar

这样的多变量决策树亦 称“斜决策树”(oblique decision tree).

若能使用斜的划分边界，如图4.12中红色线段所示，则决策树模型将大为简化.“多变量决策树”(multivariate decision tree)就是能实现这样的“斜划分”甚至更复杂划分的决策树，以实现斜划分的多变量决策树为例，在此类决策树中，非叶结点不再是仅对某个属性，而是对属性的线性组合进行测试；换言之，每个非叶结点是一个形如 $\begin{array} { r } { \sum _ { i = 1 } ^ { d } w _ { i } a _ { i } = t } \end{array}$ 的线性分类器，其中 $w _ { i }$ 是属性 $a _ { i }$ 的权重， $w _ { i }$ 和t可在该结点所含的样本集和属性集上学得.于是，与传统的“单变量决策树”(univariate decision tree)不同，在多变量决策树的学习过程中，不是为每个非叶结点寻找一个最优划分属性，而是试图建立一个合适的线性分

---

## 第 107 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 类器．例如对西瓜数据3.0α，我们可学得图4.13这样的多变量决策树，其分类边界如图4.14所示.

[Source visual] 机器学习 周志华.pdf: 图4.13 在西瓜数据集3.0α上生成的多变量决策树 图 4.14 图 4.13 多变量决策树对应的分类边界
Context: 4.5 多变量决策树

[Source visual] 机器学习 周志华.pdf: 图4.12 决策树对复杂分类边界的分段近似
Context: 线性分类器参见第3章. 类器．例如对西瓜数据3.0α，我们可学得图4.13这样的多变量决策树，其分类边界如图4.14所示.

[图像描述] part01_2a0b7a7dc2f2dd3302f41462e831d571f01451871eae7d91a49222a677a8aaef.jpg

一棵斜决策树的局部示意图：根节点为线性判别式「-0.800×密度 -0.044×含糖率 ≤ -0.313?」，「是」分支继续判别「-0.365×密度 +0.366×含糖率 ≤ -0.158?」，叶节点为椭圆框「坏瓜」与「好瓜」，根的「否」分支直接指向「坏瓜」。

线性分类器参见第3章.

图4.12 决策树对复杂分类边界的分段近似

类器．例如对西瓜数据3.0α，我们可学得图4.13这样的多变量决策树，其分类边界如图4.14所示.

---

## 第 108 页

4.6 阅读材料

决策树学习算法最著名的代表是 ID3 [Quinlan, 1979, 1986]、C4.5 [Quin-lan, 1993] 和 CART [Breiman et al., 1984]. [Murthy, 1998] 提供了一个关于决策树文献的阅读指南.C4.5Rule是一个将C4.5 决策树转化为符号规则的算法[Quinlan， 1993]，决策树的每个分支可以容易地重写为一条规则，但C4.5Rule算法在转化过程中会进行规则前件合并、删减等操作，因此最终规则集的泛化性能甚至可能优于原决策树.

在信息增益、增益率、基尼指数之外，人们还设计了许多其他的准则用于决策树划分选择，然而有实验研究表明[Mingers，1989b]，这些准则虽然对决策树的尺寸有较大影响，但对泛化性能的影响很有限.

[Raileanu and Stoffel,2004对信息增益和基尼指数进行的理论分析也显示出，它们仅在2%的情况下会有所不同.4.3节介绍了决策树剪枝的基本策略；剪枝方法和程度对决策树泛化性能的影响相当显著，有实验研究表明[Mingers，1989a]，在数据带有噪声时通过剪枝甚至可将决策树的泛化性能提高25%.

多变量决策树算法主要有 OC1 [Murthy et al., 1994] 和 [Brodley and Ut-goff，1995]提出的一系列算法.OC1先贪心地寻找每个属性的最优权值，在局部优化的基础上再对分类边界进行随机扰动以试图找到更好的边界;[Brodleyand Utgoff，1995]则直接引入了线性分类器学习的最小二乘法.还有一些算法试图在决策树的叶结点上嵌入神经网络，以结合这两种学习机制的优势，例如“感知机树”(Perceptron tree) [Utgoff, 1989b]在决策树的每个叶结点上训练一个感知机， 而[Guo and Gelfand, 1992] 则直接在叶结点上嵌入多层神经网络.

有一些决策树学习算法可进行“增量学习”(incremental learning)，即在接收到新样本后可对已学得的模型进行调整，而不用完全重新学习.主要机制是通过调整分支路径上的划分属性次序来对树进行部分重构，代表性算法有 ID4 [Schlimmer and Fisher, 1986]、ID5R [Utgoff, 1989a]、ITI [Utgoff et al.,1997]等．增量学习可有效地降低每次接收到新样本后的训练时间开销，但多步增量学习后的模型会与基于全部数据训练而得的模型有较大差别.

本质上，各种特征选择方法均可用于决策树的划分属性选择. 特征选择参见第 11 章.

关于感知机和神经网络，参见第5章.

---

## 第 109 页

习题

4.1试证明对于不含冲突数据(即特征向量完全相同但标记不同)的训练集，必存在与训练集一致(即训练误差为0)的决策树.

4.2试析使用“最小训练误差”作为决策树划分选择准则的缺陷.

4.3 试编程实现基于信息熵进行划分选择的决策树算法，并为表4.3中数据生成一棵决策树.

4.4 试编程实现基于基尼指数进行划分选择的决策树算法，为表4.2中数据生成预剪枝、后剪枝决策树，并与未剪枝决策树进行比较.

4.5 试编程实现基于对率回归进行划分选择的决策树算法，并为表4.3中数据生成一棵决策树.

4.5 试编程实现基于对率回归进行划分选择的决策树算法，并为表4.3中数据生成一棵决策树.

4.6试选择4个UCI数据集，对上述3种算法所产生的未剪枝、预剪枝、后剪枝决策树进行实验比较，并进行适当的统计显著性检验

4.7 图4.2是一个递归算法，若面临巨量数据，则决策树的层数会很深，使用递归方法易导致“栈”溢出.试使用“队列”数据结构，以参数MaxDepth控制树的最大深度，写出与图4.2等价、但不使用递归的决策树生成算法.

4.8\*试将决策树生成的深度优先搜索过程修改为广度优先搜索，以参数MaxNode控制树的最大结点数，将题4.7中基于队列的决策树算法进行改写.对比题4.7中的算法，试析哪种方式更易于控制决策树所需存储不超出内存.

4.9 试将 4.4.2节对缺失值的处理机制推广到基尼指数的计算中去.

4.9 试将 4.4.2节对缺失值的处理机制推广到基尼指数的计算中去.

4.10 从网上下载或自己编程实现任意一种多变量决策树算法，并观察其在西瓜数据集3.0上产生的结果.

UCI 数据集见 http://archive.ics.uci.edu/ml/. 统计显著性检验参见 2.4节.

西瓜数据集 3.0 见 p.84的表4.3.

---

## 第 110 页

参考文献

Breiman, L., J. Friedman, C. J. Stone, and R. A. Olshen. (1984). Classification and Regression Trees. Chapman & Hall/CRC, Boca Raton, FL.
Brodley, C. E. and P. E. Utgoff. (1995). "Multivariate decision trees." Machine Learning, 19(1):45–77.
Guo, H. and S. B. Gelfand. (1992). "Classification trees with neural network feature extraction." IEEE Transactions on Neural Networks, 3(6):923-933.
Mingers, J. (1989a). "An empirical comparison of pruning methods for decision tree induction."Machine Learning, 4(2):227–243.
Mingers, J. (1989b). “An empirical comparison of selection measures for decision-tree induction." Machine Learning, 3(4):319–342.
Murthy, S. K. (1998). “Automatic construction of decision trees from data: A multi-disciplinary survey." Data Mining and Knowledge Discovery, 2(4): 345-389.
Murthy, S. K., S. Kasif, and S. Salzberg. (1994). "A system for induction of oblique decision trees." Journal of Artificial Intelligence Research, 2:1–32.
Quinlan, J. R. (1979). "Discovering rules by induction from large collections of examples." In Expert Systems in the Micro-electronic Age (D. Michie, ed.), 168–201, Edinburgh University Press, Edinburgh, UK.
Quinlan, J. R. (1986).

In Expert Systems in the Micro-electronic Age (D. Michie, ed.), 168–201, Edinburgh University Press, Edinburgh, UK.
Quinlan, J. R. (1986). "Induction of decision trees." Machine Learning, 1(1): 81–106.
Quinlan, J. R. (1993). C4.5: Programs for Machine Learning. Morgan Kaufmann, San Mateo, CA.
Raileanu, L. E. and K. Stoffel. (2004). "Theoretical comparison between the Gini index and information gain criteria." Annals of Mathematics and Artificial Intelligence, 41(1):77–93.
Schlimmer, J. C. and D. Fisher. (1986). “A case study of incremental concept induction." In Proceedings of the 5th National Conference on Artificial Intelligence (AAAI), 495–501, Philadelphia, PA.
Utgoff, P. E. (1989a). "Incremental induction of decision trees." Machine Learning, 4(2):161–186.

---

## 第 111 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 最初的决策树算法是心理学家兼计算机科学家E.B.Hunt 1962年在研究人类的概念学习过程时提出的 CLS(Concept Learning System)，这个算法确立了决策树“分而 治之”的学习策略.罗斯·昆兰在Hunt的指导下于1968年在美国华盛顿大学获得计算机博士学位，然后到悉尼大学任教.1978年他在学术假时到斯坦福大学访问，选修了图灵的助手D.Michie开设的一门研究生课程．课上有一个大作业，要求写程序来学习出完备正确的规则，以判断国际象棋残局中一方是否会在两步棋后被将死．昆兰写了一个类似于CLS的程序来完成作业，其中最重要的改进是引入了信息增益准则.

[图像描述] part01_fcb58f7e0537a5ee5adb765e219c56bfd59d5f5b2af3599c50a13b984ab9dab4.jpg

黑白男性肖像：人物头发浓密卷曲，身穿深色外套，面部侧向一方，背景深暗，照片四周有黑色边框，颗粒感较强，面部细节略模糊。

后来他把这个工作整理出来在1979年发表，这就是 ID3 算法.

Utgoff, P. E. (1989b). "Perceptron trees: A case study in hybrid concept represenations." Connection Science, 1(4):377–391.
Utgoff, P. E., N. C. Berkman, and J. A. Clouse. (1997). "Decision tree induction based on effcient tree restructuring." Machine Learning, 29(1):5-44.

休息一会儿

小故事：决策树与罗斯·昆兰

说起决策树学习，就必然要谈到澳大利亚计算机科学家罗斯·昆兰 (J. Ross Quinlan, 1943— ).

最初的决策树算法是心理学家兼计算机科学家E.B.Hunt 1962年在研究人类的概念学习过程时提出的 CLS(Concept Learning System)，这个算法确立了决策树“分而

治之”的学习策略.罗斯·昆兰在Hunt的指导下于1968年在美国华盛顿大学获得计算机博士学位，然后到悉尼大学任教.1978年他在学术假时到斯坦福大学访问，选修了图灵的助手D.Michie开设的一门研究生课程．课上有一个大作业，要求写程序来学习出完备正确的规则，以判断国际象棋残局中一方是否会在两步棋后被将死．昆兰写了一个类似于CLS的程序来完成作业，其中最重要的改进是引入了信息增益准则.后来他把这个工作整理出来在1979年发表，这就是 ID3 算法.

1986年Machine Learning 杂志创刊，昆兰应邀在创刊号上重新发表了ID3算法，掀起了决策树研究的热潮.短短几年间众多决策树算法问世，ID4、ID5等名字迅速被其他研究者提出的算法占用，昆兰只好将自已的ID3后继算法命名为C4.0，在此基础上进一步提出了著名的 C4.5. 有趣的是，昆兰自称C4.5仅是对C4.0做了些小改进，因此将它命名为“第4.5代分类器”，而将后续的商业化版本称为 C5.0.

C4.0 是 Classifier 4.0 的简称.

C4.5 在 WEKA 中的实现称为J4.8.

---

## 第 112 页

[Unsearchable PDF page 112]

---

## 第 113 页

[Source visual] 机器学习 周志华.pdf: 图 5.1 M-P 神经元模型
Context: 1943 年， [McCulloch and Pitts, 1943] 将上述情形抽象为图 5.1所示的简单模型，这就是一直沿用至今的“M-P神经元模型”．在这个模型中，神经元接收到来自n个其他神经元传递过来的输入信号，这些输入信号通过带权重的连接(connection)进行传递，神经元接收到的总输入值将与神经元的阈值进行比 neuron 亦称 unit.

第5章 神经网络

本书所谈的是“人工神经网络”，不是生物学意义上的神经网络.

这是 T. Kohonen 1988年在 Neural Networks 创刊号上给出的定义.

5.1 神经元模型

神经网络(neural networks)方面的研究很早就已出现，今天“神经网络”已是一个相当大的、多学科交叉的学科领域，各相关学科对神经网络的定义多种多样，本书采用目前使用得最广泛的一种，即“神经网络是由具有适应性的简单单元组成的广泛并行互连的网络，它的组织能够模拟生物神经系统对真实世界物体所作出的交互反应”[Kohonen,1988].我们在机器学习中谈论神经网络时指的是“神经网络学习”，或者说，是机器学习与神经网络这两个学科领域的交叉部分.

亦称 bias.注意不是“阀值”，虽然其含义的确类似于“阀门”.

亦称 bias.注意不是“阀值”，虽然其含义的确类似于“阀门”.

神经网络中最基本的成分是神经元(neuron)模型，即上述定义中的“简单单元”．在生物神经网络中，每个神经元与其他神经元相连，当它“兴奋”时，就会向相连的神经元发送化学物质，从而改变这些神经元内的电位；如果某神经元的电位超过了一个“阈值”(threshold)，那么它就会被激活，即“兴奋”起来，向其他神经元发送化学物质.

1943 年， [McCulloch and Pitts, 1943] 将上述情形抽象为图 5.1所示的简单模型，这就是一直沿用至今的“M-P神经元模型”．在这个模型中，神经元接收到来自n个其他神经元传递过来的输入信号，这些输入信号通过带权重的连接(connection)进行传递，神经元接收到的总输入值将与神经元的阈值进行比

图 5.1 M-P 神经元模型

neuron 亦称 unit.

---

## 第 114 页

[Source visual] 机器学习 周志华.pdf: (b) Sigmoid 函数 图 5.2 典型的神经元激活函数
Context: 把许多个这样的神经元按一定的层次结构连接起来，就得到了神经网络.

[Source visual] 机器学习 周志华.pdf: (a) 阶跃函数
Context: 理想中的激活函数是图5.2(a)所示的阶跃函数，它将输入值映射为输出值“0”或“1”，显然“1”对应于神经元兴奋，“0”对应于神经元抑制.然而，阶跃函数具有不连续、不光滑等不太好的性质，因此实际常用Sigmoid函数作为激活函数.典型的 Sigmoid函数如图 5.2(b)所示，它把可能在较大范围内变化的输入值挤压到(0,1)输出值范围内，因此有时也称为“挤压函数"(squashing function).

亦称“响应函数”.

较，然后通过“激活函数”(activation function)处理以产生神经元的输出.

这里的阶跃函数是单位阶跃函数的变体；对数几率函数则是 Sigmoid 函数的典型代表.参见3.3节.

理想中的激活函数是图5.2(a)所示的阶跃函数，它将输入值映射为输出值“0”或“1”，显然“1”对应于神经元兴奋，“0”对应于神经元抑制.然而，阶跃函数具有不连续、不光滑等不太好的性质，因此实际常用Sigmoid函数作为激活函数.典型的 Sigmoid函数如图 5.2(b)所示，它把可能在较大范围内变化的输入值挤压到(0,1)输出值范围内，因此有时也称为“挤压函数"(squashing function).

(a) 阶跃函数



把许多个这样的神经元按一定的层次结构连接起来，就得到了神经网络.

“模拟生物神经网络”是认知科学家对神经网络所做的一个类比阐释.

例如10个神经元两两连接，则有100个参数：90个连接权和10个阈值.

例如10个神经元两两连接，则有100个参数：90个连接权和10个阈值.

事实上，从计算机科学的角度看，我们可以先不考虑神经网络是否真的模拟了生物神经网络，只需将一个神经网络视为包含了许多参数的数学模型，这个模型是若干个函数，例如 $\begin{array} { r } { y _ { j } = f \left( \sum _ { i } w _ { i } x _ { i } - \theta _ { j } \right) } \end{array}$ 相互(嵌套)代入而得.有效的神经网络学习算法大多以数学证明为支撑

5.2 感知机与多层网络

感知机(Perceptron)由两层神经元组成，如图5.3所示，输入层接收外 界输入信号后传递给输出层，输出层是M-P神经元，亦称“阈值逻辑单 元"(threshold logic unit).

感知机能容易地实现逻辑与、或、非运算.注意到 $\begin{array} { r } { y = f ( \sum _ { i } w _ { i } x _ { i } - \theta ) } \end{array}$ ，假定 f 是图 5.2 中的阶跃函数，有

•“与” $( x _ { 1 } \wedge x _ { 2 } ) \colon$ 令 $w _ { 1 } = w _ { 2 } = 1 , \theta = 2 ,$ 则 $y = f ( 1 \cdot x _ { 1 } + 1 \cdot x _ { 2 } - 2 )$ ，仅

---

## 第 115 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta w _ { i } = \eta ( y - \hat { y } ) x _ { i } \ ,\tag{5.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
w _ { i }  w _ { i } + \Delta w _ { i } \ ,\tag{5.1}
$$

[Source visual] 机器学习 周志华.pdf: 图 5.3 两个输入神经元的感知机网络结构示意图
Context: 第 5 章 神经网络 在 $x _ { 1 } = x _ { 2 } = 1$ 时， $y = 1$

图 5.3 两个输入神经元的感知机网络结构示意图

在 $x _ { 1 } = x _ { 2 } = 1$ 时， $y = 1$

• “或 $\ " \left( x _ { 1 } \vee x _ { 2 } \right)$ 令 $w _ { 1 } = w _ { 2 } = 1 , \theta = 0 . 5$ 则 $y = f ( 1 \cdot x _ { 1 } + 1 \cdot x _ { 2 } - 0 . 5 )$ 当 $x _ { 1 } = 1$ 或 $x _ { 2 } = 1$ 时， $y = 1$

• “非 $" \left( \lnot x _ { 1 } \right)$ 令 $w _ { 1 } = - 0 . 6 , w _ { 2 } = 0 , \theta = - 0 . 5 ,$ 则 $y = f ( - 0 . 6 \cdot x _ { 1 } + 0$ $x _ { 2 } + 0 .

5 ,$ 则 $y = f ( - 0 . 6 \cdot x _ { 1 } + 0$ $x _ { 2 } + 0 . 5 )$ ，当 $x _ { 1 } = 1$ 时， $y = 0 ;$ 当 $x _ { 1 } = 0$ 时， $y = 1$

更一般地，给定训练数据集，权重 $w _ { i } \ ( i = 1 , 2 , \ldots , n )$ 以及阈值θ可通过学习得到.阈值θ可看作一个固定输入为—1.0的“哑结点”(dummy node)所对应的连接权重 $w _ { n + 1 }$ ，这样，权重和阈值的学习就可统一为权重的学习.感知机学习规则非常简单，对训练样例 $( { \pmb x } , y )$ ，若当前感知机的输出为 ${ \hat { y } } ,$ 则感知机权重将这样调整:

$\scriptstyle x _ { i }$ 是x对应于第i个输入神经元的分量.

$$
w _ { i }  w _ { i } + \Delta w _ { i } \ ,\tag{5.1}
$$

$$
\Delta w _ { i } = \eta ( y - \hat { y } ) x _ { i } \ ,\tag{5.2}
$$

其中 $\eta \in ( 0 , 1 )$ 称为学习率(learning rate). 从式(5.1) 可看出，若感知机对训练样例 $( { \pmb x } , y )$ 预测正确，即 $\hat { y } = y ;$ 则感知机不发生变化，否则将根据错误的程度进行权重调整.

需注意的是，感知机只有输出层神经元进行激活函数处理，即只拥有一层功能神经元(functional neuron)，其学习能力非常有限.事实上，上述与、或、非问题都是线性可分(linearly separable)的问题.

可以证明 [Minsky and Papert,1969]，若两类模式是线性可分的，即存在一个线性超平面能将它们分开，如图5.4(a)-(c) 所示，则感知机的学习过程一定会收敛(converge) 而求得适当的权向量 $\pmb { w } = ( w _ { 1 } ; w _ { 2 } ; \dots ; w _ { n + 1 } )$ ;否则感知机学习过程将会发生振荡(fluctuation), w难以稳定下来,不能求得合适解，例如感知机甚至不能解决如图5.4(d)所示的异或这样简单的非线性可分问题.

“非线性可分”意味着 用线性超平面无法划分.

η通常设置为一个小正数，例如0.1.

---

## 第 116 页

[Source visual] 机器学习 周志华.pdf: (c) “非”问题(¬x1)
Context: 线性可分问题. “非线性可分”意味着 用线性超平面无法划分. (a)“与”问题(x1∧x2) (b) “或”问题(x1 ∨ x2) (c) “非”问题(¬x1) (d)“异或”问题 $( x _ { 1 } \oplus x _ { 2 } )$ 图5.4线性可分的“与”“或”“非”问题与非线性可分的“异或”问题 要解决非线性可分间题，需考虑使用多层功能神经元.例如图5.5中这个简单的两层感知机就能解决异或问题.在图5.5(a)中，输

[Source visual] 机器学习 周志华.pdf: (b) “或”问题(x1 ∨ x2)
Context: { 2 } ; \dots ; w _ { n + 1 } )$ ;否则感知机学习过程将会发生振荡(fluctuation), w难以稳定下来,不能求得合适解，例如感知机甚至不能解决如图5.4(d)所示的异或这样简单的非线性可分问题. “非线性可分”意味着 用线性超平面无法划分. (a)“与”问题(x1∧x2) (b) “或”问题(x1 ∨ x2) (c) “非”问题(¬x1) (d)“异或”问题 $( x _ { 1 } \oplus x

[Source visual] 机器学习 周志华.pdf: (a)“与”问题(x1∧x2)
Context: η通常设置为一个小正数，例如0.1.

[Source visual] 机器学习 周志华.pdf: (b) 分类区域 图5.5 能解决异或问题的两层感知机
Context: 100

[Source visual] 机器学习 周志华.pdf: (d)“异或”问题 $( x _ { 1 } \oplus x _ { 2 } )$ 图5.4线性可分的“与”“或”“非”问题与非线性可分的“异或”问题
Context: 要解决非线性可分间题，需考虑使用多层功能神经元.例如图5.5中这个简单的两层感知机就能解决异或问题.在图5.5(a)中，输出层与输入层之间的一层神经元，被称为隐层或隐含层(hidden layer)，隐含层和输出层神经元都是拥有激活函数的功能神经元.

[Source visual] 机器学习 周志华.pdf: (a) 网络结构
Context: 更一般的，常见的神经网络是形如图5.6所示的层级结构，每层神经元与下一层神经元全互连，神经元之间不存在同层连接，也不存在跨层连接．这样的神经网络结构通常称为“多层前馈神经网络”(multi-layer feedforward neural

(a)“与”问题(x1∧x2)

(b) “或”问题(x1 ∨ x2)

(c) “非”问题(¬x1)

(d)“异或”问题 $( x _ { 1 } \oplus x _ { 2 } )$
图5.4线性可分的“与”“或”“非”问题与非线性可分的“异或”问题

要解决非线性可分间题，需考虑使用多层功能神经元.例如图5.5中这个简单的两层感知机就能解决异或问题.在图5.5(a)中，输出层与输入层之间的一层神经元，被称为隐层或隐含层(hidden layer)，隐含层和输出层神经元都是拥有激活函数的功能神经元.

更一般的，常见的神经网络是形如图5.6所示的层级结构，每层神经元与下一层神经元全互连，神经元之间不存在同层连接，也不存在跨层连接．这样的神经网络结构通常称为“多层前馈神经网络”(multi-layer feedforward neural

(a) 网络结构

(b) 分类区域
图5.5 能解决异或问题的两层感知机

---

## 第 117 页

[Source visual] 机器学习 周志华.pdf: 图 5.6 多层前馈神经网络结构示意图
Context: 第 5 章 神经网络 “前馈”并不意味着网络中信号不能向后传，而是指网络拓扑结构上不存在环或回路；参见5.5.5节.

图 5.6 多层前馈神经网络结构示意图

“前馈”并不意味着网络中信号不能向后传，而是指网络拓扑结构上不存在环或回路；参见5.5.5节.

即神经元连接的权重.

networks)，其中输入层神经元接收外界输入，隐层与输出层神经元对信号进行加工，最终结果由输出层神经元输出；换言之，输入层神经元仅是接受输入，不进行函数处理，隐层与输出层包含功能神经元. 因此，图5.6(a)通常被称为“两层网络”．为避免歧义，本书称其为“单隐层网络”．只需包含隐层，即可称为多层网络.神经网络的学习过程，就是根据训练数据来调整神经元之间的“连接权”(connection weight)以及每个功能神经元的阈值；换言之，神经网络“学”到的东西，蕴涵在连接权与阈值中.

5.3 误差逆传播算法

亦称“反向传播算法”

多层网络的学习能力比单层感知机强得多．欲训练多层网络，式(5.1)的简单感知机学习规则显然不够了，需要更强大的学习算法.误差逆传播(errorBackPropagation，简称 BP)算法就是其中最杰出的代表，它是迄今最成功的神经网络学习算法.现实任务中使用神经网络时，大多是在使用BP算法进行训练．值得指出的是，BP算法不仅可用于多层前馈神经网络，还可用于其他类型的神经网络，例如训练递归神经网络[Pineda，1987]. 但通常说“BP网络”时，一般是指用BP算法训练的多层前馈神经网络.

离散属性需先进行处理：若属性值间存在“序”关系则可进行连续化；否则通常转化为k维向量，k为属性值数.参见3.2节.

下面我们来看看BP算法究竟是什么样．给定训练集 $D = \{ ( \pmb { x } _ { 1 } , \pmb { y } _ { 1 } )$ $( \pmb { x } _ { 2 } ,

\pmb { y } _ { 1 } )$ $( \pmb { x } _ { 2 } , \pmb { y } _ { 2 } ) , \dots , ( \pmb { x } _ { m } , \pmb { y } _ { m } ) \} , \pmb { x } _ { i } \in \mathbb { R } ^ { d } , \pmb { y } _ { i } \in \mathbb { R } ^ { l }$ ，即输入示例由d个属性描述，输出l维实值向量．为便于讨论，图5.7给出了一个拥有d个输入神经元、l个输出神经元、 $q$ 个隐层神经元的多层前馈网络结构，其中输出层第 $j$ 个神经元的阈值用 $\theta _ { j }$ 表示，隐层第h个神经元的阈值用 $\gamma _ { h }$ 表示.输入层第i个神经元与隐层第h个神经元之间的连接权为vib，隐层第h个神经元与输出层第 $v _ { i h }$ $j$ 个神经元之间的连接权为 $w _ { h j }$ .

记隐层第h个神经元接收到的输入为 $\begin{array} { r } { \alpha _ { h } = \sum _ { i = 1 } ^ { d } v _ { i h } x _ { i } , } \end{array}$ 输出层第 $j$ 个神经元接收到的输入为 $\begin{array} { r } { \beta _ { j } = \sum _ { h = 1 } ^ { q } w _ { h j } b _ { h } } \end{array}$ 其中 $b _ { h }$ 为隐层第 h个神经

---

## 第 118 页

[Source visual] 机器学习 周志华.pdf: 图 5.7 BP 网络及算法中的变量符号
Context: 101 实际是对率函数，参见3.3节.

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { y } _ { j } ^ { k } = f ( \beta _ { j } - \theta _ { j } ) \mathrm { ~ , ~ }\tag{5.3}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E _ { k } = \frac { 1 } { 2 } \sum _ { j = 1 } ^ { l } ( \hat { y } _ { j } ^ { k } - y _ { j } ^ { k } ) ^ { 2 } \ .\tag{5.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\upsilon  \upsilon + \Delta \upsilon \ .\tag{5.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta w _ { h j } = - \eta \frac { \partial E _ { k } } { \partial w _ { h j } } \ .\tag{5.6}
$$

图 5.7 BP 网络及算法中的变量符号

实际是对率函数，参见3.3节.

元的输出. 假设隐层和输出层神经元都使用图 5.2(b) 中的 Sigmoid 函数.

对训练例 $( x _ { k } , y _ { k } )$ ，假定神经网络的输出为 $\hat { \pmb { y } } _ { k } = ( \hat { y } _ { 1 } ^ { k } , \hat { y } _ { 2 } ^ { k } , \dots , \hat { y } _ { l } ^ { k } )$ ，即

$$
\hat { y } _ { j } ^ { k } = f ( \beta _ { j } - \theta _ { j } ) \mathrm { ~ , ~ }\tag{5.3}
$$

则网络在 $( \boldsymbol { x } _ { k } , \boldsymbol { y } _ { k } )$ 上的均方误差为

这里的 $1 / 2$ 是为了后续求导的便利.

$$
E _ { k } = \frac { 1 } { 2 } \sum _ { j = 1 } ^ { l } ( \hat { y } _ { j } ^ { k } - y _ { j } ^ { k } ) ^ { 2 } \ .\tag{5.4}
$$

图 5.7 的网络中有 $\left( d + l + 1 \right) q + l$ 个参数需确定：输入层到隐层的 $d \times q$ 个权值、隐层到输出层的 $q \times l$ 个权值、 $q$ 个隐层神经元的阈值、l个输出层神经元的阈值.BP是一个迭代学习算法，在迭代的每一轮中采用广义的感知机学习规则对参数进行更新估计，即与式(5.1)类似，任意参数υ的更新估计式为

$$
\upsilon  \upsilon + \Delta \upsilon \ .\tag{5.5}
$$

下面我们以图5.7中隐层到输出层的连接权 $w _ { h j }$ 为例来进行推导.

梯度下降参见附录 B.4.

梯度下降参见附录 B.4.

BP算法基于梯度下降(gradient descent)策略，以目标的负梯度方向对参数进行调整.对式(5.4)的误差 $E _ { k }$ 给定学习率 $\eta ,$ 有

$$
\Delta w _ { h j } = - \eta \frac { \partial E _ { k } } { \partial w _ { h j } } \ .\tag{5.6}
$$

---

## 第 119 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta w _ { h j } = \eta g _ { j } b _ { h } ~ .\tag{5.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle g _ { j } = - \frac { \partial E _ { k } } { \partial \hat { y } _ { j } ^ { k } } \cdot \frac { \partial \hat { y } _ { j } ^ { k } } { \partial \beta _ { j } } } \\
 { \displaystyle \quad = - ( \hat { y } _ { j } ^ { k } - y _ { j } ^ { k } ) f ^ { \prime } ( \beta _ { j } - \theta _ { j } ) } \\
 { \displaystyle = \hat { y } _ { j } ^ { k } ( 1 - \hat { y } _ { j } ^ { k } ) ( y _ { j } ^ { k } - \hat { y } _ { j } ^ { k } ) ~ . } \end{array}\tag{5.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial \beta _ { j } } { \partial w _ { h j } } = b _ { h } .\tag{5.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle e _ { h } = - \frac { \partial E _ { k } } { \partial b _ { h } } \cdot \frac { \partial b _ { h } } { \partial \alpha _ { h } } } \\
 { \displaystyle \quad = - \sum _ { j = 1 } ^ { l } \frac { \partial E _ { k } } { \partial \beta _ { j } } \cdot \frac { \partial \beta _ { j } } { \partial b _ { h } } f ^ { \prime } ( \alpha _ { h } - \gamma _ { h } ) } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta \gamma _ { h } = - \eta e _ { h } \ ,\tag{5.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\frac { \partial E _ { k } } { \partial w _ { h j } } = \frac { \partial E _ { k } } { \partial \hat { y } _ { j } ^ { k } } \cdot \frac { \partial \hat { y } _ { j } ^ { k } } { \partial \beta _ { j } } \cdot \frac { \partial \beta _ { j } } { \partial w _ { h j } } \ .\tag{5.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta \theta _ { j } = - \eta g _ { j } ~ ,\tag{5.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta v _ { i h } = \eta e _ { h } x _ { i } \ ,\tag{5.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ^ { \prime } \left( x \right) = f \left( x \right) \left( 1 - f \left( x \right) \right) \ ,\tag{5.9}
$$

注意到 $w _ { h j }$ 先影响到第 $j$ 个输出层神经元的输入值 $\beta _ { j }$ ，再影响到其输出值 $\hat { y } _ { j } ^ { k }$ 然后影响到 $E _ { k } ,$ 有

这就是“链式法则”.

$$
\frac { \partial E _ { k } } { \partial w _ { h j } } = \frac { \partial E _ { k } } { \partial \hat { y } _ { j } ^ { k } } \cdot \frac { \partial \hat { y } _ { j } ^ { k } } { \partial \beta _ { j } } \cdot \frac { \partial \beta _ { j } } { \partial w _ { h j } } \ .\tag{5.7}
$$

根据 $\beta _ { j }$ 的定义，显然有

$$
\frac { \partial \beta _ { j } } { \partial w _ { h j } } = b _ { h } .\tag{5.8}
$$

图 5.2 中的 Sigmoid 函数有一个很好的性质：

$$
f ^ { \prime } \left( x \right) = f \left( x \right) \left( 1 - f \left( x \right) \right) \ ,\tag{5.9}
$$

于是根据式(5.4)和(5.

\tag{5.9}
$$

于是根据式(5.4)和(5.3)，有

$$
\begin{array} { l } { \displaystyle g _ { j } = - \frac { \partial E _ { k } } { \partial \hat { y } _ { j } ^ { k } } \cdot \frac { \partial \hat { y } _ { j } ^ { k } } { \partial \beta _ { j } } } \\
 { \displaystyle \quad = - ( \hat { y } _ { j } ^ { k } - y _ { j } ^ { k } ) f ^ { \prime } ( \beta _ { j } - \theta _ { j } ) } \\
 { \displaystyle = \hat { y } _ { j } ^ { k } ( 1 - \hat { y } _ { j } ^ { k } ) ( y _ { j } ^ { k } - \hat { y } _ { j } ^ { k } ) ~ . }

} \end{array}\tag{5.10}
$$

将式(5.10)和(5.8)代入式(5.7)，再代入式(5.6)，就得到了BP算法中关于$w _ { h j }$ 的更新公式

$$
\Delta w _ { h j } = \eta g _ { j } b _ { h } ~ .\tag{5.11}
$$

类似可得

$$
\Delta \theta _ { j } = - \eta g _ { j } ~ ,\tag{5.12}
$$

$$
\Delta v _ { i h } = \eta e _ { h } x _ { i } \ ,\tag{5.13}
$$

$$
\Delta \gamma _ { h } = - \eta e _ { h } \ ,\tag{5.14}
$$

式(5.13)和(5.14)中

$$
\begin{array} { l } { \displaystyle e _ { h } = - \frac { \partial E _ { k } } { \partial b _ { h } } \cdot \frac { \partial b _ { h } } { \partial \alpha _ { h } } } \\
 { \displaystyle \quad = - \sum _ { j = 1 } ^ { l } \frac { \partial E _ { k } } { \partial \beta _ { j } } \cdot \frac { \partial \beta _ { j } } { \partial b _ { h } } f ^ { \prime } ( \alpha _ { h } - \gamma _ { h } ) } \end{array}
$$

---

## 第 120 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E = \frac { 1 } { m } \sum _ { k = 1 } ^ { m } E _ { k } \ ,\tag{5.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle = \sum _ { j = 1 } ^ { l } w _ { h j } g _ { j } f ^ { \prime } ( \alpha _ { h } - \gamma _ { h } ) } } \\
 { { \displaystyle = b _ { h } ( 1 - b _ { h } ) \sum _ { j = 1 } ^ { l } w _ { h j } g _ { j } ~ . } } \end{array}\tag{5.15}
$$

$$
\begin{array} { l } { { \displaystyle = \sum _ { j = 1 } ^ { l } w _ { h j } g _ { j } f ^ { \prime } ( \alpha _ { h } - \gamma _ { h } ) } } \\
 { { \displaystyle = b _ { h } ( 1 - b _ { h } ) \sum _ { j = 1 } ^ { l } w _ { h j } g _ { j } ~ . } } \end{array}\tag{5.15}
$$

常设置为 η = 0.1.

学习率 $\eta \in ( 0 , 1 )$ 控制着算法每一轮迭代中的更新步长，若太大则容易振荡，太小则收敛速度又会过慢.有时为了做精细调节，可令式(5.11)与(5.12)使用 $\eta _ { 1 }$ ，式(5.13) 与(5.14) 使用 $\eta _ { 2 } ,$ 两者未必相等.

图5.8给出了BP算法的工作流程.对每个训练样例，BP算法执行以下操作：先将输入示例提供给输入层神经元，然后逐层将信号前传，直到产生输出层的结果;然后计算输出层的误差(第4-5行)，再将误差逆向传播至隐层神经元(第6行)，最后根据隐层神经元的误差来对连接权和阈值进行调整(第7行)该迭代过程循环进行，直到达到某些停止条件为止，例如训练误差已达到一个很小的值.图5.9给出了在2个属性、5个样本的西瓜数据上，随着训练轮数的增加，网络参数和分类边界的变化情况.

停止条件与缓解 BP 过拟合的策略有关.

停止条件与缓解 BP 过拟合的策略有关.



需注意的是，BP算法的目标是要最小化训练集D上的累积误差

$$
E = \frac { 1 } { m } \sum _ { k = 1 } ^ { m } E _ { k } \ ,\tag{5.16}
$$

但我们上面介绍的“标准BP算法”每次仅针对一个训练样例更新连接权和阈值，也就是说，图5.8中算法的更新规则是基于单个的 $E _ { k }$ 推导而得．如果类似地推导出基于累积误差最小化的更新规则，就得到了累积误差逆传播(accumulated error backpropagation) 算法.

累积 BP 算法与标准 BP 算法都很常用．一般来说，标准BP算法每次更新只针对单个样例，参数更新得非常频繁，而且对不同样例进行更新的效果可能出现“抵消”现象.因此，为了达到同样的累积误差极小点，标准BP算法往往需进行更多次数的迭代.累积BP算法直接针对累积误差最小化，它在读取整个训练集D一遍后才对参数进行更新，其参数更新的频率低得多．但在很多任务中，累积误差下降到一定程度之后，进一步下降会非常缓慢，这时标准BP往往会更快获得较好的解，尤其是在训练集D非常大时更明显.

---

## 第 121 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 第5 章 神经网络

[Source visual] 机器学习 周志华.pdf: (c) 第 100 轮 图5.9 在2个属性、5个样本的西瓜数据上，BP网络参数更新和分类边界的变化情况
Context: 531215cbddef434d834406bb177d0bef4a581b1.jpg) (a) 第 25 轮 (b) 第 50 轮 (c) 第 100 轮 图5.9 在2个属性、5个样本的西瓜数据上，BP网络参数更新和分类边界的变化情况 读取训练集一遍称为进行了“一轮”(one round,亦称 one epoch)学习. 标准 BP 算法和累积 BP算法的区别类似于随机梯度下降(stochastic gradientdescent，简称 SGD)与标准梯度下降之间的区别.

[Source visual] 机器学习 周志华.pdf: (a) 第 25 轮
Context: _4934dd930267c9b28cc5cde3af6e2380b05e10e3a5a73f3c6ab1dad9301d07e2.jpg) (a) 第 25 轮 (b) 第 50 轮 (c) 第 100 轮 图5.9 在2个属性、5个样本的西瓜数据上，BP网络参数更

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 得多．但在很多任务中，累积误差下降到一定程度之后，进一步下降会非常缓慢，这时标准BP往往会更快获得较好的解，尤其是在训练集D非常大时更明显. (a) 第 25 轮 (b) 第 50 轮 ![](images/part01_59a6cec27b74bb0cebd50f51ae

[Source visual] 机器学习 周志华.pdf: (b) 第 50 轮
Context: cdaface039a326d17dd0e5636425b26d7d343e83f2f4d04295c5.jpg) (a) 第 25 轮 (b) 第 50 轮 (c) 第 100 轮 图5.9 在2个属性、5个样本的西瓜数据上，BP网络参数更新和分类边界的变化情况 读取训练集一遍称为进行了“一轮”(one round,亦称 one epoch)学习. 标准 BP 算法和累积 BP算法的区别类似于随机梯度下降(stochastic gra

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 现象.因此，为了达到同样的累积误差极小点，标准BP算法往往需进行更多次数的迭代.累积BP算法直接针对累积误差最小化，它在读取整个训练集D一遍后才对参数进行更新，其参数更新的频率低得多．但在很多任务中，累积误差下降到一定程度之后，进一步下降会非常缓慢，这时标准BP往往会更快获得较好的解，尤其是在训练集D非常大时更明显. (a) 第 25 轮 ![](images/part01_b4d35ba0ef5bce33dbe4263a5c2e2c707852553

[图像描述] part01_4934dd930267c9b28cc5cde3af6e2380b05e10e3a5a73f3c6ab1dad9301d07e2.jpg

一个带权重的有向二部图：左右各三个圆形节点，左侧上方标「好」、下方标「脐部」，右侧上方标「不好」、下方标「根蒂」；节点之间有多条交叉箭头连线，旁边标注 -0.11、0.63、-0.66、0.35、-0.34、0.26 等小数权重。

[图像描述] part01_a7c664ce2d43a520e1df4bc17531215cbddef434d834406bb177d0bef4a581b1.jpg

一个带权重的有向二部图：左侧圆形节点上方标「好」、下方标「脐部」，右侧标「不好」与「根蒂」，节点间以交叉箭头相连，旁边标注 -0.53、3.30、-2.27、-1.50、1.36、0.56、2.77、-2.80、1.72、-2.60 等数值。

[图像描述] part01_eab67bbd9a61cdaface039a326d17dd0e5636425b26d7d343e83f2f4d04295c5.jpg

带权重的有向二部图：左侧节点标「好」与「脐部」，右侧标「不好」与「根蒂」，共六个圆形节点由交叉箭头连接，连线旁标注 -0.49、2.00、-0.96、-1.56、1.30、0.51、1.65、-2.02、-0.53、-1.68、-1.40、1.11 等数值。

[Hornik et al., 1989] 证明，只需一个包含足够多神经元的隐层，多层前馈网络就能以任意精度逼近任意复杂度的连续函数．

标准 BP 算法和累积 BP算法的区别类似于随机梯度下降(stochastic gradientdescent，简称 SGD)与标准梯度下降之间的区别.

[Hornik et al., 1989] 证明，只需一个包含足够多神经元的隐层，多层前馈网络就能以任意精度逼近任意复杂度的连续函数．然而，如何设置隐层神经元的个数仍是个未决问题，实际应用中通常靠“试错法”(trial-by-error)调整.

引入正则化策略的神经网络与第 6 章的 SVM 已非常相似.

引入正则化策略的神经网络与第 6 章的 SVM 已非常相似.

正是由于其强大的表示能力，BP神经网络经常遭遇过拟合，其训练误差持续降低，但测试误差却可能上升.有两种策略常用来缓解BP网络的过拟合.第一种策略是“早停”(early stopping):将数据分成训练集和验证集，训练集用来计算梯度、更新连接权和阈值，验证集用来估计误差，若训练集误差降低但验证集误差升高，则停止训练，同时返回具有最小验证集误差的连接权和阈值.第二种策略是“正则化”(regularization) [Barron, 1991; Girosi et al., 1995]，其基本思想是在误差目标函数中增加一个用于描述网络复杂度的部分，例如连接

---

## 第 122 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\forall ~ ( \pmb { w } ; \pmb { \theta } ) \in \{ ( \pmb { w } ; \pmb { \theta } ) ~ | ~ \| ( \pmb { w } ; \pmb { \theta } ) - ( \pmb { w } ^ { * } ; \pmb { \theta } ^ { * } ) \| \leqslant \epsilon \} ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E = \lambda \frac { 1 } { m } \sum _ { k = 1 } ^ { m } E _ { k } + ( 1 - \lambda ) \sum _ { i } w _ { i } ^ { 2 } \ ,\tag{5.17}
$$

增加连接权与阈值平方和这一项后，训练过程将会偏好比较小的连接权和阈值，使网络输出更加“光滑”，从而对过拟合有所缓解.

权与阈值的平方和.仍令 $E _ { k }$ 表示第k个训练样例上的误差， $w _ { i }$ 表示连接权和阈值，则误差目标函数(5.16) 改变为

$$
E = \lambda \frac { 1 } { m } \sum _ { k = 1 } ^ { m } E _ { k } + ( 1 - \lambda ) \sum _ { i } w _ { i } ^ { 2 } \ ,\tag{5.17}
$$

其中 $\lambda \in ( 0 , 1 )$ 用于对经验误差与网络复杂度这两项进行折中，常通过交叉验证法来估计.

5.4 全局最小与局部极小

若用E表示神经网络在训练集上的误差，则它显然是关于连接权ω和阈值θ的函数．此时，神经网络的训练过程可看作一个参数寻优过程，即在参数空间中，寻找一组最优参数使得E最小.

这里的讨论对其他机器学习模型同样适用.

这里的讨论对其他机器学习模型同样适用.

我们常会谈到两种“最优”：“局部极小”(local minimum)和“全局最小”(global minimum). 对 $\ b { w } ^ { * }$ 和 $\theta ^ { * }$ ，若存在 $\epsilon > 0$ 使得

$$
\forall ~ ( \pmb { w } ; \pmb { \theta } ) \in \{ ( \pmb { w } ; \pmb { \theta } ) ~ | ~ \| ( \pmb { w } ; \pmb { \theta } ) - ( \pmb { w } ^ { * } ; \pmb { \theta } ^ { * } ) \| \leqslant \epsilon \} ~ ,
$$

都有 $E ( \pmb { w } ; \theta ) \geqslant E ( \pmb { w } ^ { * } ; \theta ^ { * } )$ 成立，则 $( w ^ { \ast } ; \theta ^ { \ast } )$ 为局部极小解;若对参数空间中的任意 $( { \pmb w } ; { \theta } )$ 都有 $E ( \pmb { w } ; \theta ) \geqslant E ( \pmb { w } ^ { * } , \theta ^ { * } )$ ，则 $( w ^ { * } ; \theta ^ { * } )$ 为全局最小解.

\theta ^ { * } )$ ，则 $( w ^ { * } ; \theta ^ { * } )$ 为全局最小解.直观地看，局部极小解是参数空间中的某个点，其邻域点的误差函数值均不小于该点的函数值;全局最小解则是指参数空间中所有点的误差函数值均不小于该点的误差函数值.两者对应的 $E ( w ^ { * } ; \theta ^ { * } )$ 分别称为误差函数的局部极小值和全局最小值

显然，参数空间内梯度为零的点，只要其误差函数值小于邻点的误差函数值，就是局部极小点；可能存在多个局部极小值，但却只会有一个全局最小值.也就是说，“全局最小”一定是“局部极小”，反之则不成立.例如，图5.10中有两个局部极小，但只有其中之一是全局最小．显然,我们在参数寻优过程中是希望找到全局最小.

感知机更新规则式 (5.1)和 BP 更新规则式 (5.11)-(5.14) 都是基于梯度下降.

感知机更新规则式 (5.1)和 BP 更新规则式 (5.11)-(5.14) 都是基于梯度下降.

基于梯度的搜索是使用最为广泛的参数寻优方法.在此类方法中，我们从某些初始解出发，迭代寻找最优参数值.每次迭代中，我们先计算误差函数在当前点的梯度，然后根据梯度确定搜索方向.例如，由于负梯度方向是函数值下降最快的方向，因此梯度下降法就是沿着负梯度方向搜索最优解．若误差函数在当前点的梯度为零，则已达到局部极小，更新量将为零，这意味着参数的迭代更新将在此停止.显然，如果误差函数仅有一个局部极小，那么此时找到的局部极小就是全局最小；然而，如果误差函数具有多个局部极小，则不能保证找到的解是全局最小．对后一种情形，我们称参数寻优陷入了局部极小，这显然不是我们所希望的.

---

## 第 123 页

[Source visual] 机器学习 周志华.pdf: 图 5.10 全局最小与局部极小
Context: 第 5章 神经网络

在现实任务中，人们常采用以下策略来试图“跳出”局部极小，从而进一步接近全局最小：

● 以多组不同参数值初始化多个神经网络，按标准方法训练后，取其中误差最小的解作为最终参数．这相当于从多个不同的初始点开始搜索，这样就可能陷入不同的局部极小，从中进行选择有可能获得更接近全局最小的结果.

但是也会造成“跳出”全局最小.

● 使用“模拟退火”(simulated annealing) 技术 [Aarts and Korst, 1989].模拟退火在每一步都以一定的概率接受比当前解更差的结果，从而有助于“跳出”局部极小．在每步迭代过程中，接受“次优解”的概率要随着时间的推移而逐渐降低，从而保证算法稳定.

● 使用随机梯度下降．与标准梯度下降法精确计算梯度不同，随机梯度下降法在计算梯度时加入了随机因素．于是，即便陷入局部极小点，它计算出的梯度仍可能不为零，这样就有机会跳出局部极小继续搜索.

此外,遗传算法(genetic algorithms) [Goldberg, 1989] 也常用来训练神经网络以更好地逼近全局最小.需注意的是，上述用于跳出局部极小的技术大多是启发式，理论上尚缺乏保障.

---

## 第 124 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\rho ( \pmb { x } , \pmb { c } _ { i } ) = e ^ { - \beta _ { i } \| \pmb { x } - \pmb { c } _ { i } \| ^ { 2 } } \ .\tag{5.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\varphi ( { \pmb x } ) \dot { = } \sum _ { i = 1 } ^ { q } w _ { i } \rho ( { \pmb x } , { \pmb c } _ { i } ) ,\tag{5.18}
$$

5.5 其他常见神经网络

神经网络模型、算法繁多，本节不能详尽描述，只对特别常见的几种网络稍作简介.

5.5.1 RBF网络

理论上来说可使用多个隐层，但常见的 RBF设置是单隐层.

RBF(Radial Basis Function,径向基函数)网络 [Broomhead and Lowe,1988]是一种单隐层前馈神经网络，它使用径向基函数作为隐层神经元激活函数，而输出层则是对隐层神经元输出的线性组合.假定输入为d维向量 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { x } } } ,$ 输出为实值，则RBF网络可表示为

$$
\varphi ( { \pmb x } ) \dot { = } \sum _ { i = 1 } ^ { q } w _ { i } \rho ( { \pmb x } , { \pmb c } _ { i } ) ,\tag{5.18}
$$

其中q为隐层神经元个数， $\pmb { c } _ { i }$ 和 $w _ { i }$ 分别是第i个隐层神经元所对应的中心和权重， $\rho ( \pmb { x } ,

\pmb { c } _ { i } )$ 是径向基函数，这是某种沿径向对称的标量函数，通常定义为样本x到数据中心 $\mathbf { c } _ { i }$ 之间欧氏距离的单调函数．常用的高斯径向基函数形如

$$
\rho ( \pmb { x } , \pmb { c } _ { i } ) = e ^ { - \beta _ { i } \| \pmb { x } - \pmb { c } _ { i } \| ^ { 2 } } \ .\tag{5.19}
$$

[Park and Sandberg, 1991] 证明，具有足够多隐层神经元的 RBF 网络能以任意精度逼近任意连续函数.

1991] 证明，具有足够多隐层神经元的 RBF 网络能以任意精度逼近任意连续函数.

通常采用两步过程来训练RBF网络：第一步，确定神经元中心 $^ { c _ { i } , }$ 常用的方式包括随机采样、聚类等；第二步，利用BP算法等来确定参数 $w _ { i }$ 和 $\beta _ { i }$

5.5.2 ART网络

竞争型学习(competitive learning)是神经网络中一种常用的无监督学习策略，在使用该策略时，网络的输出神经元相互竞争，每一时刻仅有一个竞争获胜的神经元被激活，其他神经元的状态被抑制.这种机制亦称“胜者通吃”(winner-take-all)原则.

ART(Adaptive Resonance Theory, 自适应谐振理论)网络 [Carpenter andGrossberg，1987]是竞争型学习的重要代表.该网络由比较层、识别层、识别阈值和重置模块构成．其中，比较层负责接收输入样本，并将其传递给识别层神经元.识别层每个神经元对应一个模式类，神经元数目可在训练过程中动态增长以增加新的模式类.

模式类可认为是某类别的“子类”.

在接收到比较层的输入信号后，识别层神经元之间相互竞争以产生获胜神

---

## 第 125 页

这就是“胜者通吃”原则的体现.

经元. 竞争的最简单方式是，计算输入向量与每个识别层神经元所对应的模式类的代表向量之间的距离，距离最小者胜.获胜神经元将向其他识别层神经元发送信号，抑制其激活.若输入向量与获胜神经元所对应的代表向量之间的相似度大于识别阈值，则当前输入样本将被归为该代表向量所属类别，同时，网络连接权将会更新，使得以后在接收到相似输入样本时该模式类会计算出更大的相似度，从而使该获胜神经元有更大可能获胜；若相似度不大于识别阈值，则重置模块将在识别层增设一个新的神经元，其代表向量就设置为当前输入向量.

显然，识别阈值对ART网络的性能有重要影响．当识别阈值较高时，输入样本将会被分成比较多、比较精细的模式类，而如果识别阈值较低，则会产生比较少、比较粗略的模式类.

增量学习是指在学得模型后，再接收到训练样例时，仅需根据新样例对模型进行更新，不必重新训练整个模型，并且先前学得的有效信息不会被“冲掉”；在线学习是指每获得一个新样本就进行一次模型更新.显然，在线学习是增量学习的特例，而增量学习可视为“批模式”(batch-mode)的在线学习.

ART比较好地缓解了竞争型学习中的“可塑性-稳定性窘境”(stability-plasticity dilemma)，可塑性是指神经网络要有学习新知识的能力，而稳定性则是指神经网络在学习新知识时要保持对旧知识的记忆.这就使得ART网络具有一个很重要的优点:可进行增量学习(incremental learning)或在线学习(onlinelearning).

早期的 ART 网络只能处理布尔型输入数据，此后 ART 发展成了一个算法族，包括能处理实值输入的 ART2 网络、结合模糊处理的 FuzzyART 网络，以及可进行监督学习的 ARTMAP 网络等.

5.5.3 SOM网络

亦称“自组织特征映射”(Self-Organizing Fea-ture Map)、Kohonen 网络.

SOM(Self-Organizing Map，自组织映射)网络[Kohonen, 1982] 是一种竞争学习型的无监督神经网络，它能将高维输入数据映射到低维空间(通常为二维)，同时保持输入数据在高维空间的拓扑结构，即将高维空间中相似的样本点映射到网络输出层中的邻近神经元.

如图5.11所示，SOM网络中的输出层神经元以矩阵方式排列在二维空间中，每个神经元都拥有一个权向量，网络在接收输入向量后，将会确定输出层获胜神经元，它决定了该输入向量在低维空间中的位置.SOM的训练目标就是为每个输出层神经元找到合适的权向量，以达到保持拓扑结构的目的

SOM的训练过程很简单：在接收到一个训练样本后，每个输出层神经元会计算该样本与自身携带的权向量之间的距离，距离最近的神经元成为竞争获胜者，称为最佳匹配单元(best matching unit). 然后，最佳匹配单元及其邻近神经元的权向量将被调整，以使得这些权向量与当前输入样本的距离缩小．这个过程不断迭代，直至收敛

---

## 第 126 页

[Source visual] 机器学习 周志华.pdf: (b) 增加一个隐层结点
Context: 希望能在训练过程中找到最符合数据特点的网络结构. 级联相关(Cascade-Correlation)网络 [Fahlman and Lebiere, 1990]是结构自适应网络的重要代表. 5.5.2 节介绍的 ART 网络由于隐层神经元数目可在训练过程中增长，因此也是一种结构自适应神经网络. (a) 初始状态 (b) 增加一个隐层结点 (c) 增加第二个隐层结点 图5.12 级联相关网络的训练过程.新的隐结点加入时，红色连接权通过最大化新结点的输出与网络误差之间的相关性来进行训练.

[Source visual] 机器学习 周志华.pdf: 图 5.11 SOM 网络结构
Context: 109 5.5.4 级联相关网络

[Source visual] 机器学习 周志华.pdf: (a) 初始状态
Context: 5.5.2 节介绍的 ART 网络由于隐层神经元数目可在训练过程中增长，因此也是一种结构自适应神经网络.

[Source visual] 机器学习 周志华.pdf: (c) 增加第二个隐层结点 图5.12 级联相关网络的训练过程.新的隐结点加入时，红色连接权通过最大化新结点的输出与网络误差之间的相关性来进行训练.

Context: 级联相关网络有两个主要成分：“级联”和“相关”．级联是指建立层次连接的层级结构．在开始训练时，网络只有输入层和输出层，处于最小拓扑结构；随着训练的进行，如图5.12所示，新的隐层神经元逐渐加入，从而创建起层级结构．当新的隐层神经元加入时，其输入端连接权值是冻结固定的.相关是指通过最大化新神经元的输出与网络误差之间的相关性(correlation)来训练相关的参数.

级联相关网络有两个主要成分：“级联”和“相关”．级联是指建立层次连接的层级结构．在开始训练时，网络只有输入层和输出层，处于最小拓扑

图 5.11 SOM 网络结构

5.5.4 级联相关网络

结构自适应神经网络亦称“构造性”(construc-tive)神经网络.

一般的神经网络模型通常假定网络结构是事先固定的，训练的目的是利用训练样本来确定合适的连接权、阈值等参数.与此不同，结构自适应网络则将网络结构也当作学习的目标之一，并希望能在训练过程中找到最符合数据特点的网络结构. 级联相关(Cascade-Correlation)网络 [Fahlman and Lebiere, 1990]是结构自适应网络的重要代表.

5.5.2 节介绍的 ART 网络由于隐层神经元数目可在训练过程中增长，因此也是一种结构自适应神经网络.

(a) 初始状态

(b) 增加一个隐层结点

(c) 增加第二个隐层结点
图5.12 级联相关网络的训练过程.新的隐结点加入时，红色连接权通过最大化新结点的输出与网络误差之间的相关性来进行训练.

级联相关网络有两个主要成分：“级联”和“相关”．级联是指建立层次连接的层级结构．在开始训练时，网络只有输入层和输出层，处于最小拓扑结构；随着训练的进行，如图5.12所示，新的隐层神经元逐渐加入，从而创建起层级结构．当新的隐层神经元加入时，其输入端连接权值是冻结固定的.相关是指通过最大化新神经元的输出与网络误差之间的相关性(correlation)来训练相关的参数.

与一般的前馈神经网络相比，级联相关网络无需设置网络层数、隐层神经元数目，且训练速度较快，但其在数据较小时易陷入过拟合.

---

## 第 127 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
E ( s ) = - \sum _ { i = 1 } ^ { n - 1 } \sum _ { j = i + 1 } ^ { n } w _ { i j } s _ { i } s _ { j } - \sum _ { i = 1 } ^ { n } \theta _ { i } s _ { i } .\tag{5.20}
$$

[Source visual] 机器学习 周志华.pdf: 图 5.13 Elman 网络结构
Context: Elman 网络[Elman, 1990] 是最常用的递归神经网络之一， 其结构如图 5.13所示，它的结构与多层前馈网络很相似，但隐层神经元的输出被反馈回来，与下一时刻输入层神经元提供的信号一起，作为隐层神经元在下一时刻的输入.隐层神经元通常采用 Sigmoid激活函数，而网络的训练则常通过推广的BP算法进行 [Pineda, 1987]. 5.5.6 Boltzmann机

5.5.5 Elman网络

Boltzmann 分布亦称“平衡态”(equilibrium)或“平稳分布”(station-ary distribution).

与前馈神经网络不同，“递归神经网络”(recurrent neural networks)允许网络中出现环形结构，从而可让一些神经元的输出反馈回来作为输入信号.这样的结构与信息反馈过程，使得网络在t时刻的输出状态不仅与t时刻的输入有关，还与t-1时刻的网络状态有关，从而能处理与时间有关的动态变化.

Elman 网络[Elman, 1990] 是最常用的递归神经网络之一， 其结构如图 5.13所示，它的结构与多层前馈网络很相似，但隐层神经元的输出被反馈回来，与下一时刻输入层神经元提供的信号一起，作为隐层神经元在下一时刻的输入.隐层神经元通常采用 Sigmoid激活函数，而网络的训练则常通过推广的BP算法进行 [Pineda, 1987].

图 5.13 Elman 网络结构

5.5.6 Boltzmann机

从图5.14(a)可看出，Boltzmann 机是一种递归神经网络.

神经网络中有一类模型是为网络状态定义一个“能量”(energy)，能量最小化时网络达到理想状态，而网络的训练就是在最小化这个能量函数.Boltzmann 机 [Ackley et al., 1985] 就是一种“基于能量的模型”(energy-basedmodel)，常见结构如图 5.14(a)所示，其神经元分为两层:显层与隐层. 显层用于表示数据的输入与输出，隐层则被理解为数据的内在表达. Boltzmann机中的神经元都是布尔型的，即只能取0、1两种状态，状态1表示激活，状态0表示抑制.

Boltzmann机中的神经元都是布尔型的，即只能取0、1两种状态，状态1表示激活，状态0表示抑制. 令向量 $s \in \{ 0 , 1 \} ^ { n }$ 表示n个神经元的状态， $w _ { i j }$ 表示神经元i与j之间的连接权， $\theta _ { i }$ 表示神经元 i 的阈值，则状态向量 s所对应的 Boltzmann机能量定义为

$$
E ( s ) = - \sum _ { i = 1 } ^ { n - 1 } \sum _ { j = i + 1 } ^ { n } w _ { i j } s _ { i } s _ { j } - \sum _ { i = 1 } ^ { n } \theta _ { i } s _ { i } .\tag{5.20}
$$

若网络中的神经元以任意不依赖于输入值的顺序进行更新，则网络最终将达到Boltzmann分布，此时状态向量s出现的概率将仅由其能量与所有可能状

亦称“recursive neural networks".

---

## 第 128 页

[Source visual] 机器学习 周志华.pdf: (b) 受限Boltzmann机 图 5.14 Boltzmann 机与受限 Boltzmann 机
Context: 态向量的能量确定：

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Delta w = \eta \left( v \pmb { h } ^ { \top } - { v } ^ { \prime } { h } ^ { \prime \top } \right) \ .\tag{5.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \boldsymbol { h } | \boldsymbol { v } ) = \prod _ { j = 1 } ^ { q } P ( h _ { j } \mid \boldsymbol { v } ) \mathrm { ~ . ~ }\tag{5.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \pmb { s } ) = \frac { e ^ { - E ( \pmb { s } ) } } { \sum _ { t } e ^ { - E ( t ) } } ~ .\tag{5.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( v | h ) = \prod _ { i = 1 } ^ { d } P ( v _ { i } \mid h ) \ ,\tag{5.22}
$$

[Source visual] 机器学习 周志华.pdf: (a) Boltzmann机
Context: 亦称“recursive neural networks".

(a) Boltzmann机

(b) 受限Boltzmann机
图 5.14 Boltzmann 机与受限 Boltzmann 机

态向量的能量确定：

$$
P ( \pmb { s } ) = \frac { e ^ { - E ( \pmb { s } ) } } { \sum _ { t } e ^ { - E ( t ) } } ~ .\tag{5.21}
$$

Boltzmann机的训练过程就是将每个训练样本视为一个状态向量，使其出现的概率尽可能大. 标准的Boltzmann机是一个全连接图，训练网络的复杂度很高，这使其难以用于解决现实任务.现实中常采用受限 Boltzmann机(Restricted Boltzmann Machine, 简称 RBM). 如图 5.14(b) 所示， 受限 Boltz-mann机仅保留显层与隐层之间的连接，从而将Boltzmann机结构由完全图简化为二部图.

受限 Boltzmann 机常用“对比散度”(Contrastive Divergence，简称CD)算法[Hinton, 2010]来进行训练.

受限 Boltzmann 机常用“对比散度”(Contrastive Divergence，简称CD)算法[Hinton, 2010]来进行训练. 假定网络中有d 个显层神经元和 $q$ 个隐层神经元，令 $\pmb { v }$ 和h分别表示显层与隐层的状态向量，则由于同一层内不存在连接，有

$$
P ( v | h ) = \prod _ { i = 1 } ^ { d } P ( v _ { i } \mid h ) \ ,\tag{5.22}
$$

$$
P ( \boldsymbol { h } | \boldsymbol { v } ) = \prod _ { j = 1 } ^ { q } P ( h _ { j } \mid \boldsymbol { v } ) \mathrm { ~ .

~ }\tag{5.23}
$$

CD算法对每个训练样本v，先根据式(5.23)计算出隐层神经元状态的概率分布， ${ \pmb v } ,$ 然后根据这个概率分布采样得到 $\begin{array} { r } { \pmb { h } ; } \end{array}$ 此后，类似地根据式(5.22)从 $^ { h }$ 产生 $\pmb { v } ^ { \prime }$ ，再从 $\pmb { v } ^ { \prime }$ 产生 $h ^ { \prime } ;$ 连接权的更新公式为

阈值的更新公式可类似获得.

$$
\Delta w = \eta \left( v \pmb { h } ^ { \top } - { v } ^ { \prime } { h } ^ { \prime \top } \right) \ .\tag{5.24}
$$

---

## 第 129 页

5.6 深度学习

理论上来说，参数越多的模型复杂度越高、“容量”(capacity)越大，这意味着它能完成更复杂的学习任务.但一般情形下，复杂模型的训练效率低，易陷入过拟合，因此难以受到人们青睐．而随着云计算、大数据时代的到来，计算能力的大幅提高可缓解训练低效性，训练数据的大幅增加则可降低过拟合风险因此，以“深度学习”(deeplearning)为代表的复杂模型开始受到人们的关注.

典型的深度学习模型就是很深层的神经网络．显然，对神经网络模型，提高容量的一个简单办法是增加隐层的数目．隐层多了，相应的神经元连接权、阈值等参数就会更多．模型复杂度也可通过单纯增加隐层神经元的数目来实现.前面我们谈到过，单隐层的多层前馈网络已具有很强大的学习能力；但从增加模型复杂度的角度来看，增加隐层的数目显然比增加隐层神经元的数目更有效因为增加隐层数不仅增加了拥有激活函数的神经元数目，还增加了激活函数嵌套的层数.然而，多隐层神经网络难以直接用经典算法(例如标准BP算法)进行训练，因为误差在多隐层内逆传播时，往往会“发散”(diverge)而不能收敛到稳定状态.

无监督逐层训练(unsupervised layer-wise training)是多隐层网络训练的有效手段，其基本思想是每次训练一层隐结点，训练时将上一层隐结点的输出作为输入，而本层隐结点的输出作为下一层隐结点的输入，这称为“预训练”(pre-training)；在预训练全部完成后，再对整个网络进行“微调”(fine-tuning)训练. 例如，在深度信念网络(deep belief network,简称DBN) [Hintonet al., 2006] 中，每层都是一个受限 Boltzmann 机，即整个网络可视为若干个RBM堆叠而得．在使用无监督逐层训练时，首先训练第一层，这是关于训练样本的RBM模型，可按标准的RBM训练;然后，将第一层预训练好的隐结点视为第二层的输入结点，对第二层进行预训练;……各层预训练完成后，再利用BP算法等对整个网络进行训练.

事实上，“预训练+微调”的做法可视为将大量参数分组，对每组先找到局部看来比较好的设置，然后再基于这些局部较优的结果联合起来进行全局寻优这样就在利用了模型大量参数所提供的自由度的同时，有效地节省了训练开销.

另一种节省训练开销的策略是“权共享”(weight sharing)，即让一组神经元使用相同的连接权. 这个策略在卷积神经网络(Convolutional NeuralNetwork, 简称 CNN) [LeCun and Bengio, 1995; LeCun et al., 1998] 中发挥了重要作用． 以 CNN 进行手写数字识别任务为例 [LeCun et al., 1998]， 如图 5.15

关于学习器容量，参见第 12章.

大型深度学习模型中甚至有上百亿个参数.

这里所说的“多隐层”是指三个以上隐层；深度学习模型通常有八九层甚至更多隐层.

---

## 第 130 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( x ) = { \left\{ \begin{array} { l l } { 0 , } & { { \mathrm { i f ~ } } x < 0 , } \\
 { x , } & { { \mathrm { o t h e r w i s e } } , } \end{array} \right. }
$$

[Source visual] 机器学习 周志华.pdf: 图 5.15 卷积神经网络用于手写数字识别 [LeCun et al., 1998]
Context: 这里所说的“多隐层”是指三个以上隐层；深度学习模型通常有八九层甚至更多隐层. 近来人们在使用 CNN时常将 Sigmoid 激活函数替换为修正线性函数

图 5.15 卷积神经网络用于手写数字识别 [LeCun et al., 1998]

近来人们在使用 CNN时常将 Sigmoid 激活函数替换为修正线性函数

$$
f ( x ) = { \left\{ \begin{array} { l l } { 0 , } & { { \mathrm { i f ~ } } x < 0 , } \\
 { x , } & { { \mathrm { o t h e r w i s e } } , } \end{array} \right. }
$$

若将网络中前若干层处理都看作是在进行特征表示，只把最后一层处理看作是在进行“分类”，则分类使用的就是一个简单模型.

这样的神经元称为Re-LU(Rectified Linear Unit);此外，汇合层的操作常采用“最大”或“平均”，这更接近于集成学习中的一些操作，参见8.4节.

所示，网络输入是一个32×32的手写数字图像，输出是其识别结果，CNN复合多个“卷积层”和“采样层”对输入信号进行加工，然后在连接层实现与输出目标之间的映射.每个卷积层都包含多个特征映射(feature map),

每个卷积层都包含多个特征映射(feature map),每个特征映射是一个由多个神经元构成的“平面”，通过一种卷积滤波器提取输入的一种特征.例如，图5.15中第一个卷积层由6个特征映射构成，每个特征映射是一个28×28的神经元阵列，其中每个神经元负责从5×5的区域通过卷积滤波器提取局部特征．采样层亦称为“汇合”(pooling)层，其作用是基于局部相关性原理进行亚采样，从而在减少数据量的同时保留有用信息.例如图5.15中第一个采样层有6个14×14的特征映射，其中每个神经元与上一层中对应特征映射的2×2邻域相连，并据此计算输出.通过复合卷积层和采样层，图5.15中的CNN将原始图像映射成120维特征向量，最后通过一个由84个神经元构成的连接层和输出层连接完成识别任务.

CNN可用BP算法进行训练，但在训练中，无论是卷积层还是采样层，其每一组神经元(即图5.15中的每个“平面”)都是用相同的连接权，从而大幅减少了需要训练的参数数目.

我们可以从另一个角度来理解深度学习.无论是DBN还是CNN，其多隐层堆叠、每层对上一层的输出进行处理的机制，可看作是在对输入信号进行逐层加工，从而把初始的、与输出目标之间联系不太密切的输入表示，转化成与输出目标联系更密切的表示，使得原来仅基于最后一层输出映射难以完成的任务成为可能.换言之，通过多层处理，逐渐将初始的“低层”特征表示转化为“高层”特征表示后，用“简单模型”即可完成复杂的分类等学习任务.由此可将深度学习理解为进行“特征学习”(feature learning)或“表示学习”(representation learning).

以往在机器学习用于现实任务时，描述样本的特征通常需由人类专家来设计，这称为“特征工程”(feature engineering).众所周知，特征的好坏对泛化性能有至关重要的影响，人类专家设计出好特征也并非易事;特征学习则通过机器学习技术自身来产生好特征，这使机器学习向“全自动数据分析”又前进了一步.

---

## 第 131 页

5.7 阅读材料

[Haykin, 1998] 是很好的神经网络教科书，[Bishop, 1995] 则偏重于机器学习和模式识别. 神经网络领域的主流学术期刊有 Neural Computation、NeuralNetworks、 IEEE Transactions on Neural Networks and Learning Systems;主要国际学术会议有国际神经信息处理系统会议(NIPS)和国际神经网络联合会议(IJCNN)，区域性国际会议主要有欧洲神经网络会议(ICANN)和亚太神经网络会议(ICONIP).

M-P神经元模型使用最为广泛，但还有一些神经元模型也受到关注，如考虑了电位脉冲发放时间而不仅是累积电位的脉冲神经元(spiking neuron)模型[Gerstner and Kistler, 2002].

BP 算法由 [Werbos, 1974] 首先提出， 此后 [Rumelhart et al., 1986a,b] 重新发明. BP 算法实质是 LMS (Least Mean Square) 算法的推广.

BP 算法实质是 LMS (Least Mean Square) 算法的推广. LMS 试图使网络的输出均方误差最小化，可用于神经元激活函数可微的感知机学习；将LMS推广到由非线性可微神经元组成的多层前馈网络，就得到BP算法，因此BP算法亦称广义δ规则 [Chauvin and Rumelhart, 1995].

[MacKay，1992]在贝叶斯框架下提出了自动确定神经网络正则化参数的方法. [Gori and Tesi, 1992] 对 BP 网络的局部极小问题进行了详细讨论. [Yao,1999]综述了利用以遗传算法为代表的演化计算(evolutionary computation)技术来生成神经网络的研究工作.对BP算法的改进有大量研究，例如为了提速，可在训练过程中自适应缩小学习率，即先使用较大的学习率然后逐步缩小，更多“窍门”(trick) 可参阅 [Reed and Marks, 1998; Orr and Müller, 1998].

关于 RBF 网络训练过程可参阅 [Schwenker et al., 2001].

关于 RBF 网络训练过程可参阅 [Schwenker et al., 2001]. [Carpenter andGrossberg， 1991] 介绍了 ART 族算法. SOM 网络在聚类、高维数据可视化、图像分割等方面有广泛应用，可参阅 [Kohonen, 2001]. [Bengio et al., 2013] 综述了深度学习方面的研究进展.

神经网络是一种难解释的“黑箱模型”，但已有一些工作尝试改善神经网络的可解释性，主要途径是从神经网络中抽取易于理解的符号规则，可参阅[Tickle et al., 1998; Zhou, 2004].

2012年前的名称是IEEE Transactions on Neu-ral Networks.

近来 NIPS 更偏重于机器学习.

LMS 亦称 Widrow-Hoff规则或δ规则.

---

## 第 132 页

习题

5.1 试述将线性函数 $f ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x }$ 用作神经元激活函数的缺陷

5.2 试述使用图 5.2(b) 激活函数的神经元与对率回归的联系.

5.3 对于图 5.7 中的 $v _ { i h }$ 试推导出 BP算法中的更新公式(5.13).

5.4试述式(5.6)中学习率的取值对神经网络训练的影响.

5.5 试编程实现标准BP算法和累积BP算法，在西瓜数据集3.0上分别用这两个算法训练一个单隐层网络，并进行比较.

5.6试设计一个BP改进算法，能通过动态调整学习率显著提升收敛速度.编程实现该算法，并选择两个UCI数据集与标准BP算法进行实验比较.

5.7根据式(5.18)和(5.19)， 试构造一个能解决异或问题的单层 RBF 神经网络.

5.8 从网上下载或自己编程实现 SOM 网络，并观察其在西瓜数据集3.0α上产生的结果.

5.8 从网上下载或自己编程实现 SOM 网络，并观察其在西瓜数据集3.0α上产生的结果.

5.9\*试推导用于 Elman网络的 BP 算法.

5.10从网上下载或自己编程实现一个卷积神经网络，并在手写字符识别数据 MNIST 上进行实验测试.

西瓜数据集 3.0 见 p.84的表4.3.

UCI数据集见 http://archive.ics.uci.edu/ml/.

西瓜数据集 3.0α见 p.89的表4.5.

MNIST 数据集见http://yann.lecun.com/exdb/mnist/.

---

## 第 133 页

参考文献

Aarts, E. and J. Korst. (1989). Simulated Annealing and Boltzmann Machines: A Stochastic Approach to Combinatorial Optimization and Neural Computing. John Wiley & Sons, New York, NY.
Ackley, D. H., G. E. Hinton, and T. J. Sejnowski. (1985). "A learning algorithm for Boltzmann machines." Cognitive Science, 9(1):147-169.
Barron, A. R. (1991). "Complexity regularization with application to artificial neural networks." In Nonparametric Functional Estimation and Related Topics; NATO ASI Series Volume 335 (G. Roussas, ed.), 561–576, Kluwer, Amsterdam, The Netherlands.
Bengio, Y., A. Courville, and P. Vincent. (2013). "Representation learning: A review and new perspectives." IEEE Transactions on Pattern Analysis and Machine Intelligence, 35(8):1798–1828.
Bishop, C. M. (1995). Neural Networks for Pattern Recognition. Oxford University Press, New York, NY.
Broomhead, D. S. and D. Lowe. (1988). "Multivariate functional interpolation and adaptive networks." Complex Systems, 2(3):321–355.
Carpenter, G. A. and S. Grossberg. (1987). "A massively parallel architecture for a self-organizing neural pattern recognition machine." Computer Vision, Graphics, and Image Processing, 37(1):54–115.
Carpenter, G. A. and S. Grossberg, eds. (1991).

Computer Vision, Graphics, and Image Processing, 37(1):54–115.
Carpenter, G. A. and S. Grossberg, eds. (1991). Pattern Recognition by Self-Organizing Neural Networks. MIT Press, Cambridge, MA.
Chauvin, Y. and D. E. Rumelhart, eds. (1995). Backpropagation: Theory, Architecture, and Applications. Lawrence Erlbaum Associates, Hillsdale, NJ.
Elman, J. L. (1990). "Finding structure in time." Cognitive Science, 14(2): 179-211.
Fahlman, S. E. and C. Lebiere. (1990). "The cascade-correlation learning architecture." Technical Report CMU-CS-90-100, School of Computer Sciences, Carnergie Mellon University, Pittsburgh, PA.
Gerstner, W. and W. Kistler. (2002). Spiking Neuron Models: Single Neurons, Populations, Plasticity. Cambridge University Press, Cambridge, UK.
Girosi, F., M. Jones, and T. Poggio. (1995). "Regularization theory and neural

---

## 第 134 页

networks architectures." Neural Computation, 7(2):219–269.
Goldberg, D. E. (1989). Genetic Algorithms in Search, Optimizaiton and Machine Learning. Addison-Wesley, Boston, MA.
Gori, M. and A. Tesi. (1992). "On the problem of local minima in backpropagation."IEEE Transactions on Pattern Analysis and Machine Intelligence, 14(1):76–86.
Haykin, S. (1998). Neural Networks: A Comprehensive Foundation, 2nd edition. Prentice-Hall, Upper Saddle River, NJ.
Hinton, G. (2010). “A practical guide to training restricted Boltzmann machines." Technical Report UTML TR 2010-003, Department of Computer Science, University of Toronto.
Hinton, G., S. Osindero, and Y.-W. Teh. (2006). "A fast learning algorithm for deep belief nets."Neural Computation, 18(7):1527–1554.
Hornik, K., M. Stinchcombe, and H. White. (1989). "Multilayer feedforward networks are universal approximators." Neural Networks, 2(5):359–366.
Kohonen, T. (1982). "Self-organized formation of topologically correct feature maps."Biological Cybernetics, 43(1):59–69.
Kohonen, T. (1988). "An introduction to neural computing." Neural Networks 1(1):3-16.
Kohonen, T. (2001). Self-Organizing Maps, 3rd edition.

(1988). "An introduction to neural computing." Neural Networks 1(1):3-16.
Kohonen, T. (2001). Self-Organizing Maps, 3rd edition. Springer, Berlin.
LeCun, Y. and Y. Bengio. (1995). "Convolutional networks for images, speech, and time-series." In The Handbook of Brain Theory and Neural Networks (M. A. Arbib, ed.), MIT Press, Cambridge, MA.
LeCun, Y., L. Bottou, Y. Bengio, and P. Haffner. (1998). "Gradient-based learning applied to document recognition." Proceedings of the IEEE, 86(11): 2278-2324.
MacKay, D. J. C. (1992). "A practical Bayesian framework for backpropagation networks." Neural Computation, 4(3):448–472.
McCulloch, W. S. and W. Pitts. (1943). “A logical calculus of the ideas immanent in nervous activity." Bulletin of Mathematical Biophysics, 5(4):115– 133.
Minsky, M. and S. Papert. (1969). Perceptrons. MIT Press, Cambridge, MA.

---

## 第 135 页

Orr, G. B. and K.-R. Müller, eds. (1998). Neural Networks: Tricks of the Trade. Springer, London, UK.
Park, J. and I. W. Sandberg. (1991). "Universal approximation using radialbasis-functon networks." Neural Computation, 3(2):246–257.
Pineda, F. J. (1987). "Generalization of Back-Propagation to recurrent neural networks." Physical Review Letters, 59(19):2229–2232.
Reed, R. D. and R. J. Marks. (1998). Neural Smithing: Supervised Learning in Feedforward Artificial Neural Networks. MIT Press, Cambridge, MA.
Rumelhart, D. E., G. E. Hinton, and R. J. Williams. (1986a). "Learning internal representations by error propagation." In Parallel Distributed Processing: Explorations in the Microstructure of Cognition (D. E. Rumelhart and J. L. McClelland, eds.), volume 1, 318–362, MIT Press, Cambridge, MA.
Rumelhart, D. E., G. E. Hinton, and R. J. Williams. (1986b). "Learning representations by backpropagating errors." Nature, 323(9):318–362.
Schwenker, F., H.A. Kestler, and G. Palm. (2001). "Three learning phases for radial-basis-function networks." Neural Networks, 14(4-5):439–458.

Kestler, and G. Palm. (2001). "Three learning phases for radial-basis-function networks." Neural Networks, 14(4-5):439–458.
Tickle, A. B., R. Andrews, M. Golea, and J. Diederich. (1998). "The truth will come to light: Directions and challenges in extracting the knowledge embedded within trained artificial neural networks." IEEE Transactions on Neural Networks, 9(6):1057–1067.
Werbos, P. (1974). Beyond regression: New tools for prediction and analysis in the behavior science. Ph.D. thesis, Harvard University, Cambridge, MA.
Yao, X. (1999). "Evolving artificial neural networks." Proceedings of the IEEE, 87(9):1423–1447.
Zhou, Z.-H. (2004). "Rule extraction: Using neural networks or for neural networks?" Journal of Computer Science and Technology, 19(2):249–253.

---

## 第 136 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 二十世纪四十年代M-P神经元模型、Hebb学习律出现后，五十年代出现了以感知机、Adaline为代表的一系列成果，这是神经网络发展的第一个高潮期.不幸的是，MIT 计算机科学研究的奠基人马文·闵斯基(MarvinMinsky,

[图像描述] part01_f256bb7a5e390008e7cfd4d452076e50d25f964bb2f6c238774da31464c280b4.jpg

书籍封面照片：青绿色底，中央上下排列两个红色同心回形方形图案，上方印有「Expanded Edition」，中部书名「Perceptrons」，下方作者「Marvin Minsky」「Seymour A. Papert」，封面带黑色边框。

不幸的是，MIT 计算机科学研究的奠基人马文·闵斯基(MarvinMinsky, 1927)与 Seymour Papert 在 1969 年出版了《感知机》一书，书中指出，单层神经网络无法解决非线性问题，而多层网络的训练算法尚看不到希望．这个论断 直接使神经网络研究进入了“冰河期”，美国和苏联均停止了对神经网络研究的资助，全球该领域研究人员纷纷转行，仅剩极少数人坚持下来．哈佛大学的Paul Werbos在 1974年发明 BP算法时，正值神经网络冰河期，因此未受到应有的重视.

休息一会儿

小故事：神经网络的几起几落

闵斯基于 1969 年获图灵奖.

二十世纪四十年代M-P神经元模型、Hebb学习律出现后，五十年代出现了以感知机、Adaline为代表的一系列成果，这是神经网络发展的第一个高潮期.不幸的是，MIT 计算机科学研究的奠基人马文·闵斯基(MarvinMinsky, 1927)与 Seymour Papert 在 1969 年出版了《感知机》一书，书中指出，单层神经网络无法解决非线性问题，而多层网络的训练算法尚看不到希望．这个论断



直接使神经网络研究进入了“冰河期”，美国和苏联均停止了对神经网络研究的资助，全球该领域研究人员纷纷转行，仅剩极少数人坚持下来．哈佛大学的Paul Werbos在 1974年发明 BP算法时，正值神经网络冰河期，因此未受到应有的重视.

1983年，加州理工学院的物理学家John Hopfield利用神经网络，在旅行商问题这个NP完全问题的求解上获得当时最好结果，引起了轰动.稍后，UCSD的 David Rumelhart 与 James McClelland 领导的 PDP 小组出版了《并行分布处理：认知微结构的探索》一书，Rumelhart等人重新发明了BP算法，由于当时正处于Hopfield带来的兴奋之中，BP算法迅速走红. 这掀起了神经网络的第二次高潮.二十世纪九十年代中期，随着统计学习理论和支持向量机的兴起，神经网络学习的理论性质不够清楚、试错性强、在使用中充斥大量“窍门”(trick)的弱点更为明显，于是神经网络研究又进入低谷，NIPS会议甚至多年不接受以神经网络为主题的论文.

2010年前后，随着计算能力的迅猛提升和大数据的涌现，神经网络研究在“深度学习”的名义下又重新崛起，先是在ImageNet等若干竞赛上以大优势夺冠，此后谷歌、百度、脸书等公司纷纷投入巨资进行研发，神经网络迎来了第三次高潮.

---

## 第 137 页

[Source visual] 机器学习 周志华.pdf: 图6.1 存在多个划分超平面将两类训练样本分开
Context: 给定训练样本集 $D = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { m } , y _ { m } ) \} , y _ { i } \in \{ - 1 , + 1 \}$ ，分类学习最基本的想法就是基于训练集D在样本空间中找到一个划分超平面，将不同类别的样本分开.但能将训练样本分开的划分超平面可能有很多，如图6.1所示，我们应该努力去找到哪一个呢？ 直观上看，应该去找位于两类训练样本“正中间”的划分超平面，即图6.

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb w } ^ { \mathrm { T } } { \pmb x } + b = 0 \ ,\tag{6.1}
$$

直观上看，应该去找位于两类训练样本“正中间”的划分超平面，即图6.1中红色的那个，因为该划分超平面对训练样本局部扰动的“容忍”性最好.例如，由于训练集的局限性或噪声的因素，训练集外的样本可能比图6.1中的训练样本更接近两个类的分隔界，这将使许多划分超平面出现错误，而红色的超平面受影响最小．换言之，这个划分超平面所产生的分类结果是最鲁棒的，对未见示例的泛化能力最强.

第6章 支持向量机

6.1 间隔与支持向量

给定训练样本集 $D = \{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots , ( \pmb { x } _ { m } , y _ { m } ) \} , y _ { i } \in \{ - 1 , + 1 \}$ ，分类学习最基本的想法就是基于训练集D在样本空间中找到一个划分超平面，将不同类别的样本分开.但能将训练样本分开的划分超平面可能有很多，如图6.1所示，我们应该努力去找到哪一个呢？

图6.1 存在多个划分超平面将两类训练样本分开

直观上看，应该去找位于两类训练样本“正中间”的划分超平面，即图6.1中红色的那个，因为该划分超平面对训练样本局部扰动的“容忍”性最好.例如，由于训练集的局限性或噪声的因素，训练集外的样本可能比图6.

例如，由于训练集的局限性或噪声的因素，训练集外的样本可能比图6.1中的训练样本更接近两个类的分隔界，这将使许多划分超平面出现错误，而红色的超平面受影响最小．换言之，这个划分超平面所产生的分类结果是最鲁棒的，对未见示例的泛化能力最强.

在样本空间中，划分超平面可通过如下线性方程来描述：

$$
{ \pmb w } ^ { \mathrm { T } } { \pmb x } + b = 0 \ ,\tag{6.1}
$$

其中 $\pmb { w } = ( w _ { 1 } ; w _ { 2 } ; . . . ; w _ { d } )$ 为法向量，决定了超平面的方向；b为位移项，决定了超平面与原点之间的距离.显然，划分超平面可被法向量w和位移b确定，

---

## 第 138 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
r = \frac { | \pmb { w } ^ { \mathrm { T } } \pmb { x } + b | } { | | \pmb { w } | | } \mathrm { ~ . ~ }\tag{6.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\gamma = \frac { 2 } { | | \mathbf { \boldsymbol { w } } | | } \mathrm { ~ , ~ }\tag{6.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b \geqslant + 1 , \quad { y } _ { i } = + 1 ; } \\
 { { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b \leqslant - 1 , \quad { y } _ { i } = - 1 . } \end{array} \right.\tag{6.3}
$$

[Source visual] 机器学习 周志华.pdf: 图 6.2 支持向量与间隔
Context: 它被称为“间隔”(margin). 欲找到具有“最大间隔”(maximum margin)的划分超平面，也就是要找到能满足式(6.3)中约束的参数w 和 $^ { b , }$ 使得 $\gamma$ 最大，即

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \displaystyle \operatorname* { m a x } _ { \pmb { w } , b } ~ \frac { 2 } { | | \pmb { w } | | } } \\
 & { ~ \mathrm { s . t . } ~ y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 , \quad i = 1 , 2 , . . . , m . } \end{array}\tag{6.5}
$$

参见习题6.1.

下面我们将其记为 $( { \pmb w } , b )$ 样本空间中任意点 x 到超平面 (ω,b) 的距离可写为

$$
r = \frac { | \pmb { w } ^ { \mathrm { T } } \pmb { x } + b | } { | | \pmb { w } | | } \mathrm { ~ . ~ }\tag{6.2}
$$

若超平面 $( { \pmb w } ^ { \prime } , b ^ { \prime } )$ 能将训练样本正确分类，则总存在缩放变换 $\varsigma w \mapsto w ^ { \prime }$ 和 $\varsigma b \mapsto b ^ { \prime }$ 使式(6.3)成立.

假设超平面(ω,b) 能将训练样本正确分类，即对于 $( { \pmb x } _ { i } , y _ { i } ) \in D _ { : }$ 若 $y _ { i } =$ $+ 1$ 则有 ${ \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b > 0 ;$ 若 $y _ { i } = - 1$ ，则有 $\pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b < 0$ 令

每个样本点对应一个特征向量.

$$
\left\{ \begin{array} { l l } { { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b \geqslant + 1 , \quad { y } _ { i } = + 1 ; } \\
 { { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b \leqslant - 1 , \quad { y } _ { i } = - 1 . } \end{array} \right.\tag{6.3}
$$

如图6.2所示，距离超平面最近的这几个训练样本点使式(6.3)的等号成立，它们被称为“支持向量”(support vector)，两个异类支持向量到超平面的距离之和为

$$
\gamma = \frac { 2 } { | | \mathbf { \boldsymbol { w } } | | } \mathrm { ~ , ~ }\tag{6.4}
$$

它被称为“间隔”(margin).

图 6.2 支持向量与间隔

欲找到具有“最大间隔”(maximum margin)的划分超平面，也就是要找到能满足式(6.3)中约束的参数w 和 $^ { b , }$ 使得 $\gamma$ 最大，即

$$
\begin{array} { r l } & { \displaystyle \operatorname* { m a x } _ { \pmb { w } , b } ~ \frac { 2 } { | | \pmb { w } | | } } \\
 & { ~ \mathrm { s . t . } ~ y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 , \quad i = 1 , 2 , . . . , m . } \end{array}\tag{6.5}
$$

---

## 第 139 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { \boldsymbol { \alpha } } \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \ : \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { j }\tag{6.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
0 = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \mathrm { ~ . ~ }\tag{6.10}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb w } = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } { \pmb x } _ { i } \ ,\tag{6.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x } + b \ ,\tag{6.7}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L ( \pmb { w } , b , \pmb { \alpha } ) = \frac { 1 } { 2 } \ \| \pmb { w } \| ^ { 2 } + \sum _ { i = 1 } ^ { m } \alpha _ { i } \left( 1 - y _ { i } ( \pmb { w } ^ { \operatorname { T } } \pmb { x } _ { i } + b ) \right) \ ,\tag{6.8}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \displaystyle \operatorname* { m i n } _ { \pmb { w } , b } ~ \frac { 1 } { 2 } ~ \| \pmb { w } \| ^ { 2 } } \\
 { \mathrm { s . t . } ~ y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 , \quad i = 1 , 2 , . . . , m . } \end{array}\tag{6.6}
$$

间隔貌似仅与w有关，但事实上b通过约束隐式地影响着w的取值，进而对间隔产生影响.

显然，为了最大化间隔，仅需最大化‖ω||−¹，这等价于最小化 $\| \mathbf { \boldsymbol { w } } \| ^ { 2 } .$ 于是， 式(6.5)可重写为

$$
\begin{array} { l } { \displaystyle \displaystyle \operatorname* { m i n } _ { \pmb { w } , b } ~ \frac { 1 } { 2 } ~ \| \pmb { w } \| ^ { 2 } } \\
 { \mathrm { s . t . } ~ y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 , \quad i = 1 , 2 , . . . , m . }

. . , m . } \end{array}\tag{6.6}
$$

这就是支持向量机(Support Vector Machine, 简称 SVM)的基本型

6.2 对偶问题

我们希望求解式(6.6)来得到大间隔划分超平面所对应的模型

$$
f ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x } + b \ ,\tag{6.7}
$$

其中w和 b是模型参数. 注意到式(6.6)本身是一个凸二次规划(convexquadraticprogramming)问题，能直接用现成的优化计算包求解，但我们可以有更高效的办法.

参见附录 B.1.

对式(6.6)使用拉格朗日乘子法可得到其“对偶问题”(dual problem).

参见附录 B.1.

对式(6.6)使用拉格朗日乘子法可得到其“对偶问题”(dual problem). 具体来说，对式(6.6) 的每条约束添加拉格朗日乘子 $\alpha _ { i } \geqslant 0$ ，则该问题的拉格朗日函数可写为

$$
L ( \pmb { w } , b , \pmb { \alpha } ) = \frac { 1 } { 2 } \ \| \pmb { w } \| ^ { 2 } + \sum _ { i = 1 } ^ { m } \alpha _ { i } \left( 1 - y _ { i } ( \pmb { w } ^ { \operatorname { T } } \pmb { x } _ { i } + b ) \right) \ ,\tag{6.8}
$$

其中 ${ \pmb { \alpha } } = ( \alpha _ { 1 } ; \alpha _ { 2 } ; . . . ; \alpha _ { m } )$ .令 $L ( w , b , \pmb { \alpha } )$ 对w和 b 的偏导为零可得

$$
{ \pmb w } = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } { \pmb x } _ { i } \ ,\tag{6.9}
$$

$$
0 = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \mathrm { ~ .

~ }\tag{6.10}
$$

将式(6.9)代入(6.8)，即可将 $L ( { \boldsymbol { \mathbf { \mathit { w } } } } , b , { \boldsymbol { \mathbf { \mathit { \alpha } } } } )$ 中的 ω 和 b 消去，再考虑式(6.10)的约束，就得到式(6.6)的对偶问题

$$
\operatorname* { m a x } _ { \boldsymbol { \alpha } } \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \ : \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { j }\tag{6.11}
$$

---

## 第 140 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \mathrm { s . t . } } \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { \alpha _ { i } \geqslant 0 \ ; } \\
 { y _ { i } f ( { \pmb x } _ { i } ) - 1 \geqslant 0 \ ; } \\
 { \alpha _ { i } \left( y _ { i } f ( { \pmb x } _ { i } ) - 1 \right) = 0 \ . . } \end{array} \right.\tag{6.13}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { f ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x } + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } + b . } \end{array}\tag{6.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\alpha _ { i } \geqslant 0 , \quad i = 1 , 2 , \ldots , m .
$$

$$
{ \mathrm { s . t . } } \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 \ ,
$$

$$
\alpha _ { i } \geqslant 0 , \quad i = 1 , 2 , \ldots , m .
$$

解出 α后，求出 ω与 b即可得到模型

$$
\begin{array} { l } { f ( \pmb { x } ) = \pmb { w } ^ { \mathrm { T } } \pmb { x } + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } + b . } \end{array}\tag{6.12}
$$

参见附录 B.1.

\end{array}\tag{6.12}
$$

参见附录 B.1.

从对偶问题(6.11)解出的 $\alpha _ { i }$ 是式(6.8)中的拉格朗日乘子，它恰对应着训练样本 $( { \pmb x } _ { i } , y _ { i } )$ ．注意到式(6.6)中有不等式约束，因此上述过程需满足 KKT(Karush-Kuhn-Tucker) 条件，即要求

$$
\left\{ \begin{array} { l l } { \alpha _ { i } \geqslant 0 \ ; } \\
 { y _ { i } f ( { \pmb x } _ { i } ) - 1 \geqslant 0 \ ; } \\
 { \alpha _ { i } \left( y _ { i } f ( { \pmb x } _ { i } ) - 1 \right) = 0 \ . . } \end{array} \right.\tag{6.13}
$$

如 [Vapnik，1999] 所述，支持向量机这个名字强调了此类学习器的关键是如何从支持向量构建出解；同时也暗示着其复杂度主要与支持向量的数目有关.

于是,对任意训练样本 $( { \pmb x } _ { i } , y _ { i } )$ ，总有 $\alpha _ { i } = 0$ 或 $y _ { i } f ( \pmb { x } _ { i } ) = 1$ . 若 $\alpha _ { i } = 0 ,$ 则该样本将不会在式(6.12) 的求和中出现，也就不会对 f(x) 有任何影响；若 $\alpha _ { i } > 0$ 则必有 $y _ { i } f ( \pmb { x } _ { i } ) = 1$ ，所对应的样本点位于最大间隔边界上，是一个支持向量.这显示出支持向量机的一个重要性质：训练完成后，大部分的训练样本都不需保留，最终模型仅与支持向量有关.

二次规划参见附录 B.2.

二次规划参见附录 B.2.

那么，如何求解式(6.11)呢？不难发现，这是一个二次规划问题，可使用通用的二次规划算法来求解;然而，该问题的规模正比于训练样本数，这会在实际任务中造成很大的开销.为了避开这个障碍，人们通过利用问题本身的特性，提出了很多高效算法，SMO (Sequential Minimal Optimization) 是其中一个著名的代表 [Platt, 1998].

SMO的基本思路是先固定 $\alpha _ { i }$ 之外的所有参数，然后求 $\alpha _ { i }$ 上的极值. 由于存在约束 $\textstyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = . 0 ,$ 若固定 $\alpha _ { i }$ 之外的其他变量，则 $\alpha _ { i }$ 可由其他变量导出.于是，SMO 每次选择两个变量 $\alpha _ { i }$ 和 $\alpha _ { j } ,$ 并固定其他参数.这样，在参数初始化后，SMO不断执行如下两个步骤直至收敛:

● 选取一对需更新的变量 $\alpha _ { i }$ 和 $\alpha _ { j }$

---

## 第 141 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
b = \frac { 1 } { | S | } \sum _ { s \in S } \left( y _ { s } - \sum _ { i \in S } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { s } \right) \ .\tag{6.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\alpha _ { i } y _ { i } + \alpha _ { j } y _ { j } = c ~ , ~ \alpha _ { i } \geqslant 0 ~ , ~ \alpha _ { j } \geqslant 0 ~ ,\tag{6.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\alpha _ { i } y _ { i } + \alpha _ { j } y _ { j } = c\tag{6.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
c = - \sum _ { k \neq i , j } \alpha _ { k } y _ { k }\tag{6.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
y _ { s } \left( \sum _ { i \in S } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { s } + b \right) = 1 ,\tag{6.17}
$$

● 固定 $\alpha _ { i }$ 和 $\alpha _ { j }$ 以外的参数，求解式(6.11)获得更新后的 $\alpha _ { i }$ 和 $\alpha _ { j }$

注意到只需选取的 $\alpha _ { i }$ 和 αj 中有一个不满足 KKT 条件(6.13)，目标函数就 $\alpha _ { j }$ 会在迭代后减小 [Osuna et al., 1997]. 直观来看， KKT 条件违背的程度越大，则变量更新后可能导致的目标函数值减幅越大. 于是，SMO先选取违背KKT条件程度最大的变量.第二个变量应选择一个使目标函数值减小最快的变量，但由于比较各变量所对应的目标函数值减幅的复杂度过高，因此SMO采用了一个启发式：使选取的两变量所对应样本之间的间隔最大.一种直观的解释是，这样的两个变量有很大的差别，与对两个相似的变量进行更新相比，对它们进行更新会带给目标函数值更大的变化.

SMO算法之所以高效，恰由于在固定其他参数后，仅优化两个参数的过程能做到非常高效．具体来说，仅考虑 $\alpha _ { i }$ 和 $\alpha _ { j }$ 时，式(6.11)中的约束可重写为

$$
\alpha _ { i } y _ { i } + \alpha _ { j } y _ { j } = c ~ , ~ \alpha _ { i } \geqslant 0 ~ , ~ \alpha _ { j } \geqslant 0 ~ ,\tag{6.14}
$$

其中

$$
c = - \sum _ { k \neq i , j } \alpha _ { k } y _ { k }\tag{6.15}
$$

是使 $\sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0$ 成立的常数.用

$$
\alpha _ { i } y _ { i } + \alpha _ { j } y _ { j } = c\tag{6.16}
$$

消去式(6.

用

$$
\alpha _ { i } y _ { i } + \alpha _ { j } y _ { j } = c\tag{6.16}
$$

消去式(6.11)中的变量 $\alpha _ { j }$ ，则得到一个关于 $\alpha _ { i }$ 的单变量二次规划问题，仅有的约束是 $\alpha _ { i } \geqslant 0$ 不难发现，这样的二次规划问题具有闭式解，于是不必调用数值优化算法即可高效地计算出更新后的αi和 $\alpha _ { j }$

如何确定偏移项b呢？注意到对任意支持向量 $( x _ { s } , y _ { s } )$ 都有 $y _ { s } f ( \pmb { x } _ { s } ) = 1$ 即

$$
y _ { s } \left( \sum _ { i \in S } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { s } + b \right) = 1 ,\tag{6.17}
$$

其中 $S = \{ i \mid \alpha _ { i } > 0 , i = 1 , 2 , . . .

\tag{6.17}
$$

其中 $S = \{ i \mid \alpha _ { i } > 0 , i = 1 , 2 , . . . , m \}$ 为所有支持向量的下标集.理论上，可选取任意支持向量并通过求解式(6.17)获得 $b ,$ 但现实任务中常采用一种更鲁棒的做法：使用所有支持向量求解的平均值

$$
b = \frac { 1 } { | S | } \sum _ { s \in S } \left( y _ { s } - \sum _ { i \in S } \alpha _ { i } y _ { i } \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { s } \right) \ .\tag{6.18}
$$

---

## 第 142 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { \alpha } \ \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \ \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \phi ( x _ { i } ) ^ { \mathrm { T } } \phi ( x _ { j } )\tag{6.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) + b \ ,\tag{6.19}
$$

[Source visual] 机器学习 周志华.pdf: 图6.3 异或问题与非线性映射
Context: 在本章前面的讨论中，我们假设训练样本是线性可分的，即存在一个划分超平面能将训练样本正确分类．然而在现实任务中，原始样本空间内也许并不存在一个能正确划分两类样本的超平面．例如图6.3中的“异或”问题就不是线性可分的. 参见第12章.

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l l } { \displaystyle \operatorname* { m i n } _ { \boldsymbol { w } , b } ~ \frac { 1 } { 2 } ~ \| \boldsymbol { w } \| ^ { 2 } } \\
 { \mathrm { s . t . } ~ y _ { i } ( \boldsymbol { w } ^ { \mathrm { T } } \phi ( \boldsymbol { x } _ { i } ) + b ) \geqslant 1 , ~ i = 1 , 2 , \ldots , m . } \end{array}\tag{6.20}
$$

6.3 核函数

在本章前面的讨论中，我们假设训练样本是线性可分的，即存在一个划分超平面能将训练样本正确分类．然而在现实任务中，原始样本空间内也许并不存在一个能正确划分两类样本的超平面．例如图6.3中的“异或”问题就不是线性可分的.

图6.3 异或问题与非线性映射

参见第12章.

对这样的问题，可将样本从原始空间映射到一个更高维的特征空间，使得样本在这个特征空间内线性可分．例如在图6.3中，若将原始的二维空间映射到一个合适的三维空间，就能找到一个合适的划分超平面.幸运的是，如果原始空间是有限维，即属性数有限，那么一定存在一个高维特征空间使样本可分.

令φ(x)表示将x映射后的特征向量，于是，在特征空间中划分超平面所对应的模型可表示为

$$
f ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) + b \ ,\tag{6.19}
$$

其中 w 和 b 是模型参数.

类似式(6.6)，有

$$
\begin{array} { l l } { \displaystyle \operatorname* { m i n } _ { \boldsymbol { w } , b } ~ \frac { 1 } { 2 } ~ \| \boldsymbol { w } \| ^ { 2 } } \\
 { \mathrm { s . t . } ~ y _ { i } ( \boldsymbol { w } ^ { \mathrm { T } } \phi ( \boldsymbol { x } _ { i } ) + b ) \geqslant 1 , ~ i = 1 , 2 , \ldots , m . } \end{array}\tag{6.20}
$$

其对偶问题是

$$
\operatorname* { m a x } _ { \alpha } \ \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \ \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \phi ( x _ { i } ) ^ { \mathrm { T } } \phi ( x _ { j } )\tag{6.21}
$$

---

## 第 143 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { f ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \phi ( { \pmb x } _ { i } ) ^ { \mathrm { T } } \phi ( { \pmb x } ) + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) + b ~ . } \end{array}\tag{6.24}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \mathrm { . ~ s . t . ~ } \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 ~ , } } \\
 { { \qquad \alpha _ { i } \geqslant 0 ~ , \quad i = 1 , 2 , . . . , m ~ . } } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r c l } { { } } & { { \displaystyle \operatorname* { m a x } _ { \alpha } } } & { { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \kappa ( x _ { i } , x _ { j } ) } } \\ { { } } & { { } } & { { \mathrm { s . t . } } } & { { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 ~ , } } \\ { { } } & { { } } & { { \displaystyle \alpha _ { i

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } ) = \langle \phi ( \pmb { x } _ { i } ) , \phi ( \pmb { x } _ { j } ) \rangle = \phi ( \pmb { x } _ { i } ) ^ { \mathrm { T } } \phi ( \pmb { x } _ { j } ) \ ,\tag{6.22}
$$

$$
\begin{array} { l } { { \mathrm { . ~ s . t . ~ } \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 ~ , } } \\
 { { \qquad \alpha _ { i } \geqslant 0 ~ , \quad i = 1 , 2 , . . . , m ~ . }

. . , m ~ . } } \end{array}
$$

求解式(6.21)涉及到计算 $\phi ( \pmb { x } _ { i } ) ^ { \mathrm { T } } \phi ( \pmb { x } _ { j } )$ ，这是样本 $\pmb { x } _ { i }$ 与 $\pmb { x } _ { j }$ 映射到特征空间之后的内积.由于特征空间维数可能很高，甚至可能是无穷维，因此直接计算$\phi ( \pmb { x } _ { i } ) ^ { \mathrm { T } } \phi ( \pmb { x } _ { j } )$ 通常是困难的．为了避开这个障碍，可以设想这样一个函数:

$$
\kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } ) = \langle \phi ( \pmb { x } _ { i } ) , \phi ( \pmb { x } _ { j } ) \rangle = \phi ( \pmb { x } _ { i } ) ^ { \mathrm { T } } \phi ( \pmb { x } _ { j } ) \ ,\tag{6.22}
$$

这称为“核技巧”(ker-nel trick).

即 $\mathbf { \Delta } \mathbf { x } _ { i }$ 与 $\pmb { x } _ { j }$ 在特征空间的内积等于它们在原始样本空间中通过函数 $\kappa ( \cdot , \cdot )$ 计算的结果.有了这样的函数，我们就不必直接去计算高维甚至无穷维特征空间中的内积，于是式(6.21)可重写为

$$
\begin{array} { r c l } { { } } & { { \displaystyle \operatorname* { m a x } _ { \alpha } } } & { { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } \kappa ( x _ { i } , x _ { j } ) } } \\
 { { } } & { { } } & { { \mathrm { s . t . } } } & { { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 ~ , } } \\
 { { } } & { { } } & { { \displaystyle \alpha _ { i } \geqslant 0 ~ , } } & { { i = 1 , 2 , \ldots , m ~ . }

} \end{array}\tag{6.23}
$$

求解后即可得到

$$
\begin{array} { l } { f ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \phi ( { \pmb x } _ { i } ) ^ { \mathrm { T } } \phi ( { \pmb x } ) + b } \\
 { \displaystyle = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) + b ~ . } \end{array}\tag{6.24}
$$

这里的函数 $\kappa ( \cdot , \cdot )$ 就是“核函数”(kernel function).

\end{array}\tag{6.24}
$$

这里的函数 $\kappa ( \cdot , \cdot )$ 就是“核函数”(kernel function). 式(6.24)显示出模型最优解可通过训练样本的核函数展开，这一展式亦称“支持向量展式”(supportvector expansion)..

显然，若已知合适映射 $\phi ( \cdot )$ 的具体形式，则可写出核函数 $\kappa ( \cdot , \cdot )$ .但在现实任务中我们通常不知道 $\phi ( \cdot )$ 是什么形式，那么，合适的核函数是否一定存在呢？什么样的函数能做核函数呢？我们有下面的定理：

---

## 第 144 页

[Source visual] 机器学习 周志华.pdf: 表 6.1 常用核函数
Context: d = 1 时退化为线性核.   
高斯核亦称RBF核. 此外，还可通过函数组合得到，例如：
Structured table: <table><tr><td>名称</td>
<td>表达式</td>
<td>参数</td>
</tr>
<tr><td>线性核</td>
<td> $\boldsymbol { \kappa } ( \mathbf { x } _ { i } , \mathbf { x } _ { j } ) = \mathbf { x } _ { i } ^ { \mathrm { T } } \mathbf { x } _ { j }$ </td>
<td></td>
</tr>
<tr><td>多项式核</td>
<td> $\kappa ( \pmb { x } _ { i } ,

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { K } = { \left[ \begin{array} { l l l l l } { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { j } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { m } ) } \\ { \vdots } & { \ddots } & { \vdots } & { \ddots } & { \vdots } \\ { \kappa ( \mathbf { x } _ { i } , \mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { i } , \mathbf { x } _ { j } ) } & { \cdots } & { \kappa (

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\gamma _ { 1 } \kappa _ { 1 } + \gamma _ { 2 } \kappa _ { 2 }\tag{6.25}
$$

\pmb { x } _ { j } ) = ( \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { j } ) ^ { d }$ </td>
<td> $d \geqslant 1$  为多项式的次数</td>
</tr>
<tr><td>高斯核</td>
<td> $\begin{array} { r } { \kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } ) = \mathrm { e x p } \big ( - \frac { \| \pmb { x } _ { i } - \pmb { x } _ { j } \| ^ { 2 } } { 2 \sigma ^ { 2 } } \big ) } \end{array}$ </td>
<td> $\sigma > 0$  为高斯核的带宽  $\mathbf { \tau } ( { \mathrm { w i d t h } } )$ </td>
</tr>
<tr><td>拉普拉斯核</td>
<td> $\begin{array} { r } { \kappa ( \pmb { x } _ { i } ,

\pmb { x } _ { j } ) = \exp \big ( - \frac { \| \pmb { x } _ { i } - \pmb { x } _ { j } \| } { \sigma } \big ) } \end{array}$ </td>
<td> $\sigma > 0$ </td>
</tr>
<tr><td>Sigmoid 核</td>
<td> $\kappa ( { \pmb x } _ { i } , { \pmb x } _ { j } ) = \operatorname { t a n h } ( \beta { \pmb x } _ { i } ^ { \mathrm { T } } { \pmb x } _ { j } + \theta )$ </td>
<td>tanh为双曲正切函数，  $\beta > 0 , \theta < 0$ </td>
</tr>
</table>

证明可参阅 [Schölkopf and Smola, 2002].

定理 6.1(核函数) 令χ 为输入空间， $\kappa ( \cdot , \cdot )$ 是定义在 $\chi \times \chi$ 上的对称函数，则κ是核函数当且仅当对于任意数据 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } \}$ ，“核矩阵”(kernel matrix) K 总是半正定的：

$$
\mathbf { K } = { \left[ \begin{array} { l l l l l } { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { j } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { 1 } , \mathbf { x } _ { m } ) } \\
 { \vdots } & { \ddots } & { \vdots } & { \ddots } & { \vdots } \\
 { \kappa ( \mathbf { x } _ { i } , \mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { i } ,

\mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { i } , \mathbf { x } _ { j } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { i } , \mathbf { x } _ { m } ) } \\
 { \vdots } & { \ddots } & { \vdots } & { \ddots } & { \vdots } \\
 { \kappa ( \mathbf { x } _ { m } , \mathbf { x } _ { 1 } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { m } , \mathbf { x } _ { j } ) } & { \cdots } & { \kappa ( \mathbf { x } _ { m } , \mathbf { x } _ { m } ) } \end{array} \right] }
$$

定理6.1表明，只要一个对称函数所对应的核矩阵半正定，它就能作为核函数使用．事实上，对于一个半正定核矩阵，总能找到一个与之对应的映射φ. 换言之，任何一个核函数都隐式地定义了一个称为“再生核希尔伯特空间”(Reproducing Kernel Hilbert Space，简称 RKHS)的特征空间.

通过前面的讨论可知，我们希望样本在特征空间内线性可分，因此特征空间的好坏对支持向量机的性能至关重要.需注意的是，在不知道特征映射的形式时，我们并不知道什么样的核函数是合适的，而核函数也仅是隐式地定义了这个特征空间．于是，“核函数选择”成为支持向量机的最大变数．若核函数选择不合适，则意味着将样本映射到了一个不合适的特征空间，很可能导致性能不佳.

这方面有一些基本的经验，例如对文本数据通常采用线性核，情况不明时可先尝试高斯核.

表6.1列出了几种常用的核函数.

d = 1 时退化为线性核.   
高斯核亦称RBF核.

<table><tr><td>名称</td>
<td>表达式</td>
<td>参数</td>
</tr>
<tr><td>线性核</td>
<td> $\boldsymbol { \kappa } ( \mathbf { x } _ { i } ,

\mathbf { x } _ { j } ) = \mathbf { x } _ { i } ^ { \mathrm { T } } \mathbf { x } _ { j }$ </td>
<td></td>
</tr>
<tr><td>多项式核</td>
<td> $\kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } ) = ( \pmb { x } _ { i } ^ { \mathrm { T } } \pmb { x } _ { j } ) ^ { d }$ </td>
<td> $d \geqslant 1$  为多项式的次数</td>
</tr>
<tr><td>高斯核</td>
<td> $\begin{array} { r } { \kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } ) = \mathrm { e x p } \big ( - \frac { \| \pmb { x } _ { i } - \pmb { x } _ { j } \| ^ { 2 } } { 2 \sigma ^ { 2 } } \big ) } \end{array}$ </td>
<td> $\sigma > 0$  为高斯核的带宽  $\mathbf { \tau } ( { \mathrm { w i d t h } } )$ </td>
</tr>
<tr><td>拉普拉斯核</td>
<td> $\begin{array} { r } { \kappa ( \pmb { x } _ { i } ,

\pmb { x } _ { j } ) = \exp \big ( - \frac { \| \pmb { x } _ { i } - \pmb { x } _ { j } \| } { \sigma } \big ) } \end{array}$ </td>
<td> $\sigma > 0$ </td>
</tr>
<tr><td>Sigmoid 核</td>
<td> $\kappa ( { \pmb x } _ { i } , { \pmb x } _ { j } ) = \operatorname { t a n h } ( \beta { \pmb x } _ { i } ^ { \mathrm { T } } { \pmb x } _ { j } + \theta )$ </td>
<td>tanh为双曲正切函数，  $\beta > 0 , \theta < 0$ </td>
</tr>
</table>
表 6.1 常用核函数

此外，还可通过函数组合得到，例如：

· 若 $\kappa _ { 1 }$ 和 $\kappa _ { 2 }$ 为核函数，则对于任意正数 $\gamma _ { 1 } , \gamma _ { 2 } .$ 其线性组合

$$
\gamma _ { 1 } \kappa _ { 1 } + \gamma _ { 2 } \kappa _ { 2 }\tag{6.25}
$$

---

## 第 145 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\kappa _ { 1 } \otimes \kappa _ { 2 } ( { \pmb x } , z ) = \kappa _ { 1 } ( { \pmb x } , z ) \kappa _ { 2 } ( { \pmb x } , z )\tag{6.26}
$$

[Source visual] 机器学习 周志华.pdf: 图6.4 软间隔示意图. 红色圈出了一些不满足约束的样本.
Context: 缓解该问题的一个办法是允许支持向量机在一些样本上出错.为此，要引入“软间隔”(soft margin)的概念，如图 6.4所示. 具体来说，前面介绍的支持向量机形式是要求所有样本均满足约束(6.3)，即所有样本都必须划分正确，这称为“硬间隔”(hard margin)，而软间隔则是

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\kappa ( \pmb { x } , z ) = g ( \pmb { x } ) \kappa _ { 1 } ( \pmb { x } , z ) g ( z )\tag{6.27}
$$

也是核函数;

• 若 $\kappa _ { \mathrm { 1 } }$ 和 $\kappa _ { 2 }$ 为核函数，则核函数的直积

$$
\kappa _ { 1 } \otimes \kappa _ { 2 } ( { \pmb x } , z ) = \kappa _ { 1 } ( { \pmb x } , z ) \kappa _ { 2 } ( { \pmb x } , z )\tag{6.26}
$$

也是核函数;

• 若 $\kappa _ { 1 }$ 为核函数，则对于任意函数 $g ( x )$

$$
\kappa ( \pmb { x } , z ) = g ( \pmb { x } ) \kappa _ { 1 } ( \pmb { x } , z ) g ( z )\tag{6.27}
$$

也是核函数.

6.4 软间隔与正则化

在前面的讨论中，我们一直假定训练样本在样本空间或特征空间中是线性可分的，即存在一个超平面能将不同类的样本完全划分开.然而，在现实任务中往往很难确定合适的核函数使得训练样本在特征空间中线性可分；退一步说即便恰好找到了某个核函数使训练集在特征空间中线性可分，也很难断定这个貌似线性可分的结果不是由于过拟合所造成的.

缓解该问题的一个办法是允许支持向量机在一些样本上出错.为此，要引入“软间隔”(soft margin)的概念，如图 6.4所示.

图6.4 软间隔示意图. 红色圈出了一些不满足约束的样本.

具体来说，前面介绍的支持向量机形式是要求所有样本均满足约束(6.3)，即所有样本都必须划分正确，这称为“硬间隔”(hard margin)，而软间隔则是

---

## 第 146 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\chi \smash { \vdots \sharp \sharp \sharp \mathcal { W } \mathcal { H } ( \log \mathrm { i s t i c ~ l o s s } ) \colon \ell _ { l o g } ( z ) = \log ( 1 + \exp ( - z ) ) } \ .\tag{6.33}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \boldsymbol { w } , b } \ \frac { 1 } { 2 } \| \boldsymbol { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \operatorname* { m a x } \left( 0 , 1 - y _ { i } \left( \boldsymbol { w } ^ { \mathrm { T } } \boldsymbol { x } _ { i } + b \right) \right) \ .\tag{6.34}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { w } , b , \xi _ { i } } \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \xi _ { i }\tag{6.35}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Sigma _ { \perp } \dddot { \bf 3 . } \chi + \Sigma _ { \perp } \ddot { \bf \chi } \chi  { ( \mathrm { e x p o n e n t i a l ~ l o s s } ) } \colon \ell _ { e x p } ( z ) = \exp ( - z ) \ ;\tag{6.32}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { \mathrm { h i n g e \# } \mathcal { G } : \ell _ { h i n g e } ( z ) = \operatorname* { m a x } ( 0 , 1 - z ) \ ; } \end{array}\tag{6.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
y _ { i } ( { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b ) \geq 1 .\tag{6.28}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \boldsymbol { w } , \boldsymbol { b } } \ \frac { 1 } { 2 } \| \boldsymbol { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \ell _ { 0 / 1 } \left( y _ { i } \left( \boldsymbol { w } ^ { \mathrm { T } } \mathbf { x } _ { i } + \boldsymbol { b } \right) - 1 \right) \ ,\tag{6.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell _ { 0 / 1 } ( z ) = { \left\{ \begin{array} { l l } { 1 , } & { { \mathrm { i f ~ } } z < 0 ; } \\
 { 0 , } & { { \mathrm { o t h e r w i s e } } . } \end{array} \right. }\tag{6.30}
$$

允许某些样本不满足约束

$$
y _ { i } ( { \pmb w } ^ { \mathrm { T } } { \pmb x } _ { i } + b ) \geq 1 .\tag{6.28}
$$

当然，在最大化间隔的同时，不满足约束的样本应尽可能少．于是，优化目标可写为

$$
\operatorname* { m i n } _ { \boldsymbol { w } , \boldsymbol { b } } \ \frac { 1 } { 2 } \| \boldsymbol { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \ell _ { 0 / 1 } \left( y _ { i } \left( \boldsymbol { w } ^ { \mathrm { T } } \mathbf { x } _ { i } + \boldsymbol { b } \right) - 1 \right) \ ,\tag{6.29}
$$

其中 $C > 0$ 是一个常数， $\ell _ { 0 / 1 }$ 是 $^ { \prime \prime } 0 / 1$ 损失函数”

$$
\ell _ { 0 / 1 } ( z ) = { \left\{ \begin{array} { l l } { 1 , } & { { \mathrm { i f ~ } } z < 0 ; } \\
 { 0 , } & { { \mathrm { o t h e r w i s e } } . } \end{array} \right.

\end{array} \right. }\tag{6.30}
$$

显然，当C为无穷大时，式(6.29)迫使所有样本均满足约束(6.28)，于是式(6.29)等价于(6.6)；当C取有限值时，式(6.29)允许一些样本不满足约束

然而， $\ell _ { 0 / 1 }$ 非凸、非连续，数学性质不太好，使得式(6.29)不易直接求解.于是，人们通常用其他一些函数来代替 $\ell _ { 0 / 1 }$ ，称为“替代损失”(surrogate loss).替代损失函数一般具有较好的数学性质，如它们通常是凸的连续函数且是 $\ell _ { 0 / 1 }$ 的上界．图6.5给出了三种常用的替代损失函数：

对率损失是对率函数的变形，对率函数参见3.3节.

$$
\begin{array} { r } { \mathrm { h i n g e \# } \mathcal { G } : \ell _ { h i n g e } ( z ) = \operatorname* { m a x } ( 0 , 1 - z ) \ ; } \end{array}\tag{6.31}
$$

对率损失函数通常表示为 $\ell _ { l o g } ( \cdot )$ ，因此式(6.33)把式(3.15)中的 $\ln ( \cdot )$ 改写为log(·).

$$
\Sigma _ { \perp } \dddot { \bf 3 . } \chi + \Sigma _ { \perp } \ddot { \bf \chi } \chi  { ( \mathrm { e x p o n e n t i a l ~ l o s s } ) } \colon \ell _ { e x p } ( z ) = \exp ( - z ) \ ;\tag{6.32}
$$

$$
\chi \smash { \vdots \sharp \sharp \sharp \mathcal { W } \mathcal { H } ( \log \mathrm { i s t i c ~ l o s s } ) \colon \ell _ { l o g } ( z ) = \log ( 1 + \exp ( - z ) ) } \ .\tag{6.33}
$$

若采用 hinge 损失，则式(6.29)变成

$$
\operatorname* { m i n } _ { \boldsymbol { w } ,

\tag{6.33}
$$

若采用 hinge 损失，则式(6.29)变成

$$
\operatorname* { m i n } _ { \boldsymbol { w } , b } \ \frac { 1 } { 2 } \| \boldsymbol { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \operatorname* { m a x } \left( 0 , 1 - y _ { i } \left( \boldsymbol { w } ^ { \mathrm { T } } \boldsymbol { x } _ { i } + b \right) \right) \ .\tag{6.34}
$$

引入“松弛变量”(slack variables) $\xi _ { i } \geqslant 0 .$ 可将式(6.34)重写为

$$
\operatorname* { m i n } _ { \pmb { w } , b , \xi _ { i } } \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \xi _ { i }\tag{6.35}
$$

---

## 第 147 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = \alpha _ { i } + \mu _ { i } \ .\tag{6.39}
$$

[Source visual] 机器学习 周志华.pdf: 图6.5三种常见的替代损失函数：hinge损失、指数损失、对率损失
Context: 第6章 支持向量机 $$
\begin{array} { r l } { \mathrm { s . t . } } & { y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 - \xi _ { i } } \\
 & { \xi _ { i } \geqslant 0 \ , \ i = 1 , 2 , \ldots , m . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \cal L } ( { \boldsymbol { w } } , b , \alpha , \xi , \mu ) = \frac { 1 } { 2 } \| { \boldsymbol { w } } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \xi _ { i } } } \\
 { { \displaystyle ~ + \sum _ { i = 1 } ^ { m } \alpha _ { i } \left( 1 - \xi _ { i } - y _ { i } \left( { \boldsymbol { w } } ^ { \mathrm { T } } { \boldsymbol { x } } _ { i } + b \right) \right) - \sum _ { i = 1 } ^ { m } \mu _ { i } \xi _ { i } ~ } , } \end{array}\tag{6.36}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
0 = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \mathrm { ~ , ~ }\tag{6.38}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \mathrm { s . t . } } & { y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 - \xi _ { i } } \\
 & { \xi _ { i } \geqslant 0 \ , \ i = 1 , 2 , \ldots , m . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
w = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \pmb { x } _ { i } \ ,\tag{6.37}
$$

图6.5三种常见的替代损失函数：hinge损失、指数损失、对率损失

$$
\begin{array} { r l } { \mathrm { s . t . } } & { y _ { i } ( \pmb { w } ^ { \mathrm { T } } \pmb { x } _ { i } + b ) \geqslant 1 - \xi _ { i } } \\
 & { \xi _ { i } \geqslant 0 \ , \ i = 1 , 2 , \ldots , m . } \end{array}
$$

这就是常用的“软间隔支持向量机”.

显然，式(6.35)中每个样本都有一个对应的松弛变量，用以表征该样本不满足约束(6.28)的程度.但是，与式(6.6)相似，这仍是一个二次规划问题. 于是，类似式(6.8),通过拉格朗日乘子法可得到式(6.35)的拉格朗日函数

$$
\begin{array} { l } { { \displaystyle { \cal L } ( { \boldsymbol { w } } , b , \alpha , \xi ,

35)的拉格朗日函数

$$
\begin{array} { l } { { \displaystyle { \cal L } ( { \boldsymbol { w } } , b , \alpha , \xi , \mu ) = \frac { 1 } { 2 } \| { \boldsymbol { w } } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \xi _ { i } } } \\
 { { \displaystyle ~ + \sum _ { i = 1 } ^ { m } \alpha _ { i } \left( 1 - \xi _ { i } - y _ { i } \left( { \boldsymbol { w } } ^ { \mathrm { T } } { \boldsymbol { x } } _ { i } + b \right) \right) - \sum _ { i = 1 } ^ { m } \mu _ { i } \xi _ { i } ~ } , } \end{array}\tag{6.36}
$$

其中 $\alpha _ { i } \geqslant 0 , \mu _ { i } \geqslant 0$ 是拉格朗日乘子

区 $L ( w , b , \alpha , \xi , \mu )$ 对 $w , b , \xi _ { i }$ 的偏导为零可得

$$
w = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \pmb { x } _ { i } \ ,\tag{6.

\tag{6.37}
$$

$$
0 = \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } \mathrm { ~ , ~ }\tag{6.38}
$$

$$
C = \alpha _ { i } + \mu _ { i } \ .\tag{6.39}
$$

---

## 第 148 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l } { \alpha _ { i } \geqslant 0 , \quad \mu _ { i } \geqslant 0 , } \\
 { y _ { i } f ( { \pmb x } _ { i } ) - 1 + \xi _ { i } \geqslant 0 , } \\
 { \alpha _ { i } \left( y _ { i } \dot { f } \left( { \pmb x } _ { i } \right) - 1 + \xi _ { i } \right) = 0 , } \\
 { \xi _ { i } \geqslant 0 , \mu _ { i } \xi _ { i } = 0 . } \end{array} \right.\tag{6.41}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \displaystyle \operatorname* { m a x } _ { \alpha } } & { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } x _ { i } ^ { \mathrm { T } } x _ { j } } \\
 { \mathrm { s . t . } } & { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 , } \\
 & { 0 \leqslant \alpha _ { i } \leqslant C , \quad i = 1 , 2 , \ldots , m . } \end{array}\tag

将式(6.37)-(6.39)代入式(6.36)即可得到式(6.35)的对偶问题

$$
\begin{array} { r l } { \displaystyle \operatorname* { m a x } _ { \alpha } } & { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } \alpha _ { i } \alpha _ { j } y _ { i } y _ { j } x _ { i } ^ { \mathrm { T } } x _ { j } } \\
 { \mathrm { s . t . } } & { \displaystyle \sum _ { i = 1 } ^ { m } \alpha _ { i } y _ { i } = 0 , } \\
 & { 0 \leqslant \alpha _ { i } \leqslant C , \quad i = 1 , 2 , \ldots , m . }

\end{array}\tag{6.40}
$$

将式(6.40)与硬间隔下的对偶问题(6.11)对比可看出，两者唯一的差别就在于对偶变量的约束不同：前者是 $0 \leqslant \alpha _ { i } \leqslant C ,$ 后者是 $0 \leqslant \alpha _ { i } .$ 于是，可采用6.2节中同样的算法求解式(6.40)；在引入核函数后能得到与式(6.24)同样的支持向量展式.

类似式(6.13),对软间隔支持向量机, KKT条件要求

$$
\left\{ \begin{array} { l } { \alpha _ { i } \geqslant 0 , \quad \mu _ { i } \geqslant 0 , } \\
 { y _ { i } f ( { \pmb x } _ { i } ) - 1 + \xi _ { i } \geqslant 0 , } \\
 { \alpha _ { i } \left( y _ { i } \dot { f } \left( { \pmb x } _ { i } \right) - 1 + \xi _ { i } \right) = 0 , } \\
 { \xi _ { i } \geqslant 0 , \mu _ { i } \xi _ { i } = 0 . }

\end{array} \right.\tag{6.41}
$$

于是，对任意训练样本 $( x _ { i } , y _ { i } )$ ，总有 $\alpha _ { i } = 0$ 或 $y _ { i } f ( { \pmb x } _ { i } ) = 1 - \xi _ { i }$ .若 $\alpha _ { i } = 0 ,$ 则该样本不会对 ${ f } ( { \pmb x } )$ 有任何影响；若 $\alpha _ { i } > 0 ,$ 则必有 $y _ { i } f ( { \pmb x } _ { i } ) = 1 - \xi _ { i } ,$ 即该样本是支持向量：由式(6.39)可知，若 $\alpha _ { i } < C ,$ 则 $\mu _ { i } > 0 ;$ 进而有 $\xi _ { i } = 0$ ，即该样本恰在最大间隔边界上；若 $\alpha _ { i } = C ,$ 则有 $\mu _ { i } = 0$ ，此时若 $\xi _ { i } \leqslant 1$ 则该样本落在最大间隔内部，若 $\xi _ { i } > 1$ 则该样本被错误分类．由此可看出，软间隔支持向量机的最终模型仅与支持向量有关，即通过采用hinge损失函数仍保持了稀疏性.

那么，能否对式(6.29)使用其他的替代损失函数呢?

可以发现，如果使用对率损失函数 $\ell _ { l o g }$ 来替代式(6.29)中的 $0 / 1$ 损失函数，则几乎就得到了对率回归模型(3.27). 实际上，支持向量机与对率回归的优化目标相近，通常情形下它们的性能也相当．对率回归的优势主要在于其输出具有自然的概率意义，即在给出预测标记的同时也给出了概率，而支持向量机的输出不具有概率意义，欲得到概率输出需进行特殊处理[Platt,2000];此外，对率回归能直接用于多分类任务，支持向量机为此则需进行推广[Hsu and Lin2002].另一方面，从图6.5可看出，hinge损失有一块“平坦”的零区域，这使得支持向量机的解具有稀疏性，而对率损失是光滑的单调递减函数，不能导出类似支持向量的概念，因此对率回归的解依赖于更多的训练样本，其预测开销更大.

---

## 第 149 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { f } \ \Omega ( f ) + C \sum _ { i = 1 } ^ { m } \ell ( f ( \pmb { x } _ { i } ) , y _ { i } ) ,\tag{6.42}
$$

我们还可以把式(6.29)中的 $0 / 1$ 损失函数换成别的替代损失函数以得到其他学习模型，这些模型的性质与所用的替代函数直接相关，但它们具有一个共性：优化目标中的第一项用来描述划分超平面的“间隔”大小，另一项$\textstyle \sum _ { i = 1 } ^ { m } \ell ( f ( { \pmb x } _ { i } ) , y _ { i } )$ 用来表述训练集上的误差，可写为更一般的形式

$$
\operatorname* { m i n } _ { f } \ \Omega ( f ) + C \sum _ { i = 1 } ^ { m } \ell ( f ( \pmb { x } _ { i } ) , y _ { i } ) ,\tag{6.42}
$$

正则化可理解为一种“罚函数法”，即对不希望得到的结果施以惩罚，从而使得优化过程趋向于希望目标.从贝叶斯估计的角度来看，正则化项可认为是提供了模型的先验概率.

参见11.4节.

其中 $\Omega ( f )$ 称为“结构风险”(structural risk)，用于描述模型 $f$ 的某些性质;

参见11.4节.

其中 $\Omega ( f )$ 称为“结构风险”(structural risk)，用于描述模型 $f$ 的某些性质;第二项 $\scriptstyle \sum _ { i = 1 } ^ { m } \ell ( f ( { \pmb x } _ { i } ) , y _ { i } )$ 称为“经验风险”(empirical risk)，用于描述模型与训练数据的契合程度; $C$ 用于对二者进行折中．从经验风险最小化的角度来看， $\Omega ( f )$ 表述了我们希望获得具有何种性质的模型(例如希望获得复杂度较小的模型)，这为引入领域知识和用户意图提供了途径;另一方面，该信息有助于削减假设空间，从而降低了最小化训练误差的过拟合风险．从这个角度来说，式(6.42)称为“正则化”(regularization)问题， $\Omega ( f )$ 称为正则化项，C则称为正则化常数.

42)称为“正则化”(regularization)问题， $\Omega ( f )$ 称为正则化项，C则称为正则化常数.$\mathrm { L } _ { p }$ 范数(norm)是常用的正则化项，其中 $\mathrm { L _ { 2 } }$ 范数 $\lVert \pmb { w } \rVert _ { 2 }$ 倾向于 $\pmb { w }$ 的分量取值尽量均衡，即非零分量个数尽量稠密，而 $\mathrm { L } _ { 0 }$ 范数 $\| \pmb { w } \| _ { 0 }$ 和 $\mathrm { L } _ { 1 }$ 范数 $\| \pmb { w } \| _ { 1 }$ 则倾向于ω的分量尽量稀疏，即非零分量个数尽量少.

6.5 支持向量回归

现在我们来考虑回归问题.给定训练样本 $D = \{ ( { \pmb x } _ { 1 } , y _ { 1 } ) , ( { \pmb x } _ { 2 } , y _ { 2 } ) , . . .

. . ,$ $( x _ { m } , y _ { m } ) \} , y _ { i } \in \mathbb { R }$ 希望学得一个形如式(6.7)的回归模型，使得 ${ f } ( { \pmb x } )$ 与 $_ y$ 尽可能接近, w 和 b是待确定的模型参数.

对样本 $( { \pmb x } , y )$ ,传统回归模型通常直接基于模型输出 $f ( { \pmb x } )$ 与真实输出y之间的差别来计算损失，当且仅当 $f ( { \pmb x } )$ 与y完全相同时，损失才为零．与此不同，支持向量回归(Support Vector Regression, 简称 SVR)假设我们能容忍 $f ( { \pmb x } )$ 与$_ y$ 之间最多有∈的偏差，即仅当 ${ f } ( { \pmb x } )$ 与 $_ y$ 之间的差别绝对值大于∈时才计算损失. 如图6.6所示， 这相当于以 ${ f } ( { \pmb x } )$ 为中心，构建了一个宽度为 $2 \epsilon$ 的间隔带，若训练样本落入此间隔带，则认为是被预测正确的.

---

## 第 150 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\ell _ { \epsilon } ( z ) = \left\{ \begin{array} { l l } { 0 , } & { \mathrm { i f ~ } | z | \leqslant \epsilon ~ ; } \\
 { | z | - \epsilon , } & { \mathrm { o t h e r w i s e } . } \end{array} \right.\tag{6.44}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \substack { w , b , \xi _ { i } , \hat { \xi } _ { i } } } \ \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } ( \xi _ { i } + \hat { \xi } _ { i } )\tag{6.45}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { \pmb { w } , b } \ \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \ell _ { c } \big ( f \big ( \pmb { x } _ { i } \big ) - y _ { i } \big ) \ ,\tag{6.43}
$$

[Source visual] 机器学习 周志华.pdf: 图6.6 支持向量回归示意图.红色显示出 ∈-间隔带，落入其中的样本不计算损失.
Context: 133 于是， SVR 问题可形式化为

[Source visual] 机器学习 周志华.pdf: 图 6.7 ∈-不敏感损失函数
Context: $$
\operatorname* { m i n } _ { \substack { w , b , \xi _ { i } , \hat { \xi } _ { i } } } \ \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } ( \xi _ { i } + \hat { \xi } _ { i } )\tag{6.45}
$$ 134

图6.6 支持向量回归示意图.红色显示出 ∈-间隔带，落入其中的样本不计算损失.

于是， SVR 问题可形式化为

$$
\operatorname* { m i n } _ { \pmb { w } , b } \ \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } \ell _ { c } \big ( f \big ( \pmb { x } _ { i } \big ) - y _ { i } \big ) \ ,\tag{6.43}
$$

其中C为正则化常数， $\ell _ { \epsilon }$ 是图 6.7 所示的 €-不敏感损失(e-insensitive loss) 函数

$$
\ell _ { \epsilon } ( z ) = \left\{ \begin{array} { l l } { 0 , } & { \mathrm { i f ~ } | z | \leqslant \epsilon ~ ; } \\
 { | z | - \epsilon , } & { \mathrm { o t h e r w i s e } . } \end{array} \right.\tag{6.44}
$$

间隔带两侧的松弛程度可有所不同.

\end{array} \right.\tag{6.44}
$$

间隔带两侧的松弛程度可有所不同.

引入松弛变量 $\xi _ { i }$ 和 $\hat { \xi } _ { i }$ 可将式(6.43)重写为

$$
\operatorname* { m i n } _ { \substack { w , b , \xi _ { i } , \hat { \xi } _ { i } } } \ \frac { 1 } { 2 } \| \pmb { w } \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } ( \xi _ { i } + \hat { \xi } _ { i } )\tag{6.45}
$$

图 6.7 ∈-不敏感损失函数

---

## 第 151 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb w } = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) { \pmb x } _ { i } \ ,\tag{6.47}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
0 = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \ ,\tag{6.48}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathrm { s . t . ~ } f ( { \pmb x } _ { i } ) - y _ { i } \leqslant \epsilon + \xi _ { i } ~ , } \\
 & { ~ \quad y _ { i } - f ( { \pmb x } _ { i } ) \leqslant \epsilon + \hat { \xi } _ { i } ~ , } \\
 & { ~ \quad \xi _ { i } \geqslant 0 , ~ \hat { \xi } _ { i } \geqslant 0 ~ , ~ i = 1 , 2 , \ldots , m . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } { \displaystyle \operatorname* { m a x } _ { \alpha , \hat { \alpha } } } & { \displaystyle \sum _ { i = 1 } ^ { m } y _ { i } ( \hat { \alpha } _ { i } - \alpha _ { i } ) - \epsilon ( \hat { \alpha } _ { i } + \alpha _ { i } ) } \\ & { \displaystyle \quad - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) ( \hat { \alpha } _ { j } - \alpha _ { j } ) x _ { i } ^ { \operatorname { T } } x _ { j } } \\ & { \di

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \cal L } ( w , b , \alpha , \hat { \alpha } , \xi , \hat { \xi } , \mu , \hat { \mu } ) } \ ~ } \\ { { \displaystyle = \ \frac { 1 } { 2 } \| w \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } ( \xi _ { i } + \hat { \xi } _ { i } ) - \sum _ { i = 1 } ^ { m } \mu _ { i } \xi _ { i } - \sum _ { i = 1 } ^ { m } \hat { \mu } _ { i } \hat { \xi } _ { i } } \ ~ } \\ { { \displaystyle + \sum _ { i = 1 } ^ { m } \alpha _ { i } \big ( f \left( x _ { i } \right) - y _ { i

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = \hat { \alpha } _ { i } + \hat { \mu } _ { i } \ .\tag{6.50}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
C = \alpha _ { i } + \mu _ { i } \ ,\tag{6.49}
$$

$$
\begin{array} { r l } & { \mathrm { s . t . ~ } f ( { \pmb x } _ { i } ) - y _ { i } \leqslant \epsilon + \xi _ { i } ~ , } \\
 & { ~ \quad y _ { i } - f ( { \pmb x } _ { i } ) \leqslant \epsilon + \hat { \xi } _ { i } ~ , } \\
 & { ~ \quad \xi _ { i } \geqslant 0 , ~ \hat { \xi } _ { i } \geqslant 0 ~ , ~ i = 1 , 2 , \ldots , m . } \end{array}
$$

类似式(6.36),通过引入拉格朗日乘子 $\mu _ { i } \geqslant 0 , \hat { \mu } _ { i } \geqslant 0 , \alpha _ { i } \geqslant 0 , \hat { \alpha } _ { i } \geqslant 0$ 由拉格朗日乘子法可得到式(6.45)的拉格朗日函数

$$
\begin{array} { l } { { \displaystyle { \cal L } ( w , b , \alpha , \hat { \alpha } , \xi , \hat { \xi } , \mu ,

b , \alpha , \hat { \alpha } , \xi , \hat { \xi } , \mu , \hat { \mu } ) } \ ~ } \\
 { { \displaystyle = \ \frac { 1 } { 2 } \| w \| ^ { 2 } + C \sum _ { i = 1 } ^ { m } ( \xi _ { i } + \hat { \xi } _ { i } ) - \sum _ { i = 1 } ^ { m } \mu _ { i } \xi _ { i } - \sum _ { i = 1 } ^ { m } \hat { \mu } _ { i } \hat { \xi } _ { i } } \ ~ } \\
 { { \displaystyle + \sum _ { i = 1 } ^ { m } \alpha _ { i } \big ( f \left( x _ { i } \right) - y _ { i } - \epsilon - \xi _ { i } \big ) + \sum _ { i = 1 } ^ { m } \hat { \alpha } _ { i } \big ( y _ { i } - f \left( x _ { i } \right) - \epsilon - \hat { \xi } _ { i } \big ) ~ . } } \end{array}\tag{6.46}
$$

将式(6.7)代入，再令 $L ( w , b , \alpha , \hat { \alpha } , \xi , \hat { \xi } , \mu , \hat { \mu } )$ 对 ${ w } , b ,

b , \alpha , \hat { \alpha } , \xi , \hat { \xi } , \mu , \hat { \mu } )$ 对 ${ w } , b , \xi _ { i }$ 和 $\hat { \xi } _ { i }$ 的偏导为零可得

$$
{ \pmb w } = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) { \pmb x } _ { i } \ ,\tag{6.47}
$$

$$
0 = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \ ,\tag{6.48}
$$

$$
C = \alpha _ { i } + \mu _ { i } \ ,\tag{6.49}
$$

$$
C = \hat { \alpha } _ { i } + \hat { \mu } _ { i } \ .\tag{6.50}
$$

将式(6.47)-(6.50)代入式(6.46)，即可得到 SVR 的对偶问题

$$
\begin{array} { r l } { \displaystyle \operatorname* { m a x } _ { \alpha ,

46)，即可得到 SVR 的对偶问题

$$
\begin{array} { r l } { \displaystyle \operatorname* { m a x } _ { \alpha , \hat { \alpha } } } & { \displaystyle \sum _ { i = 1 } ^ { m } y _ { i } ( \hat { \alpha } _ { i } - \alpha _ { i } ) - \epsilon ( \hat { \alpha } _ { i } + \alpha _ { i } ) } \\
 & { \displaystyle \quad - \frac { 1 } { 2 } \sum _ { i = 1 } ^ { m } \sum _ { j = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) ( \hat { \alpha } _ { j } - \alpha _ { j } ) x _ { i } ^ { \operatorname { T } } x _ { j } } \\
 & { \displaystyle \mathrm { s . t . } \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) = 0 \ , } \\
 & { \displaystyle \quad 0 \leqslant \alpha _ { i } , \hat { \alpha } _ { i } \leqslant C \ . } \end{array}\tag{6.51}
$$

上述过程中需满足KKT条件，即要求

---

## 第 152 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\left\{ \begin{array} { l l } { \alpha _ { i } ( f ( { x } _ { i } ) - { y } _ { i } - \epsilon - \xi _ { i } ) = 0 , } \\
 { \hat { \alpha } _ { i } ( { y } _ { i } - f ( { x } _ { i } ) - \epsilon - \hat { \xi } _ { i } ) = 0 , } \\
 { \alpha _ { i } \hat { \alpha } _ { i } = 0 , \xi _ { i } \hat { \xi } _ { i } = 0 , } \\
 { ( C - \alpha _ { i } ) \xi _ { i } = 0 , ( C - \hat { \alpha } _ { i } ) \hat { \xi } _ { i } = 0 . } \end{array} \right.\tag{6.52}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( \pmb { x } ) = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \pmb { x } _ { i } ^ { \operatorname { T } } \pmb { x } + b \ .\tag{6.53}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb w } = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \phi ( { \pmb x } _ { i } ) \ .\tag{6.55}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\boldsymbol { b } = y _ { i } + \epsilon - \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \boldsymbol { x } _ { i } ^ { \mathrm { T } } \boldsymbol { x } _ { } ~ .\tag{6.54}
$$

$$
\left\{ \begin{array} { l l } { \alpha _ { i } ( f ( { x } _ { i } ) - { y } _ { i } - \epsilon - \xi _ { i } ) = 0 , } \\
 { \hat { \alpha } _ { i } ( { y } _ { i } - f ( { x } _ { i } ) - \epsilon - \hat { \xi } _ { i } ) = 0 , } \\
 { \alpha _ { i } \hat { \alpha } _ { i } = 0 , \xi _ { i } \hat { \xi } _ { i } = 0 , } \\
 { ( C - \alpha _ { i } ) \xi _ { i } = 0 , ( C - \hat { \alpha } _ { i } ) \hat { \xi } _ { i } = 0 . }

\end{array} \right.\tag{6.52}
$$

可以看出，当且仅当 $f ( { \pmb x } _ { i } ) - y _ { i } - \epsilon - \xi _ { i } = 0$ 时 $\alpha _ { i }$ 能取非零值，当且仅当$y _ { i } - f ( { \pmb x } _ { i } ) - \epsilon - \hat { \xi } _ { i } = 0$ 时 $\hat { \alpha } _ { i }$ 能取非零值.换言之，仅当样本 $( { \pmb x } _ { i } , y _ { i } )$ 不落入∈-间隔带中，相应的 $\alpha _ { i }$ 和 ${ \hat { \alpha } } _ { i }$ 才能取非零值.此外，约束 $f ( \pmb { x } _ { i } ) - y _ { i } - \epsilon - \xi _ { i } = 0$ 和$y _ { i } - f ( { \pmb x } _ { i } ) - \epsilon - \hat { \xi } _ { i } = 0$ 不能同时成立，因此 $\alpha _ { i }$ 和 $\hat { \alpha } _ { i }$ 中至少有一个为零.

将式(6.47)代入(6.7)，则 SVR 的解形如

$$
f ( \pmb { x } ) = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \pmb { x } _ { i } ^ { \operatorname { T } } \pmb { x } + b \ .\tag{6.53}
$$

落在 $\epsilon - \dot { \vert \Xi \vert }$ 隔带中的样本都满足 $\alpha _ { i } = 0 \not \perp \hat { \alpha } _ { i } = 0$

能使式(6.53)中的 $\left( \hat { \alpha } _ { i } - \alpha _ { i } \right) \neq 0$ 的样本即为 SVR的支持向量，它们必落在$\epsilon \mathrm { - }$ 间隔带之外．显然，SVR的支持向量仅是训练样本的一部分，即其解仍具有稀疏性.

由 KKT 条件(6.52)可看出，对每个样本 $( { \pmb x } _ { i } , y _ { i } )$ 都有 $( C - \alpha _ { i } ) \xi _ { i } = 0$ 且$\alpha _ { i } ( f ( { \pmb x } _ { i } ) - y _ { i } - \epsilon - \xi _ { i } ) = 0$ 于是，在得到 $\alpha _ { i }$ 后，若 $0 < \dot { \alpha } _ { i } < C ,$ 则必有 $\xi _ { i } = 0$ 进而有

$$
\boldsymbol { b } = y _ { i } + \epsilon - \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \boldsymbol { x } _ { i } ^ { \mathrm { T } } \boldsymbol { x } _ { } ~ .\tag{6.54}
$$

因此，在求解式(6.51)得到 $\alpha _ { i }$ 后，理论上来说，可任意选取满足 $0 < \alpha _ { i } < C$ 的样本通过式(6.54)求得b. 实践中常采用一种更鲁棒的办法:选取多个(或所有)满足条件 $0 < \alpha _ { i } < C$ 的样本求解b后取平均值.

若考虑特征映射形式(6.19)，则相应的，式(6.47)将形如

$$
{ \pmb w } = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \phi ( { \pmb x } _ { i } ) \ .\tag{6.55}
$$

将式(6.55)代入(6.19)，则SVR 可表示为

---

## 第 153 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
f ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \kappa ( { \pmb x } , { \pmb x } _ { i } ) + b ~ ,\tag{6.56}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) \ .\tag{6.59}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m i n } _ { h \in \mathbb H } \ F ( h ) \ = \ \Omega ( \| h \| _ { \mathbb H } ) + \ell \big ( h ( x _ { 1 } ) , h ( x _ { 2 } ) , \ldots , h ( x _ { m } ) \big )\tag{6.57}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h ^ { * } ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } \alpha _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) \ .\tag{6.58}
$$

$$
f ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } ( \hat { \alpha } _ { i } - \alpha _ { i } ) \kappa ( { \pmb x } , { \pmb x } _ { i } ) + b ~ ,\tag{6.56}
$$

其中 $\kappa ( { \pmb x } _ { i } , { \pmb x } _ { j } ) = \phi ( { \pmb x } _ { i } ) ^ { \mathrm { T } } \phi ( { \pmb x } _ { j } )$ 为核函数.

6.6 核方法

回顾式(6.24)和(6.56)可发现，给定训练样本 $\{ ( \pmb { x } _ { 1 } , y _ { 1 } ) , ( \pmb { x } _ { 2 } , y _ { 2 } ) , \dots ,$ $( x _ { m } , y _ { m } ) \big \}$ ，若不考虑偏移项 $^ { b , }$ 则无论 SVM 还是 ${ \mathrm { S V R } } ,$ 学得的模型总能表示成核函数 $\kappa ( \pmb { x } , \pmb { x } _ { i } )$ 的线性组合.不仅如此，事实上我们有下面这个称为“表示定理”(representer theorem)的更一般的结论:

证明参阅 [Schölkopf andSmola，2002]，其中用到了关于实对称矩阵正定性充要条件的 Mercer 定理.

定理6.2(表示定理) 令H为核函数κ对应的再生核希尔伯特空间， $\| h \| _ { \mathbb { H } }$ 表示H空间中关于h的范数，对于任意单调递增函数 $\Omega : [ 0 , \infty ] \mapsto$ R和任意非负损失函数 $\ell : \mathbb { R } ^ { m } \mapsto [ 0 ,

\infty ] \mapsto$ R和任意非负损失函数 $\ell : \mathbb { R } ^ { m } \mapsto [ 0 , \infty ]$ ，优化问题

$$
\operatorname* { m i n } _ { h \in \mathbb H } \ F ( h ) \ = \ \Omega ( \| h \| _ { \mathbb H } ) + \ell \big ( h ( x _ { 1 } ) , h ( x _ { 2 } ) , \ldots , h ( x _ { m } ) \big )\tag{6.57}
$$

的解总可写为

$$
h ^ { * } ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } \alpha _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) \ .\tag{6.58}
$$

表示定理对损失函数没有限制，对正则化项Ω仅要求单调递增，甚至不要求Ω是凸函数，意味着对于一般的损失函数和正则化项，优化问题(6.57)的最优解 $h ^ { \ast } ( { \pmb x } )$ 都可表示为核函数 $\kappa ( \pmb { x } , \pmb { x } _ { i } )$ 的线性组合;这显示出核函数的巨大威力.

\pmb { x } _ { i } )$ 的线性组合;这显示出核函数的巨大威力.

人们发展出一系列基于核函数的学习方法，统称为“核方法”(kernelmethods). 最常见的，是通过“核化”(即引入核函数)来将线性学习器拓展为非线性学习器.下面我们以线性判别分析为例来演示如何通过核化来对其进行非线性拓展，从而得到“核线性判别分析”(Kernelized Linear DiscriminantAnalysis, 简称 KLDA).

线性判别分析见3.4节.

我们先假设可通过某种映射 $\phi : \mathcal { X } \mapsto \mathbb { F }$ 将样本映射到一个特征空间F，然后在F中执行线性判别分析，以求得

$$
h ( { \pmb x } ) = { \pmb w } ^ { \mathrm { T } } \phi ( { \pmb x } ) \ .\tag{6.59}
$$

---

## 第 154 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } \alpha _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) \ ,\tag{6.64}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mu _ { i } ^ { \phi } = \frac { 1 } { m _ { i } } \sum _ { { \pmb x } \in X _ { i } } \phi ( { \pmb x } ) ~ ,\tag{6.61}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \mu } _ { 1 } = \frac { 1 } { m _ { 1 } } { \bf K } { \bf 1 } _ { 1 } \ ,\tag{6.67}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { S } _ { w } ^ { \phi } = \sum _ { i = 0 } ^ { 1 } \sum _ { \pmb { x } \in X _ { i } } \left( \phi ( \pmb { x } ) - \pmb { \mu } _ { i } ^ { \phi } \right) \left( \phi ( \pmb { x } ) - \pmb { \mu } _ { i } ^ { \phi } \right) ^ { \mathrm { T } } .\tag{6.63}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \pmb w } = \sum _ { i = 1 } ^ { m } \alpha _ { i } \phi ( { \pmb x } _ { i } ) \ .\tag{6.65}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \hat { \mu } } _ { 0 } = { \frac { 1 } { m _ { 0 } } } \mathbf { K } \mathbf { 1 } _ { 0 } \ ,\tag{6.66}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { M } = \left( \hat { \pmb { \mu } } _ { 0 } - \hat { \pmb { \mu } } _ { 1 } \right) \left( \hat { \pmb { \mu } } _ { 0 } - \hat { \pmb { \mu } } _ { 1 } \right) ^ { \mathrm { T } } ,\tag{6.68}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { S } _ { b } ^ { \phi } = ( \pmb { \mu } _ { 1 } ^ { \phi } - \pmb { \mu } _ { 0 } ^ { \phi } ) ( \pmb { \mu } _ { 1 } ^ { \phi } - \pmb { \mu } _ { 0 } ^ { \phi } ) ^ { \mathrm { T } } \ ;\tag{6.62}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { \pmb { w } } J ( \pmb { w } ) = \frac { \pmb { w } ^ { \mathrm { T } } \mathbf { S } _ { b } ^ { \phi } \pmb { w } } { \pmb { w } ^ { \mathrm { T } } \mathbf { S } _ { w } ^ { \phi } \pmb { w } } \mathrm { ~ , ~ }\tag{6.60}
$$

类似于式(3.35), KLDA的学习目标是

$$
\operatorname* { m a x } _ { \pmb { w } } J ( \pmb { w } ) = \frac { \pmb { w } ^ { \mathrm { T } } \mathbf { S } _ { b } ^ { \phi } \pmb { w } } { \pmb { w } ^ { \mathrm { T } } \mathbf { S } _ { w } ^ { \phi } \pmb { w } } \mathrm { ~ , ~ }\tag{6.60}
$$

其中 $\mathbf { S } _ { b } ^ { \phi }$ 和 $\mathbf { S } _ { w } ^ { \phi }$ 分别为训练样本在特征空间F中的类间散度矩阵和类内散度矩阵． 令 $X _ { i }$ 表示第 $i \in \{ 0 , 1 \}$ 类样本的集合，其样本数为 $m _ { i } ;$ 总样本数$m = m _ { 0 } + m _ { 1 }$ .第i类样本在特征空间F中的均值为

$$
\mu _ { i } ^ { \phi } = \frac { 1 } { m _ { i } } \sum _ { { \pmb x } \in X _ { i } } \phi ( { \pmb x } ) ~ ,\tag{6.

\tag{6.61}
$$

两个散度矩阵分别为

$$
\mathbf { S } _ { b } ^ { \phi } = ( \pmb { \mu } _ { 1 } ^ { \phi } - \pmb { \mu } _ { 0 } ^ { \phi } ) ( \pmb { \mu } _ { 1 } ^ { \phi } - \pmb { \mu } _ { 0 } ^ { \phi } ) ^ { \mathrm { T } } \ ;\tag{6.62}
$$

$$
\mathbf { S } _ { w } ^ { \phi } = \sum _ { i = 0 } ^ { 1 } \sum _ { \pmb { x } \in X _ { i } } \left( \phi ( \pmb { x } ) - \pmb { \mu } _ { i } ^ { \phi } \right) \left( \phi ( \pmb { x } ) - \pmb { \mu } _ { i } ^ { \phi } \right) ^ { \mathrm { T } } .\tag{6.63}
$$

通常我们难以知道映射 $\phi$ 的具体形式，因此使用核函数 $\kappa ( \pmb { x } , \pmb { x } _ { i } ) \ =$ $\phi ( \pmb { x } _ { i } ) ^ { \mathrm { T } } \phi ( \pmb { x } )$ 来隐式地表达这个映射和特征空间F.

把 $J ( w )$ 作为式(6.57)中的损失函数 $\ell ,$ 再令 $\Omega \equiv 0$ ，由表示定理，函数 $h ( { \pmb x } )$ 可写为

$$
h ( { \pmb x } ) = \sum _ { i = 1 } ^ { m } \alpha _ { i } \kappa ( { \pmb x } , { \pmb x } _ { i } ) \ ,\tag{6.64}
$$

于是由式(6.59)可得

$$
{ \pmb w } = \sum _ { i = 1 } ^ { m } \alpha _ { i } \phi ( { \pmb x } _ { i } ) \ .\tag{6.65}
$$

$\mathbf { K } \in \mathbb { R } ^ { m \times m }$ 为核函数κ所对应的核矩阵， $( \mathbf { K } ) _ { i j } = \kappa ( \pmb { x } _ { i } , \pmb { x } _ { j } )$ .令 $\mathbf { 1 } _ { i } \in$ $\{ 1 ,

\pmb { x } _ { j } )$ .令 $\mathbf { 1 } _ { i } \in$ $\{ 1 , 0 \} ^ { m \times 1 }$ 为第i类样本的指示向量，即 ${ \bf 1 } _ { i }$ 的第 $j$ 个分量为1当且仅当 $\pmb { x } _ { j } \in X _ { i }$ 否则 ${ \bf 1 } _ { i }$ 的第 $j$ 个分量为 0. 再令

$$
{ \hat { \mu } } _ { 0 } = { \frac { 1 } { m _ { 0 } } } \mathbf { K } \mathbf { 1 } _ { 0 } \ ,\tag{6.66}
$$

$$
\hat { \mu } _ { 1 } = \frac { 1 } { m _ { 1 } } { \bf K } { \bf 1 } _ { 1 } \ ,\tag{6.67}
$$

$$
\mathbf { M } = \left( \hat { \pmb { \mu } } _ { 0 } - \hat { \pmb { \mu } } _ { 1 } \right) \left( \hat { \pmb { \mu } } _ { 0 } - \hat { \pmb { \mu } } _ { 1 } \right) ^ { \mathrm { T } } ,\tag{6.68}
$$

---

## 第 155 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathbf { N } = \mathbf { K } \mathbf { K } ^ { \mathrm { T } } - \sum _ { i = 0 } ^ { 1 } m _ { i } \hat { \pmb { \mu } } _ { i } \hat { \pmb { \mu } } _ { i } ^ { \mathrm { T } } \mathrm { ~ . ~ }\tag{6.69}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname* { m a x } _ { \alpha } J ( \alpha ) = \frac { \alpha ^ { \mathrm { T } } \mathbf { M } \alpha } { \alpha ^ { \mathrm { T } } \mathbf { N } \alpha } \ .\tag{6.70}
$$

$$
\mathbf { N } = \mathbf { K } \mathbf { K } ^ { \mathrm { T } } - \sum _ { i = 0 } ^ { 1 } m _ { i } \hat { \pmb { \mu } } _ { i } \hat { \pmb { \mu } } _ { i } ^ { \mathrm { T } } \mathrm { ~ . ~ }\tag{6.69}
$$

于是，式(6.60)等价为

$$
\operatorname* { m a x } _ { \alpha } J ( \alpha ) = \frac { \alpha ^ { \mathrm { T } } \mathbf { M } \alpha } { \alpha ^ { \mathrm { T } } \mathbf { N } \alpha } \ .\tag{6.70}
$$

求解方法参见3.4节.

m 是样本个数.

显然，使用线性判别分析求解方法即可得到 $\mathbf { \alpha } _ { \mathbf { \alpha } }$ 进而可由式(6.64)得到投影函数 h(x).

6.7 阅读材料

线性核 SVM 迄今仍是文本分类的首选技术.一个重要原因可能是：若将每个单词作为文本数据的一个属性，则该属性空间维数很高，冗余度很大，其描述能力足以将不同文档“打散”.关于打散，参见12.4 节.

支持向量机于 1995 年正式发表 [Cortes and Vapnik, 1995]，由于在文本分类任务中显示出卓越性能[Joachims，1998]，很快成为机器学习的主流技术，并直接掀起了“统计学习”(statistical learning)在 2000 年前后的高潮.但实际上，支持向量的概念早在二十世纪六十年代就已出现，统计学习理论在七十年代就已成型. 对核函数的研究更早， Mercer 定理 [Cristianini and Shawe-Taylor,2000]可追溯到1909年，RKHS则在四十年代就已被研究，但在统计学习兴起后，核技巧才真正成为机器学习的通用基本技术.关于支持向量机和核方法有很多专门书籍和介绍性文章 [Cristianini and Shawe-Taylor, 2000; Burges, 1998;邓乃扬与田英杰, 2009; Schölkopf et al., 1999; Schölkopf and Smola, 2002],统计学习理论则可参阅 [Vapnik, 1995, 1998, 1999].

支持向量机的求解通常是借助于凸优化技术 [Boyd and Vandenberghe,2004]. 如何提高效率，使 SVM能适用于大规模数据一直是研究重点． 对线性核SVM 已有很多成果，例如基于割平面法(cutting plane algorithm)的 SVMperf具有线性复杂度 [Joachims, 2006]，基于随机梯度下降的 Pegasos 速度甚至更快 [Shalev-Shwartz et al., 2011]，而坐标下降法则在稀疏数据上有很高的效率[Hsieh et al., 2008]. 非线性核 SVM 的时间复杂度在理论上不可能低于 $O ( m ^ { 2 } )$ 因此研究重点是设计快速近似算法，如基于采样的 CVM [Tsang et al., 2006]、基于低秩逼近的 Nyström 方法 [Williams and Seeger, 2001]、基于随机傅里叶特征的方法 [Rahimi and Recht, 2007]等. 最近有研究显示，当核矩阵特征值有很大差别时， Nyström 方法往往优于随机傅里叶特征方法 [Yang et al., 2012].

支持向量机是针对二分类任务设计的，对多分类任务要进行专门的推广[Hsu and Lin, 2002]，对带结构输出的任务也已有相应的算法 [Tsochantaridiset al., 2005]. 支持向量回归的研究始于 [Drucker et al.,1997]，[Smola andSchölkopf, 2004]给出了一个较为全面的介绍.

---

## 第 156 页

核函数直接决定了支持向量机与核方法的最终性能，但遗憾的是，核函数的选择是一个未决问题.多核学习(multiple kernel learning) 使用多个核函数并通过学习获得其最优凸组合作为最终的核函数 [Lanckriet et al., 2004; Bach etal.,2004]，这实际上是在借助集成学习机制.

替代损失函数在机器学习中被广泛使用. 但是，通过求解替代损失函数得到的是否仍是原问题的解？这在理论上称为替代损失的“一致性”(consistency)问题.[Vapnik and Chervonenkis，1991] 给出了基于替代损失进行经验风险最小化的一致性充要条件，[Zhang， 2004]证明了几种常见凸替代损失函数的一致性.

SVM 已有很多软件包，比较著名的有 LIBSVM [Chang and Lin, 2011] 和LIBLINEAR [Fan et al., 2008] 等.

集成学习参见第8章.

一致性亦称“相合性”

---

## 第 157 页

习题

6.1 试证明样本空间中任意点 x 到超平面(ω,b) 的距离为式(6.2).

试使用LIBSVM，在西瓜数据集3.0α上分别用线性核和高斯核训练一个SVM，并比较其支持向量的差别.

.3 选择两个UCI数据集，分别用线性核和高斯核训练一个 SVM，并与BP神经网络和 C4.5决策树进行实验比较

6.4试讨论线性判别分析与线性核支持向量机在何种条件下等价.

6.5试述高斯核 SVM与RBF 神经网络之间的联系.

6.6 试析 SVM 对噪声敏感的原因.

6.7 试给出式(6.52)的完整 KKT 条件.

6.8 以西瓜数据集3.0α的“密度”为输入，“含糖率”为输出，试使用LIBSVM 训练一个 SVR.

6.9试使用核技巧推广对率回归，产生“核对率回归”.

6.10\*.试设计一个能显著减少SVM中支持向量的数目而不显著降低泛化性能的方法.

LIBSVM 见 http://www.

LIBSVM 见 http://www. 6.2csie.ntu.edu.tw/\~cjlin/libsvm/.西瓜数据集 3.0α见 p.89的表4.5.UCI 数据集见 6.3http://archive.ics.uci.edu/ml/.

---

## 第 158 页

参考文献

邓乃扬与田英杰.(2009). 支持向量机：理论、算法与拓展.科学出版社，北京.
Bach, R. R., G. R. G. Lanckriet, and M. I. Jordan. (2004). "Multiple kernel learning, conic duality, and the SMO algorithm." In Proceedings of the 21st International Conference on Machine Learning (ICML), 6–13, Banff, Canada.
Boyd, S. and L. Vandenberghe. (2004). Convex Optimization. Cambridge University Press, Cambridge, UK.
Burges, C. J. C. (1998). "A tutorial on support vector machines for pattern recognition." Data Mining and Knowledge Discovery, 2(1):121–167.
Chang, C.-C. and C.-J. Lin. (2011). "LIBSVM: A library for support vector machines." ACM Transactions on Intelligent Systems and Technology, 2(3): 27.
Cortes, C. and V. N. Vapnik. (1995). "Support vector networks." Machine Learning, 20(3):273–297.
Cristianini, N. and J. Shawe-Taylor. (2000). An Introduction to Support Vector Machines and Other Kernel-Based Learning Methods. Cambridge University Press, Cambridge, UK.
Drucker, H., C. J. C. Burges, L. Kaufman, A. J. Smola, and V. Vapnik. (1997). "Support vector regression machines."

Drucker, H., C. J. C. Burges, L. Kaufman, A. J. Smola, and V. Vapnik. (1997). "Support vector regression machines." In Advances in Neural Information Processing Systems 9 (NIPS) (M. C. Mozer, M. I. Jordan, and T. Petsche, eds.), 155–161, MIT Press, Cambridge, MA.
Fan, R.-E., K.-W. Chang, C.-J. Hsieh, X.-R. Wang, and C.-J. Lin. (2008). "LIBLINEAR: A library for large linear classification." Journal of Machine Learning Research, 9:1871–1874.
Hsieh, C.-J., K.-W. Chang, C.-J. Lin, S. S. Keerthi, and S. Sundararajan. (2008). “A dual coordinate descent method for large-scale linear SVM." In Proceedings of the 25th International Conference on Machine Learning (ICML), 408–415, Helsinki, Finland.
Hsu, C.-W. and C.-J. Lin. (2002). "A comparison of methods for multi-class support vector machines." IEEE Transactions on Neural Networks, 13(2): 415-425.

---

## 第 159 页

Joachims, T. (1998). "Text classification with support vector machines: Learning with many relevant features." In Proceedings of the 10th European Conference on Machine Learning (ECML), 137–142, Chemnitz, Germany.
· Joachims, T. (2006). "Training linear SVMs in linear time." In Proceedings of the 12th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining (KDD), 217–226, Philadelphia, PA.
Lanckriet, G. R. G., N. Cristianini, and M. I. Jordan P. Bartlett, L. El Ghaoui. (2004). "Learning the kernel matrix with semidefinite programming." Journal of Machine Learning Research, 5:27–72.
Osuna, E., R. Freund, and F. Girosi. (1997). "An improved training algorithm for support vector machines." In Proceedings of the IEEE Workshop on Neural Networks for Signal Processing (NNSP), 276–285, Amelia Island, FL.
Platt, J. (1998). "Sequential minimal optimization: A fast algorithm for training support vector machines." Technical Report MSR-TR-98-14, Microsoft Research.
Platt, J. (2000). "Probabilities for (SV) machines." In Advances in Large Margin Classifiers (A. Smola, P. Bartlett, B. Schölkopf, and D. Schuurmans, eds.), 61–74, MIT Press, Cambridge, MA.
Rahimi, A. and B. Recht. (2007). "Random features for large-scale kernel machines."

), 61–74, MIT Press, Cambridge, MA.
Rahimi, A. and B. Recht. (2007). "Random features for large-scale kernel machines." In Advances in Neural Information Processing Systems 20 (NIPS) (J.C. Platt, D. Koller, Y. Singer, and S. Roweis, eds.), 1177–1184, MIT Press, Cambridge, MA.
Schölkopf, B., C. J. C. Burges, and A. J. Smola, eds. (1999). Advances in Kernel Methods: Support Vector Learning. MIT Press, Cambridge, MA.
Schölkopf, B. and A. J. Smola, eds. (2002). Learning with Kernels: Support Vector Machines, Regularization, Optimization and Beyond. MIT Press, Cambridge, MA.
Shalev-Shwartz, S., Y. Singer, N. Srebro, and A. Cotter. (2011). "Pegasos: Primal estimated sub-gradient solver for SVM." Mathematical Programming, 127(1):3–30.
Smola, A. J. and B. Schölkopf. (2004). “A tutorial on support vector regression." Statistics and Computing, 14(3):199–222.

---

## 第 160 页

Tsang, I. W., J. T. Kwok, and P. Cheung. (2006). "Core vector machines: Fast SVM training on very large data sets." Journal of Machine Learning Research, 6:363–392.
Tsochantaridis, I., T. Joachims, T. Hofmann, and Y. Altun. (2005). "Large margin methods for structured and interdependent output variables." Journal of Machine Learning Research, 6:1453–1484.
Vapnik, V. N. (1995). The Nature of Statistical Learning Theory. Springer, New York, NY.
Vapnik, V. N. (1998). Statistical Learning Theory. Wiley, New York, NY.
Vapnik, V. N. (1999). "An overview of statistical learning theory." IEEE Transactions on Neural Networks, 10(5):988–999.
Vapnik, V. N. and A. J. Chervonenkis. (1991). "The necessary and sufficient conditions for consistency of the method of empirical risk." Pattern Recognition and Image Analysis, 1(3):284–305.
Williams, C. K. and M. Seeger. (2001). "Using the Nyström method to speed up kernel machines." In Advances in Neural Information Processing Systems 13 (NIPS) (T. K. Leen, T. G. Dietterich, and V. Tresp, eds.), 682–688, MIT Press, Cambridge, MA.
Yang, T.-B., Y.-F. Li, M. Mahdavi, R. Jin, and Z.-H. Zhou.

), 682–688, MIT Press, Cambridge, MA.
Yang, T.-B., Y.-F. Li, M. Mahdavi, R. Jin, and Z.-H. Zhou. (2012), "Nyström method vs random Fourier features: A theoretical and empirical comparison." In Advances in Neural Information Processing Systems 25 (NIPS) (P. Bartlett, F. C. N. Pereira, C. J. C. Burges, L. Bottou, and K. Q. Weinberger, eds.), 485–493, MIT Press, Cambridge, MA.
Zhang, T. (2004). "Statistical behavior and consistency of classification methods based on convex risk minimization (with discussion)." Annals of Statistics, 32(5):56–85.

---

## 第 161 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 弗拉基米尔·瓦普尼克(Vladimir N. Vapnik, 1936—)是杰出的数学家、统计学家、计算机科学家．他出生于苏联，1958年在乌兹别克国立大学获数学硕士学位，1964年在莫斯科控制科学学院获统计学博士学位，此后一直在该校工作并担任计算机系主任． 1990年(苏联解体的前一年)他 离开苏联来到新泽西州的美国电话电报公司贝尔实验室工作，1995年发表了最初的 SVM 文章.当时神经网络正当红，因此这篇文章被权威期刊 MachineLearning要求以“支持向量网络”的名义发表.

[图像描述] part01_bc1c433a7b8a8035c1c731ab00f6377eef9cfa927f8316fef4bbf377637078ac.jpg

黑白人物肖像：画面为一位深色的男性半身像，头部与肩部接近剪影，面部细节不清，背景为浅色，照片四周有粗黑边框。

休息一会儿

小故事：统计学习理论之父弗拉基米尔·瓦普尼克

弗拉基米尔·瓦普尼克(Vladimir N. Vapnik, 1936—)是杰出的数学家、统计学家、计算机科学家．他出生于苏联，1958年在乌兹别克国立大学获数学硕士学位，1964年在莫斯科控制科学学院获统计学博士学位，此后一直在该校工作并担任计算机系主任． 1990年(苏联解体的前一年)他



离开苏联来到新泽西州的美国电话电报公司贝尔实验室工作，1995年发表了最初的 SVM 文章.当时神经网络正当红，因此这篇文章被权威期刊 MachineLearning要求以“支持向量网络”的名义发表.

SVM的确与神经网络有密切联系：若将隐层神经元数设置为训练样本数，且每个训练样本对应一个神经元中心，则以高斯径向基函数为激活函数的RBF 网络(参见 5.5.1 节)恰与高斯核 SVM 的预测函数相同.

实际上，瓦普尼克在1963年就已提出了支持向量的概念，1968年他与另一位苏联数学家A. Chervonenkis 提出了以他们两人的姓氏命名的“VC 维”，1974年又提出了结构风险最小化原则，使得统计学习理论在二十世纪七十年代就已成型．但这些工作主要是以俄文发表的，直到瓦普尼克随着东欧剧变和苏联解体导致的苏联科学家移民潮来到美国，这方面的研究才在西方学术界引起重视，统计学习理论、支持向量机、核方法在二十世纪末大红大紫.

瓦普尼克2002年离开美国电话电报公司加入普林斯顿的NEC实验室，2014年加盟脸书(Facebook)公司人工智能实验室． 1995年之后他还在伦敦大学、哥伦比亚大学等校任教授.据说瓦普尼克在苏联根据一本字典自学了英语及其发音.

他有一句名言被广为传诵：“Nothing is more practical than a goodtheory."

---

## 第 162 页

[Unsearchable PDF page 162]

---

## 第 163 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R ( c _ { i } \mid \pmb { x } ) = \sum _ { j = 1 } ^ { N } \lambda _ { i j } P ( c _ { j } \mid \pmb { x } ) ~ .\tag{7.1}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R \left( h \right) = \mathbb { E } _ { \pmb { x } } \left[ R \left( h \left( \pmb { x } \right) \mid \pmb { x } \right) \right] .\tag{7.2}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r } { h ^ { * } ( \pmb { x } ) = \underset { c \in \mathcal { V } } { \arg \operatorname* { m i n } } R ( c \mid \pmb { x } ) ~ , } \end{array}\tag{7.3}
$$

第7章 贝叶斯分类器

7.1 贝叶斯决策论

贝叶斯决策论(Bayesian decision theory)是概率框架下实施决策的基本方法.对分类任务来说，在所有相关概率都已知的理想情形下，贝叶斯决策论考虑如何基于这些概率和误判损失来选择最优的类别标记.下面我们以多分类任务为例来解释其基本原理.

假设有N种可能的类别标记，即 $\mathcal { Y } = \{ c _ { 1 } , c _ { 2 } , \ldots , c _ { N } \} , \lambda _ { i j }$ 是将一个真实标记为 $c _ { j }$ 的样本误分类为 $c _ { i }$ 所产生的损失.基于后验概率 $P ( c _ { i } \mid \pmb { x } )$ 可获得将样本 x 分类为 $c _ { i }$ 所产生的期望损失(expected loss)，即在样本 x上的“条件风险”(conditional risk)

决策论中将“期望损 失”称为“风险”(risk).

$$
R ( c _ { i } \mid \pmb { x } ) = \sum _ { j = 1 } ^ { N } \lambda _ { i j } P ( c _ { j } \mid \pmb { x } ) ~ .\tag{7.1}
$$

我们的任务是寻找一个判定准则 $h : \mathcal { X } \mapsto \mathcal { Y }$ 以最小化总体风险

$$
R \left( h \right) = \mathbb { E } _ { \pmb { x } } \left[ R \left( h \left( \pmb { x } \right) \mid \pmb { x } \right) \right] .\tag{7.2}
$$

显然，对每个样本 ${ \mathbf { * } } ,$ 若h能最小化条件风险 $R ( h ( { \boldsymbol { \mathbf { x } } } ) \mid { \boldsymbol { \mathbf { x } } } )$ ，则总体风险 $R ( h )$ 也将被最小化.

这就产生了贝叶斯判定准则(Bayes decision rule)：为最小化总体风险，只需在每个样本上选择那个能使条件风险 $R ( c \mid { \dot { \mathbf { x } } } )$ 最小的类别标记，即

$$
\begin{array} { r } { h ^ { * } ( \pmb { x } ) = \underset { c \in \mathcal { V } } { \arg \operatorname* { m i n } } R ( c \mid \pmb { x } ) ~ , } \end{array}\tag{7.3}
$$

此时， $h ^ { * }$ 称为贝叶斯最优分类器(Bayes optimal classifier)，与之对应的总体风$R ( h ^ { * } )$ 称为贝叶斯风险(Bayes risk). $1 - . R ( h ^ { * } )$ 反映了分类器所能达到的最好性能，即通过机器学习所能产生的模型精度的理论上限.

错误率对应于 0/1 损失函数，参见第6章.

具体来说,若目标是最小化分类错误率,则误判损失 $\lambda _ { i j }$ 可写为

---

## 第 164 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
R ( c \mid { \pmb x } ) = 1 - P ( c \mid { \pmb x } ) ~ ,\tag{7.5}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c \mid \pmb { x } ) = \frac { P ( c ) P ( \pmb { x } \mid c ) } { P ( \pmb { x } ) } \ : ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\lambda _ { i j } = { \left\{ \begin{array} { l l } { 0 , } & { { \mathrm { i f ~ } } i = j \ ; } \\
 { 1 , } & { { \mathrm { o t h e r w i s e } } , } \end{array} \right. }\tag{7.4}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h ^ { * } ( { \pmb x } ) = \arg \operatorname* { m a x } _ { c \in \mathcal { V } } P ( c \mid { \pmb x } ) ~ ,\tag{7.6}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c \mid \pmb { x } ) = \frac { P ( \pmb { x } , c ) } { P ( \pmb { x } ) } ~ .\tag{7.8}
$$

$$
\lambda _ { i j } = { \left\{ \begin{array} { l l } { 0 , } & { { \mathrm { i f ~ } } i = j \ ; } \\
 { 1 , } & { { \mathrm { o t h e r w i s e } } , } \end{array} \right. }\tag{7.4}
$$

此时条件风险

$$
R ( c \mid { \pmb x } ) = 1 - P ( c \mid { \pmb x } ) ~ ,\tag{7.5}
$$

于是，最小化分类错误率的贝叶斯最优分类器为

$$
h ^ { * } ( { \pmb x } ) = \arg \operatorname* { m a x } _ { c \in \mathcal { V } } P ( c \mid { \pmb x } ) ~ ,\tag{7.6}
$$

即对每个样本 ${ \mathbf { * } } ,$ 选择能使后验概率 $P ( c \mid \pmb { x } )$ 最大的类别标记.

注意，这只是从概率框架的角度来理解机器学习；事实上很多机器学习技术无须准确估计出后验概率就能准确进行分类.

不难看出，欲使用贝叶斯判定准则来最小化决策风险，首先要获得后验概率 $P ( c \mid \pmb { x } )$ ．然而，在现实任务中这通常难以直接获得.从这个角度来看，机器学习所要实现的是基于有限的训练样本集尽可能准确地估计出后验概率$P ( c \mid \pmb { x } )$ .大体来说，主要有两种策略：给定 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { x } } } ,$ 可通过直接建模 $P ( c \mid \pmb { x } )$ 来预测 $^ { c , }$ 这样得到的是“判别式模型”(discriminative models)；也可先对联合概率分布 $P ( \pmb { x } , c )$ 建模，然后再由此获得 $P ( c \mid { \pmb x } )$ ，这样得到的是“生成式模型”(generative models).

显然，前面介绍的决策树、BP神经网络、支持向量机等，都可归入判别式模型的范畴.对生成式模型来说，必然考虑

(7.7)

基于贝叶斯定理， $P ( c \mid \pmb { x } )$ 可写为

$$
P ( c \mid \pmb { x } ) = \frac { P ( \pmb { x } , c ) } { P ( \pmb { x } ) } ~ .\tag{7.8}
$$

$$
P ( c \mid \pmb { x } ) = \frac { P ( c ) P ( \pmb { x } \mid c ) } { P ( \pmb { x } ) } \ : ,
$$

为便于讨论，我们假设所有属性均为离散型，对连续属性，可将概率质量函数 $P ( \cdot )$ 换成概率密度函·数 $p ( \cdot )$

$P ( { \pmb x } )$ 对所有类标记均相同.

其中， $P ( c )$ 是类“先验”(prior)概率； $P ( { \pmb x } \mid c )$ 是样本 x 相对于类标记 c 的类条件概率(class-conditional probability)，或称为“似然”(likelihood); $P ( { \pmb x } )$ 是用于归一化的“证据”(evidence)因子．对给定样本 ${ \mathbf { } } ^ { \mathbf { } } \mathbf { { \mathbf { x } } } ,$ 证据因子 $P ( { \pmb x } )$ 与类标记无关，因此估计 $P ( c \mid \pmb { x } )$ 的问题就转化为如何基于训练数据D来估计先验$P ( c )$ 和似然 $P ( { \pmb x } \mid c )$

类先验概率 $P ( c )$ 表达了样本空间中各类样本所占的比例，根据大数定律.当训练集包含充足的独立同分布样本时， $P ( c )$ 可通过各类样本出现的频率来进行估计.

对类条件概率 $P ( { \pmb x } \mid c )$ 来说，由于它涉及关于x所有属性的联合概率，直

---

## 第 165 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( D _ { c } \mid \pmb \theta _ { c } ) = \prod _ { \pmb x \in D _ { c } } P ( \pmb x \mid \pmb \theta _ { c } ) \ .\tag{7.9}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \cal L } { \cal L } ( \pmb { \theta } _ { c } ) = \log { \cal P } ( D _ { c } \mid \pmb { \theta } _ { c } ) } } \\
 { ~ = \langle \displaystyle \sum _ { \pmb { x } \in { \cal D } _ { c } } \log { \cal P } ( \pmb { x } \mid \pmb { \theta } _ { c } ) ~ , } \end{array}\tag{7.10}
$$

参见7.3节.

接根据样本出现的频率来估计将会遇到严重的困难.例如，假设样本的d个属性都是二值的，则样本空间将有 $2 ^ { d }$ 种可能的取值，在现实应用中，这个值往往远大于训练样本数 $m ,$ 也就是说，很多样本取值在训练集中根本没有出现，直接使用频率来估计 $P ( { \pmb x } \mid c )$ 显然不可行，因为“未被观测到”与“出现概率为零”通常是不同的.

7.2 极大似然估计

连续分布下为概率密度函数 p(x | c).

7.2 极大似然估计

连续分布下为概率密度函数 p(x | c).

估计类条件概率的一种常用策略是先假定其具有某种确定的概率分布形式，再基于训练样本对概率分布的参数进行估计．具体地，记关于类别c的类条件概率为 $P ( { \pmb x } \mid c )$ ，假设 $P ( { \pmb x } \mid c )$ 具有确定的形式并且被参数向量 $\pmb { \theta } _ { c }$ 唯一确定，则我们的任务就是利用训练集D估计参数 $\pmb { \theta } _ { c } .$ 为明确起见，我们将 $P ( { \pmb x } \mid c )$ 记为 $P ( \pmb { x } \mid \pmb { \theta } _ { c } )$

从二十世纪二三十年代开始出现了频率主义学派和贝叶斯学派的争论，至今仍在继续.两派在很多重要问题上观点不同，甚至在对概率的基本解释上就有分歧.有兴趣的读者可参阅[Efron，2005;Samaniego, 2010].

事实上，概率模型的训练过程就是参数估计(parameter estimation)过程.对于参数估计，统计学界的两个学派分别提供了不同的解决方案:频率主义学派(Frequentist)认为参数虽然未知，但却是客观存在的固定值，因此，可通过优化似然函数等准则来确定参数值；贝叶斯学派(Bayesian)则认为参数是未观察到的随机变量，其本身也可有分布，因此，可假定参数服从一个先验分布，然后基于观测到的数据来计算参数的后验分布.本节介绍源自频率主义学派的极大似然估计(Maximum Likelihood Estimation，简称 MLE)，这是根据数据采样来估计概率分布参数的经典方法.

亦称“极大似然法”

令 $D _ { c }$ 表示训练集D中第c类样本组成的集合，假设这些样本是独立同分布的，则参数 $\pmb { \theta } _ { c }$ 对于数据集 $D _ { c }$ 的似然是

$$
P ( D _ { c } \mid \pmb \theta _ { c } ) = \prod _ { \pmb x \in D _ { c } } P ( \pmb x \mid \pmb \theta _ { c } ) \ .\tag{7.9}
$$

对 $\pmb { \theta } _ { c }$ 进行极大似然估计，就是去寻找能最大化似然 $P ( D _ { c } \mid \pmb { \theta } _ { c } )$ 的参数值 $\hat { \pmb { \theta } } _ { c }$ 直观上看，极大似然估计是试图在 $\pmb { \theta } _ { c }$ 所有可能的取值中，找到一个能使数据出现的“可能性”最大的值.

式(7.9)中的连乘操作易造成下溢，通常使用对数似然(log-likelihood)

$$
\begin{array} { l } { { \displaystyle { \cal L } { \cal L } ( \pmb { \theta } _ { c } ) = \log { \cal P } ( D _ { c } \mid \pmb { \theta } _ { c } ) } } \\
 { ~ = \langle \displaystyle \sum _ { \pmb { x } \in { \cal D } _ { c } } \log { \cal P } ( \pmb { x } \mid \pmb { \theta } _ { c } ) ~ , } \end{array}\tag{7.10}
$$

---

## 第 166 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \pmb { \theta } } _ { c } = \arg \operatorname* { m a x } _ { \pmb { \theta } _ { c } } L L ( \pmb { \theta } _ { c } ) \ .\tag{7.11}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c \mid \mathbf { \em x } ) = { \frac { P ( c ) P ( \mathbf { \em x } \mid c ) } { P ( \mathbf { \em x } ) } } = { \frac { P ( c ) } { P ( \mathbf { \em x } ) } } \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c ) ~ ,\tag{7.14}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \pmb { \mu } } _ { c } = \frac { 1 } { | D _ { c } | } \sum _ { \pmb { x } \in D _ { c } } { \pmb { x } } \ ,\tag{7.12}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { \pmb \sigma } _ { c } ^ { 2 } = \frac { 1 } { | D _ { c } | } \sum _ { { \pmb x } \in D _ { c } } ( { \pmb x } - \hat { \pmb \mu } _ { c } ) ( { \pmb x } - \hat { \pmb \mu } _ { c } ) ^ { \mathrm { T } } \mathrm { ~ . ~ }\tag{7.13}
$$

此时参数 $\pmb { \theta } _ { c }$ 的极大似然估计 $\hat { \pmb { \theta } } _ { c }$ 为

$$
\hat { \pmb { \theta } } _ { c } = \arg \operatorname* { m a x } _ { \pmb { \theta } _ { c } } L L ( \pmb { \theta } _ { c } ) \ .\tag{7.11}
$$

N为正态分布，参见附录 C.1.7.

例如，在连续属性情形下，假设概率密度函数 $p ( \pmb { x } \mid c ) \sim \mathcal { N } ( \pmb { \mu _ { c } } , \pmb { \sigma _ { c } ^ { 2 } } )$ ，则参数$\dot { \pmb { \mu } } _ { c }$ 和 $\sigma _ { c } ^ { 2 }$ 的极大似然估计为

$$
\hat { \pmb { \mu } } _ { c } = \frac { 1 } { | D _ { c } | } \sum _ { \pmb { x } \in D _ { c } } { \pmb { x } } \ ,\tag{7.12}
$$

$$
\hat { \pmb \sigma } _ { c } ^ { 2 } = \frac { 1 } { | D _ { c } | } \sum _ { { \pmb x } \in D _ { c } } ( { \pmb x } - \hat { \pmb \mu } _ { c } ) ( { \pmb x } - \hat { \pmb \mu } _ { c } ) ^ { \mathrm { T } } \mathrm { ~ .

~ }\tag{7.13}
$$

也就是说，通过极大似然法得到的正态分布均值就是样本均值，方差就是$( { \pmb x } - \hat { \pmb \mu } _ { c } ) ( { \pmb x } - \hat { \pmb \mu } _ { c } ) ^ { \mathrm { T } }$ 的均值，这显然是一个符合直觉的结果.在离散属性情形下，也可通过类似的方式估计类条件概率.

需注意的是，这种参数化的方法虽能使类条件概率估计变得相对简单，但估计结果的准确性严重依赖于所假设的概率分布形式是否符合潜在的真实数据分布.在现实应用中，欲做出能较好地接近潜在真实分布的假设，往往需在一定程度上利用关于应用任务本身的经验知识，否则若仅凭“猜测”来假设概率分布形式，很可能产生误导性的结果.

7.3 朴素贝叶斯分类器

基于有限训练样本直接估计联合概率，在计算上将会遭遇组合爆炸问题在数据上将会遭遇样本稀疏问题；属性数越多，问题越严重.

不难发现，基于贝叶斯公式(7.8)来估计后验概率 $P ( c \mid \pmb { x } )$ 的主要困难在于：类条件概率 $P ( { \pmb x } \mid c )$ 是所有属性上的联合概率，难以从有限的训练样本直接估计而得. 为避开这个障碍，朴素贝叶斯分类器(naive Bayes classifier)采用了“属性条件独立性假设”(attribute conditional independence assumption):对已知类别，假设所有属性相互独立.换言之，假设每个属性独立地对分类结果发生影响.

基于属性条件独立性假设，式(7.8)可重写为

$$
P ( c \mid \mathbf { \em x } ) = { \frac { P ( c ) P ( \mathbf { \em x } \mid c ) } { P ( \mathbf { \em x } ) } } = { \frac { P ( c ) } { P ( \mathbf { \em x } ) } } \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c ) ~ ,\tag{7.14}
$$

---

## 第 167 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c ) = \frac { | D _ { c } | } { | D | } .\tag{7.16}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \hbar \neq \infty , \infty , \infty , \infty , \ 
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
h _ { n b } ( \pmb x ) = \arg \operatorname* { m a x } _ { c \in \mathcal { V } } P ( c ) \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c ) \ ,\tag{7.15}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
p ( x _ { i } \mid c ) = { \frac { 1 } { { \sqrt { 2 \pi } } \sigma _ { c , i } } } \exp \left( - { \frac { ( x _ { i } - \mu _ { c , i } ) ^ { 2 } } { 2 \sigma _ { c , i } ^ { 2 } } } \right) ~ .\tag{7.18}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: 下面我们用西瓜数据集3.0训练一个朴素贝叶斯分类器，对测试例“测1”进行分类： 首先估计类先验概率 $P ( c )$ ，显然有
Structured table: <table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>测1</td>
<td>青绿</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.697</td>
<td>0.460</td>
<td>?</td>
</tr>
</table>

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \# \ 7 \mathbb { A } = \frac { \mathtt { H } } { \mathtt { A } \mathtt { E } } ) = \frac { 8 } { 1 7 } \approx 0 . 4 7 1 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { i } \mid c ) = \frac { \left| D _ { c , x _ { i } } \right| } { \left| D _ { c } \right| } .\tag{7.17}
$$

[图像描述] part01_66960e33d5453c1952f094dea28673090a6e05133ee4799cefb022a394fb2333.jpg

一行数据表：表头依次为编号、色泽、根蒂、敲声、纹理、脐部、触感、密度、含糖率、好瓜；数据行标注「测1」，取值依次为青绿、蜷缩、浊响、清晰、凹陷、硬滑，数值 0.697 与 0.460，最后一列为「?」，表示待判别的样例。

$x _ { i }$ 实际上是一个“属性-值”对，例如“色泽=青绿”.为便于讨论，在上下文明确时，有时我们用 $x _ { i }$ 表示第 i个属性对应的变量(如“色泽”)，有时直接用其指代x在第i个属性上的取值(如“青绿”).

其中 d为属性数目， $x _ { i }$ 为x在第i 个属性上的取值.

由于对所有类别来说 $P ( { \pmb x } )$ 相同，因此基于式(7.6)的贝叶斯判定准则有

$$
h _ { n b } ( \pmb x ) = \arg \operatorname* { m a x } _ { c \in \mathcal { V } } P ( c ) \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c ) \ ,\tag{7.

\tag{7.15}
$$

这就是朴素贝叶斯分类器的表达式

显然，朴素贝叶斯分类器的训练过程就是基于训练集D来估计类先验概率$P ( c )$ ，并为每个属性估计条件概率 $P ( x _ { i } \mid c )$

令 $D _ { c }$ 表示训练集D中第c类样本组成的集合，若有充足的独立同分布样本，则可容易地估计出类先验概率

$$
P ( c ) = \frac { | D _ { c } | } { | D | } .\tag{7.16}
$$

对离散属性而言，令 $D _ { c , x _ { i } }$ 表示 $D _ { c }$ 中在第i个属性上取值为 $x _ { i }$ 的样本组成的集合，则条件概率 $P ( x _ { i } \mid c )$ 可估计为

$$
P ( x _ { i } \mid c ) = \frac { \left| D _ { c , x _ { i } } \right| } { \left| D _ { c } \right| } .\tag{7.17}
$$

对连续属性可考虑概率密度函数，假定 $p ( x _ { i } \mid c ) \sim \mathcal { N } ( \mu _ { c ,

17}
$$

对连续属性可考虑概率密度函数，假定 $p ( x _ { i } \mid c ) \sim \mathcal { N } ( \mu _ { c , i } , \sigma _ { c , i } ^ { 2 } )$ ，其中 $\mu _ { c , i }$ 和 $\sigma _ { c , i } ^ { 2 }$ 分别是第c类样本在第i个属性上取值的均值和方差，则有

$$
p ( x _ { i } \mid c ) = { \frac { 1 } { { \sqrt { 2 \pi } } \sigma _ { c , i } } } \exp \left( - { \frac { ( x _ { i } - \mu _ { c , i } ) ^ { 2 } } { 2 \sigma _ { c , i } ^ { 2 } } } \right) ~ .\tag{7.18}
$$

西瓜数据集 3.0 见 p.84表 4.3.

i } ^ { 2 } } } \right) ~ .\tag{7.18}
$$

西瓜数据集 3.0 见 p.84表 4.3.

下面我们用西瓜数据集3.0训练一个朴素贝叶斯分类器，对测试例“测1”进行分类：

<table><tr><td>编号</td>
<td>色泽</td>
<td>根蒂</td>
<td>敲声</td>
<td>纹理</td>
<td>脐部</td>
<td>触感</td>
<td>密度</td>
<td>含糖率</td>
<td>好瓜</td>
</tr>
<tr><td>测1</td>
<td>青绿</td>
<td>蜷缩</td>
<td>浊响</td>
<td>清晰</td>
<td>凹陷</td>
<td>硬滑</td>
<td>0.697</td>
<td>0.460</td>
<td>?</td>
</tr>
</table>

首先估计类先验概率 $P ( c )$ ，显然有

$$
P ( \# \ 7 \mathbb { A } = \frac { \mathtt { H } } { \mathtt { A } \mathtt { E } } ) = \frac { 8 } { 1 7 } \approx 0 .

4 7 1 \ ,
$$

$$
P ( \hbar \neq \infty , \infty , \infty , \infty , \ 
$$

---

## 第 168 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \mathtt { H M E } } = P ( \mathtt { H M E } = \sharp \sharp | \mathtt { H M } | \llangle \sharp | \mathtt { A } = \sharp | \mathtt { A } = \mathtt { N } = 0 . 3 7 5 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \mathtt { H M M } } | _ { \mathtt { M } } ^ { \mathtt { H M M } } | _ { \mathtt { M } } ^ { \mathtt { H M } } = P ( \nmid \mathtt { H } _ { \mathtt { M } } ^ { \mathtt { H M } } \nmid \nmid \nmid \mathtt { M } ) \mathtt { M } = \frac { \mathtt { H } } { \mathtt { M } } ) = \frac { 5 } { 8 } = 0 . 3 7 5 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \frac { \mu \mu } { \parallel } \mathbb { X } } | \mathbb { X } = P ( \mathbb { \dot { E } } | \mathbb { X } = \xrightarrow { \pm \neq } \mathbb { \dot { E } } | \mathbb { X } = \mathbb { \widehat { E } } ) = \frac { 3 } { 9 } \approx 0 . 3 3 3 ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \forall \sharp \sharp \sharp | \sharp } = P ( \sharp \chi \sharp \underline { { \breve { \mathtt { d } } } } = \sharp \sharp \sharp | \sharp | \sharp \sharp | \sharp = \sharp ) = \underline { { \breve { \mathtt { d } } } } = 0 . 8 7 5 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \forall \sharp \sharp \sharp | \sharp } = P ( \sharp \chi \sharp \underline { { \breve { \equiv } \vec { \ m } \vec { \ m } \vec { \ m } \vec { \ m } \vec { \ m } } } = \mathring \chi \sharp \sharp \lVert \lVert \lVert \lVert \vec { \ m } \lVert \vec { \ m } \lVert \lVert \vec { \ m } = \overline { { \mathfrak { G } } } ) = \frac 2 9 \approx 0 . 2 2 2 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \perp \parallel \nVDash 1 } | \mathfrak { X } | \dag | \mathfrak { X } = P ( \nVDash \dag \frac { 3 \dag } { \dag \mathrm { H } } | \ 3 = \downdown \parallel \nVDash 1  | \nplus \dag \mathrm { J } \mathbb { Z } = \frac { 2 } { \dag \mathrm { H } } ) = \frac { 2 } { 9 } \approx 0 . 2 2 2 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \uparrow \downarrow \downarrow \downarrow \downarrow } = P ( \uparrow \uparrow \uparrow = \uparrow \downarrow \downarrow | \downarrow \downarrow | \downarrow \downarrow = \uparrow \downarrow ) = \frac { 4 } { 9 } \approx 0 . 4 4 4 ~ , ~ 
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l r } {  { p _ { \widehat { \Theta } ^ { \sharp } \sharp \sharp ; \ 0 . 4 6 0 } | \widehat { \Xi } = p ( \widehat { \Xi } _ { \sharp } ^ { \sharp \sharp } \sharp \sharp \sharp ) = 0 . 4 6 0 \ | \ \mathcal { W } | \mathcal { Z } | | = \widehat { \Xi } ) } } \\
 & { } & { = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 0 8 } \exp ( - \frac { ( 0 . 4 6 0 - 0 . 1 5 4 ) ^ { 2 } } { 2 \cdot 0 . 1 0 8 ^ { 2 } } ) \approx 0 . 0 6 6 \ . } \end{array}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { p _ { \overrightarrow { \mathrm { t e } } ; \overrightarrow { \mathrm { B F } } ; 0 . 6 9 7 | \overrightarrow { \mathrm { s c } } } = p ( \frac { \sqrt { 3 6 } } { \mathrm { t e } } / \frac { \mathrm { b i c } } { \overrightarrow { \mathrm { s c } } } = 0 . 6 9 7 | \overrightarrow { \mathrm { W } } / \overrightarrow { \mathrm { B F } } / \mathbb { Z } = \overrightarrow { \mathrm { B F } } ) } \\ & { \qquad = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 9 5 } \exp \left(

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \perp \parallel \sharp \mid \sharp } = P ( \mathbb { H } \sharp \sharp | \xi = \sharp | \mathbb { H } \sharp | \xi \mathbb { H } = \sharp = \frac { 6 } { 8 } = 0 . 7 5 0 ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \mathtt { f i g i d } | \mathtt { X } } = P \big ( \sharp _ { \mathtt { X } } \mathtt { f i g \mathtt { M } } \big ) = \mathbb { \ } \mathtt { f i g h } \mathtt { \mathtt { M } } \mathtt { \mathtt { M } } | \ \pmb { \sharp } \mathbb { \vec { f } } \mathbb { Z } = \frac \Theta \lesssim = 0 . 7 5 0 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \mathtt { f i g m } ; \mathtt { m } } \overset { \cdot } { | \mathtt { m } | } = P ( \overset { \mathtt { f i f f } , \mathtt { f i g m } } { \overbrace { \mathtt { m } } } = \overset { \mathtt { f i g m } } { \overbrace { \mathtt { m } } } \overset { \mathtt { b } \mathtt { f i g m } } { \overbrace { \mathtt { m } } } \mid \overset { \mathtt { f i g m } } { \overbrace { \mathtt { g } } } = \overset { \mathtt { f } } { \mathtt { g } } \approx 0 . 6 6 7 \mathrm { ~ , ~ }
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \uparrow \downarrow \downarrow \uparrow \downarrow } = P ( _ { \uparrow \uparrow \uparrow } ^ { \nrightarrow \downarrow \downarrow } = \uparrow \downarrow \downarrow \downarrow ) \mid \nmid \nmid \nmid \nmid \nw = \nmid \downarrow = 0 . 7 5 0 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { p _ { \overrightarrow { \mathrm { t r } } ; \overrightarrow { \mathrm { B E } } ; 0 . 6 9 7 | \overrightarrow { \mathrm { x } } } = p ( \frac { \overrightarrow { \mathrm { x } } \overrightarrow { \mathrm { s } } } { \mathrm { t r } } | \overrightarrow { \mathrm { x } } = 0 . 6 9 7 | \overrightarrow { \mathrm { y } } / \overrightarrow { \mathrm { l } } = \frac { \overrightarrow { \mathrm { y } } } { \overrightarrow { \mathrm { x } } } ) } \\ & { \qquad = \frac { 1 } {

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \frac { \mathrm { i s t } } { \mathrm { s t } } \frac { \partial \mathrm { s t } } { \partial \mathrm { i s } } | \mathfrak { F } } = P ( \mathbb { \dot { H } } \mathbb { R } ^ { \frac { \mathrm { i s t } } { \mathrm { \pi } } } = \mathbb { H } \mathbb { R } ^ { \frac { \mathrm { i s t } } { \mathrm { \pi } } } | \mathbb { \dot { H } } \mathbb { P } \mathbb { L } = \mathbb { \widehat { H } } ) = \frac { 3 } { 9 } \approx 0 . 3 3 3 ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { p _ { \widehat { \textnormal { e i n t . } } 0 , 4 6 0 | \widehat { \mathbb { X } } _ { \sharp } } = p ( \widehat { \textnormal { e i n t . } } \sharp \sharp \sharp = 0 . 4 6 0 \ | \ \mathcal { H } \mathbb { Z } ) \mathbb { Z } = \sharp } \\
 & { \qquad = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 0 1 } \exp \left( - \frac { ( 0 . 4 6 0 - 0 . 2 7 9 ) ^ { 2 } } { 2 \cdot 0 . 1 0 1 ^ { 2 } } \right) \approx 0 . 7 8 8 \ , } \end{array}
$$

然后，为每个属性估计条件概率 $P ( x _ { i } \mid c )$

注意，当样本数目足够多时才能进行有意义的概率估计.本书仅是以西瓜数据集3.0对估计过程做一个简单的演示.

$$
P _ { \mathtt { H M E } } = P ( \mathtt { H M E } = \sharp \sharp | \mathtt { H M } | \llangle \sharp | \mathtt { A } = \sharp | \mathtt { A } = \mathtt { N } = 0 . 3 7 5 \ ,
$$

$$
P _ { \frac { \mu \mu } { \parallel } \mathbb { X } } | \mathbb { X } = P ( \mathbb { \dot { E } } | \mathbb { X } = \xrightarrow { \pm \neq } \mathbb { \dot { E } } | \mathbb { X } = \mathbb { \widehat { E } } ) = \frac { 3 } { 9 } \approx 0 .

3 3 3 ,
$$

$$
P _ { \mathtt { H M M } } | _ { \mathtt { M } } ^ { \mathtt { H M M } } | _ { \mathtt { M } } ^ { \mathtt { H M } } = P ( \nmid \mathtt { H } _ { \mathtt { M } } ^ { \mathtt { H M } } \nmid \nmid \nmid \mathtt { M } ) \mathtt { M } = \frac { \mathtt { H } } { \mathtt { M } } ) = \frac { 5 } { 8 } = 0 . 3 7 5 \ ,
$$

$$
P _ { \frac { \mathrm { i s t } } { \mathrm { s t } } \frac { \partial \mathrm { s t } } { \partial \mathrm { i s } } | \mathfrak { F } } = P ( \mathbb { \dot { H } } \mathbb { R } ^ { \frac { \mathrm { i s t } } { \mathrm { \pi } } } = \mathbb { H } \mathbb { R } ^ { \frac { \mathrm { i s t } } { \mathrm { \pi } } } | \mathbb { \dot { H } } \mathbb { P } \mathbb { L } = \mathbb { \widehat { H } } ) = \frac { 3 } { 9 } \approx 0 .

3 3 3 ,
$$

$$
P _ { \uparrow \downarrow \downarrow \uparrow \downarrow } = P ( _ { \uparrow \uparrow \uparrow } ^ { \nrightarrow \downarrow \downarrow } = \uparrow \downarrow \downarrow \downarrow ) \mid \nmid \nmid \nmid \nmid \nw = \nmid \downarrow = 0 . 7 5 0 \ ,
$$

$$
P _ { \uparrow \downarrow \downarrow \downarrow \downarrow } = P ( \uparrow \uparrow \uparrow = \uparrow \downarrow \downarrow | \downarrow \downarrow | \downarrow \downarrow = \uparrow \downarrow ) = \frac { 4 } { 9 } \approx 0 . 4 4 4 ~ , ~ 
$$

$$
P _ { \forall \sharp \sharp \sharp | \sharp } = P ( \sharp \chi \sharp \underline { { \breve { \mathtt { d } } } } = \sharp \sharp \sharp | \sharp | \sharp \sharp | \sharp = \sharp ) = \underline { { \breve { \mathtt { d } } } } = 0 .

8 7 5 \ ,
$$

$$
P _ { \forall \sharp \sharp \sharp | \sharp } = P ( \sharp \chi \sharp \underline { { \breve { \equiv } \vec { \ m } \vec { \ m } \vec { \ m } \vec { \ m } \vec { \ m } } } = \mathring \chi \sharp \sharp \lVert \lVert \lVert \lVert \vec { \ m } \lVert \vec { \ m } \lVert \lVert \vec { \ m } = \overline { { \mathfrak { G } } } ) = \frac 2 9 \approx 0 . 2 2 2 \ ,
$$

$$
P _ { \perp \parallel \sharp \mid \sharp } = P ( \mathbb { H } \sharp \sharp | \xi = \sharp | \mathbb { H } \sharp | \xi \mathbb { H } = \sharp = \frac { 6 } { 8 } = 0 . 7 5 0 ~ ,
$$

$$
P _ { \perp \parallel \nVDash 1 } | \mathfrak { X } | \dag | \mathfrak { X } = P ( \nVDash \dag \frac { 3 \dag } { \dag \mathrm { H } } | \ 3 = \downdown \parallel \nVDash 1  | \nplus \dag \mathrm { J } \mathbb { Z } = \frac { 2 } { \dag \mathrm { H } } ) = \frac { 2 } { 9 } \approx 0 .

2 2 2 \ ,
$$

$$
P _ { \mathtt { f i g i d } | \mathtt { X } } = P \big ( \sharp _ { \mathtt { X } } \mathtt { f i g \mathtt { M } } \big ) = \mathbb { \ } \mathtt { f i g h } \mathtt { \mathtt { M } } \mathtt { \mathtt { M } } | \ \pmb { \sharp } \mathbb { \vec { f } } \mathbb { Z } = \frac \Theta \lesssim = 0 . 7 5 0 \ ,
$$

$$
P _ { \mathtt { f i g m } ; \mathtt { m } } \overset { \cdot } { | \mathtt { m } | } = P ( \overset { \mathtt { f i f f } , \mathtt { f i g m } } { \overbrace { \mathtt { m } } } = \overset { \mathtt { f i g m } } { \overbrace { \mathtt { m } } } \overset { \mathtt { b } \mathtt { f i g m } } { \overbrace { \mathtt { m } } } \mid \overset { \mathtt { f i g m } } { \overbrace { \mathtt { g } } } = \overset { \mathtt { f } } { \mathtt { g } } \approx 0 .

6 6 7 \mathrm { ~ , ~ }
$$

$$
\begin{array} { r l } & { p _ { \overrightarrow { \mathrm { t r } } ; \overrightarrow { \mathrm { B E } } ; 0 . 6 9 7 | \overrightarrow { \mathrm { x } } } = p ( \frac { \overrightarrow { \mathrm { x } } \overrightarrow { \mathrm { s } } } { \mathrm { t r } } | \overrightarrow { \mathrm { x } } = 0 . 6 9 7 | \overrightarrow { \mathrm { y } } / \overrightarrow { \mathrm { l } } = \frac { \overrightarrow { \mathrm { y } } } { \overrightarrow { \mathrm { x } } } ) } \\
 & { \qquad = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 2 9 } \exp \left( - \frac { ( 0 . 6 9 7 - 0 . 5 7 4 ) ^ { 2 } } { 2 \cdot 0 . 1 2 9 ^ { 2 } } \right) \approx 1 . 9 5 9 \ , } \end{array}
$$

$$
\begin{array} { r l } & { p _ { \overrightarrow { \mathrm { t e } } ; \overrightarrow { \mathrm { B F } } ; 0 .

6 9 7 | \overrightarrow { \mathrm { s c } } } = p ( \frac { \sqrt { 3 6 } } { \mathrm { t e } } / \frac { \mathrm { b i c } } { \overrightarrow { \mathrm { s c } } } = 0 . 6 9 7 | \overrightarrow { \mathrm { W } } / \overrightarrow { \mathrm { B F } } / \mathbb { Z } = \overrightarrow { \mathrm { B F } } ) } \\
 & { \qquad = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 9 5 } \exp \left( - \frac { ( 0 . 6 9 7 - 0 . 4 9 6 ) ^ { 2 } } { 2 \cdot 0 . 1 9 5 ^ { 2 } } \right) \approx 1 . 2 0 3 , } \end{array}
$$

$$
\begin{array} { r l } & { p _ { \widehat { \textnormal { e i n t . } } 0 , 4 6 0 | \widehat { \mathbb { X } } _ { \sharp } } = p ( \widehat { \textnormal { e i n t . } } \sharp \sharp \sharp = 0 . 4 6 0 \ | \ \mathcal { H } \mathbb { Z } ) \mathbb { Z } = \sharp } \\
 & { \qquad = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 .

1 0 1 } \exp \left( - \frac { ( 0 . 4 6 0 - 0 . 2 7 9 ) ^ { 2 } } { 2 \cdot 0 . 1 0 1 ^ { 2 } } \right) \approx 0 . 7 8 8 \ , } \end{array}
$$

$$
\begin{array} { r l r } {  { p _ { \widehat { \Theta } ^ { \sharp } \sharp \sharp ; \ 0 . 4 6 0 } | \widehat { \Xi } = p ( \widehat { \Xi } _ { \sharp } ^ { \sharp \sharp } \sharp \sharp \sharp ) = 0 . 4 6 0 \ | \ \mathcal { W } | \mathcal { Z } | | = \widehat { \Xi } ) } } \\
 & { } & { = \frac { 1 } { \sqrt { 2 \pi } \cdot 0 . 1 0 8 } \exp ( - \frac { ( 0 . 4 6 0 - 0 . 1 5 4 ) ^ { 2 } } { 2 \cdot 0 . 1 0 8 ^ { 2 } } ) \approx 0 . 0 6 6 \ . } \end{array}
$$

---

## 第 169 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { r l } & { P ( \mathcal { H } J \mathbb { L } = \frac { \mathrm { H } } { \kappa } ) \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm {

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } ( \mathcal { \{ H }  \mathcal { J } \mathbb { L } = \stackrel {  } { \hbar } = \stackrel { 8 + 1 } { 1 7 + 2 } \approx 0 . 4 7 4 ~ , \quad \hat { P } ( \mathcal { \vec { H } } \mathcal { J } \mathbb { L } = \stackrel {  } { \Theta } ) = \frac { 9 + 1 } { 1 7 + 2 } \approx 0 . 5 2 6 ~ .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } ( x _ { i } \mid c ) = \frac { | D _ { c , x _ { i } } | + 1 } { | D _ { c } | + N _ { i } } .\tag{7.20}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } ( c ) = \frac { | D _ { c } | + 1 } { | D | + N } \ ,\tag{7.19}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } _ { \# \sharp \sharp | \sharp _ { \sf R } } = \hat { P } ( \# \sharp \sharp = \frac { \# \ell } { \sharp } \sharp | \mathbf { \nabla } \mathbf { \# } = \frac { \Theta } { \varkappa } ) = \frac { 3 + 1 } { 8 + 3 } \approx 0 . 3 6 4 ~ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { \check { \mathbb { H } } \check { \mathbb { H } } | \check { \mathbb { H } } } = P ( \check { \check { \mathbb { H } } } \check { \mathcal { Z } } \check { \Xi } = \check { \check { \mathbb { H } } } \check { \beta } \check { \Xi } \mid \beta \vec { \mathbb { H } } \mid \beta \vec { \mathbb { H } } ) \overline { { \mathbb { H } } } = \check { \mathcal { A } } \beta = 0 \ ,
$$

于是,有

实践中常通过取对数的方式来将“连乘”转化为“连加”以避免数值下溢.

$$
\begin{array} { r l } & { P ( \mathcal { H } J \mathbb { L } = \frac { \mathrm { H } } { \kappa } ) \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } + \mathrm { H } + \math
rm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } } { \mathrm { H } } | \
mathcal { H } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } } { \mathrm { H } } | \mathcal { H } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } } { \mathrm { H } } | \mathcal { H } | \frac { \mathrm { H } } {

{ H } } { \kappa } } \times P _ { \frac { \mathrm { H } } { \mathrm { H } } | \mathcal { H } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mat
hrm { H } } { \mathrm { H } } | \mathcal { H } | \frac { \mathrm { H } } { \kappa } } \times P _ { \frac { \mathrm { H } } { \mathrm { H } } | \mathcal { H } | \frac { \mathrm { H } } { \kappa } } } \\
 & { \quad \times P _ { \frac { \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \frac { \mathrm { H } } { \kappa } } \times p _ { \frac { \mathrm { H } } { \mathrm { H } + \mathrm { H } } } { 0 . 6 9 7 } | \frac { \mathrm { H } } { \kappa } \times p _ { \frac { \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } } { 0 . 4 6 0 } | \frac { \mathrm { H } } { \kappa } \approx 0 .

4 6 0 } | \frac { \mathrm { H } } { \kappa } \approx 0 . 0 3 8 , } \\
 &  P ( \mathcal { H } J \mathbb { L } = \overrightarrow { \mathrm { H } } ) \times P _ { \frac { \mathrm { H } + \mathrm { H } + \mathrm { H } } { \mathrm { H } + \mathrm { H } } | \widehat { \mathrm { H } } } \times P _  \frac  \mathrm { H } + \mathrm { H } +  \end{array}
$$

由于 $0 . 0 3 8 > 6 . 8 0 \times 1 0 ^ { - 5 }$ ，因此，朴素贝叶斯分类器将测试样本“测1”判别为“好瓜”.

需注意，若某个属性值在训练集中没有与某个类同时出现过，则直接基于式(7.17)进行概率估计，再根据式(7.15) 进行判别将出现问题.

例如，在使用西瓜数据集3.0训练朴素贝叶斯分类器时，对一个“敲声=清脆”的测试例，有

$$
P _ { \check { \mathbb { H } } \check { \mathbb { H } } | \check { \mathbb { H } } } = P ( \check { \check { \mathbb { H } } } \check { \mathcal { Z } } \check { \Xi } = \check { \check { \mathbb { H } } } \check { \beta } \check { \Xi } \mid \beta \vec { \mathbb { H } } \mid \beta \vec { \mathbb { H } } ) \overline { { \mathbb { H } } } = \check { \mathcal { A } } \beta = 0 \ ,
$$

由于式(7.15)的连乘式计算出的概率值为零，因此，无论该样本的其他属性是什么，哪怕在其他属性上明显像好瓜，分类的结果都将是“好瓜=否”，这显然不太合理.

为了避免其他属性携带的信息被训练集中未出现的属性值“抹去”，在估计概率值时通常要进行“平滑”(smoothing)，常用“拉普拉斯修正”(Laplacian correction).

具体来说，令 N表示训练集 D中可能的类别数， $N _ { i }$ 表示第i个属性可能的取值数，则式(7.16)和(7.17)分别修正为

$$
\hat { P } ( c ) = \frac { | D _ { c } | + 1 } { | D | + N } \ ,\tag{7.19}
$$

$$
\hat { P } ( x _ { i } \mid c ) = \frac { | D _ { c , x _ { i } } | + 1 } { | D _ { c } | + N _ { i } } .\tag{7.20}
$$

例如，在本节的例子中，类先验概率可估计为

$$
\hat { P } ( \mathcal { \{ H }  \mathcal { J } \mathbb { L } = \stackrel {  } { \hbar } = \stackrel { 8 + 1 } { 1 7 + 2 } \approx 0 . 4 7 4 ~ , \quad \hat { P } ( \mathcal { \vec { H } } \mathcal { J } \mathbb { L } = \stackrel {  } { \Theta } ) = \frac { 9 + 1 } { 1 7 + 2 } \approx 0 . 5 2 6 ~ .

5 2 6 ~ .
$$

类似地， $P _ { \overrightarrow { \Pi } } { \approx } \Re | \Re \Re$ 和 $P _ { \overrightarrow { \Pi } } { \ 种 } { \overrightarrow { \Xi } } { \overrightarrow { \mathbf { x } } } | { \overrightarrow { \mathbf { \Pi } } }$ 可估计为

$$
\hat { P } _ { \# \sharp \sharp | \sharp _ { \sf R } } = \hat { P } ( \# \sharp \sharp = \frac { \# \ell } { \sharp } \sharp | \mathbf { \nabla } \mathbf { \# } = \frac { \Theta } { \varkappa } ) = \frac { 3 + 1 } { 8 + 3 } \approx 0 . 3 6 4 ~ ,
$$

---

## 第 170 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } _ { \# \# | \Re } = \hat { P } ( \# \# \# = \frac { \# } { \forall } \# | \# ) \# \# | \# \# ) = \# ) = \frac { 3 + 1 } { 9 + 3 } \approx 0 . 3 3 3 .
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c \mid \pmb { x } ) \propto P ( c ) \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c , p a _ { i } ) ~ ,\tag{7.21}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } _ { \forall \sharp \sharp \beta \sharp , \sharp \Xi } = \hat { P } ( _ { \mathbb { M } \complement , \ 7 ^ { \sharp } } ^ { \sharp \sharp \beta } = \lor \sharp \beta \% \mid \nwarrow \varkappa ) = \frac { \Theta } { \varkappa \Theta } ) = \frac { 0 + 1 } { 8 + 3 } \approx 0 . 0 9 1 \ .
$$

$$
\hat { P } _ { \# \# | \Re } = \hat { P } ( \# \# \# = \frac { \# } { \forall } \# | \# ) \# \# | \# \# ) = \# ) = \frac { 3 + 1 } { 9 + 3 } \approx 0 . 3 3 3 .
$$

同时，上文提到的概率 $P _ { \ P } | \# \mathbb { H } \mathbb { E } | \mathbb { H } \mathbb { E }$ 可估计为

$$
\hat { P } _ { \forall \sharp \sharp \beta \sharp , \sharp \Xi } = \hat { P } ( _ { \mathbb { M } \complement , \ 7 ^ { \sharp } } ^ { \sharp \sharp \beta } = \lor \sharp \beta \% \mid \nwarrow \varkappa ) = \frac { \Theta } { \varkappa \Theta } ) = \frac { 0 + 1 } { 8 + 3 } \approx 0 . 0 9 1 \ .
$$

拉普拉斯修正实质上假设了属性值与类别均匀分布，这是在朴素贝叶斯学习过程中额外引入的关于数据的先验.

显然，拉普拉斯修正避免了因训练集样本不充分而导致概率估值为零的问题并且在训练集变大时，修正过程所引入的先验(prior)的影响也会逐渐变得可忽略，使得估值渐趋向于实际概率值.

懒惰学习参见10.1 节.

增量学习参见5.5.2节.

在现实任务中朴素贝叶斯分类器有多种使用方式.例如，若任务对预测速度要求较高，则对给定训练集，可将朴素贝叶斯分类器涉及的所有概率估值事先计算好存储起来，这样在进行预测时只需“查表”即可进行判别；若任务数据更替频繁，则可采用“懒惰学习”(lazylearning)方式，先不进行任何训练，待收到预测请求时再根据当前数据集进行概率估值；若数据不断增加，则可在现有估值基础上，仅对新增样本的属性值所涉及的概率估值进行计数修正即可实现增量学习.

7.4 半朴素贝叶斯分类器

为了降低贝叶斯公式(7.8)中估计后验概率 $P ( c \mid \pmb { x } )$ 的困难，朴素贝叶斯分类器采用了属性条件独立性假设，但在现实任务中这个假设往往很难成立.于是，人们尝试对属性条件独立性假设进行一定程度的放松，由此产生了一类称为“半朴素贝叶斯分类器”(semi-naive Bayes classifiers)的学习方法.

半朴素贝叶斯分类器的基本想法是适当考虑一部分属性间的相互依赖信息，从而既不需进行完全联合概率计算，又不至于彻底忽略了比较强的属性依赖关系.

“独依赖估计”(One-Dependent Estimator,简称 ODE)是半朴素贝叶斯分类器最常用的一种策略.顾名思议，所谓“独依赖”就是假设每个属性在类别之外最多仅依赖于一个其他属性，即

$$
P ( c \mid \pmb { x } ) \propto P ( c ) \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c , p a _ { i } ) ~ ,\tag{7.21}
$$

其中 $p a _ { i }$ 为属性 $x _ { i }$ 所依赖的属性，称为 $x _ { i }$ 的父属性．此时，对每个属性 $x _ { i } ,$ 若其父属性 $p a _ { i }$ 已知，则可采用类似式(7.20)的办法来估计概率值 $P ( x _ { i } \mid c , p a _ { i } )$ 于是，问题的关键就转化为如何确定每个属性的父属性，不同的做法产生不同

---

## 第 171 页

[Source visual] 机器学习 周志华.pdf: (c) TAN 图7.1 朴素贝叶斯与两种半朴素贝叶斯分类器所考虑的属性依赖关系
Context: TAN (Tree Augmented naive Bayes) [Friedman et al., 1997] 则是在最大带权生成树(maximum weighted spanning tree)算法 [Chow and Liu, 1968] 的基础上，通过以下步骤将属性间依赖关系约简为如图7.1(c)所示的树形结构：

[Source visual] 机器学习 周志华.pdf: (b) SPODE
Context: 法产生不同 的独依赖分类器. 最直接的做法是假设所有属性都依赖于同一个属性，称为“超父”(super-parent)，然后通过交叉验证等模型选择方法来确定超父属性，由此形成了SPODE (Super-Parent ODE)方法. 例如，在图 7.1(b)中， $x _ { 1 }$ 是超父属性. (a) NB (b) SPODE (c) TAN 图7.1 朴素贝叶斯与两种半朴素贝叶斯分类器所考虑的属性依赖关系 TAN (Tree Augmented naive Bayes) [Friedman et al., 1997] 则是在最大带权生成树(maximum weighted spanning tree)算法

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
I ( x _ { i } , x _ { j } \mid y ) = \sum _ { x _ { i } , x _ { j } ; c \in \mathcal { V } } P ( x _ { i } , x _ { j } \mid c ) \log { \frac { P ( x _ { i } , x _ { j } \mid c ) } { P ( x _ { i } \mid c ) P ( x _ { j } \mid c ) } } ~ ;\tag{7.22}
$$

[Source visual] 机器学习 周志华.pdf: (a) NB
Context: 最直接的做法是假设所有属性都依赖于同一个属性，称为“超父”(super-parent)，然后通过交叉验证等模型选择方法来确定超父属性，由此形成了SPODE (Super-Parent ODE)方法. 例如，在图 7.1(b)中， $x _ { 1 }$ 是超父属性.

的独依赖分类器.

最直接的做法是假设所有属性都依赖于同一个属性，称为“超父”(super-parent)，然后通过交叉验证等模型选择方法来确定超父属性，由此形成了SPODE (Super-Parent ODE)方法. 例如，在图 7.1(b)中， $x _ { 1 }$ 是超父属性.

(a) NB

(b) SPODE

(c) TAN
图7.1 朴素贝叶斯与两种半朴素贝叶斯分类器所考虑的属性依赖关系

TAN (Tree Augmented naive Bayes) [Friedman et al., 1997] 则是在最大带权生成树(maximum weighted spanning tree)算法 [Chow and Liu, 1968] 的基础上，通过以下步骤将属性间依赖关系约简为如图7.1(c)所示的树形结构：

(1) 计算任意两个属性之间的条件互信息(conditional mutual information)

$$
I ( x _ { i } , x _ { j } \mid y ) = \sum _ { x _ { i } , x _ { j } ; c \in \mathcal { V } } P ( x _ { i } , x _ { j } \mid c ) \log { \frac { P ( x _ { i } ,

x _ { j } ; c \in \mathcal { V } } P ( x _ { i } , x _ { j } \mid c ) \log { \frac { P ( x _ { i } , x _ { j } \mid c ) } { P ( x _ { i } \mid c ) P ( x _ { j } \mid c ) } } ~ ;\tag{7.22}
$$

(2)以属性为结点构建完全图，任意两个结点之间边的权重设为$I ( x _ { i } , x _ { j } \mid y )$

(3)构建此完全图的最大带权生成树，挑选根变量，将边置为有向;

(4) 加入类别结点 $_ { y , }$ 增加从y到每个属性的有向边.

容易看出，条件互信息 $I ( x _ { i } , x _ { j } \mid y )$ 刻画了属性 $x _ { i }$ 和 $x _ { j }$ 在已知类别情况下的相关性，因此，通过最大生成树算法，TAN实际上仅保留了强相关属性之间的依赖性.

集成学习参见第8章.

集成学习参见第8章.

AODE (Averaged One-Dependent Estimator) [Webb et al., 2005] 是—种基于集成学习机制、更为强大的独依赖分类器.与SPODE通过模型选择确定超父属性不同，AODE尝试将每个属性作为超父来构建 SPODE，然后将那些

---

## 第 172 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } ( x _ { j } \mid c , x _ { i } ) = \frac { | D _ { c , x _ { i } , x _ { j } } | + 1 } { | D _ { c , x _ { i } } | + N _ { j } } \ ,\tag{7.25}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } _ { [ \mathbb { U } ] \sharp _ { \Pi } ^ { \sharp } , \sharp _ { \Pi } ^ { \sharp } , \sharp _ { \Pi } ^ { \sharp } } = \hat { P } ( \mathbb { B } _ { \Gamma } ^ { \sharp _ { \Pi } ^ { \vee } } | \xi | ) = [ \mathbb { U } ] \ell _ { \Pi } ^ { \sharp _ { \Pi } } \left| \dddot { \mathcal { H } } / \mathbb { I } \right| \mathbb { L } = \frac { \Xi } { \varkappa } , \dddot { \mathbb { R } } \xi _ { \Pi } ^ { \pm \pm } = \langle \underline { { \mathtt { b } } } \mathbb { H } _ { \Pi } ^

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( c \mid x ) \propto \sum _ { \stackrel { i = 1 } { | D _ { x _ { i } } | \geqslant m ^ { \prime } } } ^ { d } P ( c , x _ { i } ) \prod _ { j = 1 } ^ { d } P ( x _ { j } \mid c , x _ { i } ) ~ ,\tag{7.23}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } _ { \Xi ; \sqrt { \Xi \| \| } } \| _ { \| } ^ { \zeta } = \hat { P } ( \mathit { \Phi } ^ { \mathit { \Phi } } ) \| \bar { \Xi } = \frac { \Xi } { \kappa } , \frac { \mp \mathtt { d } \pm \| \Psi \| } { \| \mathfrak { d } \pm \| } = \check { \eta } \pm \| \| \| \mathbf { \Psi } \| = \frac { 6 + 1 } { 1 7 + 3 } = 0 . 3 5 0 \ ,
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\hat { P } ( c , x _ { i } ) = \frac { | D _ { c , x _ { i } } | + 1 } { | D | + N _ { i } } \ ,\tag{7.24}
$$

具有足够训练数据支撑的 SPODE集成起来作为最终结果，即

$$
P ( c \mid x ) \propto \sum _ { \stackrel { i = 1 } { | D _ { x _ { i } } | \geqslant m ^ { \prime } } } ^ { d } P ( c , x _ { i } ) \prod _ { j = 1 } ^ { d } P ( x _ { j } \mid c , x _ { i } ) ~ ,\tag{7.23}
$$

m'默认设为 30 [Webb et al., 2005].

其中 $D _ { x _ { i } }$ 是在第i个属性上取值为 $x _ { i }$ 的样本的集合， $m ^ { \prime }$ 为阈值常数．显然，AODE 需估计 $P ( c , x _ { i } )$ 和 $P ( x _ { j } \mid c , x _ { i } )$ .类似式(7.20)，有

$$
\hat { P } ( c , x _ { i } ) = \frac { | D _ { c , x _ { i } } | + 1 } { | D | + N _ { i } } \ ,\tag{7.24}
$$

$$
\hat { P } ( x _ { j } \mid c , x _ { i } ) = \frac { | D _ { c , x _ { i } , x _ { j } } | + 1 } { | D _ { c ,

x _ { i } ) = \frac { | D _ { c , x _ { i } , x _ { j } } | + 1 } { | D _ { c , x _ { i } } | + N _ { j } } \ ,\tag{7.25}
$$

其中 $N _ { i }$ 是第i个属性可能的取值数， $D _ { c , x _ { i } }$ 是类别为c且在第i个属性上取值为 $x _ { i }$ 的样本集合， $\boldsymbol { D } _ { c , x _ { i } , x _ { j } }$ 是类别为 c 且在第i 和第 $j$ 个属性上取值分别为 $x _ { i }$ 和 $x _ { j }$ 的样本集合.例如，对西瓜数据集3.0有

$$
\hat { P } _ { \Xi ; \sqrt { \Xi \| \| } } \| _ { \| } ^ { \zeta } = \hat { P } ( \mathit { \Phi } ^ { \mathit { \Phi } } ) \| \bar { \Xi } = \frac { \Xi } { \kappa } , \frac { \mp \mathtt { d } \pm \| \Psi \| } { \| \mathfrak { d } \pm \| } = \check { \eta } \pm \| \| \| \mathbf { \Psi } \| = \frac { 6 + 1 } { 1 7 + 3 } = 0 .

3 5 0 \ ,
$$

$$
\hat { P } _ { [ \mathbb { U } ] \sharp _ { \Pi } ^ { \sharp } , \sharp _ { \Pi } ^ { \sharp } , \sharp _ { \Pi } ^ { \sharp } } = \hat { P } ( \mathbb { B } _ { \Gamma } ^ { \sharp _ { \Pi } ^ { \vee } } | \xi | ) = [ \mathbb { U } ] \ell _ { \Pi } ^ { \sharp _ { \Pi } } \left| \dddot { \mathcal { H } } / \mathbb { I } \right| \mathbb { L } = \frac { \Xi } { \varkappa } , \dddot { \mathbb { R } } \xi _ { \Pi } ^ { \pm \pm } = \langle \underline { { \mathtt { b } } } \mathbb { H } _ { \Pi } ^ { \sharp } \rangle = \frac { 3 + 1 } { 6 + 3 } = 0 . 4 4 4 \ .

4 4 4 \ .
$$

不难看出，与朴素贝叶斯分类器类似，AODE的训练过程也是“计数”，即在训练数据集上对符合条件的样本进行计数的过程.与朴素贝叶斯分类器相似，AODE无需模型选择，既能通过预计算节省预测时间，也能采取懒惰学习方式在预测时再进行计数，并且易于实现增量学习.

“高阶依赖”即对多个 属性依赖.

既然将属性条件独立性假设放松为独依赖假设可能获得泛化性能的提升，那么，能否通过考虑属性间的高阶依赖来进一步提升泛化性能呢？也就是说，将式(7.23)中的属性 $p a _ { i }$ 替换为包含 $k$ 个属性的集合 $\mathbf { p a } _ { i } ,$ 从而将 ODE拓展为kDE.

需注意的是，随着k的增加，准确估计概率 $P ( x _ { i } \mid y , \mathbf { p a } _ { i } )$ 所需的训练样本数量将以指数级增加.因此，若训练数据非常充分,泛化性能有可能提升；但在有限样本条件下，则又陷入估计高阶联合概率的泥沼.

贝叶斯网是一种经典的概率图模型. 概率图模型参见第 14章.

7.5 贝叶斯网

贝叶斯网(Bayesian network)亦称“信念网”(belief network)，它借助有向无环图(Directed Acyclic Graph， 简称 DAG)来刻画属性之间的依赖关系，并使

---

## 第 173 页

[Source visual] 机器学习 周志华.pdf: 图7.2 西瓜问题的一种贝叶斯网结构以及属性“根蒂”的条件概率表
Context: 作为一个例子，图7.2给出了西瓜问题的一种贝叶斯网结构和属性“根蒂”的条件概率表.从图中网络结构可看出，“色泽”直接依赖于“好瓜”和“甜度”，而“根蒂”则直接依赖于“甜度”；进一步从条件概率表能得到“根蒂”对“甜度”量化依赖关系，如 P(根蒂=硬挺|甜度=高)=0.1等. 7.5.1 结构

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P _ { B } ( x _ { 1 } , x _ { 2 } , \ldots , x _ { d } ) = \prod _ { i = 1 } ^ { d } P _ { B } ( x _ { i } \mid \pi _ { i } ) = \prod _ { i = 1 } ^ { d } \theta _ { x _ { i } | \pi _ { i } } ~ .\tag{7.26}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) = P ( x _ { 1 } ) P ( x _ { 2 } ) P ( x _ { 3 } \mid x _ { 1 } ) P ( x _ { 4 } \mid x _ { 1 } , x _ { 2 } ) P ( x _ { 5 } \mid x _ { 2 } ) ~ ,
$$

为了简化讨论，本节假定所有属性均为离散型。对于连续属性，条件概率表可推广为条件概率密度函数.

用条件概率表(Conditional Probability Table,简称 CPT)来描述属性的联合概率分布.

具体来说，一个贝叶斯网B由结构G和参数Θ两部分构成，即 $B = \langle G , \Theta \rangle$ 网络结构G是一个有向无环图，其每个结点对应于一个属性，若两个属性有直接依赖关系，则它们由一条边连接起来；参数定量描述这种依赖关系，假设属性 $x _ { i }$ 在G中的父结点集为 $\pi _ { i } ,$ 则包含了每个属性的条件概率表$\theta _ { x _ { i } | \pi _ { i } } = P _ { B } ( x _ { i } \mid \pi _ { i } )$

这里已将西瓜数据集的连续属性“含糖率”转化为离散属性“甜度”.

作为一个例子，图7.2给出了西瓜问题的一种贝叶斯网结构和属性“根蒂”的条件概率表.从图中网络结构可看出，“色泽”直接依赖于“好瓜”和“甜度”，而“根蒂”则直接依赖于“甜度”；进一步从条件概率表能得到“根蒂”对“甜度”量化依赖关系，如 P(根蒂=硬挺|甜度=高)=0.1等.

图7.2 西瓜问题的一种贝叶斯网结构以及属性“根蒂”的条件概率表

7.5.1 结构

贝叶斯网结构有效地表达了属性间的条件独立性.给定父结点集，贝叶斯网假设每个属性与它的非后裔属性独立，于是 B =(G,Θ) 将属性 $x _ { 1 } , x _ { 2 } , \ldots , x _ { d }$ 的联合概率分布定义为

$$
P _ { B } ( x _ { 1 } , x _ { 2 } , \ldots ,

\ldots , x _ { d }$ 的联合概率分布定义为

$$
P _ { B } ( x _ { 1 } , x _ { 2 } , \ldots , x _ { d } ) = \prod _ { i = 1 } ^ { d } P _ { B } ( x _ { i } \mid \pi _ { i } ) = \prod _ { i = 1 } ^ { d } \theta _ { x _ { i } | \pi _ { i } } ~ .\tag{7.26}
$$

以图7.2为例，联合概率分布定义为

$$
P ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) = P ( x _ { 1 } ) P ( x _ { 2 } ) P ( x _ { 3 } \mid x _ { 1 } ) P ( x _ { 4 } \mid x _ { 1 } , x _ { 2 } ) P ( x _ { 5 } \mid x _ { 2 } ) ~ ,

x _ { 2 } ) P ( x _ { 5 } \mid x _ { 2 } ) ~ ,
$$

显然， $x _ { 3 }$ 和 $x _ { 4 }$ 在给定 $x _ { 1 }$ 的取值时独立， $x _ { 4 }$ 和 $x _ { 5 }$ 在给定 $x _ { 2 }$ 的取值时独立，分别简记为 $x _ { 3 } \perp x _ { 4 } \mid x _ { 1 }$ 和 $x _ { 4 } \perp x _ { 5 } \mid x _ { 2 }$

这里并未列举出所有的条件独立关系.

图7.3显示出贝叶斯网中三个变量之间的典型依赖关系，其中前两种在式(7.26)中已有所体现.

---

## 第 174 页

[Source visual] 机器学习 周志华.pdf: V型结构
Context: _ { 3 } \perp x _ { 4 } \mid x _ { 1 }$ 和 $x _ { 4 } \perp x _ { 5 } \mid x _ { 2 }$ 这里并未列举出所有的条件独立关系. 图7.3显示出贝叶斯网中三个变量之间的典型依赖关系，其中前两种在式(7.26)中已有所体现. 同父结构 V型结构 顺序结构 图7.3 贝叶斯网中三个变量之间的典型依赖关系 在“同父”(common parent)结构中，给定父结点 $x _ { 1 }$ 的取值，则 $x _ { 3 }$ 与 $x _ { 4 }$ 条件独立．在“顺序”结构中，给定x的值，则 $y$ 与 z条件独立. V型结构 $( \m

[Source visual] 机器学习 周志华.pdf: 顺序结构 图7.3 贝叶斯网中三个变量之间的典型依赖关系
Context: 在“同父”(common parent)结构中，给定父结点 $x _ { 1 }$ 的取值，则 $x _ { 3 }$ 与 $x _ { 4 }$ 条件独立．在“顺序”结构中，给定x的值，则 $y$ 与 z条件独立. V型结构 $( \mathrm { V } - $ structure)亦称“冲撞”结构，给定子结点 $x _ { 4 }$ 的取值， $x _ { 1 }$ 与 $x _ { 2 }$ 必不独立；奇妙的是，若 $x _ { 4 }$ 的取值完全未知，则V型结构下 $x _ { 1 }$ 与 $x _ { 2 }$ 却是相互独立的．我们做一个简单的验证：

[Source visual] 机器学习 周志华.pdf: 同父结构
Context: 157

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\begin{array} { l } { { P ( x _ { 1 } , x _ { 2 } ) = \displaystyle \sum _ { x _ { 4 } } P ( x _ { 1 } , x _ { 2 } , x _ { 4 } ) } } \\
 { { \ ~ = ~ \displaystyle \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 1 } , x _ { 2 } ) P ( x _ { 1 } ) P ( x _ { 2 } ) } } \\
 { { ~ \ ~ = ~ P ( x _ { 1 } ) P ( x _ { 2 } ) ~ . } } \end{array}\tag{7.27}
$$

同父结构

V型结构

顺序结构
图7.3 贝叶斯网中三个变量之间的典型依赖关系

在“同父”(common parent)结构中，给定父结点 $x _ { 1 }$ 的取值，则 $x _ { 3 }$ 与 $x _ { 4 }$ 条件独立．在“顺序”结构中，给定x的值，则 $y$ 与 z条件独立.

V型结构 $( \mathrm { V } - $ structure)亦称“冲撞”结构，给定子结点 $x _ { 4 }$ 的取值， $x _ { 1 }$ 与 $x _ { 2 }$ 必不独立；奇妙的是，若 $x _ { 4 }$ 的取值完全未知，则V型结构下 $x _ { 1 }$ 与 $x _ { 2 }$ 却是相互独立的．我们做一个简单的验证：

$$
\begin{array} { l } { { P ( x _ { 1 } , x _ { 2 } ) = \displaystyle \sum _ { x _ { 4 } } P ( x _ { 1 } , x _ { 2 } , x _ { 4 } ) } } \\
 { { \ ~ = ~ \displaystyle \sum _ { x _ { 4 } } P ( x _ { 4 } \mid x _ { 1 } , x _ { 2 } ) P ( x _ { 1 } ) P ( x _ { 2 } ) } } \\
 { { ~ \ ~ = ~ P ( x _ { 1 } ) P ( x _ { 2 } ) ~ . } } \end{array}\tag{7.27}
$$

对变量做积分或求和亦 称“边际化”(marginalization).

} \end{array}\tag{7.27}
$$

对变量做积分或求和亦 称“边际化”(marginalization).

这样的独立性称为“边际独立性”(marginal independence)，记为 $x _ { 1 } \bot \bot x _ { 2 }$

事实上，一个变量取值的确定与否，能对另两个变量间的独立性发生影响这个现象并非V型结构所特有．例如在同父结构中，条件独立性 $x _ { 3 } \perp x _ { 4 } \mid x _ { 1 }$ 成立，但若 $x _ { 1 }$ 的取值未知，则 $x _ { 3 }$ 和 $x _ { 4 }$ 就不独立，即 $x _ { 3 } \bot \bot x _ { 4 }$ 不成立；在顺序结构中， $y \perp z \mid x ,$ 但 $y \bot \bot z$ 不成立.

D是指“有向”(directed).

为了分析有向图中变量间的条件独立性，可使用“有向分离”(D-separation).

D是指“有向”(directed).

为了分析有向图中变量间的条件独立性，可使用“有向分离”(D-separation). 我们先把有向图转变为一个无向图：

同父、顺序和V型结构的发现以及有向分离的提出推动了因果发现方面的研究，参阅 [Pearl， 1988].

● 找出有向图中的所有V型结构，在V型结构的两个父结点之间加上一条无向边;

“道德化”的蕴义：孩子的父母应建立牢靠的关系，否则是不道德的.

也有译为“端正图”

● 将所有有向边改为无向边.

由此 $\dot { \vec { \mathbf { \tau } } }$ 生的无向图称为“道德图”(moral graph)，令父结点相连的过程称为“道德化”(moralization) [Cowell et al., 1999].

基于道德图能直观、迅速地找到变量间的条件独立性．假定道德图中有变量x, y和变量集合 $\mathbf { z } = \left\{ z _ { i } \right\}$ ，若变量x和y能在图上被z分开，即从道德图中将变量集合z去除后，x和y分属两个连通分支，则称变量x和y被z有向分离${ \pmb x } \perp { \pmb y } \mid { \pmb z }$ 成立. 例如，图7.2所对应的道德图如图7.4所示，从图中能容易地找出所有的条件独立关系： $x _ { 3 } \perp x _ { 4 } \mid x _ { 1 } , x _ { 4 } \perp x _ { 5 } \mid x _ { 2 } , x _ { 3 } \perp x _ { 2 } \mid x _ { 1 } , x _ { 3 } \perp x _ { 5 } \mid x _ { 1 }$ $x _ { 3 } \perp x _ { 5 } \mid x _ { 2 }$ 等.

---

## 第 175 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
s ( B \mid D ) = f ( \theta ) \vert B \vert - L L ( B \mid D ) ~ ,\tag{7.28}
$$

[Source visual] 机器学习 周志华.pdf: 图 7.4 图 7.2 对应的道德图
Context: 7.5.2 学习

图 7.4 图 7.2 对应的道德图

7.5.2 学习

若网络结构已知，即属性间的依赖关系已知，则贝叶斯网的学习过程相对简单，只需通过对训练样本“计数”，估计出每个结点的条件概率表即可.但在现实应用中我们往往并不知晓网络结构，于是，贝叶斯网学习的首要任务就是根据训练数据集来找出结构最“恰当”的贝叶斯网．“评分搜索”是求解这一问题的常用办法. 具体来说，我们先定义一个评分函数(score function)，以此来评估贝叶斯网与训练数据的契合程度，然后基于这个评分函数来寻找结构最优的贝叶斯网．显然，评分函数引入了关于我们希望获得什么样的贝叶斯网的归纳偏好.

归纳偏好参见1.4节.

归纳偏好参见1.4节.

常用评分函数通常基于信息论准则，此类准则将学习问题看作一个数据压缩任务，学习的目标是找到一个能以最短编码长度描述训练数据的模型，此时编码的长度包括了描述模型自身所需的字节长度和使用该模型描述数据所需的字节长度.对贝叶斯网学习而言，模型就是一个贝叶斯网，同时，每个贝叶斯网描述了一个在训练数据上的概率分布，自有一套编码机制能使那些经常出现的样本有更短的编码．于是，我们应选择那个综合编码长度(包括描述网络和编码数据)最短的贝叶斯网，这就是“最小描述长度”(Minimal DescriptionLength， 简称 MDL)准则.

这里我们把类别也看作一个属性，即 $\pmb { x } _ { i }$ 是一个包括示例和类别的向量.

这里我们把类别也看作一个属性，即 $\pmb { x } _ { i }$ 是一个包括示例和类别的向量.

给定训练集 $D = \{ \pmb { x } _ { 1 } , \pmb { x } _ { 2 } , \dots , \pmb { x } _ { m } \}$ ，贝叶斯网 $B = \langle G , \Theta \rangle$ 在D上的评分函数可写为

$$
s ( B \mid D ) = f ( \theta ) \vert B \vert - L L ( B \mid D ) ~ ,\tag{7.28}
$$

---

## 第 176 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L L ( B \mid D ) = \sum _ { i = 1 } ^ { m } \log P _ { B } \left( \pmb { x } _ { i } \right)\tag{7.29}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\mathrm { A I C } ( B \mid D ) = \left| B \right| - L L ( B \mid D ) ~ .\tag{7.30}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\operatorname { B I C } ( B \mid D ) = { \frac { \log m } { 2 } } { \big | } B { \big | } - L L ( B \mid D ) ~ .\tag{7.31}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\theta _ { x _ { i } | \pi _ { i } } = \hat { P } _ { D } ( x _ { i } \mid \pi _ { i } ) ~ ,\tag{7.32}
$$

其中， $| B |$ 是贝叶斯网的参数个数; $f ( \theta )$ 表示描述每个参数θ所需的字节数；而

$$
L L ( B \mid D ) = \sum _ { i = 1 } ^ { m } \log P _ { B } \left( \pmb { x } _ { i } \right)\tag{7.29}
$$

是贝叶斯网B的对数似然. 显然，式(7.28)的第一项是计算编码贝叶斯网 B所需的字节数，第二项是计算B所对应的概率分布 $P _ { B }$ 需多少字节来描述D.于是，学习任务就转化为一个优化任务，即寻找一个贝叶斯网B使评分函数$s ( B \mid D )$ 最小.

若 $f ( \theta ) = 1$ ，即每个参数用1字节描述，则得到 AIC(Akaike InformationCriterion)评分函数

$$
\mathrm { A I C } ( B \mid D ) = \left| B \right| - L L ( B \mid D ) ~ .\tag{7.30}
$$

若 $\begin{array} { r } { f ( \theta ) = \frac { 1 } { 2 } \log m } \end{array}$ ，即每个参数用 $\scriptstyle { \frac { 1 } { 2 } } \log m$ 字节描述，则得到 BIC (BayesianInformation Criterion)评分函数

$$
\operatorname { B I C } ( B \mid D ) = { \frac { \log m } { 2 } } { \big | } B { \big | } - L L ( B \mid D ) ~ .\tag{7.31}
$$

显然，若 $f ( \theta ) = 0 ;$ 即不计算对网络进行编码的长度，则评分函数退化为负对数似然，相应的，学习任务退化为极大似然估计.

不难发现，若贝叶斯网 $B = \langle G , \Theta \rangle$ 的网络结构G固定，则评分函数$s ( B \mid D )$ 的第一项为常数.此时，最小化 $s ( B \mid D )$ 等价于对参数Θ的极大似然估计.

由式(7.29)和(7.26)可知，参数 $\theta _ { x _ { i } | \pi _ { i } }$ 能直接在训练数据D上通过经验估计获得，即

$$
\theta _ { x _ { i } | \pi _ { i } } = \hat { P } _ { D } ( x _ { i } \mid \pi _ { i } ) ~ ,\tag{7.32}
$$

即事件在训练数据上出现的频率.

其中 $\hat { P } _ { D } ( \cdot )$ 是D上的经验分布.因此，为了最小化评分函数 $s ( B \mid D )$ ，只需对网络结构进行搜索，而候选结构的最优参数可直接在训练集上计算得到

不幸的是，从所有可能的网络结构空间搜索最优贝叶斯网结构是一个NP难问题，难以快速求解，有两种常用的策略能在有限时间内求得近似解：第一种是贪心法，例如从某个网络结构出发，每次调整一条边(增加、删除或调整方向)，直到评分函数值不再降低为止;第二种是通过给网络结构施加约束来削减搜索空间，例如将网络结构限定为树形结构等.

例如 TAN [Friedman etal.,1997] 将结构限定为树形(半朴素贝叶斯分类器可看作贝叶斯网的特例).

---

## 第 177 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
P ( \mathbf { Q = q } \mid \mathbf { E = e } ) \simeq { \frac { n _ { q } } { T } } ~ .\tag{7.33}
$$

类别也可看作一个属性变量.

变分推断也很常用，参 见14.5节.

7.5.3 推断

贝叶斯网训练好之后就能用来回答“查询”(query)，即通过一些属性变量的观测值来推测其他属性变量的取值.例如在西瓜问题中，若我们观测到西瓜色泽青绿、敲声浊响、根蒂蜷缩，想知道它是否成熟、甜度如何.这样通过已知变量观测值来推测待查询变量的过程称为“推断”(inference)，已知变量观测值称为“证据”(evidence).

最理想的是直接根据贝叶斯网定义的联合概率分布来精确计算后验概率不幸的是，这样的“精确推断”已被证明是 NP难的[Cooper，1990]；换言之，当网络结点较多、连接稠密时，难以进行精确推断，此时需借助“近似推断”，通过降低精度要求，在有限时间内求得近似解．在现实应用中，贝叶斯网的近似推断常使用吉布斯采样(Gibbs sampling)来完成，这是一种随机采样方法，我们来看看它是如何工作的.

令 $\mathbf { Q } = \{ Q _ { 1 } , Q _ { 2 } , \dots , Q _ { n } \}$ 表示待查询变量， $\mathbf { E } = \{ E _ { 1 } , E _ { 2 } , \ldots , E _ { k } \}$ 为证据变量，已知其取值为 $\mathbf { e } = \{ e _ { 1 } , e _ { 2 } , \ldots , e _ { k } \}$ .目标是计算后验概率 $P ( \mathbf { Q } = \mathbf { q } \mid \mathbf { E } = \mathbf { e } )$ 其中 $\mathbf { q } = \{ q _ { 1 } , q _ { 2 } , \ldots , q _ { n } \}$ 是待查询变量的一组取值.以西瓜问题为例，待查询变量为 Q = {好瓜，甜度}，证据变量为E = {色泽，敲声，根蒂}且已知其取值为e = {青绿，浊响，蜷缩}，查询的目标值是 q = {是，高}，即这是好瓜且甜度高的概率有多大.

如图7.5所示，吉布斯采样算法先随机产生一个与证据E= e一致的样本${ \bf q } ^ { 0 }$ 作为初始点，然后每步从当前样本出发产生下一个样本．具体来说，在第t次采样中，算法先假设 $\mathbf { q } ^ { t } = \mathbf { q } ^ { t - 1 }$ ，然后对非证据变量逐个进行采样改变其取值，采样概率根据贝叶斯网B和其他变量的当前取值(即 ${ \bf Z } = { \bf z } )$ 计算获得．假定经过T次采样得到的与 q一致的样本共有 $n _ { q }$ 个，则可近似估算出后验概率

$$
P ( \mathbf { Q = q } \mid \mathbf { E = e } ) \simeq { \frac { n _ { q } } { T } } ~ .\tag{7.33}
$$

更多关于马尔可夫链和吉布斯采样的内容参见14.5节.

实质上，吉布斯采样是在贝叶斯网所有变量的联合状态空间与证据 ${ \bf E } = { \bf e }$ 一致的子空间中进行“随机漫步”(random walk).

每一步仅依赖于前一步的状态，这是一个“马尔可夫链”(Markov chain). 在一定条件下，无论从什么初始状态开始，马尔可夫链第t步的状态分布在 $t \to \infty$ 时必收敛于一个平稳分布(stationary distribution);对于吉布斯采样来说，这个分布恰好是$P ( \mathbf { Q } \mid \mathbf { E } = \mathbf { e } )$ .因此，在T很大时，吉布斯采样相当于根据 $P ( \mathbf { Q } \mid \mathbf { E } = \mathbf { e } )$ 采样，从而保证了式(7.33)收敛于 $P ( \mathbf { Q } = \mathbf { q } \mid \mathbf { E } = \mathbf { e } )$

更多关于推断的内容见第 14章.

---

## 第 178 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L L ( \Theta \mid { \bf X } , { \bf Z } ) = \ln P ( { \bf X } , { \bf Z } \mid \Theta ) ~ .\tag{7.34}
$$

需注意的是，由于马尔可夫链通常需很长时间才能趋于平稳分布，因此吉布斯采样算法的收敛速度较慢.此外，若贝叶斯网中存在极端概率“0”或$" _ { 1 } \mathbf { \Omega } ^ { p }$ ，则不能保证马尔可夫链存在平稳分布，此时吉布斯采样会给出错误的估计结果.

7.6 EM算法

在前面的讨论中，我们一直假设训练样本所有属性变量的值都已被观测到即训练样本是“完整”的．但在现实应用中往往会遇到“不完整”的训练样本，例如由于西瓜的根蒂已脱落，无法看出是“蜷缩”还是“硬挺”，则训练样本的“根蒂”属性变量值未知．在这种存在“未观测”变量的情形下，是否仍能对模型参数进行估计呢？

未观测变量的学名是“隐变量”(latent variable).

令 X表示已观测变量集，z表示隐变量集，表示模型参数．若欲对做极大似然估计，则应最大化对数似然

由于“似然”常基于指数族函数来定义，因此对数似然及后续 EM 迭代过程中一般是使用自然对数ln(·).

$$
L L ( \Theta \mid { \bf X } , { \bf Z } ) = \ln P ( { \bf X } , { \bf Z } \mid \Theta ) ~ .\tag{7.34}
$$

然而由于z是隐变量，上式无法直接求解．此时我们可通过对Z计算期望，来

---

## 第 179 页

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
\Theta ^ { t + 1 } = \underset { \Theta } { \arg \operatorname* { m a x } } ~ Q ( \Theta \mid \Theta ^ { t } ) ~ .\tag{7.37}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
{ \cal Q } ( \Theta \mid \Theta ^ { t } ) = \mathbb { E } _ { \mathbf { Z } \mid \mathbf { X } , \Theta ^ { t } } L L ( \Theta \mid \mathbf { X } , \mathbf { Z } ) \ .\tag{7.36}
$$

[Source visual] 机器学习 周志华.pdf: Source figure
Context: $$
L L ( \Theta \mid \mathbf { X } ) = \ln P ( \mathbf { X } \mid \Theta ) = \ln \sum _ { \mathbf { Z } } P ( \mathbf { X } , \mathbf { Z } \mid \Theta ) ~ .\tag{7.35}
$$

最大化已观测数据的对数“边际似然”(marginal likelihood)

$$
L L ( \Theta \mid \mathbf { X } ) = \ln P ( \mathbf { X } \mid \Theta ) = \ln \sum _ { \mathbf { Z } } P ( \mathbf { X } , \mathbf { Z } \mid \Theta ) ~ .\tag{7.35}
$$

直译为“期望最大化算法”，通常直接称 EM算法.

EM (Expectation-Maximization) 算法 [Dempster et al., 1977] 是常用的估计参数隐变量的利器，它是一种迭代式的方法，其基本想法是：若参数Θ已知则可根据训练数据推断出最优隐变量Z的值(E步)；反之，若Z的值已知，则可方便地对参数做极大似然估计(M步).

这里仅给出 EM 算法的一般描述，具体例子参见9.4.3 节.

这里仅给出 EM 算法的一般描述，具体例子参见9.4.3 节.

于是，以初始值 $\Theta ^ { 0 }$ 为起点，对式(7.35)，可迭代执行以下步骤直至收敛：

• 基于 $\Theta ^ { t }$ 推断隐变量Z的期望，记为 $\mathbf { Z } ^ { t } ;$

● 基于已观测变量 X 和 $\mathbf { Z } ^ { t }$ 对参数做极大似然估计，记为 $\Theta ^ { t + 1 }$

这就是EM算法的原型.

进一步，若我们不是取Z的期望，而是基于 $\Theta ^ { t }$ 计算隐变量Z的概率分布$P ( \mathbf { Z } \mid \mathbf { X } , \Theta ^ { t } )$ ，则EM算法的两个步骤是：

● E 步(Expectation): 以当前参数 $\Theta ^ { t }$ 推断隐变量分布 $P ( \mathbf { Z } \mid \mathbf { X } , \Theta ^ { t } )$ ，并计算对数似然 $L L ( \Theta \mid \mathbf { X } ,

\Theta ^ { t } )$ ，并计算对数似然 $L L ( \Theta \mid \mathbf { X } , \mathbf { Z } )$ 关于Z的期望

$$
{ \cal Q } ( \Theta \mid \Theta ^ { t } ) = \mathbb { E } _ { \mathbf { Z } \mid \mathbf { X } , \Theta ^ { t } } L L ( \Theta \mid \mathbf { X } , \mathbf { Z } ) \ .\tag{7.36}
$$

●M步(Maximization):寻找参数最大化期望似然，即

$$
\Theta ^ { t + 1 } = \underset { \Theta } { \arg \operatorname* { m a x } } ~ Q ( \Theta \mid \Theta ^ { t } ) ~ .\tag{7.37}
$$

简要来说，EM算法使用两个步骤交替计算:第一步是期望(E)步，利用当前估计的参数值来计算对数似然的期望值;第二步是最大化(M)步，寻找能使E步产生的似然期望最大化的参数值.然后，新得到的参数值重新被用于E步，…直至收敛到局部最优解.

EM 算法的收敛性分析参见 [Wu， 1983].

EM算法可看作用坐标 下降(coordinate descent) 法来最大化对数似然下界 的过程.

EM算法可看作用坐标 下降(coordinate descent) 法来最大化对数似然下界 的过程. 坐标下降法参见 附录 B.5.

事实上，隐变量估计问题也可通过梯度下降等优化算法求解，但由于求和的项数将随着隐变量的数目以指数级上升，会给梯度计算带来麻烦；而EM算法则可看作一种非梯度优化方法.

---

## 第 180 页

7.7 阅读材料

贝叶斯决策论在机器学习、模式识别等诸多关注数据分析的领域都有极为重要的地位.对贝叶斯定理进行近似求解，为机器学习算法的设计提供了一种有效途径.为避免贝叶斯定理求解时面临的组合爆炸、样本稀疏问题，朴素贝叶斯分类器引入了属性条件独立性假设．这个假设在现实应用中往往很难成立，但有趣的是，朴素贝叶斯分类器在很多情形下都能获得相当好的性能[Domingos and Pazzani, 1997; Ng and Jordan, 2002]. 一种解释是对分类任务来说，只需各类别的条件概率排序正确、无须精准概率值即可导致正确分类结果 [Domingos and Pazzani, 1997];另一种解释是，若属性间依赖对所有类别影响相同，或依赖关系的影响能相互抵消，则属性条件独立性假设在降低计算开销的同时不会对性能产生负面影响[Zhang, 2004].

朴素贝叶斯分类器在信息检索领域尤为常用 [Lewis, 1998]， [McCallum and Nigam, 1998] 对其在文本分类中的两种常见用法进行了比较.

根据对属性间依赖的涉及程度，贝叶斯分类器形成了一个“谱”：朴素贝叶斯分类器不考虑属性间依赖性，贝叶斯网能表示任意属性间的依赖性，二者分别位于“谱”的两端；介于两者之间的则是一系列半朴素贝叶斯分类器，它们基于各种假设和约束来对属性间的部分依赖性进行建模.一般认为，半朴素贝叶斯分类器的研究始于[Kononenko, 1991]. ODE 仅考虑依赖一个父属性，由此形成了独依赖分类器如 TAN [Friedman et al., 1997]、AODE [Webb et al.,2005]、LBR (lazy Bayesian Rule) [Zheng and Webb, 2000] 等; kDE 则考虑最多依赖 k 个父属性，由此形成了 k 依赖分类器如KDB [Sahami, 1996]、NBtree[Kohavi, 1996]等.

贝叶斯分类器(Bayes Classifier)与一般意义上的“贝叶斯学习”(BayesianLearning)有显著区别，前者是通过最大后验概率进行单点估计，后者则是进行分布估计. 关于贝叶斯学习的内容可参阅[Bishop, 2006].

贝叶斯网为不确定学习和推断提供了基本框架，因其强大的表示能力、良好的可解释性而广受关注[Pearl, 1988]. 贝叶斯网学习可分为结构学习和参数学习两部分. 参数学习通常较为简单，而结构学习则被证明是NP难问题 [Cooper, 1990; Chickering et al., 2004]，人们为此提出了多种评分搜索方法[Friedman and Goldszmidt, 1996]. 贝叶斯网通常被看作生成式模型，但近年来也有不少关于贝叶斯网判别式学习的研究 [Grossman and Domingos, 2004]. 关于贝叶斯网的更多介绍可参阅 [Jensen, 1997; Heckerman, 1998].

关于贝叶斯网的更多介绍可参阅 [Jensen, 1997; Heckerman, 1998].

EM算法是最常见的隐变量估计方法，在机器学习中有极为广泛的用途，例

J. Pearl 教授因这方面的卓越贡献而获得 2011年图灵奖，参见第14章.

贝叶斯网是经典的概率图模型，参见第14章.

---

## 第 181 页

“数据挖掘十大算法”还包括前几章介绍的C4.5、CART 决策树、支持向量机，以及后几章将要介绍的 AdaBoost、k 均值聚类、k近邻算法等.

如常被用来学习高斯混合模型(Gaussian mixture model, 简称 GMM)的参数;9.4节将介绍的k均值聚类算法就是一个典型的EM算法.更多关于EM算法的分析、拓展和应用可参阅 [McLachlan and Krishnan, 2008].

本章介绍的朴素贝叶斯算法和EM算法均曾入选“数据挖掘十大算法”[Wu et al., 2007].

---

## 第 182 页

习题

7.1试使用极大似然法估算西瓜数据集3.0中前3个属性的类条件概率.

7.2\*试证明：条件独立性假设不成立时，朴素贝叶斯分类器仍有可能产生最优贝叶斯分类器.

7.3试编程实现拉普拉斯修正的朴素贝叶斯分类器，并以西瓜数据集3.0为训练集，对p.151“测1”样本进行判别.

7.4实践中使用式(7.15)决定分类类别时，若数据的维数非常高，则概率连乘 $\textstyle \prod _ { i = 1 } ^ { d } P ( x _ { i } \mid c )$ 的结果通常会非常接近于0从而导致下溢.试述防止下溢的可能方案.

7.5试证明：二分类任务中两类数据满足高斯分布且方差相同时，线性判别分析产生贝叶斯最优分类器

7.6 试编程实现 AODE分类器，并以西瓜数据集 3.0 为训练集，对p.151的“测1”样本进行判别.

7.7 给定d个二值属性的二分类任务，假设对于任何先验概率项的估算至少需30个样例，则在朴素贝叶斯分类器式(7.15)中估算先验概率项$P ( c )$ 需 $3 0 \times 2 = 6 0$ 个样例. 试估计在 AODE式(7.23)中估算先验概率项 $P ( c , x _ { i } )$ 所需的样例数(分别考虑最好和最坏情形).

7.8 考虑图7.3，试证明：在同父结构中，若 $x _ { 1 }$ 的取值未知，则 $x _ { 3 } \bot \bot x _ { 4 }$ 不成立；在顺序结构中， $y \perp z \mid x ,$ 但 $y \bot \bot z$ 不成立.

7.9以西瓜数据集2.0为训练集，试基于BIC准则构建一个贝叶斯网.

7.10以西瓜数据集2.0中属性“脐部”为隐变量，试基于EM算法构建一个贝叶斯网.

西瓜数据集 3.0 见 p.84的表 4.3.

假设同先验；参见3.4 节.

西瓜数据集 3.0 见 p.84的表 4.3.

假设同先验；参见3.4 节.

西瓜数据集 2.0 见 p.76的表 4.1.
