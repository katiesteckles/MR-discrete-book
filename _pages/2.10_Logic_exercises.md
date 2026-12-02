(logic-exercises)=

# Logic Exercises

Answer the following exercises based on the content from this chapter.

```{admonition} Exercise 2.1
:class: tip
:label: logic-ex1

(a) &emsp; Write down the $3 \times 3$ matrix $A$ whose entries are given by $a_{ij} = i+j.$

(b) &emsp; Write down the $4 \times 4$ matrix $B$ whose entries are given by $b_{ij} = (-1)^{i+j}.$

(c) &emsp; Write down the $4 \times 4$ matrix $C$ whose entries are given by $
    c_{ij} = 
    \begin{cases}
    -1, & i>j, \\
    0, & i=j, \\
    1, & i<j. \\
    \end{cases} $
```

```{admonition} Exercise 2.2
:class: tip
:label: logic-ex2

The <a href="https://en.wikipedia.org/wiki/Hilbert_matrix" target="_blank">Hilbert matrix</a> is the $n \times n$ matrix $H$ where the value of its elements are $h_{ij} = \dfrac{1}{i + j - 1}$. 

(a) &emsp; Write down the $4 \times 4$ Hilbert matrix. 

(b) &emsp; Show that an $n \times n$ Hilbert matrix is symmetric. 
```

```{admonition} Exercise 2.3
:class: tip
:label: logic-ex3

Given the matrices

$$ \begin{align*}
    A &= \begin{pmatrix} 1 & -3 \\ 4 & 2 \end{pmatrix} &
    B &= \begin{pmatrix} 3 & 0 \\ -1 & 5 \end{pmatrix} &
    C &= \begin{pmatrix} 5 \\ 9 \end{pmatrix}\\
    D &= \begin{pmatrix} 1 & 1 & 3 \\ 4 & -2 & 3 \end{pmatrix} &
    E &= \begin{pmatrix} 1 & 2 \\ 0 & 6 \\ -2 & 3 \end{pmatrix} &
    F &= \begin{pmatrix} 1 & -2 & 4 \end{pmatrix} \\
    G &= \begin{pmatrix} 4 & 2 & 3 \\ -2 & 6 & 0 \\ 0 & 7 & 1 \end{pmatrix} &
    H &= \begin{pmatrix} 1 & 0 & 1 \\ 5 & 2 & -2 \\ 2 & -3 & 4 \end{pmatrix}
\end{align*} $$

Calculate the following where possible:

(a) &emsp; $A + B$

(b) &emsp; $B + C$

(c) &emsp; $A^\mathsf{T}$

(d) &emsp; $C^\mathsf{T}$

(e) &emsp; $3B - A$

(f) &emsp; $(F^\mathsf{T})^\mathsf{T}$

(g) &emsp; $A^\mathsf{T} + B^\mathsf{T}$

(h) &emsp; $(A + B)^\mathsf{T}$

```



EXERCISE 3 – PROPOSITIONAL LOGIC (1)
1. Which of the following are propositions?
a) 5  6
b) (3 + 6 − 2) = 10
c) Will you go out?
d) Seven is a prime number.
e) Pigs can fly.
f) The Greeks had a word for it.
2. Given the propositions:
i.
p: It is cold.
q: It is raining.
Write down a simple sentence for each of the following:
(a)  p
(b) p  q
(c) p q
(d) q  p
(e)  p  q.
ii.
p: It is snowing.
q: The street is slippery.
r: My car has snow tyres.
Formulate each of the following symbolic expressions in words;
(a) p q (b) q r
(c)  p q (d)  q r
(e) (p q)  r (f)  ( q)
(g)  (p q) (h)  ( p q).
54
3. Let p, q, and r be propositions. If p is false, q is true and r is false, determine the
truth values of the following compound propositions.
(a) p  q (b)  p   q
(c) (p q)   r (d) (p  q)  (  p   q)
(e) [(¬𝑝 ∧ ¬𝑞) ∨ 𝑟] ∧ [(¬𝑞 ∨ ¬𝑝) ∧ ¬𝑟]
4. Construct truth tables for the following symbolic expressions.
(a)  p q (b)  (p  q)
(c) (p q) (d)  (p  r)   ( p  q)
(e) (p q)  ( p q)  (p  q)  ( p  q). (f) ((p q) (q r))  (p r)
(g)  (p q)  ( p  q).
5. Identify all atomic propositions in the following sentences, symbolize them using
letters p, q, r, etc. and convert them into symbolic propositional logic.
(a) Joseph is in the gym, and Joseph likes sport.
(b) Maria has a good car but she is a not good driver.
(c) x  A or x  B.
(d) x  A or x  B.
(e) The team is happy only when they win the race.
(f) I’ll work tonight, or I’ll stay in and watch television.
6. Using the propositions
p: Logic is easy.
q: There is a logic question.
r: I pass the exam.
Symbolise the following expressions and construct truth tables for the propositions.
(a) If logic is easy then I pass the exam.
(b) If I pass the exam then logic is easy.
(c) I fail the exam if logic is difficult.
(d) Absence of a logic question means I pass the exam.
(e) If logic is difficult but there is no logic question, then I pass the exam.
(f) Logic is difficult. I pass the exam if there is no logic question.
(g) Either logic is easy and I pass the exam, or logic is difficult and I fail the exam.
(h) If logic is easy, then if there is a logic question I pass the exam.
(i) If logic is difficult then I pass the exam if there is no logic question.
(j) If I fail the exam, then there is a logic question and logic is difficult.
55
7. 8. 9. 10. 11. 12. Establish whether each of the following logical expressions is a tautology, a
contradiction or a contingency using truth tables.
(a) (p  q)  (p  q) (b)  (p  q)  ( p   q)
(c) (p  q)  (p  q) (d) [ p  (p  q)]   q
(e) [(p  q)  p]  q (f) (p  q)  (p   q).
(g) p  q  (p   q) (h) [(p  q)  r]  [p  (q  r)] .
Use truth tables to demonstrate the logical equivalence of the following.
(a) p  (p  q)  p (b) (p  q)   p   q
(c) (p  q)  r  (p  r)  (q  r) (d) p  (q  r)  (p  q )  (p  r )
Write the converse, inverse and contrapositive for the following:
(a) If it is cold, then it will snow.
(b) If you don’t practice, you will never learn maths.
Determine the validity of the arguments.
(a) p  q, q |= p (b) p  q,  q |= p.
Use the laws of propositional logic to simplify the following expressions.
(a)  ( p   q) (b)  (p   q)
(c)  [ p  (p   q)] (d) (p  q )  (q   q)
(e) p  (p   q) (f) p  (p  q).
The following are some of the rules of inference. Show their validity by using truth
tables.
(a) P, Q |= P  Q (Combination law).
(b) P  Q |= Q (Simplification law).
(c) P, P  Q |= Q (Detachment law, or Modus ponens - method of affirming).
(d)  Q, P Q |= P (Contrapositive law or Modus tollens −method of denying).
(e) P  Q, Q  P |= P  Q (Equivalence introduction).
13. Write a proof that the sum of two even integers is even.
14. Write a proof that if n is even, then 𝑛2 is divisible by 4.
15. Convert (¬(𝑃 ∨ 𝐹) ∧ (¬𝑄 ∧ 𝑇)) ∨ 𝑃 to set notation, using sets A and B.
16. Convert (𝐴𝑐 ∪ 𝜑) ∩ (𝐵 ∪ 𝐶)𝑐 = 𝐴𝑐 ∩ 𝐵𝑐 ∩ 𝐶𝑐 to logical notation, using logical
variables P, Q, and R.
17. Verify the logical equivalence 𝑃 ∨ (¬𝑃 ∧ 𝑄) ≡ 𝑃 ∨ 𝑄
56



EXERCISE 4 – PREDICATE LOGIC (2)
1. 2. 3. 4. 5. 6. Identify the following expressions as a proposition or a predicate. In the case of a
predicate indicate the object and the predicate for each expression:
a. John goes to university.
b. She has a cat.
c. d. Most computer users like the Internet.
x is an even number greater than 10.
Express the following statements in predicate logic. The universe of discourse is the
set of all persons.
1. 2. 3. If Mary likes Steve, and Steve likes Jane, then Mary likes Jane.
John is very busy, but Gary is not.
I know you, but you don’t know me.
Convert each of the following statements into universally quantified propositions in
symbolic form, negate them and then express the negations in words.
(a) All blue cars are slow.
Let C( x) = x is a car. B( x) = x is blue. S( x) = x is slow.
(b) Every computing student does maths.
Let C( x) = x is a computing student. M(x) = x is Student does maths.
(c) Each module in the course has twenty credits.
Let C( x) = x is a module on the course. T(x) = x has twenty credits.
Determine the logical value of the following expressions if 𝑥 = 2and 𝑦 = 10.
(a) ((x = 3) and (y  9) or (y  4)).
(b) (not ((x = 3) and (y  4))).
Assume that x, y are real numbers and let P(x,y) denote the predicate x + y = 0.
Express each of the following expressions in words and evaluate the truth value.
(g)  x (  y ( P( x y) ) ).
(h)  x (  y ( P( x y) ) ).
In the following, x is a number, c is a character and s and t are strings. Define the
predicate, S = starts (x, y) for parts (b)and (c). Express the following sentences in
predicate logic.
(a) x is either less than two or greater than five but less than ten. However, x is not
seven.
(b) If s starts with c then t starts with c.
(c) s starts with the same character as t.
66
7. 8. 9. 10. Let Cars = set of cars. R( x) : x is red. F( x) : x is fast. C( x) : x is a car.
Express each of the following propositions in words.
Note that in the following, ‘:’ means ‘’.
(a)  x  Cars  F( x)
(b)  x  Cars  ( R( x) → F( x) )
(c)  x  Cars  F( x)
(d)  x  Cars  ( R( x)   F( x) )
(e)  x  Cars  ( R( x) → F( x) )
(f)  x  Cars  ( F( x) → R( x) )
(g)  x  Cars  ( F( x)   R( x) )
(h)  x  Cars  (  R( x)  F( x) ).
Evaluate and give an interpretation of each of the following assertions.
(a)  x  ℝ  (  y  R  ( x.y = 1) )
(b)  x  ℝ  (  y  R  ( x + y = 0) )
(c)  x  N  (  y  N  ( x.y = 1) )
(d)  x  N  (  y  N  ( x + y = 0) )
(e)  x  ℤ  (  y  Z  ( x.y = 1) )
(f)  x  ℤ  (  y  Z  ( x + y = 0) ).
If S is the set of students in a class and the following predicates are defined,
P(x) : x is sitting the exam.
Q(x) : x has passed the continuous assessment.
Give an English interpretation of the following:
(a)  x  S . P(x)  Q(x).
(b)  x  S  (P(x)   Q(x)).
(c) Using the laws of predicate logic show that the expressions in (a) and (b) are
equivalent.
(d) Give a formal representation of: ‘there is at least one student not sitting the exam
who has passed the continuous assessment.
(e) Give in words an interpretation of the formal expression:
 x  S . P(x)  Q(x).
For sets A and B drawn from some Universal set, U, the following predicates are
defined:
contained (A, B) : A  B.
equal (A, B) is : A = B
Express in English and decide which are always true. Give examples for those
which are false.
(a) (contained (A, B)  contained (B, C))  contained (A, C)
(b) (contained (A, B)  contained (B, A))  equal (A, B)
(c) (contained (A, B)   ( equal (A, B)))  contained (B, A).
67
11. Let P be the set of people. The following predicates are defined:
x, y  P.
wife (x, y) : x is y’s wife.
male(x) : x is male.
brother (x, y) : x and y are brothers.
child (x) : x is a child.
female (x) : x is female.
parents(x, y, z) : x and y are parents of z.
i. Express in English:
(a)  x  P.  y P. brother (x, y)  male (x).
(b) wife (Susan, John)   x  P. child(x, Susan)  child (x, John).
ii. Express in formal notation:
(a) If x is y’s wife then x is female and y is male.
(b) Susan is John’s wife, but John has at least one child who is not Susan’s.
(c) All of Mike and Nicky’s children are boys.
(d) One of a person’s parents is male and the other is female.

Translate the statement ‘Everyone here speaks English and French’ into predicate logic in
two ways. The Domain is supposed to be a group of people.
Let E(x): x speaks English, F(x): x speaks French.
Then in predicate logic this is \forall  x . (E(x)  F(x)),
or simply \forall  x . (E  F) \equiv \forall  x . E  \forall  x . F, using Universal quantifiers across
conjunction.
i.e. Everyone here speaks English and French \equiv Everyone here speaks English and
Everyone here speaks French.
64


Example 16
Find the truth set for the predicate:
S(x) : ( x − 3) ( x + 2) ( x − 1) = 0, x\in  N.
Solution:
The truth set is A=1, 3, which is a subset of N. Notice that −2 is not an element of the
truth set because it does not belong to the domain N.
Example 17
Let A={1, 2, 3, 4,5}. Determine the truth set of each of the following statements:
a) (\exists  x\in  A)(x + 3 = 10 )
b) (\forall x\in  A)(x + 3 < 10 )
c) (\exists  x\in  A)(x + 3 <5 )
d) (\forall x\in  A)(x + 3 ≤ 7 )
Solution:
a) False. 𝜑 ( For no number in A is a solution to x + 3 = 10).
b) True. A ( for every number in A satisfies x + 3 < 10).
c) True. {1}.
d) False. 𝜑.



