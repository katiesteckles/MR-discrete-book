(relations-chapter)=

# Relations

Relations are a way of describing relationships between elements of sets, and we can use the language and notations of sets to define and understand them.


```{admonition} Definition 3.1 - Relation
:label: relation-definition

For a set S$A$, a **binary relation** $\mathrel{R}$ is defined as a set of ordered pairs of elements of $S$. We can write

$$ \mathrel{R} \subseteq S \times S$$

That is, a binary relation on $S$ is a subset of the cartesian product of $S$ with itself. If $(a,b) \in \mathrel{R}$, we write $a\mathrel{R}b$, meaning '$a$ is related to $b$'. We can also write $a \not\mathrel{R} b$ to mean '$a$ is not related to $b$'.

```

The general idea is that if two elements of $S$ are related, then that pair will be an element of the set $\mathrel{R} \subseteq S \times S$.

For example, if $S = \mathbb{R}$, we can define the relation
$$\mathrel{R} = \{ (a,b) \in \mathbb{R}^2 | a > b \}$$

Here, $a$ is related to $b$ whenever the value of $a$ is greater than the value of $b$.

We can define relations between sets of many kinds of object: for example, in sets of shapes, we can define a relation 'is congruent to', or in a set of lines in $n$-dimensional space, 'is orthogonal to' if two lines are at right angles to each other.

Once we have defined a relation, we can identify the pairs it contains, and display them in different ways.

For example, let $A$ be the set $\{1, 2, 3, 4\}$, and let $\mathrel{R} = \{(a, b) \in A^2 ∣ a\textrm{ divides }b\}$.

We can determine that $\mathrel{R} = {(1, 1), (1, 2), (1, 3), (1, 4), (2, 2), (2, 4), (3, 3), (4, 4)}$, and display this visually in different ways:

```{figure} ../_images/relation-visualised.png
:width: 400
:class: dark:hidden
:align: center
:alt: Diagrams showing the relation with arrows, and in a table
```
```{figure} ../_images/relation-visualised-w.png
:width: 400
:class: hidden dark:block
:align: center
:alt: Diagrams showing the relation with arrows, and in a table
```


````{admonition} Example 3.1
:label: relations-example
:class: hint

Consider these relations on the set of integers:

- $\mathrel{R}_1 = \{(a, b) \subset \mathbb{Z}^2 ∣ a \leq b\}$

- $\mathrel{R}_2 = \{(a, b) \subset \mathbb{Z}^2 ∣ a > b\}$

- $\mathrel{R}_3 = \{(a, b) \subset \mathbb{Z}^2 ∣ a = b \textrm{ or } a = -b\}$

- $\mathrel{R}_4 = \{(a, b) \subset \mathbb{Z}^2 ∣ a = b\}$

- $\mathrel{R}_5 = \{(a, b) \subset \mathbb{Z}^2 ∣ a = b + 1\}$

- $\mathrel{R}_6 = \{(a, b) \subset \mathbb{Z}^2 ∣ a + b \leq 3\}$

For each of these pairs, state which of the above relations contain them.

(i) $(1, 1)$

(ii) $(1, 2)$

(iii) $(2, 1)$

(iv) $(1,−1)$

(v) $(2, 2)$

```{dropdown} Solution

(i) $(1, 1)$ is in $\mathrel{R}_1, \mathrel{R}_3, \mathrel{R}_4$ and $\mathrel{R}_6$

(ii) $(1, 2)$ is in $\mathrel{R}_1$ and $\mathrel{R}_6$

(iii) $(2, 1)$ is in $\mathrel{R}_2, \mathrel{R}_5$ and $\mathrel{R}_6$

(iv) $(1,−1)$ is in $\mathrel{R}_2, \mathrel{R}_3$ and $\mathrel{R}_6$

(v) $(2, 2)$ is in $\mathrel{R}_1, \mathrel{R}_3$ and $\mathrel{R}_4$.

```
````

```{admonition} Note
:class: important

For a set with $n$ elements, we can calculate the number of possible pairs that can be included in a relation. Since it is a subset of $A \times A$, if $A$ has $n$ elements then $A \times A$ has $n^2$ elements, and a relation defined on $A$ can contain up to $n^2$ pairs.

We can also calculate the number of possible relations, by considering that for each of the pairs $(a_1,a_2) \in A \times A$, that pair can either be included in the relation or not. So there are $2^{(n^2)}$ possible subsets of $A \times A$.

For example, the set $\{a,b,c\}$ has $3$ elements, so there are $2^{3^2} = 2^9 = 512$ possible relations on the set.

```

We can also define the **empty relation** $\varnothing \subseteq A \times A$, in which nothing is related to anything else, and the **universal relation** $A \times A \subseteq A \times A$, in which everything is related to everything else.

## Types of Relations

### Reflexive

```{admonition} Definition 3.2 - Reflexive Relation
:label: reflexive-relation-definition

A relation $\mathrel{R} \subseteq S \times S$ is **reflexive** if for every element $a \in S$, we have $a\mathrel{R}a$. That is, 
$$(a,a) \in \mathrel{R} \forall A \in A$$

```

For example, consider a set $A = \{1, 2,3,4\}$. Then the relation $\mathrel{R} = \{ (a,b) \subseteq A \times A | a=b\}$ is a reflexive relation. We have
$$\mathrel{R} = {(1, 1), (2, 2), (3, 3), (4, 4)}$$

If $a\not\mathrel{R}a \forall a \in A$, we say $\mathrel{R}$ is **irreflexive**. For example, the relation 'not equal' is irreflexive.

````{admonition} Example 3.2
:label: reflexive-relations-example
:class: hint

Which of the following relations are reflexive, and which are irreflexive?

% fix this up
(a) (∀ x ∈ ℝ (Real numbers)) (x = x). 
(b) (∀ x ∈ ℝ) (x < x). 
(c) (∀ x ∈ ℝ) (x ≥ x).
(d) (∀ a ∈ N) (a | a). 
(e) a = b+3

```{dropdown} Solution

((Equality is a reflexive relation).
(Less than is not a reflexive relation).
 (Greater than or equal is a reflexive relation).
(Divides is a reflexive relation).


```
````

### Symmetric

```{admonition} Definition 3.3 - Symmetric and Antisymmetric Relations
:label: symmetric-relation-definition

A relation $\mathrel{R} \subseteq S \times S$ is **symmetric** if for all $a,b \in S$, we have $a\mathrel{R}b \Leftrightarrow b\mathrel{R}a$. That is, whenever $a$ is related to $b$m we also have that $b$ is related to $a$.
$$(a,b) \in \mathrel{R} \Leftrightarrow (b,a) \in \mathrel{R}$$

A relation $\mathrel{R}$ is said to be **antisymmetric** if whenever $(a, b) \in \mathrel{R}$  and $(b, a) \in \mathrel{R}$, we have $a = b$.

```

For example, let $A = \{1, 2, 3\}$ and $\mathrel{R} = \{(1, 1), (2, 2), (1, 2), (2, 1), (2, 3), (3, 2)\}$. Then the relation $\mathrel{R}$ is symmetric as for every $(a, b) \in \mathrel{R}$, we have $(b, a) \in \mathrel{R}$. (in this case, $(1, 2), (2, 1), (2, 3), (3, 2)$ are all in $\mathrel{R}$.


````{admonition} Example 3.3
:label: symmetric-relations-example
:class: hint

Which of the following relations are symmetric, and which are antisymmetric?

% fix this up
An example of symmetric relations:
(∀ x, y ∈ ℝ) ((x = y) → (y = x)) (Equality is symmetric).
71
An example for not symmetric relations:
(a) (∀ x, y ∈ ℝ) ((x ≠ y) → (y ≠ x)). (Not equal is symmetric).
(b) (∀ x, y ∈ ℝ) (x < y → y < x). (Less than is not symmetric).
(c) (∀ x, y ∈ ℝ) (x ≥ y → y ≥ x). (Greater than or equal is not symmetric).
(d) (∀ a, b ∈ N) (a | b → b | a). (Divides is not symmetric).
(e) Relation vertical (⊥r) is symmetric since a line a is ⊥r to b, then b is ⊥r to a.
(f) Relation Parallel ( ∥ )is symmetric, since if a line a is ∥ to b then b is also ∥ to a.

Example: Let A = {4, 5, 6} and R = {(4, 4), (4, 5), (5, 4), (5, 6), (4, 6)}.
Is the relation R antisymmetric?


```{dropdown} Solution

((Equality is a reflexive relation).
(Less than is not a reflexive relation).
 (Greater than or equal is a reflexive relation).
(Divides is a reflexive relation).

Is the relation R antisymmetric?
Solution:
The relation R is antisymmetric as a = b when (a, b) and (b, a) both belong to R.
An example for Anti-Symmetric relations:
(a)(∀ x, y ∈ ℝ)(((x = y) ∧ (y = x)) ⇒ (x = y)), (Equality is anti-symmetric).
(b) (∀ x, y ∈ ℝ) ((x < y ∧ y < x) ⇒ (x = y)), (Less than is anti-symmetric).
(c) (∀ x, y ∈ ℝ) (x ≥ y ∧ y ≥ x ⇒ x = y), (Greater than is anti-symmetric).
(d) (∀ a, b ∈ N) (a | b ∧ b | a ⇒ a = b), (Divides is anti-symmetric).

Solution:
The relation R is not antisymmetric as 4 ≠ 5 but (4, 5) and (5, 4) both belong to R.



```
````

### Transitive



• Transitive Relation
A relation R on a set A is called transitive if (a, b) ∈ R, (b, c) ∈ R, then (a, c) ∈ R, for all
a, b, c ∈ A.
i.e. R is a transitive relation on a set A, a R b and b R c ⇒ a R c ∀ a, b, c ∈ A
Example: Let A = {1, 2, 3} and R = {(1, 2), (2, 1), (1, 1), (2, 2)}.
Is the relation R transitive?
Solution: The relation R is transitive as for every (a, b) and (b, c) ∈R, we have
(a, c) ∈ R i.e. (1, 2) and (2, 1) ∈ R ⇒ (1, 1) ∈ R
An example for Transitive relation:
(a) (∀ x, y, z ∈ ℝ) (((x = y) ∧ (y = z)) → (x = z)). (Equality is transitive)
(b) (∀ x, y, z ∈ ℝ) ((x < y ∧ y < z) → (x < z)). (Less than is transitive).
(c) (∀ x, y, z ∈ ℝ) (x ≥ y ∧ y ≥ z → x ≥ z). (Greater than or equal is transitive).
(d) (∀ a, b, c ∈ N) (a | b ∧ b | c → a | c). (Divides is transitive).
An example for non-Transitive relation:
(∀ x, y, z ∈ R) ((x ≠ y ∧ y ≠ z) → (x ≠ z)). (Not equal is not transitive).
Note:
(a) ⊥r is not transitive since a ⊥r b, b ⊥r c then it is not true that a ⊥r c.
(b) Since no line is ∥ to itself, we can have a ∥ b, b ∥ a but a ∦ a.
Thus ∥ is not transitive, but it will be transitive in the plane.
• Equivalence Relation
A relation R on a set A is called an equivalence relation, if it is simultaneously reflexive,
symmetric and transitive on A.
Example: The relation “is equal to”, denoted “=”, is an equivalence relation on the set of
real numbers since for any x, y, z ∈ R:
1. (Reflexivity) x = x,
2. (Symmetry) if x = y then y = x,
3. (Transitivity) if x = y and y = z then x = z.
All of these are true.
73
Example: The relation “is less than or equal to”, denoted “≤”, is NOT an
equivalence relation on the set of real numbers. For any x, y, z ∈ R, “≤” is reflexive
and transitive but NOT necessarily symmetric.
1. (Reflexivity) Of course x ≤ x is true since x = x.
2. (Symmetry) If x ≤ y then it is not necessarily true that y ≤ x.
For example, 5 ≤ 7,but 7 5 .
3. (Transitivity) If x ≤ y and y ≤ z then x ≤ z since x ≤ y ≤ z.
• Void (Empty) Relation
An empty relation (or void relation) is one in which there is no relation between any
elements of a set.
For empty relation, R A A  =  
For example, if set A = {1, 2, 3} then, one of the void relations can be R = {x, y} where,
|x – y| = 8.
• Void Relation R = ∅ is symmetric and transitive but not reflexive.
• Universal Relation
A universal (or full relation) is a type of relation in which every element of a set is related
to each other.
Since, A A  ⊆ A A  , so A A  is a relation on A, called the universal relation.
i.e. For universal relation, R = A × A
For example, consider set A = {a, b, c}. Now one of the universal relations will be
R = {x, y} where, |x – y| ≥ 0.
Universal Relation is reflexive, symmetric and transitive. So this is an equivalence
relation.
• Identity Relation
In an identity relation, every element of a set is related to itself only.
i.e. For identity relation, IA = {(a, a), a ∈ A}
For example, in a set A = {a, b, c}, the identity relation will be IA = {a, a}, {b, b}, {c, c}.
Identity relation IA on set A is reflexive, transitive and symmetric. So identity relation IA
is an Equivalence Relation.
74
• Inverse Relation
If A and B are two non-empty sets and R be a relation from A to B, such that
R = {(a, b) : a ∈ A, b ∈ B}, then the inverse of R, denoted by R-1, is a relation from B to A
and is defined by R-1 = {(b, a): (a, b) ∈ R}
For example, if set A = {(a, b), (c, d)}, then inverse relation will be R-1 = {(b, a), (d, c)}.






We can also define relations between two different sets - if $A$ and $B$ are sets, then $R \subseteq A \times B$. 

We define the **domain** of the relation $R \subset A \times B$ as
$$ Dom(R) = \{a \in A | (a,b) \in R \textrm{ for some } b \in B\}$$

We define the **range** of the relation $R \subset A \times B$ as
$$ Range(R) = \{b \in B | (a,b) \in R \textrm{ for some } a \in A\}$$


Example: For ordered pairs= {(1,2),(-3,4),(5,6),(-7,8),(9,2)}
The domain is = {-7,-3,1,5,9}
and the range is={2,4,6,8}
Example: Let A= {2,3,4} and B={3,4,5,6,7}. Define the relation R by aRb if and only if
a divides b. Find, R, Dom(R) and Range of (R).
Solution:
R = {(2,4), (2,6), (3,3), (3,6), (4,4)}
Dom (R) = {2, 3, 4} and
Range (R) = {3, 4, 6}
69

Example:



• Combining Relations:
Because relations from A to B are subsets of A × B, two relations from A to B can
be combined in any way two sets can be combined.
Example:
Let A = {1, 2, 3} and B = {1, 2, 3, 4}.
The relations R1 = {(1, 1), (2, 2), (3, 3)} and R 2 = {(1, 1), (1, 2), (1, 3), (1, 4)} can be
combined to obtain:
R1∪ R 2 = {(1, 1), (1, 2), (1, 3), (1, 4), (2, 2), (3, 3)},
R1 ∩ R 2 = {(1, 1)},
R1 − R2 = {(2, 2), (3, 3)},
R2 − R1 = {(1, 2), (1, 3), (1, 4)}.
Example:
Given the following two relations from A = {1, 2, 4} to B = {2, 6, 8, 10} :
aRb if and only if a|b.
aSb if and only if b − 4 = a.
List the elements of R, S, R ∪ S, and R ∩ S.
Solution:
We have R ={(1, 2),(1, 6),(1, 8),(1, 10),(2, 2),(2, 6),(2, 8),(2, 10),(4, 8)}
S ={(2, 6),(4, 8)}
R ∪ S =R
R ∩ S =S
R – S ={(1, 2), (1, 6), (1, 8), (1, 10), (2, 2), (2, 8), (2, 10)}
S – R = ∅
Example:
Let R1 be the less than relation on the set of real numbers and let R2 be the greater than
relation on the set of real numbers, that is, R1 = {(x, y) ∣ x < y} and R2 = {(x, y) ∣ x > y}.
What are R1 ∪ R2, R1 ∩ R2, R1 – R2, R2 − R1, and R1 ⊕ R2?
Solution:
We note that (x, y) ∈ R1 ∪ R2 if and only if (x, y) ∈ R1 or (x, y) ∈ R2.
Hence, (x, y) ∈ R1 ∪ R2 if and only if x < y or x > y.
75
Because the condition x < y or x > y is the same as the condition x ≠ y, it follows that
R1 ∪ R2 = {(x, y) ∣ x ≠ y}. In other words, the union of the less than relation and the
greater than relation is the not equals relation.
Next, note that it is impossible for a pair (x, y) to belong to both R1 and R2 because it is
impossible that x < y and x > y. It follows that R1 ∩ R2= ∅.
We also see that
R1 – R2 = R1,
R2 − R1 = R2,
and R1 ⊕ R2 = R1 ∪ R2 − R1 ∩ R2 = {(x, y) ∣ x ≠ y}.
• Composition of Relation
Let R and S be two relations from sets A to B and B to C respectively, then we can define relation
S o R from A to C such that (a, c) ∈ S o R ⇔ ∃ b ∈ B such that (a, b) ∈ R and (b, c) ∈ S.
This relation S o R is called the composition of R and S.
Example:
Consider the sets A={a,b}, B={0,1,2}, and C={x,y}.
The relation R between sets A and B is given by R={(a,0),(a,2),(b,1)}.
The relation S between sets B and C is defined as
S={(0,x),(0,y),(1,y),(2,y)}.
The composition of relations S∘ R is written as
S∘ R={(a,x),(a,y),(b,y)}.
76
Example: What is the composite of the relations R and S,
where R is the relation from {1, 2, 3} to {1, 2, 3, 4} with R = {(1, 1), (1, 4), (2, 3), (3, 1), (3, 4)}
and S is the relation from {1, 2, 3, 4} to {0, 1, 2} with S = {(1, 0), (2, 0), (3, 1), (3, 2), (4, 1)}?
Solution: S ◦R is constructed using all ordered pairs in R and ordered pairs in S, where the second
element of the ordered pair in R agrees with the first element of the ordered pair in S.
For example, the ordered pairs (2, 3) in R and (3, 1) in S produce the ordered pair (2, 1) in S ◦R.
Computing all the ordered pairs in the composite, we find
S ◦ R = {(1, 0), (1, 1), (2, 1), (2, 2), (3, 0), (3, 1)}.
Figure below illustrates how this composition is found.
Figure: S ◦ R
Reversal rule:
(i) R o S ≠ S o R
(ii) (S o R)-1 = R-1 o S-1
Example
Given the set A={0,1,2} with the
relations R={(0,1),(0,2),(1,1),(2,0)} and S={(0,0),(0,2),(1,0),(1,1)}.
Find the compositions S∘ R and R∘ S.
Solution:
S∘ R = {(0,0), (0,1), (1,0), (1,1), (2,0), (2,2)}
R∘ S= {(0,0), (0,1), (0,2), (1,1), (1,2)}
Example:
Let R ={(1, 2),(1, 6),(2, 4),(3, 4),(3, 6),(3, 8)}
S ={(2, u),(4, s),(4, t),(6, t),(8, u)}
Find S ◦ R.
Solution.
S ◦ R = {(1, u),(1, t),(2, s),(2, t),(3, s),(3, t),(3, u)}
77
Example
Given the set A={a,b,c} with the relations R={(a,a),(a,c),(b,a),(c,b)} and S={(a,b),(b,c),(c,c)}.
Find the composition S-1∘ R-1
.
Solution:
First we write the inverse relations R-1 and S-1:
R-1 = {(a,a),(c,a),(a,b),(b,c)}={(a,a),(a,b),(b,c),(c,a)};
S-1={(b,a),(c,b),(c,c)}.
S-1∘ R-1={(a,a), (b,b), (b,c)}.
• Powers of Binary Relations
If a relation R is defined on a set A, it can always be composed with itself. So, we may have
R∘ R=R2
,
R∘ R∘ R=R3 = R2 ◦R
R∘ R∘ R∘ R =43 = R3 ◦R
In general
R∘ R∘
…
∘ R=Rn+1= Rn ◦R
Example:
Let R = {(1, 1), (2, 1), (3, 2), (4, 3)}. Find the powers Rn
, n = 2, 3, 4.
Solution: Because R2= R ◦R, we find that R2 = {(1, 1), (2, 1), (3, 1), (4, 2)}.
Furthermore, because R3 = R2 ◦R ➔ R3 = {(1, 1), (2, 1), (3, 1), (4, 1)}.
Additional computation shows that R4= R3 ◦R is the same as R3
,
so R4 = {(1, 1), (2, 1), (3, 1), (4, 1)}.
Example
The relation S on the set of real numbers R is defined by S={(x,y)∣ y=x2+1}.
Find the composition of relations S2
The composition S2 is given by the property:
Solution:
S2=S∘ S={(x,z)∣∃ y∈ S:xSy ∧ ySz},
where
xSy={(x,y)∣ y=x2+1}, ySz={(y,z)∣ z=y2+1}.
We eliminate the variable y in the second relation by substituting the expression y=x2+1 from the
first relation:
z=y2+1=(x2+1)2+1=x4+2x2+2.
So we have:
S2 = {(x,z)∣ z= x4+2x2+2}.
78
• Partial Order Relation
Definition: A relation ≤ on a set A is called a partial order if ≤ is reflexive, antisymmetric, and
transitive. In this case we call A a poset.
Example:
Show that the set ℤ of integers together with the relation of inequality ≤ is a poset.
Solution:
1. 2. 3. ≤ is reflexive: For all x ∈ ℤ we have x ≤ x since x = x.
≤ is antisymmetric: By the law of real numbers, for a given pair of numbers x and
y only one of the following is true: x < y, x = y, or x > y.
So if x ≤ y and y ≤ x then we must have x = y.
≤ is transitive: By the transitivity property of < in Real numbers (R)
if x < y and y < z then x < z.
Thus, if x ≤ y and y ≤ z then the definition of ≤ and the above property imply that
x ≤ z.
Example:
Show that the relation a|b in Natural numbers (N) is a partial order relation.
Solution:
a) b) c) Reflexivity: Since a = 1 · a, we have a|a.
Antisymmetry: Suppose that a|b and b|a. Then there exist positive integers k1 and k2
such that b = k1.a and a = k2 .b. Hence, a = k1 k2.a which implies that k1 k2 = 1.
Since k1 k2∈ N , we must have k1 = k2 = 1; that is, a = b.
Transitivity: Suppose that a|b and b|c. Then there exist positive integers k1 and k2
such that b = k1.a and c = k2 .b. Thus, c = k1 k2 a which means that a|c.
Example:
Let A be a collection of subsets. Let R be the relation defined by A R B ⇔ A ⊆ B.
Show that A is a poset.
Solution:
I. II. III. ⊆ is reflexive: For any set X ∈ A, X ⊆ X.
⊆ is antisymmetric: By the definition of =
if X ⊆ Y and Y ⊆ X then X = Y, where X, Y ∈ A.
⊆ is transitive: We have seen in the Sets that if X ⊆ Y and Y ⊆ Z then X ⊆ Z
79
• Total Order relations:
Definition: if A is a poset then we say that a and b are comparable if either a ≤ b or b ≤ a.
If every pair of elements of A are comparable then we call ≤ a total order relation.
Example:
Consider the “divides” relation defined on the set A = {5, 15, 30}.
Prove that this relation is a total order on A.
Solution:
The fact that the “divides” relation is a partial order is easy to verify. Since 5|15, 5|30, and 15|30,
any pair of elements in A are comparable. Thus, the “divides” relation is a total order on A.
Example:
Show that the “divides” relation on N is not a total order.
Solution:
A counterexample of two noncomparable numbers are 2 and 3, since 2 does not divide 3 and 3
does not divide 2.
Important Results on Relation
• If R and S are two equivalence relations on a set A, then R ∩ S is also on ‘equivalence relation
on A.
• The union 𝑅 ∪S of two equivalence relations on a set is not necessarily an equivalence relation
on the set.
• If R is an equivalence relation on a set A, then R-1 is also an equivalence relation on A.
• If a set A has n elements, then number of reflexive relations from A to A is 2𝑛2
−2
.
• Let A and B be two non-empty finite sets consisting of m and n elements, respectively.
Then, A x B consists of mn ordered pairs. So, total number of relations from A to B is 2mn
.
80