# LADR4e

> 来源文件：`LADR4e.pdf` ｜ 索引版本：version-3 ｜ 第 6/6 部分

---

## 第 357 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) = x _ { 1 } ^ { 2 } - 4 x _ { 1 } x _ { 2 } + 8 x _ { 1 } x _ { 3 } - 3 x _ { 3 } ^ { 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \begin{array} { r l } { q ( x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } ) = \rho ( x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } , x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } ) } & { } \\
 { \quad } & { = \displaystyle \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } x _ { j } x _ { k } \rho ( e _ { j } , e _ { k } ) } \\
 & { = \lambda _ { 1 } x _ { 1 } ^ { 2 } + \dots + \lambda _ { n } x _ { n } ^ { 2 } , } \end{array} }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho \big ( ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) , ( y _ { 1 } , y _ { 2 } , y _ { 3 } ) \big ) = x _ { 1 } y _ { 1 } - 2 x _ { 1 } y _ { 2 } - 2 x _ { 2 } y _ { 1 } + 4 x _ { 1 } y _ { 3 } + 4 x _ { 3 } y _ { 1 } - 3 x _ { 3 } y _ { 3 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho ( e _ { j } , e _ { k } ) = { \left\{ \begin{array} { l l } { \lambda _ { j } } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k } \end{array} \right. }
$$

Suppose $q$ is the quadratic form on $\mathbf { R } ^ { 3 }$ given by the formula

$$
q ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) = x _ { 1 } ^ { 2 } - 4 x _ { 1 } x _ { 2 } + 8 x _ { 1 } x _ { 3 } - 3 x _ { 3 } ^ { 2 } .
$$

A bilinear form $\beta$ on $\mathbf { R } ^ { 3 }$ such that $q = q _ { \beta }$ is given by Example 9.19, but this bilinear form is not symmetric, as promised by 9.21(b).

However, the bilinear form $\rho$ on $\mathbf { R } ^ { 3 }$ defined by

$$
\rho \big ( ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) , ( y _ { 1 } , y _ { 2 } , y _ { 3 } ) \big ) = x _ { 1 } y _ { 1 } - 2 x _ { 1 } y _ { 2 } - 2 x _ { 2 } y _ { 1 } + 4 x _ { 1 } y _ { 3 } + 4 x _ { 3 } y _ { 1 } - 3 x _ { 3 } y _ { 3 }
$$

is symmetric and satisfies $q = q _ { \rho } .$

The next result states that for each quadratic form we can choose a basis such that the quadratic form looks like a weighted sum of squares of the coordinates, meaning that there are no cross terms of the form $x _ { j } x _ { k }$ with $j \neq k$



(a) There exists a symmetric bilinear form $\rho$ on V such that $q = q _ { \rho }$ (by 9.21). Now there exists a basis $e _ { 1 } , \ldots , e _ { n }$ of V such that $\mathcal { M } ( \rho , ( e _ { 1 } , \ldots , \dot { e _ { n } } ) )$ is a diagonal matrix (by 9.12). Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ denote the entries on the diagonal of this matrix.

Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ denote the entries on the diagonal of this matrix. Thus

$$
\rho ( e _ { j } , e _ { k } ) = { \left\{ \begin{array} { l l } { \lambda _ { j } } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k } \end{array} \right. }
$$

for all $j , k \in \{ 1 , \ldots , n \} .

$$

for all $j , k \in \{ 1 , \ldots , n \} . \ \mathrm { I f } \ x _ { 1 } , \ldots , x _ { n } \in \mathbf { F } ,$ then

$$
{ \begin{array} { r l } { q ( x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } ) = \rho ( x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } , x _ { 1 } e _ { 1 } + \dots + x _ { n } e _ { n } ) } & { } \\
 { \quad } & { = \displaystyle \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { n } x _ { j } x _ { k } \rho ( e _ { j } , e _ { k } ) } \\
 & { = \lambda _ { 1 } x _ { 1 } ^ { 2 } + \dots + \lambda _ { n } x _ { n } ^ { 2 } , } \end{array} }
$$

(b) Suppose F = R and V is an inner product space. Then 9.13 tells us that the basis in (a) can be chosen to be an orthonormal basis of V. ■

---

## 第 358 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ v \in V : \rho ( v , v ) = 0 \}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( p , q ) = \int _ { 0 } ^ { 1 } p q ^ { \prime } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , v ) = \langle u , T v \rangle
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( u , v ) = \varphi _ { 1 } ( u ) \cdot \tau _ { 1 } ( v ) + \cdots + \varphi _ { n } ( u ) \cdot \tau _ { n } ( v )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( x , y ) = c x y
$$

Exercises 9A

1 Prove that if $\beta$ is a bilinear form on $\mathbf { F } ,$ then there exists $c \in \mathbf { F }$ such that

$$
\beta ( x , y ) = c x y
$$

for all $x , y \in \mathbf { F } .$

2 Let n = dim V. Suppose $\beta$ is a bilinear form on V. Prove that there exist $\varphi _ { 1 } , \ldots , \varphi _ { n } , \tau _ { 1 } , \ldots , \tau _ { n } \in V ^ { \prime }$ such that

$$
\beta ( u , v ) = \varphi _ { 1 } ( u ) \cdot \tau _ { 1 } ( v ) + \cdots + \varphi _ { n } ( u ) \cdot \tau _ { n } ( v )
$$

for all $u , v \in V .$

This exercise shows that if n = dim V, then every bilinear form on V is of the form given by the last bullet point of Example 9.2.

Suppose $\beta \colon V \times V  \mathbf { F }$ is a bilinear form on V and also is a linear functional on $V \times V .$ Prove that $\beta = 0$

4 Suppose V is a real inner product space and $\beta$ is a bilinear form on V. Show that there exists a unique operator $T \in { \mathcal { L } } ( V )$ such that

$$
\beta ( u , v ) = \langle u , T v \rangle
$$

for all $u , v \in V .$

This exercise states that if V is a real inner product space, then every bilinear form on V is of the form given by the third bullet point in 9.2.

Suppose $\beta$ is a bilinear form on a real inner product space V and T is the unique operator on V such that $\beta ( u , v ) \ = \ \langle u , T v \rangle$ for all $u , v \in V$ (see Exercise 4). Show that $\beta$ is an inner product on V if and only if T is an invertible positive operator on V.

6 Prove or give a counterexample: If $\rho$ is a symmetric bilinear form on $V ,$ then

$$
\{ v \in V : \rho ( v , v ) = 0 \}
$$

is a subspace of $V .$

7 Explain why the proof of 9.13 (diagonalization of a symmetric bilinear form by an orthonormal basis on a real inner product space) fails if the hypothesis that $\mathbf { F } = \mathbf { R }$ is dropped.

8 Find formulas for dim $V _ { \mathrm { s y m } } ^ { ( 2 ) }$ and dim $V _ { \mathrm { a l t } } ^ { ( 2 ) }$ in terms of dim V.

9 Suppose that n is a positive integer and $V = \left\{ p \in { \mathcal { P } } _ { n } ( \mathbf { R } ) : p ( 0 ) = p ( 1 ) \right\}$ Define $\alpha \colon V \times V  \mathbf { R }$ by

$$
\alpha ( p , q ) = \int _ { 0 } ^ { 1 } p q ^ { \prime } .
$$

Show that α is an alternating bilinear form on $V .$

5

3

---

## 第 359 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\rho ( p , q ) = \int _ { 0 } ^ { 1 } p q ^ { \prime \prime } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = \{ p \in { \mathcal { P } } _ { n } ( \mathbf { R } ) : p ( 0 ) = p ( 1 ) { \mathrm { ~ a n d ~ } } p ^ { \prime } ( 0 ) = p ^ { \prime } ( 1 ) \} .
$$

Suppose that n is a positive integer and

$$
V = \{ p \in { \mathcal { P } } _ { n } ( \mathbf { R } ) : p ( 0 ) = p ( 1 ) { \mathrm { ~ a n d ~ } } p ^ { \prime } ( 0 ) = p ^ { \prime } ( 1 ) \} .
$$

Define $\rho \colon V \times V  \mathbf { R }$ by

$$
\rho ( p , q ) = \int _ { 0 } ^ { 1 } p q ^ { \prime \prime } .
$$

Show that $\rho$ is a symmetric bilinear form on $V .$

10

---

## 第 360 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( T _ { 1 } , \ldots , T _ { m } ) = \mathrm { t r } ( T _ { 1 } \cdots T _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \beta ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) = \alpha ( v _ { 1 } , v _ { 2 } ) \rho ( v _ { 3 } , v _ { 4 } ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V ^ { m } = \underbrace { V \times \cdots \times V } _ { m { \mathrm { t i m e s } } } .
$$

9B Alternating Multilinear Forms

Multilinear Forms

9.24 definition: $V ^ { m }$

For m a positive integer, define $V ^ { m }$ by

$$
V ^ { m } = \underbrace { V \times \cdots \times V } _ { m { \mathrm { t i m e s } } } .
$$

Now we can define m-linear forms as a generalization of the bilinear forms that we discussed in the previous section.



In the definition above, the expression $\beta ( u _ { 1 } , \ldots , u _ { k - 1 } , v , u _ { k + 1 } , \ldots , u _ { m } )$ means $\beta ( v , u _ { 2 } , \ldots , u _ { m } ) { \mathrm { ~ i f ~ } } k = 1$ and means $\beta ( u _ { 1 } , \dots , u _ { m - 1 } , v )$ if $k = m$

A 1-linear form on V is a linear functional on V. A 2-linear form on $V$ is a bilinear form on V. You can verify that with the usual addition and scalar multiplication of functions, $V ^ { ( m ) }$ is a vector space.

9.26 example: m-linear forms

• Suppose α, $\rho \in V ^ { ( 2 ) } .$ Define a function $\beta \colon V ^ { 4 } \to \mathbf { F }$ by

$$
\begin{array} { r } { \beta ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) = \alpha ( v _ { 1 } , v _ { 2 } ) \rho ( v _ { 3 } , v _ { 4 } ) . } \end{array}
$$

Then $\beta \in V ^ { ( 4 ) } .$

• Define $\beta \colon \left( { \mathcal { L } } ( V ) \right) ^ { m } \to \mathbf { F }$ by

$$
\beta ( T _ { 1 } , \ldots , T _ { m } ) = \mathrm { t r } ( T _ { 1 } \cdots T _ { m } ) .
$$

Then $\beta$ is an m-linear form on ${ \mathcal { L } } ( V )$

---

## 第 361 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \displaystyle \alpha ( v _ { 1 } , \dots , v _ { m } ) = \alpha \bigg ( v _ { 1 } , \dots , v _ { k - 1 } , \sum _ { j = 1 } ^ { k - 1 } b _ { j } v _ { j } , v _ { k + 1 } , \dots , v _ { m } \bigg ) } \\
 { = \displaystyle \sum _ { j = 1 } ^ { k - 1 } b _ { j } \alpha ( v _ { 1 } , \dots , v _ { k - 1 } , v _ { j } , v _ { k + 1 } , \dots , v _ { m } ) } \\
 { = 0 . } \end{array}
$$

Alternating multilinear forms, which we now define, play an important role as we head toward defining determinants.



You should verify that $V _ { \mathrm { a l t } } ^ { ( m ) }$ is a subspace of $V ^ { ( m ) } ,$ See Example 9.15 for examples of alternating 2-linear forms. See Exercise 2 for an example of an alternating 3-linear form.

The next result tells us that if a linearly dependent list is input to an alternating multilinear form, then the output equals 0.

Proof Suppose $v _ { 1 } , \dots , v _ { m }$ is a linearly dependent list in V. By the linear dependence lemma (2.19), some $v _ { k }$ is a linear combination of $v _ { 1 } , \ldots , v _ { k - 1 }$ . Thus there exist $b _ { 1 } , \ldots , b _ { k - 1 }$ such that $v _ { k } = b _ { 1 } v _ { 1 } + \cdots + b _ { k - 1 } v _ { k - 1 }$ . Now

$$
\begin{array} { l } { \displaystyle \alpha ( v _ { 1 } , \dots , v _ { m } ) = \alpha \bigg ( v _ { 1 } , \dots , v _ { k - 1 } , \sum _ { j = 1 } ^ { k - 1 } b _ { j } v _ { j } , v _ { k + 1 } , \dots , v _ { m } \bigg ) } \\
 { = \displaystyle \sum _ { j = 1 } ^ { k - 1 } b _ { j } \alpha ( v _ { 1 } , \dots , v _ { k - 1 } , v _ { j } , v _ { k + 1 } , \dots , v _ { m } ) } \\
 { = 0 . } \end{array}
$$

The next result states that if m > dim V, then there are no alternating m-linear forms on V other than the function on $V ^ { m }$ that is identically 0.

Proof Suppose that α is an alternating m-linear form on V and $v _ { 1 } , \ldots , v _ { m } \in V .$ Because m > dim V, this list is not linearly independent (by 2.22). Thus 9.28 implies that $\alpha ( v _ { 1 } , \dots , v _ { m } ) = 0$ . Hence α is the zero function from $V ^ { m }$ to F. ■

---

## 第 362 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = \alpha ( v _ { 1 } + v _ { 2 } , v _ { 1 } + v _ { 2 } , v _ { 3 } , \ldots , v _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 3 } , v _ { 1 } , v _ { 2 } ) = - \alpha ( v _ { 2 } , v _ { 1 } , v _ { 3 } ) = \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 2 } , v _ { 1 } , v _ { 3 } , \ldots , v _ { m } ) = - \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } , \ldots , v _ { m } ) .
$$

Alternating Multilinear Forms and Permutations



Proof Put $v _ { 1 } + v _ { 2 }$ in both the first two slots, getting

$$
0 = \alpha ( v _ { 1 } + v _ { 2 } , v _ { 1 } + v _ { 2 } , v _ { 3 } , \ldots , v _ { m } ) .
$$

Use the multilinear properties of α to expand the right side of the equation above (as in the proof of 9.16) to get

$$
\alpha ( v _ { 2 } , v _ { 1 } , v _ { 3 } , \ldots , v _ { m } ) = - \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } , \ldots , v _ { m } ) .
$$

Similarly, swapping the vectors in any two slots of $\alpha ( v _ { 1 } , \ldots , v _ { m } )$ changes the value of α by a factor of -1.

$$

Similarly, swapping the vectors in any two slots of $\alpha ( v _ { 1 } , \ldots , v _ { m } )$ changes the value of α by a factor of -1. ■

To see what can happen with multiple swaps, suppose α is an alternating 3-linear form on V and $v _ { 1 } , v _ { 2 } , v _ { 3 } \in V .$ To evaluate $\alpha ( v _ { 3 } , v _ { 1 } , v _ { 2 } )$ in terms of $\alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } )$ , start with $\alpha ( v _ { 3 } , v _ { 1 } , v _ { 2 } )$ and swap the entries in the first and third slots, getting $\alpha ( v _ { 3 } , v _ { 1 } , v _ { 2 } ) = - \alpha ( v _ { 2 } , v _ { 1 } , v _ { 3 } )$ . Now in the last expression, swap the entries in the first and second slots, getting

$$
\alpha ( v _ { 3 } , v _ { 1 } , v _ { 2 } ) = - \alpha ( v _ { 2 } , v _ { 1 } , v _ { 3 } ) = \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } ) .
$$

More generally, we see that if we do an odd number of swaps, then the value of α changes by a factor of —1, and if we do an even number of swaps, then the value of α does not change.

$$

More generally, we see that if we do an odd number of swaps, then the value of α changes by a factor of —1, and if we do an even number of swaps, then the value of α does not change.

To deal with arbitrary multiple swaps, we need a bit of information about permutations.



For example, (2, 3, 4, 5, 1) ∈ perm 5. You should think of an element of perm m as a rearrangement of the first m positive integers.

The number of swaps used to change a permutation $( j _ { 1 } , \dots , j _ { m } )$ to the standard order $( 1 , \ldots , m )$ can depend on the specific swaps selected. The following definition has the advantage of assigning a well-defined sign to every permutation.

---

## 第 363 页

Hence the sign of a permutation equals 1 if the natural order has been changed an even number of times and equals —1 if the natural order has been changed an odd number of times.

|9.33 example: signs

• The permutation $( 1 , \ldots , m )$ [no changes in the natural order] has sign 1.

• The only pair of integers (k, l) with $k < \ell$ such that k appears after l in the list (2, 1, 3, 4) is (1, 2). Thus the permutation (2, 1, 3, 4) has sign –1.

• In the permutation (2, 3, ... , m, 1), the only pairs (k, l) with $k < \ell$ that appear with changed order are $( 1 , 2 ) , ( 1 , 3 ) , \dots , ( 1 , m )$ . Because we have m – 1 such pairs, the sign of this permutation equals $( - 1 ) ^ { m - 1 }$

Proof Suppose we have two permutations, where the second permutation is obtained from the first by swapping two entries. The two swapped entries were in their natural order in the first permutation if and only if they are not in their natural order in the second permutation. Thus we have a net change (so far) of 1 or —1 (both odd numbers) in the number of pairs not in their natural order.

Consider each entry between the two swapped entries. If an intermediate entry was originally in the natural order with respect to both swapped entries, then it is now in the natural order with respect to neither swapped entry. Similarly, if an intermediate entry was originally in the natural order with respect to neither of the swapped entries, then it is now in the natural order with respect to both swapped entries. If an intermediate entry was originally in the natural order with respect to exactly one of the swapped entries, then that is still true. Thus the net change (for each pair containing an entry between the two swapped entries) in the number of pairs not in their natural order is 2, —2, or 0 (all even numbers).

For all other pairs of entries, there is no change in whether or not they are in their natural order. Thus the total net change in the number of pairs not in their natural order is an odd number. Hence the sign of the second permutation equals —1 times the sign of the first permutation. ■

---

## 第 364 页

Our use of permutations now leads in a natural way to the following beautiful formula for alternating n-linear forms on an n-dimensional vector space.



Proof Suppose α is an alternating n-linear form on V. Then



where the third line holds because $\alpha ( e _ { j _ { 1 } } , \ldots , e _ { j _ { n } } ) = 0 { \mathrm { i f } } j _ { 1 } , \ldots , j _ { n }$ are not distinct integers, and the last line holds by 9.35. ■

---

## 第 365 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { n } ) \in \mathrm { p e r m } n } ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { n } ) ) \varphi _ { j _ { 1 } } ( v _ { 1 } ) \cdots \varphi _ { j _ { n } } ( v _ { n } ) .\tag{9.38}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = \sum _ { j = 1 } ^ { n } \varphi _ { j } ( v ) e _ { j }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \alpha ^ { \prime } ( v _ { 1 } , \dots , v _ { n } ) = \alpha ^ { \prime } ( e _ { 1 } , \dots , e _ { n } ) \underset { ( j _ { 1 } , \dots , j _ { n } ) \in \mathrm { p e r m } n } { \sum } ( \mathrm { s i g n } ( j _ { 1 } , \dots , j _ { n } ) ) b _ { j _ { 1 } , 1 } \cdots b _ { j _ { n } , n } } \\ { = c \alpha ( e _ { 1 } , \dots , e _ { n } ) \underset { ( j _ { 1 } , \dots , j _ { n } ) \in \mathrm { p e r m } n } { \sum } ( \mathrm { s i g n } ( j _ { 1 } , \d

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ^ { \prime } ( e _ { 1 } , \ldots , e _ { n } ) = c \alpha ( e _ { 1 } , \ldots , e _ { n } ) .
$$

The following result will be the key to our definition of the determinant in the next section.



Proof Let n = dim V. Suppose α and $\alpha ^ { \prime }$ are alternating n-linear forms on V with $\alpha \neq 0$ . Let $e _ { 1 } , \ldots , e _ { n }$ be such that $\alpha ( e _ { 1 } , \ldots , e _ { n } ) \neq 0$ . There exists $c \in \mathbf { F }$ such that

$$
\alpha ^ { \prime } ( e _ { 1 } , \ldots , e _ { n } ) = c \alpha ( e _ { 1 } , \ldots , e _ { n } ) .
$$

Furthermore, 9.28 implies that $e _ { 1 } , \ldots , e _ { n }$ is linearly independent and thus is a basis of V.

Suppose $v _ { 1 } , \ldots , v _ { n } \in V .$ Let $b _ { j , k }$ be as in 9.36 for $j , k = 1 , \ldots , n$ .

Then

$$
\begin{array} { l } { \alpha ^ { \prime } ( v _ { 1 } , \dots , v _ { n } ) = \alpha ^ { \prime } ( e _ { 1 } , \dots , e _ { n } ) \underset { ( j _ { 1 } , \dots , j _ { n } ) \in \mathrm { p e r m } n } { \sum } ( \mathrm { s i g n } ( j _ { 1 } , \dots , j _ { n } ) ) b _ { j _ { 1 } , 1 } \cdots b _ { j _ { n } , n } } \\
 { = c \alpha ( e _ { 1 } , \dots , e _ { n } ) \underset { ( j _ { 1 } , \dots , j _ { n } ) \in \mathrm { p e r m } n } { \sum } ( \mathrm { s i g n } ( j _ { 1 } , \dots , j _ { n } ) ) b _ { j _ { 1 } , 1 } \cdots b _ { j _ { n } , n } } \\
 { = c \alpha ( v _ { 1 } , \dots , v _ { n } ) , } \end{array}
$$

where the first and last lines above come from 9.36. The equation above implies that $\alpha ^ { \prime } \ = \ c \alpha$ .

The equation above implies that $\alpha ^ { \prime } \ = \ c \alpha$ . Thus $\alpha ^ { \prime } ,$ α is not a linearly independent list, which implies that dim $V _ { \mathrm { a l t } } ^ { ( n ) } \leq 1$

To complete the proof, we only need to show that there exists a nonzero alternating n-linear form α on V (thus eliminating the possibility that dim $V _ { \mathrm { a l t } } ^ { ( n ) }$ equals 0). To do this, let $e _ { 1 } , \ldots , e _ { n }$ be any basis of $V ,$ and let $\varphi _ { 1 } , \ldots , \varphi _ { n } \in V ^ { \prime }$ be the linear functionals on V that allow us to express each element of V as a linear combination of $e _ { 1 } , \ldots , e _ { n }$ . In other words,

$$
v = \sum _ { j = 1 } ^ { n } \varphi _ { j } ( v ) e _ { j }
$$

for every $v \in V$ (see 3.114).

Now for $v _ { 1 } , \ldots , v _ { n } \in V ,$ define

$$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { n } ) \in \mathrm { p e r m } n } ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { n } ) ) \varphi _ { j _ { 1 } } ( v _ { 1 } ) \cdots \varphi _ { j _ { n } } ( v _ { n } ) .\tag{9.38}
$$

The verification that α is an n-linear form on V is straightforward.

To see that α is alternating, suppose $v _ { 1 } , \ldots , v _ { n } \in V$ with $v _ { 1 } = v _ { 2 }$ . For each $( j _ { 1 } , \dots , j _ { n } ) \in$ perm n, the permutation $( j _ { 2 } , j _ { 1 } , j _ { 3 } , \dots , j _ { n } )$ has the opposite sign. Because $v _ { 1 } = v _ { 2 }$ , the contributions from these two permutations to the sum in 9.38 cancel each other. Hence $\alpha ( v _ { 1 } , v _ { 1 } , v _ { 3 } , \ldots , v _ { n } ) = 0$ .

Hence $\alpha ( v _ { 1 } , v _ { 1 } , v _ { 3 } , \ldots , v _ { n } ) = 0$ . Similarly, $\alpha ( v _ { 1 } , \ldots , v _ { n } ) = 0$ if any two vectors in the list $v _ { 1 } , \ldots , v _ { n }$ are equal. Thus α is alternating.

Finally, consider 9.38 with each $v _ { k } = e _ { k }$ . Because $\varphi _ { j } ( e _ { k } )$ equals 0 if $j \neq k$ and equals 1 if $j = k$ , only the permutation $( 1 , \ldots , n )$ makes a nonzero contribution to the right side of 9.38 in this case, giving the equation $\alpha ( e _ { 1 } , \dots , e _ { n } ) = 1$ . Thus we have produced a nonzero alternating n-linear form α on $V ,$ as desired. ■

---

## 第 366 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
= x _ { 1 } y _ { 2 } z _ { 3 } - x _ { 2 } y _ { 1 } z _ { 3 } - x _ { 3 } y _ { 2 } z _ { 1 } - x _ { 1 } y _ { 3 } z _ { 2 } + x _ { 3 } y _ { 1 } z _ { 2 } + x _ { 2 } y _ { 3 } z _ { 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) \in V ^ { 4 } : \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) = 0 \}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( y _ { 1 } , \ldots , y _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) { \big ) }
$$

Earlier we showed that the value of an alternating multilinear form applied to a linearly dependent list is 0; see 9.28. The next result provides a converse of 9.28 for alternating n-linear forms when $n = \dim V .$ In the following result, the statement that α is nonzero means (as



usual for a function) that α is not the function on $V ^ { n }$ that is identically 0.



Exercises 9B

1 Suppose m is a positive integer. Show that dim $V ^ { ( m ) } = ( \dim V ) ^ { m } .$

2 Suppose $n \geq 3$ and $\alpha \colon \mathbf { F } ^ { n } \times \mathbf { F } ^ { n } \times \mathbf { F } ^ { n } \to \mathbf { F }$ is defined by

$$
\alpha { \big ( } ( x _ { 1 } , \ldots , x _ { n } ) , ( y _ { 1 } , \ldots , y _ { n } ) , ( z _ { 1 } , \ldots , z _ { n } ) { \big ) }
$$

$$
= x _ { 1 } y _ { 2 } z _ { 3 } - x _ { 2 } y _ { 1 } z _ { 3 } - x _ { 3 } y _ { 2 } z _ { 1 } - x _ { 1 } y _ { 3 } z _ { 2 } + x _ { 3 } y _ { 1 } z _ { 2 } + x _ { 2 } y _ { 3 } z _ { 1 } .

$$

Show that α is an alternating 3-linear form on $\mathbf { F } ^ { n } .$

3 Suppose m is a positive integer and α is an m-linear form on V such that $\alpha ( v _ { 1 } , \dots , v _ { m } ) = 0$ whenever $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V with $v _ { j } = v _ { j + 1 }$ for some $j \in \{ 1 , \dots , m - 1 \}$ . Prove that α is an alternating m-linear form on V.

4 Prove or give a counterexample: If $\alpha \in V _ { \mathrm { a l t } } ^ { ( 4 ) } .$ then

$$
\{ ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) \in V ^ { 4 } : \alpha ( v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 } ) = 0 \}
$$

is a subspace of $V ^ { 4 } .$

---

## 第 367 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 1 } , \ldots , v _ { m } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { m } ) \in \mathrm { p e r m } m } \beta ( v _ { j _ { 1 } } , \ldots , v _ { j _ { m } } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { k _ { 1 } } , \ldots , v _ { k _ { m } } ) = \alpha ( v _ { 1 } , \ldots , v _ { m } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 1 } , \ldots , v _ { m } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { m } ) \in \mathrm { p e r m } m } ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { m } ) ) \beta ( v _ { j _ { 1 } } , \ldots , v _ { j _ { m } } )
$$

Suppose m is a positive integer and $\beta$ is an m-linear form on V. Define an m-linear form α on V by

$$
\alpha ( v _ { 1 } , \ldots , v _ { m } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { m } ) \in \mathrm { p e r m } m } ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { m } ) ) \beta ( v _ { j _ { 1 } } , \ldots , v _ { j _ { m } } )
$$

for $v _ { 1 } , \ldots , v _ { m } \in V .$ Explain why $\alpha \in V _ { \mathrm { a l t } } ^ { ( m ) }$

Suppose m is a positive integer and $\beta$ is an m-linear form on V. Define an m-linear form α on V by

$$
\alpha ( v _ { 1 } , \ldots , v _ { m } ) = \sum _ { ( j _ { 1 } , \ldots , j _ { m } ) \in \mathrm { p e r m } m } \beta ( v _ { j _ { 1 } } , \ldots , v _ { j _ { m } } )
$$

for $v _ { 1 } , \ldots , v _ { m } \in V .$ Explain why

$$
\alpha ( v _ { k _ { 1 } } , \ldots , v _ { k _ { m } } ) = \alpha ( v _ { 1 } , \ldots ,

$ Explain why

$$
\alpha ( v _ { k _ { 1 } } , \ldots , v _ { k _ { m } } ) = \alpha ( v _ { 1 } , \ldots , v _ { m } )
$$

for all $v _ { 1 } , \dots , v _ { m } \in V$ and all $( k _ { 1 } , \ldots , k _ { m } ) \in \mathtt { p e r m } m$

7 Give an example of a nonzero alternating 2-linear form α on $\mathbf { R } ^ { 3 }$ and a linearly independent list $v _ { 1 } , v _ { 2 }$ in $\mathbf { R } ^ { 3 }$ such that $\alpha ( v _ { 1 } , v _ { 2 } ) = 0$

This exercise shows that 9.39 can fail if the hypothesis that n = dim V is deleted.

5

6

---

## 第 368 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha _ { T } ( e _ { 1 } , \ldots , e _ { n } ) = \alpha ( \lambda _ { 1 } e _ { 1 } , \ldots , \lambda _ { n } e _ { n } ) = ( \lambda _ { 1 } \cdots \lambda _ { n } ) \alpha ( e _ { 1 } , \ldots , e _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } T = \lambda _ { 1 } \cdots \lambda _ { n } .
$$

9C Determinants

Defining the Determinant

The next definition will lead us to a clean, beautiful, basis-free definition of the determinant of an operator.



Suppose $T \in { \mathcal { L } } ( V )$ . If $\alpha \in V _ { \mathrm { a l t } } ^ { ( m ) }$ and $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V with $v _ { j } = v _ { k }$ for some $j \neq k$ , then $T v _ { j } = T v _ { k }$ , which implies that $\alpha _ { T } ( v _ { 1 } , \ldots , v _ { m } ) =$ $\alpha ( T v _ { 1 } , \ldots , T v _ { m } ) = 0$ . Thus the function $\alpha \mapsto \alpha _ { T }$ is a linear map of $V _ { \mathrm { a l t } } ^ { ( m ) }$ to itself.

We know that dim $V _ { \mathrm { a l t } } ^ { ( \mathrm { d i m } V ) } = 1 ( \mathrm { s e e } 9 . 3 7 )$ . Every linear map from a onedimensional vector space to itself is multiplication by some unique scalar. For the linear map $\alpha \mapsto \alpha _ { T }$ , we now define det T to be that scalar.



9.42 example: determinants of operators

Let n = dim V.

9.42 example: determinants of operators

Let n = dim V.

• If I is the identity operator on $V ,$ then $\alpha _ { I } = \alpha$ for all $\alpha \in V _ { \mathrm { a l t } } ^ { ( n ) }$ Thus det $I = 1$

• More generally, if $\lambda \in \mathbf { F } ,$ then $\alpha _ { \lambda I } = \lambda ^ { n } \alpha$ for all $\alpha \in V _ { \mathrm { a l t } } ^ { ( n ) }$ . Thus det $( \lambda I ) = \lambda ^ { n } .$

• Still more generally, if $T \in { \mathcal { L } } ( V )$ and $\lambda \in \mathbf { F } ,$ then $\alpha _ { \lambda T } = \lambda ^ { n } \alpha _ { T } = \lambda ^ { n }$ (det T)α for all $\alpha \in \hat { V } _ { \mathrm { a l t } } ^ { ( n ) }$ Thus det $( \lambda T ) = \lambda ^ { n }$ det T.

• Suppose $T \in { \mathcal { L } } ( V )$ and there is a basis $e _ { 1 } , \ldots , e _ { n }$ of V consisting of eigenvectors of T, with corresponding eigenvalues $\lambda _ { 1 } , \ldots , \lambda _ { n }$ .

If $\alpha \in V _ { \mathrm { a l t } } ^ { ( n ) } ;$ then

$$
\alpha _ { T } ( e _ { 1 } , \ldots , e _ { n } ) = \alpha ( \lambda _ { 1 } e _ { 1 } , \ldots , \lambda _ { n } e _ { n } ) = ( \lambda _ { 1 } \cdots \lambda _ { n } ) \alpha ( e _ { 1 } , \ldots , e _ { n } ) .
$$

If $\alpha \neq 0$ , then 9.39 implies $\alpha ( e _ { 1 } , \ldots , e _ { n } ) \neq 0$ Thus the equation above implies

$$
\operatorname* { d e t } T = \lambda _ { 1 } \cdots \lambda _ { n } .
$$

---

## 第 369 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \begin{array} { r l } { \operatorname* { d e t } { \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } = \operatorname* { d e t } T } \\ & { \quad = ( \operatorname* { d e t } T ) \alpha ( e _ { 1 } , \ldots , e _ { n } ) } \\ & { \quad = \alpha ( T e _ { 1 } , \ldots , T e _ { n } ) } \\ & { \quad = \alpha ( v _ { 1 } , \ldots , v _ { n } ) , } \end{array} }
$$

Our next task is to define and give a formula for the determinant of a square matrix. To do this, we associate with each square matrix an operator and then define the determinant of the matrix to be the determinant of the associated operator.



9.44 example: determinants of matrices

• If I is the n-by-n identity matrix, then the corresponding operator on $\mathbf { F } ^ { n }$ is the identity operator I on $\mathbf { F } ^ { n } .$ Thus the first bullet point of 9.42 implies that the determinant of the identity matrix is 1.

• Suppose A is a diagonal matrix with $\lambda _ { 1 } , \ldots , \lambda _ { n }$ on the diagonal. Then the corresponding operator on $\mathbf { F } ^ { n }$ has the standard basis of $\mathbf { F } ^ { n }$ as eigenvectors, with eigenvalues $\lambda _ { 1 } , \ldots , \lambda _ { n }$ . Thus the last bullet point of 9.42 implies that det $A = \lambda _ { 1 } \cdots \lambda _ { n }$

For the next result, think of each list $v _ { 1 } , \ldots , v _ { n }$ of n vectors in $\mathbf { F } ^ { n }$ as a list of n-by-1 column vectors. The notation $\left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right)$ then denotes the n-by-n square matrix whose $k ^ { \mathrm { t h } }$ column is $v _ { k }$ for each $k = 1 , \dots , n$

Proof Let $e _ { 1 } , \ldots , e _ { n }$ be the standard basis of $\mathbf { F } ^ { n }$ and suppose $v _ { 1 } , \ldots , v _ { n }$ is a list of vectors in $\mathbf { F } ^ { n } .$ Let $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ be the operator such that $T e _ { k } = v _ { k }$ for $k = 1 , \dots , n$ Thus $T$ is the operator whose matrix with respect to $e _ { 1 } , \ldots , e _ { n } { \mathrm { ~ i s ~ } } ( { \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} } )$ Hence det ${ \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } = \operatorname* { d e t } T .$ , by definition of the determinant of a matrix. Let α be an alternating n-linear form on $\mathbf { F } ^ { n }$ such that $\alpha ( e _ { 1 } , \ldots , e _ { n } ) = 1$ .

Let α be an alternating n-linear form on $\mathbf { F } ^ { n }$ such that $\alpha ( e _ { 1 } , \ldots , e _ { n } ) = 1$ . Then

$$
{ \begin{array} { r l } { \operatorname* { d e t } { \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } = \operatorname* { d e t } T } \\ & { \quad = ( \operatorname* { d e t } T ) \alpha ( e _ { 1 } , \ldots , e _ { n } ) } \\ & { \quad = \alpha ( T e _ { 1 } , \ldots , T e _ { n } ) } \\ & { \quad = \alpha ( v _ { 1 } , \ldots , v _ { n } ) , } \end{array} }
$$

where the third line follows from the definition of the determinant of an operator. The equation above shows that the map that takes a list of vectors $v _ { 1 } , \ldots , v _ { n }$ in $\mathbf { F } ^ { n }$ to det $\left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right)$ is the alternating n-linear form α on $\mathbf { F } ^ { n } .$ ■

---

## 第 370 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( e _ { 1 } , \ldots , e _ { n } ) = \operatorname* { d e t } { \left( \begin{array} { l l l } { e _ { 1 } } & { \cdots } & { e _ { n } } \end{array} \right) } = \operatorname* { d e t } I = 1 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } A = \sum _ { ( j _ { 1 } , \ldots , j _ { n } ) \in \mathrm { p e r m } n } \bigl ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { n } ) \bigr ) A _ { j _ { 1 } , 1 } \cdots A _ { j _ { n } , n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
- A _ { 1 , 1 } A _ { 3 , 2 } A _ { 2 , 3 } + A _ { 3 , 1 } A _ { 1 , 2 } A _ { 2 , 3 } + A _ { 2 , 1 } A _ { 3 , 2 } A _ { 1 , 3 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: The sum in the formula in 9.46 contains n! terms. Because n! grows rapidly as n increases, the formula in 9.46 is not a viable method to evaluate determinants even for moderately sized n. For example, 10! is over three million, and 100! is approximately $1 0 ^ { 1 5 8 }$ , leading to a sum that the fastest computer cannot evaluate. We will soon see some results that lead to faster evaluations of determinants than direct use of the sum in 9.46. Proof If $( j _ { 1 } , \dots , j _ { n } ) \in \mat
Structured table: <table><tr><td>9.48 determinant of upper-triangular matrix</td>
</tr>
<tr><td>Suppose that A is an upper-triangular matrix with  $\lambda _ { 1 } , \ldots , \lambda _ { n }$  on the diagonal. Then det  $A = \lambda _ { 1 } \cdots \lambda _ { n }$ </td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } A = A _ { 1 , 1 } A _ { 2 , 2 } - A _ { 2 , 1 } A _ { 1 , 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } A = A _ { 1 , 1 } A _ { 2 , 2 } A _ { 3 , 3 } - A _ { 2 , 1 } A _ { 1 , 2 } A _ { 3 , 3 } - A _ { 3 , 1 } A _ { 2 , 2 } A _ { 1 , 3 }
$$

[图像描述] part03_d6162ee8af3fc07252e66ce203d9877c1011850d65ddc1ea2e2b8f3e14580387.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 9.48 determinant of upper-triangular matrix，正文为：设 A 是主对角元为 λ₁,…,λₙ 的上三角矩阵，则 det A = λ₁⋯λₙ。

The previous result has several important consequences. For example, it immediately implies that a matrix with two identical columns has determinant 0. We will come back to other consequences later, but for now we want to give a formula for the determinant of a square matrix. Recall that if A is a matrix, then $A _ { j , k }$ denotes the entry in row $j ,$ column k of A.

Suppose that n is a positive integer and A is an n-by-n square matrix. Then

$$
\operatorname* { d e t } A = \sum _ { ( j _ { 1 } , \ldots , j _ { n } ) \in \mathrm { p e r m } n } \bigl ( \operatorname { s i g n } ( j _ { 1 } , \ldots , j _ { n } ) \bigr ) A _ { j _ { 1 } , 1 } \cdots A _ { j _ { n } , n } .
$$

Proof Apply 9.36 with $V = \mathbf { F } ^ { n }$ and $e _ { 1 } , \ldots , e _ { n }$ the standard basis of $\mathbf { F } ^ { n }$ and α the alternating n-linear form on $\mathbf { F } ^ { n }$ that takes $v _ { 1 } , \ldots , v _ { n }$ to det $\left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right)$ [see 9.45].

If each $v _ { k }$ is the $k ^ { \mathrm { { t h } } }$ column of $A$ , then each $b _ { j , k }$ in 9.36 equals $A _ { j , k }$ . Finally,

$$
\alpha ( e _ { 1 } , \ldots , e _ { n } ) = \operatorname* { d e t } { \left( \begin{array} { l l l } { e _ { 1 } } & { \cdots } & { e _ { n } } \end{array} \right) } = \operatorname* { d e t } I = 1 .
$$

Thus the formula in 9.36 becomes the formula stated in this result.

| 9.47 example: explicit formula for determinant

• If A is a 2-by-2 matrix, then the formula in 9.46 becomes

$$
\operatorname* { d e t } A = A _ { 1 , 1 } A _ { 2 , 2 } - A _ { 2 , 1 } A _ { 1 , 2 } .

$$

• If A is a 3-by-3 matrix, then the formula in 9.46 becomes

$$
\operatorname* { d e t } A = A _ { 1 , 1 } A _ { 2 , 2 } A _ { 3 , 3 } - A _ { 2 , 1 } A _ { 1 , 2 } A _ { 3 , 3 } - A _ { 3 , 1 } A _ { 2 , 2 } A _ { 1 , 3 }
$$

$$
- A _ { 1 , 1 } A _ { 3 , 2 } A _ { 2 , 3 } + A _ { 3 , 1 } A _ { 1 , 2 } A _ { 2 , 3 } + A _ { 2 , 1 } A _ { 3 , 2 } A _ { 1 , 3 } .
$$

The sum in the formula in 9.46 contains n! terms. Because n! grows rapidly as n increases, the formula in 9.46 is not a viable method to evaluate determinants even for moderately sized n. For example, 10! is over three million, and 100! is approximately $1 0 ^ { 1 5 8 }$ , leading to a sum that the fastest computer cannot evaluate. We will soon see some results that lead to faster evaluations of determinants than direct use of the sum in 9.46.

We will soon see some results that lead to faster evaluations of determinants than direct use of the sum in 9.46.

<table><tr><td>9.48 determinant of upper-triangular matrix</td>
</tr>
<tr><td>Suppose that A is an upper-triangular matrix with  $\lambda _ { 1 } , \ldots , \lambda _ { n }$  on the diagonal. Then det  $A = \lambda _ { 1 } \cdots \lambda _ { n }$ </td>
</tr>
</table>

Proof If $( j _ { 1 } , \dots , j _ { n } ) \in \mathtt { p e r m } n$ with $( j _ { 1 } , \ldots , j _ { n } ) \neq ( 1 , \ldots , n )$ , then $j _ { k } > k$ for some $k \in \{ 1 , \ldots , n \}$ , which implies that $A _ { j _ { k } , k } = 0$ Thus the only permutation that can make a nonzero contribution to the sum in 9.46 is the permutation $( 1 , \ldots , n )$ Because $A _ { k , k } = \lambda _ { k }$ for each $k = 1 , \dots , n$ , this implies that det $A = \lambda _ { 1 } \cdots \lambda _ { n } .$ ■

---

## 第 371 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \alpha _ { S T } ( v _ { 1 } , \ldots , v _ { n } ) = \alpha ( S T v _ { 1 } , \ldots , S T v _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } S ) \alpha ( T v _ { 1 } , \ldots , T v _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } S ) ( \operatorname* { d e t } T ) \alpha ( v _ { 1 } , \ldots , v _ { n } ) , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } ( A B ) = \operatorname* { d e t } ( S T ) = ( \operatorname* { d e t } S ) ( \operatorname* { d e t } T ) = ( \operatorname* { d e t } A ) ( \operatorname* { d e t } B ) ,
$$

Properties of Determinants

Our definition of the determinant leads to the following magical proof that the determinant is multiplicative.



Proof

(a) Let $n = \dim V .$ Suppose $\alpha \in V _ { \mathrm { a l t } } ^ { ( n ) }$ and $v _ { 1 } , \ldots , v _ { n } \in V .$ Then

$$
\begin{array} { r l } & { \alpha _ { S T } ( v _ { 1 } , \ldots , v _ { n } ) = \alpha ( S T v _ { 1 } , \ldots , S T v _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } S ) \alpha ( T v _ { 1 } , \ldots , T v _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } S ) ( \operatorname* { d e t } T ) \alpha ( v _ { 1 } , \ldots , v _ { n } ) , } \end{array}
$$

where the first equation follows from the definition of $\alpha _ { S T }$ , the second equation follows from the definition of det S, and the third equation follows from the definition of det T. The equation above implies that det $( S T ) = ( \operatorname * { d e t } S ) ( \operatorname * { d e t } T )$

(b) Let S, $T \in { \mathcal { L } } ( \mathbf { F } ^ { n } )$ be such that ${ \mathcal { M } } ( S ) = A$ and $\mathcal { M } ( T ) = B$ ,

where all matrices of operators in this proof are with respect to the standard basis of $\mathbf { F } ^ { n } .$ Then $\mathcal { M } ( S T ) = \mathcal { M } ( S ) \mathcal { M } ( T ) = A B$ (see 3.43). Thus

$$
\operatorname* { d e t } ( A B ) = \operatorname* { d e t } ( S T ) = ( \operatorname* { d e t } S ) ( \operatorname* { d e t } T ) = ( \operatorname* { d e t } A ) ( \operatorname* { d e t } B ) ,
$$

where the second equality comes from the result in (a).

The determinant of an operator determines whether the operator is invertible.

---

## 第 372 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \tau _ { S ^ { - 1 } T S } ( w _ { 1 } , \dots , w _ { n } ) = \tau ( S ^ { - 1 } T S w _ { 1 } , \dots , S ^ { - 1 } T S w _ { n } ) } \\
 & { \qquad = \alpha ( T S w _ { 1 } , \dots , T S w _ { n } ) } \\
 & { \qquad = \alpha _ { T } ( S w _ { 1 } , \dots , S w _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } T ) \alpha ( S w _ { 1 } , \dots , S w _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } T ) \tau ( w _ { 1 } , \dots , w _ { n } ) . } \end{array}
$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \tau ( S ^ { - 1 } v _ { 1 } , \ldots , S ^ { - 1 } v _ { n } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { \operatorname * { d e t } \bigl ( S ^ { - 1 } T S \bigr ) = \bigl ( \operatorname * { d e t } S ^ { - 1 } \bigr ) ( \operatorname * { d e t } T ) ( \operatorname * { d e t } S ) } } \\
 { { } } \\
 { { = \operatorname * { d e t } T . } } \end{array}
$$

An n-by-n matrix A is invertible (see 3.80 for the definition of an invertible matrix) if and only if the operator on $\mathbf { F } ^ { n }$ associated with A (via the standard basis of $\mathbf { F } ^ { n } )$ is invertible. Thus the previous result shows that a square matrix A is invertible if and only if det $A \neq 0$

Proof The number λ is an eigenvalue of T if and only if $T - \lambda I$ is not invertible (see 5.7), which happens if and only if $\lambda I - T$ is not invertible, which happens if and only if det $( \lambda I - T ) = 0 ( \mathrm { b y } 9 . 5 0 )$ ■

Suppose $T \in { \mathcal { L } } ( V )$ and $S \colon W \to V$ is an invertible linear map. To prove that det $\left( S ^ { - 1 } T S \right) = \operatorname* { d e t } T$ , we could try to use 9.49 and 9.50, writing

$$
\begin{array} { c } { { \operatorname * { d e t } \bigl ( S ^ { - 1 } T S \bigr ) = \bigl ( \operatorname * { d e t } S ^ { - 1 } \bigr ) ( \operatorname * { d e t } T ) ( \operatorname * { d e t } S ) } } \\
 { { } } \\
 { { = \operatorname * { d e t } T . } } \end{array}
$$

That proof works if $W = V ,$ but if $W \ne V$ then it makes no sense because the determinant is defined only for linear maps from a vector space to itself, and S maps W to V, making det S undefined. The proof given below works around this issue and is valid when $W \neq V .$

Proof Let $n = \dim W = \dim V .$ Suppose $\tau \in W _ { \mathrm { a l t } } ^ { ( n ) }$ .

Define $\alpha \in V _ { \mathrm { a l t } } ^ { ( n ) }$ by

$$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \tau ( S ^ { - 1 } v _ { 1 } , \ldots , S ^ { - 1 } v _ { n } )
$$

for $v _ { 1 } , \ldots , v _ { n } \in V .$ Suppose $w _ { 1 } , \ldots , w _ { n } \in W$ Then

$$
\begin{array} { r l } & { \tau _ { S ^ { - 1 } T S } ( w _ { 1 } , \dots , w _ { n } ) = \tau ( S ^ { - 1 } T S w _ { 1 } , \dots , S ^ { - 1 } T S w _ { n } ) } \\
 & { \qquad = \alpha ( T S w _ { 1 } , \dots , T S w _ { n } ) } \\
 & { \qquad = \alpha _ { T } ( S w _ { 1 } , \dots , S w _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } T ) \alpha ( S w _ { 1 } , \dots , S w _ { n } ) } \\
 & { \qquad = ( \operatorname* { d e t } T ) \tau ( w _ { 1 } , \dots , w _ { n } ) . }

\end{array}
$$

The equation above and the definition of the determinant of the operator $S ^ { - 1 } T S$ imply that det $( S ^ { - 1 } T S ) = \operatorname* { d e t } T$ ■

---

## 第 373 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \operatorname* { d e t } T = \operatorname* { d e t } \ ( S ^ { - 1 } T S ) } \\
 & { \qquad = \operatorname* { d e t } \mathcal { M } ( S ^ { - 1 } T S , ( f _ { 1 } , \dots , f _ { n } ) { \big ) } } \\
 & { \qquad = \operatorname* { d e t } \mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) { \big ) } , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathcal { M } \big ( S ^ { - 1 } T S , ( f _ { 1 } , \dots , f _ { n } ) \big ) = \mathcal { M } \big ( T , ( e _ { 1 } , \dots , e _ { n } ) \big ) ,\tag{9.54}
$$

For the special case in which $V = \mathbf { F } ^ { n }$ and $e _ { 1 } , \ldots , e _ { n }$ is the standard basis of $\mathbf { F } ^ { n } ,$ the next result is true by the definition of the determinant of a matrix. The left side of the equation in the next result does not depend on a choice of basis, which means that the right side is independent of the choice of basis.



Proof Let $f _ { 1 } , \ldots , f _ { n }$ be the standard basis of $\mathbf { F } ^ { n } .$ Let $S \colon \mathbf { F } ^ { n } \to V$ be the linear map such that $S f _ { k } = e _ { k }$ for each $k = 1 , \dots , n$ . Thus $\mathcal { M } ( S , ( f _ { 1 } , \dots , f _ { n } ) , ( e _ { 1 } , \dots , e _ { n } ) )$ and $\mathcal { M } ( S ^ { - 1 } , ( e _ { 1 } , \dots , e _ { n } ) , ( f _ { 1 } , \dots , f _ { n } ) )$ both equal the n-by-n identity matrix.

Hence

$$
\mathcal { M } \big ( S ^ { - 1 } T S , ( f _ { 1 } , \dots , f _ { n } ) \big ) = \mathcal { M } \big ( T , ( e _ { 1 } , \dots , e _ { n } ) \big ) ,\tag{9.54}
$$

as follows from two applications of 3.43. Thus

$$
\begin{array} { r l } & { \operatorname* { d e t } T = \operatorname* { d e t } \ ( S ^ { - 1 } T S ) } \\
 & { \qquad = \operatorname* { d e t } \mathcal { M } ( S ^ { - 1 } T S , ( f _ { 1 } , \dots , f _ { n } ) { \big ) } } \\
 & { \qquad = \operatorname* { d e t } \mathcal { M } ( T , ( e _ { 1 } , \dots , e _ { n } ) { \big ) } , } \end{array}
$$

where the first line comes from 9.52, the second line comes from the definition of the determinant of a matrix, and the third line follows from 9.54. ■

The next result gives a more intuitive way to think about determinants than the definition or the formula in 9.46. We could make the characterization in the result below the definition of the determinant of an operator on a finite-dimensional complex vector space, with the current definition then becoming a consequence of that definition.

We could make the characterization in the result below the definition of the determinant of an operator on a finite-dimensional complex vector space, with the current definition then becoming a consequence of that definition.



Proof There is a basis of V with respect to which T has an upper-triangular matrix with the diagonal entries of the matrix consisting of the eigenvalues of T, with each eigenvalue included as many times as its multiplicity—see 8.37. Thus 9.53 and 9.48 imply that det T equals the product of the eigenvalues of $T ,$ with each eigenvalue included as many times as its multiplicity. ■

As the next result shows, the determinant interacts nicely with the transpose of a square matrix, with the dual of an operator, and with the adjoint of an operator on an inner product space.

---

## 第 374 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \operatorname* { d e t } \Bigl ( \bigl ( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \bigr ) ^ { \mathrm { t } } \Bigr )
$$

(a) Let n be a positive integer. Define $\alpha \colon ( \mathbf { F } ^ { n } ) ^ { n }  \mathbf { F }$ by

$$
\alpha ( v _ { 1 } , \ldots , v _ { n } ) = \operatorname* { d e t } \Bigl ( \bigl ( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \bigr ) ^ { \mathrm { t } } \Bigr )
$$

for all $v _ { 1 } , \ldots , v _ { n } \in \mathbf { F } ^ { n } .$ The formula in 9.46 for the determinant of a matrix shows that α is an n-linear form on $\mathbf { F } ^ { n } .$

Suppose $v _ { 1 } , \dots , v _ { n } \in \mathbf { F } ^ { n }$ and $v _ { j } = v _ { k }$ for some $j \neq k$ . If B is an n-by-n matrix, then $\left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) ^ { \mathrm { t } } B$ cannot equal the identity matrix because row j and row k of ${ \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } ^ { \mathbf { t } }$ B are equal.

Thus ${ \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } ^ { \mathbf { t } }$ is not invertible, which implies that $\alpha ( v _ { 1 } , \ldots , v _ { n } ) = 0$ . Hence α is an alternating n-linear form on $\mathbf { F } ^ { n } .$

Note that α applied to the standard basis of $\mathbf { F } ^ { n }$ equals 1. Because the vector space of alternating n-linear forms on $\mathbf { F } ^ { n }$ has dimension one (by 9.37), this implies that α is the determinant function. Thus (a) holds.

(b) The equation det $T ^ { \prime } = \operatorname* { d e t } T$ follows from (a) and 9.53 and 3.132.

(c) Pick an orthonormal basis of V. The matrix of $T ^ { * }$ with respect to that basis is the conjugate transpose of the matrix of T with respect to that basis (by 7.9). Thus 9.53, 9.46, and (a) imply that det $( T ^ { * } ) = { \overline { { \operatorname* { d e t } T } } }$ ■

---

## 第 375 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \begin{array} { r l } & { \operatorname* { d e t } { \left( \begin{array} { l l l l } { v _ { 1 } + c v _ { 2 } } & { v _ { 2 } } & { \cdots } & { v _ { n } } \end{array} \right) } } \\ & { \qquad = \operatorname* { d e t } { \left( \begin{array} { l l l l } { v _ { 1 } } & { v _ { 2 } } & { \cdots } & { v _ { n } } \end{array} \right) } + c \operatorname* { d e t } { \left( \begin{array} { l l l l l } { v _ { 2 } } & { v _ { 2 } } & { v _ { 3 } } & { \cdots } & { v _ { n } } \end{array} \r

Proof All the assertions in this result follow from the result that the maps $v _ { 1 } , \ldots , v _ { n } \mapsto \operatorname* { d e t } { \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) }$ and $v _ { 1 } , \ldots , v _ { n } \mapsto \operatorname* { d e t } { \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) } ^ { \mathbf { t } }$ are both alternating n-linear forms on $\mathbf { F } ^ { n }$ [see 9.45 and 9.56(a)].

For example, to prove (d) suppose $v _ { 1 } , \dots , v _ { n } \in \mathbf { F } ^ { n }$ and $c \in \mathbf { F }$ .

Then

$$
{ \begin{array} { r l } & { \operatorname* { d e t } { \left( \begin{array} { l l l l } { v _ { 1 } + c v _ { 2 } } & { v _ { 2 } } & { \cdots } & { v _ { n } } \end{array} \right) } } \\ & { \qquad = \operatorname* { d e t } { \left( \begin{array} { l l l l } { v _ { 1 } } & { v _ { 2 } } & { \cdot
s } & { v _ { n } } \end{array} \right) } + c \operatorname* { d e t } { \left( \begin{array} { l l l l l } { v _ { 2 } } & { v _ { 2 } } & { v _ { 3 } } & { \cdots } & { v _ { n } } \end{array} \right) } } \\ & { \qquad = \operatorname* { d e t } { \left( \begin{array} { l l l l l } { v _ { 1 } } &
 { v _ { 2 } } & { \cdots } & { v _ { n } } \end{array} \right) } , } \end{array} }
$$

where the first equation follows from the multilinearity property and the second equation follows from the alternating property. The equation above shows that adding a multiple of the second column to the first column does not change the value of the determinant. The same conclusion holds for any two columns. Thus (d) holds.

The equation above shows that adding a multiple of the second column to the first column does not change the value of the determinant. The same conclusion holds for any two columns. Thus (d) holds.

The proof of (e) follows from (d) and from 9.56(a). The proofs of (a), (b), and (c) use similar tools and are left to the reader. ■

For matrices whose entries are concrete numbers, the result above leads to a much faster way to evaluate the determinant than direct application of the formula in 9.46. Specifically, apply the Gaussian elimination procedure of swapping rows [by 9.57(b), this changes the determinant by a factor of –1], multiplying a row by a nonzero constant [by 9.57(c), this changes the determinant by the same constant], and adding a multiple of one row to another row [by 9.57(e), this does not change the determinant] to produce an upper-triangular matrix, whose determinant is the product of the diagonal entries (by 9.48). If your software keeps track of the number of row swaps and of the constants used when multiplying a row by a constant, then the determinant of the original matrix can be computed.

Because a number $\lambda \in \mathbf { F }$ is an eigenvalue of an operator $T \in { \mathcal { L } } ( V )$ if and only if det $( \lambda I - T ) = 0 ( { \tt b y 9 .

5 1 } )$ , you may be tempted to think that one way to find eigenvalues quickly is to choose a basis of V, let $A = { \mathcal { M } } ( T )$ , evaluate det $( \lambda I - A )$ , and then solve the equation det(λI – A) = 0 for λ. However, that procedure is rarely efficient, except when dim V = 2 (or when dim V equals 3 or 4 if you are willing to use the cubic or quartic formulas). One problem is that the procedure described in the paragraph above for evaluating a determinant does not work when the matrix includes a symbol (such as the λ in $\lambda I - A )$ . This problem arises because decisions need to be made in the Gaussian elimination procedure about whether certain quantities equal 0, and those decisions become complicated in expressions involving a symbol λ.

Recall that an operator on a finite-dimensional inner product space is unitary if it preserves norms (see 7.51 and the paragraph following it). Every eigenvalue of a unitary operator has absolute value 1 (by 7.54). Thus the product of the eigenvalues of a unitary operator has absolute value 1. Hence (at least in the case $\mathbf { F } = \mathbf { C } )$ the determinant of a unitary operator has absolute value 1 (by 9.55). The next result gives a proof that works without the assumption that ${ \bf F } = { \bf C }$

---

## 第 376 页

362    Chapter 9   Multilinear Algebra and Determinants

  9.58  every unitary operator has determinant with absolute value 1

 Suppose 𝑉is an inner product space and 𝑆∈ℒ(𝑉) is a unitary operator.
 Then |det 𝑆| = 1.

Proof  Because 𝑆is unitary, 𝐼= 𝑆∗𝑆(see 7.53). Thus
         1 = det(𝑆∗𝑆) = (det 𝑆∗)(det 𝑆) = (det 𝑆)(det 𝑆) = |det 𝑆|2,
where the second equality comes from 9.49(a) and the third equality comes from
9.56(c). The equation above implies that |det 𝑆| = 1.

   The determinant of a positive operator on an inner product space meshes well
with the analogy that such operators correspond to the nonnegative real numbers.

  9.59  every positive operator has nonnegative determinant

 Suppose 𝑉is an inner product space and 𝑇∈ℒ(𝑉) is a positive operator.
 Then det 𝑇≥0.

Proof  By the spectral theorem (7.29 or 7.31), 𝑉has an orthonormal basis
consisting of eigenvectors of 𝑇. Thus by the last bullet point of 9.42, det 𝑇equals
a product of the eigenvalues of 𝑇, possibly with repetitions. Each eigenvalue of 𝑇
is a nonnegative number (by 7.38). Thus we conclude that det 𝑇≥0.

Each eigenvalue of 𝑇
is a nonnegative number (by 7.38). Thus we conclude that det 𝑇≥0.

   Suppose 𝑉is an inner product space and 𝑇∈ℒ(𝑉). Recall that the list of
nonnegative square roots of the eigenvalues of 𝑇∗𝑇(each included as many times
as its multiplicity) is called the list of singular values of 𝑇(see Section 7E).

  9.60   |det 𝑇| = product of singular values of 𝑇

 Suppose 𝑉is an inner product space and 𝑇∈ℒ(𝑉). Then

              |det 𝑇| = √det(𝑇∗𝑇) = product of singular values of 𝑇.

Proof  We have
            |det 𝑇|2 = (det 𝑇)(det 𝑇) = (det(𝑇∗))(det 𝑇) = det(𝑇∗𝑇),
where the middle equality comes from 9.56(c) and the last equality comes from
9.49(a). Taking square roots of both sides of the equation above shows that
|det 𝑇| = √det(𝑇∗𝑇).
   Let 𝑠1, … , 𝑠𝑛denote the list of singular values of 𝑇. Thus 𝑠12, … , 𝑠𝑛2 is the
list of eigenvalues of 𝑇∗𝑇(with appropriate repetitions), corresponding to an
orthonormal basis of 𝑉consisting of eigenvectors of 𝑇∗𝑇.

Hence the last bullet
point of 9.42 implies that
                         det(𝑇∗𝑇) = 𝑠12 ⋯𝑠𝑛2.
Thus |det 𝑇| = 𝑠1 ⋯𝑠𝑛, as desired.

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 377 页

An operator T on a real inner product space changes volume by a factor of the product of the singular values (by 7.111). Thus the next result follows immediately from 7.111 and 9.60. This result explains why the absolute value of a determinant appears in the change of variables formula in multivariable calculus.



For operators on finite-dimensional complex vector spaces, we now connect the determinant to a polynomial that we have previously seen.



Proof There exists a basis of V with respect to which T has an upper-triangular matrix with each $\lambda _ { k }$ appearing on the diagonal exactly $d _ { k }$ times (by 8.37). With respect to this basis, $z I - T$ has an upper-triangular matrix with $z - \lambda _ { k }$ appearing on the diagonal exactly $d _ { k }$ times for each k. Thus 9.48 gives the desired equation.

Suppose ${ \textbf { F } } = { \textbf { C } }$ and $T \in { \mathcal { L } } ( V )$ . The characteristic polynomial of T was defined in 8.26 as the polynomial on the right side of the equation in 9.62. We did not previously define the characteristic polynomial of an operator on a finitedimensional real vector space because such operators may have no eigenvalues, making a definition using the right side of the equation in 9.62 inappropriate.

We now present a new definition of the characteristic polynomial, motivated by 9.62. This new definition is valid for both real and complex vector spaces. The equation in 9.62 shows that this new definition is equivalent to our previous definition when F = C (8.26).

The formula in 9.46 shows that the characteristic polynomial of an operator $T \in { \mathcal { L } } ( V )$ is a monic polynomial of degree dim V. The zeros in F of the characteristic polynomial of T are exactly the eigenvalues of T (by 9.51).

---

## 第 378 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( z - A _ { 1 , 1 } ) \cdots ( z - A _ { n , n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( z ) = \operatorname * { d e t } ( z I - T ) = \operatorname * { d e t } ( z I - A ) = \operatorname * { d e t } ( z I - S ) .
$$

Previously we proved the Cayley-Hamilton theorem (8.29) in the complex case. Now we can extend that result to operators on real vector spaces.

Now suppose $\textbf { F } = \textbf { R }$ . Fix a basis of V, and let A be the matrix of T with respect to this basis. Let S be the operator on Cdim V such that the matrix of S (with respect to the standard basis of $\mathbf { C } ^ { \dim V } )$ is A. For all $z \in \mathbf { R }$ we have

$$
q ( z ) = \operatorname * { d e t } ( z I - T ) = \operatorname * { d e t } ( z I - A ) = \operatorname * { d e t } ( z I - S ) .
$$

Thus q is the characteristic polynomial of S. The case F = C (first sentence of this proof) now implies that $0 = q ( S ) = q ( A ) = q ( T )$ ■

The Cayley-Hamilton theorem (9.64) implies that the characteristic polynomial of an operator $T \in { \mathcal { L } } ( V )$ is a polynomial multiple of the minimal polynomial of $T \ ( { \bf b y } \ 5 . 2 9 )$ . Thus if the degree of the minimal polynomial of T equals dim V, then the characteristic polynomial of T equals the minimal polynomial of T. This happens for a very large percentage of operators, including over 99.999% of 4-by-4 matrices with integer entries in [-100, 100] (see the paragraph following 5.25).

The last sentence in our next result was previously proved in the complex case (see 8.54). Now we can give a proof that works on both real and complex vector spaces.

Proof The constant term of a polynomial function of z is the value of the polynomial when $z = 0$ . Thus the constant term of the characteristic polynomial of $T$ equals det(—T), which equals $( - 1 ) ^ { n }$ det T (by the third bullet point of 9.42).

Fix a basis of V, and let A be the matrix of T with respect to this basis. The matrix of $z I - T$ with respect to this basis is $z I - A$ . The term coming from the identity permutation $( 1 , \ldots , n )$ in the formula 9.46 for det $( z I - A )$ is

$$
( z - A _ { 1 , 1 } ) \cdots ( z - A _ { n , n } ) .
$$

The coefficient of $z ^ { n - 1 }$ in the expression above is $- ( A _ { 1 , 1 } + \cdots + A _ { n , n } )$ , which equals $- \operatorname { t r } T$ . The terms in the formula for det $( z I - A )$ coming from other elements of perm n contain at most $n - 2$ factors of the form $z - A _ { k , k }$ and thus do not contribute to the coefficient of $z ^ { n - 1 }$ in the characteristic polynomial of T. ■

---

## 第 379 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } { \operatorname* { d e t } A | = | \operatorname* { d e t } \langle \boldsymbol { Q } | \operatorname* { d e t } \boldsymbol { R } \rangle } & { } \\ & { = | \operatorname* { d e t } \boldsymbol { R } | } \\ & { = \displaystyle \prod _ { k = 1 } ^ { M } R _ { k , k } } \\ & { \le \displaystyle \prod _ { k = 1 } ^ { M } | R _ { k , k } | } \\ & { \le \displaystyle \prod _ { k = 1 } ^ { M } | R _ { k , k } | } \\ & { = \displaystyle \prod _ { k = 1 } ^ { M } | Q R _ { k ,

[Source visual] LADR4e.pdf: Source figure
Context: then arise from the standard inner product on $\mathbf { F } ^ { n } .$ Recall that the notation $R _ { \cdot , k }$ in the proof below means the $k ^ { \mathrm { { t h } } }$ column of the matrix R (as was defined in 3.44). Proof If A is not invertible, then det $A = 0$ and hence the desired inequality holds in this case.
Structured table: <table><tr><td>9.66 Hadamard&#x27;s inequality</td>
</tr>
<tr><td>Suppose A is an n-by-n matrix. Let  $v _ { 1 } , \ldots , v _ { n }$  denote the columns of A. Then  $\vert \operatorname* { d e t } A \vert \leq \prod _ { k = 1 } ^ { n } \| v _ { k } \| .$ </td>
</tr>
</table>

[图像描述] part03_87fb2a188101719fa9b1c96ea2af665f7faecce84ab349a3fee88b2ba0c4d1db.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 9.66 Hadamard's inequality，正文为：设 A 是 n×n 矩阵，v₁,…,vₙ 为其各列，则 |det A| ≤ ∏‖vₖ‖（k 从 1 到 n）；框内用大号公式排版该不等式。

In the result below, think of the columns of the n-by-n matrix A as elements of $\mathbf { F } ^ { n } .$ The norms appearing below

The next result was proved by Jacques Hadamard (1865–1963) in 1893.

then arise from the standard inner product on $\mathbf { F } ^ { n } .$ Recall that the notation $R _ { \cdot , k }$ in the proof below means the $k ^ { \mathrm { { t h } } }$ column of the matrix R (as was defined in 3.44).

<table><tr><td>9.66 Hadamard&#x27;s inequality</td>
</tr>
<tr><td>Suppose A is an n-by-n matrix. Let  $v _ { 1 } , \ldots , v _ { n }$  denote the columns of A. Then  $\vert \operatorname* { d e t } A \vert \leq \prod _ { k = 1 } ^ { n } \| v _ { k } \| .$ </td>
</tr>
</table>

Proof If A is not invertible, then det $A = 0$ and hence the desired inequality holds in this case.

Thus assume that A is invertible.

Thus assume that A is invertible. The QR factorization (7.58) tells us that there exist a unitary matrix Q and an upper-triangular matrix R whose diagonal contains only positive numbers such that $A = Q R$ We have

$$
\begin{array} { r l } { \operatorname* { d e t } A | = | \operatorname* { d e t } \langle \boldsymbol { Q } | \operatorname* { d e t } \boldsymbol { R } \rangle } & { } \\
 & { = | \operatorname* { d e t } \boldsymbol { R } | } \\
 & { = \displaystyle \prod _ { k = 1 } ^ { M } R _ { k , k } } \\
 & { \le \displaystyle \prod _ { k = 1 } ^ { M } | R _ { k , k } | } \\
 & { \le \displaystyle \prod _ { k = 1 } ^ { M } | R _ { k , k } | } \\
 & { = \displaystyle \prod _ { k = 1 } ^ { M } | Q R _ { k , k } | | } \\
 & { = \displaystyle \prod _ { k = 1 } ^ { M } | | Q R _ { k , k } | | } \\
 & { = \displaystyle \prod _ { k = 1 } ^ { M } | | R _ { k , k } | , } \end{array}
$$

where the first line comes from 9.49(b), the second line comes from 9.58, the third line comes from 9.48, and the fifth line holds because Q is an isometry.

–

To give a geometric interpretation to Hadamard's inequality, suppose $\mathbf { F } = \mathbf { R }$ Let $T \in \mathcal { L } ( \mathbf { R } ^ { n } )$ be the operator such that $T e _ { k } = v _ { k }$ for each $k = 1 , \ldots , n$ , where $e _ { 1 } , \ldots , e _ { n }$ is the standard basis of $\mathbf { R } ^ { n } .$ Then T maps the box $P ( e _ { 1 } , \ldots , e _ { n } )$ onto the parallelepiped $P ( v _ { 1 } , \ldots , v _ { n } )$ [see 7.102 and 7.105 for a review of this notation and terminology]. Because the box $P ( e _ { 1 } , \ldots , e _ { n } )$ has volume 1, this implies (by 9.61) that the parallelepiped $P ( v _ { 1 } , \ldots , v _ { n } )$ has volume |det $T | ,$ which equals |det A|. Thus Hadamard's inequality above can be interpreted to say that among all parallelepipeds whose edges have lengths $\| v _ { 1 } \| , \ldots , \| v _ { n } \|$ , the ones with largest volume have orthogonal edges (and thus have volume $\scriptstyle \prod _ { k = 1 } ^ { n } \| v _ { k } \| )$

For a necessary and sufficient condition for Hadamard's inequality to be an equality, see Exercise 18.

---

## 第 380 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } { \left( \begin{array} { l l l l l } { 1 } & { \beta _ { 1 } } & { \beta _ { 1 } ^ { 2 } } & { \cdots } & { \beta _ { 1 } ^ { n - 1 } } \\
 { 1 } & { \beta _ { 2 } } & { \beta _ { 2 } ^ { 2 } } & { \cdots } & { \beta _ { 2 } ^ { n - 1 } } \\
 & & & & \\
 & & { \ddots } & & \\
 & & & & \\
 { 1 } & { \beta _ { n } } & { \beta _ { n } ^ { 2 } } & { \cdots } & { \beta _ { n } ^ { n - 1 } } \end{array} \right) } = \prod _ { 1 \leq j < k \leq n } ( \beta _ { k } - \beta _ { j }

[Source visual] LADR4e.pdf: Source figure
Context: $$
T z ^ { k } = ( z - \beta _ { 1 } ) ( z - \beta _ { 2 } ) \cdots ( z - \beta _ { k } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
S p = { \big ( } p ( \beta _ { 1 } ) , \dots , p ( \beta _ { n } ) { \big ) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } A = ( \operatorname* { d e t } A ) ( \operatorname* { d e t } B ) = \operatorname* { d e t } C .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = { \mathcal { M } } ( S , ( 1 , z , \dots , z ^ { n - 1 } ) , ( e _ { 1 } , \dots , e _ { n } ) { \big ) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { \left( \begin{array} { c c c c c c c } { 1 } & { 0 } & { 0 } & { \cdots } & { 0 } & { 0 } \\ { 1 } & { \beta _ { 2 } - \beta _ { 1 } } & { 0 } & { \cdots } & { 0 } & { 0 } \\ { 1 } & { \beta _ { 3 } - \beta _ { 1 } } & { ( \beta _ { 3 } - \beta _ { 1 } ) ( \beta _ { 3 } - \beta _ { 2 } ) } & { \cdots } & { 0 } & { 0 } \\ & & & & { \ddots } & & \\ & & & & & { \ddots } & \\ { 1 } & { \beta _ { n } - \beta _ { 1 } } & { ( \beta _ { n } - \beta _ { 1 } ) ( \beta _ { n } - \b

The matrix in the next result is called the Vandermonde matrix. Vandermonde matrices have important applications in polynomial interpolation, the discrete Fourier transform, and other areas of mathematics. The proof of the next result is a nice illustration of the power of switching between matrices and linear maps.

9.67 determinant of Vandermonde matrix

Suppose $n > 1$ and $\beta _ { 1 } , \ldots , \beta _ { n } \in \mathbf { F }$ Then

$$
\operatorname* { d e t } { \left( \begin{array} { l l l l l } { 1 } & { \beta _ { 1 } } & { \beta _ { 1 } ^ { 2 } } & { \cdots } & { \beta _ { 1 } ^ { n - 1 } } \\
 { 1 } & { \beta _ { 2 } } & { \beta _ { 2 } ^ { 2 } } & { \cdots } & { \beta _ { 2 } ^ { n - 1 } } \\
 & & & & \\
 & & { \ddots } & & \\
 & & & & \\
 { 1 } & { \beta _ { n } } & { \beta _ { n } ^ { 2 } } & { \cdots } & { \beta _ { n } ^ { n - 1 } } \end{array} \right) } = \prod _ { 1 \leq j < k \leq n } ( \beta _ { k } - \beta _ { j } ) .

$$

Proof Let $1 , z , \ldots , z ^ { n - 1 }$ be the standard basis of $\mathcal { P } _ { n - 1 } ( \mathbf { F } )$ and let $e _ { 1 } , \ldots , e _ { n }$ denote the standard basis of $\mathbf { F } ^ { n } .$ Define a linear map $S \colon { \mathcal { P } } _ { n - 1 } ( \mathbf { F } ) \to \mathbf { F } ^ { n }$ by

$$
S p = { \big ( } p ( \beta _ { 1 } ) , \dots , p ( \beta _ { n } ) { \big ) } .
$$

Let A denote the Vandermonde matrix shown in the statement of this result. Note that

$$
A = { \mathcal { M } } ( S , ( 1 , z , \dots , z ^ { n - 1 } ) , ( e _ { 1 } , \dots , e _ { n } ) { \big ) } .

$$

Let $T \colon { \mathcal { P } } _ { n - 1 } ( \mathbf { F } ) \to { \mathcal { P } } _ { n - 1 } ( \mathbf { F } )$ be the operator on $\mathcal { P } _ { n - 1 } ( \mathbf { F } )$ such that $T 1 = 1$ and

$$
T z ^ { k } = ( z - \beta _ { 1 } ) ( z - \beta _ { 2 } ) \cdots ( z - \beta _ { k } )
$$

for $k = 1 , \ldots , n - 1$ . Let $B = \mathcal { M } \big ( T , ( 1 , z , \dots , z ^ { n - 1 } ) , ( 1 , z , \dots , z ^ { n - 1 } ) \big )$ . Then B is an upper-triangular matrix all of whose diagonal entries equal 1. Thus det $B = 1$ (by 9.48).

Let $C = \mathcal { M } ( S T , ( 1 , z , \dots , z ^ { n - 1 } ) , ( e _ { 1 } , \dots , e _ { n } ) )$ . Thus $C = A B ( \mathrm { b y } 3 . 8 1 )$ , which implies that

$$
\operatorname* { d e t } A = ( \operatorname* { d e t } A ) ( \operatorname* { d e t } B ) = \operatorname* { d e t } C .
$$

The definitions of C, S, and T show that

$$

The definitions of C, S, and T show that C equals

$$
\begin{array} { r } { \left( \begin{array} { c c c c c c c } { 1 } & { 0 } & { 0 } & { \cdots } & { 0 } & { 0 } \\
 { 1 } & { \beta _ { 2 } - \beta _ { 1 } } & { 0 } & { \cdots } & { 0 } & { 0 } \\
 { 1 } & { \beta _ { 3 } - \beta _ { 1 } } & { ( \beta _ { 3 } - \beta _ { 1 } ) ( \beta _ { 3 } - \beta _ { 2 } ) } & { \cdots } & { 0 } & { 0 } \\
 & & & & { \ddots } & & \\
 & & & & & { \ddots } & \\
 { 1 } & { \beta _ { n } - \beta _ { 1 } } & { ( \beta _ { n } - \beta _ { 1 } ) ( \beta _ { n } - \beta _ { 2 } ) } & { \cdots } & { ( \beta _ { n } - \beta _ { 1 } ) ( \beta _ { n } - \beta _ { 2 } ) \cdots ( \beta _ { n } - \beta _ { n - 1 } ) } \end{array} \right) } \end{array}
$$

Now det $A = \operatorname* { d e t } C = \prod _ { 1 \leq j < k \leq n } ( \beta _ { k }

} \end{array}
$$

Now det $A = \operatorname* { d e t } C = \prod _ { 1 \leq j < k \leq n } ( \beta _ { k } - \beta _ { j } )$ , where we have used 9.56(a) and 9.48. ■

---

## 第 381 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } { \Bigl ( } { \begin{array} { l l l } { v _ { m _ { 1 } } } & { \cdots } & { v _ { m _ { n } } } \end{array} } { \Bigr ) } = \left( \operatorname { s i g n } ( m _ { 1 } , \ldots , m _ { n } ) \right) \operatorname* { d e t } A .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } A = ( \operatorname* { d e t } A _ { 1 } ) \cdots ( \operatorname* { d e t } A _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
q ( z ) = { \frac { 1 } { p ( 0 ) } } z ^ { \dim V } p { \left( { \frac { 1 } { z } } \right) }
$$

Exercises 9C

1 Prove or give a counterexample: S, $T \in { \mathcal { L } } ( V ) \Longrightarrow \operatorname* { d e t } ( S + T ) = \operatorname* { d e t } S + \operatorname* { d e t } T$

2 Suppose the first column of a square matrix A consists of all zeros except possibly the first entry $A _ { 1 , 1 }$ . Let B be the matrix obtained from A by deleting the first row and the first column of A. Show that det $A = A _ { 1 , 1 }$ det B.

3 Suppose $T \in { \mathcal { L } } ( V )$ is nilpotent. Prove that det $( I + T ) = 1$

4 Suppose V is an inner product space and $S \in { \mathcal { L } } ( V )$ . Prove that S is unitary if and only if |det $S | = \| S \| = 1$

5 Suppose A is a block upper-triangular matrix

$$
A = \left( \begin{array} { c c c } { { A _ { 1 } } } & { { \ast } } \\
 { { } } & { { \ddots } } & { { } } \\
 { { 0 } } & { { } } & { { A _ { m } } } \end{array} \right) ,
$$

where each $A _ { k }$ along the diagonal is a square matrix.

Prove that

$$
\operatorname* { d e t } A = ( \operatorname* { d e t } A _ { 1 } ) \cdots ( \operatorname* { d e t } A _ { m } ) .
$$

Suppose $A = { \left( \begin{array} { l l l } { v _ { 1 } } & { \cdots } & { v _ { n } } \end{array} \right) }$ is an n-by-n matrix, with $v _ { k }$ denoting the $k ^ { \mathrm { t h } }$ column of A. Show that if $( m _ { 1 } , \ldots , m _ { n } ) \in { \mathrm { p e r m } } n .$ then

$$
\operatorname* { d e t } { \Bigl ( } { \begin{array} { l l l } { v _ { m _ { 1 } } } & { \cdots } & { v _ { m _ { n } } } \end{array} } { \Bigr ) } = \left( \operatorname { s i g n } ( m _ { 1 } , \ldots , m _ { n } ) \right) \operatorname* { d e t } A .
$$

Suppose $T \in { \mathcal { L } } ( V )$ is invertible. Let p denote the characteristic polynomial of T and let q denote the characteristic polynomial of $T ^ { - 1 }$ .

Let p denote the characteristic polynomial of T and let q denote the characteristic polynomial of $T ^ { - 1 }$ . Prove that

$$
q ( z ) = { \frac { 1 } { p ( 0 ) } } z ^ { \dim V } p { \left( { \frac { 1 } { z } } \right) }
$$

for all nonzero $z \in \mathbf { F } .$

8 Suppose $T \in { \mathcal { L } } ( V )$ is an operator with no eigenvalues (which implies that $\mathbf { F } = \mathbf { R } )$ . Prove that det $T > 0$

9 Suppose that V is a real vector space of even dimension, $T \in { \mathcal { L } } ( V )$ , and det $T < 0$ . Prove that T has at least two distinct eigenvalues.

10 Suppose V is a real vector space of odd dimension and $T \in { \mathcal { L } } ( V )$ . Without using the minimal polynomial, prove that T has an eigenvalue.

This result was previously proved without using determinants or the characteristic polynomial—see 5.34.

11 Prove or give a counterexample: If ${ \bf F } = { \bf R } , T \in \mathcal { L } ( V )$ , and det $T > 0$ , then T has a square root.

$I f \ \mathbf { F } = \mathbf { C } , T \in \mathcal { L } ( V )$ , and det $T \neq 0 ,$ then T has a square root (see 8.41).

6

7

---

## 第 382 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\vert \mathbf { d e t } T \vert = { \sqrt { \mathbf { d e t } ( T ^ { * } T ) } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname* { d e t } { \sqrt { T } } = { \sqrt { \operatorname* { d e t } T } } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
p ( z ) = \operatorname* { d e t } ( z S - T ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ ( x , y , z ) \in \mathbf { R } ^ { 3 } : { \frac { x ^ { 2 } } { a ^ { 2 } } } + { \frac { y ^ { 2 } } { b ^ { 2 } } } + { \frac { z ^ { 2 } } { c ^ { 2 } } } < 1 \right\}
$$

Suppose S, $T \in { \mathcal { L } } ( V )$ and S is invertible. Define $p \colon \mathbf { F }  \mathbf { F }$ by

$$
p ( z ) = \operatorname* { d e t } ( z S - T ) .
$$

Prove that p is a polynomial of degree dim V and that the coefficient of $z ^ { \dim V }$ in this polynomial is det S.

Suppose $\mathbf { F } = \mathbf { C } , T \in \mathcal { L } ( V )$ , and $n = \dim V > 2$ . Let $\lambda _ { 1 } , \ldots , \lambda _ { n }$ denote the eigenvalues of T, with each eigenvalue included as many times as its multiplicity.

(a) Find a formula for the coefficient of $z ^ { n - 2 }$ in the characteristic polynomial of T in terms of $\lambda _ { 1 } , \ldots , \lambda _ { n }$

(b) Find a formula for the coefficient of z in the characteristic polynomial of T in terms of $\lambda _ { 1 } , \ldots , \lambda _ { n }$

Suppose V is an inner product space and T is a positive operator on V. Prove that

$$
\operatorname* { d e t } { \sqrt { T } } = { \sqrt { \operatorname* { d e t } T } } .
$$

Suppose V is an inner product space and $T \in { \mathcal { L } } ( V )$ .

$$

Suppose V is an inner product space and $T \in { \mathcal { L } } ( V )$ . Use the polar decomposition to give a proof that

$$
\vert \mathbf { d e t } T \vert = { \sqrt { \mathbf { d e t } ( T ^ { * } T ) } }
$$

that is different from the proof given earlier (see 9.60).

Suppose $T \in { \mathcal { L } } ( V )$ . Define $g \colon \mathbf { F }  \mathbf { F }$ by $g ( x ) = \det ( I + x T )$ . Show that $g ^ { \prime } ( 0 ) = \mathbf { t r } T$

Look for a clean solution to this exercise, without using the explicit but complicated formula for the determinant of a matrix.

Suppose a, b, c are positive numbers. Find the volume of the ellipsoid

$$
\left\{ ( x , y , z ) \in \mathbf { R } ^ { 3 } : { \frac { x ^ { 2 } } { a ^ { 2 } } } + { \frac { y ^ { 2 } } { b ^ { 2 } } } + { \frac { z ^ { 2 } } { c ^ { 2 } } } < 1 \right\}
$$

by finding a set $\Omega \subseteq \mathbf { R } ^ { 3 }$ whose volume you know and an operator T on $\mathbf { R } ^ { 3 }$ such that $T ( \Omega )$ equals the ellipsoid above.

Suppose that A is an invertible square matrix.

Suppose that A is an invertible square matrix. Prove that Hadamard's inequality (9.66) is an equality if and only if each column of A is orthogonal to the other columns.

Suppose V is an inner product space, $e _ { 1 } , \ldots , e _ { n }$ is an orthonormal basis of V, and $T \in { \mathcal { L } } ( V )$ is a positive operator.

(a) Prove that det $\begin{array} { r } { T \leq \prod _ { k = 1 } ^ { n } \langle T e _ { k } , e _ { k } \rangle } \end{array}$

(b) Prove that if T is invertible, then the inequality in (a) is an equality if and only if $e _ { k }$ is an eigenvector of T for each $k = 1 , \ldots , n .$

13

12

14

15

16

17

18

19

---

## 第 383 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\vert \operatorname* { d e t } A \vert \leq c ^ { n } n ^ { n / 2 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\delta ( A B ) = \delta ( A ) \cdot \delta ( B )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\delta ( A ) = \operatorname* { d e t } A
$$

Suppose A is an n-by-n matrix, and suppose c is such that $| A _ { j , k } | \le c$ for all $j , k \in \{ 1 , \ldots , n \}$ . Prove that

$$
\vert \operatorname* { d e t } A \vert \leq c ^ { n } n ^ { n / 2 } .
$$

The formula for the determinant of a matrix (9.46) shows that |det $A | \leq c ^ { n } n ! .$ However, the estimate given by this exercise is much better. For example, if $c = 1$ and $n = 1 0 0 ,$ then $c ^ { n } n ! \approx 1 0 ^ { 1 5 8 } ,$ but the estimate given by this exercise is the much smaller number $1 0 ^ { 1 0 0 } .$ If n is an integer power of 2, then the inequality above is sharp and cannot be improved.

Suppose n is a positive integer and $\delta \colon \mathbf { C } ^ { n , n } \to \mathbf { C }$ is a function such that

$$
\delta ( A B ) = \delta ( A ) \cdot \delta ( B )
$$

for all A, $B \in { \mathbf { C } } ^ { n , n }$ and $\delta ( A )$ equals the product of the diagonal entries of A for each diagonal matrix $A \in \mathbf { C } ^ { n , n }$ .

Prove that

$$
\delta ( A ) = \operatorname* { d e t } A
$$

for all $A \in \mathbf { C } ^ { n , n }$

Recall that ${ \bf { C } } ^ { n , n }$ denotes the set of n-by-n matrices with entries in C. This exercise shows that the determinant is the unique function defined on square matrices that is multiplicative and has the desired behavior on diagonal matrices. This result is analogous to Exercise 10 in Section 8D, which shows that the trace is uniquely determined by its algebraic properties.

I find that in my own elementary lectures, I have, for pedagogical reasons, pushed determinants more and more into the background. Too often I have had the experience that, while the students acquired facility with the formulas, which are so useful in abbreviating long expressions, they often failed to gain familiarity with their meaning, and skill in manipulation prevented the student from going into all the details of the subject and so gaining a mastery.

—Elementary Mathematics from an Advanced Standpoint: Geometry, Felix Klein

20

21

---

## 第 384 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda ( v \otimes w ) = ( \lambda v ) \otimes w = v \otimes ( \lambda w )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( v _ { 1 } + v _ { 2 } ) \otimes w = v _ { 1 } \otimes w + v _ { 2 } \otimes w \quad { \mathrm { a n d } } \quad v \otimes ( w _ { 1 } + w _ { 2 } ) = v \otimes w _ { 1 } + v \otimes w _ { 2 } .
$$

9D Tensor Products

Tensor Product of Two Vector Spaces

The motivation for our next topic comes from wanting to form the product of a vector $v \in V$ and a vector $w \in W .$ This product will be denoted by $v \otimes w .$ pronounced $^ { * * } v$ tensor $w ^ { \prime } ,$ and will be an element of some new vector space called V ø W (also pronounced “V tensor W ").

We already have a vector space $V \times W$ (see Section 3E), called the product of V and W. However, $V \times W$ will not serve our purposes here because it does not provide a natural way to multiply an element of V by an element of W. We would like our tensor product to satisfy some of the usual properties of multiplication. For example, we would like the distributive property to be satisfied, meaning that if $v _ { 1 } , v _ { 2 } , v \in V$ and $w _ { 1 } , w _ { 2 } , w \in W$ , then

$$
( v _ { 1 } + v _ { 2 } ) \otimes w = v _ { 1 } \otimes w + v _ { 2 } \otimes w \quad { \mathrm { a n d } } \quad v \otimes ( w _ { 1 } + w _ { 2 } ) = v \otimes w _ { 1 } + v \otimes w _ { 2 } .
$$

We would also like scalar multiplica- To produce ⊗ in TEX, type \otimes.

$$

We would also like scalar multiplica- To produce ⊗ in TEX, type \otimes. tion to interact well with this new multiplication, meaning that

$$
\lambda ( v \otimes w ) = ( \lambda v ) \otimes w = v \otimes ( \lambda w )
$$

for all $\lambda \in \mathbf { F } , v \in V ,$ and $w \in W .$

Furthermore, it would be nice if each basis of V when combined with each basis of W produced a basis of V ø W. Specifically, if $e _ { 1 } , \ldots , e _ { m }$ is a basis of V and $f _ { 1 } , \ldots , f _ { n }$ is a basis of W, then we would like a list (in any order) consisting of $e _ { j } \otimes f _ { k }$ , as j ranges from 1 to m and k ranges from 1 to n, to be a basis of Vø W. This implies that dim(V ø W) should equal (dim V) (dim W). Recall that dim $( V \times W ) = \dim V + \dim W$ (see 3.92), which shows that the product $V \times W$ will not serve our purposes here.

To produce a vector space whose dimension is (dim V) (dim W) in a natural fashion from V and W, we look at the vector space of bilinear functionals, as defined below.

To produce a vector space whose dimension is (dim V) (dim W) in a natural fashion from V and W, we look at the vector space of bilinear functionals, as defined below.



If $W = V$ , then a bilinear functional on V × W is a bilinear form; see 9.1.

The operations of addition and scalar multiplication on ${ \mathcal { B } } ( V , W )$ are defined to be the usual operations of addition and scalar multiplication of functions. As you can verify, these operations make ${ \mathcal { B } } ( V , W )$ into a vector space whose additive identity is the zero function from $V \times W$ to F.

---

## 第 385 页

Section 9D   Tensor Products    371


 9.69  example: bilinear functionals

• Suppose 𝜑∈𝑉′ and 𝜏∈𝑊′. Define 𝛽∶𝑉× 𝑊→𝐅by 𝛽(𝑣, 𝑤) = 𝜑(𝑣)𝜏(𝑤).
  Then 𝛽is a bilinear functional on 𝑉× 𝑊.
• Suppose 𝑣∈𝑉and 𝑤∈𝑊. Define 𝛽∶𝑉′× 𝑊′ →𝐅by 𝛽(𝜑, 𝜏) = 𝜑(𝑣)𝜏(𝑤).
  Then 𝛽is a bilinear functional on 𝑉′× 𝑊′.
• Define 𝛽∶𝑉× 𝑉′ →𝐅by 𝛽(𝑣, 𝜑) = 𝜑(𝑣). Then 𝛽is a bilinear functional on
 𝑉× 𝑉′.
• Suppose 𝜑∈𝑉′. Define 𝛽∶𝑉× ℒ(𝑉) →𝐅by 𝛽(𝑣, 𝑇) = 𝜑(𝑇𝑣). Then 𝛽is a
   bilinear functional on 𝑉× ℒ(𝑉).
• Suppose 𝑚and 𝑛are positive integers.

Then 𝛽is a
   bilinear functional on 𝑉× ℒ(𝑉).
• Suppose 𝑚and 𝑛are positive integers. Define 𝛽∶𝐅𝑚,𝑛×𝐅𝑛,𝑚→𝐅by 𝛽(𝐴, 𝐵) =
   tr(𝐴𝐵). Then 𝛽is a bilinear functional on 𝐅𝑚,𝑛× 𝐅𝑛,𝑚.

  9.70  dimension of the vector space of bilinear functionals

 dim ℬ(𝑉, 𝑊) = (dim 𝑉)(dim 𝑊).

Proof  Let 𝑒1, … , 𝑒𝑚be a basis of 𝑉and 𝑓1, … , 𝑓𝑛be a basis of 𝑊. For a bilinear
functional 𝛽∈ℬ(𝑉, 𝑊), let ℳ(𝛽) be the 𝑚-by-𝑛matrix whose entry in row 𝑗,
column 𝑘is 𝛽(𝑒𝑗, 𝑓𝑘). The map 𝛽↦ℳ(𝛽) is a linear map of ℬ(𝑉, 𝑊) into 𝐅𝑚,𝑛.

The map 𝛽↦ℳ(𝛽) is a linear map of ℬ(𝑉, 𝑊) into 𝐅𝑚,𝑛.
   For a matrix 𝐶∈𝐅𝑚,𝑛, define a bilinear functional 𝛽𝐶on 𝑉× 𝑊by

                                                    𝑛  𝑚
          𝛽𝐶(𝑎1𝑒1 + ⋯+ 𝑎𝑚𝑒𝑚, 𝑏1 𝑓1 + ⋯+ 𝑏𝑛𝑓𝑛) = ∑ ∑ 𝐶𝑗,𝑘𝑎𝑗𝑏𝑘
                                                    𝑘=1 𝑗= 1
for 𝑎1, … , 𝑎𝑚, 𝑏1, … , 𝑏𝑛∈𝐅.
   The linear map 𝛽↦ℳ(𝛽) from ℬ(𝑉, 𝑊) to 𝐅𝑚,𝑛and the linear map 𝐶↦𝛽𝐶
from 𝐅𝑚,𝑛to ℬ(𝑉, 𝑊) are inverses of each other because 𝛽ℳ(𝛽) = 𝛽for all
𝛽∈ℬ(𝑉, 𝑊) and ℳ(𝛽𝐶) = 𝐶for all 𝐶∈𝐅𝑚,𝑛, as you should verify.

Thus both maps are isomorphisms and the two spaces that they connect have the
same dimension. Hence dim ℬ(𝑉, 𝑊) = dim 𝐅𝑚,𝑛= 𝑚𝑛= (dim 𝑉)(dim 𝑊).

   Several different definitions of 𝑉⊗𝑊appear in the mathematical literature.
These definitions are equivalent to each other, at least in the finite-dimensional
context, because any two vector spaces of the same dimension are isomorphic.
   The result above states that ℬ(𝑉, 𝑊) has the dimension that we seek, as do
                    𝑉,dimℒ(𝑉, 𝑊) and 𝐅dim     𝑊. Thus it may be tempting to define 𝑉⊗𝑊to be ℬ(𝑉, 𝑊)
or ℒ(𝑉, 𝑊) or 𝐅dim 𝑉,dim 𝑊. However, none of those definitions would lead to a
basis-free definition of 𝑣⊗𝑤for 𝑣∈𝑉and 𝑤∈𝑊.
   The following definition, while it may seem a bit strange and abstract at first,
has the huge advantage that it defines 𝑣⊗𝑤in a basis-free fashion. We define
𝑉⊗𝑊to be the vector space of bilinear functionals on 𝑉′× 𝑊′ instead of the
more tempting choice of the vector space of bilinear functionals on 𝑉× 𝑊.

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 386 页

We can quickly prove that the definition of Vø W gives it the desired dimension.



Proof Because a vector space and its dual have the same dimension (by 3.111), we have dim $V ^ { \prime } = \dim V$ and dim $W ^ { \prime } = \dim W .$ Thus 9.70 tells us that the dimension of $\mathcal { B } ( V ^ { \prime } , W ^ { \prime } )$ equals (dim V) (dim W). ■

To understand the definition of the tensor product $v \otimes$ w of two vectors $v \in V$ and $w \in W .$ , focus on the kind of object it is. An element of $V \otimes$ W is a bilinear functional on $V ^ { \prime } { \times } W ^ { \prime } ,$ and in particular it is a function from $V ^ { \prime } \times W ^ { \prime }$ to F. Thus for each element of $V ^ { \prime } \times W ^ { \prime } ,$ it should produce an element of F. The definition above has this behavior, because v ø w applied to a typical element $( \varphi , \tau )$ of $V ^ { \prime } \times W ^ { \prime }$ produces the number $\varphi ( v ) \tau ( w )$

The somewhat abstract nature of $v \otimes w$ should not matter. The important point is the behavior of these objects. The next result shows that tensor products of vectors have the desired bilinearity properties.

---

## 第 387 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\} \neq V \otimes W .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi _ { j } ( e _ { k } ) = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k } \end{array} \right. } \quad { \mathrm { a n d } } \quad \tau _ { j } ( f _ { k } ) = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k , } \end{array} \right. }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { k = 1 } ^ { n } \sum _ { j \mathop { = } 1 } ^ { m } a _ { j , k } ( e _ { j } \otimes f _ { k } ) = 0 .
$$

Lists are, by definition, ordered. The order matters when, for example, we form the matrix of an operator with respect to a basis. For lists in this section with two indices, such as $\{ e _ { j } \otimes f _ { k } \} _ { j = 1 , . . . , m ; k = 1 , . . . , n }$ in the next result, the ordering does not matter and we do not specify $\mathrm { i t { \mathrm { - } j u s t } }$ choose any convenient ordering.

The linear independence of elements of V ø W in (a) of the result below captures the idea that there are no relationships among vectors in $V \otimes$ W other than the relationships that come from bilinearity of the tensor product (see 9.73) and the relationships that may be present due to linear dependence of a list of vectors in V or a list of vectors in W.



Proof To prove (a), suppose $e _ { 1 } , \ldots , e _ { m }$ and $f _ { 1 } , \ldots , f _ { n }$ are both linearly independent lists.

This linear independence and the linear map lemma (3.4) imply that there exist $\varphi _ { 1 } , \ldots , \varphi _ { m } \in V ^ { \prime }$ and $\tau _ { 1 } , \ldots , \tau _ { n } \in W ^ { \prime }$ such that

$$
\varphi _ { j } ( e _ { k } ) = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k } \end{array} \right. } \quad { \mathrm { a n d } } \quad \tau _ { j } ( f _ { k } ) = { \left\{ \begin{array} { l l } { 1 } & { { \mathrm { i f ~ } } j = k , } \\
 { 0 } & { { \mathrm { i f ~ } } j \neq k , } \end{array} \right. }
$$

where $j , k \in \{ 1 , \ldots , m \}$ in the first equation and $j , k \in \left\{ 1 , \ldots , n \right\}$ in the second equation.

Suppose $\{ a _ { j , k } \} _ { j = 1 , \dots , m ; k = 1 , \dots , n }$ is a list of scalars such that

$$
\sum _ { k = 1 } ^ { n } \sum _ { j \mathop { = } 1 } ^ { m } a _ { j , k } ( e _ { j } \otimes f _ { k } ) = 0 .
$$

Note that $( e _ { j } \otimes f _ { k } ) ( \varphi _ { M } , \tau _ { N } )$ equals 1 if $j = M$ and $k = N$ , and equals 0 otherwise. Thus applying both sides of 9.75 to $( \varphi _ { M } , \tau _ { N } )$ shows that $a _ { M , N } = 0$ , proving that $\{ e _ { j } \otimes f _ { k } \} _ { j = 1 , . . . , m ; k = 1 , . . . , n }$ is linearly independent.

Now (b) follows from (a), the equation dim $V \otimes W = ( \dim V )$ (dim W) [see 9.72], and the result that a linearly independent list of the right length is a basis (see 2.38). ■

Every element of $V \otimes W$ is a finite sum of elements of the form $v \otimes w .$ where $v \in V$ and $w \in W .$ ,as implied by (b) in the result above.

However, if dim $V > 1$ and dim $W > 1$ , then Exercise 4 shows that

$$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\} \neq V \otimes W .
$$

---

## 第 388 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { v \otimes w = \left( \displaystyle \sum _ { j = 1 } ^ { m } v _ { j } e _ { j } \right) \otimes \left( \displaystyle \sum _ { k = 1 } ^ { n } w _ { k } f _ { k } \right) } } \\
 { { = \displaystyle \sum _ { k = 1 } ^ { n } \displaystyle \sum _ { j = 1 } ^ { m } ( v _ { j } w _ { k } ) ( e _ { j } \otimes f _ { k } ) . } } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler 9.76 example: tensor product of element of $\mathbf { F } ^ { m }$ with element of $\mathbf { F } ^ { n }$
Structured table: <table><tr><td>9.77 definition: bilinear map</td>
</tr>
<tr><td>A bilinear map from  $V \times W$  to a vector space U is a function Γ:  $V \times W \to U$  such that  $v \mapsto \Gamma ( v , w )$  is a linear map from V to U for each  $w \in W$  and  $w \mapsto \Gamma ( v , w )$  is a linear map from W to U for each  $v \in V .$ </td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \left( \begin{array} { l l l } { v _ { 1 } w _ { 1 } } & { \cdots } & { v _ { 1 } w _ { n } } \\
 & { \ddots } \\
 & { \ddots } \\
 { v _ { m } w _ { 1 } } & { \cdots } & { v _ { m } w _ { n } } \end{array} \right) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = ( v _ { 1 } , \ldots , v _ { m } ) \in \mathbf { F } ^ { m } \quad { \mathrm { a n d } } \quad w = ( w _ { 1 } , \ldots , w _ { n } ) \in \mathbf { F } ^ { n } .
$$

[图像描述] part03_be562b328eabf351e6c384017ee56080d885638def4d58deabfc0e56b4697d42.jpg

黄色高亮的「定义框」，淡黄标题条内斜体写着 9.77 definition: bilinear map，正文为：从 V×W 到向量空间 U 的双线性映射是函数 Γ: V×W→U，使对每个 w∈W 有 v↦Γ(v,w) 是 V 到 U 的线性映射，且对每个 v∈V 有 w↦Γ(v,w) 是 W 到 U 的线性映射。

<table><tr><td>9.77 definition: bilinear map</td>
</tr>
<tr><td>A bilinear map from  $V \times W$  to a vector space U is a function Γ:  $V \times W \to U$  such that  $v \mapsto \Gamma ( v , w )$  is a linear map from V to U for each  $w \in W$  and  $w \mapsto \Gamma ( v , w )$  is a linear map from W to U for each  $v \in V .$ </td>
</tr>
</table>

9.76 example: tensor product of element of $\mathbf { F } ^ { m }$ with element of $\mathbf { F } ^ { n }$

Suppose m and n are positive integers. Let $e _ { 1 } , \ldots , e _ { m }$ denote the standard basis of $\mathbf { F } ^ { m }$ and let $f _ { 1 } , \ldots , f _ { n }$ denote the standard basis of $\mathbf { F } ^ { n } .$ Suppose

$$
v = ( v _ { 1 } , \ldots , v _ { m } ) \in \mathbf { F } ^ { m } \quad { \mathrm { a n d } } \quad w = ( w _ { 1 } , \ldots , w _ { n } ) \in \mathbf { F } ^ { n } .

$$

Then

$$
\begin{array} { c } { { v \otimes w = \left( \displaystyle \sum _ { j = 1 } ^ { m } v _ { j } e _ { j } \right) \otimes \left( \displaystyle \sum _ { k = 1 } ^ { n } w _ { k } f _ { k } \right) } } \\
 { { = \displaystyle \sum _ { k = 1 } ^ { n } \displaystyle \sum _ { j = 1 } ^ { m } ( v _ { j } w _ { k } ) ( e _ { j } \otimes f _ { k } ) . } } \end{array}
$$

Thus with respect to the basis $\{ e _ { j } \otimes f _ { k } \} _ { j = 1 , \dots , m ; k = 1 , \dots , n }$ of $\mathbf { F } ^ { m } \otimes \mathbf { F } ^ { n }$ provided by $9 .

7 4 ( \mathrm { b } )$ , the coefficients of $v \otimes$ w are the numbers $\{ v _ { j } w _ { k } \} _ { j = 1 , \dots , m ; k = 1 , \dots , n }$ If instead of writing these numbers in a list, we write them in an m-by-n matrix with $v _ { j } w _ { k }$ in row j, column k, then we can identify $v \otimes$ w with the $m { \mathrm { - } } \mathbf { b y } { \mathrm { - } } n$ matrix

$$
{ \left( \begin{array} { l l l } { v _ { 1 } w _ { 1 } } & { \cdots } & { v _ { 1 } w _ { n } } \\
 & { \ddots } \\
 & { \ddots } \\
 { v _ { m } w _ { 1 } } & { \cdots } & { v _ { m } w _ { n } } \end{array} \right) } .
$$

See Exercises 5 and 6 for practice in using the identification from the example above.

We now define bilinear maps, which differ from bilinear functionals in that the target space can be an arbitrary vector space rather than just the scalar field.

9.78 example: bilinear maps

• Every bilinear functional on $V \times W$ is a bilinear map from $V \times W$ to F.

• The function Γ : $V \times W \to V \otimes$ W defined by $\Gamma ( v , w ) = v \otimes w$ is a bilinear map from $V \times W$ to V øW (by 9.73).

• The function Γ : $\mathcal { L } ( V ) \times \mathcal { L } ( V )  \mathcal { L } ( V )$ defined by $\Gamma ( S , T ) = S T$ is a bilinear map from $\mathcal { L } ( V ) \times \mathcal { L } ( V ) \mathrm { t o } \mathcal { L } ( V )$

• The function Γ : $V \times { \mathcal { L } } ( V , W ) \to W$ defined by $\Gamma ( v , T ) = T v$ is a bilinear map from $V \times { \mathcal { L } } ( V , W )$ to W.

---

## 第 389 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { { \displaystyle { \hat { \Gamma } } ( v \otimes w ) = { \hat { \Gamma } } \Bigg ( \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } ( a _ { j } b _ { k } ) ( e _ { j } \otimes f _ { k } ) \Bigg ) } } \\ { ~ } \\ { { \displaystyle ~ = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } a _ { j } b _ { k } { \hat { \Gamma } } ( e _ { j } \otimes f _ { k } ) } } \\ { { \displaystyle ~ = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } a _ { j } b _ { k } { \Gamma } ( e _ { j

[Source visual] LADR4e.pdf: Source figure
Context: $$
\hat { \Gamma } ( e _ { j } \otimes f _ { k } ) = { \Gamma } ( e _ { j } , f _ { k } )
$$

Tensor products allow us to convert bilinear maps on $V \times W$ into linear maps on Vø W (and vice versa), as shown by the next result. In the mathematical literature, (a) of the result below is called the “universal property" of tensor products.



Proof Let $e _ { 1 } , \ldots , e _ { m }$ be a basis of V and let $f _ { 1 } , \ldots , f _ { n }$ be a basis of W. By the linear map lemma (3.4) and 9.74(b), there exists a unique linear map ${ \hat { \Gamma } } \colon V \otimes W \to U$ such that

$$
\hat { \Gamma } ( e _ { j } \otimes f _ { k } ) = { \Gamma } ( e _ { j } , f _ { k } )
$$

for all $j \in \left\{ 1 , \ldots , m \right\}$ and $k \in \{ 1 , \ldots , n \}$

Now suppose $( v , w ) \in V \times W .$ There exist $a _ { 1 } , \ldots , a _ { m } , b _ { 1 } , \ldots , b _ { n } \in \mathbf { F }$ such that $v = a _ { 1 } e _ { 1 } + \cdots + a _ { m } e _ { m }$ and $w = b _ { 1 } f _ { 1 } + \cdots + b _ { n } f _ { n }$ .

Thus

$$
\begin{array} { l } { { \displaystyle { \hat { \Gamma } } ( v \otimes w ) = { \hat { \Gamma } } \Bigg ( \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } ( a _ { j } b _ { k } ) ( e _ { j } \otimes f _ { k } ) \Bigg ) } } \\
 { ~ } \\
 { { \displaystyle ~ = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } a _ { j } b _ { k } { \hat { \Gamma } } ( e _ { j } \otimes f _ { k } ) } } \\
 { { \displaystyle ~ = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } a _ { j } b _ { k } { \Gamma } ( e _ { j } , f _ { k } ) } } \\
 { ~ } \\
 { { \displaystyle ~ = { \Gamma } ( v , w ) } , } \end{array}
$$

as desired, where the second line holds because $\hat { \Gamma }$ is linear, the third line holds by the definition of $\hat { \Gamma }$ , and the fourth line holds because Γ is bilinear.

The uniqueness of the linear map $\hat { \Gamma }$ satisfying $\hat { \Gamma } ( v \otimes w ) = \Gamma ( v , w )$ follows from 9.74(b), completing the proof of (a).

To prove (b), define a function $T ^ { \# } \colon V \times W \to U$ by $T ^ { \# } ( v , w ) = T ( v \otimes w )$ for all $( v , w ) \in V \times W$ . The bilinearity of the tensor product (see 9.73) and the linearity of T imply that $T ^ { \# }$ is bilinear.

Clearly the choice of $T ^ { \# }$ that satisfies the conditions is unique.

---

## 第 390 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \langle v \otimes w , u \otimes x \rangle = \biggl \langle \displaystyle \sum _ { j = 1 } ^ { m } v _ { j } e _ { j } \otimes \sum _ { k = 1 } ^ { n } w _ { k } f _ { k , j } , \sum _ { j = 1 } ^ { m } u _ { j } e _ { j } \otimes \sum _ { k = 1 } ^ { n } x _ { k } f _ { k } \biggr \rangle } \\ & { \qquad = \biggl \langle \displaystyle \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } v _ { j } w _ { k } e _ { j } \otimes f _ { k } , \sum _ { k = 1 } ^ { n } \sum _ {

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left. \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } b _ { j , k } e _ { j } \otimes f _ { k } , \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } c _ { j , k } e _ { j } \otimes f _ { k } \right. = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } b _ { j , k } { \overline { { c _ { j , k } } } } .\tag{9.81}
$$

To prove 9.79(a), we could not just define $\hat { \Gamma } ( v \otimes w ) = \Gamma ( v , w )$ for all $v \in V$ and $w \in W$ (and then extend $\hat { \Gamma }$ linearly to all of $V \otimes W )$ because elements of V ø W do not have unique representations as finite sums of elements of the form v ø w. Our proof used a basis of $V$ and a basis of W to get around this problem.

Although our construction of $\hat { \Gamma }$ in the proof of 9.79(a) depended on a basis of V and a basis of W, the equation $\hat { \Gamma } ( v \otimes \stackrel { \cdot } { w } ) = \Gamma ( v , w )$ that holds for all $v \in V$ and $w \in W$ shows that $\hat { \Gamma }$ does not depend on the choice of bases for V and W.

Tensor Product of Inner Product Spaces

The result below features three inner products—one on $V \otimes W ,$ one on $V ,$ and one on W, although we use the same symbol $\langle \cdot , \cdot \rangle$ for all three inner products.



Proof Suppose $e _ { 1 } , \ldots , e _ { m }$ is an orthonormal basis of V and $f _ { 1 } , \ldots , f _ { n }$ is an orthonormal basis of W. Define an inner product on V ø W by

$$
\left.

\sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } b _ { j , k } e _ { j } \otimes f _ { k } , \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } c _ { j , k } e _ { j } \otimes f _ { k } \right. = \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } b _ { j , k } { \overline { { c _ { j , k } } } } .\tag{9.81}
$$

The straightforward verification that 9.81 defines an inner product on V ø W is left to the reader [use 9.74(b)].

Suppose that $v , u \in V$ and $w , x \in W$ Let $v _ { 1 } , \dots , v _ { m } \ \in \ \mathbf { F }$ be such that $v = v _ { 1 } e _ { 1 } + \cdots + v _ { m } e _ { m }$ , with similar expressions for $u , w ,$ and x. Then

$$
\begin{array} { r l } & { \langle v \otimes w , u \otimes x \rangle = \biggl \langle \displaystyle \sum _ { j = 1 } ^ { m } v _ { j } e _ { j } \otimes \sum _ { k = 1 } ^ { n } w _ { k } f _ { k , j } ,

j } , \sum _ { j = 1 } ^ { m } u _ { j } e _ { j } \otimes \sum _ { k = 1 } ^ { n } x _ { k } f _ { k } \biggr \rangle } \\
 & { \qquad = \biggl \langle \displaystyle \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } v _ { j } w _ { k } e _ { j } \otimes f _ { k } , \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } u _ { j } x _ { k } e _ { j } \otimes f _ { k } \biggr \rangle } \\
 & { \qquad = \displaystyle \sum _ { k = 1 } ^ { n } \sum _ { j = 1 } ^ { m } v _ { j } \overline { { u _ { j } } } w _ { k } \overline { { x _ { k } } } } \\
 & { \qquad = \biggl ( \displaystyle \sum _ { j = 1 } ^ { m } v _ { j } \overline { { u _ { j } } } \biggr ) \biggl ( \sum _ { k = 1 } ^ { n } w _ { k } \overline { { x _ { k } } } \biggr ) } \\
 & { \qquad = \langle v , u \rangle \langle w , x \rangle . }

u \rangle \langle w , x \rangle . } \end{array}
$$

There is only one inner product on Vø W such that $\langle v \otimes w , u \otimes x \rangle = \langle v , u \rangle \langle w , x \rangle$ for all $v , u \in V$ and $w , x \in W$ because every element of V ø W can be written as a linear combination of elements of the form v ⊗ w [by 9.74(b)]. ■

---

## 第 391 页

The definition below of a natural inner product on $V \otimes W$ is now justified by 9.80. We could not have simply defined $\langle v \otimes w , u \otimes x \rangle$ to be $\langle v , u \rangle \langle w , x \rangle$ (and then used additivity in each slot separately to extend the definition to $V \otimes W )$ without some proof because elements of V ø W do not have unique representations as finite sums of elements of the form v ø w.

---

## 第 392 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathcal { B } } ( V _ { 1 } , \ldots , V _ { m } ) = ( \dim V _ { 1 } ) \cdots ( \dim V _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\beta ( v _ { 1 } , \ldots , v _ { m } ) = \varphi _ { 1 } ( v _ { 1 } ) \times \cdots \times \varphi _ { m } ( v _ { m } ) .
$$

Tensor Product of Multiple Vector Spaces

We have been discussing properties of the tensor product of two finite-dimensional vector spaces. Now we turn our attention to the tensor product of multiple finitedimensional vector spaces. This generalization requires no new ideas, only some slightly more complicated notation. Readers with a good understanding of the tensor product of two vector spaces should be able to make the extension to the tensor product of more than two vector spaces.

Thus in this subsection, no proofs will be provided. The definitions and the statements of results that will be provided should be enough information to enable readers to fill in the details, using what has already been learned about the tensor product of two vector spaces.

We begin with the following notational assumption.



The notion of an m-linear functional, which we are about to define, generalizes the notion of a bilinear functional (see 9.68). Recall that the use of the word “functional" indicates that we are mapping into the scalar field F. Recall also that the terminology “m-linear form" is used in the special case $V _ { 1 } = \cdots = V _ { m }$ (see 9.25). The notation $\mathcal { B } ( V _ { 1 } , \ldots , V _ { m } )$ generalizes our previous notation ${ \mathcal { B } } ( V , W )$

9.86 example: m-linear functional

Suppose $\varphi _ { k } \in V _ { k } ^ { \prime }$ for each $k \in \{ 1 , \ldots , m \}$ . Define $\beta \colon V _ { 1 } \times \cdots \times V _ { m } \to \mathbf { F }$ by

$$
\beta ( v _ { 1 } , \ldots , v _ { m } ) = \varphi _ { 1 } ( v _ { 1 } ) \times \cdots \times \varphi _ { m } ( v _ { m } ) .
$$

Then $\beta$ is an m-linear functional on $V _ { 1 } \times \cdots \times V _ { m }$

The next result can be proved by imitating the proof of 9.70

$$
{ \mathcal { B } } ( V _ { 1 } , \ldots , V _ { m } ) = ( \dim V _ { 1 } ) \cdots ( \dim V _ { m } ) .
$$

---

## 第 393 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
e _ { j _ { 1 } } ^ { 1 } \otimes e _ { j _ { 2 } } ^ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
e _ { 1 } ^ { 1 } , \ldots , e _ { n _ { 1 } } ^ { 1 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
j _ { 1 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
j _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 1 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ e _ { j _ { 1 } } ^ { \bar { 1 } } \otimes e _ { j _ { 2 } } ^ { 2 } \} _ { j _ { 1 } = 1 , \dots , n _ { 1 } ; j _ { 2 } = 1 , \dots , n _ { 2 } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
e _ { 1 } ^ { 2 } , \ldots , e _ { n _ { 2 } } ^ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 1 } \otimes V _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 1 } \stackrel { { \bf \Delta } } { \otimes } V _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
n _ { 1 } { \mathrm { - } } \mathsf { b y } { \mathrm { - } } n _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
m = 2
$$

Now we can define the tensor product of multiple vector spaces and the tensor product of elements of those vector spaces. The following definition is completely analogous to our previous definition (9.71) in the case $m = 2$



The next result can be proved by following the pattern of the proof of the analogous result when m = 2 (see 9.72).



Our next result generalizes 9.74.

$$
m = 2
$$

$$
e _ { 1 } ^ { 1 } , \ldots , e _ { n _ { 1 } } ^ { 1 }
$$

$$
V _ { 1 }
$$

$$
e _ { 1 } ^ { 2 } , \ldots , e _ { n _ { 2 } } ^ { 2 }
$$

$$
V _ { 2 }
$$

$$
\{ e _ { j _ { 1 } } ^ { \bar { 1 } } \otimes e _ { j _ { 2 } } ^ { 2 } \} _ { j _ { 1 } = 1 , \dots , n _ { 1 } ; j _ { 2 } = 1 , \dots , n _ { 2 } }
$$

$$
V _ { 1 } \stackrel { { \bf \Delta } } { \otimes } V _ { 2 }
$$

$$
e _ { j _ { 1 } } ^ { 1 } \otimes e _ { j _ { 2 } } ^ { 2 }
$$

$$
n _ { 1 } { \mathrm { - } } \mathsf { b y } { \mathrm { - } } n _ { 2 }
$$

$$
j _ { 1 }
$$

$$
j _ { 2 }
$$

$$
V _ { 1 } \otimes V _ { 2 }
$$

If $m > 2$ , then the result above shows that we need an array specified by m indices to represent an arbitrary element of $V _ { 1 } \otimes \cdots \otimes V _ { m }$ .

Thus tensor products may appear when we deal with objects specified by arrays with multiple indices.

The next definition generalizes the notion of a bilinear map (see 9.77). As with bilinear maps, the target space can be an arbitrary vector space.

---

## 第 394 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\} \neq V \otimes W .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } \otimes w _ { 1 } + \cdots + v _ { m } \otimes w _ { m } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } \otimes w _ { 1 } + v _ { 2 } \otimes w _ { 2 } + v _ { 3 } \otimes w _ { 3 } = 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\}
$$

The next result can be proved by following the pattern of the proof of 9.79



See Exercises 12 and 13 for tensor products of multiple inner product spaces.

Exercises 9D

1 Suppose $v \in V$ and $w \in W .$ Prove that $v \otimes w = 0 \mathrm { i f }$ and only if $v = 0$ or $w = 0 .$

2 Give an example of six distinct vectors $v _ { 1 } , v _ { 2 } , v _ { 3 } , w _ { 1 } , w _ { 2 } , w _ { 3 }$ in $\mathbf { R } ^ { 3 }$ such that

$$
v _ { 1 } \otimes w _ { 1 } + v _ { 2 } \otimes w _ { 2 } + v _ { 3 } \otimes w _ { 3 } = 0
$$

but none of $v _ { 1 } \otimes w _ { 1 } , v _ { 2 } \otimes w _ { 2 } , v _ { 3 } \otimes w _ { 3 }$ is a scalar multiple of another element of this list.

3 Suppose that $v _ { 1 } , \dots , v _ { m }$ is a linearly independent list in V. Suppose also that $w _ { 1 } , \ldots , w _ { m }$ is a list in W such that

$$
v _ { 1 } \otimes w _ { 1 } + \cdots + v _ { m } \otimes w _ { m } = 0 .

$$

Prove that $w _ { 1 } = \cdots = w _ { m } = 0 .$

4 Suppose dim $V > 1$ and dim $W > 1$ . Prove that

$$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\}
$$

is not a subspace of $V \otimes W .$

This exercise implies that if dim $V > 1$ and dim $W > 1$ , then

$$
\left\{ v \otimes w : ( v , w ) \in V \times W \right\} \neq V \otimes W .
$$

---

## 第 395 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } \otimes w _ { 1 } + \cdots + v _ { m } \otimes w _ { m } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\Gamma ( v _ { 1 } , w _ { 1 } ) + \cdots + \Gamma ( v _ { m } , w _ { m } ) = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ v \otimes w : v \in \mathbf { F } ^ { m } \mathrm { { a n d } } w \in \mathbf { F } ^ { n } \right\}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ v _ { 1 } \otimes w _ { 1 } + v _ { 2 } \otimes w _ { 2 } : v _ { 1 } , v _ { 2 } \in V { \mathrm { ~ a n d ~ } } w _ { 1 } , w _ { 2 } \in W \} \neq V \otimes W .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\| v _ { 1 } \otimes \dots \otimes v _ { m } \| = \| v _ { 1 } \| \times \dots \times \| v _ { m } \|
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\langle v _ { 1 } \otimes \cdots \otimes v _ { m } , u _ { 1 } \otimes \cdots \otimes u _ { m } \rangle = \langle v _ { 1 } , u _ { 1 } \rangle \cdots \langle v _ { m } , u _ { m } \rangle
$$

Suppose m and n are positive integers. For $v \in \mathbf { F } ^ { m }$ and $w \in \mathbf { F } ^ { n } ,$ identify v ⊗ w with an m-by-n matrix as in Example 9.76. With that identification, show that the set

$$
\left\{ v \otimes w : v \in \mathbf { F } ^ { m } \mathrm { { a n d } } w \in \mathbf { F } ^ { n } \right\}
$$

is the set of m-by-n matrices (with entries in F) that have rank at most one.

Suppose m and n are positive integers. Give a description, analogous to Exercise 5, of the set of m-by-n matrices (with entries in F) that have rank at most two.

7 Suppose dim $V > 2$ and dim $W > 2$ . Prove that

$$
\{ v _ { 1 } \otimes w _ { 1 } + v _ { 2 } \otimes w _ { 2 } : v _ { 1 } , v _ { 2 } \in V { \mathrm { ~ a n d ~ } } w _ { 1 } , w _ { 2 } \in W \} \neq V \otimes W .
$$

Suppose $v _ { 1 } , \dots , v _ { m } \in V$ and $w _ { 1 } , \ldots , w _ { m } \in W$ are such that

$$
v _ { 1 } \otimes w _ { 1 } + \cdots + v _ { m } \otimes w _ { m } = 0 .

$$

Suppose that U is a vector space and $\Gamma \colon V \times W \to U$ is a bilinear map. Show that

$$
\Gamma ( v _ { 1 } , w _ { 1 } ) + \cdots + \Gamma ( v _ { m } , w _ { m } ) = 0 .
$$

Suppose $S \in { \mathcal { L } } ( V )$ and $T \in { \mathcal { L } } ( W )$ . Prove that there exists a unique operator on V ⊗W that takes v ⊗ w to $S v \otimes$ Tw for all $v \in V$ and $w \in W .$

In an abuse of notation, the operator on V ø W given by this exercise is often called $S \otimes T .$

Suppose $S \in { \mathcal { L } } ( V )$ and $T \in { \mathcal { L } } ( W )$ . Prove that SøT is an invertible operator on V ø W if and only if both S and T are invertible operators. Also, prove that if both S and T are invertible operators, then $( S \otimes T ) ^ { - 1 } = S ^ { - 1 } \otimes T ^ { - 1 }$ where we are using the notation from the comment after Exercise 9.

Suppose V and W are inner product spaces.

Suppose V and W are inner product spaces. Prove that if $S \in { \mathcal { L } } ( V )$ and $T \in { \mathcal { L } } ( W )$ , then $( S \otimes T ) ^ { * } = S ^ { * } \otimes T ^ { * }$ , where we are using the notation from the comment after Exercise 9.

12 Suppose that $V _ { 1 } , \ldots , V _ { m }$ are finite-dimensional inner product spaces.

12 Suppose that $V _ { 1 } , \ldots , V _ { m }$ are finite-dimensional inner product spaces. Prove that there is a unique inner product on $V _ { 1 } \otimes \cdots \otimes V _ { m }$ such that

$$
\langle v _ { 1 } \otimes \cdots \otimes v _ { m } , u _ { 1 } \otimes \cdots \otimes u _ { m } \rangle = \langle v _ { 1 } , u _ { 1 } \rangle \cdots \langle v _ { m } , u _ { m } \rangle
$$

for all $( v _ { 1 } , \ldots , v _ { m } )$ and $( u _ { 1 } , \dots , u _ { m } )$ in $V _ { 1 } \times \cdots \times V _ { m }$

Note that the equation above implies that

$$
\| v _ { 1 } \otimes \dots \otimes v _ { m } \| = \| v _ { 1 } \| \times \dots \times \| v _ { m } \|
$$

for all $( v _ { 1 } , \ldots , v _ { m } ) \in V _ { 1 } \times \cdots \times V _ { m } .$

9

10

8

11

6

5

---

## 第 396 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ e _ { j _ { 1 } } ^ { 1 } \otimes \cdots \otimes e _ { j _ { m } } ^ { m } \} _ { j _ { 1 } = 1 , \ldots , n _ { 1 } ; \cdots ; j _ { m } = 1 , \ldots , n _ { m } }
$$

Suppose that $V _ { 1 } , \ldots , V _ { m }$ are finite-dimensional inner product spaces and $V _ { 1 } \otimes \cdots \otimes V _ { m }$ is made into an inner product space using the inner product from Exercise 12. Suppose $e _ { 1 } ^ { k } , \ldots , e _ { n _ { k } } ^ { k }$ is an orthonormal basis of $V _ { k }$ for each $k = 1 , \ldots , m$ . Show that the list

$$
\{ e _ { j _ { 1 } } ^ { 1 } \otimes \cdots \otimes e _ { j _ { m } } ^ { m } \} _ { j _ { 1 } = 1 , \ldots , n _ { 1 } ; \cdots ; j _ { m } = 1 , \ldots , n _ { m } }
$$

is an orthonormal basis of $V _ { 1 } \otimes \cdots \otimes V _ { m }$

13

---

## 第 397 页

Photo Credits

• page v: Photos by Carrie Heeter and Bishnu Sarangi. Public domain image.

• page 1: Original painting by Pierre Louis Dumesnil; 1884 copy by Nils Forsberg. Public domain image downloaded on 29 March 2022 from https://commons.wikimedia.org/wiki/File:René\_Descartes\_i\_samtal\_med\_Sveriges\_drottning,\_Kristina.jpg.

• page 27: Public domain image downloaded on 4 February 2022 from https://commons.wikimedia.org/wiki/File:IAS\_Princeton.jpg.

• page 51: Photo by Stefan Schäfer; Creative Commons Attribution Share Alike license. Downloaded on 28 March 2022 from https://commons.wikimedia.org/wiki/File:BurgDankwarderode2016.jpg.

• page 119: Photo by Alireza Javaheri. Creative Commons Attribution license. Downloaded on 12 March 2023 from https://commons.wikimedia.org/wiki/File:Hakim\_Omar\_Khayam\_-\_panoramio.jpg.

• page 132: Statue completed by Giovanni Paganucci in 1863. Photo by Hans-Peter Postel; Creative Commons Attribution license. Downloaded on 14 March 2022 from https://commons.wikimedia.org/wiki/File:Leonardo\_da\_Pisa.jpg.

• page 181: Photo by Matthew Petroff; Creative Commons Attribution Share Alike license. Downloaded on 31 March 2022 from https://commons.wikimedia.org/wiki/File:George-peabody-library.jpg.

• page 227: Photo by Petar Milošević; Creative Commons Attribution Share Alike license. Downloaded on 30 March 2022 from https://en.wikipedia.org/wiki/Lviv.

• page 227: Photo by Petar Milošević; Creative Commons Attribution Share Alike license. Downloaded on 30 March 2022 from https://en.wikipedia.org/wiki/Lviv.

• page 297: Photo by David Iliff; Creative Commons Attribution Share Alike license. Downloaded on 30 March 2022 from https://en.wikipedia.org/wiki/File:Long\_Room\_Interior,\_Trinity\_College\_Dublin,\_Ireland\_-\_Diliff.jpg.

• page 332: Photo by Daniel Schwen; Creative Commons Attribution Share Alike license. Downloaded on 9 July 2019 from https://commons.wikimedia.org/wiki/File:Mathematik\_Göttingen.jpg.

---

## 第 398 页

[Source visual] LADR4e.pdf: Source figure
Context: Symbol Index Linear Algebra Done Right, fourth edition, by Sheldon Axler
Structured table: <table><tr><td> $A ^ { - 1 } , 9 1$ </td>
<td> $\Leftrightarrow , 2 3$ </td>
<td> $T ^ { \dagger } , 2 2 1$ </td>
</tr>
<tr><td> $A _ { j , \cdot } , 7 4$ </td>
<td>Im, 120</td>
<td> $T ^ { m } , 1 3 7$ </td>
</tr>
<tr><td> $A _ { j , k } , 6 9$ </td>
<td> $- \infty , 3 1$ </td>
<td>∥|T||, 280</td>
</tr>
<tr><td> $A _ { \cdot , k } , 7 4$ </td>
<td></td>
<td> $T ^ { \# } , 3 7 5 , 3 8 0$ </td>
</tr>
<tr><td> $\alpha _ { T } , 3 5 4$   $A ^ { * } , 2 3 1$ </td>
<td> ${ \mathcal { L } } ( V ) , 5 2$   $\mathcal { L } ( V , W ) ,

[图像描述] part03_32d7016a4b8fd241e60a7b1d3d645cbf354897f9ec08c9b8e5d13ae2f24d7d73.jpg

书末的符号索引页：三栏排版的符号表，每条为「符号 + 页码」，如 A⁻¹, 91、A_{j,·}, 74、L(V), 52、T*, 221、tr T, 327、T|_U, 133 等，用于按符号反查正文中出现的页号。

2 3 1$ </td>
<td> ${ \mathcal { L } } ( V ) , 5 2$   $\mathcal { L } ( V , W ) , 5 2$ </td>
<td>tr A, 326</td>
</tr>
<tr><td> $A ^ { \mathfrak { t } } , 7 7$ </td>
<td></td>
<td>tr T, 327  $T | _ { U } , 1 3 3$ </td>
</tr>
<tr><td></td>
<td> $\mathcal { M } ( \beta ) , 3 3 4$ </td>
<td> $T / U , 1 4 2$ </td>
</tr>
<tr><td>Î, 375, 380</td>
<td> $\mathcal { M } ( T ) , 6 9 , 1 5 4$ </td>
<td></td>
</tr>
<tr><td>B, 287</td>
<td> $\mathcal { M } ( v ) , 8 8$ </td>
<td> $U ^ { \perp } , 2 1 1$ </td>
</tr>
<tr><td> $\mathcal { B } ( V _ { 1 } , \dots , V _ { m } ) , 3 7 8$ </td>
<td> $\mathrm { p e r m } ,

\dots , V _ { m } ) , 3 7 8$ </td>
<td> $\mathrm { p e r m } , 3 4 8$ </td>
<td> $U ^ { 0 } , 1 0 9$ </td>
</tr>
<tr><td> $\mathcal { B } ( V , W ) , 3 7 0$ </td>
<td> $\mathcal { P } ( \mathbf { F } ) , 3 0$ </td>
<td> $\langle u , v \rangle , 1 8 4$ </td>
</tr>
<tr><td>C,2</td>
<td> $\pi , 1 0 1$ </td>
<td>V, 15</td>
</tr>
<tr><td>0,55</td>
<td> $\mathcal { P } _ { m } ( \mathbf { F } ) , 3 1$ </td>
<td> $V ^ { \prime } , 1 0 5 , 2 0 4$ </td>
</tr>
<tr><td>deg, 31</td>
<td> $p ( T ) , 1 3 7$ </td>
<td> $V / U , 9 9 $ </td>
</tr>
<tr><td>∆, 196</td>
<td> $P _ { U } , 2 1 4$ </td>
<td> $- v ,

9 9 $ </td>
</tr>
<tr><td>∆, 196</td>
<td> $P _ { U } , 2 1 4$ </td>
<td> $- v , 1 5$ </td>
</tr>
<tr><td>det A, 355</td>
<td> $q _ { \beta } , 3 4 1$ </td>
<td> $V _ { 1 } \otimes \cdots \otimes V _ { m } , 3 7 9$ </td>
</tr>
<tr><td>det T, 354</td>
<td> $\overline { { 1 , 7 } }$ </td>
<td> $v _ { 1 } \otimes \cdots \otimes v _ { m } , 3 7 9$   $V ^ { ( 2 ) } , 3 3 4$ </td>
</tr>
<tr><td>dim, 44</td>
<td></td>
<td></td>
</tr>
<tr><td>⊕,21</td>
<td>R,2</td>
<td> $V _ { \mathrm { a l t } } ^ { ( 2 ) } , 3 3 9$ </td>
</tr>
<tr><td></td>
<td>Re, 120</td>
<td> $V _ { \mathrm { s y m } } ^ { ( 2 ) } ,

3 3 9$ </td>
</tr>
<tr><td></td>
<td>Re, 120</td>
<td> $V _ { \mathrm { s y m } } ^ { ( 2 ) } , 3 3 7$   $V _ { \mathbf { C } } , 1 7$ </td>
</tr>
<tr><td> $E ( s _ { 1 } f _ { 1 } , \dots , s _ { n } f _ { n } ) , 2 8 7$   $E ( \lambda , T ) , 1 6 4$ </td>
<td></td>
<td> $V ^ { m } , 1 0 3 , 3 4 6$ </td>
</tr>
<tr><td></td>
<td> $S \otimes T , 3 8 1$ </td>
<td> $V ^ { ( m ) } , 3 4 6$ </td>
</tr>
<tr><td>F, 4</td>
<td>⊆, 299</td>
<td> $V _ { \mathrm { a l t } } ^ { ( m ) } , 3 4 7$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { \infty } , 1 3$ </td>
<td> $\sqrt { T } ,

3 4 7$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { \infty } , 1 3$ </td>
<td> $\sqrt { T } , 2 5 3$ </td>
<td> $V \otimes W , 3 7 2$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { m , n } , 7 2$ </td>
<td> ${ \widetilde { T } } ,$ </td>
<td> $v \otimes w , 3 7 2$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { n } , 6$ </td>
<td>102</td>
<td> $v + U , 9 8$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { S } , 1 3$ </td>
<td> $T \mathrm { ~ , ~ } 1 0 7$   $T ^ { * } , 2 2 8$ </td>
<td></td>
</tr>
<tr><td> $G ( \lambda , T ) , 3 0 8$ </td>
<td> $T ^ { - 1 } , 8 2$ </td>
<td>∥|0||, 186</td>
</tr>
<tr><td></td>
<td> $T ( \Omega ) ,

8 2$ </td>
<td>∥|0||, 186</td>
</tr>
<tr><td></td>
<td> $T ( \Omega ) , 2 8 8$ </td>
<td>z, 120</td>
</tr>
<tr><td>I,52, 90</td>
<td> $T _ { \mathbf { C } } , 6 8$ </td>
<td>|z|, 120 384</td>
</tr>
</table>

Symbol Index

<table><tr><td> $A ^ { - 1 } , 9 1$ </td>
<td> $\Leftrightarrow , 2 3$ </td>
<td> $T ^ { \dagger } , 2 2 1$ </td>
</tr>
<tr><td> $A _ { j , \cdot } , 7 4$ </td>
<td>Im, 120</td>
<td> $T ^ { m } , 1 3 7$ </td>
</tr>
<tr><td> $A _ { j , k } , 6 9$ </td>
<td> $- \infty , 3 1$ </td>
<td>∥|T||, 280</td>
</tr>
<tr><td> $A _ { \cdot , k } , 7 4$ </td>
<td></td>
<td> $T ^ { \# } , 3 7 5 , 3 8 0$ </td>
</tr>
<tr><td> $\alpha _ { T } , 3 5 4$   $A ^ { * } , 2 3 1$ </td>
<td> ${ \mathcal { L } } ( V ) , 5 2$   $\mathcal { L } ( V , W ) , 5 2$ </td>
<td>tr A, 326</td>
</tr>
<tr><td> $A ^ { \mathfrak { t } } , 7 7$ </td>
<td></td>
<td>tr T, 327  $T | _ { U } ,

7 7$ </td>
<td></td>
<td>tr T, 327  $T | _ { U } , 1 3 3$ </td>
</tr>
<tr><td></td>
<td> $\mathcal { M } ( \beta ) , 3 3 4$ </td>
<td> $T / U , 1 4 2$ </td>
</tr>
<tr><td>Î, 375, 380</td>
<td> $\mathcal { M } ( T ) , 6 9 , 1 5 4$ </td>
<td></td>
</tr>
<tr><td>B, 287</td>
<td> $\mathcal { M } ( v ) , 8 8$ </td>
<td> $U ^ { \perp } , 2 1 1$ </td>
</tr>
<tr><td> $\mathcal { B } ( V _ { 1 } , \dots , V _ { m } ) , 3 7 8$ </td>
<td> $\mathrm { p e r m } , 3 4 8$ </td>
<td> $U ^ { 0 } , 1 0 9$ </td>
</tr>
<tr><td> $\mathcal { B } ( V , W ) , 3 7 0$ </td>
<td> $\mathcal { P } ( \mathbf { F } ) , 3 0$ </td>
<td> $\langle u , v \rangle , 1 8 4$ </td>
</tr>
<tr><td>C,2</td>
<td> $\pi , 1 0 1$ </td>
<td>V, 15</td>
</tr>
<tr><td>0,

2</td>
<td> $\pi , 1 0 1$ </td>
<td>V, 15</td>
</tr>
<tr><td>0,55</td>
<td> $\mathcal { P } _ { m } ( \mathbf { F } ) , 3 1$ </td>
<td> $V ^ { \prime } , 1 0 5 , 2 0 4$ </td>
</tr>
<tr><td>deg, 31</td>
<td> $p ( T ) , 1 3 7$ </td>
<td> $V / U , 9 9 $ </td>
</tr>
<tr><td>∆, 196</td>
<td> $P _ { U } , 2 1 4$ </td>
<td> $- v , 1 5$ </td>
</tr>
<tr><td>det A, 355</td>
<td> $q _ { \beta } , 3 4 1$ </td>
<td> $V _ { 1 } \otimes \cdots \otimes V _ { m } , 3 7 9$ </td>
</tr>
<tr><td>det T, 354</td>
<td> $\overline { { 1 , 7 } }$ </td>
<td> $v _ { 1 } \otimes \cdots \otimes v _ { m } , 3 7 9$   $V ^ { ( 2 ) } , 3 3 4$ </td>
</tr>
<tr><td>dim, 44</td>
<td></td>
<td></td>
</tr>
<tr><td>⊕,21</td>
<td>R,

3 3 4$ </td>
</tr>
<tr><td>dim, 44</td>
<td></td>
<td></td>
</tr>
<tr><td>⊕,21</td>
<td>R,2</td>
<td> $V _ { \mathrm { a l t } } ^ { ( 2 ) } , 3 3 9$ </td>
</tr>
<tr><td></td>
<td>Re, 120</td>
<td> $V _ { \mathrm { s y m } } ^ { ( 2 ) } , 3 3 7$   $V _ { \mathbf { C } } , 1 7$ </td>
</tr>
<tr><td> $E ( s _ { 1 } f _ { 1 } , \dots , s _ { n } f _ { n } ) , 2 8 7$   $E ( \lambda , T ) , 1 6 4$ </td>
<td></td>
<td> $V ^ { m } , 1 0 3 , 3 4 6$ </td>
</tr>
<tr><td></td>
<td> $S \otimes T , 3 8 1$ </td>
<td> $V ^ { ( m ) } , 3 4 6$ </td>
</tr>
<tr><td>F, 4</td>
<td>⊆, 299</td>
<td> $V _ { \mathrm { a l t } } ^ { ( m ) } , 3 4 7$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { \infty } , 1 3$ </td>
<td> $\sqrt { T } ,

3 4 7$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { \infty } , 1 3$ </td>
<td> $\sqrt { T } , 2 5 3$ </td>
<td> $V \otimes W , 3 7 2$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { m , n } , 7 2$ </td>
<td> ${ \widetilde { T } } ,$ </td>
<td> $v \otimes w , 3 7 2$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { n } , 6$ </td>
<td>102</td>
<td> $v + U , 9 8$ </td>
</tr>
<tr><td> $\mathbf { F } ^ { S } , 1 3$ </td>
<td> $T \mathrm { ~ , ~ } 1 0 7$   $T ^ { * } , 2 2 8$ </td>
<td></td>
</tr>
<tr><td> $G ( \lambda , T ) , 3 0 8$ </td>
<td> $T ^ { - 1 } , 8 2$ </td>
<td>∥|0||, 186</td>
</tr>
<tr><td></td>
<td> $T ( \Omega ) , 2 8 8$ </td>
<td>z, 120</td>
</tr>
<tr><td>I,52, 90</td>
<td> $T _ { \mathbf { C } } , 6 8$ </td>
<td>|z|,

120</td>
</tr>
<tr><td>I,52, 90</td>
<td> $T _ { \mathbf { C } } , 6 8$ </td>
<td>|z|, 120 384</td>
</tr>
</table>

---

## 第 399 页

Abbott, Edwin A., 6   
absolute value, 120   
addition in quotient space, 100 of complex numbers, 2 of functions, 13 of linear maps, 55 of matrices, 71 of subspaces, 19 of vectors, 12 of vectors in Fⁿ, 6   
additive inverse in C, 3, 4 in Fⁿ, 9 in vector space, 12, 15   
additivity, 52   
adjoint of a linear map, 228   
algebraic multiplicity, 311   
alternating bilinear form, 339   
alternating m-linear form, 347   
annihilator, 109   
Apollonius's identity, 195   
Artin, Emil, 80   
associativity, 3, 12, 56

backward shift, 53, 59, 84, 140   
ball, 287   
Banach, Stefan, 227   
basis, 39   
of eigenvectors, 165, 245, 246, 250   
of generalized eigenvectors, 301   
Bernstein polynomials, 49   
Bessel's inequality, 198   
bilinear form, 333   
bilinear functional, 370   
bilinear map, 374   
block diagonal matrix, 314   
Bunyakovsky, Viktor, 189



C\*-algebras, 295   
Carroll, Lewis, 11   
Cauchy, Augustin-Louis, 189   
Cauchy-Schwarz inequality, 189   
Cayley, Arthur, 312   
Cayley-Hamilton theorem, 364 on complex vector space, 312   
change-of-basis formula for bilinear forms, 336 for operators, 93   
characteristic polynomial, 363 on complex vector space, 311   
ChatGPT,

364 on complex vector space, 312   
change-of-basis formula for bilinear forms, 336 for operators, 93   
characteristic polynomial, 363 on complex vector space, 311   
ChatGPT, 196, 279   
Cholesky factorization, 267   
Cholesky, André-Louis, 267   
Christina, Queen of Sweden, 1   
closed under addition, 18   
closed under scalar multiplication, 18   
column rank of a matrix, 77, 114, 239   
column-row factorization, 78   
commutativity, 3, 7, 12, 25, 56, 73, 80   
commuting operators, 138, 175–180, 209, 235, 248–249, 256   
companion matrix, 152   
complex conjugate, 120   
complex number, 2   
complex spectral theorem, 246   
complex vector space, 13   
complexification eigenvalues of, 140 generalized eigenvectors of, 318 205 minimal polynomial of, 153 multiplicity of eigenvalues, 318 of a linear map, 68 of a vector space, 17, 43 of an inner product space, 194   
conjugate symmetry, 183   
conjugate transpose of a matrix, 231   
coordinate, 6   
cube root of an operator, 248   
De Moivre's theorem, 125   
degree of a polynomial, 31   
Descartes, René, 1   
determinant of matrix, 355 of operator, 354 of positive operator, 362 of unitary operator, 362   
diagonal matrix, 163, 274   
diagonal of a square matrix, 155   
diagonalizable, 163, 172, 176, 245, 246, 294,

362   
diagonal matrix, 163, 274   
diagonal of a square matrix, 155   
diagonalizable, 163, 172, 176, 245, 246, 294, 307, 316   
differentiation linear map, 53, 56, 59, 61, 62, 67, 70, 79, 138, 208 304   
dimension, 44 of a sum of subspaces, 47   
direct sum, 21, 42, 98 of a subspace and its orthogonal complement, 212 of null Tdim V and range Tdim V, 299   
discrete Fourier transform, 269   
distributive property, 3, 12, 15, 56, 80   
division algorithm for polynomials, 124   
division of complex numbers, 4   
dot product, 182   
double dual space, 118   
dual of a basis, 106 of a linear map, 107 of a vector space, 105, 204 of an operator, 140, 153, 162, 174   
eigenspace, 164   
eigenvalue of adjoint, 239 of dual of an operator, 140 of operator, 134 of positive operator, 252 of self-adjoint operator, 233 of unitary operator, 262 on odd-dimensional space, 150, 318, 367   
eigenvector, 135   
ellipsoid, 287   
Euclidean inner product, 184   
Euler, Leonhard, 2   
Fibonacci, 132   
Fibonacci sequence, 174   
field, 10   
finite-dimensional vector space, 30   
Flatland, 6   
forward shift, 140   
Fourier series, 207   
Frankenstein, 50   
Frobenius norm,

174   
field, 10   
finite-dimensional vector space, 30   
Flatland, 6   
forward shift, 140   
Fourier series, 207   
Frankenstein, 50   
Frobenius norm, 331   
Fuglede's theorem, 248   
fundamental theorem of algebra, 125   
fundamental theorem of linear maps, 62   
Gauss, Carl Friedrich, 51   
Gaussian elimination, 51, 65, 361   
generalized eigenspace, 308   
generalized eigenvector, 300   
geometric multiplicity, 311   
Gershgorin disk, 170   
Gershgorin disk theorem, 171   
Gershgorin, Semyon Aronovich, 171   
Gram, Jørgen, 200   
Gram-Schmidt procedure, 200   
graph of a linear map, 103   
Hadamard's inequality, 365   
Halmos, Paul, 27

---

## 第 400 页

386     Index

    minimal polynomial of, 153         eigenspace, 164
     multiplicity of eigenvalues, 318     eigenvalue
     of a linear map, 68                      of adjoint, 239
     of a vector space, 17, 43                 of dual of an operator, 140
     of an inner product space, 194           of operator, 134
conjugate symmetry, 183                     of positive operator, 252
conjugate transpose of a matrix, 231          of self-adjoint operator, 233
coordinate, 6                                of unitary operator, 262
cube root of an operator, 248              on odd-dimensional space, 150,
                                               318, 367
De Moivre’s theorem, 125                                          eigenvector, 135
degree of a polynomial, 31                                             ellipsoid, 287
Descartes, René, 1                                      Euclidean inner product, 184
determinant                                          Euler, Leonhard, 2
     of matrix, 355
     of operator, 354                    Fibonacci, 132
     of positive operator, 362            Fibonacci sequence, 174
     of unitary operator, 362                field, 10
diagonal matrix, 163, 274                finite-dimensional vector space, 30
diagonal of a square matrix, 155         Flatland, 6
diagonalizable, 163, 172, 176, 245, 246,                                      forward shift, 140
         294, 307, 316                                        Fourier series, 207
differentiation linear map, 53, 56, 59,                                        Frankenstein, 50
         61, 62, 67, 70, 79, 138, 208,                                      Frobenius norm,

53, 56, 59,                                        Frankenstein, 50
         61, 62, 67, 70, 79, 138, 208,                                      Frobenius norm, 331
        304                                       Fuglede’s theorem, 248
dimension, 44                                     fundamental theorem of algebra, 125
     of a sum of subspaces, 47                                     fundamental theorem of linear maps, 62
direct sum, 21, 42, 98
     of a subspace and its orthogonal    Gauss, Carl Friedrich, 51
        complement, 212             Gaussian elimination, 51, 65, 361
     of null 𝑇dim 𝑉and range 𝑇dim 𝑉, 299  generalized eigenspace, 308
discrete Fourier transform, 269          generalized eigenvector, 300
distributive property, 3, 12, 15, 56, 80    geometric multiplicity, 311
division algorithm for polynomials, 124  Gershgorin disk, 170
division of complex numbers, 4         Gershgorin disk theorem, 171
dot product, 182                       Gershgorin, Semyon Aronovich, 171
double dual space, 118               Gram, Jørgen, 200
dual                              Gram–Schmidt procedure, 200
     of a basis, 106                    graph of a linear map, 103
     of a linear map, 107
     of a vector space, 105, 204        Hadamard’s inequality, 365
     of an operator, 140, 153, 162, 174   Halmos, Paul, 27

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 401 页

Hamilton, William, 297   
harmonic function, 196   
Hilbert matrix, 256   
Hilbert-Schmidt norm, 331   
homogeneity, 52   
homogeneous system of linear   
equations, 65, 95   
hyponormal operator, 241   
identity matrix, 90   
identity operator, 52, 56   
imaginary part, 120   
infinite-dimensional vector space, 31   
injective, 60   
inner product, 183   
inner product space, 184   
Institute for Advanced Study, 27   
invariant subspace, 133   
inverse   
of a linear map, 82   
of a matrix, 91   
invertible linear map, 82   
invertible matrix, 91   
isometry, 258   
isomorphic vector spaces, 86   
isomorphism, 86   
Jordan basis, 322   
Jordan form, 324   
Jordan, Camille, 324   
kernel, 59   
Khayyam, Omar, 119   
Klein, Felix, 369   
Laplacian, 196   
length of list, 5   
Leonardo of Pisa, 132   
linear combination, 28   
linear dependence lemma, 33   
linear equations, 64–65, 95   
linear functional, 105, 204   
linear map, 52   
linear map lemma, 54   
linear span, 29   
linear subspace, 18   
linear transformation, 52   
linearly dependent, 33   
linearly independent, 32   
list, 5   
of vectors, 28   
lower-triangular matrix, 162, 267   
Lviv, 227   
Lwów, 227











matrix, 69 multiplication, 73 of bilinear form, 334 of linear map,

matrix, 69 multiplication, 73 of bilinear form, 334 of linear map, 69 of nilpotent operator, 305 of operator, 154 of product of linear maps, 74, 91 of T′, 113 of T\*, 232 of vector, 88   
minimal polynomial and basis of generalized eigenvectors, 306 and characteristic polynomial, 312 and diagonalizability, 169 and generalized eigenspace decomposition, 316 and generalized eigenspaces, 317 and invertibility, 149 and upper-triangular matrices, 159, 203 computing, 145 definition of, 145 gcd with its derivative, 173 no direct sum decomposition, 325 of adjoint, 241 of companion matrix, 152 of complexification, 153 of dual map, 153 of nilpotent operator, 305, 324 of normal operator, 241 of quotient operator, 153 of restriction operator, 148 of self-adjoint operator, 244 polynomial multiple of, 148 zeros of, 146   
minimizing distance, 217   
m-linear form, 346   
m-linear functional, 378   
m-linear map, 379   
monic polynomial, 144   
Moon, v, xvii   
Moore-Penrose inverse, 221   
multilinear form, 346   
multiplication, see product   
multiplicity of an eigenvalue, 310   
nilpotent operator, 303, 322   
Noether, Emmy, 332   
nonsingular matrix, 91   
norm of a linear map, 280   
norm of a vector, 182, 186   
normal operator, 235   
null space, 59 of powers of an operator, 298 of T', 111 of T\*, 231   
one-to-one, 60   
onto, 62   
operator,

186   
normal operator, 235   
null space, 59 of powers of an operator, 298 of T', 111 of T\*, 231   
one-to-one, 60   
onto, 62   
operator, 133   
orthogonal complement, 211 projection, 214 vectors, 187   
orthonormal basis, 199 list, 197   
parallelogram equality, 191   
Parseval's identity, 200   
partial differentiation operator, 175   
Peabody Library, 181   
permutation, 348   
photo credits, 383   
point, 12   
polar decomposition, 286   
polynomial, 30   
positive definite, 266   
positive operator, 251   
positive semidefinite operator, 251   
principal axes, 287   
product of complex numbers, 2 of linear maps, 55 of matrices, 73 of polynomials, 138 of scalar and linear map, 55 of scalar and vector, 12 of scalar and vector in Fⁿ, 9 of vector spaces, 96   
pseudoinverse, 221, 250, 255, 275, 279   
Pythagorean theorem, 187   
QR factorization, 264, 365   
quadratic form, 341   
quotient map, 101 operator, 142, 153, 162, 173 space, 99   
range, 61 of powers of an operator, 306 of T', 112 of T\*, 231   
rank of a matrix, 79, 114, 239   
real part, 120   
real spectral theorem, 245   
real vector space, 13   
reverse triangle inequality, 129, 193, 294   
Riesz representation theorem, 205, 210, 216, 224, 225   
Riesz, Frigyes,

245   
real vector space, 13   
reverse triangle inequality, 129, 193, 294   
Riesz representation theorem, 205, 210, 216, 224, 225   
Riesz, Frigyes, 205   
row rank of a matrix, 77, 114, 239   
scalar, 4   
scalar multiplication, 9, 12 in quotient space, 100 of linear maps, 55 of matrices, 71   
Schmidt pair, 278   
Schmidt, Erhard, 200, 278   
Schur's theorem, 204   
Schur, Issai, 204   
Schwarz, Hermann, 189   
self-adjoint operator, 233   
Shelley, Mary Wollstonecraft, 50   
sign of a permutation, 349   
simultaneous diagonalization, 176   
simultaneously upper triangularizable, 178   
singular matrix, 91   
singular value decomposition of adjoint, 275 of linear map, 273 of pseudoinverse, 275   
singular values, 271, 362   
skew operator, 240, 247, 269   
span, 29   
spans, 29   
spectral theorem, 245, 246   
square matrix, 91   
square root of an operator, 248, 251, 253, 320   
standard basis of Fⁿ, 39 of Pm(F), 39   
subspace, 18   
subtraction of complex numbers, 4   
sum, see addition   
sum of subspaces, 19   
Supreme Court, 210   
surjective, 62   
SVD, see singular value decomposition   
Sylvester, James, 181

---

## 第 402 页

388     Index

     of normal operator, 241           Peabody Library, 181
     of quotient operator, 153            permutation, 348
     of restriction operator, 148         photo credits, 383
     of self-adjoint operator, 244         point, 12
    polynomial multiple of, 148         polar decomposition, 286
     zeros of, 146                      polynomial, 30
minimizing distance, 217                 positive definite, 266
𝑚-linear form, 346                        positive operator, 251
𝑚-linear functional, 378                  positive semidefinite operator, 251
𝑚-linear map, 379                        principal axes, 287
monic polynomial, 144                 product
Moon, v, xvii                                of complex numbers, 2
Moore–Penrose inverse, 221                  of linear maps, 55
multilinear form, 346                        of matrices, 73
multiplication, see product                   of polynomials, 138
multiplicity of an eigenvalue, 310             of scalar and linear map, 55
                                             of scalar and vector, 12
nilpotent operator, 303, 322                  of scalar and vector in 𝐅𝑛, 9
Noether, Emmy, 332                         of vector spaces, 96
nonsingular matrix, 91                  pseudoinverse, 221, 250, 255, 275, 279
norm of a linear map, 280              Pythagorean theorem, 187
norm of a vector, 182, 186
normal operator, 235            QR factorization, 264, 365
null space, 59                           quadratic form, 341
     of powers of an operator, 298        quotient
     of 𝑇′, 111                          map,

235            QR factorization, 264, 365
null space, 59                           quadratic form, 341
     of powers of an operator, 298        quotient
     of 𝑇′, 111                          map, 101
     of 𝑇∗, 231                                operator, 142, 153, 162, 173
                                             space, 99
one-to-one, 60
onto, 62                                 range, 61
operator, 133                                of powers of an operator, 306
orthogonal                                  of 𝑇′, 112
    complement, 211                        of 𝑇∗, 231
     projection, 214                    rank of a matrix, 79, 114, 239
     vectors, 187                           real part, 120
orthonormal                               real spectral theorem, 245
     basis, 199                             real vector space, 13
       list, 197                             reverse triangle inequality, 129, 193,
                                         294
parallelogram equality, 191             Riesz representation theorem, 205, 210,
Parseval’s identity, 200                          216, 224, 225
partial differentiation operator, 175       Riesz, Frigyes, 205

                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 403 页

symmetric bilinear form, 337   
symmetric matrix, 269, 337   
Taylor polynomial, 219   
tensor product, 372, 379   
Through the Looking Glass, 11   
trace   
of a matrix, 326   
of an operator, 327   
translate, 99   
transpose of a matrix, 77, 231   
triangle inequality, 121, 190, 281   
tuple, 5   
two-sided ideal, 58   
unit circle in C, 262, 269   
unitary matrix, 263   
unitary operator, 260   
University of Dublin, 297   
University of Göttingen, 332   
upper-triangular matrix, 155–160, 264,   
267, 314   
Vandermonde matrix, 366   
vector, 8, 12   
vector space, 12   
volume, 292, 363   
of a box, 291   
zero of a polynomial, 122

---

## 第 404 页

Colophon: Notes on Typesetting

• This book was typeset in LuaLATEX by the author, who wrote the LATEX code to implement the book's design.

• The LTEX software used for this book was written by Leslie Lamport. The TEX software, which forms the base for LATFX, was written by Donald Knuth.

• The main text font in this book is the Open Type Format version of TEX Gyre Termes, a font based on Times, which was designed by Stanley Morison and Victor Lardent for the British newspaper The Times in 1931.

• The main math font in this book is the Open Type Format version of TEX Gyre Pagella Math, a font based on Palatino, which was designed by Hermann Zapf.

• The sans serif font used for page headings and some other design elements is the Open Type Format version of TFX Gyre Heros, a font based on Helvetica, which was designed by Max Miedinger and Eduard Hoffmann.

• The LuaLTEX packages fontspec and unicode-math, both written by Will Robertson, were used to manage fonts.

• The LTEX package fontsize, written by Ivan Valbusa, was used to gracefully change the main fonts to 10.5 point size.

• The figures in the book were produced by Mathematica, using Mathematica code written by the author. Mathematica was created by Stephen Wolfram. The Mathematica package MaTeX, written by Szabolcs Horvát, was used to place LATFX-generated labels in the Mathematica figures.

• The LATEX package graphicx, written by David Carlisle and Sebastian Rahtz, was used to include photos and figures.

• The LATEX package graphicx, written by David Carlisle and Sebastian Rahtz, was used to include photos and figures.

• The LTEX package multicol, written by Frank Mittelbach, was used to get around LTEX's limitation that two-column format must start on a new page (needed for the Symbol Index and the Index).

• The LTEX packages TikZ, written by Till Tantau, and tcolorbox, written by Thomas Sturm, were used to produce the definition boxes and result boxes.

• The LTEX package color, written by David Carlisle, was used to add appropriate color to various design elements.

• The LATEX package wrapfig, written by Donald Arseneau, was used to wrap text around the comment boxes.

• The LATFX package microtype, written by Robert Schlicht, was used to reduce hyphenation and produce more pleasing right justification.
