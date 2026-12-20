---
id: mathematics.calculus.limits-and-continuity
title: "Limits and Continuity"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Limits of functions, including limits of trigonometric functions, with fully worked examples."
order: 10
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.limits-involving-infinity-and-continuity
  - mathematics.calculus.limits-formal-definition-squeeze-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Introduction

The concept of **limits** is a cornerstone of calculus, forming the foundation for understanding differentiation and integration. Historically, the study of limits can be traced back to ancient Greek mathematicians like Archimedes, who used early notions of limits to measure curved surfaces and volumes. However, it was not until the 19th century that mathematicians such as Augustin-Louis Cauchy and Karl Weierstrass formalized the definition of limits, replacing earlier, less rigorous approaches. This advancement provided a robust framework for calculus, addressing geometric problems like finding tangent lines to curves and determining areas under curves.

Limits enable us to precisely describe how functions behave and vary. Some functions change continuously, meaning small changes in $x$ lead to small changes in $f(x)$, while others exhibit discontinuities, erratic behaviour, or unbounded growth. These distinctions can be analysed rigorously using the concept of limits.

Additionally, limits serve as the basis for defining the **derivative**, which represents rates of change, and the **integral**, which quantifies accumulation. These tools are indispensable for solving real-world problems across fields such as physics, engineering, biology, and economics. Mastering the concept of limits is therefore essential for understanding the advanced topics of differentiation and integration, as well as the broader study of continuous change and accumulation.

### Success Criteria

By the end of this chapter, you should be able to

- define a limit of a function

- define a continuous function

- evaluate limits of various algebraic functions

- evaluate limits of trigonometric functions

- determine the continuity of functions at a given point

- prove limit function using the formal definition of a limit

## Limit of a Function

### Core Insights

In **Calculus**, we often focus on the values of a function $f(x)$ as $x$ approaches a certain value $a$, without requiring that $x$ actually equals $a$. This fundamental concept allows us to investigate the behaviour of functions near points where they may not even be defined. We are given a function and a fixed point, and our goal is to determine what value $f(x)$ approaches as $x$ gets arbitrarily close to that point. Consider the function below.

$$f(x)=\frac{x^2 + 4x -12}{x^2-2x}$$

Suppose we want to investigate the behaviour of this function as $x$ approaches $2$ from both sides of the real line, without ever letting $x=2$. We can substitute values close to $2$ and observe how $f(x)$ behaves.

|    **From the Left**    |     |     |     |     |   **From the Right**    |
|:-----------------------:|:---:|:---:|:---:|:---:|:-----------------------:|
|    $f(1.9) = 4.1579$    |     |     |     |     |    $f(2.1) = 3.8571$    |
|   $f(1.99) = 4.0151$    |     |     |     |     |   $f(2.01) = 3.9851$    |
|   $f(1.999) = 4.0015$   |     |     |     |     |   $f(2.001) = 3.9985$   |
|  $f(1.9999) = 4.00015$  |     |     |     |     |  $f(2.0001) = 3.99985$  |
| $f(1.99999) = 4.000015$ |     |     |     |     | $f(2.00001) = 3.999985$ |

*Left and Right Limits*

From the table, we observe that as $x$ approaches $2$ from the left, $f(x)$ approaches $4$. From the right, as $x$ decreases toward $2$, $f(x)$ increases toward $4$. These are called **One-Sided Limits** and denoted as $\displaystyle\lim_{x\to a^+}f(x)$ (the **Right-Hand Limit**) and $\displaystyle\lim_{x\to a^-}f(x)$ (the **Left-Hand Limit**). The limit of a function exists if and only if these two one-sided limits are equal; otherwise, we say the limit does not exist. In this case, since both left and right limits equal 4, we have $$\lim_{x\to 2} \frac{x^2 + 4x -12}{x^2-2x}=4$$

![image](../../resources/images/fig-057.svg)

This means that although directly substituting $2$ yields an undefined result (since the denominator becomes zero), the function still approaches $4$ as $x$ approaches $2$, as illustrated in the figure.

![Illustration of the limit](../../resources/images/fig-058.svg)

*Illustration of the limit*

> [!DEFINITION]
> In general, we write $$\lim_{x\to a} f(x)=L$$
>
> and say “the limit of $f(x)$, as $x$ approaches $a$, equals $L$”
>
> if we can make the values of $f(x)$ arbitrarily close to $L$ by taking $x$ sufficiently close to $a$ (but not equal to $a$ itself).

#### Computing Limits of Functions

When given a function $f(x)$ and asked to calculate a limit at a given point, there are simpler methods than the tabular approach. In most cases, we use **direct substitution**: simply substitute the value of $a$ into the function. However, what if the function is undefined at that point? In such cases, we first attempt to simplify the expression algebraically—typically by factoring—to obtain an equivalent expression that is defined at the point of interest. If simplification is not possible and the function remains undefined, we conclude that the limit does not exist.

For example, to evaluate $\displaystyle\lim_{x\to 2}\frac{x^2 + 4x -12}{x^2-2x}$, we factor both the numerator and denominator to obtain $\displaystyle\lim_{x\to 2}\frac{(x+6)\cancel{(x-2)}}{x\cancel{(x-2)}}$. After canceling the common factor $(x-2)$, the resulting function is $\displaystyle\lim_{x\to 2}\frac{x+6}{x}$. This cancellation is valid because in the limit process, $x$ approaches but never equals $2$. Now we can substitute $2$ directly: $\displaystyle\frac{2+6}{2}=\frac{8}{2}=4$, which confirms our original limit.

> [!DEFINITION]
> Therefore, given a function $f(x)$, if the function is defined at point $a$, then, the limit of $f(x)$ as $x$ approaches $a$ will be found by simple substitution and we will write; $$\lim_{x\to a}f(x)=f(a)$$

#### When Limits Do Not Exist

A limit $\displaystyle\lim_{x\to a}f(x)$ fails to exist in several situations. The most common case occurs when the left-hand and right-hand limits are different. Recall that for a limit to exist, we must have:

$$\lim_{x\to a^-}f(x) = \lim_{x\to a^+}f(x)$$

If these one-sided limits are not equal, the limit does not exist at that point.

Consider the piecewise function: $$f(x) = \begin{cases}
        x + 1, & x < 2\\
        x + 3, & x \geq 2
    \end{cases}$$

Let us investigate the behaviour of this function as $x$ approaches $2$ from both sides by evaluating $f(x)$ at values near $2$.

|   **From the Left**    |     |     |     |     |   **From the Right**   |
|:----------------------:|:---:|:---:|:---:|:---:|:----------------------:|
|     $f(1.9) = 2.9$     |     |     |     |     |     $f(2.1) = 5.1$     |
|    $f(1.99) = 2.99$    |     |     |     |     |    $f(2.01) = 5.01$    |
|   $f(1.999) = 2.999$   |     |     |     |     |   $f(2.001) = 5.001$   |
|  $f(1.9999) = 2.9999$  |     |     |     |     |  $f(2.0001) = 5.0001$  |
| $f(1.99999) = 2.99999$ |     |     |     |     | $f(2.00001) = 5.00001$ |

*Left and Right Limits approaching different values*

From the table, we observe that as $x$ approaches $2$ from the left, $f(x)$ approaches $3$, while as $x$ approaches $2$ from the right, $f(x)$ approaches $5$. These different values indicate that the limit does not exist.

To confirm this analytically, we evaluate the one-sided limits: $$\begin{aligned}
        \lim_{x\to 2^-}f(x) &= \lim_{x\to 2^-}(x+1) = 2 + 1 = 3\\
        \lim_{x\to 2^+}f(x) &= \lim_{x\to 2^+}(x+3) = 2 + 3 = 5
    
\end{aligned}$$

Since $3 \neq 5$, we conclude that $\displaystyle\lim_{x\to 2}f(x)$ does not exist.

This behavior is illustrated in the figure, where the function approaches different values from the left and right sides of $x=2$.

![A function where the limit does not exist at x=2](../../resources/images/fig-059.svg)

*A function where the limit does not exist at $x=2$*

#### Limit Laws

Once we understand how to compute basic limits, we can apply several useful properties that allow us to break down more complicated limits into simpler ones. These are called the **Limit Laws**.

> [!THEOREM]
> Suppose that $\displaystyle\lim_{x\to a}f(x)=L$ and $\displaystyle\lim_{x\to a}g(x)=M$ both exist, and $c$ is a constant. Then:
>
> 1.  **Sum Law:** $\displaystyle\lim_{x\to a}[f(x)+g(x)]=L+M$
>
> 2.  **Difference Law:** $\displaystyle\lim_{x\to a}[f(x)-g(x)]=L-M$
>
> 3.  **Constant Multiple Law:** $\displaystyle\lim_{x\to a}[cf(x)]=cL$
>
> 4.  **Product Law:** $\displaystyle\lim_{x\to a}[f(x)\cdot g(x)]=L\cdot M$
>
> 5.  **Quotient Law:** $\displaystyle\lim_{x\to a}\frac{f(x)}{g(x)}=\frac{L}{M}$, provided $M\neq 0$
>
> 6.  **Power Law:** $\displaystyle\lim_{x\to a}[f(x)]^n=L^n$, where $n$ is a positive integer
>
> 7.  **Root Law:** $\displaystyle\lim_{x\to a}\sqrt[n]{f(x)}=\sqrt[n]{L}$, where $n$ is a positive integer (and $L>0$ if $n$ is even)

These laws tell us that limits behave nicely with respect to arithmetic operations. We can compute limits of sums by taking the sum of limits, limits of products by taking the product of limits, and so on. For polynomials, each term is treated as an independent function, and we apply these laws to simplify them.

#### Some Common Limits

Before we explore more complex limits, it is helpful to establish some fundamental limits that form the building blocks for more advanced calculations.

> [!THEOREM]
> Let $a$ and $c$ be real numbers. Then:
>
> 1.  **Limit of a Constant:** $\displaystyle\lim_{x\to a} c = c$
>
>     A constant function always equals the same value regardless of $x$, so its limit is simply that constant.
>
> 2.  **Limit of the Identity Function:** $\displaystyle\lim_{x\to a} x = a$
>
>     As $x$ approaches $a$, the function $f(x)=x$ approaches $a$.
>
> 3.  **Limit of a Power Function:** $\displaystyle\lim_{x\to a} x^n = a^n$, where $n$ is a positive integer
>
>     This follows from the identity function and the power law.
>
> **NOTE:** In some books, they add these limits to the limit laws.

These simple limits, combined with the limit laws presented earlier, allow us to evaluate limits of polynomials and many other functions through direct substitution.

### Worked Examples

> [!QUESTION]
> Investigate $\displaystyle\lim_{x\to2}\frac{8-x^3}{x^2-4}$ using tables.

> [!SOLUTION]
> Here, we can clearly see that substituting $2$ will give $\displaystyle\frac{0}{0}$. One of the methods we can use to understand the limit is the table method, as shown below.
>
> |    **From the Left**     |     |     |     |     |    **From the Right**    |
> |:------------------------:|:---:|:---:|:---:|:---:|:------------------------:|
> |   $f(1.9) = -2.97436$    |     |     |     |     |   $f(2.1) = -3.02564$    |
> |   $f(1.99) = -2.99750$   |     |     |     |     |   $f(2.01) = -3.00250$   |
> |  $f(1.999) = -2.99975$   |     |     |     |     |  $f(2.001) = -3.00025$   |
> |  $f(1.9999) = -2.99998$  |     |     |     |     |  $f(2.0001) = -3.00003$  |
> | $f(1.99999) = -2.999998$ |     |     |     |     | $f(2.00001) = -3.000003$ |
>
> *Left and Right Limits of $\displaystyle f(x)=\frac{8-x^3}{x^2-4}$*
>
> From the table, we observe that as $x$ approaches $2$ from both the left and right sides, the values of $f(x)$ approach $-3$. Therefore, we conclude that $$\lim_{x\to 2}\frac{8-x^3}{x^2-4} = -3$$
>
> We can verify this result algebraically by factoring both the numerator and denominator: $$\begin{aligned} \lim_{x\to 2}\frac{8-x^3}{x^2-4} &= \lim_{x\to 2}\frac{-(x^3-8)}{x^2-4}\\ &= \lim_{x\to 2}\frac{-(x-2)(x^2+2x+4)}{(x-2)(x+2)}\\ &= \lim_{x\to 2}\frac{-(x^2+2x+4)}{x+2}\\ &= \frac{-(2^2+2(2)+4)}{2+2}\\ &= \frac{-(4+4+4)}{4}\\ &= \frac{-12}{4}\\ &= -3 \end{aligned}$$
>
> This confirms our tabular result.

> [!QUESTION]
> Use the figure below to find the the values of $f(x)$ for each of the given points and the limits $\displaystyle\lim_{x\to a}f(x)$ if they exist (clearly explain why).
>
> 1)  $a=-3$
>
> 2)  $a=-1$
>
> 3)  $a=2$
>
> 4)  $a=4$

> [!SOLUTION]
> ![Graph of some f(x)](../../resources/images/fig-060.svg)
>
> *Graph of some $f(x)$*
>
> 1)  $a=-3$ From the graph, we can clearly see that $\displaystyle f(-3)=4$ because the circle is closed meaning that the function defined there.
>
>     However, the function approaches $4$ from the left, $\displaystyle \lim_{x\to -3^-}f(x)=4$, and $-2$ from the right, $\displaystyle \lim_{x\to -3^+}f(x)=-2$. Since, $$\lim_{x\to -3^-} f(x) \neq \lim_{x\to -3^+}f(x)$$ Therefore, the limit does not exist.
>
> 2)  $a=-1$ Again, from the graph, we can see that $\displaystyle f(-1)=3$ because the circle is closed there.
>
>     For the limit, we can see that the function approaches $1$ from both sides[^1]. Since $$\lim_{x\to -1^-} f(x) = \lim_{x\to -1^+}f(x)=1$$ Therefore, $$\boxed{\lim_{x\to-1}f(x)=1}$$
>
> 3)  $a=2$ The function $\displaystyle f(x)$ is undefined at $x=2$ we can see that there’s no closed circle on this coordinate. $$f(2) \text{ Does Not Exist}$$
>
>     For the limit, we can notice that $f(x)$ approaches $1$ as $x$ approaches $2$ from both sides. therefore, $$\boxed{\lim_{x\to 2}f(x)=1}$$
>
> 4)  $a=4$
>
>     Here, $$f(4)=5 \text{ and } \lim_{x\to 4}=5$$

> [!QUESTION]
> Given $\displaystyle\lim_{x\to3} f(x) = -9$, $\displaystyle\lim_{x\to3} g(x) = 2$ and $\displaystyle\lim_{x\to3} h(x) = 4$, use the limit properties given in this section to compute each of the following limits. If it is not possible to compute any of the limits clearly explain why not.
>
> 1.  $\displaystyle\lim_{x\to3} [2f(x) - 12h(x)]$
>
> 2.  $\displaystyle\lim_{x\to3} [3h(x) - 6]$
>
> 3.  $\displaystyle\lim_{x\to3} [g(x)h(x) - f(x)]$
>
> 4.  $\displaystyle\lim_{x\to3} [f(x) - g(x) + h(x)]$
>
> ****Hint**.**
>
> For each of these all we need to do is use the limit laws (**from the section**) on the limit until the given limits appear and we can then compute the value.
>

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to3} [2f(x) - 12h(x)]$ $$\begin{aligned} \lim_{x\to3} [2f(x) - 12h(x)] &= \lim_{x\to3} [2f(x)] - \lim_{x\to3} [12h(x)] && \text{Difference Law}\\ &= 2\lim_{x\to3} f(x) - 12\lim_{x\to3} h(x) && \text{Constant Multiple Law}\\ &= 2(-9) - 12(4) && \text{Plug in limits}\\ &= -66 \end{aligned}$$
>
> 2)  $\displaystyle\lim_{x\to3} [3h(x) - 6]$ $$\begin{aligned} \lim_{x\to3} [3h(x) - 6] &= \lim_{x\to3} [3h(x)] - \lim_{x\to3} 6 && \text{Difference Law}\\ &= 3\lim_{x\to3} h(x) - 6 && \text{Constant Multiple Law, Limit of a Constant}\\ &= 3(4) - 6 && \text{Plug in limits}\\ &= 6 \end{aligned}$$
>
> 3)  $\displaystyle\lim_{x\to3} [g(x)h(x) - f(x)]$ $$\begin{aligned} \lim_{x\to3} [g(x)h(x) - f(x)] &= \lim_{x\to3} [g(x)h(x)] - \lim_{x\to3} f(x) && \text{Difference Law}\\ &= \left[\lim_{x\to3} g(x)\right]\left[\lim_{x\to3} h(x)\right] - \lim_{x\to3} f(x) && \text{Product Law}\\ &= (2)(4) - (-9) && \text{Plug in limits}\\ &= 8 + 9 && \\ &= 17 \end{aligned}$$
>
> 4)  $\displaystyle\lim_{x\to3} [f(x) - g(x) + h(x)]$ $$\begin{aligned} \lim_{x\to3} [f(x) - g(x) + h(x)] &= \lim_{x\to3} f(x) - \lim_{x\to3} g(x) + \lim_{x\to3} h(x) && \text{Sum and Difference Laws}\\ &= -9 - 2 + 4 && \text{Plug in limits}\\ &= -7 \end{aligned}$$

> [!QUESTION]
> Given $\displaystyle\lim_{x\to-4} f(x) = 1$, $\displaystyle\lim_{x\to-4} g(x) = 10$ and $\displaystyle\lim_{x\to-4} h(x) = -7$, use the limit properties given in this section to compute each of the following limits. If it is not possible to compute any of the limits clearly explain why not.
>
> 1.  $\displaystyle\lim_{x\to-4} \left[\frac{f(x)}{g(x)} - \frac{h(x)}{f(x)}\right]$
>
> 2.  $\displaystyle\lim_{x\to-4} [f(x)g(x)h(x)]$
>
> 3.  $\displaystyle\lim_{x\to-4} \left[\frac{1}{h(x)} + \frac{3-f(x)}{g(x)+h(x)}\right]$
>
> 4.  $\displaystyle\lim_{x\to-4} \left[2h(x) - \frac{1}{h(x)+7f(x)}\right]$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to-4} \left[\frac{f(x)}{g(x)} - \frac{h(x)}{f(x)}\right]$ $$\begin{aligned} \lim_{x\to-4} \left[\frac{f(x)}{g(x)} - \frac{h(x)}{f(x)}\right] &= \lim_{x\to-4} \frac{f(x)}{g(x)} - \lim_{x\to-4} \frac{h(x)}{f(x)} && \text{Difference Law}\\ &= \frac{\displaystyle\lim_{x\to-4} f(x)}{\displaystyle\lim_{x\to-4} g(x)} - \frac{\displaystyle\lim_{x\to-4} h(x)}{\displaystyle\lim_{x\to-4} f(x)} && \text{Quotient Law}\\ &= \frac{1}{10} - \frac{-7}{1} && \text{Plug in limits}\\ &= \frac{1}{10} + 7 && \\ &= \frac{1}{10} + \frac{70}{10} && \\ &= \frac{71}{10} \end{aligned}$$
>
> 2)  $\displaystyle\lim_{x\to-4} [f(x)g(x)h(x)]$ $$\begin{aligned} \lim_{x\to-4} [f(x)g(x)h(x)] &= \left[\lim_{x\to-4} f(x)\right]\left[\lim_{x\to-4} g(x)\right]\left[\lim_{x\to-4} h(x)\right] && \text{Product Law}\\ &= (1)(10)(-7) && \text{Plug in limits}\\ &= -70 \end{aligned}$$
>
> 3)  $\displaystyle\lim_{x\to-4} \left[\frac{1}{h(x)} + \frac{3-f(x)}{g(x)+h(x)}\right]$ $$\begin{aligned} \lim_{x\to-4} \left[\frac{1}{h(x)} + \frac{3-f(x)}{g(x)+h(x)}\right] &= \lim_{x\to-4} \frac{1}{h(x)} + \lim_{x\to-4} \frac{3-f(x)}{g(x)+h(x)} && \text{Sum Law}\\ &= \frac{\displaystyle\lim_{x\to-4} 1}{\displaystyle\lim_{x\to-4} h(x)} + \frac{\displaystyle\lim_{x\to-4} [3-f(x)]}{\displaystyle\lim_{x\to-4} [g(x)+h(x)]} && \text{Quotient Law}\\ &= \frac{1}{-7} + \frac{\displaystyle\lim_{x\to-4} 3 - \displaystyle\lim_{x\to-4} f(x)}{\displaystyle\lim_{x\to-4} g(x) + \displaystyle\lim_{x\to-4} h(x)} && \text{Difference and Sum Laws}\\ &= \frac{1}{-7} + \frac{3-1}{10+(-7)} && \text{Plug in limits}\\ &= -\frac{1}{7} + \frac{2}{3} && \\ &= -\frac{3}{21} + \frac{14}{21} && \\ &= \frac{11}{21} \end{aligned}$$
>
> 4)  $\displaystyle\lim_{x\to-4} \left[2h(x) - \frac{1}{h(x)+7f(x)}\right]$
>
>     $$\begin{aligned} \lim_{x\to-4} \left[2h(x) - \frac{1}{h(x)+7f(x)}\right] &= \lim_{x\to-4} 2h(x) - \lim_{x\to-4} \frac{1}{h(x)+7f(x)} && \text{Difference Law}\\ &= 2\lim_{x\to-4} h(x) - \frac{\displaystyle\lim_{x\to-4} 1}{\displaystyle\lim_{x\to-4} [h(x)+7f(x)]} && \text{Quotient Law}\\ &= 2\lim_{x\to-4} h(x) - \frac{1}{\displaystyle\lim_{x\to-4} h(x) + 7\displaystyle\lim_{x\to-4} f(x)} && \text{Sum Law}\\ &= 2(-7) - \frac{1}{-7 + 7(1)} && \text{Plug in limits}\\ &= -14 - \frac{1}{-7+7} && \\ &= -14 - \frac{1}{0} && \end{aligned}$$
>
>     Since we have division by zero, the limit **does not exist**. The denominator $h(x) + 7f(x)$ approaches $0$ as $x \to -4$, making the quotient undefined.

> [!QUESTION]
> Evaluate the following limits if they exist,
>
> 1)  $\displaystyle\lim_{x\to 2} (8-3x+12x^2)$
>
> 2)  $\displaystyle\lim_{u\to 5} \frac{u^2-23}{u-5}$
>
> 3)  $\displaystyle \lim_{x\to 1}\frac{x^4 + 3x^3-13x^2-27x+36}{x^2 + 3x -4}$
>
> 4)  $\displaystyle \lim_{x\to 2}\left(\frac{1}{x-2}-\frac{4}{x^2 - 4} \right)$
>
> 5)  $\displaystyle\lim_{z\to 8}\frac{2z^2 -17z+18}{8-z}$
>
> 6)  $\displaystyle\lim_{x\to 0} \frac{x}{3-\sqrt{x+9}}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to 2} (8-3x+12x^2)$  
>     This is a polynomial and it does not have a lot to do. As highlighted on the section, we first of all try out direct substitution. Therefore, we will simply try plugging the values for $x$ and see if we successfully compute the limit as follows. $$\lim_{x\to 2} (8-3x+12x^2)=8-3(2)+12(2^2)=50$$
>
> 2)  $\displaystyle\lim_{u\to 5} \frac{u^2-25}{u-5}$   
>     It can clearly be noted that the numerator and denominator both approach $0$ after direct substitution. This means that extra work is needed to solve this question. First approach to try has to be factorisation of the numerator and/or the denominator. Since $u^2-25 = (u-5)(u+5)$ (difference of squares) $$\begin{aligned} \lim_{u\to 5} \frac{u^2-25}{u-5}&=\lim_{u\to 5} \frac{(u+5)\cancel{(u-5)}}{\cancel{u-5}}\\ &=\lim_{u\to 5}(u+5)\\ &=5+5\\ &=10 \end{aligned}$$
>
> 3)  $\displaystyle \lim_{x\to 1}\frac{x^4 + 3x^3-13x^2-27x+36}{x^2 + 3x -4}$   
>     Here, both the numerator and the denominator approach $0$ as $x$ approaches $1$ just as in the previous question. Here we will factorise $x^4 + 3x^3-13x^2-27x+36$. Since our goal is to eliminate the denominator we will assume that one of the factors is $x^2+3x-4$. Here we can use polynomial long division method to finalize the factorisation and we will get $x^4 + 3x^3-13x^2-27x+36=(x^2+3x-4)(x^2-9)$. Hence; $$\begin{aligned} \lim_{x\to 1}\frac{x^4 + 3x^3-13x^2-27x+36}{x^2 + 3x -4}&=\lim_{x\to 1}\frac{\cancel{(x^2+3x-4)}(x^2-9)}{\cancel{x^2 + 3x -4}}\\ &=\lim_{x\to 1} (x^2-9)\\ &=1^2-9 = 1-9\\ &=-8 \end{aligned}$$
>
> 4)  $\displaystyle \lim_{x\to 2}\left(\frac{1}{x-2}-\frac{4}{x^2 - 4} \right)$   
>     When $x\to2$, both fractions’ denominators approach zero which leads to undefined divisions as they become very large and approach $\infty$. Therefore, we will add the fractions, with common denominator $x^2-4$, and simplify as shown.
>
>     $$\begin{aligned} \lim_{x\to 2}\left(\frac{1}{x-2}-\frac{4}{x^2 - 4} \right)&=\lim_{x\to 2}\left(\frac{1}{x-2}-\frac{4}{(x+2)(x - 2)} \right)\\ &=\lim_{x\to2}\left(\frac{(x+2)-4}{(x-2)(x+2)}\right)\\ &=\lim_{x\to2}\left(\frac{\cancel{(x-2)}}{\cancel{(x-2)}(x+2)}\right)\\ &=\lim_{x\to2}\left(\frac{1}{x+2}\right)\\ &=\frac{1}{2+2}\\ &=\frac{1}{4} \end{aligned}$$
>
> 5)  $\displaystyle\lim_{z\to 8}\frac{2z^2 -17z+18}{8-z}$  
>     Here, both the numerator and denominator approach $0$ as $z$ approaches $8$ after direct substitution. We will factorise the numerator $2z^2-17z+18$. Testing $z=8$: $2(64)-17(8)+18=128-136+18=10\neq 0$. Let me recalculate: when $z=8$, numerator is $2(64)-136+18=10$ and denominator is $0$. Actually, we need to factor and find that $2z^2-17z+18$ may not have $(z-8)$ as a factor. Let’s factor: $2z^2-17z+18=(2z-1)(z-8)$ (checking: $2z^2-16z-z+18=2z^2-17z+18$). Since the denominator is $8-z=-(z-8)$: $$\begin{aligned} \lim_{z\to 8}\frac{2z^2 -17z+18}{8-z}&=\lim_{z\to 8}\frac{(2z-1)(z-8)}{-(z-8)}\\ &=\lim_{z\to 8}\frac{(2z-1)\cancel{(z-8)}}{-\cancel{(z-8)}}\\ &=\lim_{z\to 8}\frac{2z-1}{-1}\\ &=\frac{2(8)-1}{-1}=\frac{16-1}{-1}\\ &=-15 \end{aligned}$$
>
> 6)  $\displaystyle\lim_{x\to 0} \frac{x}{3-\sqrt{x+9}}$  
>     Again, if we simply substitute, we will get $0/0$. And as in the other questions, this does not mean that the limit does not exist. Thus, we will need to do some more work before concluding. Here, we will rationalize the denominator and simplify as shown. $$\begin{aligned} \lim_{x\to 0} \frac{x}{3-\sqrt{x+9}}&=\lim_{x\to 0} \frac{x\cdot(3+\sqrt{x+9})}{(3-\sqrt{x+9})\cdot(3+\sqrt{x+9})}\\ &=\lim_{x\to 0} \frac{x\cdot(3+\sqrt{x+9})}{9-(x+9)}\\ &=\lim_{x\to 0} \frac{\cancel{x}\cdot(3+\sqrt{x+9})}{-\cancel{x}}\\ &=\lim_{x\to 0} \frac{3+\sqrt{x+9}}{-1}\\ &=\frac{3+\sqrt{0+9}}{-1}=\frac{3+3}{-1}\\ &=-6 \end{aligned}$$

> [!QUESTION]
> Evaluate the following limits;
>
> 1)  $\displaystyle\lim_{x\to -1} \frac{x+1}{x^2-1}$
>
> 2)  $\displaystyle\lim_{x\to 1} \frac{x^4-1}{x-1}$
>
> 3)  $\displaystyle\lim_{x\to 2} \frac{x^2-3x+2}{x-2}$
>
> 4)  $\displaystyle\lim_{x\to 3} \frac{x^2-2x-3}{x-3}$
>
> 5)  $\displaystyle\lim_{x\to 25}\frac{x-25}{\sqrt{x}-5}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to -1} \frac{x+1}{x^2-1}$  
>     After direct substitution, both the numerator and denominator approach $0$. This means that extra work is needed to solve this question. We will factorise the denominator. Since $x^2-1 = (x-1)(x+1)$ (difference of squares) $$\begin{aligned} \lim_{x\to -1} \frac{x+1}{x^2-1}&=\lim_{x\to -1} \frac{\cancel{(x+1)}}{(x-1)\cancel{(x+1)}}\\ &=\lim_{x\to -1}\frac{1}{x-1}\\ &=\frac{1}{-1-1}\\ &=\frac{1}{-2}\\ &=-\frac{1}{2} \end{aligned}$$
>
> 2)  $\displaystyle\lim_{x\to 1} \frac{x^4-1}{x-1}$   
>     It can clearly be noted that the numerator and denominator both approach $0$ after direct substitution. This means that extra work is needed to solve this question. First approach to try has to be factorisation of the numerator. We can factor $x^4-1$ as a difference of squares: $x^4-1 = (x^2)^2-1^2=(x^2-1)(x^2+1)$. We can further factor $x^2-1=(x-1)(x+1)$. Therefore, $x^4-1=(x-1)(x+1)(x^2+1)$. $$\begin{aligned} \lim_{x\to 1} \frac{x^4-1}{x-1}&=\lim_{x\to 1} \frac{\cancel{(x-1)}(x+1)(x^2+1)}{\cancel{x-1}}\\ &=\lim_{x\to 1}(x+1)(x^2+1)\\ &=(1+1)(1^2+1)\\ &=2\cdot 2\\ &=4 \end{aligned}$$
>
> 3)  $\displaystyle\lim_{x\to 2} \frac{x^2-3x+2}{x-2}$   
>     Here, both the numerator and the denominator approach $0$ as $x$ approaches $2$ after direct substitution. We will factorise the numerator $x^2-3x+2$. Since our goal is to eliminate the denominator, we need a factor of $(x-2)$. Factoring the numerator: $x^2-3x+2=(x-1)(x-2)$. Hence; $$\begin{aligned} \lim_{x\to 2} \frac{x^2-3x+2}{x-2}&=\lim_{x\to 2}\frac{(x-1)\cancel{(x-2)}}{\cancel{x-2}}\\ &=\lim_{x\to 2} (x-1)\\ &=2-1\\ &=1 \end{aligned}$$
>
> 4)  $\displaystyle\lim_{x\to 3} \frac{x^2-2x-3}{x-3}$   
>     When $x\to 3$, both the numerator and denominator approach $0$ after direct substitution. We will factorise the numerator $x^2-2x-3$. We need to find two numbers that multiply to $-3$ and add to $-2$. These numbers are $-3$ and $1$. Therefore, $x^2-2x-3=(x-3)(x+1)$. $$\begin{aligned} \lim_{x\to 3} \frac{x^2-2x-3}{x-3}&=\lim_{x\to 3}\frac{\cancel{(x-3)}(x+1)}{\cancel{x-3}}\\ &=\lim_{x\to 3}(x+1)\\ &=3+1\\ &=4 \end{aligned}$$
>
> 5)  $\displaystyle\lim_{x\to 25}\frac{x-25}{\sqrt{x}-5}$   
>     Direct substitution yields an indeterminate form. Since the denominator has a surd, we will rationalise the denominator by multiplying by its conjugate as follows $$\begin{aligned} \lim_{x\to 25}\frac{x-25}{\sqrt{x}-5}&=\lim_{x\to 25}\left( \frac{x-25}{\sqrt{x}-5}\times\frac{\sqrt{x}+5}{\sqrt{x}+5}\right)\\ &=\lim_{x\to 25}\frac{(x-25)(\sqrt{x}+5)}{\left(\sqrt{x}\right)^2-(5)^2 }\\ &=\lim_{x\to 25}\frac{\cancel{(x-25)}(\sqrt{x}+5)}{\cancel{(x-25)} }\\ &=\lim_{x\to 25}\sqrt{x}+5\\ &=\sqrt{25}+5\\ &=5+5 = 10 \end{aligned}$$

## Limits Involving Trigonometric Functions

### Core Insights

Mostly, limits that involve Trigonometric Functions are mostly evaluated by direct substitution. For instance; $$\begin{aligned}
    &\lim_{x\to a} \sin x = \sin a\\
    &\lim_{x\to a} \cos x = \cos a\\
    &\lim_{x\to a} \tan x = \tan a\\
    &\text{And so on...}
\end{aligned}$$ The exception comes in when the limit is an indeterminate form. In calculus, an **indeterminate form** is a limit expression (like $0/0$ or $\infty /\infty$) where direct substitution doesn’t reveal the limit’s value; the result could be zero, infinity, or any finite number, depending on the functions involved, requiring special techniques like [L’Hôpital’s Rule](https://tutorial.math.lamar.edu/classes/calci/lhospitalsrule.aspx) to evaluate its true limit[^2]. The most basic indeterminate forms are, $$\lim_{x\to 0} \frac{\sin x}{x} \quad \text{and} \quad \lim_{x\to 0}\frac{\cos x-1}{x}$$ Here, direct substitution in these expressions will result in $\frac{0}{0}$ which is undefined. Hence, we can use some basic tabular calculations to evaluate the limits as shown below.

### Table for $\displaystyle\lim_{x\to 0} \frac{\sin x}{x}$

| **Approaching from the left** |                    | **Approaching from the right** |                    |
|:-----------------------------:|:------------------:|:------------------------------:|:------------------:|
|              $x$              | $\frac{\sin x}{x}$ |              $x$               | $\frac{\sin x}{x}$ |
|            $-1.0$             |     $0.841471$     |             $1.0$              |     $0.841471$     |
|            $-0.5$             |     $0.958851$     |             $0.5$              |     $0.958851$     |
|            $-0.1$             |     $0.998334$     |             $0.1$              |     $0.998334$     |
|            $-0.01$            |     $0.999983$     |             $0.01$             |     $0.999983$     |
|           $-0.001$            |     $0.999999$     |            $0.001$             |     $0.999999$     |

*As $x \to 0$, we observe that $\frac{\sin x}{x} \to 1$*

From the table, we can observe that as $x$ approaches $0$ from both sides, the value of $\frac{\sin x}{x}$ approaches $1$. Therefore,

$$\lim_{x\to 0} \frac{\sin x}{x} = 1$$

### Table for $\displaystyle\lim_{x\to 0} \frac{\cos x - 1}{x}$

| **Approaching from the left** |                         | **Approaching from the right** |                         |
|:-----------------------------:|:-----------------------:|:------------------------------:|:-----------------------:|
|              $x$              | $\dfrac{\cos x - 1}{x}$ |              $x$               | $\dfrac{\cos x - 1}{x}$ |
|            $-1.0$             |       $0.459698$        |             $1.0$              |       $-0.459698$       |
|            $-0.5$             |       $0.244583$        |             $0.5$              |       $-0.244583$       |
|            $-0.1$             |       $0.049958$        |             $0.1$              |       $-0.049958$       |
|            $-0.01$            |       $0.005000$        |             $0.01$             |       $-0.005000$       |
|           $-0.001$            |       $0.000500$        |            $0.001$             |       $-0.000500$       |

*As $x \to 0$, we observe that $\frac{\cos x - 1}{x} \to 0$*

From the table, we can observe that as $x$ approaches $0$ from both sides, the value of $\frac{\cos x - 1}{x}$ approaches $0$. Therefore,

$$\lim_{x\to 0} \frac{\cos x - 1}{x} = 0$$

> [!NOTE]
> In addition, these results are also correct for some variations like $\displaystyle\lim_{x\to 0}\frac{x}{\sin x}=1$ for sine and $\displaystyle\lim_{x\to 0}\frac{1-\cos x}{x}=0$ for cosine. Thus, these various expressions can be used interchangeably and we should never get confused.

### Worked Examples

> [!QUESTION]
> Evaluate the following limits
>
> 1)  $\displaystyle\lim_{x\to 0}\frac{\cos x}{5 - 3x}$
>
> 2)  $\displaystyle\lim_{x\to \frac{\pi}{3}} \left( 2\sin x + \cos x \right)$
>
> 3)  $\displaystyle\lim_{x\to \frac{\pi}{2}} \frac{1+\sin x}{4+\cos x}$
>
> 4)  $\displaystyle\lim_{x\to 0} \left( 3\cos x - \sin x \right)$
>
> 5)  $\displaystyle\lim_{x\to \pi} \frac{2\cos x - 1}{x + 1}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x\to 0}\frac{\cos x}{5 - 3x}$   
>     The first thing we check here is the denominator. If the denominator is not equal to 0 at our point of limit evaluation, therefore, we will simply substitute the values in. $$\begin{aligned} \lim_{x\to 0}\frac{\cos x}{5 - 3x} &=\frac{\cos 0}{5-3(0)}\\ &=\frac{1}{5} \end{aligned}$$
>
> 2)  $\displaystyle\lim_{x\to \frac{\pi}{3}} \left( 2\sin x + \cos x \right)$   
>     Since sine and cosine are continuous functions for all real values of $x$, we can evaluate this limit by direct substitution.
>
>     Thus; $$\begin{aligned} \lim_{x\to \frac{\pi}{3}} \left( 2\sin x + \cos x \right) &= 2\sin\frac{\pi}{3} + \cos\frac{\pi}{3}\\ &= 2\left(\frac{\sqrt{3}}{2}\right) + \frac{1}{2}\\ &= \sqrt{3} + \frac{1}{2} \end{aligned}$$
>
> 3)  $\displaystyle\lim_{x\to \frac{\pi}{2}} \frac{1+\sin x}{4+\cos x}$   
>     We first examine the denominator at $x=\frac{\pi}{2}$. Since $\cos\frac{\pi}{2}=0$, the denominator is non-zero and direct substitution applies.
>
>     $$\begin{aligned} \lim_{x\to \frac{\pi}{2}} \frac{1+\sin x}{4+\cos x} &=\frac{1+\sin\frac{\pi}{2}}{4+\cos\frac{\pi}{2}}\\ &=\frac{1+1}{4+0}\\ &=\frac{2}{4}\\ &=\frac{1}{2} \end{aligned}$$
>
> 4)  $\displaystyle\lim_{x\to 0} \left( 3\cos x - \sin x \right)$   
>     Both sine and cosine are continuous[^3] at $x=0$. Hence, the limit can be evaluated by direct substitution.
>
>     Thus; $$\begin{aligned} \lim_{x\to 0} \left( 3\cos x - \sin x \right) &= 3\cos 0 - \sin 0\\ &= 3(1) - 0\\ &= 3 \end{aligned}$$
>
> 5)  $\displaystyle\lim_{x\to \pi} \frac{2\cos x - 1}{x + 1}$
>
>     We begin by checking the denominator at $x=\pi$. Since $x+1=\pi+1 \neq 0$, direct substitution is valid.
>
>     Thus; $$\begin{aligned} \lim_{x\to \pi} \frac{2\cos x - 1}{x + 1} &=\frac{2\cos\pi - 1}{\pi + 1}\\ &=\frac{2(-1) - 1}{\pi + 1}\\ &=\frac{-3}{\pi + 1} \end{aligned}$$

> [!QUESTION]
> Evaluate
>
> 1)  $\displaystyle \lim_{x \to 1} \frac{\sin(x-1)}{x^2 + x - 2}$
>
> 2)  $\displaystyle \lim_{x \to -5} \frac{x^2 + 3x - 10}{\sin(x+5)}$
>
> 3)  $\displaystyle \lim_{x \to 5} \frac{2\tan(x-5)}{x^2 - 6x + 5}$
>
> 4)  $\displaystyle \lim_{x \to -3} \frac{x^2 + 4x + 3}{5\tan(x+3)}$
>
> 5)  $\displaystyle \lim_{x \to 0} \frac{\sin 3x}{5x^3 - 4x}$

> [!SOLUTION]
> 1)  $\displaystyle \lim_{x \to 1} \frac{\sin(x-1)}{x^2 + x - 2}$   
>     Direct substitution gives $\frac{0}{0}$, which is an indeterminate form. To resolve this, we factor the denominator so that a common factor $(x-1)$ appears. This allows us to introduce the standard trigonometric limit $\displaystyle \lim_{\theta \to 0} \frac{\sin \theta}{\theta}$.
>
>     $$\begin{aligned} \lim_{x \to 1} \frac{\sin(x-1)}{x^2 + x - 2}&= \lim_{x \to 1} \frac{\sin(x-1)}{(x-1)(x+2)} \\ &= \lim_{x \to 1} \frac{\sin(x-1)}{(x-1)} \cdot \frac{1}{(x+2)} \\ &= \left[\lim_{x \to 1} \frac{\sin(x-1)}{(x-1)}\right] \left[\lim_{x \to 1} \frac{1}{(x+2)}\right] \\ &= \left[\lim_{\theta \to 0} \frac{\sin \theta}{\theta}\right] \left(\frac{1}{3}\right) \quad \text{change of variable } \theta = x-1 \\ &= (1)\left(\frac{1}{3}\right) = \frac{1}{3} \end{aligned}$$
>
> 2)  $\displaystyle \lim_{x \to -5} \frac{x^2 + 3x - 10}{\sin(x+5)}$   
>     Substituting directly gives the indeterminate form $\frac{0}{0}$. We therefore factor the numerator so that the expression $(x+5)$ appears, allowing us to apply the reciprocal sine limit.
>
>     $$\begin{aligned} \lim_{x \to -5} \frac{x^2 + 3x - 10}{\sin(x+5)}&= \lim_{x \to -5} \frac{(x+5)(x-2)}{\sin(x+5)} \\ &= \lim_{x \to -5} \frac{x+5}{\sin(x+5)} \cdot (x-2) \\ &= \left[\lim_{x \to -5} \frac{x+5}{\sin(x+5)}\right] \left[\lim_{x \to -5} (x-2)\right] \\ &= \left[\lim_{\theta \to 0} \frac{\theta}{\sin \theta}\right] (-7) \quad \text{change of variable } \theta = x+5 \\ &= (1)(-7) = -7 \end{aligned}$$
>
> 3)  $\displaystyle \lim_{x \to 5} \frac{2\tan(x-5)}{x^2 - 6x + 5}$   
>     Direct substitution gives $\frac{0}{0}$. We first factor the denominator and then rewrite the tangent function in terms of sine and cosine so that the standard sine limit can be applied.
>
>     $$\begin{aligned} \lim_{x \to 5} \frac{2\tan(x-5)}{x^2 - 6x + 5}&= \lim_{x \to 5} \frac{2\tan(x-5)}{(x-5)(x-1)} \\ &= \lim_{x \to 5} \frac{2\sin(x-5)}{(x-5)(x-1)\cos(x-5)} \\ &= \lim_{x \to 5} 2 \cdot \frac{\sin(x-5)}{(x-5)} \cdot \frac{1}{(x-1)\cos(x-5)} \\ &= 2 \left[\lim_{\theta \to 0} \frac{\sin \theta}{\theta}\right] \left[\frac{1}{(4)(1)}\right] \quad \text{change of variable } \theta = x-5 \\ &= \frac{1}{2} \end{aligned}$$
>
> 4)  $\displaystyle \lim_{x \to -3} \frac{x^2 + 4x + 3}{5\tan(x+3)}$   
>     This limit is also of the indeterminate form $\frac{0}{0}$. We factor the numerator and then express the tangent function so that the ratio $\frac{\theta}{\tan \theta}$ appears.
>
>     $$\begin{aligned} \lim_{x \to -3} \frac{x^2 + 4x + 3}{5\tan(x+3)}&= \lim_{x \to -3} \frac{(x+3)(x+1)}{5\tan(x+3)} \\ &= \lim_{x \to -3} \frac{x+3}{\tan(x+3)} \cdot \frac{x+1}{5} \\ &= \left[\lim_{\theta \to 0} \frac{\theta}{\tan \theta}\right] \left(-\frac{2}{5}\right) \quad \text{change of variable } \theta = x+3 \\ &= -\frac{2}{5} \end{aligned}$$
>
>     Some may notice that we let $\displaystyle\lim_{x\to 0}\frac{\theta}{\tan \theta}=1$. But can why, so here we go. We have seen from [Trigonometric Functions](trigonometry-functions-and-equations.md#trigonometric-functions) that $\tan \theta = \frac{\sin \theta}{\cos\theta}$. Therefore if we simplify, $$\frac{\theta}{\tan \theta}=\frac{\theta}{\frac{\sin \theta}{\cos\theta}}=\frac{\theta\cos\theta}{\sin \theta}=\left(\frac{\theta}{\sin \theta} \right) \cdot \cos \theta$$ Thus taking the limits as $\theta$ approaches $0$ gives $1$ from here.
>
> 5)  $\displaystyle \lim_{x \to 0} \frac{\sin 3x}{5x^3 - 4x}$   
>     Direct substitution again leads to $\frac{0}{0}$. We rewrite the expression so that the standard limit $\displaystyle \lim_{\theta \to 0} \frac{\sin \theta}{\theta}$ appears, then simplify the remaining algebraic expression.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{\sin 3x}{5x^3 - 4x}&= \lim_{x \to 0} \left(\frac{\sin 3x}{3x}\right) \left(\frac{3x}{5x^3 - 4x}\right) \\ &= \left[\lim_{\theta \to 0} \frac{\sin \theta}{\theta}\right] \left[\lim_{x \to 0} \frac{3}{5x^2 - 4}\right] \quad \text{change of variable } \theta = 3x \\ &= (1)\left(-\frac{3}{4}\right) = -\frac{3}{4} \end{aligned}$$

> [!QUESTION]
> Evaluate
>
> 1)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{x^2}$
>
> 2)  $\displaystyle \lim_{x \to 0} \frac{\cos 2x - 1}{x^2}$
>
> 3)  $\displaystyle \lim_{x \to 3} \frac{1-\cos(x-3)}{(x-3)^2}$
>
> 4)  $\displaystyle \lim_{x \to 0} \frac{3(1-\cos 4x)}{2x^2}$
>
> 5)  $\displaystyle \lim_{x \to 1} \frac{1-\cos(x-1)}{x^2 - 2x + 1}$

> [!SOLUTION]
> 1)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{x^2}$   
>     Direct substitution gives $\frac{0}{0}$, which is an indeterminate form. To evaluate this limit, we rewrite the numerator using a trigonometric identity. Consider a double angle equation for cosine $$\begin{aligned} &\cos 2x = 1- 2\sin^2 x \quad \text{ Make } 2\sin^2 x \text{ subject of the formula}\\ &2\sin^2 x = 1-\cos 2x \quad \text{divide the angles by 2}\\ &2\sin^2 \left(\frac{x}{2}\right) =1-\cos \left(\frac{\cancel{2}x}{\cancel{2}}\right)\\ &2\sin^2 \left(\frac{x}{2}\right) =1-\cos x \end{aligned}$$
>
>     We will then use this identity as follows $$\begin{aligned} \lim_{x \to 0} \frac{1-\cos x}{x^2} &= \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} \quad \text{(since } 1-\cos x = 2\sin^2\left(\tfrac{x}{2}\right)\text{)}\\ &= 2 \lim_{x \to 0} \left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2 \left(\frac{\left(\frac{x}{2}\right)^2}{x^2}\right)\\ &= 2 \cdot \frac{1}{4} \left[\lim_{x \to 0} \frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right]^2\\ &= 2 \cdot \frac{1}{4} \cdot (1)^2 \quad \text{since } \lim_{\theta \to 0} \frac{\sin \theta}{\theta} = 1\\ &= \frac{1}{2} \end{aligned}$$
>
>
>     This result is called a standard limit and this is what we will use for most questions in here. $$\lim_{x \to 0} \frac{1-\cos x}{x^2}=\frac{1}{2}$$
>
>
> 2)  $\displaystyle \lim_{x \to 0} \frac{\cos 2x - 1}{x^2}$   
>     Direct substitution gives $\frac{0}{0}$. We first rewrite the expression so that it matches the standard cosine limit.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{\cos 2x - 1}{x^2} &= -\lim_{x \to 0} \left( \frac{1-\cos 2x}{x^2}\cdot \frac{4}{4}\right)\\ &= -\lim_{x \to 0} \left(\frac{1-\cos 2x}{(2x)^2}\right)(4) \\ &= -4\left[\lim_{\theta \to 0} \frac{1-\cos \theta}{\theta^2}\right] \quad \text{change of variable } \theta = 2x \\ &= -4\left(\frac{1}{2}\right) = -2 \end{aligned}$$
>
> 3)  $\displaystyle \lim_{x \to 3} \frac{1-\cos(x-3)}{(x-3)^2}$   
>     Substituting directly gives $\frac{0}{0}$. We use a change of variable to reduce the expression to the standard cosine form.
>
>     $$\begin{aligned} \lim_{x \to 3} \frac{1-\cos(x-3)}{(x-3)^2} &= \lim_{\theta \to 0} \frac{1-\cos \theta}{\theta^2} \quad \text{change of variable } \theta = x-3 \\ &= \frac{1}{2} \end{aligned}$$
>
> 4)  $\displaystyle \lim_{x \to 0} \frac{3(1-\cos 4x)}{2x^2}$   
>     Direct substitution gives $\frac{0}{0}$. We rewrite the expression to isolate the cosine indeterminate form.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{3(1-\cos 4x)}{2x^2} &= \frac{3}{2} \lim_{x \to 0} \frac{1-\cos 4x}{x^2} \\ &= \frac{3}{2} \lim_{x \to 0} \left(\frac{1-\cos 4x}{(4x)^2}\right)(16) \\ &= \frac{3}{2} \cdot 16 \left[\lim_{\theta \to 0} \frac{1-\cos \theta}{\theta^2}\right] \quad \text{change of variable } \theta = 4x \\ &= \frac{3}{2} \cdot 16 \cdot \frac{1}{2} = 12 \end{aligned}$$
>
> 5)  $\displaystyle \lim_{x \to 1} \frac{1-\cos(x-1)}{x^2 - 2x + 1}$   
>     Direct substitution yields $\frac{0}{0}$. We first factor the denominator and then apply a change of variable.
>
>     $$\begin{aligned} \lim_{x \to 1} \frac{1-\cos(x-1)}{x^2 - 2x + 1} &= \lim_{x \to 1} \frac{1-\cos(x-1)}{(x-1)^2} \\ &= \lim_{\theta \to 0} \frac{1-\cos \theta}{\theta^2} \quad \text{change of variable } \theta = x-1 \\ &= \frac{1}{2} \end{aligned}$$

> [!QUESTION]
> Evaluate the following limits
>
> 1)  $\displaystyle \lim_{x \to 0} \frac{x}{\sin x}$
>
> 2)  $\displaystyle \lim_{t \to 0} \frac{\sin^3 t}{(2t)^3}$
>
> 3)  $\displaystyle \lim_{x \to 0} \frac{x \sin x}{x^2 + 1}$
>
> 4)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{x^{2/3}}$
>
> 5)  $\displaystyle \lim_{t \to 0} \frac{4t^2 + 3t\sin t}{t^2}$
>
> 6)  $\displaystyle \lim_{x \to 0} \frac{x\cot x}{1}$
>
> 7)  $\displaystyle \lim_{x \to 0} \frac{\sin 3x}{\sin 5x}$
>
> 8)  $\displaystyle \lim_{x \to 0} \frac{\sin^2(2x)}{x^2}$
>
> 9)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{\sin x}$
>
> 10) $\displaystyle \lim_{x \to 0} \frac{\cos x - 1}{x\sin x}$

> [!SOLUTION]
> 1)  $\displaystyle \lim_{x \to 0} \frac{x}{\sin x}$   
>     Direct substitution gives $\frac{0}{0}$, an indeterminate form. This limit is the reciprocal of the standard sine limit.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{x}{\sin x} &= \frac{1}{\lim_{x \to 0} \frac{\sin x}{x}} \\ &= \frac{1}{1} = 1 \end{aligned}$$
>
> 2)  $\displaystyle \lim_{t \to 0} \frac{\sin^3 t}{(2t)^3}$   
>     This is of the form $\frac{0}{0}$. We rewrite the expression so the standard sine limit appears.
>
>     $$\begin{aligned} \lim_{t \to 0} \frac{\sin^3 t}{(2t)^3} &= \left(\frac{\sin t}{t}\right)^3 \cdot \frac{1}{2^3} \\ &= (1)^3 \cdot \frac{1}{8} = \frac{1}{8} \end{aligned}$$
>
> 3)  $\displaystyle \lim_{x \to 0} \frac{x \sin x}{x^2 + 1}$   
>     Direct substitution gives $\frac{0}{1}$, which is determinate.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{x \sin x}{x^2 + 1} &= \frac{0 \cdot 0}{1} = 0 \end{aligned}$$
>
> 4)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{x^{2/3}}$   
>     Direct substitution gives $\frac{0}{0}$. We use the identity $1-\cos x = 2\sin^2\left(\frac{x}{2}\right)$.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{1-\cos x}{x^{2/3}} &= \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{x^{2/3}} \\ &= 2 \cdot \lim_{x \to 0} \left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2 \cdot \frac{(x/2)^2}{x^{2/3}} \\ &= 2 \cdot (1)^2 \cdot \frac{x^{4/3}}{4} = 0 \end{aligned}$$
>
> 5)  $\displaystyle \lim_{t \to 0} \frac{4t^2 + 3t\sin t}{t^2}$   
>     Direct substitution gives $\frac{0}{0}$. We split the fraction and simplify.
>
>     $$\begin{aligned} \lim_{t \to 0} \frac{4t^2 + 3t\sin t}{t^2} &= \lim_{t \to 0} \left(4 + 3\frac{\sin t}{t}\right) \\ &= 4 + 3(1) = 7 \end{aligned}$$
>
> 6)  $\displaystyle \lim_{x \to 0} x\cot x$   
>     This is of the form $\frac{0}{0}$. We rewrite cotangent in terms of sine and cosine.
>
>     $$\begin{aligned} \lim_{x \to 0} x\cot x &= \lim_{x \to 0} \frac{x\cos x}{\sin x} \\ &= \left(\lim_{x \to 0} \frac{x}{\sin x}\right) \left(\lim_{x \to 0} \cos x\right) \\ &= (1)(1) = 1 \end{aligned}$$
>
> 7)  $\displaystyle \lim_{x \to 0} \frac{\sin 3x}{\sin 5x}$   
>     Direct substitution gives $\frac{0}{0}$. We rewrite each sine term.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{\sin 3x}{\sin 5x} &= \frac{3x}{5x} \cdot \frac{\sin 3x}{3x} \cdot \frac{5x}{\sin 5x} \\ &= \frac{3}{5}(1)(1) = \frac{3}{5} \end{aligned}$$
>
> 8)  $\displaystyle \lim_{x \to 0} \frac{\sin^2(2x)}{x^2}$   
>     This is of the form $\frac{0}{0}$. We rewrite to use the sine limit.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{\sin^2(2x)}{x^2} &= \left(\frac{\sin 2x}{2x}\right)^2 \cdot 4 \\ &= (1)^2 \cdot 4 = 4 \end{aligned}$$
>
> 9)  $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{\sin x}$   
>     This is an indeterminate form $\frac{0}{0}$. Using the cosine identity:
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{1-\cos x}{\sin x} &= \lim_{x \to 0} \frac{2\sin^2\left(\frac{x}{2}\right)}{\sin x} \\ &= \lim_{x \to 0} \frac{2\sin\left(\frac{x}{2}\right)}{2\cos\left(\frac{x}{2}\right)} \\ &= \lim_{x \to 0} \tan\left(\frac{x}{2}\right) = 0 \end{aligned}$$
>
> 10) $\displaystyle \lim_{x \to 0} \frac{\cos x - 1}{x\sin x}$   
>     Direct substitution gives $\frac{0}{0}$. We rewrite the numerator using a cosine identity.
>
>     $$\begin{aligned} \lim_{x \to 0} \frac{\cos x - 1}{x\sin x} &= \lim_{x \to 0} \frac{-2\sin^2\left(\frac{x}{2}\right)}{x\sin x} \\ &= -\lim_{x \to 0} \frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}} \cdot \frac{\sin\left(\frac{x}{2}\right)}{\sin x} \\ &=\lim_{x\to 0}\left(\frac{\sin\frac{x}{2}}{\frac{x}{2}}\cdot\frac{\frac{x}{2}}{x}\cdot\frac{x}{\sin x}\right) \\ &=\lim_{x\to 0}\frac{\sin\frac{x}{2}}{\frac{x}{2}}\cdot \lim_{x\to 0}\frac{\cancel{x}^1}{2}\times \frac{\cancel{x}^1}{1}\cdot\lim_{x\to 0}\frac{\sin x}{x}\\ &= -(1)\left(\frac{1}{2}\right)(1) = -\frac{1}{2} \end{aligned}$$

