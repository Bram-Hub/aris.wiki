[Here](https://github.com/Bram-Hub/LEGUP/wiki/Implementing-Rule-Tests) is a tutorial for creating tests.

These are the existing test docs:

## 1. Test: `test_andelim`
```text
1 | A & B & C & D
2 | E | F
  | ---
3 | A ; AndElim, [1]
4 | E ; AndElim, [1] (Invalid: E is not part of the conjunction)
5 | A ; AndElim, [1, 1] (Invalid: Duplicate dependencies)
6 | A ; AndElim, [2] (Invalid: E | F is not a conjunction)
```

## 2. Test: `test_contelim`
```text
1 | _|_
2 | A & B
  | ---
3 | forall x x & ~x ; ContradictionElim, [1]
4 | Q ; ContradictionElim, [2] (Invalid: A & B is not a contradiction)
```

## 3. Test: `test_orintro`
```text
1 | A
  | ---
2 | A | B | C ; OrIntro, [1]
3 | P | Q ; OrIntro, [1] (Invalid: P | Q does not include A)
4 | P & Q ; OrIntro, [1] (Invalid: Conclusion is a conjunction, not a disjunction)
```

## 4. Test: `test_reiteration`
```text
1 | A
  | ---
2 | A ; Reiteration, [1]
3 | B ; Reiteration, [1] (Invalid: B does not match A)
```

## 5. Test: `test_andintro`
```text
1 | A
2 | B
3 | C
  | ---
4 | A & B ; AndIntro, [1, 2]
5 | A & B ; AndIntro, [1, 2, 3] (Invalid: Extra dependency C)
6 | A & B ; AndIntro, [1] (Invalid: Missing dependency B)
7 | A & A ; AndIntro, [1]
```

## 6. Test: `test_contradictionintro`
```text
1  | A
2  | ~A
3  | ~~A
4  | B
   | ---
5  | _|_ ; ContradictionIntro, [1, 2]
6  | _|_ ; ContradictionIntro, [2, 3]
7  | _|_ ; ContradictionIntro, [1, 3] (Invalid: A and ~~A do not contradict)
8  | _|_ ; ContradictionIntro, [1, 4] (Invalid: A and B do not contradict)
9  | Q(E, D) ; ContradictionIntro, [1, 2] (Invalid: Incorrect conclusion type)
10 | _|_ ; ContradictionIntro, [2, 1]
```

## 7. Test: `test_notelim`
```text
1 | ~~A
2 | ~~(A & B)
3 | ~A
4 | A
  | ---
5 | A ; NotElim, [1]
6 | A & B ; NotElim, [2]
7 | A ; NotElim, [3] (Invalid: Negated A contradicts itself)
8 | A ; NotElim, [4] (Invalid: Not a double negation)
9 | B ; NotElim, [2] (Invalid: Conclusion not part of double negation structure)
```

## 8. Test: `test_impelim`
```text
1  | P
2  | P -> Q
3  | Q
4  | A
5  | A -> A
   | ---
6  | Q ; ImpElim, [1, 2]
7  | Q ; ImpElim, [2, 1]
8  | B ; ImpElim, [1, 2] (Invalid: Conclusion does not follow)
9  | P ; ImpElim, [3, 2] (Invalid: P is the antecedent, not the conclusion)
10 | P ; ImpElim, [2, 3] (Invalid: Incorrect order of dependencies)
11 | B ; ImpElim, [3, 4] (Invalid: A does not imply B)
12 | Q ; ImpElim, [2, 4] (Invalid: A is not related to P -> Q)
13 | A ; ImpElim, [4, 5]
14 | Q ; ImpElim, [2, 1]
```

## 9. Test: `test_biconelim`
```text
1  | A <-> B <-> C
2  | A
   | ---
3  | B <-> C ; BiconditionalElim, [1, 2]
4  | C <-> B ; BiconditionalElim, [1, 2] (Invalid: Commutativity of biconditional not directly supported)
5  | D <-> B ; BiconditionalElim, [1, 2] (Invalid: D is not part of the biconditional)
   | ---
   | Subproof:
   |   6 | D
   |     | ---
   |   7 | A <-> B ; BiconditionalElim, [1, 6] (Invalid: D not part of dependencies)
8  | B ; BiconditionalElim, [1, 2]
9  | B ; BiconditionalElim, [9, 2]
10 | A <-> C <-> D ; BiconditionalElim, [10, 12]
11 | C ; BiconditionalElim, [1, 9]
12 | B <-> C ; BiconditionalElim, [2, 1]
```

## 10. Test: `test_impintro`
```text
1 | A
2 | B
  | ---
  | Subproof:
  |   3 | A
  |     | ---
  |   4 | B ; Reiteration, [2]
5 | A -> B ; ImpIntro, [Subproof: 3-4]
  | ---
  | Subproof:
  |   6 | A
  |     | ---
  |   7 | A ; Reiteration, [1]
8 | A -> A ; ImpIntro, [Subproof: 6-7]
9 | B -> A ; ImpIntro, [Subproof: 3-4] (Invalid: Premises do not lead to `B -> A`)
```

## 11. Test: `test_notintro`
```text
1 | A -> _|_
  | ---
  | Subproof:
  |   2 | A
  |     | ---
  |   3 | _|_ ; ImpElim, [1, 2]
4 | ~A ; NotIntro, [Subproof: 2-3]
5 | ~B ; NotIntro, [Subproof: 2-3] (Invalid: Subproof assumes `A`, not `B`)
```

## 12. Test: `test_orelim`
```text
1  | A | B
   | ---
   | Subproof:
   |   2 | A
   |     | ---
   |   3 | C ; Reiteration
   | ---
   | Subproof:
   |   4 | B
   |     | ---
   |   5 | C ; Reiteration
   | ---
   | Subproof:
   |   6 | B
   |     | ---
   |   7 | D ; Reiteration
8  | C ; OrElim, [1, Subproof: 2-3, Subproof: 4-5]
9  | D ; OrElim, [1, Subproof: 2-3, Subproof: 4-5] (Invalid: Subproofs do not establish `D`)
10 | C ; OrElim, [1, Subproof: 2-3, Subproof: 6-7] (Invalid: Inconsistent conclusion from subproofs)
```

## 13. Test: `test_biconintro`
```text
1  | P -> Q
2  | Q -> R
3  | Q -> P
4  | R -> Q
5  | R -> P
6  | A -> A
7  | A <-> A ; BiconditionalIntro, [6]
8  | P <-> Q <-> R ; BiconditionalIntro, [1, 2, 3, 4] (Invalid: Requires transitivity clarification)
9  | P <-> Q <-> R ; BiconditionalIntro, [1, 2, 5] (Invalid: Requires consistent dependency reasoning)
   | ---
   | Subproof:
   |   10 | B
11 | B <-> B ; BiconditionalIntro, [Subproof: 10]
12 | P <-> Q <-> R <-> S ; BiconditionalIntro, [1, 2, 3, 4] (Invalid: Dependency chain exceeds justification)
13 | P <-> Q <-> R <-> S ; BiconditionalIntro, [1, 2, 5] (Invalid: Dependency mismatch)
   | ---
   | Subproof:
   |   14 | A
   |   15 | B ; Reiteration
   |   16 | C ; Reiteration
   | ---
   | Subproof:
   |   17 | B
   |   18 | A ; Reiteration
   |   19 | C ; Reiteration
20 | A <-> B ; BiconditionalIntro, [Subproofs: 14-16, 17-19]
21 | A <-> C ; BiconditionalIntro, [Subproofs: 14-16, 17-19] (Invalid: Requires disambiguation in dependencies)
   | ---
   | Subproof:
   |   22 | P
   |   23 | Q ; Reiteration
24 | P <-> Q ; BiconditionalIntro, [3, Subproof: 22-23]
```

## 14. Test: `test_equivintro`
```text
1  | P -> Q
2  | Q -> R
3  | Q -> P
4  | R -> Q
5  | R -> P
6  | A -> A
7  | A === A === A === A === A ; EquivalenceIntro, [6]
8  | P === Q === R ; EquivalenceIntro, [1, 2, 3, 4] (Invalid: Requires transitivity justification)
9  | P === Q === R ; EquivalenceIntro, [1, 2, 5] (Invalid: Dependency mismatch for `R -> P`)
   | ---
   | Subproof:
   |   10 | B
11 | B === B === B ; EquivalenceIntro, [Subproof: 10]
12 | P === Q === R === S ; EquivalenceIntro, [1, 2, 3, 4] (Invalid: Requires dependency justification)
13 | P === Q === R === S ; EquivalenceIntro, [1, 2, 5] (Invalid: Dependency mismatch)
   | ---
   | Subproof:
   |   14 | A
   |   15 | B ; Reiteration
   |   16 | C ; Reiteration
   | ---
   | Subproof:
   |   17 | B
   |   18 | A ; Reiteration
   |   19 | C ; Reiteration
20 | A === B ; EquivalenceIntro, [Subproofs: 14-16, 17-19]
21 | A === C ; EquivalenceIntro, [Subproofs: 14-16, 17-19] (Invalid: Requires clarification of relationships between `B` and `C`)
   | ---
   | Subproof:
   |   22 | P
   |   23 | Q ; Reiteration
24 | P === Q ; EquivalenceIntro, [3, Subproof: 22-23]
```

## 15. Test: `test_equivelim`
```text
1 | A === B === C
2 | A
  | ---
3 | B ; EquivalenceElim, [1, 2]
4 | C ; EquivalenceElim, [1, 2]
5 | A ; EquivalenceElim, [1, 4]
6 | D ; EquivalenceElim, [1, 4] (Invalid: D not part of equivalence)
7 | A ; EquivalenceElim, [1, 6] (Invalid: Dependency invalid)
8 | B ; EquivalenceElim, [2, 1]
```

## 16. Test: `test_forallelim`
```text
1 | forall x p(x)
  | ---
2 | p(a) ; ForallElim, [1]
3 | q(x) ; ForallElim, [1] (Invalid: q(x) is not part of p(x))
4 | p(A & B & C & D) ; ForallElim, [1]
```

## 17. Test: `test_forallintro`
```text
1  | forall x p(x)
2  | forall x q(x)
3  | r(c)
   | ---
   | Subproof:
   |   4  | p(a) ; ForallElim, [1]
   |   5  | q(a) ; ForallElim, [2]
   |   6  | p(a) & q(a) ; AndIntro, [4, 5]
7  | forall y (p(y) & q(y)) ; ForallIntro, [Subproof: 4-6]
8  | forall y (p(a) & q(y)) ; ForallIntro, [Subproof: 4-6] (Invalid: Dependency mismatch for `p(a)`)
   | ---
   | Subproof:
   |   9  | r(c) ; Reiteration, [3]
10 | forall y r(y) ; ForallIntro, [Subproof: 9]
   | ---
   | Subproof:
   |   11 | ---
   |      | Subproof:
   |      |   12 | ---
   |      |      | Subproof:
   |      |      |   13 | s(a, b) ; Reiteration
   |      |      | ---
   |      |   14 | forall y s(a, y) ; ForallIntro, [Subproof: 13]
   |      | ---
   |   15 | forall x (forall y s(x, y)) ; ForallIntro, [Subproof: 12]
16 | forall x (forall y s(x, y)) ; ForallIntro, [Subproof: 11]
   | ---
   | Subproof:
   |   17 | a
   |   18 | a ; Reiteration, [17]
19 | forall x x ; ForallIntro, [Subproof: 17-18]
```

## 18. Test: `test_existsintro`
```
1  | p(a)
2  | p(b) & p(b) ; Reiteration
3  | exists x p(x) ; ExistsIntro, [1]
4  | exists x p(a) ; ExistsIntro, [1] (Invalid: x must generalize beyond a specific `a`)
5  | exists x p(b) ; ExistsIntro, [1] (Invalid: Dependency mismatch; `p(b)` not derived from `p(a)`)
6  | exists x (p(x) & p(x)) ; ExistsIntro, [2]
7  | exists x (p(b) & p(x)) ; ExistsIntro, [2] (Invalid: x cannot generalize specific constants `b`)
8  | exists x (p(x) & p(b)) ; ExistsIntro, [2]
9  | exists x (p(b) & p(b)) ; ExistsIntro, [2]
10 | exists x (p(y) & p(b)) ; ExistsIntro, [2] (Invalid: y not in scope of justification)
11 | exists x (p(a) & p(b)) ; ExistsIntro, [2] (Invalid: Specific a not valid for general x)
12 | exists x (p(y) & p(x)) ; ExistsIntro, [2] (Invalid: Free variables y and x in generalization)
```

## 19. Test: `test_existselim`
```text
1  | exists x p(x)
2  | p(a) → q(a)
3  | forall b (p(b) → r(b))
4  | --- Subproof:
5  |   p(a)
6  |   q(a) ; ImpElim, [2, 5]
7  |   p(a) → r(a) ; ForallElim, [3]
8  |   r(a) ; ImpElim, [7, 5]
9  |   exists x q(x) ; ExistsIntro, [6]
10 |   exists x r(x) ; ExistsIntro, [8]
11 | exists x q(x) ; ExistsElim, [1, 4]
12 | exists x r(x) ; ExistsElim, [1, 4]
13 | r(a) ; ExistsElim, [1, 4]

14 | forall y (man(y) → mortal(y))
15 | exists x man(x)
16 | --- Subproof:
17 |   man(socrates)
18 |   man(socrates) → mortal(socrates) ; ForallElim, [14]
19 |   mortal(socrates) ; ImpElim, [17, 18]
20 |   exists foo (mortal(foo)) ; ExistsIntro, [19]
21 | exists foo mortal(foo) ; ExistsElim, [15, 16]

22 | p(a) → r(a) ; ForallElim, [3]
23 | --- Subproof:
24 |   p(a)
25 |   r(a) ; ImpElim, [22, 24]
26 |   exists x r(x) ; ExistsIntro, [25]
27 | exists x r(x) ; ExistsElim, [1, 23]

28 | forall c (forall d (p(c) → s(d)))
29 | --- Subproof:
30 |   p(a)
31 |   forall d (p(a) → s(d)) ; ForallElim, [28]
32 |   p(a) → s(foo) ; ForallElim, [31]
33 |   s(foo) ; ImpElim, [30, 32]
34 | s(foo) ; ExistsElim, [1, 29]
```

## 20. Test: `test_commutation_bool`
```text
1 | (A & B & C) | (P & Q & R & S)
2 | (a <-> b <-> c <-> d) === (bar -> quux)
  | ---
3 | (Q & R & S & P) | (C & A & B) ; Commutation, [1]
4 | (A & B & C) | (P & Q & R & S) ; Commutation, [1]
5 | (A & B & C) & (P & Q & R & S) ; Commutation, [1] (Invalid: | operator replaced with &)
6 | (a <-> b <-> c <-> d) === (bar -> quux) ; Commutation, [2]
7 | (d <-> a <-> b <-> c) === (bar -> quux) ; Commutation, [2] (Invalid: Biconditional Commutation used)
8 | (bar -> quux) === (d <-> a <-> b <-> c) ; Commutation, [2] (Invalid: Reverse applied)
9 | (a <-> b <-> c <-> d) === (quux -> bar) ; Commutation, [2] (Invalid: Conditional commutation does not work)
```

## 21. Test: `test_commutation_bicon`
```text
1 | (A & B & C) | (P & Q & R & S)
2 | (a <-> b <-> c <-> d) === (bar -> quux)
  | ---
3 | (Q & R & S & P) | (C & A & B) ; BiconditionalCommutation, [1] (Invalid: Boolean Commutation used)
4 | (A & B & C) | (P & Q & R & S) ; BiconditionalCommutation, [1]
5 | (A & B & C) & (P & Q & R & S) ; BiconditionalCommutation, [1] (Invalid: | replaced with &)
6 | (a <-> b <-> c <-> d) === (bar -> quux) ; BiconditionalCommutation, [2]
7 | (d <-> a <-> b <-> c) === (bar -> quux) ; BiconditionalCommutation, [2]
8 | (bar -> quux) === (d <-> a <-> b <-> c) ; BiconditionalCommutation, [2] (Invalid: Reverse applied)
9 | (a <-> b <-> c <-> d) === (quux -> bar) ; BiconditionalCommutation, [2] (Invalid: Conditional commutation does not work)
```

## 22. Test: `test_association_bool`
```text
1 | (A & B & C) | (P & Q & R & S) | (U <-> V <-> W)
  | ---
2 | (A & (B & C)) | ((((P & Q) & (R & S)) | (U <-> V <-> W))) ; Association, [1]
3 | (A & B & C) | (P & Q & R & S) | (U | V | W) ; Association, [1] (Invalid: <-> replaced with |)
```

## 23. Test: `test_association_bicon`
```text
1 | (A & B & C) | (P & Q & R & S) | (U <-> V <-> W)
  | ---
2 | (A ∧ B ∧ C) ∨ (P ∧ Q ∧ R ∧ S) ∨ ((U ↔ V) ↔ W) ; BiconditionalAssociation, [1]
3 | (A & (B & C)) | ((((P & Q) & (R & S)) | (U <-> V <-> W))) ; BiconditionalAssociation, [1] (Invalid: Boolean Association used)
```

## 24. Test: `test_demorgan`
```text
1  | ~(A & B)
2  | ~(A | B)
3  | ~(A | B | C)
4  | ~~(A | B)
5  | ~(~(A & B) | ~(C | D))
6  | ~~~~~~~~~~~~~~~~(A & B)
   | ---
7  | ~A | ~B ; DeMorgan, [1]
8  | ~(A | B) ; DeMorgan, [1] (Invalid: Conclusion does not follow)
9  | ~(~A & ~B) ; DeMorgan, [1] (Invalid: Logical form mismatch)
10 | ~(~A | ~B) ; DeMorgan, [1] (Invalid: Incorrect rule application)
11 | ~A & ~B ; DeMorgan, [2]
12 | ~(A & B) ; DeMorgan, [2] (Invalid: Logical mismatch)
13 | ~(~A | ~B) ; DeMorgan, [2] (Invalid: Logical form mismatch)
14 | ~(~A & ~B) ; DeMorgan, [2] (Invalid: Misapplied rule)
15 | ~A & ~B & ~C ; DeMorgan, [3]
16 | ~(A & B & C) ; DeMorgan, [3] (Invalid: Premise mismatch)
17 | ~A | ~B | ~C ; DeMorgan, [3] (Invalid: Misapplied De Morgan’s rule)
18 | ~~A | ~~B ; DeMorgan, [4]
19 | ~(~A & ~B) ; DeMorgan, [4]
20 | ~((~A | ~B) | ~(C | D)) ; DeMorgan, [5]
21 | ~(~(A & B) | (~C & ~D)) ; DeMorgan, [5]
22 | ~((~A | ~B) | (~C & ~D)) ; DeMorgan, [5]
23 | ~(~A | ~B) & ~(~C & ~D) ; DeMorgan, [5]
24 | (~~A & ~~B) & (~~C | ~~D) ; DeMorgan, [5]
25 | ~~(A & B) & ~~(C | D) ; DeMorgan, [5]
26 | ~~((A & B) & (C | D)) ; DeMorgan, [5]
27 | ~((A | B) | (C & D)) ; DeMorgan, [5] (Invalid: Incorrect logical form)
28 | ~~((A & B) | (C | D)) ; DeMorgan, [5] (Invalid: Misapplied rule)
29 | ~~~~~~~~~~~~~~~~A & ~~~~~~~~~~~~~~~~B ; DeMorgan, [6]
30 | ~~~~~~~~~~~~~~~~A | ~~~~~~~~~~~~~~~~B ; DeMorgan, [6] (Invalid: AND replaced with OR)
```

## 25. Test: `test_idempotence`
```text
1  | A & A
2  | A | A
3  | A & A & A & A & A
4  | (A | A) & (A | A)
5  | (A | A) & (B | B)
6  | (A | (A | A)) & ((B & B) | B)
7  | A & A & B
8  | (¬A | (¬B | (¬C | (¬A | ¬B)))) & D
9  | W | (¬X & (¬Y & (¬Z & (¬X & ¬Y))))
27 | (P | Q) & (P | R) & (P | Q)
29 | P ∧ R ∧ (P ∨ Q)
   | ---
10 | A ; Idempotence, [1]
11 | A ; Idempotence, [2]
12 | A ; Idempotence, [3]
13 | A ; Idempotence, [4]
14 | A & B ; Idempotence, [5]
15 | A ; Idempotence, [5] (Invalid: A not derivable from `(A | A) & (B | B)`)
16 | B ; Idempotence, [5] (Invalid: B not derivable from `(A | A) & (B | B)`)
17 | A | B ; Idempotence, [5] (Invalid: AND switched with OR)
18 | A & B ; Idempotence, [6]
19 | (A | A) & B ; Idempotence, [6]
20 | A & (B | B) ; Idempotence, [6]
21 | A ; Idempotence, [6] (Invalid: Conclusion does not follow premise)
22 | A ; Idempotence, [7] (Invalid: Conclusion does not follow premise)
23 | B ; Idempotence, [7] (Invalid: Conclusion does not follow premise)
24 | A & B ; Idempotence, [7]
25 | (¬A | ¬B | ¬C) & D ; Idempotence, [8]
26 | W | (¬X & ¬Y & ¬Z) ; Idempotence, [9]
28 | (P | Q) & (P | R) ; Idempotence, [27]
30 | P ∧ R ∧ Q ; Idempotence, [29] (Invalid: Simplification contradicts the logical structure)
```

## 26. Test: `test_doublenegation`
```text
1  | ~~A & A
2  | P & Q & ~~~~(~~R | S)
3  | ~P -> Q
   | ---
4  | A & A ; DoubleNegation, [1]
5  | A & ~~~~A ; DoubleNegation, [1]
6  | ~~P & Q & ~~~~(R | ~~~~S) ; DoubleNegation, [2]
7  | ~~P & Q & (R | ~~~~S) ; DoubleNegation, [2]
8  | P & Q & (R | S) ; DoubleNegation, [2]
9  | ~~~P -> ~~~~Q ; DoubleNegation, [3]
10 | ~A & A ; DoubleNegation, [1] (Invalid: Misapplied negation structure)
11 | ~~~~P -> ~~~Q ; DoubleNegation, [3] (Invalid: Misapplied negation structure)
```

## 27. Test: `test_distribution`
```text
1 | A & (B | C)
2 | (B & A) | (C & A)
  | ---
3 | (A & B) | (A & C) ; Distribution, [1]
4 | A & (B | C) ; Distribution, [2]
5 | (B | C) & A ; Distribution, [2]
6 | A | (B & C) ; Distribution, [2] (Invalid: Format mismatch)
```

## 28. Test: `test_complement`
```text
1  | A & ~A
2  | ~A & A
3  | A | ~A
4  | ~A | A
5  | ~(forall A A) | (forall B B)
6  | ~(forall A A) & (forall B B)
19 | (A -> A) & (B <-> B) & (C <-> ~C) & (~D <-> D)
32 | A & ~A & P
   | ---
7  | _|_ ; Complement, [1]
8  | ^|^ ; Complement, [1] (Invalid: Incorrect justification for ^|^)
9  | _|_ ; Complement, [2]
10 | ^|^ ; Complement, [2] (Invalid: Incorrect justification for ^|^)
11 | _|_ ; Complement, [3] (Invalid: A | ~A is a tautology, not a contradiction)
12 | ^|^ ; Complement, [3]
13 | _|_ ; Complement, [4] (Invalid: ~A | A is a tautology, not a contradiction)
14 | ^|^ ; Complement, [4]
15 | _|_ ; Complement, [5] (Invalid: ~(forall A A) | (forall B B) is not contradictory)
16 | ^|^ ; Complement, [5]
17 | _|_ ; Complement, [6]
18 | ^|^ ; Complement, [6] (Invalid: Complement justification is incorrect)
20 | ^|^ & ^|^ & _|_ & _|_ ; ConditionalComplement, [19] (Invalid: Misapplied rule)
21 | ^|^ & (B <-> B) & (C <-> ~C) & (~D <-> D) ; ConditionalComplement, [19]
22 | (A -> A) & ^|^ & (C <-> ~C) & (~D <-> D) ; ConditionalComplement, [19] (Invalid: Partial contradiction justification)
23 | (A -> A) & (B <-> B) & _|_ & (~D <-> D) ; ConditionalComplement, [19] (Invalid: Incomplete contradiction)
24 | (A -> A) & (B <-> B) & (C <-> ~C) & _|_ ; ConditionalComplement, [19] (Invalid: Misapplied rule)
25 | _|_ & _|_ & ^|^ & ^|^ ; ConditionalComplement, [19] (Invalid: Incorrect justification)
26 | ^|^ & ^|^ & _|_ & _|_ ; BiconditionalComplement, [19] (Invalid: Incorrect justification)
27 | ^|^ & (B <-> B) & (C <-> ~C) & (~D <-> D) ; BiconditionalComplement, [19]
28 | (A -> A) & ^|^ & (C <-> ~C) & (~D <-> D) ; BiconditionalComplement, [19]
29 | (A -> A) & (B <-> B) & _|_ & (~D <-> D) ; BiconditionalComplement, [19]
30 | (A -> A) & (B <-> B) & (C <-> ~C) & _|_ ; BiconditionalComplement, [19]
31 | _|_ & _|_ & ^|^ & ^|^ ; BiconditionalComplement, [19] (Invalid: Incorrect justification)
33 | _|_ & P ; Complement, [32]
34 | _|_ & P & X & F ; Complement, [32] (Invalid: Additional terms make justification incorrect)
```

## 29. Test: `test_identity`
```text
1  | A & ^|^
2  | ^|^ & A
3  | A | _|_
4  | _|_ | A
13 | (A -> _|_) & (^|^ -> B)
17 | (A <-> _|_) & (^|^ <-> B)
   | ---
5  | A ; Identity, [1]
6  | ^|^ ; Identity, [1] (Invalid: The presence of ^|^ in a conjunction does not make it the conclusion)
7  | A ; Identity, [2]
8  | ^|^ ; Identity, [2] (Invalid: Misapplied rule; ^|^ is not the conclusion)
9  | A ; Identity, [3]
10 | _|_ ; Identity, [3] (Invalid: A disjunction with _|_ does not justify it as a conclusion)
11 | A ; Identity, [4]
12 | _|_ ; Identity, [4] (Invalid: A disjunction with _|_ does not justify it as a conclusion)
14 | ~A & B ; ConditionalIdentity, [13]
15 | A & B ; ConditionalIdentity, [13] (Invalid: Conclusion does not follow)
16 | ~A & ~B ; ConditionalIdentity, [13] (Invalid: Conclusion does not follow)
18 | ~A & B ; ConditionalIdentity, [17]
19 | A & B ; ConditionalIdentity, [17] (Invalid: Conclusion does not follow)
```

## 30. Test: `test_annihilation`
```text
1  | A & _|_
2  | _|_ & A
3  | A | ^|^
4  | ^|^ | A
13 | (A -> ^|^) & (_|_ -> B)
15 | (A -> _|_)
   | ---
5  | _|_ ; Annihilation, [1]
6  | A ; Annihilation, [1] (Invalid: A cannot result from A & _|_)
7  | _|_ ; Annihilation, [2]
8  | A ; Annihilation, [2] (Invalid: A cannot result from _|_ & A)
9  | ^|^ ; Annihilation, [3]
10 | A ; Annihilation, [3] (Invalid: ^|^ | A does not justify A)
11 | ^|^ ; Annihilation, [4]
12 | A ; Annihilation, [4] (Invalid: ^|^ | A does not justify A)
14 | ^|^ & ^|^ ; ConditionalAnnihilation, [13]
16 | ^|^ ; ConditionalAnnihilation, [15] (Invalid: Conclusion does not follow)
```

## 31. Test: `test_inverse`
```text
1  | ~_|_
2  | ~^|^
3  | ~~_|_
4  | ~~^|^
   | ---
5  | _|_ ; Inverse, [1] (Invalid: Negation of _|_ is not a valid step)
6  | ^|^ ; Inverse, [1]
7  | ^|^ ; Inverse, [2]
8  | _|_ ; Inverse, [2] (Invalid: Negation of ^|^ does not lead to _|_)
9  | _|_ ; Inverse, [3]
10 | ^|^ ; Inverse, [3] (Invalid: Double negation of _|_ does not lead to ^|^)
11 | ^|^ ; Inverse, [4]
12 | _|_ ; Inverse, [4] (Invalid: Double negation of ^|^ does not lead to _|_)
```

## 32. Test: `test_absorption`
```text
1  | A & (A | B)
2  | A & (B | A)
3  | A | (A & B)
4  | A | (B & A)
5  | (A & B) | A
6  | (B & A) | A
7  | (A | B) & A
8  | (B | A) & A
9  | ((A | B) & A) & (((A | B) & A) | C)
   | ---
10 | A ; Absorption, [1]
11 | A ; Absorption, [2]
12 | A ; Absorption, [3]
13 | A ; Absorption, [4]
14 | A ; Absorption, [5]
15 | A ; Absorption, [6]
16 | A ; Absorption, [7]
17 | A ; Absorption, [8]
18 | A ; Absorption, [9]
```

## 33. Test: `test_reduction`
```text
1   | A & (~A | B)
2   | (~~A | B) & ~A
3   | (B & ~A) | A
4   | ~B | (A & ~~B)
6   | B & (C | (~C & ~A))
7   | A | (~A & (~~A | B))
8   | D | (~A & (~~A | B))
9   | P & M & (~P | Q)
10  | P | M | (~P & Q)
11  | ~P & (P | Q)
12  | P & M & (~(P & M) | Q)
13  | (forall A (A & B)) | (~(forall A (A & B)) & C)
14  | ¬A | (A & B) | ¬C | (C & D)
    | ---
1   | A & B ; Reduction, [1]
2   | ~A & B ; Reduction, [2]
3   | A | B ; Reduction, [3]
4   | ~B | A ; Reduction, [4]
6   | A ; Reduction, [1] (Invalid: Simplification of conjunction not supported)
7   | A | B ; Reduction, [2] (Invalid: Misapplied reduction)
8   | B ; Reduction, [3] (Invalid: Misapplied rule; disjunction is not simplified)
9   | B & A ; Reduction, [4] (Invalid: Conjunction not derived from disjunction)
10  | B & (C | ~A) ; Reduction, [6]
11  | B & (C & ~A) ; Reduction, [6] (Invalid: Simplification of disjunction to conjunction not supported)
12  | A | (~A & B) ; Reduction, [7]
13  | D | (~A & B) ; Reduction, [8]
14  | P & M & Q ; Reduction, [9]
15  | (P & M) | Q ; Reduction, [9] (Invalid: Incorrect simplification of conjunction to disjunction)
16  | P | M | Q ; Reduction, [10]
17  | (P | M) & Q ; Reduction, [10] (Invalid: Incorrect conjunction from disjunction)
18  | ~P & Q ; Reduction, [11]
19  | P & M & Q ; Reduction, [12]
20  | (forall A (A & B)) | C ; Reduction, [13]
21  | ¬A ∨ B ∨ ¬C ∨ D ; Reduction, [14]
```

## 34. Test: `test_adjacency`
```text
1  | (A & B) | (A & ~B)
2  | (A | B) & (A | ~B)
3  | (¬(P∧M) ∨ Q) ∧ ((P∧M) ∨ Q)
4  | (¬(P∧M) ∨ Q) ∧ (P ∨ Q)
5  | (A | B) & M & (A | ~B)
6  | M ∨ (P ∧ Q ∧ W) ∨ (P ∧ W ∧ ¬Q)
   | ---
1  | A ; Adjacency, [1]
2  | A ; Adjacency, [2]
3  | (B | A) & (A | ~B) ; Adjacency, [1]
4  | (~B & A) | (A & B) ; Adjacency, [2]
5  | B ; Adjacency, [1] (Invalid: Adjacency does not directly justify B)
6  | B ; Adjacency, [2] (Invalid: Misapplied rule)
7  | Q ; Adjacency, [3]
8  | Q ; Adjacency, [4] (Invalid: Misapplied adjacency)
9  | A & M ; Adjacency, [5]
10 | (P & W) | M ; Adjacency, [6]
```

## 35. Test: `test_resolution`
```text
1  | a1 | a2 | c
2  | b1 | b2 | ~c
3  | ~c
4  | c
5  | a1 & a2 & c
6  | (a1 & a2) | c
   | ---
1  | a1 | a2 | b1 | b2 ; Resolution, [1, 2]
2  | a1 | a2 ; Resolution, [1, 3]
3  | _|_ ; Resolution, [3, 4]
4  | a1 & a2 ; Resolution, [3, 6]
5  | a1 | a2 | c | b1 | b2 ; Resolution, [1, 2] (Invalid: Redundant result)
6  | a1 | a2 | b1 ; Resolution, [1, 2] (Invalid: Incorrect resolution)
7  | a1 | a2 ; Resolution, [5, 3] (Invalid: Misapplied resolution)
8  | a1 | a2 ; Resolution, [3, 5] (Invalid: Incorrect premises)
9  | a1 | a2 ; Resolution, [5, 5] (Invalid: Self-resolution does not simplify further)
10 | a1 | a2 | b1 | b2 | z | d | e | f ; Resolution, [1, 2] (Invalid: Unsupported resolution with extra literals)
```

## 36. Test: `test_truth_func_conseq`
```text
1  | _|_
2  | ^|^
3  | A
4  | ~~A
   | ---
1  | _|_ ; TruthFunctionalConsequence, [1]
2  | ^|^ ; TruthFunctionalConsequence, [1]
3  | A ; TruthFunctionalConsequence, [1]
4  | ~~~((A & ~B) | ~C) ; TruthFunctionalConsequence, [1]
5  | _|_ ; TruthFunctionalConsequence, [2] (Invalid: Does not follow from ^|^)
6  | ^|^ ; TruthFunctionalConsequence, [2]
7  | A ; TruthFunctionalConsequence, [2] (Invalid: Misapplied rule)
8  | ~~~((A & ~B) | ~C) ; TruthFunctionalConsequence, [2] (Invalid: Unsupported simplification)
9  | A ; TruthFunctionalConsequence, [3]
10 | B ; TruthFunctionalConsequence, [3] (Invalid: Does not follow from A)
11 | A | B ; TruthFunctionalConsequence, [3]
12 | A & B ; TruthFunctionalConsequence, [3] (Invalid: Incorrect conjunction derivation)
13 | A ; TruthFunctionalConsequence, [4]
14 | B ; TruthFunctionalConsequence, [4] (Invalid: B is not justified)
15 | A | B ; TruthFunctionalConsequence, [4]
16 | A & B ; TruthFunctionalConsequence, [4] (Invalid: Unsupported conjunction)
17 | B ; TruthFunctionalConsequence, [1, 4]
```

## 37. Test: `test_empty_rule`
```text
1  | A
   | ---
1  | A ; EmptyRule, [1] (Invalid: EmptyRule does not justify conclusions)
```

## 38. Test: `test_modus_tollens`
```text
1  | ~Q
2  | P -> Q
3  | P
4  | ~A
5  | A -> A
15 | P -> ~Q
16 | Q
19 | ~P -> Q
20 | ~Q
23 | ~P -> ~Q
24 | Q
   | ---
6  | ~P ; ModusTollens, [1, 2]
7  | ~P ; ModusTollens, [2, 1]
8  | ~B ; ModusTollens, [1, 2] (Invalid: Premise mismatch)
9  | P ; ModusTollens, [3, 2] (Invalid: Modus Tollens does not support this result)
10 | P ; ModusTollens, [2, 3] (Invalid: Incorrect application)
11 | B ; ModusTollens, [3, 4] (Invalid: Premise does not justify this conclusion)
12 | Q ; ModusTollens, [2, 4] (Invalid: Premise mismatch)
13 | ~A ; ModusTollens, [4, 5]
14 | ~P ; ModusTollens, [2, 1]
17 | ~P ; ModusTollens, [15, 16]
18 | ~P ; ModusTollens, [16, 15]
21 | P ; ModusTollens, [19, 20]
22 | P ; ModusTollens, [20, 19]
25 | P ; ModusTollens, [23, 24]
26 | P ; ModusTollens, [24, 23]
```

## 39. Test: `test_hypothetical_syllogism`
```text
1  | P -> Q
2  | Q -> R
3  | R -> S
4  | S -> T
5  | P
   | ---
6  | P -> R ; HypotheticalSyllogism, [1, 2]
7  | P -> R ; HypotheticalSyllogism, [2, 1]
8  | P ; HypotheticalSyllogism, [1, 2] (Invalid: Incorrect premise matching)
9  | P ; HypotheticalSyllogism, [3, 2] (Invalid: Incorrect premise matching)
10 | P ; HypotheticalSyllogism, [2, 5] (Invalid: Invalid premise use)
11 | B ; HypotheticalSyllogism, [3, 4] (Invalid: Unsupported premise result)
12 | R -> P ; HypotheticalSyllogism, [2, 4] (Invalid: Incorrect chaining)
13 | R -> T ; HypotheticalSyllogism, [3, 4]
14 | P -> T ; HypotheticalSyllogism, [6, 13]
```

## 40. Test: `test_disjunctive_syllogism`
```text
1  | ~Q
2  | P | Q
3  | ~P
4  | P
5  | ~P | Q
6  | P | ~Q
7  | Q
   | ---
8  | Q ; DisjunctiveSyllogism, [2, 3]
9  | P ; DisjunctiveSyllogism, [1, 2]
10 | P ; DisjunctiveSyllogism, [1, 3] (Invalid: Premises do not justify P)
11 | Q ; DisjunctiveSyllogism, [4, 5] (Invalid: Incorrect application)
12 | P ; DisjunctiveSyllogism, [6, 7]
```

## 41. Test: `test_constructive_dilemma`
```text
1  | P -> Q
2  | R -> S
3  | S -> T
4  | P | R
5  | R | S
   | ---
6  | Q | S ; ConstructiveDilemma, [1, 2, 4]
7  | Q | S ; ConstructiveDilemma, [2, 4, 1]
8  | S | T ; ConstructiveDilemma, [3, 2, 4] (Invalid: Incorrect premise chaining)
9  | P ; ConstructiveDilemma, [3, 2] (Invalid: Does not follow)
10 | P ; ConstructiveDilemma, [2, 5] (Invalid: Premises mismatch)
11 | B ; ConstructiveDilemma, [3, 4] (Invalid: Premises mismatch)
12 | R -> P ; ConstructiveDilemma, [2, 4] (Invalid: Premises mismatch)
13 | R -> T ; ConstructiveDilemma, [3, 4] (Invalid: Incorrect chaining)
```

## 42. Test: `test_destructive_dilemma`
```text
1  | ~R | ~S
2  | P -> R
3  | Q -> S
   | ---
4  | ~P | ~Q ; DestructiveDilemma, [1, 2, 3]
5  | ~Q | ~P ; DestructiveDilemma, [1, 2, 3]
6  | ~P | ~Q ; DestructiveDilemma, [1, 3, 2]
7  | ~Q | ~P ; DestructiveDilemma, [1, 3, 2]
8  | ~P | ~Q ; DestructiveDilemma, [2, 1, 3]
9  | ~Q | ~P ; DestructiveDilemma, [2, 1, 3]
10 | ~P | ~Q ; DestructiveDilemma, [2, 3, 1]
11 | ~Q | ~P ; DestructiveDilemma, [2, 3, 1]
12 | ~P | ~Q ; DestructiveDilemma, [3, 1, 2]
13 | ~Q | ~P ; DestructiveDilemma, [3, 1, 2]
14 | ~P | ~Q ; DestructiveDilemma, [3, 2, 1]
15 | ~Q | ~P ; DestructiveDilemma, [3, 2, 1]
16 | P | ~Q ; DestructiveDilemma, [1, 2, 3] (Invalid: Incorrect logical form)
17 | Q | ~P ; DestructiveDilemma, [1, 2, 3] (Invalid: Premises do not justify result)
18 | ~P ; DestructiveDilemma, [1, 2, 3] (Invalid: Misapplied destructive dilemma)
```

## 43. Test: `test_halfdemorgan`
```text
1  | ~(P | Q)
2  | ~(A | B) & C
3  | ~(J | K) & Z & ~(X | Y)
   | ---
4  | ~P ; HalfDeMorgan, [1]
5  | ~Q ; HalfDeMorgan, [1]
6  | ~A & C ; HalfDeMorgan, [2]
7  | ~A ; HalfDeMorgan, [2] (Invalid: Misapplied De Morgan’s law)
8  | ~B & C ; HalfDeMorgan, [2]
9  | ~(J | K) & Z & ~Y ; HalfDeMorgan, [3]
10 | ~J & ~Y ; HalfDeMorgan, [3] (Invalid: Incorrect decomposition)
11 | ~K & Z & ~X ; HalfDeMorgan, [3]
```

## 44. Test: `test_strengthen_antecedent`
```text
1  | P -> R
2  | (P | Q) -> R
   | ---
3  | (P & Q) -> R ; StrengthenAntecedent, [1]
4  | (Q & P) -> R ; StrengthenAntecedent, [1]
5  | P -> R ; StrengthenAntecedent, [2]
6  | Q -> R ; StrengthenAntecedent, [2]
7  | Q -> R ; StrengthenAntecedent, [1] (Invalid: Cannot strengthen unrelated antecedent)
8  | (P | Q | S) -> R ; StrengthenAntecedent, [2] (Invalid: Misapplied rule)
9  | S -> R ; StrengthenAntecedent, [2] (Invalid: Unsupported strengthening)
```

## 45. Test: `test_weaken_consequent`
```text
1  | P -> (Q & R)
2  | P -> Q
   | ---
3  | P -> Q ; WeakenConsequent, [1]
4  | P -> R ; WeakenConsequent, [1]
5  | P -> (Q | R) ; WeakenConsequent, [2]
6  | P -> (R | Q) ; WeakenConsequent, [2]
7  | R -> P ; WeakenConsequent, [1] (Invalid: Reverse implication not justified)
8  | P -> (Q & R) ; WeakenConsequent, [2] (Invalid: Cannot strengthen to conjunction)
9  | P -> (Z | R) ; WeakenConsequent, [2] (Invalid: Unsupported disjunction)
```

## 46. Test: `test_con_intro_negation`
```text
1  | ~P
2  | Q
   | ---
3  | P -> Q ; ConIntroNegation, [1]
4  | P -> Q ; ConIntroNegation, [2]
5  | ~P -> Q ; ConIntroNegation, [1] (Invalid: Incorrect logical form)
6  | P -> ~Q ; ConIntroNegation, [1] (Invalid: Misapplied rule)
7  | ~P -> Q ; ConIntroNegation, [2] (Invalid: Incorrect premises)
8  | P -> ~Q ; ConIntroNegation, [2] (Invalid: Unsupported negation introduction)
```

## 47. Test: `test_con_elim_negation`
```text
1  | ~(P -> Q)
2  | P -> Q
   | ---
3  | P ; ConElimNegation, [1]
4  | ~Q ; ConElimNegation, [1]
5  | ~P ; ConElimNegation, [1] (Invalid: Negation of implication does not justify ~P)
6  | Q ; ConElimNegation, [1] (Invalid: Misapplied rule)
7  | P ; ConElimNegation, [2] (Invalid: Premise mismatch)
8  | ~Q ; ConElimNegation, [2] (Invalid: Premise mismatch)
```

## 48. Test: `test_bicon_intro`
```text
1  | P
2  | Q
3  | ~P
4  | ~Q
   | ---
5  | P <-> Q ; BiconIntro, [1, 2]
6  | P <-> Q ; BiconIntro, [3, 4]
7  | ~P <-> ~Q ; BiconIntro, [3, 4]
8  | P <-> ~Q ; BiconIntro, [1, 2] (Invalid: Misapplied rule)
9  | ~P <-> Q ; BiconIntro, [1, 2] (Invalid: Premise mismatch)
10 | P <-> ~Q ; BiconIntro, [3, 4] (Invalid: Misapplied rule)
11 | ~P <-> Q ; BiconIntro, [3, 4] (Invalid: Premise mismatch)
```

## 49. Test: `test_bicon_intro_negation`
```text
1  | ~P
2  | Q
3  | P
4  | ~Q
   | ---
5  | ~(P <-> Q) ; BiconIntroNegation, [1, 2]
6  | ~(P <-> Q) ; BiconIntroNegation, [3, 4]
7  | P <-> Q ; BiconIntroNegation, [1, 2] (Invalid: Logical negation mismatch)
8  | P <-> Q ; BiconIntroNegation, [3, 4] (Invalid: Premise mismatch)
9  | ~(P <-> Q) ; BiconIntroNegation, [1, 4] (Invalid: Misapplied rule)
10 | ~(P <-> Q) ; BiconIntroNegation, [2, 3] (Invalid: Premises do not justify)
```

## 50. Test: `test_bicon_elim`
```text
1  | P <-> Q
2  | ~P
3  | ~Q
   | ---
4  | ~Q ; BiconElim, [1, 2]
5  | ~P ; BiconElim, [1, 3]
6  | Q ; BiconElim, [1, 2] (Invalid: Premise mismatch)
7  | P ; BiconElim, [1, 3] (Invalid: Logical mismatch)
8  | ~Q ; BiconElim, [1, 3] (Invalid: Duplicate justification)
9  | ~P ; BiconElim, [1, 2] (Invalid: Duplicate justification)
```

## 51. Test: `test_bicon_elim_negation`
```text
1  | ~(P <-> Q)
2  | P
3  | Q
   | ---
4  | ~Q ; BiconElimNegation, [1, 2]
5  | ~P ; BiconElimNegation, [1, 3]
6  | Q ; BiconElimNegation, [1, 2] (Invalid: Premises mismatch)
7  | P ; BiconElimNegation, [1, 3] (Invalid: Logical negation mismatch)
8  | ~Q ; BiconElimNegation, [1, 3] (Invalid: Duplicate justification)
9  | ~P ; BiconElimNegation, [1, 2] (Invalid: Duplicate justification)
```

## 52. Test: `test_exclusion`
```text
1  | ~(P & Q)
2  | P
3  | Q
4  | ~(P & ~Q)
5  | ~(~P & Q)
   | ---
6  | ~Q ; Exclusion, [1, 2]
7  | ~Q ; Exclusion, [2, 1]
8  | ~P ; Exclusion, [1, 3]
9  | ~P ; Exclusion, [3, 1]
10 | Q ; Exclusion, [4, 2]
11 | Q ; Exclusion, [2, 4]
12 | P ; Exclusion, [5, 3]
13 | P ; Exclusion, [3, 5]
```

## 53. Test: `test_excluded_middle`
```text
   | ---
1  | A | ~A ; ExcludedMiddle, []
2  | A | ~A ; ExcludedMiddle, [1] (Invalid: Redundant application)
3  | A & ~A ; ExcludedMiddle, [] (Invalid: Contradiction not part of excluded middle)
4  | _|_ | ~_|_ ; ExcludedMiddle, []
5  | ^|^ | ~^|^ ; ExcludedMiddle, []
6  | ^|^ | ~_|_ ; ExcludedMiddle, [] (Invalid: Mixed terms unsupported)
7  | P ; ExcludedMiddle, [] (Invalid: Excluded middle applies to disjunction, not single term)
8  | B ; ExcludedMiddle, [] (Invalid: Excluded middle applies to disjunction, not single term)
9  | R -> P ; ExcludedMiddle, [] (Invalid: Excluded middle not applicable to implications)
10 | R -> T ; ExcludedMiddle, [] (Invalid: Excluded middle not applicable to implications)
11 | (A & B & C & forall P P) | ~(A & B & C & forall P P) ; ExcludedMiddle, []
```

## 54. Test: `test_weak_induction`
```text
1  | ~LessThan(0,0)
2  | forall x (~LessThan(x,x) -> ~LessThan(s(x),s(x)))
3  | Equals(0,0)
4  | forall 0 (Equals(0,0) -> Equals(s(0),s(0)))
   | ---
5  | forall x ~LessThan(x,x) ; WeakInduction, [1, 2]
6  | forall x ~LessThan(x,x) ; WeakInduction, [2, 1]
7  | forall n ~LessThan(n,n) ; WeakInduction, [1, 2]
8  | forall x Equals(x,x) ; WeakInduction, [3, 4]
9  | forall x Equals(x,0) ; WeakInduction, [3, 4] (Invalid: Misapplied induction)
```

## 55. Test: `test_strong_induction`
```text
1  | forall n (forall x (LessThan(x, n) -> P(x)) -> P(n))
2  | forall n (forall x (LessThan(x, n) -> P(x,n)) -> P(n,n))
   | ---
3  | forall x P(x) ; StrongInduction, [1]
4  | forall n P(n) ; StrongInduction, [1]
5  | forall n P(n) ; StrongInduction, [2] (Invalid: Premise mismatch)
6  | forall x P(x,n) ; StrongInduction, [1] (Invalid: Incorrect logical form)
7  | forall x P(x,n) ; StrongInduction, [2] (Invalid: Incorrect logical form)
8  | forall a P(a) ; StrongInduction, [1]
```

## 56. Test: `test_bicon_contraposition`
```text
1  | A & (P <-> Q)
   | ---
2  | A & (P <-> Q) ; BiconditionalContraposition, [1]
3  | A & (~P <-> ~Q) ; BiconditionalContraposition, [1]
4  | A & (~Q <-> ~P) ; BiconditionalContraposition, [1] (Invalid: Misapplied contraposition)
```