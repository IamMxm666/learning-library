# 深度学习入门：基于Python的理论与实现 (斋藤康毅)

> 来源文件：`深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 3/3 部分

---

## 第 297 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 步骤2 $$
- { \frac { t _ { 1 } } { y _ { 1 } } } \exp ( a _ { 1 } ) = - t _ { 1 } { \frac { S } { \exp ( a _ { 1 } ) } } \exp ( a _ { 1 } ) = - t _ { 1 } S
$$

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
- { \frac { t _ { 1 } } { y _ { 1 } } } \exp ( a _ { 1 } ) = - t _ { 1 } { \frac { S } { \exp ( a _ { 1 } ) } } \exp ( a _ { 1 } ) = - t _ { 1 } S
$$

[图像描述] part02_90fcef9e10bdf3f0f11c5a262759f930d36451bdf768f030bead55bec49d4bcc.jpg

The image is a computational graph for a three-input softmax/normalized-exponential operation, showing both forward computation and backward gradient flow. Forward pass: inputs \(a_1,a_2,a_3\) pass through “exp” nodes labeled \(\exp(a_1),\exp(a_2),\exp(a_3)\); a plus node computes \(S=\exp(a_1)+\exp(a_2)+\exp(a_3)\); division/multiplication nodes produce \(y_1=\frac{\exp(a_1)}{S}\), \(y_2=\frac{\exp(a_2)}{S}\), and \(y_3=\frac{\exp(a_3)}{S}\). Visible labels include \(a_1,a_2,a_3\), \(S\), \(\exp(a_i)\), \(1/S\), \(y_i\), and backward-pass terms \(-\frac{t_1}{y_1},-\frac{t_2}{y_2},-\frac{t_3}{y_3}\) plus diagonal labels \(-t_1S,-t_2S,-t_3S\). The thick arrows indicate reverse-mode differentiation/backpropagation through the softmax normalization.

步骤2



$$
- { \frac { t _ { 1 } } { y _ { 1 } } } \exp ( a _ { 1 } ) = - t _ { 1 } { \frac { S } { \exp ( a _ { 1 } ) } } \exp ( a _ { 1 } ) = - t _ { 1 } S
$$

“×”节点将正向传播的值翻转后相乘。这个过程中会进行下面的计算。

(A.3)

---

## 第 298 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 步骤3 正向传播时若有分支流出，则反向传播时它们的反向传播的值会相加。因此，这里分成了三支的反向传播的值 $( - t _ { 1 } S , - t _ { 2 } S , - t _ { 3 } S )$ 会被求和。然后，还要对这个相加后的值进行“/”节点的反向传播，结果为 $\textstyle { \frac { 1 } { S } } ( t _ { 1 } + t _ { 2 } + t _ { 3 } )$ 这里， $( t _ { 1 } , t _ { 2 } ,

[图像描述] part02_b5ccc7c4ce9a0ae71df7eba131613d9dc6a0f4bb9fb056b192aee0993ba967f6.jpg

This is a computational graph for a softmax-style normalization of three inputs. Three horizontal input lines labeled \(a_1,a_2,a_3\) feed circular “exp” nodes producing \(\exp(a_1),\exp(a_2),\exp(a_3)\). These converge at a “+” node labeled  
\(S=\exp(a_1)+\exp(a_2)+\exp(a_3)\).  
A division node labeled “/” produces \(1/S\), and three multiplication “×” nodes output  
\(y_1=\exp(a_1)/S\), \(y_2=\exp(a_2)/S\), \(y_3=\exp(a_3)/S\).  
Diagonal arrows show forward and backward messages, including \(1/S\) and derivative terms involving \(t_1,t_2,t_3\), such as \(t_i/S\), \(-t_i/S\), and \(t_i/y_i\). The diagram illustrates reverse-mode differentiation/backpropagation through a softmax computation.

t _ { 2 } , t _ { 3 } )$ 是教师标签，也是one-hot向量。one-hot向量意味着 $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 中只有一个元素是1，其余都是 $0 _ { \circ }$ 因此， $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 的和为1。

步骤3



正向传播时若有分支流出，则反向传播时它们的反向传播的值会相加。因此，这里分成了三支的反向传播的值 $( - t _ { 1 } S , - t _ { 2 } S , - t _ { 3 } S )$ 会被求和。然后，还要对这个相加后的值进行“/”节点的反向传播，结果为 $\textstyle { \frac { 1 } { S } } ( t _ { 1 } + t _ { 2 } + t _ { 3 } )$ 这里， $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 是教师标签，也是one-hot向量。one-hot向量意味着 $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 中只有一个元素是1，其余都是 $0 _ { \circ }$ 因此， $( t _ { 1 } , t _ { 2 } , t _ { 3 } )$ 的和为1。

---

## 第 299 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 步骤4 274

[图像描述] part02_6a69e4f0c718badbff64b3bfbe1cd2a73293bc59178729bfde5439715a5f803d.jpg

The image is a computational graph (block diagram) for a **softmax** function and its backpropagation, likely combined with cross-entropy loss.

Visible labels include:
- Inputs: **a₁, a₂, a₃**
- **exp** nodes producing **exp(a₁), exp(a₂), exp(a₃)**
- Sum node with **S = exp(a₁) + exp(a₂) + exp(a₃)**
- Division node and **×** nodes
- Outputs: **y₁ = exp(a₁)/S**, **y₂ = exp(a₂)/S**, **y₃ = exp(a₃)/S**
- Backward/derivative labels such as **1/S**, **−1/S**, **−t₁/y₁**, **−t₂/y₂**, **−t₃/y₃**, and **−t₃S**

The diagram shows both the forward softmax computation and gradient flow for training, illustrating how exponentials, normalization by the sum S, and output gradients are connected in a neural-network computation graph.

步骤4

---

## 第 300 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 步骤5 “×”节点将值翻转后相乘。这里，式子变形时使用了 $\begin{array} { r } { y _ { 1 } = \frac { \exp ( a _ { 1 } ) } { S } \mathrm { { c } } } \end{array}$

[图像描述] part02_7ad0c976b0068e56087d0d4557501a6b6c04639931b2feecdb593c4d7ed1561a.jpg

This is a computational graph for a 3-class softmax function and its backward pass. Inputs **a₁, a₂, a₃** enter **exp** nodes, producing **exp(a₁), exp(a₂), exp(a₃)**. A top **+** node computes **S = exp(a₁) + exp(a₂) + exp(a₃)**. A **/** reciprocal node supplies **1/S** to three **×** nodes, which compute **y₁ = exp(a₁)/S** and analogous outputs for a₂, a₃.

Visible labels/OCR include: **a₁, a₂, a₃; exp; exp(a₁), exp(a₂), exp(a₃); S; +; /; ×; 1/S; y₁; t₁, t₂, t₃;** and gradient terms such as **−t₁/y₁, −t₂/y₂, −t₃/y₃, −t₁/(y₁S) = −t₁/exp(a₁), −t₂S, −t₃S**. The diagram illustrates forward softmax evaluation and reverse-mode gradient flow, with **tᵢ** likely cross-entropy targets.

步骤5



“×”节点将值翻转后相乘。这里，式子变形时使用了 $\begin{array} { r } { y _ { 1 } = \frac { \exp ( a _ { 1 } ) } { S } \mathrm { { c } } } \end{array}$

---

## 第 301 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 步骤6 “exp”节点中有下面的关系式成立。

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: $$
\begin{array} { l } { y = \exp ( x ) } \\
 { \displaystyle { \frac { \partial y } { \partial x } } = \exp ( x ) } \end{array}\tag{A.4}
$$

[图像描述] part02_0bfe4554d2bc7aab5aed00f85b33b51b6b2f59e155fae9cbce37552b1dd635c1.jpg

Computation graph for a 3-class softmax/cross-entropy network, showing both forward and backward passes. Inputs **a₁, a₂, a₃** enter **exp** nodes producing **exp(a₁), exp(a₂), exp(a₃)**. A **+** node forms  
**S = exp(a₁) + exp(a₂) + exp(a₃)**. A **/** node supplies **1/S**, and multiplication nodes produce the probabilities  
**y₁ = exp(a₁)/S, y₂ = exp(a₂)/S, y₃ = exp(a₃)/S**. Target/loss terms **t₁, t₂, t₃** appear on the backward arrows, with labels such as **exp(a₁)/S − t₁ = y₁ − t₁**, **t₁/y₁**, **−t₁S, −t₂S, −t₃S**, and **1/S**. The diagram illustrates softmax normalization and gradient flow used in backpropagation for cross-entropy or similar loss.

步骤6



“exp”节点中有下面的关系式成立。

$$
\begin{array} { l } { y = \exp ( x ) } \\
 { \displaystyle { \frac { \partial y } { \partial x } } = \exp ( x ) } \end{array}\tag{A.4}
$$

根据这个式子，向两个分支的输入和乘以 $\exp ( a _ { 1 } )$ 后的值就是我们要求的反向传播。用式子写出来的话，就是 $\begin{array} { r } { \left( \frac { 1 } { S } - \frac { t _ { 1 } } { \exp ( a _ { 1 } ) } \right) \exp ( a _ { 1 } ) } \end{array}$ ，整理之后为$y _ { 1 } - t _ { 1 0 }$ 综上，我们推导出，正向传播时输入是 $a _ { 1 }$ 的节点，它的反向传播是$y _ { 1 } - t _ { 1 \mathrm { c } }$ 剩下的 $a _ { 2 } ,

\ a _ { 3 }$ 也可以按照相同的步骤求出来(结果分别为 $y _ { 2 } - t _ { 2 }$ 和$y _ { 3 } - t _ { 3 } )$ 。此外，除了这里介绍的3类别分类外，对于n类别分类的情况，也可以推导出同样的结果。

---

## 第 302 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: 图 A-5 Softmax-with-Loss层的计算图
Context: 上面，我们画出了Softmax-with-Loss层的计算图的全部内容，并求了它的反向传播。未做省略的Softmax-with-Loss层的计算图如图A-5所示。 图A-5的计算图看上去很复杂，但是使用计算图逐个确认的话，求导(反向传播的步骤)也并没有那么复杂。

除了这里介绍的Softmax-with-Loss层，遇到其他看上去很难的层(如BatchNormalization层)时，请一定按照这里的步骤思考一下。相信会比只看数学式更容易理解。

A.3 小结

上面，我们画出了Softmax-with-Loss层的计算图的全部内容，并求了它的反向传播。未做省略的Softmax-with-Loss层的计算图如图A-5所示。

图 A-5 Softmax-with-Loss层的计算图

图A-5的计算图看上去很复杂，但是使用计算图逐个确认的话，求导(反向传播的步骤)也并没有那么复杂。除了这里介绍的Softmax-with-Loss层，遇到其他看上去很难的层(如BatchNormalization层)时，请一定按照这里的步骤思考一下。相信会比只看数学式更容易理解。

---

## 第 303 页

[Unsearchable PDF page 303]

---

## 第 304 页

参考文献

Python / NumPy

[1] Bill Lubanovic. Introducing Python①. O'Reilly Media, 2014.

[2] Wes McKinney. Python for Data Analysis®. O'Reilly Media.

[3] Scipy Lecture Notes.

计算图(误差反向传播法)

[4] Andrej Karpathy's blog "Hacker's guide to Neural Networks".

深度学习的在线课程(资料)

[5] CS231n: Convolutional Neural Networks for Visual Recognition.

参数的更新方法

[6] John Duchi, Elad Hazan, and Yoram Singer(2011): Adaptive Subgradient Methods for Online Learning and Stochastic Optimization.

①中文版名为《Python语言及其应用》，梁杰等译，人民邮电出版社2015年出版。——编者注

②中文版名为《利用Python进行数据分析》，唐学韬译，机械工业出版社2013年出版。——编者注

---

## 第 305 页

Journal of Machine Learning Research 12, Jul (2011), 2121 – 2159.
[7] Tieleman, T., & Hinton, G.(2012): Lecture 6.5—RMSProp: Divide the gradient by a running average of its recent magnitude. COURSERA: Neural Networks for Machine Learning.
[8] Diederik Kingma and Jimmy Ba.(2014): Adam: A Method for Stochastic Optimization. arXiv:1412.6980 [cs] (December 2014).

权重参数的初始值

[9] Xavier Glorot and Yoshua Bengio(2010): Understanding the difficulty of training deep feedforward neural networks. In Proceedings of the International Conference on Artificial Intelligence and Statistics (AISTATS2010). Society for Artificial Intelligence and Statistics.
[10] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun (2015): Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification. In 1026 – 1034.

Batch Normalization / Dropout

[11] Sergey Ioffe and Christian Szegedy(2015): Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift. arXiv:1502.03167 [cs] (February 2015).

arXiv:1502.03167 [cs] (February 2015).
[12] Dmytro Mishkin and Jiri Matas(2015): All you need is a good init. arXiv:1511.06422 [cs] (November 2015).
[13] Frederik Kratzert's blog "Understanding the backward pass through Batch Normalization Layer".
[14] N. Srivastava, G. Hinton, A. Krizhevsky, I. Sutskever, and R. Salakhutdinov(2014): Dropout: A simple way to prevent neural

---

## 第 306 页

networks from overfitting. The Journal of Machine Learning Research, pages 1929 – 1958, 2014.

超参数的最优化

[15] James Bergstra and Yoshua Bengio (2012): Random Search for Hyper-Parameter Optimization. Journal of Machine Learning Research 13, Feb (2012), 281 − 305.
[16] Jasper Snoek, Hugo Larochelle, and Ryan P. Adams (2012): Practical Bayesian Optimization of Machine Learning Algorithms. In F. Pereira, C. J. C. Burges, L. Bottou, & K. Q. Weinberger, eds. Advances in Neural Information Processing Systems 25. Curran Associates, Inc., 2951-2959.

CNN的可视化

[17] Matthew D. Zeiler and Rob Fergus(2014): Visualizing and Understanding Convolutional Networks. In David Fleet, Tomas Pajdla, Bernt Schiele, & Tinne Tuytelaars, eds. Computer Vision – ECCV 2014. Lecture Notes in Computer Science. Springer International Publishing, 818 – 833.
[18] A. Mahendran and A. Vedaldi(2015): Understanding deep image representations by inverting them. In 2015 IEEE Conference on Computer Vision and Pattern Recognition (CVPR). 5188 – 5196.

In 2015 IEEE Conference on Computer Vision and Pattern Recognition (CVPR). 5188 – 5196.
[19] Donglai Wei, Bolei Zhou, Antonio Torralba, William T. Freeman (2015): mNeuron: A Matlab Plugin to Visualize Neurons from Deep Models.

---

## 第 307 页

具有代表性的网格

[20] Y. Lecun, L. Bottou, Y. Bengio, and P. Haffner (1998): Gradient-based learning applied to document recognition. Proceedings of the IEEE 86, 11 (November 1998), 2278 – 2324.
[21] Alex Krizhevsky, Ilya Sutskever, and Geoffrey E. Hinton(2012): ImageNet Classification with Deep Convolutional Neural Networks. In F. Pereira, C. J. C. Burges, L. Bottou, & K. Q. Weinberger, eds. Advances in Neural Information Processing Systems 25. Curran Associates, Inc., 1097 – 1105.
[22] Karen Simonyan and Andrew Zisserman(2014): Very Deep Convolutional Networks for Large-Scale Image Recognition. arXiv:1409.1556 [cs] (September 2014).
[23] Christian Szegedy et al(2015): Going Deeper With Convolutions. In The IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
[24] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun (2015): Deep Residual Learning for Image Recognition. arXiv:1512.03385 [cs] (December 2015).

arXiv:1512.03385 [cs] (December 2015).

数据集

[25] J. Deng, W. Dong, R. Socher, L.J. Li, Kai Li, and Li Fei-Fei (2009): ImageNet: A large-scale hierarchical image database. In IEEE Conference on Computer Vision and Pattern Recognition, 2009. CVPR 2009.248 -255.

---

## 第 308 页

计算的高速化

[26] Jia Yangqing (2014): Learning Semantic Image Representations at a Large Scale. PhD thesis, EECS Department, University of California, Berkeley, May 2014.
[27] NVIDIA blog "NVIDIA Propels Deep Learning with TITAN X, New DIGITS Training System and DevBox".
[28] Google Research Blog "Announcing TensorFlow 0.8 – now with distributed computing support!".
[29] Martín Abadi et al(2016): TensorFlow: Large-Scale Machine Learning on Heterogeneous Distributed Systems. arXiv:1603.04467 [cs] (March 2016).
[30] Suyog Gupta, Ankur Agrawal, Kailash Gopalakrishnan, and Pritish Narayanan(2015): Deep learning with limited numerical precision. CoRR, abs/1502.02551 392 (2015).
[31] Matthieu Courbariaux and Yoshua Bengio (2016): Binarized Neural Networks: Training Deep Neural Networks with Weights and Activations Constrained to +1 or -1. arXiv preprint arXiv:1602.02830 (2016).

MNIST数据集识别精度排行榜及最高精度的方法

[32] Rodrigo Benenson's blog "Classification datasets results".

MNIST数据集识别精度排行榜及最高精度的方法

[32] Rodrigo Benenson's blog "Classification datasets results".
[33] Li Wan, Matthew Zeiler, Sixin Zhang, Yann L. Cun, and Rob Fergus (2013): Regularization of Neural Networks using DropConnect. In Sanjoy Dasgupta & David McAllester, eds. Proceedings of the 30th International Conference on Machine Learning (ICML2013). JMLR Workshop and Conference Proceedings, 1058 – 1066.

---

## 第 309 页

深度学习的应用

[34] Visual Object Classes Challenge 2012 VO(2012).
[35] Ross Girshick, Jeff Donahue, Trevor Darrell, and Jitendra Malik (2014): Rich Feature Hierarchies for Accurate Object Detection and Semantic Segmentation. In 580 – 587.
[36] Shaoqing Ren, Kaiming He, Ross Girshick, and Jian Sun (2015): Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks. In C. Cortes, N. D. Lawrence, D. D. Lee, M. Sugiyama, & R. Garnett, eds. Advances in Neural Information Processing Systems 28. Curran Associates, Inc., 91 – 99.
[37] Jonathan Long, Evan Shelhamer, and Trevor Darrell(2015): Fully Convolutional Networks for Semantic Segmentation. In The IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
[38] Oriol Vinyals, Alexander Toshev, Samy Bengio, and Dumitru Erhan (2015): Show and Tell: A Neural Image Caption Generator. In The IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
[39] Leon A. Gatys, Alexander S. Ecker, and Matthias Bethge(2015): A Neural Algorithm of Artistic Style.

In The IEEE Conference on Computer Vision and Pattern Recognition (CVPR).
[39] Leon A. Gatys, Alexander S. Ecker, and Matthias Bethge(2015): A Neural Algorithm of Artistic Style. arXiv:1508.06576 [cs, q-bio] (August 2015).
[40] neural-style "Torch implementation of neural style algorithm".
[41] Alec Radford, Luke Metz, and Soumith Chintala(2015): Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks. arXiv:1511.06434 [cs] (November 2015).
[42] Vijay Badrinarayanan, Kendall, and Roberto Cipolla(2015): SegNet: A Deep Convolutional Encoder-Decoder Architecture for Image Segmentation. arXiv preprint arXiv:1511.00561 (2015).

---

## 第 310 页

[43] SegNet Demo page.
[44] Volodymyr Mnih et al(2015): Human-level control through deep reinforcement learning. Nature 518, 7540 (2015), 529 – 533.
[45] David Silver et al(2016): Mastering the game of Go with deep neural networks and tree search. Nature 529, 7587 (2016), 484 – 489.

---

## 第 311 页

Copyright ©2016 Koki Saitoh, O'Reilly Japan, Inc. All rights reserved.

本书中使用的系统名、产品名都是各公司的商标或注册商标。

正文中有时会省略TM、®、©等标识。

---

## 第 312 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 株式会社O'ReillyJapan尽最大努力确保了本书内容的正确性，但对运用本书内容所造成的任何结果概不负责，敬请知悉。 微信连接

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 微博连接

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 微信连接

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 关注@图灵教育每日分享IT好书 QQ连接

[图像描述] part02_1b38a722a23f025fbbdf4a0d6138144b39cf76948b3674bccbbe163d4a0af64f.jpg

The image displays the WeChat logo, consisting of two overlapping green speech bubbles. A smaller bubble is positioned in the foreground to the lower right, partially covering a larger bubble behind it. Each green bubble features two white dots that resemble eyes, and both have short tails pointing outwards. There is no visible text or OCR in the image. This icon is the recognizable brand mark for WeChat (Weixin), a popular messaging and social media application, and is commonly used to symbolize chat functions, communication, or the app itself.

[图像描述] part02_1c947d077d1636ce325f3ad090189763dfb3334a617f0d13493be66a8d37cd9d.jpg

This image displays the logo for Sina Weibo, a major Chinese microblogging and social media platform. The main subject is a stylized, bold red eye graphic featuring a black pupil with white highlights. Radiating from the upper right side of the red eye are two curved, orange-yellow lines that resemble signal waves or a broadcast icon. The overall design also loosely resembles a lowercase letter "e" or a speech bubble. 

There is no visible text, numbers, or OCR to extract from the image. In a technical and educational context, this image is recognized as a well-known corporate and digital media logo, representing a platform used for real-time public communication, news dissemination, and social networking in China. The signal waves suggest connectivity and the rapid spread of information typical of microblogging services.

[图像描述] part02_740cf1bf89884f14b960e94259036ad5d5d5c2a14c9d66e45eca12d8f4747206.jpg

A black-and-white QR code with three prominent square finder patterns in the top-left, top-right, and bottom-left corners. In the center is a small white rounded-square logo overlay containing a blue rectangular badge with white text: “TURING,” and beneath it smaller Chinese characters that appear to read “图灵教育” (Turing Education). The QR modules are partially obscured by the logo. The image’s technical meaning is a scannable two-dimensional barcode, likely linking to a Turing Education resource or page; the embedded logo identifies the brand but may affect scanning depending on error correction.

[图像描述] part02_c1d807e60ee369931cc13deea99c27ae55f2db68786ab7a14f527e9b03131936.jpg

The image shows the Tencent QQ mascot: a low-resolution, cartoon penguin facing forward. It has a rounded black head and body, a white oval belly, two large white eyes with black pupils, an orange beak, small black flippers, and orange feet. A red scarf is wrapped around its neck, with one scarf end hanging down over its white belly. No text, labels, tables, or diagrams are visible. The mascot is widely recognized as the logo/brand character for Tencent’s QQ instant-messaging service.

微信连接





微博连接

关注@图灵教育每日分享IT好书



QQ连接

图灵读者官方群I:218139230

图灵读者官方群I:164939616

图灵社区

Turing.cn

在线出版，电子书，《码农》杂志，图灵访谈

---

## 第 313 页

[Source visual] 深度学习入门：基于Python的理论与实现 (斋藤康毅) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 人民邮电出版社网址：www.ptpress.com.cn O'REILLYオライリー・ジャパン

[图像描述] part02_f77083101b7c3654d2b7f920c3d87c0b5bdbfb4d2ed01597e92ec4a6fb92a519.jpg

Image shows a black-and-white ISBN barcode consisting of vertical bars, with human-readable text above and below.

Visible text/OCR:
- Top: `ISBN 978-7-115-48558-8`
- Bottom digits: `9 7 8 7 1 1 5 4 8 5 5 8 8 >`

Main subject: a scannable ISBN-13 book barcode. The bars encode the same ISBN shown above; the bottom digits correspond to the barcode number, including the leading `9` and trailing `>` marker. Educational/technical meaning: ISBN barcodes are used for book identification, retail checkout, inventory, and library systems; ISBN-13 barcodes are EAN-13-compatible. No other diagrams or labels are present.

深度学习入门：基于Python的理论与实现

从零开始，简明易懂，入门书的不二之选！

本书有什么特色？

使用Python3，尽可能少地依赖外部库或工具，从零创建一个深度学习模型。

提供可运行的Python源代码以及可以让读者亲自试验的学习环境。

结合直观的插图介绍神经网络和深度学习的基础理论，简明易懂。

深入浅出地介绍误差反向传播法、卷积神经网络等看似复杂的技术。

介绍学习率的确定方法、权重的初始值等深度学习相关的实用技巧。

介绍Batch Normalization、Dropout、Adam等新方法并进行实现。

介绍自动驾驶、图像生成、强化学习等方面的应用。

介绍Batch Normalization、Dropout、Adam等新方法并进行实现。

介绍自动驾驶、图像生成、强化学习等方面的应用。

介绍为什么加深层能提高识别精度、为什么隐藏层很重要等“为什么”方面的问题。

“对于非AI方向的技术人员，本书将大大降低入门深度学习的门槛：对于在校大学生、研究生，本书不失为学习深度学习的一本好教材：即便是在工作中已经熟练使用框架开发各类深度学习模型的读者，也可以从本书中获得新的体会。”

——摘自本书译者序

图灵社区：iTuring.cn热线：(010)51095186转600

分类建议 计算机/人工智能

人民邮电出版社网址：www.ptpress.com.cn

---

## 第 314 页

看完了

如果您对本书内容有疑问，可发邮件至contact@turingbook.com，会有编辑或作译者协助答疑。也可访问图灵社区，参与本书讨论。

如果是有关电子书的建议或问题，请联系专用客服邮箱：

ebook@turingbook.com.

在这可以找到我们：

微博@图灵教育：好书、活动每日播报

微博@图灵社区：电子书和好文章的消息

微博@图灵新知：图灵教育的科普小组

微信图灵访谈：ituring\_interview，讲述码农精彩人生

微信图灵教育：turingbooks
