---
id: mathematics.calculus.integration-inverse-trigonometric-and-hyperbolic
title: "Integration: Inverse Trigonometric and Hyperbolic Functions"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Integrals involving inverse trigonometric and hyperbolic functions, with fully worked examples."
order: 20
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.integration
  - mathematics.calculus.integration-exponential-logarithmic-and-trigonometric
  - mathematics.calculus.integration-numerical-improper-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

