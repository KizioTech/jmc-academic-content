---
id: mathematics.calculus.transcendental-functions
title: Transcendental Functions
subject: mathematics
topic: calculus
resource_type: notes
academic_level: undergraduate
author:
  name: JMC Academics
  type: editorial
status: published
language: en
tags: [transcendental-functions, calculus-ii, overview]
description: Overview of exponential, logarithmic, trigonometric and hyperbolic functions in calculus, and how the three chapters of this module fit together.
order: 0
related:
  - mathematics.calculus.exponential-and-logarithmic-functions
  - mathematics.calculus.trigonometric-functions
  - mathematics.calculus.hyperbolic-functions
---

## What is a transcendental function?

Many functions in calculus are built from polynomials using addition, subtraction, multiplication, division and roots. Examples are $x^2 + 1$, $\sqrt{x}$ and $\frac{x}{x+1}$. These are called **algebraic** functions.

> [!DEFINITION] Transcendental function
> A function $f$ is *transcendental* if it is not algebraic. That is, no nonzero polynomial $P(x, y)$ satisfies $P(x, f(x)) = 0$ for all $x$ in the domain of $f$.

This module studies the transcendental functions that appear most often in calculus.

## The four families

- **Exponential functions**, $f(x) = a^x$
- **Logarithmic functions**, $f(x) = \log_a x$
- **Trigonometric functions**, $\sin x$, $\cos x$, $\tan x$ and their inverses
- **Hyperbolic functions**, $\sinh x$, $\cosh x$, $\tanh x$ and their inverses

The families are closely connected. Exponential and logarithmic functions are inverses of each other. The hyperbolic functions are defined from $e^x$ and $e^{-x}$, and the inverse hyperbolic functions can be written using natural logarithms. The hyperbolic functions also have identities that look like those of the trigonometric functions.

## How this module is organised

1. **[Exponential and Logarithmic Functions](exponential-and-logarithmic-functions.md).** A review of the inverse relationship between $a^x$ and $\log_a x$, the change of base formula, logarithmic differentiation, and logarithmic integration.
2. **[Trigonometric Functions](trigonometric-functions.md).** Inverse trigonometric functions and their derivatives and integrals, reduction formulas, powers and products of trigonometric functions, and trigonometric substitutions.
3. **[Hyperbolic Functions](hyperbolic-functions.md).** Definitions and identities, derivatives and integrals, and the inverse hyperbolic functions with their derivatives and integrals.

## Where to start

The module assumes you know the derivatives and integrals of the six basic trigonometric functions from *Introduction to Calculus*.

Read the chapters in order if you can. Chapter 1 is used throughout, because the hyperbolic functions are built from exponentials and their inverses are logarithms. Chapter 3 is easiest to follow once you have seen the inverse trigonometric results in Chapter 2.

## Side by side: inverse trigonometric and inverse hyperbolic derivatives

The patterns in Chapters 2 and 3 are very similar, with a few changes of sign.

| Inverse trigonometric | Inverse hyperbolic |
| :--- | :--- |
| $\dfrac{d}{dx}\sin^{-1} u = \dfrac{1}{\sqrt{1 - u^2}}\dfrac{du}{dx}$ | $\dfrac{d}{dx}\sinh^{-1} u = \dfrac{1}{\sqrt{1 + u^2}}\dfrac{du}{dx}$ |
| $\dfrac{d}{dx}\cos^{-1} u = -\dfrac{1}{\sqrt{1 - u^2}}\dfrac{du}{dx}$ | $\dfrac{d}{dx}\cosh^{-1} u = \dfrac{1}{\sqrt{u^2 - 1}}\dfrac{du}{dx}$ |
| $\dfrac{d}{dx}\tan^{-1} u = \dfrac{1}{1 + u^2}\dfrac{du}{dx}$ | $\dfrac{d}{dx}\tanh^{-1} u = \dfrac{1}{1 - u^2}\dfrac{du}{dx}$ |

## References

Stewart, J. (2020). *Calculus: Early Transcendentals*. 9th Edition. Cengage Learning.

Anton, H., Bivens, I., & Davis, S. (2016). *Calculus: Early Transcendentals*. 11th Edition. Wiley.

Larson, R., & Edwards, B. H. (2018). *Calculus*. 11th Edition. Cengage Learning.
