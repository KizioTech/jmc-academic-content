---
id: mathematics.calculus.integration
title: "Integration"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Antiderivatives, the substitution rule and definite integrals, with fully worked examples."
order: 18
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.integration-exponential-logarithmic-and-trigonometric
  - mathematics.calculus.integration-inverse-trigonometric-and-hyperbolic
  - mathematics.calculus.integration-numerical-improper-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Introduction

Integration is one of two fundamental operations in calculus, the other one being differentiation. While differentiation deals with rate of change of a function, integration is concerned with the accumulation of quantities and reverse process of differentiation. The core idea is that integration allows us to find the area under a curve, the total change of a function over an interval, or the sum of infinitesimal quantities.

Integration plays a crucial role in solving problems involving trigonometric functions, inverse trigonometric functions, exponential functions, and logarithmic functions. In this chapter , just like differentiation, we will be centered on computing and finding integrals. We will also emphasize the connection between differentiation and integration, as well as the fundamental theorem of calculus, which links the two operations. There are two types of integrals that we will explicitly going to look at in this chapter namely: **indefinite integrals** and **definite integrals**. As it stands we can not do definite integrals, if we do not know what is all about with indefinite integrals. Owing to that, the first part of this chapter will cover indefinite integrals, which is defined as the limit of a sum of infinitesimal areas. The last part will cover definite integrals, on the other hand it represents a family of functions that differs by a constant, and is a reverse process of differentiation.

### Success Criteria

By the end of this chapter, you should be able to

- define the definite and indefinite integrals

- explain the relationship between integration and differentiation

- apply integration techniques

- evaluate definite integrals

- solve applied problems

## The Indefinite Integral

### Core Insights

#### Antiderivatives

> [!DEFINITION]
> Given a function $f(x)$, we seek a function $F(x)$ such that its derivative returns $f(x)$: $$F'(x) = f(x).$$ Such a function $F$ is called an **antiderivative** of $f$.

The process of finding antiderivatives is called *antidifferentiation* which is also referred to as *integration*, and the result is known as the **indefinite integral** of $f$.

#### Uniqueness of Antiderivatives

The following theorem follows directly from the definition of an antiderivative and the properties of differentiation.

> [!THEOREM] Uniqueness up to a Constant
> If $F(x)$ and $G(x)$ are both antiderivatives of the same function $f(x)$ on an interval $I$, then there exists a constant $C$ such that $$G(x) = F(x) + C$$ for all $x$ in $I$. In other words, any two antiderivatives of a function differ by at most a constant. This happens because the derivative of constant is 0 no matter the value. Hence, both $x^2 + 3 \text{ and } x^2+5$ have derivatives of $2x$. Therefore, the difference between the two antiderivatives of $2x$ above is just contants 3 and 4.

This theorem justifies why the general antiderivative is always written as $F(x) + C$. It reflects the fact that differentiation eliminates constants; hence the antiderivative is not a unique function but a *family* of functions, each differing by a constant.

#### Notation for the Indefinite Integral

The indefinite integral of a function $f(x)$ with respect to $x$ is written as $$\int f(x) \, dx = F(x) + C,$$ where $\int$ is the integral sign, $f(x)$ is the *integrand*, $dx$ indicates the variable of integration, and $C$ is an arbitrary constant called the **constant of integration**.

#### Basic Rules of Antiderivatives

The following rules are obtained by reversing the corresponding differentiation formulas.

> [!THEOREM]
> Below are the basic properties of antiderivatives.
>
> - $\displaystyle\int c \, dx = cx + C$, where $c$ is a constant
>
> - $\displaystyle\int x^n \, dx = \frac{x^{n+1}}{n+1} + C$, provided $n \neq -1$
>
> - $\displaystyle\int c \cdot f(x) \, dx = c \int f(x) \, dx$
>
> - $\displaystyle\int \bigl[f(x) \pm g(x)\bigr] \, dx 
>           = \int f(x) \, dx \pm \int g(x) \, dx$

### Worked Examples

> [!QUESTION]
> Find the antiderivative of the following functions:
>
> 1)  $f(x) = x^4$
>
> 2)  $f(x) = 3x^2 + 2$
>
> 3)  $f(x) = x^3 - \dfrac{1}{2}x$
>
> 4)  $f(x) = x - 4x^{\frac{1}{2}}$

> [!SOLUTION]
> 1)  $f(x) = x^4$  
>     Applying the Power Rule for integration, $$\int x^4 \, dx = \frac{x^{4+1}}{4+1} + C = \frac{x^5}{5} + C.$$
>
> 2)  $f(x) = 3x^2 + 2$  
>     Using the linearity of integration and the Power Rule, $$\int (3x^2 + 2) \, dx = 3 \cdot \frac{x^3}{3} + 2x + C = x^3 + 2x + C.$$
>
> 3)  $f(x) = x^3 - \dfrac{1}{2}x$  
>     Integrating term by term, $$\int \left(x^3 - \frac{1}{2}x\right) dx = \frac{x^4}{4} - \frac{1}{2} \cdot \frac{x^2}{2} + C = \frac{x^4}{4} - \frac{x^2}{4} + C.$$
>
> 4)  $f(x) = x - 4x^{\frac{1}{2}}$  
>     Applying the Power Rule to each term, $$\int \left(x - 4x^{\frac{1}{2}}\right) dx = \frac{x^2}{2} - 4 \cdot \frac{x^{\frac{3}{2}}}{\frac{3}{2}} + C = \frac{x^2}{2} - \frac{8}{3}x^{\frac{3}{2}} + C.$$

## Substitution Rule of Integration

### Core Insights

#### Motivation

The basic rules of antiderivatives allow us to integrate simple power, exponential, and constant functions. However, many integrals involve composite functions of the form $f(g(x))$, which cannot be handled by those rules alone. The **Substitution Rule** (also called *$u$-substitution* or the *change-of-variable method*) is the principal technique for dealing with such integrals. It is, in essence, the reverse of the Chain Rule for differentiation.

Recall the Chain Rule: $$\frac{d}{dx}\bigl[F(g(x))\bigr] = F'(g(x))\cdot g'(x).$$ Reading this from right to left gives the antidifferentiation statement: $$\int F'(g(x))\cdot g'(x)\,dx = F(g(x)) + C.$$ If we let $u = g(x)$, then $du = g'(x)\,dx$, and the integral on the left becomes $\int F'(u)\,du = F(u)+C$. This observation is precisely the Substitution Rule.

> [!THEOREM]
> Let $g$ be a differentiable function whose range is an interval $I$, and let $f$ be continuous on $I$. If $u = g(x)$, then $$\int f(g(x))\cdot g'(x)\,dx = \int f(u)\,du.$$

#### Procedure for $u$-Substitution

1.  **Choose $u$.** Identify an inner function $u = g(x)$ whose derivative $g'(x)$ appears, or nearly appears, elsewhere in the integrand.

2.  **Compute $du$.** Differentiate: $du = g'(x)\,dx$, and solve for $dx$ if needed.

3.  **Substitute.** Replace every $x$-expression with $u$-expressions so the integral is entirely in terms of $u$.

4.  **Integrate.** Evaluate the simpler integral in $u$.

5.  **Back-substitute.** Replace $u$ with $g(x)$ to express the answer in terms of $x$.

6.  **Verify.** Differentiate the result and confirm it equals the original integrand.

> [!NOTE]
>
> Some integrals require a small algebraic step before substitution becomes apparent. Always simplify the integrand first where possible before identifying $u$. A useful practical method for choosing $u$: look for a function whose derivative is also present in the integrand. When in doubt, choose the **most complicated inner expression**. If a substitution does not simplify the integral, try a different choice of $u$.
>

### Worked Examples

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int (2x+5)^8\,dx$
>
> 2)  $\displaystyle\int \frac{3x^2}{(x^3+1)^4}\,dx$
>
> 3)  $\displaystyle\int x\sqrt{x^2-9}\,dx$
>
> 4)  $\displaystyle\int e^{4x-1}\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int (2x+5)^8\,dx$  
>     Let $u = 2x+5$. Then $du = 2\,dx$, so $dx = \dfrac{du}{2}$. $$\begin{aligned} \int (2x+5)^8\,dx &= \int u^8 \cdot \frac{du}{2} = \frac{1}{2}\int u^8\,du = \frac{1}{2}\cdot\frac{u^9}{9} + C = \frac{(2x+5)^9}{18} + C. \end{aligned}$$
>
> 2)  $\displaystyle\int \frac{3x^2}{(x^3+1)^4}\,dx$  
>     Let $u = x^3+1$. Then $du = 3x^2\,dx$. $$\begin{aligned} \int \frac{3x^2}{(x^3+1)^4}\,dx &= \int \frac{du}{u^4} = \int u^{-4}\,du = \frac{u^{-3}}{-3} + C = -\frac{1}{3(x^3+1)^3} + C. \end{aligned}$$
>
> 3)  $\displaystyle\int x\sqrt{x^2-9}\,dx$  
>     Let $u = x^2-9$. Then $du = 2x\,dx$, so $x\,dx = \dfrac{du}{2}$. $$\begin{aligned} \int x\sqrt{x^2-9}\,dx &= \int \sqrt{u}\cdot\frac{du}{2} = \frac{1}{2}\int u^{\frac{1}{2}}\,du = \frac{1}{2}\cdot\frac{u^{\frac{3}{2}}}{\frac{3}{2}} + C = \frac{1}{3}(x^2-9)^{\frac{3}{2}} + C. \end{aligned}$$
>
> 4)  $\displaystyle\int e^{4x-1}\,dx$  
>     Let $u = 4x-1$. Then $du = 4\,dx$, so $dx = \dfrac{du}{4}$. $$\begin{aligned} \int e^{4x-1}\,dx &= \int e^u\cdot\frac{du}{4} = \frac{1}{4}\int e^u\,du = \frac{1}{4}e^u + C = \frac{1}{4}e^{4x-1} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int \frac{x+1}{x^2+2x-3}\,dx$
>
> 2)  $\displaystyle\int \frac{e^x}{1+e^x}\,dx$
>
> 3)  $\displaystyle\int \sqrt{1+\sqrt{x}}\;\frac{dx}{\sqrt{x}}$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{x+1}{x^2+2x-3}\,dx$  
>     Observe that the derivative of the denominator is $\frac{d}{dx}(x^2+2x-3) = 2x+2 = 2(x+1)$. Let $u = x^2+2x-3$. Then $du = 2(x+1)\,dx$, so $(x+1)\,dx = \dfrac{du}{2}$. $$\begin{aligned} \int \frac{x+1}{x^2+2x-3}\,dx &= \int \frac{1}{u}\cdot\frac{du}{2} = \frac{1}{2}\int \frac{du}{u} = \frac{1}{2}\ln|u| + C = \frac{1}{2}\ln|x^2+2x-3| + C. \end{aligned}$$
>
> 2)  $\displaystyle\int \frac{e^x}{1+e^x}\,dx$  
>     Let $u = 1+e^x$. Then $du = e^x\,dx$. $$\begin{aligned} \int \frac{e^x}{1+e^x}\,dx &= \int \frac{du}{u} = \ln|u| + C = \ln(1+e^x) + C. \end{aligned}$$
>
> 3)  $\displaystyle\int \sqrt{1+\sqrt{x}}\;\frac{dx}{\sqrt{x}}$  
>     Let $u = 1+\sqrt{x} = 1+x^{\frac{1}{2}}$. Then $du = \dfrac{1}{2}x^{-\frac{1}{2}}\,dx = \dfrac{dx}{2\sqrt{x}}$, so $\dfrac{dx}{\sqrt{x}} = 2\,du$. $$\begin{aligned} \int \sqrt{1+\sqrt{x}}\;\frac{dx}{\sqrt{x}} &= \int \sqrt{u}\cdot 2\,du = 2\int u^{\frac{1}{2}}\,du = 2\cdot\frac{u^{\frac{3}{2}}}{\frac{3}{2}} + C = \frac{4}{3}(1+\sqrt{x})^{\frac{3}{2}} + C. \end{aligned}$$

## The Definite Integral

### Core Insights

So far we have been computing **indefinite integrals**, which are antiderivatives that represent a whole family of functions differing by a constant $C$. The **definite integral** is different: it produces a **single number**. That number has a precise geometric meaning — it represents the **area under a curve** between two fixed points on the $x$-axis.

To build intuition, consider driving at a changing speed for two hours. The definite integral of your speed function gives the exact distance travelled. The definite integral turns the idea of adding up infinitely many infinitely small pieces into one precise value.

#### The Area Problem

Suppose we want to find the area of the region under the curve $y = f(x)$, above the $x$-axis, and between the vertical lines $x = a$ and $x = b$. Unlike rectangles or triangles, there is no simple formula for such a region because the boundary is a curve.

![Area under the curve y = f(x) from x = a to x = b.](../../resources/images/area1.svg)

*Area under the curve $y = f(x)$ from $x = a$ to $x = b$.*

The key idea is to approximate the curved area by filling it with thin *rectangles*, then make the rectangles thinner and thinner until they fit the curve perfectly. This is carried out as follows.

1.  **Divide the interval $[a,b]$ into $n$ equal subintervals.** Each subinterval has width $$\Delta x = \frac{b - a}{n}.$$

2.  **Pick a sample point $x_i^*$ in each subinterval.** The height of the rectangle in the $i$-th subinterval is $f(x_i^*)$.

3.  **Form the sum of all rectangle areas.** Each rectangle has area $f(x_i^*)\,\Delta x$, so the total approximate area is $$A \approx \sum_{i=1}^{n} f(x_i^*)\,\Delta x.$$ This sum is called a **Riemann Sum**.

4.  **Take the limit as $n \to \infty$.** As more rectangles are used, each becomes thinner and the approximation becomes exact: $$A = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*)\,\Delta x.$$

This limit, when it exists, is called the **definite integral** of $f$ from $a$ to $b$.

#### Definition of the Definite Integral

> [!DEFINITION] The Definite Integral
> Let $f$ be a function defined on a closed interval $[a, b]$. The **definite integral of $f$ from $a$ to $b$**, written $$\int_a^b f(x)\,dx,$$ is defined as $$\int_a^b f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i^*)\,\Delta x, \qquad \Delta x = \frac{b-a}{n},$$ provided this limit exists and is the same regardless of how the sample points $x_i^*$ are chosen. When this limit exists, we say that $f$ is **integrable** on $[a, b]$.

The notation $\displaystyle\int_a^b f(x)\,dx$ carries the following meaning: $a$ and $b$ are the **lower** and **upper limits of integration** respectively, $f(x)$ is the **integrand**, $dx$ indicates the **variable of integration**, and the result is a **number**, not a function. There is no $+\,C$.

> [!NOTE]
>
> If $f$ is **continuous** on $[a, b]$, then $f$ is guaranteed to be integrable on $[a, b]$. This covers almost every function encountered in this course.
>

#### The Fundamental Theorem of Calculus

Computing a definite integral directly from the Riemann sum definition is inefficient. Fortunately, there is a powerful shortcut that connects integration back to antiderivatives. This connection is one of the most important results in all of mathematics.

> [!THEOREM]
> Let $f$ be a continuous function on $[a, b]$, and let $F$ be any antiderivative of $f$, that is, $F'(x) = f(x)$. Then $$\int_a^b f(x)\,dx = F(b) - F(a).$$

We use the convenient shorthand notation $$F(b) - F(a) = \Big[F(x)\Big]_a^b.$$

In plain language: to evaluate the definite integral of $f$ from $a$ to $b$, find any antiderivative $F(x)$, substitute the upper limit $b$, substitute the lower limit $a$, and subtract. The constant $C$ need not be written, since it cancels: $$\bigl[F(x)+C\bigr]_a^b
= \bigl(F(b)+C\bigr) - \bigl(F(a)+C\bigr)
= F(b) - F(a).$$

### Worked Examples

> [!QUESTION]
> Evaluate the following definite integrals.
>
> 1)  $\displaystyle\int_1^3 x^2\,dx$
>
> 2)  $\displaystyle\int_0^2 (3x^2 - 4x + 1)\,dx$
>
> 3)  $\displaystyle\int_1^4 \sqrt{x}\,dx$
>
> 4)  $\displaystyle\int_0^1 e^x\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_1^3 x^2\,dx$  
>     The antiderivative of $x^2$ is $\dfrac{x^3}{3}$. Applying the Fundamental Theorem, $$\int_1^3 x^2\,dx = \left[\frac{x^3}{3}\right]_1^3 = \frac{27}{3} - \frac{1}{3} = 9 - \frac{1}{3} = \frac{26}{3}.$$
>
> 2)  $\displaystyle\int_0^2 (3x^2 - 4x + 1)\,dx$  
>     Integrating term by term, $$\begin{aligned} \int_0^2 (3x^2 - 4x + 1)\,dx &= \left[x^3 - 2x^2 + x\right]_0^2\\ &= \bigl(8 - 8 + 2\bigr) - \bigl(0 - 0 + 0\bigr) = 2. \end{aligned}$$
>
> 3)  $\displaystyle\int_1^4 \sqrt{x}\,dx$  
>     Rewriting $\sqrt{x} = x^{\frac{1}{2}}$ and applying the Power Rule, $$\begin{aligned} \int_1^4 x^{\frac{1}{2}}\,dx &= \left[\frac{x^{\frac{3}{2}}}{\frac{3}{2}}\right]_1^4 = \left[\frac{2}{3}x^{\frac{3}{2}}\right]_1^4 = \frac{2}{3}(4)^{\frac{3}{2}} - \frac{2}{3}(1)^{\frac{3}{2}} = \frac{2}{3}(8) - \frac{2}{3}(1) = \frac{16}{3} - \frac{2}{3} = \frac{14}{3}. \end{aligned}$$
>
> 4)  $\displaystyle\int_0^1 e^x\,dx$  
>     Since the antiderivative of $e^x$ is $e^x$, $$\int_0^1 e^x\,dx = \left[e^x\right]_0^1 = e^1 - e^0 = e - 1.$$

