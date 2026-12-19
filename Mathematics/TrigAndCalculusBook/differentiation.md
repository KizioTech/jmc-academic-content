---
id: mathematics.calculus.differentiation
title: Differentiation
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: draft
language: en
description: The derivative, its properties and techniques of differentiation, with fully worked examples.
order: 3
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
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

From here, we will apply the addition formula (the result in [Compound Angle Formulae](trigonometry.md#compound-angle-formulae)) on $\sin(x+h)$ which will yield $$\sin(x+h)=\sin x \cos h + \cos x \sin h.$$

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

## Logarithmic Differentiation

### Core Insights

In [Techniques of Differentiation](#techniques-of-differentiation), we established the Product Rule and Quotient Rule, which provide systematic methods for differentiating products and quotients of functions. While these rules are powerful, their application can become exceedingly cumbersome when dealing with expressions involving multiple factors, high powers, or nested radicals. Consider, for instance, the function $$y = \frac{x^5}{(1-10x)\sqrt{x^2+2}}.$$

Although the Quotient Rule could theoretically be applied to find $\frac{dy}{dx}$, the computation would involve extensive algebraic manipulation, multiple applications of both the Product and Quotient Rules, and would be highly prone to error. The resulting expression, while correct, would require substantial simplification.

Similarly, functions of the form $y = [f(x)]^{g(x)}$, where both the base and exponent depend on $x$, cannot be differentiated using the Power Rule alone (which requires a constant exponent) or the exponential rule alone (which requires a constant base). For example, the function $y = x^x$ falls into neither category and resists standard differentiation techniques.

In such cases, a powerful technique known as *logarithmic differentiation* provides an elegant alternative. This method exploits the properties of logarithms to transform products into sums, quotients into differences, and powers into products, thereby simplifying the structure of the function before differentiation. After taking logarithms of both sides of an equation, we differentiate implicitly with respect to $x$ (as developed in [Implicit Differentiation](#implicit-differentiation)) and then solve for $\frac{dy}{dx}$.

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

On the left side, using the Chain Rule (as developed in [Derivatives of Exponential and Logarithmic Functions](#derivatives-of-exponential-and-logarithmic-functions)), $$\frac{d}{dx}[\ln y] = \frac{1}{y}\frac{dy}{dx}.$$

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
> Logarithmic differentiation is an indispensable technique for handling functions that would be difficult or impossible to differentiate by other methods. By transforming multiplicative relationships into additive ones, it leverages the power of logarithms to simplify the differentiation process. When combined with a solid understanding of implicit differentiation ([Implicit Differentiation](#implicit-differentiation)) and the derivatives of exponential and logarithmic functions ([Derivatives of Exponential and Logarithmic Functions](#derivatives-of-exponential-and-logarithmic-functions)), this technique significantly expands the range of functions one can differentiate efficiently and accurately.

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

For instance, we typically define $\sin^{-1} x$ (also written as $\arcsin x$) to return angles in the range $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. This restricted range ensures each output corresponds to exactly one input. This idea is what we used to sole trigonometric equations in [Trigonometric Functions](trigonometry.md#trigonometric-functions)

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

## Derivatives of Hyperbolic Functions

### Core Insights

Hyperbolic functions are special combinations of exponential functions that arise frequently in calculus, differential equations, and applications involving hanging cables, heat flow, and relativity. Despite their name suggesting a connection to hyperbolas (just as trigonometric functions relate to circles), they share many similar properties with trigonometric functions.

These functions are formed by taking specific combinations of the exponential functions $e^x$ and $e^{-x}$. The two fundamental hyperbolic functions are the hyperbolic sine and hyperbolic cosine, from which all others can be derived.

> [!DEFINITION] Hyperbolic Sine and Cosine
> For any real number $x$, the hyperbolic sine and hyperbolic cosine are defined as: $$\begin{aligned} \sinh x &= \frac{e^x - e^{-x}}{2}\\[0.5em] \cosh x &= \frac{e^x + e^{-x}}{2} \end{aligned}$$
>
> The notation $\sinh x$ is read as "cinch $x$" or "the hyperbolic sine of $x$", and $\cosh x$ is read as "kosh $x$" or "the hyperbolic cosine of $x$".

From these two basic functions, we can define four additional hyperbolic functions, analogous to how we define tangent, cotangent, secant, and cosecant from sine and cosine:

> [!DEFINITION] Other Hyperbolic Functions
> $$\begin{aligned} \tanh x &= \frac{\sinh x}{\cosh x} = \frac{e^x - e^{-x}}{e^x + e^{-x}} \quad \text{(hyperbolic tangent)}\\[0.5em] \coth x &= \frac{\cosh x}{\sinh x} = \frac{e^x + e^{-x}}{e^x - e^{-x}} \quad \text{(hyperbolic cotangent)}\\[0.5em] \operatorname{sech} x &= \frac{1}{\cosh x} = \frac{2}{e^x + e^{-x}} \quad \text{(hyperbolic secant)}\\[0.5em] \operatorname{csch} x &= \frac{1}{\sinh x} = \frac{2}{e^x - e^{-x}} \quad \text{(hyperbolic cosecant)} \end{aligned}$$
>
> These are pronounced "tanch," "cotanch," "seech," and "coseech," respectively.

#### Identities of Hyperbolic Functions

Like trigonometric functions, hyperbolic functions satisfy numerous identities. Many of these identities parallel those of trigonometric functions, though some signs differ.

> [!THEOREM] Fundamental Hyperbolic Identities
> $$\begin{aligned} \sinh(-x) &= -\sinh x\\ \cosh(-x) &= \cosh x \\ \cosh^2 x - \sinh^2 x &= 1\\ \sinh(x + y) &= \sinh x \cosh y + \cosh x \sinh y\\ \cosh(x + y) &= \cosh x \cosh y + \sinh x \sinh y\\ \sinh(x - y) &= \sinh x \cosh y - \cosh x \sinh y\\ \cosh(x - y) &= \cosh x \cosh y - \sinh x \sinh y\\ \sinh 2x &= 2\sinh x \cosh x\\ \cosh 2x &= \cosh^2 x + \sinh^2 x = 2\cosh^2 x - 1 = 1 + 2\sinh^2 x \end{aligned}$$

Let’s prove one of the fundamental identities to see how these work. Prove that $\cosh^2 x - \sinh^2 x = 1$. Just like proofs of trigonometric identities, we will choose to convert into the other. In this case, we will use the Left Hand Side.

Starting with the definitions of $\sinh x$ and $\cosh x$, $$\begin{aligned}
    \cosh^2 x - \sinh^2 x &= \left(\frac{e^x + e^{-x}}{2}\right)^2 - \left(\frac{e^x - e^{-x}}{2}\right)^2\\[0.5em]
    &= \frac{(e^x + e^{-x})^2}{4} - \frac{(e^x - e^{-x})^2}{4}\\[0.5em]
    &= \frac{e^{2x} + 2e^x e^{-x} + e^{-2x}}{4} - \frac{e^{2x} - 2e^x e^{-x} + e^{-2x}}{4}\\[0.5em]
    &= \frac{e^{2x} + 2 + e^{-2x} - e^{2x} + 2 - e^{-2x}}{4}\\[0.5em]
    &= \frac{4}{4} = 1.
\end{aligned}$$

#### Hyperbolic Functions

The derivatives of hyperbolic functions can be obtained by expressing them in terms of $e^x$ and $e^{-x}$ and then differentiating. These derivatives are remarkably similar to those of trigonometric functions.

#### Derivative of Hyperbolic Sine

Let’s find $\dfrac{d}{dx}[\sinh x]$.

Starting with $\sinh x = \dfrac{e^x - e^{-x}}{2}$, $$\begin{aligned}
    \frac{d}{dx}[\sinh x] &= \frac{d}{dx}\left[\frac{e^x - e^{-x}}{2}\right]\\[0.5em]
    &= \frac{1}{2} \cdot \frac{d}{dx}[e^x - e^{-x}]\\[0.5em]
    &= \frac{1}{2}(e^x - (-1)e^{-x})\\[0.5em]
    &= \frac{1}{2}(e^x + e^{-x})\\[0.5em]
    &= \frac{e^x + e^{-x}}{2}\\[0.5em]
    &= \cosh x.
\end{aligned}$$

#### Derivative of Hyperbolic Cosine

Similarly, for $\cosh x = \dfrac{e^x + e^{-x}}{2}$, $$\begin{aligned}
    \frac{d}{dx}[\cosh x] &= \frac{d}{dx}\left[\frac{e^x + e^{-x}}{2}\right]\\[0.5em]
    &= \frac{1}{2} \cdot \frac{d}{dx}[e^x + e^{-x}]\\[0.5em]
    &= \frac{1}{2}(e^x + (-1)e^{-x})\\[0.5em]
    &= \frac{1}{2}(e^x - e^{-x})\\[0.5em]
    &= \frac{e^x - e^{-x}}{2}\\[0.5em]
    &= \sinh x.
\end{aligned}$$

Notice the beautiful symmetry: the derivative of $\sinh x$ is $\cosh x$, and the derivative of $\cosh x$ is $\sinh x$.

#### Derivative of Hyperbolic Tangent

For $\tanh x = \dfrac{\sinh x}{\cosh x}$, we’ll use the quotient rule.

Let $u = \sinh x$ and $v = \cosh x$, so $u' = \cosh x$ and $v' = \sinh x$.

Applying the quotient rule, $$\begin{aligned}
    \frac{d}{dx}[\tanh x] &= \frac{\cosh x \cdot \cosh x - \sinh x \cdot \sinh x}{\cosh^2 x}\\[0.5em]
    &= \frac{\cosh^2 x - \sinh^2 x}{\cosh^2 x}\\[0.5em]
    &= \frac{1}{\cosh^2 x}\\[0.5em]
    &= \operatorname{sech}^2 x.
\end{aligned}$$

Here we used the identity $\cosh^2 x - \sinh^2 x = 1$.

#### Derivatives of the Remaining Functions

The derivatives of the other hyperbolic functions can be found using similar techniques. Here’s a complete summary:

> [!THEOREM] Derivatives of Hyperbolic Functions
> For a differentiable function $u = u(x)$:
>
> |                                                                         |                                                                                              |
> |:------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------|
> | $\dfrac{d}{dx}[\sinh u] = \cosh u \cdot \dfrac{du}{dx}$                 | $\dfrac{d}{dx}[\operatorname{csch} u] = -\operatorname{csch} u \coth u \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\cosh u] = \sinh u \cdot \dfrac{du}{dx}$                 | $\dfrac{d}{dx}[\operatorname{sech} u] = -\operatorname{sech} u \tanh u \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\tanh u] = \operatorname{sech}^2 u \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\coth u] = -\operatorname{csch}^2 u \cdot \dfrac{du}{dx}$                     |

> [!NOTE] Key Observation
> Notice that the derivatives of the hyperbolic co-functions (cosh, coth, csch) don’t have negative signs like their trigonometric counterparts, except for the reciprocal functions (sech and csch). Also note that any of the discussed methods can be used here.

#### Inverse Hyperbolic Functions

Just as we have inverse trigonometric functions, we can define inverse hyperbolic functions. These functions can be expressed in terms of natural logarithms, which makes them particularly useful in integration.

> [!DEFINITION] Inverse Hyperbolic Functions - Logarithmic Forms
> The inverse hyperbolic functions can be expressed as: $$\begin{aligned} \sinh^{-1} x &= \ln\left(x + \sqrt{x^2 + 1}\right), \quad x \in \mathbb{R}\\[0.5em] \cosh^{-1} x &= \ln\left(x + \sqrt{x^2 - 1}\right), \quad x \geq 1\\[0.5em] \tanh^{-1} x &= \frac{1}{2}\ln\left(\frac{1+x}{1-x}\right), \quad -1 < x < 1 \end{aligned}$$

Let’s derive the logarithmic form for $\sinh^{-1} x$ to see where these come from. We will do this by showing that $\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$.

Let $y = \sinh^{-1} x$, which means $x = \sinh y = \dfrac{e^y - e^{-y}}{2}$.

Multiplying both sides by $2e^y$, $$2xe^y = e^{2y} - 1.$$

Rearranging, $$e^{2y} - 2xe^y - 1 = 0.$$

This is a quadratic equation in $e^y$. Using the quadratic formula, where $a=1, b=-2x \text{ and }c=1$. $$\begin{aligned}
    e^y &= \frac{2x \pm \sqrt{4x^2 + 4}}{2}\\
    &= \frac{2x \pm 2\sqrt{x^2 + 1}}{2}\\
    &= x \pm \sqrt{x^2 + 1}.
\end{aligned}$$

Since $e^y > 0$ for all $y$, and $x - \sqrt{x^2 + 1} < 0$ for all $x$, we must take the positive sign: $$e^y = x + \sqrt{x^2 + 1}.$$

Taking the natural logarithm of both sides, $$y = \ln(x + \sqrt{x^2 + 1}).$$

Therefore, $$\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1}).$$

#### Derivatives of Inverse Hyperbolic Functions

We can find the derivatives of inverse hyperbolic functions using either implicit differentiation or by differentiating their logarithmic forms. Let’s demonstrate both methods for $\sinh^{-1} x$.

#### Method 1: Implicit Differentiation

Let $y = \sinh^{-1} x$, so $x = \sinh y$.

Differentiating both sides with respect to $x$, $$1 = \cosh y \cdot \frac{dy}{dx}.$$

Solving for $\frac{dy}{dx}$, $$\frac{dy}{dx} = \frac{1}{\cosh y}.$$

Now we need to express $\cosh y$ in terms of $x$. Using the identity $\cosh^2 y - \sinh^2 y = 1$, $$\cosh^2 y = 1 + \sinh^2 y = 1 + x^2.$$

Since $\cosh y > 0$ for all $y$, $$\cosh y = \sqrt{1 + x^2}.$$

Therefore, $$\frac{d}{dx}[\sinh^{-1} x] = \frac{1}{\sqrt{1 + x^2}}.$$

#### Method 2: Using Logarithmic Form

Starting with $y = \sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$, we differentiate using the chain rule.

Let $u = x + \sqrt{x^2 + 1}$, so $y = \ln u$ and $\dfrac{dy}{du} = \dfrac{1}{u}$.

Finding $\dfrac{du}{dx}$, $$\frac{du}{dx} = 1 + \frac{2x}{2\sqrt{x^2 + 1}} = 1 + \frac{x}{\sqrt{x^2 + 1}} = \frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}}.$$

Using the chain rule, $$\begin{aligned}
    \frac{dy}{dx} &= \frac{1}{u} \cdot \frac{du}{dx}\\
    &= \frac{1}{x + \sqrt{x^2 + 1}} \cdot \frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}}\\
    &= \frac{1}{\sqrt{x^2 + 1}}.
\end{aligned}$$

Both methods give the same result!

#### Summary of All Derivatives

Here are the derivatives of all six inverse hyperbolic functions:

> [!THEOREM] Derivatives of Inverse Hyperbolic Functions
> For a differentiable function $u = u(x)$:
>
> |                                                                              |                                                                                                |
> |:-----------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------|
> | $\dfrac{d}{dx}[\sinh^{-1} u] = \dfrac{1}{\sqrt{1+u^2}} \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\operatorname{csch}^{-1} u] = -\dfrac{1}{|u|\sqrt{1+u^2}} \cdot \dfrac{du}{dx}$ |
> | $\dfrac{d}{dx}[\cosh^{-1} u] = \dfrac{1}{\sqrt{u^2-1}} \cdot \dfrac{du}{dx}$ | $\dfrac{d}{dx}[\operatorname{sech}^{-1} u] = -\dfrac{1}{u\sqrt{1-u^2}} \cdot \dfrac{du}{dx}$   |
> | $\dfrac{d}{dx}[\tanh^{-1} u] = \dfrac{1}{1-u^2} \cdot \dfrac{du}{dx}$        | $\dfrac{d}{dx}[\coth^{-1} u] = \dfrac{1}{1-u^2} \cdot \dfrac{du}{dx}$                          |
>
> *Note: Domain restrictions apply for each function.*

### Worked Examples

> [!QUESTION]
> Approximate the following expressions to four decimal places:
>
> 1)  $\sinh 3$
>
> 2)  $\cosh(-2)$
>
> 3)  $\tanh(\ln 4)$
>
> 4)  $\sinh^{-1}(-2)$
>
> 5)  $\cosh^{-1} 3$
>
> 6)  $\tanh^{-1} \dfrac{3}{4}$

> [!SOLUTION]
> 1)  $\sinh 3$
>
>     Using the definition $\sinh x = \dfrac{e^x - e^{-x}}{2}$, $$\begin{aligned} \sinh 3 &= \frac{e^3 - e^{-3}}{2}\\ &= \frac{20.0855... - 0.0498...}{2}\\ &= \frac{20.0357...}{2}\\ &\approx 10.0179 \end{aligned}$$
>
> 2)  $\cosh(-2)$
>
>     Using the definition $\cosh x = \dfrac{e^x + e^{-x}}{2}$, and noting that $\cosh(-x) = \cosh x$, $$\begin{aligned} \cosh(-2) &= \cosh 2\\ &= \frac{e^2 + e^{-2}}{2}\\ &= \frac{7.3891... + 0.1353...}{2}\\ &= \frac{7.5244...}{2}\\ &\approx 3.7622 \end{aligned}$$
>
> 3)  $\tanh(\ln 4)$
>
>     Using the definition $\tanh x = \dfrac{e^x - e^{-x}}{e^x + e^{-x}}$,
>
>     First, note that $e^{\ln 4} = 4$ and $e^{-\ln 4} = e^{\ln(1/4)} = \dfrac{1}{4}$. $$\begin{aligned} \tanh(\ln 4) &= \frac{e^{\ln 4} - e^{-\ln 4}}{e^{\ln 4} + e^{-\ln 4}}\\ &= \frac{4 - \frac{1}{4}}{4 + \frac{1}{4}}\\ &= \frac{\frac{16-1}{4}}{\frac{16+1}{4}}\\ &= \frac{15}{17}\\ &\approx 0.8824 \end{aligned}$$
>
> 4)  $\sinh^{-1}(-2)$
>
>     Using the logarithmic form $\sinh^{-1} x = \ln(x + \sqrt{x^2 + 1})$, $$\begin{aligned} \sinh^{-1}(-2) &= \ln\left(-2 + \sqrt{(-2)^2 + 1}\right)\\ &= \ln\left(-2 + \sqrt{4 + 1}\right)\\ &= \ln\left(-2 + \sqrt{5}\right)\\ &= \ln(-2 + 2.2361...)\\ &= \ln(0.2361...)\\ &\approx -1.4436 \end{aligned}$$
>
> 5)  $\cosh^{-1} 3$
>
>     Using the logarithmic form $\cosh^{-1} x = \ln(x + \sqrt{x^2 - 1})$, $$\begin{aligned} \cosh^{-1} 3 &= \ln\left(3 + \sqrt{3^2 - 1}\right)\\ &= \ln\left(3 + \sqrt{9 - 1}\right)\\ &= \ln\left(3 + \sqrt{8}\right)\\ &= \ln(3 + 2.8284...)\\ &= \ln(5.8284...)\\ &\approx 1.7627 \end{aligned}$$
>
> 6)  $\tanh^{-1} \dfrac{3}{4}$
>
>     Using the logarithmic form $\tanh^{-1} x = \dfrac{1}{2}\ln\left(\dfrac{1+x}{1-x}\right)$, $$\begin{aligned} \tanh^{-1} \frac{3}{4} &= \frac{1}{2}\ln\left(\frac{1+\frac{3}{4}}{1-\frac{3}{4}}\right)\\ &= \frac{1}{2}\ln\left(\frac{\frac{7}{4}}{\frac{1}{4}}\right)\\ &= \frac{1}{2}\ln(7)\\ &= \frac{1}{2}(1.9459...)\\ &\approx 0.9730 \end{aligned}$$

> [!QUESTION]
> Approximate the following expressions to four decimal places:
>
> 1)  $\operatorname{csch}(-1)$
>
> 2)  $\operatorname{sech}(\ln 2)$
>
> 3)  $\coth 1$
>
> 4)  $\operatorname{sech}^{-1} \dfrac{1}{2}$
>
> 5)  $\coth^{-1} 3$
>
> 6)  $\operatorname{csch}^{-1}(-\sqrt{3})$

> [!SOLUTION]
> 1)  $\operatorname{csch}(-1)$
>
>     Using the definition $\operatorname{csch} x = \dfrac{1}{\sinh x} = \dfrac{2}{e^x - e^{-x}}$, $$\begin{aligned} \operatorname{csch}(-1) &= \frac{2}{e^{-1} - e^{1}}\\ &= \frac{2}{0.3679... - 2.7183...}\\ &= \frac{2}{-2.3504...}\\ &\approx -0.8509 \end{aligned}$$
>
> 2)  $\operatorname{sech}(\ln 2)$
>
>     Using the definition $\operatorname{sech} x = \dfrac{1}{\cosh x} = \dfrac{2}{e^x + e^{-x}}$,
>
>     Note that $e^{\ln 2} = 2$ and $e^{-\ln 2} = \dfrac{1}{2}$. $$\begin{aligned} \operatorname{sech}(\ln 2) &= \frac{2}{e^{\ln 2} + e^{-\ln 2}}\\ &= \frac{2}{2 + \frac{1}{2}}\\ &= \frac{2}{\frac{5}{2}}\\ &= \frac{4}{5}\\ &= 0.8000 \end{aligned}$$
>
> 3)  $\coth 1$
>
>     Using the definition $\coth x = \dfrac{\cosh x}{\sinh x} = \dfrac{e^x + e^{-x}}{e^x - e^{-x}}$, $$\begin{aligned} \coth 1 &= \frac{e^1 + e^{-1}}{e^1 - e^{-1}}\\ &= \frac{2.7183... + 0.3679...}{2.7183... - 0.3679...}\\ &= \frac{3.0862...}{2.3504...}\\ &\approx 1.3130 \end{aligned}$$
>
> 4)  $\operatorname{sech}^{-1} \dfrac{1}{2}$
>
>     We can use the fact that if $y = \operatorname{sech}^{-1} x$, then $x = \operatorname{sech} y = \dfrac{1}{\cosh y}$, which means $\cosh y = \dfrac{1}{x}$.
>
>     Therefore, $y = \cosh^{-1}\left(\dfrac{1}{x}\right)$. $$\begin{aligned} \operatorname{sech}^{-1} \frac{1}{2} &= \cosh^{-1}\left(\frac{1}{\frac{1}{2}}\right)\\ &= \cosh^{-1}(2)\\ &= \ln\left(2 + \sqrt{2^2 - 1}\right)\\ &= \ln\left(2 + \sqrt{3}\right)\\ &= \ln(2 + 1.7321...)\\ &= \ln(3.7321...)\\ &\approx 1.3170 \end{aligned}$$
>
> 5)  $\coth^{-1} 3$
>
>     Using the logarithmic form $\coth^{-1} x = \dfrac{1}{2}\ln\left(\dfrac{x+1}{x-1}\right)$ (for $|x| > 1$), $$\begin{aligned} \coth^{-1} 3 &= \frac{1}{2}\ln\left(\frac{3+1}{3-1}\right)\\ &= \frac{1}{2}\ln\left(\frac{4}{2}\right)\\ &= \frac{1}{2}\ln(2)\\ &= \frac{1}{2}(0.6931...)\\ &\approx 0.3466 \end{aligned}$$
>
> 6)  $\operatorname{csch}^{-1}(-\sqrt{3})$
>
>     We can use the fact that if $y = \operatorname{csch}^{-1} x$, then $x = \operatorname{csch} y = \dfrac{1}{\sinh y}$, which means $\sinh y = \dfrac{1}{x}$.
>
>     Therefore, $y = \sinh^{-1}\left(\dfrac{1}{x}\right)$. $$\begin{aligned} \operatorname{csch}^{-1}(-\sqrt{3}) &= \sinh^{-1}\left(\frac{1}{-\sqrt{3}}\right)\\ &= \sinh^{-1}\left(-\frac{1}{\sqrt{3}}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\left(-\frac{1}{\sqrt{3}}\right)^2 + 1}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\frac{1}{3} + 1}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \sqrt{\frac{4}{3}}\right)\\ &= \ln\left(-\frac{1}{\sqrt{3}} + \frac{2}{\sqrt{3}}\right)\\ &= \ln\left(\frac{1}{\sqrt{3}}\right)\\ &= \ln(0.5774...)\\ &\approx -0.5493 \end{aligned}$$

> [!QUESTION]
> Find the derivatives of the following functions:
>
> 1)  $f(x) = \cosh(x^2 - 1)$
>
> 2)  $y = x^2 \tanh x$
>
> 3)  $y = \ln(\sinh 2x)$

> [!SOLUTION]
> 1)  $f(x) = \cosh(x^2 - 1)$
>
>     Let $u = x^2 - 1$, so $\dfrac{du}{dx} = 2x$.
>
>     Using the chain rule with the derivative formula for cosh, $$f'(x) = \sinh u \cdot \frac{du}{dx} = \sinh(x^2 - 1) \cdot 2x.$$
>
>     Therefore, $$f'(x) = 2x\sinh(x^2 - 1).$$
>
> 2)  $y = x^2 \tanh x$
>
>     We’ll use the product rule with $u = x^2$ and $v = \tanh x$.
>
>     The derivatives are $$\frac{du}{dx} = 2x, \qquad \frac{dv}{dx} = \operatorname{sech}^2 x.$$
>
>     Applying the product rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{du}{dx} \cdot v + u \cdot \frac{dv}{dx}\\ &= 2x \cdot \tanh x + x^2 \cdot \operatorname{sech}^2 x. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = 2x\tanh x + x^2\operatorname{sech}^2 x.$$
>
> 3)  $y = \ln(\sinh 2x)$
>
>     We’ll use the chain rule. Let $u = \sinh 2x$, so $y = \ln u$.
>
>     First, find $\dfrac{du}{dx}$. Using the chain rule again with $w = 2x$, $$\frac{du}{dx} = \cosh(2x) \cdot 2 = 2\cosh 2x.$$
>
>     Now, $\dfrac{dy}{du} = \dfrac{1}{u}$, so $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx} = \frac{1}{\sinh 2x} \cdot 2\cosh 2x.$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2\cosh 2x}{\sinh 2x} = 2\coth 2x.$$

> [!QUESTION]
> Find the derivatives of the following functions:
>
> 1)  $y = \sinh^{-1}(\tan x)$
>
> 2)  $y = \tanh^{-1}(\sin 3x)$
>
> 3)  $y = \cosh^{-1}(\ln 4x)$

> [!SOLUTION]
> 1)  $y = \sinh^{-1}(\tan x)$
>
>     Let $u = \tan x$, so $\dfrac{du}{dx} = \sec^2 x$.
>
>     Using the chain rule, $$\frac{dy}{dx} = \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx} = \frac{1}{\sqrt{1+\tan^2 x}} \cdot \sec^2 x.$$
>
>     Using the identity $1 + \tan^2 x = \sec^2 x$, $$\frac{dy}{dx} = \frac{\sec^2 x}{\sqrt{\sec^2 x}} = \frac{\sec^2 x}{|\sec x|} = \frac{\sec^2 x}{\sec x} = \sec x.$$
>
>     (We assume $\sec x > 0$ in the appropriate domain.)
>
>     Therefore, $$\frac{d}{dx}[\sinh^{-1}(\tan x)] = \sec x.$$
>
> 2)  $y = \tanh^{-1}(\sin 3x)$
>
>     Let $u = \sin 3x$, so $\dfrac{du}{dx} = 3\cos 3x$.
>
>     Using the derivative formula for $\tanh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{1-u^2} \cdot \frac{du}{dx}\\ &= \frac{1}{1-\sin^2 3x} \cdot 3\cos 3x\\ &= \frac{3\cos 3x}{\cos^2 3x}\\ &= \frac{3}{\cos 3x}\\ &= 3\sec 3x. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = 3\sec 3x.$$
>
> 3)  $y = \cosh^{-1}(\ln 4x)$
>
>     Let $u = \ln 4x$, so $\dfrac{du}{dx} = \dfrac{4}{4x} = \dfrac{1}{x}$.
>
>     Using the derivative formula for $\cosh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{u^2-1}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{(\ln 4x)^2-1}} \cdot \frac{1}{x}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{x\sqrt{(\ln 4x)^2-1}}.$$

> [!QUESTION]
> Find $\dfrac{dy}{dx}$ for the following functions:
>
> 1)  $y = \sinh(4x - 8)$
>
> 2)  $y = \ln(\tanh 2x)$
>
> 3)  $y = \operatorname{sech}(e^{2x})$
>
> 4)  $y = \sinh^{-1}\left(\frac{1}{3}x\right)$
>
> 5)  $y = \cosh^{-1}(\sinh^{-1} x)$
>
> 6)  $y = \sinh^{-1}(\tanh x)$

> [!SOLUTION]
> 1)  $y = \sinh(4x - 8)$
>
>     Let $u = 4x - 8$, so $\dfrac{du}{dx} = 4$.
>
>     Using the chain rule, $$\frac{dy}{dx} = \cosh u \cdot \frac{du}{dx} = \cosh(4x - 8) \cdot 4.$$
>
>     Therefore, $$\frac{dy}{dx} = 4\cosh(4x - 8).$$
>
> 2)  $y = \ln(\tanh 2x)$
>
>     Let $u = \tanh 2x$, so $y = \ln u$ and $\dfrac{dy}{du} = \dfrac{1}{u}$.
>
>     To find $\dfrac{du}{dx}$, we use the chain rule with $v = 2x$: $$\frac{du}{dx} = \operatorname{sech}^2(2x) \cdot 2 = 2\operatorname{sech}^2(2x).$$
>
>     Using the chain rule, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{u} \cdot \frac{du}{dx}\\ &= \frac{1}{\tanh 2x} \cdot 2\operatorname{sech}^2(2x)\\ &= \frac{2\operatorname{sech}^2(2x)}{\tanh 2x}. \end{aligned}$$
>
>     We can simplify this using $\operatorname{sech} x = \dfrac{1}{\cosh x}$ and $\tanh x = \dfrac{\sinh x}{\cosh x}$: $$\begin{aligned} \frac{dy}{dx} &= \frac{2}{\cosh^2(2x)} \cdot \frac{\cosh 2x}{\sinh 2x}\\ &= \frac{2}{\cosh 2x \sinh 2x}\\ &= 2\operatorname{csch}(2x)\operatorname{sech}(2x). \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{2}{\sinh 2x \cosh 2x} = 2\operatorname{sech}(2x)\operatorname{csch}(2x).$$
>
> 3)  $y = \operatorname{sech}(e^{2x})$
>
>     Let $u = e^{2x}$, so $\dfrac{du}{dx} = 2e^{2x}$.
>
>     Using the derivative formula for sech, $$\begin{aligned} \frac{dy}{dx} &= -\operatorname{sech} u \tanh u \cdot \frac{du}{dx}\\ &= -\operatorname{sech}(e^{2x}) \tanh(e^{2x}) \cdot 2e^{2x}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = -2e^{2x}\operatorname{sech}(e^{2x})\tanh(e^{2x}).$$
>
> 4)  $y = \sinh^{-1}\left(\frac{1}{3}x\right)$
>
>     Let $u = \dfrac{1}{3}x$, so $\dfrac{du}{dx} = \dfrac{1}{3}$.
>
>     Using the derivative formula for $\sinh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{1+\left(\frac{x}{3}\right)^2}} \cdot \frac{1}{3}\\ &= \frac{1}{\sqrt{1+\frac{x^2}{9}}} \cdot \frac{1}{3}\\ &= \frac{1}{\sqrt{\frac{9+x^2}{9}}} \cdot \frac{1}{3}\\ &= \frac{1}{\frac{\sqrt{9+x^2}}{3}} \cdot \frac{1}{3}\\ &= \frac{3}{\sqrt{9+x^2}} \cdot \frac{1}{3}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{\sqrt{9+x^2}}.$$
>
> 5)  $y = \cosh^{-1}(\sinh^{-1} x)$
>
>     Let $u = \sinh^{-1} x$, so $\dfrac{du}{dx} = \dfrac{1}{\sqrt{1+x^2}}$.
>
>     Using the chain rule with the derivative formula for $\cosh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{u^2-1}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{(\sinh^{-1} x)^2-1}} \cdot \frac{1}{\sqrt{1+x^2}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{1}{\sqrt{1+x^2}\sqrt{(\sinh^{-1} x)^2-1}}.$$
>
> 6)  $y = \sinh^{-1}(\tanh x)$
>
>     Let $u = \tanh x$, so $\dfrac{du}{dx} = \operatorname{sech}^2 x$.
>
>     Using the derivative formula for $\sinh^{-1}$, $$\begin{aligned} \frac{dy}{dx} &= \frac{1}{\sqrt{1+u^2}} \cdot \frac{du}{dx}\\ &= \frac{1}{\sqrt{1+\tanh^2 x}} \cdot \operatorname{sech}^2 x. \end{aligned}$$
>
>     We can simplify using the identity $1 + \tanh^2 x = \operatorname{sech}^{-2} x + \tanh^2 x$.
>
>     Actually, let’s use $\tanh^2 x = 1 - \operatorname{sech}^2 x$ from the identity $\operatorname{sech}^2 x = 1 - \tanh^2 x$: $$1 + \tanh^2 x = 1 + (1 - \operatorname{sech}^2 x) = 2 - \operatorname{sech}^2 x.$$
>
>     Wait, let me reconsider. Using the identity $\cosh^2 x - \sinh^2 x = 1$ and dividing by $\cosh^2 x$: $$1 - \tanh^2 x = \operatorname{sech}^2 x.$$
>
>     For this problem, we need $1 + \tanh^2 x$. Let’s just leave it in that form: $$\begin{aligned} \frac{dy}{dx} &= \frac{\operatorname{sech}^2 x}{\sqrt{1+\tanh^2 x}}. \end{aligned}$$
>
>     Therefore, $$\frac{dy}{dx} = \frac{\operatorname{sech}^2 x}{\sqrt{1+\tanh^2 x}}.$$

> [!QUESTION]
> 1)  Prove the following inverse hyperbolic logarithmic form:
>
> $$\displaystyle\operatorname{csch}^{-1}(x) = \ln\!\left(\dfrac{1}{x}+\dfrac{\sqrt{1+x^{2}}}{|x|}\right), \quad x\neq 0$$

> [!SOLUTION]
> 1)  $\displaystyle\operatorname{csch}^{-1}(x) = \ln\!\left(\dfrac{1}{x}+\dfrac{\sqrt{1+x^{2}}}{|x|}\right)$, $x\neq 0$
>
>     Let $y = \operatorname{csch}^{-1}(x)$, so $\operatorname{csch} y = x$, i.e. $$\frac{2}{e^{y}-e^{-y}} = x.$$ Multiplying through by $e^{y}$, $$xe^{2y} - 2e^{y} - x = 0.$$ Let $t = e^{y}$ and solve the quadratic $xt^{2} - 2t - x = 0$: $$t = \frac{2 \pm \sqrt{4 + 4x^{2}}}{2x} = \frac{1 \pm \sqrt{1+x^{2}}}{x}.$$ Since $e^{y} > 0$, we take the sign that gives a positive value: $+$ when $x > 0$ and $-$ when $x < 0$. In both cases, $$e^{y} = \frac{1}{x} + \frac{\sqrt{1+x^{2}}}{|x|}.$$ Therefore, $$y = \ln\!\left(\frac{1}{x}+\frac{\sqrt{1+x^{2}}}{|x|}\right).$$

## Higher Order Differentiation

### Core Insights

In many applications, we need not just the first derivative of a function, but also its second, third, or even higher derivatives. These higher-order derivatives tell us about the rate of change of the rate of change, which is crucial in physics (acceleration), economics (marginal rates), and curve sketching (concavity).

#### Notation for Higher-Order Derivatives

If $y = f(x)$, we can denote higher-order derivatives in several ways:

|                        |                                                                                |
|:-----------------------|:-------------------------------------------------------------------------------|
| **First derivative:**  | $f'(x)$, $\dfrac{dy}{dx}$, $\dfrac{df}{dx}$, $y'$, $Df$, $\dfrac{d}{dx}[f(x)]$ |
| **Second derivative:** | $f''(x)$, $\dfrac{d^2y}{dx^2}$, $\dfrac{d^2f}{dx^2}$, $y''$, $D^2f$            |
| **Third derivative:**  | $f'''(x)$, $\dfrac{d^3y}{dx^3}$, $\dfrac{d^3f}{dx^3}$, $y'''$, $D^3f$          |
| **$n$th derivative:**  | $f^{(n)}(x)$, $\dfrac{d^ny}{dx^n}$, $\dfrac{d^nf}{dx^n}$, $y^{(n)}$, $D^nf$    |

> [!NOTE] Note
> The notation $\dfrac{d^2y}{dx^2}$ is read as "the second derivative of $y$ with respect to $x$" and represents differentiating twice, not squaring the derivative. It’s shorthand for $\dfrac{d}{dx}\left[\dfrac{dy}{dx}\right]$.

To find higher-order derivatives, we simply differentiate repeatedly. Each derivative is found by applying differentiation rules to the previous derivative.

#### Second Derivatives via Implicit Differentiation

Implicit differentiation can be applied repeatedly to find higher-order derivatives. After finding $\dfrac{dy}{dx}$, we can differentiate the resulting expression again with respect to $x$ to obtain $\dfrac{d^2y}{dx^2}$.

When computing the second derivative, remember that $\dfrac{dy}{dx}$ is itself a function of $x$ (and possibly $y$), so the Product Rule, Quotient Rule, and Chain Rule may be needed again.

### Worked Examples

> [!QUESTION]
> Find the first four derivatives of $f(x) = x^4 - 3x^3 + 2x^2 - 5x + 1$.

> [!SOLUTION]
> Starting with $f(x) = x^4 - 3x^3 + 2x^2 - 5x + 1$, we differentiate repeatedly:
>
> $$\begin{aligned} f'(x) &= 4x^3 - 9x^2 + 4x - 5\\ f''(x) &= 12x^2 - 18x + 4\\ f'''(x) &= 24x - 18\\ f^{(4)}(x) &= 24 \end{aligned}$$
>
> Notice that the fourth derivative is constant, so all subsequent derivatives will be zero: $f^{(5)}(x) = 0$, $f^{(6)}(x) = 0$, and so on.

> [!QUESTION]
> Find the second derivative of the following functions:
>
> 1)  $y = \sin(3x)$
>
> 2)  $y = e^{2x}$
>
> 3)  $y = \ln(x^2 + 1)$

> [!SOLUTION]
> 1)  $y = \sin(3x)$
>
>     First derivative: $$\frac{dy}{dx} = 3\cos(3x)$$
>
>     Second derivative: $$\frac{d^2y}{dx^2} = 3 \cdot (-\sin(3x)) \cdot 3 = -9\sin(3x)$$
>
> 2)  $y = e^{2x}$
>
>     First derivative: $$\frac{dy}{dx} = 2e^{2x}$$
>
>     Second derivative: $$\frac{d^2y}{dx^2} = 2 \cdot 2e^{2x} = 4e^{2x}$$
>
> 3)  $y = \ln(x^2 + 1)$
>
>     First derivative: $$\frac{dy}{dx} = \frac{2x}{x^2 + 1}$$
>
>     Second derivative (using the quotient rule): $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(x^2 + 1)(2) - 2x(2x)}{(x^2 + 1)^2}\\ &= \frac{2x^2 + 2 - 4x^2}{(x^2 + 1)^2}\\ &= \frac{2 - 2x^2}{(x^2 + 1)^2}\\ &= \frac{2(1 - x^2)}{(x^2 + 1)^2} \end{aligned}$$

> [!QUESTION]
> Given $x^2 + y^2 = 25$, we found $\dfrac{dy}{dx} = -\dfrac{x}{y}$. Find $\dfrac{d^2y}{dx^2}$.

> [!SOLUTION]
> Differentiating $\dfrac{dy}{dx} = -\dfrac{x}{y}$ with respect to $x$ using the Quotient Rule, $$\frac{d^2y}{dx^2} = \frac{d}{dx}\left[-\frac{x}{y}\right] = -\frac{y \cdot \frac{d}{dx}[x] - x \cdot \frac{d}{dx}[y]}{y^2}.$$
>
> We have $\dfrac{d}{dx}[x] = 1$ and $\dfrac{d}{dx}[y] = \dfrac{dy}{dx}$. Substituting, $$\frac{d^2y}{dx^2} = -\frac{y \cdot 1 - x \cdot \dfrac{dy}{dx}}{y^2} = -\frac{y - x\dfrac{dy}{dx}}{y^2}.$$
>
> Substituting $\dfrac{dy}{dx} = -\dfrac{x}{y}$, $$\frac{d^2y}{dx^2} = -\frac{y - x\left(-\frac{x}{y}\right)}{y^2} = -\frac{y + \frac{x^2}{y}}{y^2}.$$
>
> Simplifying the numerator, $$\frac{d^2y}{dx^2} = -\frac{\frac{y^2 + x^2}{y}}{y^2} = -\frac{y^2 + x^2}{y^3}.$$
>
> Since $x^2 + y^2 = 25$, $$\frac{d^2y}{dx^2} = -\frac{25}{y^3}.$$

> [!QUESTION]
> Find $\dfrac{d^2y}{dx^2}$ for the following implicitly defined functions:
>
> 1)  $x^2 - y^2 = 16$
>
> 2)  $xy = 1$
>
> 3)  $x^3 + y^3 = 6xy$

> [!SOLUTION]
> 1)  $x^2 - y^2 = 16$
>
>     First, find $\dfrac{dy}{dx}$ by differentiating both sides: $$2x - 2y\frac{dy}{dx} = 0 \quad \Rightarrow \quad \frac{dy}{dx} = \frac{x}{y}$$
>
>     Now differentiate $\dfrac{dy}{dx} = \dfrac{x}{y}$ using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{y(1) - x\frac{dy}{dx}}{y^2}\\ &= \frac{y - x \cdot \frac{x}{y}}{y^2}\\ &= \frac{y - \frac{x^2}{y}}{y^2}\\ &= \frac{y^2 - x^2}{y^3} \end{aligned}$$
>
>     Since $x^2 - y^2 = 16$, we have $y^2 - x^2 = -16$. Therefore, $$\frac{d^2y}{dx^2} = \frac{-16}{y^3} = -\frac{16}{y^3}$$
>
> 2)  $xy = 1$
>
>     First, find $\dfrac{dy}{dx}$: $$y + x\frac{dy}{dx} = 0 \quad \Rightarrow \quad \frac{dy}{dx} = -\frac{y}{x}$$
>
>     Now differentiate using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= -\frac{x\frac{dy}{dx} - y(1)}{x^2}\\ &= -\frac{x\left(-\frac{y}{x}\right) - y}{x^2}\\ &= -\frac{-y - y}{x^2}\\ &= -\frac{-2y}{x^2}\\ &= \frac{2y}{x^2} \end{aligned}$$
>
>     Since $xy = 1$, we have $y = \dfrac{1}{x}$. Substituting, $$\frac{d^2y}{dx^2} = \frac{2 \cdot \frac{1}{x}}{x^2} = \frac{2}{x^3}$$
>
> 3)  $x^3 + y^3 = 6xy$
>
>     First, find $\dfrac{dy}{dx}$: $$3x^2 + 3y^2\frac{dy}{dx} = 6y + 6x\frac{dy}{dx}$$
>
>     Rearranging, $$3y^2\frac{dy}{dx} - 6x\frac{dy}{dx} = 6y - 3x^2$$
>
>     $$\frac{dy}{dx}(3y^2 - 6x) = 6y - 3x^2$$
>
>     $$\frac{dy}{dx} = \frac{6y - 3x^2}{3y^2 - 6x} = \frac{3(2y - x^2)}{3(y^2 - 2x)} = \frac{2y - x^2}{y^2 - 2x}$$
>
>     Now we differentiate this expression with respect to $x$ using the quotient rule: $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(y^2 - 2x)\frac{d}{dx}[2y - x^2] - (2y - x^2)\frac{d}{dx}[y^2 - 2x]}{(y^2 - 2x)^2} \end{aligned}$$
>
>     Computing the derivatives: $$\frac{d}{dx}[2y - x^2] = 2\frac{dy}{dx} - 2x$$
>
>     $$\frac{d}{dx}[y^2 - 2x] = 2y\frac{dy}{dx} - 2$$
>
>     Substituting, $$\begin{aligned} \frac{d^2y}{dx^2} &= \frac{(y^2 - 2x)(2\frac{dy}{dx} - 2x) - (2y - x^2)(2y\frac{dy}{dx} - 2)}{(y^2 - 2x)^2} \end{aligned}$$
>
>     This can be further simplified by substituting $\dfrac{dy}{dx} = \dfrac{2y - x^2}{y^2 - 2x}$ and using the original equation $x^3 + y^3 = 6xy$, though the algebra becomes quite involved.

> [!QUESTION]
> Find $f''(x)$ for the following functions:
>
> 1)  $\dfrac{1}{x - 1}$
>
> 2)  $x^2\sin x$
>
> 3)  $(3 - 2x)^4$
>
> 4)  $\cos 4x + 2x$

> [!SOLUTION]
> 1)  $f(x) = \dfrac{1}{x - 1}$
>
>     First, we rewrite the function using negative exponents: $$f(x) = (x - 1)^{-1}.$$
>
>     Finding the first derivative using the Chain Rule: $$f'(x) = -1(x - 1)^{-2} \cdot 1 = -(x - 1)^{-2} = -\frac{1}{(x - 1)^2}.$$
>
>     To find the second derivative, we differentiate $f'(x) = -(x - 1)^{-2}$ again using the Chain Rule: $$f''(x) = -(-2)(x - 1)^{-3} \cdot 1 = 2(x - 1)^{-3}.$$
>
>     Therefore, $$f''(x) = \frac{2}{(x - 1)^3}.$$
>
> 2)  $f(x) = x^2\sin x$
>
>     This is a product of two functions, so we use the Product Rule to find the first derivative.
>
>     Let $u = x^2$ and $v = \sin x$. Then $u' = 2x$ and $v' = \cos x$.
>
>     Applying the Product Rule: $$f'(x) = u'v + uv' = 2x\sin x + x^2\cos x.$$
>
>     To find the second derivative, we differentiate $f'(x) = 2x\sin x + x^2\cos x$ term by term.
>
>     For the first term $2x\sin x$, we use the Product Rule again: $$\frac{d}{dx}[2x\sin x] = 2\sin x + 2x\cos x.$$
>
>     For the second term $x^2\cos x$, we also use the Product Rule: $$\frac{d}{dx}[x^2\cos x] = 2x\cos x + x^2(-\sin x) = 2x\cos x - x^2\sin x.$$
>
>     Combining both results: $$f''(x) = 2\sin x + 2x\cos x + 2x\cos x - x^2\sin x.$$
>
>     Simplifying by collecting like terms: $$f''(x) = 2\sin x + 4x\cos x - x^2\sin x.$$
>
>     Factoring: $$f''(x) = (2 - x^2)\sin x + 4x\cos x.$$
>
> 3)  $f(x) = (3 - 2x)^4$
>
>     Finding the first derivative using the Chain Rule: $$f'(x) = 4(3 - 2x)^3 \cdot (-2) = -8(3 - 2x)^3.$$
>
>     Finding the second derivative, again using the Chain Rule: $$f''(x) = -8 \cdot 3(3 - 2x)^2 \cdot (-2) = 48(3 - 2x)^2.$$
>
> 4)  $f(x) = \cos 4x + 2x$
>
>     Finding the first derivative: $$f'(x) = -\sin 4x \cdot 4 + 2 = -4\sin 4x + 2.$$
>
>     Finding the second derivative: $$f''(x) = -4\cos 4x \cdot 4 + 0 = -16\cos 4x.$$

> [!QUESTION]
> Let $y = A\cos 2x + B\sin 3x$, where $A$ and $B$ are constants. Show that $y^{(4)} + 13y'' + 36y = 0$.

> [!SOLUTION]
> We need to find the second and fourth derivatives of $y = A\cos 2x + B\sin 3x$.
>
> **Finding the first derivative:** $$y' = A \cdot (-\sin 2x) \cdot 2 + B \cdot \cos 3x \cdot 3 = -2A\sin 2x + 3B\cos 3x.$$
>
> **Finding the second derivative:** $$y'' = -2A \cdot \cos 2x \cdot 2 + 3B \cdot (-\sin 3x) \cdot 3 = -4A\cos 2x - 9B\sin 3x.$$
>
> **Finding the third derivative:** $$y''' = -4A \cdot (-\sin 2x) \cdot 2 - 9B \cdot \cos 3x \cdot 3 = 8A\sin 2x - 27B\cos 3x.$$
>
> **Finding the fourth derivative:** $$y^{(4)} = 8A \cdot \cos 2x \cdot 2 - 27B \cdot (-\sin 3x) \cdot 3 = 16A\cos 2x + 81B\sin 3x.$$
>
> Now we substitute into the expression $y^{(4)} + 13y'' + 36y$:
>
> $$\begin{aligned} y^{(4)} + 13y'' + 36y &= (16A\cos 2x + 81B\sin 3x) + 13(-4A\cos 2x - 9B\sin 3x)\\ &\quad + 36(A\cos 2x + B\sin 3x)\\ &= 16A\cos 2x + 81B\sin 3x - 52A\cos 2x - 117B\sin 3x\\ &\quad + 36A\cos 2x + 36B\sin 3x. \end{aligned}$$
>
> Collecting the coefficients of $\cos 2x$: $$(16A - 52A + 36A)\cos 2x = (16 - 52 + 36)A\cos 2x = 0 \cdot A\cos 2x = 0.$$
>
> Collecting the coefficients of $\sin 3x$: $$(81B - 117B + 36B)\sin 3x = (81 - 117 + 36)B\sin 3x = 0 \cdot B\sin 3x = 0.$$
>
> Therefore, $$y^{(4)} + 13y'' + 36y = 0 + 0 = 0.$$
>
> This confirms the given identity.

## Summary

## Chapter Review

Differentiate the functions defined in Exercises 1–32.

1.  $f(x) = 10x^2 + 9x - 4$

2.  $f(x) = 6x^3 - 5x^2 + x + 9$

3.  $f(x) = 15 - s + 4s^2 - 5s^4$

4.  $f(t) = 12 - 3t^4 + 4t^7$

5.  $g(x) = (x^3 - 7)(2x^2 + 3)$

6.  $k(x) = (2x^4 - 4x + 1)(6x - 5)$

7.  $h(r) = r^3(3r^4 - 7r + 2)$

8.  $g(s) = (s^3 - 5s + 9)(2s + 1)$

9.  $f(x) = (4x - 5)(3x + 2)$

10. $k(x) = (8x^2 - 6x + 1)(x - 1)$

11. $k(z) = (8 - z + 3z^2)(z^2 - 9z)$

12. $f(w) = 2w(w^3 - 7)$

13. $f(x) = 3x^3 - 2x^2 + 4x - 7$

14. $g(z) = 5z^4 - 8z^2 + z$

15. $F(t) = t^7 + (1/t^3)$

16. $s(x) = 2x + 1/(2x)$

17. $g(x) = (8x^3 - 5x)(13x^2 + 4)$

18. $H(y) = (y^5 - 2y^3)(7y^2 + y - 8)$

19. $G(t) = (t^3 - 1)(t^3 + 1)$

20. $f(t) = (8t + 15)(t^2 - 2t + 3)$

21. $f(x) = 1/(1 + x + x^2 + x^3)$

22. $p(x) = 1 + (1/x) + (1/x^2) + (1/x^3)$

23. $g(z) = \pi(2z^3 - 5z - 1)(6z^4 + 7)$

24. $N(t) = 4t(t - 1)(2t - 3)$

25. $K(s) = (3s)^{-4}$

26. $W(s) = (3s)^4$

27. $h(x) = (5x - 4)^3$

28. $s(r) = (5r - 4)^{-3}$

29. $f(t) = \frac{(3/5t) - 1}{(2/t^2) + 7}$

30. $S(w) = (2w + 1)^3$

31. $M(s) = (2s^3 - 7s^2 + 4s + 3)s^2$

32. $f(x) = (3x^2 - 5x + 8)/7$

In Exercises 33 and 34 find $y'$ by means of (a) the Quotient Rule (3.17), (b) the Product Rule (3.16), and (c) simplifying algebraically and using the Power Rule (3.13).

33. $y = (3x - 1)/x^3$

34. $y = (x^2 + 1)/x^4$

In Exercises 35 and 36 find $y'$ by (a) using the Product Rule and (b) first simplifying into two factors.

35. $y = (12x - 17)(5x + 3)$

36. $y = 8x^2(5x - 9)$

37. If $f$, $g$, and $h$ are differentiable, use the Product Rule to prove that $$\frac{d}{dx}[f(x)g(x)h(x)] = f(x)g(x)h'(x) + f(x)g'(x)h(x) + f'(x)g(x)h(x).$$

    As a corollary, let $f = g = h$ to prove that $$\frac{d}{dx}[f(x)]^3 = 3[f(x)]^2f'(x).$$

In Exercises 38–51 differentiate the following functions using chain rule

38. $f(x) = (x^3 + 2x)^{17}$

39. $f(x) = (3x^2 + 2x - 1)^6$

40. $f(x) = \left(x^3 - \frac{7}{x}\right)^{-2}$

41. $f(x) = \dfrac{1}{(5 - 2x + 1)^9}$

42. $f(x) = \dfrac{4}{(3x^2 - 2x + 1)^3}$

43. $f(x) = \sqrt[3]{x^3 - 2x + 5}$

44. $f(x) = \sqrt{4 + \sqrt[3]{x}}$

45. $f(x) = \sqrt[3]{12 + \sqrt{x}}$

46. $y=(2x-3)^7$

47. $f(x)=\left( \frac{x^2-3}{2x^2+1}\right)^2$

48. $y=x^2(1-3x^2)^{\tfrac{1}{3}}$

49. $y=\dfrac{x}{(\sqrt[3]{4x^2+3})}$

50. $f(x)=\sqrt[3]{(4x^2+3)^2}$

51. Assume that $F$ and $G$ are differentiable functions such that $F'(x)=-G(x)$ and $G'(x)=-F(x)$. Let $H(X)= [F(x)]^2-[G(x)]^2$. Find $H'(x)$.

In Exercises 52 –72, differentiate the given functions

52. $f(x) = 4\cos x + 2\sin x$

53. $f(x) = \frac{x^2}{5} + \sin x$

54. $f(x) = -4x^2\cos x$

55. $f(x) = 2\sin^2 x$

56. $f(x) = \frac{5 - \cos x}{5 + \sin x}$

57. $f(x) = \frac{\sin x}{x^2 + \sin x}$

58. $f(x) = \frac{\cot x}{1 + \csc x}$

59. $f(x) = \frac{\sec x}{1 + \tan x}$

60. $f(x) = \sin x + \cos x + \tan^2 x$

61. $f(x) = \frac{\sin x\sec x}{1 + x\tan x}$

62. $f(x) = \frac{(x^2 + 1)\cot x}{3 - \cos x\csc x}$

63. $f(x) = \tan\sqrt{x}$

64. $f(x) = 4x + 5\sin^3 x$

65. $f(x) = \tan^3(x^3)$

66. $f(x) = \sqrt{\cos(5x)}$

67. $y = \sqrt{x}\tan^3(\sqrt{x})$

68. $y = \frac{\sin x}{\sec x + 1}$

69. $y = \sin(\tan 3x)$

70. $y = \cos^3(\sin 2x)$

71. $y = (5x + 8)^2(1 - \sqrt{x})$

72. $y = (x^2 + x)^3\sin^5 x$

in Exercises 73 – 83, use implicit differentiate to differentiate the following functions with respect to $x$.

73. $8x^2 + y^2 = 10$

74. $4x^3 - 2y^3 = x$

75. $2x^3 + x^2y + y^3 = 1$

76. $5x^2 + 2x^2y + y^2 = 8$

77. $5x^3 - xy - 4y^2 = 0$

78. $x^3 + 4x^2y^2 - 3xy^3 + 2x = 0$

79. $\sin^2 3y = x + y - 1$

80. $x = \sin xy$

81. $x^2y^3 + 4xy + x - 6y = 2$

82. $4 - 7xy = (y^2 + 4)^5$

83. $y^2 = x \cos y$

In Exercises 84 – 95, find $\frac{dy}{dx}$ using logarithmic differentiation.

84. $y = x\sqrt{1+x^2}$

85. $y = \sqrt{\frac{x-1}{x+1}}$

86. $y = \frac{(x^2-8)^{1/3}\sqrt{x^2+1}}{x^6-7x+5}$

87. $y = \frac{\sin x \cos^3 x \tan^5 x}{\sqrt{x}}$

88. $y = (5x+2)^2(6x+1)^2$

89. $y = \sqrt{4x+7}(x-5)^3$

90. $y = (x^2+3)^5\sqrt{x+1}$

91. $y = (x+1)^2(x+2)^3(x+3)^4$

92. $y = \sqrt[3]{2x+1}(4x-1)^2(3x+5)^4$

93. $y = (2x-3)^5\sqrt{x+1}(7x+2)^3$

94. $y = \sqrt{(3x^2+2)}\sqrt{6x-7}$

95. $y = (x^2+3)^{3/2}(3x-4)^{5/3}\sqrt{x}$

In Exercises 96–119 find $f'(x)$ if $f(x)$ equals the given expression.

96. $\tan^{-1}(3x - 5)$

97. $\sin^{-1}\left(\dfrac{x}{3}\right)$

98. $\sin^{-1}\sqrt{x}$

99. $\tan^{-1} x^2$

100. $e^{-x} \text{arcsec}\, e^{-x}$

101. $\sqrt{\text{arcsec}\, 3x}$

102. $x^2 \arctan x^2$

103. $\tan^{-1}(\sin 2x)$

104. $(1 + \cos^{-1} 3x)^3$

105. $x^2 \sec^{-1} 5x$

106. $\ln(\arctan x^2)$

107. $\arcsin(\ln x)$

108. $\dfrac{1}{\sin^{-1} x}$

109. $\arctan\left(\dfrac{x+1}{x-1}\right)$

110. $\sec^{-1}\sqrt{x^2 - 1}$

111. $\left(\dfrac{1}{x} - \arcsin\dfrac{1}{x}\right)^4$

112. $\dfrac{\arctan x}{x^2 + 1}$

113. $\cos^{-1}(\cos e^x)$

114. $\sqrt{x}\,\sec^{-1}\sqrt{x}$

115. $\dfrac{e^{2x}}{\sin^{-1} 5x}$

116. $3^{\arcsin x^3}$

117. $x \arccos\sqrt{4x + 1}$

118. $(\tan x)^{\arctan x}$

119. $(\tan^{-1} 4x)^{\tan^{-1} 4x}$

Find $y'$ in Exercises 120 and 121.

120. $x^2 + x\sin^{-1} y = ye^x$

121. $\ln(x + y) = \tan^{-1}(xy)$

In Exercises 122–135, verify the identities.

122. $\cosh x + \sinh x = e^x$

123. $\cosh x - \sinh x = e^{-x}$

124. $\sinh(-x) = -\sinh x$

125. $\cosh(-x) = \cosh x$

126. $\sinh(x + y) = \sinh x \cosh y + \cosh x \sinh y$

127. $\cosh(x + y) = \cosh x \cosh y + \sinh x \sinh y$

128. $\sinh 2x = 2\sinh x \cosh x$

129. $\cosh 2x = \cosh^2 x + \sinh^2 x$

130. $\tanh(x + y) = \dfrac{\tanh x + \tanh y}{1 + \tanh x \tanh y}$

131. $\tanh 2x = \dfrac{2\tanh x}{1 + \tanh^2 x}$

132. $\cosh\dfrac{x}{2} = \sqrt{\dfrac{1 + \cosh x}{2}}$

133. $\tanh\dfrac{x}{2} = \dfrac{\sinh x}{1 + \cosh x}$

134. $\sinh x + \sinh y = 2\sinh\frac{1}{2}(x + y)\cosh\frac{1}{2}(x - y)$

135. $(\cosh x + \sinh x)^n = \cosh nx + \sinh nx$ for every positive integer $n$

In Exercises 136–30 find $f'(x)$ if $f(x)$ equals the given expression.

136. $\sinh 5x$

137. $\cosh\sqrt{4x^2 + 3}$

138. $\sqrt{x}\tanh\sqrt{x}$

139. $x \csch e^{4x}$

140. $(\operatorname{sech}\, x^2)(x^2 + 1)$

141. $(\coth x)(\cot x)$

142. $\cosh x^3$

143. $\sinh(x^2 + 1)$

144. $\cosh^3 x$

145. $\sinh^2 3x$

146. $\ln(\sinh 2x)$

147. $\arctan(\tanh x)$

148. $e^{4x}\operatorname{sech}\, x$

149. $\sqrt{\operatorname{sech}\, 5x}$

150. $\dfrac{1}{(\tanh x + 1)}$

151. $(1 + \cosh x)(1 - \cosh x)$

[//]: # (separator)

152. Find $y'$ if $\cosh y = ye^x$.

153. Find $y'$ if $x^2\tanh y = \ln y$.

Answers on **Page ** (Questions about proofs do not need answers)
