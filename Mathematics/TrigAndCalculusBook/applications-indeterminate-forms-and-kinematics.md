---
id: mathematics.calculus.applications-indeterminate-forms-and-kinematics
title: "Applications: Indeterminate Forms, Kinematics and Areas"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Indeterminate forms and L’Hôpital’s rule, linear kinematics and the area between curves."
order: 23
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.applications
  - mathematics.calculus.applications-volumes-and-arc-length
  - mathematics.calculus.applications-summary-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Indeterminate Forms and L’Hôpital’s Rule

### Core Insights

The techniques developed in earlier sections for evaluating limits ([Limits and Continuity](limits-and-continuity.md)) relied primarily on direct substitution and algebraic simplification. These methods work well when the limit can be evaluated straightforwardly, but they break down when substitution produces an expression whose value cannot be determined from the form alone. Such expressions are called *indeterminate forms*, and this section introduces a powerful and systematic method for resolving them.

#### Indeterminate Forms

When evaluating $\displaystyle\lim_{x \to a} \frac{f(x)}{g(x)}$, direct substitution sometimes produces a quotient in which both numerator and denominator tend to zero, or both tend to infinity. Neither $\dfrac{0}{0}$ nor $\dfrac{\infty}{\infty}$ has a defined numerical value, and the limit could in principle be any real number, infinity, or fail to exist altogether — the form alone gives no information. These are the two primary indeterminate forms.

The complete list of indeterminate forms that arise in practice is $$\frac{0}{0}, \qquad \frac{\infty}{\infty}, \qquad 0 \cdot \infty, \qquad \infty - \infty, \qquad 1^{\infty}, \qquad 0^{0}, \qquad \infty^{0}.$$ Each form requires its own treatment, though all are ultimately resolved by converting the expression into one of the quotient forms $\dfrac{0}{0}$ or $\dfrac{\infty}{\infty}$ and then applying the central tool of this section.

It is worth noting that not every expression that superficially resembles one of these forms is genuinely indeterminate. For instance, $\dfrac{1}{0}$ is not indeterminate — it indicates that the limit is infinite or fails to exist — and $\dfrac{0}{\infty}$ is not indeterminate either, since it evaluates directly to zero.

#### L’Hôpital’s Rule

The principal result of this section provides a remarkably direct way to evaluate limits of the forms $\dfrac{0}{0}$ and $\dfrac{\infty}{\infty}$.

> [!NOTE] L’Hôpital’s Rule
> Suppose that $f$ and $g$ are differentiable on an open interval containing $a$, with $g'(x) \neq 0$ near $a$. If $\displaystyle\lim_{x \to a} \frac{f(x)}{g(x)}$ produces the indeterminate form $\dfrac{0}{0}$ or $\dfrac{\infty}{\infty}$, then $$\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)},$$ provided the limit on the right exists or equals $\pm\infty$. Here $a$ may be a finite number, $+\infty$, or $-\infty$.

The rule states that we differentiate the numerator and denominator *separately* before taking the limit. This is emphatically not the quotient rule: we do not differentiate $f/g$ as a single expression. The limit of the ratio of the derivatives replaces the original limit. If the result is again indeterminate, the rule may be applied a second time — and as many further times as necessary.

#### The Form $0 \cdot \infty$

When a limit produces the form $0 \cdot \infty$, l’Hôpital’s rule cannot be applied directly because the expression is a product, not a quotient. The strategy is to rewrite the product as a quotient by moving one factor into the denominator as its reciprocal: $$f(x) \cdot g(x) = \frac{f(x)}{1/g(x)} \qquad \text{or} \qquad f(x) \cdot g(x) = \frac{g(x)}{1/f(x)}.$$ The resulting quotient will be of the form $\dfrac{0}{0}$ or $\dfrac{\infty}{\infty}$, and l’Hôpital’s rule may then be applied. The choice of which factor to move to the denominator is a matter of judgement; one arrangement often leads to a simpler derivative than the other, and some trial may be necessary.

#### The Form $\infty - \infty$

The difference of two quantities that each tend to infinity is also indeterminate, since the two infinities may grow at different rates. The approach here is to convert the difference into a single fraction by finding a common denominator, which typically produces a $\dfrac{0}{0}$ form amenable to l’Hôpital’s rule. When the expressions involve radicals rather than rational functions, rationalising the numerator by multiplying by the conjugate is often more efficient.

#### The Exponential Forms $1^{\infty}$, $0^{0}$, and $\infty^{0}$

These forms arise from expressions of the type $f(x)^{g(x)}$ where the base and exponent interact in a way that leaves the limiting value undetermined. The standard technique is to take the natural logarithm. If $y = f(x)^{g(x)}$, then $$\ln y = g(x) \ln f(x),$$ which transforms the exponential indeterminate form into the product form $0 \cdot \infty$, handled as described above. Once the limit of $\ln y$ has been found, let’s say it equals $L$; the original limit is recovered by exponentiating: $$\lim_{x \to a} f(x)^{g(x)} = e^{L}.$$ This two-step procedure, logarithm first, exponentiate at the end, is the standard template for all three exponential indeterminate forms.

> [!NOTE] Key Observation
> A common error when applying l’Hôpital’s rule is to use the quotient rule on $f/g$ rather than differentiating the numerator and denominator separately. The rule requires computing $f'$ and $g'$ independently and forming the new quotient $f'/g'$. Additionally, the rule applies only when the original limit is genuinely indeterminate; applying it to a limit that is already determinate will generally produce an incorrect answer. Always verify the indeterminate form before proceeding.

### Worked Examples

> [!QUESTION]
> Use l’Hôpital’s Rule to evaluate the following limits.
>
> 1)  $\displaystyle\lim_{x \to 2}  \frac{x^3 - 7x^2 + 10x}{x^2 + x - 6}$
>
> 2)  $\displaystyle\lim_{w \to -4} \frac{\sin(\pi w)}{w^2 - 16}$
>
> 3)  $\displaystyle\lim_{t \to \infty} \frac{\ln(3t)}{t^2}$
>
> 4)  $\displaystyle\lim_{x \to 0}  \frac{x - \sin x}{x^3}$

> [!SOLUTION]
> 1)  Substituting $x = 2$ directly gives $$\frac{8 - 28 + 20}{4 + 2 - 6} = \frac{0}{0},$$ confirming an indeterminate form. Applying l’Hôpital’s rule by differentiating the numerator and denominator separately, $\lim_{x \to 2} \frac{x^3 - 7x^2 + 10x}{x^2 + x - 6}$
>         $$= \lim_{x \to 2} \frac{3x^2 - 14x + 10}{2x + 1}.$$ Substituting $x = 2$ now yields a determinate expression: $$= \frac{3(4) - 14(2) + 10}{2(2) + 1} = \frac{12 - 28 + 10}{5} = \frac{-6}{5}.$$
>
> 2)  Substituting $w = -4$ gives $\sin(-4\pi) = 0$ in the numerator and $16 - 16 = 0$ in the denominator, so this is again a $\dfrac{0}{0}$ form. Differentiating numerator and denominator separately, $$\lim_{w \to -4} \frac{\sin(\pi w)}{w^2 - 16} = \lim_{w \to -4} \frac{\pi\cos(\pi w)}{2w}.$$ Substituting $w = -4$, $$= \frac{\pi\cos(-4\pi)}{2(-4)} = \frac{\pi \cdot 1}{-8} = -\frac{\pi}{8}.$$
>
> 3)  As $t \to \infty$, the numerator $\ln(3t) \to \infty$ and the denominator $t^2 \to \infty$, giving the form $\dfrac{\infty}{\infty}$. Applying l’Hôpital’s rule, $$\lim_{t \to \infty} \frac{\ln(3t)}{t^2} = \lim_{t \to \infty} \frac{1/t}{2t} = \lim_{t \to \infty} \frac{1}{2t^2}.$$ As $t \to \infty$, this tends to zero. Therefore, $$\lim_{t \to \infty} \frac{\ln(3t)}{t^2} = 0.$$ This result reflects the general principle that polynomial growth dominates logarithmic growth as $t \to \infty$.
>
> 4)  Substituting $x = 0$ produces $\dfrac{0}{0}$. Applying l’Hôpital’s rule once, $$\lim_{x \to 0} \frac{x - \sin x}{x^3} = \lim_{x \to 0} \frac{1 - \cos x}{3x^2}.$$ Substituting again gives $\dfrac{0}{0}$, so we apply the rule a second time: $$= \lim_{x \to 0} \frac{\sin x}{6x}.$$ This is still $\dfrac{0}{0}$, so we apply the rule a third time: $$= \lim_{x \to 0} \frac{\cos x}{6} = \frac{\cos 0}{6} = \frac{1}{6}.$$ This example illustrates that l’Hôpital’s rule may need to be applied repeatedly until a determinate form is reached.

> [!QUESTION]
> Use l’Hôpital’s Rule to evaluate the following limits.
>
> 1)  $\displaystyle\lim_{t \to \infty}  \left[t\ln\!\left(1 + \frac{3}{t}\right)\right]$
>
> 2)  $\displaystyle\lim_{w \to 0^{+}} \left[w^2 \ln(4w^2)\right]$
>
> 3)  $\displaystyle\lim_{x \to 0}    \left(\frac{1}{\sin x} - \frac{1}{x}\right)$

> [!SOLUTION]
> 1)  As $t \to \infty$, we have $\ln\!\left(1 + \dfrac{3}{t}\right) \to \ln 1 = 0$ while $t \to \infty$, giving the form $\infty \cdot 0$. To apply l’Hôpital’s rule, we rewrite the product as a quotient by moving $t$ into the denominator: $$\lim_{t \to \infty} t\ln\!\left(1 + \frac{3}{t}\right) = \lim_{t \to \infty} \frac{\ln\!\left(1 + \frac{3}{t}\right)}{1/t}.$$ This is now $\dfrac{0}{0}$. Differentiating numerator and denominator with respect to $t$, $$= \lim_{t \to \infty} \frac{\dfrac{1}{1 + 3/t} \cdot \left(-\dfrac{3}{t^2}\right)}{-1/t^2} = \lim_{t \to \infty} \frac{3}{1 + 3/t}.$$ As $t \to \infty$, the term $3/t \to 0$, so the limit equals $\dfrac{3}{1} = 3$.
>
> 2)  As $w \to 0^{+}$, we have $w^2 \to 0$ and $\ln(4w^2) \to -\infty$, giving the form $0 \cdot (-\infty)$. Rewriting with $w^2$ moved to the denominator, $$\lim_{w \to 0^{+}} w^2 \ln(4w^2) = \lim_{w \to 0^{+}} \frac{\ln(4w^2)}{1/w^2}.$$ This is now $\dfrac{-\infty}{\infty}$. Applying l’Hôpital’s rule, $$= \lim_{w \to 0^{+}} \frac{2/w}{-2/w^3} = \lim_{w \to 0^{+}} \frac{2}{w} \cdot \left(-\frac{w^3}{2}\right) = \lim_{w \to 0^{+}} (-w^2) = 0.$$
>
> 3)  As $x \to 0^{+}$, both $\dfrac{1}{\sin x}$ and $\dfrac{1}{x}$ tend to $+\infty$, giving the form $\infty - \infty$. As $x \to 0^{-}$, both tend to $-\infty$, giving $-\infty + \infty$. In neither case does the form reveal the limit. The appropriate strategy is to combine the two fractions over a common denominator: $$\lim_{x \to 0}\left(\frac{1}{\sin x} - \frac{1}{x}\right) = \lim_{x \to 0} \frac{x - \sin x}{x\sin x}.$$ Substituting $x = 0$ gives $\dfrac{0}{0}$. Applying l’Hôpital’s rule, $$= \lim_{x \to 0} \frac{1 - \cos x}{\sin x + x\cos x}.$$ This is still $\dfrac{0}{0}$. Applying the rule again, $$= \lim_{x \to 0} \frac{\sin x}{2\cos x - x\sin x} = \frac{0}{2 - 0} = 0.$$ Therefore $\displaystyle\lim_{x \to 0}\!\left(\dfrac{1}{\sin x} - \dfrac{1}{x}\right) = 0$.

> [!QUESTION]
> Use l’Hôpital’s Rule to evaluate the following limits.
>
> 1)  $\displaystyle\lim_{x \to 0}  (1 + 3x)^{1/(2x)}$
>
> 2)  $\displaystyle\lim_{y \to 0^{+}} [\cos(2y)]^{1/y^2}$
>
> 3)  $\displaystyle\lim_{x \to \infty} [e^x + x]^{1/x}$

> [!SOLUTION]
> Each limit involves an expression of the form $f(x)^{g(x)}$. The standard technique is to let $y$ denote the expression, take the natural logarithm to bring the exponent down, evaluate the resulting limit using l’Hôpital’s rule, and then exponentiate to recover the original limit.
>
> 1)  As $x \to 0$, the base $1 + 3x \to 1$ and the exponent $\dfrac{1}{2x} \to \infty$, giving the form $1^{\infty}$. Let $y = (1 + 3x)^{1/(2x)}$, so that $$\ln y = \frac{1}{2x}\ln(1 + 3x) = \frac{\ln(1 + 3x)}{2x}.$$ As $x \to 0$ this is $\dfrac{0}{0}$. Applying l’Hôpital’s rule, $$\lim_{x \to 0} \ln y = \lim_{x \to 0} \frac{\dfrac{3}{1+3x}}{2} = \frac{3}{2}.$$ Therefore, $$\lim_{x \to 0}(1 + 3x)^{1/(2x)} = e^{3/2}.$$
>
> 2)  As $y \to 0^{+}$, the base $\cos(2y) \to 1$ and the exponent $\dfrac{1}{y^2} \to \infty$, so this is the form $1^{\infty}$. Let $u = [\cos(2y)]^{1/y^2}$, so that $$\ln u = \frac{\ln(\cos 2y)}{y^2}.$$ As $y \to 0^{+}$, $\ln(\cos 2y) \to \ln 1 = 0$, giving the indeterminate form $\dfrac{0}{0}$. Applying l’Hôpital’s rule, $$\lim_{y \to 0^{+}} \frac{\ln(\cos 2y)}{y^2} = \lim_{y \to 0^{+}} \frac{-2\sin(2y)/\cos(2y)}{2y} = \lim_{y \to 0^{+}} \frac{-\sin(2y)}{y\cos(2y)}.$$ This is again $\dfrac{0}{0}$. Applying the rule once more, $$= \lim_{y \to 0^{+}} \frac{-2\cos(2y)}{\cos(2y) - 2y\sin(2y)} = \frac{-2 \cdot 1}{1 - 0} = -2.$$ Therefore, $$\lim_{y \to 0^{+}} [\cos(2y)]^{1/y^2} = e^{-2}.$$
>
> 3)  As $x \to \infty$, the base $e^x + x \to \infty$ and the exponent $\dfrac{1}{x} \to 0$, giving the form $\infty^{0}$. Let $y = [e^x + x]^{1/x}$, so that $$\ln y = \frac{\ln(e^x + x)}{x}.$$ As $x \to \infty$ this is $\dfrac{\infty}{\infty}$. Applying l’Hôpital’s rule, $$\lim_{x \to \infty} \frac{\ln(e^x + x)}{x} = \lim_{x \to \infty} \frac{(e^x + 1)/(e^x + x)}{1} = \lim_{x \to \infty} \frac{e^x + 1}{e^x + x}.$$ This is $\dfrac{\infty}{\infty}$, so we apply the rule again: $$= \lim_{x \to \infty} \frac{e^x}{e^x + 1}.$$ Dividing numerator and denominator by $e^x$, $$= \lim_{x \to \infty} \frac{1}{1 + e^{-x}} = \frac{1}{1 + 0} = 1.$$ Therefore, $$\lim_{x \to \infty} [e^x + x]^{1/x} = e^{1} = e.$$

> [!QUESTION]
> Prove that $\displaystyle \sqrt{ab} = \lim_{x \to \infty}\left(\frac{a^{1/x} + b^{1/x}}{2}\right)^{\!x}$.

> [!SOLUTION]
> As $x \to \infty$, both $a^{1/x} \to 1$ and $b^{1/x} \to 1$, so the base tends to $\dfrac{1+1}{2} = 1$ while the exponent tends to $\infty$. This is the indeterminate form $1^{\infty}$.
>
> Let $$y = \left(\frac{a^{1/x} + b^{1/x}}{2}\right)^{\!x}.$$ Taking the natural logarithm, $$\ln y = x \ln\!\left(\frac{a^{1/x} + b^{1/x}}{2}\right) = \frac{\ln\!\left(\dfrac{a^{1/x} + b^{1/x}}{2}\right)}{1/x}.$$ As $x \to \infty$ the numerator tends to $\ln 1 = 0$ and the denominator tends to $0$, so this is the form $\dfrac{0}{0}$. Applying l’Hôpital’s rule, we differentiate the numerator and denominator with respect to $x$.
>
> For the numerator, let $u = \dfrac{a^{1/x} + b^{1/x}}{2}$, so that the numerator is $\ln u$. Using the chain rule, $$\frac{d}{dx}\!\left[\ln\!\left(\frac{a^{1/x}+b^{1/x}}{2}\right)\right] = \frac{1}{a^{1/x}+b^{1/x}} \cdot \frac{d}{dx}\!\left[a^{1/x}+b^{1/x}\right].$$ Since $\dfrac{d}{dx}\!\left[a^{1/x}\right] = a^{1/x} \cdot \ln a \cdot \left(-\dfrac{1}{x^2}\right)$, and similarly for $b^{1/x}$, the derivative of the numerator is $$\frac{-\dfrac{1}{x^2}\!\left(a^{1/x}\ln a + b^{1/x}\ln b\right)}{a^{1/x}+b^{1/x}}.$$ The derivative of the denominator $1/x$ is $-1/x^2$. Applying l’Hôpital’s rule, $$\lim_{x \to \infty} \frac{\ln\!\left(\dfrac{a^{1/x}+b^{1/x}}{2}\right)}{1/x} = \lim_{x \to \infty} \frac{-\dfrac{1}{x^2}\!\left(a^{1/x}\ln a + b^{1/x}\ln b\right)}{a^{1/x}+b^{1/x}} \cdot \frac{1}{-1/x^2}.$$ The factors of $-1/x^2$ cancel, leaving $$= \lim_{x \to \infty} \frac{a^{1/x}\ln a + b^{1/x}\ln b}{a^{1/x}+b^{1/x}}.$$ As $x \to \infty$, we have $a^{1/x} \to 1$ and $b^{1/x} \to 1$. Substituting these limiting values, $$= \frac{\ln a + \ln b}{1 + 1} = \frac{\ln(ab)}{2} = \ln\sqrt{ab}.$$ Therefore $\displaystyle\lim_{x \to \infty} \ln y = \ln\sqrt{ab}$, and exponentiating both sides, $$\lim_{x \to \infty} y = e^{\ln\sqrt{ab}} = \sqrt{ab}.$$ Hence, $$\lim_{x \to \infty}\left(\frac{a^{1/x}+b^{1/x}}{2}\right)^{\!x} = \sqrt{ab}.$$

## Linear Kinematics

### Core Insights

One of the most natural and historically significant applications of the derivative is the analysis of motion. When a particle moves along a straight line, its position, velocity, and acceleration are not independent quantities; they are connected through differentiation. This section develops that connection precisely and shows how the full kinematic picture of a moving body can be extracted from a single function describing its position.

#### Position, Displacement, and Distance

Consider a particle moving along a straight line. Its *position* at time $t$ is described by a function $s(t)$, which measures the particle's signed displacement from a fixed reference point, typically the origin. The sign of $s(t)$ indicates direction: by convention, positive values correspond to one direction along the line and negative values to the other.

It is important to distinguish between *displacement* and *distance travelled*. The displacement over a time interval $[t_1, t_2]$ is the net change in position, $$\Delta s = s(t_2) - s(t_1),$$. It may be positive, negative, or zero depending on where the particle ends up relative to where it started. The total distance travelled, on the other hand, accounts for all motion regardless of direction and is never negative. A particle that moves forward and then returns partway will have a positive distance travelled but a smaller displacement.

#### Velocity

The *average velocity* of the particle over the interval $[t, t + \Delta t]$ is the ratio of displacement to elapsed time: $$v_{\text{avg}} = \frac{s(t + \Delta t) - s(t)}{\Delta t}.$$ Taking the limit as $\Delta t \to 0$ yields the *instantaneous velocity*, which is precisely the derivative of the position function: $$v(t) = \frac{ds}{dt} = s'(t).$$ Velocity is a signed quantity. When $v(t) > 0$, the particle moves in the positive direction; when $v(t) < 0$, it moves in the negative direction; and when $v(t) = 0$, the particle is momentarily at rest. The *speed* of the particle is the magnitude of the velocity, $|v(t)|$, which is always non-negative and carries no directional information.

#### Acceleration

Just as velocity describes how rapidly position changes, *acceleration* describes how rapidly velocity changes. The instantaneous acceleration is the derivative of the velocity function with respect to time, which is equivalently the second derivative of the position function: $$a(t) = \frac{dv}{dt} = v'(t) = \frac{d^2s}{dt^2} = s''(t).$$ Acceleration is also a signed quantity. When $a(t) > 0$, the velocity is increasing; when $a(t) < 0$, the velocity is decreasing. The physical interpretation depends on the direction of motion. If the velocity and acceleration have the *same* sign, the particle is speeding up; if they have *opposite* signs, the particle is slowing down. This distinction is summarised below.

| Sign of $v(t)$ | Sign of $a(t)$ |                   Motion                   |
|:--------------:|:--------------:|:------------------------------------------:|
|      $+$       |      $+$       | Moving in positive direction, speeding up  |
|      $+$       |      $-$       | Moving in positive direction, slowing down |
|      $-$       |      $+$       | Moving in negative direction, slowing down |
|      $-$       |      $-$       | Moving in negative direction, speeding up  |

#### The Kinematic Chain

The relationships between position, velocity, and acceleration form a natural hierarchy connected by differentiation: $$s(t) \xrightarrow{\dfrac{d}{dt}} v(t) \xrightarrow{\dfrac{d}{dt}} a(t).$$ Given a position function $s(t)$, one differentiation yields the velocity and a second yields the acceleration. The position function therefore encodes the particle's complete kinematic description, and extracting that information is a matter of systematic differentiation.

#### Special Instants and Turning Points

Several kinematically significant events can be identified by examining the signs and zeros of $v(t)$ and $a(t)$.

A *turning point* occurs when $v(t) = 0$ and the velocity changes sign. At such a point, the particle momentarily comes to rest and then reverses direction. Not every zero of $v(t)$ is a turning point; if $v(t) = 0$ but does not change sign, the particle pauses and continues in the same direction, so you must always check the sign of $v$ on either side of the zero.

The particle has maximum speed when $|v(t)|$ is greatest, which requires examining the velocity over the entire time interval of interest. The particle has maximum displacement from the origin when $s(t)$ reaches a local extremum, which, by the standard theory of critical points, requires $v(t) = s'(t) = 0$.

#### Units

The units of each kinematic quantity follow directly from the differentiation. If position is measured in metres and time in seconds, then velocity has units of metres per second (m/s) and acceleration has units of metres per second squared (m/s$^2$). Careful attention to units is essential when interpreting numerical results.

> [!NOTE] Key Observation
> The sign of the velocity tells us the *direction* of motion. In contrast, the sign of the acceleration tells us whether the particle is *speeding up or slowing down only when considered alongside the sign of the velocity*. A negative acceleration does not necessarily mean the particle is decelerating; if the particle is already moving in the negative direction, a negative acceleration means it is moving faster. Always interpret $a(t)$ in conjunction with $v(t)$ rather than in isolation.

### Worked Examples

> [!QUESTION]
> A particle moves along a straight line with position function $\displaystyle s(t) = t^3 - 6t^2 + 9t - 4, \qquad t \geq 0$, where $s$ is in metres and $t$ is in seconds.
>
> 1)  Find the velocity and acceleration at time $t$.
>
> 2)  Find the velocity and acceleration at $t = 2$ s and interpret both values.
>
> 3)  At what times is the particle at rest?
>
> 4)  At what times is the particle moving in the positive direction?
>
> 5)  Find the total distance travelled in the first $5$ seconds.

> [!SOLUTION]
> 1)  Differentiating the position function, $$v(t) = s'(t) = 3t^2 - 12t + 9.$$ Differentiating again, $$a(t) = v'(t) = 6t - 12.$$
>
> 2)  Substituting $t = 2$ into the velocity and acceleration, $$v(2) = 3(4) - 12(2) + 9 = 12 - 24 + 9 = -3 \text{ m/s},$$ $$a(2) = 6(2) - 12 = 0 \text{ m/s}^2.$$ The negative velocity indicates the particle is moving in the negative direction at $t = 2$ s. The zero acceleration means the velocity is neither increasing nor decreasing at that instant — $t = 2$ is an inflexion point of the velocity function, the moment at which the particle transitions from decelerating to accelerating.
>
> 3)  The particle is at rest when $v(t) = 0$: $$3t^2 - 12t + 9 = 0 \implies 3(t^2 - 4t + 3) = 0 \implies 3(t-1)(t-3) = 0.$$ The particle is at rest at $t = 1$ s and $t = 3$ s.
>
> 4)  The particle moves in the positive direction when $v(t) > 0$. Since $v(t) = 3(t-1)(t-3)$, we examine the sign of each factor.
>
>     |    Interval    | Sign of $(t-1)$ | Sign of $(t-3)$ | Sign of $v$ | Direction |
>     |:--------------:|:---------------:|:---------------:|:-----------:|:---------:|
>     |   $(0,\;1)$    |       $-$       |       $-$       |     $+$     | Positive  |
>     |   $(1,\;3)$    |       $+$       |       $-$       |     $-$     | Negative  |
>     | $(3,\;\infty)$ |       $+$       |       $+$       |     $+$     | Positive  |
>
>     The particle moves in the positive direction on $(0, 1)$ and $(3, \infty)$.
>
> 5)  To find the total distance, we cannot simply compute $|s(5) - s(0)|$ because the particle changes direction at $t = 1$ and $t = 3$. We evaluate $s$ at the turning points and endpoints, then sum the distances of each sub-journey. $$\begin{aligned} s(0) &= 0 - 0 + 0 - 4 = -4 \text{ m}, \\ s(1) &= 1 - 6 + 9 - 4 = 0 \text{ m}, \\ s(3) &= 27 - 54 + 27 - 4 = -4 \text{ m}, \\ s(5) &= 125 - 150 + 45 - 4 = 16 \text{ m}. \end{aligned}$$
>
>     The particle travels from $s = -4$ to $s = 0$ (distance $4$ m), then from $s = 0$ back to $s = -4$ (distance $4$ m), then from $s = -4$ to $s = 16$ (distance $20$ m). The total distance travelled is $$4 + 4 + 20 = 28 \text{ m}.$$

> [!QUESTION]
> A particle moves along a straight line with position function $\displaystyle  s(t) = 2t^3 - 15t^2 + 36t + 2, \qquad t \geq 0$, where $s$ is in metres and $t$ is in seconds.
>
> 1)  Find the velocity function and determine when the particle is at rest.
>
> 2)  Determine the intervals on which the particle is speeding up and slowing down.
>
> 3)  Find the position of the particle when it first comes to rest.

> [!SOLUTION]
> 1)  Differentiating, $$v(t) = 6t^2 - 30t + 36 = 6(t^2 - 5t + 6) = 6(t-2)(t-3).$$ Setting $v(t) = 0$ gives $t = 2$ s and $t = 3$ s. These are the instants at which the particle is momentarily at rest.
>
> 2)  The acceleration is $$a(t) = v'(t) = 12t - 30 = 6(2t - 5).$$ Setting $a(t) = 0$ gives $t = \dfrac{5}{2}$ s. The sign of $a(t)$ is negative for $t < \dfrac{5}{2}$ and positive for $t > \dfrac{5}{2}$.
>
>     Recall that the particle speeds up when $v$ and $a$ have the same sign, and slows down when they have opposite signs. We combine the sign analyses of $v(t)$ and $a(t)$ across the relevant intervals.
>
>     |            Interval             | Sign of $v$ | Sign of $a$ |    Motion    |     |
>     |:-------------------------------:|:-----------:|:-----------:|:------------:|:---:|
>     |      $\left(0,\; 2\right)$      |     $+$     |     $-$     | Slowing down |     |
>     | $\left(2,\; \frac{5}{2}\right)$ |     $-$     |     $-$     | Speeding up  |     |
>     | $\left(\frac{5}{2},\; 3\right)$ |     $-$     |     $+$     | Slowing down |     |
>     |   $\left(3,\; \infty\right)$    |     $+$     |     $+$     | Speeding up  |     |
>
>     The particle is speeding up on $\left(2, \dfrac{5}{2}\right)$ and $(3, \infty)$, and slowing down on $(0, 2)$ and $\left(\dfrac{5}{2}, 3\right)$.
>
> 3)  The particle first comes to rest at $t = 2$ s. Substituting into the position function, $$s(2) = 2(8) - 15(4) + 36(2) + 2 = 16 - 60 + 72 + 2 = 30 \text{ m}.$$ When the particle first comes to rest, it is at position $s = 30$ m.

> [!QUESTION]
> A stone is thrown vertically upward from the edge of a cliff $80$ m above the ground. The height of the stone above the ground at time $t$ seconds is given by $\displaystyle h(t) = 80 + 20t - 5t^2, \qquad t \geq 0$.
>
> 1)  Find the velocity of the stone at $t = 1$ s and $t = 4$ s, and interpret each value.
>
> 2)  Find the maximum height reached by the stone.
>
> 3)  At what time does the stone hit the ground, and what is its velocity at impact?
>
> 4)  Find the acceleration of the stone at any time $t$ and comment on its value.

> [!SOLUTION]
> 1)  Differentiating the height function, $$v(t) = h'(t) = 20 - 10t.$$ At $t = 1$ s, $$v(1) = 20 - 10 = 10 \text{ m/s}.$$ The positive value confirms the stone is still moving upward at $t = 1$ s.
>
>     At $t = 4$ s, $$v(4) = 20 - 40 = -20 \text{ m/s}.$$ The negative value indicates the stone is now falling — it has passed its highest point and is descending at $20$ m/s.
>
> 2)  The stone reaches its maximum height when $v(t) = 0$, since this is the instant at which it stops rising and begins to fall: $$20 - 10t = 0 \implies t = 2 \text{ s}.$$ Substituting into the height function, $$h(2) = 80 + 20(2) - 5(4) = 80 + 40 - 20 = 100 \text{ m}.$$ The maximum height reached is $100$ m above the ground.
>
> 3)  The stone hits the ground when $h(t) = 0$: $$80 + 20t - 5t^2 = 0 \implies 5t^2 - 20t - 80 = 0 \implies t^2 - 4t - 16 = 0.$$ Applying the quadratic formula, $$t = \frac{4 \pm \sqrt{16 + 64}}{2} = \frac{4 \pm \sqrt{80}}{2} = \frac{4 \pm 4\sqrt{5}}{2} = 2 \pm 2\sqrt{5}.$$ Since $t \geq 0$, we take the positive root: $t = 2 + 2\sqrt{5} \approx 6.47$ s.
>
>     The velocity at impact is $$v(2 + 2\sqrt{5}) = 20 - 10(2 + 2\sqrt{5}) = 20 - 20 - 20\sqrt{5} = -20\sqrt{5} \approx -44.7 \text{ m/s}.$$ The negative sign confirms the stone is moving downward at impact. The speed at impact is $20\sqrt{5} \approx 44.7$ m/s.
>
> 4)  Differentiating the velocity, $$a(t) = v'(t) = -10 \text{ m/s}^2.$$ The acceleration is constant throughout the motion. This is the acceleration due to gravity (taking downward as negative), confirming that the model assumes no air resistance. The stone decelerates at a constant rate on the way up and accelerates at the same constant rate on the way down.

> [!QUESTION]
> The position of a particle moving along a straight line is given by $\displaystyle s(t) = \frac{t^3}{3} - \frac{7t^2}{2} + 10t - 6, \qquad 0 \leq t \leq 6$, where $s$ is in metres, and $t$ is in seconds.
>
> 1)  Find all turning points of the particle and the position at each.
>
> 2)  Find the total distance travelled over the interval $[0, 6]$.
>
> 3)  At what instant is the acceleration zero, and what is the velocity at that instant?

> [!SOLUTION]
> 1)  Differentiating, $$v(t) = t^2 - 7t + 10 = (t-2)(t-5).$$ The velocity is zero at $t = 2$ s and $t = 5$ s. To confirm that each is a turning point, we check that the velocity changes sign at each zero. Since the coefficient of $t^2$ is positive, $v(t) > 0$ outside the roots and $v(t) < 0$ between them. The sign does change at both $t = 2$ and $t = 5$, so both are genuine turning points.
>
>     The positions at the turning points are $$\begin{aligned} s(2) &= \frac{8}{3} - \frac{28}{2} + 20 - 6 = \frac{8}{3} - 14 + 20 - 6 = \frac{8}{3} = \frac{8}{3} \text{ m}, \\[6pt] s(5) &= \frac{125}{3} - \frac{175}{2} + 50 - 6 = \frac{250 - 525 + 300 - 36}{6} = \frac{-11}{6} \text{ m}. \end{aligned}$$
>
> 2)  We evaluate $s$ at both turning points and at the endpoints $t = 0$ and $t = 6$: $$s(0) = -6 \text{ m}, \qquad s(2) = \frac{8}{3} \text{ m}, \qquad s(5) = -\frac{11}{6} \text{ m}, \qquad s(6) = \frac{216}{3} - \frac{252}{2} + 60 - 6 = \frac{2}{3} \text{ m}.$$ The particle travels from $s(0) = -6$ to $s(2) = \dfrac{8}{3}$, then from $s(2) = \dfrac{8}{3}$ back to $s(5) = -\dfrac{11}{6}$, then from $s(5) = -\dfrac{11}{6}$ forward to $s(6) = \dfrac{2}{3}$. The distances of each leg are
>
>     $$\begin{aligned} d_1 &= \left|\frac{8}{3} - (-6)\right| = \left|\frac{8}{3} + 6\right| = \frac{26}{3} \text{ m}, \\[6pt] d_2 &= \left|-\frac{11}{6} - \frac{8}{3}\right| = \left|-\frac{11}{6} - \frac{16}{6}\right| = \frac{27}{6} = \frac{9}{2} \text{ m}, \\[6pt] d_3 &= \left|\frac{2}{3} - \left(-\frac{11}{6}\right)\right| = \left|\frac{4}{6} + \frac{11}{6}\right| = \frac{15}{6} = \frac{5}{2} \text{ m}. \end{aligned}$$
>
>     The total distance travelled is $$\frac{26}{3} + \frac{9}{2} + \frac{5}{2} = \frac{26}{3} + 7 = \frac{26 + 21}{3} = \frac{47}{3} \approx 15.67 \text{ m}.$$
>
> 3)  Differentiating the velocity, $$a(t) = v'(t) = 2t - 7.$$ Setting $a(t) = 0$, $$2t - 7 = 0 \implies t = \frac{7}{2} \text{ s}.$$ At this instant, the velocity is $$v\!\left(\frac{7}{2}\right) = \left(\frac{7}{2} - 2\right)\!\left(\frac{7}{2} - 5\right) = \frac{3}{2} \cdot \left(-\frac{3}{2}\right) = -\frac{9}{4} \text{ m/s}.$$ At $t = \dfrac{7}{2}$ s, the acceleration is zero — the velocity is neither increasing nor decreasing — but the particle is still moving in the negative direction with speed $\dfrac{9}{4}$ m/s. This is the inflexion point of the velocity curve, occurring midway between the two turning points $t = 2$ and $t = 5$.

## Area Between Curves

### Core Insights

The definite integral was introduced as a tool for computing the area between a curve and the horizontal axis. We now extend this idea to a more general setting: finding the area of a region bounded between two curves. The central observation is that such an area can be expressed as the integral of the vertical distance between the two curves across the interval of interest.

#### Area between Two Curves: Integration with Respect to $x$

![A general format of two curves enclosing an area with respect to x-text{axis}](../../resources/images/areabtncurves0.webp)

*A general format of two curves enclosing an area with respect to the $ x$-axis*

Let $f(x)$ and $g(x)$ be continuous functions on an interval $[a, b]$ with $f(x) \geq g(x)$ throughout. The region $R$ bounded above by $f$, below by $g$, and on the sides by the vertical lines $x = a$ and $x = b$ has area

$$A = \int_a^b \bigl[f(x) - g(x)\bigr]\, dx.$$

The reasoning behind this formula mirrors the derivation of the basic area formula. We partition $[a, b]$ into $n$ subintervals, and on each subinterval construct a rectangle whose height is the vertical distance $f(x_i^*) - g(x_i^*)$ between the two curves and whose width is $\Delta x$. The total area is approximated by the Riemann sum $$A \approx \sum_{i=1}^{n} \bigl[f(x_i^*) - g(x_i^*)\bigr]\Delta x,$$ and the exact area is recovered in the limit as $n \to \infty$.

![The area of the region between f(x) and g(x) on a,b is computed by integrating the vertical distance f(x) - g(x) between](../../resources/images/areabtncurves1.webp)

*The area of the region between $f(x)$ and $g(x)$ on $[a,b]$ is computed by integrating the vertical distance $f(x) - g(x)$ between the curves.*

In many problems, the interval of integration is not given explicitly but must be determined by finding where the two curves intersect. Set $f(x) = g(x)$ and solve for $x$ to find the intersection points, which then serve as the limits of integration.

#### Curves That Cross: Compound Regions

The formula requires $f(x) \geq g(x)$ throughout $[a, b]$. When the graphs of $f$ and $g$ cross within the interval, neither function is consistently above the other, and the signed difference $f(x) - g(x)$ changes sign. Integrating the signed difference directly would cause portions of the area to cancel, yielding an incorrect result.

The correct approach is to integrate the absolute value of the difference: $$A = \int_a^b \bigl|f(x) - g(x)\bigr|\, dx.$$ In practice, this means identifying all points in $[a,b]$ where $f(x) = g(x)$, breaking the interval into subintervals on which one function is consistently above the other, and evaluating a separate integral on each piece. The total area is the sum of these individual integrals.

![When the curves cross at x = x_1, the region must be split at the intersection point. Each sub-region is integrated sepa](../../resources/images/fig-088.svg)

*When the curves cross at $x = x_1$, the region must be split at the intersection point. Integrate each sub-region separately, then add the results.*

#### Integration with Respect to $y$

![Area calculated with respect to y](../../resources/images/areabtncurves2.webp)

*Area calculated with respect to $y$*

Some regions are more naturally described in terms of $y$ than $x$. When two curves are expressed as $x = u(y)$ and $x = v(y)$ with $u(y) \geq v(y)$ on an interval $[c, d]$, the region is bounded on the right by $u(y)$ and on the left by $v(y)$. Partitioning the $y$-axis and constructing horizontal rectangles of width $u(y_i^*) - v(y_i^*)$ and height $\Delta y$ leads to the formula $$A = \int_c^d \bigl[u(y) - v(y)\bigr]\, dy.$$ This approach is particularly valuable when integrating with respect to $x$ would require splitting the region into multiple pieces because the curves cross. In contrast, a single integral with respect to $y$ covers the whole region. The choice of integration variable should always be guided by which approach leads to the simpler calculation.

> [!NOTE] Key Observation
> The most common source of error in area-between-curves problems is failing to check which function is on top before integrating. If $f(x) - g(x)$ is negative over part of the interval, that portion of the integral subtracts from the total rather than adding to it, and the result will be smaller than the true area or even negative. Always verify the relative positions of the curves, either by inspecting the graph or by testing a point in each subinterval, before setting up the integral. When in doubt, using $|f(x) - g(x)|$ is always safe.

### Worked Examples

> [!QUESTION]
> Find the area of the region bounded above by $f(x) = x + 4$ and below by $g(x) = 3 - \dfrac{x}{2}$ on the interval $[1, 4]$.

> [!SOLUTION]
> Since $f(x) = x + 4 \geq 3 - \dfrac{x}{2} = g(x)$ throughout $[1, 4]$, the area is given directly by the equation. Subtracting the lower curve from the upper,
>
> $$A = \int_1^4 \left[(x + 4) - \left(3 - \frac{x}{2}\right)\right] dx = \int_1^4 \left[\frac{3x}{2} + 1\right] dx.$$
>
> Evaluating,
>
> $$A = \left[\frac{3x^2}{4} + x\right]_1^4 = \left(12 + 4\right) - \left(\frac{3}{4} + 1\right) = 16 - \frac{7}{4} = \frac{57}{4} \text{ units}^2.$$
>
> ![The shaded region lies between f(x) = x + 4 above and g(x) = 3 - frac{x}{2} below on 1,,4.](../../resources/images/fig-089.svg)
>
> *The shaded region lies between $f(x) = x + 4$ above and $g(x) = 3 - \frac{x}{2}$ below on $[1,\,4]$.*

> [!QUESTION]
> Find the area of the region bounded above by $f(x) = 9 - \left(\dfrac{x}{2}\right)^2$ and below by $g(x) = 6 - x$.

> [!SOLUTION]
> No interval is specified, so the limits of integration must be determined by finding where the two curves intersect. Setting $f(x) = g(x)$,
>
> $$9 - \frac{x^2}{4} = 6 - x \implies 36 - x^2 = 24 - 4x \implies x^2 - 4x - 12 = 0 \implies (x-6)(x+2) = 0.$$
>
> The curves intersect at $x = -2$ and $x = 6$. Checking a point in the interior, say $x = 0$: $f(0) = 9$ and $g(0) = 6$, confirming $f(x) \geq g(x)$ throughout $[-2, 6]$. The area is therefore
>
> $$A = \int_{-2}^{6} \left[\left(9 - \frac{x^2}{4}\right) - (6 - x)\right] dx = \int_{-2}^{6} \left[3 - \frac{x^2}{4} + x\right] dx.$$
>
> Evaluating,
>
> $$A = \left[3x - \frac{x^3}{12} + \frac{x^2}{2}\right]_{-2}^{6} = \left(18 - 18 + 18\right) - \left(-6 + \frac{2}{3} + 2\right) = 18 + 4 - \frac{2}{3} = \frac{64}{3} \text{ units}^2.$$
>
> ![The intersection points x = -2 and x = 6 define the limits of integration. The parabola lies above the line throughout t](../../resources/images/fig-090.svg)
>
> *The intersection points $x = -2$ and $x = 6$ define the limits of integration. The parabola lies above the line throughout this interval.*

> [!QUESTION]
> Find the area of the region between $f(x) = \sin x$ and $g(x) = \cos x$ on $[0, \pi]$.

> [!SOLUTION]
> The two curves cross within $[0, \pi]$, so we cannot apply the area formula directly over the whole interval. Setting $f(x) = g(x)$ gives $\sin x = \cos x$, i.e. $\tan x = 1$, so $x = \dfrac{\pi}{4}$ is the crossing point within $[0, \pi]$.
>
> On $\left[0, \dfrac{\pi}{4}\right]$, $\cos x \geq \sin x$, so $|f(x) - g(x)| = \cos x - \sin x$. On $\left[\dfrac{\pi}{4}, \pi\right]$, $\sin x \geq \cos x$, so $|f(x) - g(x)| = \sin x - \cos x$. The total area is
>
> $$A = \int_0^{\pi/4} (\cos x - \sin x)\, dx + \int_{\pi/4}^{\pi} (\sin x - \cos x)\, dx.$$
>
> Evaluating the first integral,
>
> $$\int_0^{\pi/4} (\cos x - \sin x)\, dx = \bigl[\sin x + \cos x\bigr]_0^{\pi/4} = \left(\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2}\right) - (0 + 1) = \sqrt{2} - 1.$$
>
> Evaluating the second integral,
>
> $$\int_{\pi/4}^{\pi} (\sin x - \cos x)\, dx = \bigl[-\cos x - \sin x\bigr]_{\pi/4}^{\pi} = (1 - 0) - \left(-\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2}\right) = 1 + \sqrt{2}.$$
>
> Adding the two results,
>
> $$A = (\sqrt{2} - 1) + (1 + \sqrt{2}) = 2\sqrt{2} \text{ units}^2.$$
>
> ![The region is split at x = frac{pi}{4} where the curves cross. Each sub-region is integrated separately.](../../resources/images/fig-091.svg)
>
> *The region is split at $x = \frac{\pi}{4}$ where the curves cross. Each sub-region is integrated separately.*

> [!QUESTION]
> Find the area of the region enclosed by $f(x) = x^2$ and $g(x) = 2 - x$ by integrating
>
> 1)  with respect to $x$, and
>
> 2)  with respect to $y$.

> [!SOLUTION]
> We first find the intersection points by solving $x^2 = 2 - x$: $$x^2 + x - 2 = 0 \implies (x+2)(x-1) = 0 \implies x = -2 \quad \text{or} \quad x = 1.$$ The corresponding $y$-values are $f(-2) = 4$ and $f(1) = 1$.
>
> 1)  On $[-2, 1]$, testing $x = 0$ gives $g(0) = 2 > 0 = f(0)$, so $g(x) \geq f(x)$ throughout. Integrating with respect to $x$, $$A = \int_{-2}^{1} \bigl[(2-x) - x^2\bigr]\, dx = \int_{-2}^{1} \bigl[2 - x - x^2\bigr]\, dx.$$ Evaluating, $$A = \left[2x - \frac{x^2}{2} - \frac{x^3}{3}\right]_{-2}^{1} = \left(2 - \frac{1}{2} - \frac{1}{3}\right) - \left(-4 - 2 + \frac{8}{3}\right) = \frac{7}{6} + \frac{18}{3} - \frac{8}{3} = \frac{9}{2} \text{ units}^2.$$
>
> 2)  To integrate with respect to $y$, we express each curve as a function of $y$. The parabola $y = x^2$ gives $x = \pm\sqrt{y}$; the relevant branch bounding the region on the left is $x = -\sqrt{y}$, while the right boundary comes from $x = 2 - y$ (rewriting $g$). The region extends in $y$ from $0$ to $4$ — but we must be careful: the right boundary switches at $y = 1$, where the line $x = 2 - y$ meets the right branch of the parabola $x = \sqrt{y}$.
>
>     For $y \in [0, 1]$, the region is bounded on the right by $x = \sqrt{y}$ and on the left by $x = -\sqrt{y}$. For $y \in [1, 4]$, the region is bounded on the right by $x = 2 - y$ and on the left by $x = -\sqrt{y}$. Therefore, $$A = \int_0^1 \bigl[\sqrt{y} - (-\sqrt{y})\bigr]\, dy + \int_1^4 \bigl[(2-y) - (-\sqrt{y})\bigr]\, dy = \int_0^1 2\sqrt{y}\, dy + \int_1^4 \bigl[2 - y + \sqrt{y}\bigr]\, dy.$$ Evaluating, $$\int_0^1 2\sqrt{y}\, dy = \left[\frac{4}{3}y^{3/2}\right]_0^1 = \frac{4}{3},$$ $$\int_1^4 \bigl[2 - y + \sqrt{y}\bigr]\, dy = \left[2y - \frac{y^2}{2} + \frac{2}{3}y^{3/2}\right]_1^4 = \left(8 - 8 + \frac{16}{3}\right) - \left(2 - \frac{1}{2} + \frac{2}{3}\right) = \frac{16}{3} - \frac{13}{6} = \frac{19}{6}.$$ Adding, $$A = \frac{4}{3} + \frac{19}{6} = \frac{8}{6} + \frac{19}{6} = \frac{27}{6} = \frac{9}{2} \text{ units}^2,$$ which agrees with part (a), as expected.
>
> ![The enclosed region between f(x) = x^2 and g(x) = 2-x, bounded by their intersection points at (-2,,4) and (1,,1).](../../resources/images/fig-092.svg)
>
> *The enclosed region between $f(x) = x^2$ and $g(x) = 2-x$, bounded by their intersection points at $(-2,\,4)$ and $(1,\,1)$.*

