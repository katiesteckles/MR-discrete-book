(logical-equivalence-chapter)=

# Logical Argument

```{admonition} Definition 2.13 - Argument
:label: argument-definition

A logical **argument** consists of a collection of propositions, known as the **premises**, together with one other proposition called the **conclusion**. The collection of premises together logically imply the conclusion, and we say the conclusion follows from the premises.

If the premises are the propositions $p_1, p_2, \ldots p_n$ and the conclusion is $q$, we can write
$$(p_1, p_2, \ldots p_n) \Rightarrow q \qquad \textrm{ or } \qquad (p_1, p_2, \ldots p_n) \models q$$

If the premises of an argument are true and the conclusion is true, we say the argument is valid. If the the conclusion is false  when the premises are all true, we say the argument is a **fallacy**.

```

The condition of being a valid argument is equivalent to the following proposition being a tautology:
$$ \textrm{ [all the premises combined using the} \land \textrm{ connective]} \Rightarrow \textrm{[the conclusion]}$$

For example, consider the argument $(p \Rightarrow q, q \Rightarrow r) \models p\Rightarrow r$. We can use a truth table to determine whether this argument is valid.

First, we can rewrite the argument by combining all the premises using the $\land$ connective. This gives:
$$(p \Rightarrow q) \land (q \Rightarrow r)) \models (p \Rightarrow r)$$
That is, if $p$ implies $q$ and $q$ implies $r$, then $p$ implies $r$.

Then, the truth table is given by:



<table style="width:100%">
   <tr><th align="center">p</th><th align="center">q</th><th align="center">r</th><th align="center">p &rArr; q</th><th align="center">q &rArr; r</th><th align="center">(p &rArr; q) &and; (q &rArr; r)</th><th align="center">(p &rArr; r)</th><th align="center">[(p &rArr; q) &and; (q &rArr; r)] &rArr; (p &rArr; r)</th></tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
    <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
   <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
    <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
</table>

Since all possible assignments of the atomic propositions $p$, $q$ and $r$ lead to a $T$ in the final column, the argument is  valid.


````{admonition} Example 2.12
:label: argument-validity-example
:class: hint

Check the validity of the follwng arguments using a truth table.

(i) $(p \Rightarrow q , \neg p) \models \neg q$

(ii) FIND ANOTHER ONE OF THESE

```{dropdown} Solution

(i)

<table style="width:90%">
   <tr><th align="center">p</th><th align="center">q</th><th align="center">p &rArr; q</th><th align="center">&not; p</th><th align="center">(p &rArr; q)&and; (&not; p)</th><th align="center">&not; q</th><th align="center">[(p &rArr; q)&and; (&not; p)] &rArr; (&not; q)</th></tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
   <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
   </tr>
    <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
</table>

Since the last column contains an $F$, this argument is not valid and is a fallacy.

(ii)

```
````

```{admonition} Note
:class: important

The validity of an argument does not depend upon the truth values nor the content of the statements appearing in the argument, but upon how the premises in the argument relate to the conclusion. For example, consider the argument:

COME UP WITH A GOOD EXAMPL FOR HERE

S1: If a man is a bachelor, he is unhappy.
S2: If a man is unhappy, he dies young.
……………………………………………
S : Bachelors die young.

Here the statement S below the line denotes the conclusion of the argument, and the
statements S1 and S2 above the line denote the premises.
We claim that the argument S1, S2 \models S is valid. For the argument of the form
p\Rightarrow q, q\Rightarrow r \models p \Rightarrow r
where p is “He is a bachelor”, q is “He is unhappy” and r is “He dies young”; by example 14 this
argument is valid.

```

# Logical Equivalence

We have seen that the biconditional $\Leftrightarrow$ can relate two propositions so that one is true if and only if the other is also true. There is also a separate, stronger notion of two statements being **logically equivalent**, in which two propositions can be related so strongly that they are interchangeable - meaning we can use them to restate propositions and develop laws of algebra relating to propositional logic.

```{admonition} Definition 2.14 - Logical Equivalence
:label: logical-equivalence-definition

Two propositions $P(p,q,\ldots)$ and $Q(p,q,\ldots)$ are said to be logically equivalent, or simply equivalent or equal, denoted by $P(p,q,\ldots) \equiv Q(p,q,\ldots)$, if they have identical truth tables. That is, in all possible interpretations of the component atomic propositions, the truth values of $P$ and $Q$ are the same.

We can also say that if $P \models Q$ and $Q \models P$ then $P \equiv Q$.

```

For example, consider the truth tables of $\neg(p \land q)$ and $\neg p \lor \neg q$, given below.

<table style="width:50%">
   <tr><th align="center">p</th><th align="center">q</th><th align="center">p &and; q</th><th align="center">&not; (p &and; q)</th></tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
   </tr>
   <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
    <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
</table>

<table style="width:50%">
   <tr><th align="center">p</th><th align="center">q</th><th align="center">&not;p</th><th align="center">&not;q</th><th align="center">&not; p &or; &not;q</th></tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
   </tr>
   <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
    <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
</table>

Observe that both truth tables have the same values in the final column - that is, both propositions are false in the first case and true in the other three cases. We can write $\neg (p \land q) \equiv \neg p \lor \neg q$.


````{admonition} Example 2.13
:label: equivalence-example
:class: hint

[An example of showing equivalence]

```{dropdown} Solution

(i)

```
````

## Laws of Propositional Logic

We can use the following equivalences to combine and restate logical statements.

**Complement and contradiction laws:**
$$P \lor \neg P \equiv T \qquad P \land \neg P \equiv F$$

**Identity laws**
$$ P \land T \equiv P \qquad P \lor F \equiv P$$

**Domination laws**
$$ P \lor T \equiv T\qquad P \land F \equiv F$$

**Idempotent laws**
$$P \lor P \equiv P \qquad P \land P \equiv P$$

**Double negation law**
$$\neg (\neg P) \equiv P$$

**Commutative laws**
$$P \lor Q \equiv Q \lor P \qquad P \land Q \equiv Q \land P$$

**Absorption laws**
$$P \lor (P \land Q) \equiv P \qquad P \land (P \lor Q) \equiv P$$

**Associative laws**
$$(P \lor Q) \lor R \equiv P \lor (Q \lor R)$$
$$(P \land Q) \land R \equiv P \land (Q \land R)$$

**Distributive laws**
$$P \lor (Q \land R) \equiv (P \lor Q) \land (P \lor R) \qquad P \land (Q \lor R) \equiv (P \land Q) \lor (P \land R)$$

**De Morgan’s laws**
$$\neg (P \lor Q) \equiv \neg P \land \neg Q \qquad \neg (P \land Q) \equiv \neg P \lor \neg Q $$

Each of these laws can be proved using truth tables, and we can use them to prove statements in logic. For example, consider the statement 
$$P \land (\neg P \lor Q) \equiv P \land Q$$
We can start from the statement on the left-hand side of this equivalence, and use equivalences to convert it to the other, stating each time which law we are using:

$$\begin{align*}
 P \land (\neg P \lor Q) &\equiv (P \land \neg P) \lor (P \land Q) \qquad\textrm{(by the Distributive law)}\\
 &\equiv F \lor (P \land Q) \qquad\textrm{(by the Contradiction law)}\\
&\equiv P \land Q \qquad\textrm{(by the Identity law)}\end{align*}$$

````{admonition} Example 2.14
:label: propositional-algebra-example
:class: hint

Use the laws of propositional logic to prove that:

(i) $\neg (P \Rightarrow Q) \equiv P \land\neg Q$

(ii) $(P \land Q) \Rightarrow (P \lor Q) \equiv T$

(iii)  $P \lor (P \land Q) \equiv P$ (this is the Absorption Law, but find a sequence of steps to prove it)

```{dropdown} Solution

(i) $ \neg (P \Rightarrow Q) \equiv P \land\neg Q$
 $$\begin{align*} 
\neg (P \Rightarrow Q) &\equiv \neg (\neg P \lor Q) \qquad\textrm{(by the definition of } P \Rightarrow Q \textrm{)}\\
&\equiv \neg (\neg P) \land \neg Q \qquad\textrm{(by De Morgan's law)}\\
&\equiv P \land \neg Q \qquad\textrm{(by the Double negation law)}\\
\end{align*}$$


(ii) $(P \land Q) \Rightarrow (P \lor Q) \equiv T$

$$\begin{align*} (P \land Q) \Rightarrow (P \lor Q) &\equiv \neg (P \land Q) \lor (P \lor Q) \qquad\textrm{(by defn of }P \Rightarrow Q\textrm{)}\\
&\equiv (\neg P \lor \neg Q) \lor (P \lor Q) \qquad\textrm{(by De Morgan's law)}\\
&\equiv \neg P \lor (\neg Q\lor P) \lor Q \qquad\textrm{(by the Associative law)}\\
&\equiv \neg P \lor (P\lor \neg Q) \lor Q \qquad\textrm{(by the Commutative law)}\\
&\equiv (\neg P \lor P) \lor (\neg Q \lor Q) \qquad\textrm{(by the Associative law)}\\
&\equiv T \lor T \qquad\textrm{(by the Complement law)}\\
&\equiv T \qquad\textrm{(by the Domination law)}\\
\end{align*}$$

(iii) $P \lor (P \land Q) \equiv P$
$$\begin{align*}
P \lor (P \land Q) &\equiv (P \land T) \lor (P \land Q) \qquad\textrm{(by the Identity law)}\\
&\equiv P \land (T \lor Q) \qquad\textrm{(by the Distributive law)}\\
&\equiv P \land T \qquad\textrm{(by the Domination law)}\\
&\equiv P \qquad\textrm{(by the Identity law)}
\end{align*}$$

Alternatively, to check equivalence, we could draw up a truth table for both statements and show that they have the same truth values.

```
````

Below are some other useful equivalences for compound propositions involving conditional statements and biconditional statements.

**Logical Equivalences Involving Conditional Statements:**

$$p \Rightarrow q \equiv \neg p \lor q$$
$$p \Rightarrow q \equiv \neg q\Rightarrow \neg p$$
$$p \lor q \equiv \neg p \Rightarrow q$$
$$p \land q \equiv \neg (p \Rightarrow \neg q)$$
$$\neg (p \Rightarrow q) \equiv p \land \neg q$$
$$(p \Rightarrow q) \land (p \Rightarrow r) \equiv p \Rightarrow (q \land r)$$
$$(p \Rightarrow r) \land (q \Rightarrow r) \equiv (p \lor q) \Rightarrow r$$
$$(p \Rightarrow q) \lor (p\Rightarrow r) \equiv p \Rightarrow (q \lor r)$$
$$(p \Rightarrow r) \lor (q \Rightarrow r) \equiv (p \land q) \Rightarrow r$$

**Logical Equivalences Involving Biconditional Statements:**

$$p \Leftrightarrow q \equiv (p\Rightarrow q) \land (q \Rightarrow p)$$
$$p\Leftrightarrow q \equiv (p \land q) \lor (\neg p \land \neg q)$$
$$p \Leftrightarrow q \equiv \neg p \Leftrightarrow \neg q$$
$$\neg (p \Leftrightarrow q) \equiv p\Leftrightarrow \neg q$$