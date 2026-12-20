---
id: mathematics.calculus.differentiation-techniques
title: "Differentiation: Techniques and Trigonometric Functions"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "The product, quotient and chain rules, and derivatives of trigonometric functions, with worked examples."
order: 14
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.differentiation
  - mathematics.calculus.differentiation-exponential-and-implicit
  - mathematics.calculus.differentiation-logarithmic-and-inverse-trig
  - mathematics.calculus.differentiation-hyperbolic-and-higher-order
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Techniques of Differentiation

### Core Insights

In the previous section, we established the basic properties of differentiation and derived the Power Rule from first principles. These tools allow us to differentiate polynomials and simple algebraic expressions. However, many functions encountered in practice are built from combinations of simpler functions through composition, multiplication, or division. To differentiate such functions efficiently, we require more sophisticated techniques other than relying on power rule with will rely on us expanding the expressions to a single-termed equivalence which might not be universally possible.

This section introduces three fundamental differentiation rules: the Product Rule, the Quotient Rule, and the Chain Rule. Each rule addresses a specific type of function composition and is derived directly from the definition of the derivative using first principles.

#### The Product Rule

Consider two differentiable functions $u(x)$ and $v(x)$, and suppose we wish to differentiate their product $f(x) = u(x) \cdot v(x)$.

A natural but incorrect approach would be to differentiate each factor separately and multiply the results: $$\frac{d}{dx}[u(x) \cdot v(x)] \stackrel{?}{=} u'(x) \cdot v'(x).$$

This approach fails because differentiation measures how a function changes, and when two quantities are multiplied, the rate of change of their product depends on both factors simultaneously. To see why, consider a simple counterexample.

Let $u(x) = x$ and $v(x) = x$. Then $f(x) = x \cdot x = x^2$, and by the Power Rule, $f'(x) = 2x$.

However, if the proposed rule were correct, we would have $$f'(x) \stackrel{?}{=} u'(x) \cdot v'(x) = 1 \cdot 1 = 1,$$ which contradicts the known result. This discrepancy shows that the derivative of a product is not simply the product of the derivatives.

Let $f(x) = u(x) \cdot v(x)$, where $u$ and $v$ are differentiable functions. Using the definition of the derivative from first principles, $$\frac{d}{dx}[u(x)v(x)] = \lim_{h \to 0} \frac{u(x+h) \cdot v(x+h) - u(x) \cdot v(x)}{h}.$$

Now, adding and subtracting $u(x+h) \cdot v(x)$ in the numerator yields $$\begin{aligned}
    \frac{d}{dx}[u(x)v(x)] &= \lim_{h \to 0} \frac{u(x+h)v(x+h) - u(x+h)v(x) + u(x+h)v(x) - u(x)v(x)}{h} \\
    &= \lim_{h \to 0} \frac{u(x+h)[v(x+h) - v(x)] + v(x)[u(x+h) - u(x)]}{h} \\
    &= \lim_{h \to 0} \left[ u(x+h) \cdot \frac{v(x+h) - v(x)}{h} + v(x) \cdot \frac{u(x+h) - u(x)}{h} \right] \\
    &= \lim_{h \to 0} u(x+h) \cdot \lim_{h \to 0} \frac{v(x+h) - v(x)}{h} + \lim_{h \to 0} v(x) \cdot \lim_{h \to 0} \frac{u(x+h) - u(x)}{h} \\
    &= \lim_{h \to 0} u(x+h) \cdot \frac{d}{dx}[v(x)] + \lim_{h \to 0} v(x) \cdot \frac{d}{dx}[u(x)].
\end{aligned}$$

But $v(x)$ does not contain $h$ and thus is a constant as $h \to 0$. Therefore, $$\lim_{h \to 0} v(x) = v(x).$$

Similarly, since $u$ is differentiable at $x$, it is continuous at $x$, which means $$\lim_{h \to 0} u(x+h) = u(x).$$

Substituting these results, we obtain $$\frac{d}{dx}[u(x)v(x)] = u(x) \cdot v'(x) + v(x) \cdot u'(x).$$

> [!THEOREM] The Product Rule
> If $u(x)$ and $v(x)$ are differentiable functions, then $$\frac{d}{dx}[u(x) \cdot v(x)] = u(x) \cdot v'(x) + v(x) \cdot u'(x).$$ Equivalently, if $y = u \cdot v$, then $$\frac{dy}{dx} = u\frac{dv}{dx} + v\frac{du}{dx}.$$ In shorthand notation, this is often written as $$(uv)' = uv' + vu'.$$

> [!NOTE] Interpretation
> The Product Rule states that the derivative of a product is the first function times the derivative of the second, plus the second function times the derivative of the first. This reflects the fact that both factors contribute to the overall rate of change of the product.

The Product Rule should be applied whenever a function is expressed as the product of two or more differentiable functions that cannot be simplified easily beforehand. For example, $f(x) = x^2 \cdot \sin(x)$ requires the Product Rule, while $f(x) = (x+1)(x^2-3x)$ can be expanded first, then differentiated term by term. While it is sometimes possible to expand a product before differentiating, the Product Rule becomes essential when dealing with functions that cannot be simplified, such as products involving exponential, logarithmic, or trigonometric functions.

#### The Quotient Rule

Just as we need a rule for differentiating products, we also need a rule for differentiating quotients. Consider a function of the form $$f(x) = \frac{u(x)}{v(x)},$$ where $u(x)$ and $v(x)$ are differentiable and $v(x) \neq 0$. Let $f(x) = \frac{u(x)}{v(x)}$, where $u$ and $v$ are differentiable and $v(x) \neq 0$. Using the definition of the derivative from first principles, $$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} = \lim_{h \to 0} \frac{\frac{u(x+h)}{v(x+h)} - \frac{u(x)}{v(x)}}{h}.$$ To simplify this expression, we combine the fractions in the numerator over a common denominator: $$f'(x) = \lim_{h \to 0} \frac{1}{h} \cdot \frac{u(x+h) \cdot v(x) - u(x) \cdot v(x+h)}{v(x+h) \cdot v(x)}.$$ Rearranging, $$f'(x) = \lim_{h \to 0} \frac{u(x+h) \cdot v(x) - u(x) \cdot v(x+h)}{h \cdot v(x+h) \cdot v(x)}.$$ Now, adding and subtracting $u(x) \cdot v(x)$ in the numerator yields $$f'(x) = \lim_{h \to 0} \frac{u(x+h) \cdot v(x) - u(x) \cdot v(x) + u(x) \cdot v(x) - u(x) \cdot v(x+h)}{h \cdot v(x+h) \cdot v(x)}.$$ Factoring, $$f'(x) = \lim_{h \to 0} \frac{v(x)[u(x+h) - u(x)] - u(x)[v(x+h) - v(x)]}{h \cdot v(x+h) \cdot v(x)}.$$ Separating the terms, $$f'(x) = \lim_{h \to 0} \frac{v(x) \cdot \frac{u(x+h) - u(x)}{h} - u(x) \cdot \frac{v(x+h) - v(x)}{h}}{v(x+h) \cdot v(x)}.$$ Taking the limit as $h \to 0$, and noting that $v(x+h) \to v(x)$ by continuity, $$f'(x) = \frac{v(x) \cdot u'(x) - u(x) \cdot v'(x)}{[v(x)]^2}.$$

> [!THEOREM] The Quotient Rule
> If $u(x)$ and $v(x)$ are differentiable functions and $v(x) \neq 0$, then $$\frac{d}{dx}\left[\frac{u(x)}{v(x)}\right] = \frac{v(x) \cdot u'(x) - u(x) \cdot v'(x)}{[v(x)]^2}.$$ Equivalently, if $y = \frac{u}{v}$, then $$\frac{dy}{dx} = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}.$$ In shorthand notation, this is often written as $$\left(\frac{u}{v}\right)' = \frac{vu' - uv'}{v^2}.$$

> [!THEOREM] Corollary: Derivative of a Reciprocal
> As a special case of the Quotient Rule, if $f(x) = \frac{1}{v(x)}$ where $v(x)$ is differentiable and $v(x) \neq 0$, then $$\frac{d}{dx}\left[\frac{1}{v(x)}\right] = \frac{-v'(x)}{[v(x)]^2}.$$ Equivalently, $$\left(\frac{1}{v}\right)' = -\frac{v'}{v^2}.$$

> [!PROOF]
> Setting $u(x) = 1$ in the Quotient Rule, we have $u'(x) = 0$. Therefore, $$\begin{aligned} \frac{d}{dx}\left[\frac{1}{v(x)}\right] &= \frac{v(x) \cdot 0 - 1 \cdot v'(x)}{[v(x)]^2}\\ &= \frac{-v'(x)}{[v(x)]^2}. \end{aligned}$$

#### The Chain Rule

Many functions are built by composing one function with another. For instance, if $u = g(x)$ and $y = f(u)$, then $y$ is a function of $x$ through the intermediate variable $u$. We write this composition as $$y = f(g(x)) = (f \circ g)(x).$$

For example, consider $y = (x^2 + 1)^3$. Here, we can identify an “outer function” $f(u) = u^3$ and an “inner function” $g(x) = x^2 + 1$, so that $y = f(g(x))$.

The Chain Rule provides a method for differentiating such composite functions by relating the rate of change of $y$ with respect to $x$ to the rates of change of the individual components.

Before stating the formal rule, consider the intuitive idea behind it. Suppose $y$ depends on $u$, and $u$ depends on $x$. If $x$ changes by a small amount $\delta x$, this causes $u$ to change by approximately $\delta u$, which in turn causes $y$ to change by approximately $\delta y$.

The rates of change are approximately $$\frac{\delta y}{\delta u} \approx \frac{dy}{du} \quad \text{and} \quad \frac{\delta u}{\delta x} \approx \frac{du}{dx}.$$

Multiplying these rates, $$\frac{\delta y}{\delta x} = \frac{\delta y}{\delta u} \cdot \frac{\delta u}{\delta x} \approx \frac{dy}{du} \cdot \frac{du}{dx}.$$

This suggests that the overall rate of change of $y$ with respect to $x$ is the product of the intermediate rates of change. While this argument is intuitive, a rigorous derivation requires careful use of limits.

Let $y = f(u)$ where $u = g(x)$, so that $y = f(g(x))$. We wish to find $\frac{dy}{dx}$.

Using the definition of the derivative from first principles, $$\frac{dy}{dx} = \lim_{h \to 0} \frac{f(g(x+h)) - f(g(x))}{h}.$$

Let $u = g(x)$ and $u + \delta u = g(x+h)$, where $\delta u = g(x+h) - g(x)$. Then $$\frac{dy}{dx} = \lim_{h \to 0} \frac{f(u + \delta u) - f(u)}{h}.$$

We can rewrite this as $$\frac{dy}{dx} = \lim_{h \to 0} \frac{f(u + \delta u) - f(u)}{\delta u} \cdot \frac{\delta u}{h},$$ provided $\delta u \neq 0$ for $h$ sufficiently small.

As $h \to 0$, since $g$ is differentiable (and hence continuous), $\delta u = g(x+h) - g(x) \to 0$. Thus, $$\lim_{h \to 0} \frac{f(u + \delta u) - f(u)}{\delta u} = \frac{df}{du} = f'(u),$$ and $$\lim_{h \to 0} \frac{\delta u}{h} = \lim_{h \to 0} \frac{g(x+h) - g(x)}{h} = g'(x) = \frac{du}{dx}.$$

Therefore, $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = f'(u) \cdot g'(x) = f'(g(x)) \cdot g'(x).$$

> [!THEOREM] The Chain Rule
> If $y = f(u)$ and $u = g(x)$, where both $f$ and $g$ are differentiable, then $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}.$$ Equivalently, if $y = f(g(x))$, then $$\frac{dy}{dx} = f'(g(x)) \cdot g'(x).$$ In composite function notation, if $h(x) = f(g(x))$, then $$h'(x) = f'(g(x)) \cdot g'(x).$$

The Chain Rule states that to differentiate a composite function, we differentiate the outer function (evaluated at the inner function) and multiply by the derivative of the inner function. This “chain” of derivatives reflects the layered structure of the composition. When applying the Chain Rule, students often forget to multiply by the derivative of the inner function, confuse the order of operations in nested compositions, or fail to recognize when a function is composite. To apply the Chain Rule successfully, identify the outer and inner functions clearly, differentiate the outer function with respect to the inner function, multiply by the derivative of the inner function with respect to $x$, and simplify the result. The Chain Rule is arguably the most important differentiation technique, as it underlies almost all advanced differentiation methods and appears frequently in applications across mathematics, science, and engineering.

### Worked Examples

> [!QUESTION]
> Find $\frac{dy}{dx}$ for the following functions:
>
> 1)  $(3x^2 - 4)\sqrt{x}$
>
> 2)  $\frac{x - 1}{3 - x}$
>
> 3)  $\frac{3}{2x^3 - 6}$
>
> 4)  $(2x^4 + 3x - 2)(5 - x^2)$
>
> 5)  $(x^3+1)(2x^2+8x-5)$

> [!SOLUTION]
> 1)  $(3x^2 - 4)\sqrt{x}$
>
>     First, rewrite using index notation on the square root, this will give $y = (3x^2 - 4)x^{\tfrac{1}{2}}$.
>
>     Using the Product Rule with $u = 3x^2 - 4$ and $v = x^{\tfrac{1}{2}}$, we have $$u'=\frac{du}{dx} = 6x, \qquad v' = \frac{dv}{dx} = \tfrac{1}{2}x^{-\tfrac{1}{2}}.$$
>
>     Applying the Product Rule, we will substitute the above derivatives directly into the formula on the The Product Rule theorem $$\begin{aligned} \frac{dy}{dx} &=\frac{du}{dx}\cdot v + u\cdot \frac{dv}{dx}\\ &=6x \cdot x^{\tfrac{1}{2}} + (3x^2 - 4) \cdot \tfrac{1}{2}x^{-\tfrac{1}{2}}. \end{aligned}$$
>
>     After simplifying this we get, $$\frac{dy}{dx} = 6x^{\tfrac{3}{2}} + \tfrac{3x^2 - 4}{2x^{\tfrac{1}{2}}}.$$
>
>     Next, we need to combine the terms over a common denominator, $$\frac{dy}{dx} = \frac{12x^2 + 3x^2 - 4}{2\sqrt{x}} = \frac{15x^2 - 4}{2\sqrt{x}}.$$
>
>     Equivalently, $$\frac{dy}{dx} = \tfrac{15}{2}x^{\tfrac{3}{2}} - 2x^{-\tfrac{1}{2}}.$$
>
> 2)  $\frac{x - 1}{3 - x}$
>
>     Using the Quotient Rule with $u = x - 1$ and $v = 3 - x$, we have $$u' = 1, \qquad v' = -1.$$
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{(3 - x)(1) - (x - 1)(-1)}{(3 - x)^2}.$$
>
>     Simplifying the numerator, $$\frac{dy}{dx} = \frac{3 - x + x - 1}{(3 - x)^2} = \frac{2}{(3 - x)^2}.$$
>
> 3)  $\frac{3}{2x^3 - 6}$
>
>     Using the Quotient Rule with $u = 3$ and $v = 2x^3 - 6$, we have $$u' = 0, \qquad v' = 6x^2.$$
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{(2x^3 - 6)(0) - 3(6x^2)}{(2x^3 - 6)^2}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{-18x^2}{(2x^3 - 6)^2}.$$ Here, you might notice that this answer aligns perfectly with the reciprocal differentiation presented on **Collorary**
>
> 4)  $(2x^4 + 3x - 2)(5 - x^2)$
>
>     Using the Product Rule with $u = 2x^4 + 3x - 2$ and $v = 5 - x^2$, we have $$u' = 8x^3 + 3, \qquad v' = -2x.$$
>
>     Applying the Product Rule, $$\frac{dy}{dx} = (8x^3 + 3)(5 - x^2) + (2x^4 + 3x - 2)(-2x).$$
>
>     We will proceed by expanding the the terms. starting with first term $$(8x^3 + 3)(5 - x^2) = 40x^3 - 8x^5 + 15 - 3x^2.$$
>
>     Expanding the second term, $$(2x^4 + 3x - 2)(-2x) = -4x^5 - 6x^2 + 4x.$$
>
>     Combining like terms, $$\frac{dy}{dx} = -12x^5 + 40x^3 - 9x^2 + 4x + 15.$$
>
> 5)  $(x^3+1)(2x^2+8x-5)$
>
>     Using the Product Rule with $u = x^3 + 1$ and $v = 2x^2 + 8x - 5$, we have $$u' = 3x^2, \qquad v' = 4x + 8.$$
>
>     Applying the Product Rule, $$\frac{dy}{dx} = 3x^2(2x^2 + 8x - 5) + (x^3 + 1)(4x + 8).$$
>
>     Expanding the first term, $$3x^2(2x^2 + 8x - 5) = 6x^4 + 24x^3 - 15x^2.$$
>
>     Expanding the second term, $$(x^3 + 1)(4x + 8) = 4x^4 + 8x^3 + 4x + 8.$$
>
>     Combining like terms, $$\frac{dy}{dx} = 10x^4 + 32x^3 - 15x^2 + 4x + 8.$$

> [!QUESTION]
> Find the derivative of the following functions:
>
> 1)  $f(t) = (4t^2 - 1)(t^3 - 8t^2 + 12)$
>
> 2)  $y = \left(1 + \sqrt{x^3}\right)\left(x^{-3} - 2\sqrt{x}\right)$
>
> 3)  $h(z) = (1 + 2z + 3z^2)(5z + 8z^2 - z^3)$
>
> 4)  $g(x) = \dfrac{6x^2}{2 - x}$
>
> 5)  $R(w) = \dfrac{3w + w^4}{2w^2 + 1}$
>
> 6)  $f(x) = \dfrac{\sqrt{x} + 2x}{7x - 4x^2}$

> [!SOLUTION]
> 1.  $f(t) = (4t^2 - 1)(t^3 - 8t^2 + 12)$
>
>     We’ll use the Product Rule with $u = 4t^2 - 1$ and $v = t^3 - 8t^2 + 12$.
>
>     Differentiating each part gives $$u' = 8t, \qquad v' = 3t^2 - 16t.$$
>
>     Now applying the Product Rule, $$\begin{aligned} f'(t) &= u'v + uv'\\ &= 8t(t^3 - 8t^2 + 12) + (4t^2 - 1)(3t^2 - 16t). \end{aligned}$$
>
>     Let’s expand each term separately. For the first term, $$8t(t^3 - 8t^2 + 12) = 8t^4 - 64t^3 + 96t.$$
>
>     For the second term, $$(4t^2 - 1)(3t^2 - 16t) = 12t^4 - 64t^3 - 3t^2 + 16t.$$
>
>     Combining everything together, $$f'(t) = 20t^4 - 128t^3 - 3t^2 + 112t.$$
>
> 2.  $y = \left(1 + \sqrt{x^3}\right)\left(x^{-3} - 2\sqrt{x}\right)$
>
>     First, we’ll rewrite this using index notation to make differentiation easier: $$y = \left(1 + x^{\tfrac{3}{2}}\right)\left(x^{-3} - 2x^{\tfrac{1}{2}}\right).$$
>
>     Taking $u = 1 + x^{\tfrac{3}{2}}$ and $v = x^{-3} - 2x^{\tfrac{1}{2}}$, we find $$u' = \tfrac{3}{2}x^{\tfrac{1}{2}}, \qquad v' = -3x^{-4} - x^{-\tfrac{1}{2}}.$$
>
>     Using the Product Rule, $$\begin{aligned} \frac{dy}{dx} &= \tfrac{3}{2}x^{\tfrac{1}{2}}\left(x^{-3} - 2x^{\tfrac{1}{2}}\right) + \left(1 + x^{\tfrac{3}{2}}\right)\left(-3x^{-4} - x^{-\tfrac{1}{2}}\right). \end{aligned}$$
>
>     Expanding the first term, $$\tfrac{3}{2}x^{\tfrac{1}{2}}\left(x^{-3} - 2x^{\tfrac{1}{2}}\right) = \tfrac{3}{2}x^{-\tfrac{5}{2}} - 3x.$$
>
>     For the second term, $$\left(1 + x^{\tfrac{3}{2}}\right)\left(-3x^{-4} - x^{-\tfrac{1}{2}}\right) = -3x^{-4} - x^{-\tfrac{1}{2}} - 3x^{-\tfrac{5}{2}} - x.$$
>
>     Putting it all together and combining like terms, $$\frac{dy}{dx} = -3x^{-4} - \tfrac{3}{2}x^{-\tfrac{5}{2}} - x^{-\tfrac{1}{2}} - 4x.$$
>
> 3.  $h(z) = (1 + 2z + 3z^2)(5z + 8z^2 - z^3)$
>
>     Using the Product Rule with $u = 1 + 2z + 3z^2$ and $v = 5z + 8z^2 - z^3$, we get $$u' = 2 + 6z, \qquad v' = 5 + 16z - 3z^2.$$
>
>     Applying the Product Rule, $$\begin{aligned} h'(z) &= (2 + 6z)(5z + 8z^2 - z^3) + (1 + 2z + 3z^2)(5 + 16z - 3z^2). \end{aligned}$$
>
>     We’ll expand both products. Starting with the first, $$(2 + 6z)(5z + 8z^2 - z^3) = 10z + 16z^2 - 2z^3 + 30z^2 + 48z^3 - 6z^4 = 10z + 46z^2 + 46z^3 - 6z^4.$$
>
>     Now the second term, $$\begin{aligned} (1 + 2z + 3z^2)(5 + 16z - 3z^2) &= 5 + 16z - 3z^2 + 10z + 32z^2 - 6z^3\\ &\quad + 15z^2 + 48z^3 - 9z^4\\ &= 5 + 26z + 44z^2 + 42z^3 - 9z^4. \end{aligned}$$
>
>     Adding both results, $$h'(z) = 5 + 36z + 90z^2 + 88z^3 - 15z^4.$$
>
> 4.  $g(x) = \dfrac{6x^2}{2 - x}$
>
>     We’ll apply the Quotient Rule with $u = 6x^2$ and $v = 2 - x$.
>
>     The derivatives are $$u' = 12x, \qquad v' = -1.$$
>
>     Using the Quotient Rule, $$\begin{aligned} g'(x) &= \frac{v \cdot u' - u \cdot v'}{v^2}\\ &= \frac{(2 - x)(12x) - 6x^2(-1)}{(2 - x)^2}. \end{aligned}$$
>
>     Simplifying the numerator, $$(2 - x)(12x) + 6x^2 = 24x - 12x^2 + 6x^2 = 24x - 6x^2.$$
>
>     Therefore, $$g'(x) = \frac{24x - 6x^2}{(2 - x)^2} = \frac{6x(4 - x)}{(2 - x)^2}.$$
>
> 5.  $R(w) = \dfrac{3w + w^4}{2w^2 + 1}$
>
>     For this quotient, let $u = 3w + w^4$ and $v = 2w^2 + 1$.
>
>     Differentiating both parts, $$u' = 3 + 4w^3, \qquad v' = 4w.$$
>
>     Applying the Quotient Rule gives $$\begin{aligned} R'(w) &= \frac{(2w^2 + 1)(3 + 4w^3) - (3w + w^4)(4w)}{(2w^2 + 1)^2}. \end{aligned}$$
>
>     Let’s work on the numerator. First, $$(2w^2 + 1)(3 + 4w^3) = 6w^2 + 8w^5 + 3 + 4w^3.$$
>
>     Then, $$(3w + w^4)(4w) = 12w^2 + 4w^5.$$
>
>     Subtracting the second from the first, $$6w^2 + 8w^5 + 3 + 4w^3 - 12w^2 - 4w^5 = 4w^5 + 4w^3 - 6w^2 + 3.$$
>
>     Hence, $$R'(w) = \frac{4w^5 + 4w^3 - 6w^2 + 3}{(2w^2 + 1)^2}.$$
>
> 6.  $f(x) = \dfrac{\sqrt{x} + 2x}{7x - 4x^2}$
>
>     We start by rewriting the square root in index form: $$f(x) = \frac{x^{\tfrac{1}{2}} + 2x}{7x - 4x^2}.$$
>
>     Let $u = x^{\tfrac{1}{2}} + 2x$ and $v = 7x - 4x^2$, so that $$u' = \tfrac{1}{2}x^{-\tfrac{1}{2}} + 2, \qquad v' = 7 - 8x.$$
>
>     Using the Quotient Rule, $$\begin{aligned} f'(x) &= \frac{(7x - 4x^2)\left(\tfrac{1}{2}x^{-\tfrac{1}{2}} + 2\right) - (x^{\tfrac{1}{2}} + 2x)(7 - 8x)}{(7x - 4x^2)^2}. \end{aligned}$$
>
>     This looks a bit messy, so let’s expand carefully. For the first part, $$(7x - 4x^2)\left(\tfrac{1}{2}x^{-\tfrac{1}{2}} + 2\right) = \tfrac{7}{2}x^{\tfrac{1}{2}} - 2x^{\tfrac{3}{2}} + 14x - 8x^2.$$
>
>     For the second part, $$(x^{\tfrac{1}{2}} + 2x)(7 - 8x) = 7x^{\tfrac{1}{2}} - 8x^{\tfrac{3}{2}} + 14x - 16x^2.$$
>
>     Now we subtract, $$\tfrac{7}{2}x^{\tfrac{1}{2}} - 2x^{\tfrac{3}{2}} + 14x - 8x^2 - 7x^{\tfrac{1}{2}} + 8x^{\tfrac{3}{2}} - 14x + 16x^2.$$
>
>     Combining like terms, $$-\tfrac{7}{2}x^{\tfrac{1}{2}} + 6x^{\tfrac{3}{2}} + 8x^2.$$
>
>     Therefore, $$f'(x) = \frac{-\tfrac{7}{2}x^{\tfrac{1}{2}} + 6x^{\tfrac{3}{2}} + 8x^2}{(7x - 4x^2)^2}.$$
>
>     We could also factor the numerator if needed, but this form works well.

> [!QUESTION]
> Find $y'(x)$ for the following functions:
>
> 1)  $y = (3x^2 - x)^{40}$
>
> 2)  $y = \left(\dfrac{1}{4x^3 - 2}\right)^4$
>
> 3)  $y = \dfrac{1 - x}{\sqrt{x^2 - 1}}$
>
> 4)  $y = \left[\dfrac{x^2 + 1}{2x - 1}\right]^7$

> [!SOLUTION]
> 1)  $y = (3x^2 - x)^{40}$
>
>     This is a composite function where we can identify the outer function as $u^{40}$ and the inner function as $u = 3x^2 - x$.
>
>     Using the Chain Rule, $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}.$$
>
>     We have $$\frac{dy}{du} = 40u^{39}, \qquad \frac{du}{dx} = 6x - 1.$$
>
>     Applying the Chain Rule, $$\frac{dy}{dx} = 40(3x^2 - x)^{39}(6x - 1).$$
>
>     We can simplify this slightly by factoring, $$\frac{dy}{dx} = 40(6x - 1)(3x^2 - x)^{39}.$$
>
> 2)  $y = \left(\dfrac{1}{4x^3 - 2}\right)^4$
>
>     First, let’s rewrite this using negative exponents: $$y = (4x^3 - 2)^{-4}.$$
>
>     Now we can see this as a composition with $u = 4x^3 - 2$ and the outer function being $u^{-4}$.
>
>     Differentiating the outer function, $$\frac{dy}{du} = -4u^{-5}.$$
>
>     The derivative of the inner function is $$\frac{du}{dx} = 12x^2.$$
>
>     Using the Chain Rule, $$\frac{dy}{dx} = -4(4x^3 - 2)^{-5} \cdot 12x^2.$$
>
>     Simplifying, $$\frac{dy}{dx} = -48x^2(4x^3 - 2)^{-5}.$$
>
>     Or equivalently, $$\frac{dy}{dx} = -\frac{48x^2}{(4x^3 - 2)^5}.$$
>
> 3)  $y = \dfrac{1 - x}{\sqrt{x^2 - 1}}$
>
>     We’ll need to use the Quotient Rule combined with the Chain Rule here. Let $u = 1 - x$ and $v = \sqrt{x^2 - 1}$.
>
>     Rewriting the denominator in index form gives $v = (x^2 - 1)^{\tfrac{1}{2}}$.
>
>     Now we find the derivatives: $$u' = -1.$$
>
>     For $v'$, we’ll use the Chain Rule. Taking the outer function as $w^{\tfrac{1}{2}}$ where $w = x^2 - 1$, $$v' = \tfrac{1}{2}(x^2 - 1)^{-\tfrac{1}{2}} \cdot 2x = \frac{x}{\sqrt{x^2 - 1}}.$$
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting what we found, $$\frac{dy}{dx} = \frac{\sqrt{x^2 - 1}(-1) - (1 - x) \cdot \frac{x}{\sqrt{x^2 - 1}}}{x^2 - 1}.$$
>
>     To simplify the numerator, let’s multiply everything by $\sqrt{x^2 - 1}$: $$\frac{dy}{dx} = \frac{-(x^2 - 1) - (1 - x)x}{(x^2 - 1)^{\tfrac{3}{2}}}.$$
>
>     Expanding the numerator, $$-(x^2 - 1) - (1 - x)x = -x^2 + 1 - x + x^2 = 1 - x.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1 - x}{(x^2 - 1)^{\tfrac{3}{2}}}.$$
>
>     Or equivalently, $$\frac{dy}{dx} = \frac{1 - x}{(x^2 - 1)\sqrt{x^2 - 1}}.$$
>
> 4)  $y = \left[\dfrac{x^2 + 1}{2x - 1}\right]^7$
>
>     This requires both the Chain Rule and the Quotient Rule. Let’s set the inner function as $$u = \frac{x^2 + 1}{2x - 1},$$ so that $y = u^7$.
>
>     First, we differentiate the outer function: $$\frac{dy}{du} = 7u^6.$$
>
>     Now we need to find $\frac{du}{dx}$ using the Quotient Rule. With numerator $x^2 + 1$ and denominator $2x - 1$, $$\frac{du}{dx} = \frac{(2x - 1)(2x) - (x^2 + 1)(2)}{(2x - 1)^2}.$$
>
>     Simplifying the numerator, $$(2x - 1)(2x) - (x^2 + 1)(2) = 4x^2 - 2x - 2x^2 - 2 = 2x^2 - 2x - 2.$$
>
>     We can factor this as $$2x^2 - 2x - 2 = 2(x^2 - x - 1).$$
>
>     So, $$\frac{du}{dx} = \frac{2(x^2 - x - 1)}{(2x - 1)^2}.$$
>
>     Now using the Chain Rule $\frac{dy}{dx}=\frac{dy}{du}\times\frac{du}{dx}$, $$\frac{dy}{dx} = 7u^6 \cdot \frac{du}{dx} = 7\left(\frac{x^2 + 1}{2x - 1}\right)^6 \cdot \frac{2(x^2 - x - 1)}{(2x - 1)^2}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{14(x^2 + 1)^6(x^2 - x - 1)}{(2x - 1)^8}.$$

> [!QUESTION]
> Find $\frac{dy}{dx}$ for the following functions:
>
> 1)  $(x - 3)^2$
>
> 2)  $(4x - 5)^{10}$
>
> 3)  $(3 - x - 2x^2)^3$
>
> 4)  $\dfrac{4}{x^2 + 2x}$
>
> 5)  $(1 - 3x - 2x^3)^5$

> [!SOLUTION]
> 1)  $(x - 3)^2$
>
>     This is a composite function with outer function $u^2$ and inner function $u = x - 3$.
>
>     Using the Chain Rule, $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}.$$
>
>     We have $$\frac{dy}{du} = 2u, \qquad \frac{du}{dx} = 1.$$
>
>     Applying the Chain Rule, $$\frac{dy}{dx} = 2(x - 3)(1) = 2(x - 3).$$
>
>     Simplifying, $$\frac{dy}{dx} = 2x - 6.$$
>
> 2)  $(4x - 5)^{10}$
>
>     Here we identify the outer function as $u^{10}$ and the inner function as $u = 4x - 5$.
>
>     Differentiating the outer function, $$\frac{dy}{du} = 10u^9.$$
>
>     The derivative of the inner function is $$\frac{du}{dx} = 4.$$
>
>     Using the Chain Rule, $$\frac{dy}{dx} = 10(4x - 5)^9 \cdot 4.$$
>
>     Simplifying, $$\frac{dy}{dx} = 40(4x - 5)^9.$$
>
> 3)  $(3 - x - 2x^2)^3$
>
>     This is a composition where the outer function is $u^3$ and the inner function is $u = 3 - x - 2x^2$.
>
>     We find $$\frac{dy}{du} = 3u^2, \qquad \frac{du}{dx} = -1 - 4x.$$
>
>     Applying the Chain Rule, $$\frac{dy}{dx} = 3(3 - x - 2x^2)^2(-1 - 4x).$$
>
>     We can factor out the negative sign, $$\frac{dy}{dx} = -3(1 + 4x)(3 - x - 2x^2)^2.$$
>
>     Alternatively, this can be written as $$\frac{dy}{dx} = -3(3 - x - 2x^2)^2(4x + 1).$$
>
> 4)  $\dfrac{4}{x^2 + 2x}$
>
>     First, let’s rewrite this using negative exponents: $$y = 4(x^2 + 2x)^{-1}.$$
>
>     Now we can see this as a composition with $u = x^2 + 2x$ and the outer function being $4u^{-1}$.
>
>     Differentiating the outer function, $$\frac{dy}{du} = -4u^{-2}.$$
>
>     The derivative of the inner function is $$\frac{du}{dx} = 2x + 2.$$
>
>     Using the Chain Rule, $$\frac{dy}{dx} = -4(x^2 + 2x)^{-2}(2x + 2).$$
>
>     Simplifying, $$\frac{dy}{dx} = -4(2x + 2)(x^2 + 2x)^{-2}.$$
>
>     We can factor the term $(2x + 2)$ as $2(x + 1)$, $$\frac{dy}{dx} = -8(x + 1)(x^2 + 2x)^{-2}.$$
>
>     Or equivalently, $$\frac{dy}{dx} = -\frac{8(x + 1)}{(x^2 + 2x)^2}.$$
>
> 5)  $(1 - 3x - 2x^3)^5$
>
>     This is a composite function with outer function $u^5$ and inner function $u = 1 - 3x - 2x^3$.
>
>     We have $$\frac{dy}{du} = 5u^4, \qquad \frac{du}{dx} = -3 - 6x^2.$$
>
>     Applying the Chain Rule, $$\frac{dy}{dx} = 5(1 - 3x - 2x^3)^4(-3 - 6x^2).$$
>
>     Factoring out the common factor, $$\frac{dy}{dx} = -5(3 + 6x^2)(1 - 3x - 2x^3)^4.$$
>
>     We can further factor as $$\frac{dy}{dx} = -15(1 + 2x^2)(1 - 3x - 2x^3)^4.$$

## Derivatives of Trigonometric Functions

### Core Insights

So far, we have looked at various aspects of introductory differentiation. In this section, we will look at the derivatives of trig functions. It should be noted, however, that all the techniques discussed so far must be understood fully for better understanding of the concepts to be discussed in this section.

From the discussion we had in [Trigonometry](trigonometry.md), we saw that we had three basic trigonometric functions (sine, cosine and tangent) and three reciprocals (secant, cosecant and cotangent). However, only sine and cosine are independent and cannot be expressed as the other functions. Thus, once we know the derivatives of sine and cosine, we can express the derivatives of all the other functions.

#### Derivative of Sine

Given $f(x)=\sin x$, we can define its derivative as $\displaystyle \frac{d}{dx}[f(x)]=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}$. This can be simplified as follows $$f'(x)=\lim_{h\to0}\frac{\sin(x+h)-\sin x}{h}.$$

From here, we will apply the addition formula (the result in [Compound Angle Formulae](trigonometry-compound-angle-formulae.md#compound-angle-formulae)) on $\sin(x+h)$ which will yield $$\sin(x+h)=\sin x \cos h + \cos x \sin h.$$

Then, we will substitute this accordingly to get $$f'(x)=\lim_{h\to0}\frac{\sin x \cos h + \cos x \sin h-\sin x}{h}.$$

Factoring out common terms, $$f'(x)=\lim_{h\to0}\frac{\sin x(\cos h - 1) + \cos x \sin h}{h}.$$

We can separate this into two limits, $$f'(x)=\lim_{h\to0}\frac{\sin x(\cos h - 1)}{h} + \lim_{h\to0}\frac{\cos x \sin h}{h}.$$

Since $\sin x$ and $\cos x$ do not depend on $h$, we can factor them out of the limits, $$f'(x)=\sin x \lim_{h\to0}\frac{\cos h - 1}{h} + \cos x \lim_{h\to0}\frac{\sin h}{h}.$$

From the special trigonometric limits established in [Limits Involving Trigonometric Functions](limits-and-continuity.md#limits-involving-trigonometric-functions), we know that $$\lim_{h\to0}\frac{\sin h}{h} = 1 \quad \text{and} \quad \lim_{h\to0}\frac{\cos h - 1}{h} = 0.$$

Substituting these values, $$f'(x) = \sin x \cdot 0 + \cos x \cdot 1 = \cos x.$$

Therefore, we have shown that $$\frac{d}{dx}[\sin x] = \cos x.$$

#### Derivative of Cosine

Now let’s find the derivative of $f(x) = \cos x$ using a similar approach.

From first principles, $$f'(x)=\lim_{h\to0}\frac{\cos(x+h)-\cos x}{h}.$$

Using the addition formula for cosine, $$\cos(x+h)=\cos x \cos h - \sin x \sin h.$$

Substituting this into our limit, $$f'(x)=\lim_{h\to0}\frac{\cos x \cos h - \sin x \sin h - \cos x}{h}.$$

Factoring, $$f'(x)=\lim_{h\to0}\frac{\cos x(\cos h - 1) - \sin x \sin h}{h}.$$

Separating into two limits, $$f'(x)=\cos x \lim_{h\to0}\frac{\cos h - 1}{h} - \sin x \lim_{h\to0}\frac{\sin h}{h}.$$

Using the same special limits as before, $$f'(x) = \cos x \cdot 0 - \sin x \cdot 1 = -\sin x.$$

Therefore, $$\frac{d}{dx}[\cos x] = -\sin x.$$

#### Derivative of Tangent

Since $\tan x = \dfrac{\sin x}{\cos x}$, we can use the Quotient Rule to find its derivative.

Let $u = \sin x$ and $v = \cos x$. Then $u' = \cos x$ and $v' = -\sin x$.

Using the Quotient Rule, $$\begin{aligned}
    \frac{d}{dx}[\tan x] &= \frac{\cos x \cdot \cos x - \sin x \cdot (-\sin x)}{\cos^2 x}\\
    &= \frac{\cos^2 x + \sin^2 x}{\cos^2 x}\\
    &= \frac{1}{\cos^2 x}\\
    &= \sec^2 x.
\end{aligned}$$

Therefore, $$\frac{d}{dx}[\tan x] = \sec^2 x.$$

#### Derivative of Cotangent

Since $\cot x = \dfrac{\cos x}{\sin x}$, we use the Quotient Rule with $u = \cos x$ and $v = \sin x$.

We have $u' = -\sin x$ and $v' = \cos x$.

Applying the Quotient Rule, $$\begin{aligned}
    \frac{d}{dx}[\cot x] &= \frac{\sin x \cdot (-\sin x) - \cos x \cdot \cos x}{\sin^2 x}\\
    &= \frac{-\sin^2 x - \cos^2 x}{\sin^2 x}\\
    &= \frac{-(\sin^2 x + \cos^2 x)}{\sin^2 x}\\
    &= \frac{-1}{\sin^2 x}\\
    &= -\csc^2 x.
\end{aligned}$$

Therefore, $$\frac{d}{dx}[\cot x] = -\csc^2 x.$$

#### Derivative of Secant

Since $\sec x = \dfrac{1}{\cos x}$, we can use the Quotient Rule with $u = 1$ and $v = \cos x$.

We have $u' = 0$ and $v' = -\sin x$.

Using the Quotient Rule, $$\begin{aligned}
    \frac{d}{dx}[\sec x] &= \frac{\cos x \cdot 0 - 1 \cdot (-\sin x)}{\cos^2 x}\\
    &= \frac{\sin x}{\cos^2 x}\\
    &= \frac{1}{\cos x} \cdot \frac{\sin x}{\cos x}\\
    &= \sec x \tan x.
\end{aligned}$$

Therefore, $$\frac{d}{dx}[\sec x] = \sec x \tan x.$$

#### Derivative of Cosecant

Since $\csc x = \dfrac{1}{\sin x}$, we use the Quotient Rule with $u = 1$ and $v = \sin x$.

We have $u' = 0$ and $v' = \cos x$.

Applying the Quotient Rule, $$\begin{aligned}
    \frac{d}{dx}[\csc x] &= \frac{\sin x \cdot 0 - 1 \cdot \cos x}{\sin^2 x}\\
    &= \frac{-\cos x}{\sin^2 x}\\
    &= -\frac{1}{\sin x} \cdot \frac{\cos x}{\sin x}\\
    &= -\csc x \cot x.
\end{aligned}$$

Therefore, $$\frac{d}{dx}[\csc x] = -\csc x \cot x.$$

> [!THEOREM] Derivatives of Trigonometric Functions
> The derivatives of the six basic trigonometric functions are: $$\begin{aligned} \frac{d}{dx}[\sin x] &= \cos x & \frac{d}{dx}[\cos x] &= -\sin x\\[0.5em] \frac{d}{dx}[\tan x] &= \sec^2 x & \frac{d}{dx}[\cot x] &= -\csc^2 x\\[0.5em] \frac{d}{dx}[\sec x] &= \sec x \tan x & \frac{d}{dx}[\csc x] &= -\csc x \cot x \end{aligned}$$

> [!NOTE] Key Observation
> Notice that the derivatives of the three cofunctions (cosine, cotangent, and cosecant) all have negative signs, while the derivatives of sine, tangent, and secant are positive. This pattern can help you remember these formulas.

### Worked Examples

> [!NOTE]
> Questions in this sections will require you to apply everything you know from the beginning.

> [!QUESTION]
> Find the derivative with respect to $x$ for the following functions:
>
> 1)  $2x\cos^2 x$
>
> 2)  $\dfrac{\sin x}{2 - \cos x}$
>
> 3)  $\dfrac{(x - 3)^2}{\sin 3x - 4}$
>
> 4)  $\dfrac{\sin x + \cos x}{(x - 2)^3}$

> [!SOLUTION]
> 1)  $2x\cos^2 x$
>
>     This is a product of two functions, so we’ll use the Product Rule. Let $u = 2x$ and $v = \cos^2 x$.
>
>     For the first function, $$u' = 2.$$
>
>     For the second function, we need to apply the Chain Rule since $v = \cos^2 x = (\cos x)^2$. Setting the outer function as $w^2$ where $w = \cos x$, we have $$v' = 2(\cos x)^1 \cdot (-\sin x) = -2\cos x \sin x.$$
>
>     Applying the Product Rule, $$\begin{aligned} \frac{dy}{dx} &= u'v + uv'\\ &= 2 \cdot \cos^2 x + 2x \cdot (-2\cos x \sin x). \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = 2\cos^2 x - 4x\cos x \sin x.$$
>
>     We can factor out $2\cos x$ to get $$\frac{dy}{dx} = 2\cos x(\cos x - 2x\sin x).$$
>
>     Alternatively, using the double angle identity $\sin 2x = 2\sin x \cos x$, we can write $$\frac{dy}{dx} = 2\cos^2 x - 2x\sin 2x.$$
>
> 2)  $\dfrac{\sin x}{2 - \cos x}$
>
>     This requires the Quotient Rule. Let $u = \sin x$ and $v = 2 - \cos x$.
>
>     Differentiating each part, $$u' = \cos x, \qquad v' = \sin x.$$
>
>     Using the Quotient Rule, $$\frac{dy}{dx} = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting our derivatives, $$\frac{dy}{dx} = \frac{(2 - \cos x)(\cos x) - \sin x(\sin x)}{(2 - \cos x)^2}.$$
>
>     Expanding the numerator, $$(2 - \cos x)(\cos x) - \sin^2 x = 2\cos x - \cos^2 x - \sin^2 x.$$
>
>     Using the Pythagorean identity $\cos^2 x + \sin^2 x = 1$, we get $$2\cos x - (\cos^2 x + \sin^2 x) = 2\cos x - 1.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2\cos x - 1}{(2 - \cos x)^2}.$$
>
> 3)  $\dfrac{(x - 3)^2}{\sin 3x - 4}$
>
>     We’ll apply the Quotient Rule with $u = (x - 3)^2$ and $v = \sin 3x - 4$.
>
>     For $u'$, using the Chain Rule on $(x - 3)^2$, $$u' = 2(x - 3)^1 \cdot 1 = 2(x - 3).$$
>
>     For $v'$, we apply the Chain Rule to $\sin 3x$. With outer function $\sin w$ where $w = 3x$, $$v' = \cos(3x) \cdot 3 = 3\cos 3x.$$
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{(\sin 3x - 4) \cdot 2(x - 3) - (x - 3)^2 \cdot 3\cos 3x}{(\sin 3x - 4)^2}.$$
>
>     Factoring out $(x - 3)$ from the numerator, $$\frac{dy}{dx} = \frac{(x - 3)[2(\sin 3x - 4) - 3(x - 3)\cos 3x]}{(\sin 3x - 4)^2}.$$
>
>     Expanding the bracket, $$\frac{dy}{dx} = \frac{(x - 3)[2\sin 3x - 8 - 3(x - 3)\cos 3x]}{(\sin 3x - 4)^2}.$$
>
>     This can be written more compactly as $$\frac{dy}{dx} = \frac{2(x - 3)\sin 3x - 8(x - 3) - 3(x - 3)^2\cos 3x}{(\sin 3x - 4)^2}.$$
>
> 4)  $\dfrac{\sin x + \cos x}{(x - 2)^3}$
>
>     Using the Quotient Rule with $u = \sin x + \cos x$ and $v = (x - 2)^3$, we find $$u' = \cos x - \sin x.$$
>
>     For $v'$, applying the Chain Rule, $$v' = 3(x - 2)^2 \cdot 1 = 3(x - 2)^2.$$
>
>     Applying the Quotient Rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{(x - 2)^3(\cos x - \sin x) - (\sin x + \cos x) \cdot 3(x - 2)^2}{[(x - 2)^3]^2}. \end{aligned}$$
>
>     We can factor $(x - 2)^2$ from the numerator, $$\frac{dy}{dx} = \frac{(x - 2)^2[(x - 2)(\cos x - \sin x) - 3(\sin x + \cos x)]}{(x - 2)^6}.$$
>
>     Simplifying by cancelling $(x - 2)^2$, $$\frac{dy}{dx} = \frac{(x - 2)(\cos x - \sin x) - 3(\sin x + \cos x)}{(x - 2)^4}.$$
>
>     Expanding the numerator, $$(x - 2)\cos x - (x - 2)\sin x - 3\sin x - 3\cos x.$$
>
>     Collecting like terms, $$[(x - 2) - 3]\cos x - [(x - 2) + 3]\sin x = (x - 5)\cos x - (x + 1)\sin x.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{(x - 5)\cos x - (x + 1)\sin x}{(x - 2)^4}.$$

> [!QUESTION]
> Differentiate the following functions with respect to $x$ using any correct method:
>
> 1)  $\sqrt{1 + \tan x}$
>
> 2)  $\dfrac{\sec x - 4}{\cot x}$
>
> 3)  $\dfrac{\sin 4x}{1 - \cos x}$
>
> 4)  $\left[\dfrac{\cos x}{\csc 2x}\right]^2$
>
> 5)  $\tan^2 x - \cot 4x$
>
> 6)  $\sec 5x \tan 2x$

> [!SOLUTION]
> 1)  $\sqrt{1 + \tan x}$
>
>     First, we rewrite this using index notation: $$y = (1 + \tan x)^{\tfrac{1}{2}}.$$
>
>     This is a composite function with outer function $u^{\tfrac{1}{2}}$ and inner function $u = 1 + \tan x$.
>
>     Using the Chain Rule, $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}.$$
>
>     We have $$\frac{dy}{du} = \tfrac{1}{2}u^{-\tfrac{1}{2}} = \tfrac{1}{2\sqrt{u}}, \qquad \frac{du}{dx} = \sec^2 x.$$
>
>     Applying the Chain Rule, $$\frac{dy}{dx} = \tfrac{1}{2\sqrt{1 + \tan x}} \cdot \sec^2 x.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{\sec^2 x}{2\sqrt{1 + \tan x}}.$$
>
> 2)  $\dfrac{\sec x - 4}{\cot x}$
>
>     We’ll apply the Quotient Rule with $u = \sec x - 4$ and $v = \cot x$.
>
>     Differentiating each part, $$u' = \sec x \tan x, \qquad v' = -\csc^2 x.$$
>
>     Using the Quotient Rule, $$\frac{dy}{dx} = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting, $$\frac{dy}{dx} = \frac{\cot x \cdot \sec x \tan x - (\sec x - 4)(-\csc^2 x)}{\cot^2 x}.$$
>
>     Simplifying the numerator. Note that $\cot x \tan x = \frac{\cos x}{\sin x} \cdot \frac{\sin x}{\cos x} = 1$, $$\frac{dy}{dx} = \frac{\sec x + (\sec x - 4)\csc^2 x}{\cot^2 x}.$$
>
>     Expanding, $$\frac{dy}{dx} = \frac{\sec x + \sec x \csc^2 x - 4\csc^2 x}{\cot^2 x}.$$
>
>     Factoring, $$\frac{dy}{dx} = \frac{\sec x(1 + \csc^2 x) - 4\csc^2 x}{\cot^2 x}.$$
>
> 3)  $\dfrac{\sin 4x}{1 - \cos x}$
>
>     Using the Quotient Rule with $u = \sin 4x$ and $v = 1 - \cos x$, we find $$u' = 4\cos 4x, \qquad v' = \sin x.$$
>
>     Here, $u'$ is found using the Chain Rule on $\sin 4x$.
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{(1 - \cos x)(4\cos 4x) - \sin 4x \cdot \sin x}{(1 - \cos x)^2}.$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{4(1 - \cos x)\cos 4x - \sin 4x \sin x}{(1 - \cos x)^2}.$$
>
>     This can be written as $$\frac{dy}{dx} = \frac{4\cos 4x - 4\cos x \cos 4x - \sin x \sin 4x}{(1 - \cos x)^2}.$$
>
> 4)  $\left[\dfrac{\cos x}{\csc 2x}\right]^2$
>
>     First, let’s simplify the expression. Recall that $\csc 2x = \frac{1}{\sin 2x}$, so $$\frac{\cos x}{\csc 2x} = \cos x \cdot \sin 2x.$$
>
>     Therefore, $$y = (\cos x \sin 2x)^2 = \cos^2 x \sin^2 2x.$$
>
>     This is a product of two functions, so we’ll use the Product Rule. Let $u = \cos^2 x$ and $v = \sin^2 2x$.
>
>     For $u'$, using the Chain Rule, $$u' = 2\cos x \cdot (-\sin x) = -2\cos x \sin x = -\sin 2x.$$
>
>     For $v'$, using the Chain Rule, $$v' = 2\sin 2x \cdot \cos 2x \cdot 2 = 4\sin 2x \cos 2x = 2\sin 4x.$$
>
>     Applying the Product Rule, $$\begin{aligned} \frac{dy}{dx} &= u'v + uv'\\ &= (-\sin 2x)(\sin^2 2x) + (\cos^2 x)(2\sin 4x). \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = -\sin 2x \sin^2 2x + 2\cos^2 x \sin 4x.$$
>
>     We can factor $\sin 2x$ from the first term and use $\sin 4x = 2\sin 2x \cos 2x$, $$\frac{dy}{dx} = -\sin^3 2x + 2\cos^2 x \cdot 2\sin 2x \cos 2x.$$
>
>     This simplifies to $$\frac{dy}{dx} = -\sin^3 2x + 4\cos^2 x \sin 2x \cos 2x.$$
>
> 5)  $\tan^2 x - \cot 4x$
>
>     We differentiate each term separately.
>
>     For the first term, $\tan^2 x = (\tan x)^2$, using the Chain Rule, $$\frac{d}{dx}[\tan^2 x] = 2\tan x \cdot \sec^2 x = 2\tan x \sec^2 x.$$
>
>     For the second term, using the Chain Rule on $\cot 4x$, $$\frac{d}{dx}[\cot 4x] = -\csc^2(4x) \cdot 4 = -4\csc^2 4x.$$
>
>     Combining both results, $$\frac{dy}{dx} = 2\tan x \sec^2 x - (-4\csc^2 4x).$$
>
>     Therefore, $$\frac{dy}{dx} = 2\tan x \sec^2 x + 4\csc^2 4x.$$
>
> 6)  $\sec 5x \tan 2x$
>
>     This is a product of two functions, so we use the Product Rule with $u = \sec 5x$ and $v = \tan 2x$.
>
>     Using the Chain Rule for each derivative, $$u' = \sec 5x \tan 5x \cdot 5 = 5\sec 5x \tan 5x,$$ $$v' = \sec^2 2x \cdot 2 = 2\sec^2 2x.$$
>
>     Applying the Product Rule, $$\begin{aligned} \frac{dy}{dx} &= u'v + uv'\\ &= 5\sec 5x \tan 5x \cdot \tan 2x + \sec 5x \cdot 2\sec^2 2x. \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = 5\sec 5x \tan 5x \tan 2x + 2\sec 5x \sec^2 2x.$$
>
>     Factoring out $\sec 5x$, $$\frac{dy}{dx} = \sec 5x(5\tan 5x \tan 2x + 2\sec^2 2x).$$

> [!QUESTION]
> Suppose $f\left(\frac{\pi}{3}\right) = 4$ and $f'\left(\frac{\pi}{3}\right) = -2$. Let $g(x) = f(x)\sin x$ and $h(x) = \dfrac{\cos x}{f(x)}$. Find
>
> 1)  $g'\left(\dfrac{\pi}{3}\right)$
>
> 2)  $h'\left(\dfrac{\pi}{3}\right)$

> [!SOLUTION]
> 1)  $g'\left(\dfrac{\pi}{3}\right)$
>
>     Since $g(x) = f(x)\sin x$, this is a product of two functions. We’ll use the Product Rule.
>
>     Let $u = f(x)$ and $v = \sin x$, so that $$u' = f'(x), \qquad v' = \cos x.$$
>
>     Applying the Product Rule, $$g'(x) = u'v + uv' = f'(x)\sin x + f(x)\cos x.$$
>
>     Now we evaluate at $x = \frac{\pi}{3}$. We need to determine $\sin\frac{\pi}{3}$ and $\cos\frac{\pi}{3}$.
>
>     Recall that $$\sin\frac{\pi}{3} = \frac{\sqrt{3}}{2}, \qquad \cos\frac{\pi}{3} = \frac{1}{2}.$$
>
>     Substituting the given values and the trigonometric values, $$\begin{aligned} g'\left(\frac{\pi}{3}\right) &= f'\left(\frac{\pi}{3}\right)\sin\frac{\pi}{3} + f\left(\frac{\pi}{3}\right)\cos\frac{\pi}{3}\\ &= (-2)\left(\frac{\sqrt{3}}{2}\right) + (4)\left(\frac{1}{2}\right). \end{aligned}$$
>
>     Simplifying, $$g'\left(\frac{\pi}{3}\right) = -\sqrt{3} + 2.$$
>
>     Therefore, $$g'\left(\frac{\pi}{3}\right) = 2 - \sqrt{3}.$$
>
> 2)  $h'\left(\dfrac{\pi}{3}\right)$
>
>     Since $h(x) = \dfrac{\cos x}{f(x)}$, this is a quotient of two functions. We’ll use the Quotient Rule.
>
>     Let $u = \cos x$ and $v = f(x)$, so that $$u' = -\sin x, \qquad v' = f'(x).$$
>
>     Applying the Quotient Rule, $$h'(x) = \frac{v \cdot u' - u \cdot v'}{v^2} = \frac{f(x)(-\sin x) - \cos x \cdot f'(x)}{[f(x)]^2}.$$
>
>     Simplifying, $$h'(x) = \frac{-f(x)\sin x - \cos x \cdot f'(x)}{[f(x)]^2}.$$
>
>     Now we evaluate at $x = \frac{\pi}{3}$. Using $\sin\frac{\pi}{3} = \frac{\sqrt{3}}{2}$ and $\cos\frac{\pi}{3} = \frac{1}{2}$, $$\begin{aligned} h'\left(\frac{\pi}{3}\right) &= \frac{-f\left(\frac{\pi}{3}\right)\sin\frac{\pi}{3} - \cos\frac{\pi}{3} \cdot f'\left(\frac{\pi}{3}\right)}{\left[f\left(\frac{\pi}{3}\right)\right]^2}\\ &= \frac{-(4)\left(\frac{\sqrt{3}}{2}\right) - \left(\frac{1}{2}\right)(-2)}{(4)^2}. \end{aligned}$$
>
>     Simplifying the numerator, $$-(4)\left(\frac{\sqrt{3}}{2}\right) - \left(\frac{1}{2}\right)(-2) = -2\sqrt{3} + 1.$$
>
>     Therefore, $$h'\left(\frac{\pi}{3}\right) = \frac{-2\sqrt{3} + 1}{16} = \frac{1 - 2\sqrt{3}}{16}.$$

> [!QUESTION]
> Find the derivative of the following functions:
>
> 1)  $f(x) = 2\cos(x) - 6\sec(x) + 3$
>
> 2)  $g(z) = 10\tan(z) - 2\cot(z)$
>
> 3)  $f(w) = \tan(w)\sec(w)$
>
> 4)  $h(t) = t^3 - t^2\sin(t)$
>
> 5)  $y = 6 + 4\sqrt{x}\csc(x)$
>
> 6)  $R(t) = \dfrac{1}{2\sin(t) - 4\cos(t)}$
>
> 7)  $Z(v) = \dfrac{v + \tan(v)}{1 + \csc(v)}$

> [!SOLUTION]
> 1)  $f(x) = 2\cos(x) - 6\sec(x) + 3$
>
>     We differentiate each term separately using standard derivatives.
>
>     For the first term, $$\frac{d}{dx}[2\cos(x)] = 2(-\sin x) = -2\sin x.$$
>
>     For the second term, recall that $\frac{d}{dx}[\sec x] = \sec x \tan x$, $$\frac{d}{dx}[-6\sec(x)] = -6\sec x \tan x.$$
>
>     For the constant term, $$\frac{d}{dx}[3] = 0.$$
>
>     Combining all terms, $$f'(x) = -2\sin x - 6\sec x \tan x.$$
>
> 2)  $g(z) = 10\tan(z) - 2\cot(z)$
>
>     Differentiating each term using standard derivatives.
>
>     For the first term, recall that $\frac{d}{dz}[\tan z] = \sec^2 z$, $$\frac{d}{dz}[10\tan(z)] = 10\sec^2 z.$$
>
>     For the second term, recall that $\frac{d}{dz}[\cot z] = -\csc^2 z$, $$\frac{d}{dz}[-2\cot(z)] = -2(-\csc^2 z) = 2\csc^2 z.$$
>
>     Therefore, $$g'(z) = 10\sec^2 z + 2\csc^2 z.$$
>
> 3)  $f(w) = \tan(w)\sec(w)$
>
>     This is a product of two functions, so we use the Product Rule. Let $u = \tan w$ and $v = \sec w$.
>
>     Differentiating each part, $$u' = \sec^2 w, \qquad v' = \sec w \tan w.$$
>
>     Applying the Product Rule, $$\begin{aligned} f'(w) &= u'v + uv'\\ &= \sec^2 w \cdot \sec w + \tan w \cdot \sec w \tan w. \end{aligned}$$
>
>     Simplifying, $$f'(w) = \sec^3 w + \sec w \tan^2 w.$$
>
>     Factoring out $\sec w$, $$f'(w) = \sec w(\sec^2 w + \tan^2 w).$$
>
>     Using the identity $\sec^2 w = 1 + \tan^2 w$, we can write $$f'(w) = \sec w(1 + \tan^2 w + \tan^2 w) = \sec w(1 + 2\tan^2 w).$$
>
> 4)  $h(t) = t^3 - t^2\sin(t)$
>
>     We differentiate each term separately.
>
>     For the first term, $$\frac{d}{dt}[t^3] = 3t^2.$$
>
>     For the second term, we use the Product Rule with $u = t^2$ and $v = \sin t$.
>
>     We have $$u' = 2t, \qquad v' = \cos t.$$
>
>     Applying the Product Rule, $$\frac{d}{dt}[t^2\sin t] = 2t \cdot \sin t + t^2 \cdot \cos t = 2t\sin t + t^2\cos t.$$
>
>     Therefore, $$h'(t) = 3t^2 - (2t\sin t + t^2\cos t).$$
>
>     Simplifying, $$h'(t) = 3t^2 - 2t\sin t - t^2\cos t.$$
>
> 5)  $y = 6 + 4\sqrt{x}\csc(x)$
>
>     We differentiate each term separately.
>
>     For the constant term, $$\frac{d}{dx}[6] = 0.$$
>
>     For the second term, first rewrite $\sqrt{x} = x^{\tfrac{1}{2}}$, so we have $4x^{\tfrac{1}{2}}\csc x$.
>
>     Using the Product Rule with $u = 4x^{\tfrac{1}{2}}$ and $v = \csc x$, $$u' = 4 \cdot \tfrac{1}{2}x^{-\tfrac{1}{2}} = \frac{2}{\sqrt{x}}, \qquad v' = -\csc x \cot x.$$
>
>     Applying the Product Rule, $$\begin{aligned} \frac{d}{dx}[4\sqrt{x}\csc x] &= \frac{2}{\sqrt{x}} \cdot \csc x + 4\sqrt{x} \cdot (-\csc x \cot x)\\ &= \frac{2\csc x}{\sqrt{x}} - 4\sqrt{x}\csc x \cot x. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2\csc x}{\sqrt{x}} - 4\sqrt{x}\csc x \cot x.$$
>
> 6)  $R(t) = \dfrac{1}{2\sin(t) - 4\cos(t)}$
>
>     We can rewrite this as $$R(t) = (2\sin t - 4\cos t)^{-1}.$$
>
>     Using the Chain Rule with outer function $u^{-1}$ and inner function $u = 2\sin t - 4\cos t$, $$\frac{dR}{du} = -u^{-2} = -\frac{1}{u^2}, \qquad \frac{du}{dt} = 2\cos t - 4(-\sin t) = 2\cos t + 4\sin t.$$
>
>     Applying the Chain Rule, $$R'(t) = -\frac{1}{(2\sin t - 4\cos t)^2} \cdot (2\cos t + 4\sin t).$$
>
>     Therefore, $$R'(t) = -\frac{2\cos t + 4\sin t}{(2\sin t - 4\cos t)^2}.$$
>
>     We can factor out 2 from the numerator, $$R'(t) = -\frac{2(\cos t + 2\sin t)}{(2\sin t - 4\cos t)^2}.$$
>
> 7)  $Z(v) = \dfrac{v + \tan(v)}{1 + \csc(v)}$
>
>     We’ll use the Quotient Rule with $u = v + \tan v$ and $w = 1 + \csc v$.
>
>     Differentiating each part, $$u' = 1 + \sec^2 v, \qquad w' = -\csc v \cot v.$$
>
>     Applying the Quotient Rule, $$Z'(v) = \frac{w \cdot u' - u \cdot w'}{w^2}.$$
>
>     Substituting, $$\begin{aligned} Z'(v) &= \frac{(1 + \csc v)(1 + \sec^2 v) - (v + \tan v)(-\csc v \cot v)}{(1 + \csc v)^2}. \end{aligned}$$
>
>     Simplifying the numerator, $$Z'(v) = \frac{(1 + \csc v)(1 + \sec^2 v) + (v + \tan v)\csc v \cot v}{(1 + \csc v)^2}.$$
>
>     Expanding the first product, $$(1 + \csc v)(1 + \sec^2 v) = 1 + \sec^2 v + \csc v + \csc v \sec^2 v.$$
>
>     Therefore, $$Z'(v) = \frac{1 + \sec^2 v + \csc v + \csc v \sec^2 v + (v + \tan v)\csc v \cot v}{(1 + \csc v)^2}.$$

