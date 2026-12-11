# LADR4e

> 来源文件：`LADR4e.pdf` ｜ 索引版本：version-3 ｜ 第 3/6 部分

---

## 第 159 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 0 } I + c _ { 1 } T + \cdots + c _ { m - 1 } T ^ { m - 1 } = - T ^ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 0 } v + c _ { 1 } T v + \cdots + c _ { \dim V - 1 } T ^ { \dim V - 1 } v = - T ^ { \dim V } v .
$$

The paragraph above shows that there is a monic polynomial of degree at most dim $V$ that when applied to T gives the 0 operator. Thus there is a monic polynomial of smallest degree with this property, completing the existence part of this result.

Let $p \in { \mathcal { P } } ( \mathbf { F } )$ be a monic polynomial of smallest degree such that $p ( T ) = 0$ To prove the uniqueness part of the result, suppose $r \in \mathcal { P } ( \mathbf { F } )$ is a monic polynomial of the same degree as $p$ and $r ( T ) = 0 \quad$ Then $( p - r ) ( T ) = 0$ and also deg $( p - r ) < \deg p .$ If $p - r$ were not equal to 0, then we could divide $p - r$ by the coefficient of the highest-order term in $p - r$ to get a monic polynomial (of smaller degree than $p )$ that when applied to $T$ gives the 0 operator. Thus $p - r = 0$ as desired. ■

The previous result justifies the following definition.



To compute the minimal polynomial of an operator $T \in { \mathcal { L } } ( V )$ , we need to find the smallest positive integer m such that the equation

$$
c _ { 0 } I + c _ { 1 } T + \cdots + c _ { m - 1 } T ^ { m - 1 } = - T ^ { m }
$$

has a solution $c _ { 0 } , c _ { 1 } , \ldots , c _ { m - 1 } \in \mathbf { F }$ .

If we pick a basis of V and replace T in the equation above with the matrix of T, then the equation above can be thought of as a system of (dim $V ) ^ { 2 }$ linear equations in the m unknowns $c _ { 0 } , c _ { 1 } , \ldots , c _ { m - 1 } \in \mathbf { F }$ Gaussian elimination or another fast method of solving systems of linear equations can tell us whether a solution exists, testing successive values $m = 1 , 2 , \ldots$ until a solution exists. By 5.22, a solution exists for some smallest positive integer $m \leq \dim V .$ The minimal polynomial of T is then $c _ { 0 } + c _ { 1 } z + \cdots + c _ { m - 1 } z ^ { m - 1 } + z ^ { m } .$

Even faster (usually), pick $v \in V$ with $v \neq 0$ and consider the equation

5.25

$$
c _ { 0 } v + c _ { 1 } T v + \cdots + c _ { \dim V - 1 } T ^ { \dim V - 1 } v = - T ^ { \dim V } v .

$$

Use a basis of V to convert the equation above to a system of dim V linear equations in dim V unknowns $c _ { 0 } , c _ { 1 } , \ldots , c _ { \dim V - 1 }$ If this system of equations has a unique solution $c _ { 0 } , c _ { 1 } , \ldots , c _ { \dim V - 1 }$ (as happens most of the time), then the scalars $c _ { 0 } , c _ { 1 } , \ldots , c _ { \mathrm { d i m } V - 1 } .$ ,1 are the coefficients of the minimal polynomial of T (because 5.22 states that the degree of the minimal polynomial is at most dim V).

Consider operators on $\mathbf { R } ^ { 4 }$ (thought of as 4-by-4 matrices with respect to the standard basis), and take $v = ( 1 , 0 , 0 , 0 )$



in the paragraph above. The faster method described above works on over $9 9 . 8 \%$ of the 4-by-4 matrices with integer entries in the interval [–10, 10] and on over 99.999% of the 4-by-4 matrices with integer entries in [-100, 100].

---

## 第 160 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T e _ { 1 } = e _ { 2 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { c c c c c } { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { - 3 } } \\
 { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 6 } } \\
 { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } \end{array} \right)
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( z ) = ( z - \lambda ) q ( z ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { 3 } e _ { 1 } = T ( T ^ { 2 } e _ { 1 } ) = T e _ { 3 } = e _ { 4 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { 2 } e _ { 1 } = T ( T e _ { 1 } ) = T e _ { 2 } = e _ { 3 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( T - \lambda I ) \big ( q ( T ) v \big )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ^ { 4 } e _ { 1 } = T ( T ^ { 3 } e _ { 1 } ) = T e _ { 4 } = e _ { 5 } ,
$$

The next example illustrates the faster procedure discussed above.

5.26 example: minimal polynomial of an operator on $\mathbf { F } ^ { 5 }$

Suppose $T \in \mathcal { L } ( \mathbf { F } ^ { 5 } )$ and

$$
\mathcal { M } ( T ) = \left( \begin{array} { c c c c c } { { 0 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { - 3 } } \\
 { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } & { { 6 } } \\
 { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 1 } } & { { 0 } } \end{array} \right)
$$

with respect to the standard basis $e _ { 1 } , e _ { 2 } , e _ { 3 } , e _ { 4 } , e _ { 5 }$ .

Taking $v = e _ { 1 }$ for 5.25, we have

$$
T e _ { 1 } = e _ { 2 } ,
$$

$$
T ^ { 4 } e _ { 1 } = T ( T ^ { 3 } e _ { 1 } ) = T e _ { 4 } = e _ { 5 } ,
$$

$$
T ^ { 2 } e _ { 1 } = T ( T e _ { 1 } ) = T e _ { 2 } = e _ { 3 } ,
$$

$$
T ^ { 3 } e _ { 1 } = T ( T ^ { 2 } e _ { 1 } ) = T e _ { 3 } = e _ { 4 } ,
$$

Thus $3 e _ { 1 } - 6 T e _ { 1 } = - T ^ { 5 } e _ { 1 }$ . The list $e _ { 1 } , T e _ { 1 } , T ^ { 2 } e _ { 1 } , T ^ { 3 } e _ { 1 } , T ^ { 4 } e _ { 1 }$ , which equals the list $e _ { 1 } , e _ { 2 } , e _ { 3 } , e _ { 4 } , e _ { 5 }$ , is linearly independent, so no other linear combination of this list equals $- T ^ { 5 } e _ { 1 }$ .

Hence the minimal polynomial of T is $3 - 6 z + z ^ { 5 } .$

Recall that by definition, eigenvalues of operators on V and zeros of polynomials in ${ \mathcal { P } } ( \mathbf { F } )$ must be elements of F. In particular, if $\mathbf { F } = \mathbf { R }$ , then eigenvalues and zeros must be real numbers.



Proof Let $p$ be the minimal polynomial of $T .$

(a) First suppose $\lambda \in \mathbf { F }$ is a zero of $p .$ Then $p$ can be written in the form

$$
p ( z ) = ( z - \lambda ) q ( z ) ,
$$

where $q$ is a monic polynomial with coefficients in F (see 4.6). Because $p ( T ) = 0 $ , we have

$$
0 = ( T - \lambda I ) \big ( q ( T ) v \big )
$$

for all $v \in V .$ Because deg $q = ( \deg p ) - 1$ and $p$ is the minimal polynomial of $T .$ , there exists at least one vector $v \in V$ such that $q ( T ) v \neq 0$ . The equation above thus implies that λ is an eigenvalue of $T .$ , as desired.

---

## 第 161 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( T ) v = p ( \lambda ) v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
3 - 6 z + z ^ { 5 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
- 1 . 6 7 , \quad 0 . 5 1 , \quad 1 . 4 0 , \quad - 0 . 1 2 + 1 . 5 9 i , \quad - 0 . 1 2 - 1 . 5 9 i .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } ) = ( - 3 z _ { 5 } , z _ { 1 } + 6 z _ { 5 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) .
$$

To prove that every eigenvalue of T is a zero of $p ,$ now suppose $\lambda \in \mathbf { F }$ is an eigenvalue of $T .$ Thus there exists $v \in V$ with $v \neq 0$ such that $T v = \lambda v$ Repeated applications of T to both sides of this equation show that $T ^ { k } v = \lambda ^ { k } v$ for every nonnegative integer k. Thus

$$
p ( T ) v = p ( \lambda ) v .
$$

Because $p$ is the minimal polynomial of $T$ , we have $p ( T ) v = 0$ . Hence the equation above implies that $p ( \lambda ) = 0$ . Thus λ is a zero of $p ,$ as desired.

(b) To get the desired result, use (a) and the second version of the fundamental theorem of algebra (see 4.13) ■

A nonzero polynomial has at most as many distinct zeros as its degree (see 4.8). Thus (a) of the previous result, along with the result that the minimal polynomial of an operator on V has degree at most dim V, gives an alternative proof of 5.12, which states that an operator on V has at most dim V distinct eigenvalues.

Every monic polynomial is the minimal polynomial of some operator, as shown by Exercise 16, which generalizes Example 5.26. Thus 5.27(a) shows that finding exact expressions for the eigenvalues of an operator is equivalent to the problem of finding exact expressions for the zeros of a polynomial (and thus is not possible for some operators).

Thus 5.27(a) shows that finding exact expressions for the eigenvalues of an operator is equivalent to the problem of finding exact expressions for the zeros of a polynomial (and thus is not possible for some operators).

| 5.28 example: An operator whose eigenvalues cannot be found exactly

Let $T \in \mathcal { L } ( \mathbf { C } ^ { 5 } )$ be the operator defined by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } ) = ( - 3 z _ { 5 } , z _ { 1 } + 6 z _ { 5 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) .
$$

The matrix of T with respect to the standard basis of ${ \bf C } ^ { 5 }$ is the 5-by-5 matrix in Example 5.26. As we showed in that example, the minimal polynomial of $T$ is the polynomial

$$
3 - 6 z + z ^ { 5 } .
$$

No zero of the polynomial above can be expressed using rational numbers, roots of rational numbers, and the usual rules of arithmetic (a proof of this would take us considerably beyond linear algebra). Because the zeros of the polynomial above are the eigenvalues of T [by 5.27(a)], we cannot find an exact expression for any eigenvalue of T in any familiar form.

Numerical techniques, which we will not discuss here, show that the zeros of the polynomial above, and thus the eigenvalues of $T _ { \ast }$ are approximately the following five complex numbers:

$$
- 1 . 6 7 , \quad 0 .

6 7 , \quad 0 . 5 1 , \quad 1 . 4 0 , \quad - 0 . 1 2 + 1 . 5 9 i , \quad - 0 . 1 2 - 1 . 5 9 i .
$$

Note that the two nonreal zeros of this polynomial are complex conjugates of each other, as we expect for a polynomial with real coefficients (see 4.14).

---

## 第 162 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = q ( T ) = p ( T ) s ( T ) + r ( T ) = r ( T ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( T ) = p ( T ) s ( T ) = 0 s ( T ) = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( T ) u = 0 { \mathrm { f o r a l l } } u \in U .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q = p s + r
$$

The next result completely characterizes the polynomials that when applied to an operator give the 0 operator.



Proof Let p denote the minimal polynomial of $T .$

First suppose $q ( T ) = 0$ By the division algorithm for polynomials (4.9), there exist polynomials $s , r \in \mathcal { P } ( \mathbf { F } )$ such that

5.30

$$
q = p s + r
$$

and deg $r < \deg p ,$ We have

$$
0 = q ( T ) = p ( T ) s ( T ) + r ( T ) = r ( T ) .
$$

The equation above implies that $r = 0$ (otherwise, dividing r by its highest-degree coefficient would produce a monic polynomial that when applied to T gives 0; this polynomial would have a smaller degree than the minimal polynomial, which would be a contradiction). Thus 5.30 becomes the equation $q = p s$ . Hence $q$ is a polynomial multiple of $p _ { : }$ as desired.

To prove the other direction, now suppose q is a polynomial multiple of $p .$ Thus there exists a polynomial $s \in \mathcal { P } ( \mathbf { F } )$ such that $q = p s$ We have

$$
q ( T ) = p ( T ) s ( T ) = 0 s ( T ) = 0 ,
$$

as desired.

The next result is a nice consequence of the result above.

Proof Suppose p is the minimal polynomial of T. Thus $p ( T ) v = 0$ for all $v \in V .$ In particular,

$$
p ( T ) u = 0 { \mathrm { f o r a l l } } u \in U .
$$

Thus $p ( T \vert _ { U } ) = 0$ . Now 5.29, applied to the operator $T | _ { U }$ in place of $T ,$ implies that p is a polynomial multiple of the minimal polynomial of $T | _ { U }$ ■

See Exercise 25 for a result about quotient operators that is analogous to the result above.

The next result shows that the constant term of the minimal polynomial of an operator determines whether the operator is invertible.

---

## 第 163 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
W = \mathsf { s p a n } ( w , T w )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( T w ) =
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
W = 2
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
- b T w - c w
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim ( U + W ) = \dim U + \dim W - \dim ( U \cap W ) = \dim U + 2 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { 0 = ( T ^ { 2 } + b T + c I ) v = ( \lambda ^ { 2 } + b \lambda + c ) v = \Big ( \big ( \lambda + \frac { b } { 2 } \big ) ^ { 2 } + c - \frac { b ^ { 2 } } { 4 } \Big ) v . } \end{array}
$$

Eigenvalues on Odd-Dimensional Real Vector Spaces

The next result will be the key tool that we use to show that every operator on an odd-dimensional real vector space has an eigenvalue.



Proof Recall that null $\left( T ^ { 2 } + b T + c I \right)$ is invariant under T (by 5.18). By replacing V with null $\left( T ^ { 2 } + b T + c I \right)$ and replacing T with T restricted to null $\left( T ^ { 2 } + b T + c I \right)$ we can assume that $T ^ { 2 } + b T + c I = 0 ;$ we now need to prove that dim V is even. Suppose $\lambda \in \mathbf { R }$ and $v \in V$ are such that $T v = \lambda v$ Then

$$
\begin{array} { r } { 0 = ( T ^ { 2 } + b T + c I ) v = ( \lambda ^ { 2 } + b \lambda + c ) v = \Big ( \big ( \lambda + \frac { b } { 2 } \big ) ^ { 2 } + c - \frac { b ^ { 2 } } { 4 } \Big ) v . } \end{array}
$$

The term in large parentheses above is a positive number. Thus the equation above implies that $v = 0$ Hence we have shown that T has no eigenvectors.

Let U be a subspace of V that is invariant under T and has the largest dimension among all subspaces of V that are invariant under T and have even dimension.

Let U be a subspace of V that is invariant under T and has the largest dimension among all subspaces of V that are invariant under T and have even dimension. If $U = V ,$ then we are done; otherwise assume there exists $w \in V$ such that $w \not \in U$

$$
W = \mathsf { s p a n } ( w , T w )
$$

$$
- b T w - c w
$$

$$
W = 2
$$

$$
T ( T w ) =
$$

$$
\dim ( U + W ) = \dim U + \dim W - \dim ( U \cap W ) = \dim U + 2 ,
$$

where $U \cap W = \{ 0 \}$ because otherwise U ∩ W would be a one-dimensional subspace of V that is invariant under T (impossible because T has no eigenvectors).

Because U + W is invariant under T, the equation above shows that there exists a subspace of V invariant under T of even dimension larger than dim U. Thus the assumption that $U \neq V$ was incorrect. Hence V has even dimension. ■

---

## 第 164 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim V = \dim { \mathrm { n u l l } } ( T ^ { 2 } + b T + c I ) + \dim { \mathrm { r a n g e } } ( T ^ { 2 } + b T + c I ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler The next result states that on odd-dimensional vector spaces, every operator has an eigenvalue. We already know this result for finite-dimensional complex vector spaces (without the odd hypothesis). Thus in the proof below, we will assume that $\mathbf { F } = \mathbf { R }$
Structured table: <table><tr><td></td>
<td>5.34 operators on odd-dimensional vector spaces have eigenvalues</td>
</tr>
<tr><td>Every operator on an odd-dimensional vector space has an eigenvalue.</td>
<td></td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = p ( T ) = \bigl ( q ( T ) \bigr ) \bigl ( T ^ { 2 } + b T + c I \bigr ) ,
$$

[图像描述] part01_18d79c0ea4b062cfd08f34e548213b0e53632a1ed49a6ed9c6179aee72eace06.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 5.34 operators on odd-dimensional vector spaces have eigenvalues，正文一句话：奇数维向量空间上的每个算子都有特征值。

<table><tr><td></td>
<td>5.34 operators on odd-dimensional vector spaces have eigenvalues</td>
</tr>
<tr><td>Every operator on an odd-dimensional vector space has an eigenvalue.</td>
<td></td>
</tr>
</table>

The next result states that on odd-dimensional vector spaces, every operator has an eigenvalue. We already know this result for finite-dimensional complex vector spaces (without the odd hypothesis). Thus in the proof below, we will assume that $\mathbf { F } = \mathbf { R }$

Proof Suppose $\mathbf { F } = \mathbf { R }$ and V is finite-dimensional. Let $n = \dim V ,$ and suppose n is an odd number. Let $T \in { \mathcal { L } } ( V )$ . We will use induction on n in steps of size two to show that T has an eigenvalue. To get started, note that the desired result holds if dim $V = 1$ because then every nonzero vector in V is an eigenvector of T.

Now suppose that $n \geq 3$ and the desired result holds for all operators on all odd-dimensional vector spaces of dimension less than n. Let p denote the minimal polynomial of T. If p is a polynomial multiple of $x - \lambda$ for some $\lambda \in \mathbf { R }$ , then λ is an eigenvalue of $T \ [ \mathrm { b y } \ 5 . 2 7 ( \mathrm { a } ) ]$ and we are done.

2 7 ( \mathrm { a } ) ]$ and we are done. Thus we can assume that there exist b, $c \in \mathbf { R }$ such that $b ^ { 2 } < 4 c$ and $p$ is a polynomial multiple of $x ^ { 2 } + b x + c$ (see 4.16).

There exists a monic polynomial $q \in \mathcal { P } ( { \bf R } )$ such that $p ( x ) = q ( x ) { \bigl ( } x ^ { 2 } + b x + c { \bigr ) }$ for all $x \in \mathbf { R }$ . Now

$$
0 = p ( T ) = \bigl ( q ( T ) \bigr ) \bigl ( T ^ { 2 } + b T + c I \bigr ) ,
$$

which means that $q ( T )$ equals 0 on range $( T ^ { 2 } + b T + c I )$ . Because deg q < deg p and p is the minimal polynomial of T, this implies that range $( T ^ { 2 } + b T + c I ) \neq V .$

The fundamental theorem of linear maps (3.21) tells us that

$$
\dim V = \dim { \mathrm { n u l l } } ( T ^ { 2 } + b T + c I ) + \dim { \mathrm { r a n g e } } ( T ^ { 2 } + b T + c I ) .

$$

Because dim V is odd (by hypothesis) and dim null $( T ^ { 2 } + b T + c I )$ is even (by 5.33), the equation above shows that dim range $\left( T ^ { 2 } + b T + c I \right)$ is odd.

Hence range $\left( T ^ { 2 } + b T + c I \right)$ is a subspace of V that is invariant under T (by 5.18) and that has odd dimension less than dim V. Our induction hypothesis now implies that T restricted to range $( T ^ { 2 } + b T + c I )$ has an eigenvalue, which means that T has an eigenvalue. ■

See Exercise 23 in Section 8B and Exercise 10 in Section 9C for alternative proofs of the result above.

Exercises 5B

1 Suppose $T \in { \mathcal { L } } ( V )$ . Prove that 9 is an eigenvalue of $T ^ { 2 }$ if and only if 3 or —3 is an eigenvalue of T.

2 Suppose V is a complex vector space and $T \in { \mathcal { L } } ( V )$ has no eigenvalues Prove that every subspace of V invariant under T is either {0} or infinitedimensional.

---

## 第 165 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ { \begin{array} { l l } { z - a } & { { \mathrm { i f ~ } } b = c = 0 { \mathrm { ~ a n d ~ } } a = d , } \\
 { z ^ { 2 } - ( a + d ) z + ( a d - b c ) } & { { \mathrm { o t h e r w i s e . } } } \end{array} } \right.
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( v , T v , \dots , T ^ { m } v ) = \operatorname { s p a n } ( v , T v , \dots , T ^ { \dim V - 1 } v )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( x _ { 1 } + \cdots + x _ { n } , \ldots , x _ { 1 } + \cdots + x _ { n } ) .
$$

3 Suppose n is an integer with $n > 1$ and $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ is defined by

$$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( x _ { 1 } + \cdots + x _ { n } , \ldots , x _ { 1 } + \cdots + x _ { n } ) .
$$

(a) Find all eigenvalues and eigenvectors of T.

(b) Find the minimal polynomial of T.

The matrix of T with respect to the standard basis of $\mathbf { F } ^ { n }$ consists of all 1's.

Suppose $\mathbf { F } = \mathbf { C } , T \in \mathcal { L } ( V ) , p \in \mathcal { P } ( \mathbf { C } )$ is a nonconstant polynomial, and $\alpha \in \mathbf { C }$ . Prove that α is an eigenvalue of $p ( T )$ if and only if $\alpha = p ( \boldsymbol { \lambda } )$ for some eigenvalue λ of T.

5 Give an example of an operator on $\mathbf { R } ^ { 2 }$ that shows the result in Exercise 4 does not hold if C is replaced with R.

6 Suppose $T \in { \mathcal { L } } ( \mathbf { F } ^ { 2 } )$ is defined by $T ( w , z ) = ( - z , w )$ . Find the minimal polynomial of T.

Find the minimal polynomial of T.

(a) Give an example of $S , T \in \mathcal { L } ( \mathbf { F } ^ { 2 } )$ such that the minimal polynomial of ST does not equal the minimal polynomial of TS.

(b) Suppose V is finite-dimensional and $S , T \in { \mathcal { L } } ( V )$ . Prove that if at least one of S, T is invertible, then the minimal polynomial of $S T$ equals the minimal polynomial of TS.

Hint: Show that if S is invertible and $p \in { \mathcal { P } } ( \mathbf { F } )$ , then $p ( T S ) = S ^ { - 1 } p ( S T ) S .$

Suppose $T \in \mathcal { L } ( \mathbf { R } ^ { 2 } )$ is the operator of counterclockwise rotation by $1 ^ { \circ }$ . Find the minimal polynomial of T.

Because dim $\mathbf { R } ^ { 2 } = 2 ,$ the degree of the minimal polynomial of T is at most 2. Thus the minimal polynomial of T is not the tempting polynomial $x ^ { 1 8 0 } + 1$ even though $T ^ { 1 8 0 } = - I .$

Suppose $T \in { \mathcal { L } } ( V )$ is such that with respect to some basis of $V ,$ all entries of the matrix of T are rational numbers. Explain why all coefficients of the minimal polynomial of T are rational numbers.

Explain why all coefficients of the minimal polynomial of T are rational numbers.

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and $v \in V .$ Prove that

$$
\operatorname { s p a n } ( v , T v , \dots , T ^ { m } v ) = \operatorname { s p a n } ( v , T v , \dots , T ^ { \dim V - 1 } v )
$$

for all integers $m \geq \dim V - 1$

11 Suppose V is a two-dimensional vector space, $T \in { \mathcal { L } } ( V )$ , and the matrix of T with respect to some basis of V is $\left( \begin{array} { l l } { a } & { c } \\
 { b } & { d } \end{array} \right)$

(a) Show that $T ^ { 2 } - ( a + d ) T + ( a d - b c ) I = 0 .$

(b) Show that the minimal polynomial of T equals

$$
\left\{ { \begin{array} { l l } { z - a } & { { \mathrm { i f ~ } } b = c = 0 { \mathrm { ~ a n d ~ } } a = d , } \\
 { z ^ { 2 } - ( a + d ) z + ( a d - b c ) } & { { \mathrm { o t h e r w i s e . } } } \end{array} } \right.
$$

7

8

9

10

---

## 第 166 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c c c } { { 0 } } & { { } } & { { } } & { { } } & { { - a _ { 0 } } } \\
 { { 1 } } & { { 0 } } & { { } } & { { } } & { { - a _ { 1 } } } \\
 { { } } & { { 1 } } & { { \ddots } } & { { } } & { { - a _ { 2 } } } \\
 { { } } & { { } } & { { \ddots } } & { { } } & { { } } & { { \vdots } } \\
 { { } } & { { } } & { { } } & { { 0 } } & { { - a _ { n - 2 } } } \\
 { { } } & { { } } & { { } } & { { 1 } } & { { - a _ { n - 1 } } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
f ( \lambda ) = \dim \operatorname { r a n g e } ( T - \lambda I ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 0 } + a _ { 1 } z + \cdots + a _ { n - 1 } z ^ { n - 1 } + z ^ { n } .
$$

Define $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ by $T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \ldots , x _ { n } ) = ( x _ { 1 } , 2 x _ { 2 } , 3 x _ { 3 } , \ldots , n x _ { n } )$ . Find the minimal polynomial of T.

13 Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and $p \in { \mathcal { P } } ( \mathbf { F } )$ . Prove that there exists a unique $r \in \mathcal { P } ( \mathbf { F } )$ such that $p ( T ) = r ( T )$ and deg r is less than the degree of the minimal polynomial of T.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ has minimal polynomial $4 + 5 z - 6 z ^ { 2 } - 7 z ^ { 3 } + 2 z ^ { 4 } + z ^ { 5 } .$ Find the minimal polynomial of $\bar { T } ^ { - 1 }$

Suppose V is a finite-dimensional complex vector space with dim $V > 0$ and $T \in { \mathcal { L } } ( V )$ . Define $f \colon { \mathbf { C } }  { \mathbf { R } }$ by

$$
f ( \lambda ) = \dim \operatorname { r a n g e } ( T - \lambda I ) .

$$

Prove that f is not a continuous function.

Suppose $a _ { 0 } , \ldots , a _ { n - 1 } \in \mathbf { F }$ . Let T be the operator on $\mathbf { F } ^ { n }$ whose matrix (with respect to the standard basis) is

$$
\left( \begin{array} { c c c c c c } { { 0 } } & { { } } & { { } } & { { } } & { { - a _ { 0 } } } \\
 { { 1 } } & { { 0 } } & { { } } & { { } } & { { - a _ { 1 } } } \\
 { { } } & { { 1 } } & { { \ddots } } & { { } } & { { - a _ { 2 } } } \\
 { { } } & { { } } & { { \ddots } } & { { } } & { { } } & { { \vdots } } \\
 { { } } & { { } } & { { } } & { { 0 } } & { { - a _ { n - 2 } } } \\
 { { } } & { { } } & { { } } & { { 1 } } & { { - a _ { n - 1 } } } \end{array} \right) .
$$

Here all entries of the matrix are 0 except for all $\mathrm { 1 3 }$ on the line under the diagonal and the entries in the last column (some of which might also be 0).

$$

Here all entries of the matrix are 0 except for all $\mathrm { 1 3 }$ on the line under the diagonal and the entries in the last column (some of which might also be 0). Show that the minimal polynomial of T is the polynomial

$$
a _ { 0 } + a _ { 1 } z + \cdots + a _ { n - 1 } z ^ { n - 1 } + z ^ { n } .
$$

The matrix above is called the companion matrix of the polynomial above. This exercise shows that every monic polynomial is the minimal polynomial of some operator. Hence a formula or an algorithm that could produce exact eigenvalues for each operator on each $\mathbf { F } ^ { n }$ could then produce exact zeros for each polynomial [by 5.27(a)]. Thus there is no such formula or algorithm. However, efficient numerical methods exist for obtaining very good approximations for the eigenvalues of an operator.

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and p is the minimal polynomial of T. Suppose $\lambda \in \mathbf { F }$ . Show that the minimal polynomial of $T - \lambda I$ is the polynomial q defined by $q ( z ) = p ( z + \lambda )$

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and p is the minimal polynomial of T. Suppose $\lambda \in { \bf F } \backslash \{ 0 \}$ .

Show that the minimal polynomial of $\lambda T$ is the polynomial q defined by $q ( z ) = \lambda ^ { \deg p } p { \biggl ( } { \frac { z } { \lambda } } { \biggr ) }$

16

15

14

12

17

18

---

## 第 167 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathcal { E } } = \{ q ( T ) : q \in { \mathcal { P } } ( \mathbf { F } ) \} .
$$

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Let $\mathcal { E }$ be the subspace of ${ \mathcal { L } } ( V )$ defined by

$$
{ \mathcal { E } } = \{ q ( T ) : q \in { \mathcal { P } } ( \mathbf { F } ) \} .
$$

Prove that dim & equals the degree of the minimal polynomial of T.

Suppose $T \in \mathcal { L } ( { \bf F } ^ { 4 } )$ is such that the eigenvalues of T are 3, 5,8. Prove that $( T - 3 I ) ^ { 2 } ( T - 5 I ) ^ { 2 } ( T - 8 I ) ^ { 2 } = 0 .$

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that the minimal polynomial of T has degree at most 1 + dim range T.

If dim range $T < \dim V - 1$ , then this exercise gives a better upper bound than 5.22 for the degree of the minimal polynomial of T.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that T is invertible if and only $\mathrm { i f } \ I \in \operatorname { s p a n } ( T , T ^ { 2 } , \ldots , T ^ { \dim V } )$

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ .

Let $n = \dim V .$ Prove that if $v \in V ,$ then span $( v , T v , \ldots , T ^ { n - 1 } v )$ is invariant under T

Suppose V is a finite-dimensional complex vector space. Suppose $T \in { \mathcal { L } } ( V )$ is such that 5 and 6 are eigenvalues of T and that T has no other eigenvalues. Prove that $( T - 5 I )$ dim $\overset { V \mathrm { - } \mathrm { 1 } } { ( T - 6 I ) }$ dim $V ^ { - 1 } = 0$

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and U is a subspace of V that is invariant under T.

(a) Prove that the minimal polynomial of T is a polynomial multiple of the minimal polynomial of the quotient operator $T / U$

(b) Prove that

(minimal polynomial of $T \vert _ { U } ) \times$ (minimal polynomial of $T / U )$

is a polynomial multiple of the minimal polynomial of T.

The quotient operator $T / U$ was defned in Exercise 38 in Section 5A.

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and U is a subspace of V that is invariant under T. Prove that the set of eigenvalues of T equals the union of the set of eigenvalues of $T | _ { U }$ and the set of eigenvalues of $T / U$

Suppose $\textbf { F } = \textbf { R }$ , V is finite-dimensional, and $T \in { \mathcal { L } } ( V )$ . Prove that the minimal polynomial of $T _ { \mathbf { C } }$ equals the minimal polynomial of T.

The complexification $T _ { \mathbf { C } }$ was defined in Exercise 33 of Section 3B.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that the minimal polynomial of $T ^ { \prime } \in { \mathcal { L } } ( V ^ { \prime } )$ equals the minimal polynomial of $T .$

The dual map $T ^ { \prime }$ was defned in Section 3F.

Show that every operator on a finite-dimensional vector space of dimension at least two has an invariant subspace of dimension two.

Exercise 6 in Section 5C will give an improvement of this result when ${ \bf F } = { \bf C } .$

24

25

26

27

20

28

21

29

19

---

## 第 168 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right) ,
$$

5C Upper-Triangular Matrices

In Chapter 3 we defined the matrix of a linear map from a finite-dimensional vector space to another finite-dimensional vector space. That matrix depends on a choice of basis of each of the two vector spaces. Now that we are studying operators, which map a vector space to itself, the emphasis is on using only one basis.



Operators have square matrices (meaning that the number of rows equals the number of columns), rather than the more general rectangular matrices that we considered earlier for linear maps.

If T is an operator on $\mathbf { F } ^ { n }$ and no basis is specified, assume that the basis in question is the standard one (where the $k ^ { \mathrm { t h } }$ basis vector is 1 in the $k ^ { \mathrm { { t h } } }$ slot and 0 in all other slots). You can then think of the $k ^ { \mathrm { t h } }$ column of ${ \mathcal { M } } ( T )$ as $T$ applied to the $k ^ { \mathrm { { t h } } }$ basis vector, where we identify n-by-1 column vectors with elements of $\mathbf { F } ^ { n } .$

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ by $T ( x , y , z ) = ( 2 x + y , 5 y + 3 z , 8 z )$ . Then the matrix of $T$ with respect to the standard basis of $\mathbf { F } ^ { 3 }$ is

$$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right) ,
$$

as you should verify.

A central goal of linear algebra is to show that given an operator $T$ on a finitedimensional vector space V, there exists a basis of V with respect to which T has a reasonably simple matrix. To make this vague formulation a bit more precise, we might try to choose a basis of V such that ${ \mathcal { M } } ( T )$ has many $0 ^ { \circ } \mathrm { s }$

---

## 第 169 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { \lambda _ { 1 } } } & { { } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { n } } } \end{array} \right) ;
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right)
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \left( \begin{array} { l l l l } { \lambda } & { } & { } & { } \\
 { 0 } & { } & { * } & { } \\
 { \vdots } & { } & { } & { } \\
 { 0 } & { } & { } & { } \end{array} \right) } ;
$$

If V is a finite-dimensional complex vector space, then we already know enough to show that there is a basis of V with respect to which the matrix of T has $0 ^ { \circ } \mathrm { s }$ everywhere in the first column, except possibly the first entry. In other words, there is a basis of V with respect to which the matrix of T looks like

$$
{ \left( \begin{array} { l l l l } { \lambda } & { } & { } & { } \\
 { 0 } & { } & { * } & { } \\
 { \vdots } & { } & { } & { } \\
 { 0 } & { } & { } & { } \end{array} \right) } ;
$$

here \* denotes the entries in all columns other than the first column. To prove this, let λ be an eigenvalue of $T$ (one exists by 5.19) and let v be a corresponding eigenvector. Extend v to a basis of V. Then the matrix of $T$ with respect to this basis has the form above. Soon we will see that we can choose a basis of V with respect to which the matrix of T has even more $0 ^ { \circ } \mathrm { s }$

5.37 definition: diagonal of a matrix

The diagonal of a square matrix consists of the entries on the line from the upper left corner to the bottom right corner.

For example, the diagonal of the matrix

$$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right)
$$

from Example 5.36 consists of the entries 2, 5,8, which are shown in red in the matrix above.

For example, the 3-by-3 matrix above is upper triangular.

Typically we represent an upper-triangular matrix in the form

$$
\left( \begin{array} { c c c } { { \lambda _ { 1 } } } & { { } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { n } } } \end{array} \right) ;
$$

the 0 in the matrix above indicates that all entries below the diagonal in this n-by-n matrix equal 0. Upper-triangular matrices can be considered reasonably

We often use \* to denote matrix entries that we do not know or that are irrelevant to the questions being discussed.

simple—if n is large, then at least almost half the entries in an n-by-n uppertriangular matrix are 0.

---

## 第 170 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { c c c } { \lambda _ { 1 } } & { } & { * } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { \lambda _ { n } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v _ { j } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v _ { j } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { j } )
$$

The next result provides a useful connection between upper-triangular matrices and invariant subspaces.



Proof First suppose (a) holds. To prove that (b) holds, suppose $k \in \{ 1 , \ldots , n \}$ $\mathrm { I f } j \in \{ 1 , \ldots , n \}$ , then

$$
T v _ { j } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { j } )
$$

because the matrix of T with respect to $v _ { 1 } , \ldots , v _ { n }$ is upper triangular. Because span $( v _ { 1 } , \ldots , v _ { j } ) \subseteq \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) { \mathrm { ~ i f ~ } } j \leq k$ , we see that

$$
T v _ { j } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } )
$$

for each $j \in \{ 1 , \ldots , k \}$ . Thus span $( v _ { 1 } , \ldots , v _ { k } )$ is invariant under $T _ { \ast }$ completing the proof that (a) implies (b).

Now suppose (b) holds, so span $( v _ { 1 } , \ldots , v _ { k } )$ is invariant under T for each $k = 1 , \dots , n$ .

Now suppose (b) holds, so span $( v _ { 1 } , \ldots , v _ { k } )$ is invariant under T for each $k = 1 , \dots , n$ . In particular, $T v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } )$ for each $k = 1 , \dots , n$ Thus (b) implies (c).

Now suppose (c) holds, so $T v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } )$ for each $k = 1 , \dots , n$ . This means that when writing each $T v _ { k }$ as a linear combination of the basis vectors $v _ { 1 } , \ldots , v _ { n } .$ , we need to use only the vectors $v _ { 1 } , \ldots , v _ { k }$ . Hence all entries under the diagonal of M(T) are 0. Thus M(T) is an upper-triangular matrix, completing the proof that (c) implies (a)

We have shown that $( \mathbf { a } ) \implies ( \mathbf { b } ) \implies ( \mathbf { c } ) \implies ( \mathbf { a } )$ , which shows that (a), (b), and (c) are equivalent.

■

The next result tells us that if $T \in { \mathcal { L } } ( V )$ and with respect to some basis of V we have

$$
\mathcal { M } ( T ) = \left( \begin{array} { c c c } { \lambda _ { 1 } } & { } & { * } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { \lambda _ { n } } \end{array} \right) ,
$$

then T satisfies a simple equation depending on $\lambda _ { 1 } , \ldots , \lambda _ { n }$

---

## 第 171 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) = k \quad { \mathrm { a n d } } \quad \dim \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k - 1 } ) = k - 1 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { c c c } { \lambda _ { 1 } } & { } & { \ast } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { \lambda _ { n } } \end{array} \right) .
$$

Proof Let $v _ { 1 } , \ldots , v _ { n }$ denote a basis of V with respect to which T has an uppertriangular matrix with diagonal entries $\lambda _ { 1 } , \ldots , \lambda _ { n }$ Then ${ \cal T } v _ { 1 } = \lambda _ { 1 } v _ { 1 }$ , which means that $( T - \lambda _ { 1 } I ) v _ { 1 } = 0$ , which implies that $( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v _ { 1 } = 0$ for $m = 1 , \ldots , n$ (using the commutativity of each $T - \lambda _ { i } I$ with each $T - \lambda _ { k } I )$

Note that $( T - \lambda _ { 2 } I ) v _ { 2 } \in \mathfrak { s p a n } ( v _ { 1 } )$ .

Thus $( T - \lambda _ { 1 } { \dot { I } } ) ( T - \lambda _ { 2 } I ) v _ { 2 } = 0$ (by the previous paragraph), which implies that $( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v _ { 2 } = 0$ for $m = 2 , \ldots , n$ (using the commutativity of each $T - \lambda _ { j } I$ with each $T - \lambda _ { k } I )$

Note that $( T - \lambda _ { 3 } I ) v _ { 3 } \in \mathfrak { s p a n } ( v _ { 1 } , v _ { 2 } )$ .

Thus by the previous paragraph, $( T - \lambda _ { 1 } I ) ( T - \lambda _ { 2 } I ) ( T - \lambda _ { 3 } I ) v _ { 3 } = 0$ , which implies that $( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v _ { 3 } =$ 0 for $m = 3 , \ldots , n$ (using the commutativity of each $T - \lambda _ { j } I$ with each $T - \lambda _ { k } I )$

Continuing this pattern, we see that $( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { n } I ) v _ { k } = 0$ for each $k = 1 , \dots , n$ Thus $( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { n } I )$ is the 0 operator because it is 0 on each vector in a basis of V. ■

Unfortunately no method exists for exactly computing the eigenvalues of an operator from its matrix. However, if we are fortunate enough to find a basis with respect to which the matrix of the operator is upper triangular, then the problem of computing the eigenvalues becomes trivial, as the next result shows.

However, if we are fortunate enough to find a basis with respect to which the matrix of the operator is upper triangular, then the problem of computing the eigenvalues becomes trivial, as the next result shows.



Proof Suppose $v _ { 1 } , \ldots , v _ { n }$ is a basis of V with respect to which $T$ has an uppertriangular matrix

$$
\mathcal { M } ( T ) = \left( \begin{array} { c c c } { \lambda _ { 1 } } & { } & { \ast } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { \lambda _ { n } } \end{array} \right) .
$$

Because $T v _ { 1 } = \lambda _ { 1 } v _ { 1 }$ , we see that $\lambda _ { 1 }$ is an eigenvalue of $T .$

Suppose $k \in \{ 2 , \ldots , n \}$ . Then $( T - \lambda _ { k } I ) v _ { k } \in \mathrm { s p a n } ( v _ { 1 } , \ldots , v _ { k - 1 } )$ . Thus $T - \lambda _ { k } I$ maps span $( v _ { 1 } , \ldots , v _ { k } )$ into span $( v _ { 1 } , \ldots , v _ { k - 1 } )$ .

Because

$$
\dim \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) = k \quad { \mathrm { a n d } } \quad \dim \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k - 1 } ) = k - 1 ,
$$

this implies that $T - \lambda _ { k } I$ restricted to span $( v _ { 1 } , \ldots , v _ { k } )$ is not injective (by 3.22). Thus there exists $v \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } )$ such that $v \neq 0$ and $( T - \lambda _ { k } I ) v = 0$ Thus $\lambda _ { k }$ is an eigenvalue of $T .$ Hence we have shown that every entry on the diagonal of M (T) is an eigenvalue of $T .$

To prove $T$ has no other eigenvalues, let $q$ be the polynomial defined by $q ( z ) = ( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { n } )$ . Then $q ( T ) = 0 ( \mathrm { b y } 5 . 4 0 )$ . Hence $q$ is a polynomial multiple of the minimal polynomial of T (by 5.29).

Then $q ( T ) = 0 ( \mathrm { b y } 5 . 4 0 )$ . Hence $q$ is a polynomial multiple of the minimal polynomial of T (by 5.29). Thus every zero of the minimal polynomial of $T$ is a zero of $q .$ Because the zeros of the minimal polynomial of $T$ are the eigenvalues of $T$ (by 5.27), this implies that every eigenvalue of $T$ is a zero of $q .$ Hence the eigenvalues of $T$ are all contained in the list $\lambda _ { 1 } , \ldots , \lambda _ { n }$ ■

---

## 第 172 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { 0 } } & { { - 1 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 2 } } & { { 0 } } & { { 3 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 3 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( z ) = \big ( z ^ { 2 } + 1 \big ) ( z - 3 ) ( z - 3 ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c c } { { i } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { - i } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 3 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 3 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( z ) = ( z - i ) ( z + i ) ( z - 3 ) ( z - 3 ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( z ) = 9 - 6 z + 1 0 z ^ { 2 } - 6 z ^ { 3 } + z ^ { 4 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( - z _ { 2 } , z _ { 1 } , 2 z _ { 1 } + 3 z _ { 3 } , z _ { 3 } + 3 z _ { 4 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right) .
$$

5.42 example: eigenvalues via an upper-triangular matrix

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ by $T ( x , y , z ) = ( 2 x + y , 5 y + 3 z , 8 z )$ . The matrix of T with respect to the standard basis is

$$
\mathcal { M } ( T ) = \left( \begin{array} { l l l } { 2 } & { 1 } & { 0 } \\
 { 0 } & { 5 } & { 3 } \\
 { 0 } & { 0 } & { 8 } \end{array} \right) .
$$

Now 5.41 implies that the eigenvalues of T are 2, 5, and 8.

The next example illustrates 5.44: an operator has an upper-triangular matrix with respect to some basis if and only if the minimal polynomial of the operator is the product of polynomials of degree 1.

| 5.43 example: whether T has an upper-triangular matrix can depend on F

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = ( - z _ { 2 } , z _ { 1 } , 2 z _ { 1 } + 3 z _ { 3 } , z _ { 3 } + 3 z _ { 4 } ) .

$$

Thus with respect to the standard basis of $\mathbf { F } ^ { 4 }$ , the matrix of $T$ is

$$
\left( \begin{array} { c c c c } { { 0 } } & { { - 1 } } & { { 0 } } & { { 0 } } \\
 { { 1 } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 2 } } & { { 0 } } & { { 3 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } & { { 3 } } \end{array} \right) .
$$

You can ask a computer to verify that the minimal polynomial of T is the polynomial $p$ defined by

$$
p ( z ) = 9 - 6 z + 1 0 z ^ { 2 } - 6 z ^ { 3 } + z ^ { 4 } .
$$

First consider the case $\mathbf { F } = \mathbf { R }$ . Then the polynomial p factors as

$$
p ( z ) = \big ( z ^ { 2 } + 1 \big ) ( z - 3 ) ( z - 3 ) ,
$$

with no further factorization of $z ^ { 2 } + 1$ as the product of two polynomials of degree 1 with real coefficients. Thus 5.44 states that there does not exist a basis of $\mathbb { R } ^ { 4 }$ with respect to which $T$ has an upper-triangular matrix.

Now consider the case ${ \bf F } = { \bf C }$ .

Now consider the case ${ \bf F } = { \bf C }$ . Then the polynomial $p$ factors as

$$
p ( z ) = ( z - i ) ( z + i ) ( z - 3 ) ( z - 3 ) ,
$$

where all factors above have the form $z - \lambda _ { k }$ . Thus 5.44 states that there is a basis of $\mathbf { C } ^ { 4 }$ with respect to which T has an upper-triangular matrix. Indeed, you can verify that with respect to the basis $( 4 - 3 i , - 3 - 4 i , - 3 + i , 1 ) , ( 4 + 3 i , - 3 + 4 i , - 3 - i , 1 )$ $( 0 , 0 , 0 , 1 ) , ( 0 , 0 , 1 , 0 )$ of $\mathbf { C } ^ { 4 }$ , the operator T has the upper-triangular matrix

$$
\left( \begin{array} { c c c c } { { i } } & { { 0 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { - i } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 3 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } & { { 3 } } \end{array} \right) .
$$

---

## 第 173 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v _ { k } \in \operatorname { s p a n } ( u _ { 1 } , \ldots , u _ { M } , v _ { 1 } , \ldots , v _ { k } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v _ { k } = ( T - \lambda _ { m } I ) v _ { k } + \lambda _ { m } v _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = { \mathrm { r a n g e } } ( T - \lambda _ { m } I ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T u _ { k } = ( T | _ { U } ) ( u _ { k } ) \in \mathrm { s p a n } ( u _ { 1 } , \ldots , u _ { k } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler Proof First suppose T has an upper-triangular matrix with respect to some basis of V. Let $\alpha _ { 1 } , \ldots , \alpha _ { n }$ denote the diagonal entries of that matrix. Define a polynomial $q \in \mathcal { P } ( \mathbf { F } )$ by
Structured table: <table><tr><td>5.44 necessary and sufficient condition to have an upper-triangular matrix</td>
</tr>
<tr><td>Suppose V is finite-dimensional and  $T \in { \mathcal { L } } ( V )$  Then  $T$  has an upper- triangular matrix with respect to some basis of V if and only if the minimal polynomial of T equals  $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$  for some  $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F } .$ </td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( z ) = ( z - \alpha _ { 1 } ) \cdots ( z - \alpha _ { n } ) .
$$

[图像描述] part01_81b84804f5900d85a5f59ab9832ad6229aaed92f2972edf237ec96c718ea5042.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 5.44 necessary and sufficient condition to have an upper-triangular matrix，正文为：设 V 有限维、T ∈ L(V)，则 T 关于 V 的某个基有上三角矩阵，当且仅当其极小多项式等于 (z−λ₁)⋯(z−λₘ)，其中 λ₁,…,λₘ ∈ F。

<table><tr><td>5.44 necessary and sufficient condition to have an upper-triangular matrix</td>
</tr>
<tr><td>Suppose V is finite-dimensional and  $T \in { \mathcal { L } } ( V )$  Then  $T$  has an upper- triangular matrix with respect to some basis of V if and only if the minimal polynomial of T equals  $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$  for some  $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F } .$ </td>
</tr>
</table>

Proof First suppose T has an upper-triangular matrix with respect to some basis of V. Let $\alpha _ { 1 } , \ldots , \alpha _ { n }$ denote the diagonal entries of that matrix. Define a polynomial $q \in \mathcal { P } ( \mathbf { F } )$ by

$$
q ( z ) = ( z - \alpha _ { 1 } ) \cdots ( z - \alpha _ { n } ) .
$$

Then $q ( T ) = 0$ , by 5.40. Hence $q$ is a polynomial multiple of the minimal polynomial of T, by 5.29.

$$

Then $q ( T ) = 0$ , by 5.40. Hence $q$ is a polynomial multiple of the minimal polynomial of T, by 5.29. Thus the minimal polynomial of $T$ equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ with $\{ \lambda _ { 1 } , \ldots , \lambda _ { m } \} \subseteq \{ \alpha _ { 1 } , \ldots , \alpha _ { n } \}$

To prove the implication in the other direction, now suppose the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ . We will use induction on m. To get started, if $m = 1$ then $z - \lambda _ { 1 }$ is the minimal polynomial of T, which implies that $T = \lambda _ { 1 } I$ , which implies that the matrix of $T$ (with respect to any basis of V) is upper triangular.

Now suppose $m > 1$ and the desired result holds for all smaller positive integers. Let

$$
U = { \mathrm { r a n g e } } ( T - \lambda _ { m } I ) .

Now suppose $m > 1$ and the desired result holds for all smaller positive integers. Let

$$
U = { \mathrm { r a n g e } } ( T - \lambda _ { m } I ) .
$$

Then U is invariant under T [this is a special case of 5.18 with $p ( z ) = z - \lambda _ { m } ]$ Thus $T | _ { U }$ is an operator on U.

If $u \in U$ , then $u = ( T - \lambda _ { m } I )$ v for some $v \in V$ and

$$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v = 0 .
$$

Hence $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m - 1 } )$ is a polynomial multiple of the minimal polynomial of $T | _ { U }$ , by 5.29. Thus the minimal polynomial of $T | _ { U }$ is the product of at most $m - 1$ terms of the form $z - \lambda _ { k }$

By our induction hypothesis, there is a basis $u _ { 1 } , \ldots , u _ { M }$ of U with respect to which $T | _ { U }$ has an upper-triangular matrix.

Thus for each $k \in \{ 1 , \ldots , M \}$ , we have (using 5.39)

5.45

$$
T u _ { k } = ( T | _ { U } ) ( u _ { k } ) \in \mathrm { s p a n } ( u _ { 1 } , \ldots , u _ { k } ) .
$$

Extend $u _ { 1 } , \ldots , u _ { M }$ to a basis $u _ { 1 } , \ldots , u _ { M } , v _ { 1 } , \ldots , v _ { N }$ of V. If $k \in \{ 1 , \ldots , N \}$ , then

$$
T v _ { k } = ( T - \lambda _ { m } I ) v _ { k } + \lambda _ { m } v _ { k } .
$$

The definition of U shows that $( T - \lambda _ { m } I ) v _ { k } \in U = \operatorname { s p a n } ( u _ { 1 } , \dots , u _ { M } )$ . Thus the equation above shows that

5.46

$$
T v _ { k } \in \operatorname { s p a n } ( u _ { 1 } , \ldots , u _ { M } , v _ { 1 } , \ldots , v _ { k } ) .

$$

From 5.45 and 5.46, we conclude (using 5.39) that T has an upper-triangular matrix with respect to the basis $u _ { 1 } , \ldots , u _ { M } , v _ { 1 } , \ldots , v _ { N }$ of V, as desired. ■

---

## 第 174 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
S T = T S ,
$$

The set of numbers $\{ \lambda _ { 1 } , \ldots , \lambda _ { m } \}$ from the previous result equals the set of eigenvalues of T (because the set of zeros of the minimal polynomial of T equals the set of eigenvalues of T, by 5.27), although the list $\lambda _ { 1 } , \ldots , \lambda _ { m }$ in the previous result may contain repetitions.

In Chapter 8 we will improve even the wonderful result below; see 8.37 and 8.46.



Proof The desired result follows immediately from 5.44 and the second version of the fundamental theorem of algebra (see 4.13). ■

For an extension of the result above to two operators S and T such that

$$
S T = T S ,
$$

see 5.80. Also, for an extension to more than two operators, see Exercise 9(b) in Section 5E.

Also, for an extension to more than two operators, see Exercise 9(b) in Section 5E.

Caution: If an operator $T \in { \mathcal { L } } ( V )$ has an upper-triangular matrix with respect to some basis $v _ { 1 } , \ldots , v _ { n }$ of V, then the eigenvalues of T are exactly the entries on the diagonal of ${ \mathcal { M } } ( T )$ , as shown by 5.41, and furthermore $v _ { 1 }$ is an eigenvector of $T .$ However, $v _ { 2 } , \ldots , v _ { n }$ need not be eigenvectors of $T .$ Indeed, a basis vector $v _ { k }$ is an eigenvector of T if and only if all entries in the $k ^ { \mathrm { t h } }$ column of the matrix of $T$ are 0, except possibly the $k ^ { \mathrm { t h } }$ entry.

You may recall from a previous course that every matrix of numbers can be changed to a matrix in what is called row echelon form. If one begins with a square matrix, the matrix in row echelon form will be an upper-triangular matrix. Do not confuse this upper-triangular matrix with the upper-triangular matrix of an operator with respect to some basis whose existence is proclaimed by 5.47 (if $\mathbf { F } = \mathbf { C } )$ —there is no connection between these upper-triangular matrices.

The row echelon form of the matrix of an operator does not give us a list of the eigenvalues of the operator.

The row echelon form of the matrix of an operator does not give us a list of the eigenvalues of the operator. In contrast, an upper-triangular matrix with respect to some basis gives us a list of all the eigenvalues of the operator. However, there is no method for computing exactly such an uppertriangular matrix, even though 5.47 guarantees its existence if $\mathbf { F } = \mathbf { C } .$

Exercises 5C

1 Prove or give a counterexample: If $T \in { \mathcal { L } } ( V )$ and $T ^ { 2 }$ has an upper-triangular matrix with respect to some basis of V, then T has an upper-triangular matrix with respect to some basis of V.

---

## 第 175 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { 1 } { \lambda _ { 1 } } } , \ldots , { \frac { 1 } { \lambda _ { n } } }
$$

2 Suppose A and B are upper-triangular matrices of the same size, with $\alpha _ { 1 } , \ldots , \alpha _ { n }$ on the diagonal of A and $\beta _ { 1 } , \ldots , \beta _ { n }$ on the diagonal of B.

(a) Show that $A + B$ is an upper-triangular matrix with $\alpha _ { 1 } + \beta _ { 1 } , \ldots , \alpha _ { n } + \beta _ { n }$ on the diagonal.

(b) Show that AB is an upper-triangular matrix with $\alpha _ { 1 } \beta _ { 1 } , \ldots , \alpha _ { n } \beta _ { n }$ on the diagonal.

The results in this exercise are used in the proof of 5.81.

Suppose $T \in { \mathcal { L } } ( V )$ is invertible and $v _ { 1 } , \ldots , v _ { n }$ is a basis of V with respect to which the matrix of T is upper triangular, with $\lambda _ { 1 } , \ldots , \lambda _ { n }$ on the diagonal. Show that the matrix of $T ^ { - 1 }$ is also upper triangular with respect to the basis $v _ { 1 } , \ldots , v _ { n }$ , with

$$
{ \frac { 1 } { \lambda _ { 1 } } } , \ldots , { \frac { 1 } { \lambda _ { n } } }
$$

on the diagonal.

4 Give an example of an operator whose matrix with respect to some basis contains only 0's on the diagonal, but the operator is invertible.

4 Give an example of an operator whose matrix with respect to some basis contains only 0's on the diagonal, but the operator is invertible.

This exercise and the exercise below show that 5.41 fails without the hypothesis that an upper-triangular matrix is under consideration.

Give an example of an operator whose matrix with respect to some basis contains only nonzero numbers on the diagonal, but the operator is not invertible.

6 Suppose $\textbf { F } = \mathbf { C } , V$ is finite-dimensional, and $T \in { \mathcal { L } } ( V )$ . Prove that it $k \in \{ 1 , \dots , \dim V \}$ , then V has a k-dimensional subspace invariant under T.

7 Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and $v \in V .$

(a) Prove that there exists a unique monic polynomial $p _ { v }$ of smallest degree such that $p _ { v } ( T ) v = 0$

(b) Prove that the minimal polynomial of T is a polynomial multiple of $p _ { v }$

Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ , and there exists a nonzero vector $v \in V$ such that $T ^ { 2 } v + 2 T v = - 2 v$

(a) Prove that if $\mathbf { F } = \mathbf { R }$ , then there does not exist a basis of V with respect to which T has an upper-triangular matrix.

(b) Prove that if ${ \textbf { F } } = { \textbf { C } }$ and A is an upper-triangular matrix that equals the matrix of T with respect to some basis of V, then $- 1 + i \mathrm { o r } - 1 - i$ appears on the diagonal of A.

Suppose B is a square matrix with complex entries. Prove that there exists an invertible square matrix A with complex entries such that $A ^ { - 1 } B A$ is an upper-triangular matrix.

3

5

8

9

---

## 第 176 页

Suppose $T \in { \mathcal { L } } ( V )$ and $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. Show that the following are equivalent.

(a) The matrix of T with respect to $v _ { 1 } , \ldots , v _ { n }$ is lower triangular.

(b) span $( v _ { k } , \ldots , v _ { n } )$ is invariant under T for each $k = 1 , \dots , n$

(c) $T v _ { k } \in \operatorname { s p a n } ( v _ { k } , \ldots , v _ { n } )$ for each $k = 1 , \dots , n$

A square matrix is called lower triangular if all entries above the diagonal are 0.

Suppose ${ \bf F } = { \bf C }$ and V is finite-dimensional. Prove that if $T \in { \mathcal { L } } ( V )$ , then there exists a basis of V with respect to which T has a lower-triangular matrix.

12 Suppose V is finite-dimensional, $T \in { \mathcal { L } } ( V )$ has an upper-triangular matrix with respect to some basis of V, and U is a subspace of V that is invariant under T.

(a) Prove that $T | _ { U }$ has an upper-triangular matrix with respect to some basis of U.

(b) Prove that the quotient operator $T / U$ has an upper-triangular matrix with respect to some basis of $V / U$

The quotient operator T/U was defined in Exercise 38 in Section 5A.

(b) Prove that the quotient operator $T / U$ has an upper-triangular matrix with respect to some basis of $V / U$

The quotient operator T/U was defined in Exercise 38 in Section 5A.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Suppose there exists a subspace U of V that is invariant under T such that $T | _ { U }$ has an uppertriangular matrix with respect to some basis of U and also $T / U$ has an upper-triangular matrix with respect to some basis of $V / U$ Prove that T has an upper-triangular matrix with respect to some basis of V.

14 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that T has an uppertriangular matrix with respect to some basis of V if and only if the dual operator $T ^ { \prime }$ has an upper-triangular matrix with respect to some basis of the dual space V'.

11

10

13

---

## 第 177 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x , y ) = ( 4 1 x + 7 y , - 2 0 x + 7 4 y ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 4 1 } } & { { 7 } } \\
 { { - 2 0 } } & { { 7 4 } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c } { { 6 9 } } & { { 0 } } \\
 { { 0 } } & { { 4 6 } } \end{array} \right)
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { l l l } { 8 } & { 0 } & { 0 } \\
 { 0 } & { 5 } & { 0 } \\
 { 0 } & { 0 } & { 5 } \end{array} \right)
$$

5D Diagonalizable Operators

Diagonal Matrices

5.48 definition: diagonal matrix

A diagonal matrix is a square matrix that is 0 everywhere except possibly on the diagonal.

5.49 example: diagonal matrix

$$
\left( \begin{array} { l l l } { 8 } & { 0 } & { 0 } \\
 { 0 } & { 5 } & { 0 } \\
 { 0 } & { 0 } & { 5 } \end{array} \right)
$$

is a diagonal matrix.

If an operator has a diagonal matrix with respect to some basis, then the entries on the diagonal are precisely the eigenvalues of the operator; this follows from 5.41 (or find an easier direct proof for diagonal matrices).

Every diagonal matrix is upper triangular. Diagonal matrices typically have many more 0’s than most uppertriangular matrices of the same size.

5.50 definition: diagonalizable

An operator on V is called diagonalizable if the operator has a diagonal matrix with respect to some basis of V.

5.51 example: diagonalization may require a different basis

Define $T \in \mathcal { L } ( \mathbf { R } ^ { 2 } )$ by

$$
T ( x , y ) = ( 4 1 x + 7 y , - 2 0 x + 7 4 y ) .

$$

The matrix of T with respect to the standard basis of $\mathbf { R } ^ { 2 }$ is

$$
\left( \begin{array} { c c } { { 4 1 } } & { { 7 } } \\
 { { - 2 0 } } & { { 7 4 } } \end{array} \right) ,
$$

which is not a diagonal matrix. However, T is diagonalizable. Specifically, the matrix of T with respect to the basis (1, 4), (7,5) is

$$
\left( \begin{array} { c c } { { 6 9 } } & { { 0 } } \\
 { { 0 } } & { { 4 6 } } \end{array} \right)
$$

because $T ( 1 , 4 ) = ( 6 9 , 2 7 6 ) = 6 9 ( 1 , 4 )$ and $T ( 7 , 5 ) = ( 3 2 2 , 2 3 0 ) = 4 6 ( 7 , 5 )$

---

## 第 178 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
E ( 8 , T ) = \mathrm { s p a n } ( v _ { 1 } ) , \quad E ( 5 , T ) = \mathrm { s p a n } ( v _ { 2 } , v _ { 3 } ) .
$$

For $\lambda \in \mathbf { F } ,$ we will find it convenient to have a name and a notation for the set of vectors that an operator T maps to λ times the vector.



For $T \in { \mathcal { L } } ( V )$ and $\lambda \in \mathbf { F } ,$ the set $E ( \lambda , T )$ is a subspace of V because the null space of each linear map on V is a subspace of V. The definitions imply that λ is an eigenvalue of T if and only if $E ( \lambda , T ) \neq \{ 0 \}$

Suppose the matrix of an operator $T \in { \mathcal { L } } ( V )$ with respect to a basis $v _ { 1 } , v _ { 2 } , v _ { 3 }$ of V is the matrix in Example 5.49. Then

$$
E ( 8 , T ) = \mathrm { s p a n } ( v _ { 1 } ) , \quad E ( 5 , T ) = \mathrm { s p a n } ( v _ { 2 } , v _ { 3 } ) .
$$

If λ is an eigenvalue of an operator $T \in { \mathcal { L } } ( V )$ , then T restricted to $E ( \lambda , T )$ is just the operator of multiplication by λ.

---

## 第 179 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } + \cdots + u _ { m } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim V = \dim E ( \lambda _ { 1 } , T ) + \cdots + \dim E ( \lambda _ { m } , T ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = E ( \lambda _ { 1 } , T ) + \cdots + E ( \lambda _ { m } , T ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { \lambda _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { n } } } \end{array} \right)
$$

Conditions for Diagonalizability

The following characterizations of diagonalizable operators will be useful.

5.55 conditions equivalent to diagonalizability

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct eigenvalues of T. Then the following are equivalent.

(a) T is diagonalizable.

(b) V has a basis consisting of eigenvectors of $T .$

(c) $V = E ( \lambda _ { 1 } , T ) \oplus \cdots \oplus E ( \lambda _ { m } , T )$

(d) dim $V = \dim E ( \lambda _ { 1 } , T ) + \cdots + \dim E ( \lambda _ { m } , T ) .$

Proof An operator $T \in { \mathcal { L } } ( V )$ has a diagonal matrix

$$
\left( \begin{array} { c c c } { { \lambda _ { 1 } } } & { { } } & { { 0 } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { \lambda _ { n } } } \end{array} \right)
$$

with respect to a basis $v _ { 1 } , \ldots , v _ { n }$ of V if and only if $T { \boldsymbol { v } } _ { k } = \lambda _ { k } { \boldsymbol { v } } _ { k }$ for each k. Thus (a) and (b) are equivalent.

Suppose (b) holds; thus V has a basis consisting of eigenvectors of T. Hence every vector in V is a linear combination of eigenvectors of T, which implies that

$$
V = E ( \lambda _ { 1 } , T ) + \cdots + E ( \lambda _ { m } , T ) .
$$

Now 5.54 shows that (c) holds, proving that (b) implies (c).

That (c) implies (d) follows immediately from 3.94.

Finally, suppose (d) holds; thus

5.56

$$
\dim V = \dim E ( \lambda _ { 1 } , T ) + \cdots + \dim E ( \lambda _ { m } , T ) .
$$

Choose a basis of each $E ( \lambda _ { k } , T )$ ; put all these bases together to form a list $v _ { 1 } , \ldots , v _ { n }$ of eigenvectors of $T$ , where n = dim V (by 5.56). To show that this list is linearly independent, suppose

$$
a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } = 0 ,
$$

where $a _ { 1 } , \ldots , a _ { n } \in \mathbf { F }$ . For each $k = 1 , \ldots , m$ , let $\boldsymbol { u } _ { k }$ denote the sum of all the terms $a _ { j } v _ { j }$ such that $v _ { j } \in E ( \lambda _ { k } , T )$ .

Thus each $\boldsymbol { u } _ { k }$ is in $E ( \lambda _ { k } , T )$ , and

$$
u _ { 1 } + \cdots + u _ { m } = 0 .
$$

Because eigenvectors corresponding to distinct eigenvalues are linearly independent (see 5.11), this implies that each $\boldsymbol { u } _ { k }$ equals 0. Because each $\boldsymbol { u } _ { k }$ is a sum of terms $a _ { j } v _ { j }$ , where the $v _ { j } ^ { \mathrm { ~ ~ } } \mathrm { { s } }$ were chosen to be a basis of $E ( \lambda _ { k } , T )$ , this implies that all $\boldsymbol { a } _ { j } ^ { \ , } { \bf s }$ equal 0. Thus $v _ { 1 } , \ldots , v _ { n }$ is linearly independent and hence is a basis of V (by 2.38). Thus (d) implies (b), completing the proof. ■

For additional conditions equivalent to diagonalizability, see 5.62, Exercises 5 and 15 in this section, Exercise 24 in Section 7B, and Exercise 15 in Section 8A.

---

## 第 180 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { c c c } { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
E ( 0 , T ) = \big \{ ( a , 0 , 0 ) \in \mathbf { F } ^ { 3 } : a \in \mathbf { F } \big \} .
$$

As we know, every operator on a nonzero finite-dimensional complex vector space has an eigenvalue. However, not every operator on a nonzero finitedimensional complex vector space has enough eigenvectors to be diagonalizable, as shown by the next example.

| 5.57 example: an operator that is not diagonalizable

Define an operator $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ by $T ( a , b , c ) = ( b , c , 0 )$ . The matrix of $T$ with respect to the standard basis of $\mathbf { F } ^ { 3 }$ is

$$
\left( \begin{array} { c c c } { { 0 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 1 } } \\
 { { 0 } } & { { 0 } } & { { 0 } } \end{array} \right) ,
$$

which is an upper-triangular matrix but is not a diagonal matrix.

As you should verify, 0 is the only eigenvalue of T and furthermore

$$
E ( 0 , T ) = \big \{ ( a , 0 , 0 ) \in \mathbf { F } ^ { 3 } : a \in \mathbf { F } \big \} .
$$

Hence conditions (b), (c), and (d) of 5.55 fail (of course, because these conditions are equivalent, it is sufficient to check that only one of them fails). Thus condition (a) of 5.55 also fails.

Thus condition (a) of 5.55 also fails. Hence T is not diagonalizable, regardless of whether $\mathbf { F } = \mathbf { R }$ or $\mathbf { F } = \mathbf { C } .$

The next result shows that if an operator has as many distinct eigenvalues as the dimension of its domain, then the operator is diagonalizable.

Proof Suppose T has distinct eigenvalues $\lambda _ { 1 } , \dots , \lambda _ { \dim V }$ . For each $k ,$ let $v _ { k } \in V$ be an eigenvector corresponding to the eigenvalue $\lambda _ { k }$ . Because eigenvectors corresponding to distinct eigenvalues are linearly independent (see 5.11), $v _ { 1 } , \ldots , v _ { \dim V }$ is linearly independent

A linearly independent list of dim V vectors in V is a basis of $V$ (see 2.38); thus $v _ { 1 } , \ldots , v _ { \dim V }$ is a basis of V. With respect to this basis consisting of eigenvectors, $T$ has a diagonal matrix. ■

In later chapters we will find additional conditions that imply that certain operators are diagonalizable. For example, see the real spectral theorem (7.29) and the complex spectral theorem (7.31).

The result above gives a sufficient condition for an operator to be diagonalizable. However, this condition is not necessary. For example, the operator T on $\mathbf { F } ^ { 3 }$ defined by $T ( x , y , z ) = ( 6 x , 6 y , 7 z )$ has only two eigenvalues (6 and $7 )$ and dim $\mathbf { F } ^ { 3 } = 3$ , but T is diagonalizable (by the standard basis of $\mathbf { F } ^ { 3 } )$

---

## 第 181 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { T ^ { 1 0 0 } ( 0 , 0 , 1 ) = \frac { 1 } { 6 } \Big ( T ^ { 1 0 0 } ( 1 , 0 , 0 ) \Big ) - \frac { 1 } { 3 } \Big ( T ^ { 1 0 0 } ( 1 , 3 , 0 ) \Big ) + \frac { 1 } { 6 } \Big ( T ^ { 1 0 0 } ( 1 , 6 , 6 ) \Big ) } \\ & { \qquad = \frac { 1 } { 6 } \Big ( 2 ^ { 1 0 0 } ( 1 , 0 , 0 ) - 2 \cdot 5 ^ { 1 0 0 } ( 1 , 3 , 0 ) + 8 ^ { 1 0 0 } ( 1 , 6 , 6 ) \Big ) } \\ & { \qquad = \frac { 1 } { 6 } \Big ( 2 ^ { 1 0 0 } - 2 \cdot 5 ^ { 1 0 0 } + 8 ^ { 1 0 0 } , 6 \cdot 8 ^

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { ( 0 , 0 , 1 ) = \frac { 1 } { 6 } ( 1 , 0 , 0 ) - \frac { 1 } { 3 } ( 1 , 3 , 0 ) + \frac { 1 } { 6 } ( 1 , 6 , 6 ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { l l l } { { 2 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 5 } } & { { 3 } } \\
 { { 0 } } & { { 0 } } & { { 8 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \begin{array} { l l l } { { 2 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 5 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 8 } } \end{array} \right) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x , y , z ) = \lambda ( x , y , z )
$$

The next example illustrates the importance of diagonalization, which can be used to compute high powers of an operator, taking advantage of the equation $T ^ { k } v = \lambda ^ { k } v$ if v is an eigenvector of T with eigenvalue λ.

For a spectacular application of these techniques, see Exercise 21, which shows how to use diagonalization to find an exact formula for the $n ^ { t h }$ term of the Fibonacci sequence.

1 5.59 example: using diagonalization to compute $T ^ { 1 0 0 }$

Define $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ by $T ( x , y , z ) = ( 2 x + y , 5 y + 3 z , 8 z )$ . With respect to the standard basis, the matrix of T is

$$
\left( \begin{array} { l l l } { { 2 } } & { { 1 } } & { { 0 } } \\
 { { 0 } } & { { 5 } } & { { 3 } } \\
 { { 0 } } & { { 0 } } & { { 8 } } \end{array} \right) .
$$

The matrix above is an upper-triangular matrix but it is not a diagonal matrix. By 5.41, the eigenvalues of $T$ are 2, 5, and 8.

$$

The matrix above is an upper-triangular matrix but it is not a diagonal matrix. By 5.41, the eigenvalues of $T$ are 2, 5, and 8. Because $T$ is an operator on a vector space of dimension three and $T$ has three distinct eigenvalues, 5.58 assures us that there exists a basis of $\mathbf { F } ^ { 3 }$ with respect to which $T$ has a diagonal matrix

To find this basis, we only have to find an eigenvector for each eigenvalue. In other words, we have to find a nonzero solution to the equation

$$
T ( x , y , z ) = \lambda ( x , y , z )
$$

for $\lambda = 2$ , then for $\lambda = 5$ , and then for $\lambda = 8$ .

Solving these simple equations shows that for $\lambda = 2$ we have an eigenvector $( 1 , 0 , 0 )$ , for $\lambda = 5$ we have an eigenvector (1, 3, 0), and for $\lambda = 8$ we have an eigenvector $( 1 , 6 , 6 )$

Thus $( 1 , 0 , 0 ) , ( 1 , 3 , 0 ) , ( 1 , 6 , 6 )$ is a basis of $\mathbf { F } ^ { 3 }$ consisting of eigenvectors of $T$ and with respect to this basis the matrix of T is the diagonal matrix

$$
\left( \begin{array} { l l l } { { 2 } } & { { 0 } } & { { 0 } } \\
 { { 0 } } & { { 5 } } & { { 0 } } \\
 { { 0 } } & { { 0 } } & { { 8 } } \end{array} \right) .
$$

To compute $T ^ { 1 0 0 } ( 0 , 0 , 1 )$ , for example, write (0, 0, 1) as a linear combination of our basis of eigenvectors:

$$
\begin{array} { r } { ( 0 , 0 , 1 ) = \frac { 1 } { 6 } ( 1 , 0 , 0 ) - \frac { 1 } { 3 } ( 1 , 3 , 0 ) + \frac { 1 } { 6 } ( 1 , 6 , 6 ) . }

\end{array}
$$

Now apply $T ^ { 1 0 0 }$ to both sides of the equation above, getting

$$
\begin{array} { r l } & { T ^ { 1 0 0 } ( 0 , 0 , 1 ) = \frac { 1 } { 6 } \Big ( T ^ { 1 0 0 } ( 1 , 0 , 0 ) \Big ) - \frac { 1 } { 3 } \Big ( T ^ { 1 0 0 } ( 1 , 3 , 0 ) \Big ) + \frac { 1 } { 6 } \Big ( T ^ { 1 0 0 } ( 1 , 6 , 6 ) \Big ) } \\
 & { \qquad = \frac { 1 } { 6 } \Big ( 2 ^ { 1 0 0 } ( 1 , 0 , 0 ) - 2 \cdot 5 ^ { 1 0 0 } ( 1 , 3 , 0 ) + 8 ^ { 1 0 0 } ( 1 , 6 , 6 ) \Big ) } \\
 & { \qquad = \frac { 1 } { 6 } \Big ( 2 ^ { 1 0 0 } - 2 \cdot 5 ^ { 1 0 0 } + 8 ^ { 1 0 0 } , 6 \cdot 8 ^ { 1 0 0 } - 6 \cdot 5 ^ { 1 0 0 } , 6 \cdot 8 ^ { 1 0 0 } \Big ) . } \end{array}
$$

---

## 第 182 页

We saw earlier that an operator $T$ on a finite-dimensional vector space $V$ has an upper-triangular matrix with respect to some basis of V if and only if the minimal polynomial of $T$ equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ (see 5.44). As we previously noted (see 5.47), this condition is always satisfied if ${ \bf F } = { \bf C }$

Our next result 5.62 states that an operator $T \in { \mathcal { L } } ( V )$ has a diagonal matrix with respect to some basis of V if and only if the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some distinct $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ Before formally stating this result, we give two examples of using it.

---

## 第 183 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v _ { j } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { 0 = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u } } \\
 { { { } } } \\
 { { = ( \lambda _ { m } - \lambda _ { 1 } ) \cdots ( \lambda _ { m } - \lambda _ { m - 1 } ) u . } } \end{array}
$$

5.62 necessary and sufficient condition for diagonalizability

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Then $T$ is diagonalizable if and only if the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some list of distinct numbers $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$

Proof First suppose $T$ is diagonalizable. Thus there is a basis $v _ { 1 } , \ldots , v _ { n }$ of V consisting of eigenvectors of T. Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ be the distinct eigenvalues of $T .$ Then for each $v _ { j }$ , there exists $\lambda _ { k }$ with $( T - \lambda _ { k } I ) v _ { j } = 0$ Thus

$$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v _ { j } = 0 ,
$$

which implies that the minimal polynomial of $T$ equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$

To prove the implication in the other direction, now suppose the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some list of distinct numbers $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ .

Thus

$$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) = 0 .
$$

We will prove that T is diagonalizable by induction on $m .$ To get started, suppose $m = 1$ . Then $T - \lambda _ { 1 } I = 0$ , which means that $T$ is a scalar multiple of the identity operator, which implies that T is diagonalizable.

Now suppose that $m > 1$ and the desired result holds for all smaller values of m. The subspace range $( T - \lambda _ { m } I )$ is invariant under $T$ [this is a special case of 5.18 with $p ( z ) = z - \lambda _ { m } ]$ . Thus T restricted to range $( T - \lambda _ { m } I )$ is an operator on range $( T - \lambda _ { m } I )$

If $u \in \mathrm { r a n g e } ( T - \lambda _ { m } I )$ , then $\boldsymbol { u } = ( T - \lambda _ { m } \boldsymbol { I } ) \boldsymbol { v }$ for some $v \in V ,$ and 5.63 implies

$$
( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m } I ) v = 0 .

$$

Hence $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m - 1 } )$ is a polynomial multiple of the minimal polynomial of $T$ restricted to range $( T - \lambda _ { m } I )$ [by 5.29]. Thus by our induction hypothesis, there is a basis of range $( T - \lambda _ { m } I )$ consisting of eigenvectors of $T .$

Suppose that $u \in { \mathrm { r a n g e } } ( T - \lambda _ { m } I )$ ∩null $( T - \lambda _ { m } I )$ . Then $T u = \lambda _ { m } u$ . Now 5.64 implies that

$$
\begin{array} { c } { { 0 = ( T - \lambda _ { 1 } I ) \cdots ( T - \lambda _ { m - 1 } I ) u } } \\
 { { { } } } \\
 { { = ( \lambda _ { m } - \lambda _ { 1 } ) \cdots ( \lambda _ { m } - \lambda _ { m - 1 } ) u . } } \end{array}
$$

Because $\lambda _ { 1 } , \ldots , \lambda _ { m }$ are distinct, the equation above implies that $u = 0$ .

} \end{array}
$$

Because $\lambda _ { 1 } , \ldots , \lambda _ { m }$ are distinct, the equation above implies that $u = 0$ . Hence range $( T - \lambda _ { m } I )$ ∩ null $( T - \lambda _ { m } I ) = \{ 0 \}$

Thus range $( T - \lambda _ { m } I ) + \mathtt { n u l l } ( T - \lambda _ { m } I )$ is a direct sum (by 1.46) whose dimension is dim V (by 3.94 and 3.21). Hence range $( T - \lambda _ { m } I )$ ⊕ null $( T - \lambda _ { m } I ) = V .$ Every nonzero vector in null $( T - \lambda _ { m } I )$ is an eigenvector of T with eigenvalue $\lambda _ { m }$ Earlier in this proof we saw that there is a basis of range $( T - \lambda _ { m } I )$ consisting of eigenvectors of T. Adjoining to that basis a basis of null $( T - \lambda _ { m } I )$ gives a basis of V consisting of eigenvectors of T. The matrix of T with respect to this basis is a diagonal matrix, as desired. ■

---

## 第 184 页

No formula exists for the zeros of polynomials of degree 5 or greater. However, the previous result can be used to determine whether an operator on a complex vector space is diagonalizable without even finding approximations of the zeros of the minimal polynomial—see Exercise 15.

The next result will be a key tool when we prove a result about the simultaneous diagonalization of two operators; see 5.76. Note how the use of a characterization of diagonalizable operators in terms of the minimal polynomial (see 5.62) leads to a short proof of the next result.



Proof Because the operator T is diagonalizable, the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some list of distinct numbers $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F }$ (by 5.62). The minimal polynomial of T is a polynomial multiple of the minimal polynomial of $T | _ { U } \left( \mathrm { b y } 5 . 3 1 \right)$ . Hence the minimal polynomial of $T | _ { U }$ has the form required by 5.62, which shows that $T | _ { U }$ is diagonalizable. ■

Gershgorin Disk Theorem

Because there are n choices for j in the definition above, T has n Gershgorin disks. If ${ \bf F } = { \bf C }$ , then for each $j \in \{ 1 , \ldots , n \}$ , the corresponding Gershgorin disk is a closed disk in C centered at $A _ { j , j }$ , which is the $j ^ { \mathrm { t h } }$ entry on the diagonal of A. The radius of this closed disk is the sum of the absolute values of the entries in row j of A, excluding the diagonal entry. If F = R, then the Gershgorin disks are closed intervals in R.

In the special case that the square matrix A above is a diagonal matrix, each Gershgorin disk consists of a single point that is a diagonal entry of A (and each eigenvalue of T is one of those points, as required by the next result). One consequence of our next result is that if the nondiagonal entries of A are small, then each eigenvalue of T is near a diagonal entry of A.

---

## 第 185 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda c _ { j } = \sum _ { k = 1 } ^ { n } A _ { j , k } c _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
| \lambda - A _ { j , j } | = \biggl | \sum _ { { k = 1 } \atop { k \neq j } } ^ { n } A _ { j , k } { \frac { c _ { k } } { c _ { j } } } \biggr |
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle \lambda w = \sum _ { k = 1 } ^ { n } c _ { k } T v _ { k } } } \\
 { ~ = \sum _ { k = 1 } ^ { n } c _ { k } \sum _ { j = 1 } ^ { n } A _ { j , k } v _ { j } } \\
 { ~ = \displaystyle \sum _ { j = 1 } ^ { n } \biggl ( \sum _ { k = 1 } ^ { n } A _ { j , k } c _ { k } \biggr ) v _ { j } . }  \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\leq \sum _ { { k = 1 \atop k \neq j } } ^ { n } \vert A _ { j , k } \vert .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
| c _ { j } | = \operatorname* { m a x } \{ | c _ { 1 } | , \ldots , | c _ { n } | \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
w = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } .
$$

5.67 Gershgorin disk theorem

Suppose $T \in { \mathcal { L } } ( V )$ and $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. Then each eigenvalue of $T$ is contained in some Gershgorin disk of $T$ with respect to the basis $v _ { 1 } , \ldots , v _ { n } .$

Proof Suppose $\lambda \in \mathbf { F }$ is an eigenvalue of T. Let $w \in V$ be a corresponding eigenvector. There exist $c _ { 1 } , \ldots , c _ { n } \in \mathbf { F }$ such that

5.68

$$
w = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } .
$$

Let A denote the matrix of T with respect to the basis $v _ { 1 } , \ldots , v _ { n }$ .

$$

Let A denote the matrix of T with respect to the basis $v _ { 1 } , \ldots , v _ { n }$ . Applying T to both sides of the equation above gives

5.69

5.70

$$
\begin{array} { l } { { \displaystyle \lambda w = \sum _ { k = 1 } ^ { n } c _ { k } T v _ { k } } } \\
 { ~ = \sum _ { k = 1 } ^ { n } c _ { k } \sum _ { j = 1 } ^ { n } A _ { j , k } v _ { j } } \\
 { ~ = \displaystyle \sum _ { j = 1 } ^ { n } \biggl ( \sum _ { k = 1 } ^ { n } A _ { j , k } c _ { k } \biggr ) v _ { j } . }  \end{array}
$$

Let $j \in \{ 1 , \ldots , n \}$ be such that

$$
| c _ { j } | = \operatorname* { m a x } \{ | c _ { 1 } | , \ldots , | c _ { n } | \} .
$$

Using 5.68, we see that the coefficient of $v _ { j }$ on the left side of 5.69 equals $\lambda c _ { j }$ which must equal the coefficient of $v _ { j }$ on the right side of 5.70. In other words,

$$
\lambda c _ { j } = \sum _ { k = 1 } ^ { n } A _ { j , k } c _ { k } .

In other words,

$$
\lambda c _ { j } = \sum _ { k = 1 } ^ { n } A _ { j , k } c _ { k } .
$$

Subtract $A _ { j , j } c _ { j }$ from each side of the equation above and then divide both sides by $c _ { j }$ to get

$$
| \lambda - A _ { j , j } | = \biggl | \sum _ { { k = 1 } \atop { k \neq j } } ^ { n } A _ { j , k } { \frac { c _ { k } } { c _ { j } } } \biggr |
$$

$$
\leq \sum _ { { k = 1 \atop k \neq j } } ^ { n } \vert A _ { j , k } \vert .
$$

Thus λ is in the $j ^ { \mathrm { t h } }$ Gershgorin disk with respect to the basis $v _ { 1 } , \ldots , v _ { n }$

Exercise 22 gives a nice application of the Gershgorin disk theorem.

Exercise 23 states that the radius of each Gershgorin disk could be changed

The Gershgorin disk theorem is named for Semyon Aronovich Gershgorin, who published this result in 1931.

to the sum of the absolute values of corresponding column entries (instead of row entries), excluding the diagonal entry, and the theorem above would still hold.

---

## 第 186 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim E ( \lambda _ { 1 } , T ) + \cdots + \dim E ( \lambda _ { m } , T ) \leq \dim \operatorname { r a n g e } T .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = { \tt n u l l } ( T - \lambda I ) \oplus { \tt r a n g e } ( T - \lambda I )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { E ( \lambda , T ) = E \Big ( \frac { 1 } { \lambda } , T ^ { - 1 } \Big ) } \end{array}
$$

Exercises 5D

1 Suppose V is a finite-dimensional complex vector space and $T \in { \mathcal { L } } ( V )$

(a) Prove that if $T ^ { 4 } = I$ , then T is diagonalizable.

(b) Prove that if $T ^ { 4 } = T$ , then T is diagonalizable.

(c) Give an example of an operator $T \in \mathcal { L } ( \mathbf { C } ^ { 2 } )$ such that $T ^ { 4 } = T ^ { 2 }$ and T is not diagonalizable.

2 Suppose $T \in { \mathcal { L } } ( V )$ has a diagonal matrix A with respect to some basis of V. Prove that if $\lambda \in \mathbf { F }$ , then λ appears on the diagonal of A precisely dim $E ( \lambda , T )$ times.

3 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that if the operator T is diagonalizable, then V = null T ⊕ range T.

4 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that the following are equivalent.

4 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that the following are equivalent.

(a) $V = { \mathrm { n u l l } } T \oplus { \mathrm { r a n g e } } T .$

(b) $V = \mathrm { n u l l } T + \mathrm { r a n g e } T .$

(c) $\mathrm { n u l l } T \cap \mathrm { r a n g e } T = \{ 0 \} .$

5 Suppose V is a finite-dimensional complex vector space and $T \in { \mathcal { L } } ( V )$ Prove that T is diagonalizable if and only if

$$
V = { \tt n u l l } ( T - \lambda I ) \oplus { \tt r a n g e } ( T - \lambda I )
$$

for every $\lambda \in \mathbf { C }$

6 Suppose $T \in \mathcal { L } ( \mathbf { F } ^ { 5 } )$ and dim $E ( 8 , T ) = 4$ . Prove that $T - 2 I$ or $T - 6 I$ is invertible.

7 Suppose $T \in { \mathcal { L } } ( V )$ is invertible.

Prove that $T - 2 I$ or $T - 6 I$ is invertible.

7 Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Prove that

$$
\begin{array} { r } { E ( \lambda , T ) = E \Big ( \frac { 1 } { \lambda } , T ^ { - 1 } \Big ) } \end{array}
$$

for every $\lambda \in \mathbf { F }$ with $\lambda \neq 0 .$

8 Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct nonzero eigenvalues of T. Prove that

$$
\dim E ( \lambda _ { 1 } , T ) + \cdots + \dim E ( \lambda _ { m } , T ) \leq \dim \operatorname { r a n g e } T .
$$

9 Suppose R, $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ each have 2, 6, 7 as eigenvalues.

$$

9 Suppose R, $T \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ each have 2, 6, 7 as eigenvalues. Prove that there exists an invertible operator $S \in \mathcal { L } ( \mathbf { F } ^ { 3 } )$ such that $R = S ^ { - 1 } T S$

10 Find R, $T \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ such that R and T each have 2, 6, 7 as eigenvalues, R and T have no other eigenvalues, and there does not exist an invertible operator $S \in \mathcal { L } ( \mathbf { F } ^ { 4 } )$ such that $R = S ^ { - 1 } T S$

---

## 第 187 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 6 + 8 z _ { 1 } , 7 + 8 z _ { 2 } , 1 3 + 8 z _ { 3 } ) .
$$

Find $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ such that 6 and 7 are eigenvalues of T and such that T does not have a diagonal matrix with respect to any basis of $C ^ { 3 } .$

Suppose $T \in \mathcal { L } ( \mathbf { C } ^ { 3 } )$ is such that 6 and 7 are eigenvalues of T. Furthermore, suppose T does not have a diagonal matrix with respect to any basis of $C ^ { 3 } .$ Prove that there exists $( z _ { 1 } , z _ { 2 } , z _ { 3 } ) \in \mathbf { C } ^ { 3 }$ such that

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = ( 6 + 8 z _ { 1 } , 7 + 8 z _ { 2 } , 1 3 + 8 z _ { 3 } ) .
$$

Suppose A is a diagonal matrix with distinct entries on the diagonal and B is a matrix of the same size as A. Show that $A B = B A$ if and only if B is a diagonal matrix.

(a) Give an example of a finite-dimensional complex vector space and an operator T on that vector space such that $T ^ { 2 }$ is diagonalizable but $T$ is not diagonalizable.

(b) Suppose ${ \textbf { F } } = { \textbf { C } }$ , k is a positive integer, and $T \in { \mathcal { L } } ( V )$ is invertible.

(b) Suppose ${ \textbf { F } } = { \textbf { C } }$ , k is a positive integer, and $T \in { \mathcal { L } } ( V )$ is invertible. Prove that T is diagonalizable if and only if $T ^ { k }$ is diagonalizable.

Suppose V is a finite-dimensional complex vector space, $T \in { \mathcal { L } } ( V )$ , and p is the minimal polynomial of T. Prove that the following are equivalent.

(a) T is diagonalizable.

(b) There does not exist $\lambda \in \mathbf { C }$ such that p is a polynomial multiple of $( z - \lambda ) ^ { 2 } .$

(c) p and its derivative $p ^ { \prime }$ have no zeros in common.

(d) The greatest common divisor of p and $p ^ { \prime }$ is the constant polynomial 1.

The greatest common divisor of p and p' is the monic polynomial q of largest degree such that p and p' are both polynomial multiples of q. The Euclidean algorithm for polynomials (look it up) can quickly determine the greatest common divisor of two polynomials, without requiring any information about the zeros of the polynomials. Thus the equivalence of (a) and (d) above shows that we can determine whether T is diagonalizable without knowing anything about the zeros of p.

Suppose that $T \in { \mathcal { L } } ( V )$ is diagonalizable.

Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct eigenvalues of T. Prove that a subspace U of V is invariant under T if and only if there exist subspaces $U _ { 1 } , \dots , U _ { m }$ of V such that $U _ { k } \subseteq E ( \lambda _ { k } , T )$ for each k and $U = U _ { 1 } \oplus \cdots \oplus U _ { m }$

Suppose V is finite-dimensional. Prove that ${ \mathcal { L } } ( V )$ has a basis consisting of diagonalizable operators.

Suppose that $T \in { \mathcal { L } } ( V )$ is diagonalizable and U is a subspace of V that is invariant under T. Prove that the quotient operator $T / U$ is a diagonalizable operator on $V / U$

The quotient operator $T / U$ was defned in Exercise 38 in Section 5A.

15

14

16

17

13

18

12

11

---

## 第 188 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\frac { 1 + { \sqrt { 5 } } } { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
F _ { 0 } = 0 , F _ { 1 } = 1 , \mathrm { ~ a n d ~ } F _ { n } = F _ { n - 2 } + F _ { n - 1 } \mathrm { ~ f o r ~ } n \geq 2 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
| A _ { j , j } | > \sum _ { \stackrel { k = 1 } { k \neq j } } ^ { n } | A _ { j , k } |
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { 1 } { \sqrt { 5 } } } \left( { \frac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
F _ { n } = { \cfrac { 1 } { \sqrt { 5 } } } \left[ \left( { \cfrac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } - \left( { \cfrac { 1 - { \sqrt { 5 } } } { 2 } } \right) ^ { n } \right]
$$

Prove or give a counterexample: If $T \in { \mathcal { L } } ( V )$ and there exists a subspace U of V that is invariant under $T$ such that $T | _ { U }$ and $T / U$ are both diagonalizable, then T is diagonalizable.

See Exercise 13 in Section 5C for an analogous statement about uppertriangular matrices.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that $T$ is diagonalizable if and only if the dual operator $T ^ { \prime }$ is diagonalizable.

21 The Fibonacci sequence $F _ { 0 } , F _ { 1 } , F _ { 2 } , \dots$ is defined by

$$
F _ { 0 } = 0 , F _ { 1 } = 1 , \mathrm { ~ a n d ~ } F _ { n } = F _ { n - 2 } + F _ { n - 1 } \mathrm { ~ f o r ~ } n \geq 2 .
$$

Define $T \in \mathcal { L } ( \mathbf { R } ^ { 2 } )$ by $T ( x , y ) = ( y , x + y )$

(a) Show that $T ^ { n } ( 0 , 1 ) = ( F _ { n } , F _ { n + 1 } )$ for each nonnegative integer n.

(b) Find the eigenvalues of T.

(c) Find a basis of $\mathbf { R } ^ { 2 }$ consisting of eigenvectors of T.

(d) Use the solution to (c) to compute $T ^ { n } ( 0 , 1 )$ .

(d) Use the solution to (c) to compute $T ^ { n } ( 0 , 1 )$ . Conclude that

$$
F _ { n } = { \cfrac { 1 } { \sqrt { 5 } } } \left[ \left( { \cfrac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } - \left( { \cfrac { 1 - { \sqrt { 5 } } } { 2 } } \right) ^ { n } \right]
$$

for each nonnegative integer n.

(e) Use (d) to conclude that if n is a nonnegative integer, then the Fibonacci number $F _ { n }$ is the integer that is closest to

$$
{ \frac { 1 } { \sqrt { 5 } } } \left( { \frac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } .
$$

Each $F _ { n }$ is a nonnegative integer, even though the right side of the formula in (d) does not look like an integer. The number

$$
\frac { 1 + { \sqrt { 5 } } } { 2 }
$$

is called the golden ratio.

The number

$$
\frac { 1 + { \sqrt { 5 } } } { 2 }
$$

is called the golden ratio.

Suppose $T \in { \mathcal { L } } ( V )$ and A is an n-by-n matrix that is the matrix of $T$ with respect to some basis of V. Prove that if

$$
| A _ { j , j } | > \sum _ { \stackrel { k = 1 } { k \neq j } } ^ { n } | A _ { j , k } |
$$

for each $j \in \{ 1 , \ldots , n \}$ , then T is invertible.

This exercise states that if the diagonal entries of the matrix of T are large compared to the nondiagonal entries, then T is invertible.

Suppose the definition of the Gershgorin disks is changed so that the radius of the $k ^ { \mathrm { t h } }$ disk is the sum of the absolute values of the entries in column (instead of row) k of A, excluding the diagonal entry. Show that the Gershgorin disk theorem (5.67) still holds with this changed definition.

22

20

19

23

---

## 第 189 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( w , z ) = \sum _ { j + k \leq m } a _ { j , k } w ^ { j } z ^ { k } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
D _ { w } p = \frac { \partial p } { \partial w } = \sum _ { j + k \leq m } j a _ { j , k } w ^ { j - 1 } z ^ { k } \quad \mathrm { a n d } \quad D _ { z } p = \frac { \partial p } { \partial z } = \sum _ { j + k \leq m } k a _ { j , k } w ^ { j } z ^ { k - 1 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( D _ { w } D _ { z } ) p = \sum _ { j + k \leq m } j k a _ { j , k } w ^ { j - 1 } z ^ { k - 1 } = ( D _ { z } D _ { w } ) p .
$$

5E Commuting Operators

5.71 definition: commute

• Two operators S and T on the same vector space commute if $S T = T S .$

• Two square matrices A and B of the same size commute if $A B = B A$

For example, if I is the identity operator on V and $\lambda \in \mathbf { F }$ , then λI commutes with every operator on V.

As another example, if T is an operator then $T ^ { 2 }$ and $T ^ { 3 }$ commute. More generally, if $p , q \in \mathcal { P } ( \mathbf { F } )$ , then $p ( T )$ and $q ( T )$ commute [see 5.17(b)]

5.72 example: partial differentiation operators commute

Suppose m is a nonnegative integer. Let $\mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ denote the complex vector space of polynomials (with coefficients in C) in two variables and of degree at most m, with the usual operations of addition and scalar multiplication of Cvalued functions.

Thus the elements of $\mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ are functions $p$ from $C ^ { 2 }$ to C of the form

5.73

$$
p ( w , z ) = \sum _ { j + k \leq m } a _ { j , k } w ^ { j } z ^ { k } ,
$$

where the indices j and k take on all nonnegative integer values such that $j + k \le m$ each $a _ { j , k }$ is in C, and $w ^ { j } z ^ { k }$ denotes the function on $C ^ { 2 }$ defined by $( w , z ) \mapsto w ^ { j } z ^ { k } .$

Define operators $D _ { w } , D _ { z } \in \mathcal { L } ( \mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } ) )$ by

$$
D _ { w } p = \frac { \partial p } { \partial w } = \sum _ { j + k \leq m } j a _ { j , k } w ^ { j - 1 } z ^ { k } \quad \mathrm { a n d } \quad D _ { z } p = \frac { \partial p } { \partial z } = \sum _ { j + k \leq m } k a _ { j , k } w ^ { j } z ^ { k - 1 } ,
$$

where $p$ is as in 5.73.

The operators $D _ { w }$ and $D _ { z }$ are called partial differentiation operators because each of these operators differentiates with respect to one of the variables while pretending that the other variable is a constant.

The operators $D _ { w }$ and $D _ { z }$ commute because if p is as in 5.73, then

$$
( D _ { w } D _ { z } ) p = \sum _ { j + k \leq m } j k a _ { j , k } w ^ { j - 1 } z ^ { k - 1 } = ( D _ { z } D _ { w } ) p .
$$

The equation $D _ { w } D _ { z } = D _ { z } D _ { w }$ on $\mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ illustrates a more general result that the order of partial differentiation does not matter for nice functions.

Commuting matrices are unusual. For example, there are 214,358,881 ordered pairs of 2-by-2 matrices all of whose entries are integers in the interval [-5,5]. Only about 0.3% of these ordered pairs of matrices commute.

All 214,358,881 (which equals 118) ordered pairs of the 2-by-2 matrices under consideration were checked by a computer to discover that only 674,609 of these ordered pairs of matrices commute.

---

## 第 190 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
S ( T v ) = ( S T ) v = ( T S ) v = T ( S v ) = T ( \lambda v ) = \lambda T v .
$$

The next result shows that two operators commute if and only if their matrices (with respect to the same basis) commute.



Proof We have



as desired.

The next result shows that if two operators commute, then every eigenspace for one operator is invariant under the other operator. This result, which we will use several times, is one of the main reasons why a pair of commuting operators behaves better than a pair of operators that does not commute.





$$
S ( T v ) = ( S T ) v = ( T S ) v = T ( S v ) = T ( \lambda v ) = \lambda T v .
$$



Suppose we have two operators, each of which is diagonalizable. If we want to do computations involving both operators (for example, involving their sum), then we want the two operators to be diagonalizable by the same basis, which according to the next result is possible when the two operators commute.



Two diagonalizable operators on the same vector space have diagonal matrices with respect to the same basis if and only if the two operators commute.

Proof First suppose S, $T \in { \mathcal { L } } ( V )$ have diagonal matrices with respect to the same basis. The product of two diagonal matrices of the same size is the diagonal matrix obtained by multiplying the corresponding elements of the two diagonals. Thus any two diagonal matrices of the same size commute. Thus S and T commute, by 5.74.

---

## 第 191 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
E ( 0 , D _ { w } ) = { \biggl \{ } \sum _ { k = 0 } ^ { m } a _ { k } z ^ { k } : a _ { 0 } , \ldots , a _ { m } \in \mathbf { C } { \biggr \} } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = E ( \lambda _ { 1 } , S ) \oplus \cdots \oplus E ( \lambda _ { m } , S ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
E ( 0 , D _ { z } ) = \bigg \{ \sum _ { j = 0 } ^ { m } c _ { j } w ^ { j } : c _ { 0 } , \ldots , c _ { m } \in \mathbf { C } \bigg \} .
$$

To prove the implication in the other direction, now suppose that S, $T \in { \mathcal { L } } ( V )$ are diagonalizable operators that commute. Let $\lambda _ { 1 } , \ldots , \lambda _ { m }$ denote the distinct eigenvalues of S. Because S is diagonalizable, 5.55(c) shows that

$$
V = E ( \lambda _ { 1 } , S ) \oplus \cdots \oplus E ( \lambda _ { m } , S ) .
$$

For each $k = 1 , \ldots , m .$ , the subspace $E ( \lambda _ { k } , S )$ is invariant under T (by 5.75). Because T is diagonalizable, 5.65 implies that $T | _ { E ( \lambda _ { k } , S ) }$ is diagonalizable for each k. Hence for each $k = 1 , \ldots , m$ , there is a basis of $E ( \lambda _ { k } , S )$ consisting of eigenvectors of T. Putting these bases together gives a basis of V (because of 5.77), with each vector in this basis being an eigenvector of both S and T. Thus S and T both have diagonal matrices with respect to this basis, as desired. ■

See Exercise 2 for an extension of the result above to more than two operators. Suppose V is a finite-dimensional nonzero complex vector space. Then every   
operator on V has an eigenvector (see 5.19). The next result shows that if two   
operators on V commute, then there is a vector in V that is an eigenvector for both   
operators (but the two commuting operators might not have a common eigenvalue).

The next result shows that if two   
operators on V commute, then there is a vector in V that is an eigenvector for both   
operators (but the two commuting operators might not have a common eigenvalue).   
For an extension of the next result to more than two operators, see Exercise 9(a).

5.78 common eigenvector for commuting operators

Every pair of commuting operators on a finite-dimensional nonzero complex vector space has a common eigenvector.

Proof Suppose V is a finite-dimensional nonzero complex vector space and $S , T \in { \mathcal { L } } ( V )$ commute. Let λ be an eigenvalue of S (5.19 tells us that S does indeed have an eigenvalue). Thus $E ( \lambda , S ) ~ \neq ~ \{ 0 \}$ . Also, E(λ, S) is invariant under T (by 5.75). Hence $T | _ { E ( \lambda , S ) }$ has an eigenvector (again using 5.19), which is an eigenvector for both S and T, completing the proof. ■

| 5.79 example: common eigenvector for partial differentiation operators

Let $\mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ be as in Example 5.72 and let $D _ { w } , D _ { z } \in \mathcal { L } ( \mathcal { P } _ { m } ( \mathbf { C } ^ { 2 } , \mathbf { C } ) )$ be the commuting partial differentiation operators in that example. As you can verify, 0 is the only eigenvalue of each of these operators.

As you can verify, 0 is the only eigenvalue of each of these operators. Also

$$
E ( 0 , D _ { w } ) = { \biggl \{ } \sum _ { k = 0 } ^ { m } a _ { k } z ^ { k } : a _ { 0 } , \ldots , a _ { m } \in \mathbf { C } { \biggr \} } ,
$$

$$
E ( 0 , D _ { z } ) = \bigg \{ \sum _ { j = 0 } ^ { m } c _ { j } w ^ { j } : c _ { 0 } , \ldots , c _ { m } \in \mathbf { C } \bigg \} .
$$

The intersection of these two eigenspaces is the set of common eigenvectors of the two operators, along with the zero vector. Because $E ( 0 , D _ { w } ) \cap E ( 0 , D _ { z } )$ is the set of constant functions, we see that $D _ { w }$ and $D _ { z }$ indeed have a common eigenvector, as promised by 5.78.

---

## 第 192 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
 { \hat { S } } w = P ( S w ) \quad \mathrm { a n d } \quad  { \widehat { T } } w = P ( T w )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v _ { k } = a _ { k } v _ { 1 } + { \widehat S } v _ { k } \quad \mathrm { a n d } \quad T v _ { k } = b _ { k } v _ { 1 } + { \widehat T } v _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = { \mathrm { s p a n } } ( v _ { 1 } ) \oplus W ;
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( \widehat { T } \widehat { S } ) w = P \big ( ( T S ) w \big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
P ( a v _ { 1 } + w ) = w
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( { \widehat { S T } } ) w = { \widehat { S } } { \big ( } P ( T w ) { \big ) } = { \widehat { S } } ( T w - a v _ { 1 } ) = P { \big ( } S ( T w - a v _ { 1 } ) { \big ) } = P { \big ( } ( S T ) w { \big ) } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) \quad { \mathrm { a n d } } \quad T v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) .
$$

The next result extends 5.47 (the existence of a basis that gives an uppertriangular matrix) to two commuting operators.

5.80 commuting operators are simultaneously upper triangularizable

Suppose V is a finite-dimensional complex vector space and $S , T$ are commuting operators on V. Then there is a basis of V with respect to which both S and T have upper-triangular matrices.

Proof Let $n = \dim V .$ We will use induction on n. The desired result holds if $n = 1$ because all 1-by-1 matrices are upper triangular. Now suppose $n > 1$ and the desired result holds for all complex vector spaces whose dimension is $n - 1$

Let $v _ { 1 }$ be any common eigenvector of S and $T$ (using 5.78). Hence $S v _ { 1 } \in$ span $( v _ { 1 } )$ and $T v _ { 1 } \in \mathsf { s p a n } ( v _ { 1 } )$ .

Let W be a subspace of V such that

$$
V = { \mathrm { s p a n } } ( v _ { 1 } ) \oplus W ;
$$

see 2.33 for the existence of W. Define a linear map $P \colon V \to W$ by

$$
P ( a v _ { 1 } + w ) = w
$$

for each $a \in \mathbf { C }$ and each $w \in W .$ Define $\widehat { S } , \widehat { T } \in \mathcal { L } ( W )$ by

$$
 { \hat { S } } w = P ( S w ) \quad \mathrm { a n d } \quad  { \widehat { T } } w = P ( T w )
$$

for each $w \in W$ . To apply our induction hypothesis to $\hat { \boldsymbol S }$ and ${ \widehat { T } } _ { \cdot }$ we must first show that these two operators on W commute.

To apply our induction hypothesis to $\hat { \boldsymbol S }$ and ${ \widehat { T } } _ { \cdot }$ we must first show that these two operators on W commute. To do this, suppose $w \in W .$ Then there exists $a \in \mathbf { C }$ such that

$$
( { \widehat { S T } } ) w = { \widehat { S } } { \big ( } P ( T w ) { \big ) } = { \widehat { S } } ( T w - a v _ { 1 } ) = P { \big ( } S ( T w - a v _ { 1 } ) { \big ) } = P { \big ( } ( S T ) w { \big ) } ,
$$

where the last equality holds because $v _ { 1 }$ is an eigenvector of S and $P v _ { 1 } = 0$ Similarly,

$$
( \widehat { T } \widehat { S } ) w = P \big ( ( T S ) w \big ) .
$$

Because the operators S and T commute, the last two displayed equations show that $( \widehat { S } \widehat { T } ) w = \widehat { ( T S ) } w$ . Hence $\hat { \boldsymbol S }$ and $\widehat { T }$ commute.

Thus we can use our induction hypothesis to state that there exists a basis $v _ { 2 } , \ldots , v _ { n }$ of W such that ${ \hat { S } } \operatorname { a n d } { \widehat { T } } $ both have upper-triangular matrices with respect to this basis.

The list $v _ { 1 } , \ldots , v _ { n }$ is a basis of V.

If $k \in \{ 2 , \ldots , n \}$ , then there exist $a _ { k } , b _ { k } \in \mathbf { C }$ such that

$$
S v _ { k } = a _ { k } v _ { 1 } + { \widehat S } v _ { k } \quad \mathrm { a n d } \quad T v _ { k } = b _ { k } v _ { 1 } + { \widehat T } v _ { k } .
$$

Because $\hat { \boldsymbol S }$ and $\widehat { T }$ have upper-triangular matrices with respect to $v _ { 2 } , \ldots , v _ { n }$ , we know that $\hat { S } v _ { k } \in \operatorname { s p a n } ( v _ { 2 } , \ldots , v _ { k } )$ and $\widehat { T } v _ { k } \in \operatorname { s p a n } ( v _ { 2 } , \ldots , v _ { k } )$ . Hence the equations above imply that

$$
S v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) \quad { \mathrm { a n d } } \quad T v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) .

$$

Thus S and T have upper-triangular matrices with respect to $v _ { 1 } , \dots , v _ { n }$ , as desired. ■

Exercise 9(b) extends the result above to more than two operators.

---

## 第 193 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } ( S + T ) = \mathcal { M } ( S ) + \mathcal { M } ( T ) \quad \mathrm { a n d } \quad \mathcal { M } ( S T ) = \mathcal { M } ( S ) \mathcal { M } ( T ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: In general, it is not possible to determine the eigenvalues of the sum or product of two operators from the eigenvalues of the two operators. However, the next result shows that something nice happens when the two operators commute. Proof There is a basis of V with respect to which both S and T have uppertriangular matrices (by 5.80). With respect to that basis,
Structured table: <table><tr><td>5.81 eigenvalues of sum and product of commuting operators</td>
</tr>
<tr><td>Suppose V is a finite-dimensional complex vector space and S, T are commut- ing operators on V. Then</td>
</tr>
<tr><td>every eigenvalue of  $S + T$  is an eigenvalue of S plus an eigenvalue of  $T ,$  </td>
</tr>
<tr><td></td>
</tr>
<tr><td>every eigenvalue of ST is an eigenvalue of S times an eigenvalue of T.</td>
</tr>
</table>

[图像描述] part02_cc88b7ed8428253b4b89811d9115646599b4a08efd9f912ad1f2d5725e4830a9.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 5.81 eigenvalues of sum and product of commuting operators，正文为：设 V 是有限维复向量空间、S 与 T 是交换的算子，则 S+T 的每个特征值都是 S 的特征值加 T 的特征值，且 ST 的每个特征值都是 S 的特征值乘 T 的特征值。

In general, it is not possible to determine the eigenvalues of the sum or product of two operators from the eigenvalues of the two operators. However, the next result shows that something nice happens when the two operators commute.

<table><tr><td>5.81 eigenvalues of sum and product of commuting operators</td>
</tr>
<tr><td>Suppose V is a finite-dimensional complex vector space and S, T are commut- ing operators on V. Then</td>
</tr>
<tr><td>every eigenvalue of  $S + T$  is an eigenvalue of S plus an eigenvalue of  $T ,$  </td>
</tr>
<tr><td></td>
</tr>
<tr><td>every eigenvalue of ST is an eigenvalue of S times an eigenvalue of T.</td>
</tr>
</table>

Proof There is a basis of V with respect to which both S and T have uppertriangular matrices (by 5.80). With respect to that basis,

$$
\mathcal { M } ( S + T ) = \mathcal { M } ( S ) + \mathcal { M } ( T ) \quad \mathrm { a n d } \quad \mathcal { M } ( S T ) = \mathcal { M } ( S ) \mathcal { M } ( T ) ,
$$

as stated in 3.35 and 3.43.

The definition of matrix addition shows that each entry on the diagonal of ${ \mathcal { M } } ( S + T )$ equals the sum of the corresponding entries on the diagonals of M (S) and ${ \mathcal { M } } ( T )$ .

Similarly, because ${ \mathcal { M } } ( S )$ and ${ \mathcal { M } } ( T )$ are upper-triangular matrices, the definition of matrix multiplication shows that each entry on the diagonal of M (ST) equals the product of the corresponding entries on the diagonals of M (S) and ${ \mathcal { M } } ( T )$ . Furthermore, ${ \mathcal { M } } ( S + T )$ and $\mathcal { M } ( S T )$ are upper-triangular matrices (see Exercise 2 in Section 5C).

Every entry on the diagonal of ${ \mathcal { M } } ( S )$ is an eigenvalue of S, and every entry on the diagonal of ${ \mathcal { M } } ( T )$ is an eigenvalue of $T$ (by 5.41). Every eigenvalue of $S + T$ is on the diagonal of ${ \mathcal { M } } ( S + T )$ , and every eigenvalue of $S T$ is on the diagonal of M(ST) (these assertions follow from 5.41). Putting all this together, we conclude that every eigenvalue of $S + T$ is an eigenvalue of S plus an eigenvalue of $T ,$ and every eigenvalue of $S T$ is an eigenvalue of $S$ times an eigenvalue of T. ■

Exercises 5E

1 Give an example of two commuting operators S, T on $\mathbf { F } ^ { 4 }$ such that there is a subspace of $\mathbf { F } ^ { 4 }$ that is invariant under S but not under T and there is a subspace of $\mathbf { F } ^ { 4 }$ that is invariant under T but not under S.

2 Suppose $\mathcal { E }$ is a subset of ${ \mathcal { L } } ( V )$ and every element of $\mathcal { E }$ is diagonalizable. Prove that there exists a basis of V with respect to which every element of $\mathcal { E }$ has a diagonal matrix if and only if every pair of elements of $\mathcal { E }$ commutes.

This exercise extends 5.76, which considers the case in which $\mathcal { E }$ contains only two elements. For this exercise, E may contain any number of elements, and E may even be an ininite set.

---

## 第 194 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { r a n g e } ( S - \alpha I ) + \mathrm { r a n g e } ( T - \lambda I ) \neq V .
$$

Suppose S, $T \in { \mathcal { L } } ( V )$ are such that $S T = T S$ .Suppose $p \in { \mathcal { P } } ( \mathbf { F } )$

(a) Prove that null $p ( S )$ is invariant under T.

(b) Prove that range $p ( S )$ is invariant under T.

See 5.18 for the special case $S = T .$

4 Prove or give a counterexample: If A is a diagonal matrix and B is an upper-triangular matrix of the same size as A, then A and B commute.

5 Prove that a pair of operators on a finite-dimensional vector space commute if and only if their dual operators commute.

See 3.118 for the definition of the dual of an operator.

6 Suppose that V is a nonzero finite-dimensional complex vector space and S, $T \in { \mathcal { L } } ( V )$ commute. Prove that there exist $\alpha , \lambda \in \mathbf { C }$ such that

$$
\mathrm { r a n g e } ( S - \alpha I ) + \mathrm { r a n g e } ( T - \lambda I ) \neq V .
$$

Suppose V is a complex vector space, $S \in { \mathcal { L } } ( V )$ is diagonalizable, and $T \in { \mathcal { L } } ( V )$ commutes with S. Prove that there is a basis of V such that S has a diagonal matrix with respect to this basis and T has an upper-triangular matrix with respect to this basis.

8 Suppose $m = 3$ in Example 5.72 and $D _ { w } , D _ { z }$ are the commuting partial differentiation operators on $\mathcal { P } _ { 3 } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ from that example. Find a basis of $\mathcal { P } _ { 3 } ( \mathbf { C } ^ { 2 } , \mathbf { C } )$ with respect to which $D _ { w }$ and $D _ { z }$ each have an upper-triangular matrix.

9 Suppose V is a finite-dimensional nonzero complex vector space. Suppose that ${ \mathcal { E } } \subseteq { \mathcal { L } } ( V )$ is such that S and T commute for all $S , T \in { \mathcal { E } }$

(a) Prove that there is a vector in V that is an eigenvector for every element of E.

(b) Prove that there is a basis of V with respect to which every element of ε has an upper-triangular matrix.

This exercise extends 5.78 and 5.80, which consider the case in which E contains only two elements. For this exercise, E may contain any number of elements, and E may even be an infinite set.

Give an example of two commuting operators S, T on a finite-dimensional real vector space such that $S + T$ has an eigenvalue that does not equal an eigenvalue of S plus an eigenvalue of T and ST has an eigenvalue that does not equal an eigenvalue of S times an eigenvalue of T.

This exercise shows that 5.81 does not hold on real vector spaces.

7

3

8

10

---

## 第 195 页

[Source visual] LADR4e.pdf: Source figure
Context: • V and W denote vector spaces over F. 181

[图像描述] part02_a99015ef11b91f295eba7bc3429b0ceff24856737add4fa24e8200475e6967a4.jpg

照片：约翰斯·霍普金斯大学的乔治·皮博迪图书馆内景——多层铸铁回廊书架沿中庭排开，两侧层层叠叠到顶，地面为黑白相间大理石，顶部为玻璃天窗采光，廊桥与栏杆精致；右侧竖排小字为图片版权署名 Matthew Petroff, CC BY-SA。

Chapter 6 Inner Product Spaces

In making the definition of a vector space, we generalized the linear structure (addition and scalar multiplication) of $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 } .$ We ignored geometric features such as the notions of length and angle. These ideas are embedded in the concept of inner products, which we will investigate in this chapter.

Every inner product induces a norm, which you can think of as a length. This norm satisfies key properties such as the Pythagorean theorem, the triangle inequality, the parallelogram equality, and the Cauchy-Schwarz inequality.

The notion of perpendicular vectors in Euclidean geometry gets renamed to orthogonal vectors in the context of an inner product space. We will see that orthonormal bases are tremendously useful in inner product spaces. The Gram– Schmidt procedure constructs such bases. This chapter will conclude by putting together these tools to solve minimization problems.

standing assumptions for this chapter

• F denotes R or C.

• V and W denote vector spaces over F.

---

## 第 196 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| x \| = { \sqrt { x _ { 1 } ^ { 2 } + \cdots + x _ { n } ^ { 2 } } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: To motivate the concept of inner product, think of vectors in $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 }$ as arrows with initial point at the origin. The length of a vector $v$ in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 }$ is called the norm of $v$ and is denoted by ∥v|. Thus for $v = ( a , b ) \in \mathbf { R } ^ { 2 } ,$ we have $$
\| v \| = { \sqrt { a ^ { 2 } + b ^ { 2 } } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v \| = { \sqrt { a ^ { 2 } + b ^ { 2 } } } .
$$

[图像描述] part02_226d65dcc7ccd37d4d3e34a703e94da855ec59f8fa9e4952bf4ec358523f9d4c.jpg

R² 中向量范数的几何图：画出两条坐标轴，红色箭头 v 自原点指向第一象限的点 (a,b)，箭头末端标注坐标 (a,b)；下方文字说明「This vector v has norm √(a²+b²)」，即箭头长度就是 v 的范数。

6A Inner Products and Norms

Inner Products

To motivate the concept of inner product, think of vectors in $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 }$ as arrows with initial point at the origin. The length of a vector $v$ in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 }$ is called the norm of $v$ and is denoted by ∥v|. Thus for $v = ( a , b ) \in \mathbf { R } ^ { 2 } ,$ we have



$$
\| v \| = { \sqrt { a ^ { 2 } + b ^ { 2 } } } .
$$

Similarly, if $v = ( a , b , c ) \in \mathbf { R } ^ { 3 } , \operatorname { t h e n } \ \| v \| = { \sqrt { a ^ { 2 } + b ^ { 2 } + c ^ { 2 } } } .$

Even though we cannot draw pictures in higher dimensions, the generalization to $\mathbf { R } ^ { n }$ is easy: we define the norm of $x = ( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { R } ^ { n }$ by

$$
\| x \| = { \sqrt { x _ { 1 } ^ { 2 } + \cdots + x _ { n } ^ { 2 } } } .
$$

The norm is not linear on $\mathbf { R } ^ { n } .$ To inject linearity into the discussion, we introduce the dot product.

The dot product of two vectors in $\mathbf { R } ^ { n }$ is a number, not a vector. Notice that $x \cdot x = \| x \| ^ { 2 }$ for all $x \in \mathbf { R } ^ { n } .$ Furthermore, the dot product on $\mathbf { R } ^ { n }$ has the following properties.



$x \cdot x \geq 0$ for all $x \in \mathbf { R } ^ { n } .$

$x \cdot x = 0$ if and only if $x = 0$

• For $y \in \mathbf { R } ^ { n }$ fixed, the map from $\mathbf { R } ^ { n }$ to R that sends $x \in \mathbf { R } ^ { n }$ to $x \cdot y$ is linear.

$x \cdot y = y \cdot x$ for all $x , y \in \mathbf { R } ^ { n } .$

An inner product is a generalization of the dot product. At this point you may be tempted to guess that an inner product is defined by abstracting the properties of the dot product discussed in the last paragraph. For real vector spaces, that guess is correct. However, so that we can make a definition that will be useful for both real and complex vector spaces, we need to examine the complex case before making the definition.

---

## 第 197 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| z \| = { \sqrt { | z _ { 1 } | ^ { 2 } + \cdots + | z _ { n } | ^ { 2 } } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + w _ { n } { \overline { { z _ { n } } } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| z \| ^ { 2 } = z _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + z _ { n } { \overline { { z _ { n } } } } .
$$

Recall that if $\lambda = a + b i$ , where a, $b \in \mathbf { R }$ , then

• the absolute value of λ, denoted by $| \lambda | ,$ is defined by $\vert \lambda \vert = { \sqrt { a ^ { 2 } + b ^ { 2 } } }$

• the complex conjugate of λ, denoted by ${ \overline { { \lambda } } } ,$ is defined by ${ \overline { { \lambda } } } = a - b i ;$

$| \lambda | ^ { 2 } = \lambda { \overline { { \lambda } } }$

See Chapter 4 for the definitions and the basic properties of the absolute value and complex conjugate.

For $z = ( z _ { 1 } , \ldots , z _ { n } ) \in \mathbf { C } ^ { n } ,$ we define the norm of z by

$$
\| z \| = { \sqrt { | z _ { 1 } | ^ { 2 } + \cdots + | z _ { n } | ^ { 2 } } } .
$$

The absolute values are needed because we want ‖z‖l to be a nonnegative number. Note that

$$
\| z \| ^ { 2 } = z _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + z _ { n } { \overline { { z _ { n } } } } .
$$

We want to think of $\| z \| ^ { 2 }$ as the inner product of z with itself, as we did in Rⁿ.

$$

We want to think of $\| z \| ^ { 2 }$ as the inner product of z with itself, as we did in Rⁿ. The equation above thus suggests that the inner product of the vector $w = ( w _ { 1 } , \dots , w _ { n } ) \in \mathbf { C } ^ { n }$ with z should equal

$$
w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + w _ { n } { \overline { { z _ { n } } } } .
$$

If the roles of the w and z were interchanged, the expression above would be replaced with its complex conjugate. Thus we should expect that the inner product of w with z equals the complex conjugate of the inner product of z with w. With that motivation, we are now ready to define an inner product on V, which may be a real or a complex vector space.

One comment about the notation used in the next definition:

• For $\lambda \in \mathbf { C }$ , the notation $\lambda \geq 0$ means λ is real and nonnegative.

---

## 第 198 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle p , q \rangle = \int _ { 0 } ^ { \infty } p ( x ) q ( x ) e ^ { - x } d x
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle p , q \rangle = p ( 0 ) q ( 0 ) + \int _ { - 1 } ^ { 1 } p ^ { \prime } q ^ { \prime }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. ( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \right. = w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + w _ { n } { \overline { { z _ { n } } } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. ( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \right. = c _ { 1 } w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + c _ { n } w _ { n } { \overline { { z _ { n } } } }
$$

Every real number equals its complex conjugate. Thus if we are dealing with a real vector space, then in the last condition above we can dispense with the complex conjugate and simply state that $\langle u , v \rangle = \langle v , u \rangle$ for all u, $v \in V .$

Most mathematicians define inner products as above, but many physicists use a definition that requires homogeneity in the second slot instead of the frst slot.

6.3 example: inner products

(a) The Euclidean inner product on $\mathbf { F } ^ { n }$ is defined by

$$
\left. ( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \right. = w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + w _ { n } { \overline { { z _ { n } } } }
$$

for all $( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \in \mathbf { F } ^ { n } .$

(b) If $c _ { 1 } , \ldots , c _ { n }$ are positive numbers, then an inner product can be defined on $\mathbf { F } ^ { n }$ by

$$
\left. ( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \right.

( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \right. = c _ { 1 } w _ { 1 } { \overline { { z _ { 1 } } } } + \cdots + c _ { n } w _ { n } { \overline { { z _ { n } } } }
$$

for all $( w _ { 1 } , \ldots , w _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) \in \mathbf { F } ^ { n } .$

(c) An inner product can be defined on the vector space of continuous real-valued functions on the interval [-1, 1] by

$$
\langle f , g \rangle = \int _ { - 1 } ^ { 1 } f g
$$

for all $f , g$ continuous real-valued functions on $[ - 1 , 1 ]$

(d) An inner product can be defined on $\mathcal { P } ( \mathbf { R } )$ by

$$
\langle p , q \rangle = p ( 0 ) q ( 0 ) + \int _ { - 1 } ^ { 1 } p ^ { \prime } q ^ { \prime }
$$

for all $p , q \in \mathcal { P } ( \mathbf { R } )$

(e) An inner product can be defined on $\mathcal { P } ( \mathbf { R } )$ by

$$
\langle p ,

q \in \mathcal { P } ( \mathbf { R } )$

(e) An inner product can be defined on $\mathcal { P } ( \mathbf { R } )$ by

$$
\langle p , q \rangle = \int _ { 0 } ^ { \infty } p ( x ) q ( x ) e ^ { - x } d x
$$

for all $p , q \in \mathcal { P } ( \mathbf { R } )$

6.4 definition: inner product space

An inner product space is a vector space V along with an inner product on V.

The most important example of an inner product space is $\mathbf { F } ^ { n }$ with the Euclidean inner product given by (a) in the example above. When $\mathbf { F } ^ { n }$ is referred to as an inner product space, you should assume that the inner product is the Euclidean inner product unless explicitly told otherwise.

---

## 第 199 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { \displaystyle { \langle u , v + w \rangle = \overline { { \langle v + w , u \rangle } } } } \\
 { \displaystyle { = \overline { { \langle v , u \rangle + \langle w , u \rangle } } } } \\
 { \displaystyle { = \overline { { \langle v , u \rangle } } + \overline { { \langle w , u \rangle } } } } \\
 { \displaystyle { = \langle u , v \rangle + \langle u , w \rangle } . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \langle u , \lambda v \rangle = \overline { { \langle \lambda v , u \rangle } } } \\
 { = \overline { { \lambda \langle v , u \rangle } } } \\
 { = \overline { { \lambda } } \overline { { \langle v , u \rangle } } } \\
 { = \overline { { \lambda } } \langle u , v \rangle . } \end{array}
$$

So that we do not have to keep repeating the hypothesis that V and W are inner product spaces, we make the following assumption.



Note the slight abuse of language here. An inner product space is a vector space along with an inner product on that vector space. When we say that a vector space V is an inner product space, we are also thinking that an inner product on V is lurking nearby or is clear from the context (or is the Euclidean inner product if the vector space is $\mathbf { F } ^ { n } )$



Proof

(a) For $v \in V ,$ the linearity of $u \mapsto \langle u , v \rangle$ follows from the conditions of additivity and homogeneity in the first slot in the definition of an inner product.

(b) Every linear map takes 0 to 0. Thus (b) follows from (a).

(b) Every linear map takes 0 to 0. Thus (b) follows from (a).

(c) If $v \in V ,$ then the conjugate symmetry property in the definition of an inner product and (b) show that $\langle v , 0 \rangle = \overline { { \langle 0 , v \rangle } } = \overline { { 0 } } = 0 .$

(d) Suppose u, $v , w \in V .$ Then

$$
\begin{array} { c } { \displaystyle { \langle u , v + w \rangle = \overline { { \langle v + w , u \rangle } } } } \\
 { \displaystyle { = \overline { { \langle v , u \rangle + \langle w , u \rangle } } } } \\
 { \displaystyle { = \overline { { \langle v , u \rangle } } + \overline { { \langle w , u \rangle } } } } \\
 { \displaystyle { = \langle u , v \rangle + \langle u , w \rangle } . } \end{array}
$$

(e) Suppose $\lambda \in \mathbf { F }$ and $u , v \in V .$ Then

$$
\begin{array} { r } { \langle u , \lambda v \rangle = \overline { { \langle \lambda v , u \rangle } } } \\
 { = \overline { { \lambda \langle v , u \rangle } } } \\
 { = \overline { { \lambda } } \overline { { \langle v , u \rangle } } } \\
 { = \overline { { \lambda } } \langle u , v \rangle . }

\end{array}
$$

Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 200 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| ( z _ { 1 } , \ldots , z _ { n } ) \| = \sqrt { | z _ { 1 } | ^ { 2 } + \cdots + | z _ { n } | ^ { 2 } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| f \| = \sqrt { \int _ { - 1 } ^ { 1 } f ^ { 2 } } .
$$

Norms

Our motivation for defining inner products came initially from the norms of vectors on $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 } .$ Now we see that each inner product determines a norm.





(a) If $( z _ { 1 } , \ldots , z _ { n } ) \in \mathbf { F } ^ { n }$ (with the Euclidean inner product), then

$$
\| ( z _ { 1 } , \ldots , z _ { n } ) \| = \sqrt { | z _ { 1 } | ^ { 2 } + \cdots + | z _ { n } | ^ { 2 } } .
$$

(b) For $f$ in the vector space of continuous real-valued functions on [-1, 1] and with inner product given as in 6.3(c), we have

$$
\| f \| = \sqrt { \int _ { - 1 } ^ { 1 } f ^ { 2 } } .
$$



Proof

(a) The desired result holds because $\langle v , v \rangle = 0$ if and only if $v = 0$

(b) Suppose $\lambda \in \mathbf { F } .$ Then



Taking square roots now gives the desired equality.

The proof of (b) in the result above illustrates a general principle: working with norms squared is usually easier than working directly with norms.

---

## 第 201 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = \| u \| \| v \| \cos \theta ,
$$

Now we come to a crucial definition.



In the definition above, the order of the two vectors does not matter, because $\langle u , v \rangle = 0$ if and only if $\langle v , u \rangle = 0 .$ Instead of saying u and $v$ are orthogonal, sometimes we say u is orthogonal to $v .$



Exercise 15 asks you to prove that if u, v are nonzero vectors in $\mathbf { R } ^ { 2 } ,$ then

$$
\langle u , v \rangle = \| u \| \| v \| \cos \theta ,
$$

where $\theta$ is the angle between u and $v$ (thinking of u and v as arrows with initial point at the origin). Thus two nonzero vectors in $\mathbf { R } ^ { 2 }$ are orthogonal (with respect to the Euclidean inner product) if and only if the cosine of the angle between them is 0, which happens if and only if the vectors are perpendicular in the usual sense of plane geometry. Thus you can think of the word orthogonal as a fancy word meaning perpendicular.

We begin our study of orthogonality with an easy result.





For the special case $V = \mathbf { R } ^ { 2 } ,$ the next theorem was known over 3,500 years ago in Babylonia and then rediscovered and proved over 2,500 years ago in Greece. Of course, the proof below is not the original proof.

---

## 第 202 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = \langle u - c v , v \rangle = \langle u , v \rangle - c \| v \| ^ { 2 } .
$$

[Source visual] LADR4e.pdf: An orthogonal decomposition: u expressed as a scalar multiple of v plus a vector orthogonal to v.
Context: Suppose u, $v \in V ,$ with $v \neq 0$ . We would like to write u as a scalar multiple of v plus a vector w orthogonal to $v ,$ as suggested in the picture here. To discover how to write u as a scalar multiple of v plus a vector orthogonal to $v ,$ let $c \in \mathbf { F }$ denote a scalar. Then

[Source visual] LADR4e.pdf: Source figure
Context: $$
u = c v + ( u - c v ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u = \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v + \bigg ( u - \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v \bigg ) .
$$

Suppose u, $v \in V ,$ with $v \neq 0$ . We would like to write u as a scalar multiple of v plus a vector w orthogonal to $v ,$ as suggested in the picture here.

An orthogonal decomposition:
u expressed as a scalar multiple of v plus a vector orthogonal to v.

To discover how to write u as a scalar multiple of v plus a vector orthogonal to $v ,$ let $c \in \mathbf { F }$ denote a scalar. Then

$$
u = c v + ( u - c v ) .
$$

Thus we need to choose c so that v is orthogonal to $( u - c v )$ . Hence we want

$$
0 = \langle u - c v , v \rangle = \langle u , v \rangle - c \| v \| ^ { 2 } .
$$

The equation above shows that we should choose c to be $\langle u , v \rangle / \| v \| ^ { 2 } .$ Making this choice of c, we can write

$$
u = \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v + \bigg ( u - \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v \bigg ) .
$$

As you should verify, the equation displayed above explicitly writes u as a scalar multiple of $v$ plus a vector orthogonal to $v .$ Thus we have proved the following key result.

The orthogonal decomposition 6.13 will be used in the proof of the Cauchy– Schwarz inequality, which is our next result and is one of the most important inequalities in mathematics.

---

## 第 203 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
u = { \frac { \langle u , v \rangle } { \lVert v \rVert ^ { 2 } } } v + w
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( x _ { 1 } y _ { 1 } + \cdots + x _ { n } y _ { n } ) ^ { 2 } \leq { \big ( } x _ { 1 } ^ { 2 } + \cdots + x _ { n } ^ { 2 } { \big ) } { \big ( } y _ { 1 } ^ { 2 } + \cdots + y _ { n } ^ { 2 } { \big ) } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| u \| ^ { 2 } = \left\| \displaystyle \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v \right\| ^ { 2 } + \| w \| ^ { 2 } } \\
 & { \qquad = \displaystyle \frac { \left| \langle u , v \rangle \right| ^ { 2 } } { \| v \| ^ { 2 } } + \| w \| ^ { 2 } } \\
 & { \qquad \geq \displaystyle \frac { \left| \langle u , v \rangle \right| ^ { 2 } } { \| v \| ^ { 2 } } . } \end{array}\tag{6.15}
$$

Proof If $v = 0$ , then both sides of the desired inequality equal 0. Thus we can assume that $v \neq 0$ Consider the orthogonal decomposition

$$
u = { \frac { \langle u , v \rangle } { \lVert v \rVert ^ { 2 } } } v + w
$$

given by 6.13, where w is orthogonal to v. By the Pythagorean theorem,

$$
\begin{array} { r l } & { \| u \| ^ { 2 } = \left\| \displaystyle \frac { \langle u , v \rangle } { \| v \| ^ { 2 } } v \right\| ^ { 2 } + \| w \| ^ { 2 } } \\
 & { \qquad = \displaystyle \frac { \left| \langle u , v \rangle \right| ^ { 2 } } { \| v \| ^ { 2 } } + \| w \| ^ { 2 } } \\
 & { \qquad \geq \displaystyle \frac { \left| \langle u , v \rangle \right| ^ { 2 } } { \| v \| ^ { 2 } } . } \end{array}\tag{6.15}
$$

Multiplying both sides of this inequality by $\| v \| ^ { 2 }$ and then taking square roots gives the desired inequality.

The proof in the paragraph above shows that the Cauchy-Schwarz inequality is an equality if and only if 6.15 is an equality. This happens if and only if $w = 0 ,$ But $w = 0$ if and only if u is a multiple of $v$ (see 6.13).

This happens if and only if $w = 0 ,$ But $w = 0$ if and only if u is a multiple of $v$ (see 6.13). Thus the Cauchy-Schwarz inequality is an equality if and only if u is a scalar multiple of $v$ or v is a scalar multiple of u (or both; the phrasing has been chosen to cover cases in which either u or v equals 0).

Augustin-Louis Cauchy (1789–1857) proved 6.16(a) in 1821. In 1859, Cauchy's student Viktor Bunyakovsky (1804–1889) proved integral inequalities like the one in 6.16(b). A few decades later, similar discoveries by Hermann Schwarz (1843–1921) attracted more attention and led to the name of this inequality.

A few decades later, similar discoveries by Hermann Schwarz (1843–1921) attracted more attention and led to the name of this inequality.

6.16 example: Cauchy-Schwarz inequality

(a) If $x _ { 1 } , \ldots , x _ { n } , y _ { 1 } , \ldots , y _ { n } \in \mathbb { R }$ , then

$$
( x _ { 1 } y _ { 1 } + \cdots + x _ { n } y _ { n } ) ^ { 2 } \leq { \big ( } x _ { 1 } ^ { 2 } + \cdots + x _ { n } ^ { 2 } { \big ) } { \big ( } y _ { 1 } ^ { 2 } + \cdots + y _ { n } ^ { 2 } { \big ) } ,
$$

as follows from applying the Cauchy-Schwarz inequality to the vectors $( x _ { 1 } , \ldots , x _ { n } ) , ( y _ { 1 } , \ldots , y _ { n } ) \in \mathbf { R } ^ { n } ,$ using the usual Euclidean inner product.

---

## 第 204 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = \| u \| \| v \| .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| u + v \| \leq \| u \| + \| v \| .
$$

[Source visual] LADR4e.pdf: Source figure
Context: Note that the triangle inequality implies that the shortest polygonal path between two points is a single line segment (a polygonal path consists of line segments). 6.17 triangle inequality

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| u + v \| ^ { 2 } = \langle u + v , u + v \rangle } \\ & { \qquad = \langle u , u \rangle + \langle v , v \rangle + \langle u , v \rangle + \langle v , u \rangle } \\ & { \qquad = \langle u , u \rangle + \langle v , v \rangle + \langle u , v \rangle + \overline { { \langle u , v \rangle } } } \\ & { \qquad = \| u \| ^ { 2 } + \| v \| ^ { 2 } + 2 \mathsf { R e } \langle u , v \rangle } \\ & { \qquad \leq \| u \| ^ { 2 } + \| v \| ^ { 2 } + 2 \vert \langle u , v \ran

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \biggl | } \int _ { - 1 } ^ { 1 } f g { \biggr | } ^ { 2 } \leq { \Bigl ( } \int _ { - 1 } ^ { 1 } f ^ { 2 } { \Bigr ) } { \Bigl ( } \int _ { - 1 } ^ { 1 } g ^ { 2 } { \Bigr ) } ,
$$

[图像描述] part02_3e46e54cda781b3bc6af9b82a9669cb75b6c3a7ad8f04fc2bd514b69cf1bc367.jpg

三角不等式的几何图：红色箭头 u 与 v 首尾相接，合成箭头 u + v 由起点直连终点，构成三角形；图中 u+v 这条边明显短于另两边之和，配文说明 u+v 的长度小于 u 与 v 的长度之和。

(b) If $f , g$ are continuous real-valued functions on [-1, 1], then

$$
{ \biggl | } \int _ { - 1 } ^ { 1 } f g { \biggr | } ^ { 2 } \leq { \Bigl ( } \int _ { - 1 } ^ { 1 } f ^ { 2 } { \Bigr ) } { \Bigl ( } \int _ { - 1 } ^ { 1 } g ^ { 2 } { \Bigr ) } ,
$$

as follows from applying the Cauchy-Schwarz inequality to Example 6.3(c).

The next result, called the triangle inequality has the geometric interpretation that the length of each side of a triangle is less than the sum of the lengths of the other two sides.

Note that the triangle inequality implies that the shortest polygonal path between two points is a single line segment (a polygonal path consists of line segments).



6.17 triangle inequality

Suppose u, $v \in V .$ Then

$$
\| u + v \| \leq \| u \| + \| v \| .
$$

This inequality is an equality if and only if one of $u , v$ is a nonnegative real multiple of the other.

$$

This inequality is an equality if and only if one of $u , v$ is a nonnegative real multiple of the other.

Proof We have

6.18

6.19

$$
\begin{array} { r l } & { \| u + v \| ^ { 2 } = \langle u + v , u + v \rangle } \\
 & { \qquad = \langle u , u \rangle + \langle v , v \rangle + \langle u , v \rangle + \langle v , u \rangle } \\
 & { \qquad = \langle u , u \rangle + \langle v , v \rangle + \langle u , v \rangle + \overline { { \langle u , v \rangle } } } \\
 & { \qquad = \| u \| ^ { 2 } + \| v \| ^ { 2 } + 2 \mathsf { R e } \langle u , v \rangle } \\
 & { \qquad \leq \| u \| ^ { 2 } + \| v \| ^ { 2 } + 2 \vert \langle u , v \rangle | } \\
 & { \qquad \leq \| u \| ^ { 2 } + \| v \| ^ { 2 } + 2 \| u \| \| v \| } \\
 & { \qquad = \left( \| u \| + \| v \| \right) ^ { 2 } , } \end{array}
$$

where 6.19 follows from the Cauchy-Schwarz inequality (6.14). Taking square roots of both sides of the inequality above gives the desired inequality.

The proof above shows that the triangle inequality is an equality if and only if we have equality in 6.18 and 6.19.

Taking square roots of both sides of the inequality above gives the desired inequality.

The proof above shows that the triangle inequality is an equality if and only if we have equality in 6.18 and 6.19. Thus we have equality in the triangle inequality if and only if

6.20

$$
\langle u , v \rangle = \| u \| \| v \| .
$$

If one of $u , v$ is a nonnegative real multiple of the other, then 6.20 holds. Conversely, suppose 6.20 holds. Then the condition for equality in the Cauchy-Schwarz inequality (6.14) implies that one of u, v is a scalar multiple of the other. This scalar must be a nonnegative real number, by 6.20, completing the proof.

For the reverse triangle inequality, see Exercise 20.

---

## 第 205 页

[Source visual] LADR4e.pdf: The diagonals of this parallelogram are u + v and u − v.
Context: The next result is called the parallelogram equality because of its geometric interpretation: in every parallelogram, the sum of the squares of the lengths of the diagonals equals the sum of the squares of the lengths of the four sides. Note that the proof here is more straightforward than the usual proof in Euclidean geometry. 6.21 parallelogram equality

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| u + v \| ^ { 2 } + \| u - v \| ^ { 2 } = \langle u + v , u + v \rangle + \langle u - v , u - v \rangle } \\
 & { \qquad = \| u \| ^ { 2 } + \| v \| ^ { 2 } + \langle u , v \rangle + \langle v , u \rangle } \\
 & { \qquad ~ + \| u \| ^ { 2 } + \| v \| ^ { 2 } - \langle u , v \rangle - \langle v , u \rangle } \\
 & { \qquad = 2 \big ( \| u \| ^ { 2 } + \| v \| ^ { 2 } \big ) , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| u + v \| ^ { 2 } + \| u - v \| ^ { 2 } = 2 ( \| u \| ^ { 2 } + \| v \| ^ { 2 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle _ { 1 } = \langle S u , S v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { j \mathop { = } 1 } ^ { m } \sum _ { k \mathop { = } 1 } ^ { m } \langle v _ { j } , v _ { k } \rangle \geq 0 .
$$

The next result is called the parallelogram equality because of its geometric interpretation: in every parallelogram, the sum of the squares of the lengths of the diagonals equals the sum of the squares of the lengths of the four sides. Note that the proof here is more straightforward than the usual proof in Euclidean geometry.

The diagonals of this parallelogram are u + v and u − v.

6.21 parallelogram equality

Suppose u, $v \in V .$ Then

$$
\| u + v \| ^ { 2 } + \| u - v \| ^ { 2 } = 2 ( \| u \| ^ { 2 } + \| v \| ^ { 2 } ) .
$$

Proof We have

$$
\begin{array} { r l } & { \| u + v \| ^ { 2 } + \| u - v \| ^ { 2 } = \langle u + v , u + v \rangle + \langle u - v , u - v \rangle } \\
 & { \qquad = \| u \| ^ { 2 } + \| v \| ^ { 2 } + \langle u , v \rangle + \langle v , u \rangle } \\
 & { \qquad ~ + \| u \| ^ { 2 } + \| v \| ^ { 2 } - \langle u , v \rangle - \langle v , u \rangle } \\
 & { \qquad = 2 \big ( \| u \| ^ { 2 } + \| v \| ^ { 2 } \big ) , } \end{array}
$$

as desired.

Exercises 6A

1 Prove or give a counterexample: If $v _ { 1 } , \ldots , v _ { m } \in V .$ then

$$
\sum _ { j \mathop { = } 1 } ^ { m } \sum _ { k \mathop { = } 1 } ^ { m } \langle v _ { j } , v _ { k } \rangle \geq 0 .
$$

2 Suppose $S \in { \mathcal { L } } ( V )$ . Define $\langle \cdot , \cdot \rangle _ { 1 }$ by

$$
\langle u , v \rangle _ { 1 } = \langle S u , S v \rangle
$$

for all $u , v \in V .$ Show that $\langle \cdot , \cdot \rangle _ { 1 }$ is an inner product on V if and only if S is injective.

3 (a) Show that the function taking an ordered pair ${ \big ( } ( x _ { 1 } , x _ { 2 } ) , ( y _ { 1 } , y _ { 2 } ) { \big ) }$ of elements of $\mathbf { R } ^ { 2 }$ to $| x _ { 1 } y _ { 1 } | + | x _ { 2 } y _ { 2 } |$ is not an inner product on $\mathbf { R } ^ { 2 } .$

(b) Show that the function taking an ordered pair ${ \big ( } ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) , ( y _ { 1 } , y _ { 2 } , y _ { 3 } ) { \big ) }$ of elements of $\mathbf { R } ^ { 3 }$ to $x _ { 1 } y _ { 1 } + x _ { 3 } y _ { 3 }$ is not an inner product on $\mathbf { R } ^ { 3 } .$

4 Suppose $T \in { \mathcal { L } } ( V )$ is such that $\| T v \| \leq \| v \|$ for every $v \in V .$ Prove that $T - { \sqrt { 2 } } I$ is injective.

---

## 第 206 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \sqrt { 1 - \| u \| ^ { 2 } } \sqrt { 1 - \| v \| ^ { 2 } } \leq 1 - | \langle u , v \rangle | . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = \| u \| \| v \| \cos \theta ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\| v - { \frac { v } { \| v \| } } \right\| \leq \| v - u \| ,
$$

5 Suppose V is a real inner product space.

(a) Show that $\langle u + v , u - v \rangle = \| u \| ^ { 2 } - \| v \| ^ { 2 }$ for every $u , v \in V .$

(b) Show that if $u , v \in V$ have the same norm, then $u + v$ is orthogonal to $u - v .$

(c) Use (b) to show that the diagonals of a rhombus are perpendicular to each other.

6 Suppose $u , v \in V .$ Prove that $\langle u , v \rangle = 0 \iff \| u \| \leq \| u + a v \|$ for all $a \in \mathbf { F }$

7 Suppose $u , v \in V .$ Prove that $\| a u + b v \| = \| b u + a v \|$ for all $a , b \in \mathbf { R }$ if and only if $\| u \| = \| v \| .$

8 Suppose $a , b , c , x , y ~ \in ~ \mathbf { R }$ and $a ^ { 2 } + b ^ { 2 } + c ^ { 2 } + x ^ { 2 } + y ^ { 2 } \leq 1$ . Prove that $a + b + c + 4 x + 9 y \leq 1 0 .$

9 Suppose $u , v \in V$ and $\| u \| = \| v \| = 1$ and $\langle u , v \rangle = 1$ . Prove that $u = v$

10 Suppose $u , v \in V$ and∥u∥| ≤ 1 and $\| v \| \leq 1$ .

Prove that $u = v$

10 Suppose $u , v \in V$ and∥u∥| ≤ 1 and $\| v \| \leq 1$ . Prove that

$$
\begin{array} { r } { \sqrt { 1 - \| u \| ^ { 2 } } \sqrt { 1 - \| v \| ^ { 2 } } \leq 1 - | \langle u , v \rangle | . } \end{array}
$$

11 Find vectors u, $\boldsymbol { v } \in { \mathbf { R } } ^ { 2 }$ such that u is a scalar multiple of (1, 3), v is orthogonal to (1,3), and $( 1 , 2 ) = u + v$

12 Suppose a, b, c, d are positive numbers.

(a) Prove that $( a + b + c + d ) \bigg ( \frac { 1 } { a } + \frac { 1 } { b } + \frac { 1 } { c } + \frac { 1 } { d } \bigg ) \geq 1 6 .$

(b) For which positive numbers $a , b , c , d$ is the inequality above an equality?

Show that the square of an average is less than or equal to the average of the squares.

Show that the square of an average is less than or equal to the average of the squares. More precisely, show that if $a _ { 1 } , \dots , a _ { n } \in \mathbf { R }$ , then the square of the average of $a _ { 1 } , \ldots , a _ { n }$ is less than or equal to the average of $a _ { 1 } ^ { 2 } , \dots , a _ { n } ^ { 2 } .$

Suppose $v \in V$ and $v \neq 0$ . Prove that $v / \| v \|$ is the unique closest element on the unit sphere of V to v. More precisely, prove that if $u \in V$ and $\| u \| = 1$ then

$$
\left\| v - { \frac { v } { \| v \| } } \right\| \leq \| v - u \| ,
$$

with equality only if $u = v / \| v \|$

15 Suppose u, v are nonzero vectors in $\mathbf { R } ^ { 2 } .$ Prove that

$$
\langle u , v \rangle = \| u \| \| v \| \cos \theta ,
$$

where θ is the angle between u and v (thinking of u and v as arrows with initial point at the origin).

Hint: Use the law of cosines on the triangle formed by u, v, and $u - v .$

---

## 第 207 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
| \lambda | ^ { 2 } \leq \sum _ { j \mathop { = } 1 } ^ { n } \sum _ { k = 1 } ^ { n } | \mathcal { M } ( T ) _ { j , k } | ^ { 2 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \biggl ( } \int _ { 1 } ^ { \infty } f { \biggr ) } ^ { 2 } \leq \int _ { 1 } ^ { \infty } x ^ { 2 } { \bigl ( } f ( x ) { \bigr ) } ^ { 2 } d x .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| u \| = 3 , \quad \| u + v \| = 4 , \quad \| u - v \| = 6 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \biggl ( } \sum _ { k = 1 } ^ { n } a _ { k } b _ { k } { \biggr ) } ^ { 2 } \leq { \biggl ( } \sum _ { k = 1 } ^ { n } k a _ { k } ^ { 2 } { \biggr ) } { \biggl ( } \sum _ { k = 1 } ^ { n } { \frac { b _ { k } ^ { 2 } } { k } } { \biggr ) }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| u + v \| \| u - v \| \leq \| u \| ^ { 2 } + \| v \| ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { a r c c o s } { \frac { \langle x , y \rangle } { \| x \| \| y \| } } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } \| \leq \sqrt { m } .
$$

The angle between two vectors (thought of as arrows with initial point at the origin) in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 }$ can be defined geometrically. However, geometry is not as clear in $\mathbf { R } ^ { n }$ for $n > 3$ . Thus the angle between two nonzero vectors $x , y \in \mathbf { R } ^ { n }$ is defined to be

$$
\operatorname { a r c c o s } { \frac { \langle x , y \rangle } { \| x \| \| y \| } } ,
$$

where the motivation for this definition comes from Exercise 15. Explain why the Cauchy-Schwarz inequality is needed to show that this definition makes sense.

Prove that

$$
{ \biggl ( } \sum _ { k = 1 } ^ { n } a _ { k } b _ { k } { \biggr ) } ^ { 2 } \leq { \biggl ( } \sum _ { k = 1 } ^ { n } k a _ { k } ^ { 2 } { \biggr ) } { \biggl ( } \sum _ { k = 1 } ^ { n } { \frac { b _ { k } ^ { 2 } } { k } } { \biggr ) }
$$

for all real numbers $a _ { 1 } , \ldots , a _ { n }$ and $b _ { 1 } , \dots , b _ { n }$

(a) Suppose $f \colon [ 1 , \infty ) \to [ 0 , \infty )$ is continuous.

Show that

$$
{ \biggl ( } \int _ { 1 } ^ { \infty } f { \biggr ) } ^ { 2 } \leq \int _ { 1 } ^ { \infty } x ^ { 2 } { \bigl ( } f ( x ) { \bigr ) } ^ { 2 } d x .
$$

(b) For which continuous functions $f \colon [ 1 , \infty ) \to [ 0 , \infty )$ is the inequality in (a) an equality with both sides finite?

Suppose $v _ { 1 } , \ldots , v _ { n }$ is a basis of V and $T \in { \mathcal { L } } ( V )$ . Prove that if λ is an eigenvalue of $T _ { \mathbf { \delta } }$ , then

$$
| \lambda | ^ { 2 } \leq \sum _ { j \mathop { = } 1 } ^ { n } \sum _ { k = 1 } ^ { n } | \mathcal { M } ( T ) _ { j , k } | ^ { 2 } ,
$$

where $\mathcal { M } ( T ) _ { j , k }$ denotes the entry in row $j ,$ column k of the matrix of T with respect to the basis $v _ { 1 } , \ldots , v _ { n }$

Prove that if $u , v \in V ,$ then $\left| \| u \| - \| v \| \right| \leq \| u - v \| .$

The inequality above is called the reverse triangle inequality.

For the reverse triangle inequality when $V = \mathbf { C } ,$ see Exercise 2 in Chapter 4.

Suppose $u , v \in V$ are such that

$$
\| u \| = 3 , \quad \| u + v \| = 4 , \quad \| u - v \| = 6 .
$$

What number does ∥v|| equal?

Show that if $u , v \in V ,$ then

$$
\| u + v \| \| u - v \| \leq \| u \| ^ { 2 } + \| v \| ^ { 2 } .
$$

Suppose $v _ { 1 } , \dots , v _ { m } \in V$ are such that $\lVert \boldsymbol { v } _ { k } \rVert \leq 1$ for each $k = 1 , \ldots , m$ . Show that there exist $a _ { 1 } , \dots , a _ { m } \in \{ 1 , - 1 \}$ such that

$$
\| a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } \| \leq \sqrt { m } .
$$

17

18

16

19

20

21

22

23

---

## 第 208 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = { \frac { \| u + v \| ^ { 2 } - \| u - v \| ^ { 2 } + \| u + i v \| ^ { 2 } i - \| u - i v \| ^ { 2 } i } { 4 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| ( x , y ) \| = \left( | x | ^ { p } + | y | ^ { p } \right) ^ { 1 / p }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle _ { \mathsf { C } } = \langle u , v \rangle \quad { \mathrm { a n d } } \quad \| u + i v \| _ { \mathsf { C } } ^ { 2 } = \| u \| ^ { 2 } + \| v \| ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u , v \rangle = { \frac { \| u + v \| ^ { 2 } - \| u - v \| ^ { 2 } } { 4 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. ( u _ { 1 } , \ldots , u _ { m } ) , ( v _ { 1 } , \ldots , v _ { m } ) \right. = \left. u _ { 1 } , v _ { 1 } \right. + \ldots + \left. u _ { m } , v _ { m } \right.
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| \cdot \| \colon U \to [ 0 , \infty )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle u + i v , w + i x \rangle _ { \mathsf { C } } = \langle u , w \rangle + \langle v , x \rangle + ( \langle v , w \rangle - \langle u , x \rangle ) i .
$$

Prove or give a counterexample: If ∥·∥ is the norm associated with an inner product on $\mathbf { R } ^ { 2 } ,$ then there exists $( x , y ) \in \mathbf { R } ^ { 2 }$ such that $\| ( x , y ) \| \neq \operatorname* { m a x } \{ | x | , | y | \}$

Suppose $p > 0$ Prove that there is an inner product on $\mathbf { R } ^ { 2 }$ such that the associated norm is given by

$$
\| ( x , y ) \| = \left( | x | ^ { p } + | y | ^ { p } \right) ^ { 1 / p }
$$

for all $( x , y ) \in \mathbf { R } ^ { 2 }$ if and only if $p = 2$

Suppose V is a real inner product space. Prove that

$$
\langle u , v \rangle = { \frac { \| u + v \| ^ { 2 } - \| u - v \| ^ { 2 } } { 4 } }
$$

for all $u , v \in V .$

Suppose V is a complex inner product space.

Prove that

$$
\langle u , v \rangle = { \frac { \| u + v \| ^ { 2 } - \| u - v \| ^ { 2 } + \| u + i v \| ^ { 2 } i - \| u - i v \| ^ { 2 } i } { 4 } }
$$

for all $u , v \in V .$

A norm on a vector space U is a function

$$
\| \cdot \| \colon U \to [ 0 , \infty )
$$

such that $\| u \| = 0$ if and only if $u = 0 , \| \alpha u \| = | \alpha | \| u \|$ for all $\alpha \in \mathbf { F }$ and all $u \in U$ , and $\| u + v \| \leq \| u \| + \| v \|$ for all $u , v \in U$ . Prove that a norm satisfying the parallelogram equality comes from an inner product (in other words, show that if $\| \cdot \|$ is a norm on U satisfying the parallelogram equality, then there is an inner product $\langle \cdot , \cdot \rangle$ on U such that $\lVert u \rVert = \langle u , u \rangle ^ { 1 / 2 }$ for all $u \in U )$

Suppose $V _ { 1 } , \dots , V _ { m }$ are inner product spaces. Show that the equation

$$
\left. ( u _ { 1 } , \ldots , u _ { m } ) , ( v _ { 1 } , \ldots , v _ { m } ) \right. = \left.

( u _ { 1 } , \ldots , u _ { m } ) , ( v _ { 1 } , \ldots , v _ { m } ) \right. = \left. u _ { 1 } , v _ { 1 } \right. + \ldots + \left. u _ { m } , v _ { m } \right.
$$

defines an inner product on $V _ { 1 } \times \cdots \times V _ { m }$

In the expression above on the right, for each $k = 1 , \ldots , m ,$ the inner product $\langle u _ { k } , v _ { k } \rangle$ denotes the inner product on $V _ { k }$ Each of the spaces $V _ { 1 } , \ldots , V _ { m }$ may have a different inner product, even though the same notation is used here.

Suppose V is a real inner product space. For $u , v , w , x \in V ,$ define

$$
\langle u + i v , w + i x \rangle _ { \mathsf { C } } = \langle u , w \rangle + \langle v , x \rangle + ( \langle v , w \rangle - \langle u , x \rangle ) i .
$$

(a) Show that $\langle \cdot , \cdot \rangle _ { \mathbf { C } }$ makes $V _ { \mathbf { C } }$ into a complex inner product space.

$$

(a) Show that $\langle \cdot , \cdot \rangle _ { \mathbf { C } }$ makes $V _ { \mathbf { C } }$ into a complex inner product space.

(b) Show that if $u , v \in V ,$ then

$$
\langle u , v \rangle _ { \mathsf { C } } = \langle u , v \rangle \quad { \mathrm { a n d } } \quad \| u + i v \| _ { \mathsf { C } } ^ { 2 } = \| u \| ^ { 2 } + \| v \| ^ { 2 } .
$$

See Exercise 8 in Section 1B for the definition of the complexification $V _ { \mathbf { C } } .$

26

27

28

29

30

24

25

---

## 第 209 页

[Source visual] LADR4e.pdf: Linear Algebra Done $R i g h t ,$ fourth edition, by Sheldon Axler
Context: $$
\begin{array} { r } { a ^ { 2 } + b ^ { 2 } = \frac { 1 } { 2 } c ^ { 2 } + 2 d ^ { 2 } . } \end{array}
$$ Section 6A Inner Products and Norms

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { a ^ { 2 } + b ^ { 2 } = \frac { 1 } { 2 } c ^ { 2 } + 2 d ^ { 2 } . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. f ( t ) , g ( t ) \right. ^ { \prime } = \left. f ^ { \prime } ( t ) , g ( t ) \right. + \left. f ( t ) , g ^ { \prime } ( t ) \right. .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\| w - \frac { 1 } { 2 } ( u + v ) \right\| ^ { 2 } = \frac { \| w - u \| ^ { 2 } + \| w - v \| ^ { 2 } } { 2 } - \frac { \| u - v \| ^ { 2 } } { 4 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| w - u \| \leq \| w - x \|
$$

Suppose u, v, $w \in V .$ Prove that

$$
\left\| w - \frac { 1 } { 2 } ( u + v ) \right\| ^ { 2 } = \frac { \| w - u \| ^ { 2 } + \| w - v \| ^ { 2 } } { 2 } - \frac { \| u - v \| ^ { 2 } } { 4 } .
$$

Suppose that E is a subset of V with the property that $u , v \in E$ implies $\textstyle { \frac { 1 } { 2 } } ( u + v ) \in E$ . Let $w \in V .$ Show that there is at most one point in E that is closest to w. In other words, show that there is at most one $u \in E$ such that

$$
\| w - u \| \leq \| w - x \|
$$

for all $x \in E$

Suppose $f , g$ are differentiable functions from R to $\mathbf { R } ^ { n } .$

(a) Show that

$$
\left. f ( t ) , g ( t ) \right. ^ { \prime } = \left. f ^ { \prime } ( t ) , g ( t ) \right. + \left. f ( t ) , g ^ { \prime } ( t ) \right. .
$$

(b) Suppose c is a positive number and $\| f ( t ) \| = c$ for every $t \in \mathbf { R }$ . Show that $\left. f ^ { \prime } ( t ) , f ( t ) \right.

Show that $\left. f ^ { \prime } ( t ) , f ( t ) \right. = 0$ for every $t \in \mathbf { R }$

(c) Interpret the result in (b) geometrically in terms of the tangent vector to a curve lying on a sphere in $\mathbf { R } ^ { n }$ centered at the origin.

A function $f \colon \mathbf { R }  \mathbf { R } ^ { n }$ is called differentiable if there exist differentiable functions $f _ { 1 } , \ldots , f _ { n }$ from R to R such that $f ( t ) = \left( f _ { 1 } ( t ) , \ldots , f _ { n } ( t ) \right)$ for each $t \in \mathbf { R }$ . Furthermore, for each $t \in \mathbf { R }$ , the derivative $f ^ { \prime } ( t ) \in \mathbf { R } ^ { n }$ is defned by $f ^ { \prime } ( t ) = \left( f _ { 1 } ^ { \prime } ( t ) , \ldots , f _ { n } ^ { \prime } ( t ) \right)$

34 Use inner products to prove Apollonius's identity: In a triangle with sides of length a, b, and c, let d be the length of the line segment from the midpoint of the side of length c to the opposite vertex. Then

$$
\begin{array} { r } { a ^ { 2 } + b ^ { 2 } = \frac { 1 } { 2 } c ^ { 2 } + 2 d ^ { 2 } . }

\end{array}
$$

Linear Algebra Done $R i g h t ,$ fourth edition, by Sheldon Axler

31

32

33

---

## 第 210 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T r = \Delta \big ( ( 1 - \| x \| ^ { 2 } ) r \big )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\Delta p = { \frac { \partial ^ { 2 } p } { \partial x _ { 1 } ^ { 2 } } } + \cdots + { \frac { \partial ^ { 2 } p } { \partial x _ { n } ^ { 2 } } } .
$$

Fix a positive integer n. The Laplacian ∆p of a twice differentiable realvalued function $p$ on $\mathbf { R } ^ { n }$ is the function on $\mathbf { R } ^ { n }$ defined by

$$
\Delta p = { \frac { \partial ^ { 2 } p } { \partial x _ { 1 } ^ { 2 } } } + \cdots + { \frac { \partial ^ { 2 } p } { \partial x _ { n } ^ { 2 } } } .
$$

The function $p$ is called harmonic if $\Delta p = 0$

A polynomial on $\mathbf { R } ^ { n }$ is a linear combination (with coefficients in R) of functions of the form $x _ { 1 } ^ { m _ { 1 } } \cdots x _ { n } ^ { m _ { n } }$ , where $m _ { 1 } , \ldots , m _ { n }$ are nonnegative integers.

Suppose q is a polynomial on Rⁿ.

Suppose q is a polynomial on Rⁿ. Prove that there exists a harmonic polynomial p on $\mathbf { R } ^ { n }$ such that $p ( x ) = q ( x )$ for every $x \in \mathbf { R } ^ { n }$ with $\| x \| = 1$

The only fact about harmonic functions that you need for this exercise is that if p is a harmonic function on $\mathbf { R } ^ { n }$ and $p ( x ) = 0$ for all $x \in \mathbf { R } ^ { n }$ with $\| x \| = 1$ , then $p = 0$

Hint: A reasonable guess is that the desired harmonic polynomial p is of the form $q + ( 1 - \| x \| ^ { 2 } ) r .$ for some polynomial r. Prove that there is a polynomial r on $\mathbf { R } ^ { n }$ such that $q + ( 1 - \| x \| ^ { 2 } ) r$ is harmonic by defining an operator T on a suitable vector space by

$$
T r = \Delta \big ( ( 1 - \| x \| ^ { 2 } ) r \big )
$$

and then showing that T is injective and hence surjective.

In realms of numbers, where the secrets lie,

A noble truth emerges from the deep,

Cauchy and Schwarz, their wisdom they apply,

An inequality for all to keep.

Two vectors, by this bond, are intertwined,

As inner products weave a gilded thread,

Their magnitude, by providence, confined,

A bound to which their destiny is wed.

Two vectors, by this bond, are intertwined,

As inner products weave a gilded thread,

Their magnitude, by providence, confined,

A bound to which their destiny is wed.

Though shadows fall, and twilight dims the day,

This inequality will stand the test,

To guide us in our quest, to light the way,

And in its truth, our understanding rest.

So sing, $\mathrm { y e }$ muses, of this noble feat,

Cauchy-Schwarz, the bound that none can beat.

—written by ChatGPT with input Shakespearean sonnet on Cauchy-Schwarz inequality

35

---

## 第 211 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \frac { 1 } { \sqrt { 2 \pi } } } , { \frac { \cos x } { \sqrt { \pi } } } , { \frac { \cos 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \cos n x } { \sqrt { \pi } } } , { \frac { \sin x } { \sqrt { \pi } } } , { \frac { \sin 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \sin n x } { \sqrt { \pi } } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle e _ { j } , e _ { k } \rangle = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f } } j = k , } \\
 { 0 } & { { \mathrm { i f } } j \neq k } \end{array} \right. }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle p , q \rangle = \int _ { - 1 } ^ { 1 } p q
$$

6B Orthonormal Bases

Orthonormal Lists and the Gram-Schmidt Procedure

6.22 definition: orthonormal

• A list of vectors is called orthonormal if each vector in the list has norm 1 and is orthogonal to all the other vectors in the list.

• In other words, a list $e _ { 1 } , \ldots , e _ { m }$ of vectors in V is orthonormal if

$$
\langle e _ { j } , e _ { k } \rangle = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f } } j = k , } \\
 { 0 } & { { \mathrm { i f } } j \neq k } \end{array} \right. }
$$

for all $j , k \in \left\{ 1 , \ldots , m \right\}$

6.23 example: orthonormal lists

(a) The standard basis of $\mathbf { F } ^ { n }$ is an orthonormal list.

(b) $\textstyle { \left( { \frac { 1 } { \sqrt { 3 } } } , { \frac { 1 } { \sqrt { 3 } } } , { \frac { 1 } { \sqrt { 3 } } } \right) } , \left( - { \frac { 1 } { \sqrt { 2 } } } , { \frac { 1 } { \sqrt { 2 } } } , 0 \right)$ is an orthonormal list in $\mathbf { F } ^ { 3 } .$

(c) $\begin{array} { r l r } {  { \Big ( \frac { 1 } { \sqrt { 3 } } , \frac { 1 } { \sqrt { 3 } } , \frac { 1 } { \sqrt { 3 } } \Big ) , \Big ( - \frac { 1 } { \sqrt { 2 } } , \frac { 1 } { \sqrt { 2 } } , 0 \Big ) , \Big ( \frac { 1 } { \sqrt { 6 } } , \frac { 1 } { \sqrt { 6 } } , - \frac { 2 } { \sqrt { 6 } } \Big ) } } \end{array}$ is an orthonormal list in $\mathbf { F } ^ { 3 } .$

(d) Suppose n is a positive integer.

Then, as Exercise 4 asks you to verify,

$$
{ \frac { 1 } { \sqrt { 2 \pi } } } , { \frac { \cos x } { \sqrt { \pi } } } , { \frac { \cos 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \cos n x } { \sqrt { \pi } } } , { \frac { \sin x } { \sqrt { \pi } } } , { \frac { \sin 2 x } { \sqrt { \pi } } } , \ldots , { \frac { \sin n x } { \sqrt { \pi } } }
$$

is an orthonormal list of vectors in $C [ - \pi , \pi ]$ , the vector space of continuous real-valued functions on $[ - \pi , \pi ]$ with inner product

$$
\langle f , g \rangle = \int _ { - \pi } ^ { \pi } f g .
$$

The orthonormal list above is often used for modeling periodic phenomena, such as tides.

(e) Suppose we make $\mathcal { P } _ { 2 } ( \mathbf { R } )$ into an inner product space using the inner product given by

$$
\langle p , q \rangle = \int _ { - 1 } ^ { 1 } p q
$$

for all $p , q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ .

The standard basis $1 , x , x ^ { 2 }$ of $\mathcal { P } _ { 2 } ( \mathbf { R } )$ is not an orthonormal list because the vectors in that list do not have norm 1. Dividing each vector by its norm gives the list $1 / \sqrt { 2 } , \sqrt { 3 / 2 } x , \sqrt { 5 / 2 } x ^ { 2 } ;$ in which each vector has norm 1, and the second vector is orthogonal to the first and third vectors. However, the first and third vectors are not orthogonal. Thus this is not an orthonormal list. Soon we will see how to construct an orthonormal list from the standard basis $1 , x , x ^ { 2 }$ (see Example 6.34).

---

## 第 212 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } e _ { 1 } + \cdots + a _ { m } e _ { m } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: The result above has the following important corollary. Proof Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list of vectors in V and $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F }$ are such that
Structured table: <table><tr><td>6.25 orthonormal lists are linearly independent</td>
</tr>
<tr><td>Every orthonormal list of vectors is linearly independent.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = \underbrace { \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { m } \rangle e _ { m } } _ { \mathrm { ~ } } + \underbrace { v - \langle v , e _ { 1 } \rangle e _ { 1 } - \dots - \langle v , e _ { m } \rangle e _ { m } } _ { \mathrm { ~ } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \| v \| ^ { 2 } = \| u \| ^ { 2 } + \| w \| ^ { 2 } } \\
 & { \qquad \geq \| u \| ^ { 2 } } \\
 & { \qquad = \left| \langle v , e _ { 1 } \rangle \right| ^ { 2 } + \cdots + \left| \langle v , e _ { m } \rangle \right| ^ { 2 } , } \end{array}
$$

[图像描述] part02_b7c8c288429c547fcc86e25db9f0b10fffe1238babfd9543dd7069d04094d8d3.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 6.25 orthonormal lists are linearly independent，正文一句话：每个规范正交向量组都是线性无关的。

Orthonormal lists are particularly easy to work with, as illustrated by the next result.



Proof Because each $e _ { k }$ has norm 1, this follows from repeated applications of the Pythagorean theorem (6.12) ■

The result above has the following important corollary.

<table><tr><td>6.25 orthonormal lists are linearly independent</td>
</tr>
<tr><td>Every orthonormal list of vectors is linearly independent.</td>
</tr>
</table>

Proof Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list of vectors in V and $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F }$ are such that

$$
a _ { 1 } e _ { 1 } + \cdots + a _ { m } e _ { m } = 0 .
$$

Then $| a _ { 1 } | ^ { 2 } + \cdots + | a _ { m } | ^ { 2 } = 0 ( { \mathrm { b y ~ } } 6 . 2 4 )$ , which means that all the $\boldsymbol { a _ { k } } ^ { \prime } \mathbf { s }$ are 0. Thus $e _ { 1 } , \ldots , e _ { m }$ is linearly independent. ■

Now we come to an important inequality.

Proof Suppose $v \in V .$ Then

$$
v = \underbrace { \langle v , e _ { 1 } \rangle e _ { 1 } + \dots + \langle v , e _ { m } \rangle e _ { m } } _ { \mathrm { ~ } } + \underbrace { v - \langle v , e _ { 1 } \rangle e _ { 1 } - \dots - \langle v , e _ { m } \rangle e _ { m } } _ { \mathrm { ~ } } .
$$

Let u and $w$ be defined as in the equation above. If $k \in \{ 1 , \ldots , m \}$ , then $\langle w , e _ { k } \rangle ~ = ~ \langle v , e _ { k } \rangle - \langle v , e _ { k } \rangle \langle e _ { k } , e _ { k } \rangle ~ = ~ 0$ This implies that $\langle w , u \rangle ~ = ~ 0$ The Pythagorean theorem now implies that

$$
\begin{array} { r l } & { \| v \| ^ { 2 } = \| u \| ^ { 2 } + \| w \| ^ { 2 } } \\
 & { \qquad \geq \| u \| ^ { 2 } } \\
 & { \qquad = \left| \langle v , e _ { 1 } \rangle \right| ^ { 2 } + \cdots + \left| \langle v , e _ { m } \rangle \right| ^ { 2 } , } \end{array}
$$

where the last line comes from 6.24.

---

## 第 213 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \left\| \left( \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } \right) \right\| = \sqrt { \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } } = 1 . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } - { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = a _ { 1 } e _ { 1 } + \cdots + a _ { n } e _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \Big \langle \Big ( \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } \Big ) , \Big ( \frac { 1 } { 2 } , \frac { 1 } { 2 } , - \frac { 1 } { 2 } , - \frac { 1 } { 2 } \Big ) \Big \rangle = \frac { 1 } { 2 } \cdot \frac { 1 } { 2 } + \frac { 1 } { 2 } \cdot \frac { 1 } { 2 } + \frac { 1 } { 2 } \cdot \Big ( - \frac { 1 } { 2 } \Big ) + \frac { 1 } { 2 } \cdot \Big ( - \frac { 1 } { 2 } \Big ) = 0 . } \end{array}
$$

The next definition introduces one of the most useful concepts in the study of inner product spaces.

6.27 definition: orthonormal basis

An orthonormal basis of V is an orthonormal list of vectors in V that is also a basis of V.

For example, the standard basis is an orthonormal basis of $\mathbf { F } ^ { n } .$

6.28 orthonormal lists of the right length are orthonormal bases

Suppose V is finite-dimensional. Then every orthonormal list of vectors in V of length dim V is an orthonormal basis of V.

Proof By 6.25, every orthonormal list of vectors in V is linearly independent. Thus every such list of the right length is a basis—see 2.38. ■

6.29 example: an orthonormal basis of $\mathbf { F } ^ { 4 }$

As mentioned above, the standard basis is an orthonormal basis of $\mathbf { F } ^ { 4 } .$ We now show that

$$
{ \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } ,

- { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } - { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) }
$$

is also an orthonormal basis of $\mathbf { F } ^ { 4 } .$

We have

$$
\begin{array} { r } { \left\| \left( \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } \right) \right\| = \sqrt { \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } + \frac { 1 } { 2 ^ { 2 } } } = 1 . } \end{array}
$$

Similarly, the other three vectors in the list above also have norm 1.

} \end{array}
$$

Similarly, the other three vectors in the list above also have norm 1.

$$
\begin{array} { r } { \Big \langle \Big ( \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } , \frac { 1 } { 2 } \Big ) , \Big ( \frac { 1 } { 2 } , \frac { 1 } { 2 } , - \frac { 1 } { 2 } , - \frac { 1 } { 2 } \Big ) \Big \rangle = \frac { 1 } { 2 } \cdot \frac { 1 } { 2 } + \frac { 1 } { 2 } \cdot \frac { 1 } { 2 } + \frac { 1 } { 2 } \cdot \Big ( - \frac { 1 } { 2 } \Big ) + \frac { 1 } { 2 } \cdot \Big ( - \frac { 1 } { 2 } \Big ) = 0 . } \end{array}
$$

Similarly, the inner product of any two distinct vectors in the list above also equals 0.

Thus the list above is orthonormal. Because we have an orthonormal list of length four in the four-dimensional vector space $\mathbf { F } ^ { 4 } ,$ this list is an orthonormal basis of $\mathbf { F } ^ { 4 }$ (by 6.28).

In general, given a basis $e _ { 1 } , \ldots , e _ { n }$ of V and a vector $v \in V ,$ we know that there is some choice of scalars $a _ { 1 } , \ldots , a _ { n } \in \mathbf { F }$ such that

$$
v = a _ { 1 } e _ { 1 } + \cdots + a _ { n } e _ { n } .
$$

Computing the numbers $a _ { 1 } , \ldots , a _ { n }$ that satisfy the equation above can be a long computation for an arbitrary basis of V. The next result shows, however, that this is easy for an orthonormal basis—just take $a _ { k } = \langle v , e _ { k } \rangle$

---

## 第 214 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } - { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = a _ { 1 } e _ { 1 } + \cdots + a _ { n } e _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
7 { \Big ( } { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } { \Big ) } - 4 { \Big ( } { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } { \Big ) } + { \Big ( } { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } { \Big ) } +

Notice how the next result makes each inner product space of dimension n behave like $\mathbf { F } ^ { n } ,$ with the role of the coordinates of a vector in $\mathbf { F } ^ { n }$ played by $\langle v , e _ { 1 } \rangle , \ldots , \langle v , e _ { n } \rangle$

The formula below for ∥v| is called Parseval's identity. It was published in 1799 in the context of Fourier series.



Proof Because $e _ { 1 } , \ldots , e _ { n }$ is a basis of V, there exist scalars $a _ { 1 } , \ldots , a _ { n }$ such that

$$
v = a _ { 1 } e _ { 1 } + \cdots + a _ { n } e _ { n } .
$$

Because $e _ { 1 } , \ldots , e _ { n }$ is orthonormal, taking the inner product of both sides of this equation with $e _ { k }$ gives $\langle v , e _ { k } \rangle = a _ { k }$ . Thus (a) holds.

Now (b) follows immediately from (a) and 6.24.

Take the inner product of u with each side of (a) and then get (c) by using conjugate linearity [6.6(d) and 6.6(e)] in the second slot of the inner product.

| 6.31 example: finding coeffcients for a linear combination

Suppose we want to write the vector $( 1 , 2 , 4 , 7 ) \in \mathbf { F } ^ { 4 }$ as a linear combination of the orthonormal basis

$$
{ \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } { \textstyle { \frac { 1 } { 2 } } } , - { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) } , { \Big ( } - { \textstyle { \frac { 1 } { 2 } } } , { \frac { 1 } { 2 } } , - { \frac { 1 } { 2 } } , { \frac { 1 } { 2 } } { \Big ) }
$$

of $\mathbf { F } ^ { 4 }$ from Example 6.29.

Instead of solving a system of four linear equations in four unknowns, as typically would be required if we were working with a nonorthonormal basis, we simply evaluate four inner products and use 6.30(a), getting that (1, 2, 4,7) equals

$$
7 { \Big ( } { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } { \Big ) } - 4 { \Big ( } { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } { \Big ) } + { \Big ( } { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } { \Big ) } + 2 { \Big ( } - { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } , - { \textstyle \frac { 1 } { 2 } } , { \textstyle \frac { 1 } { 2 } } { \Big ) } .
$$

Now that we understand the usefulness of orthonormal bases, how do we go about finding them?

$$

Now that we understand the usefulness of orthonormal bases, how do we go about finding them? For example, does $\mathcal { P } _ { m } ( \mathbf { R } )$ with inner product as in 6.3(c) have an orthonormal basis? The next result will lead to answers to these questions.

The algorithm used in the next proof is called the Gram-Schmidt procedure. It gives a method for turning a linearly independent list into an orthonormal list with the same span as the original list.

Jørgen Gram (1850–1916) and Erhard Schmidt (1876–1959) popularized this algorithm that constructs orthonormal lists.

---

## 第 215 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \langle e _ { k } , e _ { j } \rangle = \displaystyle \frac { 1 } { \| f _ { k } \| \| f _ { j } \| } \langle f _ { k } , f _ { j } \rangle } \\ { = \displaystyle \frac { 1 } { \| f _ { k } \| \| f _ { j } \| } \Big \langle v _ { k } - \frac { \langle v _ { k } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } - \cdots - \frac { \langle v _ { k } , f _ { k - 1 } \rangle } { \| f _ { k - 1 } \| ^ { 2 } } f _ { k - 1 } , f _ { j } \Big \rangle } \\ { = \displayst

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k - 1 } ) = \operatorname { s p a n } ( e _ { 1 } , \ldots , e _ { k - 1 } ) .\tag{6.33}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) \subseteq \operatorname { s p a n } ( e _ { 1 } , \ldots , e _ { k } ) .
$$

Proof We will show by induction on $k$ that the desired conclusion holds. To get started with $k = 1$ , note that because $e _ { 1 } = f _ { 1 } / \| f _ { 1 } \|$ , we have $\| e _ { 1 } \| = 1$ ; also, span $( v _ { 1 } ) = \operatorname { s p a n } ( e _ { 1 } )$ because $e _ { 1 }$ is a nonzero multiple of $v _ { 1 }$

Suppose $1 < k \leq$ m and the list $e _ { 1 } , \ldots , e _ { k - 1 }$ generated by 6.32 is an orthonormal list such that

$$
\operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k - 1 } ) = \operatorname { s p a n } ( e _ { 1 } , \ldots , e _ { k - 1 } ) .\tag{6.33}
$$

Because $v _ { 1 } , \dots , v _ { m }$ is linearly independent, we have $v _ { k } \notin$ span $( v _ { 1 } , \ldots , v _ { k - 1 } )$ . Thus $v _ { k } \notin$ span $( e _ { 1 } , \ldots , e _ { k - 1 } ) = { \mathrm { s p a n } } ( f _ { 1 } , \ldots , f _ { k - 1 } )$ , which implies that $f _ { k } \neq 0$ .

Hence we are not dividing by 0 in the definition of $e _ { k }$ given in 6.32. Dividing a vector by its norm produces a new vector with norm 1; thus $\| e _ { k } \| = 1$

Let $j \in \{ 1 , \ldots , k - 1 \}$ . Then

$$
\begin{array} { l } { \langle e _ { k } , e _ { j } \rangle = \displaystyle \frac { 1 } { \| f _ { k } \| \| f _ { j } \| } \langle f _ { k } , f _ { j } \rangle } \\
 { = \displaystyle \frac { 1 } { \| f _ { k } \| \| f _ { j } \| } \Big \langle v _ { k } - \frac { \langle v _ { k } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } - \cdots - \frac { \langle v _ { k } , f _ { k - 1 } \rangle } { \| f _ { k - 1 } \| ^ { 2 } } f _ { k - 1 } , f _ { j } \Big \rangle } \\
 { = \displaystyle \frac { 1 } { \| f _ { k } \| \| f _ { j } \| } \big ( \langle v _ { k } , f _ { j } \rangle - \langle v _ { k } , f _ { j } \rangle \big ) } \\
 { = 0 . }

\end{array}
$$

Thus $e _ { 1 } , \ldots , e _ { k }$ is an orthonormal list.

From the definition of $e _ { k }$ given in 6.32, we see that $v _ { k } \in \mathfrak { s p a n } ( e _ { 1 } , \ldots , e _ { k } )$ Combining this information with 6.33 shows that

$$
\operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { k } ) \subseteq \operatorname { s p a n } ( e _ { 1 } , \ldots , e _ { k } ) .
$$

Both lists above are linearly independent (the $v ^ { \circ } \mathbf { s }$ by hypothesis, and the $e \mathrm { { : } } s$ by orthonormality and 6.25). Thus both subspaces above have dimension $k ,$ and hence they are equal, completing the induction step and thus completing the proof. ■

---

## 第 216 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
f _ { 2 } = v _ { 2 } - \frac { \langle v _ { 2 } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } = x - \frac { \langle x , 1 \rangle } { \| f _ { 1 } \| ^ { 2 } } = x ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| f _ { 3 } \| ^ { 2 } = \int _ { - 1 } ^ { 1 } \left( t ^ { 2 } - { \frac { 1 } { 3 } } \right) ^ { 2 } d t = \int _ { - 1 } ^ { 1 } \left( t ^ { 4 } - { \frac { 2 } { 3 } } t ^ { 2 } + { \frac { 1 } { 9 } } \right) d t = { \frac { 8 } { 4 5 } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle p , q \rangle = \int _ { - 1 } ^ { 1 } p q
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
f _ { 3 } = v _ { 3 } - \frac { \langle v _ { 3 } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } - \frac { \langle v _ { 3 } , f _ { 2 } \rangle } { \| f _ { 2 } \| ^ { 2 } } f _ { 2 } = x ^ { 2 } - \textstyle \frac { 1 } { 2 } \langle x ^ { 2 } , 1 \rangle - \frac { 3 } { 2 } \langle x ^ { 2 } , x \rangle x = x ^ { 2 } - \frac { 1 } { 3 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \sqrt { \textstyle { \frac { 1 } { 2 } } } } , { \sqrt { \textstyle { \frac { 3 } { 2 } } } } x , { \sqrt { \textstyle { \frac { 4 5 } { 8 } } } } { \bigl ( } x ^ { 2 } - { \textstyle { \frac { 1 } { 3 } } } { \bigr ) } .
$$

6.34 example: an orthonormal basis of $\mathcal { P } _ { 2 } ( \mathbf { R } )$

Suppose we make $\mathcal { P } _ { 2 } ( \mathbf { R } )$ into an inner product space using the inner product given by

$$
\langle p , q \rangle = \int _ { - 1 } ^ { 1 } p q
$$

for all $p , q \in \mathcal { P } _ { 2 } ( \mathbf { R } )$ . We know that $1 , x , x ^ { 2 }$ is a basis of $\mathcal { P } _ { 2 } ( \mathbf { R } )$ , but it is not an orthonormal basis. We will find an orthonormal basis of $\mathcal { P } _ { 2 } ( \mathbf { R } )$ by applying the Gram-Schmidt procedure with $v _ { 1 } = 1 , v _ { 2 } = x .$ and $v _ { 3 } = x ^ { 2 } .$

To get started, take $f _ { 1 } = v _ { 1 } = 1$ . Thus $\begin{array} { r } { \| f _ { 1 } \| ^ { 2 } = \int _ { - 1 } ^ { 1 } 1 = 2 } \end{array}$ .

Thus $\begin{array} { r } { \| f _ { 1 } \| ^ { 2 } = \int _ { - 1 } ^ { 1 } 1 = 2 } \end{array}$ . Hence the formula in 6.32 tells us that

$$
f _ { 2 } = v _ { 2 } - \frac { \langle v _ { 2 } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } = x - \frac { \langle x , 1 \rangle } { \| f _ { 1 } \| ^ { 2 } } = x ,
$$

where the last equality holds because $\begin{array} { r } { \langle x , 1 \rangle = \int _ { - 1 } ^ { 1 } t d t = 0 . } \end{array}$

The formula above for $f _ { 2 }$ implies that $\begin{array} { r } { \| f _ { 2 } \| ^ { 2 } = \int _ { - 1 } ^ { 1 } t ^ { 2 } d t = \frac { 2 } { 3 } } \end{array}$ .

Now the formula in 6.32 tells us that

$$
f _ { 3 } = v _ { 3 } - \frac { \langle v _ { 3 } , f _ { 1 } \rangle } { \| f _ { 1 } \| ^ { 2 } } f _ { 1 } - \frac { \langle v _ { 3 } , f _ { 2 } \rangle } { \| f _ { 2 } \| ^ { 2 } } f _ { 2 } = x ^ { 2 } - \textstyle \frac { 1 } { 2 } \langle x ^ { 2 } , 1 \rangle - \frac { 3 } { 2 } \langle x ^ { 2 } , x \rangle x = x ^ { 2 } - \frac { 1 } { 3 } .
$$

The formula above for $f _ { 3 }$ implies that

$$
\| f _ { 3 } \| ^ { 2 } = \int _ { - 1 } ^ { 1 } \left( t ^ { 2 } - { \frac { 1 } { 3 } } \right) ^ { 2 } d t = \int _ { - 1 } ^ { 1 } \left( t ^ { 4 } - { \frac { 2 } { 3 } } t ^ { 2 } + { \frac { 1 } { 9 } } \right) d t = { \frac { 8 } { 4 5 } } .

$$

Now dividing each of $f _ { 1 } , f _ { 2 } , f _ { 3 }$ by its norm gives us the orthonormal list

$$
{ \sqrt { \textstyle { \frac { 1 } { 2 } } } } , { \sqrt { \textstyle { \frac { 3 } { 2 } } } } x , { \sqrt { \textstyle { \frac { 4 5 } { 8 } } } } { \bigl ( } x ^ { 2 } - { \textstyle { \frac { 1 } { 3 } } } { \bigr ) } .
$$

The orthonormal list above has length three, which is the dimension of $\mathcal { P } _ { 2 } ( \mathbf { R } )$ Hence this orthonormal list is an orthonormal basis of $\mathcal { P } _ { 2 } ( \mathbf { R } )$ [by 6.28].

Now we can answer the question about the existence of orthonormal bases.

6.35 existence of orthonormal basis

Every finite-dimensional inner product space has an orthonormal basis.

Proof Suppose V is finite-dimensional. Choose a basis of V. Apply the Gram– Schmidt procedure (6.32) to it, producing an orthonormal list of length dim V. By 6.28, this orthonormal list is an orthonormal basis of V. ■

Sometimes we need to know not only that an orthonormal basis exists, but also that every orthonormal list can be extended to an orthonormal basis. In the next corollary, the Gram-Schmidt procedure shows that such an extension is always possible.

---

## 第 217 页

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler Proof Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list of vectors in V. Then $e _ { 1 } , \ldots , e _ { m }$ is linearly independent (by 6.25). Hence this list can be extended to a basis $e _ { 1 } , \ldots , e _ { m } , v _ { 1 } , \ldots , v _ { n }$ of V (see 2.32). Now apply the Gram-Schmidt procedure (6.32) to $e _ { 1 } , \ldots , e _ { m } , v _ { 1 } , \ldots , v _ { n }$ , producing an orthonormal list
Structured table: <table><tr><td>6.36 every orthonormal list extends to an orthonormal basis</td>
</tr>
<tr><td>Suppose V is finite-dimensional. Then every orthonormal list of vectors in V can be extended to an orthonormal basis of V.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } ) = \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( { \begin{array} { c c c } { * } & { } & { * } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { * } \end{array} } \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
e _ { 1 } , \ldots , e _ { m } , f _ { 1 } , \ldots , f _ { n } ;
$$

[图像描述] part02_62ab665b0ff911e0938d9b759a43a46662a9341446e7cf60115f584df5f9554a.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 6.36 every orthonormal list extends to an orthonormal basis，正文为：设 V 有限维，则 V 中每个规范正交向量组都可扩充为 V 的一个规范正交基。

<table><tr><td>6.36 every orthonormal list extends to an orthonormal basis</td>
</tr>
<tr><td>Suppose V is finite-dimensional. Then every orthonormal list of vectors in V can be extended to an orthonormal basis of V.</td>
</tr>
</table>

Proof Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal list of vectors in V. Then $e _ { 1 } , \ldots , e _ { m }$ is linearly independent (by 6.25). Hence this list can be extended to a basis $e _ { 1 } , \ldots , e _ { m } , v _ { 1 } , \ldots , v _ { n }$ of V (see 2.32). Now apply the Gram-Schmidt procedure (6.32) to $e _ { 1 } , \ldots , e _ { m } , v _ { 1 } , \ldots , v _ { n }$ , producing an orthonormal list

$$
e _ { 1 } , \ldots , e _ { m } , f _ { 1 } , \ldots , f _ { n } ;
$$

here the formula given by the Gram-Schmidt procedure leaves the first m vectors unchanged because they are already orthonormal. The list above is an orthonormal basis of V by 6.28.

The list above is an orthonormal basis of V by 6.28. ■

Recall that a matrix is called upper triangular if it looks like this:

$$
\left( { \begin{array} { c c c } { * } & { } & { * } \\
 { } & { \ddots } & { } \\
 { 0 } & { } & { * } \end{array} } \right) ,
$$

where the 0 in the matrix above indicates that all entries below the diagonal equal 0, and asterisks are used to denote entries on and above the diagonal.

In the last chapter, we gave a necessary and sufficient condition for an operator to have an upper-triangular matrix with respect to some basis (see 5.44). Now that we are dealing with inner product spaces, we would like to know whether there exists an orthonormal basis with respect to which we have an upper-triangular matrix. The next result shows that the condition for an operator to have an uppertriangular matrix with respect to some orthonormal basis is the same as the condition to have an upper-triangular matrix with respect to an arbitrary basis.

The next result shows that the condition for an operator to have an uppertriangular matrix with respect to some orthonormal basis is the same as the condition to have an upper-triangular matrix with respect to an arbitrary basis.

6.37 upper-triangular matrix with respect to some orthonormal basis

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ Then T has an uppertriangular matrix with respect to some orthonormal basis of V if and only if the minimal polynomial of T equals $( z - \lambda _ { 1 } ) \cdots ( z - \lambda _ { m } )$ for some $\lambda _ { 1 } , \ldots , \lambda _ { m } \in \mathbf { F } .$

Proof Suppose T has an upper-triangular matrix with respect to some basis $v _ { 1 } , \ldots , v _ { n }$ of V. Thus span $( v _ { 1 } , \ldots , v _ { k } )$ is invariant under T for each $k = 1 , \dots , n$ (see 5.39).

Apply the Gram-Schmidt procedure to $v _ { 1 } , \ldots , v _ { n }$ , producing an orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ of V. Because

$$
\operatorname { s p a n } ( e _ { 1 } , \dots , e _ { k } ) = \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k } )
$$

for each k (see 6.32), we conclude that span $( e _ { 1 } , \ldots , e _ { k } )$ is invariant under T for each $k = 1 , \dots , n$ . Thus, by 5.39, T has an upper-triangular matrix with respect to the orthonormal basis $e _ { 1 } , \ldots , e _ { n }$ . Now use 5.44 to complete the proof. ■

---

## 第 218 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( z ) = \langle z , w \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( p ) = \int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = 2 z _ { 1 } - 5 z _ { 2 } + z _ { 3 }
$$

For complex vector spaces, the next result is an important application of the result above. See Exercise 20 for a ver-

Issai Schur (1875–1941) published a proof of the next result in 1909.

sion of Schur's theorem that applies simultaneously to more than one operator.



Every operator on a finite-dimensional complex inner product space has an upper-triangular matrix with respect to some orthonormal basis.

Proof The desired result follows from the second version of the fundamental theorem of algebra (4.13) and 6.37. ■

Linear Functionals on Inner Product Spaces

Because linear maps into the scalar field F play a special role, we defined a special name for them and their vector space in Section 3F. Those definitions are repeated below in case you skipped Section 3F.

6.39 definition: linear functional, dual space, $V ^ { \prime }$

• A linear functional on V is a linear map from V to F.

• The dual space of V, denoted by V', is the vector space of all linear functionals on V. In other words, $V ^ { \prime } = \mathcal { L } ( V , \mathbf { F } )$

6.40 example: linear functional on $\mathbf { F } ^ { 3 }$

The function $\varphi : \mathbf { F } ^ { 3 }  \mathbf { F }$ defined by

$$
\varphi ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = 2 z _ { 1 } - 5 z _ { 2 } + z _ { 3 }
$$

is a linear functional on $\mathbf { F } ^ { 3 } .$ We could write this linear functional in the form

$$
\varphi ( z ) = \langle z , w \rangle
$$

for every $z \in \mathbf { F } ^ { 3 } ,$ where $w = ( 2 , - 5 , 1 )$

6.41 example: linear functional on $\mathcal { P } _ { 5 } ( \mathbf { R } )$

The function $\varphi \colon { \mathcal { P } } _ { 5 } ( \mathbf { R } )  \mathbf { R }$ defined by

$$
\varphi ( p ) = \int _ { - 1 } ^ { 1 } p ( t ) { \bigl ( } \cos ( \pi t ) { \bigr ) } d t
$$

is a linear functional on $\mathcal { P } _ { 5 } ( \mathbf { R } )$

---

## 第 219 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = { \overline { { \varphi ( e _ { 1 } ) } } } e _ { 1 } + \cdots + { \overline { { \varphi ( e _ { n } ) } } } e _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\int _ { - 1 } ^ { 1 } p ( t ) \left( \cos ( \pi t ) \right) d t = \langle p , q \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( u ) = \langle u , v _ { 1 } \rangle = \langle u , v _ { 2 } \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \varphi ( u ) = \varphi \big ( \langle u , e _ { 1 } \rangle e _ { 1 } + \cdots + \langle u , e _ { n } \rangle e _ { n } \big ) } \\
 { \qquad = \langle u , e _ { 1 } \rangle \varphi ( e _ { 1 } ) + \cdots + \langle u , e _ { n } \rangle \varphi ( e _ { n } ) } \\
 { \qquad = \left. u , \overline { { \varphi ( e _ { 1 } ) } } e _ { 1 } + \cdots + \overline { { \varphi ( e _ { n } ) } } e _ { n } \right. } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = \langle u , v _ { 1 } \rangle - \langle u , v _ { 2 } \rangle = \langle u , v _ { 1 } - v _ { 2 } \rangle
$$

If $v \in V ,$ then the map that sends u to $\langle u , v \rangle$ is a linear functional on V. The next result states that every linear functional on V is of this form. For example, we can take $v = ( 2 , - 5 , 1 )$ in Example 6.40.

The next result is named in honor of Frigyes Riesz (1880–1956), who proved several theorems early in the twentieth century that look very much like the result below.

Suppose we make the vector space $\mathcal { P } _ { 5 } ( \mathbf { R } )$ into an inner product space by defining $\textstyle \langle p , q \rangle = \int _ { - 1 } ^ { 1 } p q$ Let $\varphi$ be as in Example 6.41. It is not obvious that there exists $q \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ such that

$$
\int _ { - 1 } ^ { 1 } p ( t ) \left( \cos ( \pi t ) \right) d t = \langle p , q \rangle
$$

for every $p \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ [we cannot take $q ( t ) = \cos ( \pi t )$ because that choice of $q$ is not an element of $\mathcal { P } _ { 5 } ( { \bf R } ) ]$ .

The next result tells us the somewhat surprising result that there indeed exists a polynomial $q \in \mathcal { P } _ { 5 } ( \mathbf { R } )$ such that the equation above holds for all $p \in \mathcal { P } _ { 5 } ( \mathbf { R } )$



Proof First we show that there exists a vector $v \in V$ such that $\varphi ( u ) = \langle u , v \rangle$ for every $u \in V .$ Let $e _ { 1 } , \ldots , e _ { n }$ be an orthonormal basis of V. Then

$$
\begin{array} { l } { \varphi ( u ) = \varphi \big ( \langle u , e _ { 1 } \rangle e _ { 1 } + \cdots + \langle u , e _ { n } \rangle e _ { n } \big ) } \\
 { \qquad = \langle u , e _ { 1 } \rangle \varphi ( e _ { 1 } ) + \cdots + \langle u , e _ { n } \rangle \varphi ( e _ { n } ) } \\
 { \qquad = \left. u , \overline { { \varphi ( e _ { 1 } ) } } e _ { 1 } + \cdots + \overline { { \varphi ( e _ { n } ) } } e _ { n } \right. } \end{array}
$$

for every $u \in V ,$ where the first equality comes from 6.30(a).

\end{array}
$$

for every $u \in V ,$ where the first equality comes from 6.30(a). Thus setting

6.43

$$
v = { \overline { { \varphi ( e _ { 1 } ) } } } e _ { 1 } + \cdots + { \overline { { \varphi ( e _ { n } ) } } } e _ { n } ,
$$

we have $\varphi ( u ) = \langle u , v \rangle$ for every $u \in V ,$ as desired.

Now we prove that only one vector $v \in V$ has the desired behavior. Suppose $v _ { 1 } , v _ { 2 } \in V$ are such that

$$
\varphi ( u ) = \langle u , v _ { 1 } \rangle = \langle u , v _ { 2 } \rangle
$$

for every $u \in V .$ Then

$$
0 = \langle u , v _ { 1 } \rangle - \langle u , v _ { 2 } \rangle = \langle u , v _ { 1 } - v _ { 2 } \rangle
$$

for every $u \in V .$ Taking $u = v _ { 1 } - v _ { 2 }$ shows that $v _ { 1 } - v _ { 2 } = 0$ . Thus $\ v _ { 1 } = \ v _ { 2 }$ completing the proof of the uniqueness part of the result. ■
