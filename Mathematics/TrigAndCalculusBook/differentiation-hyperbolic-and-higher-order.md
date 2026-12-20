---
id: mathematics.calculus.differentiation-hyperbolic-and-higher-order
title: "Differentiation: Hyperbolic Functions, Higher Derivatives and Review"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Derivatives of hyperbolic functions, higher order differentiation, a summary and chapter review exercises."
order: 17
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.differentiation
  - mathematics.calculus.differentiation-techniques
  - mathematics.calculus.differentiation-exponential-and-implicit
  - mathematics.calculus.differentiation-logarithmic-and-inverse-trig
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Derivatives of Hyperbolic Functions

### Core Insights

Hyperbolic functions are special combinations of exponential functions that arise frequently in calculus, differential equations, and applications involving hanging cables, heat flow, and relativity. Despite their name suggesting a connection to hyperbolas (just as trigonometric functions relate to circles), they share many similar properties with trigonometric functions.

These functions are formed by taking specific combinations of the exponential functions $e^x$ and $e^{-x}$. The two fundamental hyperbolic functions are the hyperbolic sine and hyperbolic cosine, from which all others can be derived.

> [!DEFINITION] Hyperbolic Sine and Cosine
> For any real number $x$, the hyperbolic sine and hyperbolic cosine are defined as: $$\begin{aligned} \sinh x &= \frac{e^x - e^{-x}}{2}\\[0.5em] \cosh x &= \frac{e^x + e^{-x}}{2} \end{aligned}$$
>
> The notation $\sinh x$ is read as "cinch $x$" or "the hyperbolic sine of $x$", and $\cosh x$ is read as "kosh $x$" or "the hyperbolic cosine of $x$".

From these two basic functions, we can define four additional hyperbolic functions, analogous to how we define tangent, cotangent, secant, and cosecant from sine and cosine:

> [!DEFINITION] Other Hyperbolic Functions
> $$\begin{aligned} \tanh x &= \frac{\sinh x}{\cosh x} = \frac{e^x - e^{-x}}{e^x + e^{-x}} \quad \text{(hyperbolic tangent)}\\[0.5em] \coth x &= \frac{\cosh x}{\sinh x} = \frac{e^x + e^{-x}}{e^x - e^{-x}} \quad \text{(hyperbolic cotangent)}\\[0.5em] \operatorname{sech} x &= \frac{1}{\cosh x} = \frac{2}{e^x + e^{-x}} \quad \text{(hyperbolic secant)}\\[0.5em] \operatorname{csch} x &= \frac{1}{\sinh x} = \frac{2}{e^x - e^{-x}} \quad \text{(hyperbolic cosecant)} \end{aligned}$$
>
> These are pronounced "tanch," "cotanch," "seech," and "coseech," respectively.

#### Identities of Hyperbolic Functions

Like trigonometric functions, hyperbolic functions satisfy numerous identities. Many of these identities parallel those of trigonometric functions, though some signs differ.

> [!THEOREM] Fundamental Hyperbolic Identities
> $$\begin{aligned} \sinh(-x) &= -\sinh x\\ \cosh(-x) &= \cosh x \\ \cosh^2 x - \sinh^2 x &= 1\\ \sinh(x + y) &= \sinh x \cosh y + \cosh x \sinh y\\ \cosh(x + y) &= \cosh x \cosh y + \sinh x \sinh y\\ \sinh(x - y) &= \sinh x \cosh y - \cosh x \sinh y\\ \cosh(x - y) &= \cosh x \cosh y - \sinh x \sinh y\\ \sinh 2x &= 2\sinh x \cosh x\\ \cosh 2x &= \cosh^2 x + \sinh^2 x = 2\cosh^2 x - 1 = 1 + 2\sinh^2 x \end{aligned}$$

Let’s prove one of the fundamental identities to see how these work. Prove that $\cosh^2 x - \sinh^2 x = 1$. Just like proofs of trigonometric identities, we will choose to convert into the other. In this case, we will use the Left Hand Side.

Starting with the definitions of $\sinh x$ and $\cosh x$, $$\begin{aligned}
    \cosh^2 x - \sinh^2 x &= \left(\frac{e^x + e^{-x}}{2}\right)^2 - \left(\frac{e^x - e^{-x}}{2}\right)^2\\[0.5em]
    &= \frac{(e^x + e^{-x})^2}{4} - \frac{(e^x - e^{-x})^2}{4}\\[0.5em]
    &= \frac{e^{2x} + 2e^x e^{-x} + e^{-2x}}{4} - \frac{e^{2x} - 2e^x e^{-x} + e^{-2x}}{4}\\[0.5em]
    &= \frac{e^{2x} + 2 + e^{-2x} - e^{2x} + 2 - e^{-2x}}{4}\\[0.5em]
    &= \frac{4}{4} = 1.
\end{aligned}$$

#### Hyperbolic Functions

The derivatives of hyperbolic functions can be obtained by expressing them in terms of $e^x$ and $e^{-x}$ and then differentiating. These derivatives are remarkably similar to those of trigonometric functions.

#### Derivative of Hyperbolic Sine

Let’s find $\dfrac{d}{dx}[\sinh x]$.

Starting with $\sinh x = \dfrac{e^x - e^{-x}}{2}$, $$\begin{aligned}
    \frac{d}{dx}[\sinh x] &= \frac{d}{dx}\left[\frac{e^x - e^{-x}}{2}\right]\\[0.5em]
    &= \frac{1}{2} \cdot \frac{d}{dx}[e^x - e^{-x}]\\[0.5em]
    &= \frac{1}{2}(e^x - (-1)e^{-x})\\[0.5em]
    &= \frac{1}{2}(e^x + e^{-x})\\[0.5em]
    &= \frac{e^x + e^{-x}}{2}\\[0.5em]
    &= \cosh x.
\end{aligned}$$

#### Derivative of Hyperbolic Cosine

Similarly, for $\cosh x = \dfrac{e^x + e^{-x}}{2}$, $$\begin{aligned}
    \frac{d}{dx}[\cosh x] &= \frac{d}{dx}\left[\frac{e^x + e^{-x}}{2}\right]\\[0.5em]
    &= \frac{1}{2} \cdot \frac{d}{dx}[e^x + e^{-x}]\\[0.5em]
    &= \frac{1}{2}(e^x + (-1)e^{-x})\\[0.5em]
    &= \frac{1}{2}(e^x - e^{-x})\\[0.5em]
    &= \frac{e^x - e^{-x}}{2}\\[0.5em]
    &= \sinh x.
\end{aligned}$$

Notice the beautiful symmetry: the derivative of $\sinh x$ is $\cosh x$, and the derivative of $\cosh x$ is $\sinh x$.

#### Derivative of Hyperbolic Tangent

For $\tanh x = \dfrac{\sinh x}{\cosh x}$, we’ll use the quotient rule.

Let $u = \sinh x$ and $v = \cosh x$, so $u' = \cosh x$ and $v' = \sinh x$.

Applying the quotient rule, $$\begin{aligned}
    \frac{d}{dx}[\tanh x] &= \frac{\cosh x \cdot \cosh x - \sinh x \cdot \sinh x}{\cosh^2 x}\\[0.5em]
    &= \frac{\cosh^2 x - \sinh^2 x}{\cosh^2 x}\\[0.5em]
    &= \frac{1}{\cosh^2 x}\\[0.5em]
    &= \operatorname{sech}^2 x.
\end{aligned}$$

Here we used the identity $\cosh^2 x - \sinh^2 x = 1$.

#### Derivatives of the Remaining Functions

The derivatives of the other hyperbolic functions can be found using similar techniques. Here’s a complete summary:

> [!THEOREM] Derivatives of Hyperbolic Functions
> For a differentiable function $u = u(x)$:
>
> |                                                                         |                                                                                              |
> |:------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------|
> | $\dfrac{d}{dx}[\sinh u] = \cosh u \cdot \dfrac{du}{dx}$                 | $\dfrac{d}{dx}[\operatorname{csch} u] = -\operatorname{csch} u \coth u \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\cosh u] = \sinh u \cdot \dfrac{du}{dx}$                 | $\dfrac{d}{dx}[\operatorname{sech} u] = -\operatorname{sech} u \tanh u \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\tanh u] = \operatorname{sech}^2 u \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\coth u] = -\operatorname{csch}^2 u \cdot \dfrac{du}{dx}$                     |

> [!NOTE] Key Observation
> Notice that the derivatives of the hyperbolic co-functions (cosh, coth, csch) don’t have negative signs like their trigonometric counterparts, except for the reciprocal functions (sech and csch). Also note that any of the discussed methods can be used here.

#### Inverse Hyperbolic Functions

Just as we have inverse trigonometric functions, we can define inverse hyperbolic functions. These functions can be expressed in terms of natural logarithms, which makes them particularly useful in integration.

> [!DEFINITION] Inverse Hyperbolic Functions - Logarithmic Forms
> The inverse hyperbolic functions can be expressed as: $$\begin{aligned} \sinh^{-1} x &= \ln\left(x + \sqrt{x^2 + 1}\right), \quad x \in \mathbb{R}\\[0.5em] \cosh^{-1} x &= \ln\left(x + \sqrt{x^2 - 1}\right), \quad x \geq 1\\[0.5em] \tanh^{-1} x &= \frac{1}{2}\ln\left(\frac{1+x}{1-x}\right), \quad -1 < x < 1 \end{aligned}$$

Let’s derive the logarithmic form for $\sinh^{-1} x$ to see where these come from. We will do this by showing that $\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$.

Let $y = \sinh^{-1} x$, which means $x = \sinh y = \dfrac{e^y - e^{-y}}{2}$.

Multiplying both sides by $2e^y$, $$2xe^y = e^{2y} - 1.$$

Rearranging, $$e^{2y} - 2xe^y - 1 = 0.$$

This is a quadratic equation in $e^y$. Using the quadratic formula, where $a=1, b=-2x \text{ and }c=1$. $$\begin{aligned}
    e^y &= \frac{2x \pm \sqrt{4x^2 + 4}}{2}\\
    &= \frac{2x \pm 2\sqrt{x^2 + 1}}{2}\\
    &= x \pm \sqrt{x^2 + 1}.
\end{aligned}$$

Since $e^y > 0$ for all $y$, and $x - \sqrt{x^2 + 1} < 0$ for all $x$, we must take the positive sign: $$e^y = x + \sqrt{x^2 + 1}.$$

Taking the natural logarithm of both sides, $$y = \ln(x + \sqrt{x^2 + 1}).$$

Therefore, $$\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1}).$$

#### Derivatives of Inverse Hyperbolic Functions

We can find the derivatives of inverse hyperbolic functions using either implicit differentiation or by differentiating their logarithmic forms. Let’s demonstrate both methods for $\sinh^{-1} x$.

#### Method 1: Implicit Differentiation

Let $y = \sinh^{-1} x$, so $x = \sinh y$.

Differentiating both sides with respect to $x$, $$1 = \cosh y \cdot \frac{dy}{dx}.$$

Solving for $\frac{dy}{dx}$, $$\frac{dy}{dx} = \frac{1}{\cosh y}.$$

Now we need to express $\cosh y$ in terms of $x$. Using the identity $\cosh^2 y - \sinh^2 y = 1$, $$\cosh^2 y = 1 + \sinh^2 y = 1 + x^2.$$

Since $\cosh y > 0$ for all $y$, $$\cosh y = \sqrt{1 + x^2}.$$

Therefore, $$\frac{d}{dx}[\sinh^{-1} x] = \frac{1}{\sqrt{1 + x^2}}.$$

#### Method 2: Using Logarithmic Form

Starting with $y = \sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$, we differentiate using the chain rule.

Let $u = x + \sqrt{x^2 + 1}$, so $y = \ln u$ and $\dfrac{dy}{du} = \dfrac{1}{u}$.

Finding $\dfrac{du}{dx}$, $$\frac{du}{dx} = 1 + \frac{2x}{2\sqrt{x^2 + 1}} = 1 + \frac{x}{\sqrt{x^2 + 1}} = \frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}}.$$

Using the chain rule, $$\begin{aligned}
    \frac{dy}{dx} &= \frac{1}{u} \cdot \frac{du}{dx}\\
    &= \frac{1}{x + \sqrt{x^2 + 1}} \cdot \frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}}\\
    &= \frac{1}{\sqrt{x^2 + 1}}.
\end{aligned}$$

Both methods give the same result!

#### Summary of All Derivatives

Here are the derivatives of all six inverse hyperbolic functions:

> [!THEOREM] Derivatives of Inverse Hyperbolic Functions
> For a differentiable function $u = u(x)$:
>
> |                                                                              |                                                                                                |
> |:-----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------|
> | $\dfrac{d}{dx}[\sinh^{-1} u] = \dfrac{1}{\sqrt{1+u^2}} \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\operatorname{csch}^{-1} u] = -\dfrac{1}{|u|\sqrt{1+u^2}} \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\cosh^{-1} u] = \dfrac{1}{\sqrt{u^2-1}} \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\operatorname{sech}^{-1} u] = -\dfrac{1}{u\sqrt{1-u^2}} \cdot \dfrac{du}{dx}$   |
> | $\dfrac{d}{dx}[\tanh^{-1} u] = \dfrac{1}{1-u^2} \cdot \dfrac{du}{dx}$        | $\dfrac{d}{dx}[\coth^{-1} u] = \dfrac{1}{1-u^2} \cdot \dfrac{du}{dx}$                          |
>
> *Note: Domain restrictions apply for each function.*

### Worked Examples

> [!QUESTION]
> Approximate the following expressions to four decimal places:
>
> 1)  $\sinh 3$
>
> 2)  $\cosh(-2)$
>
> 3)  $\tanh(\ln 4)$
>
> 4)  $\sinh^{-1}(-2)$
>
> 5)  $\cosh^{-1} 3$
>
> 6)  $\tanh^{-1} \dfrac{3}{4}$

> [!SOLUTION]
> 1)  $\sinh 3$
>
>     Using the definition $\sinh x = \dfrac{e^x - e^{-x}}{2}$, $$\begin{aligned} \sinh 3 &= \frac{e^3 - e^{-3}}{2}\\ &= \frac{20.0855... - 0.0498...}{2}\\ &= \frac{20.0357...}{2}\\ &\approx 10.0179 \end{aligned}$$
>
> 2)  $\cosh(-2)$
>
>     Using the definition $\cosh x = \dfrac{e^x + e^{-x}}{2}$, and noting that $\cosh(-x) = \cosh x$, $$\begin{aligned} \cosh(-2) &= \cosh 2\\ &= \frac{e^2 + e^{-2}}{2}\\ &= \frac{7.3891... + 0.1353...}{2}\\ &= \frac{7.5244...}{2}\\ &\approx 3.7622 \end{aligned}$$
>
> 3)  $\tanh(\ln 4)$
>
>     Using the definition $\tanh x = \dfrac{e^x - e^{-x}}{e^x + e^{-x}}$,
>
>     First, note that $e^{\ln 4} = 4$ and $e^{-\ln 4} = e^{\ln(1/4)} = \dfrac{1}{4}$. $$\begin{aligned} \tanh(\ln 4) &= \frac{e^{\ln 4} - e^{-\ln 4}}{e^{\ln 4} + e^{-\ln 4}}\\ &= \frac{4 - \frac{1}{4}}{4 + \frac{1}{4}}\\ &= \frac{\frac{16-1}{4}}{\frac{16+1}{4}}\\ &= \frac{15}{17}\\ &\approx 0.8824 \end{aligned}$$
>
> 4)  $\sinh^{-1}(-2)$
>
>     Using the logarithmic form $\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$, $$\begin{aligned} \sinh^{-1}(-2) &= \ln\left(-2 + \sqrt{(-2)^2 + 1}\right)\\ &= \ln\left(-2 + \sqrt{4 + 1}\right)\\ &= \ln\left(-2 + \sqrt{5}\right)\\ &= \ln(-2 + 2.2361...)\\ &= \ln(0.2361...)\\ &\approx -1.4436 \end{aligned}$$
>
> 5)  $\cosh^{-1} 3$
>
>     Using the logarithmic form $\cosh^{-1} x = \ln(x + \sqrt{x^2 - 1})$, $$\begin{aligned} \cosh^{-1} 3 &= \ln\left(3 + \sqrt{3^2 - 1}\right)\\ &= \ln\left(3 + \sqrt{9 - 1}\right)\\ &= \ln\left(3 + \sqrt{8}\right)\\ &= \ln(3 + 2.8284...)\\ &= \ln(5.8284...)\\ &\approx 1.7627 \end{aligned}$$
>
> 6)  $\tanh^{-1} \dfrac{3}{4}$
>
>     Using the logarithmic form $\tanh^{-1} x = \dfrac{1}{2}\ln\left(\dfrac{1+x}{1-x}\right)$, $$\begin{aligned} \tanh^{-1} \frac{3}{4} &= \frac{1}{2}\ln\left(\frac{1+\frac{3}{4}}{1-\frac{3}{4}}\right)\\ &= \frac{1}{2}\ln\left(\frac{\frac{7}{4}}{\frac{1}{4}}\right)\\ &= \frac{1}{2}\ln(7)\\ &= \frac{1}{2}(1.9459...)\\ &\approx 0.9730 \end{aligned}$$

> [!QUESTION]
> Approximate the following expressions to four decimal places:
>
> 1)  $\operatorname{csch}(-1)$
>
> 2)  $\operatorname{sech}(\ln 2)$
>
> 3)  $\coth 1$
>
> 4)  $\operatorname{sech}^{-1} \dfrac{1}{2}$
>
> 5)  $\coth^{-1} 3$
>
> 6)  $\operatorname{csch}^{-1}(-\sqrt{3})$

> [!SOLUTION]
> 1)  $\operatorname{csch}(-1)$
>
>     Using the definition $\operatorname{csch} x = \dfrac{1}{\sinh x} = \dfrac{2}{e^x - e^{-x}}$, $$\begin{aligned} \operatorname{csch}(-1) &= \frac{2}{e^{-1} - e^{1}}\\ &= \frac{2}{0.3679... - 2.7183...}\\ &= \frac{2}{-2.3504...}\\ &\approx -0.8509 \end{aligned}$$
>
> 2)  $\operatorname{sech}(\ln 2)$
>
>     Using the definition $\operatorname{sech} x = \dfrac{1}{\cosh x} = \dfrac{2}{e^x + e^{-x}}$,
>
>     Note that $e^{\ln 2} = 2$ and $e^{-\ln 2} = \dfrac{1}{2}$. $$\begin{aligned} \operatorname{sech}(\ln 2) &= \frac{2}{e^{\ln 2} + e^{-\ln 2}}\\ &= \frac{2}{2 + \frac{1}{2}}\\ &= \frac{2}{\frac{5}{2}}\\ &= \frac{4}{5}\\ &= 0.8000 \end{aligned}$$
>
> 3)  $\coth 1$
>
>     Using the definition $\coth x = \dfrac{\cosh x}{\sinh x} = \dfrac{e^x + e^{-x}}{e^x - e^{-x}}$, $$\begin{aligned} \coth 1 &= \frac{e^1 + e^{-1}}{e^1 - e^{-1}}\\ &= \frac{2.7183... + 0.3679...}{2.7183... - 0.3679...}\\ &= \frac{3.0862...}{2.3504...}\\ &\approx 1.3130 \end{aligned}$$
>
> 4)  $\operatorname{sech}^{-1} \dfrac{1}{2}$
>
>     We can use the fact that if $y = \operatorname{sech}^{-1} x$, then $x = \operatorname{sech} y = \dfrac{1}{\cosh y}$, which means $\cosh y = \dfrac{1}{x}$.
>
>     Therefore, $y = \cosh^{-1}\left(\dfrac{1}{x}\right)$. $$\begin{aligned} \operatorname{sech}^{-1} \frac{1}{2} &= \cosh^{-1}\left(\frac{1}{\frac{1}{2}}\right)\\ &= \cosh^{-1}(2)\\ &= \ln\left(2 + \sqrt{2^2 - 1}\right)\\ &= \ln\left(2 + \sqrt{3}\right)\\ &= \ln(2 + 1.7321...)\\ &= \ln(3.7321...)\\ &\approx 1.3170 \end{aligned}$$
>
> 5)  $\coth^{-1} 3$
>
>     Using the logarithmic form $\coth^{-1} x = \dfrac{1}{2}\ln\left(\dfrac{x+1}{x-1}\right)$ (for $|x| > 1$), $$\begin{aligned} \coth^{-1} 3 &= \frac{1}{2}\ln\left(\frac{3+1}{3-1}\right)\\ &= \frac{1}{2}\ln\left(\frac{4}{2}\right)\\ &= \frac{1}{2}\ln(2)\\ &= \frac{1}{2}(0.6931...)\\ &\approx 0.3466 \end{aligned}$$
>
> 6)  $\operatorname{csch}^{-1}(-\sqrt{3})$
>
>     We can use the fact that if $y = \operatorname{csch}^{-1} x$, then $x = \operatorname{csch} y = \dfrac{1}{\sinh y}$, which means $\sinh y = \dfrac{1}{x}$.
>
>     Therefore, $y = \sinh^{-1}\left(\dfrac{1}{x}\right)$. $$\begin{aligned} \operatorname{csch}^{-1}(-\sqrt{3}) &= \sinh^{-1}\left(\frac{1}{-\sqrt{3}}\right)\\ &= \sinh^{-1}\left(-\frac{1}{\sqrt{3}}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\left(-\frac{1}{\sqrt{3}}\right)^2 + 1}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\frac{1}{3} + 1}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\frac{4}{3}}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \frac{2}{\sqrt{3}}\right)\\ &= \ln\left(\frac{1}{\sqrt{3}}\right)\\ &= \ln(0.5774...)\\ &\approx -0.5493 \end{aligned}$$

> [!QUESTION]
> Find the derivatives of the following functions:
>
> 1)  $f(x) = \cosh(x^2 - 1)$
>
> 2)  $y = x^2 \tanh x$
>
> 3)  $y = \ln(\sinh 2x)$

> [!SOLUTION]
> 1)  $f(x) = \cosh(x^2 - 1)$
>
>     Let $u = x^2 - 1$, so $\dfrac{du}{dx} = 2x$.
>
>     Using the chain rule with the derivative formula for cosh, $$f'(x) = \sinh u \cdot \frac{du}{dx} = \sinh(x^2 - 1) \cdot 2x.$$
>
>     Therefore, $$f'(x) = 2x\sinh(x^2 - 1).$$
>
> 2)  $y = x^2 \tanh x$
>
>     We’ll use the product rule with $u = x^2$ and $v = \tanh x$.
>
>     The derivatives are $$\frac{du}{dx} = 2x, \qquad \frac{dv}{dx} = \operatorname{sech}^2 x.$$
>
>     Applying the product rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{du}{dx} \cdot v + u \cdot \frac{dv}{dx}\\ &= 2x \cdot \tanh x + x^2 \cdot \operatorname{sech}^2 x. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = 2x\tanh x + x^2\operatorname{sech}^2 x.$$
>
> 3)  $y = \ln(\sinh 2x)$
>
>     We’ll use the chain rule. Let $u = \sinh 2x$, so $y = \ln u$.
>
>     First, find $\dfrac{du}{dx}$. Using the chain rule again with $w = 2x$, $$\frac{du}{dx} = \cosh(2x) \cdot 2 = 2\cosh 2x.$$
>
>     Now, $\dfrac{dy}{du} = \dfrac{1}{u}$, so $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = \frac{1}{\sinh 2x} \cdot 2\cosh 2x.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2\cosh 2x}{\sinh 2x} = 2\coth 2x.$$

> [!QUESTION]
> Find the derivatives of the following functions:
>
> 1)  $y = \sinh^{-1}(\tan x)$
>
> 2)  $y = \tanh^{-1}(\sin 3x)$
>
> 3)  $y = \cosh^{-1}(\ln 4x)$

> [!SOLUTION]
> 1)  $y = \sinh^{-1}(\tan x)$
>
>     Let $u = \tan x$, so $\dfrac{du}{dx} = \sec^2 x$.
>
>     Using the chain rule, $$\frac{dy}{dx} = \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx} = \frac{1}{\sqrt{1+\tan^2 x}} \cdot \sec^2 x.$$
>
>     Using the identity $1 + \tan^2 x = \sec^2 x$, $$\frac{dy}{dx} = \frac{\sec^2 x}{\sqrt{\sec^2 x}} = \frac{\sec^2 x}{|\sec x|} = \frac{\sec^2 x}{\sec x} = \sec x.$$
>
>     (We assume $\sec x > 0$ in the appropriate domain.)
>
>     Therefore, $$\frac{d}{dx}[\sinh^{-1}(\tan x)] = \sec x.$$
>
> 2)  $y = \tanh^{-1}(\sin 3x)$
>
>     Let $u = \sin 3x$, so $\dfrac{du}{dx} = 3\cos 3x$.
>
>     Using the derivative formula for $\tanh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{1-u^2} \cdot \frac{du}{dx}\\ &= \frac{1}{1-\sin^2 3x} \cdot 3\cos 3x\\ &= \frac{3\cos 3x}{\cos^2 3x}\\ &= \frac{3}{\cos 3x}\\ &= 3\sec 3x. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = 3\sec 3x.$$
>
> 3)  $y = \cosh^{-1}(\ln 4x)$
>
>     Let $u = \ln 4x$, so $\dfrac{du}{dx} = \dfrac{4}{4x} = \dfrac{1}{x}$.
>
>     Using the derivative formula for $\cosh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{u^2-1}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{(\ln 4x)^2-1}} \cdot \frac{1}{x}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{x\sqrt{(\ln 4x)^2-1}}.$$

> [!QUESTION]
> Find $\dfrac{dy}{dx}$ for the following functions:
>
> 1)  $y = \sinh(4x - 8)$
>
> 2)  $y = \ln(\tanh 2x)$
>
> 3)  $y = \operatorname{sech}(e^{2x})$
>
> 4)  $y = \sinh^{-1}\left(\frac{1}{3}x\right)$
>
> 5)  $y = \cosh^{-1}(\sinh^{-1} x)$
>
> 6)  $y = \sinh^{-1}(\tanh x)$

> [!SOLUTION]
> 1)  $y = \sinh(4x - 8)$
>
>     Let $u = 4x - 8$, so $\dfrac{du}{dx} = 4$.
>
>     Using the chain rule, $$\frac{dy}{dx} = \cosh u \cdot \frac{du}{dx} = \cosh(4x - 8) \cdot 4.$$
>
>     Therefore, $$\frac{dy}{dx} = 4\cosh(4x - 8).$$
>
> 2)  $y = \ln(\tanh 2x)$
>
>     Let $u = \tanh 2x$, so $y = \ln u$ and $\dfrac{dy}{du} = \dfrac{1}{u}$.
>
>     To find $\dfrac{du}{dx}$, we use the chain rule with $v = 2x$: $$\frac{du}{dx} = \operatorname{sech}^2(2x) \cdot 2 = 2\operatorname{sech}^2(2x).$$
>
>     Using the chain rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{u} \cdot \frac{du}{dx}\\ &= \frac{1}{\tanh 2x} \cdot 2\operatorname{sech}^2(2x)\\ &= \frac{2\operatorname{sech}^2(2x)}{\tanh 2x}. \end{aligned}$$
>
>     We can simplify this using $\operatorname{sech} x = \dfrac{1}{\cosh x}$ and $\tanh x = \dfrac{\sinh x}{\cosh x}$: $$\begin{aligned} \frac{dy}{dx} &= \frac{2}{\cosh^2(2x)} \cdot \frac{\cosh 2x}{\sinh 2x}\\ &= \frac{2}{\cosh 2x \sinh 2x}\\ &= 2\operatorname{csch}(2x)\operatorname{sech}(2x). \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2}{\sinh 2x \cosh 2x} = 2\operatorname{sech}(2x)\operatorname{csch}(2x).$$
>
> 3)  $y = \operatorname{sech}(e^{2x})$
>
>     Let $u = e^{2x}$, so $\dfrac{du}{dx} = 2e^{2x}$.
>
>     Using the derivative formula for sech, $$\begin{aligned} \frac{dy}{dx} &= -\operatorname{sech} u \tanh u \cdot \frac{du}{dx}\\ &= -\operatorname{sech}(e^{2x}) \tanh(e^{2x}) \cdot 2e^{2x}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = -2e^{2x}\operatorname{sech}(e^{2x})\tanh(e^{2x}).$$
>
> 4)  $y = \sinh^{-1}\left(\frac{1}{3}x\right)$
>
>     Let $u = \dfrac{1}{3}x$, so $\dfrac{du}{dx} = \dfrac{1}{3}$.
>
>     Using the derivative formula for $\sinh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{1+\left(\frac{x}{3}\right)^2}} \cdot \frac{1}{3}\\ &= \frac{1}{\sqrt{1+\frac{x^2}{9}}} \cdot \frac{1}{3}\\ &= \frac{1}{\sqrt{\frac{9+x^2}{9}}} \cdot \frac{1}{3}\\ &= \frac{1}{\frac{\sqrt{9+x^2}}{3}} \cdot \frac{1}{3}\\ &= \frac{3}{\sqrt{9+x^2}} \cdot \frac{1}{3}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{\sqrt{9+x^2}}.$$
>
> 5)  $y = \cosh^{-1}(\sinh^{-1} x)$
>
>     Let $u = \sinh^{-1} x$, so $\dfrac{du}{dx} = \dfrac{1}{\sqrt{1+x^2}}$.
>
>     Using the chain rule with the derivative formula for $\cosh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{u^2-1}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{(\sinh^{-1} x)^2-1}} \cdot \frac{1}{\sqrt{1+x^2}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{\sqrt{1+x^2}\sqrt{(\sinh^{-1} x)^2-1}}.$$
>
> 6)  $y = \sinh^{-1}(\tanh x)$
>
>     Let $u = \tanh x$, so $\dfrac{du}{dx} = \operatorname{sech}^2 x$.
>
>     Using the derivative formula for $\sinh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{1+\tanh^2 x}} \cdot \operatorname{sech}^2 x. \end{aligned}$$
>
>     We can simplify using the identity $1 + \tanh^2 x = \operatorname{sech}^{-2} x + \tanh^2 x$.
>
>     Actually, let’s use $\tanh^2 x = 1 - \operatorname{sech}^2 x$ from the identity $\operatorname{sech}^2 x = 1 - \tanh^2 x$: $$1 + \tanh^2 x = 1 + (1 - \operatorname{sech}^2 x) = 2 - \operatorname{sech}^2 x.$$
>
>     Wait, let me reconsider. Using the identity $\cosh^2 x - \sinh^2 x = 1$ and dividing by $\cosh^2 x$: $$1 - \tanh^2 x = \operatorname{sech}^2 x.$$
>
>     For this problem, we need $1 + \tanh^2 x$. Let’s just leave it in that form: $$\begin{aligned} \frac{dy}{dx} &= \frac{\operatorname{sech}^2 x}{\sqrt{1+\tanh^2 x}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{\operatorname{sech}^2 x}{\sqrt{1+\tanh^2 x}}.$$

> [!QUESTION]
> 1)  Prove the following inverse hyperbolic logarithmic form:
>
> $$\displaystyle\operatorname{csch}^{-1}(x) = \ln\!\left(\dfrac{1}{x}+\dfrac{\sqrt{1+x^{2}}}{|x|}\right), \quad x\neq 0$$

> [!SOLUTION]
> 1)  $\displaystyle\operatorname{csch}^{-1}(x) = \ln\!\left(\dfrac{1}{x}+\dfrac{\sqrt{1+x^{2}}}{|x|}\right)$, $x\neq 0$
>
>     Let $y = \operatorname{csch}^{-1}(x)$, so $\operatorname{csch} y = x$, i.e. $$\frac{2}{e^{y}-e^{-y}} = x.$$ Multiplying through by $e^{y}$, $$xe^{2y} - 2e^{y} - x = 0.$$ Let $t = e^{y}$ and solve the quadratic $xt^{2} - 2t - x = 0$: $$t = \frac{2 \pm \sqrt{4 + 4x^{2}}}{2x} = \frac{1 \pm \sqrt{1+x^{2}}}{x}.$$ Since $e^{y} > 0$, we take the sign that gives a positive value: $+$ when $x > 0$ and $-$ when $x < 0$. In both cases, $$e^{y} = \frac{1}{x} + \frac{\sqrt{1+x^{2}}}{|x|}.$$ Therefore, $$y = \ln\!\left(\frac{1}{x}+\frac{\sqrt{1+x^{2}}}{|x|}\right).$$

## Higher Order Differentiation

### Core Insights

In many applications, we need not just the first derivative of a function, but also its second, third, or even higher derivatives. These higher-order derivatives tell us about the rate of change of the rate of change, which is crucial in physics (acceleration), economics (marginal rates), and curve sketching (concavity).

#### Notation for Higher-Order Derivatives

If $y = f(x)$, we can denote higher-order derivatives in several ways:

|                        |                                                                                |
|:-----------------------|:-------------------------------------------------------------------------------|
| **First derivative:**  | $f'(x)$, $\dfrac{dy}{dx}$, $\dfrac{df}{dx}$, $y'$, $Df$, $\dfrac{d}{dx}[f(x)]$ |
| **Second derivative:** | $f''(x)$, $\dfrac{d^2y}{dx^2}$, $\dfrac{d^2f}{dx^2}$, $y''$, $D^2f$            |
| **Third derivative:**  | $f'''(x)$, $\dfrac{d^3y}{dx^3}$, $\dfrac{d^3f}{dx^3}$, $y'''$, $D^3f$          |
| **$n$th derivative:**  | $f^{(n)}(x)$, $\dfrac{d^ny}{dx^n}$, $\dfrac{d^nf}{dx^n}$, $y^{(n)}$, $D^nf$    |

> [!NOTE] Note
> The notation $\dfrac{d^2y}{dx^2}$ is read as "the second derivative of $y$ with respect to $x$" and represents differentiating twice, not squaring the derivative. It’s shorthand for $\dfrac{d}{dx}\left[\dfrac{dy}{dx}\right]$.

To find higher-order derivatives, we simply differentiate repeatedly. Each derivative is found by applying differentiation rules to the previous derivative.

#### Second Derivatives via Implicit Differentiation

Implicit differentiation can be applied repeatedly to find higher-order derivatives. After finding $\dfrac{dy}{dx}$, we can differentiate the resulting expression again with respect to $x$ to obtain $\dfrac{d^2y}{dx^2}$.

When computing the second derivative, remember that $\dfrac{dy}{dx}$ is itself a function of $x$ (and possibly $y$), so the Product Rule, Quotient Rule, and Chain Rule may be needed again.

### Worked Examples

> [!QUESTION]
> Find the first four derivatives of $f(x) = x^4 - 3x^3 + 2x^2 - 5x + 1$.

> [!SOLUTION]
> Starting with $f(x) = x^4 - 3x^3 + 2x^2 - 5x + 1$, we differentiate repeatedly:
>
> $$\begin{aligned} f'(x) &= 4x^3 - 9x^2 + 4x - 5\\ f''(x) &= 12x^2 - 18x + 4\\ f'''(x) &= 24x - 18\\ f^{(4)}(x) &= 24 \end{aligned}$$
>
> Notice that the fourth derivative is constant, so all subsequent derivatives will be zero: $f^{(5)}(x) = 0$, $f^{(6)}(x) = 0$, and so on.

> [!QUESTION]
> Find the second derivative of the following functions:
>
> 1)  $y = \sin(3x)$
>
> 2)  $y = e^{2x}$
>
> 3)  $y = \ln(x^2 + 1)$

> [!SOLUTION]
> 1)  $y = \sin(3x)$
>
>     First derivative: $$\frac{dy}{dx} = 3\cos(3x)$$
>
>     Second derivative: $$\frac{d^2y}{dx^2} = 3 \cdot (-\sin(3x)) \cdot 3 = -9\sin(3x)$$
>
> 2)  $y = e^{2x}$
>
>     First derivative: $$\frac{dy}{dx} = 2e^{2x}$$
>
>     Second derivative: $$\frac{d^2y}{dx^2} = 2 \cdot 2e^{2x} = 4e^{2x}$$
>
> 3)  $y = \ln(x^2 + 1)$
>
>     First derivative: $$\frac{dy}{dx} = \frac{2x}{x^2 + 1}$$
>
>     Second derivative (using the quotient rule): $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(x^2 + 1)(2) - 2x(2x)}{(x^2 + 1)^2}\\ &= \frac{2x^2 + 2 - 4x^2}{(x^2 + 1)^2}\\ &= \frac{2 - 2x^2}{(x^2 + 1)^2}\\ &= \frac{2(1 - x^2)}{(x^2 + 1)^2} \end{aligned}$$

> [!QUESTION]
> Given $x^2 + y^2 = 25$, we found $\dfrac{dy}{dx} = -\dfrac{x}{y}$. Find $\dfrac{d^2y}{dx^2}$.

> [!SOLUTION]
> Differentiating $\dfrac{dy}{dx} = -\dfrac{x}{y}$ with respect to $x$ using the Quotient Rule, $$\frac{d^2y}{dx^2} = \frac{d}{dx}\left[-\frac{x}{y}\right] = -\frac{y \cdot \frac{d}{dx}[x] - x \cdot \frac{d}{dx}[y]}{y^2}.$$
>
> We have $\dfrac{d}{dx}[x] = 1$ and $\dfrac{d}{dx}[y] = \dfrac{dy}{dx}$. Substituting, $$\frac{d^2y}{dx^2} = -\frac{y \cdot 1 - x \cdot \dfrac{dy}{dx}}{y^2} = -\frac{y - x\dfrac{dy}{dx}}{y^2}.$$
>
> Substituting $\dfrac{dy}{dx} = -\dfrac{x}{y}$, $$\frac{d^2y}{dx^2} = -\frac{y - x\left(-\frac{x}{y}\right)}{y^2} = -\frac{y + \frac{x^2}{y}}{y^2}.$$
>
> Simplifying the numerator, $$\frac{d^2y}{dx^2} = -\frac{\frac{y^2 + x^2}{y}}{y^2} = -\frac{y^2 + x^2}{y^3}.$$
>
> Since $x^2 + y^2 = 25$, $$\frac{d^2y}{dx^2} = -\frac{25}{y^3}.$$

> [!QUESTION]
> Find $\dfrac{d^2y}{dx^2}$ for the following implicitly defined functions:
>
> 1)  $x^2 - y^2 = 16$
>
> 2)  $xy = 1$
>
> 3)  $x^3 + y^3 = 6xy$

> [!SOLUTION]
> 1)  $x^2 - y^2 = 16$
>
>     First, find $\dfrac{dy}{dx}$ by differentiating both sides: $$2x - 2y\frac{dy}{dx} = 0 \quad \Rightarrow \quad \frac{dy}{dx} = \frac{x}{y}$$
>
>     Now differentiate $\dfrac{dy}{dx} = \dfrac{x}{y}$ using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{y(1) - x\frac{dy}{dx}}{y^2}\\ &= \frac{y - x \cdot \frac{x}{y}}{y^2}\\ &= \frac{y - \frac{x^2}{y}}{y^2}\\ &= \frac{y^2 - x^2}{y^3} \end{aligned}$$
>
>     Since $x^2 - y^2 = 16$, we have $y^2 - x^2 = -16$. Therefore, $$\frac{d^2y}{dx^2} = \frac{-16}{y^3} = -\frac{16}{y^3}$$
>
> 2)  $xy = 1$
>
>     First, find $\dfrac{dy}{dx}$: $$y + x\frac{dy}{dx} = 0 \quad \Rightarrow \quad \frac{dy}{dx} = -\frac{y}{x}$$
>
>     Now differentiate using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= -\frac{x\frac{dy}{dx} - y(1)}{x^2}\\ &= -\frac{x\left(-\frac{y}{x}\right) - y}{x^2}\\ &= -\frac{-y - y}{x^2}\\ &= -\frac{-2y}{x^2}\\ &= \frac{2y}{x^2} \end{aligned}$$
>
>     Since $xy = 1$, we have $y = \dfrac{1}{x}$. Substituting, $$\frac{d^2y}{dx^2} = \frac{2 \cdot \frac{1}{x}}{x^2} = \frac{2}{x^3}$$
>
> 3)  $x^3 + y^3 = 6xy$
>
>     First, find $\dfrac{dy}{dx}$: $$3x^2 + 3y^2\frac{dy}{dx} = 6y + 6x\frac{dy}{dx}$$
>
>     Rearranging, $$3y^2\frac{dy}{dx} - 6x\frac{dy}{dx} = 6y - 3x^2$$
>
>     $$\frac{dy}{dx}(3y^2 - 6x) = 6y - 3x^2$$
>
>     $$\frac{dy}{dx} = \frac{6y - 3x^2}{3y^2 - 6x} = \frac{3(2y - x^2)}{3(y^2 - 2x)} = \frac{2y - x^2}{y^2 - 2x}$$
>
>     Now we differentiate this expression with respect to $x$ using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(y^2 - 2x)\frac{d}{dx}[2y - x^2] - (2y - x^2)\frac{d}{dx}[y^2 - 2x]}{(y^2 - 2x)^2} \end{aligned}$$
>
>     Computing the derivatives: $$\frac{d}{dx}[2y - x^2] = 2\frac{dy}{dx} - 2x$$
>
>     $$\frac{d}{dx}[y^2 - 2x] = 2y\frac{dy}{dx} - 2$$
>
>     Substituting, $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(y^2 - 2x)(2\frac{dy}{dx} - 2x) - (2y - x^2)(2y\frac{dy}{dx} - 2)}{(y^2 - 2x)^2} \end{aligned}$$
>
>     This can be further simplified by substituting $\dfrac{dy}{dx} = \dfrac{2y - x^2}{y^2 - 2x}$ and using the original equation $x^3 + y^3 = 6xy$, though the algebra becomes quite involved.

> [!QUESTION]
> Find $f''(x)$ for the following functions:
>
> 1)  $\dfrac{1}{x - 1}$
>
> 2)  $x^2\sin x$
>
> 3)  $(3 - 2x)^4$
>
> 4)  $\cos 4x + 2x$

> [!SOLUTION]
> 1)  $f(x) = \dfrac{1}{x - 1}$
>
>     First, we rewrite the function using negative exponents: $$f(x) = (x - 1)^{-1}.$$
>
>     Finding the first derivative using the Chain Rule: $$f'(x) = -1(x - 1)^{-2} \cdot 1 = -(x - 1)^{-2} = -\frac{1}{(x - 1)^2}.$$
>
>     To find the second derivative, we differentiate $f'(x) = -(x - 1)^{-2}$ again using the Chain Rule: $$f''(x) = -(-2)(x - 1)^{-3} \cdot 1 = 2(x - 1)^{-3}.$$
>
>     Therefore, $$f''(x) = \frac{2}{(x - 1)^3}.$$
>
> 2)  $f(x) = x^2\sin x$
>
>     This is a product of two functions, so we use the Product Rule to find the first derivative.
>
>     Let $u = x^2$ and $v = \sin x$. Then $u' = 2x$ and $v' = \cos x$.
>
>     Applying the Product Rule: $$f'(x) = u'v + uv' = 2x\sin x + x^2\cos x.$$
>
>     To find the second derivative, we differentiate $f'(x) = 2x\sin x + x^2\cos x$ term by term.
>
>     For the first term $2x\sin x$, we use the Product Rule again: $$\frac{d}{dx}[2x\sin x] = 2\sin x + 2x\cos x.$$
>
>     For the second term $x^2\cos x$, we also use the Product Rule: $$\frac{d}{dx}[x^2\cos x] = 2x\cos x + x^2(-\sin x) = 2x\cos x - x^2\sin x.$$
>
>     Combining both results: $$f''(x) = 2\sin x + 2x\cos x + 2x\cos x - x^2\sin x.$$
>
>     Simplifying by collecting like terms: $$f''(x) = 2\sin x + 4x\cos x - x^2\sin x.$$
>
>     Factoring: $$f''(x) = (2 - x^2)\sin x + 4x\cos x.$$
>
> 3)  $f(x) = (3 - 2x)^4$
>
>     Finding the first derivative using the Chain Rule: $$f'(x) = 4(3 - 2x)^3 \cdot (-2) = -8(3 - 2x)^3.$$
>
>     Finding the second derivative, again using the Chain Rule: $$f''(x) = -8 \cdot 3(3 - 2x)^2 \cdot (-2) = 48(3 - 2x)^2.$$
>
> 4)  $f(x) = \cos 4x + 2x$
>
>     Finding the first derivative: $$f'(x) = -\sin 4x \cdot 4 + 2 = -4\sin 4x + 2.$$
>
>     Finding the second derivative: $$f''(x) = -4\cos 4x \cdot 4 + 0 = -16\cos 4x.$$

> [!QUESTION]
> Let $y = A\cos 2x + B\sin 3x$, where $A$ and $B$ are constants. Show that $y^{(4)} + 13y'' + 36y = 0$.

> [!SOLUTION]
> We need to find the second and fourth derivatives of $y = A\cos 2x + B\sin 3x$.
>
> **Finding the first derivative:** $$y' = A \cdot (-\sin 2x) \cdot 2 + B \cdot \cos 3x \cdot 3 = -2A\sin 2x + 3B\cos 3x.$$
>
> **Finding the second derivative:** $$y'' = -2A \cdot \cos 2x \cdot 2 + 3B \cdot (-\sin 3x) \cdot 3 = -4A\cos 2x - 9B\sin 3x.$$
>
> **Finding the third derivative:** $$y''' = -4A \cdot (-\sin 2x) \cdot 2 - 9B \cdot \cos 3x \cdot 3 = 8A\sin 2x - 27B\cos 3x.$$
>
> **Finding the fourth derivative:** $$y^{(4)} = 8A \cdot \cos 2x \cdot 2 - 27B \cdot (-\sin 3x) \cdot 3 = 16A\cos 2x + 81B\sin 3x.$$
>
> Now we substitute into the expression $y^{(4)} + 13y'' + 36y$:
>
> $$\begin{aligned} y^{(4)} + 13y'' + 36y &= (16A\cos 2x + 81B\sin 3x) + 13(-4A\cos 2x - 9B\sin 3x)\\ &\quad + 36(A\cos 2x + B\sin 3x)\\ &= 16A\cos 2x + 81B\sin 3x - 52A\cos 2x - 117B\sin 3x\\ &\quad + 36A\cos 2x + 36B\sin 3x. \end{aligned}$$
>
> Collecting the coefficients of $\cos 2x$: $$(16A - 52A + 36A)\cos 2x = (16 - 52 + 36)A\cos 2x = 0 \cdot A\cos 2x = 0.$$
>
> Collecting the coefficients of $\sin 3x$: $$(81B - 117B + 36B)\sin 3x = (81 - 117 + 36)B\sin 3x = 0 \cdot B\sin 3x = 0.$$
>
> Therefore, $$y^{(4)} + 13y'' + 36y = 0 + 0 = 0.$$
>
> This confirms the given identity.

## Summary

## Chapter Review

Differentiate the functions defined in Exercises 1–32.

1.  $f(x) = 10x^2 + 9x - 4$

2.  $f(x) = 6x^3 - 5x^2 + x + 9$

3.  $f(x) = 15 - s + 4s^2 - 5s^4$

4.  $f(t) = 12 - 3t^4 + 4t^7$

5.  $g(x) = (x^3 - 7)(2x^2 + 3)$

6.  $k(x) = (2x^4 - 4x + 1)(6x - 5)$

7.  $h(r) = r^3(3r^4 - 7r + 2)$

8.  $g(s) = (s^3 - 5s + 9)(2s + 1)$

9.  $f(x) = (4x - 5)(3x + 2)$

10. $k(x) = (8x^2 - 6x + 1)(x - 1)$

11. $k(z) = (8 - z + 3z^2)(z^2 - 9z)$

12. $f(w) = 2w(w^3 - 7)$

13. $f(x) = 3x^3 - 2x^2 + 4x - 7$

14. $g(z) = 5z^4 - 8z^2 + z$

15. $F(t) = t^7 + (1/t^3)$

16. $s(x) = 2x + 1/(2x)$

17. $g(x) = (8x^3 - 5x)(13x^2 + 4)$

18. $H(y) = (y^5 - 2y^3)(7y^2 + y - 8)$

19. $G(t) = (t^3 - 1)(t^3 + 1)$

20. $f(t) = (8t + 15)(t^2 - 2t + 3)$

21. $f(x) = 1/(1 + x + x^2 + x^3)$

22. $p(x) = 1 + (1/x) + (1/x^2) + (1/x^3)$

23. $g(z) = \pi(2z^3 - 5z - 1)(6z^4 + 7)$

24. $N(t) = 4t(t - 1)(2t - 3)$

25. $K(s) = (3s)^{-4}$

26. $W(s) = (3s)^4$

27. $h(x) = (5x - 4)^3$

28. $s(r) = (5r - 4)^{-3}$

29. $f(t) = \frac{(3/5t) - 1}{(2/t^2) + 7}$

30. $S(w) = (2w + 1)^3$

31. $M(s) = (2s^3 - 7s^2 + 4s + 3)s^2$

32. $f(x) = (3x^2 - 5x + 8)/7$

In Exercises 33 and 34 find $y'$ by means of (a) the Quotient Rule (3.17), (b) the Product Rule (3.16), and (c) simplifying algebraically and using the Power Rule (3.13).

33. $y = (3x - 1)/x^3$

34. $y = (x^2 + 1)/x^4$

In Exercises 35 and 36 find $y'$ by (a) using the Product Rule and (b) first simplifying into two factors.

35. $y = (12x - 17)(5x + 3)$

36. $y = 8x^2(5x - 9)$

37. If $f$, $g$, and $h$ are differentiable, use the Product Rule to prove that $$\frac{d}{dx}[f(x)g(x)h(x)] = f(x)g(x)h'(x) + f(x)g'(x)h(x) + f'(x)g(x)h(x).$$

    As a corollary, let $f = g = h$ to prove that $$\frac{d}{dx}[f(x)]^3 = 3[f(x)]^2f'(x).$$

In Exercises 38–51 differentiate the following functions using chain rule

38. $f(x) = (x^3 + 2x)^{17}$

39. $f(x) = (3x^2 + 2x - 1)^6$

40. $f(x) = \left(x^3 - \frac{7}{x}\right)^{-2}$

41. $f(x) = \dfrac{1}{(5 - 2x + 1)^9}$

42. $f(x) = \dfrac{4}{(3x^2 - 2x + 1)^3}$

43. $f(x) = \sqrt[3]{x^3 - 2x + 5}$

44. $f(x) = \sqrt{4 + \sqrt[3]{x}}$

45. $f(x) = \sqrt[3]{12 + \sqrt{x}}$

46. $y=(2x-3)^7$

47. $f(x)=\left( \frac{x^2-3}{2x^2+1}\right)^2$

48. $y=x^2(1-3x^2)^{\tfrac{1}{3}}$

49. $y=\dfrac{x}{(\sqrt[3]{4x^2+3})}$

50. $f(x)=\sqrt[3]{(4x^2+3)^2}$

51. Assume that $F$ and $G$ are differentiable functions such that $F'(x)=-G(x)$ and $G'(x)=-F(x)$. Let $H(X)= [F(x)]^2-[G(x)]^2$. Find $H'(x)$.

In Exercises 52 –72, differentiate the given functions

52. $f(x) = 4\cos x + 2\sin x$

53. $f(x) = \frac{x^2}{5} + \sin x$

54. $f(x) = -4x^2\cos x$

55. $f(x) = 2\sin^2 x$

56. $f(x) = \frac{5 - \cos x}{5 + \sin x}$

57. $f(x) = \frac{\sin x}{x^2 + \sin x}$

58. $f(x) = \frac{\cot x}{1 + \csc x}$

59. $f(x) = \frac{\sec x}{1 + \tan x}$

60. $f(x) = \sin x + \cos x + \tan^2 x$

61. $f(x) = \frac{\sin x\sec x}{1 + x\tan x}$

62. $f(x) = \frac{(x^2 + 1)\cot x}{3 - \cos x\csc x}$

63. $f(x) = \tan\sqrt{x}$

64. $f(x) = 4x + 5\sin^3 x$

65. $f(x) = \tan^3(x^3)$

66. $f(x) = \sqrt{\cos(5x)}$

67. $y = \sqrt{x}\tan^3(\sqrt{x})$

68. $y = \frac{\sin x}{\sec x + 1}$

69. $y = \sin(\tan 3x)$

70. $y = \cos^3(\sin 2x)$

71. $y = (5x + 8)^2(1 - \sqrt{x})$

72. $y = (x^2 + x)^3\sin^5 x$

in Exercises 73 – 83, use implicit differentiate to differentiate the following functions with respect to $x$.

73. $8x^2 + y^2 = 10$

74. $4x^3 - 2y^3 = x$

75. $2x^3 + x^2y + y^3 = 1$

76. $5x^2 + 2x^2y + y^2 = 8$

77. $5x^3 - xy - 4y^2 = 0$

78. $x^3 + 4x^2y^2 - 3xy^3 + 2x = 0$

79. $\sin^2 3y = x + y - 1$

80. $x = \sin xy$

81. $x^2y^3 + 4xy + x - 6y = 2$

82. $4 - 7xy = (y^2 + 4)^5$

83. $y^2 = x \cos y$

In Exercises 84 – 95, find $\frac{dy}{dx}$ using logarithmic differentiation.

84. $y = x\sqrt{1+x^2}$

85. $y = \sqrt{\frac{x-1}{x+1}}$

86. $y = \frac{(x^2-8)^{1/3}\sqrt{x^2+1}}{x^6-7x+5}$

87. $y = \frac{\sin x \cos^3 x \tan^5 x}{\sqrt{x}}$

88. $y = (5x+2)^2(6x+1)^2$

89. $y = \sqrt{4x+7}(x-5)^3$

90. $y = (x^2+3)^5\sqrt{x+1}$

91. $y = (x+1)^2(x+2)^3(x+3)^4$

92. $y = \sqrt[3]{2x+1}(4x-1)^2(3x+5)^4$

93. $y = (2x-3)^5\sqrt{x+1}(7x+2)^3$

94. $y = \sqrt{(3x^2+2)}\sqrt{6x-7}$

95. $y = (x^2+3)^{3/2}(3x-4)^{5/3}\sqrt{x}$

In Exercises 96–119 find $f'(x)$ if $f(x)$ equals the given expression.

96. $\tan^{-1}(3x - 5)$

97. $\sin^{-1}\left(\dfrac{x}{3}\right)$

98. $\sin^{-1}\sqrt{x}$

99. $\tan^{-1} x^2$

100. $e^{-x} \text{arcsec}\, e^{-x}$

101. $\sqrt{\text{arcsec}\, 3x}$

102. $x^2 \arctan x^2$

103. $\tan^{-1}(\sin 2x)$

104. $(1 + \cos^{-1} 3x)^3$

105. $x^2 \sec^{-1} 5x$

106. $\ln(\arctan x^2)$

107. $\arcsin(\ln x)$

108. $\dfrac{1}{\sin^{-1} x}$

109. $\arctan\left(\dfrac{x+1}{x-1}\right)$

110. $\sec^{-1}\sqrt{x^2 - 1}$

111. $\left(\dfrac{1}{x} - \arcsin\dfrac{1}{x}\right)^4$

112. $\dfrac{\arctan x}{x^2 + 1}$

113. $\cos^{-1}(\cos e^x)$

114. $\sqrt{x}\,\sec^{-1}\sqrt{x}$

115. $\dfrac{e^{2x}}{\sin^{-1} 5x}$

116. $3^{\arcsin x^3}$

117. $x \arccos\sqrt{4x + 1}$

118. $(\tan x)^{\arctan x}$

119. $(\tan^{-1} 4x)^{\tan^{-1} 4x}$

Find $y'$ in Exercises 120 and 121.

120. $x^2 + x\sin^{-1} y = ye^x$

121. $\ln(x + y) = \tan^{-1}(xy)$

In Exercises 122–135, verify the identities.

122. $\cosh x + \sinh x = e^x$

123. $\cosh x - \sinh x = e^{-x}$

124. $\sinh(-x) = -\sinh x$

125. $\cosh(-x) = \cosh x$

126. $\sinh(x + y) = \sinh x \cosh y + \cosh x \sinh y$

127. $\cosh(x + y) = \cosh x \cosh y + \sinh x \sinh y$

128. $\sinh 2x = 2\sinh x \cosh x$

129. $\cosh 2x = \cosh^2 x + \sinh^2 x$

130. $\tanh(x + y) = \dfrac{\tanh x + \tanh y}{1 + \tanh x \tanh y}$

131. $\tanh 2x = \dfrac{2\tanh x}{1 + \tanh^2 x}$

132. $\cosh\dfrac{x}{2} = \sqrt{\dfrac{1 + \cosh x}{2}}$

133. $\tanh\dfrac{x}{2} = \dfrac{\sinh x}{1 + \cosh x}$

134. $\sinh x + \sinh y = 2\sinh\frac{1}{2}(x + y)\cosh\frac{1}{2}(x - y)$

135. $(\cosh x + \sinh x)^n = \cosh nx + \sinh nx$ for every positive integer $n$

In Exercises 136–30 find $f'(x)$ if $f(x)$ equals the given expression.

136. $\sinh 5x$

137. $\cosh\sqrt{4x^2 + 3}$

138. $\sqrt{x}\tanh\sqrt{x}$

139. $x \csch e^{4x}$

140. $(\operatorname{sech}\, x^2)(x^2 + 1)$

141. $(\coth x)(\cot x)$

142. $\cosh x^3$

143. $\sinh(x^2 + 1)$

144. $\cosh^3 x$

145. $\sinh^2 3x$

146. $\ln(\sinh 2x)$

147. $\arctan(\tanh x)$

148. $e^{4x}\operatorname{sech}\, x$

149. $\sqrt{\operatorname{sech}\, 5x}$

150. $\dfrac{1}{(\tanh x + 1)}$

151. $(1 + \cosh x)(1 - \cosh x)$

[//]: # (separator)

152. Find $y'$ if $\cosh y = ye^x$.

153. Find $y'$ if $x^2\tanh y = \ln y$.

Answers on **Page ** (Questions about proofs do not need answers)
