---
id: mathematics.calculus.differentiation-exponential-and-implicit
title: "Differentiation: Exponential, Logarithmic and Implicit Functions"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Derivatives of exponential and logarithmic functions, and implicit differentiation, with worked examples."
order: 15
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.differentiation
  - mathematics.calculus.differentiation-techniques
  - mathematics.calculus.differentiation-logarithmic-and-inverse-trig
  - mathematics.calculus.differentiation-hyperbolic-and-higher-order
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Derivatives of Exponential and Logarithmic Functions

### Core Insights

Having established the derivatives of algebraic and trigonometric functions, we now turn our attention to two of the most important classes of functions in mathematics: exponential and logarithmic functions. These functions arise naturally in models of growth, decay, compound interest, population dynamics, and countless other applications across the sciences.

The exponential function $e^x$ possesses a remarkable property that distinguishes it from all other functions: it is its own derivative. This characteristic makes it indispensable in both theoretical and applied mathematics. Similarly, the logarithmic function, being the inverse of the exponential function, has a derivative with profound implications for integration theory and asymptotic analysis.

As with trigonometric functions, we will derive these results rigorously from first principles, then extend them using the differentiation techniques established in previous sections.

#### The Natural Exponential Function

Before deriving the derivative of $e^x$, we must first understand what makes the base $e$ special. The number $e \approx 2.71828$ is defined as the unique positive real number such that $$\lim_{h \to 0} \frac{e^h - 1}{h} = 1.$$

This limit is central to the derivative of the exponential function. In fact, this property characterizes $e$ and explains why it appears so frequently in calculus.

Let $f(x) = e^x$. Using the definition of the derivative from first principles, $$f'(x) = \lim_{h \to 0} \frac{e^{x+h} - e^x}{h}.$$

Using the law of exponents $e^{x+h} = e^x \cdot e^h$, we can rewrite this as $$f'(x) = \lim_{h \to 0} \frac{e^x \cdot e^h - e^x}{h}.$$

Factoring out $e^x$ from the numerator, $$f'(x) = \lim_{h \to 0} \frac{e^x(e^h - 1)}{h}.$$

Since $e^x$ does not depend on $h$, we can factor it out of the limit, $$f'(x) = e^x \lim_{h \to 0} \frac{e^h - 1}{h}.$$

By the defining property of $e$, the limit equals 1. Therefore, $$f'(x) = e^x \cdot 1 = e^x.$$

This remarkable result shows that the exponential function is unchanged by differentiation.

$$\frac{d}{dx}[e^x] = e^x.$$

> [!NOTE] Remark
> The function $e^x$ is the unique function (up to constant multiples) that equals its own derivative. This property makes it fundamental to the theory of differential equations and is why the natural exponential function appears so ubiquitously in mathematical models of natural phenomena.

#### Exponential Functions with Other Bases

Consider now a general exponential function $f(x) = a^x$, where $a > 0$ and $a \neq 1$.

Any such function can be written in terms of the natural exponential function by noting that $$a^x = e^{x \ln a}.$$

This follows from the fundamental relationship between exponentials and logarithms. Using the Chain Rule, with outer function $e^u$ and inner function $u = x \ln a$, we obtain $$\frac{d}{dx}[a^x] = \frac{d}{dx}[e^{x \ln a}] = e^{x \ln a} \cdot \frac{d}{dx}[x \ln a].$$

Since $\ln a$ is a constant, $$\frac{d}{dx}[x \ln a] = \ln a.$$

Substituting back, $$\frac{d}{dx}[a^x] = e^{x \ln a} \cdot \ln a = a^x \ln a.$$

Therefore, $$\frac{d}{dx}[a^x] = a^x \ln a.$$

Notice that when $a = e$, we have $\ln e = 1$, which recovers our earlier result $\frac{d}{dx}[e^x] = e^x$.

#### The Natural Logarithm Function

The natural logarithm $\ln x$ is defined as the inverse function of $e^x$. That is, $y = \ln x$ if and only if $e^y = x$, where $x > 0$.

To find the derivative of $\ln x$, we use implicit differentiation. Starting with the relationship $$e^y = x,$$ we differentiate both sides with respect to $x$: $$\frac{d}{dx}[e^y] = \frac{d}{dx}[x].$$

Using the Chain Rule on the left side, $$e^y \cdot \frac{dy}{dx} = 1.$$

Solving for $\frac{dy}{dx}$, $$\frac{dy}{dx} = \frac{1}{e^y}.$$

Since $y = \ln x$, we have $e^y = x$. Substituting, $$\frac{dy}{dx} = \frac{1}{x}.$$

Therefore, if $f(x) = \ln x$, then $$f'(x) = \frac{1}{x}, \quad x > 0.$$

This result can also be derived directly from first principles, though the approach is more involved. The key insight is that the derivative of the logarithm is the reciprocal function, which has profound implications for integration.

#### Logarithms with Other Bases

For a logarithm with base $a$ where $a > 0$ and $a \neq 1$, we have the relationship $$\log_a x = \frac{\ln x}{\ln a}.$$

This follows from the change of base formula for logarithms. Since $\frac{1}{\ln a}$ is a constant, we can differentiate using the constant multiple rule: $$\frac{d}{dx}[\log_a x] = \frac{1}{\ln a} \cdot \frac{d}{dx}[\ln x] = \frac{1}{\ln a} \cdot \frac{1}{x}.$$

Therefore, $$\frac{d}{dx}[\log_a x] = \frac{1}{x \ln a}, \quad x > 0.$$

When $a = e$, we have $\ln e = 1$, which again recovers the derivative of the natural logarithm.

> [!THEOREM] Derivatives of Exponential and Logarithmic Functions
> The derivatives of exponential and logarithmic functions are: $$\begin{aligned} \frac{d}{dx}[e^x] &= e^x\\[0.5em] \frac{d}{dx}[a^x] &= a^x \ln a, \quad a > 0, \, a \neq 1\\[0.5em] \frac{d}{dx}[\ln x] &= \frac{1}{x}, \quad x > 0\\[0.5em] \frac{d}{dx}[\log_a x] &= \frac{1}{x \ln a}, \quad x > 0, \, a > 0, \, a \neq 1 \end{aligned}$$

> [!NOTE] Key Observation
> The derivatives of exponential functions produce the same exponential function (multiplied by a constant if the base is not $e$), while the derivatives of logarithmic functions produce rational functions. This fundamental asymmetry between exponentials and logarithms reflects their inverse relationship and has deep implications throughout analysis.

#### The Chain Rule with Exponential and Logarithmic Functions

When exponential or logarithmic functions appear in composition with other functions, we must apply the Chain Rule. This is one of the most common situations in practice.

For an exponential composite function of the form $f(x) = e^{u(x)}$, the Chain Rule gives $$f'(x) = e^{u(x)} \cdot u'(x).$$

Similarly, for $f(x) = a^{u(x)}$, $$f'(x) = a^{u(x)} \ln a \cdot u'(x).$$

For a logarithmic composite function $f(x) = \ln[u(x)]$, where $u(x) > 0$, $$f'(x) = \frac{1}{u(x)} \cdot u'(x) = \frac{u'(x)}{u(x)}.$$

This last result is particularly important and can be remembered as: the derivative of $\ln[u(x)]$ is $\frac{u'(x)}{u(x)}$, which is the derivative of the inside divided by the inside.

These formulas, combined with the Product, Quotient, and Chain Rules established earlier, allow us to differentiate any function built from elementary operations involving exponentials and logarithms. As with trigonometric functions, recognizing the structure of composite functions is essential for applying these rules correctly.

### Worked Examples

> [!QUESTION]
> Find the derivative of the following functions:
>
> 1.  $f(x) = 2e^x - 8^x$
>
> 2.  $g(t) = 4\log_3(t) - \ln(t)$
>
> 3.  $R(w) = 3^w\log(w)$
>
> 4.  $y = z^5 - e^z\ln(z)$
>
> 5.  $h(y) = \dfrac{y}{1 - e^y}$
>
> 6.  $f(t) = \dfrac{1 + 5t}{\ln(t)}$

> [!SOLUTION]
> 1.  $f(x) = 2e^x - 8^x$
>
>     We differentiate each term separately using the standard derivatives of exponential functions.
>
>     For the first term, recall that $\frac{d}{dx}[e^x] = e^x$: $$\frac{d}{dx}[2e^x] = 2e^x.$$
>
>     For the second term, recall that $\frac{d}{dx}[a^x] = a^x \ln a$: $$\frac{d}{dx}[8^x] = 8^x \ln 8.$$
>
>     Therefore, $$f'(x) = 2e^x - 8^x \ln 8.$$
>
> 2.  $g(t) = 4\log_3(t) - \ln(t)$
>
>     We differentiate each term separately using the derivatives of logarithmic functions.
>
>     For the first term, recall that $\frac{d}{dt}[\log_a t] = \dfrac{1}{t \ln a}$: $$\frac{d}{dt}[4\log_3 t] = 4 \cdot \frac{1}{t \ln 3} = \frac{4}{t \ln 3}.$$
>
>     For the second term, recall that $\frac{d}{dt}[\ln t] = \dfrac{1}{t}$: $$\frac{d}{dt}[\ln t] = \frac{1}{t}.$$
>
>     Therefore, $$g'(t) = \frac{4}{t \ln 3} - \frac{1}{t}.$$
>
>     We can factor out $\dfrac{1}{t}$: $$g'(t) = \frac{1}{t}\left(\frac{4}{\ln 3} - 1\right).$$
>
>     Alternatively, combining over a common denominator: $$g'(t) = \frac{4 - \ln 3}{t \ln 3}.$$
>
> 3.  $R(w) = 3^w\log(w)$
>
>     This is a product of two functions, so we use the Product Rule. Let $u = 3^w$ and $v = \log(w)$.
>
>     Note: Here $\log(w)$ typically denotes the common logarithm $\log_{10}(w)$.
>
>     Differentiating each part, $$u' = 3^w \ln 3, \qquad v' = \frac{1}{w \ln 10}.$$
>
>     Applying the Product Rule, $$\begin{aligned} R'(w) &= u'v + uv'\\ &= 3^w \ln 3 \cdot \log(w) + 3^w \cdot \frac{1}{w \ln 10}. \end{aligned}$$
>
>     Factoring out $3^w$, $$R'(w) = 3^w\left(\ln 3 \cdot \log(w) + \frac{1}{w \ln 10}\right).$$
>
> 4.  $y = z^5 - e^z\ln(z)$
>
>     We differentiate each term separately.
>
>     For the first term, using the Power Rule: $$\frac{d}{dz}[z^5] = 5z^4.$$
>
>     For the second term, we use the Product Rule with $u = e^z$ and $v = \ln z$.
>
>     We have $$u' = e^z, \qquad v' = \frac{1}{z}.$$
>
>     Applying the Product Rule, $$\frac{d}{dz}[e^z\ln z] = e^z \cdot \ln z + e^z \cdot \frac{1}{z} = e^z\ln z + \frac{e^z}{z}.$$
>
>     Factoring out $e^z$: $$\frac{d}{dz}[e^z\ln z] = e^z\left(\ln z + \frac{1}{z}\right).$$
>
>     Therefore, $$\frac{dy}{dz} = 5z^4 - e^z\left(\ln z + \frac{1}{z}\right).$$
>
> 5.  $h(y) = \dfrac{y}{1 - e^y}$
>
>     We apply the Quotient Rule with $u = y$ and $v = 1 - e^y$.
>
>     Differentiating each part, $$u' = 1, \qquad v' = -e^y.$$
>
>     Using the Quotient Rule, $$h'(y) = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting, $$\begin{aligned} h'(y) &= \frac{(1 - e^y)(1) - y(-e^y)}{(1 - e^y)^2}\\ &= \frac{1 - e^y + ye^y}{(1 - e^y)^2}. \end{aligned}$$
>
>     We can rearrange the numerator: $$h'(y) = \frac{1 + e^y(y - 1)}{(1 - e^y)^2}.$$
>
> 6.  $f(t) = \dfrac{1 + 5t}{\ln(t)}$
>
>     We apply the Quotient Rule with $u = 1 + 5t$ and $v = \ln t$.
>
>     Differentiating each part, $$u' = 5, \qquad v' = \frac{1}{t}.$$
>
>     Using the Quotient Rule, $$f'(t) = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting, $$\begin{aligned} f'(t) &= \frac{\ln t \cdot 5 - (1 + 5t) \cdot \frac{1}{t}}{(\ln t)^2}\\ &= \frac{5\ln t - \frac{1 + 5t}{t}}{(\ln t)^2}. \end{aligned}$$
>
>     Simplifying the numerator by combining over a common denominator: $$f'(t) = \frac{\frac{5t\ln t - 1 - 5t}{t}}{(\ln t)^2} = \frac{5t\ln t - 1 - 5t}{t(\ln t)^2}.$$
>
>     Therefore, $$f'(t) = \frac{5t\ln t - 5t - 1}{t(\ln t)^2}.$$
>
>     We can factor the numerator: $$f'(t) = \frac{5t(\ln t - 1) - 1}{t(\ln t)^2}.$$

> [!QUESTION]
> Find the derivative with respect to $x$ for the following functions:
>
> 1)  $(e^{-3x} - 2)\cos 2x$
>
> 2)  $\dfrac{\sin 3x + 5^x}{1 - \ln 2x}$
>
> 3)  $e^{4x} - \tan x$
>
> 4)  $\left(\dfrac{e^{2x} - 4}{\log_3 x - x^2}\right)^3$
>
> 5)  $2e^{5x} - 5\cos 7x + \ln|3x|$
>
> 6)  $\ln\left|\dfrac{x^2 + 1}{1 - x}\right|$

> [!SOLUTION]
> 1)  $(e^{-3x} - 2)\cos 2x$
>
>     This is a product of two functions, so we use the Product Rule. Let $u = e^{-3x} - 2$ and $v = \cos 2x$.
>
>     For the first function, we apply the Chain Rule to differentiate $e^{-3x}$: $$u' = e^{-3x} \cdot (-3) - 0 = -3e^{-3x}.$$
>
>     For the second function, we use the Chain Rule on $\cos 2x$: $$v' = -\sin 2x \cdot 2 = -2\sin 2x.$$
>
>     Applying the Product Rule, $$\begin{aligned} \frac{dy}{dx} &= u'v + uv'\\ &= (-3e^{-3x})(\cos 2x) + (e^{-3x} - 2)(-2\sin 2x). \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = -3e^{-3x}\cos 2x - 2(e^{-3x} - 2)\sin 2x.$$
>
>     Expanding the second term, $$\frac{dy}{dx} = -3e^{-3x}\cos 2x - 2e^{-3x}\sin 2x + 4\sin 2x.$$
>
>     Factoring out $-e^{-3x}$ from the first two terms, $$\frac{dy}{dx} = -e^{-3x}(3\cos 2x + 2\sin 2x) + 4\sin 2x.$$
>
> 2)  $\dfrac{\sin 3x + 5^x}{1 - \ln 2x}$
>
>     We apply the Quotient Rule with $u = \sin 3x + 5^x$ and $v = 1 - \ln 2x$.
>
>     For the numerator, we differentiate each term: $$u' = 3\cos 3x + 5^x \ln 5.$$
>
>     For the denominator, using the Chain Rule on $\ln 2x$: $$v' = -\frac{1}{2x} \cdot 2 = -\frac{1}{x}.$$
>
>     Applying the Quotient Rule, $$\frac{dy}{dx} = \frac{v \cdot u' - u \cdot v'}{v^2}.$$
>
>     Substituting, $$\begin{aligned} \frac{dy}{dx} &= \frac{(1 - \ln 2x)(3\cos 3x + 5^x \ln 5) - (\sin 3x + 5^x)\left(-\frac{1}{x}\right)}{(1 - \ln 2x)^2}. \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{(1 - \ln 2x)(3\cos 3x + 5^x \ln 5) + \frac{\sin 3x + 5^x}{x}}{(1 - \ln 2x)^2}.$$
>
> 3)  $e^{4x} - \tan x$
>
>     We differentiate each term separately.
>
>     For the first term, using the Chain Rule on $e^{4x}$: $$\frac{d}{dx}[e^{4x}] = e^{4x} \cdot 4 = 4e^{4x}.$$
>
>     For the second term, recall that $\frac{d}{dx}[\tan x] = \sec^2 x$: $$\frac{d}{dx}[\tan x] = \sec^2 x.$$
>
>     Therefore, $$\frac{dy}{dx} = 4e^{4x} - \sec^2 x.$$
>
> 4)  $\left(\dfrac{e^{2x} - 4}{\log_3 x - x^2}\right)^3$
>
>     This requires the Chain Rule. Let the inner function be $$u = \frac{e^{2x} - 4}{\log_3 x - x^2},$$ so that $y = u^3$.
>
>     First, we differentiate the outer function: $$\frac{dy}{du} = 3u^2.$$
>
>     Now we need to find $\frac{du}{dx}$ using the Quotient Rule. With numerator $e^{2x} - 4$ and denominator $\log_3 x - x^2$, we have $$\text{Numerator derivative: } 2e^{2x},$$ $$\text{Denominator derivative: } \frac{1}{x \ln 3} - 2x.$$
>
>     Applying the Quotient Rule, $$\frac{du}{dx} = \frac{(\log_3 x - x^2)(2e^{2x}) - (e^{2x} - 4)\left(\frac{1}{x \ln 3} - 2x\right)}{(\log_3 x - x^2)^2}.$$
>
>     Using the Chain Rule, $$\frac{dy}{dx} = 3u^2 \cdot \frac{du}{dx}.$$
>
>     Substituting $u$ and $\frac{du}{dx}$, $$\begin{aligned} \frac{dy}{dx} &= 3\left(\frac{e^{2x} - 4}{\log_3 x - x^2}\right)^2 \cdot \frac{(\log_3 x - x^2)(2e^{2x}) - (e^{2x} - 4)\left(\frac{1}{x \ln 3} - 2x\right)}{(\log_3 x - x^2)^2}. \end{aligned}$$
>
>     Simplifying, $$\frac{dy}{dx} = \frac{3(e^{2x} - 4)^2\left[(\log_3 x - x^2)(2e^{2x}) - (e^{2x} - 4)\left(\frac{1}{x \ln 3} - 2x\right)\right]}{(\log_3 x - x^2)^4}.$$
>
> 5)  $2e^{5x} - 5\cos 7x + \ln|3x|$
>
>     We differentiate each term separately.
>
>     For the first term, using the Chain Rule: $$\frac{d}{dx}[2e^{5x}] = 2e^{5x} \cdot 5 = 10e^{5x}.$$
>
>     For the second term, using the Chain Rule: $$\frac{d}{dx}[-5\cos 7x] = -5(-\sin 7x) \cdot 7 = 35\sin 7x.$$
>
>     For the third term, using the Chain Rule on $\ln|3x|$: $$\frac{d}{dx}[\ln|3x|] = \frac{1}{3x} \cdot 3 = \frac{1}{x}.$$
>
>     Therefore, $$\frac{dy}{dx} = 10e^{5x} + 35\sin 7x + \frac{1}{x}.$$
>
> 6)  $\ln\left|\dfrac{x^2 + 1}{1 - x}\right|$
>
>     Using logarithm properties, we can simplify this before differentiating: $$y = \ln|x^2 + 1| - \ln|1 - x|.$$
>
>     Now we differentiate each term using the Chain Rule.
>
>     For the first term, $$\frac{d}{dx}[\ln|x^2 + 1|] = \frac{1}{x^2 + 1} \cdot 2x = \frac{2x}{x^2 + 1}.$$
>
>     For the second term, $$\frac{d}{dx}[\ln|1 - x|] = \frac{1}{1 - x} \cdot (-1) = -\frac{1}{1 - x}.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2x}{x^2 + 1} - \left(-\frac{1}{1 - x}\right) = \frac{2x}{x^2 + 1} + \frac{1}{1 - x}.$$
>
>     To combine over a common denominator, $$\frac{dy}{dx} = \frac{2x(1 - x) + (x^2 + 1)}{(x^2 + 1)(1 - x)}.$$
>
>     Expanding the numerator, $$2x - 2x^2 + x^2 + 1 = -x^2 + 2x + 1.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{-x^2 + 2x + 1}{(x^2 + 1)(1 - x)}.$$

## Implicit Differentiation

### Core Insights

So far, we have focused on differentiating functions that are expressed explicitly in the form $y = f(x)$, where $y$ is isolated on one side of the equation and expressed entirely in terms of $x$. Such functions are said to be defined *explicitly*. For example, $y = x^2 + 3x$, $y = \sin(2x)$, and $y = e^x \ln x$ are all explicit functions.

However, many important relationships between variables cannot be easily or sometimes at all be written in explicit form. Consider the equation $$x^2 + y^2 = 25.$$ This equation describes a circle of radius 5 centred at the origin. While we can solve for $y$ to obtain $y = \pm\sqrt{25 - x^2}$, this produces two separate functions rather than a single expression. Moreover, for more complicated equations such as $$x^3 + y^3 - 3xy = 0 \quad \text{or} \quad e^{xy} + \sin(x + y) = x^2,$$ solving explicitly for $y$ in terms of $x$ is either extremely difficult or impossible using elementary functions.

In such cases, we say that $y$ is defined *implicitly* as a function of $x$. The technique of *implicit differentiation* allows us to find $\frac{dy}{dx}$ without first solving for $y$ explicitly. This method relies on the Chain Rule and the understanding that $y$ is itself a function of $x$, even if that function is not written out explicitly.

#### The Fundamental Idea

The key principle underlying implicit differentiation is straightforward: if an equation defines $y$ implicitly as a function of $x$, then both sides of the equation are equal for all $x$ in the domain. Therefore, the derivatives of both sides with respect to $x$ must also be equal.

When differentiating an expression involving $y$, we must remember that $y$ depends on $x$. Consequently, every time we differentiate a term containing $y$, we must apply the Chain Rule, treating $y$ as a composite function of $x$. This introduces a factor of $\frac{dy}{dx}$ in the derivative.

For example, consider differentiating $y^2$ with respect to $x$. Since $y$ is a function of $x$, we write $y^2 = [y(x)]^2$. Using the Chain Rule with outer function $u^2$ and inner function $u = y(x)$, $$\frac{d}{dx}[y^2] = 2y \cdot \frac{dy}{dx}.$$

Similarly, for a term like $\sin(y)$, $$\frac{d}{dx}[\sin(y)] = \cos(y) \cdot \frac{dy}{dx}.$$

The factor $\frac{dy}{dx}$ appears because of the Chain Rule—we are differentiating with respect to $x$, but the argument of the function is $y$, which itself depends on $x$.

#### The Procedure for Implicit Differentiation

To find $\frac{dy}{dx}$ when $y$ is defined implicitly by an equation involving $x$ and $y$, follow these steps:

1.  Differentiate both sides of the equation with respect to $x$. Treat $x$ as the independent variable and $y$ as a function of $x$.

2.  When differentiating terms involving $y$, apply the Chain Rule. This will introduce factors of $\frac{dy}{dx}$.

3.  Collect all terms containing $\frac{dy}{dx}$ on one side of the equation and all other terms on the opposite side.

4.  Factor out $\frac{dy}{dx}$ and solve for it algebraically.

5.  Simplify the resulting expression if possible.

#### Equation of the Circle

Let us apply this procedure to the circle equation $x^2 + y^2 = 25$.

Differentiating both sides with respect to $x$, $$\frac{d}{dx}[x^2 + y^2] = \frac{d}{dx}[25].$$

The left side differentiates term by term: $$\frac{d}{dx}[x^2] + \frac{d}{dx}[y^2] = 0.$$

For the first term, $\frac{d}{dx}[x^2] = 2x$. For the second term, applying the Chain Rule, $$\frac{d}{dx}[y^2] = 2y \cdot \frac{dy}{dx}.$$

Substituting these results, $$2x + 2y \cdot \frac{dy}{dx} = 0.$$

Solving for $\frac{dy}{dx}$, we first isolate the term containing it: $$2y \cdot \frac{dy}{dx} = -2x.$$

Dividing both sides by $2y$, $$\frac{dy}{dx} = -\frac{2x}{2y} = -\frac{x}{y}.$$

This result tells us the slope of the tangent line to the circle at any point $(x, y)$ on the circle. Notice that the derivative is expressed in terms of both $x$ and $y$, which is characteristic of implicit differentiation. To evaluate the derivative at a specific point, we substitute the coordinates of that point.

When differentiating terms that involve products or compositions of $x$ and $y$, we must use the appropriate differentiation rules—Product Rule, Quotient Rule, or Chain Rule—while remembering to apply the Chain Rule to any term containing $y$.

> [!THEOREM] Implicit Differentiation
> If an equation in $x$ and $y$ defines $y$ implicitly as a differentiable function of $x$, then $\frac{dy}{dx}$ can be found by:
>
> 1.  Differentiating both sides of the equation with respect to $x$,
>
> 2.  Applying the Chain Rule to all terms containing $y$,
>
> 3.  Solving algebraically for $\frac{dy}{dx}$.

> [!NOTE]
> **Key Observation**  
> Implicit differentiation does not require solving for $y$ explicitly. The derivative $\frac{dy}{dx}$ is often expressed in terms of both $x$ and $y$. To evaluate the derivative at a specific point, substitute the coordinates of that point into the expression for $\frac{dy}{dx}$.  
> **Common Mistakes to Avoid**  
>
> - Forgetting to apply the Chain Rule when differentiating terms containing $y$. Every $y$-term must produce a factor of $\frac{dy}{dx}$.
>
> - Treating $y$ as a constant. Remember that $y$ is a function of $x$.
>
> - Errors in applying the Product Rule or Quotient Rule to terms involving both $x$ and $y$.
>
> - Algebraic mistakes when isolating $\frac{dy}{dx}$.

Implicit differentiation is an indispensable tool in calculus. It extends our ability to compute derivatives to a much broader class of curves and relations, including those that cannot be expressed as explicit functions. Beyond its computational utility, implicit differentiation reinforces the conceptual understanding that differentiation is fundamentally about rates of change, regardless of how the relationship between variables is expressed.

### Worked Examples

> [!QUESTION]
> Find $\frac{dy}{dx}$ for the following implicit equations:
>
> 1)  $2y^3 + 4x^2 - y = x^6$
>
> 2)  $7y^2 + \sin(3x) = 12 - y^4$
>
> 3)  $e^x - \sin(y) = x$
>
> 4)  $4x^2y^7 - 2x = x^5 + 4y^3$
>
> 5)  $\cos(x^2 + 2y) + xe^{y^2} = 1$
>
> 6)  $\tan(x^2y^4) = 3x + y^2$

> [!SOLUTION]
> 1)  $2y^3 + 4x^2 - y = x^6$
>
>     We differentiate both sides of the equation with respect to $x$, remembering to apply the Chain Rule to terms containing $y$.
>
>     $$\frac{d}{dx}[2y^3 + 4x^2 - y] = \frac{d}{dx}[x^6].$$
>
>     Differentiating term by term on the left side: $$\begin{aligned} \frac{d}{dx}[2y^3] &= 2 \cdot 3y^2 \cdot \frac{dy}{dx} = 6y^2\frac{dy}{dx},\\ \frac{d}{dx}[4x^2] &= 8x,\\ \frac{d}{dx}[-y] &= -\frac{dy}{dx}. \end{aligned}$$
>
>     On the right side: $$\frac{d}{dx}[x^6] = 6x^5.$$
>
>     Combining all terms: $$6y^2\frac{dy}{dx} + 8x - \frac{dy}{dx} = 6x^5.$$
>
>     Collecting terms containing $\frac{dy}{dx}$ on the left side: $$6y^2\frac{dy}{dx} - \frac{dy}{dx} = 6x^5 - 8x.$$
>
>     Factoring out $\frac{dy}{dx}$: $$(6y^2 - 1)\frac{dy}{dx} = 6x^5 - 8x.$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{6x^5 - 8x}{6y^2 - 1}.$$
>
>     We can factor the numerator: $$\frac{dy}{dx} = \frac{2x(3x^4 - 4)}{6y^2 - 1}.$$
>
> 2)  $7y^2 + \sin(3x) = 12 - y^4$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[7y^2 + \sin(3x)] = \frac{d}{dx}[12 - y^4].$$
>
>     On the left side: $$\begin{aligned} \frac{d}{dx}[7y^2] &= 7 \cdot 2y \cdot \frac{dy}{dx} = 14y\frac{dy}{dx},\\ \frac{d}{dx}[\sin(3x)] &= \cos(3x) \cdot 3 = 3\cos(3x). \end{aligned}$$
>
>     On the right side: $$\begin{aligned} \frac{d}{dx}[12] &= 0,\\ \frac{d}{dx}[-y^4] &= -4y^3\frac{dy}{dx}. \end{aligned}$$
>
>     Combining: $$14y\frac{dy}{dx} + 3\cos(3x) = -4y^3\frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$14y\frac{dy}{dx} + 4y^3\frac{dy}{dx} = -3\cos(3x).$$
>
>     Factoring: $$(14y + 4y^3)\frac{dy}{dx} = -3\cos(3x).$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{-3\cos(3x)}{14y + 4y^3}.$$
>
>     Factoring the denominator: $$\frac{dy}{dx} = \frac{-3\cos(3x)}{2y(7 + 2y^2)}.$$
>
> 3)  $e^x - \sin(y) = x$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[e^x - \sin(y)] = \frac{d}{dx}[x].$$
>
>     On the left side: $$\begin{aligned} \frac{d}{dx}[e^x] &= e^x,\\ \frac{d}{dx}[-\sin(y)] &= -\cos(y) \cdot \frac{dy}{dx}. \end{aligned}$$
>
>     On the right side: $$\frac{d}{dx}[x] = 1.$$
>
>     Combining: $$e^x - \cos(y)\frac{dy}{dx} = 1.$$
>
>     Isolating the term with $\frac{dy}{dx}$: $$-\cos(y)\frac{dy}{dx} = 1 - e^x.$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{1 - e^x}{-\cos(y)} = \frac{e^x - 1}{\cos(y)}.$$
>
> 4)  $4x^2y^7 - 2x = x^5 + 4y^3$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[4x^2y^7 - 2x] = \frac{d}{dx}[x^5 + 4y^3].$$
>
>     For the first term on the left, we use the Product Rule on $4x^2y^7$: $$\frac{d}{dx}[4x^2y^7] = 4\left[\frac{d}{dx}[x^2] \cdot y^7 + x^2 \cdot \frac{d}{dx}[y^7]\right].$$
>
>     We have: $$\begin{aligned} \frac{d}{dx}[x^2] &= 2x,\\ \frac{d}{dx}[y^7] &= 7y^6\frac{dy}{dx}. \end{aligned}$$
>
>     Therefore: $$\frac{d}{dx}[4x^2y^7] = 4[2x \cdot y^7 + x^2 \cdot 7y^6\frac{dy}{dx}] = 8xy^7 + 28x^2y^6\frac{dy}{dx}.$$
>
>     For the second term: $$\frac{d}{dx}[-2x] = -2.$$
>
>     On the right side: $$\begin{aligned} \frac{d}{dx}[x^5] &= 5x^4,\\ \frac{d}{dx}[4y^3] &= 12y^2\frac{dy}{dx}. \end{aligned}$$
>
>     Combining everything: $$8xy^7 + 28x^2y^6\frac{dy}{dx} - 2 = 5x^4 + 12y^2\frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$28x^2y^6\frac{dy}{dx} - 12y^2\frac{dy}{dx} = 5x^4 - 8xy^7 + 2.$$
>
>     Factoring: $$(28x^2y^6 - 12y^2)\frac{dy}{dx} = 5x^4 - 8xy^7 + 2.$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{5x^4 - 8xy^7 + 2}{28x^2y^6 - 12y^2}.$$
>
>     Factoring the denominator: $$\frac{dy}{dx} = \frac{5x^4 - 8xy^7 + 2}{4y^2(7x^2y^4 - 3)}.$$
>
> 5)  $\cos(x^2 + 2y) + xe^{y^2} = 1$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[\cos(x^2 + 2y) + xe^{y^2}] = \frac{d}{dx}[1].$$
>
>     For the first term, using the Chain Rule on $\cos(x^2 + 2y)$: $$\frac{d}{dx}[\cos(x^2 + 2y)] = -\sin(x^2 + 2y) \cdot \frac{d}{dx}[x^2 + 2y].$$
>
>     We have: $$\frac{d}{dx}[x^2 + 2y] = 2x + 2\frac{dy}{dx}.$$
>
>     Therefore: $$\frac{d}{dx}[\cos(x^2 + 2y)] = -\sin(x^2 + 2y)(2x + 2\frac{dy}{dx}).$$
>
>     For the second term, using the Product Rule on $xe^{y^2}$: $$\frac{d}{dx}[xe^{y^2}] = \frac{d}{dx}[x] \cdot e^{y^2} + x \cdot \frac{d}{dx}[e^{y^2}].$$
>
>     Using the Chain Rule on $e^{y^2}$: $$\frac{d}{dx}[e^{y^2}] = e^{y^2} \cdot 2y\frac{dy}{dx}.$$
>
>     Therefore: $$\frac{d}{dx}[xe^{y^2}] = e^{y^2} + x \cdot e^{y^2} \cdot 2y\frac{dy}{dx} = e^{y^2} + 2xye^{y^2}\frac{dy}{dx}.$$
>
>     On the right side: $$\frac{d}{dx}[1] = 0.$$
>
>     Combining everything: $$-\sin(x^2 + 2y)(2x + 2\frac{dy}{dx}) + e^{y^2} + 2xye^{y^2}\frac{dy}{dx} = 0.$$
>
>     Expanding: $$-2x\sin(x^2 + 2y) - 2\sin(x^2 + 2y)\frac{dy}{dx} + e^{y^2} + 2xye^{y^2}\frac{dy}{dx} = 0.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$-2\sin(x^2 + 2y)\frac{dy}{dx} + 2xye^{y^2}\frac{dy}{dx} = 2x\sin(x^2 + 2y) - e^{y^2}.$$
>
>     Factoring: $$[2xye^{y^2} - 2\sin(x^2 + 2y)]\frac{dy}{dx} = 2x\sin(x^2 + 2y) - e^{y^2}.$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{2x\sin(x^2 + 2y) - e^{y^2}}{2xye^{y^2} - 2\sin(x^2 + 2y)}.$$
>
>     Factoring 2 from denominator: $$\frac{dy}{dx} = \frac{2x\sin(x^2 + 2y) - e^{y^2}}{2[xye^{y^2} - \sin(x^2 + 2y)]}.$$
>
> 6)  $\tan(x^2y^4) = 3x + y^2$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[\tan(x^2y^4)] = \frac{d}{dx}[3x + y^2].$$
>
>     On the left side, using the Chain Rule: $$\frac{d}{dx}[\tan(x^2y^4)] = \sec^2(x^2y^4) \cdot \frac{d}{dx}[x^2y^4].$$
>
>     For $\frac{d}{dx}[x^2y^4]$, we use the Product Rule: $$\frac{d}{dx}[x^2y^4] = \frac{d}{dx}[x^2] \cdot y^4 + x^2 \cdot \frac{d}{dx}[y^4].$$
>
>     We have: $$\begin{aligned} \frac{d}{dx}[x^2] &= 2x,\\ \frac{d}{dx}[y^4] &= 4y^3\frac{dy}{dx}. \end{aligned}$$
>
>     Therefore: $$\frac{d}{dx}[x^2y^4] = 2xy^4 + 4x^2y^3\frac{dy}{dx}.$$
>
>     So: $$\frac{d}{dx}[\tan(x^2y^4)] = \sec^2(x^2y^4)\left(2xy^4 + 4x^2y^3\frac{dy}{dx}\right).$$
>
>     On the right side: $$\frac{d}{dx}[3x + y^2] = 3 + 2y\frac{dy}{dx}.$$
>
>     Combining: $$\sec^2(x^2y^4)\left(2xy^4 + 4x^2y^3\frac{dy}{dx}\right) = 3 + 2y\frac{dy}{dx}.$$
>
>     Expanding the left side: $$2xy^4\sec^2(x^2y^4) + 4x^2y^3\sec^2(x^2y^4)\frac{dy}{dx} = 3 + 2y\frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$4x^2y^3\sec^2(x^2y^4)\frac{dy}{dx} - 2y\frac{dy}{dx} = 3 - 2xy^4\sec^2(x^2y^4).$$
>
>     Factoring: $$[4x^2y^3\sec^2(x^2y^4) - 2y]\frac{dy}{dx} = 3 - 2xy^4\sec^2(x^2y^4).$$
>
>     Solving for $\frac{dy}{dx}$: $$\frac{dy}{dx} = \frac{3 - 2xy^4\sec^2(x^2y^4)}{4x^2y^3\sec^2(x^2y^4) - 2y}.$$
>
>     Factoring 2 from denominator: $$\frac{dy}{dx} = \frac{3 - 2xy^4\sec^2(x^2y^4)}{2[2x^2y^3\sec^2(x^2y^4) - y]}.$$

> [!QUESTION]
> Find $dy/dx$ by implicit differentiation:
>
> 1)  $x^2 + y^2 = 100$
>
> 2)  $x^3 + y^3 = 3xy^2$
>
> 3)  $x - 3(xy)^3 = x - 3$
>
> 4)  $\sqrt{xy} = 5x^2y + 1$
>
> 5)  $\dfrac{1}{\sqrt{x}} + \dfrac{1}{\sqrt{y}} = 1$
>
> 6)  $x^2 = \dfrac{x + y}{x - y}$
>
> 7)  $\sin(x^2y^2) = x$
>
> 8)  $\cos(xy) = 1 + \sin y$
>
> 9)  $\tan^3(xy^2 + y) = x$
>
> 10) $\dfrac{xy^3}{1 + \sec y} = 1 + y^4$

> [!SOLUTION]
> 1)  $x^2 + y^2 = 100$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[x^2 + y^2] = \frac{d}{dx}[100].$$
>
>     We have: $$\begin{aligned} \frac{d}{dx}[x^2] &= 2x,\\ \frac{d}{dx}[y^2] &= 2y\frac{dy}{dx},\\ \frac{d}{dx}[100] &= 0. \end{aligned}$$
>
>     Combining: $$2x + 2y\frac{dy}{dx} = 0.$$
>
>     Solving for $\frac{dy}{dx}$: $$2y\frac{dy}{dx} = -2x.$$
>
>     $$\frac{dy}{dx} = -\frac{2x}{2y} = -\frac{x}{y}.$$
>
> 2)  $x^3 + y^3 = 3xy^2$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[x^3 + y^3] = \frac{d}{dx}[3xy^2].$$
>
>     On the left side: $$\begin{aligned} \frac{d}{dx}[x^3] &= 3x^2,\\ \frac{d}{dx}[y^3] &= 3y^2\frac{dy}{dx}. \end{aligned}$$
>
>     On the right side, using the Product Rule on $3xy^2$: $$\frac{d}{dx}[3xy^2] = 3\left[y^2 + x \cdot 2y\frac{dy}{dx}\right] = 3y^2 + 6xy\frac{dy}{dx}.$$
>
>     Combining: $$3x^2 + 3y^2\frac{dy}{dx} = 3y^2 + 6xy\frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$3y^2\frac{dy}{dx} - 6xy\frac{dy}{dx} = 3y^2 - 3x^2.$$
>
>     Factoring: $$3(y^2 - 2xy)\frac{dy}{dx} = 3(y^2 - x^2).$$
>
>     $$\frac{dy}{dx} = \frac{y^2 - x^2}{y^2 - 2xy} = \frac{y^2 - x^2}{y(y - 2x)}.$$
>
> 3)  $x - 3(xy)^3 = x - 3$
>
>     First, simplify to $-3(xy)^3 = -3$, which gives $(xy)^3 = 1$.
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[(xy)^3] = \frac{d}{dx}[1].$$
>
>     Using the Chain Rule on the left: $$3(xy)^2 \cdot \frac{d}{dx}[xy] = 0.$$
>
>     Using the Product Rule on $xy$: $$\frac{d}{dx}[xy] = y + x\frac{dy}{dx}.$$
>
>     Therefore: $$3(xy)^2\left(y + x\frac{dy}{dx}\right) = 0.$$
>
>     Since $(xy)^2 \neq 0$ (as $xy = 1$), we have: $$y + x\frac{dy}{dx} = 0.$$
>
>     $$\frac{dy}{dx} = -\frac{y}{x}.$$
>
> 4)  $\sqrt{xy} = 5x^2y + 1$
>
>     Rewriting as $(xy)^{1/2} = 5x^2y + 1$, we differentiate both sides: $$\frac{d}{dx}[(xy)^{1/2}] = \frac{d}{dx}[5x^2y + 1].$$
>
>     On the left side, using the Chain Rule: $$\frac{1}{2}(xy)^{-1/2} \cdot \frac{d}{dx}[xy] = \frac{1}{2\sqrt{xy}}\left(y + x\frac{dy}{dx}\right).$$
>
>     On the right side, using the Product Rule on $5x^2y$: $$\frac{d}{dx}[5x^2y] = 5\left[2xy + x^2\frac{dy}{dx}\right] = 10xy + 5x^2\frac{dy}{dx}.$$
>
>     Combining: $$\frac{y + x\frac{dy}{dx}}{2\sqrt{xy}} = 10xy + 5x^2\frac{dy}{dx}.$$
>
>     Multiplying both sides by $2\sqrt{xy}$: $$y + x\frac{dy}{dx} = 2\sqrt{xy}\left(10xy + 5x^2\frac{dy}{dx}\right).$$
>
>     $$y + x\frac{dy}{dx} = 20xy\sqrt{xy} + 10x^2\sqrt{xy}\frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$x\frac{dy}{dx} - 10x^2\sqrt{xy}\frac{dy}{dx} = 20xy\sqrt{xy} - y.$$
>
>     Factoring: $$(x - 10x^2\sqrt{xy})\frac{dy}{dx} = 20xy\sqrt{xy} - y.$$
>
>     $$\frac{dy}{dx} = \frac{20xy\sqrt{xy} - y}{x - 10x^2\sqrt{xy}} = \frac{y(20x\sqrt{xy} - 1)}{x(1 - 10x\sqrt{xy})}.$$
>
> 5)  $\dfrac{1}{\sqrt{x}} + \dfrac{1}{\sqrt{y}} = 1$
>
>     Rewriting as $x^{-1/2} + y^{-1/2} = 1$, we differentiate: $$\frac{d}{dx}[x^{-1/2}] + \frac{d}{dx}[y^{-1/2}] = \frac{d}{dx}[1].$$
>
>     We have: $$\begin{aligned} \frac{d}{dx}[x^{-1/2}] &= -\frac{1}{2}x^{-3/2} = -\frac{1}{2x^{3/2}},\\ \frac{d}{dx}[y^{-1/2}] &= -\frac{1}{2}y^{-3/2}\frac{dy}{dx} = -\frac{1}{2y^{3/2}}\frac{dy}{dx}. \end{aligned}$$
>
>     Combining: $$-\frac{1}{2x^{3/2}} - \frac{1}{2y^{3/2}}\frac{dy}{dx} = 0.$$
>
>     Solving for $\frac{dy}{dx}$: $$-\frac{1}{2y^{3/2}}\frac{dy}{dx} = \frac{1}{2x^{3/2}}.$$
>
>     $$\frac{dy}{dx} = -\frac{y^{3/2}}{x^{3/2}} = -\left(\frac{y}{x}\right)^{3/2}.$$
>
> 6)  $x^2 = \dfrac{x + y}{x - y}$
>
>     We’ll use the Quotient Rule after differentiating both sides: $$\frac{d}{dx}[x^2] = \frac{d}{dx}\left[\frac{x + y}{x - y}\right].$$
>
>     On the left: $$\frac{d}{dx}[x^2] = 2x.$$
>
>     On the right, using the Quotient Rule: $$\frac{d}{dx}\left[\frac{x + y}{x - y}\right] = \frac{(x - y)\frac{d}{dx}[x + y] - (x + y)\frac{d}{dx}[x - y]}{(x - y)^2}.$$
>
>     We have: $$\begin{aligned} \frac{d}{dx}[x + y] &= 1 + \frac{dy}{dx},\\ \frac{d}{dx}[x - y] &= 1 - \frac{dy}{dx}. \end{aligned}$$
>
>     Therefore: $$2x = \frac{(x - y)(1 + \frac{dy}{dx}) - (x + y)(1 - \frac{dy}{dx})}{(x - y)^2}.$$
>
>     Expanding the numerator: $$(x - y)(1 + \frac{dy}{dx}) - (x + y)(1 - \frac{dy}{dx}) = x - y + (x - y)\frac{dy}{dx} - x - y + (x + y)\frac{dy}{dx}.$$
>
>     $$= -2y + (x - y + x + y)\frac{dy}{dx} = -2y + 2x\frac{dy}{dx}.$$
>
>     So: $$2x = \frac{-2y + 2x\frac{dy}{dx}}{(x - y)^2}.$$
>
>     Multiplying both sides by $(x - y)^2$: $$2x(x - y)^2 = -2y + 2x\frac{dy}{dx}.$$
>
>     Solving for $\frac{dy}{dx}$: $$2x\frac{dy}{dx} = 2x(x - y)^2 + 2y.$$
>
>     $$\frac{dy}{dx} = \frac{2x(x - y)^2 + 2y}{2x} = (x - y)^2 + \frac{y}{x}.$$
>
> 7)  $\sin(x^2y^2) = x$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[\sin(x^2y^2)] = \frac{d}{dx}[x].$$
>
>     Using the Chain Rule on the left: $$\cos(x^2y^2) \cdot \frac{d}{dx}[x^2y^2] = 1.$$
>
>     For $\frac{d}{dx}[x^2y^2]$, using the Product Rule: $$\frac{d}{dx}[x^2y^2] = 2xy^2 + x^2 \cdot 2y\frac{dy}{dx} = 2xy^2 + 2x^2y\frac{dy}{dx}.$$
>
>     Therefore: $$\cos(x^2y^2)\left(2xy^2 + 2x^2y\frac{dy}{dx}\right) = 1.$$
>
>     Expanding: $$2xy^2\cos(x^2y^2) + 2x^2y\cos(x^2y^2)\frac{dy}{dx} = 1.$$
>
>     Solving for $\frac{dy}{dx}$: $$2x^2y\cos(x^2y^2)\frac{dy}{dx} = 1 - 2xy^2\cos(x^2y^2).$$
>
>     $$\frac{dy}{dx} = \frac{1 - 2xy^2\cos(x^2y^2)}{2x^2y\cos(x^2y^2)}.$$
>
> 8)  $\cos(xy) = 1 + \sin y$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[\cos(xy)] = \frac{d}{dx}[1 + \sin y].$$
>
>     On the left, using the Chain Rule: $$-\sin(xy) \cdot \frac{d}{dx}[xy] = -\sin(xy)\left(y + x\frac{dy}{dx}\right).$$
>
>     On the right: $$\frac{d}{dx}[\sin y] = \cos y \cdot \frac{dy}{dx}.$$
>
>     Combining: $$-\sin(xy)\left(y + x\frac{dy}{dx}\right) = \cos y \cdot \frac{dy}{dx}.$$
>
>     Expanding: $$-y\sin(xy) - x\sin(xy)\frac{dy}{dx} = \cos y \cdot \frac{dy}{dx}.$$
>
>     Collecting terms with $\frac{dy}{dx}$: $$-x\sin(xy)\frac{dy}{dx} - \cos y \cdot \frac{dy}{dx} = y\sin(xy).$$
>
>     Factoring: $$[-x\sin(xy) - \cos y]\frac{dy}{dx} = y\sin(xy).$$
>
>     $$\frac{dy}{dx} = \frac{y\sin(xy)}{-x\sin(xy) - \cos y} = \frac{-y\sin(xy)}{x\sin(xy) + \cos y}.$$
>
> 9)  $\tan^3(xy^2 + y) = x$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}[\tan^3(xy^2 + y)] = \frac{d}{dx}[x].$$
>
>     Using the Chain Rule on the left: $$3\tan^2(xy^2 + y) \cdot \sec^2(xy^2 + y) \cdot \frac{d}{dx}[xy^2 + y] = 1.$$
>
>     For $\frac{d}{dx}[xy^2 + y]$, using the Product Rule: $$\frac{d}{dx}[xy^2] + \frac{d}{dx}[y] = y^2 + x \cdot 2y\frac{dy}{dx} + \frac{dy}{dx} = y^2 + 2xy\frac{dy}{dx} + \frac{dy}{dx}.$$
>
>     $$= y^2 + (2xy + 1)\frac{dy}{dx}.$$
>
>     Therefore: $$3\tan^2(xy^2 + y)\sec^2(xy^2 + y)\left[y^2 + (2xy + 1)\frac{dy}{dx}\right] = 1.$$
>
>     Let $k = 3\tan^2(xy^2 + y)\sec^2(xy^2 + y)$ for simplicity: $$k\left[y^2 + (2xy + 1)\frac{dy}{dx}\right] = 1.$$
>
>     $$ky^2 + k(2xy + 1)\frac{dy}{dx} = 1.$$
>
>     $$\frac{dy}{dx} = \frac{1 - ky^2}{k(2xy + 1)}.$$
>
>     Substituting back: $$\frac{dy}{dx} = \frac{1 - 3y^2\tan^2(xy^2 + y)\sec^2(xy^2 + y)}{3(2xy + 1)\tan^2(xy^2 + y)\sec^2(xy^2 + y)}.$$
>
> 10) $\dfrac{xy^3}{1 + \sec y} = 1 + y^4$
>
>     Differentiating both sides with respect to $x$: $$\frac{d}{dx}\left[\frac{xy^3}{1 + \sec y}\right] = \frac{d}{dx}[1 + y^4].$$
>
>     On the left, using the Quotient Rule: $$\frac{(1 + \sec y)\frac{d}{dx}[xy^3] - xy^3\frac{d}{dx}[1 + \sec y]}{(1 + \sec y)^2}.$$
>
>     For $\frac{d}{dx}[xy^3]$, using the Product Rule: $$\frac{d}{dx}[xy^3] = y^3 + 3xy^2\frac{dy}{dx}.$$
>
>     For $\frac{d}{dx}[1 + \sec y]$: $$\frac{d}{dx}[\sec y] = \sec y \tan y \cdot \frac{dy}{dx}.$$
>
>     On the right: $$\frac{d}{dx}[1 + y^4] = 4y^3\frac{dy}{dx}.$$
>
>     Combining: $$\frac{(1 + \sec y)(y^3 + 3xy^2\frac{dy}{dx}) - xy^3\sec y \tan y \cdot \frac{dy}{dx}}{(1 + \sec y)^2} = 4y^3\frac{dy}{dx}.$$
>
>     This leads to a complex equation. Multiplying both sides by $(1 + \sec y)^2$: $$(1 + \sec y)(y^3 + 3xy^2\frac{dy}{dx}) - xy^3\sec y \tan y \cdot \frac{dy}{dx} = 4y^3(1 + \sec y)^2\frac{dy}{dx}.$$
>
>     Expanding and collecting terms with $\frac{dy}{dx}$ yields: $$\frac{dy}{dx} = \frac{y^3(1 + \sec y)}{4y^3(1 + \sec y)^2 - 3xy^2(1 + \sec y) + xy^3\sec y \tan y}.$$

