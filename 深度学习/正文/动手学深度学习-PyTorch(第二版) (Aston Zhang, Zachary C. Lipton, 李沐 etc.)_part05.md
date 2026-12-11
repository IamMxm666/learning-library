# 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

> 来源文件：`动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 5/8 部分

---

## 第 377 页

(continued from previous page)





9.5.2 词元化

与8.3节中的字符级词元化不同，在机器翻译中，我们更喜欢单词级词元化（最先进的模型可能使用更高级的词元化技术)。下面的tokenize\_nmt函数对前num\_examples个文本序列对进行词元，其中每个词元要么是一个词，要么是一个标点符号。此函数返回两个词元列表：source和target：source[i]是源语言（这里是英语）第i个文本序列的词元列表，target[i]是目标语言（这里是法语）第i个文本序列的词元列表。



(continues on next page)

---

## 第 378 页

(continued from previous page)

让我们绘制每个文本序列所包含的词元数量的直方图。在这个简单的“英一法”数据集中，大多数文本序列的词元数量少于20个。

---

## 第 379 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 9.5.3 词表

[图像描述] part03_25ff335f984d2f2a6ff7160447540a8f0ce3fa504395a7307f82b3ef8bdb2bf0.jpg

Grouped bar chart comparing sequence-length distributions for “source” and “target” datasets. The x-axis is labeled “# tokens per sequence” (ticks 0, 20, 40, 60); the y-axis is labeled “count” (ticks 0–100000 in 20000 increments). Legend: solid blue = “source”; orange with diagonal hatching = “target.” Most sequences are short: the first token-length bin has about 104,000 source and 94,000 target sequences; the second has about 60,000 source and 67,000 target; counts then drop sharply, with few sequences beyond ~20 tokens. Technical meaning: a histogram of tokenized sequence lengths showing that both datasets are dominated by short sequences, while target has slightly more mid-length sequences and slightly fewer very short ones than source.

9.5.3 词表

由于机器翻译数据集由语言对组成，因此我们可以分别为源语言和目标语言构建两个词表。使用单词级词元化时，词表大小将明显大于使用字符级词元化时的词表大小。为了缓解这一问题，这里我们将出现次数少于2次的低频率词元视为相同的未知（“<unk>”）词元。除此之外，我们还指定了额外的特定词元，例如在小批量时用于将序列填充到相同长度的填充词元（“<pad>”），以及序列的开始词元（“<bos>”）和结束词元(“<eos>”)。这些特殊词元在自然语言处理任务中比较常用。

9.5.

这些特殊词元在自然语言处理任务中比较常用。

9.5.4 加载数据集

回想一下，语言模型中的序列样本都有一个固定的长度，无论这个样本是一个句子的一部分还是跨越了多个句子的一个片断。这个固定长度是由8.3节中的num\_steps（时间步数或词元数量）参数指定的。在机器翻译中，每个样本都是由源和目标组成的文本序列对，其中的每个文本序列可能具有不同的长度。

为了提高计算效率，我们仍然可以通过截断（truncation）和填充（padding）方式实现一次只处理一个小批量的文本序列。

为了提高计算效率，我们仍然可以通过截断（truncation）和填充（padding）方式实现一次只处理一个小批量的文本序列。假设同一个小批量中的每个序列都应该具有相同的长度num\_steps，那么如果文本序列的词元数目少于num\_steps时，我们将继续在其末尾添加特定的“<pad>”词元，直到其长度达到num\_steps；反之，我们将截断文本序列时，只取其前num\_steps个词元，并且丢弃剩余的词元。这样，每个文本序列将具有相同的长度，以便以相同形状的小批量进行加载。

如前所述，下面的truncate\_pad函数将截断或填充文本序列。



(continues on next page)

---

## 第 380 页

(continued from previous page)



现在我们定义一个函数，可以将文本序列转换成小批量数据集用于训练。我们将特定的“<eos>”词元添加到所有序列的末尾，用于表示序列的结束。当模型通过一个词元接一个词元地生成序列进行预测时，生成的“<eos>”词元说明完成了序列输出工作。此外，我们还记录了每个文本序列的长度，统计长度时排除了填充词元，在稍后将要介绍的一些模型会需要这个长度信息。



9.5.5 训练模型

最后，我们定义1oad\_data\_nmt函数来返回数据迭代器，以及源语言和目标语言的两种词表。



(continues on next page)

---

## 第 381 页

(continued from previous page)



下面我们读出“英语一法语”数据集中的第一个小批量数据。





小结

·机器翻译指的是将文本序列从一种语言自动翻译成另一种语言。

·使用单词级词元化时的词表大小，将明显大于使用字符级词元化时的词表大小。为了缓解这一问题，我们可以将低频词元视为相同的未知词元。

·通过截断和填充文本序列，可以保证所有的文本序列都具有相同的长度，以便以小批量的方式加载。

练习

1. 在1oad\_data\_nmt函数中尝试不同的num\_examples参数值。这对源语言和目标语言的词表大小有何影响?

2. 某些语言（例如中文和日语）的文本没有单词边界指示符（例如空格)。对于这种情况，单词级词元化仍然是个好主意吗？为什么？

---

## 第 382 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.6.1:编码器-解码器架构
Context: 正如我们在9.5节中所讨论的，机器翻译是序列转换模型的一个核心问题，其输入和输出都是长度可变的序列。为了处理这种类型的输入和输出，我们可以设计一个包含两个主要组件的架构：第一个组件是一个编码器(encoder):它接受一个长度可变的序列作为输入，并将其转换为具有固定形状的编码状态。

第二个组件是解码器(decoder)：它将固定形状的编码状态映射到长度可变的序列。这被称为编码器-解码器(encoder-decoder)架构，如图9.6.1所示。 我们以英语到法语的机器翻译为例：给定一个英文的输入序列：“They”“are”“watching”“.”。首先，这种“编码器一解码器”架构将长度可变的输入序列编码成一个“状态”，然后对该状态进行解码，一个词元接着一个词元地生成翻译后的序列作为输出：“Ils”“regordent”“.

”。由于“编码器一解码器”架构是形成后续章节中不同序列转换模型的基础，因此本节将把这个架构转换为接口方便后面的代码实现。

9.6 编码器-解码器架构

正如我们在9.5节中所讨论的，机器翻译是序列转换模型的一个核心问题，其输入和输出都是长度可变的序列。为了处理这种类型的输入和输出，我们可以设计一个包含两个主要组件的架构：第一个组件是一个编码器(encoder):它接受一个长度可变的序列作为输入，并将其转换为具有固定形状的编码状态。第二个组件是解码器(decoder)：它将固定形状的编码状态映射到长度可变的序列。这被称为编码器-解码器(encoder-decoder)架构，如图9.6.1所示。

图9.6.1:编码器-解码器架构

我们以英语到法语的机器翻译为例：给定一个英文的输入序列：“They”“are”“watching”“.

”。首先，这种“编码器一解码器”架构将长度可变的输入序列编码成一个“状态”，然后对该状态进行解码，一个词元接着一个词元地生成翻译后的序列作为输出：“Ils”“regordent”“.”。由于“编码器一解码器”架构是形成后续章节中不同序列转换模型的基础，因此本节将把这个架构转换为接口方便后面的代码实现。

9.6.1 编码器

在编码器接口中，我们只指定长度可变的序列作为编码器的输入X。任何继承这个Encoder基类的模型将完成代码实现。

---

## 第 383 页

9.6.2 解码器

在下面的解码器接口中，我们新增一个init\_state函数，用于将编码器的输出（enc\_outputs）转换为编码后的状态。注意，此步骤可能需要额外的输入，例如：输入序列的有效长度，这在9.5.4节中进行了解释。为了逐个地生成长度可变的词元序列，解码器在每个时间步都会将输入（例如：在前一时间步生成的词元）和编码后的状态映射成当前时间步的输出词元。



9.6.3 合并编码器和解码器

总而言之，“编码器-解码器”架构包含了一个编码器和一个解码器，并且还拥有可选的额外的参数。在前向传播中，编码器的输出用于生成编码状态，这个状态又被解码器作为其输入的一部分。

“编码器一解码器”体系架构中的术语状态会启发人们使用具有状态的神经网络来实现该架构。在下一节中，我们将学习如何应用循环神经网络，来设计基于“编码器一解码器”架构的序列转换模型。

---

## 第 384 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.7.1:使用循环神经网络编码器和循环神经网络解码器的序列到序列学习
Context: 遵循编码器一解码器架构的设计原则，循环神经网络编码器使用长度可变的序列作为输入，将其转换为固定形状的隐状态。换言之，输入序列的信息被编码到循环神经网络编码器的隐状态中。

换言之，输入序列的信息被编码到循环神经网络编码器的隐状态中。为了连续生成输出序列的词元，独立的循环神经网络解码器是基于输入序列的编码信息和输出序列已经看见的或者生成的词元来预测下一个词元。图9.7.1演示了如何在机器翻译中使用两个循环神经网络进行序列到序列学习。 在图9.7.1中，特定的“<eos>”表示序列结束词元。一旦输出序列生成此词元，模型就会停止预测。

在图9.7.1中，特定的“<eos>”表示序列结束词元。一旦输出序列生成此词元，模型就会停止预测。在循环神经网络解码器的初始化时间步，有两个特定的设计决定：首先，特定的“<bos>”表示序列开始词元，它是解码器的输入序列的第一个词元。其次，使用循环神经网络编码器最终的隐状态来初始化解码器的隐状态。例如，在(Sutskever et al.,2014)的设计中，正是基于这种设计将输入序列的编码信息送入到解码器中来生成输出序列的。在其他一些设计中(Cho et al.,

,2014)的设计中，正是基于这种设计将输入序列的编码信息送入到解码器中来生成输出序列的。在其他一些设计中(Cho et al.,2014)，如图9.7.1所示，编码器最终的隐状态在每一个时间步都作为解码器的输入序列的一部分。类似于8.3节中语言模型的训练，可以允许标签成为原始的输出序列

小结

• “编码器一解码器”架构可以将长度可变的序列作为输入和输出，因此适用于机器翻译等序列转换问题。

·编码器将长度可变的序列作为输入，并将其转换为具有固定形状的编码状态。

· 解码器将具有固定形状的编码状态映射为长度可变的序列。

练习

1. 假设我们使用神经网络来实现“编码器一解码器”架构，那么编码器和解码器必须是同一类型的神经网络吗?

2. 除了机器翻译，还有其它可以适用于”编码器一解码器“架构的应用吗？Discussions115

9.7 序列到序列学习（seq2seq）

正如我们在9.5节中看到的，机器翻译中的输入序列和输出序列都是长度可变的。为了解决这类问题，我们在9.

5节中看到的，机器翻译中的输入序列和输出序列都是长度可变的。为了解决这类问题，我们在9.6节中设计了一个通用的”编码器一解码器“架构。本节，我们将使用两个循环神经网络的编码器和解码器，并将其应用于序列到序列（sequence to sequence，seq2seq）类的学习任务(Cho et al., 2014, Sutskeveret al., 2014)。

遵循编码器一解码器架构的设计原则，循环神经网络编码器使用长度可变的序列作为输入，将其转换为固定形状的隐状态。换言之，输入序列的信息被编码到循环神经网络编码器的隐状态中。为了连续生成输出序列的词元，独立的循环神经网络解码器是基于输入序列的编码信息和输出序列已经看见的或者生成的词元来预测下一个词元。图9.7.

图9.7.1演示了如何在机器翻译中使用两个循环神经网络进行序列到序列学习。

图9.7.1:使用循环神经网络编码器和循环神经网络解码器的序列到序列学习

在图9.7.1中，特定的“<eos>”表示序列结束词元。一旦输出序列生成此词元，模型就会停止预测。在循环神经网络解码器的初始化时间步，有两个特定的设计决定：首先，特定的“<bos>”表示序列开始词元，它是解码器的输入序列的第一个词元。其次，使用循环神经网络编码器最终的隐状态来初始化解码器的隐状态。例如，在(Sutskever et al.,2014)的设计中，正是基于这种设计将输入序列的编码信息送入到解码器中来生成输出序列的。在其他一些设计中(Cho et al.,2014)，如图9.7.

在其他一些设计中(Cho et al.,2014)，如图9.7.1所示，编码器最终的隐状态在每一个时间步都作为解码器的输入序列的一部分。类似于8.3节中语言模型的训练，可以允许标签成为原始的输出序列，从源序列词元“<bos>”“Ils”“regardent”“.”到新序列词元“Ils”“regardent”“.”“<eos>”来移动预测的位置。下面，我们动手构建图9.7.1的设计，并将基于9.5节中介绍的“英一法”数据集来训练这个机器翻译模型。

115 https://discuss.d21.ai/t/2779

---

## 第 385 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { c } = q ( \mathbf { h } _ { 1 } , \ldots , \mathbf { h } _ { T } ) .\tag{9.7.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { h } _ { t } = f ( \mathbf { x } _ { t } , \mathbf { h } _ { t - 1 } ) .\tag{9.7.1}
$$

9.7.1 编码器

从技术上讲，编码器将长度可变的输入序列转换成形状固定的上下文变量 $\mathbf { \delta } _ { \mathbf { x } , \mathbf { c } , \mathbf { \delta } _ { \mathbf { y } } }$ 并且将输入序列的信息在该上下文变量中进行编 $\sharp _ { \circ } ^ { \underline { { \pi } } }$ 如图9.7.1所示，可以使用循环神经网络来设计编码器。

考虑由一个序列组成的样本(批量大小是1）。假设输入序列是 $x _ { 1 } , \dots , x _ { T }$ ，其中 $x _ { t }$ 是输入文本序列中的第t个词元。

假设输入序列是 $x _ { 1 } , \dots , x _ { T }$ ，其中 $x _ { t }$ 是输入文本序列中的第t个词元。在时间步t，循环神经网络将词元 $x _ { t }$ 的输入特征向量 $\mathbf { x } _ { t }$ 和 $\mathbf { h } _ { t - 1 }$ （即上一时间步的隐状态）转换为 $\mathbf { h } _ { t }$ (即当前步的隐状态)。使用一个函数f来描述循环神经网络的循环层所做的变换：

$$
\mathbf { h } _ { t } = f ( \mathbf { x } _ { t } , \mathbf { h } _ { t - 1 } ) .\tag{9.7.1}
$$

总之，编码器通过选定的函数 $[ q ,$ 将所有时间步的隐状态转换为上下文变量：

$$
\mathbf { c } = q ( \mathbf { h } _ { 1 } , \ldots , \mathbf { h } _ { T } ) .\tag{9.7.

\ldots , \mathbf { h } _ { T } ) .\tag{9.7.2}
$$

比如，当选择 $q ( \mathbf { h } _ { 1 } , \ldots , \mathbf { h } _ { T } ) = \mathbf { h } _ { T }$ 时(就像图9.7.1中一样)，上下文变量仅仅是输入序列在最后时间步的隐状态 $\mathbf { l } _ { T } ,$

到目前为止，我们使用的是一个单向循环神经网络来设计编码器，其中隐状态只依赖于输入子序列，这个子序列是由输入序列的开始位置到隐状态所在的时间步的位置（包括隐状态所在的时间步）组成。我们也可以使用双向循环神经网络构造编码器，其中隐状态依赖于两个输入子序列，两个子序列是由隐状态所在的时间步的位置之前的序列和之后的序列（包括隐状态所在的时间步），因此隐状态对整个序列的信息都进行了编码。

现在，让我们实现循环神经网络编码器。注意，我们使用了嵌入层（embeddinglayer）来获得输入序列中每个词元的特征向量。嵌入层的权重是一个矩阵，其行数等于输入词表的大小(vocab\_size)，其列数等于特征向量的维度（embed\_size)。对于任意输入词元的索引i，嵌入层获取权重矩阵的第i行（从0开始）以返回其特征向量。另外，本文选择了一个多层门控循环单元来实现编码器。



(continues on next page)

---

## 第 386 页

(continued from previous page)



循环层返回变量的说明可以参考8.6节。

下面，我们实例化上述编码器的实现：我们使用一个两层门控循环单元编码器，其隐藏单元数为16。给定一小批量的输入序列x(批量大小为4，时间步为7)。在完成所有时间步后，最后一层的隐状态的输出是一个张量(output由编码器的循环层返回)，其形状为(时间步数，批量大小，隐藏单元数)。





由于这里使用的是门控循环单元，所以在最后一个时间步的多层隐状态的形状是（隐藏层的数量，批量大小，隐藏单元的数量)。如果使用长短期记忆网络，state中还将包含记忆单元信息。

---

## 第 387 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { { \bf s } _ { t ^ { \prime } } = g ( y _ { t ^ { \prime } - 1 } , { \bf c } , { \bf s } _ { t ^ { \prime } - 1 } ) . } \end{array}\tag{9.7.3}
$$

9.7.2 解码器

正如上文提到的，编码器输出的上下文变量c对整个输入序 $\xi | | _ { x _ { 1 } , \dots , x _ { T } }$ 进行编码。来自训练数据集的输出序列 $\langle y _ { 1 } , y _ { 2 } , \ldots , y _ { T ^ { \prime } }$ ，对于每个时间步t′(与输入序列或编码器的时间步t不同)，解码器输出 $\mathsf { I } y _ { t ^ { \prime } }$ 的概率取决于先前的输出子序列 $y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 }$ 和上下文变量 $\mathbf { \delta } ( \mathbf { c } ,$ 即 $P ( y _ { t ^ { \prime } } \mid y _ { 1 } , . . .

. . , y _ { t ^ { \prime } - 1 } , \mathbf { c } )$ O

为了在序列上模型化这种条件概率，我们可以使用另一个循环神经网络作为解码器。在输出序列上的任意时间步t'，循环神经网络将来自上一时间步的输出 $\mathsf { I } y _ { t ^ { \prime } - 1 }$ 和上下文变量c作为其输入，然后在当前时间步将它们和上一隐状态 $\pmb { \mathscr { s } } _ { t ^ { \prime } - 1 }$ 转换为隐状态 $\mathbf { s } _ { t ^ { \prime } \circ }$ 因此，可以使用函数 $\it { 5 g }$ 来表示解码器的隐藏层的变换：

$$
\begin{array} { r } { { \bf s } _ { t ^ { \prime } } = g ( y _ { t ^ { \prime } - 1 } , { \bf c } , { \bf s } _ { t ^ { \prime } - 1 } ) . }

\end{array}\tag{9.7.3}
$$

在获得解码器的隐状态之后，我们可以使用输出层和softmax操作来计算在时间步t′时输 $\ H _ { y _ { t ^ { \prime } } }$ 的条件概率分布 $P ( y _ { t ^ { \prime } } \mid y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 } , \mathbf { c } ) ,$ 0

根据图9.7.1，当实现解码器时，我们直接使用编码器最后一个时间步的隐状态来初始化解码器的隐状态。这就要求使用循环神经网络实现的编码器和解码器具有相同数量的层和隐藏单元。为了进一步包含经过编码的输入序列的信息，上下文变量在所有的时间步与解码器的输入进行拼接(concatenate)。为了预测输出词元的概率分布，在循环神经网络解码器的最后一层使用全连接层来变换隐状态。

下面，我们用与前面提到的编码器中相同的超参数来实例化解码器。如我们所见，解码器的输出形状变为（批

---

## 第 388 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.7.2:循环神经网络编码器-解码器模型中的层
Context: 总之，上述循环神经网络“编码器一解码器”模型中的各层如图9.7.2所示。 9.7.3 损失函数

量大小，时间步数，词表大小)，其中张量的最后一个维度存储预测的词元分布。





总之，上述循环神经网络“编码器一解码器”模型中的各层如图9.7.2所示。

图9.7.2:循环神经网络编码器-解码器模型中的层

9.7.3 损失函数

在每个时间步，解码器预测了输出词元的概率分布。类似于语言模型，可以使用softmax来获得分布，并通过计算交叉熵损失函数来进行优化。回想一下9.5节中，特定的填充词元被添加到序列的末尾，因此不同长度的序列可以以相同形状的小批量加载。但是，我们应该将填充词元的预测排除在损失函数的计算之外。

但是，我们应该将填充词元的预测排除在损失函数的计算之外。

为此，我们可以使用下面的sequence\_mask函数通过零值化屏蔽不相关的项，以便后面任何不相关预测的计算都是与零的乘积，结果都等于零。例如，如果两个序列的有效长度（不包括填充词元）分别为1和2，则第一个序列的第一项和第二个序列的前两项之后的剩余项将被清除为零。



(continues on next page)

---

## 第 389 页

(continued from previous page)





我们还可以使用此函数屏蔽最后几个轴上的所有项。如果愿意，也可以使用指定的非零值来替换这些项。





现在，我们可以通过扩展softmax交叉熵损失函数来遮蔽不相关的预测。最初，所有预测词元的掩码都设置为1。一旦给定了有效长度，与填充词元对应的掩码将被设置为0。最后，将所有词元的损失乘以掩码，以过滤掉损失中填充词元产生的不相关预测。



我们可以创建三个相同的序列来进行代码健全性检查，然后分别指定这些序列的有效长度为4、2和0。结果就是，第一个序列的损失应为第二个序列的两倍，而第三个序列的损失应为零。

---

## 第 390 页

9.7.4 训练

在下面的循环训练过程中，如图9.7.1所示，特定的序列开始词元（“<bos>”）和原始的输出序列（不包括序列结束词元“<eos>”）拼接在一起作为解码器的输入。这被称为强制教学(teacherforcing)，因为原始的输出序列（词元的标签）被送入解码器。或者，将来自上一个时间步的预测得到的词元作为解码器的当前输入。



(continues on next page)

---

## 第 391 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 9.7. 序列到序列学习(seq2seq)

[图像描述] part03_e447892ab5843d2671acafc223b1e216f3b8c2894ae41af95f483e37ec32706b.jpg

Line plot titled by axis labels only: y-axis “loss” (ticks 0.05, 0.10, 0.15, 0.20) and x-axis “epoch” (ticks 50, 100, 150, 200, 250, 300). A single blue curve starts near loss 0.20 at epoch 0, drops steeply through about 0.06 near epoch 50 and 0.04 near epoch 100, then gradually flattens, ending near 0.02 by epoch 300. Gray gridlines are visible; there is no legend. Educational/technical meaning: a typical machine-learning training-loss curve, showing rapid early improvement followed by plateau/convergence as training epochs increase.

(continued from previous page)



现在，在机器翻译数据集上，我们可以创建和训练一个循环神经网络“编码器一解码器”模型用于序列到序列的学习。

---

## 第 392 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.7.3: 使用循环神经网络编码器-解码器逐词元地预测输出序列。
Context: 为了采用一个接着一个词元的方式预测输出序列，每个解码器当前时间步的输入都将来自于前一时间步的预测词元。与训练类似，序列开始词元 $( ^ { 6 6 } { < } \mathrm { b o s } > ^ { 3 3 } )$ 在初始时间步被输入到解码器中。

该预测过程如图9.7.3所示，当输出序列的预测遇到序列结束词元 $( ^ { 6 6 } < \mathsf { e o s } > ^ { 7 9 } )$ 时，预测就结束了。 我们将在9.8节中介绍不同的序列生成策略。

9.7.5 预测

为了采用一个接着一个词元的方式预测输出序列，每个解码器当前时间步的输入都将来自于前一时间步的预测词元。与训练类似，序列开始词元 $( ^ { 6 6 } { < } \mathrm { b o s } > ^ { 3 3 } )$ 在初始时间步被输入到解码器中。该预测过程如图9.7.3所示，当输出序列的预测遇到序列结束词元 $( ^ { 6 6 } < \mathsf { e o s } > ^ { 7 9 } )$ 时，预测就结束了。

图9.7.3: 使用循环神经网络编码器-解码器逐词元地预测输出序列。

我们将在9.8节中介绍不同的序列生成策略。

---

## 第 393 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\exp \left( \operatorname* { m i n } \left( 0 , 1 - { \frac { \mathrm { l e n } _ { \mathrm { l a b e l } } } { \mathrm { l e n } _ { \mathrm { p r e d } } } } \right) \right) \prod _ { n = 1 } ^ { k } p _ { n } ^ { 1 / 2 ^ { n } } ,\tag{9.7.4}
$$

(continued from previous page)

9.7.6 预测序列的评估

我们可以通过与真实的标签序列进行比较来评估预测序列。虽然(Papinenietal.,2002)提出的BLEU(bilingualevaluationunderstudy）最先是用于评估机器翻译的结果，但现在它已经被广泛用于测量许多应用的输出序列的质量。原则上说，对于预测序列中的任意n元语法(n-grams)，BLEU的评估都是这个n元语法是否出现在标签序列中。

我们将BLEU定义为：

$$
\exp \left( \operatorname* { m i n } \left( 0 , 1 - { \frac { \mathrm { l e n } _ { \mathrm { l a b e l } } } { \mathrm { l e n } _ { \mathrm { p r e d } } } } \right) \right) \prod _ { n = 1 } ^ { k } p _ { n } ^ { 1 / 2 ^ { n } } ,\tag{9.7.

\tag{9.7.4}
$$

其中 $\scriptstyle { \mathrm { l e n } } _ { \mathrm { l a b e l } }$ 表示标签序列中的词元数和 $1 \mathrm { e n } _ { \mathrm { p r e d } }$ 表示预测序列中的词元数，k是用于匹配的最长的n元语法。另外，用 $p _ { n }$ 表示n元语法的精确度，它是两个数量的比值：第一个是预测序列与标签序列中匹配的n元语法的数量，第二个是预测序列中n元语法的数量的比率。具体地说，给定标签序列A、B、C、D、E、F和预测序列A、B、B、C、D，我们有 $p _ { 1 } = 4 / 5 \small { \cdot } p _ { 2 } = 3 / 4 , p _ { 3 } = 1 / 3 \nexists \mathbb { H } p _ { 4 } = 0 _ { \circ }$

根据(9.7.

p _ { 3 } = 1 / 3 \nexists \mathbb { H } p _ { 4 } = 0 _ { \circ }$

根据(9.7.4)中BLEU的定义，当预测序列与标签序列完全相同时，BLEU为1。此外，由于n元语法越长则匹配难度越大，所以BLEU为更长的n元语法的精确度分配更大的权重。具体来说，当 $p _ { n }$ 固定时， $p _ { n } ^ { 1 / 2 ^ { n } }$ 会随着n的增长而增加（原始论文使用 $p _ { n } ^ { 1 / n } )$ 。而且，由于预测的序列越短获得的 $| p _ { n }$ 值越高，所以(9.7.4)中乘法项之前的系数用于惩罚较短的预测序列。

7.4)中乘法项之前的系数用于惩罚较短的预测序列。例如，当k=2时，给定标签序列A、B、C、D、E、F和预测序列A、 $B ,$ 尽管 $p _ { 1 } = p _ { 2 } = 1$ ，惩罚因 $\mp \mathrm { e x p } ( 1 - 6 / 2 ) \approx 0 . 1 4$ 会降低BLEU。

BLEU的代码实现如 $\mathsf { F } _ { \circ }$



(continues on next page)

---

## 第 394 页

(continued from previous page)



最后，利用训练好的循环神经网络“编码器一解码器”模型，将几个英语句子翻译成法语，并计算BLEU的最终结果。





小结

·根据“编码器-解码器”架构的设计，我们可以使用两个循环神经网络来设计一个序列到序列学习的模型。

· 在实现编码器和解码器时，我们可以使用多层循环神经网络。

· 我们可以使用遮蔽来过滤不相关的计算，例如在计算损失时。

·在“编码器一解码器”训练中，强制教学方法将原始输出序列（而非预测结果）输入解码器。

·BLEU是一种常用的评估方法，它通过测量预测序列和标签序列之间的n元语法的匹配度来评估预测。

练习

1. 试着通过调整超参数来改善翻译效果。

2.

试着通过调整超参数来改善翻译效果。

2. 重新运行实验并在计算损失时不使用遮蔽，可以观察到什么结果？为什么会有这个结果？

3. 如果编码器和解码器的层数或者隐藏单元数不同，那么如何初始化解码器的隐状态？

4. 在训练中，如果用前一时间步的预测输入到解码器来代替强制教学，对性能有何影响？

5. 用长短期记忆网络替换门控循环单元重新运行实验。

6. 有没有其他方法来设计解码器的输出层?

---

## 第 395 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.8.1:在每个时间步，贪心搜索选择具有最高条件概率的词元
Context: 一旦输出序列包含了“<eos>”或者达到其最大长度T′，则输出完成。 如图9.8.

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y _ { t ^ { \prime } } = \underset { y \in \mathcal { Y } } { \operatorname { a r g m a x } } P ( y \mid y _ { 1 } , \dotsc , y _ { t ^ { \prime } - 1 } , \mathbf { c } )\tag{9.8.1}
$$

如图9.8.1中，假设输出中有四个词元 $^ { \kappa } \mathrm { A } ^ { \prime \prime } ^ { \kappa } \mathrm { B } ^ { \prime \prime } \mathrm { C } ^ { \prime \prime }$ 和 $^ { 6 6 } < \mathrm { e o s } > ^ { 3 9 } \mathrm { c }$ 每个时间步下的四个数字分别表示在该时间步生成 $^ {  } \mathrm { A } ^ { \prime \prime } \ ^ {  } \mathrm { B } ^ { \prime \prime } \ ^ {  } \mathrm { C } ^ { \prime \prime }$ 和“<eos>”的条件概率。在每个时间步，贪心搜索选择具有最高条件概率的词元。

在每个时间步，贪心搜索选择具有最高条件概率的词元。因此，将在图9.8.1中预测输出序列 $^ { \kappa } \mathrm { A } ^ { \prime \prime

9.8 束搜索

在9.7节中，我们逐个预测输出序列，直到预测序列中出现特定的序列结束词元 $^ { 6 6 } < \mathrm { e o s } > ^ { 5 9 } ,$ 本节将首先介绍贪心搜索（greedy search）策略，并探讨其存在的问题，然后对比其他替代策略：穷举搜索（exhaustive search)和束搜索(beam search)。

在正式介绍贪心搜索之前，我们使用与9.7节中相同的数学符号定义搜索问题。在任意时间步t′，解码器输出 $y _ { t ^ { \prime } }$ 的概率取决于时间步t'之前的输出子序列 $y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 }$ 和对输入序列的信息进行编码得到的上下文变量c。

\ldots , y _ { t ^ { \prime } - 1 }$ 和对输入序列的信息进行编码得到的上下文变量c。为了量化计算代价，用y表示输出词表，其中包含“<eos>”，所以这个词汇集合的基数||就是词表的大小。我们还将输出序列的最大词元数指定为T′。因此，我们的目标是从所有 $\cdot O ( | \boldsymbol { \mathcal { V } } | ^ { T ^ { \prime } }$ )个可能的输出序列中寻找理想的输出。当然，对于所有输出序列，在“<eos>”之后的部分（非本句）将在实际输出中丢弃。

9.8.1 贪心搜索

首先，让我们看看一个简单的策略：贪心搜索，该策略已用于9.7节的序列预测。

8.1 贪心搜索

首先，让我们看看一个简单的策略：贪心搜索，该策略已用于9.7节的序列预测。对于输出序列的每一时间步t′，我们都将基于贪心搜索从y中找到具有最高条件概率的词元，即：

$$
y _ { t ^ { \prime } } = \underset { y \in \mathcal { Y } } { \operatorname { a r g m a x } } P ( y \mid y _ { 1 } , \dotsc , y _ { t ^ { \prime } - 1 } , \mathbf { c } )\tag{9.8.1}
$$

一旦输出序列包含了“<eos>”或者达到其最大长度T′，则输出完成。

图9.8.1:在每个时间步，贪心搜索选择具有最高条件概率的词元

如图9.8.

图9.8.1:在每个时间步，贪心搜索选择具有最高条件概率的词元

如图9.8.1中，假设输出中有四个词元 $^ { \kappa } \mathrm { A } ^ { \prime \prime } ^ { \kappa } \mathrm { B } ^ { \prime \prime } \mathrm { C } ^ { \prime \prime }$ 和 $^ { 6 6 } < \mathrm { e o s } > ^ { 3 9 } \mathrm { c }$ 每个时间步下的四个数字分别表示在该时间步生成 $^ {  } \mathrm { A } ^ { \prime \prime } \ ^ {  } \mathrm { B } ^ { \prime \prime } \ ^ {  } \mathrm { C } ^ { \prime \prime }$ 和“<eos>”的条件概率。在每个时间步，贪心搜索选择具有最高条件概率的词元。因此，将在图9.8.

在每个时间步，贪心搜索选择具有最高条件概率的词元。因此，将在图9.8.1中预测输出序列 $^ { \kappa } \mathrm { A } ^ { \prime \prime } ^ { \kappa } \mathrm { B } ^ { \prime \prime } \mathrm { C } ^ { \prime \prime }$ 和 $^ { 6 6 } < \mathrm { e o s } > _ { \mathrm { ~ o ~ } } ^ { 9 9 }$ 这个输出序列的条件概率是 $0 . 5 \times 0 . 4 \times 0 . 4 \times 0 . 6 = 0 .

5 \times 0 . 4 \times 0 . 4 \times 0 . 6 = 0 . 0 4 8 _ { \circ }$ 那么贪心搜索存在的问题是什么呢？现实中，最优序列（optimal sequence）应该是最大化 $\textstyle \prod _ { t ^ { \prime } = 1 } ^ { T ^ { \prime } } P ( y _ { t ^ { \prime } } \mid$ $y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 } , \mathbf { c } )$ 值的输出序列，这是基于输入序列生成输出序列的条件概率。然而，贪心搜索无法保证得到最优序列。

116https://discuss.d21.ai/t/2782

---

## 第 396 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.8.2:在时间步2，选择具有第二高条件概率的词元 $^ { 6 6 } { \mathrm { C } } ^ { 7 }$ (而非最高条件概率的词元)
Context: 377 图9.8.2中的另一个例子阐述了这个问题。与图9.8.1不同，在时间步2中，我们选择图9.8.

8.2中的另一个例子阐述了这个问题。与图9.8.1不同，在时间步2中，我们选择图9.8.2中的词元 $^ { 6 6 } { \mathrm { C } } ^ { 9 } ,$ 它具有第二高的条件概率 $\hat { \sf z } _ { \mathrm { o } }$ 由于时间步3所基于的时间步1和2处的输出子序列已从图9.8.1中的 $^ { 6 6 } { \mathrm { A } } ^ { \prime \prime }$ 和 $ { ^ { 6 } \mathrm { \Delta B } } ^ { \prime \prime }$ 改变为图9.8.

8.2中的 $^ { 6 6 } { \mathrm { A } } ^ { \prime \prime }$ 和 $^ { 6 6 } \mathrm { C } ^ { \prime 5 }$ ，因此时间步3处的每个词元的条件概率也在图9.8.2中改变。假设我们在时间步3选择词元 $ { ^ { 6 } \mathrm { \Delta B } } ^ { \prime \prime }$ ，于是当前的时

图9.8.2:在时间步2，选择具有第二高条件概率的词元 $^ { 6 6 } { \mathrm { C } } ^ { 7 }$ (而非最高条件概率的词元)

图9.8.2中的另一个例子阐述了这个问题。与图9.8.1不同，在时间步2中，我们选择图9.8.2中的词元 $^ { 6 6 } { \mathrm { C } } ^ { 9 } ,$ 它具有第二高的条件概率 $\hat { \sf z } _ { \mathrm { o } }$ 由于时间步3所基于的时间步1和2处的输出子序列已从图9.8.1中的 $^ { 6 6 } { \mathrm { A } } ^ { \prime \prime }$ 和 $ { ^ { 6 } \mathrm { \Delta B } } ^ { \prime \prime }$ 改变为图9.8.

8.2中的 $^ { 6 6 } { \mathrm { A } } ^ { \prime \prime }$ 和 $^ { 6 6 } \mathrm { C } ^ { \prime 5 }$ ，因此时间步3处的每个词元的条件概率也在图9.8.2中改变。假设我们在时间步3选择词元 $ { ^ { 6 } \mathrm { \Delta B } } ^ { \prime \prime }$ ，于是当前的时间步4基于前三个时间步的输出子序列 $^ { 6 6 } { \mathrm { A } } ^ { 9 5 } { \mathrm { C } } ^ { 9 5 }$ 和 $ { ^ { 6 } \mathrm { \Delta B } } ^ { \prime \mathrm { 3 } }$ 为条件，这与图9.8.1中的 $^ { 6 } \mathrm { A } ^ { 9 } \ ^ { 6 } \mathrm { B } ^ { 9 }$ 和 $^ { 6 6 } { \mathrm { C } } ^ { 7 9 }$ 不同。因此，在图9.8.

因此，在图9.8.2中的时间步4生成每个词元的条件概率也不同于图9.8.1中的条件概率。结果，图9.8.2中的输出序列 $\mathrm { } ^ { 6 6 } \mathrm { A } ^ { 9 5 } \mathrm { \Sigma ^ { 6 6 } \Sigma ^ { 6 5 } B } ^ { 9 5 }$ 和 $^ { 6 6 } < \mathsf { e o s } > ^ { 5 5 }$ 的条件概率为 $0 . 5 \times 0 . 3 \times 0 . 6 \times 0 . 6 = 0 . 0 5 4$ ，这大于图9.8.1中的贪心搜索的条件概率。

3 \times 0 . 6 \times 0 . 6 = 0 . 0 5 4$ ，这大于图9.8.1中的贪心搜索的条件概率。这个例子说明：贪心搜索获得的输出序列 $^ { \mathrm { 4 } } \mathrm { A } ^ { \mathrm { 3 } } \ ^ { \mathrm { 4 } } \mathrm { B } ^ { \mathrm { 3 } } \ ^ { \mathrm { 4 } } \mathrm { C } ^ { \mathrm { 3 } }$ 和 $^ { 6 6 } < \mathsf { e o s } > ^ { 5 5 }$ 不一定是最佳序列。

9.8.2 穷举搜索

如果目标是获得最优序列，我们可以考虑使用穷举搜索(exhaustivesearch)：穷举地列举所有可能的输出序列及其条件概率，然后计算输出条件概率最高的一个。

虽然我们可以使用穷举搜索来获得最优序列，但其计算量 $\boldsymbol { \mathcal { O } } ( | \boldsymbol { \mathcal { V } } | ^ { T ^ { \prime } } )$ 可能高的惊人。例如，当 $| \mathcal { V } | = 1 0 0 0 0 \mathcal { \hat { H } } \mathbb { H } T ^ { \prime } =$ 10时，我们需要评估 $1 0 0 0 0 ^ { 1 0 } = 1 0 ^ { 4 0 }$ 序列，这是一个极大的数，现有的计算机几乎不可能计算它。然而，贪心搜索的计算量 $\mathcal { O } ( | \mathcal { V } | T ^ { \prime } )$ 通它要显著地小于穷举搜索。

例如，当 $| \mathcal { V } | = 1 0 0 0 0 \hat { \star } \mathrm { H } T ^ { \prime } = 1 0 \mathsf { H } \hat { \star } \mathrm { J }$ ，我们只需要评估 $1 0 0 0 0 \times 1 0 = 1 0 ^ { 5 } \cdot$ 个序列。

9.8.3 束搜索

那么该选取哪种序列搜索策略呢？如果精度最重要，则显然是穷举搜索。如果计算成本最重要，则显然是贪心搜索。而束搜索的实际应用则介于这两个极端之间。

束搜索（beamsearch）是贪心搜索的一个改进版本。它有一个超参数，名为束宽 $\mathrm { ( b e a m \ s i z e ) } k _ { \circ }$ 在时间步1，我们选择具有最高条件概率的k个词元。

这k个词元将分别是k个候选输出序列的第一个词 $\overline { { \pi } } _ { \circ }$ 在随后的每个时间步，基于上一时间步的k个候选输出序列，我们将继续从 $. k \left| \mathcal { V } \right|$ 个可能的选择中挑出具有最高条件概率的k个候选输出序列。

---

## 第 397 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { c } { P ( A , B , y _ { 3 } \mid { \bf c } ) = P ( A , B \mid { \bf c } ) P ( y _ { 3 } \mid A , B , { \bf c } ) , } \\
 { P ( C , E , y _ { 3 } \mid { \bf c } ) = P ( C , E \mid { \bf c } ) P ( y _ { 3 } \mid C , E , { \bf c } ) , } \end{array}\tag{9.8.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { P ( A , y _ { 2 } \mid \mathbf { c } ) = P ( A \mid \mathbf { c } ) P ( y _ { 2 } \mid A , \mathbf { c } ) , } \\
 { P ( C , y _ { 2 } \mid \mathbf { c } ) = P ( C \mid \mathbf { c } ) P ( y _ { 2 } \mid C , \mathbf { c } ) , } \end{array}\tag{9.8.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { 1 } { L ^ { \alpha } } } \log P ( y _ { 1 } , \ldots , y _ { L } \mid \mathbf { e } ) = { \frac { 1 } { L ^ { \alpha } } } \sum _ { t ^ { \prime } = 1 } ^ { L } \log P ( y _ { t ^ { \prime } } \mid y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 } , \mathbf { e } ) ,\tag{9.8.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图9.8.3:束搜索过程（束宽：2，输出序列的最大长度：3)。候选输出序列是A、C、AB、CE、ABD和CED
Context: 9.

现代循环神经网络 图9.8.3演示了束搜索的过程。假设输出的词表只包含五个元素： $\mathcal { Y } = \{ A , B , C , D , E \}$ ，其中有一个是 $^ { * 6 } < \mathrm { e o s } > ^ { " } ,$ 设置束宽为2，输出序列的最大长度为3。在时间步1，假设具有最高条件概率 $P ( y _ { 1 } \mid \mathbf { c } )$ 的词元是A和 $\boldsymbol { { \vert C _ { \circ } } }$ 在时间步2，我们计算所有 $y _ { 2 } \in \mathcal { V }$ 为：

图9.8.3:束搜索过程（束宽：2，输出序列的最大长度：3)。候选输出序列是A、C、AB、CE、ABD和CED

图9.8.3演示了束搜索的过程。假设输出的词表只包含五个元素： $\mathcal { Y } = \{ A , B , C , D , E \}$ ，其中有一个是 $^ { * 6 } < \mathrm { e o s } > ^ { " } ,$ 设置束宽为2，输出序列的最大长度为3。在时间步1，假设具有最高条件概率 $P ( y _ { 1 } \mid \mathbf { c } )$ 的词元是A和 $\boldsymbol { { \vert C _ { \circ } } }$ 在时间步2，我们计算所有 $y _ { 2 } \in \mathcal { V }$ 为：

$$
\begin{array} { l } { P ( A , y _ { 2 } \mid \mathbf { c } ) = P ( A \mid \mathbf { c } ) P ( y _ { 2 } \mid A , \mathbf { c } ) ,

y _ { 2 } \mid \mathbf { c } ) = P ( A \mid \mathbf { c } ) P ( y _ { 2 } \mid A , \mathbf { c } ) , } \\
 { P ( C , y _ { 2 } \mid \mathbf { c } ) = P ( C \mid \mathbf { c } ) P ( y _ { 2 } \mid C , \mathbf { c } ) , } \end{array}\tag{9.8.2}
$$

从这十个值中选择最大的两个，比如 $P ( A , B \mid \mathbf { c } )$ 和 $P ( C , E \mid \mathbf { c } ) _ { }$ 。然后在时间步3，我们计算所有 $y _ { 3 } \in \mathcal { V }$ 为：

$$
\begin{array} { c } { P ( A , B , y _ { 3 } \mid { \bf c } ) = P ( A , B \mid { \bf c } ) P ( y _ { 3 } \mid A , B , { \bf c } ) , } \\
 { P ( C , E , y _ { 3 } \mid { \bf c } ) = P ( C ,

B , { \bf c } ) , } \\
 { P ( C , E , y _ { 3 } \mid { \bf c } ) = P ( C , E \mid { \bf c } ) P ( y _ { 3 } \mid C , E , { \bf c } ) , } \end{array}\tag{9.8.3}
$$

从这十个值中选择最大的两个，即 $P ( A , B , D \mid { \bf c } )$ 和 $P ( C , E , D \mid { \bf c } )$ ，我们会得到六个候选输出序列：(1）A；(2)C; (3) A, B; (4) C, E; (5) A, B, D; (6) $C , E , D _ { \circ }$

最后，基于这六个序列（例如，丢弃包括 $^ { 6 6 } < \mathsf { e o s } > ^ { 5 5 }$ 和之后的部分)，我们获得最终候选输出序列集合。

然后我们选择其中条件概率乘积最高的序列作为输出序列：

$$
{ \frac { 1 } { L ^ { \alpha } } } \log P ( y _ { 1 } , \ldots , y _ { L } \mid \mathbf { e } ) = { \frac { 1 } { L ^ { \alpha } } } \sum _ { t ^ { \prime } = 1 } ^ { L } \log P ( y _ { t ^ { \prime } } \mid y _ { 1 } , \ldots , y _ { t ^ { \prime } - 1 } , \mathbf { e } ) ,\tag{9.8.4}
$$

其中L是最终候选序列的长度， $\alpha .$ 通常设置为0.75。因为一个较长的序列在(9.8.4)的求和中会有更多的对数项，因此分母中的Lα用于惩罚长序列。

束搜索的计算量为 $\mathcal { O } ( k | \mathcal { V } | T ^ { \prime } )$ ，这个结果介于贪心搜索和穷举搜索之间。

实际上，贪心搜索可以看作一种束宽为1的特殊类型的束搜索。通过灵活地选择束宽，束搜索可以在正确率和计算代价之间进行权衡。

---

## 第 398 页

小结

·序列搜索策略包括贪心搜索、穷举搜索和束搜索。

· 贪心搜索所选取序列的计算量最小，但精度相对较低。

· 穷举搜索所选取序列的精度最高，但计算量最大。

· 束搜索通过灵活选择束宽，在正确率和计算代价之间进行权衡。

练习

1. 我们可以把穷举搜索看作一种特殊的束搜索吗？为什么？

2. 在9.7节的机器翻译问题中应用束搜索。束宽是如何影响预测的速度和结果的？

3. 在8.5节中，我们基于用户提供的前缀，通过使用语言模型来生成文本。这个例子中使用了哪种搜索策略？可以改进吗？

Discussions117

117 https://discuss.d21.ai/t/5768

---

## 第 399 页

注意力机制

灵长类动物的视觉系统接受了大量的感官输入，这些感官输入远远超过了大脑能够完全处理的程度。然而，并非所有刺激的影响都是相等的。意识的聚集和专注使灵长类动物能够在复杂的视觉环境中将注意力引向感兴趣的物体，例如猎物和天敌。只关注一小部分信息的能力对进化更加有意义，使人类得以生存和成功。

自19世纪以来，科学家们一直致力于研究认知神经科学领域的注意力。本章的很多章节将涉及到一些研究。

首先回顾一个经典注意力框架,解释如何在视觉场景中展开注意力。受此框架中的注意力提示(attentioncues)的启发，我们将设计能够利用这些注意力提示的模型。

受此框架中的注意力提示(attentioncues)的启发，我们将设计能够利用这些注意力提示的模型。1964年的Nadaraya-Waston核回归(kernelregression)正是具有注意力机制（attentionmechanism）的机器学习的简单演示。

然后继续介绍的是注意力函数，它们在深度学习的注意力模型设计中被广泛使用。具体来说，我们将展示如何使用这些函数来设计Bahdanau注意力。Bahdanau注意力是深度学习中的具有突破性价值的注意力模型，它双向对齐并且可以微分。

最后将描述仅仅基于注意力机制的Transformer架构，该架构中使用了多头注意力（multi-head attention）和自注意力(self-attention)。自2017年横空出世，Transformer一直都普遍存在于现代的深度学习应用中，例如语言、视觉、语音和强化学习领域。

---

## 第 400 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.1.1:由于突出性的非自主性提示(红杯子)，注意力不自主地指向了咖啡杯
Context: 非自主性提示是基于环境中物体的突出性和易见性。想象一下，假如我们面前有五个物品：一份报纸、一篇研究论文、一杯咖啡、一本笔记本和一本书，就像图10.1.1。

1.1。所有纸制品都是黑白印刷的，但咖啡杯是红色的。换句话说，这个咖啡杯在这种视觉环境中是突出和显眼的，不由自主地引起人们的注意。所以我们会把视力最敏锐的地方放到咖啡上，如图10.1.1所示。 382

10.1 注意力提示

感谢读者对本书的关注，因为读者的注意力是一种稀缺的资源：此刻读者正在阅读本书(而忽略了其他的书)，因此读者的注意力是用机会成本（与金钱类似）来支付的。为了确保读者现在投入的注意力是值得的，作者们尽全力（全部的注意力）创作一本好书。

自经济学研究稀缺资源分配以来，人们正处在“注意力经济”时代，即人类的注意力被视为可以交换的、有限的、有价值的且稀缺的商品。

许多商业模式也被开发出来去利用这一点：在音乐或视频流媒体服务上，人们要么消耗注意力在广告上，要么付钱来隐藏广告；为了在网络游戏世界的成长，人们要么消耗注意力在游戏战斗中，从而帮助吸引新的玩家，要么付钱立即变得强大。总之，注意力不是免费的。

注意力是稀缺的，而环境中的干扰注意力的信息却并不少。比如人类的视觉神经系统大约每秒收到10°位的信息，这远远超过了大脑能够完全处理的水平。幸运的是，人类的祖先已经从经验（也称为数据）中认识到“并非感官的所有输入都是一样的”。

幸运的是，人类的祖先已经从经验（也称为数据）中认识到“并非感官的所有输入都是一样的”。在整个人类历史中，这种只将注意力引向感兴趣的一小部分信息的能力使人类的大脑能够更明智地分配资源来生存、成长和社交，例如发现天敌、找寻食物和伴侣。

10.1.1 生物学中的注意力提示

注意力是如何应用于视觉世界中的呢？这要从当今十分普及的双组件（two-component）的框架开始讲起：这个框架的出现可以追溯到19世纪90年代的威廉·詹姆斯，他被认为是“美国心理学之父”(James,2007)。在这个框架中，受试者基于非自主性提示和自主性提示有选择地引导注意力的焦点。

2007)。在这个框架中，受试者基于非自主性提示和自主性提示有选择地引导注意力的焦点。

非自主性提示是基于环境中物体的突出性和易见性。想象一下，假如我们面前有五个物品：一份报纸、一篇研究论文、一杯咖啡、一本笔记本和一本书，就像图10.1.1。所有纸制品都是黑白印刷的，但咖啡杯是红色的。换句话说，这个咖啡杯在这种视觉环境中是突出和显眼的，不由自主地引起人们的注意。所以我们会把视力最敏锐的地方放到咖啡上，如图10.1.1所示。

图10.1.1:由于突出性的非自主性提示(红杯子)，注意力不自主地指向了咖啡杯

---

## 第 401 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.1.2:依赖于任务的意志提示(想读一本书)，注意力被自主引导到书上
Context: 喝咖啡后，我们会变得兴奋并想读书，所以转过头，重新聚焦眼睛，然后看看书，就像图10.1.2中描述那样。与图10.1.

1.2中描述那样。与图10.1.1中由十突出性导致的选择不同，此时选择书是受到了认知和意识的控制，因此注意力在基十自主性提示去辅助选择时将更为谨慎。受试者的主观意愿推动，选择的力量也就更强大。 10.1.2 查询、键和值

喝咖啡后，我们会变得兴奋并想读书，所以转过头，重新聚焦眼睛，然后看看书，就像图10.1.2中描述那样。与图10.1.1中由十突出性导致的选择不同，此时选择书是受到了认知和意识的控制，因此注意力在基十自主性提示去辅助选择时将更为谨慎。受试者的主观意愿推动，选择的力量也就更强大。

图10.1.2:依赖于任务的意志提示(想读一本书)，注意力被自主引导到书上

10.1.2 查询、键和值

自主性的与非自主性的注意力提示解释了人类的注意力的方式，下面来看看如何通过这两种注意力提示，用神经网络来设计注意力机制的框架

首先，考虑一个相对简单的状况，即只使用非自主性提示。

要想将选择偏向于感官输入，则可以简单地使用参数化的全连接层，甚至是非参数化的最大汇聚层或平均汇聚层。

因此，“是否包含自主性提示”将注意力机制与全连接层或汇聚层区别开来。在注意力机制的背景下，自主性提示被称为查询（query)。给定任何查询，注意力机制通过注意力汇聚（attentionpooling）将选择引导至感官输入（sensoryinputs，例如中间特征表示)。在注意力机制中，这些感官输入被称为值（value)。更通俗的解释，每个值都与一个键（key）配对，这可以想象为感官输入的非自主提示。如图10.1.3所示，可以通过设计注意力汇聚的方式，便于给定的查询（自主性提示）与键（非自主性提示）进行匹配，这将引导得出最匹配的值（感官输入）。

---

## 第 402 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.1.3:注意力机制通过注意力汇聚将查询（自主性提示）和键（非自主性提示）结合在一起，实现对值（感官输入）的选择倾向
Context: 383 鉴于上面所提框架在图10.1.3中的主导地位，因此这个框架下的模型将成为本章的中心。然而，注意力机制的设计有许多替代方案。例如可以设计一个不可微的注意力模型，该模型可以使用强化学习方法(Mnihetal.,2014)进行训练。

图10.1.3:注意力机制通过注意力汇聚将查询（自主性提示）和键（非自主性提示）结合在一起，实现对值（感官输入）的选择倾向

鉴于上面所提框架在图10.1.3中的主导地位，因此这个框架下的模型将成为本章的中心。然而，注意力机制的设计有许多替代方案。例如可以设计一个不可微的注意力模型，该模型可以使用强化学习方法(Mnihetal.,2014)进行训练。

10.1.3 注意力的可视化

平均汇聚层可以被视为输入的加权平均值，其中各输入的权重是一样的。实际上，注意力汇聚得到的是加权平均的总和值，其中权重是在给定的查询和不同的键之间计算得出的。

为了可视化注意力权重，需要定义一个show\_heatmaps函数。其输入matrices的形状是（要显示的行数，要显示的列数，查询的数目，键的数目)。



(continues on next page)

---

## 第 403 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 后面的章节内容将经常调用show\_heatmaps函数来显示注意力权重。

[图像描述] part03_d924fa34c32ab521ce0bdba718d8167bd930c4a6cad6db9ab55a2186668cf75b.jpg

Heatmap/ matrix plot labeled **“Queries”** on the y-axis (ticks 0, 2, 4, 6, 8) and **“Keys”** on the x-axis (ticks 0 and 5). A colorbar on the right ranges from **0.00** to **1.00**, with labels **0.00, 0.25, 0.50, 0.75, 1.00**, using white/light pink for low values and dark red for high values. The main visual feature is a dark-red diagonal from top-left to bottom-right, indicating high values (~1.00) where each query matches the same-index key. All off-diagonal cells are near white/very light pink, indicating near-zero values. The plot likely represents an identity-like attention-weight or similarity matrix: queries attend strongly only to their corresponding keys, which is an educational/technical illustration of a diagonal or self-alignment pattern.

下面使用一个简单的例子进行演示。在本例子中，仅当查询和键相同时，注意力权重为1，否则为0。





后面的章节内容将经常调用show\_heatmaps函数来显示注意力权重。

小结

· 人类的注意力是有限的、有价值和稀缺的资源。

·受试者使用非自主性和自主性提示有选择性地引导注意力。前者基于突出性，后者则依赖于意识。

·注意力机制与全连接层或者汇聚层的区别源于增加的自主提示。

·由于包含了自主性提示，注意力机制与全连接的层或汇聚层不同。

·注意力机制通过注意力汇聚使选择偏向于值（感官输入），其中包含查询（自主性提示）和键（非自主性提示)。键和值是成对的。

· 可视化查询和键之间的注意力权重是可行的。

---

## 第 404 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
y _ { i } = 2 \sin ( x _ { i } ) + x _ { i } ^ { 0 . 8 } + \epsilon ,\tag{10.2.1}
$$

练习

1. 在机器翻译中通过解码序列词元时，其自主性提示可能是什么？非自主性提示和感官输入又是什么？

2.

随机生成一个10×10矩阵并使用softmax运算来确保每行都是有效的概率分布，然后可视化输出注意力权重。

Discussions118

10.2 注意力汇聚：Nadaraya-Watson 核回归

上节介绍了框架下的注意力机制的主要成分图10.1.3：查询（自主提示）和键（非自主提示）之间的交互形成了注意力汇聚；注意力汇聚有选择地聚合了值（感官输入）以生成最终的输出。本节将介绍注意力汇聚的更多细节，以便从宏观上了解注意力机制在实践中的运作方式。具体来说，1964年提出的Nadaraya-Watson核回归模型是一个简单但完整的例子，可以用于演示具有注意力机制的机器学习。

10.2.1 生成数据集

简单起见，考虑下面这个回归问题：给定的成对的“输入一输出”数据集 $\left\{ ( x _ { 1 } , y _ { 1 } ) , \dotsc , ( x _ { n } , y _ { n } ) \right\}$ ，如何学习f来预测任意新输入x的输出y = f(x)?

根据下面的非线性函数生成一个人工数据集，其中加入的噪声项为€：

$$
y _ { i } = 2 \sin ( x _ { i } ) + x _ { i } ^ { 0 . 8 } + \epsilon ,\tag{10.2.1}
$$

其中∈服从均值为0和标准差为0.5的正态分布。在这里生成了50个训练样本和50个测试样本。为了更好地可视化之后的注意力模式，需要将训练样本进行排序。





(continues on next page)

118 https://discuss.d21.ai/t/5764

---

## 第 405 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( { \boldsymbol { x } } ) = { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } y _ { i } ,\tag{10.2.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 10.2. 注意力汇聚：Nadaraya-Watson 核回归

[图像描述] part03_9149d8f1aeadbcf2e3b983127e2b45edf9bf37a468d5e181339b47aa159f1623.jpg

A scatter plot with axes labeled **x** (0 to 5) and **y** (−1 to 5), plus a grid. Orange/light-orange dots are scattered around a nonlinear blue “Truth” curve. A purple dashed “Pred” line is horizontal at approximately y = 2.3. The legend in the upper right shows “Truth” as a solid blue line and “Pred” as a dashed purple line.

The blue Truth curve starts near (0, 0), rises to a peak near x ≈ 2 at y ≈ 3.5, then declines, reaching about y ≈ 1.3 near x ≈ 4.3 before slightly turning upward. The orange points follow the general curved trend with visible noise, including a high point near y ≈ 4.3. The plot illustrates a prediction model that outputs a constant value while the true relationship is nonlinear, suggesting underfitting or model misspecification.

(continued from previous page)

下面的函数将绘制所有的训练样本(样本由圆圈表示)，不带噪声项的真实数据生成函数f(标记为“Truth”)，以及学习得到的预测函数(标记为“Pred”)。



10.2.2 平均汇聚

先使用最简单的估计器来解决回归问题。基于平均汇聚来计算所有训练样本输出值的平均值

$$
f ( { \boldsymbol { x } } ) = { \frac { 1 } { n } } \sum _ { i = 1 } ^ { n } y _ { i } ,\tag{10.2.2}
$$

如下图所示，这个估计器确实不够聪明。真实函数f（“Truth”）和预测函数（“Pred”）相差很大。

---

## 第 406 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x ) = \sum _ { i = 1 } ^ { n } \alpha ( x , x _ { i } ) y _ { i } ,\tag{10.2.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
K ( u ) = \frac { 1 } { \sqrt { 2 \pi } } \exp ( - \frac { u ^ { 2 } } { 2 } ) .\tag{10.2.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x ) = \sum _ { i = 1 } ^ { n } { \frac { K ( x - x _ { i } ) } { \sum _ { j = 1 } ^ { n } K ( x - x _ { j } ) } } y _ { i } ,\tag{10.2.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x ,

sk).pdf: Source figure
Context: $$
\begin{array} { l } { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x , x _ { i } ) y _ { i } } \\ { = \displaystyle \sum _ { i = 1 } ^ { n } \frac { \exp { \left( - \frac { 1 } { 2 } ( x - x _ { i } ) ^ { 2 } \right) } } { \sum _ { j = 1 } ^ { n } \exp { \left( - \frac { 1 } { 2 } ( x - x _ { j } ) ^ { 2 } \right) } } y _ { i } } \\ { = \displaystyle \sum _ { i = 1 } ^ { n } \mathrm { s o f t m a x } \left( - \frac { 1 } { 2 } ( x - x _ { i } ) ^ { 2 } \right) y _ { i } . }

} \end{

10.2.3 非参数注意力汇聚

显然，平均汇聚忽略了输 $\lambda _ { \lambda _ { \lambda \circ } }$ 于是Nadaraya (Nadaraya, 1964)和 Watson (Watson, 1964)提出了一个更好的想法，根据输入的位置对输出 $\mathfrak { h } y _ { i }$ 进行加权：

$$
f ( x ) = \sum _ { i = 1 } ^ { n } { \frac { K ( x - x _ { i } ) } { \sum _ { j = 1 } ^ { n } K ( x - x _ { j } ) } } y _ { i } ,\tag{10.2.3}
$$

其中K是核(kernel $) _ { \circ }$ 公式(10.2.3)所描述的估计器被称为 Nadaraya-Watson核回归(Nadaraya-Watson kernelregression)。这里不会深入讨论核函数的细节，但受此启发，我们可以从图10.1.3中的注意力机制框架的角度重写(10.2.

1.3中的注意力机制框架的角度重写(10.2.3)，成为一个更加通用的注意力汇聚（attention pooling）公式：

$$
f ( x ) = \sum _ { i = 1 } ^ { n } \alpha ( x , x _ { i } ) y _ { i } ,\tag{10.2.4}
$$

其中 $\iota _ { x }$ 是查询， $( x _ { i } , y _ { i } )$ 是键值 $\left. \overrightarrow { \sf x } \right. { _ { o } }$ 比较(10.2.4)和(10.2.2)，注意力汇聚是 $y _ { i }$ 的加权平均。将查询x和键 $x _ { i }$ 之间的关系建模为注意力权重(attention weight) $\alpha ( x , x _ { i } )$ ，如(10.2.

将查询x和键 $x _ { i }$ 之间的关系建模为注意力权重(attention weight) $\alpha ( x , x _ { i } )$ ，如(10.2.4)所示，这个权重将被分配给每一个对应值 $y _ { i }$ o对于任何查询，模型在所有键值对注意力权重都是一个有效的概率分布：它们是非负的，并且总和为1。

为 $\vec { \mathrm { ~ J ~ } }$ 更好地理解注意力汇聚，下面考虑一个高斯核（Gaussiankernel)，其定义为：

$$
K ( u ) = \frac { 1 } { \sqrt { 2 \pi } } \exp ( - \frac { u ^ { 2 } } { 2 } ) .\tag{10.2.5}
$$

将高斯核代入(10.2.4)和(10.2.3)可以得到：

$$
\begin{array} { l } { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x ,

2.3)可以得到：

$$
\begin{array} { l } { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x , x _ { i } ) y _ { i } } \\
 { = \displaystyle \sum _ { i = 1 } ^ { n } \frac { \exp { \left( - \frac { 1 } { 2 } ( x - x _ { i } ) ^ { 2 } \right) } } { \sum _ { j = 1 } ^ { n } \exp { \left( - \frac { 1 } { 2 } ( x - x _ { j } ) ^ { 2 } \right) } } y _ { i } } \\
 { = \displaystyle \sum _ { i = 1 } ^ { n } \mathrm { s o f t m a x } \left( - \frac { 1 } { 2 } ( x - x _ { i } ) ^ { 2 } \right) y _ { i } . }

} \end{array}\tag{10.2.6}
$$

在(10.2.6)中，如果一个键 $x _ { i }$ 越是接近给定的查询 $| x ,$ 那么分配给这个键对应值 $y _ { i }$ 的注意力权重就会越大，也就“获得了更多的注意力”。

值得注意的是，Nadaraya-Watson核回归是一个非参数模型。因此，(10.2.6)是非参数的注意力汇聚（non-parametric attentionpooling）模型。接下来，我们将基于这个非参数的注意力汇聚模型来绘制预测结果。从绘制的结果会发现新的模型预测线是平滑的，并且比平均汇聚的预测更接近真实。

---

## 第 407 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x ,

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 10.2.4 带参数注意力汇聚

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 10. 注意力机制 现在来观察注意力的权重。这里测试数据的输入相当于查询，而训练数据的输入相当于键。因为两个输入都是经过排序的，因此由观察可知“查询-键”对越接近，注意力汇聚的注意力权重就越高。

[图像描述] part03_cab058694814395eff2c200d9819d11f1a542450d9a1df294e759f5ec813b0ea.jpg

Heatmap with a white-to-dark-red color scale. The x-axis is labeled **“Sorted training inputs”** (ticks 0, 20, 40) and the y-axis **“Sorted testing inputs”** (ticks 0, 10, 20, 30, 40; 0 at top). A vertical colorbar on the right is labeled at **0.02, 0.04, and 0.06**, with darker red indicating larger values and white indicating lower values.

The main visual pattern is a broad diagonal band of higher values running from the top-left toward the bottom-right, showing correspondence between similarly sorted training and testing inputs. Off-diagonal regions are mostly pale/white, indicating low values. The darkest red area is at the bottom-right corner, exceeding the top colorbar label, and there are also darker red patches near the upper-left. No title or legend beyond the colorbar is visible. The image represents a matrix, likely a similarity, kernel, or relationship matrix between sorted training and testing inputs.

[图像描述] part03_e496d1c54193dd72f50b23a295251d8b3547fbba08b79ab27faffa9520fa68e6.jpg

A 2D regression plot with axes labeled **x** (0–5) and **y** (−1–5), plus gridlines. Orange scatter points show observed data with noise. Two model curves are plotted and identified in the top-right legend: a solid blue line labeled **“Truth”** and a dashed magenta line labeled **“Pred.”** The Truth curve starts near y=0 at x=0, peaks around y≈3.5 near x≈1.9, falls to y≈1.35 near x≈4.2, then rises slightly. The Pred curve starts near y≈2.1, reaches a flatter peak of about y≈2.9 near x≈2, and declines gently. Educational meaning: the prediction curve is smoother and damped compared with the true function, showing underfitting and failure to capture the full amplitude/shape of the data-generating curve.

pdf: Source figure
Context: $$
\begin{array} { r l } & { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x , x _ { i } ) y _ { i } } \\ & { \qquad = \displaystyle \sum _ { i = 1 } ^ { n } \frac { \exp \big ( - \frac { 1 } { 2 } \big ( ( x - x _ { i } ) w ) ^ { 2 } \big ) } { \sum _ { j = 1 } ^ { n } \exp \big ( - \frac { 1 } { 2 } \big ( ( x - x _ { j } ) w ) ^ { 2 } \big ) } y _ { i } } \\ & { \qquad = \displaystyle \sum _ { i = 1 } ^ { n } \mathrm { s o f t m a x } \left( - \frac { 1 } { 2 } ( ( x - x _ { i } )

现在来观察注意力的权重。这里测试数据的输入相当于查询，而训练数据的输入相当于键。因为两个输入都是经过排序的，因此由观察可知“查询-键”对越接近，注意力汇聚的注意力权重就越高。





10.2.4 带参数注意力汇聚

非参数的Nadaraya-Watson核回归具有一致性（consistency）的优点：如果有足够的数据，此模型会收敛到最优结果。尽管如此，我们还是可以轻松地将可学习的参数集成到注意力汇聚中。

例如，与(10.2.6)略有不同，在下面的查询 $\mid x \mid$ 和键 $x _ { i }$ 之间的距离乘以可学习参数w：

$$
\begin{array} { r l } & { f ( x ) = \displaystyle \sum _ { i = 1 } ^ { n } \alpha ( x ,

x _ { i } ) y _ { i } } \\
 & { \qquad = \displaystyle \sum _ { i = 1 } ^ { n } \frac { \exp \big ( - \frac { 1 } { 2 } \big ( ( x - x _ { i } ) w ) ^ { 2 } \big ) } { \sum _ { j = 1 } ^ { n } \exp \big ( - \frac { 1 } { 2 } \big ( ( x - x _ { j } ) w ) ^ { 2 } \big ) } y _ { i } } \\
 & { \qquad = \displaystyle \sum _ { i = 1 } ^ { n } \mathrm { s o f t m a x } \left( - \frac { 1 } { 2 } ( ( x - x _ { i } ) w ) ^ { 2 } \right) y _ { i } . } \end{array}\tag{10.2.7}
$$

本节的余下部分将通过训练这个模型(10.2.7)来学习注意力汇聚的参数。

---

## 第 408 页

批量矩阵乘法

为了更有效地计算小批量数据的注意力，我们可以利用深度学习开发框架中提供的批量矩阵乘法。

假设第一个小批量数据包含n个矩阵 $\mathbf { X } _ { 1 } , \ldots , \mathbf { X } _ { n } ,$ 形状为 $a \times b ,$ 第二个小批量包含n个矩阵 $\mathbf { Y } _ { 1 } , \ldots , \mathbf { Y } _ { n } ,$ 形状为 $\mid \times \mid c _ { \circ }$ 它们的批量矩阵乘法得到n个矩阵 ${ \bf X } _ { 1 } { \bf Y } _ { 1 } , \ldots , { \bf X } _ { n } { \bf Y } _ { n } .$ 形状为 $\scriptstyle { a \times c _ { \circ } }$ 因此，假定两个张量的形状分别是(n, a,b)和(n, b,

$ 形状为 $\scriptstyle { a \times c _ { \circ } }$ 因此，假定两个张量的形状分别是(n, a,b)和(n, b, c)，它们的批量矩阵乘法输出的形状为 $( n , a , c )$ 0





在注意力机制的背景中，我们可以使用小批量矩阵乘法来计算小批量数据中的加权平均值。





定义模型

基于(10.2.7)中的带参数的注意力汇聚，使用小批量矩阵乘法，定义Nadaraya-Watson核回归的带参数版本为：

---

## 第 409 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 如下所示，训练完带参数的注意力汇聚模型后可以发现：在尝试拟合带噪声的训练数据时，预测结果绘制的线不如之前非参数模型的平滑。

[图像描述] part03_aa29ddc9b323e347a2b4bc63375f56070d330591e4f7117092cd522de0f34967.jpg

A line plot titled only by its axis labels: the x-axis is labeled **“epoch”** with ticks 1 through 5, and the y-axis is labeled **“loss”** with ticks 20, 30, 40, and 50. A single blue line shows loss decreasing steeply from about 48 at epoch 1 to about 17 at epoch 2, then declining gradually to roughly 14 at epoch 3, about 13.5 at epoch 4, and about 13 at epoch 5. Gridlines are visible. In machine-learning context, this depicts a training-loss curve: rapid initial improvement followed by flattening, suggesting the model is approaching convergence.

训练

接下来，将训练数据集变换为键和值用于训练注意力模型。在带参数的注意力汇聚模型中，任何一个训练样本的输入都会和除自己以外的所有训练样本的“键一值”对进行计算，从而得到其对应的预测输出。



训练带参数的注意力汇聚模型时，使用平方损失函数和随机梯度下降。





如下所示，训练完带参数的注意力汇聚模型后可以发现：在尝试拟合带噪声的训练数据时，预测结果绘制的线不如之前非参数模型的平滑。

---

## 第 410 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 为什么新的模型更不平滑了呢？下面看一下输出结果的绘制图：与非参数的注意力汇聚模型相比，带参数的模型加入可学习的参数后，曲线在注意力权重较大的区域变得更不平滑。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 392

[图像描述] part03_2532f0822de38b97a70deca88e103814adb2aed4127b843282426f33b5bc3ff8.jpg

A 2D plot comparing a model’s prediction with a ground-truth curve and noisy data. The x-axis is labeled “x” (range 0–5) and the y-axis is labeled “y” (range −1 to 5), with a light grid. Orange scatter points represent noisy observations around the true curve. The legend shows a solid blue line labeled “Truth” and a dashed magenta line labeled “Pred.” The truth curve rises smoothly to a peak near x≈1.9, y≈3.6, then declines, with a slight rise near x≈5. The prediction dashed line generally follows the truth but overshoots near x≈1.9 (y≈4.1), dips lower around x≈4.2, and rises to y≈2 near x=5 while truth remains lower. The image illustrates regression/model-fit evaluation: comparing predicted values against a true function and observed data.

[图像描述] part03_ee6417eb2258a2cb421f0ae8b6120fbfb7932621130d27dcdd44d2fd5f085027.jpg

Heatmap with y-axis labeled “Sorted testing inputs” (ticks 0, 10, 20, 30, 40) and x-axis labeled “Sorted training inputs” (ticks 0, 20, 40). A vertical colorbar at right is labeled 0.0, 0.2, and 0.4, with pale beige/white indicating low values and dark red indicating high values.

The main visual feature is a strong dark-red diagonal band running from top-left to bottom-right across a mostly pale background. This indicates high correspondence or similarity between correspondingly sorted training and testing inputs; off-diagonal entries are close to zero. There is no visible title or legend beyond the axis labels and colorbar. The image likely illustrates a similarity/kernel matrix or alignment between sorted training and test samples.

为什么新的模型更不平滑了呢？下面看一下输出结果的绘制图：与非参数的注意力汇聚模型相比，带参数的模型加入可学习的参数后，曲线在注意力权重较大的区域变得更不平滑。

---

## 第 411 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.3.1:计算注意力汇聚的输出为值的加权和
Context: 从宏观来看，上述算法可以用来实现图10.1.3中的注意力机制框架。图10.3.1说明了如何将注意力汇聚的输出计算成为值的加权和，其中a表示注意力评分函数。由于注意力权重是概率分布，因此加权和其本质上是加权平均值。 119 https://discuss.d21.ai/t/5760

小结

•Nadaraya-Watson核回归是具有注意力机制的机器学习范例。

·Nadaraya-Watson核回归的注意力汇聚是对训练数据中输出的加权平均。从注意力的角度来看，分配给每个值的注意力权重取决于将值所对应的键和查询作为输入的函数。

·注意力汇聚可以分为非参数型和带参数型。

练习

1. 增加训练数据的样本数量，能否得到更好的非参数的Nadaraya-Watson核回归模型?

2. 在带参数的注意力汇聚的实验中学习得到的参数ω的价值是什么？为什么在可视化注意力权重时，它会使加权区域更加尖锐？

3. 如何将超参数添加到非参数的Nadaraya-Watson核回归中以实现更好地预测结果?

4. 为本节的核回归设计一个新的带参数的注意力汇聚模型。

4. 为本节的核回归设计一个新的带参数的注意力汇聚模型。训练这个新模型并可视化其注意力权重。Discussions119

10.3 注意力评分函数

10.2节使用了高斯核来对查询和键之间的关系建模。(10.2.6)中的高斯核指数部分可以视为注意力评分函数(attention scoring function),简称评分函数(scoring function),然后把这个函数的输出结果输入到softmax函数中进行运算。通过上述步骤，将得到与键对应的值的概率分布(即注意力权重)。最后，注意力汇聚的输出就是基于这些注意力权重的值的加权和。

从宏观来看，上述算法可以用来实现图10.1.3中的注意力机制框架。图10.3.1说明了如何将注意力汇聚的输出计算成为值的加权和，其中a表示注意力评分函数。

3中的注意力机制框架。图10.3.1说明了如何将注意力汇聚的输出计算成为值的加权和，其中a表示注意力评分函数。由于注意力权重是概率分布，因此加权和其本质上是加权平均值。

图10.3.1:计算注意力汇聚的输出为值的加权和

119 https://discuss.d21.ai/t/5760

---

## 第 412 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\alpha ( \mathbf { q } , \mathbf { k } _ { i } ) = \mathrm { s o f t m a x } ( a ( \mathbf { q } , \mathbf { k } _ { i } ) ) = \frac { \exp ( a ( \mathbf { q } , \mathbf { k } _ { i } ) ) } { \sum _ { j = 1 } ^ { m } \exp ( a ( \mathbf { q } , \mathbf { k } _ { j } ) ) } \in \mathbb { R } .\tag{10.3.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { q } , ( \mathbf { k } _ { 1 } , \mathbf { v } _ { 1 } ) , \ldots , ( \mathbf { k } _ { m } , \mathbf { v } _ { m } ) ) = \sum _ { i = 1 } ^ { m } \alpha ( \mathbf { q } , \mathbf { k } _ { i } ) \mathbf { v } _ { i } \in \mathbb { R } ^ { v } ,\tag{10.3.1}
$$

用数学语言描述，假设有一个查询 $\mathbf { q } \in \mathbb { R } ^ { q }$ 和 $m ^ { \prime }$ 个“键一值”对 $( \mathbf { k } _ { 1 } , \mathbf { v } _ { 1 } ) , \ldots , ( \mathbf { k } _ { m } , \mathbf { v } _ { m } )$ ，其中 $\mathbf { k } _ { i } \in \mathbb { R } ^ { k } , \ \mathbf { v } _ { i } \in \mathbb { R } ^ { v } ,$ 注意力汇聚函数f就被表示成值的加权和：

$$
f ( \mathbf { q } , ( \mathbf { k } _ { 1 } , \mathbf { v } _ { 1 } ) , \ldots , ( \mathbf { k } _ { m } , \mathbf { v } _ { m } ) ) = \sum _ { i = 1 } ^ { m } \alpha ( \mathbf { q } , \mathbf { k } _ { i } ) \mathbf { v } _ { i } \in \mathbb { R } ^ { v } ,\tag{10.

\mathbf { k } _ { i } ) \mathbf { v } _ { i } \in \mathbb { R } ^ { v } ,\tag{10.3.1}
$$

其中查询 $\lvert \mathbf { q } \rvert$ 和键 $\mathbf { k } _ { i }$ 的注意力权重（标量）是通过注意力评分函 ${ \ddag \langle { a } }$ 将两个向量映射成标量，再经过softmax运算得到的：

$$
\alpha ( \mathbf { q } , \mathbf { k } _ { i } ) = \mathrm { s o f t m a x } ( a ( \mathbf { q } , \mathbf { k } _ { i } ) ) = \frac { \exp ( a ( \mathbf { q } , \mathbf { k } _ { i } ) ) } { \sum _ { j = 1 } ^ { m } \exp ( a ( \mathbf { q } , \mathbf { k } _ { j } ) ) } \in \mathbb { R } .\tag{10.3.

\mathbf { k } _ { j } ) ) } \in \mathbb { R } .\tag{10.3.2}
$$

正如上图所示，选择不同的注意力评分函数 $\mathrm { \Delta } [ a \mathrm { \Omega }$ 会导致不同的注意力汇聚操作。本节将介绍两个流行的评分函数，稍后将用他们来实现更复杂的注意力机制。

本节将介绍两个流行的评分函数，稍后将用他们来实现更复杂的注意力机制。



10.3.1 掩蔽softmax操作

正如上面提到的，softmax操作用于输出一个概率分布作为注意力权重。在某些情况下，并非所有的值都应该被纳入到注意力汇聚中。例如，为了在9.5节中高效处理小批量数据集，某些文本序列被填充了没有意义的特殊词元。为了仅将有意义的词元作为值来获取注意力汇聚，可以指定一个有效序列长度(即词元的个数)，以便在计算softmax时过滤掉超出指定范围的位置。下面的masked\_softmax函数实现了这样的掩蔽softmax操作(masked softmaxoperation)，其中任何超出有效长度的位置都被掩蔽并置为0。

---

## 第 413 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
a ( \mathbf { q } , \mathbf { k } ) = \mathbf { w } _ { v } ^ { \top } \operatorname { t a n h } ( \mathbf { W } _ { q } \mathbf { q } + \mathbf { W } _ { k } \mathbf { k } ) \in \mathbb { R } ,\tag{10.3.3}
$$

为了演示此函数是如何工作的，考虑由两个2×4矩阵表示的样本，这两个样本的有效长度分别为2和3。经过掩蔽softmax操作，超出有效长度的值都被掩蔽为0。





同样，也可以使用二维张量，为矩阵样本中的每一行指定有效长度。

10.3.2 加性注意力

一般来说，当查询和键是不同长度的矢量时，可以使用加性注意力作为评分函数。给定查询 $\mathbf { \Delta } | \mathbf { q } \in \mathbb { R } ^ { q }$ 和键k ∈ Rk,加性注意力（additive attention）的评分函数为

$$
a ( \mathbf { q } , \mathbf { k } ) = \mathbf { w } _ { v } ^ { \top } \operatorname { t a n h } ( \mathbf { W } _ { q } \mathbf { q } + \mathbf { W } _ { k } \mathbf { k } ) \in \mathbb { R } ,\tag{10.3.3}
$$

其中可学习的参数是 $\mathbf { W } _ { q } \in \mathbb { R } ^ { h \times q } , \ \mathbf { W } _ { k } \in \mathbb { R } ^ { h \times k }$ 和 $\mathbf { w } _ { v } \in \mathbb { R } ^ { h } \mathrm { .

~ }$ 如(10.3.3)所示，将查询和键连结起来后输入到一个多层感知机（MLP）中，感知机包含一个隐藏层，其隐藏单元数是一个超参数h。通过使用tanh作为激活函数，并且禁用偏置项。

下面来实现加性注意力。



(continues on next page)

---

## 第 414 页

(continued from previous page)





用一个小例子来演示上面的AdditiveAttention类，其中查询、键和值的形状为（批量大小，步数或词元序列长度，特征大小)，实际输出为(2,1,20)、(2,10,2)和(2,10,4)。注意力汇聚输出的形状为(批量大小，查询的步数，值的维度)。





尽管加性注意力包含了可学习的参数，但由于本例子中每个键都是相同的，所以注意力权重是均匀的，由指定的有效长度决定。

---

## 第 415 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
a ( \mathbf { q } , \mathbf { k } ) = \mathbf { q } ^ { \top } \mathbf { k } / \sqrt { d } .\tag{10.3.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { s o f t m a x } \left( { \frac { \mathbf { Q } \mathbf { K } ^ { \top } } { \sqrt { d } } } \right) \mathbf { V } \in \mathbb { R } ^ { n \times v } .\tag{10.3.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 10. 注意力机制 10.3.3 缩放点积注意力

[图像描述] part03_d8227c9b3c292931a6b4c99729c4be8b268e2102759bb264d1aabe35e9c3c0bf.jpg

A heatmap with a vertical axis labeled **“Queries”** (ticks **0, 1**) and a horizontal axis labeled **“Keys”** (ticks **0, 5**). A colorbar on the right ranges from **0.0** (white/light) through **0.2** to about **0.4** (dark red), indicating that darker colors represent higher values.

The matrix has two rows. Query 0 shows one dark red cell at Key 0, with the remaining cells nearly white. Query 1 shows light-orange/red values across Keys 0 through approximately 5, then near-white cells afterward. The image likely visualizes attention weights or a query–key score/mask matrix: Query 0 has a strong value at Key 0, while Query 1 has moderate values over an initial block of keys. Visible text/OCR: **Queries**, **Keys**, **0**, **1**, **0**, **5**, **0.0**, **0.2**, **0.4**.

10.3.3 缩放点积注意力

使用点积可以得到计算效率更高的评分函数，但是点积操作要求查询和键具有相同的长度 $\scriptstyle \cdot d _ { \circ }$ 假设查询和键的所有元素都是独立的随机变量，并且都满足零均值和单位方差，那么两个向量的点积的均值为0，方差为 $J d _ { \circ }$ 为确保无论向量长度如何，点积的方差在不考虑向量长度的情况下仍然是1，我们再将点积除以 ${ \sqrt { d } } .$ 则缩放点积注意力（scaled dot-product attention）评分函数为：

$$
a ( \mathbf { q } , \mathbf { k } ) = \mathbf { q } ^ { \top } \mathbf { k } / \sqrt { d } .\tag{10.3.

\mathbf { k } ) = \mathbf { q } ^ { \top } \mathbf { k } / \sqrt { d } .\tag{10.3.4}
$$

在实践中，我们通常从小批量的角度来考虑提高效率，例如基于 $\cdot _ { n ^ { \prime } }$ 个查询和 $\mathfrak { l } m ^ { \cdot }$ 个键一值对计算注意力，其中查询和键的长度为 $^ { \dag \ d ,

}$ 值的长度为 $v _ { \circ }$ 查询 $\mathbf { Q } \in \mathbb { R } ^ { n \times d }$ 、键K $\mathbf { \Psi } : \in \mathbb { R } ^ { m \times d }$ 和值 $\mathbf { V } \in \mathbb { R } ^ { m \times v }$ 的缩放点积注意力是：

$$
\operatorname { s o f t m a x } \left( { \frac { \mathbf { Q } \mathbf { K } ^ { \top } } { \sqrt { d } } } \right) \mathbf { V } \in \mathbb { R } ^ { n \times v } .\tag{10.3.5}
$$

下面的缩放点积注意力的实现使用了暂退法进行模型正则化。



为了演示上述的DotProductAttention类，我们使用与先前加性注意力例子中相同的键、值和有效长度。对于点积操作，我们令查询的特征维度与键的特征维度大小相同。

---

## 第 416 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part03_7d858bd144b4145352647a76eb9d8376e460278d705dc52aa15fa204cdc10e5d.jpg

Heatmap showing a 2×10 grid of attention-like values with a white-to-dark-red color scale. Vertical axis is labeled “Queries” with rows 0 and 1; horizontal axis is labeled “Keys” with ticks at 0 and 5. Row 0 has one dark red cell at Key 0 (highest value, near or above 0.4) and near-white cells elsewhere. Row 1 has light salmon cells from Key 0 through Key 5, then near-white cells. The colorbar at right is labeled 0.0, 0.2, and 0.4, with darker red indicating higher values. The figure likely represents attention weights from two queries over sequential keys, showing Query 0 focuses strongly on Key 0, while Query 1 moderately attends across Keys 0–5.

与加性注意力演示相同，由于键包含的是相同的元素，而这些元素无法通过任何查询进行区分，因此获得了均匀的注意力权重。

小结

·将注意力汇聚的输出计算可以作为值的加权平均，选择不同的注意力评分函数会带来不同的注意力汇聚操作。

·当查询和键是不同长度的矢量时，可以使用可加性注意力评分函数。当它们的长度相同时，使用缩放的“点一积”注意力评分函数的计算效率更高。

练习

1. 修改小例子中的键，并且可视化注意力权重。可加性注意力和缩放的“点一积”注意力是否仍然产生相同的结果？为什么？

2. 只使用矩阵乘法，能否为具有不同矢量长度的查询和键设计新的评分函数?

3. 当查询和键具有相同的矢量长度时，矢量求和作为评分函数是否比“点一积”更好？为什么？

---

## 第 417 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.4.1:一个带有Bahdanau注意力的循环神经网络编码器-解码器模型
Context: 与图9.7.2中的循环神经网络编码器-解码器架构略有不同，图10.4.1描述了Bahdanau注意力的架构。 10.4. Bahdanau 注意力

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { c } _ { t ^ { \prime } } = \sum _ { t = 1 } ^ { T } \alpha ( \mathbf { s } _ { t ^ { \prime } - 1 } , \mathbf { h } _ { t } ) \mathbf { h } _ { t } ,\tag{10.4.1}
$$

10.4 Bahdanau 注意力

9.7节中探讨了机器翻译问题：通过设计一个基于两个循环神经网络的编码器-解码器架构，用于序列到序列学习。具体来说，循环神经网络编码器将长度可变的序列转换为固定形状的上下文变量，然后循环神经网络解码器根据生成的词元和上下文变量按词元生成输出（目标）序列词元。然而，即使并非所有输入（源）词元都对解码某个词元都有用，在每个解码步骤中仍使用编码相同的上下文变量。有什么方法能改变上下文变量呢?

我们试着从(Graves,2013)中找到灵感：在为给定文本序列生成手写的挑战中，Graves设计了一种可微注意力模型，将文本字符与更长的笔迹对齐，其中对齐方式仅向一个方向移动。

受学习对齐想法的启发，Bahdanau等人提出了一个没有严格单向对齐限制的可微注意力模型(Bahdanauetal.,2014)。在预测词元时，如果不是所有输入词元都相关，模型将仅对齐（或参与）输入序列中与当前预测相关的部分。这是通过将上下文变量视为注意力集中的输出来实现的。

10.4.1 模型

下面描述的Bahdanau注意力模型将遵循9.7节中的相同符号表达。这个新的基于注意力的模型与9.7节中的模型相同，只不过(9.7.3)中的上下文变量c在任何解码时间步t'都会被 $\mathbf { \dot { c } } _ { t ^ { \prime } }$ 替换。

7.3)中的上下文变量c在任何解码时间步t'都会被 $\mathbf { \dot { c } } _ { t ^ { \prime } }$ 替换。假设输入序列中有T个词元，解码时间步t的上下文变量是注意力集中的输出：

$$
\mathbf { c } _ { t ^ { \prime } } = \sum _ { t = 1 } ^ { T } \alpha ( \mathbf { s } _ { t ^ { \prime } - 1 } , \mathbf { h } _ { t } ) \mathbf { h } _ { t } ,\tag{10.4.1}
$$

其中，时间步t'-1时的解码器隐状态 $\mathbf { s } _ { t ^ { \prime } - 1 }$ 是查询，编码器隐状态 $\mathbf { \hat { \mathbf { \mathbf { \mathbf { \mathbf { a } } } } } } \mathbf { \mathbf { \mathbf { \mathbf { h } } } } _ { t }$ 既是键，也是值，注意力权重α是使用(10.3.

3.2)所定义的加性注意力打分函数计算的。

与图9.7.2中的循环神经网络编码器-解码器架构略有不同，图10.4.1描述了Bahdanau注意力的架构。

图10.4.1:一个带有Bahdanau注意力的循环神经网络编码器-解码器模型

---

## 第 418 页

10.4.2 定义注意力解码器

下面看看如何定义Bahdanau注意力，实现循环神经网络编码器-解码器。其实，我们只需重新定义解码器即可。为了更方便地显示学习的注意力权重，以下AttentionDecoder类定义了带有注意力机制解码器的基本接口。

接下来，让我们在接下来的Seq2SeqAttentionDecoder类中实现带有Bahdanau注意力的循环神经网络解码器。首先，初始化解码器的状态，需要下面的输入：

1. 编码器在所有时间步的最终层隐状态，将作为注意力的键和值；

2. 上一时间步的编码器全层隐状态，将作为初始化解码器的隐状态；

3. 编码器有效长度(排除在注意力池中填充词元)。

在每个解码时间步骤中，解码器上一个时间步的最终层隐状态将用作查询。因此，注意力输出和输入嵌入都连结为循环神经网络解码器的输入。



(continues on next page)

---

## 第 419 页

(continued from previous page)



接下来，使用包含7个时间步的4个序列输入的小批量测试Bahdanau注意力解码器。

---

## 第 420 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss 0.021, 4948.7 tokens/sec on cuda:0 模型训练后，我们用它将几个英语句子翻译成法语并计算它们的BLEU分数。

[图像描述] part03_b3b7256233efae49e41e165315da0fce03d930dc57c8f949e7f14a2e2fa63622.jpg

The image is a line graph titled only by its axis labels: vertical **“loss”** and horizontal **“epoch.”** The y-axis shows ticks at **0.05, 0.10, 0.15, 0.20**; the x-axis shows **50, 100, 150, 200, 250**. A single solid blue curve starts near **0.20 loss at epoch 0**, drops steeply to roughly **0.06 by epoch 50**, then declines more gradually: about **0.035 at epoch 100**, **0.025 at epoch 150**, and near **0.02 by epochs 200–250**. Faint grid lines are visible. The plot has no title or legend.

Technically, this is a typical machine-learning training-loss curve: decreasing loss over epochs indicates the model is learning and converging toward a plateau. It can be cited as evidence of training progress and diminishing returns after early epochs.

10.4.3 训练

与9.7.4节类似，我们在这里指定超参数，实例化一个带有Bahdanau注意力的编码器和解码器，并对这个模型进行机器翻译训练。由于新增的注意力机制，训练要比没有注意力机制的9.7.4节慢得多。



loss 0.021, 4948.7 tokens/sec on cuda:0



模型训练后，我们用它将几个英语句子翻译成法语并计算它们的BLEU分数。

---

## 第 421 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part03_23d1e23586705a1e9e90843f96f3f039f13becf0a8645be70c0e0ef7b247304e.jpg

Heatmap visualization comparing **Query positions** (vertical axis, labeled 0–5) against **Key positions** (horizontal axis, with visible tick labels 0 and 2; four columns shown). A vertical colorbar at right uses white/light peach for lower values and dark red/black for higher values, with visible tick labels **0.2** and **0.4**.

Technical meaning: it likely represents a query–key attention-weight or similarity matrix, where darker cells indicate larger values. Notable patterns: row 1/column 1 and row 2/column 3 are darkest; row 2/column 0 and row 1/column 3 are very light. No title or axis units beyond the labels are visible.

训练结束后，下面通过可视化注意力权重会发现，每个查询都会在键值对上分配不同的权重，这说明在每个解码步中，输入序列的不同部分被选择性地聚集在注意力池中。





小结

·在预测词元时，如果不是所有输入词元都是相关的，那么具有Bahdanau注意力的循环神经网络编码器-解码器会有选择地统计输入序列的不同部分。这是通过将上下文变量视为加性注意力池化的输出来实现的。

·在循环神经网络编码器-解码器中，Bahdanau注意力将上一时间步的解码器隐状态视为查询，在所有时间步的编码器隐状态同时视为键和值。

---

## 第 422 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.5.1：多头注意力：多个头连结然后线性变换
Context: 为此，与其只使用单独一个注意力汇聚，我们可以用独立学习得到的h组不同的线性投影(linearprojections)来变换查询、键和值。然后，这h组变换后的查询、键和值将并行地送到注意力汇聚中。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { h } _ { i } = f ( \mathbf { W } _ { i } ^ { ( q ) } \mathbf { q } , \mathbf { W } _ { i } ^ { ( k ) } \mathbf { k } , \mathbf { W } _ { i } ^ { ( v ) } \mathbf { v } ) \in \mathbb { R } ^ { p _ { v } } ,\tag{10.5.1}
$$

然后，这h组变换后的查询、键和值将并行地送到注意力汇聚中。最后，将这h个注意力汇聚的输出拼接在一起，并且通过另一个可以学习的线性投影进行变换，以产生最终输出。这种设计被称为多头注意力(multihead attention）(Vaswani et al., 2017)。对于h个注意力汇聚输出，每一个注意力汇聚都被称作一个头(head)。图10.5.1展示了使用全连接层来实现可学习的线性变换的多头注意力。 10.5.1 模型

练习

1. 在实验中用LSTM替换GRU。

2. 修改实验以将加性注意力打分函数替换为缩放点积注意力，它如何影响训练效率？Discussions121

10.5 多头注意力

在实践中，当给定相同的查询、键和值的集合时，我们希望模型可以基于相同的注意力机制学习到不同的行为，然后将不同的行为作为知识组合起来，捕获序列内各种范围的依赖关系（例如，短距离依赖和长距离依赖关系）。因此，允许注意力机制组合使用查询、键和值的不同子空间表示（representation subspaces）可能是有益的。

为此，与其只使用单独一个注意力汇聚，我们可以用独立学习得到的h组不同的线性投影(linearprojections)来变换查询、键和值。

然后，这h组变换后的查询、键和值将并行地送到注意力汇聚中。最后，将这h个注意力汇聚的输出拼接在一起，并且通过另一个可以学习的线性投影进行变换，以产生最终输出。这种设计被称为多头注意力(multihead attention）(Vaswani et al., 2017)。对于h个注意力汇聚输出，每一个注意力汇聚都被称作一个头(head)。图10.5.1展示了使用全连接层来实现可学习的线性变换的多头注意力。

图10.5.1：多头注意力：多个头连结然后线性变换

10.5.1 模型

在实现多头注意力之前，让我们用数学语言将这个模型形式化地描述出来。

5.1 模型

在实现多头注意力之前，让我们用数学语言将这个模型形式化地描述出来。给定查询 $\mathbf { \check { q } } \in \mathbb { R } ^ { d _ { q } }$ 、键k $\in \mathbb { R } ^ { d _ { k } }$ 和值 $\mathbf { \bar { v } } \in \mathbb { R } ^ { d _ { v } }$ ，每个注意力头 $\mathbf { \Phi } \cdot \mathbf { n } _ { i } \ \left( i = 1 , \ldots , h \right)$ 的计算方法为：

$$
\mathbf { h } _ { i } = f ( \mathbf { W } _ { i } ^ { ( q ) } \mathbf { q } , \mathbf { W } _ { i } ^ { ( k ) } \mathbf { k } , \mathbf { W } _ { i } ^ { ( v ) } \mathbf { v } ) \in \mathbb { R } ^ { p _ { v } } ,\tag{10.5.

\mathbf { W } _ { i } ^ { ( v ) } \mathbf { v } ) \in \mathbb { R } ^ { p _ { v } } ,\tag{10.5.1}
$$

其中，可学习的参数包括 $\mathbf { W } _ { i } ^ { ( q ) } \in \mathbb { R } ^ { p _ { q } \times d _ { q } } , \mathbf { W } _ { i } ^ { ( k ) } \in \mathbb { R } ^ { p _ { k } \times d _ { k } }$ 和 $\mathbf { W } _ { i } ^ { ( v ) } \in \mathbb { R } ^ { p _ { v } \times d _ { v } }$ ，以及代表注意力汇聚的函数 $f _ { \circ } f \bar { \iota }$ 可以是10.3节中的加性注意力和缩放点积注意力。多头注意力的输出需要经过另一个线性转换，它对应着h个

121https://discuss.d21.ai/t/5754

---

## 第 423 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { W } _ { o } \left[ \begin{array} { l } { \mathbf { h } _ { 1 } } \\
 { \vdots } \\
 { \vdots } \\
 { \mathbf { h } _ { h } } \end{array} \right] \in \mathbb { R } ^ { p _ { o } } .\tag{10.5.2}
$$

头连结后的结果，因此其可学习参数是 ${ \bf W } _ { o } \in \mathbf { \Sigma }$ R $p _ { o } \times h p _ { \imath }$ :

$$
\mathbf { W } _ { o } \left[ \begin{array} { l } { \mathbf { h } _ { 1 } } \\
 { \vdots } \\
 { \vdots } \\
 { \mathbf { h } _ { h } } \end{array} \right] \in \mathbb { R } ^ { p _ { o } } .\tag{10.5.2}
$$

基于这种设计，每个头都可能会关注输入的不同部分，可以表示比简单加权平均值更复杂的函数。

10.5.2 实现

在实现过程中通常选择缩放点积注意力作为每一个注意力头。为了避免计算代价和参数代价的大幅增长，我们设定 $\dot { \cdot } p _ { q } = p _ { k } = p _ { v } = p _ { o } / h \mathfrak { q }$ 。值得注意的是，如果将查询、键和值的线性变换的输出数量设置为 $p _ { q } h = p _ { k } h =$ $p _ { v } h = p _ { o }$ ，则可以并行计算h个头。在下面的实现中， $p _ { o }$ 是通过参数num\_hiddens指定的。



(continues on next page)

---

## 第 424 页

(continued from previous page)



为了能够使多个头并行计算，上面的MultiHeadAttention类将使用下面定义的两个转置函数。具体来说,trans-pose\_output函数反转了transpose\_qkv函数的操作。



下面使用键和值相同的小例子来测试我们编写的MultiHeadAttention类。多头注意力输出的形状是

---

## 第 425 页

(batch\_size, num\_queries, num\_hiddens)。









小结

·多头注意力融合了来自于多个注意力汇聚的不同知识，这些知识的不同来源于相同的查询、键和值的不同的子空间表示。

·基于适当的张量操作，可以实现多头注意力的并行计算。

练习

1. 分别可视化这个实验中的多个头的注意力权重。

2. 假设有一个完成训练的基于多头注意力的模型，现在希望修剪最不重要的注意力头以提高预测速度。如何设计实验来衡量注意力头的重要性呢？

---

## 第 426 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { y } _ { i } = f ( \mathbf { x } _ { i } , ( \mathbf { x } _ { 1 } , \mathbf { x } _ { 1 } ) , \ldots , ( \mathbf { x } _ { n } , \mathbf { x } _ { n } ) ) \in \mathbb { R } ^ { d }\tag{10.6.1}
$$

10.6 自注意力和位置编码

在深度学习中，经常使用卷积神经网络（CNN）或循环神经网络（RNN）对序列进行编码。想象一下，有了注意力机制之后，我们将词元序列输入注意力池化中，以便同一组词元同时充当查询、键和值。具体来说，每个查询都会关注所有的键一值对并生成一个注意力输出。由于查询、键和值来自同一组输入，因此被称为自注意力(self-attention)(Lin et al., 2017, Vaswani et al., 2017)，也被称为内部注意力(intra-attention)(Chenget al., 2016, Parikh et al., 2016, Paulus et al., 2017)。本节将使用自注意力进行序列编码，以及如何使用序列的顺序作为补充信息。



10.6.1 自注意力

给定一个由词元组成的输入序列 $\mathbf { x } _ { 1 } , \ldots , \mathbf { x } _ { n } ,

10.6.1 自注意力

给定一个由词元组成的输入序列 $\mathbf { x } _ { 1 } , \ldots , \mathbf { x } _ { n } ,$ 其中任意 $\mathbf { \Delta x } _ { i } \in \mathbb { R } ^ { d } ~ \left( 1 \leq i \leq n \right)$ 。该序列的自注意力输出为一个长度相同的序列 $\mathbf { y } _ { 1 } , \ldots , \mathbf { y } _ { n } ;$ 其中：

$$
\mathbf { y } _ { i } = f ( \mathbf { x } _ { i } , ( \mathbf { x } _ { 1 } , \mathbf { x } _ { 1 } ) , \ldots , ( \mathbf { x } _ { n } , \mathbf { x } _ { n } ) ) \in \mathbb { R } ^ { d }\tag{10.6.1}
$$

根据(10.2.

\mathbf { x } _ { n } ) ) \in \mathbb { R } ^ { d }\tag{10.6.1}
$$

根据(10.2.4)中定义的注意力汇聚函数 $f _ { \circ }$ 下面的代码片段是基于多头注意力对一个张量完成自注意力的计算，张量的形状为（批量大小，时间步的数目或词元序列的长度， $d )$ 。输出与输入的张量形状相同。

---

## 第 427 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.6.1:比较卷积神经网络（填充词元被忽略）、循环神经网络和自注意力三种架构
Context: 接下来比较下面几个架构，目标都是将由n个词元组成的序列映射到另一个长度相等的序列，其中的每个输入词元或输出词元都由d维向量表示。

具体来说，将比较的是卷积神经网络、循环神经网络和自注意力这几个架构的计算复杂性、顺序操作和最大路径长度。请注意，顺序操作会妨碍并行计算，而任意的序列位置组合之间的路径越短，则能更轻松地学习序列中的远距离依赖关系(Hochreiter et al., 2001)。 考虑一个卷积核大小为k的卷积层。在后面的章节将提供关于使用卷积神经网络处理序列的更多详细信息。

在后面的章节将提供关于使用卷积神经网络处理序列的更多详细信息。目前只需要知道的是，由于序列长度是n，输入和输出的通道数量都是d，所以卷积层的计算复杂度为 $\mathcal { O } ( k n d ^ { 2 } )$ 如图10.6.1所示，卷积神经网络是分层的，因此为有 $\mathcal { O } ( 1 )$ 个顺序操作，最大路径长度为 $\mathcal { O } ( n / k )$ 。例如， $\mathbf { x } _ { 1 }$ 和 $\mathbf { \left. x _ { 5 } \right.

例如， $\mathbf { x } _ { 1 }$ 和 $\mathbf { \left. x _ { 5 } \right. }$ 处于图10.6.1中卷积核大小

10.6.2 比较卷积神经网络、循环神经网络和自注意力

接下来比较下面几个架构，目标都是将由n个词元组成的序列映射到另一个长度相等的序列，其中的每个输入词元或输出词元都由d维向量表示。具体来说，将比较的是卷积神经网络、循环神经网络和自注意力这几个架构的计算复杂性、顺序操作和最大路径长度。请注意，顺序操作会妨碍并行计算，而任意的序列位置组合之间的路径越短，则能更轻松地学习序列中的远距离依赖关系(Hochreiter et al., 2001)。

图10.6.

, 2001)。

图10.6.1:比较卷积神经网络（填充词元被忽略）、循环神经网络和自注意力三种架构

考虑一个卷积核大小为k的卷积层。在后面的章节将提供关于使用卷积神经网络处理序列的更多详细信息。目前只需要知道的是，由于序列长度是n，输入和输出的通道数量都是d，所以卷积层的计算复杂度为 $\mathcal { O } ( k n d ^ { 2 } )$ 如图10.6.1所示，卷积神经网络是分层的，因此为有 $\mathcal { O } ( 1 )$ 个顺序操作，最大路径长度为 $\mathcal { O } ( n / k )$ 。例如， $\mathbf { x } _ { 1 }$ 和 $\mathbf { \left. x _ { 5 } \right. }$ 处于图10.6.

例如， $\mathbf { x } _ { 1 }$ 和 $\mathbf { \left. x _ { 5 } \right. }$ 处于图10.6.1中卷积核大小为3的双层卷积神经网络的感受野内。

当更新循环神经网络的隐状态时， $d \times d \hbar \nabla$ 重矩阵和d维隐状态的乘法计算复杂度为 $\mathcal { O } ( d ^ { 2 } )$ 。由于序列长度为 $^ { \mathrm { ~ \tiny ~ n , ~ } }$ 因此循环神经网络层的计算复杂度为 $\mathcal { O } ( n d ^ { 2 } )$ 。根据图10.6.1，有 ${ \mathcal { O } } ( n )$ 个顺序操作无法并行化，最大路径长度也是 ${ \mathcal { O } } ( n )$ 0

在自注意力中，查询、键和值都是 $n ~ \times$ d矩阵。考虑(10.3.

考虑(10.3.5)中缩放的”点一积“注意力，其中 $^ \mathrm { t } n \times$ d矩阵乘以 $d \times n$ 矩阵。之后输出的 $n \times n$ 矩阵乘 $\downarrow \lambda \times d$ 矩阵。因此，自注意力具有 $\mathcal { O } ( n ^ { 2 } d )$ 计算复杂性。正如在图10.6.1中所讲，每个词元都通过自注意力直接连接到任何其他词元。因此，有O(1)个顺序操作可以并行计算，最大路径长度也是O(1)。

---

## 第 428 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { p _ { i , 2 j } = \sin \left( \frac { i } { 1 0 0 0 0 ^ { 2 j / d } } \right) , } \\
 { p _ { i , 2 j + 1 } = \cos \left( \frac { i } { 1 0 0 0 0 ^ { 2 j / d } } \right) . } \end{array}\tag{10.6.2}
$$

总而言之，卷积神经网络和自注意力都拥有并行计算的优势，而且自注意力的最大路径长度最短。但是因为其计算复杂度是关于序列长度的二次方，所以在很长的序列中计算会非常慢。

10.6.3 位置编码

在处理词元序列时，循环神经网络是逐个的重复地处理词元的，而自注意力则因为并行计算而放弃了顺序操作。为了使用序列的顺序信息，通过在输入表示中添加位置编码（positionalencoding）来注入绝对的或相对的位置信息。位置编码可以通过学习得到也可以直接固定得到。接下来描述的是基于正弦函数和余弦函数的固定位置编码 (Vaswani et al., 2017)。

假设输入表示X $\in \mathbb { R } ^ { n \times d }$ 包含一个序列中n个词元的d维嵌入表示。

2017)。

假设输入表示X $\in \mathbb { R } ^ { n \times d }$ 包含一个序列中n个词元的d维嵌入表示。位置编码使用相同形状的位置嵌入矩阵$\mathbf { p } \in \mathbb { R } ^ { n \times d }$ 输出X+P，矩阵第i行、第2j列和2j+1列上的元素为：

$$
\begin{array} { r } { p _ { i , 2 j } = \sin \left( \frac { i } { 1 0 0 0 0 ^ { 2 j / d } } \right) , } \\
 { p _ { i , 2 j + 1 } = \cos \left( \frac { i } { 1 0 0 0 0 ^ { 2 j / d } } \right) . } \end{array}\tag{10.6.2}
$$

乍一看，这种基于三角函数的设计看起来很奇怪。在解释这个设计之前，让我们先在下面的PositionalEncoding类中实现它。

在位置嵌入矩阵P中，行代表词元在序列中的位置，列代表位置编码的不同维度。从下面的例子中可以看到位置嵌入矩阵的第6列和第7列的频率高于第8列和第9列。第6列和第7列之间的偏移量（第8列和第9列相同）是由于正弦函数和余弦函数的交替。

---

## 第 429 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 绝对位置信息

[图像描述] part03_b73d95ca7f417b8a965515d1741d8d4439bd35b95d4240ae1263a4e8a280f23d.jpg

The image is a line graph titled only by its axis labels: x-axis “Row (position)” ranges from 0 to 60, and y-axis values range from -1.0 to 1.0 with gridlines. A legend identifies four sinusoidal curves: “Col 6” (solid blue), “Col 7” (dashed magenta), “Col 8” (dash-dot green), and “Col 9” (dotted red).

The curves show phase-shifted oscillations with amplitudes near ±1: Col 6 begins near 0, peaks near row 9, reaches a minimum near row 29, and peaks again near row 44. Col 7 starts near 1, reaches minima around rows 20 and 53, and peaks near row 34. Col 8 starts near 0, peaks around row 16, reaches a minimum near row 44, and rises toward row 60. Col 9 starts near 1, has a minimum near row 30, and rises toward a peak near row 58.

Technically, the plot illustrates column-wise sinusoidal patterns or phase-shifted periodic features across row positions, likely in a data matrix or signal-analysis context.

绝对位置信息

为了明白沿着编码维度单调降低的频率与绝对位置信息的关系，让我们打印出0,1....,7的二进制表示形式。正如所看到的，每个数字、每两个数字和每四个数字上的比特值在第一个最低位、第二个最低位和第三个最低位上分别交替。



在二进制表示中，较高比特位的交替频率低于较低比特位，与下面的热图所示相似，只是位置编码通过使用三角函数在编码维度上降低频率。由于输出是浮点数，因此此类连续表示比二进制表示法更节省空间。

---

## 第 430 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 相对位置信息

[图像描述] part03_e4204f6b0498b38cd1506a2b3bb05a36a7e50c2ebaa122bfa5d1157b0af973fe.jpg

Heatmap/matrix plot with y-axis labeled **“Row (position)”** (ticks 0, 10, 20, 30, 40, 50) and x-axis labeled **“Column (encoding dimension)”** (ticks 0 and 20). A colorbar at right ranges from **−1.0** to **1.0** with labels **−1.0, −0.5, 0.0, 0.5, 1.0**, using a white-to-dark-blue scale.

The main subject is a two-dimensional encoding matrix. Its left columns show irregular, row-dependent alternating light/dark patches, while the right columns form mostly uniform, regular vertical blue/white stripes across rows. This visualizes how values differ by row position and encoding dimension; it appears to be a positional-encoding or embedding-style heatmap. No other text or labels are visible.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad \left[ \begin{array} { c c } { \cos ( \delta \omega _ { j } ) } & { \sin ( \delta \omega _ { j } ) } \\
 { - \sin ( \delta \omega _ { j } ) } & { \cos ( \delta \omega _ { j } ) } \end{array} \right] \left[ \begin{array} { c c } { p _ { i , 2 j } } \\
 { p _ { i , 2 j + 1 } } \end{array} \right] } \\ & { = \left[ \begin{array} { c c } { \cos ( \delta \omega _ { j } ) \sin ( i \omega _ { j } ) + \sin ( \delta \omega _ { j } ) \cos ( i \omega _ { j } ) } \\ { - \sin

相对位置信息

除了捕获绝对位置信息之外，上述的位置编码还允许模型学习得到输入序列中相对位置信息。这是因为对于任何确定的位置偏移δ，位置i+δ处的位置编码可以线性投影位置i处的位置编码来表示。

这种投影的数学解释是，令 $\begin{array} { r l r } { \dot { \omega } _ { j } } & { { } = } & { 1 / 1 0 0 0 0 ^ { 2 j / d } } \end{array}$ ，对于任何确定的位置偏移δ，(10.6.2)中的任何一对$\left( p _ { i , 2 j } , p _ { i , 2 j + 1 } \right)$ 都可以线性投影到 $( p _ { i + \delta , 2 j } , p _ { i + \delta ,

2 j } , p _ { i , 2 j + 1 } \right)$ 都可以线性投影到 $( p _ { i + \delta , 2 j } , p _ { i + \delta , 2 j + 1 } )$

$$
\begin{array} { r l } & { \quad \left[ \begin{array} { c c } { \cos ( \delta \omega _ { j } ) } & { \sin ( \delta \omega _ { j } ) } \\
 { - \sin ( \delta \omega _ { j } ) } & { \cos ( \delta \omega _ { j } ) } \end{array} \right] \left[ \begin{array} { c c } { p _ { i , 2 j } } \\
 { p _ { i ,

2 j } } \\
 { p _ { i , 2 j + 1 } } \end{array} \right] } \\ & { = \left[ \begin{array} { c c } { \cos ( \delta \omega _ { j } ) \sin ( i \omega _ { j } ) + \sin ( \delta \omega _ { j } ) \cos ( i \omega _ { j } ) } \\
 { - \sin ( \delta \omega _ { j } ) \sin ( i \omega _ { j } ) + \cos ( \delta \omega _ { j } ) \cos ( i \omega _ { j } ) } \end{array} \right] } \\ & { = \left[ \sin \left( ( i + \delta ) \omega _ { j } \right) \right] } \\ & { = \left[ \begin{array} { c c } { p _ { i + \delta , j } } \\
 { p _ { i + \delta , 2 j + 1 } } \end{array} \right] } \end{array}\tag{10.6.3}
$$

2×2投影矩阵不依赖于任何位置的索引i。

---

## 第 431 页

小结

·在自注意力中，查询、键和值都来自同一组输入。

· 卷积神经网络和自注意力都拥有并行计算的优势，而且自注意力的最大路径长度最短。但是因为其计算复杂度是关于序列长度的二次方，所以在很长的序列中计算会非常慢。

·为了使用序列的顺序信息，可以通过在输入表示中添加位置编码，来注入绝对的或相对的位置信息。

练习

1. 假设设计一个深度架构，通过堆叠基于位置编码的自注意力层来表示序列。可能会存在什么问题？

2. 请设计一种可学习的位置编码方法。

Discussions123

10.7 Transformer

10.6.2节中比较了卷积神经网络（CNN）、循环神经网络（RNN）和自注意力(self-attention)。值得注意的是.自注意力同时具有并行计算和最短的最大路径长度这两个优势。

值得注意的是.自注意力同时具有并行计算和最短的最大路径长度这两个优势。因此，使用自注意力来设计深度架构是很有吸引力的。对比之前仍然依赖循环神经网络实现输入表示的自注意力模型(Cheng et al., 2016, Lin et al., 2017Paulus et al., 2017)，Transformer模型完全基于注意力机制，没有任何卷积层或循环神经网络层(Vaswani etal.,2017)。尽管Transformer最初是应用于在文本数据上的序列到序列学习，但现在已经推广到各种现代的深度学习中，例如语言、视觉、语音和强化学习领域。

10.7.1 模型

Transformer作为编码器一解码器架构的一个实例，其整体架构图在图10.7.1中展示。正如所见到的，Trans-former是由编码器和解码器组成的。与图10.

7.1中展示。正如所见到的，Trans-former是由编码器和解码器组成的。与图10.4.1中基于Bahdanau注意力实现的序列到序列的学习相比,Trans-former的编码器和解码器是基于自注意力的模块叠加而成的，源（输入）序列和目标（输出）序列的嵌入(embedding）表示将加上位置编码（positional encoding)，再分别输入到编码器和解码器中。

123 https://discuss.d21.ai/t/5762

---

## 第 432 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图10.7.1: transformer架构
Context: 413 图图10.7.1中概述了Transformer的架构。从宏观角度来看，Transformer的编码器是由多个相同的层叠加而成的，每个层都有两个子层（子层表示为sublayer)。第一个子层是多头自注意力(multi-head self-attention)汇聚；第二个子层是基于位置的前馈网络(positionwise feed-forward network)。具体来说，在计算编码器的自注意力时，查询、键和值都来自前一个编码器层的输出。

具体来说，在计算编码器的自注意力时，查询、键和值都来自前一个编码器层的输出。受7.6节中残差网络的启发，每个子层都采用了残差连接(residual connection)。在Transformer中，对于序列中任何位置的任何输 $\boldsymbol { \lambda } \mathbf { x } \in \mathbb { R } ^ { d }$ ，都要求满足 $s \mathrm { u b l a y e r } ( \mathbf { x } ) \in \mathbb { R } ^ { d }$ ，以便残差连接满足 $\mathbf { x } + \mathrm { s u b l a y e r

图10.7.1: transformer架构

图图10.7.1中概述了Transformer的架构。从宏观角度来看，Transformer的编码器是由多个相同的层叠加而成的，每个层都有两个子层（子层表示为sublayer)。第一个子层是多头自注意力(multi-head self-attention)汇聚；第二个子层是基于位置的前馈网络(positionwise feed-forward network)。具体来说，在计算编码器的自注意力时，查询、键和值都来自前一个编码器层的输出。受7.6节中残差网络的启发，每个子层都采用了残差连接(residual connection)。

受7.6节中残差网络的启发，每个子层都采用了残差连接(residual connection)。在Transformer中，对于序列中任何位置的任何输 $\boldsymbol { \lambda } \mathbf { x } \in \mathbb { R } ^ { d }$ ，都要求满足 $s \mathrm { u b l a y e r } ( \mathbf { x } ) \in \mathbb { R } ^ { d }$ ，以便残差连接满足 $\mathbf { x } + \mathrm { s u b l a y e r } ( \mathbf { x } ) \in \mathbb { R } ^ { d } \mathfrak { c }$ 在残差连接的加法计算之后，紧接着应用层规范化(layer normalization）(Ba et al.,2016)。因此，输入序列对应的每个位置，Transformer编码器都将

---

## 第 433 页

输出一个d维表示向量。

Transformer解码器也是由多个相同的层叠加而成的，并且层中使用了残差连接和层规范化。除了编码器中描述的两个子层之外，解码器还在这两个子层之间插入了第三个子层，称为编码器一解码器注意力(encoder-decoder attention）层。在编码器一解码器注意力中，查询来自前一个解码器层的输出，而键和值来自整个编码器的输出。在解码器自注意力中，查询、键和值都来自上一个解码器层的输出。但是，解码器中的每个位置只能考虑该位置之前的所有位置。这种掩蔽（masked）注意力保留了自回归（auto-regressive）属性，确保预测仅依赖于已生成的输出词元。

在此之前已经描述并实现了基于缩放点积多头注意力10.5节和位置编码10.6.3节。接下来将实现Transformer模型的剩余部分。

10.7.2 基于位置的前馈网络

基于位置的前馈网络对序列中的所有位置的表示进行变换时使用的是同一个多层感知机(MLP)，这就是称前馈网络是基于位置的（positionwise）的原因。在下面的实现中，输入x的形状（批量大小，时间步数或序列长度，隐单元数或特征维度）将被一个两层的感知机转换成形状为（批量大小，时间步数，ffn\_num\_outputs）的输出张量。



下面的例子显示，改变张量的最里层维度的尺寸，会改变成基于位置的前馈网络的输出尺寸。因为用同一个多层感知机对所有位置上的输入进行变换，所以当所有这些位置的输入相同时，它们的输出也是相同的。



(continues on next page)

---

## 第 434 页

(continued from previous page)





10.7.3 残差连接和层规范化

现在让我们关注图10.7.1中的加法和规范化（add&norm）组件。正如在本节开头所述，这是由残差连接和紧随其后的层规范化组成的。两者都是构建有效的深度架构的关键。

7.5节中解释了在一个小批量的样本内基于批量规范化对数据进行重新中心化和重新缩放的调整。层规范化和批量规范化的目标相同，但层规范化是基于特征维度进行规范化。尽管批量规范化在计算机视觉中被广泛应用，但在自然语言处理任务中（输入通常是变长序列）批量规范化通常不如层规范化的效果好。

以下代码对比不同维度的层规范化和批量规范化的效果。

现在可以使用残差连接和层规范化来实现AddNorm类。暂退法也被作为正则化方法使用。

---

## 第 435 页

残差连接要求两个输入的形状相同，以便加法操作后输出张量的形状相同。





10.7.4 编码器

有了组成Transformer编码器的基础组件，现在可以先实现编码器中的一个层。下面的EncoderBlock类包含两个子层：多头自注意力和基于位置的前馈网络，这两个子层都使用了残差连接和紧随的层规范化。



正如从代码中所看到的，Transformer编码器中的任何层都不会改变其输入的形状。

---

## 第 436 页

下面实现的Transformer编码器的代码中，堆叠了num\_layers个EncoderBlock类的实例。由于这里使用的是值范围在-1和1之间的固定位置编码，因此通过学习得到的输入的嵌入表示的值需要先乘以嵌入维度的平方根进行重新缩放，然后再与位置编码相加。



下面我们指定了超参数来创建一个两层的Transformer编码器。Transformer编码器输出的形状是（批量大小，时间步数目，num\_hiddens)。

---

## 第 437 页

10.7.5 解码器

如图10.7.1所示，Transformer解码器也是由多个相同的层组成。在DecoderBlock类中实现的每个层包含了三个子层：解码器自注意力、“编码器-解码器”注意力和基于位置的前馈网络。这些子层也都被残差连接和紧随的层规范化围绕。

正如在本节前面所述，在掩蔽多头解码器自注意力层（第一个子层）中，查询、键和值都来自上一个解码器层的输出。关于序列到序列模型(sequence-to-sequencemodel)，在训练阶段，其输出序列的所有位置(时间步）的词元都是已知的；然而，在预测阶段，其输出序列的词元是逐个生成的。因此，在任何解码器时间步中，只有生成的词元才能用于解码器的自注意力计算中。

因此，在任何解码器时间步中，只有生成的词元才能用于解码器的自注意力计算中。为了在解码器中保留自回归的属性，其掩蔽自注意力设定了参数dec\_valid\_lens，以便任何查询都只会与解码器中所有已经生成词元的位置（即直到该查询位置为止）进行注意力计算。



(continues on next page)

---

## 第 438 页

(continued from previous page)



为了便于在“编码器一解码器”注意力中进行缩放点积计算和残差连接中进行加法计算，编码器和解码器的特征维度都是num\_hiddens。





现在我们构建了由num\_layers个DecoderBlock实例组成的完整的Transformer解码器。最后，通过一个全连接层计算所有vocab\_size个可能的输出词元的预测值。解码器的自注意力权重和编码器解码器注意力权重都被存储下来，方便日后可视化的需要。



(continues on next page)

---

## 第 439 页

(continued from previous page)



10.7.6 训练

依照Transformer架构来实例化编码器一解码器模型。在这里，指定Transformer的编码器和解码器都是2层，都使用4头注意力。与9.7.4节类似，为了进行序列到序列的学习，下面在“英语一法语”机器翻译数据集上训练Transformer模型。



(continues on next page)

---

## 第 440 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 训练结束后，使用Transformer模型将一些英语句子翻译成法语，并且计算它们的BLEU分数。

[图像描述] part03_d55df2e07f4eab1b08326a46e5469eae391e398a0ebb60b9bdaeec6bbf878a7d.jpg

Line graph plotting training “loss” (y-axis) against “epoch” (x-axis). Visible tick labels: y-axis 0.05, 0.10, 0.15; x-axis 50, 100, 150, 200. A single blue curve begins near 0.18 at epoch 0, falls steeply to roughly 0.06 by epoch 50, then declines more gradually, flattening around 0.03–0.04 by epoch 200 with minor fluctuations. Gray gridlines are present. Technical meaning: a machine-learning learning curve showing loss decreasing over training epochs, indicating model convergence/improvement; the plateau suggests diminishing returns after early epochs.

(continued from previous page)







训练结束后，使用Transformer模型将一些英语句子翻译成法语，并且计算它们的BLEU分数。

---

## 第 441 页

当进行最后一个英语到法语的句子翻译工作时，让我们可视化Transformer的注意力权重。编码器自注意力权重的形状为（编码器层数，注意力头数，num\_steps或查询的数目，num\_steps或“键一值”对的数目)。





在编码器的自注意力中，查询和键都来自相同的输入序列。因为填充词元是不携带信息的，因此通过指定输入序列的有效长度可以避免查询与使用填充词元的位置计算注意力。接下来，将逐行呈现两层多头注意力的权重。每个注意力头都根据查询、键和值的不同的表示子空间来表示不同的注意力。

为了可视化解码器的自注意力权重和“编码器一解码器”的注意力权重，我们需要完成更多的数据操作工作。例如用零填充被掩蔽住的注意力权重。值得注意的是，解码器的自注意力权重和“编码器一解码器”的注意力权重都有相同的查询：即以序列开始词元（beginning-of-sequence,BOS）打头，再与后续输出的词元共同组成序列。



(continues on next page)

---

## 第 442 页

由于解码器自注意力的自回归属性，查询不会对当前位置之后的“键一值”对进行注意力计算。





与编码器的自注意力的情况类似，通过指定输入序列的有效长度，输出序列的查询不会与输入序列中填充位置的词元进行注意力计算。

---

## 第 443 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 10. 注意力机制 尽管Transformer架构是为了序列到序列的学习而提出的，但正如本书后面将提及的那样，Transformer编码器或Transformer解码器通常被单独用于不同的深度学习任务中。

[图像描述] part03_fc6c10961b1f0f3e969e38078cb2f8a5670c87176451d25fc453259df66a2da9.jpg

The image shows eight attention-weight heatmaps in a 2×4 grid, labeled **Head 1**, **Head 2**, **Head 3**, and **Head 4** across both rows. Axes are labeled **Query positions** (vertical, ticks 0 and 5) and **Key positions** (horizontal, ticks 0 and 5). A shared colorbar on the right ranges from **0.0** (white/light) to **0.6** (dark red), indicating attention weight magnitude.

Dark red cells show high attention between specific query and key positions. The patterns differ by head: some concentrate near the earliest key positions, some show diagonal-like structure, and others show broader horizontal or vertical bands. The bottom row’s Head 4 has a prominent strong band near higher key positions.

Educational/technical meaning: these are attention maps, likely from a transformer model, visualizing how different attention heads distribute focus from query positions to key positions. The two rows are not labeled, so their distinction cannot be determined from the image alone.

尽管Transformer架构是为了序列到序列的学习而提出的，但正如本书后面将提及的那样，Transformer编码器或Transformer解码器通常被单独用于不同的深度学习任务中。

小结

·Transformer是编码器一解码器架构的一个实践，尽管在实际情况中编码器或解码器可以单独使用。

· 在Transformer中，多头自注意力用于表示输入序列和输出序列，不过解码器必须通过掩蔽机制来保留自回归属性。

· Transformer中的残差连接和层规范化是训练非常深度模型的重要工具。

· Transformer模型中基于位置的前馈网络使用同一个多层感知机，作用是对所有序列位置的表示进行转换。

练习

1. 在实验中训练更深的Transformer将如何影响训练速度和翻译效果?

2.

在实验中训练更深的Transformer将如何影响训练速度和翻译效果?

2. 在Transformer中使用加性注意力取代缩放点积注意力是不是个好办法？为什么？

3. 对于语言模型，应该使用Transformer的编码器还是解码器，或者两者都用？如何设计?

4. 如果输入序列很长，Transformer会面临什么挑战？为什么？

5. 如何提高Transformer的计算速度和内存使用效率？提示：可以参考论文(Tay et al.,2020)。

6. 如果不使用卷积神经网络，如何设计基于Transformer模型的图像分类任务？提示：可以参考VisionTransformer (Dosovitskiy et al., 2021)。

Discussions¹24

124https://discuss.d21.ai/t/5756

---

## 第 444 页

[Unsearchable PDF page 444]

---

## 第 445 页

优化算法

截止到目前，本书已经使用了许多优化算法来训练深度学习模型。优化算法使我们能够继续更新模型参数并使损失函数的值最小化。这就像在训练集上评估一样。事实上，任何满足于将优化视为黑盒装置，以在简单的设置中最小化目标函数的人，都可能会知道存在着一系列此类“咒语”（名称如“SGD”和“Adam”)。

但是，为了做得更好，还需要更深入的知识。优化算法对于深度学习非常重要。一方面，训练复杂的深度学习模型可能需要数小时、几天甚至数周。优化算法的性能直接影响模型的训练效率。

优化算法的性能直接影响模型的训练效率。另一方面，了解不同优化算法的原则及其超参数的作用将使我们能够以有针对性的方式调整超参数，以提高深度学习模型的性能

在本章中，我们深入探讨常见的深度学习优化算法。深度学习中出现的几乎所有优化问题都是非凸的。尽管如此，在凸问题背景下设计和分析算法是非常有启发性的。正是出于这个原因，本章包括了凸优化的入门，以及凸目标函数上非常简单的随机梯度下降算法的证明。

11.1 优化和深度学习

本节将讨论优化与深度学习之间的关系以及在深度学习中使用优化的挑战。对于深度学习问题，我们通常会先定义损失函数。

对于深度学习问题，我们通常会先定义损失函数。一旦我们有了损失函数，我们就可以使用优化算法来尝试最小化损失。在优化中，损失函数通常被称为优化问题的目标函数。按照传统惯例，大多数优化算法都关注的是最小化。如果我们需要最大化目标，那么有一个简单的解决方案：在目标函数前加负号即可。

---

## 第 446 页

11.1.1 优化的目标

尽管优化提供了一种最大限度地减少深度学习损失函数的方法，但本质上，优化和深度学习的目标是根本不同的。前者主要关注的是最小化目标，后者则关注在给定有限数据量的情况下寻找合适的模型。在4.4节中，我们详细讨论了这两个目标之间的区别。例如，训练误差和泛化误差通常不同：由于优化算法的目标函数通常是基于训练数据集的损失函数，因此优化的目标是减少训练误差。但是，深度学习（或更广义地说，统计推断）的目标是减少泛化误差。为了实现后者，除了使用优化算法来减少训练误差之外，我们还需要注意过拟合。

为了说明上述不同的目标，引入两个概念风险和经验风险。如4.9.3节所述，经验风险是训练数据集的平均损失，而风险则是整个数据群的预期损失。下面我们定义了两个函数：风险函数f和经验风险函数g。假设我们只有有限的训练数据。因此，这里的g不如f平滑。



下图说明，训练数据集的最低经验风险可能与最低风险（泛化误差）不同。

---

## 第 447 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 11.1.2 深度学习中的优化挑战

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x ) = x \cdot \cos ( \pi x ) \mathrm { f o r } - 1 . 0 \leq x \leq 2 . 0 ,\tag{11.1.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.1. 优化和深度学习

[图像描述] part03_1c96cbef995c8729e458a7ad959cf52dd971fa775429e55b4691cfe9c937000f.jpg

A line plot with a gray grid. The vertical axis is labeled **“risk”** with ticks from **0.00** down to **−1.25** in increments of 0.25. The horizontal axis is labeled **“x”** with ticks at **0.6, 0.8, 1.0, 1.2, 1.4**.

Two curves are shown: a smooth solid blue U-shaped curve, and a dashed magenta/purple curve with wiggles. An arrow labeled **“min of risk”** points to the minimum of the solid blue curve, near x ≈ 1.1 and risk ≈ −1.0. Another arrow labeled **“min of empirical risk”** points to the lower minimum of the dashed curve, near x ≈ 1.0 and risk ≈ −1.2.

The diagram illustrates the difference between minimizing true risk and minimizing empirical risk; the empirical-risk minimum is shifted and lower than the true-risk minimum.

[图像描述] part03_c7b1f776b000cc6f4af6f9328192f71351b473353cc62ce13f13f8393e0055a9.jpg

A Cartesian graph plots a smooth blue function labeled **f(x)** on the vertical axis against **x** on the horizontal axis, with gridlines. The x-axis spans about −1 to 2; the f(x)-axis spans about −1 to 2. Two labeled arrows identify features on the curve: **“local minimum”** points to a shallow dip near x ≈ −0.3, while **“global minimum”** points to the lowest dip on the shown graph near x ≈ 1.1. The curve rises to about f(x)=1 at x=−1 and to about f(x)=2 at x=2. Educational meaning: the figure illustrates the difference between a local minimum (lower than nearby points but not the lowest overall) and a global minimum (the lowest value shown over the displayed domain). Visible text/OCR: “f(x)”, “x”, “local minimum”, “global minimum”.

11.1.2 深度学习中的优化挑战

本章将关注优化算法在最小化目标函数方面的性能，而不是模型的泛化误差。在3.1节中，我们区分了优化问题中的解析解和数值解。在深度学习中，大多数目标函数都很复杂，没有解析解。相反，我们必须使用数值优化算法。本章中的优化算法都属于此类别。

深度学习优化存在许多挑战。其中最令人烦恼的是局部最小值、鞍点和梯度消失。

局部最小值

对于任何目标函数 $f ( x )$ ，如果在x处对应的 $f ( x )$ 值小于在x附近任意其他点的 $f ( x )$ 值，那么 $f ( x )$ 可能是局部最小值。如果 $f ( x )$ 在x处的值是整个域中目标函数的最小值，那么 $.

f ( x )$ 是全局最小值。

例如，给定函数

$$
f ( x ) = x \cdot \cos ( \pi x ) \mathrm { f o r } - 1 . 0 \leq x \leq 2 . 0 ,\tag{11.1.1}
$$

我们可以近似该函数的局部最小值和全局最小值。

---

## 第 448 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 如下例所示，较高维度的鞍点甚至更加隐蔽。考虑这个函数 $f ( x , y ) = x ^ { 2 } - y ^ { 2 }$ 。它的鞍点为(0,0)。这是关于y的最大值，也是关于x的最小值。此外，它看起来像个马鞍，这就是鞍点的名字由来。

[图像描述] part03_da3fe544f1b700a04b9a53e77360b8976e32dbb5c72cbba45e24f8667d4f71e8.jpg

Line graph on Cartesian axes: horizontal axis labeled “x” with ticks −2, −1, 0, 1, 2; vertical axis labeled “f(x)” with ticks −5, 0, 5. A blue curve rises from lower left to upper right, flattening near the origin. An arrow points to the origin (0,0), labeled “saddle point.” The curve resembles f(x)=x³. Educational meaning: at the labeled saddle point the slope is zero, but it is not a local maximum or minimum; the function is momentarily flat and then continues increasing, illustrating a stationary point/saddle point and inflection behavior. Visible text/OCR: “f(x)”, “x”, “saddle point”, and axis tick labels.

深度学习模型的目标函数通常有许多局部最优解。当优化问题的数值解接近局部最优值时，随着目标函数解的梯度接近或变为零，通过最终迭代获得的数值解可能仅使目标函数局部最优，而不是全局最优。只有一定程度的噪声可能会使参数跳出局部最小值。事实上，这是小批量随机梯度下降的有利特性之一。在这种情况下，小批量上梯度的自然变化能够将参数从局部极小值中跳出。

鞍点

除了局部最小值之外，鞍点是梯度消失的另一个原因。鞍点（saddlepoint）是指函数的所有梯度都消失但既不是全局最小值也不是局部最小值的任何位置。考虑这个函数f(x)= x3。它的一阶和二阶导数在x=0时消失。

考虑这个函数f(x)= x3。它的一阶和二阶导数在x=0时消失。这时优化可能会停止，尽管它不是最小值。





如下例所示，较高维度的鞍点甚至更加隐蔽。考虑这个函数 $f ( x , y ) = x ^ { 2 } - y ^ { 2 }$ 。它的鞍点为(0,0)。这是关于y的最大值，也是关于x的最小值。此外，它看起来像个马鞍，这就是鞍点的名字由来。

---

## 第 449 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 我们假设函数的输入是k维向量，其输出是标量，因此其Hessian矩阵（也称黑塞矩阵）将有k个特征值（参考特征分解的在线附录125)。函数的解可能是局部最小值、局部最大值或函数梯度为零位置处的鞍点：

[图像描述] part03_fb6f35bdca59b75c2037c9d9d776f8ef16c7afe61558cbedcd94f42f6539dfe8.jpg

A 3D wireframe plot of a blue saddle-shaped surface, characteristic of a hyperbolic paraboloid. The plot has labeled horizontal axes **x** and **y**, each with ticks **−1, 0, 1**. The vertical axis shows ticks **1, 0, −1**. A small red mark/dot appears near the central saddle point at the origin. The surface curves upward in one direction and downward in the perpendicular direction, illustrating a saddle point—relevant in multivariable calculus and optimization as a point that is a minimum along one axis and a maximum along another. No title or legend is visible.

我们假设函数的输入是k维向量，其输出是标量，因此其Hessian矩阵（也称黑塞矩阵）将有k个特征值（参考特征分解的在线附录125)。函数的解可能是局部最小值、局部最大值或函数梯度为零位置处的鞍点：

·当函数在零梯度位置处的Hessian矩阵的特征值全部为正值时，我们有该函数的局部最小值;

· 当函数在零梯度位置处的Hessian矩阵的特征值全部为负值时，我们有该函数的局部最大值;

· 当函数在零梯度位置处的Hessian矩阵的特征值为负值和正值时，我们有该函数的一个鞍点。

对于高维度问题，至少部分特征值为负的可能性相当高。这使得鞍点比局部最小值更有可能出现。

对于高维度问题，至少部分特征值为负的可能性相当高。这使得鞍点比局部最小值更有可能出现。我们将在下一节介绍凸性时讨论这种情况的一些例外。简而言之，凸函数是Hessian函数的特征值永远不为负值的函数。不幸的是，大多数深度学习问题并不属于这一类。尽管如此，它还是研究优化算法的一个很好的工具。

梯度消失

可能遇到的最隐蔽问题是梯度消失。回想一下我们在4.1.2节中常用的激活函数及其衍生函数。例如，假设我们想最小化函数 $f ( x ) = \operatorname { t a n h } ( x )$ ，然后我们恰好从x=4开始。正如我们所看到的那样，f的梯度接近零。

正如我们所看到的那样，f的梯度接近零。更具体地说， $f ^ { \prime } ( x ) = 1 - \operatorname { t a n h } ^ { 2 } ( x )$ ，因此是 $f ^ { \prime } ( 4 ) = 0 . 0 0 1 3 \mathrm { { \circ } }$ 因此，在我们取得进展之前，优化将会停滞很长一段时间。事实证明，这是在引入ReLU激活函数之前训练深度学习模型相当棘手的原因之一。



125 https://d2l.ai/chapter\_appendix-mathematics-for-deep-learning/eigendecomposition.html

---

## 第 450 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 431 正如我们所看到的那样，深度学习的优化充满挑战。幸运的是，有一系列强大的算法表现良好，即使对于初学者也很容易使用。此外，没有必要找到最优解。局部最优解或其近似解仍然非常有用。

[图像描述] part03_54aaa4df8671dbc5ccaeb8e73a56f89e416498804d1da47962b8220f6bb10776.jpg

The image is a plot of an S-shaped tanh activation function: a blue curve rises monotonically from about −1 on the left to about 1 on the right, crossing 0 near x = 0. Axes are labeled **x** (horizontal) and **f(x)** (vertical). Grid lines and tick labels are visible: x ticks at **−2, 0, 2, 4**; y ticks at **−1.0, −0.5, 0.0, 0.5, 1.0**. An arrow points to the curve’s nearly flat upper-right region, labeled **“vanishing gradient.”** Educationally, the figure illustrates saturation of the tanh activation: where the function flattens near its limits, gradients become very small, contributing to the vanishing-gradient problem in neural networks.

正如我们所看到的那样，深度学习的优化充满挑战。幸运的是，有一系列强大的算法表现良好，即使对于初学者也很容易使用。此外，没有必要找到最优解。局部最优解或其近似解仍然非常有用。

小结

· 最小化训练误差并不能保证我们找到最佳的参数集来最小化泛化误差。

· 优化问题可能有许多局部最小值。

• 一个问题可能有很多的鞍点，因为问题通常不是凸的。

·梯度消失可能会导致优化停滞，重参数化通常会有所帮助。对参数进行良好的初始化也可能是有益的。

练习

1. 考虑一个简单的MLP，它有一个隐藏层，比如，隐藏层中维度为d和一个输出。证明对于任何局部最小值，至少有d个等效方案。

2.

假设我们有一个对称随机矩阵M,其中条目 $M _ { i j } = M _ { j i }$ 各自从某种概率分布 $\dot { p } _ { i j }$ 中抽取。此外，假设 ${ \it p } _ { i j } ( x ) =$ $p _ { i j } ( - x )$ ，即分布是对称的(详情请参见(Wigner,1958))。

1. 证明特征值的分布也是对称的。也就是说，对于任何特征向量 $\mathbf { \bar { v } } ,$ 关联的特征值λ满足 $P ( \lambda > 0 ) =$ $P ( \lambda < 0 )$ 的概率为 $P ( \lambda > 0 ) = P ( \lambda < 0 )$

2. 为什么以上没有暗示 $P ( \lambda > 0 ) = 0 . 5 ?$

3. 你能想到深度学习优化还涉及哪些其他挑战?

4.

5 ?$

3. 你能想到深度学习优化还涉及哪些其他挑战?

4. 假设你想在（真实的）鞍上平衡一个（真实的）球。

1. 为什么这很难?

2. 能利用这种效应来优化算法吗?

Discussions¹26

126 https://discuss.d21.ai/t/3841

---

## 第 451 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\lambda a + ( 1 - \lambda ) b \in \mathcal { X } \overset { \underset { \mathrm { x y } } { } } { \mathop { \exists } { a } } , b \in \mathcal { X } .\tag{11.2.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 这听起来有点抽象，那我们来看一下图11.2.1里的例 $\yen 0$ 第一组存在不包含在集合内部的线段，所以该集合是非凸的，而另外两组则没有这样的问题。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part03_abe9a8237c730deb8692fcf67def4e58d452e192967b4b172980a2ae5c4f0ee6.jpg

A simple geometry diagram on a white background: a light-blue circular shape with a black outline, drawn like a Pac-Man with a wedge-shaped opening pointing right. There is no visible text or OCR. Two black dots sit on the circular rim near the upper-right and lower-right edges of the opening, and a straight black line connects them across the open wedge. The image likely illustrates a chord joining two points on a circle, with the removed sector/central angle shown by the Pac-Man-like cutout. It may be used to discuss arcs, chords, sectors, or central angles in circle geometry.

[图像描述] part03_d72727ca05cd9cfc573f2e88c2c9b157b3ebd6b87a5d8074c919c1bac7539f9d.jpg

A light blue, irregular convex pentagon with a black outline, shown against a white background. The pentagon has five sides and five corners. Inside it, two black dots are connected by a straight black line segment. The upper dot is located toward the upper-right area, and the lower dot is toward the lower-middle area; the connecting segment runs roughly vertically and stays entirely within the pentagon. There is no visible text, labeling, table, diagram legend, or logo. The image likely illustrates a geometric concept such as a line segment lying inside a convex polygon or connecting two interior points.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图11.2.1：第一组是非凸的，另外两组是凸的。
Context: 接下来来看一下交集图11.2.2。假设χ和)是凸集，那 $\langle \mathscr { L } \mathscr { X } \cap \mathscr { y } \mathscr  \mathrm $ 也是凸集的。现在考虑任意a $b \in \mathcal { X } \cap \mathcal { y }$ ，因为χ和y是凸集，所以连接a和b的线段包含在X和y中。鉴于此，它们也需要包含在χ∩中，从而证明我们的定理。

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: } } { } } { \mathop { \exists } { a } } , b \in \mathcal { X } .\tag{11.2.1} $$ 这听起来有点抽象，那我们来看一下图11.2.1里的例 $\yen 0$ 第一组存在不包含在集合内部的线段，所以该集合是非凸的，而另外两组则没有这样的问题。 图11.2.1：第一组是非凸的，另外两组是凸的。 接下来来看一下交集图11.2.2。假设χ和)是凸集，那 $\langle \mathscr { L } \mathscr { X } \cap \mathscr { y } \mathscr \mathrm $ 也是凸集的。现在考虑任意a $b \in \mat

11.2 凸性

凸性（convexity）在优化算法的设计中起到至关重要的作用，这主要是由于在这种情况下对算法进行分析和测试要容易。换言之，如果算法在凸性条件设定下的效果很差，那通常我们很难在其他条件下看到好的结果。此外，即使深度学习中的优化问题通常是非凸的，它们也经常在局部极小值附近表现出一些凸性。这可能会产生一些像(Izmailov et al., 2018)这样比较有意思的新优化变体。

11.2.1 定义

在进行凸分析之前，我们需要定义凸集（convex sets）和凸函数（convex functions)。

凸集

凸集（convex set）是凸性的基础。简单地说，如果对于任何 $a , b \in { \mathcal { X } } ,$ 连接a和6的线段也位于χ中，则向量空间中的一个集合χ是凸（convex）的。在数学术语上，这意味着对于所有 $\lambda \in [ 0 , 1 ]$ ，我们得到

$$
\lambda a + ( 1 - \lambda ) b \in \mathcal { X } \overset { \underset { \mathrm { x y } } { } } { \mathop { \exists } { a } } , b \in \mathcal { X } .\tag{11.2.1}
$$

这听起来有点抽象，那我们来看一下图11.2.1里的例 $\yen 0$ 第一组存在不包含在集合内部的线段，所以该集合是非凸的，而另外两组则没有这样的问题。

图11.2.1：第一组是非凸的，另外两组是凸的。

接下来来看一下交集图11.2.2。假设χ和)是凸集，那 $\langle \mathscr { L } \mathscr { X } \cap \mathscr { y } \mathscr  \mathrm $ 也是凸集的。现在考虑任意a $b \in \mathcal { X } \cap \mathcal { y }$ ，因为χ和y是凸集，所以连接a和b的线段包含在X和y中。鉴于此，它们也需要包含在χ∩中，从而证明我们的定理。

---

## 第 452 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图11.2.2: 两个凸集的交集是凸的。
Context: 433 我们可以毫不费力地进一步得到这样的结果：给定凸集 $\mathcal { X } _ { i } ,$ 它们的交集 $\cap _ { i } \mathcal { X } _ { i }$ 是凸的。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图11.2.3:两个凸集的并集不一定是凸的。
Context: 我们可以毫不费力地进一步得到这样的结果：给定凸集 $\mathcal { X } _ { i } ,$ 它们的交集 $\cap _ { i } \mathcal { X } _ { i }$ 是凸的。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\lambda f ( x ) + ( 1 - \lambda ) f ( x ^ { \prime } ) \geq f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } ) .\tag{11.2.2}
$$

$ 它们的交集 $\cap _ { i } \mathcal { X } _ { i }$ 是凸的。但是反向是不正确的，考虑两个不相交的集合 $\chi \cap \mathcal { y } = \emptyset$ ，取 $a \in$ X和b $\in \mathcal { V } \mathrm { c }$ 因为我们假设x $\cap { \mathcal { V } } = \emptyset ,$ 在图11.2.3中连接a和6的线段需要包含一部分既不在x也不在y中。因此线段也不在χ∪y中，因此证明了凸集的并集不一定是凸的，即非凸（nonconvex）的。 通常，深度学习中的问题是在凸集上定义的。

$ 它们的交集 $\cap _ { i } \mathcal { X } _ { i }$ 是凸的。但是反向是不正确的，考虑两个不相交的集合 $\chi \cap \mathcal { y } = \emptyset$ ，取 $a \in$ X和b $\in \mathcal { V } \mathrm { c }$ 因为我们假设x $\cap { \mathcal { V } } = \emptyset ,$ 在图11.2.3中连接a和6的线段需要包含一部分既不在x也不在y中。因此线段也不在χ∪y中，因此证明了凸集的并集不一定是凸的，即非凸（nonconvex）的。

通常，深度学习中的问题是在凸集上定义的。例如， $\mathbb { R } ^ { d } :$ 即实数的d-维向量的集合是凸集（毕竟Rd中任意两点之间的线存在Rd）中 $^ { \mathfrak { I } } \circ$ 在某些情况下，我们使用有界长度的变量，例如球的半径定义为 $\{ \mathbf { x }

图11.2.2: 两个凸集的交集是凸的。

我们可以毫不费力地进一步得到这样的结果：给定凸集 $\mathcal { X } _ { i } ,$ 它们的交集 $\cap _ { i } \mathcal { X } _ { i }$ 是凸的。但是反向是不正确的，考虑两个不相交的集合 $\chi \cap \mathcal { y } = \emptyset$ ，取 $a \in$ X和b $\in \mathcal { V } \mathrm { c }$ 因为我们假设x $\cap { \mathcal { V } } = \emptyset ,$ 在图11.2.3中连接a和6的线段需要包含一部分既不在x也不在y中。因此线段也不在χ∪y中，因此证明了凸集的并集不一定是凸的，即非凸（nonconvex）的。

图11.2.3:两个凸集的并集不一定是凸的。

通常，深度学习中的问题是在凸集上定义的。

图11.2.3:两个凸集的并集不一定是凸的。

通常，深度学习中的问题是在凸集上定义的。例如， $\mathbb { R } ^ { d } :$ 即实数的d-维向量的集合是凸集（毕竟Rd中任意两点之间的线存在Rd）中 $^ { \mathfrak { I } } \circ$ 在某些情况下，我们使用有界长度的变量，例如球的半径定义为 $\{ \mathbf { x } | \mathbf { x } \in \mathbb { R } ^ { d } \operatorname { H } \| \mathbf { x } \| \leq r \}$ o

凸函数

现在我们有了凸集，我们可以引入凸函数(convexfunction) $f _ { \circ }$ 给定一个凸集x，如果对于所有 $\cdot _ { x } , x ^ { \prime } \in$ χ和所有 $\lambda \in [ 0 ,

x ^ { \prime } \in$ χ和所有 $\lambda \in [ 0 , 1 ]$ ，函数 $f : \mathcal { X } $ R是凸的，我们可以得到

$$
\lambda f ( x ) + ( 1 - \lambda ) f ( x ^ { \prime } ) \geq f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } ) .\tag{11.2.2}
$$

为了说明这一点，让我们绘制一些函数并检查哪些函数满足要求。下面我们定义一些函数，包括凸函数和非凸函数。



(continues on next page)

---

## 第 453 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
E _ { Y \sim P ( Y ) } [ - \log P ( X \mid Y ) ] \geq - \log P ( X ) ,\tag{11.2.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: _display() _, axes = d21.plt.subplots(1, 3, figsize=(9, 3)) for ax, func in zip(axes, [f, g, h]): d21.plot([x, segment], [func(x), func(segment)], axes=ax) ``` 不出所料，余弦函数为非凸的，而抛物线函数和指数函数为凸的。请注意，为使该条件有意义，χ是 $\boxed { \begin{array} { r l } \end{array} }$ 集的要求是必要的。否则可能无法很好地界定 $f ( \lambda x + ( 1 - \lambda ) x ^ { \prime

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: ge(-2, 2, 0.01), torch.tensor([-1.5, 1]) (continues on next page) ```python d21.use_svg_display() _, axes = d21.plt.subplots(1, 3, figsize=(9, 3)) for ax, func in zip(axes, [f, g, h]): d21.plot([x, segment], [func(x), func(segment)], axes=ax) ``` 不出所料，余弦函数为非凸的，而抛物线函数和指数函数为凸的。请注意，为使该条件有意义，χ是 $\boxed { \begin{array} {

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 不出所料，余弦函数为非凸的，而抛物线函数和指数函数为凸的。请注意，为使该条件有意义，χ是 $\boxed { \begin{array} { r l } \end{array} }$ 集的要求是必要的。否则可能无法很好地界定 $f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } )$ 的结果。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sum _ { i } \alpha _ { i } f ( x _ { i } ) \geq f \left( \sum _ { i } \alpha _ { i } x _ { i } \right) { \mathrm { ~ a n d ~ } } E _ { X } [ f ( X ) ] \geq f \left( E _ { X } [ X ] \right) ,\tag{11.2.3}
$$

[图像描述] part03_8a9d49f3c05f352acd6663f271126bfd8364985c6fbc70e2cfd2017cb5e43b7b.jpg

A two-dimensional Cartesian plot with no title, axis labels, legend, or visible text beyond tick labels. The y-axis shows −1.0, −0.5, 0.0, 0.5, and 1.0; the x-axis shows −2, 0, and 2. A solid blue curve is a cosine-like wave with amplitude 1 and period 2: it peaks at about (−2, 1), falls to a trough near (−1, −1), peaks at (0, 1), falls to a trough near (1, −1), and peaks again at (2, 1). A dashed magenta straight segment runs from approximately (−1.5, 0), a zero crossing of the curve, down to (1, −1), the curve’s minimum. This likely illustrates a chord/secant line or average rate of change between two points on the function.

[图像描述] part03_9767b75350e70a0b4ab29a26c14d096d0481c3ee64d262a95b2426350c59869c.jpg

A mathematical plot with a blue upward-opening parabola whose vertex is at (0, 0) and whose endpoints reach about (−2, 2) and (2, 2), consistent with y = x²/2. A dashed magenta/purple secant line connects two points on the curve: approximately (−1.5, 1.1) on the left and (1, 0.5) on the right, lying above the curve between them. The graph has a black border and gray grid. Visible axis labels/ticks: x-axis “−2”, “0”, “2”; y-axis “0.0”, “0.5”, “1.0”, “1.5”, “2.0”. No title or legend. Educational meaning: illustrates a secant/chord on a convex parabola, often used in calculus or convexity discussions.

[图像描述] part03_d0b7a9daaa7047e125dbb0da57085b4b20ee85fa6696cacec43b94c94505fd9a.jpg

The image is a 2D line graph with a grid and no title, legend, or axis labels. The horizontal axis shows ticks at **−2, 0, 2**; the vertical axis shows ticks at **0.5, 1.0, 1.5, 2.0, 2.5**. A solid blue curve rises nonlinearly from left to right, appearing convex/exponential-like. A dashed magenta line intersects the curve at two points, one on the left and one near the right, forming a secant/chord across the curve. This visually illustrates a secant line and likely the average rate of change between two points on a nonlinear function. There is no visible mathematical equation or text beyond the numeric tick labels.

不出所料，余弦函数为非凸的，而抛物线函数和指数函数为凸的。请注意，为使该条件有意义，χ是 $\boxed { \begin{array} { r l } \end{array} }$ 集的要求是必要的。否则可能无法很好地界定 $f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } )$ 的结果。

詹森不等式

给定一个凸函数 $\left[ f , \right.$ 最有用的数学工具之一就是詹森不等式（Jensen’sinequality）。它是凸性定义的一种推广：

$$
\sum _ { i } \alpha _ { i } f ( x _ { i } ) \geq f \left( \sum _ { i } \alpha _ { i } x _ { i } \right) { \mathrm { ~ a n d ~ } } E _ { X } [ f ( X ) ] \geq f \left( E _ { X } [ X ] \right) ,\tag{11.2.

\tag{11.2.3}
$$

其中 $\alpha _ { i }$ 是满足 $\textstyle \sum _ { i } \alpha _ { i } = 1$ 的非负实数，X是随机变量。换句话说，凸函数的期望不小于期望的凸函数，其中后者通常是一个更简单的表达 $\mathtt { P } _ { \mathtt { c } \mathtt { c } }$ 为了证明第一个不等式，我们多次将凸性的定义应用于一次求和中的一项。詹森不等式的一个常见应用：用一个较简单的表达式约束一个较复杂的表达式。例如，它可以应用于部分观察到的随机变量的对数似然。具体地说，由于 $\begin{array} { r } { \int P ( Y ) P ( X \mid Y ) d Y = P ( X ) } \end{array}$ ，所以

$$
E _ { Y \sim P ( Y ) } [ - \log P ( X \mid Y ) ] \geq - \log P ( X ) ,

\tag{11.2.4}
$$

这里，Y是典型的未观察到的随机变量， $P ( Y )$ 是它可能如何分布的最佳猜测， $P ( X )$ 是将Y积分后的分布。例如，在聚类中Y可能是簇标签，而在应用簇标签时， $P ( X \mid Y )$ 是生成模型。

---

## 第 454 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { f ( \lambda x ^ { * } + ( 1 - \lambda ) x ^ { \prime } ) \leq \lambda f ( x ^ { * } ) + ( 1 - \lambda ) f ( x ^ { \prime } ) } \\
 & { \qquad < \lambda f ( x ^ { * } ) + ( 1 - \lambda ) f ( x ^ { * } ) } \\
 & { \qquad = f ( x ^ { * } ) , } \end{array}\tag{11.2.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part03_b692622a66bec67bfcb5ab48cbe50359b8905713fdd16a70cc0f783f45f0961e.jpg

A 2D Cartesian graph labeled “x” on the horizontal axis and “f(x)” on the vertical axis, with gridlines and ticks at x = −2, −1, 0, 1, 2 and f(x) = 0, 2, 4, 6, 8. A solid blue U-shaped convex curve has its minimum at (1, 0), passes through (0, 1), (−1, 4), (2, 1), and rises to about (−2, 9). A dashed magenta straight line runs from the upper left to the curve’s minimum at (1, 0), lying above the curve for x < 1; it is not horizontal at the vertex, so it is not the tangent there. The figure illustrates a convex function and a straight line intersecting at its minimum, likely for discussing secants, tangents, or linear approximations.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 凸函数的局部极小值同时也是全局极小值这一性质是很方便的。这意味着如果我们最小化函数，我们就不会“卡住”。但是请注意，这并不意味着不能有多个全局最小值，或者可能不存在一个全局最小值。例如，函数 $f ( x ) = \mathrm { m a x } ( | x | - 1 , 0 ) \not  \pm [ - 1 , 1$ 区间上都是最小值。相反，函数 $f ( x ) = \exp ( x )$ 在R上没有取得最小值。对于 $\dot { \cdot } x  - \infty ,$ ，它趋近于0，但是没有 $f ( x ) = 0 \sharp \sharp x _ { \mathfrak { c } }$

11.2.2 性质

下面我们来看一下凸函数一些有趣的性质。

局部极小值是全局极小值

首先凸函数的局部极小值也是全局极小值。下面我们用反证法给出证明。

假设 $x ^ { * } \in \mathcal { X }$ 是一个局部最小值,则存在一个很小的正值 ${ \dot { \mathbf { \theta } } } _ { \cdot p , }$ 使得当 $\boldsymbol { \mathscr { x } } \in \mathcal { X }$ 满足 $) < | x - x ^ { * } | \leq p !$ 时,有 $f ( x ^ { * } ) < f ( x )$ 现在假设局部极小值 $x ^ { * }$ 不是f的全局极小值：存在 $x ^ { \prime } \in \mathcal { X }$ 使得 $f ( x ^ { \prime } ) < f ( x ^ { * } )$ 。则存在 $\lambda \in [ 0 ,

则存在 $\lambda \in [ 0 , 1 )$ ，比如 $\mid \lambda \ =$ $1 - { \frac { p } { | x ^ { * } - x ^ { \prime } | } }$ ，使得 $0 < | \lambda x ^ { * } + ( 1 - \lambda ) x ^ { \prime } - x ^ { * } | \leq p _ { \circ }$

然而，根据凸性的性质，有

$$
\begin{array} { r l } & { f ( \lambda x ^ { * } + ( 1 - \lambda ) x ^ { \prime } ) \leq \lambda f ( x ^ { * } ) + ( 1 - \lambda ) f ( x ^ { \prime } ) } \\
 & { \qquad < \lambda f ( x ^ { * } ) + ( 1 - \lambda ) f ( x ^ { * } ) } \\
 & { \qquad = f ( x ^ { * } ) , } \end{array}\tag{11.2.5}
$$

这与 $x ^ { * }$ 是局部最小值相矛盾。

} \end{array}\tag{11.2.5}
$$

这与 $x ^ { * }$ 是局部最小值相矛盾。因此，不存在x′∈χ满足 $f ( x ^ { \prime } ) < f ( x ^ { * } ) _ { \mathfrak { c } }$ 。综上所述，局部最小值x\*也是全局最小值。

例如，对于凸函数 $f ( x ) = ( x - 1 ) ^ { 2 }$ ，有一个局部最小值 $x = 1$ ，它也是全局最小值。

凸函数的局部极小值同时也是全局极小值这一性质是很方便的。这意味着如果我们最小化函数，我们就不会“卡住”。但是请注意，这并不意味着不能有多个全局最小值，或者可能不存在一个全局最小值。例如，函数 $f ( x ) = \mathrm { m a x } ( | x | - 1 , 0 ) \not  \pm [ - 1 , 1$ 区间上都是最小值。相反，函数 $f ( x ) = \exp ( x )$ 在R上没有取得最小值。对于 $\dot { \cdot } x  - \infty ,$ ，它趋近于0，但是没有 $f ( x ) = 0 \sharp \sharp x _ { \mathfrak { c } }$

---

## 第 455 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\lambda f ( b ) + ( 1 - \lambda ) f ( a ) \geq f ( ( 1 - \lambda ) a + \lambda b ) ,\tag{11.2.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
S _ { b } : = \{ x | x \in \mathcal { X } \mathrm { a n d } f ( x ) \leq b \}\tag{11.2.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } ) \leq \lambda f ( x ) + ( 1 - \lambda ) f ( x ^ { \prime } ) \leq b .\tag{11.2.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \frac { x - a } { b - a } } f ( b ) + { \frac { b - x } { b - a } } f ( a ) \geq f ( x ) .\tag{11.2.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\frac 1 2 f ( x + \epsilon ) + \frac 1 2 f ( x - \epsilon ) \geq f \left( \frac { x + \epsilon } { 2 } + \frac { x - \epsilon } { 2 } \right) = f ( x ) .\tag{11.2.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ^ { \prime \prime } ( x ) = \operatorname* { l i m } _ { \epsilon \to 0 } { \frac { f ( x + \epsilon ) + f ( x - \epsilon ) - 2 f ( x ) } { \epsilon ^ { 2 } } } \geq 0 .\tag{11.2.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
g ( z ) \stackrel { \mathrm { d e f } } { = } f ( z \mathbf { x } + ( 1 - z ) \mathbf { y } ) \mathrm { w h e r e } z \in [ 0 , 1 ]\tag{11.2.13}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ^ { \prime } ( \alpha ) = { \frac { f ( x ) - f ( a ) } { x - a } } { \mathrm { ~ H ~ } } f ^ { \prime } ( \beta ) = { \frac { f ( b ) - f ( x ) } { b - x } } .\tag{11.2.10}
$$

凸函数的下水平集是凸的

我们可以方便地通过凸函数的下水平集（belowsets）定义凸集。具体来说，给定一个定义在凸集χ上的凸函数f，其任意一个下水平集

$$
S _ { b } : = \{ x | x \in \mathcal { X } \mathrm { a n d } f ( x ) \leq b \}\tag{11.2.6}
$$

是凸的。

让我们快速证明一 $\mathsf { F } _ { \circ }$ 对于任何 $x , x ^ { \prime } \in S _ { b }$ ，我们需要证明：当 $\lambda \in [ 0 , 1 ]$ 时， $\lambda x + ( 1 - \lambda ) x ^ { \prime } \in S _ { b \circ }$ 因为 $f ( x ) \leq$ b且 $f ( x ^ { \prime } ) \leq b$ ，所以

$$
f ( \lambda x + ( 1 - \lambda ) x ^ { \prime } ) \leq \lambda f ( x ) + ( 1 - \lambda ) f ( x ^ { \prime } ) \leq b .

\tag{11.2.7}
$$

凸性和二阶导数

当一个函数的二阶导数 $f : \mathbb { R } ^ { n } $ R存在时，我们很容易检查这个函数的凸性。我们需要做的就是检查 $7 ^ { 2 } f \succeq 0$ 即对于所有 $\mathbf { \dot { x } } \in \mathbb { R } ^ { n } , \mathbf { x } ^ { \top } \mathbf { H } \mathbf { x } \geq 0$ .例如，函数 $\begin{array} { r } { f ( \mathbf { x } ) = \frac { 1 } { 2 } \| \mathbf { x } \| ^ { 2 } } \end{array}$ 是凸的，因为 $\nabla ^ { 2 } f = \mathbf { 1 }$ ，即其导数是单位矩阵。

更正式地讲，f为凸函数，当且仅当任意二次可微一维函数 $f : \mathbb { R } ^ { n } $ R是凸的。

更正式地讲，f为凸函数，当且仅当任意二次可微一维函数 $f : \mathbb { R } ^ { n } $ R是凸的。对于任意二次可微多维函数 $f : \mathbb { R } ^ { n } $ R，它是凸的当且仅当它的 ${ \mathrm { H e s s i a n } } \nabla ^ { 2 } f \succeq 0 .$

首先，我们来证明一下一维情况。为了证明凸函数的 $f ^ { \prime \prime } ( x ) \geq 0 _ { }$ ，我们使用：

$$
\frac 1 2 f ( x + \epsilon ) + \frac 1 2 f ( x - \epsilon ) \geq f \left( \frac { x + \epsilon } { 2 } + \frac { x - \epsilon } { 2 } \right) = f ( x ) .\tag{11.2.

\tag{11.2.8}
$$

因为二阶导数是由有限差分的极限给出的，所以遵循

$$
f ^ { \prime \prime } ( x ) = \operatorname* { l i m } _ { \epsilon \to 0 } { \frac { f ( x + \epsilon ) + f ( x - \epsilon ) - 2 f ( x ) } { \epsilon ^ { 2 } } } \geq 0 .\tag{11.2.9}
$$

为了证明 $f ^ { \prime \prime } \geq$ 0可以推导f是凸的，我们使用这样一个事实： $f ^ { \prime \prime } \geq 0$ 意味着f′是一个单调的非递减函数。假设 $a < x <$ b是R中的三个点，其中， $x = ( 1 - \lambda ) a + \lambda b \mathbb { H } \lambda \in ( 0 , 1 )$ .根据中值定理，存在 $\alpha \in [ a , x ] , \ \beta \in [ x ,

1 )$ .根据中值定理，存在 $\alpha \in [ a , x ] , \ \beta \in [ x , b ]$ 使得

$$
f ^ { \prime } ( \alpha ) = { \frac { f ( x ) - f ( a ) } { x - a } } { \mathrm { ~ H ~ } } f ^ { \prime } ( \beta ) = { \frac { f ( b ) - f ( x ) } { b - x } } .\tag{11.2.10}
$$

通过单调性 $f ^ { \prime } ( \beta ) \geq f ^ { \prime } ( \alpha )$ ，因此

$$
{ \frac { x - a } { b - a } } f ( b ) + { \frac { b - x } { b - a } } f ( a ) \geq f ( x ) .\tag{11.2.11}
$$

由于 $x = ( 1 - \lambda ) a + \lambda b$ ，所以

$$
\lambda f ( b ) + ( 1 - \lambda ) f ( a ) \geq f ( ( 1 - \lambda ) a + \lambda b ) ,\tag{11.2.12}
$$

从而证明了凸性。

\tag{11.2.12}
$$

从而证明了凸性。

第二，我们需要一个引理证明多维情况： $f : \mathbb { R } ^ { n } $ R 是凸的当且仅当对于所有x $\mathbf { y } \in \mathbb { R } ^ { n }$

$$
g ( z ) \stackrel { \mathrm { d e f } } { = } f ( z \mathbf { x } + ( 1 - z ) \mathbf { y } ) \mathrm { w h e r e } z \in [ 0 , 1 ]\tag{11.2.13}
$$

11.2. 凸性

---

## 第 456 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { \underset { \mathbf { x } } { \mathrm { m i n i m i z e } } f ( \mathbf { x } ) } \\
 { \mathrm { s u b j e c t t o } c _ { i } ( \mathbf { x } ) \leq 0 \mathrm { f o r } \mathrm { a l l } i \in \{ 1 , \dots , N \} . } \end{array}\tag{11.2.16}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
L ( \mathbf { x } , \alpha _ { 1 } , \ldots , \alpha _ { n } ) = f ( \mathbf { x } ) + \sum _ { i = 1 } ^ { n } \alpha _ { i } c _ { i } ( \mathbf { x } ) { \mathrm { ~ w h e r e ~ } } \alpha _ { i } \geq 0 .\tag{11.2.17}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { ~ f ( \lambda \mathbf { x } + ( 1 - \lambda ) \mathbf { y } ) } \\
 & { = g ( \lambda \cdot 1 + ( 1 - \lambda ) \cdot 0 ) } \\
 & { \leq \lambda g ( 1 ) + ( 1 - \lambda ) g ( 0 ) } \\
 & { = \lambda f ( \mathbf { x } ) + ( 1 - \lambda ) f ( \mathbf { y } ) . } \end{array}\tag{11.2.15}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad g ( \lambda a + ( 1 - \lambda ) b ) } \\ & { = f \left( ( \lambda a + ( 1 - \lambda ) b ) \mathbf { x } + \left( 1 - \lambda a - ( 1 - \lambda ) b \right) \mathbf { y } \right) } \\ & { = f \left( \lambda \left( a \mathbf { x } + ( 1 - a ) \mathbf { y } \right) + \left( 1 - \lambda \right) \left( b \mathbf { x } + ( 1 - b ) \mathbf { y } \right) \right) } \\ & { \leq \lambda f \left( a \mathbf { x } + ( 1 - a ) \mathbf { y } \right) + ( 1 - \lambda ) f \left( b

是凸的。

为了证明f的凸性意味着 $\dot { \bar { \cdot } } g \dot { \bar { . } }$ 是凸的，我们可以证明，对于所有的 $a \boxtimes b \boxtimes \lambda \in [ 0 \boxtimes 1 ]$ (这样有0 $\leq \lambda a + ( 1 - \lambda ) b \leq 1 )$

$$
\begin{array} { r l } & { \quad g ( \lambda a + ( 1 - \lambda ) b ) } \\
 & { = f \left( ( \lambda a + ( 1 - \lambda ) b ) \mathbf { x } + \left( 1 - \lambda a - ( 1 - \lambda ) b \right) \mathbf { y } \right) } \\
 & { = f \left( \lambda \left( a \mathbf { x } + ( 1 - a ) \mathbf { y } \right) + \left( 1 - \lambda \right) \left( b \mathbf { x } + ( 1 - b ) \mathbf { y } \right) \right) } \\
 & { \leq \lambda f \left( a \mathbf { x } + ( 1 - a )

{ x } + ( 1 - b ) \mathbf { y } \right) \right) } \\
 & { \leq \lambda f \left( a \mathbf { x } + ( 1 - a ) \mathbf { y } \right) + ( 1 - \lambda ) f \left( b \mathbf { x } + ( 1 - b ) \mathbf { y } \right) } \\
 & { = \lambda g ( a ) + ( 1 - \lambda ) g ( b ) . } \end{array}\tag{11.2.14}
$$

为了证明这一点，我们可以证明对[01]中所有的λ：

$$
\begin{array} { r l } & { ~ f ( \lambda \mathbf { x } + ( 1 - \lambda ) \mathbf { y } ) } \\
 & { = g ( \lambda \cdot 1 + ( 1 - \lambda ) \cdot 0 ) } \\
 & { \leq \lambda g ( 1 ) + ( 1 - \lambda ) g ( 0 ) } \\
 & { = \lambda f ( \mathbf { x } ) + ( 1 - \lambda ) f ( \mathbf { y } ) . } \end{array}\tag{11.2.

\end{array}\tag{11.2.15}
$$

最后，利用上面的引理和一维情况的结果，我们可以证明多维情况：多维函数 $f : \mathbb { R } ^ { n } $ R是凸函数，当且仅当 $g ( z ) \ { \stackrel { \mathrm { d e f } } { = } } \  f ( z \mathbf { x } + ( 1 - z ) \mathbf { y } )$ 是凸的，这里 $\downarrow z \in [ 0 , 1 ]$ $\mathbf { x } , \mathbf { y } \in \mathbb { R } ^ { n _ { \mathrm { c } } }$ 根据一维情况，此条成立的条件为，当且仅当对于所有 $\mathbf { x } , \mathbf { y } \in \mathbb { R } ^ { n } ,

\mathbf { y } \in \mathbb { R } ^ { n } , ~ g ^ { \prime \prime } = ( \mathbf { x } - \mathbf { y } ) ^ { \top } \mathbf { H } ( \mathbf { x } - \mathbf { y } ) \geq 0 ~ ( \mathbf { H } ~ { \stackrel { \mathrm { d e f } } { = } } ~ \nabla ^ { 2 } f )$ 。这相当于根据半正定矩阵的定义 ${ \bf H } \succeq 0 _ { \tt c }$

11.2.3 约束

凸优化的一个很好的特性是能够让我们有效地处理约束(constraints)。

2.3 约束

凸优化的一个很好的特性是能够让我们有效地处理约束(constraints)。即它使我们能够解决以下形式的约束优化（constrained optimization）问题：

$$
\begin{array} { l } { \underset { \mathbf { x } } { \mathrm { m i n i m i z e } } f ( \mathbf { x } ) } \\
 { \mathrm { s u b j e c t t o } c _ { i } ( \mathbf { x } ) \leq 0 \mathrm { f o r } \mathrm { a l l } i \in \{ 1 , \dots , N \} . } \end{array}\tag{11.2.16}
$$

这里f是目标函数， $c _ { i }$ 是约束函数。例如第一个约束 $c _ { 1 } ( \mathbf { x } ) = \| \mathbf { x } \| _ { 2 } - 1$ ，则参数x被限制为单位球。

例如第一个约束 $c _ { 1 } ( \mathbf { x } ) = \| \mathbf { x } \| _ { 2 } - 1$ ，则参数x被限制为单位球。如果第二个约束 $c _ { 2 } ( \mathbf { x } ) = \mathbf { v } ^ { \top } \mathbf { x } + b$ ，那么这对应于半空间上所有的 $\scriptstyle \left| \mathbf { x } _ { \circ } \right.$ 同时满足这两个约束等于选择一个球的切片作为约束集。

拉格朗日函数

通常，求解一个有约束的优化问题是困难的，解决这个问题的一种方法来自物理中相当简单的直觉。想象一个球在一个盒子里，球会滚到最低的地方，重力将与盒子两侧对球施加的力平衡。

想象一个球在一个盒子里，球会滚到最低的地方，重力将与盒子两侧对球施加的力平衡。简而言之，目标函数（即重力）的梯度将被约束函数的梯度所抵消（由于墙壁的“推回”作用，需要保持在盒子内）。请注意，任何不起作用的约束（即球不接触壁）都将无法对球施加任何力。

这里我们简略拉格朗日函数L的推导，上述推理可以通过以下鞍点优化问题来表示：

$$
L ( \mathbf { x } , \alpha _ { 1 } , \ldots , \alpha _ { n } ) = f ( \mathbf { x } ) + \sum _ { i = 1 } ^ { n } \alpha _ { i } c _ { i } ( \mathbf { x } ) { \mathrm { ~ w h e r e ~ } } \alpha _ { i } \geq 0 .\tag{11.2.17}
$$

---

## 第 457 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\operatorname { P r o j } _ { \mathcal { X } } ( \mathbf { x } ) = \underset { \mathbf { x } ^ { \prime } \in \mathcal { X } } { \operatorname { a r g m i n } } \left\| \mathbf { x } - \mathbf { x } ^ { \prime } \right\| .\tag{11.2.19}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g }  \mathbf { g } \cdot \operatorname* { m i n } ( 1 , \theta / \| \mathbf { g } \| ) ,\tag{11.2.18}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图11.2.4: Convex Projections.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: 图11.2.4: Convex Projections.
Context: 它是χ中离X最近的点。 投影的数学定义听起来可能有点抽象，为了解释得更清楚一些，请看图11.2.4。图中有两个凸集，一个圆和一个菱形。两个集合内的点（黄色）在投影期间保持不变。两个集合（黑色）之外的点投影到集合中接近原始点（黑色）的点（红色）。虽然对 $L _ { 2 }$ 的球面来说，方向保持不变，但一般情况下不需要这样。

这里的变量 $\alpha _ { i } \ ( i = 1 , \ldots , n )$ 是所谓的拉格朗日乘数（Lagrange multipliers)，它确保约束被正确地执行。选择它们的大小足以确保所有i的 $| c _ { i } ( \mathbf { x } ) \leq 0 _ { \circ }$ 例如，对于 $c _ { i } ( \mathbf { x } ) < 0 ^ { \prime }$ 中任意x，我们最终会选择 ${ \bf \dot { \alpha } } \alpha _ { i } = 0 _ { \circ }$ 此外，这是一个鞍点（saddlepoint）优化问题。在这个问题中，我们想要使L相对于 $\dot { \mathbf { \alpha } } _ { \alpha _ { i } }$ 最大化(maximize)，同时使它相对于x最小化(minimize)。有大量的文献解释如何得出函数 $L ( \mathbf { x } , \alpha _ { 1 } , \ldots , \alpha _ { n } )$ 。

有大量的文献解释如何得出函数 $L ( \mathbf { x } , \alpha _ { 1 } , \ldots , \alpha _ { n } )$ 。我们这里只需要知道L的鞍点是原始约束优化问题的最优解就足够 $\overrightarrow { \Gamma }$

惩罚

一种至少近似地满足约束优化问题的方法是采用拉格朗日函数 $L _ { \circ }$ 除了满足 $c _ { i } ( { \bf x } ) ~ \leq ~ 0 .$ 之外，我们只需将 $\alpha _ { i } c _ { i } ( { \bf x } )$ 添加到目标函数 $f ( x )$ 。这样可以确保不会严重违反约束。

事实上，我们一直在使用这个技巧。比如权重衰减4.5节，在目标函数中加入 $\frac { \lambda } { 2 } | \mathbf { w } | ^ { 2 }$ ，以确保w不会增长太大。

5节，在目标函数中加入 $\frac { \lambda } { 2 } | \mathbf { w } | ^ { 2 }$ ，以确保w不会增长太大。使用约束优化的观点，我们可以看到，对于若干半径r，这将确保 $| \mathbf { w } | ^ { 2 } - r ^ { 2 } \leq 0 \llangle D$ 。通过调整λ的值，我们可以改变w的大小。

通常，添加惩罚是确保近似满足约束的一种好方法。在实践中，这被证明比精确的满意度更可靠。此外，对于非凸问题，许多使精确方法在凸情况下的性质（例如，可求最优解）不再成立。

投影

满足约束条件的另一种策略是投影(projections)。同样，我们之前也遇到过，例如在8.

投影

满足约束条件的另一种策略是投影(projections)。同样，我们之前也遇到过，例如在8.5节中处理梯度截断时，我们通过

$$
\mathbf { g }  \mathbf { g } \cdot \operatorname* { m i n } ( 1 , \theta / \| \mathbf { g } \| ) ,\tag{11.2.18}
$$

确保梯度的长度以θ为界限。

这就是g在半径为θ的球上的投影(projection)。更泛化地说，在凸集χ上的投影被定义为

$$
\operatorname { P r o j } _ { \mathcal { X } } ( \mathbf { x } ) = \underset { \mathbf { x } ^ { \prime } \in \mathcal { X } } { \operatorname { a r g m i n } } \left\| \mathbf { x } - \mathbf { x } ^ { \prime } \right\| .\tag{11.2.19}
$$

它是χ中离X最近的点。

图11.2.4: Convex Projections.

\tag{11.2.19}
$$

它是χ中离X最近的点。

图11.2.4: Convex Projections.

投影的数学定义听起来可能有点抽象，为了解释得更清楚一些，请看图11.2.4。图中有两个凸集，一个圆和一个菱形。两个集合内的点（黄色）在投影期间保持不变。两个集合（黑色）之外的点投影到集合中接近原始点（黑色）的点（红色）。虽然对 $L _ { 2 }$ 的球面来说，方向保持不变，但一般情况下不需要这样。

---

## 第 458 页

凸投影的一个用途是计算稀疏权重向量。在本例中，我们将权重向量投影到一个 $L _ { 1 }$ 的球上，这是图11.2.4中菱形例子的一个广义版本。

小结

在深度学习的背景下，凸函数的主要目的是帮助我们详细了解优化算法。我们由此得出梯度下降法和随机梯度下降法是如何相应推导出来的。

• 凸集的交点是凸的，并集不是。

·根据詹森不等式，“一个多变量凸函数的总期望值”大于或等于“用每个变量的期望值计算这个函数的总值“。

· 一个二次可微函数是凸函数，当且仅当其Hessian（二阶导数矩阵）是半正定的。

·凸约束可以通过拉格朗日函数来添加。在实践中，只需在目标函数中加上一个惩罚就可以了。

·凸约束可以通过拉格朗日函数来添加。在实践中，只需在目标函数中加上一个惩罚就可以了。

· 投影映射到凸集中最接近原始点的点。

练习

1. 假设我们想要通过绘制集合内点之间的所有直线并检查这些直线是否包含来验证集合的凸性。i.证明只检查边界上的点是充分的。ii.证明只检查集合的顶点是充分的。

2. 用 $p \textmd { - }$ 范数表示半径为r的球，证明 $B _ { p } [ r ] : = \{ \mathbf { x } | \mathbf { x } \in \mathbb { R } ^ { d } \mathrm { { a n d } } \| \mathbf { x } \| _ { p } \leq r \}$ $\boldsymbol { B _ { p } } [ \boldsymbol { r } ]$ 对于所有 $\dot { \boldsymbol { p } } \geq 1$ 是凸的。

3.

已知凸函数 $f \mathcal { \bar { \sf { F } } } \mathbb { \mathbb { I } } g$ 表明 $\operatorname { m a x } ( f , g )$ 也是凸函数。证明 $| \mathrm { m i n } ( f , g )$ 是非凸的。

4. 证明Softmax函数的规范化是凸的，即 $f ( x ) = \textstyle \log { \sum _ { i } \exp ( x _ { i } ) }$ 的凸性。

5. 证明线性子空间 $\mathcal { X } = \{ { \bf x } | \mathbf { W } { \bf x } = { \bf b } \}$ 是凸集。

6. 证明在线性子空间 $\mathbb { I } \mathbf { b } = \mathbf { 0 }$ 的情况下，对于矩阵M的投影 $\mathrm { P r o j } \mathcal { X }$ 可以写成MX。

7.

证明对于凸二次可微函数f，对于 $\xi \in [ 0 , \epsilon ]$ ，我们可以写成 $\begin{array} { r } { f ( x + \epsilon ) = f ( x ) + \epsilon f ^ { \prime } ( x ) + \frac { 1 } { 2 } \epsilon ^ { 2 } f ^ { \prime \prime } ( x + \xi ) _ { \mathcal { C } } } \end{array}$

8.

给定一个凸集χ和两个向量x和y证明了投影不会增加距离，即 $\| \mathbf { x } - \mathbf { y } \| \geq \| \mathrm { P r o j } _ { \mathcal { X } } ( \mathbf { x } ) - \mathrm { P r o j } _ { \mathcal { X } } ( \mathbf { y } ) \| ,$ Discussions127

11.3 梯度下降

尽管梯度下降（gradient descent）很少直接用于深度学习，但了解它是理解下一节随机梯度下降算法的关键。例如，由于学习率过大，优化问题可能会发散，这种现象早已在梯度下降中出现。同样地，预处理(preconditioning）是梯度下降中的一种常用技术，还被沿用到更高级的算法中。让我们从简单的一维梯度下降开始。

127 https://discuss.d21.ai/t/3815

---

## 第 459 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x + \epsilon ) = f ( x ) + \epsilon f ^ { \prime } ( x ) + \mathcal { O } ( \epsilon ^ { 2 } ) .\tag{11.3.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
x  x - \eta f ^ { \prime } ( x )\tag{11.3.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x - \eta f ^ { \prime } ( x ) ) = f ( x ) - \eta f ^ { \prime 2 } ( x ) + \mathcal { O } ( \eta ^ { 2 } f ^ { \prime 2 } ( x ) ) .\tag{11.3.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( x - \eta f ^ { \prime } ( x ) ) \lessapprox f ( x ) .\tag{11.3.3}
$$

11.3.1 一维梯度下降

为什么梯度下降算法可以优化目标函数？一维中的梯度下降给我们很好的启发。考虑一类连续可微实值函数 $f : \mathbb { R } \to \mathbb { R }$ ，利用泰勒展开，我们可以得到

$$
f ( x + \epsilon ) = f ( x ) + \epsilon f ^ { \prime } ( x ) + \mathcal { O } ( \epsilon ^ { 2 } ) .\tag{11.3.1}
$$

即在一阶近似中， $f ( x + \epsilon )$ 可通过x处的函数值 $f ( x )$ 和一阶导数 $f ^ { \prime } ( x )$ 得出。

我们可以假设在负梯度方向上移动的∈会减少 $f _ { \circ }$ 为了简单起见，我们选择固定步长 $\mathbf { \dot { \eta } } > 0$ ，然后取∈ ${ \bf \tau } = - \eta f ^ { \prime } ( x )$ 。将其代入泰勒展开式我们可以得到

$$
f ( x - \eta f ^ { \prime } ( x ) ) = f ( x ) - \eta f ^ { \prime 2 } ( x ) + \mathcal { O } ( \eta ^ { 2 } f ^ { \prime 2 } ( x ) ) .\tag{11.3.2}
$$

如果其导数 $f ^ { \prime } ( x ) \neq 0$ 没有消失，我们就能继续展开，这是因为 $\eta f ^ { \prime 2 } ( x ) > 0 _ { \mathsf { c } }$ 此外，我们总是可以令η小到足以使高阶项变得不相关。

因此，

$$
f ( x - \eta f ^ { \prime } ( x ) ) \lessapprox f ( x ) .\tag{11.3.3}
$$

这意味着，如果我们使用

$$
x  x - \eta f ^ { \prime } ( x )\tag{11.3.4}
$$

来迭 $\{ \mathrm { f } \} \mathrm { _ { \it { x } , } }$ 函数 $f ( x )$ 的值可能会下降。因此，在梯度下降中，我们首先选择初始值x和常数 $\mathbf { \dot { \eta } } > 0$ ，然后使用它们连续迭代x，直到停止条件达成。例如，当梯度 $\vert f ^ { \prime } ( x )$ 的幅度足够小或迭代次数达到某个值时。

下面我们来展示如何实现梯度下降。

下面我们来展示如何实现梯度下降。为了简单起见，我们选用目标函数 $f ( x ) = x ^ { 2 } \circ$ 尽管我们知道 ${ \dot { x } } = 0 \mathbb { H } \mathbb { f } f ( x )$ 能取得最小值，但我们仍然使用这个简单的函数来观察x的变化。





接下来，我们使用x=10作为初始值，并假设 ${ \mathrm { { \bar { \eta } } } } = 0 . 2 { \mathrm { { c } } }$ 使用梯度下降法迭代x共10次，我们可以看到，x的值最终将接近最优解。



(continues on next page)

---

## 第 460 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 学习率

[图像描述] part03_7cd0558ee32989b10f3b96f436349be90383ce8f3a820f4671128079989f8d8a.jpg

The image is a Cartesian plot with an x-axis labeled “x” (ticks −10, −5, 0, 5, 10) and a y-axis labeled “f(x)” (ticks 0, 20, 40, 60, 80, 100). A blue U-shaped curve, consistent with a quadratic such as f(x)=x², has its minimum at (0,0) and reaches y=100 at x=−10 and x=10. Orange dots are plotted at discrete points along the right half of the curve (x≥0), including near the origin, around x=1–4, and at x=10; they are connected by orange line segments. The plot contrasts a continuous quadratic curve with a discrete sampling/piecewise-linear approximation. Only the axis labels and numeric tick labels are visible; there is no title or legend.

(continued from previous page)



对进行x优化的过程可以绘制如下。





学习率

学习率（1earningrate）决定目标函数能否收敛到局部最小值，以及何时收敛到最小值。学习率η可由算法设计者设置。请注意，如果我们使用的学习率太小，将导致x的更新非常缓慢，需要更多的迭代。例如，考虑同一优化问题中η=0.05的进度。如下所示，尽管经过了10个步骤，我们仍然离最优解很远。

---

## 第 461 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: epoch 10, x: 61.917364 局部最小值

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 相反，如果我们使用过高的学习率， $| \eta f ^ { \prime } ( x )$ 对于一阶泰勒展开式可能太大。也就是说，(11.3.1)中的 $\mathcal { O } ( \eta ^ { 2 } f ^ { \prime 2 } ( x ) )$ 可能变得显著了。在这种情况下，x的迭代不能保证降低f(x)的值。例如，当学习率为η=1.1时，x超出了最优解x = 0并逐渐发散。

[图像描述] part03_5fbb05ee41ee74e424362bc539c6fd23528031da4bc795080b1ebce0df2528d7.jpg

A line plot on a white background with a grid. The x-axis is labeled “x” with ticks at −50, −25, 0, 25, and 50. The y-axis is labeled “f(x)” with ticks at 0, 1000, 2000, 3000, and 4000.

A blue U-shaped curve represents a convex function, with its minimum near x = 0 and f(x) close to 0. Orange dots mark selected points on the curve, and orange line segments connect these points in a zigzag pattern, including long chords between distant points and shorter chords near the minimum. No title or legend is visible.

Technically, the figure illustrates a convex function and chords/secant segments between points on its graph; for a convex function, these segments lie above or on the curve.

[图像描述] part03_a9679186b47fbb737cf27a55caf83d63e4f689cc0f4e6b2300261484a3ac1f78.jpg

A rectangular coordinate plot shows a blue U-shaped parabola labeled **f(x)** on the vertical axis and **x** on the horizontal axis. The grid has x-axis ticks at **−10, −5, 0, 5, 10** and y-axis ticks at **0, 20, 40, 60, 80, 100**. The blue curve has its minimum at **(0, 0)** and rises symmetrically to about **100** at **x = ±10**, consistent with the quadratic function **f(x) = x²**. On the right branch, orange dots connected by an orange line sample the curve from about **x = 3** to **x = 10**, including the endpoint near **(10, 100)**. The image illustrates a convex quadratic function and discrete sampling along its positive-x branch; no explicit equation is printed.

相反，如果我们使用过高的学习率， $| \eta f ^ { \prime } ( x )$ 对于一阶泰勒展开式可能太大。也就是说，(11.3.1)中的 $\mathcal { O } ( \eta ^ { 2 } f ^ { \prime 2 } ( x ) )$ 可能变得显著了。在这种情况下，x的迭代不能保证降低f(x)的值。例如，当学习率为η=1.1时，x超出了最优解x = 0并逐渐发散。

show\_trace(gd(1.1, f\_grad), f)

epoch 10, x: 61.917364

局部最小值

为了演示非凸函数的梯度下降，考虑函数 $f ( x ) = x \cdot \cos ( c x )$ ，其中c为某常数。这个函数有无穷多个局部最小值。根据我们选择的学习率，我们最终可能只会得到许多解的一个。下面的例子说明了（不切实际的）高学习率如何导致较差的局部最小值。

c = torch.tensor(0.15 \* np.pi)

(continues on next page)

---

## 第 462 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { x }  \mathbf { x } - \eta \nabla f ( \mathbf { x } ) .\tag{11.3.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: epoch 10, x: -1.528166 11.3.2 多元梯度下降

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } + \epsilon ) = f ( \mathbf { x } ) + \epsilon ^ { \top } \nabla f ( \mathbf { x } ) + \mathcal { O } ( \| \epsilon \| ^ { 2 } ) .\tag{11.3.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\nabla f ( \mathbf { x } ) = \left[ \frac { \partial f ( \mathbf { x } ) } { \partial x _ { 1 } } , \frac { \partial f ( \mathbf { x } ) } { \partial x _ { 2 } } , \ldots , \frac { \partial f ( \mathbf { x } ) } { \partial x _ { d } } \right] ^ { \top } .\tag{11.3.5}
$$

[图像描述] part03_21f6e1d00e125c51963409cb54ac549a41808c9e3af7e7a694efeafde3efdb0b.jpg

A line plot with labeled axes: horizontal axis “x” with ticks −10, −5, 0, 5, 10; vertical axis “f(x)” with ticks −5, 0, 5. A blue smooth, oscillatory curve starts near (−10, 0), rises to a peak above 5 around x≈−7, dips slightly below 0 around x≈−2, rises near 0, then falls to a deep trough below −5 around x≈7 before returning to 0 near x=10. Orange markers appear near the small dip and at x≈1 and x=10; orange line segments connect/approximate some of these points. The image illustrates a nonlinear function f(x) with sampled or linearly interpolated orange points, useful for discussing interpolation, piecewise-linear approximation, or evaluating a curve at selected x-values. Visible text/OCR: “f(x)”, “x”, and tick labels −10, −5, 0, 5, 10, −5, 5.

(continued from previous page)

epoch 10, x: -1.528166



11.3.2 多元梯度下降

现在我们对单变量的情况有了更好的理解，让我们考虑一 $\mathbf { \mathbb { F } } \mathbf { x } = [ x _ { 1 } , x _ { 2 } , \ldots , x _ { d } ] ^ { \top }$ 的情况。即目标函数 $f : \mathbb { R } ^ { d } $ R将向量映射成标量。相应地，它的梯度也是多元的，它是一个由d个偏导数组成的向量：

$$
\nabla f ( \mathbf { x } ) = \left[ \frac { \partial f ( \mathbf { x } ) } { \partial x _ { 1 } } , \frac { \partial f ( \mathbf { x } ) } { \partial x _ { 2 } } , \ldots , \frac { \partial f ( \mathbf { x } ) } { \partial x _ { d } } \right] ^ { \top } .\tag{11.3.

\ldots , \frac { \partial f ( \mathbf { x } ) } { \partial x _ { d } } \right] ^ { \top } .\tag{11.3.5}
$$

梯度中的每个偏导数元素 $\partial f ( \mathbf { x } ) / \partial x _ { i }$ 代表了当输 $\lambda { _ { x _ { i } } }$ 时f在x处的变化率。和先前单变量的情况一样，我们可以对多变量函数使用相应的泰勒近似来思考。具体来说，

$$
f ( \mathbf { x } + \epsilon ) = f ( \mathbf { x } ) + \epsilon ^ { \top } \nabla f ( \mathbf { x } ) + \mathcal { O } ( \| \epsilon \| ^ { 2 } ) .\tag{11.3.6}
$$

换句话说，在∈的二阶项中，最陡下降的方向由负梯度 ${ \mathbf - } \nabla f ( \mathbf { x } )$ 得出。

选择合适的学习率 $\dot { \eta } > 0$ 来生成典型的梯度下降算法：

$$
\mathbf { x }  \mathbf { x } - \eta \nabla f ( \mathbf { x } ) .\tag{11.3.7}
$$

这个算法在实践中的表现如何呢？我们构造一个目标函数 $f ( \mathbf { x } ) = x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 }$ ，并有二维向量 $\mathbf { \tilde { x } } = [ x _ { 1 } , x _ { 2 } ] ^ { \top }$ 作为输入，标量作为输出。梯度由 $' f ( { \bf x } ) = [ 2 x _ { 1 } , 4 x _ { 2 } ] ^ { \top }$ 给出。我们将从初始位置 $\mathrm { [ - 5 , - 2 ] }$ 通过梯度下降观察x的轨迹。

我们将从初始位置 $\mathrm { [ - 5 , - 2 ] }$ 通过梯度下降观察x的轨迹。

我们还需要两个辅助函数：第一个是update函数，并将其应用于初始值20次；第二个函数会显示x的轨迹。

---

## 第 463 页

接下来，我们观察学习率η=0.1时优化变量x的轨迹。可以看到，经过20步之后，x的值接近其位于[0,0]的最小值。虽然进展相当顺利，但相当缓慢。

---

## 第 464 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 445 11.3.3 自适应方法

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } + \epsilon ) = f ( \mathbf { x } ) + \epsilon ^ { \top } \nabla f ( \mathbf { x } ) + \frac { 1 } { 2 } \epsilon ^ { \top } \nabla ^ { 2 } f ( \mathbf { x } ) \epsilon + \mathcal { O } ( \| \epsilon \| ^ { 3 } ) .\tag{11.3.8}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\nabla f ( \mathbf { x } ) + \mathbf { H } \epsilon = 0 { \mathrm { ~ a n d ~ h e n c e ~ } } \epsilon = - \mathbf { H } ^ { - 1 } \nabla f ( \mathbf { x } ) .\tag{11.3.9}
$$

[图像描述] part03_31827ceaea1875f666d5905534f3a7b7e84747eef794a3c2504d43f5ed3c074a.jpg

A 2D contour plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. Visible tick labels: x1 = **−4, −2, 0**; x2 = **−3, −2, −1, 0**. Blue nested contour curves represent level sets of an objective function. An orange path with circular markers starts near the lower-left, around (−5, −2), and moves upward/rightward through several points, becoming densely clustered near (0, 0). The image likely illustrates an iterative optimization trajectory—such as gradient descent—converging toward a central optimum, with orange dots marking successive iterates over the blue objective landscape.

11.3.3 自适应方法

正如我们在11.3.1节中所看到的，选择“恰到好处”的学习率η是很棘手的。如果我们把它选得太小，就没有什么进展；如果太大，得到的解就会振荡，甚至可能发散。如果我们可以自动确定η，或者完全不必选择学习率，会怎么样？除了考虑目标函数的值和梯度、还考虑它的曲率的二阶方法可以帮我们解决这个问题。虽然由于计算代价的原因，这些方法不能直接应用于深度学习，但它们为如何设计高级优化算法提供了有用的思维直觉，这些算法可以模拟下面概述的算法的许多理想特性。

牛顿法

回顾一些函数 $f : \mathbb { R } ^ { d } $ R的泰勒展开式，事实上我们可以把它写成

$$
f ( \mathbf { x } + \epsilon ) = f ( \mathbf { x } ) + \epsilon ^ { \top } \nabla f ( \mathbf { x } ) + \frac { 1 } { 2 } \epsilon ^ { \top } \nabla ^ { 2 } f ( \mathbf { x } ) \epsilon + \mathcal { O } ( \| \epsilon \| ^ { 3 } ) .\tag{11.3.8}
$$

为了避免繁琐的符号，我们将H ${ \stackrel { \mathrm { d e f } } { = } } \nabla ^ { 2 } f ( \mathbf { x } )$ 定义为f的Hessian，是d×d矩阵。当d的值很小且问题很简单时，H很容易计算。

当d的值很小且问题很简单时，H很容易计算。但是对于深度神经网络而言，考虑到H可能非常大， $O ( d ^ { 2 } )$ 个条目的存储代价会很高，此外通过反向传播进行计算可能雪上加霜。然而，我们姑且先忽略这些考量，看看会得到什么算法。

毕竟，f的最小值满足 $\nabla f = 0 _ { \circ }$ 遵循2.4节中的微积分规则，通过取∈对(11.3.8)的导数，再忽略不重要的高阶项，我们便得到

$$
\nabla f ( \mathbf { x } ) + \mathbf { H } \epsilon = 0 { \mathrm { ~ a n d ~ h e n c e ~ } } \epsilon = - \mathbf { H } ^ { - 1 } \nabla f ( \mathbf { x } ) .\tag{11.3.

\tag{11.3.9}
$$

也就是说，作为优化问题的一部分，我们需要将Hessian矩阵H求逆。

举一个简单的例子，对于 $\begin{array} { r } { f ( x ) = \frac { 1 } { 2 } x ^ { 2 } } \end{array}$ ，我们有 $\nabla f ( x )$ = x和H=1。因此，对于任何x，我们可以获得 $\epsilon = - x _ { \circ }$ 换言之，单单一步就足以完美地收敛，而无须任何调整。我们在这里比较幸运：泰勒展开式是确切的，因为 $\begin{array} { r } { f ( x + \epsilon ) = \frac { 1 } { 2 } x ^ { 2 } + \epsilon x + \frac { 1 } { 2 } \epsilon ^ { 2 } } \end{array}$

让我们看看其他问题。给定一个凸双曲余弦函数 $^ { \cdot } c ,

给定一个凸双曲余弦函数 $^ { \cdot } c ,$ 其中c为某些常数，我们可以看到经过几次迭代后，得到$\overline { { \boldsymbol { \int } } } \boldsymbol { x } = 0$ 处的全局最小值。

---

## 第 465 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 现在让我们考虑一个非凸函数，比如f(x) = xcos(cx)，c为某些常数。请注意在牛顿法中，我们最终将除以Hessian。这意味着如果二阶导数是负的，f的值可能会趋于增加。这是这个算法的致命缺陷！让我们看看实践中会发生什么。

[图像描述] part03_12237c747487329b03b14e8cf494c296bd4f812e59e77e2e21c62b1d24877d3a.jpg

A Cartesian plot with labeled axes “x” (horizontal) and “f(x)” (vertical) and a gray grid. Visible tick labels: x-axis −10, −5, 0, 5, 10; y-axis 0, 20, 40, 60. A solid blue convex curve descends steeply from near y≈75 at x=−10 to a minimum near (0,0), then rises steeply to near y≈75 at x=10. An orange polyline connects orange circular markers located along the right-hand portion of the blue curve and near the origin; it approximates the blue curve piecewise. The image has no title or legend. Educational/technical meaning: it illustrates a continuous nonlinear function f(x) compared with sampled points joined by straight-line segments, likely demonstrating piecewise-linear interpolation or a discrete approximation to a smooth curve.

现在让我们考虑一个非凸函数，比如f(x) = xcos(cx)，c为某些常数。请注意在牛顿法中，我们最终将除以Hessian。这意味着如果二阶导数是负的，f的值可能会趋于增加。这是这个算法的致命缺陷！让我们看看实践中会发生什么。



(continues on next page)

---

## 第 466 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 这发生了惊人的错误。我们怎样才能修正它？一种方法是用取Hessian的绝对值来修正，另一个策略是重新引入学习率。这似乎违背了初衷，但不完全是——拥有二阶信息可以使我们在曲率较大时保持谨慎，而在目标函数较平坦时则采用较大的学习率。让我们看看在学习率稍小的情况下它是如何生效的，比如η=0.5。如我们所见，我们有了一个相当高效的算法。

[图像描述] part03_1f06b73d0c03fef22a4249a59d3ca27af8dec429266e38d3ba280afea3a58c68.jpg

A line plot of a one-variable function labeled **f(x)** on the y-axis and **x** on the x-axis, with gridlines and ticks at x = −20, 0, 20 and f(x) = −20, −10, 0, 10, 20. The main subject is a blue oscillatory curve showing multiple peaks and troughs, consistent with a nonconvex function with several local minima and maxima. An orange trajectory of five circular markers connected by straight line segments is overlaid on the right/central portion, starting near a small negative value around x≈5, passing near f(x)≈0 around x≈9, then rising steeply toward high positive values near x≈25–27. No title or legend is visible. The image illustrates function behavior and an apparent optimization/search path or sampled trajectory on a nonconvex 1D landscape.

(continued from previous page)





这发生了惊人的错误。我们怎样才能修正它？一种方法是用取Hessian的绝对值来修正，另一个策略是重新引入学习率。这似乎违背了初衷，但不完全是——拥有二阶信息可以使我们在曲率较大时保持谨慎，而在目标函数较平坦时则采用较大的学习率。让我们看看在学习率稍小的情况下它是如何生效的，比如η=0.5。如我们所见，我们有了一个相当高效的算法。

show\_trace(newton(0.5), f)

epoch 10, x: tensor(7.2699)

---

## 第 467 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
0 = f ^ { \prime } ( x ^ { ( k ) } - e ^ { ( k ) } ) = f ^ { \prime } ( x ^ { ( k ) } ) - e ^ { ( k ) } f ^ { \prime \prime } ( x ^ { ( k ) } ) + { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) ,\tag{11.3.10}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
e ^ { ( k ) } - { \frac { f ^ { \prime } ( x ^ { ( k ) } ) } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } = { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } { \frac { f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } .\tag{11.3.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 收敛性分析

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { x }  \mathbf { x } - \eta \mathrm { d i a g } ( \mathbf { H } ) ^ { - 1 } \nabla f ( \mathbf { x } ) . } \end{array}\tag{11.3.14}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\left| e ^ { ( k + 1 ) } \right| = { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } { \frac { \left| f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) \right| } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } .\tag{11.3.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\left| e ^ { ( k + 1 ) } \right| \leq c ( e ^ { ( k ) } ) ^ { 2 } .\tag{11.3.13}
$$

[图像描述] part03_6ae9f6837ef3aa15b06e7380eea92ad2995ac809effcfaf0ad1eb242ab2c5459.jpg

A Cartesian line plot labeled **“x”** on the horizontal axis and **“f(x)”** on the vertical axis. The x-axis ticks are **−10, −5, 0, 5, 10**; the y-axis ticks are **−5, 0, 5**. Grid lines are visible.

A blue curve, representing f(x), oscillates over x = −10 to 10: it starts near (−10, 0), rises to a high peak near x ≈ −7.5, falls through zero, has a shallow local minimum near x ≈ −2, a small local maximum near x ≈ 2.5, then drops to a deep local minimum near (7, −7) before rising to (10, 0).

An orange straight segment connects two orange dots: one at the deep local minimum near x ≈ 7 and one at the endpoint x = 10, y = 0. This likely illustrates a secant line or average rate of change between those two points on the curve. No title or legend is present.

收敛性分析

在此，我们以部分目标凸函数f为例，分析它们的牛顿法收敛速度。这些目标凸函数三次可微，而且二阶导数不为零，即 $f ^ { \prime \prime } > 0 _ { \circ }$ 由于多变量情况下的证明是对以下一维参数情况证明的直接拓展，对我们理解这个问题不能提供更多帮助，因此我们省略了多变量情况的证明。

用 $x ^ { ( k ) }$ 表示x在第 $\dot { k } ^ { \mathrm { t h } }$ 次迭代时的值， ${ \widehat { \vec { \prec } } } e ^ { ( k ) } { \ \stackrel { \mathrm { d e f } } { = } } x ^ { ( k ) } - x ^ { * }$ 表示kth迭代时与最优性的距离。

通过泰勒展开，我们得到条件 $f ^ { \prime } ( x ^ { * } ) = 0 \overline { { \Theta } }$ 以写成

$$
0 = f ^ { \prime } ( x ^ { ( k ) } - e ^ { ( k ) } ) = f ^ { \prime } ( x ^ { ( k ) } ) - e ^ { ( k ) } f ^ { \prime \prime } ( x ^ { ( k ) } ) + { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) ,\tag{11.3.10}
$$

这对某些 $\xi ^ { ( k ) } \in [ x ^ { ( k ) } - e ^ { ( k ) } , x ^ { ( k ) }$ 成立。

3.10}
$$

这对某些 $\xi ^ { ( k ) } \in [ x ^ { ( k ) } - e ^ { ( k ) } , x ^ { ( k ) }$ 成立。将上述展开除以 $f ^ { \prime \prime } ( x ^ { ( k ) } )$ 得到

$$
e ^ { ( k ) } - { \frac { f ^ { \prime } ( x ^ { ( k ) } ) } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } = { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } { \frac { f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } .\tag{11.3.11}
$$

回想之前的方程 $x ^ { ( k + 1 ) } = x ^ { ( k ) } - f ^ { \prime } ( x ^ { ( k ) } ) / f ^ { \prime \prime } ( x ^ { ( k ) } )$ 。

代入这个更新方程，取两边的绝对值，我们得到

$$
\left| e ^ { ( k + 1 ) } \right| = { \frac { 1 } { 2 } } ( e ^ { ( k ) } ) ^ { 2 } { \frac { \left| f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) \right| } { f ^ { \prime \prime } ( x ^ { ( k ) } ) } } .\tag{11.3.12}
$$

因此，每当我们处于有界区域 $\left| f ^ { \prime \prime \prime } ( \xi ^ { ( k ) } ) \right| / ( 2 f ^ { \prime \prime } ( x ^ { ( k ) } ) ) \le c ,$ 我们就有一个二次递减误差

$$
\left| e ^ { ( k + 1 ) } \right| \leq c ( e ^ { ( k ) } ) ^ { 2 } .\tag{11.3.

\tag{11.3.13}
$$

另一方面，优化研究人员称之为“线性”收敛，而将 $\left| e ^ { ( k + 1 ) } \right| \le \alpha \left| e ^ { ( k ) } \right.$ 这样的条件称为“恒定”收敛速度。请注意，我们无法估计整体收敛的速度，但是一旦我们接近极小值，收敛将变得非常快。另外，这种分析要求f在高阶导数上表现良好，即确保f在如何变化它的值方面没有任何“超常”的特性。

预处理

计算和存储完整的Hessian非常昂贵，而改善这个问题的一种方法是“预处理”。

预处理

计算和存储完整的Hessian非常昂贵，而改善这个问题的一种方法是“预处理”。它回避了计算整个Hessian，而只计算“对角线”项，即如下的算法更新：

$$
\begin{array} { r } { \mathbf { x }  \mathbf { x } - \eta \mathrm { d i a g } ( \mathbf { H } ) ^ { - 1 } \nabla f ( \mathbf { x } ) . } \end{array}\tag{11.3.14}
$$

---

## 第 468 页

虽然这不如完整的牛顿法精确，但它仍然比不使用要好得多。为什么预处理有效呢？假设一个变量以毫米表示高度，另一个变量以公里表示高度的情况。假设这两种自然尺度都以米为单位，那么我们的参数化就出现了严重的不匹配。幸运的是，使用预处理可以消除这种情况。梯度下降的有效预处理相当于为每个变量选择不同的学习率（矢量x的坐标)。我们将在后面一节看到，预处理推动了随机梯度下降优化算法的一些创新。

梯度下降和线搜索

梯度下降的一个关键问题是我们可能会超过目标或进展不足，解决这一问题的简单方法是结合使用线搜索和梯度下降。

也就是说，我们使用∇f(x)给出的方向，然后进行二分搜索，以确定哪个学习率η使 $f ( { \bf x } - \eta \nabla f ( { \bf x } ) )$ 取最小值。

有关分析和证明，此算法收敛迅速（请参见(Boyd and Vandenberghe, 2004))。然而，对深度学习而言，这不太可行。因为线搜索的每一步都需要评估整个数据集上的目标函数，实现它的方式太昂贵了。

小结

·学习率的大小很重要：学习率太大会使模型发散，学习率太小会没有进展。

·梯度下降会可能陷入局部极小值，而得不到全局最小值。

·在高维模型中，调整学习率是很复杂的。

• 预处理有助于调节比例。

·在高维模型中，调整学习率是很复杂的。

• 预处理有助于调节比例。

· 牛顿法在凸问题中一旦开始正常工作，速度就会快得多。

· 对于非凸问题，不要不作任何调整就使用牛顿法。

练习

1. 用不同的学习率和目标函数进行梯度下降实验。

2. 在区间[a,b]中实现线搜索以最小化凸函数。

1. 是否需要导数来进行二分搜索，即决定选择[a, (a + b)/2]还是[(a + b)/2, b]。

2. 算法的收敛速度有多快?

3. 实现该算法，并将其应用于求1 $\mathrm { o g } ( \mathrm { e x p } ( x ) + \mathrm { e x p } ( - 2 x - 3 ) )$ 的最小值。

3.

设计一个定义在R²上的目标函数，它的梯度下降非常缓慢。提示：不同坐标的缩放方式不同。

4. 使用预处理实现牛顿方法的轻量版本。

1. 使用对角Hessian作为预条件子。

2. 使用它的绝对值，而不是实际值(可能有符号)。

3. 将此应用于上述问题。

5. 将上述算法应用于多个目标函数(凸或非凸)。如果把坐标旋转45度会怎么样?

---

## 第 469 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbb { E } _ { i } \nabla f _ { i } ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \nabla f _ { i } ( \mathbf { x } ) = \nabla f ( \mathbf { x } ) .\tag{11.4.4}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { x }  \mathbf { x } - \eta \nabla f _ { i } ( \mathbf { x } ) ,\tag{11.4.3}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\nabla f ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \nabla f _ { i } ( \mathbf { x } ) .\tag{11.4.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } f _ { i } ( \mathbf { x } ) .\tag{11.4.1}
$$

11.4 随机梯度下降

在前面的章节中，我们一直在训练过程中使用随机梯度下降，但没有解释它为什么起作用。为了澄清这一点我们刚在11.3节中描述了梯度下降的基本原则。本节继续更详细地说明随机梯度下降（stochastic gradientdescent)。



11.4.1 随机梯度更新

在深度学习中，目标函数通常是训练数据集中每个样本的损失函数的平均值。给定n个样本的训练数据集，我们假设 $f _ { i } ( { \bf x } )$ 是关于索引i的训练样本的损失函数，其中x是参数向量。然后我们得到目标函数

$$
f ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } f _ { i } ( \mathbf { x } ) .\tag{11.4.

\tag{11.4.1}
$$

x的目标函数的梯度计算为

$$
\nabla f ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \nabla f _ { i } ( \mathbf { x } ) .\tag{11.4.2}
$$

如果使用梯度下降法，则每个自变量迭代的计算代价为 ${ \mathcal { O } } ( n )$ ，它随n线性增 $\nvDash _ { \mathtt { o } }$ 因此，当训练数据集较大时，每次迭代的梯度下降计算代价将较高。

随机梯度下降（SGD）可降低每次迭代时的计算代价。在随机梯度下降的每次迭代中，我们对数据样本随机均匀采样一个索引i，其中i $\in \{ 1 , \ldots ,

\ldots , n \}$ ，并计算梯度 $\nabla f _ { i } ( \mathbf { x } )$ 以更新x:

$$
\mathbf { x }  \mathbf { x } - \eta \nabla f _ { i } ( \mathbf { x } ) ,\tag{11.4.3}
$$

其中η是学习率。我们可以看到，每次迭代的计算代价从梯度下降的 $| { \mathcal { O } } ( n )$ 降至常数 ${ \mathfrak { \langle O ( 1 ) } }$ 。

此外，我们要强调，随机梯度 ${ } ^ { 7 } f _ { i } ( \mathbf { x } )$ 是对完整梯度 $\nabla f ( \mathbf { x } )$ 的无偏估计，因为

$$
\mathbb { E } _ { i } \nabla f _ { i } ( \mathbf { x } ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \nabla f _ { i } ( \mathbf { x } ) = \nabla f ( \mathbf { x } ) .\tag{11.4.4}
$$

这意味着，平均而言，随机梯度是对梯度的良好估计。

现在，我们将把它与梯度下降进行比较，方法是向梯度添加均值为0、方差为1的随机噪声，以模拟随机梯度下降。

---

## 第 470 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 正如我们所看到的，随机梯度下降中变量的轨迹比我们在11.3节中观察到的梯度下降中观察到的轨迹嘈杂得多。这是由于梯度的随机性质。也就是说，即使我们接近最小值，我们仍然受到通过η∇fi(x)的瞬间梯度所注入的不确定性的影响。即使经过50次迭代，质量仍然不那么好。

[图像描述] part03_582c93ace91073ff934b441a4b1d3486841b466c6a43f15302223028d4edafe3.jpg

A 2-D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **−3, −2, −1, 0** on x2. Blue concentric contour curves indicate a quadratic-like objective function with a minimum near the upper-right region. An orange trajectory of connected dots starts at roughly **(−5, −2)**, moves upward/right through intermediate points around **(−4, −1)** and **(−2, −0.2)**, then clusters densely near **(0, 0)**. The image likely illustrates gradient descent or an iterative optimization path converging toward the minimum of a convex function. No title or legend is present.

即使经过50次迭代，质量仍然不那么好。更糟糕的是，经过额外的步骤，它不会得到改善。这给我们留下了唯一的选择：改变学习率n。但是，如果我们选择的学习率太小，我们一开始就不会取得任何有意义的进展。另一方面，如果我们选择的学习率太大，我们将无法获得一个好的解决方案，如上所示。解决这些相互冲突的目标的唯一方法是在优化过程中动态降低学习率。

正如我们所看到的，随机梯度下降中变量的轨迹比我们在11.3节中观察到的梯度下降中观察到的轨迹嘈杂得多。这是由于梯度的随机性质。也就是说，即使我们接近最小值，我们仍然受到通过η∇fi(x)的瞬间梯度所注入的不确定性的影响。即使经过50次迭代，质量仍然不那么好。更糟糕的是，经过额外的步骤，它不会得到改善。这给我们留下了唯一的选择：改变学习率n。但是，如果我们选择的学习率太小，我们一开始就不会取得任何有意义的进展。另一方面，如果我们选择的学习率太大，我们将无法获得一个好的解决方案，如上所示。

另一方面，如果我们选择的学习率太大，我们将无法获得一个好的解决方案，如上所示。解决这些相互冲突的目标的唯一方法是在优化过程中动态降低学习率。

这也是在sgd步长函数中添加学习率函数1r的原因。在上面的示例中，学习率调度的任何功能都处于休眠状

---

## 第 471 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 正如预期的那样，参数的方差大大减少。但是，这是以未能收敛到最优解 $\mathbf { \tilde { x } } = ( 0 , 0 )$ 为代价的。即使经过1000个迭代步骤，我们仍然离最优解很远。事实上，该算法根本无法收敛。另一方面，如果我们使用多项式衰减，其中学习率随迭代次数的平方根倒数衰减，那么仅在50次迭代之后，收敛就会更好。

[图像描述] part03_d97ed000eab0b179376c1f349413d333e6585246588eda50d2c2e10181239438.jpg

The image is a two-axis plot labeled **x1** (horizontal) and **x2** (vertical). Tick labels visible are x1: **−4, −2, 0** and x2: **−3, −2, −1, 0**. Blue nested elliptical contour lines curve across the plot. An orange path of connected dots starts near the lower left at approximately (x1, x2) = (−5.3, −2), moves upward and rightward through several points, and ends near (−1, 0), where the dots become dense. No title or legend is visible. The plot appears to illustrate an iterative optimization or gradient-based trajectory converging toward the center/minimum of the blue quadratic-like contours.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l r } & { \eta ( t ) = \eta _ { i } \ \mathrm { i f } \ t _ { i } \le t \le t _ { i + 1 } } & { \xi \mathtt { J } \mathtt { J } \mathtt { K } \overset { \mathtt { J } \to \mathtt { K } } { \boxed { \Psi } } \xi \langle \xi \rangle } \\ & { \eta ( t ) = \eta _ { 0 } \cdot e ^ { - \lambda t } } & { \ddag \overset { \mathtt { J } \in } { \boxed { \Xi } } \xi \langle \overset {  } {  } \jmath _ { \sharp } ^ { \sharp } \rangle } \\ & { \eta ( t ) = \eta _ { 0 } \cdot ( \beta t +

态，因为我们将相关的1r函数设置为常量。

11.4.2 动态学习率

用与时间相关的学习率 $\eta ( t )$ 取代η增加了控制优化算法收敛的复杂性。特别是，我们需要弄清η的衰减速度。如果太快，我们将过早停止优化。如果减少的太慢，我们会在优化上浪费太多时间。以下是随着时间推移调整η时使用的一些基本策略(稍后我们将讨论更高级的策略）：

$$
\begin{array} { r l r } & { \eta ( t ) = \eta _ { i } \ \mathrm { i f } \ t _ { i } \le t \le t _ { i + 1 } } & { \xi \mathtt { J } \mathtt { J } \mathtt { K } \overset { \mathtt { J } \to \mathtt { K } } { \boxed { \Psi } } \xi \langle \xi \rangle } \\
 & { \eta ( t ) = \eta _ { 0 } \cdot e ^ {

{ J } \to \mathtt { K } } { \boxed { \Psi } } \xi \langle \xi \rangle } \\
 & { \eta ( t ) = \eta _ { 0 } \cdot e ^ { - \lambda t } } & { \ddag \overset { \mathtt { J } \in } { \boxed { \Xi } } \xi \langle \overset {  } {  } \jmath _ { \sharp } ^ { \sharp } \rangle } \\
 & { \eta ( t ) = \eta _ { 0 } \cdot ( \beta t + 1 ) ^ { - \alpha } } & { \lessgtr \iiiint \overset {  } { \longrightarrow } \langle \overset {  } { \underset { \sharp } { \bmod { } } } \rangle \overset {  } { \rVert \partial } \xi } \end{array}\tag{11.4.5}
$$

在第一个分段常数（piecewise constant）场景中，我们会降低学习率，例如，每当优化进度停顿时。这是训练深度网络的常见策略。

这是训练深度网络的常见策略。或者，我们可以通过指数衰减（exponential decay）来更积极地减低它。不幸的是，这往往会导致算法收敛之前过早停止。一个受欢迎的选择是 $\alpha = 0$ 5的多项式衰减（polynomial decay)。在凸优化的情况下，有许多证据表明这种速率表现良好。

让我们看看指数衰减在实践中是什么样子。

让我们看看指数衰减在实践中是什么样子。







正如预期的那样，参数的方差大大减少。但是，这是以未能收敛到最优解 $\mathbf { \tilde { x } } = ( 0 , 0 )$ 为代价的。即使经过1000个迭代步骤，我们仍然离最优解很远。事实上，该算法根本无法收敛。另一方面，如果我们使用多项式衰减，其中学习率随迭代次数的平方根倒数衰减，那么仅在50次迭代之后，收敛就会更好。

---

## 第 472 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { x } _ { t + 1 } = \mathbf { x } _ { t } - \eta _ { t } \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) , } \end{array}\tag{11.4.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part03_b292b8304166cf6c613986cdc0a0ab8e3ce25658081b4322ce31235f866ec358.jpg

A 2D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Numeric tick labels include **-4, -2, 0** on x1 and **-3, -2, -1, 0** on x2. Blue curved contour lines show level sets of a function over the x1–x2 plane. An orange trajectory—orange dots connected by a thin orange line—starts near the lower left, around (-5, -2), and moves upward/right toward approximately (0, 0), with points becoming denser near the end. This visually represents an iterative optimization process, such as gradient descent, converging toward a minimum or stationary point on a 2D objective/loss surface. No title, legend, or other visible text beyond axis and tick labels.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 关于如何设置学习率，还有更多的选择。例如，我们可以从较小的学习率开始，然后使其迅速上涨，再让它降低，尽管这会更慢。我们甚至可以在较小和较大的学习率之间切换。现在，让我们专注于可以进行全面理论分析的学习率计划，即凸环境下的学习率。对一般的非凸问题，很难获得有意义的收敛保证，因为总的来说，最大限度地减少非线性非凸问题是NP困难的。有关的研究调查，请参阅例如2015年Tibshirani的优秀讲义笔记129。

关于如何设置学习率，还有更多的选择。例如，我们可以从较小的学习率开始，然后使其迅速上涨，再让它降低，尽管这会更慢。我们甚至可以在较小和较大的学习率之间切换。现在，让我们专注于可以进行全面理论分析的学习率计划，即凸环境下的学习率。对一般的非凸问题，很难获得有意义的收敛保证，因为总的来说，最大限度地减少非线性非凸问题是NP困难的。有关的研究调查，请参阅例如2015年Tibshirani的优秀讲义笔记129。

11.4.3 凸目标的收敛性分析

以下对凸目标函数的随机梯度下降的收敛性分析是可选读的，主要用于传达对问题的更多直觉。

我们只限于最简单的证明之一(Nesterov and Vial,2000)。存在着明显更先进的证明技术，例如，当目标函数表现特别好时。

假设所有ξ的目标函数 $f ( \pmb { \xi } , \mathbf { x } )$ 在x中都是凸的。更具体地说，我们考虑随机梯度下降更新：

$$
\begin{array} { r } { \mathbf { x } _ { t + 1 } = \mathbf { x } _ { t } - \eta _ { t } \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) , } \end{array}\tag{11.4.6}
$$

129 https://www.stat.cmu.edu/\~ryantibs/convexopt-F15/lectures/26-nonconvex.pdf

---

## 第 473 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\eta _ { t } ^ { 2 } \| \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) \| ^ { 2 } \leq \eta _ { t } ^ { 2 } L ^ { 2 } .\tag{11.4.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \pmb { \xi } _ { t } , \mathbf { x } ^ { * } ) \geq f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) + \big \langle \mathbf { x } ^ { * } - \mathbf { x } _ { t } , \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) \big \rangle .\tag{11.4.10}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \bar { \mathbf { x } } } \ { \overset { \mathrm { d e f } } { = } } \ { \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } \mathbf { x } _ { t } } { \sum _ { t = 1 } ^ { T } \eta _ { t } } } .\tag{11.4.14}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
R ( \mathbf { x } ) = E _ { \pmb { \xi } } [ f ( \pmb { \xi } , \mathbf { x } ) ]\tag{11.4.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } - \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } \geq 2 \eta _ { t } ( f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) - f ( \pmb { \xi } _ { t } , \mathbf { x } ^ { * } ) ) - \eta _ { t } ^ { 2 } L ^ { 2 } .\tag{11.4.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\sum _ { t = 1 } ^ { T } \eta _ { t } E [ R ( \mathbf { x } _ { t } ) ] \geq \sum _ { t = 1 } ^ { T } \eta _ { t } E \left[ R ( \bar { \mathbf { x } } ) \right] .\tag{11.4.16}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
E \left( \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } R ( \mathbf { x } _ { t } ) } { \sum _ { t = 1 } ^ { T } \eta _ { t } } \right) = \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } E [ R ( \mathbf { x } _ { t } ) ] } { \sum _ { t = 1 } ^ { T } \eta _ { t } } = E [ R ( \mathbf { x } _ { t } ) ] ,\tag{11.4.15}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\| { \bf x } _ { 1 } - { \bf x } ^ { * } \| ^ { 2 } \geq 2 ( \sum _ { t = 1 } ^ { T } \eta _ { t } ) [ E [ R ( { \bf x } _ { t } ) ] - R ^ { * } ] - L ^ { 2 } \sum _ { t = 1 } ^ { T } \eta _ { t } ^ { 2 } .\tag{11.4.13}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { E \left[ \| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } \right] - E \left[ \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } \right] \geq 2 \eta _ { t } [ E [ R ( \mathbf { x } _ { t } ) ] - R ^ { * } ] - \eta _ { t } ^ { 2 } L ^ { 2 } . } \end{array}\tag{11.4.12}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \quad \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } } \\ & { = \| \mathbf { x } _ { t } - \eta _ { t } \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) - \mathbf { x } ^ { * } \| ^ { 2 } } \\ & { = \| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } + \eta _ { t } ^ { 2 } \| \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) \| ^ { 2 } - 2 \eta _ { t } \left.

\mathbf { x } _ { t } - \mathbf { x } ^

其中 $f ( \pmb { \xi } _ { t } , \mathbf { x } )$ 是训练样本 $f ( \pmb { \xi } _ { t } , \mathbf { x } )$ 的目标函数： $\pmb { \xi } _ { t }$ 从第t步的某个分布中提取，x是模型参数。用

$$
R ( \mathbf { x } ) = E _ { \pmb { \xi } } [ f ( \pmb { \xi } , \mathbf { x } ) ]\tag{11.4.7}
$$

表示期望风险， $R ^ { * }$ 表示对于x的最低风险。最后让 $\mathbf { \Delta x ^ { * } }$ 表示最小值(我们假设它存在于定义x的域中）。

最后让 $\mathbf { \Delta x ^ { * } }$ 表示最小值(我们假设它存在于定义x的域中）。在这种情况下，我们可以跟踪时间t处的当前参数 ${ \bf \Psi } ( { \bf x } _ { t }$ 和风险最小化器 $\mathbf { \cdot x ^ { * } }$ 之间的距离，看看它是否随着时间的推移而改善：

$$
\begin{array} { r l } & { \quad \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } } \\
 & { = \| \mathbf { x } _ { t } - \eta _ { t } \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } ,

\mathbf { x } ) - \mathbf { x } ^ { * } \| ^ { 2 } } \\
 & { = \| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } + \eta _ { t } ^ { 2 } \| \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) \| ^ { 2 } - 2 \eta _ { t } \left. \mathbf { x } _ { t } - \mathbf { x } ^ { * } , \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) \right. . } \end{array}\tag{11.4.8}
$$

我们假设随机梯度 $\partial _ { \bf x } f ( \pmb { \xi } _ { t } ,

\end{array}\tag{11.4.8}
$$

我们假设随机梯度 $\partial _ { \bf x } f ( \pmb { \xi } _ { t } , { \bf x } )$ 的 $L _ { 2 }$ 范数受到某个常数L的限制，因此我们有

$$
\eta _ { t } ^ { 2 } \| \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } ) \| ^ { 2 } \leq \eta _ { t } ^ { 2 } L ^ { 2 } .\tag{11.4.9}
$$

我们最感兴趣的是 $\mathbf { x } _ { t }$ 和 $\mathbf { k } ^ { * }$ 之间的距离如何变化的期望。事实上，对于任何具体的步骤序列，距离可能会增加，这取决于我们遇到的 $\dot { \xi } _ { t }$ 。因此我们需要点积的边界。

因此我们需要点积的边界。因为对于任何凸函数 $\mathbf { \hat { \xi } } _ { f } .$ 所有x和y都满足 $f ( \mathbf { y } ) \geq$ $f ( { \bf x } ) + \langle f ^ { \prime } ( { \bf x } ) , { \bf y } - { \bf x } \rangle$ ，按凸性我们有

$$
f ( \pmb { \xi } _ { t } , \mathbf { x } ^ { * } ) \geq f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) + \big \langle \mathbf { x } ^ { * } - \mathbf { x } _ { t } , \partial _ { \mathbf { x } } f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) \big \rangle .\tag{11.4.10}
$$

将不等式(11.4.9)和(11.4.10)代入(11.4.

\tag{11.4.10}
$$

将不等式(11.4.9)和(11.4.10)代入(11.4.8)我们在时间 $t +$ 1时获得参数之间距离的边界，如下所示：

$$
\| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } - \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } \geq 2 \eta _ { t } ( f ( \pmb { \xi } _ { t } , \mathbf { x } _ { t } ) - f ( \pmb { \xi } _ { t } , \mathbf { x } ^ { * } ) ) - \eta _ { t } ^ { 2 } L ^ { 2 } .\tag{11.4.11}
$$

这意味着，只要当前损失和最优损失之间的差异超过 $\eta _ { t } L ^ { 2 } / 2$ ，我们就会取得进展。

由于这种差异必然会收敛到零，因此学习率 $\mathrm { i } \eta _ { t }$ 也需要消失。

接下来，我们根据(11.4.11)取期望。得到

$$
\begin{array} { r } { E \left[ \| \mathbf { x } _ { t } - \mathbf { x } ^ { * } \| ^ { 2 } \right] - E \left[ \| \mathbf { x } _ { t + 1 } - \mathbf { x } ^ { * } \| ^ { 2 } \right] \geq 2 \eta _ { t } [ E [ R ( \mathbf { x } _ { t } ) ] - R ^ { * } ] - \eta _ { t } ^ { 2 } L ^ { 2 } . } \end{array}\tag{11.4.12}
$$

最后一步是对t $\mathbf { \Psi } : \in \{ 1 , \dots , T \}$ 的不等式求和。

\end{array}\tag{11.4.12}
$$

最后一步是对t $\mathbf { \Psi } : \in \{ 1 , \dots , T \}$ 的不等式求和。在求和过程中抵消中间项，然后舍去低阶项，可以得到

$$
\| { \bf x } _ { 1 } - { \bf x } ^ { * } \| ^ { 2 } \geq 2 ( \sum _ { t = 1 } ^ { T } \eta _ { t } ) [ E [ R ( { \bf x } _ { t } ) ] - R ^ { * } ] - L ^ { 2 } \sum _ { t = 1 } ^ { T } \eta _ { t } ^ { 2 } .\tag{11.4.13}
$$

请注意，我们利用了给定的 $\mathbf { \dot { x } } _ { 1 }$ ，因而可以去掉期望。

\tag{11.4.13}
$$

请注意，我们利用了给定的 $\mathbf { \dot { x } } _ { 1 }$ ，因而可以去掉期望。最后定义

$$
{ \bar { \mathbf { x } } } \ { \overset { \mathrm { d e f } } { = } } \ { \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } \mathbf { x } _ { t } } { \sum _ { t = 1 } ^ { T } \eta _ { t } } } .\tag{11.4.

\tag{11.4.14}
$$

因为有

$$
E \left( \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } R ( \mathbf { x } _ { t } ) } { \sum _ { t = 1 } ^ { T } \eta _ { t } } \right) = \frac { \sum _ { t = 1 } ^ { T } \eta _ { t } E [ R ( \mathbf { x } _ { t } ) ] } { \sum _ { t = 1 } ^ { T } \eta _ { t } } = E [ R ( \mathbf { x } _ { t } ) ] ,\tag{11.4.15}
$$

根据詹森不等式（令(11.2.3)中 $\begin{array} { r } { \dot { \iota } = t ,

4.15}
$$

根据詹森不等式（令(11.2.3)中 $\begin{array} { r } { \dot { \iota } = t , \ \alpha _ { i } = \eta _ { t } / \sum _ { t = 1 } ^ { T } \eta _ { t } ) } \end{array}$ 和R的凸性使其满足的 $E [ R ( \mathbf { x } _ { t } ) ] \geq E [ R ( \bar { \mathbf { x } } ) ]$ ，因此，

$$
\sum _ { t = 1 } ^ { T } \eta _ { t } E [ R ( \mathbf { x } _ { t } ) ] \geq \sum _ { t = 1 } ^ { T } \eta _ { t } E \left[ R ( \bar { \mathbf { x } } ) \right] .\tag{11.4.16}
$$

---

## 第 474 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
P ( { \mathrm { c h o o s e ~ } } i ) = 1 - P ( { \mathrm { o m i t ~ } } i ) = 1 - ( 1 - 1 / n ) ^ { n } \approx 1 - e ^ { - 1 } \approx 0 . 6 3 .\tag{11.4.18}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
[ E [ \bar { \mathbf { x } } ] ] - R ^ { * } \leq \frac { r ^ { 2 } + L ^ { 2 } \sum _ { t = 1 } ^ { T } \eta _ { t } ^ { 2 } } { 2 \sum _ { t = 1 } ^ { T } \eta _ { t } } ,\tag{11.4.17}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
{ \binom { n } { 1 } } { \frac { 1 } { n } } \left( 1 - { \frac { 1 } { n } } \right) ^ { n - 1 } = { \frac { n } { n - 1 } } \left( 1 - { \frac { 1 } { n } } \right) ^ { n } \approx e ^ { - 1 } \approx 0 . 3 7 .\tag{11.4.19}
$$

将其代入不等式(11.4.13)得到边界

$$
[ E [ \bar { \mathbf { x } } ] ] - R ^ { * } \leq \frac { r ^ { 2 } + L ^ { 2 } \sum _ { t = 1 } ^ { T } \eta _ { t } ^ { 2 } } { 2 \sum _ { t = 1 } ^ { T } \eta _ { t } } ,\tag{11.4.17}
$$

其中 $r ^ { 2 } \stackrel { \mathrm { d e f } } { = } \| { \bf x } _ { 1 } - { \bf x } ^ { * }$ ²是初始选择参数与最终结果之间距离的边界。简而言之，收敛速度取决于随机梯度标准的限制方式（L）以及初始参数值与最优结果的距离 $\left( { { { r } } } \right) _ { \mathrm { { \Phi } } }$ 。请注意，边界由x而不是 $\mathbf { x } _ { T }$ 表示。

请注意，边界由x而不是 $\mathbf { x } _ { T }$ 表示。因为x是优化路径的平滑版本。只要知道r,L和T，我们就可以选择学习率 $\eta = r / ( L \sqrt { T } )$ 。这个就是上界 $r L / \sqrt { T } _ { \mathrm { c } }$ ，也就是说，我们将按照速度 $\mathcal { O } ( 1 / \sqrt { T } )$ 收敛到最优解。

11.4.4 随机梯度和有限样本

到目前为止，在谈论随机梯度下降时，我们进行得有点快而松散。我们假设从分布 $\dot { p } ( x , y )$ 中采样得到样本 ${ \bf { \dot { x } } } _ { i }$ 通常带有标签 $\dot { \cdot } y _ { i } )$ ，并且用它来以某种方式更新模型参数。

特别是，对于有限的样本数量，我们仅仅讨论了由某些允许我们在其上执行随机梯度下降的函数 $\cdot \delta _ { x _ { i } }$ 和 $| \delta _ { y _ { i } }$ 组成的离散分布 $\begin{array} { r } { { \bf \ddot { \it p } } ( x , y ) = \frac { 1 } { n } \sum _ { i = 1 } ^ { n } \delta _ { x _ { i } } ( x ) \delta _ { y _ { i } } ( y ) } \end{array}$

但是，这不是我们真正做的。在本节的简单示例中，我们只是将噪声添加到其他非随机梯度上，也就是说，我们假装有成对的 $( x _ { i } , y _ { i } ) _ { \mathsf { \Omega } }$ 。事实证明，这种做法在这里是合理的（有关详细讨论，请参阅练习)。

事实证明，这种做法在这里是合理的（有关详细讨论，请参阅练习)。更麻烦的是，在以前的所有讨论中，我们显然没有这样做。相反，我们遍历了所有实例恰好一次。要了解为什么这更可取，可以反向考虑一下，即我们有替换地从离散分布中采样n个观测值。随机选择一个元素i的概率是 $1 / n _ { \circ }$ 因此选择它至少一次就是

$$
P ( { \mathrm { c h o o s e ~ } } i ) = 1 - P ( { \mathrm { o m i t ~ } } i ) = 1 - ( 1 - 1 / n ) ^ { n } \approx 1 - e ^ { - 1 } \approx 0 .

6 3 .\tag{11.4.18}
$$

类似的推理表明，挑选一些样本（即训练示例）恰好一次的概率是

$$
{ \binom { n } { 1 } } { \frac { 1 } { n } } \left( 1 - { \frac { 1 } { n } } \right) ^ { n - 1 } = { \frac { n } { n - 1 } } \left( 1 - { \frac { 1 } { n } } \right) ^ { n } \approx e ^ { - 1 } \approx 0 . 3 7 .\tag{11.4.19}
$$

这导致与无替换采样相比，方差增加并且数据效率降低。因此，在实践中我们执行后者（这是本书中的默认选择)。最后一点注意，重复采用训练数据集的时候，会以不同的随机顺序遍历它。

最后一点注意，重复采用训练数据集的时候，会以不同的随机顺序遍历它。

小结

·对于凸问题，我们可以证明，对于广泛的学习率选择，随机梯度下降将收敛到最优解。

·对于深度学习而言，情况通常并非如此。但是，对凸问题的分析使我们能够深入了解如何进行优化，即逐步降低学习率，尽管不是太快。

·如果学习率太小或太大，就会出现问题。实际上，通常只有经过多次实验后才能找到合适的学习率。

· 当训练数据集中有更多样本时，计算梯度下降的每次迭代的代价更高，因此在这些情况下，首选随机梯度下降。

·随机梯度下降的最优性保证在非凸情况下一般不可用，因为需要检查的局部最小值的数量可能是指数级的。

---

## 第 475 页

练习

1. 尝试不同的随机梯度下降学习率计划和不同的迭代次数进行实验。特别是，根据迭代次数的函数来绘制与最优解(0,0)的距离。

2. 证明对于函数 $f ( x _ { 1 } , x _ { 2 } ) = x _ { 1 } ^ { 2 } + 2 x \colon$ 而言，向梯度添加正态噪声等同于最小化损失函数 $f ( \mathbf { x } , \mathbf { w } ) = ( x _ { 1 } -$ $w _ { 1 } ) ^ { 2 } + 2 ( x _ { 2 } - w _ { 2 } ) ^ { 2 }$ ，其中x是从正态分布中提取的。

3.

从 $\left\{ ( x _ { 1 } , y _ { 1 } ) , \dotsc , ( x _ { n } , y _ { n } ) \right\}$ 分别使用替换方法以及不替换方法进行采样时，比较随机梯度下降的收敛性。

4. 如果某些梯度（或者更确切地说与之相关的某些坐标）始终比所有其他梯度都大，将如何更改随机梯度下降求解器?

5. 假设 $\begin{array} { r } { f ( x ) = x ^ { 2 } ( 1 + \sin x ) } \end{array}$ 。f有多少局部最小值？请试着改变f以尽量减少它需要评估所有局部最小值的方式。

Discussions130

11.5 小批量随机梯度下降

到目前为止，我们在基于梯度的学习方法中遇到了两个极端情况：11.

3节中使用完整数据集来计算梯度并更新参数，11.4节中一次处理一个训练样本来取得进展。二者各有利弊：每当数据非常相似时，梯度下降并不是非常“数据高效”。而由于CPU和GPU无法充分利用向量化，随机梯度下降并不特别“计算高效”。这暗示了两者之间可能有折中方案，这便涉及到小批量随机梯度下降(minibatch gradient descent)。

11.5.1 向量化和缓存

使用小批量的决策的核心是计算效率。当考虑与多个GPU和多台服务器并行处理时，这一点最容易被理解。在这种情况下，我们需要向每个GPU发送至少一张图像。有了每台服务器8个GPU和16台服务器，我们就能得到大小为128的小批量。

在这种情况下，我们需要向每个GPU发送至少一张图像。有了每台服务器8个GPU和16台服务器，我们就能得到大小为128的小批量。

当涉及到单个GPU甚至CPU时，事情会更微妙一些：这些设备有多种类型的内存、通常情况下多种类型的计算单元以及在它们之间不同的带宽限制。例如，一个CPU有少量寄存器(register)，L1和L2缓存，以及L3缓存(在不同的处理器内核之间共享)。随着缓存的大小的增加，它们的延迟也在增加，同时带宽在减少。可以说，处理器能够执行的操作远比主内存接口所能提供的多得多。

首先，具有16个内核和AVX-512向量化的2GHzCPU每秒可处理高达2· $1 0 ^ { 9 } \cdot 1 6 \cdot 3 2 = 1 0 ^ { 1 2 }$ 个字节。

同时，GPU的性能很容易超过该数字100倍。而另一方面，中端服务器处理器的带宽可能不超过100Gb/s，即不到处理器满负荷所需的十分之一。更糟糕的是，并非所有的内存入口都是相等的：内存接口通常为64位或更宽（例如，在最多384位的GPU上)。因此读取单个字节会导致由于更宽的存取而产生的代价。

其次，第一次存取的额外开销很大，而按序存取（sequentialaccess）或突发读取（burst read）相对开销较小。有关更深入的讨论，请参阅此维基百科文章131。

130https://discuss.d21.ai/t/3838

131 https://en.wikipedia.org/wiki/Cache\_hierarchy

---

## 第 476 页

减轻这些限制的方法是使用足够快的CPU缓存层次结构来为处理器提供数据。这是深度学习中批量处理背后的推动力。举一个简单的例子：矩阵-矩阵乘法。比如 $| \mathbf { A } = \mathbf { B } \mathbf { C }$ ，我们有很多方法来计算A。例如，我们可以尝试以下方法：

1. 我们可以计算 $\mathbf { A } _ { i j } = \mathbf { B } _ { i , : } \mathbf { C } _ { : , j } ^ { \top }$ ，也就是说，我们可以通过点积进行逐元素计算。

2. 我们可以计算 $\mathbf { A } _ { : , j } = \mathbf { B } \mathbf { C } _ { : , j } ^ { \top }$ ，也就是说，我们可以一次计算一列。同样，我们可以一次计算A一行 $\mathbf { A } _ { i , : ( }$

3.

我们可以简单地计算 $\mathbf { A } = \mathbf { B } \mathbf { C } _ { \mathrm { c } }$

4. 我们可以将B和C分成较小的区块矩阵，然后一次计算A的一个区块。

如果我们使用第一个选择，每次我们计算一个元素 $\mathbf { A } _ { i j }$ 时，都需要将一行和一列向量复制到CPU中。更糟糕的是，由于矩阵元素是按顺序对齐的，因此当从内存中读取它们时，我们需要访问两个向量中许多不相交的位置。第二种选择相对更有利：我们能够在遍历B的同时，将列向量 $\mathbf { C } _ { : , j }$ 保留在CPU缓存中。它将内存带宽需求减半，相应地提高了访问速度。第三种选择表面上是最可取的，然而大多数矩阵可能不能完全放入缓存中。

第三种选择表面上是最可取的，然而大多数矩阵可能不能完全放入缓存中。第四种选择提供了一个实践上很有用的方案：我们可以将矩阵的区块移到缓存中然后在本地将它们相乘。让我们来看看这些操作在实践中的效率如何。

除了计算效率之外，Python和深度学习框架本身带来的额外开销也是相当大的。回想一下，每次我们执行代码时，Python解释器都会向深度学习框架发送一个命令，要求将其插入到计算图中并在调度过程中处理它。这样的额外开销可能是非常不利的。总而言之，我们最好用向量化(和矩阵)。



按元素分配只需遍历分别为B和C的所有行和列，即可将该值分配给A。





更快的策略是执行按列分配。

---

## 第 477 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g } _ { t } = \partial _ { \mathbf { w } } \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } f ( \mathbf { x } _ { i } , \mathbf { w } ) .\tag{11.5.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \mathbf { g } _ { t } = \partial _ { \mathbf { w } } f ( \mathbf { x } _ { t } , \mathbf { w } ) . } \end{array}\tag{11.5.1}
$$

最有效的方法是在一个区块中执行整个操作。让我们看看它们各自的操作速度是多少。

11.5.2 小批量

之前我们会理所当然地读取数据的小批量，而不是观测单个数据来更新参数，现在简要解释一下原因。处理单个观测值需要我们执行许多单一矩阵-矢量（甚至矢量-矢量）乘法，这耗费相当大，而且对应深度学习框架也要巨大的开销。这既适用于计算梯度以更新参数时，也适用于用神经网络预测。也就是说，每当我们执行 $\mathbf { w }  \mathbf { w } - \eta _ { t } \mathbf { g } _ { i }$ 时，消耗巨大。其中

$$
\begin{array} { r } { \mathbf { g } _ { t } = \partial _ { \mathbf { w } } f ( \mathbf { x } _ { t } , \mathbf { w } ) . } \end{array}\tag{11.5.

\end{array}\tag{11.5.1}
$$

我们可以通过将其应用于一个小批量观测值来提高此操作的计算效率。也就是说，我们将梯度 $\dot { \mathbf { g } } _ { t }$ 替换为一个小批量而不是单个观测值

$$
\mathbf { g } _ { t } = \partial _ { \mathbf { w } } \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } f ( \mathbf { x } _ { i } , \mathbf { w } ) .\tag{11.5.2}
$$

让我们看看这对 $\mathbf { g } _ { t }$ 的统计属性有什么影响：由于 $\mathbf { x } _ { t }$ 和小批量 $\boldsymbol { B } _ { t }$ 的所有元素都是从训练集中随机抽出的，因此梯度的期望保持不变。另一方面，方差显著降低。

另一方面，方差显著降低。由于小批量梯度由正在被平均计算的 $\mathbf { \epsilon } : = | \boldsymbol { B } _ { t } |$ 个独立梯度组成，其标准差降低 $\overline { { \int } } b ^ { - \frac { 1 } { 2 } }$ 。这本身就是一件好事，因为这意味着更新与完整的梯度更接近 $\vec { \textbf { J } }$ O

直观来说，这表明选择大型的小批量 $B _ { t }$ 将是普遍可行的。然而，经过一段时间后，与计算代价的线性增长相比，标准差的额外减少是微乎其微的。在实践中我们选择一个足够大的小批量，它可以提供良好的计算效率

---

## 第 478 页

同时仍适合GPU的内存。下面，我们来看看这些高效的代码。在里面我们执行相同的矩阵-矩阵乘法，但是这次我们将其一次性分为64列的“小批量”。

显而易见，小批量上的计算基本上与完整矩阵一样有效。需要注意的是，在7.5节中，我们使用了一种在很大程度上取决于小批量中的方差的正则化。随着后者增加，方差会减少，随之而来的是批量规范化带来的噪声注入的好处。关于实例，请参阅(Ioffe,2017)，了解有关如何重新缩放并计算适当项目。

11.5.3 读取数据集

让我们来看看如何从数据中有效地生成小批量。下面我们使用NASA开发的测试机翼的数据集不同飞行器产生的噪声132来比较这些优化算法。为方便起见，我们只使用前1,500样本。数据已作预处理：我们移除了均值并将方差重新缩放到每个坐标为1。



132 https://archive.ics.uci.edu/ml/datasets/Airfoil+Self-Noise

---

## 第 479 页

11.5.4 从零开始实现

3.2节一节中已经实现过小批量随机梯度下降算法。我们在这里将它的输入参数变得更加通用，主要是为了方便本章后面介绍的其他优化算法也可以使用同样的输入。具体来说，我们添加了一个状态输入states并将超参数放在字典hyperparams中。此外，我们将在训练函数里对各个小批量样本的损失求平均，因此优化算法中的梯度不需要除以批量大小。



下面实现一个通用的训练函数，以方便本章后面介绍的其他优化算法使用。它初始化了一个线性回归模型，然后可以使用小批量随机梯度下降以及后续小节介绍的其他算法来训练模型。

让我们来看看批量梯度下降的优化是如何进行的。这可以通过将小批量设置为1500（即样本总数）来实现。  
因此，模型参数每个迭代轮数只迭代一次。

---

## 第 480 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.246, 0.102 sec/epoch 462

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 当批量大小为1时，优化使用的是随机梯度下降。为了简化实现，我们选择了很小的学习率。在随机梯度下降的实验中，每当一个样本被处理，模型参数都会更新。在这个例子中，这相当于每个迭代轮数有1500次更新。可以看到，目标函数值的下降在1个迭代轮数后就变得较为平缓。

[图像描述] part03_01e6117b918388a22ef386e2881abea797f6358adbab15b51f62cf3d2176b73a.jpg

A line graph titled by its axis labels, with the y-axis labeled **“loss”** and the x-axis labeled **“epoch.”** The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; the x-axis ticks are **0.0, 0.5, 1.0, 1.5, 2.0**. A blue curve begins near loss **0.330** at about epoch **0.1**, drops steeply to about **0.250** by epoch **0.4**, then fluctuates slightly around **0.245–0.252** through epoch **2.0**, ending near **0.247**. Light gray gridlines are visible.

The graph shows training loss over epochs, illustrating rapid early improvement followed by a plateau, consistent with model convergence. It can support text explaining loss curves, training progress, or diminishing returns during optimization.

[图像描述] part03_20bc53f8da162e272f33fe665675c922f1cde3054d43f2eca446edd8a7da139c.jpg

A line plot with the y-axis labeled **“loss”** (ticks from 0.225 to 0.350 in 0.025 increments) and the x-axis labeled **“epoch”** (ticks at 0, 2, 4, 6, 8, and 10). A single blue line starts at epoch 2 with a loss of about 0.250, decreases to roughly 0.245 by epoch 4, then remains nearly flat through epoch 10, with only a very slight decline. Light gray gridlines mark the major ticks. There is no title or legend. Technically, this depicts model training/validation loss over epochs, showing an early small decrease followed by a plateau, suggesting rapid convergence or limited further improvement after about epoch 4.

可以看到，目标函数值的下降在1个迭代轮数后就变得较为平缓。尽管两个例子在一个迭代轮数内都处理了1500个样本，但实验中随机梯度下降的一个迭代轮数耗时更多。这是因为随机梯度下降更频繁地更新了参数，而且一次处理单个观测值效率较低。

当批量大小为1时，优化使用的是随机梯度下降。为了简化实现，我们选择了很小的学习率。在随机梯度下降的实验中，每当一个样本被处理，模型参数都会更新。在这个例子中，这相当于每个迭代轮数有1500次更新。可以看到，目标函数值的下降在1个迭代轮数后就变得较为平缓。尽管两个例子在一个迭代轮数内都处理了1500个样本，但实验中随机梯度下降的一个迭代轮数耗时更多。这是因为随机梯度下降更频繁地更新了参数，而且一次处理单个观测值效率较低。

loss: 0.246, 0.102 sec/epoch

---

## 第 481 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.243, 0.003 sec/epoch 将批量大小减少到10，每个迭代轮数的时间都会增加，因为每批工作负载的执行效率变得更低。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[图像描述] part03_1222389351e20449c3f0d43190bc0a4e36a88e87275979f7325089c7a0a82387.jpg

A line chart plotting **loss** (y-axis) against **epoch** (x-axis). Visible labels/ticks: y-axis: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350; x-axis: 0.0, 0.5, 1.0, 1.5, 2.0. Gridlines are shown; there is no title or legend.

A single blue line starts near epoch 0.1 at loss ≈0.306, drops steeply to ≈0.250 by epoch 0.5, then remains nearly flat through epoch 1.0. It shows small fluctuations afterward: slight dips near epochs 1.2–1.5 (about 0.243–0.244), a small peak near 1.7 (about 0.252), and ends near 0.242 at epoch 2.0.

Technically, this represents a training-loss curve: rapid initial improvement followed by a plateau/slight instability, suggesting the model’s loss stabilizes around 0.24–0.25 over the shown epochs.

[图像描述] part03_763c49fd8e8c5e59e2830eec27fb9ddf005559d43c67504a1bde25f8f64b5376.jpg

Line graph titled only by axis labels: x-axis “epoch” (ticks 0.0, 0.5, 1.0, 1.5, 2.0) and y-axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350). A single blue curve shows training loss decreasing sharply from about 0.314 near epoch 0.15 to about 0.250 by epoch 0.4, then flattening and fluctuating slightly around 0.245–0.251 through epoch 2.0, ending near 0.245. Gray gridlines are visible; no legend or title. The chart represents a machine-learning training-loss curve over epochs, illustrating rapid initial improvement followed by convergence/plateau.

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.243, 0.013 sec/epoch 现在我们可以比较前四个实验的时间与损失。可以看出，尽管在处理的样本数方面，随机梯度下降的收敛速度快于梯度下降，但与梯度下降相比，它需要更多的时间来达到同样的损失，因为逐个样本来计算梯度并不那么有效。小批量随机梯度下降能够平衡收敛速度和计算效率。大小为10的小批量比随机梯度下降更有效；大小为100的小批量在运行时间上甚至优于梯度下降。

最后，当批量大小等于100时，我们使用小批量随机梯度下降进行优化。每个迭代轮数所需的时间比随机梯度下降和批量梯度下降所需的时间短。

mini1\_res = train\_sgd(.4, 100)

loss: 0.243, 0.003 sec/epoch



将批量大小减少到10，每个迭代轮数的时间都会增加，因为每批工作负载的执行效率变得更低。

mini2\_res = train\_sgd(.05, 10)

loss: 0.243, 0.013 sec/epoch

现在我们可以比较前四个实验的时间与损失。可以看出，尽管在处理的样本数方面，随机梯度下降的收敛速度快于梯度下降，但与梯度下降相比，它需要更多的时间来达到同样的损失，因为逐个样本来计算梯度并不那么有效。小批量随机梯度下降能够平衡收敛速度和计算效率。大小为10的小批量比随机梯度下降更有效；大小为100的小批量在运行时间上甚至优于梯度下降。

---

## 第 482 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11.5.5 简洁实现

[图像描述] part03_a8e3634ab0fc84b9b31c1cbb410f0007e980e3a6edf6a68eefa8b14ebb47112b.jpg

Line chart plotting training **loss** (y-axis, approx. 0.24–0.32) against **time (sec)** on a logarithmic x-axis from 10⁻² to 10¹. Legend entries: **gd** (blue solid), **sgd** (magenta dashed), **batch size=100** (green dash-dot), and **batch size=10** (red dotted). All curves trend downward toward loss ≈0.24–0.25. The red “batch size=10” curve drops quickly from ≈0.31 near 10⁻² sec with some fluctuation; the magenta “sgd” curve appears later near 10⁻¹ sec and falls sharply from above 0.32 before oscillating. The chart illustrates comparative convergence speed/stability of gradient-descent variants and batch sizes over wall-clock time.

11.5.5 简洁实现

下面用深度学习框架自带算法实现一个通用的训练函数，我们将在本章中其它小节使用它。



(continues on next page)

---

## 第 483 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 小结

[图像描述] part03_62835029179fa6ecc0111c2191abef74b19287b4a3e14e7170b16866d2adf9dc.jpg

A line plot with the y-axis labeled **“loss”** (ticks: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and the x-axis labeled **“epoch”** (ticks: 0, 1, 2, 3, 4). A blue training-loss curve starts above 0.350 near epoch 0.2, drops steeply to about 0.300 by epoch 0.4 and about 0.275 by epoch 0.55, reaches roughly 0.250 near epoch 1, then flattens around 0.245–0.248 through epoch 4, with minor fluctuations. The plot has gridlines but no title or legend. Technically, it shows a model’s loss decreasing rapidly during early training and then plateauing, indicating convergence/stable learning on the training set.

(continued from previous page)

下面使用这个训练函数，复现之前的实验。

小结

·由于减少了深度学习框架的额外开销，使用更好的内存定位以及CPU和GPU上的缓存，向量化使代码更加高效。

·随机梯度下降的“统计效率”与大批量一次处理数据的“计算效率”之间存在权衡。小批量随机梯度下降提供了两全其美的答案：计算和统计效率。

· 在小批量随机梯度下降中，我们处理通过训练数据的随机排列获得的批量数据（即每个观测值只处理一次，但按随机顺序)。

·在训练期间降低学习率有助于训练。

• 一般来说，小批量随机梯度下降比随机梯度下降和梯度下降的速度快，收敛风险较小。

---

## 第 484 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { g } _ { t , t - 1 } = \partial _ { \mathbf { w } } \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } f ( \mathbf { x } _ { i } , \mathbf { w } _ { t - 1 } ) = \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } \mathbf { h } _ { i , t - 1 } .\tag{11.6.1}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { v } _ { t } = \beta \mathbf { v } _ { t - 1 } + \mathbf { g } _ { t , t - 1 }\tag{11.6.2}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { v } _ { t } = \beta ^ { 2 } \mathbf { v } _ { t - 2 } + \beta \mathbf { g } _ { t - 1 , t - 2 } + \mathbf { g } _ { t , t - 1 } = \ldots , = \sum _ { \tau = 0 } ^ { t - 1 } \beta ^ { \tau } \mathbf { g } _ { t - \tau , t - \tau - 1 } .\tag{11.6.3}
$$

练习

1. 修改批量大小和学习率，并观察目标函数值的下降率以及每个迭代轮数消耗的时间。

2. 将小批量随机梯度下降与实际从训练集中取样替换的变体进行比较。会看出什么？

3.一个邪恶的精灵在没通知你的情况下复制了你的数据集（即每个观测发生两次，数据集增加到原始大小的两倍，但没有人告诉你)。随机梯度下降、小批量随机梯度下降和梯度下降的表现将如何变化?Discussions133

11.6 动量法

在11.4节一节中，我们详述了如何执行随机梯度下降，即在只有嘈杂的梯度可用的情况下执行优化时会发生什么。

对于嘈杂的梯度，我们在选择学习率需要格外谨慎。如果衰减速度太快，收敛就会停滞。相反，如果太宽松，我们可能无法收敛到最优解。

11.6.1 基础

本节将探讨更有效的优化算法，尤其是针对实验中常见的某些类型的优化问题。

泄漏平均值

上一节中我们讨论了小批量随机梯度下降作为加速计算的手段。它也有很好的副作用，即平均梯度减小了方差。小批量随机梯度下降可以通过以下方式计算：

$$
\mathbf { g } _ { t , t - 1 } = \partial _ { \mathbf { w } } \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } f ( \mathbf { x } _ { i } ,

\mathbf { w } _ { t - 1 } ) = \frac { 1 } { | \mathcal { B } _ { t } | } \sum _ { i \in \mathcal { B } _ { t } } \mathbf { h } _ { i , t - 1 } .\tag{11.6.1}
$$

为了保持记法简单，在这里我们使用 $\mathbf { h } _ { i , t - 1 } = \partial _ { \mathbf { w } } f ( \mathbf { x } _ { i } , \mathbf { w } _ { t - 1 } )$ 作为样本i的随机梯度下降，使用时间t-1时更新的权重t－1。如果我们能够从方差减少的影响中受益，甚至超过小批量上的梯度平均值，那很不错。完成这项任务的一种选择是用泄漏平均值（leaky average）取代梯度计算：

$$
\mathbf { v } _ { t } = \beta \mathbf { v } _ { t - 1 } + \mathbf { g } _ { t ,

t - 1 }\tag{11.6.2}
$$

其中 $\vert \beta \in \left( 0 , 1 \right)$ 。这有效地将瞬时梯度替换为多个“过去”梯度的平均值。v被称为动量（momentum)，它累加了过去的梯度。为了更详细地解释，让我们递归地将 $\mathbf { v } _ { t }$ 扩展到

$$
\mathbf { v } _ { t } = \beta ^ { 2 } \mathbf { v } _ { t - 2 } + \beta \mathbf { g } _ { t - 1 , t - 2 } + \mathbf { g } _ { t , t - 1 } = \ldots , = \sum _ { \tau = 0 } ^ { t - 1 } \beta ^ { \tau } \mathbf { g } _ { t - \tau , t - \tau - 1 } .\tag{11.6.

t - \tau - 1 } .\tag{11.6.3}
$$

其中，较大的β相当于长期平均值，而较小的β相对于梯度法只是略有修 $\overline { { \mathrm { { L E } } } } _ { \circ }$ 新的梯度替换不再指向特定实例下降最陡的方向，而是指向过去梯度的加权平均值的方向。这使我们能够实现对单批量计算平均值的大部分好处，而不产生实际计算其梯度的代价。

133 https://discuss.d21.ai/t/4325

---

## 第 485 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 } .\tag{11.6.4}
$$

上述推理构成了“加速”梯度方法的基础，例如具有动量的梯度。在优化问题条件不佳的情况下（例如，有些方向的进展比其他方向慢得多，类似狭窄的峡谷)，“加速”梯度还额外享受更有效的好处。此外，它们允许我们对随后的梯度计算平均值，以获得更稳定的下降方向。诚然，即使是对于无噪声凸问题，加速度这方面也是动量如此起效的关键原因之一。

正如人们所期望的，由于其功效，动量是深度学习及其后优化中一个深入研究的主题。例如，请参阅文章134观看深入分析和互动动画。动量是由(Polyak,1964)提出的。(Nesterov,2018)在凸优化的背景下进行了详细的理论讨论。

动量是由(Polyak,1964)提出的。(Nesterov,2018)在凸优化的背景下进行了详细的理论讨论。长期以来，深度学习的动量一直被认为是有益的。有关实例的详细信息，请参阅(Sutskeveretal., 2013)的讨论。

条件不佳的问题

为了更好地了解动量法的几何属性，我们复习一下梯度下降，尽管它的目标函数明显不那么令人愉快。回想我们在11.3节中使用了 $f ( \mathbf { x } ) = x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 }$ ，即中度扭曲的椭球目标。我们通过向 $| x _ { 1 }$ 方向伸展它来进一步扭曲这个函数

$$
f ( \mathbf { x } ) = 0 .

我们通过向 $| x _ { 1 }$ 方向伸展它来进一步扭曲这个函数

$$
f ( \mathbf { x } ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x _ { 2 } ^ { 2 } .\tag{11.6.4}
$$

与之前一样，f在(0,0)有最小值，该函数在 $x _ { 1 }$ 的方向上非常平坦。让我们看看在这个新函数上执行梯度下降时会发生什么。





134https://distill.pub/2017/momentum/%20:cite:%60Goh.2017%60

---

## 第 486 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 动量法

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { v } _ { t }  \beta \mathbf { v } _ { t - 1 } + \mathbf { g } _ { t , t - 1 } , } \\
 & { } \\
 & { \mathbf { x } _ { t }  \mathbf { x } _ { t - 1 } - \eta _ { t } \mathbf { v } _ { t } . } \end{array}\tag{11.6.5}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 467 从构造来看， $x _ { 2 }$ 方向的梯度比水平 $x _ { 1 }$ 方向的梯度大得多，变化也快得多。因此，我们陷入两难：如果选择较小的学习率，我们会确保解不会在 $x _ { 2 }$ 方向发散，但要承受在 $x _ { 1 }$ 方向的缓慢收敛。

[图像描述] part03_1b74ce2f25a8ede6af85942a205a5e3c02ed6142723f3b5c774533fe239109c3.jpg

A 2D plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **−1000, 0, 1000** on x2. A blue horizontal line marks **x2 = 0**. Orange circular markers connected by orange lines show sampled values: they lie near **x2 = 0** for x1 less than roughly −1.5, then oscillate with rapidly increasing amplitude as x1 approaches about −0.5, with peaks exceeding +1000 and dropping below −1000. No title or legend is present. The plot suggests numerical instability, divergence, or singular behavior near x1 ≈ −0.5, but the exact function is not identified.

[图像描述] part03_c595d8a83c37373561228b722441434b98858687f91b4efa61f84f62ac9f6b83.jpg

A 2D plot with horizontal axis labeled “x1” and vertical axis labeled “x2.” Tick labels are −4, −2, 0 on x1 and −3, −2, −1, 0, 1 on x2. The background shows several smooth blue curves, roughly hyperbola-like level sets or contours. An orange polyline connects orange dot markers, starting near (−5.5, −2), zigzagging upward and downward with decreasing amplitude, then flattening into closely spaced dots along x2 ≈ 0 from about x1 = −3 to −1. No title, legend, or equations are visible. The image appears to illustrate an iterative numerical/optimization trajectory converging over contour curves, useful for explaining convergence behavior, but the specific method is not labeled.

相反，如果学习率较高，我们 $\not \Eup x _ { 1 }$ 方向上进展很快，但 $\not \equiv x _ { 2 }$ 方向将会发散。下面的例子说明 $\vec { \textbf { J } }$ 即使学习率从0.4略微提高到0.6，也会发生变化。 $x _ { 1 }$ 方向上的收敛有所改善，但整体来看解的质量更差了。

从构造来看， $x _ { 2 }$ 方向的梯度比水平 $x _ { 1 }$ 方向的梯度大得多，变化也快得多。因此，我们陷入两难：如果选择较小的学习率，我们会确保解不会在 $x _ { 2 }$ 方向发散，但要承受在 $x _ { 1 }$ 方向的缓慢收敛。相反，如果学习率较高，我们 $\not \Eup x _ { 1 }$ 方向上进展很快，但 $\not \equiv x _ { 2 }$ 方向将会发散。下面的例子说明 $\vec { \textbf { J } }$ 即使学习率从0.4略微提高到0.6，也会发生变化。 $x _ { 1 }$ 方向上的收敛有所改善，但整体来看解的质量更差了。





动量法

动量法（momentum）使我们能够解决上面描述的梯度下降问题。

动量法

动量法（momentum）使我们能够解决上面描述的梯度下降问题。观察上面的优化轨迹，我们可能会直觉到计算过去的平均梯度效果会很好。毕竟， $\not \Eup x _ { 1 }$ 方向上，这将聚合非常对齐的梯度，从而增加我们在每一步中覆盖的距离。相反，在梯度振荡的 $x _ { 2 }$ 方向，由于相互抵消了对方的振荡，聚合梯度将减小步长大小。使用 $\mathbf { v } _ { t }$ 而不是梯度 $\scriptstyle \mathbf { g } _ { t }$ 可以生成以下更新等式：

$$
\begin{array} { r l } & { \mathbf { v } _ { t }  \beta \mathbf { v } _ { t - 1 } + \mathbf { g } _ { t , t - 1 } ,

t - 1 } , } \\
 & { } \\
 & { \mathbf { x } _ { t }  \mathbf { x } _ { t - 1 } - \eta _ { t } \mathbf { v } _ { t } . } \end{array}\tag{11.6.5}
$$

---

## 第 487 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 正如所见，尽管学习率与我们以前使用的相同，动量法仍然很好地收敛了。让我们看看当降低动量参数时会发生什么。将其减半至β=0.25会导致一条几乎没有收敛的轨迹。尽管如此，它比没有动量时解将会发散要好得多。

[图像描述] part03_fdaab53c1358fadca0e461e728d67faff48cb78767670cea73e502224414bd5a.jpg

Plot with horizontal axis labeled **x1** (ticks −4, −2, 0) and vertical axis labeled **x2** (ticks −2, 0, 2). No title, legend, or other text is visible. The main visual elements are several unlabeled blue contour-like curves and an orange zigzag path connecting circular markers. The orange path starts near (−5, −2), spikes up to about (−4.5, 2.8), then oscillates with decreasing amplitude toward approximately (0, 0). Educational/technical meaning: a 2D contour plot with an iterative optimization trajectory, where orange dots and lines likely represent successive parameter updates moving toward a minimum; the zigzagging suggests instability or oscillation.

请注意，对于β=0，我们恢复常规的梯度下降。在深入研究它的数学属性之前，让我们快速看一下算法在实验中的表现如何。





正如所见，尽管学习率与我们以前使用的相同，动量法仍然很好地收敛了。让我们看看当降低动量参数时会发生什么。将其减半至β=0.25会导致一条几乎没有收敛的轨迹。尽管如此，它比没有动量时解将会发散要好得多。

---

## 第 488 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 469 请注意，我们可以将动量法与随机梯度下降，特别是小批量随机梯度下降结合起来。唯一的变化是，在这种情况下，我们将梯度 $\mathbf { g } _ { t , t - 1 }$ 替换为 $\scriptstyle | { \bf g } _ { t } .$ 。为了方便起见，我们在时间t=0初始化 $\mathbf { \dot { v } } _ { 0 } = 0 _ { \circ }$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 470

[图像描述] part03_01004b4df64af48de947e4d2256b3f972d5e7b085551ae9198024e5e709608d8.jpg

Plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. Visible tick labels: x1 **-4, -2, 0**; x2 **-2, 0, 2**. No title or legend.

Blue curves cross the plot, including a paired upper/lower curve near the left side and several lower near-horizontal curves, representing contour/level sets of a 2D function.

Orange dots connected by lines form a zigzagging trajectory: it begins on the left near (-4.8, -2), jumps high near (-4.4, 2.8), then alternates up/down with decreasing amplitude and converges near the origin (0, 0). This illustrates an iterative optimization/search path on a 2D objective landscape, showing oscillatory convergence toward a stationary point.

[图像描述] part03_c7ba8077eb593070729a779dd7d5267a61ac8f2a1a41f89bcc1875efaace667e.jpg

A line chart showing four decaying curves. The horizontal axis is labeled **“time”** with ticks at 0, 10, 20, 30, and 40. The vertical axis is unlabeled and ranges from 0.0 to 1.0 in increments of 0.2.

A legend identifies the curves:
- **beta = 0.95** — blue
- **beta = 0.90** — orange
- **beta = 0.60** — green
- **beta = 0.00** — red

All curves begin at approximately 1.0 at time 0 and decay toward 0. The red curve (**beta = 0.00**) drops immediately to 0. The green curve decays quickly, approaching 0 near time 10. The orange and blue curves decay more slowly; the blue curve (**beta = 0.95**) is the slowest and remains highest at time 40. The chart illustrates how increasing beta produces a slower exponential decay over time.

请注意，我们可以将动量法与随机梯度下降，特别是小批量随机梯度下降结合起来。唯一的变化是，在这种情况下，我们将梯度 $\mathbf { g } _ { t , t - 1 }$ 替换为 $\scriptstyle | { \bf g } _ { t } .$ 。为了方便起见，我们在时间t=0初始化 $\mathbf { \dot { v } } _ { 0 } = 0 _ { \circ }$

有效样本权重

回想一下 $\begin{array} { r } { \mathbf { \dot { v } } _ { t } = \sum _ { \tau = 0 } ^ { t - 1 } \beta ^ { \tau } \mathbf { g } _ { t - \tau ,

t - \tau - 1 0 } } \end{array}$ 极限条件下， $\begin{array} { r } { \sum _ { \tau = 0 } ^ { \infty } \beta ^ { \tau } = \frac { 1 } { 1 - \beta } { \mathfrak { c } } } \end{array}$ ，换句话说，不同于在梯度下降或者随机梯度下降中取步长 $\eta ,$ 我们选取步长 $\frac { \eta } { 1 - \beta }$ ，同时处理潜在表现可能会更好的下降方向。这是集两种好处于一身的做法。为了说明β的不同选择的权重效果如何，请参考下面的图表。

---

## 第 489 页

11.6.2 实际实验

让我们来看看动量法在实验中是如何运作的。为此，我们需要一个更加可扩展的实现。

从零开始实现

相比于小批量随机梯度下降，动量方法需要维护一组辅助变量，即速度。它与梯度以及优化问题的变量具有相同的形状。在下面的实现中，我们称这些变量为states。





让我们看看它在实验中是如何运作的。

---

## 第 490 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.261, 0.013 sec/epoch 降低学习率进一步解决了任何非平滑优化问题的困难，将其设置为0.005会产生良好的收敛性能。

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 471 当我们将动量超参数momentum增加到0.9时，它相当于有效样本数量增加到 $\frac { 1 } { 1 - 0 . 9 } = 1 0 _ { \circ }$ 我们将学习率略微降至0.01，以确保可控。

[图像描述] part03_6c20a1aa58e45cd49229bea750b03f853635524a703a0f6a425d6c655b367a26.jpg

Line graph plotting **“loss”** on the y-axis against **“epoch”** on the x-axis. Visible axis labels: **loss**, **epoch**; y-axis ticks: **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; x-axis ticks: **0.0, 0.5, 1.0, 1.5, 2.0**. Gray gridlines are present.

A single blue line shows loss starting near **0.279** just after epoch 0, dropping sharply to about **0.254** near epoch 0.2. It then trends gradually downward to about **0.245** around epochs 0.6–0.7, fluctuates upward to about **0.256** near epoch 0.8, dips to about **0.245** near epoch 0.95, and continues fluctuating roughly between **0.245 and 0.26** through epoch 2.0, ending near **0.261**.

Technically, this depicts a model’s training loss over epochs, showing an initial rapid decrease followed by smaller oscillations around a low loss range. No legend or title is visible.

[图像描述] part03_ff03122794f66c98646a7fd41253149e24533d1c996ab8cf76482359db277b01.jpg

A line graph plotting training **loss** against **epoch**. The y-axis is labeled “loss” with tick marks at 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350. The x-axis is labeled “epoch” with ticks at 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve starts near/above 0.350 at the left, drops steeply to about 0.280–0.250 before epoch 0.5, then flattens around 0.245–0.250 through epoch 2.0, with minor fluctuations. Gray gridlines are visible. No title, legend, or logos appear. The chart illustrates a typical model-training loss curve: rapid improvement early, followed by plateau/convergence.

当我们将动量超参数momentum增加到0.9时，它相当于有效样本数量增加到 $\frac { 1 } { 1 - 0 . 9 } = 1 0 _ { \circ }$ 我们将学习率略微降至0.01，以确保可控。

train\_momentum(0.01, 0.9)

loss: 0.261, 0.013 sec/epoch



降低学习率进一步解决了任何非平滑优化问题的困难，将其设置为0.005会产生良好的收敛性能。

train\_momentum(0.005, 0.9)

---

## 第 491 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 11. 优化算法 简洁实现

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: loss: 0.247, 0.012 sec/epoch 11.6. 动量法

[图像描述] part03_1b727ba9c844b65db9ce5bef1ddebc76b848014db4a5e5bc34b515067e236b0c.jpg

A line graph plots model “loss” on the y-axis against “epoch” on the x-axis. Y-axis ticks are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; x-axis ticks are 0.0, 0.5, 1.0, 1.5, and 2.0. A gray grid and black border surround the plot. The blue loss curve starts above 0.350 near epoch 0, drops steeply to about 0.270 by epoch 0.25 and about 0.250 by epoch 0.4, then remains nearly flat with small fluctuations around 0.245–0.250 through epoch 2.0. There is no title or legend. Technically, this is a typical training-loss curve showing rapid initial improvement followed by convergence/plateau, useful for indicating learning progress over epochs.

[图像描述] part03_25cc72b782630c8aa854a85524cd80f3a9039f011629e755f825e96df10b5cca.jpg

A line chart titled only by axis labels: the vertical axis is labeled **“loss”** and the horizontal axis **“epoch.”** The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; the x-axis ticks are **0, 1, 2, 3, 4**. A single blue line shows training loss across epochs, starting near 0.270 just after epoch 0, dropping toward ~0.247, then fluctuating mostly between about 0.245 and 0.263, with a later peak near 0.262 before ending near 0.250 at epoch 4. A light gray grid is visible.

Technically, this represents a model’s loss over training epochs. The loss does not show a strong sustained downward trend; instead, it oscillates around ~0.25, suggesting a plateau with noisy epoch-to-epoch variation.

简洁实现

由于深度学习框架中的优化求解器早已构建了动量法，设置匹配参数会产生非常类似的轨迹。



loss: 0.247, 0.012 sec/epoch

---

## 第 492 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\mathbf { z } _ { t } = \mathbf { z } _ { t - 1 } - \mathbf { \Delta } \mathbf { \Lambda } \mathbf { z } _ { t - 1 } = ( \mathbf { I } - \mathbf { \Lambda } \mathbf { \Lambda } ) \mathbf { z } _ { t - 1 } .\tag{11.6.9}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
x _ { t + 1 } = x _ { t } - \eta \lambda x _ { t } = ( 1 - \eta \lambda ) x _ { t } .\tag{11.6.11}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
h ( { \bf x } ) = \frac { 1 } { 2 } ( { \bf x } - { \bf Q } ^ { - 1 } { \bf c } ) ^ { \top } { \bf Q } ( { \bf x } - { \bf Q } ^ { - 1 } { \bf c } ) + b - \frac { 1 } { 2 } { \bf c } ^ { \top } { \bf Q } ^ { - 1 } { \bf c } .\tag{11.6.7}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
h ( \mathbf { x } ) = \frac { 1 } { 2 } \mathbf { x } ^ { \top } \mathbf { 0 } \mathbf { x } + \mathbf { x } ^ { \top } \mathbf { c } + b .\tag{11.6.6}
$$

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
h ( \mathbf { z } ) = \frac { 1 } { 2 } \mathbf { z } ^ { \top } \mathbf { A } \mathbf { z } + b ^ { \prime } .\tag{11.6.8}
$$

(z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r l } & { \mathbf { v } _ { t } = \beta \mathbf { v } _ { t - 1 } + \Lambda \mathbf { z } _ { t - 1 } } \\
 & { \mathbf { z } _ { t } = \mathbf { z } _ { t - 1 } - \eta \left( \beta \mathbf { v } _ { t - 1 } + \Lambda \mathbf { z } _ { t - 1 } \right) } \\
 & { \quad \quad = ( \mathbf { I } - \eta \mathbf { \Lambda } ) \mathbf { z } _ { t - 1 } - \eta \beta \mathbf { v } _ { t - 1 } . } \end{array}\tag{11.6.10}
$$

11.6.3 理论分析

$f ( x ) = 0 . 1 x _ { 1 } ^ { 2 } + 2 x$ 2的2D示例似乎相当牵强。下面我们将看到，它在实际生活中非常具有代表性，至少最小化凸二次目标函数的情况下是如此。

二次凸函数

考虑这个函数

$$
h ( \mathbf { x } ) = \frac { 1 } { 2 } \mathbf { x } ^ { \top } \mathbf { 0 } \mathbf { x } + \mathbf { x } ^ { \top } \mathbf { c } + b .\tag{11.6.6}
$$

这是一个普通的二次函数。对于正定矩阵 $\mathbf { \partial } \cdot \mathbf { Q } \succ 0 .$ ，即对于具有正特征值的矩阵，有最小化器为 $\begin{array} { r } { | \mathbf { x } ^ { * } = - \mathbf { Q } ^ { - 1 } \mathbf { c } ,

} \end{array}$ 最小值为 $| b - \textstyle { \frac { 1 } { 2 } } \mathbf { c } ^ { \top } \mathbf { Q } ^ { - 1 } \mathbf { c }$ 因此我们可以将h重写为

$$
h ( { \bf x } ) = \frac { 1 } { 2 } ( { \bf x } - { \bf Q } ^ { - 1 } { \bf c } ) ^ { \top } { \bf Q } ( { \bf x } - { \bf Q } ^ { - 1 } { \bf c } ) + b - \frac { 1 } { 2 } { \bf c } ^ { \top } { \bf Q } ^ { - 1 } { \bf c } .\tag{11.6.7}
$$

梯度由 $\partial _ { \mathbf { x } } f ( \mathbf { x } ) = \mathbf { Q } ( \mathbf { x } - \mathbf { Q } ^ { - 1 } \mathbf { c } )$ 给出。也就是说，它是由x和最小化器之间的距离乘以Q所得出的。

也就是说，它是由x和最小化器之间的距离乘以Q所得出的。因此，动量法还是 ${ \bf Q } ( { \bf x } _ { t } - { \bf Q } ^ { - 1 } { \bf c } )$ 的线性组合。

因此，动量法还是 ${ \bf Q } ( { \bf x } _ { t } - { \bf Q } ^ { - 1 } { \bf c } )$ 的线性组合。

由于Q是正定的，因此可以通过 $\mathbf { Q } = \mathbf { 0 } ^ { \top } \mathbf { \Lambda } \mathbf { \Lambda } \mathbf { \Lambda } \mathbf { 0 }$ 分解为正交（旋转）矩阵0和正特征值的对角矩阵 $\mathbf { A } _ { \circ }$ 这使我们能够将变量从x更改为 $\mathbf { z } : = \mathbf { 0 } ( \mathbf { x } - \mathbf { Q } ^ { - 1 } \mathbf { c } )$ ，以获得一个非常简化的表达式：

$$
h ( \mathbf { z } ) = \frac { 1 } { 2 } \mathbf { z } ^ { \top } \mathbf { A } \mathbf { z } + b ^ { \prime } .\tag{11.6.

\tag{11.6.8}
$$

这里 $\begin{array} { r } { { \bf \nabla } b ^ { \prime } = b - \frac { 1 } { 2 } { \bf c } ^ { \top } { \bf Q } ^ { - 1 } { \bf c } _ { \mathrm { c } } } \end{array}$ 由 $\mathbf { \mathcal { F } 0 } \mathbf { \xi }$ 只是一个正交矩阵，因此不会真正意义上扰动梯度。以z表示的梯度下降变成

$$
\mathbf { z } _ { t } = \mathbf { z } _ { t - 1 } - \mathbf { \Delta } \mathbf { \Lambda } \mathbf { z } _ { t - 1 } = ( \mathbf { I } - \mathbf { \Lambda } \mathbf { \Lambda } ) \mathbf { z } _ { t - 1 } .\tag{11.6.9}
$$

这个表达式中的重要事实是梯度下降在不同的特征空间之间不会混合。

\tag{11.6.9}
$$

这个表达式中的重要事实是梯度下降在不同的特征空间之间不会混合。也就是说，如果用Q的特征系统来表示，优化问题是以逐坐标顺序的方式进行的。这在动量法中也适用。

$$
\begin{array} { r l } & { \mathbf { v } _ { t } = \beta \mathbf { v } _ { t - 1 } + \Lambda \mathbf { z } _ { t - 1 } } \\
 & { \mathbf { z } _ { t } = \mathbf { z } _ { t - 1 } - \eta \left( \beta \mathbf { v } _ { t - 1 } + \Lambda \mathbf { z } _ { t - 1 } \right) } \\
 & { \quad \quad = ( \mathbf { I } - \eta \mathbf { \Lambda } ) \mathbf { z } _ { t - 1 } - \eta \beta \mathbf { v } _ { t - 1 } . } \end{array}\tag{11.6.

} \end{array}\tag{11.6.10}
$$

在这样做的过程中，我们只是证明了以下定理：带有和带有不凸二次函数动量的梯度下降，可以分解为朝二次矩阵特征向量方向坐标顺序的优化。

标量函数

鉴于上述结果，让我们看看当我们最小化函数 $\textstyle f ( x ) = { \frac { \lambda } { 2 } } x ^ { 2 }$ 时会发生什么。对于梯度下降我们有

$$
x _ { t + 1 } = x _ { t } - \eta \lambda x _ { t } = ( 1 - \eta \lambda ) x _ { t } .\tag{11.6.

\tag{11.6.11}
$$

每 $| 1 - \eta \lambda | < 1$ 时，这种优化以指数速度收敛，因为在t步之后我们可以得到 $x _ { t } = ( 1 - \eta \lambda ) ^ { t } x _ { 0 \circ }$ 这显示了在我们将学习率η提高到 $\eta \lambda = 1$ 之前，收敛率最初是如何提高的。超过该数值之后，梯度开始发散，对于ηλ>2而言，优化问题将会发散。

---

## 第 493 页

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 为了分析动量的收敛情况，我们首先用两个标量重写更新方程：一个用于x，另一个用于动量 $v _ { \circ }$ 这产生了：

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { r } { \bigg [ v _ { t + 1 } \bigg ] = \left[ \begin{array} { c c } { \beta } & { \lambda } \\
 { - \eta \beta } & { ( 1 - \eta \lambda ) } \end{array} \right] \left[ \begin{array} { c } { v _ { t } } \\
 { x _ { t } } \end{array} \right] = \mathbf { R } ( \beta , \eta , \lambda ) \left[ \begin{array} { c } { v _ { t } } \\
 { x _ { t } } \end{array} \right] . }

[图像描述] part03_6df46a20d40696e04d8c8c16f4853eb33fedd59c92d821e2c29244f11daa23fd.jpg

Line chart with x-axis labeled **“time”** (0.0–17.5, extending near 20) and an unlabeled y-axis with ticks from **−0.75 to 1.00**. Legend entries: **“lambda = 0.10”** (blue), **“lambda = 1.00”** (orange), **“lambda = 10.00”** (green), and **“lambda = 19.00”** (red).

All curves start near y=1.00. The blue curve decays very slowly and nearly linearly; the orange curve decays smoothly and monotonically; the green curve drops rapidly to zero and stays flat; the red curve oscillates between positive and negative values with decreasing amplitude, crossing zero repeatedly. The chart appears to illustrate how the parameter lambda affects a decay process, with larger lambda producing faster decay and, for lambda=19.00, nonphysical/oscillatory behavior consistent with numerical instability in a fixed-step solver. Visible text includes the axis label **time** and legend labels **lambda = 0.10, 1.00, 10.00, 19.00**.

\end{array}\tag{11.6.12}
$$

为了分析动量的收敛情况，我们首先用两个标量重写更新方程：一个用于x，另一个用于动量 $v _ { \circ }$ 这产生了：

$$
\begin{array} { r } { \bigg [ v _ { t + 1 } \bigg ] = \left[ \begin{array} { c c } { \beta } & { \lambda } \\
 { - \eta \beta } & { ( 1 - \eta \lambda ) } \end{array} \right] \left[ \begin{array} { c } { v _ { t } } \\
 { x _ { t } } \end{array} \right] = \mathbf { R } ( \beta , \eta , \lambda ) \left[ \begin{array} { c } { v _ { t } } \\
 { x _ { t } } \end{array} \right] . } \end{array}\tag{11.6.12}
$$

我们用R来表示 $2 \times 2$ 管理的收敛表现。在t步之后，最初的值 $[ v _ { 0 } , x _ { 0 } ]$ 变为 $\mathbb { R } ( \beta , \eta ,

在t步之后，最初的值 $[ v _ { 0 } , x _ { 0 } ]$ 变为 $\mathbb { R } ( \beta , \eta , \lambda ) ^ { t } [ v _ { 0 } , x _ { 0 } ] _ { \mathfrak { c } }$ 。因此，收敛速度是由R的特征值决定的。请参阅文章135(Goh, 2017)了解精彩动画。请参阅(Flammarion and Bach, 2015)了解详细分析。简而言之，当0 $< \eta \lambda < 2 + 2 \lambda$ 3时动量收敛。与梯度下降的 $) < \eta \lambda <$ 2相比，这是更大范围的可行参数。另外，一般而言较大值的β是可取的。

小结

· 动量法用过去梯度的平均值来替换梯度，这大大加快了收敛速度。

小结

· 动量法用过去梯度的平均值来替换梯度，这大大加快了收敛速度。

·对于无噪声梯度下降和嘈杂随机梯度下降，动量法都是可取的。

· 动量法可以防止在随机梯度下降的优化过程停滞的问题。

·由于对过去的数据进行了指数降权，有效梯度数为 $\frac { 1 } { 1 - \beta } { \mathfrak { e } }$

135 https://distill.pub/2017/momentum/
