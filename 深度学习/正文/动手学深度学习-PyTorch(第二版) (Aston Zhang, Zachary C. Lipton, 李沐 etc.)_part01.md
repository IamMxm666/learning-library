# 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.)

> 来源文件：`动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf` ｜ 索引版本：version-7 ｜ 第 1/8 部分

---

## 第 0 页

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a line plot of the hyperbolic tangent function. The horizontal axis is labeled **x**, with ticks from **−8 to 8** in steps of 2. The vertical axis is labeled **tanh(x)**, with ticks at **−1.0, −0.5, 0.0, 0.5, and 1.0**. A gray grid is visible. The blue curve has an S-shape: it approaches **y = −1** as x becomes more negative, passes through the origin **(0, 0)**, and approaches **y = 1** as x becomes more positive. It is an odd sigmoid function with horizontal asymptotes at −1 and 1, commonly used as an activation function in neural networks and for bounded transformations. No title or legend is present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image displays a low-resolution photograph of a white cat sitting on green grass. The cat is facing forward with its body angled slightly to the right, and a thin collar with a small tag or bell is visible around its neck. The background consists of out-of-focus green vegetation. There is no visible text, OCR, or labels. 

Educational/Technical meaning: This type of image is commonly used in computer vision and machine learning datasets (such as for image classification or object detection tasks) as a standard example representing the category "cat" or "animal."

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by axis labels only: **“loss”** on the y-axis and **“epoch”** on the x-axis. The y-axis uses a logarithmic scale with tick labels **10⁻³, 10⁻², 10⁻¹, 10⁰, 10¹, 10²**; x-axis ticks are **100, 200, 300, 400**. A grid is visible. The legend shows a solid blue line labeled **“train”** and a dashed magenta line labeled **“test.”** Both curves start high and drop sharply within the first few epochs, then plateau: the training loss is lower, flattening near **10¹** (slightly below), while test loss is higher and flatter near slightly above **10¹**. The plot is a typical machine-learning learning curve showing loss versus training epoch, indicating rapid early convergence and a persistent but modest train–test gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of **loss** (y-axis, logarithmic scale labeled 10², 10⁰, 10⁻²) versus **epochs** (x-axis, ticks 20, 40, 60, 80, 100), with a grid. Legend: **train** = solid blue line; **test** = dashed magenta line. The train loss falls steeply from early epochs and plateaus near the bottom after roughly epoch 35–40. The test loss starts near 10² and decreases steadily across the shown epochs, remaining much higher than train loss at epoch 100. The plot illustrates training versus test loss over time on a log scale, showing a large and persistent train–test generalization gap; no title is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2×9 grid of 18 low-resolution clothing-item thumbnails, rendered as yellow-green silhouettes/edges on a dark purple background with a heatmap-like colormap. Each image has a category label above it.

Row 1 labels, left to right: “ankle boot,” “t-shirt,” “t-shirt,” “dress,” “t-shirt,” “pullover,” “sneaker,” “pullover,” “sandal.”

Row 2 labels, left to right: “sandal,” “t-shirt,” “ankle boot,” “sandal,” “sandal,” “sneaker,” “ankle boot,” “trouser,” “t-shirt.”

The thumbnails show footwear (boots, sandals, sneakers), tops (t-shirts, pullovers), a dress, and trousers. This appears to be a sample visualization from a fashion-image classification dataset such as Fashion-MNIST, illustrating labeled examples used for training or evaluating machine-learning models. Some labels may be dataset annotations; there is no other visible text or branding.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a small tabular data snippet, likely a pandas DataFrame, with an index column of 0–3 and three named columns: **NumRooms**, **Alley_Pave**, and **Alley_nan**.

Rows:
- 0: NumRooms = 3.0, Alley_Pave = 1, Alley_nan = 0
- 1: NumRooms = 2.0, Alley_Pave = 0, Alley_nan = 1
- 2: NumRooms = 4.0, Alley_Pave = 0, Alley_nan = 1
- 3: NumRooms = 3.0, Alley_Pave = 0, Alley_nan = 1

Technical meaning: the table illustrates one-hot/dummy encoding of a categorical “Alley” feature, with a separate indicator column for missing values (`Alley_nan`). `NumRooms` is numeric. Visible text includes the column headers and the numeric table entries.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a small tabular data snippet, likely from a pandas DataFrame. Visible column headers are **“NumRooms”** and **“Alley”**. Row indices **0–3** appear in green; the data values are:

- 0: **3.0**, **Pave**
- 1: **2.0**, **NaN**
- 2: **4.0**, **NaN**
- 3: **3.0**, **NaN**

“NumRooms” is numeric, and “Alley” is categorical with missing values represented as **NaN**. The table illustrates a dataset with a numerical feature and a categorical feature containing missing entries.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Blue abstract logo/icon on a white background. No visible OCR text, labels, or words. The mark is drawn in a single blue line weight: a squared-off vertical left side and bottom edge frame an open center, while the top curves into a loop resembling a lowercase “d.” On the right, two diagonal strokes descend from the upper-right corner toward the lower-left, resembling a stylized numeral “7” or a slash/check shape. The overall form can be read as an intertwined “d” and “7” monogram, possibly a brand or app icon. Its educational or technical meaning is not specified in the image; without surrounding context, it should be cited only as a stylized blue logo/monogram, not as a diagram or instructional graphic.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image combines partial Python/PyTorch code fragments with a plot labeled **“grad of relu.”** Visible code text includes `_like(x), retain_graph=True)` and `x.grad, 'x', 'grad of relu', figsize=(5, 2.5))`.

The plot’s x-axis is labeled **x** and spans approximately −8 to 8; the y-axis is labeled **grad of relu** and spans 0.0 to 1.0 in increments of 0.2. A blue step function is flat at **0.0** for all negative x values, jumps vertically at **x = 0**, and remains flat at **1.0** for positive x values. Gridlines are present.

Educational meaning: this depicts the gradient/derivative of the ReLU activation function, which is 0 for negative inputs and 1 for positive inputs. At x = 0 the plot shows a sharp vertical transition, reflecting that ReLU is not differentiable there in the usual sense.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Scatter plot with blue dots on a white background, showing a strong negative linear relationship: values are high on the upper-left and low on the lower-right. No title, axis labels, legend, or OCR text are visible besides tick labels. The x-axis has ticks at **−2, 0, 2**; the y-axis has ticks at **−10, −5, 0, 5, 10, 15**. The points span roughly x ≈ −3.5 to 3.5 and y ≈ −10 to 18, with noticeable spread around the downward trend. Technically, it illustrates negative correlation/covariation, useful for discussing scatterplots, trend direction, and linear association.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot with x-axis labeled “epoch” (ticks 2, 4, 6, 8, 10) and an unlabeled y-axis (ticks 0.4, 0.6, 0.8). Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), “test acc” (dash-dot green). The blue train-loss curve falls sharply from about 0.78 at epoch 1 to about 0.58 at epoch 2, then declines gradually to about 0.45 by epoch 10. Both accuracy curves rise from about 0.75–0.76 and plateau near 0.82–0.83; train accuracy is slightly above test accuracy. Educational meaning: a model is converging, with decreasing training loss and increasing train/test accuracy; the small train–test accuracy gap suggests limited overfitting and reasonable generalization.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D line plot showing the gradient (derivative) of the tanh function. The vertical y-axis is labeled “grad of tanh” and ranges from 0.0 to 1.0 in increments of 0.2. The horizontal x-axis is labeled “x” and ranges from approximately −8 to 8 with ticks every 2 units. A single blue curve is symmetric about x = 0, peaks at (0, 1.0), and decays smoothly toward 0.0 as |x| increases, becoming nearly flat beyond about x = ±4. Gray grid lines are visible. The plot illustrates that the derivative of tanh is largest at zero and approaches zero for large positive or negative inputs, relevant to gradient behavior and saturation in neural networks.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot of three Gaussian/normal probability density curves. The x-axis is labeled **x** and the y-axis **p(x)**; gridlines are visible. Legend entries: **mean 0, std 1** (solid blue), **mean 0, std 2** (dashed magenta), and **mean 3, std 1** (dash-dot green). The blue curve peaks at x = 0 with p(x) ≈ 0.4; the magenta curve also centers at x = 0 but is lower and wider, peaking around p(x) ≈ 0.2; the green curve peaks at x = 3 with p(x) ≈ 0.4. The plot illustrates how the mean shifts a normal distribution horizontally and standard deviation controls its spread/height: larger std gives a wider, lower density. Visible OCR/text: “mean 0, std 1,” “mean 0, std 2,” “mean 3, std 1,” “p(x),” and “x.”

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Six side-by-side heatmap-style panels on dark purple backgrounds show clothing silhouettes in yellow/green. Each panel has two visible text labels above it: “ankle boot” / “sneaker”; “pullover” / “pullover”; “trouser” / “trouser”; “trouser” / “trouser”; “shirt” / “shirt”; “trouser” / “trouser.” The first panel shows a boot silhouette but is labeled differently at top and bottom; the second shows a pullover with dark logo-like marks on the chest; the remaining panels show trousers or a shirt with matching labels. The image likely illustrates classification or model-prediction comparisons, possibly true vs. predicted labels, using saliency/feature-map silhouettes for apparel categories.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot of machine-learning loss versus training epoch. The y-axis is labeled **loss** and uses a logarithmic scale, with ticks **10⁻³, 10⁻², 10⁻¹, 10⁰, 10¹, 10²**. The x-axis is labeled **epoch**, with ticks **100, 200, 300, 400**. A legend identifies **train** as a solid blue line and **test** as a dashed magenta line. Both curves drop steeply at first and then flatten; the train loss stays below the test loss for most of the plot, and the two nearly converge near epoch 400 at about **10⁻²**. Gridlines are visible. The chart illustrates training and test/validation loss curves, showing decreasing loss over time and a persistent but narrowing train–test gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by its axes only: x-axis “epochs” (ticks 20–100) and y-axis “loss” on a logarithmic scale (ticks \(10^0, 10^{-3}, 10^{-6}, 10^{-9}\)). A legend shows a solid blue line labeled “train” and a dashed magenta line labeled “test.” The training loss decreases steeply from above \(10^0\) at early epochs to below \(10^{-9}\) by epoch 100. The test loss remains a flat dashed horizontal line near the top of the plot, apparently above \(10^0\), across all epochs. The chart illustrates a large and growing train–test gap: training loss approaches zero while test loss does not improve, a common visualization of overfitting or poor generalization in machine-learning training curves.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart showing machine-learning training curves over 10 epochs. Axes: x-axis labeled “epoch” with ticks 2, 4, 6, 8, 10; y-axis has ticks 0.4, 0.6, 0.8. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Blue train loss drops sharply from above 0.8 at epoch 1 to about 0.6 at epoch 2, then declines gradually to roughly 0.38 by epoch 10. Magenta train accuracy rises from about 0.63 at epoch 1 to near 0.79 at epoch 2, then slowly increases to about 0.86 by epoch 10. Green test accuracy starts near 0.75, rises to roughly 0.81–0.82 by epochs 3–4, and plateaus around 0.84–0.85 through epoch 10. A grid is visible. The chart illustrates decreasing training loss and increasing/plateauing training and test accuracy, indicating learning and convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution, slightly blurry photograph of a small, fluffy white puppy standing outdoors on green grass. The puppy faces slightly toward the right with its mouth open and pink tongue visible. It appears to have a collar with reddish and blue/purple elements around its neck. The background is mostly green lawn, with no visible text, labels, diagrams, logos, or other identifying markings. The image’s educational or technical meaning is limited to illustrating a small white dog/puppy in a grassy outdoor setting; no breed can be confirmed from the image alone.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A row of six low-resolution clothing images shown as green/yellow heatmap silhouettes on a dark purple background, likely from a Fashion-MNIST-style classification task. Above each image are two lines of text, probably true and predicted labels. OCR/text, left to right: “ankle boot / ankle boot,” “pullover / pullover,” “trouser / trouser,” “trouser / trouser,” “shirt / shirt,” “trouser / trouser.” The images depict, respectively, a side-view ankle boot, a long-sleeved pullover with a visible “Lee” logo, two pairs of trousers, a long-sleeved shirt, and a third pair of trousers. The matching label pairs suggest correct classifications; the heatmap coloring highlights garment shapes for technical/visual analysis.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart of training metrics over 10 epochs. X-axis labeled “epoch” with ticks 2, 4, 6, 8, 10; y-axis has numeric ticks 0.4, 0.6, 0.8 and no title. Gridlines are visible. Legend entries: “train loss” (solid blue line), “train acc” (dashed magenta line), and “test acc” (dash-dot green line). Train loss starts near 0.78, drops sharply to about 0.57 by epoch 2, then declines gradually to about 0.45 by epoch 10. Train accuracy starts near 0.76, rises to about 0.81 by epoch 2, then plateaus around 0.83–0.86. Test accuracy starts near 0.80, plateaus around 0.81, and ends near 0.85, closely tracking train accuracy. Educational meaning: the plot shows learning curves—loss decreasing while train/test accuracy rise and stabilize, with no obvious train/test accuracy gap in the displayed epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a Matplotlib-style line plot of the sigmoid function on a grid. A cropped code fragment at the top reads: `detach(), 'x', 'sigmoid(x)', figsize=(5, 2.5))`. The x-axis is labeled **x** with ticks from −8 to 8 in increments of 2. The y-axis is labeled **sigmoid(x)** with ticks from 0.0 to 1.0 in increments of 0.2. A blue S-shaped curve passes through approximately (0, 0.5), approaches 0.0 as x becomes very negative, and approaches 1.0 as x becomes very positive; it is steepest near x = 0. The plot illustrates the logistic/sigmoid function, commonly used in machine learning to map real-valued inputs to a probability-like range between 0 and 1.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by its axes: y-axis “Estimated probability” (ticks 0.100 to 0.275), x-axis “Groups of experiments” (0 to 500). A legend lists six curves: P(die=1), blue; P(die=2), orange; P(die=3), green; P(die=4), red; P(die=5), purple; P(die=6), brown. A horizontal black dashed line is near 0.167 (approximately 1/6). At low experiment counts the curves fluctuate widely; the red P(die=4) curve has an early peak near 0.267. As groups increase, all six estimated probabilities trend toward the dashed line, with some late spread (red/purple slightly above, brown slightly below). The chart illustrates convergence of empirical probabilities to the theoretical probability of about 1/6 for a fair six-sided die, consistent with the law of large numbers.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph showing training and test metrics over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the y-axis has unlabeled ticks at 0.4, 0.6, and 0.8. A legend identifies three curves: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (green dash-dot). Train loss starts above 0.8, drops sharply to about 0.6 by epoch 2, then declines gradually to about 0.38 by epoch 10. Train accuracy rises from about 0.64 at epoch 1 to about 0.79 at epoch 2, then plateaus near 0.86–0.87. Test accuracy rises from about 0.75 to about 0.84–0.85, with a slight dip near epoch 8, remaining close to but slightly below train accuracy. The plot illustrates standard model learning curves: decreasing loss and plateauing accuracy with little train–test gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a plot of the Rectified Linear Unit (ReLU) function, labeled **“relu(x)”** on the vertical axis and **“x”** on the horizontal axis. Gridlines and axis ticks are visible: x-axis ticks at **−8, −6, −4, −2, 0, 2, 4, 6, 8**; y-axis ticks at **0, 2, 4, 6, 8**.

A single blue line shows the piecewise function: for negative x values, the line is flat at **relu(x) = 0**; at x = 0 it turns upward; for positive x values, it rises linearly as **relu(x) = x**, reaching approximately y = 8 at x = 8. The graph has a sharp corner at the origin.

Educationally, this illustrates the ReLU activation function commonly used in neural networks: it outputs zero for negative inputs and the input value itself for nonnegative inputs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph (no title) showing model learning curves over 10 epochs. X-axis label: “epoch” with ticks 2, 4, 6, 8, 10. Y-axis has ticks 0.4, 0.6, 0.8 but no label; gridlines are visible. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Train loss starts above 0.9 at epoch 1, drops sharply to about 0.57 by epoch 2, then declines gradually to about 0.34 by epoch 10. Train accuracy starts near 0.58, rises steeply to about 0.79 at epoch 2, then plateaus around 0.87–0.88. Test accuracy starts around 0.74, rises to about 0.8 by epoch 2 and generally tracks train accuracy, reaching roughly 0.86–0.87 with a small dip near epoch 8.

Technically, the plot illustrates convergence: loss decreases while training and test accuracy improve and stabilize, with test accuracy close to train accuracy, suggesting little overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart showing a model’s training and test performance over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the y-axis has ticks at 0.4, 0.6, and 0.8, with a grid.

Legend text/OCR:
- “train loss” — solid blue line
- “train acc” — dashed magenta line
- “test acc” — dash-dot green line

Curves: train loss starts near 0.86, drops sharply to about 0.52 by epoch 2, then declines gradually to about 0.32 by epoch 10. Train accuracy starts near 0.68, rises to about 0.80 by epoch 2, then reaches about 0.88. Test accuracy starts near 0.80, dips slightly around epoch 2, then gradually rises to about 0.86 with minor fluctuations.

Technical meaning: training diagnostics for a classification model; loss decreases while accuracy increases, with train accuracy slightly above test accuracy, indicating good learning and only a small generalization gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot with a logarithmic y-axis labeled “loss” and x-axis labeled “epochs.” Visible y-axis ticks are \(10^2\), \(10^0\), \(10^{-2}\), and \(10^{-4}\); x-axis ticks are 20, 40, 60, 80, 100. A solid blue line labeled “train” decreases steadily on the log scale from roughly \(10^{1.5}\) near epoch 10 to about \(10^{-5}\) at epoch 100. A dashed purple horizontal line labeled “test” remains near \(10^2\) across epochs. A legend in the lower left shows “train” as a blue solid line and “test” as a purple dashed line. The grid is visible. Educational meaning: training loss falls exponentially with epochs, while test loss stays constant and much higher, suggesting poor generalization or an unchanging evaluation metric.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by axis labels only: y-axis “loss” on a logarithmic scale with ticks \(10^{-2}, 10^0, 10^2\); x-axis “epochs” with ticks 20, 40, 60, 80, 100. Legend: solid blue line = “train,” dashed magenta line = “test.”

The blue training-loss curve begins near \(10^1\) and falls steeply, reaching roughly \(10^{-3}\) and flattening after about 50 epochs. The magenta test-loss curve starts near \(10^2\) and decreases steadily on the log scale to about \(10^{-1}\) at 100 epochs, without flattening. The chart shows a large train–test gap, with training loss much lower than test loss, indicating poorer test/generalization performance despite continued improvement in test loss. It is a typical machine-learning learning curve on a semilog plot.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution outdoor photograph of a white cat sitting upright in green grass. The cat faces slightly toward the viewer, with pointed ears, dark eyes, and a small pinkish nose. A thin collar appears visible around its neck. The background consists of blurred green grass and a few small purple flowers; no other animals or people are shown. There is no visible text, label, caption, diagram, table, or logo. The image has no evident educational or technical diagrammatic meaning; it appears to be a simple photograph of a cat in a grassy field, suitable as a visual example of an animal in a natural setting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot titled by its axis labels: the y-axis reads **“grad of sigmoid”** with ticks from **0.00 to 0.25** in 0.05 increments; the x-axis is labeled **“x”** with ticks **−8, −6, −4, −2, 0, 2, 4, 6, 8**. A single blue, symmetric bell-shaped curve peaks at **x = 0, y = 0.25** and approaches **0** as |x| grows toward 8. A gray grid is visible.

Educational/technical meaning: the curve depicts the derivative of the sigmoid function, σ′(x)=σ(x)(1−σ(x)), which has a maximum of 0.25 at x=0. It illustrates the “vanishing gradient” behavior of sigmoid activations: gradients become very small for large positive or negative inputs, relevant to neural-network training.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a line graph plotting **loss** (vertical axis, logarithmic scale from \(10^{-3}\) to \(10^{2}\)) against **epoch** (horizontal axis, labeled at 250, 500, 750, 1000, 1250, and 1500). A legend shows two curves: solid blue **train** and dashed magenta/purple **test**. Both losses fall sharply early and then flatten gradually; the train loss remains below the test loss throughout, with a persistent gap at later epochs. The graph visualizes machine-learning training and generalization behavior: the blue line is training loss, the dashed line is test/validation loss, and the log scale makes the long-term plateau visible. Visible text/OCR includes “loss,” “epoch,” “train,” “test,” “10²,” “10¹,” “10⁰,” “10⁻¹,” “10⁻²,” “10⁻³,” and the epoch tick labels.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by axes: y-axis label “perplexity” with ticks 2.5, 5.0, 7.5, 10.0, 12.5; x-axis label “epoch” with ticks 100, 200, 300, 400, 500. A single blue curve is labeled “train” in a legend at upper right. The training perplexity begins near 13 at epoch 0, drops sharply to about 8 by epoch 50, continues decreasing through approximately 5 at epoch 200 and 2.5 near epoch 300, then flattens around 2 by epochs 400–500, with small fluctuations. Grid lines are visible. The chart illustrates a language-model training curve: lower perplexity indicates better prediction, steep early improvement, then convergence/plateau. No title or other text is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with a blue curve showing model error over training. The x-axis is labeled “epoch” with ticks at 20, 40, 60, 80, and 100. The y-axis is labeled “log rmse” and includes the tick label “10^0”; it uses a logarithmic-style vertical scale. A light grid is visible.

The curve starts high near the left edge (epoch 0), decreases steeply through early epochs, then gradually flattens, forming a low plateau from roughly epoch 60 to 100. There is no title or legend. The plot indicates that log root mean squared error decreases with training and converges after about 60 epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image illustrates a 2×2 max-pooling operation. Visible labels: “输入” (input), “输出” (output), and the central box “2 x 2 最大 / 汇聚层” (“2×2 max pooling layer”). The input is a 3×3 grid numbered 0–8 (rows: 0,1,2; 3,4,5; 6,7,8), with the top-left 2×2 block (0,1,3,4) shaded blue. The output is a 2×2 grid containing 4,5 / 7,8, with the top-left cell “4” highlighted. Educational meaning: max pooling downsamples a feature map by taking the maximum value in each local window; here the highlighted 2×2 input window produces output value 4, the maximum of 0,1,3,4.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart of machine-learning training metrics over 10 epochs. X-axis label: “epoch” with ticks at 2, 4, 6, 8, 10. Y-axis has numeric ticks 0.4, 0.6, 0.8, 1.0, 1.2 and a grid; no axis title.

Legend text (OCR): “train loss” (solid blue line), “train acc” (dashed magenta line), “test acc” (dash-dot green line).

Visible trends: train loss falls steeply from about 0.8 at epoch 1 to about 0.3 by epoch 10. Train accuracy rises from about 0.8 to near 0.9 and then plateaus. Test accuracy stays roughly 0.78–0.84, fluctuating and dipping near epoch 8 before recovering slightly. A faint pale dashed magenta segment appears near the train-accuracy curve early in the plot. Educational meaning: the model’s training loss decreases while training and test accuracy improve/plateau, indicating learning progress with a small train-test accuracy gap and some test fluctuation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph comparing a sigmoid function and its gradient. The legend labels the solid blue curve “sigmoid” and the dashed magenta curve “gradient.” The x-axis runs from approximately −7.5 to 7.5; the y-axis runs from 0.0 to 1.0. The sigmoid curve is S-shaped, rising from near 0 at negative x, crossing 0.5 at x = 0, and approaching 1.0 at positive x. The gradient curve is bell-shaped, peaking at about 0.25 at x = 0 and decaying toward 0 on both sides. Gridlines and axis tick labels (−7.5, −5.0, −2.5, 0.0, 2.5, 5.0, 7.5 and 0.0–1.0) are visible. Technically, this illustrates the sigmoid activation function and its derivative, showing that gradients are largest near zero and vanish at saturation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Diagram of layered function/hypothesis classes labeled **F₆, F₅, F₄, F₃, F₂, F₁**, drawn as rounded, overlapping grayscale regions. **F₆** is the largest outermost white region; **F₅–F₂** are progressively darker and smaller; **F₁** is the smallest, black innermost region. A blue star labeled **f\*** appears at the upper right, outside all drawn class regions. Bottom Chinese text reads **“非嵌套函数类”** (“non-nested function classes”), though visually the F₁–F₆ regions appear nested/concentric. The diagram likely illustrates function classes of different capacity and a target function f* outside them, relevant to approximation/model-class discussions.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart of training curves over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the y-axis ranges from 0.0 to 1.0 in 0.2 increments. A legend identifies: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.” Train loss starts near 0.5 and falls steeply, then gradually approaches 0 by epoch 10. Train accuracy rises from about 0.88 to near 1.0. Test accuracy fluctuates mostly between about 0.78 and 0.91, with a dip near epoch 7. The chart demonstrates model learning: decreasing training loss and increasing accuracy, with test accuracy generally tracking train accuracy but showing variance. No title or y-axis label is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled only by its axis labels: vertical axis “x” (ticks −1.5, −1.0, −0.5, 0.0, 0.5, 1.0, 1.5) and horizontal axis “time” (ticks 200, 400, 600, 800, 1000). A single solid blue trace shows a noisy, roughly sinusoidal oscillation: broad high regions around time 150–200 and 800, and a trough around time 450–500. The signal spans approximately x = −1.5 to 1.5, with rapid fluctuations superimposed on the slower cycle. Light gray gridlines are visible. No title or legend is present. The chart illustrates a noisy periodic/time-series signal, likely a sine wave with additive noise.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A log-log line plot with no title. The vertical axis is labeled **“frequency: n(x)”** with logarithmic ticks **10⁰, 10¹, 10², 10³**. The horizontal axis is labeled **“token: x”** with logarithmic ticks **10⁰, 10¹, 10², 10³**. A single blue stepped line starts near 10³ for small x, remains nearly flat briefly, then decreases approximately linearly on the log-log plot through the middle range, with smaller step-like drops at high x, ending near 10⁰. Gray gridlines are visible. The plot likely represents a token frequency/rank-frequency distribution, showing a heavy-tailed, approximately power-law pattern often associated with Zipf’s law in natural-language token statistics.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of machine-learning training metrics over 10 epochs.

OCR/visible labels:
- x-axis: “epoch” with ticks 2, 4, 6, 8, 10
- y-axis: ticks 0.0, 0.5, 1.0, 1.5, 2.0
- Legend: blue solid line “train loss”; magenta dashed line “train acc”; green dash-dot line “test acc”

Main visual relationships:
- Train loss starts near 2.2 at epoch 1 and falls steeply to about 1.5 by epoch 2, then declines more gradually to roughly 0.55 by epoch 10.
- Train accuracy starts near 0.2, rises sharply to about 0.55 by epoch 2 and ~0.65 by epoch 3, then plateaus near 0.75.
- Test accuracy starts near 0.4, rises to about 0.6 by epoch 2, then plateaus near 0.75–0.78, closely tracking training accuracy and slightly above it later.

Technical meaning: the curve set shows a model learning quickly in early epochs, with training loss decreasing and both train/test accuracy improving then flattening, suggesting convergence without obvious severe overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is an `nvidia-smi` terminal/table output dated **Fri Aug 18 06:58:06 2023**, showing **NVIDIA-SMI 470.161.03**, **Driver Version: 470.161.03**, and **CUDA Version: 11.7**.

It lists three GPUs, all labeled **Tesla V100-SXM2...**, with Persistence-M **Off**, Disp.A **Off**, ECC uncorrected errors **0**, fan **N/A**, and MIG **N/A**.

- **GPU 0**: Bus-Id `00000000:00:1B.0`; **41C**, **P0**, **42W / 300W**, memory **0MiB / 16160MiB**, GPU-Util **0%**, Compute M. **Default**.
- **GPU 1**: Bus-Id `00000000:00:1C.0`; **44C**, **P0**, **113W / 300W**, memory **1456MiB / 16160MiB**, GPU-Util **53%**, **Default**.
- **GPU 2**: Bus-Id `00000000:00:1D.0`; **43C**, **P0**, **120W / 300W**, memory **1358MiB / 16160MiB**, GPU-Util **55%**, **Default**.

Technical meaning: a system-monitoring snapshot of GPU temperature, power draw, memory usage, and utilization for three NVIDIA Tesla V100 GPUs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of training/validation metrics over 10 epochs. X-axis label: **“epoch”**; y-axis has ticks 0.4–1.2 but no axis title. Legend: **“train loss”** (solid blue), **“train acc”** (dashed magenta), **“test acc”** (dash-dot green). Grid lines are shown.

Train loss falls steadily from about 0.88 at epoch 1 to about 0.27 at epoch 10. Train accuracy rises from about 0.78 to roughly 0.90 and plateaus. Test accuracy is more variable: it rises early, dips near epoch 3 to about 0.69, peaks near epoch 6 at about 0.89, then declines to about 0.70 by epoch 10, ending below train accuracy. The figure illustrates model learning: decreasing training loss and increasing training accuracy, with fluctuating test accuracy suggesting imperfect generalization or instability.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled neither, showing training progress. Vertical axis label: “perplexity”; horizontal axis label: “epoch.” Legend: “train,” with a blue line. Gridlines and tick labels are visible: x-axis 100, 200, 300, 400, 500; y-axis 2, 4, 6, 8, 10. The blue training curve starts near perplexity 11 at epoch 0, falls steeply through roughly 6 at epoch 50 and about 3 at epoch 100, reaches near 2 around epoch 200, then plateaus slightly above 1 through epoch 500. Educational/technical meaning: lower perplexity indicates better language-model fit; the curve shows rapid early learning followed by convergence/plateau, suggesting diminishing training gains.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart titled by axis labels only: **“perplexity”** on the y-axis and **“epoch”** on the x-axis. A legend labels the single blue curve **“train.”** The y-axis ticks are 2.5, 5.0, 7.5, 10.0, and 12.5; x-axis ticks are 100, 200, 300, 400, and 500. The blue training curve begins above 12.5 near epoch 0, falls steeply toward about 10, continues declining to roughly 7.5 by epoch 100 and about 6 around epoch 150, then drops more sharply to around 2.5 by epoch 200. After about epoch 300 it flattens near 1.3–1.5, with a slight bump near epoch 380. The chart represents a training learning curve: training perplexity decreases as epochs increase, indicating model convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by axes only: x-axis labeled “time,” y-axis labeled “x.” A legend lists four prediction series: “1-step preds” (solid blue), “4-step preds” (purple dashed), “16-step preds” (green dash-dot), and “64-step preds” (red dotted). The plot shows an oscillating signal over time, with gridlines and x-axis ticks at 200, 400, 600, 800, and 1000, and y-axis ticks from about -1.5 to 1.0. The blue, purple, and green curves closely track the same smooth wave, while the red 64-step predictions are much noisier and diverge strongly, with large oscillations and clipping-like plateaus near ±1.0. Technical meaning: multi-step prediction accuracy degrades as prediction horizon increases; 1-, 4-, and 16-step predictions remain close, whereas 64-step predictions show accumulated error and instability.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of model error versus training time. The y-axis is labeled **“rmse”** on a logarithmic scale, with a visible tick at **10⁰**. The x-axis is labeled **“epoch”** with ticks at **20, 40, 60, 80, 100**. A legend in the upper right identifies a solid blue curve as **“train”** and a dashed purple/magenta curve as **“valid.”**

Both curves fall steeply at first and flatten after roughly 60 epochs, indicating decreasing root mean squared error over training. The train and validation curves nearly overlap for most of the plot; after about 60 epochs, the dashed validation curve lies slightly below the solid training curve. Grid lines are visible. There is no title. Technical meaning: a learning-curve plot comparing training and validation RMSE across epochs, useful for assessing convergence and the train–validation gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart showing training and test metrics over 10 epochs. Visible labels: x-axis “epoch” with ticks at 2, 4, 6, 8, 10; y-axis ticks 0.0, 0.5, 1.0, 1.5, 2.0. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

The train loss curve begins near 2.0, drops sharply before epoch 2 to about 0.6, then declines gradually to roughly 0.25 by epoch 10. Train and test accuracy start around 0.3–0.5, rise quickly to about 0.75 by epoch 2, then plateau near 0.9; the two accuracy curves nearly overlap after early epochs, with test accuracy slightly above train accuracy later.

Technical meaning: the model learns rapidly early, loss decreases, and accuracy improves and stabilizes. Closely matching train/test accuracy suggests no strong evidence of overfitting in this plot. Gridlines are visible; the y-axis has no explicit title.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot showing training perplexity over epochs for a model. The x-axis is labeled **“epoch”** with ticks at **100, 200, 300, 400, 500**; the y-axis is labeled **“perplexity”** with ticks at **5, 10, 15**. A legend in the upper-right labels the single blue curve **“train.”** The curve starts near 17–18 at epoch 0, drops steeply to about 10 by epoch ~80–100, then continues decreasing more gradually to roughly 2 by epoch ~370–400, after which it remains nearly flat through epoch 500. Gridlines are visible. Educational/technical meaning: this is a typical learning curve showing training perplexity improving (falling) as training progresses, with rapid early gains and later plateau.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot comparing time-series predictions. The x-axis is labeled **time** with ticks at 200, 400, 600, 800, and 1000; the y-axis is labeled **x**, ranging from -1.5 to 1.5 in 0.5 increments. A legend lists **data** (solid blue), **1-step preds** (dashed magenta), and **multistep preds** (green dash-dot). The blue data form a noisy sinusoidal wave. The magenta 1-step predictions closely overlay the data throughout. The green multistep prediction initially follows the magenta line but flattens at **x = 0** from roughly time 600 to 1000. The plot illustrates forecasting performance: one-step predictions remain accurate, while multistep predictions degrade into a constant baseline after the forecast horizon.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph showing training metrics over 10 epochs. The x-axis is labeled **“epoch”** with ticks at **2, 4, 6, 8, 10**; the y-axis has ticks at **0.5, 1.0, 1.5, 2.0** but no visible label. A legend in the upper right lists **“train loss”** (solid blue), **“train acc”** (dashed purple), and **“test acc”** (green dash-dot).

The blue train-loss curve falls sharply from about 1.0 near epoch 1, then gradually decreases to roughly 0.2 by epoch 10. The train and test accuracy curves rise quickly from about 0.7 to around 0.9 and then plateau, remaining almost overlapping. The graph indicates model learning: loss decreases while accuracy improves and stabilizes, with similar training and test accuracy suggesting comparable performance on both sets.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing training progress over 10 epochs. The x-axis is labeled **“epoch”** with ticks at 2, 4, 6, 8, and 10. The y-axis has numeric ticks 0.5, 1.0, 1.5, and 2.0, with a light grid.

Legend entries and styles:
- **“train loss”** — solid blue line
- **“train acc”** — dashed magenta line
- **“test acc”** — dash-dot green line

The blue train-loss curve starts near 1.3, drops sharply by epoch 2, then declines gradually to about 0.3 by epoch 10. Both accuracy curves rise from roughly 0.6–0.7 early on and plateau near 0.85; the magenta train accuracy and green test accuracy nearly overlap after the first few epochs. This indicates a classification model improving with training, with similar train and test accuracy suggesting no obvious overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph titled only by its axis labels plots training perplexity against epoch. The x-axis is labeled “epoch” with ticks at 100, 200, 300, 400, and 500. The y-axis is labeled “perplexity” with ticks at 5, 10, and 15. A legend in the upper-right shows a blue line labeled “train.” A light gray grid is visible.

The blue training curve starts near a perplexity of 15 at epoch 0, falls steeply to about 10 by roughly epoch 50, continues downward through about 7.5 near epoch 100 and about 5 near epoch 170, then drops more steeply to a plateau near 1.5 by about epoch 280. It remains nearly flat at that level through epoch 500.

This chart illustrates a language model’s training perplexity decreasing over epochs and converging to a plateau; it shows only training data, with no validation curve.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a schematic diagram of a convolution operation, with three Chinese labels: **输入** (input), **核函数** (kernel), and **输出** (output). On the left, three staggered 3×3 grids represent the input feature maps/channels; some cells are shaded light blue or darker blue. A multiplication asterisk (`*`) appears between the input and a staggered stack of kernel grids labeled **核函数**. An equals sign (`=`) follows, leading to three stacked 3×3 output grids labeled **输出**, also with selected blue cells. The diagram visually shows that multiple input feature maps are convolved with a kernel/filter to produce output feature maps. No numerical values or equations are shown; the blue cells highlight selected spatial/channel positions.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of training/validation metrics over 10 epochs. The x-axis is labeled “epoch” with ticks at 2, 4, 6, 8, 10; the y-axis has ticks 0.0, 0.5, 1.0, 1.5, 2.0 and no visible label. A legend lists: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (dash-dot green). A light grid is visible.

The blue train-loss curve starts near 2.3, falls sharply to about 1.0 by epoch 2, then declines gradually to roughly 0.45 by epoch 10. Both accuracy curves start near 0.1 and rise to about 0.8, with a steep early increase and slower later gains. The magenta train accuracy and green test accuracy remain close throughout, with test accuracy tracking train accuracy and no large divergence. Technically, this depicts learning curves used to monitor convergence and generalization; the close train/test accuracy suggests no severe overfitting over the shown epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph comparing a noisy time series with model predictions. The x-axis is labeled “time” with ticks at 200, 400, 600, 800, and 1000; the y-axis is labeled “x” with ticks from −1.5 to 1.5 in 0.5 increments. A grid is visible. The legend shows a solid blue line labeled “data” and a dashed magenta line labeled “1-step preds.” The blue data trace fluctuates heavily while following an oscillatory pattern with peaks near time 200 and 800 and a trough near time 450–500. The dashed magenta one-step predictions closely overlay the data, indicating good one-step forecasting/model fit.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Log-log line chart plotting **“frequency: n(x)”** on the y-axis against **“token: x”** on the x-axis. The legend shows three n-gram series: **unigram** (solid blue), **bigram** (dashed magenta), and **trigram** (dash-dot green). Axes use logarithmic scales labeled with powers of ten: x-axis ticks include \(10^0, 10^1, 10^2, 10^3, 10^4\); y-axis ticks include \(10^0, 10^1, 10^2, 10^3\). All curves generally decrease as token rank increases. The unigram curve is highest, starting near \(10^3\), followed by bigram starting near \(10^2\), and trigram starting around \(3\times10^1\). At high token values all curves approach frequency \(10^0\). Educational meaning: the figure illustrates heavy-tailed, Zipf-like frequency distributions for unigrams, bigrams, and trigrams in text, with lower-order n-grams generally more frequent than higher-order n-grams at comparable token positions.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart showing machine-learning training and test metrics over 10 epochs. Axes are labeled “epoch” on the x-axis, with ticks at 2, 4, 6, 8, and 10; the y-axis has numeric ticks 0.2, 0.4, 0.6, and 0.8. A legend identifies three curves: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.” Train loss falls sharply from about 0.5 at epoch 1 to roughly 0.13 by epoch 10. Train accuracy rises from about 0.82 to roughly 0.94. Test accuracy starts near 0.82, fluctuates around 0.80–0.88, and ends near 0.87. A grid is visible. The chart illustrates model optimization: decreasing training loss and increasing accuracy, with test accuracy tracking train accuracy approximately.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. Visible tick labels: x1 **-4, -2, 0**; x2 **-2, 0, 2**. No title or legend.

Blue curves cross the plot, including a paired upper/lower curve near the left side and several lower near-horizontal curves, representing contour/level sets of a 2D function.

Orange dots connected by lines form a zigzagging trajectory: it begins on the left near (-4.8, -2), jumps high near (-4.4, 2.8), then alternates up/down with decreasing amplitude and converges near the origin (0, 0). This illustrates an iterative optimization/search path on a 2D objective landscape, showing oscillatory convergence toward a stationary point.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph titled by its axis labels, with the y-axis labeled **“loss”** and the x-axis labeled **“epoch.”** The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; the x-axis ticks are **0.0, 0.5, 1.0, 1.5, 2.0**. A blue curve begins near loss **0.330** at about epoch **0.1**, drops steeply to about **0.250** by epoch **0.4**, then fluctuates slightly around **0.245–0.252** through epoch **2.0**, ending near **0.247**. Light gray gridlines are visible.

The graph shows training loss over epochs, illustrating rapid early improvement followed by a plateau, consistent with model convergence. It can support text explaining loss curves, training progress, or diminishing returns during optimization.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart plotting **loss** (y-axis) against **epoch** (x-axis). Visible labels/ticks: y-axis: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350; x-axis: 0.0, 0.5, 1.0, 1.5, 2.0. Gridlines are shown; there is no title or legend.

A single blue line starts near epoch 0.1 at loss ≈0.306, drops steeply to ≈0.250 by epoch 0.5, then remains nearly flat through epoch 1.0. It shows small fluctuations afterward: slight dips near epochs 1.2–1.5 (about 0.243–0.244), a small peak near 1.7 (about 0.252), and ends near 0.242 at epoch 2.0.

Technically, this represents a training-loss curve: rapid initial improvement followed by a plateau/slight instability, suggesting the model’s loss stabilizes around 0.24–0.25 over the shown epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A Cartesian plot with labeled axes “x” (horizontal) and “f(x)” (vertical) and a gray grid. Visible tick labels: x-axis −10, −5, 0, 5, 10; y-axis 0, 20, 40, 60. A solid blue convex curve descends steeply from near y≈75 at x=−10 to a minimum near (0,0), then rises steeply to near y≈75 at x=10. An orange polyline connects orange circular markers located along the right-hand portion of the blue curve and near the origin; it approximates the blue curve piecewise. The image has no title or legend. Educational/technical meaning: it illustrates a continuous nonlinear function f(x) compared with sampled points joined by straight-line segments, likely demonstrating piecewise-linear interpolation or a discrete approximation to a smooth curve.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plots **loss** (vertical y-axis) against **epoch** (horizontal x-axis). The y-axis ranges from **0.225 to 0.350** in increments of **0.025**; the x-axis ranges from **0.0 to 2.0** with gridlines and labeled ticks at 0.0, 0.5, 1.0, 1.5, and 2.0.

A single blue line shows loss starting near **0.267** at about epoch **0.1**, dropping sharply to roughly **0.247** by epoch **0.2**, then fluctuating slightly between about **0.244 and 0.249** through epoch **2.0**. No title or legend is visible.

Educational/technical meaning: this is a typical training-loss curve showing rapid initial improvement followed by a plateau/convergence, commonly used to monitor machine-learning model training over epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D mathematical plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. The x-axis shows tick labels **0, -4, -2**; the y-axis shows **0, -1, -2, -3**. Blue contour-like curves sweep across the plot, mostly concave and opening right/up, including one passing near the origin. An orange trajectory of dots, connected by a thin orange line, moves from lower-left near approximately **(-5, -2)** toward upper-right near approximately **(-2.3, -0.1)**. Several orange dots are larger along the lower-left segment, tapering to small dots at the upper end. The image likely illustrates an iterative optimization path or trajectory over level sets/contours, but no title, legend, or equations are visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plots model “loss” on the y-axis against “epoch” on the x-axis. Y-axis ticks are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; x-axis ticks are 0.0, 0.5, 1.0, 1.5, and 2.0. A gray grid and black border surround the plot. The blue loss curve starts above 0.350 near epoch 0, drops steeply to about 0.270 by epoch 0.25 and about 0.250 by epoch 0.4, then remains nearly flat with small fluctuations around 0.245–0.250 through epoch 2.0. There is no title or legend. Technically, this is a typical training-loss curve showing rapid initial improvement followed by convergence/plateau, useful for indicating learning progress over epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **−1000, 0, 1000** on x2. A blue horizontal line marks **x2 = 0**. Orange circular markers connected by orange lines show sampled values: they lie near **x2 = 0** for x1 less than roughly −1.5, then oscillate with rapidly increasing amplitude as x1 approaches about −0.5, with peaks exceeding +1000 and dropping below −1000. No title or legend is present. The plot suggests numerical instability, divergence, or singular behavior near x1 ≈ −0.5, but the exact function is not identified.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with a gray grid. The vertical axis is labeled **“risk”** with ticks from **0.00** down to **−1.25** in increments of 0.25. The horizontal axis is labeled **“x”** with ticks at **0.6, 0.8, 1.0, 1.2, 1.4**.

Two curves are shown: a smooth solid blue U-shaped curve, and a dashed magenta/purple curve with wiggles. An arrow labeled **“min of risk”** points to the minimum of the solid blue curve, near x ≈ 1.1 and risk ≈ −1.0. Another arrow labeled **“min of empirical risk”** points to the lower minimum of the dashed curve, near x ≈ 1.0 and risk ≈ −1.2.

The diagram illustrates the difference between minimizing true risk and minimizing empirical risk; the empirical-risk minimum is shifted and lower than the true-risk minimum.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plotting **“loss”** (vertical axis) against **“epoch”** (horizontal axis). The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; x-axis ticks are **0.0, 0.5, 1.0, 1.5, 2.0**. A single blue curve begins above 0.350 near epoch 0.2, falls steeply to about 0.255 by epoch 0.5, then gradually flattens near 0.245 after epoch 1.0, with a small rise near epoch 1.3. The graph has gray gridlines and no title or legend. Technically, it represents a training loss curve: rapid initial improvement followed by convergence/plateau, indicating diminishing returns during model training.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot of a one-variable function labeled **f(x)** on the y-axis and **x** on the x-axis, with gridlines and ticks at x = −20, 0, 20 and f(x) = −20, −10, 0, 10, 20. The main subject is a blue oscillatory curve showing multiple peaks and troughs, consistent with a nonconvex function with several local minima and maxima. An orange trajectory of five circular markers connected by straight line segments is overlaid on the right/central portion, starting near a small negative value around x≈5, passing near f(x)≈0 around x≈9, then rising steeply toward high positive values near x≈25–27. No title or legend is visible. The image illustrates function behavior and an apparent optimization/search path or sampled trajectory on a nonconvex 1D landscape.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with the y-axis labeled **“loss”** (ticks from 0.225 to 0.350 in 0.025 increments) and the x-axis labeled **“epoch”** (ticks at 0, 2, 4, 6, 8, and 10). A single blue line starts at epoch 2 with a loss of about 0.250, decreases to roughly 0.245 by epoch 4, then remains nearly flat through epoch 10, with only a very slight decline. Light gray gridlines mark the major ticks. There is no title or legend. Technically, this depicts model training/validation loss over epochs, showing an early small decrease followed by a plateau, suggesting rapid convergence or limited further improvement after about epoch 4.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with labeled axes: horizontal axis “x” with ticks −10, −5, 0, 5, 10; vertical axis “f(x)” with ticks −5, 0, 5. A blue smooth, oscillatory curve starts near (−10, 0), rises to a peak above 5 around x≈−7, dips slightly below 0 around x≈−2, rises near 0, then falls to a deep trough below −5 around x≈7 before returning to 0 near x=10. Orange markers appear near the small dip and at x≈1 and x=10; orange line segments connect/approximate some of these points. The image illustrates a nonlinear function f(x) with sampled or linearly interpolated orange points, useful for discussing interpolation, piecewise-linear approximation, or evaluating a curve at selected x-values. Visible text/OCR: “f(x)”, “x”, and tick labels −10, −5, 0, 5, 10, −5, 5.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap visualization comparing **Query positions** (vertical axis, labeled 0–5) against **Key positions** (horizontal axis, with visible tick labels 0 and 2; four columns shown). A vertical colorbar at right uses white/light peach for lower values and dark red/black for higher values, with visible tick labels **0.2** and **0.4**.

Technical meaning: it likely represents a query–key attention-weight or similarity matrix, where darker cells indicate larger values. Notable patterns: row 1/column 1 and row 2/column 3 are darkest; row 2/column 0 and row 1/column 3 are very light. No title or axis units beyond the labels are visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D plot comparing a model’s prediction with a ground-truth curve and noisy data. The x-axis is labeled “x” (range 0–5) and the y-axis is labeled “y” (range −1 to 5), with a light grid. Orange scatter points represent noisy observations around the true curve. The legend shows a solid blue line labeled “Truth” and a dashed magenta line labeled “Pred.” The truth curve rises smoothly to a peak near x≈1.9, y≈3.6, then declines, with a slight rise near x≈5. The prediction dashed line generally follows the truth but overshoots near x≈1.9 (y≈4.1), dips lower around x≈4.2, and rises to y≈2 near x=5 while truth remains lower. The image illustrates regression/model-fit evaluation: comparing predicted values against a true function and observed data.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled only by axis labels: the vertical axis is labeled **“loss”** and the horizontal axis **“epoch.”** The y-axis ticks are **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; the x-axis ticks are **0, 1, 2, 3, 4**. A single blue line shows training loss across epochs, starting near 0.270 just after epoch 0, dropping toward ~0.247, then fluctuating mostly between about 0.245 and 0.263, with a later peak near 0.262 before ending near 0.250 at epoch 4. A light gray grid is visible.

Technically, this represents a model’s loss over training epochs. The loss does not show a strong sustained downward trend; instead, it oscillates around ~0.25, suggesting a plateau with noisy epoch-to-epoch variation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Grouped bar chart comparing sequence-length distributions for “source” and “target” datasets. The x-axis is labeled “# tokens per sequence” (ticks 0, 20, 40, 60); the y-axis is labeled “count” (ticks 0–100000 in 20000 increments). Legend: solid blue = “source”; orange with diagonal hatching = “target.” Most sequences are short: the first token-length bin has about 104,000 source and 94,000 target sequences; the second has about 60,000 source and 67,000 target; counts then drop sharply, with few sequences beyond ~20 tokens. Technical meaning: a histogram of tokenized sequence lengths showing that both datasets are dominated by short sequences, while target has slightly more mid-length sequences and slightly fewer very short ones than source.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph showing training curves over 30 epochs. The x-axis is labeled “epoch” (0–30); the y-axis has no title and is ticked 0.5, 1.0, 1.5, 2.0. A legend lists: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.” The blue train-loss curve starts near 2.3, drops sharply to about 0.5 by epoch 2, then declines gradually to roughly 0.25 by epoch 30. Both accuracy curves rise quickly and plateau near 0.9: train accuracy from about 0.15 at epoch 0, and test accuracy close to but slightly below train accuracy. The graph illustrates model convergence and a small train/test accuracy gap, suggesting reasonable generalization.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plotting training **loss** (vertical y-axis) against **epoch** (horizontal x-axis). The y-axis labels run from **0.225** to **0.350** in increments of **0.025**; the x-axis is labeled **0** through **4**. A blue loss curve begins above 0.350 at epoch 0, drops sharply, and reaches about **0.250** by roughly epoch 0.5. After that, the curve remains nearly flat around **0.245–0.250**, with only small fluctuations through epoch 4. Gray gridlines mark both axes. No title or legend is visible. The graph illustrates a typical model-training loss curve: rapid initial improvement followed by convergence/plateau, useful for assessing learning progress and potential saturation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D contour plot with horizontal axis labeled **x1** and vertical axis labeled **x2**. Visible tick labels: x1 = **−4, −2, 0**; x2 = **−3, −2, −1, 0**. Blue nested contour curves represent level sets of an objective function. An orange path with circular markers starts near the lower-left, around (−5, −2), and moves upward/rightward through several points, becoming densely clustered near (0, 0). The image likely illustrates an iterative optimization trajectory—such as gradient descent—converging toward a central optimum, with orange dots marking successive iterates over the blue objective landscape.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels: x1 = -4, -2, 0; x2 = -3, -2, -1, 0. Blue smooth curves form nested, contour-like level sets, mostly sweeping horizontally and curving upward on the left. An orange line connects circular markers, showing a discrete trajectory from about (-5, -2) upward/rightward to near (0, 0), then continuing nearly horizontally along x2 ≈ 0. No title or legend is visible. The image likely illustrates an iterative optimization or dynamical path relative to contour lines, converging toward a point near the origin.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph on a white background with a light gray grid. Visible text consists only of axis tick labels: x-axis “0, 10, 20, 30”; y-axis “0.0, 0.1, 0.2, 0.3”. There is no title, legend, or axis label. A single blue curve starts at approximately (0, 0), rises steeply to a peak near x ≈ 5 at y = 0.3, then decreases more gradually. It passes near y ≈ 0.22 at x = 10 and y ≈ 0.1 at x = 15, approaches a low near-zero baseline by x ≈ 20, and remains nearly flat from x ≈ 20 to 30 at about y ≈ 0.01. The graph illustrates a single-peaked, asymmetric pulse/curve with a fast rise and slower decay to an asymptote.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart of model training over 30 epochs, with a grid and no title or y-axis label. Visible axis text: x-axis “epoch” marked 0, 5, 10, 15, 20, 25, 30; y-axis ticks 0.5, 1.0, 1.5, 2.0. Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), “test acc” (dash-dot green).

The blue training-loss curve starts above 2.0 at epoch 0, drops sharply to about 0.5 by epoch 3, then declines gradually to roughly 0.3 by epoch 30. The magenta training-accuracy curve starts near 0.2, rises steeply, and plateaus around 0.85–0.9. The green test-accuracy curve appears after the first epoch, rises to about 0.85, and remains close to training accuracy with minor fluctuations.

Educational meaning: the curves show decreasing loss and increasing accuracy, indicating model learning and convergence; the small train/test accuracy gap suggests limited overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph with a single blue, monotonically decreasing curve. The vertical y-axis has tick labels **0.02, 0.04, 0.06, 0.08, 0.10**; the horizontal x-axis has tick labels **0, 10, 20, 30**. No title, axis labels, legend, or equation are visible. A gray grid overlays the plot. The curve starts near **y = 0.10 at x = 0**, drops steeply at first, then flattens gradually, ending near **y ≈ 0.02 at x ≈ 29**. This visually represents a nonlinear decay or inverse-type relationship, showing rapid initial decrease followed by slower decline.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot showing training **perplexity** versus **epoch**. Visible labels: y-axis “perplexity” with ticks 5, 10, 15; x-axis “epoch” with ticks 100, 200, 300, 400, and 500; legend “train”; gridlines are present. No title is shown.

The blue “train” curve begins above 15 perplexity near the start, drops steeply through roughly epoch 50, continues declining through about epoch 300, then plateaus near a low value around 1.5–2 through epoch 500. In machine-learning context, this indicates training loss/perplexity decreasing as training progresses, showing learning and eventual convergence; lower perplexity is better.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by axis labels only: y-axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and x-axis “epoch” (ticks 0, 1, 2, 3, 4), with a light grid. A single blue training-loss curve starts above 0.350 near epoch 0, drops steeply to about 0.260 by roughly epoch 0.5, reaches about 0.245 near epoch 0.9, shows a small spike to about 0.253 at epoch 1.0, then remains mostly flat around 0.245–0.250 through epoch 4, with minor fluctuations near epochs 3.8 and 4.0. The chart illustrates model training convergence: loss decreases rapidly early and then plateaus, indicating diminishing improvement in later epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a plot of an S-shaped tanh activation function: a blue curve rises monotonically from about −1 on the left to about 1 on the right, crossing 0 near x = 0. Axes are labeled **x** (horizontal) and **f(x)** (vertical). Grid lines and tick labels are visible: x ticks at **−2, 0, 2, 4**; y ticks at **−1.0, −0.5, 0.0, 0.5, 1.0**. An arrow points to the curve’s nearly flat upper-right region, labeled **“vanishing gradient.”** Educationally, the figure illustrates saturation of the tanh activation: where the function flattens near its limits, gradients become very small, contributing to the vanishing-gradient problem in neural networks.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled only by its axis labels, showing machine-learning training progress. The x-axis is labeled “epoch” with tick marks at 100, 200, 300, 400, and 500. The y-axis is labeled “perplexity” with tick marks at 5, 10, and 15. A legend in the upper-right reads “train” and corresponds to a single solid blue line. The training perplexity starts near 18 at epoch 0, drops steeply to about 11 by epoch 100, then declines more gradually: roughly 8 at epoch 200, 6 at epoch 300, 3.5 at epoch 400, and around 2.5 at epoch 500. Light gray grid lines are visible. Technically, the chart shows decreasing training perplexity over epochs, indicating improved language-model fit/learning during training. No other text or labels are present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2-D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **−3, −2, −1, 0** on x2. Blue concentric contour curves indicate a quadratic-like objective function with a minimum near the upper-right region. An orange trajectory of connected dots starts at roughly **(−5, −2)**, moves upward/right through intermediate points around **(−4, −1)** and **(−2, −0.2)**, then clusters densely near **(0, 0)**. The image likely illustrates gradient descent or an iterative optimization path converging toward the minimum of a convex function. No title or legend is present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot on a white background with a grid. The x-axis is labeled “x” with ticks at −50, −25, 0, 25, and 50. The y-axis is labeled “f(x)” with ticks at 0, 1000, 2000, 3000, and 4000.

A blue U-shaped curve represents a convex function, with its minimum near x = 0 and f(x) close to 0. Orange dots mark selected points on the curve, and orange line segments connect these points in a zigzag pattern, including long chords between distant points and shorter chords near the minimum. No title or legend is visible.

Technically, the figure illustrates a convex function and chords/secant segments between points on its graph; for a convex function, these segments lie above or on the curve.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart with a y-axis labeled **“loss”** (ticks: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and an x-axis labeled **“epoch”** (ticks: 0, 1, 2, 3, 4). A single blue curve begins near loss ≈0.28 just after epoch 0, drops sharply to about 0.25 by roughly epoch 0.5, then levels off near 0.245–0.247 with minor fluctuations through epoch 4. Gray gridlines are visible; there is no title or legend. Technically, it depicts a training-loss curve over epochs, showing rapid initial improvement followed by convergence/plateau, typical in machine-learning optimization.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with the y-axis labeled **“loss”** (ticks: 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and the x-axis labeled **“epoch”** (ticks: 0, 1, 2, 3, 4). A blue training-loss curve starts above 0.350 near epoch 0.2, drops steeply to about 0.300 by epoch 0.4 and about 0.275 by epoch 0.55, reaches roughly 0.250 near epoch 1, then flattens around 0.245–0.248 through epoch 4, with minor fluctuations. The plot has gridlines but no title or legend. Technically, it shows a model’s loss decreasing rapidly during early training and then plateauing, indicating convergence/stable learning on the training set.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A Cartesian line plot labeled **“x”** on the horizontal axis and **“f(x)”** on the vertical axis. The x-axis ticks are **−10, −5, 0, 5, 10**; the y-axis ticks are **−5, 0, 5**. Grid lines are visible.

A blue curve, representing f(x), oscillates over x = −10 to 10: it starts near (−10, 0), rises to a high peak near x ≈ −7.5, falls through zero, has a shallow local minimum near x ≈ −2, a small local maximum near x ≈ 2.5, then drops to a deep local minimum near (7, −7) before rising to (10, 0).

An orange straight segment connects two orange dots: one at the deep local minimum near x ≈ 7 and one at the endpoint x = 10, y = 0. This likely illustrates a secant line or average rate of change between those two points on the curve. No title or legend is present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph plotting **“loss”** on the y-axis against **“epoch”** on the x-axis. Visible axis labels: **loss**, **epoch**; y-axis ticks: **0.225, 0.250, 0.275, 0.300, 0.325, 0.350**; x-axis ticks: **0.0, 0.5, 1.0, 1.5, 2.0**. Gray gridlines are present.

A single blue line shows loss starting near **0.279** just after epoch 0, dropping sharply to about **0.254** near epoch 0.2. It then trends gradually downward to about **0.245** around epochs 0.6–0.7, fluctuates upward to about **0.256** near epoch 0.8, dips to about **0.245** near epoch 0.95, and continues fluctuating roughly between **0.245 and 0.26** through epoch 2.0, ending near **0.261**.

Technically, this depicts a model’s training loss over epochs, showing an initial rapid decrease followed by smaller oscillations around a low loss range. No legend or title is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart with x-axis labeled **“time”** (0.0–17.5, extending near 20) and an unlabeled y-axis with ticks from **−0.75 to 1.00**. Legend entries: **“lambda = 0.10”** (blue), **“lambda = 1.00”** (orange), **“lambda = 10.00”** (green), and **“lambda = 19.00”** (red).

All curves start near y=1.00. The blue curve decays very slowly and nearly linearly; the orange curve decays smoothly and monotonically; the green curve drops rapidly to zero and stays flat; the red curve oscillates between positive and negative values with decreasing amplitude, crossing zero repeatedly. The chart appears to illustrate how the parameter lambda affects a decay process, with larger lambda producing faster decay and, for lambda=19.00, nonphysical/oscillatory behavior consistent with numerical instability in a fixed-step solver. Visible text includes the axis label **time** and legend labels **lambda = 0.10, 1.00, 10.00, 19.00**.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph titled only by axis labels: x-axis “epoch” (ticks 0.0, 0.5, 1.0, 1.5, 2.0) and y-axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350). A single blue curve shows training loss decreasing sharply from about 0.314 near epoch 0.15 to about 0.250 by epoch 0.4, then flattening and fluctuating slightly around 0.245–0.251 through epoch 2.0, ending near 0.245. Gray gridlines are visible; no legend or title. The chart represents a machine-learning training-loss curve over epochs, illustrating rapid initial improvement followed by convergence/plateau.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot with no title or legend. The x-axis is labeled **“time”** and shows ticks **0, 10, 20, 30, 40**. The y-axis has ticks **0.0, 0.1, 0.2, 0.3** but no axis label. Four colored curves all decrease toward zero at different rates: a red curve starts highest near **0.30** and decays fastest; a green curve starts near **0.20**; an orange curve starts near **0.10**; and a blue curve starts near **0.05** and decays most slowly. The curves intersect in the early-to-middle time range, changing their relative ordering. Visually, the chart compares four exponential-like decay processes with different initial values and decay rates; the lack of a legend means the series are not individually identified.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph with y-axis labeled “loss” and x-axis labeled “epoch.” Y-axis ticks are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; x-axis ticks are 0, 1, 2, 3, and 4. A single blue curve starts above 0.350 near epoch 0.7, drops steeply to about 0.307 at epoch 1 and about 0.272 near epoch 1.5, then flattens, reaching roughly 0.253 at epoch 2, 0.245 at epoch 3, and about 0.243 at epoch 4. Gray gridlines are visible. No title or legend is present. Educational meaning: a typical training/optimization loss curve showing decreasing loss over epochs and eventual plateau/convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a Cartesian plot with an x-axis labeled “x” (ticks −10, −5, 0, 5, 10) and a y-axis labeled “f(x)” (ticks 0, 20, 40, 60, 80, 100). A blue U-shaped curve, consistent with a quadratic such as f(x)=x², has its minimum at (0,0) and reaches y=100 at x=−10 and x=10. Orange dots are plotted at discrete points along the right half of the curve (x≥0), including near the origin, around x=1–4, and at x=10; they are connected by orange line segments. The plot contrasts a continuous quadratic curve with a discrete sampling/piecewise-linear approximation. Only the axis labels and numeric tick labels are visible; there is no title or legend.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap showing a 2×10 grid of attention-like values with a white-to-dark-red color scale. Vertical axis is labeled “Queries” with rows 0 and 1; horizontal axis is labeled “Keys” with ticks at 0 and 5. Row 0 has one dark red cell at Key 0 (highest value, near or above 0.4) and near-white cells elsewhere. Row 1 has light salmon cells from Key 0 through Key 5, then near-white cells. The colorbar at right is labeled 0.0, 0.2, and 0.4, with darker red indicating higher values. The figure likely represents attention weights from two queries over sequential keys, showing Query 0 focuses strongly on Key 0, while Query 1 moderately attends across Keys 0–5.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph shows a single blue curve decaying smoothly from upper-left to lower-right. The horizontal axis has tick labels **0, 10, 20, 30, 40, 50**; the vertical axis has labels **0.0, 0.5, 1.0, 1.5**, with the curve starting near 1.8 at x = 0. A light gray grid is visible behind the plot. There is no title, legend, or axis-label text. The curve resembles exponential decay: steep decline early, then flattening toward zero as x increases. Its educational/technical meaning is a decreasing quantity over time or another independent variable, useful for illustrating exponential or asymptotic decay, though the exact function is not labeled.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A two-dimensional Cartesian plot with no title, axis labels, legend, or visible text beyond tick labels. The y-axis shows −1.0, −0.5, 0.0, 0.5, and 1.0; the x-axis shows −2, 0, and 2. A solid blue curve is a cosine-like wave with amplitude 1 and period 2: it peaks at about (−2, 1), falls to a trough near (−1, −1), peaks at (0, 1), falls to a trough near (1, −1), and peaks again at (2, 1). A dashed magenta straight segment runs from approximately (−1.5, 0), a zero crossing of the curve, down to (1, −1), the curve’s minimum. This likely illustrates a chord/secant line or average rate of change between two points on the function.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A scatter plot with axes labeled **x** (0 to 5) and **y** (−1 to 5), plus a grid. Orange/light-orange dots are scattered around a nonlinear blue “Truth” curve. A purple dashed “Pred” line is horizontal at approximately y = 2.3. The legend in the upper right shows “Truth” as a solid blue line and “Pred” as a dashed purple line.

The blue Truth curve starts near (0, 0), rises to a peak near x ≈ 2 at y ≈ 3.5, then declines, reaching about y ≈ 1.3 near x ≈ 4.3 before slightly turning upward. The orange points follow the general curved trend with visible noise, including a high point near y ≈ 4.3. The plot illustrates a prediction model that outputs a constant value while the true relationship is nonlinear, suggesting underfitting or model misspecification.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A mathematical plot with a blue upward-opening parabola whose vertex is at (0, 0) and whose endpoints reach about (−2, 2) and (2, 2), consistent with y = x²/2. A dashed magenta/purple secant line connects two points on the curve: approximately (−1.5, 1.1) on the left and (1, 0.5) on the right, lying above the curve between them. The graph has a black border and gray grid. Visible axis labels/ticks: x-axis “−2”, “0”, “2”; y-axis “0.0”, “0.5”, “1.0”, “1.5”, “2.0”. No title or legend. Educational meaning: illustrates a secant/chord on a convex parabola, often used in calculus or convexity discussions.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart plotting training **loss** (y-axis, approx. 0.24–0.32) against **time (sec)** on a logarithmic x-axis from 10⁻² to 10¹. Legend entries: **gd** (blue solid), **sgd** (magenta dashed), **batch size=100** (green dash-dot), and **batch size=10** (red dotted). All curves trend downward toward loss ≈0.24–0.25. The red “batch size=10” curve drops quickly from ≈0.31 near 10⁻² sec with some fluctuation; the magenta “sgd” curve appears later near 10⁻¹ sec and falls sharply from above 0.32 before oscillating. The chart illustrates comparative convergence speed/stability of gradient-descent variants and batch sizes over wall-clock time.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A rectangular coordinate plot shows a blue U-shaped parabola labeled **f(x)** on the vertical axis and **x** on the horizontal axis. The grid has x-axis ticks at **−10, −5, 0, 5, 10** and y-axis ticks at **0, 20, 40, 60, 80, 100**. The blue curve has its minimum at **(0, 0)** and rises symmetrically to about **100** at **x = ±10**, consistent with the quadratic function **f(x) = x²**. On the right branch, orange dots connected by an orange line sample the curve from about **x = 3** to **x = 10**, including the endpoint near **(10, 100)**. The image illustrates a convex quadratic function and discrete sampling along its positive-x branch; no explicit equation is printed.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot showing “loss” on the vertical axis versus “epoch” on the horizontal axis. The y-axis tick labels are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; the x-axis tick labels are 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve begins near/above 0.350 around epoch 0.25, falls steeply to about 0.276 at epoch 0.5, reaches roughly 0.244 near epoch 1.0, then plateaus with small fluctuations near 0.243–0.245 through epoch 2.0. Gridlines are visible. No title or legend is shown. Technically, this depicts decreasing loss over training epochs, with rapid initial improvement followed by convergence/plateau.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot titled only by its axis labels: the x-axis is labeled **“epoch”** with ticks 1 through 5, and the y-axis is labeled **“loss”** with ticks 20, 30, 40, and 50. A single blue line shows loss decreasing steeply from about 48 at epoch 1 to about 17 at epoch 2, then declining gradually to roughly 14 at epoch 3, about 13.5 at epoch 4, and about 13 at epoch 5. Gridlines are visible. In machine-learning context, this depicts a training-loss curve: rapid initial improvement followed by flattening, suggesting the model is approaching convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by axis labels only: vertical axis “loss” (ticks 0.225, 0.250, 0.275, 0.300, 0.325, 0.350) and horizontal axis “epoch” (ticks 0.0, 0.5, 1.0, 1.5, 2.0). A single blue curve starts above 0.350 near epoch 0.1, drops steeply to about 0.250 by epoch 0.5, then flattens and oscillates near 0.245–0.250 through epoch 2.0. Gridlines are visible. The plot represents a training/optimization loss curve, showing rapid initial decrease followed by plateau/convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A simple geometry diagram on a white background: a light-blue circular shape with a black outline, drawn like a Pac-Man with a wedge-shaped opening pointing right. There is no visible text or OCR. Two black dots sit on the circular rim near the upper-right and lower-right edges of the opening, and a straight black line connects them across the open wedge. The image likely illustrates a chord joining two points on a circle, with the removed sector/central angle shown by the Pac-Man-like cutout. It may be used to discuss arcs, chords, sectors, or central angles in circle geometry.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart of training curves over 30 epochs. The x-axis is labeled “epoch” with ticks 0, 5, 10, 15, 20, 25, 30. The unlabeled y-axis has ticks 0.5, 1.0, 1.5, and 2.0. A legend identifies three series: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (dash-dot green). The train-loss curve starts near 2.2, falls steeply in the first few epochs, then declines slowly toward about 0.2 by epoch 30. Both accuracy curves rise quickly early and then plateau near 0.9; train and test accuracy remain close. The plot has a light grid. Technically, it shows a model converging: loss decreases while training and test accuracy increase and stabilize, with little train–test gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Numeric tick labels include **-4, -2, 0** on x1 and **-3, -2, -1, 0** on x2. Blue curved contour lines show level sets of a function over the x1–x2 plane. An orange trajectory—orange dots connected by a thin orange line—starts near the lower left, around (-5, -2), and moves upward/right toward approximately (0, 0), with points becoming denser near the end. This visually represents an iterative optimization process, such as gradient descent, converging toward a minimum or stationary point on a 2D objective/loss surface. No title, legend, or other visible text beyond axis and tick labels.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a line graph titled only by its axis labels: vertical **“loss”** and horizontal **“epoch.”** The y-axis shows ticks at **0.05, 0.10, 0.15, 0.20**; the x-axis shows **50, 100, 150, 200, 250**. A single solid blue curve starts near **0.20 loss at epoch 0**, drops steeply to roughly **0.06 by epoch 50**, then declines more gradually: about **0.035 at epoch 100**, **0.025 at epoch 150**, and near **0.02 by epochs 200–250**. Faint grid lines are visible. The plot has no title or legend.

Technically, this is a typical machine-learning training-loss curve: decreasing loss over epochs indicates the model is learning and converging toward a plateau. It can be cited as evidence of training progress and diminishing returns after early epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with no title, legend, or axis labels. The x-axis has labeled ticks at 0, 10, 20, and 30. The y-axis has labeled ticks from 0.25 to 0.50 in increments of 0.05, with horizontal and vertical gridlines.

A single blue line remains flat at y = 0.50 from x = 0 to about x = 14, then drops steeply to y = 0.25 by about x = 15. It stays flat at y = 0.25 through x = 30. The graph represents a step-like or threshold function, showing an abrupt transition from 0.50 to 0.25 rather than a gradual change. Visible text/OCR: x-axis “0”, “10”, “20”, “30”; y-axis “0.25”, “0.30”, “0.35”, “0.40”, “0.45”, “0.50”.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plotting training **loss** on the y-axis against **epoch** on the x-axis. The y-axis tick labels are 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350; the x-axis tick labels are 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve begins above 0.350 near epoch 0, drops steeply to about 0.250 by epoch ~0.7, then flattens with small fluctuations, ending near 0.248 at epoch 2.0. Gray grid lines are visible. There is no title or legend. The graph illustrates model loss decreasing rapidly early in training and then plateauing, suggesting convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D Cartesian graph labeled “x” on the horizontal axis and “f(x)” on the vertical axis, with gridlines and ticks at x = −2, −1, 0, 1, 2 and f(x) = 0, 2, 4, 6, 8. A solid blue U-shaped convex curve has its minimum at (1, 0), passes through (0, 1), (−1, 4), (2, 1), and rises to about (−2, 9). A dashed magenta straight line runs from the upper left to the curve’s minimum at (1, 0), lying above the curve for x < 1; it is not horizontal at the vertex, so it is not the tangent there. The figure illustrates a convex function and a straight line intersecting at its minimum, likely for discussing secants, tangents, or linear approximations.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a line graph titled only by its axis labels: x-axis “Row (position)” ranges from 0 to 60, and y-axis values range from -1.0 to 1.0 with gridlines. A legend identifies four sinusoidal curves: “Col 6” (solid blue), “Col 7” (dashed magenta), “Col 8” (dash-dot green), and “Col 9” (dotted red).

The curves show phase-shifted oscillations with amplitudes near ±1: Col 6 begins near 0, peaks near row 9, reaches a minimum near row 29, and peaks again near row 44. Col 7 starts near 1, reaches minima around rows 20 and 53, and peaks near row 34. Col 8 starts near 0, peaks around row 16, reaches a minimum near row 44, and rises toward row 60. Col 9 starts near 1, has a minimum near row 30, and rises toward a peak near row 58.

Technically, the plot illustrates column-wise sinusoidal patterns or phase-shifted periodic features across row positions, likely in a data matrix or signal-analysis context.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D plot with horizontal axis labeled “x1” and vertical axis labeled “x2.” Tick labels are −4, −2, 0 on x1 and −3, −2, −1, 0, 1 on x2. The background shows several smooth blue curves, roughly hyperbola-like level sets or contours. An orange polyline connects orange dot markers, starting near (−5.5, −2), zigzagging upward and downward with decreasing amplitude, then flattening into closely spaced dots along x2 ≈ 0 from about x1 = −3 to −1. No title, legend, or equations are visible. The image appears to illustrate an iterative numerical/optimization trajectory converging over contour curves, useful for explaining convergence behavior, but the specific method is not labeled.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A Cartesian graph plots a smooth blue function labeled **f(x)** on the vertical axis against **x** on the horizontal axis, with gridlines. The x-axis spans about −1 to 2; the f(x)-axis spans about −1 to 2. Two labeled arrows identify features on the curve: **“local minimum”** points to a shallow dip near x ≈ −0.3, while **“global minimum”** points to the lowest dip on the shown graph near x ≈ 1.1. The curve rises to about f(x)=1 at x=−1 and to about f(x)=2 at x=2. Educational meaning: the figure illustrates the difference between a local minimum (lower than nearby points but not the lowest overall) and a global minimum (the lowest value shown over the displayed domain). Visible text/OCR: “f(x)”, “x”, “local minimum”, “global minimum”.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing four decaying curves. The horizontal axis is labeled **“time”** with ticks at 0, 10, 20, 30, and 40. The vertical axis is unlabeled and ranges from 0.0 to 1.0 in increments of 0.2.

A legend identifies the curves:
- **beta = 0.95** — blue
- **beta = 0.90** — orange
- **beta = 0.60** — green
- **beta = 0.00** — red

All curves begin at approximately 1.0 at time 0 and decay toward 0. The red curve (**beta = 0.00**) drops immediately to 0. The green curve decays quickly, approaching 0 near time 10. The orange and blue curves decay more slowly; the blue curve (**beta = 0.95**) is the slowest and remains highest at time 40. The chart illustrates how increasing beta produces a slower exponential decay over time.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap with a white-to-dark-red color scale. The x-axis is labeled **“Sorted training inputs”** (ticks 0, 20, 40) and the y-axis **“Sorted testing inputs”** (ticks 0, 10, 20, 30, 40; 0 at top). A vertical colorbar on the right is labeled at **0.02, 0.04, and 0.06**, with darker red indicating larger values and white indicating lower values.

The main visual pattern is a broad diagonal band of higher values running from the top-left toward the bottom-right, showing correspondence between similarly sorted training and testing inputs. Off-diagonal regions are mostly pale/white, indicating low values. The darkest red area is at the bottom-right corner, exceeding the top colorbar label, and there are also darker red patches near the upper-left. No title or legend beyond the colorbar is visible. The image represents a matrix, likely a similarity, kernel, or relationship matrix between sorted training and testing inputs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph showing machine-learning training curves over 30 epochs. The x-axis is labeled “epoch” with ticks at 0, 5, 10, 15, 20, 25, and 30; the y-axis has ticks at 0.5, 1.0, 1.5, and 2.0. The legend lists: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.”

Train loss starts near 2.2, drops sharply in the first few epochs, then declines gradually toward about 0.2 by epoch 30. Train accuracy rises rapidly from low values to roughly 0.95 and remains nearly flat. Test accuracy starts around 0.7, rises to roughly 0.85–0.9, and then plateaus slightly below train accuracy.

The figure demonstrates fast initial learning, decreasing training loss, and a small but persistent gap between training and test accuracy, which may indicate limited generalization or mild overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a 2D contour plot with axes labeled **x1** (horizontal) and **x2** (vertical). Visible tick labels include **−4, −2, 0** on x1 and **0, −1, −2, −3** on x2. Blue curved lines form nested level sets/contours of an objective function, elongated roughly horizontally. An orange optimization trajectory begins at a point near **(−5.2, −2)**, moves diagonally upward-right to about **(−3, 0)**, then proceeds horizontally right along **x2 = 0** toward the origin. Orange dots mark successive iterates, becoming denser near **x1 = 0**. Technically, this appears to illustrate an iterative optimization process—such as gradient descent—on a function with curved contours, with the trajectory approaching a minimum near the origin. No title or legend is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot with a single blue curve on a white background and gray grid. Visible tick labels: x-axis “0”, “10”, “20”, “30”; y-axis “0.0”, “0.1”, “0.2”, “0.3”. No title or axis labels are visible.

The curve begins at approximately (0, 0.3), decreases smoothly in an S-shape, passes through about (10, 0.15), and flattens near y ≈ 0.01 after x ≈ 20. This represents a monotonic decreasing sigmoid-like function, useful for illustrating decay, survival, or transition behavior; no specific domain is labeled.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a 2D line graph with a grid and no title, legend, or axis labels. The horizontal axis shows ticks at **−2, 0, 2**; the vertical axis shows ticks at **0.5, 1.0, 1.5, 2.0, 2.5**. A solid blue curve rises nonlinearly from left to right, appearing convex/exponential-like. A dashed magenta line intersects the curve at two points, one on the left and one near the right, forming a secant/chord across the curve. This visually illustrates a secant line and likely the average rate of change between two points on a nonlinear function. There is no visible mathematical equation or text beyond the numeric tick labels.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot showing training perplexity versus epoch. The x-axis is labeled “epoch” with ticks at 100, 200, 300, 400, and 500. The y-axis is labeled “perplexity” with ticks at 5, 10, and 15. A legend in the upper right labels the blue curve “train.” The curve starts near 17–18 perplexity at the first epochs, drops steeply before about epoch 70–100, then flattens near a perplexity of about 2 and remains nearly constant through epoch 500, with tiny slight bumps around epochs 120 and 280. Gridlines are visible. The chart illustrates model training convergence: training perplexity falls rapidly early and plateaus, suggesting the model has largely stopped improving on the training data. No title or other text is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph plotting training “loss” (y-axis) against “epoch” (x-axis). Visible tick labels: y-axis 0.05, 0.10, 0.15; x-axis 50, 100, 150, 200. A single blue curve begins near 0.18 at epoch 0, falls steeply to roughly 0.06 by epoch 50, then declines more gradually, flattening around 0.03–0.04 by epoch 200 with minor fluctuations. Gray gridlines are present. Technical meaning: a machine-learning learning curve showing loss decreasing over training epochs, indicating model convergence/improvement; the plateau suggests diminishing returns after early epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A light blue, irregular convex pentagon with a black outline, shown against a white background. The pentagon has five sides and five corners. Inside it, two black dots are connected by a straight black line segment. The upper dot is located toward the upper-right area, and the lower dot is toward the lower-middle area; the connecting segment runs roughly vertically and stays entirely within the pentagon. There is no visible text, labeling, table, diagram legend, or logo. The image likely illustrates a geometric concept such as a line segment lying inside a convex polygon or connecting two interior points.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart plotting training **perplexity** (y-axis) against **epoch** (x-axis). Visible text: y-axis label “perplexity” with ticks at 5, 10, and 15; x-axis label “epoch” with ticks at 100, 200, 300, 400, and 500; legend label “train” for the blue line. The blue training curve starts high, near 17–18, then falls steeply: around 10 at epoch 100, near 5 around epoch 160–170, and close to 1 by roughly epoch 220. A small bump appears near epoch 250, after which the curve stays nearly flat through epoch 500. Gridlines are visible. Educational/technical meaning: it shows training-loss improvement over time, indicating the model’s training perplexity decreases and largely plateaus, suggesting convergence on the training set.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A heatmap with a vertical axis labeled **“Queries”** (ticks **0, 1**) and a horizontal axis labeled **“Keys”** (ticks **0, 5**). A colorbar on the right ranges from **0.0** (white/light) through **0.2** to about **0.4** (dark red), indicating that darker colors represent higher values.

The matrix has two rows. Query 0 shows one dark red cell at Key 0, with the remaining cells nearly white. Query 1 shows light-orange/red values across Keys 0 through approximately 5, then near-white cells afterward. The image likely visualizes attention weights or a query–key score/mask matrix: Query 0 has a strong value at Key 0, while Query 1 has moderate values over an initial block of keys. Visible text/OCR: **Queries**, **Keys**, **0**, **1**, **0**, **5**, **0.0**, **0.2**, **0.4**.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap/ matrix plot labeled **“Queries”** on the y-axis (ticks 0, 2, 4, 6, 8) and **“Keys”** on the x-axis (ticks 0 and 5). A colorbar on the right ranges from **0.00** to **1.00**, with labels **0.00, 0.25, 0.50, 0.75, 1.00**, using white/light pink for low values and dark red for high values. The main visual feature is a dark-red diagonal from top-left to bottom-right, indicating high values (~1.00) where each query matches the same-index key. All off-diagonal cells are near white/very light pink, indicating near-zero values. The plot likely represents an identity-like attention-weight or similarity matrix: queries attend strongly only to their corresponding keys, which is an educational/technical illustration of a diagonal or self-alignment pattern.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a two-axis plot labeled **x1** (horizontal) and **x2** (vertical). Tick labels visible are x1: **−4, −2, 0** and x2: **−3, −2, −1, 0**. Blue nested elliptical contour lines curve across the plot. An orange path of connected dots starts near the lower left at approximately (x1, x2) = (−5.3, −2), moves upward and rightward through several points, and ends near (−1, 0), where the dots become dense. No title or legend is visible. The plot appears to illustrate an iterative optimization or gradient-based trajectory converging toward the center/minimum of the blue quadratic-like contours.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph on Cartesian axes: horizontal axis labeled “x” with ticks −2, −1, 0, 1, 2; vertical axis labeled “f(x)” with ticks −5, 0, 5. A blue curve rises from lower left to upper right, flattening near the origin. An arrow points to the origin (0,0), labeled “saddle point.” The curve resembles f(x)=x³. Educational meaning: at the labeled saddle point the slope is zero, but it is not a local maximum or minimum; the function is momentarily flat and then continues increasing, illustrating a stationary point/saddle point and inflection behavior. Visible text/OCR: “f(x)”, “x”, “saddle point”, and axis tick labels.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap/matrix plot with y-axis labeled **“Row (position)”** (ticks 0, 10, 20, 30, 40, 50) and x-axis labeled **“Column (encoding dimension)”** (ticks 0 and 20). A colorbar at right ranges from **−1.0** to **1.0** with labels **−1.0, −0.5, 0.0, 0.5, 1.0**, using a white-to-dark-blue scale.

The main subject is a two-dimensional encoding matrix. Its left columns show irregular, row-dependent alternating light/dark patches, while the right columns form mostly uniform, regular vertical blue/white stripes across rows. This visualizes how values differ by row position and encoding dimension; it appears to be a positional-encoding or embedding-style heatmap. No other text or labels are visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph showing machine-learning training curves over 30 epochs. Visible labels: x-axis “epoch” with ticks 0, 5, 10, 15, 20, 25, 30; y-axis ticks 0.5, 1.0, 1.5, 2.0, with no axis title. Legend entries: “train loss” (solid blue), “train acc” (dashed magenta), and “test acc” (dash-dot green).

The train loss starts near 2.3, drops sharply within the first epoch to below 0.8, then declines gradually to about 0.3 by epoch 30. Train accuracy starts near 0.2, jumps to roughly 0.75 by epoch 1, then rises slowly toward about 0.9. Test accuracy starts around 0.65 and plateaus near 0.85–0.9, closely tracking train accuracy with only a small late gap. A grid is present.

Educational meaning: the plot demonstrates model convergence, rapid early learning, and a small train–test accuracy gap, suggesting good generalization on this metric.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by axis labels only: y-axis “loss” (ticks 0.05, 0.10, 0.15, 0.20) and x-axis “epoch” (ticks 50, 100, 150, 200, 250, 300). A single blue curve starts near loss 0.20 at epoch 0, drops steeply through about 0.06 near epoch 50 and 0.04 near epoch 100, then gradually flattens, ending near 0.02 by epoch 300. Gray gridlines are visible; there is no legend. Educational/technical meaning: a typical machine-learning training-loss curve, showing rapid early improvement followed by plateau/convergence as training epochs increase.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2D regression plot with axes labeled **x** (0–5) and **y** (−1–5), plus gridlines. Orange scatter points show observed data with noise. Two model curves are plotted and identified in the top-right legend: a solid blue line labeled **“Truth”** and a dashed magenta line labeled **“Pred.”** The Truth curve starts near y=0 at x=0, peaks around y≈3.5 near x≈1.9, falls to y≈1.35 near x≈4.2, then rises slightly. The Pred curve starts near y≈2.1, reaches a flatter peak of about y≈2.9 near x≈2, and declines gently. Educational meaning: the prediction curve is smoother and damped compared with the true function, showing underfitting and failure to capture the full amplitude/shape of the data-generating curve.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Heatmap with y-axis labeled “Sorted testing inputs” (ticks 0, 10, 20, 30, 40) and x-axis labeled “Sorted training inputs” (ticks 0, 20, 40). A vertical colorbar at right is labeled 0.0, 0.2, and 0.4, with pale beige/white indicating low values and dark red indicating high values.

The main visual feature is a strong dark-red diagonal band running from top-left to bottom-right across a mostly pale background. This indicates high correspondence or similarity between correspondingly sorted training and testing inputs; off-diagonal entries are close to zero. There is no visible title or legend beyond the axis labels and colorbar. The image likely illustrates a similarity/kernel matrix or alignment between sorted training and test samples.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 3D wireframe plot of a blue saddle-shaped surface, characteristic of a hyperbolic paraboloid. The plot has labeled horizontal axes **x** and **y**, each with ticks **−1, 0, 1**. The vertical axis shows ticks **1, 0, −1**. A small red mark/dot appears near the central saddle point at the origin. The surface curves upward in one direction and downward in the perpendicular direction, illustrating a saddle point—relevant in multivariable calculus and optimization as a point that is a minimum along one axis and a maximum along another. No title or legend is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows eight attention-weight heatmaps in a 2×4 grid, labeled **Head 1**, **Head 2**, **Head 3**, and **Head 4** across both rows. Axes are labeled **Query positions** (vertical, ticks 0 and 5) and **Key positions** (horizontal, ticks 0 and 5). A shared colorbar on the right ranges from **0.0** (white/light) to **0.6** (dark red), indicating attention weight magnitude.

Dark red cells show high attention between specific query and key positions. The patterns differ by head: some concentrate near the earliest key positions, some show diagonal-like structure, and others show broader horizontal or vertical bands. The bottom row’s Head 4 has a prominent strong band near higher key positions.

Educational/technical meaning: these are attention maps, likely from a transformer model, visualizing how different attention heads distribute focus from query positions to key positions. The two rows are not labeled, so their distinction cannot be determined from the image alone.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Plot with horizontal axis labeled **x1** (ticks −4, −2, 0) and vertical axis labeled **x2** (ticks −2, 0, 2). No title, legend, or other text is visible. The main visual elements are several unlabeled blue contour-like curves and an orange zigzag path connecting circular markers. The orange path starts near (−5, −2), spikes up to about (−4.5, 2.8), then oscillates with decreasing amplitude toward approximately (0, 0). Educational/technical meaning: a 2D contour plot with an iterative optimization trajectory, where orange dots and lines likely represent successive parameter updates moving toward a minimum; the zigzagging suggests instability or oscillation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line graph plotting training **loss** against **epoch**. The y-axis is labeled “loss” with tick marks at 0.225, 0.250, 0.275, 0.300, 0.325, and 0.350. The x-axis is labeled “epoch” with ticks at 0.0, 0.5, 1.0, 1.5, and 2.0. A single blue curve starts near/above 0.350 at the left, drops steeply to about 0.280–0.250 before epoch 0.5, then flattens around 0.245–0.250 through epoch 2.0, with minor fluctuations. Gray gridlines are visible. No title, legend, or logos appear. The chart illustrates a typical model-training loss curve: rapid improvement early, followed by plateau/convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A photograph of two cats—one light orange/brown and one gray/tabby—is overlaid with a regular grid of colored bounding boxes (red, green, blue, cyan, magenta). The boxes vary in size and position around evenly spaced centers across the image. The plot has inverted y-axis labels **0, 100, 200, 300, 400, 500** and x-axis labels **0, 200, 400, 600**; no other visible text is present. Technically, this resembles an object-detection visualization of anchor boxes or prior boxes: multiple candidate regions at different scales/locations tiled over an image, typically used to match objects during training in models such as Faster R-CNN, SSD, or YOLO-style detectors. The cats are partially obscured by the dense colored rectangles, illustrating how anchor proposals cover an image.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2×4 grid of eight square image panels showing cats photographed from above, most lying or sprawled with limbs extended. Each panel has a strong false-color tint: top row includes pink/white, blue, green, and blue/white cats; bottom row includes dark blue/purple, cyan, purple, and green/white cats. Backgrounds are dark and indistinct. No visible text, labels, numbers, or OCR. The image likely illustrates color augmentation or false-color preprocessing for computer-vision datasets, showing how identical or similar cat imagery can vary in hue and crop rather than depicting natural cat coat colors.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2×4 grid of eight small images showing the same subject—a pale, cat-like animal lying belly-up with limbs spread—on a dark background with faint textured patterns. No legible text, labels, or OCR is visible. Each panel applies a different color tint: the top row ranges from bright yellow-green and green to muted pale green; the bottom row includes magenta/pink, olive/yellow, light cyan/blue, and red/crimson. The repeated pose and framing indicate comparison of color variants, likely illustrating image processing, false-color visualization, color filtering, or data augmentation rather than eight different animals.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a large passenger airplane, appearing to be a wide-body jet, on an airport tarmac under an overcast, gray sky. The aircraft has a mostly white fuselage with a dark-colored tail fin. Its landing gear is deployed, with the nose and main wheels visible on the ground. The plane is viewed from a front-left angle. In the foreground, there are indistinct airport structures or equipment, including what looks like a dark container and yellow/orange framework, possibly ground support equipment. No visible text, labels, logos, or markings are legible due to image blurriness. The image is relevant to aviation, aircraft ground operations, and airport environments.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot showing three decreasing convex curves over x from 0.0 to 1.0; y-axis ticks are 0, 1, 2, 3, 4. All curves begin near y≈4.7 at x=0 and approach 0 near x=1.0. The legend (upper right) reads: **gamma=0.0** (solid blue), **gamma=1.0** (dashed orange), and **gamma=5.0** (dash-dot green). The green curve decays fastest, orange is intermediate, and blue decays slowest. Axes have no labels or title. The plot illustrates how increasing the parameter **gamma** increases the decay rate of a function, a common technical/educational visualization of parameter-dependent exponential-like decay.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Square, low-resolution close-up image showing a blurry tan/beige surface with soft brown streaks and ridges. Dark areas appear at the top edge and lower center, possibly background or shadow. No visible text, labels, diagrams, logos, or recognizable objects are present. The image appears to be an extreme macro or cropped detail—possibly skin or another textured material—but the subject cannot be identified with certainty from the visual information alone. It has no discernible educational or technical meaning without context.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution, slightly blurry image of a light orange/cream-colored cat lying on its back or side on a dark, possibly blue-black surface. The cat’s head is at the left, its body extends horizontally, and its legs are splayed outward; the tail curls upward near the right side. The background is mostly dark, with some indistinct lighter streaking below the cat. A thin black border frames the image. No visible text, labels, diagrams, tables, or logos are present. The image has no clear educational or technical annotation; it primarily depicts an animal in a relaxed, exposed pose and may serve as a low-quality example image of a cat.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a square 4×4 grid (matrix) with thick black borders and white cells. The visible entries, read left to right by rows, are:

Row 1: 0, 0, 0, 1  
Row 2: 0, 0, 2, 3  
Row 3: 0, 2, 0, 3  
Row 4: 4, 6, 6, 9

There are no labels, captions, or other text. The main subject is a numerical matrix/table of integers. Its educational or technical meaning is not specified in the image; it could represent a matrix in algebra, a table of counts, or another grid-based data structure.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a blurry, low-resolution close-up photograph with no visible text, labels, diagrams, or logos. It appears to show a light orange/cream-colored cat lying down, with one limb/paw raised and angled toward the upper left, showing what may be paw pads. The background is mostly dark, with a slightly lighter brown area in the upper left corner. The cat’s head or ear is partially visible at the lower left. Because of the heavy blur and tight crop, exact anatomical details and the cat’s posture are difficult to confirm; the image has no clear educational or technical content beyond being a casual pet photograph.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 2×5 grid of unrelated color photographs: top row shows a rocky river and forest, sliced mango and red fruit in a basket, a green forest trail, a waterfall at night with lights, and a mountain lake reflection. Bottom row shows watermelon slices on a plate, a yellow flower, a forest waterfall, a blue bird on a flowering branch, and a brown bear by water.

Every panel contains the same overlay: a small white square outline with a yellow crescent/C-shaped symbol inside, positioned at different locations. No readable text or OCR is visible. The collage appears to demonstrate a repeated visual marker across diverse image categories, likely for image watermarking, detection, or annotation, but no labels explain its exact technical purpose.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A coordinate plot overlaid on a photo of a light-brown puppy (left) and a gray tabby kitten with its mouth open (right). The y-axis runs from 0 at top to 500 below, and the x-axis shows ticks at 0, 200, 400, and 600. A thick blue rectangle bounds both animals, roughly spanning x≈100–680 and y≈65–510. Two red vertical lines cross the image near x≈150 and x≈580; two green horizontal lines cross near y≈110 and y≈440. Visible text is limited to axis tick labels: 0, 100, 200, 300, 400, 500 on the y-axis and 0, 200, 400, 600 on the x-axis. The image illustrates image-coordinate systems and bounding-box annotation in computer vision/object detection.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is an educational diagram of a 2D transposed convolution with stride 2. Visible Chinese labels are 输入 (input), 核张量 (kernel tensor), 转置卷积（步幅2） (transposed convolution, stride 2), and 输出 (output). The input 2×2 matrix is [[0,1],[2,3]], and the kernel is also [[0,1],[2,3]]. The equation shows the 4×4 output as the sum of four shifted/scaled kernel contributions: a zero 2×2 block at top-left plus placements for input values 1, 2, and 3. The resulting output matrix is [[0,0,0,1],[0,0,2,3],[0,2,0,3],[4,6,6,9]]. It illustrates how stride-2 transposed convolution expands a 2×2 input to a 4×4 output by scattering each input value multiplied by the kernel and summing overlaps.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a fluffy, light orange and white tabby cat lying on a dark, possibly fabric-covered surface. The cat is positioned on its back or side in a relaxed, sprawling pose with its four legs splayed outward and slightly upward, resembling a "dead bug" posture. Its tail is curled towards the right side of the frame. The image is low-resolution, blurry, and appears to be an older digital photograph. 

There is no visible text, OCR, labels, or diagrams present. The image does not have a specific educational or technical meaning; it functions as a casual, candid pet photograph illustrating feline resting behavior.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a 4-by-2 grid of eight small square panels showing the same cat-like animal figure against a dark background. Each panel applies a different color cast: the top row shows bluish-gray, magenta/purple, cyan/blue, and green versions; the bottom row shows bluish-gray, magenta/purple, bluish-gray, and tan/yellow versions. The animal’s pose is unchanged across panels, with visible limbs and tail. No legible text, labels, axes, tables, or logos are present. The grid likely illustrates image color augmentation or repeated image samples with altered color channels, useful for computer-vision or machine-learning examples.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A plotted image of a light-brown puppy lying beside a gray tabby kitten on a white background. Colored bounding boxes are overlaid to illustrate anchor/proposal boxes in object detection, parameterized by scale `s` and aspect ratio `r`.

Visible labels (OCR):
- Cyan: `s=0.75, r=0.5`
- Blue: `s=0.75, r=1`
- Magenta: `s=0.75, r=2`
- Green: visible as `5, r=1` (likely `s=0.5, r=1`; left part obscured)
- Red: `s=0.25, r=1`

Axes show coordinates with ticks at 0, 200, 400, 600 horizontally and 200, 300, 400, 500 vertically; a `0` appears near the top-left. The boxes vary in size and aspect ratio around the puppy, with the magenta box extending over the kitten. Educational meaning: visualizing how scale and aspect-ratio parameters change bounding-box coverage.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A rectangular image is shown inside a black plot frame with labeled axes. The x-axis ticks read 0, 100, 200, 300, and 400; the y-axis ticks read 0, 100, and 200, with 0 at the top (inverted image coordinates). There is no title, legend, or other visible text.

The main subject is an abstract, heavily textured, landscape-like image. The upper portion contains swirling pale pink, white, and blue forms resembling a cloudy sky. Across the middle are dark blue-green horizontal bands suggestive of distant hills or water. The lower area is a noisy mix of brown, green, red, blue, and ochre patches, resembling vegetation or terrain. The image has a painterly, pixelated, or algorithmically distorted appearance.

Technically, it appears to be displayed as a raster/image array in a plotting environment, with pixel coordinates on both axes; the visual content resembles a neural-network feature visualization or similarly generated abstract image rather than a natural photograph.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution, blurry photograph of an orange tabby cat lying on its back on a dark surface. The cat is viewed from above, with its light-colored belly exposed and all four legs splayed outward in a relaxed, sprawled pose. The head is turned to the left side of the frame, and the tail is visible near the lower right. The background is dark blue-black with indistinct vertical shapes that may be furniture or fabric. There is no visible text, label, diagram, or logo in the image. No educational or technical content is present; the main subject is simply a cat resting on its back.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot comparing three symmetric, V-shaped curves that all reach a minimum of 0 at x = 0. The legend shows: solid blue “sigma=10.0,” dashed orange “sigma=1.0,” and dash-dot green “sigma=0.5.” The vertical axis ranges from 0.0 to 2.0 in 0.5 increments; the horizontal axis is labeled at −2, −1, 0, 1, and 2. The blue curve is steepest, reaching about 2.0 at x = −2 and about 1.9 at x = 2. The orange curve is intermediate, peaking near 1.5 at x = −2 and 1.4 at x = 2. The green curve is shallowest, near 0.5 at x = −2 and 0.4 at x = 2, with a rounded minimum near 0. Educational meaning: the plot illustrates how the parameter sigma controls the steepness/magnitude of a penalty or loss function around zero.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart plotting neural-network training metrics over 10 epochs. The x-axis is labeled **“epoch”** with ticks at 2, 4, 6, 8, and 10; the y-axis ranges from 0.0 to 1.0 in 0.2 increments. A legend identifies three curves: **“train loss”** (solid blue), **“train acc”** (dashed magenta), and **“test acc”** (dash-dot green). The blue train-loss curve falls from about 1.0 at epoch 1 to roughly 0.16 by epoch 10. The magenta train-accuracy curve rises from about 0.52 to about 0.95. The green test-accuracy curve rises from about 0.55 to about 0.86. The chart shows loss decreasing while training and test accuracy increase, with test accuracy remaining below training accuracy. A grid is visible behind the plot.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A black-background image showing a dark blue silhouette that resembles a simple sailboat or boat icon. The shape has a low, elongated hull with a raised section near the left, a taller rounded cabin/hull section at right, a thin vertical mast rising from the right side with a small angled flag near the top, and a short diagonal line extending from the stern. No visible text or OCR. It appears to be a low-resolution graphic, clip-art-style illustration, or simple shape/mask rather than a photograph; its educational/technical meaning is limited to depicting a boat silhouette.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This image is a highly pixelated, low-resolution close-up of a textured, light beige or tan surface set against a dark background. The main subject dominates the upper portion, displaying a mottled, uneven texture that vaguely resembles organic material, such as skin, dough, or a microscopic view. A dark, solid band spans the bottom edge, containing indistinct, blurred white text. Due to the severe blurring and compression artifacts, the text is illegible, though it appears to be a single word or short label. The overall visual quality suggests a heavily cropped, enlarged, or degraded digital image. There are no clear educational diagrams, tables, or logos visible, making its specific technical meaning difficult to determine without external context. The image primarily serves as an example of digital pixelation or a severely low-quality visual artifact.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution, blurry photograph of a light orange (ginger) tabby cat lying on its side or back against a dark background. The cat's legs are splayed outward in an awkward or relaxed pose. The background appears dark, possibly a textured fabric or cushion. 

There is no visible text, labels, or charts in the image. Due to the lack of text and low visual quality, its educational or technical meaning is likely limited to serving as a generic visual example for image classification, object detection, or computer vision tasks involving low-resolution inputs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing learning curves over 5 training epochs. The x-axis is labeled **“epoch”** with ticks **1–5**; the y-axis ranges from **0.0 to 1.0** in 0.2 increments. The legend lists **“train loss”** (solid blue), **“train acc”** (dashed magenta), and **“test acc”** (dash-dot green). The blue training-loss curve starts near **1.0**, drops sharply below **0.7** after epoch 1, then generally declines with fluctuations to about **0.43** by epoch 5. Both accuracy curves start around **0.75–0.80**, rise slightly, and plateau near **0.84**, with train and test accuracy nearly overlapping. A light grid is visible. Educational meaning: the plot illustrates model training behavior—loss decreasing while training and test accuracy increase and stabilize—with test accuracy tracking training accuracy closely, suggesting no large generalization gap on this plot.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution, square-cropped photo shows an orange tabby cat lying on its back or side against a dark background. The cat’s head is at the left, tilted back with eyes closed or squinting and mouth slightly open. Its forelegs are extended—one upward and one downward—showing pale paws with pink paw pads. The cat’s body stretches to the right, with visible orange stripes. The image is blurry and pixelated, typical of small dataset images used for image-classification tasks. No visible text, labels, diagrams, tables, or logos are present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Low-resolution, slightly blurry photograph of a light orange/tan tabby cat lying on its back with its belly exposed and limbs splayed. The cat’s head is at the right side of the frame; the background is dark with faint blue-gray striped patterning beneath the animal. No visible text, labels, diagrams, tables, or logos; OCR: none. Educational/technical meaning: none beyond illustrating a cat’s supine/resting posture.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A 4×8 grid of 32 small, low-resolution color thumbnail images with black borders; no visible text, labels, or OCR. The thumbnails show varied photographic subjects: birds, trucks/trailers, automobiles, deer, horses (some with riders), a boat/ship, cats, dogs, frogs/toads, a house/building, a person with a blue object, and aircraft/toy-like planes. Several images are blurry or pixelated. The layout and subjects strongly resemble a sample contact sheet from an image-classification dataset, likely CIFAR-10-style examples spanning classes such as airplane, automobile, bird, cat, deer, dog, frog, horse, ship, and truck. It can be cited as a visual grid demonstrating low-resolution training images for computer-vision classification, not as a single scene.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution, blurry photograph of a light orange tabby cat lying on its back on a dark surface. The cat’s belly is exposed, with its legs splayed and paws pointing upward/outward; the head is at the right side of the frame. The image appears slightly rotated or viewed from above. There is no visible text, OCR, labels, diagrams, tables, or logos. Its main subject is the cat’s relaxed, belly-up resting posture; it has no clear educational or technical meaning beyond serving as an illustrative animal photo.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

An object-detection visualization plotted on axes labeled 0–500 vertically and 0–600 horizontally. The background photo shows a light-brown puppy on the left and a gray tabby kitten on the right. Four colored bounding boxes with confidence scores are overlaid: a blue box labeled “dog=0.9,” a green box labeled “dog=0.8,” a red box labeled “dog=0.7,” and a magenta box labeled “cat=0.9.” The three dog boxes overlap heavily around the puppy, while the cat box encloses the kitten. The image illustrates detection outputs with class labels and confidence scores, including multiple overlapping detections for the same animal. Visible OCR text: “dog=0.9,” “dog=0.8,” “dog=0.7,” “cat=0.9,” plus axis tick values 0, 100, 200, 300, 400, 500 and 0, 200, 400, 600.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows an orange tabby cat lying on its back/side on a dark surface, viewed from above, with legs splayed and tail curled toward the right. The cat’s head is at the left, and striped shadows or fabric lines appear below it.

The photograph is displayed with coordinate axes, likely from an image-processing or plotting library. Visible tick labels are on the y-axis: **0, 100, 200, 300**; and on the x-axis: **0, 100, 200, 300, 400**. The y-axis increases downward from 0 at the top, indicating image/pixel coordinates with an inverted vertical axis. No title, legend, or other text is visible.

Technically, this illustrates displaying an image array in a plotting environment, where the axes represent pixel positions rather than physical units.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart titled by axis labels only: y-axis “loss” (ticks 0, 2, 4, 6, 8) and x-axis “epoch” (ticks 100, 200, 300, 400, 500). Legend: solid blue line “content,” dashed magenta line “style,” and dash-dot green line “TV.”

The plot shows training loss over epochs. The green TV loss starts near 8, drops steeply before epoch 100, then declines more gradually with small stepped irregularities, ending near 1 at epoch 500. The magenta style loss starts around 1.8, falls rapidly to near 0 by roughly epoch 50, and remains near 0. The blue content loss starts around 1.8, decreases to about 1.1 by epoch 100, then slowly declines to roughly 0.7 by epoch 500.

This is a technical training-curve figure, likely from neural style transfer optimization, comparing content, style, and total-variation (TV) loss convergence.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart titled by its legend “train loss,” showing training loss over training epochs. The horizontal axis is labeled “epoch” with ticks at 2, 4, 6, 8, and 10; the vertical axis has ticks 1, 2, 3, 4, and 5 but no visible axis label. A single blue line, labeled “train loss” in the upper-right legend, starts near 4.7 at epoch 1 and generally declines to about 1.2 by epoch 10. The decrease is steep through roughly epoch 4, then becomes gradual, with small fluctuations and brief upward bumps around epochs 7 and 10. Light gray gridlines are present. Educational/technical meaning: the plot illustrates model optimization during training—training loss decreases over successive epochs, suggesting the model is learning, while the later flattening indicates diminishing improvements.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a very low-resolution, blurry photograph of an orange tabby cat lying on its back or side on a dark surface, viewed from above. The cat's light orange/cream belly is visible, with its head to the left and legs splayed outward. The background is dark and indistinct. No text, labels, diagrams, logos, or tables are present. There is no educational or technical context beyond being a generic cat photo.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A photograph on a white background shows a tan puppy with a dark muzzle on the left and a small tabby kitten with its mouth open on the right. The puppy is lying down with its front paws extended; the kitten appears to be crouching or stepping beside it. The image is displayed inside a plot with black axes. The y-axis is labeled with tick numbers **0, 100, 200, 300, 400, 500** from top to bottom, and the x-axis with **0, 200, 400, 600** from left to right. No axis titles or other text are visible. Technically, this illustrates displaying an image in a pixel-coordinate system, with the y-axis increasing downward, commonly used in plotting libraries and computer-vision/image-processing contexts.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A plotting/object-detection visualization shows two animals side by side with blue bounding boxes and class-confidence labels. A light-brown puppy is on the left, enclosed by a tall blue rectangle; the label **“dog=0.9”** appears in a blue box at its upper-left corner. A gray/brown kitten with its mouth open is on the right, enclosed by a blue rectangle; the label **“cat=0.9”** appears above it. The axes show pixel-like coordinates: y-axis ticks from 0 to 500, x-axis ticks at 0, 200, 400, and 600. The image illustrates object detection output: bounding-box localization plus predicted class labels (“dog,” “cat”) and confidence scores (0.9 each).

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image has no visible text, labels, or logos. It shows a black background containing two irregular, rounded, lime-green regions side by side. The left green region is roughly rectangular with uneven edges. The right green region is more rounded, and a distinct teal/blue-gray patch occupies its upper-right corner. The regions are separated by a narrow vertical black gap. The image resembles a color-coded segmentation mask or labeled-region diagram, with green and teal/blue representing different classes or areas and black representing background; however, no legend or caption is present to confirm the specific meaning.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line plot titled only by its axis/legend, showing model loss over training epochs. The x-axis is labeled **“epoch”** with ticks at 2, 4, 6, 8, and 10. The y-axis has visible ticks 2, 3, 4, and 5, with no axis label. The legend shows **“train loss”** as a solid blue line and **“valid loss”** as a dashed magenta/purple line. Both curves decrease from about the 4–5 range near epoch 1. The training-loss curve is jagged, with plateaus and sharp drops, while the validation-loss curve declines more smoothly. After roughly epoch 6, training loss falls below validation loss; validation loss flattens near 1.6, while training loss ends slightly lower near 1.3–1.4. The plot includes a light grid. Technically, it illustrates training/validation loss curves for monitoring convergence and possible overfitting/generalization gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot of training and validation metrics over 20 epochs. Axes: x-axis “epoch” labeled 5, 10, 15, 20; y-axis ticks 0.5, 1.0, 1.5, 2.0. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “valid acc.” Train loss falls from above 2.0 at epoch 1 to about 0.7 by epoch 20, with a sharp drop near epoch 15. Train accuracy increases from roughly 0.25 to about 0.75. Validation accuracy rises more slowly from about 0.25 to around 0.45 and plateaus, with a visible gap from training accuracy—suggesting overfitting or limited generalization.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution, blurry photo of an orange tabby cat lying on its back on a dark blue or black fabric surface that has faint vertical stripes. The cat's belly is exposed, and its legs are splayed outward: one hind leg extends to the left, another to the right, and the front paws are visible at the lower left. The cat's head is partially visible on the left side of the frame. The image is cropped with a white border at the top and no visible text, labels, diagrams, or logos. It appears to be a casual pet photograph rather than an educational or technical diagram.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a 2×5 grid showing image–segmentation-mask pairs. The top row contains natural photographs; the bottom row contains corresponding color-coded masks on black backgrounds, aligned by column.

Subjects, left to right:
1. A small airplane on an airport tarmac/runway; mask shows a red airplane-like silhouette with pale outlines.
2. An older CRT computer monitor and keyboard on a desk; mask shows a blue monitor/keyboard shape.
3. A cat curled up on a grey chair; mask shows a red chair with a purple cat-shaped region inside.
4. A long-necked bird, likely a goose, outdoors; mask shows a yellow-green bird silhouette.
5. Dual computer monitors with a keyboard on a desk; mask shows a blue dual-monitor silhouette with keyboard outline.

No visible text or OCR labels are present. The image illustrates semantic/instance segmentation: photographs paired with masks that isolate object regions, useful for computer-vision training or evaluation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a 2×5 grid with no visible text or OCR. The top row contains five photographs of a pink/red airplane on an airport tarmac, viewed from different angles and distances; background elements include pavement, buildings, and indistinct airport structures. The bottom row shows five corresponding segmentation masks on black backgrounds, each isolating the airplane as a red silhouette with a light/white outline. The masks match the airplane poses in the photos above them. The educational/technical meaning is a paired image-segmentation example: original images with ground-truth masks for training or evaluating computer-vision models to detect and segment aircraft. No labels, captions, tables, or logos are present.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a dark red silhouette of an airplane against a solid black background. The aircraft is viewed from the side, facing left. Visible features include a rounded nose, a long fuselage, a vertical tail fin, and extended landing gear with two wheels beneath the body. The silhouette has a thin, light-colored outline. No text, labels, or logos are present. The image is low-resolution and appears to be a simple graphic or clipart-style illustration. Its educational or technical meaning is limited to a basic side-profile representation of a fixed-wing aircraft, potentially useful for illustrating aircraft shape, silhouette identification, or landing gear configuration.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Low-resolution image showing the ends of two passenger railcars facing or positioned near each other. Both cars are cream/white with a wide red horizontal stripe, dark windows, and dark undercarriages. A gray, rectangular structure—possibly a station wall or platform feature—fills the space behind and between the cars. No visible text, labels, diagrams, or logos are legible. The image is blurry and pixelated, so fine details cannot be confirmed. Technically, it illustrates railway passenger rolling stock and car-end alignment/clearance, but the exact context is unclear.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A very low-resolution, blurry rectangular photograph with a thin black border. It shows a calm body of water with a moored boat in the foreground/right: the boat has a white or pale hull with a pinkish-red section and a tall, thin mast. Reflections of the boat and shoreline are visible on the water. In the background are trees, some with autumn-colored foliage, under an overcast gray sky. No visible text, labels, logos, tables, or diagrams; OCR yields nothing legible. The main subject is the boat and waterside scene. Technically, the image’s heavy blur and low detail make it useful only as an example of degraded image quality or a general river/boat scene, not for identifying specific objects or text.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a black rectangular field containing two large, bright green irregular shapes separated by a narrow vertical black gap. The left shape is roughly rectangular with a rounded upper-right corner and a stepped, uneven bottom edge. The right shape mirrors it with an irregular left edge and horizontal protrusions along its lower right. Both shapes have slightly lighter green, jagged outlines, suggesting digital segmentation or edge artifacts. No text, labels, numbers, diagrams, or logos are visible. The overall form resembles two facing map-like silhouettes divided down the center, or a binary image mask from image processing/remote sensing. Its technical meaning likely relates to object segmentation, region-of-interest masking, or classification, where green marks selected regions against a black background; no deeper context can be confirmed from the image alone.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line graph plotting training metrics over epochs. Visible text: x-axis label “epoch” with ticks 5, 10, 15, 20; y-axis tick labels “0.005,” “0.010,” “0.015,” “0.020”; legend entries “class error” for a solid blue line and “bbox mae” for a dashed magenta line. The blue class-error line starts near 0.020 at epoch 1, drops sharply by about epoch 3 to near 0.005, then declines slowly. The dashed bbox MAE line starts around 0.0055 and decreases gradually; after the initial drop, the two curves nearly overlap and end near 0.003 at epoch 20. The grid helps compare values. Technically, this is a training diagnostic plot likely for an object-detection model, showing classification error and bounding-box mean absolute error converging over epochs.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled only by axis labels: y-axis “test acc” (ticks 0.2, 0.4, 0.6, 0.8) and x-axis “epoch” (ticks 2, 4, 6, 8, 10). A single blue line shows test accuracy increasing rapidly from about 0.10 at epoch 1 to about 0.62 at epoch 2 and about 0.75 at epoch 3. It dips slightly to about 0.73 at epoch 4, rises to about 0.80 at epoch 5, dips slightly near 0.79 at epoch 6, then gradually increases to about 0.83 by epoch 10. Gray gridlines are present; there is no legend or chart title. The plot illustrates model evaluation over training epochs, indicating fast initial improvement followed by plateauing with minor fluctuations.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A photograph displayed inside a matplotlib-style coordinate frame. Main subjects: a light-brown puppy lying down on the left, facing slightly upward/left, and a smaller gray-brown tabby kitten on the right with its mouth open. Both are on a plain white background.

Visible axis labels/OCR: vertical y-axis from top to bottom shows 0, 200, 400, 600, 800, 1000; horizontal x-axis shows 0, 500, 1000. The origin is at the upper left, with y increasing downward, indicating image pixel coordinates. No title or legend is visible. Educational/technical meaning: the image is overlaid with a coordinate system, likely for computer vision or image-processing demonstrations of pixel positions.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A colorful, impressionist-style autumn landscape is displayed as an image inside a two-dimensional plot. The scene shows trees with red, orange, and yellow foliage against a clear blue sky, with a brightly mottled forest floor in reds, oranges, yellows, purples, and greens. Visible axis tick labels are on the y-axis: 0, 200, 400, 600, 800, 1000; and on the x-axis: 0, 500, 1000, 1500. The y-axis is inverted, with 0 at the top, and there are no axis titles, legend, or title. The technical meaning is a raster image plotted within coordinate axes, likely generated with a plotting library such as Matplotlib; the numeric coordinates indicate pixel/image dimensions rather than spatial units.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution, blurry photograph of an orange tabby cat lying on its side or back on a dark surface. The cat’s rounded, light-orange belly dominates the center and right side of the frame. Its head is at the left edge, facing away or slightly downward, and one front leg is stretched upward toward the upper-left corner while another leg extends toward the lower-left. The background is mostly black, with a subtly textured, possibly ribbed dark fabric visible beneath the cat in the lower portion. There is no visible text, labels, diagrams, or logos. The image has no clear educational or technical content; it simply depicts a domestic cat resting, likely intended as a casual or humorous pet photo.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is an object-detection diagram over a photo of a dog on the left and a cat on the right, displayed on coordinate axes roughly 0–650 horizontally and 0–550 vertically, with the y-axis origin at the top.

Visible text/labels include **“dog”**, **“cat”**, and numbered boxes **0, 1, 2, 3, 4**:
- Black boxes labeled **dog** and **cat** surround the respective animals.
- Blue box **0** covers the dog’s upper-left region.
- Green box **1** surrounds the dog’s face/head.
- Red box **2** covers the cat’s upper region.
- Purple box **3** surrounds the cat’s face.
- Cyan box **4** overlaps the cat’s body/face area.

The technical meaning is bounding-box annotation for object detection/localization: candidate or labeled regions with class names and numeric IDs plotted in image coordinates.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows an orange-and-white tabby cat lying on its back on a dark, possibly navy or black, surface. Its pale belly is fully exposed, and all four legs are splayed outward in different directions: two forelegs extend upward-left, one hind leg extends to the right, and another hind leg points toward the lower right. The cat's head is at the left edge of the frame, facing slightly away. The photo is low-resolution and blurry, with a shadowy, indistinct background and a blurred lighter area in the bottom-left corner. No text, labels, logos, tables, or diagrams are visible. The image simply depicts a domestic cat in a relaxed, defenseless-looking supine posture; it has no apparent technical or educational content beyond illustrating feline behavior/resting position.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Black rectangular image containing a single solid dark-blue, irregularly oval/blob-shaped region in the lower-right area. The blue object has soft, slightly blurred edges and no internal texture or detail. Background is uniformly black. No visible text, labels, axes, scale bars, logos, or diagrams. The image resembles a segmentation mask or region-of-interest crop; the blue shape cannot be reliably identified as a specific biological or physical object.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a low-resolution, pixelated photograph of an orange tabby cat lying on its back on a dark, slightly textured or patterned surface. The cat is in a fully relaxed, exposed pose with all four legs splayed outward in different directions, often referred to informally as a "sploot" or "dead bug" pose. A dark, indistinct object (possibly a shoe or furniture leg) is partially visible in the top left corner. 

There is no visible text or OCR in the image. Technically, this resembles a thumbnail image from a small-scale image classification dataset (such as CIFAR-10) where the goal is to identify the subject as a "cat," or it could be used as a humorous internet meme illustrating feline behavioral relaxation.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A two-row grid of 16 small color photographs with no visible text, labels, or OCR. The top row shows eight images of hot dogs/sausages: the first three are hot dogs in buns with condiments; the remaining five show sausage/hot-dog links, some reddish and some split or grilled. The bottom row shows eight fruit images: three close-ups of pale fruit/flesh, including one with dark blueberries, followed by five banana images varying from tight green bunches to yellow and overripe bananas and a green banana-flower/plant cluster. The layout suggests a visual dataset sample or image-classification comparison, with categories grouped by row.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a solid, dark-red irregular blob on a black background. The red region is elongated horizontally, with rounded, uneven edges and a slightly wider left side tapering toward the right. It touches or nearly touches the left border of the frame. There is no visible text, labels, diagrams, tables, or logos. The image appears to be a binary or semantic segmentation mask: red marks the target object/region and black marks background, with the contour showing the object’s extent. No specific object identity can be confirmed from the image alone.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Low-resolution photograph of an orange tabby cat lying on a dark surface with its limbs splayed/extended; the cat is viewed from above and occupies most of the frame. The background is mostly dark, with faint bluish vertical striations or shadows near the bottom. No visible text, labels, diagrams, tables, logos, or OCR content are present. The image has no explicit educational or technical annotations; it appears to be a generic animal photo, potentially usable as a simple image-classification or illustration example, but no technical meaning is indicated.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution, blurry photograph of a light orange/cream tabby cat lying on its back or side on a dark blue-black surface. The cat’s body is stretched out, with its head at the left, legs splayed outward, and its tail curled upward near the right side. The background appears to be dark fabric or a mat with faint vertical striping. There is no visible text, OCR, labels, diagrams, tables, or logos. The image has no apparent educational or technical meaning; it simply depicts a cat resting in a relaxed, playful pose.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a solid lime/olive-green irregular shape on a black background, enclosed by a thin light-gray outline. No text, labels, or logos are visible. The shape has a pointed left side, a slanted top edge, a stepped/notched right side, and an uneven bottom boundary. It appears to be a binary segmentation mask or annotated region of interest, likely from computer-vision or image-analysis work, where the green area marks a detected object and the black area marks background.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart labeled “test acc” on the y-axis and “epoch” on the x-axis, with gridlines. Y-axis ticks: 0.2, 0.4, 0.6, 0.8; x-axis ticks: 2, 4, 6, 8, 10. A single blue line tracks test accuracy over epochs: it starts near 0.10 at epoch 1, rises sharply to about 0.62 at epoch 2 and ~0.74 at epoch 3, then gradually climbs to ~0.80 by epoch 5. It dips near epoch 6 (~0.78), recovers to ~0.82 around epochs 7–8, dips again near epoch 9 (~0.77), and ends near ~0.84 at epoch 10. The chart illustrates a machine-learning model’s test accuracy improving rapidly early in training and then largely plateauing with minor fluctuations. No title or legend is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A landscape photograph displayed in a Matplotlib-style plot with pixel-coordinate axes. The y-axis is inverted, labeled from top to bottom with visible tick values **0, 250, 500, 750, 1000, 1250**; the x-axis shows **0, 500, 1000, 1500, 2000**. No title, legend, or text labels beyond these numbers are visible.

The scene shows a mountainous valley: layered blue-gray mountain ranges under a cloudy sky, forested slopes, close foreground evergreen trees on the left, low mist/fog in the midground, and a small building with an orange-brown roof in the lower right. The image illustrates how a raster landscape image appears as a 2D array with image-pixel coordinates, including the common top-left origin with y increasing downward.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart comparing training loss and train/test accuracy across epochs. The x-axis is labeled “epoch” with ticks 1–5; the y-axis ranges 0.0–1.0 in 0.2 increments but has no label. A legend lists: “train loss” (solid blue), “train acc” (magenta dashed), and “test acc” (green dash-dot). Train loss begins near 1.0 at epoch 1, drops sharply to about 0.31, fluctuates between roughly 0.25 and 0.35, peaks near 0.54 around epoch 2.5, then falls to about 0.19 by epoch 3 and remains near 0.2–0.25. Train accuracy starts around 0.72, jumps to about 0.88–0.90, dips to about 0.84 near epoch 3, then rises to about 0.94–0.95. Test accuracy stays around 0.87–0.90, dips to about 0.82 near epoch 3, then recovers to about 0.91–0.92. Training and test accuracy remain close, indicating no severe overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This is a low-resolution, blurry image of an orange tabby cat lying on its back. The cat's belly is facing upward, and its four legs are splayed outward in a relaxed or playful posture. The cat's head is turned to the right side of the frame. The background is a dark, possibly textured surface, such as dark blue or black fabric. There is no visible text, OCR, or labels in the image. The technical quality is poor, showing significant pixelation and blur, suggesting it is a heavily compressed or older digital photograph. The educational or technical meaning is minimal; it serves as a casual depiction of feline behavior, specifically a relaxed resting pose.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A bar chart/histogram titled implicitly by axis labels compares two datasets by sentence length. The x-axis is labeled **“# tokens per sentence”** (ticks 0, 20, 40, 60, 80), and the y-axis is labeled **“count”** (ticks 0, 5000, 10000, 15000, 20000, 25000). The legend shows **“origin”** in blue and **“subsampled”** in orange; the orange bars have diagonal hatching.

The blue “origin” distribution spans roughly 0–55 tokens, peaking around 10–20 tokens and declining toward longer sentences. The orange “subsampled” distribution is concentrated at very short sentence lengths: the tallest orange bar is near 4 tokens at about 24,500 counts, another near 9 tokens is about 15,500, and counts fall sharply afterward. Technically, the chart shows that subsampling shifted the token-per-sentence distribution toward shorter sentences relative to the original data.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by its axis labels only: **“test acc”** on the y-axis and **“epoch”** on the x-axis. The y-axis grid labels are **0.80**, **0.85**, and **0.90**; the x-axis tick labels are **2, 4, 6, 8, 10**. A single blue line plots test accuracy over 10 epochs. It starts near 0.833, dips to its lowest value near epoch 2 (about 0.786), then rises sharply to about 0.905 at epoch 3. It falls to about 0.881 at epochs 4–5, rises to about 0.912 at epochs 6–7, dips to about 0.887 at epoch 8, and then increases to about 0.920 at epoch 9 and about 0.925 at epoch 10. The chart illustrates model test accuracy varying across training epochs, with an early dip followed by generally higher accuracy and the final epoch showing the highest plotted value. No legend or title is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a grid of eight nearly identical cropped photographs arranged in two rows of four. Each panel shows the same orange-and-white tabby cat lying on its back on a dark surface, with legs extended and tail curved to the right. The frames appear very similar, with only slight differences in lighting, crop, or pose across panels. There is no visible text, OCR, labels, diagrams, tables, or logos. Technically, the grid resembles a sequence of video frames or a set of near-duplicate image variants, useful for illustrating frame sampling, image comparison, or data augmentation in computer vision. It should not be cited as containing any textual or labeled metadata.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing training metrics over 20 epochs. The x-axis is labeled “epoch” with ticks at 5, 10, 15, and 20; the y-axis has numeric ticks at 0.5, 1.0, 1.5, and 2.0, with no axis title. A legend in the upper right identifies a solid blue line as “train loss” and a dashed magenta line as “train acc.” Train loss starts near 2.3 at epoch 1 and generally decreases, with jagged fluctuations, to about 0.7 by epoch 20. Train accuracy starts near 0.2–0.3 and generally rises, also with fluctuations, to about 0.7, nearly meeting the loss curve near the end. Educational meaning: the plot visualizes model convergence during training, with loss trending downward and accuracy trending upward.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This is a low-resolution photograph of an orange tabby cat lying on its back with its belly exposed and legs sprawled outward. The cat's head is turned to the right side. The background consists of a dark, textured fabric, likely a blanket, with subtle vertical ridges. 

There is no visible text, labels, or OCR present in the image. The image holds no specific educational or technical meaning; it is a casual pet photograph. In a technical context, it would be relevant for general image classification or computer vision tasks, such as identifying animal subjects, poses, or fur patterns.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image displays a solid, bright lime-green silhouette against a plain black background. The irregular shape loosely resembles an abstract animal, such as a rabbit or a dog facing right, featuring a large rounded base, a narrow "neck," a protruding "head" section, and a small top protrusion akin to an ear. There is no visible text, OCR, or labels present. In an educational or technical context, this image represents a binary segmentation mask or an isolated contour, commonly used in computer vision and image processing to distinguish an object from its background.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A brown bear stands in a grassy area beside water. The image is overlaid with four white bounding boxes highlighting digitally inserted yellow banana shapes: one near the bear’s upper right/ear area labeled **1.00**, one on the bear’s lower-left leg labeled **1.00**, one near the bear’s chest labeled **1.00**, and one over the grass at right labeled **0.98**. The plot has coordinate axes with visible tick labels **0, 50, 100, 150, 200, 250** on both axes. Educational/technical meaning: a computer-vision object-detection visualization showing bounding boxes and confidence scores; the incongruous bananas suggest a test or adversarial image used to evaluate detection model behavior.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A low-resolution photo shows an orange/cream tabby cat lying on its back or side, stretched out with its legs extended upward and outward and its tail curled near its body. The cat’s head is turned to the left. The background is dark, with a dark blue/black surface and faint vertical light stripes visible beneath the cat. No visible text, labels, diagrams, tables, or logos are present. The image has no clear instructional or technical content; it appears to be an ordinary pet photograph.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line plot titled by axes: **“loss”** on the y-axis and **“step”** on the x-axis. The x-axis spans roughly 0–50 with labels **10, 20, 30, 40, 50**; the y-axis has labels **2, 4, 6, 8, 10**. A legend identifies two training-loss curves: **mlm** as a solid blue line and **nsp** as a dashed purple line. The **mlm** curve starts near **10**, falls steeply to about **7** by step 10, then declines gradually to about **5.5** by step 50. The **nsp** curve starts near **0.7**, rises briefly to about **1.6** around step 4, then drops and remains nearly flat at about **0.8** through step 50. Gridlines are visible. Technically, this represents pretraining loss over steps for BERT-style **masked language modeling (MLM)** and **next sentence prediction (NSP)** tasks, with MLM loss substantially higher than NSP loss.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image shows a light orange tabby cat lying on its back with its belly exposed and paws splayed upward. The cat’s head is turned to the left, and its body appears relaxed in a "belly-up" pose. The background is a dark, possibly black or dark blue fabric with faint vertical ribbing or stripes. The photo is low-resolution and slightly blurry. No text, labels, diagrams, or logos are visible. It could serve as a simple visual example of a cat resting on its back.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This is a low-resolution, blurry photograph of an orange and white tabby cat lying flat on its back with its legs splayed out in the air. The cat’s pale belly is exposed, and its limbs are extended in different directions. The background is dark and indistinct, possibly dark fabric or a carpeted floor. No text, labels, or diagrams are visible in the image. The photo appears to be a candid, amateur snapshot, likely showing a cat in a relaxed or playful pose. The image quality is poor, with significant blur and limited detail, making it difficult to discern finer features. The main subject is the cat, and the educational relevance is minimal, though it could illustrate feline resting postures or serve as an example of low-quality digital imagery.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This is a line graph titled only by its axis labels: the y-axis is labeled **“test acc”** (test accuracy, ranging from about 0.4 to 0.9), and the x-axis is labeled **“epoch”** (ticks at 2, 4, 6, 8, 10). A single blue curve shows test accuracy across training epochs. It rises steeply from about **0.38 at epoch 1** to roughly **0.7 at epoch 3**, then more gradually to a peak near **0.89 at epoch 7**. After that, accuracy drops sharply to about **0.75 at epoch 8**, rebounds to about **0.84 at epoch 9**, and falls again to about **0.68 at epoch 10**. A light gray grid aids reading. Technically, the plot illustrates a model’s test-accuracy learning curve over epochs, with the post-peak volatility suggesting possible overfitting or unstable validation performance. No legend or title is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Diagram illustrates a 2×2 transposed convolution using Chinese labels: “输入” (input), “核张量” (kernel tensor), “转置卷积” (transposed convolution), and “输出” (output). The input is [[0,1],[2,3]] and the kernel tensor is also [[0,1],[2,3]]; the top-left 0 is highlighted blue in both.

Below, an equation decomposes the operation into four 3×3 grids added together, then summed to the 3×3 output:
[[0,0,1],
 [0,4,6],
 [4,12,9]].

Each grid corresponds to one input value times the kernel, shifted to its input position: input 0 gives a blue 2×2 zero block; input 1 shifts [[0,1],[2,3]]; input 2 shifts [[0,2],[4,6]]; input 3 shifts [[0,3],[6,9]]. Summing these overlapping contributions produces the output. Educational meaning: transposed convolution expands a 2×2 input to 3×3 by scattering scaled kernels and summing overlaps.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart with no title. The x-axis is labeled “epoch” (1–5); the y-axis runs from 0.0 to 1.0 in 0.2 increments. A legend identifies: solid blue “train loss,” dashed magenta “train acc,” and dash-dot green “test acc.”

Trends: train loss starts at approximately 1.0 at epoch 1, drops sharply to about 0.7, then declines steadily to roughly 0.38 by epoch 5. Train accuracy begins near 0.65, rises to about 0.78 by epoch 1.5, and plateaus around 0.80–0.82. Test accuracy starts near 0.53, increases to about 0.84 by epoch 2, and remains slightly above train accuracy through epochs 3–5, reaching about 0.84–0.85.

The chart illustrates model learning over five epochs, showing decreasing training loss and increasing training/test accuracy, with test accuracy plateauing slightly above training accuracy.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A rectangular plot showing a photo of a light-brown puppy on the left and a tabby kitten on the right against a white background. The image is overlaid with several thick colored rectangular bounding boxes—red, blue, green, magenta/purple, and cyan—at different positions and scales, overlapping around the animals and image regions. The axes are visible: the vertical axis is labeled 0 at the top and 100, 200, 300, 400, 500 downward; the horizontal axis is labeled 0, 200, 400, 600. No other text or labels are visible. The image illustrates bounding-box annotations/candidate object-localization boxes in computer vision, showing how regions around objects can be marked with rectangles.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Black-and-white, low-resolution photograph of a locomotive viewed head-on at a station platform at night. The dominant feature is the train’s front nose, painted with bold diagonal chevron/V-shaped warning stripes. Small, indistinct markings appear on the upper front panel, possibly numbers or letters such as “104” or “CN,” but they are not clearly legible. A blurred sign is visible at upper left, also illegible. Station lights appear in the background, and the platform edge runs along the lower left. The image illustrates railway transport, night operations, and the use of high-visibility frontal markings on locomotives. No tables or diagrams are present; OCR is unreliable due to blur and low resolution.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image is a low-resolution, blurry close-up of an orange tabby cat. The cat’s head is tilted and positioned on the left, with a visible pink inner ear and pinkish nose/mouth area. Its orange, striped body extends toward the right side of the frame. A large dark/black area occupies the upper-left and lower portions of the background. No visible text, labels, diagrams, tables, or logos are present. The image has no clear educational or technical content; it appears to be a cropped, low-quality photograph of a cat, potentially useful only as an object-recognition or image-quality example.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart titled implicitly by axis labels: vertical axis “loss” (ticks 0.40, 0.45, 0.50, 0.55, 0.60) and horizontal axis “epoch” (ticks 1–5). A single blue curve decreases smoothly from about 0.48 at epoch 1 to about 0.41 at epoch 5, with light gray gridlines. No other text or legend is visible. Technically, it depicts a training loss curve over five epochs; the downward trend indicates improving model performance/lower loss as training progresses, though the plot alone does not show accuracy or validation metrics.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Image shows a computer-vision object-detection plot over a photo of a light-brown puppy on the left and a gray tabby kitten on the right. The puppy is enclosed by a thick blue bounding box; the kitten by a thick red bounding box. The plot axes are labeled with numeric ticks: horizontal axis 0, 200, 400, 600; vertical axis 0, 100, 200, 300, 400, 500, with 0 at the top, indicating image pixel coordinates. No title or legend is visible. The image illustrates bounding-box annotation/localization in object detection, with separate boxes identifying the two animals.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

This is a low-resolution, close-up image of an orange tabby cat. The cat's head is visible in the upper-left corner, with its face partially obscured and only one ear distinct. Its body extends to the right, and a single front leg or paw points toward the lower-left corner. The background is mostly black above and behind the cat, while below it there is a grayish, ribbed or striped surface, possibly fabric or a slatted chair. The image is blurry and pixelated, with no visible text, labels, diagrams, tables, or logos. It does not contain clear educational or technical information.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart titled by its axes, not a separate title: x-axis label “epoch” with ticks 1–5; y-axis has no label, with ticks 0.0–1.0 at 0.2 intervals and gridlines. Legend entries: “train loss” (solid blue line), “train acc” (dashed magenta line), “test acc” (dash-dot green line).

Main subject: learning curves over five epochs. The blue train-loss line starts near 0.80 at epoch 1, falls in a stepwise pattern to about 0.66, then drops to roughly 0.60, 0.56, and 0.52 at successive epochs, ending near 0.52. The magenta train-accuracy line starts near 0.64, rises to about 0.71 early, then gradually reaches about 0.80. The green test-accuracy line starts near 0.70 and rises to about 0.79–0.80, tracking and slightly exceeding train accuracy early before converging. Technical meaning: the model’s training loss decreases and both train/test accuracy improve and plateau, indicating convergence by epoch 5.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing training metrics over 5 epochs. Axes: x-axis labeled “epoch” (1–5); y-axis unlabeled, ranges 0.0–1.0 in 0.2 increments, with gridlines. Legend: solid blue line “train loss,” dashed magenta line “train acc,” dash-dot green line “test acc.” Train loss starts near 0.60 at epoch 1, falls sharply to about 0.41, then gradually declines to roughly 0.26 by epoch 5. Train accuracy starts near 0.62, rises steeply to about 0.82 by epoch 2, then plateaus around 0.86–0.89. Test accuracy starts near 0.75, rises to about 0.84 and remains slightly below training accuracy near epochs 4–5. The chart illustrates model learning: decreasing training loss and increasing/plateauing accuracy, with a small train–test accuracy gap.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A diagram of a 1D convolution/cross-correlation operation using boxed arrays. Left input array: **0, 1, 2, 3, 4, 5, 6**, with the first two cells shaded blue. An asterisk separates it from the middle kernel/filter array: **1, 2**, both shaded blue. An equals sign is followed by the output array: **2, 5, 8, 11, 14, 17**, with the first output cell **2** shaded blue. The shading illustrates the first sliding-window calculation: \(0\cdot1 + 1\cdot2 = 2\). Applying the filter **[1, 2]** across the input produces the output values shown. Visible text/OCR consists only of the numbers **0 1 2 3 4 5 6 * 1 2 = 2 5 8 11 14 17** and the symbols **\*** and **=**. The image is educational, demonstrating a convolution/filtering operation in signal processing or neural networks.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Histogram showing the distribution of review lengths in tokens. The x-axis is labeled “# tokens per review” with tick marks at 0, 200, 400, 600, and 800. The y-axis is labeled “count” with tick marks at 0, 2000, 4000, and 6000. Blue bars form a unimodal, right-skewed distribution: most reviews have roughly 100–200 tokens, with the tallest bar exceeding 6000 counts near that range. Counts decline gradually as token length increases, forming a long tail toward 800+ tokens. The chart communicates that reviews are mostly short, while a smaller number are much longer. No title or source text is visible.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

Line chart showing model training over 5 epochs. Axes: x-axis labeled “epoch” with ticks 1–5; y-axis from 0.0 to 1.0 in 0.2 increments. Legend: solid blue “train loss,” dashed magenta “train acc,” dash-dot green “test acc.”

Trends: train loss falls from about 0.52 at epoch 1 to near 0.05–0.06 by epoch 5. Train accuracy rises from about 0.75 to near 0.99. Test accuracy rises early from about 0.83 to roughly 0.86–0.87, then plateaus and ends slightly lower, around 0.85. The widening gap between high train accuracy and plateaued test accuracy suggests possible overfitting.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

A line chart showing training and test metrics over 4 epochs. The x-axis is labeled “epoch” with ticks from 1.0 to 4.0 in 0.5 increments; the y-axis ranges from 0.0 to 1.0 with 0.2 increments and gridlines.

Legend:
- Solid blue line: “train loss”
- Dashed magenta line: “train acc”
- Dash-dot green line: “test acc”

Trends: “train loss” begins near 0.70, drops sharply to about 0.60 near epoch 1.1, then declines in steps to about 0.49 by epoch 4. “train acc” starts near 0.70, rises to about 0.76, and gradually increases to about 0.80. “test acc” starts near 0.79, rises to about 0.83 by epoch 4, remaining above “train acc” throughout. The chart illustrates model learning performance across epochs, with loss decreasing and accuracy improving.

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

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

[Image] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf

The image illustrates a 2D convolution/cross-correlation operation used in neural networks or image processing. Visible Chinese labels: “输入” (Input), “核” (Kernel), and “输出” (Output).

- Input: a 3×7 matrix with rows: 2 3 4 5 6 7 8; 1 2 3 4 5 6 7; 0 1 2 3 4 5 6. The top-left 3×2 region is shaded blue.
- Kernel: a 3×2 matrix: −1 −3; 3 4; 1 2.
- Output: a 1×6 row vector: 2 8 14 20 26 32. The first output value, 2, is shaded blue.

An asterisk (*) between input and kernel and an equals sign (=) before output indicate the computation. The blue highlighted input region corresponds to the blue first output value 2, showing the first kernel window. This demonstrates valid-padding, stride-1 convolution/cross-correlation producing six output values from a 3×7 input and a 3×2 kernel.

---

## 第 1 页

动手学深度学习

Release 2.0.0

Aston Zhang, Zachary C. Lipton, Mu Li, and Alexander J. Smola

Aug 18, 2023

[Source visual] 动手学深度学习-PyTorch(第二版) (Aston Zhang, Zachary C. Lipton, 李沐 etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf: Source figure
Context: 动手学深度学习

[图像描述] part01_38742ae3b5cecec49ceb0b166184582f41327b5e3823451ac5d9b6529251d3fd.jpg

Blue abstract logo/icon on a white background. No visible OCR text, labels, or words. The mark is drawn in a single blue line weight: a squared-off vertical left side and bottom edge frame an open center, while the top curves into a loop resembling a lowercase “d.” On the right, two diagonal strokes descend from the upper-right corner toward the lower-left, resembling a stylized numeral “7” or a slash/check shape. The overall form can be read as an intertwined “d” and “7” monogram, possibly a brand or app icon. Its educational or technical meaning is not specified in the image; without surrounding context, it should be cited only as a stylized blue logo/monogram, not as a diagram or instructional graphic.

---

## 第 2 页

[Unsearchable PDF page 2]

---

## 第 3 页

目录

前言 1  
安装 9  
符号 13  
1 引言 17  
2 预备知识 39  
2.1 数据操作 40  
2.1.1 入门 40  
2.1.2 运算符 42  
2.1.3 广播机制 44  
2.1.4 索引和切片. 45  
2.1.5 节省内存.. 46  
2.1.6 转换为其他Python对象. 47  
2.2 数据预处理 47  
2.2.1 读取数据集... 48  
2.2.2 处理缺失值... 48  
2.2.3 转换为张量格式 49  
2.3 线性代数 50  
2.3.1 标量 50  
2.3.2 向量 51  
2.3.3 矩阵 52  
2.3.4 张量 54  
2.3.5 张量算法的基本性质.. 54  
2.3.6降维 56  
2.3.7 点积(Dot Product) 58  
2.3.

5 张量算法的基本性质.. 54  
2.3.6降维 56  
2.3.7 点积(Dot Product) 58  
2.3.8 矩阵-向量积 59  
2.3.9 矩阵-矩阵乘法 59  
2.3.10 范数 60  
2.3.11 关于线性代数的更多信息 62  
2.4 微积分 63  
2.4.1 导数和微分 64  
2.4.2 偏导数 68  
2.4.3 梯度 68  
2.4.4 链式法则 68  
2.5 自动微分 69  
2.5.1 一个简单的例子 70  
2.5.2 非标量变量的反向传播 71  
2.5.3 分离计算 71  
2.5.4 Python控制流的梯度计算 72  
2.6 概率 73  
2.6.1 基本概率论 74  
2.6.

5.4 Python控制流的梯度计算 72  
2.6 概率 73  
2.6.1 基本概率论 74  
2.6.2 处理多个随机变量 77  
2.6.3 期望和方差 80  
2.7 查阅文档 81  
2.7.1 查找模块中的所有函数和类 81  
2.7.2 查找特定函数和类的用法 82  
线性神经网络 85  
3.1 线性回归 85  
3.1.1 线性回归的基本元素 86  
3.1.2 矢量化加速 89  
3.1.3 正态分布与平方损失 91  
3.1.4 从线性回归到深度网络 92  
3.2 线性回归的从零开始实现 95  
3.2.1 生成数据集 95  
3.2.2 读取数据集 96  
3.2.3 初始化模型参数 98  
3.2.4 定义模型 98  
3.2.

1 生成数据集 95  
3.2.2 读取数据集 96  
3.2.3 初始化模型参数 98  
3.2.4 定义模型 98  
3.2.5 定义损失函数 98  
3.2.6 定义优化算法 98  
3.2.7 训练 99  
3.3 线性回归的简洁实现 101  
3.3.1 生成数据集 101  
3.3.2 读取数据集 101  
3.3.3 定义模型 102  
3.3.4 初始化模型参数 103  
3.3.5 定义损失函数 103  
3.3.6 定义优化算法 103  
3.3.7训练 104  
3.4 softmax回归 105  
3.4.1 分类问题 106  
3.4.2 网络架构 106  
3.4.3 全连接层的参数开销 107  
3.4.4 softmax运算.

1 分类问题 106  
3.4.2 网络架构 106  
3.4.3 全连接层的参数开销 107  
3.4.4 softmax运算. 107  
3.4.5 小批量样本的矢量化 108  
3.4.6 损失函数 108  
3.4.7 信息论基础 109  
3.4.8 模型预测和评估 110  
3.5 图像分类数据集. 111  
3.5.1 读取数据集 111  
3.5.2 读取小批量. 113  
3.5.3 整合所有组件 114  
3.6 softmax回归的从零开始实现 115  
3.6.1 初始化模型参数 115  
3.6.2 定义softmax操作. 116  
3.6.3 定义模型 117  
3.6.4 定义损失函数 117  
3.6.5 分类精度.

116  
3.6.3 定义模型 117  
3.6.4 定义损失函数 117  
3.6.5 分类精度. 118  
3.6.6 训练 119  
3.6.7 预测 122  
3.7 softmax回归的简洁实现 123  
3.7.1 初始化模型参数 124  
3.7.2 重新审视Softmax的实现. 124  
3.7.3 优化算法 125  
3.7.4训练 125  
多层感知机 127  
4.1 多层感知机 127  
4.1.1 隐藏层 128  
4.1.2 激活函数 130  
4.2 多层感知机的从零开始实现 135  
4.2.1 初始化模型参数 135  
4.2.2 激活函数 136  
4.2.3 模型 136  
4.2.4 损失函数 136  
4.2.5 训练 136  
4.3 多层感知机的简洁实现.

138  
4.3.1 模型 138  
4.4 模型选择、欠拟合和过拟合 139  
4.4.1 训练误差和泛化误差 140  
4.4.2 模型选择 142  
4.4.3 欠拟合还是过拟合? 143  
4.4.4 多项式回归.

143  
4.4.4 多项式回归. 144  
4.5 权重衰减 149  
4.5.1 高维线性回归 151  
4.5.2 从零开始实现 151  
4.5.3 简洁实现 153  
4.6 暂退法（Dropout) 156  
4.6.1 重新审视过拟合 156  
4.6.2 扰动的稳健性 157  
4.6.3 实践中的暂退法 157  
4.6.4 从零开始实现 158  
4.6.5 简洁实现 161  
4.7 前向传播、反向传播和计算图 162  
4.7.1 前向传播 163  
4.7.2 前向传播计算图 163  
4.7.3 反向传播.. 164  
4.7.4 训练神经网络 165  
4.8 数值稳定性和模型初始化.

166  
4.8.1 梯度消失和梯度爆炸 166  
4.8.2 参数初始化 168  
4.9 环境和分布偏移 170  
4.9.1 分布偏移的类型 171  
4.9.2 分布偏移示例 173  
4.9.3 分布偏移纠正 174  
4.9.4 学习问题的分类法 177  
4.9.5 机器学习中的公平、责任和透明度 179  
4.10 实战Kaggle比赛：预测房价 180  
4.10.1 下载和缓存数据集 180  
4.10.2 Kaggle . 182  
4.10.3 访问和读取数据集 183  
4.10.4 数据预处理 184  
4.10.5 训练 185  
4.10.6 K折交叉验证. 186  
4.10.7 模型选择 187  
4.10.8 提交Kaggle预测 188  
深度学习计算 191  
5.1 层和块.

191  
5.1.1 自定义块 193  
5.1.2 顺序块. 194  
5.1.3 在前向传播函数中执行代码 195  
5.1.4 效率 197  
5.2 参数管理 197  
5.2.1 参数访问 198  
5.2.2 参数初始化 201  
5.2.3 参数绑定 203  
5.3 延后初始化 204  
5.3.1 实例化网络 205  
5.4 自定义层 205  
5.4.1 不带参数的层 206  
5.4.2 带参数的层 207  
5.5 读写文件 208  
5.5.1 加载和保存张量 208  
5.5.2 加载和保存模型参数 209  
5.6 GPU 211  
5.6.1 计算设备 212  
5.6.2 张量与GPU 213  
5.6.3 神经网络与GPU 215  
卷积神经网络 217  
6.1 从全连接层到卷积 218  
6.1.1 不变性 218  
6.1.

1 从全连接层到卷积 218  
6.1.1 不变性 218  
6.1.2 多层感知机的限制 219  
6.1.3 卷积 220  
6.1.4 “沃尔多在哪里”回顾 221  
6.2 图像卷积 222  
6.2.1 互相关运算 223  
6.2.2 卷积层 224  
6.2.3 图像中目标的边缘检测 225  
6.2.4 学习卷积核 226  
6.2.5 互相关和卷积 227  
6.2.6 特征映射和感受野 227  
6.3 填充和步幅 228  
6.3.1 填充 228  
6.3.2 步幅 230  
6.4 多输入多输出通道 232  
6.4.1 多输入通道 232  
6.4.2 多输出通道 233  
6.4.3 1 × 1 卷积层 234  
6.

4.1 多输入通道 232  
6.4.2 多输出通道 233  
6.4.3 1 × 1 卷积层 234  
6.5 汇聚层 236  
6.5.1 最大汇聚层和平均汇聚层 236  
6.5.2 填充和步幅. 238  
6.5.3 多个通道. 239  
6.6 卷积神经网络（LeNet） 240  
6.6.1 LeNet . 241  
6.6.2 模型训练 243  
现代卷积神经网络 247  
7.1 深度卷积神经网络（AlexNet) 248  
7.1.1 学习表征 248  
7.1.2 AlexNet. . 250  
7.1.3 读取数据集. 253  
7.1.4 训练AlexNet 254  
7.2 使用块的网络（VGG） 255  
7.2.1 VGG块 255  
7.2.2 VGG网络 256  
7.2.3 训练模型.

258  
7.3 网络中的网络（NiN） 259  
7.3.1 NiN块. 259  
7.3.2 NiN模型 261  
7.3.3 训练模型 262  
7.4 含并行连结的网络（GoogLeNet) 263  
7.4.1 Inception块 263  
7.4.2 GoogLeNet模型 264  
7.4.3 训练模型 267  
7.5 批量规范化.. 268  
7.5.1 训练深层网络 268  
7.5.2 批量规范化层 269  
7.5.3 从零实现 270  
7.5.4 使用批量规范化层的 LeNet 272  
7.5.5 简明实现 273  
7.5.6争议 274  
7.6 残差网络（ResNet） 275  
7.6.1 函数类 276  
7.6.2 残差块 277  
7.6.3 ResNet模型 279  
7.6.4 训练模型 282  
7.

1 函数类 276  
7.6.2 残差块 277  
7.6.3 ResNet模型 279  
7.6.4 训练模型 282  
7.7 稠密连接网络（DenseNet) 283  
7.7.1从ResNet到DenseNet 283  
7.7.2 稠密块体 284  
7.7.3 过渡层 285  
7.7.4 DenseNet模型 286  
7.7.5 训练模型 287  
3 循环神经网络 289  
8.1 序列模型 290  
8.1.1 统计工具 290  
8.1.2 训练 293  
8.1.3 预测 295  
8.2 文本预处理 298  
8.2.1 读取数据集. 299  
8.2.2 词元化 299  
8.2.3 词表 300  
8.2.4 整合所有功能 302  
8.3 语言模型和数据集 303  
8.3.1 学习语言模型 303  
8.3.

2.4 整合所有功能 302  
8.3 语言模型和数据集 303  
8.3.1 学习语言模型 303  
8.3.2 马尔可夫模型与n元语法 305  
8.3.3 自然语言统计 305  
8.3.4 读取长序列数据 308  
8.4 循环神经网络 312  
8.4.1 无隐状态的神经网络 313  
8.4.2 有隐状态的循环神经网络 313  
8.4.3 基于循环神经网络的字符级语言模型 315  
8.4.4困惑度（Perplexity） 315  
8.5 循环神经网络的从零开始实现 317  
8.5.1 独热编码 317  
8.5.2 初始化模型参数 318  
8.5.3 循环神经网络模型 319  
8.5.4 预测 320  
8.5.5 梯度裁剪 321  
8.5.6训练 322  
8.

5.4 预测 320  
8.5.5 梯度裁剪 321  
8.5.6训练 322  
8.6 循环神经网络的简洁实现.. 325  
8.6.1 定义模型 326  
8.6.2 训练与预测 328  
8.7 通过时间反向传播 329  
8.7.1 循环神经网络的梯度分析 330  
8.7.2 通过时间反向传播的细节 332  
现代循环神经网络 335  
9.1 门控循环单元（GRU） 335  
9.1.1 门控隐状态. 336  
9.1.2 从零开始实现 338  
9.1.3 简洁实现 .. 341  
9.2 长短期记忆网络（LSTM） 342  
9.2.1 门控记忆元.

342  
9.2.2 从零开始实现 345  
9.2.3 简洁实现 348  
9.3 深度循环神经网络 349  
9.3.1 函数依赖关系 350  
9.3.2 简洁实现. 350  
9.3.3训练与预测 351  
9.4 双向循环神经网络 352  
9.4.1 隐马尔可夫模型中的动态规划 352  
9.4.2 双向模型 354  
9.4.3 双向循环神经网络的错误应用 356  
9.5 机器翻译与数据集 357  
9.5.1 下载和预处理数据集 358  
9.5.2 词元化 359  
9.5.3 词表 361  
9.5.4 加载数据集 361  
9.5.5 训练模型 362  
9.6 编码器-解码器架构 364  
9.6.1 编码器 364  
9.6.2 解码器 365  
9.6.

6 编码器-解码器架构 364  
9.6.1 编码器 364  
9.6.2 解码器 365  
9.6.3 合并编码器和解码器 365  
9.7 序列到序列学习（seq2seq） 366  
9.7.1 编码器 367  
9.7.2 解码器 369  
9.7.3 损失函数 370  
9.7.4 训练 372  
9.7.5 预测 374  
9.7.6 预测序列的评估 375  
9.8 束搜索 377  
9.8.1 贪心搜索 377  
9.8.2 穷举搜索 378  
9.8.3 束搜索 378  
）注意力机制 381  
10.1 注意力提示.

1 贪心搜索 377  
9.8.2 穷举搜索 378  
9.8.3 束搜索 378  
）注意力机制 381  
10.1 注意力提示. 382  
10.1.1 生物学中的注意力提示 382  
10.1.2 查询、键和值 383  
10.1.3 注意力的可视化 384  
10.2 注意力汇聚： Nadaraya-Watson 核回归 386  
10.2.1 生成数据集 386  
10.2.2 平均汇聚... 387  
10.2.3 非参数注意力汇聚 388  
10.2.4 带参数注意力汇聚 389  
10.3 注意力评分函数. 393  
10.3.1 掩蔽softmax操作. 394  
10.3.2 加性注意力 395  
10.3.3 缩放点积注意力 397  
10.4 Bahdanau 注意力.

399  
10.4.1 模型 399  
10.4.2 定义注意力解码器 400  
10.4.3 训练 402  
10.5 多头注意力 404  
10.5.1 模型 404  
10.5.2 实现 405  
10.6 自注意力和位置编码 408  
10.6.1 自注意力 408  
10.6.2 比较卷积神经网络、循环神经网络和自注意力 409  
10.6.3 位置编码 410  
10.7 Transformer 413  
10.7.1 模型 413  
10.7.2 基于位置的前馈网络 415  
10.7.3 残差连接和层规范化 416  
10.7.4 编码器 417  
10.7.5 解码器 419  
10.7.6 训练 421  
优化算法 427  
11.1 优化和深度学习 427  
11.1.1 优化的目标.

428  
11.1.2 深度学习中的优化挑战 429  
11.2 凸性. 433  
11.2.1 定义 433  
11.2.2 性质 436  
11.2.3 约束 438  
11.3 梯度下降 440  
11.3.1 一维梯度下降 441  
11.3.2 多元梯度下降 444  
11.3.3 自适应方法. 446  
11.4 随机梯度下降. 451  
11.4.1 随机梯度更新 451  
11.4.2 动态学习率. 453  
11.4.3 凸目标的收敛性分析 454  
11.4.4 随机梯度和有限样本 456  
11.5 小批量随机梯度下降 457  
11.5.1 向量化和缓存 457  
11.5.2 小批量 459  
11.5.3 读取数据集.

460  
11.5.4 从零开始实现 461  
11.5.5 简洁实现 464  
11.6 动量法.. 466  
11.6.1 基础 466  
11.6.2 实际实验 471  
11.6.3 理论分析 474  
11.7 AdaGrad算法 476  
11.7.1 稀疏特征和学习率 476  
11.7.2 预处理 477  
11.7.3 算法 478  
11.7.4 从零开始实现 479  
11.7.5 简洁实现 480  
11.8 RMSProp算法. 482  
11.8.1 算法 482  
11.8.2 从零开始实现 483  
11.8.3 简洁实现 485  
11.9 Adadelta 486  
11.9.1 Adadelta算法 486  
11.9.2 代码实现 486  
11.10 Adam算法. 488  
11.10.1 算法 489  
11.10.2 实现 489  
11.10.3 Yogi .

488  
11.10.1 算法 489  
11.10.2 实现 489  
11.10.3 Yogi . 491  
11.11 学习率调度器 493  
11.11.1 一个简单的问题 493  
11.11.2 学习率调度器 495  
11.11.3 策略 497  
！计算性能 503  
12.1 编译器和解释器 503  
12.1.1 符号式编程 504  
12.1.2 混合式编程 506  
12.1.3 Sequential的混合式编程 506  
12.2 异步计算 508  
12.2.1 通过后端异步处理 509  
12.2.2 障碍器与阻塞器 511  
12.2.3 改进计算 511  
12.3 自动并行 512  
12.3.1 基于GPU的并行计算. 512  
12.3.2 并行计算与通信 513  
12.4 硬件.

512  
12.3.2 并行计算与通信 513  
12.4 硬件. 516  
12.4.1 计算机 517  
12.4.2 内存 517  
12.4.3 存储器 518  
12.4.4 CPU. 519  
12.4.5 GPU和其他加速卡 522  
12.4.6 网络和总线 525  
12.4.7 更多延迟 525  
12.5 多GPU训练 528  
12.5.1 问题拆分 528  
12.5.2 数据并行性 530  
12.5.3 简单网络 531  
12.5.4 数据同步 531  
12.5.5 数据分发 533  
12.5.6 训练 533  
12.6 多GPU的简洁实现 536  
12.6.1 简单网络 536  
12.6.2 网络初始化 537  
12.6.3 训练 537  
12.7 参数服务器 540  
12.7.1 数据并行训练 540  
12.7.2 环同步（Ring Synchronization) 542  
12.

7 参数服务器 540  
12.7.1 数据并行训练 540  
12.7.2 环同步（Ring Synchronization) 542  
12.7.3 多机训练 545  
12.7.4 键值存储 547  
计算机视觉 549  
13.1 图像增广 549  
13.1.1 常用的图像增广方法 550  
13.1.2 使用图像增广进行训练 554  
13.2 微调.. 557  
13.2.1 步骤 558  
13.2.2 热狗识别 559  
13.3 目标检测和边界框 564  
13.3.1 边界框 565  
13.4 锚框. 567  
13.4.1 生成多个锚框 567  
13.4.2 交并比（IoU） 570  
13.4.3 在训练数据中标注锚框 571  
13.4.4 使用非极大值抑制预测边界框 576  
13.5 多尺度目标检测.

581  
13.5.1 多尺度锚框. 581  
13.5.2 多尺度检测 583  
13.6 目标检测数据集. 584  
13.6.1 下载数据集. 584  
13.6.2 读取数据集 585  
13.6.3 演示 587  
13.7 单发多框检测（SSD） 588  
13.7.1 模型 588  
13.7.2 训练模型 594  
13.7.3 预测目标 596  
13.8 区域卷积神经网络（R-CNN）系列. 599  
13.8.1 R-CNN 600  
13.8.2 Fast R-CNN . 601  
13.8.3 Faster R-CNN 603  
13.8.4 Mask R-CNN 604  
13.9 语义分割和数据集 605  
13.9.1 图像分割和实例分割 605  
13.9.2 Pascal VOC2012 语义分割数据集 606  
13.10 转置卷积.

612  
13.10.1 基本操作 612  
13.10.2 填充、步幅和多通道. 614  
13.10.3 与矩阵变换的联系 615  
13.11 全卷积网络 617  
13.11.1 构造模型 617  
13.11.2 初始化转置卷积层 619  
13.11.3 读取数据集.. 621  
13.11.4 训练 621  
13.11.5 预测 622  
13.12 风格迁移 624  
13.12.1 方法 625  
13.12.2 阅读内容和风格图像 625  
13.12.3 预处理和后处理 626  
13.12.4 抽取图像特征 627  
13.12.5 定义损失函数 628  
13.12.6 初始化合成图像 630  
13.12.7 训练模型 631  
13.13 实战 Kaggle 比赛： 图像分类(CIFAR-10).

632  
13.13.1 获取并组织数据集 633  
13.13.2 图像增广 636  
13.13.3 读取数据集 637  
13.13.4 定义模型. 638  
13.13.5 定义训练函数 638  
13.13.6 训练和验证模型 639  
13.13.7 在 Kaggle 上对测试集进行分类并提交结果 640  
13.14 实战Kaggle比赛：狗的品种识别（ImageNet Dogs） 641  
13.14.1 获取和整理数据集 642  
13.14.2 图像增广 643  
13.14.3 读取数据集.

644  
13.14.4 微调预训练模型 644  
13.14.5 定义训练函数 645  
13.14.6 训练和验证模型 646  
13.14.7 对测试集分类并在Kaggle提交结果 647  
自然语言处理：预训练 649  
14.1 词嵌入（word2vec） 650  
14.1.1 为何独热向量是一个糟糕的选择 650  
14.1.2 自监督的word2vec. 651  
14.1.3 跳元模型(Skip-Gram) 651  
14.1.4 连续词袋（CBOW）模型 652  
14.2 近似训练 654  
14.2.1 负采样 654  
14.2.2 层序Softmax. 655  
14.3 用于预训练词嵌入的数据集 657  
14.3.1 读取数据集 657  
14.3.2 下采样 658  
14.3.3 中心词和上下文词的提取.

660  
14.3.4 负采样 661  
14.3.5 小批量加载训练实例 663  
14.3.6 整合代码 664  
14.4 预训练word2vec 666  
14.4.1 跳元模型 666  
14.4.2 训练 667  
14.4.3 应用词嵌入.

670  
14.5 全局向量的词嵌入（GloVe） 671  
14.5.1 带全局语料统计的跳元模型 671  
14.5.2 GloVe模型 672  
14.5.3 从条件概率比值理解GloVe模型 672  
14.6 子词嵌入 674  
14.6.1 fastText模型 674  
14.6.2 字节对编码(Byte Pair Encoding) 675  
14.7 词的相似性和类比任务.. 678  
14.7.1 加载预训练词向量 679  
14.7.2 应用预训练词向量 681  
14.8 来自Transformers的双向编码器表示（BERT） 683  
14.8.1 从上下文无关到上下文敏感 683  
14.8.2 从特定于任务到不可知任务 684  
14.8.3 BERT：把两个最好的结合起来 684  
14.8.4 输入表示.

685  
14.8.5 预训练任务 688  
14.8.6 整合代码. 690  
14.9 用于预训练BERT的数据集 692  
14.9.1 为预训练任务定义辅助函数 693  
14.9.2 将文本转换为预训练数据集 695  
14.10 预训练BERT.. 698  
14.10.1 预训练BERT 699  
14.10.2 用BERT表示文本. 701  
；自然语言处理：应用 703  
15.1 情感分析及数据集 704  
15.1.1 读取数据集.

701  
；自然语言处理：应用 703  
15.1 情感分析及数据集 704  
15.1.1 读取数据集. 704  
15.1.2 预处理数据集 705  
15.1.3 创建数据迭代器 706  
15.1.4 整合代码 707  
15.2 情感分析：使用循环神经网络 708  
15.2.1 使用循环神经网络表示单个文本 708  
15.2.2 加载预训练的词向量 710  
15.2.3 训练和评估模型 710  
15.3 情感分析：使用卷积神经网络 712  
15.3.1 一维卷积. 712  
15.3.2 最大时间汇聚层 714  
15.3.3 textCNN模型. 715  
15.4 自然语言推断与数据集 719  
15.4.1 自然语言推断 719  
15.4.2 斯坦福自然语言推断（SNLI）数据集.

719  
15.5 自然语言推断：使用注意力 724  
15.5.1 模型 724  
15.5.2 训练和评估模型 728  
15.6 针对序列级和词元级应用微调BERT 731  
15.6.1 单文本分类. 731  
15.6.2 文本对分类或回归 732  
15.6.3 文本标注 732  
15.6.4 问答 733  
15.7 自然语言推断：微调BERT 734  
15.7.1 加载预训练的BERT 735  
15.7.2 微调BERT的数据集 736  
15.7.3 微调BERT 738  
；附录：深度学习工具 741  
16.1 使用Jupyter Notebook . . 741  
16.1.1 在本地编辑和运行代码 741  
16.1.2 高级选项. 745  
16.2 使用Amazon SageMaker. 747  
16.2.1 注册 747  
16.2.2 创建SageMaker实例.

745  
16.2 使用Amazon SageMaker. 747  
16.2.1 注册 747  
16.2.2 创建SageMaker实例. 747  
16.2.3 运行和停止实例 749  
16.2.4 更新Notebook 749  
16.3 使用Amazon EC2实例 750  
16.3.1 创建和运行EC2实例 750  
16.3.2 安装CUDA 755  
16.3.3 安装库以运行代码 757  
16.3.4 远程运行Jupyter笔记本 757  
16.3.5 关闭未使用的实例 758  
16.4 选择服务器和GPU 758  
16.4.1 选择服务器 759  
16.4.2 选择GPU 760  
16.5 为本书做贡献.

763  
16.5.1 提交微小更改 763  
16.5.2 大量文本或代码修改.. 763  
16.5.3 提交主要更改 764  
16.6 d21 API 文档 767  
16.6.1 模型 767  
16.6.2 数据 767  
16.6.3 训练 767  
16.6.4 公用 767  
bliography 769
