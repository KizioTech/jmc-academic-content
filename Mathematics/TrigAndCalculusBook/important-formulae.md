---
id: mathematics.calculus.important-formulae
title: Important Formulae
subject: mathematics
topic: calculus
resource_type: reference
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: A reference sheet of the important trigonometric and calculus formulae used in the book.
order: 27
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
---

*This note is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Fundamental Trigonometric Identities

### Pythagorean Identities

$$\begin{aligned}
    &\sin^2\theta + \cos^2\theta = 1\\
    &1 + \tan^2\theta = \sec^2\theta\\
    &1 + \cot^2\theta = \csc^2\theta
\end{aligned}$$

### Reciprocal and Quotient Identities

$$\begin{aligned}
    &\csc\theta = \frac{1}{\sin\theta} \qquad
    \sec\theta = \frac{1}{\cos\theta} \qquad
    \cot\theta = \frac{1}{\tan\theta}\\[6pt]
    &\tan\theta = \frac{\sin\theta}{\cos\theta} \qquad
    \cot\theta = \frac{\cos\theta}{\sin\theta}
\end{aligned}$$

### Cofunction and Symmetry Identities

$$\begin{aligned}
    &\sin\!\left(\tfrac{\pi}{2}-\theta\right)=\cos\theta \qquad
    \cos\!\left(\tfrac{\pi}{2}-\theta\right)=\sin\theta \qquad
    \tan\!\left(\tfrac{\pi}{2}-\theta\right)=\cot\theta\\[4pt]
    &\sin(-\theta)=-\sin\theta \qquad
    \cos(-\theta)=\cos\theta \qquad
    \tan(-\theta)=-\tan\theta\\[4pt]
    &\sin(\pi-\theta)=\sin\theta \qquad
    \cos(\pi-\theta)=-\cos\theta \qquad
    \tan(\pi-\theta)=-\tan\theta\\[4pt]
    &\sin(\pi+\theta)=-\sin\theta \qquad
    \cos(\pi+\theta)=-\cos\theta \qquad
    \tan(\pi+\theta)=\tan\theta
\end{aligned}$$

## Compound Angle Formulae

### Sum and Difference Equations

$$\begin{aligned}
    &\sin(\alpha+\beta)=\sin\alpha\cos\beta+\cos\alpha\sin\beta\\
    &\cos(\alpha+\beta)=\cos\alpha\cos\beta-\sin\alpha\sin\beta\\
    &\tan(\alpha+\beta)=\frac{\tan\alpha+\tan\beta}{1-\tan\alpha\tan\beta}\\[4pt]
    &\sin(\alpha-\beta)=\sin\alpha\cos\beta-\cos\alpha\sin\beta\\
    &\cos(\alpha-\beta)=\cos\alpha\cos\beta+\sin\alpha\sin\beta\\
    &\tan(\alpha-\beta)=\frac{\tan\alpha-\tan\beta}{1+\tan\alpha\tan\beta}
\end{aligned}$$

### Double and Half Angle Formulae

$$\begin{aligned}
    &\sin 2\alpha = 2\sin\alpha\cos\alpha\\
    &\cos 2\alpha = \cos^2\alpha - \sin^2\alpha\\
    &\cos 2\alpha = 1 - 2\sin^2\alpha\\
    &\cos 2\alpha = 2\cos^2\alpha - 1\\
    &\tan 2\alpha = \frac{2\tan\alpha}{1-\tan^2\alpha}\\[6pt]
    &\sin\frac{\alpha}{2} = \pm\sqrt{\frac{1-\cos\alpha}{2}}\\
    &\cos\frac{\alpha}{2} = \pm\sqrt{\frac{1+\cos\alpha}{2}}\\
    &\tan\frac{\alpha}{2} = \pm\sqrt{\frac{1-\cos\alpha}{1+\cos\alpha}}
    = \frac{\sin\alpha}{1+\cos\alpha}
    = \frac{1-\cos\alpha}{\sin\alpha}
\end{aligned}$$

### Power-Reducing Formulae

$$\begin{aligned}
    &\sin^2\alpha = \frac{1-\cos 2\alpha}{2}\\
    &\cos^2\alpha = \frac{1+\cos 2\alpha}{2}\\
    &\tan^2\alpha = \frac{1-\cos 2\alpha}{1+\cos 2\alpha}
\end{aligned}$$

### Product-to-Sum and Sum-to-Product Formulae

$$\begin{aligned}
    &\sin\alpha\cos\beta = \frac{\sin(\alpha+\beta)+\sin(\alpha-\beta)}{2}\\
    &\cos\alpha\sin\beta = \frac{\sin(\alpha+\beta)-\sin(\alpha-\beta)}{2}\\
    &\cos\alpha\cos\beta = \frac{\cos(\alpha+\beta)+\cos(\alpha-\beta)}{2}\\
    &\sin\alpha\sin\beta = \frac{\cos(\alpha-\beta)-\cos(\alpha+\beta)}{2}\\[6pt]
    &\sin u + \sin v = 2\sin\!\left(\frac{u+v}{2}\right)\cos\!\left(\frac{u-v}{2}\right)\\
    &\sin u - \sin v = 2\cos\!\left(\frac{u+v}{2}\right)\sin\!\left(\frac{u-v}{2}\right)\\
    &\cos u + \cos v = 2\cos\!\left(\frac{u+v}{2}\right)\cos\!\left(\frac{u-v}{2}\right)\\
    &\cos u - \cos v = -2\sin\!\left(\frac{u+v}{2}\right)\sin\!\left(\frac{u-v}{2}\right)
\end{aligned}$$

## Hyperbolic Functions

### Definitions

$$\begin{aligned}
    &\sinh x = \frac{e^x - e^{-x}}{2} \qquad
    \cosh x = \frac{e^x + e^{-x}}{2} \qquad
    \tanh x = \frac{\sinh x}{\cosh x} = \frac{e^x - e^{-x}}{e^x + e^{-x}}\\[6pt]
    &\csch x = \frac{1}{\sinh x} \qquad
    \sech x = \frac{1}{\cosh x} \qquad
    \coth x = \frac{\cosh x}{\sinh x}
\end{aligned}$$

### Hyperbolic Identities

$$\begin{aligned}
    &\cosh^2 x - \sinh^2 x = 1\\
    &1 - \tanh^2 x = \sech^2 x\\
    &\coth^2 x - 1 = \csch^2 x\\
    &\sinh(x \pm y) = \sinh x \cosh y \pm \cosh x \sinh y\\
    &\cosh(x \pm y) = \cosh x \cosh y \pm \sinh x \sinh y\\
    &\tanh(x \pm y) = \frac{\tanh x \pm \tanh y}{1 \pm \tanh x \tanh y}\\
    &\sinh 2x = 2\sinh x \cosh x\\
    &\cosh 2x = \cosh^2 x + \sinh^2 x = 2\cosh^2 x - 1 = 1 + 2\sinh^2 x\\
    &\tanh 2x = \frac{2\tanh x}{1 + \tanh^2 x}
\end{aligned}$$

### Inverse Hyperbolic Functions (Logarithmic Forms)

$$\begin{aligned}
    &\sinh^{-1} x = \ln\!\left(x + \sqrt{x^2+1}\right), \quad x \in \mathbb{R}\\[4pt]
    &\cosh^{-1} x = \ln\!\left(x + \sqrt{x^2-1}\right), \quad x \geq 1\\[4pt]
    &\tanh^{-1} x = \frac{1}{2}\ln\!\left(\frac{1+x}{1-x}\right), \quad |x| < 1\\[4pt]
    &\coth^{-1} x = \frac{1}{2}\ln\!\left(\frac{x+1}{x-1}\right), \quad |x| > 1\\[4pt]
    &\sech^{-1} x = \ln\!\left(\frac{1+\sqrt{1-x^2}}{x}\right), \quad 0 < x \leq 1\\[4pt]
    &\csch^{-1} x = \ln\!\left(\frac{1}{x}+\frac{\sqrt{1+x^2}}{|x|}\right), \quad x \neq 0
\end{aligned}$$

### Derivatives of Hyperbolic Functions

$$\begin{aligned}
    &\frac{d}{dx}\bigl[\sinh x\bigr] = \cosh x\\[4pt]
    &\frac{d}{dx}\bigl[\cosh x\bigr] = \sinh x\\[4pt]
    &\frac{d}{dx}\bigl[\tanh x\bigr] = \sech^2 x\\[4pt]
    &\frac{d}{dx}\bigl[\coth x\bigr] = -\csch^2 x\\[4pt]
    &\frac{d}{dx}\bigl[\sech x\bigr] = -\sech x\tanh x\\[4pt]
    &\frac{d}{dx}\bigl[\csch x\bigr] = -\csch x\coth x
\end{aligned}$$

### Derivatives of Inverse Hyperbolic Functions

$$\begin{aligned}
    &\frac{d}{dx}\bigl[\sinh^{-1} x\bigr] = \frac{1}{\sqrt{x^2+1}}\\[6pt]
    &\frac{d}{dx}\bigl[\cosh^{-1} x\bigr] = \frac{1}{\sqrt{x^2-1}}, \quad x > 1\\[6pt]
    &\frac{d}{dx}\bigl[\tanh^{-1} x\bigr] = \frac{1}{1-x^2}, \quad |x| < 1\\[6pt]
    &\frac{d}{dx}\bigl[\coth^{-1} x\bigr] = \frac{1}{1-x^2}, \quad |x| > 1\\[6pt]
    &\frac{d}{dx}\bigl[\sech^{-1} x\bigr] = \frac{-1}{x\sqrt{1-x^2}}, \quad 0 < x < 1\\[6pt]
    &\frac{d}{dx}\bigl[\csch^{-1} x\bigr] = \frac{-1}{|x|\sqrt{1+x^2}}, \quad x \neq 0
\end{aligned}$$

### Integrals of Hyperbolic Functions

$$\begin{aligned}
    &\int \sinh x\,dx = \cosh x + C\\[4pt]
    &\int \cosh x\,dx = \sinh x + C\\[4pt]
    &\int \tanh x\,dx = \ln|\cosh x| + C\\[4pt]
    &\int \coth x\,dx = \ln|\sinh x| + C\\[4pt]
    &\int \sech x\,dx = \arctan(\sinh x) + C\\[4pt]
    &\int \csch x\,dx = \ln\!\left|\tanh\frac{x}{2}\right| + C\\[4pt]
    &\int \sech^2 x\,dx = \tanh x + C\\[4pt]
    &\int \csch^2 x\,dx = -\coth x + C\\[4pt]
    &\int \sech x\tanh x\,dx = -\sech x + C\\[4pt]
    &\int \csch x\coth x\,dx = -\csch x + C
\end{aligned}$$

### Integrals Yielding Inverse Hyperbolic Functions

$$\begin{aligned}
    &\int \frac{1}{\sqrt{x^2+a^2}}\,dx = \sinh^{-1}\!\left(\frac{x}{a}\right) + C
    = \ln\!\left(x+\sqrt{x^2+a^2}\right)+C\\[6pt]
    &\int \frac{1}{\sqrt{x^2-a^2}}\,dx = \cosh^{-1}\!\left(\frac{x}{a}\right) + C
    = \ln\!\left(x+\sqrt{x^2-a^2}\right)+C, \quad x>a>0\\[6pt]
    &\int \frac{1}{a^2-x^2}\,dx = \frac{1}{a}\tanh^{-1}\!\left(\frac{x}{a}\right)+C
    = \frac{1}{2a}\ln\!\left|\frac{a+x}{a-x}\right|+C, \quad |x|
\end{aligned}$$

## Important Limits

### Limits of Trigonometric Functions

$$\begin{aligned}
    &\lim_{x \to 0}\frac{\sin x}{x} = 1\\[4pt]
    &\lim_{x \to 0}\frac{1-\cos x}{x} = 0\\[4pt]
    &\lim_{x \to 0}\frac{\tan x}{x} = 1\\[4pt]
    &\lim_{x \to 0}\frac{\sin ax}{bx} = \frac{a}{b}, \quad b\neq 0\\[4pt]
    &\lim_{x \to 0}\frac{\sin ax}{\sin bx} = \frac{a}{b}, \quad b\neq 0\\[4pt]
    &\lim_{x \to 0}\frac{1-\cos x}{x^2} = \frac{1}{2}
\end{aligned}$$

### Other Standard Limits

$$\begin{aligned}
    &\lim_{x \to \infty}\left(1+\frac{1}{x}\right)^{x} = e\\[4pt]
    &\lim_{x \to 0}\left(1+x\right)^{1/x} = e\\[4pt]
    &\lim_{x \to 0}\frac{e^x - 1}{x} = 1\\[4pt]
    &\lim_{x \to 0}\frac{\ln(1+x)}{x} = 1\\[4pt]
    &\lim_{x \to 0}\frac{a^x - 1}{x} = \ln a, \quad a>0
\end{aligned}$$

## Differentiation Formulae

### Basic Rules

$$\begin{aligned}
    &\frac{d}{dx}\bigl[c\bigr] = 0\\[4pt]
    &\frac{d}{dx}\bigl[x^n\bigr] = nx^{n-1}\\[4pt]
    &\frac{d}{dx}\bigl[cf(x)\bigr] = c\,f'(x)\\[4pt]
    &\frac{d}{dx}\bigl[f(x)\pm g(x)\bigr] = f'(x)\pm g'(x)
    \quad\textit{(Sum/Difference Rule)}\\[4pt]
    &\frac{d}{dx}\bigl[f(x)\,g(x)\bigr] = f'(x)\,g(x)+f(x)\,g'(x)
    \quad\textit{(Product Rule)}\\[4pt]
    &\frac{d}{dx}\!\left[\frac{f(x)}{g(x)}\right]
    = \frac{f'(x)\,g(x)-f(x)\,g'(x)}{\bigl[g(x)\bigr]^2}
    \quad\textit{(Quotient Rule)}\\[4pt]
    &\frac{d}{dx}\bigl[f(g(x))\bigr] = f'(g(x))\cdot g'(x)
    \quad\textit{(Chain Rule)}
\end{aligned}$$

### Derivatives of Trigonometric Functions

$$\begin{aligned}
    &\frac{d}{dx}\bigl[\sin x\bigr] = \cos x\\[4pt]
    &\frac{d}{dx}\bigl[\cos x\bigr] = -\sin x\\[4pt]
    &\frac{d}{dx}\bigl[\tan x\bigr] = \sec^2 x\\[4pt]
    &\frac{d}{dx}\bigl[\cot x\bigr] = -\csc^2 x\\[4pt]
    &\frac{d}{dx}\bigl[\sec x\bigr] = \sec x\tan x\\[4pt]
    &\frac{d}{dx}\bigl[\csc x\bigr] = -\csc x\cot x
\end{aligned}$$

### Derivatives of Inverse Trigonometric Functions

$$\begin{aligned}
    &\frac{d}{dx}\bigl[\arcsin x\bigr] = \frac{1}{\sqrt{1-x^2}}\\[6pt]
    &\frac{d}{dx}\bigl[\arccos x\bigr] = \frac{-1}{\sqrt{1-x^2}}\\[6pt]
    &\frac{d}{dx}\bigl[\arctan x\bigr] = \frac{1}{1+x^2}\\[6pt]
    &\frac{d}{dx}\bigl[\mathrm{arccot}\,x\bigr] = \frac{-1}{1+x^2}\\[6pt]
    &\frac{d}{dx}\bigl[\mathrm{arcsec}\,x\bigr] = \frac{1}{|x|\sqrt{x^2-1}}\\[6pt]
    &\frac{d}{dx}\bigl[\mathrm{arccsc}\,x\bigr] = \frac{-1}{|x|\sqrt{x^2-1}}
\end{aligned}$$

### Derivatives of Exponential and Logarithmic Functions

$$\begin{aligned}
    &\frac{d}{dx}\bigl[e^x\bigr] = e^x\\[4pt]
    &\frac{d}{dx}\bigl[a^x\bigr] = a^x\ln a\\[4pt]
    &\frac{d}{dx}\bigl[\ln x\bigr] = \frac{1}{x}\\[4pt]
    &\frac{d}{dx}\bigl[\log_a x\bigr] = \frac{1}{x\ln a}
\end{aligned}$$

## Integration Formulae

### Basic Rules

$$\begin{aligned}
    &\int c\,f(x)\,dx = c\int f(x)\,dx\\[4pt]
    &\int \bigl[f(x)\pm g(x)\bigr]\,dx = \int f(x)\,dx \pm \int g(x)\,dx\\[4pt]
    &\int x^n\,dx = \frac{x^{n+1}}{n+1}+C, \quad n\neq -1\\[4pt]
    &\int \frac{1}{x}\,dx = \ln|x|+C\\[4pt]
    &\int e^x\,dx = e^x+C\\[4pt]
    &\int a^x\,dx = \frac{a^x}{\ln a}+C, \quad a>0,\; a\neq 1
\end{aligned}$$

### Integrals of Trigonometric Functions

$$\begin{aligned}
    &\int \sin x\,dx = -\cos x+C\\[4pt]
    &\int \cos x\,dx = \sin x+C\\[4pt]
    &\int \tan x\,dx = \ln|\sec x|+C = -\ln|\cos x|+C\\[4pt]
    &\int \cot x\,dx = \ln|\sin x|+C\\[4pt]
    &\int \sec x\,dx = \ln|\sec x+\tan x|+C\\[4pt]
    &\int \csc x\,dx = \ln|\csc x-\cot x|+C\\[4pt]
    &\int \sec^2 x\,dx = \tan x+C\\[4pt]
    &\int \csc^2 x\,dx = -\cot x+C\\[4pt]
    &\int \sec x\tan x\,dx = \sec x+C\\[4pt]
    &\int \csc x\cot x\,dx = -\csc x+C
\end{aligned}$$

### Integrals Involving Inverse Trigonometric Functions

$$\begin{aligned}
    &\int \frac{1}{\sqrt{a^2-x^2}}\,dx = \arcsin\!\left(\frac{x}{a}\right)+C\\[6pt]
    &\int \frac{1}{a^2+x^2}\,dx = \frac{1}{a}\arctan\!\left(\frac{x}{a}\right)+C\\[6pt]
    &\int \frac{1}{x\sqrt{x^2-a^2}}\,dx
    = \frac{1}{a}\,\mathrm{arcsec}\!\left(\frac{x}{a}\right)+C
\end{aligned}$$

### Standard Trigonometric Substitutions

| Expression       | Substitution    | Identity Used                 |
|:-----------------|:----------------|:------------------------------|
| $\sqrt{a^2-x^2}$ | $x=a\sin\theta$ | $1-\sin^2\theta=\cos^2\theta$ |
| $\sqrt{a^2+x^2}$ | $x=a\tan\theta$ | $1+\tan^2\theta=\sec^2\theta$ |
| $\sqrt{x^2-a^2}$ | $x=a\sec\theta$ | $\sec^2\theta-1=\tan^2\theta$ |

### Integration by Parts

$$\int u\,dv = uv - \int v\,du$$ A useful mnemonic for choosing $u$ in order of priority: **LIATE** — Logarithmic, Inverse trig, Algebraic, Trigonometric, Exponential.

## Improper Integrals

### Definitions

An integral is *improper* when one or both limits are infinite, or when the integrand has a vertical asymptote inside (or at an endpoint of) the interval of integration.

**Infinite Limits:** $$\begin{aligned}
    &\int_{a}^{\infty} f(x)\,dx
    = \lim_{t \to \infty}\int_{a}^{t} f(x)\,dx\\[6pt]
    &\int_{-\infty}^{b} f(x)\,dx
    = \lim_{t \to -\infty}\int_{t}^{b} f(x)\,dx\\[6pt]
    &\int_{-\infty}^{\infty} f(x)\,dx
    = \int_{-\infty}^{c} f(x)\,dx + \int_{c}^{\infty} f(x)\,dx,
    \quad c \in \mathbb{R}
\end{aligned}$$

**Discontinuous Integrand:** $$\begin{aligned}
    &\text{If } f \text{ is discontinuous at } b:\quad
    \int_{a}^{b} f(x)\,dx = \lim_{t \to b^{-}}\int_{a}^{t} f(x)\,dx\\[6pt]
    &\text{If } f \text{ is discontinuous at } a:\quad
    \int_{a}^{b} f(x)\,dx = \lim_{t \to a^{+}}\int_{t}^{b} f(x)\,dx\\[6pt]
    &\text{If } f \text{ is discontinuous at } c \in (a,b):\quad
    \int_{a}^{b} f(x)\,dx
    = \int_{a}^{c} f(x)\,dx + \int_{c}^{b} f(x)\,dx
\end{aligned}$$ The integral **converges** if the limit exists and is finite; otherwise it **diverges**.

### Convergence Tests

$$\begin{aligned}
    &\textbf{$p$-integral test:}\quad
    \int_{1}^{\infty}\frac{1}{x^p}\,dx \;
    \begin{cases}\text{converges} & p > 1\\ \text{diverges} & p \leq 1\end{cases}\\[8pt]
    &\textbf{Comparison test:}\quad
    0 \leq f(x) \leq g(x) \Rightarrow
    \begin{cases}
        \int g\,dx \text{ converges} \Rightarrow \int f\,dx \text{ converges}\\
        \int f\,dx \text{ diverges} \Rightarrow \int g\,dx \text{ diverges}
    \end{cases}\\[8pt]
    &\textbf{Limit comparison test:}\quad
    \lim_{x \to \infty}\frac{f(x)}{g(x)} = L,\; 0 < L < \infty
    \Rightarrow \int f \text{ and } \int g \text{ behave alike}
\end{aligned}$$

## Numerical Integration

Let $f$ be continuous on $[a,b]$, with $h = \dfrac{b-a}{n}$ and nodes $x_i = a + ih$ for $i = 0, 1, \ldots, n$.

### Midpoint Rule

$$\int_{a}^{b} f(x)\,dx \approx M_n
= h\sum_{i=1}^{n} f\!\left(\frac{x_{i-1}+x_i}{2}\right)
= h\Bigl[f(\bar x_1)+f(\bar x_2)+\cdots+f(\bar x_n)\Bigr]$$ *Error bound:* $\displaystyle|E_M| \leq \frac{K(b-a)^3}{24n^2}$, where $|f''(x)| \leq K$ on $[a,b]$.

### Trapezoidal Rule

$$\int_{a}^{b} f(x)\,dx \approx T_n
= \frac{h}{2}\Bigl[f(x_0)+2f(x_1)+2f(x_2)+\cdots+2f(x_{n-1})+f(x_n)\Bigr]$$ *Error bound:* $\displaystyle|E_T| \leq \frac{K(b-a)^3}{12n^2}$, where $|f''(x)| \leq K$ on $[a,b]$.

### Simpson’s Rule ($n$ must be even)

$$\int_{a}^{b} f(x)\,dx \approx S_n
= \frac{h}{3}\Bigl[f(x_0)+4f(x_1)+2f(x_2)+4f(x_3)+\cdots
+2f(x_{n-2})+4f(x_{n-1})+f(x_n)\Bigr]$$ The coefficient pattern is $1,\,4,\,2,\,4,\,2,\,\ldots,\,4,\,1$.  
*Error bound:* $\displaystyle|E_S| \leq \frac{K(b-a)^5}{180n^4}$, where $|f^{(4)}(x)| \leq K$ on $[a,b]$.

### Simpson’s Three-Eighths Rule ($n$ divisible by 3)

$$\int_{a}^{b} f(x)\,dx \approx
\frac{3h}{8}\Bigl[f(x_0)+3f(x_1)+3f(x_2)+2f(x_3)+3f(x_4)+\cdots
+3f(x_{n-1})+f(x_n)\Bigr]$$

### Comparison of Methods

| Method      | Order of Error |        Error Bound         |
|:------------|:--------------:|:--------------------------:|
| Midpoint    |    $O(h^2)$    | $\dfrac{K(b-a)^3}{24n^2}$  |
| Trapezoidal |    $O(h^2)$    | $\dfrac{K(b-a)^3}{12n^2}$  |
| Simpson’s   |    $O(h^4)$    | $\dfrac{K(b-a)^5}{180n^4}$ |

## Applications of Differentiation

### L’Hôpital’s Rule

If $\displaystyle\lim_{x\to a}\frac{f(x)}{g(x)}$ yields $\tfrac{0}{0}$ or $\tfrac{\infty}{\infty}$, then $$\lim_{x \to a}\frac{f(x)}{g(x)} = \lim_{x \to a}\frac{f'(x)}{g'(x)},$$ provided the right-hand limit exists (or is $\pm\infty$).

### Related Rates

Given a relationship $F(x, y, t) = 0$, differentiate implicitly with respect to $t$ and substitute known rates $\dfrac{dx}{dt}$, $\dfrac{dy}{dt}$.

### Optimisation

To find the absolute extrema of $f$ on $[a,b]$:

1.  Find all critical numbers where $f'(c)=0$ or $f'(c)$ does not exist.

2.  Evaluate $f$ at each critical number and at the endpoints $a$, $b$.

3.  The largest value is the absolute maximum; the smallest is the absolute minimum.

### Concavity and Inflection Points

$$\begin{aligned}
    &f''(x) > 0 \Rightarrow f \text{ is concave up on that interval}\\
    &f''(x) < 0 \Rightarrow f \text{ is concave down on that interval}\\
    &f''(c) = 0 \text{ and sign of } f'' \text{ changes at } c
    \Rightarrow (c,f(c)) \text{ is an inflection point}
\end{aligned}$$

### Second Derivative Test

Let $f'(c)=0$. Then: $$\begin{cases}
    f''(c)>0 & \Rightarrow c \text{ is a local minimum}\\
    f''(c)<0 & \Rightarrow c \text{ is a local maximum}\\
    f''(c)=0 & \Rightarrow \text{test is inconclusive}
\end{cases}$$

## Applications of Integration

### Area Between Curves

$$A = \int_{a}^{b}\bigl|f(x)-g(x)\bigr|\,dx
= \int_{a}^{b}\bigl[f(x)-g(x)\bigr]\,dx
\quad\text{when } f(x)\geq g(x) \text{ on } [a,b]$$ For curves given as functions of $y$: $$A = \int_{c}^{d}\bigl[r(y)-l(y)\bigr]\,dy
\quad\text{where } r(y)\geq l(y)$$

### Volume of Solids of Revolution

**Disk/Washer Method** (rotation about the $x$-axis): $$V = \pi\int_{a}^{b}\bigl[f(x)\bigr]^2\,dx
\qquad\text{(disk)}$$ $$V = \pi\int_{a}^{b}\Bigl(\bigl[f(x)\bigr]^2 - \bigl[g(x)\bigr]^2\Bigr)\,dx
\qquad\text{(washer, } f(x)\geq g(x)\geq 0\text{)}$$

**Shell Method** (rotation about the $y$-axis): $$V = 2\pi\int_{a}^{b} x\,f(x)\,dx, \quad a \geq 0$$

### Arc Length

$$\begin{aligned}
    &L = \int_{a}^{b}\sqrt{1+\bigl[f'(x)\bigr]^2}\,dx
    \quad\text{(Cartesian)}\\[6pt]
    &L = \int_{c}^{d}\sqrt{1+\bigl[g'(y)\bigr]^2}\,dy
    \quad\text{(Cartesian, } x=g(y)\text{)}\\[6pt]
\end{aligned}$$

### Surface Area of Revolution

$$\begin{aligned}
    &S = 2\pi\int_{a}^{b} f(x)\sqrt{1+\bigl[f'(x)\bigr]^2}\,dx
    \quad\text{(rotation about the }x\text{-axis)}\\[6pt]
    &S = 2\pi\int_{a}^{b} x\sqrt{1+\bigl[f'(x)\bigr]^2}\,dx
    \quad\text{(rotation about the }y\text{-axis)}
\end{aligned}$$

## Greek Letters with Pronunciations

| Character           | Name     | Character             | Name     |
|:--------------------|:---------|:----------------------|:---------|
| $\alpha$            | alpha    | $\nu$                 | nu       |
| $\beta$             | beta     | $\xi$, $\Xi$          | xi       |
| $\gamma$, $\Gamma$  | gamma    | o                     | omicron  |
| $\delta$, $\Delta$  | delta    | $\pi$, $\Pi$          | pi       |
| $\epsilon$          | epsilon  | $\rho$                | rho      |
| $\zeta$             | zeta     | $\sigma$, $\Sigma$    | sigma    |
| $\eta$              | eta      | $\tau$                | tau      |
| $\theta$, $\Theta$  | theta    | $\upsilon$,$\Upsilon$ | upsilon  |
| $\iota$             | iota     | $\phi$, $\Phi$        | phi      |
| $\kappa$            | kappa    | $\chi$                | chi      |
| $\lambda$,$\Lambda$ | lambda   | $\psi$, $\Psi$        | psi      |
| $\mu$               | mu       | $\omega$, $\Omega$    | omega    |

  
Capitals shown are the ones that differ from Roman capitals.

*"I think I did pretty well, considering I started out with nothing but a bunch of blank paper."*

– Steven Martin
