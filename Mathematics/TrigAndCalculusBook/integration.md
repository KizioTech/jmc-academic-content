---
id: mathematics.calculus.integration
title: Integration
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: draft
language: en
description: Antiderivatives, definite integrals and techniques of integration, with fully worked examples.
order: 4
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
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

## Integrals of Exponential and Logarithmic Functions

### Core Insights

This section introduces the integration of exponential and logarithmic functions, two of the most frequently encountered families in calculus. Long before calculus formalised the relationship between exponentials and logarithms, mathematicians sensed a deep connection. The logarithm was born as a computational shortcut, a way to turn multiplication into addition. The exponential emerged as the inverse of this idea. When Newton and Leibniz laid the foundations of calculus, they discovered something remarkable: the integral of $\tfrac{1}{x}$ is the logarithm itself, and the integral of $e^x$ is the function itself. This section explores that beautiful self-reference and its consequences.

#### Integrals of Exponential Functions

Recall from differentiation that $$\frac{d}{dx}\bigl[e^x\bigr] = e^x
\qquad \text{and} \qquad
\frac{d}{dx}\bigl[a^x\bigr] = a^x \ln a, \quad a > 0,\; a \neq 1.$$ Reading these right-to-left gives the two fundamental exponential integral formulas.

> [!THEOREM] Proposition
> Let $a > 0$ and $a \neq 1$. Then $$\begin{aligned} \int e^x\,dx &= e^x + C,  \\[6pt] \int a^x\,dx &= \frac{a^x}{\ln a} + C. \end{aligned}$$

Formula the equation is one of the most remarkable results in calculus: $e^x$ is its own antiderivative. This special property is unique to the base $e$, which is precisely why $e$ plays such a central role throughout mathematics. Formula the equation reduces to the equation when $a = e$, since $\ln e = 1$.

#### The Integral of $\tfrac{1}{x}$ and the Natural Logarithm

Recall that the Power Rule $\displaystyle\int x^n\,dx = \dfrac{x^{n+1}}{n+1}+C$ fails at $n = -1$ because it requires division by zero. This missing case is filled by the natural logarithm.

> [!THEOREM] Proposition: The Reciprocal Rule
> For $x \neq 0$, $$\int \frac{1}{x}\,dx = \ln|x| + C.$$

The absolute value is necessary because $\ln x$ is defined only for $x > 0$, while $\tfrac{1}{x}$ exists for all $x \neq 0$. The absolute value therefore extends the antiderivative to the full domain. We can verify this by noting that $\dfrac{d}{dx}[\ln|x|] = \dfrac{1}{x}$ for all $x \neq 0$.

More generally, whenever the numerator of a fraction is the *derivative of the denominator*, the integral yields a logarithm.

> [!THEOREM] Proposition: Logarithmic Form via Substitution
> If $g(x)$ is a differentiable function, then $$\int \frac{g'(x)}{g(x)}\,dx = \ln|g(x)| + C.$$

*Proof.* Let $u = g(x)$, so $du = g'(x)\,dx$. Then $$\int \frac{g'(x)}{g(x)}\,dx
= \int \frac{du}{u} = \ln|u| + C = \ln|g(x)| + C.
\qquad \square$$

> [!NOTE] Remark
> **Key recognition pattern:** Before integrating a rational function $\dfrac{p(x)}{q(x)}$, always check whether $p(x)$ is a constant multiple of $q'(x)$. If yes, the result is a logarithm. If not, it may be necessary to split, simplify, or use partial fractions.

#### The Integral of $\ln x$

The antiderivative of $\ln x$ is not immediately obvious, the Power Rule does not apply since $\ln x$ is not a power function. The technique used is **integration by parts** (covered fully in Section 4.6), but the result is presented here for completeness.

> [!THEOREM] Proposition
> $$\int \ln x\,dx = x\ln x - x + C = x(\ln x - 1) + C, \qquad x > 0.$$

*Verification.* Differentiating the right-hand side using the Product Rule: $$\frac{d}{dx}\bigl[x\ln x - x\bigr]
= \ln x + x\cdot\frac{1}{x} - 1
= \ln x + 1 - 1
= \ln x. \qquad \checkmark$$

More generally, for any base $a > 0$, $a \neq 1$: $$\int \log_a x\,dx
= \frac{x\ln x - x}{\ln a} + C
= \frac{x(\ln x - 1)}{\ln a} + C,$$ since $\log_a x = \dfrac{\ln x}{\ln a}$.

### Worked Examples

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int e^x\,dx$
>
> 2)  $\displaystyle\int 3^x\,dx$
>
> 3)  $\displaystyle\int 5e^x\,dx$
>
> 4)  $\displaystyle\int (e^x + 2^x)\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int e^x\,dx$  
>     Applying Formula the equation directly, $$\int e^x\,dx = e^x + C.$$
>
> 2)  $\displaystyle\int 3^x\,dx$  
>     Applying Formula the equation with $a = 3$, $$\int 3^x\,dx = \frac{3^x}{\ln 3} + C.$$
>
> 3)  $\displaystyle\int 5e^x\,dx$  
>     Factoring the constant out of the integral, $$\int 5e^x\,dx = 5\int e^x\,dx = 5e^x + C.$$
>
> 4)  $\displaystyle\int (e^x + 2^x)\,dx$  
>     Using the linearity of integration and applying each formula in turn, $$\int (e^x + 2^x)\,dx = e^x + \frac{2^x}{\ln 2} + C.$$

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int \frac{3}{x}\,dx$
>
> 2)  $\displaystyle\int \frac{1}{2x-5}\,dx$
>
> 3)  $\displaystyle\int \frac{x}{x^2 + 4}\,dx$
>
> 4)  $\displaystyle\int \frac{x^2}{x^3 - 7}\,dx$
>
> 5)  $\displaystyle\int \frac{2x + 1}{x^2 + x - 3}\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{3}{x}\,dx$  
>     Factoring the constant out, $$\int \frac{3}{x}\,dx = 3\int \frac{1}{x}\,dx = 3\ln|x| + C.$$
>
> 2)  $\displaystyle\int \frac{1}{2x-5}\,dx$  
>     Let $u = 2x - 5$. Then $du = 2\,dx$, so $dx = \dfrac{du}{2}$. $$\begin{aligned} \int \frac{1}{2x-5}\,dx &= \int \frac{1}{u}\cdot\frac{du}{2} = \frac{1}{2}\ln|u| + C = \frac{1}{2}\ln|2x - 5| + C. \end{aligned}$$
>
> 3)  $\displaystyle\int \frac{x}{x^2 + 4}\,dx$  
>     Observe that the derivative of the denominator is $\frac{d}{dx}(x^2+4) = 2x$. Let $u = x^2 + 4$. Then $du = 2x\,dx$, so $x\,dx = \dfrac{du}{2}$. $$\begin{aligned} \int \frac{x}{x^2+4}\,dx &= \int \frac{1}{u}\cdot\frac{du}{2} = \frac{1}{2}\ln|u| + C = \frac{1}{2}\ln(x^2 + 4) + C. \end{aligned}$$ Note that $x^2 + 4 > 0$ for all $x$, so the absolute value may be dropped.
>
> 4)  $\displaystyle\int \frac{x^2}{x^3 - 7}\,dx$  
>     The derivative of the denominator is $\frac{d}{dx}(x^3 - 7) = 3x^2$. Let $u = x^3 - 7$. Then $du = 3x^2\,dx$, so $x^2\,dx = \dfrac{du}{3}$. $$\begin{aligned} \int \frac{x^2}{x^3-7}\,dx &= \int \frac{1}{u}\cdot\frac{du}{3} = \frac{1}{3}\ln|u| + C = \frac{1}{3}\ln|x^3 - 7| + C. \end{aligned}$$
>
> 5)  $\displaystyle\int \frac{2x + 1}{x^2 + x - 3}\,dx$  
>     Observe that $\frac{d}{dx}(x^2 + x - 3) = 2x + 1$, which is exactly the numerator. Let $u = x^2 + x - 3$. Then $du = (2x+1)\,dx$. $$\begin{aligned} \int \frac{2x+1}{x^2+x-3}\,dx &= \int \frac{du}{u} = \ln|u| + C = \ln|x^2 + x - 3| + C. \end{aligned}$$

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int \ln x\,dx$
>
> 2)  $\displaystyle\int 3\ln x\,dx$
>
> 3)  $\displaystyle\int \frac{\ln x}{x}\,dx$
>
> 4)  $\displaystyle\int (\ln x)^2 \cdot \frac{1}{x}\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \ln x\,dx$  
>     Applying the proposition for the integral of the natural logarithm directly, $$\int \ln x\,dx = x\ln x - x + C.$$
>
> 2)  $\displaystyle\int 3\ln x\,dx$  
>     Factoring the constant out and applying the same result, $$\int 3\ln x\,dx = 3\int \ln x\,dx = 3(x\ln x - x) + C = 3x\ln x - 3x + C.$$
>
> 3)  $\displaystyle\int \frac{\ln x}{x}\,dx$  
>     Let $u = \ln x$. Then $du = \dfrac{1}{x}\,dx$. $$\begin{aligned} \int \frac{\ln x}{x}\,dx &= \int u\,du = \frac{u^2}{2} + C = \frac{(\ln x)^2}{2} + C. \end{aligned}$$
>
> 4)  $\displaystyle\int (\ln x)^2 \cdot \frac{1}{x}\,dx$  
>     Let $u = \ln x$. Then $du = \dfrac{1}{x}\,dx$. $$\begin{aligned} \int (\ln x)^2\cdot\frac{1}{x}\,dx &= \int u^2\,du = \frac{u^3}{3} + C = \frac{(\ln x)^3}{3} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate the following definite integrals.
>
> 1)  $\displaystyle\int_0^2 e^x\,dx$
>
> 2)  $\displaystyle\int_0^1 e^{2x}\,dx$
>
> 3)  $\displaystyle\int_1^e \frac{1}{x}\,dx$
>
> 4)  $\displaystyle\int_1^e \ln x\,dx$
>
> 5)  $\displaystyle\int_1^2 \frac{x}{x^2+1}\,dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_0^2 e^x\,dx$  
>     Applying the Fundamental Theorem of Calculus, $$\int_0^2 e^x\,dx = \Big[e^x\Big]_0^2 = e^2 - e^0 = e^2 - 1.$$
>
> 2)  $\displaystyle\int_0^1 e^{2x}\,dx$  
>     Let $u = 2x$. Then $du = 2\,dx$, so $dx = \dfrac{du}{2}$. The antiderivative of $e^{2x}$ is $\dfrac{e^{2x}}{2}$. Therefore, $$\int_0^1 e^{2x}\,dx = \left[\frac{e^{2x}}{2}\right]_0^1 = \frac{e^2}{2} - \frac{e^0}{2} = \frac{e^2 - 1}{2}.$$
>
> 3)  $\displaystyle\int_1^e \frac{1}{x}\,dx$  
>     Applying the Reciprocal Rule, $$\int_1^e \frac{1}{x}\,dx = \Big[\ln x\Big]_1^e = \ln e - \ln 1 = 1 - 0 = 1.$$
>
> 4)  $\displaystyle\int_1^e \ln x\,dx$  
>     Using the antiderivative formula for $\ln x$, $$\begin{aligned} \int_1^e \ln x\,dx &= \Big[x\ln x - x\Big]_1^e\\ &= (e\ln e - e) - (1\cdot\ln 1 - 1)\\ &= (e\cdot 1 - e) - (0 - 1)\\ &= 0 + 1 = 1. \end{aligned}$$
>
> 5)  $\displaystyle\int_1^2 \frac{x}{x^2+1}\,dx$  
>     Since $\frac{d}{dx}(x^2+1) = 2x$, let $u = x^2+1$. Then $du = 2x\,dx$, so $x\,dx = \dfrac{du}{2}$. When $x = 1$, $u = 2$; when $x = 2$, $u = 5$. $$\begin{aligned} \int_1^2 \frac{x}{x^2+1}\,dx &= \int_2^5 \frac{1}{u}\cdot\frac{du}{2} = \frac{1}{2}\Big[\ln u\Big]_2^5 = \frac{1}{2}(\ln 5 - \ln 2) = \frac{1}{2}\ln\frac{5}{2}. \end{aligned}$$

## Integrals of Trigonometric Functions

### Core Insights

Just as differentiation of trigonometric functions follows from the unit circle and the fundamental limits of sine and cosine, so too does their integration. Every derivative identity has a corresponding antiderivative, and in this section we systematically develop those results, beginning with the six basic trigonometric functions and extending to higher-order techniques involving powers and products of trigonometric expressions.

#### Basic Trigonometric Integrals

Recall from differentiation that $$\frac{d}{dx}[\sin x] = \cos x, \qquad
\frac{d}{dx}[\cos x] = -\sin x, \qquad
\frac{d}{dx}[\tan x] = \sec^{2} x,$$ $$\frac{d}{dx}[\csc x] = -\csc x \cot x, \qquad
\frac{d}{dx}[\sec x] = \sec x \tan x, \qquad
\frac{d}{dx}[\cot x] = -\csc^{2} x.$$ Reading these right-to-left immediately yields the six fundamental trigonometric integral formulas.

> [!THEOREM] Proposition: Basic Trigonometric Integral Formulas
> $$\begin{aligned} \int \cos x\, dx        &= \sin x + C,            \\ \int \sin x\, dx        &= -\cos x + C,           \\ \int \sec^{2} x\, dx    &= \tan x + C,           \\ \int \csc x \cot x\, dx &= -\csc x + C,        \\ \int \sec x \tan x\, dx &= \sec x + C,         \\ \int \csc^{2} x\, dx    &= -\cot x + C. \end{aligned}$$

> [!NOTE] Remark
> Notice the sign pattern carefully. The integrals of the co-functions — $\cos x$, $\csc x$, $\cot x$ — all carry a negative sign. This is consistent with the derivatives of the co-functions, which are all negative. Forgetting these signs is one of the most common errors in trigonometric integration.

#### Integrals of $\tan x$, $\cot x$, $\sec x$, and $\csc x$

The four remaining trigonometric functions are not as immediate. Each requires a strategic rewriting before integration becomes possible.

> [!THEOREM] Proposition: Integrals of the Remaining Trigonometric Functions
> $$\begin{aligned} \int \tan x\, dx &= \ln|\sec x| + C,                \\ \int \cot x\, dx &= \ln|\sin x| + C,                \\ \int \sec x\, dx &= \ln|\sec x + \tan x| + C,       \\ \int \csc x\, dx &= \ln|\csc x - \cot x| + C. \end{aligned}$$

> [!PROOF] Proof of the equation
> Write $\tan x = \dfrac{\sin x}{\cos x}$. Let $u = \cos x$, so $du = -\sin x\, dx$. Then $$\int \tan x\, dx = \int \frac{\sin x}{\cos x}\, dx = -\int \frac{du}{u} = -\ln|u| + C = -\ln|\cos x| + C = \ln|\sec x| + C.$$

> [!PROOF] Proof of the equation
> Write $\cot x = \dfrac{\cos x}{\sin x}$. Let $u = \sin x$, so $du = \cos x\, dx$. Then $$\int \cot x\, dx = \int \frac{\cos x}{\sin x}\, dx = \int \frac{du}{u} = \ln|u| + C = \ln|\sin x| + C.$$

> [!PROOF] Proof of the equation
> Multiply the integrand by $\dfrac{\sec x + \tan x}{\sec x + \tan x}$: $$\int \sec x\, dx = \int \frac{\sec x(\sec x + \tan x)}{\sec x + \tan x}\, dx = \int \frac{\sec^{2} x + \sec x \tan x}{\sec x + \tan x}\, dx.$$ Let $u = \sec x + \tan x$, so $du = (\sec x \tan x + \sec^{2} x)\, dx$. Then $$\int \sec x\, dx = \int \frac{du}{u} = \ln|u| + C = \ln|\sec x + \tan x| + C.$$

> [!NOTE] Remark
> Formula the equation is a famous result whose derivation requires a clever multiplication trick that is not obvious on first encounter. Do not try to guess this result; understand where it comes from and commit it to memory. The integral of $\csc x$ follows by an entirely analogous argument.

#### Powers of Trigonometric Functions

A very common class of integrals involves integer powers of sine and cosine. The strategy depends on whether the exponent is odd or even.

When the power is **odd**, factor out one copy of the function and use a Pythagorean identity to convert the remaining even power, then apply substitution. When the power is **even**, apply the half-angle identities to reduce the power: $$\sin^{2} x = \frac{1 - \cos 2x}{2}, \qquad
\cos^{2} x = \frac{1 + \cos 2x}{2}.$$ The following results from applying these identities are useful when integrating multiples of angles: $$\int \sin nx\, dx = -\frac{1}{n}\cos nx + C, \qquad
\int \cos nx\, dx = \frac{1}{n}\sin nx + C.$$

#### Reduction Formulas

A **reduction formula** connects an integral linearly with another integral of the same type but of lower degree. Such formulas are obtained by applying integration by parts, which states $$\int u\, dv = uv - \int v\, du.$$

To derive the reduction formula for $\displaystyle\int \sin^n x\, dx$, split $\sin^n x = (\sin^{n-1} x)(\sin x)$ and apply integration by parts with

|                    |                                      |
|:-------------------|:-------------------------------------|
| $dv = \sin x\, dx$ | $u = \sin^{n-1} x$                   |
| $v = -\cos x$      | $du = (n-1)\sin^{n-2} x \cos x\, dx$ |

Then, $$\begin{aligned}
    \int \sin^n x\, dx
    &= -\cos x \sin^{n-1} x + (n-1)\int \sin^{n-2} x \cos^2 x\, dx \\
    &= -\cos x \sin^{n-1} x + (n-1)\int \sin^{n-2} x (1-\sin^2 x)\, dx \\
    &= -\cos x \sin^{n-1} x + (n-1)\int \sin^{n-2} x\, dx
    - (n-1)\int \sin^n x\, dx.
\end{aligned}$$ Collecting the $\int \sin^n x\, dx$ terms on the left,

> [!THEOREM] Proposition: Reduction Formula for $\sin^n x$
> For $n \geq 2$, $$\int \sin^n x\, dx = -\frac{1}{n}\cos x \sin^{n-1} x + \frac{n-1}{n}\int \sin^{n-2} x\, dx.$$

By an entirely analogous argument, splitting $\cos^n x = (\cos^{n-1} x)(\cos x)$ and applying integration by parts with

|                    |                                       |
|:-------------------|:--------------------------------------|
| $dv = \cos x\, dx$ | $u = \cos^{n-1} x$                    |
| $v = \sin x$       | $du = -(n-1)\cos^{n-2} x \sin x\, dx$ |

yields the corresponding result for cosine.

> [!THEOREM] Proposition: Reduction Formula for $\cos^n x$
> For $n \geq 2$, $$\int \cos^n x\, dx = \frac{1}{n}\sin x \cos^{n-1} x + \frac{n-1}{n}\int \cos^{n-2} x\, dx.$$

#### Products of Sine and Cosine

Integrals of the form $\displaystyle\int \sin^{m} x \cos^{n} x\, dx$ follow the same logic as the single-power case. The strategy is determined by the parities of $m$ and $n$.

- If $m$ is **odd**, factor out $\sin x$, convert $\sin^{m-1} x$ using $\sin^{2} x = 1 - \cos^{2} x$, and substitute $u = \cos x$.

- If $n$ is **odd**, factor out $\cos x$, convert $\cos^{n-1} x$ using $\cos^{2} x = 1 - \sin^{2} x$, and substitute $u = \sin x$.

- If **both are odd**, choose either function to dissolve into the other.

- If **both are even**, apply the half-angle identities repeatedly. Each integral will differ and there may be more than one valid approach.

#### Products of Powers of Tangent and Secant

Integrals of the form $\displaystyle\int \tan^{m} x \sec^{n} x\, dx$ require a different strategy depending on the parities of $m$ and $n$.

When $n$ is **even**, write the integral as $\displaystyle\int \tan^{m} x \sec^{n-2} x \sec^{2} x\, dx$, convert $\sec^{n-2} x$ to tangents using $\sec^{2} x = 1 + \tan^{2} x$, and substitute $u = \tan x$.

When $m$ is **odd**, write the integral as $\displaystyle\int \tan^{m-1} x \sec^{n-1} x \cdot \tan x \sec x\, dx$, convert $\tan^{m-1} x$ to secants using $\tan^{2} x = \sec^{2} x - 1$, and substitute $u = \sec x$.

If $n$ is odd and $m$ is even, neither method applies directly and integration by parts should be used instead.

#### Products of Multiple Angles

Integrals of the form $\displaystyle\int \sin nx \cos mx\, dx$, where $m$ and $n$ are integers, are handled using the **product-to-sum identities**: $$\begin{aligned}
    \sin A \sin B &= \tfrac{1}{2}[\cos(A - B) - \cos(A + B)], \\
    \cos A \cos B &= \tfrac{1}{2}[\cos(A - B) + \cos(A + B)], \\
    \sin A \cos B &= \tfrac{1}{2}[\sin(A + B) + \sin(A - B)].
\end{aligned}$$ These identities convert a product of trigonometric functions into a sum, after which each term can be integrated directly.

### Worked Examples

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int \sin 3x\, dx$
>
> 2)  $\displaystyle\int \cos\!\left(\dfrac{x}{2}\right) dx$
>
> 3)  $\displaystyle\int \tan(2x)\, dx$
>
> 4)  $\displaystyle\int \left(3\sec^{2} x - 2\sin x\right) dx$
>
> 5)  $\displaystyle\int_{0}^{\pi/2} \cos x\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \sin 3x\, dx$  
>     Let $u = 3x$. Then $du = 3\, dx$, so $dx = \dfrac{du}{3}$. $$\int \sin 3x\, dx = \frac{1}{3}\int \sin u\, du = -\frac{1}{3}\cos u + C = -\frac{1}{3}\cos 3x + C.$$
>
> 2)  $\displaystyle\int \cos\!\left(\dfrac{x}{2}\right) dx$  
>     Let $u = \dfrac{x}{2}$. Then $du = \dfrac{1}{2}\, dx$, so $dx = 2\, du$. $$\int \cos\!\left(\frac{x}{2}\right) dx = 2\int \cos u\, du = 2\sin u + C = 2\sin\!\left(\frac{x}{2}\right) + C.$$
>
> 3)  $\displaystyle\int \tan(2x)\, dx$  
>     Let $u = 2x$. Then $du = 2\, dx$, so $dx = \dfrac{du}{2}$. $$\int \tan(2x)\, dx = \frac{1}{2}\int \tan u\, du = \frac{1}{2}\ln|\sec u| + C = \frac{1}{2}\ln|\sec 2x| + C.$$
>
> 4)  $\displaystyle\int \left(3\sec^{2} x - 2\sin x\right) dx$  
>     Using linearity and applying the basic formulas term by term, $$\int \left(3\sec^{2} x - 2\sin x\right) dx = 3\tan x + 2\cos x + C.$$
>
> 5)  $\displaystyle\int_{0}^{\pi/2} \cos x\, dx$  
>     Applying the Fundamental Theorem of Calculus, $$\int_{0}^{\pi/2} \cos x\, dx = \Big[\sin x\Big]_{0}^{\pi/2} = \sin\frac{\pi}{2} - \sin 0 = 1 - 0 = 1.$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin^{3} x\, dx$.

> [!SOLUTION]
> Since the power is odd, factor out one $\sin x$ and convert the remainder using $\sin^{2} x = 1 - \cos^{2} x$: $$\int \sin^{3} x\, dx = \int (1 - \cos^{2} x)\sin x\, dx.$$ Let $u = \cos x$, so $du = -\sin x\, dx$: $$\begin{aligned} \int \sin^{3} x\, dx &= \int (1 - u^{2})(-du) = -u + \frac{u^{3}}{3} + C = -\cos x + \frac{\cos^{3} x}{3} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \cos^{2} x\, dx$.

> [!SOLUTION]
> Since the power is even, apply the half-angle identity $\cos^{2} x = \dfrac{1 + \cos 2x}{2}$: $$\int \cos^{2} x\, dx = \int \frac{1 + \cos 2x}{2}\, dx = \frac{x}{2} + \frac{\sin 2x}{4} + C.$$

> [!QUESTION]
> Use the reduction formula to evaluate $\displaystyle\int \sin^7 x\, dx$.

> [!SOLUTION]
> We apply the reduction formula $\displaystyle\int \sin^n x\, dx
> = -\dfrac{1}{n}\cos x \sin^{n-1} x + \dfrac{n-1}{n}\int \sin^{n-2} x\, dx$ repeatedly, reducing the power at each step.
>
> Applying with $n = 7$: $$\int \sin^7 x\, dx = -\frac{\sin^{6} x \cos x}{7} + \frac{6}{7}\int \sin^5 x\, dx.$$ Applying with $n = 5$: $$\int \sin^5 x\, dx = -\frac{\sin^{4} x \cos x}{5} + \frac{4}{5}\int \sin^3 x\, dx.$$ Applying with $n = 3$: $$\int \sin^3 x\, dx = -\frac{\sin^{2} x \cos x}{3} + \frac{2}{3}\int \sin x\, dx = -\frac{\sin^{2} x \cos x}{3} - \frac{2}{3}\cos x + C.$$ Substituting back into $\int \sin^5 x\, dx$: $$\int \sin^5 x\, dx = -\frac{\sin^{4} x \cos x}{5} + \frac{4}{5} \left(-\frac{\sin^{2} x \cos x}{3} - \frac{2}{3}\cos x\right) + C.$$ Substituting back into $\int \sin^7 x\, dx$: $$\int \sin^7 x\, dx = -\frac{\sin^{6} x \cos x}{7} + \frac{6}{7}\left[-\frac{\sin^{4} x \cos x}{5} + \frac{4}{5}\left(-\frac{\sin^{2} x \cos x}{3} - \frac{2}{3}\cos x\right)\right] + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int \cos^{3} x\, dx$ and $\displaystyle\int \cos^{6} x\, dx$ using the reduction formula.

> [!SOLUTION]
> We apply the reduction formula $\displaystyle\int \cos^n x\, dx = \dfrac{1}{n}\sin x \cos^{n-1} x
> + \dfrac{n-1}{n}\int \cos^{n-2} x\, dx$.
>
> For $\displaystyle\int \cos^{3} x\, dx$, applying with $n = 3$: $$\int \cos^{3} x\, dx = \frac{\cos^{2} x \sin x}{3} + \frac{2}{3}\int \cos x\, dx = \frac{\cos^{2} x \sin x}{3} + \frac{2}{3}\sin x + C.$$
>
> For $\displaystyle\int \cos^{6} x\, dx$, applying with $n = 6$: $$\int \cos^{6} x\, dx = \frac{\cos^{5} x \sin x}{6} + \frac{5}{6}\int \cos^{4} x\, dx.$$ Applying with $n = 4$: $$\int \cos^{4} x\, dx = \frac{\cos^{3} x \sin x}{4} + \frac{3}{4}\int \cos^{2} x\, dx.$$ Applying with $n = 2$: $$\int \cos^{2} x\, dx = \frac{\cos x \sin x}{2} + \frac{1}{2}\int 1\, dx = \frac{\cos x \sin x}{2} + \frac{x}{2} + C.$$ Substituting back into $\int \cos^{4} x\, dx$: $$\int \cos^{4} x\, dx = \frac{\cos^{3} x \sin x}{4} + \frac{3}{4}\left(\frac{\cos x \sin x}{2} + \frac{x}{2}\right) + C.$$ Substituting back into $\int \cos^{6} x\, dx$: $$\int \cos^{6} x\, dx = \frac{\cos^{5} x \sin x}{6} + \frac{5}{6}\left[\frac{\cos^{3} x \sin x}{4} + \frac{3}{4}\left(\frac{\cos x \sin x}{2} + \frac{x}{2}\right)\right] + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin^{5} \theta\, d\theta$.

> [!SOLUTION]
> Since the power is odd, write $\sin^5 \theta = \sin^{4}\theta\cdot\sin\theta$ and convert $\sin^{4}\theta = (\sin^{2}\theta)^{2}$ using $\sin^{2}\theta = 1 - \cos^{2}\theta$: $$\int \sin^{5} \theta\, d\theta = \int (1 - \cos^{2}\theta)^{2}\sin\theta\, d\theta = \int (1 - 2\cos^{2}\theta + \cos^{4}\theta)\sin\theta\, d\theta.$$ Let $u = \cos\theta$, so $du = -\sin\theta\, d\theta$: $$\begin{aligned} \int \sin^{5}\theta\, d\theta &= -\int (1 - 2u^{2} + u^{4})\, du = -\left(u - \frac{2}{3}u^{3} + \frac{1}{5}u^{5}\right) + C \\ &= -\cos\theta + \frac{2}{3}\cos^{3}\theta - \frac{1}{5}\cos^{5}\theta + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \cos^{4} x\, dx$.

> [!SOLUTION]
> Since the power is even, apply the half-angle identity $\cos^{2} x = \dfrac{1 + \cos 2x}{2}$: $$\int \cos^{4} x\, dx = \int \left(\frac{1 + \cos 2x}{2}\right)^{2} dx = \frac{1}{4}\int (1 + 2\cos 2x + \cos^{2} 2x)\, dx.$$ Applying the identity again to $\cos^{2} 2x = \dfrac{1 + \cos 4x}{2}$: $$= \frac{1}{4}\int \left(1 + 2\cos 2x + \frac{1 + \cos 4x}{2}\right) dx = \int \left(\frac{3}{8} + \frac{1}{2}\cos 2x + \frac{1}{8}\cos 4x\right) dx.$$ Integrating term by term, $$\int \cos^{4} x\, dx = \frac{3}{8}x + \frac{1}{4}\sin 2x + \frac{1}{32}\sin 4x + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin^{2} x \cos^{3} x\, dx$.

> [!SOLUTION]
> Since $n = 3$ is odd, factor out $\cos x$ and convert $\cos^{2} x$ using $\cos^{2} x = 1 - \sin^{2} x$: $$\int \sin^{2} x \cos^{3} x\, dx = \int \sin^{2} x\,(1 - \sin^{2} x)\cos x\, dx.$$ Let $u = \sin x$, so $du = \cos x\, dx$: $$\begin{aligned} \int \sin^{2} x \cos^{3} x\, dx &= \int u^{2}(1 - u^{2})\, du = \frac{u^{3}}{3} - \frac{u^{5}}{5} + C = \frac{\sin^{3} x}{3} - \frac{\sin^{5} x}{5} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin^{6} x \cos^{3} x\, dx$.

> [!SOLUTION]
> Since the exponent on cosine is odd, factor out $\cos x$ and convert $\cos^{2} x$ using $\cos^{2} x = 1 - \sin^{2} x$: $$\begin{aligned} \int \sin^{6} x \cos^{3} x\, dx &= \int \sin^{6} x\,(1 - \sin^{2} x)\cos x\, dx. \end{aligned}$$ Let $u = \sin x$, so $du = \cos x\, dx$: $$\begin{aligned} &= \int (u^{6} - u^{8})\, du = \frac{u^{7}}{7} - \frac{u^{9}}{9} + C = \frac{\sin^{7} x}{7} - \frac{\sin^{9} x}{9} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin^{2} x \cos^{2} x\, dx$.

> [!SOLUTION]
> Since both powers are even, we apply the half-angle identities. Two approaches are shown.
>
> **Method 1.** Write each factor in terms of double-angle formulas and use the difference of squares: $$\begin{aligned} \int \sin^{2} x \cos^{2} x\, dx &= \int \frac{1-\cos 2x}{2}\cdot\frac{1+\cos 2x}{2}\, dx = \frac{1}{4}\int (1 - \cos^{2} 2x)\, dx. \end{aligned}$$ Applying the half-angle identity to $\cos^{2} 2x = \dfrac{1+\cos 4x}{2}$, $$= \frac{1}{4}\int \left(1 - \frac{1+\cos 4x}{2}\right) dx = \int \left(\frac{1}{8} - \frac{1}{8}\cos 4x\right) dx = \frac{x}{8} - \frac{\sin 4x}{32} + C.$$
>
> **Method 2.** Use the double-angle identity $\sin x \cos x = \dfrac{1}{2}\sin 2x$: $$\begin{aligned} \int \sin^{2} x \cos^{2} x\, dx &= \int \left(\frac{\sin 2x}{2}\right)^{2} dx = \frac{1}{4}\int \sin^{2} 2x\, dx = \frac{1}{4}\int \frac{1 - \cos 4x}{2}\, dx = \frac{x}{8} - \frac{\sin 4x}{32} + C. \end{aligned}$$ Both methods give the same result.

> [!QUESTION]
> Evaluate $\displaystyle\int \tan^{2} x \sec^{4} x\, dx$.

> [!SOLUTION]
> Since $n = 4$ is even, write $\sec^{4} x = \sec^{2} x \cdot \sec^{2} x$ and convert one factor using $\sec^{2} x = 1 + \tan^{2} x$: $$\tan^{2} x \sec^{4} x = \tan^{2} x (1 + \tan^{2} x)\sec^{2} x = (\tan^{2} x + \tan^{4} x)\sec^{2} x.$$ Let $u = \tan x$, so $du = \sec^{2} x\, dx$: $$\begin{aligned} \int \tan^{2} x \sec^{4} x\, dx &= \int (u^{2} + u^{4})\, du = \frac{u^{3}}{3} + \frac{u^{5}}{5} + C = \frac{\tan^{3} x}{3} + \frac{\tan^{5} x}{5} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \tan^{3} x \sec^{3} x\, dx$.

> [!SOLUTION]
> Since $m = 3$ is odd, factor out $\tan x \sec x$ and convert $\tan^{2} x$ using $\tan^{2} x = \sec^{2} x - 1$: $$\tan^{3} x \sec^{3} x = \tan^{2} x \sec^{2} x \cdot \tan x \sec x = (\sec^{2} x - 1)\sec^{2} x \cdot \tan x \sec x = (\sec^{4} x - \sec^{2} x)\tan x \sec x.$$ Let $u = \sec x$, so $du = \tan x \sec x\, dx$: $$\begin{aligned} \int \tan^{3} x \sec^{3} x\, dx &= \int (u^{4} - u^{2})\, du = \frac{u^{5}}{5} - \frac{u^{3}}{3} + C = \frac{\sec^{5} x}{5} - \frac{\sec^{3} x}{3} + C. \end{aligned}$$

> [!QUESTION]
> Evaluate $\displaystyle\int \sin 5x \cos 3x\, dx$.

> [!SOLUTION]
> We apply the product-to-sum identity $\sin A \cos B = \tfrac{1}{2}[\sin(A+B) + \sin(A-B)]$ with $A = 5x$ and $B = 3x$: $$\int \sin 5x \cos 3x\, dx = \frac{1}{2}\int [\sin 8x + \sin 2x]\, dx.$$ Integrating term by term, $$\begin{aligned} &= \frac{1}{2}\left(-\frac{\cos 8x}{8} - \frac{\cos 2x}{2}\right) + C = -\frac{\cos 8x}{16} - \frac{\cos 2x}{4} + C. \end{aligned}$$

## Other Techniques of Integration

### Core Insights

The substitution rule and the basic integral formulas handle a wide range of functions, but calculus presents many integrands that require more sophisticated strategies. This section introduces three powerful techniques: **integration by parts**, and **partial fraction decomposition**. Together, these form the core toolkit of advanced integration.

#### Integration by Parts

Integration by parts is the integration counterpart of the product rule of differentiation. It is the technique of choice when the integrand is a product of two functions from different families — for instance, a polynomial multiplied by an exponential, or a logarithm multiplied by a power of $x$.

> [!THEOREM] Integration by Parts
> If $u$ and $v$ are differentiable functions of $x$, then $$\int u\, dv = uv - \int v\, du.$$

> [!PROOF]
> From the product rule, $\dfrac{d}{dx}[uv] = u\dfrac{dv}{dx} + v\dfrac{du}{dx}$. Integrating both sides: $$uv = \int u\, dv + \int v\, du.$$ Rearranging gives the equation.

> [!NOTE] Remark: Choosing $u$ and $dv$ — The LIATE Rule
> The key to applying integration by parts effectively is choosing which factor to call $u$ and which to call $dv$. A reliable guide is the **LIATE rule**, which prioritises $u$ in the following order: **L**ogarithmic functions, **I**nverse trigonometric functions, **A**lgebraic functions (polynomials), **T**rigonometric functions, **E**xponential functions. The function that appears first in this list is typically chosen as $u$; the remaining factor together with $dx$ becomes $dv$.

#### The Tabular Method

When integration by parts must be applied repeatedly — for instance, when integrating $x^n e^x$, $x^n \sin x$, or $x^n \cos x$ for $n \geq 2$ — tracking each application by hand becomes tedious and error-prone. The **tabular method** (sometimes called the *tic-tac-toe method*) organises repeated integration by parts into a single efficient table.

**Procedure.**

1.  Form two columns. In the **left column**, write $u$ and differentiate repeatedly until the result is zero. In the **right column**, write $dv$ and integrate the same number of times.

2.  Assign alternating signs $+, -, +, -, \ldots$ down the table, beginning with $+$.

3.  The answer is obtained by multiplying diagonally: each entry in the left column is multiplied by the entry one row below in the right column, with the corresponding sign attached.

4.  Sum all diagonal products to obtain the final result.

For example, to evaluate $\displaystyle\int x^2 \sin x\, dx$ using the tabular method, the table is constructed as follows:

| Sign | Differentiate | Integrate |
|:---:|:---:|:---:|
| $+$ | $x^2$ | $\sin x$ |
| $-$ | $2x$ | $-\cos x$ |
| $+$ | $2$ | $-\sin x$ |
| $-$ | $0$ | $\cos x$ |

Reading diagonally with the assigned signs:

$$\begin{aligned}
    \int x^2 \sin x\, dx
&= (+)\,x^2(-\cos x) + (-)\,2x(-\sin x) + (+)\,2(\cos x) + C\\
&= -x^2\cos x + 2x\sin x + 2\cos x + C.
\end{aligned}$$

> [!NOTE]
>
> The tabular method is valid only when the left column eventually reaches zero, which occurs whenever $u$ is a polynomial. When neither factor reduces to zero upon differentiation (for example, $\displaystyle\int e^x \sin x\, dx$), the table will cycle and a different strategy is needed: carry out two rows of the table, collect the recurring integral on one side, and solve algebraically.
>

#### Partial Fraction Decomposition

Partial fraction decomposition is a technique for integrating rational functions, that is, functions of the form $\dfrac{p(x)}{q(x)}$ where both $p(x)$ and $q(x)$ are polynomials. The idea is to break the fraction into simpler pieces, each of which can be integrated directly.

> [!DEFINITION] Proper Rational Function
> A rational function $\dfrac{p(x)}{q(x)}$ is called **proper** if the degree of $p(x)$ is strictly less than the degree of $q(x)$. If it is not proper, perform polynomial long division first to reduce it.

Once the function is proper and $q(x)$ has been factored completely over the reals, the partial fraction form is determined by the nature of the factors as follows. For each distinct linear factor $(x - a)$, contribute $\dfrac{A}{x-a}$. For each repeated linear factor $(x-a)^n$, contribute $\dfrac{A_1}{x-a} + \dfrac{A_2}{(x-a)^2} +
\cdots + \dfrac{A_n}{(x-a)^n}$. For each irreducible quadratic factor $(x^2 + bx + c)$, contribute $\dfrac{Ax + B}{x^2 + bx + c}$.

> [!NOTE] Remark
> Partial fractions transform what appears to be a single complicated rational expression into a sum of simple terms, each integrable by the logarithm or power rule. The method always works for proper rational functions — the only challenge is the algebra required to find the constants.

### Worked Examples

> [!QUESTION]
> Evaluate each integral using integration by parts. In each case, identify $u$ and $dv$ using the LIATE rule before applying the formula.
>
> 1)  $\displaystyle\int x e^{x}\, dx$
>
> 2)  $\displaystyle\int x \cos x\, dx$
>
> 3)  $\displaystyle\int x^{2} \sin x\, dx$
>
> 4)  $\displaystyle\int \ln x\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int x e^{x}\, dx$  
>     By LIATE, choose $u = x$ (algebraic) and $dv = e^{x}\, dx$ (exponential). Then $du = dx$ and $v = e^{x}$. Applying the equation, $$\int x e^{x}\, dx = x e^{x} - \int e^{x}\, dx = x e^{x} - e^{x} + C = e^{x}(x - 1) + C.$$
>
> 2)  $\displaystyle\int x \cos x\, dx$  
>     Choose $u = x$ and $dv = \cos x\, dx$. Then $du = dx$ and $v = \sin x$: $$\int x \cos x\, dx = x\sin x - \int \sin x\, dx = x\sin x + \cos x + C.$$
>
> 3)  $\displaystyle\int x^{2} \sin x\, dx$  
>     This integral requires integration by parts twice. Rather than applying the formula repeatedly by hand, we use the **tabular method**. Choose $u = x^2$ as the function to differentiate and $\sin x$ as the function to integrate.
>
>     | Sign | Differentiate | Integrate |
>     |:---:|:---:|:---:|
>     | $+$ | $x^{2}$ | $\sin x$ |
>     | $-$ | $2x$ | $-\cos x$ |
>     | $+$ | $2$ | $-\sin x$ |
>     | $-$ | $0$ | $\cos x$ |
>
>     Reading diagonally with the assigned signs, $$\int x^{2}\sin x\, dx = x^{2}(-\cos x) - 2x(-\sin x) + 2(\cos x) + C = -x^{2}\cos x + 2x\sin x + 2\cos x + C.$$
>
> 4)  $\displaystyle\int \ln x\, dx$  
>     Write $\ln x = \ln x \cdot 1$. By LIATE, choose $u = \ln x$ and $dv = dx$. Then $du = \dfrac{1}{x}\, dx$ and $v = x$:
>
>     $$\begin{aligned} \int \ln x\, dx &= x\ln x - \int x \cdot \frac{1}{x}\, dx\\ &= x\ln x - \int 1\, dx\\ &= x\ln x - x + C. \end{aligned}$$
>
> **Remark.**
>
> The example(d) is a classic: $\ln x$ is integrated by treating it as $\ln x \cdot 1$, assigning the invisible factor of $1$ as $dv$. This is a frequently tested trick. Similarly, $\displaystyle\int \arctan x\, dx$ and $\displaystyle\int \arcsin x\, dx$ are handled the same way.
>

> [!QUESTION]
> Use the tabular method to evaluate each integral. Both integrands are products of a polynomial and an oscillating or exponential function, requiring integration by parts to be applied more than once.
>
> 1)  $\displaystyle\int x^{3} e^{x}\, dx$
>
> 2)  $\displaystyle\int x^{2} \cos x\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int x^{3} e^{x}\, dx$  
>     Choose $u = x^3$ (differentiate) and $e^x$ (integrate). Since $e^x$ integrates to itself at every step, the table is straightforward.
>
>     | Sign | Differentiate | Integrate |
>     |:---:|:---:|:---:|
>     | $+$ | $x^{3}$ | $e^{x}$ |
>     | $-$ | $3x^{2}$ | $e^{x}$ |
>     | $+$ | $6x$ | $e^{x}$ |
>     | $-$ | $6$ | $e^{x}$ |
>     | $+$ | $0$ | $e^{x}$ |
>
>     Reading diagonally, $$\begin{aligned} \int x^{3} e^{x}\, dx &= x^{3} e^{x} - 3x^{2} e^{x} + 6x e^{x} - 6 e^{x} + C \\ &= e^{x}(x^{3} - 3x^{2} + 6x - 6) + C. \end{aligned}$$
>
> 2)  $\displaystyle\int x^{2} \cos x\, dx$  
>     Choose $u = x^2$ (differentiate) and $\cos x$ (integrate).
>
>     | Sign | Differentiate | Integrate |
>     |:---:|:---:|:---:|
>     | $+$ | $x^{2}$ | $\cos x$ |
>     | $-$ | $2x$ | $\sin x$ |
>     | $+$ | $2$ | $-\cos x$ |
>     | $-$ | $0$ | $-\sin x$ |
>
>     Reading diagonally, $$\int x^{2}\cos x\, dx = x^{2}\sin x - 2x(-\cos x) + 2(-\sin x) + C = x^{2}\sin x + 2x\cos x - 2\sin x + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int e^{x}\sin x\, dx$. Neither factor reduces to zero upon repeated differentiation, so the standard tabular method does not terminate. Instead, the integral is recovered algebraically after two steps.

> [!SOLUTION]
> Neither factor reduces to zero upon repeated differentiation, so the left column of the tabular table will never reach zero. We carry the table for two rows and then stop.
>
> | Sign | Differentiate | Integrate |
> |:---:|:---:|:---:|
> | $+$ | $e^{x}$ | $\sin x$ |
> | $-$ | $e^{x}$ | $-\cos x$ |
> |  | $e^{x}$ | $-\sin x$ ← *stop here* |
>
> Reading the two diagonal products with their signs, and noting that the last row produces a multiple of the original integral, $$\int e^{x}\sin x\, dx = e^{x}(-\cos x) - e^{x}(-\sin x) - \int e^{x}(-\sin x)\, dx = -e^{x}\cos x + e^{x}\sin x - \int e^{x}\sin x\, dx.$$ Collecting the integral on the left, $$2\int e^{x}\sin x\, dx = e^{x}(\sin x - \cos x).$$ Dividing both sides by $2$, $$\int e^{x}\sin x\, dx = \frac{e^{x}(\sin x - \cos x)}{2} + C.$$

> [!QUESTION]
> Use partial fraction decomposition to evaluate each integral. Part (a) involves two distinct linear factors; part (b) involves a repeated linear factor and requires an additional term in the decomposition.
>
> 1)  $\displaystyle\int \frac{2x + 1}{x^{2} - x - 2}\, dx$
>
> 2)  $\displaystyle\int \frac{x^{2} + 2}{x(x-1)^{2}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{2x + 1}{x^{2} - x - 2}\, dx$  
>     Factor the denominator: $x^{2} - x - 2 = (x - 2)(x + 1)$. Write $$\frac{2x + 1}{(x-2)(x+1)} = \frac{A}{x - 2} + \frac{B}{x + 1}.$$ Multiplying both sides by $(x-2)(x+1)$, $$2x + 1 = A(x + 1) + B(x - 2).$$ Setting $x = 2$: $5 = 3A$, so $A = \dfrac{5}{3}$. Setting $x = -1$: $-1 = -3B$, so $B = \dfrac{1}{3}$. Therefore, $$\int \frac{2x + 1}{x^{2} - x - 2}\, dx = \frac{5}{3}\int \frac{dx}{x - 2} + \frac{1}{3}\int \frac{dx}{x + 1} = \frac{5}{3}\ln|x - 2| + \frac{1}{3}\ln|x + 1| + C.$$
>
> 2)  $\displaystyle\int \frac{x^{2} + 2}{x(x-1)^{2}}\, dx$  
>     The denominator has a simple linear factor $x$ and a repeated linear factor $(x-1)^{2}$. Write $$\frac{x^{2} + 2}{x(x-1)^{2}} = \frac{A}{x} + \frac{B}{x - 1} + \frac{C}{(x-1)^{2}}.$$ Multiplying through by $x(x-1)^2$, $$x^{2} + 2 = A(x-1)^{2} + Bx(x-1) + Cx.$$ Setting $x = 0$: $2 = A$. Setting $x = 1$: $3 = C$. Expanding and comparing coefficients of $x^{2}$: $1 = A + B = 2 + B$, so $B = -1$. Therefore, $$\int \frac{x^{2} + 2}{x(x-1)^{2}}\, dx = 2\ln|x| - \ln|x - 1| - \frac{3}{x-1} + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int \frac{\sqrt{x}\,dx}{2x^{2}-4x-7}$ using an algebraic substitution to clear the radical, followed by completing the square in the resulting denominator and partial fraction decomposition.

> [!SOLUTION]
> Let $u = \sqrt{x}$, so $x = u^{2}$ and $dx = 2u\,du$. Substituting, $$\int\frac{\sqrt{x}}{2x^{2}-4x-7}\,dx = \int\frac{u}{2u^{4}-4u^{2}-7}\cdot 2u\,du = \int\frac{2u^{2}\,du}{2u^{4}-4u^{2}-7}.$$ The denominator is a quadratic in $u^{2}$. Completing the square, $$2u^{4}-4u^{2}-7 = 2(u^{2}-1)^{2} - 9.$$ Let $w = u^{2}-1$, so $dw = 2u\,du$ and $u^{2} = w+1$. Rewriting, $$\int\frac{2u^{2}\,du}{2u^{4}-4u^{2}-7} = \int\frac{(w+1)\,dw}{2w^{2}-9} = \frac{1}{2}\int\frac{w\,dw}{w^{2}-\dfrac{9}{2}} + \frac{1}{2}\int\frac{dw}{w^{2}-\dfrac{9}{2}}.$$ For the first integral, the numerator $w$ is half the derivative of $w^{2} - \tfrac{9}{2}$, giving a logarithm directly. For the second, the form $\displaystyle\int\frac{dw}{w^{2}-k^{2}}$ is handled by the identity $$\frac{1}{w^{2}-k^{2}} = \frac{1}{2k}\left(\frac{1}{w-k}-\frac{1}{w+k}\right), \quad k = \sqrt{\tfrac{9}{2}} = \frac{3}{\sqrt{2}}.$$ Integrating term by term, $$= \frac{1}{4}\ln\!\left|w^{2}-\tfrac{9}{2}\right| + \frac{1}{2}\cdot\frac{1}{2\cdot\frac{3}{\sqrt{2}}} \ln\!\left|\frac{w-\frac{3}{\sqrt{2}}}{w+\frac{3}{\sqrt{2}}}\right| + C = \frac{1}{4}\ln\!\left|w^{2}-\tfrac{9}{2}\right| + \frac{1}{6\sqrt{2}}\ln\!\left|\frac{w-\frac{3}{\sqrt{2}}}{w+\frac{3}{\sqrt{2}}}\right| + C.$$ Back-substituting $w = u^{2}-1 = x-1$ and noting that $2(x-1)^{2}-9 = 2x^{2}-4x-7$, $$\int\frac{\sqrt{x}\,dx}{2x^{2}-4x-7} = \frac{1}{4}\ln\!\left|2x^{2}-4x-7\right| + \frac{1}{6\sqrt{2}}\ln\!\left|\frac{x-1-\dfrac{3}{\sqrt{2}}}{x-1+\dfrac{3}{\sqrt{2}}}\right| + C.$$

## Integrals Involving Inverse Trigonometric Functions

### Core Insights

So far we have been building up our library of integral formulas step by step, starting from basic power functions, moving through exponential and logarithmic functions, and then the six standard trigonometric functions. Each new family of functions required us to understand its derivatives first, and then read those derivatives backwards to obtain antiderivatives.

In this section we follow exactly the same process for the **inverse trigonometric functions**: $\arcsin x$, $\arccos x$, $\arctan x$, $\operatorname{arcsec} x$, $\operatorname{arccsc} x$, and $\operatorname{arccot} x$. However, there is a surprising twist: the derivatives of these functions do not involve inverse trigonometric expressions at all — they involve *algebraic* expressions, square roots and rational functions. This means that the antiderivatives of certain algebraic-looking integrals turn out to be inverse trigonometric functions. This is the key insight of the entire section.

It is worth connecting this to what was established in the previous section. Trigonometric substitution can, in principle, evaluate integrals of the form $\displaystyle\int\frac{1}{\sqrt{a^2-x^2}}\,dx$ and $\displaystyle\int\frac{1}{a^2+x^2}\,dx$ — and indeed, substituting $x = a\sin\theta$ or $x = a\tan\theta$ will eventually produce an answer. However, the process is long. The formulas in this section bypass that working entirely, giving the answer in one step. Trigonometric substitution remains essential when the integrand is more complex than these bare forms.

#### Where These Integrals Come From

To understand why inverse trigonometric functions appear in integration, recall their derivatives from differentiation: $$\begin{aligned}
    \frac{d}{dx}[\arcsin x]               &= \frac{1}{\sqrt{1 - x^{2}}},      \\[6pt]
    \frac{d}{dx}[\arctan x]               &= \frac{1}{1 + x^{2}},             \\[6pt]
    \frac{d}{dx}[\operatorname{arcsec} x] &= \frac{1}{|x|\sqrt{x^{2}-1}}.   
\end{aligned}$$ Reading these from right to left — treating the right-hand side as the integrand and asking what its antiderivative is — gives three brand-new integral formulas. None of these integrands looks trigonometric at all: they involve square roots and polynomials. Yet their antiderivatives are inverse trigonometric functions.

> [!NOTE] Remark
> You might wonder why there are only three formulas from six inverse trigonometric functions. The other three, $\arccos x$, $\operatorname{arccot} x$, and $\operatorname{arccsc} x$, have derivatives that are simply the negatives of the three shown above. For example, $\dfrac{d}{dx}[\arccos x] =
>     -\dfrac{1}{\sqrt{1-x^2}}$. So their antiderivatives are just $-\arcsin x + C$, $-\arctan x + C$, and $-\operatorname{arcsec} x + C$ respectively. In practice, only the three positive forms are needed.

#### The Three Core Formulas

The following proposition states the three fundamental integration formulas that arise from inverse trigonometric derivatives. These must be memorised.

> [!THEOREM] Proposition: Inverse Trigonometric Integral Formulas
> Let $a > 0$. Then $$\begin{aligned} \int \frac{1}{\sqrt{a^{2} - x^{2}}}\, dx &= \arcsin\!\left(\frac{x}{a}\right) + C, \\[10pt] \int \frac{1}{a^{2} + x^{2}}\, dx &= \frac{1}{a}\arctan\!\left(\frac{x}{a}\right) + C, \\[10pt] \int \frac{1}{x\sqrt{x^{2} - a^{2}}}\, dx &= \frac{1}{a}\operatorname{arcsec}\!\left(\frac{|x|}{a}\right) + C. \end{aligned}$$

Each formula is a consequence of differentiating its right-hand side. We verify formulas the equation and the equation below.

> [!PROOF] Proof of Formula the equation
> Let $F(x) = \arcsin\!\left(\dfrac{x}{a}\right)$. Applying the chain rule with $u = \tfrac{x}{a}$: $$F'(x) = \frac{1}{\sqrt{1 - \left(\frac{x}{a}\right)^{2}}} \cdot \frac{1}{a} = \frac{1}{\sqrt{\frac{a^{2} - x^{2}}{a^{2}}}} \cdot \frac{1}{a} = \frac{a}{\sqrt{a^{2} - x^{2}}} \cdot \frac{1}{a} = \frac{1}{\sqrt{a^{2} - x^{2}}}.$$ This matches the integrand, confirming the equation.

> [!PROOF] Proof of Formula the equation
> Let $G(x) = \dfrac{1}{a}\arctan\!\left(\dfrac{x}{a}\right)$. Applying the chain rule: $$G'(x) = \frac{1}{a} \cdot \frac{1}{1 + \left(\frac{x}{a}\right)^{2}} \cdot \frac{1}{a} = \frac{1}{a^{2}} \cdot \frac{a^{2}}{a^{2} + x^{2}} = \frac{1}{a^{2} + x^{2}}.$$ This matches the integrand, confirming the equation.

> [!NOTE] Remark
> Notice the factor of $\dfrac{1}{a}$ in formula the equation. This is a critical detail that is easy to overlook. When $a = 1$ the formula reduces to the familiar special case $\displaystyle\int \frac{1}{1+x^2}\,dx = \arctan x + C$, but whenever $a \neq 1$ the $\dfrac{1}{a}$ factor must appear in front of $\arctan$. The same applies to formula the equation. A reliable check is to differentiate the result and verify it equals the original integrand.

#### What to Look For

The skill in applying these formulas lies entirely in recognition: looking at an integrand and identifying which of the three forms it matches. The following table summarises the key features to look for.

| What you see | Formula | Result |
|:---:|:---:|:---:|
| $\dfrac{1}{\sqrt{a^{2} - x^{2}}}$ | the equation | $\arcsin\!\left(\dfrac{x}{a}\right) + C$ |
| $\dfrac{1}{a^{2} + x^{2}}$ | the equation | $\dfrac{1}{a}\arctan\!\left(\dfrac{x}{a}\right) + C$ |
| $\dfrac{1}{x\sqrt{x^{2} - a^{2}}}$ | the equation | $\dfrac{1}{a}\operatorname{arcsec}\!\left(\dfrac{\lvert x\rvert}{a}\right) + C$ |

#### Completing the Square

When the denominator is a quadratic $ax^2 + bx + c$ with $b \neq 0$, neither standard form applies immediately because of the linear term. The technique of **completing the square** rewrites the quadratic into the form $(x + h)^2 + k^2$, which matches formula the equation after a simple substitution. Given $ax^2 + bx + c$, factor out $a$ first if $a \neq 1$, then write $$x^{2} + \frac{b}{a}x + \frac{c}{a}
= \left(x + \frac{b}{2a}\right)^{2} + \left(\frac{c}{a} - \frac{b^{2}}{4a^{2}}\right).$$ The resulting expression $(x + h)^2 + k^2$ then matches the denominator $a^2 + u^2$ in formula the equation with $u = x + h$ and $a = k$.

#### Summary of Formulas

The following table collects all key results for quick reference.

| Integral | Result |
|:---:|:---:|
| $\displaystyle\int \frac{1}{\sqrt{1 - x^{2}}}\, dx$ | $\arcsin x + C$ |
| $\displaystyle\int \frac{1}{\sqrt{a^{2} - x^{2}}}\, dx$ | $\arcsin\!\left(\dfrac{x}{a}\right) + C$ |
| $\displaystyle\int \frac{1}{1 + x^{2}}\, dx$ | $\arctan x + C$ |
| $\displaystyle\int \frac{1}{a^{2} + x^{2}}\, dx$ | $\dfrac{1}{a}\arctan\!\left(\dfrac{x}{a}\right) + C$ |
| $\displaystyle\int \frac{1}{x\sqrt{x^{2}-a^{2}}}\, dx$ | $\dfrac{1}{a}\operatorname{arcsec}\!\left(\dfrac{\lvert x\rvert}{a}\right) + C$ |

> [!NOTE]
>
> Three things to check before applying a formula from this section. First, **identify $a$ correctly**: $a$ is the square root of the constant term, not the constant term itself — in $\sqrt{25 - x^2}$, we have $a = 5$, not $a = 25$. Second, **check the coefficient of $x^2$**: if it is not $1$, use substitution to reduce to standard form first. Third, **check for a linear term**: if the quadratic has a term $bx$ with $b \neq 0$, complete the square before applying any formula.
>

#### Trigonometric Substitution

Trigonometric substitution is used when an integral contains expressions of the form $\sqrt{a^{2} - x^{2}}$, $\sqrt{a^{2} + x^{2}}$, or $\sqrt{x^{2} - a^{2}}$. These radical expressions are awkward for standard substitution but collapse under the Pythagorean identities when an appropriate trigonometric substitution is made.

> [!THEOREM] Proposition: Trigonometric Substitution Table
> | Expression in Integrand | Substitution | Identity Used |
> |:---:|:---:|:---:|
> | $\sqrt{a^{2} - x^{2}}$ | $x = a\sin\theta$ | $1 - \sin^{2}\theta = \cos^{2}\theta$ |
> | $\sqrt{a^{2} + x^{2}}$ | $x = a\tan\theta$ | $1 + \tan^{2}\theta = \sec^{2}\theta$ |
> | $\sqrt{x^{2} - a^{2}}$ | $x = a\sec\theta$ | $\sec^{2}\theta - 1 = \tan^{2}\theta$ |

> [!NOTE] Remark
> After substituting and integrating, the result will be in terms of $\theta$. Always convert back to $x$ using a reference triangle drawn from the original substitution. If the radical appears in the denominator, add a condition restricting it from equalling zero; for example, if $\sqrt{a^2 - x^2}$ is a denominator, state that $|x| \neq a$.
>
> It is worth noting that when the integrand is simply $\dfrac{1}{\sqrt{a^2 - x^2}}$, $\dfrac{1}{a^2 + x^2}$, or $\dfrac{1}{x\sqrt{x^2 - a^2}}$ with no additional factors, trigonometric substitution will work but is unnecessarily long. These special cases produce **inverse trigonometric functions** as their antiderivatives and are handled more efficiently by the direct formulas developed in the next section. Trigonometric substitution is most valuable when the radical appears multiplied by other factors, raised to a power, or in a more complex expression.

### Worked Examples

> [!QUESTION]
> Evaluate each integral by direct application of the Inverse Trigonometric Integral Formulas proposition. No substitution is required; the only task is to identify $a$ correctly and select the matching formula.
>
> 1)  $\displaystyle\int \frac{1}{\sqrt{1 - x^{2}}}\, dx$
>
> 2)  $\displaystyle\int \frac{1}{1 + x^{2}}\, dx$
>
> 3)  $\displaystyle\int \frac{1}{\sqrt{9 - x^{2}}}\, dx$
>
> 4)  $\displaystyle\int \frac{1}{4 + x^{2}}\, dx$
>
> 5)  $\displaystyle\int \frac{1}{x\sqrt{x^{2} - 9}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{1}{\sqrt{1 - x^{2}}}\, dx$  
>     This matches formula the equation with $a = 1$: $$\int \frac{1}{\sqrt{1 - x^{2}}}\, dx = \arcsin x + C.$$
>
> 2)  $\displaystyle\int \frac{1}{1 + x^{2}}\, dx$  
>     This matches formula the equation with $a = 1$: $$\int \frac{1}{1 + x^{2}}\, dx = \arctan x + C.$$
>
> 3)  $\displaystyle\int \frac{1}{\sqrt{9 - x^{2}}}\, dx$  
>     Rewrite $\sqrt{9 - x^{2}} = \sqrt{3^{2} - x^{2}}$, so $a = 3$. Applying formula the equation, $$\int \frac{1}{\sqrt{9 - x^{2}}}\, dx = \arcsin\!\left(\frac{x}{3}\right) + C.$$
>
> 4)  $\displaystyle\int \frac{1}{4 + x^{2}}\, dx$  
>     Rewrite $4 + x^{2} = 2^{2} + x^{2}$, so $a = 2$. Applying formula the equation, $$\int \frac{1}{4 + x^{2}}\, dx = \frac{1}{2}\arctan\!\left(\frac{x}{2}\right) + C.$$
>
> 5)  $\displaystyle\int \frac{1}{x\sqrt{x^{2} - 9}}\, dx$  
>     Rewrite $\sqrt{x^2 - 9} = \sqrt{x^2 - 3^2}$, so $a = 3$. Applying formula the equation, $$\int \frac{1}{x\sqrt{x^{2} - 9}}\, dx = \frac{1}{3}\operatorname{arcsec}\!\left(\frac{|x|}{3}\right) + C.$$

> [!QUESTION]
> Evaluate each integral. Each integrand contains a numerical constant in the numerator; factor it out first and then apply the appropriate formula directly.
>
> 1)  $\displaystyle\int \frac{5}{\sqrt{16 - x^{2}}}\, dx$
>
> 2)  $\displaystyle\int \frac{3}{25 + x^{2}}\, dx$
>
> 3)  $\displaystyle\int \frac{-2}{\sqrt{1 - x^{2}}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{5}{\sqrt{16 - x^{2}}}\, dx$  
>     Factor out the constant $5$ and identify $a = 4$ from $\sqrt{16 - x^2} = \sqrt{4^2 - x^2}$: $$\int \frac{5}{\sqrt{16 - x^{2}}}\, dx = 5\int \frac{1}{\sqrt{4^{2} - x^{2}}}\, dx = 5\arcsin\!\left(\frac{x}{4}\right) + C.$$
>
> 2)  $\displaystyle\int \frac{3}{25 + x^{2}}\, dx$  
>     Factor out the constant $3$ and identify $a = 5$ from $25 + x^2 = 5^2 + x^2$: $$\int \frac{3}{25 + x^{2}}\, dx = 3\int \frac{1}{5^{2} + x^{2}}\, dx = \frac{3}{5}\arctan\!\left(\frac{x}{5}\right) + C.$$
>
> 3)  $\displaystyle\int \frac{-2}{\sqrt{1 - x^{2}}}\, dx$  
>     Factor out the constant $-2$: $$\int \frac{-2}{\sqrt{1 - x^{2}}}\, dx = -2\int \frac{1}{\sqrt{1 - x^{2}}}\, dx = -2\arcsin x + C.$$

> [!QUESTION]
> Evaluate each integral using an algebraic substitution to reduce the integrand to one of the three standard forms. Parts (a) and (b) involve a coefficient on $x^2$; parts (c) and (d) require recognising a composite expression as a perfect square.
>
> 1)  $\displaystyle\int \frac{1}{\sqrt{1 - 9x^{2}}}\, dx$
>
> 2)  $\displaystyle\int \frac{1}{4 + 9x^{2}}\, dx$
>
> 3)  $\displaystyle\int \frac{x}{\sqrt{1 - x^{4}}}\, dx$
>
> 4)  $\displaystyle\int \frac{e^{x}}{1 + e^{2x}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{1}{\sqrt{1 - 9x^{2}}}\, dx$  
>     The coefficient on $x^2$ prevents direct matching. Let $u = 3x$, so $du = 3\,dx$ and $dx = \dfrac{du}{3}$: $$\int \frac{1}{\sqrt{1 - 9x^{2}}}\, dx = \int \frac{1}{\sqrt{1 - u^{2}}} \cdot \frac{du}{3} = \frac{1}{3}\arcsin u + C = \frac{1}{3}\arcsin(3x) + C.$$
>
> 2)  $\displaystyle\int \frac{1}{4 + 9x^{2}}\, dx$  
>     Let $u = 3x$, so $du = 3\,dx$ and $dx = \dfrac{du}{3}$: $$\int \frac{1}{4 + 9x^{2}}\, dx = \int \frac{1}{4 + u^{2}} \cdot \frac{du}{3} = \frac{1}{3} \cdot \frac{1}{2}\arctan\!\left(\frac{u}{2}\right) + C = \frac{1}{6}\arctan\!\left(\frac{3x}{2}\right) + C.$$
>
> 3)  $\displaystyle\int \frac{x}{\sqrt{1 - x^{4}}}\, dx$  
>     Since $x^4 = (x^2)^2$, let $u = x^{2}$, so $du = 2x\,dx$ and $x\,dx = \dfrac{du}{2}$: $$\int \frac{x}{\sqrt{1 - x^{4}}}\, dx = \int \frac{1}{\sqrt{1 - u^{2}}} \cdot \frac{du}{2} = \frac{1}{2}\arcsin u + C = \frac{1}{2}\arcsin(x^{2}) + C.$$
>
> 4)  $\displaystyle\int \frac{e^{x}}{1 + e^{2x}}\, dx$  
>     Since $e^{2x} = (e^x)^2$, let $u = e^{x}$, so $du = e^{x}\,dx$: $$\int \frac{e^{x}}{1 + e^{2x}}\, dx = \int \frac{du}{1 + u^{2}} = \arctan u + C = \arctan(e^{x}) + C.$$
>
> **Remark.**
>
> Examples (c) and (d) show that the variable inside the inverse trigonometric result does not have to be a plain $x$ — it can be $x^2$, $e^x$, or any expression arising from a valid substitution. The key is always to find $u = g(x)$ such that the integral in $u$ matches one of the three standard forms.
>

> [!QUESTION]
> Evaluate each integral. Each integrand requires a substitution to clear an awkward coefficient before the standard formula can be applied. Part (c) additionally requires factoring a constant out of the radical to expose the correct structure.
>
> 1)  $\displaystyle\int \frac{e^{x}}{\sqrt{1 - e^{2x}}}\, dx$
>
> 2)  $\displaystyle\int \frac{1}{1 + 3x^{2}}\, dx$
>
> 3)  $\displaystyle\int \frac{dy}{y\sqrt{5y^{2} - 3}}$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{e^{x}}{\sqrt{1 - e^{2x}}}\, dx$  
>     Since $e^{2x} = (e^x)^2$, the integrand has the form $\dfrac{1}{\sqrt{1 - u^{2}}}$ with $u = e^x$. Let $u = e^x$, so $du = e^x\,dx$: $$\int \frac{e^{x}}{\sqrt{1 - e^{2x}}}\, dx = \int \frac{du}{\sqrt{1 - u^{2}}} = \arcsin u + C = \arcsin(e^{x}) + C.$$
>
> 2)  $\displaystyle\int \frac{1}{1 + 3x^{2}}\, dx$  
>     The coefficient $3$ prevents direct matching. To reduce to standard form, write $3x^2 = (\sqrt{3}\,x)^2$. Let $u = \sqrt{3}\,x$, so $du = \sqrt{3}\,dx$ and $dx = \dfrac{du}{\sqrt{3}}$: $$\int \frac{1}{1 + 3x^{2}}\, dx = \frac{1}{\sqrt{3}}\int \frac{du}{1 + u^{2}} = \frac{1}{\sqrt{3}}\arctan u + C = \frac{1}{\sqrt{3}}\arctan\!\left(\sqrt{3}\,x\right) + C.$$
>
> 3)  $\displaystyle\int \frac{dy}{y\sqrt{5y^{2} - 3}}$  
>     The integrand has the structure $\dfrac{1}{u\sqrt{u^2 - a^2}}$, but the coefficients on $y^2$ inside and outside the radical are not equal. Factor $3$ out of the radical to expose a perfect square: $$\sqrt{5y^{2} - 3} = \sqrt{3\!\left(\frac{5y^{2}}{3} - 1\right)} = \sqrt{3}\,\sqrt{\left(\frac{\sqrt{5}}{\sqrt{3}}\,y\right)^{\!2} - 1}.$$ The integral becomes $$\int \frac{dy}{y\sqrt{5y^{2}-3}} = \int \frac{dy}{\sqrt{3}\,y\,\sqrt{\!\left(\frac{\sqrt{5}}{\sqrt{3}}\,y\right)^{\!2}-1}}.$$ Let $u = \dfrac{\sqrt{5}}{\sqrt{3}}\,y$, so $du = \dfrac{\sqrt{5}}{\sqrt{3}}\,dy$ and $dy = \dfrac{\sqrt{3}}{\sqrt{5}}\,du$. Replacing $y = \dfrac{\sqrt{3}}{\sqrt{5}}\,u$ and substituting, $$= \int \frac{\dfrac{\sqrt{3}}{\sqrt{5}}\,du} {\sqrt{3}\cdot\dfrac{\sqrt{3}}{\sqrt{5}}\,u\cdot\sqrt{u^{2}-1}} = \frac{1}{\sqrt{3}}\int \frac{du}{u\sqrt{u^{2}-1}}.$$ Applying formula the equation with $a = 1$, $$\int \frac{dy}{y\sqrt{5y^{2}-3}} = \frac{1}{\sqrt{3}}\operatorname{arcsec}|u| + C = \frac{1}{\sqrt{3}}\operatorname{arcsec}\!\left(\frac{\sqrt{5}\,|y|}{\sqrt{3}}\right) + C.$$
>
> **Remark.**
>
> Part (b) illustrates a general principle: when the coefficient of $x^2$ is a positive constant $k$, write $kx^2 = (\sqrt{k}\,x)^2$ and substitute $u = \sqrt{k}\,x$. Part (c) shows the same idea applied to $\operatorname{arcsec}$: factor constants out of the radical to produce the form $\sqrt{u^2 - 1}$, then adjust for the substitution. In both cases the substitution is driven entirely by the need to match one of the three standard forms.
>

> [!QUESTION]
> Evaluate each integral by writing the numerator as a sum of two parts: one whose integral is a logarithm, and one that matches an inverse trigonometric formula directly.
>
> 1)  $\displaystyle\int \frac{2x + 3}{1 + x^{2}}\, dx$
>
> 2)  $\displaystyle\int \frac{x + 5}{\sqrt{1 - x^{2}}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{2x + 3}{1 + x^{2}}\, dx$  
>     Split the fraction into two terms: $$\int \frac{2x + 3}{1 + x^{2}}\, dx = \int \frac{2x}{1 + x^{2}}\, dx + \int \frac{3}{1 + x^{2}}\, dx.$$ For the first integral, the numerator $2x$ is the derivative of the denominator $1 + x^2$, so $\displaystyle\int \frac{2x}{1+x^2}\,dx = \ln(1+x^2) + C_1$. For the second, apply formula the equation with $a = 1$. Combining, $$\int \frac{2x + 3}{1 + x^{2}}\, dx = \ln(1 + x^{2}) + 3\arctan x + C.$$
>
> 2)  $\displaystyle\int \frac{x + 5}{\sqrt{1 - x^{2}}}\, dx$  
>     Split the fraction: $$\int \frac{x + 5}{\sqrt{1 - x^{2}}}\, dx = \int \frac{x}{\sqrt{1 - x^{2}}}\, dx + \int \frac{5}{\sqrt{1 - x^{2}}}\, dx.$$ For the first integral, let $u = 1 - x^{2}$, so $du = -2x\,dx$ and $x\,dx = -\dfrac{du}{2}$: $$\int \frac{x}{\sqrt{1 - x^{2}}}\, dx = -\frac{1}{2}\int u^{-1/2}\, du = -\sqrt{1 - x^{2}} + C_1.$$ For the second, apply formula the equation with $a = 1$. Combining, $$\int \frac{x + 5}{\sqrt{1 - x^{2}}}\, dx = -\sqrt{1 - x^{2}} + 5\arcsin x + C.$$

> [!QUESTION]
> Evaluate each integral. In each case the denominator (or expression under the radical) is a quadratic with a linear term. Complete the square first to reduce it to a standard form, then apply the appropriate formula.
>
> 1)  $\displaystyle\int \frac{1}{x^{2} + 6x + 13}\, dx$
>
> 2)  $\displaystyle\int \frac{1}{x^{2} - 4x + 8}\, dx$
>
> 3)  $\displaystyle\int \frac{1}{\sqrt{-x^{2} + 4x - 3}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{1}{x^{2} + 6x + 13}\, dx$  
>     Complete the square: halve the coefficient of $x$ to get $3$, square it to get $9$: $$x^{2} + 6x + 13 = (x + 3)^{2} + 4 = (x + 3)^{2} + 2^{2}.$$ Let $u = x + 3$, $du = dx$: $$\int \frac{du}{u^{2} + 2^{2}} = \frac{1}{2}\arctan\!\left(\frac{u}{2}\right) + C = \frac{1}{2}\arctan\!\left(\frac{x+3}{2}\right) + C.$$
>
> 2)  $\displaystyle\int \frac{1}{x^{2} - 4x + 8}\, dx$  
>     Complete the square: halve $-4$ to get $-2$, square it to get $4$: $$x^{2} - 4x + 8 = (x - 2)^{2} + 4 = (x - 2)^{2} + 2^{2}.$$ Let $u = x - 2$, $du = dx$: $$\int \frac{du}{u^{2} + 2^{2}} = \frac{1}{2}\arctan\!\left(\frac{u}{2}\right) + C = \frac{1}{2}\arctan\!\left(\frac{x-2}{2}\right) + C.$$
>
> 3)  $\displaystyle\int \frac{1}{\sqrt{-x^{2} + 4x - 3}}\, dx$  
>     Factor out $-1$ and complete the square: $$-x^{2} + 4x - 3 = -\!\left[(x-2)^{2} - 1\right] = 1 - (x-2)^{2}.$$ The integral becomes $\displaystyle\int \frac{dx}{\sqrt{1-(x-2)^{2}}}$. Let $u = x - 2$, $du = dx$: $$\int \frac{du}{\sqrt{1 - u^{2}}} = \arcsin u + C = \arcsin(x-2) + C.$$
>
> Completing the square is an algebraic skill, not a calculus skill. Once you are comfortable with it, every quadratic denominator (or quadratic under a square root) becomes a disguised version of the standard form.

> [!QUESTION]
> Evaluate each integral. Both require more than one preparatory step before an inverse trigonometric formula can be applied.
>
> 1)  $\displaystyle\int \frac{x\,dx}{x^{2}+6x+10}$
>
> 2)  $\displaystyle\int \frac{x^{2}+1}{x^{4}-x^{2}+1}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{x\,dx}{x^{2}+6x+10}$  
>     Complete the square in the denominator: $$x^{2}+6x+10 = (x+3)^{2}+1.$$ The numerator $x$ does not match the derivative of $(x+3)^{2}+1$, so rewrite $x = (x+3) - 3$ and split: $$\int\frac{x\,dx}{(x+3)^{2}+1} = \int\frac{(x+3)\,dx}{(x+3)^{2}+1} - 3\int\frac{dx}{(x+3)^{2}+1}.$$ For the first integral, the numerator $(x+3)$ is half the derivative of $(x+3)^{2}+1$, so it integrates as a logarithm. For the second, let $u = x+3$ and apply formula the equation with $a = 1$. Combining, $$\int\frac{x\,dx}{x^{2}+6x+10} = \frac{1}{2}\ln\!\bigl((x+3)^{2}+1\bigr) - 3\arctan(x+3) + C = \frac{1}{2}\ln(x^{2}+6x+10) - 3\arctan(x+3) + C.$$
>
> 2)  $\displaystyle\int \frac{x^{2}+1}{x^{4}-x^{2}+1}\, dx$  
>     Neither completing the square nor a standard substitution applies directly. Divide every term in the numerator and denominator by $x^{2}$: $$\frac{x^{2}+1}{x^{4}-x^{2}+1} = \frac{1+\dfrac{1}{x^{2}}}{x^{2}-1+\dfrac{1}{x^{2}}}.$$ The denominator can be written as a perfect square by observing that $$x^{2} - 1 + \frac{1}{x^{2}} = \left(x - \frac{1}{x}\right)^{2} + 1,$$ since $\left(x - \tfrac{1}{x}\right)^{2} = x^{2} - 2 + \tfrac{1}{x^{2}}$ and adding $1$ recovers the expression. The numerator $1 + \tfrac{1}{x^{2}}$ is exactly $\dfrac{d}{dx}\!\left(x - \tfrac{1}{x}\right)$. Let $u = x - \dfrac{1}{x}$, so $du = \left(1 + \dfrac{1}{x^{2}}\right)dx$: $$\int\frac{x^{2}+1}{x^{4}-x^{2}+1}\,dx = \int\frac{du}{u^{2}+1} = \arctan u + C = \arctan\!\left(x - \frac{1}{x}\right) + C.$$
>
> **Remark.**
>
> Part (a) combines completing the square with numerator splitting — two techniques from earlier examples used in sequence. Part (b) illustrates that dividing through by a power of $x$ can reveal hidden structure that no standard algebraic manipulation would otherwise expose. When a quartic denominator is symmetric in the sense that its coefficients read the same forwards and backwards, dividing by $x^{2}$ and looking for a perfect square in the result is always worth attempting.
>

> [!QUESTION]
> Use trigonometric substitution to evaluate each integral. Part (a) requires the half-angle identity after substitution; part (b) requires the integral of $\sec\theta$ and a back-substitution from a reference triangle.
>
> 1)  $\displaystyle\int \sqrt{4 - x^{2}}\, dx$
>
> 2)  $\displaystyle\int \frac{dx}{\sqrt{x^{2} - 16}}$

> [!SOLUTION]
> 1)  $\displaystyle\int \sqrt{4 - x^{2}}\, dx$  
>     The form $\sqrt{4 - x^2} = \sqrt{2^2 - x^2}$ suggests the substitution $x = 2\sin\theta$, so $dx = 2\cos\theta\, d\theta$ and $\sqrt{4 - x^{2}} = 2\cos\theta$. Substituting, $$\int \sqrt{4 - x^{2}}\, dx = \int 2\cos\theta \cdot 2\cos\theta\, d\theta = 4\int \cos^{2}\theta\, d\theta = 4\int \frac{1 + \cos 2\theta}{2}\, d\theta = 2\theta + \sin 2\theta + C.$$ Applying the double-angle identity $\sin 2\theta = 2\sin\theta\cos\theta$, $$= 2\theta + 2\sin\theta\cos\theta + C.$$ Converting back: from $x = 2\sin\theta$ we get $\sin\theta = \dfrac{x}{2}$, $\theta = \arcsin\!\left(\dfrac{x}{2}\right)$, and $\cos\theta = \dfrac{\sqrt{4-x^{2}}}{2}$. Therefore, $$\int \sqrt{4 - x^{2}}\, dx = 2\arcsin\!\left(\frac{x}{2}\right) + 2\cdot\frac{x}{2}\cdot\frac{\sqrt{4-x^{2}}}{2} + C = 2\arcsin\!\left(\frac{x}{2}\right) + \frac{x\sqrt{4-x^{2}}}{2} + C.$$
>
> 2)  $\displaystyle\int \frac{dx}{\sqrt{x^{2} - 16}}$  
>     The form $\sqrt{x^2 - 16} = \sqrt{x^2 - 4^2}$ suggests the substitution $x = 4\sec\theta$, so $dx = 4\sec\theta\tan\theta\, d\theta$ and $$\sqrt{x^2 - 16} = \sqrt{16\sec^2\theta - 16} = 4\tan\theta.$$ Substituting, $$\int \frac{4\sec\theta\tan\theta\, d\theta}{4\tan\theta} = \int \sec\theta\, d\theta = \ln|\sec\theta + \tan\theta| + C.$$ Converting back: from $x = 4\sec\theta$ we have $\sec\theta = \dfrac{x}{4}$ and $\tan\theta = \dfrac{\sqrt{x^2 - 16}}{4}$. Therefore, $$\int \frac{dx}{\sqrt{x^{2} - 16}} = \ln\!\left|\frac{x}{4} + \frac{\sqrt{x^2-16}}{4}\right| + C = \ln\!\left|x + \sqrt{x^{2} - 16}\right| + C.$$

> [!QUESTION]
> Evaluate each definite integral and express the result as an exact value. Each answer is a simple rational multiple of $\pi$, reflecting the deep connection between inverse trigonometric antiderivatives and angle measure.
>
> 1)  $\displaystyle\int_{0}^{1} \frac{1}{\sqrt{1 - x^{2}}}\, dx$
>
> 2)  $\displaystyle\int_{0}^{1} \frac{1}{1 + x^{2}}\, dx$
>
> 3)  $\displaystyle\int_{0}^{\sqrt{3}} \frac{1}{1 + x^{2}}\, dx$
>
> 4)  $\displaystyle\int_{1/2}^{1} \frac{1}{\sqrt{1 - x^{2}}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_{0}^{1} \frac{1}{\sqrt{1 - x^{2}}}\, dx$  
>     Applying formula the equation with $a = 1$, $$\int_{0}^{1} \frac{dx}{\sqrt{1 - x^{2}}} = \Big[\arcsin x\Big]_{0}^{1} = \arcsin(1) - \arcsin(0) = \frac{\pi}{2} - 0 = \frac{\pi}{2}.$$
>
> 2)  $\displaystyle\int_{0}^{1} \frac{1}{1 + x^{2}}\, dx$  
>     Applying formula the equation with $a = 1$, $$\int_{0}^{1} \frac{dx}{1 + x^{2}} = \Big[\arctan x\Big]_{0}^{1} = \arctan(1) - \arctan(0) = \frac{\pi}{4}.$$
>
> 3)  $\displaystyle\int_{0}^{\sqrt{3}} \frac{1}{1 + x^{2}}\, dx$  
>     Applying formula the equation with $a = 1$, $$\int_{0}^{\sqrt{3}} \frac{dx}{1 + x^{2}} = \Big[\arctan x\Big]_{0}^{\sqrt{3}} = \arctan(\sqrt{3}) - \arctan(0) = \frac{\pi}{3}.$$
>
> 4)  $\displaystyle\int_{1/2}^{1} \frac{1}{\sqrt{1 - x^{2}}}\, dx$  
>     Applying formula the equation with $a = 1$, $$\int_{1/2}^{1} \frac{dx}{\sqrt{1 - x^{2}}} = \Big[\arcsin x\Big]_{1/2}^{1} = \arcsin(1) - \arcsin\!\left(\tfrac{1}{2}\right) = \frac{\pi}{2} - \frac{\pi}{6} = \frac{\pi}{3}.$$
>
> **Remark.**
>
> The results in parts (a) and (b) are remarkable: these definite integrals produce exact multiples of $\pi$. This is not a coincidence. The inverse trigonometric functions are fundamentally connected to angles, and $\pi$ is the natural unit of angle measure. The result $\displaystyle\int_0^1 \frac{1}{1+x^2}\,dx =
>     \frac{\pi}{4}$ is among the most beautiful in all of calculus.
>

## Integrals of Hyperbolic Functions

### Core Insights

Just as the derivatives of hyperbolic functions mirror those of their trigonometric counterparts, so too do their antiderivatives. Reading each differentiation formula from right to left yields a corresponding integration formula directly. The six basic hyperbolic integral formulas are therefore immediate consequences of the derivatives established earlier in this chapter.

#### Basic Hyperbolic Integral Formulas

Recall from differentiation that $$\frac{d}{dx}[\sinh u] = \cosh u \cdot \frac{du}{dx}, \qquad
\frac{d}{dx}[\cosh u] = \sinh u \cdot \frac{du}{dx}, \qquad
\frac{d}{dx}[\tanh u] = \operatorname{sech}^{2} u \cdot \frac{du}{dx},$$ $$\frac{d}{dx}[\coth u] = -\operatorname{csch}^{2} u \cdot \frac{du}{dx}, \qquad
\frac{d}{dx}[\operatorname{sech} u] = -\operatorname{sech} u \tanh u \cdot \frac{du}{dx}, \qquad
\frac{d}{dx}[\operatorname{csch} u] = -\operatorname{csch} u \coth u \cdot \frac{du}{dx}.$$ Reading these right-to-left gives the six fundamental hyperbolic integral formulas.

> [!THEOREM] Proposition: Basic Hyperbolic Integral Formulas
> $$\begin{aligned} \int \sinh u\, du               &= \cosh u + C,                     \\[6pt] \int \cosh u\, du               &= \sinh u + C,                     \\[6pt] \int \operatorname{sech}^{2} u\, du    &= \tanh u + C,                   \\[6pt] \int \operatorname{csch}^{2} u\, du    &= -\coth u + C,                  \\[6pt] \int \operatorname{sech} u \tanh u\, du &= -\operatorname{sech} u + C, \\[6pt] \int \operatorname{csch} u \coth u\, du &= -\operatorname{csch} u + C. \end{aligned}$$

> [!NOTE] Remark
> Notice the sign pattern. The formulas for $\operatorname{csch}^2 u$, $\operatorname{sech} u \tanh u$, and $\operatorname{csch} u \coth u$ all carry negative signs. This is analogous to — but not identical to — the sign pattern in trigonometric integration. In particular, $\displaystyle\int \sinh u\, du = \cosh u + C$ carries a positive sign, whereas $\displaystyle\int \sin u\, du = -\cos u + C$ does not. Confusing the two is among the most common errors with hyperbolic integrals.

#### Integrals Involving Inverse Hyperbolic Functions

Just as certain algebraic integrands produce inverse trigonometric antiderivatives, a parallel family of algebraic integrands produces **inverse hyperbolic** antiderivatives. These arise from differentiating the logarithmic forms of the inverse hyperbolic functions. The four principal formulas are collected below.

> [!THEOREM] Proposition: Inverse Hyperbolic Integral Formulas
> Let $a > 0$. Then $$\begin{aligned} \int \frac{1}{\sqrt{u^{2} + a^{2}}}\, du &= \sinh^{-1}\!\left(\frac{u}{a}\right) + C, \\[10pt] \int \frac{1}{\sqrt{u^{2} - a^{2}}}\, du &= \cosh^{-1}\!\left(\frac{u}{a}\right) + C, \qquad u > a, \\[10pt] \int \frac{1}{a^{2} - u^{2}}\, du &= \frac{1}{a}\tanh^{-1}\!\left(\frac{u}{a}\right) + C, \qquad |u| < a, \\[10pt] \int \frac{1}{u\sqrt{a^{2} - u^{2}}}\, du &= \frac{1}{a}\operatorname{sech}^{-1}\!\left(\frac{u}{a}\right) + C, \qquad 0 < u < a. \end{aligned}$$

> [!NOTE] Remark
> These four formulas are the hyperbolic analogues of the three inverse trigonometric integral formulas from the previous section. A useful comparison: formula the equation handles $\sqrt{u^2 + a^2}$ in the denominator, whereas the inverse trigonometric formula handles $\sqrt{a^2 - u^2}$. The key difference is the sign between the two squared terms under the radical — a sum produces an inverse hyperbolic result, a difference produces an inverse trigonometric result.

#### Summary of Formulas

The following table collects all key results for quick reference.

| Integral | Result |
|:---:|:---:|
| $\displaystyle\int \sinh u\, du$ | $\cosh u + C$ |
| $\displaystyle\int \cosh u\, du$ | $\sinh u + C$ |
| $\displaystyle\int \operatorname{sech}^{2} u\, du$ | $\tanh u + C$ |
| $\displaystyle\int \operatorname{csch}^{2} u\, du$ | $-\coth u + C$ |
| $\displaystyle\int \operatorname{sech} u \tanh u\, du$ | $-\operatorname{sech} u + C$ |
| $\displaystyle\int \operatorname{csch} u \coth u\, du$ | $-\operatorname{csch} u + C$ |
| $\displaystyle\int \frac{1}{\sqrt{u^{2} + a^{2}}}\, du$ | $\sinh^{-1}\!\left(\dfrac{u}{a}\right) + C$ |
| $\displaystyle\int \frac{1}{\sqrt{u^{2} - a^{2}}}\, du$ | $\cosh^{-1}\!\left(\dfrac{u}{a}\right) + C$ |
| $\displaystyle\int \frac{1}{a^{2} - u^{2}}\, du$ | $\dfrac{1}{a}\tanh^{-1}\!\left(\dfrac{u}{a}\right) + C$ |
| $\displaystyle\int \frac{1}{u\sqrt{a^{2} - u^{2}}}\, du$ | $\dfrac{1}{a}\operatorname{sech}^{-1}\!\left(\dfrac{u}{a}\right) + C$ |

### Worked Examples

> [!QUESTION]
> Evaluate each integral.
>
> 1)  $\displaystyle\int \sinh 3x\, dx$
>
> 2)  $\displaystyle\int \cosh(2x - 1)\, dx$
>
> 3)  $\displaystyle\int \operatorname{sech}^{2}(5x)\, dx$
>
> 4)  $\displaystyle\int \operatorname{sech}(x)\tanh(x)\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \sinh 3x\, dx$  
>     Let $u = 3x$, so $du = 3\,dx$ and $dx = \dfrac{du}{3}$: $$\begin{aligned} \int \sinh 3x\, dx &= \frac{1}{3}\int \sinh u\, du = \frac{1}{3}\cosh u + C = \frac{1}{3}\cosh 3x + C. \end{aligned}$$
>
> 2)  $\displaystyle\int \cosh(2x - 1)\, dx$  
>     Let $u = 2x - 1$, so $du = 2\,dx$ and $dx = \dfrac{du}{2}$: $$\begin{aligned} \int \cosh(2x-1)\, dx &= \frac{1}{2}\int \cosh u\, du = \frac{1}{2}\sinh u + C = \frac{1}{2}\sinh(2x-1) + C. \end{aligned}$$
>
> 3)  $\displaystyle\int \operatorname{sech}^{2}(5x)\, dx$  
>     Let $u = 5x$, so $du = 5\,dx$ and $dx = \dfrac{du}{5}$: $$\begin{aligned} \int \operatorname{sech}^{2}(5x)\, dx &= \frac{1}{5}\int \operatorname{sech}^{2} u\, du = \frac{1}{5}\tanh u + C = \frac{1}{5}\tanh(5x) + C. \end{aligned}$$
>
> 4)  $\displaystyle\int \operatorname{sech}(x)\tanh(x)\, dx$  
>     Applying formula the equation directly, $$\int \operatorname{sech}(x)\tanh(x)\, dx = -\operatorname{sech}(x) + C.$$

> [!QUESTION]
> Evaluate $\displaystyle\int x^{2}\sinh(x^{3})\, dx$.

> [!SOLUTION]
> Let $u = x^{3}$, so $du = 3x^{2}\,dx$ and $x^{2}\,dx = \dfrac{du}{3}$: $$\begin{aligned} \int x^{2}\sinh(x^{3})\, dx &= \frac{1}{3}\int \sinh u\, du \\ &= \frac{1}{3}\cosh u + C \\ &= \frac{1}{3}\cosh(x^{3}) + C. \end{aligned}$$

> [!QUESTION]
> Evaluate each integral using the inverse hyperbolic formulas.
>
> 1)  $\displaystyle\int \frac{1}{9x^{2} + 25}\, dx$
>
> 2)  $\displaystyle\int \frac{e^{x}}{\sqrt{16 - e^{2x}}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int \frac{1}{9x^{2} + 25}\, dx$  
>     Factor $25$ from the denominator to expose the standard form: $$\int \frac{1}{9x^{2} + 25}\, dx = \int \frac{1}{25\!\left(\dfrac{9x^{2}}{25} + 1\right)}\, dx.$$ Let $u = \dfrac{3x}{5}$, so $du = \dfrac{3}{5}\,dx$ and $dx = \dfrac{5}{3}\,du$. Substituting, $$\begin{aligned} \int \frac{1}{9x^{2} + 25}\, dx &= \int \frac{1}{25(u^{2}+1)} \cdot \frac{5}{3}\, du \\ &= \frac{1}{15}\int \frac{du}{u^{2}+1} \\ &= \frac{1}{15} \cdot \frac{1}{1}\sinh^{-1}(u) + C \\ &= \frac{1}{3}\sinh^{-1}\!\left(\frac{3x}{5}\right) + C. \end{aligned}$$
>
> 2)  $\displaystyle\int \frac{e^{x}}{\sqrt{16 - e^{2x}}}\, dx$  
>     Rewrite the expression under the square root to expose the standard form: $$\sqrt{16 - e^{2x}} = \sqrt{16\!\left(1 - \frac{e^{2x}}{16}\right)} = 4\sqrt{1 - \left(\frac{e^{x}}{4}\right)^{2}}.$$ Let $u = \dfrac{e^{x}}{4}$, so $du = \dfrac{e^{x}}{4}\,dx$ and $e^{x}\,dx = 4\,du$. Substituting, $$\begin{aligned} \int \frac{e^{x}}{\sqrt{16 - e^{2x}}}\, dx &= \int \frac{4\,du}{4\sqrt{1 - u^{2}}} = \int \frac{du}{\sqrt{1 - u^{2}}} \\ &= \tanh^{-1}(u) + C = \frac{1}{4}\tanh^{-1}\!\left(\frac{e^{x}}{4}\right) + C. \end{aligned}$$

## Numerical Integration

### Core Insights

The Fundamental Theorem of Calculus provides an elegant method for evaluating definite integrals, but it depends on the existence of an antiderivative in closed form. Many integrands that arise naturally in applications — such as $e^{-x^2}$, $\dfrac{\sin x}{x}$, and $\sqrt{1 + x^4}$ — have no antiderivative expressible in terms of elementary functions. In other cases, the function may be known only through a table of measured values rather than a formula, making symbolic integration impossible altogether. Numerical integration addresses both situations by approximating the value of a definite integral to any desired degree of accuracy using only the values of the integrand at finitely many points.

The central idea in all numerical methods is the same: partition the interval $[a, b]$ into $n$ subintervals of equal width $$h = \Delta x = \frac{b - a}{n},$$ with partition points $x_0 = a,\, x_1,\, x_2,\, \ldots,\, x_n = b$, and approximate the integral by a weighted sum of function values at selected points within each subinterval. The methods differ in how they choose these points and what geometric shape they use to approximate the area over each subinterval.

#### The Midpoint Rule

The simplest approach is to approximate the area over each subinterval by a rectangle whose height is the value of the function at the *midpoint* of the subinterval. Let $\bar{x}_i = \dfrac{x_{i-1} + x_i}{2}$ denote the midpoint of the $i$-th subinterval. The Midpoint Rule approximation is

$$\int_a^b f(x)\, dx \approx M_n = h\sum_{i=1}^{n} f(\bar{x}_i)
    = h\bigl[f(\bar{x}_1) + f(\bar{x}_2) + \cdots + f(\bar{x}_n)\bigr].$$

Geometrically, each rectangle touches the curve at its midpoint rather than at either endpoint, which tends to balance the overestimate on one side of the midpoint against the underestimate on the other. For this reason, the Midpoint Rule is generally more accurate than using either the left or right endpoint, and it turns out to be more accurate than the Trapezoidal Rule by a factor of roughly $2$ for smooth functions.

![The Midpoint Rule, where each rectangle height is evaluated at the midpoint m_i of the subinterval; midpoints m_1, m_2, ](../../resources/images//numerical1.webp)

*The Midpoint Rule, where each rectangle height is evaluated at the midpoint $m_i$ of the subinterval; midpoints $m_1, m_2, m_3, m_4$ are marked on the $x$-axis.*

#### The Trapezoidal Rule

Rather than approximating the curve over each subinterval with a horizontal line, the Trapezoidal Rule connects consecutive points on the curve with a straight line segment, forming a trapezoid. The area of the trapezoid over $[x_{i-1}, x_i]$ is $\dfrac{h}{2}[f(x_{i-1}) + f(x_i)]$. Summing these trapezoids yields

$$\int_a^b f(x)\, dx \approx T_n = \frac{h}{2}\bigl[f(x_0) + 2f(x_1) + 2f(x_2) + \cdots + 2f(x_{n-1}) + f(x_n)\bigr].$$

The factor of $2$ on the interior points arises because each interior partition point $x_i$ is shared by two adjacent trapezoids and therefore contributes twice. The endpoints $x_0 = a$ and $x_n = b$ each belong to only one trapezoid and carry a factor of $1$.

![The Trapezoidal Rule with n = 4 subintervals. Consecutive points on the curve are joined by straight lines, and the area](../../resources/images//numerical2.webp)

*The Trapezoidal Rule with $n = 4$ subintervals. Consecutive points on the curve are joined by straight lines, and the area beneath each resulting trapezoid is summed. Where the curve is concave up, the trapezoids overestimate the true area; where concave down, they underestimate.*

#### Simpson’s Rule

The Midpoint and Trapezoidal Rules approximate the integrand with piecewise constant or piecewise linear functions respectively. Simpson’s Rule achieves higher accuracy by fitting a *quadratic* (parabolic) arc through three consecutive points on the curve — two endpoints and the midpoint of a pair of adjacent subintervals. For this reason, Simpson’s Rule requires $n$ to be *even*.

Over each pair of subintervals $[x_{i-2}, x_i]$, the area under the fitted parabola is $$\frac{h}{3}\bigl[f(x_{i-2}) + 4f(x_{i-1}) + f(x_i)\bigr].$$ Summing over all pairs gives Simpson’s Rule:

$$\int_a^b f(x)\, dx \approx S_n = \frac{h}{3}\bigl[f(x_0) + 4f(x_1) + 2f(x_2) + 4f(x_3) + \cdots + 4f(x_{n-1}) + f(x_n)\bigr],$$

where the coefficients follow the pattern $1,\, 4,\, 2,\, 4,\, 2,\, \ldots,\, 2,\, 4,\, 1$.

#### Error Bounds

Each method introduces an approximation error that decreases as $n$ increases. If $f$ is sufficiently differentiable on $[a, b]$, the errors in the three methods are bounded by

$$\begin{aligned}
    |E_M| &\leq \frac{K_2(b-a)^3}{24n^2}, \\[6pt]
    |E_T| &\leq \frac{K_2(b-a)^3}{12n^2}, \\[6pt]
    |E_S| &\leq \frac{K_4(b-a)^5}{180n^4}, 
\end{aligned}$$

where $K_2 = \max_{x \in [a,b]} |f''(x)|$ and $K_4 = \max_{x \in [a,b]} |f^{(4)}(x)|$.

Several important observations follow from these bounds. First, the Midpoint and Trapezoidal Rules both have errors of order $O(1/n^2)$, meaning that doubling $n$ reduces the error by a factor of approximately $4$. Comparing equations the equation and the equation, the Midpoint Rule error bound is exactly half that of the Trapezoidal Rule, confirming the earlier claim that the Midpoint Rule is roughly twice as accurate. Second, Simpson’s Rule has error of order $O(1/n^4)$: doubling $n$ reduces the error by a factor of approximately $16$, making it far more efficient for smooth functions. For a polynomial of degree $3$ or less, $f^{(4)} = 0$ and Simpson’s Rule is *exact*, regardless of $n$.

> [!NOTE] Key Observation
> The error bounds require knowledge of the maximum of $|f''|$ or $|f^{(4)}|$, which may itself be difficult to determine. In practice, the bounds are used in two ways: to choose $n$ large enough in advance to guarantee a prescribed accuracy, or to confirm after the fact that a computed approximation lies within an acceptable tolerance. When the derivatives are difficult to bound analytically, the error can instead be estimated by comparing $T_n$ and $M_n$ directly, since for smooth functions $S_{2n} \approx \dfrac{2M_n + T_n}{3}$ — a relationship that also explains how Simpson’s Rule can be derived as a weighted combination of the Midpoint and Trapezoidal Rules.

### Worked Examples

> [!QUESTION]
> Approximate the following integral using (a) the Midpoint Rule, (b) the Trapezoidal Rule, and (c) Simpson’s Rule, with $n = 6$. Use at least six decimal places throughout. $$\int_1^7 \frac{1}{x^3 + 1}\, dx.$$

> [!SOLUTION]
> With $a = 1$, $b = 7$, and $n = 6$, the subinterval width is $$h = \frac{7 - 1}{6} = 1.$$ The partition points are $x_0 = 1,\; x_1 = 2,\; x_2 = 3,\; x_3 = 4,\; x_4 = 5,\; x_5 = 6,\; x_6 = 7$, and the midpoints of the subintervals are $\bar{x}_i = 1.5,\; 2.5,\; 3.5,\; 4.5,\; 5.5,\; 6.5$.
>
> The required function values are collected in the table below.
>
> | $x_i$ | $f(x_i) = \dfrac{1}{x_i^3+1}$ |        $\bar{x}_i$         |
> |:-----:|:-----------------------------:|:--------------------------:|
> |  $1$  |          $0.500000$           |                            |
> |  $2$  |          $0.111111$           | $1.5 \;\to\; f = 0.228571$ |
> |  $3$  |          $0.035714$           | $2.5 \;\to\; f = 0.060151$ |
> |  $4$  |          $0.015385$           | $3.5 \;\to\; f = 0.022793$ |
> |  $5$  |          $0.007937$           | $4.5 \;\to\; f = 0.010855$ |
> |  $6$  |          $0.004608$           | $5.5 \;\to\; f = 0.005975$ |
> |  $7$  |          $0.002907$           | $6.5 \;\to\; f = 0.003628$ |
>
> 1)  **Midpoint Rule.** Applying the equation with $h = 1$, $$\begin{aligned} M_6 &= 1\cdot\bigl[0.228571 + 0.060151 + 0.022793 + 0.010855 + 0.005975 + 0.003628\bigr] \\ &\approx 0.331973. \end{aligned}$$
>
> 2)  **Trapezoidal Rule.** Applying the equation, $$\begin{aligned} T_6 &= \frac{1}{2}\bigl[f(1) + 2f(2) + 2f(3) + 2f(4) + 2f(5) + 2f(6) + f(7)\bigr]\\ &= \frac{1}{2}\bigl[0.500000 + 0.222222 + 0.071428 + 0.030770 + 0.015874 + 0.009216 + 0.002907\bigr]\\ &= \frac{1}{2}(0.852417) \approx 0.426209. \end{aligned}$$
>
> 3)  **Simpson’s Rule.** Applying the equation with the coefficient pattern $1,4,2,4,2,4,1$, $$\begin{aligned} S_6 &= \frac{1}{3}\bigl[f(1) + 4f(2) + 2f(3) + 4f(4) + 2f(5) + 4f(6) + f(7)\bigr]\\ &= \frac{1}{3}\bigl[0.500000 + 0.444444 + 0.071428 + 0.061540 + 0.015874 + 0.018432 + 0.002907\bigr]\\ &= \frac{1}{3}(1.114625) \approx 0.371542. \end{aligned}$$
>
> The true value (to six decimal places) is approximately $0.341300$. Simpson’s Rule produces the best approximation of the three, as expected from the error bounds.

> [!QUESTION]
> Approximate the following integral using (a) the Midpoint Rule, (b) the Trapezoidal Rule, and (c) Simpson’s Rule, with $n = 6$. $$\int_{-1}^{2} \sqrt{e^{-x^2} + 1}\, dx.$$

> [!SOLUTION]
> This integrand has no elementary antiderivative, making numerical integration necessary. With $a = -1$, $b = 2$, $n = 6$, $$h = \frac{2 - (-1)}{6} = 0.5.$$ The partition points are $x_i = -1,\; -0.5,\; 0,\; 0.5,\; 1,\; 1.5,\; 2$, and the midpoints are $$\bar{x}_i = -0.75,\; -0.25,\; 0.25,\; 0.75,\; 1.25,\; 1.75$$.
>
> |       $x_i$       | $f(x_i) = \sqrt{e^{-x_i^2}+1}$ |              $\bar{x}_i$               |
> |:-----------------:|:------------------------------:|:--------------------------------------:|
> |      $-1.00$      |           $1.169564$           |                                        |
> |      $-0.50$      |           $1.333717$           |      $-0.75 \;\to\; f = 1.252910$      |
> | $\phantom{-}0.00$ |           $1.414214$           |      $-0.25 \;\to\; f = 1.392629$      |
> | $\phantom{-}0.50$ |           $1.333717$           | $\phantom{-}0.25 \;\to\; f = 1.392629$ |
> | $\phantom{-}1.00$ |           $1.169564$           | $\phantom{-}0.75 \;\to\; f = 1.252910$ |
> | $\phantom{-}1.50$ |           $1.051380$           | $\phantom{-}1.25 \;\to\; f = 1.099823$ |
> | $\phantom{-}2.00$ |           $1.009117$           | $\phantom{-}1.75 \;\to\; f = 1.023117$ |
>
> 1)  **Midpoint Rule.** $$\begin{aligned} M_6 &= 0.5\cdot\bigl[1.252910 + 1.392629 + 1.392629 + 1.252910 + 1.099823 + 1.023117\bigr]\\ &= 0.5 \times 7.414018 \approx 3.707009. \end{aligned}$$
>
> 2)  **Trapezoidal Rule.** $$\begin{aligned} T_6 &= \frac{0.5}{2}\bigl[1.169564 + 2(1.333717) + 2(1.414214) + 2(1.333717)\\ &\quad\quad + 2(1.169564) + 2(1.051380) + 1.009117\bigr]\\ &= 0.25\bigl[1.169564 + 2.667434 + 2.828428 + 2.667434 + 2.339128 + 2.102760 + 1.009117\bigr]\\ &= 0.25 \times 14.783865 \approx 3.695966. \end{aligned}$$
>
> 3)  **Simpson’s Rule.** $$\begin{aligned} S_6 &= \frac{0.5}{3}\bigl[f(-1) + 4f(-0.5) + 2f(0) + 4f(0.5) + 2f(1) + 4f(1.5) + f(2)\bigr]\\ &= \frac{1}{6}\bigl[1.169564 + 5.334868 + 2.828428 + 5.334868 + 2.339128 + 4.205520 + 1.009117\bigr]\\ &= \frac{22.221493}{6} \approx 3.703582. \end{aligned}$$
>
> Note that the symmetry of the function about $x = 0$ is visible in the table: $f(-0.5) = f(0.5)$, $f(-1) = f(1)$, and similarly for the midpoints. Simpson’s Rule again yields the most accurate approximation, with $M_6$ and $T_6$ bracketing the true value from either side.

> [!QUESTION]
> Approximate the following integral using (a) the Midpoint Rule, (b) the Trapezoidal Rule, and (c) Simpson’s Rule, with $n = 8$. $$\int_0^4 \cos(1 + \sqrt{x})\, dx.$$

> [!SOLUTION]
> With $a = 0$, $b = 4$, $n = 8$, $$h = \frac{4 - 0}{8} = 0.5.$$ The partition points are $x_i = 0,\; 0.5,\; 1,\; \ldots,\; 4$, and the midpoints are $\bar{x}_i = 0.25,\; 0.75,\; \ldots,\; 3.75$. All values are collected below.
>
> | $x_i$ | $f(x_i) = \cos(1+\sqrt{x_i})$ |              $\bar{x}_i$               |
> |:-----:|:-----------------------------:|:--------------------------------------:|
> | $0.0$ |     $\phantom{-}0.540302$     |                                        |
> | $0.5$ |          $-0.129634$          | $0.25 \;\to\; f = \phantom{-}0.070737$ |
> | $1.0$ |          $-0.416147$          |      $0.75 \;\to\; f = -0.281733$      |
> | $1.5$ |          $-0.601815$          |      $1.25 \;\to\; f = -0.510155$      |
> | $2.0$ |          $-0.750988$          |      $1.75 \;\to\; f = -0.678401$      |
> | $2.5$ |          $-0.842836$          |      $2.25 \;\to\; f = -0.801144$      |
> | $3.0$ |          $-0.908633$          |      $2.75 \;\to\; f = -0.877583$      |
> | $3.5$ |          $-0.961262$          |      $3.25 \;\to\; f = -0.935720$      |
> | $4.0$ |          $-0.989992$          |      $3.75 \;\to\; f = -0.976084$      |
>
> 1)  **Midpoint Rule.** $$\begin{aligned} M_8 &= 0.5\cdot\bigl[0.070737 - 0.281733 - 0.510155 - 0.678401\\ &\quad\quad - 0.801144 - 0.877583 - 0.935720 - 0.976084\bigr]\\ &= 0.5 \times (-4.990083) \approx -2.495042. \end{aligned}$$
>
> 2)  **Trapezoidal Rule.** Using the coefficient pattern $1,2,2,\ldots,2,1$, $$\begin{aligned} T_8 &= \frac{0.5}{2}\bigl[f(0) + 2f(0.5) + 2f(1) + 2f(1.5) + 2f(2)\\ &\quad\quad + 2f(2.5) + 2f(3) + 2f(3.5) + f(4)\bigr]\\ &= 0.25\bigl[0.540302 - 0.259268 - 0.832294 - 1.203630 - 1.501976\\ &\quad\quad - 1.685672 - 1.817266 - 1.922524 - 0.989992\bigr]\\ &= 0.25 \times (-9.672320) \approx -2.418080. \end{aligned}$$
>
> 3)  **Simpson’s Rule.** Using the coefficient pattern $1,4,2,4,2,4,2,4,1$, $$\begin{aligned} S_8 &= \frac{0.5}{3}\bigl[f(0) + 4f(0.5) + 2f(1) + 4f(1.5) + 2f(2)\\ &\quad\quad + 4f(2.5) + 2f(3) + 4f(3.5) + f(4)\bigr]\\ &= \frac{1}{6}\bigl[0.540302 - 0.518536 - 0.832294 - 2.407260 - 1.501976\\ &\quad\quad - 3.371344 - 1.817266 - 3.845048 - 0.989992\bigr]\\ &= \frac{-14.743414}{6} \approx -2.457236. \end{aligned}$$
>
> The function $\cos(1 + \sqrt{x})$ decreases rapidly from positive to negative over $[0, 4]$, which explains why all three approximations are negative. The three results are close to one another, with Simpson’s Rule providing the most reliable estimate.

> [!QUESTION]
> Use the Trapezoidal Rule and Simpson’s Rule with $n = 4$ to approximate $\displaystyle\int_0^1 e^{x^2}\, dx$, and find an upper bound on the error in each approximation.

> [!SOLUTION]
> With $h = \dfrac{1-0}{4} = 0.25$, the partition points are $x_0=0,\; x_1=0.25,\;
> x_2=0.5,\; x_3=0.75,\; x_4=1$.
>
> | $x_i$  | $f(x_i) = e^{x_i^2}$ |
> |:------:|:--------------------:|
> | $0.00$ |      $1.000000$      |
> | $0.25$ |      $1.064494$      |
> | $0.50$ |      $1.284025$      |
> | $0.75$ |      $1.755784$      |
> | $1.00$ |      $2.718282$      |
>
> **Trapezoidal Rule.** $$\begin{aligned} T_4 &= \frac{0.25}{2}\bigl[1.000000 + 2(1.064494) + 2(1.284025) + 2(1.755784) + 2.718282\bigr]\\ &= 0.125\bigl[1.000000 + 2.128988 + 2.568050 + 3.511568 + 2.718282\bigr]\\ &= 0.125 \times 11.926888 \approx 1.490861. \end{aligned}$$
>
> **Simpson’s Rule.** $$\begin{aligned} S_4 &= \frac{0.25}{3}\bigl[1.000000 + 4(1.064494) + 2(1.284025) + 4(1.755784) + 2.718282\bigr]\\ &= \frac{1}{12}\bigl[1.000000 + 4.257976 + 2.568050 + 7.023136 + 2.718282\bigr]\\ &= \frac{17.567444}{12} \approx 1.463954. \end{aligned}$$
>
> **Error bounds.** We need $K_2 = \max_{x\in[0,1]}|f''(x)|$ and $K_4 = \max_{x\in[0,1]}|f^{(4)}(x)|$.
>
> Differentiating $f(x) = e^{x^2}$: $$f'(x) = 2xe^{x^2}, \qquad f''(x) = (4x^2 + 2)e^{x^2}.$$ Since $f''$ is increasing on $[0,1]$, its maximum is at $x = 1$: $$K_2 = f''(1) = 6e \approx 16.310.$$ From the equation, $$|E_T| \leq \frac{16.310 \times (1-0)^3}{12 \times 16} = \frac{16.310}{192} \approx 0.084948.$$
>
> For Simpson’s Rule, differentiating twice more gives $f^{(4)}(x) = (16x^4 + 48x^2 + 12)e^{x^2}$, which is also increasing on $[0,1]$, so $K_4 = f^{(4)}(1) = 76e \approx 206.636$.
>
> From the equation, $$|E_S| \leq \frac{206.636 \times (1-0)^5}{180 \times 256} = \frac{206.636}{46080} \approx 0.004484.$$
>
> The error bound for Simpson’s Rule is nearly twenty times smaller than that for the Trapezoidal Rule, despite using the same number of function evaluations, illustrating the superiority of Simpson’s Rule for smooth integrands.

## Improper Integrals

### Core Insights

Every definite integral studied so far has shared two properties: the interval of integration $[a, b]$ was finite, and the integrand was bounded on that interval. These conditions guaranteed that the Riemann sums converged and that the integral existed in the ordinary sense. Many integrals arising in mathematics, physics, and probability theory satisfy neither condition, the interval may extend to infinity, or the integrand may blow up at one or more points inside the interval. Such integrals are called **improper integrals**, and they require a limiting process before they can be evaluated or even declared to exist.

#### Type I: Infinite Limits of Integration

The first type of improper integral arises when one or both limits of integration are infinite. Since infinity is not a number, it cannot be substituted directly; instead, the infinite limit is replaced by a finite parameter $t$ and the limit $t \to \infty$ is taken after integration.

> [!DEFINITION] Type I Improper Integrals
> Let $f$ be continuous on $[a, \infty)$. The improper integral of $f$ over $[a, \infty)$ is defined as $$\int_{a}^{\infty} f(x)\, dx = \lim_{t \to \infty} \int_{a}^{t} f(x)\, dx.$$ Similarly, if $f$ is continuous on $(-\infty, b]$, $$\int_{-\infty}^{b} f(x)\, dx = \lim_{t \to -\infty} \int_{t}^{b} f(x)\, dx.$$ If both limits are infinite and $f$ is continuous on $(-\infty, \infty)$, choose any real number $c$ and write $$\int_{-\infty}^{\infty} f(x)\, dx = \int_{-\infty}^{c} f(x)\, dx + \int_{c}^{\infty} f(x)\, dx,$$ provided *both* integrals on the right converge.

In each case, the improper integral is said to **converge** if the limit exists and is finite, and to **diverge** if the limit is infinite or does not exist.

> [!NOTE] Remark
> The choice of $c$ in the equation does not affect convergence or the value of the integral, provided it is a finite real number. The most natural choice is $c = 0$, unless the integrand suggests otherwise. It is critical that the two halves are evaluated as *separate* limits — writing a single symmetric limit $\lim_{t\to\infty}\int_{-t}^{t}$ is a different (and weaker) notion called the Cauchy principal value, which can assign a finite value to integrals that genuinely diverge.

#### Type II: Discontinuous Integrands

The second type of improper integral arises when the integrand has a vertical asymptote — that is, $f(x) \to \pm\infty$ — at one or both endpoints of the interval, or at some interior point. Again, the idea is to replace the problematic point with a parameter and take a limit.

> [!DEFINITION] Type II Improper Integrals
> Let $f$ be continuous on $(a, b]$ with a vertical asymptote at $x = a$. Then $$\int_{a}^{b} f(x)\, dx = \lim_{t \to a^{+}} \int_{t}^{b} f(x)\, dx.$$ If instead $f$ is continuous on $[a, b)$ with a vertical asymptote at $x = b$, $$\int_{a}^{b} f(x)\, dx = \lim_{t \to b^{-}} \int_{a}^{t} f(x)\, dx.$$ If $f$ has a vertical asymptote at an interior point $c \in (a, b)$, split the integral: $$\int_{a}^{b} f(x)\, dx = \int_{a}^{c} f(x)\, dx + \int_{c}^{b} f(x)\, dx,$$ where each integral on the right is evaluated using the equation or the equation respectively. The full integral converges only if *both* parts converge.

> [!NOTE]
>
> A common error is to apply the Fundamental Theorem of Calculus directly to an integral whose integrand is discontinuous on the interval, without first recognising it as improper. For example, writing $$\int_{-1}^{1}\frac{dx}{x^2} = \left[-\frac{1}{x}\right]_{-1}^{1} = -2$$ is incorrect: the integrand $\frac{1}{x^2}$ has a vertical asymptote at $x = 0$, and the correct evaluation using the equation shows the integral diverges. Always inspect the integrand for discontinuities on $[a,b]$ before integrating.
>

#### The $p$-Integral

One of the most frequently encountered improper integrals is $\displaystyle\int_{1}^{\infty} \frac{1}{x^{p}}\,dx$, known as the **$p$-integral**. Its convergence depends entirely on the value of $p$, and the result serves as a benchmark for the comparison tests introduced below.

> [!THEOREM] Proposition: $p$-Integral Test
> $$\int_{1}^{\infty} \frac{dx}{x^{p}} \begin{cases} \text{converges to } \dfrac{1}{p-1} & \text{if } p > 1, \\[8pt] \text{diverges} & \text{if } p \leq 1. \end{cases}$$ Analogously, $$\int_{0}^{1} \frac{dx}{x^{p}} \begin{cases} \text{converges to } \dfrac{1}{1-p} & \text{if } p < 1, \\[8pt] \text{diverges} & \text{if } p \geq 1. \end{cases}$$

> [!PROOF]
> For the first statement, suppose $p \neq 1$. Then $$\int_{1}^{t} x^{-p}\,dx = \left[\frac{x^{1-p}}{1-p}\right]_{1}^{t} = \frac{t^{1-p} - 1}{1-p}.$$ If $p > 1$, then $1 - p < 0$, so $t^{1-p} \to 0$ as $t \to \infty$, giving the limit $\dfrac{1}{p-1}$. If $p < 1$, then $1 - p > 0$ and $t^{1-p} \to \infty$, so the integral diverges. For $p = 1$, $\displaystyle\int_1^t \frac{dx}{x} = \ln t \to \infty$. The second statement follows by a symmetric argument near $x = 0$.

#### Convergence Tests

When an improper integral cannot be evaluated in closed form, two comparison-based tests allow convergence or divergence to be determined without computing the integral explicitly.

> [!THEOREM] Direct Comparison Test
> Suppose $0 \leq f(x) \leq g(x)$ for all $x \geq a$.
>
> - If $\displaystyle\int_{a}^{\infty} g(x)\,dx$ converges, then $\displaystyle\int_{a}^{\infty} f(x)\,dx$ converges.
>
> - If $\displaystyle\int_{a}^{\infty} f(x)\,dx$ diverges, then $\displaystyle\int_{a}^{\infty} g(x)\,dx$ diverges.

> [!THEOREM] Limit Comparison Test
> Suppose $f(x) \geq 0$ and $g(x) > 0$ for all $x \geq a$, and suppose $$\lim_{x \to \infty} \frac{f(x)}{g(x)} = L,$$ where $0 < L < \infty$. Then $\displaystyle\int_{a}^{\infty} f(x)\,dx$ and $\displaystyle\int_{a}^{\infty} g(x)\,dx$ either both converge or both diverge.

> [!NOTE] Remark
> The Direct Comparison Test requires a pointwise inequality, which can sometimes be difficult to establish. The Limit Comparison Test is often more convenient: if the ratio $f(x)/g(x)$ tends to a positive finite limit, the two integrals share the same behaviour regardless of the constant. In practice, $g(x)$ is chosen as a $p$-integral or an exponential whose convergence is already known from The proposition. The tests above are stated for Type I integrals; analogous versions hold for Type II.

#### Summary of Procedure

When evaluating or classifying an improper integral, the following steps apply.

1.  **Identify the type.** Check whether the limits are infinite (Type I) or whether the integrand is discontinuous on $[a, b]$ (Type II). An integral may be improper in both senses simultaneously.

2.  **Split if necessary.** If both limits are infinite, or if there is an interior discontinuity, split into two integrals, each with exactly one problematic endpoint.

3.  **Replace the problematic endpoint with a parameter $t$ and integrate.**

4.  **Evaluate the limit.** If the limit exists and is finite, the integral converges to that value. Otherwise it diverges.

5.  **If a closed form is unavailable,** apply the Direct or Limit Comparison Test against a known benchmark integral.

### Worked Examples

> [!QUESTION]
> Evaluate each Type I improper integral, or state that it diverges. Each integral has an infinite upper or lower limit and is evaluated directly from the definition using the equation–the equation.
>
> 1)  $\displaystyle\int_{1}^{\infty} \frac{1}{x^{2}}\, dx$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{1}{\sqrt{x}}\, dx$
>
> 3)  $\displaystyle\int_{0}^{\infty} e^{-x}\, dx$
>
> 4)  $\displaystyle\int_{-\infty}^{\infty} \frac{1}{1 + x^{2}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_{1}^{\infty} \frac{dx}{x^{2}}$  
>     This is a $p$-integral with $p = 2 > 1$, so it converges. Evaluating directly, $$\int_{1}^{\infty} \frac{dx}{x^{2}} = \lim_{t \to \infty} \int_{1}^{t} x^{-2}\, dx = \lim_{t \to \infty} \left[-\frac{1}{x}\right]_{1}^{t} = \lim_{t \to \infty} \left(-\frac{1}{t} + 1\right) = 1.$$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{dx}{\sqrt{x}}$  
>     This is a $p$-integral with $p = \tfrac{1}{2} \leq 1$, so it diverges. Confirming, $$\int_{1}^{\infty} \frac{dx}{\sqrt{x}} = \lim_{t \to \infty} \left[2\sqrt{x}\right]_{1}^{t} = \lim_{t \to \infty} \left(2\sqrt{t} - 2\right) = \infty.$$
>
> 3)  $\displaystyle\int_{0}^{\infty} e^{-x}\, dx$  
>     $$\int_{0}^{\infty} e^{-x}\, dx = \lim_{t \to \infty} \left[-e^{-x}\right]_{0}^{t} = \lim_{t \to \infty} \left(-e^{-t} + 1\right) = 0 + 1 = 1.$$ The integral converges to $1$.
>
> 4)  $\displaystyle\int_{-\infty}^{\infty} \frac{dx}{1 + x^{2}}$  
>     Split at $c = 0$ and evaluate each half independently: $$\int_{0}^{\infty} \frac{dx}{1+x^{2}} = \lim_{t \to \infty}\left[\arctan x\right]_{0}^{t} = \frac{\pi}{2} - 0 = \frac{\pi}{2},$$ $$\int_{-\infty}^{0} \frac{dx}{1+x^{2}} = \lim_{t \to -\infty}\left[\arctan x\right]_{t}^{0} = 0 - \left(-\frac{\pi}{2}\right) = \frac{\pi}{2}.$$ Both halves converge, so $$\int_{-\infty}^{\infty} \frac{dx}{1 + x^{2}} = \frac{\pi}{2} + \frac{\pi}{2} = \pi.$$

> [!QUESTION]
> Evaluate each integral, or state that it diverges. Each integrand requires integration by parts before the limit can be taken.
>
> 1)  $\displaystyle\int_{0}^{\infty} x e^{-x}\, dx$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{\ln x}{x}\, dx$
>
> 3)  $\displaystyle\int_{0}^{\infty} e^{-x}\cos x\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_{0}^{\infty} x e^{-x}\, dx$  
>     Apply integration by parts with $u = x$ and $dv = e^{-x}\,dx$, so $du = dx$ and $v = -e^{-x}$: $$\int_{0}^{t} x e^{-x}\, dx = \left[-xe^{-x}\right]_{0}^{t} + \int_{0}^{t} e^{-x}\, dx = -te^{-t} + \left[-e^{-x}\right]_{0}^{t} = -te^{-t} - e^{-t} + 1.$$ Since $te^{-t} \to 0$ and $e^{-t} \to 0$ as $t \to \infty$ (by L’Hôpital’s rule for the first term), $$\int_{0}^{\infty} x e^{-x}\, dx = \lim_{t\to\infty}\left(-te^{-t} - e^{-t} + 1\right) = 1.$$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{\ln x}{x}\, dx$  
>     Let $u = \ln x$, so $du = \tfrac{dx}{x}$: $$\int_{1}^{t} \frac{\ln x}{x}\, dx = \left[\frac{(\ln x)^{2}}{2}\right]_{1}^{t} = \frac{(\ln t)^{2}}{2}.$$ As $t \to \infty$, $(\ln t)^{2} \to \infty$, so the integral **diverges**.
>
> 3)  $\displaystyle\int_{0}^{\infty} e^{-x}\cos x\, dx$  
>     Let $I = \displaystyle\int_{0}^{t} e^{-x}\cos x\,dx$. Apply integration by parts twice. First pass with $u = \cos x$, $dv = e^{-x}\,dx$: $$I = \left[-e^{-x}\cos x\right]_{0}^{t} - \int_{0}^{t} e^{-x}\sin x\, dx.$$ Second pass on the remaining integral with $u = \sin x$, $dv = e^{-x}\,dx$: $$\int_{0}^{t} e^{-x}\sin x\,dx = \left[-e^{-x}\sin x\right]_{0}^{t} + \int_{0}^{t} e^{-x}\cos x\,dx.$$ Substituting back and collecting, $$2I = \left[-e^{-x}(\cos x + \sin x)\right]_{0}^{t} = -e^{-t}(\cos t + \sin t) + 1.$$ Since $e^{-t}(\cos t + \sin t) \to 0$ as $t \to \infty$, $$\int_{0}^{\infty} e^{-x}\cos x\, dx = \frac{1}{2}.$$

> [!QUESTION]
> Evaluate each Type II improper integral, or state that it diverges. Each integrand has a vertical asymptote at one or more points on the interval; identify the location before applying the appropriate limit definition.
>
> 1)  $\displaystyle\int_{0}^{1} \frac{1}{\sqrt{x}}\, dx$
>
> 2)  $\displaystyle\int_{0}^{3} \frac{1}{(x-3)^{2}}\, dx$
>
> 3)  $\displaystyle\int_{-1}^{1} \frac{1}{x^{2/3}}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_{0}^{1} \frac{dx}{\sqrt{x}}$  
>     The integrand has a vertical asymptote at $x = 0$. Applying the equation, $$\int_{0}^{1} \frac{dx}{\sqrt{x}} = \lim_{t \to 0^{+}} \int_{t}^{1} x^{-1/2}\, dx = \lim_{t \to 0^{+}} \left[2\sqrt{x}\right]_{t}^{1} = \lim_{t \to 0^{+}} \left(2 - 2\sqrt{t}\right) = 2.$$ This is consistent with the $p$-Integral Test proposition: $p = \tfrac{1}{2} < 1$ on $(0, 1]$, so the integral converges.
>
> 2)  $\displaystyle\int_{0}^{3} \frac{dx}{(x-3)^{2}}$  
>     The integrand has a vertical asymptote at $x = 3$, the right endpoint. Applying the equation, $$\int_{0}^{3} \frac{dx}{(x-3)^{2}} = \lim_{t \to 3^{-}} \left[-\frac{1}{x-3}\right]_{0}^{t} = \lim_{t \to 3^{-}} \left(-\frac{1}{t-3} - \frac{1}{3}\right).$$ Since $t \to 3^{-}$ means $t - 3 \to 0^{-}$, we have $-\dfrac{1}{t-3} \to +\infty$. The integral **diverges**.
>
> 3)  $\displaystyle\int_{-1}^{1} \frac{dx}{x^{2/3}}$  
>     The integrand $x^{-2/3}$ has a vertical asymptote at $x = 0$, an interior point. Split using the equation: $$\int_{-1}^{1} x^{-2/3}\, dx = \int_{-1}^{0} x^{-2/3}\, dx + \int_{0}^{1} x^{-2/3}\, dx.$$ For the right piece, $$\int_{0}^{1} x^{-2/3}\, dx = \lim_{t \to 0^{+}} \left[3x^{1/3}\right]_{t}^{1} = \lim_{t \to 0^{+}}\left(3 - 3t^{1/3}\right) = 3.$$ Since $x^{-2/3}$ is an even function, the left piece equals $3$ by symmetry. Both parts converge, so $$\int_{-1}^{1} x^{-2/3}\, dx = 3 + 3 = 6.$$

> [!QUESTION]
> Each of the following integrals is improper in more than one way. Identify all sources of impropriety, split the integral appropriately, and evaluate or determine convergence.
>
> 1)  $\displaystyle\int_{0}^{\infty} \frac{1}{\sqrt{x}(1+x)}\, dx$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}}$

> [!SOLUTION]
> 1)  $\displaystyle\int_{0}^{\infty} \frac{dx}{\sqrt{x}(1+x)}$  
>     This integral is improper at both endpoints: the integrand behaves like $x^{-1/2}$ near $x = 0$ (Type II), and the upper limit is infinite (Type I). Split at $x = 1$: $$\int_{0}^{\infty} \frac{dx}{\sqrt{x}(1+x)} = \int_{0}^{1} \frac{dx}{\sqrt{x}(1+x)} + \int_{1}^{\infty} \frac{dx}{\sqrt{x}(1+x)}.$$ For both pieces, use the substitution $u = \sqrt{x}$, so $x = u^{2}$ and $dx = 2u\,du$: $$\int \frac{dx}{\sqrt{x}(1+x)} = \int \frac{2u\,du}{u(1+u^{2})} = 2\int \frac{du}{1+u^{2}} = 2\arctan u + C = 2\arctan\!\sqrt{x} + C.$$ Evaluating the first piece, $$\int_{0}^{1} \frac{dx}{\sqrt{x}(1+x)} = \lim_{t \to 0^{+}}\left[2\arctan\!\sqrt{x}\right]_{t}^{1} = 2\cdot\frac{\pi}{4} - 0 = \frac{\pi}{2}.$$ Evaluating the second piece, $$\int_{1}^{\infty} \frac{dx}{\sqrt{x}(1+x)} = \lim_{t \to \infty}\left[2\arctan\!\sqrt{x}\right]_{1}^{t} = 2\cdot\frac{\pi}{2} - 2\cdot\frac{\pi}{4} = \frac{\pi}{2}.$$ Both parts converge, so $$\int_{0}^{\infty} \frac{dx}{\sqrt{x}(1+x)} = \frac{\pi}{2} + \frac{\pi}{2} = \pi.$$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}}$  
>     The integrand has a vertical asymptote at $x = 1$ (Type II) and an infinite upper limit (Type I). Split at $x = 2$: $$\int_{1}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}} = \int_{1}^{2} \frac{dx}{x\sqrt{x^{2}-1}} + \int_{2}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}}.$$ From the inverse trigonometric integral formulas with $a = 1$, $$\int \frac{dx}{x\sqrt{x^{2}-1}} = \operatorname{arcsec}|x| + C.$$ For the first piece, $$\int_{1}^{2} \frac{dx}{x\sqrt{x^{2}-1}} = \lim_{t \to 1^{+}}\left[\operatorname{arcsec} x\right]_{t}^{2} = \operatorname{arcsec}2 - \operatorname{arcsec}1 = \frac{\pi}{3} - 0 = \frac{\pi}{3}.$$ For the second piece, $$\int_{2}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}} = \lim_{t \to \infty}\left[\operatorname{arcsec} x\right]_{2}^{t} = \frac{\pi}{2} - \frac{\pi}{3} = \frac{\pi}{6}.$$ Both parts converge, so $$\int_{1}^{\infty} \frac{dx}{x\sqrt{x^{2}-1}} = \frac{\pi}{3} + \frac{\pi}{6} = \frac{\pi}{2}.$$

> [!QUESTION]
> Use a comparison test to determine whether each integral converges or diverges. No exact evaluation is required; select an appropriate benchmark and justify the conclusion.
>
> 1)  $\displaystyle\int_{1}^{\infty} \frac{1}{\sqrt{x^{3}+1}}\, dx$
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{x+1}{\sqrt{x^{4}-x}}\, dx$
>
> 3)  $\displaystyle\int_{2}^{\infty} \frac{1}{\ln x}\, dx$

> [!SOLUTION]
> 1)  $\displaystyle\int_{1}^{\infty} \frac{dx}{\sqrt{x^{3}+1}}$  
>     For large $x$, the $+1$ inside the radical is negligible compared to $x^3$, so the integrand behaves like $x^{-3/2}$. Apply the Limit Comparison Test with $g(x) = x^{-3/2}$: $$\lim_{x\to\infty}\frac{\dfrac{1}{\sqrt{x^{3}+1}}}{\dfrac{1}{x^{3/2}}} = \lim_{x\to\infty}\sqrt{\frac{x^{3}}{x^{3}+1}} = 1.$$ Since $L = 1 \in (0, \infty)$ and $\displaystyle\int_{1}^{\infty} x^{-3/2}\,dx$ converges ($p = \tfrac{3}{2} > 1$), the given integral **converges**.
>
> 2)  $\displaystyle\int_{1}^{\infty} \frac{x+1}{\sqrt{x^{4}-x}}\, dx$  
>     For large $x$, the numerator behaves like $x$ and the denominator like $\sqrt{x^{4}} = x^{2}$, so the integrand behaves like $x^{-1}$. Apply the Limit Comparison Test with $g(x) = x^{-1}$: $$\lim_{x\to\infty}\frac{\dfrac{x+1}{\sqrt{x^{4}-x}}}{\dfrac{1}{x}} = \lim_{x\to\infty}\frac{x(x+1)}{\sqrt{x^{4}-x}} = \lim_{x\to\infty}\sqrt{\frac{x^{4}+2x^{3}+x^{2}}{x^{4}-x}} = 1.$$ Since $L = 1 \in (0, \infty)$ and $\displaystyle\int_{1}^{\infty} x^{-1}\,dx$ diverges ($p = 1$), the given integral **diverges**.
>
> 3)  $\displaystyle\int_{2}^{\infty} \frac{dx}{\ln x}$  
>     For $x \geq 2$, we have $\ln x \leq x$, and therefore $\dfrac{1}{\ln x} \geq \dfrac{1}{x}$. Apply the Direct Comparison Test: since $\displaystyle\int_{2}^{\infty}\frac{dx}{x}$ diverges and $\dfrac{1}{\ln x} \geq \dfrac{1}{x} > 0$ for all $x \geq 2$, the given integral **diverges**.
>
> **Remark.**
>
> Part (c) illustrates an important principle: $\ln x$ grows more slowly than any positive power of $x$, so $\dfrac{1}{\ln x}$ decays more slowly than $\dfrac{1}{x^{p}}$ for every $p > 0$. In particular it decays too slowly for convergence. This is a useful heuristic when classifying integrals whose integrands involve logarithms at infinity — when in doubt, compare against $\dfrac{1}{x}$.
>

## Summary

This chapter has covered a number of integration techniques. The core idea is to help us understand how changes in functions leads to other convenient techniques. Methods that work for one form of expressions might be complicated or fail completely in the other form. This understanding combined with everything we’ve looked at in the previous chapters will help us understand the applications in the chapter that follows.

## Chapter Review

For problems 1 – 21 evaluate the given integral.

1.  $\displaystyle \int 4x^6 - 2x^3 + 7x - 4 \, dx$

2.  $\displaystyle \int z^7 - 48z^{11} - 5z^{16} \, dz$

3.  $\displaystyle \int 10t^{-3} + 12t^{-9} + 4t^3 \, dt$

4.  $\displaystyle \int w^{-2} + 10w^{-5} - 8 \, dw$

5.  $\displaystyle \int 12 \, dy$

6.  $\displaystyle \int \sqrt{w} + 10 \sqrt[3]{w^3} \, dw$

7.  $\displaystyle \int \sqrt{x^7} - 7 \sqrt[7]{x^5} + 17 \sqrt[14]{x^{16}} \, dx$

8.  $\displaystyle \int \frac{4}{x^2} + 2 - \frac{1}{8x^3} \, dx$

9.  $\displaystyle \int \frac{7}{3y^9} + \frac{1}{y^{10}} - \frac{2}{\sqrt{y^4}} \, dy$

10. $\displaystyle \int (t^2 - 1)(4 + 3t) \, dt$

11. $\displaystyle \int \sqrt{z} \left( z^2 - \frac{1}{4z} \right) \, dz$

12. $\displaystyle \int \frac{z^8 - 6z^5 + 4z^3 - 2}{z^4} \, dz$

13. $\displaystyle \int \frac{x^4 - \sqrt[3]{x}}{6\sqrt{x}} \, dx$

14. $\displaystyle \int \sin(x) + 10 \csc^2(x) \, dx$

15. $\displaystyle \int 2 \cos(w) - \sec(w) \tan(w) \, dw$

16. $\displaystyle \int 12 + \csc(\theta)[\sin(\theta) + \csc(\theta)] \, d\theta$

17. $\displaystyle \int 4e^z + 15 - \frac{1}{6z} \, dz$

18. $\displaystyle \int t^3 - \frac{e^{-t} - 4}{e^{-t}} \, dt$

19. $\displaystyle \int \frac{6}{w^3} - \frac{2}{w} \, dw$

20. $\displaystyle \int \frac{1}{1 + x^2} + \frac{12}{\sqrt{1 - x^2}} \, dx$

21. $\displaystyle \int 6 \cos(z) + \frac{4}{\sqrt{1 - z^2}} \, dz$

For problems 22 – 34 evaluate the given integral.

22. $\displaystyle \int (8x - 12) (4x^2 - 12x)^4 \, dx$

23. $\displaystyle \int 3t^{-4} (2 + 4t^{-3})^{-7} \, dt$

24. $\displaystyle \int (3 - 4w) (4w^2 - 6w + 7)^{10} \, dw$

25. $\displaystyle \int 5(z - 4) \sqrt{z^2 - 8z} \, dz$

26. $\displaystyle \int 90x^2 \sin (2 + 6x^3) \, dx$

27. $\displaystyle \int \sec (1 - z) \tan (1 - z) \, dz$

28. $\displaystyle \int (15t^{-2} - 5t) \cos (6t^{-1} + t^2) \, dt$

29. $\displaystyle \int (7y - 2y^3) e^{y^4 - 7y^2} \, dy$

30. $\displaystyle \int \frac{4w + 3}{4w^2 + 6w - 1} \, dw$

31. $\displaystyle \int (\cos (3t) - t^2) (\sin (3t) - t^3)^5 \, dt$

32. $\displaystyle \int 4 \left( \frac{1}{z} - e^{-z} \right) \cos (e^{-z} + \ln z) \, dz$

33. $\displaystyle \int \sec^2 (v) e^{1 + \tan(v)} \, dv$

34. $\displaystyle \int 10 \sin (2x) \cos (2x) \sqrt{\cos^2 (2x) - 5} \, dx$

35. $\displaystyle \int \frac{\csc (x) \cot (x)}{2 - \csc (x)} \, dx$

36. $\displaystyle \int \frac{6}{7 + y^2} \, dy$

37. $\displaystyle \int \frac{1}{\sqrt{4 - 9w^2}} \, dw$

[//]: # (separator)

38. Evaluate each of the following integrals.

    1.  $\displaystyle \int \frac{3x}{1 + 9x^2} \, dx$

    2.  $\displaystyle \int \frac{3x}{(1 + 9x^2)^4} \, dx$

    3.  $\displaystyle \int \frac{3}{1 + 9x^2} \, dx$

Evaluate each of the following integrals, if possible. If it is not possible clearly explain why it is not possible to evaluate the integral.

39. $\displaystyle \int_{1}^{6} 12x^3 - 9x^2 + 2 \, dx$

40. $\displaystyle \int_{-2}^{1} 5z^2 - 7z + 3 \, dz$

41. $\displaystyle \int_{0}^{3} 15w^4 - 13w^2 + w \, dw$

42. $\displaystyle \int_{1}^{4} \frac{8}{\sqrt{t}} - 12\sqrt{t^3} \, dt$

43. $\displaystyle \int_{1}^{2} \frac{1}{7z} + \frac{\sqrt[3]{z}}{4} - \frac{1}{2z^3} \, dz$

44. $\displaystyle \int_{-2}^{4} x^6 - x^4 + \frac{1}{x^2} \, dx$

45. $\displaystyle \int_{-4}^{-1} x^2 (3 - 4x) \, dx$

46. $\displaystyle \int_{2}^{3} \frac{2y^3 - 6y^2}{y^2} \, dy$

47. $\displaystyle \int_{0}^{\pi/2} 7\sin(t) - 2\cos(t) \, dt$

48. $\displaystyle \int_{0}^{\pi} \sec(z) \tan(z) - 1 \, dz$

49. $\displaystyle \int_{\pi/4}^{\pi/2} 2\sec^2(w) - 8\csc(w)\cot(w) \, dw$

Evaluate each of the following integrals, if possible. If it is not possible clearly explain why it is not possible to evaluate the integral.

50. $\displaystyle \int_{0}^{1} 3 (4x + x^4) (10x^2 + x^5 - 2)^6 \, dx$

51. $\displaystyle \int_{0}^{\frac{\pi}{4}} \frac{8 \cos(2t)}{\sqrt{9 - 5 \sin(2t)}} \, dt$

52. $\displaystyle \int_{\pi}^{0} \sin(z) \cos^3(z) \, dz$

53. $\displaystyle \int_{1}^{4} \sqrt{w} e^{1 - \sqrt{w^2}} \, dw$

54. $\displaystyle \int_{-4}^{-1} \left( \sqrt{5 - 2y} + \frac{7}{5 - 2y} \right) dy$

55. $\displaystyle \int_{-1}^{2} x^3 + e^{\frac{1}{2}x} \, dx$

56. $\displaystyle \int_{\pi}^{3\pi} 6 \sin(2w) - 7 \cos(w) \, dw$

57. $\displaystyle \int_{1}^{5} \frac{2x^3 + x}{x^4 + x^2 + 1} - \frac{x}{x^2 - 4} \, dx$

58. $\displaystyle \int_{-2}^{0} t \sqrt{3 + t^2} + \frac{3}{(6t - 1)^2} \, dt$

59. $\displaystyle \int_{-2}^{1} (2 - z)^3 + \sin(\pi z) [3 + 2 \cos(\pi z)]^3 \, dz$

Evaluate each of the following integrals.

60. $\displaystyle \int \sin^3 \left( \frac{2}{3}x \right) \cos^4 \left( \frac{2}{3}x \right) \, dx$

61. $\displaystyle \int \sin^5 (3z) \cos^5 (3z) \, dz$

62. $\displaystyle \int \cos^4 (2t) \, dt$

63. $\displaystyle \int_0^{2\pi} \cos^3 \left( \frac{1}{2}w \right) \sin^5 \left( \frac{1}{2}w \right) \, dw$

64. $\displaystyle \int \sec^6 (3y) \tan^2 (3y) \, dy$

65. $\displaystyle \int \tan^3 (6x) \sec^{10} (6x) \, dx$

66. $\displaystyle \int_0^{\pi/4} \tan^7 (z) \sec^3 (z) \, dz$

67. $\displaystyle \int \cos (3t) \sin (8t) \, dt$

68. $\displaystyle \int_1^3 \sin (8x) \sin (x) \, dx$

69. $\displaystyle \int \cot (10z) \csc^4 (10z) \, dz$

70. $\displaystyle \int \csc^5 \left( \frac{1}{4}w \right) \cot^4 \left( \frac{1}{4}w \right) \, dw$

71. $\displaystyle \int \frac{\sec^4 (2t)}{\tan^9 (2t)} \, dt$

72. $\displaystyle \int \frac{2 + 7 \sin^3 (z)}{\cos^2 (z)} \, dz$

73. $\displaystyle \int [9 \sin^5 (3x) - 2 \cos^3 (3x)] \csc^4 (3x) \, dx$

For Exercises 74–81 use a trig substitution to evaluate the given integral.

74. $\displaystyle \int \frac{\sqrt{x^2 + 16}}{x^4} \, dx$

75. $\displaystyle \int \sqrt{1 - 7w^2} \, dw$

76. $\displaystyle \int t^3 (3t^2 - 4)^{\frac{5}{2}} \, dt$

77. $\displaystyle \int_{-7}^{-5} \frac{2}{y^4 \sqrt{y^2 - 25}} \, dy$

78. $\displaystyle \int_{1}^{4} 2z^5 \sqrt{2 + 9z^2} \, dz$

79. $\displaystyle \int \frac{1}{\sqrt{9x^2 - 36x + 37}} \, dx$

80. $\displaystyle \int \frac{(z + 3)^5}{(40 - 6z - z^2)^{\frac{3}{2}}} \, dz$

81. $\displaystyle \int \cos(x) \sqrt{9 + 25 \sin^2(x)} \, dx$

Evaluate each of the following integrals.

82. $\displaystyle \int \frac{4}{x^2 + 5x - 14} \, dx$

83. $\displaystyle \int \frac{8 - 3t}{10t^2 + 13t - 3} \, dt$

84. $\displaystyle \int_{-1}^0 \frac{w^2 + 7w}{(w + 2)(w - 1)(w - 4)} \, dw$

85. $\displaystyle \int \frac{8}{3x^3 + 7x^2 + 4x} \, dx$

86. $\displaystyle \int_2^4 \frac{3z^2 + 1}{(z + 1)(z - 5)^2} \, dz$

87. $\displaystyle \int \frac{4x - 11}{x^3 - 9x^2} \, dx$

88. $\displaystyle \int \frac{z^2 + 2z + 3}{(z - 6)(z^2 + 4)} \, dz$

89. $\displaystyle \int \frac{8 + t + 6t^2 - 12t^3}{(3t^2 + 4)(t^2 + 7)} \, dt$

90. $\displaystyle \int \frac{6x^2 - 3x}{(x - 2)(x + 4)} \, dx$

91. $\displaystyle \int \frac{2 + w^4}{w^3 + 9w} \, dw$

Determine if each of the following integrals converge or diverge. If the integral converges determine its value.

92. $\displaystyle \int_{0}^{\infty} (1 + 2x) e^{-x} \, dx$

93. $\displaystyle \int_{-\infty}^{0} (1 + 2x) e^{-x} \, dx$

94. $\displaystyle \int_{-5}^{1} \frac{1}{10 + 2z} \, dz$

95. $\displaystyle \int_{1}^{2} \frac{4w}{\sqrt[3]{w^2 - 4}} \, dw$

96. $\displaystyle \int_{1}^{3} \sqrt{6 - y} \, dy$

97. $\displaystyle \int_{2}^{\infty} \frac{9}{(1 - 3z)^4} \, dz$

98. $\displaystyle \int_{0}^{4} \frac{x}{x^2 - 9} \, dx$

99. $\displaystyle \int_{-\infty}^{\infty} \frac{6w^3}{(w^4 + 1)^2} \, dw$

100. $\displaystyle \int_{1}^{4} \frac{1}{x^2 + x - 6} \, dx$

101. $\displaystyle \int_{-\infty}^{0} \frac{e^{\frac{1}{x}}}{x^2} \, dx$

[//]: # (separator)

102. $\displaystyle \int \frac{dx}{\sqrt{9 - x^2}}$

103. $\displaystyle \int \frac{dx}{x^2 + 4}$

104. $\displaystyle \int \frac{dx}{\sqrt{x^2 - 25}}$

105. $\displaystyle \int \frac{dx}{\sqrt{4x^2 + 9}}$

106. $\displaystyle \int \frac{dx}{\sqrt{5 - 2x^2}}$

107. $\displaystyle \int \frac{dx}{x^2 - 4x + 8}$

108. $\displaystyle \int \frac{dx}{\sqrt{9x^2 - 6x + 5}}$

109. $\displaystyle \int \frac{dx}{x\sqrt{9x^2 - 4}}$

Answers are available on page