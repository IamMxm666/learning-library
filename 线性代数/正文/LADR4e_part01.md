# LADR4e

> 来源文件：`LADR4e.pdf` ｜ 索引版本：version-3 ｜ 第 1/6 部分

---

## 第 1 页

Linear Algebra Done Right

fourth edition

4 November 2026

© 2024 Sheldon Axler

Sheldon Axler

Comments, corrections, and suggestions about this book are most welcome. Please send them to linear@axler.net.

The print version of this book is published by Springer.

Open Access This book is licensed under the terms of the Creative Commons Attribution-NonCommercial 4.0 International License (https://creativecommons.org/licenses/by-nc/4.0), which permits any noncommercial use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to original author and source, provide a link to the Creative Commons license, and indicate if changes were made.



The images or other third party material in this book are included in the book's Creative Commons license, unless indicated otherwise in a credit line to the material. If material is not included in the book's Creative Commons license and your intended use is not

permitted by statutory regulation or exceeds the permitted use, you will need to obtain permission directly from the copyright holder.

$$
F _ { n } = { \cfrac { 1 } { \sqrt { 5 } } } \left[ \left( { \cfrac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } - \left( { \cfrac { 1 - { \sqrt { 5 } } } { 2 } } \right) ^ { n } \right]
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
F _ { n } = { \cfrac { 1 } { \sqrt { 5 } } } \left[ \left( { \cfrac { 1 + { \sqrt { 5 } } } { 2 } } \right) ^ { n } - \left( { \cfrac { 1 - { \sqrt { 5 } } } { 2 } } \right) ^ { n } \right]
$$

[Source visual] LADR4e.pdf: Source figure
Context: Open Access This book is licensed under the terms of the Creative Commons Attribution-NonCommercial 4.0 International License (https://creativecommons.org/licenses/by-nc/4.0), which permits any noncommercial use, sharing, adaptation, distribution and reproduction in any medium or format, as long as you give appropriate credit to original author and source, provide a link to the Creative Commons license, and indicate if changes were made. The images or other third party material in this book are

[图像描述] part01_f38718028b31dd12525967a9765d1afbb2de5937f89ddd03251ca9b30e6485e3.jpg

本书版权页的 Creative Commons BY-NC 4.0 许可证标识：左侧是 CC 圆形标志，右侧是「人形（署名）」「划掉的美元符号（非商业性）」两个图标，下方标注 BY NC，用于声明本书允许非商业性使用、分享与改编，只需署名。

---

## 第 2 页

[Source visual] LADR4e.pdf: Source figure
Context: Axler joined San Francisco State University as chair of the Mathematics Department in 1997. He served as dean of the College of Science & Engineering from 2002 to 2015, when he returned to a regular faculty appointment as a professor in the Mathematics Department. Cover equation: Formula for the $n ^ { \mathrm { t h } }$ Fibonacci number. Exercise 21 in Section 5D uses linear algebra to derive this formula.

[图像描述] part01_50219acd9f5b0b666b944a48336ecc7927e6cfa37b71641d577f10e6b31b0f65.jpg

作者像：金门大桥与海湾为背景，前景左侧是一只灰白色长毛猫，右侧为身穿暗红色衬衫的作者 Sheldon Axler，右侧竖排小字为照片版权署名；书中说明这是「作者和他的猫 Moon」。

About the Author

Sheldon Axler received his undergraduate degree from Princeton University, followed by a PhD in mathematics from the University of California at Berkeley.

As a postdoctoral Moore Instructor at MIT, Axler received a university-wide teaching award. He was then an assistant professor, associate professor, and professor at Michigan State University, where he received the first J. Sutherland Frame Teaching Award and the Distinguished Faculty Award.

Axler received the Lester R. Ford Award for expository writing from the Mathematical Association of America in 1996, for a paper that eventually expanded into this book. In addition to publishing numerous research papers, he is the author of six mathematics textbooks, ranging from freshman to graduate level. Previous editions of this book have been adopted as a textbook at over 375 universities and colleges and have been translated into three languages.

Axler has served as Editor-in-Chief of the Mathematical Intelligencer and Associate Editor of the American Mathematical Monthly. He has been a member of the Council of the American Mathematical Society and of the Board of Trustees of the Mathematical Sciences Research Institute. He has also served on the editorial board of Springer's series Undergraduate Texts in Mathematics, Graduate Texts in Mathematics, Universitext, and Springer Monographs in Mathematics.

Axler is a Fellow of the American Mathematical Society and has been a recipient of numerous grants from the National Science Foundation.

Axler joined San Francisco State University as chair of the Mathematics Department in 1997. He served as dean of the College of Science & Engineering from 2002 to 2015, when he returned to a regular faculty appointment as a professor in the Mathematics Department.



Cover equation: Formula for the $n ^ { \mathrm { t h } }$ Fibonacci number. Exercise 21 in Section 5D uses linear algebra to derive this formula.

---

## 第 3 页

Contents

About the Author v   
Preface for Students xii   
Preface for Instructors xiii   
Acknowledgments xvii   
Chapter 1   
Vector Spaces 1 1A Rⁿ and Cⁿ 2 Complex Numbers 2 Lists 5 Fⁿ 6 Digression on Fields 10 Exercises 1A 10 1B Definition of Vector Space 12 Exercises 1B 16 1C Subspaces 18 Sums of Subspaces 19 Direct Sums 21 Exercises 1C 24   
Chapter 2   
Finite-Dimensional Vector Spaces 27 2A Span and Linear Independence 28 Linear Combinations and Span 28 Linear Independence 31 Exercises 2A 37

---

## 第 4 页

2B Bases 39   
Exercises 2B 42   
2C Dimension 44   
Exercises 2C 48   
iapter 3   
near Maps 51   
3A Vector Space of Linear Maps 52   
Definition and Examples of Linear Maps 52   
Algebraic Operations on L(V, W) 55   
Exercises 3A 57   
3B Null Spaces and Ranges 59   
Null Space and Injectivity 59   
Range and Surjectivity 61   
Fundamental Theorem of Linear Maps 62   
Exercises 3B 66   
3C Matrices 69   
Representing a Linear Map by a Matrix 69   
Addition and Scalar Multiplication of Matrices 71   
Matrix Multiplication 72   
Column-Row Factorization and Rank of a Matrix 77   
Exercises 3C 79   
3D Invertibility and Isomorphisms 82   
Invertible Linear Maps 82   
Isomorphic Vector Spaces 86   
Linear Maps Thought of as Matrix Multiplication 88   
Change of Basis 90   
Exercises 3D 93   
3E Products and Quotients of Vector Spaces 96   
Products of Vector Spaces 96   
Quotient Spaces 98   
Exercises 3E 103   
3F Duality 105   
Dual Space and Dual Map 105   
Null Space and Range of Dual of Linear Map 109

---

## 第 5 页

viii Contents Matrix of Dual of Linear Map 113 Exercises 3F 115   
Chapter 4   
Polynomials 119 Zeros of Polynomials 122 Division Algorithm for Polynomials 123 Factorization of Polynomials over C 124 Factorization of Polynomials over R 127 Exercises 4 129   
Chapter 5   
Eigenvalues and Eigenvectors 132 5A Invariant Subspaces 133 Eigenvalues 133 Polynomials Applied to Operators 137 Exercises 5A 139 5B The Minimal Polynomial 143 Existence of Eigenvalues on Complex Vector Spaces 143 Eigenvalues and the Minimal Polynomial 144 Eigenvalues on Odd-Dimensional Real Vector Spaces 149 Exercises 5B 150 5C Upper-Triangular Matrices 154 Exercises 5C 160 5D Diagonalizable Operators 163 Diagonal Matrices 163 Conditions for Diagonalizability 165 Gershgorin Disk Theorem 170 Exercises 5D 172 5E Commuting Operators 175 Exercises 5E 179   
Chapter 6   
Inner Product Spaces 181 6A Inner Products and Norms 182 Inner Products 182 Norms 186 Exercises 6A 191 6B Orthonormal Bases 197 Orthonormal Lists and the Gram-Schmidt Procedure 197 Linear Functionals on Inner Product Spaces 204 Exercises 6B 207 6C Orthogonal Complements and Minimization Problems 211 Orthogonal Complements 211 Minimization Problems 217 Pseudoinverse 220 Exercises 6C 224   
hapter 7   
perators on Inner Product Spaces 227 7A Self-Adjoint and Normal Operators 228 Adjoints 228 Self-Adjoint Operators 233 Normal Operators 235 Exercises 7A 239 7B Spectral Theorem

perators on Inner Product Spaces 227 7A Self-Adjoint and Normal Operators 228 Adjoints 228 Self-Adjoint Operators 233 Normal Operators 235 Exercises 7A 239 7B Spectral Theorem 243 Real Spectral Theorem 243 Complex Spectral Theorem 246 Exercises 7B 247 7C Positive Operators 251 Exercises 7C 255 7D Isometries, Unitary Operators, and Matrix Factorization 258 Isometries 258 Unitary Operators 260 QR Factorization 263 Cholesky Factorization 266 Exercises 7D 268 7E Singular Value Decomposition 270 Singular Values 270 SVD for Linear Maps and for Matrices 273 Exercises 7E 278 Linear Algebra Done Right, fourth edition, bv Sheldon Axler

---

## 第 6 页

Contents      ix

         Norms  186
           Exercises 6A  191
   6B Orthonormal Bases  197
          Orthonormal Lists and the Gram–Schmidt Procedure  197
           Linear Functionals on Inner Product Spaces  204
           Exercises 6B  207
   6C Orthogonal Complements and Minimization Problems  211
           Orthogonal Complements  211
           Minimization Problems  217
           Pseudoinverse  220
           Exercises 6C  224

Chapter 7
Operators on Inner Product Spaces  227
  7A Self-Adjoint and Normal Operators  228
           Adjoints  228
            Self-Adjoint Operators  233
         Normal Operators  235
           Exercises 7A  239
   7B Spectral Theorem  243
           Real Spectral Theorem  243
         Complex Spectral Theorem  246
           Exercises 7B  247
   7C Positive Operators  251
           Exercises 7C  255
  7D Isometries, Unitary Operators, and Matrix Factorization  258
            Isometries  258
           Unitary Operators  260
       QR Factorization  263
          Cholesky Factorization  266
           Exercises 7D  268
   7E Singular Value Decomposition  270
           Singular Values  270
       SVD for Linear Maps and for Matrices  273
           Exercises 7E  278


                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 7 页

7F Consequences of Singular Value Decomposition 280   
Norms of Linear Maps 280   
Approximation by Linear Maps with Lower-Dimensional Range 283   
Polar Decomposition 285   
Operators Applied to Ellipsoids and Parallelepipeds 287   
Volume via Singular Values 291   
Properties of an Operator as Determined by Its Eigenvalues 293   
Exercises 7F 294   
Chapter 8   
Operators on Complex Vector Spaces 297   
8A Generalized Eigenvectors and Nilpotent Operators 298   
Null Spaces of Powers of an Operator 298   
Generalized Eigenvectors 300   
Nilpotent Operators 303   
Exercises 8A 306   
8B Generalized Eigenspace Decomposition 308   
Generalized Eigenspaces 308   
Multiplicity of an Eigenvalue 310   
Block Diagonal Matrices 314   
Exercises 8B 316   
8C Consequences of Generalized Eigenspace Decomposition 319   
Square Roots of Operators 319   
Jordan Form 321   
Exercises 8C 324   
8D Trace: A Connection Between Matrices and Operators 326   
Exercises 8D 330   
Chapter 9   
Multilinear Algebra and Determinants 332   
9A Bilinear Forms and Quadratic Forms 333   
Bilinear Forms 333   
Symmetric Bilinear Forms 337   
Quadratic Forms 341   
Exercises 9A 344   
9B Alternating Multilinear Forms 346   
Multilinear Forms 346   
Alternating Multilinear Forms and Permutations 348

Quadratic Forms 341   
Exercises 9A 344   
9B Alternating Multilinear Forms 346   
Multilinear Forms 346   
Alternating Multilinear Forms and Permutations 348   
Exercises 9B 352   
9C Determinants 354   
Defining the Determinant 354   
Properties of Determinants 357   
Exercises 9C 367   
9D Tensor Products 370   
Tensor Product of Two Vector Spaces 370   
Tensor Product of Inner Product Spaces 376   
Tensor Product of Multiple Vector Spaces 378   
Exercises 9D 380   
Photo Credits 383   
Symbol Index 384   
Index 385   
Colophon: Notes on Typesetting 390

---

## 第 8 页

Contents      xi

   9B Alternating Multilinear Forms  346
            Multilinear Forms  346
            Alternating Multilinear Forms and Permutations  348
           Exercises 9B  352
   9C Determinants  354
           Defining the Determinant  354
            Properties of Determinants  357
           Exercises 9C  367
  9D Tensor Products  370
           Tensor Product of Two Vector Spaces  370
           Tensor Product of Inner Product Spaces  376
           Tensor Product of Multiple Vector Spaces  378
           Exercises 9D  380

Photo Credits  383

Symbol Index  384

Index  385

Colophon: Notes on Typesetting  390





                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 9 页

Preface for Students

You are probably about to begin your second exposure to linear algebra. Unlike your first brush with the subject, which probably emphasized Euclidean spaces and matrices, this encounter will focus on abstract vector spaces and linear maps. These terms will be defined later, so don't worry if you do not know what they mean. This book starts from the beginning of the subject, assuming no knowledge of linear algebra. The key point is that you are about to immerse yourself in serious mathematics, with an emphasis on attaining a deep understanding of the definitions, theorems, and proofs.

You cannot read mathematics the way you read a novel. If you zip through a page in less than an hour, you are probably going too fast. When you encounter the phrase “as you should verify", you should indeed do the verification, which will usually require some writing on your part. When steps are left out, you need to supply the missing pieces. You should ponder and internalize each definition. For each theorem, you should seek examples to show why each hypothesis is necessary. Discussions with other students should help.

As a visual aid, definitions and notations are in yellow boxes (and have a title beginning with the word “definition" or “notation") and theorems are in blue boxes (in color versions of the book). Each theorem has an informal descriptive name.

Please check the website below for additional information about the book, including a link to videos that are freely available to accompany the book.

Your suggestions, comments, and corrections are most welcome.

Best wishes for success and enjoyment in learning linear algebra!

Sheldon Axler

San Francisco State University

website: https://linear.axler.net

e-mail: linear@axler.net

---

## 第 10 页

Preface for Instructors

You are about to teach a course that will probably give students their second exposure to linear algebra. During their first brush with the subject, your students probably worked with Euclidean spaces and matrices. In contrast, this course will emphasize abstract vector spaces and linear maps.

The title of this book deserves an explanation. Most linear algebra textbooks use determinants to prove that every linear operator on a finite-dimensional complex vector space has an eigenvalue. Determinants are difficult, nonintuitive, and often defined without motivation. To prove the theorem about existence of eigenvalues on complex vector spaces, most books must define determinants, prove that a linear operator is not invertible if and only if its determinant equals 0, and then define the characteristic polynomial. This tortuous (torturous?) path gives students little feeling for why eigenvalues exist.

In contrast, the simple determinant-free proofs presented here (for example, see 5.19) offer more insight. Once determinants have been moved to the end of the book, a new route opens to the main goal of linear algebra—understanding the structure of linear operators.

This book starts at the beginning of the subject, with no prerequisites other than the usual demand for suitable mathematical maturity. A few examples and exercises involve calculus concepts such as continuity, differentiation, and integration. You can easily skip those examples and exercises if your students have not had calculus. If your students have had calculus, then those examples and exercises can enrich their experience by showing connections between different parts of mathematics.

Even if your students have already seen some of the material in the first few chapters, they may be unaccustomed to working exercises of the type presented here, most of which require an understanding of proofs.

Even if your students have already seen some of the material in the first few chapters, they may be unaccustomed to working exercises of the type presented here, most of which require an understanding of proofs.

Here is a chapter-by-chapter summary of the highlights of the book:

• Chapter 1: Vector spaces are defined in this chapter, and their basic properties are developed.

• Chapter 2: Linear independence, span, basis, and dimension are defined in this chapter, which presents the basic theory of finite-dimensional vector spaces.

• Chapter 3: This chapter introduces linear maps. The key result here is the fundamental theorem of linear maps: if T is a linear map on V, then dim V = dim null T + dim range T. Quotient spaces and duality are topics in this chapter at a higher level of abstraction than most of the book; these topics can be skipped (except that duality is needed for tensor products in Section 9D).

---

## 第 11 页

• Chapter 4: The part of the theory of polynomials that will be needed to understand linear operators is presented in this chapter. This chapter contains no linear algebra. It can be covered quickly, especially if your students are already familiar with these results.

• Chapter 5: The idea of studying a linear operator by restricting it to small subspaces leads to eigenvectors in the early part of this chapter. The highlight of this chapter is a simple proof that on complex vector spaces, eigenvalues always exist. This result is then used to show that each linear operator on a complex vector space has an upper-triangular matrix with respect to some basis. The minimal polynomial plays an important role here and later in the book. For example, this chapter gives a characterization of the diagonalizable operators in terms of the minimal polynomial. Section 5E can be skipped if you want to save some time.

• Chapter 6: Inner product spaces are defined in this chapter, and their basic properties are developed along with tools such as orthonormal bases and the Gram-Schmidt procedure. This chapter also shows how orthogonal projections can be used to solve certain minimization problems. The pseudoinverse is then introduced as a useful tool when the inverse does not exist. The material on the pseudoinverse can be skipped if you want to save some time.

• Chapter 7: The spectral theorem, which characterizes the linear operators for which there exists an orthonormal basis consisting of eigenvectors, is one of the highlights of this book. The work in earlier chapters pays off here with especially simple proofs. This chapter also deals with positive operators, isometries, unitary operators, matrix factorizations, and especially the singular value decomposition, which leads to the polar decomposition and norms of linear maps.

This chapter also deals with positive operators, isometries, unitary operators, matrix factorizations, and especially the singular value decomposition, which leads to the polar decomposition and norms of linear maps.

• Chapter 8: This chapter shows that for each operator on a complex vector space, there is a basis of the vector space consisting of generalized eigenvectors of the operator. Then the generalized eigenspace decomposition describes a linear operator on a complex vector space. The multiplicity of an eigenvalue is defined as the dimension of the corresponding generalized eigenspace. These tools are used to prove that every invertible linear operator on a complex vector space has a square root. Then the chapter gives a proof that every linear operator on a complex vector space can be put into Jordan form. The chapter concludes with an investigation of the trace of operators.

• Chapter 9: This chapter begins by looking at bilinear forms and showing that the vector space of bilinear forms is the direct sum of the subspaces of symmetric bilinear forms and alternating bilinear forms. Then quadratic forms are diagonalized. Moving to multilinear forms, the chapter shows that the subspace of alternating n-linear forms on an n-dimensional vector space has dimension one. This result leads to a clean basis-free definition of the determinant of an operator. For complex vector spaces, the determinant turns out to equal the product of the eigenvalues, with each eigenvalue included in the product as many times as its multiplicity. The chapter concludes with an introduction to tensor products.

---

## 第 12 页

This book usually develops linear algebra simultaneously for real and complex vector spaces by letting F denote either the real or the complex numbers. If you and your students prefer to think of F as an arbitrary field, then see the comments at the end of Section 1A. I prefer avoiding arbitrary fields at this level because they introduce extra abstraction without leading to any new linear algebra. Also, students are more comfortable thinking of polynomials as functions instead of the more formal objects needed for polynomials with coefficients in finite fields. Finally, even if the beginning part of the theory were developed with arbitrary fields, inner product spaces would push consideration back to just real and complex vector spaces.

You probably cannot cover everything in this book in one semester. Going through all the material in the first seven or eight chapters during a one-semester course may require a rapid pace. If you must reach Chapter 9, then consider skipping the material on quotient spaces in Section 3E, skipping Section 3F on duality (unless you intend to cover tensor products in Section 9D), covering Chapter 4 on polynomials in a half hour, skipping Section 5E on commuting operators, and skipping the subsection in Section 6C on the pseudoinverse.

A goal more important than teaching any particular theorem is to develop in students the ability to understand and manipulate the objects of linear algebra. Mathematics can be learned only by doing. Fortunately, linear algebra has many good homework exercises. When teaching this course, during each class I usually assign as homework several of the exercises, due the next class. Going over the homework might take up significant time in a typical class.

Some of the exercises are intended to lead curious students into important topics beyond what might usually be included in a basic second course in linear algebra.

Going over the homework might take up significant time in a typical class.

Some of the exercises are intended to lead curious students into important topics beyond what might usually be included in a basic second course in linear algebra.

The author's top ten

Listed below are the author's ten favorite results in the book, in order of their appearance in the book. Students who leave your course with a good understanding of these crucial results will have an excellent foundation in linear algebra.

• any two bases of a vector space have the same length (2.34)

• fundamental theorem of linear maps (3.21)

• existence of eigenvalues if F = C (5.19)

• upper-triangular form always exists if F = C (5.47)

• Cauchy-Schwarz inequality (6.14)

• Gram-Schmidt procedure (6.32)

• spectral theorem (7.29 and 7.31)

• singular value decomposition (7.70)

• generalized eigenspace decomposition theorem when F = C (8.22)

• dimension of alternating n-linear forms on V is 1 if dim V = n (9.37)

---

## 第 13 页

xvi Preface for Instructors

Major improvements and additions for the fourth edition

• Over 250 new exercises and over 70 new examples.

• Increasing use of the minimal polynomial to provide cleaner proofs of multiple results, including necessary and sufficient conditions for an operator to have an upper-triangular matrix with respect to some basis (see Section 5C), necessary and sufficient conditions for diagonalizability (see Section 5D), and the real spectral theorem (see Section 7B).

• New section on commuting operators (see Section 5E)

• New subsection on pseudoinverse (see Section 6C).

• New subsections on QR factorization/Cholesky factorization (see Section 7D).

• Singular value decomposition now done for linear maps from an inner product space to another (possibly different) inner product space, rather than only dealing with linear operators from an inner product space to itself (see Section 7E).

• Polar decomposition now proved from singular value decomposition, rather than in the opposite order; this has led to cleaner proofs of both the singular value decomposition (see Section 7E) and the polar decomposition (see Section 7F).

• New subsection on norms of linear maps on finite-dimensional inner product spaces, using the singular value decomposition to avoid even mentioning supremum in the definition of the norm of a linear map (see Section 7F).

• New subsection on approximation by linear maps with lower-dimensional range (see Section 7F).

• New elementary proof of the important result that if T is an operator on a finitedimensional complex vector space V, then there exists a basis of V consisting of generalized eigenvectors of T (see 8.9).

• New Chapter 9 on multilinear algebra, including bilinear forms, quadratic forms, multilinear forms, and tensor products. Determinants now are defined using a basis-free approach via alternating multilinear forms.

• New Chapter 9 on multilinear algebra, including bilinear forms, quadratic forms, multilinear forms, and tensor products. Determinants now are defined using a basis-free approach via alternating multilinear forms.

• New formatting to improve the student-friendly appearance of the book. For example, the definition and result boxes now have rounded corners instead of right-angle corners, for a gentler look. The main font size has been reduced from 11 point to 10.5 point.

Please check the website below for additional links and information about the book. Your suggestions, comments, and corrections are most welcome.

Best wishes for teaching a successful linear algebra class!

Sheldon Axler San Francisco State University

website: https://linear.axler.net e-mail: linear@axler.net

Contact the author, or Springer if the author is not available, for permission for translations or other commercial reuse of the contents of this book.

---

## 第 14 页

Acknowledgments

I owe a huge intellectual debt to all the mathematicians who created linear algebra over the past two centuries. The results in this book belong to the common heritage of mathematics. A special case of a theorem may first have been proved long ago, then sharpened and improved by many mathematicians in different time periods. Bestowing proper credit on all contributors would be a difficult task that I have not undertaken. In no case should the reader assume that any result presented here represents my original contribution.

Many people helped make this a better book. The three previous editions of this book were used as a textbook at over 375 universities and colleges around the world. I received thousands of suggestions and comments from faculty and students who used the book. Many of those suggestions led to improvements in this edition. The manuscript for this fourth edition was class tested at 30 universities. I am extremely grateful for the useful feedback that I received from faculty and students during this class testing.

The long list of people who should be thanked for their suggestions would fill up many pages. Lists are boring to read. Thus to represent all contributors to this edition, I will mention only Noel Hinton, a graduate student at Australian National University, who sent me more suggestions and corrections for this fourth edition than anyone else. To everyone who contributed suggestions, let me say how truly grateful I am to all of you. Many many thanks!

I thank Springer for providing me with help when I needed it and for allowing me the freedom to make the final decisions about the content and appearance of this book. Special thanks to the two terrific mathematics editors at Springer who worked with me on this project—Loretta Bartolini during the first half of my work on the fourth edition, and Elizabeth Loew during the second half of my work on the fourth edition.

I am deeply indebted to David Kramer, who did a magnificent job of copyediting and prevented me from making many mistakes.

Extra special thanks to my fantastic partner Carrie Heeter. Her understanding and encouragement enabled me to work intensely on this new edition. Our wonderful cat Moon, whose picture appears on the About the Author page, provided sweet breaks throughout the writing process. Moon died suddenly due to a blood clot as this book was being finished. We are grateful for five precious years with him.

Sheldon Axler

---

## 第 15 页

[Source visual] LADR4e.pdf: Source figure
Context: Then our next topic will be subspaces, which play a role for vector spaces analogous to the role played by subsets for sets. Finally, we will look at sums of subspaces (analogous to unions of subsets) and direct sums of subspaces (analogous to unions of disjoint sets). 1

[图像描述] part01_91f806fc202ae7e270edb3071cc2b23f6727783d3b20f6c4ae5cff75381c74f5.jpg

油画《René Descartes explaining his work to Queen Christina of Sweden》：笛卡尔在瑞典女王克里斯蒂娜的桌前讲解其著作，桌铺红布，摆着摊开的书、圆规与地球仪，旁立数人；书中以此引出「向量空间是笛卡尔 1637 年用两个坐标描述平面这一做法的推广」。

Chapter 1 Vector Spaces

Linear algebra is the study of linear maps on finite-dimensional vector spaces. Eventually we will learn what all these terms mean. In this chapter we will define vector spaces and discuss their elementary properties.

In linear algebra, better theorems and more insight emerge if complex numbers are investigated along with real numbers. Thus we will begin by introducing the complex numbers and their basic properties.

We will generalize the examples of a plane and of ordinary space to $\mathbf { R } ^ { n }$ and Cⁿ, which we then will generalize to the notion of a vector space. As we will see, a vector space is a set with operations of addition and scalar multiplication that satisfy natural algebraic properties.

Then our next topic will be subspaces, which play a role for vector spaces analogous to the role played by subsets for sets. Finally, we will look at sums of subspaces (analogous to unions of subsets) and direct sums of subspaces (analogous to unions of disjoint sets).

---

## 第 16 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
i ^ { 2 } = - 1 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } { ( 2 + 3 i ) ( 4 + 5 i ) = 2 \cdot ( 4 + 5 i ) + ( 3 i ) ( 4 + 5 i ) } & { } \\
 { = 2 \cdot 4 + 2 \cdot 5 i + 3 i \cdot 4 + ( 3 i ) ( 5 i ) } & { } \\
 { = 8 + 1 0 i + 1 2 i - 1 5 } & { } \\
 { = - 7 + 2 2 i . } \end{array}
$$

1A $\mathbf { R } ^ { n }$ and $\mathbf { C } ^ { n }$

Complex Numbers

You should already be familiar with basic properties of the set R of real numbers. Complex numbers were invented so that we can take square roots of negative numbers. The idea is to assume we have a square root of –1, denoted by i, that obeys the usual rules of arithmetic. Here are the formal definitions.



If $a \in \mathbf { R }$ , we identify $a + 0 i$ with the real number a. Thus we think of R as a subset of C. We usually write $0 + b i$ as just bi, and we usually write $0 + 1 i$ as just i.

To motivate the definition of complex multiplication given above, pretend that we knew that $i ^ { 2 } = - 1$ and then use the

The symbol i was first used to denote √–1 by Leonhard Euler in 1777.

usual rules of arithmetic to derive the formula above for the product of two complex numbers. Then use that formula to verify that we indeed have

$$
i ^ { 2 } = - 1 .
$$

Do not memorize the formula for the product of two complex numbers—you can always rederive it by recalling that $i ^ { 2 } = - 1$ and then using the usual rules of arithmetic (as given by 1.3). The next example illustrates this procedure.

The next example illustrates this procedure.

1.2 example: complex arithmetic

The product $( 2 + 3 i ) ( 4 + 5 i )$ can be evaluated by applying the distributive and commutative properties from 1.3:

$$
\begin{array} { r l } { ( 2 + 3 i ) ( 4 + 5 i ) = 2 \cdot ( 4 + 5 i ) + ( 3 i ) ( 4 + 5 i ) } & { } \\
 { = 2 \cdot 4 + 2 \cdot 5 i + 3 i \cdot 4 + ( 3 i ) ( 5 i ) } & { } \\
 { = 8 + 1 0 i + 1 2 i - 1 5 } & { } \\
 { = - 7 + 2 2 i . } \end{array}
$$

---

## 第 17 页

Our first result states that complex addition and complex multiplication have the familiar properties that we expect.



The properties above are proved using the familiar properties of real numbers and the definitions of complex addition and multiplication. The next example shows how commutativity of complex multiplication is proved. Proofs of the other properties above are left as exercises.

---

## 第 18 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\alpha ^ { m } = \underbrace { \alpha \cdots \alpha } _ { m { \mathrm { t i m e s } } }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left( \alpha ^ { m } \right) ^ { n } = \alpha ^ { m n } \quad { \mathrm { a n d } } \quad ( \alpha \beta ) ^ { m } = \alpha ^ { m } \beta ^ { m }
$$

Next, we define the additive and multiplicative inverses of complex numbers, and then use those inverses to define subtraction and division operations with complex numbers.



So that we can conveniently make definitions and prove theorems that apply to both real and complex numbers, we adopt the following notation.

Thus if we prove a theorem involving F, we will know that it holds when F is replaced with R and when F is replaced with C.

The letter F is used because R and C are examples of what are called fields.

Elements of F are called scalars. The word “scalar"(which is just a fancy word for “number") is often used when we want to emphasize that an object is a number, as opposed to a vector (vectors will be defined soon).

For $\alpha \in \mathbf { F }$ and m a positive integer, we define $\alpha ^ { m }$ to denote the product of α with itself m times:

$$
\alpha ^ { m } = \underbrace { \alpha \cdots \alpha } _ { m { \mathrm { t i m e s } } }
$$

This definition implies that

$$
\left( \alpha ^ { m } \right) ^ { n } = \alpha ^ { m n } \quad { \mathrm { a n d } } \quad ( \alpha \beta ) ^ { m } = \alpha ^ { m } \beta ^ { m }
$$

for all $\alpha , \beta \in \mathbf { F }$ and all positive integers m, n.

---

## 第 19 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { R } ^ { 2 } = \big \{ ( x , y ) : x , y \in \mathbf { R } \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( z _ { 1 } , \ldots , z _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { R } ^ { 3 } = \big \{ ( x , y , z ) : x , y , z \in \mathbf { R } \big \} .
$$

Lists

Before defining $\mathbf { R } ^ { n }$ and $\mathbf { C } ^ { n } ,$ we look at two important examples.

1.7 example: $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 }$

• The set $\mathbf { R } ^ { 2 } ,$ which you can think of as a plane, is the set of all ordered pairs of real numbers:

$$
\mathbf { R } ^ { 2 } = \big \{ ( x , y ) : x , y \in \mathbf { R } \big \} .
$$

• The set $\mathbf { R } ^ { 3 } ,$ which you can think of as ordinary space, is the set of all ordered triples of real numbers:

$$
\mathbf { R } ^ { 3 } = \big \{ ( x , y , z ) : x , y , z \in \mathbf { R } \big \} .
$$

To generalize $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 }$ to higher dimensions, we first need to discuss the concept of lists.

1.8 definition: list, length

• Suppose n is a nonnegative integer. A list of length n is an ordered collection of n elements (which might be numbers, other lists, or more abstract objects).

• Two lists are equal if and only if they have the same length and the same elements in the same order.

Lists are often written as elements separated by commas and surrounded by parentheses. Thus a list of length two is

Many mathematicians call a list of length n an n-tuple.

an ordered pair that might be written as (a, b).

Thus a list of length two is

Many mathematicians call a list of length n an n-tuple.

an ordered pair that might be written as (a, b). A list of length three is an ordered triple that might be written as $( x , y , z )$ . A list of length n might look like this:

$$
( z _ { 1 } , \ldots , z _ { n } ) .
$$

Sometimes we will use the word list without specifying its length. Remember, however, that by definition each list has a finite length that is a nonnegative integer. Thus an object that looks like $( x _ { 1 } , x _ { 2 } , \dots )$ , which might be said to have infinite length, is not a list.

A list of length 0 looks like this: (). We consider such an object to be a list so that some of our theorems will not have trivial exceptions.

Lists differ from finite sets in two ways: in lists, order matters and repetitions have meaning; in sets, order and repetitions are irrelevant.

1.9 example: lists versus sets

• The lists (3, 5) and (5, 3) are not equal, but the sets {3, 5} and {5, 3} are equal,

• The lists (4, 4) and (4, 4, 4) are not equal (they do not have the same length), although the sets {4, 4} and {4, 4, 4} both equal the set {4}.

---

## 第 20 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( x _ { 1 } , \ldots , x _ { n } ) + ( y _ { 1 } , \ldots , y _ { n } ) = ( x _ { 1 } + y _ { 1 } , \ldots , x _ { n } + y _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { C } ^ { 4 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { C } ^ { 4 } = \{ ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) : z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } \in \mathbf { C } \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { n }
$$

$$
\mathbf { F } ^ { n }
$$

To define the higher-dimensional analogues of $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 } ,$ we will simply replace R with F (which equals R or C) and replace the 2 or 3 with an arbitrary positive integer.

Fix a positive integer n for the rest of this chapter.



If F = R and n equals 2 or 3, then the definition above of $\mathbf { F } ^ { n }$ agrees with our previous notions of $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 } .$

$$
\mathbf { C } ^ { 4 }
$$

$\mathbf { C } ^ { 4 }$ is the set of all lists of four complex numbers:

$$
\mathbf { C } ^ { 4 } = \{ ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) : z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } \in \mathbf { C } \} .
$$

If $n \geq 4 ,$ we cannot visualize $\mathbf { R } ^ { n }$ as a physical object.

$$

If $n \geq 4 ,$ we cannot visualize $\mathbf { R } ^ { n }$ as a physical object. Similarly, ${ \bf C } ^ { 1 }$ can be thought of as a plane, but for $n \geq 2$ , the human brain cannot provide a full image of $\mathbf { C } ^ { n } .$ However, even if n is large, we can perform algebraic manipulations in $\mathbf { F } ^ { n }$ as easily as in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 } .$ For example, addition in $\mathbf { F } ^ { n }$ is defined as follows.

Read Flatland: A Romance of Many Dimensions, by Edwin A. Abbott, for an amusing account of how $\mathbf { R } ^ { 3 }$ would be perceived by creatures living in $\mathbf { R } ^ { 2 } .$ This novel, published in 1884, may help you imagine a physical space of four or more dimensions.

$$
\mathbf { F } ^ { n }
$$

Addition in $\mathbf { F } ^ { n }$ is defined by adding corresponding coordinates:

$$
( x _ { 1 } , \ldots , x _ { n } ) + ( y _ { 1 } , \ldots , y _ { n } ) = ( x _ { 1 } + y _ { 1 } , \ldots , x _ { n } + y _ { n } ) .
$$

Often the mathematics of $\mathbf { F } ^ { n }$ becomes cleaner if we use a single letter to denote a list of n numbers, without explicitly writing the coordinates.

$$

Often the mathematics of $\mathbf { F } ^ { n }$ becomes cleaner if we use a single letter to denote a list of n numbers, without explicitly writing the coordinates. For example, the next result is stated with x and y in $\mathbf { F } ^ { n }$ even though the proof requires the more cumbersome notation of $( x _ { 1 } , \ldots , x _ { n } )$ and $( y _ { 1 } , \ldots , y _ { n } )$

---

## 第 21 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
x + 0 = x \quad { \mathrm { f o r ~ a l l ~ } } x \in \mathbf { F } ^ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array}{c} \begin{array}{c} \begin{array}{c} { \begin{array} { r l } { x + y = ( x _ { 1 } , \ldots , x _ { n } ) + ( y _ { 1 } , \ldots , y _ { n } ) } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \end{array} } = ( x _ { 1 } + y _ { 1 } , \ldots , x _ { n } + y _ { n } )  \\ { } \\ { } \\ { } \\ { } \\ { } \\ { } \end{array}  = ( y _ { 1 } + x _ { 1 } , \ldots , y _ { n } + x _ { n } )  \\ { } \\ { } \\ { } \\ { } \\ { } \\ { } \end{array}  = ( y _ { 1 } , \ldots , y _ { n } ) + (

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( 0 , \ldots , 0 ) .
$$

1.14 commutativity of addition in $\mathbf { F } ^ { n }$

$\operatorname { I f } x , y \in \mathbf { F } ^ { n } $ then $x + y = y + x .$

Proof Suppose $x = ( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { F } ^ { n }$ and $y = ( y _ { 1 } , \ldots , y _ { n } ) \in \mathbf { F } ^ { n } .$ Then

$$
\begin{array}{c} \begin{array}{c} \begin{array}{c} { \begin{array} { r l } { x + y = ( x _ { 1 } , \ldots , x _ { n } ) + ( y _ { 1 } , \ldots , y _ { n } ) } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \\
 { } \end{array} } = ( x _ { 1 } + y _ { 1 } , \ldots , x _ { n } + y _ { n } )  \\ { } \\ { } \\ { } \\ { } \\ { } \\ { } \end{array}  = ( y _ { 1 } + x _ { 1 } , \ldots , y _ { n } + x _ { n } )  \\ { } \\ { } \\ { } \\ { } \\ { } \\ { } \end{array}  = ( y _ { 1 } , \ldots , y _ { n } ) + ( x _ { 1 } , \ldots ,

\ldots , y _ { n } ) + ( x _ { 1 } , \ldots , x _ { n } )  \\ { } \\ { } \\ { } \\ { } \\ { } \end{array} 
$$

where the second and fourth equalities above hold because of the definition of addition in $\mathbf { F } ^ { n }$ and the third equality holds because of the usual commutativity of addition in F. ■

If a single letter is used to denote an element of $\mathbf { F } ^ { n } ,$ then the same letter with appropriate subscripts is often used when

The symbol means “end of proof ”.

coordinates must be displayed. For example, if $x \in \mathbf { F } ^ { n } ,$ then letting x equal $( x _ { 1 } , \ldots , x _ { n } )$ is good notation, as shown in the proof above. Even better, work with just x and avoid explicit coordinates when possible.

1.15 notation: 0

Let 0 denote the list of length n whose coordinates are all 0:

$$
0 = ( 0 , \ldots , 0 ) .
$$

Here we are using the symbol 0 in two different ways—on the left side of the equation above, the symbol 0 denotes a list of length n, which is an element of $\mathbf { F } ^ { n }$ whereas on the right side, each 0 denotes a number. This potentially confusing practice actually causes no problems because the context should always make clear which 0 is intended.

This potentially confusing practice actually causes no problems because the context should always make clear which 0 is intended.

1.16 example: context determines which 0 is intended

Consider the statement that 0 is an additive identity for $\mathbf { F } ^ { n }$

$$
x + 0 = x \quad { \mathrm { f o r ~ a l l ~ } } x \in \mathbf { F } ^ { n } .
$$

Here the 0 above is the list defined in 1.15, not the number 0, because we have not defined the sum of an element of $\mathbf { F } ^ { n }$ (namely, x) and the number 0.

---

## 第 22 页

[Source visual] LADR4e.pdf: The sum of two vectors.
Context: Suppose we have two vectors u and v in $\mathbf { R } ^ { 2 }$ that we want to add. Move the vector v parallel to itself so that its initial point coincides with the end point of the vector u, as shown here. The sum $u + v$ then equals the vector whose initial point equals the initial point of u and whose end point equals the end point of the vector $v ,$ as shown here. In the next definition, the 0 on the right side of the displayed equation is the list $0 \in \mathbf { F } ^ { n } .$

[Source visual] LADR4e.pdf: Elements of $\mathbf { R } ^ { 2 }$ can be thought of as points or as vectors.
Context: A picture can aid our intuition. We will draw pictures in $\mathbf { R } ^ { 2 }$ because we can sketch this space on two-dimensional surfaces such as paper and computer screens. A typical element of $\mathbf { R } ^ { 2 }$ is a point $v = ( a , b )$ Sometimes we think of $v$ not as a point but as an arrow starting at the origin and ending at $( a , b )$ , as shown here. When we think of an element of $\mathbf { R } ^ { 2 }$ as an arrow, we refer to it as a vector. When we think of vectors in $\

[Source visual] LADR4e.pdf: Source figure
Context: When we think of vectors in $\mathbf { R } ^ { 2 }$ as arrows, we can move an arrow parallel to itself (not changing its length or direction) and still think of it as the same vector. With that viewpoint, you will often gain better understanding by dispensing with the coordinate axes and the explicit coordinates and just thinking of the vector, as shown in the figure here. The two arrows shown here have the same length and same direction, so we think of them as the same vector.

[图像描述] part01_f17880702e8b08ed2b833c5be802ae057a143f2446e88dcc514076bb222bbd10.jpg

两个位置不同、长度与方向完全相同的红色箭头，均标注 v，下方文字为「A vector.」；用来说明向量可沿自身方向平行移动，只要长度与方向不变就视为同一个向量，与坐标轴和具体坐标无关。

A picture can aid our intuition. We will draw pictures in $\mathbf { R } ^ { 2 }$ because we can sketch this space on two-dimensional surfaces such as paper and computer screens. A typical element of $\mathbf { R } ^ { 2 }$ is a point $v = ( a , b )$ Sometimes we think of $v$ not as a point but as an arrow starting at the origin and ending at $( a , b )$ , as shown here. When we think of an element of $\mathbf { R } ^ { 2 }$ as an arrow, we refer to it as a vector.

Elements of $\mathbf { R } ^ { 2 }$ can be thought of as points or as vectors.

When we think of vectors in $\mathbf { R } ^ { 2 }$ as arrows, we can move an arrow parallel to itself (not changing its length or direction) and still think of it as the same vector. With that viewpoint, you will often gain better understanding by dispensing with the coordinate axes and the explicit coordinates and



just thinking of the vector, as shown in the figure here. The two arrows shown here have the same length and same direction, so we think of them as the same vector.

Whenever we use pictures in $\mathbf { R } ^ { 2 }$ or use the somewhat vague language of points and vectors, remember that these are just aids to our understanding, not substitutes for the actual mathematics that we will develop.

Whenever we use pictures in $\mathbf { R } ^ { 2 }$ or use the somewhat vague language of points and vectors, remember that these are just aids to our understanding, not substitutes for the actual mathematics that we will develop. Although we cannot draw good pictures in high-dimensional spaces, the elements of these spaces are as rigorously defined as elements of $\mathbf { R } ^ { 2 } \mathbf { \Phi }$

Mathematical models of the economy can have thousands of variables, say $x _ { 1 } , \ldots , x _ { 5 0 0 0 } ,$ which means that we must work in $\mathbf { R } ^ { 5 0 0 0 }$ . Such a space cannot be dealt with geometrically. However, the algebraic approach works well. Thus our subject is called linear algebra.

For example, $\left( 2 , - 3 , 1 7 , \pi , { \sqrt { 2 } } \right)$ is an element of $\mathbf { R } ^ { 5 } ,$ and we may casually refer to it as a point in $\mathbf { R } ^ { 5 }$ or a vector in $\mathbf { R } ^ { 5 }$ without worrying about whether the geometry of $\mathbf { R } ^ { 5 }$ has any physical meaning.

Recall that we defined the sum of two elements of $\mathbf { F } ^ { n }$ to be the element of $\mathbf { F } ^ { n }$ obtained by adding corresponding coordinates; see 1.13.

As we will now see, addition has a simple geometric interpretation in the special case of $\mathbf { R } ^ { 2 } .$

Suppose we have two vectors u and v in $\mathbf { R } ^ { 2 }$ that we want to add. Move the vector v parallel to itself so that its initial point coincides with the end point of the vector u, as shown here. The sum $u + v$ then equals the vector whose initial point equals the initial point of u and whose end point equals the end point of the vector $v ,$ as shown here.

The sum of two vectors.

In the next definition, the 0 on the right side of the displayed equation is the list $0 \in \mathbf { F } ^ { n } .$

---

## 第 23 页

[Source visual] LADR4e.pdf: A vector and its additive inverse.
Context: The additive inverse of a vector in $\mathbf { R } ^ { 2 }$ is the vector with the same length but pointing in the opposite direction. The figure here illustrates this way of thinking about the additive inverse in $\mathbf { R } ^ { 2 } .$ As you can see, the vector labeled $- x$ has the same length as the vector labeled x but points in the opposite direction. Having dealt with addition in $\mathbf { F } ^ { n } ,$ we now turn to multiplication. We could define a multiplication in $\mathbf { F }

[Source visual] LADR4e.pdf: Source figure
Context: Scalar multiplication in $\mathbf { F } ^ { n }$ multiplies together a scalar and a vector, getting a vector. In contrast, the dot product in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 }$ multiplies together two vectors and gets a scalar. Generalizations of the dot product will become important in Chapter 6. Section 1A Rⁿ and Cⁿ

[图像描述] part01_7cdb9ebd6ea896535047df3d252ca006e751e0ff19a77f85d2fa83854f831792.jpg

数乘示意图，图中标注「Scalar multiplication.」：左侧箭头标 x，中间较短的箭头标 ½x、与 x 同向，右侧较长的箭头标 −³⁄₂x、与 x 反向，说明 λx 的长度为 |λ| 倍、λ<0 时方向相反。

The additive inverse of a vector in $\mathbf { R } ^ { 2 }$ is the vector with the same length but pointing in the opposite direction. The figure here illustrates this way of thinking about the additive inverse in $\mathbf { R } ^ { 2 } .$ As you can see, the vector labeled $- x$ has the same length as the vector labeled x but points in the opposite direction.

A vector and its additive inverse.

Having dealt with addition in $\mathbf { F } ^ { n } ,$ we now turn to multiplication. We could define a multiplication in $\mathbf { F } ^ { n }$ in a similar fashion, starting with two elements of $\mathbf { F } ^ { n }$ and getting another element of $\mathbf { F } ^ { n }$ by multiplying corresponding coordinates. Experience shows that this definition is not useful for our purposes. Another type of multiplication, called scalar multiplication, will be central to our subject. Specifically, we need to define what it means to multiply an element of $\mathbf { F } ^ { n }$ by an element of F.

Scalar multiplication has a nice geometric interpretation in $\mathbf { R } ^ { 2 } .$ If $\lambda > 0$ and $\boldsymbol { x } \in \mathbb { R } ^ { 2 } ,$ then $\lambda x$ is the vector that points in the same direction as x and whose length is λ times the length of x. In other words, to get λx, we shrink or stretch x by a factor of λ, depending on whether $\lambda < 1$ or $\lambda > 1$

If $\lambda < 0$ and $\boldsymbol { x } \in \mathbf { R } ^ { 2 } ,$ then λx is the vector that points in the direction opposite to that of x and whose length is $| \lambda |$ times the length of $x ,$ as shown here.

Scalar multiplication in $\mathbf { F } ^ { n }$ multiplies together a scalar and a vector, getting a vector. In contrast, the dot product in $\mathbf { R } ^ { 2 }$ or $\mathbf { R } ^ { 3 }$ multiplies together two vectors and gets a scalar. Generalizations of the dot product will become important in Chapter 6.

---

## 第 24 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\frac { - 1 + { \sqrt { 3 } } i } { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\lambda ( 2 - 3 i , 5 + 4 i , - 6 + 7 i ) = ( 1 2 - 5 i , 7 + 2 2 i , - 3 2 - 9 i ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 4 , - 3 , 1 , 7 ) + 2 x = ( 5 , 9 , - 6 , 8 ) .
$$

Digression on Fields

A field is a set containing at least two distinct elements called 0 and 1, along with operations of addition and multiplication satisfying all properties listed in 1.3. Thus R and C are fields, as is the set of rational numbers along with the usual operations of addition and multiplication. Another example of a field is the set {0, 1} with the usual operations of addition and multiplication except that $1 + 1$ is defined to equal 0.

In this book we will not deal with fields other than R and C. However, many of the definitions, theorems, and proofs in linear algebra that work for the fields R and C also work without change for arbitrary fields. If you prefer to do so, throughout much of this book (except for Chapters 6 and 7, which deal with inner product spaces) you can think of F as denoting an arbitrary field instead of R or C. For results (except in the inner product chapters) that have as a hypothesis that F is C, you can probably replace that hypothesis with the hypothesis that F is an algebraically closed field, which means that every nonconstant polynomial with coefficients in F has a zero.

A few results, such as Exercise 13 in Section 1C, require the hypothesis on F that $1 + 1 \neq 0$

Exercises 1A

1 Show that $\alpha + \beta = \beta + \alpha$ for all $\alpha , \beta \in \mathbf { C } .$

2 Show that $( \alpha + \beta ) + \lambda = \alpha + ( \beta + \lambda )$ for all $\alpha , \beta , \lambda \in \mathbf { C } .$

3 Show that $( \alpha \beta ) \lambda = \alpha ( \beta \lambda )$ for all $\alpha , \beta , \lambda \in \mathbf { C }$

4 Show that $\lambda ( \alpha + \beta ) = \lambda \alpha + \lambda \beta$ for all $\lambda , \alpha , \beta \in { \bf C }$

5 Show that for every $\alpha \in \mathbf { C }$ , there exists a unique $\beta \in \mathbf { C }$ such that $\alpha + \beta = 0$

6 Show that for every $\alpha \in \mathbf { C }$ with $\alpha \neq 0$ , there exists a unique $\beta \in \mathbf { C }$ such that $\alpha \beta = 1$

7 Show that

$$
\frac { - 1 + { \sqrt { 3 } } i } { 2 }
$$

is a cube root of 1 (meaning that its cube equals 1).

8 Find two distinct square roots of i.

8 Find two distinct square roots of i.

9 Find $x \in \mathbb { R } ^ { 4 }$ such that

$$
( 4 , - 3 , 1 , 7 ) + 2 x = ( 5 , 9 , - 6 , 8 ) .
$$

10 Explain why there does not exist $\lambda \in \mathbf { C }$ such that

$$
\lambda ( 2 - 3 i , 5 + 4 i , - 6 + 7 i ) = ( 1 2 - 5 i , 7 + 2 2 i , - 3 2 - 9 i ) .
$$

Linear Algebra Done $R i g h t ,$ fourth edition, by Sheldon Axler

---

## 第 25 页

11 Show that $( x + y ) + z = x + ( y + z )$ for all $x , y , z \in \mathbf { F } ^ { n } .$

12 Show that $( a b ) x = a ( b x )$ for all $x \in \mathbf { F } ^ { n }$ and all $a , b \in \mathbf { F }$

13 Show that 1x = x for all $x \in \mathbf { F } ^ { n } .$

14 Show that $\lambda ( x + y ) = \lambda x + \lambda y$ for all $\lambda \in \mathbf { F }$ and all $x , y \in \mathbf { F } ^ { n } .$

15 Show that $( a + b ) x = a x + b x$ for all $a , b \in \mathbf { F }$ and all $x \in \mathbf { F } ^ { n } .$

“Can you do addition?" the White Queen asked. “What's one and one and one and one and one and one and one and one and one and one?" "I don't know," said Alice. "I lost count."

---

## 第 26 页

1B Definition of Vector Space

The motivation for the definition of a vector space comes from properties of addition and scalar multiplication in Fⁿ: Addition is commutative, associative, and has an identity. Every element has an additive inverse. Scalar multiplication is associative. Scalar multiplication by 1 acts as expected. Addition and scalar multiplication are connected by distributive properties.

We will define a vector space to be a set V with an addition and a scalar multiplication on V that satisfy the properties in the paragraph above.



Now we are ready to give the formal definition of a vector space.



The following geometric language sometimes aids our intuition.

1.21 definition: vector, point

Elements of a vector space are called vectors or points.

---

## 第 27 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { \infty }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { { ( x _ { 1 } , x _ { 2 } , \ldots ) + ( y _ { 1 } , y _ { 2 } , \ldots ) = ( x _ { 1 } + y _ { 1 } , x _ { 2 } + y _ { 2 } , \ldots ) , } } \\
 { { { } } } \\
 { { \lambda ( x _ { 1 } , x _ { 2 } , \ldots ) = ( \lambda x _ { 1 } , \lambda x _ { 2 } , \ldots ) . } } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
{ \mathbf { F } } ^ { \infty } = \{ ( x _ { 1 } , x _ { 2 } , \ldots ) : x _ { k } \in { \mathbf { F } } { \mathrm { ~ f o r ~ } } k = 1 , 2 , \ldots \} .
$$

The scalar multiplication in a vector space depends on F. Thus when we need to be precise, we will say that $V$ is a vector space over F instead of saying simply that V is a vector space. For example, $\mathbf { R } ^ { n }$ is a vector space over R, and $\mathbf { C } ^ { n }$ is a vector space over C.

Usually the choice of F is either clear from the context or irrelevant. Thus we often assume that F is lurking in the background without specifically mentioning it.

$$
\mathbf { F } ^ { \infty }
$$

$\mathbf { F } ^ { \infty }$ is defined to be the set of all sequences of elements of F:

$$
{ \mathbf { F } } ^ { \infty } = \{ ( x _ { 1 } , x _ { 2 } , \ldots ) : x _ { k } \in { \mathbf { F } } { \mathrm { ~ f o r ~ } } k = 1 , 2 , \ldots \} .

$$

Addition and scalar multiplication on $\mathbf { F } ^ { \infty }$ are defined as expected:

$$
\begin{array} { c } { { ( x _ { 1 } , x _ { 2 } , \ldots ) + ( y _ { 1 } , y _ { 2 } , \ldots ) = ( x _ { 1 } + y _ { 1 } , x _ { 2 } + y _ { 2 } , \ldots ) , } } \\
 { { { } } } \\
 { { \lambda ( x _ { 1 } , x _ { 2 } , \ldots ) = ( \lambda x _ { 1 } , \lambda x _ { 2 } , \ldots ) . } } \end{array}
$$

With these definitions, $\mathbf { F } ^ { \infty }$ becomes a vector space over F, as you should verify. The additive identity in this vector space is the sequence of all $0 ^ { \circ } \mathrm { s }$

Our next example of a vector space involves a set of functions.

---

## 第 28 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 ( x ) = 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 ^ { \prime } = 0 ^ { \prime } + 0 = 0 + 0 ^ { \prime } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( - f ) ( x ) = - f ( x )
$$

As an example of the notation above, if S is the interval [0, 1] and $\mathbf { F } = \mathbf { R }$ , then $\mathbf { R } ^ { [ 0 , 1 ] }$ is the set of real-valued functions on the interval [0, 1].

You should verify all three bullet points in the next example.

1.25 example: $\mathbf { F } ^ { S }$ is a vector space

• If S is a nonempty set, then $\mathbf { F } ^ { S }$ (with the operations of addition and scalar multiplication as defined above) is a vector space over F.

• The additive identity of $\mathbf { F } ^ { S }$ is the function $0 : S  \mathbf { F }$ defined by

$$
0 ( x ) = 0
$$

for all $x \in S .$

• For $f \in \mathbf { F } ^ { S } ,$ the additive inverse of f is the function $- f : S \to \mathbf { F }$ defined by

$$
( - f ) ( x ) = - f ( x )
$$

for all $x \in S .$

The vector space $\mathbf { F } ^ { n }$ is a special case of the vector space $\mathbf { F } ^ { S }$ because each $( x _ { 1 } , \ldots , x _ { n } ) \ \in \ \mathbf { F } ^ { n }$ can be thought of as a function x from the set $\{ 1 , 2 , \ldots , n \}$ to F by writing $x ( k )$ instead of $x _ { k }$ for the $k ^ { \mathrm { { t h } } }$ coordinate of $( x _ { 1 } , \ldots , x _ { n } )$ . In other words,

In other words,



we can think of $\mathbf { F } ^ { n }$ as $\mathbf { F } ^ { \{ 1 , 2 , \hdots , n \} }$ Similarly, we can think of $\mathbf { F } ^ { \infty }$ as $\mathbf { F } ^ { \{ 1 , 2 , \hdots \} } .$

Soon we will see further examples of vector spaces, but first we need to develop some of the elementary properties of vector spaces.

The definition of a vector space requires it to have an additive identity. The next result states that this identity is unique.



Proof Suppose 0 and $0 ^ { \prime }$ are both additive identities for some vector space V. Then

$$
0 ^ { \prime } = 0 ^ { \prime } + 0 = 0 + 0 ^ { \prime } = 0 ,
$$

where the first equality holds because 0 is an additive identity, the second equality comes from commutativity, and the third equality holds because $0 ^ { \prime }$ is an additive identity. Thus $0 ^ { \prime } = 0 \quad$ proving that V has only one additive identity. ■

Each element v in a vector space has an additive inverse, an element w in the vector space such that $v + w = 0$ . The next result shows that each element in a vector space has only one additive inverse.

---

## 第 29 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
w = w + 0 = w + ( v + w ^ { \prime } ) = ( w + v ) + w ^ { \prime } = 0 + w ^ { \prime } = w ^ { \prime } .
$$

Every element in a vector space has a unique additive inverse.

Proof Suppose V is a vector space. Let $v \in V .$ Suppose w and $w ^ { \prime }$ are additive inverses of v. Then

$$
w = w + 0 = w + ( v + w ^ { \prime } ) = ( w + v ) + w ^ { \prime } = 0 + w ^ { \prime } = w ^ { \prime } .
$$

Thus $w = w ^ { \prime } ,$ as desired.

Because additive inverses are unique, the following notation now makes sense.



Almost all results in this book involve some vector space. To avoid having to restate frequently that V is a vector space, we now make the necessary declaration once and for all.



In the next result, 0 denotes a scalar (the number $0 \in \mathbf { F } )$ on the left side of the equation and a vector (the additive identity of V) on the right side of the equation.





Adding the additive inverse of Ov to both sides of the equation above gives 0 = Ov, as desired. ■

In the next result, 0 denotes the additive identity of V. Although their proofs

The result in 1.30 involves the additive identity of V and scalar multiplication. The only part of the definition of a vector space that connects vector addition and scalar multiplication is the distributive property. Thus the distributive property must be used in the proof of 1.30.

are similar, 1.30 and 1.31 are not identical. More precisely, 1.30 states that the product of the scalar 0 and any vector equals the vector 0, whereas 1.31 states that the product of any scalar and the vector 0 equals the vector 0.

---

## 第 30 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
a 0 = a ( 0 + 0 ) = a 0 + a 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v + ( - 1 ) v = 1 v + ( - 1 ) v = \bigl ( 1 + ( - 1 ) \bigr ) v = 0 v = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 v = 0 { \mathrm { f o r a l l } } v \in V .
$$

$$
a 0 = a ( 0 + 0 ) = a 0 + a 0 .
$$

Adding the additive inverse of a0 to both sides of the equation above gives 0 = a0, as desired. ■

Now we show that if an element of V is multiplied by the scalar -1, then the result is the additive inverse of the element of V.

Proof For $v \in V ,$ we have

$$
v + ( - 1 ) v = 1 v + ( - 1 ) v = \bigl ( 1 + ( - 1 ) \bigr ) v = 0 v = 0 .
$$

This equation says that (-1)v, when added to v, gives 0. Thus (-1)v is the additive inverse of v, as desired. ■

Exercises 1B





3 Suppose v, w ∈ V. Explain why there exists a unique $x \in V$ such that v + 3x = w.

4 The empty set is not a vector space. The empty set fails to satisfy only one of the requirements listed in the definition of a vector space (1.20). Which one?

5 Show that in the definition of a vector space (1.20), the additive inverse condition can be replaced with the condition that

$$
0 v = 0 { \mathrm { f o r a l l } } v \in V .
$$

Here the 0 on the left side is the number 0, and the 0 on the right side is the additive identity of V.

The phrase a “condition can be replaced" in a deinition means that the collection of objects satisfying the definition is unchanged if the original condition is replaced with the new condition.

---

## 第 31 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
t \infty = { \left\{ \begin{array} { l l } { - \infty } & { { \mathrm { i f ~ } } t < 0 , } \\
 { 0 } & { { \mathrm { i f ~ } } t = 0 , } \\
 { \infty } & { { \mathrm { i f ~ } } t > 0 , } \end{array} \right. } \qquad t ( - \infty ) = { \left\{ \begin{array} { l l } { \infty } & { { \mathrm { i f ~ } } t < 0 , } \\
 { 0 } & { { \mathrm { i f ~ } } t = 0 , } \\
 { - \infty } & { { \mathrm { i f ~ } } t > 0 , } \end{array} \right. }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { c } { t + \infty = \infty + t = \infty + \infty = \infty , } \\
 { t + ( - \infty ) = ( - \infty ) + t = ( - \infty ) + ( - \infty ) = - \infty , } \\
 { \infty + ( - \infty ) = ( - \infty ) + \infty = 0 . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( u _ { 1 } + i v _ { 1 } ) + ( u _ { 2 } + i v _ { 2 } ) = ( u _ { 1 } + u _ { 2 } ) + i ( v _ { 1 } + v _ { 2 } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( a + b i ) ( u + i v ) = ( a u - b v ) + i ( a v + b u )
$$

6 Let $\infty$ and $- \infty$ denote two distinct objects, neither of which is in R. Define an addition and scalar multiplication on R $\cup \left\{ \infty , - \infty \right\}$ as you could guess from the notation. Specifically, the sum and product of two real numbers is as usual, and for $t \in \mathbf { R }$ define

$$
t \infty = { \left\{ \begin{array} { l l } { - \infty } & { { \mathrm { i f ~ } } t < 0 , } \\
 { 0 } & { { \mathrm { i f ~ } } t = 0 , } \\
 { \infty } & { { \mathrm { i f ~ } } t > 0 , } \end{array} \right. } \qquad t ( - \infty ) = { \left\{ \begin{array} { l l } { \infty } & { { \mathrm { i f ~ } } t < 0 , } \\
 { 0 } & { { \mathrm { i f ~ } } t = 0 , } \\
 { - \infty } & { { \mathrm { i f ~ } } t > 0 , } \end{array} \right. }

$$

and

$$
\begin{array} { c } { t + \infty = \infty + t = \infty + \infty = \infty , } \\
 { t + ( - \infty ) = ( - \infty ) + t = ( - \infty ) + ( - \infty ) = - \infty , } \\
 { \infty + ( - \infty ) = ( - \infty ) + \infty = 0 . } \end{array}
$$

With these operations of addition and scalar multiplication, is $\mathbf { R } \cup \{ \infty , - \infty \}$ a vector space over R? Explain.

Suppose S is a nonempty set. Let $V ^ { S }$ denote the set of functions from $S$ to V. Define a natural addition and scalar multiplication on $V ^ { S } ,$ and show that $V ^ { S }$ is a vector space with these definitions.

8 Suppose V is a real vector space.

8 Suppose V is a real vector space.

• The complexification of V, denoted by $V _ { \mathbf { C } }$ , equals $V \times V .$ An element of $V _ { \mathbf { C } }$ is an ordered pair $( u , v )$ , where u, $v \in V ,$ but we write this as $u + i v .$

• Addition on $V _ { \mathbf { C } }$ is defined by

$$
( u _ { 1 } + i v _ { 1 } ) + ( u _ { 2 } + i v _ { 2 } ) = ( u _ { 1 } + u _ { 2 } ) + i ( v _ { 1 } + v _ { 2 } )
$$

for all $u _ { 1 } , v _ { 1 } , u _ { 2 } , v _ { 2 } \in V .$

• Complex scalar multiplication on $V _ { \mathbf { C } }$ is defined by

$$
( a + b i ) ( u + i v ) = ( a u - b v ) + i ( a v + b u )
$$

for all $a , b \in \mathbf { R }$ and all $u , v \in V .$

Prove that with the definitions of addition and scalar multiplication as above, $V _ { \mathbf { C } }$ is a complex vector space.

Think of V as a subset of $V _ { \mathbf { C } }$ by identifying $u ~ \in ~ V$ with $u + i 0 .$ The construction of $V _ { \mathbf { C } }$ from V can then be thought of as generalizing the construction of $\mathbf { C } ^ { n }$ from $\mathbf { R } ^ { n } .$

7

---

## 第 32 页

1C Subspaces

By considering subspaces, we can greatly expand our examples of vector spaces.



A subset U of V is called a subspace of V if U is also a vector space with the same additive identity, addition, and scalar multiplication as on V.

The next result gives the easiest way to check whether a subset of a vector space is a subspace.

Some people use the terminology linear subspace, which means the same as subspace.



Proof If U is a subspace of V, then U satisfies the three conditions above by the definition of vector space.

Conversely, suppose U satisfies the three conditions above. The first condition ensures that the additive identity of V is in U. The second condition ensures that addition makes sense on U. The third condition ensures that scalar multiplication makes sense on U.

The additive identity condition above could be replaced with the condition that U is nonempty (because then taking $u \in U$ and multiplying it by 0 would imply that $0 \in U )$ . However, if a subset U of V is indeed a subspace, then usually the quickest way to show that U is nonempty is to show that $0 \in U .$

If $u \in U$ , then -u [which equals (-1)u by 1.32] is also in U by the third condition above. Hence every element of U has an additive inverse in U.

The other parts of the definition of a vector space, such as associativity and commutativity, are automatically satisfied for U because they hold on the larger space V. Thus U is a vector space and hence is a subspace of V. ■

The three conditions in the result above usually enable us to determine quickly whether a given subset of V is a subspace of V. You should verify all assertions in the next example.

---

## 第 33 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } ) \in \mathbf { F } ^ { 4 } : x _ { 3 } = 5 x _ { 4 } + b \right\}
$$

1.35 example: subspaces

(a) If $b \in \mathbf { F } ,$ then

$$
\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } ) \in \mathbf { F } ^ { 4 } : x _ { 3 } = 5 x _ { 4 } + b \right\}
$$

is a subspace of $\mathbf { F } ^ { 4 }$ if and only if $b = 0$

(b) The set of continuous real-valued functions on the interval [0, 1] is a subspace of R[0,1].

(c) The set of differentiable real-valued functions on R is a subspace of $\mathbf { R } ^ { \mathbf { R } } .$

(d) The set of differentiable real-valued functions f on the interval (0, 3) such that $f ^ { \prime } ( 2 ) = b$ is a subspace of $\mathbf { R } ^ { ( 0 , 3 ) }$ if and only if $b = 0$

(e) The set of all sequences of complex numbers with limit 0 is a subspace of $\mathbf { C } ^ { \infty } .$

Verifying some of the items above shows the linear structure underlying parts of calculus. For example, (b) above requires the result that the sum of two continuous functions is continuous.

For example, (b) above requires the result that the sum of two continuous functions is continuous. As another example, (d) above requires the result that for a constant $c ,$ the derivative of $c f$ equals c times the derivative of $f .$

The set {0} is the smallest subspace of V, and V itself is the largest subspace of V. The empty set is not a subspace of V because a subspace must be a vector space and hence must contain at least one element, namely, an additive identity.

The subspaces of $\mathbf { R } ^ { 2 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 2 }$ containing the origin, and $\mathbf { R } ^ { 2 } .$ The subspaces of $\mathbf { R } ^ { 3 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 3 }$ containing the origin, all planes in $\mathbf { R } ^ { 3 }$ containing the origin, and $\mathbf { R } ^ { 3 } .$ To prove that all these objects are indeed subspaces is straightforward—the hard part is to show that they are the only subspaces of $\mathbf { R } ^ { 2 }$ and $\mathbf { R } ^ { 3 } .$ That task will be easier after we introduce some additional tools in the next chapter.

Sums of Subspaces

When dealing with vector spaces, we are usually interested only in subspaces, as opposed to arbitrary subsets. The notion of the sum of subspaces will be useful.

The union of subspaces is rarely a subspace (see Exercise 12), which is why we usually work with sums rather than unions.

---

## 第 34 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
U + W = \big \{ ( x , x , y , z ) \in \mathbf { F } ^ { 4 } : x , y , z \in \mathbf { F } \big \} ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U + W = \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \} ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { 3 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( x , x , y , z ) = ( x , x , y , y ) + ( 0 , 0 , 0 , z - y ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U + W \subseteq \{ ( x , x , y , z ) \in \mathbf { F } ^ { 4 } : x , y , z \in \mathbf { F } \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( a , a , b , b ) + ( c , c , c , d ) = ( a + c , a + c , b + c , b + d ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = { \big \{ } ( x , 0 , 0 ) \in \mathbf { F } ^ { 3 } : x \in \mathbf { F } { \big \} } \quad { \mathrm { a n d } } \quad W = { \big \{ } ( 0 , y , 0 ) \in \mathbf { F } ^ { 3 } : y \in \mathbf { F } { \big \} } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \{ ( x , x , y , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \} \quad \mathrm { a n d } \quad W = \{ ( x , x , x , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \} .
$$

Let's look at some examples of sums of subspaces.

$$
\mathbf { F } ^ { 3 }
$$

Suppose U is the set of all elements of $\mathbf { F } ^ { 3 }$ whose second and third coordinates equal 0, and W is the set of all elements of $\mathbf { F } ^ { 3 }$ whose first and third coordinates equal 0:

$$
U = { \big \{ } ( x , 0 , 0 ) \in \mathbf { F } ^ { 3 } : x \in \mathbf { F } { \big \} } \quad { \mathrm { a n d } } \quad W = { \big \{ } ( 0 , y , 0 ) \in \mathbf { F } ^ { 3 } : y \in \mathbf { F } { \big \} } .
$$

Then

$$
U + W = \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \} ,
$$

as you should verify.

1.38 example: a sum of subspaces of $\mathbf { F } ^ { 4 }$

Suppose

$$
U = \{ ( x , x , y , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \} \quad \mathrm { a n d } \quad W = \{ ( x , x , x , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \} .

$$

Using words rather than symbols, we could say that U is the set of elements of $\mathbf { F } ^ { 4 }$ whose first two coordinates equal each other and whose third and fourth coordinates equal each other. Similarly, W is the set of elements of $\mathbf { F } ^ { 4 }$ whose first three coordinates equal each other.

To find a description of $U + W _ { ☉ }$ , consider a typical element $( a , a , b , b )$ of U and a typical element $( c , c , c , d )$ of W, where $a , b , c , d \in \mathbf { F } .$ We have

$$
( a , a , b , b ) + ( c , c , c , d ) = ( a + c , a + c , b + c , b + d ) ,
$$

which shows that every element of $U + W$ has its first two coordinates equal to each other. Thus

1.39

$$
U + W \subseteq \{ ( x , x , y , z ) \in \mathbf { F } ^ { 4 } : x , y , z \in \mathbf { F } \} .
$$

To prove the inclusion in the other direction, suppose x, $y , z \in \mathbf { F }$ Then

$$
( x , x , y , z ) = ( x , x , y , y ) + ( 0 , 0 , 0 , z - y ) ,
$$

where the first vector on the right is in U and the second vector on the right is in W. Thus $( x , x , y , z ) \in U + W _ { : }$ showing that the inclusion 1.39 also holds in the opposite direction.

Hence

$$
U + W = \big \{ ( x , x , y , z ) \in \mathbf { F } ^ { 4 } : x , y , z \in \mathbf { F } \big \} ,
$$

which shows that $U + W$ is the set of elements of $\mathbf { F } ^ { 4 }$ whose first two coordinates equal each other.

The next result states that the sum of subspaces is a subspace, and is in fact the smallest subspace containing all the summands (which means that every subspace containing all the summands also contains the sum).

---

## 第 35 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } + \cdots + v _ { m } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \big \} \quad \mathrm { a n d } \quad W = \big \{ ( 0 , 0 , z ) \in \mathbf { F } ^ { 3 } : z \in \mathbf { F } \big \} .
$$

Proof The reader can verify that $V _ { 1 } + \cdots + V _ { m }$ contains the additive identity 0 and is closed under addition and scalar multiplication. Thus 1.34 implies that $V _ { 1 } + \cdots + V _ { m }$ is a subspace of V.

The subspaces $V _ { 1 } , \ldots , V _ { m }$ are all contained in $V _ { 1 } + \cdots + V _ { m }$ (to see this, consider sums $v _ { 1 } + \cdots + v _ { m }$ where all except one of the $v _ { k } ^ { \cdot } \mathbf { s }$ are 0). Conversely, every subspace of V containing $V _ { 1 } , \ldots , V _ { m }$ contains $V _ { 1 } + \cdots + V _ { m }$ (because subspaces must contain all finite sums of their elements). Thus $V _ { 1 } + \cdots + V _ { m }$ is the smallest subspace of V containing $V _ { 1 } , \dots , V _ { m }$ ■

Direct Sums

Suppose $V _ { 1 } , \ldots , V _ { m }$ are subspaces of V. Every element of $V _ { 1 } + \cdots + V _ { m }$ can be written in the form

$$
v _ { 1 } + \cdots + v _ { m } ,
$$

where each $v _ { k } \ \in \ V _ { k }$ . Of special interest are cases in which each vector in $V _ { 1 } + \cdots + V _ { m }$ can be represented in the form above in only one way. This situation is so important that it gets a special name (direct sum) and a special symbol (⊕).



| 1.42 example: a direct sum of two subspaces

Suppose U is the subspace of $\mathbf { F } ^ { 3 }$ of those vectors whose last coordinate equals 0, and W is the subspace of $\mathbf { F } ^ { 3 }$ of those vectors whose first two coordinates equal 0:

$$
U = \big \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \big \} \quad \mathrm { a n d } \quad W = \big \{ ( 0 , 0 , z ) \in \mathbf { F } ^ { 3 } : z \in \mathbf { F } \big \} .
$$

Then $\mathbf { F } ^ { 3 } = U$ ⊕ W, as you should verify.

---

## 第 36 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { n } = V _ { 1 } \oplus \cdots \oplus V _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 0 , 0 , 0 ) = ( 0 , 0 , 0 ) + ( 0 , 0 , 0 ) + ( 0 , 0 , 0 ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 1 } = \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \} ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 2 } = \big \{ ( 0 , 0 , z ) \in \mathbf { F } ^ { 3 } : z \in \mathbf { F } \big \} ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 3 } = \{ ( 0 , y , y ) \in \mathbf { F } ^ { 3 } : y \in \mathbf { F } \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( x , y , z ) = ( x , y , 0 ) + ( 0 , 0 , z ) + ( 0 , 0 , 0 ) ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 0 , 0 , 0 ) = ( 0 , 1 , 0 ) + ( 0 , 0 , 1 ) + ( 0 , - 1 , - 1 )
$$

1.43 example: a direct sum of multiple subspaces

Suppose $V _ { k }$ is the subspace of $\mathbf { F } ^ { n }$ of To produce ⊕ in TEX, type \oplus. those vectors whose coordinates are all 0, except possibly in the $k ^ { \mathrm { { t h } } }$ slot; for example, $V _ { 2 } = \left\{ ( 0 , x , 0 , \ldots , 0 ) \in \mathbf { F } ^ { n } : x \in \mathbf { F } \right\}$ Then

$$
\mathbf { F } ^ { n } = V _ { 1 } \oplus \cdots \oplus V _ { n } ,
$$

as you should verify.

Sometimes nonexamples add to our understanding as much as examples.

1.44 example: a sum that is not a direct sum

Suppose

$$
V _ { 1 } = \{ ( x , y , 0 ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \} ,
$$

$$
V _ { 2 } = \big \{ ( 0 , 0 , z ) \in \mathbf { F } ^ { 3 } : z \in \mathbf { F } \big \} ,
$$

$$
V _ { 3 } = \{ ( 0 , y , y ) \in \mathbf { F } ^ { 3 } : y \in \mathbf { F } \} .

$$

Then $\mathbf { F } ^ { 3 } = V _ { 1 } + V _ { 2 } + V _ { 3 }$ because every vector $( x , y , z ) \in \mathbf { F } ^ { 3 }$ can be written as

$$
( x , y , z ) = ( x , y , 0 ) + ( 0 , 0 , z ) + ( 0 , 0 , 0 ) ,
$$

where the first vector on the right side is in $V _ { 1 }$ , the second vector is in $V _ { 2 }$ , and the third vector is in $V _ { 3 }$

However, $\mathbf { F } ^ { 3 }$ does not equal the direct sum of $V _ { 1 } , V _ { 2 } , V _ { 3 }$ , because the vector (0, 0, 0) can be written in more than one way as a sum $v _ { 1 } + v _ { 2 } + v _ { 3 }$ , with each $v _ { k } \in V _ { k }$ .

Specifically, we have

$$
( 0 , 0 , 0 ) = ( 0 , 1 , 0 ) + ( 0 , 0 , 1 ) + ( 0 , - 1 , - 1 )
$$

and, of course,

$$
( 0 , 0 , 0 ) = ( 0 , 0 , 0 ) + ( 0 , 0 , 0 ) + ( 0 , 0 , 0 ) ,
$$

where the first vector on the right side of each equation above is in $V _ { 1 }$ , the second vector is in $V _ { 2 }$ , and the third vector is in $V _ { 3 }$ . Thus the sum $V _ { 1 } + V _ { 2 } + V _ { 3 }$ is not a direct sum.

The definition of direct sum requires every vector in the sum to have a unique representation as an appropriate sum. The next result shows that when deciding whether a sum of subspaces is a direct sum, we only need to consider whether 0 can be uniquely written as an appropriate sum.

The symbol ⊕, which is a plus sign inside a circle, reminds us that we are dealing with a special type of sum of subspaces—each element in the direct sum can be represented in only one way as a sum of elements from the specifed subspaces.

---

## 第 37 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = u + w .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( v _ { 1 } - u _ { 1 } ) + \cdots + ( v _ { m } - u _ { m } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = u _ { 1 } + \cdots + u _ { m } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = v _ { 1 } + \cdots + v _ { m }
$$

Proof First suppose $V _ { 1 } + \cdots + V _ { m }$ is a direct sum. Then the definition of direct sum implies that the only way to write 0 as a sum $v _ { 1 } + \cdots + v _ { m }$ , where each $v _ { k } \in V _ { k }$ is by taking each $v _ { k }$ equal to 0.

Now suppose that the only way to write 0 as a sum $v _ { 1 } + \cdots + v _ { m }$ , where each $v _ { k } \in V _ { k }$ , is by taking each $v _ { k }$ equal to 0. To show that $V _ { 1 } + \cdots + V _ { m }$ is a direct sum, let $v \in V _ { 1 } + \cdots + V _ { m }$ . We can write

$$
v = v _ { 1 } + \cdots + v _ { m }
$$

for some $v _ { 1 } \in V _ { 1 } , \ldots , v _ { m } \in V _ { m }$ To show that this representation is unique, suppose we also have

$$
v = u _ { 1 } + \cdots + u _ { m } ,
$$

where $u _ { 1 } \in V _ { 1 } , \dots , u _ { m } \in V _ { m }$ . Subtracting these two equations, we have

$$
0 = ( v _ { 1 } - u _ { 1 } ) + \cdots + ( v _ { m } - u _ { m } ) .

Subtracting these two equations, we have

$$
0 = ( v _ { 1 } - u _ { 1 } ) + \cdots + ( v _ { m } - u _ { m } ) .
$$

Because $v _ { 1 } - u _ { 1 } \in V _ { 1 } , \dots , v _ { m } - u _ { m } \in V _ { m }$ , the equation above implies that each $v _ { k } - u _ { k }$ equals 0. Thus $v _ { 1 } = u _ { 1 } , \ldots , v _ { m } = u _ { m }$ , as desired. ■

The next result gives a simple condition for testing whether a sum of two subspaces is a direct sum.

■

The next result gives a simple condition for testing whether a sum of two subspaces is a direct sum.





Proof First suppose that $U + W$ is a direct sum. If $v \in U \cap W$ , then $0 = v + ( - v )$ where $v \in U \mathrm { { a n d } } - v \in W .$ By the unique representation of 0 as the sum of a vector in U and a vector in W, we have $v = 0$ Thus $U \cap W = \{ 0 \}$ , completing the proof in one direction.

To prove the other direction, now suppose $U \cap W = \{ 0 \}$ . To prove that $U + W$ is a direct sum, suppose $u \in U , w \in W$ and

$$
0 = u + w .
$$

To complete the proof, we only need to show that $u = w = 0 \ ( \mathrm { { b y } \ 1 . 4 5 ) }$ . The equation above implies that $u = - w \in W .$ Thus $u \in U \cap W .$ Hence $u = 0$ which by the equation above implies that $w = 0 ,$ , completing the proof. ■

---

## 第 38 页

The result above deals only with the case of two subspaces. When asking about a possible direct sum with more than two subspaces, it is not enough to test that each pair of the subspaces intersect only at 0. To see this, consider Example 1.44. In that nonexample of a direct sum, we have $V _ { 1 } \cap V _ { 2 } = V _ { 1 } \cap V _ { 3 } = V _ { 2 } \cap V _ { 3 } = \{ 0 \}$

Sums of subspaces are analogous to unions of subsets. Similarly, direct sums of subspaces are analogous to disjoint unions of subsets. No two subspaces of a vector space can be disjoint, because both contain 0. So disjointness is replaced, at least in the case of two subspaces, with the requirement that the intersection equal {0}.

No two subspaces of a vector space can be disjoint, because both contain 0. So disjointness is replaced, at least in the case of two subspaces, with the requirement that the intersection equal {0}.

Exercises 1C

1 For each of the following subsets of $\mathbf { F } ^ { 3 } ,$ determine whether it is a subspace of $\mathbf { F } ^ { 3 }$

(a) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } + 2 x _ { 2 } + 3 x _ { 3 } = 0 \right\}$

(b) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } + 2 x _ { 2 } + 3 x _ { 3 } = 4 \right\}$

(c) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } x _ { 2 } x _ { 3 } = 0 \right\}$

(d) $\left\{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } ) \in \mathbf { F } ^ { 3 } : x _ { 1 } = 5 x _ { 3 } \right\}$

2 Verify all assertions about subspaces in Example 1.35.

3 Show that the set of differentiable real-valued functions $f$ on the interval $( - 4 , 4 )$ such that $f ^ { \prime } ( - 1 ) = 3 f ( 2 )$ is a subspace of $\mathbf { R } ^ { ( - 4 , 4 ) } .$

4 Suppose $b \in \mathbf { R }$ . Show that the set of continuous real-valued functions $f$ on the interval [0, 1] such that $\textstyle \int _ { 0 } ^ { 1 } f = b$ is a subspace of $\mathbf { R } ^ { [ 0 , 1 ] }$ if and only if $b = 0 .$

5 Is $\mathbf { R } ^ { 2 }$ a subspace of the complex vector space ${ \mathbf { } } { \mathbf { C } } ^ { 2 } \mathbf { \hat { \mathbf { \xi } } } ^ { }$

6 (a) Is $\left\{ ( a , b , c ) \in \mathbf { R } ^ { 3 } : a ^ { 3 } = b ^ { 3 } \right\}$ a subspace of $\mathbf { R } ^ { 3 \cdot }$

(b) Is $\left\{ ( a , b , c ) \in \mathbf { C } ^ { 3 } : a ^ { 3 } = b ^ { 3 } \right\}$ a subspace of ${ \bf C } ^ { 3 } \mathrm { ?

}$

7 Prove or give a counterexample: If U is a nonempty subset of $\mathbf { R } ^ { 2 }$ such that U is closed under addition and under taking additive inverses (meaning $- u \in U$ whenever $u \in U )$ , then U is a subspace of $\mathbf { R } ^ { 2 } .$

8 Give an example of a nonempty subset U of $\mathbf { R } ^ { 2 }$ such that U is closed under scalar multiplication, but U is not a subspace of $\mathbf { R } ^ { 2 } .$

9 A function $f \colon \mathbf { R }  \mathbf { R } \quad$ is called periodic if there exists a positive number p such that $f ( x ) = f ( x + p )$ for all $x \in \mathbf { R }$ . Is the set of periodic functions from R to R a subspace of $\mathbf { R } ^ { \mathbf { R } } ?$ Explain.

10 Suppose $V _ { 1 }$ and $V _ { 2 }$ are subspaces of V. Prove that the intersection $V _ { 1 } \cap V _ { 2 }$ is a subspace of V.

---

## 第 39 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ ( x , y , x + y , x - y , 2 x ) \in \mathbf { F } ^ { 5 } : x , y \in \mathbf { F } \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ ( x , y , x + y , x - y , 2 x ) \in \mathbf { F } ^ { 5 } : x , y \in \mathbf { F } \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ ( x , - x , 2 x ) \in { \bf F } ^ { 3 } : x \in { \bf F } \big \} \quad \mathrm { a n d } \quad W = \big \{ ( x , x , 2 x ) \in { \bf F } ^ { 3 } : x \in { \bf F } \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V _ { 1 } + U = V _ { 2 } + U ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( V _ { 1 } + V _ { 2 } ) + V _ { 3 } = V _ { 1 } + ( V _ { 2 } + V _ { 3 } ) ?
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ ( x , x , y , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \big \} .
$$

11 Prove that the intersection of every collection of subspaces of V is a subspace of V.

12 Prove that the union of two subspaces of V is a subspace of V if and only if one of the subspaces is contained in the other.

13 Prove that the union of three subspaces of V is a subspace of V if and only if one of the subspaces contains the other two.

This exercise is surprisingly harder than Exercise 12, possibly because this exercise is not true if we replace F with a field containing only two elements.

14 Suppose

$$
U = \big \{ ( x , - x , 2 x ) \in { \bf F } ^ { 3 } : x \in { \bf F } \big \} \quad \mathrm { a n d } \quad W = \big \{ ( x , x , 2 x ) \in { \bf F } ^ { 3 } : x \in { \bf F } \big \} .
$$

Describe U + W using symbols, and also give a description of $U + W$ that uses no symbols.

15 Suppose U is a subspace of V. What is $U + U ?$

16 Is the operation of addition on the subspaces of V commutative? In other words, if U and W are subspaces of V, is $U + W = W + U ?$

Is the operation of addition on the subspaces of V associative?

In other words, if U and W are subspaces of V, is $U + W = W + U ?$

Is the operation of addition on the subspaces of V associative? In other words, if $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of V, is

$$
( V _ { 1 } + V _ { 2 } ) + V _ { 3 } = V _ { 1 } + ( V _ { 2 } + V _ { 3 } ) ?
$$

Does the operation of addition on the subspaces of V have an additive identity? Which subspaces have additive inverses?

19 Prove or give a counterexample: If $V _ { 1 } , V _ { 2 } , U$ are subspaces of V such that

$$
V _ { 1 } + U = V _ { 2 } + U ,
$$

then $V _ { 1 } = V _ { 2 }$

20 Suppose

$$
U = \big \{ ( x , x , y , y ) \in \mathbf { F } ^ { 4 } : x , y \in \mathbf { F } \big \} .
$$

Find a subspace W of $\mathbf { F } ^ { 4 }$ such that $\mathbf { F } ^ { 4 } = U \oplus W$

21 Suppose

$$
U = \big \{ ( x , y , x + y , x - y , 2 x ) \in \mathbf { F } ^ { 5 } : x , y \in \mathbf { F } \big \} .

$$

Find a subspace W of $\mathbf { F } ^ { 5 }$ such that $\mathbf { F } ^ { 5 } = U \oplus W$

22 Suppose

$$
U = \big \{ ( x , y , x + y , x - y , 2 x ) \in \mathbf { F } ^ { 5 } : x , y \in \mathbf { F } \big \} .
$$

Find three subspaces $W _ { 1 } , W _ { 2 } , W _ { 3 }$ of $\mathbf { F } ^ { 5 } ,$ none of which equals {0}, such that $\mathbf { F } ^ { 5 } = U \oplus W _ { 1 } \oplus W _ { 2 } \oplus W _ { 3 } $

---

## 第 40 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
f ( - x ) = f ( x )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
f ( - x ) = - f ( x )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = V _ { 1 } \oplus U \quad { \mathrm { a n d } } \quad V = V _ { 2 } \oplus U ,
$$

23 Prove or give a counterexample: If $V _ { 1 } , V _ { 2 } , U$ are subspaces of V such that

$$
V = V _ { 1 } \oplus U \quad { \mathrm { a n d } } \quad V = V _ { 2 } \oplus U ,
$$

then $V _ { 1 } = V _ { 2 }$

Hint: When trying to discover whether a conjecture in linear algebra is true or false, it is often useful to start by experimenting in $\mathbf { F } ^ { 2 } .$

24 A function $f \colon  { \mathbf { R } }   { \mathbf { R } }$ is called even if

$$
f ( - x ) = f ( x )
$$

for all $x \in \mathbf { R }$ . A function $f \colon \mathbf { R }  \mathbf { R } \quad$ is called odd if

$$
f ( - x ) = - f ( x )
$$

for all $x \in \mathbf { R }$ . Let $V _ { \mathrm { e } }$ denote the set of real-valued even functions on R and let $V _ { \mathrm { o } }$ denote the set of real-valued odd functions on R. Show that $\mathbf { R } ^ { \mathbf { R } } = V _ { \mathrm { e } } \oplus V _ { \mathrm { o } }$

---

## 第 41 页

[Source visual] LADR4e.pdf: Source figure
Context: • V denotes a vector space over F. 27

[图像描述] part01_19025d15c0cea6e0e16c129ae60a9a81a5723c43c0ad0850628b8c5ec7cf219d.jpg

照片：普林斯顿高等研究院（IAS）主楼 Fuld Hall——红砖乔治式建筑，中部立有白色钟楼与绿色穹顶，屋顶覆有铜绿，前景为冬季落叶的树木与草坪；书中提到 Paul Halmos 正是在此楼写出第一本现代线性代数教材。

Chapter 2 Finite-Dimensional Vector Spaces

In the last chapter we learned about vector spaces. Linear algebra focuses not on arbitrary vector spaces, but on finite-dimensional vector spaces, which we introduce in this chapter.

We begin this chapter by considering linear combinations of lists of vectors. This leads us to the crucial concept of linear independence. The linear dependence lemma will become one of our most useful tools.

A list of vectors in a vector space that is small enough to be linearly independent and big enough so the linear combinations of the list fill up the vector space is called a basis of the vector space. We will see that every basis of a vector space has the same length, which will allow us to define the dimension of a vector space.

This chapter ends with a formula for the dimension of the sum of two subspaces.

standing assumptions for this chapter

• F denotes R or C.

• V denotes a vector space over F.

---

## 第 42 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 1 7 , - 4 , 5 ) = a _ { 1 } ( 2 , 1 , - 3 ) + a _ { 2 } ( 1 , - 2 , 4 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
1 7 = 2 a _ { 1 } + a _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 1 7 , - 4 , 2 ) = 6 ( 2 , 1 , - 3 ) + 5 ( 1 , - 2 , 4 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
- 4 = a _ { 1 } - 2 a _ { 2 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
5 = - 3 a _ { 1 } + 4 a _ { 2 }
$$

2A Span and Linear Independence

We have been writing lists of numbers surrounded by parentheses, and we will continue to do so for elements of $\mathbf { F } ^ { n }$ ; for example, $( 2 , - 7 , 8 ) \in \mathbf { F } ^ { 3 } .$ However, now we need to consider lists of vectors (which may be elements of $\mathbf { F } ^ { n }$ or of other vector spaces). To avoid confusion, we will usually write lists of vectors without surrounding parentheses. For example, (4, 1, 6), (9, 5, 7) is a list of length two of vectors in $\mathbf { R } ^ { 3 } .$

2.1 notation: list of vectors

We will usually write lists of vectors without surrounding parentheses.

Linear Combinations and Span

A sum of scalar multiples of the vectors in a list is called a linear combination of the list. Here is the formal definition.

2.3 example: linear combinations in $\mathbf { R } ^ { 3 }$

• (17, −4, 2) is a linear combination of (2, 1, -3), (1, -2, 4), which is a list of length two of vectors in $\mathbf { R } ^ { 3 } ,$ because

$$
( 1 7 , - 4 , 2 ) = 6 ( 2 , 1 , - 3 ) + 5 ( 1 , - 2 , 4 ) .
$$

• (17, -4, 5) is not a linear combination of (2, 1, -3), (1, -2, 4), which is a list of length two of vectors in $\mathbf { R } ^ { 3 } ,$ because there do not exist numbers $a _ { 1 } , a _ { 2 } \in \mathbf { R }$ such that

$$
( 1 7 , - 4 , 5 ) = a _ { 1 } ( 2 , 1 , - 3 ) + a _ { 2 } ( 1 , - 2 , 4 ) .
$$

In other words, the system of equations

$$
1 7 = 2 a _ { 1 } + a _ { 2 }
$$

$$
- 4 = a _ { 1 } - 2 a _ { 2 }
$$

$$
5 = - 3 a _ { 1 } + 4 a _ { 2 }
$$

has no solutions (as you should verify).

---

## 第 43 页

2.5 example: span

The previous example shows that in $\mathbf { R } ^ { 3 }$

$( 1 7 , - 4 , 2 ) \in \operatorname { s p a n } \big ( ( 2 , 1 , - 3 ) , ( 1 , - 2 , 4 ) \big )$

$( 1 7 , - 4 , 5 ) \not \in \mathrm { s p a n } \big ( ( 2 , 1 , - 3 ) , ( 1 , - 2 , 4 ) \big )$

---

## 第 44 页

Now we can make one of the key definitions in linear algebra.





The definition of a polynomial is no doubt already familiar to you.



With the usual operations of addition and scalar multiplication, ${ \mathcal { P } } ( \mathbf { F } )$ is a vector space over F, as you should verify. Hence ${ \mathcal { P } } ( \mathbf { F } )$ is a subspace of $\mathbf { F } ^ { \mathbf { F } } ,$ the vector space of functions from F to F.

If a polynomial (thought of as a function from F to F) is represented by two sets of coefficients, then subtracting one representation of the polynomial from the other produces a polynomial that is identically zero as a function on F and hence has all zero coefficients (if you are unfamiliar with this fact, just believe it for now; we will prove it later—see 4.8). Conclusion: the coefficients of a polynomial are uniquely determined by the polynomial. Thus the next definition uniquely defines the degree of a polynomial.

---

## 第 45 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = c _ { 1 } v _ { 1 } + \cdots + c _ { m } v _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( a _ { 1 } - c _ { 1 } ) v _ { 1 } + \cdots + ( a _ { m } - c _ { m } ) v _ { m } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } .
$$

In the next definition, we use the convention that $- \infty < m$ , which means that the polynomial 0 is in $\mathcal { P } _ { m } ( \mathbf { F } )$



If m is a nonnegative integer, then $\mathcal { P } _ { m } ( \mathbf { F } ) = \operatorname { s p a n } ( 1 , z , \dots , z ^ { m } )$ [here we slightly abuse notation by letting $z ^ { k }$ denote a function]. Thus $\mathcal { P } _ { m } ( \mathbf { F } )$ is a finite-dimensional vector space for each nonnegative integer m.



2.14 example: $\mathcal { P } ( \mathbf { F } )$ is infinite-dimensional

Consider any list of elements of ${ \mathcal { P } } ( \mathbf { F } )$ . Let m denote the highest degree of the polynomials in this list. Then every polynomial in the span of this list has degree at most m. Thus $z ^ { m + 1 }$ is not in the span of our list. Hence no list spans ${ \mathcal { P } } ( \mathbf { F } )$ . Thus ${ \mathcal { P } } ( \mathbf { F } )$ is infinite-dimensional.

Linear Independence

Suppose $v _ { 1 } , \dots , v _ { m } \in V$ and $v \in$ span $( v _ { 1 } , \ldots , v _ { m } )$ .

By the definition of span, there exist $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F }$ such that

$$
v = a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } .
$$

Consider the question of whether the choice of scalars in the equation above is unique. Suppose $c _ { 1 } , \ldots , c _ { m }$ is another set of scalars such that

$$
v = c _ { 1 } v _ { 1 } + \cdots + c _ { m } v _ { m } .
$$

Subtracting the last two equations, we have

$$
0 = ( a _ { 1 } - c _ { 1 } ) v _ { 1 } + \cdots + ( a _ { m } - c _ { m } ) v _ { m } .
$$

---

## 第 46 页

Thus we have written 0 as a linear combination of $( v _ { 1 } , \ldots , v _ { m } )$ . If the only way to do this is by using 0 for all the scalars in the linear combination, then each $a _ { k } - c _ { k }$ equals 0, which means that each $a _ { k }$ equals $c _ { k }$ (and thus the choice of scalars was indeed unique). This situation is so important that we give it a special name—linear independence—which we now define.



The reasoning above shows that $v _ { 1 } , \dots , v _ { m }$ is linearly independent if and only if each vector in span $( v _ { 1 } , \ldots , v _ { m } )$ has only one representation as a linear combination of $v _ { 1 } , \dots , v _ { m }$

---

## 第 47 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { k } = - \frac { a _ { 1 } } { a _ { k } } v _ { 1 } - \cdots - \frac { a _ { k - 1 } } { a _ { k } } v _ { k - 1 } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
2 ( 2 , 3 , 1 ) + 3 ( 1 , - 1 , 2 ) + ( - 1 ) ( 7 , 3 , 8 ) = ( 0 , 0 , 0 ) .
$$

If some vectors are removed from a linearly independent list, the remaining list is also linearly independent, as you should verify.



• (2, 3, 1), (1, −1, 2), (7, 3, 8) is linearly dependent in $\mathbf { F } ^ { 3 }$ because

$$
2 ( 2 , 3 , 1 ) + 3 ( 1 , - 1 , 2 ) + ( - 1 ) ( 7 , 3 , 8 ) = ( 0 , 0 , 0 ) .
$$

• The list (2, 3, 1), (1, -1, 2), (7,3, c) is linearly dependent in $\mathbf { F } ^ { 3 }$ if and only if $c = 8 ,$ as you should verify.

• If some vector in a list of vectors in V is a linear combination of the other vectors, then the list is linearly dependent. (Proof: After writing one vector in the list as equal to a linear combination of the other vectors, move that vector to the other side of the equation, where it will be multiplied by —1.)

• Every list of vectors in V containing the 0 vector is linearly dependent. (This is a special case of the previous bullet point.)

The next lemma is a terrific tool. It states that given a linearly dependent list of vectors, one of the vectors is in the span of the previous ones. Furthermore, we can throw out that vector without changing the span of the original list.

Proof Because the list $v _ { 1 } , \ldots , v _ { m }$ is linearly dependent, there exist numbers $a _ { 1 } , \ldots , a _ { m } \in \mathbf { F } .$ , not all 0, such that

$$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } = 0 .
$$

Let k be the largest element of $\{ 1 , \ldots , m \}$ such that $a _ { k } \neq 0$ . Then

$$
v _ { k } = - \frac { a _ { 1 } } { a _ { k } } v _ { 1 } - \cdots - \frac { a _ { k - 1 } } { a _ { k } } v _ { k - 1 } ,
$$

which proves that $v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k - 1 } )$ , as desired.

---

## 第 48 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 1 , 2 , 3 ) , ( 6 , 5 , 4 ) , ( 1 5 , 1 6 , 1 7 ) , ( 8 , 9 , 7 )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 1 5 , 1 6 , 1 7 ) = a ( 1 , 2 , 3 ) + b ( 6 , 5 , 4 ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { k } = b _ { 1 } v _ { 1 } + \cdots + b _ { k - 1 } v _ { k - 1 } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u = c _ { 1 } v _ { 1 } + \cdots + c _ { m } v _ { m } .
$$

Now suppose k is any element of $\{ 1 , \ldots , m \}$ such that $v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k - 1 } )$ Let $b _ { 1 } , \dotsc , b _ { k - 1 } \in \mathbf { F }$ be such that

2.20

$$
v _ { k } = b _ { 1 } v _ { 1 } + \cdots + b _ { k - 1 } v _ { k - 1 } .
$$

Suppose $u \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { m } )$ . Then there exist $c _ { 1 } , \ldots , c _ { m } \in \mathbf { F }$ such that

$$
u = c _ { 1 } v _ { 1 } + \cdots + c _ { m } v _ { m } .
$$

In the equation above, we can replace $v _ { k }$ with the right side of 2.20, which shows that u is in the span of the list obtained by removing the $k ^ { \mathrm { t h } }$ term from $v _ { 1 } , \dots , v _ { m } .$ Thus removing the $k ^ { \mathrm { t h } }$ term of the list $v _ { 1 } , \dots , v _ { m }$ does not change the span of the list.

■

If $k = 1$ in the linear dependence lemma, then $v _ { k } \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { k - 1 } )$ means that $v _ { 1 } = 0$ , because span ${ \mathrm { ( ~ ) } } = \{ 0 \}$ . Note also that parts of the proof of the linear dependence lemma need to be modified if $k = 1$ . In general, the proofs in the rest of the book will not call attention to special cases that must be considered involving lists of length 0, the subspace {0}, or other trivial cases for which the result is true but needs a slightly different proof. Be sure to check these special cases yourself.

| 2.21 example: smallest k in linear dependence lemma

Consider the list

$$
( 1 , 2 , 3 ) , ( 6 , 5 , 4 ) , ( 1 5 , 1 6 , 1 7 ) , ( 8 , 9 , 7 )
$$

in $\mathbf { R } ^ { 3 } .$ This list of length four is linearly dependent, as we will soon see. Thus the linear dependence lemma implies that there exists $k \in \left\{ 1 , 2 , 3 , 4 \right\}$ such that the $k ^ { \mathrm { t h } }$ vector in this list is a linear combination of the previous vectors in the list. Let's see how to find the smallest value of k that works.

Taking k = 1 in the linear dependence lemma works if and only if the first vector in the list equals 0.

Let's see how to find the smallest value of k that works.

Taking k = 1 in the linear dependence lemma works if and only if the first vector in the list equals 0. Because (1, 2, 3) is not the 0 vector, we cannot take $k = 1$ for this list.

Taking k = 2 in the linear dependence lemma works if and only if the second vector in the list is a scalar multiple of the first vector. However, there does not exist $c \in \mathbf { R }$ such that $( 6 , 5 , 4 ) = c ( 1 , 2 , 3 )$ . Thus we cannot take k = 2 for this list.

Taking k = 3 in the linear dependence lemma works if and only if the third vector in the list is a linear combination of the first two vectors. Thus for the list in this example, we want to know whether there exist $a , b \in \mathbf { R }$ such that

$$
( 1 5 , 1 6 , 1 7 ) = a ( 1 , 2 , 3 ) + b ( 6 , 5 , 4 ) .
$$

The equation above is equivalent to a system of three linear equations in the two unknowns a, b. Using Gaussian elimination or appropriate software, we find that a = 3, b = 2 is a solution of the equation above, as you can verify. Thus for the list in this example, taking k = 3 is the smallest value of k that works in the linear dependence lemma.

---

## 第 49 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } , w _ { 1 } , \ldots , w _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler Now we come to a key result. It says that no linearly independent list in V is longer than a spanning list in V.
Structured table: <table><tr><td>2.22 length of linearly independent list ≤ length of spanning list</td>
</tr>
<tr><td>In a finite-dimensional vector space, the length of every linearly independent list of vectors is less than or equal to the length of every spanning list of vectors.</td>
</tr>
</table>

[图像描述] part01_bde7d0f9b6cbf22766f39fded29ae77e8c1387cca7961bab9787ad9c2e288ba5.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 2.22 length of linearly independent list ≤ length of spanning list，正文为：在有限维向量空间中，每个线性无关向量组的长度都不大于每个张成组的长度。

<table><tr><td>2.22 length of linearly independent list ≤ length of spanning list</td>
</tr>
<tr><td>In a finite-dimensional vector space, the length of every linearly independent list of vectors is less than or equal to the length of every spanning list of vectors.</td>
</tr>
</table>

Now we come to a key result. It says that no linearly independent list in V is longer than a spanning list in V.

Proof Suppose that $u _ { 1 } , \ldots , u _ { m }$ is linearly independent in V. Suppose also that $w _ { 1 } , \ldots , w _ { n }$ spans V. We need to prove that $m \leq n$ We do so through the process described below with m steps; note that in each step we add one of the $u '$ s and remove one of the $w \mathbf { \dot { s } }$

Step 1

Let B be the list $w _ { 1 } , \ldots , w _ { n }$ , which spans V. Adjoining $u _ { 1 }$ at the beginning of this list produces a linearly dependent list (because $u _ { 1 }$ can be written as a linear combination of $w _ { 1 } , \ldots , w _ { n } )$ . In other words, the list

$$
u _ { 1 } , w _ { 1 } , \ldots , w _ { n }
$$

is linearly dependent

Thus by the linear dependence lemma (2.19), one of the vectors in the list above is a linear combination of the previous vectors in the list.

We know that $u _ { 1 } \neq 0$ because the list $u _ { 1 } , \ldots , u _ { m }$ is linearly independent. Thus $u _ { 1 }$ is not in the span of the previous vectors in the list above (because $u _ { 1 }$ is not in {0}, which is the span of the empty list). Hence the linear dependence lemma implies that we can remove one of the $w \mathbf { \hat { s } }$ so that the new list B (of length n) consisting of $u _ { 1 }$ and the remaining $w ^ { \prime } \mathbf { s }$ spans V.

Step k, for $k = 2 , . . . , m$

The list B (of length n) from step $k - 1$ spans V. In particular, $\boldsymbol { u } _ { k }$ is in the span of the list B. Thus the list of length $( n + 1 )$ obtained by adjoining $\boldsymbol { u } _ { k }$ to $B ,$ placing it just after $u _ { 1 } , \ldots , u _ { k - 1 }$ , is linearly dependent. By the linear dependence lemma (2.19), one of the vectors in this list is in the span of the previous ones, and because $u _ { 1 } , \ldots , u _ { k }$ is linearly independent, this vector cannot be one of the $u ^ { \prime } \mathrm { s }$

Hence there still must be at least one remaining w at this step.

We can remove from our new list (after adjoining $\boldsymbol { u } _ { k }$ in the proper place) a w that is a linear combination of the previous vectors in the list, so that the new list B (of length n) consisting of $u _ { 1 } , \ldots , u _ { k }$ and the remaining $w '$ s spans V.

After step m, we have added all the $u ^ { \prime } \mathrm { s }$ and the process stops. At each step as we add a u to B, the linear dependence lemma implies that there is some w to remove. Thus there are at least as many $w ^ { \prime } \mathbf { s }$ as $u ^ { \star } \mathrm { s }$ ■

---

## 第 50 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { k } \notin \operatorname { s p a n } ( u _ { 1 } , \ldots , u _ { k - 1 } ) .
$$

The next two examples show how the result above can be used to show, without any computations, that certain lists are not linearly independent and that certain lists do not span a given vector space.

|2.23 example: no list of length 4 is linearly independent in $\mathbf { R } ^ { 3 }$

The list $( 1 , 0 , 0 ) , ( 0 , 1 , 0 ) , ( 0 , 0 , 1 )$ , which has length three, spans $\mathbf { R } ^ { 3 } .$ Thus no list of length larger than three is linearly independent in $\mathbf { R } ^ { 3 } .$

For example, we now know that $( 1 , 2 , 3 ) , ( 4 , 5 , 8 ) , ( 9 , 6 , 7 ) , ( - 3 , 2 , 8 )$ , which is a list of length four, is not linearly independent in $\mathbf { R } ^ { 3 } .$

2.24 example: no list of length 3 spans $\mathbb { R } ^ { 4 }$

The list $( 1 , 0 , 0 , 0 ) , ( 0 , 1 , 0 , 0 ) , ( 0 , 0 , 1 , 0 ) , ( 0 , 0 , 0 , 1 )$ , which has length four, is linearly independent in $\mathbf { R } ^ { 4 } .$ Thus no list of length less than four spans $\mathbb { R } ^ { 4 } .$

For example, we now know that $( 1 , 2 , 3 , - 5 ) , ( 4 , 5 , 8 , 3 ) ,

$

For example, we now know that $( 1 , 2 , 3 , - 5 ) , ( 4 , 5 , 8 , 3 ) , ( 9 , 6 , 7 , - 1 )$ , which is a list of length three, does not span $\mathbf { R } ^ { 4 } .$

Our intuition suggests that every subspace of a finite-dimensional vector space should also be finite-dimensional. We now prove that this intuition is correct.

2.25 inite-dimensional subspaces

Every subspace of a finite-dimensional vector space is finite-dimensional.

Proof Suppose V is finite-dimensional and U is a subspace of V. We need to prove that U is finite-dimensional. We do this through the following multistep construction.

Step 1

If $U = \{ 0 \}$ , then U is finite-dimensional and we are done. If $U \neq \{ 0 \}$ , then choose a nonzero vector $u _ { 1 } \in U$

Step k

If $U = \operatorname { s p a n } ( u _ { 1 } , \dotsc , u _ { k - 1 } )$ , then U is finite-dimensional and we are done. If $U \neq \operatorname { s p a n } ( u _ { 1 } , \dots , u _ { k - 1 } )$ , then choose a vector $u _ { k } \in U$ such that

$$
u _ { k } \notin \operatorname { s p a n } ( u _ { 1 } , \ldots , u _ { k - 1 } ) .

$$

After each step, as long as the process continues, we have constructed a list of vectors such that no vector in this list is in the span of the previous vectors. Thus after each step we have constructed a linearly independent list, by the linear dependence lemma (2.19). This linearly independent list cannot be longer than any spanning list of V (by 2.22). Thus the process eventually terminates, which means that U is finite-dimensional. ■

---

## 第 51 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } - v _ { 2 } , v _ { 2 } - v _ { 3 } , v _ { 3 } - v _ { 4 } , v _ { 4 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } - v _ { 2 } , v _ { 2 } - v _ { 3 } , v _ { 3 } - v _ { 4 } , v _ { 4 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ ( x , y , z ) \in \mathbf { F } ^ { 3 } : x + y + z = 0 \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 3 , 1 , 4 ) , ( 2 , - 3 , 5 ) , ( 5 , 9 , t )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
5 v _ { 1 } - 4 v _ { 2 } , v _ { 2 } , v _ { 3 } , \ldots , v _ { m }
$$

Exercises 2A

1 Find a list of four distinct vectors in $\mathbf { F } ^ { 3 }$ whose span equals

$$
\{ ( x , y , z ) \in \mathbf { F } ^ { 3 } : x + y + z = 0 \} .
$$

2 Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ spans V, then the list

$$
v _ { 1 } - v _ { 2 } , v _ { 2 } - v _ { 3 } , v _ { 3 } - v _ { 4 } , v _ { 4 }
$$

also spans V.

3 Suppose $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V. For $k \in \{ 1 , \ldots , m \}$ , let

$$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

Show that span $( v _ { 1 } , \ldots , v _ { m } ) = \operatorname { s p a n } ( w _ { 1 } , \ldots , w _ { m } )$

4 (a) Show that a list of length one in a vector space is linearly independent if and only if the vector in the list is not 0.

(b) Show that a list of length two in a vector space is linearly independent if and only if neither of the two vectors in the list is a scalar multiple of the other.

(b) Show that a list of length two in a vector space is linearly independent if and only if neither of the two vectors in the list is a scalar multiple of the other.

5 Find a number t such that

$$
( 3 , 1 , 4 ) , ( 2 , - 3 , 5 ) , ( 5 , 9 , t )
$$

is not linearly independent in $\mathbf { R } ^ { 3 } .$

Show that the list (2, 3, 1), (1, -1, 2), (7, 3, c) is linearly dependent in $\mathbf { F } ^ { 3 }$ if and only if $c = 8$

(a) Show that if we think of C as a vector space over R, then the list $1 + i , 1 - i$ is linearly independent.

(b) Show that if we think of C as a vector space over C, then the list $1 + i , 1 - i$ is linearly dependent.

Suppose $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is linearly independent in V. Prove that the list

$$
v _ { 1 } - v _ { 2 } , v _ { 2 } - v _ { 3 } , v _ { 3 } - v _ { 4 } , v _ { 4 }
$$

is also linearly independent.

9 Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , \ldots , v _ { m }$ is a linearly independent list of vectors in V, then

$$
5 v _ { 1 } - 4 v _ { 2 } , v _ { 2 } , v _ { 3 } , \ldots , v _ { m }
$$

is linearly independent.

6

7

8

---

## 第 52 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , \ldots , v _ { m }$ is a linearly independent list of vectors in V and $\lambda \in \mathbf { F }$ with $\lambda \neq 0$ , then $\lambda v _ { 1 } , \lambda v _ { 2 } , \ldots , \lambda v _ { m }$ is linearly independent.

11 Prove or give a counterexample: If $v _ { 1 } , \ldots , v _ { m }$ and $w _ { 1 } , \ldots , w _ { m }$ are linearly independent lists of vectors in V, then the list $v _ { 1 } + w _ { 1 } , \ldots , v _ { m } + w _ { m }$ is linearly independent.

12 Suppose $v _ { 1 } , \dots , v _ { m }$ is linearly independent in V and $w \in V .$ Prove that if $v _ { 1 } + w , \ldots , v _ { m } +$ w is linearly dependent, then $w \in \operatorname { s p a n } ( v _ { 1 } , \dots , v _ { m } )$

13 Suppose $v _ { 1 } , \dots , v _ { m }$ is linearly independent in V and $w \in V .$ Show that

$v _ { 1 } , \ldots , v _ { m } ,$ w is linearly independent $\iff w \not \in \operatorname { s p a n } ( v _ { 1 } , \ldots , v _ { m } )$

14 Suppose $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V. For $k \in \{ 1 , \ldots , m \}$ , let

$$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

Show that the list $v _ { 1 } , \dots , v _ { m }$ is linearly independent if and only if the list $w _ { 1 } , \ldots , w _ { m }$ is linearly independent.

15 Explain why there does not exist a list of six polynomials that is linearly independent in $\mathcal { P } _ { 4 } ( \mathbf { F } )$

16 Explain why no list of four polynomials spans $\mathcal { P } _ { 4 } ( \mathbf { F } )$

17 Prove that V is infinite-dimensional if and only if there is a sequence $v _ { 1 } , v _ { 2 } , \ldots$ of vectors in V such that $v _ { 1 } , \dots , v _ { m }$ is linearly independent for every positive integer m.

18 Prove that $\mathbf { F } ^ { \infty }$ is infinite-dimensional.

19 Prove that the real vector space of all continuous real-valued functions on the interval [0, 1] is infinite-dimensional.

20 Suppose $p _ { 0 } , p _ { 1 } , \ldots , p _ { m }$ are polynomials in $\mathcal { P } _ { m } ( \mathbf { F } )$ such that $p _ { k } ( 2 ) = 0$ for each $k \in \{ 0 , \ldots , m \}$ . Prove that $p _ { 0 } , p _ { 1 } , \ldots , p _ { m }$ is not linearly independent in $\mathcal { P } _ { m } ( \mathbf { F } )$

38 10 11 12 13 14 15 16 17 18 19 20

---

## 第 53 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 7 , 5 ) , ( - 4 , 9 ) \quad \mathrm { a n d } \quad ( 1 , 2 ) , ( 3 , 5 )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\{ ( x , y , z ) \in \mathbf { F } ^ { 3 } : x + y + z = 0 \} .
$$

2B Bases

In the previous section, we discussed linearly independent lists and we also discussed spanning lists. Now we bring these concepts together by considering lists that have both properties.

2.26 definition: basis

A basis of V is a list of vectors in V that is linearly independent and spans V.

2.27 example: bases

(a) The list $( 1 , 0 , \ldots , 0 ) , ( 0 , 1 , 0 , \ldots , 0 ) , \ldots , ( 0 , \ldots , 0 , 1 )$ is a basis of $\mathbf { F } ^ { n } ,$ called the standard basis of $\mathbf { F } ^ { n } .$

(b) The list (1, 2), (3, 5) is a basis of $\mathbf { F } ^ { 2 } .$ Note that this list has length two, which is the same as the length of the standard basis of $\mathbf { F } ^ { 2 } .$ In the next section, we will see that this is not a coincidence.

(c) The list (1, 2, -4), (7, –5, 6) is linearly independent in $\mathbf { F } ^ { 3 }$ but is not a basis of $\mathbf { F } ^ { 3 }$ because it does not span $\mathbf { F } ^ { 3 } .$

(d) The list (1, 2), (3, 5), (4, 13) spans $\mathbf { F } ^ { 2 }$ but is not a basis of $\mathbf { F } ^ { 2 }$ because it is not linearly independent.

(e) The list (1, 1, 0), (0, 0, 1) is a basis of $\left\{ ( x , x , y ) \in \mathbf { F } ^ { 3 } : x , y \in \mathbf { F } \right\}$

(f) The list $( 1 , - 1 , 0 ) , ( 1 , 0 , - 1 )$ is a basis of

$$
\{ ( x , y , z ) \in \mathbf { F } ^ { 3 } : x + y + z = 0 \} .
$$

(g) The list 1, $z , \ldots , z ^ { m }$ is a basis of $\mathcal { P } _ { m } ( \mathbf { F } )$ , called the standard basis of $\mathcal { P } _ { m } ( \mathbf { F } )$

In addition to the standard basis, $\mathbf { F } ^ { n }$ has many other bases. For example,

$$
( 7 , 5 ) , ( - 4 , 9 ) \quad \mathrm { a n d } \quad ( 1 , 2 ) , ( 3 , 5 )
$$

are both bases of $\mathbf { F } ^ { 2 } .$

The next result helps explain why bases are useful. Recall that “uniquely" means “in only one way".

---

## 第 54 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = ( a _ { 1 } - c _ { 1 } ) v _ { 1 } + \cdots + ( a _ { n } - c _ { n } ) v _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 = a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } .
$$

Proof First suppose that $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. Let $v \in V .$ Because $v _ { 1 } , \ldots , v _ { n }$ spans V, there exist $a _ { 1 } , \ldots , a _ { n } \in \mathbf { F }$ such that 2.29 holds. To show that the repre-

This proof is essentially a repetition of the ideas that led us to the definition of linear independence.

sentation in 2.29 is unique, suppose $c _ { 1 } , \ldots , c _ { n }$ are scalars such that we also have

$$
v = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } .
$$

Subtracting the last equation from 2.29, we get

$$
0 = ( a _ { 1 } - c _ { 1 } ) v _ { 1 } + \cdots + ( a _ { n } - c _ { n } ) v _ { n } .
$$

This implies that each $a _ { k } - c _ { k }$ equals 0 (because $v _ { 1 } , \ldots , v _ { n }$ is linearly independent) Hence $a _ { 1 } = c _ { 1 } , \ldots , a _ { n } = c _ { n }$ . We have the desired uniqueness, completing the proof in one direction.

For the other direction, suppose every $v \in V$ can be written uniquely in the form given by 2.29.

We have the desired uniqueness, completing the proof in one direction.

For the other direction, suppose every $v \in V$ can be written uniquely in the form given by 2.29. This implies that the list $v _ { 1 } , \ldots , v _ { n }$ spans V. To show that $v _ { 1 } , \ldots , v _ { n }$ is linearly independent, suppose $a _ { 1 } , \ldots , a _ { n } \in \mathbf { F }$ are such that

$$
0 = a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n } .
$$

The uniqueness of the representation 2.29 (taking $ { \boldsymbol { v } } \ = \ 0 )$ now implies that $a _ { 1 } = \cdots = a _ { n } = 0$ . Thus $v _ { 1 } , \ldots , v _ { n }$ is linearly independent and hence is a basis of V. ■

A spanning list in a vector space may not be a basis because it is not linearly independent. Our next result says that given any spanning list, some (possibly none) of the vectors in it can be discarded so that the remaining list is linearly independent and still spans the vector space.

As an example in the vector space $\mathbf { F } ^ { 2 } ,$ if the procedure in the proof below is applied to the list (1, 2), (3, 6), (4, 7), (5, 9), then the second and fourth vectors will be removed.

This leaves (1, 2), (4, 7), which is a basis of $\mathbf { F } ^ { 2 } .$

---

## 第 55 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: We now come to an important corollary of the previous result. Proof By definition, a finite-dimensional vector space has a spanning list. The previous result tells us that each spanning list can be reduced to a basis. ■
Structured table: <table><tr><td>2.31 basis of inite-dimensional vector space</td>
</tr>
<tr><td>Every finite-dimensional vector space has a basis.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 2 , 3 , 4 ) , ( 9 , 6 , 8 ) , ( 0 , 1 , 0 ) ,
$$

[图像描述] part01_1ecc318d59ccd3830c2a38bdcbd6bc127b243e1e5891b063cac95db5146d3bc3.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 2.31 basis of finite-dimensional vector space，正文一句话：每个有限维向量空间都有基。

Stop the process after step n, getting a list B. This list B spans V because our original list spanned V and we have discarded only vectors that were already in the span of the previous vectors. The process ensures that no vector in B is in the span of the previous ones. Thus B is linearly independent, by the linear dependence lemma (2.19). Hence B is a basis of V. ■

We now come to an important corollary of the previous result.

<table><tr><td>2.31 basis of inite-dimensional vector space</td>
</tr>
<tr><td>Every finite-dimensional vector space has a basis.</td>
</tr>
</table>

Proof By definition, a finite-dimensional vector space has a spanning list. The previous result tells us that each spanning list can be reduced to a basis. ■

Our next result is in some sense a dual of 2.30, which said that every spanning list can be reduced to a basis. Now we show that given any linearly independent list, we can adjoin some additional vectors (this includes the possibility of adjoining no additional vectors) so that the extended list is still linearly independent but also spans the space.

Proof Suppose $u _ { 1 } , \ldots , u _ { m }$ is linearly independent in a finite-dimensional vector space V. Let $w _ { 1 } , \ldots , w _ { n }$ be a list of vectors in V that spans V. Thus the list

$$
u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }
$$

spans V. Applying the procedure of the proof of 2.30 to reduce this list to a basis of V produces a basis consisting of the vectors $u _ { 1 } , \ldots , u _ { m }$ and some of the $w \mathbf { \bar { s } }$ (none of the u’s get deleted in this procedure because $u _ { 1 } , \ldots , u _ { m }$ is linearly independent). ■

As an example in $\mathbf { F } ^ { 3 } ,$ suppose we start with the linearly independent list (2, 3, 4), (9, 6, 8).

■

As an example in $\mathbf { F } ^ { 3 } ,$ suppose we start with the linearly independent list (2, 3, 4), (9, 6, 8). If we take $w _ { 1 } , w _ { 2 } , w _ { 3 }$ to be the standard basis of $\mathbf { F } ^ { 3 } ,$ then applying the procedure in the proof above produces the list

$$
( 2 , 3 , 4 ) , ( 9 , 6 , 8 ) , ( 0 , 1 , 0 ) ,
$$

which is a basis of $\mathbf { F } ^ { 3 } .$

As an application of the result above, we now show that every subspace of a finite-dimensional vector space can be paired with another subspace to form a direct sum of the whole space.

Using the same ideas but more advanced tools, the next result can be proved without the hypothesis that V is inite-dimensional.

---

## 第 56 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) \in \mathbf { R } ^ { 5 } : x _ { 1 } = 3 x _ { 2 } \mathrm { a n d } x _ { 3 } = 7 x _ { 4 } \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } = b _ { 1 } w _ { 1 } + \cdots + b _ { n } w _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler Proof Because V is finite-dimensional, so is U (see 2.25). Thus there is a basis $u _ { 1 } , \ldots , u _ { m }$ of U (by 2.31). Of course $u _ { 1 } , \ldots , u _ { m }$ is a linearly independent list of vectors in V. Hence this list can be extended to a basis $u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }$ of V (by 2.32). Let $W = \operatorname { s p a n } ( w _ { 1 } , \ldots , w _ { n } )$
Structured table: <table><tr><td>2.33 every subspace of V is part of a direct sum equal to V</td>
</tr>
<tr><td>Suppose V is finite-dimensional and U is a subspace of V. Then there is a subspace W of V such that  $V = U \oplus W .$ </td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = U + W \quad { \mathrm { a n d } } \quad U \cap W = \{ 0 \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } = \cdots = a _ { m } = b _ { 1 } = \cdots = b _ { n } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = \underbrace { a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } } _ { u } + \underbrace { b _ { 1 } w _ { 1 } + \cdots + b _ { n } w _ { n } } _ { w } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } - b _ { 1 } w _ { 1 } - \cdots - b _ { n } w _ { n } = 0 .
$$

[图像描述] part01_4b6cae8e41039c57eae349e2b1ae725becde04037e6b8fab6555a6b3937f32e1.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 2.33 every subspace of V is part of a direct sum equal to V，正文为：设 V 有限维、U 是 V 的子空间，则存在子空间 W 使 V = U ⊕ W。

<table><tr><td>2.33 every subspace of V is part of a direct sum equal to V</td>
</tr>
<tr><td>Suppose V is finite-dimensional and U is a subspace of V. Then there is a subspace W of V such that  $V = U \oplus W .$ </td>
</tr>
</table>

Proof Because V is finite-dimensional, so is U (see 2.25). Thus there is a basis $u _ { 1 } , \ldots , u _ { m }$ of U (by 2.31). Of course $u _ { 1 } , \ldots , u _ { m }$ is a linearly independent list of vectors in V. Hence this list can be extended to a basis $u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }$ of V (by 2.32). Let $W = \operatorname { s p a n } ( w _ { 1 } , \ldots , w _ { n } )$

To prove that $V = U \oplus W ,$ by 1.46 we only need to show that

$$
V = U + W \quad { \mathrm { a n d } } \quad U \cap W = \{ 0 \} .

$$

To prove the first equation above, suppose $v \in V .$ Then, because the list $u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }$ spans V, there exist $a _ { 1 } , \ldots , a _ { m } , b _ { 1 } , \ldots , b _ { n } \in \mathbf { F }$ such that

$$
v = \underbrace { a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } } _ { u } + \underbrace { b _ { 1 } w _ { 1 } + \cdots + b _ { n } w _ { n } } _ { w } .
$$

We have $\boldsymbol { v } = \boldsymbol { u } + \boldsymbol { w }$ , where $u \in U$ and $w \in W$ are defined as above. Thus $v \in U + W$ , completing the proof that $V = U + W ,$

To show that $U \cap W = \{ 0 \}$ , suppose $v \in U \cap W$ Then there exist scalars $a _ { 1 } , \ldots , a _ { m } , b _ { 1 } , \ldots , b _ { n } \in \mathbf { F }$ such that

$$
v = a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } = b _ { 1 } w _ { 1 } + \cdots + b _ { n } w _ { n } .

$$

Thus

$$
a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } - b _ { 1 } w _ { 1 } - \cdots - b _ { n } w _ { n } = 0 .
$$

Because $u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }$ is linearly independent, this implies that

$$
a _ { 1 } = \cdots = a _ { m } = b _ { 1 } = \cdots = b _ { n } = 0 .
$$

Thus $v = 0$ , completing the proof that $U \cap W = \{ 0 \}$

Exercises 2B

1 Find all vector spaces that have exactly one basis.

2 Verify all assertions in Example 2.27.

3 (a) Let U be the subspace of $\mathbf { R } ^ { 5 }$ defined by

$$
U = \{ ( x _ { 1 } , x _ { 2 } , x _ { 3 } , x _ { 4 } , x _ { 5 } ) \in \mathbf { R } ^ { 5 } : x _ { 1 } = 3 x _ { 2 } \mathrm { a n d } x _ { 3 } = 7 x _ { 4 } \} .
$$

Find a basis of U.

$$

Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathbf { R } ^ { 5 } .$

(c) Find a subspace W of $\mathbf { R } ^ { 5 }$ such that $\mathbf { R } ^ { 5 } = U \oplus W .$

---

## 第 57 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \{ ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } ) \in { \bf C } ^ { 5 } : 6 z _ { 1 } = z _ { 2 } \mathrm { ~ a n d ~ } z _ { 3 } + 2 z _ { 4 } + 3 z _ { 5 } = 0 \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } + v _ { 2 } , v _ { 2 } + v _ { 3 } , v _ { 3 } + v _ { 4 } , v _ { 4 }
$$

4 (a) Let U be the subspace of ${ \bf C } ^ { 5 }$ defined by

$$
U = \{ ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } , z _ { 5 } ) \in { \bf C } ^ { 5 } : 6 z _ { 1 } = z _ { 2 } \mathrm { ~ a n d ~ } z _ { 3 } + 2 z _ { 4 } + 3 z _ { 5 } = 0 \} .
$$

Find a basis of U.

(b) Extend the basis in (a) to a basis of $C ^ { 5 } .$

(c) Find a subspace W of ${ \bf C } ^ { 5 }$ such that $\mathbf { C } ^ { 5 } = U \oplus W .$

Suppose V is finite-dimensional and U, W are subspaces of V such that $V = U + W .$ Prove that there exists a basis of V consisting of vectors in U∪W.

Prove or give a counterexample: If $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ is a list in $\mathcal { P } _ { 3 } ( \mathbf { F } )$ such that none of the polynomials $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ has degree 2, then $p _ { 0 } , p _ { 1 } , p _ { 2 } ,

p _ { 1 } , p _ { 2 } , p _ { 3 }$ has degree 2, then $p _ { 0 } , p _ { 1 } , p _ { 2 } , p _ { 3 }$ is not a basis of $\mathcal { P } _ { 3 } ( \mathbf { F } )$

7 Suppose $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is a basis of V. Prove that

$$
v _ { 1 } + v _ { 2 } , v _ { 2 } + v _ { 3 } , v _ { 3 } + v _ { 4 } , v _ { 4 }
$$

is also a basis of V.

Prove or give a counterexample: If $v _ { 1 } , v _ { 2 } , v _ { 3 } , v _ { 4 }$ is a basis of V and U is a subspace of V such that $v _ { 1 } , v _ { 2 } \in U$ and $v _ { 3 } \not \in U$ and $v _ { 4 } \not \in U$ , then $v _ { 1 } , v _ { 2 }$ is a basis of U.

Suppose $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V. For $k \in \{ 1 , \ldots , m \}$ , let

$$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .

For $k \in \{ 1 , \ldots , m \}$ , let

$$
w _ { k } = v _ { 1 } + \cdots + v _ { k } .
$$

Show that $v _ { 1 } , \dots , v _ { m }$ is a basis of V if and only if $w _ { 1 } , \ldots , w _ { m }$ is a basis of V.

Suppose U and W are subspaces of V such that V = U ⊕ W. Suppose also that $u _ { 1 } , \ldots , u _ { m }$ is a basis of U and $w _ { 1 } , \ldots , w _ { n }$ is a basis of W. Prove that

$$
u _ { 1 } , \ldots , u _ { m } , w _ { 1 } , \ldots , w _ { n }
$$

is a basis of V.

11 Suppose V is a real vector space. Show that if $v _ { 1 } , \ldots , v _ { n }$ is a basis of V (as a real vector space), then $v _ { 1 } , \ldots , v _ { n }$ is also a basis of the complexification $V _ { \mathbf { C } }$ (as a complex vector space).

See Exercise 8 in Section 1B for the definition of the complexification $V _ { \mathbf { C } }$

5

6

8

9

10

---

## 第 58 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
( 1 , 0 , \ldots , 0 ) , ( 0 , 1 , 0 , \ldots , 0 ) , \ldots , ( 0 , \ldots , 0 , 1 )
$$

2C Dimension

Although we have been discussing finite-dimensional vector spaces, we have not yet defined the dimension of such an object. How should dimension be defined? A reasonable definition should force the dimension of $\mathbf { F } ^ { n }$ to equal n. Notice that the standard basis

$$
( 1 , 0 , \ldots , 0 ) , ( 0 , 1 , 0 , \ldots , 0 ) , \ldots , ( 0 , \ldots , 0 , 1 )
$$

of $\mathbf { F } ^ { n }$ has length n. Thus we are tempted to define the dimension as the length of a basis. However, a finite-dimensional vector space in general has many different bases, and our attempted definition makes sense only if all bases in a given vector space have the same length. Fortunately that turns out to be the case, as we now show.

Proof Suppose V is finite-dimensional. Let $B _ { 1 }$ and $B _ { 2 }$ be two bases of V. Then $B _ { 1 }$ is linearly independent in V and $B _ { 2 }$ spans $V ,$ so the length of $B _ { 1 }$ is at most the length of $B _ { 2 }$ (by 2.22). Interchanging the roles of $B _ { 1 }$ and $B _ { 2 }$ , we also see that the length of $B _ { 2 }$ is at most the length of $B _ { 1 }$ . Thus the length of $B _ { 1 }$ equals the length of $B _ { 2 }$ , as desired. ■

Now that we know that any two bases of a finite-dimensional vector space have the same length, we can formally define the dimension of such spaces.

2.36 example: dimensions

• dim $\mathbf { F } ^ { n } = n$ because the standard basis of $\mathbf { F } ^ { n }$ has length n.

• dim $\mathcal { P } _ { m } ( \mathbf { F } ) = m + 1$ because the standard basis $1 , z , \ldots , z ^ { m }$ of $\mathcal { P } _ { m } ( \mathbf { F } )$ has length $m + 1$

• If $U = \left\{ ( x , x , y ) \in \mathbf { F } ^ { 3 } \colon x , y \in \mathbf { F } \right\}$ , then dim U = 2 because (1, 1, 0), (0, 0, 1) is a basis of U.

• If $U = \left\{ ( x , y , z ) \in \mathbf { F } ^ { 3 } \colon x + y + z = 0 \right\}$ , then dim U = 2 because the list (1, −1, 0), (1, 0, −1) is a basis of U.

---

## 第 59 页

Every subspace of a finite-dimensional vector space is finite-dimensional (by 2.25) and so has a dimension. The next result gives the expected inequality about the dimension of a subspace.



Proof Suppose V is finite-dimensional and U is a subspace of V. Think of a basis of U as a linearly independent list in V, and think of a basis of V as a spanning list in V. Now use 2.22 to conclude that dim $U \leq \dim V .$ ■

To check that a list of vectors in V is a basis of V, we must, according to the definition, show that the list in question satisfies two properties: it must be linearly independent and it must span V. The next two results show that if the list in question has the right length, then we only need to check that it satisfies one of the two required properties. First we prove that every linearly independent list of the right length is a basis.





The next result is a useful consequence of the previous result.

---

## 第 60 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
3 \leq \dim U \leq \dim { \mathcal { P } } _ { 3 } ( \mathbf { R } ) = 4 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
U = \big \{ p \in \mathcal { P } _ { 3 } ( \mathbf { R } ) : p ^ { \prime } ( 5 ) = 0 \big \} .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a + b ( x - 5 ) ^ { 2 } + c ( x - 5 ) ^ { 3 } = 0
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathbf { F } ^ { 2 }
$$

$$
\mathbf { F } ^ { 2 }
$$

Consider the list (5, 7), (4, 3) of vectors in $\mathbf { F } ^ { 2 } .$ This list of length two is linearly independent in $\mathbf { F } ^ { 2 }$ (because neither vector is a scalar multiple of the other). Note that ${ \bf { \bar { F } } } ^ { 2 }$ has dimension two. Thus 2.38 implies that the linearly independent list (5, 7), (4, 3) of length two is a basis of $\mathbf { F } ^ { 2 }$ (we do not need to bother checking that it spans $\mathbf { F } ^ { 2 } )$

| 2.41 example: a basis of a subspace of $\mathcal { P } _ { 3 } ( \mathbf { R } )$

Let U be the subspace of $\mathcal { P } _ { 3 } ( \mathbf { R } )$ defined by

$$
U = \big \{ p \in \mathcal { P } _ { 3 } ( \mathbf { R } ) : p ^ { \prime } ( 5 ) = 0 \big \} .

$$

To find a basis of U, first note that each of the polynomials 1, $( x - 5 ) ^ { 2 } ,$ and $( x - 5 ) ^ { 3 }$ is in U.

Suppose a, $b , c \in \mathbf { R }$ and

$$
a + b ( x - 5 ) ^ { 2 } + c ( x - 5 ) ^ { 3 } = 0
$$

for every $x \in \mathbf { R }$ . Without explicitly expanding the left side of the equation above, we can see that the left side has a $c x ^ { 3 }$ term. Because the right side has no $x ^ { 3 }$ term, this implies that $c = 0$ Because $c = 0$ , we see that the left side has a $b x ^ { 2 }$ term, which implies that $b = 0$ . Because $b = c = 0$ , we can also conclude that $a = 0$ . Thus the equation above implies that $a = b = c = 0$ . Hence the list $1 , ( x - 5 ) ^ { 2 } , ( x - 5 ) ^ { 3 }$ is linearly independent in U. Thus $3 \leq$ dim U. Hence

$$
3 \leq \dim U \leq \dim { \mathcal { P } } _ { 3 } ( \mathbf { R } ) = 4 ,
$$

where we have used 2.37.

The polynomial x is not in U because its derivative is the constant function 1.

The polynomial x is not in U because its derivative is the constant function 1. Thus $U \neq \mathcal { P } _ { 3 } ( \mathbf { R } )$ . Hence dim $U \neq 4 ( \mathbf { b y } 2 . 3 9 )$ . The inequality above now implies that dim $U = 3$ . Thus the linearly independent list 1, $( x - 5 ) ^ { 2 } , ( x - 5 ) ^ { 3 }$ in U has length dim U and hence is a basis of U (by 2.38).

Now we prove that a spanning list of the right length is a basis.

Proof Suppose dim $V = n$ and $v _ { 1 } , \ldots , v _ { n }$ spans V. The list $v _ { 1 } , \ldots , v _ { n }$ can be reduced to a basis of V (by 2.30). However, every basis of V has length n, so in this case the reduction is the trivial one, meaning that no elements are deleted from $v _ { 1 } , \ldots , v _ { n }$ . Thus $v _ { 1 } , \ldots , v _ { n }$ is a basis of V, as desired.

---

## 第 61 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } + b _ { 1 } u _ { 1 } + \cdots + b _ { j } u _ { j } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { l } { \dim ( V _ { 1 } + V _ { 2 } ) = m + j + k } \\
 { \qquad = ( m + j ) + ( m + k ) - m } \\
 { \qquad = \dim V _ { 1 } + \dim V _ { 2 } - \dim ( V _ { 1 } \cap V _ { 2 } ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } + b _ { 1 } u _ { 1 } + \cdots + b _ { j } u _ { j } + c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = 0 ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = - a _ { 1 } v _ { 1 } - \cdots - a _ { m } v _ { m } - b _ { 1 } u _ { 1 } - \cdots - b _ { j } u _ { j } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = d _ { 1 } v _ { 1 } + \cdots + d _ { m } v _ { m }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v _ { 1 } , \ldots , v _ { m } , u _ { 1 } , \ldots , u _ { j } , w _ { 1 } , \ldots , w _ { k }
$$

The next result gives a formula for the dimension of the sum of two subspaces of a finite-dimensional vector space. This formula is analogous to a familiar counting formula: the number of elements in the union of two finite sets equals the number of elements in the first set, plus the number of elements in the second set, minus the number of elements in the intersection of the two sets.



Proof Let $v _ { 1 } , \dots , v _ { m }$ be a basis of $V _ { 1 } \cap V _ { 2 }$ ; thus dim $( V _ { 1 } \cap V _ { 2 } ) = m$ .Because $v _ { 1 } , \dots , v _ { m }$ is a basis of $V _ { 1 } \cap V _ { 2 }$ , it is linearly independent in $V _ { 1 }$ . Hence this list can be extended to a basis $v _ { 1 } , \ldots , v _ { m } , u _ { 1 } , \ldots , u _ { j }$ of $V _ { 1 }$ (by 2.32).

Thus dim $V _ { 1 } = m + j$ Also extend $v _ { 1 } , \dots , v _ { m }$ to a basis $v _ { 1 } , \ldots , v _ { m } , w _ { 1 } , \ldots , w _ { k }$ of $V _ { 2 }$ ; thus dim $V _ { 2 } = m + k$ We will show that

2.44

$$
v _ { 1 } , \ldots , v _ { m } , u _ { 1 } , \ldots , u _ { j } , w _ { 1 } , \ldots , w _ { k }
$$

is a basis of $V _ { 1 } + V _ { 2 }$ . This will complete the proof, because then we will have

$$
\begin{array} { l } { \dim ( V _ { 1 } + V _ { 2 } ) = m + j + k } \\
 { \qquad = ( m + j ) + ( m + k ) - m } \\
 { \qquad = \dim V _ { 1 } + \dim V _ { 2 } - \dim ( V _ { 1 } \cap V _ { 2 } ) . } \end{array}
$$

The list 2.44 is contained in $V _ { 1 } \cup V _ { 2 }$ and thus is contained in $V _ { 1 } + V _ { 2 }$ . The span of this list contains $V _ { 1 }$ and contains $V _ { 2 }$ and hence is equal to $V _ { 1 } + V _ { 2 }$ .

The span of this list contains $V _ { 1 }$ and contains $V _ { 2 }$ and hence is equal to $V _ { 1 } + V _ { 2 }$ . Thus to show that 2.44 is a basis of $V _ { 1 } + V _ { 2 }$ we only need to show that it is linearly independent.

To prove that 2.44 is linearly independent, suppose

$$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } + b _ { 1 } u _ { 1 } + \cdots + b _ { j } u _ { j } + c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = 0 ,
$$

where all the $a ^ { \prime } \mathbf { s } , b ^ { \prime } \mathbf { s } .$ , and $c \mathbf { \hat { s } }$ are scalars. We need to prove that all the $a ^ { \prime } \mathbf { s } , b ^ { \prime } \mathbf { s } .$ and $c \mathbf { \ ' } _ { \mathbf { S } }$ equal 0.

The equation above can be rewritten as

2.45

$$
c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = - a _ { 1 } v _ { 1 } - \cdots - a _ { m } v _ { m } - b _ { 1 } u _ { 1 } - \cdots - b _ { j } u _ { j } ,
$$

which shows that $c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } \in V _ { 1 }$ . All the $w \mathbf { \bar { s } }$ are in $V _ { 2 } { \mathrm { . } }$ , so this implies that $c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } \in V _ { 1 } \cap V _ { 2 }$ . Because $v _ { 1 } , \dots , v _ { m }$ is a basis of $V _ { 1 } \cap V _ { 2 }$ , we have

$$
c _ { 1 } w _ { 1 } + \cdots + c _ { k } w _ { k } = d _ { 1 } v _ { 1 } + \cdots + d _ { m } v _ { m }
$$

for some scalars $d _ { 1 } , \ldots , d _ { m }$ .

But $v _ { 1 } , \ldots , v _ { m } , w _ { 1 } , \ldots , w _ { k }$ is linearly independent, so the last equation implies that all the $c \mathbf { \ ' } _ { \mathbf { S } }$ (and $d \mathrm {  ~ s ) }$ equal 0. Thus 2.45 becomes the equation

$$
a _ { 1 } v _ { 1 } + \cdots + a _ { m } v _ { m } + b _ { 1 } u _ { 1 } + \cdots + b _ { j } u _ { j } = 0 .
$$

Because the list $v _ { 1 } , \ldots , v _ { m } , u _ { 1 } , \ldots , u _ { i }$ is linearly independent, this equation implies that all the $\boldsymbol { a ^ { \prime } \mathrm { s } }$ and $b \mathbf { \bar { s } }$ are 0, completing the proof. ■

---

## 第 62 页

[Source visual] LADR4e.pdf: Source figure
Context: For S a finite set, let #S denote the number of elements of S. The table below compares finite sets with finite-dimensional vector spaces, showing the analogy between #S (for sets) and dim V (for vector spaces), as well as the analogy between unions of subsets (in the context of sets) and sums of subspaces (in the context of vector spaces). The last row above focuses on the analogy between disjoint unions (for sets) and direct sums (for vector spaces). The proof of the result in the last box abo
Structured table: <table><tr><td rowspan=1 colspan=1>sets</td>
<td rowspan=1 colspan=1>vector spaces</td>
</tr>
<tr><td rowspan=1 colspan=1>S is a finite set</td>
<td rowspan=1 colspan=1>V is a finite-dimensional vector space</td>
</tr>
<tr><td rowspan=1 colspan=1>#S</td>
<td rowspan=1 colspan=1>dim V</td>
</tr>
<tr><td rowspan=1 colspan=1>for subsets $S _ { 1 } , S _ { 2 }$ of S, the union $S _ { 1 } \cup S _ { 2 }$ is the smallest subset of S containing $S _ { 1 }$ and $S _ { 2 }$ </td>
<td rowspan=1 colspan=1>for subspaces $V _ { 1 } , V _ { 2 }$ of V, the sum $V

[图像描述] part01_79858eb0cd019957ef3e9208b7f8c5a6effe553ce0127d357b1e755ef042e627.jpg

两列对照表，用于类比「集合—向量空间」：左列 sets、右列 vector spaces，逐行对应有限集与有限维空间、#S 与 dim V、并集与子空间的和及其「最小包含」刻画，并把 #(S₁∪S₂)=#S₁+#S₂−#(S₁∩S₂) 对应到 dim(V₁+V₂)=dim V₁+dim V₂−dim(V₁∩V₂)，末行把不交并对应为直和。

V _ { 2 }$ of V, the sum $V _ { 1 } + V _ { 2 }$ is the smallest subspace of V containing $V _ { 1 }$ and $V _ { 2 }$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $\# ( S _ { 1 } \cup S _ { 2 } )$  $= \# S _ { 1 } + \# S _ { 2 } - \# ( S _ { 1 } \cap S _ { 2 } )$ </td>
<td rowspan=1 colspan=1> $\mathrm { d i m } ( V _ { 1 } + V _ { 2 } )$  $= \dim V _ { 1 } + \dim V _ { 2 } - \dim ( V _ { 1 } \cap V _ { 2 } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $\# ( S _ { 1 } \cup S _ { 2 } ) = \# S _ { 1 } + \# S _ { 2 }$  $\iff S _ { 1 } \cap S _ { 2 } = \emptyset$ </td>
<td rowspan=1 colspan=1> $\dim ( V _ { 1 } + V _ { 2 } ) = \dim V _ { 1 } + \dim V _ { 2 }$  $\iff V _ { 1 } \cap V _ { 2

( V _ { 1 } + V _ { 2 } ) = \dim V _ { 1 } + \dim V _ { 2 }$  $\iff V _ { 1 } \cap V _ { 2 } = \{ 0 \}$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $S _ { 1 } \cup \cdots \cup S _ { m }$ is a disjoint union ↔ $\# ( S _ { 1 } \cup \cdots \cup S _ { m } ) = \# S _ { 1 } + \cdots + \# S _ { m }$ </td>
<td rowspan=1 colspan=1> $V _ { 1 } + \cdots + V _ { m }$ is a direct sum   $\Longleftrightarrow$  $\dim ( V _ { 1 } + \cdots + V _ { m } )$  $= \dim V _ { 1 } + \cdots + \dim V _ { m }$ </td>
</tr>
</table>

For S a finite set, let #S denote the number of elements of S. The table below compares finite sets with finite-dimensional vector spaces, showing the analogy between #S (for sets) and dim V (for vector spaces), as well as the analogy between unions of subsets (in the context of sets) and sums of subspaces (in the context of vector spaces).

<table><tr><td rowspan=1 colspan=1>sets</td>
<td rowspan=1 colspan=1>vector spaces</td>
</tr>
<tr><td rowspan=1 colspan=1>S is a finite set</td>
<td rowspan=1 colspan=1>V is a finite-dimensional vector space</td>
</tr>
<tr><td rowspan=1 colspan=1>#S</td>
<td rowspan=1 colspan=1>dim V</td>
</tr>
<tr><td rowspan=1 colspan=1>for subsets $S _ { 1 } , S _ { 2 }$ of S, the union $S _ { 1 } \cup S _ { 2 }$ is the smallest subset of S containing $S _ { 1 }$ and $S _ { 2 }$ </td>
<td rowspan=1 colspan=1>for subspaces $V _ { 1 } , V _ { 2 }$ of V, the sum $V _ { 1 } + V _ { 2 }$ is the smallest subspace of V containing $V _ { 1 }$ and $V _ { 2 }$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $\# ( S _ { 1 } \cup S _ { 2 } )$  $= \# S _ { 1 } + \# S _ { 2 } - \# ( S _ { 1 } \cap S _ { 2

1 } \cup S _ { 2 } )$  $= \# S _ { 1 } + \# S _ { 2 } - \# ( S _ { 1 } \cap S _ { 2 } )$ </td>
<td rowspan=1 colspan=1> $\mathrm { d i m } ( V _ { 1 } + V _ { 2 } )$  $= \dim V _ { 1 } + \dim V _ { 2 } - \dim ( V _ { 1 } \cap V _ { 2 } )$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $\# ( S _ { 1 } \cup S _ { 2 } ) = \# S _ { 1 } + \# S _ { 2 }$  $\iff S _ { 1 } \cap S _ { 2 } = \emptyset$ </td>
<td rowspan=1 colspan=1> $\dim ( V _ { 1 } + V _ { 2 } ) = \dim V _ { 1 } + \dim V _ { 2 }$  $\iff V _ { 1 } \cap V _ { 2 } = \{ 0 \}$ </td>
</tr>
<tr><td rowspan=1 colspan=1> $S _ { 1 } \cup \cdots \cup S _ { m }$ is a disjoint union ↔ $\# ( S _ { 1 } \cup \cdots \cup S _ { m } ) = \# S _ { 1 } + \cdots + \# S _ { m }$ </td>
<td rowspan=1 colspan=1> $V _ { 1 } + \cdots + V _ { m }$ is a direct sum

} + \cdots + \# S _ { m }$ </td>
<td rowspan=1 colspan=1> $V _ { 1 } + \cdots + V _ { m }$ is a direct sum   $\Longleftrightarrow$  $\dim ( V _ { 1 } + \cdots + V _ { m } )$  $= \dim V _ { 1 } + \cdots + \dim V _ { m }$ </td>
</tr>
</table>

The last row above focuses on the analogy between disjoint unions (for sets) and direct sums (for vector spaces). The proof of the result in the last box above will be given in 3.94.

You should be able to find results about sets that correspond, via analogy, to the results about vector spaces in Exercises 12 through 18.

Exercises 2C

1 Show that the subspaces of $\mathbf { R } ^ { 2 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 2 }$ containing the origin, and $\mathbf { R } ^ { 2 } .$

2 Show that the subspaces of $\mathbf { R } ^ { 3 }$ are precisely {0}, all lines in $\mathbf { R } ^ { 3 }$ containing the origin, all planes in $\mathbf { R } ^ { 3 }$ containing the origin, and $\mathbf { R } ^ { 3 } .$

3 (a) Let $U = \{ p \in \mathcal { P } _ { 4 } ( \mathbf { F } ) : p ( 6 ) = 0 \}$ . Find a basis of U.

Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$

(c) Find a subspace W of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$

4 (a) Let $U = \left\{ p \in \mathcal { P } _ { 4 } ( \mathbf { R } ) : p ^ { \prime \prime } ( 6 ) = 0 \right\}$ . Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { R } )$

(c) Find a subspace W of $\mathcal { P } _ { 4 } ( \mathbf { R } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { R } ) = U \oplus W$

5 (a) Let $U = \left\{ p \in \mathcal { P } _ { 4 } ( \mathbf { F } ) : p ( 2 ) = p ( 5 ) \right\}$ . Find a basis of U.

Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$

(c) Find a subspace W of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$

---

## 第 63 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
p _ { k } ( x ) = x ^ { k } ( 1 - x ) ^ { m - k } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\mathrm { d i m } \operatorname { s p a n } ( v _ { 1 } + w , \ldots , v _ { m } + w ) \geq m - 1 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\dim ( V _ { 1 } + \cdots + V _ { m } ) \leq \dim V _ { 1 } + \cdots + \dim V _ { m } .
$$

6 (a) Let $U = \left\{ p \in { \mathcal { P } } _ { 4 } ( \mathbf { F } ) : p ( 2 ) = p ( 5 ) = p ( 6 ) \right\}$ . Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { F } )$

(c) Find a subspace W of $\mathcal { P } _ { 4 } ( \mathbf { F } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { F } ) = U \oplus W .$

(a) Let $\begin{array} { r } { U = \left\{ p \in \mathcal { P } _ { 4 } ( \mathbf { R } ) : \int _ { - 1 } ^ { 1 } p = 0 \right\} } \end{array}$ . Find a basis of U.

Find a basis of U.

(b) Extend the basis in (a) to a basis of $\mathcal { P } _ { 4 } ( \mathbf { R } )$

(c) Find a subspace W of $\mathcal { P } _ { 4 } ( \mathbf { R } )$ such that ${ \mathcal { P } } _ { 4 } ( \mathbf { R } ) = U \oplus W .$

8 Suppose $v _ { 1 } , \dots , v _ { m }$ is linearly independent in V and $w \in V .$ Prove that

$$
\mathrm { d i m } \operatorname { s p a n } ( v _ { 1 } + w , \ldots , v _ { m } + w ) \geq m - 1 .
$$

9 Suppose m is a positive integer and $p _ { 0 } , p _ { 1 } , \dots , p _ { m } \in \mathcal { P } ( \mathbf { F } )$ are such that each $p _ { k }$ has degree k. Prove that $p _ { 0 } , p _ { 1 } , \ldots , p _ { m }$ is a basis of $\mathcal { P } _ { m } ( \mathbf { F } )$

10 Suppose m is a positive integer. For $0 \leq k \leq m$ , let

$$
p _ { k } ( x ) = x ^ { k } ( 1 - x ) ^ { m - k } .

For $0 \leq k \leq m$ , let

$$
p _ { k } ( x ) = x ^ { k } ( 1 - x ) ^ { m - k } .
$$

Show that $p _ { 0 } , \ldots , p _ { m }$ is a basis of $\mathcal { P } _ { m } ( \mathbf { F } )$

The basis in this exercise leads to what are called Bernstein polynomials. You can do a web search to learn how Bernstein polynomials are used to approximate continuous functions on [0, 1].

11 Suppose U and W are both four-dimensional subspaces of $\mathbf { C } ^ { 6 } .$ Prove that there exist two vectors in $U \cap W$ such that neither of these vectors is a scalar multiple of the other.

12 Suppose that U and W are subspaces of $\mathbf { R } ^ { 8 }$ such that dim $U = 3$ , dim $W = 5$ and $U + W = \mathbf { R } ^ { 8 } .$ Prove that $\mathbf { R } ^ { 8 } = U \oplus W$

13 Suppose U and W are both five-dimensional subspaces of $\mathbf { R } ^ { 9 } .$ Prove that $U \cap W \neq \{ 0 \}$

14 Suppose V is a ten-dimensional vector space and $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of V with dim $V _ { 1 } = \dim V _ { 2 } = \dim V _ { 3 } = 7 .$ Prove that $V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } \neq \{ 0 \}$

15 Suppose V is finite-dimensional and $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of V with dim V1 + dim V2 + dim $V _ { 3 } > 2$ dim V. Prove that $V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } \neq \{ 0 \}$

16 Suppose V is finite-dimensional and U is a subspace of V with $U \neq V .$ Let $n = \dim V$ and m = dim U. Prove that there exist $n - m$ subspaces of $V ,$ each of dimension n – 1, whose intersection equals U.

17 Suppose that $V _ { 1 } , \ldots , V _ { m }$ are finite-dimensional subspaces of V. Prove that $V _ { 1 } + \cdots + V _ { m }$ is finite-dimensional and

$$
\dim ( V _ { 1 } + \cdots + V _ { m } ) \leq \dim V _ { 1 } + \cdots + \dim V _ { m } .
$$

The inequality above is an equality if and only if $V _ { 1 } + \cdots + V _ { m }$ is a direct sum, as will be shown in 3.94.

---

## 第 64 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \dim ( V _ { 1 } + V _ { 2 } + V _ { 3 } ) } \\
 & { \qquad = \dim V _ { 1 } + \dim V _ { 2 } + \dim V _ { 3 } } \\
 & { \qquad - \dim ( V _ { 1 } \cap V _ { 2 } ) - \dim ( V _ { 1 } \cap V _ { 3 } ) - \dim ( V _ { 2 } \cap V _ { 3 } ) } \\
 & { \qquad + \dim ( V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \dim ( V _ { 1 } + V _ { 2 } + V _ { 3 } ) } \\ & { \quad = \dim V _ { 1 } + \dim V _ { 2 } + \dim V _ { 3 } } \\ & { \qquad - \frac { \dim ( V _ { 1 } \cap V _ { 2 } ) + \dim ( V _ { 1 } \cap V _ { 3 } ) + \dim ( V _ { 2 } \cap V _ { 3 } ) } { 3 } } \\ & { \qquad - \frac { \dim \left( ( V _ { 1 } + V _ { 2 } ) \cap V _ { 3 } \right) + \dim \left( ( V _ { 1 } + V _ { 3 } ) \cap V _ { 2 } \right) + \dim \left( ( V _ { 2 } + V _ { 3 } ) \cap V _ { 1 } \right) } { 3 } .

[Source visual] LADR4e.pdf: Source figure
Context: $$
V = V _ { 1 } \oplus \cdots \oplus V _ { n } .
$$

Suppose V is finite-dimensional, with dim $V = n \geq 1$ . Prove that there exist one-dimensional subspaces $V _ { 1 } , \dots , V _ { n }$ of V such that

$$
V = V _ { 1 } \oplus \cdots \oplus V _ { n } .
$$

Explain why you might guess, motivated by analogy with the formula for the number of elements in the union of three finite sets, that if $V _ { 1 } , V _ { 2 } , V _ { 3 }$ are subspaces of a finite-dimensional vector space, then

$$
\begin{array} { r l } & { \dim ( V _ { 1 } + V _ { 2 } + V _ { 3 } ) } \\
 & { \qquad = \dim V _ { 1 } + \dim V _ { 2 } + \dim V _ { 3 } } \\
 & { \qquad - \dim ( V _ { 1 } \cap V _ { 2 } ) - \dim ( V _ { 1 } \cap V _ { 3 } ) - \dim ( V _ { 2 } \cap V _ { 3 } ) } \\
 & { \qquad + \dim ( V _ { 1 } \cap V _ { 2 } \cap V _ { 3 } ) . } \end{array}
$$

Then either prove the formula above or give a counterexample.

\end{array}
$$

Then either prove the formula above or give a counterexample.

Prove that if $V _ { 1 } , V _ { 2 }$ , and $V _ { 3 }$ are subspaces of a finite-dimensional vector space, then

$$
\begin{array} { r l } & { \dim ( V _ { 1 } + V _ { 2 } + V _ { 3 } ) } \\
 & { \quad = \dim V _ { 1 } + \dim V _ { 2 } + \dim V _ { 3 } } \\
 & { \qquad - \frac { \dim ( V _ { 1 } \cap V _ { 2 } ) + \dim ( V _ { 1 } \cap V _ { 3 } ) + \dim ( V _ { 2 } \cap V _ { 3 } ) } { 3 } } \\
 & { \qquad - \frac { \dim \left( ( V _ { 1 } + V _ { 2 } ) \cap V _ { 3 } \right) + \dim \left( ( V _ { 1 } + V _ { 3 } ) \cap V _ { 2 } \right) + \dim \left( ( V _ { 2 } + V _ { 3 } ) \cap V _ { 1 } \right) } { 3 } . } \end{array}
$$

The formula above may seem strange because the right side does not look like an integer.

I at once gave up my former occupations, set down natural history and all its progeny as a deformed and abortive creation, and entertained the greatest disdain for a would-be science which could never even step within the threshold of real knowledge.

I at once gave up my former occupations, set down natural history and all its progeny as a deformed and abortive creation, and entertained the greatest disdain for a would-be science which could never even step within the threshold of real knowledge. In this mood I betook myself to the mathematics and the branches of study appertaining to that science as being built upon secure foundations, and so worthy of my consideration.

—Frankenstein, Mary Wollstonecraft Shelley

50

18

19

20

---

## 第 65 页

[Source visual] LADR4e.pdf: Source figure
Context: • U, V, and W denote vector spaces over F. 51

[图像描述] part01_f7add8f6e3a6c3c5291febfac52bf653720003b0d9e786bbf1edadf68da33955.jpg

照片：德国布伦瑞克的丹克瓦德罗德城堡（Dankwarderode Castle）——罗马式红瓦屋顶石砌建筑，正面山墙带拱形门洞与成排圆拱窗，右侧一座尖顶塔楼，前方为铺石广场，天空多云；书中说明高斯 1777 年生于此城，并在 1809 年发表解线性方程组的方法。

Chapter 3 Linear Maps

So far our attention has focused on vector spaces. No one gets excited about vector spaces. The interesting part of linear algebra is the subject to which we now turn—linear maps.

We will frequently use the powerful fundamental theorem of linear maps, which states that the dimension of the domain of a linear map equals the dimension of the subspace that gets sent to 0 plus the dimension of the range. This will imply the striking result that a linear map from a finite-dimensional vector space to itself is one-to-one if and only if its range is the whole space.

A major concept that we will introduce in this chapter is the matrix associated with a linear map and with a basis of the domain space and a basis of the target space. This correspondence between linear maps and matrices provides much insight into key aspects of linear algebra.

This chapter concludes by introducing product, quotient, and dual spaces.

In this chapter we will need additional vector spaces, which we call U and W, in addition to V. Thus our standing assumptions are now as follows.

standing assumptions for this chapter

• F denotes R or C.

• U, V, and W denote vector spaces over F.

---

## 第 66 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
I v = v .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
0 v = 0 .
$$

3A Vector Space of Linear Maps

Defnition and Examples of Linear Maps

Now we are ready for one of the key definitions in linear algebra.



Note that for linear maps we often use the notation Tv as well as the usual function notation T(v).

Some mathematicians use the phrase linear transformation, which means the same as linear map.



• The set of linear maps from V to W is denoted by ${ \mathcal { L } } ( V , W )$

• The set of linear maps from V to V is denoted by ${ \mathcal { L } } ( V )$ . In other words, $\mathcal { L } ( V ) = \mathcal { L } ( V , V )$

Let's look at some examples of linear maps. Make sure you verify that each of the functions defined in the next example is indeed a linear map:



zero

In addition to its other uses, we let the symbol 0 denote the linear map that takes every element of some vector space to the additive identity of another (or possibly the same) vector space. To be specific, $0 \in \mathcal { L } ( V , W )$ is defined by

$$
0 v = 0 .
$$

The 0 on the left side of the equation above is a function from V to W, whereas the 0 on the right side is the additive identity in W. As usual, the context should allow you to distinguish between the many uses of the symbol 0.

identity operator

The identity operator, denoted by I, is the linear map on some vector space that takes each element to itself. To be specific, $I \in { \mathcal { L } } ( V )$ is defined by

$$
I v = v .
$$

---

## 第 67 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T p = \int _ { 0 } ^ { 1 } p .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ( x , y , z ) = ( 2 x - y + 3 z , 7 x + 5 y - 6 z ) . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( A _ { 1 , 1 } x _ { 1 } + \cdots + A _ { 1 , n } x _ { n } , \ldots , A _ { m , 1 } x _ { 1 } + \cdots + A _ { m , n } x _ { n } ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
D p = p ^ { \prime } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \dots ) = ( x _ { 2 } , x _ { 3 } , \dots ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T p ) ( x ) = x ^ { 2 } p ( x )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
( T p ) ( x ) = p { \bigl ( } q ( x ) { \bigr ) } .
$$

differentiation

Define $D \in \mathcal { L } ( \mathcal { P } ( { \bf R } ) )$ by

$$
D p = p ^ { \prime } .
$$

The assertion that this function is a linear map is another way of stating a basic result about differentiation: $( f + g ) ^ { \prime } = f ^ { \prime } + g ^ { \prime }$ and $( \lambda f ) ^ { \prime } = \lambda f ^ { \prime }$ whenever $f , g$ are differentiable and λ is a constant

integration

Define $T \in \mathcal { L } ( \mathcal { P } ( { \bf R } ) , { \bf R } )$ by

$$
T p = \int _ { 0 } ^ { 1 } p .
$$

The assertion that this function is linear is another way of stating a basic result about integration: the integral of the sum of two functions equals the sum of the integrals, and the integral of a constant times a function equals the constant times the integral of the function.

multiplication by $x ^ { 2 }$

Define a linear map $T \in \mathcal { L } \big ( \mathcal { P } ( \mathbf { R } ) \big )$ by

$$
( T p ) ( x ) = x ^ { 2 } p ( x )
$$

for each $x \in \mathbf { R }$

backward shift

Recall that $\mathbf { F } ^ { \infty }$ denotes the vector space of all sequences of elements of F. Define a linear map $T \in { \mathcal { L } } ( \mathbf { F } ^ { \infty } )$ by

$$
T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \dots ) = ( x _ { 2 } , x _ { 3 } , \dots ) .
$$

from $\mathbf { R } ^ { 3 }$ to $\mathbf { R } ^ { 2 }$

Define a linear map $T \in \mathcal { L } ( \mathbf { R } ^ { 3 } , \mathbf { R } ^ { 2 } )$ by

$$
\begin{array} { r } { T ( x , y , z ) = ( 2 x - y + 3 z , 7 x + 5 y - 6 z ) . }

\end{array}
$$

from $\mathbf { F } ^ { n }$ to $\mathbf { F } ^ { m }$

To generalize the previous example, let m and n be positive integers, let $A _ { j , k } \in \mathbf { F }$ for each $j = 1 , \dots , m$ and each $k = 1 , \dots , n$ , and define a linear map $T \in \mathcal { L } ( \mathbf { \tilde { F } } ^ { n } , \mathbf { F } ^ { m } )$ by

$$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( A _ { 1 , 1 } x _ { 1 } + \cdots + A _ { 1 , n } x _ { n } , \ldots , A _ { m , 1 } x _ { 1 } + \cdots + A _ { m , n } x _ { n } ) .
$$

Actually every linear map from $\mathbf { F } ^ { n }$ to $\mathbf { F } ^ { m }$ is of this form.

composition

Fix a polynomial $q \in \mathcal { P } ( { \bf R } )$ . Define a linear map $T \in \mathcal { L } ( \mathcal { P } ( { \bf R } ) )$ by

$$
( T p ) ( x ) = p { \bigl ( } q ( x ) { \bigr ) } .
$$

The existence part of the next result means that we can find a linear map that takes on whatever values we wish on the vectors in a basis.

$$

The existence part of the next result means that we can find a linear map that takes on whatever values we wish on the vectors in a basis. The uniqueness part of the next result means that a linear map is completely determined by its values on a basis.

---

## 第 68 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = c _ { 1 } w _ { 1 } + \cdots + c _ { n } w _ { n } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { T ( u + v ) = T \big ( ( a _ { 1 } + c _ { 1 } ) v _ { 1 } + \dots + ( a _ { n } + c _ { n } ) v _ { n } \big ) } \\
 & { \qquad = ( a _ { 1 } + c _ { 1 } ) w _ { 1 } + \dots + ( a _ { n } + c _ { n } ) w _ { n } } \\
 & { \qquad = ( a _ { 1 } w _ { 1 } + \dots + a _ { n } w _ { n } ) + ( c _ { 1 } w _ { 1 } + \dots + c _ { n } w _ { n } ) } \\
 & { \qquad = T u + T v . } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = c _ { 1 } w _ { 1 } + \cdots + c _ { n } w _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array}{c} \begin{array} { l } { { T ( \lambda v ) = T ( \lambda c _ { 1 } v _ { 1 } + \dots + \lambda c _ { n } v _ { n } ) } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ } } \\ { { \ }

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler Proof First we show the existence of a linear map T with the desired property. Define $T \colon V \to W$ by
Structured table: <table><tr><td>3.4 linear map lemma</td>
</tr>
<tr><td>Suppose  $v _ { 1 } , \ldots , v _ { n }$  is a basis of V and  $w _ { 1 } , \ldots , w _ { n } \in W .$  Then there exists a unique linear map  $T \colon V \to W$  such that</td>
</tr>
<tr><td>Tvk = Wk</td>
</tr>
<tr><td></td>
</tr>
<tr><td>for each  $k = 1 , \ldots , n .$ </td>
</tr>
</table>

[图像描述] part01_570b201efb7ed4285dda76d133c59734db193bc0c14cace5fffe097aca39c77e.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 3.4 linear map lemma，正文为：设 v₁,…,vₙ 是 V 的基、w₁,…,wₙ ∈ W，则存在唯一的线性映射 T: V → W 使 Tvₖ = wₖ（k = 1,…,n）。

<table><tr><td>3.4 linear map lemma</td>
</tr>
<tr><td>Suppose  $v _ { 1 } , \ldots , v _ { n }$  is a basis of V and  $w _ { 1 } , \ldots , w _ { n } \in W .$  Then there exists a unique linear map  $T \colon V \to W$  such that</td>
</tr>
<tr><td>Tvk = Wk</td>
</tr>
<tr><td></td>
</tr>
<tr><td>for each  $k = 1 , \ldots , n .$ </td>
</tr>
</table>

Proof First we show the existence of a linear map T with the desired property. Define $T \colon V \to W$ by

$$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = c _ { 1 } w _ { 1 } + \cdots + c _ { n } w _ { n } ,
$$

where $c _ { 1 } , \ldots , c _ { n }$ are arbitrary elements of F. The list $v _ { 1 } , \ldots , v _ { n }$ is a basis of V. Thus the equation above does indeed define a function T from V to W (because each element of V can be uniquely written in the form $c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } )$

For each k,

taking ${ c _ { k } = 1 }$ and the other $c \mathbf { \ ' } _ { \mathbf { S } }$ equal to 0 in the equation above shows that $T v _ { k } = w _ { k }$

If $u , v \in V$ with $u = a _ { 1 } v _ { 1 } + \cdots + a _ { n } v _ { n }$ and $v = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n }$ , then

$$
\begin{array} { r l } & { T ( u + v ) = T \big ( ( a _ { 1 } + c _ { 1 } ) v _ { 1 } + \dots + ( a _ { n } + c _ { n } ) v _ { n } \big ) } \\
 & { \qquad = ( a _ { 1 } + c _ { 1 } ) w _ { 1 } + \dots + ( a _ { n } + c _ { n } ) w _ { n } } \\
 & { \qquad = ( a _ { 1 } w _ { 1 } + \dots + a _ { n } w _ { n } ) + ( c _ { 1 } w _ { 1 } + \dots + c _ { n } w _ { n } ) } \\
 & { \qquad = T u + T v . } \end{array}
$$

Similarly, if $\lambda \in \mathbf { F }$ and $v = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n }$ ,

if $\lambda \in \mathbf { F }$ and $v = c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n }$ , then

$$
\begin{array}{c} \begin{array} { l } { { T ( \lambda v ) = T ( \lambda c _ { 1 } v _ { 1 } + \dots + \lambda c _ { n } v _ { n } ) } } \\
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
 { {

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
 { } { } \\
 { \ { \ } } \\
 { }  \\
 { { \ } } \\
 { { \ } } \\
 { { \ } } \\
 { } \\
 { { \ } } \\
 { } \\
 { } { } \\
 { } \ { } \\
 { } \  \\
 { { } } \\
 { } \\
 { } \ { } \end{ }  \ { } \  \end{array} .   \end{array}
$$

Thus T is a linear map from V to W.

To prove uniqueness, now suppose that $T \in { \mathcal { L } } ( V , W )$ and that $T v _ { k } = w _ { k }$ for each $k = 1 , \ldots , n$ Let $c _ { 1 } , \ldots , c _ { n } \in \mathbf { F }$ .

Then the homogeneity of T implies that $T ( c _ { k } v _ { k } ) = c _ { k } w _ { k }$ for each $k = 1 , \ldots , n .$ The additivity of T now implies that

$$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = c _ { 1 } w _ { 1 } + \cdots + c _ { n } w _ { n } .
$$

Thus T is uniquely determined on span $( v _ { 1 } , \ldots , v _ { n } )$ by the equation above. Because $v _ { 1 } , \ldots , v _ { n }$ is a basis of V, this implies that T is uniquely determined on V, as desired.

---

## 第 69 页

Algebraic Operations on ${ \mathcal { L } } ( V , W )$

We begin by defining addition and scalar multiplication on ${ \mathcal { L } } ( V , W )$



You should verify that $S + T$ and $\lambda T$ as defined above are indeed linear maps. In other words, if $S , T \in { \mathcal { L } } ( V , W )$ and $\lambda \in \mathbf { F } ,$ then $S + T \in { \mathcal { L } } ( V , W )$ and $\lambda T \in$ ${ \mathcal { L } } ( V , W )$

Because we took the trouble to define addition and scalar multiplication on ${ \mathcal { L } } ( V , W )$ , the next result should not be a surprise.





The routine proof of the result above is left to the reader. Note that the additive identity of ${ \mathcal { L } } ( V , W )$ is the zero linear map defined in Example 3.3.

Usually it makes no sense to multiply together two elements of a vector space, but for some pairs of linear maps a useful product exists, as in the next definition.



Thus ST is just the usual composition $S \circ T$ of two functions, but when both functions are linear, we usually write ST instead of $S \circ T .$ The product notation ST helps make the distributive properties (see next result) seem natural.

Note that $S T$ is defined only when T maps into the domain of S. You should verify that ST is indeed a linear map from U to W whenever $T \in { \mathcal { L } } ( U , V )$ and $S \in { \mathcal { L } } ( V , W )$

---

## 第 70 页

The routine proof of the result above is left to the reader.

Multiplication of linear maps is not commutative. In other words, it is not necessarily true that $S T = T S$ , even if both sides of the equation make sense

---

## 第 71 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T p = { \Big ( } 3 p ( 4 ) + 5 p ^ { \prime } ( 6 ) + b p ( 1 ) p ( 2 ) , \int _ { - 1 } ^ { 2 } x ^ { 3 } p ( x ) d x + c \sin p ( 0 ) { \Big ) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( a v ) = a \varphi ( v )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( A _ { 1 , 1 } x _ { 1 } + \cdots + A _ { 1 , n } x _ { n } , \ldots , A _ { m , 1 } x _ { 1 } + \cdots + A _ { m , n } x _ { n } )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\varphi ( w + z ) = \varphi ( w ) + \varphi ( z )
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r } { T ( x , y , z ) = ( 2 x - 4 y + 3 z + b , 6 x + c x y z ) . } \end{array}
$$

1 Suppose $b , c \in \mathbf { R }$ . Define $T \colon \mathbf { R } ^ { 3 }  \mathbf { R } ^ { 2 }$ by

$$
\begin{array} { r } { T ( x , y , z ) = ( 2 x - 4 y + 3 z + b , 6 x + c x y z ) . } \end{array}
$$

Show that T is linear if and only if $b = c = 0$

2 Suppose $b , c \in \mathbf { R }$ . Define $T \colon \mathcal { P } ( \mathbf { R } )  \mathbf { R } ^ { 2 }$ by

$$
T p = { \Big ( } 3 p ( 4 ) + 5 p ^ { \prime } ( 6 ) + b p ( 1 ) p ( 2 ) , \int _ { - 1 } ^ { 2 } x ^ { 3 } p ( x ) d x + c \sin p ( 0 ) { \Big ) } .
$$

Show that T is linear if and only if $b = c = 0$

3 Suppose that $T \in \mathcal { L } ( \mathbf { F } ^ { n } , \mathbf { F } ^ { m } )$ .

Show that there exist scalars $A _ { j , k } \in \mathbf { F }$ for $j = 1 , \dots ,$ m and $k = 1 , \dots , n$ such that

$$
T ( x _ { 1 } , \ldots , x _ { n } ) = ( A _ { 1 , 1 } x _ { 1 } + \cdots + A _ { 1 , n } x _ { n } , \ldots , A _ { m , 1 } x _ { 1 } + \cdots + A _ { m , n } x _ { n } )
$$

for every $( x _ { 1 } , \ldots , x _ { n } ) \in \mathbf { F } ^ { n } .$

This exercise shows that the linear map T has the form promised in the second to last item of Example 3.3.

4 Suppose $T \in { \mathcal { L } } ( V , W )$ and $v _ { 1 } , \dots , v _ { m }$ is a list of vectors in V such that $T v _ { 1 } , \ldots , T v _ { m }$ is a linearly independent list in W. Prove that $v _ { 1 } , \ldots , v _ { m }$ is linearly independent.

5 Prove that ${ \mathcal { L } } ( V , W )$ is a vector space, as was asserted in 3.6.

6 Prove that multiplication of linear maps has the associative, identity, and distributive properties asserted in 3.8.

7 Show that every linear map from a one-dimensional vector space to itself is multiplication by some scalar.

6 Prove that multiplication of linear maps has the associative, identity, and distributive properties asserted in 3.8.

7 Show that every linear map from a one-dimensional vector space to itself is multiplication by some scalar. More precisely, prove that if dim $V = 1$ and $T \in { \mathcal { L } } ( V )$ , then there exists $\lambda \in \mathbf { F }$ such that $T v = \lambda v$ for all $v \in V .$

8 Give an example of a function $\varphi : \mathbb { R } ^ { 2 } \to \mathbb { R }$ such that

$$
\varphi ( a v ) = a \varphi ( v )
$$

for all $a \in \mathbf { R }$ and all $\boldsymbol { v } \in { \mathbb { R } ^ { 2 } }$ but $\varphi$ is not linear.

This exercise and the next exercise show that neither homogeneity nor additivity alone is enough to imply that a function is a linear map.

9 Give an example of a function $\varphi \colon { \mathbf { C } }  { \mathbf { C } }$ such that

$$
\varphi ( w + z ) = \varphi ( w ) + \varphi ( z )
$$

for all $w , z \in \mathbf { C }$ but φ is not linear. (Here C is thought of as a complex vector space.)

There also exists a function $\varphi \colon { \mathbf { R } }  { \mathbf { R } }$ such that φ satisfies the additivity condition above but φ is not linear. However, showing the existence of such a function involves considerably more advanced tools.

---

## 第 72 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = { \left\{ \begin{array} { l l } { S v } & { { \mathrm { i f } } v \in U , } \\
 { 0 } & { { \mathrm { i f } } v \in V { \mathrm { ~ a n d ~ } } v \not \in U . } \end{array} \right. }
$$

Prove or give a counterexample: If $q \in \mathcal { P } ( \mathbf { R } )$ and $T \colon { \mathcal { P } } ( \mathbf { R } )  { \mathcal { P } } ( \mathbf { R } )$ is defined by $T p = q \circ p $ , then T is a linear map.

The function T defined here differs from the function T defined in the last bullet point of 3.3 by the order of the functions in the compositions.

Suppose V is finite-dimensional and $T \in { \mathcal { L } } ( V )$ . Prove that T is a scalar multiple of the identity if and only if $S T = T S$ for every $S \in { \mathcal { L } } ( V )$

Suppose U is a subspace of V with $U \neq V .$ Suppose $S \in { \mathcal { L } } ( U , W )$ and $S \ne 0$ (which means that $S u \ne 0$ for some $u \in U )$ . Define $T \colon V \to W$ by

$$
T v = { \left\{ \begin{array} { l l } { S v } & { { \mathrm { i f } } v \in U , } \\
 { 0 } & { { \mathrm { i f } } v \in V { \mathrm { ~ a n d ~ } } v \not \in U . } \end{array} \right. }
$$

Prove that T is not a linear map on V.

Suppose V is finite-dimensional.

\end{array} \right. }
$$

Prove that T is not a linear map on V.

Suppose V is finite-dimensional. Prove that every linear map on a subspace of V can be extended to a linear map on V. In other words, show that if U is a subspace of V and $S \in { \mathcal { L } } ( U , W )$ , then there exists $T \in { \mathcal { L } } ( V , W )$ such that $T u = S u$ for all $u \in U$

The result in this exercise is used in the proof of 3.125.

14 Suppose V is finite-dimensional with dim $V > 0$ , and suppose W is infinitedimensional. Prove that ${ \mathcal { L } } ( V , W )$ is infinite-dimensional.

; Suppose $v _ { 1 } , \ldots , v _ { m }$ is a linearly dependent list of vectors in V. Suppose also that $W \ne \{ 0 \}$ . Prove that there exist $w _ { 1 } , \dots , w _ { m } \in W$ such that no $T \in { \mathcal { L } } ( V , W )$ satisfies $T v _ { k } = w _ { k }$ for each $k = 1 , \ldots , m$

16 Suppose V is finite-dimensional with dim $V > 1$ . Prove that there exist $S , T \in { \mathcal { L } } ( V )$ such that $S T \ne T S$

17 Suppose V is finite-dimensional.

Prove that there exist $S , T \in { \mathcal { L } } ( V )$ such that $S T \ne T S$

17 Suppose V is finite-dimensional. Show that the only two-sided ideals of ${ \mathcal { L } } ( V )$ are {0} and ${ \mathcal { L } } ( V )$

A subspace E of ${ \mathcal { L } } ( V )$ is called a two-sided ideal of $\mathcal { L } ( V ) i f T E \in \mathcal { E }$ and $E T \in \mathcal { E } f o r a l l \ : E \in \mathcal { E }$ and all $T \in { \mathcal { L } } ( V )$

---

## 第 73 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \dots ) = ( x _ { 2 } , x _ { 3 } , \dots ) .
$$

3B Null Spaces and Ranges

Null Space and Injectivity

In this section we will learn about two subspaces that are intimately connected with each linear map. We begin with the set of vectors that get mapped to 0.

3.12 example: null space

• If T is the zero map from V to W, meaning that $T v = 0$ for every $v \in V ,$ then null $T = V .$

• Suppose $\varphi \in \mathcal { L } ( \mathbf { C } ^ { 3 } , \mathbf { C } )$ is defined by $\varphi ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) = z _ { 1 } + 2 z _ { 2 } + 3 z _ { 3 }$ . Then null φ equals $\{ ( z _ { 1 } , z _ { 2 } , z _ { 3 } ) \in \mathbf { C } ^ { 3 } : z _ { 1 } + 2 z _ { 2 } + 3 z _ { 3 } = 0 \}$ , which is a subspace of the domain of φ. We will soon see that the null space of each linear map is a subspace of its domain.

• Suppose $D \in \mathcal { L } ( \mathcal { P } ( \mathbf { R } ) )$ is the differentiation map defined by $D p = p ^ { \prime } .$ The only functions whose derivative equals the zero function are the constant functions. Thus the null space of D equals the set of constant functions.

The word "null" means zero. Thus the term “null space"should remind you of the connection to 0.

Thus the null space of D equals the set of constant functions.

The word "null" means zero. Thus the term “null space"should remind you of the connection to 0. Some mathematicians use the term kernel instead of null space.

• Suppose that $T \ \in \ { \mathcal { L } } { \big ( } { \mathcal { P } } ( \mathbf { R } ) { \big ) }$ is the multiplication by $x ^ { 2 }$ map defined by $( T p ) ( x ) = x ^ { 2 } p ( x )$ . The only polynomial p such that $x ^ { 2 } p ( x ) = 0$ for all $x \in \mathbf { R }$ is the 0 polynomial. Thus null $T = \{ 0 \}$

• Suppose $T \in { \mathcal { L } } ( \mathbf { F } ^ { \infty } )$ is the backward shift defined by

$$
T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \dots ) = ( x _ { 2 } , x _ { 3 } , \dots ) .
$$

Then $T ( x _ { 1 } , x _ { 2 } , x _ { 3 } , \dots )$ equals 0 if and only if the numbers $x _ { 2 } , x _ { 3 } , \ldots$ are all 0. Thus null $T = \left\{ ( a , 0 , 0 , \ldots ) : a \in \mathbf { F } \right\}$

The next result shows that the null space of each linear map is a subspace of the domain.

In particular, 0 is in the null space of every linear map.

---

## 第 74 页

60    Chapter 3   Linear Maps

Proof  Because 𝑇is a linear map, 𝑇(0) = 0 (by 3.10). Thus 0 ∈null 𝑇.
   Suppose 𝑢, 𝑣∈null 𝑇. Then

               𝑇(𝑢+ 𝑣) = 𝑇𝑢+ 𝑇𝑣= 0 + 0 = 0.
Hence 𝑢+ 𝑣∈null 𝑇. Thus null 𝑇is closed under addition.
   Suppose 𝑢∈null 𝑇and 𝜆∈𝐅. Then

                     𝑇(𝜆𝑢) = 𝜆𝑇𝑢= 𝜆0 = 0.
Hence 𝜆𝑢∈null 𝑇. Thus null 𝑇is closed under scalar multiplication.
  We have shown that null 𝑇contains 0 and is closed under addition and scalar
multiplication. Thus null 𝑇is a subspace of 𝑉(by 1.34).

   As we will soon see, for a linear map the next definition is closely connected
to the null space.

  3.14   definition: injective

 A function 𝑇∶𝑉→𝑊is called injective if 𝑇𝑢= 𝑇𝑣implies 𝑢= 𝑣.

  We could rephrase the  definition                                      The term one-to-one means the same
above to say that 𝑇is injective if 𝑢≠𝑣    as injective.
implies that 𝑇𝑢≠𝑇𝑣.

implies that 𝑇𝑢≠𝑇𝑣. Thus 𝑇is injective
if and only if it maps distinct inputs to distinct outputs.
   The next result says that we can check whether a linear map is injective
by checking whether 0 is the only vector that gets mapped to 0. As a simple
application of this result, we see that of the linear maps whose null spaces we
computed in 3.12, only multiplication by 𝑥2 is injective (except that the zero map
is injective in the special case 𝑉= {0}).

  3.15   injectivity ⟺null space equals {0}

  Let 𝑇∈ℒ(𝑉, 𝑊). Then 𝑇is injective if and only if null 𝑇= {0}.

Proof   First suppose 𝑇is injective. We want to prove that null 𝑇= {0}. We
already know that {0} ⊆null 𝑇(by 3.10). To prove the inclusion in the other
direction, suppose 𝑣∈null 𝑇. Then

                          𝑇(𝑣) = 0 = 𝑇(0).
Because 𝑇is injective, the equation above implies that 𝑣= 0. Thus we can
conclude that null 𝑇= {0}, as desired.
   To prove the implication in the other direction, now suppose null 𝑇= {0}. We
want to prove that 𝑇is injective. To do this, suppose 𝑢, 𝑣∈𝑉and 𝑇𝑢= 𝑇𝑣.

We
want to prove that 𝑇is injective. To do this, suppose 𝑢, 𝑣∈𝑉and 𝑇𝑢= 𝑇𝑣. Then

                       0 = 𝑇𝑢−𝑇𝑣= 𝑇(𝑢−𝑣).
Thus 𝑢−𝑣is in null 𝑇, which equals {0}. Hence 𝑢−𝑣= 0, which implies that
𝑢= 𝑣. Hence 𝑇is injective, as desired.


                Linear Algebra Done Right, fourth edition, by Sheldon Axler

---

## 第 75 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\operatorname { r a n g e } T = \{ ( 2 x , 5 y , x + y ) : x , y \in \mathbf { R } \} .
$$

Range and Surjectivity

Now we give a name to the set of outputs of a linear map.





• If T is the zero map from V to W, meaning that $T v = 0$ for every $v \in V ,$ then range $T = \{ 0 \}$

• Suppose $T \in \mathcal { L } ( \mathbf { R } ^ { 2 } , \mathbf { R } ^ { 3 } )$ is defined by $T ( x , y ) = ( 2 x , 5 y , x + y )$ . Then

$$
\operatorname { r a n g e } T = \{ ( 2 x , 5 y , x + y ) : x , y \in \mathbf { R } \} .
$$

Note that range T is a subspace of $\mathbf { R } ^ { 3 }$ . We will soon see that the range of each element of ${ \mathcal { L } } ( V , W )$ is a subspace of W.

• Suppose $D \in \mathcal { L } ( \mathcal { P } ( { \bf R } ) )$ is the differentiation map defined by $\begin{array} { r } { D p = p ^ { \prime } . } \end{array}$ Because for every polynomial $q \in \mathcal { P } ( { \bf R } )$ there exists a polynomial $p \in \mathcal { P } ( \mathbf { R } )$ such that $p ^ { \prime } = q .$ , the range of D is $\mathcal { P } ( \mathbf { R } )$

The next result shows that the range of each linear map is a subspace of the vector space into which it is being mapped.

---

## 第 76 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
T v = b _ { 1 } T v _ { 1 } + \cdots + b _ { n } T v _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
v = a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } + b _ { 1 } v _ { 1 } + \cdots + b _ { n } v _ { n } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }
$$

To illustrate the definition above, note that of the ranges we computed in 3.17, only the differentiation map is surjective (except that the zero map is surjective in the special case $W = \{ 0 \} )$

The differentiation map $D \in \mathcal { L } ( \mathcal { P } _ { 5 } ( { \bf R } ) )$ defined by $D p = p ^ { \prime }$ is not surjective, because the polynomial $x ^ { 5 }$ is not in the range of D. However, the differentiation map $S \in \mathcal { L } ( \mathcal { P } _ { 5 } ( \mathbf { R } ) , \mathcal { P } _ { 4 } ( \mathbf { R } ) )$ defined by $S p = p ^ { \prime }$ is surjective, because its range equals $\mathcal { P } _ { 4 } ( \mathbf { R } )$ , which is the vector space into which S maps.

Fundamental Theorem of Linear Maps

The next result is so important that it gets a dramatic name.



Proof Let $u _ { 1 } , \ldots , u _ { m }$ be a basis of null T; thus dim null $T = m$ . The linearly independent list $u _ { 1 } , \ldots , u _ { m }$ can be extended to a basis

$$
u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }
$$

of V (by 2.32). Thus dim $V = m + n$ .

Thus dim $V = m + n$ . To complete the proof, we need to show that range T is finite-dimensional and dim range $T = n$ . We will do this by proving that $T v _ { 1 } , \ldots , T v _ { n }$ is a basis of range T.

Let $v \in V .$ Because $u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }$ spans V, we can write

$$
v = a _ { 1 } u _ { 1 } + \cdots + a _ { m } u _ { m } + b _ { 1 } v _ { 1 } + \cdots + b _ { n } v _ { n } ,
$$

where the $\boldsymbol { a } ^ { \prime } \boldsymbol { \mathrm { s } }$ and $b \mathbf { \bar { s } }$ are in F. Applying T to both sides of this equation, we get

$$
T v = b _ { 1 } T v _ { 1 } + \cdots + b _ { n } T v _ { n } ,
$$

where the terms of the form $T u _ { k }$ disappeared because each $u _ { k }$ is in null T. The last equation implies that the list $T v _ { 1 } , \ldots , T v _ { n }$ spans range T. In particular, range T is finite-dimensional.

---

## 第 77 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } \in \mathrm { n u l l } T .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = \Big ( \sqrt { 7 } z _ { 1 } + \pi z _ { 2 } + z _ { 4 } , 9 7 z _ { 1 } + 3 z _ { 2 } + 2 z _ { 3 } , z _ { 2 } + 6 z _ { 3 } + 7 z _ { 4 } \Big ) .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } = d _ { 1 } u _ { 1 } + \cdots + d _ { m } u _ { m } ,
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
c _ { 1 } T v _ { 1 } + \cdots + c _ { n } T v _ { n } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \dim \operatorname { n u l l } T = \dim V - \dim \operatorname { r a n g e } T } \\
 & { \qquad \quad \geq \dim V - \dim W } \\
 & { \qquad > 0 , } \end{array}
$$

To show $T v _ { 1 } , \ldots , T v _ { n }$ is linearly independent, suppose $c _ { 1 } , \ldots , c _ { n } \in \mathbf { F }$ and

$$
c _ { 1 } T v _ { 1 } + \cdots + c _ { n } T v _ { n } = 0 .
$$

Then

$$
T ( c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } ) = 0 .
$$

Hence

$$
c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } \in \mathrm { n u l l } T .
$$

Because $u _ { 1 } , \ldots , u _ { m }$ spans null T, we can write

$$
c _ { 1 } v _ { 1 } + \cdots + c _ { n } v _ { n } = d _ { 1 } u _ { 1 } + \cdots + d _ { m } u _ { m } ,
$$

where the $d \mathbf { \hat { s } }$ are in F. This equation implies that all the $c \mathbf { \ ' } _ { \mathbf { S } }$ (and $d \mathrm {  ~ s ) }$ are 0 (because $u _ { 1 } , \ldots , u _ { m } , v _ { 1 } , \ldots , v _ { n }$ is linearly independent).

Thus $T v _ { 1 } , \ldots , T v _ { n }$ is linearly independent and hence is a basis of range $T .$ , as desired. ■

Now we can show that no linear map from a finite-dimensional vector space to a “smaller" vector space can be injective, where “smaller" is measured by dimension.



Proof Let $T \in { \mathcal { L } } ( V , W )$ . Then

$$
\begin{array} { r l } & { \dim \operatorname { n u l l } T = \dim V - \dim \operatorname { r a n g e } T } \\
 & { \qquad \quad \geq \dim V - \dim W } \\
 & { \qquad > 0 , } \end{array}
$$

where the first line above comes from the fundamental theorem of linear maps (3.21) and the second line follows from 2.37. The inequality above states that dim null $T > 0$ . This means that null T contains vectors other than 0. Thus $T$ is not injective (by 3.15).

The inequality above states that dim null $T > 0$ . This means that null T contains vectors other than 0. Thus $T$ is not injective (by 3.15). –

3.23 example: linear map from $\mathbf { F } ^ { 4 }$ to $\mathbf { F } ^ { 3 }$ is not injective

Define a linear map $T \colon \mathbf { F } ^ { 4 }  \mathbf { F } ^ { 3 }$ by

$$
T ( z _ { 1 } , z _ { 2 } , z _ { 3 } , z _ { 4 } ) = \Big ( \sqrt { 7 } z _ { 1 } + \pi z _ { 2 } + z _ { 4 } , 9 7 z _ { 1 } + 3 z _ { 2 } + 2 z _ { 3 } , z _ { 2 } + 6 z _ { 3 } + 7 z _ { 4 } \Big ) .
$$

Because dim $\mathbf { F } ^ { 4 } > \mathrm { d i m } \mathbf { F } ^ { 3 } ,$ we can use 3.22 to assert that T is not injective, without doing any calculations

---

## 第 78 页

[Source visual] LADR4e.pdf: Source figure
Context: $$
\begin{array} { r l } & { \dim \operatorname { r a n g e } T = \dim V - \dim \operatorname { n u l l } T } \\
 & { \qquad \leq \dim V } \\
 & { \qquad < \dim W , } \end{array}
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
T ( x _ { 1 } , \ldots , x _ { n } ) = { \biggl ( } \sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } , \ldots , \sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } { \biggr ) } .
$$

[Source visual] LADR4e.pdf: Source figure
Context: The next result shows that no linear map from a finite-dimensional vector space to a “bigger" vector space can be surjective, where “bigger" is measured by dimension. Proof Let $T \in { \mathcal { L } } ( V , W )$ . Then
Structured table: <table><tr><td>3.24 linear map to a higher-dimensional space is not surjective</td>
</tr>
<tr><td>Suppose V and W are finite-dimensional vector spaces such that dim  $V <$  dim W. Then no linear map from V to W is surjective.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } = 0 .
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } = 0
$$

[图像描述] part01_6cdca1f03f4577e423cad4b4a73ffb76b03541fadda3170c272a2290d38f50f9.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 3.24 linear map to a higher-dimensional space is not surjective，正文为：设 V、W 有限维且 dim V < dim W，则不存在从 V 到 W 的满射线性映射。

The next result shows that no linear map from a finite-dimensional vector space to a “bigger" vector space can be surjective, where “bigger" is measured by dimension.

<table><tr><td>3.24 linear map to a higher-dimensional space is not surjective</td>
</tr>
<tr><td>Suppose V and W are finite-dimensional vector spaces such that dim  $V <$  dim W. Then no linear map from V to W is surjective.</td>
</tr>
</table>

Proof Let $T \in { \mathcal { L } } ( V , W )$ . Then

$$
\begin{array} { r l } & { \dim \operatorname { r a n g e } T = \dim V - \dim \operatorname { n u l l } T } \\
 & { \qquad \leq \dim V } \\
 & { \qquad < \dim W , } \end{array}
$$

where the equality above comes from the fundamental theorem of linear maps (3.21). The inequality above states that dim range T < dim W. This means that range T cannot equal W. Thus T is not surjective. ■

As we will soon see, 3.22 and 3.24 have important consequences in the theory of linear equations. The idea is to express questions about systems of linear equations in terms of linear maps. Let's begin by rephrasing in terms of linear maps the question of whether a homogeneous system of linear equations has a nonzero solution.

The idea is to express questions about systems of linear equations in terms of linear maps. Let's begin by rephrasing in terms of linear maps the question of whether a homogeneous system of linear equations has a nonzero solution.

Fix positive integers m and n, and let $A _ { j , k } \in \mathbf { F } { \mathrm { ~ f o r ~ } } j = 1 , \ldots , m { \mathrm { ~ a n d ~ } } k = 1 , \ldots , n .$ Consider the homogeneous system of linear equations

Homogeneous, in this context, means that the constant term on the right side of each equation below is 0.

$$
\sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } = 0
$$

$$
\sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } = 0 .
$$

Clearly $x _ { 1 } = \cdots = x _ { n } = 0$ is a solution of the system of equations above; the question here is whether any other solutions exist.

Define $T \colon \mathbf { F } ^ { n }  \mathbf { F } ^ { m }$ by

3.25

$$
T ( x _ { 1 } , \ldots , x _ { n } ) = { \biggl ( } \sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } , \ldots , \sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } { \biggr ) } .

$$

The equation $T ( x _ { 1 } , \dots , x _ { n } ) = 0$ (the 0 here is the additive identity in $\mathbf { F } ^ { m } ,$ namely, the list of length m of all $0 ^ { \circ } \mathrm { s } )$ is the same as the homogeneous system of linear equations above.

Thus we want to know if null T is strictly bigger than {0}, which is equivalent to T not being injective (by 3.15). The next result gives an important condition for ensuring that T is not injective.

---

## 第 79 页

[Source visual] LADR4e.pdf: Source figure
Context: Linear Algebra Done Right, fourth edition, by Sheldon Axler
Structured table: <table><tr><td>3.28 system of linear equations with more equations than variables</td>
</tr>
<tr><td>A system of linear equations with more equations than variables has no solution for some choice of the constant terms.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: Proof Use the notation and result from the discussion above. Thus T is a linear map from $\mathbf { F } ^ { n }$ to $\mathbf { F } ^ { m } ,$ and we have a homogeneous system of m linear equations with n variables $x _ { 1 } , \ldots , x _ { n }$ . From 3.22 we see that T is not injective if $n > m$
Structured table: <table><tr><td>3.26 homogeneous system of linear equations</td>
</tr>
<tr><td>A homogeneous system of linear equations with more variables than equations has nonzero solutions.</td>
</tr>
</table>

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } = c _ { 1 }
$$

[Source visual] LADR4e.pdf: Source figure
Context: $$
\sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } = c _ { m } .
$$

[图像描述] part01_b488845d5519edd4ac599b4b5bf3c5c4a8875324883cba07311ad1619fd922a6.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 3.28 system of linear equations with more equations than variables，正文为：方程个数多于未知数个数的线性方程组，对某些常数项取值无解。

[图像描述] part01_c967f04bfff5e27a57e733120b9f33d4618c5532dd7a26bad065665aeb009cc4.jpg

蓝色高亮的「结果框」，淡蓝标题条内斜体写着 3.26 homogeneous system of linear equations，正文为：未知数个数多于方程个数的齐次线性方程组必有非零解。

<table><tr><td>3.28 system of linear equations with more equations than variables</td>
</tr>
<tr><td>A system of linear equations with more equations than variables has no solution for some choice of the constant terms.</td>
</tr>
</table>

<table><tr><td>3.26 homogeneous system of linear equations</td>
</tr>
<tr><td>A homogeneous system of linear equations with more variables than equations has nonzero solutions.</td>
</tr>
</table>

Proof Use the notation and result from the discussion above. Thus T is a linear map from $\mathbf { F } ^ { n }$ to $\mathbf { F } ^ { m } ,$ and we have a homogeneous system of m linear equations with n variables $x _ { 1 } , \ldots , x _ { n }$ . From 3.22 we see that T is not injective if $n > m$

Example of the result above: a homogeneous system of four linear equations with five variables has nonzero solutions.

Now we consider the question of whether a system of linear equations has no solutions for some choice of the constant terms. To rephrase this question in terms of a linear map, fix positive integers m and n, and let $A _ { j , k } \in \mathbf { F }$ for all $j = 1 , \dots , m$ and all $k = 1 , \dots , n$ .

For $c _ { 1 } , \ldots , c _ { m } \in \mathbf { F }$ , consider the system of linear equations

$$
\sum _ { k = 1 } ^ { n } A _ { 1 , k } x _ { k } = c _ { 1 }
$$

3.27

$$
\sum _ { k = 1 } ^ { n } A _ { m , k } x _ { k } = c _ { m } .
$$

With this notation, the question here is whether there is some choice of the constant terms $c _ { 1 } , \ldots , c _ { m } \in \mathbf { F }$ such that no solution exists to the system above.

Define $T \colon \mathbf { F } ^ { n }  \mathbf { F } ^ { m }$ as in 3.25. The equation $T ( x _ { 1 } , \ldots , x _ { n } ) = ( c _ { 1 } , \ldots , c _ { m } ) $ is the same as the system of equations 3.27. Thus we want to know if range $T \neq \mathbf { F } ^ { m } .$ Hence we can rephrase our question about not having a solution for some choice of $c _ { 1 } , \ldots , c _ { m } \in \mathbf { F }$ as follows: What

The results 3.26 and 3.28, which compare the number of variables and the number of equations, can also be proved using Gaussian elimination. The abstract approach taken here seems to provide cleaner proofs.

condition ensures that T is not surjective? The next result gives one such condition.

The abstract approach taken here seems to provide cleaner proofs.

condition ensures that T is not surjective? The next result gives one such condition.

Proof Use the notation from the discussion above. Thus T is a linear map from Fⁿ to $\mathbf { F } ^ { m } ,$ and we have a system of m equations with n variables $x _ { 1 } , \ldots , x _ { n }$ see 3.27. If $n < m$ , then 3.24 implies that T is not surjective. As discussed above, this shows that if we have more equations than variables in a system of linear equations, then there is no solution for some choice of the constant terms. ■

Example of the result above: a system of five linear equations with four variables has no solution for some choice of the constant terms.
