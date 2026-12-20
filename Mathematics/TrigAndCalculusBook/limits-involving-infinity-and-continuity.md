---
id: mathematics.calculus.limits-involving-infinity-and-continuity
title: "Limits: Infinity and Continuity"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Limits involving infinity and continuity of functions, with fully worked examples."
order: 11
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.limits-and-continuity
  - mathematics.calculus.limits-formal-definition-squeeze-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Limits Involving Infinity

### Core Insights

In this section, we explore what happens to a function when the input values get extremely large (approaching infinity) or when the output values grow without bound. This concept is essential for understanding the long-term trends of real-world models (like population growth or radioactive decay) and for sketching graphs accurately.

> [!NOTE] Key Philosophical Idea
> **Infinity ($\infty$) is not a number.** You cannot "reach" infinity.
>
> When we say $x \to \infty$, we mean that $x$ is getting bigger and bigger without stopping. We are looking for a *trend*, not a final destination.

#### Limits as $x$ Approaches Infinity (End Behaviour)

Before we define this formally, let’s look at a simple example. Consider the function $f(x) = \frac{1}{x}$. What happens to the value of $f(x)$ as we put in larger and larger numbers for $x$?

|     $x$     | $f(x) = \frac{1}{x}$ | **Observation**         |
|:-----------:|:--------------------:|:------------------------|
|    $10$     |        $0.1$         | Small                   |
|    $100$    |        $0.01$        | Very small              |
|   $1,000$   |       $0.001$        | Tiny                    |
| $1,000,000$ |      $0.000001$      | Extremely close to zero |

*Behaviour of $1/x$ as $x$ grows large*

From the table, we can see that as $x$ gets huge, $1/x$ gets closer and closer to $0$. It never actually *becomes* $0$, but the distance between the function and $0$ becomes vanishingly small. We write this as: $$\lim_{x \to \infty} \frac{1}{x} = 0$$

> [!DEFINITION]
> Let $f(x)$ be a function.
>
> - **Limit at Positive Infinity:** We write $\displaystyle \lim_{x \to \infty} f(x) = L$ if the values of $f(x)$ get arbitrarily close to the number $L$ as $x$ gets larger and larger.
>
> - **Limit at Negative Infinity:** We write $\displaystyle \lim_{x \to -\infty} f(x) = L$ if $f(x)$ gets close to $L$ as $x$ gets larger in the negative direction (e.g., $-100, -1000...$).

#### Horizontal Asymptotes

If the limit as $x \to \infty$ (or $-\infty$) settles on a specific number $L$, that creates a horizontal "ceiling" or "floor" for the graph.

> [!DEFINITION]
> The line $y = L$ is called a **horizontal asymptote** of the graph of $f$ if: $$\lim_{x \to \infty} f(x) = L \quad \text{or} \quad \lim_{x \to -\infty} f(x) = L$$

**Think of it this way:** A horizontal asymptote tells you the "long-run" behaviour of the function. For example, if $f(t)$ represents the temperature of a coffee cup over time $t$, the horizontal asymptote would be room temperature.

#### Infinite Limits (Vertical Asymptotes)

Sometimes, instead of $x$ going to infinity, the *result* of the function goes to infinity. This usually happens when we try to divide by a number extremely close to zero.

Consider $f(x) = \frac{1}{(x-2)^2}$ as $x$ gets close to $2$.

|   $x$    | $f(x) = \frac{1}{(x-2)^2}$ | **Observation** |
|:--------:|:--------------------------:|:----------------|
|   $3$    |            $1$             |                 |
|  $2.1$   |           $100$            | Large           |
|  $2.01$  |          $10,000$          | Very Large      |
| $2.0001$ |       $100,000,000$        | Huge            |

*Behavior near $x=2$*

As $x$ gets closer to $2$, the denominator gets tiny, making the whole fraction huge.

> [!DEFINITION]
> We say that $\displaystyle \lim_{x \to a} f(x) = \infty$ if $f(x)$ grows without bound as $x$ approaches $a$. This creates a **Vertical Asymptote** at $x=a$.

#### Solving Limits for Rational Functions

A rational function is a fraction where the top and bottom are polynomials, like $f(x) = \frac{2x^2 + 3x}{x^2 - 5}$. When finding the limit as $x \to \infty$, specific small numbers (like $+3x$ or $-5$) stop mattering. Why? Because a million squared ($1,000,000,000,000$) is so much bigger than just a million, that the smaller terms become irrelevant.

> [!NOTE] The "Battle of the Powers" Technique
> To find limits at infinity for rational functions, compare the **highest power** (degree) of the numerator ($n$) and the denominator ($m$).

We have three possible outcomes:

1.  **Bottom Wins ($m > n$): The Limit is 0.** If the denominator has a higher power, it grows much faster than the numerator. The fraction collapses to zero. $$\lim_{x \to \infty} \frac{3x + 1}{2x^2 - 5} = 0 \quad (\text{Since } x^2 \text{ beats } x)$$

2.  **Top Wins ($n > m$): The Limit is $\infty$ (or $-\infty$).** If the numerator has a higher power, it grows much faster. The fraction explodes to infinity. $$\lim_{x \to \infty} \frac{x^3 - 2}{10x} = \infty \quad (\text{Since } x^3 \text{ beats } x)$$

3.  **It’s a Tie ($n = m$): Ratio of Coefficients.** If the powers are the same, they grow at the same rate. The limit is simply the ratio of their leading coefficients. $$\lim_{x \to \infty} \frac{\mathbf{6}x^2 + x}{\mathbf{2}x^2 - 9} = \frac{6}{2} = 3$$

However, there’s no need to memorise these properties as we have a method you can use to simplify questions given to a very simple form that you can easily evaluate. This method is what will be used in the examples that follow.

> [!THEOREM] Summery of Properties
> For any given constants $a \text{ and } c$, the following holds
>
> 1)  $\displaystyle\lim_{x\to\infty}\frac{a}{x^n}=\lim_{x\to\infty}\frac{a}{x^n+c}=\lim_{x\to\infty}\frac{a}{(x+c)^n}=0$
>
> 2)  $\displaystyle\lim_{x\to\infty}x^n=\lim_{x\to\infty}x^n +c=\lim_{x\to\infty}(x+c)^n=\infty$

### Worked Examples

> [!NOTE] Simple Methods? Absolutely!
> 1.  To simplify the work, when we are given a rational function, we will be determining the highest degree of $x$ in the denominator.
>
> 2.  After this is found, we will divide by $x$ raised to this power on every term of the function and simplify. Obviously, on each and every term we will get either situations where $n<m$ or $n>m$ because if $n=m$ we will end up with constants.
>
> 3.  Lastly, we will apply the limits $\displaystyle\lim_{x\to \infty}\frac{x^n}{x^m}$ on each and every term based from the theorem.

> [!QUESTION]
> Find $\displaystyle \lim_{x \to \infty} \frac{3x^2 - 5x + 10}{7x^2 + x + 1}$.

> [!SOLUTION]
> The highest power of $x$ in the denominator is $x^2$. We therefore divide every term in both the numerator and the denominator by $x^2$.
>
> $$\begin{aligned} \lim_{x \to \infty} \frac{3x^2 - 5x + 10}{7x^2 + x + 1} &= \lim_{x \to \infty} \frac{\dfrac{3x^2}{x^2} - \dfrac{5x}{x^2} + \dfrac{10}{x^2}} {\dfrac{7x^2}{x^2} + \dfrac{x}{x^2} + \dfrac{1}{x^2}} \\[6pt] &= \lim_{x \to \infty} \frac{3 - \dfrac{5}{x} + \dfrac{10}{x^2}} {7 + \dfrac{1}{x} + \dfrac{1}{x^2}}\\[6pt] &= \frac{\displaystyle\lim_{x \to \infty}3 - \displaystyle\lim_{x \to \infty}\dfrac{5}{x} + \displaystyle\lim_{x \to \infty}\dfrac{10}{x^2}} {\displaystyle\lim_{x \to \infty}7 + \displaystyle\lim_{x \to \infty}\dfrac{1}{x} + \displaystyle\lim_{x \to \infty}\dfrac{1}{x^2}} \end{aligned}$$
>
> As $x \to \infty$, we have $$\frac{1}{x} \to 0 \quad \text{and} \quad \frac{1}{x^2} \to 0.$$ Additionally, the limit of a constant is still a constant (the section). Therefore, $$\frac{\displaystyle\lim_{x \to \infty}3 - \displaystyle\lim_{x \to \infty}\dfrac{5}{x} + \displaystyle\lim_{x \to \infty}\dfrac{10}{x^2}} {\displaystyle\lim_{x \to \infty}7 + \displaystyle\lim_{x \to \infty}\dfrac{1}{x} + \displaystyle\lim_{x \to \infty}\dfrac{1}{x^2}}= \frac{3 - 0 + 0}{7 + 0 + 0}=\frac{3}{7}$$
>
> $$\boxed{\displaystyle \lim_{x \to \infty} \frac{3x^2 - 5x + 10}{7x^2 + x + 1} = \frac{3}{7}}$$

> [!QUESTION]
> Evaluate the following limits
>
> 1)  $\displaystyle\lim_{x \to \infty} \frac{8x^3 - x + 2}{7 - x^2 + 2x^3}$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{x^2 - 3}{\sqrt[3]{8x^6 + 7x^4 - x}}$
>
> 3)  $\displaystyle \lim_{x \to \infty} (6x^8 - 7x^3 + 4x - 9)$
>
> 4)  $\displaystyle \lim_{x \to \infty} \frac{5x - 6x^3}{2x^3 - 8x^2 + 1}$
>
> 5)  $\displaystyle \lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x \to \infty} \frac{8x^3 - x + 2}{7 - x^2 + 2x^3}$   
>     The highest power of $x$ in the denominator is $x^3$. Dividing every term in both the numerator and denominator by $x^3$, we obtain $$\begin{aligned} \lim_{x \to \infty} \frac{8x^3 - x + 2}{7 - x^2 + 2x^3} &= \lim_{x \to \infty} \frac{8 - \dfrac{1}{x^2} + \dfrac{2}{x^3}} {\dfrac{7}{x^3} - \dfrac{1}{x} + 2}. \end{aligned}$$
>
>     As $x \to \infty$, all terms containing $\frac{1}{x^n}$ approach $0$. Therefore, $$\lim_{x \to \infty} \frac{8x^3 - x + 2}{7 - x^2 + 2x^3}=\lim_{x \to \infty}\frac{8 - 0 + 0}{0 - 0 + 2}=\frac{8}{2}=4.$$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{x^2 - 3}{\sqrt[3]{8x^6 + 7x^4 - x}}$   
>     The highest power of $x$ inside the cube root is $x^6$. We factor $x^6$ from inside the radical. This factorisation is the same as dividing by $x^6$ on every term in the radical. After that, we will take out this factor from the radical to use on the remaining. Since $x^6=(x^2)^3$, then $\sqrt[3]{(x^2)^3}=x^2$. On the remaining terms of the expression, we will divide by $x^2$. $$\sqrt[3]{8x^6 + 7x^4 - x} = \sqrt[3]{x^6\left(8 + \frac{7}{x^2} - \frac{1}{x^5}\right)} = x^2\sqrt[3]{8 + \frac{7}{x^2} - \frac{1}{x^5}}.$$
>
>     Thus, $$\begin{aligned} \lim_{x \to \infty} \frac{x^2 - 3}{\sqrt[3]{8x^6 + 7x^4 - x}} &= \lim_{x \to \infty} \frac{x^2\left(1 - \dfrac{3}{x^2}\right)} {x^2\sqrt[3]{8 + \dfrac{7}{x^2} - \dfrac{1}{x^5}}} \\[6pt] &= \lim_{x \to \infty} \frac{1 - \dfrac{3}{x^2}} {\sqrt[3]{8 + \dfrac{7}{x^2} - \dfrac{1}{x^5}}}. \end{aligned}$$
>
>     As $x \to \infty$, all fractions approach $0$, hence $$\frac{1}{\sqrt[3]{8}}=\frac{1}{2}.$$
>
> 3)  $\displaystyle \lim_{x \to \infty} (6x^8 - 7x^3 + 4x - 9)$   
>     This expression is a polynomial. For polynomials in normal limits, we simply used direct substitution. Sine $\infty$ is not a real number as discussed before, we will simply investigate how the function will behave if we punch very large numbers. Obviously, $x^8>x^3$ that means the term $-7x^3)$ will have no effect as $x\to\infty$.
>
>     Therefore, $$\lim_{x \to \infty} (6x^8 - 7x^3 + 4x - 9)=\infty.$$
>
> 4)  $\displaystyle \lim_{x \to \infty} \frac{5x - 6x^3}{2x^3 - 8x^2 + 1}$   
>     The highest power of $x$ in the denominator is $x^3$. Dividing every term by $x^3$, we get $$\begin{aligned} \lim_{x \to \infty} \frac{5x - 6x^3}{2x^3 - 8x^2 + 1} &= \lim_{x \to \infty} \frac{\dfrac{5}{x^2} - 6} {2 - \dfrac{8}{x} + \dfrac{1}{x^3}}. \end{aligned}$$
>
>     As $x \to \infty$, all fractional terms approach $0$. Thus, $$\lim_{x \to \infty} \frac{5x - 6x^3}{2x^3 - 8x^2 + 1} = \frac{-6}{2} =-3.$$
>
> 5)  $\displaystyle \lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9}$   
>     When a root is on the numerator, there are different methods that you can consider. As shown,
>
>     **Solution 1:**
>
>     In this solution, we will start with the root despite being on the numerator. All we want to do is factorise it accordingly. The highest power of $x$ inside the square root is $x^4$. Factoring $x^4$ inside the radical gives $$\sqrt{27x^4 + 5x^3 - 3} = x^2\sqrt{27 + \frac{5}{x} - \frac{3}{x^4}}.$$
>
>     Hence, $$\begin{aligned} \lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9} &= \lim_{x \to \infty} \frac{x^2\sqrt{27 + \dfrac{5}{x} - \dfrac{3}{x^4}}} {x^2\left(1 - \dfrac{9}{x^2}\right)} \\[6pt] &= \lim_{x \to \infty} \frac{\sqrt{27 + \dfrac{5}{x} - \dfrac{3}{x^4}}} {1 - \dfrac{9}{x^2}}. \end{aligned}$$
>
>     As $x \to \infty$, all fractional terms approach $0$, yielding $$\frac{\sqrt{27}}{1}=3\sqrt{3}.$$
>
>     **Solution 2:**
>
>     Secondly, we can also simply focus on the denominator and notice that the highest power is $x^2$. We will then, divide by this on every term as before (Always remember that a root/radical is considered to be 1 term) as shown.
>
>     $$\lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9}=\lim_{x \to \infty} \frac{\frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2}}{\frac{x^2}{x^2} - \frac{9}{x^2}}=\lim_{x \to \infty} \frac{\frac{1}{x^2}\sqrt{27x^4 + 5x^3 - 3}}{\frac{x^2}{x^2} - \frac{9}{x^2}}$$
>
>     Since division is simply multiplying by a fraction, here, we are multiplying the radical by $\frac{1}{x^2}$. Recall from Secondary school, we learned about irrational numbers and surds. In this topic, we were told that any number that goes into a radical has to be squared first. For example, $2\sqrt{3}=\sqrt{2^2\times 3}$. Hence, to divide the terms inside a radical we will use $\left(\frac{1}{x^2}\right)^2=\frac{1}{x^4}$. Simple right? Let’s go.
>
>     $$\lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9}=\lim_{x \to \infty} \frac{\sqrt{\frac{1}{x^4}\left(27x^4 + 5x^3 - 3\right) }}{\frac{x^2}{x^2} - \frac{9}{x^2}}= \lim_{x \to\infty}\frac{\sqrt{\frac{27x^4}{x^4} + \frac{5x^3}{x^4} - \frac{3}{x^4}}}{\frac{x^2}{x^2} - \frac{9}{x^2}}$$
>
>     After this, we just need to simplify and and apply the zeros where necessary.
>
>     $$\lim_{x \to \infty} \frac{\sqrt{27x^4 + 5x^3 - 3}}{x^2 - 9}=\lim_{x \to\infty}\frac{\sqrt{27 + \frac{5}{x} - \frac{3}{x^4}}}{1 - \frac{9}{x^2}}=\frac{\sqrt{27 + 0 - 0}}{1-0} =\frac{\sqrt{27}}{1}=3\sqrt{3}$$

> [!QUESTION]
> Evaluate
>
> 1)  $\displaystyle\lim_{x\to\infty}\frac{2x^3-1}{x^2-x^3}$
>
> 2)  $\displaystyle\lim_{x\to\infty}\frac{x^2-3}{x^3}$
>
> 3)  $\displaystyle\lim_{x\to\infty}\frac{x+6x^3}{x^3+6}$
>
> 4)  $\displaystyle\lim_{x\to\infty}x+5$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to\infty}\frac{2x^3-1}{x^2-x^3}$   
>     We begin by observing that the highest power of $x$ in the denominator is $x^3$. Dividing every term in both the numerator and denominator by $x^3$, we obtain $$\lim_{x\to\infty} \frac{\dfrac{2x^3}{x^3}-\dfrac{1}{x^3}} {\dfrac{x^2}{x^3}-\dfrac{x^3}{x^3}} = \lim_{x\to\infty} \frac{2-\dfrac{1}{x^3}} {\dfrac{1}{x}-1}.$$
>
>     As $x\to\infty$, the terms $\dfrac{1}{x}$ and $\dfrac{1}{x^3}$ approach $0$. Thus, $$\lim_{x\to\infty}\frac{2x^3-1}{x^2-x^3} = \frac{2-0}{0-1} =-2.$$
>
> 2)  $\displaystyle\lim_{x\to\infty}\frac{x^2-3}{x^3}$   
>     The highest power of $x$ in the denominator is $x^3$. Dividing through by $x^3$ gives $$\lim_{x\to\infty} \frac{\dfrac{x^2}{x^3}-\dfrac{3}{x^3}}{\dfrac{x^3}{x^3}} = \lim_{x\to\infty} \left(\frac{1}{x}-\frac{3}{x^3}\right).$$
>
>     Each term contains a negative power of $x$, and hence approaches $0$ as $x\to\infty$. Therefore, $$\lim_{x\to\infty}\frac{x^2-3}{x^3}=0.$$
>
> 3)  $\displaystyle\lim_{x\to\infty}\frac{x+6x^3}{x^3+6}$   
>     The denominator has highest degree $x^3$. We divide every term by $x^3$ to simplify: $$\lim_{x\to\infty} \frac{\dfrac{x}{x^3}+\dfrac{6x^3}{x^3}} {\dfrac{x^3}{x^3}+\dfrac{6}{x^3}} = \lim_{x\to\infty} \frac{\dfrac{1}{x^2}+6}{1+\dfrac{6}{x^3}}.$$
>
>     As $x\to\infty$, all terms involving $\frac{1}{x^n}$ tend to $0$. Hence, $$\lim_{x\to\infty}\frac{x+6x^3}{x^3+6} = \frac{0+6}{1+0} =6.$$
>
> 4)  $\displaystyle\lim_{x\to\infty}x+5$   
>     This expression is a linear polynomial. As $x$ becomes arbitrarily large, the constant term $5$ has no significant effect on the growth of the function.
>
>     Since $x\to\infty$ implies $x+5\to\infty$, we conclude that $$\lim_{x\to\infty}x+5=\infty.$$

## Continuity of Functions

### Core Insights

When we defined a limit in [Limit of a Function](limits-and-continuity.md#limit-of-a-function), we emphasized that $x \neq a$ in the expression $$\lim_{x \to a} f(x).$$ As a result, many examples illustrated the fact that a limit may exist even when the function $f(x)$ is undefined at $x = a$. In other cases, however, the limit was evaluated simply by substituting $a$ into the function. Such functions are said to **behave nicely** at the point $a$.

Recall that limits describe how a function behaves *near* a given point. This is why it makes sense to examine values of $f(x)$ close to $a$ while excluding $a$ itself. Continuity, on the other hand, tells us whether a function behaves nicely *at* a point.

Informally, a function is continuous if its graph can be drawn without lifting the pen from the paper. However, mathematics relies not on intuition alone, but on precise definitions.

> [!DEFINITION]
> A function $f(x)$ is said to be **continuous at a point** $x = a$ if the following three conditions are satisfied:
>
> 1)  $f(a)$ is defined;
>
> 2)  the limit $\displaystyle\lim_{x \to a} f(x)$ exists;
>
> 3)  $\displaystyle\lim_{x \to a} f(x) = f(a)$.

If a function fails to satisfy at least one of these conditions at a point $a$, then the function is *not continuous* at $a$. In this case, we say that **$f$ is discontinuous at $a$** or that **$f$ has a discontinuity at $a$**.

Consider the graph of $f(x)$ shown in the figure. Investigate whether $f(x)$ is continuous at $x = -3$, $x = -1$, $x = 2$, and $x = 4$.

![Graph of some f(x)](../../resources/images/fig-061.svg)

*Graph of some $f(x)$*

To check if $f(x)$ is continuous at given point, we will examine how the coordinate have been made along the vertical line drawn at that point.

- At $x = -3$, the function has a defined value, but the left-hand and right-hand limits do not agree. Hence, $f(x)$ is not continuous at $x = -3$.

- At $x = -1$, the limit exists, but the value of the function does not equal the limit. Therefore, $f(x)$ is discontinuous at $x = -1$.

- At $x = 2$, the function is not defined at the point where the limit exists. Thus, $f(x)$ is not continuous at $x = 2$.

- At $x = 4$, the function is defined, the limit exists, and the two are equal. Hence, $f(x)$ is continuous at $x = 4$.

#### Continuity on an Interval

So far, we have discussed continuity at a single point. In practice, however, we are often interested in whether a function behaves nicely over an entire interval.

> [!DEFINITION]
> A function $f(x)$ is said to be **continuous on an open interval** $(a,b)$ if it is continuous at every point $x \in (a,b)$.

Continuity on a closed interval requires special attention at the endpoints, since limits at endpoints are one-sided.

> [!DEFINITION]
> A function $f(x)$ is said to be **continuous on a closed interval** $[a,b]$ if:
>
> 1)  $f(x)$ is continuous for all $x \in (a,b)$;
>
> 2)  $\displaystyle\lim_{x \to a^+} f(x) = f(a)$;
>
> 3)  $\displaystyle\lim_{x \to b^-} f(x) = f(b)$.

In words, continuity on $[a,b]$ requires right-hand continuity at $a$ and left-hand continuity at $b$.

**Important Observation** If a function is continuous on an interval, then its graph has no breaks, jumps, or holes throughout that interval.

#### Types of Discontinuities

A function may fail to be continuous for different reasons. In this section, we classify the most common types of discontinuities encountered in elementary calculus.

**Removable Discontinuity**

A **removable discontinuity** occurs at $x = a$ if:

- $\displaystyle\lim_{x \to a} f(x)$ exists,

- but either $f(a)$ is undefined or $f(a) \neq \lim_{x \to a} f(x)$.

Such a discontinuity can be “removed” by redefining the value of the function at $a$.

For example, Consider $$f(x) =
    \begin{cases}
        \dfrac{x^2 - 1}{x - 1}, & x \neq 1, \\
        5, & x = 1.
    \end{cases}$$ Simplifying for $x \neq 1$, $$f(x) = x + 1.$$ Thus, $$\lim_{x \to 1} f(x) = 2 \neq f(1).$$ Hence, the function has a removable discontinuity at $x = 1$.

**Jump Discontinuity**

A **jump discontinuity** occurs at $x = a$ if the one-sided limits exist but are not equal: $$\lim_{x \to a^-} f(x) \neq \lim_{x \to a^+} f(x).$$

Let $$f(x) =
    \begin{cases}
        1, & x < 0, \\
        3, & x \geq 0.
    \end{cases}$$ Then $$\lim_{x \to 0^-} f(x) = 1, \quad
    \lim_{x \to 0^+} f(x) = 3.$$ Since these limits are not equal, $f(x)$ has a jump discontinuity at $x = 0$.

**Infinite Discontinuity**

An **infinite discontinuity** occurs at $x = a$ if the function becomes unbounded near $a$, that is, $$\lim_{x \to a} f(x) = \pm \infty.$$

Consider $f(x) = \dfrac{1}{x^2}$. As $x \to 0$, $$f(x) \to +\infty.$$ Therefore, $f(x)$ has an infinite discontinuity at $x = 0$.

#### Algebra of Continuous Functions

Many complicated functions are built from simpler ones. Fortunately, continuity behaves well under common algebraic operations.

> [!THEOREM] Algebra of Continuous Functions
> Suppose $f(x)$ and $g(x)$ are continuous at a point $x = a$, and let $c$ be a constant. Then the following functions are also continuous at $a$:
>
> 1)  $f(x) + g(x)$
>
> 2)  $f(x) - g(x)$
>
> 3)  $cf(x)$
>
> 4)  $f(x)g(x)$
>
> 5)  $\dfrac{f(x)}{g(x)}$, provided $g(a) \neq 0$

**Consequences**

- All polynomial functions are continuous for all real numbers.

- Rational functions are continuous wherever they are defined.

- Trigonometric, exponential, and logarithmic functions are continuous on their respective domains.

### Worked Examples

> [!QUESTION]
> Determine whether the following functions are continuous at the indicated point.
>
> 1)  $f(x) = x^3 - 4$ at $x = -2$
>
> 2)  $f(x) = \dfrac{x^2 - 2x}{x}$ at $x = 0$
>
> 3)  $f(x) = \dfrac{x^2 - 9}{x - 3}$ at $x = 3$

> [!SOLUTION]
> 1)  $f(x) = x^3 - 4$ at $x = -2$
>
>     To check continuity at $x = -2$, we need to verify all three conditions:
>
>     **(i)** Is $f(-2)$ defined? $$f(-2) = (-2)^3 - 4 = -8 - 4 = -12$$ Yes, $f(-2)$ is defined.
>
>     **(ii)** Does $\displaystyle\lim_{x \to -2} f(x)$ exist?
>
>     Since $f(x) = x^3 - 4$ is a polynomial, we can find the limit by direct substitution: $$\lim_{x \to -2} (x^3 - 4) = (-2)^3 - 4 = -12$$ Yes, the limit exists.
>
>     **(iii)** Is $\displaystyle\lim_{x \to -2} f(x) = f(-2)$? $$\lim_{x \to -2} f(x) = -12 = f(-2)$$ Yes, the limit equals the function value.
>
>     Since all three conditions are satisfied, **$f(x)$ is continuous at $x = -2$**.
>
> 2)  $f(x) = \dfrac{x^2 - 2x}{x}$ at $x = 0$
>
>     **(i)** Is $f(0)$ defined? $$f(0) = \frac{0^2 - 2(0)}{0} = \frac{0}{0}$$ This is undefined. Since the first condition fails, **$f(x)$ is not continuous at $x = 0$**.
>
>     Note: We could simplify this function for $x \neq 0$: $$f(x) = \frac{x^2 - 2x}{x} = \frac{x(x - 2)}{x} = x - 2$$ So $\displaystyle\lim_{x \to 0} f(x) = \lim_{x \to 0} (x - 2) = -2$ exists, but since $f(0)$ is undefined, there is a **removable discontinuity** at $x = 0$.
>
> 3)  $f(x) = \dfrac{x^2 - 9}{x - 3}$ at $x = 3$
>
>     **(i)** Is $f(3)$ defined? $$f(3) = \frac{3^2 - 9}{3 - 3} = \frac{0}{0}$$ This is undefined, so **$f(x)$ is not continuous at $x = 3$**.
>
>     **(ii)** Does the limit exist?
>
>     We can simplify the function: $$f(x) = \frac{x^2 - 9}{x - 3} = \frac{(x - 3)(x + 3)}{x - 3} = x + 3 \quad (x \neq 3)$$
>
>     Therefore, $$\lim_{x \to 3} f(x) = \lim_{x \to 3} (x + 3) = 6$$
>
>     The limit exists, but $f(3)$ is undefined, so there is a **removable discontinuity** at $x = 3$.

> [!QUESTION]
> Find the value(s) of $k$ for which the following function is continuous at $x = 2$: $$f(x) = \begin{cases} 2x + k, & x > 2\\ kx^2, & x \leq 2 \end{cases}$$

> [!SOLUTION]
> For $f(x)$ to be continuous at $x = 2$, we need: $$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^+} f(x) = f(2)$$
>
> First, find the left-hand limit as $x \to 2^-$:
>
> For $x \leq 2$, we use $f(x) = kx^2$: $$\lim_{x \to 2^-} f(x) = \lim_{x \to 2^-} kx^2 = k(2)^2 = 4k$$
>
> Next, find the right-hand limit as $x \to 2^+$:
>
> For $x > 2$, we use $f(x) = 2x + k$: $$\lim_{x \to 2^+} f(x) = \lim_{x \to 2^+} (2x + k) = 2(2) + k = 4 + k$$
>
> Finally, find $f(2)$:
>
> Since $2 \leq 2$, we use the second piece: $$f(2) = k(2)^2 = 4k$$
>
> For continuity, we need all three to be equal: $$4k = 4 + k = 4k$$
>
> From $4k = 4 + k$: $$4k - k = 4$$ $$3k = 4$$ $$k = \frac{4}{3}$$
>
> Therefore, $k = \dfrac{4}{3}$ makes $f(x)$ continuous at $x = 2$.
>
> **Verification:** When $k = \dfrac{4}{3}$: $$\lim_{x \to 2^-} f(x) = 4 \cdot \frac{4}{3} = \frac{16}{3}$$ $$\lim_{x \to 2^+} f(x) = 4 + \frac{4}{3} = \frac{16}{3}$$ $$f(2) = \frac{4}{3}(2)^2 = \frac{16}{3}$$
>
> All three values agree, confirming continuity.

> [!QUESTION]
> Determine whether the function given below is continuous at $x = 4$. Show your working. $$f(x) = \begin{cases} 2x + 3, & x \leq 4\\ 7 + \dfrac{16}{x}, & x > 4 \end{cases}$$

> [!SOLUTION]
> To determine continuity at $x = 4$, we check the three conditions:
>
> **(i) Is $f(4)$ defined?**
>
> Since $4 \leq 4$, we use the first piece: $$f(4) = 2(4) + 3 = 8 + 3 = 11$$
>
> Yes, $f(4) = 11$ is defined.
>
> **(ii) Does $\displaystyle\lim_{x \to 4} f(x)$ exist?**
>
> We need to check both one-sided limits.
>
> Left-hand limit (using $f(x) = 2x + 3$ for $x \leq 4$): $$\lim_{x \to 4^-} f(x) = \lim_{x \to 4^-} (2x + 3) = 2(4) + 3 = 11$$
>
> Right-hand limit (using $f(x) = 7 + \dfrac{16}{x}$ for $x > 4$): $$\lim_{x \to 4^+} f(x) = \lim_{x \to 4^+} \left(7 + \frac{16}{x}\right) = 7 + \frac{16}{4} = 7 + 4 = 11$$
>
> Since both one-sided limits exist and are equal: $$\lim_{x \to 4^-} f(x) = \lim_{x \to 4^+} f(x) = 11$$
>
> Therefore, $\displaystyle\lim_{x \to 4} f(x) = 11$ exists.
>
> **(iii) Is $\displaystyle\lim_{x \to 4} f(x) = f(4)$?**
>
> $$\lim_{x \to 4} f(x) = 11 = f(4)$$
>
> Yes, the limit equals the function value.
>
> **Conclusion:** Since all three conditions are satisfied, **$f(x)$ is continuous at $x = 4$**.

> [!QUESTION]
> Determine the value of $a$ for the following function to be continuous: $$f(x) = \begin{cases} x^2 - 1, & x > 0\\ x - a, & x \leq 0 \end{cases}$$

> [!SOLUTION]
> For a piecewise function to be continuous everywhere, it must be continuous at the point where the pieces meet, which is $x = 0$ in this case.
>
> For continuity at $x = 0$, we need: $$\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x) = f(0)$$
>
> Find the left-hand limit as $x \to 0^-$:
>
> For $x \leq 0$, we use $f(x) = x - a$: $$\lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (x - a) = 0 - a = -a$$
>
> Find the right-hand limit as $x \to 0^+$:
>
> For $x > 0$, we use $f(x) = x^2 - 1$: $$\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} (x^2 - 1) = 0^2 - 1 = -1$$
>
> Find $f(0)$:
>
> Since $0 \leq 0$, we use the second piece: $$f(0) = 0 - a = -a$$
>
> For continuity, we need: $$-a = -1 = -a$$
>
> From $-a = -1$: $$a = 1$$
>
> Therefore, $a = 1$ makes $f(x)$ continuous everywhere.
>
> **Verification:** When $a = 1$:
>
> - $\displaystyle\lim_{x \to 0^-} f(x) = -1$
>
> - $\displaystyle\lim_{x \to 0^+} f(x) = -1$
>
> - $f(0) = 0 - 1 = -1$
>
> All three values agree, so the function is continuous at $x = 0$ when $a = 1$.

> [!QUESTION]
> Identify the type of discontinuity for each of the following functions at the indicated point:
>
> 1)  $f(x) = \dfrac{x^2 - 4}{x - 2}$ at $x = 2$
>
> 2)  $g(x) = \begin{cases}
>                     x + 1, & x < 1\\
>                     2, & x = 1\\
>                     3 - x, & x > 1
>                 \end{cases}$ at $x = 1$
>
> 3)  $h(x) = \dfrac{1}{(x - 3)^2}$ at $x = 3$

> [!SOLUTION]
> 1)  $f(x) = \dfrac{x^2 - 4}{x - 2}$ at $x = 2$
>
>     First, note that $f(2)$ is undefined since we get $\dfrac{0}{0}$.
>
>     Simplify the function: $$f(x) = \frac{x^2 - 4}{x - 2} = \frac{(x - 2)(x + 2)}{x - 2} = x + 2 \quad (x \neq 2)$$
>
>     Find the limit: $$\lim_{x \to 2} f(x) = \lim_{x \to 2} (x + 2) = 4$$
>
>     The limit exists, but $f(2)$ is undefined. This is a **removable discontinuity**.
>
>     We could "fix" this by defining $f(2) = 4$.
>
> 2)  $g(x) = \begin{cases}
>                 x + 1, & x < 1\\
>                 2, & x = 1\\
>                 3 - x, & x > 1
>             \end{cases}$ at $x = 1$
>
>     Check the one-sided limits: $$\lim_{x \to 1^-} g(x) = \lim_{x \to 1^-} (x + 1) = 2$$ $$\lim_{x \to 1^+} g(x) = \lim_{x \to 1^+} (3 - x) = 2$$ $$g(1) = 2$$
>
>     All three values equal 2, so **$g(x)$ is actually continuous at $x = 1$**.
>
> 3)  $h(x) = \dfrac{1}{(x - 3)^2}$ at $x = 3$
>
>     As $x \to 3$, the denominator $(x - 3)^2 \to 0^+$, so: $$\lim_{x \to 3} h(x) = \lim_{x \to 3} \frac{1}{(x - 3)^2} = +\infty$$
>
>     The limit does not exist (it’s infinite). This is an **infinite discontinuity**.
>
>     The function has a vertical asymptote at $x = 3$.

