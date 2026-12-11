# 深度学习入门：基于Python的理论与实现 (斋藤康毅)

> 来源文件：`深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 2/3 部分

---

## 第 124 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4-8 $f ( x _ { 0 } , x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的图像
Context: 这里，我们假定向参数输入了一个NumPy数组。函数的内部实现比较简单，先计算NumPy数组中各个元素的平方，再求它们的和 $\left( \mathsf { n p } . \mathsf { s u m } ( \mathsf { x } ^ { \ast \ast 2 } ) \right.$ 也可以实现同样的处理)。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathsf { r e t u r n \ x } [ \Theta ] ^ { * * 2 } + \mathsf { x } [ 1 ] ^ { * * 2 } } \\
 & { \# \enspace \frac { \sharp \sharp } { \sharp } \mathsf { r e t u r n \ n p . 5 u m } ( \mathsf { x } ^ { * * 2 } ) } \end{array}
$$

\mathsf { s u m } ( \mathsf { x } ^ { \ast \ast 2 } ) \right.$ 也可以实现同样的处理)。我们来画一下这个函数的图像。结果如图4-8所示，是一个三维图像。 现在我们来求式(4.6)的导数。这里需要注意的是，式(4.6)有两个变量，所以有必要区分对哪个变量求导数，即对 $x _ { 0 }$ 和 $x _ { 1 }$ 两个变量中的哪一个求导数。另外，我们把这里讨论的有多个变量的函数的导数称为偏导数。

另外，我们把这里讨论的有多个变量的函数的导数称为偏导数。用数学式表示的话，可以写成 $\frac { \partial f } { \partial \boldsymbol { x } _ { 0 } } , \frac { \partial f } { \partial \boldsymbol { x } _ { 1 } }$ O

$$
\begin{array} { r l } & { \mathsf { r e t u r n \ x } [ \Theta ] ^ { * * 2 } + \mathsf { x } [ 1 ] ^ { * * 2 } } \\
 & { \# \enspace \frac { \sharp \sharp } { \sharp } \mathsf { r e t u r n \ n p . 5 u m } ( \mathsf { x } ^ { * * 2 } ) } \end{array}
$$

这里，我们假定向参数输入了一个NumPy数组。函数的内部实现比较简单，先计算NumPy数组中各个元素的平方，再求它们的和 $\left( \mathsf { n p } . \mathsf { s u m } ( \mathsf { x } ^ { \ast \ast 2 } ) \right.$ 也可以实现同样的处理)。我们来画一下这个函数的图像。结果如图4-8所示，是一个三维图像。

现在我们来求式(4.6)的导数。这里需要注意的是，式(4.6)有两个变量，所以有必要区分对哪个变量求导数，即对 $x _ { 0 }$ 和 $x _ { 1 }$ 两个变量中的哪一个求导数。另外，我们把这里讨论的有多个变量的函数的导数称为偏导数。用数学式表示的话，可以写成 $\frac { \partial f } { \partial \boldsymbol { x } _ { 0 } } , \frac { \partial f } { \partial \boldsymbol { x } _ { 1 } }$ O

怎么求偏导数呢？我们先试着解一下下面两个关于偏导数的问题。

---

## 第 125 页

问题1：求 $x _ { 0 } = 3 , x _ { 1 } = 4$ 时，关于 $x _ { 0 }$ 的偏导数 $\frac { \partial f } { \partial x _ { 0 } }$ O



问题2：求 $x _ { 0 } = 3 , x _ { 1 } = 4$ 时，关于 $x _ { 1 }$ 的偏导数 $\frac { \partial f } { \partial x _ { 1 } }$ O



在这些问题中，我们定义了一个只有一个变量的函数，并对这个函数进行了求导。例如，问题1中，我们定义了一个固定 $x _ { 1 } = 4$ 的新函数，然后对只有变量 $x _ { 0 }$ 的函数应用了求数值微分的函数。从上面的计算结果可知，问题1的答案是6.00000000000378，问题2的答案是7.999999999999119，和解析解的导数基本一致。

像这样，偏导数和单变量的导数一样，都是求某个地方的斜率。

像这样，偏导数和单变量的导数一样，都是求某个地方的斜率。不过，偏导数需要将多个变量中的某一个变量定为目标变量，并将其他变量固定为某个值。在上例的代码中，为了将目标变量以外的变量固定到某些特定的值上，我们定义了新函数。然后，对新定义的函数应用了之前的求数值微分的函数，得到偏导数。

4.4 梯度

在刚才的例子中，我们按变量分别计算了 $x _ { 0 }$ 和 $x _ { 1 }$ 的偏导数。现在，我们希望一起计算 $x _ { 0 }$ 和 $x _ { 1 }$ 的偏导数。比如，我们来考虑求 $x _ { 0 } = 3 , x _ { 1 } = 4$ 时 $( x _ { 0 } , x _ { 1 } )$ 的偏导数 $\left( \frac { \partial f } { \partial x _ { 0 } } ,

x _ { 1 } )$ 的偏导数 $\left( \frac { \partial f } { \partial x _ { 0 } } , \frac { \partial f } { \partial x _ { 1 } } \right)$ 。另外，像 $\begin{array} { r } { \left( \frac { { \partial { f } } } { { \partial { x _ { 0 } } } } , \frac { { \partial { f } } } { { \partial { x _ { 1 } } } } \right) } \end{array}$ 这样的由全部变量的偏导数汇总而成的向量称为梯度(gradient)。梯度可以像下面这样来实现。

---

## 第 126 页

函数numerical\_gradient(f，x)的实现看上去有些复杂，但它执行的处理和求单变量的数值微分基本没有区别。需要补充说明一下的是，np.zeroslike(x)会生成一个形状和×相同、所有元素都为0的数组。

函数numerical\_gradient(f，x)中，参数f为函数，×为NumPy数组，该函数对NumPy数组×的各个元素求数值微分。现在，我们用这个函数实际计算一下梯度。这里我们求点(3,4)、(0,2)、(3,0)处的梯度。

像这样，我们可以计算 $( x _ { 0 } , x _ { 1 } )$ 在各点处的梯度。上例中，点(3,4)处的梯度是(6,8)、点(0,2)处的梯度是(0,4)、点(3,0)处的梯度是(6,0)。这个梯度意味着什么呢？为了更好地理解，我们把 $f ( x _ { 0 } + x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的梯度画在图上。不过，这里我们画的是元素值为负梯度②的向量(源代码在ch04/gradient\_2d.py中)。

①实际上，虽然求到的值是[6.0000000000037801，7.9999999999991189]，但实际输出的是[6.，8.

]。这是因为在输出NumPy数组时，数值会被改成“易读”的形式。

②后面我们将会看到，负梯度方向是梯度法中变量的更新方向。—译者注

---

## 第 127 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4-9 $f ( x _ { 0 } , x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的梯度
Context: 如图4-9所示， $f ( x _ { 0 } + x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的梯度呈现为有向向量(箭头)。

观察图4-9，我们发现梯度指向函数 $f ( x _ { 0 } , x _ { 1 } )$ 的“最低处”(最小值)，就像指南针一样，所有的箭头都指向同一点。其次，我们发现离“最低处”越远，箭头越大。 虽然图4-9中的梯度指向了最低处，但并非任何时候都这样。实际上，梯度会指向各点处的函数值降低的方向。更严格地讲，梯度指示的方向是各点处的函数值减小最多的方向①。

更严格地讲，梯度指示的方向是各点处的函数值减小最多的方向①。这是一个非常重要的性质，请一定牢记!

如图4-9所示， $f ( x _ { 0 } + x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的梯度呈现为有向向量(箭头)。观察图4-9，我们发现梯度指向函数 $f ( x _ { 0 } , x _ { 1 } )$ 的“最低处”(最小值)，就像指南针一样，所有的箭头都指向同一点。其次，我们发现离“最低处”越远，箭头越大。



虽然图4-9中的梯度指向了最低处，但并非任何时候都这样。实际上，梯度会指向各点处的函数值降低的方向。更严格地讲，梯度指示的方向是各点处的函数值减小最多的方向①。这是一个非常重要的性质，请一定牢记!

4.4.1 梯度法

机器学习的主要任务是在学习时寻找最优参数。同样地，神经网络也必须在学习时找到最优参数(权重和偏置)。这里所说的最优参数是指损失函数取最小值时的参数。但是，一般而言，损失函数很复杂，参数空间庞大，我们不知道它在何处能取得最小值。而通过巧妙地使用梯度来寻找函数最小值(或者尽可能小的值)的方法就是梯度法。

①高等数学告诉我们，方向导数=cos(θ)× 梯度(θ是方向导数的方向与梯度方向的夹角)。因此，所有的下降方向中，梯度方向下降最多。——译者注

---

## 第 128 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 这里需要注意的是，梯度表示的是各点处的函数值减小最多的方向。因此，无法保证梯度所指的方向就是函数的最小值或者真正应该前进的方向。实际上，在复杂的函数中，梯度指示的方向基本上都不是函数值最小处。 函数的极小值、最小值以及被称为鞍点(saddle point)的地方，梯度为0。极小值是局部最小值，也就是限定在某个范围内的最小值。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 此时梯度法就派上用场了。在梯度法中，函数的取值从当前位置沿着梯度方向前进一定距离，然后在新的地方重新求梯度，再沿着新梯度方向前进，如此反复，不断地沿梯度方向前进。像这样，通过不断地沿梯度方向前进，逐渐减小函数值的过程就是梯度法(gradient method)。梯度法是解决机器学习中最优化问题的常用方法，特别是在神经网络的学习中经常被使用。

[图像描述] part01_14ae91842e3cd1e046ef24577f485b6113f8e23c43dd99da9dbf1c9b5e38f42d.jpg

A grayscale silhouette of a scorpion enclosed within a thin square border. The scorpion’s segmented body runs diagonally; several thin legs extend to the left, two pincers/claws extend toward the lower right, and a curved tail arches over the back and ends in a stinger near the upper right. No visible text, labels, numbers, or OCR content are present. The image functions as an unlabeled pictogram or logo-like icon representing a scorpion; it is not a labeled anatomical or educational diagram. It could be cited as a scorpion silhouette/symbol, possibly evoking the zodiac sign Scorpio, though the image itself provides no text confirming that interpretation.

[图像描述] part01_f35ff99fa7c172f8f9a3a5fa6f0190804c2145a2b59daa4f8ce84b3906919128.jpg

The image shows a solid black silhouette of a bird enclosed within a thin black rectangular border on a white background. No text, labels, or OCR content is visible.

The bird is depicted in profile facing right. It has a rounded head, a long, slightly curved pointed bill, a plump body, a long tail angled downward toward the right, and two thin legs with splayed toes. The silhouette resembles a blackbird or grackle-type bird.

Its educational/technical meaning is that of an outline identifier or icon: by omitting color and internal markings, it emphasizes body shape, bill form, tail angle, and posture, which can be used in bird-identification contexts or as a simple logo/graphic. It does not provide species-specific markings or text, so identification beyond general bird shape should not be inferred.

梯度法是解决机器学习中最优化问题的常用方法，特别是在神经网络的学习中经常被使用。 根据目的是寻找最小值还是最大值，梯度法的叫法有所不同。严格地讲，寻找最小值的梯度法称为梯度下降法(gradient descent method)，寻找最大值的梯度法称为梯度上升法(gradient ascent method)。但是通过反转损失函数的符号，求最小值的问题和求最大值的问题会变成相同的问题，因此“下降”还是“上升”的差异本质上并不重要。一般来说，神经网络(深度学习)中，梯度法主要是指梯度下降法。

极小值是局部最小值，也就是限定在某个范围内的最小值。鞍点是从某个方向上看是极大值，从另一个方向上看则是极小值的点。虽然梯度法是要寻找梯度为0的地方，但是那个地方不一定就是最小值(也有可能是极小值或者鞍点)。此外，当函数很复杂且呈扁平状时，学习可能会进入一个(几乎)平坦的地区，陷入被称为“学习高原”的无法前进的停滞期。

这里需要注意的是，梯度表示的是各点处的函数值减小最多的方向。因此，无法保证梯度所指的方向就是函数的最小值或者真正应该前进的方向。实际上，在复杂的函数中，梯度指示的方向基本上都不是函数值最小处。



函数的极小值、最小值以及被称为鞍点(saddle point)的地方，梯度为0。极小值是局部最小值，也就是限定在某个范围内的最小值。鞍点是从某个方向上看是极大值，从另一个方向上看则是极小值的点。虽然梯度法是要寻找梯度为0的地方，但是那个地方不一定就是最小值(也有可能是极小值或者鞍点)。

此外，当函数很复杂且呈扁平状时，学习可能会进入一个(几乎)平坦的地区，陷入被称为“学习高原”的无法前进的停滞期。

虽然梯度的方向并不一定指向最小值，但沿着它的方向能够最大限度地减小函数的值。因此，在寻找函数的最小值(或者尽可能小的值)的位置的任务中，要以梯度的信息为线索，决定前进的方向。

此时梯度法就派上用场了。在梯度法中，函数的取值从当前位置沿着梯度方向前进一定距离，然后在新的地方重新求梯度，再沿着新梯度方向前进，如此反复，不断地沿梯度方向前进。像这样，通过不断地沿梯度方向前进，逐渐减小函数值的过程就是梯度法(gradient method)。

像这样，通过不断地沿梯度方向前进，逐渐减小函数值的过程就是梯度法(gradient method)。梯度法是解决机器学习中最优化问题的常用方法，特别是在神经网络的学习中经常被使用。



根据目的是寻找最小值还是最大值，梯度法的叫法有所不同。严格地讲，寻找最小值的梯度法称为梯度下降法(gradient descent method)，寻找最大值的梯度法称为梯度上升法(gradient ascent method)。但是通过反转损失函数的符号，求最小值的问题和求最大值的问题会变成相同的问题，因此“下降”还是“上升”的差异本质上并不重要。一般来说，神经网络(深度学习)中，梯度法主要是指梯度下降法。

---

## 第 129 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c c c } { \displaystyle { x _ { 0 } = x _ { 0 } - \eta \frac { \partial f } { \partial x _ { 0 } } } } \\
 { \displaystyle { x _ { 1 } = x _ { 1 } - \eta \frac { \partial f } { \partial x _ { 1 } } } } \end{array}\tag{4.7}
$$

现在，我们尝试用数学式来表示梯度法，如式(4.7)所示。

$$
\begin{array} { c c c } { \displaystyle { x _ { 0 } = x _ { 0 } - \eta \frac { \partial f } { \partial x _ { 0 } } } } \\
 { \displaystyle { x _ { 1 } = x _ { 1 } - \eta \frac { \partial f } { \partial x _ { 1 } } } } \end{array}\tag{4.7}
$$

式(4.7)的 $\eta$ 表示更新量，在神经网络的学习中，称为学习率(learningrate)。学习率决定在一次学习中，应该学习多少，以及在多大程度上更新参数。

式(4.7)是表示更新一次的式子，这个步骤会反复执行。也就是说，每一步都按式(4.7)更新变量的值，通过反复执行此步骤，逐渐减小函数值。

也就是说，每一步都按式(4.7)更新变量的值，通过反复执行此步骤，逐渐减小函数值。虽然这里只展示了有两个变量时的更新过程，但是即便增加变量的数量，也可以通过类似的式子(各个变量的偏导数)进行更新。

学习率需要事先确定为某个值，比如0.01或0.001。一般而言，这个值过大或过小，都无法抵达一个“好的位置”。在神经网络的学习中，一般会一边改变学习率的值，一边确认学习是否正确进行了。

下面，我们用Python来实现梯度下降法。如下所示，这个实现很简单。

下面，我们用Python来实现梯度下降法。如下所示，这个实现很简单。



参数f是要进行最优化的函数，init\_x是初始值，lr是学习率learningrate，step\_num是梯度法的重复次数。numerical\_gradient(f,x)会求函数的梯度，用该梯度乘以学习率得到的值进行更新操作，由step\_num指定重复的次数。

使用这个函数可以求函数的极小值，顺利的话，还可以求函数的最小值。下面，我们就来尝试解决下面这个问题。

---

## 第 130 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4-10 $f ( x _ { 0 } , x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的梯度法的更新过程：虚线是函数的等高线
Context: 这里，设初始值为(-3.0，4.0)，开始使用梯度法寻找最小值。最终的结果是(-6.1e-10，8.1e-10)，非常接近(0，0)。

0)，开始使用梯度法寻找最小值。最终的结果是(-6.1e-10，8.1e-10)，非常接近(0，0)。实际上，真的最小值就是(0，0)，所以说通过梯度法我们基本得到了正确结果。如果用图来表示梯度法的更新过程，则如图4-10所示。可以发现，原点处是最低的地方，函数的取值一点点在向其靠近。这个图的源代码在ch04/gradient\_method.py中(但ch04/gradient\_method.py不显示表示等高线的虚线)。 4.4 梯度

问题：请用梯度法求 $f ( x _ { 0 } + x _ { 1 } ) = x _ { 0 } ^ { 2 } + x _ { 1 } ^ { 2 }$ 的最小值。



这里，设初始值为(-3.0，4.0)，开始使用梯度法寻找最小值。最终的结果是(-6.1e-10，8.1e-10)，非常接近(0，0)。实际上，真的最小值就是(0，0)，所以说通过梯度法我们基本得到了正确结果。如果用图来表示梯度法的更新过程，则如图4-10所示。可以发现，原点处是最低的地方，函数的取值一点点在向其靠近。这个图的源代码在ch04/gradient\_method.py中(但ch04/gradient\_method.py不显示表示等高线的虚线)。

---

## 第 131 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 实验结果表明，学习率过大的话，会发散成一个很大的值；反过来，学习率过小的话，基本上没怎么更新就结束了。也就是说，设定合适的学习率是一个很重要的问题。 像学习率这样的参数称为超参数。这是一种和神经网络的参数(权重和偏置)性质不同的参数。相对于神经网络的权重参数是通过训练数据和学习算法自动获得的，学习率这样的超参数则是人工设定的。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).

[图像描述] part01_1f38a6c7c6dad2b01fc7d40c044c6109a710917ea915dbe2cecdeb34c14b2c07.jpg

A black silhouette of a bird appears inside a thin black square outline on a white background. The bird is shown in profile, facing right, with a rounded head, pointed beak, plump body, long tail angled down to the lower right, and two thin legs with spread toes standing on the square’s bottom line. Part of the tail and one foot extend slightly outside the square. No visible text, labels, or OCR. The image functions as a simple icon, logo-like graphic, or clip-art silhouette rather than a labeled technical or educational diagram.

sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { { W = \left( \begin{array} { l l l } { { w _ { 1 1 } } } & { { w _ { 1 2 } } } & { { w _ { 1 3 } } } \\
 { { w _ { 2 1 } } } & { { w _ { 2 2 } } } & { { w _ { 2 3 } } } \end{array} \right) } } \\ { { \displaystyle \frac { \partial L } { \partial W } = \left( \begin{array} { l l l } { { \frac { \partial L } { \partial w _ { 1 1 } } } } & { { \frac { \partial L } { \partial w _ { 1 2 } } } } & { { \frac { \partial L } { \partial w _ { 1 3 } } } } \\ { { \frac { \partial L }

相对于神经网络的权重参数是通过训练数据和学习算法自动获得的，学习率这样的超参数则是人工设定的。一般来说，超参数需要尝试多个值，以便找到一种可以使学习顺利进行的设定。

前面说过，学习率过大或者过小都无法得到好的结果。我们来做个实验验证一下。





实验结果表明，学习率过大的话，会发散成一个很大的值；反过来，学习率过小的话，基本上没怎么更新就结束了。也就是说，设定合适的学习率是一个很重要的问题。



像学习率这样的参数称为超参数。这是一种和神经网络的参数(权重和偏置)性质不同的参数。相对于神经网络的权重参数是通过训练数据和学习算法自动获得的，学习率这样的超参数则是人工设定的。一般来说，超参数需要尝试多个值，以便找到一种可以使学习顺利进行的设定。

4.4.2 神经网络的梯度

神经网络的学习也要求梯度。这里所说的梯度是指损失函数关于权重参数的梯度。

这里所说的梯度是指损失函数关于权重参数的梯度。比如，有一个只有一个形状为2×3的权重W的神经网络，损失函数用L表示。此时，梯度可以用 $\frac { \partial L } { \partial W }$ 表示。用数学式表示的话，如下所示。

$$
\begin{array} { c } { { W = \left( \begin{array} { l l l } { { w _ { 1 1 } } } & { { w _ { 1 2 } } } & { { w _ { 1 3 } } } \\
 { { w _ { 2 1 } } } & { { w _ { 2 2 } } } & { { w _ { 2 3 } } } \end{array} \right) } } \\ { { \displaystyle \frac { \partial L } { \partial W } = \left( \begin{array} { l l l } { { \frac { \partial L } { \partial w _ { 1 1 } } } } & { { \frac { \partial L } { \partial w _ { 1 2 } } } } & { { \frac { \partial L } { \partial w _ { 1 3 } } } } \\
 { { \frac { \partial L } { \partial w _ { 2 1 } } } } & { { \frac { \partial L } { \partial w _ { 2 2 } } } } & { { \frac { \partial L } { \partial w _ { 2 3 } } } } \end{array} \right) } } \end{array}\tag{4.

8}
$$

$\frac { \partial L } { \partial W }$ 的元素由各个元素关于W的偏导数构成。比如，第1行第1列的元素 $\frac { \partial L } { \partial w _ { 1 1 } }$ 表示当 $w _ { 1 1 }$ 稍微变化时，损失函数L会发生多大变化。这里的重点是，$\frac { \partial L } { \partial W }$ 的形状和W相同。实际上，式(4.8)中的W和 $\frac { \partial L } { \partial W }$ 都是2×3的形状。

---

## 第 132 页

下面，我们以一个简单的神经网络为例，来实现求梯度的代码。为此，我们要实现一个名为simpleNet的类(源代码在ch04/gradient\_simplenet.py中)。



这里使用了common/functions.py中的softmax和cross\_entropy\_error方法，以及common/gradient.py中的numerical\_gradient方法。simpleNet类只有一个实例变量，即形状为2×3的权重参数。它有两个方法，一个是用于预测的predict(x)，另一个是用于求损失函数值的loss(x,t)。这里参数×接收输入数据，t接收正确解标签。现在我们来试着用一下这个simpleNet。

---

## 第 133 页

接下来求梯度。和前面一样，我们使用numerical\_gradient(f，x)求梯度(这里定义的函数f(W)的参数w是一个伪参数。因为numerical\_gradient(f，x)会在内部执行f(x),为了与之兼容而定义了f(W))。



numerical\_gradient(f，x)的参数f是函数，x是传给函数f的参数。因此，这里参数×取net.w，并定义一个计算损失函数的新函数f，然后把这个新定义的函数传递给numerical\_gradient(f，x)。

numerical gradient(f，net.W)的结果是dW，一个形状为2×3的二维数组。观察一下dw的内容，例如，会发现 $\frac { \partial L } { \partial W }$ 中的 $\frac { \partial L } { \partial w _ { 1 1 } }$ 的值大约是0.2，这表示如果将 $w _ { 1 1 }$ 增加h，那么损失函数的值会增加0.2h。再如， $\frac { \partial L } { \partial w _ { 2 3 } }$ 对应的值大约是-0.

2h。再如， $\frac { \partial L } { \partial w _ { 2 3 } }$ 对应的值大约是-0.5，这表示如果将 $w _ { 2 3 }$ 增加h，损失函数的值将减小0.5h。因此，从减小损失函数值的观点来看， $w _ { 2 3 }$ 应向正方向更新， $w _ { 1 1 }$ 应向负方向更新。至于更新的程度， $w _ { 2 3 }$ 比 $w _ { 1 1 }$ 的贡献要大。

另外，在上面的代码中，定义新函数时使用了“deff(x)：…”的形式。实际上，Python中如果定义的是简单的函数，可以使用lambda表示法。使用lambda的情况下，上述代码可以如下实现。

---

## 第 134 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 求出神经网络的梯度后，接下来只需根据梯度法，更新权重参数即可。在下一节中，我们会以2层神经网络为例，实现整个学习过程。 为了对应形状为多维数组的权重参数w，这里使用的numerical\_gradient()和之前的实现稍有不同。不过，改动只是为了对应多维数组，所以改动并不大。这里省略了对代码的说明，想知道细节的读者请参考源代码(common/gradient.py)。

[图像描述] part01_0120c49e3e56f7d9bd4668b8bccf61c9941b1315d2fe4382c89886c86a8d0d0c.jpg

The image shows a solid black silhouette of a bird, resembling a crow or raven, standing in left-facing profile with a long beak, two thin legs, and a tail angled down-right. The bird is enclosed within a thin black square outline on a white background. No visible text, labels, diagrams, tables, or additional logos are present. The graphic is a simple monochrome icon, potentially usable as a logo or symbol; it contains no further educational or technical detail beyond the bird silhouette.

求出神经网络的梯度后，接下来只需根据梯度法，更新权重参数即可。在下一节中，我们会以2层神经网络为例，实现整个学习过程。



为了对应形状为多维数组的权重参数w，这里使用的numerical\_gradient()和之前的实现稍有不同。不过，改动只是为了对应多维数组，所以改动并不大。这里省略了对代码的说明，想知道细节的读者请参考源代码(common/gradient.py)。

4.5 学习算法的实现

关于神经网络学习的基础知识，到这里就全部介绍完了。“损失函数”“mini-batch”“梯度”“梯度下降法”等关键词已经陆续登场，这里我们来确认一下神经网络的学习步骤，顺便复习一下这些内容。神经网络的学习步骤如下所示。

神经网络的学习步骤如下所示。

前提

神经网络存在合适的权重和偏置，调整权重和偏置以便拟合训练数据的过程称为“学习”。神经网络的学习分成下面4个步骤。

步骤1(mini-batch)

从训练数据中随机选出一部分数据，这部分数据称为mini-batch。我们的目标是减小mini-batch的损失函数的值。

步骤2(计算梯度)

为了减小mini-batch的损失函数的值，需要求出各个权重参数的梯度。  
梯度表示损失函数的值减小最多的方向。

步骤3(更新参数)

将权重参数沿梯度方向进行微小更新。

---

## 第 135 页

步骤4(重复)

重复步骤1、步骤2、步骤3。

神经网络的学习按照上面4个步骤进行。这个方法通过梯度下降法更新参数，不过因为这里使用的数据是随机选择的minibatch数据，所以又称为随机梯度下降法(stochastic gradient descent)。“随机”指的是“随机选择的”的意思，因此，随机梯度下降法是“对随机选择的数据进行的梯度下降法”。深度学习的很多框架中，随机梯度下降法一般由一个名为SGD的函数来实现。SGD来源于随机梯度下降法的英文名称的首字母。

下面，我们来实现手写数字识别的神经网络。这里以2层神经网络(隐藏层为1层的网络)为对象，使用MNIST数据集进行学习。

4.5.

这里以2层神经网络(隐藏层为1层的网络)为对象，使用MNIST数据集进行学习。

4.5.1 2层神经网络的类

首先，我们将这个2层神经网络实现为一个名为TwoLayerNet的类，实现过程如下所示①。源代码在ch04/two\_layer\_net.py中。



①TwoLayerNet的实现参考了斯坦福大学CS231n课程提供的Python源代码。

---

## 第 136 页

虽然这个类的实现稍微有点长，但是因为和上一章的神经网络的前向处理的实现有许多共通之处，所以并没有太多新东西。我们先把这个类中用到的变量和方法整理一下。表4-1中只罗列了重要的变量，表4-2中则罗列了所有的方法。

---

## 第 137 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表4-2 TwoLayerNet类的方法
Context: TwoLayerNet类有params和grads两个字典型实例变量。params变量中保存了权重参数，比如params['W1']以NumPy数组的形式保存了第1层的权重参数。此外，第1层的偏置可以通过param['b1']进行访问。这里来看一个例子。
Structured table: <table><tr><td rowspan=1 colspan=2>方法                             说明</td>
</tr>
<tr><td rowspan=1 colspan=1>_init__(self, input_size,hidden_size, output_size)</td>
<td rowspan=1 colspan=1>进行初始化。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表4-1 TwolayerNet类中使用的变量
Context: 111
Structured table: <table><tr><td rowspan=1 colspan=2>变量           说明</td>
</tr>
<tr><td rowspan=1 colspan=1>params</td>
<td rowspan=1 colspan=1>保存神经网络的参数的字典型变量(实例变量)。params[&#x27;W1&#x27;]是第1层的权重，params[&#x27;b1&#x27;]是第1层的偏置。params[&#x27;W2&#x27;]是第2层的权重，params[&#x27;b2&#x27;

]是第1层的偏置。params[&#x27;W2&#x27;]是第2层的权重，params[&#x27;b2&#x27;]是第2层的偏置</td>
</tr>
<tr><td rowspan=1 colspan=1>grads</td>
<td rowspan=1 colspan=1>保存梯度的字典型变量(numerical_gradient()方法的返回值)。grads[&#x27;W1&#x27;]是第1层权重的梯度，grads[&#x27;b1&#x27;]是第1层偏置的梯度。grads[&#x27;W2&#x27;]是第2层权重的梯度，grads[&#x27;b2&#x27;]是第2层偏置的梯度</td>
</tr>
</table>

input_size,hidden_size, output_size)</td>
<td rowspan=1 colspan=1>进行初始化。参数从头开始依次表示输入层的神经元数、隐藏层的神经元数、输出层的神经元数</td>
</tr>
<tr><td rowspan=1 colspan=1>predict(self, x)</td>
<td rowspan=1 colspan=1>进行识别(推理)。参数×是图像数据</td>
</tr>
<tr><td rowspan=1 colspan=1>loss(self, x, t)</td>
<td rowspan=1 colspan=1>计算损失函数的值。参数x是图像数据，t是正确解标签(后面3个方法的参数也一样）</td>
</tr>
<tr><td rowspan=1 colspan=1>accuracy(self, x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x,

x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x, t)</td>
<td rowspan=1 colspan=1>计算权重参数的梯度</td>
</tr>
<tr><td rowspan=1 colspan=1>gradient(self, x, t)</td>
<td rowspan=1 colspan=1>计算权重参数的梯度。numerical_gradient()的高速版，将在下一章实现</td>
</tr>
</table>

<table><tr><td rowspan=1 colspan=2>变量           说明</td>
</tr>
<tr><td rowspan=1 colspan=1>params</td>
<td rowspan=1 colspan=1>保存神经网络的参数的字典型变量(实例变量)。params[&#x27;W1&#x27;]是第1层的权重，params[&#x27;b1&#x27;]是第1层的偏置。params[&#x27;W2&#x27;]是第2层的权重，params[&#x27;b2&#x27;]是第2层的偏置</td>
</tr>
<tr><td rowspan=1 colspan=1>grads</td>
<td rowspan=1 colspan=1>保存梯度的字典型变量(numerical_gradient()方法的返回值)。grads[&#x27;W1&#x27;]是第1层权重的梯度，grads[&#x27;b1&#x27;]是第1层偏置的梯度。grads[&#x27;W2&#x27;]是第2层权重的梯度，grads[&#x27;b2&#x27;

grads[&#x27;W2&#x27;]是第2层权重的梯度，grads[&#x27;b2&#x27;]是第2层偏置的梯度</td>
</tr>
</table>
表4-1 TwolayerNet类中使用的变量

<table><tr><td rowspan=1 colspan=2>方法                             说明</td>
</tr>
<tr><td rowspan=1 colspan=1>_init__(self, input_size,hidden_size, output_size)</td>
<td rowspan=1 colspan=1>进行初始化。参数从头开始依次表示输入层的神经元数、隐藏层的神经元数、输出层的神经元数</td>
</tr>
<tr><td rowspan=1 colspan=1>predict(self, x)</td>
<td rowspan=1 colspan=1>进行识别(推理)。参数×是图像数据</td>
</tr>
<tr><td rowspan=1 colspan=1>loss(self, x, t)</td>
<td rowspan=1 colspan=1>计算损失函数的值。参数x是图像数据，t是正确解标签(后面3个方法的参数也一样）</td>
</tr>
<tr><td rowspan=1 colspan=1>accuracy(self, x,

参数x是图像数据，t是正确解标签(后面3个方法的参数也一样）</td>
</tr>
<tr><td rowspan=1 colspan=1>accuracy(self, x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x, t)</td>
<td rowspan=1 colspan=1>计算权重参数的梯度</td>
</tr>
<tr><td rowspan=1 colspan=1>gradient(self, x, t)</td>
<td rowspan=1 colspan=1>计算权重参数的梯度。numerical_gradient()的高速版，将在下一章实现</td>
</tr>
</table>
表4-2 TwoLayerNet类的方法

TwoLayerNet类有params和grads两个字典型实例变量。params变量中保存了权重参数，比如params['W1']以NumPy数组的形式保存了第1层的权重参数。此外，第1层的偏置可以通过param['b1']进行访问。这里来看一个例子。

---

## 第 138 页

如上所示，params变量中保存了该神经网络所需的全部参数。并且，params变量中保存的权重参数会用在推理处理(前向处理)中。顺便说一下，推理处理的实现如下所示。



此外，与params变量对应，grads变量中保存了各个参数的梯度。如下所示，使用numerical\_gradient()方法计算梯度后，梯度的信息将保存在grads变量中。



接着，我们来看一下TwoLayerNet的方法的实现。首先是\_\_init\_\_(self，input\_size，hidden\_size，output\_size)方法，它是类的初始化方法(所谓初始化方法，就是生成TwoLayerNet实例时被调用的方法)。从第1个参数开始，依次表示输入层的神经元数、隐藏层的神经元数、输出层的神经元数。

从第1个参数开始，依次表示输入层的神经元数、隐藏层的神经元数、输出层的神经元数。另外，因为进行手写数字识别时，输入图像的大小是784(28×28)，输出为10个类别，所以指定参数input\_size=784、output\_size=10，将隐藏层的个数hidden\_size设置为一个合适的值即可。

此外，这个初始化方法会对权重参数进行初始化。如何设置权重参数的初始值这个问题是关系到神经网络能否成功学习的重要问题。后面我们会详细讨论权重参数的初始化，这里只需要知道，权重使用符合高斯分布的随机数进行初始化，偏置使用0进行初始化。predict(self，x)和accuracy(self，x，t)的实现和上一章的神经网络的推理处理基本一样。如果仍有不明白的地方，请再回顾一下上一章的内容。另外，loss(self，x，t)

---

## 第 139 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 剩下的numericalgradient(self，x，t)方法会计算各个参数的梯度。根据数值微分，计算各个参数相对于损失函数的梯度。另外，gradient(self，x，t)是下一章要实现的方法，该方法使用误差反向传播法高效地计算梯度。 numerical gradient(self，x，t)基于数值微分计算参数的梯度。下一章，我们会介绍一个高速计算梯度的方法，称为误差反向传播法。用误差反向传播法求到的梯度和数值微分的结果基本一致，但可以高速地进行处理。

[图像描述] part01_0189034d36d6e5822d5bcb4f86260b1364858c30a134a18d60d8fb1fb8d782d8.jpg

The image shows a solid black silhouette of a bird enclosed within a thin square border. No text, labels, or OCR content are visible. The bird stands on two thin legs with spread toes; its body faces left, with a rounded head and open beak near the upper-left area, and a long tail extending down toward the lower right. The silhouette resembles a crow, blackbird, or similar passerine, but the image lacks species-specific detail. Its likely educational/technical use is as a simple bird-shape icon or silhouette for identification, signage, or logo-style illustration, not as a diagnostic scientific diagram.

用误差反向传播法求到的梯度和数值微分的结果基本一致，但可以高速地进行处理。使用误差反向传播法计算梯度的gradient(self，x，t)方法会在下一章实现，不过考虑到神经网络的学习比较花时间，想节约学习时间的读者可以替换掉这里的numerical\_gradient(self，x， t)，抢先使用gradient(self， x， t)!

是计算损失函数值的方法。这个方法会基于predict()的结果和正确解标签，计算交叉熵误差。

剩下的numericalgradient(self，x，t)方法会计算各个参数的梯度。根据数值微分，计算各个参数相对于损失函数的梯度。另外，gradient(self，x，t)是下一章要实现的方法，该方法使用误差反向传播法高效地计算梯度。

numerical gradient(self，x，t)基于数值微分计算参数的梯度。下一章，我们会介绍一个高速计算梯度的方法，称为误差反向传播法。用误差反向传播法求到的梯度和数值微分的结果基本一致，但可以高速地进行处理。使用误差反向传播法计算梯度的gradient(self，x，t)方法会在下一章实现，不过考虑到神经网络的学习比较花时间，想节约学习时间的读者可以替换掉这里的numerical\_gradient(self，x， t)，抢先使用gradient(self， x， t)!

4.5.2 mini-batch的实现

神经网络的学习的实现使用的是前面介绍过的mini-batch学习。所谓mini-batch学习，就是从训练数据中随机选择一部分数据(称为mini-batch),再以这些mini-batch为对象，使用梯度法更新参数的过程。下面，我们就以TwoLayerNet类为对象，使用MNIST数据集进行学习(源代码在ch04/trainneuralnet.py中)。

---

## 第 140 页

这里，mini-batch的大小为100，需要每次从60000个训练数据中随机取出100个数据(图像数据和正确解标签数据)。然后，对这个包含100笔数据的mini-batch求梯度，使用随机梯度下降法(SGD)更新参数。这里，梯度法的更新次数(循环的次数)为10000。每更新一次，都对训练数据计算损失函数的值，并把该值添加到数组中。用图像来表示这个损失函数的值的推移，如图4-11所示。

图4-11 损失函数的推移：左图是10000次循环的推移，右图是1000次循环的推移

---

## 第 141 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 神经网络学习的最初目标是掌握泛化能力，因此，要评价神经网络的泛化能力，就必须使用不包含在训练数据中的数据。下面的代码在进行学习的过程中，会定期地对训练数据和测试数据记录识别精度。这里，每经过一个epoch，我们都会记录下训练数据和测试数据的识别精度。 epoch是一个单位。一个epoch表示学习中所有训练数据均被使用过一次时的更新次数。

[图像描述] part01_bf746acf3fd71f304286f9679c1d847dc59e3319c2712ef1ad987f618390772b.jpg

The image shows a solid black silhouette of a bird in profile, facing left, enclosed within a thin black square border on a white background. The bird has a rounded head, a long pointed beak, a bulky body, a tail extending diagonally down to the lower right, and two thin legs ending in splayed feet with visible claws. No text, labels, or OCR characters are present. The image functions as a simple bird icon, emblem, or clip-art-style silhouette; the species is not identifiable from the silhouette alone.

epoch是一个单位。一个epoch表示学习中所有训练数据均被使用过一次时的更新次数。比如，对于10000笔训练数据，用大小为100笔数据的mini-batch进行学习时，重复随机梯度下降法100次，所有的训练数据就都被“看过”了①。此时，100次就是一个epoch。

观察图4-11，可以发现随着学习的进行，损失函数的值在不断减小。这是学习正常进行的信号，表示神经网络的权重参数在逐渐拟合数据。也就是说，神经网络的确在学习！通过反复地向它浇灌(输入)数据，神经网络正在逐渐向最优参数靠近。

4.5.3 基于测试数据的评价

根据图4-11呈现的结果，我们确认了通过反复学习可以使损失函数的值逐渐减小这一事实。不过这个损失函数的值，严格地讲是“对训练数据的某个mini-batch的损失函数”的值。训练数据的损失函数值减小，虽说是神经网络的学习正常进行的一个信号，但光看这个结果还不能说明该神经网络在其他数据集上也一定能有同等程度的表现。

神经网络的学习中，必须确认是否能够正确识别训练数据以外的其他数据，即确认是否会发生过拟合。过拟合是指，虽然训练数据中的数字图像能被正确辨别，但是不在训练数据中的数字图像却无法被识别的现象。

神经网络学习的最初目标是掌握泛化能力，因此，要评价神经网络的泛化能力，就必须使用不包含在训练数据中的数据。下面的代码在进行学习的过程中，会定期地对训练数据和测试数据记录识别精度。这里，每经过一个epoch，我们都会记录下训练数据和测试数据的识别精度。

epoch是一个单位。一个epoch表示学习中所有训练数据均被使用过一次时的更新次数。比如，对于10000笔训练数据，用大小为100笔数据的mini-batch进行学习时，重复随机梯度下降法100次，所有的训练数据就都被“看过”了①。此时，100次就是一个epoch。

为了正确进行评价，我们来稍稍修改一下前面的代码。与前面的代码不同的地方，我们用粗体来表示。

①实际上，一般做法是事先将所有训练数据随机打乱，然后按指定的批次大小，按序生成mini-batch。这样每个mini-batch均有一个索引号，比如此例可以是0,1,2,…,99，然后用索引号可以遍历所有的mini-batch。遍历一次所有数据，就称为一个epoch。请注意，本节中的mini-batch每次都是随机选择的，所以不一定每个数据都会被看到。—译者注

---

## 第 142 页

在上面的例子中，每经过一个epoch，就对所有的训练数据和测试数据计算识别精度，并记录结果。之所以要计算每一个epoch的识别精度，是因为如果在for语句的循环中一直计算识别精度，会花费太多时间。并且，也没有必要那么频繁地记录识别精度(只要从大方向上大致把握识别精度的推移就可以了)。因此，我们才会每经过一个epoch就记录一次训练数据的识别精度。

---

## 第 143 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图4-12 训练数据和测试数据的识别精度的推移(横轴的单位是epoch)
Context: 把从上面的代码中得到的结果用图表示的话，如图4-12所示。 图4-12中，实线表示训练数据的识别精度，虚线表示测试数据的识别精度。

图4-12中，实线表示训练数据的识别精度，虚线表示测试数据的识别精度。如图所示，随着epoch的前进(学习的进行)，我们发现使用训练数据和测试数据评价的识别精度都提高了，并且，这两个识别精度基本上没有差异（两条线基本重叠在一起)。因此，可以说这次的学习中没有发生过拟合的现象。

把从上面的代码中得到的结果用图表示的话，如图4-12所示。



图4-12中，实线表示训练数据的识别精度，虚线表示测试数据的识别精度。如图所示，随着epoch的前进(学习的进行)，我们发现使用训练数据和测试数据评价的识别精度都提高了，并且，这两个识别精度基本上没有差异（两条线基本重叠在一起)。因此，可以说这次的学习中没有发生过拟合的现象。

4.6 小结

本章中，我们介绍了神经网络的学习。首先，为了能顺利进行神经网络的学习，我们导入了损失函数这个指标。以这个损失函数为基准，找出使它

---

## 第 144 页

的值达到最小的权重参数，就是神经网络学习的目标。为了找到尽可能小的损失函数值，我们介绍了使用函数斜率的梯度法。

本章所学的内容

● 机器学习中使用的数据集分为训练数据和测试数据。

● 神经网络用训练数据进行学习，并用测试数据评价学习到的模型的泛化能力。

● 神经网络的学习以损失函数为指标，更新权重参数，以使损失函数的值减小。

● 利用某个给定的微小值的差分求导数的过程，称为数值微分。

● 利用数值微分，可以计算权重参数的梯度。

● 数值微分虽然费时间，但是实现起来很简单。下一章中要实现的稍微复杂一些的误差反向传播法可以高速地计算梯度。

---

## 第 145 页

[Unsearchable PDF page 145]

---

## 第 146 页

第5章误差反向传播法

上一章中，我们介绍了神经网络的学习，并通过数值微分计算了神经网络的权重参数的梯度(严格来说，是损失函数关于权重参数的梯度)。数值微分虽然简单，也容易实现，但缺点是计算上比较费时间。本章我们将学习一个能够高效计算权重参数的梯度的方法误差反向传播法。

要正确理解误差反向传播法，我个人认为有两种方法：一种是基于数学式；另一种是基于计算图(computational graph)。前者是比较常见的方法，机器学习相关的图书中多数都是以数学式为中心展开论述的。因为这种方法严密且简洁，所以确实非常合理，但如果一上来就围绕数学式进行探讨，会忽略一些根本的东西，止步于式子的罗列。

因此，本章希望大家通过计算图，直观地理解误差反向传播法。然后，再结合实际的代码加深理解，相信大家一定会有种“原来如此！”的感觉。

此外，通过计算图来理解误差反向传播法这个想法，参考了AndrejKarpathy的博客4和他与Fei-Fei Li教授负责的斯坦福大学的深度学习课程CS231n [5]。

5.1 计算图

计算图将计算过程用图形表示出来。这里说的图形是数据结构图，通过多个节点和边表示(连接节点的直线称为“边”)。为了让大家熟悉计算图，

---

## 第 147 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-1 基于计算图求解的问题1的答案
Context: 计算图通过节点和箭头表示计算过程。节点用表示，中是计算的内容。将计算的中间结果写在箭头的上方，表示各个节点的计算结果从左向右传递。用计算图解问题1，求解过程如图5-1所示。 如图5-1所示，开始时，苹果的100日元流到“×2”节点，变成200日元，然后被传递给下一个节点。接着，这个200日元流向“×1.1”节点，变成220日元。

接着，这个200日元流向“×1.1”节点，变成220日元。因此，从这个计算图的结果可知，答案为220日元。

本节先用计算图解一些简单的问题。从这些简单的问题开始，逐步深入，最终抵达误差反向传播法。

5.1.1 用计算图求解

现在，我们尝试用计算图解简单的问题。下面我们要看的几个问题都是用心算就能解开的简单问题，这里的目的只是通过它们让大家熟悉计算图。掌握了计算图的使用方法之后，在后面即将看到的复杂计算中它将发挥巨大威力，所以本节请一定学会计算图的使用方法。

问题1：太郎在超市买了2个100日元一个的苹果，消费税是10%，请计算支付金额。

计算图通过节点和箭头表示计算过程。节点用表示，中是计算的内容。将计算的中间结果写在箭头的上方，表示各个节点的计算结果从左向右传递。用计算图解问题1，求解过程如图5-1所示。

用计算图解问题1，求解过程如图5-1所示。

图5-1 基于计算图求解的问题1的答案

如图5-1所示，开始时，苹果的100日元流到“×2”节点，变成200日元，然后被传递给下一个节点。接着，这个200日元流向“×1.1”节点，变成220日元。因此，从这个计算图的结果可知，答案为220日元。

虽然图5-1中把“×2”“×1.1”等作为一个运算整体用括起来了，不过只用表示乘法运算“×”也是可行的。此时，如图5-2所示，可以将“2”和“1.1”分别作为变量“苹果的个数”和“消费税”标在外面。

---

## 第 148 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-2 基于计算图求解的问题1的答案：“苹果的个数”和“消费税”作为变量标在外面再看下一题。
Context: 第5章 误差反向传播法 问题2：太郎在超市买了2个苹果、3个橘子。其中，苹果每个100日元，橘子每个150日元。消费税是10%，请计算支付金额。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-3 基于计算图求解的问题2的答案
Context: 同问题1，我们用计算图来解问题2，求解过程如图5-3所示。 这个问题中新增了加法节点“+”，用来合计苹果和橘子的金额。构建了计算图后，从左向右进行计算。就像电路中的电流流动一样，计算结果从左向右传递。到达最右边的计算结果后，计算过程就结束了。从图5-3中可知，问题2的答案为715日元。

图5-2 基于计算图求解的问题1的答案：“苹果的个数”和“消费税”作为变量标在外面再看下一题。

问题2：太郎在超市买了2个苹果、3个橘子。其中，苹果每个100日元，橘子每个150日元。消费税是10%，请计算支付金额。

同问题1，我们用计算图来解问题2，求解过程如图5-3所示。

图5-3 基于计算图求解的问题2的答案

这个问题中新增了加法节点“+”，用来合计苹果和橘子的金额。构建了计算图后，从左向右进行计算。就像电路中的电流流动一样，计算结果从左向右传递。到达最右边的计算结果后，计算过程就结束了。从图5-3中可知，问题2的答案为715日元。

---

## 第 149 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-4 买了2个苹果和其他很多东西的例子
Context: 我们用一个具体的例子来说明局部计算。比如，在超市买了2个苹果和其他很多东西。此时，可以画出如图5-4所示的计算图。 如图5-4所示，假设(经过复杂的计算)购买的其他很多东西总共花费

综上，用计算图解题的情况下，需要按如下流程进行。

1. 构建计算图。

2.在计算图上，从左向右进行计算。

这里的第2步“从左向右进行计算”是一种正方向上的传播，简称为正向传播(forward propagation)。正向传播是从计算图出发点到结束点的传播。既然有正向传播这个名称，当然也可以考虑反向(从图上看的话，就是从右向左)的传播。实际上，这种传播称为反向传播(backward propagation)。反向传播将在接下来的导数计算中发挥重要作用。

5.1.2 局部计算

计算图的特征是可以通过传递“局部计算”获得最终结果。“局部”这个词的意思是“与自己相关的某个小范围”。局部计算是指，无论全局发生了什么，都能只根据与自己相关的信息输出接下来的结果。

我们用一个具体的例子来说明局部计算。

我们用一个具体的例子来说明局部计算。比如，在超市买了2个苹果和其他很多东西。此时，可以画出如图5-4所示的计算图。

图5-4 买了2个苹果和其他很多东西的例子

如图5-4所示，假设(经过复杂的计算)购买的其他很多东西总共花费

---

## 第 150 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 综上，计算图可以集中精力于局部计算。无论全局的计算有多么复杂，各个步骤所要做的就是对象节点的局部计算。虽然局部计算非常简单，但是通过传递它的计算结果，可以获得全局的复杂计算的结果。 比如，组装汽车是一个复杂的工作，通常需要进行“流水线”作业。每个工人(机器)所承担的都是被简化了的工作，这个工作的成果会传递给下一个工人，直至汽车组装完成。

[图像描述] part01_1e48fb7ebd0ddf2e4d275c7c541e02c7edf7e3ab51dd9bc665fa9484d91cdc13.jpg

The image shows a solid black silhouette of a bird, likely a blackbird or crow-like species, standing in profile facing left inside a thin rectangular/square outline. The bird has a pointed beak, rounded head, full body, two thin legs with clawed feet overlapping the bottom border, and a long tail that extends past the right edge of the frame. There is no visible text, OCR, labels, or table. No field marks (color, eye ring, feather pattern) are visible, so the silhouette is not species-diagnostic. It may function as an icon, logo, or simplified bird-identification illustration, but the image itself provides no educational caption or technical annotation.

每个工人(机器)所承担的都是被简化了的工作，这个工作的成果会传递给下一个工人，直至汽车组装完成。计算图将复杂的计算分割成简单的局部计算，和流水线作业一样，将局部计算的结果传递给下一个节点。在将复杂的计算分解成简单的计算这一点上与汽车的组装有相似之处。

4000日元。这里的重点是，各个节点处的计算都是局部计算。这意味着，例如苹果和其他很多东西的求和运算 $( 4 0 0 0 + 2 0 0  4 2 0 0 )$ 并不关心4000这个数字是如何计算而来的，只要把两个数字相加就可以了。换言之，各个节点处只需进行与自己有关的计算(在这个例子中是对输入的两个数字进行加法运算)，不用考虑全局。

综上，计算图可以集中精力于局部计算。无论全局的计算有多么复杂，各个步骤所要做的就是对象节点的局部计算。虽然局部计算非常简单，但是通过传递它的计算结果，可以获得全局的复杂计算的结果。



比如，组装汽车是一个复杂的工作，通常需要进行“流水线”作业。

比如，组装汽车是一个复杂的工作，通常需要进行“流水线”作业。每个工人(机器)所承担的都是被简化了的工作，这个工作的成果会传递给下一个工人，直至汽车组装完成。计算图将复杂的计算分割成简单的局部计算，和流水线作业一样，将局部计算的结果传递给下一个节点。在将复杂的计算分解成简单的计算这一点上与汽车的组装有相似之处。

5.1.3 为何用计算图解题

前面我们用计算图解答了两个问题，那么计算图到底有什么优点呢？一个优点就在于前面所说的局部计算。无论全局是多么复杂的计算，都可以通过局部计算使各个节点致力于简单的计算，从而简化问题。

无论全局是多么复杂的计算，都可以通过局部计算使各个节点致力于简单的计算，从而简化问题。另一个优点是，利用计算图可以将中间的计算结果全部保存起来(比如，计算进行到2个苹果时的金额是200日元、加上消费税之前的金额650日元等)。但是只有这些理由可能还无法令人信服。实际上，使用计算图最大的原因是，可以通过反向传播高效计算导数。

在介绍计算图的反向传播时，我们再来思考一下问题1。问题1中，我们计算了购买2个苹果时加上消费税最终需要支付的金额。这里，假设我们想知道苹果价格的上涨会在多大程度上影响最终的支付金额，即求“支付金额关于苹果的价格的导数”。设苹果的价格为x，支付金额为L，则相当于求$\frac { \partial L } { \partial x }$ 。

设苹果的价格为x，支付金额为L，则相当于求$\frac { \partial L } { \partial x }$ 。这个导数的值表示当苹果的价格稍微上涨时，支付金额会增加多少。

---

## 第 151 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-5 基于反向传播的导数的传递
Context: 如前所述，“支付金额关于苹果的价格的导数”的值可以通过计算图的反向传播求出来。先来看一下结果，如图5-5所示，可以通过计算图的反向传播求导数(关于如何进行反向传播，接下来马上会介绍)。 如图5-5所示，反向传播使用与正方向相反的箭头(粗线)表示。反向传播传递“局部导数”，将导数的值写在箭头的下方。

反向传播传递“局部导数”，将导数的值写在箭头的下方。在这个例子中，反向传播从右向左传递导数的值(1→1.1→2.2)。从这个结果中可知，“支付金额关于苹果的价格的导数”的值是2.2。这意味着，如果苹果的价格上涨1日元，最终的支付金额会增加2.2日元(严格地讲，如果苹果的价格增加某个微小值，则最终的支付金额将增加那个微小值的2.2倍)。

如前所述，“支付金额关于苹果的价格的导数”的值可以通过计算图的反向传播求出来。先来看一下结果，如图5-5所示，可以通过计算图的反向传播求导数(关于如何进行反向传播，接下来马上会介绍)。

图5-5 基于反向传播的导数的传递

如图5-5所示，反向传播使用与正方向相反的箭头(粗线)表示。反向传播传递“局部导数”，将导数的值写在箭头的下方。在这个例子中，反向传播从右向左传递导数的值(1→1.1→2.2)。从这个结果中可知，“支付金额关于苹果的价格的导数”的值是2.2。这意味着，如果苹果的价格上涨1日元，最终的支付金额会增加2.2日元(严格地讲，如果苹果的价格增加某个微小值，则最终的支付金额将增加那个微小值的2.2倍)。

2日元(严格地讲，如果苹果的价格增加某个微小值，则最终的支付金额将增加那个微小值的2.2倍)。

这里只求了关于苹果的价格的导数，不过“支付金额关于消费税的导数”“支付金额关于苹果的个数的导数”等也都可以用同样的方式算出来。并且，计算中途求得的导数的结果(中间传递的导数)可以被共享，从而可以高效地计算多个导数。综上，计算图的优点是，可以通过正向传播和反向传播高效地计算各个变量的导数值。

5.2 链式法则

前面介绍的计算图的正向传播将计算结果正向(从左到右)传递，其计算过程是我们日常接触的计算过程，所以感觉上可能比较自然。而反向传播

---

## 第 152 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { z = t ^ { 2 } } \\
 { t = x + y } \end{array}\tag{5.1}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-6计算图的反向传播：沿着与正方向相反的方向，乘上局部导数
Context: 话不多说，让我们先来看一个使用计算图的反向传播的例子。假设存在$y = f ( x )$ 的计算，这个计算的反向传播如图5-6所示。 如图所示，反向传播的计算顺序是，将信号E乘以节点的局部导数$\textstyle ( { \frac { \partial y } { \partial x } } )$ ，然后将结果传递给下一个节点。

这里所说的局部导数是指正向传播中 $y = f ( x )$ 的导数，也就是y关于x的导数 $\textstyle ( { \frac { \partial y } { \partial x } } )$ 。比如，假设 $y = f ( x ) = x ^ { 2 }$ 则局部导数为 $\begin{array} { r } { \frac { \partial y } { \partial x } = 2 x } \end{array}$ 。把这个局部导数乘以上游传过来的值(本例中为E)，然后传递给前面的节点。

将局部导数向正方向的反方向(从右到左)传递，一开始可能会让人感到困惑。传递这个局部导数的原理，是基于链式法则(chainrule)的。本节将介绍链式法则，并阐明它是如何对应计算图上的反向传播的。

5.2.1 计算图的反向传播

话不多说，让我们先来看一个使用计算图的反向传播的例子。假设存在$y = f ( x )$ 的计算，这个计算的反向传播如图5-6所示。

图5-6计算图的反向传播：沿着与正方向相反的方向，乘上局部导数

如图所示，反向传播的计算顺序是，将信号E乘以节点的局部导数$\textstyle ( { \frac { \partial y } { \partial x } } )$ ，然后将结果传递给下一个节点。

这里所说的局部导数是指正向传播中 $y = f ( x )$ 的导数，也就是y关于x的导数 $\textstyle ( { \frac { \partial y } { \partial x } } )$ 。比如，假设 $y = f ( x ) = x ^ { 2 }$ 则局部导数为 $\begin{array} { r } { \frac { \partial y } { \partial x } = 2 x } \end{array}$ 。把这个局部导数乘以上游传过来的值(本例中为E)，然后传递给前面的节点。

这就是反向传播的计算顺序。通过这样的计算，可以高效地求出导数的值，这是反向传播的要点。那么这是如何实现的呢？我们可以从链式法则的原理进行解释。下面我们就来介绍链式法则。

5.2.2 什么是链式法则

介绍链式法则时，我们需要先从复合函数说起。复合函数是由多个函数构成的函数。比如， $z = ( x + y ) ^ { 2 }$ 是由式(5.

复合函数是由多个函数构成的函数。比如， $z = ( x + y ) ^ { 2 }$ 是由式(5.1)所示的两个式子构成的。

$$
\begin{array} { c } { z = t ^ { 2 } } \\
 { t = x + y } \end{array}\tag{5.1}
$$

---

## 第 153 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial z } { \partial x } } = { \frac { \partial z } { \partial t } } { \frac { \partial t } { \partial x } } = 2 t \cdot 1 = 2 ( x + y )\tag{5.4}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial z } { \partial x } = \frac { \partial z } { \partial t } \frac { \partial t } { \partial x }
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial t } } = 2 t } } \\
 { { \displaystyle { \frac { \partial t } { \partial x } } = 1 } } \end{array}\tag{5.3}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial z } { \partial x } = \frac { \partial z } { \partial t } \frac { \partial t } { \partial x }\tag{5.2}
$$

链式法则是关于复合函数的导数的性质，定义如下。

如果某个函数由复合函数表示，则该复合函数的导数可以用构成复合函数的各个函数的导数的乘积表示。

这就是链式法则的原理，乍一看可能比较难理解，但实际上它是一个非常简单的性质。以式(5.1)为例， $\textstyle { \frac { \partial z } { \partial x } } ( z$ 关于x的导数)可以用 $\frac { \partial z } { \partial t } ( z$ 关于t的导数)和 $\textstyle { \frac { \partial t } { \partial x } }$ (t关于x的导数)的乘积表示。用数学式表示的话，可以写成式(5.2)。

$$
\frac { \partial z } { \partial x } = \frac { \partial z } { \partial t } \frac { \partial t } { \partial x }\tag{5.2}
$$

式(5.2)中的∂t正好可以像下面这样“互相抵消”，所以记起来很简单。

2}
$$

式(5.2)中的∂t正好可以像下面这样“互相抵消”，所以记起来很简单。

$$
\frac { \partial z } { \partial x } = \frac { \partial z } { \partial t } \frac { \partial t } { \partial x }
$$

现在我们使用链式法则，试着求式(5.2)的导数 $\frac { \partial z } { \partial x }$ 。为此，我们要先求式(5.1)中的局部导数(偏导数)。

$$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial t } } = 2 t } } \\
 { { \displaystyle { \frac { \partial t } { \partial x } } = 1 } } \end{array}\tag{5.3}
$$

如式(5.3)所示， $\frac { \partial { z } } { \partial { t } }$ 等于2t， $\textstyle { \frac { \partial t } { \partial x } }$ 等于1。这是基于导数公式的解析解。

这是基于导数公式的解析解。然后，最后要计算的 $\frac { \partial z } { \partial x }$ 可由式(5.3)求得的导数的乘积计算出来。

$$
{ \frac { \partial z } { \partial x } } = { \frac { \partial z } { \partial t } } { \frac { \partial t } { \partial x } } = 2 t \cdot 1 = 2 ( x + y )\tag{5.4}
$$

---

## 第 154 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-7 式(5.4)的计算图：沿着与正方向相反的方向，乘上局部导数后传递
Context: 现在我们尝试将式(5.4)的链式法则的计算用计算图表示出来。如果用$" \ast * 2 "$ 节点表示平方运算的话，则计算图如图5-7所示。 如图所示，计算图的反向传播从右到左传播信号。

如图所示，计算图的反向传播从右到左传播信号。反向传播的计算顺序是，先将节点的输入信号乘以节点的局部导数(偏导数)，然后再传递给下一个节点。比如，反向传播时，“\*\*2”节点的输入是 $\frac { \partial z } { \partial x }$ ，将其乘以局部导数 $\frac { \partial { z } } { \partial { t } }$ (因为正向传播时输入是t、输出是z，所以这个节点的局部导数是 $\frac { \partial z } { \partial t } )$ ，然后传递给下一个节点。

另外，图5-7中反向传播最开始的信号 $\frac { \partial { z } } { \partial { z } }$ 在前面的数学式中没有出现，这是因为 $\begin{array} { r } { \frac { \partial z } { \partial z } = 1 } \end{array}

5.2.3 链式法则和计算图

现在我们尝试将式(5.4)的链式法则的计算用计算图表示出来。如果用$" \ast * 2 "$ 节点表示平方运算的话，则计算图如图5-7所示。

图5-7 式(5.4)的计算图：沿着与正方向相反的方向，乘上局部导数后传递

如图所示，计算图的反向传播从右到左传播信号。反向传播的计算顺序是，先将节点的输入信号乘以节点的局部导数(偏导数)，然后再传递给下一个节点。比如，反向传播时，“\*\*2”节点的输入是 $\frac { \partial z } { \partial x }$ ，将其乘以局部导数 $\frac { \partial { z } } { \partial { t } }$ (因为正向传播时输入是t、输出是z，所以这个节点的局部导数是 $\frac { \partial z } { \partial t } )$ ，然后传递给下一个节点。

另外，图5-7中反向传播最开始的信号 $\frac { \partial { z } } { \partial { z } }$ 在前面的数学式中没有出现，这是因为 $\begin{array} { r } { \frac { \partial z } { \partial z } = 1 } \end{array}$ ，所以在刚才的式子中被省略了。

图5-7中需要注意的是最左边的反向传播的结果。根据链式法则，$\begin{array} { r } { \frac { \partial z } { \partial z } \frac { \partial z } { \partial t } \frac { \partial t } { \partial x } = \frac { \partial z } { \partial t } \frac { \partial t } { \partial x } = \frac { \partial z } { \partial x } } \end{array}$ 成立，对应“z关于x的导数”。也就是说，反向传播是基于链式法则的。

把式(5.3)的结果代入到图5-7中，结果如图5-8所示， $\frac { \partial z } { \partial x }$ 的结果为$2 ( x + y )$ 0

---

## 第 155 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-8 根据计算图的反向传播的结果， $\scriptstyle { \frac { \partial z } { \partial x } }$ 等于 ${ \bf 2 } ( { \bf x } + { \bf y } )$
Context: 129 5.3 反向传播

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial x } } = 1 } } \\
 { { \displaystyle { \frac { \partial z } { \partial y } } = 1 } } \end{array}\tag{5.5}
$$

图5-8 根据计算图的反向传播的结果， $\scriptstyle { \frac { \partial z } { \partial x } }$ 等于 ${ \bf 2 } ( { \bf x } + { \bf y } )$

5.3 反向传播

上一节介绍了计算图的反向传播是基于链式法则成立的。本节将以“+”和“×”等运算为例，介绍反向传播的结构。

5.3.1 加法节点的反向传播

首先来考虑加法节点的反向传播。这里以 $z = x + y$ 为对象，观察它的反向传播。 $z = x + y$ 的导数可由下式(解析性地)计算出来。

$$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial x } } = 1 } } \\
 { { \displaystyle { \frac { \partial z } { \partial y } } = 1 } } \end{array}\tag{5.5}
$$

如式(5.

5}
$$

如式(5.5)所示， $\frac { \partial z } { \partial x }$ 和 $\frac { \partial z } { \partial y }$ 同时都等于1。因此，用计算图表示的话，如图5-9所示。

在图5-9中，反向传播将从上游传过来的导数(本例中是 $\frac { \partial L } { \partial z } )$ 乘以1，然后传向下游。也就是说，因为加法节点的反向传播只乘以1，所以输入的值会原封不动地流向下一个节点。

---

## 第 156 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-9加法节点的反向传播：左图是正向传播，右图是反向传播。如右图的反向传播所示， 加法节点的反向传播将上游的值原封不动地输出到下游
Context: 第5章 误差反向传播法 另外，本例中把从上游传过来的导数的值设为 $\frac { \partial L } { \partial z }$ 。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-10 加法节点存在于某个最后输出的计算的一部分中。反向传播时，从最右边的输出出发，局部导数从节点向节点反方向传播
Context: 另外，本例中把从上游传过来的导数的值设为 $\frac { \partial L } { \partial z }$ 。这是因为，如图5-10所示，我们假定了一个最终输出值为L的大型计算图。

这是因为，如图5-10所示，我们假定了一个最终输出值为L的大型计算图。 $z = x + y$ 的计算位于这个大型计算图的某个地方，从上游会传来 $\frac { \partial L } { \partial z }$ 的值，并向下游传递 $\frac { \partial L } { \partial x }$ 和$\frac { \partial L } { \partial y }$ 5.3 反向传播

这是因为，如图5-10所示，我们假定了一个最终输出值为L的大型计算图。 $z = x + y$ 的计算位于这个大型计算图的某个地方，从上游会传来 $\frac { \partial L } { \partial z }$ 的值，并向下游传递 $\frac { \partial L } { \partial x }$ 和$\frac { \partial L } { \partial y }$

图5-9加法节点的反向传播：左图是正向传播，右图是反向传播。如右图的反向传播所示， 加法节点的反向传播将上游的值原封不动地输出到下游

另外，本例中把从上游传过来的导数的值设为 $\frac { \partial L } { \partial z }$ 。这是因为，如图5-10所示，我们假定了一个最终输出值为L的大型计算图。 $z = x + y$ 的计算位于这个大型计算图的某个地方，从上游会传来 $\frac { \partial L } { \partial z }$ 的值，并向下游传递 $\frac { \partial L } { \partial x }$ 和$\frac { \partial L } { \partial y }$

图5-10 加法节点存在于某个最后输出的计算的一部分中。反向传播时，从最右边的输出出发，局部导数从节点向节点反方向传播

---

## 第 157 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial x } } = y } } \\
 { { \displaystyle { \frac { \partial z } { \partial y } } = x } } \end{array}\tag{5.6}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-11 加法节点的反向传播的具体例子
Context: 现在来看一个加法的反向传播的具体例子。假设有 $\ " 1 0 + 5 = 1 5 \ "$ 这一计算，反向传播时，从上游会传来值1.3。用计算图表示的话，如图5-11所示。 因为加法节点的反向传播只是将输入信号输出到下一个节点，所以如图5-11所示，反向传播将1.3向下一个节点传递。

现在来看一个加法的反向传播的具体例子。假设有 $\ " 1 0 + 5 = 1 5 \ "$ 这一计算，反向传播时，从上游会传来值1.3。用计算图表示的话，如图5-11所示。

图5-11 加法节点的反向传播的具体例子

因为加法节点的反向传播只是将输入信号输出到下一个节点，所以如图5-11所示，反向传播将1.3向下一个节点传递。

5.3.2 乘法节点的反向传播

接下来，我们看一下乘法节点的反向传播。这里我们考虑 $z = x y$ 。这个式子的导数用式(5.6)表示。

$$
\begin{array} { l } { { \displaystyle { \frac { \partial z } { \partial x } } = y } } \\
 { { \displaystyle { \frac { \partial z } { \partial y } } = x } } \end{array}\tag{5.6}
$$

根据式(5.6)，可以像图5-12那样画计算图。

6}
$$

根据式(5.6)，可以像图5-12那样画计算图。

乘法的反向传播会将上游的值乘以正向传播时的输入信号的“翻转值”后传递给下游。翻转值表示一种翻转关系，如图5-12所示，正向传播时信号是x的话，反向传播时则是 $y$ ；正向传播时信号是 $y$ 的话，反向传播时则是 $x _ { \mathrm { ~ o ~ } }$

现在我们来看一个具体的例子。比如，假设有 ${ } ^ {  } 1 0 \times 5 = 5 0 { } ^ { \ ' }$ 这一计算，反向传播时，从上游会传来值1.3。用计算图表示的话，如图5-13所示。

---

## 第 158 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-13 乘法节点的反向传播的具体例子
Context: 因为乘法的反向传播会乘以输入信号的翻转值，所以各自可按 $1 . 3 \times 5 =$ $6 . 5 , \ 1 . 3 \times 1 0 = 1 3$ 计算。另外，加法的反向传播只是将上游的值传给下游，并不需要正向传播的输入信号。但是，乘法的反向传播需要正向传播时的输入信号值。因此，实现乘法节点的反向传播时，要保存正向传播的输入信号。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-12 乘法的反向传播：左图是正向传播，右图是反向传播
Context: 第5章 误差反向传播法

图5-12 乘法的反向传播：左图是正向传播，右图是反向传播

图5-13 乘法节点的反向传播的具体例子

因为乘法的反向传播会乘以输入信号的翻转值，所以各自可按 $1 . 3 \times 5 =$ $6 . 5 , \ 1 .

3 \times 5 =$ $6 . 5 , \ 1 . 3 \times 1 0 = 1 3$ 计算。另外，加法的反向传播只是将上游的值传给下游，并不需要正向传播的输入信号。但是，乘法的反向传播需要正向传播时的输入信号值。因此，实现乘法节点的反向传播时，要保存正向传播的输入信号。

5.3.3 苹果的例子

再来思考一下本章最开始举的购买苹果的例子(2个苹果和消费税)。这里要解的问题是苹果的价格、苹果的个数、消费税这3个变量各自如何影响最终支付的金额。这个问题相当于求“支付金额关于苹果的价格的导数”“支付金额关于苹果的个数的导数”“支付金额关于消费税的导数”。用计算图的反向传播来解的话，求解过程如图5-14所示。

---

## 第 159 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-15购买苹果和橘子的反向传播的例子：在方块中填入数字，完成反向传播
Context: 最后作为练习，请大家来试着解一下“购买苹果和橘子”的反向传播。在图5-15中的方块中填入数字，求各个变量的导数(答案在若于页后)。 134

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-14 购买苹果的反向传播的例子
Context: 如前所述，乘法节点的反向传播会将输入信号翻转后传给下游。从图5-14的结果可知，苹果的价格的导数是2.2，苹果的个数的导数是110，消费税的导数是200。这可以解释为，如果消费税和苹果的价格增加相同的值，则消费税将对最终价格产生200倍大小的影响，苹果的价格将产生2.2倍大小的影响。

2倍大小的影响。不过，因为这个例子中消费税和苹果的价格的量纲不同，所以才形成了这样的结果(消费税的1是100%，苹果的价格的1是1日元)。

图5-14 购买苹果的反向传播的例子

如前所述，乘法节点的反向传播会将输入信号翻转后传给下游。从图5-14的结果可知，苹果的价格的导数是2.2，苹果的个数的导数是110，消费税的导数是200。这可以解释为，如果消费税和苹果的价格增加相同的值，则消费税将对最终价格产生200倍大小的影响，苹果的价格将产生2.2倍大小的影响。不过，因为这个例子中消费税和苹果的价格的量纲不同，所以才形成了这样的结果(消费税的1是100%，苹果的价格的1是1日元)。

最后作为练习，请大家来试着解一下“购买苹果和橘子”的反向传播。在图5-15中的方块中填入数字，求各个变量的导数(答案在若于页后)。

在图5-15中的方块中填入数字，求各个变量的导数(答案在若于页后)。

图5-15购买苹果和橘子的反向传播的例子：在方块中填入数字，完成反向传播

---

## 第 160 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 本节将用Python实现前面的购买苹果的例子。这里，我们把要实现的计算图的乘法节点称为“乘法层”(MulLayer)，加法节点称为“加法层”(AddLayer)。 下一节，我们将把构建神经网络的“层”实现为一个类。这里所说的“层”是神经网络中功能的单位。比如，负责sigmoid函数的Sigmoid、负责矩阵乘积的Affine等，都以层为单位进行实现。因此，这里也以层为单位来实现乘法节点和加法节点。

[图像描述] part01_4c00bda41da10d5ad76be63ba642586bb364c72c55c1931a7995c1980b52c92c.jpg

A black-and-white silhouette of a bird facing left, standing on a horizontal line within a partial rectangular border. The bird has a rounded head and a long, slender bill curving downward, a plump body, two thin legs with long splayed toes, and a long tail extending to the lower right, crossing the border. No visible text, labels, or logos. The image is a shape-only profile, useful for bird identification by silhouette: the curved beak suggests a nectar-feeding species such as a sunbird, while the body and tail proportions help distinguish it from other perching birds. Educational use: illustrating avian morphology, posture, and field-mark identification without color or plumage details.

5.4 简单层的实现

本节将用Python实现前面的购买苹果的例子。这里，我们把要实现的计算图的乘法节点称为“乘法层”(MulLayer)，加法节点称为“加法层”(AddLayer)。



下一节，我们将把构建神经网络的“层”实现为一个类。这里所说的“层”是神经网络中功能的单位。比如，负责sigmoid函数的Sigmoid、负责矩阵乘积的Affine等，都以层为单位进行实现。因此，这里也以层为单位来实现乘法节点和加法节点。

5.4.1 乘法层的实现

层的实现中有两个共通的方法(接口)forward()和backward()。forward()对应正向传播，backward()对应反向传播。

现在来实现乘法层。乘法层作为MulLayer类，其实现过程如下所示(源代码在ch05/layer\_naive.py 中)。

---

## 第 161 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-16 购买2个苹果
Context: 上面就是MulLayer的实现。现在我们使用MulLayer实现前面的购买苹果的例子(2个苹果和消费税)。上一节中我们使用计算图的正向传播和反向传播，像图5-16这样进行了计算。 使用这个乘法层的话，图5-16的正向传播可以像下面这样实现(源代码在 ch05/buy\_apple. py 中)。

init\_\_()中会初始化实例变量×和y，它们用于保存正向传播时的输入值。forward()接收×和y两个参数，将它们相乘后输出。backward()将从上游传来的导数(dout)乘以正向传播的翻转值，然后传给下游。

上面就是MulLayer的实现。现在我们使用MulLayer实现前面的购买苹果的例子(2个苹果和消费税)。上一节中我们使用计算图的正向传播和反向传播，像图5-16这样进行了计算。

图5-16 购买2个苹果

使用这个乘法层的话，图5-16的正向传播可以像下面这样实现(源代码在 ch05/buy\_apple. py 中)。



此外，关于各个变量的导数可由backward()求出。

---

## 第 162 页

这里，调用backward()的顺序与调用forward()的顺序相反。此外，要注意backward()的参数中需要输入“关于正向传播时的输出变量的导数”。比如，mul\_apple\_layer乘法层在正向传播时会输出apple\_price，在反向传播时，则会将apple\_price的导数dapple\_price设为参数。另外，这个程序的运行结果和图5-16是一致的。

5.4.2 加法层的实现

接下来，我们实现加法节点的加法层，如下所示。



加法层不需要特意进行初始化，所以\_\_init\_\_()中什么也不运行(pass语句表示“什么也不运行”)。加法层的forward()接收×和y两个参数，将它们相加后输出。backward()将上游传来的导数(dout)原封不动地传递给下游。

现在，我们使用加法层和乘法层，实现图5-17所示的购买2个苹果和3个橘子的例子。

---

## 第 163 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-17 购买2个苹果和3个橘子
Context: 137 用Python实现图5-17的计算图的过程如下所示(源代码在ch05/buy\_apple\_orange.py中)。

图5-17 购买2个苹果和3个橘子

用Python实现图5-17的计算图的过程如下所示(源代码在ch05/buy\_apple\_orange.py中)。

---

## 第 164 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = { \left\{ \begin{array} { l l } { x } & { ( x > 0 ) } \\
 { 0 } & { ( x \leqslant 0 ) } \end{array} \right. }\tag{5.7}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial y } { \partial x } = \left\{ 1 \quad ( x > 0 ) \right.\tag{5.8}
$$

这个实现稍微有一点长，但是每一条命令都很简单。首先，生成必要的层，以合适的顺序调用正向传播的forward()方法。然后，用与正向传播相反的顺序调用反向传播的backward()方法，就可以求出想要的导数。

综上，计算图中层的实现(这里是加法层和乘法层)非常简单，使用这些层可以进行复杂的导数计算。下面，我们来实现神经网络中使用的层。

5.5 激活函数层的实现

现在，我们将计算图的思路应用到神经网络中。这里，我们把构成神经网络的层实现为一个类。先来实现激活函数的ReLU层和Sigmoid层。

5.5.1 ReLU层

激活函数ReLU(Rectified Linear Unit)由下式(5.7)表示。

5.5.1 ReLU层

激活函数ReLU(Rectified Linear Unit)由下式(5.7)表示。

$$
y = { \left\{ \begin{array} { l l } { x } & { ( x > 0 ) } \\
 { 0 } & { ( x \leqslant 0 ) } \end{array} \right.

}\tag{5.7}
$$

通过式(5.7)，可以求出y关于x的导数，如式(5.8)所示。

$$
\frac { \partial y } { \partial x } = \left\{ 1 \quad ( x > 0 ) \right.\tag{5.8}
$$

在式(5.8)中，如果正向传播时的输入x大于0，则反向传播会将上游的值原封不动地传给下游。反过来，如果正向传播时的x小于等于0，则反向传播中传给下游的信号将停在此处。用计算图表示的话，如图5-18所示。

现在我们来实现ReLU层。在神经网络的层的实现中，一般假定forward()和backward()的参数是NumPy数组。另外，实现ReLU层的源代码在common/layers.py中。

---

## 第 165 页

Relu类有实例变量mask。这个变量mask是由True/False构成的NumPy数组，它会把正向传播时的输入×的元素中小于等于0的地方保存为True，其他地方(大于0的元素)保存为False。如下例所示，mask变量保存了由True/False构成的NumPy数组。

---

## 第 166 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = { \frac { 1 } { 1 + \exp ( - x ) } }\tag{5.9}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 如图5-18所示，如果正向传播时的输入值小于等于0，则反向传播的值为 $0 _ { \circ }$ 因此，反向传播中会使用正向传播时保存的mask，将从上游传来的dout的mask中的元素为True的地方设为 $0 _ { \circ }$ ReLU层的作用就像电路中的开关一样。正向传播时，有电流通过的话，就将开关设为ON；没有电流通过的话，就将开关设为OFF。反向传播时，开关为ON的话，电流会直接通过；开关为OFF的话，则不会有电流通过。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-19 sigmoid层的计算图(仅正向传播)
Context: 用计算图表示式(5.9)的话，则如图5-19所示。 图5-19中，除了“×”和“+”节点外，还出现了新的“exp”和“/”节点。“exp”节点会进行 $y = \exp ( x )$ 的计算，“/”节点会进行 $\textstyle y = { \frac { 1 } { x } }$ 的计算。

[图像描述] part01_249f9a88a729bb208a10b3de6f613f9b4c34bb2d33277aeb897429e22e00f901.jpg

Black bird silhouette centered within a thin square outline. The bird faces left, with a pointed beak, rounded head/body, two thin legs with visible toes, and a long tail extending to the lower right. The head/beak and tail appear to overlap or extend slightly beyond the square border; the feet rest near the bottom edge. No visible text, labels, numbers, or OCR content. The image functions as a high-contrast icon or illustration; the species is not identifiable from the silhouette alone.

如图5-18所示，如果正向传播时的输入值小于等于0，则反向传播的值为 $0 _ { \circ }$ 因此，反向传播中会使用正向传播时保存的mask，将从上游传来的dout的mask中的元素为True的地方设为 $0 _ { \circ }$



ReLU层的作用就像电路中的开关一样。正向传播时，有电流通过的话，就将开关设为ON；没有电流通过的话，就将开关设为OFF。反向传播时，开关为ON的话，电流会直接通过；开关为OFF的话，则不会有电流通过。

5.5.2 Sigmoid层

接下来，我们来实现sigmoid函数。sigmoid函数由式(5.9)表示。

$$
y = { \frac { 1 } { 1 + \exp ( - x ) } }\tag{5.9}
$$

用计算图表示式(5.9)的话，则如图5-19所示。

9}
$$

用计算图表示式(5.9)的话，则如图5-19所示。

图5-19 sigmoid层的计算图(仅正向传播)

图5-19中，除了“×”和“+”节点外，还出现了新的“exp”和“/”节点。“exp”节点会进行 $y = \exp ( x )$ 的计算，“/”节点会进行 $\textstyle y = { \frac { 1 } { x } }$ 的计算。

如图5-19所示，式(5.9)的计算由局部计算的传播构成。下面我们就来进行图5-19的计算图的反向传播。这里，作为总结，我们来依次看一下反向传播的流程。

---

## 第 167 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 步骤3
Context: “+”节点将上游的值原封不动地传给下游。计算图如下所示。 “exp”节点表示 $y = \exp ( x )$ ，它的导数由下式表示。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 步骤2
Context: 根据式(5.10)，反向传播时，会将上游的值乘以 $- y ^ { 2 }$ (正向传播的输出的平方乘以-1后的值)后，再传给下游。计算图如下所示。 “+”节点将上游的值原封不动地传给下游。计算图如下所示。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial y } { \partial x } } = \exp ( x )\tag{5.11}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \displaystyle { \frac { \partial y } { \partial x } } = - \displaystyle { \frac { 1 } { x ^ { 2 } } } } \\
 { = - y ^ { 2 } } \end{array}\tag{5.10}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 计算图中，上游的值乘以正向传播时的输出（这个例子中是 $\exp ( - x ) )$ 后，再传给下游。 142

[图像描述] part01_da265b270c46c5e9c534363dcb1ed6e4f323f66744fb9e304d9746d8328629de.jpg

The image is a computational graph illustrating forward evaluation and backward differentiation (backpropagation) for an expression that appears to be the sigmoid function, \(y = 1/(1+\exp(-x))\). Thin black arrows run left to right through circular operator nodes labeled **×**, **exp**, **+**, and **/**. Visible forward labels are **x**, **−x**, **exp(−x)**, **1+exp(−x)**, and **y**; constant inputs **−1** and **1** enter the **×** and **+** nodes from below.

Thick gray arrows run right to left for the backward pass, carrying gradients. The far-right label is **∂L/∂y**. Between **/** and **+**, and between **+** and **exp**, the backward label is **−∂L/∂y y²**. Between **exp** and **×**, it is **−∂L/∂y y² exp(−x)**. The diagram teaches how local derivatives combine in reverse-mode automatic differentiation.

步骤1

$" / "$ 节点表示 $\textstyle y = { \frac { 1 } { x } }$ ，它的导数可以解析性地表示为下式。

$$
\begin{array} { r } { \displaystyle { \frac { \partial y } { \partial x } } = - \displaystyle { \frac { 1 } { x ^ { 2 } } } } \\
 { = - y ^ { 2 } } \end{array}\tag{5.10}
$$

根据式(5.10)，反向传播时，会将上游的值乘以 $- y ^ { 2 }$ (正向传播的输出的平方乘以-1后的值)后，再传给下游。计算图如下所示。

步骤2

“+”节点将上游的值原封不动地传给下游。计算图如下所示。

步骤3

“exp”节点表示 $y = \exp ( x )$ ，它的导数由下式表示。

$$
{ \frac { \partial y } { \partial x } } = \exp ( x )\tag{5.

$$
{ \frac { \partial y } { \partial x } } = \exp ( x )\tag{5.11}
$$

计算图中，上游的值乘以正向传播时的输出（这个例子中是 $\exp ( - x ) )$ 后，再传给下游。

---

## 第 168 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-21 Sigmoid层的计算图(简洁版)
Context: 根据上述内容，图5-20的计算图可以进行Sigmoid层的反向传播。从图5-20的结果可知，反向传播的输出为 $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ ，这个值会传播给下游的节点。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-20 Sigmoid层的计算图
Context: “×”节点将正向传播时的值翻转后做乘法运算。因此，这里要乘以-1。 根据上述内容，图5-20的计算图可以进行Sigmoid层的反向传播。从图5-20的结果可知，反向传播的输出为 $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ ，这个值会传播给下游的节点。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { \displaystyle \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) = \frac { \partial L } { \partial y } \frac { 1 } { ( 1 + \exp ( - x ) ) ^ { 2 } } \exp ( - x ) } \\
 { \displaystyle = \frac { \partial L } { \partial y } \frac { 1 } { 1 + \exp ( - x ) } \frac { \exp ( - x ) } { 1 + \exp ( - x ) } } \\
 { \displaystyle = \frac { \partial L } { \partial y } y ( 1 - y ) } \end{array}\tag{5.12}
$$

这里要注意， $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ 这个值只根据正向传播时的输入x和输出y就可以算出来。因此，图5-20的计算图可以画成图5-21的集约化的“sigmoid”节点。 图5-20的计算图和简洁版的图5-21的计算图的计算结果是相同的，但是，简洁版的计算图可以省略反向传播中的计算过程，因此计算效率更高。此外，通过对节点进行集约化，可以不用在意Sigmoid层中琐碎的细节，而只需要专注它的输入和输出，这一点也很重要。

这里要注意， $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ 这个值只根据正向传播时的输入x和输出y就可以算出来。因此，图5-20的计算图可以画成图5-21的集约化的“sigmoid”节点。

步骤4

“×”节点将正向传播时的值翻转后做乘法运算。因此，这里要乘以-1。

图5-20 Sigmoid层的计算图

根据上述内容，图5-20的计算图可以进行Sigmoid层的反向传播。从图5-20的结果可知，反向传播的输出为 $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ ，这个值会传播给下游的节点。这里要注意， $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ 这个值只根据正向传播时的输入x和输出y就可以算出来。因此，图5-20的计算图可以画成图5-21的集约化的“sigmoid”节点。

因此，图5-20的计算图可以画成图5-21的集约化的“sigmoid”节点。

图5-21 Sigmoid层的计算图(简洁版)

图5-20的计算图和简洁版的图5-21的计算图的计算结果是相同的，但是，简洁版的计算图可以省略反向传播中的计算过程，因此计算效率更高。此外，通过对节点进行集约化，可以不用在意Sigmoid层中琐碎的细节，而只需要专注它的输入和输出，这一点也很重要。

另外， $\begin{array} { r } { \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) } \end{array}$ 可以进一步整理如下。

$$
\begin{array} { c } { \displaystyle \frac { \partial L } { \partial y } y ^ { 2 } \exp ( - x ) = \frac { \partial L } { \partial y } \frac { 1 } { ( 1 + \exp ( - x ) ) ^ { 2 } } \exp ( - x ) } \\
 { \displaystyle = \frac { \partial L } { \partial y } \frac { 1 } { 1 + \exp ( - x ) } \frac { \exp ( - x ) } { 1 + \exp ( - x ) } } \\
 { \displaystyle = \frac { \partial L } { \partial y } y ( 1 - y ) } \end{array}\tag{5.12}
$$

---

## 第 169 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-22 Sigmoid层的计算图：可以根据正向传播的输出y计算反向传播
Context: 因此，图5-21所表示的Sigmoid层的反向传播，只根据正向传播的输出就能计算出来。 现在，我们用Python实现Sigmoid层。参考图5-22，可以像下面这样实现(实现的代码在common/layers.py中)。

因此，图5-21所表示的Sigmoid层的反向传播，只根据正向传播的输出就能计算出来。

图5-22 Sigmoid层的计算图：可以根据正向传播的输出y计算反向传播

现在，我们用Python实现Sigmoid层。参考图5-22，可以像下面这样实现(实现的代码在common/layers.py中)。



这个实现中，正向传播时将输出保存在了实例变量out中。然后，反向传播时，使用该变量out进行计算。

5.6 Affine/Softmax层的实现

5.6.1 Affine层

神经网络的正向传播中，为了计算加权信号的总和，使用了矩阵的乘积运算(NumPy中是np.dot()，具体请参照3.3节)。比如，还记得我们用Python进行了下面的实现吗？

---

## 第 170 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 神经网络的正向传播中进行的矩阵的乘积运算在几何学领域被称为“仿射变换”①。因此，这里将进行仿射变换的处理实现为“Affine层”。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-23 矩阵的乘积运算中对应维度的元素个数要保持一致
Context: 这里，X、W、B分别是形状为(2,)、(2,3)、(3,)的多维数组。这样来，神经元的加权和可以用Y = np.dot(X，W)+ B计算出来。然后，Y经过激活函数转换后，传递给下一层。这就是神经网络正向传播的流程。

[图像描述] part01_090d9a57e0072d9158f2e3f75fe8895fea1d9b90f14d63f9eafa01a7431d3523.jpg

The image is a black-and-white illustration showing the solid black silhouette of a bird centered within a thin square border. The bird has a relatively long, pointed beak facing right, a rounded head and body, long thin legs ending in splayed toes, and a long tail extending downward to the lower right. It resembles a crow, raven, or similar passerine. The background is plain white. There is no visible text, labeling, diagram, or table. The silhouette format is typical of educational or identification materials used to depict a bird’s outline and posture without color or internal detail.

dot(X，W)+ B计算出来。然后，Y经过激活函数转换后，传递给下一层。这就是神经网络正向传播的流程。此外，我们来复习一下，矩阵的乘积运算的要点是使对应维度的元素个数一致。比如，如下面的图5-23所示，X和W的乘积必须使对应维度的元素个数一致。另外，这里矩阵的形状用(2,3)这样的括号表示(为了和NumPy的shape属性的输出一致)。

这里，X、W、B分别是形状为(2,)、(2,3)、(3,)的多维数组。这样来，神经元的加权和可以用Y = np.dot(X，W)+ B计算出来。然后，Y经过激活函数转换后，传递给下一层。这就是神经网络正向传播的流程。此外，我们来复习一下，矩阵的乘积运算的要点是使对应维度的元素个数一致。比如，如下面的图5-23所示，X和W的乘积必须使对应维度的元素个数一致。另外，这里矩阵的形状用(2,3)这样的括号表示(为了和NumPy的shape属性的输出一致)。

图5-23 矩阵的乘积运算中对应维度的元素个数要保持一致

神经网络的正向传播中进行的矩阵的乘积运算在几何学领域被称为“仿射变换”①。因此，这里将进行仿射变换的处理实现为“Affine层”。

现在将这里进行的求矩阵的乘积与偏置的和的运算用计算图表示出来。将乘积运算用“dot”节点表示的话，则np.dot(X，W)+B的运算可用图5-24所示的计算图表示出来。另外，在各个变量的上方标记了它们的形状(比如计算图上显示了X的形状为(2,)，X·W的形状为(3,)等)。

——译者注

①几何中，仿射变换包括一次线性变换和一次平移，分别对应神经网络的加权和运算与加偏置运算。

---

## 第 171 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-24 Afine层的计算图(注意变量是矩阵，各个变量的上方标记了该变量的形状)
Context: ①几何中，仿射变换包括一次线性变换和一次平移，分别对应神经网络的加权和运算与加偏置运算。 图5-24是比较简单的计算图，不过要注意X、W、B是矩阵(多维数组)。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r c l } { \displaystyle \frac { \partial L } { \partial \mathbf { X } } = \frac { \partial L } { \partial \mathbf { Y } } \cdot \mathbf { W } ^ { \mathrm { T } } } \\
 { \displaystyle \frac { \partial L } { \partial \mathbf { W } } = \mathbf { X } ^ { \mathrm { T } } \cdot \frac { \partial L } { \partial \mathbf { Y } } } \end{array}\tag{5.13}
$$

sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \pmb { W } ^ { \mathrm { T } } = \left( \begin{array} { l l l } { w _ { 1 1 } } & { w _ { 1 2 } } & { w _ { 1 3 } } \\
 { w _ { 2 1 } } & { w _ { 2 2 } } & { w _ { 2 3 } } \end{array} \right) } \\ { \pmb { W } ^ { \mathrm { T } } = \left( \begin{array} { l l } { w _ { 1 1 } } & { w _ { 2 1 } } \\
 { w _ { 1 2 } } & { w _ { 2 2 } } \\
 { w _ { 1 3 } } & { w _ { 2 3 } } \end{array} \right) } \end{array}\tag{5.14}
$$

图5-24是比较简单的计算图，不过要注意X、W、B是矩阵(多维数组)。之前我们见到的计算图中各个节点间流动的是标量，而这个例子中各个节点间传播的是矩阵。

图5-24 Afine层的计算图(注意变量是矩阵，各个变量的上方标记了该变量的形状)

图5-24是比较简单的计算图，不过要注意X、W、B是矩阵(多维数组)。之前我们见到的计算图中各个节点间流动的是标量，而这个例子中各个节点间传播的是矩阵。

现在我们来考虑图5-24的计算图的反向传播。以矩阵为对象的反向传播，按矩阵的各个元素进行计算时，步骤和以标量为对象的计算图相同。实际写一下的话，可以得到下式(这里省略了式(5.13)的推导过程)。

实际写一下的话，可以得到下式(这里省略了式(5.13)的推导过程)。

$$
\begin{array} { r c l } { \displaystyle \frac { \partial L } { \partial \mathbf { X } } = \frac { \partial L } { \partial \mathbf { Y } } \cdot \mathbf { W } ^ { \mathrm { T } } } \\
 { \displaystyle \frac { \partial L } { \partial \mathbf { W } } = \mathbf { X } ^ { \mathrm { T } } \cdot \frac { \partial L } { \partial \mathbf { Y } } } \end{array}\tag{5.13}
$$

式(5.13)中 $\pmb { W } ^ { \mathrm { T } }$ 的T表示转置。转置操作会把W的元素(i,j)换成元素$( j , i )$ 。用数学式表示的话，可以写成下面这样。

转置操作会把W的元素(i,j)换成元素$( j , i )$ 。用数学式表示的话，可以写成下面这样。

$$
\begin{array} { r } { \pmb { W } ^ { \mathrm { T } } = \left( \begin{array} { l l l } { w _ { 1 1 } } & { w _ { 1 2 } } & { w _ { 1 3 } } \\
 { w _ { 2 1 } } & { w _ { 2 2 } } & { w _ { 2 3 } } \end{array} \right) } \\ { \pmb { W } ^ { \mathrm { T } } = \left( \begin{array} { l l } { w _ { 1 1 } } & { w _ { 2 1 } } \\
 { w _ { 1 2 } } & { w _ { 2 2 } } \\
 { w _ { 1 3 } } & { w _ { 2 3 } } \end{array} \right) } \end{array}\tag{5.14}
$$

---

## 第 172 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-25Affine层的反向传播：注意变量是多维数组。反向传播时各个变量的下方标记了该变量的形状
Context: 现在，我们根据式(5.13)，尝试写出计算图的反向传播，如图5-25所示。 我们看一下图2-25的计算图中各个变量的形状。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \begin{array} { l } { \displaystyle { \boldsymbol { X } } = \left( x _ { 0 } , x _ { 1 } , \cdots , x _ { n } \right) } \\
 { \displaystyle { \frac { \partial { \boldsymbol { L } } } { \partial { \boldsymbol { X } } } } = \left( { \frac { \partial { \boldsymbol { L } } } { \partial x _ { 0 } } } , { \frac { \partial { \boldsymbol { L } } } { \partial x _ { 1 } } } , \cdots , { \frac { \partial { \boldsymbol { L } } } { \partial x _ { n } } } \right) } \end{array} }\tag{5.15}
$$

13)，尝试写出计算图的反向传播，如图5-25所示。 我们看一下图2-25的计算图中各个变量的形状。尤其要注意，X和 $\frac { \partial L } { \partial X }$ 形状相同，W和 $\frac { \partial L } { \partial W }$ 形状相同。从下面的数学式可以很明确地看出X和$\frac { \partial L } { \partial X }$ 形状相同。

如式(5.14)所示，如果W的形状是(2,3)， $\pmb { W } ^ { \mathrm { T } }$ 的形状就是(3,2)。

现在，我们根据式(5.13)，尝试写出计算图的反向传播，如图5-25所示。

图5-25Affine层的反向传播：注意变量是多维数组。反向传播时各个变量的下方标记了该变量的形状

我们看一下图2-25的计算图中各个变量的形状。尤其要注意，X和 $\frac { \partial L } { \partial X }$ 形状相同，W和 $\frac { \partial L } { \partial W }$ 形状相同。从下面的数学式可以很明确地看出X和$\frac { \partial L } { \partial X }$ 形状相同。

$$
{ \begin{array} { l } { \displaystyle { \boldsymbol { X } } = \left( x _ { 0 } , x _ { 1 } , \cdots ,

$$
{ \begin{array} { l } { \displaystyle { \boldsymbol { X } } = \left( x _ { 0 } , x _ { 1 } , \cdots , x _ { n } \right) } \\
 { \displaystyle { \frac { \partial { \boldsymbol { L } } } { \partial { \boldsymbol { X } } } } = \left( { \frac { \partial { \boldsymbol { L } } } { \partial x _ { 0 } } } , { \frac { \partial { \boldsymbol { L } } } { \partial x _ { 1 } } } , \cdots , { \frac { \partial { \boldsymbol { L } } } { \partial x _ { n } } } \right) } \end{array} }\tag{5.15}
$$

为什么要注意矩阵的形状呢？因为矩阵的乘积运算要求对应维度的元素个数保持一致，通过确认一致性，就可以导出式(5.13)。比如， $\frac { \partial L } { \partial Y }$ 的形状是(3,)，W的形状是(2,

13)。比如， $\frac { \partial L } { \partial Y }$ 的形状是(3,)，W的形状是(2,3)时，思考 $\frac { \partial L } { \partial Y }$ 和 $\pmb { W } ^ { \mathrm { T } }$ 的乘积，使得 $\frac { \partial L } { \partial X }$ 的形状为(2,)(图5-26)。这样一来，就会自然而然地推导出式(5.13)。

---

## 第 173 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-27 批版本的Affine层的计算图
Context: 先给出批版本的Affine层的计算图，如图5-27所示。 148

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-26 矩阵的乘积(“dot”节点)的反向传播可以通过组建使矩阵对应维度的元素个数一致的乘积运算而推导出来
Context: 147 5.6.2 批版本的Affine层

图5-26 矩阵的乘积(“dot”节点)的反向传播可以通过组建使矩阵对应维度的元素个数一致的乘积运算而推导出来

5.6.2 批版本的Affine层

前面介绍的Afine层的输入X是以单个数据为对象的。现在我们考虑N个数据一起进行正向传播的情况，也就是批版本的Afine层。

先给出批版本的Affine层的计算图，如图5-27所示。

图5-27 批版本的Affine层的计算图

---

## 第 174 页

与刚刚不同的是，现在输入X的形状是(N,2)。之后就和前面一样，在计算图上进行单纯的矩阵计算。反向传播时，如果注意矩阵的形状，就可以和前面一样推导出 $\frac { \partial L } { \partial X }$ 和 $\frac { \partial L } { \partial W }$

加上偏置时，需要特别注意。正向传播时，偏置被加到X·W的各个数据上。比如，N=2(数据为2个)时，偏置会被分别加到这2个数据(各自的计算结果)上，具体的例子如下所示。



正向传播时，偏置会被加到每一个数据(第1个、第2个………)上。因此，反向传播时，各个数据的反向传播的值需要汇总为偏置的元素。用代码表示的话，如下所示。

这个例子中，假定数据有2个(N=2)。偏置的反向传播会对这2个数据的导数按元素进行求和。因此，这里使用了np.sum()对第0轴(以数据为单位的轴，axis=0)方向上的元素进行求和。

综上所述，Affine的实现如下所示。另外，common/layers.py中的Affine的实现考虑了输入数据为张量(四维数据)的情况，与这里介绍的稍有差别。

---

## 第 175 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-28 输入图像通过Affine层和ReLU层进行转换，10个输入通过Softmax层进行正规化。在这个例子中，“0”的得分是5.3，这个值经过Softmax层转换为0.008(0.8%)；“2”的得分是10.1，被转换为0.991(99.

3，这个值经过Softmax层转换为0.008(0.8%)；“2”的得分是10.1，被转换为0.991(99.1%)
Context: 最后介绍一下输出层的softmax函数。前面我们提到过，softmax函数会将输入值正规化之后再输出。比如手写数字识别时，Softmax层的输出如图5-28所示。 在图5-28中，Softmax层将输入值正规化(将输出值的和调整为1)之后再输出。

在图5-28中，Softmax层将输入值正规化(将输出值的和调整为1)之后再输出。另外，因为手写数字识别要进行10类分类，所以向Softmax层的输入也有10个。

5.6.3 Softmax-with-Loss 层

最后介绍一下输出层的softmax函数。前面我们提到过，softmax函数会将输入值正规化之后再输出。比如手写数字识别时，Softmax层的输出如图5-28所示。

图5-28 输入图像通过Affine层和ReLU层进行转换，10个输入通过Softmax层进行正规化。在这个例子中，“0”的得分是5.3，这个值经过Softmax层转换为0.008(0.8%)；“2”的得分是10.1，被转换为0.991(99.1%)

在图5-28中，Softmax层将输入值正规化(将输出值的和调整为1)之后再输出。另外，因为手写数字识别要进行10类分类，所以向Softmax层的输入也有10个。

---

## 第 176 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第5章 误差反向传播法 神经网络中进行的处理有推理(inference)和学习两个阶段。神经网络的推理通常不使用Softmax层。比如，用图5-28的网络进行推理时，会将最后一个Affine层的输出作为识别结果。神经网络中未被正规化的输出结果(图5-28中Softmax层前面的Affine层的输出)有时被称为“得分”。也就是说，当神经网络的推理只需要给出一个答案的情况下，因为此时只对得分最大值感兴趣，所以不需要Softmax层。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-29 Softmax-with-Loss层的计算图
Context: 下面来实现Softmax层。考虑到这里也包含作为损失函数的交叉熵误差(cross entropy error)，所以称为“Softmax-with-Loss层”。Softmax-with-Loss层(Softmax函数和交叉熵误差)的计算图如图5-29所示。 可以看到，Softmax-with-Loss层有些复杂。这里只给出了最终结果，对Softmax-with-Loss层的导出过程感兴趣的读者，请参照附录A。

[图像描述] part01_646d709ff850c30c1814b2f1623a907a3748d937ae35075cb42cf480e6aeb9f6.jpg

No visible text/OCR. The image shows a solid black silhouette of a bird, likely a crow or raven, standing in profile. The bird faces right, with a rounded head, long pointed beak, upright body, and tail extending diagonally down to the lower right. Two thin legs and splayed feet are visible at the bottom. The silhouette is enclosed by a thin black rectangular frame or partial border, with a vertical line at left and a horizontal line at the bottom. Its educational/technical meaning is a high-contrast animal silhouette used for shape recognition, identification, or as a simple graphic/icon. No labels, tables, logos, or diagrams are present.

不过，神经网络的学习阶段则需要Softmax层。

神经网络中进行的处理有推理(inference)和学习两个阶段。神经网络的推理通常不使用Softmax层。比如，用图5-28的网络进行推理时，会将最后一个Affine层的输出作为识别结果。神经网络中未被正规化的输出结果(图5-28中Softmax层前面的Affine层的输出)有时被称为“得分”。也就是说，当神经网络的推理只需要给出一个答案的情况下，因为此时只对得分最大值感兴趣，所以不需要Softmax层。不过，神经网络的学习阶段则需要Softmax层。

下面来实现Softmax层。考虑到这里也包含作为损失函数的交叉熵误差(cross entropy error)，所以称为“Softmax-with-Loss层”。Softmax-with-Loss层(Softmax函数和交叉熵误差)的计算图如图5-29所示。

图5-29 Softmax-with-Loss层的计算图

可以看到，Softmax-with-Loss层有些复杂。

图5-29 Softmax-with-Loss层的计算图

可以看到，Softmax-with-Loss层有些复杂。这里只给出了最终结果，对Softmax-with-Loss层的导出过程感兴趣的读者，请参照附录A。

图5-29的计算图可以简化成图5-30。

图5-30的计算图中，softmax函数记为Softmax层，交叉熵误差记为Cross EntropyError层。这里假设要进行3类分类，从前面的层接收3个输入(得分)。如图5-30所示，Softmax层将输入 $( a _ { 1 } , a _ { 2 } , a _ { 3 } )$ 正规化，输出 $( y _ { 1 }$ $y _ { 2 } , y _ { 3 } )$ 。Cross Entropy Error层接收 Softmax的输出 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 和教师标签 $\left( { { t } _ { 1 } } \mathrm { ~ .

y _ { 2 } , y _ { 3 } )$ 和教师标签 $\left( { { t } _ { 1 } } \mathrm { ~ . ~ } \right.$ $t _ { 2 } , t _ { 3 } )$ ，从这些数据中输出损失L。

---

## 第 177 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图5-30“简易版”的Softmax-with-Loss层的计算图
Context: 151 图5-30中要注意的是反向传播的结果。Softmax层的反向传播得到了$( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。由于 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 是Softmax层的输出， $( t _ { 1 } , t _ { 2 } ,

由于 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 是Softmax层的输出， $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 是监督数据，所以 $( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 是Softmax层的输出和教师标签的差分。神经网络的反向传播会把这个差分表示的误差传递给前面的层，这是神经网络学习中的重要性质。

图5-30“简易版”的Softmax-with-Loss层的计算图

图5-30中要注意的是反向传播的结果。Softmax层的反向传播得到了$( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。由于 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 是Softmax层的输出， $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 是监督数据，所以 $( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 是Softmax层的输出和教师标签的差分。神经网络的反向传播会把这个差分表示的误差传递给前面的层，这是神经网络学习中的重要性质。

神经网络的反向传播会把这个差分表示的误差传递给前面的层，这是神经网络学习中的重要性质。

神经网络学习的目的就是通过调整权重参数，使神经网络的输出(Softmax的输出)接近教师标签。因此，必须将神经网络的输出与教师标签的误差高效地传递给前面的层。刚刚的 $( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 正是Softmax层的输出与教师标签的差，直截了当地表示了当前神经网络的输出与教师标签的误差。

这里考虑一个具体的例子，比如思考教师标签是(0,1,0)，Softmax层的输出是(0.3,0.2,0.5)的情形。因为正确解标签处的概率是0.

1,0)，Softmax层的输出是(0.3,0.2,0.5)的情形。因为正确解标签处的概率是0.2(20%)，这个时候的神经网络未能进行正确的识别。此时，Softmax层的反向传播传递的是(0.3,-0.8,0.5)这样一个大的误差。因为这个大的误差会向前面的层传播，所以Softmax层前面的层会从这个大的误差中学习到“大”的内容。

---

## 第 178 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第5章 误差反向传播法 使用交叉熵误差作为softmax函数的损失函数后，反向传播得到$( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。实际上，这样“漂亮”的结果并不是偶然的，而是为了得到这样的结果，特意设计了交叉熵误差函数。回归问题中输出层使用“恒等函数”，损失函数使用“平方和误差”，也是出于同样的理由(3.5节)。

[图像描述] part01_cdb8d6230a196f2fb8ce5c628db7cce379cb80003f143cb3c0d7996854ee2773.jpg

Black silhouette of a bird, likely a crow or raven, shown in side profile within a thin square border. The bird has a pointed beak directed to the right, an upright body, and a long tail angling down to the lower right; two thin legs and splayed feet are visible near the bottom edge. No visible text, labels, or OCR. The image functions as a simple icon or diagrammatic silhouette, potentially useful for species-shape recognition or as a logo-like graphic, but it contains no additional educational context.

回归问题中输出层使用“恒等函数”，损失函数使用“平方和误差”，也是出于同样的理由(3.5节)。也就是说，使用“平方和误差”作为“恒等函数”的损失函数，反向传播才能得到 $( y _ { 1 } -$ $t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。

使用交叉熵误差作为softmax函数的损失函数后，反向传播得到$( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。实际上，这样“漂亮”的结果并不是偶然的，而是为了得到这样的结果，特意设计了交叉熵误差函数。回归问题中输出层使用“恒等函数”，损失函数使用“平方和误差”，也是出于同样的理由(3.5节)。也就是说，使用“平方和误差”作为“恒等函数”的损失函数，反向传播才能得到 $( y _ { 1 } -$ $t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ 这样“漂亮”的结果。

再举一个例子，比如思考教师标签是(0,1,0)，Softmax层的输出是(0.01,0.99,

再举一个例子，比如思考教师标签是(0,1,0)，Softmax层的输出是(0.01,0.99,0)的情形(这个神经网络识别得相当准确)。此时Softmax层的反向传播传递的是(0.01，-0.01,0)这样一个小的误差。这个小的误差也会向前面的层传播，因为误差很小，所以Softmax层前面的层学到的内容也很“小”。

现在来进行Softmax-with-Loss层的实现，实现过程如下所示。



这个实现利用了3.5.2节和4.2.4节中实现的softmax()和cross\_entropy\_error()函数。因此，这里的实现非常简单。请注意反向传播时，将要传播的值除以批的大小(batch\_size)后，传递给前面的层的是单个数据的误差。

---

## 第 179 页

5.7 误差反向传播法的实现

通过像组装乐高积木一样组装上一节中实现的层，可以构建神经网络。本节我们将通过组装已经实现的层来构建神经网络。

5.7.1 神经网络学习的全貌图

在进行具体的实现之前，我们再来确认一下神经网络学习的全貌图。神经网络学习的步骤如下所示。

前提

神经网络中有合适的权重和偏置，调整权重和偏置以便拟合训练数据的过程称为学习。神经网络的学习分为下面4个步骤。

步骤1(mini-batch)

从训练数据中随机选择一部分数据。

步骤2(计算梯度)

计算损失函数关于各个权重参数的梯度。

步骤3(更新参数)

将权重参数沿梯度方向进行微小的更新。

步骤3(更新参数)

将权重参数沿梯度方向进行微小的更新。

步骤4(重复)

重复步骤1、步骤2、步骤3。

之前介绍的误差反向传播法会在步骤2中出现。上一章中，我们利用数值微分求得了这个梯度。数值微分虽然实现简单，但是计算要耗费较多的时间。和需要花费较多时间的数值微分不同，误差反向传播法可以快速高效地计算梯度。

---

## 第 180 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表5-1 TwoLayerNet类的实例变量
Context: 现在来进行神经网络的实现。这里我们要把2层神经网络实现为TwoLayerNet。首先，将这个类的实例变量和方法整理成表5-1和表5-2。
Structured table: <table><tr><td rowspan=2 colspan=1>实例变量</td>
<td rowspan=2 colspan=1>说明</td>
<td rowspan=2 colspan=1></td>
</tr>
<tr><td rowspan=2 colspan=2>保存神经网络的参数的字典型变量。params[&#x27;W1&#x27;]是第1层的权重，params[&#x27;b1&#x27;

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表 5-2 TwoLayerNet类的方法
Context: 这个类的实现稍微有一点长，但是内容和4.5节的学习算法的实现有很多共通的部分，不同点主要在于这里使用了层。通过使用层，获得识别结果的处理(predict())和计算梯度的处理(gradient())只需通过层之间的传递就
Structured table: <table><tr><td rowspan=1 colspan=1>方法</td>
<td rowspan=1 colspan=1>说明</td>
</tr>
<tr><td rowspan=1 colspan=1>init__(self, input_size,hidden_size, output_size,weight_init_std)</td>
<td rowspan=1 colspan=1>进行初始化。

params[&#x27;W1&#x27;]是第1层的权重，params[&#x27;b1&#x27;]是第1层的偏置。params[&#x27;W2&#x27;]是第2层的权重，params[&#x27;b2&#x27;]是第2层的偏置</td>
</tr>
<tr><td rowspan=1 colspan=1>params</td>
</tr>
<tr><td rowspan=1 colspan=1>layers</td>
<td rowspan=1 colspan=2>保存神经网络的层的有序字典型变量。以layers[&#x27;Affine1&#x27;]、layers[&#x27;ReLu1&#x27;]、layers[&#x27;Affine2&#x27;]的形式,

input_size,hidden_size, output_size,weight_init_std)</td>
<td rowspan=1 colspan=1>进行初始化。参数从头开始依次是输入层的神经元数、隐藏层的神经元数、输出层的神经元数、初始化权重时的高斯分布的规模</td>
</tr>
<tr><td rowspan=1 colspan=1>predict(self, x)</td>
<td rowspan=1 colspan=1>进行识别(推理)。参数×是图像数据</td>
</tr>
<tr><td rowspan=1 colspan=1>loss(self, x, t)</td>
<td rowspan=1 colspan=1>计算损失函数的值。参数X是图像数据、t是正确解标签</td>
</tr>
<tr><td rowspan=1 colspan=1>accuracy(self, x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x,

以layers[&#x27;Affine1&#x27;]、layers[&#x27;ReLu1&#x27;]、layers[&#x27;Affine2&#x27;]的形式,通过有序字典保存各个层</td>
</tr>
<tr><td rowspan=1 colspan=1>lastLayer</td>
<td rowspan=1 colspan=2>神经网络的最后一层。本例中为SoftmaxWithLoss层</td>
</tr>
</table>

x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x, t)</td>
<td rowspan=1 colspan=1>通过数值微分计算关于权重参数的梯度(同上一章)</td>
</tr>
<tr><td rowspan=1 colspan=1>gradient(self, x, t)</td>
<td rowspan=1 colspan=1>通过误差反向传播法计算关于权重参数的梯度</td>
</tr>
</table>

5.7.2 对应误差反向传播法的神经网络的实现

现在来进行神经网络的实现。这里我们要把2层神经网络实现为TwoLayerNet。首先，将这个类的实例变量和方法整理成表5-1和表5-2。

<table><tr><td rowspan=2 colspan=1>实例变量</td>
<td rowspan=2 colspan=1>说明</td>
<td rowspan=2 colspan=1></td>
</tr>
<tr><td rowspan=2 colspan=2>保存神经网络的参数的字典型变量。params[&#x27;W1&#x27;]是第1层的权重，params[&#x27;b1&#x27;]是第1层的偏置。params[&#x27;W2&#x27;]是第2层的权重，params[&#x27;b2&#x27;]是第2层的偏置</td>
</tr>
<tr><td rowspan=1 colspan=1>params</td>
</tr>
<tr><td rowspan=1 colspan=1>layers</td>
<td rowspan=1 colspan=2>保存神经网络的层的有序字典型变量。以layers[&#x27;

以layers[&#x27;Affine1&#x27;]、layers[&#x27;ReLu1&#x27;]、layers[&#x27;Affine2&#x27;]的形式,通过有序字典保存各个层</td>
</tr>
<tr><td rowspan=1 colspan=1>lastLayer</td>
<td rowspan=1 colspan=2>神经网络的最后一层。本例中为SoftmaxWithLoss层</td>
</tr>
</table>
表5-1 TwoLayerNet类的实例变量

<table><tr><td rowspan=1 colspan=1>方法</td>
<td rowspan=1 colspan=1>说明</td>
</tr>
<tr><td rowspan=1 colspan=1>init__(self, input_size,hidden_size, output_size,weight_init_std)</td>
<td rowspan=1 colspan=1>进行初始化。参数从头开始依次是输入层的神经元数、隐藏层的神经元数、输出层的神经元数、初始化权重时的高斯分布的规模</td>
</tr>
<tr><td rowspan=1 colspan=1>predict(self, x)</td>
<td rowspan=1 colspan=1>进行识别(推理)。

x)</td>
<td rowspan=1 colspan=1>进行识别(推理)。参数×是图像数据</td>
</tr>
<tr><td rowspan=1 colspan=1>loss(self, x, t)</td>
<td rowspan=1 colspan=1>计算损失函数的值。参数X是图像数据、t是正确解标签</td>
</tr>
<tr><td rowspan=1 colspan=1>accuracy(self, x, t)</td>
<td rowspan=1 colspan=1>计算识别精度</td>
</tr>
<tr><td rowspan=1 colspan=1>numerical_gradient(self, x, t)</td>
<td rowspan=1 colspan=1>通过数值微分计算关于权重参数的梯度(同上一章)</td>
</tr>
<tr><td rowspan=1 colspan=1>gradient(self, x, t)</td>
<td rowspan=1 colspan=1>通过误差反向传播法计算关于权重参数的梯度</td>
</tr>
</table>
表 5-2 TwoLayerNet类的方法

这个类的实现稍微有一点长，但是内容和4.5节的学习算法的实现有很多共通的部分，不同点主要在于这里使用了层。

5节的学习算法的实现有很多共通的部分，不同点主要在于这里使用了层。通过使用层，获得识别结果的处理(predict())和计算梯度的处理(gradient())只需通过层之间的传递就

---

## 第 181 页

能完成。下面是TwoLayerNet的代码实现。

---

## 第 182 页

请注意这个实现中的粗体字代码部分，尤其是将神经网络的层保存为OrderedDict这一点非常重要。OrderedDict是有序字典，“有序”是指它可以记住向字典里添加元素的顺序。因此，神经网络的正向传播只需按照添加元素的顺序调用各层的forward()方法就可以完成处理，而反向传播只需要按照相反的顺序调用各层即可。因为Afine层和ReLU层的内部会正确处理正向传播和反向传播，所以这里要做的事情仅仅是以正确的顺序连接各层，再按顺序(或者逆序)调用各层。

---

## 第 183 页

像这样通过将神经网络的组成元素以层的方式实现，可以轻松地构建神经网络。这个用层进行模块化的实现具有很大优点。因为想另外构建一个神经网络(比如5层、10层、20层……的大的神经网络)时，只需像组装乐高积木那样添加必要的层就可以了。之后，通过各个层内部实现的正向传播和反向传播，就可以正确计算进行识别处理或学习所需的梯度。

5.7.3 误差反向传播法的梯度确认

到目前为止，我们介绍了两种求梯度的方法。一种是基于数值微分的方法，另一种是解析性地求解数学式的方法。后一种方法通过使用误差反向传播法，即使存在大量的参数，也可以高效地计算梯度。因此，后文将不再使用耗费时间的数值微分，而是使用误差反向传播法求梯度。

因此，后文将不再使用耗费时间的数值微分，而是使用误差反向传播法求梯度。

数值微分的计算很耗费时间，而且如果有误差反向传播法的(正确的)实现的话，就没有必要使用数值微分的实现了。那么数值微分有什么用呢？实际上，在确认误差反向传播法的实现是否正确时，是需要用到数值微分的。

数值微分的优点是实现简单，因此，一般情况下不太容易出错。而误差反向传播法的实现很复杂，容易出错。所以，经常会比较数值微分的结果和误差反向传播法的结果，以确认误差反向传播法的实现是否正确。确认数值微分求出的梯度结果和误差反向传播法求出的结果是否一致(严格地讲，是非常相近)的操作称为梯度确认(gradient check)。

梯度确认的代码实现如下所示(源代码在 ch05/gradient\_check.py中)。

---

## 第 184 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 从这个结果可以看出，通过数值微分和误差反向传播法求出的梯度的差非常小。比如，第1层的偏置的误差是9.7e-13(0.00000000000097)。这样一来，我们就知道了通过误差反向传播法求出的梯度是正确的，误差反向传播法的实现没有错误。 数值微分和误差反向传播法的计算结果之间的误差为0是很少见的。这是因为计算机的计算精度有限(比如，32位浮点数)。

[图像描述] part02_94acae51521ec9421996ac75bf5eb928ba8b2212ce2dd977168f77a26ca8d373.jpg

The image shows a solid black silhouette of a bird in side profile, facing left. The bird has a rounded head, a pointed beak, a plump body, a long tail extending down and to the right, and two thin legs with visible toes. It is positioned inside a thin square/rectangular border, with the tail and feet extending slightly beyond the lower edge. There is no visible text, label, logo, diagram, or table. The image functions as a generic bird silhouette/icon; its limited detail does not permit reliable species identification.

这是因为计算机的计算精度有限(比如，32位浮点数)。受到数值精度的限制，刚才的误差一般不会为0，但是如果实现正确的话，可以期待这个误差是一个接近0的很小的值。如果这个值很大，就说明误差反向传播法的实现存在错误。

和以前一样，读入MNIST数据集。然后，使用训练数据的一部分，确认数值微分求出的梯度和误差反向传播法求出的梯度的误差。这里误差的计算方法是求各个权重参数中对应元素的差的绝对值，并计算其平均值。运行上面的代码后，会输出如下结果。



从这个结果可以看出，通过数值微分和误差反向传播法求出的梯度的差非常小。比如，第1层的偏置的误差是9.7e-13(0.00000000000097)。这样一来，我们就知道了通过误差反向传播法求出的梯度是正确的，误差反向传播法的实现没有错误。

数值微分和误差反向传播法的计算结果之间的误差为0是很少见的。这是因为计算机的计算精度有限(比如，32位浮点数)。受到数值精度的限制，刚才的误差一般不会为0，但是如果实现正确的话，可以期待这个误差是一个接近0的很小的值。如果这个值很大，就说明误差反向传播法的实现存在错误。

5.7.4 使用误差反向传播法的学习

最后，我们来看一下使用了误差反向传播法的神经网络的学习的实现。和之前的实现相比，不同之处仅在于通过误差反向传播法求梯度这一点。这里只列出了代码，省略了说明(源代码在ch05/train\_neuralnet.py中)。

---

## 第 185 页

160        第5章　误差反向传播法


     import sys, os
     sys.path.append(os.pardir)
     import numpy as np
     from dataset.mnist import load_mnist
     from two_layer_net import TwoLayerNet

     # 读入数据
     (x_train, t_train), (x_test, t_test) = \
         load_mnist(normalize=True, one_hot_label=True)

     network = TwoLayerNet(input_size=784, hidden_size=50, output_size=10)

     iters_num = 10000
     train_size = x_train.shape[0]
     batch_size = 100
     learning_rate = 0.1
     train_loss_list = []
     train_acc_list = []
     test_acc_list = []

     iter_per_epoch = max(train_size / batch_size, 1)

     for i in range(iters_num):
         batch_mask = np.random.choice(train_size, batch_size)
         x_batch = x_train[batch_mask]
         t_batch = t_train[batch_mask]

         # 通过误差反向传播法求梯度
         grad = network.gradient(x_batch, t_batch)

         # 更新
         for key in ('W1', 'b1', 'W2', 'b2'):
             network.params[key] -= learning_rate * grad[key]

         loss = network.loss(x_batch,

t_batch)

         # 更新
         for key in ('W1', 'b1', 'W2', 'b2'):
             network.params[key] -= learning_rate * grad[key]

         loss = network.loss(x_batch, t_batch)
         train_loss_list.append(loss)

         if i % iter_per_epoch == 0:
             train_acc = network.accuracy(x_train, t_train)
             test_acc = network.accuracy(x_test, t_test)
             train_acc_list.append(train_acc)
             test_acc_list.append(test_acc)
             print(train_acc, test_acc)

---

## 第 186 页

5.8 小结

本章我们介绍了将计算过程可视化的计算图，并使用计算图，介绍了神经网络中的误差反向传播法，并以层为单位实现了神经网络中的处理。我们学过的层有ReLU层、Softmax-with-Loss层、Affine层、Softmax层等，这些层中实现了forward和backward方法，通过将数据正向和反向地传播，可以高效地计算权重参数的梯度。通过使用层进行模块化，神经网络中可以自由地组装层，轻松构建出自己喜欢的网络。

本章所学的内容

● 通过使用计算图，可以直观地把握计算过程。

● 计算图的节点是由局部计算构成的。局部计算构成全局计算。

● 计算图的正向传播进行一般的计算。通过计算图的反向传播，可以计算各个节点的导数。

● 计算图的正向传播进行一般的计算。通过计算图的反向传播，可以计算各个节点的导数。

● 通过将神经网络的组成元素实现为层，可以高效地计算梯度(反向传播法)。

● 通过比较数值微分和误差反向传播法的结果，可以确认误差反向传播法的实现是否正确(梯度确认)。

---

## 第 187 页

[Unsearchable PDF page 187]

---

## 第 188 页

第6章与学习相关的技巧

本章将介绍神经网络的学习中的一些重要观点，主题涉及寻找最优权重参数的最优化方法、权重参数的初始值、超参数的设定方法等。此外，为了应对过拟合，本章还将介绍权值衰减、Dropout等正则化方法，并进行实现。最后将对近年来众多研究中使用的BatchNormalization方法进行简单的介绍。使用本章介绍的方法，可以高效地进行神经网络(深度学习)的学习，提高识别精度。让我们一起往下看吧！

6.1 参数的更新

神经网络的学习的目的是找到使损失函数的值尽可能小的参数。这是寻找最优参数的问题，解决这个问题的过程称为最优化(optimization)。遗憾的是，神经网络的最优化问题非常难。

遗憾的是，神经网络的最优化问题非常难。这是因为参数空间非常复杂，无法轻易找到最优解(无法使用那种通过解数学式一下子就求得最小值的方法)。而且，在深度神经网络中，参数的数量非常庞大，导致最优化问题更加复杂。

在前几章中，为了找到最优参数，我们将参数的梯度(导数)作为了线索。使用参数的梯度，沿梯度方向更新参数，并重复这个步骤多次，从而逐渐靠近最优参数，这个过程称为随机梯度下降法(stochastic gradient descent),简称SGD。SGD是一个简单的方法，不过比起胡乱地搜索参数空间，也算是“聪明”的方法。但是，根据不同的问题，也存在比SGD更加聪明的方法。本节我们将指出SGD的缺点，并介绍SGD以外的其他最优化方法。

---

## 第 189 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\pmb { W }  \pmb { W } - \eta \frac { \partial L } { \partial \pmb { W } }\tag{6.1}
$$

6.1.1 探险家的故事

进入正题前，我们先打一个比方，来说明关于最优化我们所处的状况。

有一个性情古怪的探险家。他在广袤的干旱地带旅行，坚持寻找幽深的山谷。他的目标是要到达最深的谷底(他称之为“至深之地”)。这也是他旅行的目的。并且，他给自己制定了两个严格的“规定”：一个是不看地图；另一个是把眼睛蒙上。因此，他并不知道最深的谷底在这个广袤的大地的何处，而且什么也看不见。在这么严苛的条件下，这位探险家如何前往“至深之地”呢？他要如何迈步，才能迅速找到“至深之地”呢？

他要如何迈步，才能迅速找到“至深之地”呢？

寻找最优参数时，我们所处的状况和这位探险家一样，是一个漆黑的世界。我们必须在没有地图、不能睁眼的情况下，在广袤、复杂的地形中寻找“至深之地”。大家可以想象这是一个多么难的问题。

在这么困难的状况下，地面的坡度显得尤为重要。探险家虽然看不到周围的情况，但是能够知道当前所在位置的坡度(通过脚底感受地面的倾斜状况)。于是，朝着当前所在位置的坡度最大的方向前进，就是SGD的策略。勇敢的探险家心里可能想着只要重复这一策略，总有一天可以到达“至深之地”。

6.1.

勇敢的探险家心里可能想着只要重复这一策略，总有一天可以到达“至深之地”。

6.1.2 SGD

让大家感受了最优化问题的难度之后，我们再来复习一下 $\mathrm { S G D _ { o } }$ 用数学式可以将SGD写成如下的式(6.1)。

$$
\pmb { W }  \pmb { W } - \eta \frac { \partial L } { \partial \pmb { W } }\tag{6.1}
$$

这里把需要更新的权重参数记为W，把损失函数关于W的梯度记为 $\frac { \partial L } { \partial W ^ { \mathrm { o } } }$ η表示学习率，实际上会取0.01或0.001这些事先决定好的值。式子中的←表示用右边的值更新左边的值。如式(6.1)所示，SGD是朝着梯度方向只前进一定距离的简单方法。

如式(6.1)所示，SGD是朝着梯度方向只前进一定距离的简单方法。现在，我们将SGD实现为一个Python类(为方便后面使用，我们将其实现为一个名为SGD的类)。

---

## 第 190 页

这里，进行初始化时的参数lr表示learningrate(学习率)。这个学习率会保存为实例变量。此外，代码段中还定义了update(params，grads)方法，这个方法在SGD中会被反复调用。参数params和grads(与之前的神经网络的实现一样)是字典型变量，按params['W1']、grads['W1']的形式，分别保存了权重参数和它们的梯度。

使用这个SGD类，可以按如下方式进行神经网络的参数的更新(下面的代码是不能实际运行的伪代码)。

这里首次出现的变量名optimizer表示“进行最优化的人”的意思，这里由SGD承担这个角色。参数的更新由optimizer负责完成。我们在这里需要做的只是将参数和梯度的信息传给optimizer。

像这样，通过单独实现进行最优化的类，功能的模块化变得更简单。比如，后面我们马上会实现另一个最优化方法Momentum，它同样会实现成拥有update(params，grads)这个共同方法的形式。这样一来，只需要将optimizer = SGD()这一语句换成optimizer = Momentum()，就可以从SGD切换为Momentum。

---

## 第 191 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 如图6-1所示，式(6.2)表示的函数是向x轴方向延伸的“碗”状函数。实际上，式(6.2)的等高线呈向x轴方向延伸的椭圆状。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-1 $\begin{array} { r } { f ( x , y ) = \frac { 1 } { 2 0 } x ^ { 2 } + y ^ { 2 } } \end{array}$ 的图形(左图)和它的等高线(右图)
Context: 166

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 很多深度学习框架都实现了各种最优化方法，并且提供了可以简单切换这些方法的构造。比如Lasagne深度学习框架，在updates.py这个文件中以函数的形式集中实现了最优化方法。用户可以从中选择自己想用的最优化方法。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x , y ) = { \frac { 1 } { 2 0 } } x ^ { 2 } + y ^ { 2 }\tag{6.2}
$$

[图像描述] part02_3adfed4991e378478587440a49f47c0ddf2eba1134f86f99300a81786245321e.jpg

Black-and-white 3D wireframe surface plot with grid lines and no title or legend. Visible axis labels are italic **x**, **y**, and **z**. The x- and y-axes are ticked from **−10 to 10** at intervals of 5; the vertical z-axis is ticked **0, 20, 40, 60, 80, 100, 120**. The surface is U-shaped in the x-direction, low near x = 0 and rising toward roughly z ≈ 100 at x = ±10, while extending nearly uniformly along y. It therefore appears to represent a parabolic cylinder/quadratic surface such as **z = x²** over x, y ∈ [−10, 10]. Educational meaning: a 3D mesh visualization showing quadratic growth in one variable and little or no dependence on the other; useful for illustrating multivariable functions and surface plots.

[图像描述] part02_497e32cf666476350e58edebc7a00c4d0a5557df0e4de8731f3a33210206e6b9.jpg

The image shows a solid dark-gray/black silhouette of a bird, likely a crow or similar perching bird, standing in side profile inside a thin square outline. The bird has a rounded head, a pointed beak facing right, a vertical body, two thin legs with visible claws near the bottom border, and a long tail extending down toward the lower-right. No visible text, labels, or OCR content are present. Its educational/technical meaning is primarily a silhouette or icon-style illustration demonstrating a recognizable animal outline through high figure–ground contrast; it could be used as a symbol or identification graphic.

很多深度学习框架都实现了各种最优化方法，并且提供了可以简单切换这些方法的构造。比如Lasagne深度学习框架，在updates.py这个文件中以函数的形式集中实现了最优化方法。用户可以从中选择自己想用的最优化方法。

6.1.3 SGD的缺点

虽然SGD简单，并且容易实现，但是在解决某些问题时可能没有效率。这里，在指出SGD的缺点之际，我们来思考一下求下面这个函数的最小值的问题。

$$
f ( x , y ) = { \frac { 1 } { 2 0 } } x ^ { 2 } + y ^ { 2 }\tag{6.2}
$$

如图6-1所示，式(6.2)表示的函数是向x轴方向延伸的“碗”状函数。实际上，式(6.2)的等高线呈向x轴方向延伸的椭圆状。

---

## 第 192 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-2 $\begin{array} { r } { f ( x , y ) = \frac { 1 } { 2 0 } x ^ { 2 } + y ^ { 2 } } \end{array}$ 的梯度
Context: 现在看一下式(6.2)表示的函数的梯度。如果用图表示梯度的话，则如图6-2所示。这个梯度的特征是，y轴方向上大，x轴方向上小。

如果用图表示梯度的话，则如图6-2所示。这个梯度的特征是，y轴方向上大，x轴方向上小。换句话说，就是y轴方向的坡度大，而x轴方向的坡度小。这里需要注意的是，虽然式(6.2)的最小值在(x, y)=(0,0)处，但是图6-2中的梯度在很多地方并没有指向(0, 0)。 我们来尝试对图6-1这种形状的函数应用SGD。从(x, y)=(-7.0,2.0)处(初始值)开始搜索，结果如图6-3所示。

现在看一下式(6.2)表示的函数的梯度。如果用图表示梯度的话，则如图6-2所示。这个梯度的特征是，y轴方向上大，x轴方向上小。换句话说，就是y轴方向的坡度大，而x轴方向的坡度小。这里需要注意的是，虽然式(6.2)的最小值在(x, y)=(0,0)处，但是图6-2中的梯度在很多地方并没有指向(0, 0)。

我们来尝试对图6-1这种形状的函数应用SGD。从(x, y)=(-7.0,2.0)处(初始值)开始搜索，结果如图6-3所示。

在图6-3中，SGD呈“之”字形移动。这是一个相当低效的路径。也就是说，SGD的缺点是，如果函数的形状非均向(anisotropic)，比如呈延伸状，搜索的路径就会非常低效。因此，我们需要比单纯朝梯度方向前进的SGD更聪明的方法。SGD低效的根本原因是，梯度的方向并没有指向最小值的方向。

为了改正SGD的缺点，下面我们将介绍Momentum、AdaGrad、Adam这3种方法来取代SGD。我们会简单介绍各个方法，并用数学式和Python进行实现。

---

## 第 193 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-3 基于SGD的最优化的更新路径：呈“之”字形朝最小值(0，0)移动，效率低
Context: 167 6.1.4 Momentum

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\pmb { W }  \pmb { W } + \pmb { v }\tag{6.4}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \pmb v }  \alpha { \pmb v } - \eta \frac { \partial L } { \partial { \pmb W } }\tag{6.3}
$$

6.1.4 Momentum

Momentum是“动量”的意思，和物理有关。用数学式表示Momentum方法，如下所示。

$$
{ \pmb v }  \alpha { \pmb v } - \eta \frac { \partial L } { \partial { \pmb W } }\tag{6.3}
$$

$$
\pmb { W }  \pmb { W } + \pmb { v }\tag{6.4}
$$

和前面的SGD一样，W表示要更新的权重参数， $\frac { \partial L } { \partial W }$ 表示损失函数关于W的梯度，η表示学习率。这里新出现了一个变量v，对应物理上的速度。式(6.3)表示了物体在梯度方向上受力，在这个力的作用下，物体的速度增加这一物理法则。如图6-4所示，Momentum方法给人的感觉就像是小球在地面上滚动。

---

## 第 194 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-4 Momentum：小球在斜面上滚动
Context: 第6章 与学习相关的技巧 式(6.3)中有αv这一项。在物体不受任何力时，该项承担使物体逐渐减速的任务(α设定为0.9之类的值)，对应物理上的地面摩擦或空气阻力。下面是Momentum的代码实现(源代码在 common/optimizer.py中)。

图6-4 Momentum：小球在斜面上滚动

式(6.3)中有αv这一项。在物体不受任何力时，该项承担使物体逐渐减速的任务(α设定为0.9之类的值)，对应物理上的地面摩擦或空气阻力。下面是Momentum的代码实现(源代码在 common/optimizer.py中)。



实例变量v会保存物体的速度。初始化时，v中什么都不保存，但当第一次调用update()时，v会以字典型变量的形式保存与参数结构相同的数据。剩余的代码部分就是将式(6.3)、式(6.4)写出来，很简单。

现在尝试使用Momentum解决式(6.2)的最优化问题，如图6-5所示。

图6-5中，更新路径就像小球在碗中滚动一样。和SGD相比，我们发现“之”字形的“程度”减轻了。

图6-5中，更新路径就像小球在碗中滚动一样。和SGD相比，我们发现“之”字形的“程度”减轻了。这是因为虽然x轴方向上受到的力非常小，但是一直在同一方向上受力，所以朝同一个方向会有一定的加速。反过来，虽然y轴方向上受到的力很大，但是因为交互地受到正方向和反方向的力，它们会互相抵消，所以y轴方向上的速度不稳定。因此，和SGD时的情形相比，可以更快地朝x轴方向靠近，减弱“之”字形的变动程度。

---

## 第 195 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-5 基于Momentum的最优化的更新路径
Context: 169 6.1.5 AdaGrad

6.1.5 AdaGrad

在神经网络的学习中，学习率(数学式中记为η)的值很重要。学习率过小，会导致学习花费过多时间；反过来，学习率过大，则会导致学习发散而不能正确进行。

在关于学习率的有效技巧中，有一种被称为学习率衰减(learning ratedecay)的方法，即随着学习的进行，使学习率逐渐减小。实际上，一开始“多”学，然后逐渐“少”学的方法，在神经网络的学习中经常被使用。

逐渐减小学习率的想法，相当于将“全体”参数的学习率值一起降低。而AdaGrad[6]进一步发展了这个想法，针对“一个一个”的参数，赋予其“定制”的值。

而AdaGrad[6]进一步发展了这个想法，针对“一个一个”的参数，赋予其“定制”的值。

AdaGrad会为参数的每个元素适当地调整学习率，与此同时进行学习(AdaGrad的Ada来自英文单词Adaptive，即“适当的”的意思)。下面，让我们用数学式表示AdaGrad的更新方法。

---

## 第 196 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\boldsymbol { W }  \boldsymbol { W } - \eta \frac { 1 } { \sqrt { h } } \frac { \partial L } { \partial \boldsymbol { W } }\tag{6.6}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 和前面的SGD一样，W表示要更新的权重参数， $\frac { \partial L } { \partial W }$ 表示损失函数关于W的梯度，η表示学习率。这里新出现了变量h，如式(6.5)所示，它保存了以前的所有梯度值的平方和(式(6.5)中的表示对应矩阵元素的乘法)。然后，在更新参数时，通过乘以 $\scriptstyle { \frac { 1 } { \sqrt { h } } }$ ，就可以调整学习的尺度。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { \nabla } h \gets \mathbf { \nabla } h + \frac { \partial L } { \partial W } \odot \frac { \partial L } { \partial W }\tag{6.5}
$$

[图像描述] part02_7dbf90d72c7982245b56e77f22ff91245c21e6a2be64ad344010d3fbdfd235f3.jpg

Black-and-white image showing a solid dark bird silhouette inside a thin square outline. The bird faces left, with a rounded head, long pointed beak, plump body, long tail angling down to the right, and two thin legs with splayed feet near the bottom edge; parts of the feet overlap the square border. No visible text, labels, diagrams, tables, or logos. The image functions as a simple icon or clipart-style silhouette, likely representing a crow, raven, or similar corvid-like bird.

然后，在更新参数时，通过乘以 $\scriptstyle { \frac { 1 } { \sqrt { h } } }$ ，就可以调整学习的尺度。这意味着，参数的元素中变动较大(被大幅更新)的元素的学习率将变小。也就是说，可以按参数的元素进行学习率衰减，使变动大的参数的学习率逐渐减小。 AdaGrad会记录过去所有梯度的平方和。因此，学习越深入，更新的幅度就越小。实际上，如果无止境地学习，更新量就会变为0，完全不再更新。为了改善这个问题，可以使用RMSProp[7]方法。

实际上，如果无止境地学习，更新量就会变为0，完全不再更新。为了改善这个问题，可以使用RMSProp[7]方法。RMSProp方法并不是将过去所有的梯度一视同仁地相加，而是逐渐地遗忘过去的梯度，在做加法运算时将新梯度的信息更多地反映出来。这种操作从专业上讲，称为“指数移动平均”，呈指数函数式地减小过去的梯度的尺度。

$$
\mathbf { \nabla } h \gets \mathbf { \nabla } h + \frac { \partial L } { \partial W } \odot \frac { \partial L } { \partial W }\tag{6.5}
$$

$$
\boldsymbol { W }  \boldsymbol { W } - \eta \frac { 1 } { \sqrt { h } } \frac { \partial L } { \partial \boldsymbol { W } }\tag{6.6}
$$

和前面的SGD一样，W表示要更新的权重参数， $\frac { \partial L } { \partial W }$ 表示损失函数关于W的梯度，η表示学习率。这里新出现了变量h，如式(6.5)所示，它保存了以前的所有梯度值的平方和(式(6.5)中的表示对应矩阵元素的乘法)。然后，在更新参数时，通过乘以 $\scriptstyle { \frac { 1 } { \sqrt { h } } }$ ，就可以调整学习的尺度。这意味着，参数的元素中变动较大(被大幅更新)的元素的学习率将变小。

这意味着，参数的元素中变动较大(被大幅更新)的元素的学习率将变小。也就是说，可以按参数的元素进行学习率衰减，使变动大的参数的学习率逐渐减小。



AdaGrad会记录过去所有梯度的平方和。因此，学习越深入，更新的幅度就越小。实际上，如果无止境地学习，更新量就会变为0，完全不再更新。为了改善这个问题，可以使用RMSProp[7]方法。RMSProp方法并不是将过去所有的梯度一视同仁地相加，而是逐渐地遗忘过去的梯度，在做加法运算时将新梯度的信息更多地反映出来。这种操作从专业上讲，称为“指数移动平均”，呈指数函数式地减小过去的梯度的尺度。

现在来实现AdaGrad。AdaGrad的实现过程如下所示(源代码在common/optimizer.py中)。

---

## 第 197 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-6 基于AdaGrad的最优化的更新路径
Context: 现在，让我们试着使用AdaGrad解决式(6.2)的最优化问题，结果如图6-6所示。 由图6-6的结果可知，函数的取值高效地向着最小值移动。由于y轴方向上的梯度较大，因此刚开始变动较大，但是后面会根据这个较大的变动按比例进行调整，减小更新的步伐。因此，y轴方向上的更新程度被减弱，“之”字形的变动程度有所衰减。

这里需要注意的是，最后一行加上了微小值1e-7。这是为了防止当self.h[key]中有0时，将0用作除数的情况。在很多深度学习的框架中，这个微小值也可以设定为参数，但这里我们用的是1e-7这个固定值。

现在，让我们试着使用AdaGrad解决式(6.2)的最优化问题，结果如图6-6所示。

由图6-6的结果可知，函数的取值高效地向着最小值移动。由于y轴方向上的梯度较大，因此刚开始变动较大，但是后面会根据这个较大的变动按比例进行调整，减小更新的步伐。因此，y轴方向上的更新程度被减弱，“之”字形的变动程度有所衰减。

6.1.6 Adam

Momentum参照小球在碗中滚动的物理规则进行移动，AdaGrad为参数的每个元素适当地调整更新步伐。如果将这两个方法融合在一起会怎么样呢？这就是Adam[8]方法的基本思路①。

---

## 第 198 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-7 基于Adam的最优化的更新路径
Context: 现在，我们试着使用Adam解决式(6.2)的最优化问题，结果如图6-7所示。 在图6-7中，基于Adam的更新过程就像小球在碗中滚动一样。虽然Momentun也有类似的移动，但是相比之下，Adam的小球左右摇晃的程度有所减轻。这得益于学习的更新程度被适当地调整了。

Adam是2015年提出的新方法。它的理论有些复杂，直观地讲，就是融合了Momentum和AdaGrad的方法。通过组合前面两个方法的优点，有望实现参数空间的高效搜索。此外，进行超参数的“偏置校正”也是Adam的特征。这里不再进行过多的说明，详细内容请参考原作者的论文8]。关于Python的实现，common/optimizer.py中将其实现为了Adam类，有兴趣的读者可以参考。

现在，我们试着使用Adam解决式(6.2)的最优化问题，结果如图6-7所示。



在图6-7中，基于Adam的更新过程就像小球在碗中滚动一样。虽然Momentun也有类似的移动，但是相比之下，Adam的小球左右摇晃的程度有所减轻。这得益于学习的更新程度被适当地调整了。

①这里关于Adam方法的说明只是一个直观的说明，并不完全正确。详细内容请参考原作者的论文。

---

## 第 199 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: Adam会设置3个超参数。一个是学习率(论文中以α出现)，另外两个是一次 momentum 系数 $\beta _ { 1 }$ 和二次 momentum 系数 $\beta _ { 2 } { \mathrm { \Omega } }$ 。根据论文，标准的设定值是 $\beta _ { 1 }$ 为0.9， $\beta _ { 2 }$ 为0.999。设置了这些值后，大多数情况下都能顺利运行。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-8 最优化方法的比较：SGD、Momentum、AdaGrad、Adam
Context: ①这里关于Adam方法的说明只是一个直观的说明，并不完全正确。详细内容请参考原作者的论文。

[图像描述] part02_b4d851004e94da0b13fc5348ab1359731b4cba59e58127a7413080797ff87191.jpg

Black silhouette of a bird, resembling a crow or raven, enclosed in a thin black rectangular frame on a white background. The bird is shown in profile facing right, with a pointed beak, rounded head and body, long tail extending diagonally to the lower right, and two thin legs with spread toes near the bottom edge. The figure is a solid dark shape with no internal feather or facial detail. No visible text, labels, or OCR. The image functions as a simple outline/silhouette diagram useful for shape recognition or bird-identification discussion.

Adam会设置3个超参数。一个是学习率(论文中以α出现)，另外两个是一次 momentum 系数 $\beta _ { 1 }$ 和二次 momentum 系数 $\beta _ { 2 } { \mathrm { \Omega } }$ 。根据论文，标准的设定值是 $\beta _ { 1 }$ 为0.9， $\beta _ { 2 }$ 为0.999。设置了这些值后，大多数情况下都能顺利运行。

6.1.7 使用哪种更新方法呢

到目前为止，我们已经学习了4种更新参数的方法。这里我们来比较一下这4种方法(源代码在ch06/optimizer\_compare\_naive.py中)。

如图6-8所示，根据使用的方法不同，参数更新的路径也不同。只看这个图的话，AdaGrad似乎是最好的，不过也要注意，结果会根据要解决的问题而变。并且，很显然，超参数(学习率等)的设定值不同，结果也会发生变化。

---

## 第 200 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-9 基于MNIST数据集的4种更新方法的比较：横轴表示学习的迭代次数(iteration)，纵轴表示损失函数的值(loss)
Context: 我们以手写数字识别为例，比较前面介绍的SGD、Momentum、AdaGrad、Adam这4种方法，并确认不同的方法在学习进展上有多大程度的差异。

先来看一下结果，如图6-9所示(源代码在ch06/optimizer\_compare\_mnist.py中)。 这个实验以一个5层神经网络为对象，其中每层有100个神经元。激活函数使用的是ReLU。

上面我们介绍了SGD、Momentum、AdaGrad、Adam这4种方法，那么用哪种方法好呢？非常遗憾，(目前)并不存在能在所有问题中都表现良好的方法。这4种方法各有各的特点，都有各自擅长解决的问题和不擅长解决的问题。

很多研究中至今仍在使用 $\mathrm { S G D _ { c } }$ Momentum和AdaGrad也是值得一试的方法。最近，很多研究人员和技术人员都喜欢用Adam。本书将主要使用SGD或者Adam，读者可以根据自己的喜好多多尝试。

6.1.8 基于MNIST数据集的更新方法的比较

我们以手写数字识别为例，比较前面介绍的SGD、Momentum、AdaGrad、Adam这4种方法，并确认不同的方法在学习进展上有多大程度的差异。先来看一下结果，如图6-9所示(源代码在ch06/optimizer\_compare\_mnist.py中)。

这个实验以一个5层神经网络为对象，其中每层有100个神经元。激活函数使用的是ReLU。

---

## 第 201 页

从图6-9的结果中可知，与SGD相比，其他3种方法学习得更快，而且速度基本相同，仔细看的话，AdaGrad的学习进行得稍微快一点。这个实验需要注意的地方是，实验结果会随学习率等超参数、神经网络的结构(几层深等)的不同而发生变化。不过，一般而言，与SGD相比，其他3种方法可以学习得更快，有时最终的识别精度也更高。

6.2 权重的初始值

在神经网络的学习中，权重的初始值特别重要。实际上，设定什么样的权重初始值，经常关系到神经网络的学习能否成功。本节将介绍权重初始值的推荐值，并通过实验确认神经网络的学习是否会快速进行。

6.2.

本节将介绍权重初始值的推荐值，并通过实验确认神经网络的学习是否会快速进行。

6.2.1 可以将权重初始值设为0吗

后面我们会介绍抑制过拟合、提高泛化能力的技巧—权值衰减(weightdecay)。简单地说，权值衰减就是一种以减小权重参数的值为目的进行学习的方法。通过减小权重参数的值来抑制过拟合的发生。

如果想减小权重的值，一开始就将初始值设为较小的值才是正途。实际上，在这之前的权重初始值都是像0.01\*np.random.randn(10，100)这样，使用由高斯分布生成的值乘以0.01后得到的值(标准差为0.01的高斯分布)。

如果我们把权重初始值全部设为0以减小权重的值，会怎么样呢？从结论来说，将权重初始值设为0不是一个好主意。

从结论来说，将权重初始值设为0不是一个好主意。事实上，将权重初始值设为0的话，将无法正确进行学习。

为什么不能将权重初始值设为0呢？严格地说，为什么不能将权重初始值设成一样的值呢？这是因为在误差反向传播法中，所有的权重值都会进行相同的更新。比如，在2层神经网络中，假设第1层和第2层的权重为 $0 _ { \circ }$ 这样一来，正向传播时，因为输入层的权重为0，所以第2层的神经元全部会被传递相同的值。第2层的神经元中全部输入相同的值，这意味着反向传播时第2层的权重全部都会进行相同的更新(回忆一下“乘法节点的反向传播”

---

## 第 202 页

的内容)。因此，权重被更新为相同的值，并拥有了对称的值(重复的值)。这使得神经网络拥有许多不同的权重的意义丧失了。为了防止“权重均一化”(严格地讲，是为了瓦解权重的对称结构)，必须随机生成初始值。

6.2.2 隐藏层的激活值的分布

观察隐藏层的激活值①(激活函数的输出数据)的分布，可以获得很多启发。这里，我们来做一个简单的实验，观察权重初始值是如何影响隐藏层的激活值的分布的。这里要做的实验是，向一个5层神经网络(激活函数使用sigmoid函数)传入随机生成的输入数据，用直方图绘制各层激活值的数据分布。这个实验参考了斯坦福大学的课程CS231n[5]。

这个实验参考了斯坦福大学的课程CS231n[5]。

进行实验的源代码在ch06/weight\_init\_activation\_histogram.py中，下面展示部分代码。



①这里我们将激活函数的输出数据称为“激活值”，但是有的文献中会将在层之间流动的数据也称为“激活值”。

---

## 第 203 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-10 使用标准差为1的高斯分布作为权重初始值时的各层激活值的分布
Context: 运行这段代码后，可以得到图6-10的直方图。 从图6-10可知，各层的激活值呈偏向0和1的分布。这里使用的sigmoid函数是S型函数，随着输出不断地靠近0(或者靠近1)，它的导数的值逐渐接近0。

这里使用的sigmoid函数是S型函数，随着输出不断地靠近0(或者靠近1)，它的导数的值逐渐接近0。因此，偏向0和1的数据分布会造成反向传播中梯度的值不断变小，最后消失。这个问题称为梯度消失(gradient vanishing)。层次加深的深度学习中，梯度消失的问题可能会更加严重。

这里假设神经网络有5层，每层有100个神经元。然后，用高斯分布随机生成1000个数据作为输入数据，并把它们传给5层神经网络。激活函数使用sigmoid函数，各层的激活值的结果保存在activations变量中。这个代码段中需要注意的是权重的尺度。虽然这次我们使用的是标准差为1的高斯分布，但实验的目的是通过改变这个尺度(标准差)，观察激活值的分布如何变化。现在，我们将保存在activations中的各层数据画成直方图。



运行这段代码后，可以得到图6-10的直方图。

运行这段代码后，可以得到图6-10的直方图。



从图6-10可知，各层的激活值呈偏向0和1的分布。这里使用的sigmoid函数是S型函数，随着输出不断地靠近0(或者靠近1)，它的导数的值逐渐接近0。因此，偏向0和1的数据分布会造成反向传播中梯度的值不断变小，最后消失。这个问题称为梯度消失(gradient vanishing)。层次加深的深度学习中，梯度消失的问题可能会更加严重。

下面，将权重的标准差设为0.01，进行相同的实验。实验的代码只需要把设定权重初始值的地方换成下面的代码即可。

---

## 第 204 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-11 使用标准差为0.01的高斯分布作为权重初始值时的各层激活值的分布
Context: 来看一下结果。使用标准差为0.01的高斯分布时，各层的激活值的分布如图6-11所示。 这次呈集中在0.5附近的分布。因为不像刚才的例子那样偏向0和1，所以不会发生梯度消失的问题。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 这次呈集中在0.5附近的分布。因为不像刚才的例子那样偏向0和1，所以不会发生梯度消失的问题。但是，激活值的分布有所偏向，说明在表现力上会有很大问题。为什么这么说呢？因为如果有多个神经元都输出几乎相同的值，那它们就没有存在的意义了。比如，如果100个神经元都输出几乎相同的值，那么也可以由1个神经元来表达基本相同的事情。

[图像描述] part02_f24467eabec1f1e05af037a50c9f43dc7e36b1d33d8fa28e687024bed0de2787.jpg

This image displays a grey silhouette of a scorpion centered within a thin, square border. 

**Visible details:** The scorpion is shown from a top-down perspective, with its characteristic curved, segmented tail arched over its back. Its two large pincers (pedipalps) extend toward the lower right, and several walking legs are visible on its left and lower sides. There is no visible text, OCR, labels, or legend.

**Main subject and technical meaning:** The subject is a stylized arachnid, specifically a scorpion. The silhouette emphasizes the body plan—cephalothorax, segmented abdomen, and venomous telson (stinger) at the tail tip. This graphic style is typical of icons, logos, or simplified diagrams used in biology or zoology education to represent the order Scorpiones. It lacks enough specific detail to identify a particular species, but it clearly illustrates the general anatomy of a scorpion.

5附近的分布。因为不像刚才的例子那样偏向0和1，所以不会发生梯度消失的问题。但是，激活值的分布有所偏向，说明在表现力上会有很大问题。为什么这么说呢？因为如果有多个神经元都输出几乎相同的值，那它们就没有存在的意义了。比如，如果100个神经元都输出几乎相同的值，那么也可以由1个神经元来表达基本相同的事情。因此，激活值在分布上有所偏向会出现“表现力受限”的问题。

比如，如果100个神经元都输出几乎相同的值，那么也可以由1个神经元来表达基本相同的事情。因此，激活值在分布上有所偏向会出现“表现力受限”的问题。 各层的激活值的分布都要求有适当的广度。为什么呢？因为通过在各层间传递多样性的数据，神经网络可以进行高效的学习。反过来，如果传递的是有所偏向的数据，就会出现梯度消失或者“表现力受限”的问题，导致学习可能无法顺利进行。

来看一下结果。使用标准差为0.01的高斯分布时，各层的激活值的分布如图6-11所示。



这次呈集中在0.5附近的分布。因为不像刚才的例子那样偏向0和1，所以不会发生梯度消失的问题。但是，激活值的分布有所偏向，说明在表现力上会有很大问题。为什么这么说呢？因为如果有多个神经元都输出几乎相同的值，那它们就没有存在的意义了。比如，如果100个神经元都输出几乎相同的值，那么也可以由1个神经元来表达基本相同的事情。因此，激活值在分布上有所偏向会出现“表现力受限”的问题。



各层的激活值的分布都要求有适当的广度。为什么呢？因为通过在各层间传递多样性的数据，神经网络可以进行高效的学习。

为什么呢？因为通过在各层间传递多样性的数据，神经网络可以进行高效的学习。反过来，如果传递的是有所偏向的数据，就会出现梯度消失或者“表现力受限”的问题，导致学习可能无法顺利进行。

接着，我们尝试使用Xavier Glorot等人的论文9中推荐的权重初始值(俗称“Xavier初始值”)。现在，在一般的深度学习框架中，Xavier初始值已被作为标准使用。比如，Caffe框架中，通过在设定权重初始值时赋予xavier参数，就可以使用Xavier初始值。

Xavier的论文中，为了使各层的激活值呈现出具有相同广度的分布，推导了合适的权重尺度。

Xavier的论文中，为了使各层的激活值呈现出具有相同广度的分布，推导了合适的权重尺度。推导出的结论是，如果前一层的节点数为n，则初始值使用标准差为 $\scriptstyle { \frac { 1 } { \sqrt { n } } }$ 的分布①(图6-12)。

---

## 第 205 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-12 Xavier初始值：与前一层有n个节点连接时，初始值使用标准差为 $\scriptstyle { \frac { 1 } { \sqrt { n } } }$ 的分布
Context: 使用Xavier初始值后，前一层的节点数越多，要设定为目标节点的初始值的权重尺度就越小。现在，我们使用Xavier初始值进行实验。

sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathsf { n o d e \_ n u m } = 1 \Theta \Theta \mathrm { \# ~ \# ~ \frac { \partial } { \partial \mathrm { f } } \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ } } \\ & { \mathsf { w } = \mathsf { n p } \cdot \mathsf { r a n d o m } \cdot \mathsf { r a n d n } ( \mathsf { n o d e \_ n u m } , \mathsf { n u m } , \mathsf { n o d e

现在，我们使用Xavier初始值进行实验。进行实验的代码只需要将设定权重初始值的地方换成如下内容即可(因为此处所有层的节点数都是100，所以简化了实现)。

图6-12 Xavier初始值：与前一层有n个节点连接时，初始值使用标准差为 $\scriptstyle { \frac { 1 } { \sqrt { n } } }$ 的分布

使用Xavier初始值后，前一层的节点数越多，要设定为目标节点的初始值的权重尺度就越小。现在，我们使用Xavier初始值进行实验。进行实验的代码只需要将设定权重初始值的地方换成如下内容即可(因为此处所有层的节点数都是100，所以简化了实现)。

进行实验的代码只需要将设定权重初始值的地方换成如下内容即可(因为此处所有层的节点数都是100，所以简化了实现)。

$$
\begin{array} { r l } & { \mathsf { n o d e \_ n u m } = 1 \Theta \Theta \mathrm { \# ~ \# ~ \frac { \partial } { \partial \mathrm { f } } \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ \mathrm { \# } ~ } } \\
 & { \mathsf { w } = \mathsf { n p } \cdot \mathsf { r a n d o m } \cdot \mathsf { r a n d n } ( \mathsf { n o d e \_ n u m } , \mathsf { n u m } , \mathsf { n o d e \_ n u m } ) / \mathsf { n p } . \mathsf { n p } .

\mathsf { n u m } , \mathsf { n o d e \_ n u m } ) / \mathsf { n p } . \mathsf { n p } . \mathsf { s q r t } ( \mathsf { n o d e \_ n u m } ) } \end{array}
$$

使用Xavier初始值后的结果如图6-13所示。从这个结果可知，越是后面的层，图像变得越歪斜，但是呈现了比之前更有广度的分布。因为各层间传递的数据有适当的广度，所以sigmoid函数的表现力不受限制，有望进行高效的学习。

①Xavier的论文中提出的设定值，不仅考虑了前一层的输入节点数量，还考虑了下一层的输出节点数量。但是，Caffe等框架的实现中进行了简化，只使用了这里所说的前一层的输入节点进行计算。

---

## 第 206 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 图6-13的分布中，后面的层的分布呈稍微歪斜的形状。如果用tanh函数(双曲线函数)代替sigmoid函数，这个稍微歪斜的问题就能得到改善。实际上，使用tanh函数后，会呈漂亮的吊钟型分布。tanh函数和sigmoid函数同是S型曲线函数，但tanh函数是关于原点(0,0)对称的S型曲线，而sigmoid函数是关于 $( x , y ) { = } ( 0 , 0 . 5 )$ 对称的S型曲线。众所周知，用作激活函数的函数最好具有关于原点对称的性质。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-13 使用Xavier初始值作为权重初始值时的各层激活值的分布
Context: ①Xavier的论文中提出的设定值，不仅考虑了前一层的输入节点数量，还考虑了下一层的输出节点数量。但是，Caffe等框架的实现中进行了简化，只使用了这里所说的前一层的输入节点进行计算。

[图像描述] part02_9640566de9c2562e12b3201e96dc278349ce543a5945f484f44d821c56ae8817.jpg

A solid black silhouette of a bird—likely a crow, raven, or similar corvid—standing in profile inside a thin rectangular frame. The bird’s rounded head is at the upper left, with the beak projecting to the right; its body is upright, tail slopes down to the lower right, and two thin legs with splayed feet rest on the bottom edge of the frame. No interior plumage details are shown. There is no visible text or OCR content. The image functions as a simple bird-shape icon/silhouette; in an educational or technical context it could illustrate general corvid form or serve as a logo/graphic, but no specific species label is present.

图6-13的分布中，后面的层的分布呈稍微歪斜的形状。如果用tanh函数(双曲线函数)代替sigmoid函数，这个稍微歪斜的问题就能得到改善。实际上，使用tanh函数后，会呈漂亮的吊钟型分布。tanh函数和sigmoid函数同是S型曲线函数，但tanh函数是关于原点(0,0)对称的S型曲线，而sigmoid函数是关于 $( x , y ) { = } ( 0 , 0 . 5 )$ 对称的S型曲线。众所周知，用作激活函数的函数最好具有关于原点对称的性质。

6.2.3 ReLU的权重初始值

Xavier初始值是以激活函数是线性函数为前提而推导出来的。因为sigmoid函数和tanh函数左右对称，且中央附近可以视作线性函数，所以适合使用Xavier初始值。

因为sigmoid函数和tanh函数左右对称，且中央附近可以视作线性函数，所以适合使用Xavier初始值。但当激活函数使用ReLU时，一般推荐使用ReLU专用的初始值，也就是KaimingHe等人推荐的初始值，也称为“He初始值”[10]。当前一层的节点数为n时，He初始值使用标准差为 $\sqrt { \frac { 2 } { n } }$ 的高斯分布。当Xavier初始值是 $\textstyle { \sqrt { \frac { 1 } { n } } }$ 时，(直观上)可以解释为，因为ReLU的负值区域的值为0，为了使它更有广度，所以需要2倍的系数。

现在来看一下激活函数使用ReLU时激活值的分布。我们给出了3个实验的结果(图6-14)，依次是权重初始值为标准差是0.01的高斯分布(下文简写为 $\ " \mathrm { s t d } = 0 .

01的高斯分布(下文简写为 $\ " \mathrm { s t d } = 0 . 0 1 \ " )$ 时、初始值为Xavier初始值时、初始值为ReLU专用的“He初始值”时的结果。

---

## 第 207 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 权重初始值为标准差是0.01的高斯分布时
Context: 181

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 激活值的分布。我们给出了3个实验的结果(图6-14)，依次是权重初始值为标准差是0.01的高斯分布(下文简写为 $\ " \mathrm { s t d } = 0 . 0 1 \ " )$ 时、初始值为Xavier初始值时、初始值为ReLU专用的“He初始值”时的结果。 权重初始值为标准差是0.01的高斯分布时 图6-14 激活函数使用ReLU时，不同权重初始值的激活值分布的变化 观察实验结果可知，当 $\mathrm { \ " { s t d } } = 0 .

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-14 激活函数使用ReLU时，不同权重初始值的激活值分布的变化
Context: 观察实验结果可知，当 $\mathrm { \ " { s t d } } = 0 . 0 1 \mathrm { \ " { s } }$ 时，各层的激活值非常小①。神经网络上传递的是非常小的值，说明逆向传播时权重的梯度也同样很小。这是很严重的问题，实际上学习基本上没有进展。

[图像描述] part02_34b6ae7f02cbd127ac0c802f27bd1bc197c1a81b8d6b2f7c6aa60c9a0dc9ff8f.jpg

The image shows five side-by-side histograms labeled “1-layer,” “2-layer,” “3-layer,” “4-layer,” and “5-layer.” Each panel has a vertical axis with tick labels from 0 to 7000 and a horizontal axis from 0.0 to 1.0 in increments of 0.2. Gray bars display distributions that become increasingly concentrated near 0.0 as depth increases: the 1-layer panel is relatively broad, while the 4-layer and 5-layer panels decline sharply toward higher x-values. A Chinese caption below reads “权重初始值为 Xavier 初始值时,” meaning “when the weight initial values are Xavier initialization.” The figure illustrates how layer-wise distributions change with network depth under Xavier initialization, relevant to discussions of activation/value distributions and signal propagation in deep networks.

0 1 \mathrm { \ " { s } }$ 时，各层的激活值非常小①。神经网络上传递的是非常小的值，说明逆向传播时权重的梯度也同样很小。这是很严重

观察实验结果可知，当 $\mathrm { \ " { s t d } } = 0 . 0 1 \mathrm { \ " { s } }$ 时，各层的激活值非常小①。神经网络上传递的是非常小的值，说明逆向传播时权重的梯度也同样很小。这是很严重的问题，实际上学习基本上没有进展。

①各层激活值的分布平均值如下。1层：0.0396,2层：0.00290,3层：0.000197,4层：1.32e-5,5层：9.46e-7。

---

## 第 208 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-15 基于MNIST数据集的权重初始值的比较：横轴是学习的迭代次数(iterations)，纵轴是损失函数的值(loss)
Context: 下面通过实际的数据，观察不同的权重初始值的赋值方法会在多大程度上影响神经网络的学习。这里，我们基于 $\mathrm { s t d } = 0 .

0 1$ 、Xavier初始值、He初始值进行实验(源代码在ch06/weight\_init\_compare.py中)。先来看一下结果，如图6-15所示。 6.2 权重的初始值

接下来是初始值为Xavier初始值时的结果。在这种情况下，随着层的加深，偏向一点点变大。实际上，层加深后，激活值的偏向变大，学习时会出现梯度消失的问题。而当初始值为He初始值时，各层中分布的广度相同。由于即便层加深，数据的广度也能保持不变，因此逆向传播时，也会传递合适的值。

总结一下，当激活函数使用ReLU时，权重初始值使用He初始值，当激活函数为sigmoid或tanh等S型曲线函数时，初始值使用Xavier初始值。这是目前的最佳实践。

6.2.4 基于MNIST数据集的权重初始值的比较

下面通过实际的数据，观察不同的权重初始值的赋值方法会在多大程度上影响神经网络的学习。这里，我们基于 $\mathrm { s t d } = 0 .

0 1$ 、Xavier初始值、He初始值进行实验(源代码在ch06/weight\_init\_compare.py中)。先来看一下结果，如图6-15所示。

---

## 第 209 页

这个实验中，神经网络有5层，每层有100个神经元，激活函数使用的是ReLU。从图6-15的结果可知， $\mathrm { s t d } = 0 . 0 1$ 时完全无法进行学习。这和刚才观察到的激活值的分布一样，是因为正向传播中传递的值很小(集中在0附近的数据)。因此，逆向传播时求到的梯度也很小，权重几乎不进行更新。相反，当权重初始值为Xavier初始值和He初始值时，学习进行得很顺利。并且，我们发现He初始值时的学习进度更快一些。

综上，在神经网络的学习中，权重初始值非常重要。很多时候权重初始值的设定关系到神经网络的学习能否成功。

很多时候权重初始值的设定关系到神经网络的学习能否成功。权重初始值的重要性容易被忽视，而任何事情的开始(初始值)总是关键的，因此在结束本节之际，再次强调一下权重初始值的重要性。

6.3 Batch Normalization

在上一节，我们观察了各层的激活值分布，并从中了解到如果设定了合适的权重初始值，则各层的激活值分布会有适当的广度，从而可以顺利地进行学习。那么，为了使各层拥有适当的广度，“强制性”地调整激活值的分布会怎样呢？实际上，Batch Normalization[11]方法就是基于这个想法而产生的。

6.3.1 Batch Normalization 的算法

Batch Normalization(下文简称 Batch Norm)是2015年提出的方法。

6.3.1 Batch Normalization 的算法

Batch Normalization(下文简称 Batch Norm)是2015年提出的方法。BatchNorm虽然是一个问世不久的新方法，但已经被很多研究人员和技术人员广泛使用。实际上，看一下机器学习竞赛的结果，就会发现很多通过使用这个方法而获得优异结果的例子。

为什么Batch Norm这么惹人注目呢？因为Batch Norm有以下优点。

● 可以使学习快速进行(可以增大学习率)。

● 不那么依赖初始值(对于初始值不用那么神经质)。

● 抑制过拟合(降低Dropout 等的必要性)。

---

## 第 210 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \mu _ { B } \gets \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } } \\
 { \displaystyle \sigma _ { B } ^ { 2 } \gets \frac { 1 } { m } \sum _ { i = 1 } ^ { m } ( x _ { i } - \mu _ { B } ) ^ { 2 } } \\
 { \displaystyle \hat { x } _ { i } \gets \frac { x _ { i } - \mu _ { B } } { \sqrt { \sigma _ { B } ^ { 2 } + \varepsilon } } } \end{array}\tag{6.7}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-16 使用了Batch Normalization的神经网络的例子(Batch Norm层的背景为灰色)
Context: 如前所述，BatchNorm的思路是调整各层的激活值分布使其拥有适当的广度。为此，要向神经网络中插入对数据分布进行正规化的层，即BatchNormalization层(下文简称Batch Norm层)，如图6-16所示。 Batch Norm，顾名思义，以进行学习时的mini-batch为单位，按mini-batch进行正规化。

Batch Norm，顾名思义，以进行学习时的mini-batch为单位，按mini-batch进行正规化。具体而言，就是进行使数据分布的均值为0、方差为1的正规化。用数学式表示的话，如下所示。

考虑到深度学习要花费很多时间，第一个优点令人非常开心。另外，后两点也可以帮我们消除深度学习的学习中的很多烦恼。

如前所述，BatchNorm的思路是调整各层的激活值分布使其拥有适当的广度。为此，要向神经网络中插入对数据分布进行正规化的层，即BatchNormalization层(下文简称Batch Norm层)，如图6-16所示。

图6-16 使用了Batch Normalization的神经网络的例子(Batch Norm层的背景为灰色)

Batch Norm，顾名思义，以进行学习时的mini-batch为单位，按mini-batch进行正规化。具体而言，就是进行使数据分布的均值为0、方差为1的正规化。用数学式表示的话，如下所示。

具体而言，就是进行使数据分布的均值为0、方差为1的正规化。用数学式表示的话，如下所示。

$$
\begin{array} { l } { \displaystyle \mu _ { B } \gets \frac { 1 } { m } \sum _ { i = 1 } ^ { m } x _ { i } } \\
 { \displaystyle \sigma _ { B } ^ { 2 } \gets \frac { 1 } { m } \sum _ { i = 1 } ^ { m } ( x _ { i } - \mu _ { B } ) ^ { 2 } } \\
 { \displaystyle \hat { x } _ { i } \gets \frac { x _ { i } - \mu _ { B } } { \sqrt { \sigma _ { B } ^ { 2 } + \varepsilon } } } \end{array}\tag{6.7}
$$

这里对mini-batch的m个输入数据的集合 $B = \{ x _ { 1 } , x _ { 2 } , \cdot \cdot \cdot , x _ { m } \}$ 求均值$\mu _ { B }$ 和方差 $\sigma _ { B } ^ { 2 }$ 。

\cdot \cdot \cdot , x _ { m } \}$ 求均值$\mu _ { B }$ 和方差 $\sigma _ { B } ^ { 2 }$ 。然后，对输入数据进行均值为0、方差为1(合适的分布)的正规化。式(6.7)中的ε是一个微小值(比如，10e-7等)，它是为了防止出现除以0的情况。

式(6.7)所做的是将mini-batch的输入数据 $\{ x _ { 1 } , x _ { 2 } , \ldots , x _ { m } \}$ 变换为均值为0、方差为1的数据 $\{ \hat { x } _ { 1 } , \hat { x } _ { 2 } , \dotsb , \hat { x } _ { m } \}$ ，非常简单。通过将这个处理插入到激活函数的前面(或者后面)①，可以减小数据分布的偏向。

---

## 第 211 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y _ { i } \gets \gamma \hat { x } _ { i } + \beta\tag{6.8}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-17 Batch Normalization的计算图(引用自文献[13])
Context: 上面就是BatchNorm的算法。这个算法是神经网络上的正向传播。如果使用第5章介绍的计算图，BatchNorm可以表示为图6-17。 BatchNorm的反向传播的推导有些复杂，这里我们不进行介绍。不过如果使用图6-17的计算图来思考的话，BatchNorm的反向传播或许也能比较轻松地推导出来。Frederik Kratzert的博客“Understanding the backwardpass through Batch Normalization Layer”[13]里有详细说明，感兴趣的读者可以参考一下。

接着，BatchNorm层会对正规化后的数据进行缩放和平移的变换，用数学式可以如下表示。

$$
y _ { i } \gets \gamma \hat { x } _ { i } + \beta\tag{6.8}
$$

这里， $\gamma$ 和 $\beta$ 是参数。一开始 $\gamma = 1$ $\beta = 0$ ，然后再通过学习调整到合适的值。

上面就是BatchNorm的算法。这个算法是神经网络上的正向传播。如果使用第5章介绍的计算图，BatchNorm可以表示为图6-17。

图6-17 Batch Normalization的计算图(引用自文献[13])

BatchNorm的反向传播的推导有些复杂，这里我们不进行介绍。不过如果使用图6-17的计算图来思考的话，BatchNorm的反向传播或许也能比较轻松地推导出来。Frederik Kratzert的博客“Understanding the backwardpass through Batch Normalization Layer”[13]里有详细说明，感兴趣的读者可以参考一下。

6.3.

Frederik Kratzert的博客“Understanding the backwardpass through Batch Normalization Layer”[13]里有详细说明，感兴趣的读者可以参考一下。

6.3.2 Batch Normalization的评估

现在我们使用BatchNorm层进行实验。首先，使用MNIST数据集，

①文献[11]、文献[12]等中有讨论(做过实验)应该把Batch Normalization插入到激活函数的前面还是后面。

---

## 第 212 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-18 基于Batch Norm的效果：使用Batch Norm后，学习进行得更快了
Context: 观察使用Batch Norm层和不使用Batch Norm层时学习的过程会如何变化(源代码在ch06/batch\_norm\_test.py中)，结果如图6-18所示。 从图6-18的结果可知，使用BatchNorm后，学习进行得更快了。接着，给予不同的初始值尺度，观察学习的过程如何变化。图6-19是权重初始值的标准差为各种不同的值时的学习过程图。

观察使用Batch Norm层和不使用Batch Norm层时学习的过程会如何变化(源代码在ch06/batch\_norm\_test.py中)，结果如图6-18所示。



从图6-18的结果可知，使用BatchNorm后，学习进行得更快了。接着，给予不同的初始值尺度，观察学习的过程如何变化。图6-19是权重初始值的标准差为各种不同的值时的学习过程图。

我们发现，几乎所有的情况下都是使用BatchNorm时学习进行得更快。同时也可以发现，实际上，在不使用BatchNorm的情况下，如果不赋予一个尺度好的初始值，学习将完全无法进行。

综上，通过使用BatchNorm，可以推动学习的进行。并且，对权重初始值变得健壮(“对初始值健壮”表示不那么依赖初始值)。BatchNorm具备了如此优良的性质，一定能应用在更多场合中。

---

## 第 213 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-19 图中的实线是使用了Batch Norm时的结果，虚线是没有使用Batch Norm时的结果：图的标题处标明了权重初始值的标准差
Context: 187 6.4 正则化

6.4 正则化

机器学习的问题中，过拟合是一个很常见的问题。过拟合指的是只能拟合训练数据，但不能很好地拟合不包含在训练数据中的其他数据的状态。机器学习的目标是提高泛化能力，即便是没有包含在训练数据里的未观测数据，也希望模型可以进行正确的识别。我们可以制作复杂的、表现力强的模型，但是相应地，抑制过拟合的技巧也很重要。

---

## 第 214 页

6.4.1 过拟合

发生过拟合的原因，主要有以下两个。

● 模型拥有大量参数、表现力强。

● 训练数据少。

这里，我们故意满足这两个条件，制造过拟合现象。为此，要从MNIST数据集原本的60000个训练数据中只选定300个，并且，为了增加网络的复杂度，使用7层网络(每层有100个神经元，激活函数为ReLU)。

下面是用于实验的部分代码(对应文件在ch06/overfit\_weight\_decay.py中)。首先是用于读入数据的代码。



接着是进行训练的代码。和之前的代码一样，按epoch分别算出所有训练数据和所有测试数据的识别精度。

---

## 第 215 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-20 训练数据(train)和测试数据(test)的识别精度的变化
Context: train\_acc\_list和test\_acc\_list中以epoch为单位(看完了所有训练数据的单位)保存识别精度。现在，我们将这些列表(train\_acc\_list、test\_acc\_list)绘成图，结果如图6-20所示。 190

train\_acc\_list和test\_acc\_list中以epoch为单位(看完了所有训练数据的单位)保存识别精度。现在，我们将这些列表(train\_acc\_list、test\_acc\_list)绘成图，结果如图6-20所示。

---

## 第 216 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 对于所有权重，权值衰减方法都会为损失函数加上 $\scriptstyle { \frac { 1 } { 2 } } \lambda W ^ { 2 } ,$ 。因此，在求权重梯度的计算中，要为之前的误差反向传播法的结果加上正则化项的导数 $\lambda { \bf { W } } _ { \circ }$ L2范数相当于各个元素的平方和。用数学式表示的话，假设有权重$\pmb { W } = ( w _ { 1 } , w _ { 2 } , \cdot \cdot \cdot ,

[图像描述] part02_37a1f87ff9af100b765ca8a3722e1efa8f1ca25ef7b3f0ec7020f8a6b6abc011.jpg

The image is a monochrome black silhouette of a standing bird, resembling a crow or raven, inside a thin square outline. The bird is shown in profile facing right: its head and beak are near the upper left/top, the body slopes downward, and a long tail extends toward the lower right, partly overlapping or extending beyond the square frame. Two thin legs and splayed feet are visible at the bottom, crossing the square’s lower border. No visible text, OCR, labels, table, or logo are present. It functions as a simple icon/graphic/silhouette rather than a technical or educational diagram; its only clear subject is the bird within a box.

用数学式表示的话，假设有权重$\pmb { W } = ( w _ { 1 } , w _ { 2 } , \cdot \cdot \cdot , w _ { n } )$ ，则L2范数可用 $\sqrt { w _ { 1 } ^ { 2 } + w _ { 2 } ^ { 2 } + \cdots + w _ { n } ^ { 2 } }$ 计算出来。除了L2范数，还有L1范数、L∞范数等。L1范数是各个元素的绝对值之和，相当于 $| w _ { 1 } | + | w _ { 2 } | + \cdot \cdot \cdot + | w _ { n } | _ { \circ } \ L \infty$ 范数也称为Max范数，相当于各个元

过了100个epoch左右后，用训练数据测量到的识别精度几乎都为100%。但是，对于测试数据，离100%的识别精度还有较大的差距。如此大的识别精度差距，是只拟合了训练数据的结果。从图中可知，模型对训练时没有使用的一般数据(测试数据)拟合得不是很好。

6.4.2 权值衰减

权值衰减是一直以来经常被使用的一种抑制过拟合的方法。该方法通过在学习的过程中对大的权重进行惩罚，来抑制过拟合。很多过拟合原本就是因为权重参数取值过大才发生的。

复习一下，神经网络的学习目的是减小损失函数的值。这时，例如为损失函数加上权重的平方范数(L2范数)。这样一来，就可以抑制权重变大。

这时，例如为损失函数加上权重的平方范数(L2范数)。这样一来，就可以抑制权重变大。用符号表示的话，如果将权重记为W，L2范数的权值衰减就是 $\frac { 1 } { 2 } \lambda W ^ { 2 }$ ，然后将这个 $\scriptstyle { \frac { 1 } { 2 } } \lambda W ^ { 2 }$ 加到损失函数上。这里，λ是控制正则化强度的超参数。λ设置得越大，对大的权重施加的惩罚就越重。此外， $\frac { 1 } { 2 } \lambda W ^ { 2 }$ 开头的 $\frac { 1 } { 2 }$ 是用于将 $\scriptstyle { \frac { 1 } { 2 } } \lambda W ^ { 2 }$ 的求导结果变成λW的调整用常量。

对于所有权重，权值衰减方法都会为损失函数加上 $\scriptstyle { \frac { 1 } { 2 } } \lambda W ^ { 2 } ,$ 。

对于所有权重，权值衰减方法都会为损失函数加上 $\scriptstyle { \frac { 1 } { 2 } } \lambda W ^ { 2 } ,$ 。因此，在求权重梯度的计算中，要为之前的误差反向传播法的结果加上正则化项的导数 $\lambda { \bf { W } } _ { \circ }$



L2范数相当于各个元素的平方和。用数学式表示的话，假设有权重$\pmb { W } = ( w _ { 1 } , w _ { 2 } , \cdot \cdot \cdot , w _ { n } )$ ，则L2范数可用 $\sqrt { w _ { 1 } ^ { 2 } + w _ { 2 } ^ { 2 } + \cdots + w _ { n } ^ { 2 } }$ 计算出来。除了L2范数，还有L1范数、L∞范数等。

除了L2范数，还有L1范数、L∞范数等。L1范数是各个元素的绝对值之和，相当于 $| w _ { 1 } | + | w _ { 2 } | + \cdot \cdot \cdot + | w _ { n } | _ { \circ } \ L \infty$ 范数也称为Max范数，相当于各个元素的绝对值中最大的那一个。L2范数、L1范数、L∞范数都可以用作正则化项，它们各有各的特点，不过这里我们要实现的是比较常用的L2范数。

现在我们来进行实验。对于刚刚进行的实验，应用 $\lambda = 0 . 1$ 的权值衰减，结果如图6-21所示(对应权值衰减的网络在common/multi\_layer\_net.py中，用于实验的代码在 ch06/overfit\_weight\_decay.py 中)。

---

## 第 217 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-21 使用了权值衰减的训练数据(train)和测试数据(test)的识别精度的变化
Context: 191 如图6-21所示，虽然训练数据的识别精度和测试数据的识别精度之间有差距，但是与没有使用权值衰减的图6-20的结果相比，差距变小了。这说明过拟合受到了抑制。此外，还要注意，训练数据的识别精度没有达到100%(1.0)。

如图6-21所示，虽然训练数据的识别精度和测试数据的识别精度之间有差距，但是与没有使用权值衰减的图6-20的结果相比，差距变小了。这说明过拟合受到了抑制。此外，还要注意，训练数据的识别精度没有达到100%(1.0)。

6.4.3 Dropout

作为抑制过拟合的方法，前面我们介绍了为损失函数加上权重的L2范数的权值衰减方法。该方法可以简单地实现，在某种程度上能够抑制过拟合。但是，如果网络的模型变得很复杂，只用权值衰减就难以应对了。在这种情况下，我们经常会使用Dropout[14]方法。

Dropout是一种在学习的过程中随机删除神经元的方法。训练时，随机选出隐藏层的神经元，然后将其删除。

训练时，随机选出隐藏层的神经元，然后将其删除。被删除的神经元不再进行信号的传递，如图6-22所示。训练时，每传递一次数据，就会随机选择要删除的神经元。然后，测试时，虽然会传递所有的神经元信号，但是对于各个神经元的输出，要乘上训练时的删除比例后再输出。

---

## 第 218 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-22 Dropout的概念图(引用自文献[14])：左边是一般的神经网络，右边是应用了Dropout的网络。Dropout通过随机选择并删除神经元，停止向前传递信号
Context: 第6章 与学习相关的技巧 下面我们来实现Dropout。这里的实现重视易理解性。

这里的实现重视易理解性。不过，因为训练时如果进行恰当的计算的话，正向传播时单纯地传递数据就可以了(不用乘以删除比例)，所以深度学习的框架中进行了这样的实现。关于高效的实现，可以参考Chainer中实现的Dropout。

图6-22 Dropout的概念图(引用自文献[14])：左边是一般的神经网络，右边是应用了Dropout的网络。Dropout通过随机选择并删除神经元，停止向前传递信号

下面我们来实现Dropout。这里的实现重视易理解性。不过，因为训练时如果进行恰当的计算的话，正向传播时单纯地传递数据就可以了(不用乘以删除比例)，所以深度学习的框架中进行了这样的实现。关于高效的实现，可以参考Chainer中实现的Dropout。

这里的要点是，每次正向传播时，self.mask中都会以False的形式保存要删除的神经元。self.mask会随机生成和x形状相同的数组，并将值比dropout\_ratio大的元素设为True。反向传播时的行为和ReLU相同。也就是说，正向传播时传递了信号的神经元，反向传播时按原样传递信号；正向传播时没有传递信号的神经元，反向传播时信号将停在那里。

---

## 第 219 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 现在，我们使用MNIST数据集进行验证，以确认Dropout的效果。源代码在ch06/overfit\_dropout.py中。另外，源代码中使用了Trainer类来简化实现。 common/trainer.py中实现了Trainer类。这个类可以负责前面所进行的网络的学习。详细内容可以参照common/trainer.py和ch06/overfit\_dropout.py。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-23 左边没有使用Dropout，右边使用了Dropout(dropout\_rate=0.15)
Context: 图6-23中，通过使用Dropout，训练数据和测试数据的识别精度的差距变小了。并且，训练数据也没有到达100%的识别精度。像这样，通过使用Dropout，即便是表现力强的网络，也可以抑制过拟合。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 图6-23中，通过使用Dropout，训练数据和测试数据的识别精度的差距变小了。并且，训练数据也没有到达100%的识别精度。像这样，通过使用Dropout，即便是表现力强的网络，也可以抑制过拟合。 机器学习中经常使用集成学习。所谓集成学习，就是让多个模型单独进行学习，推理时再取多个模型的输出的平均值。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: Dropout的实验和前面的实验一样，使用7层网络(每层有100个神经元，激活函数为ReLU)，一个使用Dropout，另一个不使用Dropout，实验的结果如图6-23所示。

[图像描述] part02_591a9b3eac7c6f643c0d5b0f934ac853852119ea02137cfb1ca3a783bd6b38c0.jpg

Black silhouette of a bird inside a thin square border. The bird stands in left-facing profile with a raised head and pointed beak, a rounded body, two thin legs with splayed feet extending to the bottom edge, and a long tail sloping down to the lower right. The image is monochrome with no visible text, labels, or OCR. It functions as a simple icon or figure-ground/silhouette illustration; no additional technical details are shown.

[图像描述] part02_c8ee823f197b558e1b550461a353173b24b078a672a094e108b2e503a04ca881.jpg

Black silhouette of a standing bird inside a thin square outline, on a white background. The bird has an upright body, a rounded head, a long pointed beak facing right, and its head appears turned back/curved toward its body. A long tail extends down to the lower right, partly beyond the square frame. Two thin legs with splayed toes are visible near the bottom; one foot reaches toward the left edge. No visible text, labels, diagrams, or logos are present. The image functions as a simple graphic/icon or silhouette illustration, likely representing a bird such as a crow or similar species, but no identification label or educational notation is visible.

[图像描述] part02_d268d0b96c9dbf314776b6045b2814b2b4285b8e15dc73647be8def20b800169.jpg

A grayscale line plot titled by axis labels only: y-axis “accuracy” from 0.0 to 1.0 (ticks at 0.2 intervals), x-axis “epochs” from 0 to 300 (ticks every 50). Legend: “train” with circle markers and “test” with square markers.

Two curves show model performance over training. The train curve rises steeply and reaches about 1.0 near 100–120 epochs, remaining near 1.0 through 300 epochs. The test curve rises more slowly, reaching roughly 0.70 by 50 epochs and plateauing around 0.76–0.78 through 300 epochs. The persistent gap between train and test accuracy indicates overfitting or a generalization gap: near-perfect training accuracy but lower held-out test accuracy.

所谓集成学习，就是让多个模型单独进行学习，推理时再取多个模型的输出的平均值。用神经网络的语境来说，比如，准备5个结构相同(或者类似)的网络，分别进行学习，测试时，以这5个网络的输出的平均值作为答案。实验告诉我们，通过进行集成学习，神经网络的识别精度可以提高好几个百分点。这个集成学习与Dropout有密切的关系。这是因为可以将Dropout理解为，通过在学习过程中随机删除神经元，从而每一次都让不同的模型进行学习。并且，推理时，通过对神经元的输出乘以删除比例(比如，0.

并且，推理时，通过对神经元的输出乘以删除比例(比如，0.5等)，可以取得模型的平均值。也就是说，可以理解成，Dropout将集成学习的效果(模拟地)通过一个网络实现了。

现在，我们使用MNIST数据集进行验证，以确认Dropout的效果。源代码在ch06/overfit\_dropout.py中。另外，源代码中使用了Trainer类来简化实现。



common/trainer.py中实现了Trainer类。这个类可以负责前面所进行的网络的学习。详细内容可以参照common/trainer.py和ch06/overfit\_dropout.py。

Dropout的实验和前面的实验一样，使用7层网络(每层有100个神经元，激活函数为ReLU)，一个使用Dropout，另一个不使用Dropout，实验的结果如图6-23所示。





图6-23中，通过使用Dropout，训练数据和测试数据的识别精度的差距变小了。并且，训练数据也没有到达100%的识别精度。像这样，通过使用Dropout，即便是表现力强的网络，也可以抑制过拟合。

机器学习中经常使用集成学习。所谓集成学习，就是让多个模型单独进行学习，推理时再取多个模型的输出的平均值。用神经网络的语境来说，比如，准备5个结构相同(或者类似)的网络，分别进行学习，测试时，以这5个网络的输出的平均值作为答案。实验告诉我们，通过进行集成学习，神经网络的识别精度可以提高好几个百分点。这个集成学习与Dropout有密切的关系。这是因为可以将Dropout理解为，通过在学习过程中随机删除神经元，从而每一次都让不同的模型进行学习。并且，推理时，通过对神经元的输出乘以删除比例(比如，0.5等)，可以取得模型的平均值。也就是说，可以理解成，Dropout将集成学习的效果(模拟地)通过一个网络实现了。

---

## 第 220 页

6.5 超参数的验证

神经网络中，除了权重和偏置等参数，超参数(hyper-parameter)也经常出现。这里所说的超参数是指，比如各层的神经元数量、batch大小、参数更新时的学习率或权值衰减等。如果这些超参数没有设置合适的值，模型的性能就会很差。虽然超参数的取值非常重要，但是在决定超参数的过程中一般会伴随很多的试错。本节将介绍尽可能高效地寻找超参数的值的方法。

6.5.1 验证数据

之前我们使用的数据集分成了训练数据和测试数据，训练数据用于学习，测试数据用于评估泛化能力。由此，就可以评估是否只过度拟合了训练数据(是否发生了过拟合)，以及泛化能力如何等。

下面我们要对超参数设置各种各样的值以进行验证。这里要注意的是，不能使用测试数据评估超参数的性能。

下面我们要对超参数设置各种各样的值以进行验证。这里要注意的是，不能使用测试数据评估超参数的性能。这一点非常重要，但也容易被忽视。

为什么不能用测试数据评估超参数的性能呢？这是因为如果使用测试数据调整超参数，超参数的值会对测试数据发生过拟合。换句话说，用测试数据确认超参数的值的“好坏”，就会导致超参数的值被调整为只拟合测试数据。这样的话，可能就会得到不能拟合其他数据、泛化能力低的模型。

因此，调整超参数时，必须使用超参数专用的确认数据。用于调整超参数的数据，一般称为验证数据(validation data)。我们使用这个验证数据来评估超参数的好坏。

---

## 第 221 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 195 训练数据用于参数(权重和偏置)的学习，验证数据用于超参数的性能评估。为了确认泛化能力，要在最后使用(比较理想的是只用一次)测试数据。

[图像描述] part02_6aa22e8d582cc7da2dc75a2aa6cc7a5d55d2ee37aa9a5a59f1323c33d3f1f6d3.jpg

Black silhouette of a bird, likely a crow or raven, set inside a thin square border on a white background. The bird stands with its head at the upper left, a pointed beak extending to the right, a long tail angled down to the lower right, and two thin legs with splayed feet near the bottom edge. The image is a simple high-contrast clip-art/icon-style graphic and could illustrate bird identification, zoology, or graphic silhouette design. No visible text, OCR labels, diagrams, tables, or logos are present.

训练数据用于参数(权重和偏置)的学习，验证数据用于超参数的性能评估。为了确认泛化能力，要在最后使用(比较理想的是只用一次)测试数据。

根据不同的数据集，有的会事先分成训练数据、验证数据、测试数据三部分，有的只分成训练数据和测试数据两部分，有的则不进行分割。在这种情况下，用户需要自行进行分割。如果是MNIST数据集，获得验证数据的最简单的方法就是从训练数据中事先分割20%作为验证数据，代码如下所示。

这里，分割训练数据前，先打乱了输入数据和教师标签。这是因为数据集的数据可能存在偏向(比如，数据从“0”到“10”按顺序排列等)。这里使用的 shuffle\_dataset函数利用了np.random.shuffle，在 common/util.py 中有它的实现。

接下来，我们使用验证数据观察超参数的最优化方法。

6.5.2 超参数的最优化

进行超参数的最优化时，逐渐缩小超参数的“好值”的存在范围非常重要。所谓逐渐缩小范围，是指一开始先大致设定一个范围，从这个范围中随机选出一个超参数(采样)，用这个采样到的值进行识别精度的评估；然后，多次重复该操作，观察识别精度的结果，根据这个结果缩小超参数的“好值”的范围。通过重复这一操作，就可以逐渐确定超参数的合适范围。

---

## 第 222 页

有报告[15]显示，在进行神经网络的超参数的最优化时，与网格搜索等有规律的搜索相比，随机采样的搜索方式效果更好。这是因为在多个超参数中，各个超参数对最终的识别精度的影响程度不同。

超参数的范围只要“大致地指定”就可以了。所谓“大致地指定”，是指像 $0 . 0 0 1 ( { 1 0 } ^ { - 3 } )$ 到 $1 0 0 0 ( 1 0 ^ { 3 } )$ 这样，以“10的阶乘”的尺度指定范围(也表述为“用对数尺度(log scale)指定”)。

在超参数的最优化中，要注意的是深度学习需要很长时间(比如，几天或几周)。因此，在超参数的搜索中，需要尽早放弃那些不符合逻辑的超参数。

因此，在超参数的搜索中，需要尽早放弃那些不符合逻辑的超参数。于是，在超参数的最优化中，减少学习的epoch，缩短一次评估所需的时间是一个不错的办法。

以上就是超参数的最优化的内容，简单归纳一下，如下所示。

步骤0

设定超参数的范围。

步骤1

从设定的超参数范围中随机采样。

步骤2

使用步骤1中采样到的超参数的值进行学习，通过验证数据评估识别精度(但是要将epoch设置得很小)。

步骤3

重复步骤1和步骤2(100次等)，根据它们的识别精度的结果，缩小超参数的范围。

反复进行上述操作，不断缩小超参数的范围，在缩小到一定程度时，从该范围中选出一个超参数的值。这就是进行超参数的最优化的一种方法。

---

## 第 223 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: S 这里介绍的超参数的最优化方法是实践性的方法。不过，这个方法与其说是科学方法，倒不如说有些实践者的经验的感觉。在超参数的最优化中，如果需要更精炼的方法，可以使用贝叶斯最优化(Bayesian optimization)。贝叶斯最优化运用以贝叶斯定理为中心的数学理论，能够更加严密、高效地进行最优化。详细内容请参考论文“Practical Bayesian Optimization of Machine LearningAlgorithms”[16]等。

[图像描述] part02_75d1f2554b8f0f3fb2c4df1630b2c9ca6cb53522d9eaa8e94672c199659e8cbe.jpg

A black silhouette of a bird inside a thin square border on a white background. No visible text, labels, or OCR. The bird is shown in profile facing left, with a rounded head, a pointed bill, a sleek body, a long tail extending down to the lower right, and two long, thin legs with spread toes near the bottom edge. The image functions as a generic bird silhouette or icon, possibly for bird identification or nature-themed diagrams; it resembles a crow, grackle, or similar long-tailed bird, but no species name is provided.

这里介绍的超参数的最优化方法是实践性的方法。不过，这个方法与其说是科学方法，倒不如说有些实践者的经验的感觉。在超参数的最优化中，如果需要更精炼的方法，可以使用贝叶斯最优化(Bayesian optimization)。贝叶斯最优化运用以贝叶斯定理为中心的数学理论，能够更加严密、高效地进行最优化。详细内容请参考论文“Practical Bayesian Optimization of Machine LearningAlgorithms”[16]等。

6.5.3 超参数最优化的实现

现在，我们使用MNIST数据集进行超参数的最优化。这里我们将学习率和控制权值衰减强度的系数(下文称为“权值衰减系数”)这两个超参数的搜索问题作为对象。

这个问题的设定和解决思路参考了斯坦福大学的课程$^ { \cdots } { \mathrm { C S 2 3 1 n } } ^ { \prime \mathrm { { \sc } } }$ O

如前所述，通过从 $0 . 0 0 1 ( { 1 0 } ^ { - 3 } )$ 到 $1 0 0 0 ( 1 0 ^ { 3 } )$ 这样的对数尺度的范围中随机采样进行超参数的验证。这在Python中可以写成 ${ \bf 1 0 ^ { \mathrm { ~ * * } } }$ np.random.uniform(-3，3)。在该实验中，权值衰减系数的初始范围为 $1 0 ^ { - 8 }$ 到 $1 0 ^ { - 4 }$ ，学习率的初始范围为 ${ { 1 0 } ^ { - 6 } }$ 到 $1 0 ^ { - 2 }$ 。此时，超参数的随机采样的代码如下所示。

像这样进行随机采样后，再使用那些值进行学习。之后，多次使用各种超参数的值重复进行学习，观察合乎逻辑的超参数在哪里。这里省略了具体实现，只列出了结果。进行超参数最优化的源代码在ch06/hyperparameteroptimization.py中，请大家自由参考。

下面我们就以权值衰减系数为 $1 0 ^ { - 8 }$ 到 $1 0 ^ { - 4 }$ 、学习率为 ${ { 1 0 } ^ { - 6 } }$ 到 $1 0 ^ { - 2 }$ 的范围进行实验，结果如图6-24所示。

---

## 第 224 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图6-24 实线是验证数据的识别精度，虚线是训练数据的识别精度
Context: 第6章 与学习相关的技巧 图6-24中，按识别精度从高到低的顺序排列了验证数据的学习的变化。从图中可知，直到“Best-5”左右，学习进行得都很顺利。因此，我们来观察一下“Best-5”之前的超参数的值(学习率和权值衰减系数)，结果如下所示。

图6-24 实线是验证数据的识别精度，虚线是训练数据的识别精度

图6-24中，按识别精度从高到低的顺序排列了验证数据的学习的变化。从图中可知，直到“Best-5”左右，学习进行得都很顺利。因此，我们来观察一下“Best-5”之前的超参数的值(学习率和权值衰减系数)，结果如下所示。



从这个结果可以看出，学习率在0.001到0.01、权值衰减系数在 $1 0 ^ { - 8 }$ 到${ { 1 0 } ^ { - 6 } }$ 之间时，学习可以顺利进行。像这样，观察可以使学习顺利进行的超参数的范围，从而缩小值的范围。然后，在这个缩小的范围中重复相同的操作。

---

## 第 225 页

这样就能缩小到合适的超参数的存在范围，然后在某个阶段，选择一个最终的超参数的值。

6.6 小结

本章我们介绍了神经网络的学习中的几个重要技巧。参数的更新方法、权重初始值的赋值方法、Batch Normalization、Dropout等，这些都是现代神经网络中不可或缺的技术。另外，这里介绍的技巧，在最先进的深度学习中也被频繁使用。

本章所学的内容

参数的更新方法，除了SGD之外，还有Momentum、AdaGrad、Adam等方法。

● 权重初始值的赋值方法对进行正确的学习非常重要。

● 作为权重初始值，Xavier初始值、He初始值等比较有效。

● 通过使用 Batch Normalization，可以加速学习，并且对初始值变得健壮。

● 抑制过拟合的正则化技术有权值衰减、Dropout等。

● 抑制过拟合的正则化技术有权值衰减、Dropout等。

● 逐渐缩小“好值”存在的范围是搜索超参数的一个有效方法。

---

## 第 226 页

第7章卷积神经网络

本章的主题是卷积神经网络(Convolutional Neural Network，CNN)。CNN被用于图像识别、语音识别等各种场合，在图像识别的比赛中，基于深度学习的方法几乎都以CNN为基础。本章将详细介绍CNN的结构，并用Python实现其处理内容。

7.1 整体结构

首先，来看一下CNN的网络结构，了解CNN的大致框架。CNN和之前介绍的神经网络一样，可以像乐高积木一样通过组装层来构建。不过，CNN中新出现了卷积层(Convolution层)和池化层(Pooling层)。卷积层和池化层将在下一节详细介绍，这里我们先看一下如何组装层以构建CNN。

之前介绍的神经网络中，相邻层的所有神经元之间都有连接，这称为全连接(fully-connected)。

之前介绍的神经网络中，相邻层的所有神经元之间都有连接，这称为全连接(fully-connected)。另外，我们用Affine层实现了全连接层。如果使用这个Affine层，一个5层的全连接的神经网络就可以通过图7-1所示的网络结构来实现。

如图7-1所示，全连接的神经网络中，Afine层后面跟着激活函数ReLU层(或者Sigmoid层)。这里堆叠了4层“Affine-ReLU”组合，然后第5层是Affine层，最后由Softmax层输出最终结果(概率)。

---

## 第 227 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-2 基于CNN的网络的例子：新增了Convolution层和Pooling层(用灰色的方块表示)
Context: 那么，CNN会是什么样的结构呢？图7-2是CNN的一个例子。 如图7-2所示，CNN中新增了Convolution层和Pooling层。CNN的层的连接顺序是“Convolution - ReLU -(Pooling)”(Pooling层有时会被省略)。这可以理解为之前的“Affine - ReLU”连接被替换成了“Convolution-ReLU -(Pooling)”连接。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-1 基于全连接层(Affine层)的网络的例子
Context: 如图7-1所示，全连接的神经网络中，Afine层后面跟着激活函数ReLU层(或者Sigmoid层)。这里堆叠了4层“Affine-ReLU”组合，然后第5层是Affine层，最后由Softmax层输出最终结果(概率)。 那么，CNN会是什么样的结构呢？图7-2是CNN的一个例子。

图7-1 基于全连接层(Affine层)的网络的例子

那么，CNN会是什么样的结构呢？图7-2是CNN的一个例子。

图7-2 基于CNN的网络的例子：新增了Convolution层和Pooling层(用灰色的方块表示)

如图7-2所示，CNN中新增了Convolution层和Pooling层。CNN的层的连接顺序是“Convolution - ReLU -(Pooling)”(Pooling层有时会被省略)。这可以理解为之前的“Affine - ReLU”连接被替换成了“Convolution-ReLU -(Pooling)”连接。

还需要注意的是，在图7-2的CNN中，靠近输出的层中使用了之前的“Affine-ReLU”组合。此外，最后的输出层中使用了之前的“Affine-Softmax”组合。这些都是一般的CNN中比较常见的结构。

7.2 卷积层

CNN中出现了一些特有的术语，比如填充、步幅等。

7.2 卷积层

CNN中出现了一些特有的术语，比如填充、步幅等。此外，各层中传递的数据是有形状的数据(比如，3维数据)，这与之前的全连接网络不同，因此刚开始学习CNN时可能会感到难以理解。本节我们将花点时间，认真学习一下CNN中使用的卷积层的结构。

---

## 第 228 页

7.2.1 全连接层存在的问题

之前介绍的全连接的神经网络中使用了全连接层(Afine层)。在全连接层中，相邻层的神经元全部连接在一起，输出的数量可以任意决定。

全连接层存在什么问题呢？那就是数据的形状被“忽视”了。比如，输入数据是图像时，图像通常是高、长、通道方向上的3维形状。但是，向全连接层输入时，需要将3维数据拉平为1维数据。实际上，前面提到的使用了MNIST数据集的例子中，输入图像就是1通道、高28像素、长28像素的(1,28,28)形状，但却被排成1列，以784个数据的形式输入到最开始的Affine层。

图像是3维形状，这个形状中应该含有重要的空间信息。

图像是3维形状，这个形状中应该含有重要的空间信息。比如，空间上邻近的像素为相似的值、RBG的各个通道之间分别有密切的关联性、相距较远的像素之间没有什么关联等，3维形状中可能隐藏有值得提取的本质模式。但是，因为全连接层会忽视形状，将全部的输入数据作为相同的神经元(同一维度的神经元)处理，所以无法利用与形状相关的信息。

而卷积层可以保持形状不变。当输入数据是图像时，卷积层会以3维数据的形式接收输入数据，并同样以3维数据的形式输出至下一层。因此，在CNN中，可以(有可能)正确理解图像等具有形状的数据。

另外，CNN中，有时将卷积层的输入输出数据称为特征图(featuremap)。

另外，CNN中，有时将卷积层的输入输出数据称为特征图(featuremap)。其中，卷积层的输入数据称为输入特征图(input feature map)，输出数据称为输出特征图(output feature map)。本书中将“输入输出数据”和“特征图”作为含义相同的词使用。

7.2.2 卷积运算

卷积层进行的处理就是卷积运算。卷积运算相当于图像处理中的“滤波器运算”。在介绍卷积运算时，我们来看一个具体的例子(图7-3)。

---

## 第 229 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-3 卷积运算的例子：用“”符号表示卷积运算
Context: 203 如图7-3所示，卷积运算对输入数据应用滤波器。在这个例子中，输入数据是有高长方向的形状的数据，滤波器也一样，有高长方向上的维度。假设用(height,width)表示数据和滤波器的形状，则在本例中，输入大小是(4,4)，滤波器大小是(3,3)，输出大小是(2,2)。

width)表示数据和滤波器的形状，则在本例中，输入大小是(4,4)，滤波器大小是(3,3)，输出大小是(2,2)。另外，有的文献中也会用“核”这个词来表示这里所说的“滤波器”。

图7-3 卷积运算的例子：用“”符号表示卷积运算

如图7-3所示，卷积运算对输入数据应用滤波器。在这个例子中，输入数据是有高长方向的形状的数据，滤波器也一样，有高长方向上的维度。假设用(height,width)表示数据和滤波器的形状，则在本例中，输入大小是(4,4)，滤波器大小是(3,3)，输出大小是(2,2)。另外，有的文献中也会用“核”这个词来表示这里所说的“滤波器”。

现在来解释一下图7-3的卷积运算的例子中都进行了什么样的计算。图7-4中展示了卷积运算的计算顺序。

对于输入数据，卷积运算以一定间隔滑动滤波器的窗口并应用。这里所说的窗口是指图7-4中灰色的3×3的部分。

这里所说的窗口是指图7-4中灰色的3×3的部分。如图7-4所示，将各个位置上滤波器的元素和输入的对应元素相乘，然后再求和(有时将这个计算称为乘积累加运算)。然后，将这个结果保存到输出的对应位置。将这个过程在所有位置都进行一遍，就可以得到卷积运算的输出。

在全连接的神经网络中，除了权重参数，还存在偏置。CNN中，滤波器的参数就对应之前的权重。并且，CNN中也存在偏置。图7-3的卷积运算的例子一直展示到了应用滤波器的阶段。包含偏置的卷积运算的处理流如图7-5所示。

如图7-5所示，向应用了滤波器的数据加上了偏置。

包含偏置的卷积运算的处理流如图7-5所示。

如图7-5所示，向应用了滤波器的数据加上了偏置。偏置通常只有1个(1×1)(本例中，相对于应用了滤波器的4个数据，偏置只有1个)，这个值会被加到应用了滤波器的所有元素上。

---

## 第 230 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-4 卷积运算的计算顺序
Context: 第7章 卷积神经网络 7.2 卷积层

图7-4 卷积运算的计算顺序

---

## 第 231 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-5 卷积运算的偏置：向应用了滤波器的元素加上某个固定值(偏置)
Context: 205 7.2.3 填充

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-6 卷积运算的填充处理：向输入数据的周围填入0(图中用虚线表示填充，并省略了填充的内容“0”)
Context: 在进行卷积层的处理之前，有时要向输入数据的周围填入固定的数据(比如0等)，这称为填充(padding)，是卷积运算中经常会用到的处理。比如，在图7-6的例子中，对大小为(4,

比如，在图7-6的例子中，对大小为(4,4)的输入数据应用了幅度为1的填充。“幅度为1的填充”是指用幅度为1像素的0填充周围。 如图7-6所示，通过填充，大小为(4,4)的输入数据变成了(6,6)的形状。然后，应用大小为(3,3)的滤波器，生成了大小为(4,4)的输出数据。这个例子中将填充设成了1，不过填充的值也可以设置成2、3等任意的整数。

4)的输出数据。这个例子中将填充设成了1，不过填充的值也可以设置成2、3等任意的整数。在图7-5的例子中，如果将填充设为2，则输入数据的大小变为(8,8)；如果将填充设为3，则大小变为(10,10)。

图7-5 卷积运算的偏置：向应用了滤波器的元素加上某个固定值(偏置)

7.2.3 填充

在进行卷积层的处理之前，有时要向输入数据的周围填入固定的数据(比如0等)，这称为填充(padding)，是卷积运算中经常会用到的处理。比如，在图7-6的例子中，对大小为(4,4)的输入数据应用了幅度为1的填充。“幅度为1的填充”是指用幅度为1像素的0填充周围。

图7-6 卷积运算的填充处理：向输入数据的周围填入0(图中用虚线表示填充，并省略了填充的内容“0”)

如图7-6所示，通过填充，大小为(4,4)的输入数据变成了(6,6)的形状。然后，应用大小为(3,3)的滤波器，生成了大小为(4,4)的输出数据。

4)的输入数据变成了(6,6)的形状。然后，应用大小为(3,3)的滤波器，生成了大小为(4,4)的输出数据。这个例子中将填充设成了1，不过填充的值也可以设置成2、3等任意的整数。在图7-5的例子中，如果将填充设为2，则输入数据的大小变为(8,8)；如果将填充设为3，则大小变为(10,10)。

---

## 第 232 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-7 步幅为2的卷积运算的例子
Context: 应用滤波器的位置间隔称为步幅(stride)。之前的例子中步幅都是1，如果将步幅设为2，则如图7-7所示，应用滤波器的窗口的间隔变为2个元素。 7.2 卷积层

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第7章 卷积神经网络 使用填充主要是为了调整输出的大小。比如，对大小为(4,4)的输入数据应用(3,3)的滤波器时，输出大小变为(2,2)，相当于输出大小比输入大小缩小了2个元素。这在反复进行多次卷积运算的深度网络中会成为问题。为什么呢？因为如果每次进行卷积运算都会缩小空间，那么在某个时刻输出大小就有可能变为1，导致无法再应用卷积运算。为了避免出现这样的情况，就要使用填充。

[图像描述] part02_b01e917780adfd81635733ad66a05ae5512a15232c76680af08f5808de337433.jpg

The image shows a solid black silhouette of a bird within a thin square outline. The bird is shown in side profile facing left, with a rounded head, a long, pointed beak, a relatively long body, and a long tail extending diagonally down toward the lower right, where it slightly crosses the square border. Two thin legs are visible, with splayed toes on the bottom line of the square. No visible text, labels, or logos are present. The silhouette resembles a grackle or similar long-tailed bird and could serve as an ornithology or bird-identification icon.

为了避免出现这样的情况，就要使用填充。在刚才的例子中，将填充的幅度设为1，那么相对于输入大小(4,4)，输出大小也保持为原来的(4,4)。因此，卷积运算就可以在保持空间大小不变的情况下将数据传给下一层。

使用填充主要是为了调整输出的大小。比如，对大小为(4,4)的输入数据应用(3,3)的滤波器时，输出大小变为(2,2)，相当于输出大小比输入大小缩小了2个元素。这在反复进行多次卷积运算的深度网络中会成为问题。为什么呢？因为如果每次进行卷积运算都会缩小空间，那么在某个时刻输出大小就有可能变为1，导致无法再应用卷积运算。为了避免出现这样的情况，就要使用填充。在刚才的例子中，将填充的幅度设为1，那么相对于输入大小(4,4)，输出大小也保持为原来的(4,4)。因此，卷积运算就可以在保持空间大小不变的情况下将数据传给下一层。

7.2.4 步幅

应用滤波器的位置间隔称为步幅(stride)。

7.2.4 步幅

应用滤波器的位置间隔称为步幅(stride)。之前的例子中步幅都是1，如果将步幅设为2，则如图7-7所示，应用滤波器的窗口的间隔变为2个元素。

图7-7 步幅为2的卷积运算的例子

---

## 第 233 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { O H = \displaystyle \frac { 4 + 2 \cdot 1 - 3 } { 1 } + 1 = 4 } \\
 { O W = \displaystyle \frac { 4 + 2 \cdot 1 - 3 } { 1 } + 1 = 4 } \end{array}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { { O H = \displaystyle { \frac { 7 + 2 \cdot 0 - 3 } { 2 } } + 1 = 3 } } \\
 { { O W = \displaystyle { \frac { 7 + 2 \cdot 0 - 3 } { 2 } } + 1 = 3 } } \end{array}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { { O H = \displaystyle \frac { H + 2 P - F H } { S } + 1 } } \\
 { { O W = \displaystyle \frac { W + 2 P - F W } { S } + 1 } } \end{array}\tag{7.1}
$$

在图7-7的例子中，对输入大小为(7,7)的数据，以步幅2应用了滤波器。通过将步幅设为2，输出大小变为(3,3)。像这样，步幅可以指定应用滤波器的间隔。

综上，增大步幅后，输出大小会变小。而增大填充后，输出大小会变大。如果将这样的关系写成算式，会如何呢？接下来，我们看一下对于填充和步幅，如何计算输出大小。

这里，假设输入大小为(H,W)，滤波器大小为(FH,FW)，输出大小为(OH,OW)，填充为P，步幅为 $S _ { \circ }$ 此时，输出大小可通过式(7.1)进行计算。

$$
\begin{array} { c } { { O H = \displaystyle \frac { H + 2 P - F H } { S } + 1 } } \\
 { { O W = \displaystyle \frac { W + 2 P - F W } { S } + 1 } } \end{array}\tag{7.

1}
$$

现在，我们使用这个算式，试着做几个计算。

例1：图7-6的例子

输入大小：(4，4)；填充：1；步幅：1；滤波器大小：(3,3)

$$
\begin{array} { l } { O H = \displaystyle \frac { 4 + 2 \cdot 1 - 3 } { 1 } + 1 = 4 } \\
 { O W = \displaystyle \frac { 4 + 2 \cdot 1 - 3 } { 1 } + 1 = 4 } \end{array}
$$

例2：图7-7的例子

输入大小：(7,7)；填充：0；步幅：2；滤波器大小：(3,3)

$$
\begin{array} { c } { { O H = \displaystyle { \frac { 7 + 2 \cdot 0 - 3 } { 2 } } + 1 = 3 } } \\
 { { O W = \displaystyle { \frac { 7 + 2 \cdot 0 - 3 } { 2 } } + 1 = 3 } } \end{array}
$$

例3

输入大小：(28,

31)；填充：2；步幅：3；滤波器大小：(5,5)

---

## 第 234 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
O H = \frac { 2 8 + 2 \cdot 2 - 5 } { 3 } + 1 = 1 0
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-8 对3维数据进行卷积运算的例子
Context: 图7-8是卷积运算的例子，图7-9是计算顺序。这里以3通道的数据为例，展示了卷积运算的结果。和2维数据时(图7-3的例子)相比，可以发现纵深方向(通道方向)上特征图增加了。通道方向上有多个特征图时，会按通道进行输入数据和滤波器的卷积运算，并将结果相加，从而得到输出。 7.2 卷积层

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
O W = \frac { 3 1 + 2 \cdot 2 - 5 } { 3 } + 1 = 1 1
$$

$$
O H = \frac { 2 8 + 2 \cdot 2 - 5 } { 3 } + 1 = 1 0
$$

$$
O W = \frac { 3 1 + 2 \cdot 2 - 5 } { 3 } + 1 = 1 1
$$

如这些例子所示，通过在式(7.1)中代入值，就可以计算输出大小。这里需要注意的是，虽然只要代入值就可以计算输出大小，但是所设定的值必须使式(7.1)中的 $\frac { W + 2 P - F W } { S }$ 和 $\frac { H + 2 P - F H } { S }$ 分别可以除尽。当输出大小无法除尽时(结果是小数时)，需要采取报错等对策。顺便说一下，根据深度学习的框架的不同，当值无法除尽时，有时会向最接近的整数四舍五入，不进行报错而继续运行。

7.2.

7.2.5 3维数据的卷积运算

之前的卷积运算的例子都是以有高、长方向的2维形状为对象的。但是，图像是3维数据，除了高、长方向之外，还需要处理通道方向。这里，我们按照与之前相同的顺序，看一下对加上了通道方向的3维数据进行卷积运算的例子。

图7-8是卷积运算的例子，图7-9是计算顺序。这里以3通道的数据为例，展示了卷积运算的结果。和2维数据时(图7-3的例子)相比，可以发现纵深方向(通道方向)上特征图增加了。通道方向上有多个特征图时，会按通道进行输入数据和滤波器的卷积运算，并将结果相加，从而得到输出。

图7-8 对3维数据进行卷积运算的例子

---

## 第 235 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-9 对3维数据进行卷积运算的计算顺序
Context: 209 210

图7-9 对3维数据进行卷积运算的计算顺序

---

## 第 236 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-10 结合方块思考卷积运算。请注意方块的形状
Context: 将数据和滤波器结合长方体的方块来考虑，3维数据的卷积运算会很容易理解。方块是如图7-10所示的3维长方体。把3维数据表示为多维数组时，书写顺序为(channel, height, width)。比如，通道数为C、高度为H、长度为W的数据的形状可以写成(C,H,W)。滤波器也一样，要按(channel,height,

比如，通道数为C、高度为H、长度为W的数据的形状可以写成(C,H,W)。滤波器也一样，要按(channel,height, width)的顺序书写。比如，通道数为C、滤波器高度为FH(FilterHeight)、长度为 FW(Filter Width)时，可以写成(C, FH, FW)。 在这个例子中，数据输出是1张特征图。所谓1张特征图，换句话说，就是通道数为1的特征图。那么，如果要在通道方向上也拥有多个卷积运算的输出，该怎么做呢？为此，就需要用到多个滤波器(权重)。用图表示的话，如图7-11所示。

需要注意的是，在3维数据的卷积运算中，输入数据和滤波器的通道数要设为相同的值。在这个例子中，输入数据和滤波器的通道数一致，均为3。滤波器大小可以设定为任意值(不过，每个通道的滤波器大小要全部相同)。这个例子中滤波器大小为(3,3)，但也可以设定为(2,2)、(1,1)、(5,5)等任意值。再强调一下，通道数只能设定为和输入数据的通道数相同的值(本例中为3)。

7.2.6 结合方块思考

将数据和滤波器结合长方体的方块来考虑，3维数据的卷积运算会很容易理解。方块是如图7-10所示的3维长方体。把3维数据表示为多维数组时，书写顺序为(channel, height, width)。比如，通道数为C、高度为H、长度为W的数据的形状可以写成(C,H,

height, width)。比如，通道数为C、高度为H、长度为W的数据的形状可以写成(C,H,W)。滤波器也一样，要按(channel,height, width)的顺序书写。比如，通道数为C、滤波器高度为FH(FilterHeight)、长度为 FW(Filter Width)时，可以写成(C, FH, FW)。

图7-10 结合方块思考卷积运算。请注意方块的形状

在这个例子中，数据输出是1张特征图。所谓1张特征图，换句话说，就是通道数为1的特征图。那么，如果要在通道方向上也拥有多个卷积运算的输出，该怎么做呢？为此，就需要用到多个滤波器(权重)。用图表示的话，如图7-11所示。

---

## 第 237 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-11 基于多个滤波器的卷积运算的例子
Context: 图7-11中，通过应用FN个滤波器，输出特征图也生成了FN个。如果将这FN个特征图汇集在一起，就得到了形状为(FN,OH,OW)的方块。将这个方块传给下一层，就是CNN的处理流。

图7-11 基于多个滤波器的卷积运算的例子

图7-11中，通过应用FN个滤波器，输出特征图也生成了FN个。如果将这FN个特征图汇集在一起，就得到了形状为(FN,OH,OW)的方块。将这个方块传给下一层，就是CNN的处理流。

如图7-11所示，关于卷积运算的滤波器，也必须考虑滤波器的数量。因此，作为4维数据，滤波器的权重数据要按(output\_channel,input\_channel,height,width)的顺序书写。比如，通道数为3、大小为5×5的滤波器有20个时，可以写成(20,3,5,5)。

卷积运算中(和全连接层一样)存在偏置。在图7-11的例子中，如果进一步追加偏置的加法运算处理，则结果如下面的图7-12所示。

图7-12中，每个通道只有一个偏置。

图7-12中，每个通道只有一个偏置。这里，偏置的形状是(FN,1,1)，滤波器的输出结果的形状是(FN,OH,OW)。这两个方块相加时，要对滤波器的输出结果(FN,OH,OW)按通道加上相同的偏置值。另外，不同形状的方块相加时，可以基于NumPy的广播功能轻松实现(1.5.5节)。

---

## 第 238 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-12 卷积运算的处理流(追加了偏置项)
Context: 第7章 卷积神经网络 7.2.7 批处理

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-13 卷积运算的处理流(批处理)
Context: 图7-13的批处理版的数据流中，在各个数据的开头添加了批用的维度。像这样，数据作为4维的形状在各层间传递。这里需要注意的是，网络间传递的是4维数据，对这N个数据进行了卷积运算。也就是说，批处理将N次的处理汇总成了1次进行。 7.2 卷积层

图7-12 卷积运算的处理流(追加了偏置项)

7.2.7 批处理

神经网络的处理中进行了将输入数据打包的批处理。之前的全连接神经网络的实现也对应了批处理，通过批处理，能够实现处理的高效化和学习时对mini-batch的对应。

我们希望卷积运算也同样对应批处理。为此，需要将在各层间传递的数据保存为4维数据。具体地讲，就是按(batch\_num, channel, height, width)的顺序保存数据。比如，将图7-12中的处理改成对N个数据进行批处理时，数据的形状如图7-13所示。

图7-13的批处理版的数据流中，在各个数据的开头添加了批用的维度。像这样，数据作为4维的形状在各层间传递。这里需要注意的是，网络间传递的是4维数据，对这N个数据进行了卷积运算。

这里需要注意的是，网络间传递的是4维数据，对这N个数据进行了卷积运算。也就是说，批处理将N次的处理汇总成了1次进行。

图7-13 卷积运算的处理流(批处理)

---

## 第 239 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 图7-14的例子是按步幅2进行2×2的Max池化时的处理顺序。“Max池化”是获取最大值的运算， ${ } ^ { 6 6 } 2 \times 2 { } ^ { 5 }$ 表示目标区域的大小。如图所示，从2×2的区域中取出最大的元素。此外，这个例子中将步幅设为了2，所以2×2的窗口的移动间隔为2个元素。另外，一般来说，池化的窗口大小会和步幅设定成相同的值。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-14 Max池化的处理顺序
Context: 池化是缩小高、长方向上的空间的运算。比如，如图7-14所示，进行将2×2的区域集约成1个元素的处理，缩小空间大小。 图7-14的例子是按步幅2进行2×2的Max池化时的处理顺序。“Max池化”是获取最大值的运算， ${ } ^ { 6 6 } 2 \times 2 { } ^ { 5 }$ 表示目标区域的大小。如图所示，从2×2的区域中取出最大的元素。

[图像描述] part02_da7dd066cd2468edb1145f8a5cf4fc0c9b0a52f628fc4a33bd0d5d9bd2787605.jpg

This image displays a flat, gray silhouette of a scorpion enclosed within a thin gray square border on a white background. The scorpion is oriented diagonally, facing downward and to the right. Key anatomical features are represented in the silhouette, including a segmented body, two large pincers (pedipalps) extending forward, several legs, and a long, curled tail ending in a stinger. 

There is no visible text, OCR, or labels in the image. 

Technically and educationally, this graphic serves as a standard icon or symbol. It is likely used in biological, zoological, or hazard-related contexts to represent an arachnid, a venomous species, or a potential danger. Its simplified, silhouette style makes it suitable for use in diagrams, legends, or warning signs rather than as a detailed anatomical illustration.

另外，一般来说，池化的窗口大小会和步幅设定成相同的值。比如，3×3的窗口的步幅会设为3，4×4的窗口的步幅会设为4等。 除了Max池化之外，还有Average池化等。相对于Max池化是从目标区域中取出最大值，Average池化则是计算目标区域的平均值。在图像识别领域，主要使用Max池化。因此，本书中说到“池化层”时，指的是Max池化。

如图所示，从2×2的区域中取出最大的元素。此外，这个例子中将步幅设为了2，所以2×2的窗口的移动间隔为2个元素。另外，一般来说，池化的窗口大小会和步幅设定成相同的值。比如，3×3的窗口的步幅会设为3，4×4的窗口的步幅会设为4等。

7.3 池化层

池化是缩小高、长方向上的空间的运算。比如，如图7-14所示，进行将2×2的区域集约成1个元素的处理，缩小空间大小。

图7-14 Max池化的处理顺序

图7-14的例子是按步幅2进行2×2的Max池化时的处理顺序。“Max池化”是获取最大值的运算， ${ } ^ { 6 6 } 2 \times 2 { } ^ { 5 }$ 表示目标区域的大小。如图所示，从2×2的区域中取出最大的元素。此外，这个例子中将步幅设为了2，所以2×2的窗口的移动间隔为2个元素。另外，一般来说，池化的窗口大小会和步幅设定成相同的值。比如，3×3的窗口的步幅会设为3，4×4的窗口的步幅会设为4等。

除了Max池化之外，还有Average池化等。相对于Max池化是从目标区域中取出最大值，Average池化则是计算目标区域的平均值。在图像识别领域，主要使用Max池化。因此，本书中说到“池化层”时，指的是Max池化。

---

## 第 240 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-15 池化中通道数不变
Context: 经过池化运算，输入数据和输出数据的通道数不会发生变化。如图7-15所示，计算是按通道独立进行的。 对微小的位置变化具有鲁棒性(健壮)

池化层的特征

池化层有以下特征。

没有要学习的参数

池化层和卷积层不同，没有要学习的参数。池化只是从目标区域中取最大值(或者平均值)，所以不存在要学习的参数。

通道数不发生变化

经过池化运算，输入数据和输出数据的通道数不会发生变化。如图7-15所示，计算是按通道独立进行的。

图7-15 池化中通道数不变

对微小的位置变化具有鲁棒性(健壮)

输入数据发生微小偏差时，池化仍会返回相同的结果。因此，池化对输入数据的微小偏差具有鲁棒性。比如，3×3的池化的情况下，如图7-16所示，池化会吸收输入数据的偏差(根据数据的不同，结果有可能不一致)。

---

## 第 241 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-16 输入数据在宽度方向上只偏离1个元素时，输出仍为相同的结果(根据数据的不同，有时结果也不相同)
Context: 215 7.4 卷积层和池化层的实现

图7-16 输入数据在宽度方向上只偏离1个元素时，输出仍为相同的结果(根据数据的不同，有时结果也不相同)

7.4 卷积层和池化层的实现

前面我们详细介绍了卷积层和池化层，本节我们就用Python来实现这两个层。和第5章一样，也给进行实现的类赋予forward和backward方法，并使其可以作为模块使用。

大家可能会感觉卷积层和池化层的实现很复杂，但实际上，通过使用某种技巧，就可以很轻松地实现。本节将介绍这种技巧，将问题简化，然后再进行卷积层的实现。

7.4.1 4维数组

如前所述，CNN中各层间传递的数据是4维数据。所谓4维数据，比如数据的形状是(10,1,28,28)，则它对应10个高为28、长为28、通道为1的数据。

所谓4维数据，比如数据的形状是(10,1,28,28)，则它对应10个高为28、长为28、通道为1的数据。用Python来实现的话，如下所示。



这里，如果要访问第1个数据，只要写×[0]就可以了(注意Python的索引是从0开始的)。同样地，用×[1]可以访问第2个数据。

---

## 第 242 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-17 im2col的示意图
Context: im2col是一个函数，将输入数据展开以适合滤波器(权重)。如图7-17所示，对3维的输入数据应用im2col后，数据转换为2维矩阵(正确地讲，是把包含批数量的4维数据转换成了2维数据)。 im2col会把输入数据展开以适合滤波器(权重)。具体地说，如图7-18所示，对于输入数据，将应用滤波器的区域(3维方块)横向展开为1列。

具体地说，如图7-18所示，对于输入数据，将应用滤波器的区域(3维方块)横向展开为1列。im2col会在所有应用滤波器的地方进行这个展开处理。

如果要访问第1个数据的第1个通道的空间数据，可以写成下面这样。



像这样，CNN中处理的是4维数据，因此卷积运算的实现看上去会很复杂，但是通过使用下面要介绍的im2col这个技巧，问题就会变得很简单。

7.4.2 基于im2col的展开

如果老老实实地实现卷积运算，估计要重复好几层的for语句。这样的实现有点麻烦，而且，NumPy中存在使用for语句后处理变慢的缺点(NumPy中，访问元素时最好不要用for语句)。这里，我们不使用for语句，而是使用im2col这个便利的函数进行简单的实现。

im2col是一个函数，将输入数据展开以适合滤波器(权重)。

im2col是一个函数，将输入数据展开以适合滤波器(权重)。如图7-17所示，对3维的输入数据应用im2col后，数据转换为2维矩阵(正确地讲，是把包含批数量的4维数据转换成了2维数据)。

图7-17 im2col的示意图

im2col会把输入数据展开以适合滤波器(权重)。具体地说，如图7-18所示，对于输入数据，将应用滤波器的区域(3维方块)横向展开为1列。im2col会在所有应用滤波器的地方进行这个展开处理。

---

## 第 243 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-18 将滤波器的应用区域从头开始依次横向展开为1列
Context: 217 在图7-18中，为了便于观察，将步幅设置得很大，以使滤波器的应用区域不重叠。而在实际的卷积运算中，滤波器的应用区域几乎都是重叠的。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 在图7-18中，为了便于观察，将步幅设置得很大，以使滤波器的应用区域不重叠。而在实际的卷积运算中，滤波器的应用区域几乎都是重叠的。在滤波器的应用区域重叠的情况下，使用im2col展开后，展开后的元素个数会多于原方块的元素个数。因此，使用im2col的实现存在比普通的实现消耗更多内存的缺点。但是，汇总成一个大的矩阵进行计算，对计算机的计算颇有益处。

[图像描述] part02_eb97db0b3765744464283488e1aaf31fc5368867d567f4437c5ca350691d078c.jpg

Black silhouette of a bird—likely a crow or raven—standing in profile facing left, enclosed within a thin square border. The bird has a large rounded head, a moderately long pointed beak, an upright body, a long tail extending down to the lower right, and two thin legs with visible toes near the bottom edge. The image contains no visible text, labels, or OCR. It functions as a simple icon/logo-style graphic or generic bird silhouette rather than a detailed biological diagram; no species-specific markings are visible.

而在实际的卷积运算中，滤波器的应用区域几乎都是重叠的。在滤波器的应用区域重叠的情况下，使用im2col展开后，展开后的元素个数会多于原方块的元素个数。因此，使用im2col的实现存在比普通的实现消耗更多内存的缺点。但是，汇总成一个大的矩阵进行计算，对计算机的计算颇有益处。比如，在矩阵计算的库(线性代数库)等中，矩阵计算的实现已被高度最优化，可以高速地进行大矩阵的乘法运算。

但是，汇总成一个大的矩阵进行计算，对计算机的计算颇有益处。比如，在矩阵计算的库(线性代数库)等中，矩阵计算的实现已被高度最优化，可以高速地进行大矩阵的乘法运算。因此，通过归结到矩阵计算上，可以有效地利用线性代数库。 im2col这个名称是“image to column”的缩写，翻译过来就是“从图像到矩阵”的意思。Caffe、Chainer等深度学习框架中有名为im2col的函数，并且在卷积层的实现中，都使用了im2col。

因此，通过归结到矩阵计算上，可以有效地利用线性代数库。

图7-18 将滤波器的应用区域从头开始依次横向展开为1列

在图7-18中，为了便于观察，将步幅设置得很大，以使滤波器的应用区域不重叠。而在实际的卷积运算中，滤波器的应用区域几乎都是重叠的。在滤波器的应用区域重叠的情况下，使用im2col展开后，展开后的元素个数会多于原方块的元素个数。因此，使用im2col的实现存在比普通的实现消耗更多内存的缺点。但是，汇总成一个大的矩阵进行计算，对计算机的计算颇有益处。比如，在矩阵计算的库(线性代数库)等中，矩阵计算的实现已被高度最优化，可以高速地进行大矩阵的乘法运算。

因此，通过归结到矩阵计算上，可以有效地利用线性代数库。



im2col这个名称是“image to column”的缩写，翻译过来就是“从图像到矩阵”的意思。Caffe、Chainer等深度学习框架中有名为im2col的函数，并且在卷积层的实现中，都使用了im2col。

使用im2col展开输入数据后，之后就只需将卷积层的滤波器(权重)纵向展开为1列，并计算2个矩阵的乘积即可(参照图7-19)。这和全连接层的Affine层进行的处理基本相同。

如图7-19所示，基于im2col方式的输出结果是2维矩阵。因为CNN中数据会保存为4维数组，所以要将2维输出数据转换为合适的形状。以上就是卷积层的实现流程。

---

## 第 244 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-19 卷积运算的滤波器处理的细节：将滤波器纵向展开为1列，并计算和im2col展开的数据的矩阵乘积，最后转换(reshape)为输出数据的大小
Context: 第7章 卷积神经网络 7.4.3 卷积层的实现

图7-19 卷积运算的滤波器处理的细节：将滤波器纵向展开为1列，并计算和im2col展开的数据的矩阵乘积，最后转换(reshape)为输出数据的大小

7.4.3 卷积层的实现

本书提供了im2col函数，并将这个im2col函数作为黑盒(不关心内部实现)使用。im2col的实现内容在common/util.py中，它的实现(实质上)是一个10行左右的简单函数。有兴趣的读者可以参考。

im2col这一便捷函数具有以下接口。

im2col (input\_data, filter\_h, filter\_w, stride=1, pad=0)

● input data—由(数据量，通道，高，长)的4维数组构成的输入数据

● filter\_h滤波器的高

● filter\_w——滤波器的长

● stride—步幅

● pad ——填充

---

## 第 245 页

im2col会考虑滤波器大小、步幅、填充，将输入数据展开为2维数组。现在，我们来实际使用一下这个im2col。



这里举了两个例子。第一个是批大小为1、通道为3的7×7的数据，第二个的批大小为10，数据形状和第一个相同。分别对其应用im2col函数，在这两种情形下，第2维的元素个数均为75。这是滤波器(通道为3、大小为5×5)的元素个数的总和。批大小为1时，im2col的结果是(9，75)。而第2个例子中批大小为10，所以保存了10倍的数据，即(90，75)。

现在使用im2col来实现卷积层。这里我们将卷积层实现为名为Convolution的类。

---

## 第 246 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-20 基于NumPy的transpose的轴顺序的更改：通过指定索引(编号)，更改轴的顺序
Context: forward的实现中，最后会将输出大小转换为合适的形状。转换时使用了NumPy的transpose函数。transpose会更改多维数组的轴的顺序。如图7-20所示，通过指定从0开始的索引(编号)序列，就可以更改轴的顺序。 以上就是卷积层的forward处理的实现。

以上就是卷积层的forward处理的实现。通过使用im2col进行展开，基本上可以像实现全连接层的Afine层一样来实现(5.6节)。接下来是卷积层的反向传播的实现，因为和Afine层的实现有很多共通的地方，所以就不再介绍了。但有一点需要注意，在进行卷积层的反向传播时，必须进行im2col的逆处理。这可以使用本书提供的col2im函数(col2im的实现在common/util.

卷积层的初始化方法将滤波器(权重)、偏置、步幅、填充作为参数接收。滤波器是(FN，C，FH，FW)的4维形状。另外，FN、C、FH、FW分别是FilterNumber(滤波器数量)、Channel、Filter Height、Filter Width的缩写。

这里用粗体字表示Convolution层的实现中的重要部分。在这些粗体字部分，用im2col展开输入数据，并用reshape将滤波器展开为2维数组。然后，计算展开后的矩阵的乘积。

展开滤波器的部分(代码段中的粗体字)如图7-19所示，将各个滤波器的方块纵向展开为1列。这里通过reshape(FN，-1)将参数指定为-1，这是reshape的一个便利的功能。通过在reshape时指定为-1，reshape函数会自动计算-1维度上的元素个数，以使多维数组的元素个数前后一致。比如，(10,3,5,

比如，(10,3,5,5)形状的数组的元素个数共有750个，指定reshape(10,-1)后，就会转换成(10,75)形状的数组。

forward的实现中，最后会将输出大小转换为合适的形状。转换时使用了NumPy的transpose函数。transpose会更改多维数组的轴的顺序。如图7-20所示，通过指定从0开始的索引(编号)序列，就可以更改轴的顺序。



以上就是卷积层的forward处理的实现。通过使用im2col进行展开，基本上可以像实现全连接层的Afine层一样来实现(5.6节)。接下来是卷积层的反向传播的实现，因为和Afine层的实现有很多共通的地方，所以就不再介绍了。但有一点需要注意，在进行卷积层的反向传播时，必须进行im2col的逆处理。这可以使用本书提供的col2im函数(col2im的实现在common/util.

---

## 第 247 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-21 对输入数据展开池化的应用区域(2×2的池化的例子)
Context: 池化层的实现和卷积层相同，都使用im2col展开输入数据。不过，池化的情况下，在通道方向上是独立的，这一点和卷积层不同。具体地讲，如图7-21所示，池化的应用区域按通道单独展开。

具体地讲，如图7-21所示，池化的应用区域按通道单独展开。 像这样展开之后，只需对展开的矩阵求各行的最大值，并转换为合适的形状即可(图7-22)。

py中)来进行。除了使用col2im这一点，卷积层的反向传播和Affine层的实现方式都一样。卷积层的反向传播的实现在common/layer.py中，有兴趣的读者可以参考。

7.4.4 池化层的实现

池化层的实现和卷积层相同，都使用im2col展开输入数据。不过，池化的情况下，在通道方向上是独立的，这一点和卷积层不同。具体地讲，如图7-21所示，池化的应用区域按通道单独展开。

图7-21 对输入数据展开池化的应用区域(2×2的池化的例子)

像这样展开之后，只需对展开的矩阵求各行的最大值，并转换为合适的形状即可(图7-22)。

---

## 第 248 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-22 池化层的实现流程：池化的应用区域内的最大值元素用灰色表示
Context: 第7章 卷积神经网络 上面就是池化层的forward处理的实现流程。下面来看一下Python的实现示例。

图7-22 池化层的实现流程：池化的应用区域内的最大值元素用灰色表示

上面就是池化层的forward处理的实现流程。下面来看一下Python的实现示例。



如图7-22所示，池化层的实现按下面3个阶段进行。

---

## 第 249 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 各阶段的实现都很简单，只有一两行代码。 最大值的计算可以使用NumPy的np.max方法。np.max可以指定axis参数，并在这个参数指定的各个轴方向上求最大值。比如，如果写成np.max(x，axis=1)，就可以在输入x的第1维的各个轴方向上求最大值。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-23 简单CNN的网络构成
Context: 我们已经实现了卷积层和池化层，现在来组合这些层，搭建进行手写数字识别的CNN。这里要实现如图7-23所示的CNN。 224

[图像描述] part02_46f1f6b370294e504831f902828d5110d9a58426de6bdc34045671a9cfaeb364.jpg

The image shows a black silhouette of a bird against a white background, enclosed mostly within a thin black square outline. The bird faces left, with a rounded head, a long pointed beak, a plump body, a long tail extending past the lower right side of the square, and two thin legs with splayed toes that extend below the square’s bottom edge. No text, labels, or OCR is visible. The image functions as a simple icon or diagrammatic symbol of a bird, likely a crow or similar perching bird, but the species is not explicitly identified.

1.展开输入数据。

2.求各行的最大值。

3.转换为合适的输出大小。

各阶段的实现都很简单，只有一两行代码。

最大值的计算可以使用NumPy的np.max方法。np.max可以指定axis参数，并在这个参数指定的各个轴方向上求最大值。比如，如果写成np.max(x，axis=1)，就可以在输入x的第1维的各个轴方向上求最大值。

以上就是池化层的forward处理的介绍。如上所述，通过将输入数据展开为容易进行池化的形状，后面的实现就会变得非常简单。

关于池化层的backward处理，之前已经介绍过相关内容，这里就不再介绍了。另外，池化层的backward处理可以参考ReLU层的实现中使用的max的反向传播(5.5.1节)。池化层的实现在common/layer.py中，有兴趣的读者可以参考。

7.5 CNN的实现

我们已经实现了卷积层和池化层，现在来组合这些层，搭建进行手写数字识别的CNN。这里要实现如图7-23所示的CNN。

图7-23 简单CNN的网络构成

---

## 第 250 页

如图 7-23所示，网络的构成是“Convolution - ReLU - Pooling -Affine -ReLU - Affine - Softmax”，我们将它实现为名为SimpleConvNet的类。

首先来看一下SimpleConvNet的初始化(\_\_init\_\_)，取下面这些参数。

参数

● input\_dim——输入数据的维度：(通道，高，长)

● conv\_param——卷积层的超参数(字典)。字典的关键字如下：

filter\_num——滤波器的数量

filter\_size——滤波器的大小

stride—步幅

pad——填充

● hidden\_size—隐藏层(全连接)的神经元数量

● output\_size——输出层(全连接)的神经元数量

● weitght\_int\_std—初始化时权重的标准差

这里，卷积层的超参数通过名为conv\_param的字典传入。我们设想它会像{'filter\_num':30，'filter\_size':5，'pad':0，'stride':1}这样，保存必要的超参数值。

我们设想它会像{'filter\_num':30，'filter\_size':5，'pad':0，'stride':1}这样，保存必要的超参数值。

SimpleConvNet的初始化的实现稍长，我们分成3部分来说明，首先是初始化的最开始部分。

---

## 第 251 页

这里将由初始化参数传入的卷积层的超参数从字典中取了出来(以方便后面使用)，然后，计算卷积层的输出大小。接下来是权重参数的初始化部分。



学习所需的参数是第1层的卷积层和剩余两个全连接层的权重和偏置。将这些参数保存在实例变量的params字典中。将第1层的卷积层的权重设为关键字W1，偏置设为关键字b1。同样，分别用关键字w2、b2和关键字W3、b3来保存第2个和第3个全连接层的权重和偏置。

最后，生成必要的层。



从最前面开始按顺序向有序字典(0rderedDict)的layers中添加层。只有最后的SoftmaxWithLoss层被添加到别的变量lastLayer中。

以上就是SimpleConvNet的初始化中进行的处理。像这样初始化后，进行推理的predict方法和求损失函数值的loss方法就可以像下面这样实现。

---

## 第 252 页

这里，参数×是输入数据，t是教师标签。用于推理的predict方法从头开始依次调用已添加的层，并将结果传递给下一层。在求损失函数的oss方法中，除了使用predict方法进行的forward处理之外，还会继续进行forward处理，直到到达最后的SoftmaxWithLoss层。

接下来是基于误差反向传播法求梯度的代码实现。



参数的梯度通过误差反向传播法(反向传播)求出，通过把正向传播和反向传播组装在一起来完成。因为已经在各层正确实现了正向传播和反向传播的功能，所以这里只需要以合适的顺序调用即可。最后，把各个权重参数的梯度保存到grads字典中。这就是SimpleConvNet的实现。

---

## 第 253 页

现在，使用这个SimpleConvNet学习MNIST数据集。用于学习的代码与4.5节中介绍的代码基本相同，因此这里不再罗列(源代码在ch07/train\_convnet.py中)。

如果使用MNIST数据集训练SimpleConvNet，则训练数据的识别率为99.82%，测试数据的识别率为98.96%(每次学习的识别精度都会发生一些误差)。测试数据的识别率大约为99%，就小型网络来说，这是一个非常高的识别率。下一章，我们会通过进一步叠加层来加深网络，实现测试数据的识别率超过99%的网络。

如上所述，卷积层和池化层是图像识别中必备的模块。CNN可以有效读取图像中的某种特性，在手写数字识别中，还可以实现高精度的识别。

7.6 CNN的可视化

CNN中用到的卷积层在“观察”什么呢？

7.6 CNN的可视化

CNN中用到的卷积层在“观察”什么呢？本节将通过卷积层的可视化，探索CNN中到底进行了什么处理。

7.6.1 第1层权重的可视化

刚才我们对MNIST数据集进行了简单的CNN学习。当时，第1层的卷积层的权重的形状是(30,1,5,5)，即30个大小为5×5、通道为1的滤波器。滤波器大小是5×5、通道数是1，意味着滤波器可以可视化为1通道的灰度图像。现在，我们将卷积层(第1层)的滤波器显示为图像。这里，我们来比较一下学习前和学习后的权重，结果如图7-24所示(源代码在ch07/visualize\_filter.py中)。

这里，我们来比较一下学习前和学习后的权重，结果如图7-24所示(源代码在ch07/visualize\_filter.py中)。

图7-24中，学习前的滤波器是随机进行初始化的，所以在黑白的浓淡上没有规律可循，但学习后的滤波器变成了有规律的图像。我们发现，通过学习，滤波器被更新成了有规律的滤波器，比如从白到黑渐变的滤波器、含有块状区域(称为blob)的滤波器等。

---

## 第 254 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-25 对水平方向上和垂直方向上的边缘有响应的滤波器：输出图像1中，垂直方向的边缘上出现白色像素，输出图像2中，水平方向的边缘上出现很多白色像素
Context:

z-lib.sk).pdf: 图7-24 学习前和学习后的第1层的卷积层的权重：虽然权重的元素是实数，但是在图像的显示上，统一将最小值显示为黑色(0)，最大值显示为白色(255)
Context: 第7章 卷积神经网络 如果要问图7-24中右边的有规律的滤波器在“观察”什么，答案就是它在观察边缘(颜色变化的分界线)和斑块(局部的块状区域)等。

如果要问图7-24中右边的有规律的滤波器在“观察”什么，答案就是它在观察边缘(颜色变化的分界线)和斑块(局部的块状区域)等。比如，左半部分为白色、右半部分为黑色的滤波器的情况下，如图7-25所示，会对垂直方向上的边缘有响应。 7.6 CNN的可视化

比如，左半部分为白色、右半部分为黑色的滤波器的情况下，如图7-25所示，会对垂直方向上的边缘有响应。

图7-24 学习前和学习后的第1层的卷积层的权重：虽然权重的元素是实数，但是在图像的显示上，统一将最小值显示为黑色(0)，最大值显示为白色(255)

如果要问图7-24中右边的有规律的滤波器在“观察”什么，答案就是它在观察边缘(颜色变化的分界线)和斑块(局部的块状区域)等。比如，左半部分为白色、右半部分为黑色的滤波器的情况下，如图7-25所示，会对垂直方向上的边缘有响应。

图7-25 对水平方向上和垂直方向上的边缘有响应的滤波器：输出图像1中，垂直方向的边缘上出现白色像素，输出图像2中，水平方向的边缘上出现很多白色像素

---

## 第 255 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-26 CNN的卷积层中提取的信息。

sk, z-lib.sk).pdf: 图7-26 CNN的卷积层中提取的信息。第1层的神经元对边缘或斑块有响应，第3层对纹理有响应，第5层对物体部件有响应，最后的全连接层对物体的类别(狗或车)有响应(图像引用自文献[19])
Context: 图7-26中展示了进行一般物体识别(车或狗等)的8层CNN。

这个网络结构的名称是下一节要介绍的AlexNet。AlexNet网络结构堆叠了多层卷积层和池化层，最后经过全连接层输出结果。图7-26的方块表示的是中间数据，对于这些中间数据，会连续应用卷积运算。 230

图7-25中显示了选择两个学习完的滤波器对输入图像进行卷积处理时的结果。我们发现“滤波器1”对垂直方向上的边缘有响应，“滤波器2”对水平方向上的边缘有响应。

由此可知，卷积层的滤波器会提取边缘或斑块等原始信息。而刚才实现的CNN会将这些原始信息传递给后面的层。

7.6.2 基于分层结构的信息提取

上面的结果是针对第1层的卷积层得出的。第1层的卷积层中提取了边缘或斑块等“低级”信息，那么在堆叠了多层的CNN中，各层中又会提取什么样的信息呢？

根据深度学习的可视化相关的研究[17][18]，随着层次加深，提取的信息(正确地讲，是反映强烈的神经元)也越来越抽象。

图7-26中展示了进行一般物体识别(车或狗等)的8层CNN。这个网络结构的名称是下一节要介绍的AlexNet。AlexNet网络结构堆叠了多层卷积层和池化层，最后经过全连接层输出结果。图7-26的方块表示的是中间数据，对于这些中间数据，会连续应用卷积运算。

图7-26 CNN的卷积层中提取的信息。第1层的神经元对边缘或斑块有响应，第3层对纹理有响应，第5层对物体部件有响应，最后的全连接层对物体的类别(狗或车)有响应(图像引用自文献[19])

---

## 第 256 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-27 LeNet的网络结构(引用自文献[20])
Context: LeNet在1998年被提出，是进行手写数字识别的网络。如图7-27所示，它有连续的卷积层和池化层(正确地讲，是只“抽选元素”的子采样层)，最后经全连接层输出结果。 和“现在的CNN”相比，LeNet有几个不同点。第一个不同点在于激活函数。LeNet中使用sigmoid函数，而现在的CNN中主要使用ReLU函数。

第一个不同点在于激活函数。LeNet中使用sigmoid函数，而现在的CNN中主要使用ReLU函数。此外，原始的LeNet中使用子采样(subsampling)缩小中间数据的大小，而现在的CNN中Max池化是主流。

如图7-26所示，如果堆叠了多层卷积层，则随着层次加深，提取的信息也愈加复杂、抽象，这是深度学习中很有意思的一个地方。最开始的层对简单的边缘有响应，接下来的层对纹理有响应，再后面的层对更加复杂的物体部件有响应。也就是说，随着层次加深，神经元从简单的形状向“高级”信息变化。换句话说，就像我们理解东西的“含义”一样，响应的对象在逐渐变化。

7.7 具有代表性的CNN

关于CNN，迄今为止已经提出了各种网络结构。这里，我们介绍其中特别重要的两个网络，一个是在1998年首次被提出的CNN元祖LeNet[20]，另一个是在深度学习受到关注的2012年被提出的AlexNet[21]。

7.7.

7.7.1 LeNet

LeNet在1998年被提出，是进行手写数字识别的网络。如图7-27所示，它有连续的卷积层和池化层(正确地讲，是只“抽选元素”的子采样层)，最后经全连接层输出结果。

图7-27 LeNet的网络结构(引用自文献[20])

和“现在的CNN”相比，LeNet有几个不同点。第一个不同点在于激活函数。LeNet中使用sigmoid函数，而现在的CNN中主要使用ReLU函数。此外，原始的LeNet中使用子采样(subsampling)缩小中间数据的大小，而现在的CNN中Max池化是主流。

---

## 第 257 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图7-28 AlexNet(根据文献[21]生成)
Context: 在LeNet问世20多年后，AlexNet被发布出来。AlexNet是引发深度学习热潮的导火线，不过它的网络结构和LeNet基本上没有什么不同，如图7-28所示。 AlexNet叠有多个卷积层和池化层，最后经由全连接层输出结果。虽然结构上AlexNet和LeNet没有大的不同，但有以下几点差异。

综上，LeNet与现在的CNN虽然有些许不同，但差别并不是那么大。想到LeNet是20多年前提出的最早的CNN，还是很令人称奇的。

7.7.2 AlexNet

在LeNet问世20多年后，AlexNet被发布出来。AlexNet是引发深度学习热潮的导火线，不过它的网络结构和LeNet基本上没有什么不同，如图7-28所示。

图7-28 AlexNet(根据文献[21]生成)

AlexNet叠有多个卷积层和池化层，最后经由全连接层输出结果。虽然结构上AlexNet和LeNet没有大的不同，但有以下几点差异。

● 激活函数使用 $\mathrm { R e L U _ { c } }$

● 使用进行局部正规化的 LRN(Local Response Normalization)层。

● 使用 Dropout (6.4.3 节)。

如上所述，关于网络结构，LeNet和AlexNet没有太大的不同。

● 使用 Dropout (6.4.3 节)。

如上所述，关于网络结构，LeNet和AlexNet没有太大的不同。但是，围绕它们的环境和计算机技术有了很大的进步。具体地说，现在任何人都可以获得大量的数据。而且，擅长大规模并行计算的GPU得到普及，高速进行大量的运算已经成为可能。大数据和GPU已成为深度学习发展的巨大的原动力。

---

## 第 258 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第7章 卷积神经网络 大多数情况下，深度学习(加深了层次的网络)存在大量的参数。因此，学习需要大量的计算，并且需要使那些参数“满意”的大量数据。可以说是GPU和大数据给这些课题带来了希望。

[图像描述] part02_9ddcff4e5e9101853fb07d131a96a20fee3ddc2195ded3de43d102b1d2871e61.jpg

Black silhouette of a bird, shown in profile facing left, positioned inside a thin black square outline on a white background. The bird has a rounded head, a pointed beak, a plump body, a long tail extending toward the lower right, and two thin legs with visible toes near the bottom edge. No visible text, labels, logos, or diagrams are present. The image is a simple graphic/silhouette illustration, suitable as an icon or ornithological clip-art reference; it does not provide biological detail beyond general bird shape.

大多数情况下，深度学习(加深了层次的网络)存在大量的参数。因此，学习需要大量的计算，并且需要使那些参数“满意”的大量数据。可以说是GPU和大数据给这些课题带来了希望。

7.8 小结

本章介绍了CNN。构成CNN的基本模块的卷积层和池化层虽然有些复杂，但是一旦理解了，之后就只是如何使用它们的问题了。本章为了使读者在实现层面上理解卷积层和池化层，花了不少时间进行介绍。在图像处理领域，几乎毫无例外地都会使用CNN。请扎实地理解本章的内容，然后进入最后一章的学习。

本章所学的内容

● CNN在此前的全连接层的网络中新增了卷积层和池化层。

● 使用im2col函数可以简单、高效地实现卷积层和池化层。

● 使用im2col函数可以简单、高效地实现卷积层和池化层。

● 通过CNN的可视化，可知随着层次变深，提取的信息愈加高级。

● LeNet 和 AlexNet是 CNN的代表性网络。

● 在深度学习的发展中，大数据和GPU做出了很大的贡献。

---

## 第 259 页

[Unsearchable PDF page 259]

---

## 第 260 页

第8章深度学习

深度学习是加深了层的深度神经网络。基于之前介绍的网络，只需通过叠加层，就可以创建深度网络。本章我们将看一下深度学习的性质、课题和可能性，然后对当前的深度学习进行概括性的说明。

8.1 加深网络

关于神经网络，我们已经学了很多东西，比如构成神经网络的各种层、学习时的有效技巧、对图像特别有效的CNN、参数的最优化方法等，这些都是深度学习中的重要技术。本节我们将这些已经学过的技术汇总起来，创建一个深度网络，挑战MNIST数据集的手写数字识别。

8.1.1 向更深的网络出发

话不多说，这里我们来创建一个如图8-1所示的网络结构的CNN(一个比之前的网络都深的网络)。这个网络参考了下一节要介绍的VGG。

这个网络参考了下一节要介绍的VGG。

如图8-1所示，这个网络的层比之前实现的网络都更深。这里使用的卷积层全都是3×3的小型滤波器，特点是随着层的加深，通道数变大(卷积层的通道数从前面的层开始按顺序以16、16、32、32、64、64的方式增加)。此外，如图8-1所示，插入了池化层，以逐渐减小中间数据的空间大小；并且，后面的全连接层中使用了Dropout层。

---

## 第 261 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-1 进行手写数字识别的深度CNN
Context: 如图8-1所示，这个网络的层比之前实现的网络都更深。这里使用的卷积层全都是3×3的小型滤波器，特点是随着层的加深，通道数变大(卷积层的通道数从前面的层开始按顺序以16、16、32、32、64、64的方式增加)。

此外，如图8-1所示，插入了池化层，以逐渐减小中间数据的空间大小；并且，后面的全连接层中使用了Dropout层。 这个网络使用He初始值作为权重的初始值，使用Adam更新权重参数。把上述内容总结起来，这个网络有如下特点。

图8-1 进行手写数字识别的深度CNN

这个网络使用He初始值作为权重的初始值，使用Adam更新权重参数。把上述内容总结起来，这个网络有如下特点。

● 基于3×3的小型滤波器的卷积层。

● 激活函数是ReLU。

● 全连接层的后面使用 Dropout 层。

● 基于Adam的最优化。

● 使用He初始值作为权重初始值。

从这些特征中可以看出，图8-1的网络中使用了多个之前介绍的神经网络技术。现在，我们使用这个网络进行学习。先说一下结论，这个网络的识别精度为99.38%①，可以说是非常优秀的性能了！

①最终的识别精度有少许偏差，不过在这个网络中，识别精度大体上都会超过99%。

---

## 第 262 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: ①最终的识别精度有少许偏差，不过在这个网络中，识别精度大体上都会超过99%。 实现图8-1的网络的源代码在ch08/deep\_convnet.py中，训练用的代码在ch08/train\_deepnet.py中。虽然使用这些代码可以重现这里进行的学习，不过深度网络的学习需要花费较多的时间(大概要半天以上)。本书以ch08/deep\_conv\_net\_params.pkl的形式给出了学习完的权重参数。刚才的deep\_convnet.py备有读入学习完的参数的功能，请根据需要进行使用。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-2识别错误的图像的例子：各个图像的左上角显示了正确解标签，右下角显示了本网络的推理结果
Context: 图8-1的网络的错误识别率只有0.62%。这里我们实际看一下在什么样的图像上发生了识别错误。图8-2中显示了识别错误的例子。 观察图8-2可知，这些图像对于我们人类而言也很难判断。

[图像描述] part02_36136ab718e50fb0a8f5fbf3414ca468edad32db85764d5cffeeb616e7aeb5d9.jpg

The image displays a solid black silhouette of a bird standing in profile, facing right, enclosed within a thin black square border. The bird has a distinct pointed beak, a rounded head, a sloping back, a long tail pointing downward to the right, and two thin legs with visible toes. No text, labels, or interior details are present. This type of diagram is typically used in ornithology or field guides to help identify birds based on their overall shape, posture, and outline rather than color or markings.

图8-2中显示了识别错误的例子。 观察图8-2可知，这些图像对于我们人类而言也很难判断。实际上，这里面有几个图像很难判断是哪个数字，即使是我们人类，也同样会犯“识别错误”。比如，左上角的图像(正确解是“6”)看上去像“0”，它旁边的图像(正确解是“3”)看上去像“5”。整体上，“1”和“7”、“0”和“6”、“3”和“5”的组合比较容易混淆。通过这些例子，相信大家可以理解为何会发生识别错误了吧。

实现图8-1的网络的源代码在ch08/deep\_convnet.py中，训练用的代码在ch08/train\_deepnet.py中。虽然使用这些代码可以重现这里进行的学习，不过深度网络的学习需要花费较多的时间(大概要半天以上)。本书以ch08/deep\_conv\_net\_params.pkl的形式给出了学习完的权重参数。刚才的deep\_convnet.py备有读入学习完的参数的功能，请根据需要进行使用。

图8-1的网络的错误识别率只有0.62%。这里我们实际看一下在什么样的图像上发生了识别错误。图8-2中显示了识别错误的例子。

图8-2识别错误的图像的例子：各个图像的左上角显示了正确解标签，右下角显示了本网络的推理结果

观察图8-2可知，这些图像对于我们人类而言也很难判断。

实际上，这里面有几个图像很难判断是哪个数字，即使是我们人类，也同样会犯“识别错误”。比如，左上角的图像(正确解是“6”)看上去像“0”，它旁边的图像(正确解是“3”)看上去像“5”。整体上，“1”和“7”、“0”和“6”、“3”和“5”的组合比较容易混淆。通过这些例子，相信大家可以理解为何会发生识别错误了吧。

这次的深度CNN尽管识别精度很高，但是对于某些图像，也犯了和人类同样的“识别错误”。从这一点上，我们也可以感受到深度CNN中蕴藏着巨大的可能性。

---

## 第 263 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-3 针对MNIST数据集的各种方法的排行(引自文献[32]：2016年6月)
Context: 在一个标题为“What is the class of this image?”的网站[32]上，以排行榜的形式刊登了目前为止通过论文等渠道发表的针对各种数据集的方法的识别精度(图8-3)。 观察图8-3的排行结果，可以发现“Neural Networks”“Deep”“Convolutional”等关键词特别显眼。

观察图8-3的排行结果，可以发现“Neural Networks”“Deep”“Convolutional”等关键词特别显眼。实际上，排行榜上的前几名大都是基于CNN的方法。顺便说一下，截止到2016年6月，对MNIST数据集的最高识别精度是99.79%(错误识别率为0.21%)，该方法也是以CNN为基础的[33]。不过，它用的CNN并不是特别深层的网络(卷积层为2层、全连接层为2层的网络)。

8.1.2 进一步提高识别精度

在一个标题为“What is the class of this image?”的网站[32]上，以排行榜的形式刊登了目前为止通过论文等渠道发表的针对各种数据集的方法的识别精度(图8-3)。

图8-3 针对MNIST数据集的各种方法的排行(引自文献[32]：2016年6月)

观察图8-3的排行结果，可以发现“Neural Networks”“Deep”“Convolutional”等关键词特别显眼。实际上，排行榜上的前几名大都是基于CNN的方法。顺便说一下，截止到2016年6月，对MNIST数据集的最高识别精度是99.79%(错误识别率为0.21%)，该方法也是以CNN为基础的[33]。不过，它用的CNN并不是特别深层的网络(卷积层为2层、全连接层为2层的网络)。

---

## 第 264 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第8章 深度学习 对于MNIST数据集，层不用特别深就获得了(目前)最高的识别精度。一般认为，这是因为对于手写数字识别这样一个比较简单的任务，没有必要将网络的表现力提高到那么高的程度。因此，可以说加深层的好处并不大。而之后要介绍的大规模的一般物体识别的情况，因为问题复杂，所以加深层对提高识别精度大有裨益。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-4 Data Augmentation的例子
Context: Data Augmentation基于算法“人为地”扩充输入图像(训练图像)。具体地说，如图8-4所示，对于输入图像，通过施加旋转、垂直或水平方向上的移动等微小变化，增加图像的数量。这在数据集的图像数量有限时尤其有效。 除了如图8-4所示的变形之外，Data Augmentation还可以通过其他各种方法扩充图像，比如裁剪图像的“crop处理”、将图像左右翻转的“flip处理”①等。

[图像描述] part02_4f8ffd16cd627278880bc7b6036af7cffee25f664c89752937671f437c3bbf57.jpg

The image shows a solid black silhouette of a bird inside a thin square frame, on a white background. No text, labels, or OCR content is visible. The bird faces right, with a rounded head and a long, pointed beak; its body is upright, with a long tail angled down toward the lower right. Two thin legs with spread claws are visible near the bottom edge. The tail extends slightly beyond the bottom-right side of the square border. The silhouette resembles a crow, raven, grackle, or similar corvid, but the species is not identifiable with certainty. The image functions as a simple graphic icon or logo-like illustration rather than an educational diagram; no technical relationships or measurements are shown.

对于一般的图像，施加亮度等外观上的变化、放大缩小等尺度上的变化也是有效的。不管怎样，通过DataAugmentation巧妙地增加训练图像，就可以提高深度学习的识别精度。虽然这个看上去只是一个简单的技巧，不过经常会有很好的效果。这里，我们不进行DataAugmentation的实现，不过这个技巧的实现比较简单，有兴趣的读者请自己试一下。

对于MNIST数据集，层不用特别深就获得了(目前)最高的识别精度。一般认为，这是因为对于手写数字识别这样一个比较简单的任务，没有必要将网络的表现力提高到那么高的程度。因此，可以说加深层的好处并不大。而之后要介绍的大规模的一般物体识别的情况，因为问题复杂，所以加深层对提高识别精度大有裨益。

参考刚才排行榜中前几名的方法，可以发现进一步提高识别精度的技术和线索。比如，集成学习、学习率衰减、DataAugmentation(数据扩充)等都有助于提高识别精度。尤其是DataAugmentation，虽然方法很简单，但在提高识别精度上效果显著。

Data Augmentation基于算法“人为地”扩充输入图像(训练图像)。

Data Augmentation基于算法“人为地”扩充输入图像(训练图像)。具体地说，如图8-4所示，对于输入图像，通过施加旋转、垂直或水平方向上的移动等微小变化，增加图像的数量。这在数据集的图像数量有限时尤其有效。

图8-4 Data Augmentation的例子

除了如图8-4所示的变形之外，Data Augmentation还可以通过其他各种方法扩充图像，比如裁剪图像的“crop处理”、将图像左右翻转的“flip处理”①等。对于一般的图像，施加亮度等外观上的变化、放大缩小等尺度上的变化也是有效的。不管怎样，通过DataAugmentation巧妙地增加训练图像，就可以提高深度学习的识别精度。虽然这个看上去只是一个简单的技巧，不过经常会有很好的效果。

虽然这个看上去只是一个简单的技巧，不过经常会有很好的效果。这里，我们不进行DataAugmentation的实现，不过这个技巧的实现比较简单，有兴趣的读者请自己试一下。

①flip处理只在不需要考虑图像对称性的情况下有效。

---

## 第 265 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-5 5×5的卷积运算的例子
Context: 下面我们说一下加深层的好处。其中一个好处就是可以减少网络的参数数量。说得详细一点，就是与没有加深层的网络相比，加深了层的网络可以用更少的参数达到同等水平(或者更强)的表现力。这一点结合卷积运算中的滤波器大小来思考就好理解了。比如，图8-5展示了由5×5的滤波器构成的卷积层。 240

8.1.3 加深层的动机

关于加深层的重要性，现状是理论研究还不够透彻。尽管目前相关理论还比较贫乏，但是有几点可以从过往的研究和实验中得以解释(虽然有一些直观)。本节就加深层的重要性，给出一些增补性的数据和说明。

首先，从以ILSVRC为代表的大规模图像识别的比赛结果中可以看出加深层的重要性(详细内容请参考下一节)。这种比赛的结果显示，最近前几名的方法多是基于深度学习的，并且有逐渐加深网络的层的趋势。也就是说，可以看到层越深，识别性能也越高。

下面我们说一下加深层的好处。其中一个好处就是可以减少网络的参数数量。

下面我们说一下加深层的好处。其中一个好处就是可以减少网络的参数数量。说得详细一点，就是与没有加深层的网络相比，加深了层的网络可以用更少的参数达到同等水平(或者更强)的表现力。这一点结合卷积运算中的滤波器大小来思考就好理解了。比如，图8-5展示了由5×5的滤波器构成的卷积层。

图8-5 5×5的卷积运算的例子

---

## 第 266 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 一次5×5的卷积运算的区域可以由两次3×3的卷积运算抵充。并且，相对于前者的参数数量25(5×5)，后者一共是 $1 8 \left( 2 \times 3 \times 3 \right)$ ，通过叠加卷积层，参数数量减少了。而且，这个参数数量之差会随着层的加深而变大。比如，重复三次3×3的卷积运算时，参数的数量总共是27。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-6 重复两次3×3的卷积层的例子
Context: 这里希望大家考虑一下输出数据的各个节点是从输入数据的哪个区域计算出来的。显然，在图8-5的例子中，每个输出节点都是从输入数据的某个5×5的区域算出来的。接下来我们思考一下图8-6中重复两次3×3的卷积运算的情形。此时，每个输出节点将由中间数据的某个3×3的区域计算出来。

[图像描述] part02_23c39714e0eee57e37426b087529c0dd550af5fb78100a8a3be4345be3407e89.jpg

Black silhouette of a standing bird shown in profile, facing left, inside a rectangular black-line frame. The bird has a rounded body, a pointed beak, a long tail extending toward the lower right, and thin legs with spread toes; parts of the tail and feet overlap or extend past the frame. No visible text, labels, or OCR. The image functions as a simple icon/diagram of bird form, useful for shape recognition or as a logo-style silhouette; species is not identifiable from the image alone.

此时，每个输出节点将由中间数据的某个3×3的区域计算出来。那么，中间数据的3×3的区域又是由前一个输入数据的哪个区域计算出来的呢？仔细观察图8-6，可知它对应一个5×5的区域。也就是说，图8-6的输出数据是“观察”了输入数据的某个5×5的区域后计算出来的。 一次5×5的卷积运算的区域可以由两次3×3的卷积运算抵充。并且，相对于前者的参数数量25(5×5)，后者一共是 $1 8 \left( 2 \times 3 \times 3 \right)$ ，通过叠加卷积层，参数数量减少了。

比如，重复三次3×3的卷积运算时，参数的数量总共是27。而为了用一次卷积运算“观察”与之相同的区域，需要一个7×7的滤波器，此时的参数数量是49。 叠加小型滤波器来加深网络的好处是可以减少参数的数量，扩大感受野(receptive field，给神经元施加变化的某个局部空间区域)。并且，通过叠加层，将ReLU等激活函数夹在卷积层的中间，进一步提高了网络的表现力。这是因为向网络添加了基于激活函数的“非线性”表现力，通过非线性函数的叠加，可以表现更加复杂的东西。

而且，这个参数数量之差会随着层的加深而变大。比如，重复三次3×3的卷积运算时，参数的数量总共是27。而为了用一次卷积运算“观察”与之相同的区域，需要一个7×7的滤波器，此时的参数数量是49。

这里希望大家考虑一下输出数据的各个节点是从输入数据的哪个区域计算出来的。显然，在图8-5的例子中，每个输出节点都是从输入数据的某个5×5的区域算出来的。接下来我们思考一下图8-6中重复两次3×3的卷积运算的情形。此时，每个输出节点将由中间数据的某个3×3的区域计算出来。那么，中间数据的3×3的区域又是由前一个输入数据的哪个区域计算出来的呢？仔细观察图8-6，可知它对应一个5×5的区域。也就是说，图8-6的输出数据是“观察”了输入数据的某个5×5的区域后计算出来的。

图8-6 重复两次3×3的卷积层的例子

一次5×5的卷积运算的区域可以由两次3×3的卷积运算抵充。

并且，相对于前者的参数数量25(5×5)，后者一共是 $1 8 \left( 2 \times 3 \times 3 \right)$ ，通过叠加卷积层，参数数量减少了。而且，这个参数数量之差会随着层的加深而变大。比如，重复三次3×3的卷积运算时，参数的数量总共是27。而为了用一次卷积运算“观察”与之相同的区域，需要一个7×7的滤波器，此时的参数数量是49。

而为了用一次卷积运算“观察”与之相同的区域，需要一个7×7的滤波器，此时的参数数量是49。



叠加小型滤波器来加深网络的好处是可以减少参数的数量，扩大感受野(receptive field，给神经元施加变化的某个局部空间区域)。并且，通过叠加层，将ReLU等激活函数夹在卷积层的中间，进一步提高了网络的表现力。这是因为向网络添加了基于激活函数的“非线性”表现力，通过非线性函数的叠加，可以表现更加复杂的东西。

---

## 第 267 页

加深层的另一个好处就是使学习更加高效。与没有加深层的网络相比，通过加深层，可以减少学习数据，从而高效地进行学习。为了直观地理解这一点，大家可以回忆一下7.6节的内容。7.6节中介绍了CNN的卷积层会分层次地提取信息。具体地说，在前面的卷积层中，神经元会对边缘等简单的形状有响应，随着层的加深，开始对纹理、物体部件等更加复杂的东西有响应。

我们先牢记这个网络的分层结构，然后考虑一下“狗”的识别问题。要用浅层网络解决这个问题的话，卷积层需要一下子理解很多“狗”的特征。“狗”有各种各样的种类，根据拍摄环境的不同，外观变化也很大。

“狗”有各种各样的种类，根据拍摄环境的不同，外观变化也很大。因此，要理解“狗”的特征，需要大量富有差异性的学习数据，而这会导致学习需要花费很多时间。

不过，通过加深网络，就可以分层次地分解需要学习的问题。因此，各层需要学习的问题就变成了更简单的问题。比如，最开始的层只要专注于学习边缘就好，这样一来，只需用较少的学习数据就可以高效地进行学习。这是为什么呢？因为和印有“狗”的照片相比，包含边缘的图像数量众多，并且边缘的模式比“狗”的模式结构更简单。

通过加深层，可以分层次地传递信息，这一点也很重要。

通过加深层，可以分层次地传递信息，这一点也很重要。比如，因为提取了边缘的层的下一层能够使用边缘的信息，所以应该能够高效地学习更加高级的模式。也就是说，通过加深层，可以将各层要学习的问题分解成容易解决的简单问题，从而可以进行高效的学习。

以上就是对加深层的重要性的增补性说明。不过，这里需要注意的是近几年的深层化是由大数据、计算能力等即便加深层也能正确地进行学习的新技术和环境支撑的。

8.2 深度学习的小历史

一般认为，现在深度学习之所以受到大量关注，其契机是2012年举办的大规模图像识别大赛ILSVRC(ImageNet Large Scale Visual RecognitionChallenge)。

在那年的比赛中，基于深度学习的方法(通称AlexNet)以压倒性的优势胜出，彻底颠覆了以往的图像识别方法。2012年深度学习的这场逆袭成为一个转折点，在之后的比赛中，深度学习一直活跃在舞台中央。本节我们以ⅡLSVRC这个大规模图像识别比赛为轴，看一下深度学习最近的发展趋势。

---

## 第 268 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-7 大规模数据集ImageNet的数据例(引用自文献[25])
Context: ImageNet[25]是拥有超过100万张图像的数据集。如图8-7所示，它包含了各种各样的图像，并且每张图像都被关联了标签(类别名)。每年都会举办使用这个巨大数据集的ILSVRC图像识别大赛。 ILSVRC大赛有多个测试项目，其中之一是“类别分类”(classification)，在该项目中，会进行1000个类别的分类，比试识别精度。

ILSVRC大赛有多个测试项目，其中之一是“类别分类”(classification)，在该项目中，会进行1000个类别的分类，比试识别精度。我们来看一下最近几年的ⅡLSVRC大赛的类别分类项目的结果。图8-8中展示了从2010年到2015年的优胜队伍的成绩。这里，将前5类中出现正确解的情况视为“正确”此时的错误识别率用柱形图来表示。

8.2.1 ImageNet

ImageNet[25]是拥有超过100万张图像的数据集。如图8-7所示，它包含了各种各样的图像，并且每张图像都被关联了标签(类别名)。每年都会举办使用这个巨大数据集的ILSVRC图像识别大赛。

图8-7 大规模数据集ImageNet的数据例(引用自文献[25])

ILSVRC大赛有多个测试项目，其中之一是“类别分类”(classification)，在该项目中，会进行1000个类别的分类，比试识别精度。我们来看一下最近几年的ⅡLSVRC大赛的类别分类项目的结果。图8-8中展示了从2010年到2015年的优胜队伍的成绩。这里，将前5类中出现正确解的情况视为“正确”此时的错误识别率用柱形图来表示。

图8-8中需要注意的是，以2012年为界，之后基于深度学习的方法一直居于首位。

图8-8中需要注意的是，以2012年为界，之后基于深度学习的方法一直居于首位。实际上，我们发现2012年的AlexNet大幅降低了错误识别率。并且，此后基于深度学习的方法不断在提升识别精度。特别是2015年的ResNet(一个超过150层的深度网络)将错误识别率降低到了3.5%。据说这个结果甚至超过了普通人的识别能力。

这些年深度学习取得了不斐的成绩，其中VGG、GoogLeNet、ResNet已广为人知，在与深度学习有关的各种场合都会遇到这些网络。下面我们就来简单地介绍一下这3个有名的网络。

---

## 第 269 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: VGG中需要注意的地方是，基于3×3的小型滤波器的卷积层的运算是连续进行的。如图8-9所示，重复进行“卷积层重叠2次到4次，再通过池化层将大小减半”的处理，最后经由全连接层输出结果。 VGG在2014年的比赛中最终获得了第2名的成绩(下一节介绍的GoogleNet是2014年的第1名)。虽然在性能上不及GoogleNet，但因为VGG结构简单，应用性强，所以很多技术人员都喜欢使用基于VGG 的网络。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-8 ILSCRV优胜队伍的成绩演变：竖轴是错误识别率，横轴是年份。横轴的括号内是队伍名或者方法名
Context: 8.2.2 VGG

[图像描述] part02_9964f4c4a6e39ecc7772a101cf5ff21dd18ff049f5a40dc1448757c0cdf38715.jpg

The image is a black silhouette of a bird, resembling a crow or raven, against a white background within a thin black rectangular border. The bird stands in profile facing right, with a rounded head, pointed beak, solid body, and long tail angled down and to the right. Two thin legs and splayed clawed feet are visible at the bottom; the tail appears to extend near or past the lower-right border. No visible text, labels, captions, or logos are present. It functions as a generic icon/clip-art-style bird silhouette rather than a species-specific technical diagram.

8.2.2 VGG

VGG是由卷积层和池化层构成的基础的CNN。不过，如图8-9所示，它的特点在于将有权重的层(卷积层或者全连接层)叠加至16层(或者19层)，具备了深度(根据层的深度，有时也称为“VGG16”或“VGG19”)。

VGG中需要注意的地方是，基于3×3的小型滤波器的卷积层的运算是连续进行的。如图8-9所示，重复进行“卷积层重叠2次到4次，再通过池化层将大小减半”的处理，最后经由全连接层输出结果。



VGG在2014年的比赛中最终获得了第2名的成绩(下一节介绍的GoogleNet是2014年的第1名)。虽然在性能上不及GoogleNet，但因为VGG结构简单，应用性强，所以很多技术人员都喜欢使用基于VGG 的网络。

---

## 第 270 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-10 GoogLeNet(引用自文献[23])
Context: GoogLeNet的网络结构如图8-10所示。图中的矩形表示卷积层、池化层等。 只看图的话，这似乎是一个看上去非常复杂的网络结构，但实际上它基本上和之前介绍的CNN结构相同。不过，GoogLeNet的特征是，网络不仅在纵向上有深度，在横向上也有深度(广度)。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-9 VGG(根据文献[22]生成)
Context: 第8章 深度学习 8.2.3 GoogLeNet

图8-9 VGG(根据文献[22]生成)

8.2.3 GoogLeNet

GoogLeNet的网络结构如图8-10所示。图中的矩形表示卷积层、池化层等。

图8-10 GoogLeNet(引用自文献[23])

只看图的话，这似乎是一个看上去非常复杂的网络结构，但实际上它基本上和之前介绍的CNN结构相同。不过，GoogLeNet的特征是，网络不仅在纵向上有深度，在横向上也有深度(广度)。

GoogLeNet在横向上有“宽度”，这称为“Inception结构”，以图8-11所示的结构为基础。

如图8-11所示，Inception结构使用了多个大小不同的滤波器(和池化)，最后再合并它们的结果。GoogLeNet的特征就是将这个Inception结构用作一个构件(构成元素)。此外，在GoogLeNet中，很多地方都使用了大小为

---

## 第 271 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-11 GoogLeNet的Inception结构(引用自文献[23])
Context: 245 1×1的滤波器的卷积层。这个1×1的卷积运算通过在通道方向上减小大小，有助于减少参数和实现高速化处理(具体请参考原始论文2])。

图8-11 GoogLeNet的Inception结构(引用自文献[23])

1×1的滤波器的卷积层。这个1×1的卷积运算通过在通道方向上减小大小，有助于减少参数和实现高速化处理(具体请参考原始论文2])。

8.2.4 ResNet

ResNet[24]是微软团队开发的网络。它的特征在于具有比以前的网络更深的结构。

我们已经知道加深层对于提升性能很重要。但是，在深度学习中，过度加深层的话，很多情况下学习将不能顺利进行，导致最终性能不佳。ResNet中，为了解决这类问题，导入了“快捷结构”(也称为“捷径”或“小路”)。导入这个快捷结构后，就可以随着层的加深而不断提高性能了（当然，层的加深也是有限度的)。

导入这个快捷结构后，就可以随着层的加深而不断提高性能了（当然，层的加深也是有限度的)。

如图8-12所示，快捷结构横跨(跳过)了输入数据的卷积层，将输入×合计到输出。

图8-12中，在连续2层的卷积层中，将输入x跳着连接至2层后的输出。这里的重点是，通过快捷结构，原来的2层卷积层的输出F(x)变成了 $\mathcal { F } ( x ) + x _ { \circ }$ 通过引入这种快捷结构，即使加深层，也能高效地学习。这是因为，通过快捷结构，反向传播时信号可以无衰减地传递。

---

## 第 272 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-12 ResNet的构成要素(引用自文献[24])：这里的“weight layer”是指卷积层
Context: 第8章 深度学习

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-13 ResNet(引用自文献[24])：方块对应3×3的卷积层，其特征在于引入了横跨层的快捷结构
Context: ResNet以前面介绍过的VGG网络为基础，引入快捷结构以加深层，其结果如图8-13所示。 如图8-13所示，ResNet通过以2个卷积层为间隔跳跃式地连接来加深层。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 因为快捷结构只是原封不动地传递输入数据，所以反向传播时会将来自上游的梯度原封不动地传向下游。这里的重点是不对来自上游的梯度进行任何处理，将其原封不动地传向下游。因此，基于快捷结构，不用担心梯度会变小(或变大)，能够向前一层传递“有意义的梯度”。通过这个快捷结构，之前因为加深层而导致的梯度变小的梯度消失问题就有望得到缓解。

[图像描述] part02_b4a054c172ddcd0aa89d40cfb600ccd94fa79535b79a29912e118c9bb3642641.jpg

Black silhouette of a bird, likely a crow or similar passerine, shown in profile standing on two thin legs inside a thin square border. The head is at the upper left with a pointed beak extending toward the upper right; the body is rounded, and a long tail angles down to the lower right, partly cut off by the square frame. The feet have visible toes. No text, labels, or OCR content are present. The image functions as a simple identification or icon-style graphic: a high-contrast bird outline against a white background, useful for illustrating bird shape/silhouette rather than species-specific markings.

如图8-13所示，ResNet通过以2个卷积层为间隔跳跃式地连接来加深层。另外，根据实验的结果，即便加深到150层以上，识别精度也会持续提高。并且，在ⅡLSVRC大赛中，ResNet的错误识别率为3.5%(前5类中包含正确解这一精度下的错误识别率)，令人称奇。

图8-12 ResNet的构成要素(引用自文献[24])：这里的“weight layer”是指卷积层



因为快捷结构只是原封不动地传递输入数据，所以反向传播时会将来自上游的梯度原封不动地传向下游。这里的重点是不对来自上游的梯度进行任何处理，将其原封不动地传向下游。因此，基于快捷结构，不用担心梯度会变小(或变大)，能够向前一层传递“有意义的梯度”。通过这个快捷结构，之前因为加深层而导致的梯度变小的梯度消失问题就有望得到缓解。

ResNet以前面介绍过的VGG网络为基础，引入快捷结构以加深层，其结果如图8-13所示。

ResNet以前面介绍过的VGG网络为基础，引入快捷结构以加深层，其结果如图8-13所示。

图8-13 ResNet(引用自文献[24])：方块对应3×3的卷积层，其特征在于引入了横跨层的快捷结构

如图8-13所示，ResNet通过以2个卷积层为间隔跳跃式地连接来加深层。另外，根据实验的结果，即便加深到150层以上，识别精度也会持续提高。并且，在ⅡLSVRC大赛中，ResNet的错误识别率为3.5%(前5类中包含正确解这一精度下的错误识别率)，令人称奇。

---

## 第 273 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 从图中可知，AlexNex中，大多数时间都被耗费在卷积层上。实际上，卷积层的处理时间加起来占GPU整体的95%，占CPU整体的89%！因此，如何高速、高效地进行卷积层中的运算是深度学习的一大课题。虽然图8-14是推理时的结果，不过学习时也一样，卷积层中会耗费大量时间。 正如7.2节介绍的那样，卷积层中进行的运算可以追溯至乘积累加运算。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 247 实践中经常会灵活应用使用ImageNet这个巨大的数据集学习到的权重数据，这称为迁移学习，将学习完的权重(的一部分)复制到其他神经网络，进行再学习(fine tuning)。比如，准备一个和VGG相同结构的网络，把学习完的权重作为初始值，以新数据集为对象，进行再学习。迁移学习在手头数据集较少时非常有效。

[图像描述] part02_65fe3f1480968963bf6855a993b876e33e7a010096ef729262ed66e2786abd68.jpg

Black silhouette of a bird in side profile, facing left, enclosed within a thin square border. The bird has a rounded head, long pointed beak, plump body, two thin legs with spread toes, and a long tail extending down toward the lower-right corner. No visible text, labels, diagrams, or logos are present. It appears to be a generic ornithological silhouette/icon, suitable for bird identification or symbolic use; the exact species is not identifiable from the image alone.

[图像描述] part02_fd9e298ac650ebcf14cb53aa5ecb96541bc0257d963537f170083619f86b1bf6.jpg

A black silhouette of a bird is centered inside a thin square border on a white background. The bird is shown in profile, with its head at the upper left and a beak pointing to the right; the body is upright, two thin legs stand near the bottom edge, and a long tail extends down toward the lower right. No text, labels, tables, or logos are visible. The image functions as a simple bird icon or identification-style silhouette, but because it is a solid black shape with no markings or color, the exact species cannot be determined from the image alone.

正如7.2节介绍的那样，卷积层中进行的运算可以追溯至乘积累加运算。因此，深度学习的高速化的主要课题就变成了如何高速、高效地进行大量的乘积累加运算。

实践中经常会灵活应用使用ImageNet这个巨大的数据集学习到的权重数据，这称为迁移学习，将学习完的权重(的一部分)复制到其他神经网络，进行再学习(fine tuning)。比如，准备一个和VGG相同结构的网络，把学习完的权重作为初始值，以新数据集为对象，进行再学习。迁移学习在手头数据集较少时非常有效。

8.3 深度学习的高速化

随着大数据和网络的大规模化，深度学习需要进行大量的运算。虽然到目前为止，我们都是使用CPU进行计算的，但现实是只用CPU来应对深度学习无法令人放心。实际上，环视一下周围，大多数深度学习的框架都支持GPU(Graphics Processing Unit)，可以高速地处理大量的运算。另外，最近的框架也开始支持多个GPU或多台机器上的分布式学习。

另外，最近的框架也开始支持多个GPU或多台机器上的分布式学习。本节我们将焦点放在深度学习的计算的高速化上，然后逐步展开。深度学习的实现在8.1节就结束了，本节要讨论的高速化(支持GPU等)并不进行实现。

8.3.1 需要努力解决的问题

在介绍深度学习的高速化之前，我们先来看一下深度学习中什么样的处理比较耗时。图8-14中以AlexNet的forward处理为对象，用饼图展示了各层所耗费的时间。

从图中可知，AlexNex中，大多数时间都被耗费在卷积层上。实际上，卷积层的处理时间加起来占GPU整体的95%，占CPU整体的89%！因此，如何高速、高效地进行卷积层中的运算是深度学习的一大课题。

因此，如何高速、高效地进行卷积层中的运算是深度学习的一大课题。虽然图8-14是推理时的结果，不过学习时也一样，卷积层中会耗费大量时间。



正如7.2节介绍的那样，卷积层中进行的运算可以追溯至乘积累加运算。因此，深度学习的高速化的主要课题就变成了如何高速、高效地进行大量的乘积累加运算。

---

## 第 274 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 第8章 深度学习

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-14AlexNet的forward处理中各层的时间比：左边是使用GPU的情况，右边是使用CPU的情况。图中的“conv”对应卷积层，“pool”对应池化层，“fc”对应全连接层，“norm”对应正规化层(引用自文献[26])
Context: 8.3.

[图像描述] part02_049896623812ceee18afdc0f2d9708cd5a49242a5d1d4930b97fef7d5984723f.jpg

Donut chart titled **“GPU Forward Time Distribution”** showing layer-wise GPU forward-pass time for a CNN. Left labels with percentages: **fc7 0.8%, fc6 1.8%, conv5 17.7%, conv4 17.8%, relu3 0.2%, conv3 17.8%**. Right labels: **conv1 16.9%, relu1 0.7%, pool1 1%, conv2 21.9%, pool2 0.7%, norm2 0.5%**. Labeled ring segments show **16.9%, 21.9%, 17.8%, 17.8%, and 17.7%**. Convolution layers dominate GPU forward time, especially **conv2**, while fully connected, ReLU, pooling, and normalization layers have very small shares. The chart illustrates computational cost profiling of a convolutional neural network.

3.2 基于GPU的高速化

8.3.2 基于GPU的高速化

GPU原本是作为图像专用的显卡使用的，但最近不仅用于图像处理，也用于通用的数值计算。由于GPU可以高速地进行并行数值计算，因此GPU计算的目标就是将这种压倒性的计算能力用于各种用途。所谓GPU计算，是指基于GPU进行通用的数值计算的操作。

深度学习中需要进行大量的乘积累加运算(或者大型矩阵的乘积运算)。这种大量的并行运算正是GPU所擅长的(反过来说，CPU比较擅长连续的、复杂的计算)。因此，与使用单个CPU相比，使用GPU进行深度学习的运算可以达到惊人的高速化。下面我们就来看一下基于GPU可以实现多大程度的高速化。图8-15是基于CPU和GPU进行AlexNet的学习时分别所需的时间。

下面我们就来看一下基于GPU可以实现多大程度的高速化。图8-15是基于CPU和GPU进行AlexNet的学习时分别所需的时间。

从图中可知，使用CPU要花40天以上的时间，而使用GPU则可以将时间缩短至6天。此外，还可以看出，通过使用cuDNN这个最优化的库，可以进一步实现高速化。

GPU主要由NVIDIA和AMD两家公司提供。虽然两家的GPU都可以用于通用的数值计算，但与深度学习比较“亲近”的是NVIDIA的GPU。实际上，大多数深度学习框架只受益于NVIDIA的 $\mathrm { G P U }$ 。这是因为深度学习的框架中使用了NVIDIA提供的CUDA这个面向GPU计算的综合开发环境。

---

## 第 275 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 通过im2col可以将卷积层进行的运算转换为大型矩阵的乘积。这个im2col方式的实现对GPU来说是非常方便的实现方式。这是因为，相比按小规模的单位进行计算，GPU更擅长计算大规模的汇总好的数据。也就是说，通过基于im2col以大型矩阵的乘积的方式汇总计算，更容易发挥出GPU的能力。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-15中出现的cuDNN是在CUDA上运行的库，它里面实现了为深度学习最优化过的函数等。 图8-15 使用CPU 的“16-core Xeon CPU”和GPU的“Titan系列”进行AlexNet的学习时分别所需的时间(引用自文献[27])
Context: 249

[图像描述] part02_8f23198c3885a7e24b11fbc94a726f7a6b0584b09f644df1a04d909508ee2f55.jpg

The image is a black-and-white silhouette graphic of a bird, likely a crow or raven, shown in profile facing right. The bird has a long, pointed beak, a rounded body, a long tail extending downward to the right, and two thin legs with visible claws. It is placed against a thin square outline, but parts of the silhouette extend beyond the frame: the tail passes outside the lower-right edge, and the feet/claws extend below the bottom border. The bird is solid dark gray/black, and the background is white. No visible text, labels, tables, or logos are present. Its educational/technical meaning is simply an icon-like bird silhouette within a box, suitable as a graphic symbol or clip art rather than a labeled diagram.

通过im2col可以将卷积层进行的运算转换为大型矩阵的乘积。这个im2col方式的实现对GPU来说是非常方便的实现方式。这是因为，相比按小规模的单位进行计算，GPU更擅长计算大规模的汇总好的数据。也就是说，通过基于im2col以大型矩阵的乘积的方式汇总计算，更容易发挥出GPU的能力。

8.3.3 分布式学习

虽然通过GPU可以实现深度学习运算的高速化，但即便如此，当网络较深时，学习还是需要几天到几周的时间。并且，前面也说过，深度学习伴随着很多试错。为了创建良好的网络，需要反复进行各种尝试，这样一来就必然会产生尽可能地缩短一次学习所需的时间的要求。

于是，将深度学习的学习过程扩展开来的想法(也就是分布式学习)就变得重要起来。

为了进一步提高深度学习所需的计算的速度，可以考虑在多个GPU或者多台机器上进行分布式计算。现在的深度学习框架中，出现了好几个支持多GPU或者多机器的分布式学习的框架。其中，Google的TensorFlow、微软的 CNTK(Computational Network Toolki)在开发过程中高度重视分布式学习。以大型数据中心的低延迟·高吞吐网络作为支撑，基于这些框架的分布式学习呈现出惊人的效果。

---

## 第 276 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-16 基于TensorFlow的分布式学习的效果：横轴是GPU的个数，纵轴是与单个GPU相比时的高速化率(引用自文献[28])
Context: 基于分布式学习，可以达到何种程度的高速化呢？图8-16中显示了基于TensorFlow的分布式学习的效果。 如图8-16所示，随着GPU个数的增加，学习速度也在提高。

如图8-16所示，随着GPU个数的增加，学习速度也在提高。实际上，与使用1个GPU时相比，使用100个GPU(设置在多台机器上，共100个)似乎可以实现56倍的高速化！这意味着之前花费7天的学习只要3个小时就能完成，充分说明了分布式学习惊人的效果。

基于分布式学习，可以达到何种程度的高速化呢？图8-16中显示了基于TensorFlow的分布式学习的效果。



如图8-16所示，随着GPU个数的增加，学习速度也在提高。实际上，与使用1个GPU时相比，使用100个GPU(设置在多台机器上，共100个)似乎可以实现56倍的高速化！这意味着之前花费7天的学习只要3个小时就能完成，充分说明了分布式学习惊人的效果。

关于分布式学习，“如何进行分布式计算”是一个非常难的课题。它包含了机器间的通信、数据的同步等多个无法轻易解决的问题。可以将这些难题都交给TensorFlow等优秀的框架。这里，我们不讨论分布式学习的细节。关于分布式学习的技术性内容，请参考TensorFlow的技术论文(白皮书)等。

---

## 第 277 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 计算机中表示小数时，有32位的单精度浮点数和64位的双精度浮点数等格式。根据以往的实验结果，在深度学习中，即便是16位的半精度浮点数(half float)，也可以顺利地进行学习[30]。实际上，NVIDIA的下一代GPU框架Pascal也支持半精度浮点数的运算，由此可以认为今后半精度浮点数将被作为标准使用。

[图像描述] part02_79437949cdc5a86117f84b20f378cd4d8b0319c95a58e78e337d6782ca6e3c8e.jpg

The image shows a solid black silhouette of a bird, likely a crow or raven, standing in profile inside a thin rectangular border. The bird has a rounded head and body, a long pointed beak, a tail extending downward to the right, and two thin legs with splayed feet. There is no visible text, OCR, labeling, or table. Its educational/technical meaning is generic: a bird-shape icon or silhouette useful for visual identification, ornithology illustrations, or symbol recognition.

NVIDIA的Maxwell GPU虽然支持半精度浮点数的存储(保存数据的功能)，但是运算本身不是用16位进行的。下一代的Pascal框架，因为运算也是用16位进行的，所以只用半精度浮点数进行计算，就有望实现超过上一代GPU约2倍的高速化。

8.3.4 运算精度的位数缩减

在深度学习的高速化中，除了计算量之外，内存容量、总线带宽等也有可能成为瓶颈。关于内存容量，需要考虑将大量的权重参数或中间数据放在内存中。关于总线带宽，当流经GPU(或者CPU)总线的数据超过某个限制时，就会成为瓶颈。考虑到这些情况，我们希望尽可能减少流经网络的数据的位数。

计算机中为了表示实数，主要使用64位或者32位的浮点数。通过使用较多的位来表示数字，虽然数值计算时的误差造成的影响变小了，但计算的处理成本、内存使用量却相应地增加了，还给总线带宽带来了负荷。

关于数值精度(用几位数据表示数值)，我们已经知道深度学习并不那么需要数值精度的位数。

关于数值精度(用几位数据表示数值)，我们已经知道深度学习并不那么需要数值精度的位数。这是神经网络的一个重要性质。这个性质是基于神经网络的健壮性而产生的。这里所说的健壮性是指，比如，即便输入图像附有一些小的噪声，输出结果也仍然保持不变。可以认为，正是因为有了这个健壮性，流经网络的数据即便有所“劣化”，对输出结果的影响也较小。

计算机中表示小数时，有32位的单精度浮点数和64位的双精度浮点数等格式。根据以往的实验结果，在深度学习中，即便是16位的半精度浮点数(half float)，也可以顺利地进行学习[30]。

实际上，NVIDIA的下一代GPU框架Pascal也支持半精度浮点数的运算，由此可以认为今后半精度浮点数将被作为标准使用。



NVIDIA的Maxwell GPU虽然支持半精度浮点数的存储(保存数据的功能)，但是运算本身不是用16位进行的。下一代的Pascal框架，因为运算也是用16位进行的，所以只用半精度浮点数进行计算，就有望实现超过上一代GPU约2倍的高速化。

以往的深度学习的实现中并没有注意数值的精度，不过Python中一般使用64位的浮点数。NumPy中提供了16位的半精度浮点数类型(不过，只有16位类型的存储，运算本身不用16位进行)，即便使用NumPy的半精度浮点数，识别精度也不会下降。相关的论证也很简单，有兴趣的读者请参考ch08/half\_float\_network.py。

---

## 第 278 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-17 物体检测的例子(引用自文献[34])
Context: 物体检测是从图像中确定物体的位置，并进行分类的问题。如图8-17所示，要从图像中确定物体的种类和物体的位置。 8.4 深度学习的应用案例

关于深度学习的位数缩减，到目前为止已有若干研究。最近有人提出了用1位来表示权重和中间数据的Binarized Neural Networks方法[31]。为了实现深度学习的高速化，位数缩减是今后必须关注的一个课题，特别是在面向嵌入式应用程序中使用深度学习时，位数缩减非常重要。

8.4 深度学习的应用案例

前面，作为使用深度学习的例子，我们主要讨论了手写数字识别的图像类别分类问题(称为“物体识别”)。不过，深度学习并不局限于物体识别，还可以应用于各种各样的问题。此外，在图像、语音、自然语言等各个不同的领域，深度学习都展现了优异的性能。

此外，在图像、语音、自然语言等各个不同的领域，深度学习都展现了优异的性能。本节将以计算机视觉这个领域为中心，介绍几个深度学习能做的事情(应用)。

8.4.1 物体检测

物体检测是从图像中确定物体的位置，并进行分类的问题。如图8-17所示，要从图像中确定物体的种类和物体的位置。

图8-17 物体检测的例子(引用自文献[34])

---

## 第 279 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-18 R-CNN的处理流(引用自文献[35])
Context: 在使用CNN进行物体检测的方法中，有一个叫作R-CNN[35]的有名的方法。图8-18显示了R-CNN的处理流。 希望大家注意图中的“2.Extract region proposals”(候选区域的提取)和“3.Compute CNN features”(CNN特征的计算)的处理部分。这里，首先(以某种方法)找出形似物体的区域，然后对提取出的区域应用CNN进行分类。

这里，首先(以某种方法)找出形似物体的区域，然后对提取出的区域应用CNN进行分类。R-CNN中会将图像变形为正方形，或者在分类时使用SVM(支持向量机)，实际的处理流会稍微复杂一些，不过从宏观上看，也是由刚才的两个处理(候选区域的提取和CNN特征的计算)构成的。

观察图8-17可知，物体检测是比物体识别更难的问题。之前介绍的物体识别是以整个图像为对象的，但是物体检测需要从图像中确定类别的位置，而且还有可能存在多个物体。

对于这样的物体检测问题，人们提出了多个基于CNN的方法。这些方法展示了非常优异的性能，并且证明了在物体检测的问题上，深度学习是非常有效的。

在使用CNN进行物体检测的方法中，有一个叫作R-CNN[35]的有名的方法。图8-18显示了R-CNN的处理流。

图8-18 R-CNN的处理流(引用自文献[35])

希望大家注意图中的“2.Extract region proposals”(候选区域的提取)和“3.Compute CNN features”(CNN特征的计算)的处理部分。这里，首先(以某种方法)找出形似物体的区域，然后对提取出的区域应用CNN进行分类。

这里，首先(以某种方法)找出形似物体的区域，然后对提取出的区域应用CNN进行分类。R-CNN中会将图像变形为正方形，或者在分类时使用SVM(支持向量机)，实际的处理流会稍微复杂一些，不过从宏观上看，也是由刚才的两个处理(候选区域的提取和CNN特征的计算)构成的。

在R-CNN的前半部分的处理—候选区域的提取(发现形似目标物体的处理)中，可以使用计算机视觉领域积累的各种各样的方法。R-CNN的论文中使用了一种被称为Selective Search的方法，最近还提出了一种基于CNN来进行候选区域提取的Faster R-CNN方法[36]。Faster R-CNN用一个 CNN来完成所有处理，使得高速处理成为可能。

---

## 第 280 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 图像分割是指在像素水平上对图像进行分类。如图8-19所示，使用以像素为单位对各个对象分别着色的监督数据进行学习。然后，在推理时，对输入图像的所有像素进行分类。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-19 图像分割的例子(引用自文献[34])：左边是输入图像，右边是监督用的带标签图像
Context: 之前实现的神经网络是对图像整体进行了分类，要将它落实到像素水平的话，该怎么做呢？

[图像描述] part02_4cee9584163b333a402a315b7d17e92acc9d8b65ee932d57c03f7d7569374952.jpg

Black-and-white photo of a motorcyclist riding a sport/touring motorcycle through a left-hand curve on a paved track. The rider wears a full-face helmet, dark jacket, gloves, and pants, leaning the bike into the turn with the front wheel angled and body shifted inward. The motorcycle has a front fairing, exposed engine area, and a side fairing with partially legible text/numbers that appear to include “1100,” though the exact wording is unclear. A white track line curves across the pavement; grass, a low curb, and trees are visible in the background. The image illustrates motorcycle cornering technique, lean angle, and rider positioning. No other readable labels, diagrams, or tables are present.

8.4.2 图像分割

图像分割是指在像素水平上对图像进行分类。如图8-19所示，使用以像素为单位对各个对象分别着色的监督数据进行学习。然后，在推理时，对输入图像的所有像素进行分类。



图8-19 图像分割的例子(引用自文献[34])：左边是输入图像，右边是监督用的带标签图像

之前实现的神经网络是对图像整体进行了分类，要将它落实到像素水平的话，该怎么做呢？

要基于神经网络进行图像分割，最简单的方法是以所有像素为对象，对每个像素执行推理处理。比如，准备一个对某个矩形区域中心的像素进行分类的网络，以所有像素为对象执行推理处理。

比如，准备一个对某个矩形区域中心的像素进行分类的网络，以所有像素为对象执行推理处理。正如大家能想到的，这样的方法需要按照像素数量进行相应次forward处理，因而需要耗费大量的时间(正确地说，卷积运算中会发生重复计算很多区域的无意义的计算)。为了解决这个无意义的计算问题，有人提出了一个名为FCN(Fully ConvolutionalNetwork)[37]的方法。该方法通过一次forward处理，对所有像素进行分类(图8-20)。

FCN的字面意思是“全部由卷积层构成的网络”。相对于一般的CNN包含全连接层，FCN将全连接层替换成发挥相同作用的卷积层。在物体识别中使用的网络的全连接层中，中间数据的空间容量被作为排成一列的节点进行处理，而只由卷积层构成的网络中，空间容量可以保持原样直到最后的输出。

---

## 第 281 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-20 FCN的概略图(引用自文献[37])
Context: 如图8-20所示，FCN的特征在于最后导入了扩大空间大小的处理。基于这个处理，变小了的中间数据可以一下子扩大到和输入图像一样的大小。FCN最后进行的扩大处理是基于双线性插值法的扩大(双线性插值扩大)。FCN中，这个双线性插值扩大是通过去卷积(逆卷积运算)来实现的(细节请参考FCN的论文[37])。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 全连接层中，输出和全部的输入相连。使用卷积层也可以实现与此结构完全相同的连接。比如，针对输入大小是 $3 2 \times 1 0 \times 1 0$ (通道数32、高10、长10)的数据的全连接层可以替换成滤波器大小为$3 2 \times 1 0 \times 1 0$ 的卷积层。如果全连接层的输出节点数是100，那么在卷积层准备100个 $3 2 \times 1 0 \times 1 0$ 的滤波器就可以实现完全相同的处理。

[图像描述] part02_568e277816515f26afee6dec7f9ff241428b49e20da3006f86940c037d2cadd9.jpg

The image shows a black silhouette of a bird, seen in side profile facing left, enclosed within a thin square frame. The bird has a rounded body, a long tail extending down to the lower right, a small head with a pointed beak, and two thin legs with visible toes. The tail appears to extend slightly past the bottom edge of the square. There is no visible text, label, or logo. The silhouette is likely an identification graphic, icon, or illustrative symbol representing a bird (possibly a crow or similar passerine) rather than a photograph or diagram with technical annotations.

像这样，全连接层可以替换成进行相同处理的卷积层。

如图8-20所示，FCN的特征在于最后导入了扩大空间大小的处理。基于这个处理，变小了的中间数据可以一下子扩大到和输入图像一样的大小。FCN最后进行的扩大处理是基于双线性插值法的扩大(双线性插值扩大)。FCN中，这个双线性插值扩大是通过去卷积(逆卷积运算)来实现的(细节请参考FCN的论文[37])。

图8-20 FCN的概略图(引用自文献[37])



全连接层中，输出和全部的输入相连。使用卷积层也可以实现与此结构完全相同的连接。比如，针对输入大小是 $3 2 \times 1 0 \times 1 0$ (通道数32、高10、长10)的数据的全连接层可以替换成滤波器大小为$3 2 \times 1 0 \times 1 0$ 的卷积层。

如果全连接层的输出节点数是100，那么在卷积层准备100个 $3 2 \times 1 0 \times 1 0$ 的滤波器就可以实现完全相同的处理。像这样，全连接层可以替换成进行相同处理的卷积层。

8.4.3 图像标题的生成

有一项融合了计算机视觉和自然语言的有趣的研究，该研究如图8-21所示，给出一个图像后，会自动生成介绍这个图像的文字(图像的标题)。

给出一个图像后，会像图8-21一样自动生成表示该图像内容的文本。比如，左上角的第一幅图像生成了文本“A person riding a motorcycle on adirt road.

比如，左上角的第一幅图像生成了文本“A person riding a motorcycle on adirt road.”(在没有铺装的道路上骑摩托车的人)，而且这个文本只从该图像自动生成。文本的内容和图像确实是一致的。并且，令人惊讶的是，除了“骑摩托车”之外，连“没有铺装的道路”都被正确理解了。

---

## 第 282 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-21 基于深度学习的图像标题生成的例子(引用自文献[38])
Context: 第8章 深度学习

图8-21 基于深度学习的图像标题生成的例子(引用自文献[38])



一个基于深度学习生成图像标题的代表性方法是被称为NIC(NeuralImage Caption)的模型。如图8-22所示，NIC由深层的CNN和处理自然语言的RNN(Recurrent Neural Network)构成。RNN是呈递归式连接的网络，经常被用于自然语言、时间序列数据等连续性的数据上。

NIC基于CNN从图像中提取特征，并将这个特征传给RNN。RNN以CNN提取出的特征为初始值，递归地生成文本。这里，我们不深入讨论技术上的细节，不过基本上NIC是组合了两个神经网络(CNN和RNN)的简单结构。基于NIC，可以生成惊人的高精度的图像标题。我们将组合图像和自然语言等多种信息进行的处理称为多模态处理。多模态处理是近年来备受关注的一个领域。

---

## 第 283 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: RNN的R表示Recurrent(递归的)。这个递归指的是神经网络的递归的网络结构。根据这个递归结构，神经网络会受到之前生成的信息的影响(换句话说，会记忆过去的信息)，这是RNN的特征。比如，生成“我”这个词之后，下一个要生成的词受到“我”这个词的影响，生成了“要”；然后，再受到前面生成的“我要”的影响，生成了“睡觉”这个词。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-22 Neural Image Caption(NIC)的整体结构(引用自文献[38])
Context: 257

[图像描述] part02_1134349b3e1410447b8bebf32d919c06054edba03cf58c24161951dc4e7dc947.jpg

The image is a black-and-white silhouette of a bird inside a thin square border. The bird is shown in profile facing left, with a solid dark body, a pointed beak, and a long tail angled down to the right. Its head and back are rounded, and its two thin legs extend downward, with the feet crossing the bottom edge of the square. No text, labels, tables, or logos are visible. The image functions as a simple icon or identification-style illustration; the silhouette shape could be used to recognize bird form or posture, though the species is not labeled.

对于自然语言、时间序列数据等连续性的数据，RNN以记忆过去的信息的方式运行。

图8-22 Neural Image Caption(NIC)的整体结构(引用自文献[38])



RNN的R表示Recurrent(递归的)。这个递归指的是神经网络的递归的网络结构。根据这个递归结构，神经网络会受到之前生成的信息的影响(换句话说，会记忆过去的信息)，这是RNN的特征。比如，生成“我”这个词之后，下一个要生成的词受到“我”这个词的影响，生成了“要”；然后，再受到前面生成的“我要”的影响，生成了“睡觉”这个词。对于自然语言、时间序列数据等连续性的数据，RNN以记忆过去的信息的方式运行。

8.5 深度学习的未来

深度学习已经不再局限于以往的领域，开始逐渐应用于各个领域。本节将介绍几个揭示了深度学习的可能性和未来的研究。

本节将介绍几个揭示了深度学习的可能性和未来的研究。

8.5.1 图像风格变换

有一项研究是使用深度学习来“绘制”带有艺术气息的画。如图8-23所示，输入两个图像后，会生成一个新的图像。两个输入图像中，一个称为“内容图像”，另一个称为“风格图像”。

如图8-23所示，如果指定将梵高的绘画风格应用于内容图像，深度学习就会按照指示绘制出新的画作。此项研究出自论文“A Neural Algorithm of

---

## 第 284 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-23 基于论文“A Neural Algorithm of Artistic Style”的图像风格变换的例子： 左上角是风格图像，右上角是内容图像，下面的图像是新生成的图像(图像引用自文献[40])
Context: 第8章 深度学习 Artistic Style”[39]，一经发表就受到全世界的广泛关注。

图8-23 基于论文“A Neural Algorithm of Artistic Style”的图像风格变换的例子： 左上角是风格图像，右上角是内容图像，下面的图像是新生成的图像(图像引用自文献[40])

Artistic Style”[39]，一经发表就受到全世界的广泛关注。

这里我们不会介绍这项研究的详细内容，只是叙述一下这个技术的大致框架，即刚才的方法是在学习过程中使网络的中间数据近似内容图像的中间数据。这样一来，就可以使输入图像近似内容图像的形状。此外，为了从风格图像中吸收风格，导入了风格矩阵的概念。通过在学习过程中减小风格矩阵的偏差，就可以使输入图像接近梵高的风格。

8.5.

通过在学习过程中减小风格矩阵的偏差，就可以使输入图像接近梵高的风格。

8.5.2 图像的生成

刚才的图像风格变换的例子在生成新的图像时输入了两个图像。不同于这种研究，现在有一种研究是生成新的图像时不需要任何图像(虽然需要事先使用大量的图像进行学习，但在“画”新图像时不需要任何图像)。比如，基于深度学习，可以实现从零生成“卧室”的图像。图8-24中展示的图像是基 于 DCGAN(Deep Convolutional Generative Adversarial Network) [41]方法生成的卧室图像的例子。

---

## 第 285 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-24 基于DCGAN生成的新的卧室图像(引用自文献[41])
Context: 图8-24的图像可能看上去像是真的照片，但其实这些图像都是基于DCGAN新生成的图像。也就是说，DCGAN生成的图像是谁都没有见过的图像(学习数据中没有的图像)，是从零生成的新图像。

图8-24 基于DCGAN生成的新的卧室图像(引用自文献[41])

图8-24的图像可能看上去像是真的照片，但其实这些图像都是基于DCGAN新生成的图像。也就是说，DCGAN生成的图像是谁都没有见过的图像(学习数据中没有的图像)，是从零生成的新图像。

能画出以假乱真的图像的DCGAN会将图像的生成过程模型化。使用大量图像(比如，印有卧室的大量图像)训练这个模型，学习结束后，使用这个模型，就可以生成新的图像。

DCGAN中使用了深度学习，其技术要点是使用了Generator(生成者)和Discriminator(识别者)这两个神经网络。Generator生成近似真品的图像，Discriminator判别它是不是真图像(是Generator生成的图像还是实际拍摄的图像)。

Generator生成近似真品的图像，Discriminator判别它是不是真图像(是Generator生成的图像还是实际拍摄的图像)。像这样，通过让两者以竞争的方式学习，Generator会学习到更加精妙的图像作假技术，Discriminator则会成长为能以更高精度辨别真假的鉴定师。两者互相切磋、共同成长，这是GAN(Generative Adversarial

---

## 第 286 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: Network)这个技术的有趣之处。在这样的切磋中成长起来的Generator最终会掌握画出足以以假乱真的图像的能力(或者说有这样的可能)。 之前我们见到的机器学习问题都是被称为监督学习(supervisedlearning)的问题。这类问题就像手写数字识别一样，使用的是图像数据和教师标签成对给出的数据集。不过这里讨论的问题，并没有给出监督数据，只给了大量的图像(图像的集合)，这样的问题称为无监督学习(unsupervised learning)。

[图像描述] part02_5cd6c1b3c6330d6d19f3971e19890173516a9ffac422a7e64ee647633bcd44e1.jpg

A black silhouette of a bird, resembling a crow or raven, is shown against a white background. The bird faces left, with a long pointed beak, rounded head and body, a long tail angling down to the right, and two thin legs ending in splayed claws. A square outline surrounds most of the bird, but the bird overlaps/extends beyond the frame at the bottom and lower right. There is no visible text, OCR, labels, or table. The image functions as a simple icon or silhouette illustration, with no additional educational labels visible.

无监督学习虽然是很早之前就开始研究的领域(Deep Belief Network、Deep Boltzmann Machine等很有名)，但最近似乎并不是很活跃。今后，随着使用深度学习的DCGAN等方法受到关注，无监督学习有望得到进一步发展。

Network)这个技术的有趣之处。在这样的切磋中成长起来的Generator最终会掌握画出足以以假乱真的图像的能力(或者说有这样的可能)。



之前我们见到的机器学习问题都是被称为监督学习(supervisedlearning)的问题。这类问题就像手写数字识别一样，使用的是图像数据和教师标签成对给出的数据集。不过这里讨论的问题，并没有给出监督数据，只给了大量的图像(图像的集合)，这样的问题称为无监督学习(unsupervised learning)。无监督学习虽然是很早之前就开始研究的领域(Deep Belief Network、Deep Boltzmann Machine等很有名)，但最近似乎并不是很活跃。今后，随着使用深度学习的DCGAN等方法受到关注，无监督学习有望得到进一步发展。

8.5.

今后，随着使用深度学习的DCGAN等方法受到关注，无监督学习有望得到进一步发展。

8.5.3 自动驾驶

计算机代替人类驾驶汽车的自动驾驶技术有望得到实现。除了汽车制造商之外，IT企业、大学、研究机构等也都在为实现自动驾驶而进行着激烈的竞争。自动驾驶需要结合各种技术的力量来实现，比如决定行驶路线的路线计划(pathplan)技术、照相机或激光等传感技术等，在这些技术中，正确识别周围环境的技术据说尤其重要。这是因为要正确识别时刻变化的环境、自由来往的车辆和行人是非常困难的。

这是因为要正确识别时刻变化的环境、自由来往的车辆和行人是非常困难的。

如果可以在各种环境中稳健地正确识别行驶区域的话，实现自动驾驶可能也就没那么遥远了。最近，在识别周围环境的技术中，深度学习的力量备受期待。比如，基于CNN的神经网络SegNet[42]，可以像图8-25那样高精度地识别行驶环境。

图8-25中对输入图像进行了分割(像素水平的判别)。观察结果可知，在某种程度上正确地识别了道路、建筑物、人行道、树木、车辆等。今后若能基于深度学习使这种技术进一步实现高精度化、高速化的话，自动驾驶的实用化可能也就没那么遥远了。

---

## 第 287 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-25 基于深度学习的图像分割的例子：道路、车辆、建筑物、人行道等被高精度地识别了出来(引用自文献[43])
Context: 261 8.5.4 Deep Q-Network(强化学习)

图8-25 基于深度学习的图像分割的例子：道路、车辆、建筑物、人行道等被高精度地识别了出来(引用自文献[43])

8.5.4 Deep Q-Network(强化学习)

就像人类通过摸索试验来学习一样(比如骑自行车)，让计算机也在摸索试验的过程中自主学习，这称为强化学习(reinforcement learning)。强化学习和有“教师”在身边教的“监督学习”有所不同。

强化学习的基本框架是，代理(Agent)根据环境选择行动，然后通过这个行动改变环境。根据环境的变化，代理获得某种报酬。强化学习的目的是决定代理的行动方针，以获得更好的报酬(图8-26)。

图8-26中展示了强化学习的基本框架。

图8-26中展示了强化学习的基本框架。这里需要注意的是，报酬并不是确定的，只是“预期报酬”。比如，在《超级马里奥兄弟》这款电子游戏中，让马里奥向右移动能获得多少报酬不一定是明确的。这时需要从游戏得分(获得的硬币、消灭的敌人等)或者游戏结束等明确的指标来反向计算，决定“预期报酬”。如果是监督学习的话，每个行动都可以从“教师”那里获得正确的评价。

在使用了深度学习的强化学习方法中，有一个叫作Deep Q-Network(通称DQN)[44的方法。该方法基于被称为Q学习的强化学习算法。这里省略

---

## 第 288 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 之前在学习电子游戏时，一般是把游戏的状态(人物的地点等)事先提取出来，作为数据给模型。但是，在DQN中，如图8-27所示，输入数据只有电子游戏的图像。这是DQN值得大书特书的地方，可以说大幅提高了DQN的实用性。为什么呢？因为这样就无需根据每个游戏改变设置，只要给DQN游戏图像就可以了。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-26 强化学习的基本框架：代理自主地进行学习，以获得更好的报酬
Context: 第8章 深度学习 Q学习的细节，不过在Q学习中，为了确定最合适的行动，需要确定一个被称为最优行动价值函数的函数。为了近似这个函数，DQN使用了深度学习(CNN)。

[图像描述] part02_d2a35a0a67c1eeaa0c2cfa3d2eb3fa3320ff4441395696ec6bc8ce982b22d27a.jpg

Black silhouette of a bird inside a thin square frame; no visible text or labels. The bird is shown in profile facing right, with a rounded head, long pointed bill, bulky body, long tail angled down to the lower right, and two thin legs with visible feet. The tail and feet extend slightly beyond/overlap the square border. The image functions as a high-contrast bird-shape icon or silhouette diagram, emphasizing the profile outline, bill, body, tail, and legs for visual recognition rather than showing species-specific color or feather detail.

为什么呢？因为这样就无需根据每个游戏改变设置，只要给DQN游戏图像就可以了。实际上，DQN可以用相同的结构学习《吃豆人》、Atari等很多游戏，甚至在很多游戏中取得了超过人类的成绩。 人工智能AlphaGo[45]击败围棋冠军的新闻受到了广泛关注。这个AlphaGo技术的内部也用了深度学习和强化学习。AlphaGo学习了3000万个专业棋手的棋谱，并且不停地重复自己和自己的对战，积累了大量的学习经验。

AlphaGo和DQN都是Google的 Deep Mind公司进行的研究，该公司今后的研究值得密切关注。

图8-26 强化学习的基本框架：代理自主地进行学习，以获得更好的报酬

Q学习的细节，不过在Q学习中，为了确定最合适的行动，需要确定一个被称为最优行动价值函数的函数。为了近似这个函数，DQN使用了深度学习(CNN)。

在DQN的研究中，有让电子游戏自动学习，并实现了超过人类水平的操作的例子。如图8-27所示，DQN中使用的CNN把游戏图像的帧(连续4帧)作为输入，最终输出游戏手柄的各个动作(控制杆的移动量、按钮操作的有无等)的“价值”。

之前在学习电子游戏时，一般是把游戏的状态(人物的地点等)事先提取出来，作为数据给模型。但是，在DQN中，如图8-27所示，输入数据只有电子游戏的图像。

但是，在DQN中，如图8-27所示，输入数据只有电子游戏的图像。这是DQN值得大书特书的地方，可以说大幅提高了DQN的实用性。为什么呢？因为这样就无需根据每个游戏改变设置，只要给DQN游戏图像就可以了。实际上，DQN可以用相同的结构学习《吃豆人》、Atari等很多游戏，甚至在很多游戏中取得了超过人类的成绩。



人工智能AlphaGo[45]击败围棋冠军的新闻受到了广泛关注。这个AlphaGo技术的内部也用了深度学习和强化学习。AlphaGo学习了3000万个专业棋手的棋谱，并且不停地重复自己和自己的对战，积累了大量的学习经验。AlphaGo和DQN都是Google的 Deep Mind公司进行的研究，该公司今后的研究值得密切关注。

---

## 第 289 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图8-27 基于Deep Q-Network学习电子游戏的操作。输入是电子游戏的图像，经过摸索试验，学习出让专业玩家都自愧不如的游戏手柄(操作杆)的操作手法(引用自文献[44])
Context: 263 8.6 小结

图8-27 基于Deep Q-Network学习电子游戏的操作。输入是电子游戏的图像，经过摸索试验，学习出让专业玩家都自愧不如的游戏手柄(操作杆)的操作手法(引用自文献[44])

8.6 小结

本章我们实现了一个(稍微)深层的CNN，并在手写数字识别上获得了超过99%的高识别精度。此外，还讲解了加深网络的动机，指出了深度学习在朝更深的方向前进。之后，又介绍了深度学习的趋势和应用案例，以及对高速化的研究和代表深度学习未来的研究案例。

深度学习领域还有很多尚未揭晓的东西，新的研究正一个接一个地出现。

深度学习领域还有很多尚未揭晓的东西，新的研究正一个接一个地出现。今后，全世界的研究者和技术专家也将继续积极从事这方面的研究，一定能实现目前无法想象的技术。

感谢读者一直读到本书的最后一章。如果读者能通过本书加深对深度学习的理解，体会到深度学习的有趣之处，笔者将深感荣幸。

---

## 第 290 页

本章所学的内容

● 对于大多数的问题，都可以期待通过加深网络来提高性能。

● 在最近的图像识别大赛ILSVRC中，基于深度学习的方法独占鳌头，使用的网络也在深化。

● VGG、GoogLeNet、ResNet等是几个著名的网络。

● 基于GPU、分布式学习、位数精度的缩减，可以实现深度学习的高速化。

● 深度学习(神经网络)不仅可以用于物体识别，还可以用于物体检测、图像分割。

● 深度学习的应用包括图像标题的生成、图像的生成、强化学习等。最近，深度学习在自动驾驶上的应用也备受期待。

---

## 第 291 页

[Unsearchable PDF page 291]

---

## 第 292 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图A-1 Softmax-with-Loss层的计算图
Context: 这里，我们给出softmax函数和交叉熵误差的计算图，来求它们的反向传播。softmax函数称为softmax层，交叉熵误差称为Cross Entropy Error层，两者的组合称为Softmax-with-Loss层。先来看一下结果，Softmax-with-Loss层可以画成图A-1所示的计算图。 图A-1的计算图中假定了一个进行3类别分类的神经网络。从前面的层输入的是 $( a _ { 1 } , a _ { 2 } ,

图A-1的计算图中假定了一个进行3类别分类的神经网络。从前面的层输入的是 $( a _ { 1 } , a _ { 2 } , a _ { 3 } )$ ，softmax层输出 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 。此外，教师标签是 $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ Cross Entropy Error层输出损失 $L _ { c }$

附录ASoftmax-with-Loss层的计算图

这里，我们给出softmax函数和交叉熵误差的计算图，来求它们的反向传播。softmax函数称为softmax层，交叉熵误差称为Cross Entropy Error层，两者的组合称为Softmax-with-Loss层。先来看一下结果，Softmax-with-Loss层可以画成图A-1所示的计算图。

图A-1 Softmax-with-Loss层的计算图

---

## 第 293 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y _ { k } = { \frac { \exp ( a _ { k } ) } { \displaystyle \sum _ { i = 1 } ^ { n } \exp ( a _ { i } ) } }\tag{A.1}
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L = - \sum _ { k } t _ { k } \log y _ { k }\tag{A.2}
$$

图A-1的计算图中假定了一个进行3类别分类的神经网络。从前面的层输入的是 $( a _ { 1 } , a _ { 2 } , a _ { 3 } )$ ，softmax层输出 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ 。此外，教师标签是 $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ Cross Entropy Error层输出损失 $L _ { c }$

如图A-1所示，在本附录中，Softmac-with-Loss层的反向传播的结果为$( y _ { 1 } - t _ { 1 } , y _ { 2 } - t _ { 2 } , y _ { 3 } - t _ { 3 } )$ O

A.1 正向传播

图 A-1的计算图中省略了 Softmax层和Cross Entropy Error层的内容。这里，我们来画出这两个层的内容。

首先是Softmax层。softmax函数可由下式表示。

这里，我们来画出这两个层的内容。

首先是Softmax层。softmax函数可由下式表示。

$$
y _ { k } = { \frac { \exp ( a _ { k } ) } { \displaystyle \sum _ { i = 1 } ^ { n } \exp ( a _ { i } ) } }\tag{A.1}
$$

因此，用计算图表示Softmax层的话，则如图A-2所示。

图A-2的计算图中，指数的和(相当于式(A.1)的分母)简写为S，最终的输出记为 $( y _ { 1 } , y _ { 2 } , y _ { 3 } )$ O

接下来是Cross Entropy Error层。交叉熵误差可由下式表示。

$$
L = - \sum _ { k } t _ { k } \log y _ { k }\tag{A.2}
$$

根据式(A.2)，Cross Entropy Error层的计算图可以画成图 A-3那样。  
图A-3的计算图很直观地表示出了式(A.2)，所以应该没有特别难的地方。

图A-3的计算图很直观地表示出了式(A.2)，所以应该没有特别难的地方。  
下一节，我们将看一下反向传播。

---

## 第 294 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图A-2 Softmax层的计算图(仅正向传播)
Context: 附录A Softmax-with-Loss层的计算图

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图 A-3 Cross Entropy Error层的计算图(仅正向传播)
Context: A.1 正向传播

图A-2 Softmax层的计算图(仅正向传播)

图 A-3 Cross Entropy Error层的计算图(仅正向传播)

---

## 第 295 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y = \log x
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图A-4 交叉熵误差的反向传播
Context: 首先是 Cross Entropy Error 层的反向传播。Cross Entropy Error层的反向传播可以画成图A-4那样。 求这个计算图的反向传播时，要注意下面几点。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \partial y } { \partial x } } = { \frac { 1 } { x } }
$$

A.2 反向传播

首先是 Cross Entropy Error 层的反向传播。Cross Entropy Error层的反向传播可以画成图A-4那样。

图A-4 交叉熵误差的反向传播

求这个计算图的反向传播时，要注意下面几点。

● 反向传播的初始值(图A-4中最右边的值)是1(因为 $\begin{array} { r } { \frac { \partial L } { \partial L } = 1 \ ) } \end{array}$ O

●“×”节点的反向传播将正向传播时的输入值翻转，乘以上游传过来的导数后，再传给下游。

●“+”节点将上游传来的导数原封不动地传给下游。

● “log”节点的反向传播遵从下式。

$$
y = \log x
$$

$$
{ \frac { \partial y } { \partial x } } = { \frac { 1 } { x } }
$$

---

## 第 296 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 前面的层(Cross Entropy Error层)的反向传播的值传过来。
Context: 步骤1 A.2 反向传播

遵从以上几点，就可以轻松求得Cross Entropy Error的反向传播。结果 $\begin{array} { r } { \left( - \frac { t _ { 1 } } { y _ { 1 } } , - \frac { t _ { 2 } } { y _ { 2 } } , - \frac { t _ { 3 } } { y _ { 3 } } \right) } \end{array}$ 是传给Softmax层的反向传播的输入。

下面是Softmax层的反向传播的步骤。因为Softmax层有些复杂，所以我们来逐一进行确认。

步骤1

前面的层(Cross Entropy Error层)的反向传播的值传过来。
