(proof-chapter)=

# Proof

The idea of a mathematical proof is very similar to the idea of an argument in logic: we start from a set of premises we know are true, and seek to establish that a given conclusion is true.

We have seen that for simple statmeents, this can be achieved by comparing truth tables - but this becomes impractical for more complex statements. We have a range of methods of proof we can use for more general mathematical statements.


```{admonition} Definition 2.17 - Proof by deduction
:label: proof-by-deduction-definition

Proof by **deduction**, also known as **direct proof**, involves creating a sequence of logical steps that show the result will always hold.

```

For example, we could use this method to prove that $A \cap B \subseteq A \cup B$:

Let $x \in A \cap B$. Then $x \in A$ (and $x\in B$).

Then, since $x \in A$, we know $x \in A \cup B$.

Hence, all elements of $A \cap B$ are also contained in $A \cup B$, and hence $A \cap B \subseteq A \cup B$, as required.

````{admonition} Example 2.22
:label: proof-by-deduction-example
:class: hint

Prove that for every integer $n$,  if $n$ is even then $n^2$ is also even, and if $n$ is odd then $n^2$ is also odd.

```{dropdown} Solution

Every integer is either even or odd. That is, for every $n \in Z$ there exists $k \in \mathbb{Z}$, such that either $n = 2k$ or $n = 2k+1$.

Now, if $n = 2k$ then $n^2 = (2k)^2 = 4k^2 = 2 \cdot (2k^2)$.

Since this is divisible by 2, we have that if $n$ is even then $n^2$ is also even.

On the other hand, if $n = 2k+1$ then $n^2 = (2k+1)^2 = 4k^2+4k+1 = 2 \cdot(2k^2+2k)+1$, which is odd.

So, if $n$ is odd then $n^2$ is also odd.

```
````


```{admonition} Definition 2.18 - Proof by exhaustion
:label: proof-by-exhaustion-definition

Useful when: your statement has a finite number of cases to check.

To prove a statement by exhaustion, we need to show the conclusion is true for all possible cases, by checking each one (either individually or in groups).

```

For example, we could prove that 2 is the only even prime number less than 10, by checking all the even numbers below 10.

2 is prime

4 is not prime: $4 \div 2 = 2$

6 is not prime: $6 \div 2 = 3$

8 is not prime: $8 \div 2 = 4$

$\therefore$ 2 is the only even prime number less than 10.

````{admonition} Example 2.23
:label: proof-by-exhaustion-example
:class: hint



```{dropdown} Solution

Here

```
````

```{admonition} Definition 2.19 - Proof by contradiction
:label: proof-by-constradiction-definition

Useful when: your statement has a finite number of cases to check.

To prove a statement by contradiction, we first assume the statement is false. Then, after following steps from that assumption, we reach a contradiction, and determine that our assumption must have been wrong.

```

For example, we could prove that 2 is the only even prime number, by first assuming it is not - i.e. that there exists some other number which is both prime and even.

Since 2 is prime, the factors of 2 are 1 and 2.

Assume p is an even prime $\neq 2$.

Then since $p$ is even, we know $p$ is divisible by $2$.

Therefore, since $p\neq 2$, we can conclude that $p$ is not prime. Contradiction! 

Therefore our assumption that $2$ is not the only even prime must be false, and hence $2$ must be the only even prime.

````{admonition} Example 2.24
:label: proof-by-contradiction-example
:class: hint

Prove that $\sqrt{2}$ is irrational.

```{dropdown} Solution

Proceed by contradiction: assume that $\sqrt{2}$ is rational. By the definition of rational numbers, this means that there exist two numbers $p, q\in \mathbb{Z}$, with $q \neq 0$, such that $\frac{p}{q} = \sqrt{2}$. We will also assume that this is the lowest form of this fraction - that is, $p$ and $q$ have no common factor. Then

$$\frac{p}{q} = \sqrt{2} \Rightarrow \big(\frac{p}{q})^2 = 2 \Rightarrow  \big(\frac{p^2}{q^2}) = 2 \Rightarrow p^2 = 2 q^2$$

This shows that $p^2$ is an even number, and by our previous result, that means $p$ is an even number, and hence $p=2k$ for some $k\in\mathbb{Z}$. Then,

$$ p^2 = 2 q^2 \Rightarrow (2k)^2 = 2q^2 \Rightarrow 4k^2 = 2q^2 \Rightarrow 2k^2 = q^2$$

This shows that $q^2$ is an even number, and by our previous result, that means $q$ is an even number. However, we assumed that $p$ and $q$ had no common factor - contradiction!

Hence our assumption that $\sqrt{2}$ is rational was false, and $\sqrt{2}$ must be an irrational number.

```
````


```{admonition} Definition 2.20 - Proof by induction
:label: proof-by-induction-definition

Useful when: you need to prove something holds in countably infinitely many cases, which are numbered

Proof by **induction** involves establishing the result is true for a particular case, then establishing that if the statement is true in case $n$, it must also be true in case $n+1$. The steps of a proof by induction are:

1. Show that the statement holds in the case $k=0$ or $nk=1$ (called the **base case**)

2. Assume that the statement holds in the case $k=n$ (called the **inductive hypothesis**)

3. Prove that the statement holds in the case $k=n+1$ (called the **inductive step**)

```

For example, we could use this method to show that

$$ 1 + 2 + \cdots + n = \frac{n(n+1)}{2}, n \geq 1$$

For the case when $n=1$, we need to verify that $1 = \frac{1(1+1)}{2}$. This holds, so we have a base case.

Now, we assume the result holds for the case $n$, that is, $1 + 2 + \cdots + n = \frac{n(n+1)}{2}$.

Then, we need to check it holds for $n+1$: that is, 
$$ 1 + 2 + \cdots + n + (n+1)= \frac{(n+1)(n+2)}{2}$$

Since we know it holds for $n$, we can add $n+1$ to both sides of that equation:
$$\begin{align*} 1 + 2 + \cdots + n + (n+1) &= \frac{n(n+1)}{2} + (n+1)\\
&= \frac{n(n+1)}{2} + \frac{2(n+1)}{2} \textrm{ (establishing a common denominator)}\\
&= \frac{n(n+1) + 2(n+1)}{2}\\
&= \frac{(n+1)(n+2)}{2} \textrm{ as required.}
\end{align*}
$$

````{admonition} Example 2.25
:label: proof-by-induction-example
:class: hint

Prove that 

```{dropdown} Solution

here

```
````

<!--## Lean

DO THIS

- intro/description of what Lean is

- Example proofs written in Lean (maybe the examples above)

- Exercises to convert to and from Lean

- Bit of context about proof assistants
-->