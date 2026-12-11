# 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

> 来源文件：`动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 7/8 部分

---

## 第 630 页

练习

1. 如何在自动驾驶和医疗图像诊断中应用语义分割？还能想到其他领域的应用吗？

2. 回想一下13.1节中对数据增强的描述。图像分类中使用的哪种图像增强方法是难以用于语义分割的?Discussions180

13.10 转置卷积

到目前为止，我们所见到的卷积神经网络层，例如卷积层（6.2节）和汇聚层（6.5节)，通常会减少下采样输入图像的空间维度（高和宽）。然而如果输入和输出图像的空间维度相同，在以像素级分类的语义分割中将会很方便。

然而如果输入和输出图像的空间维度相同，在以像素级分类的语义分割中将会很方便。例如，输出像素所处的通道维可以保有输入像素在同一位置上的分类结果

为了实现这一点，尤其是在空间维度被卷积神经网络层缩小后，我们可以使用另一种类型的卷积神经网络层，它可以增加上采样中间层特征图的空间维度。本节将介绍转置卷积（transposed convolution）(Dumoulinand Visin, 2016)，用于逆转下采样导致的空间尺寸减小。



13.10.1 基本操作

让我们暂时忽略通道，从基本的转置卷积开始，设步幅为1且没有填充。假设我们有一个 $n _ { h } \times n _ { w }$ 的输入张量和一个 $\cdot k _ { h } \times k _ { w }$ 的卷积核。

假设我们有一个 $n _ { h } \times n _ { w }$ 的输入张量和一个 $\cdot k _ { h } \times k _ { w }$ 的卷积核。以步幅为1滑动卷积核窗口，每行 $n _ { w }$ 次，每列 $n _ { h }$ 次，共产生 $n _ { h } n _ { w }$ 个中间结果。每个中间结果都是一个 $( n _ { h } + k _ { h } - 1 ) \times ( n _ { w } + k _ { w } - 1 )$ 的张量，初始化为 $1 0 _ { \circ }$ 为了计算每个中间张量，输入张量中的每个元素都要乘以卷积核，从而使所得的 $k _ { h } \times k _ { w }$ 张量替换中间张量的一部分。请注意，每个中间张量被替换部分的位置与输入张量中元素的位置相对应。最后，所有中间结果相加以获得最终结果。

例如，图13.10.

最后，所有中间结果相加以获得最终结果。

例如，图13.10.1解释了如何为2×2的输入张量计算卷积核为2×2的转置卷积。

180https://discuss.d21.ai/t/3295

---

## 第 631 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13. 计算机视觉 图13.10.1：卷积核为2×2的转置卷积。阴影部分是中间张量的一部分，也是用于计算的输入和卷积核张量元素。

[图像描述] part04_f1d05bcf0995788162549cdffa2db101dfebbd4affe751f748fecd1d6d3d693a.jpg

Diagram illustrates a 2×2 transposed convolution using Chinese labels: “输入” (input), “核张量” (kernel tensor), “转置卷积” (transposed convolution), and “输出” (output). The input is [[0,1],[2,3]] and the kernel tensor is also [[0,1],[2,3]]; the top-left 0 is highlighted blue in both.

Below, an equation decomposes the operation into four 3×3 grids added together, then summed to the 3×3 output:
[[0,0,1],
 [0,4,6],
 [4,12,9]].

Each grid corresponds to one input value times the kernel, shifted to its input position: input 0 gives a blue 2×2 zero block; input 1 shifts [[0,1],[2,3]]; input 2 shifts [[0,2],[4,6]]; input 3 shifts [[0,3],[6,9]]. Summing these overlapping contributions produces the output. Educational meaning: transposed convolution expands a 2×2 input to 3×3 by scattering scaled kernels and summing overlaps.

图13.10.1：卷积核为2×2的转置卷积。阴影部分是中间张量的一部分，也是用于计算的输入和卷积核张量元素。

我们可以对输入矩阵x和卷积核矩阵K实现基本的转置卷积运算trans\_conv。



与通过卷积核“减少”输入元素的常规卷积（在6.2节中）相比，转置卷积通过卷积核“广播”输入元素，从而产生大于输入的输出。我们可以通过图13.10.1来构建输入张量x和卷积核张量K从而验证上述实现输出。此实现是基本的二维转置卷积运算。





或者，当输入x和卷积核K都是四维张量时，我们可以使用高级API获得相同的结果。

---

## 第 632 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 在转置卷积中，步幅被指定为中间结果（输出），而不是输入。使用图13.10.1中相同输入和卷积核张量，将步幅从1更改为2会增加中间张量的高和权重，因此输出张量在图13.10.2中。 图13.10.2:卷积核为2×2，步幅为2的转置卷积。阴影部分是中间张量的一部分，也是用于计算的输入和卷积核张量元素。

[图像描述] part04_16b53927cbbdadbaa32dd14a4d0a6f43d5c8c646c0e6f3edb991651b23c2cc37.jpg

The image shows a square 4×4 grid (matrix) with thick black borders and white cells. The visible entries, read left to right by rows, are:

Row 1: 0, 0, 0, 1  
Row 2: 0, 0, 2, 3  
Row 3: 0, 2, 0, 3  
Row 4: 4, 6, 6, 9

There are no labels, captions, or other text. The main subject is a numerical matrix/table of integers. Its educational or technical meaning is not specified in the image; it could represent a matrix in algebra, a table of counts, or another grid-based data structure.

[图像描述] part04_2b0f7dd01f21ec8033caf1d7b3a6918ddd6ded11f00f2c23d34884f3b6baa19a.jpg

The image is an educational diagram of a 2D transposed convolution with stride 2. Visible Chinese labels are 输入 (input), 核张量 (kernel tensor), 转置卷积（步幅2） (transposed convolution, stride 2), and 输出 (output). The input 2×2 matrix is [[0,1],[2,3]], and the kernel is also [[0,1],[2,3]]. The equation shows the 4×4 output as the sum of four shifted/scaled kernel contributions: a zero 2×2 block at top-left plus placements for input values 1, 2, and 3. The resulting output matrix is [[0,0,0,1],[0,0,2,3],[0,2,0,3],[4,6,6,9]]. It illustrates how stride-2 transposed convolution expands a 2×2 input to a 4×4 output by scattering each input value multiplied by the kernel and summing overlaps.

sk, z-lib.sk).pdf: Source figure
Context: 613
Structured table: <table><tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>1</td>
</tr>
<tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>3</td>
</tr>
<tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>3</td>
</tr>
<tr><td rowspan=1 colspan=1>4</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>9</td>
</tr>
</table>

<table><tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>1</td>
</tr>
<tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>3</td>
</tr>
<tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>3</td>
</tr>
<tr><td rowspan=1 colspan=1>4</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>9</td>
</tr>
</table>

13.10.2 填充、步幅和多通道

与常规卷积不同，在转置卷积中，填充被应用于的输出（常规卷积将填充应用于输入）。例如，当将高和宽两侧的填充数指定为1时，转置卷积的输出中将删除第一和最后的行与列。





在转置卷积中，步幅被指定为中间结果（输出），而不是输入。使用图13.10.1中相同输入和卷积核张量，将步幅从1更改为2会增加中间张量的高和权重，因此输出张量在图13.10.2中。



图13.10.2:卷积核为2×2，步幅为2的转置卷积。阴影部分是中间张量的一部分，也是用于计算的输入和卷积核张量元素。

以下代码可以验证图13.10.2中步幅为2的转置卷积的输出。

---

## 第 633 页

对于多个输入和输出通道，转置卷积与常规卷积以相同方式运作。假设输入有c个通道，且转置卷积为每个输入通道分配了一个 $k _ { h } \times k _ { w }$ 的卷积核张量。当指定多个输出通道时，每个输出通道将有一个 $\cdot c _ { i } \times k _ { h } \times k _ { w }$ 的卷积核。

同样，如果我们将x代入卷积层f来输出Y=f(X)，并创建一个与f具有相同的超参数、但输出通道数量是x中通道数的转置卷积层g，那么g(Y)的形状将与X相同。下面的示例可以解释这一点。

True

13.10.3 与矩阵变换的联系

转置卷积为何以矩阵变换命名呢？让我们首先看看如何使用矩阵乘法来实现卷积。在下面的示例中，我们定义了一个3×3的输入x和2×2卷积核K，然后使用corr2d函数计算卷积输出Y。





接下来，我们将卷积核K重写为包含大量0的稀疏权重矩阵W。权重矩阵的形状是(4，9)，其中非0元素来自卷积核K。



(continues on next page)

13.10. 转置卷积

---

## 第 634 页

(continued from previous page)





逐行连结输入X，获得了一个长度为9的矢量。然后，w的矩阵乘法和向量化的x给出了一个长度为4的向量。重塑它之后，可以获得与上面的原始卷积操作所得相同的结果Y：我们刚刚使用矩阵乘法实现了卷积。





同样，我们可以使用矩阵乘法来实现转置卷积。在下面的示例中，我们将上面的常规卷积2×2的输出Y作为转置卷积的输入。想要通过矩阵相乘来实现它，我们只需要将权重矩阵w的形状转置为(9,4)。





抽象来看，给定输入向量x和权重矩阵W，卷积的前向传播函数可以通过将其输入与权重矩阵相乘并输出向量y= Wx来实现。

由于反向传播遵循链式法则和 $\nabla _ { \mathbf { x } } \mathbf { y } = \mathbf { w } ^ { \top }$ ，卷积的反向传播函数可以通过将其输入与转置的权重矩阵W相乘来实现。因此，转置卷积层能够交换卷积层的正向传播函数和反向传播函数：它的正向传播和反向传播函数将输入向量分别与W和W相乘。

小结

· 与通过卷积核减少输入元素的常规卷积相反，转置卷积通过卷积核广播输入元素，从而产生形状大于输入的输出。

·如果我们将X输入卷积层f来获得输出Y= f(x)并创造一个与f有相同的超参数、但输出通道数是x中通道数的转置卷积层g，那么g(Y)的形状将与X相同。

· 我们可以使用矩阵乘法来实现卷积。转置卷积层能够交换卷积层的正向传播函数和反向传播函数。

---

## 第 635 页

练习

1. 在13.10.3节中，卷积输入x和转置的卷积输出z具有相同的形状。他们的数值也相同吗？为什么?

2. 使用矩阵乘法来实现卷积是否有效率？为什么？

13.11 全卷积网络

如13.9节中所介绍的那样，语义分割是对图像中的每个像素分类。全卷积网络（fully convolutional network，FCN)采用卷积神经网络实现了从图像像素到像素类别的变换(Long et al.,2015)。与我们之前在图像分类或目标检测部分介绍的卷积神经网络不同，全卷积网络将中间层特征图的高和宽变换回输入图像的尺寸：这是通过在13.10节中引入的转置卷积（transposed convolution）实现的。因此，输出的类别预测与输入图像在像素级别上具有一一对应关系：通道维的输出即该位置对应像素的类别预测。

13.11.1 构造模型

下面我们了解一下全卷积网络模型最基本的设计。如图13.11.1所示，全卷积网络先使用卷积神经网络抽取图像特征，然后通过1×1卷积层将通道数变换为类别个数，最后在13.10节中通过转置卷积层将特征图的高和宽变换为输入图像的尺寸。因此，模型输出与输入图像的高和宽相同，且最终输出通道包含了该空间位置像素的类别预测。

181https://discuss.d21.ai/t/3302

---

## 第 636 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.11.1: 全卷积网络
Context: 617 下面，我们使用在ImageNet数据集上预训练的ResNet-18模型来提取图像特征，并将该网络记为pretrained\_net。ResNet-18模型的最后几层包括全局平均汇聚层和全连接层，然而全卷积网络中不需要它们。

图13.11.1: 全卷积网络

下面，我们使用在ImageNet数据集上预训练的ResNet-18模型来提取图像特征，并将该网络记为pretrained\_net。ResNet-18模型的最后几层包括全局平均汇聚层和全连接层，然而全卷积网络中不需要它们。









(continues on next page)

---

## 第 637 页

(continued from previous page)



接下来，我们创建一个全卷积网络net。它复制了ResNet-18中大部分的预训练层，除了最后的全局平均汇聚层和最接近输出的全连接层。



给定高度为320和宽度为480的输入，net的前向传播将输入的高和宽减小至原来的1/32，即10和15。

torch.Size([1, 512, 10, 15])

接下来使用1×1卷积层将输出通道数转换为Pascal VOC2012数据集的类数（21类）。最后需要将特征图的高度和宽度增加32倍，从而将其变回输入图像的高和宽。回想一下6.3节中卷积层输出形状的计算方法：由于(320− 64 + 16 × 2 + 32)/32 = 10且(480− 64 + 16 × 2 + 32)/32 = 15，我们构造一个步幅为32的转置卷积层，并将卷积核的高和宽设为64，填充为16。我们可以看到如果步幅为s，填充为s/2（假设s/2是整数）且卷积核的高和宽为2s，转置卷积核会将输入的高和宽分别放大s倍。

13.11.2 初始化转置卷积层

在图像处理中，我们有时需要将图像放大，即上采样（upsampling)。双线性插值（bilinearinterpolation）是常用的上采样方法之一，它也经常用于初始化转置卷积层。

为了解释双线性插值，假设给定输入图像，我们想要计算上采样输出图像上的每个像素。

1. 将输出图像的坐标(x,y)映射到输入图像的坐标(x′,y′)上。例如，根据输入与输出的尺寸之比来映射。请注意，映射后的x'和y'是实数。

---

## 第 638 页

2. 在输入图像上找到离坐标(x′,y′)最近的4个像素。

3. 输出图像在坐标(x,y)上的像素依据输入图像上这4个像素及其与(x′,y′)的相对距离来计算。

双线性插值的上采样可以通过转置卷积层实现，内核由以下bilinear\_kernel函数构造。限于篇幅，我们只给出bilinear\_kernel函数的实现，不讨论算法的原理。



让我们用双线性插值的上采样实验它由转置卷积层实现。我们构造一个将输入的高和宽放大2倍的转置卷积层，并将其卷积核用bilinear\_kernel函数初始化。



读取图像X，将上采样的结果记作Y。为了打印图像，我们需要调整通道维的位置。

读取图像X，将上采样的结果记作Y。为了打印图像，我们需要调整通道维的位置。



可以看到，转置卷积层将图像的高和宽分别放大了2倍。除了坐标刻度不同，双线性插值放大的图像和在13.3节中打印出的原图看上去没什么两样。

---

## 第 639 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 全卷积网络用双线性插值的上采样初始化转置卷积层。对于1×1卷积层，我们使用Xavier初始化参数。

[图像描述] part04_9c6a443ae3ae5dec60cde43975b2980124d4adfb97689d8130f56453c3b2a5cd.jpg

A photograph displayed inside a matplotlib-style coordinate frame. Main subjects: a light-brown puppy lying down on the left, facing slightly upward/left, and a smaller gray-brown tabby kitten on the right with its mouth open. Both are on a plain white background.

Visible axis labels/OCR: vertical y-axis from top to bottom shows 0, 200, 400, 600, 800, 1000; horizontal x-axis shows 0, 500, 1000. The origin is at the upper left, with y increasing downward, indicating image pixel coordinates. No title or legend is visible. Educational/technical meaning: the image is overlaid with a coordinate system, likely for computer vision or image-processing demonstrations of pixel positions.

全卷积网络用双线性插值的上采样初始化转置卷积层。对于1×1卷积层，我们使用Xavier初始化参数。



13.11.3 读取数据集

我们用13.9节中介绍的语义分割读取数据集。指定随机裁剪的输出图像的形状为320×480：高和宽都可以被32整除。





13.11.4 训练

现在我们可以训练全卷积网络了。这里的损失函数和准确率计算与图像分类中的并没有本质上的不同，因为我们使用转置卷积层的通道来预测像素的类别，所以需要在损失计算中指定通道维。此外，模型基于每个像素的预测类别是否正确来计算准确率。



(continues on next page)

---

## 第 640 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.11.5 预测

[图像描述] part04_43e0d8935b06c25a91654171a9b26bfe70614e3b3c15305997d31d470224f8fa.jpg

A line chart showing learning curves over 5 training epochs. The x-axis is labeled **“epoch”** with ticks **1–5**; the y-axis ranges from **0.0 to 1.0** in 0.2 increments. The legend lists **“train loss”** (solid blue), **“train acc”** (dashed magenta), and **“test acc”** (dash-dot green). The blue training-loss curve starts near **1.0**, drops sharply below **0.7** after epoch 1, then generally declines with fluctuations to about **0.43** by epoch 5. Both accuracy curves start around **0.75–0.80**, rise slightly, and plateau near **0.84**, with train and test accuracy nearly overlapping. A light grid is visible. Educational meaning: the plot illustrates model training behavior—loss decreasing while training and test accuracy increase and stabilize—with test accuracy tracking training accuracy closely, suggesting no large generalization gap on this plot.

(continued from previous page)







13.11.5 预测

在预测时，我们需要将输入图像在各个通道做标准化，并转成卷积神经网络所需要的四维输入格式。



为了可视化预测的类别给每个像素，我们将预测类别映射回它们在数据集中的标注颜色。

测试数据集中的图像大小和形状各异。由于模型使用了步幅为32的转置卷积层，因此当输入图像的高或宽无法被32整除时，转置卷积层输出的高或宽会与输入图像的尺寸有偏差。为了解决这个问题，我们可以在图像中截取多块高和宽为32的整数倍的矩形区域，并分别对这些区域中的像素做前向传播。请注意，这些区域的并集需要完整覆盖输入图像。当一个像素被多个区域所覆盖时，它在不同区域前向传播中转置卷积层输出的平均值可以作为softmax运算的输入，从而预测类别。

为简单起见，我们只读取几张较大的测试图像，并从图像的左上角开始截取形状为320×480的区域用于预测。

---

## 第 641 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: mages[i], *crop_rect) pred = label2image(predict(X)) imgs += [X.permute(1,2,0), pred.cpu(), torchvision.transforms.functional.crop( test_labels[i], *crop_rect).permute(1,2,0)] d21.show_images(imgs[::3] + imgs[1::3] + imgs[2::3], 3, n, scale=2); ``` ![](images/part04_f693f82e03a71fbd37843706c20cd9205dbc1602b15018225ecc

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _e81f7cc135f4337ec8a9d1c439f23fb62cf2cd9ad3cccddbabb92a845e2ecf2f.jpg) ## 小结 · 全卷积网络先使用卷积神经网络抽取图像特征，然后通过1×1卷积层将通道数变换为类别个数，最后通过转置卷积层将特征图的高和宽变换为输入图像的尺寸。 ·在全卷积网络中，我们可以将转置卷积层初始化为双线性插值的上采样。 ## 练习 1.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _95778e1399be1e42b3a2ce8ac0f8dc757ea8b6140ce0e1202b0edfaf42991620.jpg) ![](images/part04_8a5bb2f7ed0d5ac83b2898207809d13d5a70f038f0b3d922972f

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _71474e9e77fdc9c361fa647f8d798aa5903b71a5913ddf8dd378e86a129a9a9f.jpg) ![](images/part04_c0817e41793e4d36d6c7691be436cd5850bf6343491f779db75b

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: ), torchvision.transforms.functional.crop( test_labels[i], *crop_rect).permute(1,2,0)] d21.show_images(imgs[::3] + imgs[1::3] + imgs[2::3], 3, n, scale=2); ``` ![](images/part04_b75fdd1685aaf8ef2138aeb465b93f2ba0d7c65dd73a00905cb5

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 1.show_images(imgs[::3] + imgs[1::3] + imgs[2::3], 3, n, scale=2); ``` ![](images/part04_71474e9e77fdc9c361fa647f8d798aa5903b71a5913ddf8dd378

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _b13f22d456054f2a9884c3cce2a8eb0238071a69ecee9d49114fdee14c93a3dc.jpg) ## 小结 · 全卷积网络先使用卷积神经网络抽取图像特征，然后通过1×1卷积层将通道数变换为类别个数，最后通过转置卷积层将特征图的高和宽变

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _f693f82e03a71fbd37843706c20cd9205dbc1602b15018225ecc6beb4cb4dd90.jpg) ![](images/part04_9768a34608e6b265b8e3510faa9bad63412d45afad4439c6ce8b

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _8ede63f06cfbd741ce47ba890ef9bbc3d9a4d250a7dce0ba7b8195723a45eff4.jpg) ![](images/part04_e81f7cc135f4337ec8a9d1c439f23fb62cf2cd9ad3cccddbabb9

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _b75fdd1685aaf8ef2138aeb465b93f2ba0d7c65dd73a00905cb5cab16b25a3c3.jpg) ![](images/part04_3f7bb7f8edd3a7f0f7d22680d9116775c2857c9052f74ebf5d4c

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _0f160a59d02c115aa349ca3e02b406cfeebcc523044e918f8d3662b51bdf2cb8.jpg) ![](images/part04_b13f22d456054f2a9884c3cce2a8eb0238071a69ecee9d49114f

[图像描述] part04_0f160a59d02c115aa349ca3e02b406cfeebcc523044e918f8d3662b51bdf2cb8.jpg

The image shows a large passenger airplane, appearing to be a wide-body jet, on an airport tarmac under an overcast, gray sky. The aircraft has a mostly white fuselage with a dark-colored tail fin. Its landing gear is deployed, with the nose and main wheels visible on the ground. The plane is viewed from a front-left angle. In the foreground, there are indistinct airport structures or equipment, including what looks like a dark container and yellow/orange framework, possibly ground support equipment. No visible text, labels, logos, or markings are legible due to image blurriness. The image is relevant to aviation, aircraft ground operations, and airport environments.

[图像描述] part04_3f7bb7f8edd3a7f0f7d22680d9116775c2857c9052f74ebf5d4c08ed864638a9.jpg

A black-background image showing a dark blue silhouette that resembles a simple sailboat or boat icon. The shape has a low, elongated hull with a raised section near the left, a taller rounded cabin/hull section at right, a thin vertical mast rising from the right side with a small angled flag near the top, and a short diagonal line extending from the stern. No visible text or OCR. It appears to be a low-resolution graphic, clip-art-style illustration, or simple shape/mask rather than a photograph; its educational/technical meaning is limited to depicting a boat silhouette.

[图像描述] part04_71474e9e77fdc9c361fa647f8d798aa5903b71a5913ddf8dd378e86a129a9a9f.jpg

The image has no visible text, labels, or logos. It shows a black background containing two irregular, rounded, lime-green regions side by side. The left green region is roughly rectangular with uneven edges. The right green region is more rounded, and a distinct teal/blue-gray patch occupies its upper-right corner. The regions are separated by a narrow vertical black gap. The image resembles a color-coded segmentation mask or labeled-region diagram, with green and teal/blue representing different classes or areas and black representing background; however, no legend or caption is present to confirm the specific meaning.

[图像描述] part04_8a5bb2f7ed0d5ac83b2898207809d13d5a70f038f0b3d922972f4d0952fac6a1.jpg

The image shows a dark red silhouette of an airplane against a solid black background. The aircraft is viewed from the side, facing left. Visible features include a rounded nose, a long fuselage, a vertical tail fin, and extended landing gear with two wheels beneath the body. The silhouette has a thin, light-colored outline. No text, labels, or logos are present. The image is low-resolution and appears to be a simple graphic or clipart-style illustration. Its educational or technical meaning is limited to a basic side-profile representation of a fixed-wing aircraft, potentially useful for illustrating aircraft shape, silhouette identification, or landing gear configuration.

[图像描述] part04_8ede63f06cfbd741ce47ba890ef9bbc3d9a4d250a7dce0ba7b8195723a45eff4.jpg

Low-resolution image showing the ends of two passenger railcars facing or positioned near each other. Both cars are cream/white with a wide red horizontal stripe, dark windows, and dark undercarriages. A gray, rectangular structure—possibly a station wall or platform feature—fills the space behind and between the cars. No visible text, labels, diagrams, or logos are legible. The image is blurry and pixelated, so fine details cannot be confirmed. Technically, it illustrates railway passenger rolling stock and car-end alignment/clearance, but the exact context is unclear.

[图像描述] part04_95778e1399be1e42b3a2ce8ac0f8dc757ea8b6140ce0e1202b0edfaf42991620.jpg

A very low-resolution, blurry rectangular photograph with a thin black border. It shows a calm body of water with a moored boat in the foreground/right: the boat has a white or pale hull with a pinkish-red section and a tall, thin mast. Reflections of the boat and shoreline are visible on the water. In the background are trees, some with autumn-colored foliage, under an overcast gray sky. No visible text, labels, logos, tables, or diagrams; OCR yields nothing legible. The main subject is the boat and waterside scene. Technically, the image’s heavy blur and low detail make it useful only as an example of degraded image quality or a general river/boat scene, not for identifying specific objects or text.

[图像描述] part04_9768a34608e6b265b8e3510faa9bad63412d45afad4439c6ce8b44eaa5e7eeed.jpg

The image shows a black rectangular field containing two large, bright green irregular shapes separated by a narrow vertical black gap. The left shape is roughly rectangular with a rounded upper-right corner and a stepped, uneven bottom edge. The right shape mirrors it with an irregular left edge and horizontal protrusions along its lower right. Both shapes have slightly lighter green, jagged outlines, suggesting digital segmentation or edge artifacts. No text, labels, numbers, diagrams, or logos are visible. The overall form resembles two facing map-like silhouettes divided down the center, or a binary image mask from image processing/remote sensing. Its technical meaning likely relates to object segmentation, region-of-interest masking, or classification, where green marks selected regions against a black background; no deeper context can be confirmed from the image alone.

[图像描述] part04_b13f22d456054f2a9884c3cce2a8eb0238071a69ecee9d49114fdee14c93a3dc.jpg

Black rectangular image containing a single solid dark-blue, irregularly oval/blob-shaped region in the lower-right area. The blue object has soft, slightly blurred edges and no internal texture or detail. Background is uniformly black. No visible text, labels, axes, scale bars, logos, or diagrams. The image resembles a segmentation mask or region-of-interest crop; the blue shape cannot be reliably identified as a specific biological or physical object.

[图像描述] part04_b75fdd1685aaf8ef2138aeb465b93f2ba0d7c65dd73a00905cb5cab16b25a3c3.jpg

The image shows a solid, dark-red irregular blob on a black background. The red region is elongated horizontally, with rounded, uneven edges and a slightly wider left side tapering toward the right. It touches or nearly touches the left border of the frame. There is no visible text, labels, diagrams, tables, or logos. The image appears to be a binary or semantic segmentation mask: red marks the target object/region and black marks background, with the contour showing the object’s extent. No specific object identity can be confirmed from the image alone.

[图像描述] part04_c0817e41793e4d36d6c7691be436cd5850bf6343491f779db75b8f2f4746fe2a.jpg

The image shows a solid lime/olive-green irregular shape on a black background, enclosed by a thin light-gray outline. No text, labels, or logos are visible. The shape has a pointed left side, a slanted top edge, a stepped/notched right side, and an uneven bottom boundary. It appears to be a binary segmentation mask or annotated region of interest, likely from computer-vision or image-analysis work, where the green area marks a detected object and the black area marks background.

[图像描述] part04_e81f7cc135f4337ec8a9d1c439f23fb62cf2cd9ad3cccddbabb92a845e2ecf2f.jpg

The image displays a solid, bright lime-green silhouette against a plain black background. The irregular shape loosely resembles an abstract animal, such as a rabbit or a dog facing right, featuring a large rounded base, a narrow "neck," a protruding "head" section, and a small top protrusion akin to an ear. There is no visible text, OCR, or labels present. In an educational or technical context, this image represents a binary segmentation mask or an isolated contour, commonly used in computer vision and image processing to distinguish an object from its background.

[图像描述] part04_f693f82e03a71fbd37843706c20cd9205dbc1602b15018225ecc6beb4cb4dd90.jpg

Black-and-white, low-resolution photograph of a locomotive viewed head-on at a station platform at night. The dominant feature is the train’s front nose, painted with bold diagonal chevron/V-shaped warning stripes. Small, indistinct markings appear on the upper front panel, possibly numbers or letters such as “104” or “CN,” but they are not clearly legible. A blurred sign is visible at upper left, also illegible. Station lights appear in the background, and the platform edge runs along the lower left. The image illustrates railway transport, night operations, and the use of high-visibility frontal markings on locomotives. No tables or diagrams are present; OCR is unreliable due to blur and low resolution.

如果将转置卷积层改用Xavier随机初始化，结果有什么变化？

对于这些测试图像，我们逐一打印它们截取的区域，再打印预测结果，最后打印标注的类别。



























小结

· 全卷积网络先使用卷积神经网络抽取图像特征，然后通过1×1卷积层将通道数变换为类别个数，最后通过转置卷积层将特征图的高和宽变换为输入图像的尺寸。

·在全卷积网络中，我们可以将转置卷积层初始化为双线性插值的上采样。

---

## 第 642 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.12.1:输入内容图像和风格图像，输出风格迁移后的合成图像
Context: 本节将介绍如何使用卷积神经网络，自动将一个图像中的风格应用在另一图像之上，即风格迁移（styletrans-fer）(Gatys et al.,2016)。这里我们需要两张输入图像：一张是内容图像，另一张是风格图像。

,2016)。这里我们需要两张输入图像：一张是内容图像，另一张是风格图像。我们将使用神经网络修改内容图像，使其在风格上接近风格图像。例如，图13.12.1中的内容图像为本书作者在西雅图郊区的雷尼尔山国家公园拍摄的风景照，而风格图像则是一幅主题为秋天橡树的油画。最终输出的合成图像应用了风格图像的油画笔触让整体颜色更加鲜艳，同时保留了内容图像中物体主体的形状。 182https://discuss.d21.ai/t/3297

练习

1. 如果将转置卷积层改用Xavier随机初始化，结果有什么变化？

2. 调节超参数，能进一步提升模型的精度吗？

3. 预测测试图像中所有像素的类别。

4. 最初的全卷积网络的论文中(Long et al., 2015)还使用了某些卷积神经网络中间层的输出。试着实现这个想法。

Discussions182

13.12 风格迁移

摄影爱好者也许接触过滤波器。它能改变照片的颜色风格，从而使风景照更加锐利或者令人像更加美白。但一个滤波器通常只能改变照片的某个方面。如果要照片达到理想中的风格，可能需要尝试大量不同的组合。这个过程的复杂程度不亚于模型调参。

如果要照片达到理想中的风格，可能需要尝试大量不同的组合。这个过程的复杂程度不亚于模型调参。

本节将介绍如何使用卷积神经网络，自动将一个图像中的风格应用在另一图像之上，即风格迁移（styletrans-fer）(Gatys et al.,2016)。这里我们需要两张输入图像：一张是内容图像，另一张是风格图像。我们将使用神经网络修改内容图像，使其在风格上接近风格图像。例如，图13.12.1中的内容图像为本书作者在西雅图郊区的雷尼尔山国家公园拍摄的风景照，而风格图像则是一幅主题为秋天橡树的油画。最终输出的合成图像应用了风格图像的油画笔触让整体颜色更加鲜艳，同时保留了内容图像中物体主体的形状。

图13.12.1:输入内容图像和风格图像，输出风格迁移后的合成图像

182https://discuss.d21.ai/t/3297

---

## 第 643 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.12.2: 基于卷积神经网络的风格迁移。实线箭头和虚线箭头分别表示前向传播和反向传播
Context: 图13.12.2用简单的例子阐述了基于卷积神经网络的风格迁移方法。首先，我们初始化合成图像，例如将其初始化为内容图像。

2用简单的例子阐述了基于卷积神经网络的风格迁移方法。首先，我们初始化合成图像，例如将其初始化为内容图像。该合成图像是风格迁移过程中唯一需要更新的变量，即风格迁移所需迭代的模型参数。然后，我们选择一个预训练的卷积神经网络来抽取图像的特征，其中的模型参数在训练中无须更新。

然后，我们选择一个预训练的卷积神经网络来抽取图像的特征，其中的模型参数在训练中无须更新。这个深度卷积神经网络凭借多个层逐级抽取图像的特征，我们可以选择其中某些层的输出作为内容特征或风格特征。以图13.12.2为例，这里选取的预训练的神经网络含有3个卷积层，其中第二层输出内容特征，第一层和第三层输出风格特征。

接下来，我们通过前向传播（实线箭头方向）计算风格迁移的损失函数，并通过反向传播（虚线箭头方向）迭代模型参数，即不断更新合成图像。风格迁移常用的损失函数由3部分组成：

13.12.1 方法

图13.12.2用简单的例子阐述了基于卷积神经网络的风格迁移方法。首先，我们初始化合成图像，例如将其初始化为内容图像。该合成图像是风格迁移过程中唯一需要更新的变量，即风格迁移所需迭代的模型参数。然后，我们选择一个预训练的卷积神经网络来抽取图像的特征，其中的模型参数在训练中无须更新。这个深度卷积神经网络凭借多个层逐级抽取图像的特征，我们可以选择其中某些层的输出作为内容特征或风格特征。以图13.12.2为例，这里选取的预训练的神经网络含有3个卷积层，其中第二层输出内容特征，第一层和第三层输出风格特征。

图13.12.2: 基于卷积神经网络的风格迁移。

图13.12.2: 基于卷积神经网络的风格迁移。实线箭头和虚线箭头分别表示前向传播和反向传播

接下来，我们通过前向传播（实线箭头方向）计算风格迁移的损失函数，并通过反向传播（虚线箭头方向）迭代模型参数，即不断更新合成图像。风格迁移常用的损失函数由3部分组成：

1. 内容损失使合成图像与内容图像在内容特征上接近；

2. 风格损失使合成图像与风格图像在风格特征上接近；

3.

风格损失使合成图像与风格图像在风格特征上接近；

3. 全变分损失则有助于减少合成图像中的噪点。

最后，当模型训练结束时，我们输出风格迁移的模型参数，即得到最终的合成图像。

在下面，我们将通过代码来进一步了解风格迁移的技术细节。

13.12.2 阅读内容和风格图像

首先，我们读取内容和风格图像。从打印出的图像坐标轴可以看出，它们的尺寸并不一样。



(continues on next page)

---

## 第 644 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: style\_img = d21.Image.open('../img/autumn-oak.jpg') d21.plt.imshow(style\_img); 13.12.3 预处理和后处理

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: (continued from previous page) style\_img = d21.Image.open('../img/autumn-oak.jpg') d21.plt.imshow(style\_img);

[图像描述] part04_a040cefcdf07b29f1054e9a7b35f7a0c4e0b0e060498b46c67a7168201bf9533.jpg

A colorful, impressionist-style autumn landscape is displayed as an image inside a two-dimensional plot. The scene shows trees with red, orange, and yellow foliage against a clear blue sky, with a brightly mottled forest floor in reds, oranges, yellows, purples, and greens. Visible axis tick labels are on the y-axis: 0, 200, 400, 600, 800, 1000; and on the x-axis: 0, 500, 1000, 1500. The y-axis is inverted, with 0 at the top, and there are no axis titles, legend, or title. The technical meaning is a raster image plotted within coordinate axes, likely generated with a plotting library such as Matplotlib; the numeric coordinates indicate pixel/image dimensions rather than spatial units.

[图像描述] part04_ccbb275ae672f6dc701e54393300d8665a9febf427671ce7fc0c6f041380f65f.jpg

A landscape photograph displayed in a Matplotlib-style plot with pixel-coordinate axes. The y-axis is inverted, labeled from top to bottom with visible tick values **0, 250, 500, 750, 1000, 1250**; the x-axis shows **0, 500, 1000, 1500, 2000**. No title, legend, or text labels beyond these numbers are visible.

The scene shows a mountainous valley: layered blue-gray mountain ranges under a cloudy sky, forested slopes, close foreground evergreen trees on the left, low mist/fog in the midground, and a small building with an orange-brown roof in the lower right. The image illustrates how a raster landscape image appears as a 2D array with image-pixel coordinates, including the common top-left origin with y increasing downward.

(continued from previous page)



style\_img = d21.Image.open('../img/autumn-oak.jpg') d21.plt.imshow(style\_img);



13.12.3 预处理和后处理

下面，定义图像的预处理函数和后处理函数。预处理函数preprocess对输入图像在RGB三个通道分别做标准化，并将结果变换成卷积神经网络接受的输入格式。后处理函数postprocess则将输出图像中的像素值还原回标准化之前的值。由于图像打印函数要求每个像素的浮点数值在0～1之间，我们对小于0和大于1的值分别取0和1。



(continues on next page)

---

## 第 645 页

13.12.4 抽取图像特征

我们使用基于ImageNet数据集预训练的VGG-19模型来抽取图像特征(Gatys et al., 2016)。

为了抽取图像的内容特征和风格特征，我们可以选择VGG网络中某些层的输出。一般来说，越靠近输入层，越容易抽取图像的细节信息；反之，则越容易抽取图像的全局信息。为了避免合成图像过多保留内容图像的细节，我们选择VGG较靠近输出的层，即内容层，来输出图像的内容特征。我们还从VGG中选择不同层的输出来匹配局部和全局的风格，这些图层也称为风格层。正如7.2节中所介绍的，VGG网络使用了5个卷积块。实验中，我们选择第四卷积块的最后一个卷积层作为内容层，选择每个卷积块的第一个卷积层作为风格层。这些层的索引可以通过打印pretrained\_net实例获取。

使用VGG层抽取特征时，我们只需要用到从输入层到最靠近输出层的内容层或风格层之间的所有层。下面构建一个新的网络net，它只保留需要用到的VGG的所有层。

---

## 第 646 页

给定输入x，如果我们简单地调用前向传播net(X)，只能获得最后一层的输出。由于我们还需要中间层的输出，因此这里我们逐层计算，并保留内容层和风格层的输出。



下面定义两个函数：get\_contents函数对内容图像抽取内容特征；get\_styles函数对风格图像抽取风格特征。因为在训练时无须改变预训练的VGG的模型参数，所以我们可以在训练开始之前就提取出内容特征和风格特征。由于合成图像是风格迁移所需迭代的模型参数，我们只能在训练过程中通过调用extract\_features函数来抽取合成图像的内容特征和风格特征。

13.12.5 定义损失函数

下面我们来描述风格迁移的损失函数。它由内容损失、风格损失和全变分损失3部分组成。

内容损失

与线性回归中的损失函数类似，内容损失通过平方误差函数衡量合成图像与内容图像在内容特征上的差异。  
平方误差函数的两个输入均为extract\_features函数计算所得到的内容层的输出。

---

## 第 647 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sum _ { i , j } | x _ { i , j } - x _ { i + 1 , j } | + | x _ { i , j } - x _ { i , j + 1 } |\tag{13.12.1}
$$

风格损失

风格损失与内容损失类似，也通过平方误差函数衡量合成图像与风格图像在风格上的差异。为了表达风格层输出的风格，我们先通过extract\_features函数计算风格层的输出。假设该输出的样本数为1，通道数为 $^ { l c , }$ 高和宽分别为h和w，我们可以将此输出转换为矩阵X，其有c行和hw列。这个矩阵可以被看作由c个长度为hw的向量 $\mathbf { x } _ { 1 } , \ldots , \mathbf { x } _ { c }$ 组合而成的。其中向量 ${ \bf x } _ { i }$ 代表了通道i上的风格特征。

\mathbf { x } _ { c }$ 组合而成的。其中向量 ${ \bf x } _ { i }$ 代表了通道i上的风格特征。

在这些向量的格拉姆矩阵 $\mathbf { X } \mathbf { X } ^ { \top } \in \mathbb { R } ^ { c \times c }$ 中，ii例列的元素 $x _ { i j }$ 即向量 $\mathbf { x } _ { i }$ 和 $\mathbf { \Delta x } _ { j }$ 的内积。它表达了通道i和通道 ${ \bf \dot { \rho } } _ { j }$ 上风格特征的相关性。我们用这样的格拉姆矩阵来表达风格层输出的风格。需要注意的是，当hw的值较大时，格拉姆矩阵中的元素容易出现较大的值。

需要注意的是，当hw的值较大时，格拉姆矩阵中的元素容易出现较大的值。此外，格拉姆矩阵的高和宽皆为通道数 $\scriptstyle { \int _ { c _ { 0 } } }$ 为了让风格损失不受这些值的大小影响，下面定义的gram函数将格拉姆矩阵除以了矩阵中元素的个数，即chw。



自然地，风格损失的平方误差函数的两个格拉姆矩阵输入分别基于合成图像与风格图像的风格层输出。这里假设基于风格图像的格拉姆矩阵gram\_Y已经预先计算好了。

全变分损失

有时候，我们学到的合成图像里面有大量高频噪点，即有特别亮或者特别暗的颗粒像素。一种常见的去噪方法是全变分去噪(total variation denoising)：假设 $x _ { i , j }$ 表示坐标(i,j)处的像素值，降低全变分损失

$$
\sum _ { i , j } | x _ { i , j } - x _ { i + 1 , j } | + | x _ { i , j } - x _ { i , j + 1 } |\tag{13.12.1}
$$

能够尽可能使邻近的像素值相似。

---

## 第 648 页

损失函数

风格转移的损失函数是内容损失、风格损失和总变化损失的加权和。通过调节这些权重超参数，我们可以权衡合成图像在保留内容、迁移风格以及去噪三方面的相对重要性。



13.12.6 初始化合成图像

在风格迁移中，合成的图像是训练期间唯一需要更新的变量。因此，我们可以定义一个简单的模型SynthesizedImage，并将合成的图像视为模型参数。模型的前向传播只需返回模型参数即可。



下面，我们定义get\_inits函数。该函数创建了合成图像的模型实例，并将其初始化为图像X。风格图像在各个风格层的格拉姆矩阵styles\_Y\_gram将在训练前预先计算好。

---

## 第 649 页

13.12.7 训练模型

在训练模型进行风格迁移时，我们不断抽取合成图像的内容特征和风格特征，然后计算损失函数。下面定义了训练循环。



现在我们训练模型：首先将内容图像和风格图像的高和宽分别调整为300和450像素，用内容图像来初始化合成图像。

---

## 第 650 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 我们可以看到，合成图像保留了内容图像的风景和物体，并同时迁移了风格图像的色彩。例如，合成图像具有与风格图像中一样的色彩块，其中一些甚至具有画笔笔触的细微纹理。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 631

[图像描述] part04_3609a0c6dcfcabe018bc5ea21f0a58580b474c44872eda8814f0dd6b908238e9.jpg

A rectangular image is shown inside a black plot frame with labeled axes. The x-axis ticks read 0, 100, 200, 300, and 400; the y-axis ticks read 0, 100, and 200, with 0 at the top (inverted image coordinates). There is no title, legend, or other visible text.

The main subject is an abstract, heavily textured, landscape-like image. The upper portion contains swirling pale pink, white, and blue forms resembling a cloudy sky. Across the middle are dark blue-green horizontal bands suggestive of distant hills or water. The lower area is a noisy mix of brown, green, red, blue, and ochre patches, resembling vegetation or terrain. The image has a painterly, pixelated, or algorithmically distorted appearance.

Technically, it appears to be displayed as a raster/image array in a plotting environment, with pixel coordinates on both axes; the visual content resembles a neural-network feature visualization or similarly generated abstract image rather than a natural photograph.

[图像描述] part04_61246070e20f0fba1d4babc52e9e1fd29ef54cc65415d3c5c566824aba3ff780.jpg

Line chart titled by axis labels only: y-axis “loss” (ticks 0, 2, 4, 6, 8) and x-axis “epoch” (ticks 100, 200, 300, 400, 500). Legend: solid blue line “content,” dashed magenta line “style,” and dash-dot green line “TV.”

The plot shows training loss over epochs. The green TV loss starts near 8, drops steeply before epoch 100, then declines more gradually with small stepped irregularities, ending near 1 at epoch 500. The magenta style loss starts around 1.8, falls rapidly to near 0 by roughly epoch 50, and remains near 0. The blue content loss starts around 1.8, decreases to about 1.1 by epoch 100, then slowly declines to roughly 0.7 by epoch 500.

This is a technical training-curve figure, likely from neural style transfer optimization, comparing content, style, and total-variation (TV) loss convergence.

我们可以看到，合成图像保留了内容图像的风景和物体，并同时迁移了风格图像的色彩。例如，合成图像具有与风格图像中一样的色彩块，其中一些甚至具有画笔笔触的细微纹理。

小结

·风格迁移常用的损失函数由3部分组成：（1）内容损失使合成图像与内容图像在内容特征上接近；（2)风格损失令合成图像与风格图像在风格特征上接近；（3）全变分损失则有助于减少合成图像中的噪点。

· 我们可以通过预训练的卷积神经网络来抽取图像的特征，并通过最小化损失函数来不断更新合成图像来作为模型参数。

· 我们使用格拉姆矩阵表达风格层输出的风格。

练习

1.

选择不同的内容和风格层，输出有什么变化？

2. 调整损失函数中的权重超参数。输出是否保留更多内容或减少更多噪点?

3. 替换实验中的内容图像和风格图像，能创作出更有趣的合成图像吗?

4. 我们可以对文本使用风格迁移吗？提示:可以参阅调查报告(Hu et al., 2020)。Discussions183

13.13 实战 Kaggle 比赛：图像分类(CIFAR-10)

之前几节中，我们一直在使用深度学习框架的高级API直接获取张量格式的图像数据集。但是在实践中，图像数据集通常以图像文件的形式出现。本节将从原始图像文件开始，然后逐步组织、读取并将它们转换为张量格式。

183 https://discuss.d21.ai/t/3300

---

## 第 651 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.13.1显示了竞赛网站页面上的信息。为了能提交结果，首先需要注册一个Kaggle账户。 图13.13.1:CIFAR-10图像分类竞赛页面上的信息。竞赛用的数据集可通过点击“Data”选项卡获取。
Context: 我们在13.

13.1:CIFAR-10图像分类竞赛页面上的信息。竞赛用的数据集可通过点击“Data”选项卡获取。
Context: 我们在13.1节中对CIFAR-10数据集做了一个实验。CIFAR-10是计算机视觉领域中的一个重要的数据集。本节将运用我们在前几节中学到的知识来参加CIFAR-10图像分类问题的Kaggle竞赛，比赛的网址是https://www.kaggle.com/c/cifar-10。

我们在13.1节中对CIFAR-10数据集做了一个实验。CIFAR-10是计算机视觉领域中的一个重要的数据集。本节将运用我们在前几节中学到的知识来参加CIFAR-10图像分类问题的Kaggle竞赛，比赛的网址是https://www.kaggle.com/c/cifar-10。

图13.13.1显示了竞赛网站页面上的信息。为了能提交结果，首先需要注册一个Kaggle账户。
图13.13.1:CIFAR-10图像分类竞赛页面上的信息。竞赛用的数据集可通过点击“Data”选项卡获取。

13.13.1 获取并组织数据集

比赛数据集分为训练集和测试集，其中训练集包含50000张、测试集包含300000张图像。在测试集中，10000张图像将被用于评估，而剩下的290000张图像将不会被进行评估，包含它们只是为了防止手动标记测试集并提交标记结果。两个数据集中的图像都是png格式，高度和宽度均为32像素并有三个颜色通道(RGB)。这些图片共涵盖10个类别：飞机、汽车、鸟类、猫、鹿、狗、青蛙、马、船和卡车。图13.13.1的左上角显示了数据集中飞机、汽车和鸟类的一些图像。

---

## 第 652 页

下载数据集

登录Kaggle后，我们可以点击图13.13.1中显示的CIFAR-10图像分类竞赛网页上的“Data”选项卡，然后单击“Download All”按钮下载数据集。在../data中解压下载的文件并在其中解压缩train.7z和test.7z后，在以下路径中可以找到整个数据集：

• ../data/cifar-10/train/[1-50000].png

• ../data/cifar-10/test/[1-300000].png

• ../data/cifar-10/trainLabels.csv



train和test文件夹分别包含训练和测试图像，trainLabels.csv含有训练图像的标签，sample\_submission.  
csv是提交文件的范例。

为了便于入门，我们提供包含前1000个训练图像和5个随机测试图像的数据集的小规模样本。要使用Kaggle竞赛的完整数据集，需要将以下demo变量设置为False。

Downloading ../data/kaggle\_cifar10\_tiny.zip from http://d2l-data.s3-accelerate.amazonaws.com/kaggle\_ cifar10\_tiny.zip..

整理数据集

我们需要整理数据集来训练和测试模型。首先，我们用以下函数读取CSV文件中的标签，它返回一个字典，该字典将文件名中不带扩展名的部分映射到其标签。



(continues on next page)

---

## 第 653 页

(continued from previous page)



接下来，我们定义reorg\_train\_valid函数来将验证集从原始的训练集中拆分出来。此函数中的参数valid\_ratio是验证集中的样本数与原始训练集中的样本数之比。更具体地说，令n等于样本最少的类别中的图像数量，而r是比率。验证集将为每个类别拆分出max(nr|,1)张图像。让我们以valid\_ratio=0.1为例，由于原始的训练集有50000张图像，因此train\_valid\_test/train路径中将有45000张图像用于训练，而剩下5000张图像将作为路径train\_valid\_test/valid中的验证集。组织数据集后，同类别的图像将被放置在同一文件夹下。



(continues on next page)

13.13. 实战 Kaggle 比赛：图像分类(CIFAR-10)

---

## 第 654 页

(continued from previous page)



下面的reorg\_test函数用来在预测期间整理测试集，以方便读取。



最后，我们使用一个函数来调用前面定义的函数read\_csv\_labels、reorg\_train\_valid和reorg\_test。



在这里，我们只将样本数据集的批量大小设置为32。在实际训练和测试中，应该使用Kaggle竞赛的完整数据集，并将batch\_size设置为更大的整数，例如128。我们将10%的训练样本作为调整超参数的验证集。



13.13.2 图像增广

我们使用图像增广来解决过拟合的问题。例如在训练中，我们可以随机水平翻转图像。我们还可以对彩色图像的三个RGB通道执行标准化。下面，我们列出了其中一些可以调整的操作。



(continues on next page)

---

## 第 655 页

在测试期间，我们只对图像执行标准化，以消除评估结果中的随机性。



13.13.3 读取数据集

接下来，我们读取由原始图像组成的数据集，每个样本都包括一张图片和一个标签。



在训练期间，我们需要指定上面定义的所有图像增广操作。当验证集在超参数调整过程中用于模型评估时不应引入图像增广的随机性。在最终预测之前，我们根据训练集和验证集组合而成的训练模型进行训练，以充分利用所有标记的数据。



13.13. 实战 Kaggle 比赛：图像分类(CIFAR-10)

---

## 第 656 页

13.13.4 定义模型

我们定义了7.6节中描述的Resnet-18模型。



13.13.5 定义训练函数

我们将根据模型在验证集上的表现来选择模型并调整超参数。下面我们定义了模型训练函数train。



(continues on next page)

---

## 第 657 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.13. 实战 Kaggle 比赛：图像分类(CIFAR-10)

[图像描述] part04_760262ce333a6643a17e62d371f6d0d9971fd87165debb4254d4a1bb2c16b38b.jpg

Line plot of training and validation metrics over 20 epochs. Axes: x-axis “epoch” labeled 5, 10, 15, 20; y-axis ticks 0.5, 1.0, 1.5, 2.0. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “valid acc.” Train loss falls from above 2.0 at epoch 1 to about 0.7 by epoch 20, with a sharp drop near epoch 15. Train accuracy increases from roughly 0.25 to about 0.75. Validation accuracy rises more slowly from about 0.25 to around 0.45 and plateaus, with a visible gap from training accuracy—suggesting overfitting or limited generalization.

(continued from previous page)

13.13.6 训练和验证模型

现在，我们可以训练和验证模型了，而以下所有超参数都可以调整。例如，我们可以增加周期的数量。当1r\_period和1r\_decay分别设置为4和0.9时，优化算法的学习速率将在每4个周期乘以0.9。为便于演示，我们在这里只训练20个周期。

---

## 第 658 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 向Kaggle提交结果的方法与4.10节中的方法类似，上面的代码将生成一个 submission.csv文件，其格式符合Kaggle竞赛的要求。

[图像描述] part04_dff1df49e1122b95090cd161a995e0b1a87b678cf5c091dc143bbd83d6a2d3c0.jpg

A line chart showing training metrics over 20 epochs. The x-axis is labeled “epoch” with ticks at 5, 10, 15, and 20; the y-axis has numeric ticks at 0.5, 1.0, 1.5, and 2.0, with no axis title. A legend in the upper right identifies a solid blue line as “train loss” and a dashed magenta line as “train acc.” Train loss starts near 2.3 at epoch 1 and generally decreases, with jagged fluctuations, to about 0.7 by epoch 20. Train accuracy starts near 0.2–0.3 and generally rises, also with fluctuations, to about 0.7, nearly meeting the loss curve near the end. Educational meaning: the plot visualizes model convergence during training, with loss trending downward and accuracy trending upward.

13.13.7 在 Kaggle 上对测试集进行分类并提交结果

在获得具有超参数的满意的模型后，我们使用所有标记的数据（包括验证集）来重新训练模型并对测试集进行分类。







向Kaggle提交结果的方法与4.10节中的方法类似，上面的代码将生成一个 submission.csv文件，其格式符合Kaggle竞赛的要求。

---

## 第 659 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图13.14.1：狗的品种鉴定比赛网站，可以通过单击“数据”选项卡来获得比赛数据集。
Context: 在这场比赛中，我们将识别120类不同品种的狗。这个数据集实际上是著名的ImageNet的数据集子集。与13.13节中CIFAR-10数据集中的图像不同，ImageNet数据集中的图像更高更宽，且尺寸不一。 13.14.实战Kaggle比赛：狗的品种识别(ImageNet Dogs)

小结

·将包含原始图像文件的数据集组织为所需格式后，我们可以读取它们。

· 我们可以在图像分类竞赛中使用卷积神经网络和图像增广。

练习

1. 在这场Kaggle竞赛中使用完整的CIFAR-10数据集。将超参数设为batch\_size = 128， num\_epochs = 100，1r = 0.1，1r\_period = 50，1r\_decay = 0.1。看看在这场比赛中能达到什么准确度和排名。能进一步改进吗?

2. 不使用图像增广时，能获得怎样的准确度?

2. 不使用图像增广时，能获得怎样的准确度?

Discussions184

13.14 实战Kaggle比赛：狗的品种识别（ImageNet Dogs）

本节我们将在Kaggle上实战狗品种识别问题。本次比赛网址是https://www.kaggle.com/c/dog-breed-identification。图13.14.1显示了鉴定比赛网页上的信息。需要一个Kaggle账户才能提交结果。

在这场比赛中，我们将识别120类不同品种的狗。这个数据集实际上是著名的ImageNet的数据集子集。与13.13节中CIFAR-10数据集中的图像不同，ImageNet数据集中的图像更高更宽，且尺寸不一。

图13.14.1：狗的品种鉴定比赛网站，可以通过单击“数据”选项卡来获得比赛数据集。

---

## 第 660 页

13.14.1 获取和整理数据集

比赛数据集分为训练集和测试集，分别包含RGB（彩色）通道的10222张、10357张JPEG图像。在训练数据集中，有120种犬类，如拉布拉多、贵宾、腊肠、萨摩耶、哈士奇、吉娃娃和约克夏等。

下载数据集

登录Kaggle后，可以点击图13.14.1中显示的竞争网页上的“数据”选项卡，然后点击“全部下载”按钮下载数据集。在../data中解压下载的文件后，将在以下路径中找到整个数据集：





• ../data/dog-breed-identification/train

• ../data/dog-breed-identification/train



上述结构与13.13节的CIFAR-10类似，其中文件夹train/和test/分别包含训练和测试狗图像，1abels.csv包含训练图像的标签。

同样，为了便于入门，我们提供完整数据集的小规模样本：train\_valid\_test\_tiny.zip。如果要在Kaggle比赛中使用完整的数据集，则需要将下面的demo变量更改为False。



Downloading ../data/kaggle\_dog\_tiny.zip from http://d2l-data.s3-accelerate.amazonaws.com/kaggle\_dog\_ →tiny.zip...

---

## 第 661 页

整理数据集

我们可以像13.13节中所做的那样整理数据集，即从原始训练集中拆分验证集，然后将图像移动到按标签分组的子文件夹中。

下面的reorg\_dog\_data函数读取训练数据标签、拆分验证集并整理训练集。



13.14.2 图像增广

回想一下，这个狗品种数据集是ImageNet数据集的子集，其图像大于13.13节中CIFAR-10数据集的图像。下面我们看一下如何在相对较大的图像上使用图像增广。



测试时，我们只使用确定性的图像预处理操作。



(continues on next page)

---

## 第 662 页

(continued from previous page)

13.14.3 读取数据集

与13.13节一样，我们可以读取整理后的含原始图像文件的数据集。



下面我们创建数据加载器实例的方式与13.13节相同。



13.14.4 微调预训练模型

同样，本次比赛的数据集是ImageNet数据集的子集。因此，我们可以使用13.2节中讨论的方法在完整ImageNet数据集上选择预训练的模型，然后使用该模型提取图像特征，以便将其输入到定制的小规模输出网络中。深度学习框架的高级API提供了在ImageNet数据集上预训练的各种模型。在这里，我们选择预训练的ResNet-34模型，我们只需重复使用此模型的输出层（即提取的特征）的输入。然后，我们可以用一个可以训练的小型自定义输出网络替换原始输出层，例如堆叠两个完全连接的图层。与13.

然后，我们可以用一个可以训练的小型自定义输出网络替换原始输出层，例如堆叠两个完全连接的图层。与13.2节中的实验不同，以下内容不重新训练用于特征提取的预训练模型，这节省了梯度下降的时间和内存空间。

回想一下，我们使用三个RGB通道的均值和标准差来对完整的ImageNet数据集进行图像标准化。事实上，这也符合ImageNet上预训练模型的标准化操作。

---

## 第 663 页

在计算损失之前，我们首先获取预训练模型的输出层的输入，即提取的特征。然后我们使用此特征作为我们小型自定义输出网络的输入来计算损失。



13.14.5 定义训练函数

我们将根据模型在验证集上的表现选择模型并调整超参数。模型训练函数train只迭代小型自定义输出网络的参数。



(continues on next page)

13.14.实战Kaggle比赛：狗的品种识别(ImageNet Dogs)

---

## 第 664 页

(continued from previous page)



13.14.6 训练和验证模型

现在我们可以训练和验证模型了，以下超参数都是可调的。例如，我们可以增加迭代轮数。另外，由于1r\_period和1r\_decay分别设置为2和0.9，因此优化算法的学习速率将在每2个迭代后乘以0.9。

---

## 第 665 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 13.14.7 对测试集分类并在Kaggle提交结果

[图像描述] part04_756cf0fd2b408ba23abab440dfac48d10291b1fd332f77d36b4827c6a8562b66.jpg

A line plot titled only by its axis/legend, showing model loss over training epochs. The x-axis is labeled **“epoch”** with ticks at 2, 4, 6, 8, and 10. The y-axis has visible ticks 2, 3, 4, and 5, with no axis label. The legend shows **“train loss”** as a solid blue line and **“valid loss”** as a dashed magenta/purple line. Both curves decrease from about the 4–5 range near epoch 1. The training-loss curve is jagged, with plateaus and sharp drops, while the validation-loss curve declines more smoothly. After roughly epoch 6, training loss falls below validation loss; validation loss flattens near 1.6, while training loss ends slightly lower near 1.3–1.4. The plot includes a light grid. Technically, it illustrates training/validation loss curves for monitoring convergence and possible overfitting/generalization gap.

13.14.7 对测试集分类并在Kaggle提交结果

与13.13节中的最后一步类似，最终所有标记的数据（包括验证集）都用于训练模型和对测试集进行分类。我们将使用训练好的自定义输出网络进行分类。

---

## 第 666 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 647 上面的代码将生成一个submission.csv文件，以4.10节中描述的方式提在Kaggle上提交。

[图像描述] part04_69dce6a60dedc43e9342c640f42893fb507e50df55279f5c4ae9b0828f26d15f.jpg

Line chart titled by its legend “train loss,” showing training loss over training epochs. The horizontal axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the vertical axis has ticks 1, 2, 3, 4, and 5 but no visible axis label. A single blue line, labeled “train loss” in the upper-right legend, starts near 4.7 at epoch 1 and generally declines to about 1.2 by epoch 10. The decrease is steep through roughly epoch 4, then becomes gradual, with small fluctuations and brief upward bumps around epochs 7 and 10. Light gray gridlines are present. Educational/technical meaning: the plot illustrates model optimization during training—training loss decreases over successive epochs, suggesting the model is learning, while the later flattening indicates diminishing improvements.

上面的代码将生成一个submission.csv文件，以4.10节中描述的方式提在Kaggle上提交。

小结

•ImageNet数据集中的图像比CIFAR-10图像尺寸大，我们可能会修改不同数据集上任务的图像增广操作。

·要对ImageNet数据集的子集进行分类，我们可以利用完整ImageNet数据集上的预训练模型来提取特征并仅训练小型自定义输出网络，这将减少计算时间和节省内存空间。

练习

1. 试试使用完整Kaggle比赛数据集，增加batch\_size（批量大小）和num\_epochs（迭代轮数)，或者设计其它超参数为 $\lfloor r \ = \ 0 . 0 1$ $1 \mathsf { r \_ p e r i o d } = 1 \mathsf { \theta }$ ，和 $\mathtt { \Gamma } _ { - } \mathtt { d e c a y } = \theta$ .1时，能取得什么结果?

2.

2. 如果使用更深的预训练模型，会得到更好的结果吗？如何调整超参数？能进一步改善结果吗？Discussions185

185 https://discuss.d21.ai/t/2833

---

## 第 667 页

自然语言处理：预训练

人与人之间需要交流。出于人类这种基本需要，每天都有大量的书面文本产生。比如，社交媒体、聊天应用、电子邮件、产品评论、新闻文章、研究论文和书籍中的丰富文本，使计算机能够理解它们以提供帮助或基于人类语言做出决策变得至关重要。

自然语言处理是指研究使用自然语言的计算机和人类之间的交互。在实践中，使用自然语言处理技术来处理和分析文本数据是非常常见的，例如8.3节的语言模型和9.5节的机器翻译模型。

要理解文本，我们可以从学习它的表示开始。

3节的语言模型和9.5节的机器翻译模型。

要理解文本，我们可以从学习它的表示开始。利用来自大型语料库的现有文本序列，自监督学习（selfsupervisedlearning）已被广泛用于预训练文本表示，例如通过使用周围文本的其它部分来预测文本的隐藏部分。通过这种方式，模型可以通过有监督地从海量文本数据中学习，而不需要昂贵的标签标注！

本章我们将看到：当将每个单词或子词视为单个词元时，可以在大型语料库上使用word2vec、GloVe或子词嵌入模型预先训练每个词元的词元。经过预训练后，每个词元的表示可以是一个向量。但是，无论上下文是什么，它都保持不变。

经过预训练后，每个词元的表示可以是一个向量。但是，无论上下文是什么，它都保持不变。例如，“bank”（可以译作银行或者河岸）的向量表示在“go to the bank to depositsome money”（去银行存点钱）和“go to the bank to sit down”（去河岸坐下来）中是相同的。因此，许多较新的预训练模型使相同词元的表示适应于不同的上下文，其中包括基于Transformer编码器的更深的自监督模型BERT。在本章中，我们将重点讨论如何预训练文本的这种表示，如图14.1中所强调的那样。

---

## 第 668 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { \mathbf { x } ^ { \top } \mathbf { y } } { \left\| \mathbf { x } \right\| \left\| \mathbf { y } \right\| } } \in [ - 1 , 1 ] .\tag{14.1.1}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.1：预训练好的文本表示可以放入各种深度学习架构，应用于不同自然语言处理任务（本章主要研究上游文本的预训练)
Context: 649 图14.1显示了预训练好的文本表示可以放入各种深度学习架构，应用于不同自然语言处理任务。我们将在15节中介绍它们。

图14.1：预训练好的文本表示可以放入各种深度学习架构，应用于不同自然语言处理任务（本章主要研究上游文本的预训练)

图14.1显示了预训练好的文本表示可以放入各种深度学习架构，应用于不同自然语言处理任务。我们将在15节中介绍它们。

14.1 词嵌入（word2vec)

自然语言是用来表达人脑思维的复杂系统。在这个系统中，词是意义的基本单元。顾名思义，词向量是用于表示单词意义的向量，并且还可以被认为是单词的特征向量或表示。将单词映射到实向量的技术称为词嵌入。近年来，词嵌入逐渐成为自然语言处理的基础知识。

14.1.

近年来，词嵌入逐渐成为自然语言处理的基础知识。

14.1.1 为何独热向量是一个糟糕的选择

在8.5节中，我们使用独热向量来表示词（字符就是单词)。假设词典中不同词的数量（词典大小）为N，每个词对应一个从0到N-1的不同整数（索引)。为了得到索引为i的任意词的独热向量表示，我们创建了一个全为0的长度为N的向量，并将位置i的元素设置为1。这样，每个词都被表示为一个长度为N的向量，可以直接由神经网络使用。

虽然独热向量很容易构建，但它们通常不是一个好的选择。一个主要原因是独热向量不能准确表达不同词之间的相似度，比如我们经常使用的“余弦相似度”。

一个主要原因是独热向量不能准确表达不同词之间的相似度，比如我们经常使用的“余弦相似度”。对于向量 $ { \mathbf { k } } ,  { \mathbf { y } } \in \mathbb { R } ^ { d }$ ，它们的余弦相似度是它们之间角度的余弦：

$$
{ \frac { \mathbf { x } ^ { \top } \mathbf { y } } { \left\| \mathbf { x } \right\| \left\| \mathbf { y } \right\| } } \in [ - 1 , 1 ] .\tag{14.1.1}
$$

由于任意两个不同词的独热向量之间的余弦相似度为0，所以独热向量不能编码词之间的相似性。

---

## 第 669 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\prod _ { \substack { t = 1 - m \le j \le m , j \neq 0 } } ^ { T } P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) ,\tag{14.1.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( { } ^ { n } \mathrm { t h e } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { m a n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { h i s } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { s o n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) .\tag{14.1.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.1.1:跳元模型考虑了在给定中心词的情况下生成周围上下文词的条件概率
Context: $$
P ( { } ^ { n } \mathrm { t h e } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { m a n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n }

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { o } \mid w _ { c } ) = \frac { \exp ( \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } ) } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } ,\tag{14.1.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( " t \mathrm { h e " , " m a n " , " h i s " , " s o n " | " l o v e s " ) . }\tag{14.1.2}
$$

P ( { } ^ { n } \mathrm { m a n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { h i s } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { s o n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) .\tag{14.1.3}
$$ 在跳元模型中，每个词都有两个d维向量表示，用于计算条件概率。

s } ^ { n } ) .\tag{14.1.3}
$$ 在跳元模型中，每个词都有两个d维向量表示，用于计算条件概率。更具体地说，对于词典中索引为i的任何词，分别用 $\mathbf { v } _ { i } \in \mathbb { R } ^ { d } \mathcal {

14.1.2 自监督的word2vec

word2vec186工具是为了解决上述问题而提出的。它将每个词映射到一个固定长度的向量，这些向量能更好地表达不同词之间的相似性和类比关系。word2vec工具包含两个模型，即跳元模型（skip-gram）(Mikolov etal.,2013)和连续词袋(CBOW）(Mikolov et al.,2013)。对于在语义上有意义的表示，它们的训练依赖于条件概率，条件概率可以被看作使用语料库中一些词来预测另一些单词。由于是不带标签的数据，因此跳元模型和连续词袋都是自监督模型。

下面，我们将介绍这两种模式及其训练方法。

14.1.

下面，我们将介绍这两种模式及其训练方法。

14.1.3 跳元模型（Skip-Gram)

跳元模型假设一个词可以用来在文本序列中生成其周围的单词。以文本序列“the”“man”“1oves”“his”“son”为例。假设中心词选择“1oves”，并将上下文窗口设置为2，如图图14.1.1所示，给定中心词“1oves”，跳元模型考虑生成上下文词“the”“man”“him”“son”的条件概率：

$$
P ( " t \mathrm { h e " , " m a n " , " h i s " , " s o n " | " l o v e s " ) . }\tag{14.1.2}
$$

假设上下文词是在给定中心词的情况下独立生成的(即条件独立性）。

}\tag{14.1.2}
$$

假设上下文词是在给定中心词的情况下独立生成的(即条件独立性）。在这种情况下，上述条件概率可以重写为：

$$
P ( { } ^ { n } \mathrm { t h e } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { m a n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { h i s } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) \cdot P ( { } ^ { n } \mathrm { s o n } ^ { n } \mid ^ { n } \mathrm { l o v e s } ^ { n } ) .\tag{14.1.3}
$$

图14.1.

\tag{14.1.3}
$$

图14.1.1:跳元模型考虑了在给定中心词的情况下生成周围上下文词的条件概率

在跳元模型中，每个词都有两个d维向量表示，用于计算条件概率。更具体地说，对于词典中索引为i的任何词，分别用 $\mathbf { v } _ { i } \in \mathbb { R } ^ { d } \mathcal { \hat { \mathsf { H } } } \mathbf { \mathbf { u } } _ { i } \in \mathbb { R } ^ { d }$ 表示其用作中心词和上下文词时的两个向量。

给定中心词 $w _ { c }$ (词典中的索引c)，生成任何上下文词 $w _ { o }$ （词典中的索引o）的条件概率可以通过对向量点积的softmax操作来建模：

$$
P ( w _ { o } \mid w _ { c } ) = \frac { \exp ( \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } ) } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } ,\tag{14.1.4}
$$

其中词表索引集 $\mathcal { V } = \{ 0 , 1 , \ldots , | \mathcal { V } | - 1 \}$ 。给定长度为T的文本序列，其中时间步t处的词表示为 $w ^ { ( t ) } ,$ 。假设上下文词是在给定任何中心词的情况下独立生成的。

$ 。假设上下文词是在给定任何中心词的情况下独立生成的。对于上下文窗口 $m$ ，跳元模型的似然函数是在给定任何中心词的情况下生成所有上下文词的概率：

$$
\prod _ { \substack { t = 1 - m \le j \le m , j \neq 0 } } ^ { T } P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) ,\tag{14.1.5}
$$

186 https://code.google.com/archive/p/word2vec/

---

## 第 670 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \sum _ { t = 1 } ^ { T } \sum _ { \substack { - m \leq j \leq m , j \neq 0 } } \log P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) .\tag{14.1.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( " \mathrm { l o v e s " } \mid " \mathrm { t h e " } , " \mathrm { m a n " } , " \mathrm { h i s " } , " \mathrm { s o n " } ) .\tag{14.1.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\log P ( w _ { o } \mid w _ { c } ) = \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } - \log \left( \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) \right) .\tag{14.1.7}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \frac { \partial \log P ( w _ { o } \mid w _ { c } ) } { \partial \mathbf { v } _ { c } } = \mathbf { u } _ { o } - \frac { \sum _ { j \in \mathcal { V } } \exp ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { c } ) \mathbf { u } _ { j } } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } } \\ & { \qquad = \mathbf { u } _ { o } - \displaystyle \sum _ { j \in \mathcal { V } } \left( \frac { \exp ( \mathbf { u } _ {

其中可以省略小于1或大于T的任何时间步。

训练

跳元模型参数是词表中每个词的中心词向量和上下文词向量。在训练中，我们通过最大化似然函数（即极大似然估计）来学习模型参数。这相当于最小化以下损失函数：

$$
- \sum _ { t = 1 } ^ { T } \sum _ { \substack { - m \leq j \leq m , j \neq 0 } } \log P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) .\tag{14.1.6}
$$

当使用随机梯度下降来最小化损失时，在每次迭代中可以随机抽样一个较短的子序列来计算该子序列的（随机）梯度，以更新模型参数。为了计算该（随机）梯度，我们需要获得对数条件概率关于中心词向量和上下文词向量的梯度。

为了计算该（随机）梯度，我们需要获得对数条件概率关于中心词向量和上下文词向量的梯度。通常，根据(14.1.4)，涉及中心词 $\rvert w _ { c }$ 和上下文词 $w _ { o }$ 的对数条件概率为：

$$
\log P ( w _ { o } \mid w _ { c } ) = \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } - \log \left( \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) \right) .\tag{14.1.7}
$$

通过微分，我们可以获得其相对于中心词向量 $\mathbf { \nabla } \mathbf { v } _ { c }$ 的梯度为

$$
\begin{array} { r l } & { \frac { \partial \log P ( w _ { o } \mid w _ { c } ) } { \partial \mathbf { v } _

{ r l } & { \frac { \partial \log P ( w _ { o } \mid w _ { c } ) } { \partial \mathbf { v } _ { c } } = \mathbf { u } _ { o } - \frac { \sum _ { j \in \mathcal { V } } \exp ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { c } ) \mathbf { u } _ { j } } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } } \\
 & { \qquad = \mathbf { u } _ { o } - \displaystyle \sum _ { j \in \mathcal { V } } \left( \frac { \exp ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { c } ) } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } \right) \mathbf { u } _ { j } } \\
 & { \qquad = \mathbf { u

{ u } _ { i } ^ { \top } \mathbf { v } _ { c } ) } \right) \mathbf { u } _ { j } } \\
 & { \qquad = \mathbf { u } _ { o } - \displaystyle \sum _ { j \in \mathcal { V } } P ( w _ { j } \mid w _ { c } ) \mathbf { u } _ { j } . } \end{array}\tag{14.1.8}
$$

注意，(14.1.8)中的计算需要词典中以 $w _ { c }$ 为中心词的所有词的条件概率 $\bar { \boldsymbol { \Sigma } } _ { \circ }$ 其他词向量的梯度可以以相同的方式获得。

对词典中索引为i的词进行训练后，得到 $\mathbf { v } _ { i }$ （作为中心词）和 $\lvert \mathbf { u } _ { i }$ （作为上下文词）两个词向量。在自然语言处理应用中，跳元模型的中心词向量通常用作词表示。

在自然语言处理应用中，跳元模型的中心词向量通常用作词表示。

14.1.4 连续词袋（CBOW)模型

连续词袋（CBOW）模型类似于跳元模型。与跳元模型的主要区别在于，连续词袋模型假设中心词是基于其在文本序列中的周围上下文词生成的。例如，在文本序列“the”“man”“loves”“his”“son”中，在“loves”为中心词且上下文窗口为2的情况下，连续词袋模型考虑基于上下文词“the”“man”“him”“son”（如图14.1.2所示）生成中心词“1oves”的条件概率，即：

$$
P ( " \mathrm { l o v e s " } \mid " \mathrm { t h e " } , " \mathrm { m a n " } , " \mathrm { h i s " } , " \mathrm { s o n " } ) .\tag{14.1.

" \mathrm { m a n " } , " \mathrm { h i s " } , " \mathrm { s o n " } ) .\tag{14.1.9}
$$

---

## 第 671 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \sum _ { t = 1 } ^ { T } \log P ( w ^ { ( t ) } \mid w ^ { ( t - m ) } , \ldots , w ^ { ( t - 1 ) } , w ^ { ( t + 1 ) } , \ldots , w ^ { ( t + m ) } ) .\tag{14.1.13}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.1.2:连续词袋模型考虑了给定周围上下文词生成中心词条件概率
Context: 14. 自然语言处理：预训练 由于连续词袋模型中存在多个上下文词，因此在计算条件概率时对这些上下文词向量进行平均。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\log P ( w _ { c } \mid \mathcal { W } _ { o } ) = \mathbf { u } _ { c } ^ { \top } \bar { \mathbf { v } } _ { o } - \log \left( \sum _ { i \in \mathcal { V } } \exp \left( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } \right) \right) .\tag{14.1.14}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\prod _ { t = 1 } ^ { T } P ( w ^ { ( t ) } \mid w ^ { ( t - m ) } , \ldots , w ^ { ( t - 1 ) } , w ^ { ( t + 1 ) } , \ldots , w ^ { ( t + m ) } ) .\tag{14.1.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { c } \mid \mathcal { W } _ { o } ) = \frac { \exp \left( \mathbf { u } _ { c } ^ { \top } \bar { \mathbf { v } } _ { o } \right) } { \sum _ { i \in \mathcal { V } } \exp \left( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } \right) } .\tag{14.1.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { c } \mid w _ { o _ { 1 } } , . . . , w _ { o _ { 2 m } } ) = \frac { \exp ( \frac { 1 } { 2 m } \mathbf { u } _ { c } ^ { \top } ( \mathbf { v } _ { o _ { 1 } } + . . .

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac { \partial \log P ( w _ { c } \mid \mathcal { W } _ { o } ) } { \partial \mathbf { v } _ { o _ { i } } } = \frac { 1 } { 2 m } \left( \mathbf { u } _ { c } - \sum _ { j \in \mathcal { V } } \frac { \exp ( \mathbf { u } _ { j } ^ { \top } \bar { \mathbf { v } } _ { o } ) \mathbf { u } _ { j } } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } ) } \right) = \frac { 1 } { 2 m } \left( \mathbf { u } _ { c } - \sum _ { j \in \mathcal {

具体地说，对于字典中索引i的任意词，分别用 $\mathbf { v } _ { i } \in \mathbb { R } ^ { d }$ 和 $\mathbf { l u } _ { i } \in \mathbb { R } ^ { d }$ 表示用作上下文词和中心词的两个向量（符号与跳元模型中相反）。给定上下文词 $w _ { o 1 } , \ldots , w _ { o _ { 2 m } }$ (在词表中索引是 $\cdot o _ { 1 } , \ldots ,

. . , + \mathbf { v } _ { o _ { 2 m } } ) ) } { \sum _ { i \in \mathcal { V } } \exp ( \frac { 1 } { 2 m } \mathbf { u } _ { i } ^ { \top } ( \mathbf { v } _ { o _ { 1 } } + . . . , + \mathbf { v } _ { o _ { 2 m } } ) ) } .\tag{14.1.10}
$$

\ldots , w _ { o _ { 2 m } }$ (在词表中索引是 $\cdot o _ { 1 } , \ldots , o _ { 2 m } )$ 生成任意中心词 $w _ { c }$ (在词表中索引是c）的条件概率可以由以下公式建模：

图14.1.2:连续词袋模型考虑了给定周围上下文词生成中心词条件概率

由于连续词袋模型中存在多个上下文词，因此在计算条件概率时对这些上下文词向量进行平均。具体地说，对于字典中索引i的任意词，分别用 $\mathbf { v } _ { i } \in \mathbb { R } ^ { d }$ 和 $\mathbf { l u } _ { i } \in \mathbb { R } ^ { d }$ 表示用作上下文词和中心词的两个向量（符号与跳元模型中相反）。给定上下文词 $w _ { o 1 } , \ldots , w _ { o _ { 2 m } }$ (在词表中索引是 $\cdot o _ { 1 } , \ldots ,

\ldots , w _ { o _ { 2 m } }$ (在词表中索引是 $\cdot o _ { 1 } , \ldots , o _ { 2 m } )$ 生成任意中心词 $w _ { c }$ (在词表中索引是c）的条件概率可以由以下公式建模：

$$
P ( w _ { c } \mid w _ { o _ { 1 } } , . . . , w _ { o _ { 2 m } } ) = \frac { \exp ( \frac { 1 } { 2 m } \mathbf { u } _ { c } ^ { \top } ( \mathbf { v } _ { o _ { 1 } } + . . . , + \mathbf { v } _ { o _ { 2 m } } ) ) } { \sum _ { i \in \mathcal { V } } \exp ( \frac { 1 } { 2 m } \mathbf { u } _ { i } ^ { \top } ( \mathbf { v } _ { o _ { 1 } } + . . . , + \mathbf { v } _ { o _ { 2 m } } ) ) } .\tag{14.1.

. . , + \mathbf { v } _ { o _ { 2 m } } ) ) } .\tag{14.1.10}
$$

为了简洁起见，我们设为 $\mathcal { W } _ { o } = \{ w _ { o _ { 1 } } , \dots , w _ { o _ { 2 m } } \}$ 和 $\bar { \mathbf { v } } _ { o } = \left( \mathbf { v } _ { o _ { 1 } } + \ldots , + \mathbf { v } _ { o _ { 2 m } } \right) / ( 2 m )$ 。那么(14.1.10)可以简化为：

$$
P ( w _ { c } \mid \mathcal { W } _ { o } ) = \frac { \exp \left( \mathbf { u } _ { c } ^ { \top } \bar { \mathbf { v } } _ { o } \right) } { \sum _ { i \in \mathcal { V } } \exp \left( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } \right) } .\tag{14.1.

\tag{14.1.11}
$$

给定长度为T的文本序列，其中时间步t处的词表示为 $w ^ { ( t ) } \mathrm { _ c }$ 对于上下文窗口m，连续词袋模型的似然函数是在给定其上下文词的情况下生成所有中心词的概率：

$$
\prod _ { t = 1 } ^ { T } P ( w ^ { ( t ) } \mid w ^ { ( t - m ) } , \ldots , w ^ { ( t - 1 ) } , w ^ { ( t + 1 ) } , \ldots , w ^ { ( t + m ) } ) .\tag{14.1.12}
$$

训练

训练连续词袋模型与训练跳元模型几乎是一样的。连续词袋模型的最大似然估计等价于最小化以下损失函数：

$$
- \sum _ { t = 1 } ^ { T } \log P ( w ^ { ( t ) } \mid w ^ { ( t - m ) } , \ldots ,

\ldots , w ^ { ( t - 1 ) } , w ^ { ( t + 1 ) } , \ldots , w ^ { ( t + m ) } ) .\tag{14.1.13}
$$

请注意，

$$
\log P ( w _ { c } \mid \mathcal { W } _ { o } ) = \mathbf { u } _ { c } ^ { \top } \bar { \mathbf { v } } _ { o } - \log \left( \sum _ { i \in \mathcal { V } } \exp \left( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } \right) \right) .\tag{14.1.14}
$$

通过微分，我们可以获得其关于任意上下文词向量 $\mathbf { v } _ { o _ { i } } ( i = 1 , \dots ,

\dots , 2 m )$ 的梯度，如下：

$$
\frac { \partial \log P ( w _ { c } \mid \mathcal { W } _ { o } ) } { \partial \mathbf { v } _ { o _ { i } } } = \frac { 1 } { 2 m } \left( \mathbf { u } _ { c } - \sum _ { j \in \mathcal { V } } \frac { \exp ( \mathbf { u } _ { j } ^ { \top } \bar { \mathbf { v } } _ { o } ) \mathbf { u } _ { j } } { \sum _ { i \in \mathcal { V } } \exp ( \mathbf { u } _ { i } ^ { \top } \bar { \mathbf { v } } _ { o } ) } \right) = \frac { 1 } { 2 m } \left( \mathbf { u } _ { c } - \sum _ { j \in \mathcal { V } } P ( w _ { j } \mid \mathcal { W } _ { o } ) \mathbf { u } _ { j } \right) .\tag{14.1.

\tag{14.1.15}
$$

其他词向量的梯度可以以相同的方式获得。与跳元模型不同，连续词袋模型通常使用上下文词向量作为词表示。

---

## 第 672 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sigma ( x ) = \frac { 1 } { 1 + \exp ( - x ) } .\tag{14.2.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { P ( D = 1 \mid w _ { c } , w _ { o } ) = \sigma ( \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } ) , } \end{array}\tag{14.2.1}
$$

小结

·词向量是用于表示单词意义的向量，也可以看作词的特征向量。将词映射到实向量的技术称为词嵌入。

• word2vec工具包含跳元模型和连续词袋模型。

·跳元模型假设一个单词可用于在文本序列中，生成其周围的单词；而连续词袋模型假设基于上下文词来生成中心单词。

练习

1. 计算每个梯度的计算复杂度是多少？如果词表很大，会有什么问题呢？

2. 英语中的一些固定短语由多个单词组成，例如“new york”。如何训练它们的词向量？提示:查看word2vec论文的第四节 (Mikolov et al., 2013)。

3. 让我们以跳元模型为例来思考word2vec设计。

让我们以跳元模型为例来思考word2vec设计。跳元模型中两个词向量的点积与余弦相似度之间有什么关系？对于语义相似的一对词，为什么它们的词向量（由跳元模型训练）的余弦相似度可能很高?Discussions187

14.2 近似训练

回想一下我们在14.1节中的讨论。跳元模型的主要思想是使用softmax运算来计算基于给定的中心词 $w _ { c }$ 生成上下文字 $w _ { o }$ 的条件概率(如(14.1.4))，对应的对数损失在(14.1.7)给出。

由于softmax操作的性质，上下文词可以是词表ν中的任意项，(14.1.7)包含与整个词表大小一样多的项的求和。因此，(14.1.8)中跳元模型的梯度计算和(14.1.

7)包含与整个词表大小一样多的项的求和。因此，(14.1.8)中跳元模型的梯度计算和(14.1.15)中的连续词袋模型的梯度计算都包含求和。不幸的是，在一个词典上（通常有几十万或数百万个单词）求和的梯度的计算成本是巨大的！

为了降低上述计算复杂度，本节将介绍两种近似训练方法：负采样和分层softmax。由于跳元模型和连续词袋模型的相似性，我们将以跳元模型为例来描述这两种近似训练方法。

14.2.1 负采样

负采样修改了原目标函数。

14.2.1 负采样

负采样修改了原目标函数。给定中心词 $w _ { c }$ 的上下文窗口，任意上下文词 $w _ { o }$ 来自该上下文窗口的被认为是由下式建模概率的事件：

$$
\begin{array} { r } { P ( D = 1 \mid w _ { c } , w _ { o } ) = \sigma ( \mathbf { u } _ { o } ^ { \top } \mathbf { v } _ { c } ) , } \end{array}\tag{14.2.1}
$$

其中 $^ { \mathfrak { r } _ { \sigma } }$ 使用了sigmoid激活函数的定义：

$$
\sigma ( x ) = \frac { 1 } { 1 + \exp ( - x ) } .\tag{14.2.2}
$$

187https://discuss.d21.ai/t/5744

---

## 第 673 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle - \log P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) = - \log P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) - \sum _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } \log P ( D = 0 \mid w ^ { ( t ) } ,

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\prod _ { \substack { t = 1 - m \le j \le m , j \neq 0 } } ^ { T } P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) ,\tag{14.2.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\prod _ { t = 1 } ^ { T } \prod _ { - m \leq j \leq m , \ j \neq 0 } P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) .\tag{14.2.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) = P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) \prod _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } P ( D = 0 \mid w ^ { ( t ) } , w _ { k } ) .\tag{14.2.5}
$$

w _ { k } \sim P ( w ) } ^ { K } \log P ( D = 0 \mid w ^ { ( t ) } , w _ { k } ) } } \\ { { \displaystyle \phantom { \sum } \phantom { \sum } \qquad = - \log \sigma \left( \mathbf { u } _ { i _ { t + j } } ^ { \top } \mathbf { v } _ { i _ { t } } \right) - \sum _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } \log \left( 1 - \sigma

让我们从最大化文本序列中所有这些事件的联合概率开始训练词嵌入。具体而言，给定长度为T的文本序列，以 $w ^ { ( t ) }$ 表示时间步t的词，并使上下文窗口为 $m _ { \mathrm { : } }$ ，考虑最大化联合概率：

$$
\prod _ { t = 1 } ^ { T } \prod _ { - m \leq j \leq m , \ j \neq 0 } P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) .\tag{14.2.3}
$$

然而，(14.2.3)只考虑那些正样本的事件。仅当所有词向量都等于无穷大时，(14.2.3)中的联合概率才最大化为1。当然，这样的结果毫无意义。为了使目标函数更有意义，负采样添加从预定义分布中采样的负样本。

当然，这样的结果毫无意义。为了使目标函数更有意义，负采样添加从预定义分布中采样的负样本。

用S表示上下文词 $w _ { o }$ 来自中心词 $w _ { c }$ 的上下文窗口的事件。对于这个涉及 $w _ { o }$ 的事件，从预定义分布 $P ( w )$ 中采样 $K \cdot$ 个不是来自这个上下文窗口噪声词。用 $N _ { k }$ 表示噪声词 $w _ { k } \ \left( k = 1 , \ldots , K \right)$ 不是来自 $w _ { c }$ 的上下文窗口的事件。假设正例和负例S， $N _ { 1 } , \ldots , N _ { K }$ 的这些事件是相互独立的。负采样将(14.2.

\ldots , N _ { K }$ 的这些事件是相互独立的。负采样将(14.2.3)中的联合概率(仅涉及正例)重写为

$$
\prod _ { \substack { t = 1 - m \le j \le m , j \neq 0 } } ^ { T } P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) ,\tag{14.2.4}
$$

通过事件S, $N _ { 1 } , \ldots , N _ { K }$ 近似条件概率：

$$
P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) = P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) \prod _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } P ( D = 0 \mid w ^ { ( t ) } , w _ { k } ) .\tag{14.2.

w _ { k } \sim P ( w ) } ^ { K } P ( D = 0 \mid w ^ { ( t ) } , w _ { k } ) .\tag{14.2.5}
$$

分别用 $i _ { t }$ 和 $\boldsymbol { { \mathrm { I } } h _ { k } }$ 表示词 $w ^ { ( t ) }$ 和噪声词 $w _ { k }$ 在文本序列的时间步t处的索引。(14.2.5)中关于条件概率的对数损失为：

$$
\begin{array} { l } { { \displaystyle - \log P ( w ^ { ( t + j ) } \mid w ^ { ( t ) } ) = - \log P ( D = 1 \mid w ^ { ( t ) } , w ^ { ( t + j ) } ) - \sum _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } \log P ( D = 0 \mid w ^ { ( t ) } ,

w _ { k } \sim P ( w ) } ^ { K } \log P ( D = 0 \mid w ^ { ( t ) } , w _ { k } ) } } \\
 { { \displaystyle \phantom { \sum } \phantom { \sum } \qquad = - \log \sigma \left( \mathbf { u } _ { i _ { t + j } } ^ { \top } \mathbf { v } _ { i _ { t } } \right) - \sum _ { k = 1 , w _ { k } \sim P ( w ) } ^ { K } \log \left( 1 - \sigma \left( \mathbf { u } _ { h _ { k } } ^ { \top } \mathbf { v } _ { i _ { t } } \right) \right) } } \\
 { { \displaystyle \phantom { \sum } \qquad = - \log \sigma \left( \mathbf { u } _ { i _ { t + j } } ^ { \top } \mathbf { v } _ { i _ { t } } \right) - \sum _ { k = 1 ,

w _ { k } \sim P ( w ) } ^ { K } \log \sigma \left( - \mathbf { u } _ { h _ { k } } ^ { \top } \mathbf { v } _ { i _ { t } } \right) . } } \end{array}\tag{14.2.6}
$$

我们可以看到，现在每个训练步的梯度计算成本与词表大小无关，而是线性依赖于 $K _ { \circ }$ 当将超参数K设置为较小的值时，在负采样的每个训练步处的梯度的计算成本较小。

14.2.2 层序Softmax

作为另一种近似训练方法，层序Softmax（hierarchical softmax）使用二叉树（图14.2.1中说明的数据结构），其中树的每个叶节点表示词表ν中的一个词。

---

## 第 674 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { 3 } \mid w _ { c } ) = \sigma ( \mathbf { u } _ { n ( w _ { 3 } , 1 ) } ^ { \top } \mathbf { v } _ { c } ) \cdot \sigma ( - \mathbf { u } _ { n ( w _ { 3 } , 2 ) } ^ { \top } \mathbf { v } _ { c } ) \cdot \sigma ( \mathbf { u } _ { n ( w _ { 3 } , 3 ) } ^ { \top } \mathbf { v } _ { c } ) .\tag{14.2.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { o } \mid w _ { c } ) = \prod _ { j = 1 } ^ { L ( w _ { o } ) - 1 } \sigma \left( \mathbb { I } n ( w _ { o } , j + 1 ) = \mathrm { l e f f C h i l d } ( n ( w _ { o } , j ) ) \mathbb { I } \cdot \mathbf { u } _ { n ( w _ { o } , j ) } ^ { \top } \mathbf { v } _ { c } \right) ,\tag{14.2.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sum _ { w \in \mathcal { V } } P ( w \mid w _ { c } ) = 1 .\tag{14.2.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.2.1:用于近似训练的分层softmax，其中树的每个叶节点表示词表中的一个词
Context: 655 用 $L ( w )$ 表示二叉树中表示字w的从根节点到叶节点的路径上的节点数（包括两端）。 $\Psi _ { } ^ { \prime \prime } ( w , j )$ 为该路径上的jth节点，其上下文字向量为 $\mathbf { u } _ { n ( w ,

$\Psi _ { } ^ { \prime \prime } ( w , j )$ 为该路径上的jth节点，其上下文字向量为 $\mathbf { u } _ { n ( w , j ) \circ }$ 例如，图14.2.1中的 $L ( w _ { 3 } ) = 4 _ { \circ }$ 分层softmax将(14.1.4)中的条件概率近似为

图14.2.1:用于近似训练的分层softmax，其中树的每个叶节点表示词表中的一个词

用 $L ( w )$ 表示二叉树中表示字w的从根节点到叶节点的路径上的节点数（包括两端）。 $\Psi _ { } ^ { \prime \prime } ( w , j )$ 为该路径上的jth节点，其上下文字向量为 $\mathbf { u } _ { n ( w , j ) \circ }$ 例如，图14.2.1中的 $L ( w _ { 3 } ) = 4 _ { \circ }$ 分层softmax将(14.1.4)中的条件概率近似为

$$
P ( w _ { o } \mid w _ { c } ) = \prod _ { j = 1 } ^ { L ( w _ { o } ) - 1 } \sigma \left( \mathbb { I } n ( w _ { o } , j + 1 ) = \mathrm { l e f f C h i l d } ( n ( w _ { o } ,

j + 1 ) = \mathrm { l e f f C h i l d } ( n ( w _ { o } , j ) ) \mathbb { I } \cdot \mathbf { u } _ { n ( w _ { o } , j ) } ^ { \top } \mathbf { v } _ { c } \right) ,\tag{14.2.7}
$$

其中函数σ在(14.2.2)中定义，leftChild(n)是节点n的左子节点：如果x为真， $[ [ x ] ] = 1 ;$ 否则 $[ [ x ] ] = - 1 _ { { \mathfrak { c } } }$

为 $\vec { \textbf { J } }$ 说明，让我们计算图14.2.1中给定词 $w _ { c }$ 生成词 $w _ { 3 }$ 的条件概率。这需要 $w _ { c }$ 的词向量 $\mathbf { \nabla } \cdot \mathbf { v } _ { c }$ 和从根到 $w _ { 3 }$ 的路径（图14.2.

2.1中加粗的路径）上的非叶节点向量之间的点积，该路径依次向左、向右和向左遍历：

$$
P ( w _ { 3 } \mid w _ { c } ) = \sigma ( \mathbf { u } _ { n ( w _ { 3 } , 1 ) } ^ { \top } \mathbf { v } _ { c } ) \cdot \sigma ( - \mathbf { u } _ { n ( w _ { 3 } , 2 ) } ^ { \top } \mathbf { v } _ { c } ) \cdot \sigma ( \mathbf { u } _ { n ( w _ { 3 } , 3 ) } ^ { \top } \mathbf { v } _ { c } ) .\tag{14.2.8}
$$

由 $\sigma ( x ) + \sigma ( - x ) = 1$ ，它认为基于任意词 $w _ { c }$ 生成词表V中所有词的条件概率总和为1：

$$
\sum _ { w \in \mathcal { V } } P ( w \mid w _ { c } ) = 1 .\tag{14.2.

\tag{14.2.9}
$$

幸运的是，由于二叉树结构， $L ( w _ { o } ) - 1$ 大约 $\ 5 0 ( \log _ { 2 } | \nu | )$ 是一个数量级。当词表大小ν很大时，与没有近似训练的相比，使用分层softmax的每个训练步的计算代价显著降低。

小结

·负采样通过考虑相互独立的事件来构造损失函数，这些事件同时涉及正例和负例。训练的计算量与每一步的噪声词数成线性关系。

· 分层softmax使用二叉树中从根节点到叶节点的路径构造损失函数。训练的计算成本取决于词表大小的对数。

---

## 第 675 页

练习

1. 如何在负采样中对噪声词进行采样?

2. 验证(14.2.9)是否有效。

3. 如何分别使用负采样和分层softmax训练连续词袋模型?



14.3 用于预训练词嵌入的数据集

现在我们已经了解了word2vec模型的技术细节和大致的训练方法，让我们来看看它们的实现。具体地说，我们将以14.1节的跳元模型和14.2节的负采样为例。本节从用于预训练词嵌入模型的数据集开始：数据的原始格式将被转换为可以在训练期间迭代的小批量。

14.3.1 读取数据集

我们在这里使用的数据集是PennTreeBank（PTB）189。该语料库取自“华尔街日报”的文章，分为训练集、验证集和测试集。在原始格式中，文本文件的每一行表示由空格分隔的一句话。在这里，我们将每个单词视为一个词元。





(continues on next page)

---

## 第 676 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( w _ { i } ) = \operatorname* { m a x } \left( 1 - \sqrt { \frac { t } { f ( w _ { i } ) } } , 0 \right) ,\tag{14.3.1}
$$

(continued from previous page)



Downloading ../data/ptb.zip from http://d2l-data.s3-accelerate.amazonaws.com/ptb.zip...



在读取训练集之后，我们为语料库构建了一个词表，其中出现次数少于10次的任何单词都将由“<unk>”词元替换。请注意，原始数据集还包含表示稀有（未知）单词的“<unk>”词元。





14.3.2 下采样

文本数据通常有“the”“a”和“in”等高频词：它们在非常大的语料库中甚至可能出现数十亿次。然而，这些词经常在上下文窗口中与许多不同的词共同出现，提供的有用信息很少。例如，考虑上下文窗口中的词“chip”：直观地说，它与低频单词“intel”的共现比与高频单词“a”的共现在训练中更有用。

此外，大量（高频)单词的训练速度很慢。因此，当训练词嵌入模型时，可以对高频单词进行下采样(Mikolov et al.,2013)。具体地说，数据集中的每个词ω,将有概率地被丢弃

$$
P ( w _ { i } ) = \operatorname* { m a x } \left( 1 - \sqrt { \frac { t } { f ( w _ { i } ) } } , 0 \right) ,\tag{14.3.1}
$$

其中f(wi)是wi的词数与数据集中的总词数的比率，常量t是超参数(在实验中为10-4)。我们可以看到，只有当相对比率f(wi)>t时，（高频）词wi才能被丢弃，且该词的相对比率越高，被丢弃的概率就越大。



(continues on next page)

---

## 第 677 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 对于单个词元，高频词“the”的采样率不到1/20。

[图像描述] part04_d67db8b461175486c59951b059c16e51d3a97da2f172e59af76510a3af1a7f68.jpg

A bar chart/histogram titled implicitly by axis labels compares two datasets by sentence length. The x-axis is labeled **“# tokens per sentence”** (ticks 0, 20, 40, 60, 80), and the y-axis is labeled **“count”** (ticks 0, 5000, 10000, 15000, 20000, 25000). The legend shows **“origin”** in blue and **“subsampled”** in orange; the orange bars have diagonal hatching.

The blue “origin” distribution spans roughly 0–55 tokens, peaking around 10–20 tokens and declining toward longer sentences. The orange “subsampled” distribution is concentrated at very short sentence lengths: the tallest orange bar is near 4 tokens at about 24,500 counts, another near 9 tokens is about 15,500, and counts fall sharply afterward. Technically, the chart shows that subsampling shifted the token-per-sentence distribution toward shorter sentences relative to the original data.

(continued from previous page)



下面的代码片段绘制了下采样前后每句话的词元数量的直方图。正如预期的那样，下采样通过删除高频词来显著缩短句子，这将使训练加速。





对于单个词元，高频词“the”的采样率不到1/20。





相比之下，低频词“join”则被完全保留。

---

## 第 678 页

在下采样之后，我们将词元映射到它们在语料库中的索引。





14.3.3 中心词和上下文词的提取

下面的get\_centers\_and\_contexts函数从corpus中提取所有中心词及其上下文词。它随机采样1到max\_window\_size之间的整数作为上下文窗口。对于任一中心词，与其距离不超过采样上下文窗口大小的词为其上下文词。



接下来，我们创建一个人工数据集，分别包含7个和3个单词的两个句子。设置最大上下文窗口大小为2，并打印所有中心词及其上下文词。



(continues on next page)

---

## 第 679 页

(continued from previous page)





在PTB数据集上进行训练时，我们将最大上下文窗口大小设置为5。下面提取数据集中的所有中心词及其上下文词。



'# “中心词-上下文词对”的数量：1499984'

14.3.4 负采样

我们使用负采样进行近似训练。为了根据预定义的分布对噪声词进行采样，我们定义以下RandomGenerator类，其中（可能未规范化的）采样分布通过变量sampling\_weights传递。



(continues on next page)

---

## 第 680 页

(continued from previous page)

例如， 我们可以在索引1、2和3中绘制10个随机变量X, 采样概率为P(X = 1) = 2/9, P(X = 2) = 3/9和P(X =3)=4/9，如下所示。





对于一对中心词和上下文词，我们随机抽取了k个（实验中为5个）噪声词。根据word2vec论文中的建议，将噪声词w的采样概率P(w)设置为其在字典中的相对频率，其幂为0.75 (Mikolov et al., 2013)。

---

## 第 681 页

14.3.5 小批量加载训练实例

在提取所有中心词及其上下文词和采样噪声词后，将它们转换成小批量的样本，在训练过程中可以迭代加载。

在小批量中，ith个样本包括中心词及其ni个上下文词和mi个噪声词。由于上下文窗口大小不同， $n _ { i } + m _ { i }$ 对于不同的i是不同的。因此，对于每个样本，我们在contexts\_negatives个变量中将其上下文词和噪声词连结起来，并填充零，直到连结长度达到maxi ni+mi(max\_len)。为了在计算损失时排除填充，我们定义了掩码变量masks。在masks中的元素和contexts\_negatives中的元素之间存在一一对应关系，其中masks中的0（否则为1）对应于contexts\_negatives中的填充。

为了区分正反例，我们在contexts\_negatives中通过一个1abels变量将上下文词与噪声词分开。类似于masks，在labels中的元素和contexts\_negatives中的元素之间也存在一一对应关系，其中labels中的1(否则为0)对应于contexts\_negatives中的上下文词的正例。

上述思想在下面的batchify函数中实现。其输入data是长度等于批量大小的列表，其中每个元素是由中心词center、其上下文词context和其噪声词negative组成的样本。此函数返回一个可以在训练期间加载用于计算的小批量，例如包括掩码变量。



让我们使用一个小批量的两个样本来测试此函数。

---

## 第 682 页

14.3.6 整合代码

最后，我们定义了读取PTB数据集并返回数据迭代器和词表的1oad\_data\_ptb函数。



(continues on next page)

---

## 第 683 页

(continued from previous page)



让我们打印数据迭代器的第一个小批量。





小结

·高频词在训练中可能不是那么有用。我们可以对他们进行下采样，以便在训练中加快速度。

·为了提高计算效率，我们以小批量方式加载样本。我们可以定义其他变量来区分填充标记和非填充标记，以及正例和负例。

练习

1. 如果不使用下采样，本节中代码的运行时间会发生什么变化?

2. RandomGenerator类缓存k个随机采样结果。将k设置为其他值，看看它如何影响数据加载速度。

3. 本节代码中的哪些其他超参数可能会影响数据加载速度？

---

## 第 684 页

14.4 预训练word2vec

我们继续实现14.1节中定义的跳元语法模型。然后，我们将在PTB数据集上使用负采样预训练word2vec。首先，让我们通过调用d21.1oad\_data\_ptb函数来获得该数据集的数据迭代器和词表，该函数在14.3节中进行了描述。



14.4.1 跳元模型

我们通过嵌入层和批量矩阵乘法实现了跳元模型。首先，让我们回顾一下嵌入层是如何工作的。

嵌入层

如9.7节中所述，嵌入层将词元的索引映射到其特征向量。该层的权重是一个矩阵，其行数等于字典大小(input\_dim)，列数等于每个标记的向量维数(output\_dim)。在词嵌入模型训练之后，这个权重就是我们所需要的。

嵌入层的输入是词元（词）的索引。对于任何词元索引i，其向量表示可以从嵌入层中的权重矩阵的第i行获得。由于向量维度（output\_dim）被设置为4，因此当小批量词元索引的形状为（2，3）时，嵌入层返回具有形状（2，3，4）的向量。

---

## 第 685 页

定义前向传播

在前向传播中，跳元语法模型的输入包括形状为（批量大小，1）的中心词索引center和形状为（批量大小，max\_len）的上下文与噪声词索引contexts\_and\_negatives，其中max\_len在14.3.5节中定义。这两个变量首先通过嵌入层从词元索引转换成向量，然后它们的批量矩阵相乘（在10.2.4节中描述）返回形状为（批量大小，1，max\_1en）的输出。输出中的每个元素是中心词向量和上下文或噪声词向量的点积。



让我们为一些样例输入打印此skip\_gram函数的输出形状。

让我们为一些样例输入打印此skip\_gram函数的输出形状。





14.4.2 训练

在训练带负采样的跳元模型之前，我们先定义它的损失函数。

二元交叉熵损失

根据14.2.1节中负采样损失函数的定义，我们将使用二元交叉熵损失。



(continues on next page)

---

## 第 686 页

(continued from previous page)

回想一下我们在14.3.5节中对掩码变量和标签变量的描述。下面计算给定变量的二进制交叉熵损失。





下面显示了如何使用二元交叉熵损失中的Sigmoid激活函数（以较低效率的方式）计算上述结果。我们可以将这两个输出视为两个规范化的损失，在非掩码预测上进行平均。



初始化模型参数

我们定义了两个嵌入层，将词表中的所有单词分别作为中心词和上下文词使用。字向量维度embed\_size被设置为100。



14. 自然语言处理：预训练

---

## 第 687 页

定义训练阶段代码

训练阶段代码实现定义如下。由于填充的存在，损失函数的计算与以前的训练函数略有不同。



现在，我们可以使用负采样来训练跳元模型。

---

## 第 688 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 669 14.4.3 应用词嵌入

[图像描述] part04_fb757b3594fb7b913fa263472ea7364c44be9c2856f569640a291e52c1840f1a.jpg

Line chart titled implicitly by axis labels: vertical axis “loss” (ticks 0.40, 0.45, 0.50, 0.55, 0.60) and horizontal axis “epoch” (ticks 1–5). A single blue curve decreases smoothly from about 0.48 at epoch 1 to about 0.41 at epoch 5, with light gray gridlines. No other text or legend is visible. Technically, it depicts a training loss curve over five epochs; the downward trend indicates improving model performance/lower loss as training progresses, though the plot alone does not show accuracy or validation metrics.

14.4.3 应用词嵌入

在训练word2vec模型之后，我们可以使用训练好模型中词向量的余弦相似度来从词表中找到与输入单词语义最相似的单词。





小结

· 我们可以使用嵌入层和二元交叉熵损失来训练带负采样的跳元模型。

· 词嵌入的应用包括基于词向量的余弦相似度为给定词找到语义相似的词。

---

## 第 689 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
q _ { i j } = \frac { \exp ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } ) } { \sum _ { k \in \mathcal { V } } \exp ( \mathbf { u } _ { k } ^ { \top } \mathbf { v } _ { i } ) } ,\tag{14.5.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \sum _ { i \in \mathcal { V } } x _ { i } \sum _ { j \in \mathcal { V } } p _ { i j } \log q _ { i j } .\tag{14.5.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- \sum _ { i \in \mathcal { V } } \sum _ { j \in \mathcal { V } } x _ { i j } \log { q _ { i j } } .\tag{14.5.2}
$$

练习

1. 使用训练好的模型，找出其他输入词在语义上相似的词。您能通过调优超参数来改进结果吗？

2. 当训练语料库很大时，在更新模型参数时，我们经常对当前小批量的中心词进行上下文词和噪声词的采样。换言之，同一中心词在不同的训练迭代轮数可以有不同的上下文词或噪声词。这种方法的好处是什么？尝试实现这种训练方法。

Discussions191

14.5 全局向量的词嵌入（GloVe)

上下文窗口内的词共现可以携带丰富的语义信息。例如，在一个大型语料库中，“固体”比“气体”更有可能与“冰”共现，但“气体”一词与“蒸汽”的共现频率可能比与“冰”的共现频率更高。

此外，可以预先计算此类共现的全局语料库统计数据：这可以提高训练效率。为了利用整个语料库中的统计信息进行词嵌入，让我们首先回顾14.1.3节中的跳元模型，但是使用全局语料库统计（如共现计数）来解释它。

14.5.1 带全局语料统计的跳元模型

用 $q _ { i j }$ 表示词 $w _ { j }$ 的条件概率 $P ( w _ { j } \mid w _ { i } )$ ，在跳元模型中给定词 $w _ { i }$ ，我们有：

$$
q _ { i j } = \frac { \exp ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } ) } { \sum _ { k \in \mathcal { V } } \exp ( \mathbf { u } _ { k } ^ { \top } \mathbf { v } _ { i } ) } ,\tag{14.5.

\tag{14.5.1}
$$

其中，对于任意索引i，向量 $\mathbf { v } _ { i }$ 和 $\lvert \mathbf { u } _ { i }$ 分别表示词 $w _ { i }$ 作为中心词和上下文词，且 $\{ \mathcal { V } = \{ 0 , 1 , \ldots , | \mathcal { V } | - 1 \}$ 是词表的索引集。

考虑词 $w _ { i }$ 可能在语料库中出现多次。在整个语料库中，所有以 $w _ { i }$ 为中心词的上下文词形成一个词索引的多重集 $\mathcal { C } _ { i }$ ，该索引允许同一元素的多个实例。对于任何元素，其实例数称为其重数。

对于任何元素，其实例数称为其重数。举例说明，假设词 $w _ { i }$ 在语料库中出现两次，并且在两个上下文窗口中以 $w _ { i }$ 为其中心词的上下文词索引是 $\boldsymbol { k } , j , m$ ,k和k, $l , k , j _ { \circ }$ 因此，多重集 $\mathcal { C } _ { i } = \{ j , j , k , k , k , k , l , m \}$ ，其中元素 $; j , k , l ,$ m的重数分别为2、4、1、1。

现在，让我们将多重集 $\mathcal { C } _ { i }$ 中的元素的重数表示为 $x _ { i j \circ }$ 这是词 $w _ { j }$ （作为上下文词）和词 $w _ { i }$ （作为中心词）在整个语料库的同一上下文窗口中的全局共现计数。

使用这样的全局语料库统计，跳元模型的损失函数等价于：

$$
- \sum _ { i \in \mathcal { V } } \sum _ { j \in \mathcal { V } } x _ { i j } \log { q _ { i j } } .\tag{14.5.2}
$$

我们用 $x _ { i }$ 表示上下文窗口中的所有上下文词的数量，其中 $w _ { i }$ 作为它们的中心词出现，这相当于 $| \mathcal { C } _ { i } | _ { 0 } \overset { \cdot } { \underset { \ r { k } } {  } } p _ { i j }$ 为用于生成上下文词 $w _ { j }$ 的条件概率 $x _ { i j } / x _ { i }$ 。给定中心词 $w _ { i }$ ，(14.5.

给定中心词 $w _ { i }$ ，(14.5.2)可以重写为：

$$
- \sum _ { i \in \mathcal { V } } x _ { i } \sum _ { j \in \mathcal { V } } p _ { i j } \log q _ { i j } .\tag{14.5.3}
$$

在(14.5.3)中， $- \textstyle \sum _ { j \in \mathcal { V } } p _ { i j } \log q _ { i j }$ 计算全局语料统计的条件分布 $p _ { i j }$ 和模型预测的条件分布 $q _ { i j }$ 的交叉熵。如上所述，这一损失也按 $x _ { i }$ 加权。在(14.5.3)中最小化损失函数将使预测的条件分布接近全局语料库统计中的条件分布。

191https://discuss.d21.ai/t/5740

---

## 第 690 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表14.5.1: label:tab\_glove
Context: 大型语料库中的词-词共现概率及其比值（根据(Pennington et al.,

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sum _ { i \in \mathcal { V } } \sum _ { j \in \mathcal { V } } h ( x _ { i j } ) \left( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } + b _ { i } + c _ { j } - \log x _ { i j } \right) ^ { 2 } .\tag{14.5.4}
$$

5.1: label:tab\_glove
Context: 大型语料库中的词-词共现概率及其比值（根据(Pennington et al.,2014)中的表1改编) 从tab\_glove中，我们可以观察到以下几点：
Structured table: <table><tr><td rowspan=1 colspan=1> $w _ { k } \mathrm { = }$ </td>
<td rowspan=1 colspan=1>solid</td>
<td rowspan=1 colspan=1> ${ \tt g a s }$ </td>
<td rowspan=1 colspan=1>water</td>
<td rowspan=1 colspan=1>fashion</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 1 } = P ( w _ { k } \mid \mathsf { i c e } )$ </td>
<td rowspan=1 colspan=1>0.

00019</td>
<td rowspan=1 colspan=1>0.000066</td>
<td rowspan=1 colspan=1>0.003</td>
<td rowspan=1 colspan=1>0.000017</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 2 } = P ( w _ { k } \mid \mathsf { s t e a m } )$ </td>
<td rowspan=1 colspan=1>0.000022</td>
<td rowspan=1 colspan=1>0.00078</td>
<td rowspan=1 colspan=1>0.0022</td>
<td rowspan=1 colspan=1>0.000018</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 1 } / p _ { 2 }$ </td>
<td rowspan=1 colspan=1>8.9</td>
<td rowspan=1 colspan=1>0.085</td>
<td rowspan=1 colspan=1>1.

9</td>
<td rowspan=1 colspan=1>0.085</td>
<td rowspan=1 colspan=1>1.36</td>
<td rowspan=1 colspan=1>0.96</td>
</tr>
</table>

虽然交叉熵损失函数通常用于测量概率分布之间的距离，但在这里可能不是一个好的选择。一方面，正如我们在14.2节中提到的，规范化 $\mathit { q } _ { i j }$ 的代价在于整个词表的求和，这在计算上可能非常昂贵。另一方面，来自大型语料库的大量罕见事件往往被交叉熵损失建模，从而赋予过多的权重。

14.5.2 GloVe模型

有鉴于此，GloVe模型基于平方损失(Pennington et al., 2014)对跳元模型做了三个修改:

1.

使用变量 $\begin{array} { r c l c r } { p _ { i j } ^ { \prime } } & { = } & { x _ { i j } \mathfrak { K } \sharp q _ { i j } ^ { \prime } } & { = } & { \exp ( \mathbf { u } _ { j } ^ { \intercal } \mathbf { v } _ { i } ) } \end{array}$ 而非概率分布，并取两者的对数。所以平方损失项是 $\left( \log p _ { i j } ^ { \prime } - \log q _ { i j } ^ { \prime } \right) ^ { 2 } = \left( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } - \log x _ { i j } \right) ^ { 2 } { } _ { \mathrm { ~ } }$

2. 为每个词 $w _ { i }$ 添加两个标量模型参数：中心词偏置 $b _ { i }$ 和上下文词偏置 $\dot { } c _ { i \mathsf { c } }$

3.

用权重函数 $h ( x _ { i j } )$ 替换每个损失项的权重，其中 $h ( x ) \# [ 0 , 1 ]$ 的间隔内递增。

整合代码，训练GloVe是为了尽量降低以下损失函数：

$$
\sum _ { i \in \mathcal { V } } \sum _ { j \in \mathcal { V } } h ( x _ { i j } ) \left( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } + b _ { i } + c _ { j } - \log x _ { i j } \right) ^ { 2 } .\tag{14.5.4}
$$

对于权重函数，建议的选择是：当 $x < c$ (例如, $c = 1 0 0 )$ 时， $h ( x ) = ( x / c ) ^ { \alpha }$ (例如 $\alpha = 0 .

7 5 )$ ；否则 $h ( x ) = 1 _ { \mathrm { { c } } }$ 在这种情况下，由于 $h ( 0 ) = 0$ ，为了提高计算效率，可以省略任意 $x _ { i j } = 0$ 的平方损失项。例如，当使用小批量随机梯度下降进行训练时，在每次迭代中，我们随机抽样一小批量非零的 $x _ { i j }$ 来计算梯度并更新模型参数。注意，这些非零的 $\boldsymbol { x } _ { i j }$ 是预先计算的全局语料库统计数据；因此，该模型GloVe被称为全局向量。

应该强调的是，当词 $w _ { i }$ 出现在词 $w _ { j }$ 的上下文窗口时，词 $w _ { j }$ 也出现在词 $w _ { i }$ 的上下文窗 $\boxed { \begin{array} { r l } \end{array} } _ { \circ }$ 因此， $x _ { i j } = x _ { j i \circ }$ 与拟合非对称条件概率 $\dot { p } _ { i j }$ 的word2vec不同，GloVe拟合对称概率log $x _ { i j \circ }$ 因此，在GloVe模型中，任意词的中心词向量和上下文词向量在数学上是等价的。但在实际应用中，由于初始值不同，同一个词经过训练后，在这两个向量中可能得到不同的值：GloVe将它们相加作为输出向量。

14.5.

14.5.3 从条件概率比值理解GloVe模型

我们也可以从另一个角度来理解GloVe模型。使用14.5.1节中的相同符号，设 $p _ { i j } \ { \stackrel { \mathrm { d e f } } { = } } \ P ( w _ { j } \mid w _ { i } )$ 为生成上下文词 $w _ { j }$ 的条件概率，给定 $w _ { i }$ 作为语料库中的中心词。tab\_glove根据大量语料库的统计数据，列出了给定单词$\mathbf { \dot { \omega } } _ { \mathrm { i c e } } ^ { \mathrm { s } }$ 和“steam”的共现概率及其比值。

大型语料库中的词-词共现概率及其比值（根据(Pennington et al.,

大型语料库中的词-词共现概率及其比值（根据(Pennington et al.,2014)中的表1改编)

<table><tr><td rowspan=1 colspan=1> $w _ { k } \mathrm { = }$ </td>
<td rowspan=1 colspan=1>solid</td>
<td rowspan=1 colspan=1> ${ \tt g a s }$ </td>
<td rowspan=1 colspan=1>water</td>
<td rowspan=1 colspan=1>fashion</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 1 } = P ( w _ { k } \mid \mathsf { i c e } )$ </td>
<td rowspan=1 colspan=1>0.00019</td>
<td rowspan=1 colspan=1>0.000066</td>
<td rowspan=1 colspan=1>0.003</td>
<td rowspan=1 colspan=1>0.000017</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 2 } = P ( w _ { k } \mid \mathsf { s t e a m } )$ </td>
<td rowspan=1 colspan=1>0.000022</td>
<td rowspan=1 colspan=1>0.

000022</td>
<td rowspan=1 colspan=1>0.00078</td>
<td rowspan=1 colspan=1>0.0022</td>
<td rowspan=1 colspan=1>0.000018</td>
</tr>
<tr><td rowspan=1 colspan=1> $p _ { 1 } / p _ { 2 }$ </td>
<td rowspan=1 colspan=1>8.9</td>
<td rowspan=1 colspan=1>0.085</td>
<td rowspan=1 colspan=1>1.36</td>
<td rowspan=1 colspan=1>0.96</td>
</tr>
</table>
表14.5.1: label:tab\_glove

从tab\_glove中，我们可以观察到以下几点：

---

## 第 691 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { u } _ { j } , \mathbf { u } _ { k } , \mathbf { v } _ { i } ) = \frac { \exp \big ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } \big ) } { \exp \big ( \mathbf { u } _ { k } ^ { \top } \mathbf { v } _ { i } \big ) } \approx \frac { p _ { i j } } { p _ { i k } } .\tag{14.5.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { u } _ { j } , \mathbf { u } _ { k } , \mathbf { v } _ { i } ) \approx \frac { p _ { i j } } { p _ { i k } } .\tag{14.5.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } + b _ { i } + c _ { j } \approx \log x _ { i j } .\tag{14.5.7}
$$

·对 $\mp \frac { \ d } { \ d t } \stackrel {  } { \ d t } \mathrm { i c e } ^ { \dprime }$ 相关但与“steam”无关的单词 $w _ { k }$ ，例如 $w _ { k } = { \tt s o l i d }$ ，我们预计会有更大的共现概率比值，例如8.9。

·对于与“steam”相关但与 $\stackrel { 6 6 } { 1 } \mathrm { c e } ^ { \prime \prime }$ 无关的单词 $w _ { k }$ ，例如 $\boldsymbol { \mathrm { I } w _ { k } } = \mathbf { g } \mathbf { a } \mathbf { s }$ ，我们预计较小的共现概率比值，例如0.085。

·对于同时与“ice”和“steam”相关的单词 $w _ { k }$ ，例如 $w _ { k } = \mathrm { w a t e r }$ ，我们预计其共现概率的比值接近1，例如1.36.

·对于与 $\stackrel { 6 6 } { 1 } \mathrm { c e } ^ { \prime \prime }$ 和“steam”都不相关的单词 $w _ { k }$ ，例如 $\mathtt { l } w _ { k } = \mathtt { f a s h i o n }$ ，我们预计共现概率的比值接近1，例如0.96.

由此可见，共现概率的比值能够直观地表达词与词之间的关系。因此，我们可以设计三个词向量的函数来拟合这个比值。对于共现概率 ${ \dot { p } } _ { i j } / p _ { i k }$ 的比值，其中 $w _ { i }$ 是中心词， $w _ { j }$ 和 $\omega _ { k }$ 是上下文词，我们希望使用某个函数f来拟合该比值：

$$
f ( \mathbf { u } _ { j } , \mathbf { u } _ { k } , \mathbf { v } _ { i } ) \approx \frac { p _ { i j } } { p _ { i k } } .

\mathbf { u } _ { k } , \mathbf { v } _ { i } ) \approx \frac { p _ { i j } } { p _ { i k } } .\tag{14.5.5}
$$

在f的许多可能的设计中，我们只在以下几点中选择了一个合理的选择。因为共现概率的比值是标量，所以我们要求 $f _ { \mathrm { : } }$ 是标量函数，例如 $f ( \mathbf { u } _ { j } , \mathbf { u } _ { k } , \mathbf { v } _ { i } ) = f \left( ( \mathbf { u } _ { j } - \mathbf { u } _ { k } ) ^ { \top } \mathbf { v } _ { i } \right)$ 。在(14.5.5)中交换词索引j和k，它必须保持 $f ( x ) f ( - x ) = 1$ ，所以一种可能性是 $f ( x ) = \exp ( x )$ ，即：

$$
f ( \mathbf { u } _ { j } , \mathbf { u } _ { k } ,

\mathbf { u } _ { k } , \mathbf { v } _ { i } ) = \frac { \exp \big ( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } \big ) } { \exp \big ( \mathbf { u } _ { k } ^ { \top } \mathbf { v } _ { i } \big ) } \approx \frac { p _ { i j } } { p _ { i k } } .\tag{14.5.6}
$$

现在让我们选择 $\exp \left( \mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } \right) \approx \alpha p _ { i j }$ ，其中α是常数。

$\mathbb { M } p _ { i j } = x _ { i j } / x _ { i }$ 开始，取两边的对数得到 $\mathbf { u } _ { i } ^ { \top } \mathbf { v } _ { i } \approx \log \alpha +$ log $x _ { i j } - \log { x _ { i \circ } }$ 我们可以使用附加的偏置项来拟合 $- \log \alpha + \log x _ { i }$ ，如中心词偏置 $\mathbf { \dot { \it B } } _ { i }$ 和上下文词偏置 $\mathrm { i } c _ { j }$

$$
\mathbf { u } _ { j } ^ { \top } \mathbf { v } _ { i } + b _ { i } + c _ { j } \approx \log x _ { i j } .\tag{14.5.7}
$$

通过对(14.5.7)的加权平方误差的度量，得到了(14.5.4)的GloVe损失函数。

5.7}
$$

通过对(14.5.7)的加权平方误差的度量，得到了(14.5.4)的GloVe损失函数。

小结

· 诸如词-词共现计数的全局语料库统计可以来解释跳元模型。

· 交叉熵损失可能不是衡量两种概率分布差异的好选择，特别是对于大型语料库。 $\mathsf { G l o V e }$ 使用平方损失来拟合预先计算的全局语料库统计数据。

·对于GloVe中的任意词，中心词向量和上下文词向量在数学上是等价的。

· GloVe可以从词-词共现概率的比率来解释。

---

## 第 692 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { v } _ { w } = \sum _ { g \in \mathcal { G } _ { w } } \mathbf { z } _ { g } .\tag{14.6.1}
$$

练习

1. 如果词 $w _ { i }$ 和 $w _ { j }$ 在同一上下文窗口中同时出现，我们如何使用它们在文本序列中的距离来重新设计计算条件概率 ${ \bf \dot { \it p } } _ { i j }$ 的方法？提示：参见GloVe论文(Pennington et al.,2014)的第4.2节。

2. 对于任何一个词，它的中心词偏置和上下文偏置在数学上是等价的吗？为什么？Discussions192

14.6 子词嵌入

在英语中，“helps”“helped”和“helping”等单词都是同一个词“help”的变形形式。“dog”和“dogs”之间的关系与“cat”和“cats”之间的关系相同，“boy”和“boyfriend”之间的关系与“girl”和“girlfriend”之间的关系相同。

在法语和西班牙语等其他语言中，许多动词有40多种变形形式，而在芬兰语中，名词最多可能有15种变形。在语言学中，形态学研究单词形成和词汇关系。但是，word2vec和GloVe都没有对词的内部结构进行探讨。

14.6.1 fastText模型

回想一下词在word2vec中是如何表示的。在跳元模型和连续词袋模型中，同一词的不同变形形式直接由不同的向量表示，不需要共享参数。为了使用形态信息，fastText模型提出了一种子词嵌入方法，其中子词是一个字符n-gram (Bojanowski et al.,2017)。fastText可以被认为是子词级跳元模型，而非学习词级向量表示，其中每个中心词由其子词级向量之和表示。

fastText可以被认为是子词级跳元模型，而非学习词级向量表示，其中每个中心词由其子词级向量之和表示。

让我们来说明如何以单词“where”为例获得fastText中每个中心词的子词。首先，在词的开头和末尾添加特殊字符“<”和“>”，以将前缀和后缀与其他子词区分开来。然后，从词中提取字符n-gram。例如，值n=3时，我们将获得长度为3的所有子词：“<wh”“whe”“her”“ere”“re>”和特殊子词“<where>”。

在fastText中，对于任意词w，用 $\mathcal { G } _ { w }$ 表示其长度在3和6之间的所有子词与其特殊子词的并集。词表是所有词的子词的集合。

词表是所有词的子词的集合。假设 $\mathbf { z } _ { g }$ 是词典中的子词g的向量，则跳元模型中作为中心词的词ω的向量 $\mathbf { v } _ { w }$ 是其子词向量的和：

$$
\mathbf { v } _ { w } = \sum _ { g \in \mathcal { G } _ { w } } \mathbf { z } _ { g } .\tag{14.6.1}
$$

fastText的其余部分与跳元模型相同。与跳元模型相比，fastText的词量更大，模型参数也更多。此外，为了计算一个词的表示，它的所有子词向量都必须求和，这导致了更高的计算复杂度。然而，由于具有相似结构的词之间共享来自子词的参数，罕见词甚至词表外的词在fastText中可能获得更好的向量表示。

192https://discuss.d21.ai/t/5736

---

## 第 693 页

14.6.2 字节对编码(Byte Pair Encoding)

在fastText中，所有提取的子词都必须是指定的长度，例如3到6，因此词表大小不能预定义。为了在固定大小的词表中允许可变长度的子词，我们可以应用一种称为字节对编码（Byte Pair Encoding，BPE）的压缩算法来提取子词 (Sennrich et al., 2015)。

字节对编码执行训练数据集的统计分析，以发现单词内的公共符号，诸如任意长度的连续字符。从长度为1的符号开始，字节对编码迭代地合并最频繁的连续符号对以产生新的更长的符号。请注意，为提高效率，不考虑跨越单词边界的对。最后，我们可以使用像子词这样的符号来切分单词。字节对编码及其变体已经用于诸如GPT-2 (Radford et al., 2019)和RoBERTa (Liu et al.,

字节对编码及其变体已经用于诸如GPT-2 (Radford et al., 2019)和RoBERTa (Liu et al., 2019)等自然语言处理预训练模型中的输入表示。在下面，我们将说明字节对编码是如何工作的。

首先，我们将符号词表初始化为所有英文小写字符、特殊的词尾符号'\_'和特殊的未知符号'[UNK]'。

首先，我们将符号词表初始化为所有英文小写字符、特殊的词尾符号'\_'和特殊的未知符号'[UNK]'。



因为我们不考虑跨越词边界的符号对，所以我们只需要一个字典raw\_token\_freqs将词映射到数据集中的频率(出现次数)。注意，特殊符号'\_'被附加到每个词的尾部，以便我们可以容易地从输出符号序列(例如，“a\_aller\_man”）恢复单词序列（例如，“a\_aller\_man”)。由于我们仅从单个字符和特殊符号的词开始合并处理，所以在每个词（词典token\_freqs的键）内的每对连续字符之间插入空格。换句话说，空格是词中符号之间的分隔符。





我们定义以下get\_max\_freq\_pair函数,其返回词内最频繁的连续符号对,其中词来自输入词典token\_freqs的键。

我们定义以下get\_max\_freq\_pair函数,其返回词内最频繁的连续符号对,其中词来自输入词典token\_freqs的键。



(continues on next page)

14.6. 子词嵌入

---

## 第 694 页

(continued from previous page)



作为基于连续符号频率的贪心方法，字节对编码将使用以下merge\_symbols函数来合并最频繁的连续符号对以产生新符号。



现在，我们对词典token\_freqs的键迭代地执行字节对编码算法。在第一次迭代中，最频繁的连续符号对是't'和'a'，因此字节对编码将它们合并以产生新符号'ta'。在第二次迭代中，字节对编码继续合并'ta'和'1'以产生另一个新符号'tal'。





在字节对编码的10次迭代之后，我们可以看到列表symbols现在又包含10个从其他符号迭代合并而来的符号。

---

## 第 695 页

对于在词典raw\_token\_freqs的键中指定的同一数据集，作为字节对编码算法的结果，数据集中的每个词现在被子词“fast\_”“fast”“er\_”“tall\_”和“tall”分割。例如，单词“fast er\_”和“tall er\_”分别被分割为“fast er\_”和“tall er\_”。





请注意，字节对编码的结果取决于正在使用的数据集。我们还可以使用从一个数据集学习的子词来切分另一个数据集的单词。作为一种贪心方法，下面的segment\_BPE函数尝试将单词从输入参数symbols分成可能最长的子词。



我们使用列表symbols中的子词（从前面提到的数据集学习）来表示另一个数据集的tokens。





14.6. 子词嵌入

---

## 第 696 页

小结

· fastText模型提出了一种子词嵌入方法：基于word2vec中的跳元模型，它将中心词表示为其子词向量之和。

·字节对编码执行训练数据集的统计分析，以发现词内的公共符号。作为一种贪心方法，字节对编码迭代地合并最频繁的连续符号对。

• 子词嵌入可以提高稀有词和词典外词的表示质量。

练习

1. 例如，英语中大约有3×10⁸种可能的6-元组。子词太多会有什么问题呢？如何解决这个问题？提示:请参阅fastText论文第3.2节末尾 (Bojanowski et al., 2017)。

2. 如何在连续词袋模型的基础上设计一个子词嵌入模型?

3.

如何在连续词袋模型的基础上设计一个子词嵌入模型?

3. 要获得大小为m的词表，当初始符号词表大小为n时，需要多少合并操作？

4. 如何扩展字节对编码的思想来提取短语？

Discussions193

14.7 词的相似性和类比任务

在14.4节中，我们在一个小的数据集上训练了一个word2vec模型，并使用它为一个输入词寻找语义相似的词。实际上，在大型语料库上预先训练的词向量可以应用于下游的自然语言处理任务，这将在后面的15节中讨论。为了直观地演示大型语料库中预训练词向量的语义，让我们将预训练词向量应用到词的相似性和类比任务中。



193 https://discuss.d21.ai/t/5748

---

## 第 697 页

14.7.1 加载预训练词向量

以下列出维度为50、100和300的预训练GloVe嵌入，可从GloVe网站194下载。预训练的fastText嵌入有多种语言。这里我们使用可以从fastText网站195下载300维度的英文版本(“wiki.en”)。



为了加载这些预训练的GloVe和fastText嵌入，我们定义了以下TokenEmbedding类。



(continues on next page)

194 https://nlp.stanford.edu/projects/glove/

195 https:/fasttext.cc/

---

## 第 698 页

(continued from previous page)



下面我们加载50维GloVe嵌入(在维基百科的子集上预训练)。创建TokenEmbedding实例时，如果尚未下载指定的嵌入文件，则必须下载该文件。





输出词表大小。词表包含400000个词（词元）和一个特殊的未知词元。



400001

我们可以得到词表中一个单词的索引，反之亦然。

---

## 第 699 页

14.7.2 应用预训练词向量

使用加载的GloVe向量，我们将通过下面的词相似性和类比任务中来展示词向量的语义。

词相似度

与14.4.3节类似，为了根据词向量之间的余弦相似性为输入词查找语义相似的词，我们实现了以下knn（k近邻）函数。



然后，我们使用TokenEmbedding的实例embed中预训练好的词向量来搜索相似的词。



glove\_6b50d中预训练词向量的词表包含400000个词和一个特殊的未知词元。排除输入词和未知词元后，我们在词表中找到与“chip”一词语义最相似的三个词。





下面输出与“baby”和“beautiful”相似的词。

---

## 第 700 页

词类比

除了找到相似的词，我们还可以将词向量应用到词类比任务中。例如，“man”：“woman”：:“son”：“daughter”是一个词的类比。“man”是对“woman”的类比，“son”是对“daughter”的类比。具体来说，词类比任务可以定义为：对于单词类比a：b：c：d，给出前三个词a、b和c，找到d。用vec(ω)表示词w的向量，为了完成这个类比，我们将找到一个词，其向量与vec(c) + vec(b) – vec(a)的结果最相似。



让我们使用加载的词向量来验证“male-female”类比。





下面完成一个“首都-国家”的类比：“beijing”：“china”：“tokyo”：“japan”。这说明了预训练词向量中的语义。





另外，对于“bad”：“worst”：“big”：“biggest”等“形容词-形容词最高级”的比喻，预训练词向量可以捕捉到句法信息。

---

## 第 701 页

为了演示在预训练词向量中捕捉到的过去式概念，我们可以使用“现在式-过去式”的类比来测试句法：“do”: “did” : “go” : “went”。





小结

· 在实践中，在大型语料库上预先练的词向量可以应用于下游的自然语言处理任务。

·预训练的词向量可以应用于词的相似性和类比任务。

练习

1. 使用TokenEmbedding('wiki.en')测试fastText结果。

2. 当词表非常大时，我们怎样才能更快地找到相似的词或完成一个词的类比呢?Discussions196

14.8 来自Transformers的双向编码器表示（BERT)

我们已经介绍了几种用于自然语言理解的词嵌入模型。在预训练之后，输出可以被认为是一个矩阵，其中每一行都是一个表示预定义词表中词的向量。

在预训练之后，输出可以被认为是一个矩阵，其中每一行都是一个表示预定义词表中词的向量。事实上，这些词嵌入模型都是与上下文无关的。让我们先来说明这个性质。

14.8.1 从上下文无关到上下文敏感

回想一下14.4节和14.7节中的实验。例如，word2vec和GloVe都将相同的预训练向量分配给同一个词，而不考虑词的上下文(如果有的话)。形式上，任何词元x的上下文无关表示是函数f(x)，其仅将x作为其输入。考虑到自然语言中丰富的多义现象和复杂的语义，上下文无关表示具有明显的局限性。

考虑到自然语言中丰富的多义现象和复杂的语义，上下文无关表示具有明显的局限性。例如，在“acraneisflying”（一只鹤在飞）和“a crane driver came”（一名吊车司机来了）的上下文中，“crane”一词有完全不同的含义；因此，同一个词可以根据上下文被赋予不同的表示。

这推动了“上下文敏感”词表示的发展，其中词的表征取决于它们的上下文。因此，词元x的上下文敏感表示是函数f(x,c(x))，其取决于x及其上下文c(x)。流行的上下文敏感表示包括TagLM(language-model-augmentedsequence tagger，语言模型增强的序列标记器）(Peters et al., 2017)、CoVe（Context Vectors，上下文向量）(McCann et al.,

, 2017)、CoVe（Context Vectors，上下文向量）(McCann et al., 2017)和ELMo(Embeddings from Language Models，来自语言模型的嵌入）(Peters et al.,2018)。

196https://discuss.d21.ai/t/5746

---

## 第 702 页

例如，通过将整个序列作为输入，ELMo是为输入序列中的每个单词分配一个表示的函数。具体来说，LMo将来自预训练的双向长短期记忆网络的所有中间层表示组合为输出表示。然后，ELMo的表示将作为附加特征添加到下游任务的现有监督模型中，例如通过将ELMo的表示和现有模型中词元的原始表示（例如GloVe）连结起来。一方面，在加入ELMo表示后，冻结了预训练的双向LSTM模型中的所有权重。另一方面，现有的监督模型是专门为给定的任务定制的。利用当时不同任务的不同最佳模型，添加ELMo改进了六种自然语言处理任务的技术水平：情感分析、自然语言推断、语义角色标注、共指消解、命名实体识别和问答。

14.8.

14.8.2 从特定于任务到不可知任务

尽管EMo显著改进了各种自然语言处理任务的解决方案，但每个解决方案仍然依赖于一个特定于任务的架构。然而，为每一个自然语言处理任务设计一个特定的架构实际上并不是一件容易的事。GPT（GenerativePre Training，生成式预训练）模型为上下文的敏感表示设计了通用的任务无关模型(Radford et al.,2018)。GPT建立在Transformer解码器的基础上，预训练了一个用于表示文本序列的语言模型。当将GPT应用于下游任务时，语言模型的输出将被送到一个附加的线性输出层，以预测任务的标签。与ELMo冻结预训练模型的参数不同，GPT在下游任务的监督学习过程中对预训练Transformer解码器中的所有参数进行微调。

GPT在自然语言推断、问答、句子相似性和分类等12项任务上进行了评估，并在对模型架构进行最小更改的情况下改善了其中9项任务的最新水平。

然而，由于语言模型的自回归特性，GPT只能向前看（从左到右)。在“i went to the bank to deposit cash”(我去银行存现金）和“i went to the bank to sit down”（我去河岸边坐下）的上下文中，由于“bank”对其左边的上下文敏感，GPT将返回“bank”的相同表示，尽管它有不同的含义。

14.8.3 BERT：把两个最好的结合起来

如我们所见，ELMo对上下文进行双向编码，但使用特定于任务的架构；而GPT是任务无关的，但是从左到右编码上下文。BERT（来自Transformers的双向编码器表示）结合了这两个方面的优点。

BERT（来自Transformers的双向编码器表示）结合了这两个方面的优点。它对上下文进行双向编码，并且对于大多数的自然语言处理任务(Devlin et al., 2018)只需要最少的架构改变。通过使用预训练的Transformer编码器，BERT能够基于其双向上下文表示任何词元。在下游任务的监督学习过程中，BERT在两个方面与GPT相似。首先，BERT表示将被输入到一个添加的输出层中，根据任务的性质对模型架构进行最小的更改，例如预测每个词元与预测整个序列。其次，对预训练Transformer编码器的所有参数进行微调，而额外的输出层将从头开始训练。图14.8.1描述了ELMo、GPT和BERT之间的差异。

---

## 第 703 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.8.1:ELMo、GPT和BERT的比较
Context: 14.

自然语言处理：预训练 BERT进一步改进了11种自然语言处理任务的技术水平，这些任务分为以下几个大类：（1）单一文本分类（如情感分析）、（2）文本对分类（如自然语言推断）、（3）问答、（4）文本标记（如命名实体识别）。从上下文敏感的ELMo到任务不可知的GPT和BERT，它们都是在2018年提出的。概念上简单但经验上强大的自然语言深度表示预训练已经彻底改变了各种自然语言处理任务的解决方案。

图14.8.1:ELMo、GPT和BERT的比较

BERT进一步改进了11种自然语言处理任务的技术水平，这些任务分为以下几个大类：（1）单一文本分类（如情感分析）、（2）文本对分类（如自然语言推断）、（3）问答、（4）文本标记（如命名实体识别）。从上下文敏感的ELMo到任务不可知的GPT和BERT，它们都是在2018年提出的。概念上简单但经验上强大的自然语言深度表示预训练已经彻底改变了各种自然语言处理任务的解决方案。

在本章的其余部分，我们将深入了解BERT的训练前准备。当在15节中解释自然语言处理应用时，我们将说明针对下游应用的BERT微调。



14.8.

14.8.4 输入表示

在自然语言处理中，有些任务（如情感分析）以单个文本作为输入，而有些任务（如自然语言推断）以一对文本序列作为输入。BERT输入序列明确地表示单个文本和文本对。当输入为单个文本时，BERT输入序列是特殊类别词元“<cls>”、文本序列的标记、以及特殊分隔词元“<sep>”的连结。当输入为文本对时，BERT输入序列是“<cls>”、第一个文本序列的标记、“<sep>”、第二个文本序列标记、以及“<sep>”的连结。我们将始终如一地将术语“BERT输入序列”与其他类型的“序列”区分开来。例如，一个BERT输入序列可以包括一个文本序列或两个文本序列。

例如，一个BERT输入序列可以包括一个文本序列或两个文本序列。

为了区分文本对，根据输入序列学到的片段嵌入 $\pmb { \mathscr { s } } _ { A }$ 和 $\mathbf { e } _ { B }$ 分别被添加到第一序列和第二序列的词元嵌入中。对于单文本输入，仅使用 $\pmb { \mathrm { e } } _ { A }$ o

下面的get\_tokens\_and\_segments将一个句子或两个句子作为输入，然后返回BERT输入序列的标记及其相应的片段索引。

---

## 第 704 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图14.8.2:BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和
Context: BERT选择Transformer编码器作为其双向架构。在Transformer编码器中常见是，位置嵌入被加入到输入序列的每个位置。然而，与原始的Transformer编码器不同，BERT使用可学习的位置嵌入。总之，图14.8.

然而，与原始的Transformer编码器不同，BERT使用可学习的位置嵌入。总之，图14.8.2表明BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和。 下面的BERTEncoder类类似于10.7节中实现的TransformerEncoder类。与TransformerEncoder不同，BERTEn-coder使用片段嵌入和可学习的位置嵌入。

BERT选择Transformer编码器作为其双向架构。在Transformer编码器中常见是，位置嵌入被加入到输入序列的每个位置。然而，与原始的Transformer编码器不同，BERT使用可学习的位置嵌入。总之，图14.8.2表明BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和。

图14.8.2:BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和

下面的BERTEncoder类类似于10.7节中实现的TransformerEncoder类。与TransformerEncoder不同，BERTEn-coder使用片段嵌入和可学习的位置嵌入。



(continues on next page)

---

## 第 705 页

(continued from previous page)



假设词表大小为10000，为了演示BERTEncoder的前向推断，让我们创建一个实例并初始化它的参数。



我们将tokens定义为长度为8的2个输入序列，其中每个词元是词表的索引。使用输入tokens的BERTEncoder的前向推断返回编码结果，其中每个词元由向量表示，其长度由超参数num\_hiddens定义。此超参数通常称为Transformer编码器的隐藏大小(隐藏单元数)。

---

## 第 706 页

14.8.5 预训练任务

BERTEncoder的前向推断给出了输入文本的每个词元和插入的特殊标记“<cls>”及“<seq>”的BERT表示。接下来，我们将使用这些表示来计算预训练BERT的损失函数。预训练包括以下两个任务：掩蔽语言模型和下一句预测。

掩蔽语言模型(Masked Language Modeling)

如8.3节所示，语言模型使用左侧的上下文预测词元。为了双向编码上下文以表示每个词元，BERT随机掩蔽词元并使用来自双向上下文的词元以自监督的方式预测掩蔽词元。此任务称为掩蔽语言模型。

在这个预训练任务中，将随机选择15%的词元作为预测的掩蔽词元。

在这个预训练任务中，将随机选择15%的词元作为预测的掩蔽词元。要预测一个掩蔽词元而不使用标签作弊，一个简单的方法是总是用一个特殊的“<mask>”替换输入序列中的词元。然而，人造特殊词元“<mask>”不会出现在微调中。为了避免预训练和微调之间的这种不匹配，如果为预测而屏蔽词元（例如，在“thismovieis great”中选择掩蔽和预测“great”)，则在输入中将其替换为：

• 80%时间为特殊的“<mask>“词元（例如，“this movie is great”变为“this movie is<mask>”;

• 10%时间为随机词元(例如，“this movie is great”变为“this movie is drink”);

• 10%时间内为不变的标签词元（例如，“this movie is great”变为“this movie is great”)。

• 10%时间内为不变的标签词元（例如，“this movie is great”变为“this movie is great”)。

请注意，在15%的时间中，有10%的时间插入了随机词元。这种偶然的噪声鼓励BERT在其双向上下文编码中不那么偏向于掩蔽词元(尤其是当标签词元保持不变时）。

我们实现了下面的MaskLM类来预测BERT预训练的掩蔽语言模型任务中的掩蔽标记。预测使用单隐藏层的多层感知机(self.mlp)。在前向推断中，它需要两个输入：BERTEncoder的编码结果和用于预测的词元位置。输出是这些位置的预测结果。



(continues on next page)

---

## 第 707 页

(continued from previous page)

为了演示MaskLM的前向推断，我们创建了其实例mlm并对其进行了初始化。回想一下，来自BERTEncoder的正向推断encoded\_x表示2个BERT输入序列。我们将mlm\_positions定义为在encoded\_x的任一输入序列中预测的3个指示。mlm的前向推断返回encoded\_x的所有掩蔽位置mlm\_positions处的预测结果mlm\_Y\_hat。对于每个预测，结果的大小等于词表的大小。





通过掩码下的预测词元mlm\_Y的真实标签mlm\_Y\_hat，我们可以计算在BERT预训练中的遮蔽语言模型任务的交叉熵损失。





下一句预测(Next Sentence Prediction)

尽管掩蔽语言建模能够编码双向上下文来表示单词，但它不能显式地建模文本对之间的逻辑关系。

为了帮助理解两个文本序列之间的关系，BRT在预训练中考虑了一个二元分类任务—下一句预测。在为预训练生成句子对时，有一半的时间它们确实是标签为“真”的连续句子；在另一半的时间里，第二个句子是从语料库中随机抽取的，标记为“假”。

下面的NextSentencePred类使用单隐藏层的多层感知机来预测第二个句子是否是BERT输入序列中第一个句子的下一个句子。由于Transformer编码器中的自注意力，特殊词元“<cls>”的BERT表示已经对输入的两个句子进行了编码。因此，多层感知机分类器的输出层（self.output）以x作为输入，其中x是多层感知机隐藏层的输出，而MLP隐藏层的输入是编码后的“<cls>”词元。

---

## 第 708 页

我们可以看到，NextSentencePred实例的前向推断返回每个BERT输入序列的二分类预测。





还可以计算两个二元分类的交叉熵损失。

还可以计算两个二元分类的交叉熵损失。





值得注意的是，上述两个预训练任务中的所有标签都可以从预训练语料库中获得，而无需人工标注。原始的BERT已经在图书语料库(Zhu etal.,2015)和英文维基百科的连接上进行了预训练。这两个文本语料库非常庞大：它们分别有8亿个单词和25亿个单词。

14.8.6 整合代码

在预训练BERT时，最终的损失函数是掩蔽语言模型损失函数和下一句预测损失函数的线性组合。现在我们可以通过实例化三个类BERTEncoder、MaskLM和NextSentencePred来定义BERTModel类。前向推断返回编码后的BERT表示encoded\_X、掩蔽语言模型预测mlm\_Y\_hat和下一句预测nsp\_Y\_hat。

---

## 第 709 页

小结

• word2vec和GloVe等词嵌入模型与上下文无关。它们将相同的预训练向量赋给同一个词，而不考虑词的上下文(如果有的话)。它们很难处理好自然语言中的一词多义或复杂语义。

·对于上下文敏感的词表示，如ELMo和GPT，词的表示依赖于它们的上下文。

·ELMo对上下文进行双向编码，但使用特定于任务的架构（然而，为每个自然语言处理任务设计一个特定的体系架构实际上并不容易)；而GPT是任务无关的，但是从左到右编码上下文。

·BERT结合了这两个方面的优点：它对上下文进行双向编码，并且需要对大量自然语言处理任务进行最小的架构更改。

·BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和。

·BERT输入序列的嵌入是词元嵌入、片段嵌入和位置嵌入的和。

·预训练包括两个任务：掩蔽语言模型和下一句预测。前者能够编码双向上下文来表示单词，而后者则显

---

## 第 710 页

式地建模文本对之间的逻辑关系。

练习

1. 为什么BERT成功了？

2. 在所有其他条件相同的情况下，掩蔽语言模型比从左到右的语言模型需要更多或更少的预训练步骤来收敛吗？为什么？

3. 在BERT的原始实现中，BERTEncoder中的位置前馈网络（通过d21.EncoderBlock）和MaskLM中的全连接层都使用高斯误差线性单元(Gaussian error linear unit,GELU)(Hendrycks and Gimpel, 2016)作为激活函数。研究GELU与ReLU之间的差异。

Discussions197

14.9 用于预训练BERT的数据集

为了预训练14.8节中实现的BERT模型，我们需要以理想的格式生成数据集，以便于两个预训练任务：遮蔽语言模型和下一句预测。

一方面，最初的BERT模型是在两个庞大的图书语料库和英语维基百科（参见14.8.5节）的合集上预训练的，但它很难吸引这本书的大多数读者。另一方面，现成的预训练BERT模型可能不适合医学等特定领域的应用。因此，在定制的数据集上对BERT进行预训练变得越来越流行。为了方便BERT预训练的演示，我们使用了较小的语料库WikiText-2 (Merity et al., 2016)。

与14.3节中用于预训练word2vec的PTB数据集相比，WikiText-2（1）保留了原来的标点符号，适合于下一句预测；（2）保留了原来的大小写和数字；（3）大了一倍以上。

在WikiText-2数据集中，每行代表一个段落，其中在任意标点符号及其前面的词元之间插入空格。保留至少有两句话的段落。为了简单起见，我们仅使用句号作为分隔符来拆分句子。我们将更复杂的句子拆分技术的讨论留在本节末尾的练习中。



(continues on next page)

197 https://discuss.d21.ai/t/5750

---

## 第 711 页

(continued from previous page)

14.9.1 为预训练任务定义辅助函数

在下文中，我们首先为BERT的两个预训练任务实现辅助函数。这些辅助函数将在稍后将原始文本语料库转换为理想格式的数据集时调用，以预训练BERT。

生成下一句预测任务的数据

根据14.8.5节的描述，\_get\_next\_sentence函数生成二分类任务的训练样本。



下面的函数通过调用\_get\_next\_sentence函数从输入paragraph生成用于下一句预测的训练样本。这里paragraph是句子列表，其中每个句子都是词元列表。自变量max\_len指定预训练期间的BERT输入序列的最大长度。



(continues on next page)

---

## 第 712 页

生成遮蔽语言模型任务的数据

为了从BERT输入序列生成遮蔽语言模型的训练样本，我们定义了以下\_replace\_mlm\_tokens函数。在其输入中，tokens是表示BERT输入序列的词元的列表，candidate\_pred\_positions是不包括特殊词元的BERT输入序列的词元索引的列表（特殊词元在遮蔽语言模型任务中不被预测），以及num\_mlm\_preds指示预测的数量(选择15%要预测的随机词元)。在14.8.5节中定义遮蔽语言模型任务之后，在每个预测位置，输入可以由特殊的“掩码”词元或随机词元替换，或者保持不变。最后，该函数返回可能替换后的输入词元、发生预测的词元索引和这些预测的标签。

通过调用前述的\_replace\_mlm\_tokens函数，以下函数将BERT输入序列（tokens）作为输入，并返回输入词元的索引(在14.8.5节中描述的可能的词元替换之后)、发生预测的词元索引以及这些预测的标签索引。

---

## 第 713 页

14.9.2 将文本转换为预训练数据集

现在我们几乎准备好为BERT预训练定制一个Dataset类。在此之前，我们仍然需要定义辅助函数\_pad\_bert\_inputs来将特殊的“<mask>”词元附加到输入。它的参数examples包含来自两个预训练任务的辅助函数\_get\_nsp\_data\_from\_paragraph和\_get\_mlm\_data\_from\_tokens的输出。



(continues on next page)

---

## 第 714 页

(continued from previous page)

将用于生成两个预训练任务的训练样本的辅助函数和用于填充输入的辅助函数放在一起，我们定义以下\_WikiTextDataset类为用于预训练BERT的WikiText-2数据集。通过实现\_\_getitem\_\_函数，我们可以任意访问WikiText-2语料库的一对句子生成的预训练样本（遮蔽语言模型和下一句预测）样本。

最初的BERT模型使用词表大小为30000的WordPiece嵌入(Wu et al.，2016)。WordPiece的词元化方法是对14.6.2节中原有的字节对编码算法稍作修改。为简单起见，我们使用d21.tokenize函数进行词元化。出现次数少于5次的不频繁词元将被过滤掉。



(continues on next page)

---

## 第 715 页

(continued from previous page)



通过使用\_read\_wiki函数和\_WikiTextDataset类，我们定义了下面的load\_data\_wiki来下载并生成WikiText-2数据集，并从中生成预训练样本。



将批量大小设置为512，将BERT输入序列的最大长度设置为64，我们打印出小批量的BERT预训练样本的形状。注意，在每个BERT输入序列中，为遮蔽语言模型任务预测10（64×0.15）个位置。

---

## 第 716 页

最后，我们来看一下词量。即使在过滤掉不频繁的词元之后，它仍然比PTB数据集的大两倍以上。





小结

· 与PTB数据集相比，WikiText-2数据集保留了原来的标点符号、大小写和数字，并且比PTB数据集大了两倍多。

·我们可以任意访问从WikiText-2语料库中的一对句子生成的预训练（遮蔽语言模型和下一句预测）样本。

练习

1. 为简单起见，句号用作拆分句子的唯一分隔符。尝试其他的句子拆分技术，比如Spacy和NLTK。以NLTK为例，需要先安装NLTK：pip install nltk。在代码中先import nltk。然后下载Punkt语句词元分析器：nltk.download('punkt')。要拆分句子， 比如sentences = 'This is great ! Why not ?

Why not ?'，调用nltk.tokenize.sent\_tokenize(sentences)将返回两个句子字符串的列表:['This is great !'，'Why not?']。

2. 如果我们不过滤出一些不常见的词元，词量会有多大？

Discussions198

14.10 预训练BERT

利用14.8节中实现的BERT模型和14.9节中从WikiText-2数据集生成的预训练样本，我们将在本节中在WikiText-2数据集上对BERT进行预训练。



首先，我们加载WikiText-2数据集作为小批量的预训练样本，用于遮蔽语言模型和下一句预测。批量大小是512，BERT输入序列的最大长度是64。注意，在原始BERT模型中，最大长度是512。

---

## 第 717 页

14.10.1 预训练BERT

原始BERT (Devlin et al., 2018)有两个不同模型尺寸的版本。基本模型（BERTBAsE）使用12层（Transformer编码器块），768个隐藏单元（隐藏大小）和12个自注意头。大模型（BERTLARGE）使用24层，1024个隐藏单元和16个自注意头。值得注意的是，前者有1.1亿个参数，后者有3.4亿个参数。为了便于演示，我们定义了一个小的BERT，使用了2层、128个隐藏单元和2个自注意头。



在定义训练代码实现之前，我们定义了一个辅助函数\_get\_batch\_loss\_bert。给定训练样本，该函数计算遮蔽语言模型和下一句子预测任务的损失。请注意，BERT预训练的最终损失是遮蔽语言模型损失和下一句预测损失的和。

通过调用上述两个辅助函数，下面的train\_bert函数定义了在WikiText-2(train\_iter)数据集上预训练BERT(net)的过程。训练BERT可能需要很长时间。以下函数的输入num\_steps指定了训练的迭代步数，而不是像train\_ch13函数那样指定训练的轮数(参见13.1节)。



(continues on next page)

---

## 第 718 页

(continued from previous page)



在预训练过程中，我们可以绘制出遮蔽语言模型损失和下一句预测损失。





(continues on next page)

14. 自然语言处理：预训练

---

## 第 719 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 14.10.2 用BERT表示文本

[图像描述] part04_ea6e6a5cae52f2dd69b567e42f8a320781ae487f8f1298064f666699f1be0012.jpg

Line plot titled by axes: **“loss”** on the y-axis and **“step”** on the x-axis. The x-axis spans roughly 0–50 with labels **10, 20, 30, 40, 50**; the y-axis has labels **2, 4, 6, 8, 10**. A legend identifies two training-loss curves: **mlm** as a solid blue line and **nsp** as a dashed purple line. The **mlm** curve starts near **10**, falls steeply to about **7** by step 10, then declines gradually to about **5.5** by step 50. The **nsp** curve starts near **0.7**, rises briefly to about **1.6** around step 4, then drops and remains nearly flat at about **0.8** through step 50. Gridlines are visible. Technically, this represents pretraining loss over steps for BERT-style **masked language modeling (MLM)** and **next sentence prediction (NSP)** tasks, with MLM loss substantially higher than NSP loss.

(continued from previous page)





14.10.2 用BERT表示文本

在预训练BERT之后，我们可以用它来表示单个文本、文本对或其中的任何词元。下面的函数返回tokens\_a和tokens\_b中所有词元的BERT（net）表示。



考虑“a crane is flying”这句话。回想一下14.8.4节中讨论的BERT的输入表示。插入特殊标记“<cls>”（用于分类）和“<sep>”（用于分隔）后，BERT输入序列的长度为6。因为零是“<cls>”词元，encoded\_text[：，0，:]是整个输入语句的BERT表示。为了评估一词多义词元“crane”，我们还打印出了该词元的BERT表示的前三个元素。

---

## 第 720 页

现在考虑一个句子“a crane driver came”和“he just left”。类似地，encoded\_pair[:，0，:]是来自预训练BERT的整个句子对的编码结果。注意，多义词元“crane”的前三个元素与上下文不同时的元素不同。这支持了BERT表示是上下文敏感的。

在15节中，我们将为下游自然语言处理应用微调预训练的BERT模型。

小结

·原始的BERT有两个版本，其中基本模型有1.1亿个参数，大模型有3.4亿个参数。

·在预训练BERT之后，我们可以用它来表示单个文本、文本对或其中的任何词元。

·在实验中，同一个词元在不同的上下文中具有不同的BERT表示。这支持BERT表示是上下文敏感的。

练习

1. 在实验中，我们可以看到遮蔽语言模型损失明显高于下一句预测损失。为什么？

2. 将BERT输入序列的最大长度设置为512（与原始BERT模型相同）。使用原始BERT模型的配置，如BERTLARGE。运行此部分时是否遇到错误？为什么?



199 https://discuss.d21.ai/t/5743

---

## 第 721 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.1：预训练文本表示可以通过不同模型架构，放入不同的下游自然语言处理应用（本章重点介绍如何为不同的下游应用设计模型
Context: 然而，本书并不打算全面涵盖所有此类应用。

相反，我们的重点是如何应用深度语言表征学习来解决自然语言处理问题。在给定预训练的文本表示的情况下，本章将探讨两种流行且具有代表性的下游自然语言处理任务：情感分析和自然语言推断，它们分别分析单个文本和文本对之间的关系。 15

自然语言处理：应用

前面我们学习了如何在文本序列中表示词元，并在14节中训练了词元的表示。这样的预训练文本表示可以通过不同模型架构，放入不同的下游自然语言处理任务。

前一章我们提及到一些自然语言处理应用，这些应用没有预训练，只是为了解释深度学习架构。例如，在8节中，我们依赖循环神经网络设计语言模型来生成类似中篇小说的文本。在9节和10节中，我们还设计了基干循环神经网络和注意力机制的机器翻译模型。

然而，本书并不打算全面涵盖所有此类应用。相反，我们的重点是如何应用深度语言表征学习来解决自然语言处理问题。

相反，我们的重点是如何应用深度语言表征学习来解决自然语言处理问题。在给定预训练的文本表示的情况下，本章将探讨两种流行且具有代表性的下游自然语言处理任务：情感分析和自然语言推断，它们分别分析单个文本和文本对之间的关系。

图15.1：预训练文本表示可以通过不同模型架构，放入不同的下游自然语言处理应用（本章重点介绍如何为不同的下游应用设计模型

---

## 第 722 页

如图15.1所述，本章将重点描述然后使用不同类型的深度学习架构（如多层感知机、卷积神经网络、循环神经网络和注意力）设计自然语言处理模型。尽管在图15.1中，可以将任何预训练的文本表示与任何应用的架构相结合，但我们选择了一些具有代表性的组合。具体来说，我们将探索基于循环神经网络和卷积神经网络的流行架构进行情感分析。对于自然语言推断，我们选择注意力和多层感知机来演示如何分析文本对。最后我们介绍了如何为广泛的自然语言处理应用，如在序列级（单文本分类和文本对分类）和词元级（文本标注和问答）上对预训练BERT模型进行微调。作为一个具体的经验案例，我们将针对自然语言推断对BERT进行微调。

正如我们在14.

作为一个具体的经验案例，我们将针对自然语言推断对BERT进行微调。

正如我们在14.8节中介绍的那样，对于广泛的自然语言处理应用，BERT只需要最少的架构更改。然而，这一好处是以微调下游应用的大量BRT参数为代价的。当空间或时间有限时，基十多层感知机、卷积神经网络、循环神经网络和注意力的精心构建的模型更具可行性。下面，我们从情感分析应用开始，分别解读基于循环神经网络和卷积神经网络的模型设计。

15.1 情感分析及数据集

随着在线社交媒体和评论平台的快速发展，大量评论的数据被记录下来。这些数据具有支持决策过程的巨大潜力。

这些数据具有支持决策过程的巨大潜力。情感分析（sentimentanalysis）研究人们在文本中（如产品评论、博客评论和论坛讨论等）“隐藏”的情绪。它在广泛应用于政治（如公众对政策的情绪分析）、金融（如市场情绪分析）和营销（如产品研究和品牌管理）等领域。

由于情感可以被分类为离散的极性或尺度(例如，积极的和消极的)，我们可以将情感分析看作一项文本分类任务，它将可变长度的文本序列转换为固定长度的文本类别。在本章中，我们将使用斯坦福大学的大型电影评论数据集（large movie review dataset）200进行情感分析。它由一个训练集和一个测试集组成，其中包含从IMDb下载的25000个电影评论。

它由一个训练集和一个测试集组成，其中包含从IMDb下载的25000个电影评论。在这两个数据集中，“积极”和“消极”标签的数量相同，表示不同的情感极性。



15.1.1 读取数据集

首先，下载并提取路径../data/aclImdb中的IMDb评论数据集。



(continues on next page)

---

## 第 723 页

接下来，读取训练和测试数据集。每个样本都是一个评论及其标签：1表示“积极”，0表示“消极”。





15.1.2 预处理数据集

将每个单词作为一个词元，过滤掉出现不到5次的单词，我们从训练数据集中创建一个词表。



在词元化之后，让我们绘制评论词元长度的直方图。



(continues on next page)

15.1. 情感分析及数据集

---

## 第 724 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 正如我们所料，评论的长度各不相同。为了每次处理一小批量这样的评论，我们通过截断和填充将每个评论的长度设置为500。这类似于9.5节中对机器翻译数据集的预处理步骤。

[图像描述] part05_cd7d69911ab9845a09288c39b26eb8962f8dfa1f666e990cea5c473c0fcbaeda.jpg

Histogram showing the distribution of review lengths in tokens. The x-axis is labeled “# tokens per review” with tick marks at 0, 200, 400, 600, and 800. The y-axis is labeled “count” with tick marks at 0, 2000, 4000, and 6000. Blue bars form a unimodal, right-skewed distribution: most reviews have roughly 100–200 tokens, with the tallest bar exceeding 6000 counts near that range. Counts decline gradually as token length increases, forming a long tail toward 800+ tokens. The chart communicates that reviews are mostly short, while a smaller number are much longer. No title or source text is visible.

(continued from previous page)





正如我们所料，评论的长度各不相同。为了每次处理一小批量这样的评论，我们通过截断和填充将每个评论的长度设置为500。这类似于9.5节中对机器翻译数据集的预处理步骤。





15.1.3 创建数据迭代器

现在我们可以创建数据迭代器了。在每次迭代中，都会返回一小批量样本。

---

## 第 725 页

15.1.4 整合代码

最后，我们将上述步骤封装到1oad\_data\_imdb函数中。它返回训练和测试数据迭代器以及IMDb评论数据集的词表。



小结

·情感分析研究人们在文本中的情感，这被认为是一个文本分类问题，它将可变长度的文本序列进行转换转换为固定长度的文本类别。

·经过预处理后，我们可以使用词表将IMDb评论数据集加载到数据迭代器中。

练习

1. 我们可以修改本节中的哪些超参数来加速训练情感分析模型?

2. 请实现一个函数来将Amazon reviews201的数据集加载到数据迭代器中进行情感分析。

Discussions202

---

## 第 726 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.2.1:将GloVe送入基于循环神经网络的架构，用于情感分析
Context: 与词相似度和类比任务一样，我们也可以将预先训练的词向量应用于情感分析。由于15.1节中的IMDb评论数据集不是很大，使用在大规模语料库上预训练的文本表示可以减少模型的过拟合。作为图15.2.

作为图15.2.1中所示的具体示例，我们将使用预训练的GloVe模型来表示每个词元，并将这些词元表示送入多层双向循环神经网络以获得文本序列表示，该文本序列表示将被转换为情感分析输出(Maas et al.,2011)。对于相同的下游应用，我们稍后将考虑不同的架构选择。

15.2情感分析：使用循环神经网络

与词相似度和类比任务一样，我们也可以将预先训练的词向量应用于情感分析。由于15.1节中的IMDb评论数据集不是很大，使用在大规模语料库上预训练的文本表示可以减少模型的过拟合。作为图15.2.1中所示的具体示例，我们将使用预训练的GloVe模型来表示每个词元，并将这些词元表示送入多层双向循环神经网络以获得文本序列表示，该文本序列表示将被转换为情感分析输出(Maas et al.,2011)。对于相同的下游应用，我们稍后将考虑不同的架构选择。

图15.2.1:将GloVe送入基于循环神经网络的架构，用于情感分析

15.2.1 使用循环神经网络表示单个文本

在文本分类任务（如情感分析）中，可变长度的文本序列将被转换为固定长度的类别。在下面的BiRNN类中，虽然文本序列的每个词元经由嵌入层（self.embedding）获得其单独的预训练GloVe表示，但是整个序列由双向循环神经网络（self.encoder）编码。更具体地说，双向长短期记忆网络在初始和最终时间步的隐状态（在最后一层）被连结起来作为文本序列的表示。然后，通过一个具有两个输出（“积极”和“消极”）的全连接层（self.decoder)，将此单一文本表示转换为输出类别。



(continues on next page)

---

## 第 727 页

(continued from previous page)



让我们构造一个具有两个隐藏层的双向循环神经网络来表示单个文本以进行情感分析。

---

## 第 728 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 15. 自然语言处理：应用

[图像描述] part05_504ea057d89bd5126b5a645a772408426685df691b11f97b12258e970a33098a.jpg

A line chart showing training metrics over 5 epochs. Axes: x-axis labeled “epoch” (1–5); y-axis unlabeled, ranges 0.0–1.0 in 0.2 increments, with gridlines. Legend: solid blue line “train loss,” dashed magenta line “train acc,” dash-dot green line “test acc.” Train loss starts near 0.60 at epoch 1, falls sharply to about 0.41, then gradually declines to roughly 0.26 by epoch 5. Train accuracy starts near 0.62, rises steeply to about 0.82 by epoch 2, then plateaus around 0.86–0.89. Test accuracy starts near 0.75, rises to about 0.84 and remains slightly below training accuracy near epochs 4–5. The chart illustrates model learning: decreasing training loss and increasing/plateauing accuracy, with a small train–test accuracy gap.

15.2.2 加载预训练的词向量

下面，我们为词表中的单词加载预训练的100维（需要与embed\_size一致）的GloVe嵌入。



打印词表中所有词元向量的形状。





我们使用这些预训练的词向量来表示评论中的词元，并且在训练期间不要更新这些向量。



15.2.3 训练和评估模型

现在我们可以训练双向循环神经网络进行情感分析。







15. 自然语言处理：应用

---

## 第 729 页

我们定义以下函数来使用训练好的模型net预测文本序列的情感。



最后，让我们使用训练好的模型对两个简单的句子进行情感预测。









小结

· 预训练的词向量可以表示文本序列中的各个词元。

·双向循环神经网络可以表示文本序列。例如通过连结初始和最终时间步的隐状态，可以使用全连接的层将该单个文本表示转换为类别。

练习

1. 增加迭代轮数可以提高训练和测试的准确性吗？调优其他超参数怎么样？

2. 使用较大的预训练词向量，例如300维的GloVe嵌入。它是否提高了分类精度？

3.

使用较大的预训练词向量，例如300维的GloVe嵌入。它是否提高了分类精度？

3. 是否可以通过spaCy词元化来提高分类精度?需要安装Spacy(pip install spacy)和英语语言包(python-m spacy download en)。在代码中，首先导入Spacy(import spacy)。然后，加载Spacy英语软件包(spacy\_en = spacy.load('en'))。最后，定义函数def tokenizer(text): return [tok.text for tokin spacy\_en.tokenizer(text)]并替换原来的tokenizer函数。请注意GloVe和spaCy中短语标记的不同形式。例如，短语标记“new york”在GloVe中的形式是“new-york”，而在spaCy词元化之后的形式是“new york”。



203https://discuss.d21.ai/t/5724

---

## 第 730 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.3.1:将GloVe放入卷积神经网络架构进行情感分析
Context: 本节将使用textCNN模型来演示如何设计一个表示单个文本(Kim,2014)的卷积神经网络架构。与图15.2.1中使用带有GloVe预训练的循环神经网络架构进行情感分析相比，图15.3.1中唯一的区别在于架构的选择。

15.3情感分析：使用卷积神经网络

在6节中，我们探讨了使用二维卷积神经网络处理二维图像数据的机制，并将其应用于局部特征，如相邻像素。虽然卷积神经网络最初是为计算机视觉设计的，但它也被广泛用于自然语言处理。简单地说，只要将任何文本序列想象成一维图像即可。通过这种方式，一维卷积神经网络可以处理文本中的局部特征，例如n元语法。

本节将使用textCNN模型来演示如何设计一个表示单个文本(Kim,2014)的卷积神经网络架构。与图15.2.1中使用带有GloVe预训练的循环神经网络架构进行情感分析相比，图15.3.1中唯一的区别在于架构的选择。

图15.3.1:将GloVe放入卷积神经网络架构进行情感分析

15.3.1 一维卷积

在介绍该模型之前，让我们先看看一维卷积是如何工作的。请记住，这只是基于互相关运算的二维卷积的特例。

---

## 第 731 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 15. 自然语言处理：应用 图15.3.2:一维互相关运算。阴影部分是第一个输出元素以及用于输出计算的输入和核张量元素：0×1+1×2=2
Structured table: <table><tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>3</td>
<td rowspan=1 colspan=1>4</td>
<td rowspan=1 colspan=1>5</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>*</td>
<td rowspan=1

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part05_772c0bbaf00452ce09241a8396d9344f8f3769892bc81243b555fe4438accf73.jpg

A diagram of a 1D convolution/cross-correlation operation using boxed arrays. Left input array: **0, 1, 2, 3, 4, 5, 6**, with the first two cells shaded blue. An asterisk separates it from the middle kernel/filter array: **1, 2**, both shaded blue. An equals sign is followed by the output array: **2, 5, 8, 11, 14, 17**, with the first output cell **2** shaded blue. The shading illustrates the first sliding-window calculation: \(0\cdot1 + 1\cdot2 = 2\). Applying the filter **[1, 2]** across the input produces the output values shown. Visible text/OCR consists only of the numbers **0 1 2 3 4 5 6 * 1 2 = 2 5 8 11 14 17** and the symbols **\*** and **=**. The image is educational, demonstrating a convolution/filtering operation in signal processing or neural networks.

[图像描述] part05_fd61830f26c8dd48af054c3f5e22a35d1b5e731d7d4f039f09fb45563a9bf6e6.jpg

The image is a Chinese-labeled diagram of a 2D convolution/cross-correlation operation. Visible labels are **输入** (input), **核** (kernel), and **输出** (output), with a multiplication sign “*” and an equals sign “=”.

The input is a 3×7 grid with rows:  
`2 3 4 5 6 7 8`  
`1 2 3 4 5 6 7`  
`0 1 2 3 4 5 6`

The kernel is a 3×2 grid:  
`-1 -3`  
`3 4`  
`1 2`

The output is a 1×6 row:  
`2 8 14 20 26 32`

Light-blue highlighting in the input marks the first 3×2 patch used with the kernel; the first output value is also highlighted blue. Technically, this illustrates a sliding-window convolution: the kernel is multiplied element-wise with each input patch and summed, producing a feature map. For example, the first output `2` comes from the dot product of the first highlighted patch with the kernel.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 对于任何具有多个通道的一维输入，卷积核需要具有相同数量的输入通道。然后，对于每个通道，对输入的一维张量和卷积核的一维张量执行互相关运算，将所有通道上的结果相加以产生一维输出张量。图15.3.3演示了具有3个输入通道的一维互相关操作。 图15.3.3:具有3个输入通道的一维互相关运算。阴影部分是第一个输出元素以及用于输出计算的输入和核张量元素:2×(−1)+3×(−3)+1×3+2×4+0×1+1×2= 2

rowspan=1 colspan=1>4</td>
<td rowspan=1 colspan=1>5</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>*</td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>2</td>
<td></td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>5</td>
<td rowspan=1 colspan=1>8</td>
<td rowspan=1 colspan=1>11</td>
<td rowspan=1 colspan=1>14</td>
<td rowspan=1 colspan=1>17</td>
</tr>
</table>

<table><tr><td rowspan=1 colspan=1>0</td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>3</td>
<td rowspan=1 colspan=1>4</td>
<td rowspan=1 colspan=1>5</td>
<td rowspan=1 colspan=1>6</td>
<td rowspan=1 colspan=1>*</td>
<td rowspan=1 colspan=1>1</td>
<td rowspan=1 colspan=1>2</td>
<td></td>
<td rowspan=1 colspan=1>2</td>
<td rowspan=1 colspan=1>5</td>
<td rowspan=1 colspan=1>8</td>
<td rowspan=1 colspan=1>11</td>
<td rowspan=1 colspan=1>14</td>
<td rowspan=1 colspan=1>17</td>
</tr>
</table>

图15.3.2:一维互相关运算。阴影部分是第一个输出元素以及用于输出计算的输入和核张量元素：0×1+1×2=2

如图15.3.2中所示，在一维情况下，卷积窗口在输入张量上从左向右滑动。

3.2中所示，在一维情况下，卷积窗口在输入张量上从左向右滑动。在滑动期间，卷积窗口中某个位置包含的输入子张量（例如，图15.3.2中的0和1）和核张量（例如，图15.3.2中的1和2）按元素相乘。这些乘法的总和在输出张量的相应位置给出单个标量值（例如，图15.3.2中的0×1+1×2=2)。

我们在下面的corr1d函数中实现了一维互相关。给定输入张量x和核张量K，它返回输出张量Y。



我们可以从图15.3.2构造输入张量x和核张量K来验证上述一维互相关实现的输出。

我们可以从图15.3.2构造输入张量x和核张量K来验证上述一维互相关实现的输出。





对于任何具有多个通道的一维输入，卷积核需要具有相同数量的输入通道。然后，对于每个通道，对输入的一维张量和卷积核的一维张量执行互相关运算，将所有通道上的结果相加以产生一维输出张量。图15.3.3演示了具有3个输入通道的一维互相关操作。



图15.3.3:具有3个输入通道的一维互相关运算。阴影部分是第一个输出元素以及用于输出计算的输入和核张量元素:2×(−1)+3×(−3)+1×3+2×4+0×1+1×2= 2

我们可以实现多个输入通道的一维互相关运算，并在图15.3.3中验证结果。

---

## 第 732 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 注意，多输入通道的一维互相关等同于单输入通道的二维互相关。举例说明，图15.3.3中的多输入通道一维互相关的等价形式是图15.3.4中的单输入通道二维互相关，其中卷积核的高度必须与输入张量的高度相同。 图15.3.4:具有单个输入通道的二维互相关操作。阴影部分是第一个输出元素以及用于输出计算的输入和内核张量元素: 2×(−1)+ 3×(−3)+ 1×3+ 2×4+0×1+1×2= 2

[图像描述] part05_ff1228527af6f179ae0504d1d3e1a75f002a0bd089521c26b17d3b53e336f634.jpg

The image illustrates a 2D convolution/cross-correlation operation used in neural networks or image processing. Visible Chinese labels: “输入” (Input), “核” (Kernel), and “输出” (Output).

- Input: a 3×7 matrix with rows: 2 3 4 5 6 7 8; 1 2 3 4 5 6 7; 0 1 2 3 4 5 6. The top-left 3×2 region is shaded blue.
- Kernel: a 3×2 matrix: −1 −3; 3 4; 1 2.
- Output: a 1×6 row vector: 2 8 14 20 26 32. The first output value, 2, is shaded blue.

An asterisk (*) between input and kernel and an equals sign (=) before output indicate the computation. The blue highlighted input region corresponds to the blue first output value 2, showing the first kernel window. This demonstrates valid-padding, stride-1 convolution/cross-correlation producing six output values from a 3×7 input and a 3×2 kernel.

注意，多输入通道的一维互相关等同于单输入通道的二维互相关。举例说明，图15.3.3中的多输入通道一维互相关的等价形式是图15.3.4中的单输入通道二维互相关，其中卷积核的高度必须与输入张量的高度相同。



图15.3.4:具有单个输入通道的二维互相关操作。阴影部分是第一个输出元素以及用于输出计算的输入和内核张量元素: 2×(−1)+ 3×(−3)+ 1×3+ 2×4+0×1+1×2= 2

图15.3.2和图15.3.3中的输出都只有一个通道。与 subsec\_multi-output-channels中描述的具有多个输出通道的二维卷积相同，我们也可以为一维卷积指定多个输出通道。

15.3.

15.3.2 最大时间汇聚层

类似地，我们可以使用汇聚层从序列表示中提取最大值，作为跨时间步的最重要特征。textCNN中使用的最大时间汇聚层的工作原理类似于一维全局汇聚(Collobert et al.,2011)。对于每个通道在不同时间步存储值的多通道输入，每个通道的输出是该通道的最大值。请注意，最大时间汇聚允许在不同通道上使用不同数量的时间步。

---

## 第 733 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.3.5: textCNN的模型架构
Context: 3. 使用全连接层将连结后的向量转换为输出类别。Dropout可以用来减少过拟合。 图15.3.5通过一个具体的例子说明了textCNN的模型架构。输入是具有11个词元的句子，其中每个词元由6维向量表示。因此，我们有一个宽度为11的6通道输入。定义两个宽度为2和4的一维卷积核，分别具有4个和5个输出通道。

因此，我们有一个宽度为11的6通道输入。定义两个宽度为2和4的一维卷积核，分别具有4个和5个输出通道。它们产生4个宽度为11-2+1=10的输出通道和5个宽度为11-4+1=8的输出通道。尽管这9个通道的宽度不同，但最大时间汇聚层给出了一个连结的9维向量，该向量最终被转换为用于二元情感预测的2维输出向量。

15.3.3 textCNN模型

使用一维卷积和最大时间汇聚，textCNN模型将单个预训练的词元表示作为输入，然后获得并转换用于下游应用的序列表示。

对于具有由d维向量表示的n个词元的单个文本序列,输入张量的宽度、高度和通道数分别为 $n . 1$ 和dotextCNN模型将输入转换为输出，如下所示：

1. 定义多个一维卷积核，并分别对输入执行卷积运算。具有不同宽度的卷积核可以捕获不同数目的相邻词元之间的局部特征。

2. 在所有输出通道上执行最大时间汇聚层，然后将所有标量汇聚输出连结为向量。

3.

在所有输出通道上执行最大时间汇聚层，然后将所有标量汇聚输出连结为向量。

3. 使用全连接层将连结后的向量转换为输出类别。Dropout可以用来减少过拟合。

图15.3.5: textCNN的模型架构

图15.3.5通过一个具体的例子说明了textCNN的模型架构。输入是具有11个词元的句子，其中每个词元由6维向量表示。因此，我们有一个宽度为11的6通道输入。定义两个宽度为2和4的一维卷积核，分别具有4个和5个输出通道。它们产生4个宽度为11-2+1=10的输出通道和5个宽度为11-4+1=8的输出通道。尽管这9个通道的宽度不同，但最大时间汇聚层给出了一个连结的9维向量，该向量最终被转换为用于二元情感预测的2维输出向量。

---

## 第 734 页

定义模型

我们在下面的类中实现textCNN模型。与15.2节的双向循环神经网络模型相比，除了用卷积层代替循环神经网络层外，我们还使用了两个嵌入层：一个是可训练权重，另一个是固定权重。



让我们创建一个textCNN实例。它有3个卷积层，卷积核宽度分别为3、4和5，均有100个输出通道。



(continues on next page)

---

## 第 735 页

加载预训练词向量

与15.2节相同，我们加载预训练的100维GloVe嵌入作为初始化的词元表示。这些词元表示（嵌入权重)在embedding中将被训练，在constant\_embedding中将被固定。





训练和评估模型

现在我们可以训练textCNN模型进行情感分析。

---

## 第 736 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 下面，我们使用训练好的模型来预测两个简单句子的情感。

[图像描述] part05_d87192fe7fc8690812dfdfa047d4e5fe728e714b9ca35e012a86737b3a173ff8.jpg

Line chart showing model training over 5 epochs. Axes: x-axis labeled “epoch” with ticks 1–5; y-axis from 0.0 to 1.0 in 0.2 increments. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Trends: train loss falls from about 0.52 at epoch 1 to near 0.05–0.06 by epoch 5. Train accuracy rises from about 0.75 to near 0.99. Test accuracy rises early from about 0.83 to roughly 0.86–0.87, then plateaus and ends slightly lower, around 0.85. The widening gap between high train accuracy and plateaued test accuracy suggests possible overfitting.

下面，我们使用训练好的模型来预测两个简单句子的情感。









小结

• 一维卷积神经网络可以处理文本中的局部特征，例如n元语法。

· 多输入通道的一维互相关等价于单输入通道的二维互相关。

· 最大时间汇聚层允许在不同通道上使用不同数量的时间步长。

• textCNN模型使用一维卷积层和最大时间汇聚层将单个词元表示转换为下游应用输出。

练习

1. 调整超参数，并比较15.2节中用于情感分析的架构和本节中用于情感分析的架构，例如在分类精度和计算效率方面。

2. 请试着用15.2节练习中介绍的方法进一步提高模型的分类精度。

3. 在输入表示中添加位置编码。它是否提高了分类的精度?

Discussions204

---

## 第 737 页

15.4 自然语言推断与数据集

在15.1节中，我们讨论了情感分析问题。这个任务的目的是将单个文本序列分类到预定义的类别中，例如一组情感极性中。然而，当需要决定一个句子是否可以从另一个句子推断出来，或者需要通过识别语义等价的句子来消除句子间冗余时，知道如何对一个文本序列进行分类是不够的。相反，我们需要能够对成对的文本序列进行推断。

15.4.1 自然语言推断

自然语言推断（natural language inference）主要研究假设（hypothesis）是否可以从前提（premise）中推断出来，其中两者都是文本序列。换言之，自然语言推断决定了一对文本序列之间的逻辑关系。这类关系通常分为三种类型：

• 蕴涵(entailment)：假设可以从前提中推断出来。

这类关系通常分为三种类型：

• 蕴涵(entailment)：假设可以从前提中推断出来。

·矛盾（contradiction)：假设的否定可以从前提中推断出来。

•中性（neutral)：所有其他情况。

自然语言推断也被称为识别文本蕴涵任务。例如，下面的一个文本对将被贴上“蕴涵”的标签，因为假设中的“表白”可以从前提中的“拥抱”中推断出来。

前提：两个女人拥抱在一起。

假设：两个女人在示爱。

下面是一个“矛盾”的例子，因为“运行编码示例”表示“不睡觉”，而不是“睡觉”。

前提：一名男子正在运行Dive Into Deep Learning的编码示例。

假设：该男子正在睡觉。

前提：一名男子正在运行Dive Into Deep Learning的编码示例。

假设：该男子正在睡觉。

第三个例子显示了一种“中性”关系，因为“正在为我们表演”这一事实无法推断出“出名”或“不出名”。

前提：音乐家们正在为我们表演。

假设：音乐家很有名。

自然语言推断一直是理解自然语言的中心话题。它有着广泛的应用，从信息检索到开放领域的问答。为了研究这个问题，我们将首先研究一个流行的自然语言推断基准数据集。

15.4.2 斯坦福自然语言推断（SNLI）数据集

斯坦福自然语言推断语料库(Stanford Natural Language Inference，SNLI)是由500000多个带标签的英语句子对组成的集合(Bowman et al., 2015)。我们在路径../data/snli\_1.

, 2015)。我们在路径../data/snli\_1.0中下载并存储提取的SNLI数据集。

---

## 第 738 页

读取数据集

原始的SNLI数据集包含的信息比我们在实验中真正需要的信息丰富得多。因此，我们定义函数read\_snli以仅提取数据集的一部分，然后返回前提、假设及其标签的列表。



现在让我们打印前3对前提和假设，以及它们的标签（“0”“1”和“2”分别对应于“蕴涵”“矛盾”和“中性”)。



(continues on next page)

---

## 第 739 页

(continued from previous page)





训练集约有550000对，测试集约有10000对。下面显示了训练集和测试集中的三个标签“蕴涵”“矛盾”和“中性”是平衡的。





定义用于加载数据集的类

下面我们来定义一个用于加载SNLI数据集的类。类构造函数中的变量num\_steps指定文本序列的长度，使得每个小批量序列将具有相同的形状。换句话说，在较长序列中的前num\_steps个标记之后的标记被截断，而特殊标记“<pad>”将被附加到较短的序列后，直到它们的长度变为num\_steps。通过实现\_\_getitem\_\_功能，我们可以任意访问带有索引idx的前提、假设和标签。



(continues on next page)

---

## 第 740 页

(continued from previous page)



整合代码

现在，我们可以调用read\_snli函数和SNLIDataset类来下载SNLI数据集，并返回训练集和测试集的DataLoader实例，以及训练集的词表。值得注意的是，我们必须使用从训练集构造的词表作为测试集的词表。因此，在训练集中训练的模型将不知道来自测试集的任何新词元。

---

## 第 741 页

在这里，我们将批量大小设置为128时，将序列长度设置为50，并调用1oad\_data\_snli函数来获取数据迭代器和词表。然后我们打印词表大小。







现在我们打印第一个小批量的形状。与情感分析相反，我们有分别代表前提和假设的两个输入X[0]和X[1]。

小结

·自然语言推断研究“假设”是否可以从“前提”推断出来，其中两者都是文本序列。

·在自然语言推断中，前提和假设之间的关系包括蕴涵关系、矛盾关系和中性关系。

·斯坦福自然语言推断（SNLI）语料库是一个比较流行的自然语言推断基准数据集。

练习

1. 机器翻译长期以来一直是基于翻译输出和翻译真实值之间的表面n元语法匹配来进行评估的。可以设计一种用自然语言推断来评价机器翻译结果的方法吗？

2. 我们如何更改超参数以减小词表大小？

---

## 第 742 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.5.1:将预训练GloVe送入基于注意力和MLP的自然语言推断架构
Context: 我们在15.4节中介绍了自然语言推断任务和SNLI数据集。鉴于许多模型都是基于复杂而深度的架构，Parikh等人提出用注意力机制解决自然语言推断问题，并称之为“可分解注意力模型”(Parikh et al.,2016)。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.5.2: 利用注意力机制进行自然语言推断
Context: 与保留前提和假设中词元的顺序相比，我们可以将一个文本序列中的词元与另一个文本序列中的每个词元对齐，然后比较和聚合这些信息，以预测前提和假设之间的逻辑关系。

与机器翻译中源句和目标句之间的词元对齐类似，前提和假设之间的词元对齐可以通过注意力机制灵活地完成。 图15.5.2描述了使用注意力机制的自然语言推断方法。从高层次上讲，它由三个联合训练的步骤组成：对齐、

,2016)。这使得模型没有循环层或卷积层，在SNLI数据集上以更少的参数实现了当时的最佳结果。本节将描述并实现这种基于注意力的自然语言推断方法（使用MLP)，如图15.5.1中所述。 15.5.1 模型

15.5 自然语言推断：使用注意力

我们在15.4节中介绍了自然语言推断任务和SNLI数据集。鉴于许多模型都是基于复杂而深度的架构，Parikh等人提出用注意力机制解决自然语言推断问题，并称之为“可分解注意力模型”(Parikh et al.,2016)。这使得模型没有循环层或卷积层，在SNLI数据集上以更少的参数实现了当时的最佳结果。本节将描述并实现这种基于注意力的自然语言推断方法（使用MLP)，如图15.5.1中所述。

图15.5.1:将预训练GloVe送入基于注意力和MLP的自然语言推断架构

15.5.

5.1中所述。

图15.5.1:将预训练GloVe送入基于注意力和MLP的自然语言推断架构

15.5.1 模型

与保留前提和假设中词元的顺序相比，我们可以将一个文本序列中的词元与另一个文本序列中的每个词元对齐，然后比较和聚合这些信息，以预测前提和假设之间的逻辑关系。与机器翻译中源句和目标句之间的词元对齐类似，前提和假设之间的词元对齐可以通过注意力机制灵活地完成。

图15.5.2: 利用注意力机制进行自然语言推断

图15.5.2描述了使用注意力机制的自然语言推断方法。从高层次上讲，它由三个联合训练的步骤组成：对齐、

---

## 第 743 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
e _ { i j } = f ( \mathbf { a } _ { i } ) ^ { \top } f ( \mathbf { b } _ { j } ) ,\tag{15.5.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\beta _ { i } = \sum _ { j = 1 } ^ { n } \frac { \exp ( e _ { i j } ) } { \sum _ { k = 1 } ^ { n } \exp ( e _ { i k } ) } \mathbf { b } _ { j } .\tag{15.5.2}
$$

比较和汇总。我们将在下面一步一步地对它们进行说明。



注意（Attending）

第一步是将一个文本序列中的词元与另一个序列中的每个词元对齐。假设前提是“我确实需要睡眠”，假设是“我累了”。由于语义上的相似性，我们不妨将假设中的“我”与前提中的“我”对齐，将假设中的“累”与前提中的“睡眠”对齐。同样，我们可能希望将前提中的“我”与假设中的“我”对齐，将前提中的“需要”和“睡眠”与假设中的“累”对齐。请注意，这种对齐是使用加权平均的“软”对齐，其中理想情况下较大的权重与要对齐的词元相关联。为了便于演示，图15.5.

为了便于演示，图15.5.2以“硬”对齐的方式显示了这种对齐方式。

现在，我们更详细地描述使用注意力机制的软对齐。用 $\mathbf { A } = ( \mathbf { a } _ { 1 } , \ldots , \mathbf { a } _ { m } ) \# \mathbb { H } \mathbf { B } = ( \mathbf { b } _ { 1 } , \ldots , \mathbf { b } _ { n } )$ 表示前提和假设，其词元数量分别为 $m \Re \mathbb { I } n$ ，其中 $\mathbf { a } _ { i } , \mathbf { b } _ { j } \in \mathbb { R } ^ { d } ( i = 1 , \ldots , m , j = 1 , \ldots , n )$ 是d维的词向量。

\ldots , m , j = 1 , \ldots , n )$ 是d维的词向量。对于软对齐，我们将注意力权重 $e _ { i j } \in$ R计算为：

$$
e _ { i j } = f ( \mathbf { a } _ { i } ) ^ { \top } f ( \mathbf { b } _ { j } ) ,\tag{15.5.1}
$$

其中函数f是在下面的mlp函数中定义的多层感知机。输出维度f由mlp的num\_hiddens参数指定。

5.1}
$$

其中函数f是在下面的mlp函数中定义的多层感知机。输出维度f由mlp的num\_hiddens参数指定。



值得注意的是，在(15.5.1)中，f分别输入ai和) $\mathbf { b } _ { j } ,$ 而不是将它们一对放在一起作为输入。这种分解技巧导致f只有 $m + n$ 个次计算(线性复杂度)，而不是mn次计算（二次复杂度）

对(15.5.1)中的注意力权重进行规范化，我们计算假设中所有词元向量的加权平均值，以获得假设的表示，该假设与前提中索引i的词元进行软对齐：

$$
\beta _ { i } = \sum _ { j = 1 } ^ { n } \frac { \exp ( e _ { i j } ) } { \sum _ { k = 1 } ^ { n } \exp ( e _ { i k } ) } \mathbf { b } _ { j } .\tag{15.5.2}
$$

---

## 第 744 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { v } _ { A , i } = g ( [ \mathbf { a } _ { i } , \beta _ { i } ] ) , i = 1 , \ldots , m } \\
 { \mathbf { v } _ { B , j } = g ( [ \mathbf { b } _ { j } , \alpha _ { j } ] ) , j = 1 , \ldots , n . } \end{array}\tag{15.5.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\pmb { \alpha } _ { j } = \sum _ { i = 1 } ^ { m } \frac { \exp ( e _ { i j } ) } { \sum _ { k = 1 } ^ { m } \exp ( e _ { k j } ) } \pmb { \alpha } _ { i } .\tag{15.5.3}
$$

同样，我们计算假设中索引为j的每个词元与前提词元的软对齐：

$$
\pmb { \alpha } _ { j } = \sum _ { i = 1 } ^ { m } \frac { \exp ( e _ { i j } ) } { \sum _ { k = 1 } ^ { m } \exp ( e _ { k j } ) } \pmb { \alpha } _ { i } .\tag{15.5.3}
$$

下面，我们定义Attend类来计算假设（beta）与输入前提A的软对齐以及前提（alpha）与输入假设B的软对齐。



比较

在下一步中，我们将一个序列中的词元与与该词元软对齐的另一个序列进行比较。请注意，在软对齐中，一个序列中的所有词元（尽管可能具有不同的注意力权重）将与另一个序列中的词元进行比较。为便于演示，图15.5.2对词元以硬的方式对齐。

为便于演示，图15.5.2对词元以硬的方式对齐。例如，上述的注意（attending）步骤确定前提中的“need”和“sleep”都与假设中的“tired”对齐，则将对“疲倦-需要睡眠”进行比较。

在比较步骤中，我们将来自一个序列的词元的连结（运算符 $\dot { \left[ \cdot , \cdot \right] } )$ 和来自另一序列的对齐的词元送入函数 $\ell g$ (一个多层感知机)：

$$
\begin{array} { r } { \mathbf { v } _ { A , i } = g ( [ \mathbf { a } _ { i } , \beta _ { i } ] ) , i = 1 , \ldots , m } \\
 { \mathbf { v } _ { B , j } = g ( [ \mathbf { b } _ { j } , \alpha _ { j } ] ) , j = 1 , \ldots , n . }

j } = g ( [ \mathbf { b } _ { j } , \alpha _ { j } ] ) , j = 1 , \ldots , n . } \end{array}\tag{15.5.4}
$$

在(15.5.4)中， $\mathbf { v } _ { A , : }$ 是指，所有假设中的词元与前提中词元i软对齐，再与词元i的比较；而 ${ \bar { \prime } } _ { B , j }$ 是指，所有前提中的词元与假设中词元i软对齐，再与词元i的比较。下面的Compare个类定义了比较步骤。



(continues on next page)

---

## 第 745 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { v } _ { A } = \sum _ { i = 1 } ^ { m } \mathbf { v } _ { A , i } , \quad \mathbf { v } _ { B } = \sum _ { j = 1 } ^ { n } \mathbf { v } _ { B , j } .\tag{15.5.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \hat { \mathbf { y } } } = h ( [ \mathbf { v } _ { A } , \mathbf { v } _ { B } ] ) .\tag{15.5.6}
$$

(continued from previous page)

聚合

现在我们有两组比较向量 $\mathbf { v } _ { A , i } \ ( i = 1 , \dots , m )$ 和 ${ \bf v } _ { B , j } ~ ( j = 1 , \ldots , n )$ 。在最后一步中，我们将聚合这些信息以推断逻辑关系。我们首先求和这两组比较向量：

$$
\mathbf { v } _ { A } = \sum _ { i = 1 } ^ { m } \mathbf { v } _ { A , i } , \quad \mathbf { v } _ { B } = \sum _ { j = 1 } ^ { n } \mathbf { v } _ { B , j } .\tag{15.5.5}
$$

接下来，我们将两个求和结果的连结提供给函数h（一个多层感知机)，以获得逻辑关系的分类结果：

$$
{ \hat { \mathbf { y } } } = h ( [ \mathbf { v } _ { A } , \mathbf { v } _ { B } ] ) .\tag{15.5.

\mathbf { v } _ { B } ] ) .\tag{15.5.6}
$$

聚合步骤在以下Aggregate类中定义。

---

## 第 746 页

整合代码

通过将注意步骤、比较步骤和聚合步骤组合在一起，我们定义了可分解注意力模型来联合训练这三个步骤。



15.5.2 训练和评估模型

现在，我们将在SNLI数据集上对定义好的可分解注意力模型进行训练和评估。我们从读取数据集开始。

读取数据集

我们使用15.4节中定义的函数下载并读取SNLI数据集。批量大小和序列长度分别设置为256和50。

---

## 第 747 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 15.5. 自然语言推断：使用注意力

[图像描述] part05_e9a194f69c539634b2ea40e039ee9c68c7ead5299471dc33d4a84468f339c4c6.jpg

A line chart showing training and test metrics over 4 epochs. The x-axis is labeled “epoch” with ticks from 1.0 to 4.0 in 0.5 increments; the y-axis ranges from 0.0 to 1.0 with 0.2 increments and gridlines.

Legend:
- Solid blue line: “train loss”
- Dashed magenta line: “train acc”
- Dash-dot green line: “test acc”

Trends: “train loss” begins near 0.70, drops sharply to about 0.60 near epoch 1.1, then declines in steps to about 0.49 by epoch 4. “train acc” starts near 0.70, rises to about 0.76, and gradually increases to about 0.80. “test acc” starts near 0.79, rises to about 0.83 by epoch 4, remaining above “train acc” throughout. The chart illustrates model learning performance across epochs, with loss decreasing and accuracy improving.

创建模型

我们使用预训练好的100维GloVe嵌入来表示输入词元。我们将向量a和b在(15.5.1)中的维数预定义为100。(15.5.1)中的函数f和(15.5.4)中的函数g的输出维度被设置为200.然后我们创建一个模型实例，初始化它的参数，并加载GloVe嵌入来初始化输入词元的向量。



训练和评估模型

与12.5节中接受单一输入（如文本序列或图像）的split\_batch函数不同，我们定义了一个split\_batch\_multi\_inputs函数以小批量接受多个输入，如前提和假设。

现在我们可以在SNLI数据集上训练和评估模型。

---

## 第 748 页

使用模型

最后，定义预测函数，输出一对前提和假设之间的逻辑关系。



我们可以使用训练好的模型来获得对示例句子的自然语言推断结果。





小结

·可分解注意模型包括三个步骤来预测前提和假设之间的逻辑关系：注意、比较和聚合。

·通过注意力机制，我们可以将一个文本序列中的词元与另一个文本序列中的每个词元对齐，反之亦然。这种对齐是使用加权平均的软对齐，其中理想情况下较大的权重与要对齐的词元相关联。

·在计算注意力权重时，分解技巧会带来比二次复杂度更理想的线性复杂度。

·我们可以使用预训练好的词向量作为下游自然语言处理任务（如自然语言推断）的输入表示。

练习

1.

使用其他超参数组合训练模型，能在测试集上获得更高的准确度吗?

2. 自然语言推断的可分解注意模型的主要缺点是什么？

3. 假设我们想要获得任何一对句子的语义相似级别(例如，0～1之间的连续值)。我们应该如何收集和标注数据集？请尝试设计一个有注意力机制的模型。

---

## 第 749 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.6.1：微调BERT用于单文本分类应用，如情感分析和测试语言可接受性（这里假设输入的单个文本有六个词元)
Context: 单文本分类将单个文本序列作为输入，并输出其分类结果。除了我们在这一章中探讨的情感分析之外，语言可接受性语料库（Corpus of Linguistic Acceptability，COLA）也是一个单文本分类的数据集，它的要求判断给定的句子在语法上是否可以接受。(Warstadt et al., 2019)。例如，“I should study.

”是可以接受的，但是“I should studying.

”不是可以接受的。 14.8节描述了BERT的输入表示。BERT输入序列明确地表示单个文本和文本对，其中特殊分类标记“<cls>”用于序列分类，而特殊分类标记“<sep>”标记单个文本的结束或分隔成对文本。如图15.6.1所示，在单文本分类应用中，特殊分类标记“<cls>”的BERT表示对整个输入文本序列的信息进行编码。作为输入单个文本的表示，它将被送入到由全连接（稠密）层组成的小多层感知机中，以输出所有离散标签值的分布。

15.6 针对序列级和词元级应用微调BERT

在本章的前几节中，我们为自然语言处理应用设计了不同的模型，例如基于循环神经网络、卷积神经网络、注意力和多层感知机。这些模型在有空间或时间限制的情况下是有帮助的，但是，为每个自然语言处理任务精心设计一个特定的模型实际上是不可行的。在14.8节中，我们介绍了一个名为BERT的预训练模型，该模型可以对广泛的自然语言处理任务进行最少的架构更改。一方面，在提出时，BERT改进了各种自然语言处理任务的技术水平。另一方面，正如在14.10节中指出的那样，原始BERT模型的两个版本分别带有1.1亿和3.4亿个参数。因此，当有足够的计算资源时，我们可以考虑为下游自然语言处理应用微调BERT。

1亿和3.4亿个参数。因此，当有足够的计算资源时，我们可以考虑为下游自然语言处理应用微调BERT。

下面，我们将自然语言处理应用的子集概括为序列级和词元级。在序列层次上，介绍了在单文本分类任务和文本对分类（或回归）任务中，如何将文本输入的BRT表示转换为输出标签。在词元级别，我们将简要介绍新的应用，如文本标注和问答，并说明BERT如何表示它们的输入并转换为输出标签。在微调期间，不同应用之间的BERT所需的“最小架构更改”是额外的全连接层。在下游应用的监督学习期间，额外层的参数是从零开始学习的，而预训练BERT模型中的所有参数都是微调的。

15.6.1 单文本分类

单文本分类将单个文本序列作为输入，并输出其分类结果。

15.6.1 单文本分类

单文本分类将单个文本序列作为输入，并输出其分类结果。除了我们在这一章中探讨的情感分析之外，语言可接受性语料库（Corpus of Linguistic Acceptability，COLA）也是一个单文本分类的数据集，它的要求判断给定的句子在语法上是否可以接受。(Warstadt et al., 2019)。例如，“I should study.”是可以接受的，但是“I should studying.

(Warstadt et al., 2019)。例如，“I should study.”是可以接受的，但是“I should studying.”不是可以接受的。

图15.6.1：微调BERT用于单文本分类应用，如情感分析和测试语言可接受性（这里假设输入的单个文本有六个词元)

14.8节描述了BERT的输入表示。BERT输入序列明确地表示单个文本和文本对，其中特殊分类标记“<cls>”用于序列分类，而特殊分类标记“<sep>”标记单个文本的结束或分隔成对文本。如图15.6.1所示，在单文本分类应用中，特殊分类标记“<cls>”的BERT表示对整个输入文本序列的信息进行编码。作为输入单个文本的表示，它将被送入到由全连接（稠密）层组成的小多层感知机中，以输出所有离散标签值的分布。

---

## 第 750 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.6.2:文本对分类或回归应用的BERT微调，如自然语言推断和语义文本相似性（假设输入文本对分别有两个词元和三个词元)
Context: · “A woman is dancing.”（一个女人在跳舞。)，“A man is talking.

”（一个女人在跳舞。)，“A man is talking.”(“一个人在说话。”)，0.000分。 与图15.6.1中的单文本分类相比，图15.6.2中的文本对分类的BERT微调在输入表示上有所不同。对于文本对回归任务(如语义文本相似性)，可以应用细微的更改，例如输出连续的标签值和使用均方损失：它们在回归中很常见。

15.6.2 文本对分类或回归

在本章中，我们还研究了自然语言推断。它属于文本对分类，这是一种对文本进行分类的应用类型。

以一对文本作为输入但输出连续值，语义文本相似度是一个流行的“文本对回归”任务。这项任务评估句子的语义相似度。例如，在语义文本相似度基准数据集（Semantic Textual Similarity Benchmark）中，句子对的相似度得分是从0（无语义重叠）到5（语义等价）的分数区间(Cer etal.,2017)。我们的目标是预测这些分数。来自语义文本相似性基准数据集的样本包括(句子1，句子2，相似性得分)：

• “A plane is taking off.”(“一架飞机正在起飞。”)，“An air plane is taking off.”(“一架飞机正在起飞。”)，5.000分;

• “A woman is eating something.

”(“一架飞机正在起飞。”)，5.000分;

• “A woman is eating something.”(“一个女人在吃东西。”)，“A woman is eating meat.”(“一个女人在吃肉。”)，3.000分；

· “A woman is dancing.”（一个女人在跳舞。)，“A man is talking.”(“一个人在说话。”)，0.000分。

图15.6.2:文本对分类或回归应用的BERT微调，如自然语言推断和语义文本相似性（假设输入文本对分别有两个词元和三个词元)

与图15.6.1中的单文本分类相比，图15.6.2中的文本对分类的BERT微调在输入表示上有所不同。对于文本对回归任务(如语义文本相似性)，可以应用细微的更改，例如输出连续的标签值和使用均方损失：它们在回归中很常见。

15.6.

15.6.3 文本标注

现在让我们考虑词元级任务，比如文本标注(texttagging)，其中每个词元都被分配了一个标签。在文本标注任务中，词性标注为每个单词分配词性标记（例如，形容词和限定词）。根据单词在句子中的作用。如，在Penn树库II标注集中，句子“John Smiths car is new”应该被标记为“NNP（名词，专有单数）NNP POS（所有格结尾）NN（名词，单数或质量）VB（动词，基本形式）J（形容词）”。

---

## 第 751 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.6.4:对问答进行BERT微调（假设输入文本对分别有两个和三个词元）
Context: 作为另一个词元级应用，问答反映阅读理解能力。例如，斯坦福问答数据集（Stanford Question AnsweringDataset，SQuAD v1.1）由阅读段落和问题组成，其中每个问题的答案只是段落中的一段文本（文本片段）(Rajpurkar et al., 2016)。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.6.3:文本标记应用的BERT微调，如词性标记。假设输入的单个文本有六个词元。
Context: 15.

自然语言处理：应用 图15.6.3中说明了文本标记应用的BERT微调。与图15.6.1相比，唯一的区别在于，在文本标注中，输入文本的每个词元的BERT表示被送到相同的额外全连接层中，以输出词元的标签，例如词性标签。

, 2016)。举个例子，考虑一段话：“Some experts report that a mask’s efficacy is inconclu-sive.However,mask makers insist that their products,such as N95 respirator masks,can guard against thevirus.”（“一些专家报告说面罩的功效是不确定的。然而，口罩制造商坚持他们的产品，如N95口罩，可以预防病毒。”)还有一个问题“Who say that N95 respirator masks can guard against the virus?”(“谁说N95口罩可以预防病毒?”)。答案应该是文章中的文本片段“mask makers”(“口罩制造商”)。因此，SQu

图15.6.3:文本标记应用的BERT微调，如词性标记。假设输入的单个文本有六个词元。

图15.6.3中说明了文本标记应用的BERT微调。与图15.6.1相比，唯一的区别在于，在文本标注中，输入文本的每个词元的BERT表示被送到相同的额外全连接层中，以输出词元的标签，例如词性标签。

15.6.4 问答

作为另一个词元级应用，问答反映阅读理解能力。例如，斯坦福问答数据集（Stanford Question AnsweringDataset，SQuAD v1.1）由阅读段落和问题组成，其中每个问题的答案只是段落中的一段文本（文本片段）(Rajpurkar et al., 2016)。举个例子，考虑一段话：“Some experts report that a mask’s efficacy is inconclu-sive.However,mask makers insist that their products,such as N95 respirator masks,can guard against thevirus.

”（“一些专家报告说面罩的功效是不确定的。然而，口罩制造商坚持他们的产品，如N95口罩，可以预防病毒。”)还有一个问题“Who say that N95 respirator masks can guard against the virus?”(“谁说N95口罩可以预防病毒?”)。答案应该是文章中的文本片段“mask makers”(“口罩制造商”)。因此，SQuAD v1.1的目标是在给定问题和段落的情况下预测段落中文本片段的开始和结束。

图15.6.4:对问答进行BERT微调（假设输入文本对分别有两个和三个词元）

为了微调BERT进行问答，在BERT的输入中，将问题和段落分别作为第一个和第二个文本序列。为了预测文本片段开始的位置，相同的额外的全连接层将把来自位置i的任何词元的BERT表示转换成标量分数 $.

s _ { i \circ }$ 文章中所有词元的分数还通过softmax转换成概率分布，从而为文章中的每个词元位置i分配作为文本片段开始的概率 $\dot { p } _ { i } { \mathrm { ~ } }$ 。预测文本片段的结束与上面相同，只是其额外的全连接层中的参数与用于预测开始位置的参数无关。当预测结束时，位置i的词元由相同的全连接层变换成标量分数 $\dot { e } _ { i \mathsf { c } }$ 图15.6.4描述了用于问答的微调BERT。

---

## 第 752 页

对于问答，监督学习的训练目标就像最大化真实值的开始和结束位置的对数似然一样简单。当预测片段时，我们可以计算从位置到位置的有效片段的分数 $s _ { i } + e _ { j } ( i \leq j )$ ，并输出分数最高的跨度。

小结

· 对于序列级和词元级自然语言处理应用，BERT只需要最小的架构改变(额外的全连接层)，如单个文本分类（例如，情感分析和测试语言可接受性）、文本对分类或回归（例如，自然语言推断和语义文本相似性）、文本标记（例如，词性标记）和问答。

·在下游应用的监督学习期间，额外层的参数是从零开始学习的，而预训练BERT模型中的所有参数都是微调的。

练习

1.

让我们为新闻文章设计一个搜索引擎算法。当系统接收到查询（例如，“冠状病毒爆发期间的石油行业”）时，它应该返回与该查询最相关的新闻文章的排序列表。假设我们有一个巨大的新闻文章池和大量的查询。为了简化问题，假设为每个查询标记了最相关的文章。如何在算法设计中应用负采样（见14.2.1节）和BERT?

2. 我们如何利用BERT来训练语言模型？

3.

2. 我们如何利用BERT来训练语言模型？

3. 我们能在机器翻译中利用BERT吗？

Discussions207

15.7 自然语言推断：微调BERT

在本章的前面几节中，我们已经为SNLI数据集（15.4节）上的自然语言推断任务设计了一个基于注意力的结构（15.5节）。现在，我们通过微调BERT来重新审视这项任务。正如在15.6节中讨论的那样，自然语言推断是一个序列级别的文本对分类问题，而微调BERT只需要一个额外的基于多层感知机的架构，如图15.7.1中所示。

207https://discuss.d21.ai/t/5729

---

## 第 753 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图15.7.1:将预训练BERT提供给基于多层感知机的自然语言推断架构
Context: 15. 自然语言处理：应用 本节将下载一个预训练好的小版本的BERT，然后对其进行微调，以便在SNLI数据集上进行自然语言推断。

图15.7.1:将预训练BERT提供给基于多层感知机的自然语言推断架构

本节将下载一个预训练好的小版本的BERT，然后对其进行微调，以便在SNLI数据集上进行自然语言推断。



15.7.1 加载预训练的BERT

我们已经在14.9节和14.10节WikiText-2数据集上预训练BERT（请注意，原始的BERT模型是在更大的语料库上预训练的)。正如在14.10节中所讨论的，原始的BERT模型有数以亿计的参数。在下面，我们提供了两个版本的预训练的BERT：“bert.base”与原始的BERT基础模型一样大，需要大量的计算资源才能进行微调，而“bert.small”是一个小版本，以便于演示。

两个预训练好的BERT模型都包含一个定义词表的“vocab.json”文件和一个预训练参数的“pre-trained.params”文件。我们实现了以下1oad\_pretrained\_model函数来加载预先训练好的BERT参数。



(continues on next page)

---

## 第 754 页

(continued from previous page)



为了便于在大多数机器上演示，我们将在本节中加载和微调经过预训练BERT的小版本（“bert.small”）。在练习中，我们将展示如何微调大得多的“bert.base”以显著提高测试精度。





15.7.2 微调BERT的数据集

对于SNLI数据集的下游任务自然语言推断，我们定义了一个定制的数据集类SNLIBERTDataset。在每个样本中，前提和假设形成一对文本序列，并被打包成一个BERT输入序列，如图15.6.2所示。回想14.8.4节，片段索引用于区分BERT输入序列中的前提和假设。利用预定义的BERT输入序列的最大长度(max\_1en)，持续移除输入文本对中较长文本的最后一个标记，直到满足max\_1en。为了加速生成用于微调BERT的SNLI数据集，我们使用4个工作进程并行生成训练或测试样本。

(continues on next page)

15. 自然语言处理：应用

---

## 第 755 页

(continued from previous page)



(continues on next page)

---

## 第 756 页

下载完SNLI数据集后，我们通过实例化SNLIBERTDataset类来生成训练和测试样本。这些样本将在自然语言推断的训练和测试期间进行小批量读取。





15.7.3 微调BERT

如图15.6.2所示，用于自然语言推断的微调BERT只需要一个额外的多层感知机，该多层感知机由两个全连接层组成(请参见下面BERTClassifier类中的self.hidden和self.output)。这个多层感知机将特殊的“<cls>”词元的BERT表示进行了转换，该词元同时编码前提和假设的信息为自然语言推断的三个输出：蕴涵、矛盾和中性。

在下文中，预训练的BERT模型bert被送到用于下游应用的BERTClassifier实例net中。在BERT微调的常见实现中，只有额外的多层感知机（net.output）的输出层的参数将从零开始学习。预训练BERT编码器（net.encoder）和额外的多层感知机的隐藏层（net.hidden）的所有参数都将进行微调。

---

## 第 757 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part05_2f3dd1ba829172ed4253551a5c4d8516c71824350ad25d77a2431b56581b1260.jpg

A line chart titled by its axes, not a separate title: x-axis label “epoch” with ticks 1–5; y-axis has no label, with ticks 0.0–1.0 at 0.2 intervals and gridlines. Legend entries: “train loss” (solid blue line), “train acc” (dashed magenta line), “test acc” (dash-dot green line).

Main subject: learning curves over five epochs. The blue train-loss line starts near 0.80 at epoch 1, falls in a stepwise pattern to about 0.66, then drops to roughly 0.60, 0.56, and 0.52 at successive epochs, ending near 0.52. The magenta train-accuracy line starts near 0.64, rises to about 0.71 early, then gradually reaches about 0.80. The green test-accuracy line starts near 0.70 and rises to about 0.79–0.80, tracking and slightly exceeding train accuracy early before converging. Technical meaning: the model’s training loss decreases and both train/test accuracy improve and plateau, indicating convergence by epoch 5.

回想一下，在14.8节中，MaskLM类和NextSentencePred类在其使用的多层感知机中都有一些参数。这些参数是预训练BERT模型bert中参数的一部分，因此是net中的参数的一部分。然而，这些参数仅用于计算预训练过程中的遮蔽语言模型损失和下一句预测损失。这两个损失函数与微调下游应用无关，因此当BERT微调时，MaskLM和NextSentencePred中采用的多层感知机的参数不会更新(陈旧的，staled)。

为了允许具有陈旧梯度的参数，标志ignore\_stale\_grad=True在step函数d21.train\_batch\_ch13中被设置。我们通过该函数使用SNLI的训练集（train\_iter）和测试集（test\_iter）对net模型进行训练和评估。由于计算资源有限，训练和测试精度可以进一步提高：我们把对它的讨论留在练习中。

小结

· 我们可以针对下游应用对预训练的BERT模型进行微调，例如在SNLI数据集上进行自然语言推断。

·在微调过程中，BERT模型成为下游应用模型的一部分。仅与训练前损失相关的参数在微调期间不会更新。

---

## 第 758 页

练习

1. 如果您的计算资源允许，请微调一个更大的预训练BERT模型，该模型与原始的BERT基础模型一样大。修改load\_pretrained\_model函数中的参数设置:将“bert.small”替换为“bert.base”，将num\_hiddens=256、ffn\_num\_hiddens=512、num\_heads=4和num\_layers=2的值分别增加到768、3072、12和12。通过增加微调迭代轮数(可能还会调优其他超参数)，你可以获得高于0.86的测试精度吗?

2. 如何根据一对序列的长度比值截断它们？将此对截断方法与SNLIBERTDataset类中使用的方法进行比较。它们的利弊是什么？

Discussions208

208https://discuss.d21.ai/t/5718

---

## 第 759 页

附录：深度学习工具

为了充分利用《动手学深度学习》，本书将在本附录中介绍不同工具，例如如何运行这本交互式开源书籍和为本书做贡献。

16.1 使用Jupyter Notebook

本节介绍如何使用Jupyter Notebook编辑和运行本书各章中的代码。确保你已按照安装(page 9)中的说明安装了Jupyter并下载了代码。如果你想了解更多关于Jupyter的信息，请参阅其文档209中的优秀教程。

16.1.1 在本地编辑和运行代码

假设本书代码的本地路径为xx/yy/d21-en/。使用shell将目录更改为此路径（cd xx/yy/d21-en）并运行命令jupyter notebook。如果浏览器未自动打开，请打开http://1localhost:8888。此时你将看到Jupyter的界面以及包含本书代码的所有文件夹，如图16.1.1所示

209 https://jupyter.readthedocs.io/en/latest/

---

## 第 760 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.2:“test.ipynb”文件中的markdown和代码块
Context: 你可以通过单击网页上显示的文件夹来访问notebook文件。它们通常有后缀“.ipynb”。为了简洁起见，我们创建了一个临时的“test.ipynb”文件。单击后显示的内容如图16.1.2所示。此notebook包括一个标记单元格和一个代码单元格。标记单元格中的内容包括“This Is a Title”和“This is text.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.1: 包含本书代码的文件夹
Context: 741 你可以通过单击网页上显示的文件夹来访问notebook文件。它们通常有后缀“.ipynb”。为了简洁起见，我们创建了一个临时的“test.ipynb”文件。单击后显示的内容如图16.1.2所示。此notebook包括一个标记单元格和一个代码单元格。标记单元格中的内容包括“This Is a Title”和“This is text.”。代码单元包含两行Python代码。

”。代码单元包含两行Python代码。 双击标记单元格以进入编辑模式。在单元格末尾添加一个新的文本字符串“Helloworld.”，如图16.1.3所示。

图16.1.1: 包含本书代码的文件夹

你可以通过单击网页上显示的文件夹来访问notebook文件。它们通常有后缀“.ipynb”。为了简洁起见，我们创建了一个临时的“test.ipynb”文件。单击后显示的内容如图16.1.2所示。此notebook包括一个标记单元格和一个代码单元格。标记单元格中的内容包括“This Is a Title”和“This is text.”。代码单元包含两行Python代码。

图16.1.2:“test.ipynb”文件中的markdown和代码块

双击标记单元格以进入编辑模式。在单元格末尾添加一个新的文本字符串“Helloworld.”，如图16.1.3所示。

---

## 第 761 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.3: 编辑markdown单元格
Context: 16. 附录：深度学习工具 如图16.1.4所示，单击菜单栏中的“Cell”→“Run Cells”以运行编辑后的单元格。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.4: 运行单元格
Context: 如图16.1.4所示，单击菜单栏中的“Cell”→“Run Cells”以运行编辑后的单元格。 16.1. 使用Jupyter Notebook

图16.1.3: 编辑markdown单元格

如图16.1.4所示，单击菜单栏中的“Cell”→“Run Cells”以运行编辑后的单元格。

图16.1.4: 运行单元格

---

## 第 762 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.5: 编辑后的markdown单元格
Context: 743 接下来，单击代码单元。将最后一行代码后的元素乘以2，如图16.1.6所示。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.6: 编辑代码单元格
Context: 接下来，单击代码单元。将最后一行代码后的元素乘以2，如图16.1.6所示。 744

图16.1.5: 编辑后的markdown单元格

接下来，单击代码单元。将最后一行代码后的元素乘以2，如图16.1.6所示。

图16.1.6: 编辑代码单元格

---

## 第 763 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.1.7: 运行代码单元格以获得输出
Context: 16. 附录：深度学习工具 当一个notebook包含更多单元格时，我们可以单击菜单栏中的“Kernel”→“Restart & Run All”来运行整个notebook中的所有单元格。通过单击菜单栏中的“Help”→“Edit Keyboard Shortcuts”，可以根据你的首选项编辑快捷键。

图16.1.7: 运行代码单元格以获得输出

当一个notebook包含更多单元格时，我们可以单击菜单栏中的“Kernel”→“Restart & Run All”来运行整个notebook中的所有单元格。通过单击菜单栏中的“Help”→“Edit Keyboard Shortcuts”，可以根据你的首选项编辑快捷键。

16.1.2 高级选项

除了本地编辑，还有两件事非常重要：以markdown格式编辑notebook和远程运行Jupyter。当我们想要在更快的服务器上运行代码时，后者很重要。前者很重要，因为Jupyter原生的ipynb格式存储了大量辅助数据，这些数据实际上并不特定于notebook中的内容，主要与代码的运行方式和运行位置有关。这让git感到困惑，并且使得合并贡献非常困难。幸运的是，还有另一种选择—在markdown中进行本地编辑。

幸运的是，还有另一种选择—在markdown中进行本地编辑。

Jupyter中的Markdown文件

如果你希望对本书的内容有所贡献，则需要在GitHub上修改源文件（md文件，而不是ipynb文件）。使用notedown插件，我们可以直接在Jupyter中修改md格式的notebook。

首先，安装notedown插件，运行Jupyter Notebook并加载插件：



要在运行Jupyter Notebook时默认打开notedown插件，请执行以下操作：首先，生成一个Jupyter Notebook配置文件(如果已经生成了，可以跳过此步骤)。

---

## 第 764 页

然后，在Jupyter Notebook配置文件的末尾添加以下行（对于Linux/macOS，通常位于\~/.jupyter/jupyter\_notebook\_config.py):



在这之后，你只需要运行jupyter notebook命令就可以默认打开notedown插件。

在远程服务器上运行Jupyter Notebook

有时，你可能希望在远程服务器上运行JupyterNotebook，并通过本地计算机上的浏览器访问它。如果本地计算机上安装了Linux或MacOS（Windows也可以通过PuTTY等第三方软件支持此功能)，则可以使用端口转发：



以上是远程服务器myserver的地址。然后我们可以使用http://localhost:8888访问运行Jupyter Notebook的远程服务器myserver。下一节将详细介绍如何在AWS实例上运行Jupyter Notebook。

执行时间

我们可以使用ExecuteTime插件来计算Jupyter Notebook中每个代码单元的执行时间。使用以下命令安装插件：

小结

·使用Jupyter Notebook工具，我们可以编辑、运行和为本书做贡献。

•使用端口转发在远程服务器上运行Jupyter Notebook。

---

## 第 765 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.1: 搜索并打开SageMaker面板
Context: 练习 16.2.2 创建SageMaker实例

练习

图16.2.1: 搜索并打开SageMaker面板

16.2.2 创建SageMaker实例

接下来，让我们创建一个notebook实例，如图16.2.2所示。

210https://discuss.d21.ai/t/5731

211http://console.aws.amazon.com/

---

## 第 766 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.4: 指定GitHub存储库
Context: 用于与SageMaker一起运行的ipynb格式的整本书可从https://github.com/d2l-ai/d2l-pytorch-sagemaker获得。我们可以指定此GitHub存储库URL（图16.2.4)，以允许SageMaker在创建实例时克隆它。 212 https://aws.amazon.com/sagemaker/pricing/instance-types/

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.2: 创建一个SageMaker实例
Context: 747 SageMaker提供多个具有不同计算能力和价格的实例类型212。创建notebook实例时，可以指定其名称和类型。在图16.2.3中，我们选择ml.p3.2xlarge：使用一个Tesla V100 GPU和一个8核CPU，这个实例的性能足够本书的大部分内容使用。

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.3: 选择实例类型
Context: SageMaker提供多个具有不同计算能力和价格的实例类型212。创建notebook实例时，可以指定其名称和类型。在图16.2.3中，我们选择ml.p3.2xlarge：使用一个Tesla V100 GPU和一个8核CPU，这个实例的性能足够本书的大部分内容使用。 用于与SageMaker一起运行的ipynb格式的整本书可从https://github.com/d2l-ai/d2l-pytorch-sagemaker获得。我们可以指定此GitHub存储库URL（图16.2.4)，以允许SageMaker在创建实例时克隆它。

图16.2.2: 创建一个SageMaker实例

SageMaker提供多个具有不同计算能力和价格的实例类型212。创建notebook实例时，可以指定其名称和类型。在图16.2.3中，我们选择ml.p3.2xlarge：使用一个Tesla V100 GPU和一个8核CPU，这个实例的性能足够本书的大部分内容使用。

图16.2.3: 选择实例类型

用于与SageMaker一起运行的ipynb格式的整本书可从https://github.com/d2l-ai/d2l-pytorch-sagemaker获得。我们可以指定此GitHub存储库URL（图16.2.4)，以允许SageMaker在创建实例时克隆它。

图16.2.4: 指定GitHub存储库

212 https://aws.amazon.com/sagemaker/pricing/instance-types/

---

## 第 767 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.6: 停止SageMaker实例
Context: 完成工作后，不要忘记停止实例以避免进一步收费（图16.2.6)。 16.2.4 更新Notebook

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.5: 在创建的SageMaker实例上打开Jupyter
Context: 创建实例可能需要几分钟的时间。当实例准备就绪时，单击它旁边的“Open Jupyter”链接（图16.2.5)，以便你可以在此实例上编辑并运行本书的所有Jupyter Notebook（类似于16.1节中的步骤)。 完成工作后，不要忘记停止实例以避免进一步收费（图16.2.6)。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.2.7: 在SageMaker实例上打开终端
Context: 这本开源书的notebook将定期在GitHub上的d2l-ai/d2l-pytorch-sagemaker213存储库中更新。要更新至最新版本，你可以在SageMaker实例（图16.2.7）上打开终端。 你可能希望在从远程存储库提取更新之前提交本地更改。否则，只需在终端中使用以下命令放弃所有本地更改：

16.2.3 运行和停止实例

创建实例可能需要几分钟的时间。当实例准备就绪时，单击它旁边的“Open Jupyter”链接（图16.2.5)，以便你可以在此实例上编辑并运行本书的所有Jupyter Notebook（类似于16.1节中的步骤)。

图16.2.5: 在创建的SageMaker实例上打开Jupyter

完成工作后，不要忘记停止实例以避免进一步收费（图16.2.6)。

图16.2.6: 停止SageMaker实例

16.2.4 更新Notebook

这本开源书的notebook将定期在GitHub上的d2l-ai/d2l-pytorch-sagemaker213存储库中更新。要更新至最新版本，你可以在SageMaker实例（图16.2.7）上打开终端。

图16.2.7: 在SageMaker实例上打开终端

你可能希望在从远程存储库提取更新之前提交本地更改。

图16.2.7: 在SageMaker实例上打开终端

你可能希望在从远程存储库提取更新之前提交本地更改。否则，只需在终端中使用以下命令放弃所有本地更改：

213 https://github.com/d2l-ai/d2l-pytorch-sagemaker

---

## 第 768 页

小结

· 我们可以使用Amazon SageMaker创建一个GPU的notebook实例来运行本书的密集型代码。

• 我们可以通过Amazon SageMaker实例上的终端更新notebooks。

练习

1. 使用Amazon SageMaker编辑并运行任何需要GPU的部分。

2. 打开终端以访问保存本书所有notebooks的本地目录。 Discussions214

16.3 使用Amazon EC2实例

本节将展示如何在原始Linux机器上安装所有库。回想一下，16.2节讨论了如何使用Amazon SageMaker，而在云上自己构建实例的成本更低。本演示包括三个步骤。

1. 从AWS EC2请求GPU Linux实例。

2. 安装CUDA(或使用预装CUDA的Amazon机器映像)。

3.

从AWS EC2请求GPU Linux实例。

2. 安装CUDA(或使用预装CUDA的Amazon机器映像)。

3. 安装深度学习框架和其他库以运行本书的代码。

此过程也适用于其他实例(和其他云)，尽管需要一些细微的修改。在继续操作之前，你需要创建一个AWS帐户，有关更多详细信息，请参阅16.2节。

16.3.1 创建和运行EC2实例

登录到你的aws账户后，单击“EC2”（在图16.3.1中用红色方框标记）进入EC2面板。

214 https://discuss.d21.ai/t/5732

---

## 第 769 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.1: 打开EC2控制台
Context: 16. 附录：深度学习工具 图16.3.2显示EC2面板，敏感帐户信息变为灰色。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.2: EC2面板
Context: 图16.3.2显示EC2面板，敏感帐户信息变为灰色。 预置位置

图16.3.1: 打开EC2控制台

图16.3.2显示EC2面板，敏感帐户信息变为灰色。

图16.3.2: EC2面板

预置位置

选择附近的数据中心以降低延迟，例如“Oregon”（俄勒冈）（图16.3.2右上角的红色方框)。如果你位于中国，你可以选择附近的亚太地区，例如首尔或东京。请注意，某些数据中心可能没有GPU实例。

---

## 第 770 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.3: 实例数量限制
Context: 在选择实例之前，请点击图16.3.2所示左侧栏中的“Limits”（限制）标签查看是否有数量限制。图16.3.3显示了此类限制的一个例子。账号目前无法按地域打开p2.xlarge实例。如果你需要打开一个或多个实例，请点击“Requestlimitincrease”（请求增加限制）链接，申请更高的实例配额。一般来说，需要一个工作日的时间来处理申请。 启动实例

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.4: 选择一个AMI
Context: 我们首先选择一个合适的Amazon机器映像（Amazon Machine Image，AMI)。在搜索框中输入“ubuntu”（图16.3.4中的红色框标记)。 EC2提供了许多不同的实例配置可供选择。对初学者来说，这有时会让人感到困惑。表16.3.1列出了不同合适的计算机。

增加限制

在选择实例之前，请点击图16.3.2所示左侧栏中的“Limits”（限制）标签查看是否有数量限制。图16.3.3显示了此类限制的一个例子。账号目前无法按地域打开p2.xlarge实例。如果你需要打开一个或多个实例，请点击“Requestlimitincrease”（请求增加限制）链接，申请更高的实例配额。一般来说，需要一个工作日的时间来处理申请。

图16.3.3: 实例数量限制

启动实例

接下来，单击图16.3.2中红框标记的“LaunchInstance”（启动实例）按钮，启动你的实例。

我们首先选择一个合适的Amazon机器映像（Amazon Machine Image，AMI)。在搜索框中输入“ubuntu”（图16.3.4中的红色框标记)。

图16.3.4: 选择一个AMI

EC2提供了许多不同的实例配置可供选择。对初学者来说，这有时会让人感到困惑。

3.4: 选择一个AMI

EC2提供了许多不同的实例配置可供选择。对初学者来说，这有时会让人感到困惑。表16.3.1列出了不同合适的计算机。

---

## 第 771 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 表16.3.1:不同的EC2实例类型
Context: 16. 附录：深度学习工具 所有这些服务器都有多种类型,显示了使用的GPU数量。例如,p2.xlarge有1个GPU,而p2.16xlarge有16个GPU和更多内存。有关更多详细信息，请参阅AmazonEC2文档215。
Structured table: <table><tr><td rowspan=1 colspan=1>Name</td>
<td rowspan=1 colspan=1>GPU</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>g2</td>
<td rowspan=1

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.6: 修改硬盘大小
Context: 到目前为止，我们已经完成了启动EC2实例的七个步骤中的前两个步骤，如图16.3.6顶部所示。在本例中，我们保留“3. Configure Instance”(3. 配置实例)、“5. Add Tags”(5. 添加标签）和“6. Configure SecurityGroup”（6.配置安全组）步骤的默认配置。点击“4.添加存储”并将默认硬盘大小增加到64GB(图16.3.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.5: 选择一个实例
Context: 所有这些服务器都有多种类型,显示了使用的GPU数量。例如,p2.xlarge有1个GPU,而p2.16xlarge有16个GPU和更多内存。有关更多详细信息，请参阅AmazonEC2文档215。 注意，你应该使用支持GPU的实例以及合适的驱动程序和支持GPU的深度学习框架。否则，你将感受不到使用GPU的任何好处。

Configure SecurityGroup”（6.配置安全组）步骤的默认配置。点击“4.添加存储”并将默认硬盘大小增加到64GB(图16.3.6中的红色框标记)。请注意，CUDA本身已经占用了4GB空间。 最后，进入“7.Review”（7.查看)，点击“Launch”(启动)，即可启动配置好的实例。系统现在将提示你选择用于访问实例的密钥对。如果你没有密钥对，请在图16.3.7的第一个下拉菜单中选择“Create anew keypair”（新建密钥对)，即可生成密钥对。之后，你可以在此菜单中选择“Choose an existing key pair”（选择现有密钥对)，然后选择之前生成的密钥对。

rowspan=1 colspan=1>GPU</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>g2</td>
<td rowspan=1 colspan=1>Grid K520</td>
<td rowspan=1 colspan=1>过时的</td>
</tr>
<tr><td rowspan=1 colspan=1>p2</td>
<td rowspan=1 colspan=1>Kepler K80</td>
<td rowspan=1 colspan=1>旧的GPU但Spot实例通常很便宜</td>
</tr>
<tr><td rowspan=1 colspan=1>g3</td>
<td rowspan=1 colspan=1>Maxwell M60</td>
<td rowspan=1 colspan=1>好的平衡</td>
</tr>
<tr><td rowspan=1 colspan=1>p3</td>
<td rowspan=1 colspan=1>Volta V100</td>
<td rowspan=1

之后，你可以在此菜单中选择“Choose an existing key pair”（选择现有密钥对)，然后选择之前生成的密钥对。单击“LaunchInstances”（启动实例）即可启动创建的实例。

colspan=1>好的平衡</td>
</tr>
<tr><td rowspan=1 colspan=1>p3</td>
<td rowspan=1 colspan=1>Volta V100</td>
<td rowspan=1 colspan=1>FP16的高性能</td>
</tr>
<tr><td rowspan=1 colspan=1>g4</td>
<td rowspan=1 colspan=1>Turing T4</td>
<td rowspan=1 colspan=1>FP16/INT8推理优化</td>
</tr>
</table>

<table><tr><td rowspan=1 colspan=1>Name</td>
<td rowspan=1 colspan=1>GPU</td>
<td rowspan=1 colspan=1>Notes</td>
</tr>
<tr><td rowspan=1 colspan=1>g2</td>
<td rowspan=1 colspan=1>Grid K520</td>
<td rowspan=1 colspan=1>过时的</td>
</tr>
<tr><td rowspan=1 colspan=1>p2</td>
<td rowspan=1 colspan=1>Kepler K80</td>
<td rowspan=1 colspan=1>旧的GPU但Spot实例通常很便宜</td>
</tr>
<tr><td rowspan=1 colspan=1>g3</td>
<td rowspan=1 colspan=1>Maxwell M60</td>
<td rowspan=1 colspan=1>好的平衡</td>
</tr>
<tr><td rowspan=1 colspan=1>p3</td>
<td rowspan=1 colspan=1>Volta V100</td>
<td rowspan=1 colspan=1>FP16的高性能</td>
</tr>
<tr><td rowspan=1 colspan=1>g4</td>
<td rowspan=1 colspan=1>Turing T4</td>
<td rowspan=1

colspan=1>FP16的高性能</td>
</tr>
<tr><td rowspan=1 colspan=1>g4</td>
<td rowspan=1 colspan=1>Turing T4</td>
<td rowspan=1 colspan=1>FP16/INT8推理优化</td>
</tr>
</table>
表16.3.1:不同的EC2实例类型

所有这些服务器都有多种类型,显示了使用的GPU数量。例如,p2.xlarge有1个GPU,而p2.16xlarge有16个GPU和更多内存。有关更多详细信息，请参阅AmazonEC2文档215。

图16.3.5: 选择一个实例

注意，你应该使用支持GPU的实例以及合适的驱动程序和支持GPU的深度学习框架。否则，你将感受不到使用GPU的任何好处。

到目前为止，我们已经完成了启动EC2实例的七个步骤中的前两个步骤，如图16.3.6顶部所示。在本例中，我们保留“3. Configure Instance”(3. 配置实例)、“5.

3.6顶部所示。在本例中，我们保留“3. Configure Instance”(3. 配置实例)、“5. Add Tags”(5. 添加标签）和“6.

Configure Instance”(3. 配置实例)、“5. Add Tags”(5. 添加标签）和“6. Configure SecurityGroup”（6.配置安全组）步骤的默认配置。点击“4.添加存储”并将默认硬盘大小增加到64GB(图16.3.6中的红色框标记)。请注意，CUDA本身已经占用了4GB空间。

图16.3.6: 修改硬盘大小

最后，进入“7.Review”（7.查看)，点击“Launch”(启动)，即可启动配置好的实例。系统现在将提示你选择用于访问实例的密钥对。如果你没有密钥对，请在图16.3.7的第一个下拉菜单中选择“Create anew keypair”（新建密钥对)，即可生成密钥对。之后，你可以在此菜单中选择“Choose an existing key pair”（选择现有密钥对)，然后选择之前生成的密钥对。单击“LaunchInstances”（启动实例）即可启动创建的实例。

215 https://aws.amazon.com/ec2/instance-types/

---

## 第 772 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.9: 查看实例访问方法
Context: 如图16.3.9所示，实例状态变为绿色后，右键单击实例，选择Connect（连接）查看实例访问方式。 如果这是一个新密钥，它必须是不可公开查看的，SSH才能工作。转到存储D2L\_key.pem的文件夹，并执行以下命令以使密钥不可公开查看：

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.7: 选择一个密钥对
Context: 如果生成了新密钥对，请确保下载密钥对并将其存储在安全位置。这是你通过SSH连接到服务器的唯一方式。  
单击图16.3.8中显示的实例ID可查看该实例的状态。

图16.3.7: 选择一个密钥对

如果生成了新密钥对，请确保下载密钥对并将其存储在安全位置。这是你通过SSH连接到服务器的唯一方式。  
单击图16.3.8中显示的实例ID可查看该实例的状态。



连接到实例

如图16.3.9所示，实例状态变为绿色后，右键单击实例，选择Connect（连接）查看实例访问方式。

图16.3.9: 查看实例访问方法

如果这是一个新密钥，它必须是不可公开查看的，SSH才能工作。转到存储D2L\_key.pem的文件夹，并执行以下命令以使密钥不可公开查看：

---

## 第 773 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.10:查看实例访问和启动方法
Context: 16. 附录：深度学习工具 现在，复制图16.3.10下方红色框中的ssh命令并粘贴到命令行：

图16.3.10:查看实例访问和启动方法

现在，复制图16.3.10下方红色框中的ssh命令并粘贴到命令行：



当命令行提示“Are you sure you want to continue connecting (yes/no)”(“你确定要继续连接吗？（是/否)”) 时，输入“yes”并按回车键登录实例。

你的服务器现在已就绪。

16.3.2 安装CUDA

在安装CUDA之前，请确保使用最新的驱动程序更新实例。



我们在这里下载CUDA10.1。访问NVIDIA的官方存储库216以找到下载链接，如图16.3.11中所示。

216 https://developer.nvidia.com/cuda-toolkit-archive

---

## 第 774 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.11: 查找CUDA 10.1下载地址
Context: 755 将说明复制粘贴到终端上，以安装CUDA10.1。

图16.3.11: 查找CUDA 10.1下载地址

将说明复制粘贴到终端上，以安装CUDA10.1。



安装程序后，运行以下命令查看GPU：



最后，将CUDA添加到库路径以帮助其他库找到它。

---

## 第 775 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.3.12: 运行Jupyter Notebook后的输出（最后一行是端口8888的URL）
Context: 图16.3.12显示了运行Jupyter笔记本后可能的输出。最后一行是端口8888的URL。 由于你使用端口转发到端口8889，请复制图16.3.12红色框中的最后一行，将URL中的“8888”替换为“8889”，然后在本地浏览器中打开它。

16.3.3 安装库以运行代码

要运行本书的代码，只需在EC2实例上为linux用户执行安装(page9)中的步骤,并使用以下提示在远程linux服务器上工作。

·要在Miniconda安装页面下载bash脚本，请右击下载链接并选择“copyLink address”，然后执行wget[copied link address]。

·运行\~/miniconda3/bin/conda init,你可能需要执行source\~/.bashrc，而不是关闭并重新打开当前shell。

16.3.4 远程运行Jupyter笔记本

要远程运行Jupyter笔记本，你需要使用SSH端口转发。毕竟，云中的服务器没有显示器或键盘。为此，请从你的台式机（或笔记本电脑）登录到你的服务器，如下所示：



接下来，转到EC2实例上本书下载的代码所在的位置，然后运行：

接下来，转到EC2实例上本书下载的代码所在的位置，然后运行：



图16.3.12显示了运行Jupyter笔记本后可能的输出。最后一行是端口8888的URL。

图16.3.12: 运行Jupyter Notebook后的输出（最后一行是端口8888的URL）

由于你使用端口转发到端口8889，请复制图16.3.12红色框中的最后一行，将URL中的“8888”替换为“8889”，然后在本地浏览器中打开它。

---

## 第 776 页

16.3.5 关闭未使用的实例

由于云服务是按使用时间计费的，你应该关闭不使用的实例。请注意，还有其他选择：

· “Stopping”（停止）实例意味着你可以重新启动它。这类似于关闭常规服务器的电源。但是，停止的实例仍将按保留的硬盘空间收取少量费用；

· “Terminating”（终止）实例将删除与其关联的所有数据。这包括磁盘，因此你不能再次启动它。只有在你知道将来不需要它的情况下才这样做。

如果你想要将该实例用作更多实例的模板，请右击图16.3.9中的例子，然后选择“Image”→“Create”以创建该实例的镜像。完成后，选择“实例状态”→“终止”以终止实例。下次要使用此实例时，可以按照本节中的步骤基于保存的镜像创建实例。唯一的区别是，在图16.3.

下次要使用此实例时，可以按照本节中的步骤基于保存的镜像创建实例。唯一的区别是，在图16.3.4所示的“1.选择AMI”中，你必须使用左侧的“我的AMI”选项来选择你保存的镜像。创建的实例将保留镜像硬盘上存储的信息。例如，你不必重新安装CUDA和其他运行时环境。

小结

· 我们可以按需启动和停止实例，而不必购买和制造我们自己的计算机。

·在使用支持GPU的深度学习框架之前，我们需要安装CUDA。

·我们可以使用端口转发在远程服务器上运行Jupyter笔记本。

练习

1. 云提供了便利，但价格并不便宜。了解如何启动spot实例217以降低成本。

2. 尝试使用不同的GPU服务器。它们有多快?

3.

尝试使用不同的GPU服务器。它们有多快?

3. 尝试使用多GPU服务器。你能把事情扩大到什么程度?

Discussions218

16.4 选择服务器和GPU

深度学习训练通常需要大量的计算。目前，GPU是深度学习最具成本效益的硬件加速器。与CPU相比，GPU更便宜，性能更高，通常超过一个数量级。此外，一台服务器可以支持多个GPU，高端服务器最多支持8个GPU。更典型的数字是工程工作站最多4个GPU，这是因为热量、冷却和电源需求会迅速增加，超出办公楼所能支持的范围。对于更大的部署，云计算（例如亚马逊的P3219和G4220实例）是一个更实用的解决方案。

217 https://aws.amazon.com/ec2/spot/

218https://discuss.d21.ai/t/5733

219 https://aws.amazon.com/ec2/instance-types/p3/

220https://aws.amazon.com/blogs/aws/in-the-works-ec2-instances-g4-with-nvidia-t4-gpus/

---

## 第 777 页

16.4.1 选择服务器

通常不需要购买具有多个线程的高端CPU，因为大部分计算都发生在GPU上。这就是说，由于Python中的全局解释器锁(GIL)，CPU的单线程性能在有4-8个GPU的情况下可能很重要。所有的条件都是一样的，这意味着核数较少但时钟频率较高的CPU可能是更经济的选择。例如，当在6核4GHz和8核3.5GHzCPU之间进行选择时，前者更可取，即使其聚合速度较低。一个重要的考虑因素是，GPU使用大量的电能，从而释放大量的热量。这需要非常好的冷却和足够大的机箱来容纳GPU。如有可能，请遵循以下指南：

1.

电源。GPU使用大量的电源。每个设备预计高达350W（检查显卡的峰值需求而不是一般需求，因为高效代码可能会消耗大量能源)。如果电源不能满足需求，系统会变得不稳定。

2. 机箱尺寸。GPU很大，辅助电源连接器通常需要额外的空间。此外，大型机箱更容易冷却。

3. GPU散热。如果有大量的GPU，可能需要投资水冷。此外，即使风扇较少，也应以“公版设计”为目标，因为它们足够薄，可以在设备之间进气。当使用多风扇GPU，安装多个GPU时，它可能太厚而无法获得足够的空气。

4.

PCIe插槽。在GPU之间来回移动数据(以及在GPU之间交换数据)需要大量带宽。建议使用16通道的PCIe3.0插槽。当安装了多个GPU时，请务必仔细阅读主板说明，以确保在同时使用多个GPU时16×带宽仍然可用，并且使用的是PCIe3.0，而不是用于附加插槽的 $\mathrm { P C I e } 2 . 0 \circ$ 在安装多个GPU的情况下，一些主板的带宽降级到8×甚至4 $. \times _ { \circ }$ 这部分是由于CPU提供的 $\mathrm { P C I e }$ 通道数量限制。

简而言之，以下是构建深度学习服务器的一些建议。

·初学者。购买低功耗的低端GPU（适合深度学习的廉价游戏GPU，功耗150-200W)。如果幸运的话，大家现在常用的计算机将支持它。

如果幸运的话，大家现在常用的计算机将支持它。

·1个 $\mathbf { \hat { G P U } } _ { \circ }$ 一个4核的低端CPU就足够 ${ \overline { { \Gamma } } } _ { \mathrm { { \scriptsize : } } }$ 大多数主板也足够 $\scriptstyle { \overrightarrow { \Gamma } } _ { \circ }$ 以至少32 GB的DRAM为目标，投资SSD进行本地数据访问。600W的电源应足够。买一个有很多风扇的 $\operatorname { G P U }$ O

• $\pmb { 2 }$ 个 $\mathbf { \sigma } _ { \mathbf { G P U } _ { \circ } }$ 一个4-6核的低端CPU就足够了。可以考虑64 GB的DRAM并投资于 $\mathrm { { \ S S D _ { \circ } } }$ 两个高端GPU将需要1000瓦的功率。对于主板，请确保它们具有两个PCIe3.0x16插槽。

对于主板，请确保它们具有两个PCIe3.0x16插槽。如果可 $\downarrow \downarrow ,$ 请使用PCIe 3.0 x16插槽之间有两个可用空间（60毫米间距）的主板，以提供额外的空气。在这种情况下，购买两个具有大量风扇的 $\mathrm { G P U _ { o } }$

·4个 $\mathbf { \hat { G P U } } _ { \circ }$ 确保购买的CPU具有相对较快的单线程速度(即较高的时钟频率)。可能需要具有更多PCIe通道的CPU，例如AMD Threadripper。可能需要相对昂贵的主板才能获得4个PCIe 3.0 x16插槽，因为它们可能需要一个PLX来多路复用PCIe通道。购买带有公版设计的GPU，这些GPU很窄，并且让空气进入GPU之间。

购买带有公版设计的GPU，这些GPU很窄，并且让空气进入GPU之间。需要一个1600-2000W的电源，而办公室的插座可能不支持。此服务器可能在运行时声音很大，很热。不想把它放在桌子下面。建议使用128GB的DRAM。获取一个用于本地存储的SSD（1-2TBNVMe）和RAID配置的硬盘来存储数据。

· 8 $\mathbf { G P U } _ { \circ }$ 需要购买带有多个冗余电源的专用多GPU服务器机箱(例如，每个电源为1600W时为2+1)。这将需要双插槽服务器CPU、256 GBECCDRAM、快速网卡(建议使用10 GBE)，并且需要检查服务器是否支持GPU的物理外形。用户GPU和服务器GPU之间的气流和布线位置存在显著差异(例如RTX2080和TeslaV100)。

用户GPU和服务器GPU之间的气流和布线位置存在显著差异(例如RTX2080和TeslaV100)。这意味着可能无法在服务器中安装消费级GPU，因为电源线间隙不足或缺少合适的接线(本书一位合著者痛苦地发现了这一点)。

---

## 第 778 页

16.4.2 选择GPU

目前，AMD和NVIDIA是专用GPU的两大主要制造商。NVIDIA是第一个进入深度学习领域的公司,通过CUDA为深度学习框架提供更好的支持。因此，大多数买家选择NVIDIAGPU。

NVIDIA提供两种类型的GPU，针对个人用户（例如，通过GTX和RTX系列）和企业用户（通过其Tesla系列）。这两种类型的GPU提供了相当的计算能力。但是，企业用户GPU通常使用强制（被动）冷却、更多内存和ECC（纠错）内存。这些GPU更适用于数据中心，通常成本是消费者GPU的十倍。

如果是一个拥有100个服务器的大公司，则应该考虑英伟达Tesla系列，或者在云中使用GPU服务器。

如果是一个拥有100个服务器的大公司，则应该考虑英伟达Tesla系列，或者在云中使用GPU服务器。对于实验室或10+服务器的中小型公司，英伟达RTX系列可能是最具成本效益的，可以购买超微或华硕机箱的预配置服务器，这些服务器可以有效地容纳4-8个GPU。

GPU供应商通常每一到两年发布一代，例如2017年发布的GTX1000（Pascal）系列和2019年发布的RTX2000(Turing）系列。每个系列都提供几种不同的型号，提供不同的性能级别。GPU性能主要是以下三个参数的组合：

1.

每个系列都提供几种不同的型号，提供不同的性能级别。GPU性能主要是以下三个参数的组合：

1. 计算能力。通常大家会追求32位浮点计算能力。16位浮点训练（FP16）也进入主流。如果只对预测感兴趣，还可以使用8位整数。最新一代图灵GPU提供4-bit加速。不幸的是，目前训练低精度网络的算法还没有普及;

2. 内存大小。随着模型变大或训练期间使用的批量变大，将需要更多的GPU内存。检查HBM2（高带宽内存）与GDDR6（图形DDR）内存。HBM2速度更快，但成本更高；

3.

内存带宽。当有足够的内存带宽时，才能最大限度地利用计算能力。如果使用GDDR6，请追求宽内存总线。

对于大多数用户，只需看看计算能力就足够了。请注意，许多GPU提供不同类型的加速。例如，NVIDIA的TensorCores将操作符子集的速度提高了5×。确保所使用的库支持这一点。GPU内存应不小于4GB(8GB更好)。尽量避免将GPU也用于显示GUI(改用内置显卡)。如果无法避免，请添加额外的2GBRAM以确保安全。

图16.4.1比较了各种GTX900、GTX1000和RTX2000系列的（GFlops）和价格（Price)。价格是维基百科上的建议价格。

---

## 第 779 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.4.1:浮点计算能力和价格比较
Context: 16. 附录：深度学习工具 由上图，可以看出很多事情：

由上图，可以看出很多事情：

1. 在每个系列中，价格和性能大致成比例。Titan因拥有大GPU内存而有相当的溢价。然而，通过比较980Ti和1080Ti可以看出，较新型号具有更好的成本效益。RTX2000系列的价格似乎没有多大提高。然而，它们提供了更优秀的低精度性能(FP16、INT8和INT4)；

2. GTX1000系列的性价比大约是900系列的两倍；

3. 对于RTX2000系列，浮点计算能力是价格的“仿射”函数。

---

## 第 780 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.4.2: 浮点计算能力和能耗
Context: 761 图16.4.2显示了能耗与计算量基本成线性关系。其次，后一代更有效率。这似乎与对应于RTX2000系列的图表相矛盾。然而，这是TensorCore不成比例的大能耗的结果。

图16.4.2显示了能耗与计算量基本成线性关系。其次，后一代更有效率。这似乎与对应于RTX2000系列的图表相矛盾。然而，这是TensorCore不成比例的大能耗的结果。

小结

·在构建服务器时，请注意电源、PCIe总线通道、CPU单线程速度和散热。

·如果可能，应该购买最新一代的GPU。

• 使用云进行大型部署。

·高密度服务器可能不与所有GPU兼容。在购买之前，请检查一下机械和散热规格。

· 为提高效率，请使用FP16或更低的精度。

---

## 第 781 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.1:在Github上编辑文件
Context: 最常见的贡献是编辑一句话或修正笔误。我们建议你在GitHub存储库223中查找源文件，以定位源文件（一个markdown文件)。然后单击右上角的“Edit this file”按钮，在markdown文件中进行更改。 完成后，在页面底部的“Propose file change”（“提交文件修改”）面板中填写更改说明，然后单击“Proposefile change”按钮。它会重定向到新页面以查看你的更改(图16.5.7)。如果一切正常，你可以通过点击“Createpull request”按钮提交pull请求。

16.5 为本书做贡献

读者们的投稿大大帮助我们改进了本书的质量。如果你发现笔误、无效的链接、一些你认为我们遗漏了引文的地方，代码看起来不优雅，或者解释不清楚的地方，请回复我们以帮助读者。在常规书籍中，两次印刷之间的间隔（即修订笔误的间隔）常常需要几年，但这本书的改进通常需要几小时到几天的时间。由于版本控制和持续自动集成（CI）测试，这一切颇为高效。为此，你需要向gihub存储库提交一个pullrequest²21。当你的pull请求被作者合并到代码库中时，你将成为贡献者222。

16.5.1 提交微小更改

最常见的贡献是编辑一句话或修正笔误。我们建议你在GitHub存储库223中查找源文件，以定位源文件（一个markdown文件)。

我们建议你在GitHub存储库223中查找源文件，以定位源文件（一个markdown文件)。然后单击右上角的“Edit this file”按钮，在markdown文件中进行更改。

图16.5.1:在Github上编辑文件

完成后，在页面底部的“Propose file change”（“提交文件修改”）面板中填写更改说明，然后单击“Proposefile change”按钮。它会重定向到新页面以查看你的更改(图16.5.7)。如果一切正常，你可以通过点击“Createpull request”按钮提交pull请求。

16.5.2 大量文本或代码修改

如果你计划修改大量文本或代码，那么你需要更多地了解本书使用的格式。源文件基于markdown格式²24，并通过d2lbook225包提供了一组扩展，例如引用公式、图像、章节和引文。你可以使用任何markdown编辑器打开这些文件并进行更改。

如果你想要更改代码，我们建议你使用JupyterNotebook打开这些标记文件，如16.1节中所述。

如果你想要更改代码，我们建议你使用JupyterNotebook打开这些标记文件，如16.1节中所述。这样你就可以运行并测试你的更改。请记住在提交更改之前清除所有输出，我们的CI系统将执行你更新的部分以生成输出。

---

## 第 782 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.3: 代码存储库页面
Context: 在浏览器中输入本书代码存储库的地址229。单击图16.5.3右上角红色框中的Fork按钮，以复制本书的存储库。  
这将是你的副本，你可以随心所欲地更改它。 现在，本书的代码库将被分叉（即复制）到你的用户名，例如astonzhang/d21-en显示在图16.5.4的左上角。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.2: 为这本书作贡献
Context: 我们建议你使用标准的Git流程提交大量修改。简而言之，该过程的工作方式如图16.5.2中所述。 我们将向你详细介绍这些步骤。如果你已经熟悉Git，可以跳过本部分。在介绍时，我们假设贡献者的用户名为“astonzhang”。

某些部分可能支持多个框架实现。如果你添加的新代码块不是使用mxnet，请使用#@tab来标记代码块的起始行。例如#@tab pytorch用于一个PyTorch代码块，#@tab tensorflow用于一个TensorFlow代码块，#@tabpaddle用于一个PaddlePaddle代码块，或者#@tab al1是所有实现的共享代码块。你可以参考d2lbook226包了解更多信息。

16.5.3 提交主要更改

我们建议你使用标准的Git流程提交大量修改。简而言之，该过程的工作方式如图16.5.2中所述。

图16.5.2: 为这本书作贡献

我们将向你详细介绍这些步骤。如果你已经熟悉Git，可以跳过本部分。在介绍时，我们假设贡献者的用户名为“astonzhang”。

安装Git

Git开源书籍描述了如何安装git227。这通常通过Ubuntu Linux上的apt install git,

安装Git

Git开源书籍描述了如何安装git227。这通常通过Ubuntu Linux上的apt install git,在MacOS上安装Xcode开发人员工具或使用gihub的桌面客户端228来实现。如果你没有GitHub帐户，则需要注册一个帐户。

登录GitHub

在浏览器中输入本书代码存储库的地址229。单击图16.5.3右上角红色框中的Fork按钮，以复制本书的存储库。  
这将是你的副本，你可以随心所欲地更改它。

图16.5.3: 代码存储库页面

现在，本书的代码库将被分叉（即复制）到你的用户名，例如astonzhang/d21-en显示在图16.5.4的左上角。

---

## 第 783 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.4: 分叉代码存储库
Context: 16. 附录：深度学习工具 克隆存储库

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.5: 克隆存储库
Context: 要克隆存储库(即制作本地副本)，我们需要获取其存储库地址。点击图16.5.5中的绿色按钮显示此信息。如果你决定将此分支保留更长时间，请确保你的本地副本与主存储库保持最新。现在，只需按照安装(page9)中的说明开始。主要区别在于，你现在下载的是你自己的存储库分支。

图16.5.4: 分叉代码存储库

克隆存储库

要克隆存储库(即制作本地副本)，我们需要获取其存储库地址。点击图16.5.5中的绿色按钮显示此信息。如果你决定将此分支保留更长时间，请确保你的本地副本与主存储库保持最新。现在，只需按照安装(page9)中的说明开始。主要区别在于，你现在下载的是你自己的存储库分支。

图16.5.5: 克隆存储库



编辑和推送

现在是编辑这本书的时候了。最好按照16.1节中的说明在JupyterNotebook中编辑它。进行更改并检查它们是否正常。假设我们已经修改了文件\~/d21-en/chapter\_appendix\_tools/how-to-contribute.md中的一个拼写错误。你可以检查你更改了哪些文件。

此时，Git将提示chapter\_appendix\_tools/how-to-contribute.md文件已被修改。

---

## 第 784 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.7: 创建Pull请求
Context: 最后，单击按钮提交Pull请求，如图16.5.7所示。请务必描述你在Pull请求中所做的更改。这将使作者更容易审阅它，并将其与本书合并。根据更改的不同，这可能会立即被接受，也可能会被拒绝，或者更有可能的是，你会收到一些关于更改的反馈。一旦你把它们合并了，你就做完了。 766

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图16.5.6: 新的Pull请求
Context: 如图16.5.6所示，进入gihub上的存储库分支，选择“Newpull request”。这将打开一个页面，显示你的编辑与本书主存储库中的当前内容之间的更改。 最后，单击按钮提交Pull请求，如图16.5.7所示。请务必描述你在Pull请求中所做的更改。这将使作者更容易审阅它，并将其与本书合并。根据更改的不同，这可能会立即被接受，也可能会被拒绝，或者更有可能的是，你会收到一些关于更改的反馈。一旦你把它们合并了，你就做完了。

在确认这是你想要的之后，执行以下命令：



然后，更改后的代码将位于存储库的个人分支中。要请求添加更改，你必须为本书的官方存储库创建一个Pull请求。

提交Pull请求

如图16.5.6所示，进入gihub上的存储库分支，选择“Newpull request”。这将打开一个页面，显示你的编辑与本书主存储库中的当前内容之间的更改。

图16.5.6: 新的Pull请求

最后，单击按钮提交Pull请求，如图16.5.7所示。请务必描述你在Pull请求中所做的更改。这将使作者更容易审阅它，并将其与本书合并。根据更改的不同，这可能会立即被接受，也可能会被拒绝，或者更有可能的是，你会收到一些关于更改的反馈。一旦你把它们合并了，你就做完了。

图16.5.7: 创建Pull请求

---

## 第 785 页

小结

• 你可以使用GitHub为本书做贡献。

· 你可以直接在GitHub上编辑文件以进行微小更改。

·要进行重大更改，请分叉存储库，在本地编辑内容，并在准备好后再做出贡献。

·尽量不要提交巨大的Pull请求，因为这会使它们难以理解和合并。最好拆分为几个小一点的。

练习

1. 启动并分叉d21-ai/d21-en存储库。

2. 如果发现任何需要改进的地方（例如，缺少引用），请提交Pull请求。

3.

启动并分叉d21-ai/d21-en存储库。

2. 如果发现任何需要改进的地方（例如，缺少引用），请提交Pull请求。

3. 通常更好的做法是使用新分支创建Pull请求。学习如何用Git分支230来做这件事。Discussions231

16.6 d21 API 文档

d21包以下成员的实现及其定义和解释部分可在源文件232中找到。

16.6.1 模型

16.6.2 数据

16.6.3 训练

16.6.4 公用

230 https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell

231https://discuss.d21.ai/t/5730

232https://github.com/d2l-ai/d2l-en/tree/master/d2l

---

## 第 786 页

[Unsearchable PDF page 786]

---

## 第 787 页

[Ahmed et al., 2012] Ahmed, A., Aly, M., Gonzalez, J., Narayanamurthy, S., & Smola, A. J. (2012). Scalable inference in latent variable models. Proceedings of the fifth ACM international conference on Web search and data mining (pp. 123–132).
[Aji & McEliece, 2000]Aji, S. M., & McEliece, R. J. (2000). The generalized distributive law. IEEE transactions on Information Theory, 46(2), 325–343.
[Ba et al., 2016] Ba, J. L., Kiros, J. R., & Hinton, G. E. (2016). Layer normalization. arXiv preprint arXiv:1607.06450.
[Bahdanau et al., 2014] Bahdanau, D., Cho, K., & Bengio, Y. (2014). Neural machine translation by jointly learning to align and translate. arXiv preprint arXiv:1409.0473.
[Bay et al., 2006] Bay, H., Tuytelaars, T., & Van Gool, L. (2006). Surf: speeded up robust features.

[Bay et al., 2006] Bay, H., Tuytelaars, T., & Van Gool, L. (2006). Surf: speeded up robust features. European conference on computer vision (pp. 404–417).
[Bengio et al., 2003] Bengio, Y., Ducharme, R., Vincent, P., & Jauvin, C. (2003). A neural probabilistic language model. Journal of machine learning research, 3(Feb), 1137–1155.
[Bishop, 1995] Bishop, C. M. (1995). Training with noise is equivalent to tikhonov regularization. Neural computation, 7(1), 108–116.
[Bishop, 2006] Bishop, C. M. (2006). Pattern recognition and machine learning. springer.
[Bodla et al., 2017] Bodla, N., Singh, B., Chellappa, R., & Davis, L. S. (2017). Soft-nms-improving object detection with one line of code. Proceedings of the IEEE international conference on computer vision (pp. 5561–5569).

(2017). Soft-nms-improving object detection with one line of code. Proceedings of the IEEE international conference on computer vision (pp. 5561–5569).
[Bojanowski et al., 2017] Bojanowski, P., Grave, E., Joulin, A., & Mikolov, T. (2017). Enriching word vectors with subword information. Transactions of the Association for Computational Linguistics, 5, 135– 146.

---

## 第 788 页

[Bollobas, 1999] Bollobás, B. (1999). Linear analysis. Cambridge University Press, Cambridge.
[Bowman et al., 2015] Bowman, S. R., Angeli, G., Potts, C., & Manning, C. D. (2015). A large annotated corpus for learning natural language inference. arXiv preprint arXiv:1508.05326.
[Boyd & Vandenberghe, 2004] Boyd, S., & Vandenberghe, L. (2004). Convex Optimization. Cambridge, England: Cambridge University Press.
[Brown & Sandholm, 2017] Brown, N., & Sandholm, T. (2017). Libratus: the superhuman ai for no-limit poker. IJCAI (pp. 5226–5228).
[Brown et al., 1990] Brown, P. F., Cocke, J., Della Pietra, S. A., Della Pietra, V. J., Jelinek, F., Lafferty, J., Roossin, P. S. (1990). A statistical approach to machine translation. Computational linguistics, 16(2), 79–85.

(1990). A statistical approach to machine translation. Computational linguistics, 16(2), 79–85.
[Brown et al., 1988] Brown, P. F., Cocke, J., Della Pietra, S. A., Della Pietra, V. J., Jelinek, F., Mercer, R. L., & Roossin, P. (1988). A statistical approach to language translation. Coling Budapest 1988 Volume 1: International Conference on Computational Linguistics.
[Campbell et al., 2002] Campbell, M., Hoane Jr, A. J., & Hsu, F.-h. (2002). Deep blue. Artificial intelligence, 134(1-2), 57–83.
[Canny, 1987] Canny, J. (1987). A computational approach to edge detection. Readings in computer vision (pp. 184–203). Elsevier.
[Cer et al., 2017] Cer, D., Diab, M., Agirre, E., Lopez-Gazpio, I., & Specia, L. (2017). Semeval-2017 task 1: semantic textual similarity multilingual and crosslingual focused evaluation.

(2017). Semeval-2017 task 1: semantic textual similarity multilingual and crosslingual focused evaluation. Proceedings of the 11th International Workshop on Semantic Evaluation (SemEval-2017) (pp. 1-14).
[Cheng et al., 2016] Cheng, J., Dong, L., & Lapata, M. (2016). Long short-term memory-networks for machine reading. Proceedings of the 2016 Conference on Empirical Methods in Natural Language Processing (pp. 551–561).
[Cho et al., 2014a] Cho, K., Van Merriënboer, B., Bahdanau, D., & Bengio, Y. (2014). On the properties of neural machine translation: encoder-decoder approaches. arXiv preprint arXiv:1409.1259.
[Cho et al., 2014b] Cho, K., Van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., & Bengio, Y. (2014). Learning phrase representations using rnn encoder-decoder for statistical machine translation. arXiv preprint arXiv:1406.1078.

(2014). Learning phrase representations using rnn encoder-decoder for statistical machine translation. arXiv preprint arXiv:1406.1078.
[Chung et al., 2014] Chung, J., Gulcehre, C., Cho, K., & Bengio, Y. (2014). Empirical evaluation of gated recurrent neural networks on sequence modeling. arXiv preprint arXiv:1412.3555.
[Collobert et al., 2011] Collobert, R., Weston, J., Bottou, L., Karlen, M., Kavukcuoglu, K., & Kuksa, P. (2011). Natural language processing (almost) from scratch. Journal of machine learning research, 12(ARTICLE), 2493–2537.
[Dalal & Triggs, 2005] Dalal, N., & Triggs, B. (2005). Histograms of oriented gradients for human detection. 2005 IEEE computer society conference on computer vision and pattern recognition (CVPR'05) (pp. 886–893).

---

## 第 789 页

[DeCock, 2011] De Cock, D. (2011). Ames, iowa: alternative to the boston housing data as an end of semester regression project. Journal of Statistics Education, 19(3).
[DeCandia et al., 2007] DeCandia, G., Hastorun, D., Jampani, M., Kakulapati, G., Lakshman, A., Pilchin, A., …Vogels, W. (2007). Dynamo: amazon's highly available key-value store. ACM SIGOPS operating systems review (pp. 205–220).
[Devlin et al., 2018] Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2018). Bert: pre-training of deep bidirectional transformers for language understanding. arXiv preprint arXiv:1810.04805.
[Dosovitskiy et al., 2021] Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., others. (2021). An image is worth 16x16 words: transformers for image recognition at scale.

(2021). An image is worth 16x16 words: transformers for image recognition at scale. International Conference on Learning Representations
[Doucet et al., 2001] Doucet, A., De Freitas, N., & Gordon, N. (2001). An introduction to sequential monte carlo methods. Sequential Monte Carlo methods in practice (pp. 3-14). Springer.
[Duchi et al., 2011] Duchi, J., Hazan, E., & Singer, Y. (2011). Adaptive subgradient methods for online learning and stochastic optimization. Journal of Machine Learning Research, 12(Jul), 2121–2159.
[Dumoulin & Visin, 2016] Dumoulin, V., & Visin, F. (2016). A guide to convolution arithmetic for deep learning. arXiv preprint arXiv:1603.07285.
[Flammarion & Bach, 2015] Flammarion, N., & Bach, F. (2015). From averaging to acceleration, there is only a step-size. Conference on Learning Theory (pp. 658–695).
[Gatys et al., 2016] Gatys, L. A., Ecker, A. S., & Bethge, M. (2016).

Conference on Learning Theory (pp. 658–695).
[Gatys et al., 2016] Gatys, L. A., Ecker, A. S., & Bethge, M. (2016). Image style transfer using convolutional neural networks. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 2414–2423).
[Girshick, 2015] Girshick, R. (2015). Fast r-cnn. Proceedings of the IEEE international conference on computer vision (pp. 1440–1448).
[Girshick et al., 2014] Girshick, R., Donahue, J., Darrell, T., & Malik, J. (2014). Rich feature hierarchies for accurate object detection and semantic segmentation. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 580–587).
[Glorot & Bengio, 2010] Glorot, X., & Bengio, Y. (2010). Understanding the difficulty of training deep feedforward neural networks. Proceedings of the thirteenth international conference on artificial intelligence and statistics (pp. 249–256).
[Goh, 2017] Goh, G. (2017). Why momentum really works. Distill.

Proceedings of the thirteenth international conference on artificial intelligence and statistics (pp. 249–256).
[Goh, 2017] Goh, G. (2017). Why momentum really works. Distill. URL: http://distill.pub/2017/momentum, doi:10.23915/distill.00006233
[Goodfellow et al., 2016] Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning. MIT Press. http: //www.deeplearningbook.org.

233 https://doi.org/10.23915/distill.00006

---

## 第 790 页

[Goodfellow et al., 2014] Goodfellow, I., Pouget-Abadie, J., Mirza, M., Xu, B., Warde-Farley, D., Ozair, S., Bengio, Y. (2014). Generative adversarial nets. Advances in neural information processing systems (pp. 2672–2680).
[Gotmare et al., 2018] Gotmare, A., Keskar, N. S., Xiong, C., & Socher, R. (2018). A closer look at deep learning heuristics: learning rate restarts, warmup and distillation. arXiv preprint arXiv:1810.13243.
[Graves, 2013] Graves, A. (2013). Generating sequences with recurrent neural networks. arXiv preprint arXiv:1308.0850.
[Graves & Schmidhuber, 2005] Graves, A., & Schmidhuber, J. (2005). Framewise phoneme classification with bidirectional 1stm and other neural network architectures. Neural networks, 18(5-6), 602– 610.

(2005). Framewise phoneme classification with bidirectional 1stm and other neural network architectures. Neural networks, 18(5-6), 602– 610.
[Hadjis et al., 2016] Hadjis, S., Zhang, C., Mitliagkas, I., Iter, D., & Ré, C. (2016). Omnivore: an optimizer for multi-device deep learning on cpus and gpus. arXiv preprint arXiv:1606.04487.
[He et al., 2017] He, K., Gkioxari, G., Dollár, P., & Girshick, R. (2017). Mask r-cnn. Proceedings of the IEEE international conference on computer vision (pp. 2961–2969).
[He et al., 2015] He, K., Zhang, X., Ren, S., & Sun, J. (2015). Delving deep into rectifiers: surpassing humanlevel performance on imagenet classification. Proceedings of the IEEE international conference on computer vision (pp. 1026–1034).
[He et al., 2016a] He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition.

1026–1034).
[He et al., 2016a] He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep residual learning for image recognition. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 770–778).
[He et al., 2016b] He, K., Zhang, X., Ren, S., & Sun, J. (2016). Identity mappings in deep residual networks. European conference on computer vision (pp. 630–645).
[Hebb & Hebb, 1949] Hebb, D. O., & Hebb, D. (1949). The organization of behavior. Vol. 65. Wiley New York.
[Hendrycks & Gimpel, 2016] Hendrycks, D., & Gimpel, K. (2016). Gaussian error linear units (gelus). arXiv preprint arXiv:1606.08415.
[Hennessy & Patterson, 2011] Hennessy, J. L., & Patterson, D. A. (2011). Computer architecture: a quantitative approach. Elsevier.

[Hennessy & Patterson, 2011] Hennessy, J. L., & Patterson, D. A. (2011). Computer architecture: a quantitative approach. Elsevier.
[Hochreiter et al., 2001] Hochreiter, S., Bengio, Y., Frasconi, P., Schmidhuber, J., & others (2001). Gradient flow in recurrent nets: the difficulty of learning long-term dependencies
[Hochreiter & Schmidhuber, 1997] Hochreiter, S., & Schmidhuber, J. (1997). Long short-term memory. Neural computation, 9(8), 1735–1780.
[Hoyer et al., 2009] Hoyer, P. O., Janzing, D., Mooij, J. M., Peters, J., & Schölkopf, B. (2009). Nonlinear causal discovery with additive noise models. Advances in neural information processing systems (pp. 689– 696).
[Hu et al., 2018] Hu, J., Shen, L., & Sun, G. (2018). Squeeze-and-excitation networks. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 7132–7141).

---

## 第 791 页

[Hu et al., 2020] Hu, Z., Lee, R. K.-W., Aggarwal, C. C., & Zhang, A. (2020). Text style transfer: a review and experimental evaluation. arXiv preprint arXiv:2010.12742.
[Huang et al., 2017] Huang, G., Liu, Z., Van Der Maaten, L., & Weinberger, K. Q. (2017). Densely connected convolutional networks. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 4700–4708).
[Ioffe, 2017] Ioffe, S. (2017). Batch renormalization: towards reducing minibatch dependence in batchnormalized models. Advances in neural information processing systems (pp. 1945–1953).
[Ioffe & Szegedy, 2015] Ioffe, S., & Szegedy, C. (2015). Batch normalization: accelerating deep network training by reducing internal covariate shift. arXiv preprint arXiv:1502.03167.
[Izmailov et al., 2018] Izmailov, P., Podoprikhin, D., Garipov, T., Vetrov, D., & Wilson, A. G. (2018).

[Izmailov et al., 2018] Izmailov, P., Podoprikhin, D., Garipov, T., Vetrov, D., & Wilson, A. G. (2018). Averaging weights leads to wider optima and better generalization. arXiv preprint arXiv:1803.05407.
[Jaeger, 2002] Jaeger, H. (2002). Tutorial on training recurrent neural networks, covering BPPT, RTRL, EKF and the" echo state network" approach. Vol. 5. GMD-Forschungszentrum Informationstechnik Bonn.
[James, 2007] James, W. (2007). The principles of psychology. Vol. 1. Cosimo, Inc.
[Jia et al., 2018] Jia, X., Song, S., He, W., Wang, Y., Rong, H., Zhou, F., others. (2018). Highly scalable deep learning training system with mixed-precision: training imagenet in four minutes. arXiv preprint arXiv:1807.11205.

(2018). Highly scalable deep learning training system with mixed-precision: training imagenet in four minutes. arXiv preprint arXiv:1807.11205.
[Jouppi et al., 2017] Jouppi, N. P., Young, C., Patil, N., Patterson, D., Agrawal, G., Bajwa, R., others. (2017). In-datacenter performance analysis of a tensor processing unit. 2017 ACM/IEEE 44th Annual International Symposium on Computer Architecture (ISCA) (pp. 1-12).
[Karras et al., 2017] Karras, T., Aila, T., Laine, S., & Lehtinen, J. (2017). Progressive growing of gans for improved quality, stability, and variation. arXiv preprint arXiv:1710.10196.
[Kim, 2014] Kim, Y. (2014). Convolutional neural networks for sentence classification. arXiv preprint arXiv:1408.5882.
[Kingma & Ba, 2014] Kingma, D. P., & Ba, J. (2014). Adam: a method for stochastic optimization. arXiv preprint arXiv:1412.6980.

(2014). Adam: a method for stochastic optimization. arXiv preprint arXiv:1412.6980.
[Kolter, 2008] Kolter, Z. (2008). Linear algebra review and reference. Available online: http.
[Koren, 2009] Koren, Y. (2009). Collaborative filtering with temporal dynamics. Proceedings of the 15th ACM SIGKDD international conference on Knowledge discovery and data mining (pp. 447–456).
[Krizhevsky et al., 2012] Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). Imagenet classification with deep convolutional neural networks. Advances in neural information processing systems (pp. 1097– 1105).
[Kung, 1988] Kung, S. Y. (1988). Vlsi array processors. Englewood Cliffs, NJ, Prentice Hall, 1988, 685 p. Research supported by the Semiconductor Research Corp., SDIO, NSF, and US Navy.

---

## 第 792 页

[LeCun et al., 1998] LeCun, Y., Bottou, L., Bengio, Y., Haffner, P., & others. (1998). Gradient-based learning applied to document recognition. Proceedings of the IEEE, 86(11), 2278–2324.
[Li, 2017] Li, M. (2017). Scaling Distributed Machine Learning with System and Algorithm Co-design (Doctoral dissertation). PhD Thesis, CMU.
[Li et al., 2014] Li, M., Andersen, D. G., Park, J. W., Smola, A. J., Ahmed, A., Josifovski, V., Su, B.-Y. (2014). Scaling distributed machine learning with the parameter server. 11th \$|\$USENIX\$|\$ Symposium on Operating Systems Design and Implementation (\$\$OSDI\$\$ 14) (pp. 583–598).
[Lin et al., 2013] Lin, M., Chen, Q., & Yan, S. (2013). Network in network. arXiv preprint arXiv:1312.4400.
[Lin et al., 2017a] Lin, T.-Y., Goyal, P., Girshick, R., He, K., & Dollár, P.

[Lin et al., 2017a] Lin, T.-Y., Goyal, P., Girshick, R., He, K., & Dollár, P. (2017). Focal loss for dense object detection. Proceedings of the IEEE international conference on computer vision (pp. 2980–2988).
[Lin et al., 2010] Lin, Y., Lv, F., Zhu, S., Yang, M., Cour, T., Yu, K., others. (2010). Imagenet classification: fast descriptor coding and large-scale svm training. Large scale visual recognition challenge.
[Lin et al., 2017b] Lin, Z., Feng, M., Santos, C. N. d., Yu, M., Xiang, B., Zhou, B., & Bengio, Y. (2017). A structured self-attentive sentence embedding. arXiv preprint arXiv:1703.03130.
[Lipton & Steinhardt, 2018] Lipton, Z. C., & Steinhardt, J. (2018). Troubling trends in machine learning scholarship. arXiv preprint arXiv:1807.03341.

(2018). Troubling trends in machine learning scholarship. arXiv preprint arXiv:1807.03341.
[Liu et al., 2016] Liu, W., Anguelov, D., Erhan, D., Szegedy, C., Reed, S., Fu, C.-Y., & Berg, A. C. (2016). Ssd: single shot multibox detector. European conference on computer vision (pp. 21–37).
[Liu et al., 2019] Liu, Y., Ott, M., Goyal, N., Du, J., Joshi, M., Chen, D., Stoyanov, V. (2019). Roberta: a robustly optimized bert pretraining approach. arXiv preprint arXiv:1907.11692.
[Long et al., 2015] Long, J., Shelhamer, E., & Darrell, T. (2015). Fully convolutional networks for semantic segmentation. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 3431–3440).
[Loshchilov & Hutter, 2016] Loshchilov, I., & Hutter, F. (2016). Sgdr: stochastic gradient descent with warm restarts.

[Loshchilov & Hutter, 2016] Loshchilov, I., & Hutter, F. (2016). Sgdr: stochastic gradient descent with warm restarts. arXiv preprint arXiv:1608.03983.
[Lowe, 2004] Lowe, D. G. (2004). Distinctive image features from scale-invariant keypoints. International journal of computer vision, 60(2), 91–110.
[Luo et al., 2018] Luo, P., Wang, X., Shao, W., & Peng, Z. (2018). Towards understanding regularization in batch normalization. arXiv preprint.
[Maas et al., 2011] Maas, A. L., Daly, R. E., Pham, P. T., Huang, D., Ng, A. Y., & Potts, C. (2011). Learning word vectors for sentiment analysis. Proceedings of the 49th annual meeting of the association for computational linguistics: Human language technologies-volume 1 (pp. 142–150).
[McCann et al., 2017] McCann, B., Bradbury, J., Xiong, C., & Socher, R. (2017). Learned in translation: contextualized word vectors.

[McCann et al., 2017] McCann, B., Bradbury, J., Xiong, C., & Socher, R. (2017). Learned in translation: contextualized word vectors. Advances in Neural Information Processing Systems (pp. 6294–6305).

---

## 第 793 页

[McCulloch & Pitts, 1943] McCulloch, W. S., & Pitts, W. (1943). A logical calculus of the ideas immanent in nervous activity. The bulletin of mathematical biophysics, 5(4), 115–133.
[Merity et al., 2016] Merity, S., Xiong, C., Bradbury, J., & Socher, R. (2016). Pointer sentinel mixture models. arXiv preprint arXiv:1609.07843.
[Mikolov et al., 2013a] Mikolov, T., Chen, K., Corrado, G., & Dean, J. (2013). Efficient estimation of word representations in vector space. arXiv preprint arXiv:1301.3781.
[Mikolov et al., 2013b] Mikolov, T., Sutskever, I., Chen, K., Corrado, G. S., & Dean, J. (2013). Distributed representations of words and phrases and their compositionality. Advances in neural information processing systems (pp. 3111–3119).

(2013). Distributed representations of words and phrases and their compositionality. Advances in neural information processing systems (pp. 3111–3119).
[Mirhoseini et al., 2017] Mirhoseini, A., Pham, H., Le, Q. V., Steiner, B., Larsen, R., Zhou, Y., Dean, J. (2017). Device placement optimization with reinforcement learning. Proceedings of the 34th International Conference on Machine Learning-Volume 70 (pp. 2430–2439).
[Mnih et al., 2014] Mnih, V., Heess, N., Graves, A., & others. (2014). Recurrent models of visual attention. Advances in neural information processing systems (pp. 2204–2212).
[Nadaraya, 1964] Nadaraya, E. A. (1964). On estimating regression. Theory of Probability & Its Applications, 9(1), 141–142.
[Nesterov & Vial, 2000] Nesterov, Y., & Vial, J.-P. (2000). Confidence level solutions for stochastic programming, Stochastic Programming E-Print Series.
[Nesterov, 2018] Nesterov, Y. (2018). Lectures on convex optimization.

(2000). Confidence level solutions for stochastic programming, Stochastic Programming E-Print Series.
[Nesterov, 2018] Nesterov, Y. (2018). Lectures on convex optimization. Vol. 137. Springer.
[Papineni et al., 2002] Papineni, K., Roukos, S., Ward, T., & Zhu, W.-J. (2002). Bleu: a method for automatic evaluation of machine translation. Proceedings of the 40th annual meeting of the Association for Computational Linguistics (pp. 311–318).
[Parikh et al., 2016] Parikh, A. P., Täckström, O., Das, D., & Uszkoreit, J. (2016). A decomposable attention model for natural language inference. arXiv preprint arXiv:1606.01933.
[Park et al., 2019] Park, T., Liu, M.-Y., Wang, T.-C., & Zhu, J.-Y. (2019). Semantic image synthesis with spatially-adaptive normalization. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (pp. 2337–2346).

(2019). Semantic image synthesis with spatially-adaptive normalization. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (pp. 2337–2346).
[Paulus et al., 2017] Paulus, R., Xiong, C., & Socher, R. (2017). A deep reinforced model for abstractive summarization. arXiv preprint arXiv:1705.04304.
[Pennington et al., 2014] Pennington, J., Socher, R., & Manning, C. (2014). Glove: global vectors for word representation. Proceedings of the 2014 conference on empirical methods in natural language processing (EMNLP) (pp. 1532–1543).
[Peters et al., 2017a] Peters, J., Janzing, D., & Schölkopf, B. (2017). Elements of causal inference: foundations and learning algorithms. MIT press.

---

## 第 794 页

[Peters et al., 2017b] Peters, M., Ammar, W., Bhagavatula, C., & Power, R. (2017). Semi-supervised sequence tagging with bidirectional language models. Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers) (pp. 1756–1765).
[Peters et al., 2018] Peters, M., Neumann, M., Iyyer, M., Gardner, M., Clark, C., Lee, K., & Zettlemoyer, L. (2018). Deep contextualized word representations. Proceedings of the 2018 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, Volume 1 (Long Papers) (pp. 2227–2237).
[Petersen et al., 2008] Petersen, K. B., Pedersen, M. S., & others. (2008). The matrix cookbook. Technical University of Denmark, 7(15), 510.
[Polyak, 1964] Polyak, B. T. (1964). Some methods of speeding up the convergence of iteration methods. USSR Computational Mathematics and Mathematical Physics, 4(5), 1-17.

(1964). Some methods of speeding up the convergence of iteration methods. USSR Computational Mathematics and Mathematical Physics, 4(5), 1-17.
[Radford et al., 2018] Radford, A., Narasimhan, K., Salimans, T., & Sutskever, I. (2018). Improving language understanding by generative pre-training. OpenAI.
[Radford et al., 2019] Radford, A., Wu, J., Child, R., Luan, D., Amodei, D., & Sutskever, I. (2019). Language models are unsupervised multitask learners. OpenAI Blog, 1(8), 9.
[Rajpurkar et al., 2016] Rajpurkar, P., Zhang, J., Lopyrev, K., & Liang, P. (2016). Squad: 100,000+ questions for machine comprehension of text. arXiv preprint arXiv:1606.05250.
[Reddi et al., 2019] Reddi, S. J., Kale, S., & Kumar, S. (2019). On the convergence of adam and beyond. arXiv preprint arXiv:1904.09237.

(2019). On the convergence of adam and beyond. arXiv preprint arXiv:1904.09237.
[Redmon et al., 2016] Redmon, J., Divvala, S., Girshick, R., & Farhadi, A. (2016). You only look once: unified, real-time object detection. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 779–788).
[Reed & DeFreitas, 2015] Reed, S., & De Freitas, N. (2015). Neural programmer-interpreters. arXiv preprint arXiv:1511.06279.
[Ren et al., 2015] Ren, S., He, K., Girshick, R., & Sun, J. (2015). Faster r-cnn: towards real-time object detection with region proposal networks. Advances in neural information processing systems (pp. 91– 99).
[Russell & Norvig, 2016] Russell, S. J., & Norvig, P. (2016). Artificial intelligence: a modern approach. Malaysia; Pearson Education Limited,.

[Russell & Norvig, 2016] Russell, S. J., & Norvig, P. (2016). Artificial intelligence: a modern approach. Malaysia; Pearson Education Limited,.
[Santurkar et al., 2018] Santurkar, S., Tsipras, D., Ilyas, A., & Madry, A. (2018). How does batch normalization help optimization? Advances in Neural Information Processing Systems (pp. 2483–2493).
[Schuster & Paliwal, 1997] Schuster, M., & Paliwal, K. K. (1997). Bidirectional recurrent neural networks. IEEE Transactions on Signal Processing, 45(11), 2673–2681.
[Sennrich et al., 2015] Sennrich, R., Haddow, B., & Birch, A. (2015). Neural machine translation of rare words with subword units. arXiv preprint arXiv:1508.07909.

---

## 第 795 页

[Sergeev & DelBalso, 2018] Sergeev, A., & Del Balso, M. (2018). Horovod: fast and easy distributed deep learning in tensorflow. arXiv preprint arXiv:1802.05799.
[Shao et al., 2020] Shao, H., Yao, S., Sun, D., Zhang, A., Liu, S., Liu, D., Abdelzaher, T. (2020). Controlvae: controllable variational autoencoder. Proceedings of the 37th International Conference on Machine Learning.
[Silver et al., 2016] Silver, D., Huang, A., Maddison, C. J., Guez, A., Sifre, L., Van Den Driessche, G., others. (2016). Mastering the game of go with deep neural networks and tree search. nature, 529(7587), 484.
[Simonyan & Zisserman, 2014] Simonyan, K., & Zisserman, A. (2014). Very deep convolutional networks for large-scale image recognition. arXiv preprint arXiv:1409.1556.
[Smola & Narayanamurthy, 2010] Smola, A., & Narayanamurthy, S.

arXiv preprint arXiv:1409.1556.
[Smola & Narayanamurthy, 2010] Smola, A., & Narayanamurthy, S. (2010). An architecture for parallel topic models. Proceedings of the VLDB Endowment, 3(1-2), 703–710.
[Srivastava et al., 2014] Srivastava, N., Hinton, G., Krizhevsky, A., Sutskever, I., & Salakhutdinov, R. (2014). Dropout: a simple way to prevent neural networks from overfitting. The Journal of Machine Learning Research, 15(1), 1929–1958.
[Strang, 1993] Strang, G. (1993). Introduction to linear algebra. Vol. 3. Wellesley-Cambridge Press Wellesley, MA.
[Sukhbaatar et al., 2015] Sukhbaatar, S., Weston, J., Fergus, R., & others. (2015). End-to-end memory networks. Advances in neural information processing systems (pp. 2440–2448).

(2015). End-to-end memory networks. Advances in neural information processing systems (pp. 2440–2448).
[Sutskever et al., 2013] Sutskever, I., Martens, J., Dahl, G., & Hinton, G. (2013). On the importance of initialization and momentum in deep learning. International conference on machine learning (pp. 1139– 1147).
[Sutskever et al., 2014] Sutskever, I., Vinyals, O., & Le, Q. V. (2014). Sequence to sequence learning with neural networks. Advances in neural information processing systems (pp. 3104–3112).
[Szegedy et al., 2017] Szegedy, C., Ioffe, S., Vanhoucke, V., & Alemi, A. A. (2017). Inception-v4, inceptionresnet and the impact of residual connections on learning. Thirty-First AAAI Conference on Artificial Intelligence.
[Szegedy et al., 2015] Szegedy, C., Liu, W., Jia, Y., Sermanet, P., Reed, S., Anguelov, D., Rabinovich, A. (2015). Going deeper with convolutions.

(2015). Going deeper with convolutions. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 1–9).
[Szegedy et al., 2016] Szegedy, C., Vanhoucke, V., Ioffe, S., Shlens, J., & Wojna, Z. (2016). Rethinking the inception architecture for computer vision. Proceedings of the IEEE conference on computer vision and pattern recognition (pp. 2818–2826).
[Tallec & Ollivier, 2017] Tallec, C., & Ollivier, Y. (2017). Unbiasing truncated backpropagation through time. arXiv preprint arXiv:1705.08209.
