# LADR4e

> 来源文件：`LADR4e.pdf` ｜ 索引版本：version-3 ｜ 第 4/6 部分

---

## 第 220 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( u ) = \langle u , v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c l c r } { { q ( x ) = \displaystyle { \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 1 } { 2 } } \cos ( \pi t ) d t \right) \sqrt { \frac { 1 } { 2 } } + \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 3 } { 2 } } t \cos ( \pi t ) d t \right) \sqrt { \frac { 3 } { 2 } } x } } } \\ { { + \displaystyle { \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 4 5 } { 8 } } \Big ( t ^ { 2 } - \frac { 1 } { 3 } \Big ) \cos ( \pi t ) d t \right) \sqrt { \frac { 4 5 } { 8 } } \Big ( x ^ { 2 }

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { q ( x ) = \frac { 1 5 } { 2 \pi ^ { 2 } } \big ( 1 - 3 x ^ { 2 } \big ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { q ( x ) = \frac { 1 0 5 } { 8 \pi ^ { 4 } } \bigg ( ( 2 7 - 2 \pi ^ { 2 } ) + \big ( 2 4 \pi ^ { 2 } - 2 7 0 \big ) x ^ { 2 } + \big ( 3 1 5 - 3 0 \pi ^ { 2 } \big ) x ^ { 4 } \bigg ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t = \int _ { - 1 } ^ { 1 } p q\tag{6.45}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = { \overline { { \varphi ( e _ { 1 } ) } } } e _ { 1 } + \cdots + { \overline { { \varphi ( e _ { n } ) } } } e _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( p ) = \int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t
$$

6.44 example: computation illustrating Riesz, representation theorem

Suppose we want to find a polynomial $q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ such that

$$
\int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t = \int _ { - 1 } ^ { 1 } p q\tag{6.45}
$$

for every polynomial $p \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ . To do this, we make $\mathcal { P } _ { 2 } ( \mathbf { R } )$ into an inner product space by defining $\langle p , q \rangle$ to be the right side of the equation above for $p , q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ Note that the left side of the equation above does not equal the inner product in $\mathcal { P } _ { 2 } ( \mathbf { R } )$ of $p$ and the function $t \mapsto \cos ( \pi t )$ because this last function is not a polynomial.

Define a linear functional $\varphi$ on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ by letting

$$
\varphi ( p ) = \int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t
$$

for each $p \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ .

Now use the orthonormal basis from Example 6.34 and apply formula 6.43 from the proof of the Riesz representation theorem to see that if $p \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ , then $\varphi ( p ) = \langle p , q \rangle$ , where

$$
\begin{array} { c l c r } { { q ( x ) = \displaystyle { \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 1 } { 2 } } \cos ( \pi t ) d t \right) \sqrt { \frac { 1 } { 2 } } + \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 3 } { 2 } } t \cos ( \pi t ) d t \right) \sqrt { \frac { 3 } { 2 } } x } } } \\
 { { + \displaystyle { \left( \int _ { - 1 } ^ { 1 } \sqrt { \frac { 4 5 } { 8 } } \Big ( t ^ { 2 } - \frac { 1 } { 3 } \Big ) \cos ( \pi t ) d t \right) \sqrt { \frac { 4 5 } { 8 } } \Big ( x ^ { 2 } - \frac { 1 } { 3 } \Big ) } . }

} \end{array}
$$

A bit of calculus applied to the equation above shows that

$$
\begin{array} { r } { q ( x ) = \frac { 1 5 } { 2 \pi ^ { 2 } } \big ( 1 - 3 x ^ { 2 } \big ) . } \end{array}
$$

The same procedure shows that if we want to find $q \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ such that 6.45 holds for all $p \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ , then we should take

$$
\begin{array} { r } { q ( x ) = \frac { 1 0 5 } { 8 \pi ^ { 4 } } \bigg ( ( 2 7 - 2 \pi ^ { 2 } ) + \big ( 2 4 \pi ^ { 2 } - 2 7 0 \big ) x ^ { 2 } + \big ( 3 1 5 - 3 0 \pi ^ { 2 } \big ) x ^ { 4 } \bigg ) . }

\end{array}
$$

Suppose V is finite-dimensional and $\varphi$ a linear functional on V. Then 6.43 gives a formula for the vector v that satisfies

$$
\varphi ( u ) = \langle u , v \rangle
$$

for all $u \in V .$ Specifically, we have

$$
v = { \overline { { \varphi ( e _ { 1 } ) } } } e _ { 1 } + \cdots + { \overline { { \varphi ( e _ { n } ) } } } e _ { n } .
$$

The right side of the equation above seems to depend on the orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ as well as on $\varphi .$ However, 6.42 tells us that v is uniquely determined by $\varphi .$ Thus the right side of the equation above is the same regardless of which orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V is chosen.

For two additional different proofs of the Riesz representation theorem, see 6.58 and also Exercise 13 in Section 6C.

---

## 第 221 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \dots + { \big | } \langle v , e _ { m } \rangle { \big | } ^ { 2 } \iff v \in \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| a _ { 1 } e _ { 1 } + \dotsb + a _ { m } e _ { m } \| ^ { 2 } = | a _ { 1 } | ^ { 2 } + \dotsb + | a _ { m } | ^ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { a _ { k } = \frac { 1 } { \sqrt { \pi } } \int _ { - \pi } ^ { \pi } f ( x ) \cos ( k x ) d x \quad \mathrm { a n d } \quad b _ { k } = \frac { 1 } { \sqrt { \pi } } \int _ { - \pi } ^ { \pi } f ( x ) \sin ( k x ) d x . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \sin x ) ( \sin y ) = { \frac { \cos ( x - y ) - \cos ( x + y ) } { 2 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { a _ { 0 } ^ { 2 } } { 2 } } + \sum _ { k = 1 } ^ { \infty } ( a _ { k } ^ { 2 } + b _ { k } ^ { 2 } ) \leq \int _ { - \pi } ^ { \pi } f ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \cos \theta , \sin \theta ) , ( - \sin \theta , \cos \theta ) \quad { \mathrm { a n d } } \quad ( \cos \theta , \sin \theta ) , ( \sin \theta , - \cos \theta )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \cos x ) ( \cos y ) = { \frac { \cos ( x - y ) + \cos ( x + y ) } { 2 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \sin x ) ( \cos y ) = { \frac { \sin ( x - y ) + \sin ( x + y ) } { 2 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { 1 } { \sqrt { 2 \pi } } } , { \frac { \cos x } { \sqrt { \pi } } } , { \frac { \cos 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \cos n x } { \sqrt { \pi } } } , { \frac { \sin x } { \sqrt { \pi } } } , { \frac { \sin 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \sin n x } { \sqrt { \pi } } }
$$

Exercises 6B

1 Suppose $e _ { 1 } , \ldots , e _ { m }$ is a list of vectors in V such that

$$
\| a _ { 1 } e _ { 1 } + \dotsb + a _ { m } e _ { m } \| ^ { 2 } = | a _ { 1 } | ^ { 2 } + \dotsb + | a _ { m } | ^ { 2 }
$$

for all $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F }$ Show that $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list.

This exercise provides a converse to 6.24.

2 (a) Suppose $\theta \in \mathbf { R }$ . Show that both

$$
( \cos \theta , \sin \theta ) , ( - \sin \theta , \cos \theta ) \quad { \mathrm { a n d } } \quad ( \cos \theta , \sin \theta ) , ( \sin \theta , - \cos \theta )
$$

are orthonormal bases of $\mathbf { R } ^ { 2 } .$

(b) Show that each orthonormal basis of $\mathbf { R } ^ { 2 }$ is of the form given by one of the two possibilities in (a).

3 Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list in V and $v \in V .$ Prove that

$$
\| v \| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \dots + { \big | } \langle v , e _ { m } \rangle { \big | } ^ { 2 } \iff v \in \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) .
$$

4 Suppose n is a positive integer. Prove that

$$
{ \frac { 1 } { \sqrt { 2 \pi } } } , { \frac { \cos x } { \sqrt { \pi } } } , { \frac { \cos 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \cos n x } { \sqrt { \pi } } } , { \frac { \sin x } { \sqrt { \pi } } } , { \frac { \sin 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \sin n x } { \sqrt { \pi } } }
$$

is an orthonormal list of vectors in $C [ - \pi , \pi ]$ , the vector space of continuous real-valued functions on $[ - \pi , \pi ]$ with inner product

$$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

Hint: The following formulas should help.

$$

Hint: The following formulas should help.

$$
( \sin x ) ( \cos y ) = { \frac { \sin ( x - y ) + \sin ( x + y ) } { 2 } }
$$

$$
( \sin x ) ( \sin y ) = { \frac { \cos ( x - y ) - \cos ( x + y ) } { 2 } }
$$

$$
( \cos x ) ( \cos y ) = { \frac { \cos ( x - y ) + \cos ( x + y ) } { 2 } }
$$

5 Suppose $f \colon [ - \pi , \pi ] \to \mathbf { R }$ is continuous. For each nonnegative integer k, define

$$
\begin{array} { r } { a _ { k } = \frac { 1 } { \sqrt { \pi } } \int _ { - \pi } ^ { \pi } f ( x ) \cos ( k x ) d x \quad \mathrm { a n d } \quad b _ { k } = \frac { 1 } { \sqrt { \pi } } \int _ { - \pi } ^ { \pi } f ( x ) \sin ( k x ) d x . } \end{array}
$$

Prove that

$$
{ \frac { a _ { 0 } ^ { 2 } } { 2 } } + \sum _ { k = 1 } ^ { \infty } ( a _ { k } ^ { 2 } + b _ { k } ^ { 2 } ) \leq \int _ { - \pi } ^ { \pi } f ^ { 2 } .

$$

The inequality above is actually an equality for all continuous functions $f \colon [ - \pi , \pi ] \ \to \ \mathbf { R }$ . However, proving that this inequality is an equality involves Fourier series techniques beyond the scope of this book.

---

## 第 222 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| e _ { k } - v _ { k } \| \leq { \frac { 1 } { \sqrt { n } } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\int _ { 0 } ^ { 1 } p ( x ) \cos ( \pi x ) d x = \int _ { 0 } ^ { 1 } p q
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| e _ { k } - v _ { k } \| < { \frac { 1 } { \sqrt { n } } }
$$

Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V.

(a) Prove that if $v _ { 1 } , \ldots , v _ { n }$ are vectors in V such that

$$
\| e _ { k } - v _ { k } \| < { \frac { 1 } { \sqrt { n } } }
$$

for each k, then $v _ { 1 } , \ldots , v _ { n }$ is a basis of V.

(b) Show that there exist $v _ { 1 } , \ldots , v _ { n } \in V$ such that

$$
\| e _ { k } - v _ { k } \| \leq { \frac { 1 } { \sqrt { n } } }
$$

for each k, but $v _ { 1 } , \ldots , v _ { n }$ is not linearly independent

This exercise states in (a) that an appropriately small perturbation of an orthonormal basis is a basis. Then (b) shows that the number $1 / { \sqrt { n } }$ on the right side of the inequality in (a) cannot be higher.

Suppose $T \in \mathcal { L } ( \mathbf { R } ^ { 3 } )$ has an upper-triangular matrix with respect to the basis $( 1 , 0 , 0 ) , ( 1 , 1 , 1 ) , ( 1 , 1 , 2 )$ . Find an orthonormal basis of $\mathbf { R } ^ { 3 }$ with respect to which T has an upper-triangular matrix.

Find an orthonormal basis of $\mathbf { R } ^ { 3 }$ with respect to which T has an upper-triangular matrix.

Make $\mathcal { P } _ { 2 } ( \mathbf { R } )$ into an inner product space by defining $\textstyle \langle p , q \rangle = \int _ { 0 } ^ { 1 } p q$ for all $p , q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$

(a) Apply the Gram-Schmidt procedure to the basis $1 , x , x ^ { 2 }$ to produce an orthonormal basis of $\mathcal { P } _ { 2 } ( \mathbf { R } )$

(b) The differentiation operator (the operator that takes p to $p ^ { \prime } )$ on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ has an upper-triangular matrix with respect to the basis $1 , x , x ^ { 2 } .$ which is not an orthonormal basis. Find the matrix of the differentiation operator on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ with respect to the orthonormal basis produced in (a) and verify that this matrix is upper triangular, as expected from the proof of 6.37.

Suppose $e _ { 1 } , \ldots , e _ { m }$ is the result of applying the Gram-Schmidt procedure to a linearly independent list $v _ { 1 } , \dots , v _ { m }$ in V. Prove that $\langle v _ { k } , e _ { k } \rangle > 0$ for each $k = 1 ,

\dots , v _ { m }$ in V. Prove that $\langle v _ { k } , e _ { k } \rangle > 0$ for each $k = 1 , \ldots , m .$

Suppose $v _ { 1 } , \dots , v _ { m }$ is a linearly independent list in V. Explain why the orthonormal list produced by the formulas of the Gram-Schmidt procedure (6.32) is the only orthonormal list $e _ { 1 } , \ldots , e _ { m }$ in V such that $\langle v _ { k } , e _ { k } \rangle > 0$ and span $( v _ { 1 } , \ldots , v _ { k } ) = { \mathrm { s p a n } } ( e _ { 1 } , \ldots , e _ { k } )$ for each $k = 1 , \ldots , m$

The result in this exercise is used in the proof of 7.

\ldots , e _ { k } )$ for each $k = 1 , \ldots , m$

The result in this exercise is used in the proof of 7.58

11 Find a polynomial $q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ such that $\textstyle p { \left( { \frac { 1 } { 2 } } \right) } = \int _ { 0 } ^ { 1 } p q$ for every $p \in \mathcal { P } _ { 2 } ( \mathbf { R } )$

12 Find a polynomial $q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ such that

$$
\int _ { 0 } ^ { 1 } p ( x ) \cos ( \pi x ) d x = \int _ { 0 } ^ { 1 } p q
$$

for every $p \in \mathcal { P } _ { 2 } ( \mathbf { R } )$

8

10

7

9

6

---

## 第 223 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } ) = \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S T = T S
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle v _ { j } , u _ { k } \rangle = { \left\{ \begin{array} { l l } { 0 } & { { \mathrm { i f } } j \neq k , } \\
 { 1 } & { { \mathrm { i f } } j = k . } \end{array} \right. }
$$

Show that a list $v _ { 1 } , \dots , v _ { m }$ of vectors in V is linearly dependent if and only if the Gram-Schmidt formula in 6.32 produces $f _ { k } = 0$ for some $k \in \{ 1 , \ldots , m \}$

This exercise gives an alternative to Gaussian elimination techniques for determining whether a list of vectors in an inner product space is linearly dependent.

Suppose V is a real inner product space and $v _ { 1 } , \dots , v _ { m }$ is a linearly independent list of vectors in V. Prove that there exist exactly $2 ^ { m }$ orthonormal lists $e _ { 1 } , \ldots , e _ { m }$ of vectors in V such that

$$
\operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } ) = \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } )
$$

for all $k \in \{ 1 , \ldots , m \}$

Suppose $\langle \cdot , \cdot \rangle _ { 1 }$ and $\langle \cdot , \cdot \rangle _ { 2 }$ are inner products on V such that $\langle u , v \rangle _ { 1 } = 0$ if and only if $\langle u , v \rangle _ { 2 } = 0$ .

Prove that there is a positive number c such that $\langle u , v \rangle _ { 1 } = c \langle u , v \rangle _ { 2 }$ for every u, $v \in V .$

This exercise shows that if two inner products have the same pairs of orthogonal vectors, then each of the inner products is a scalar multiple of the other inner product.

Suppose V is finite-dimensional. Suppose $\langle \cdot , \cdot \rangle _ { 1 } , \langle \cdot , \cdot \rangle _ { 2 }$ are inner products on V with corresponding norms $\lVert \cdot \rVert _ { 1 }$ and $\| \cdot \| _ { 2 }$ . Prove that there exists a positive number c such that $\| v \| _ { 1 } \leq c \| v \| _ { 2 }$ for every $v \in V .$

Suppose ${ \bf F } = { \bf C }$ and V is finite-dimensional. Prove that if T is an operator on V such that 1 is the only eigenvalue of T and $\| T v \| \leq \| v \|$ for all $v \in V ,$ then T is the identity operator.

Prove that if T is an operator on V such that 1 is the only eigenvalue of T and $\| T v \| \leq \| v \|$ for all $v \in V ,$ then T is the identity operator.

Suppose $u _ { 1 } , \ldots , u _ { m }$ is a linearly independent list in V. Show that there exists $v \in V$ such that $\langle u _ { k } , v \rangle = 1$ for all $k \in \{ 1 , \ldots , m \}$

Suppose $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. Prove that there exists a basis $u _ { 1 } , \ldots , u _ { n }$ of V such that

$$
\langle v _ { j } , u _ { k } \rangle = { \left\{ \begin{array} { l l } { 0 } & { { \mathrm { i f } } j \neq k , } \\
 { 1 } & { { \mathrm { i f } } j = k . } \end{array} \right. }
$$

Suppose ${ \bf F } = { \bf C }$ , V is finite-dimensional, and ${ \mathcal { E } } \subseteq { \mathcal { L } } ( V )$ is such that

$$
S T = T S
$$

for all S, $T \in { \mathcal { E } }$ . Prove that there is an orthonormal basis of V with respect to which every element of E has an upper-triangular matrix.

Prove that there is an orthonormal basis of V with respect to which every element of E has an upper-triangular matrix.

This exercise strengthens Exercise 9(b) in Section 5E (in the context of inner product spaces) by asserting that the basis in that exercise can be chosen to be orthonormal.

Suppose ${ \textbf { F } } = { \textbf { C } }$ , V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and all eigenvalues of T have absolute value less than 1. Let $\epsilon > 0$ . Prove that there exists a positive integer m such that $\| T ^ { m } v \| \leq \epsilon \| v \|$ for every $v \in V .$

15

16

17

14

18

19

20

21

13

---

## 第 224 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( f ) = \langle f , g \rangle
$$

Suppose C[–1, 1] is the vector space of continuous real-valued functions on the interval [-1, 1] with inner product given by

$$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

for all $f , g \in C [ - 1 , 1 ]$ . Let $\varphi$ be the linear functional on C[-1, 1] defined by $\varphi ( f ) = f ( 0 )$ . Show that there does not exist $g \in C [ - 1 , 1 ]$ such that

$$
\varphi ( f ) = \langle f , g \rangle
$$

for every $f \in C [ - 1 , 1 ]$

This exercise shows that the Riesz representation theorem (6.42) does not hold on infinite-dimensional vector spaces without additional hypotheses on V and $\varphi .$

23 For all $u , v \in V ,$ define d $( u , v ) = \| u - v \| .$

(a) Show that d is a metric on V.

(b) Show that if V is finite-dimensional, then d is a complete metric on V (meaning that every Cauchy sequence converges).

(c) Show that every finite-dimensional subspace of V is a closed subset of V (with respect to the metric d ).

This exercise requires familiarity with metric spaces.

orthogonality at the Supreme Court

Law professor Richard Friedman presenting a case before the U.S. Supreme Court in 2010:

Mr. Friedman: I think that issue is entirely orthogonal to the issue here because the Commonwealth is acknowledging

Chief Justice Roberts: I'm sorry. Entirely what?

Mr. Friedman: Orthogonal. Right angle.

Friedman: I think that issue is entirely orthogonal to the issue here because the Commonwealth is acknowledging

Chief Justice Roberts: I'm sorry. Entirely what?

Mr. Friedman: Orthogonal. Right angle. Unrelated. Irrelevant.

Chief Justice Roberts: Oh.

Justice Scalia: What was that adjective? I liked that.

Mr. Friedman: Orthogonal.

Chief Justice Roberts: Orthogonal.

Mr. Friedman: Right, right.

Justice Scalia: Orthogonal, ooh. (Laughter.)

Justice Kennedy: I knew this case presented us a problem. (Laughter.)

22

---

## 第 225 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) ) ^ { \perp } = \operatorname { s p a n } ( f _ { 1 } , \dots , f _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U ^ { \perp } = \big \{ ( 0 , 0 , x , y , z ) \in \mathbf { F } ^ { 5 } : x , y , z \in \mathbf { F } \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U ^ { \perp } = \{ v \in V : \langle u , v \rangle = 0 { \mathrm { ~ f o r ~ e v e r y ~ } } u \in U \} .
$$

6C Orthogonal Complements and Minimization Problems

Orthogonal Complements



If U is a subset of V, then the orthogonal complement of U, denoted by $U ^ { \perp }$ is the set of all vectors in V that are orthogonal to every vector in U:

$$
U ^ { \perp } = \{ v \in V : \langle u , v \rangle = 0 { \mathrm { ~ f o r ~ e v e r y ~ } } u \in U \} .
$$

The orthogonal complement $U ^ { \perp }$ depends on V as well as on U. However, the inner product space V should always be clear from the context and thus it can be omitted from the notation.

$$

The orthogonal complement $U ^ { \perp }$ depends on V as well as on U. However, the inner product space V should always be clear from the context and thus it can be omitted from the notation.

6.47 example: orthogonal complements

• If $V = \mathbf { R } ^ { 3 }$ and U is the subset of V consisting of the single point (2, 3, 5), then $U ^ { \perp }$ is the plane $\left\{ ( x , y , z ) \in \mathbf { R } ^ { 3 } : 2 x + 3 y + 5 z = 0 \right\}$

• If $V = \mathbf { R } ^ { 3 }$ and U is the plane $\left\{ ( x , y , z ) \in \mathbf { R } ^ { 3 } : 2 x + 3 y + 5 z = 0 \right\}$ , then $U ^ { \perp }$ is the line {(2t, 3t, 5t) $: t \in \mathbf { R } \}$

• More generally, if U is a plane in $\mathbf { R } ^ { 3 }$ containing the origin, then $U ^ { \perp }$ is the line containing the origin that is perpendicular to U.

• If U is a line in $\mathbf { R } ^ { 3 }$ containing the origin, then $U ^ { \perp }$ is the plane containing the origin that is perpendicular to U.

• If U is a line in $\mathbf { R } ^ { 3 }$ containing the origin, then $U ^ { \perp }$ is the plane containing the origin that is perpendicular to U.

• If $V = \mathbf { F } ^ { 5 } \operatorname { a n d } U = \{ ( a , b , 0 , 0 , 0 ) \in \mathbf { F } ^ { 5 } : a , b \in \mathbf { F } \}$ , then

$$
U ^ { \perp } = \big \{ ( 0 , 0 , x , y , z ) \in \mathbf { F } ^ { 5 } : x , y , z \in \mathbf { F } \big \} .
$$

• If $e _ { 1 } , \ldots , e _ { m } , f _ { 1 } , \ldots , f _ { n }$ is an orthonormal basis of V, then

$$
( \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) ) ^ { \perp } = \operatorname { s p a n } ( f _ { 1 } , \dots , f _ { n } ) .
$$

We begin with some straightforward consequences of the definition.

---

## 第 226 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = U + U ^ { \bot } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v + w \rangle = \langle u , v \rangle + \langle u , w \rangle = 0 + 0 = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , \lambda v \rangle = { \overline { { \lambda } } } \langle u , v \rangle = { \overline { { \lambda } } } \cdot 0 = 0 .
$$

Proof

(a) Suppose U is a subset of V. Then $\langle u , 0 \rangle = 0$ for every $u \in U ;$ thus $0 \in U ^ { \perp }$ Suppose $v , w \in U ^ { \perp } . \operatorname { I f } u \in U .$ then

$$
\langle u , v + w \rangle = \langle u , v \rangle + \langle u , w \rangle = 0 + 0 = 0 .
$$

Thus $v + w \in U ^ { \perp }$ , which shows that $U ^ { \perp }$ is closed under addition.

Similarly, suppose $\lambda \in \mathbf { F }$ and $v \in U ^ { \perp }$ If $u \in U$ , then

$$
\langle u , \lambda v \rangle = { \overline { { \lambda } } } \langle u , v \rangle = { \overline { { \lambda } } } \cdot 0 = 0 .
$$

Thus $\lambda v \in U ^ { \perp }$ , which shows that $U ^ { \perp }$ is closed under scalar multiplication.   
Thus $U ^ { \perp }$ is a subspace of V.

Thus $U ^ { \perp }$ is a subspace of V.

(b) Suppose that $v \in V .$ Then $\langle 0 , v \rangle = 0$ , which implies that $v \in \{ 0 \} ^ { \perp } ,$ Thus $\{ 0 \} ^ { \perp } = V .$

(c) Suppose that $v \in V ^ { \perp } ,$ Then $\langle v , v \rangle = 0 .$ , which implies that $v = 0 ,$ Thus $V ^ { \perp } = \{ 0 \}$

(d) Suppose U is a subset of V and $u \in U \cap U ^ { \perp }$ . Then $\langle u , u \rangle = 0 .$ ,which implies that $u = 0$ Thus $U \cap U ^ { \bot } \subseteq \{ 0 \}$

(e) Suppose G and H are subsets of V and $G \subseteq H$ Suppose $v \in H ^ { \perp } ,$ Then $\langle u , v \rangle = 0$ for every $u \in H$ , which implies that $\langle u , v \rangle = 0$ for every $u \in G$ Hence $v \in G ^ { \perp }$ Thus $H ^ { \perp } \subseteq G ^ { \perp }$ ■

Recall that if U and W are subspaces of V, then V is the direct sum of U and W (written $V = U \oplus W )$ if each element of V can be written in exactly one way as a vector in U plus a vector in W (see 1.41).

Furthermore, this happens if and only if $V = U + W$ and $U \cap W = \{ 0 \}$ (see 1.46).

The next result shows that every finite-dimensional subspace of V leads to a natural direct sum decomposition of V. See Exercise 16 for an example showing that the result below can fail without the hypothesis that the subspace U is finitedimensional.

Proof First we will show that

$$
V = U + U ^ { \bot } .
$$

To do this, suppose that $v \in V .$ Let $e _ { 1 } , \ldots , e _ { m }$ be an orthonormal basis of U. We want to write v as the sum of a vector in U and a vector orthogonal to U.

---

## 第 227 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l r } & { } & { \mathrm { W e ~ h a v e } } \\
 & { } & { 6 . 5 0 \qquad v = \underbrace { \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { m } \rangle e _ { m } } _ { u } + \underbrace { v - \langle v , e _ { 1 } \rangle e _ { 1 } - \dots - \langle v , e _ { m } \rangle e _ { m } } _ { w } . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { \langle w , e _ { k } \rangle = \langle v , e _ { k } \rangle - \langle v , e _ { k } \rangle } } \\
 { { } } \\
 { { = 0 . } } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U \subseteq ( U ^ { \bot } ) ^ { \bot } .
$$

$$
\begin{array} { r l r } & { } & { \mathrm { W e ~ h a v e } } \\
 & { } & { 6 . 5 0 \qquad v = \underbrace { \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { m } \rangle e _ { m } } _ { u } + \underbrace { v - \langle v , e _ { 1 } \rangle e _ { 1 } - \dots - \langle v , e _ { m } \rangle e _ { m } } _ { w } . } \end{array}
$$

Let u and w be defined as in the equation above (as was done in the proof of 6.26). Because each $e _ { k } \in U$ , we see that $u \in U$ . Because $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list, for each $k = 1 , \ldots , m$ we have

$$
\begin{array} { c } { { \langle w , e _ { k } \rangle = \langle v , e _ { k } \rangle - \langle v , e _ { k } \rangle } } \\
 { { } } \\
 { { = 0 . }

} \end{array}
$$

Thus w is orthogonal to every vector in span $( e _ { 1 } , \ldots , e _ { m } )$ , which shows that $w \in U ^ { \perp }$ Hence we have written $v = u + w$ , where $u \in U$ and $w \in U ^ { \perp }$ , completing the proof that $V = U + U ^ { \bot }$

From $6 . 4 8 ( \mathrm { d } )$ , we know that $U \cap U ^ { \bot } = \{ 0 \}$ . Now equation $V = U + U ^ { \bot }$ implies that $V = U \oplus U ^ { \perp } ( \sec 1 . 4 6 )$ ■

Now we can see how to compute dim $U ^ { \perp }$ from dim U.



Proof The formula for dim $U ^ { \perp }$ follows immediately from 6.49 and 3.94.

The next result is an important consequence of 6.49.



Proof First we will show that

6.53

$$
U \subseteq ( U ^ { \bot } ) ^ { \bot } .
$$

To do this, suppose $u \in U$ .Then $\langle u , w \rangle = 0$ for every $w \in U ^ { \perp }$ (by the definition of $U ^ { \perp } )$ . Because u is orthogonal to every vector in $U ^ { \perp }$ we have $u \in ( U ^ { \perp } ) ^ { \perp }$ completing the proof of 6.53.

Because u is orthogonal to every vector in $U ^ { \perp }$ we have $u \in ( U ^ { \perp } ) ^ { \perp }$ completing the proof of 6.53.

To prove the inclusion in the other direction, suppose $v \in ( U ^ { \bot } ) ^ { \bot }$ . By 6.49, we can write $\boldsymbol { v } = \boldsymbol { u } + \boldsymbol { w }$ , where $u \in U$ and $w \in U ^ { \perp }$ . We have $v - u = w \in U ^ { \perp }$ Because $v \in ( U ^ { \bot } ) ^ { \bot }$ and $u \in ( U ^ { \perp } ) ^ { \perp }$ (from 6.53), we have $v - u \in ( U ^ { \bot } ) ^ { \bot }$ . Thus $v - u \in U ^ { \perp } \cap ( U ^ { \perp } ) ^ { \perp }$ , which implies that $v - u = 0 \ [ \mathrm { b y } \ 6 . 4 8 ( \mathrm { d } ) ]$ , which implies that $v = u ,$ , which implies that $v \in U$ . Thus $( U ^ { \bot } ) ^ { \bot } \subseteq U$ , which along with 6.53 completes the proof. ■

---

## 第 228 页

Suppose U is a subspace of V and we want to show that $U = V .$ In some situations, the easiest way to do this is to show that the only vector orthogonal to



U is 0, and then use the result below. For example, the result below is useful for Exercise 4.



Proof First suppose $U ^ { \perp } = \{ 0 \}$ . Then by 6.52, $U = ( U ^ { \perp } ) ^ { \perp } = \{ 0 \} ^ { \perp } = V ,$ as desired.

Conversely, if $U = V ,$ then $U ^ { \perp } = V ^ { \perp } = \{ 0 \}$ by 6.48(c).

We now define an operator $P _ { U }$ for each finite-dimensional subspace U of V.

---

## 第 229 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } = u _ { 1 } + w _ { 1 } \quad \mathrm { a n d } \quad v _ { 2 } = u _ { 2 } + w _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
P _ { U } ( v _ { 1 } + v _ { 2 } ) = u _ { 1 } + u _ { 2 } = P _ { U } v _ { 1 } + P _ { U } v _ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } + v _ { 2 } = ( u _ { 1 } + u _ { 2 } ) + ( w _ { 1 } + w _ { 2 } ) ,
$$

Proof

(a) To show that $P _ { U }$ is a linear map on V, suppose $v _ { 1 } , v _ { 2 } \in V .$ Write

$$
v _ { 1 } = u _ { 1 } + w _ { 1 } \quad \mathrm { a n d } \quad v _ { 2 } = u _ { 2 } + w _ { 2 }
$$

with $u _ { 1 } , u _ { 2 } \in U$ and $w _ { 1 } , w _ { 2 } \in U ^ { \perp }$ . Thus $P _ { U } v _ { 1 } = u _ { 1 }$ and $P _ { U } v _ { 2 } = u _ { 2 }$ . Now

$$
v _ { 1 } + v _ { 2 } = ( u _ { 1 } + u _ { 2 } ) + ( w _ { 1 } + w _ { 2 } ) ,
$$

where $u _ { 1 } + u _ { 2 } \in U$ and $w _ { 1 } + w _ { 2 } \in U ^ { \perp }$ . Thus

$$
P _ { U } ( v _ { 1 } + v _ { 2 } ) = u _ { 1 } + u _ { 2 } = P _ { U } v _ { 1 } + P _ { U } v _ { 2 } .

$$

Similarly, suppose $\lambda \in \mathbf { F }$ and $v \in V .$ Write $\boldsymbol { v } = \boldsymbol { u } + \boldsymbol { w }$ , where $u \in U$ and $w \in U ^ { \perp }$ Then $\lambda v = \lambda u + \lambda w$ with $\lambda u \in U$ and $\lambda w \in U ^ { \perp }$ . Thus $P _ { U } ( \lambda v ) = \lambda u = \lambda P _ { U } v .$

Hence $P _ { U }$ is a linear map from V to V.

(b) Suppose $u \in U$ We can write $u = u + 0$ , where $u \in U$ and $0 \in U ^ { \perp }$ . Thus $P _ { U } u = u .$

(c) Suppose $w \in U ^ { \perp } ,$ We can write $w = 0 + w .$ where $0 \in U$ and $w \in U ^ { \perp }$ . Thus $P _ { U } w = 0 .$

(d) The definition of $P _ { U }$ implies that range $P _ { U } \subseteq U$ . Furthermore, (b) implies that $U \subseteq { \mathrm { r a n g e } } P _ { U }$ . Thus range $P _ { U } = U$

(e) The inclusion $U ^ { \perp } \subseteq \mathrm { n u l l } P _ { U }$ follows from (c).

Thus range $P _ { U } = U$

(e) The inclusion $U ^ { \perp } \subseteq \mathrm { n u l l } P _ { U }$ follows from (c). To prove the inclusion in the other direction, note that if $v \in \mathrm { n u l l } P _ { U }$ then the decomposition given by 6.49 must be $v = 0 + v ,$ where $0 \in U$ and $v \in U ^ { \perp }$ . Thus null $P _ { U } \subseteq U ^ { \bot }$

---

## 第 230 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| P _ { U } v \| ^ { 2 } = \| u \| ^ { 2 } \leq \| u \| ^ { 2 } + \| w \| ^ { 2 } = \| v \| ^ { 2 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( P _ { U } ^ { \ 2 } ) v = P _ { U } ( P _ { U } v ) = P _ { U } u = u = P _ { U } v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v - P _ { U } v = v - u = w \in U ^ { \perp } .
$$

(f) If $v \in V$ and $v = u + w$ with $u \in U$ and $w \in U ^ { \perp }$ , then

$$
v - P _ { U } v = v - u = w \in U ^ { \perp } .
$$

(g) If $v \in V$ and $v = u + w$ with $u \in U$ and $w \in U ^ { \perp }$ then

$$
( P _ { U } ^ { \ 2 } ) v = P _ { U } ( P _ { U } v ) = P _ { U } u = u = P _ { U } v .
$$

(h) If $v \in V$ and $v = u + w$ with $u \in U$ and $w \in U ^ { \perp }$ , then

$$
\| P _ { U } v \| ^ { 2 } = \| u \| ^ { 2 } \leq \| u \| ^ { 2 } + \| w \| ^ { 2 } = \| v \| ^ { 2 } ,
$$

where the last equality comes from the Pythagorean theorem.

(i) The formula for $P _ { U } v$ follows from equation 6.50 in the proof of 6.49.

In the previous section we proved the Riesz representation theorem (6.42), whose key part states that every linear functional on a finite-dimensional inner product space is given by taking the inner product with some fixed vector. Seeing a different proof often provides new insight. Thus we now give a new proof of the key part of the Riesz representation theorem using orthogonal complements instead of orthonormal bases as in our previous proof.

Seeing a different proof often provides new insight. Thus we now give a new proof of the key part of the Riesz representation theorem using orthogonal complements instead of orthonormal bases as in our previous proof.

The restatement below of the Riesz representation theorem provides an identification of V with $V ^ { \prime } .$ We will prove only the “onto" part of the result below because the more routine $\scriptstyle \cdots _ { \mathrm { o n e - t o - o n e } } ,$ part of the result can be proved as in 6.42.

Intuition behind this new proof: If $\varphi \in V ^ { \prime } , v \in V ,$ and $\varphi ( u ) = \langle u , v \rangle$ for all $u \in V ,$ then $v \in ( \mathrm { n u l l } \varphi ) ^ { \perp }$ . However, $( \mathrm { \ n u l l } \varphi ) ^ { \perp }$ is a one-dimensional subspace of V (except for the trivial case in which $\varphi = 0 )$ , as follows from 6.51 and 3.21. Thus we can obtain v by choosing any nonzero element of $( \mathrm { \ n u l l } \varphi ) ^ { \perp }$ and then multiplying by an appropriate scalar, as is done in the proof below.



Then $v \in ( \mathrm { n u l l } \varphi ) ^ { \perp }$ Also, $v \neq 0$ (because w $\notin$ null φ).

---

## 第 231 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } { \| v - P _ { U } v \| ^ { 2 } \leq \| v - P _ { U } v \| ^ { 2 } + \| P _ { U } v - u \| ^ { 2 } } & { } \\
 { \ } & { } \\
 { \qquad = \left\| ( v - P _ { U } v ) + ( P _ { U } v - u ) \right\| ^ { 2 } } & { } \\
 { \ } & { = \| v - u \| ^ { 2 } , } \end{array}\tag{6.62}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = { \frac { \varphi ( u ) } { \| v \| ^ { 2 } } } \langle v , v \rangle = \varphi ( u ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u = \left( u - \frac { \varphi ( u ) } { \varphi ( v ) } v \right) + \frac { \varphi ( u ) } { \| v \| ^ { 2 } } v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| = \frac { | \varphi ( w ) | } { \| w \| } .\tag{6.60}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v - P _ { U } v \| \leq \| v - u \| .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( v ) = { \frac { | \varphi ( w ) | ^ { 2 } } { \| w \| ^ { 2 } } } = \| v \| ^ { 2 } .
$$

Taking the norm of both sides of 6.59 gives

$$
\| v \| = \frac { | \varphi ( w ) | } { \| w \| } .\tag{6.60}
$$

Applying $\varphi$ to both sides of 6.59 and then using 6.60, we have

$$
\varphi ( v ) = { \frac { | \varphi ( w ) | ^ { 2 } } { \| w \| ^ { 2 } } } = \| v \| ^ { 2 } .
$$

Now suppose $u \in V .$ Using the equation above, we have

$$
u = \left( u - \frac { \varphi ( u ) } { \varphi ( v ) } v \right) + \frac { \varphi ( u ) } { \| v \| ^ { 2 } } v .
$$

The first term in parentheses above is in null $\varphi$ and hence is orthogonal to $v .$ Thus taking the inner product of both sides of the equation above with $v$ shows that

$$
\langle u , v \rangle = { \frac { \varphi ( u ) } { \| v \| ^ { 2 } } } \langle v , v \rangle = \varphi ( u ) .
$$

Thus $\varphi = \varphi _ { v }$ , showing that $v \mapsto \varphi _ { v }$ is surjective, as desired.

See Exercise 13 for yet another proof of the Riesz representation theorem.

See Exercise 13 for yet another proof of the Riesz representation theorem.

Minimization Problems

The following problem often arises: Given a subspace U of V and a point $v \in V ,$ find a point $u \in U$ such that $\lVert \boldsymbol { v } - \boldsymbol { u } \rVert$ is as small as possible. The next result shows that $u = P _ { U } v$ is the unique solution of this minimization problem.

The remarkable simplicity of the solution to this minimization problem has led to many important applications of inner product spaces outside of pure mathematics.

6.61 minimizing distance to a subspace

Suppose U is a finite-dimensional subspace of V, $v \in V ,$ and $u \in U$ Then

$$
\| v - P _ { U } v \| \leq \| v - u \| .
$$

Furthermore, the inequality above is an equality if and only if $u = P _ { U } v .$

Proof We have

$$
\begin{array} { r l } { \| v - P _ { U } v \| ^ { 2 } \leq \| v - P _ { U } v \| ^ { 2 } + \| P _ { U } v - u \| ^ { 2 } } & { } \\
 { \ } & { } \\
 { \qquad = \left\| ( v - P _ { U } v ) + ( P _ { U } v - u ) \right\| ^ { 2 } } & { } \\
 { \ } & { = \| v - u \| ^ { 2 } , } \end{array}\tag{6.62}
$$

---

## 第 232 页

[Source visual] LADR4e.pdf: $P _ { U } v$ is the closest point in U to v.
Context: The inequality proved above is an equality if and only if 6.62 is an equality, which happens if and only if $\| P _ { U } v - u \| = 0$ , which happens if and only if $u = P _ { U } v . \mathbb { \quad }$ The last result is often combined with the formula $6 . 5 7 ( \mathrm { i } )$ to compute explicit solutions to minimization problems, as in the following example.

[Source visual] LADR4e.pdf: Source figure
Context: $$
\int _ { - \pi } ^ { \pi } \left| \sin x - u ( x ) \right| ^ { 2 } d x
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u ( x ) = 0 . 9 8 7 8 6 2 x - 0 . 1 5 5 2 7 1 x ^ { 3 } + 0 . 0 0 5 6 4 3 1 2 x ^ { 5 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

6.64

where the first line above holds because $0 \leq \| P _ { U } v - u \| ^ { 2 } ,$ the second line above comes from the Pythagorean theorem [which applies because $v - P _ { U } v \in U ^ { \perp }$ by $6 . 5 7 ( \mathrm { f } )$ and $P _ { U } v - u \in U ]$ , and the third line above holds by simple algebra. Taking square roots gives the desired inequality.

The inequality proved above is an equality if and only if 6.62 is an equality, which happens if and only if $\| P _ { U } v - u \| = 0$ , which happens if and only if $u = P _ { U } v . \mathbb { \quad }$

$P _ { U } v$ is the closest point in U to v.

The last result is often combined with the formula $6 . 5 7 ( \mathrm { i } )$ to compute explicit solutions to minimization problems, as in the following example.

| 6.63 example: using linear algebra to approximate the sine function

Suppose we want to find a polynomial u with real coefficients and of degree at most 5 that approximates the sine function as well as possible on the interval $[ - \pi , \pi ]$ , in the sense that

$$
\int _ { - \pi } ^ { \pi } \left| \sin x - u ( x ) \right| ^ { 2 } d x
$$

is as small as possible.

Let $C [ - \pi , \pi ]$ denote the real inner product space of continuous real-valued functions on $[ - \pi , \pi ]$ with inner product

$$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

Let $v \in C [ - \pi , \pi ]$ be the function defined by $v ( x ) = \sin x$ . Let U denote the subspace of $C [ - \pi , \pi ]$ consisting of the polynomials with real coefficients and of degree at most 5. Our problem can now be reformulated as follows:

Find $u \in U$ such that $\lVert \boldsymbol { v } - \boldsymbol { u } \rVert$ is as small as possible.

To compute the solution to our approximation problem, first apply the Gram–-Schmidt procedure (using the in-

A computer that can integrate is useful here.

ner product given by 6.64) to the basis $1 , x , x ^ { 2 } , x ^ { 3 } , x ^ { 4 } , x ^ { 5 }$ of U, producing an orthonormal basis $e _ { 1 } , e _ { 2 } , e _ { 3 } , e _ { 4 } , e _ { 5 } , e _ { 6 }$ of U. Then, again using the inner product given by 6.64, compute $P _ { U } v$ using 6.57(i) (with $m = 6 )$ . Doing this computation shows that $P _ { U } v$ is the function u defined by

6.65

$$
u ( x ) = 0 .

Doing this computation shows that $P _ { U } v$ is the function u defined by

6.65

$$
u ( x ) = 0 . 9 8 7 8 6 2 x - 0 . 1 5 5 2 7 1 x ^ { 3 } + 0 . 0 0 5 6 4 3 1 2 x ^ { 5 } ,
$$

where the $\pi \mathbf { \hat { s } }$ that appear in the exact answer have been replaced with a good decimal approximation. By 6.61, the polynomial u above is the best approximation to the sine function on $[ - \pi , \pi ]$ using polynomials of degree at most 5 (here “best approximation"means in the sense of minimizing ${ \textstyle \int _ { - \pi } ^ { \pi } }$ |sin $x - u ( x ) | ^ { 2 } d x )$

---

## 第 233 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( x ) = x - { \frac { x ^ { 3 } } { 3 ! } } + { \frac { x ^ { 5 } } { 5 ! } } .\tag{6.66}
$$

[Source visual] LADR4e.pdf: Graphs on $[ - \pi , \pi ]$ of the sine function (red) and its best fifth degree polynomial approximation u (blue) from 6.65.
Context: To see how good this approximation is, the next figure shows the graphs of both the sine function and our approximation u given by 6.65 over the interval $[ - \pi , \pi ]$ Our approximation 6.65 is so accurate that the two graphs are almost identical our eyes may see only one graph! Here the red graph is placed almost exactly over the blue graph. If you are viewing this on an electronic device, enlarge the picture above by 400% near $\pi \ : \mathrm { o r } - \pi$ to see a small gap between the

[Source visual] LADR4e.pdf: Graphs on $[ - \pi , \pi ]$ of the sine function (red) and the Taylor polynomial (blue) from 6.66.
Context: To see how good this approximation is, the next picture shows the graphs of both the sine function and the Taylor polynomial $p$ over the interval $[ - \pi , \pi ]$ The Taylor polynomial of degree 5 is an excellent approximation to sin x for x near 0. But the picture above shows that for $| x | > 2 .$ , the Taylor polynomial is not so accurate, especially compared to 6.65. For example, taking $x = 3$ , our approximation 6.65 estimates sin 3 with an error of approximately 0.001, but the Taylor po

To see how good this approximation is, the next figure shows the graphs of both the sine function and our approximation u given by 6.65 over the interval $[ - \pi , \pi ]$

Graphs on $[ - \pi , \pi ]$ of the sine function (red) and its best fifth degree polynomial approximation u (blue) from 6.65.

Our approximation 6.65 is so accurate that the two graphs are almost identical our eyes may see only one graph! Here the red graph is placed almost exactly over the blue graph. If you are viewing this on an electronic device, enlarge the picture above by 400% near $\pi \ : \mathrm { o r } - \pi$ to see a small gap between the two graphs.

Another well-known approximation to the sine function by a polynomial of degree 5 is given by the Taylor polynomial $p$ defined by

$$
p ( x ) = x - { \frac { x ^ { 3 } } { 3 ! } } + { \frac { x ^ { 5 } } { 5 ! } } .\tag{6.66}
$$

To see how good this approximation is, the next picture shows the graphs of both the sine function and the Taylor polynomial $p$ over the interval $[ - \pi , \pi ]$

Graphs on $[ - \pi , \pi ]$ of the sine function (red) and the Taylor polynomial (blue) from 6.66.

The Taylor polynomial of degree 5 is an excellent approximation to sin x for x near 0. But the picture above shows that for $| x | > 2 .$ , the Taylor polynomial is not so accurate, especially compared to 6.65.

But the picture above shows that for $| x | > 2 .$ , the Taylor polynomial is not so accurate, especially compared to 6.65. For example, taking $x = 3$ , our approximation 6.65 estimates sin 3 with an error of approximately 0.001, but the Taylor polynomial 6.66 estimates sin 3 with an error of approximately 0.4. Thus at $x = 3$ , the error in the Taylor polynomial is hundreds of times larger than the error given by 6.65. Linear algebra has helped us discover an approximation to the sine function that improves upon what we learned in calculus!

---

## 第 234 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = w .
$$

Pseudoinverse

Suppose $T \in { \mathcal { L } } ( V , W )$ and $w \in W$ Consider the problem of finding $v \in V$ such that

$$
T v = w .
$$

For example, if $V = \mathbf { F } ^ { n }$ and ${ \cal W } = { \bf F } ^ { m } ;$ then the equation above could represent a system of m linear equations in n unknowns $v _ { 1 } , \ldots , v _ { n } .$ where $v = ( v _ { 1 } , \dots , v _ { n } )$

If T is invertible, then the unique solution to the equation above is $v = T ^ { - 1 } w$ However, if T is not invertible, then for some $w \in W$ there may not exist any solutions of the equation above, and for some $w \in W$ there may exist infinitely many solutions of the equation above.

If T is not invertible, then we can still try to do as well as possible with the equation above. For example, if the equation above has no solutions, then instead of solving the equation $T v - w = 0$ , we can try to find $v \in V$ such that $\| T v - w \|$ is as small as possible. As another example, if the equation above has infinitely many solutions $v \in V ,$ then among all those solutions we can try to find one such that ∥v|| is as small as possible.

The pseudoinverse will provide the tool to solve the equation above as well as possible, even when T is not invertible. We need the next result to define the pseudoinverse.

The pseudoinverse will provide the tool to solve the equation above as well as possible, even when T is not invertible. We need the next result to define the pseudoinverse.

In the next two proofs, we will use without further comment the result that if V is finite-dimensional and $T \in { \mathcal { L } } ( V , W )$ , then null T, $( \mathrm { n u l l } T ) ^ { \perp }$ , and range $T$ are all finite-dimensional.

---

## 第 235 页

Section 6C   Orthogonal Complements and Minimization Problems    221

  6.68   definition: pseudoinverse, 𝑇†

 Suppose that 𝑉is finite-dimensional and 𝑇∈ℒ(𝑉, 𝑊). The pseudoinverse
 𝑇† ∈ℒ(𝑊, 𝑉) of 𝑇is the linear map from 𝑊to 𝑉defined by

              𝑇†𝑤= (𝑇|(null 𝑇)⟂)−1𝑃range 𝑇𝑤
  for each 𝑤∈𝑊.

   Recall that 𝑃range 𝑇𝑤= 0 if 𝑤∈(range 𝑇)⟂and 𝑃range 𝑇𝑤= 𝑤if 𝑤∈range 𝑇.
Thus if 𝑤∈(range 𝑇)⟂, then 𝑇†𝑤= 0, and if 𝑤∈range 𝑇, then 𝑇†𝑤is the
unique element of (null 𝑇)⟂such that 𝑇(𝑇†𝑤) = 𝑤.
   The pseudoinverse behaves much like an inverse, as we will see.

  6.69  algebraic properties of the pseudoinverse

 Suppose 𝑉is finite-dimensional and 𝑇∈ℒ(𝑉, 𝑊).
  (a)  If 𝑇is invertible, then 𝑇† = 𝑇−1.

(a)  If 𝑇is invertible, then 𝑇† = 𝑇−1.
  (b) 𝑇𝑇† = 𝑃range 𝑇= the orthogonal projection of 𝑊onto range 𝑇.
  (c) 𝑇†𝑇= 𝑃(null 𝑇)⟂= the orthogonal projection of 𝑉onto (null 𝑇)⟂.

Proof
(a) Suppose 𝑇is invertible. Then (null 𝑇)⟂= 𝑉and range 𝑇= 𝑊. Thus
      𝑇|(null 𝑇)⟂= 𝑇and 𝑃range 𝑇is the identity operator on 𝑊. Hence 𝑇† = 𝑇−1.
(b) Suppose 𝑤∈range 𝑇. Thus
            𝑇𝑇†𝑤= 𝑇(𝑇|(null 𝑇)⟂)−1𝑤= 𝑤= 𝑃range 𝑇𝑤.

     If 𝑤∈(range 𝑇)⟂, then 𝑇†𝑤= 0. Hence 𝑇𝑇†𝑤= 0 = 𝑃range 𝑇𝑤. Thus 𝑇𝑇†
    and 𝑃range 𝑇agree on range 𝑇and on (range 𝑇)⟂. Hence these two linear maps
    are equal (by 6.49).
(c) Suppose 𝑣∈(null 𝑇)⟂.

Hence these two linear maps
    are equal (by 6.49).
(c) Suppose 𝑣∈(null 𝑇)⟂. Because 𝑇𝑣∈range 𝑇, the definition of 𝑇† shows
     that
               𝑇†(𝑇𝑣) = (𝑇|(null 𝑇)⟂)−1(𝑇𝑣) = 𝑣= 𝑃(null 𝑇)⟂𝑣.
     If 𝑣∈null 𝑇, then 𝑇†𝑇𝑣= 0 = 𝑃(null 𝑇)⟂𝑣. Thus 𝑇†𝑇and 𝑃(null 𝑇)⟂agree on
    (null 𝑇)⟂and on null 𝑇. Hence these two linear maps are equal (by 6.49).

   Suppose that 𝑇∈ℒ(𝑉, 𝑊). If 𝑇is                                     The pseudoinverse is also called the
surjective, then 𝑇𝑇† is the identity opera-   Moore–Penrose inverse.
tor on 𝑊, as follows from (b) in the result
above. If 𝑇is injective, then 𝑇†𝑇is the identity operator on 𝑉, as follows from
(c) in the result above. For additional algebraic properties of the pseudoinverse,
see Exercises 19–23.

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 236 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v - w = ( T v - T T ^ { \dagger } w ) + ( T T ^ { \dagger } w - w ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = w .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = ( v - T ^ { \dagger } w ) + T ^ { \dagger } w .
$$

For $T \in { \mathcal { L } } ( V , W )$ and $w \in W .$ we now return to the problem of finding $v \in V$ that solves the equation

$$
T v = w .
$$

As we noted earlier, if $T$ is invertible, then $v = T ^ { - 1 } w$ is the unique solution, but if T is not invertible, then $T ^ { - 1 }$ is not defined. However, the pseudoinverse $T ^ { \dagger }$ is defined. Taking $v = T ^ { \dagger } w$ makes $T v$ as close to w as possible, as shown by (a) of the next result. Thus the pseudoinverse provides what is called a best $\mathscr { f } t$ to the equation above.

Among all vectors $v \in V$ that make $T v$ as close as possible to $w ,$ the vector $T ^ { \dagger } w$ has the smallest norm, as shown by combining (b) in the next result with the condition for equality in (a).





$$
T v - w = ( T v - T T ^ { \dagger } w ) + ( T T ^ { \dagger } w - w ) .
$$

The first term in parentheses above is in range $T .$ Because the operator $T T ^ { \dagger }$ is the orthogonal projection of W onto range $T \ [ \mathrm { b y 6 . 6 9 ( b ) } ]$ , the second term in parentheses above is in (range $T ) ^ { \perp } \left[ \sec 6 .

6 9 ( b ) } ]$ , the second term in parentheses above is in (range $T ) ^ { \perp } \left[ \sec 6 . 5 7 ( \mathrm { f } ) \right]$

Thus the Pythagorean theorem implies the desired inequality that the norm of the second term in parentheses above is less than or equal to $\| T v - w \|$ , with equality if and only if the first term in parentheses above equals 0. Hence we have equality if and only if $v - T ^ { \dag } w \in \mathrm { n u l l } T$ , which is equivalent to the statement that $v \in T ^ { \dag } w +$ null T, completing the proof of (a).

(b) Suppose $v \in T ^ { \dagger } w +$ null T. Hence $v - T ^ { \dagger } w \in \mathrm { n u l l } T .$ Now

$$
v = ( v - T ^ { \dagger } w ) + T ^ { \dagger } w .
$$

The definition of $T ^ { \dagger }$ implies that $T ^ { \dagger } w \in ( \mathrm { n u l l } T ) ^ { \perp } .$ Thus the Pythagorean theorem implies that $\lVert \boldsymbol { T } ^ { \dag } \boldsymbol { w } \rVert \leq \lVert \boldsymbol { v } \rVert$ , with equality if and only if $v = T ^ { \dagger } w$ ■

A formula for $T ^ { \dagger }$ will be given in the next chapter (see 7.78).

---

## 第 237 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( a , b , c , d ) = b ( - 1 , 1 , 0 , 0 ) + c ( - 1 , 0 , 1 , - 2 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ^ { \dagger } ( x , y , z ) = \frac { 1 } { 1 1 } ( 5 x - 2 y , 5 x - 2 y , x + 4 y , - 2 x + 3 y ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ^ { \dagger } ( x , y , z ) = ( T | _ { \mathrm { ( n u l l } \ : T ) ^ { \perp } } ) ^ { - 1 } P _ { \mathrm { r a n g e } T } ( x , y , z ) = ( T | _ { \mathrm { ( n u l l } \ : T ) ^ { \perp } } ) ^ { - 1 } ( x , y , 0 ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( a , b , c , d ) = ( a + b + c , 2 c + d , 0 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } \ : T = \{ ( a , b , c , d ) \in \mathbf { F } ^ { 4 } : a + b + c = 0 { \mathrm { ~ a n d ~ } } 2 c + d = 0 \} . 
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { a = \frac { 1 } { 1 1 } ( 5 x - 2 y ) , b = \frac { 1 } { 1 1 } ( 5 x - 2 y ) , c = \frac { 1 } { 1 1 } ( x + 4 y ) , d = \frac { 1 } { 1 1 } ( - 2 x + 3 y ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { a + b + c = x } \\
 { 2 c + d = y } \\
 { - a + b = 0 } \\
 { - a + c - 2 d = 0 , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
P _ { \mathrm { r a n g e } T } ( x , y , z ) = ( x , y , 0 )
$$

|6.71 example: pseudoinverse of a linear map from $\mathbf { F } ^ { 4 }$ to $\mathbf { F } ^ { 3 }$

Suppose $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } , \mathbf { F } ^ { 3 } )$ is defined by

$$
T ( a , b , c , d ) = ( a + b + c , 2 c + d , 0 ) .
$$

This linear map is neither injective nor surjective, but we can compute its pseudoinverse. To do this, first note that range $T = \{ ( x , y , 0 ) : x , y \in \mathbf { F } \}$ . Thus

$$
P _ { \mathrm { r a n g e } T } ( x , y , z ) = ( x , y , 0 )
$$

for each $( x , y , z ) \in \mathbf { F } ^ { 3 } .$ Also,

$$
\mathrm { n u l l } \ : T = \{ ( a , b , c , d ) \in \mathbf { F } ^ { 4 } : a + b + c = 0 { \mathrm { ~ a n d ~ } } 2 c + d = 0 \} .

$$

The list $( - 1 , 1 , 0 , 0 ) , ( - 1 , 0 , 1 , - 2 )$ of two vectors in null T spans null $T$ because if $( a , b , c , d ) \in \mathrm { n u l l } T$ then

$$
( a , b , c , d ) = b ( - 1 , 1 , 0 , 0 ) + c ( - 1 , 0 , 1 , - 2 ) .
$$

Because the list $( - 1 , 1 , 0 , 0 ) , ( - 1 , 0 , 1 , - 2 )$ is linearly independent, this list is a basis of null T.

Now suppose $( x , y , z ) \in \mathbf { F } ^ { 3 } .$ Then

$$
\begin{array} { r } { T ^ { \dagger } ( x , y , z ) = ( T | _ { \mathrm { ( n u l l } \ : T ) ^ { \perp } } ) ^ { - 1 } P _ { \mathrm { r a n g e } T } ( x , y , z ) = ( T | _ { \mathrm { ( n u l l } \ : T ) ^ { \perp } } ) ^ { - 1 } ( x , y , 0 ) . }

\end{array}
$$

The right side of the equation above is the vector $( a , b , c , d ) \ \in \ \mathbf { F } ^ { 4 }$ such that $T ( a , b , c , d ) = ( x , y , 0 )$ and $( a , b , c , d ) \in ( \mathrm { n u l l } T ) ^ { \perp }$ . In other words.

In other words. $a , b , c , d$ must satisfy the following equations:

$$
\begin{array} { r } { a + b + c = x } \\
 { 2 c + d = y } \\
 { - a + b = 0 } \\
 { - a + c - 2 d = 0 , } \end{array}
$$

where the first two equations are equivalent to the equation $T ( a , b , c , d ) = ( x , y , 0 )$ and the last two equations come from the condition for $( a , b , c , d )$ to be orthogonal to each of the basis vectors $( - 1 , 1 , 0 , 0 ) , ( - 1 , 0 , 1 , - 2 )$ in this basis of null $T .$ Thinking of x and y as constants and $a , b , c ,$ d as unknowns, we can solve the system above of four equations in four unknowns, getting

$$
\begin{array} { r } { a = \frac { 1 } { 1 1 } ( 5 x - 2 y ) , b = \frac { 1 } { 1 1 } ( 5 x - 2 y ) , c = \frac { 1 } { 1 1 } ( x + 4 y ) , d = \frac { 1 } { 1 1 } ( - 2 x + 3 y ) . }

\end{array}
$$

Hence 6.72 tells us that

$$
\begin{array} { r } { T ^ { \dagger } ( x , y , z ) = \frac { 1 } { 1 1 } ( 5 x - 2 y , 5 x - 2 y , x + 4 y , - 2 x + 3 y ) . } \end{array}
$$

The formula above for $T ^ { \dagger }$ shows that $T T ^ { \dagger } ( x , y , z ) = ( x , y , 0 )$ for all $( x , y , z ) \in \mathbf { F } ^ { 3 } ,$ which illustrates the equation $T T ^ { \dagger } = P _ { \mathrm { r a n g e } T }$ from 6.69(b).

---

## 第 238 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( u ) = \langle u , v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ v _ { 1 } , \ldots , v _ { m } \} ^ { \perp } = \bigl ( \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { m } ) \bigr ) ^ { \perp } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( u ) = \langle u , w \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \operatorname { s p a n } \big ( ( 1 , 2 , 3 , - 4 ) , ( - 5 , 4 , 3 , 2 ) \big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \dots + { \big | } \langle v , e _ { n } \rangle { \big | } ^ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T = T P _ { ( \mathrm { n u l l } T ) ^ { \perp } } = P _ { \mathrm { r a n g e } T } T .
$$

Exercises 6C

1 Suppose $v _ { 1 } , \ldots , v _ { m } \in V .$ Prove that

$$
\{ v _ { 1 } , \ldots , v _ { m } \} ^ { \perp } = \bigl ( \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { m } ) \bigr ) ^ { \perp } .
$$

2 Suppose U is a subspace of V with basis $u _ { 1 } , \ldots , u _ { m }$ and

$$
u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }
$$

is a basis of V. Prove that if the Gram-Schmidt procedure is applied to the basis of V above, producing a list $e _ { 1 } , \ldots , e _ { m } , f _ { 1 } , \ldots , f _ { n }$ , then $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal basis of U and $f _ { 1 } , \ldots , f _ { n }$ is an orthonormal basis of $U ^ { \perp }$

3 Suppose U is the subspace of $\mathbf { R } ^ { 4 }$ defined by

$$
U = \operatorname { s p a n } \big ( ( 1 , 2 , 3 , - 4 ) , ( - 5 , 4 , 3 , 2 ) \big ) .

$$

Find an orthonormal basis of U and an orthonormal basis of $U ^ { \perp }$

Suppose $e _ { 1 } , \ldots , e _ { n }$ is a list of vectors in V with $\| e _ { k } \| = 1$ for each $k = 1 , \dots , n$ and

$$
\| v \| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \dots + { \big | } \langle v , e _ { n } \rangle { \big | } ^ { 2 }
$$

for all $v \in V .$ Prove that $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V.

This exercise provides a converse to 6.30(b)

5 Suppose that V is finite-dimensional and U is a subspace of V. Show that $P _ { U ^ { \bot } } = I - P _ { U }$ , where I is the identity operator on V.

6 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V , W )$ . Show that

$$
T = T P _ { ( \mathrm { n u l l } T ) ^ { \perp } } = P _ { \mathrm { r a n g e } T } T .

Show that

$$
T = T P _ { ( \mathrm { n u l l } T ) ^ { \perp } } = P _ { \mathrm { r a n g e } T } T .
$$

7 Suppose that X and Y are finite-dimensional subspaces of V. Prove that $P _ { X } P _ { Y } = 0$ if and only if $\langle x , y \rangle = 0$ for all $x \in X$ and all $y \in Y$

Suppose U is a finite-dimensional subspace of V and $v \in V .$ Define a linear functional $\varphi \colon U  \mathbf { F }$ by

$$
\varphi ( u ) = \langle u , v \rangle
$$

for all $u \in U$ . By the Riesz representation theorem (6.42) as applied to the inner product space U, there exists a unique vector $w \in U$ such that

$$
\varphi ( u ) = \langle u , w \rangle
$$

for all $u \in U$ . Show that $w = P _ { U } v .$

9 Suppose V is finite-dimensional. Suppose $P \in { \mathcal { L } } ( V )$ is such that $P ^ { 2 } = P$ and every vector in null P is orthogonal to every vector in range P. Prove that there exists a subspace U of V such that $P = P _ { U }$

8

4

---

## 第 239 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \operatorname { s p a n } \big ( ( 1 , 1 , 0 , 0 ) , ( 1 , 1 , 1 , 2 ) \big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi _ { v } ( u ) = \langle u , v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| P v \| \leq \| v \|
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \{ f \in C [ - 1 , 1 ] : f ( 0 ) = 0 \} .
$$

Section 6C Orthogonal Complements and Minimization Problems

Suppose V is finite-dimensional and $P \in { \mathcal { L } } ( V )$ is such that $P ^ { 2 } = P$ and

$$
\| P v \| \leq \| v \|
$$

for every $v \in V .$ Prove that there exists a subspace U of V such that $P = P _ { U }$

Suppose $T \in { \mathcal { L } } ( V )$ and U is a finite-dimensional subspace of V. Prove that

U is invariant under $T \iff P _ { U } T P _ { U } = T P _ { U }$

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and U is a subspace of V. Prove that

U and $U ^ { \perp }$ are both invariant under $T \iff P _ { U } T = T P _ { U }$

Suppose $\mathbf { F } = \mathbf { R }$ and V is finite-dimensional. For each $v \in V ,$ let $\varphi _ { v }$ denote the linear functional on V defined by

$$
\varphi _ { v } ( u ) = \langle u , v \rangle
$$

for all $u \in V .$

(a) Show that $v \mapsto \varphi _ { v }$ is an injective linear map from V to V'.

(b) Use (a) and a dimension-counting argument to show that $v \mapsto \varphi _ { v }$ is an isomorphism from V onto V'.

(b) Use (a) and a dimension-counting argument to show that $v \mapsto \varphi _ { v }$ is an isomorphism from V onto V'.

The purpose of this exercise is to give an alternative proof of the Riesz representation theorem (6.42 and 6.58) when $\mathbf { F } = \mathbf { R }$ . Thus you should not use the Riesz representation theorem as a tool in your solution.

Suppose that $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V. Explain why the dual basis (see 3.112) of $e _ { 1 } , \ldots , e _ { n }$ is $e _ { 1 } , \ldots , e _ { n }$ under the identification of $V ^ { \prime }$ with V provided by the Riesz representation theorem (6.58).

In $\mathbf { R } ^ { 4 }$ , let

$$
U = \operatorname { s p a n } \big ( ( 1 , 1 , 0 , 0 ) , ( 1 , 1 , 1 , 2 ) \big ) .
$$

Find $u \in U$ such that $\| u - ( 1 , 2 , 3 , 4 ) \|$ is as small as possible.

Suppose C[–1, 1] is the vector space of continuous real-valued functions on the interval [—1, 1] with inner product given by

$$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

for all $f , g \in C [ - 1 , 1 ]$ .

Let U be the subspace of $C [ - 1 , 1 ]$ defined by

$$
U = \{ f \in C [ - 1 , 1 ] : f ( 0 ) = 0 \} .
$$

(a) Show that $U ^ { \perp } = \{ 0 \}$

(b) Show that 6.49 and 6.52 do not hold without the finite-dimensional hypothesis.

11

10

12

13

14

15

16

---

## 第 240 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( a , b , c ) = ( a + b + c , 2 b + 3 c ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } T ^ { \dagger } = ( \mathrm { r a n g e } T ) ^ { \perp } \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { \dagger } = ( \mathrm { n u l l } T ) ^ { \perp } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T T ^ { \dagger } T = T \quad { \mathrm { a n d } } \quad T ^ { \dagger } T T ^ { \dagger } = T ^ { \dagger } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( T ^ { \dagger } \right) ^ { \dagger } = T .
$$

Find $p \in \mathcal { P } _ { 3 } ( \mathbf { R } )$ such that $p ( 0 ) = 0 , p ^ { \prime } ( 0 ) = 0$ , and $\int _ { 0 } ^ { 1 } \left| 2 + 3 x - p ( x ) \right| ^ { 2 }$ dx is as small as possible.

18 Find $p \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ that makes $\int _ { - \pi } ^ { \pi } { \left| \sin x - p ( x ) \right| } ^ { 2 }$ dx as small as possible.

The polynomial 6.65 is an excellent approximation to the answer to this exercise, but here you are asked to find the exact solution, which involves powers of π. A computer that can perform symbolic integration should help.

Suppose V is finite-dimensional and $P \in { \mathcal { L } } ( V )$ is an orthogonal projection of V onto some subspace of V. Prove that $P ^ { \dagger } = P .$

20 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V , W )$ . Show that

$$
\mathrm { n u l l } T ^ { \dagger } = ( \mathrm { r a n g e } T ) ^ { \perp } \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { \dagger } = ( \mathrm { n u l l } T ) ^ { \perp } .

$$

21 Suppose $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } , \mathbf { F } ^ { 2 } )$ is defined by

$$
T ( a , b , c ) = ( a + b + c , 2 b + 3 c ) .
$$

(a) For $( x , y ) \in \mathbf { F } ^ { 2 } ,$ find a formula for $T ^ { \dagger } ( x , y )$

(b) Verify that the equation $T T ^ { \dagger } = P _ { \mathrm { r a n g e } T }$ from 6.69(b) holds with the formula for $T ^ { \dagger }$ obtained in (a).

(c) Verify that the equation $T ^ { \dagger } T = P _ { ( \mathrm { n u l l } T ) ^ { \perp } }$ from 6.69(c) holds with the formula for $T ^ { \dagger }$ obtained in (a).

22 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V , W )$ . Prove that

$$
T T ^ { \dagger } T = T \quad { \mathrm { a n d } } \quad T ^ { \dagger } T T ^ { \dagger } = T ^ { \dagger } .
$$

Both formulas above clearly hold if T is invertible because in that case we can replace $T ^ { \dagger }$ with $T ^ { - 1 } .$

23 Suppose V and W are finite-dimensional and $T \in { \mathcal { L } } ( V , W )$ .

Prove that

$$
\left( T ^ { \dagger } \right) ^ { \dagger } = T .
$$

The equation above is analogous to the equation $\left( T ^ { - 1 } \right) ^ { - 1 } = T$ that holds if T is invertible.

---

## 第 241 页

[Source visual] LADR4e.pdf: Source figure
Context: • V and W are nonzero finite-dimensional inner product spaces over F. Market square in Lviv, a city that has had several names and has been in several   
countries because of changing international borders. From 1772 until 1918, the city was   
in Austria and was called Lemberg. Between World War I and World War II, the city was   
in Poland and was called Lwów. During this time, mathematicians in Lwów, particularly   
Stefan Banach (1892–1945) and his colleagues, developed the basic results of

[图像描述] part02_952c86916c9700d3a0d747f88c22e982b49f3de32be3b6d7acf3b9317480cb8c.jpg

照片：乌克兰利沃夫的市集广场（Market Square）——广场一侧是连排的多层历史建筑，立面为米黄、浅绿等色，红色坡屋顶带老虎窗，底层为拱廊商铺与遮阳篷；广场上有带雕像的立柱与喷泉座，地面铺石；右侧竖排小字为图片版权署名 Petro Melnyk, CC BY-SA。

Chapter 7 Operators on Inner Product Spaces

The deepest results related to inner product spaces deal with the subject to which we now turn—linear maps and operators on inner product spaces. As we will see, good theorems can be proved by exploiting properties of the adjoint.

The hugely important spectral theorem will provide a complete description of self-adjoint operators on real inner product spaces and of normal operators on complex inner product spaces. We will then use the spectral theorem to help understand positive operators and unitary operators, which will lead to unitary matrices and matrix factorizations. The spectral theorem will also lead to the popular singular value decomposition, which will lead to the polar decomposition.

The most important results in the rest of this book are valid only in finite dimensions. Thus from now on we assume that V and W are finite-dimensional.

standing assumptions for this chapter

• F denotes R or C.

• V and W are nonzero finite-dimensional inner product spaces over F.



Market square in Lviv, a city that has had several names and has been in several   
countries because of changing international borders. From 1772 until 1918, the city was   
in Austria and was called Lemberg. Between World War I and World War II, the city was   
in Poland and was called Lwów. During this time, mathematicians in Lwów, particularly   
Stefan Banach (1892–1945) and his colleagues, developed the basic results of modern   
functional analysis, using tools of analysis to study infnite-dimensional vector spaces. Since the end of World War II, Lviv has been in Ukraine, which was part of the Soviet Union until Ukraine became an independent country in 1991.

---

## 第 242 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v \mapsto \langle T v , w \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T v , w \rangle = \langle v , T ^ { * } w \rangle
$$

7A Self-Adjoint and Normal Operators

Adjoints



To see why the definition above makes sense, suppose $T \in { \mathcal { L } } ( V , W )$ . Fix $w \in W$ . Consider the linear functional

$$
v \mapsto \langle T v , w \rangle
$$

The word adjoint has another meaning in linear algebra. In case you encounter the second meaning elsewhere, be warned that the two meanings for adjoint are unrelated to each other.

on V that maps $v \in V$ to $\langle T v , w \rangle$ ; this

linear functional depends on T and w. By the Riesz representation theorem (6.42), there exists a unique vector in V such that this linear functional is given by taking the inner product with it. We call this unique vector $T ^ { * } w$ . In other words, $T ^ { * } w$ is the unique vector in V such that

$$
\langle T v , w \rangle = \langle v , T ^ { * } w \rangle
$$

for every $v \in V .$

In the equation above, the inner product on the left takes place in W and the inner product on the right takes place in V. However, we use the same notation $\langle \cdot , \cdot \rangle$ for both inner products.

---

## 第 243 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \langle T v , \lambda w \rangle = \overline { { \lambda } } \langle T v , w \rangle } \\
 & { \qquad = \overline { { \lambda } } \langle v , T ^ { * } w \rangle } \\
 & { \qquad = \langle v , \lambda T ^ { * } w \rangle . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \langle T v , w _ { 1 } + w _ { 2 } \rangle = \langle T v , w _ { 1 } \rangle + \langle T v , w _ { 2 } \rangle } \\
 & { \qquad = \langle v , T ^ { * } w _ { 1 } \rangle + \langle v , T ^ { * } w _ { 2 } \rangle } \\
 & { \qquad = \langle v , T ^ { * } w _ { 1 } + T ^ { * } w _ { 2 } \rangle . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } ( \lambda w ) = \lambda T ^ { * } w .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l r } & { } & { \langle T v , w \rangle = \langle \langle v , u \rangle x , w \rangle } \\
 & { } & \\
 & { } & { \qquad = \langle v , u \rangle \langle x , w \rangle } \\
 & { } & { \qquad = \langle v , \langle w , x \rangle u \rangle . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } w = \langle w , x \rangle u .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = \langle v , u \rangle x
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } ( w _ { 1 } + w _ { 2 } ) = T ^ { * } w _ { 1 } + T ^ { * } w _ { 2 } .
$$

7.3 example: adjoint of a linear map with range of dimension at most 1

Fix $u \in V$ and $x \in W .$ Define $T \in { \mathcal { L } } ( V , W )$ by

$$
T v = \langle v , u \rangle x
$$

for each $v \in V .$ To compute $T ^ { * } { } .$ suppose $v \in V$ and $w \in W$ Then

$$
\begin{array} { r l r } & { } & { \langle T v , w \rangle = \langle \langle v , u \rangle x , w \rangle } \\
 & { } & \\
 & { } & { \qquad = \langle v , u \rangle \langle x , w \rangle } \\
 & { } & { \qquad = \langle v , \langle w , x \rangle u \rangle . } \end{array}
$$

Thus

$$
T ^ { * } w = \langle w , x \rangle u .
$$

In the two examples above, $T ^ { * }$ turned out to be not just a function from W to V but a linear map from W to V. This behavior is true in general, as shown by the next result.

$$

In the two examples above, $T ^ { * }$ turned out to be not just a function from W to V but a linear map from W to V. This behavior is true in general, as shown by the next result.

The two examples above and the proof below use a common technique for computing $T ^ { * }$ : start with a formula for 〈Tv,w〉 then manipulate it to get just v in the frst slot; the entry in the second slot will then be $T ^ { * } w .$

7.4 adjoint of a linear map is a linear map

If $T \in { \mathcal { L } } ( V , W )$ , then $T ^ { * } \in { \mathcal { L } } ( W , V )$

Proof Suppose $T \in { \mathcal { L } } ( V , W )$ . If $v \in V$ and $w _ { 1 } , w _ { 2 } \in W _ { : }$ then

$$
\begin{array} { r l } & { \langle T v , w _ { 1 } + w _ { 2 } \rangle = \langle T v , w _ { 1 } \rangle + \langle T v , w _ { 2 } \rangle } \\
 & { \qquad = \langle v , T ^ { * } w _ { 1 } \rangle + \langle v , T ^ { * } w _ { 2 } \rangle } \\
 & { \qquad = \langle v , T ^ { * } w _ { 1 } + T ^ { * } w _ { 2 } \rangle . }

\end{array}
$$

The equation above shows that

$$
T ^ { * } ( w _ { 1 } + w _ { 2 } ) = T ^ { * } w _ { 1 } + T ^ { * } w _ { 2 } .
$$

If $v \in V , \lambda \in \mathbf { F } ,$ and $w \in W$ , then

$$
\begin{array} { r l } & { \langle T v , \lambda w \rangle = \overline { { \lambda } } \langle T v , w \rangle } \\
 & { \qquad = \overline { { \lambda } } \langle v , T ^ { * } w \rangle } \\
 & { \qquad = \langle v , \lambda T ^ { * } w \rangle . } \end{array}
$$

The equation above shows that

$$
T ^ { * } ( \lambda w ) = \lambda T ^ { * } w .
$$

Thus $T ^ { * }$ is a linear map, as desired.

---

## 第 244 页

230    Chapter 7   Operators on Inner Product Spaces

  7.5  properties of the adjoint

 Suppose 𝑇∈ℒ(𝑉, 𝑊). Then
  (a) (𝑆+ 𝑇)∗= 𝑆∗+ 𝑇∗for all 𝑆∈ℒ(𝑉, 𝑊);
  (b) (𝜆𝑇)∗= 𝜆𝑇∗for all 𝜆∈𝐅;
  (c) (𝑇∗)∗= 𝑇;
  (d) (𝑆𝑇)∗= 𝑇∗𝑆∗for all 𝑆∈ℒ(𝑊, 𝑈) (here 𝑈is a finite-dimensional inner
     product space over 𝐅);
  (e) 𝐼∗= 𝐼, where 𝐼is the identity operator on 𝑉;
  (f)  if 𝑇is invertible, then 𝑇∗is invertible and (𝑇∗)−1 = (𝑇−1)∗.

Proof  Suppose 𝑣∈𝑉and 𝑤∈𝑊.

Proof  Suppose 𝑣∈𝑉and 𝑤∈𝑊.
(a)  If 𝑆∈ℒ(𝑉, 𝑊), then

                 ⟨(𝑆+ 𝑇)𝑣, 𝑤⟩= ⟨𝑆𝑣, 𝑤⟩+ ⟨𝑇𝑣, 𝑤⟩
                     = ⟨𝑣, 𝑆∗𝑤⟩+ ⟨𝑣, 𝑇∗𝑤⟩
                     = ⟨𝑣, 𝑆∗𝑤+ 𝑇∗𝑤⟩.
   Thus (𝑆+ 𝑇)∗𝑤= 𝑆∗𝑤+ 𝑇∗𝑤, as desired.
(b)  If 𝜆∈𝐅, then
               ⟨(𝜆𝑇)𝑣, 𝑤⟩= 𝜆⟨𝑇𝑣, 𝑤⟩= 𝜆⟨𝑣, 𝑇∗𝑤⟩= ⟨𝑣, 𝜆𝑇∗𝑤⟩.
   Thus (𝜆𝑇)∗𝑤= 𝜆𝑇∗𝑤, as desired.
(c) We have
                 ⟨𝑇∗𝑤, 𝑣⟩= ⟨𝑣, 𝑇∗𝑤⟩= ⟨𝑇𝑣, 𝑤⟩= ⟨𝑤, 𝑇𝑣⟩.
   Thus (𝑇∗)∗𝑣= 𝑇𝑣, as desired.

Thus (𝑇∗)∗𝑣= 𝑇𝑣, as desired.
(d) Suppose 𝑆∈ℒ(𝑊, 𝑈) and 𝑢∈𝑈. Then
              ⟨(𝑆𝑇)𝑣, 𝑢⟩= ⟨𝑆(𝑇𝑣), 𝑢⟩= ⟨𝑇𝑣, 𝑆∗𝑢⟩= ⟨𝑣, 𝑇∗(𝑆∗𝑢)⟩.
   Thus (𝑆𝑇)∗𝑢= 𝑇∗(𝑆∗𝑢), as desired.
(e) Suppose 𝑢∈𝑉. Then
                                    ⟨𝐼𝑢, 𝑣⟩= ⟨𝑢, 𝑣⟩.
   Thus 𝐼∗𝑣= 𝑣, as desired.
(f)  Suppose 𝑇is invertible. Take adjoints of both sides of the equation 𝑇−1𝑇= 𝐼,
    then use (d) and (e) to show that 𝑇∗(𝑇−1)∗= 𝐼. Similarly, the equation
   𝑇𝑇−1 = 𝐼implies (𝑇−1)∗𝑇∗=  𝐼. Thus (𝑇−1)∗is the inverse of 𝑇∗, as
    desired.

If 𝐅= 𝐑, then the map 𝑇↦𝑇∗is a linear map from ℒ(𝑉, 𝑊) to ℒ(𝑊, 𝑉),
as follows from (a) and (b) of the result above. However, if 𝐅= 𝐂, then this map
is not linear because of the complex conjugate that appears in (b).

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 245 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 2 } } & { { 6 } } \\
 { { 3 - 4 i } } & { { 5 } } \\
 { { 7 } } & { { - 8 i } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { w \in \mathrm { n u l l } \ : T ^ { * } \iff T ^ { * } w = 0 } \\
 & { \iff \langle v , T ^ { * } w \rangle = 0 \ : \mathrm { f o r ~ a l l } \ : v \in V } \\
 & { \iff \langle T v , w \rangle = 0 \ : \mathrm { f o r ~ a l l } \ : v \in V } \\
 & { \iff w \in ( \mathrm { r a n g e } \ : T ) ^ { \perp } . } \end{array}
$$

The next result shows the relationship between the null space and the range of a linear map and its adjoint.



Proof We begin by proving (a). Let $w \in W .$ Then

$$
\begin{array} { r l } & { w \in \mathrm { n u l l } \ : T ^ { * } \iff T ^ { * } w = 0 } \\
 & { \iff \langle v , T ^ { * } w \rangle = 0 \ : \mathrm { f o r ~ a l l } \ : v \in V } \\
 & { \iff \langle T v , w \rangle = 0 \ : \mathrm { f o r ~ a l l } \ : v \in V } \\
 & { \iff w \in ( \mathrm { r a n g e } \ : T ) ^ { \perp } . } \end{array}
$$

Thus null $T ^ { * } = ( \mathrm { r a n g e } T ) ^ { \perp }$ , proving (a).

If we take the orthogonal complement of both sides of (a), we get (d), where we have used 6.52. Replacing T with $T ^ { * }$ in (a) gives (c), where we have used 7.5(c). Finally, replacing T with $T ^ { * }$ in (d) gives (b). ■

As we will soon see, the next definition is intimately connected to the matrix of the adjoint of a linear map.

7.8 example: conjugate transpose of a 2-by-3 matrix

The conjugate transpose of the 2-by-3 matrix $\left( \begin{array} { c c c } { { 2 } } & { { 3 + 4 i } } & { { 7 } } \\
 { { 6 } } & { { 5 } } & { { 8 i } } \end{array} \right)$ is the 3-by-2 matrix

$$
\left( \begin{array} { c c } { { 2 } } & { { 6 } } \\
 { { 3 - 4 i } } & { { 5 } } \\
 { { 7 } } & { { - 8 i } } \end{array} \right) .
$$

If a matrix A has only real entries, then $A ^ { * } = A ^ { \mathfrak { t } } ,$ where At denotes the transpose of A (the matrix obtained by interchanging the rows and the columns).

---

## 第 246 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathcal { M } } ( T )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T e _ { k } = \langle T e _ { k } , f _ { 1 } \rangle f _ { 1 } + \cdots + \langle T e _ { k } , f _ { m } \rangle f _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ^ { * } )
$$

The next result shows how to compute the matrix of $T ^ { * }$ from the matrix of $T .$ Caution: With respect to nonorthonormal bases, the matrix of $T ^ { * }$ does not necessarily equal the conjugate transpose of the matrix of $T .$

The adjoint of a linear map does not depend on a choice of basis. Thus we frequently emphasize adjoints of linear maps instead of transposes $o r$ conjugate transposes of matrices.



$$
{ \mathcal { M } } ( T )
$$

$$
\mathcal { M } ( T ^ { * } )
$$

expressions $\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) , ( f _ { 1 } , \dots , f _ { m } ) )$ and $\mathcal { M } \big ( T ^ { * } , ( f _ { 1 } , \dots , f _ { m } ) , ( e _ { 1 } , \dots , e _ { n } ) \big )$ Recall that we obtain the $k ^ { \mathrm { { t h } } }$ column of ${ \mathcal { M } } ( T )$ by writing $T e _ { k }$ as a linear combination of the $f _ { j } ^ { \ast } \mathrm { s } ;$ the scalars used in this linear combination then become the $k ^ { \mathrm { { t h } } }$ column of ${ \mathcal { M } } ( T )$ .

Because $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal basis of $W ,$ we know how to write $T e _ { k }$ as a linear combination of the $f _ { j } ^ { \ast } \mathrm { s }$ [see 6.30(a)]:

$$
T e _ { k } = \langle T e _ { k } , f _ { 1 } \rangle f _ { 1 } + \cdots + \langle T e _ { k } , f _ { m } \rangle f _ { m } .
$$

Thus

the entry in row $j ,$ column $k ,$ of M(T) is $\langle T e _ { k } , f _ { j } \rangle$

In the statement above, replace T with $T ^ { * }$ and interchange $e _ { 1 } , \ldots , e _ { n }$ and $f _ { 1 } , \ldots , f _ { m }$ . This shows that the entry in row $j ,$ column $k ,$ of $\mathcal { M } ( T ^ { * } )$ is $\langle T ^ { * } f _ { k } , e _ { j } \rangle$ which equals $\langle f _ { k } , T e _ { j } \rangle$ , which equals $\overline { { \langle T e _ { j } , f _ { k } \rangle } }$ , which equals the complex conjugate of the entry in row $k ,$ column $j ,$ of ${ \mathcal { M } } ( T )$ .

Thus $\mathcal { M } ( T ^ { * } ) = \big ( \mathcal { M } ( T ) \big ) ^ { * } .$

The Riesz representation theorem as stated in 6.58 provides an identification of V with its dual space $V ^ { \prime }$ defined in 3.110. Under this identification, the orthogonal complement $U ^ { \perp }$ of a subset $U \subseteq V$ corresponds to the annihilator $U ^ { 0 }$ of U. If U is a subspace of $V ,$ then the formulas for the dimensions of $U ^ { \perp }$ and $U ^ { 0 }$ become identical under this identification—see 3.125 and 6.51.

Suppose $T \colon V \to W$ is a linear map. Under the identification of V with $V ^ { \prime }$ and the identification of W with $W ^ { \prime } ,$ the adjoint map $T ^ { * } \colon W \to V$ corresponds to the dual map $T ^ { \prime } \colon W ^ { \prime } \to V ^ { \prime }$ defined in 3.118, as Exercise 32 asks you to verify Under this identification, the formulas for

Because orthogonal complements and adjoints are easier to deal with than annihilators and dual maps, there is no need to work with annihilators and dual maps in the context of inner product spaces.

null $T ^ { * }$ and range $T ^ { * } \ [ 7 . 6 ( \mathrm { a } )$ and (b)] then become identical to the formulas for null $T ^ { \prime }$ and range $T ^ { \prime } \ [ 3 .

6 ( \mathrm { a } )$ and (b)] then become identical to the formulas for null $T ^ { \prime }$ and range $T ^ { \prime } \ [ 3 . 1 2 8 ( \mathrm { a } )$ and 3.130(b)]. Furthermore, the theorem about the matrix of $T ^ { * } \left( 7 . 9 \right)$ is analogous to the theorem about the matrix of $T ^ { \prime } \left( 3 . 1 3 2 \right)$ •

---

## 第 247 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { l l } { 2 } & { c } \\
 { 3 } & { 7 } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ^ { * } ) = \left( \begin{array} { l l } { 2 } & { 3 } \\
 { \bar { c } } & { 7 } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda \| v \| ^ { 2 } = \langle \lambda v , v \rangle = \langle T v , v \rangle = \langle v , T v \rangle = \langle v , \lambda v \rangle = { \overline { { \lambda } } } \| v \| ^ { 2 } .
$$

Self-Adjoint Operators

Now we switch our attention to operators on inner product spaces. Instead of considering linear maps from V to W, we will focus on linear maps from $V$ to $V !$ recall that such linear maps are called operators.



If $T \in { \mathcal { L } } ( V )$ and $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of $V ,$ then $T$ is self-adjoint if and only if $\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) ) = \mathcal { M } \big ( T , ( e _ { 1 } , \dots , e _ { n } ) \big ) ^ { * } .$ , as follows from 7.9.

$$
\mathcal { M } ( T ) = \left( \begin{array} { l l } { 2 } & { c } \\
 { 3 } & { 7 } \end{array} \right) .
$$

The matrix of $T ^ { * }$ (with respect to the standard basis) is

$$
\mathcal { M } ( T ^ { * } ) = \left( \begin{array} { l l } { 2 } & { 3 } \\
 { \bar { c } } & { 7 } \end{array} \right) .
$$

Thus $\mathcal { M } ( T ) = \mathcal { M } \big ( T ^ { * } \big )$ if and only if $c = 3$ . Hence the operator $T$ is self-adjoint if and only if $c = 3 .$

A good analogy to keep in mind is that the adjoint on ${ \mathcal { L } } ( V )$ plays a role similar to that of the complex conjugate on C. A complex number z is real if and only if $z = { \overline { { z } } } ;$ thus a self-adjoint operator $( T = T ^ { * } )$ is analogous to a real number.

Proof Suppose T is a self-adjoint operator on V. Let λ be an eigenvalue of T, and let $v$ be a nonzero vector in V such that $T v = \lambda v$ . Then

$$
\lambda \| v \| ^ { 2 } = \langle \lambda v , v \rangle = \langle T v , v \rangle = \langle v , T v \rangle = \langle v , \lambda v \rangle = { \overline { { \lambda } } } \| v \| ^ { 2 } .
$$

Thus $\lambda = { \overline { { \lambda } } }$ , which means that λ is real, as desired.

---

## 第 248 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { \displaystyle { \langle T u , w \rangle = \frac { \langle T ( u + w ) , u + w \rangle - \langle T ( u - w ) , u - w \rangle } { 4 } } } \\
 { \displaystyle { + \frac { \langle T ( u + i w ) , u + i w \rangle - \langle T ( u - i w ) , u - i w \rangle } { 4 } i , } } \end{array}
$$

The next result is false for real inner product spaces. As an example, consider the operator $T \in \mathcal { L } ( \mathbf { R } ^ { 2 } )$ that is a counterclockwise rotation of $9 0 ^ { \circ }$ around the origin; thus $T ( x , y ) = ( - y , x )$ . Notice that $T v$ is orthogonal to v for every $ { \boldsymbol { v } } \in  { \mathbb { R } } ^ { 2 } ,$ even though $T \neq 0$

Proof If $u , w \in V ,$ then

$$
\begin{array} { c } { \displaystyle { \langle T u , w \rangle = \frac { \langle T ( u + w ) , u + w \rangle - \langle T ( u - w ) , u - w \rangle } { 4 } } } \\
 { \displaystyle { + \frac { \langle T ( u + i w ) , u + i w \rangle - \langle T ( u - i w ) , u - i w \rangle } { 4 } i , } } \end{array}
$$

as can be verified by computing the right side. Note that each term on the right side is of the form $\langle T v , v \rangle$ for appropriate $v \in V .$

Now suppose $\langle T v , v \rangle = 0$ for every $v \in V .$ Then the equation above implies that $\langle T u , w \rangle = 0$ for all u, $w \in V ,$ which then implies that $T u = 0$ for every $u \in V$ (take $w = T u )$ . Hence $T = 0 ,$ , as desired. ■

The next result is false for real inner product spaces, as shown by considering any operator on a real inner product space that is not self-adjoint.

The next result provides another good example of how self-adjoint operators behave like real numbers.

---

## 第 249 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T w , u \rangle = \langle w , T u \rangle = \langle T u , w \rangle ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T u , w \rangle = \frac { \left. T ( u + w ) , u + w \right. - \left. T ( u - w ) , u - w \right. } { 4 } ,\tag{7.17}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) .
$$

On a real inner product space V, a nonzero operator T might satisfy $\langle T v , v \rangle = 0$ for all $v \in V .$ However, the next result shows that this cannot happen for a selfadjoint operator.



Proof We have already proved this (without the hypothesis that T is self-adjoint) when V is a complex inner product space (see 7.13). Thus we can assume that V is a real inner product space. If $u , w \in V ,$ then

$$
\langle T u , w \rangle = \frac { \left. T ( u + w ) , u + w \right. - \left. T ( u - w ) , u - w \right. } { 4 } ,\tag{7.17}
$$

as can be proved by computing the right side using the equation

$$
\langle T w , u \rangle = \langle w , T u \rangle = \langle T u , w \rangle ,
$$

where the first equality holds because $T$ is self-adjoint and the second equality holds because we are working in a real inner product space.

Now suppose $\langle T v , v \rangle = 0$ for every $v \in V .$ Because each term on the right side of 7.17 is of the form $\langle T v , v \rangle$ for appropriate v, this implies that $\langle T u , w \rangle = 0$ for all $u , w \in V .$ This implies that $T u = 0$ for every $u \in V$ (take $w = T u )$ . Hence $T = 0$ , as desired. ■

Normal Operators

Every self-adjoint operator is normal, because if T is self-adjoint then $T ^ { * } = T$ and hence $T$ commutes with $T ^ { * }$



Let T be the operator on $\mathbf { F } ^ { 2 }$ whose matrix (with respect to the standard basis) is

$$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) .
$$

Thus $T ( w , z ) = ( 2 w - 3 z , 3 w + 2 z )$

---

## 第 250 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( { \begin{array} { c c } { 2 } & { 3 } \\
 { - 3 } & { 2 } \end{array} } \right) \left( { \begin{array} { c c } { 2 } & { - 3 } \\
 { 3 } & { 2 } \end{array} } \right) , { \mathrm { ~ w h i c h ~ e q u a l s ~ } } \left( { \begin{array} { c c } { 1 3 } & { 0 } \\
 { 0 } & { 1 3 } \end{array} } \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) \left( \begin{array} { c c } { { 2 } } & { { 3 } } \\
 { { - 3 } } & { { 2 } } \end{array} \right) , \mathrm { w h i c h ~ e q u a l s ~ } \left( \begin{array} { c c } { { 1 3 } } & { { 0 } } \\
 { { 0 } } & { { 1 3 } } \end{array} \right) .
$$

This operator T is not self-adjoint because the entry in row 2, column 1 (which equals 3) does not equal the complex conjugate of the entry in row 1, column 2 (which equals $^ { - 3 ) }$

The matrix of $T T ^ { * }$ equals

$$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) \left( \begin{array} { c c } { { 2 } } & { { 3 } } \\
 { { - 3 } } & { { 2 } } \end{array} \right) , \mathrm { w h i c h ~ e q u a l s ~ } \left( \begin{array} { c c } { { 1 3 } } & { { 0 } } \\
 { { 0 } } & { { 1 3 } } \end{array} \right) .

$$

Similarly, the matrix of $T ^ { * } T$ equals

$$
\left( { \begin{array} { c c } { 2 } & { 3 } \\
 { - 3 } & { 2 } \end{array} } \right) \left( { \begin{array} { c c } { 2 } & { - 3 } \\
 { 3 } & { 2 } \end{array} } \right) , { \mathrm { ~ w h i c h ~ e q u a l s ~ } } \left( { \begin{array} { c c } { 1 3 } & { 0 } \\
 { 0 } & { 1 3 } \end{array} } \right) .
$$

Because $T T ^ { * }$ and $T ^ { * } T$ have the same matrix, we see that $T T ^ { * } = T ^ { * } T$ Thus T is normal.

In the next section we will see why normal operators are worthy of special attention. The next result provides a useful characterization of normal operators.



where we used 7.16 to establish the second equivalence (note that the operator $T ^ { * } T - T T ^ { * }$ is self-adjoint). ■

The next result presents several consequences of the result above. Compare (e) of the next result to Exercise 3. That exercise states that the eigenvalues of the adjoint of each operator are equal (as a set) to the complex conjugates of the eigenvalues of the operator. The exercise says nothing about eigenvectors, because an operator and its adjoint may have different eigenvectors. However, (e) of the next result implies that a normal operator and its adjoint have the same eigenvectors.

---

## 第 251 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| ( T - \lambda I ) v \| = \| ( T - \lambda I ) ^ { * } v \| = \| \big ( T ^ { * } - \overline { { \lambda } } I \big ) v \| .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v \in \mathrm { { n u l l } } T \iff \| T v \| = 0 \iff \| T ^ { * } v \| = 0 \iff v \in \mathrm { { n u l l } } T ^ { * } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { r a n g e } T = ( \mathrm { n u l l } T ^ { * } ) ^ { \perp } = ( \mathrm { n u l l } T ) ^ { \perp } = \mathrm { r a n g e } T ^ { * } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { { ( T - \lambda I ) ( T - \lambda I ) ^ { * } = ( T - \lambda I ) \bigl ( T ^ { * } - \overline { { { \lambda } } } I \bigr ) } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { {

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = ( { \bf n u l l } T ) \oplus ( { \bf n u l l } T ) ^ { \perp } = { \bf n u l l } T \oplus { \bf r a n g e } T ^ { * } = { \bf n u l l } T \oplus { \bf r a n g e } T ,
$$

Proof

(a) Suppose $v \in V .$ Then

$$
v \in \mathrm { { n u l l } } T \iff \| T v \| = 0 \iff \| T ^ { * } v \| = 0 \iff v \in \mathrm { { n u l l } } T ^ { * } ,
$$

where the middle equivalence above follows from 7.20. Thus null $T = \mathrm { n u l l } T ^ { * }$

(b) We have

$$
\mathrm { r a n g e } T = ( \mathrm { n u l l } T ^ { * } ) ^ { \perp } = ( \mathrm { n u l l } T ) ^ { \perp } = \mathrm { r a n g e } T ^ { * } ,
$$

where the first equality comes from 7.6(d), the second equality comes from (a) in this result, and the third equality comes from 7.6(b).

(c) We have

$$
V = ( { \bf n u l l } T ) \oplus ( { \bf n u l l } T ) ^ { \perp } = { \bf n u l l } T \oplus { \bf r a n g e } T ^ { * } = { \bf n u l l } T \oplus { \bf r a n g e } T ,
$$

where the first equality comes from 6.49, the second equality comes from 7.6(b), and the third equality comes from (b) in this result.

(d) Suppose $\lambda \in \mathbf { F } .$ Then

$$
\begin{array} { l } { { ( T - \lambda I ) ( T - \lambda I ) ^ { * } =

(d) Suppose $\lambda \in \mathbf { F } .$ Then

$$
\begin{array} { l } { { ( T - \lambda I ) ( T - \lambda I ) ^ { * } = ( T - \lambda I ) \bigl ( T ^ { * } - \overline { { { \lambda } } } I \bigr ) } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \

{ \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { } \ { } \\
 { } \ { } \\
 { } \ { } \\
 { }  \\
 { { \ } } \\
 { { \ } } \\
 { } \\
 { { \ } } \\
 { } \ { } \\
 { } \ { } \\
 { } \ { } \  \\
 { } \\
 { \ { } } \\
 { \ } \ { } \  \end{array}
$$

Thus $T - \lambda I$ commutes with its adjoint. Hence $T - \lambda I$ is normal.

(e) Suppose $v \in V$ and $\lambda \in \mathbf { F } .$ Then (d) and 7.20 imply that

$$
\| ( T - \lambda I ) v \| = \| ( T - \lambda I ) ^ { * } v \| = \| \big ( T ^ { * } - \overline { { \lambda } } I \big ) v \| .

$$

Thus $\| ( T - \lambda I ) v \| = 0$ if and only if $\| ( T ^ { * } - { \overline { { \lambda } } } I ) v \| = 0 .$ Hence $T v = \lambda v$ if and only if $T ^ { * } v = \overline { { \lambda } } v$ ■

---

## 第 252 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = { \frac { T + T ^ { * } } { 2 } } \quad { \mathrm { a n d } } \quad B = { \frac { T - T ^ { * } } { 2 i } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } {  { ( \alpha - \beta ) \langle u , v \rangle = \langle \alpha u , v \rangle - \big \langle u , \overline { { \beta } } v \big \rangle } } \\
 & { } \\
 & { = \langle T u , v \rangle - \big \langle u , T ^ { * } v \big \rangle } \\
 & { = 0 . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A B - B A = { \frac { T ^ { * } T - T T ^ { * } } { 2 i } } .
$$

Because every self-adjoint operator is normal, the next result applies in particular to self-adjoint operators.



Proof Suppose $\alpha , \beta$ are distinct eigenvalues of $T ,$ with corresponding eigenvectors u, v. Thus $T u = \alpha u$ and $T v \ : = \ : \beta v$ .From 7.21(e) we have $T ^ { \ast } v = \overline { { \beta } } v .$ Thus

$$
\begin{array} { r l } {  { ( \alpha - \beta ) \langle u , v \rangle = \langle \alpha u , v \rangle - \big \langle u , \overline { { \beta } } v \big \rangle } } \\
 & { } \\
 & { = \langle T u , v \rangle - \big \langle u , T ^ { * } v \big \rangle } \\
 & { = 0 . } \end{array}
$$

Because $\alpha \neq \beta _ { : }$ , the equation above implies that $\langle u , v \rangle = 0$ . Thus u and v are orthogonal, as desired. ■

As stated here, the next result makes sense only when ${ \bf F } = { \bf C }$ However, see Exercise 12 for a version that makes sense when ${ \bf F } = { \bf C }$ and when F = R.

Suppose ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ .

Under the analogy between ${ \mathcal { L } } ( V )$ and C, with the adjoint on ${ \mathcal { L } } ( V )$ playing a similar role to that of the complex conjugate on C, the operators A and B as defined by 7.24 correspond to the real and imaginary parts of T. Thus the informal title of the result below should make sense.



Proof First suppose T is normal. Let

$$
A = { \frac { T + T ^ { * } } { 2 } } \quad { \mathrm { a n d } } \quad B = { \frac { T - T ^ { * } } { 2 i } } .
$$

Then A and B are self-adjoint and $T = A + i B$ . A quick computation shows that

$$
A B - B A = { \frac { T ^ { * } T - T T ^ { * } } { 2 i } } .
$$

Because T is normal, the right side of the equation above equals 0. Thus the operators A and B commute, as desired.

To prove the implication in the other direction, now suppose there exist commuting self-adjoint operators A and B such that $T = A + i B$ . Then $T ^ { * } = A - i B$ Adding the last two equations and then dividing by 2 produces the equation for A in 7.24. Subtracting the last two equations and then dividing by 2i produces the equation for B in 7.24. Now 7.24 implies 7.25. Because B and A commute, 7.25 implies that T is normal, as desired. ■

---

## 第 253 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , \ldots , z _ { n } ) = ( 0 , z _ { 1 } , \ldots , z _ { n - 1 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T = 0 \iff T ^ { * } = 0 \iff T ^ { * } T = 0 \iff T T ^ { * } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T e _ { 1 } \| ^ { 2 } + \dotsb + \| T e _ { n } \| ^ { 2 } = \| T ^ { * } f _ { 1 } \| ^ { 2 } + \dotsb + \| T ^ { * } f _ { m } \| ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T v , v \rangle = \left. T ^ { * } v , v \right.
$$

1 Suppose n is a positive integer. Define $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ by

$$
T ( z _ { 1 } , \ldots , z _ { n } ) = ( 0 , z _ { 1 } , \ldots , z _ { n - 1 } ) .
$$

Find a formula for $T ^ { * } ( z _ { 1 } , \ldots , z _ { n } )$

2 Suppose $T \in { \mathcal { L } } ( V , W )$ . Prove that

$$
T = 0 \iff T ^ { * } = 0 \iff T ^ { * } T = 0 \iff T T ^ { * } = 0 .
$$

3 Suppose $T \in { \mathcal { L } } ( V )$ and $\lambda \in \mathbf { F }$ . Prove that

λ is an eigenvalue of $T \iff { \overline { { \lambda } } }$ is an eigenvalue of $T ^ { * } .$

4 Suppose $T \in { \mathcal { L } } ( V )$ and U is a subspace of V. Prove that

U is invariant under $T \iff U ^ { \perp }$ is invariant under $T ^ { * }$

5 Suppose $T \in { \mathcal { L } } ( V , W )$ .

Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V and $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal basis of W. Prove that

$$
\| T e _ { 1 } \| ^ { 2 } + \dotsb + \| T e _ { n } \| ^ { 2 } = \| T ^ { * } f _ { 1 } \| ^ { 2 } + \dotsb + \| T ^ { * } f _ { m } \| ^ { 2 } .
$$

The numbers $\| T e _ { 1 } \| ^ { 2 } , \ldots , \| T e _ { n } \| ^ { 2 }$ in the equation above depend on the orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ , but the right side of the equation does not depend on $e _ { 1 } , \ldots , e _ { n }$ . Thus the equation above shows that the sum on the left side does not depend on which orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ is used.

6 Suppose $T \in { \mathcal { L } } ( V , W )$ . Prove that

(a) T is injective $ T ^ { * }$ is surjective;

(b) T is surjective $ T ^ { * }$ is injective.

Prove that

(a) T is injective $ T ^ { * }$ is surjective;

(b) T is surjective $ T ^ { * }$ is injective.

7 Prove that if $T \in { \mathcal { L } } ( V , W )$ , then

(a) dim null $T ^ { * } = \dim \mathrm { n u l l } T + \dim W - \dim V ;$

(b) dim range $T ^ { * } = \mathrm { d i m } \mathrm { r a n g e } T .$

8 Suppose A is an m-by-n matrix with entries in F. Use (b) in Exercise 7 to prove that the row rank of A equals the column rank of A.

This exercise asks for yet another alternative proof of a result that was previously proved in 3.57 and 3.133.

9 Prove that the product of two self-adjoint operators on V is self-adjoint if and only if the two operators commute.

10 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that T is self-adjoint if and only if

$$
\langle T v , v \rangle = \left. T ^ { * } v , v \right.
$$

for all $v \in V .$

---

## 第 254 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
B ^ { * } = - B .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( a x ^ { 2 } + b x + c ) = b x .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { l l l } { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) .
$$

11 Define an operator $S \colon \mathbf { F } ^ { 2 } \to \mathbf { F } ^ { 2 } \mathrm { b y } \ S ( w , z ) = ( - z , w ) .$

(a) Find a formula for $S ^ { * } .$

(b) Show that S is normal but not self-adjoint.

(c) Find all eigenvalues of S.

$I f \ { \bf F } = { \bf R } $ , then S is the operator on $\mathbf { R } ^ { 2 }$ of counterclockwise rotation by $9 0 ^ { \circ }$

An operator $B \in { \mathcal { L } } ( V )$ is called skew if

$$
B ^ { * } = - B .
$$

Suppose that $T \in { \mathcal { L } } ( V )$ . Prove that T is normal if and only if there exist commuting operators A and B such that A is self-adjoint, B is a skew operator, and $T = A + B$

13 Suppose $\mathbf { F } = \mathbf { R }$ . Define $\mathcal { A } \in \mathcal { L } ( \mathcal { L } ( V ) )$ by $\mathcal { A } T = T ^ { * }$ for all $T \in { \mathcal { L } } ( V )$

(a) Find all eigenvalues of A.

(b) Find the minimal polynomial of A.

Define an inner product on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ by $\begin{array} { r } { \langle p , q \rangle = \int _ { 0 } ^ { 1 } p q } \end{array}$ . Define an operator $T \in \mathcal { L } \big ( \mathcal { P } _ { 2 } ( \mathbf { R } ) \big )$ by

$$
T ( a x ^ { 2 } + b x + c ) = b x .
$$

(a) Show that with this inner product, the operator T is not self-adjoint.

(b) The matrix of T with respect to the basis $1 , x , x ^ { 2 }$ is

$$
\left( \begin{array} { l l l } { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) .
$$

This matrix equals its conjugate transpose, even though T is not selfadjoint. Explain why this is not a contradiction.

Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Prove that

(a) T is self-adjoint $\iff T ^ { - 1 }$ is self-adjoint;

(b) T is normal $\iff T ^ { - 1 }$ is normal.

Prove that

(a) T is self-adjoint $\iff T ^ { - 1 }$ is self-adjoint;

(b) T is normal $\iff T ^ { - 1 }$ is normal.

Suppose $\mathbf { F } = \mathbf { R }$

(a) Show that the set of self-adjoint operators on V is a subspace of ${ \mathcal { L } } ( V )$

(b) What is the dimension of the subspace of ${ \mathcal { L } } ( V )$ in (a) [in terms of dim $V ] \because$

Suppose ${ \bf F } = { \bf C }$ . Show that the set of self-adjoint operators on V is not a subspace of ${ \mathcal { L } } ( V )$

18 Suppose dim $V \geq 2$ . Show that the set of normal operators on V is not a subspace of ${ \mathcal { L } } ( V )$

12

14

16

15

17

---

## 第 255 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| = \| w \| = 2 , \quad T v = 3 v , \quad T w = 4 w .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 0 } + a _ { 1 } z + a _ { 2 } z ^ { 2 } + \cdots + a _ { m - 1 } z ^ { m - 1 } + z ^ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } T ^ { k } = \mathrm { n u l l } T \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { k } = \mathrm { r a n g e } T
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \overline { { a _ { 0 } } } } + { \overline { { a _ { 1 } } } } z + { \overline { { a _ { 2 } } } } z ^ { 2 } + \cdots + { \overline { { a _ { m - 1 } } } } z ^ { m - 1 } + z ^ { m } .
$$

Suppose $T \in { \mathcal { L } } ( V )$ and $\| T ^ { * } v \| \leq \| T v \|$ for every $v \in V .$ Prove that T is normal.

This exercise fails on infinite-dimensional inner product spaces, leading to what are called hyponormal operators, which have a well-developed theory.

Suppose $P \in { \mathcal { L } } ( V )$ is such that $P ^ { 2 } \ = \ P .$ Prove that the following are equivalent.

(a) P is self-adjoint.

(b) P is normal.

(c) There is a subspace U of V such that $P = P _ { U }$

Suppose $D \colon { \mathcal { P } } _ { 8 } ( \mathbf { R } ) \ \to \ { \mathcal { P } } _ { 8 } ( \mathbf { R } )$ is the differentiation operator defined by $\begin{array} { r } { D p \ = \ p ^ { \prime } . } \end{array}$ Prove that there does not exist an inner product on $\mathcal { P } _ { 8 } ( \mathbf { R } )$ that makes D a normal operator.

Give an example of an operator $T \in \mathcal { L } ( { \mathbf { R } } ^ { 3 } )$ such that T is normal but not self-adjoint.

Suppose T is a normal operator on V. Suppose also that v, $w \in V$ satisfy the equations

$$
\| v \| = \| w \| = 2 , \quad T v = 3 v , \quad T w = 4 w .

$$

Show that $\| T ( v + w ) \| = 1 0 .$

Suppose $T \in { \mathcal { L } } ( V )$ and

$$
a _ { 0 } + a _ { 1 } z + a _ { 2 } z ^ { 2 } + \cdots + a _ { m - 1 } z ^ { m - 1 } + z ^ { m }
$$

is the minimal polynomial of T. Prove that the minimal polynomial of $T ^ { * }$ is

$$
{ \overline { { a _ { 0 } } } } + { \overline { { a _ { 1 } } } } z + { \overline { { a _ { 2 } } } } z ^ { 2 } + \cdots + { \overline { { a _ { m - 1 } } } } z ^ { m - 1 } + z ^ { m } .
$$

This exercise shows that the minimal polynomial of $T ^ { * }$ equals the minimal polynomial of T if $\mathbf { F } = \mathbf { R }$

Suppose $T \in { \mathcal { L } } ( V )$ . Prove that T is diagonalizable if and only if $T ^ { * }$ is diagonalizable.

Fix $u , x \in V .$ Define $T \in { \mathcal { L } } ( V )$ by $T v = \langle v , u \rangle x$ for every $v \in V .$

(a) Prove that if V is a real vector space, then T is self-adjoint if and only if the list $u , x$ is linearly dependent.

(b) Prove that T is normal if and only if the list $u , x$ is linearly dependent.

Suppose $T \in { \mathcal { L } } ( V )$ is normal. Prove that

$$
\mathrm { n u l l } T ^ { k } = \mathrm { n u l l } T \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { k } = \mathrm { r a n g e } T
$$

for every positive integer k.

Suppose $T \in { \mathcal { L } } ( V )$ is normal. Prove that if $\lambda \in \mathbb { F } .$ , then the minimal polynomial of T is not a polynomial multiple of $( x - \lambda ) ^ { 2 } .$

19 20 21 22 23 24 25 26 27 28

---

## 第 256 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { \prime } ( \varphi _ { w } ) = \varphi _ { T ^ { * } w }
$$

Prove or give a counterexample: If $T \in { \mathcal { L } } ( V )$ and there is an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V such that $\| T e _ { k } \| = \| T ^ { * } e _ { k } \|$ for each $k = 1 , \dots , n ,$ then T is normal.

Suppose that $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ is normal and $T ( 1 , 1 , 1 ) ~ = ~ ( 2 , 2 , 2 )$ . Suppose $( z _ { 1 } , z _ { 2 } , z _ { 3 } ) \in$ null T. Prove that $z _ { 1 } + z _ { 2 } + z _ { 3 } = 0$

31 Fix a positive integer n. In the inner product space of continuous real-valued functions on $[ - \pi , \pi ]$ with inner product $\begin{array} { r } { \langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g } \end{array}$ , let

V = span(1, cos x, cos 2x, ... , cos nx, sin x, sin 2x, ... , sin nx).

(a) Define $D \in { \mathcal { L } } ( V )$ by $D f = f ^ { \prime } .$ Show that $D ^ { * } = - D$ . Conclude that D is normal but not self-adjoint.

Conclude that D is normal but not self-adjoint.

(b) Define $T \in { \mathcal { L } } ( V )$ by $T f = f ^ { \prime \prime } .$ Show that T is self-adjoint.

Suppose T : V → W is a linear map. Show that under the standard identification of V with V' (see 6.58) and the corresponding identification of W with W', the adjoint map $T ^ { * } \colon W \to V$ corresponds to the dual map $T ^ { \prime } \colon W ^ { \prime } \to V ^ { \prime }$ More precisely, show that

$$
T ^ { \prime } ( \varphi _ { w } ) = \varphi _ { T ^ { * } w }
$$

for all $w \in W .$ where $\varphi _ { w }$ and $\varphi _ { T ^ { * } w }$ are defined as in 6.58.

30

32

29

---

## 第 257 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
x ^ { 2 } + b x + c = \left( x + { \frac { b } { 2 } } \right) ^ { 2 } + \left( c - { \frac { b ^ { 2 } } { 4 } } \right) > 0 .
$$

7B Spectral Theorem

Recall that a diagonal matrix is a square matrix that is 0 everywhere except possibly on the diagonal. Recall that an operator on V is called diagonalizable if the operator has a diagonal matrix with respect to some basis of V. Recall also that this happens if and only if there is a basis of V consisting of eigenvectors of the operator (see 5.55).

The nicest operators on V are those for which there is an orthonormal basis of V with respect to which the operator has a diagonal matrix. These are precisely the operators $T \in { \mathcal { L } } ( V )$ such that there is an orthonormal basis of V consisting of eigenvectors of T. Our goal in this section is to prove the spectral theorem, which characterizes these operators as the self-adjoint operators when $\mathbf { F } = \mathbf { R }$ and as the normal operators when ${ \bf F } = { \bf C }$

The spectral theorem is probably the most useful tool in the study of operators on inner product spaces. Its extension to certain infinite-dimensional inner product spaces (see, for example, Section 10D of the author's book Measure, Integration & Real Analysis) plays a key role in functional analysis.

Because the conclusion of the spectral theorem depends on F, we will break the spectral theorem into two pieces, called the real spectral theorem and the complex spectral theorem.

Real Spectral Theorem

To prove the real spectral theorem, we will need two preliminary results. These preliminary results hold on both real and complex inner product spaces, but they are not needed for the proof of the complex spectral theorem.

You could guess that the next result is true and even discover its proof by thinking about quadratic polynomials with real coefficients.

You could guess that the next result is true and even discover its proof by thinking about quadratic polynomials with real coefficients. Specifically, suppose

This completing-the-square technique can be used to derive the quadratic formula.

$b , c \in \mathbf { R }$ and $b ^ { 2 } < 4 c$ . Let x be a real number. Then

$$
x ^ { 2 } + b x + c = \left( x + { \frac { b } { 2 } } \right) ^ { 2 } + \left( c - { \frac { b ^ { 2 } } { 4 } } \right) > 0 .
$$

In particular, $x ^ { 2 } + b x + c$ is an invertible real number (a convoluted way of saying that it is not 0). Replacing the real number x with a self-adjoint operator (recall the analogy between real numbers and self-adjoint operators) leads to the next result.

---

## 第 258 页

Proof Let v be a nonzero vector in V. Then



where the third line above holds by the Cauchy-Schwarz inequality (6.14). The last inequality implies that $( T ^ { 2 } + b T + c I ) v \neq 0$ Thus $T ^ { 2 } + b T + c I$ is injective, which implies that it is invertible (see 3.65). ■

The next result will be a key tool in our proof of the real spectral theorem.

---

## 第 259 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 1 4 } } & { { - 1 3 } } & { { 8 } } \\
 { { - 1 3 } } & { { 1 4 } } & { { 8 } } \\
 { { 8 } } & { { 8 } } & { { - 7 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 2 7 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 9 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { - 1 5 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { ( 1 , - 1 , 0 ) } { \sqrt { 2 } } } , { \frac { ( 1 , 1 , 1 ) } { \sqrt { 3 } } } , { \frac { ( 1 , 1 , - 2 ) } { \sqrt { 6 } } }
$$

The next result, which gives a complete description of the self-adjoint operators on a real inner product space, is one of the major theorems in linear algebra.



Proof First suppose (a) holds, so T is self-adjoint. Our results on minimal polynomials, specifically 6.37 and 7.27, imply that T has an upper-triangular matrix with respect to some orthonormal basis of V. With respect to this orthonormal basis, the matrix of $T ^ { * }$ is the transpose of the matrix of T. However, $T ^ { * } = T .$ Thus the transpose of the matrix of T equals the matrix of T. Because the matrix of T is upper-triangular, this means that all entries of the matrix above and below the diagonal are 0. Hence the matrix of T is a diagonal matrix with respect to the orthonormal basis. Thus (a) implies (b).

Conversely, now suppose (b) holds, so T has a diagonal matrix with respect to some orthonormal basis of V. That diagonal matrix equals its transpose. Thus with respect to that basis, the matrix of $T ^ { * }$ equals the matrix of T. Hence $T ^ { * } = T$ proving that (b) implies (a).

The equivalence of (b) and (c) follows from the definitions [or see the proof that (a) and (b) are equivalent in 5.55].

The equivalence of (b) and (c) follows from the definitions [or see the proof that (a) and (b) are equivalent in 5.55]. ■

| 7.30 example: an orthonormal basis of eigenvectors for an operator

Consider the operator T on $\mathbf { R } ^ { 3 }$ whose matrix (with respect to the standard basis) is

$$
\left( \begin{array} { c c c } { { 1 4 } } & { { - 1 3 } } & { { 8 } } \\
 { { - 1 3 } } & { { 1 4 } } & { { 8 } } \\
 { { 8 } } & { { 8 } } & { { - 7 } } \end{array} \right) .
$$

This matrix with real entries equals its transpose; thus T is self-adjoint.

$$

This matrix with real entries equals its transpose; thus T is self-adjoint. As you can verify,

$$
{ \frac { ( 1 , - 1 , 0 ) } { \sqrt { 2 } } } , { \frac { ( 1 , 1 , 1 ) } { \sqrt { 3 } } } , { \frac { ( 1 , 1 , - 2 ) } { \sqrt { 6 } } }
$$

is an orthonormal basis of $\mathbf { R } ^ { 3 }$ consisting of eigenvectors of T. With respect to this basis, the matrix of T is the diagonal matrix

$$
\left( \begin{array} { c c c } { { 2 7 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 9 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { - 1 5 } } \end{array} \right) .
$$

See Exercise 17 for a version of the real spectral theorem that applies simultaneously to more than one operator.

---

## 第 260 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) ) = \left( \begin{array} { c c c } { a _ { 1 , 1 } } & { \cdots } & { a _ { 1 , n } } \\
 & { \ddots } & { \vdots } \\
 { 0 } & & { a _ { n , n } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\| T ^ { * } e _ { 2 } \right\| ^ { 2 } = | a _ { 2 , 2 } | ^ { 2 } + | a _ { 2 , 3 } | ^ { 2 } + \cdots + | a _ { 2 , n } | ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { { \| T e _ { 1 } \| ^ { 2 } = | a _ { 1 , 1 } | ^ { 2 } , } } \\
 { { \| T ^ { * } e _ { 1 } \| ^ { 2 } = | a _ { 1 , 1 } | ^ { 2 } + | a _ { 1 , 2 } | ^ { 2 } + \cdots + | a _ { 1 , n } | ^ { 2 } . } } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T e _ { 2 } \| ^ { 2 } = | a _ { 2 , 2 } | ^ { 2 }
$$

Complex Spectral Theorem

The next result gives a complete description of the normal operators on a complex inner product space.



Proof First suppose (a) holds, so T is normal. By Schur's theorem (6.38), there is an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V with respect to which T has an uppertriangular matrix. Thus we can write

$$
\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) ) = \left( \begin{array} { c c c } { a _ { 1 , 1 } } & { \cdots } & { a _ { 1 , n } } \\
 & { \ddots } & { \vdots } \\
 { 0 } & & { a _ { n , n } } \end{array} \right) .
$$

We will show that this matrix is actually a diagonal matrix.

We see from the matrix above that

$$
\begin{array} { l } { { \| T e _ { 1 } \| ^ { 2 } = | a _ { 1 , 1 } | ^ { 2 } , } } \\
 { { \| T ^ { * } e _ { 1 } \| ^ { 2 } = | a _ { 1 , 1 } | ^ { 2 } + | a _ { 1 , 2 } | ^ { 2 } + \cdots + | a _ { 1 , n } | ^ { 2 } . }

} \end{array}
$$

Because $T$ is normal, $\| T e _ { 1 } \| = \| T ^ { * } e _ { 1 } \|$ (see 7.20). Thus the two equations above imply that all entries in the first row of the matrix in 7.32, except possibly the first entry $a _ { 1 , 1 }$ , equal 0.

Now 7.32 implies

$$
\| T e _ { 2 } \| ^ { 2 } = | a _ { 2 , 2 } | ^ { 2 }
$$

(because $a _ { 1 , 2 } = 0$ , as we showed in the paragraph above) and

$$
\left\| T ^ { * } e _ { 2 } \right\| ^ { 2 } = | a _ { 2 , 2 } | ^ { 2 } + | a _ { 2 , 3 } | ^ { 2 } + \cdots + | a _ { 2 , n } | ^ { 2 } .
$$

Because T is normal, $\| T e _ { 2 } \| = \| T ^ { * } e _ { 2 } \|$ . Thus the two equations above imply that all entries in the second row of the matrix in 7.32, except possibly the diagonal entry $a _ { 2 , 2 }$ , equal 0.

Continuing in this fashion, we see that all nondiagonal entries in the matrix 7.32 equal 0. Thus (b) holds, completing the proof that (a) implies (b).

Continuing in this fashion, we see that all nondiagonal entries in the matrix 7.32 equal 0. Thus (b) holds, completing the proof that (a) implies (b).

Now suppose (b) holds, so $T$ has a diagonal matrix with respect to some orthonormal basis of V. The matrix of $T ^ { * }$ (with respect to the same basis) is obtained by taking the conjugate transpose of the matrix of $T ;$ hence $T ^ { * }$ also has a diagonal matrix. Any two diagonal matrices commute; thus $T$ commutes with $T ^ { * }$ which means that $T$ is normal. In other words, (a) holds, completing the proof that (b) implies (a).

The equivalence of (b) and (c) follows from the definitions (also see 5.55).

---

## 第 261 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\textstyle { \frac { 1 } { \sqrt { 2 } } } ( i , 1 ) , { \frac { 1 } { \sqrt { 2 } } } ( - i , 1 )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 2 + 3 i } } & { { 0 } } \\
 { { 0 } } & { { 2 - 3 i } } \end{array} \right) .
$$

See Exercises 13 and 20 for alternative proofs that (a) implies (b) in the previous result.

Exercises 14 and 15 interpret the real spectral theorem and the complex spectral theorem by expressing the domain space as an orthogonal direct sum of eigenspaces.

See Exercise 16 for a version of the complex spectral theorem that applies simultaneously to more than one operator.

The main conclusion of the complex spectral theorem is that every normal operator on a complex finite-dimensional inner product space is diagonalizable by an orthonormal basis, as illustrated by the next example.

7.33 example: an orthonormal basis of eigenvectors for an operator

Consider the operator $T \in \mathcal { L } ( \mathbf { C } ^ { 2 } )$ defined by $T ( w , z ) = ( 2 w - 3 z , 3 w + 2 z )$ The matrix of T (with respect to the standard basis) is

$$
\left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 3 } } & { { 2 } } \end{array} \right) .
$$

As we saw in Example 7.19, T is a normal operator.

$$

As we saw in Example 7.19, T is a normal operator.

As you can verify,

$$
\textstyle { \frac { 1 } { \sqrt { 2 } } } ( i , 1 ) , { \frac { 1 } { \sqrt { 2 } } } ( - i , 1 )
$$

is an orthonormal basis of $\mathbf { C } ^ { 2 }$ consisting of eigenvectors of T, and with respect to this basis the matrix of T is the diagonal matrix

$$
\left( \begin{array} { c c } { { 2 + 3 i } } & { { 0 } } \\
 { { 0 } } & { { 2 - 3 i } } \end{array} \right) .
$$

Exercises 7B

1 Prove that a normal operator on a complex inner product space is self-adjoint if and only if all its eigenvalues are real.

This exercise strengthens the analogy (for normal operators) between selfadjoint operators and real numbers.

2 Suppose ${ \bf F } = { \bf C }$ Suppose $T \in { \mathcal { L } } ( V )$ is normal and has only one eigenvalue. Prove that T is a scalar multiple of the identity operator.

3 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ is normal.

Prove that T is a scalar multiple of the identity operator.

3 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ is normal. Prove that the set of eigenvalues of T is contained in {0, 1} if and only if there is a subspace U of V such that $T = P _ { U }$

4 Prove that a normal operator on a complex inner product space is skew (meaning it equals the negative of its adjoint) if and only if all its eigenvalues are purely imaginary (meaning that they have real part equal to 0).

---

## 第 262 页

5 Prove or give a counterexample: If $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is a diagonalizable operator, then T is normal (with respect to the usual inner product).

6 Suppose V is a complex inner product space and $T \in { \mathcal { L } } ( V )$ is a normal operator such that $T ^ { 9 } = T ^ { 8 } .$ Prove that $T$ is self-adjoint and $T ^ { 2 } = T $

7 Give an example of an operator T on a complex vector space such that $T ^ { 9 } = T ^ { 8 }$ but $T ^ { 2 } \neq T$

8 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that T is normal if and only if every eigenvector of T is also an eigenvector of $T ^ { * }$

9 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that T is normal if and only if there exists a polynomial $p \in { \mathcal { P } } ( \mathbf { C } )$ such that $T ^ { * } = p ( T )$

10 Suppose V is a complex inner product space.

Prove that every normal operator on V has a square root

An operator $S \in { \mathcal { L } } ( V )$ is called a square root of $T \in { \mathcal { L } } ( V ) ~ i f ~ S ^ { 2 } = T .$ We will discuss more about square roots of operators in Sections $7 C$ and 8C.

11 Prove that every self-adjoint operator on V has a cube root.

An operator $S \in { \mathcal { L } } ( V )$ is called a cube root of $T \in { \mathcal { L } } ( V ) ~ i f ~ S ^ { 3 } = T .$

12 Suppose V is a complex vector space and $T \in { \mathcal { L } } ( V )$ is normal. Prove that if S is an operator on V that commutes with T, then S commutes with $T ^ { * }$

The result in this exercise is called Fuglede's theorem.

13 Without using the complex spectral theorem, use the version of Schur's theorem that applies to two commuting operators (take $\mathcal { E } ~ = ~ \{ T , T ^ { * } \}$ in Exercise 20 in Section 6B) to give a different proof that if ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ is normal, then T has a diagonal matrix with respect to some orthonormal basis of V.

Suppose $\textbf { F } = \textbf { R }$ and $T \in { \mathcal { L } } ( V )$ .

Prove that T is self-adjoint if and only if all pairs of eigenvectors corresponding to distinct eigenvalues of T are orthogonal and $V = E ( \lambda _ { 1 } , T ) \oplus \cdots \oplus E ( \lambda _ { m } , T )$ , where $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct eigenvalues of T.

Suppose F = C and $T \in { \mathcal { L } } ( V )$ . Prove that T is normal if and only if all pairs of eigenvectors corresponding to distinct eigenvalues of $T$ are orthogonal and $V = E ( \lambda _ { 1 } , T ) \oplus \cdots \oplus E ( \lambda _ { m } , T )$ , where $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct eigenvalues of T.

Suppose ${ \bf F } = { \bf C }$ and ${ \mathcal { E } } \subseteq { \mathcal { L } } ( V )$ . Prove that there is an orthonormal basis of V with respect to which every element of E has a diagonal matrix if and only if S and T are commuting normal operators for all S, $T \in { \mathcal { E } }$

This exercise extends the complex spectral theorem to the context of a collection of commuting normal operators.

---

## 第 263 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { 2 } - 5 T + 6 I = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v - \lambda v \| < \epsilon .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { 2 } + b T + c I
$$

Suppose $\mathbf { F } = \mathbf { R }$ and ${ \mathcal { E } } \subseteq { \mathcal { L } } ( V )$ . Prove that there is an orthonormal basis of V with respect to which every element of $\mathcal { E }$ has a diagonal matrix if and only if S and T are commuting self-adjoint operators for all $S , T \in { \mathcal { E } }$

This exercise extends the real spectral theorem to the context of a collection of commuting self-adjoint operators.

Give an example of a real inner product space $V ,$ an operator $T \in { \mathcal { L } } ( V )$ and real numbers $b , c$ with $b ^ { 2 } < 4 c$ such that

$$
T ^ { 2 } + b T + c I
$$

is not invertible.

This exercise shows that the hypothesis that T is self-adjoint cannot be deleted in 7.26, even for real vector spaces.

Suppose $T \in { \mathcal { L } } ( V )$ is self-adjoint and U is a subspace of V that is invariant under T.

(a) Prove that $U ^ { \perp }$ is invariant under T

(b) Prove that $T | _ { U } \in { \mathcal { L } } ( U )$ is self-adjoint.

(c) Prove that $T | _ { U ^ { \perp } } \in \mathcal { L } ( U ^ { \perp } )$ is self-adjoint.

Suppose $T \in { \mathcal { L } } ( V )$ is normal and U is a subspace of V that is invariant under T.

Suppose $T \in { \mathcal { L } } ( V )$ is normal and U is a subspace of V that is invariant under T.

(a) Prove that $U ^ { \perp }$ is invariant under T

(b) Prove that U is invariant under $T ^ { * }$

(c) Prove that $( T | _ { U } ) ^ { * } = ( T ^ { * } ) | _ { U }$

(d) Prove that $T | _ { U } \in { \mathcal { L } } ( U )$ and $T | _ { U ^ { \perp } } \in \mathcal { L } ( U ^ { \perp } )$ are normal operators.

This exercise can be used to give yet another proof of the complex spectral theorem (use induction on dim V and the result that T has an eigenvector).

Suppose that T is a self-adjoint operator on a finite-dimensional inner product space and that 2 and 3 are the only eigenvalues of T. Prove that

$$
T ^ { 2 } - 5 T + 6 I = 0 .
$$

Give an example of an operator $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ such that 2 and 3 are the only eigenvalues of T and $T ^ { 2 } - 5 T + 6 I \neq 0$

Suppose $T \in { \mathcal { L } } ( V )$ is self-adjoint, $\lambda \in \mathbf { F }$ , and $\epsilon > 0$ .

Suppose there exists $v \in V$ such that $\| v \| = 1$ and

$$
\| T v - \lambda v \| < \epsilon .
$$

Prove that T has an eigenvalue $\lambda ^ { \prime }$ such that $| \lambda - \lambda ^ { \prime } | < \epsilon$

This exercise shows that for a self-adjoint operator, a number that is close to satisfying an equation that would make it an eigenvalue is close to an eigenvalue.

19

18

20

21

22

23

17

---

## 第 264 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { \dagger } e _ { k } = { \left\{ \begin{array} { l l } { { \frac { 1 } { \lambda _ { k } } } e _ { k } } & { { \mathrm { i f } } \lambda _ { k } \not = 0 , } \\
 { 0 } & { { \mathrm { i f } } \lambda _ { k } = 0 . } \end{array} \right. }
$$

Suppose U is a finite-dimensional vector space and $T \in { \mathcal { L } } ( U )$

(a) Suppose F = R. Prove that T is diagonalizable if and only if there is a basis of U such that the matrix of T with respect to this basis equals its transpose.

(b) Suppose $\mathbf { F } = \mathbf { C } $ Prove that T is diagonalizable if and only if there is a basis of U such that the matrix of T with respect to this basis commutes with its conjugate transpose.

This exercise adds another equivalence to the list of conditions equivalent to diagonalizability in 5.55.

Suppose that $T \in { \mathcal { L } } ( V )$ and there is an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V consisting of eigenvectors of T, with corresponding eigenvalues $\lambda _ { 1 } , \ldots , \lambda _ { n }$ Show that if $k \in \{ 1 , \ldots , n \}$ , then the pseudoinverse $\dot { T } ^ { \dagger }$ satisfies the equation

$$
T ^ { \dagger } e _ { k } = { \left\{ \begin{array} { l l } { { \frac { 1 } { \lambda _ { k } } } e _ { k } } & { { \mathrm { i f } } \lambda _ { k } \not = 0 , } \\
 { 0 } & { { \mathrm { i f } } \lambda _ { k } = 0 . } \end{array} \right. }
$$

24

25

---

## 第 265 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
R ^ { 2 } = T .
$$

7C Positive Operators



If V is a complex vector space, then the requirement that T be self-adjoint can be dropped from the definition above (by 7.14).



$$
R ^ { 2 } = T .
$$

If $T ~ \in ~ \mathcal { L } ( \mathbf { F } ^ { 3 } )$ is defined by $T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) ~ = ~ ( z _ { 3 } , 0 , 0 )$ , then the operator $R \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ defined by $R ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( z _ { 2 } , z _ { 3 } , 0 )$ is a square root of T because $R ^ { 2 } = T _ { \ast }$ as you can verify.

The characterizations of the positive operators in the next result correspond to characterizations of the nonnegative numbers among C. Specifically, a number $z \in \mathbf { C }$ is nonnegative if and only if it has a nonnegative square root, corresponding to condition (d). Also, z is nonnegative if and only if it has a real square root, corresponding to condition (e). Finally, z is nonnegative if and only



if there exists $w \in \mathbf { C }$ such that $z = \overline { { w } } w$ , corresponding to condition (f). See Exercise 20 for another condition that is equivalent to being a positive operator.

---

## 第 266 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 \leq \langle T v , v \rangle = \langle \lambda v , v \rangle = \lambda \langle v , v \rangle .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
R e _ { k } = \sqrt { \lambda _ { k } } e _ { k }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T v , v \rangle = \left. R ^ { * } R v , v \right. = \langle R v , R v \rangle \geq 0
$$

Proof We will prove that ${ \mathrm { ( a ) } } \Rightarrow { \mathrm { ( b ) } } \Rightarrow { \mathrm { ( c ) } } \Rightarrow { \mathrm { ( d ) } } \Rightarrow { \mathrm { ( e ) } } \Rightarrow { \mathrm { ( f ) } } \Rightarrow { \mathrm { ( a ) } } .$

First suppose (a) holds, so that T is positive, which implies that T is self-adjoint (by definition of positive operator). To prove the other condition in (b), suppose λ is an eigenvalue of T. Let v be an eigenvector of T corresponding to λ. Then

$$
0 \leq \langle T v , v \rangle = \langle \lambda v , v \rangle = \lambda \langle v , v \rangle .
$$

Thus λ is a nonnegative number. Hence (b) holds, showing that (a) implies (b).

Now suppose (b) holds, so that T is self-adjoint and all eigenvalues of T are nonnegative. By the spectral theorem (7.29 and 7.31), there is an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V consisting of eigenvectors of T. Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ be the eigenvalues of T corresponding to $e _ { 1 } , \ldots , e _ { n }$ ; thus each $\lambda _ { k }$ is a nonnegative number.

The matrix of T with respect to $e _ { 1 } , \ldots , e _ { n }$ is the diagonal matrix with $\lambda _ { 1 } , \ldots , \lambda _ { n }$ on the diagonal, which shows that (b) implies (c).

Now suppose (c) holds. Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V such that the matrix of T with respect to this basis is a diagonal matrix with nonnegative numbers $\lambda _ { 1 } , \ldots , \lambda _ { n }$ on the diagonal. The linear map lemma (3.4) implies that there exists $R \in { \mathcal { L } } ( V )$ such that

$$
R e _ { k } = \sqrt { \lambda _ { k } } e _ { k }
$$

for each $k = 1 , \dots , n$ . As you should verify, R is a positive operator. Furthermore, $R ^ { 2 } e _ { k } = \lambda _ { k } e _ { k } = T e _ { k }$ for each k, which implies that $R ^ { 2 } = T$ . Thus R is a positive square root of T. Hence (d) holds, which shows that (c) implies (d).

Every positive operator is self-adjoint (by definition of positive operator). Thus (d) implies (e).

Now suppose (e) holds, meaning that there exists a self-adjoint operator R on V such that $T = R ^ { 2 } .$ Then $T = R ^ { * } R$ (because $R ^ { * } = R )$ .

Hence (e) implies (f).

Finally, suppose (f) holds. Let $R \in { \mathcal { L } } ( V )$ be such that $T = R ^ { * } R$ . Then $T ^ { * } = \left( R ^ { * } R \right) ^ { * } = R ^ { * } { \left( R ^ { * } \right) } ^ { * } = R ^ { * } R = T$ . Hence T is self-adjoint. To complete the proof that (a) holds, note that

$$
\langle T v , v \rangle = \left. R ^ { * } R v , v \right. = \langle R v , R v \rangle \geq 0
$$

for every $v \in V .$ Thus T is positive, showing that (f) implies (a).

---

## 第 267 页

Every nonnegative number has a unique nonnegative square root. The next result shows that positive operators enjoy a similar property.

---

## 第 268 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. T ( x , y ) , ( x , y ) \right. = x ^ { 2 } + 2 x y + y ^ { 2 } = ( x + y ) ^ { 2 } \geq 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. S ( x , y ) , ( x , y ) \right. = x ^ { 2 } + 2 y ^ { 2 } \ge 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\textstyle { \Bigl ( } { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } { \Bigr ) } , \Bigl (  { \frac { 1 } { \sqrt { 2 } } } , - { \frac { 1 } { \sqrt { 2 } } } \Bigr )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathcal { M } } ( S ) = { \left( \begin{array} { l l } { 1 } & { 0 } \\
 { 0 } & { 2 } \end{array} \right) } \quad { \mathrm { a n d } } \quad { \mathcal { M } } ( T ) = { \left( \begin{array} { l l } { 1 } & { 1 } \\
 { 1 } & { 1 } \end{array} \right) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S ( x , y ) = ( x , 2 y ) \quad { \mathrm { a n d } } \quad T ( x , y ) = ( x + y , x + y ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = \langle T v , v \rangle = \Big \langle \sqrt { T } \sqrt { T } v , v \Big \rangle = \Big \langle \sqrt { T } v , \sqrt { T } v \Big \rangle = \Big \| \sqrt { T } v \Big \| ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathcal { M } } { \big ( } { \sqrt { S } } { \big ) } = { \left( \begin{array} { l l } { 1 } & { 0 } \\
 { 0 } & { { \sqrt { 2 } } } \end{array} \right) } \quad { \mathrm { a n d } } \quad { \mathcal { M } } { \big ( } { \sqrt { T } } { \big ) } = { \left( \begin{array} { l l } { { \frac { 1 } { \sqrt { 2 } } } } & { { \frac { 1 } { \sqrt { 2 } } } } \\
 { { \frac { 1 } { \sqrt { 2 } } } } & { { \frac { 1 } { \sqrt { 2 } } } } \end{array} \right) }
$$

7.41 example: square root of positive operators

Define operators S, T on $\mathbf { R } ^ { 2 }$ (with the usual Euclidean inner product) by

$$
S ( x , y ) = ( x , 2 y ) \quad { \mathrm { a n d } } \quad T ( x , y ) = ( x + y , x + y ) .
$$

Then with respect to the standard basis of $\mathbf { R } ^ { 2 }$ we have

7.42

$$
{ \mathcal { M } } ( S ) = { \left( \begin{array} { l l } { 1 } & { 0 } \\
 { 0 } & { 2 } \end{array} \right) } \quad { \mathrm { a n d } } \quad { \mathcal { M } } ( T ) = { \left( \begin{array} { l l } { 1 } & { 1 } \\
 { 1 } & { 1 } \end{array} \right) } .
$$

Each of these matrices equals its transpose; thus S and T are self-adjoint.

If $( x , y ) \in \mathbf { R } ^ { 2 }$ , then

$$
\left. S ( x , y ) , ( x , y ) \right. = x ^ { 2 } + 2 y ^ { 2 } \ge 0
$$

and

$$
\left. T ( x , y ) , ( x , y ) \right. = x ^ { 2 } + 2 x y + y ^ { 2 } = ( x + y ) ^ { 2 } \geq 0 .

= x ^ { 2 } + 2 x y + y ^ { 2 } = ( x + y ) ^ { 2 } \geq 0 .
$$

Thus S and T are positive operators.

The standard basis of $\mathbf { R } ^ { 2 }$ is an orthonormal basis consisting of eigenvectors of S. Note that

$$
\textstyle { \Bigl ( } { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } { \Bigr ) } , \Bigl (  { \frac { 1 } { \sqrt { 2 } } } , - { \frac { 1 } { \sqrt { 2 } } } \Bigr )
$$

is an orthonormal basis of eigenvectors of $T ,$ with eigenvalue 2 for the first eigenvector and eigenvalue 0 for the second eigenvector. Thus $\sqrt { T }$ has the same eigenvectors, with eigenvalues $\sqrt { 2 }$ and 0.

Thus $\sqrt { T }$ has the same eigenvectors, with eigenvalues $\sqrt { 2 }$ and 0.

You can verify that

$$
{ \mathcal { M } } { \big ( } { \sqrt { S } } { \big ) } = { \left( \begin{array} { l l } { 1 } & { 0 } \\
 { 0 } & { { \sqrt { 2 } } } \end{array} \right) } \quad { \mathrm { a n d } } \quad { \mathcal { M } } { \big ( } { \sqrt { T } } { \big ) } = { \left( \begin{array} { l l } { { \frac { 1 } { \sqrt { 2 } } } } & { { \frac { 1 } { \sqrt { 2 } } } } \\
 { { \frac { 1 } { \sqrt { 2 } } } } & { { \frac { 1 } { \sqrt { 2 } } } } \end{array} \right) }
$$

with respect to the standard basis by showing that the squares of the matrices above are the matrices in 7.42 and that each matrix above is the matrix of a positive operator.

The statement of the next result does not involve a square root, but the clean proof makes nice use of the square root of a positive operator.

The statement of the next result does not involve a square root, but the clean proof makes nice use of the square root of a positive operator.



Proof We have

$$
0 = \langle T v , v \rangle = \Big \langle \sqrt { T } \sqrt { T } v , v \Big \rangle = \Big \langle \sqrt { T } v , \sqrt { T } v \Big \rangle = \Big \| \sqrt { T } v \Big \| ^ { 2 } .
$$

Hence $\sqrt { T } v = 0$ Thus $T v = \sqrt { T } \Big ( \sqrt { T } v \Big ) = 0$ , as desired.

---

## 第 269 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { 2 } } & { { - 1 } } & { { 0 } } & { { 0 } } \\
 { { - 1 } } & { { 2 } } & { { - 1 } } & { { 0 } } \\
 { { 0 } } & { { - 1 } } & { { 2 } } & { { - 1 } } \\
 { { 0 } } & { { 0 } } & { { - 1 } } & { { 2 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = w \quad { \mathrm { a n d } } \quad T w = v .
$$

Exercises 7C

1 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that if both T and $- T$ are positive operators, then $T = 0$

2 Suppose $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ is the operator whose matrix (with respect to the standard basis) is

$$
\left( \begin{array} { c c c c } { { 2 } } & { { - 1 } } & { { 0 } } & { { 0 } } \\
 { { - 1 } } & { { 2 } } & { { - 1 } } & { { 0 } } \\
 { { 0 } } & { { - 1 } } & { { 2 } } & { { - 1 } } \\
 { { 0 } } & { { 0 } } & { { - 1 } } & { { 2 } } \end{array} \right) .
$$

Show that T is an invertible positive operator.

3 Suppose n is a positive integer and $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ is the operator whose matrix (with respect to the standard basis) consists of all $\mathrm { 1 3 }$ Show that T is a positive operator.

4 Suppose n is an integer with $n > 1$ . Show that there exists an n-by-n matrix A such that all of the entries of A are positive numbers and $A = A ^ { * }$ but the operator on $\mathbf { F } ^ { n }$ whose matrix (with respect to the standard basis) equals A is not a positive operator.

5 Suppose $T \in { \mathcal { L } } ( V )$ is self-adjoint. Prove that T is a positive operator if and only if for every orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V, all entries on the diagonal of $\mathcal { M } ( T , ( e _ { 1 } , \ldots , e _ { n } ) )$ are nonnegative numbers.

6 Prove that the sum of two positive operators on V is a positive operator.

7 Suppose $S \in { \mathcal { L } } ( V )$ is an invertible positive operator and $T \in { \mathcal { L } } ( V )$ is a positive operator. Prove that $S + T$ is invertible.

8 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that T is a positive operator if and only if the pseudoinverse $T ^ { \dagger }$ is a positive operator.

9 Suppose $T \in { \mathcal { L } } ( V )$ is a positive operator and $S \in { \mathcal { L } } ( W , V )$ . Prove that $S ^ { \ast } T S$ is a positive operator on W.

10 Suppose T is a positive operator on V. Suppose v, $w \in V$ are such that

$$
T v = w \quad { \mathrm { a n d } } \quad T w = v .

10 Suppose T is a positive operator on V. Suppose v, $w \in V$ are such that

$$
T v = w \quad { \mathrm { a n d } } \quad T w = v .
$$

Prove that $v = w .$

11 Suppose T is a positive operator on V and U is a subspace of V invariant under T. Prove that $T | _ { U } \in { \mathcal { L } } ( U )$ is a positive operator on U.

12 Suppose $T \in { \mathcal { L } } ( V )$ is a positive operator. Prove that $T ^ { k }$ is a positive operator for every positive integer k.

---

## 第 270 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T e _ { k } , e _ { j } \rangle = \langle v _ { k } , v _ { j } \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } \sqrt { T } = \mathrm { n u l l } T \quad \mathrm { a n d } \quad \mathrm { r a n g e } \sqrt { T } = \mathrm { r a n g e } T .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { l l l l } { 1 } & { \frac { 1 } { 2 } } & { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } \\
 { \frac { 1 } { 2 } } & { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } \\
 { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } & { \frac { 1 } { 6 } } \\
 { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } & { \frac { 1 } { 6 } } & { \frac { 1 } { 7 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { j \mathop { = } 1 } ^ { m } \sum _ { k = 1 } ^ { m } \langle T v _ { k } , v _ { j } \rangle \geq 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T = A - B \quad { \mathrm { a n d } } \quad { \sqrt { T ^ { * } T } } = A + B \quad { \mathrm { a n d } } \quad A B = B A = 0 .
$$

Suppose $T \in { \mathcal { L } } ( V )$ is self-adjoint and $\alpha \in \mathbf { R }$

(a) Prove that T – αI is a positive operator if and only if α is less than or equal to every eigenvalue of T.

(b) Prove that $\alpha I - T$ is a positive operator if and only if α is greater than or equal to every eigenvalue of T.

14 Suppose T is a positive operator on V and $v _ { 1 } , \ldots , v _ { m } \in V .$ Prove that

$$
\sum _ { j \mathop { = } 1 } ^ { m } \sum _ { k = 1 } ^ { m } \langle T v _ { k } , v _ { j } \rangle \geq 0 .
$$

Suppose $T \in { \mathcal { L } } ( V )$ is self-adjoint. Prove that there exist positive operators $A , B \in { \mathcal { L } } ( V )$ such that

$$
T = A - B \quad { \mathrm { a n d } } \quad { \sqrt { T ^ { * } T } } = A + B \quad { \mathrm { a n d } } \quad A B = B A = 0 .
$$

Suppose T is a positive operator on V. Prove that

$$
\mathrm { n u l l } \sqrt { T } = \mathrm { n u l l } T \quad \mathrm { a n d } \quad \mathrm { r a n g e } \sqrt { T } = \mathrm { r a n g e } T .

$$

Suppose that $T \in { \mathcal { L } } ( V )$ is a positive operator. Prove that there exists a polynomial p with real coefficients such that ${ \sqrt { T } } = p ( T )$

Suppose S and T are positive operators on V. Prove that ST is a positive operator if and only if S and T commute.

Show that the identity operator on $\mathbf { F } ^ { 2 }$ has infinitely many self-adjoint square roots.

Suppose $T \in { \mathcal { L } } ( V )$ and $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V. Prove that T is a positive operator if and only if there exist $v _ { 1 } , \ldots , v _ { n } \in V$ such that

$$
\langle T e _ { k } , e _ { j } \rangle = \langle v _ { k } , v _ { j } \rangle
$$

for all $j , k = 1 , \ldots , n .$

The numbers $\left\{ \langle T e _ { k } , e _ { j } \rangle \right\} _ { j , k = 1 , \dots , n }$ are the entries in the matrix of T with respect to the orthonormal basis $e _ { 1 } , \ldots , e _ { n }$

Suppose n is a positive integer. The n-by-n Hilbert matrix is the n-by-n matrix whose entry in row j, column k is $\frac { 1 } { j + k - 1 }$ .

The n-by-n Hilbert matrix is the n-by-n matrix whose entry in row j, column k is $\frac { 1 } { j + k - 1 }$ . Suppose $T \in { \mathcal { L } } ( V )$ is an operator whose matrix with respect to some orthonormal basis of V is the n-by-n Hilbert matrix. Prove that T is a positive invertible operator.

Example: The 4-by-4 Hilbert matrix is

$$
\left( \begin{array} { l l l l } { 1 } & { \frac { 1 } { 2 } } & { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } \\
 { \frac { 1 } { 2 } } & { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } \\
 { \frac { 1 } { 3 } } & { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } & { \frac { 1 } { 6 } } \\
 { \frac { 1 } { 4 } } & { \frac { 1 } { 5 } } & { \frac { 1 } { 6 } } & { \frac { 1 } { 7 } } \end{array} \right) .
$$

16

21

15

20

13

---

## 第 271 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } ( S + T ) = \mathrm { n u l l } S \cap \mathrm { n u l l } T .
$$

Suppose $T \in { \mathcal { L } } ( V )$ is a positive operator and $u \in V$ is such that $\| u \| = 1$ and $\| T u \| \geq \| T v \|$ for all $v \in V$ with $\| v \| = 1$ . Show that u is an eigenvector of T corresponding to the largest eigenvalue of T.

23 For $T \in { \mathcal { L } } ( V )$ and $u , v \in V ,$ define $\langle u , v \rangle _ { T } \mathfrak { b y } \langle u , v \rangle _ { T } = \langle T u , v \rangle .$

(a) Suppose $T \in { \mathcal { L } } ( V )$ . Prove that $\langle \cdot , \cdot \rangle _ { T }$ is an inner product on V if and only if T is an invertible positive operator (with respect to the original inner product $\langle \cdot , \cdot \rangle )$

(b) Prove that every inner product on V is of the form $\langle \cdot , \cdot \rangle _ { T }$ for some positive invertible operator $T \in { \mathcal { L } } ( V )$

Suppose S and T are positive operators on V. Prove that

$$
\mathrm { n u l l } ( S + T ) = \mathrm { n u l l } S \cap \mathrm { n u l l } T .
$$

!5 Let T be the second derivative operator in Exercise 31(b) in Section 7A. Show that $- T$ is a positive operator.

22

24

25

---

## 第 272 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\boldsymbol { v } = \langle \boldsymbol { v } , \boldsymbol { e } _ { 1 } \rangle \boldsymbol { e } _ { 1 } + \cdots + \langle \boldsymbol { v } , \boldsymbol { e } _ { n } \rangle \boldsymbol { e } _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| S v \| = \| v \|
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v = \langle v , e _ { 1 } \rangle S e _ { 1 } + \cdots + \langle v , e _ { n } \rangle S e _ { n } = \langle v , e _ { 1 } \rangle g _ { 1 } + \cdots + \langle v , e _ { n } \rangle g _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\| v \right\| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \cdots + { \big | } \langle v , e _ { n } \rangle { \big | } ^ { 2 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| = \| S v \| = \| 0 \| = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| S v \| ^ { 2 } = \left| \langle v , e _ { 1 } \rangle \right| ^ { 2 } + \cdots + | \langle v , e _ { n } \rangle | ^ { 2 } .
$$

7D Isometries, Unitary Operators, and Matrix Factorization

Isometries

Linear maps that preserve norms are sufficiently important to deserve a name.

7.44 definition: isometry

A linear map $S \in { \mathcal { L } } ( V , W )$ is called an isometry if

$$
\| S v \| = \| v \|
$$

for every $v \in V .$ In other words, a linear map is an isometry if it preserves norms.

If $S \in { \mathcal { L } } ( V , W )$ is an isometry and $v \in V$ is such that $S v = 0$ , then

$$
\| v \| = \| S v \| = \| 0 \| = 0 ,
$$

The Greek word isos means equal; the Greek word metron means measure. Thus isometry literally means equal measure.

which implies that $v = 0$ Thus every isometry is injective.

Thus isometry literally means equal measure.

which implies that $v = 0$ Thus every isometry is injective.

| 7.45 example: orthonormal basis maps to orthonormal list ⇒ isometry

Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V and $g _ { 1 } , \ldots , g _ { n }$ is an orthonormal list in W. Let $S \in { \mathcal { L } } ( V , W )$ be the linear map such that $S e _ { k } \ = \ g _ { k }$ for each $k = 1 , \ldots , n .$ To show that S is an isometry, suppose $v \in V .$ Then

7.46

$$
\boldsymbol { v } = \langle \boldsymbol { v } , \boldsymbol { e } _ { 1 } \rangle \boldsymbol { e } _ { 1 } + \cdots + \langle \boldsymbol { v } , \boldsymbol { e } _ { n } \rangle \boldsymbol { e } _ { n }
$$

and

7.47

$$
\left\| v \right\| ^ { 2 } = { \big | } \langle v , e _ { 1 } \rangle { \big | } ^ { 2 } + \cdots + { \big | } \langle v , e _ { n } \rangle { \big | } ^ { 2 } ,
$$

where we have used 6.30(b).

Applying S to both sides of 7.46 gives

$$
S v = \langle v , e _ { 1 } \rangle S e _ { 1 } + \cdots + \langle v , e _ { n } \rangle S e _ { n } = \langle v , e _ { 1 } \rangle g _ { 1 } + \cdots + \langle v , e _ { n } \rangle g _ { n } .
$$

Thus

7.48

$$
\| S v \| ^ { 2 } = \left| \langle v , e _ { 1 } \rangle \right| ^ { 2 } + \cdots + | \langle v , e _ { n } \rangle | ^ { 2 } .
$$

Comparing 7.47 and 7.48 shows that $\| v \| = \| S v \| .$ Thus S is an isometry.

The next result gives conditions equivalent to being an isometry. The equivalence of (a) and (c) shows that a linear map is an isometry if and only if it preserves inner products. The equivalence of (a) and (d) shows that a linear map is an isometry if and only if it maps some orthonormal basis to an orthonormal list. Thus the isometries given by Example 7.45 include all isometries. Furthermore, a linear map is an isometry if and only if it maps every orthonormal basis to an orthonormal list [because whether or not (a) holds does not depend on the basis $e _ { 1 } , \ldots , e _ { n } ]$

---

## 第 273 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle S e _ { j } , S e _ { k } \rangle = \langle e _ { j } , e _ { k } \rangle .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \big \langle ( I - S ^ { * } S ) v , v \big \rangle = \langle v , v \rangle - \big \langle S ^ { * } S v , v \big \rangle = \| v \| ^ { 2 } - \langle S v , S v \rangle = \| v \| ^ { 2 } - \| S v \| ^ { 2 } = 0 . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { j = 1 } ^ { m } A _ { j , k } \overline { { A _ { j , r } } } = \Big \langle \sum _ { j = 1 } ^ { m } A _ { j , k } f _ { j } , \sum _ { j = 1 } ^ { m } A _ { j , r } f _ { j } \Big \rangle = \langle S e _ { k } , S e _ { r } \rangle = \Big \{ 1 \quad \mathrm { i f ~ } k = r ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle S u , S v \rangle = \left. S ^ { \ast } S u , v \right. = \langle I u , v \rangle = \langle u , v \rangle ,
$$

The equivalence of (a) and (e) in the next result shows that a linear map is an isometry if and only if the columns of its matrix (with respect to any orthonormal bases) form an orthonormal list. Here we are identifying the columns of an m-by-n matrix with elements of $\mathbf { F } ^ { m }$ and then using the Euclidean inner product on $\mathbf { F } ^ { m } .$



Proof First suppose (a) holds, so S is an isometry. If $v \in V$ then

$$
\begin{array} { r } { \big \langle ( I - S ^ { * } S ) v , v \big \rangle = \langle v , v \rangle - \big \langle S ^ { * } S v , v \big \rangle = \| v \| ^ { 2 } - \langle S v , S v \rangle = \| v \| ^ { 2 } - \| S v \| ^ { 2 } = 0 . } \end{array}
$$

Hence the self-adjoint operator $I - S ^ { \ast } S$ equals 0 (by 7.16). Thus $S ^ { * } S = I$ proving that (a) implies (b).

Now suppose (b) holds, so $S ^ { * } S = I .$ If $u , v \in V$ then

$$
\langle S u , S v \rangle = \left. S ^ { \ast } S u , v \right. = \langle I u , v \rangle = \langle u , v \rangle ,
$$

proving that (b) implies (c).

S ^ { \ast } S u , v \right. = \langle I u , v \rangle = \langle u , v \rangle ,
$$

proving that (b) implies (c).

Now suppose that (c) holds, so $\langle S u , S v \rangle = \langle u , v \rangle$ for all $u , v \in V .$ Thus if $j , k \in \left\{ 1 , \ldots , n \right\}$ , then

$$
\langle S e _ { j } , S e _ { k } \rangle = \langle e _ { j } , e _ { k } \rangle .
$$

Hence $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal list in W, proving that (c) implies (d).

Now suppose that (d) holds, so $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal list in W. Let $A = \mathcal { M } ( S , ( e _ { 1 } , \ldots , e _ { n } ) , ( f _ { 1 } , \ldots , f _ { m } ) )$ .

If k, $r \in \{ 1 , \ldots , n \}$ , then

$$
\sum _ { j = 1 } ^ { m } A _ { j , k } \overline { { A _ { j , r } } } = \Big \langle \sum _ { j = 1 } ^ { m } A _ { j , k } f _ { j } , \sum _ { j = 1 } ^ { m } A _ { j , r } f _ { j } \Big \rangle = \langle S e _ { k } , S e _ { r } \rangle = \Big \{ 1 \quad \mathrm { i f ~ } k = r ,
$$

The left side of 7.50 is the inner product in $\mathbf { F } ^ { m }$ of columns k and $r$ of A. Thus the columns of A form an orthonormal list in $\mathbf { F } ^ { m } ,$ proving that (d) implies (e).

Now suppose (e) holds, so the columns of the matrix A defined in the paragraph above form an orthonormal list in $\mathbf { F } ^ { m } .$ Then 7.50 shows that $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal list in W. Thus Example 7.45, with $S e _ { 1 } , \ldots , S e _ { n }$ playing the role of $g _ { 1 } , \ldots , g _ { n }$ , shows that S is an isometry, proving that (e) implies (a). ■

See Exercises 1 and 11 for additional conditions that are equivalent to being an isometry.

---

## 第 274 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { \cos \theta } } & { { - \sin \theta } } \\
 { { \sin \theta } } & { { \cos \theta } } \end{array} \right) .
$$

Unitary Operators

In this subsection, we confine our attention to linear maps from a vector space to itself. In other words, we will be working with operators.

7.51 definition: unitary operator

An operator $S \in { \mathcal { L } } ( V )$ is called unitary if S is an invertible isometry.

As previously noted, every isometry is injective. Every injective operator on a finite-dimensional vector space is invertible (see 3.65). A standing assumption for this chapter is that V is a finitedimensional inner product space. Thus we could delete the word “invertible" from the definition above without changing the meaning. The unnecessary word

Although the words “unitary" and “isometry" mean the same thing for operators on finite-dimensional inner product spaces, remember that a unitary operator maps a vector space to itself, while an isometry maps a vector space to another (possibly different) vector space.

“invertible" has been retained in the definition above for consistency with the definition readers may encounter when learning about inner product spaces that are not necessarily finite-dimensional.

7.52 example: rotation of $\mathbf { R } ^ { 2 }$

Suppose $\theta \in \mathbf { R }$ and S is the operator on $\mathbf { F } ^ { 2 }$ whose matrix with respect to the standard basis of $\mathbf { F } ^ { 2 }$ is

$$
\left( \begin{array} { c c } { { \cos \theta } } & { { - \sin \theta } } \\
 { { \sin \theta } } & { { \cos \theta } } \end{array} \right) .

$$

The two columns of this matrix form an orthonormal list in $\mathbf { F } ^ { 2 }$ ; hence S is an isometry [by the equivalence of (a) and (e) in 7.49]. Thus S is a unitary operator.

If F = R, then S is the operator of counterclockwise rotation by θ radians around the origin of $\mathbf { R } ^ { 2 }$ . This observation gives us another way to think about why S is an isometry, because each rotation around the origin of ${ \bf { \dot { R } } } ^ { 2 }$ preserves norms.

The next result (7.53) lists several conditions that are equivalent to being a unitary operator. All the conditions equivalent to being an isometry in 7.49 should be added to this list. The extra conditions in 7.53 arise because of limiting the context to linear maps from a vector space to itself. For example, 7.49 shows that a linear map $S \in { \mathcal { L } } ( V , W )$ is an isometry if and only if $S ^ { * } S = I$ , while 7.53 shows that an operator $S \in { \mathcal { L } } ( V )$ is a unitary operator if and only if $S ^ { * } S = S S ^ { * } = I$

Another difference is that 7.49(d) mentions an orthonormal list, while 7.53(d) mentions an orthonormal basis. Also, 7.49(e) mentions the columns of M (T), while 7.53(e) mentions the rows of M (T).

Also, 7.49(e) mentions the columns of M (T), while 7.53(e) mentions the rows of M (T). Furthermore, M (T) in 7.49(e) is with respect to an orthonormal basis of V and an orthonormal basis of W, while M (T) in 7.53(e) is with respect to a single basis of V doing double duty.

---

## 第 275 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( S ^ { * } \right) ^ { * } S ^ { * } = S S ^ { * } = I ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S ^ { * } S = I
$$

Proof First suppose (a) holds, so S is a unitary operator. Hence

$$
S ^ { * } S = I
$$

by the equivalence of (a) and (b) in 7.49. Multiply both sides of this equation by $S ^ { - 1 }$ on the right, getting $S ^ { * } = S ^ { - 1 }$ . Thus $S S ^ { * } = S S ^ { - 1 } = I .$ , as desired, proving that (a) implies (b).

The definitions of invertible and inverse show that (b) implies (c).

Now suppose (c) holds, so S is invertible and $S ^ { - 1 } = S ^ { * }$ Thus $S ^ { * } S = I$ . Hence $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal list in V, by the equivalence of (b) and (d) in 7.49. The length of this list equals dim V. Thus $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal basis of V, proving that (c) implies (d).

Now suppose (d) holds, so $S e _ { 1 } , \ldots , S e _ { n }$ is an orthonormal basis of V. The equivalence of (a) and (d) in 7.49 shows that S is a unitary operator.

Thus

$$
\left( S ^ { * } \right) ^ { * } S ^ { * } = S S ^ { * } = I ,
$$

where the last equation holds because we already showed that (a) implies (b) in this result. The equation above and the equivalence of (a) and (b) in 7.49 show that $S ^ { * }$ is an isometry. Thus the columns of M $\left( S ^ { * } , ( e _ { 1 } , \ldots , e _ { n } ) \right)$ form an orthonormal basis of $\mathbf { F } ^ { n }$ [by the equivalence of (a) and (e) of 7.49]. The rows of M ${ \bf \ddot { \phi } } ( S , ( e _ { 1 } , \ldots , e _ { n } ) )$ are the complex conjugates of the columns of M $\left( S ^ { * } , ( e _ { 1 } , \ldots , e _ { n } ) \right)$ . Thus the rows of ${ \mathcal { M } } ( S , ( e _ { 1 } , \ldots , e _ { n } ) )$ form an orthonormal basis of $\mathbf { F } ^ { n }$ , proving that (d) implies (e).

Now suppose (e) holds.

Now suppose (e) holds. Thus the columns of $\mathcal { l } ( S ^ { * } , ( e _ { 1 } , \dots , e _ { n } ) )$ form an orthonormal basis of $\mathbf { F } ^ { n } .$ The equivalence of (a) and (e) in 7.49 shows that $S ^ { * }$ is an isometry, proving that (e) implies (f).

Now suppose (f) holds, so $S ^ { * }$ is a unitary operator. The chain of implications we have already proved in this result shows that (a) implies (f). Applying this result to $S ^ { * }$ shows that $\left( S ^ { * } \right) ^ { * }$ is a unitary operator, proving that (f) implies (a).

We have shown that ${ \mathrm { ( a ) } } \Rightarrow { \mathrm { ( b ) } } \Rightarrow { \mathrm { ( c ) } } \Rightarrow { \mathrm { ( d ) } } \Rightarrow { \mathrm { ( e ) } } \Rightarrow { \mathrm { ( f ) } } \Rightarrow { \mathrm { ( a ) } }$ , completing the proof. ■

---

## 第 276 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle S e _ { j } , S e _ { k } \rangle = \langle \lambda _ { j } e _ { j } , \lambda _ { k } e _ { k } \rangle = \lambda _ { j } \overline { { { \lambda _ { k } } } } \langle e _ { j } , e _ { k } \rangle = \left\{ \begin{array} { l l } { { 0 } } & { { \mathrm { i f ~ } j \neq k , } } \\
 { { 1 } } & { { \mathrm { i f ~ } j = k } } \end{array} \right.
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lvert \lambda \rvert \lVert v \rVert = \lVert \lambda v \rVert = \lVert S v \rVert = \lVert v \rVert .
$$

Recall our analogy between C and ${ \mathcal { L } } ( V )$ . Under this analogy, a complex number z corresponds to an operator $S \in { \mathcal { L } } ( V )$ , and z corresponds to $S ^ { * }$ The real numbers $( z = { \overline { { z } } } )$ correspond to the self-adjoint operators $( S = S ^ { * } )$ , and the nonnegative numbers correspond to the (badly named) positive operators.

Another distinguished subset of C is the unit circle, which consists of the complex numbers z such that $| z | = 1$ . The condition $| z | = 1$ is equivalent to the condition $\overline { { z } } z = 1$ . Under our analogy, this corresponds to the condition $S ^ { * } S = I $ which is equivalent to S being a unitary operator. Hence the analogy shows that the unit circle in C corresponds to the set of unitary operators. In the next two results, this analogy appears in the eigenvalues of unitary operators. Also see Exercise 15 for another example of this analogy.

Proof Suppose $S \in { \mathcal { L } } ( V )$ is a unitary operator and λ is an eigenvalue of S. Let $v \in V$ be such that $v \neq 0$ and $S v = \lambda v$ . Then

$$
\lvert \lambda \rvert \lVert v \rVert = \lVert \lambda v \rVert = \lVert S v \rVert = \lVert v \rVert .
$$

Thus $| \lambda | = 1$ , as desired.

The next result characterizes unitary operators on finite-dimensional complex inner product spaces, using the complex spectral theorem as the main tool.



Proof Suppose (a) holds, so S is a unitary operator. The equivalence of (a) and (b) in 7.53 shows that S is normal. Thus the complex spectral theorem (7.31) shows that there is an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V consisting of eigenvectors of S. Every eigenvalue of S has absolute value 1 (by 7.54), completing the proof that (a) implies (b).

Now suppose (b) holds. Let $e _ { 1 } , \ldots , e _ { n }$ be an orthonormal basis of V consisting of eigenvectors of S whose corresponding eigenvalues $\lambda _ { 1 } , \ldots , \lambda _ { n }$ all have absolute value 1.

Then $S e _ { 1 } , \ldots , S e _ { n }$ is also an orthonormal basis of V because

$$
\langle S e _ { j } , S e _ { k } \rangle = \langle \lambda _ { j } e _ { j } , \lambda _ { k } e _ { k } \rangle = \lambda _ { j } \overline { { { \lambda _ { k } } } } \langle e _ { j } , e _ { k } \rangle = \left\{ \begin{array} { l l } { { 0 } } & { { \mathrm { i f ~ } j \neq k , } } \\
 { { 1 } } & { { \mathrm { i f ~ } j = k } } \end{array} \right.
$$

for all $j , k = 1 , \ldots , n$ . Thus the equivalence of (a) and (d) in 7.53 shows that S is unitary, proving that (b) implies (a). ■

---

## 第 277 页

QR Factorization

In this subsection, we shift our attention from operators to matrices. This switch should give you good practice in identifying an operator with a square matrix (after picking a basis of the vector space on which the operator is defined). You should also become more comfortable with translating concepts and results back and forth between the context of operators and the context of square matrices.

When starting with n-by-n matrices instead of operators, unless otherwise specified assume that the associated operators live on $\mathbf { F } ^ { n }$ (with the Euclidean inner product) and that their matrices are computed with respect to the standard basis of $\mathbf { F } ^ { n } .$

We begin by making the following definition, transferring the notion of a unitary operator to a unitary matrix.



In the definition above, we could have replaced “orthonormal list in $\mathbf { F } ^ { n } { } ^ { \mathbf { * } }$ with “orthonormal basis of $\mathbf { F } ^ { n } { } ^ { \mathbf { \cdots } }$ because every orthonormal list of length n in an ndimensional inner product space is an orthonormal basis.

If $S \in { \mathcal { L } } ( V )$ and $e _ { 1 } , \ldots , e _ { n }$ and $f _ { 1 } , \ldots , f _ { n }$ are orthonormal bases of V, then S is a unitary operator if and only if $\mathcal { M } ( S , ( e _ { 1 } , \dots , e _ { n } ) , ( f _ { 1 } , \dots , f _ { n } ) )$ is a unitary matrix, as shown by the equivalence of (a) and (e) in 7.49. Also note that we could also have replaced “columns" in the definition above with “rows" by using the equivalence between conditions (a) and (e) in 7.53.

The next result, whose proof will be left as an exercise for the reader, gives some equivalent conditions for a square matrix to be unitary. In (c), Qv denotes the matrix product of Q and v, identifying elements of $\mathbf { F } ^ { n }$ with n-by-1 matrices (sometimes called column vectors). The norm in (c) below is the usual Euclidean norm on $\mathbf { F } ^ { n }$ that comes from the Euclidean inner product. In (d), $Q ^ { * }$ denotes the conjugate transpose of the matrix Q, which corresponds to the adjoint of the associated operator.

---

## 第 278 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
R _ { j , k } = \langle \boldsymbol { v } _ { k } , \boldsymbol { e } _ { j } \rangle ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = Q R .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } ) = \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle v _ { k } , e _ { 1 } \rangle e _ { 1 } + \cdots + \langle v _ { k } , e _ { k } \rangle e _ { k } ,
$$

The QR factorization stated and proved below is the main tool in the widely used QR algorithm (not discussed here) for finding good approximations to eigenvalues and eigenvectors of square matrices. In the result below, if the matrix A is in $\mathbf { F } ^ { n , n } ;$ then the matrices Q and R are also in $\mathbf { F } ^ { n , n }$

7.58 QR factorization

Suppose A is a square matrix with linearly independent columns. Then there exist unique matrices Q and R such that Q is unitary, R is upper triangular with only positive numbers on its diagonal, and

$$
A = Q R .
$$

Proof Let $v _ { 1 } , \ldots , v _ { n }$ denote the columns of A, thought of as elements of $\mathbf { F } ^ { n } ,$ Apply the Gram-Schmidt procedure (6.32) to the list $v _ { 1 } , \ldots , v _ { n }$ , getting an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of $\mathbf { F } ^ { n }$ such that

7.59

$$
\operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } ) = \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } )
$$

for each $k = 1 , \dots , n$ .

Let R be the n-by-n matrix defined by

$$
R _ { j , k } = \langle \boldsymbol { v } _ { k } , \boldsymbol { e } _ { j } \rangle ,
$$

where $R _ { j , k }$ denotes the entry in row j, column k of R. $\operatorname { I f } j > k$ then $e _ { j }$ is orthogonal to span $( e _ { 1 } , \ldots , e _ { k } )$ and hence $e _ { j }$ is orthogonal to $v _ { k }$ (by 7.59). In other words, if $j > k$ then $\langle v _ { k } , e _ { j } \rangle = 0$ . Thus R is an upper-triangular matrix.

Let Q be the unitary matrix whose columns are $e _ { 1 } , \ldots , e _ { n }$ If $k \in \{ 1 , \ldots , n \}$ then the $k ^ { \mathrm { { t h } } }$ column of QR equals a linear combination of the columns of Q, with the coefficients for the linear combination coming from the $k ^ { \mathrm { { t h } } }$ column of R—see 3.51(a). Hence the $k ^ { \mathrm { { t h } } }$ column of QR equals

$$
\langle v _ { k } , e _ { 1 } \rangle e _ { 1 } + \cdots + \langle v _ { k } , e _ { k } \rangle e _ { k } ,
$$

which equals $v _ { k } \ [ \mathrm { b y } \ 6 .

3 0 ( \mathrm { a } ) ]$ , the $k ^ { \mathrm { t h } }$ column of A. Thus $A = Q R$ , as desired.

The equations defining the Gram-Schmidt procedure (see 6.32) show that each $v _ { k }$ equals a positive multiple of $e _ { k }$ plus a linear combination of $e _ { 1 } , \ldots , e _ { k - 1 }$ Thus each $\langle v _ { k } , e _ { k } \rangle$ is a positive number. Hence all entries on the diagonal of R are positive numbers, as desired.

Finally, to show that $Q$ and R are unique, suppose we also have $A = { \widehat { Q } } { \widehat { R } } .$ where $\widehat { Q }$ is unitary and $\widehat { R }$ is upper triangular with only positive numbers on its diagonal. Let $q _ { 1 } , \ldots , q _ { n }$ denote the columns of ${ \widehat { Q } } .$ Thinking of matrix multiplication as above, we see that each $v _ { k }$ is a linear combination of $q _ { 1 } , \ldots , q _ { k }$ , with the coefficients coming from the $k ^ { \mathrm { { t h } } }$ column of $\widehat { R }$ . This implies that span $( v _ { 1 } , \ldots , v _ { k } ) = { \mathrm { s p a n } } ( q _ { 1 } , \ldots , q _ { k } )$ and $\langle v _ { k } , q _ { k } \rangle > 0$ .

The uniqueness of the orthonormal lists satisfying these conditions (see Exercise 10 in Section 6B) now shows that $q _ { k } = e _ { k }$ for each $k = 1 , \dots , n$ Hence ${ \widehat { Q } } = Q$ , which then implies that ${ \widehat { R } } = R$ , completing the proof of uniqueness. ■

---

## 第 279 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
Q R = { \left( \begin{array} { l l l } { 1 } & { 0 } & { 0 } \\
 { 0 } & { { \frac { 1 } { \sqrt { 1 0 } } } } & { - { \frac { 3 } { \sqrt { 1 0 } } } } \\
 { 0 } & { { \frac { 3 } { \sqrt { 1 0 } } } } & { { \frac { 1 } { \sqrt { 1 0 } } } } \end{array} \right) } { \left( \begin{array} { l l l } { 1 } & { 2 } & { 1 } \\
 { 0 } & { { \sqrt { 1 0 } } } & { { \frac { \sqrt { 1 0 } } { 5 } } } \\
 { 0 } & { 0 } & { { \frac { 7 { \sqrt { 1 0 } } } { 5 } } } \end{array} \right) } = { \left( \begin{arr

[Source visual] LADR4e.pdf: Source figure
Context: $$
R = \left( \begin{array} { c c c } { { 1 } } & { { 2 } } & { { 1 } } \\
 { { 0 } } & { { \sqrt { 1 0 } } } & { { \frac { \sqrt { 1 0 } } { 5 } } } \\
 { { 0 } } & { { 0 } } & { { \frac { 7 \sqrt { 1 0 } } { 5 } } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { { 1 } } & { { 2 } } & { { 1 } } \\
 { { 0 } } & { { 1 } } & { { - 4 } } \\
 { { 0 } } & { { 3 } } & { { 2 } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
Q = \left( \begin{array} { c c c } { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { \frac { 1 } { \sqrt { 1 0 } } } } & { { - \frac { 3 } { \sqrt { 1 0 } } } } \\
 { { 0 } } & { { \frac { 3 } { \sqrt { 1 0 } } } } & { { \frac { 1 } { \sqrt { 1 0 } } } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { e _ { 1 } = ( 1 , 0 , 0 ) , \quad e _ { 2 } = \Big ( 0 , \frac { 1 } { \sqrt { 1 0 } } , \frac { 3 } { \sqrt { 1 0 } } \Big ) , \quad e _ { 3 } = \Big ( 0 , - \frac { 3 } { \sqrt { 1 0 } } , \frac { 1 } { \sqrt { 1 0 } } \Big ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } = ( 1 , 0 , 0 ) , \quad v _ { 2 } = ( 2 , 1 , 3 ) , \quad v _ { 3 } = ( 1 , - 4 , 2 ) .
$$

The proof of the QR factorization shows that the columns of the unitary matrix can be computed by applying the Gram-Schmidt procedure to the columns of the matrix to be factored. The next example illustrates the computation of the QR factorization based on the proof that we just completed.

| 7.60 example: QR factorization of a 3-by-3 matrix

To find the QR factorization of the matrix

$$
A = \left( \begin{array} { c c c } { { 1 } } & { { 2 } } & { { 1 } } \\
 { { 0 } } & { { 1 } } & { { - 4 } } \\
 { { 0 } } & { { 3 } } & { { 2 } } \end{array} \right) ,
$$

follow the proof of 7.58. Thus set $v _ { 1 } , v _ { 2 } , v _ { 3 }$ equal to the columns of A:

$$
v _ { 1 } = ( 1 , 0 , 0 ) , \quad v _ { 2 } = ( 2 , 1 , 3 ) , \quad v _ { 3 } = ( 1 , - 4 , 2 ) .

$$

Apply the Gram-Schmidt procedure to $v _ { 1 } , v _ { 2 } , v _ { 3 }$ , producing the orthonormal list

$$
\begin{array} { r } { e _ { 1 } = ( 1 , 0 , 0 ) , \quad e _ { 2 } = \Big ( 0 , \frac { 1 } { \sqrt { 1 0 } } , \frac { 3 } { \sqrt { 1 0 } } \Big ) , \quad e _ { 3 } = \Big ( 0 , - \frac { 3 } { \sqrt { 1 0 } } , \frac { 1 } { \sqrt { 1 0 } } \Big ) . } \end{array}
$$

Still following the proof of 7.58, let $Q$ be the unitary matrix whose columns are $e _ { 1 } , e _ { 2 } , e _ { 3 }$

$$
Q = \left( \begin{array} { c c c } { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { \frac { 1 } { \sqrt { 1 0 } } } } & { { - \frac { 3 } { \sqrt { 1 0 } } } } \\
 { { 0 } } & { { \frac { 3 } { \sqrt { 1 0 } } } } & { { \frac { 1 } { \sqrt { 1 0 } } } } \end{array} \right) .

$$

As in the proof of 7.58, let R be the 3-by-3 matrix whose entry in row $j ,$ column k is $\langle v _ { k } , e _ { j } \rangle$ , which gives

$$
R = \left( \begin{array} { c c c } { { 1 } } & { { 2 } } & { { 1 } } \\
 { { 0 } } & { { \sqrt { 1 0 } } } & { { \frac { \sqrt { 1 0 } } { 5 } } } \\
 { { 0 } } & { { 0 } } & { { \frac { 7 \sqrt { 1 0 } } { 5 } } } \end{array} \right) .
$$

Note that R is indeed an upper-triangular matrix with only positive numbers on the diagonal, as required by the QR factorization.

$$

Note that R is indeed an upper-triangular matrix with only positive numbers on the diagonal, as required by the QR factorization.

Now matrix multiplication can verify that $A = Q R$ is the desired factorization of A:

$$
Q R = { \left( \begin{array} { l l l } { 1 } & { 0 } & { 0 } \\
 { 0 } & { { \frac { 1 } { \sqrt { 1 0 } } } } & { - { \frac { 3 } { \sqrt { 1 0 } } } } \\
 { 0 } & { { \frac { 3 } { \sqrt { 1 0 } } } } & { { \frac { 1 } { \sqrt { 1 0 } } } } \end{array} \right) } { \left( \begin{array} { l l l } { 1 } & { 2 } & { 1 } \\
 { 0 } & { { \sqrt { 1 0 } } } & { { \frac { \sqrt { 1 0 } } { 5 } } } \\
 { 0 } & { 0 } & { { \frac { 7 { \sqrt { 1 0 } } } { 5 } } } \end{array} \right) } = { \left( \begin{array} { l l l } { 1 } & { 2 } & { 1 } \\
 { 0 } & { 1 } & { - 4 } \\
 { 0 } & { 3 } & { 2 } \end{array} \right) } = A .
$$

Thus $A = Q R$ , as expected.

$$

Thus $A = Q R$ , as expected.

The QR factorization will be the major tool used in the proof of the Cholesky factorization (7.63) in the next subsection. For another nice application of the QR factorization, see the proof of Hadamard's inequality (9.66).

---

## 第 280 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
R x = Q ^ { * } b .
$$

If a QR factorization is available, then it can be used to solve a corresponding system of linear equations without using Gaussian elimination. Specifically, suppose A is an $n { \mathrm { - } } \mathbf { b } \mathbf { y } { \mathrm { - } } n$ square matrix with linearly independent columns. Suppose that $b \in \mathbf { F } ^ { n }$ and we want to solve the equation $A x = b$ for $x = ( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { F } ^ { n }$ (as usual, we are identifying elements of $\mathbf { F } ^ { n }$ with n-by-1 column vectors).

Suppose $A = Q R$ , where Q is unitary and R is upper triangular with only positive numbers on its diagonal (Q and R are computable from A using just the Gram-Schmidt procedure, as shown in the proof of 7.58). The equation $A x = b$ is equivalent to the equation $Q R x = b$ . Multiplying both sides of this last equation by $Q ^ { * }$ on the left and using 7.57(d) gives the equation

$$
R x = Q ^ { * } b .
$$

The matrix $Q ^ { * }$ is the conjugate transpose of the matrix Q. Thus computing $Q ^ { * } b$ is straightforward. Because R is an upper-triangular matrix with positive numbers on its diagonal, the system of linear equations represented by the equation above can quickly be solved by first solving for $x _ { n }$ , then for $x _ { n - 1 }$ , and so on.

Cholesky Factorization

We begin this subsection with a characterization of positive invertible operators in terms of inner products.



Proof First suppose $T$ is a positive invertible operator. If $v \in V$ and $v \neq 0 ,$ then because T is invertible we have $T v \neq 0$ . This implies that $\langle T v , v \rangle \neq 0$ (by 7.43). Hence $\langle T v , v \rangle > 0$

To prove the implication in the other direction, suppose now that $\langle T v , v \rangle > 0$ for every nonzero $v \in V .$ Thus $T v \neq 0$ for every nonzero $v \in V .$ Hence $T$ is injective. Thus T is invertible, as desired. ■

The next definition transfers the result above to the language of matrices. Here we are using the usual Euclidean inner product on $\mathbf { F } ^ { n }$ and identifying elements of $\mathbf { F } ^ { n }$ with n-by-1 column vectors.

---

## 第 281 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
B = A ^ { * } A = R ^ { * } Q ^ { * } Q R = R ^ { * } R ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { \left( A S ^ { - 1 } \right) ^ { * } \left( A S ^ { - 1 } \right) = ( S ^ { * } ) ^ { - 1 } A ^ { * } A S ^ { - 1 } } } \\
 { { { } } } \\
 { { { } = ( S ^ { * } ) ^ { - 1 } B S ^ { - 1 } } } \\
 { { { } } } \\
 { { { } = ( S ^ { * } ) ^ { - 1 } S ^ { * } } } \\
 { { { } } } \\
 { { { } = I . } } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
B = R ^ { * } R .
$$

A matrix is upper triangular if and only if its conjugate transpose is lower triangular (meaning that all entries above the diagonal are 0). The factorization below, which has important consequences in computational linear algebra, writes a positive definite matrix as the product of a lower triangular matrix and its conjugate transpose.

Our next result is solely about matrices, although the proof makes use of the identification of results about operators with results about square matrices. In the result below, if the matrix B is in $\mathbf { F } ^ { n , n } ;$ then the matrix R is also in $\mathbf { F } ^ { n , n }$

7.63 Cholesky factorization

Suppose B is a positive definite matrix. Then there exists a unique uppertriangular matrix R with only positive numbers on its diagonal such that

$$
B = R ^ { * } R .
$$

Proof Because B is positive definite, there exists an invertible square matrix A of the same size as B such that $B = A ^ { * } A$ [by the equivalence of (a) and (f) in 7.38].

Let $A = Q R$ be the QR factorization of A (see 7.58), where Q is unitary and R is upper triangular with only positive numbers on its diagonal. Then $A ^ { * } = R ^ { * } Q ^ { * }$

Thus

$$
B = A ^ { * } A = R ^ { * } Q ^ { * } Q R = R ^ { * } R ,
$$



as desired.

To prove the uniqueness part of this result, suppose S is an upper-triangular matrix with only positive numbers on its diagonal and $B = S ^ { * } S$ . The matrix S is invertible because B is invertible (see Exercise 11 in Section 3D).

The matrix S is invertible because B is invertible (see Exercise 11 in Section 3D). Multiplying both sides of the equation $B = S ^ { * } S  { \mathrm { \ b y \ } } S ^ { - 1 }$ on the right gives the equation $B S ^ { - 1 } = S ^ { * }$

Let A be the matrix from the first paragraph of this proof. Then

$$
\begin{array} { c } { { \left( A S ^ { - 1 } \right) ^ { * } \left( A S ^ { - 1 } \right) = ( S ^ { * } ) ^ { - 1 } A ^ { * } A S ^ { - 1 } } } \\
 { { { } } } \\
 { { { } = ( S ^ { * } ) ^ { - 1 } B S ^ { - 1 } } } \\
 { { { } } } \\
 { { { } = ( S ^ { * } ) ^ { - 1 } S ^ { * } } } \\
 { { { } } } \\
 { { { } = I . } } \end{array}
$$

Thus $A S ^ { - 1 }$ is unitary.

Hence $A = ( A S ^ { - 1 } ) S$ is a factorization of A as the product of a unitary matrix and an upper-triangular matrix with only positive numbers on its diagonal. The uniqueness of the QR factorization, as stated in 7.58, now implies that $S = R$ ■

In the first paragraph of the proof above, we could have chosen A to be the unique positive definite matrix that is a square root of B (see 7.39).

However, the proof was presented with the more general choice of A because for specific positive definite matrices B, it may be easier to find a different choice of A.

---

## 第 282 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
S \in { \mathcal { L } } ( V )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
w \in U ^ { \perp } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ S v : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = \{ v \in V : \| v \| \leq 1 \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S u = u
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T + i { \sqrt { I - T ^ { 2 } } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
I - T ^ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S w = - w
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u \in U
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S = 2 P - I
$$

Exercises 7D

1 Suppose dim $V \geq 2$ and $S \in { \mathcal { L } } ( V , W )$ . Prove that S is an isometry if and only if $S e _ { 1 } , S e _ { 2 }$ is an orthonormal list in W for every orthonormal list $e _ { 1 } , e _ { 2 }$ of length two in V.

2 Suppose $T \in { \mathcal { L } } ( V , W )$ and $T \neq 0$ . Prove that T is a scalar multiple of an isometry if and only if T preserves orthogonality.

The phrase “T preserves orthogonality" means that $\langle T u , T v \rangle = 0 f o r$ all $u , v \in V$ such that $\langle u , v \rangle = 0 .$

3 (a) Show that the product of two unitary operators on V is a unitary operator.

(b) Show that the inverse of a unitary operator on V is a unitary operator.

This exercise shows that the set of unitary operators on V is a group, where the group operation is the usual product of two operators.

4 Suppose ${ \textbf { F } } = { \textbf { C } }$ and $A , B \in { \mathcal { L } } ( V )$ are self-adjoint.

4 Suppose ${ \textbf { F } } = { \textbf { C } }$ and $A , B \in { \mathcal { L } } ( V )$ are self-adjoint. Show that $A + i B$ is unitary if and only if $A B = B A$ and $A ^ { 2 } + B ^ { 2 } = I$

$$
S \in { \mathcal { L } } ( V )
$$

$$
S = 2 P - I
$$

$$
V .
$$

$$
S u = u
$$

$$
u \in U
$$

$$
S w = - w
$$

$$
w \in U ^ { \perp } .
$$

6 Suppose $T _ { 1 } , T _ { 2 }$ are both normal operators on $\mathbf { F } ^ { 3 }$ with $2 , 5 , 7$ as eigenvalues. Prove that there exists a unitary operator $S \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ such that $T _ { 1 } = S ^ { * } T _ { 2 } S$

7 Give an example of two self-adjoint operators $T _ { 1 } , T _ { 2 } \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ such that the eigenvalues of both operators are $2 , 5 , 7$ but there does not exist a unitary operator $S \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ such that $T _ { 1 } = S ^ { * } T _ { 2 } S$ .

Be sure to explain why there is no unitary operator with the required property.

8 Prove or give a counterexample: $\mathrm { I f } S \in { \mathcal { L } } ( V )$ and there exists an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V such that $\| S e _ { k } \| = 1$ for each $e _ { k }$ , then S is a unitary operator.

9 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Suppose every eigenvalue of T has absolute value 1 and $\| T v \| \leq \| v \|$ for every $v \in V .$ Prove that T is a unitary operator.

10 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ is a self-adjoint operator such that $\| T v \| \leq \| v \|$ for all $v \in V .$

$$
I - T ^ { 2 }
$$

$$
T + i { \sqrt { I - T ^ { 2 } } }
$$

11 Suppose $S \in { \mathcal { L } } ( V )$ . Prove that S is a unitary operator if and only if

$$
\{ S v : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = \{ v \in V : \| v \| \leq 1 \} .

$$

12 Prove or give a counterexample: If $S \in { \mathcal { L } } ( V )$ is invertible and $\| S ^ { - 1 } v \| = \| S v \|$ for every $v \in V ,$ then S is unitary.

---

## 第 283 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { F } ^ { - 1 } ( z _ { 0 } , z _ { 1 } , \ldots , z _ { n - 1 } ) = \mathcal { F } ( z _ { n } , z _ { n - 1 } , \ldots , z _ { 1 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\omega _ { j } ( z _ { 0 } , z _ { 1 } , \ldots , z _ { n - 1 } ) = \frac { 1 } { \sqrt { n } } \sum _ { m = 0 } ^ { n - 1 } z _ { m } e ^ { - 2 \pi i j m / n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal F z = \big ( \omega _ { 0 } ( z ) , \omega _ { 1 } ( z ) , \ldots , \omega _ { n - 1 } ( z ) \big ) .
$$

3 Explain why the columns of a square matrix of complex numbers form an orthonormal list in $\mathbf { C } ^ { n }$ if and only if the rows of the matrix form an orthonormal list in $\mathbf { C } ^ { n }$

14 Suppose $v \in V$ with ∥v| = 1 and $b \in \mathbf { F }$ . Also suppose dim $V \geq 2$ . Prove that there exists a unitary operator $S \in { \mathcal { L } } ( V )$ such that $\langle S v , v \rangle = b$ if and only if $| b | \leq 1$

15 Suppose T is a unitary operator on V such that $T - I$ is invertible.

(a) Prove that $( T + I ) ( T - I ) ^ { - 1 }$ is a skew operator (meaning that it equals the negative of its adjoint).

(b) Prove that $\mathrm { i f } \ \mathbf { F } = \mathbf { C }$ , then $i ( T + I ) ( T - I ) ^ { - 1 }$ is a self-adjoint operator.

The function $z \mapsto i ( z + 1 ) ( z - 1 ) ^ { - 1 }$ maps the unit circle in C (except for the point 1) to R. Thus (b) illustrates the analogy between the unitary operators and the unit circle in C, along with the analogy between the self-adjoint operators and R.

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ is self-adjoint.

Prove that $( T + i I ) ( T - i I ) ^ { - 1 }$ is a unitary operator and 1 is not an eigenvalue of this operator.

Explain why the characterizations of unitary matrices given by 7.57 hold.

A square matrix A is called symmetric if it equals its transpose. Prove that if A is a symmetric matrix with real entries, then there exists a unitary matrix Q with real entries such that $Q ^ { * } A Q$ is a diagonal matrix.

Suppose n is a positive integer. For this exercise, we adopt the notation that a typical element z of $\mathbf { C } ^ { n }$ is denoted by $z = ( z _ { 0 } , z _ { 1 } , \dotsc , z _ { n - 1 } )$ . Define linear functionals $\omega _ { 0 } , \omega _ { 1 } , \ldots , \omega _ { n - 1 }$ on $\mathbf { C } ^ { n }$ by

$$
\omega _ { j } ( z _ { 0 } , z _ { 1 } , \ldots , z _ { n - 1 } ) = \frac { 1 } { \sqrt { n } } \sum _ { m = 0 } ^ { n - 1 } z _ { m } e ^ { - 2 \pi i j m / n } .

$$

The discrete Fourier transform is the operator ${ \mathcal { F } } \colon \mathbf { C } ^ { n } \to \mathbf { C } ^ { n }$ defined by

$$
\mathcal F z = \big ( \omega _ { 0 } ( z ) , \omega _ { 1 } ( z ) , \ldots , \omega _ { n - 1 } ( z ) \big ) .
$$

(a) Show that $\mathcal { F }$ is a unitary operator on $\mathbf { C } ^ { n } .$

(b) Show that if $( z _ { 0 } , \ldots , z _ { n - 1 } ) \in \mathbf { C } ^ { n }$ and $z _ { n }$ is defined to equal $z _ { 0 }$ , then

$$
\mathcal { F } ^ { - 1 } ( z _ { 0 } , z _ { 1 } , \ldots , z _ { n - 1 } ) = \mathcal { F } ( z _ { n } , z _ { n - 1 } , \ldots , z _ { 1 } ) .
$$

(c) Show that $\mathcal { F } ^ { 4 } = I$

The discrete Fourier transform has many important applications in data analysis. The usual Fourier transform involves expressions of the form $\textstyle \int _ { - \infty } ^ { \infty } f ( x ) e ^ { - 2 \pi i t x }$ dx for complex-valued integrable functions f defined on R.

Suppose A is a square matrix with linearly independent columns.

Prove that there exist unique matrices R and Q such that R is lower triangular with only positive numbers on its diagonal, Q is unitary, and $A = R Q$

19

20

---

## 第 284 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( T ^ { * } T \right) ^ { * } = T ^ { * } { \left( T ^ { * } \right) } ^ { * } = T ^ { * } T .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v \| ^ { 2 } = \langle T v , T v \rangle = \left. T ^ { * } T v , v \right. = \langle 0 , v \rangle = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. ( T ^ { * } T ) v , v \right. = \left. T ^ { * } ( T v ) , v \right. = \left. T v , T v \right. = \| T v \| ^ { 2 } \geq 0 .
$$

7E Singular Value Decomposition

Singular Values

We will need the following result in this section.



Proof

(a) We have

$$
\left( T ^ { * } T \right) ^ { * } = T ^ { * } { \left( T ^ { * } \right) } ^ { * } = T ^ { * } T .
$$

Thus $T ^ { * } T$ is self-adjoint.

If $v \in V ,$ then

$$
\left. ( T ^ { * } T ) v , v \right. = \left. T ^ { * } ( T v ) , v \right. = \left. T v , T v \right. = \| T v \| ^ { 2 } \geq 0 .
$$

Thus $T ^ { * } T$ is a positive operator.

(b) First suppose $v \in { \mathrm { n u l l } } T ^ { * } T$ Then

$$
\| T v \| ^ { 2 } = \langle T v , T v \rangle = \left. T ^ { * } T v , v \right. = \langle 0 , v \rangle = 0 .
$$

Thus $T v = 0 ,$ proving that null $T ^ { * } T \subseteq \mathrm { n u l l } T .$

The inclusion in the other direction is clear, because if $v \in V$ and $T v = 0$ then $T ^ { * } T v = 0$

Thus null $T ^ { * } T = \mathrm { n u l l } \ T$ , completing the proof of (b).

(c) We already know from (a) that $T ^ { * } T$ is self-adjoint. Thus

range $T ^ { * } T = ( \mathrm { n u l l } T ^ { * } T ) ^ { \perp } = ( \mathrm { n u l l } T ) ^ { \perp } = \mathrm { r a n g e } T ^ { * } ,$

where the first and last equalities come from 7.6 and the second equality comes from (b).

(d) To verify the first equation in (d), note that

dim range $T = \mathrm { d i m } ( \mathrm { n u l l } T ^ { * } ) ^ { \perp } = \mathrm { d i m } W - \mathrm { d i m } \mathrm { n u l l } T ^ { * } = \mathrm { d i m } \mathrm { r a n g e } T ^ { * } ,$

where the first equality comes from 7.6(d), the second equality comes from 6.51, and the last equality comes from the fundamental theorem of linear maps (3.21).

The equality dim range $T ^ { * } = \mathrm { d i m } \mathrm { r a n g e } T ^ { * } T$ follows from (c).

---

## 第 285 页

The eigenvalues of an operator tell us something about the behavior of the operator. Another collection of numbers, called the singular values, is also useful Eigenspaces and the notation E (used in the examples) were defined in 5.52.





See Exercise 2 for a characterization of the positive singular values.

---

## 第 286 页

≈ 100 e Chapter 7 Operators on Inner Product Spaces



Proof The linear map T is injective if and only if null $T = \{ 0 \}$ , which happens if and only if null $T ^ { * } T = \{ 0 \}$ [by 7.64(b)], which happens if and only if 0 is not an eigenvalue of $T ^ { * } T$ , which happens if and only if 0 is not a singular value of T, completing the proof of (a).

The spectral theorem applied to $T ^ { * } T$ shows that dim range $T ^ { * } T$ equals the num  
ber of positive eigenvalues of $T ^ { * } T$ (counting repetitions). Thus 7.64(d) implies   
that dim range T equals the number of positive singular values of T, proving (b). Use (b) and 2.39 to show that (c) holds. ■



The next result nicely characterizes isometries in terms of singular values

---

## 第 287 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { T v = T \bigl ( \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { n } \rangle e _ { n } \bigr ) } \\
 & { \qquad = \langle v , e _ { 1 } \rangle T e _ { 1 } + \dots + \langle v , e _ { m } \rangle T e _ { m } } \\
 & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m } , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } T e _ { k } = s _ { k } ^ { 2 } e _ { k }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
f _ { k } = \frac { T e _ { k } } { s _ { k } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f _ { j } , f _ { k } \rangle = { \frac { 1 } { s _ { j } s _ { k } } } \langle T e _ { j } , T e _ { k } \rangle = { \frac { 1 } { s _ { j } s _ { k } } } \langle e _ { j } , T ^ { * } T e _ { k } \rangle = { \frac { s _ { k } } { s _ { j } } } \langle e _ { j } , e _ { k } \rangle = { \left\{ \begin{array} { l l } { 0 } & { { \mathrm { i f ~ } } j \neq k , } \\
 { 1 } & { { \mathrm { i f ~ } } j = k . } \end{array} \right. }
$$

SVD for Linear Maps and for Matrices

The next result shows that every linear map from V to W has a remarkably clean description in terms of its singular values and orthonormal lists in $V$ and W. In the next section we will see several important applications of the singular value decomposition (often called the SVD).

The singular value decomposition is useful in computational linear algebra because good techniques exist for approximating eigenvalues and eigenvectors of positive operators such as $T ^ { * } T$ , whose eigenvalues and eigenvectors lead to the singular value decomposition.



Proof Let $s _ { 1 } , \ldots , s _ { n }$ denote the singular values of $T$ (thus $n = \dim V )$ . Because $T ^ { * } T$ is a positive operator [see $7 . 6 4 ( \mathrm { a } ) ]$ , the spectral theorem implies that there exists an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V with

7.72

$$
T ^ { * } T e _ { k } = s _ { k } ^ { 2 } e _ { k }
$$

for each $k = 1 , \ldots , n .$

For each $k = 1 , \dots , m .$ let

7.73

$$
f _ { k } = \frac { T e _ { k } } { s _ { k } } .

$$

If $j , k \in \left\{ 1 , \ldots , m \right\}$ , then

$$
\langle f _ { j } , f _ { k } \rangle = { \frac { 1 } { s _ { j } s _ { k } } } \langle T e _ { j } , T e _ { k } \rangle = { \frac { 1 } { s _ { j } s _ { k } } } \langle e _ { j } , T ^ { * } T e _ { k } \rangle = { \frac { s _ { k } } { s _ { j } } } \langle e _ { j } , e _ { k } \rangle = { \left\{ \begin{array} { l l } { 0 } & { { \mathrm { i f ~ } } j \neq k , } \\
 { 1 } & { { \mathrm { i f ~ } } j = k . } \end{array} \right. }
$$

Thus $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal list in W.

If $k \in \{ 1 , \ldots , n \}$ and $k > m$ , then $s _ { k } = 0$ and hence $T ^ { * } T e _ { k } = 0 \mathrm { \ ( b y \ 7 . 7 2 ) }$ which implies that $T e _ { k } = 0 \ [ \mathrm { b y } \ 7 .

7 2 ) }$ which implies that $T e _ { k } = 0 \ [ \mathrm { b y } \ 7 . 6 4 ( \mathrm { b } ) ]$

Suppose $v \in V .$ Then

$$
\begin{array} { r l } & { T v = T \bigl ( \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { n } \rangle e _ { n } \bigr ) } \\
 & { \qquad = \langle v , e _ { 1 } \rangle T e _ { 1 } + \dots + \langle v , e _ { m } \rangle T e _ { m } } \\
 & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m } , } \end{array}
$$

where the last index in the first line switched from n to m in the second line because $T e _ { k } = 0 { \mathrm { i f } } k > m$ (as noted in the paragraph above) and the third line follows from 7.73. The equation above is our desired result. ■

---

## 第 288 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T e _ { k } = \left\{ { \begin{array} { l l } { { s _ { k } f _ { k } } } & { { \mathrm { i f } } \ 1 \leq k \leq m , } \\
 { 0 } & { { \mathrm { i f } } \ m < k \leq \dim V . } \end{array} } \right.
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { \dim V } ) , ( f _ { 1 } , \dots , f _ { \dim W } ) ) _ { j , k } = \left\{ \begin{array} { l l } { s _ { k } } & { \mathrm { i f ~ } 1 \leq j = k \leq m , } \\
 { 0 } & { \mathrm { o t h e r w i s e } . } \end{array} \right.
$$

[Source visual] LADR4e.pdf: Source figure
Context: The table below compares the spectral theorem (7.29 and 7.31) with the singular value decomposition (7.70). The singular value decomposition gives us a new way to understand the adjoint and the inverse of a linear map. Specifically, the next result shows that given a singular value decomposition of a linear map $T \in { \mathcal { L } } ( V , W )$ , we can obtain the adjoint of T simply by interchanging the roles of the $e \mathrm { { : } } s$ and the $f ^ { \ast } \mathrm { s }$ (see 7.77).

[图像描述] part02_b486008bba2862928fa4d831ad2a846963b534a3fe9522b7edda2bdc9484e690.jpg

两列对照表，比较谱定理与奇异值分解：左列 spectral theorem 只描述自伴算子（F=R 时）或正规算子（F=C 时）、只给出一组规范正交基、证明要分 F=R 与 F=C 两种情形；右列 singular value decomposition 描述任意线性映射、给出定义域与值域两组规范正交向量组、证明与 F 无关。

Sim
Structured table: <table><tr><td rowspan=1 colspan=1>spectral theorem</td>
<td rowspan=1 colspan=1>singular value decomposition</td>
</tr>
<tr><td rowspan=1 colspan=1>describes only self-adjoint operators(when F = R) or normal operators (whenF = C)</td>
<td rowspan=1 colspan=1>describes arbitrary linear maps from aninner product space to a possibly differentinner product space</td>
</tr>
<tr><td rowspan=1 colspan=1>produces a single orthonormal basis</td>
<td rowspan=1 colspan=1>produces two orthonormal lists, one fordomain space and one for range space,that are not necessarily the same evenwhen range space equals domain space</td>
</tr>
<tr><td rowspan=1 colspan=1>different proofs depending on whetherF = R or F = C</td>
<td rowspan=1 colspan=1>same proof works regardless of whether $\mathbf { F } = \mathbf { R } \ \mathrm { o r } \ \mathbf { F } = \mathbf { C }$ </td>
</tr>
</table>

Suppose $T \in { \mathcal { L } } ( V , W )$ , the positive singular values of T are $s _ { 1 } , \ldots , s _ { m }$ , and $e _ { 1 } , \ldots , e _ { m }$ and $f _ { 1 } , \ldots , f _ { m }$ are as in the singular value decomposition 7.70. The orthonormal list $e _ { 1 } , \ldots , e _ { m }$ can be extended to an orthonormal basis $e _ { 1 } , \ldots , e _ { \dim V }$ of V and the orthonormal list $f _ { 1 } , \ldots , f _ { m }$ can be extended to an orthonormal basis $f _ { 1 } , \ldots , f _ { \dim W }$ of W. The formula 7.71 shows that

$$
T e _ { k } = \left\{ { \begin{array} { l l } { { s _ { k } f _ { k } } } & { { \mathrm { i f } } \ 1 \leq k \leq m , } \\
 { 0 } & { { \mathrm { i f } } \ m < k \leq \dim V . } \end{array} } \right.

\end{array} } \right.
$$

Thus the matrix of T with respect to the orthonormal bases $( e _ { 1 } , \dots , e _ { \dim V } )$ and $( f _ { 1 } , \dots , f _ { \dim W } )$ has the simple form

$$
\mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { \dim V } ) , ( f _ { 1 } , \dots , f _ { \dim W } ) ) _ { j , k } = \left\{ \begin{array} { l l } { s _ { k } } & { \mathrm { i f ~ } 1 \leq j = k \leq m , } \\
 { 0 } & { \mathrm { o t h e r w i s e } . } \end{array} \right.
$$

If dim $V = \dim W$ (as happens, for example, if $W = V )$ , then the matrix described in the paragraph above is a diagonal matrix. If we extend the definition of diagonal matrix as follows to apply to matrices that are not necessarily square, then we have proved the wonderful result that every linear map from V to W has a diagonal matrix with respect to appropriate orthonormal bases.



The table below compares the spectral theorem (7.29 and 7.31) with the singular value decomposition (7.70).

The table below compares the spectral theorem (7.29 and 7.31) with the singular value decomposition (7.70).

<table><tr><td rowspan=1 colspan=1>spectral theorem</td>
<td rowspan=1 colspan=1>singular value decomposition</td>
</tr>
<tr><td rowspan=1 colspan=1>describes only self-adjoint operators(when F = R) or normal operators (whenF = C)</td>
<td rowspan=1 colspan=1>describes arbitrary linear maps from aninner product space to a possibly differentinner product space</td>
</tr>
<tr><td rowspan=1 colspan=1>produces a single orthonormal basis</td>
<td rowspan=1 colspan=1>produces two orthonormal lists, one fordomain space and one for range space,that are not necessarily the same evenwhen range space equals domain space</td>
</tr>
<tr><td rowspan=1 colspan=1>different proofs depending on whetherF = R or F = C</td>
<td rowspan=1 colspan=1>same proof works regardless of whether $\mathbf { F } = \mathbf { R } \ \mathrm { o r } \ \mathbf { F } = \mathbf { C }$ </td>
</tr>
</table>

The singular value decomposition gives us a new way to understand the adjoint and the inverse of a linear map. Specifically, the next result shows that given a singular value decomposition of a linear map $T \in { \mathcal { L } } ( V , W )$ , we can obtain the adjoint of T simply by interchanging the roles of the $e \mathrm { { : } } s$ and the $f ^ { \ast } \mathrm { s }$ (see 7.77).

Similarly, we can obtain the pseudoinverse $T ^ { \dagger }$ (see 6.68) of T by interchanging the roles of the $e \mathrm { { : } } s$ and the $f ^ { \ast } \mathrm { s }$ and replacing each positive singular value $s _ { k }$ of $T$ with $1 / s _ { k }$ (see 7.78).
