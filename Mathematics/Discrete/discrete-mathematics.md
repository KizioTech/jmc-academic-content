---
id: mathematics.discrete.discrete-mathematics
title: Discrete Mathematics with Applications
subject: mathematics
topic: discrete
resource_type: notes
academic_level: undergraduate
author:
  name: JMC Academics
  type: editorial
status: published
language: en
tags: [discrete-mathematics, combinatorics, overview]
description: Overview of discrete mathematics and of the three chapters in this module, which cover counting techniques, the pigeonhole principle and recurrence relations.
order: 0
related:
  - mathematics.discrete.counting-techniques
  - mathematics.discrete.pigeonhole-principle
  - mathematics.discrete.recurrence-relations
---

## What is discrete mathematics?

> [!DEFINITION] Discrete mathematics
> Discrete mathematics is the branch of mathematics that studies countable and distinct objects, such as integers, finite sets and graphs, rather than continuous ones.

It has applications in many fields, including computer science, cryptography and logic. Discrete mathematics deals with concepts like:

- Sets and relations
- Functions and graphs
- Combinatorics (counting and arranging objects)
- Logic and proofs
- Algorithms and complexity

## What this module covers

This module focuses on **combinatorics**: counting and arranging objects, and reasoning about what a count guarantees.

## How this module is organised

1. **[Counting Techniques](counting-techniques.md).** The product and sum rules, permutations and combinations, binomial coefficients and Pascal's triangle, the multinomial theorem, the inclusion-exclusion principle, and counting with restrictions.
2. **[The Pigeonhole Principle](pigeonhole-principle.md).** The simplest, regular, extended and generalised forms of the principle, the average value theorem, and applications to existence proofs.
3. **[Recurrence Relations](recurrence-relations.md).** Formulating recurrences, and solving them by iteration, by the root (characteristic equation) method and with generating functions.

## Which tool should I use?

| If the question is... | Use | Chapter |
| :--- | :--- | :-: |
| How many ways can this be done? | Product rule, sum rule, permutations, combinations | 1 |
| Must two objects share a property? | The pigeonhole principle | 2 |
| How does the count for $n$ depend on the count for $n - 1$? | A recurrence relation | 3 |

The chapters connect. The number of arrangements of $n$ items, $n!$, appears in Chapter 1 as a counting result and in Chapter 3 as the solution of the recurrence $P(n) = n \cdot P(n-1)$. The birth-month example appears in Chapter 2 as a guarantee, and the same counting ideas from Chapter 1 sit underneath it.

## References

Levin O. (2019). Discrete Mathematics: An open Introduction, 3rd Edition. University of Northern Colorado. http://math.oscarlevin.com/

Keller M. T. & Trotter W. T. (2023). Applied Combinatorics. Libre Texts

Susanna S. Epp. (2010). Discrete Mathematics with Applications, 4th Edition. Brooks/Cole. DePaul University

Rosen K. H. (2019). Discrete Mathematics and Its Applications, 8th Edition. McGraw Hill

Hammack R. (n.d). Elements of Discrete Mathematics. Virginia Commonwealth University

Levin O. (2023). Discrete Mathematics. University of Northern Colorado. Libre Texts.
