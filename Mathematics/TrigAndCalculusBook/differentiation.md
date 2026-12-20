---
id: mathematics.calculus.differentiation
title: "Differentiation"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "The derivative as a limit and the basic properties of differentiation, with fully worked examples."
order: 13
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.differentiation-techniques
  - mathematics.calculus.differentiation-exponential-and-implicit
  - mathematics.calculus.differentiation-logarithmic-and-inverse-trig
  - mathematics.calculus.differentiation-hyperbolic-and-higher-order
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Introduction

Differentiation, commonly known as Differential Calculus, is one of the central ideas in the study of Calculus. Conceptually, Differentiation deals with the study of change. Differentiation provides a precise mathematical language for describing how quantities change with respect to other quantities, which is a common feature of mathematics, science, and everyday life. Informally, the derivative of a function is how much a function's output changes as its input changes. Geometrically, we can think of it as the idea used to find the slope or gradient of a given function.

In this chapter, we will start by developing ideas around derivatives to help us understand the concepts without memorising formulas or techniques. We will pay special attention to exponential, logarithmic, and trigonometric functions, as they are used widely in both pure and applied mathematics.

### Success Criteria

By the end of this chapter, you should be able to:

- define the concept of a derivative

- compute derivatives of functions using limits and the power rule

- use different techniques of differentiation (chain, product, quotient, logarithmic and implicit)

- compute derivatives of special functions

## The Derivative of a Function

### Core Insights

From elementary algebra, we are familiar with the gradient of a linear function. Consider a linear function of the form $$y = mx + c$$ where $m$ is the gradient and $c$ is the $y-\text{intercept}$. If we take two points, $P(x_1,y_1) \text{ and $ Q (x_2,y_2)$, on the line, the gradient is defined as the ratio of **"Change in $y$"** to **"Change in $x$"** as shown: $$m=\frac{\Delta y}{\Delta x} = \frac{y_2-y_1}{x_2-x_1}$$ Hence, what we have here is also known as the rate of change of $y$ with respect to $x$.

For example, study the graph of $y=3x+2$. The two points we have selected are $P(2,8) \text{ and } Q(5,17)$. In this case, $\Delta x = 5-2=3 \text{ and } \Delta y = 17-8 = 9$. Therefore, the gradient of of this graph is $$m=\frac{9}{3}=3$$

![Graph of y=3x+2 showing gradient m = frac{Delta y}{Delta x} = frac{9}{3} = 3](../../resources/images/fig-064.svg)

*Graph of $y=3x+2$ showing gradient $m = \frac{\Delta y}{\Delta x} = \frac{9}{3} = 3$*

> [!NOTE]
>
> One point to always keep in mind is that no matter which pair of points we choose on a straight line, the gradient found will always be the same. **Only for straight lines.**
>

Mathematics is largely about recognising and extending patterns. Let us now move beyond numerical gradients and express this idea more generally. From the points that we chose, we saw that $\Delta x = 3$ and the first coordinate was $P(x_1, f(x_1))$. Intuitively, we can rewrite $x_2 = 5$ in terms of $\Delta x$ as $x_1+\Delta x = 2+3=5$. The second coordinate is $Q(x_1+\Delta x, f(x_1+\Delta x))$ and now we can simplify the coordinates to $P(x,f(x)) \text{ and } Q(x+\Delta x, f(x+\Delta x))$. If we put this into the gradient formula,

$$m=\frac{f(x+\Delta x)-f(x)}{x+\Delta x-x}=\frac{f(x+\Delta x)-f(x)}{\Delta x}$$ This expression represents the average rate of change of the function over an interval of length $\Delta x$. Keep this in mind; we will come back to it soon.

### Extending the Idea of Gradient to Curves

So far, our discussion of gradient has been limited to straight lines, where the rate of change is constant and independent of the points chosen. However, many functions of interest are not linear. Their graphs are curved, so the gradient varies from point to point along the curve.

Consider a curve defined by $f(x)$

![Graph of f(x) with secant line through points P and Q.](../../resources/images/fig-065.svg)

*Graph of $f(x)$ with secant line through points $P$ and $Q$.*

As shown in the figure. Unlike a straight line, such a curve does not possess a single fixed gradient. This naturally leads us to ask: how can we describe the steepness of a curve at a particular point?

#### Secant Lines and Average Rate of Change

Let $P(x,f(x))$ be a fixed point on the curve, and let $Q(x+\Delta x, f(x+\Delta x))$ be a second point on the same curve, where $\Delta x \neq 0$. The straight line joining points $P$ and $Q$ is called a *secant line*.

The gradient of this secant line is given by $$m_{\text{secant}} = \frac{f(x+\Delta x)-f(x)}{\Delta x}.$$

This expression represents the *average rate of change* of the function over the interval $[x, x+\Delta x]$. In the figure, the secant line passes through two distinct points on the curve, and its gradient depends on how far apart we choose these points.

#### Towards the Gradient at a Point

Our goal, however, is not to find the average rate of change over an interval, but rather the gradient of the curve at the single point $P$. To do this, we let the point $Q$ move closer and closer to $P$. Equivalently, we let $\Delta x$ become smaller and smaller.

As $\Delta x$ decreases, the secant line rotates and approaches a unique limiting position. This limiting line is called the *tangent line* to the curve at the point $P$.

#### The Role of Limits

The gradient of the tangent line cannot be obtained by simply substituting $\Delta x = 0$ into the secant gradient formula, as this would lead to division by zero. Instead, we examine what happens to the secant line's gradient as $\Delta x$ approaches zero.

Symbolically, this idea is expressed using a limit: $$\lim_{\Delta x \to 0} \frac{f(x+\Delta x)-f(x)}{\Delta x}.$$

If this limit exists, it gives the gradient of the curve at the point $x$. This limiting value extends the concept of gradient from straight lines to curves in a precise and meaningful way.

This idea forms the foundation of differentiation and leads naturally to the formal definition of the derivative from first principles. However, it is convenient to replace the symbol $\Delta x$ with a simpler variable, denoted by $h$. Here, $h$ represents a change in the input value $x$, and we may write $ x_2 = x+h$. With this notation, the average rate of change becomes $$\frac{f(x+h)-f(x)}{h},$$ where $h \neq 0$.

The process of finding the gradient of a curve at a particular point is called *differentiation*. The value obtained from this process is known as the *derivative* of the function at that point.

From our earlier discussion, the gradient of the tangent line at the point $x$ is obtained by examining the limiting behaviour of the average rate of change as the interval of change approaches zero. This leads to the following definition.

> [!DEFINITION]
> Let $f$ be a function defined in a neighbourhood of $x$. The derivative of $f$ at $x$, denoted by $f'(x)$, is defined as
>
> $$f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h},$$
>
> provided this limit exists. This is called **"Differentiation From First Principles"**.

The derivative $f'(x)$ represents the gradient of the tangent line to the curve $y=f(x)$ at the point $(x,f(x))$. It also describes the function's instantaneous rate of change with respect to $x$.

#### Notation for the Derivative

The derivative of a function can be represented in several ways. Although these notations may appear different, they all describe the same underlying concept: the rate of change of a function with respect to its variable.

If $y = f(x)$, the derivative of $f$ at $x$ may be written as $$f'(x),$$ which is known as *Lagrange notation*. This notation emphasises that the derivative is itself a function of $x$.

Alternatively, the derivative may be written as $$\frac{dy}{dx},$$ which is known as *Leibniz notation*. This form highlights the rate of change of the dependent variable $y$ with respect to the independent variable $x$.

When evaluating the derivative at a specific point $x=a$, we write $$f'(a) \quad \text{or} \quad \left.\frac{dy}{dx}\right|_{x=a}.$$

### Worked Examples

> [!QUESTION]
> Find the derivative of $f(x)=x^2$ from first principles.

> [!SOLUTION]
> From first principles, the derivative of a function $f(x)$ with respect to $x$ is defined as $$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$$
>
> From the function given, we will find find $f(x+h)$ by substituting $x+h$ into the function. Since $f(x)=x^2$, then $$f(x+h)=(x+h)^2$$ The figure below shows how these different values behave visually.
>
> ![Secant line on y = x^2 showing points P(x, x^2) and Q(x+h, (x+h)^2)](../../resources/images/fig-066.svg)
>
> *Secant line on $y = x^2$ showing points $P(x, x^2)$ and $Q(x+h, (x+h)^2)$*
>
> Therefore, we will simplify the limit as follows: $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{(x+h)^2-x^2}{h}\\ &= \lim_{h\to0}\frac{x^2 +2xh +h^2 - x^2}{h}\\ &= \lim_{h\to0}\frac{2xh +h^2}{h}\\ &= \lim_{h\to0}\frac{\cancel{h}(2x +h)}{\cancel{h}}\\ &= \lim_{h\to0}(2x+h)\\ &= 2x+0 \end{aligned}$$ This means that the derivative of $f(x)=x^2$ is $2x$.

> [!QUESTION]
> Differentiate the following functions with respect to $x$ from first principles:
>
> 1)  $f(x)=2-x$
>
> 2)  $f(x)=x^3-x$
>
> 3)  $f(x)=x^2+7x$
>
> 4)  $f(x)=2x^2+4x-3$

> [!SOLUTION]
> 1)  $f(x)=2-x$  
>     From first principles, $$f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}.$$
>
>     We have $$f(x+h)=2-(x+h)=2-x-h.$$
>
>     Thus, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{(2-x-h)-(2-x)}{h}\\ &= \lim_{h\to0}\frac{-h}{h}\\ &= \lim_{h\to0}(-1)\\ &= -1. \end{aligned}$$
>
> 2)  $f(x)=x^3-x$  
>     We compute $$f(x+h)=(x+h)^3-(x+h).$$
>
>     Expanding, $$(x+h)^3=x^3+3x^2h+3xh^2+h^3.$$
>
>     Hence, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{(x+h)^3-(x+h)-(x^3-x)}{h}\\ &= \lim_{h\to0}\frac{3x^2h+3xh^2+h^3-h}{h}\\ &= \lim_{h\to0}\left(3x^2+3xh+h^2-1\right)\\ &= 3x^2-1. \end{aligned}$$
>
> 3)  $f(x)=x^2+7x$  
>     We find $$f(x+h)=(x+h)^2+7(x+h).$$
>
>     Expanding, $$(x+h)^2=x^2+2xh+h^2.$$
>
>     Therefore, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{(x^2+2xh+h^2+7x+7h)-(x^2+7x)}{h}\\ &= \lim_{h\to0}\frac{2xh+h^2+7h}{h}\\ &= \lim_{h\to0}(2x+h+7)\\ &= 2x+7. \end{aligned}$$
>
> 4)  $f(x)=2x^2+4x-3$  
>     We compute $$f(x+h)=2(x+h)^2+4(x+h)-3.$$
>
>     Expanding, $$2(x+h)^2=2x^2+4xh+2h^2.$$
>
>     Thus, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{[2x^2+4xh+2h^2+4x+4h-3]-(2x^2+4x-3)}{h}\\ &= \lim_{h\to0}\frac{4xh+2h^2+4h}{h}\\ &= \lim_{h\to0}(4x+2h+4)\\ &= 4x+4. \end{aligned}$$

> [!QUESTION]
> Find $\frac{dy}{dx}$ from first principles for the following functions:
>
> 1)  $y=3x^2+1$
>
> 2)  $y=2-4x^2$
>
> 3)  $y=4x^3$
>
> 4)  $y=x-\dfrac{1}{x}$
>
> 5)  $y=\dfrac{x^2}{2}-x+3$
>
> 6)  $y=\dfrac{x^3}{3}$

> [!SOLUTION]
> 1)  $y=3x^2+1$  
>     Let $f(x)=3x^2+1$. Then $$f(x+h)=3(x+h)^2+1.$$
>
>     From first principles, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{3(x+h)^2+1-(3x^2+1)}{h}\\ &= \lim_{h\to0}\frac{3(x^2+2xh+h^2)-3x^2}{h}\\ &= \lim_{h\to0}\frac{6xh+3h^2}{h}\\ &= \lim_{h\to0}(6x+3h)\\ &= 6x. \end{aligned}$$
>
> 2)  $y=2-4x^2$  
>     Let $f(x)=2-4x^2$. Then $$f(x+h)=2-4(x+h)^2.$$
>
>     Thus, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{2-4(x+h)^2-(2-4x^2)}{h}\\ &= \lim_{h\to0}\frac{-4(x^2+2xh+h^2)+4x^2}{h}\\ &= \lim_{h\to0}\frac{-8xh-4h^2}{h}\\ &= \lim_{h\to0}(-8x-4h)\\ &= -8x. \end{aligned}$$
>
> 3)  $y=4x^3$  
>     Let $f(x)=4x^3$. Then $$f(x+h)=4(x+h)^3.$$
>
>     Expanding, $$(x+h)^3=x^3+3x^2h+3xh^2+h^3.$$
>
>     Hence, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{4(x^3+3x^2h+3xh^2+h^3)-4x^3}{h}\\ &= \lim_{h\to0}\frac{12x^2h+12xh^2+4h^3}{h}\\ &= \lim_{h\to0}(12x^2+12xh+4h^2)\\ &= 12x^2. \end{aligned}$$
>
> 4)  $y=x-\dfrac{1}{x}$  
>     Let $f(x)=x-\dfrac{1}{x}$. Then $$f(x+h)=(x+h)-\frac{1}{x+h}.$$
>
>     From first principles, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{(x+h)-\frac{1}{x+h}-\left(x-\frac{1}{x}\right)}{h}\\ &= \lim_{h\to0}\frac{h-\left(\frac{1}{x+h}-\frac{1}{x}\right)}{h}. \end{aligned}$$
>
>     Simplifying the fraction, $$\frac{1}{x+h}-\frac{1}{x}=\frac{-h}{x(x+h)}.$$
>
>     Thus, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{h+\frac{h}{x(x+h)}}{h}\\ &= \lim_{h\to0}\left(1+\frac{1}{x(x+h)}\right)\\ &= 1+\frac{1}{x^2}. \end{aligned}$$
>
> 5)  $y=\dfrac{x^2}{2}-x+3$  
>     Let $f(x)=\frac{x^2}{2}-x+3$. Then $$f(x+h)=\frac{(x+h)^2}{2}-(x+h)+3.$$
>
>     Hence, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{\frac{x^2+2xh+h^2}{2}-x-h-\left(\frac{x^2}{2}-x\right)}{h}\\ &= \lim_{h\to0}\frac{xh+\frac{h^2}{2}-h}{h}\\ &= \lim_{h\to0}\left(x+\frac{h}{2}-1\right)\\ &= x-1. \end{aligned}$$
>
> 6)  $y=\dfrac{x^3}{3}$  
>     Let $f(x)=\frac{x^3}{3}$. Then $$f(x+h)=\frac{(x+h)^3}{3}.$$
>
>     Thus, $$\begin{aligned} f'(x) &= \lim_{h\to0}\frac{\frac{(x+h)^3-x^3}{3}}{h}\\ &= \frac{1}{3}\lim_{h\to0}\frac{3x^2h+3xh^2+h^3}{h}\\ &= \frac{1}{3}\lim_{h\to0}(3x^2+3xh+h^2)\\ &= x^2. \end{aligned}$$

> [!QUESTION]
> Find $\frac{dy}{dx}$ from first principles for the following functions:
>
> 1)  $y=10+5x-x^2$
>
> 2)  $y=4x^2-9x$
>
> 3)  $y=2x^3-1$
>
> 4)  $y=x^3-2x^2+x-1$
>
> 5)  $y=\dfrac{5}{x}$
>
> 6)  $y=\dfrac{x+1}{x+4}$
>
> 7)  $y=\sqrt{5x-8}$

> [!SOLUTION]
> 1)  $y=10+5x-x^2$  
>     From first principles, $$\frac{dy}{dx}=\lim_{h\to0}\frac{[10+5(x+h)-(x+h)^2]-(10+5x-x^2)}{h}.$$
>
>     Simplifying, $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{5h-2xh-h^2}{h}\\ &= \lim_{h\to0}(5-2x-h)\\ &= 5-2x. \end{aligned}$$
>
> 2)  $y=4x^2-9x$  
>     $$\frac{dy}{dx}=\lim_{h\to0}\frac{4(x+h)^2-9(x+h)-(4x^2-9x)}{h}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{8xh+4h^2-9h}{h}\\ &= \lim_{h\to0}(8x+4h-9)\\ &= 8x-9. \end{aligned}$$
>
> 3)  $y=2x^3-1$  
>     $$\frac{dy}{dx}=\lim_{h\to0}\frac{2(x+h)^3-2x^3}{h}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{6x^2h+6xh^2+2h^3}{h}\\ &= \lim_{h\to0}(6x^2+6xh+2h^2)\\ &= 6x^2. \end{aligned}$$
>
> 4)  $y=x^3-2x^2+x-1$  
>     $$\frac{dy}{dx}=\lim_{h\to0}\frac{(x+h)^3-2(x+h)^2+(x+h)-(x^3-2x^2+x)}{h}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{3x^2h-4xh+h+\text{higher powers of }h}{h}\\ &= \lim_{h\to0}(3x^2-4x+1)\\ &= 3x^2-4x+1. \end{aligned}$$
>
> 5)  $y=\dfrac{5}{x}$  
>     $$\frac{dy}{dx}=\lim_{h\to0}\frac{\frac{5}{x+h}-\frac{5}{x}}{h}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{-5h}{h\,x(x+h)}\\ &= \lim_{h\to0}\left(-\frac{5}{x(x+h)}\right)\\ &= -\frac{5}{x^2}. \end{aligned}$$
>
> 6)  $y=\dfrac{x+1}{x+4}$  
>     $$\frac{dy}{dx} = \lim_{h\to0}\frac{\frac{x+h+1}{x+h+4}-\frac{x+1}{x+4}}{h}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{(x+4)-(x+1)}{(x+h+4)(x+4)}\\ &= \lim_{h\to0}\frac{3}{(x+h+4)(x+4)}\\ &= \frac{3}{(x+4)^2}. \end{aligned}$$
>
> 7)  $y=\sqrt{5x-8}$  
>     $$\frac{dy}{dx} = \lim_{h\to0}\frac{\sqrt{5(x+h)-8}-\sqrt{5x-8}}{h}.$$
>
>     Multiply numerator and denominator by the conjugate: $$\frac{\sqrt{5x+5h-8}-\sqrt{5x-8}}{h} \cdot \frac{\sqrt{5x+5h-8}+\sqrt{5x-8}}{\sqrt{5x+5h-8}+\sqrt{5x-8}}.$$
>
>     $$\begin{aligned} \frac{dy}{dx} &= \lim_{h\to0}\frac{5h}{h\left(\sqrt{5x+5h-8}+\sqrt{5x-8}\right)}\\ &= \lim_{h\to0}\frac{5}{\sqrt{5x+5h-8}+\sqrt{5x-8}}\\ &= \frac{5}{2\sqrt{5x-8}}. \end{aligned}$$
>
>
> At this stage, the purpose of differentiation from first principles has been fulfilled. While this method is foundational, it is not efficient for routine differentiation. The remainder of this chapter focuses on rules that allow us to compute derivatives quickly and accurately. In addition, throughout this chapter, the symbols $f'(x)$, $y'$, $ \frac{dy}{dx} $, and $\frac{df}{dx}$ will be used interchangeably; some not listed here may also appear.
>

## Basic Properties of Differentiation

### Core Insights

#### Existence of the Derivative and Continuity

The definition of the derivative from first principles involves a limit. As such, the existence of a derivative at a point is not guaranteed for every function. Before introducing general differentiation properties, it is important to understand when a derivative can meaningfully exist.

Recall from Chapter 2 that continuity at a point requires that the limit of a function agrees with its value at that point. Differentiability imposes a stronger requirement.

> [!THEOREM]
> If a function $f$ is differentiable at a point $x=a$, then $f$ is continuous at $x=a$.

This result shows that differentiability always implies continuity. Intuitively, this means that a function must be unbroken at a point in order for a tangent line to be defined there. For example, the function $f(x)=|x|$ is continuous at $x=0$ but not differentiable there, since the left and right hand gradients differ.

However, the converse is not true. A function may be continuous at a point and yet fail to be differentiable at that point. This typically occurs when the graph of the function has a sharp corner, cusp, or vertical tangent. Since all differentiation formulas are derived from the limit definition of the derivative, they are valid only at points where the function is differentiable, and hence continuous.

#### The Derivative of a Constant Function

Let $f(x) = c$, where $c$ is a constant. Using the definition of the derivative from first principles, $$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}.$$ Substituting $f(x) = c$, we obtain $$f'(x) = \lim_{h \to 0} \frac{c - c}{h} = \lim_{h \to 0} \frac{0}{h}.$$ Since the numerator is zero for all $h \neq 0$, the limit is zero. Hence, $$f'(x) = 0.$$

A constant function has a horizontal graph. Since there is no change in the output value as the input varies, the rate of change is zero at every point.

#### The Derivative of a Constant Times a Function

Let $$f(x) = k \cdot g(x),$$ where $k$ is a constant and $g(x)$ is a differentiable function. From the definition of the derivative, $$f'(x) = \lim_{h \to 0} \frac{k \cdot g(x+h) - k \cdot g(x)}{h}.$$ Factoring out the constant $k$ from the numerator gives $$f'(x) = \lim_{h \to 0} k \cdot \frac{g(x+h) - g(x)}{h}.$$ Since $k$ does not depend on $h$, it may be taken outside the limit: $$f'(x) = k \lim_{h \to 0} \frac{g(x+h) - g(x)}{h}.$$ Provided the limit exists, we obtain $$f'(x) = k \cdot g'(x).$$

Multiplying a function by a constant scales its rate of change by the same factor. Differentiation is therefore unaffected by constant scaling.

#### The Derivative of Sums and Differences

Let $f(x)$ and $g(x)$ be differentiable functions, and define $$h(x) = f(x) + g(x).$$ Using the definition of the derivative, $$h'(x) = \lim_{h \to 0} \frac{[f(x+h) + g(x+h)] - [f(x) + g(x)]}{h}.$$ Rearranging the numerator, $$h'(x) = \lim_{h \to 0} \frac{[f(x+h) - f(x)] + [g(x+h) - g(x)]}{h}.$$ Separating the fraction gives $$h'(x) = \lim_{h \to 0} \left( \frac{f(x+h) - f(x)}{h} + \frac{g(x+h) - g(x)}{h} \right).$$ Provided both limits exist, we may evaluate them separately: $$h'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h} + \lim_{h \to 0} \frac{g(x+h) - g(x)}{h}.$$ Hence, $$h'(x) = f'(x) + g'(x).$$

A similar argument applies to the difference of two functions. If $$h(x) = f(x) - g(x),$$ then $$h'(x) = f'(x) - g'(x).$$

#### The Derivative of a Power

Having defined the derivative from first principles, we now investigate what this definition produces for simple algebraic functions. Consider the power function $$f(x) = x^n,$$ where $n$ is a positive integer.

Using the definition of the derivative from first principles, we write $$f'(x) = \lim_{h \to 0} \frac{(x+h)^n - x^n}{h}.$$

We expand $(x+h)^n$ using the binomial theorem: $$(x+h)^n = \binom{n}{0}x^n + \binom{n}{1}x^{n-1}h + \binom{n}{2}x^{n-2}h^2 + \binom{n}{3}x^{n-3}h^3 + \cdots + \binom{n}{n}h^n$$

Substituting this expansion into the derivative formula gives: $$f'(x) = \lim_{h \to 0} \frac{\left[\binom{n}{0}x^n + \binom{n}{1}x^{n-1}h + \binom{n}{2}x^{n-2}h^2 + \binom{n}{3}x^{n-3}h^3 + \cdots + \binom{n}{n}h^n\right] - x^n}{h}$$

Since $\binom{n}{0} = 1$, the $x^n$ terms cancel in the numerator, leaving: $$f'(x) = \lim_{h \to 0} \frac{\binom{n}{1}x^{n-1}h + \binom{n}{2}x^{n-2}h^2 + \binom{n}{3}x^{n-3}h^3 + \cdots + \binom{n}{n}h^n}{h}$$

Factoring out $h$ from the numerator and cancelling with the denominator yields: $$\begin{aligned}
    f'(x) &= \lim_{h\to 0}\frac{\cancel{h}\left[\binom{n}{1}x^{n-1} + \binom{n}{2}x^{n-2}h + \binom{n}{3}x^{n-3}h^2 + \cdots + \binom{n}{n}h^{n-1}\right]}{\cancel{h}}\\
    &=\lim_{h \to 0} \left[\binom{n}{1}x^{n-1} + \binom{n}{2}x^{n-2}h + \binom{n}{3}x^{n-3}h^2 + \cdots + \binom{n}{n}h^{n-1}\right]
\end{aligned}$$

As $h \to 0$, all terms containing $h$ vanish. Since $\binom{n}{1} = n$, only the first term remains:

$$f'(x) = nx^{n-1}$$

This result is known as the *Power Rule* for differentiation which tells us that differentiating a power of $x$ reduces the exponent by one and multiplies the result by the original exponent.

> [!NOTE] Remark
> The Power Rule is not an assumption or a formula to be memorised. It is a direct consequence of the definition of the derivative from first principles. All differentiation rules introduced later are similarly grounded in this definition.

> [!THEOREM]
> Below are the properties that we have defined in this section
>
> - Given $f(x)=c \text{ where } c \text{ is a constant, }f'(x)=0$
>
> - $[f(x)\pm g(x)]'=f'(x)\pm g'(x)$
>
> - $[c\cdot f(x)]'=c\cdot f'(x)$
>
> - $[x^n]'=nx^{n-1}$

### Worked Examples

> [!NOTE]
> Find $f'(x)$ for the following functions. In each case, the derivative is obtained using the *Power Rule* together with the basic properties of differentiation established earlier.

> [!QUESTION]
> Find $f'(x)$ for the following functions;
>
> 1)  $\displaystyle 8x^4 + x$
>
> 2)  $\displaystyle \sqrt[3]{x}$
>
> 3)  $\displaystyle 2 - x^3$
>
> 4)  $\displaystyle (x - 3)^2$

> [!SOLUTION]
> 1)  $\displaystyle f(x) = 8x^4 + x$
>
>     Using the linearity of differentiation, we differentiate each term separately. $$\frac{d}{dx}(8x^4 + x) = \frac{d}{dx}(8x^4) + \frac{d}{dx}(x).$$ Applying the Power Rule, $$\frac{d}{dx}(8x^4) = 32x^3, \qquad \frac{d}{dx}(x) = 1.$$ Hence, $$f'(x) = 32x^3 + 1.$$
>
> 2)  $\displaystyle f(x) = \sqrt[3]{x}$
>
>     First, rewrite the function using index notation: $$f(x) = x^{\tfrac{1}{3}}.$$ Applying the Power Rule, $$f'(x) = \tfrac{1}{3}x^{-\tfrac{2}{3}}.$$ Equivalently, this may be written as $$f'(x) = \frac{1}{3\sqrt[3]{x^2}}.$$
>
> 3)  $\displaystyle f(x) = 2 - x^3$
>
>     Using the derivative of a constant and linearity, $$\frac{d}{dx}(2 - x^3) = \frac{d}{dx}(2) - \frac{d}{dx}(x^3).$$ The derivative of a constant is zero, and by the Power Rule, $$\frac{d}{dx}(x^3) = 3x^2.$$ Hence, $$f'(x) = -3x^2.$$
>
> 4)  $\displaystyle f(x) = (x - 3)^2$
>
>     First expand the expression: $$(x - 3)^2 = x^2 - 6x + 9.$$ Now differentiate term by term: $$\frac{d}{dx}(x^2 - 6x + 9) = 2x - 6.$$ Hence, $$f'(x) = 2x - 6.$$
>
> **Key Idea.**
>
> When using the Power Rule, expressions should first be written in the form $ax^n$ wherever possible. Linear combinations of such terms may then be differentiated term-by-term using the basic properties of differentiation.
>

> [!QUESTION]
> Differentiate the following
>
> 1)  $\displaystyle f(x) = 6x^3 - 9x + 4$
>
> 2)  $\displaystyle y = 2t^4 - 10t^2 + 13t$
>
> 3)  $\displaystyle g(z) = 4z^7 - 3z^{-7} + 9z$
>
> 4)  $\displaystyle h(y) = y^{-4} - 9y^{-3} + 8y^{-2} + 12$

> [!SOLUTION]
> 1)  $\displaystyle f(x) = 6x^3 - 9x + 4$
>
>     Using the Power Rule and linearity of differentiation, $$\frac{d}{dx}(6x^3) = 18x^2, \quad \frac{d}{dx}(-9x) = -9, \quad \frac{d}{dx}(4) = 0.$$ Hence, $$f'(x) = 18x^2 - 9.$$
>
> 2)  $\displaystyle y = 2t^4 - 10t^2 + 13t$
>
>     Differentiating term by term with respect to $t$, $$\frac{dy}{dt} = 8t^3 - 20t + 13.$$
>
> 3)  $\displaystyle g(z) = 4z^7 - 3z^{-7} + 9z$
>
>     Applying the Power Rule to each term, $$\frac{d}{dz}(4z^7) = 28z^6, \quad \frac{d}{dz}(-3z^{-7}) = 21z^{-8}, \quad \frac{d}{dz}(9z) = 9.$$ Therefore, $$g'(z) = 28z^6 + 21z^{-8} + 9.$$
>
> 4)  $\displaystyle h(y) = y^{-4} - 9y^{-3} + 8y^{-2} + 12$
>
>     Differentiating each term, $$\frac{d}{dy}(y^{-4}) = -4y^{-5}, \quad \frac{d}{dy}(-9y^{-3}) = 27y^{-4}, \quad \frac{d}{dy}(8y^{-2}) = -16y^{-3}, \quad \frac{d}{dy}(12) = 0.$$ Hence, $$h'(y) = -4y^{-5} + 27y^{-4} - 16y^{-3}.$$

> [!QUESTION]
> Find the derivatives of the given functions using the power rule
>
> 1)  $\displaystyle y = \sqrt{x} + 8\sqrt[3]{x} - 2\sqrt[5]{x}$
>
> 2)  $\displaystyle f(x) = 10\sqrt[3]{x^2} - \sqrt{x^7} + 6\sqrt[8]{x^3} - 3$
>
> 3)  $\displaystyle f(t) = \frac{4}{t} - \frac{1}{6t^3} + \frac{8}{t^5}$
>
> 4)  $\displaystyle R(z) = \frac{6}{\sqrt[3]{z^4}} + \frac{1}{8z^4} - \frac{1}{3z^{10}}$
>
> 5)  $\displaystyle z = x(3x^2 - 9)$
>
> 6)  $\displaystyle g(y) = (y - 4)(2y + y^2)$
>
> 7)  $\displaystyle h(x) = \frac{4x^3 - 7x + 8}{x}$
>
> 8)  $\displaystyle f(y) = \frac{y^5 - 5y^3 + 2y}{y^3}$

> [!SOLUTION]
> 1)  $\displaystyle y = \sqrt{x} + 8\sqrt[3]{x} - 2\sqrt[5]{x}$
>
>     First, rewrite using fractional exponents: $$y = x^{\tfrac{1}{2}} + 8x^{\tfrac{1}{3}} - 2x^{\tfrac{1}{5}}.$$ Applying the Power Rule to each term, $$\frac{dy}{dx} = \tfrac{1}{2}x^{-\tfrac{1}{2}} + 8 \cdot \tfrac{1}{3}x^{-\tfrac{2}{3}} - 2 \cdot \tfrac{1}{5}x^{-\tfrac{4}{5}}.$$ After simplifying this expression, $$\frac{dy}{dx} = \tfrac{1}{2}x^{-\tfrac{1}{2}} + \tfrac{8}{3}x^{-\tfrac{2}{3}} - \tfrac{2}{5}x^{-\tfrac{4}{5}}.$$ Equivalently, $$\frac{dy}{dx} = \frac{1}{2\sqrt{x}} + \frac{8}{3\sqrt[3]{x^2}} - \frac{2}{5\sqrt[5]{x^4}}.$$
>
> 2)  $\displaystyle f(x) = 10\sqrt[3]{x^2} - \sqrt{x^7} + 6\sqrt[8]{x^3} - 3$
>
>     Rewrite using fractional exponents: $$f(x) = 10x^{\tfrac{2}{3}} - x^{\tfrac{7}{2}} + 6x^{\tfrac{3}{8}} - 3.$$ Applying the Power Rule, $$f'(x) = 10 \cdot \tfrac{2}{3}x^{-\tfrac{1}{3}} - \tfrac{7}{2}x^{\tfrac{5}{2}} + 6 \cdot \tfrac{3}{8}x^{-\tfrac{5}{8}} - 0.$$ Simplifying, $$f'(x) = \tfrac{20}{3}x^{-\tfrac{1}{3}} - \tfrac{7}{2}x^{\tfrac{5}{2}} + \tfrac{9}{4}x^{-\tfrac{5}{8}}.$$
>
> 3)  $\displaystyle f(t) = \frac{4}{t} - \frac{1}{6t^3} + \frac{8}{t^5}$
>
>     Rewrite using negative exponents: $$f(t) = 4t^{-1} - \tfrac{1}{6}t^{-3} + 8t^{-5}.$$ Applying the Power Rule, $$f'(t) = 4(-1)t^{-2} - \tfrac{1}{6}(-3)t^{-4} + 8(-5)t^{-6}.$$ Simplifying, $$f'(t) = -4t^{-2} + \tfrac{1}{2}t^{-4} - 40t^{-6}.$$ Equivalently, $$f'(t) = -\frac{4}{t^2} + \frac{1}{2t^4} - \frac{40}{t^6}.$$
>
> 4)  $\displaystyle R(z) = \frac{6}{\sqrt[3]{z^4}} + \frac{1}{8z^4} - \frac{1}{3z^{10}}$
>
>     Rewrite using negative exponents: $$R(z) = 6z^{-\tfrac{4}{3}} + \tfrac{1}{8}z^{-4} - \tfrac{1}{3}z^{-10}.$$ Applying the Power Rule, $$R'(z) = 6 \cdot \left(-\tfrac{4}{3}\right)z^{-\tfrac{7}{3}} + \tfrac{1}{8}(-4)z^{-5} - \tfrac{1}{3}(-10)z^{-11}.$$ Simplifying, $$R'(z) = -8z^{-\tfrac{7}{3}} - \tfrac{1}{2}z^{-5} + \tfrac{10}{3}z^{-11}.$$
>
> 5)  $\displaystyle z = x(3x^2 - 9)$
>
>     First, expand the expression: $$z = 3x^3 - 9x.$$ Differentiating term by term, $$\frac{dz}{dx} = 9x^2 - 9.$$
>
> 6)  $\displaystyle g(y) = (y - 4)(2y + y^2)$
>
>     First, expand the expression: $$g(y) = y(2y + y^2) - 4(2y + y^2) = 2y^2 + y^3 - 8y - 4y^2 = y^3 - 2y^2 - 8y.$$ Differentiating term by term, $$g'(y) = 3y^2 - 4y - 8.$$
>
> 7)  $\displaystyle h(x) = \frac{4x^3 - 7x + 8}{x}$
>
>     First, simplify by dividing each term by $x$: $$h(x) = \frac{4x^3}{x} - \frac{7x}{x} + \frac{8}{x} = 4x^2 - 7 + 8x^{-1}.$$ Applying the Power Rule, $$h'(x) = 8x - 0 + 8(-1)x^{-2} = 8x - 8x^{-2}.$$ Equivalently, $$h'(x) = 8x - \frac{8}{x^2}.$$
>
> 8)  $\displaystyle f(y) = \frac{y^5 - 5y^3 + 2y}{y^3}$
>
>     First, simplify by dividing each term by $y^3$: $$f(y) = \frac{y^5}{y^3} - \frac{5y^3}{y^3} + \frac{2y}{y^3} = y^2 - 5 + 2y^{-2}.$$ Applying the Power Rule, $$f'(y) = 2y - 0 + 2(-2)y^{-3} = 2y - 4y^{-3}.$$ Equivalently, $$f'(y) = 2y - \frac{4}{y^3}.$$

