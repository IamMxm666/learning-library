# LADR4e

> 来源文件：`LADR4e.pdf` ｜ 索引版本：version-3 ｜ 第 5/6 部分

---

## 第 289 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \langle T v , w \rangle = \langle s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + s _ { m } \langle v , e _ { m } \rangle f _ { m } , w \rangle } \\ & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle \langle f _ { 1 } , w \rangle + \cdots + s _ { m } \langle v , e _ { m } \rangle \langle f _ { m } , w \rangle } \\ & { \qquad = \langle v , s _ { 1 } \langle w , f _ { 1 } \rangle e _ { 1 } + \cdots + s _ { m } \langle w , f _ { m } \rangle e _ { m } \ran

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = { \frac { \langle w , f _ { 1 } \rangle } { s _ { 1 } } } e _ { 1 } + \cdots + { \frac { \langle w , f _ { m } \rangle } { s _ { m } } } e _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } w = s _ { 1 } \langle w , f _ { 1 } \rangle e _ { 1 } + \cdots + s _ { m } \langle w , f _ { m } \rangle e _ { m } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { T v = \frac { \langle w , f _ { 1 } \rangle } { s _ { 1 } } T e _ { 1 } + \dots + \frac { \langle w , f _ { m } \rangle } { s _ { m } } T e _ { m } } \\
 & { \quad ~ = \langle w , f _ { 1 } \rangle f _ { 1 } + \dots + \langle w , f _ { m } \rangle f _ { m } } \\
 & { \quad ~ = P _ { \mathrm { r a n g e } T } w , } \end{array}
$$

Recall that the pseudoinverse $T ^ { \dagger }$ in 7.78 below equals the inverse $T ^ { - 1 }$ if $T$ is invertible [see 6.69(a)].



Proof If $v \in V$ and $w \in W$ then

$$
\begin{array} { r l } & { \langle T v , w \rangle = \langle s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + s _ { m } \langle v , e _ { m } \rangle f _ { m } , w \rangle } \\
 & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle \langle f _ { 1 } , w \rangle + \cdots + s _ { m } \langle v , e _ { m } \rangle \langle f _ { m } , w \rangle } \\
 & { \qquad = \langle v , s _ { 1 } \langle w , f _ { 1 } \rangle e _ { 1 } + \cdots + s _ { m } \langle w , f _ { m } \rangle e _ { m } \rangle . } \end{array}
$$

This implies that

$$
T ^ { * } w = s _ { 1 } \langle w , f _ { 1 } \rangle e _ { 1 } + \cdots + s _ { m } \langle w , f _ { m } \rangle e _ { m } ,
$$

proving 7.77.

To prove 7.78, suppose $w \in W .$ Let

$$
v = { \frac { \langle w , f _ { 1 } \rangle } { s _ { 1 } } } e _ { 1 } + \cdots + { \frac { \langle w , f _ { m } \rangle } { s _ { m } } } e _ { m } .
$$

Apply $T$ to both sides of the equation above, getting

$$
\begin{array} { r l } & { T v = \frac { \langle w , f _ { 1 } \rangle } { s _ { 1 } } T e _ { 1 } + \dots + \frac { \langle w , f _ { m } \rangle } { s _ { m } } T e _ { m } } \\
 & { \quad ~ = \langle w , f _ { 1 } \rangle f _ { 1 } + \dots + \langle w , f _ { m } \rangle f _ { m } } \\
 & { \quad ~ = P _ { \mathrm { r a n g e } T } w , } \end{array}
$$

where the second line holds because 7.76 implies that $T e _ { k } = s _ { k } f _ { k }$ if $k = 1 , \dots , m$ and the last line above holds because 7.76 implies that $f _ { 1 } , \ldots , f _ { m }$ spans range $T$ and thus is an orthonormal basis of range $T$ [and hence 6.57(i) applies].

The equation above, the observation that $v \in ( \mathrm { n u l l } T ) ^ { \perp }$ [see Exercise 8(b)], and the definition of $T ^ { \dagger } w$ (see 6.68) show that $v = T ^ { \dagger } w$ , proving 7.78. ■

---

## 第 290 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { 0 } } & { { 0 } } & { { 0 } } & { { - 5 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
f _ { 1 } = \frac { T e _ { 1 } } { 5 } = ( - 1 , 0 , 0 ) \quad \mathrm { a n d } \quad f _ { 2 } = \frac { T e _ { 2 } } { \sqrt { 2 } } = ( 0 , 0 , 1 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
e _ { 1 } = ( 0 , 0 , 0 , 1 ) \quad \mathrm { a n d } \quad e _ { 2 } = \left( { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } , 0 , 0 \right)
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = 5 \langle v , e _ { 1 } \rangle f _ { 1 } + \sqrt { 2 } \langle v , e _ { 2 } \rangle f _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = 5 \langle v , e _ { 1 } \rangle f _ { 1 } + \sqrt { 2 } \langle v , e _ { 2 } \rangle f _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 2 5 } } \end{array} \right) ,
$$

7.79 example: finding a singular value decomposition

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } , \mathbf { F } ^ { 3 } )$ by $T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } ) = ( - 5 x _ { 4 } , 0 , x _ { 1 } + x _ { 2 } )$ . We want to find a singular value decomposition of T. The matrix of $T$ (with respect to the standard bases) is

$$
\left( \begin{array} { c c c c } { { 0 } } & { { 0 } } & { { 0 } } & { { - 5 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \end{array} \right) .

$$

Thus, as discussed in Example 7.67, the matrix of $T ^ { * } T$ is

$$
\left( \begin{array} { c c c c } { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 2 5 } } \end{array} \right) ,
$$

and the positive eigenvalues of $T ^ { * } T$ are 25, 2, with dim $E ( 2 5 , T ^ { * } T ) = 1$ and dim $E ( 2 , T ^ { * } T ) = 1$ .

Hence the positive singular values of $T$ are $5 , { \sqrt { 2 } }$

Thus to find a singular value decomposition of $T$ , we must find an orthonormal list $e _ { 1 } , e _ { 2 }$ in $\mathbf { F } ^ { 4 }$ and an orthonormal list $f _ { 1 } , f _ { 2 }$ in $\mathbf { F } ^ { 3 }$ such that

$$
T v = 5 \langle v , e _ { 1 } \rangle f _ { 1 } + \sqrt { 2 } \langle v , e _ { 2 } \rangle f _ { 2 }
$$

for all $v \in \mathbf { F } ^ { 4 }$

An orthonormal basis of $E ( 2 5 , T ^ { * } T )$ is the vector $( 0 , 0 , 0 , 1 )$ ; an orthonormal basis of $E ( 2 , T ^ { * } T )$ is the vector $\textstyle { \left( { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } , 0 , 0 \right) }$ .

Thus, following the proof of 7.70 we take

$$
e _ { 1 } = ( 0 , 0 , 0 , 1 ) \quad \mathrm { a n d } \quad e _ { 2 } = \left( { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } , 0 , 0 \right)
$$

and

$$
f _ { 1 } = \frac { T e _ { 1 } } { 5 } = ( - 1 , 0 , 0 ) \quad \mathrm { a n d } \quad f _ { 2 } = \frac { T e _ { 2 } } { \sqrt { 2 } } = ( 0 , 0 , 1 ) .
$$

Then, as expected, we see that $e _ { 1 } , e _ { 2 }$ is an orthonormal list in $\mathbf { F } ^ { 4 }$ and $f _ { 1 } , f _ { 2 }$ is an orthonormal list in $\mathbf { F } ^ { 3 }$ and

$$
T v = 5 \langle v , e _ { 1 } \rangle f _ { 1 } + \sqrt { 2 } \langle v , e _ { 2 } \rangle f _ { 2 }
$$

for all $v \in \mathbf { F } ^ { 4 }$ . Thus we have found a singular value decomposition of $T .$

The next result translates the singular value decomposition from the context of linear maps to the context of matrices.

Thus we have found a singular value decomposition of $T .$

The next result translates the singular value decomposition from the context of linear maps to the context of matrices. Specifically, the following result gives a factorization of an arbitrary matrix as the product of three nice matrices. The proof gives an explicit construction of these three matrices in terms of the singular value decomposition.

In the next result, the phrase “orthonormal columns" should be interpreted to mean that the columns are orthonormal with respect to the standard Euclidean inner product.

---

## 第 291 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = B D C ^ { * } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A C C ^ { * } = B D C ^ { * } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( A C - B D ) u _ { k } = A e _ { k } - B ( s _ { k } u _ { k } ) = s _ { k } f _ { k } - s _ { k } f _ { k } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = B D C ^ { * } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
m ( p + m + n )
$$

7.80 matrix version of SVD

Suppose A is a p-by-n matrix of rank $m \geq 1$ . Then there exist a p-by-m matrix B with orthonormal columns, an m-by-m diagonal matrix D with positive numbers on the diagonal, and an n-by-m matrix C with orthonormal columns such that

$$
A = B D C ^ { * } .
$$

Proof Let $T \colon \mathbf { F } ^ { n } \to \mathbf { \mu } \mathbf { F } ^ { p }$ be the linear map whose matrix with respect to the standard bases equals A. Then dim range $T = m$ (by 3.78).

Let

7.81

$$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

be a singular value decomposition of T. Let

B = the p-by-m matrix whose columns are $f _ { 1 } , \ldots , f _ { m } .$

D = the m-by-m diagonal matrix whose diagonal entries are $s _ { 1 } , \ldots , s _ { m }$

C = the n-by-m matrix whose columns are $e _ { 1 } , \ldots , e _ { m }$

Let $u _ { 1 } , \ldots , u _ { m }$ denote the standard basis of $\mathbf { F } ^ { m } .$ If $k \in \{ 1 , \ldots , m \}$ then

$$
( A C - B D ) u _ { k } = A e _ { k } - B ( s _ { k } u _ { k } ) = s _ { k } f _ { k } - s _ { k } f _ { k } = 0 .
$$

Thus $A C = B D$

Multiply both sides of this last equation by $C ^ { * }$ (the conjugate transpose of C) on the right to get

$$
A C C ^ { * } = B D C ^ { * } .

$$

Note that the rows of $C ^ { * }$ are the complex conjugates of $e _ { 1 } , \ldots , e _ { m } .$ Thus if $k \in \{ 1 , \ldots , m \}$ , then the definition of matrix multiplication shows that $C ^ { * } e _ { k } = u _ { k }$ hence $C C ^ { * } e _ { k } = e _ { k }$ . Thus $A C C ^ { * } v = A v$ for all $v \in { \mathrm { s p a n } } ( e _ { 1 } , \ldots , e _ { m } )$

If $v \in ( \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) ) ^ { \perp }$ , then $A v = 0$ (as follows from 7.81) and $C ^ { * } v = 0$ (as follows from the definition of matrix multiplication). Hence $A C C ^ { * } v = A v$ for all $v \in ( \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) ) ^ { \perp }$

Because $A C C ^ { * }$ and A agree on span $( e _ { 1 } , \ldots , e _ { m } )$ and on $( \operatorname { s p a n } ( e _ { 1 } , \dots , e _ { m } ) ) ^ { \perp }$ we conclude that $A C C ^ { * } = A$ .

Thus the displayed equation above becomes

$$
A = B D C ^ { * } ,
$$

as desired.

Note that the matrix A in the result above has pn entries. In comparison, the matrices B, D, and C above have a total of

$$
m ( p + m + n )
$$

entries. Thus if p and n are large numbers and the rank m is considerably less than p and n, then the number of entries that must be stored on a computer to represent A is considerably less than pn.

---

## 第 292 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T T ^ { * } w = s _ { 1 } ^ { 2 } \langle w , f _ { 1 } \rangle f _ { 1 } + \cdots + s _ { m } ^ { \ 2 } \langle w , f _ { m } \rangle f _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| = 1 \right\} = [ s _ { n } , s _ { 1 } ] .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s w \quad { \mathrm { a n d } } \quad T ^ { * } w = s v .
$$

Exercises 7E

1 Suppose $T \in { \mathcal { L } } ( V , W )$ . Show that $T = 0$ if and only if all singular values of T are 0.

2 Suppose $T \in { \mathcal { L } } ( V , W )$ and $s > 0$ . Prove that s is a singular value of T if and only if there exist nonzero vectors $v \in V$ and $w \in W$ such that

$$
T v = s w \quad { \mathrm { a n d } } \quad T ^ { * } w = s v .
$$

The vectors v, w satisfying both equations above are called a Schmidt pair.

Erhard Schmidt introduced the concept of singular values in 1907.

3 Give an example of $T \in { \mathcal { L } } ( C ^ { 2 } )$ such that 0 is the only eigenvalue of T and the singular values of T are 5, 0.

4 Suppose that $T \in \mathcal { L } ( V , W ) , s _ { 1 }$ is the largest singular value of T, and $s _ { n }$ is the smallest singular value of T. Prove that

$$
\left\{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| = 1 \right\} = [ s _ { n } , s _ { 1 } ] .
$$

5 Suppose $T \in { \mathcal { L } } ( C ^ { 2 } )$ is defined by $T ( x , y ) = ( - 4 y , x )$ . Find the singular values of T.

Find the singular values of T.

6 Find the singular values of the differentiation operator $D \in \mathcal { L } ( \mathcal { P } _ { 2 } ( \mathbf { R } ) )$ defined by $\begin{array} { r } { D p = p ^ { \prime } . } \end{array}$ , where the inner product on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ is as in Example 6.34.

7 Suppose that $T \in { \mathcal { L } } ( V )$ is self-adjoint or that ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ is normal. Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ be the eigenvalues of T, each included in this list as many times as the dimension of the corresponding eigenspace. Show that the singular values of T are $| \lambda _ { 1 } | , \ldots , | \lambda _ { n } | .$ , after these numbers have been sorted into decreasing order.

8 Suppose $T \in { \mathcal { L } } ( V , W )$ .

8 Suppose $T \in { \mathcal { L } } ( V , W )$ . Suppose $s _ { 1 } \geq s _ { 2 } \geq \cdots \geq s _ { m } > 0$ and $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list in V and $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal list in W such that

$$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

for every $v \in V .$

(a) Prove that $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal basis of range T.

(b) Prove that $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal basis of $( \mathrm { n u l l } T ) ^ { \perp }$

(c) Prove that $s _ { 1 } , \ldots , s _ { m }$ are the positive singular values of $T .$

(d) Prove that if $k \in \{ 1 , \ldots , m \}$ , then $e _ { k }$ is an eigenvector of $T ^ { * } T$ with corresponding eigenvalue $s _ { k } ^ { 2 } .$

(e) Prove that

$$
T T ^ { * } w = s _ { 1 } ^ { 2 } \langle w , f _ { 1 } \rangle f _ { 1 } + \cdots + s _ { m } ^ { \ 2 } \langle w , f _ { m } \rangle f _ { m }
$$

for all $w \in W$

---

## 第 293 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { 1 } { s _ { n } } } , \ldots , { \frac { 1 } { s _ { 1 } } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle T v _ { 1 } , v _ { 1 } \rangle + \dots + \langle T v _ { n } , v _ { n } \rangle = s _ { 1 } + \dots + s _ { n } .
$$

9 Suppose $T \in { \mathcal { L } } ( V , W )$ . Show that T and $T ^ { * }$ have the same positive singular values.

10 Suppose $T \in { \mathcal { L } } ( V , W )$ has singular values $s _ { 1 } , \ldots , s _ { n }$ . Prove that if T is an invertible linear map, then $T ^ { - 1 }$ has singular values

$$
{ \frac { 1 } { s _ { n } } } , \ldots , { \frac { 1 } { s _ { 1 } } } .
$$

11 Suppose that $T \in { \mathcal { L } } ( V , W )$ and $v _ { 1 } , \ldots , v _ { n }$ is an orthonormal basis of V. Let $s _ { 1 } , \ldots , s _ { n }$ denote the singular values of T.

(a) Prove that $\| T v _ { 1 } \| ^ { 2 } + \cdots + \| T v _ { n } \| ^ { 2 } = s _ { 1 } ^ { 2 } + \cdots + s _ { n } ^ { 2 } .$

(b) Prove that if $W = V$ and T is a positive operator, then

$$
\langle T v _ { 1 } , v _ { 1 } \rangle + \dots + \langle T v _ { n } , v _ { n } \rangle = s _ { 1 } + \dots + s _ { n } .
$$

See the comment after Exercise 5 in Section 7A.

$$

See the comment after Exercise 5 in Section 7A.

(a) Give an example of a finite-dimensional vector space and an operator T on it such that the singular values of $T ^ { 2 }$ do not equal the squares of the singular values of T.

(b) Suppose $T \in { \mathcal { L } } ( V )$ is normal. Prove that the singular values of $T ^ { 2 }$ equal the squares of the singular values of T.

13 Suppose $T _ { 1 } , T _ { 2 } \in { \mathcal { L } } ( V )$ . Prove that $T _ { 1 }$ and $T _ { 2 }$ have the same singular values if and only if there exist unitary operators $S _ { 1 } , S _ { 2 } \in { \mathcal { L } } ( V )$ such that $T _ { 1 } = S _ { 1 } T _ { 2 } S _ { 2 }$

14 Suppose $T \in { \mathcal { L } } ( V , W )$ .

Let $s _ { n }$ denote the smallest singular value of T. Prove that $s _ { n } \| v \| \leq \| T v \|$ for every $v \in V .$

15 Suppose $T \in { \mathcal { L } } ( V )$ and $s _ { 1 } \geq \cdots \geq s _ { n }$ are the singular values of T. Prove that if λ is an eigenvalue of $T ,$ then $s _ { 1 } \geq | \lambda | \geq s _ { n }$

16 Suppose $T \in { \mathcal { L } } ( V , W )$ . Prove that $\left( T ^ { * } \right) ^ { \dagger } = \left( T ^ { \dagger } \right) ^ { * } .$

Compare the result in this exercise to the analogous result for invertible linear maps [see $7 . 5 ( f ) ]$

17 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that T is self-adjoint if and only if $T ^ { \dagger }$ is selfadjoint.

Matrices unfold Singular values gleam like stars Order in chaos shines

—written by ChatGPT with input haiku about SVD

---

## 第 294 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| T v \| ^ { 2 } = s _ { 1 } ^ { 2 } \big | \langle v , e _ { 1 } \rangle \big | ^ { 2 } + \cdots + s _ { m } ^ { 2 } \big | \langle v , e _ { m } \rangle \big | ^ { 2 } } \\
 & { \qquad \leq s _ { 1 } ^ { 2 } \Big ( \big | \langle v , e _ { 1 } \rangle \big | ^ { 2 } + \cdots + \big | \langle v , e _ { m } \rangle \big | ^ { 2 } \Big ) } \\
 & { \qquad \leq s _ { 1 } ^ { 2 } \| v \| ^ { 2 } , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { m a x } \{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = s _ { 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v \| \leq s _ { 1 } { \mathrm { ~ f o r ~ a l l ~ } } v \in V { \mathrm { ~ w i t h ~ } } \| v \| \leq 1 .
$$

7F Consequences of Singular Value Decomposition

Norms of Linear Maps

The singular value decomposition leads to the following upper bound for ∥Tvl.



Proof Let $s _ { 1 } , \ldots , s _ { m }$ denote the positive singular values of $T _ { \ast }$ and let $e _ { 1 } , \ldots , e _ { m }$ be an orthonormal list in V and $f _ { 1 } , \ldots , f _ { m }$ be

For a lower bound on ∥Tv|, look at Exercise 14 in Section 7E.

an orthonormal list in W that provide a singular value decomposition of T. Thus

7.83

$$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

for all $v \in V .$ Hence if $v \in V$ then

$$
\begin{array} { r l } & { \| T v \| ^ { 2 } = s _ { 1 } ^ { 2 } \big | \langle v , e _ { 1 } \rangle \big | ^ { 2 } + \cdots + s _ { m } ^ { 2 } \big | \langle v , e _ { m } \rangle \big | ^ { 2 } } \\
 & { \qquad \leq s _ { 1 } ^ { 2 } \Big ( \big | \langle v , e _ { 1 } \rangle \big | ^ { 2 } + \cdots + \big | \langle v , e _ { m } \rangle \big | ^ { 2 } \Big ) } \\
 & { \qquad \leq s _ { 1 } ^ { 2 } \| v \| ^ { 2 } , } \end{array}
$$

where the last inequality follows from Bessel's inequality (6.26).

Taking square roots of both sides of the inequality above shows that $\| T v \| \leq s _ { 1 } \| v \|$ , as desired.■

Suppose $T \in { \mathcal { L } } ( V , W )$ and $s _ { 1 }$ is the largest singular value of T. The result above shows that

7.84

$$
\| T v \| \leq s _ { 1 } { \mathrm { ~ f o r ~ a l l ~ } } v \in V { \mathrm { ~ w i t h ~ } } \| v \| \leq 1 .
$$

Taking $v = e _ { 1 }$ in 7.83 shows that $T e _ { 1 } = s _ { 1 } f _ { 1 }$ . Because $\| f _ { 1 } \| = 1$ , this implies that $\| T e _ { 1 } \| = s _ { 1 }$ . Thus because $\| e _ { 1 } \| = 1$ , the inequality in 7.84 leads to the equation

7.85

$$
\operatorname* { m a x } \{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = s _ { 1 } .
$$

The equation above is the motivation for the following definition, which defines the norm of T to be the left side of the equation above without needing to refer to singular values or the singular value decomposition.

---

## 第 295 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| \lambda T \| = \operatorname* { m a x } \bigr \{ \| \lambda T v \| : v \in V \mathrm { ~ a n d ~ } \| v \| \le 1 \bigr \} } \\
 & { \qquad = | \lambda | \operatorname* { m a x } \bigr \{ \| T v \| : v \in V \mathrm { ~ a n d ~ } \| v \| \le 1 \bigr \} } \\
 & { \qquad = | \lambda | \| T \| . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| S + T \| = \left\| ( S + T ) v \right\| = \| S v + T v \| \leq \| S v \| + \| T v \| \leq \| S \| + \| T \| ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T u = \left\| u \right\| T \bigg ( \frac { u } { \left\| u \right\| } \bigg ) = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u \neq 0 ,
$$

In general, the maximum of an infinite set of nonnegative numbers need not exist. However, the discussion before 7.86 shows that the maximum in the definition of the norm of a linear map T from V to W does indeed exist (and equals the largest singular value of T).

We now have two different uses of the word norm and the notation ·∥. Our first use of this notation was in connection with an inner product on V, when we defined $\| v \| = \sqrt { \langle v , v \rangle }$ for each $v \in V .$ Our second use of the norm notation and terminology is with the definition we just made of $\lVert \boldsymbol { T } \rVert$ for $T \in { \mathcal { L } } ( V , W )$ . The norm ∥T∥ for $T \in { \mathcal { L } } ( V , W )$ does not usually come from taking an inner product of T with itself (see Exercise 21). You should be able to tell from the context and from the symbols used which meaning of the norm is intended.

The properties of the norm on ${ \mathcal { L } } ( V , W )$ listed below look identical to properties of the norm on an inner product space (see 6.9 and 6.17). The inequality in (d) is called the triangle inequality, thus using the same terminology that we used for the norm on V. For the reverse triangle inequality, see Exercise 1.

(a) Because $\| T v \| \geq 0$ for every $v \in V ,$ the definition of ∥T∥ implies that $\| T \| \geq 0$

(b) Suppose $\| T \| = 0 .$ Thus $T v = 0$ for all $v \in V$ with $\| v \| \leq 1$ . If $u \in V$ with

$$
u \neq 0 ,
$$

$$
T u = \left\| u \right\| T \bigg ( \frac { u } { \left\| u \right\| } \bigg ) = 0 ,
$$

where the last equality holds because $u / \| u \|$ has norm 1. Because $T u = 0$ for all $u \in V ,$ we have $T = 0$

Conversely, if $T = 0$ then $T v = 0$ for all $v \in V$ and hence $\| T \| = 0 .$

(c) Suppose $\lambda \in \mathbf { F } .$ Then

$$
\begin{array} { r l } & { \| \lambda T \| = \operatorname* { m a x } \bigr \{ \| \lambda T v \| : v \in V \mathrm { ~ a n d ~ } \| v \| \le 1 \bigr \} } \\
 & { \qquad = | \lambda | \operatorname* { m a x } \bigr \{ \| T v \| : v \in V \mathrm { ~ a n d ~ } \| v \| \le 1 \bigr \} } \\
 & { \qquad = | \lambda | \| T \| . }

\end{array}
$$

(d) Suppose $S \in { \mathcal { L } } ( V , W )$ . The definition of $\| S + T \|$ implies that there exists $v \in V$ such that $\| v \| \leq 1$ and $\| S + T \| = \left\| ( S + T ) v \right\|$ .Now

$$
\| S + T \| = \left\| ( S + T ) v \right\| = \| S v + T v \| \leq \| S v \| + \| T v \| \leq \| S \| + \| T \| ,
$$

completing the proof of (d).

---

## 第 296 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\Big \| T \Big ( \frac { v } { \| v \| } \Big ) \Big \| \leq \| T \| ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v \| \leq \| T \| \| v \| .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v \| \leq c
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| u \| = \left. { \frac { v } { \| v \| } } \right. = 1 \quad { \mathrm { a n d } } \quad \| T u \| = \left. T { \Big ( } { \frac { v } { \| v \| } } { \Big ) } \right. = { \frac { \| T v \| } { \| v \| } } \geq \| T v \| .
$$

For S, $T \in { \mathcal { L } } ( V , W )$ , the quantity $\| S - T \|$ is often called the distance between S and T. Informally, think of the condition that $\| S - T \|$ is a small number as meaning that S and T are close together. For example, Exercise 9 asserts that for every $T \in { \mathcal { L } } ( V )$ , there is an invertible operator as close to T as we wish.



Proof

(a) See 7.85.

(b) Let $v \in V$ be such that $0 < \| v \| \leq 1$ . Let $u = v / \| v \|$ .Then

$$
\| u \| = \left. { \frac { v } { \| v \| } } \right. = 1 \quad { \mathrm { a n d } } \quad \| T u \| = \left. T { \Big ( } { \frac { v } { \| v \| } } { \Big ) } \right. = { \frac { \| T v \| } { \| v \| } } \geq \| T v \| .
$$

Thus when finding the maximum of ∥Tv| with ∥v| $\leq 1$ , we can restrict attention to vectors in V with norm 1, proving (b).

$$

Thus when finding the maximum of ∥Tv| with ∥v| $\leq 1$ , we can restrict attention to vectors in V with norm 1, proving (b).

(c) Suppose $v \in V$ and $v \neq 0$ Then the definition of $\lVert \boldsymbol { T } \rVert$ implies that

$$
\Big \| T \Big ( \frac { v } { \| v \| } \Big ) \Big \| \leq \| T \| ,
$$

which implies that

7.89

$$
\| T v \| \leq \| T \| \| v \| .
$$

Now suppose $c \geq 0$ and $\| T v \| \leq c \| v \|$ for all $v \in V .$ This implies that

$$
\| T v \| \leq c
$$

for all $v \in V$ with $\| v \| \leq 1$ . Taking the maximum of the left side of the inequality above over all $v \in V$ with $\| v \| \leq 1$ shows that $\| T \| \leq c$ Thus $\lVert \boldsymbol { T } \rVert$ is the smallest number c such that $\| T v \| \leq c \| v \|$ for all $v \in V .$ ■

When working with norms of linear maps, you will probably frequently use the inequality 7.89.

For computing an approximation of the norm of a linear map $T$ given the matrix of $T$ with respect to some orthonormal bases, 7.88(a) is likely to be most useful. The matrix of $T ^ { * } T$ is quickly computable from matrix multiplication.

The matrix of $T ^ { * } T$ is quickly computable from matrix multiplication. Then a computer can be asked to find an approximation for the largest eigenvalue of $T ^ { * } T$ (excellent numerical algorithms exist for this purpose). Then taking the square root and using 7.88(a) gives an approximation for the norm of T (which usually cannot be computed exactly).

---

## 第 297 页

Section 7F  Consequences of Singular Value Decomposition    283

   You should verify all assertions in the example below.

 7.90  example: norms
• If 𝐼denotes the usual identity operator on 𝑉, then ‖𝐼‖ = 1.
• If 𝑇∈ℒ(𝐅𝑛) and the matrix of 𝑇with respect to the standard basis of 𝐅𝑛
   consists of all 1’s, then ‖𝑇‖ = 𝑛.
• If 𝑇∈ℒ(𝑉) and 𝑉has an orthonormal basis consisting of eigenvectors of
  𝑇with corresponding eigenvalues 𝜆1, … , 𝜆𝑛, then ‖𝑇‖ is the maximum of the
  numbers |𝜆1|, … , |𝜆𝑛|.
• Suppose 𝑇∈ℒ(𝐑5) is the operator whose matrix (with respect to the stan-
  dard basis) is the 5-by-5 matrix whose entry in row 𝑗, column 𝑘is 1/(𝑗2 + 𝑘).
  Standard mathematical software shows that the largest singular value of 𝑇is
  approximately 0.8 and the smallest singular value of 𝑇is approximately 10−6.
  Thus ‖𝑇‖ ≈0.8 and (using Exercise 10 in Section 7E) ∥𝑇−1∥≈106. It is not
   possible to find exact formulas for these norms.
  A linear map and its adjoint have the same norm, as shown by the next result.

It is not
   possible to find exact formulas for these norms.
  A linear map and its adjoint have the same norm, as shown by the next result.

  7.91  norm of the adjoint

 Suppose 𝑇∈ℒ(𝑉, 𝑊). Then ∥𝑇∗∥= ‖𝑇‖.

Proof  Suppose 𝑤∈𝑊. Then
    ∥𝑇∗𝑤∥2 = ⟨𝑇∗𝑤, 𝑇∗𝑤⟩= ⟨𝑇𝑇∗𝑤, 𝑤⟩≤∥𝑇𝑇∗𝑤∥‖𝑤‖ ≤‖𝑇‖ ∥𝑇∗𝑤∥‖𝑤‖.
The inequality above implies that
                      ∥𝑇∗𝑤∥≤‖𝑇‖ ‖𝑤‖,
which along with 7.88(c) implies that ∥𝑇∗∥≤‖𝑇‖.
   Replacing 𝑇with 𝑇∗in the inequality ∥𝑇∗∥≤‖𝑇‖ and then using the equation
(𝑇∗)∗= 𝑇shows that ‖𝑇‖ ≤∥𝑇∗∥. Thus ∥𝑇∗∥= ‖𝑇‖, as desired.

Thus ∥𝑇∗∥= ‖𝑇‖, as desired.

   You may want to construct an alternative proof of the result above using
Exercise 9 in Section 7E, which asserts that a linear map and its adjoint have the
same positive singular values.

Approximation by Linear Maps with Lower-Dimensional Range
The next result is a spectacular application of the singular value decomposition.
It says that to best approximate a linear map by a linear map whose range has
dimension at most 𝑘, chop off the singular value decomposition after the first
𝑘terms. Specifically, the linear map 𝑇𝑘in the next result has the property that
dim range 𝑇𝑘= 𝑘and 𝑇𝑘minimizes the distance to 𝑇among all linear maps with
range of dimension at most 𝑘. This result leads to algorithms for compressing
huge matrices while preserving their most important information.

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 298 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } S e _ { 1 } + \cdots + a _ { k + 1 } S e _ { k + 1 } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T - S \| \geq s _ { k + 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \left\| { ( T - T _ { k } ) v } \right\| ^ { 2 } = \left\| { s _ { k + 1 } \langle v , e _ { k + 1 } \rangle f _ { k + 1 } + \cdots + s _ { m } \langle v , e _ { m } \rangle f _ { m } } \right\| ^ { 2 } } \\ & { \qquad = { s _ { k + 1 } } ^ { 2 } \left| { \langle v , e _ { k + 1 } \rangle } \right| ^ { 2 } + \cdots + { s _ { m } } ^ { 2 } \left| { \langle v , e _ { m } \rangle } \right| ^ { 2 } } \\ & { \qquad \leq { s _ { k + 1 } } ^ { 2 } \Big ( \left| { \langle v

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l r } & { } & { \left\| ( T - S ) ( a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } ) \right\| ^ { 2 } = \left\| T ( a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } ) \right\| ^ { 2 } } \\ & { } & { ~ = \| s _ { 1 } a _ { 1 } f _ { 1 } + \cdots + s _ { k + 1 } a _ { k + 1 } f _ { k + 1 } \| ^ { 2 } } \\ & { } & { ~ = s _ { 1 } ^ { 2 } | a _ { 1 } | ^ { 2 } + \cdots + s _ { k + 1 } ^ { 2 } | a _ { k + 1 } | ^ { 2 } } \\ & { } & { ~ \geq s _ { k + 1 } ^ {

Proof If $v \in V$ then

$$
\begin{array} { r l } & { \left\| { ( T - T _ { k } ) v } \right\| ^ { 2 } = \left\| { s _ { k + 1 } \langle v , e _ { k + 1 } \rangle f _ { k + 1 } + \cdots + s _ { m } \langle v , e _ { m } \rangle f _ { m } } \right\| ^ { 2 } } \\
 & { \qquad = { s _ { k + 1 } } ^ { 2 } \left| { \langle v , e _ { k + 1 } \rangle } \right| ^ { 2 } + \cdots + { s _ { m } } ^ { 2 } \left| { \langle v , e _ { m } \rangle } \right| ^ { 2 } } \\
 & { \qquad \leq { s _ { k + 1 } } ^ { 2 } \Big ( \left| { \langle v , e _ { k + 1 } \rangle } \right| ^ { 2 } + \cdots + \left| { \langle v , e _ { m } \rangle } \right| ^ { 2 } \Big ) } \\
 & { \qquad \leq { s _ { k + 1 } } ^ { 2 } \left\| { v } \right\| ^ { 2 } . } \end{array}
$$

Thus $\lVert \boldsymbol { T } - \boldsymbol { T } _ { k } \rVert \leq s _ { k + 1 }$ .

\end{array}
$$

Thus $\lVert \boldsymbol { T } - \boldsymbol { T } _ { k } \rVert \leq s _ { k + 1 }$ . The equation $( T - T _ { k } ) e _ { k + 1 } = s _ { k + 1 } f _ { k + 1 }$ now shows that $\lVert \boldsymbol { T } - \boldsymbol { T } _ { k } \rVert = s _ { k + 1 }$

Suppose $S \in { \mathcal { L } } ( V , W )$ and dim range $S \leq k$ Thus $S e _ { 1 } , \ldots , S e _ { k + 1 }$ , which is a list of length $k + 1$ , is linearly dependent. Hence there exist $a _ { 1 } , \ldots , a _ { k + 1 } \in \mathbf { F }$ , not all 0, such that

$$
a _ { 1 } S e _ { 1 } + \cdots + a _ { k + 1 } S e _ { k + 1 } = 0 .
$$

Now $a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } \neq 0$ because $a _ { 1 } , \ldots , a _ { k + 1 }$ are not all 0.

We have

$$
\begin{array} { r l r } & { } & { \left\| ( T - S ) ( a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } ) \right\| ^ { 2 } = \left\| T ( a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } ) \right\| ^ { 2 } } \\
 & { } & { ~ = \| s _ { 1 } a _ { 1 } f _ { 1 } + \cdots + s _ { k + 1 } a _ { k + 1 } f _ { k + 1 } \| ^ { 2 } } \\
 & { } & { ~ = s _ { 1 } ^ { 2 } | a _ { 1 } | ^ { 2 } + \cdots + s _ { k + 1 } ^ { 2 } | a _ { k + 1 } | ^ { 2 } } \\
 & { } & { ~ \geq s _ { k + 1 } ^ { 2 } \big ( | a _ { 1 } | ^ { 2 } + \cdots + | a _ { k + 1 } | ^ { 2 } \big ) } \\
 & { } & { ~ = s _ { k + 1 } ^ { 2 } \| a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } \| ^ { 2 } . }

\end{array}
$$

Because $a _ { 1 } e _ { 1 } + \cdots + a _ { k + 1 } e _ { k + 1 } \neq 0$ , the inequality above implies that

$$
\| T - S \| \geq s _ { k + 1 } .
$$

Thus $S = T _ { k }$ minimizes $\| T - S \|$ among $S \in { \mathcal { L } } ( V , W )$ with dim range $S \leq k .$ ■

For other examples of the use of the singular value decomposition in best approximation, see Exercise 22, which finds a subspace of given dimension on which the restriction of a linear map is as small as possible, and Exercise 27, which finds a unitary operator that is as close as possible to a given operator.

---

## 第 299 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
= { \bigg ( } { \frac { z } { | z | } } { \bigg ) } { \sqrt { \overline { { z } } z } } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T = S \sqrt { T ^ { * } T }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
z = { \bigg ( } { \frac { z } { | z | } } { \bigg ) } | z |
$$

Polar Decomposition

Recall our discussion before 7.54 of the analogy between complex numbers z with $| z | = 1$ and unitary operators. Continuing with this analogy, note that every complex number z except 0 can be written in the form

$$
z = { \bigg ( } { \frac { z } { | z | } } { \bigg ) } | z |
$$

$$
= { \bigg ( } { \frac { z } { | z | } } { \bigg ) } { \sqrt { \overline { { z } } z } } ,
$$

where the first factor, namely, $z / | z |$ , has absolute value 1.

Our analogy leads us to guess that every operator $T \in { \mathcal { L } } ( V )$ can be written as a unitary operator times $\sqrt { T ^ { * } T }$ . That guess is indeed correct. The corresponding result is called the polar decomposition, which gives a beautiful description of an arbitrary operator on V.

Note that if $T \in { \mathcal { L } } ( V )$ , then $T ^ { * } T$ is a positive operator [as was shown in 7.64(a)]. Thus the operator $\sqrt { T ^ { * } T }$ makes sense and is well defined as a positive operator on V.

The polar decomposition that we are about to state and prove says that every operator on V is the product of a unitary operator and a positive operator. Thus we can write an arbitrary operator on V as the product of two nice operators, each of which comes from a class that we can completely describe and that we understand reasonably well. The unitary operators are described by $7 .

Thus we can write an arbitrary operator on V as the product of two nice operators, each of which comes from a class that we can completely describe and that we understand reasonably well. The unitary operators are described by $7 . 5 5 \mathrm { i f } \mathbf { F } = \mathbf { C }$ the positive operators are described by the real and complex spectral theorems (7.29 and 7.31).

Specifically, consider the case ${ \bf F } = { \bf C }$ , and suppose

$$
T = S \sqrt { T ^ { * } T }
$$

is a polar decomposition of an operator $T \in { \mathcal { L } } ( V )$ , where S is a unitary operator. Then there is an orthonormal basis of V with respect to which S has a diagonal matrix, and there is an orthonormal basis of V with respect to which $\sqrt { T ^ { * } T }$ has a diagonal matrix. Warning: There may not exist an orthonormal basis that simultaneously puts the matrices of both S and $\sqrt { T ^ { * } T }$ into these nice diagonal forms—S may require one orthonormal basis and $\sqrt { T ^ { * } T }$ may require a different orthonormal basis.

However (still assuming that ${ \bf { F } } = { \bf { C } } )$ , if T is normal, then an orthonormal basis of V can be chosen such that both S and $\sqrt { T ^ { * } T }$ have diagonal matrices with respect to this basis—see Exercise 31.

The converse is also true: If $T \in { \mathcal { L } } ( V )$ and $T = S \sqrt { T ^ { * } T }$ for some unitary operator $S \in { \mathcal { L } } ( V )$ such that S and $\sqrt { T ^ { * } T }$ both have diagonal matrices with respect to the same orthonormal basis of V, then T is normal. This holds because T then has a diagonal matrix with respect to this same orthonormal basis, which implies that T is normal [by the equivalence of (c) and (a) in 7.31].

---

## 第 300 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v = \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sqrt { T ^ { * } T } v = s _ { 1 } \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle e _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { * } T v = s _ { 1 } ^ { 2 } \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } ^ { \ 2 } \langle v , e _ { m } \rangle e _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { S \sqrt { T ^ { * } T } v = S ( s _ { 1 } \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle e _ { m } ) } \\
 & { } \\
 & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m } } \\
 & { } \\
 & { \qquad = T v , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| S v \| ^ { 2 } = \| \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n } \| ^ { 2 } } \\
 & { \qquad = | \langle v , e _ { 1 } \rangle | ^ { 2 } + \cdots + | \langle v , e _ { n } \rangle | ^ { 2 } } \\
 & { \qquad = \| v \| ^ { 2 } . } \end{array}
$$

The polar decomposition below is valid on both real and complex inner product spaces and for all operators on those spaces.



Proof Let $s _ { 1 } , \ldots , s _ { m }$ be the positive singular values of $T$ , and let $e _ { 1 } , \ldots , e _ { m }$ and $f _ { 1 } , \ldots , f _ { m }$ be orthonormal lists in V such that

$$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m }
$$

for every $v \in V .$ Extend $e _ { 1 } , \ldots , e _ { m }$ and $f _ { 1 } , \ldots , f _ { m }$ to orthonormal bases $e _ { 1 } , \ldots , e _ { n }$ and $f _ { 1 } , \ldots , f _ { n }$ of V.

Define $S \in { \mathcal { L } } ( V )$ by

$$
S v = \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n }
$$

for each $v \in V .$ Then

$$
\begin{array} { r l } & { \| S v \| ^ { 2 } = \| \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v ,

e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n } \| ^ { 2 } } \\
 & { \qquad = | \langle v , e _ { 1 } \rangle | ^ { 2 } + \cdots + | \langle v , e _ { n } \rangle | ^ { 2 } } \\
 & { \qquad = \| v \| ^ { 2 } . } \end{array}
$$

Thus S is a unitary operator.

Applying $T ^ { * }$ to both sides of 7.94 and then using the formula for $T ^ { * }$ given by 7.77 shows that

$$
T ^ { * } T v = s _ { 1 } ^ { 2 } \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } ^ { \ 2 } \langle v , e _ { m } \rangle e _ { m }
$$

for every $v \in V .$ Thus if $v \in V ,$ then

$$
\sqrt { T ^ { * } T } v = s _ { 1 } \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle e _ { m }
$$

because the operator that sends v to the right side of the equation above is a positive operator whose square equals $T ^ { * } T$ Now

$$
\begin{array} { r l } & { S \sqrt { T ^ { * } T } v = S ( s _ { 1 } \langle v ,

e _ { 1 } \rangle e _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle e _ { m } ) } \\
 & { } \\
 & { \qquad = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \dots + s _ { m } \langle v , e _ { m } \rangle f _ { m } } \\
 & { } \\
 & { \qquad = T v , } \end{array}
$$

where the last equation follows from 7.94.

Exercise 27 shows that the unitary operator S produced in the proof above is as close as a unitary operator can be to $T .$

Alternative proofs of the polar decomposition directly use the spectral theorem, avoiding the singular value decomposition. However, the proof above seems cleaner than those alternative proofs.

---

## 第 301 页

[Source visual] LADR4e.pdf: Source figure
Context: If dim $V = 2$ , the word disk is sometimes used instead of ball. However, using ball in all dimensions is less confusing. Similarly, if dim $V = 2$ , then the word ellipse is sometimes used instead of the word ellipsoid that we are about to define. Again, using ellipsoid in all dimensions is less confusing. You can think of the ellipsoid defined below as obtained by starting with the ball B and then stretching by a factor of $s _ { k }$ along each $f _ { k } { \mathrm { - } } { \mathrm { a x i

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { R } ^ { 2 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
B = \{ v \in V : \| v \| < 1 \} .
$$

[Source visual] LADR4e.pdf: The ellipsoid $E ( 2 f _ { 1 } , f _ { 2 } )$ in $\mathbf { R } ^ { 2 } ,$ where $f _ { 1 } , f _ { 2 }$ is the standard basis of $\mathbf { R } ^ { 2 } .$
Context: 7.97 example: ellipsoids

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { R } ^ { 2 } ,
$$

[图像描述] part02_1c593e9ba659acf0389277ae0210691e0e571baf0298ea00308b5b5cb7323666.jpg

单位球示意图：淡蓝色实心圆表示二维情形的球 B={v∈V: ‖v‖<1}，画出两条互相垂直的坐标轴，四条轴上分别标出刻度 1、1、−1、−1，说明球在任一方向上半径都是 1。

[图像描述] part02_de0a4fab7e6ae4a197928a0198104187ef1df3a126abfda5528f840da44808fe.jpg

同型的淡蓝色实心椭圆，但整体旋转约 45°（长轴指向左下—右上），两条坐标轴与图形相交处标出 √2 与 −√2；与上一图对照，说明椭球 E(s₁f₁,…,sₙfₙ) 的取向随所取规范正交基 f₁,f₂ 的方向而旋转。

Operators Applied to Ellipsoids and Parallelepipeds

$$
B = \{ v \in V : \| v \| < 1 \} .
$$

If dim $V = 2$ , the word disk is sometimes used instead of ball. However, using ball in all dimensions is less confusing. Similarly, if dim $V = 2$ , then the word ellipse is sometimes used instead of the word ellipsoid that we are about to define. Again, using ellipsoid in all dimensions is less confusing.



You can think of the ellipsoid defined below as obtained by starting with the ball B and then stretching by a factor of $s _ { k }$ along each $f _ { k } { \mathrm { - } } { \mathrm { a x i s } }$



The ellipsoid notation $E ( s _ { 1 } f _ { 1 } , \dots , s _ { n } f _ { n } )$ does not explicitly include the inner product space V, even though the definition above depends on V. However, the inner product space V should be clear from the context and also from the requirement that $f _ { 1 } , \ldots , f _ { n }$ be an orthonormal basis of V.

7.97 example: ellipsoids

The ellipsoid $E ( 2 f _ { 1 } , f _ { 2 } )$ in $\mathbf { R } ^ { 2 } ,$ where $f _ { 1 } , f _ { 2 }$ is the standard basis of $\mathbf { R } ^ { 2 } .$



$$
\mathbf { R } ^ { 2 } ,
$$

---

## 第 302 页

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( \Omega ) = \{ T v : v \in \Omega \} .
$$

[图像描述] part02_322116f865651b4dda5119bc2c1e992861e3ea7f4376255f3ae4a0226a461507.jpg

三维椭球 E(4f₁,3f₂,2f₃) 在 R³ 中的图像（f₁,f₂,f₃ 为标准基）：立体坐标框内画一浅蓝色椭球，沿三个坐标轴方向的半轴长分别为 4、3、2，坐标轴刻度标出 ±2、±3、±4，右侧配文字说明该椭球即 E(4f₁,3f₂,2f₃)。

The ellipsoid $E ( f _ { 1 } , \dots , f _ { n } )$ equals the ball B in V for every orthonormal basis $f _ { 1 } , \ldots , f _ { n }$ of V [by Parseval's identity 6.30(b)].

7.98 notation: T(Ω)

For T a function defined on V and $\Omega \subseteq V ,$ define $T ( \Omega )$ by

$$
T ( \Omega ) = \{ T v : v \in \Omega \} .
$$

Thus if T is a function defined on V, then $T ( V ) = \mathrm { r a n g e } T $

The next result states that every invertible operator $T \in { \mathcal { L } } ( V )$ maps the ball B in V onto an ellipsoid in V. The proof shows that the principal axes of this ellipsoid come from the singular value decomposition of T.

---

## 第 303 页

[Source visual] LADR4e.pdf: Source figure
Context: 03 example: parallelepipeds 1.5 v2 v3 0.5 v1 v2 0.3 1.3 2.3 v1 The parallelepiped A parallelepiped in $\mathbf { R } ^ { 3 }$ $( 0 . 3 , 0 . 5 ) + P \big ( ( 1 , 0 ) , ( 1 , 1 ) \big ) \ : i n \ : \mathbf { R } ^ { 2 } .$ 7.104 invertible operator takes parallelepipeds to parallelepipeds Suppose $u \in V , v _ { 1 } , \ldots , v _ { n }$ is a basis of V, and $T \in { \mathcal

[Source visual] LADR4e.pdf: Source figure
Context: Section 7F Consequences of Singular Value Decomposition

[图像描述] part02_bab8e269eeedf5f848842d746a39268242779819ad1e832974713eb73bcf5fb2.jpg

R² 中的平行四边形 (0.3,0.5)+P((1,0),(1,1))：淡蓝色实心平行四边形，两条邻边标 v₁ 与 v₂，底边两支箭头分别沿水平与斜 45° 方向；横轴刻度标 0.3、1.3、2.3，纵轴标 0.5、1.5，说明平行四边形由一个平移向量加两条棱向量张成。

[图像描述] part02_bb69eeaa989f6cd1a1bf3e9eef80d965971105d8ac1786a144d5a79716ab3991.jpg

R³ 中的平行六面体：半透明淡粉色斜方体，三条棱向量分别标 v₁、v₂、v₃，其中 v₁、v₂ 位于底面上、v₃ 向上竖起，用于说明 P(v₁,v₂,v₃) 由三条棱张成，平移后即为一般的平行六面体。

We now use the previous result to show that invertible operators take all ellipsoids, not just the ball of radius 1, to ellipsoids.

---

## 第 304 页

[Source visual] LADR4e.pdf: The box $( 1 , 0 ) + P \big ( \sqrt { 2 } e _ { 1 } , \sqrt { 2 } e _ { 2 } \big )$ , where
Context: 7.106 example: boxes $$
\begin{array} { r } { e _ { 1 } = \Big ( \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) a n d e _ { 2 } = \Big ( - \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { e _ { 1 } = \Big ( \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) a n d e _ { 2 } = \Big ( - \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) . } \end{array}
$$

[Source visual] LADR4e.pdf: The box $P ( e _ { 1 } , 2 e _ { 2 } , e _ { 3 } )$ , where $e _ { 1 } , e _ { 2 } , e _ { 3 }$ is the standard basis of $\mathbf { R } ^ { 3 }$
Context: $$
\begin{array} { r } { e _ { 1 } = \Big ( \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) a n d e _ { 2 } = \Big ( - \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) . } \end{array}
$$ Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Then T maps every parallelepiped in V to a parallelepiped in V (by 7.104).

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( u + a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } ) = T u + a _ { 1 } T v _ { 1 } + \cdots + a _ { n } T v _ { n }
$$

Then T maps every parallelepiped in V to a parallelepiped in V (by 7.104). In particular, T maps every box in V to a parallelepiped in V. This raises the question of whether T maps some boxes in V to boxes in V. The followin

Proof Because T is invertible, the list $T v _ { 1 } , \ldots , T v _ { n }$ is a basis of V. The linearity of T implies that

$$
T ( u + a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } ) = T u + a _ { 1 } T v _ { 1 } + \cdots + a _ { n } T v _ { n }
$$

for all $a _ { 1 } , \dots , a _ { n } \in ( 0 , 1 )$ . Thus $T \bigl ( u + P ( v _ { 1 } , \ldots , v _ { n } ) \bigr ) = T u + P ( T v _ { 1 } , \ldots , T v _ { n } ) .$

Just as the rectangles are distinguished among the parallelograms in $\mathbf { R } ^ { 2 }$ , we give a special name to the parallelepipeds in V whose defining edges are orthogonal to each other.



Note that in the special case of $\mathbf { R } ^ { 2 }$ each box is a rectangle, but the terminology box can be used in all dimensions.

7.106 example: boxes

Note that in the special case of $\mathbf { R } ^ { 2 }$ each box is a rectangle, but the terminology box can be used in all dimensions.

7.106 example: boxes



$$
\begin{array} { r } { e _ { 1 } = \Big ( \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) a n d e _ { 2 } = \Big ( - \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } \Big ) . } \end{array}
$$

The box $P ( e _ { 1 } , 2 e _ { 2 } , e _ { 3 } )$ , where $e _ { 1 } , e _ { 2 } , e _ { 3 }$ is the standard basis of $\mathbf { R } ^ { 3 }$

Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Then T maps every parallelepiped in V to a parallelepiped in V (by 7.104). In particular, T maps every box in V to a parallelepiped in V. This raises the question of whether T maps some boxes in V to boxes in V. The following result answers this question, with the help of the singular value decomposition.

---

## 第 305 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T \bigl ( u + P ( r _ { 1 } e _ { 1 } , \ldots , r _ { n } e _ { n } ) \bigr ) = T u + P ( r _ { 1 } s _ { 1 } f _ { 1 } , \ldots , r _ { n } s _ { n } f _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( u + a _ { 1 } r _ { 1 } e _ { 1 } + \dotsb + a _ { n } r _ { n } e _ { n } ) = T u + a _ { 1 } r _ { 1 } s _ { 1 } f _ { 1 } + \dotsb + a _ { n } r _ { n } s _ { n } f _ { n } .
$$

Proof If $a _ { 1 } , \dots , a _ { n } \in ( 0 , 1 )$ and $r _ { 1 } , \ldots , r _ { n }$ are positive numbers and $u \in V ,$ then

$$
T ( u + a _ { 1 } r _ { 1 } e _ { 1 } + \dotsb + a _ { n } r _ { n } e _ { n } ) = T u + a _ { 1 } r _ { 1 } s _ { 1 } f _ { 1 } + \dotsb + a _ { n } r _ { n } s _ { n } f _ { n } .
$$

$$
T \bigl ( u + P ( r _ { 1 } e _ { 1 } , \ldots , r _ { n } e _ { n } ) \bigr ) = T u + P ( r _ { 1 } s _ { 1 } f _ { 1 } , \ldots , r _ { n } s _ { n } f _ { n } ) .
$$

Volume via Singular Values

Our goal in this subsection is to understand how an operator changes the volume of subsets of its domain. Because notions of volume belong to analysis rather than to linear algebra, we will work only with an intuitive notion of volume. Our intuitive approach to volume can be converted into appropriate correct definitions, correct statements, and correct proofs using the machinery of analysis.

Our intuition about volume works best in real inner product spaces. Thus the assumption that $\mathbf { F } = \mathbf { R }$ will appear frequently in the rest of this subsection.

If dim $V \ = \ n$ , then by volume we will mean n-dimensional volume.

Thus the assumption that $\mathbf { F } = \mathbf { R }$ will appear frequently in the rest of this subsection.

If dim $V \ = \ n$ , then by volume we will mean n-dimensional volume. You should be familiar with this concept in $\mathbf { R } ^ { 3 }$ . When $n = 2$ , this is usually called area instead of volume, but for consistency we use the word volume in all dimensions. The most fundamental intuition about volume is that the volume of a box (whose defining edges are by definition orthogonal to each other) is the product of the lengths of the defining edges. Thus we make the following definition.



The definition above agrees with the familiar formulas for the area (which we are calling the volume) of a rectangle in $\mathbf { R } ^ { 2 }$ and for the volume of a box in $\mathbf { R } ^ { 3 }$ . For example, the first box in Example 7.106 has two-dimensional volume (or area) 2 because the defining edges of that box have length $\sqrt { 2 }$ and $\sqrt { 2 }$ The second box in Example 7.106 has three-dimensional volume 2 because the defining edges of that box have length 1, 2, and 1.

---

## 第 306 页

[Source visual] LADR4e.pdf: Source figure
Context: To define the volume of a subset of V, approximate the subset by a finite collection of disjoint boxes, and then add up the volumes of the approximating collection of boxes. As we approximate a subset of V more accurately by disjoint unions of more boxes, we get a better approximation to the volume. These ideas should remind you of how the Riemann integral is defined by approximating the area under a curve by a disjoint collection of rectangles. This discussion leads to the following nonrigorous

[Source visual] LADR4e.pdf: Each box here has twice the width and the same height as the boxes in the previous figure.
Context: gets mapped to a box of twice the width and the same height as in the original figure. Hence each box gets mapped to a box of twice the volume (area) as in the original figure. The sum of the volumes of the five new boxes approximates the volume of the ellipsoid. Thus T changes the volume of the ball by a factor of 2.

[图像描述] part02_1cdeaa3ed837acabbfc9e825f38a87fb8bda38e4b0d70251a17fd4cb239f86b9.jpg

用有限个互不重叠的盒子逼近球的示意图：淡蓝色单位圆（二维的球）上叠放五个长方形盒子，中间一个较大的正方形加四周四个较小的矩形，共同覆盖圆盘；说明体积可用一组盒子的体积之和去近似，类似用矩形逼近曲线下面积。

To define the volume of a subset of V, approximate the subset by a finite collection of disjoint boxes, and then add up the volumes of the approximating collection of boxes. As we approximate a subset of V more accurately by disjoint unions of more boxes, we get a better approximation to the volume.



These ideas should remind you of how the Riemann integral is defined by approximating the area under a curve by a disjoint collection of rectangles. This discussion leads to the following nonrigorous but intuitive definition.



We are ignoring many reasonable questions by taking an intuitive approach to volume. For example, if we approximate Ω by boxes with respect to one basis, do we get the same volume if we approximate Ω by boxes with respect to a different basis? If $\Omega _ { 1 }$ and $\Omega _ { 2 }$ are disjoint subsets of $V ,$ is volume $( \Omega _ { 1 } \cup \Omega _ { 2 } ) =$ volume $\Omega _ { 1 } + \mathrm { v o l u m e } \Omega _ { 2 } ?$ Provided that we consider only reasonably nice subsets of $V ,$ techniques of analysis show that both these questions have affirmative answers that agree with our intuition about volume.

Each box here has twice the width and the same height as the boxes in the previous figure.

gets mapped to a box of twice the width and the same height as in the original figure. Hence each box gets mapped to a box of twice the volume (area) as in the original figure. The sum of the volumes of the five new boxes approximates the volume of the ellipsoid. Thus T changes the volume of the ball by a factor of 2.

In the example above, T maps boxes with respect to the basis $e _ { 1 } , e _ { 2 }$ to boxes with respect to the same basis; thus we can see how T changes volume. In general, an operator maps boxes to parallelepipeds that are not boxes. However, if we choose the right basis (coming from the singular value decomposition!), then boxes with respect to that basis get mapped to boxes with respect to a possibly different basis, as shown in 7.107. This observation leads to a natural proof of the following result.

---

## 第 307 页

[Source visual] LADR4e.pdf: properties of a normal operator eigenvalues are contained in
Context: Make sure you can explain why all results in the table hold. For example, the last row of the table holds because the norm of an operator equals its largest singular value (by 7.85) and the singular values of a normal operator, assuming ${ \bf F } = { \bf C }$ , equal the absolute values of the eigenvalues (by Exercise 7 in Section 7E). Linear Algebra Done Right, fourth edition, by Sheldon Axler
Structured table: <table><tr><td rowspan=1 colspan=1>invertible</td>
<td rowspan=1 colspan=1>C\{0}</td>
</tr>
<tr><td rowspan=1 colspan=1>self-adjoint</td>
<td rowspan=1 colspan=1>R</td>
</tr>
<tr><td rowspan=1 colspan=1>skew</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : \operatorname { R e } \lambda = 0 \} } }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>orthogonal projection</td>
<td rowspan=1 colspan=1>{0,1}</td>
</tr>
<tr><td rowspan=1 colspan=1>positive</td>
<td rowspan=1 colspan=1>[0,

1}</td>
</tr>
<tr><td rowspan=1 colspan=1>positive</td>
<td rowspan=1 colspan=1>[0,∞)</td>
</tr>
<tr><td rowspan=1 colspan=1>unitary</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : | \lambda | = 1 \} } }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>norm is less than 1</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : | \lambda | < 1 \} } }$ </td>
</tr>
</table>

Properties of an Operator as Determined by Its Eigenvalues

We conclude this chapter by presenting the table below. The context of this table is a finite-dimensional complex inner product space. The first column of the table shows a property that a normal operator on such a space might have. The second column of the table shows a subset of C such that the operator has the corresponding property if and only if all eigenvalues of the operator lie in the specified subset. For example, the first row of the table states that a normal operator is invertible if and only if all its eigenvalues are nonzero (this first row is the only one in the table that does not need the hypothesis that the operator is normal).

Make sure you can explain why all results in the table hold. For example, the last row of the table holds because the norm of an operator equals its largest singular value (by 7.85) and the singular values of a normal operator, assuming ${ \bf F } = { \bf C }$ , equal the absolute values of the eigenvalues (by Exercise 7 in Section 7E).

<table><tr><td rowspan=1 colspan=1>invertible</td>
<td rowspan=1 colspan=1>C\{0}</td>
</tr>
<tr><td rowspan=1 colspan=1>self-adjoint</td>
<td rowspan=1 colspan=1>R</td>
</tr>
<tr><td rowspan=1 colspan=1>skew</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : \operatorname { R e } \lambda = 0 \} } }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>orthogonal projection</td>
<td rowspan=1 colspan=1>{0,1}</td>
</tr>
<tr><td rowspan=1 colspan=1>positive</td>
<td rowspan=1 colspan=1>[0,∞)</td>
</tr>
<tr><td rowspan=1 colspan=1>unitary</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : | \lambda | = 1 \} } }$ </td>
</tr>
<tr><td rowspan=1 colspan=1>norm is less than 1</td>
<td rowspan=1 colspan=1> $\overline { { \{ \lambda \in { \bf C } : | \lambda | < 1 \} } }$ </td>
</tr>
</table>
properties of a normal operator eigenvalues are contained in

Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 308 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T \| = \operatorname* { m a x } \{ | \lambda | : \lambda { \mathrm { ~ i s ~ a n ~ e i g e n v a l u e ~ o f ~ } } T \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lVert S - T \rVert \leq \operatorname* { m a x } \bigl \{ \lVert S \rVert , \lVert T \rVert \bigr \} \leq \lVert S + T \rVert .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T v \| = \| T \| \| v \| \iff T ^ { * } T v = \| T \| ^ { 2 } v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| S T \| \leq \| S \| \| T \| .
$$

Exercises 7F

1 Prove that if S, $T \in { \mathcal { L } } ( V , W )$ , then $\left| \| S \| - \| T \| \right| \leq \| S - T \| .$

The inequality above is called the reverse triangle inequality.

2 Suppose that $T \in { \mathcal { L } } ( V )$ is self-adjoint or that ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ is normal. Prove that

$$
\| T \| = \operatorname* { m a x } \{ | \lambda | : \lambda { \mathrm { ~ i s ~ a n ~ e i g e n v a l u e ~ o f ~ } } T \} .
$$

3 Suppose $T \in { \mathcal { L } } ( V , W )$ and $v \in V$ . Prove that

$$
\| T v \| = \| T \| \| v \| \iff T ^ { * } T v = \| T \| ^ { 2 } v .
$$

4 Suppose $T \in \mathcal { L } ( V , W ) , v \in V ,$ and $\| T v \| = \| T \| \| v \|$ Prove that if $u \in V$ and $\langle u , v \rangle = 0$ then $\langle T u , T v \rangle = 0 .$

5 Suppose U is a finite-dimensional inner product space, $T \in { \mathcal { L } } ( V , U )$ , and $S \in { \mathcal { L } } ( U , W )$ .

Prove that

$$
\| S T \| \leq \| S \| \| T \| .
$$

6 Prove or give a counterexample: If $S , T \in { \mathcal { L } } ( V )$ , then $\| S T \| = \| T S \|$

7 Show that defining $d ( S , T ) = \lVert S - T \rVert$ for S, $T \in { \mathcal { L } } ( V , W )$ makes d a metric on ${ \mathcal { L } } ( V , W )$

This exercise is intended for readers who are familiar with metric spaces.

8 (a) Prove that if $T \in { \mathcal { L } } ( V )$ and $\| I - T \| < 1$ , then T is invertible.

(b) Suppose that $S \in { \mathcal { L } } ( V )$ is invertible. Prove that if $T \in { \mathcal { L } } ( V )$ and $\| S - T \| < 1 / \| S ^ { - 1 } \| .$ , then T is invertible.

This exercise shows that the set of invertible operators in ${ \mathcal { L } } ( V )$ is an open subset of ${ \mathcal { L } } ( V )$ , using the metric defined in Exercise 7.

9 Suppose $T \in { \mathcal { L } } ( V )$ .

9 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that for every $\epsilon > 0$ , there exists an invertible operator $S \in { \mathcal { L } } ( V )$ such that $0 < \| T - S \| < \epsilon$

10 Suppose dim $V > 1$ and $T \in { \mathcal { L } } ( V )$ is not invertible. Prove that for every $\epsilon > 0$ , there exists $S \in { \mathcal { L } } ( V )$ such that $0 < \| T - S \| < \epsilon$ and S is not invertible.

11 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that for every $\epsilon > 0$ there exists a diagonalizable operator $S \in { \mathcal { L } } ( V )$ such that $0 < \| T - S \| < \epsilon .$

12 Suppose $T \in { \mathcal { L } } ( V )$ is a positive operator. Show that $\left. { \sqrt { T } } \right. = { \sqrt { \| T \| } } .$

13 Suppose S, $T \in { \mathcal { L } } ( V )$ are positive operators. Show that

$$
\lVert S - T \rVert \leq \operatorname* { m a x } \bigl \{ \lVert S \rVert , \lVert T \rVert \bigr \} \leq \lVert S + T \rVert .

$$

14 Suppose U and W are subspaces of V such that $\| P _ { U } - P _ { W } \| < 1$ . Prove that dim $U = \dim W$

---

## 第 309 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { m a x } \{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = { \sqrt { \langle T , T \rangle } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \{ \| T e _ { 1 } \| , \ldots , \| T e _ { n } \| \} \le \| T \| \le \big ( \| T e _ { 1 } \| ^ { 2 } + \cdots + \| T e _ { n } \| ^ { 2 } \big ) ^ { 1 / 2 } . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( z _ { 3 } , 2 z _ { 1 } , 3 z _ { 2 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| T ^ { - 1 } \| = \| T \| ^ { - 1 } \iff { \frac { T } { \| T \| } } { \mathrm { ~ i s ~ a ~ u n i t a r y ~ o p e r a t o r } } .
$$

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( z _ { 3 } , 2 z _ { 1 } , 3 z _ { 2 } ) .
$$

Find (explicitly) a unitary operator $S \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ such that $T = S \sqrt { T ^ { * } T }$

Suppose $S \in { \mathcal { L } } ( V )$ is a positive invertible operator.

Prove that there exists $\delta > 0$ such that T is a positive operator for every self-adjoint operator $T \in { \mathcal { L } } ( V )$ with $\| S - T \| < \delta$

Prove that if $u \in V$ and $\varphi _ { u }$ is the linear functional on V defined by the equation $\varphi _ { u } ( v ) = \langle v , u \rangle$ , then $\lVert \varphi _ { u } \rVert = \lVert u \rVert$

Here we are thinking of the scalar field F as an inner product space with $\langle \alpha , \beta \rangle = \alpha \overline { { \beta } } f o r$ all α, ${ \boldsymbol { \beta } } \in \mathbf { F } .$ Thus $\lVert \varphi _ { u } \rVert$ means the norm of $\varphi _ { u }$ as a linear map from V to F.

Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V and $T \in { \mathcal { L } } ( V , W )$

$$
\begin{array} { r } { \{ \| T e _ { 1 } \| , \ldots , \| T e _ { n } \| \} \le \| T \| \le \big ( \| T e _ { 1 } \| ^ { 2 } + \cdots + \| T e _ { n } \| ^ { 2 } \big ) ^ { 1 / 2 } . }

\end{array}
$$

(b) Prove that $\| T \| = \left( \| T e _ { 1 } \| ^ { 2 } { + } { \dots { + } } \| T e _ { n } \| ^ { 2 } \right) ^ { 1 / 2 }$ if and only if dim range $T \leq 1$

Here $e _ { 1 } , \ldots , e _ { n }$ is an arbitrary orthonormal basis of V, not necessarily connected with a singular value decomposition of T. If $s _ { 1 } , \ldots , s _ { n }$ is the list of singular values of T, then the right side of the inequality above equals $\displaystyle \big ( s _ { 1 } ^ { 2 } + \cdots + s _ { n } ^ { 2 } \big ) ^ { 1 / 2 } ,$ as was shown in Exercise $\boldsymbol { l } \boldsymbol { l } ( \boldsymbol { a } )$ in Section 7E.

Prove that if $T \in { \mathcal { L } } ( V , W )$ , then $\| T ^ { * } T \| = \| T \| ^ { 2 } .$

This formula for $\| T ^ { * } T \|$ leads to the important subject of $C ^ { * } { - } a l g e b r a s .$

Suppose $T \in { \mathcal { L } } ( V )$ is normal. Prove that $\| T ^ { k } \| = \| T \| ^ { k }$ for every positive integer k.

Suppose dim $V > 1$ and dim $W > 1$ .

Prove that $\| T ^ { k } \| = \| T \| ^ { k }$ for every positive integer k.

Suppose dim $V > 1$ and dim $W > 1$ . Prove that the norm on ${ \mathcal { L } } ( V , W )$ does not come from an inner product. In other words, prove that there does not exist an inner product on ${ \mathcal { L } } ( V , W )$ such that

$$
\operatorname* { m a x } \{ \| T v \| : v \in V { \mathrm { ~ a n d ~ } } \| v \| \leq 1 \} = { \sqrt { \langle T , T \rangle } }
$$

for all $T \in { \mathcal { L } } ( V , W )$

Suppose $T \in { \mathcal { L } } ( V , W )$ . Let n = dim V and let $s _ { 1 } \geq \cdots \geq s _ { n }$ denote the singular values of T. Prove that if $1 \leq k \leq n$ , then

min $\{ \| T | _ { U } \| : U$ is a subspace of V with dim $U = k \} = s _ { n - k + 1 } .$

Suppose $T \in { \mathcal { L } } ( V , W )$ . Show that T is uniformly continuous with respect to the metrics on V and W that arise from the norms on those spaces (see Exercise 23 in Section 6B).

Suppose $T \in { \mathcal { L } } ( V )$ is invertible.

Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Prove that

$$
\| T ^ { - 1 } \| = \| T \| ^ { - 1 } \iff { \frac { T } { \| T \| } } { \mathrm { ~ i s ~ a ~ u n i t a r y ~ o p e r a t o r } } .
$$

Linear Algebra Done $R i g h t ,$ fourth edition, by Sheldon Axler

16

15

17

18

23

19

22

21

20

24

---

## 第 310 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v = \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + s _ { n } \langle v , e _ { n } \rangle f _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \sqrt { T ^ { * } T } } v = { \frac { \| x \| } { \| u \| } } \langle v , u \rangle u
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T \Big ( E \Big ( \frac { e _ { 1 } } { s _ { 1 } } , \dots , \frac { e _ { m } } { s _ { m } } \Big ) \Big )
$$

Fix $u , x \in V$ with $u \ne 0$ Define $T \in { \mathcal { L } } ( V )$ by $T v = \langle v , u \rangle x$ for every $v \in V .$ Prove that

$$
{ \sqrt { T ^ { * } T } } v = { \frac { \| x \| } { \| u \| } } \langle v , u \rangle u
$$

for every $v \in V .$

Suppose $T \in { \mathcal { L } } ( V )$ .

Prove that T is invertible if and only if there exists a unique unitary operator $S \in { \mathcal { L } } ( V )$ such that $T = S \sqrt { T ^ { * } T }$

Suppose $T \in { \mathcal { L } } ( V )$ and $s _ { 1 } , \ldots , s _ { n }$ are the singular values of T. Let $e _ { 1 } , \ldots , e _ { n }$ and $f _ { 1 } , \ldots , f _ { n }$ be orthonormal bases of V such that

$$
T v = s _ { 1 } \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + s _ { n } \langle v , e _ { n } \rangle f _ { n }
$$

for all $v \in V .$ Define $S \in { \mathcal { L } } ( V )$ by

$$
S v = \langle v , e _ { 1 } \rangle f _ { 1 } + \cdots + \langle v , e _ { n } \rangle f _ { n } .

$$

(a) Show that S is unitary and $\| T - S \| = \operatorname* { m a x } \{ | s _ { 1 } - 1 | , \ldots , | s _ { n } - 1 | \}$

(b) Show that if $E \in { \mathcal { L } } ( V )$ is unitary, then $\| T - E \| \geq \| T - S \|$

This exercise finds a unitary operator S that is as close as possible (among the unitary operators) to a given operator T.

Suppose $T \in { \mathcal { L } } ( V )$ . Prove that there exists a unitary operator $S \in { \mathcal { L } } ( V )$ such that $T = \sqrt { T T ^ { * } } S$

Suppose $T \in { \mathcal { L } } ( V )$

(a) Use the polar decomposition to show that there exists a unitary operator $S \in { \mathcal { L } } ( V )$ such that $T T ^ { * } = S T ^ { * } T S ^ { * }$

(b) Show how (a) implies that T and $T ^ { * }$ have the same singular values.

Suppose $T \in { \mathcal { L } } ( V ) , S \in { \mathcal { L } } ( V )$ is a unitary operator, and $R \in { \mathcal { L } } ( V )$ is a positive operator such that $T = S R$ .

Prove that $R = \sqrt { T ^ { * } T }$

This exercise shows that if we write T as the product of a unitary operator and a positive operator (as in the polar decomposition 7.93), then the positive operator equals $\sqrt { T ^ { * } T }$

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ is normal. Prove that there exists a unitary operator $S \in { \mathcal { L } } ( V )$ such that $T = S \sqrt { T ^ { * } T }$ and such that S and $\sqrt { T ^ { * } T }$ both have diagonal matrices with respect to the same orthonormal basis of V.

Suppose that $T \in { \mathcal { L } } ( V , W )$ and $T \neq 0$ Let $s _ { 1 } , \ldots , s _ { m }$ denote the positive singular values of T. Show that there exists an orthonormal basis $e _ { 1 } , \ldots , e _ { m }$ of $( \mathrm { n u l l } T ) ^ { \perp }$ such that

$$
T \Big ( E \Big ( \frac { e _ { 1 } } { s _ { 1 } } , \dots , \frac { e _ { m } } { s _ { m } } \Big ) \Big )
$$

equals the ball in range T of radius 1 centered at 0.

26

27

28

31

29

25

30

32

---

## 第 311 页

[Source visual] LADR4e.pdf: Source figure
Context: • V denotes a finite-dimensional nonzero vector space over F. 297

[图像描述] part02_97b96de0b340099899ae9da30718cbd3b6be7beda9cb544cedcc5962abf7d3d8.jpg

照片：都柏林圣三一学院老图书馆的「长厅」（The Long Room）——拱形木顶的长廊，两侧高耸的书架自地面直达穹顶，书脊密集排列；走道两侧依次立着白色大理石胸像，地面为光亮木地板，中央陈列玻璃展柜；右侧竖排小字为图片版权署名 David Iliff, CC BY-SA。

Chapter 8 Operators on Complex Vector Spaces

In this chapter we delve deeper into the structure of operators, with most of the attention on complex vector spaces. Some of the results in this chapter apply to both real and complex vector spaces; thus we do not make a standing assumption that F = C. Also, an inner product does not help with this material, so we return to the general setting of a finite-dimensional vector space.

Even on a finite-dimensional complex vector space, an operator may not have enough eigenvectors to form a basis of the vector space. Thus we will consider the closely related objects called generalized eigenvectors. We will see that for each operator on a finite-dimensional complex vector space, there is a basis of the vector space consisting of generalized eigenvectors of the operator. The generalized eigenspace decomposition then provides a good description of arbitrary operators on a finite-dimensional complex vector space.

Nilpotent operators, which are operators that when raised to some power equal 0, have an important role in these investigations. Nilpotent operators provide a key tool in our proof that every invertible operator on a finite-dimensional complex vector space has a square root and in our approach to Jordan form.

This chapter concludes by defining the trace and proving its key properties.

standing assumptions for this chapter

• F denotes R or C.

• V denotes a finite-dimensional nonzero vector space over F.

---

## 第 312 页

8A Generalized Eigenvectors and Nilpotent Operators

Null Spaces of Powers of an Operator

We begin this chapter with a study of null spaces of powers of an operator.

---

## 第 313 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ 0 \} = \mathrm { { n u l l } } T ^ { 0 } \subsetneq \mathrm { { n u l l } } T ^ { 1 } \subsetneq \cdots \subsetneq { \mathrm { n u l l } } T ^ { \mathrm { { d i m } } V } \subsetneq \mathrm { { n u l l } } T ^ { \mathrm { { d i m } } V + 1 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( { \mathrm { n u l l } } T ^ { n } \right) \cap \left( { \mathrm { r a n g e } } T ^ { n } \right) = \{ 0 \} .
$$

Proof We only need to prove that null $T ^ { \dim V } = { \tt n u l l } T ^ { \dim V + 1 }$ (by 8.2). Suppose this is not true. Then, by 8.1 and 8.2, we have

$$
\{ 0 \} = \mathrm { { n u l l } } T ^ { 0 } \subsetneq \mathrm { { n u l l } } T ^ { 1 } \subsetneq \cdots \subsetneq { \mathrm { n u l l } } T ^ { \mathrm { { d i m } } V } \subsetneq \mathrm { { n u l l } } T ^ { \mathrm { { d i m } } V + 1 } ,
$$

where the symbol $\subsetneq$ means “contained in but not equal to". At each of the strict inclusions in the chain above, the dimension increases by at least 1. Thus dim null Tdim $\ l ^ { V + 1 } \geq \dim V + 1$ , a contradiction because a subspace of V cannot have a larger dimension than dim V. ■

It is not true that $V = { \mathrm { n u l l } } T$ ⊕ range $T$ for every $T \in { \mathcal { L } } ( V )$ . However, the next result can be a useful substitute.

$$
\left( { \mathrm { n u l l } } T ^ { n } \right) \cap \left( { \mathrm { r a n g e } } T ^ { n } \right) = \{ 0 \} .
$$

Suppose $v \in ( { \mathrm { n u l l } } T ^ { n } ) \cap$ (range $T ^ { n } )$ . Then $T ^ { n } v = 0 .$ , and there exists $u \in V$ such that $v = T ^ { n } u$ Applying $T ^ { n }$ to both sides of the last equation shows that $T ^ { n } v \ = \ T ^ { 2 n } u$ . Hence $T ^ { 2 n } u = 0 .$ ,which implies that $T ^ { n } u \ = \ 0 \ (  { \mathbf { b y } } \ 8 . 3 )$ . Thus $v = T ^ { n } u = 0$ , completing the proof of 8.5.

Now 8.5 implies that null $T ^ { n } + { \mathrm { r a n g e } } T ^ { n }$ is a direct sum (by 1.46). Also,



where the first equality above comes from 3.94 and the second equality comes from the fundamental theorem of linear maps (3.21). The equation above implies that null $T ^ { n }$ ⊕ range $T ^ { n } = V$ (see 2.39), as desired. ■

For an improvement of the result above, see Exercise 19.

---

## 第 314 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda I ) ^ { k } v = 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = V _ { 1 } \oplus \cdots \oplus V _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = E ( \lambda _ { 1 } , T ) \oplus \cdots \oplus E ( \lambda _ { m } , T ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { n u l l } \ T ^ { 3 } = \{ ( z _ { 1 } , z _ { 2 } , 0 ) : z _ { 1 } , z _ { 2 } \in { \bf F } \} \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { 3 } = \{ ( 0 , 0 , z _ { 3 } ) : z _ { 3 } \in { \bf F } \} .
$$

Then null $T = \left\{ ( z _ { 1 } , 0 , 0 ) : z _ { 1 } \in \mathbf { F } \right\}$ and range $T = \left\{ ( z _ { 1 } , 0 , z _ { 3 } ) : z _ { 1 } , z _ { 3 } \in \mathbf { F } \right\}$ . Thus null T ∩ range $T \neq \{ 0 \}$ . Hence null T + range T is not a direct sum. Also note that null T + range $T \neq \mathbf { F } ^ { 3 } .$ However, we have $T ^ { 3 } ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 0 , 0 , 1 2 5 z _ { 3 } )$ . Thus we see that

$$
\mathrm { n u l l } \ T ^ { 3 } = \{ ( z _ { 1 } , z _ { 2 } , 0 ) : z _ { 1 } , z _ { 2 } \in { \bf F } \} \quad \mathrm { a n d } \quad \mathrm { r a n g e } T ^ { 3 } = \{ ( 0 , 0 , z _ { 3 } ) : z _ { 3 } \in { \bf F } \} .
$$

Hence $\mathbf { F } ^ { 3 } = \mathrm { n u l l } T ^ { 3 }$ ⊕ range $T ^ { 3 } ,$ as expected by 8.4.

$$

Hence $\mathbf { F } ^ { 3 } = \mathrm { n u l l } T ^ { 3 }$ ⊕ range $T ^ { 3 } ,$ as expected by 8.4.

Generalized Eigenvectors

Some operators do not have enough eigenvectors to lead to good descriptions of their behavior. Thus in this subsection we introduce the concept of generalized eigenvectors, which will play a major role in our description of the structure of an operator.

To understand why we need more than eigenvectors, let's examine the question of describing an operator by decomposing its domain into invariant subspaces. Fix $T \in { \mathcal { L } } ( V )$ . We seek to describe T by finding a “nice" direct sum decomposition

$$
V = V _ { 1 } \oplus \cdots \oplus V _ { n } ,
$$

where each $V _ { k }$ is a subspace of V invariant under T. The simplest possible nonzero invariant subspaces are one-dimensional. A decomposition as above in which each $V _ { k }$ is a one-dimensional subspace of V invariant under T is possible if and only if V has a basis consisting of eigenvectors of T (see 5.55). This happens if and only if V has an eigenspace decomposition

8.7

$$
V = E ( \lambda _ { 1 } , T ) \oplus \cdots \oplus E ( \lambda _ { m } , T ) ,
$$

where $\lambda _ { 1 } , \ldots , \lambda _ { m }$ are the distinct eigenvalues of T (see 5.55).

The spectral theorem in the previous chapter shows that if V is an inner product space, then a decomposition of the form 8.7 holds for every self-adjoint operator if F = R and for every normal operator if F = C because operators of those types have enough eigenvectors to form a basis of V (see 7.29 and 7.31).

However, a decomposition of the form 8.7 may not hold for more general operators, even on a complex vector space. An example was given by the operator in 5.57, which does not have enough eigenvectors for 8.7 to hold. Generalized eigenvectors and generalized eigenspaces, which we now introduce, will remedy this situation.

8.8 definition: generalized eigenvector

Suppose $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T. A vector $v \in V$ is called a generalized eigenvector of T corresponding to λ if $v \neq 0$ and

$$
( T - \lambda I ) ^ { k } v = 0
$$

for some positive integer k.

---

## 第 315 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda I ) ^ { \dim V } v = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = { \mathrm { n u l l } } ( T - \lambda I ) ^ { n } \oplus { \mathrm { r a n g e } } ( T - \lambda I ) ^ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 < \mathrm { d i m } \mathrm { r a n g e } ( T - \lambda I ) ^ { n } < n .
$$

A nonzero vector $v \in V$ is a generalized eigenvector of T corresponding to λ if and only if

$$
( T - \lambda I ) ^ { \dim V } v = 0 ,
$$



as follows from applying 8.1 and 8.3 to the operator $T - \lambda I$

As we know, an operator on a complex vector space may not have enough eigenvectors to form a basis of the domain. The next result shows that on a complex vector space there are enough generalized eigenvectors to do this.







$$
V = { \mathrm { n u l l } } ( T - \lambda I ) ^ { n } \oplus { \mathrm { r a n g e } } ( T - \lambda I ) ^ { n } .
$$

If null $( T - \lambda I ) ^ { n } = V ,$ then every nonzero vector in V is a generalized eigenvector of T, and thus in this case there is a basis of V consisting of generalized eigenvectors of T. Hence we can assume that null $( T - \lambda I ) ^ { n } \neq V ,$ which implies that range $( T - \lambda I ) ^ { n } \neq \{ 0 \}$

Also, null $( T - \lambda I ) ^ { n } \neq \{ 0 \}$ , because λ is an eigenvalue of T. Thus we have

$$
0 < \mathrm { d i m } \mathrm { r a n g e } ( T - \lambda I ) ^ { n } < n .

$$

Furthermore, range $( T - \lambda I ) ^ { n }$ is invariant under T [by 5.18 with $p ( z ) = ( z - \lambda ) ^ { n } ]$ Let $S \in { \mathcal { L } } ( \mathrm { r a n g e } ( T - \lambda I ) ^ { n } )$ equal T restricted to range $( T - \lambda I ) ^ { n } .$ Our induction hypothesis applied to the operator S implies that there is a basis of range $( T - \lambda I ) ^ { n }$ consisting of generalized eigenvectors of S, which of course are generalized eigenvectors of T. Adjoining that basis of range $( T - \lambda I ) ^ { n }$ to a basis of null $( T - \lambda I ) ^ { n }$ gives a basis of V consisting of generalized eigenvectors of T. ■

If F = R and dim $V > 1$ , then some operators on V have the property that there exists a basis of V consisting of generalized eigenvectors of the operator, and (unlike what happens when $\mathbf { F } = \mathbf { C } )$ other operators do not have this property. See Exercise 11 for a necessary and sufficient condition that determines whether an operator has this property.

---

## 第 316 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \bf C } ^ { 3 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { 0 = ( T - \lambda I ) ^ { n } v } \\
 { \ = \big ( ( T - \alpha I ) + ( \alpha - \lambda ) I \big ) ^ { n } v } \\
 { \ = \displaystyle \sum _ { k = 0 } ^ { n } b _ { k } ( \alpha - \lambda ) ^ { n - k } ( T - \alpha I ) ^ { k } v , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 4 z _ { 2 } , 0 , 5 z _ { 3 } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( \alpha - \lambda ) ^ { n } ( T - \alpha I ) ^ { m - 1 } v .
$$

$$
{ \bf C } ^ { 3 }
$$

$$
T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )
$$

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 4 z _ { 2 } , 0 , 5 z _ { 3 } )
$$

for each $( z _ { 1 } , z _ { 2 } , z _ { 3 } ) \in \mathbf { C } ^ { 3 } .$ A routine use of the definition of eigenvalue shows that the eigenvalues of T are 0 and 5. Furthermore, the eigenvectors corresponding to the eigenvalue 0 are the nonzero vectors of the form $( z _ { 1 } , 0 , 0 )$ , and the eigenvectors corresponding to the eigenvalue 5 are the nonzero vectors of the form $( 0 , 0 , z _ { 3 } )$ Hence this operator does not have enough eigenvectors to span its domain $C ^ { 3 } .$

We compute that $T ^ { 3 } ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 0 , 0 , 1 2 5 z _ { 3 } )$ .

Thus 8.1 and 8.3 imply that the generalized eigenvectors of T corresponding to the eigenvalue 0 are the nonzero vectors of the form $( z _ { 1 } , z _ { 2 } , 0 )$

We also have $( T - 5 I ) ^ { 3 } ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( - 1 2 5 z _ { 1 } + 3 0 0 z _ { 2 } , - 1 2 5 z _ { 2 } , 0 )$ . Thus the generalized eigenvectors of T corresponding to the eigenvalue 5 are the nonzero vectors of the form $( 0 , 0 , z _ { 3 } )$

The paragraphs above show that each of the standard basis vectors of ${ \bf C } ^ { 3 }$ is a generalized eigenvector of T. Thus ${ \bf C } ^ { 3 }$ indeed has a basis consisting of generalized eigenvectors of $T ,$ as promised by 8.9.

If v is an eigenvector of $T \in { \mathcal { L } } ( V )$ , then the corresponding eigenvalue λ is uniquely determined by the equation $T v = \lambda v$ , which can be satisfied by only one $\lambda \in \mathbf { F }$ (because $v \neq 0 )$ . However, if v is a generalized eigenvector of T, then it is not obvious that the equation $( T - \lambda I ) ^ { \dim V } v = 0$ can be satisfied by only one $\lambda \in \mathbf { F }$ Fortunately, the next result tells us that all is well on this issue.

Proof Suppose $v \in V$ is a generalized eigenvector of T corresponding to eigenvalues α and λ of T. Let m be the smallest positive integer such that $( T - \alpha I ) ^ { m } v = 0$ Let n = dim V. Then

$$
\begin{array} { l } { 0 = ( T - \lambda I ) ^ { n } v } \\
 { \ = \big ( ( T - \alpha I ) + ( \alpha - \lambda ) I \big ) ^ { n } v } \\
 { \ = \displaystyle \sum _ { k = 0 } ^ { n } b _ { k } ( \alpha - \lambda ) ^ { n - k } ( T - \alpha I ) ^ { k } v , } \end{array}
$$

where $b _ { 0 } = 1$ and the values of the other binomial coefficients $b _ { k }$ do not matter. Apply the operator $( T - \alpha I ) ^ { m - 1 }$ to both sides of the equation above, getting

$$
0 = ( \alpha - \lambda ) ^ { n } ( T - \alpha I ) ^ { m - 1 } v .
$$

Because $( T - \alpha I ) ^ { m - 1 } v \neq 0$ , the equation above implies that $\alpha = \lambda$ , as desired.■

---

## 第 317 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { k } I ) ^ { n } \big ( ( T - \lambda _ { m } I ) ^ { n } v _ { k } \big ) = ( T - \lambda _ { m } I ) ^ { n } \big ( ( T - \lambda _ { k } I ) ^ { n } v _ { k } \big ) = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { m } I ) ^ { n } v _ { k } \neq 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { m } I ) ^ { n } v _ { 1 } , \ldots , ( T - \lambda _ { m } I ) ^ { n } v _ { m - 1 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } ( T - \lambda _ { m } I ) ^ { n } v _ { 1 } + \cdots + a _ { m - 1 } ( T - \lambda _ { m } I ) ^ { n } v _ { m - 1 } = 0 .\tag{8.13}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } = 0 .
$$

We saw earlier (5.11) that eigenvectors corresponding to distinct eigenvalues are linearly independent. Now we prove a similar result for generalized eigenvectors, with a proof that roughly follows the pattern of the proof of that earlier result.

8.12 linearly independent generalized eigenvectors

Suppose that $T \in { \mathcal { L } } ( V )$ . Then every list of generalized eigenvectors of T corresponding to distinct eigenvalues of T is linearly independent.

Proof Suppose the desired result is false. Then there exists a smallest positive integer m such that there exists a linearly dependent list $v _ { 1 } , \dots , v _ { m }$ of generalized eigenvectors of T corresponding to distinct eigenvalues $\lambda _ { 1 } , \ldots , \lambda _ { m }$ of $T$ (note that $m \geq 2$ because a generalized eigenvector is, by definition, nonzero). Thus there exist $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F }$ , none of which are 0 (because of the minimality of $m )$ , such that

$$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } = 0 .

$$

Let n = dim V. Apply $( T - \lambda _ { m } I ) ^ { n }$ to both sides of the equation above, getting

$$
a _ { 1 } ( T - \lambda _ { m } I ) ^ { n } v _ { 1 } + \cdots + a _ { m - 1 } ( T - \lambda _ { m } I ) ^ { n } v _ { m - 1 } = 0 .\tag{8.13}
$$

Suppose $k \in \{ 1 , \ldots , m - 1 \}$ . Then

$$
( T - \lambda _ { m } I ) ^ { n } v _ { k } \neq 0
$$

because otherwise $v _ { k }$ would be a generalized eigenvector of T corresponding to the distinct eigenvalues $\lambda _ { k }$ and $\lambda _ { m }$ , which would contradict 8.11. However,

$$
( T - \lambda _ { k } I ) ^ { n } \big ( ( T - \lambda _ { m } I ) ^ { n } v _ { k } \big ) = ( T - \lambda _ { m } I ) ^ { n } \big ( ( T - \lambda _ { k } I ) ^ { n } v _ { k } \big ) = 0 .
$$

Thus the last two displayed equations show that $( T - \lambda _ { m } I ) ^ { n } v _ { k }$ is a generalized eigenvector of T corresponding to the eigenvalue $\lambda _ { k }$ .

Hence

$$
( T - \lambda _ { m } I ) ^ { n } v _ { 1 } , \ldots , ( T - \lambda _ { m } I ) ^ { n } v _ { m - 1 }
$$

is a linearly dependent list (by 8.13) of m – 1 generalized eigenvectors corresponding to distinct eigenvalues, contradicting the minimality of m. This contradiction completes the proof. ■

Nilpotent Operators

Thus an operator $T \in { \mathcal { L } } ( V )$ is nilpotent if and only if every nonzero vector in V is a generalized eigenvector of T corresponding to the eigenvalue 0.

---

## 第 318 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { - 3 } } & { { 9 } } & { { 0 } } \\
 { { - 7 } } & { { 9 } } & { { 6 } } \\
 { { 4 } } & { { 0 } } & { { - 6 } } \end{array} \right)
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( 0 , 0 , z _ { 1 } , z _ { 2 } )
$$

8.15 example: nilpotent operators

(a) The operator $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ defined by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( 0 , 0 , z _ { 1 } , z _ { 2 } )
$$

is nilpotent because $T ^ { 2 } = 0 .$

(b) The operator on $\mathbf { F } ^ { 3 }$ whose matrix (with respect to the standard basis) is

$$
\left( \begin{array} { c c c } { { - 3 } } & { { 9 } } & { { 0 } } \\
 { { - 7 } } & { { 9 } } & { { 6 } } \\
 { { 4 } } & { { 0 } } & { { - 6 } } \end{array} \right)
$$

is nilpotent, as can be shown by cubing the matrix above to get the zero matrix.

(c) The operator of differentiation on $\mathcal { P } _ { m } ( \mathbf { R } )$ is nilpotent because the $( m + 1 ) ^ { \mathrm { t h } }$ derivative of every polynomial of degree at most m equals 0. Note that on this space of dimension $m + 1$ , we need to raise the nilpotent operator to the power $m + 1$ to get the 0 operator.

The next result shows that when raising a nilpotent operator to a power, we never need to use a power higher than the dimension of the space.

The next result shows that when raising a nilpotent operator to a power, we never need to use a power higher than the dimension of the space. For a slightly stronger result, see Exercise 18.

The Latin word nil means nothing or zero; the Latin word potens means having power. Thus nilpotent literally means having a power that is zero.



Proof Because T is nilpotent, there exists a positive integer $k$ such that $T ^ { k } = 0$ Thus null $T ^ { k } = V .$ Now 8.1 and 8.3 imply that null Tdim $V = V .$ Thus Tdim $^ V = 0 . \left[ \begin{array} { l l l } \end{array} \right.$



(a) To prove (a), suppose T is nilpotent. Hence there is a positive integer m such that $T ^ { m } = 0$ . This implies that T is not injective. Thus 0 is an eigenvalue of T.

---

## 第 319 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda v = T v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda ^ { m } v = T ^ { m } v = 0 .
$$

To show that T has no other eigenvalues, suppose λ is an eigenvalue of T. Then there exists a nonzero vector $v \in V$ such that

$$
\lambda v = T v .
$$

Repeatedly applying T to both sides of this equation shows that

$$
\lambda ^ { m } v = T ^ { m } v = 0 .
$$

Thus $\lambda = 0 .$ , as desired.

(b) Suppose F = C and 0 is the only eigenvalue of T. By 5.27(b), the minimal polynomial of T equals $z ^ { m }$ for some positive integer m. Thus $T ^ { m } = 0$ Hence T is nilpotent. ■

Exercise 23 shows that the hypothesis that F = C cannot be deleted in (b) of the result above.

Given an operator on V, we want to find a basis of V such that the matrix of the operator with respect to this basis is as simple as possible, meaning that the matrix contains many $0 ^ { \prime } \mathrm { s } .$ The next result shows that if T is nilpotent, then we can choose a basis of V such that the matrix of T with respect to this basis has more than half of its entries equal to 0. Later in this chapter we will do even better.

Proof Suppose (a) holds, so T is nilpotent. Thus there exists a positive integer n such that $T ^ { n } = 0$ . Now 5.29 implies that $z ^ { n }$ is a polynomial multiple of the minimal polynomial of T. Thus the minimal polynomial of T is $z ^ { m }$ for some positive integer m, proving that (a) implies (b).

Now suppose (b) holds, so the minimal polynomial of T is $z ^ { m }$ for some positive integer m. This implies, by 5.27(a), that 0 (which is the only zero of $z ^ { m } )$ is the only eigenvalue of T. This further implies, by 5.44, that there is a basis of V with respect to which the matrix of T is upper triangular. This also implies, by 5.41, that all entries on the diagonal of this matrix are 0, proving that (b) implies (c).

Now suppose (c) holds. Then 5.40 implies that $T ^ { \dim V } = 0$ . Thus T is nilpotent, proving that (c) implies (a). ■

---

## 第 320 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim \operatorname { n u l l } ( T - \lambda I ) ^ { m } \geq m .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = \mathrm { r a n g e } T ^ { 0 } \supseteq \mathrm { r a n g e } T ^ { 1 } \supseteq \cdots \supseteq \mathrm { r a n g e } T ^ { k } \supseteq \mathrm { r a n g e } T ^ { k + 1 } \supseteq \cdots ~ .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = { \mathrm { n u l l } } T \oplus { \mathrm { r a n g e } } T \iff { \mathrm { n u l l } } T ^ { 2 } = { \mathrm { n u l l } } T .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { r a n g e } T ^ { \mathrm { d i m } V } = \mathrm { r a n g e } T ^ { \mathrm { d i m } V + 1 } = \mathrm { r a n g e } T ^ { \mathrm { d i m } V + 2 } = \cdots .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { r a n g e } T ^ { m } = \mathrm { r a n g e } T ^ { m + 1 } .
$$

Exercises 8A

1 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that if dim null $T ^ { 4 } = 8$ and dim null $T ^ { 6 } = 9$ , then dim null $T ^ { m } = 9$ for all integers $m \geq 5 .$

2 Suppose $T \in { \mathcal { L } } ( V )$ , m is a positive integer, $v \in V$ , and $T ^ { m - 1 } v \neq 0$ but $T ^ { m } v = 0$ . Prove that $v , T v , T ^ { 2 } v , \ldots , T ^ { m - 1 } v$ is linearly independent.

The result in this exercise is used in the proof of 8.45.

3 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that

$$
V = { \mathrm { n u l l } } T \oplus { \mathrm { r a n g e } } T \iff { \mathrm { n u l l } } T ^ { 2 } = { \mathrm { n u l l } } T .
$$

4 Suppose $T \in { \mathcal { L } } ( V ) , \lambda \in \mathbf { F }$ , and m is a positive integer such that the minimal polynomial of T is a polynomial multiple of $( z - \lambda ) ^ { m } .$ Prove that

$$
\dim \operatorname { n u l l } ( T - \lambda I ) ^ { m } \geq m .

$$

5 Suppose $T \in { \mathcal { L } } ( V )$ and m is a positive integer. Prove that

dim null Tm ≤ m dim null T.

Hint: Exercise 22 in Section 3B may be useful.

6 Suppose $T \in { \mathcal { L } } ( V )$ . Show that

$$
V = \mathrm { r a n g e } T ^ { 0 } \supseteq \mathrm { r a n g e } T ^ { 1 } \supseteq \cdots \supseteq \mathrm { r a n g e } T ^ { k } \supseteq \mathrm { r a n g e } T ^ { k + 1 } \supseteq \cdots ~ .
$$

7 Suppose $T \in { \mathcal { L } } ( V )$ and m is a nonnegative integer such that

$$
\mathrm { r a n g e } T ^ { m } = \mathrm { r a n g e } T ^ { m + 1 } .
$$

Prove that range $T ^ { k } = { \mathrm { r a n g e } } T ^ { m }$ for all $k > m .$

8 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that

$$
\mathrm { r a n g e } T ^ { \mathrm { d i m } V } = \mathrm { r a n g e } T ^ { \mathrm { d i m } V + 1 } = \mathrm { r a n g e } T ^ { \mathrm { d i m } V + 2 } = \cdots .

$$

9 Suppose $T \in { \mathcal { L } } ( V )$ and m is a nonnegative integer. Prove that

10 Define $T \in { \mathcal { L } } ( C ^ { 2 } )$ by $T ( w , z ) = ( z , 0 )$ . Find all generalized eigenvectors of T.

11 Suppose that $T \in { \mathcal { L } } ( V )$ . Prove that there is a basis of V consisting of generalized eigenvectors of T if and only if the minimal polynomial of $T$ equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$

Assume $\mathbf { F } = \mathbf { R }$ because the case ${ \bf F } = { \bf C }$ follows from 5.27(b) and 8.9.

This exercise states that the condition for there to be a basis of V consisting of generalized eigenvectors of T is the same as the condition for there to be a basis with respect to which T has an upper-triangular matrix (see 5.44)

Caution: If T has an upper-triangular matrix with respect to a basis $v _ { 1 } , \ldots , v _ { n }$ of V, then $v _ { 1 }$ is an eigenvector of T but it is not necessarily true that $v _ { 2 } , \ldots , v _ { n }$ are generalized eigenvectors of T.

---

## 第 321 页

Suppose $T \in { \mathcal { L } } ( V )$ is such that every nonzero vector in V is a generalized eigenvector of T. Prove that there exists $\lambda \in \mathbf { F }$ such that $T - \lambda I$ is nilpotent.

Suppose $S , T \in { \mathcal { L } } ( V )$ and ST is nilpotent. Prove that TS is nilpotent.

Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent and $T \neq 0$ Prove T is not diagonalizable.

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that T is diagonalizable if and only if every generalized eigenvector of T is an eigenvector of T.

For ${ \bf F } = { \bf C } $ , this exercise adds another equivalence to the list of conditions for diagonalizability in 5.55.

(a) Give an example of nilpotent operators $S , T$ on the same vector space such that neither $S + T$ nor ST is nilpotent.

(b) Suppose S, $T \in { \mathcal { L } } ( V )$ are nilpotent and $S T = T S$ . Prove that $S + T$ and ST are nilpotent.

(b) Suppose S, $T \in { \mathcal { L } } ( V )$ are nilpotent and $S T = T S$ . Prove that $S + T$ and ST are nilpotent.

Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent and m is a positive integer such that $T ^ { m } = 0$

(a) Prove that $I - T$ is invertible and that $( I - T ) ^ { - 1 } = I + T + \cdots + T ^ { m - 1 }$

(b) Explain how you would guess the formula above.

Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent. Prove that $T ^ { 1 + \mathrm { d i m } \mathrm { r a n g e } T } = 0$

If dim range $T < \dim V - 1$ , then this exercise improves 8.16.

Suppose $T \in { \mathcal { L } } ( V )$ is not nilpotent. Show that

V = null Tdim V−1 ⊕ range $T ^ { \dim V - 1 } .$

For operators that are not nilpotent, this exercise improves 8.4.

20 Suppose V is an inner product space and $T \in { \mathcal { L } } ( V )$ is normal and nilpotent.

20 Suppose V is an inner product space and $T \in { \mathcal { L } } ( V )$ is normal and nilpotent. Prove that $T = 0 ,$

21 Suppose $T \in { \mathcal { L } } ( V )$ is such that null Tdim $^ { V - 1 } \neq$ null $T ^ { \dim V } .$ Prove that T is nilpotent and that dim null $T ^ { k } = k$ for every integer k with $0 \leq k \leq \dim V .$

22 Suppose $T \in { \mathcal { L } } ( \mathbf { C } ^ { 5 } )$ is such that range $T ^ { 4 } \neq \mathrm { r a n g e } T ^ { 5 } .$ Prove that T is nilpotent.

23 Give an example of an operator T on a finite-dimensional real vector space such that 0 is the only eigenvalue of T but T is not nilpotent.

This exercise shows that (b) in 8.17 does not hold without the hypothesis that $\mathbf { F } = \mathbf { C } .$

24 For each item in Example 8.15, find a basis of the domain vector space such that the matrix of the nilpotent operator with respect to that basis has the upper-triangular form promised by 8.18(c).

25 Suppose that V is an inner product space and $T \in { \mathcal { L } } ( V )$ is nilpotent. Show that there is an orthonormal basis of V with respect to which the matrix of T has the upper-triangular form promised by 8.18(c).

Show that there is an orthonormal basis of V with respect to which the matrix of T has the upper-triangular form promised by 8.18(c).

12 13 14 15 16 17 18 19 20 21 22 23 24 25

---

## 第 322 页

8B Generalized Eigenspace Decomposition

Generalized Eigenspaces

---

## 第 323 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
G ( \lambda _ { k } , T ) = \mathrm { n u l l } ( T - \lambda _ { k } I ) ^ { \dim V } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } + \cdots + v _ { m } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T ) ,
$$

In Example 8.21, the domain space ${ \bf C } ^ { 3 }$ is the direct sum of the generalized eigenspaces of the operator T in that example. Our next result shows that this behavior holds in general. Specifically, the following major result shows that if ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ , then V is the direct sum of the generalized eigenspaces of T, each of which is invariant under T and on which T is a nilpotent operator plus a scalar multiple of the identity. Thus the next result achieves our goal of decomposing V into invariant subspaces on which T has a known behavior.

As we will see, the proof follows from putting together what we have learned about generalized eigenspaces and then using our result that for each operator $T \in { \mathcal { L } } ( V )$ , there exists a basis of V consisting of generalized eigenvectors of T.



Proof

(a) Suppose $k \in \{ 1 , \ldots , m \}$ . Then 8.20 shows that

$$
G ( \lambda _ { k } , T ) = \mathrm { n u l l } ( T - \lambda _ { k } I ) ^ { \dim V } .
$$

Thus 5.18, with $p ( z ) \ = \ ( z - \lambda _ { k } ) ^ { \dim V } ,$ implies that $G ( \lambda _ { k } , T )$ is invariant under T, proving (a)

(b) Suppose $k \in \{ 1 , \ldots , m \} .

\ \mathrm { I f } \ v \in G ( \lambda _ { k } , T )$ , then $( T - \lambda _ { k } I ) ^ { \dim V } v = 0 ( { \tt b y 8 . 2 0 } )$ Thus $\big ( ( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) } \big ) ^ { \dim V } \ = \ 0 \ :$ Hence $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ is nilpotent, proving (b).

(c) To show that $G ( \lambda _ { 1 } , T ) + \cdots + G ( \lambda _ { m } , T )$ is a direct sum, suppose

$$
v _ { 1 } + \cdots + v _ { m } = 0 ,
$$

where each $v _ { k }$ is in $G ( \lambda _ { k } , T )$ . Because generalized eigenvectors of T corresponding to distinct eigenvalues are linearly independent (by 8.12), this implies that each $v _ { k }$ equals 0. Thus $G ( \lambda _ { 1 } , T ) + \cdots + G ( \lambda _ { m } , T )$ is a direct sum (by 1.45).

Finally, each vector in V can be written as a finite sum of generalized eigenvectors of T (by 8.9). Thus

$$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T ) ,
$$

proving (c).

Thus

$$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T ) ,
$$

proving (c).

For the analogous result when $\mathbf { F } = \mathbf { R }$ , see Exercise 8.

---

## 第 324 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim \operatorname { n u l l } ( T - \lambda I ) ^ { \dim V } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 6 z _ { 1 } + 3 z _ { 2 } + 4 z _ { 3 } , 6 z _ { 2 } + 2 z _ { 3 } , 7 z _ { 3 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
G ( 6 , T ) = \mathrm { s p a n } \big ( ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) \big ) \quad \mathrm { a n d } \quad G ( 7 , T ) = \mathrm { s p a n } \big ( ( 1 0 , 2 , 1 ) \big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 6 } } & { { 3 } } & { { 4 } } \\
 { { 0 } } & { { 6 } } & { { 2 } } \\
 { { 0 } } & { { 0 } } & { { 7 } } \end{array} \right) .
$$

Multiplicity of an Eigenvalue

If V is a complex vector space and $T \in { \mathcal { L } } ( V )$ , then the decomposition of V provided by the generalized eigenspace decomposition (8.22) can be a powerful tool. The dimensions of the subspaces involved in this decomposition are sufficiently important to get a name, which is given in the next definition.

8.23 definition: multiplicity

• Suppose $T \in { \mathcal { L } } ( V )$ . The multiplicity of an eigenvalue λ of $T$ is defined to be the dimension of the corresponding generalized eigenspace $G ( \lambda , T )$

• In other words, the multiplicity of an eigenvalue λ of $T$ equals

$$
\dim \operatorname { n u l l } ( T - \lambda I ) ^ { \dim V } .
$$

The second bullet point above holds because $G ( \lambda , T ) = \mathrm { n u l l } ( T - \lambda I ) ^ { \dim V }$ (see 8.20).

8.24 example: multiplicity of each eigenvalue of an operator

Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is defined by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 6 z _ { 1 } + 3 z _ { 2 } + 4 z _ { 3 } , 6 z _ { 2 } + 2 z _ { 3 } , 7 z _ { 3 } ) .

$$

The matrix of T (with respect to the standard basis) is

$$
\left( \begin{array} { c c c } { { 6 } } & { { 3 } } & { { 4 } } \\
 { { 0 } } & { { 6 } } & { { 2 } } \\
 { { 0 } } & { { 0 } } & { { 7 } } \end{array} \right) .
$$

The eigenvalues of $T$ are the diagonal entries 6 and $^ { 7 , }$ as follows from 5.41. You can verify that the generalized eigenspaces of $T$ are as follows:

$$
G ( 6 , T ) = \mathrm { s p a n } \big ( ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) \big ) \quad \mathrm { a n d } \quad G ( 7 , T ) = \mathrm { s p a n } \big ( ( 1 0 , 2 , 1 ) \big ) .
$$

Thus the eigenvalue 6 has multiplicity $2$ and the eigenvalue 7 has multiplicity 1. The direct sum $\mathbf { C } ^ { 3 } = G ( 6 , T ) \oplus G ( 7 , T )$ is the generalized eigenspace decomposition promised by 8.22. A basis of ${ \bf C } ^ { 3 }$ consisting of generalized eigenvectors of $T _ { \ast }$ as promised by 8.9, is $( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) , ( 1 0 , 2 , 1 )$ .

There does no vectors of this operator. vectors of this onerator

In this example, the multiplicity of each eigenvalue equals the number of times that eigenvalue appears on the diagonal of an upper-triangular matrix representing the operator. This behavior always happens, as we will see in 8.31.

. There does not exist a basis of ${ \bf C } ^ { 3 }$ consisting of eigen-

In the example above, the sum of the multiplicities of the eigenvalues of T equals 3, which is the dimension of the domain of T. The next result shows that this holds for all operators on finite-dimensional complex vector spaces.

---

## 第 325 页

Proof The desired result follows from the generalized eigenspace decomposition (8.22) and the formula for the dimension of a direct sum (see 3.94). ■

The terms algebraic multiplicity and geometric multiplicity are used in some books. In case you encounter this terminology, be aware that the algebraic multiplicity is the same as the multiplicity defined here and the geometric multiplicity is the dimension of the corresponding eigenspace. In other words, if $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T, then

algebraic multiplicity of $\lambda = \dim \operatorname { n u l l } ( T - \lambda I ) ^ { \dim V } = \dim G ( \lambda , T ) .$

geometric multiplicity of λ = dim null(T − λI) = dim E(λ, T).

Note that as defined above, the algebraic multiplicity also has a geometric meaning as the dimension of a certain null space. The definition of multiplicity given here is cleaner than the traditional definition that involves determinants; 9.62 implies that these definitions are equivalent.

If V is an inner product space, $T \in { \mathcal { L } } ( V )$ is normal, and λ is an eigenvalue of T, then the algebraic multiplicity of λ equals the geometric multiplicity of λ, as can be seen from applying Exercise 27 in Section 7A to the normal operator $T - \lambda I$ .

As a special case, the singular values of $S \in { \mathcal { L } } ( V , W )$ (here V and W are both finite-dimensional inner product spaces) depend on the multiplicities (either algebraic or geometric) of the eigenvalues of the self-adjoint operator $S ^ { \ast } S$

The next definition associates a monic polynomial with each operator on a finite-dimensional complex vector space.



8.27 example: the characteristic polynomial of an operator

Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is defined as in Example 8.24. Because the eigenvalues of T are 6, with multiplicity 2, and 7, with multiplicity 1, we see that the characteristic polynomial of T is $( z - 6 ) ^ { 2 } ( z - 7 )$

---

## 第 326 页

312 Chapter 8 Operators on Complex Vector Spaces

---

## 第 327 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
m _ { \lambda } \leq d _ { \lambda }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T { \boldsymbol { v } } _ { k } = { \boldsymbol { u } } _ { k } + \lambda _ { k } { \boldsymbol { v } } _ { k }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { d i m } \mathrm { n u l l } T \leq d .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim \operatorname { r a n g e } T \geq n - d .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim \operatorname { n u l l } T ^ { n } \leq d .
$$

Now we can prove that the result suggested by Example 8.24 holds for all operators on finite-dimensional complex vector spaces.

8.31 multiplicity of an eigenvalue equals number of times on diagonal

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Suppose $v _ { 1 } , \ldots , v _ { n }$ is a basis of V such that $\mathcal { M } ( T , ( v _ { 1 } , \ldots , v _ { n } ) )$ is upper triangular. Then the number of times that each eigenvalue λ of T appears on the diagonal of $\mathcal { M } ( T , ( v _ { 1 } , \ldots , v _ { n } ) )$ equals the multiplicity of λ as an eigenvalue of T.

Proof Let $A = { \mathcal { M } } ( T , ( v _ { 1 } , \ldots , v _ { n } ) )$ . Thus A is an upper-triangular matrix. Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ denote the entries on the diagonal of A. Thus for each $k \in \{ 1 , \ldots , n \}$ we have

$$
T { \boldsymbol { v } } _ { k } = { \boldsymbol { u } } _ { k } + \lambda _ { k } { \boldsymbol { v } } _ { k }
$$

for some $u _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \dotsc , v _ { k - 1 } )$ .

Hence if $k \in \{ 1 , \ldots , n \}$ and $\lambda _ { k } \neq 0$ , then $T v _ { k }$ is not a linear combination of $T v _ { 1 } , \ldots , T v _ { k - 1 }$ . The linear dependence lemma (2.19) now implies that the list of those $T v _ { k }$ such that $\lambda _ { k } \neq 0$ is linearly independent.

Let d denote the number of indices $k \in \{ 1 , \ldots , n \}$ such that $\lambda _ { k } = 0$ . The conclusion of the previous paragraph implies that

$$
\dim \operatorname { r a n g e } T \geq n - d .
$$

Because $n = \dim V = \dim \mathrm { n u l l } T + \dim$ range T, the inequality above implies that

$$
\mathrm { d i m } \mathrm { n u l l } T \leq d .
$$

The matrix of the operator $T ^ { n }$ with respect to the basis $v _ { 1 } , \ldots , v _ { n }$ is the uppertriangular matrix $A ^ { n }$ , which has diagonal entries $\lambda _ { 1 } ^ { n } , \ldots , \lambda _ { n } ^ { n }$ [see Exercise 2(b) in Section 5C].

Because $\lambda _ { k } ^ { n } = 0$ if and only if $\lambda _ { k } = 0$ , the number of times that 0 appears on the diagonal of $A ^ { n }$ equals d. Thus applying 8.32 with T replaced with $T ^ { n } .$ , we have

$$
\dim \operatorname { n u l l } T ^ { n } \leq d .
$$

For λ an eigenvalue of T, let $m _ { \lambda }$ denote the multiplicity of λ as an eigenvalue of T and let $d _ { \lambda }$ denote the number of times that λ appears on the diagonal of A. Replacing T in 8.33 with $T - \lambda I$ , we see that

8.34

$$
m _ { \lambda } \leq d _ { \lambda }
$$

for each eigenvalue λ of T. The sum of the multiplicities $m _ { \lambda }$ over all eigenvalues λ of T equals n, the dimension of V (by 8.25). The sum of the numbers $d _ { \lambda }$ over all eigenvalues λ of T also equals n, because the diagonal of A has length n.

Thus summing both sides of 8.34 over all eigenvalues λ of T produces an equality. Hence 8.34 must actually be an equality for each eigenvalue λ of T. Thus the multiplicity of λ as an eigenvalue of T equals the number of times that λ appears on the diagonal of A, as desired. ■

---

## 第 328 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A _ { 1 } = { \left( \begin{array} { l } { 4 } \end{array} \right) } , \quad A _ { 2 } = { \left( \begin{array} { l l } { 2 } & { - 3 } \\
 { 0 } & { 2 } \end{array} \right) } , \quad A _ { 3 } = { \left( \begin{array} { l l } { 1 } & { 7 } \\
 { 0 } & { 1 } \end{array} \right) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c c c } { { \left( \begin{array} { c } { { 4 } } \end{array} \right) } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { \left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 0 } } & { { 2 } } \end{array} \right) } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \left( \begin{array} { c c } { { 1 } } & { { 7 } } \\
 { { 0 } } & { { 1 } } \end{array} \right)

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { A _ { 2 } } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { 3 } } } \end{array} \right) ,
$$

Block Diagonal Matrices

To interpret our results in matrix form, we make the following definition, generalizing the notion of a diagonal matrix. If each matrix $A _ { k }$ in the definition below

Often we can understand a matrix better by thinking of it as composed of smaller matrices.

is a 1-by-1 matrix, then we actually have a diagonal matrix.

8.35 definition: block diagonal matrix

A block diagonal matrix is a square matrix of the form

$$
\left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

where $A _ { 1 } , \ldots , A _ { m }$ are square matrices lying along the diagonal and all other entries of the matrix equal 0.

8.

8.36 example: a block diagonal matrix

The 5-by-5 matrix

$$
A = \left( \begin{array} { c c c c c } { { \left( \begin{array} { c } { { 4 } } \end{array} \right) } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { \left( \begin{array} { c c } { { 2 } } & { { - 3 } } \\
 { { 0 } } & { { 2 } } \end{array} \right) } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \left( \begin{array} { c c } { { 1 } } & { { 7 } } \\
 { { 0 } } & { { 1 } } \end{array} \right) } } \end{array} \right)
$$

is a block diagonal matrix with

$$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { A _ { 2 } } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { 3 } } } \end{array} \right) ,

$$

where

$$
A _ { 1 } = { \left( \begin{array} { l } { 4 } \end{array} \right) } , \quad A _ { 2 } = { \left( \begin{array} { l l } { 2 } & { - 3 } \\
 { 0 } & { 2 } \end{array} \right) } , \quad A _ { 3 } = { \left( \begin{array} { l l } { 1 } & { 7 } \\
 { 0 } & { 1 } \end{array} \right) } .
$$

Here the inner matrices in the 5-by-5 matrix above are blocked off to show how we can think of it as a block diagonal matrix.

Note that in the example above, each of $A _ { 1 } , A _ { 2 } , A _ { 3 }$ is an upper-triangular matrix whose diagonal entries are all equal. The next result shows that with respect to an appropriate basis, every operator on a finite-dimensional complex vector space has a matrix of this form. Note that this result gives us many more zeros in the matrix than are needed to make it upper triangular.

---

## 第 329 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( { \begin{array} { c c } { { \left( { \begin{array} { c c } { { 6 } } & { { 3 } } \\
 { { 0 } } & { { 6 } } \end{array} } \right) } } & { { \begin{array} { c } { { 0 } } \\
 { { 0 } } \\
 { { 0 } } \end{array} } } \end{array} } \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A _ { k } = \left( \begin{array} { c c c } { { \lambda _ { k } } } & { { } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { k } } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 6 } } & { { 3 } } & { { 4 } } \\
 { { 0 } } & { { 6 } } & { { 2 } } \\
 { { 0 } } & { { 0 } } & { { 7 } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
G ( 6 , T ) = \mathrm { s p a n } \big ( ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) \big ) \quad \mathrm { a n d } \quad G ( 7 , T ) = \mathrm { s p a n } \big ( ( 1 0 , 2 , 1 ) \big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

8.37 block diagonal matrix with upper-triangular blocks

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ be the distinct eigenvalues of $T ,$ with multiplicities $d _ { 1 } , \ldots , d _ { m }$ Then there is a basis of $V$ with respect to which $T$ has a block diagonal matrix of the form

$$
\left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

where each $A _ { k }$ is a $d _ { k } { \mathrm { - b y } } { \mathrm { - } } d _ { k }$ upper-triangular matrix of the form

$$
A _ { k } = \left( \begin{array} { c c c } { { \lambda _ { k } } } & { { } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { k } } } \end{array} \right) .
$$

Proof Each $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ is nilpotent (see 8.22).

$$

Proof Each $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ is nilpotent (see 8.22). For each $k ,$ choose a basis of $G ( \lambda _ { k } , T )$ , which is a vector space of dimension $d _ { k }$ , such that the matrix of $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ with respect to this basis is as in $8 . 1 8 ( \mathrm { c } )$ . Thus with respect to this basis, the matrix of $T | _ { G ( \lambda _ { k } , T ) }$ , which equals $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) } + \lambda _ { k } I | _ { G ( \lambda _ { k } , T ) } ,$ looks like the desired form shown above for $A _ { k }$

The generalized eigenspace decomposition (8.22) shows that putting together the bases of the $G ( \lambda _ { k } , T ) ^ { \dag }$ s chosen above gives a basis of $V .$ The matrix of $T$ with respect to this basis has the desired form.

■

8.38 example: block diagonal matrix via generalized eigenvectors

Let $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ be defined by $T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 6 z _ { 1 } + 3 z _ { 2 } + 4 z _ { 3 } , 6 z _ { 2 } + 2 z _ { 3 } , 7 z _ { 3 } )$ The matrix of T (with respect to the standard basis) is

$$
\left( \begin{array} { c c c } { { 6 } } & { { 3 } } & { { 4 } } \\
 { { 0 } } & { { 6 } } & { { 2 } } \\
 { { 0 } } & { { 0 } } & { { 7 } } \end{array} \right) ,
$$

which is an upper-triangular matrix but is not of the form promised by 8.37. As we saw in Example 8.24, the eigenvalues of $T$ are 6 and $7 ;$ also,

$$
G ( 6 , T ) = \mathrm { s p a n } \big ( ( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) \big ) \quad \mathrm { a n d } \quad G ( 7 , T ) = \mathrm { s p a n } \big ( ( 1 0 , 2 , 1 ) \big ) .

$$

We also saw that a basis of ${ \bf C } ^ { 3 }$ consisting of generalized eigenvectors of $T$ is $( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) , ( 1 0 , 2 , 1 ) .$

The matrix of T with respect to this basis is

$$
\left( { \begin{array} { c c } { { \left( { \begin{array} { c c } { { 6 } } & { { 3 } } \\
 { { 0 } } & { { 6 } } \end{array} } \right) } } & { { \begin{array} { c } { { 0 } } \\
 { { 0 } } \\
 { { 0 } } \end{array} } } \end{array} } \right) ,
$$

which is a matrix of the block diagonal form promised by 8.37.

---

## 第 330 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
| \lambda _ { 1 } | ^ { 2 } + \cdots + | \lambda _ { n } | ^ { 2 } \leq \| T e _ { 1 } \| ^ { 2 } + \cdots + \| T e _ { n } \| ^ { 2 } .
$$

Exercises 8B

1 Define $T \in \mathcal { L } ( \mathbf { C } ^ { 2 } )$ by $T ( w , z ) = ( - z , w )$ . Find the generalized eigenspaces corresponding to the distinct eigenvalues of $T .$

2 Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Prove that $\begin{array} { r } { G ( \lambda , T ) = G \Bigl ( \frac { 1 } { \lambda } , T ^ { - 1 } \Bigr ) } \end{array}$ for every $\lambda \in \mathbf { F }$ with $\lambda \neq 0 .$

3 Suppose $T \in { \mathcal { L } } ( V )$ . Suppose $S \in { \mathcal { L } } ( V )$ is invertible. Prove that T and $S ^ { - 1 } \bar { T } S$ have the same eigenvalues with the same multiplicities.

4 Suppose dim $V \geq 2$ and $T \in { \mathcal { L } } ( V )$ is such that null Tdim $V { - } 2 \neq$ null $T ^ { \dim V - 1 } ,$ Prove that T has at most two distinct eigenvalues.

5 Suppose $T \in { \mathcal { L } } ( V )$ and 3 and 8 are eigenvalues of T. Let $n = \dim V .$ Prove that $V = ( \mathrm { n u l l } T ^ { n - 2 } )$ ⊕ $( { \mathrm { r a n g e } } T ^ { n - 2 } )$

6 Suppose $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T. Explain why the exponent of $z - \lambda$ in the factorization of the minimal polynomial of T is the smallest positive integer m such that $( T - \lambda I ) ^ { m } | _ { G ( \lambda , T ) } = 0 .$

7 Suppose $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T with multiplicity d. Prove that $G ( \lambda , T ) = \mathrm { { n u l l } } ( T - \lambda I ) ^ { d } .$

If d < dim V, then this exercise improves 8.20.

8 Suppose $T \in { \mathcal { L } } ( V )$ and $\lambda _ { 1 } , \ldots , \lambda _ { m }$ are the distinct eigenvalues of T. Prove that

$$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T )
$$

if and only if the minimal polynomial of T equals $( z - \lambda _ { 1 } ) ^ { k _ { 1 } } \cdots ( z - \lambda _ { m } ) ^ { k _ { m } }$ for some positive integers $k _ { 1 } , \ldots , k _ { m }$

The case ${ \textbf { F } } = { \textbf { C } }$ follows immediately from 5.27(b) and the generalized eigenspace decomposition (8.22); thus this exercise is interesting only when $\mathbf { F } = \mathbf { R } .$

Suppose ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ . Prove that there exist $D , N \in \mathcal { L } ( V )$ such that $T = D + N$ , the operator D is diagonalizable, N is nilpotent, and $D N = N D$

Suppose V is a complex inner product space, $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V, and $T \in { \mathcal { L } } ( V )$ .

Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ be the eigenvalues of T, each included as many times as its multiplicity. Prove that

$$
| \lambda _ { 1 } | ^ { 2 } + \cdots + | \lambda _ { n } | ^ { 2 } \leq \| T e _ { 1 } \| ^ { 2 } + \cdots + \| T e _ { n } \| ^ { 2 } .
$$

See the comment after Exercise 5 in Section $7 A .$

11 Give an example of an operator on $\mathbf { C } ^ { 4 }$ whose characteristic polynomial equals $( z - 7 ) ^ { 2 } ( z - 8 ) ^ { 2 }$

---

## 第 331 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { \ n u l l } ( T - \lambda I ) ^ { m } = \mathrm { n u l l } ( T - \lambda I ) ^ { m + 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = V _ { 1 } \oplus \cdots \oplus V _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { r a n g e } ( T - \lambda I ) ^ { m } = \mathrm { r a n g e } ( T - \lambda I ) ^ { m + 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } , z _ { 6 } ) = ( 0 , z _ { 1 } , z _ { 2 } , 0 , z _ { 4 } , 0 ) .
$$

12 Give an example of an operator on $\mathbf { C } ^ { 4 }$ whose characteristic polynomial equals $( z - 1 ) ( z - 5 ) ^ { 3 }$ and whose minimal polynomial equals $( z - 1 ) ( z - 5 ) ^ { 2 }$

13 Give an example of an operator on $\mathbf { C } ^ { 4 }$ whose characteristic and minimal polynomials both equal $z ( z - 1 ) ^ { 2 } ( z - 3 )$

14 Give an example of an operator on $\mathbf { C } ^ { 4 }$ whose characteristic polynomial equals $z ( z - 1 ) ^ { 2 } ( z - 3 )$ and whose minimal polynomial equals $z ( z - 1 ) ( z - 3 )$

15 Let T be the operator on $\mathbf { C } ^ { 4 }$ defined by $T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( 0 , z _ { 1 } , z _ { 2 } , z _ { 3 } )$ . Find the characteristic polynomial and the minimal polynomial of T.

16 Let T be the operator on $\mathbf { C } ^ { 6 }$ defined by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } , z _ { 6 } ) = ( 0 , z _ { 1 } , z _ { 2 } , 0 , z _ { 4 } , 0 ) .

$$

Find the characteristic polynomial and the minimal polynomial of $T$

Suppose ${ \bf F } = { \bf C }$ and $P \in { \mathcal { L } } ( V )$ is such that $P ^ { 2 } = P .$ Prove that the characteristic polynomial of P is $z ^ { m } ( z { - } 1 ) ^ { n } ,$ , where m = dim null P and n = dim range P.

Suppose $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T. Explain why the following four numbers equal each other.

(a) The exponent of $z - \lambda$ in the factorization of the minimal polynomial of $T .$

(b) The smallest positive integer m such that $( T - \lambda I ) ^ { m } | _ { G ( \lambda , T ) } = 0 .$

(c) The smallest positive integer m such that

$$
\mathrm { \ n u l l } ( T - \lambda I ) ^ { m } = \mathrm { n u l l } ( T - \lambda I ) ^ { m + 1 } .
$$

(d) The smallest positive integer m such that

$$
\mathrm { r a n g e } ( T - \lambda I ) ^ { m } = \mathrm { r a n g e } ( T - \lambda I ) ^ { m + 1 } .
$$

Suppose ${ \bf F } = { \bf C }$ and $S \in { \mathcal { L } } ( V )$ is a unitary operator. Prove that the constant term in the characteristic polynomial of S has absolute value 1.

Prove that the constant term in the characteristic polynomial of S has absolute value 1.

Suppose that F = C and $V _ { 1 } , \ldots , V _ { m }$ are nonzero subspaces of V such that

$$
V = V _ { 1 } \oplus \cdots \oplus V _ { m } .
$$

Suppose $T \in { \mathcal { L } } ( V )$ and each $V _ { k }$ is invariant under T. For each $k .$ let $p _ { k }$ denote the characteristic polynomial of $T | _ { V _ { k } }$ . Prove that the characteristic polynomial of T equals $p _ { 1 } \cdots p _ { m }$

Suppose $p , q \in \mathcal { P } ( \mathbf { C } )$ are monic polynomials with the same zeros and $q$ is a polynomial multiple of $p .$ Prove that there exists $T \in { \mathcal { L } } ( \mathbf { C } ^ { \deg q } )$ such that the characteristic polynomial of T is $q$ and the minimal polynomial of $T$ is $p _ { \cdot }$

This exercise implies that every monic polynomial is the characteristic polynomial of some operator.

12 13 14 15 16 17 18 19 20 21

---

## 第 332 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A B = \left( \begin{array} { c c c } { { A _ { 1 } B _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } B _ { m } } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) , \quad B = \left( \begin{array} { c c c } { { B _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { B _ { m } } } \end{array} \right) ,
$$

22 Suppose A and B are block diagonal matrices of the form

$$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) , \quad B = \left( \begin{array} { c c c } { { B _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { B _ { m } } } \end{array} \right) ,
$$

where $A _ { k }$ and $B _ { k }$ are square matrices of the same size for each $k = 1 , \ldots , m$ Show that AB is a block diagonal matrix of the form

$$
A B = \left( \begin{array} { c c c } { { A _ { 1 } B _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } B _ { m } } } \end{array} \right) .

$$

Suppose ${ \bf F } = { \bf R } , T \in \mathcal { L } ( V )$ , and $\lambda \in \mathbf { C }$

(a) Show that $u + i v \in G ( \lambda , T _ { \mathsf { C } } )$ if and only if $u - i v \in G ( \overline { { \lambda } } , T _ { \mathbf { C } } )$

(b) Show that the multiplicity of λ as an eigenvalue of $T _ { \mathbf { C } }$ equals the multiplicity of $\overline { { \lambda } }$ as an eigenvalue of $T _ { \mathbf { C } }$

(c) Use (b) and the result about the sum of the multiplicities (8.25) to show that if dim V is an odd number, then $T _ { \mathbf { C } }$ has a real eigenvalue.

(d) Use (c) and the result about real eigenvalues of $T _ { \mathbf { C } }$ (Exercise 17 in Section 5A) to show that if dim V is an odd number, then T has an eigenvalue (thus giving an alternative proof of 5.34).

See Exercise 33 in Section 3B for the definition of the complexification $T _ { \mathbf { C } }$

23

---

## 第 333 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
I + a _ { 1 } T + a _ { 2 } T ^ { 2 } + \cdots + a _ { m - 1 } T ^ { m - 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \sqrt { 1 + x } } = 1 + a _ { 1 } x + a _ { 2 } x ^ { 2 } + \cdots .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \bigl ( I { + } a _ { 1 } T + a _ { 2 } T ^ { 2 } + a _ { 3 } T ^ { 3 } + \cdots + a _ { m - 1 } T ^ { m - 1 } \bigr ) ^ { 2 } } \\
 & { \qquad = I + 2 a _ { 1 } T + \bigl ( 2 a _ { 2 } + a _ { 1 } ^ { 2 } \bigr ) T ^ { 2 } + ( 2 a _ { 3 } + 2 a _ { 1 } a _ { 2 } ) T ^ { 3 } + \cdots } \\
 & { \qquad + ( 2 a _ { m - 1 } + \mathrm { t e r m s ~ i n v o l v i n g ~ } a _ { 1 } , \ldots , a _ { m - 2 } ) T ^ { m - 1 } . } \end{array}
$$

8C Consequences of Generalized Eigenspace Decomposition

Square Roots of Operators

Recall that a square root of an operator $T \in { \mathcal { L } } ( V )$ is an operator $R \in { \mathcal { L } } ( V )$ such that $R ^ { 2 } = T$ (see 7.36). Every complex number has a square root, but not every operator on a complex vector space has a square root. For example, the operator on ${ \bf C } ^ { 3 }$ defined by $T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( z _ { 2 } , z _ { 3 } , 0 )$ does not have a square root, as you are asked to show in Exercise 1. The noninvertibility of that operator is no accident, as we will soon see. We begin by showing that the identity plus any nilpotent operator has a square root.



Proof Consider the Taylor series for the function $\sqrt { 1 + x }$

$$
{ \sqrt { 1 + x } } = 1 + a _ { 1 } x + a _ { 2 } x ^ { 2 } + \cdots .
$$

We do not find an explicit formula for the coefficients or worry about whether the infinite sum converges because we use this equation only as motivation.

Because $\begin{array} { r } { a _ { 1 } \ = \ \frac { 1 } { 2 } } \end{array}$ the formula above implies that $1 + { \frac { x } { 2 } }$ is a good estimate $f o r \sqrt { 1 + x }$ when x is small.

Because $T$ is nilpotent, $T ^ { m } = 0$ for

some positive integer m. In $8 . 4 0 ,$ suppose we replace x with $T$ and 1 with I. Then the infinite sum on the right side becomes a finite sum (because $T ^ { k } = 0$ for all $k \geq m )$ . Thus we guess that there is a square root of $I + T$ of the form

$$
I + a _ { 1 } T + a _ { 2 } T ^ { 2 } + \cdots + a _ { m - 1 } T ^ { m - 1 } .

$$

Having made this guess, we can try to choose $a _ { 1 } , a _ { 2 } , \dots , a _ { m - 1 }$ such that the operator above has its square equal to $I + T$ Now

$$
\begin{array} { r l } & { \bigl ( I { + } a _ { 1 } T + a _ { 2 } T ^ { 2 } + a _ { 3 } T ^ { 3 } + \cdots + a _ { m - 1 } T ^ { m - 1 } \bigr ) ^ { 2 } } \\
 & { \qquad = I + 2 a _ { 1 } T + \bigl ( 2 a _ { 2 } + a _ { 1 } ^ { 2 } \bigr ) T ^ { 2 } + ( 2 a _ { 3 } + 2 a _ { 1 } a _ { 2 } ) T ^ { 3 } + \cdots } \\
 & { \qquad + ( 2 a _ { m - 1 } + \mathrm { t e r m s ~ i n v o l v i n g ~ } a _ { 1 } , \ldots , a _ { m - 2 } ) T ^ { m - 1 } . } \end{array}
$$

We want the right side of the equation above to equal $I + T$ Hence choose $a _ { 1 }$ such that $2 a _ { 1 } = 1$ (thus $a _ { 1 } = 1 / 2 )$ .

Next, choose $a _ { 2 }$ such that $2 a _ { 2 } + a _ { 1 } ^ { 2 } = 0$ (thus $a _ { 2 } = - 1 / 8 )$ . Then choose $a _ { 3 }$ such that the coefficient of $T ^ { 3 }$ on the right side of the equation above equals 0 (thus $a _ { 3 } = 1 / 1 6 )$ . Continue in this fashion for each $k = 4 , \ldots , m - 1$ , at each step solving for $a _ { k }$ so that the coefficient of $T ^ { k }$ on the right side of the equation above equals 0. Actually we do not care about the explicit formula for the $\boldsymbol { a } _ { k } \mathbf { \dot { s } }$ . We only need to know that some choice of the $\boldsymbol { a } _ { k } \mathbf { \dot { s } }$ gives a square root of $I + T$ ■

---

## 第 334 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T | _ { G ( \lambda _ { k } , T ) } = \lambda _ { k } \Bigg ( I + \frac { T _ { k } } { \lambda _ { k } } \Bigg )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
z = r ( \cos \theta + i \sin \theta ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
R v = R _ { 1 } u _ { 1 } + \cdots + R _ { m } u _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: where r is the length of the line segment in the complex plane from the origin to $z$ and $\theta$ is the angle of that line segment with the positive horizontal axis. Then $$
{ \sqrt { r } } { \Bigl ( } \cos { \frac { \theta } { 2 } } + i \sin { \frac { \theta } { 2 } } { \Bigr ) }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \sqrt { r } } { \Bigl ( } \cos { \frac { \theta } { 2 } } + i \sin { \frac { \theta } { 2 } } { \Bigr ) }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = u _ { 1 } + \cdots + u _ { m } ,
$$

[图像描述] part02_4611c0131ebf0be5371ccedd8adc9ee0a035523e8458f746f9639ab779273032.jpg

复数 z 的极坐标表示图：在复平面上画出从原点指向点 z 的红色线段，线段长度标为 r，线段与正实轴的夹角标为 θ；用于说明 z = r(cos θ + i sin θ)，并由此给出 z 的平方根 √r(cos(θ/2)+i sin(θ/2))。

The previous lemma is valid on real and complex vector spaces. However, the result below holds only on complex vector spaces. For example, the operator of multiplication by -1 on the one-dimensional real vector space R has no square root.

For the proof below, we need to know that every $z \in \mathbf { C }$ has a square root in C. To show this, write

$$
z = r ( \cos \theta + i \sin \theta ) ,
$$

where r is the length of the line segment in the complex plane from the origin to $z$ and $\theta$ is the angle of that line segment with the positive horizontal axis. Then



$$
{ \sqrt { r } } { \Bigl ( } \cos { \frac { \theta } { 2 } } + i \sin { \frac { \theta } { 2 } } { \Bigr ) }
$$

is a square root of $z ,$ as you can verify by showing that the square of the complex number above equals z.

Representation of a complex number with polar coordinates.



Proof Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ be the distinct eigenvalues of T. For each k, there exists a nilpotent operator $T _ { k } \in \mathcal { L } ( G ( \lambda _ { k } , T ) )$ such that $T | _ { G ( \lambda _ { k } , T ) } = \lambda _ { k } I + T _ { k }$ [see 8.22(b)].

Because T is invertible, none of the $\lambda _ { k } \mathbf { \bar { s } }$ equals 0, so we can write

$$
T | _ { G ( \lambda _ { k } , T ) } = \lambda _ { k } \Bigg ( I + \frac { T _ { k } } { \lambda _ { k } } \Bigg )
$$

for each k. Because $T _ { k } / \lambda _ { k }$ is nilpotent, $I + T _ { k } / \lambda _ { k }$ has a square root (by 8.39). Multiplying a square root of the complex number $\lambda _ { k }$ by a square root of $I + T _ { k } / \lambda _ { k }$ we obtain a square root $R _ { k }$ of $T | _ { G ( \lambda _ { k } , T ) }$

By the generalized eigenspace decomposition (8.22), a typical vector $v \in V$ can be written uniquely in the form

$$
v = u _ { 1 } + \cdots + u _ { m } ,
$$

where each $u _ { k }$ is in $G ( \lambda _ { k } , T )$ . Using this decomposition, define an operator $R \in { \mathcal { L } } ( V )$ by

$$
R v = R _ { 1 } u _ { 1 } + \cdots + R _ { m } u _ { m } .
$$

You should verify that this operator R is a square root of $T _ { \mathbf { \delta } }$ , completing the proof.

$$

You should verify that this operator R is a square root of $T _ { \mathbf { \delta } }$ , completing the proof.

By imitating the techniques in this subsection, you should be able to prove that if V is a complex vector space and $T \in { \mathcal { L } } ( V )$ is invertible, then T has a $k ^ { \mathrm { { t h } } }$ root for every positive integer k.

---

## 第 335 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( 0 , z _ { 1 } , z _ { 2 } , z _ { 3 } ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { \left( \begin{array} { c c c } { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \left( \begin{array} { c c c } { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } \end{array} \right) } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \l

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } , z _ { 6 } ) = ( 0 , z _ { 1 } , z _ { 2 } , 0 , z _ { 4 } , 0 ) . } \end{array}
$$

Jordan Form

We know that if V is a complex vector space, then for every $T \in { \mathcal { L } } ( V )$ there is a basis of V with respect to which $T$ has a nice upper-triangular matrix (see 8.37). In this subsection we will see that we can do even better—there is a basis of $V$ with respect to which the matrix of $T$ contains $0 ^ { \circ } \mathrm { s }$ everywhere except possibly on the diagonal and the line directly above the diagonal.

We begin by looking at two examples of nilpotent operators.

8.42 example: nilpotent operator with nice matrix

Let T be the operator on $\mathbf { C } ^ { 4 }$ defined by

$$
\begin{array} { r } { T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( 0 , z _ { 1 } , z _ { 2 } , z _ { 3 } ) . } \end{array}
$$

Then $T ^ { 4 } = 0 ;$ thus $T$ is nilpotent.

\end{array}
$$

Then $T ^ { 4 } = 0 ;$ thus $T$ is nilpotent. If $v = ( 1 , 0 , 0 , 0 )$ , then $T ^ { 3 } v , T ^ { 2 } v , T v , v$ is a basis of $C ^ { 4 } .$ The matrix of $T$ with respect to this basis is

$$
\left( \begin{array} { c c c c } { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) .
$$

The next example of a nilpotent operator has more complicated behavior than the example above.

8.43 example: nilpotent operator with slightly more complicated matrix

Let $T$ be the operator on $\mathbf { C } ^ { 6 }$ defined by

$$
\begin{array} { r } { T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } , z _ { 6 } ) = ( 0 , z _ { 1 } , z _ { 2 } , 0 , z _ { 4 } , 0 ) . }

\end{array}
$$

Then $T ^ { 3 } = 0 ;$ thus $T$ is nilpotent. In contrast to the nice behavior of the nilpotent operator of the previous example, for this nilpotent operator there does not exist a vector $v \in \mathbf { C } ^ { 6 }$ such that $T ^ { 5 } v , T ^ { 4 } v , T ^ { 3 } v , T ^ { 2 } v , T v , v$ is a basis of $C ^ { 6 } .$ However, if we take $v _ { 1 } = ( 1 , 0 , 0 , 0 , 0 , 0 ) , v _ { 2 } = ( 0 , 0 , 0 , 1 , 0 , 0 )$ , and $v _ { 3 } = ( 0 , 0 , 0 , 0 , 0 , 1 )$ , then $T ^ { 2 } v _ { 1 } , T v _ { 1 } , v _ { 1 } , T v _ { 2 } , v _ { 2 } , v _ { 3 }$ is a basis of $C ^ { 6 } .

$ The matrix of $T$ with respect to this basis is

$$
\left( \begin{array} { c c c } { { \left( \begin{array} { c c c } { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \left( \begin{array} { c c c } { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } \end{array} \right) } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { \left( \begin{array} { c c c } { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } \end{array} \right) } } & { { 0 } } \\ { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) .

$$

Here the inner matrices are blocked off to show that we can think of the 6-by-6 matrix above as a block diagonal matrix consisting of a 3-by-3 block with $\mathrm { 1 3 }$ on the line above the diagonal and $0 ^ { \circ } \mathrm { s }$ elsewhere, a 2-by-2 block with 1 above the diagonal and $0 ^ { \circ } \mathrm { s }$ elsewhere, and a 1-by-1 block containing 0.

---

## 第 336 页

Our next goal is to show that every nilpotent operator $T \in { \mathcal { L } } ( V )$ behaves similarly to the operator in the previous example. Specifically, there is a finite collection of vectors $v _ { 1 } , \ldots , v _ { n } \in V$ such that there is a basis of V consisting of the vectors of the form $T ^ { j } v _ { k }$ , as k varies from 1 to n and j varies (in reverse order) from 0 to the largest nonnegative integer $m _ { k }$ such that $T ^ { m _ { k } } v _ { k } \neq 0$ . With respect to this basis, the matrix of T looks like the matrix in the previous example. More specifically, T has a block diagonal matrix with respect to this basis, with each block a square matrix that is 0 everywhere except on the line above the diagonal

In the next definition, the diagonal of each $A _ { k }$ is filled with some eigenvalue $\lambda _ { k }$ of T, the line directly above the diagonal of $A _ { k }$ is filled with ${ 1 3 } .$ , and all other entries in $A _ { k }$ are 0 (to understand why each $\lambda _ { k }$ is an eigenvalue of T, see 5.41). The $\lambda _ { k }$ 's need not be distinct.

The $\lambda _ { k }$ 's need not be distinct. Also, $A _ { k }$ may be a 1-by-1 matrix $( \lambda _ { k } )$ containing just an eigenvalue of T. If each $\lambda _ { k }$ is 0, then the next definition captures the behavior described in the paragraph above (recall that if T is nilpotent, then 0 is the only eigenvalue of T).



Most of the work in proving that every operator on a finite-dimensional complex vector space has a Jordan basis occurs in proving the special case below of nilpotent operators. This special case holds on real vector spaces as well as complex vector spaces.



Proof We will prove this result by induction on dim V. To get started, note that the desired result holds if dim $V = 1$ (because in that case, the only nilpotent operator is the 0 operator). Now assume that dim $V > 1$ and that the desired result holds on all vector spaces of smaller dimension.

---

## 第 337 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim ( U \oplus W ) = \dim U + \dim W \geq m + ( \dim V - m ) = \dim V .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( T ^ { m - j - 1 } v ) = c _ { j } \varphi ( T ^ { m - 1 } u ) \neq 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = c _ { 0 } u + c _ { 1 } T u + \cdots + c _ { m - 1 } T ^ { m - 1 } u .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
W = \big \{ v \in V : \varphi ( T ^ { k } v ) = 0 \mathrm { f o r } \mathrm { e a c h } k = 0 , \dots , m - 1 \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { m - j - 1 } v = c _ { j } T ^ { m - 1 } u ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \operatorname { s p a n } ( u , T u , \ldots , T ^ { m - 1 } u ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim W = \dim \operatorname { n u l l } S = \dim V - \dim \operatorname { r a n g e } S \geq \dim V - m ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v = \Big ( \varphi ( v ) , \varphi ( T v ) , \ldots , \varphi \big ( T ^ { m - 1 } v \big ) \Big ) .
$$

Let m be the smallest positive integer such that $T ^ { m } = 0 .$ Thus there exists $u \in V$ such that $T ^ { m - 1 } u \neq 0$ . Let

$$
U = \operatorname { s p a n } ( u , T u , \ldots , T ^ { m - 1 } u ) .
$$

The list $u , T u , \ldots , T ^ { m - 1 } u$ is linearly independent (see Exercise 2 in Section $8 \mathrm { A } )$ If $U = V ,$ then writing this list in reverse order gives a Jordan basis for $T$ and we are done. Thus we can assume that $U \neq V .$

Note that U is invariant under T. By our induction hypothesis, there is a basis of U that is a Jordan basis for $T | _ { U }$ . The strategy of our proof is that we will find a subspace W of V such that W is also invariant under T and $V = U$ ⊕ W. Again by our induction hypothesis, there will be a basis of W that is a Jordan basis for $T \vert _ { W }$ .

Putting together the Jordan bases for $T | _ { U }$ and $T \vert _ { W }$ , we will have a Jordan basis for T.

Let $\varphi \in V ^ { \prime }$ be such that $\varphi ( T ^ { m - 1 } u ) \neq 0 .$ Let

$$
W = \big \{ v \in V : \varphi ( T ^ { k } v ) = 0 \mathrm { f o r } \mathrm { e a c h } k = 0 , \dots , m - 1 \big \} .
$$

Then W is a subspace of V that is invariant under T (the invariance holds because if $v \in W$ then $\varphi ( T ^ { k } ( T v ) ) = 0 { \mathrm { ~ f o r ~ } } k = 0 , \ldots , m - 1$ , where the case $k = m - 1$ holds because $T ^ { m } = 0 )$ . We will show that $V = U \oplus W$ , which by the previous paragraph will complete the proof.

To show that $U + W$ is a direct sum, suppose $v \in U \cap W$ with $v \neq 0$ . Because $v \in U$ , there exist $c _ { 0 } , \ldots , c _ { m - 1 } \in \mathbf { F }$ such that

$$
v = c _ { 0 } u + c _ { 1 } T u + \cdots + c _ { m - 1 } T ^ { m - 1 } u .

$$

Let j be the smallest index such that $c _ { j } \neq 0$ . Apply $T ^ { m - j - 1 }$ to both sides of the equation above, getting

$$
T ^ { m - j - 1 } v = c _ { j } T ^ { m - 1 } u ,
$$

where we have used the equation $T ^ { m } = 0$ Now apply $\varphi$ to both sides of the equation above, getting

$$
\varphi ( T ^ { m - j - 1 } v ) = c _ { j } \varphi ( T ^ { m - 1 } u ) \neq 0 .
$$

The equation above shows that $v \not \in W .$ Hence we have proved that $U \cap W = \{ 0 \}$ which implies that $U + W$ is a direct sum (see 1.46).

To show that U ⊕ $W = V$ , define $S \colon V  \mathbf { F } ^ { m }$ by

$$
S v = \Big ( \varphi ( v ) , \varphi ( T v ) , \ldots , \varphi \big ( T ^ { m - 1 } v \big ) \Big ) .
$$

Thus null $S = W$ Hence

$$
\dim W = \dim \operatorname { n u l l } S = \dim V - \dim \operatorname { r a n g e } S \geq \dim V - m ,
$$

where the second equality comes from the fundamental theorem of linear maps (3.21).

Using the inequality above, we have

$$
\dim ( U \oplus W ) = \dim U + \dim W \geq m + ( \dim V - m ) = \dim V .
$$

Thus U ⊕ $W = V ( \mathrm { b y } 2 . 3 9 )$ , completing the proof.

---

## 第 338 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T ) ,
$$

Now the generalized eigenspace decomposition allows us to extend the previous result to operators that may not be

Camille Jordan (1838–1922) published a proof of 8.46 in 1870.

nilpotent. Doing this requires that we deal with complex vector spaces.

8.46 Jordan form

Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ Then there is a basis of V that is a Jordan basis for T.

Proof Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ be the distinct eigenvalues of T. The generalized eigenspace decomposition states that

$$
V = G ( \lambda _ { 1 } , T ) \oplus \cdots \oplus G ( \lambda _ { m } , T ) ,
$$

where each $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ is nilpotent (see 8.22). Thus 8.45 implies that some basis of each $G ( \lambda _ { k } , T )$ is a Jordan basis for $( T - \lambda _ { k } I ) | _ { G ( \lambda _ { k } , T ) }$ . Put these bases together to get a basis of V that is a Jordan basis for T.

Put these bases together to get a basis of V that is a Jordan basis for T. ■

Exercises 8C

1 Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is the operator defined by $T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( z _ { 2 } , z _ { 3 } , 0 )$ Prove that T does not have a square root.

2 Define $T \in { \mathcal { L } } ( { \bf F } ^ { 5 } ) \mathrm { ~ b y ~ } T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) = ( 2 x _ { 2 } , 3 x _ { 3 } , - x _ { 4 } , 4 x _ { 5 } , 0 )$

(a) Show that T is nilpotent.

(b) Find a square root of $I + T .$

3 Suppose V is a complex vector space. Prove that every invertible operator on V has a cube root.

4 Suppose V is a real vector space. Prove that the operator —I on V has a square root if and only if dim V is an even number.

5 Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 2 } )$ is the operator defined by $T ( w , z ) = ( - w - z , 9 w + 5 z )$ Find a Jordan basis for T.

6 Find a basis of $\mathcal { P } _ { 4 } ( \mathbf { R } )$ that is a Jordan basis for the differentiation operator D on $\mathcal { P } _ { 4 } ( \mathbf { R } )$ defined by $D p = p ^ { \prime } .$

7 Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent and $v _ { 1 } , \ldots , v _ { n }$ is a Jordan basis for T. Prove that the minimal polynomial of T is $z ^ { m + 1 }$ , where m is the length of the longest consecutive string of 1's that appears on the line directly above the diagonal in the matrix of T with respect to $v _ { 1 } , \ldots , v _ { n }$

8 Suppose $T \in { \mathcal { L } } ( V )$ and $v _ { 1 } , \ldots , v _ { n }$ is a basis of V that is a Jordan basis for T. Describe the matrix of $T ^ { 2 }$ with respect to this basis.

---

## 第 339 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { m _ { 1 } + 1 } v _ { 1 } = \cdots = T ^ { m _ { n } + 1 } v _ { n } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { m _ { 1 } } v _ { 1 } , \ldots , T v _ { 1 } , v _ { 1 } , \ldots , T ^ { m _ { n } } v _ { n } , \ldots , T v _ { n } , v _ { n }
$$

9 Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent. Explain why there exist $v _ { 1 } , \dots , v _ { n } \in V$ and nonnegative integers $m _ { 1 } , \ldots , m _ { n }$ such that (a) and (b) below both hold. (a) $T ^ { m _ { 1 } } v _ { 1 } , \ldots , T v _ { 1 } , v _ { 1 } , \ldots , T ^ { m _ { n } } v _ { n } , \ldots , T v _ { n } , v _ { n }$ is a basis of V.

(b) $T ^ { m _ { 1 } + 1 } v _ { 1 } = \cdots = T ^ { m _ { n } + 1 } v _ { n } = 0 .$

Suppose $T \in { \mathcal { L } } ( V )$ and $v _ { 1 } , \ldots , v _ { n }$ is a basis of V that is a Jordan basis for T. Describe the matrix of T with respect to the basis $v _ { n } , \ldots , v _ { 1 }$ obtained by reversing the order of the $v \mathrm { { s } }$

11 Suppose $T \in { \mathcal { L } } ( V )$ . Explain why every vector in each Jordan basis for T is a generalized eigenvector of T.

12 Suppose $T \in { \mathcal { L } } ( V )$ is diagonalizable. Show that M (T) is a diagonal matrix with respect to every Jordan basis for T.

12 Suppose $T \in { \mathcal { L } } ( V )$ is diagonalizable. Show that M (T) is a diagonal matrix with respect to every Jordan basis for T.

13 Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent. Prove that if $v _ { 1 } , \ldots , v _ { n }$ are vectors in V and $m _ { 1 } , \ldots , m _ { n }$ are nonnegative integers such that

$$
T ^ { m _ { 1 } } v _ { 1 } , \ldots , T v _ { 1 } , v _ { 1 } , \ldots , T ^ { m _ { n } } v _ { n } , \ldots , T v _ { n } , v _ { n }
$$

and

$$
T ^ { m _ { 1 } + 1 } v _ { 1 } = \cdots = T ^ { m _ { n } + 1 } v _ { n } = 0 ,
$$

then $T ^ { m _ { 1 } } v _ { 1 } , \ldots , T ^ { m _ { n } } v _ { n }$ is a basis of null T.

This exercise shows that n = dim null T. Thus the positive integer n that appears above depends only on T and not on the specific Jordan basis chosen for T.

14 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ .

14 Suppose ${ \bf F } = { \bf C }$ and $T \in { \mathcal { L } } ( V )$ . Prove that there does not exist a direct sum decomposition of V into two nonzero subspaces invariant under T if and only if the minimal polynomial of T is of the form $( z - \lambda ) ^ { \dim V }$ for some $\lambda \in \mathbf { C }$

---

## 第 340 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { { 3 } } & { { - 1 } } & { { - 2 } } \\
 { { 5 } } & { { 2 } } & { { - 3 } } \\
 { { 1 } } & { { 6 } } & { { 0 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { t r } ( A B ) = \operatorname { t r } ( B A ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \mathrm { t r } ( A B ) = \sum _ { j = 1 } ^ { m } \sum _ { k = 1 } ^ { n } A _ { j , k } B _ { k , j } } \\ { \displaystyle = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } B _ { k , j } A _ { j , k } } \\ { \displaystyle = \sum _ { k = 1 } ^ { n } \bigl ( k ^ { \mathrm { t h } } \mathrm { t e r m ~ o n ~ d i a g o n a l ~ o f ~ t h e ~ } n \mathrm { - } \mathrm { b y } \mathrm { - } n \mathrm { ~ m a t r i x ~ } B A \bigr ) } \\ { \displaystyle = \math

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { A _ { 1 , 1 } } & { \cdots } & { A _ { 1 , n } } \\
 { \vdots } & & { \vdots } \\
 { A _ { m , 1 } } & { \cdots } & { A _ { m , n } } \end{array} \right) , \quad B = \left( \begin{array} { c c c } { B _ { 1 , 1 } } & { \cdots } & { B _ { 1 , m } } \\
 { \vdots } & & { \vdots } \\
 { B _ { n , 1 } } & { \cdots } & { B _ { n , m } } \end{array} \right) .
$$

8D Trace: A Connection Between Matrices and Operators

We begin this section by defining the trace of a square matrix. After developing some properties of the trace of a square matrix, we will use this concept to define the trace of an operator.



Suppose A is a square matrix with entries in F. The trace of A, denoted tr A, is defined to be the sum of the diagonal entries of A.

8.48 example: trace of a 3-by-3 matrix

Suppose

$$
A = \left( \begin{array} { c c c } { { 3 } } & { { - 1 } } & { { - 2 } } \\
 { { 5 } } & { { 2 } } & { { - 3 } } \\
 { { 1 } } & { { 6 } } & { { 0 } } \end{array} \right) .
$$

The diagonal entries of A, which are shown in red above, are 3, 2, and 0. Thus tr $A = 3 + 2 + 0 = 5 .$

Matrix multiplication is not commutative, but the next result shows that the order of matrix multiplication does not matter to the trace.



Suppose A is an m-by-n matrix and B is an n-by-m matrix. Then

$$
\operatorname { t r } ( A B ) = \operatorname { t r } ( B A ) .

Suppose A is an m-by-n matrix and B is an n-by-m matrix. Then

$$
\operatorname { t r } ( A B ) = \operatorname { t r } ( B A ) .
$$

Proof Suppose

$$
A = \left( \begin{array} { c c c } { A _ { 1 , 1 } } & { \cdots } & { A _ { 1 , n } } \\
 { \vdots } & & { \vdots } \\
 { A _ { m , 1 } } & { \cdots } & { A _ { m , n } } \end{array} \right) , \quad B = \left( \begin{array} { c c c } { B _ { 1 , 1 } } & { \cdots } & { B _ { 1 , m } } \\
 { \vdots } & & { \vdots } \\
 { B _ { n , 1 } } & { \cdots } & { B _ { n , m } } \end{array} \right) .
$$

The $j ^ { \mathrm { t h } }$ term on the diagonal of the m-by-m matrix AB equals $\scriptstyle \sum _ { k = 1 } ^ { n } A _ { j , k } B _ { k , j }$ .

Thus

$$
\begin{array} { l } { \displaystyle \mathrm { t r } ( A B ) = \sum _ { j = 1 } ^ { m } \sum _ { k = 1 } ^ { n } A _ { j , k } B _ { k , j } } \\
 { \displaystyle = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } B _ { k , j } A _ { j , k } } \\
 { \displaystyle = \sum _ { k = 1 } ^ { n } \bigl ( k ^ { \mathrm { t h } } \mathrm { t e r m ~ o n ~ d i a g o n a l ~ o f ~ t h e ~ } n \mathrm { - } \mathrm { b y } \mathrm { - } n \mathrm { ~ m a t r i x ~ } B A \bigr ) } \\
 { \displaystyle = \mathrm { t r } ( B A ) , } \end{array}
$$

as desired.

---

## 第 341 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda _ { 1 } + \cdots + \lambda _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \begin{array} { r l } & { \operatorname { t r } A = \operatorname { t r } { \Bigl ( } ( C ^ { - 1 } B ) C { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } { \Bigl ( } C ( C ^ { - 1 } B ) { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } { \Bigl ( } ( C C ^ { - 1 } ) B { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } B , } \end{array} }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
d _ { 1 } \lambda _ { 1 } + \cdots + d _ { m } \lambda _ { m } .
$$

We want to define the trace of an operator $T \in { \mathcal { L } } ( V )$ to be the trace of the matrix of T with respect to some basis of V. However, this definition should not depend on the choice of basis. The following result will make this possible.



Proof Let $A = { \mathcal { M } } ( T , ( u _ { 1 } , \ldots , u _ { n } ) )$ and $B = \mathcal { M } ( T , ( v _ { 1 } , \ldots , v _ { n } ) )$ . The changeof-basis formula tells us that there exists an invertible n-by-n matrix C such that $A = C ^ { - 1 } B C$ (see 3.84). Thus

$$
{ \begin{array} { r l } & { \operatorname { t r } A = \operatorname { t r } { \Bigl ( } ( C ^ { - 1 } B ) C { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } { \Bigl ( } C ( C ^ { - 1 } B ) { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } { \Bigl ( } ( C C ^ { - 1 } ) B { \Bigr ) } } \\
 & { \qquad = \operatorname { t r } B , } \end{array} }
$$

where the second line comes from 8.49.

Because of 8.50, the following definition now makes sense.

Suppose $T \in { \mathcal { L } } ( V )$ and λ is an eigenvalue of T. Recall that we defined the multiplicity of λ to be the dimension of the generalized eigenspace $G ( \lambda , T )$ (see 8.23); we proved that this multiplicity equals dim null $( T - \lambda { \bar { I } } ) ^ { \dim V }$ (see 8.20). Recall also that if V is a complex vector space, then the sum of the multiplicities of all eigenvalues of T equals dim V (see 8.25).

In the following result, the sum of the eigenvalues “with each eigenvalue included as many times as its multiplicity" means that if $\lambda _ { 1 } , \ldots , \lambda _ { m }$ are the distinct eigenvalues of T with multiplicities $d _ { 1 } , \ldots , d _ { m }$ , then the sum is

$$
d _ { 1 } \lambda _ { 1 } + \cdots + d _ { m } \lambda _ { m } .
$$

Or if you prefer to work with a list of not-necessarily-distinct eigenvalues, with each eigenvalue included as many times as its multiplicity, then the eigenvalues could be denoted by $\lambda _ { 1 } , \ldots , \lambda _ { n }$ (where n equals dim V) and the sum is

$$
\lambda _ { 1 } + \cdots + \lambda _ { n } .
$$

---

## 第 342 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
z ^ { n } - ( \lambda _ { 1 } + \cdots + \lambda _ { n } ) z ^ { n - 1 } + \cdots + ( - 1 ) ^ { n } ( \lambda _ { 1 } \cdots \lambda _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( { \begin{array} { c c c } { 3 } & { - 1 } & { - 2 } \\
 { 3 } & { 2 } & { - 3 } \\
 { 1 } & { 2 } & { 0 } \end{array} } \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \bf C } ^ { 3 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 3 z _ { 1 } - z _ { 2 } - 2 z _ { 3 } , 3 z _ { 1 } + 2 z _ { 2 } - 3 z _ { 3 } , z _ { 1 } + 2 z _ { 2 } ) .
$$

Proof There is a basis of V with respect to which T has an upper-triangular matrix with the diagonal entries of the matrix consisting of the eigenvalues of T, with each eigenvalue included as many times as its multiplicity—see 8.37. Thus the definition of the trace of an operator along with 8.50, which allows us to use a basis of our choice, implies that tr T equals the sum of the eigenvalues of T, with each eigenvalue included as many times as its multiplicity. ■

$$
{ \bf C } ^ { 3 }
$$

Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is defined by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 3 z _ { 1 } - z _ { 2 } - 2 z _ { 3 } , 3 z _ { 1 } + 2 z _ { 2 } - 3 z _ { 3 } , z _ { 1 } + 2 z _ { 2 } ) .
$$

Then the matrix of T with respect to the standard basis of ${ \bf C } ^ { 3 }$ is

$$
\left( { \begin{array} { c c c } { 3 } & { - 1 } & { - 2 } \\
 { 3 } & { 2 } & { - 3 } \\
 { 1 } & { 2 } & { 0 } \end{array} } \right) .

$$

Adding up the diagonal entries of this matrix, we see that tr $T = 5$

The eigenvalues of T are 1, 2 + 3i, and $2 - 3 i .$ , each with multiplicity 1, as you can verify. The sum of these eigenvalues, each included as many times as its multiplicity, is $1 + ( 2 + 3 i ) + ( 2 - 3 i )$ , which equals 5, as expected by 8.52.

The trace has a close connection with the characteristic polynomial. Suppose $\mathbf { F } = \mathbf { C } , T \in \mathcal { L } ( V )$ , and $\lambda _ { 1 } , \ldots , \lambda _ { n }$ are the eigenvalues of $T _ { \ast }$ , with each eigenvalue included as many times as its multiplicity. Then by definition (see 8.26), the characteristic polynomial of T equals

$$
( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { n } ) .
$$

Expanding the polynomial above, we can write the characteristic polynomial of $T$ in the form

$$
z ^ { n } - ( \lambda _ { 1 } + \cdots + \lambda _ { n } ) z ^ { n - 1 } + \cdots + ( - 1 ) ^ { n } ( \lambda _ { 1 } \cdots \lambda _ { n } ) .
$$

The expression above immediately leads to the next result. Also see 9.65, which does not require the hypothesis that ${ \bf F } = { \bf C }$

---

## 第 343 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { t r } ( \lambda T ) = \operatorname { t r } \mathcal { M } ( \lambda T ) = \operatorname { t r } \bigl ( \lambda \mathcal { M } ( T ) \bigr ) = \lambda \operatorname { t r } \mathcal { M } ( T ) = \lambda \operatorname { t r } T ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { t r } ( S T ) = \operatorname { t r } \mathcal { M } ( S T ) = \operatorname { t r } \left( \mathcal { M } ( S ) \mathcal { M } ( T ) \right) = \operatorname { t r } \left( \mathcal { M } ( T ) \mathcal { M } ( S ) \right) = \operatorname { t r } \mathcal { M } ( T S ) = \operatorname { t r } ( T S ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
 { \mathrm { t r } } ( S + T ) =  { \mathrm { t r } } \mathcal { M } ( S + T ) =  { \mathrm { t r } } \big ( \mathcal { M } ( S ) + \mathcal { M } ( T ) \big ) =  { \mathrm { t r } } \mathcal { M } ( S ) +  { \mathrm { t r } } \mathcal { M } ( T ) =  { \mathrm { t r } } S +  { \mathrm { t r } } T ,
$$

The next result gives a nice formula for the trace of an operator on an inner product space.



Proof The desired formula follows from the observation that the entry in row k, column k of $\mathcal { M } ( T , ( e _ { 1 } , \ldots , e _ { n } ) )$ equals $\langle T e _ { k } , e _ { k } \rangle$ [use 6.30(a) with $v = T e _ { k } ]$ ■

The algebraic properties of the trace as defined on square matrices translate to algebraic properties of the trace as defined on operators, as shown in the next result.



Proof Choose a basis of V. All matrices of operators in this proof will be with respect to that basis. Suppose $S , T \in { \mathcal { L } } ( V )$

If $\lambda \in \mathbf { F } .$ then

$$
\operatorname { t r } ( \lambda T ) = \operatorname { t r } \mathcal { M } ( \lambda T ) = \operatorname { t r } \bigl ( \lambda \mathcal { M } ( T ) \bigr ) = \lambda \operatorname { t r } \mathcal { M } ( T ) = \lambda \operatorname { t r } T ,
$$

where the first and last equalities come from the definition of the trace of an operator, the second equality comes from 3.38, and the third equality follows from the definition of the trace of a square matrix.

Also,

$$
 { \mathrm { t r } } ( S + T ) =  { \mathrm { t r } } \mathcal { M } ( S + T ) =  { \mathrm { t r } } \big ( \mathcal { M } ( S ) + \mathcal { M } ( T ) \big ) =  { \mathrm { t r } } \mathcal { M } ( S ) +  { \mathrm { t r } } \mathcal { M } ( T ) =  { \mathrm { t r } } S +  { \mathrm { t r } } T ,
$$

where the first and last equalities come from the definition of the trace of an operator, the second equality comes from 3.35, and the third equality follows from the definition of the trace of a square matrix. The two paragraphs above show that tr : ${ \mathcal { L } } ( V ) \to \mathbf { F }$ is a linear functional on ${ \mathcal { L } } ( V )$

Furthermore,

$$
\operatorname { t r } ( S T ) = \operatorname { t r } \mathcal { M } ( S T ) = \operatorname { t r } \left( \mathcal { M } ( S ) \mathcal { M } ( T ) \right) = \operatorname { t r } \left( \mathcal { M } ( T ) \mathcal { M } ( S ) \right) = \operatorname { t r } \mathcal { M } ( T S ) = \operatorname { t r } ( T S ) ,
$$

where the second and fourth equalities come from 3.43 and the crucial third equality comes from 8.49.

■

The equations $\operatorname { t r } ( S T ) = \operatorname { t r } ( T S )$ and tr I = dim V uniquely characterize the trace among the linear functionals on ${ \mathcal { L } } ( V )$ —see Exercise 10.

---

## 第 344 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { t r } P = \mathrm { d i m } \mathrm { r a n g e } P .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 5 1 } } & { { - 1 2 } } & { { - 2 1 } } \\
 { { 6 0 } } & { { - 4 0 } } & { { - 2 8 } } \\
 { { 5 7 } } & { { - 6 8 } } & { { 1 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { t r } T ^ { * } = { \overline { { \operatorname { t r } T } } } .
$$

The equation $\operatorname { t r } ( S T ) = \operatorname { t r } ( T S )$ leads to our next result, which does not hold on infinite-dimensional vector spaces (see Exercise 13). However, additional hypotheses on S, T, and V lead to an infinitedimensional generalization of the result below, with important applications to quantum theory.

The statement of the next result does not involve traces, but the short proof uses traces. When something like this happens in mathematics, then usually a good definition lurks in the background.



Exercises 8D

1 Suppose V is an inner product space and $v , w \in V .$ Define an operator $T \in { \mathcal { L } } ( V )$ by $T u = \langle u , v \rangle w$ . Find a formula for tr T.

2 Suppose $P \in { \mathcal { L } } ( V )$ satisfies $P ^ { 2 } = P .$ Prove that

$$
\mathrm { t r } P = \mathrm { d i m } \mathrm { r a n g e } P .
$$

3 Suppose $T \in { \mathcal { L } } ( V )$ and $T ^ { 5 } = T$ Prove that the real and imaginary parts of tr T are both integers.

4 Suppose V is an inner product space and $T \in { \mathcal { L } } ( V )$ . Prove that

$$
\operatorname { t r } T ^ { * } = { \overline { { \operatorname { t r } T } } } .
$$

5 Suppose V is an inner product space.

Prove that

$$
\operatorname { t r } T ^ { * } = { \overline { { \operatorname { t r } T } } } .
$$

5 Suppose V is an inner product space. Suppose $T \in { \mathcal { L } } ( V )$ is a positive operator and tr $T = 0$ Prove that $T = 0$

6 Suppose V is an inner product space and $P , Q \in { \mathcal { L } } ( V )$ are orthogonal projections. Prove that tr $( P Q ) \ge 0$

7 Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is the operator whose matrix is

$$
\left( \begin{array} { c c c } { { 5 1 } } & { { - 1 2 } } & { { - 2 1 } } \\
 { { 6 0 } } & { { - 4 0 } } & { { - 2 8 } } \\
 { { 5 7 } } & { { - 6 8 } } & { { 1 } } \end{array} \right) .
$$

Someone tells you (accurately) that —48 and 24 are eigenvalues of T. Without using a computer or writing anything down, find the third eigenvalue of T.

---

## 第 345 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\tau ( P _ { j , k } ) = { \left\{ \begin{array} { l l } { 1 } & { i f j = k , } \\
 { 0 } & { i f j \neq k . } \end{array} \right. }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { t r } \bigl ( T ^ { * } T \bigr ) = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } | \langle T e _ { k } , f _ { j } \rangle | ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\tau ( S T ) = \tau ( T S )
$$

8 Prove or give a counterexample: If S, $T \in { \mathcal { L } } ( V )$ , then $\operatorname { t r } ( S T ) = ( \operatorname { t r } S ) ( \operatorname { t r } T )$

9 Suppose $T \in { \mathcal { L } } ( V )$ is such that $\mathrm { t r } ( S T ) = 0$ for all $S \in { \mathcal { L } } ( V )$ .

Prove that $T = 0$

10 Prove that the trace is the only linear functional $\tau \colon \mathcal { L } ( V ) \to \mathbf { F }$ such that

$$
\tau ( S T ) = \tau ( T S )
$$

for all S, $T \in { \mathcal { L } } ( V )$ and $\tau ( I ) = \dim V .$

Hint: Suppose that $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. For $j , k \in \left\{ 1 , \ldots , n \right\}$ , define $P _ { j , k } \in { \mathcal { L } } ( V )$ by $P _ { j , k } ( a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } ) = a _ { k } v _ { j }$ Prove that

$$
\tau ( P _ { j , k } ) = { \left\{ \begin{array} { l l } { 1 } & { i f j = k , } \\
 { 0 } & { i f j \neq k . } \end{array} \right. }

\end{array} \right. }
$$

Then for $T \in { \mathcal { L } } ( V )$ , use the equation $\begin{array} { r } { T = \sum _ { k = 1 } ^ { n } \sum _ { j \mathrm { ~ } = 1 } ^ { n } \mathcal { M } ( T ) _ { j , k } P _ { j , k } } \end{array}$ to show that $\tau ( T ) = \operatorname { t r } T .$

11 Suppose V and W are inner product spaces and $T \in { \mathcal { L } } ( V , W )$ . Prove that if $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V and $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal basis of W, then

$$
\mathrm { t r } \bigl ( T ^ { * } T \bigr ) = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } | \langle T e _ { k } , f _ { j } \rangle | ^ { 2 } .
$$

The numbers $\langle T e _ { k } , f _ { j } \rangle$ are the entries of the matrix of T with respect to the orthonormal bases $e _ { 1 } , \ldots , e _ { n }$ and $f _ { 1 } , \ldots , f _ { m } .$ These numbers depend on the bases, but $\mathrm { t r } ( T ^ { * } T )$ does not depend on a choice of bases.

Thus this exercise shows that the sum of the squares of the absolute values of the matrix entries does not depend on which orthonormal bases are used.

12 Suppose V and W are finite-dimensional inner product spaces.

(a) Prove that $\langle S , T \rangle = \mathrm { t r } ( T ^ { * } S )$ defines an inner product on ${ \mathcal { L } } ( V , W )$

(b) Suppose $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V and $f _ { 1 } , \ldots , f _ { m }$ is an orthonormal basis of W. Show that the inner product on ${ \mathcal { L } } ( V , W )$ from (a) is the same as the standard inner product on $\mathbf { F } ^ { m n } ,$ where we identify each element of ${ \mathcal { L } } ( V , W )$ with its matrix (with respect to the bases just mentioned) and then with an element of $\mathbf { F } ^ { m n } .$

Caution: The norm of a linear map $T \in { \mathcal { L } } ( V , W )$ as defined by 7.86 is not the same as the norm that comes from the inner product in (a) above. Unless explicitly stated otherwise, always assume that ∥T∥ refers to the norm as defined by 7.86. The norm that comes from the inner product in (a) is called the Frobenius norm or the Hilbert–Schmidt norm.

The norm that comes from the inner product in (a) is called the Frobenius norm or the Hilbert–Schmidt norm.

13 Find S, $T \in { \mathcal { L } } { \big ( } { \mathcal { P } } ( \mathbf { F } ) { \big ) }$ such that $S T - T S = I$

Hint: Make an appropriate modification of the operators in Example 3.9. This exercise shows that additional hypotheses are needed on S and T to extend 8.57 to the setting of infinite-dimensional vector spaces.

---

## 第 346 页

[Source visual] LADR4e.pdf: Source figure
Context: • V and W denote finite-dimensional nonzero vector spaces over F. 332

[图像描述] part02_c9a165872ccb8dd319b03433ee8aca2c4b4cc23d620e477396d83d42503cb079.jpg

照片：哥廷根大学数学研究所（The Mathematical Institute at the University of Göttingen）——临街的褐灰色石砌三层建筑，立面开成排高窗，正门带几级台阶与矮墙，屋前人行道旁有几株落叶大树；书中说明该楼 1930 年启用，当时 Emmy Noether 已在哥廷根任教与研究。

Chapter 9 Multilinear Algebra and Determinants

We begin this chapter by investigating bilinear forms and quadratic forms on a vector space. Then we will move on to multilinear forms. We will show that the vector space of alternating n-linear forms has dimension one on a vector space of dimension n. This result will allow us to give a clean basis-free definition of the determinant of an operator.

This approach to the determinant via alternating multilinear forms leads to straightforward proofs of key properties of determinants. For example, we will see that the determinant is multiplicative, meaning that det(ST) = (det S) (det T) for all operators S and T on the same vector space. We will also see that T is invertible if and only if det $T \neq 0$ . Another important result states that the determinant of an operator on a complex vector space equals the product of the eigenvalues of the operator, with each eigenvalue included as many times as its multiplicity.

The chapter concludes with an introduction to tensor products.

standing assumptions for this chapter

• F denotes R or C.

• V and W denote finite-dimensional nonzero vector spaces over F.

---

## 第 347 页

9A Bilinear Forms and Quadratic Forms

Bilinear Forms

A bilinear form on V is a function from $V \times V$ to F that is linear in each slot separately, meaning that if we hold either slot fixed then we have a linear function in the other slot. Here is the formal definition.



For example, if V is a real inner product space, then the function that takes an ordered pair $( u , v ) \in V \times V$ to $\langle u , v \rangle$ is a bilinear form on V. If V is a nonzero complex inner product space, then this function is not a bilinear form because the inner product is not linear in the second slot (complex scalars come out of the second slot as their complex conjugates).

Recall that the term linear functional, used in the definition above, means a linear function that maps into the scalar field F. Thus the term bilinear functional would be more consistent terminology than bilinear form, which unfortunately has become standard.

If $\mathbf { F } = \mathbf { R }$ , then a bilinear form differs from an inner product in that an inner product requires symmetry [meaning that $\beta ( v , w ) = \beta ( w , v )$ for all $v , w \in V ]$ and positive definiteness [meaning that $\beta ( v , v ) > 0$ for all $v \in V \backslash \{ 0 \} ]$ , but these properties are not required for a bilinear form.

---

## 第 348 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , v ) = \varphi _ { 1 } ( u ) \cdot \tau _ { 1 } ( v ) + \cdots + \varphi _ { n } ( u ) \cdot \tau _ { n } ( v )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \mathcal { M } ( \beta ) _ { j , k } = \beta ( e _ { j } , e _ { k } ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , v ) = \langle u , T v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( p , q ) = p ( 2 ) \cdot q ^ { \prime } ( 3 )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , v ) = \varphi ( u ) \cdot \tau ( v )
$$

[Source visual] LADR4e.pdf: Source figure
Context: A bilinear form on V is a function from $V \times V$ to F. Because $V \times V$ is a vector space, this raises the question of whether a bilinear form can also be a linear map from $V \times V$ to F. Note that none of the bilinear forms in 9.2 are linear maps except in some special cases in which the bilinear form is the zero map. Exercise 3 shows that a bilinear form $\beta$ on V is a linear map on $V \times V$ only if $\beta = 0$ With the usual operations of addition and scalar multiplication 
Structured table: <table><tr><td>9.3 definition:  $V ^ { ( 2 ) }$ </td>
</tr>
<tr><td>The set of bilinear forms on V is denoted by  $V ^ { ( 2 ) } .$ </td>
</tr>
</table>

[图像描述] part02_bf16f20f0964d9c72059dd80407797ebc0f71770d9c22082afe66b2f246df7e4.jpg

黄色高亮的「定义框」，淡黄标题条内斜体写着 9.3 definition: V⁽²⁾，正文一句话：V 上全体双线性形式构成的集合记作 V⁽²⁾。

• Suppose V is a real inner product space and $T \in { \mathcal { L } } ( V )$ . Then the function $\beta \colon V \times V $ R defined by

$$
\beta ( u , v ) = \langle u , T v \rangle
$$

is a bilinear form on V.

• If n is a positive integer, then the function $\beta \colon { \mathcal { P } } _ { n } ( \mathbf { R } ) \times { \mathcal { P } } _ { n } ( \mathbf { R } ) \to \mathbf { R }$ defined by

$$
\beta ( p , q ) = p ( 2 ) \cdot q ^ { \prime } ( 3 )
$$

is a bilinear form on $\mathcal { P } _ { n } ( \mathbf { R } )$

• Suppose $\varphi , \tau \in V ^ { \prime } .$ Then the function $\beta \colon V \times V  \mathbf { F }$ defined by

$$
\beta ( u , v ) = \varphi ( u ) \cdot \tau ( v )
$$

is a bilinear form on V.

• More generally, suppose that $\varphi _ { 1 } , \ldots , \varphi _ { n } , \tau _ { 1 } , \ldots , \tau _ { n } \in V ^ { \prime } .$ Then the function $\beta \colon V \times V  \mathbf { F }$ defined by

$$
\beta ( u , v ) = \varphi _ { 1 } ( u ) \cdot \tau _ { 1 } ( v ) + \cdots + \varphi _ { n } ( u ) \cdot \tau _ { n } ( v )
$$

is a bilinear form on V.

A bilinear form on V is a function from $V \times V$ to F. Because $V \times V$ is a vector space, this raises the question of whether a bilinear form can also be a linear map from $V \times V$ to F. Note that none of the bilinear forms in 9.2 are linear maps except in some special cases in which the bilinear form is the zero map. Exercise 3 shows that a bilinear form $\beta$ on V is a linear map on $V \times V$ only if $\beta = 0$

<table><tr><td>9.3 definition:  $V ^ { ( 2 ) }$ </td>
</tr>
<tr><td>The set of bilinear forms on V is denoted by  $V ^ { ( 2 ) } .$ </td>
</tr>
</table>

With the usual operations of addition and scalar multiplication of functions, $V ^ { ( 2 ) }$ is a vector space.

For $T$ an operator on an n-dimensional vector space V and a basis $e _ { 1 } , \ldots , e _ { n }$ of V, we used an n-by-n matrix to provide information about T. We now do the same thing for bilinear forms on V.

9.4 definition: matrix of a bilinear form, M(β)

Suppose $\beta$ is a bilinear form on V and $e _ { 1 } , \ldots , e _ { n }$ is a basis of V. The matrix of $\beta$ with respect to this basis is the n-by-n matrix $\mathcal { M } ( \beta )$ whose entry $\mathcal { M } ( \beta ) _ { j , k }$ in row $j ,$ column k is given by

$$
\begin{array} { r } { \mathcal { M } ( \beta ) _ { j , k } = \beta ( e _ { j } , e _ { k } ) . } \end{array}
$$

If the basis $e _ { 1 } , \ldots , e _ { n }$ is not clear from the context, then the notation $\mathcal { M } ( \beta , ( e _ { 1 } , \ldots , e _ { n } ) )$ is used.

---

## 第 349 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
V ^ { ( 2 ) } = \dim \mathbf { F } ^ { n , n } = n ^ { 2 } = ( \dim V ) ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta _ { A } ( x _ { 1 } e _ { 1 } + \cdots + x _ { n } e _ { n } , y _ { 1 } e _ { 1 } + \cdots + y _ { n } e _ { n } ) = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } y _ { k }
$$

Recall that $\mathbf { F } ^ { n , n }$ denotes the vector space of n-by-n matrices with entries in F and that dim $\mathbf { F } ^ { n , n } = n ^ { 2 }$ (see 3.39 and 3.40).

Proof The map $\beta \mapsto \mathcal { M } ( \beta )$ is clearly a linear map of $V ^ { ( 2 ) }$ into $\mathbf { F } ^ { n , n } .$ For $A \in \mathbf { F } ^ { n , n } ,$ define a bilinear form $\beta _ { A }$ on V by

$$
\beta _ { A } ( x _ { 1 } e _ { 1 } + \cdots + x _ { n } e _ { n } , y _ { 1 } e _ { 1 } + \cdots + y _ { n } e _ { n } ) = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } y _ { k }
$$

for $x _ { 1 } , \ldots , x _ { n } , y _ { 1 } , \ldots , y _ { n } \in \mathbf { F } \ ( { \mathrm { i f } } \ V = \mathbf { F } ^ { n }$ and $e _ { 1 } , \ldots , e _ { n }$ is the standard basis of $\mathbf { F } ^ { n } ,$ this $\beta _ { A }$ is the same as the bilinear form $\beta _ { A }$ in the second bullet point of Example 9.2).

The linear map $\beta \mapsto \mathcal { M } ( \beta )$ from $V ^ { ( 2 ) }$ to $\mathbf { F } ^ { n , n }$ and the linear map $A \mapsto \beta _ { A }$ from $\mathbf { F } ^ { n , n }$ to $V ^ { ( 2 ) }$ are inverses of each other because $\beta _ { \mathcal { M } ( \beta ) } = \beta$ for all $\beta \in V ^ { ( 2 ) }$ and $\mathcal { M } ( \beta _ { A } ) = A$ for all $A \in \mathbf { F } ^ { n , n } ,$ as you should verify.

$$
V ^ { ( 2 ) } = \dim \mathbf { F } ^ { n , n } = n ^ { 2 } = ( \dim V ) ^ { 2 } .
$$

Recall that $C ^ { \mathfrak { t } }$ denotes the transpose of a matrix C. The matrix $C ^ { \mathfrak { t } }$ is obtained by interchanging the rows and the columns of C.

---

## 第 350 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T , ( f _ { 1 } , \dots , f _ { n } ) ) = C .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \mathcal { M } \big ( \beta , ( 1 , x - 2 , ( x - 3 ) ^ { 2 } ) \big ) \quad \mathrm { a n d } \quad B = \mathcal { M } \big ( \beta , ( 1 , x , x ^ { 2 } ) \big )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { 0 } & { 1 } & { 0 } \\
 { 0 } & { 0 } & { 0 } \\
 { 0 } & { 1 } & { 0 } \end{array} \right) \quad \mathrm { a n d } \quad B = \left( \begin{array} { c c c } { 0 } & { 1 } & { 6 } \\
 { 0 } & { 2 } & { 1 2 } \\
 { 0 } & { 4 } & { 2 4 } \end{array} \right) \quad \mathrm { a n d } \quad C = \left( \begin{array} { c c c } { 1 } & { - 2 } & { 9 } \\
 { 0 } & { 1 } & { - 6 } \\
 { 0 } & { 0 } & { 1 } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( u , v ) = \beta ( u , T v ) \quad \mathrm { a n d } \quad \rho ( u , v ) = \alpha ( T u , v ) = \beta ( T u , T v ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { A = \mathcal { M } \big ( \rho , ( f _ { 1 } , \dots , f _ { n } ) \big ) } \\
 & { \quad = C ^ { \mathrm { t } } \mathcal { M } \big ( \alpha , ( f _ { 1 } , \dots , f _ { n } ) \big ) } \\
 & { \quad = C ^ { \mathrm { t } } B C , } \end{array}
$$

The result below shows how the matrix of a bilinear form changes if we change the basis. The formula in the result below should be compared to the changeof-basis formula for the matrix of an operator (see 3.84). The two formulas are similar, except that the transpose $C ^ { \mathfrak { t } }$ appears in the formula below and the inverse $C ^ { - 1 }$ appears in the change-of-basis formula for the matrix of an operator.



Proof The linear map lemma (3.4) tells us that there exists an operator $T \in { \mathcal { L } } ( V )$ such that $T f _ { k } = e _ { k }$ for each $k = 1 , \dots , n$ . The definition of the matrix of an operator with respect to a basis implies that

$$
\mathcal { M } ( T , ( f _ { 1 } , \dots , f _ { n } ) ) = C .
$$

Define bilinear forms $\alpha , \rho$ on V by

$$
\alpha ( u , v ) = \beta ( u , T v ) \quad \mathrm { a n d } \quad \rho ( u , v ) = \alpha ( T u , v ) = \beta ( T u , T v ) .
$$

Then $\beta ( e _ { j } , e _ { k } ) = \beta ( T f _ { j } , T f _ { k } ) = \rho ( f _ { j } , f _ { k } )$ for all j, $k \in \{ 1 , \ldots , n \}$ .

Thus

$$
\begin{array} { r l } & { A = \mathcal { M } \big ( \rho , ( f _ { 1 } , \dots , f _ { n } ) \big ) } \\
 & { \quad = C ^ { \mathrm { t } } \mathcal { M } \big ( \alpha , ( f _ { 1 } , \dots , f _ { n } ) \big ) } \\
 & { \quad = C ^ { \mathrm { t } } B C , } \end{array}
$$

where the second and third lines each follow from 9.6.

| 9.8 example: the matrix of a bilinear form on $\mathcal { P } _ { 2 } ( \mathbf { R } )$

Define a bilinear form $\beta$ on $\mathcal { P } _ { 2 } ( \mathbf { R } )$ by $\beta ( p , q ) = p ( 2 ) \cdot q ^ { \prime } ( 3 )$ . Let

$$
A = \mathcal { M } \big ( \beta , ( 1 , x - 2 , ( x - 3 ) ^ { 2 } ) \big ) \quad \mathrm { a n d } \quad B = \mathcal { M } \big ( \beta , ( 1 , x , x ^ { 2 } ) \big )
$$

and $C = \mathcal { M } \big ( I , ( 1 , x - 2 , ( x - 3 ) ^ { 2 } ) , ( 1 , x , x ^ { 2 } ) \big )$ .

Then

$$
A = \left( \begin{array} { c c c } { 0 } & { 1 } & { 0 } \\
 { 0 } & { 0 } & { 0 } \\
 { 0 } & { 1 } & { 0 } \end{array} \right) \quad \mathrm { a n d } \quad B = \left( \begin{array} { c c c } { 0 } & { 1 } & { 6 } \\
 { 0 } & { 2 } & { 1 2 } \\
 { 0 } & { 4 } & { 2 4 } \end{array} \right) \quad \mathrm { a n d } \quad C = \left( \begin{array} { c c c } { 1 } & { - 2 } & { 9 } \\
 { 0 } & { 1 } & { - 6 } \\
 { 0 } & { 0 } & { 1 } \end{array} \right) .
$$

Now the change-of-basis formula 9.7 asserts that $A = C ^ { \mathrm { t } } B C$ , which you can verify with matrix multiplication using the matrices above.

---

## 第 351 页

Symmetric Bilinear Forms





An operator on V may have a symmetric matrix with respect to some but not all bases of V. In contrast, the next result shows that a bilinear form on V has a symmetric matrix with respect to either all bases of V or with respect to no bases of V.

---

## 第 352 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
2 \rho ( u , w ) = \rho ( u + w , u + w ) - \rho ( u , u ) - \rho ( w , w ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l r } { \rho ( u , w ) = \rho \Big ( \displaystyle \sum _ { j = 1 } ^ { n } a _ { j } \rho _ { j } \int \displaystyle \sum _ { k = 1 } ^ { n } b _ { k } e _ { k } \Big ) } & \\ & { } & \\ & { = \displaystyle \sum _ { j = 1 } ^ { n } \sum _ { k = 1 } ^ { n } a _ { j } b _ { k } \rho ( e _ { j } , e _ { k } ) } & \\ & { } & \\ & { = \displaystyle \sum _ { j = 1 } ^ { n } \sum _ { k = 1 } ^ { n } a _ { j } b _ { k } \rho ( e _ { k } , e _ { j } ) } & \\ & { } & \\ & { } & { = \

Proof First suppose (a) holds, so $\rho$ is a symmetric bilinear form. Suppose $e _ { 1 } , \ldots , e _ { n }$ is a basis of V and $j , k \in \{ 1 , \ldots , n \}$ . Then $\rho ( e _ { j } , e _ { k } ) = \rho ( e _ { k } , e _ { j } )$ because $\rho$ is symmetric. Thus $\mathcal { M } ( \boldsymbol { \rho } , ( \boldsymbol { e } _ { 1 } , \dots , \boldsymbol { e } _ { n } ) )$ is a symmetric matrix, showing that (a) implies (b).

Clearly (b) implies (c).

Now suppose (c) holds and $e _ { 1 } , \ldots , e _ { n }$ is a basis of V such that $\mathcal { M } ( \rho , ( e _ { 1 } , \ldots , e _ { n } ) )$ is a symmetric matrix. Suppose $u , w \in V .$ There exist $a _ { 1 } , \ldots , a _ { n } , b _ { 1 } , \ldots , b _ { n } \in \mathbf { F }$ such that $u = a _ { 1 } e _ { 1 } + \cdots + a _ { n } e _ { n }$ and $w = b _ { 1 } e _ { 1 } + \cdots + b _ { n } e _ { n }$ .

Now

$$
\begin{array} { r l r } { \rho ( u , w ) = \rho \Big ( \displaystyle \sum _ { j = 1 } ^ { n } a _ { j } \rho _ { j } \int \displaystyle \sum _ { k = 1 } ^ { n } b _ { k } e _ { k } \Big ) } & \\
 & { } & \\
 & { = \displaystyle \sum _ { j = 1 } ^ { n } \sum _ { k = 1 } ^ { n } a _ { j } b _ { k } \rho ( e _ { j } , e _ { k } ) } & \\
 & { } & \\
 & { = \displaystyle \sum _ { j = 1 } ^ { n } \sum _ { k = 1 } ^ { n } a _ { j } b _ { k } \rho ( e _ { k } , e _ { j } ) } & \\
 & { } & \\
 & { } & { = \rho \Big ( \displaystyle \sum _ { k = 1 } ^ { n } b _ { k } e _ { k } , \displaystyle \sum _ { j = 1 } ^ { n } a _ { j } e _ { j } \Big ) } \\
 & { } & \\
 & { } & { = \rho ( w , u ) , } \end{array}
$$

where the third line holds because ${ \mathcal { M } } ( \rho )$ is a symmetric matrix. The equation above shows that $\rho$ is a symmetric bilinear form, proving that (c) implies (a).

At this point, we have proved that (a), (b), (c) are equivalent.

The equation above shows that $\rho$ is a symmetric bilinear form, proving that (c) implies (a).

At this point, we have proved that (a), (b), (c) are equivalent. Because every diagonal matrix is symmetric, (d) implies (c). To complete the proof, we will show that (a) implies (d) by induction on $n = \dim V .$

If $n = 1$ , then (a) implies (d) because every 1-by-1 matrix is diagonal. Now suppose $n > 1$ and the implication $\mathbf { \Sigma } ( \mathbf { a } ) \ \implies \ \mathbf { \Sigma } ( \mathbf { d } )$ holds for one less dimension. Suppose (a) holds, so $\rho$ is a symmetric bilinear form. If $\rho = 0$ , then the matrix of $\rho$ with respect to every basis of V is the zero matrix, which is a diagonal matrix. Hence we can assume that $\rho \neq 0$ , which means there exist u, $w \in V$ such that $\rho ( u , w ) \neq 0$ . Now

$$
2 \rho ( u , w ) = \rho ( u + w , u + w ) - \rho ( u , u ) - \rho ( w , w ) .
$$

Because the left side of the equation above is nonzero, the three terms on the right cannot all equal 0. Hence there exists $v \in V$ such that $\rho ( v , v ) \neq 0$

Let $U = \{ u \in V : \rho ( u , v ) = 0 \}$ .

Hence there exists $v \in V$ such that $\rho ( v , v ) \neq 0$

Let $U = \{ u \in V : \rho ( u , v ) = 0 \}$ . Thus U is the null space of the linear functional $u \mapsto \rho ( u , v )$ on V. This linear functional is not the zero linear functional because $v \not \in U$ . Thus dim $U = n - 1$ . By our induction hypothesis, there is a basis $e _ { 1 } , \ldots , e _ { n - 1 }$ of U such that the symmetric bilinear form $\rho | _ { U \times U }$ has a diagonal matrix with respect to this basis.

Because $v \not \in U$ , the list $e _ { 1 } , \ldots , e _ { n - 1 } , v$ is a basis of V. Suppose $k \in \{ 1 , \ldots , n { - } 1 \}$ Then $\rho ( e _ { k } , v ) = 0$ by the construction of U. Because $\rho$ is symmetric, we also have $\rho ( v , e _ { k } ) = 0$ . Thus the matrix of $\rho$ with respect to $e _ { 1 } , \ldots , e _ { n - 1 } , v$ is a diagonal matrix, completing the proof that (a) implies (d). ■

---

## 第 353 页

The previous result states that every symmetric bilinear form has a diagonal matrix with respect to some basis. If our vector space happens to be a real inner product space, then the next result shows that every symmetric bilinear form has a diagonal matrix with respect to some orthonormal basis. Note that the inner product here is unrelated to the bilinear form.

---

## 第 354 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { 0 = \alpha ( u + w , u + w ) } \\
 { \quad = \alpha ( u , u ) + \alpha ( u , w ) + \alpha ( w , u ) + \alpha ( w , w ) } \\
 { \quad = \alpha ( u , w ) + \alpha ( w , u ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , w ) = - \beta ( w , u ) = - \beta ( u , w )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho ( u , w ) = \frac { \beta ( u , w ) + \beta ( w , u ) } { 2 } \quad \mathrm { a n d } \quad \alpha ( u , w ) = \frac { \beta ( u , w ) - \beta ( w , u ) } { 2 } .
$$

The next result shows that a bilinear form is alternating if and only if switching the order of the two inputs multiplies the output by —1.



Proof First suppose that α is alternating. $\mathrm { I f } u , w \in V ,$ then

$$
\begin{array} { l } { 0 = \alpha ( u + w , u + w ) } \\
 { \quad = \alpha ( u , u ) + \alpha ( u , w ) + \alpha ( w , u ) + \alpha ( w , w ) } \\
 { \quad = \alpha ( u , w ) + \alpha ( w , u ) . } \end{array}
$$

Thus $\alpha ( u , w ) = - \alpha ( w , u )$ , as desired.

To prove the implication in the other direction, suppose $\alpha ( u , w ) = - \alpha ( w , u )$ for all $u , w \in V .$ Then $\alpha ( v , v ) = - \alpha ( v , v )$ for all $v \in V ,$ which implies that $\alpha ( v , v ) = 0$ for all $v \in V .$ Thus α is alternating. ■

Now we show that the vector space of bilinear forms on V is the direct sum of the symmetric bilinear forms on V and the alternating bilinear forms on V.



Proof The definition of symmetric bilinear form implies that the sum of any two symmetric bilinear forms on V is a symmetric bilinear form on V, and every scalar multiple of any symmetric bilinear form on V is a symmetric bilinear form on V. Also, the zero bilinear form is in $V _ { \mathrm { s y m } } ^ { ( 2 ) }$ .

Thus $V _ { \mathrm { s y m } } ^ { ( 2 ) }$ is a subspace of $V ^ { ( 2 ) } .$ Similarly, the verification that $V _ { \mathrm { a l t } } ^ { ( 2 ) }$ is a subspace of $V ^ { ( 2 ) }$ is straightforward.

Next, we want to show that $\overset { \underset { \mathrm { \ r } } { \ r { ( 2 ) } } } { \ r { V ^ { ( 2 ) } } } = \ r { V _ { \mathrm { s y m } } ^ { ( 2 ) } } + \ r { V _ { \mathrm { a l t } } ^ { ( 2 ) } }$ . To do this, suppose $\beta \in V ^ { ( 2 ) } .$ Define $\rho , \alpha \in V ^ { ( 2 ) }$ by

$$
\rho ( u , w ) = \frac { \beta ( u , w ) + \beta ( w , u ) } { 2 } \quad \mathrm { a n d } \quad \alpha ( u , w ) = \frac { \beta ( u , w ) - \beta ( w , u ) } { 2 } .

$$

Then $\rho \in V _ { \mathrm { s y m } } ^ { ( 2 ) }$ and $\alpha \in V _ { \mathrm { a l t } } ^ { ( 2 ) }$ , and $\beta = \rho + \alpha$ Thus $V ^ { ( 2 ) } = V _ { \mathrm { s y m } } ^ { ( 2 ) } + V _ { \mathrm { a l t } } ^ { ( 2 ) }$

Finally, to show that the intersection of the two subspaces under consideration equals {0}, suppose $\beta \in V _ { \mathrm { s y m } } ^ { ( 2 ) } \cap V _ { \mathrm { a l t } } ^ { ( 2 ) }$ . If $u , w \in V ,$ then 9.16 implies that

$$
\beta ( u , w ) = - \beta ( w , u ) = - \beta ( u , w )
$$

and hence $\beta ( u , w ) = 0$ Thus $\beta = 0$ .Hence $V ^ { ( 2 ) } = V _ { \mathrm { s y m } } ^ { ( 2 ) }$ ⊕ $V _ { \mathrm { a l t } } ^ { ( 2 ) }$ (by 1.46).

---

## 第 355 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( x _ { 1 } , \ldots , x _ { n } ) = \sum _ { k = 1 } ^ { n } \sum _ { j \mathop { = } 1 } ^ { n } A _ { j , k } x _ { j } x _ { k }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( y _ { 1 } , \ldots , y _ { n } ) { \big ) } = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } y _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( x _ { 1 } , \ldots , x _ { n } ) = \beta { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( x _ { 1 } , \ldots , x _ { n } ) { \big ) } = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } x _ { k } .
$$

Quadratic Forms



Note that if $\beta$ is a bilinear form, then $q _ { \beta } = 0$ if and only if $\beta$ is alternating.



The quadratic form in the example above is typical of quadratic forms on $\mathbf { F } _ { \mathrm { ~ ; ~ } } ^ { n }$ as shown in the next result.



Proof First suppose q is a quadratic form on $\mathbf { F } ^ { n } .$ Thus there exists a bilinear form $\beta$ on $\mathbf { F } ^ { n }$ such that $q = q _ { \beta }$ . Let A be the matrix of $\beta$ with respect to the standard basis of $\mathbf { F } ^ { n } .$ Then for all $( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { F } ^ { n } $ we have the desired equation

$$
q ( x _ { 1 } , \ldots , x _ { n } ) = \beta { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( x _ { 1 } , \ldots , x _ { n } ) { \big ) } = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } x _ { k } .

$$

Conversely, suppose there exist numbers $A _ { j , k } \in \mathbf { F } \operatorname { f o r } j , k \in \{ 1 , \ldots , n \}$ such that

$$
q ( x _ { 1 } , \ldots , x _ { n } ) = \sum _ { k = 1 } ^ { n } \sum _ { j \mathop { = } 1 } ^ { n } A _ { j , k } x _ { j } x _ { k }
$$

for all $( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { F } ^ { n } .$ Define a bilinear form $\beta$ on $\mathbf { F } ^ { n }$ by

$$
\beta { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( y _ { 1 } , \ldots , y _ { n } ) { \big ) } = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } A _ { j , k } x _ { j } y _ { k } .
$$

Then $q = q _ { \beta }$ , as desired.

---

## 第 356 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho ( u , w ) = { \frac { q ( u + w ) - q ( u ) - q ( w ) } { 2 } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q = q _ { \beta } = q _ { \rho } + q _ { \alpha } = q _ { \rho } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho ^ { \prime } = \rho ( \mathrm { b j } 9 . 1 7 )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \rho ( v , v ) = { \frac { q ( 2 v ) - q ( v ) - q ( v ) } { 2 } } = { \frac { 4 q ( v ) - 2 q ( v ) } { 2 } } = q ( v ) . }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( u + w ) - q ( u ) - q ( w ) = \rho ( u + w , u + w ) - \rho ( u , u ) - \rho ( w , w ) = 2 \rho ( u , w ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( \lambda v ) = \rho ( \lambda v , \lambda v ) = \lambda \rho ( v , \lambda v ) = \lambda ^ { 2 } \rho ( v , v ) = \lambda ^ { 2 } q ( v ) ,
$$

Although quadratic forms are defined in terms of an arbitrary bilinear form, the equivalence of (a) and (b) in the result below shows that a symmetric bilinear form can always be used.



Proof First suppose (a) holds, so q is a quadratic form. Hence there exists a bilinear form $\beta$ such that $q = q _ { \beta }$ . By 9.17, there exist a symmetric bilinear form $\rho$ on V and an alternating bilinear form α on V such that $\beta = \rho + \alpha$ . Now

$$
q = q _ { \beta } = q _ { \rho } + q _ { \alpha } = q _ { \rho } .
$$

If $\rho ^ { \prime } \in V _ { \mathrm { s y m } } ^ { ( 2 ) }$ also satisfies $q _ { \rho ^ { \prime } } = q$ , then $q _ { \rho ^ { \prime } - \rho } = 0 ;$ thus $\rho ^ { \prime } - \rho \in V _ { \mathrm { s y m } } ^ { ( 2 ) } \cap V _ { \mathrm { a l t } } ^ { ( 2 ) }$

$$
\rho ^ { \prime } = \rho ( \mathrm { b j } 9 . 1 7 )
$$

Now suppose (b) holds, so there exists a symmetric bilinear form $\rho$ on V such that $q = q _ { \rho }$ .

1 7 )
$$

Now suppose (b) holds, so there exists a symmetric bilinear form $\rho$ on V such that $q = q _ { \rho }$ . If $\lambda \in \mathbf { F }$ and $v \in V$ then

$$
q ( \lambda v ) = \rho ( \lambda v , \lambda v ) = \lambda \rho ( v , \lambda v ) = \lambda ^ { 2 } \rho ( v , v ) = \lambda ^ { 2 } q ( v ) ,
$$

showing that the first part of (c) holds.

If u, $w \in V ,$ then

$$
q ( u + w ) - q ( u ) - q ( w ) = \rho ( u + w , u + w ) - \rho ( u , u ) - \rho ( w , w ) = 2 \rho ( u , w ) .
$$

Thus the function $( u , w ) \mapsto q ( u + w ) - q ( u ) - q ( w )$ equals $2 \rho ,$ which is a symmetric bilinear form on V, completing the proof that (b) implies (c).

Clearly (c) implies (d).

Now suppose (d) holds. Let $\rho$ be the symmetric bilinear form on V defined by

$$
\rho ( u , w ) = { \frac { q ( u + w ) - q ( u ) - q ( w ) } { 2 } } .

$$

If $v \in V ,$ then

$$
{ \rho ( v , v ) = { \frac { q ( 2 v ) - q ( v ) - q ( v ) } { 2 } } = { \frac { 4 q ( v ) - 2 q ( v ) } { 2 } } = q ( v ) . }
$$

Thus $q = q _ { \rho } ^ { } .$ , completing the proof that (d) implies (a).
