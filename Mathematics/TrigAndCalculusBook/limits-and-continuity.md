---
id: mathematics.calculus.limits-and-continuity
title: Limits and Continuity
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: draft
language: en
description: Limits, limits of trigonometric functions, infinite limits, continuity, the epsilon-delta definition and the squeeze theorem.
order: 2
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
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
>     Some may notice that we let $\displaystyle\lim_{x\to 0}\frac{\theta}{\tan \theta}=1$. But can why, so here we go. We have seen from [Trigonometric Functions](trigonometry.md#trigonometric-functions) that $\tan \theta = \frac{\sin \theta}{\cos\theta}$. Therefore if we simplify, $$\frac{\theta}{\tan \theta}=\frac{\theta}{\frac{\sin \theta}{\cos\theta}}=\frac{\theta\cos\theta}{\sin \theta}=\left(\frac{\theta}{\sin \theta} \right) \cdot \cos \theta$$ Thus taking the limits as $\theta$ approaches $0$ gives $1$ from here.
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

When we defined a limit in [Limit of a Function](#limit-of-a-function), we emphasized that $x \neq a$ in the expression $$\lim_{x \to a} f(x).$$ As a result, many examples illustrated the fact that a limit may exist even when the function $f(x)$ is undefined at $x = a$. In other cases, however, the limit was evaluated simply by substituting $a$ into the function. Such functions are said to **behave nicely** at the point $a$.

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

## The Formal Definition of a Limit

### Core Insights

In earlier discussions of limits, we relied on intuitive descriptions such as “approaching,” “getting closer to,” or “tending toward.” While these ideas are useful for building intuition, they are not precise enough to support rigorous mathematical arguments. In particular, intuition alone cannot explain why certain limits exist, why others fail to exist, or how limits behave under algebraic operations.

The formal definition of a limit was introduced to resolve this lack of precision. Rather than describing what happens *at* a point, the definition focuses on the behaviour of a function *near* that point. This distinction is essential, since limits are concerned with proximity, not evaluation.

### From Informal Language to Mathematical Precision

Statements such as “$f(x)$ gets close to $L$ when $x$ is close to $a$” are meaningful at an intuitive level, but they leave several questions unanswered:

- How close is “close”?

- How small must the change in $x$ be?

- How do we guarantee this closeness, regardless of how strict the requirement becomes?

The formal definition replaces vague language with precise, quantifiable conditions. Instead of speaking informally about closeness, it introduces two adjustable tolerances:

- one that controls how close $f(x)$ must be to the limit value,

- and one that controls how close $x$ must be to the point of approach.

These tolerances are denoted by the symbols $\varepsilon$ and $\delta$, respectively.

### The Roles of $\varepsilon$ and $\delta$

The symbol $\varepsilon$ represents an arbitrarily small positive number that specifies a desired level of accuracy in the output of the function. It measures how close $f(x)$ must be to the proposed limit value $L$.

The symbol $\delta$ represents a positive number that restricts how close $x$ must be to the point $a$ in order to achieve the required accuracy in $f(x)$.

The central idea of the definition is that for *every* choice of accuracy $\varepsilon$, no matter how small, it is possible to find a corresponding restriction $\delta$ that guarantees the desired closeness in function values.

The formal definition of a limit is a statement about implication. It does not describe a process, nor does it claim that $x$ ever reaches the point $a$. Instead, it asserts the following logical relationship:

> If $x$ is sufficiently close to $a$, but not equal to $a$, then $f(x)$ is guaranteed to be sufficiently close to $L$.

This structure emphasizes that the definition is concerned with *control*. The choice of $\delta$ depends on the required accuracy $\varepsilon$, and the validity of the limit rests on the existence of such a choice.

We now state the formal definition of a limit.

> [!DEFINITION] Formal Definition of a Limit
> Let $f$ be a function defined on an open interval containing $a$, except possibly at $a$ itself. We say that $$\lim_{x \to a} f(x) = L$$ if for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $$0 < |x - a| < \delta,$$ it follows that $$|f(x) - L| < \varepsilon.$$

This definition makes no reference to the value of $f(a)$. The limit depends solely on the behaviour of the function in a neighbourhood of $a$, not on its value at the point.

![These graphs show possible values of delta, given successively smaller choices of varepsilon.](../../resources/images/formalimitdef.webp)

*These graphs show possible values of $\delta$, given successively smaller choices of $\varepsilon$.*

> [!NOTE]
>
> Visit the applet on the link below to practice finding $\delta$ given small values of $\varepsilon$
>
> - [The Epsilon-Delta Definition of a Limit Link](https://www.geogebra.org/m/Kz7cJrQ7)
>

### Why the Definition Is Structured This Way

Each component of the definition plays a specific role:

- The condition $0 < |x - a|$ excludes the point $a$ itself.

- The inequality $|x - a| < \delta$ describes proximity in the input.

- The inequality $|f(x) - L| < \varepsilon$ describes proximity in the output.

- The phrase “for every $\varepsilon > 0$” ensures arbitrary precision.

- The phrase “there exists a $\delta > 0$” asserts that such precision is achievable.

Together, these elements formalize the intuitive idea of approaching a value without relying on informal language.

### A Note on Interpretation

It is important to recognize that the definition does not prescribe how $\delta$ should be chosen. It merely asserts that such a value must exist. The challenge in applying the definition lies not in understanding its statement, but in constructing suitable values of $\delta$ for different types of functions.

The next section is devoted entirely to this task. Rather than treating all functions alike, we develop systematic methods for designing $\delta$ based on the structure of the function under consideration.

#### Designing $\delta$ in the Formal Definition of Limits

The formal definition of a limit is universal in form, but its application is not uniform across all functions. While the statement $$\lim_{x \to a} f(x) = L$$ always means that values of $f(x)$ can be made arbitrarily close to $L$ by taking $x$ sufficiently close to $a$, the method used to construct an appropriate value of $\delta$ depends strongly on the algebraic structure of the function involved.

A common source of confusion among students is the impression that every $\varepsilon$–$\delta$ proof should follow the same sequence of algebraic steps. In practice, different classes of functions require different control strategies. The purpose of this section is to present several systematic methods for choosing $\delta$ that simplify the proof process and reduce unnecessary complexity.

Throughout this section, we adopt the following guiding principle:

> *The goal is not to find the smallest possible value of $\delta$, but to find a value of $\delta$ that works.*

### A Universal Starting Point

Every proof using the formal definition of a limit begins with the same objective: given an arbitrary $\varepsilon > 0$, we seek a corresponding $\delta > 0$ such that $$0 < |x - a| < \delta
\quad \Longrightarrow \quad
|f(x) - L| < \varepsilon.$$

The challenge lies in rewriting the expression $|f(x) - L|$ into a form that allows it to be controlled by a restriction on $|x - a|$. Once this dependence is made explicit, the construction of $\delta$ becomes a design problem rather than a guessing game.

### The Linear Comparison Principle

The simplest case arises when $|f(x) - L|$ can be expressed as a constant multiple of $|x - a|$. In such situations, the inequality $$|f(x) - L| \le C|x - a|$$ holds for some positive constant $C$ in a neighbourhood of $a$.

Whenever this form is achieved, the problem reduces immediately to the linear case. To ensure that $$C|x - a| < \varepsilon,$$ it suffices to require $$|x - a| < \frac{\varepsilon}{C}.$$

This observation serves as a foundational benchmark. Many more complicated limits are handled by reducing them, through algebraic manipulation and estimation, to this linear comparison.

### Absorbing a Factor with $\delta$

In many situations, the expression $|f(x) - L|$ can be factored so that $|x - a|$ appears explicitly as one of its factors. When this occurs, it is natural to let $\delta$ control that factor directly.

The remaining factor is then treated separately and bounded by restricting $x$ to lie within a small neighbourhood of $a$. This approach separates the problem into two distinct tasks:

- using $\delta$ to control proximity to $a$,

- bounding auxiliary expressions that remain finite near $a$.

This method emphasizes structure over algebraic manipulation and is particularly effective for polynomial expressions.

### Local Boundedness and Numerical Restrictions

A recurring idea in $\varepsilon$–$\delta$ proofs is the use of deliberate numerical restrictions on $\delta$, such as assuming $$\delta \le 1.$$

Such restrictions are not imposed to optimize the value of $\delta$, but to simplify inequalities and ensure that certain expressions remain bounded. By restricting $x$ to a small interval around $a$, many functions become locally bounded, allowing complicated expressions to be replaced by constants.

This technique highlights an important philosophical point: it is often advantageous to make $\delta$ smaller than necessary in order to make the argument clearer and more manageable.

### Protecting Denominators in Rational Expressions

When working with rational functions, special care must be taken to prevent denominators from becoming arbitrarily small. In these cases, the construction of $\delta$ proceeds in two stages.

First, $\delta$ is chosen to ensure that the denominator remains bounded away from zero. Only after this condition is secured does one attempt to control the numerator. This ordering reflects the fact that division by small quantities poses a greater risk to the inequality than moderate growth in the numerator.

Once the denominator is protected, the remaining expression typically reduces to a form suitable for linear comparison.

### Rationalisation for Root Functions

Expressions involving roots often obscure the dependence of $|f(x) - L|$ on $|x - a|$. In such cases, rationalisation is used to rewrite the expression in a more revealing form.

This process typically introduces $|x - a|$ in the numerator while producing an auxiliary expression in the denominator that must be bounded below. The resulting inequality can then be handled using the same ideas developed for rational functions.

The key insight is that root functions are not treated by squaring inequalities, but by algebraic restructuring.

### Choosing $\delta$ as a Minimum

In most nontrivial proofs, multiple conditions are imposed on $\delta$ throughout the argument. Rather than selecting one condition over another, the final value of $\delta$ is chosen as the minimum of all requirements: $$\delta = \min\{\delta_1, \delta_2, \dotsc, \delta_n\}.$$

This guarantees that all necessary inequalities hold simultaneously. The use of the minimum construction is a formal expression of the idea that $\delta$ must satisfy every restriction introduced during the proof.

### A Unifying Perspective

Despite their apparent differences, the methods described in this section follow a common conceptual pattern:

1.  Rewrite $|f(x) - L|$ to expose its dependence on $|x - a|$.

2.  Use $\delta$ to control that dependence.

3.  Restrict $x$ to a small neighbourhood of $a$ to bound remaining expressions.

4.  Combine all restrictions into a single choice of $\delta$.

Understanding this pattern transforms $\varepsilon$–$\delta$ proofs from mechanical procedures into logical constructions guided by the structure of the function.

> [!NOTE] Design Philosophy
> The effectiveness of a $\varepsilon$–$\delta$ proof is measured by clarity, not by algebraic complexity. A correct proof is one that explains why the limit holds, not one that merely verifies it.

### Worked Examples

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x\to 1}(2x+1)=3.$$

> [!SOLUTION]
> From the formal definition of a limit, we must show that for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $0 < |x - 1| < \delta,$ it follows that $|(2x+1) - 3| < \varepsilon$
>
> We begin by simplifying the expression $|f(x)-L|$ as shown below. $$|(2x+1) - 3| = |2x - 2| = 2|x - 1|.$$
>
> After simplification, we find that this expression is a constant multiple of $|x-1|$. Since $|x-1| < \delta$, it follows that $$|(2x+1) - 3| = 2|x - 1| < 2\delta.$$
>
> To ensure that $|(2x+1) - 3| < \varepsilon$, it is sufficient to require $2\delta < \varepsilon$. And after solving for $\delta$, we choose $$\delta = \frac{\varepsilon}{2}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$|(2x+1) - 3| = 2|x - 1| < 2\delta = \varepsilon.$$
>
> Therefore, $$\lim_{x\to 1}(2x+1)=3.$$ Apart from the algebraic way, we can also find the values of $\delta$ using geometric methods.
>
> ![This graph shows how we find delta geometrically](../../resources/images/example1.webp)
>
> *This graph shows how we find $\delta$ geometrically*

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 2}(3x - 2) = 4.$$

> [!SOLUTION]
> To prove this limit using the formal definition, we must show that for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $0 < |x - 2| < \delta$, it follows that $|(3x - 2) - 4| < \varepsilon$.
>
> We begin by simplifying the expression $|f(x) - L|$. $$|(3x - 2) - 4| = |3x - 6| = 3|x - 2|.$$
>
> Now assume that $|x - 2| < \delta$. Then $$|(3x - 2) - 4| = 3|x - 2| < 3\delta.$$
>
> In order to guarantee that $|(3x - 2) - 4| < \varepsilon$, it is sufficient to require that $3\delta < \varepsilon$. Solving for $\delta$, we choose $\delta = \frac{\varepsilon}{3}$.
>
> With this choice of $\delta$, whenever $0 < |x - 2| < \delta$, we have $$|(3x - 2) - 4| = 3|x - 2| < 3\delta = \varepsilon.$$
>
> Therefore, by the $\varepsilon$–$\delta$ definition of a limit, $$\lim_{x \to 2}(3x - 2) = 4.$$

> [!QUESTION]
> Prove that $\displaystyle\lim_{x\to 4} (2x-5)=3$

> [!SOLUTION]
> Assume that $\varepsilon>0$, we would like to find $\delta>0$ such that whenever $|x-4|<\delta$, then $|(2x-5)-3|<\varepsilon$. That is, we will simplify $|f(x)-L$ to get $$(2x-5)-3=2x-8=2(x-4)$$ This means that
>
> $$\begin{aligned} |2(x-4)|&<\varepsilon \\ 2|x-4|&<\varepsilon \\ |x-4|&<\frac{\varepsilon}{2} \end{aligned}$$ So, it means that we have to choose $\frac{\varepsilon}{2}$ and with this choice, whenever $0<|x-4|<\delta$, we have $$0<|x-4|<\frac{\varepsilon}{2}$$ Which simplifies to to $|2x-8|<\varepsilon$ which is $|f(x)-L|<\varepsilon$. Therefore, $$\lim_{x\to 4} (2x-5)=3$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 2} \frac{1}{x} = \frac{1}{2}.$$

> [!SOLUTION]
> Let $\varepsilon > 0$ be given. We want to find a $\delta > 0$ such that whenever $0 < |x - 2| < \delta$, it follows that $\left| \frac{1}{x} - \frac{1}{2} \right| < \varepsilon$. We simplify the expression: $$\left| \frac{1}{x} - \frac{1}{2} \right| = \left| \frac{2 - x}{2x} \right| = \frac{|x - 2|}{2|x|}.$$
>
> To control the denominator, we restrict $x$ to be close to $2$. Here, we will choose $\delta \le 1$. Thus, $|x - 2| < 1$ and implies that $-1 < x-2 < 1$, if we add $2$ on all sides of the inequality, we get $1< x<3$. From here, we will find the restriction of $\frac{1}{x}$ by taking reciprocals everywhere on the inequality and reversing the the signs. That is, $\frac{1}{1}>\frac{1}{x}>\frac{1}{3}$. Therefore, $-1<\frac{1}{x}<1$ and hence $|x| > 1$. Which means that, $$\frac{|x - 2|}{2|x|} \le \frac{|x - 2|}{2}.$$
>
> Now we need $\frac{|x - 2|}{2} < \varepsilon$, which is guaranteed if $|x - 2| < 2\varepsilon$. Thus, we choose $$\delta = \min\{1,\, 2\varepsilon\}.$$ With this choice, whenever $0 < |x - 2| < \delta$, we have $$\left| \frac{1}{x} - \frac{1}{2} \right| < \varepsilon.$$
>
> Hence, $$\lim_{x \to 2} \frac{1}{x} = \frac{1}{2}.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 1} \frac{x+1}{x} = 2.$$

> [!SOLUTION]
> Let $\varepsilon > 0$ be given. We must find a $\delta > 0$ such that $$0 < |x - 1| < \delta \quad \Rightarrow \quad \left| \frac{x+1}{x} - 2 \right| < \varepsilon.$$
>
> We simplify the expression $$\left| \frac{x+1}{x} - 2 \right| = \left| \frac{x+1 - 2x}{x} \right| = \left| \frac{1 - x}{x} \right| = \frac{|x - 1|}{|x|}=|x-1|\frac{1}{|x|}.$$
>
> From here, we just have to find the restriction of $\frac{1}{|x|}$. Choose $\delta \le \frac{1}{2}$ [^4]. Then $|x - 1| < \frac{1}{2}$ implies $-\frac{1}{2} < x-1 < \frac{1}{2}$. After adding 1 in the inequality and taking reciprocals, we get $$\frac{1}{2} < x < \frac{3}{2} \quad \Rightarrow \quad \frac{2}{1} >\frac{ 1}{x} > \frac{2}{3} \quad \Rightarrow \quad -2 < \frac{2}{3}<\frac{1}{x} <2$$
>
> Hence $\frac{1}{|x|} <2$.
>
> Therefore, $$|x-1|\frac{1}{|x|} \le 2|x - 1|.$$
>
> To guarantee $2|x - 1| < \varepsilon$, it suffices to require $|x - 1| < \frac{\varepsilon}{2}$.
>
> Thus, we choose $$\delta = \min\left\{\frac{1}{2},\, \frac{\varepsilon}{2}\right\}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$\left| \frac{x+1}{x} - 2 \right| < \varepsilon.$$
>
> Hence, $$\lim_{x \to 1} \frac{x+1}{x} = 2.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 1} \frac{x}{x+1} = \frac{1}{2}.$$

> [!SOLUTION]
> Let $\varepsilon > 0$. We want $$0 < |x - 1| < \delta \quad \Rightarrow \quad \left| \frac{x}{x+1} - \frac{1}{2} \right| < \varepsilon.$$
>
> We simplify: $$\left| \frac{x}{x+1} - \frac{1}{2} \right| = \left| \frac{2x - (x+1)}{2(x+1)} \right| = \frac{|x - 1|}{2|x+1|}.$$
>
> Restrict $x$ by choosing $\delta \le 1$. Then $|x - 1| < 1$, $-1<x-1<1$ and $0<x<2$ which implies that $1 < x+1 < 3$,so $|x+1| > 1$.
>
> Therefore, $$\frac{|x - 1|}{2|x+1|} \le \frac{|x - 1|}{2}.$$
>
> To ensure $\frac{|x - 1|}{2} < \varepsilon$, it is sufficient to require $|x - 1| < 2\varepsilon$.
>
> Thus, we choose $$\delta = \min\{1,\, 2\varepsilon\}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$\left| \frac{x}{x+1} - \frac{1}{2} \right| < \varepsilon.$$
>
> Therefore, $$\lim_{x \to 1} \frac{x}{x+1} = \frac{1}{2}.$$

> [!QUESTION]
> Prove the following limits
>
> 1)  $\displaystyle \lim_{x\to2} x^2 = 4$
>
> 2)  $\displaystyle \lim_{x\to -3} x^2 +4x +1=-2$
>
> 3)  $\displaystyle \lim_{x\to1} (x^2+2x)=3$
>
> 4)  $\displaystyle \lim_{x\to0} (x^2-3x)=0$
>
> 5)  $\displaystyle \lim_{x\to-1} (x^2+5x+6)=2$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want to find $\delta>0$ such that $$0<|x-2|<\delta \quad \Rightarrow \quad |x^2-4|<\varepsilon.$$ We simplify: $$|x^2-4|=|x-2||x+2|.$$ Choose $\delta\le1$. Then $|x-2|<1$ implies $1<x<3$, so $|x+2|<5$. Thus, $$|x^2-4|<5|x-2|.$$ To ensure $|x^2-4|<\varepsilon$, it suffices to require $$|x-2|<\frac{\varepsilon}{5}.$$ Therefore, choose $$\delta=\min\left\{1,\frac{\varepsilon}{5}\right\}.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x+3|<\delta \quad \Rightarrow \quad |x^2+4x+1+2|<\varepsilon.$$ Simplifying, $$|x^2+4x+3|=|(x+1)(x+3)|.$$ Choose $\delta\le1$. Then $|x+3|<1$ implies $-4<x<-2$, so $|x+1|<3$. Hence, $$|x^2+4x+3|<3|x+3|.$$ To guarantee this is less than $\varepsilon$, require $$|x+3|<\frac{\varepsilon}{3}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{3}\right\}.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad |(x^2+2x)-3|<\varepsilon.$$ Simplifying, $$|x^2+2x-3|=|(x-1)(x+3)|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $|x+3|<5$. Thus, $$|(x^2+2x)-3|<5|x-1|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{5}\right\}.$$
>
> 4)  Let $\varepsilon>0$. We want $$0<|x|<\delta \quad \Rightarrow \quad |x^2-3x|<\varepsilon.$$ Factor: $$|x^2-3x|=|x||x-3|.$$ Choose $\delta\le1$. Then $|x|<1$ implies $-1<x<1$, so $|x-3|<4$. Hence, $$|x^2-3x|<4|x|.$$ To guarantee $|x^2-3x|<\varepsilon$, it suffices to require $$|x|<\frac{\varepsilon}{4}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$
>
> 5)  Let $\varepsilon>0$. We want $$0<|x+1|<\delta \quad \Rightarrow \quad |(x^2+5x+6)-2|<\varepsilon.$$ Simplifying, $$|x^2+5x+4|=|(x+1)(x+4)|.$$ Choose $\delta\le1$. Then $|x+1|<1$ implies $-2<x<0$, so $|x+4|<4$. Thus, $$|(x^2+5x+6)-2|<4|x+1|.$$ To ensure this is less than $\varepsilon$, require $$|x+1|<\frac{\varepsilon}{4}.$$ Therefore, $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove the following limits
>
> 1)  $\displaystyle \lim_{x\to1} \frac{x^2-1}{x-1}=2$
>
> 2)  $\displaystyle \lim_{x\to2} \frac{x^2+2x-8}{x-2}=6$
>
> 3)  $\displaystyle \lim_{x\to-1} \frac{x^2+3x+2}{x+1}=1$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want to find $\delta>0$ such that $$0<|x-1|<\delta \quad \Rightarrow \quad \left|\frac{x^2-1}{x-1}-2\right|<\varepsilon.$$
>
>     For $x\neq1$, factor the numerator: $$\frac{x^2-1}{x-1}=\frac{(x-1)(x+1)}{x-1}=x+1.$$
>
>     Thus, $$\left|\frac{x^2-1}{x-1}-2\right|=|x+1-2|=|x-1|.$$
>
>     To ensure $|x-1|<\varepsilon$, simply choose $$\delta=\varepsilon.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x-2|<\delta \quad \Rightarrow \quad \left|\frac{x^2+2x-8}{x-2}-6\right|<\varepsilon.$$
>
>     Factor the numerator: $$\frac{x^2+2x-8}{x-2}=\frac{(x-2)(x+4)}{x-2}=x+4.$$
>
>     Thus, $$\left|\frac{x^2+2x-8}{x-2}-6\right|=|x+4-6|=|x-2|.$$
>
>     To guarantee this is less than $\varepsilon$, choose $$\delta=\varepsilon.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x+1|<\delta \quad \Rightarrow \quad \left|\frac{x^2+3x+2}{x+1}-1\right|<\varepsilon.$$
>
>     Factor the numerator: $$\frac{x^2+3x+2}{x+1}=\frac{(x+1)(x+2)}{x+1}=x+2.$$
>
>     Thus, $$\left|\frac{x^2+3x+2}{x+1}-1\right|=|x+2-1|=|x+1|.$$
>
>     To ensure $|x+1|<\varepsilon$, choose $$\delta=\varepsilon.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove the following limits
>
> 1)  $\displaystyle \lim_{x\to1} x^3 = 1$
>
> 2)  $\displaystyle \lim_{x\to-2} (x^3+2x^2)=0$
>
> 3)  $\displaystyle \lim_{x\to1} \frac{x^3-1}{x-1}=3$
>
> 4)  $\displaystyle \lim_{x\to2} \frac{x^3-8}{x-2}=12$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad |x^3-1|<\varepsilon.$$ Factor: $$|x^3-1|=|x-1||x^2+x+1|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $$|x^2+x+1|<7.$$ Hence, $$|x^3-1|<7|x-1|.$$ To ensure this is less than $\varepsilon$, require $$|x-1|<\frac{\varepsilon}{7}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{7}\right\}.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x+2|<\delta \quad \Rightarrow \quad |x^3+2x^2|<\varepsilon.$$ Factor: $$|x^3+2x^2|=|x^2||x+2|.$$ Choose $\delta\le1$. Then $|x+2|<1$ implies $-3<x<-1$, so $|x|<3$ and hence $|x^2|<9$. Thus, $$|x^3+2x^2|<9|x+2|.$$ To guarantee this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{9}\right\}.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad \left|\frac{x^3-1}{x-1}-3\right|<\varepsilon.$$ For $x\neq1$, factor the numerator: $$\frac{x^3-1}{x-1}=\frac{(x-1)(x^2+x+1)}{x-1}=x^2+x+1.$$ Thus, $$\left|\frac{x^3-1}{x-1}-3\right|=|x^2+x-2|=|(x-1)(x+2)|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $|x+2|<4$. Therefore, $$|(x-1)(x+2)|<4|x-1|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$
>
> 4)  Let $\varepsilon>0$. We want $$0<|x-2|<\delta \quad \Rightarrow \quad \left|\frac{x^3-8}{x-2}-12\right|<\varepsilon.$$ Factor the numerator: $$\frac{x^3-8}{x-2}=\frac{(x-2)(x^2+2x+4)}{x-2}=x^2+2x+4.$$ Thus, $$\left|\frac{x^3-8}{x-2}-12\right|=|x^2+2x-8|=|(x-2)(x+4)|.$$ Choose $\delta\le1$. Then $|x-2|<1$ implies $1<x<3$, so $|x+4|<7$. Hence, $$|(x-2)(x+4)|<7|x-2|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{7}\right\}.$$

> [!QUESTION]
> Use the formal definition of an infinite limit to prove the following:
>
> 1)  $\displaystyle \lim_{x\to2} \frac{1}{(x-2)^2}=+\infty$
>
> 2)  $\displaystyle \lim_{x\to-1} \frac{1}{x+1}=-\infty$
>
> 3)  $\displaystyle \lim_{x\to0} \frac{x^2+1}{x^2}=+\infty$

> [!SOLUTION]
> 1)  We recall that $$\lim_{x\to2} f(x)=+\infty$$ means that for every $M>0$, there exists $\delta>0$ such that $$0<|x-2|<\delta \quad \Rightarrow \quad f(x)>M.$$
>
>     Let $M>0$ be given. We want $$\frac{1}{(x-2)^2}>M.$$ This inequality is equivalent to $$(x-2)^2<\frac{1}{M}.$$ Taking square roots, $$|x-2|<\frac{1}{\sqrt{M}}.$$ Thus, we choose $$\delta=\frac{1}{\sqrt{M}}.$$ With this choice, whenever $0<|x-2|<\delta$, we have $$\frac{1}{(x-2)^2}>M.$$ Therefore, $$\lim_{x\to2} \frac{1}{(x-2)^2}=+\infty.$$
>
> 2)  We recall that $$\lim_{x\to-1} f(x)=-\infty$$ means that for every $M>0$, there exists $\delta>0$ such that $$0<|x+1|<\delta \quad \Rightarrow \quad f(x)<-M.$$
>
>     Let $M>0$ be given. We want $$\frac{1}{x+1}<-M.$$ This inequality is satisfied when $$0<x+1<\frac{1}{M}.$$ Thus, we restrict $x$ to values greater than $-1$, and choose $$\delta=\frac{1}{M}.$$ With this choice, whenever $0<x+1<\delta$, we have $$\frac{1}{x+1}<-M.$$ Therefore, $$\lim_{x\to-1} \frac{1}{x+1}=-\infty.$$
>
> 3)  We want to prove $$\lim_{x\to0} \frac{x^2+1}{x^2}=+\infty.$$ Let $M>0$ be given. Observe that $$\frac{x^2+1}{x^2}=\frac{1}{x^2}+1.$$ Since $\frac{1}{x^2}>0$, it suffices to require $$\frac{1}{x^2}>M.$$ This inequality holds whenever $$x^2<\frac{1}{M},$$ or equivalently, $$|x|<\frac{1}{\sqrt{M}}.$$ Thus, choose $$\delta=\frac{1}{\sqrt{M}}.$$ With this choice, whenever $0<|x|<\delta$, we obtain $$\frac{x^2+1}{x^2}>M.$$ Hence, $$\lim_{x\to0} \frac{x^2+1}{x^2}=+\infty.$$

> [!QUESTION]
> Use the formal definition of limits at infinity to prove the following:
>
> 1)  $\displaystyle \lim_{x\to\infty} \frac{1}{x}=0$
>
> 2)  $\displaystyle \lim_{x\to\infty} \frac{3}{x^2}=0$
>
> 3)  $\displaystyle \lim_{x\to\infty} \frac{x^2+1}{x^2}=1$
>
> 4)  $\displaystyle \lim_{x\to\infty} \frac{2x^3+1}{x^3}=2$

> [!SOLUTION]
> 1)  Recall that $$\lim_{x\to\infty} f(x)=L$$ means that for every $\varepsilon>0$, there exists $N>0$ such that $$x>N \quad \Rightarrow \quad |f(x)-L|<\varepsilon.$$
>
>     Let $\varepsilon>0$ be given. We want $$\left|\frac{1}{x}-0\right|<\varepsilon,$$ which is equivalent to $$\frac{1}{x}<\varepsilon.$$ This inequality holds whenever $$x>\frac{1}{\varepsilon}.$$ Thus, we choose $$N=\frac{1}{\varepsilon}.$$ With this choice, whenever $x>N$, we have $$\left|\frac{1}{x}\right|<\varepsilon.$$ Hence, $$\lim_{x\to\infty} \frac{1}{x}=0.$$
>
> 2)  Let $\varepsilon>0$. We want $$\left|\frac{3}{x^2}\right|<\varepsilon.$$ This is equivalent to $$\frac{3}{x^2}<\varepsilon,$$ or $$x^2>\frac{3}{\varepsilon}.$$ Thus, it suffices to require $$x>\sqrt{\frac{3}{\varepsilon}}.$$ Choose $$N=\sqrt{\frac{3}{\varepsilon}}.$$ Then for all $x>N$, $$\left|\frac{3}{x^2}\right|<\varepsilon.$$ Therefore, $$\lim_{x\to\infty} \frac{3}{x^2}=0.$$
>
> 3)  Let $\varepsilon>0$. We want $$\left|\frac{x^2+1}{x^2}-1\right|<\varepsilon.$$ Simplifying, $$\left|\frac{x^2+1}{x^2}-1\right| =\left|\frac{1}{x^2}\right|.$$ Thus, we require $$\frac{1}{x^2}<\varepsilon,$$ which holds whenever $$x>\frac{1}{\sqrt{\varepsilon}}.$$ Choose $$N=\frac{1}{\sqrt{\varepsilon}}.$$ Then for all $x>N$, $$\left|\frac{x^2+1}{x^2}-1\right|<\varepsilon.$$ Hence, $$\lim_{x\to\infty} \frac{x^2+1}{x^2}=1.$$
>
> 4)  Let $\varepsilon>0$. We want $$\left|\frac{2x^3+1}{x^3}-2\right|<\varepsilon.$$ Simplifying, $$\left|\frac{2x^3+1}{x^3}-2\right| =\left|\frac{1}{x^3}\right|.$$ Thus, it suffices to require $$\frac{1}{x^3}<\varepsilon,$$ which holds whenever $$x>\frac{1}{\varepsilon^{1/3}}.$$ Choose $$N=\frac{1}{\varepsilon^{1/3}}.$$ Then for all $x>N$, $$\left|\frac{2x^3+1}{x^3}-2\right|<\varepsilon.$$ Therefore, $$\lim_{x\to\infty} \frac{2x^3+1}{x^3}=2.$$

## The Squeeze Theorem

### Core Insights

In our study of limits, we frequently encounter expressions whose direct evaluation is either undefined or algebraically intractable. In such cases, it can be useful to compare the function of interest with two simpler functions whose limits are already known. If both of these simpler functions approach the same value, then so must the function trapped between them. This idea is captured precisely by the *Squeeze Theorem*.

#### Motivating the Idea

Consider a function $g(x)$ whose limit at some point $x = a$ is difficult to evaluate directly. Suppose, however, that we can find two functions $f(x)$ and $h(x)$ such that

$$f(x) \leq g(x) \leq h(x)$$

for all $x$ near $a$. If both $f(x)$ and $h(x)$ approach the same limit $L$ as $x \to a$, then $g(x)$ is *squeezed* between them and must also approach $L$.

![The function g(x) is squeezed between f(x) and h(x). As x to a, both bounding functions approach L, forcing g(x) to L.](../../resources/images/fig-062.svg)

*The function $g(x)$ is squeezed between $f(x)$ and $h(x)$. As $x \to a$, both bounding functions approach $L$, forcing $g(x) \to L$.*

In the figure, the function $g(x)$ oscillates between $f(x)$ and $h(x)$, yet because neither bound can escape the value $L$ at $x = a$, neither can $g(x)$. This geometric picture motivates the formal statement of the theorem.

#### Formal Statement

> [!THEOREM] The Squeeze Theorem
> Let $f$, $g$, and $h$ be functions defined on an open interval containing $x = a$, except possibly at $x = a$ itself. Suppose that $$f(x) \leq g(x) \leq h(x)$$ for all $x$ in that interval. If $$\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L,$$ then $$\lim_{x \to a} g(x) = L.$$

The condition $f(x) \leq g(x) \leq h(x)$ need only hold *near* $x = a$, not necessarily at $x = a$ itself. What happens at the point is irrelevant to the value of a limit; only the behaviour in the surrounding neighbourhood matters.

> [!NOTE]
>
> The Squeeze Theorem is sometimes called the **Sandwich Theorem** or the **Pinching Theorem**. All three names describe the same result: the function $g(x)$ is trapped between two bounds that converge to the same limit, leaving $g(x)$ no choice but to converge as well.
>

#### Why Direct Substitution Fails Here

The most important application of the Squeeze Theorem arises when a function of the form

$$g(x) = \text{(bounded expression)} \cdot \text{(expression} \to 0\text{)}$$

is encountered. A representative example is

$$g(x) = x^2 \sin\!\left(\frac{1}{x}\right), \qquad x \neq 0.$$

Direct substitution of $x = 0$ is not possible, since $\sin\!\left(\tfrac{1}{x}\right)$ is undefined there. Moreover, $\sin\!\left(\tfrac{1}{x}\right)$ oscillates infinitely rapidly as $x \to 0$, so no algebraic manipulation will resolve the expression.

The key observation is that, regardless of its argument, the sine function satisfies $$-1 \leq \sin\!\left(\tfrac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$

Since $x^2 \geq 0$, we may multiply through by $x^2$ without reversing the inequalities: $$-x^2 \leq x^2\sin\!\left(\tfrac{1}{x}\right) \leq x^2.$$

Now the bounding functions are $f(x) = -x^2$ and $h(x) = x^2$, and both satisfy $$\lim_{x \to 0}(-x^2) = 0 \quad \text{and} \quad \lim_{x \to 0}(x^2) = 0.$$

By the Squeeze Theorem, it follows that $$\lim_{x \to 0} x^2 \sin\!\left(\frac{1}{x}\right) = 0.$$

![The function g(x) = x^2sin!left(tfrac{1}{x}right) oscillates between the bounds f(x)=-x^2 and h(x)=x^2. As xto 0, both b](../../resources/images/fig-063.svg)

*The function $g(x) = x^2\sin\!\left(\tfrac{1}{x}\right)$ oscillates between the bounds $f(x)=-x^2$ and $h(x)=x^2$. As $x\to 0$, both bounds converge to zero, squeezing $g(x) \to 0$.*

The figure illustrates this concretely. The rapid oscillation of $g(x)$ is clearly visible, yet the parabolic bounds confine it entirely. At $x = 0$, the corridor closes, and the limit is zero.

#### Identifying When to Apply the Squeeze Theorem

Not every limit requires the Squeeze Theorem. The following indicators suggest that it may be the appropriate tool:

- The function involves a **bounded factor**, such as $\sin$, $\cos$, or any expression constrained to a finite interval.

- This bounded factor is multiplied by a **factor that tends to zero**, such as $x$, $x^2$, or $|x|$.

- Direct substitution produces an **indeterminate form** or is undefined due to oscillation.

When these features are present, the strategy is to isolate the bounded factor using a known inequality such as $$-1 \leq \sin(\theta) \leq 1 \quad \text{or} \quad -1 \leq \cos(\theta) \leq 1,$$ and then construct the two bounding functions by multiplying through by the remaining factor. Care must be taken with **sign**: if the multiplying factor is non-negative, the inequality direction is preserved; if it is non-positive, the direction reverses.

> [!NOTE] Key Idea
> The Squeeze Theorem does not require us to find the exact behaviour of a complicated function. It only requires us to confine it between two simpler functions that share a common limit. The complicated function is then forced to follow.

#### An Important Trigonometric Limit

One of the most significant consequences of the Squeeze Theorem is the following result, which forms the foundation for differentiating trigonometric functions.

> [!THEOREM]
> $$\lim_{\theta \to 0} \frac{\sin\theta}{\theta} = 1.$$

> [!PROOF]
> Consider the unit circle, and let $\theta$ be a small positive angle measured in radians. Comparing the areas of the triangle $OAP$, the circular sector $OAP$, and the triangle $OAT$ (where $T$ is the point where the tangent at $A$ meets the line $OP$ extended), we obtain
>
> $$\frac{1}{2}\sin\theta \leq \frac{1}{2}\theta \leq \frac{1}{2}\tan\theta.$$
>
> Dividing through by $\tfrac{1}{2}\sin\theta > 0$ gives
>
> $$1 \leq \frac{\theta}{\sin\theta} \leq \frac{1}{\cos\theta}.$$
>
> Taking reciprocals and reversing the inequalities,
>
> $$\cos\theta \leq \frac{\sin\theta}{\theta} \leq 1.$$
>
> Since $\lim_{\theta\to 0}\cos\theta = 1$ and $\lim_{\theta\to 0}1 = 1$, the Squeeze Theorem gives
>
> $$\lim_{\theta \to 0}\frac{\sin\theta}{\theta} = 1.$$
>
> A symmetric argument covers $\theta < 0$, so the two-sided limit holds.

> [!NOTE]
>
> This limit is only valid when $\theta$ is measured in **radians**. If degrees are used, the result changes by a constant factor of $\dfrac{\pi}{180}$. Throughout this text, all trigonometric arguments are assumed to be in radians.
>

A closely related result, also derivable using the Squeeze Theorem and the limit above, is

$$\lim_{\theta \to 0} \frac{1 - \cos\theta}{\theta} = 0.$$

Both limits will appear repeatedly when we later differentiate $\sin x$ and $\cos x$ from first principles.

### Worked Examples

> [!QUESTION]
> Evaluate the following limits using the Squeeze Theorem:
>
> 1)  $\displaystyle\lim_{x \to 0} x^2 \cos\!\left(\dfrac{1}{x}\right)$
>
> 2)  $\displaystyle\lim_{x \to 0} x\sin\!\left(\dfrac{1}{x}\right)$
>
> 3)  $\displaystyle\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\dfrac{1}{x}\right)$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{\sin x}{x}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x \to 0} x^2 \cos\!\left(\frac{1}{x}\right)$  
>     Direct substitution is not possible since $\cos\!\left(\tfrac{1}{x}\right)$ is undefined at $x = 0$. However, we know that $$-1 \leq \cos\!\left(\frac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$ Since $x^2 \geq 0$, multiplying through by $x^2$ preserves the inequality: $$-x^2 \leq x^2\cos\!\left(\frac{1}{x}\right) \leq x^2.$$ The bounding functions satisfy $$\lim_{x \to 0}(-x^2) = 0 \quad \text{and} \quad \lim_{x \to 0}(x^2) = 0.$$ By the Squeeze Theorem, $$\lim_{x \to 0} x^2\cos\!\left(\frac{1}{x}\right) = 0.$$
>
> 2)  $\displaystyle\lim_{x \to 0} x\sin\!\left(\frac{1}{x}\right)$  
>     Again, direct substitution fails. Using the bound on sine, $$-1 \leq \sin\!\left(\frac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$ Since we are considering all $x$ near zero, $x$ may be positive or negative. We instead use the absolute value form. Multiplying through by $|x| \geq 0$, $$-|x| \leq x\sin\!\left(\frac{1}{x}\right) \leq |x|.$$ Since $\lim_{x \to 0}(-|x|) = 0$ and $\lim_{x \to 0}|x| = 0$, the Squeeze Theorem gives $$\lim_{x \to 0} x\sin\!\left(\frac{1}{x}\right) = 0.$$
>
> 3)  $\displaystyle\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\frac{1}{x}\right)$   
>     This is a one-sided limit from the right, so $x > 0$ and $\sqrt{x}$ is well defined. Since $$-1 \leq \sin\!\left(\frac{1}{x}\right) \leq 1,$$ and $\sqrt{x} \geq 0$ for $x > 0$, multiplying through gives $$-\sqrt{x} \leq \sqrt{x}\,\sin\!\left(\frac{1}{x}\right) \leq \sqrt{x}.$$ As $x \to 0^+$, both $-\sqrt{x} \to 0$ and $\sqrt{x} \to 0$. By the Squeeze Theorem, $$\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\frac{1}{x}\right) = 0.$$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{\sin x}{x}$  
>     As $x \to \infty$, the numerator $\sin x$ oscillates between $-1$ and $1$ and does not settle to a value, so the limit cannot be found by direct inspection of the numerator alone. However, since $$-1 \leq \sin x \leq 1 \quad \text{for all } x,$$ and $x > 0$ for large $x$, dividing through by $x$ preserves the inequality: $$-\frac{1}{x} \leq \frac{\sin x}{x} \leq \frac{1}{x}.$$ Since $\lim_{x \to \infty}\!\left(-\dfrac{1}{x}\right) = 0$ and $\lim_{x \to \infty}\dfrac{1}{x} = 0$, the Squeeze Theorem gives $$\lim_{x \to \infty} \frac{\sin x}{x} = 0.$$

> [!QUESTION]
> Evaluate the following limits:
>
> 1)  $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{x}$
>
> 2)  $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 7x}$
>
> 3)  $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x}$
>
> 4)  $\displaystyle\lim_{x \to 0} \frac{\tan x}{x}$

> [!SOLUTION]
> These limits all reduce to the standard result $\displaystyle\lim_{\theta \to 0}
> \dfrac{\sin\theta}{\theta} = 1$ through suitable substitution and algebraic manipulation.
>
> 1)  $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{x}$  
>     We rewrite the expression to introduce the standard form. Multiplying and dividing by $5$, $$\frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x}.$$ Let $u = 5x$. As $x \to 0$, we have $u \to 0$. Therefore, $$\lim_{x \to 0} \frac{\sin 5x}{x} = 5\lim_{u \to 0}\frac{\sin u}{u} = 5 \cdot 1 = 5.$$
>
> 2)  $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 7x}$  
>     We rewrite the expression by introducing each standard form separately: $$\frac{\sin 3x}{\sin 7x} = \frac{\sin 3x}{3x} \cdot \frac{7x}{\sin 7x} \cdot \frac{3x}{7x} = \frac{3}{7} \cdot \frac{\sin 3x}{3x} \cdot \frac{7x}{\sin 7x}.$$ As $x \to 0$, both $\dfrac{\sin 3x}{3x} \to 1$ and $\dfrac{7x}{\sin 7x} \to 1$. Hence, $$\lim_{x \to 0}\frac{\sin 3x}{\sin 7x} = \frac{3}{7} \cdot 1 \cdot 1 = \frac{3}{7}.$$
>
> 3)  $\displaystyle\lim_{x \to 0} \frac{1-\cos x}{x}$  
>     Direct substitution gives $\tfrac{0}{0}$, an indeterminate form. We multiply numerator and denominator by the conjugate $(1 + \cos x)$: $$\frac{1 - \cos x}{x} = \frac{(1-\cos x)(1+\cos x)}{x(1+\cos x)} = \frac{1-\cos^2 x}{x(1+\cos x)} = \frac{\sin^2 x}{x(1+\cos x)}.$$ We now separate this into the standard form: $$\frac{\sin^2 x}{x(1+\cos x)} = \frac{\sin x}{x} \cdot \frac{\sin x}{1 + \cos x}.$$ Taking the limit, $$\lim_{x \to 0}\frac{1-\cos x}{x} = \lim_{x \to 0}\frac{\sin x}{x} \cdot \lim_{x \to 0}\frac{\sin x}{1+\cos x} = 1 \cdot \frac{0}{1+1} = 0.$$
>
> 4)  $\displaystyle\lim_{x \to 0} \frac{\tan x}{x}$  
>     Replacing $\tan x$ with $\dfrac{\sin x}{\cos x}$, $$\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x}.$$ Taking the limit, $$\lim_{x \to 0}\frac{\tan x}{x} = \lim_{x \to 0}\frac{\sin x}{x} \cdot \lim_{x \to 0}\frac{1}{\cos x} = 1 \cdot \frac{1}{\cos 0} = 1 \cdot 1 = 1.$$

> [!QUESTION]
> Use the Squeeze Theorem to evaluate the following limits:
>
> 1)  $\displaystyle\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}
>             \right)\right]$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{2 + \sin x}{x}$
>
> 3)  $\displaystyle\lim_{x \to 0^+} x\left\lfloor \frac{1}{x} \right\rfloor$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{x + \cos x}{x}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}\right)
>         \right]$  
>     Let $u = x - 3$, so the limit becomes $\displaystyle\lim_{u \to 0}
>         u^2\cos\!\left(\tfrac{1}{u}\right)$. Using the bound on cosine, $$-1 \leq \cos\!\left(\frac{1}{u}\right) \leq 1.$$ Since $u^2 \geq 0$, multiplying through gives $$-u^2 \leq u^2\cos\!\left(\frac{1}{u}\right) \leq u^2.$$ Both bounds tend to zero as $u \to 0$, so by the Squeeze Theorem, $$\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}\right)\right] = 0.$$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{2 + \sin x}{x}$  
>     Since $-1 \leq \sin x \leq 1$, we have $1 \leq 2 + \sin x \leq 3$. Dividing through by $x > 0$, $$\frac{1}{x} \leq \frac{2+\sin x}{x} \leq \frac{3}{x}.$$ Since $\displaystyle\lim_{x\to\infty}\frac{1}{x} = 0$ and $\displaystyle\lim_{x\to\infty}\frac{3}{x} = 0$, the Squeeze Theorem gives $$\lim_{x \to \infty}\frac{2+\sin x}{x} = 0.$$
>
> 3)  $\displaystyle\lim_{x \to 0^+} x\!\left\lfloor\frac{1}{x}\right\rfloor$   
>     Recall that for any real number $t$, the floor function satisfies $t - 1 < \lfloor t \rfloor \leq t$. Setting $t = \dfrac{1}{x}$, $$\frac{1}{x} - 1 < \left\lfloor\frac{1}{x}\right\rfloor \leq \frac{1}{x}.$$ Since $x > 0$, multiplying through by $x$ preserves the inequality: $$1 - x < x\!\left\lfloor\frac{1}{x}\right\rfloor \leq 1.$$ As $x \to 0^+$, the lower bound $1 - x \to 1$ and the upper bound is constantly $1$. By the Squeeze Theorem, $$\lim_{x \to 0^+} x\!\left\lfloor\frac{1}{x}\right\rfloor = 1.$$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{x + \cos x}{x}$  
>     We bound $\cos x$ using $-1 \leq \cos x \leq 1$, giving $$x - 1 \leq x + \cos x \leq x + 1.$$ Dividing through by $x > 0$, $$1 - \frac{1}{x} \leq \frac{x + \cos x}{x} \leq 1 + \frac{1}{x}.$$ Since $\displaystyle\lim_{x\to\infty}\!\left(1 - \frac{1}{x}\right) = 1$ and $\displaystyle\lim_{x\to\infty}\!\left(1 + \frac{1}{x}\right) = 1$, the Squeeze Theorem gives $$\lim_{x \to \infty}\frac{x + \cos x}{x} = 1.$$
>
>
> At this stage, the key skill to develop is **recognising the structure** of a limit before choosing a method. When a function involves a bounded oscillating factor multiplied by something tending to zero, the Squeeze Theorem is almost always the correct approach. For limits of the form $\dfrac{\sin(\cdot)}{(\cdot)}$, the standard result $\lim_{\theta\to 0}\dfrac{\sin\theta}{\theta}=1$ should be the first tool reached for.
>

## Summary

Limits describe the behaviour of a function as its input approaches a particular value, forming the foundation of calculus. They allow us to analyse functions at points where direct substitution may fail, such as near discontinuities, infinity, or undefined expressions. By studying limits, we understand ideas like continuity, asymptotic behaviour, and rates of change. Techniques range from direct substitution and algebraic simplification to trigonometric identities and formal $\varepsilon$–$\delta$ arguments. Ultimately, limits provide the rigorous language needed to define derivatives and integrals and to model real-world phenomena accurately.

## Chapter Review Exercise

For exercises 1–2, consider the function $f(x) = \frac{x^2-1}{|x-1|}$.

1.  Complete the following table for the function. Round your solutions to four decimal places.

    |  $x$   | $f(x)$ |  $x$   | $f(x)$ |
    |:------:|:------:|:------:|:------:|
    |  0.9   |  a\.   |  1.1   |  e\.   |
    |  0.99  |  b\.   |  1.01  |  f\.   |
    | 0.999  |  c\.   | 1.001  |  g\.   |
    | 0.9999 |  d\.   | 1.0001 |  h\.   |

2.  What do your results in the preceding exercise indicate about the two-sided limit $\displaystyle\lim_{x \to 1} f(x)$? Explain your response.

In exercises 3–6, consider the graph of the function $y = f(x)$ shown here. Which of the statements about $y = f(x)$ are true and which are false? Explain why a statement is false.

![Graph of f(x)](../../resources/images/lim-ex1.webp)

*Graph of $f(x)$*

3.  $\displaystyle\lim_{x \to 10} f(x) = 0$

4.  $\displaystyle\lim_{x \to -2^+} f(x) = 3$

5.  $\displaystyle\lim_{x \to -8} f(x) = f(-8)$

6.  $\displaystyle\lim_{x \to 6} f(x) = 5$

In exercises 7–21, evaluate each limit if they exist

7.  $\displaystyle\lim_{x \to 0} (4x^2 - 2x + 3)$

8.  $\displaystyle\lim_{x \to 1} \frac{\sqrt{x+3} + 5}{3x^2}$

9.  $\displaystyle\lim_{x \to 1} \frac{4 - 7x}{x^2}$

10. $\displaystyle\lim_{x \to -1} (9x + 1)^2$

11. $\displaystyle\lim_{x \to 4} (8 - 3x + 12x^2)$

12. $\displaystyle\lim_{t \to 3} \frac{t^4 + 4t}{t^2 + 1}$

13. $\displaystyle\lim_{x \to 5} \frac{x^2 - 25}{x^2 + 2x - 15}$

14. $\displaystyle\lim_{x \to -2} \frac{2x^2 - 17x + 8}{x - 5}$

15. $\displaystyle\lim_{y \to 7} \frac{y^2 - 4y - 21}{3y^2 - 17y - 28}$

16. $\displaystyle\lim_{h \to 0} \frac{(a + h)^3 - 36}{h}$

17. $\displaystyle\lim_{x \to 1} \frac{\sqrt{x} - 2}{x - 1}$

18. $\displaystyle\lim_{x \to -3} \frac{\sqrt{2x + 22} - 4}{x + 3}$

19. $\displaystyle\lim_{x \to 0} \frac{x}{3 - \sqrt{x + 9}}$

20. Given the function $$f(x) = \begin{cases}
        7 - 4x & x < 1 \\
        x^2 + 2 & x \geq 1
    \end{cases}$$

    Evaluate the following limits, if they exist.

    1)  $\displaystyle\lim_{x \to 1^-} f(x)$

    2)  $\displaystyle\lim_{x \to 1^+} f(x)$

21. Given $$h(z) = \begin{cases}
        6z & z \leq -4 \\
        1 - 9z & z > -4
    \end{cases}$$

    Evaluate the following limits, if they exist.

    1)  $\displaystyle\lim_{z \to -4^-} h(z)$

    2)  $\displaystyle\lim_{z \to -4^+} h(z)$

Exercise 22–42, evaluate the limits below

22. $\displaystyle\lim_{x\to 0}\frac{\sin x}{2 + 4x}$

23. $\displaystyle\lim_{x\to \frac{\pi}{4}} \left( 3\sin x - 2\cos x \right)$

24. $\displaystyle\lim_{x\to \frac{\pi}{6}} \frac{2+\sin x}{3-\cos x}$

25. $\displaystyle\lim_{x\to \frac{\pi}{2}} \frac{\cos x + 2}{x - 1}$

26. $\displaystyle\lim_{x\to 0} \left( 5\sin x + 2\cos x \right)$

27. $\displaystyle \lim_{x \to 2} \frac{\sin(x-2)}{x^2 - 4}$

28. $\displaystyle \lim_{x \to 4} \frac{x^2 - 5x + 4}{\sin(x-4)}$

29. $\displaystyle \lim_{x \to -2} \frac{3\tan(x+2)}{x^2 + 3x + 2}$

30. $\displaystyle \lim_{x \to 1} \frac{x^2 - 2x + 1}{4\tan(x-1)}$

31. $\displaystyle \lim_{x \to 0} \frac{\sin 5x}{3x^3 + 2x}$

32. $\displaystyle \lim_{x \to 0} \frac{\cos 3x - 1}{x^2}$

33. $\displaystyle \lim_{x \to 2} \frac{1-\cos(x-2)}{(x-2)^2}$

34. $\displaystyle \lim_{x \to 0} \frac{5(1-\cos 3x)}{x^2}$

35. $\displaystyle \lim_{x \to -1} \frac{1-\cos(x+1)}{x^2 + 2x + 1}$

36. $\displaystyle \lim_{x \to 0} \frac{2(1-\cos 2x)}{3x^2}$

37. $\displaystyle \lim_{x \to 0} \frac{\sin 2x}{\sin 7x}$

38. $\displaystyle \lim_{x \to 0} \frac{\sin^2(3x)}{x^2}$

39. $\displaystyle \lim_{t \to 0} \frac{5t^2 - 2t\sin t}{t^2}$

40. $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{\sin 2x}$

41. $\displaystyle \lim_{x \to 0} \frac{2x}{\tan x}$

42. $\displaystyle \lim_{x \to 0} \frac{\cos x - 1}{2x\sin x}$

Exercise 43–48 Evaluate $\displaystyle\lim_{x\to \infty}f(x)$ in the given functions

43. $f(x) = \frac{8 - 4x^2}{9x^2 + 5x}$

44. $f(x) = \frac{3x^3 - 4x^2 + 1}{5 - 10x^2}$

45. $f(x) = \frac{20x^4 - 7x^3}{2x + 9x^2 + 5x^3}$

46. $f(x) = \frac{x^3 - 2x + 11}{3 - 6x^5}$

47. $f(x) = \frac{x^6 - x^4 + x^2 - 1}{7x^6 + 4x^3 + 10}$

48. $f(x) = \frac{\sqrt{x + 9x^2}}{1 - 2x}$

49. $f(x) = \frac{x + 8}{\sqrt{2x^2 + 3}}$

50. $f(x) = \frac{8 + x - 4x^3}{\sqrt{6 + x^2 + x^4}}$

For exercises 51 - 58, determine the point(s), if any, at which each function is discontinuous. Classify any discontinuity as jump, removable, infinite, or other.

51. $\displaystyle f(x) = \frac{1}{x-\sqrt{x}}$

52. $\displaystyle f(x) = \frac{2}{x^2 + 1}$

53. $\displaystyle f(x) = \frac{x}{x - x^2}$

54. $\displaystyle g(t) = t^{-1} + 1$

55. $\displaystyle f(x) = \frac{5}{e^x - 2}$

56. $\displaystyle f(x) = \frac{|x- 2|}{x- 2}$

57. $\displaystyle H(x) = \tan 2x$

58. $\displaystyle f(t) = \frac{t + 3}{t^2 + 5t + 6}$

For exercises 59 - 64, decide if the function continuous at the given point. If it is discontinuous, what type of discontinuity is it?

59. $\displaystyle \frac{2x^2 - 5x+ 3}{x- 1}$ at $x = 1$

60. $\displaystyle h(\theta) = \frac{\sin \theta - \cos \theta}{\tan \theta}$ at $\theta = \pi$

61. $\displaystyle g(u) = \begin{cases}
            \frac{6u^2 + u - 2}{2u- 1}, & \text{if } u \neq \frac{1}{2}\\
            \frac{7}{2}, & \text{if } u = \frac{1}{2}
        \end{cases}$ at $u = \frac{1}{2}$

62. $\displaystyle f(y) = \frac{\sin(\pi y)}{\tan(\pi y)}$ at $y = 1$

63. $\displaystyle f(x) = \begin{cases}
            x^2 - e^x, & \text{if } x < 0\\
            x- 1, & \text{if } x \geq 0
        \end{cases}$ at $x = 0$

64. $\displaystyle f(x) = \begin{cases}
            x \sin(x), & \text{if } x \leq \pi\\
            x \tan(x), & \text{if } x > \pi
        \end{cases}$ at $x = \pi$

In exercises 65 - 69, find the value(s) of $k$ that makes each function continuous over the given interval.

65. $\displaystyle f(x) = \begin{cases}
            3x+ 2, & \text{if } x < k\\
            2x- 3, & \text{if } k \leq x \leq 8
        \end{cases}$

66. $\displaystyle f(\theta) = \begin{cases}
            \sin \theta, & \text{if } 0 \leq \theta < \frac{\pi}{2}\\
            \cos(\theta + k), & \text{if } \frac{\pi}{2} \leq \theta \leq \pi
        \end{cases}$

67. $\displaystyle f(x) = \begin{cases}
            \frac{x^2 + 3x+ 2}{x+ 2}, & \text{if } x \neq -2\\
            k, & \text{if } x = -2
        \end{cases}$

68. $\displaystyle f(x) = \begin{cases}
            e^{kx}, & \text{if } 0 \leq x < 4\\
            x+ 3, & \text{if } 4 \leq x \leq 8
        \end{cases}$

69. $\displaystyle f(x) = \begin{cases}
            \sqrt{kx}, & \text{if } 0 \leq x \leq 3\\
            x+ 1, & \text{if } 3 < x \leq 10
        \end{cases}$

[//]: # (separator)

70. Consider the graph (the figure) of the function $y = f(x)$ shown in the following graph.

    ![Graph of f(x)](../../resources/images/lim-ex2.webp)

    *Graph of $f(x)$*

    1)  Find all values for which the function is discontinuous.

    2)  For each value in part a., state why the formal definition of continuity does not apply.

    3)  Classify each discontinuity as either jump, removable, or infinite.

Exercise 71 – 79, use the $\varepsilon$–$\delta$ definition to prove the following limits

71. $\displaystyle\lim_{x\to 3} x = 3$

72. $\displaystyle\lim_{x\to 2}(5x+8)=18$

73. $\displaystyle\lim_{x\to -1} (x + 7) = 6$

74. $\displaystyle\lim_{x\to3}\frac{x^2-9}{x-3}=6$

75. $\displaystyle\lim_{x\to 2} x^2 = 4$

76. $\displaystyle\lim_{x\to -1} (x^2 + 4x + 1) = -2$

77. $\displaystyle \lim_{x\to2}\frac{2x^2 -3x -2}{x -2}=5$

78. $\displaystyle\lim_{x\to 1^+} \frac{1}{(x-1)^2} = \infty$

79. $\displaystyle \lim_{x →2}\,(x^2+2x)=8$

80. $\displaystyle\lim_{x\to 0^-} \frac{1}{x} = -\infty$

81. $\displaystyle\lim_{x\to \infty} \frac{1}{2x} = 0$

82. $\displaystyle \lim_{x\to0}\frac{1}{x^2}= \infty$

83. $\displaystyle \lim_{x \to -1}\frac{3}{(x+1)^2}= \infty$

84. $\displaystyle \lim_{x \to a}[f(x)g(x)]=LM$ (HINT: $|f(x)g(x) -LM|= |f(x)g(x) -f(x)M +f(x)M -LM| \leq|f(x)||g(x) -M| +|M||f(x) -L|.)$)

In exercises 85 – 92, Use the squeeze theorem to evaluate the given limits

85. $\displaystyle\lim_{x \to 0} x^4 \sin\!\left(\frac{1}{x^2}\right)$.

86. $\displaystyle\lim_{x \to \infty} \frac{3 + \cos x}{x}$.

87. $\displaystyle\lim_{x \to 0} \frac{\sin 4x}{x}$.

88. $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{\sin 2x}$.

89. $\displaystyle\lim_{x \to 0} \frac{1 - \cos 3x}{x}$.

90. $\displaystyle\lim_{x \to \infty} \frac{x^2 + \sin^2 x}{x^2}$.

91. $\displaystyle\lim_{x \to 0}
        \frac{\tan 3x}{\sin 5x}$.

[//]: # (separator)

92. Given that $3x \leq g(x) \leq x^3 + 2$ for all $x$ near $x = 1$, find $\displaystyle\lim_{x \to 1} g(x)$.

Answers on **Page ** (Questions about proofs do not need answers)

[^1]: Always recall that the limit of any function does not depend on the value of the function itself at a given point.

[^2]: We will look at this better in a topic of Indeterminate Forms of CALCULUS II

[^3]: More about continuous function on [Continuity of Functions](#continuity-of-functions)

[^4]: Note that you can choose any value that is reasonable enough to simplify the proving process. In this case, choosing 1 can also work but certain values of $\delta$ might cause some confusions, Thus, let’s always be careful when making these choices
