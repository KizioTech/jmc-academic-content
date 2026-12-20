---
id: mathematics.calculus.integration-exponential-logarithmic-and-trigonometric
title: "Integration: Exponential, Logarithmic and Trigonometric Functions"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Integrals of exponential, logarithmic and trigonometric functions, and further integration techniques."
order: 19
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.integration
  - mathematics.calculus.integration-inverse-trigonometric-and-hyperbolic
  - mathematics.calculus.integration-numerical-improper-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

