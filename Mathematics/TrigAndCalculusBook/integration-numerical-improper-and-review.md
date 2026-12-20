---
id: mathematics.calculus.integration-numerical-improper-and-review
title: "Integration: Numerical Methods, Improper Integrals and Review"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Numerical integration, improper integrals, a summary and chapter review exercises."
order: 21
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.integration
  - mathematics.calculus.integration-exponential-logarithmic-and-trigonometric
  - mathematics.calculus.integration-inverse-trigonometric-and-hyperbolic
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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