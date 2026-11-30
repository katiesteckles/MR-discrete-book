(logical-equivalence-chapter)=

# Logical Argument

```{admonition} Definition 2.13 - Argument
:label: argument-definition

A logical **argument** consists of a collection of propositions, known as the **premises**, together with one other proposition called the **conclusion**. The collection of premises together logically imply the conclusion, and we say the conclusion follows from the premises.

If the premises are the propositions $p_1, p_2, \ldots p_n$ and the conclusion is $q$, we can write
$$(p_1, p_2, \ldots p_n) \Rightarrow q \qquad \textrm{ or } \qquad (p_1, p_2, \ldots p_n) \models q$$

If the premises of an argument are true and the conclusion is true, we say the argument is valid. If the the conclusion is false  when the premises are all true, we say the argument is a **fallacy**.

```

For example, consider the argument $(p \Rightarrow q, q \Rightarrow r) \models p\Rightarrow r$. We can use a truth table to determine whether this argument is valid.

First, we can rewrite the argument by combining all the premises using the $\land$ connective. This gives:
$$(p \Rightarrow q) \land (q \Rightarrow r)) \models (p \Rightarrow r)$$
That is, if $p$ implies $q$ and $q$ implies $r$, then $p$ implies $r$.

Then, the truth table is given by:



<table style="width:50%">
   <tr><th align="center">p</th><th align="center">q</th><th align="center">r</th><th align="center">p &rArr; q</th><th align="center">q &rArr; r</th><th align="center">(p &rArr; q) &and; (q &rArr; r)</th><th align="center">(p &rArr; r)</th><th align="center">(p &rArr; q) &and; (q &rArr; r) &rArr; (p &rArr; r)</th></tr>
   <tr>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
   <tr>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
      <tr>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">F</td>
      <td align="center">T</td>
   </tr>
    <tr>
      <td align="center">F</td>
      <td align="center">F</td>
      <td align="center">T</td>
      <td align="center">T</td>
      <td align="center">T</td>
   </tr>
</table>
p q r p\Rightarrow q q\Rightarrow r
Premise
[(p\Rightarrow q)\land (q\Rightarrow r)]
Valid
\Rightarrow
Conclusion
p \Rightarrow r
T T T T T T T T
T T F T F F T F
T F T F T F T T
T F F F T F T F
F T T T T T T T
F T F T F F T T
F F T T T T T T
F F F T T T T T
Since all possible assignments lead to a T in the valid column, the argument is sound
(or valid); i.e. a tautology.
ii. Check the validity of the argument p \Rightarrow q , \neg p \models \neg q using a truth table.
p q (p\Rightarrow q) \neg p Premise
(p\Rightarrow q) \land \neg p
Valid
\Rightarrow
Conclusion
\neg q
T T T F F T F
T F F F F T T
F T T T T F* F
F F T T T T T
The argument is a fallacy because, there is an F entry in the valid column (*), when
(p\Rightarrow q) and \neg p are both true, but the conclusion \neg q is false.
We emphasize that the validity of an argument does not depend upon the truth values nor
the content of the statements appearing in the argument, but upon the particular from of
the argument. This is illustrated in the following example.
Example 15: Consider the following argument:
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

# Logical Equivalence

We have seen that the biconditional $\Leftrightarrow$ can relate two propositions so that one is true if and only if the other is also true. There is also a separate, stronger notion of two statements being **logically equivalent**, in which two propositions can be related so strongly that they are interchangeable - meaning we can use them to restate propositions and develop laws of algebra relating to propositional logic.

```{admonition} Definition 2.14 - Logical Equivalence
:label: logical-equivalence-definition

Two propositions $P(p,q,\ldots)$ and $Q(p,q,\ldots)$ are said to be logically equivalent, or simply equivalent or equal, denoted by $P(p,q,\ldots) \equiv Q(p,q,\ldots)$, if they have identical truth tables. That is, in

```


2.6. Logical Equivalence
Two propositions 𝑃(𝑝, 𝑞, . . . . . . )𝑎𝑛𝑑𝑄(𝑝, 𝑞, . . . . . . . ) are said to be logically equivalent, or
simply equivalent or equal, denoted by 𝑃(𝑝, 𝑞, . . . . . . ) ≡ 𝑄(𝑝, 𝑞, . . . . . . . ) if they have
identical truth tables.
Or If P \models Q and Q \models P then 𝑃 \equiv 𝑄
Example
Consider the truth table of ¬(𝑝 ∧ 𝑞) and ¬𝑝 ∨ ¬𝑞 appearing below.
P q p \land q \neg (p \land q)
T T T F
T F F T
F T F T
F F F T
p q \neg p \neg q \neg p \lor \neg q
T T F F F
T F F T T
F T T F T
F F T T T
Observe that both truth tables are the same, that is, both propositions are false in the first
case and true in the three cases. Accordingly, we can write \neg (p \land q) \equiv \neg p \lor \neg q

All the truth tables are based upon the following truth table. I recommend that you
memorize this table.

47
2.7. Algebriac Laws with Propositional Logic
LAW NAME
P \lor \neg P \models T
P \land \neg P \models F
Complement law
Contradiction law
P \land T \models P
P \lor F \models P
Identity laws
P \lor T \models T
P \land F \models F
Domination laws
P \lor P \models P
P \land P \models P
Idempotent laws
\neg (\neg P) \models P Double - negation law
P \lor Q \models Q \lor P
P \land Q \models Q \land P
Commutative laws
P \lor (P \land Q) \models P
P \land (P \lor Q) \models P
Absorption laws
(P \lor Q) \lor R \models P \lor (Q \lor R)
(P \land Q) \land R \models P \land (Q \land R)
Associative laws
P \lor (Q \land R) \models (P \lor Q) \land (P \lor R)
P \land (Q \lor R) \models (P \land Q) \lor (P \land R)
Distributive laws
\neg (P \lor Q) \models \neg P \land \neg Q
\neg (P \land Q) \models \neg P \lor \neg Q
De Morgan’s laws
Each of these laws can be proved using truth tables.
We also display some useful equivalences for compound propositions involving
conditional statements and biconditional statements.
Logical Equivalences Involving Conditional Statements:
p \Rightarrow q ≡ \neg p ∨ q
p \Rightarrow q ≡ \neg q\Rightarrow \neg p
p ∨ q ≡ \neg p \Rightarrow q
p ∧ q ≡ \neg (p \Rightarrow \neg q)
\neg (p \Rightarrow q) ≡ p ∧ \neg q
(p \Rightarrow q) ∧ (p \Rightarrow r) ≡ p \Rightarrow (q ∧ r)
(p \Rightarrow r) ∧ (q \Rightarrow r) ≡ (p ∨ q) \Rightarrow r
(p \Rightarrow q) ∨ (p\Rightarrow r) ≡ p \Rightarrow (q ∨ r)
(p \Rightarrow r) ∨ (q \Rightarrow r) ≡ (p ∧ q) \Rightarrow r
Logical Equivalences Involving Biconditional Statements:
p  q ≡ (p\Rightarrow q) ∧ (q \Rightarrow p)
p q ≡ (p ∧ q) ∨ (\neg p ∧ \neg q)
p  q ≡ \neg p  \neg q
\neg (p  q) ≡ p \neg q
48
Example
Use the laws of prepositional logic to prove that:
i. P \land (\neg P \lor Q) \models P \land Q.
P \land (\neg P \lor Q) \models (P \land \negP) \lor (P \land Q) Distributive
\models F \lor (P \land Q) Excluded/Contradiction
\models P \land Q Identity.
ii. P \lor (P \land Q) \models P.
P \lor (P \land Q) \models (P \land T) \lor (P \land Q) Identity
\models P \land (T \lor Q) Distributive
\models P \land T Domination
\models P Identity
iii. \neg (P \Rightarrow Q) and P ∧\neg Q
\neg (P \Rightarrow Q) ≡ \neg (\neg P ∨ Q) Definition of P \Rightarrow Q
≡ \neg (\neg P) ∧ \neg Q De Morgan law
≡ P ∧ \neg Q Double negation law
Also, to check that P \Rightarrow Q \models \neg P \lor Q, draw up a truth table for both P \Rightarrow Q and \neg P \lor Q
and show that they have the same truth values.
iv. Show that (P ∧ Q) \Rightarrow (P ∨ Q) is a tautology.
Solution: To show that this statement is a tautology, we will use logical equivalences to
demonstrate that it is logically equivalent to T.
(Note: This could also be done using a truth table.)
(P ∧ Q) \Rightarrow (P ∨ Q) ≡ \neg (P ∧ Q) ∨ (P ∨ Q) Definition of P \Rightarrow Q
≡ (\neg P ∨ \neg Q) ∨ (P ∨ Q) De Morgan law
≡ (\neg P ∨ P) ∨ (\neg Q ∨ Q) Associative and commutative laws
≡ T ∨ T Complement law
≡ T Domination law
Other examples will be discussed in the lecture
49
