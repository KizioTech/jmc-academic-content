---
id: mathematics.calculus.differentiation-logarithmic-and-inverse-trig
title: "Differentiation: Logarithmic and Inverse Trigonometric Functions"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Logarithmic differentiation and derivatives of inverse trigonometric functions, with worked examples."
order: 16
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.differentiation
  - mathematics.calculus.differentiation-techniques
  - mathematics.calculus.differentiation-exponential-and-implicit
  - mathematics.calculus.differentiation-hyperbolic-and-higher-order
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Logarithmic Differentiation

### Core Insights

In [Techniques of Differentiation](differentiation-techniques.md#techniques-of-differentiation), we established the Product Rule and Quotient Rule, which provide systematic methods for differentiating products and quotients of functions. While these rules are powerful, their application can become exceedingly cumbersome when dealing with expressions involving multiple factors, high powers, or nested radicals. Consider, for instance, the function $$y = \frac{x^5}{(1-10x)\sqrt{x^2+2}}.$$

Although the Quotient Rule could theoretically be applied to find $\frac{dy}{dx}$, the computation would involve extensive algebraic manipulation, multiple applications of both the Product and Quotient Rules, and would be highly prone to error. The resulting expression, while correct, would require substantial simplification.

Similarly, functions of the form $y = [f(x)]^{g(x)}$, where both the base and exponent depend on $x$, cannot be differentiated using the Power Rule alone (which requires a constant exponent) or the exponential rule alone (which requires a constant base). For example, the function $y = x^x$ falls into neither category and resists standard differentiation techniques.

In such cases, a powerful technique known as *logarithmic differentiation* provides an elegant alternative. This method exploits the properties of logarithms to transform products into sums, quotients into differences, and powers into products, thereby simplifying the structure of the function before differentiation. After taking logarithms of both sides of an equation, we differentiate implicitly with respect to $x$ (as developed in [Implicit Differentiation](differentiation-exponential-and-implicit.md#implicit-differentiation)) and then solve for $\frac{dy}{dx}$.

Logarithmic differentiation is particularly useful in three situations:

1.  When differentiating products or quotients involving many factors,

2.  When differentiating expressions with fractional or complicated powers,

3.  When differentiating functions of the form $y = [f(x)]^{g(x)}$, where both base and exponent vary.

#### The Procedure for Logarithmic Differentiation

To differentiate a function $y = f(x)$ using logarithmic differentiation, follow these steps:

1.  Take the natural logarithm of both sides: $\ln y = \ln[f(x)]$.

2.  Simplify the right side using logarithm properties:

    - $\ln(AB) = \ln A + \ln B$ (products become sums),

    - $\ln\left(\frac{A}{B}\right) = \ln A - \ln B$ (quotients become differences),

    - $\ln(A^n) = n\ln A$ (powers become products).

3.  Differentiate both sides implicitly with respect to $x$. On the left side, use the Chain Rule to obtain $\frac{1}{y}\frac{dy}{dx}$.

4.  Solve algebraically for $\frac{dy}{dx}$ by multiplying both sides by $y$.

5.  Substitute the original expression for $y$ if a final answer in terms of $x$ alone is desired.

#### A Detailed Example

Let us apply logarithmic differentiation to $$y = \frac{x^5}{(1-10x)\sqrt{x^2+2}}.$$

**Step 1:** Take the natural logarithm of both sides. $$\ln y = \ln\left[\frac{x^5}{(1-10x)\sqrt{x^2+2}}\right].$$

**Step 2:** Apply logarithm properties to simplify.

Using the quotient rule for logarithms, $$\ln y = \ln(x^5) - \ln[(1-10x)\sqrt{x^2+2}].$$

Using the product rule for logarithms on the second term, $$\ln y = \ln(x^5) - [\ln(1-10x) + \ln\sqrt{x^2+2}].$$

Using the power rule for logarithms, $$\ln y = 5\ln x - \ln(1-10x) - \frac{1}{2}\ln(x^2+2).$$

**Step 3:** Differentiate both sides implicitly with respect to $x$.

On the left side, using the Chain Rule (as developed in [Derivatives of Exponential and Logarithmic Functions](differentiation-exponential-and-implicit.md#derivatives-of-exponential-and-logarithmic-functions)), $$\frac{d}{dx}[\ln y] = \frac{1}{y}\frac{dy}{dx}.$$

On the right side, differentiating term by term: $$\begin{aligned}
    \frac{d}{dx}[5\ln x] &= \frac{5}{x},\\
    \frac{d}{dx}[\ln(1-10x)] &= \frac{1}{1-10x} \cdot (-10) = \frac{-10}{1-10x},\\
    \frac{d}{dx}\left[\frac{1}{2}\ln(x^2+2)\right] &= \frac{1}{2} \cdot \frac{1}{x^2+2} \cdot 2x = \frac{x}{x^2+2}.
\end{aligned}$$

Combining these results, $$\frac{1}{y}\frac{dy}{dx} = \frac{5}{x} - \frac{-10}{1-10x} - \frac{x}{x^2+2}.$$

Simplifying, $$\frac{1}{y}\frac{dy}{dx} = \frac{5}{x} + \frac{10}{1-10x} - \frac{x}{x^2+2}.$$

**Step 4:** Solve for $\frac{dy}{dx}$ by multiplying both sides by $y$. $$\frac{dy}{dx} = y\left[\frac{5}{x} + \frac{10}{1-10x} - \frac{x}{x^2+2}\right].$$

**Step 5:** Substitute the original expression for $y$. $$\frac{dy}{dx} = \frac{x^5}{(1-10x)\sqrt{x^2+2}}\left[\frac{5}{x} + \frac{10}{1-10x} - \frac{x}{x^2+2}\right].$$

This final form is considerably simpler to obtain than the result of applying the Quotient Rule directly, and it clearly displays the contribution of each factor to the overall rate of change. Moreover, the answer is already in a relatively simplified form, which improves our understanding of the differentiation process.

#### Differentiating Functions of the Form $y = [f(x)]^{g(x)}$

A particularly important application of logarithmic differentiation arises when both the base and the exponent of a function depend on $x$. Such functions cannot be handled by the Power Rule (which assumes a constant exponent) or by the exponential differentiation rule (which assumes a constant base).

Consider the function $y = x^x$. We can immediately observe that neither the Power Rule $\frac{d}{dx}[x^n] = nx^{n-1}$ nor the exponential differentiation rule $\frac{d}{dx}[a^x] = a^x\ln a$ applies directly. The Power Rule requires the exponent to be constant, while the exponential rule requires the base to be constant. In this case, both vary with $x$.

To resolve this, we use logarithmic differentiation. Taking the natural logarithm of both sides, $$\ln y = \ln(x^x) = x\ln x.$$

Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[x\ln x].$$

On the right side, we must use the Product Rule: $$\frac{d}{dx}[x\ln x] = \frac{d}{dx}[x] \cdot \ln x + x \cdot \frac{d}{dx}[\ln x] = 1 \cdot \ln x + x \cdot \frac{1}{x} = \ln x + 1.$$

Therefore, $$\frac{1}{y}\frac{dy}{dx} = \ln x + 1.$$

Multiplying both sides by $y$, $$\frac{dy}{dx} = y(\ln x + 1).$$

Substituting $y = x^x$, $$\frac{dy}{dx} = x^x(\ln x + 1).$$

This result cannot be obtained by any other elementary method and illustrates the power and necessity of logarithmic differentiation for such functions.

More generally, if $y = [f(x)]^{g(x)}$, we proceed as follows: $$\ln y = g(x)\ln f(x).$$

Differentiating implicitly and applying the Product Rule on the right, $$\frac{1}{y}\frac{dy}{dx} = g'(x)\ln f(x) + g(x) \cdot \frac{f'(x)}{f(x)}.$$

Therefore, $$\frac{dy}{dx} = [f(x)]^{g(x)}\left[g'(x)\ln f(x) + g(x)\frac{f'(x)}{f(x)}\right].$$

#### Important Distinctions

Before proceeding to examples, it is essential to distinguish between different types of functions to avoid applying incorrect differentiation rules. The following table summarizes these distinctions:

|                                |                                       |
|:-------------------------------|:--------------------------------------|
| $\frac{d}{dx}[c] = 0$              | Constant Differentiation              |
| $\frac{d}{dx}[x^n] = nx^{n-1}$     | Power Rule                            |
| $\frac{d}{dx}[a^x] = a^x\ln a$     | Derivative of an Exponential Function |
| $\frac{d}{dx}[x^x] = x^x(1+\ln x)$ | Logarithmic Differentiation           |

It is crucial to recognize which rule applies in each situation:

- $y = x^n$ (constant exponent) → Use Power Rule: $\frac{dy}{dx} = nx^{n-1}$

- $y = a^x$ (constant base) → Use exponential rule: $\frac{dy}{dx} = a^x\ln a$

- $y = x^x$ (both vary) → Use logarithmic differentiation: $\frac{dy}{dx} = x^x(1+\ln x)$

Confusing these cases leads to incorrect results and is one of the most common errors in differentiation. Careful attention to the structure of the function is therefore essential.

> [!NOTE] Key Observation
> Logarithmic differentiation does not eliminate the need for other differentiation rules. Rather, it transforms a complex differentiation problem into a simpler one by converting multiplicative relationships into additive ones. After taking logarithms and simplifying, we still apply the Chain Rule, Product Rule, and standard derivative formulas. The power of the method lies in this transformation, which reduces algebraic complexity and makes the differentiation process more tractable.

### Worked Examples

> [!QUESTION]
> Differentiate $y = (1-3x)^{\cos x}$.

> [!SOLUTION]
> Taking the natural logarithm of both sides, $$\ln y = \ln[(1-3x)^{\cos x}] = \cos x \ln(1-3x).$$
>
> Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[\cos x \ln(1-3x)].$$
>
> On the right side, we apply the Product Rule: $$\frac{d}{dx}[\cos x \ln(1-3x)] = \frac{d}{dx}[\cos x] \cdot \ln(1-3x) + \cos x \cdot \frac{d}{dx}[\ln(1-3x)].$$
>
> We have $$\frac{d}{dx}[\cos x] = -\sin x,$$ and using the Chain Rule, $$\frac{d}{dx}[\ln(1-3x)] = \frac{1}{1-3x} \cdot (-3) = \frac{-3}{1-3x}.$$
>
> Therefore, $$\frac{d}{dx}[\cos x \ln(1-3x)] = (-\sin x)\ln(1-3x) + \cos x \cdot \frac{-3}{1-3x}.$$
>
> Simplifying, $$\frac{1}{y}\frac{dy}{dx} = -\sin x \ln(1-3x) - \frac{3\cos x}{1-3x}.$$
>
> Multiplying both sides by $y$, $$\frac{dy}{dx} = y\left[-\sin x \ln(1-3x) - \frac{3\cos x}{1-3x}\right].$$
>
> Substituting $y = (1-3x)^{\cos x}$, $$\frac{dy}{dx} = (1-3x)^{\cos x}\left[-\sin x \ln(1-3x) - \frac{3\cos x}{1-3x}\right].$$

> [!QUESTION]
> Differentiate $f(x) = (5-3x^2)^7\sqrt{6x^2+8x-12}$.

> [!SOLUTION]
> Taking the natural logarithm of both sides, $$\ln f(x) = \ln[(5-3x^2)^7\sqrt{6x^2+8x-12}].$$
>
> Using logarithm properties, $$\ln f(x) = \ln(5-3x^2)^7 + \ln(6x^2+8x-12)^{1/2}.$$
>
> $$\ln f(x) = 7\ln(5-3x^2) + \frac{1}{2}\ln(6x^2+8x-12).$$
>
> Differentiating both sides implicitly, $$\frac{f'(x)}{f(x)} = 7 \cdot \frac{1}{5-3x^2} \cdot (-6x) + \frac{1}{2} \cdot \frac{1}{6x^2+8x-12} \cdot (12x+8).$$
>
> Simplifying each term, $$\frac{f'(x)}{f(x)} = \frac{-42x}{5-3x^2} + \frac{12x+8}{2(6x^2+8x-12)}.$$
>
> $$\frac{f'(x)}{f(x)} = \frac{-42x}{5-3x^2} + \frac{6x+4}{6x^2+8x-12}.$$
>
> Multiplying both sides by $f(x)$, $$f'(x) = f(x)\left[\frac{-42x}{5-3x^2} + \frac{6x+4}{6x^2+8x-12}\right].$$
>
> Substituting the original expression for $f(x)$, $$f'(x) = (5-3x^2)^7\sqrt{6x^2+8x-12}\left[\frac{-42x}{5-3x^2} + \frac{6x+4}{6x^2+8x-12}\right].$$

> [!QUESTION]
> Differentiate $y = (2x-e^{8x})^{\sin 2x}$.

> [!SOLUTION]
> Taking the natural logarithm of both sides, $$\ln y = \ln[(2x-e^{8x})^{\sin 2x}] = \sin 2x \ln(2x-e^{8x}).$$
>
> Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[\sin 2x \ln(2x-e^{8x})].$$
>
> Using the Product Rule on the right side, $$\frac{d}{dx}[\sin 2x \ln(2x-e^{8x})] = \frac{d}{dx}[\sin 2x] \cdot \ln(2x-e^{8x}) + \sin 2x \cdot \frac{d}{dx}[\ln(2x-e^{8x})].$$
>
> We have $$\frac{d}{dx}[\sin 2x] = 2\cos 2x,$$ and using the Chain Rule, $$\frac{d}{dx}[\ln(2x-e^{8x})] = \frac{1}{2x-e^{8x}} \cdot (2-8e^{8x}) = \frac{2-8e^{8x}}{2x-e^{8x}}.$$
>
> Therefore, $$\frac{1}{y}\frac{dy}{dx} = 2\cos 2x \ln(2x-e^{8x}) + \sin 2x \cdot \frac{2-8e^{8x}}{2x-e^{8x}}.$$
>
> Simplifying, $$\frac{1}{y}\frac{dy}{dx} = 2\cos 2x \ln(2x-e^{8x}) + \frac{\sin 2x(2-8e^{8x})}{2x-e^{8x}}.$$
>
> Multiplying both sides by $y$, $$\frac{dy}{dx} = y\left[2\cos 2x \ln(2x-e^{8x}) + \frac{\sin 2x(2-8e^{8x})}{2x-e^{8x}}\right].$$
>
> Substituting $y = (2x-e^{8x})^{\sin 2x}$, $$\frac{dy}{dx} = (2x-e^{8x})^{\sin 2x}\left[2\cos 2x \ln(2x-e^{8x}) + \frac{\sin 2x(2-8e^{8x})}{2x-e^{8x}}\right].$$

> [!QUESTION]
> Differentiate $y = \dfrac{\sqrt{5x+8}\sqrt[3]{1-9\cos 4x}}{\sqrt[4]{t^2+10t}}$.

> [!SOLUTION]
> Taking the natural logarithm of both sides and using logarithm properties, $$\begin{aligned} \ln y &= \ln\left(\frac{\sqrt{5x+8}\sqrt[3]{1-9\cos 4x}}{\sqrt[4]{t^2+10t}}\right)\\ &= \ln(5x+8)^{\frac{1}{2}} + \ln(1-9\cos 4x)^{\frac{1}{3}} - \ln(t^2+10t)^{\frac{1}{4}}\\ &= \frac{1}{2}\ln(5x+8) + \frac{1}{3}\ln(1-9\cos 4x) - \frac{1}{4}\ln(t^2+10t). \end{aligned}$$
>
> Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{1}{2} \cdot \frac{5}{5x+8} + \frac{1}{3} \cdot \frac{36\sin 4x}{1-9\cos 4x} - \frac{1}{4} \cdot \frac{2t+10}{t^2+10t}.$$
>
> Simplifying each term, $$\frac{y'}{y}=\frac{1}{2}\cdot\frac{5}{5x+8}+ \frac{1}{\cancel{3}^{\color{blue}1}}\cdot\frac{\cancel{36}^{\color{blue}12}\sin 4x}{1-9\cos 4x}-\frac{1}{\cancel{4}^{\color{blue}2}}\cdot\frac{\cancel{2t+10}^{\color{blue}t+5}}{t^2 +10t}$$ $$\frac{1}{y}\frac{dy}{dx} = \frac{5}{2(5x+8)} + \frac{12\sin 4x}{1-9\cos 4x} - \frac{t+5}{2(t^2+10t)}.$$
>
> Multiplying both sides by $y$, $$\frac{dy}{dx} = y\left[\frac{5}{2(5x+8)} + \frac{12\sin 4x}{1-9\cos 4x} - \frac{t+5}{2(t^2+10t)}\right].$$
>
> Substituting the original expression for $y$, $$\frac{dy}{dx} = \frac{\sqrt{5x+8}\sqrt[3]{1-9\cos 4x}}{\sqrt[4]{t^2+10t}}\left[\frac{5}{2(5x+8)} + \frac{12\sin 4x}{1-9\cos 4x} - \frac{t+5}{2(t^2+10t)}\right].$$
>
> **Key Advantages of Logarithmic Differentiation.**
>
> Logarithmic differentiation offers several advantages:
>
> - It simplifies the differentiation of products and quotients by converting them to sums and differences.
>
> - It handles functions with variable bases and exponents that are otherwise intractable.
>
> - It often produces results in a more compact and interpretable form.
>
> - It reduces the likelihood of algebraic errors in complicated expressions.
>
> - The final answer naturally displays the contribution of each factor to the derivative.
>
>
> Logarithmic differentiation is an indispensable technique for handling functions that would be difficult or impossible to differentiate by other methods. By transforming multiplicative relationships into additive ones, it leverages the power of logarithms to simplify the differentiation process. When combined with a solid understanding of implicit differentiation ([Implicit Differentiation](differentiation-exponential-and-implicit.md#implicit-differentiation)) and the derivatives of exponential and logarithmic functions ([Derivatives of Exponential and Logarithmic Functions](differentiation-exponential-and-implicit.md#derivatives-of-exponential-and-logarithmic-functions)), this technique significantly expands the range of functions one can differentiate efficiently and accurately.

> [!QUESTION]
> Find $\frac{dy}{dx}$ using logarithmic differentiation:
>
> 1)  $y = x\sqrt{x^2 + 1}, \quad x > 0$
>
> 2)  $y = \sqrt{\dfrac{x^2 - 1}{x^2 + 1}}, \quad x > 1$
>
> 3)  $y = x^{2/x}, \quad x > 0$
>
> 4)  $y = (x - 2)^{x+1}, \quad x > 2$
>
> 5)  $y = x^{\ln x}, \quad x > 0$

> [!SOLUTION]
> 1)  $y = x\sqrt{x^2 + 1}, \quad x > 0$
>
>     Taking the natural logarithm of both sides, $$\ln y = \ln\left[x\sqrt{x^2 + 1}\right].$$
>
>     Using logarithm properties to separate the product, $$\ln y = \ln x + \ln(x^2 + 1)^{1/2}.$$
>
>     Applying the power rule for logarithms, $$\ln y = \ln x + \frac{1}{2}\ln(x^2 + 1).$$
>
>     Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[\ln x] + \frac{1}{2} \cdot \frac{d}{dx}[\ln(x^2 + 1)].$$
>
>     We have $$\frac{d}{dx}[\ln x] = \frac{1}{x},$$ and using the Chain Rule, $$\frac{d}{dx}[\ln(x^2 + 1)] = \frac{1}{x^2 + 1} \cdot 2x = \frac{2x}{x^2 + 1}.$$
>
>     Therefore, $$\frac{1}{y}\frac{dy}{dx} = \frac{1}{x} + \frac{1}{2} \cdot \frac{2x}{x^2 + 1} = \frac{1}{x} + \frac{x}{x^2 + 1}.$$
>
>     Multiplying both sides by $y$, $$\frac{dy}{dx} = y\left[\frac{1}{x} + \frac{x}{x^2 + 1}\right].$$
>
>     Substituting $y = x\sqrt{x^2 + 1}$, $$\frac{dy}{dx} = x\sqrt{x^2 + 1}\left[\frac{1}{x} + \frac{x}{x^2 + 1}\right].$$
>
>     Simplifying, $$\frac{dy}{dx} = \sqrt{x^2 + 1} + \frac{x^2}{\sqrt{x^2 + 1}}.$$
>
>     Combining over a common denominator, $$\frac{dy}{dx} = \frac{x^2 + 1 + x^2}{\sqrt{x^2 + 1}} = \frac{2x^2 + 1}{\sqrt{x^2 + 1}}.$$
>
> 2)  $y = \sqrt{\dfrac{x^2 - 1}{x^2 + 1}}, \quad x > 1$
>
>     Taking the natural logarithm of both sides, $$\ln y = \ln\left[\sqrt{\frac{x^2 - 1}{x^2 + 1}}\right].$$
>
>     Rewriting the square root and applying logarithm properties, $$\ln y = \ln\left[\left(\frac{x^2 - 1}{x^2 + 1}\right)^{1/2}\right] = \frac{1}{2}\ln\left(\frac{x^2 - 1}{x^2 + 1}\right).$$
>
>     Using the quotient rule for logarithms, $$\ln y = \frac{1}{2}[\ln(x^2 - 1) - \ln(x^2 + 1)].$$
>
>     Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{1}{2}\left[\frac{d}{dx}[\ln(x^2 - 1)] - \frac{d}{dx}[\ln(x^2 + 1)]\right].$$
>
>     Using the Chain Rule on each logarithm, $$\frac{d}{dx}[\ln(x^2 - 1)] = \frac{2x}{x^2 - 1}, \qquad \frac{d}{dx}[\ln(x^2 + 1)] = \frac{2x}{x^2 + 1}.$$
>
>     Therefore, $$\frac{1}{y}\frac{dy}{dx} = \frac{1}{2}\left[\frac{2x}{x^2 - 1} - \frac{2x}{x^2 + 1}\right].$$
>
>     Simplifying, $$\frac{1}{y}\frac{dy}{dx} = x\left[\frac{1}{x^2 - 1} - \frac{1}{x^2 + 1}\right].$$
>
>     Combining the fractions, $$\frac{1}{y}\frac{dy}{dx} = x\left[\frac{(x^2 + 1) - (x^2 - 1)}{(x^2 - 1)(x^2 + 1)}\right] = x\left[\frac{2}{(x^2 - 1)(x^2 + 1)}\right] = \frac{2x}{(x^2 - 1)(x^2 + 1)}.$$
>
>     Multiplying both sides by $y$, $$\frac{dy}{dx} = y \cdot \frac{2x}{(x^2 - 1)(x^2 + 1)}.$$
>
>     Substituting $y = \sqrt{\frac{x^2 - 1}{x^2 + 1}}$, $$\frac{dy}{dx} = \sqrt{\frac{x^2 - 1}{x^2 + 1}} \cdot \frac{2x}{(x^2 - 1)(x^2 + 1)}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{2x}{\sqrt{x^2 - 1} \cdot (x^2 + 1)^{3/2}}.$$
>
>     Alternatively, this can be written as $$\frac{dy}{dx} = \frac{2x}{(x^2 + 1)\sqrt{(x^2 - 1)(x^2 + 1)}}.$$
>
> 3)  $y = x^{2/x}, \quad x > 0$
>
>     This is a function where both the base and exponent depend on $x$, so logarithmic differentiation is necessary.
>
>     Taking the natural logarithm of both sides, $$\ln y = \ln\left[x^{2/x}\right] = \frac{2}{x}\ln x.$$
>
>     Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}\left[\frac{2\ln x}{x}\right].$$
>
>     On the right side, we use the Quotient Rule with numerator $2\ln x$ and denominator $x$.
>
>     We have $$\frac{d}{dx}[2\ln x] = \frac{2}{x}, \qquad \frac{d}{dx}[x] = 1.$$
>
>     Applying the Quotient Rule, $$\frac{d}{dx}\left[\frac{2\ln x}{x}\right] = \frac{x \cdot \frac{2}{x} - 2\ln x \cdot 1}{x^2} = \frac{2 - 2\ln x}{x^2}.$$
>
>     Factoring the numerator, $$\frac{d}{dx}\left[\frac{2\ln x}{x}\right] = \frac{2(1 - \ln x)}{x^2}.$$
>
>     Therefore, $$\frac{1}{y}\frac{dy}{dx} = \frac{2(1 - \ln x)}{x^2}.$$
>
>     Multiplying both sides by $y$, $$\frac{dy}{dx} = y \cdot \frac{2(1 - \ln x)}{x^2}.$$
>
>     Substituting $y = x^{2/x}$, $$\frac{dy}{dx} = x^{2/x} \cdot \frac{2(1 - \ln x)}{x^2}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{2x^{2/x}(1 - \ln x)}{x^2} = \frac{2(1 - \ln x)}{x^{2 - 2/x}}.$$
>
> 4)  $y = (x - 2)^{x+1}, \quad x > 2$
>
>     This is another function with both variable base and exponent.
>
>     Taking the natural logarithm of both sides, $$\ln y = \ln[(x - 2)^{x+1}] = (x+1)\ln(x - 2).$$
>
>     Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[(x+1)\ln(x - 2)].$$
>
>     On the right side, we use the Product Rule: $$\frac{d}{dx}[(x+1)\ln(x - 2)] = \frac{d}{dx}[x+1] \cdot \ln(x - 2) + (x+1) \cdot \frac{d}{dx}[\ln(x - 2)].$$
>
>     We have $$\frac{d}{dx}[x+1] = 1,$$ and using the Chain Rule, $$\frac{d}{dx}[\ln(x - 2)] = \frac{1}{x - 2}.$$
>
>     Therefore, $$\frac{d}{dx}[(x+1)\ln(x - 2)] = 1 \cdot \ln(x - 2) + (x+1) \cdot \frac{1}{x - 2}.$$
>
>     Simplifying, $$\frac{1}{y}\frac{dy}{dx} = \ln(x - 2) + \frac{x+1}{x - 2}.$$
>
>     Multiplying both sides by $y$, $$\frac{dy}{dx} = y\left[\ln(x - 2) + \frac{x+1}{x - 2}\right].$$
>
>     Substituting $y = (x - 2)^{x+1}$, $$\frac{dy}{dx} = (x - 2)^{x+1}\left[\ln(x - 2) + \frac{x+1}{x - 2}\right].$$
>
> 5)  $y = x^{\ln x}, \quad x > 0$
>
>     Taking the natural logarithm of both sides, $$\ln y = \ln[x^{\ln x}] = \ln x \cdot \ln x = (\ln x)^2.$$
>
>     Differentiating both sides implicitly with respect to $x$, $$\frac{1}{y}\frac{dy}{dx} = \frac{d}{dx}[(\ln x)^2].$$
>
>     On the right side, we use the Chain Rule with outer function $u^2$ and inner function $u = \ln x$.
>
>     We have $$\frac{d}{dx}[(\ln x)^2] = 2(\ln x)^1 \cdot \frac{d}{dx}[\ln x] = 2\ln x \cdot \frac{1}{x}.$$
>
>     Simplifying, $$\frac{1}{y}\frac{dy}{dx} = \frac{2\ln x}{x}.$$
>
>     Multiplying both sides by $y$, $$\frac{dy}{dx} = y \cdot \frac{2\ln x}{x}.$$
>
>     Substituting $y = x^{\ln x}$, $$\frac{dy}{dx} = x^{\ln x} \cdot \frac{2\ln x}{x}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{2x^{\ln x}\ln x}{x} = 2x^{\ln x - 1}\ln x.$$

## Derivatives of Inverse Trigonometric Functions

### Core Insights

Before we dive into the derivatives of inverse trigonometric functions, let’s first understand how to differentiate inverse functions in general. This will give us a powerful tool that works for any invertible function.

### The Inverse Function Derivative Rule

Recall that two functions $f(x)$ and $g(x)$ are inverses of each other if and only if $$f(g(x)) = g(f(x)) = x.$$

To find the derivative of an inverse function, we can use implicit differentiation. Suppose $y = g(x)$ is the inverse of $f$, so that $x = f(y)$. Differentiating both sides with respect to $x$, $$1 = f'(y) \cdot \frac{dy}{dx}.$$

Solving for $\frac{dy}{dx}$, $$\frac{dy}{dx} = \frac{1}{f'(y)}.$$

Since $y = g(x)$, we can write this as:

> [!THEOREM] Derivative of an Inverse Function
> If $g$ is the inverse of a differentiable function $f$, and $f'(g(x)) \neq 0$, then $$g'(x) = \frac{1}{f'(g(x))}.$$

This formula tells us that the derivative of an inverse function is the reciprocal of the derivative of the original function, evaluated at the inverse.

For example, let $f(x) = x^3$ and $g(x) = \sqrt[3]{x}$ be its inverse. Verify the inverse function derivative formula.

First, we find the derivatives directly: $$f'(x) = 3x^2, \qquad g'(x) = \frac{1}{3}x^{-2/3} = \frac{1}{3x^{2/3}}.$$

Now using the inverse function formula, $$g'(x) = \frac{1}{f'(g(x))} = \frac{1}{3(g(x))^2} = \frac{1}{3(\sqrt[3]{x})^2} = \frac{1}{3x^{2/3}}.$$

Both methods give the same result, confirming our formula.

### Derivatives of Inverse Trigonometric Functions

The six basic trigonometric functions don’t technically have inverses over their entire domains because they fail the horizontal line test—their graphs repeat periodically. However, if we restrict their domains appropriately, we can define inverse functions that are extremely useful in mathematics and applications.

For instance, we typically define $\sin^{-1} x$ (also written as $\arcsin x$) to return angles in the range $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. This restricted range ensures each output corresponds to exactly one input. This idea is what we used to sole trigonometric equations in [Trigonometric Functions](trigonometry-functions-and-equations.md#trigonometric-functions)

> [!NOTE]
>
> The notation $\sin^{-1} x$ does not mean $\frac{1}{\sin x}$. It represents the inverse function of sine. We can also write it as $\arcsin x$ to avoid confusion. Similarly for the other inverse trig functions.
>

When we write something like $$\sin x = \frac{1}{2} \quad \Rightarrow \quad x = \sin^{-1}\left(\frac{1}{2}\right) = 30^{\circ} = \frac{\pi}{6},$$ we’re asking: "What angle has a sine of $\frac{1}{2}$?" The answer, within our restricted range, is $30°$ or $\frac{\pi}{6}$ radians.

Now let’s find the derivatives of these inverse trigonometric functions. We’ll use two approaches for the first few: the geometric method using triangles, and the algebraic method using implicit differentiation and identities.

#### Derivative of Arcsine

Let $y = \sin^{-1} x$, which means $x = \sin y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\frac{dx}{dy}} = \frac{1}{\cos y}.$$

Now we need to express $\cos y$ in terms of $x$. We’ll use a geometric approach first.

**Geometric Method:**

Since $\sin y = x$, we can think of this as $\sin y = \frac{x}{1}$, meaning in a right triangle, the opposite side is $x$ and the hypotenuse is $1$.

![Right triangle for sin y = x](../../resources/images/fig-067.svg)

*Right triangle for $\sin y = x$*

By the Pythagorean theorem, the adjacent side is $\sqrt{1 - x^2}$. Therefore, $$\cos y = \frac{\text{adjacent}}{\text{hypotenuse}} = \frac{\sqrt{1-x^2}}{1} = \sqrt{1-x^2}.$$

Thus, $$\frac{dy}{dx} = \frac{1}{\cos y} = \frac{1}{\sqrt{1-x^2}}.$$

**Algebraic Method:**

Starting from $x = \sin y$, differentiate implicitly: $$1 = \cos y \cdot \frac{dy}{dx} \quad \Rightarrow \quad \frac{dy}{dx} = \frac{1}{\cos y}.$$

Using the identity $\cos^2 y + \sin^2 y = 1$, we get $\cos^2 y = 1 - \sin^2 y$. Since $\sin y = x$, $$\cos y = \sqrt{1 - \sin^2 y} = \sqrt{1 - x^2}.$$

(We take the positive root because $y \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, where cosine is non-negative.)

Therefore, $$\frac{dy}{dx} = \frac{1}{\sqrt{1-x^2}}.$$

> [!THEOREM] Derivative of Arcsine
> $$\frac{d}{dx}[\sin^{-1} x] = \frac{1}{\sqrt{1-x^2}}, \quad -1 < x < 1.$$

#### Derivative of Arccosine

Let $y = \cos^{-1} x$, so $x = \cos y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\frac{dx}{dy}} = \frac{1}{-\sin y} = -\frac{1}{\sin y}.$$

**Geometric Method:**

Since $\cos y = x = \frac{x}{1}$, the adjacent side is $x$ and the hypotenuse is $1$.

![Right triangle for cos y = x](../../resources/images/fig-068.svg)

*Right triangle for $\cos y = x$*

By the Pythagorean theorem, the opposite side is $\sqrt{1-x^2}$. Therefore, $$\sin y = \sqrt{1-x^2}.$$

Thus, $$\frac{dy}{dx} = -\frac{1}{\sin y} = -\frac{1}{\sqrt{1-x^2}}.$$

> [!THEOREM] Derivative of Arccosine
> $$\frac{d}{dx}[\cos^{-1} x] = -\frac{1}{\sqrt{1-x^2}}, \quad -1 < x < 1.$$

#### Derivative of Arctangent

Let $y = \tan^{-1} x$, so $x = \tan y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\sec^2 y}.$$

**Geometric Method:**

Since $\tan y = x = \frac{x}{1}$, the opposite side is $x$ and the adjacent side is $1$.

![Right triangle for tan y = x](../../resources/images/fig-069.svg)

*Right triangle for $\tan y = x$*

By the Pythagorean theorem, the hypotenuse is $\sqrt{1+x^2}$. Since $\sec y = \frac{\text{hypotenuse}}{\text{adjacent}}$, $$\sec y = \sqrt{1+x^2} \quad \Rightarrow \quad \sec^2 y = 1 + x^2.$$

Therefore, $$\frac{dy}{dx} = \frac{1}{\sec^2 y} = \frac{1}{1+x^2}.$$

> [!THEOREM] Derivative of Arctangent
> $$\frac{d}{dx}[\tan^{-1} x] = \frac{1}{1+x^2}, \quad -\infty < x < \infty.$$

#### Derivative of Arccotangent

Let $y = \cot^{-1} x$, so $x = \cot y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\frac{dx}{dy}} = \frac{1}{-\csc^2 y} = -\frac{1}{\csc^2 y}.$$

**Geometric Method:**

Since $\cot y = x = \frac{x}{1}$, the adjacent side is $x$ and the opposite side is $1$.

![Right triangle for cot y = x](../../resources/images/fig-070.svg)

*Right triangle for $\cot y = x$*

By the Pythagorean theorem, the hypotenuse is $\sqrt{1+x^2}$. Since $\csc y = \frac{\text{hypotenuse}}{\text{opposite}}$, $$\csc y = \frac{\sqrt{1+x^2}}{1} = \sqrt{1+x^2} \quad \Rightarrow \quad \csc^2 y = 1 + x^2.$$

Therefore, $$\frac{dy}{dx} = -\frac{1}{\csc^2 y} = -\frac{1}{1+x^2}.$$

> [!THEOREM] Derivative of Arccotangent
> $$\frac{d}{dx}[\cot^{-1} x] = -\frac{1}{1+x^2}, \quad -\infty < x < \infty.$$

#### Derivative of Arcsecant

Let $y = \sec^{-1} x$, so $x = \sec y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\frac{dx}{dy}} = \frac{1}{\sec y \tan y}.$$

**Geometric Method:**

Since $\sec y = x = \frac{x}{1}$, the hypotenuse is $x$ and the adjacent side is $1$.

![Right triangle for sec y = x](../../resources/images/fig-071.svg)

*Right triangle for $\sec y = x$*

By the Pythagorean theorem, the opposite side is $\sqrt{x^2-1}$. Therefore, $$\tan y = \frac{\text{opposite}}{\text{adjacent}} = \frac{\sqrt{x^2-1}}{1} = \sqrt{x^2-1}.$$

Thus, $$\frac{dy}{dx} = \frac{1}{\sec y \tan y} = \frac{1}{x \cdot \sqrt{x^2-1}}.$$

Since $x$ could be negative, we write this with absolute value: $$\frac{dy}{dx} = \frac{1}{|x|\sqrt{x^2-1}}.$$

> [!THEOREM] Derivative of Arcsecant
> $$\frac{d}{dx}[\sec^{-1} x] = \frac{1}{|x|\sqrt{x^2-1}}, \quad |x| > 1.$$

#### Derivative of Arccosecant

Let $y = \csc^{-1} x$, so $x = \csc y$. Using the inverse function derivative formula, $$\frac{dy}{dx} = \frac{1}{\frac{dx}{dy}} = \frac{1}{-\csc y \cot y} = -\frac{1}{\csc y \cot y}.$$

**Geometric Method:**

Since $\csc y = x = \frac{x}{1}$, the hypotenuse is $x$ and the opposite side is $1$.

![Right triangle for csc y = x](../../resources/images/fig-072.svg)

*Right triangle for $\csc y = x$*

By the Pythagorean theorem, the adjacent side is $\sqrt{x^2-1}$. Therefore, $$\cot y = \frac{\text{adjacent}}{\text{opposite}} = \frac{\sqrt{x^2-1}}{1} = \sqrt{x^2-1}.$$

Thus, $$\frac{dy}{dx} = -\frac{1}{\csc y \cot y} = -\frac{1}{x \cdot \sqrt{x^2-1}}.$$

Since $x$ could be negative, we write this with absolute value: $$\frac{dy}{dx} = -\frac{1}{|x|\sqrt{x^2-1}}.$$

> [!THEOREM] Derivative of Arccosecant
> $$\frac{d}{dx}[\csc^{-1} x] = -\frac{1}{|x|\sqrt{x^2-1}}, \quad |x| > 1.$$

#### Summary of All Six Derivatives

Now that we’ve derived all six derivatives using the geometric method, here’s a complete summary:

> [!THEOREM] Derivatives of Inverse Trigonometric Functions
> For functions $u = u(x)$:
>
> |                                                                           |                                                                            |
> |:--------------------------------------------------------------------------|:---------------------------------------------------------------------------|
> | $\dfrac{d}{dx}[\sin^{-1} u] = \dfrac{1}{\sqrt{1-u^2}} \cdot \frac{du}{dx}$    | $\dfrac{d}{dx}[\cos^{-1} u] = -\dfrac{1}{\sqrt{1-u^2}} \cdot \frac{du}{dx}$    |
> | $\dfrac{d}{dx}[\tan^{-1} u] = \dfrac{1}{1+u^2} \cdot \frac{du}{dx}$           | $\dfrac{d}{dx}[\cot^{-1} u] = -\dfrac{1}{1+u^2} \cdot \frac{du}{dx}$           |
> | $\dfrac{d}{dx}[\sec^{-1} u] = \dfrac{1}{|u|\sqrt{u^2-1}} \cdot \frac{du}{dx}$ | $\dfrac{d}{dx}[\csc^{-1} u] = -\dfrac{1}{|u|\sqrt{u^2-1}} \cdot \frac{du}{dx}$ |

> [!NOTE] Pattern Recognition
> Notice that the derivatives of the co-functions ($\cos^{-1}$, $\cot^{-1}$, $\csc^{-1}$) are the negatives of their corresponding function derivatives. This mirrors the pattern we saw with the regular trigonometric functions.

### Worked Examples

> [!QUESTION]
> Differentiate with respect to $x$.
>
> 1)  $y = \sin^{-1}(x^3)$
>
> 2)  $y = \sec^{-1}(e^x)$
>
> 3)  $y = x^2(\sin^{-1} x)^3$

> [!SOLUTION]
> 1)  $y = \sin^{-1}(x^3)$
>
>     We’ll use the chain rule. Let $u = x^3$, so $\frac{du}{dx} = 3x^2$.
>
>     Then $y = \sin^{-1} u$, and $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = \frac{1}{\sqrt{1-u^2}} \cdot 3x^2 = \frac{3x^2}{\sqrt{1-(x^3)^2}}.$$
>
>     Therefore, $$\frac{d}{dx}[\sin^{-1}(x^3)] = \frac{3x^2}{\sqrt{1-x^6}}.$$
>
> 2)  $y = \sec^{-1}(e^x)$
>
>     Let $u = e^x$, so $\frac{du}{dx} = e^x$.
>
>     Using the chain rule, $$\frac{dy}{dx} = \frac{1}{|u|\sqrt{u^2-1}} \cdot \frac{du}{dx} = \frac{1}{|e^x|\sqrt{(e^x)^2-1}} \cdot e^x.$$
>
>     Since $e^x > 0$ for all $x$, we have $|e^x| = e^x$, so $$\frac{dy}{dx} = \frac{e^x}{e^x\sqrt{e^{2x}-1}} = \frac{1}{\sqrt{e^{2x}-1}}.$$
>
> 3)  $y = x^2(\sin^{-1} x)^3$
>
>     We’ll use the product rule with $u = x^2$ and $v = (\sin^{-1} x)^3$.
>
>     First, find the derivatives: $$\frac{du}{dx} = 2x.$$
>
>     For $v$, we need the chain rule. Let $w = \sin^{-1} x$, so $v = w^3$. $$\frac{dv}{dx} = 3w^2 \cdot \frac{dw}{dx} = 3(\sin^{-1} x)^2 \cdot \frac{1}{\sqrt{1-x^2}}.$$
>
>     Now using the product rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{du}{dx} \cdot v + u \cdot \frac{dv}{dx}\\ &= 2x \cdot (\sin^{-1} x)^3 + x^2 \cdot 3(\sin^{-1} x)^2 \cdot \frac{1}{\sqrt{1-x^2}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = 2x(\sin^{-1} x)^3 + \frac{3x^2(\sin^{-1} x)^2}{\sqrt{1-x^2}}.$$

> [!QUESTION]
> Find $\frac{dy}{dx}$ for the following functions:
>
> 1)  $y = \sin^{-1}(3x)$
>
> 2)  $y = \cos^{-1}\left(\dfrac{x+1}{4}\right)$
>
> 3)  $y = \tan^{-1}(x^3)$
>
> 4)  $y = (\tan x)^{-1}$
>
> 5)  $y = e^x \sec^{-1} x$
>
> 6)  $y = \sin^{-1}(e^{-x}) + \cos^{-1} x$

> [!SOLUTION]
> 1)  $y = \sin^{-1}(3x)$
>
>     Using the chain rule with $u = 3x$, we have $\dfrac{du}{dx} = 3$.
>
>     Applying the derivative formula for arcsine, $$\frac{dy}{dx} = \frac{1}{\sqrt{1-u^2}} \cdot \frac{du}{dx} = \frac{1}{\sqrt{1-(3x)^2}} \cdot 3.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{3}{\sqrt{1-9x^2}}.$$
>
> 2)  $y = \cos^{-1}\left(\dfrac{x+1}{4}\right)$
>
>     Let $u = \dfrac{x+1}{4}$, so $\dfrac{du}{dx} = \dfrac{1}{4}$.
>
>     Using the derivative formula for arccosine, $$\frac{dy}{dx} = -\frac{1}{\sqrt{1-u^2}} \cdot \frac{du}{dx} = -\frac{1}{\sqrt{1-\left(\frac{x+1}{4}\right)^2}} \cdot \frac{1}{4}.$$
>
>     Simplifying the expression under the square root, $$1 - \left(\frac{x+1}{4}\right)^2 = 1 - \frac{(x+1)^2}{16} = \frac{16 - (x+1)^2}{16}.$$
>
>     Therefore, $$\frac{dy}{dx} = -\frac{1}{4\sqrt{\frac{16-(x+1)^2}{16}}} = -\frac{1}{4} \cdot \frac{4}{\sqrt{16-(x+1)^2}} = -\frac{1}{\sqrt{16-(x+1)^2}}.$$
>
> 3)  $y = \tan^{-1}(x^3)$
>
>     Let $u = x^3$, so $\dfrac{du}{dx} = 3x^2$.
>
>     Using the derivative formula for arctangent, $$\frac{dy}{dx} = \frac{1}{1+u^2} \cdot \frac{du}{dx} = \frac{1}{1+(x^3)^2} \cdot 3x^2.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{3x^2}{1+x^6}.$$
>
> 4)  $y = (\tan x)^{-1}$
>
>     Note that this is not the inverse tangent function, but rather the reciprocal of tangent. We can rewrite this as $$y = \frac{1}{\tan x} = \cot x.$$
>
>     Differentiating, $$\frac{dy}{dx} = -\csc^2 x.$$
>
>     Alternatively, using the quotient rule on $y = \dfrac{1}{\tan x}$, $$\frac{dy}{dx} = \frac{0 \cdot \tan x - 1 \cdot \sec^2 x}{\tan^2 x} = -\frac{\sec^2 x}{\tan^2 x} = -\frac{1}{\cos^2 x} \cdot \frac{\cos^2 x}{\sin^2 x} = -\frac{1}{\sin^2 x} = -\csc^2 x.$$
>
> 5)  $y = e^x \sec^{-1} x$
>
>     We’ll use the product rule with $u = e^x$ and $v = \sec^{-1} x$.
>
>     The derivatives are $$\frac{du}{dx} = e^x, \qquad \frac{dv}{dx} = \frac{1}{|x|\sqrt{x^2-1}}.$$
>
>     Applying the product rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{du}{dx} \cdot v + u \cdot \frac{dv}{dx}\\ &= e^x \cdot \sec^{-1} x + e^x \cdot \frac{1}{|x|\sqrt{x^2-1}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = e^x \sec^{-1} x + \frac{e^x}{|x|\sqrt{x^2-1}}.$$
>
>     Or, factoring out $e^x$, $$\frac{dy}{dx} = e^x\left(\sec^{-1} x + \frac{1}{|x|\sqrt{x^2-1}}\right).$$
>
> 6)  $y = \sin^{-1}(e^{-x}) + \cos^{-1} x$
>
>     We differentiate each term separately.
>
>     For the first term, let $u = e^{-x}$, so $\dfrac{du}{dx} = -e^{-x}$. Then, $$\frac{d}{dx}[\sin^{-1}(e^{-x})] = \frac{1}{\sqrt{1-u^2}} \cdot \frac{du}{dx} = \frac{1}{\sqrt{1-e^{-2x}}} \cdot (-e^{-x}) = -\frac{e^{-x}}{\sqrt{1-e^{-2x}}}.$$
>
>     For the second term, $$\frac{d}{dx}[\cos^{-1} x] = -\frac{1}{\sqrt{1-x^2}}.$$
>
>     Adding both derivatives, $$\frac{dy}{dx} = -\frac{e^{-x}}{\sqrt{1-e^{-2x}}} - \frac{1}{\sqrt{1-x^2}}.$$

> [!QUESTION]
> Find $\frac{dy}{dx}$ by implicit differentiation:
>
> 1)  $x^3 + x\tan^{-1} y = e^y$
>
> 2)  $\sin^{-1}(xy) = \cos^{-1}(x - y)$

> [!SOLUTION]
> 1)  $x^3 + x\tan^{-1} y = e^y$
>
>     Differentiating both sides with respect to $x$, $$3x^2 + \frac{d}{dx}[x\tan^{-1} y] = e^y \frac{dy}{dx}.$$
>
>     For the middle term, we use the product rule: $$\frac{d}{dx}[x\tan^{-1} y] = 1 \cdot \tan^{-1} y + x \cdot \frac{1}{1+y^2} \cdot \frac{dy}{dx}.$$
>
>     Substituting back, $$3x^2 + \tan^{-1} y + \frac{x}{1+y^2} \cdot \frac{dy}{dx} = e^y \frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$ on one side, $$3x^2 + \tan^{-1} y = e^y \frac{dy}{dx} - \frac{x}{1+y^2} \cdot \frac{dy}{dx}.$$
>
>     Factoring out $\frac{dy}{dx}$, $$3x^2 + \tan^{-1} y = \frac{dy}{dx}\left(e^y - \frac{x}{1+y^2}\right).$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{3x^2 + \tan^{-1} y}{e^y - \frac{x}{1+y^2}} = \frac{3x^2 + \tan^{-1} y}{\frac{e^y(1+y^2) - x}{1+y^2}} = \frac{(3x^2 + \tan^{-1} y)(1+y^2)}{e^y(1+y^2) - x}.$$
>
> 2)  $\sin^{-1}(xy) = \cos^{-1}(x - y)$
>
>     Differentiating both sides with respect to $x$, $$\frac{d}{dx}[\sin^{-1}(xy)] = \frac{d}{dx}[\cos^{-1}(x-y)].$$
>
>     For the left side, using the chain rule with $u = xy$, $$\frac{d}{dx}[\sin^{-1}(xy)] = \frac{1}{\sqrt{1-(xy)^2}} \cdot \frac{d}{dx}[xy] = \frac{1}{\sqrt{1-x^2y^2}} \cdot \left(y + x\frac{dy}{dx}\right).$$
>
>     For the right side, using the chain rule with $v = x - y$, $$\frac{d}{dx}[\cos^{-1}(x-y)] = -\frac{1}{\sqrt{1-(x-y)^2}} \cdot \frac{d}{dx}[x-y] = -\frac{1}{\sqrt{1-(x-y)^2}} \cdot \left(1 - \frac{dy}{dx}\right).$$
>
>     Equating both sides, $$\frac{y + x\frac{dy}{dx}}{\sqrt{1-x^2y^2}} = -\frac{1 - \frac{dy}{dx}}{\sqrt{1-(x-y)^2}}.$$
>
>     Multiplying both sides by $\sqrt{1-x^2y^2} \cdot \sqrt{1-(x-y)^2}$, $$\left(y + x\frac{dy}{dx}\right)\sqrt{1-(x-y)^2} = -\left(1 - \frac{dy}{dx}\right)\sqrt{1-x^2y^2}.$$
>
>     Expanding, $$y\sqrt{1-(x-y)^2} + x\frac{dy}{dx}\sqrt{1-(x-y)^2} = -\sqrt{1-x^2y^2} + \frac{dy}{dx}\sqrt{1-x^2y^2}.$$
>
>     Collecting terms with $\frac{dy}{dx}$, $$x\sqrt{1-(x-y)^2} \cdot \frac{dy}{dx} - \sqrt{1-x^2y^2} \cdot \frac{dy}{dx} = -\sqrt{1-x^2y^2} - y\sqrt{1-(x-y)^2}.$$
>
>     Factoring, $$\frac{dy}{dx}\left(x\sqrt{1-(x-y)^2} - \sqrt{1-x^2y^2}\right) = -\sqrt{1-x^2y^2} - y\sqrt{1-(x-y)^2}.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{-\sqrt{1-x^2y^2} - y\sqrt{1-(x-y)^2}}{x\sqrt{1-(x-y)^2} - \sqrt{1-x^2y^2}}.$$

