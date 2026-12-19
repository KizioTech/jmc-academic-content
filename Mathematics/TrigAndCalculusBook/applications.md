---
id: mathematics.calculus.applications
title: Applications
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: draft
language: en
description: Applications of differentiation and integration, with fully worked examples.
order: 5
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Introduction

Applications of calculus transform the abstract tools we have developed into practical solutions for real-world problems. While differentiation and integration are powerful in their own right, their true significance emerges when we apply them to questions involving optimisation, motion, rates of change, and geometric measurement. Calculus was not developed in isolation—it arose from the need to solve concrete problems in physics, engineering, and geometry that could not be addressed by algebra alone.

In this chapter, we explore how derivatives help us find tangent and normal lines, analyse related rates where multiple quantities change simultaneously, locate maximum and minimum values of functions, and understand motion through position, velocity, and acceleration. We will also use L’Hôpital’s rule to evaluate limits that initially appear indeterminate. On the integration side, we compute areas between curves, volumes of solids formed by rotation, and the arc lengths and surface areas of curved objects. Each application demonstrates how calculus provides precise answers to questions that would otherwise remain beyond our reach.

### Success Criteria

By the end of this chapter, you should be able to:

- find equations of tangent and normal lines to curves

- solve related rates problems involving multiple changing quantities

- locate critical points and determine maximum and minimum values

- sketch curves using information from derivatives

- apply L’Hôpital’s rule to evaluate indeterminate forms

- analyse motion by connecting position, velocity, and acceleration

- calculate areas between curves

- compute volumes of solids of revolution

- find arc lengths and surface areas of revolution

## Tangents, Normals, and Related Rates

### Core Insights

The derivative of a function at a point is the slope of the tangent line to the curve at that point. This geometric interpretation provides the foundation for explicitly determining the equations of tangent and normal lines. Furthermore, the concept extends naturally to related rates problems, where we examine how multiple quantities that are connected by an equation change simultaneously with respect to time.

#### Tangent Lines to Curves

Recall from earlier sections that if $y = f(x)$ is a differentiable function, then the derivative $f'(x_0)$ represents the gradient of the tangent line to the curve at the point $(x_0, f(x_0))$.

To find the equation of the tangent line at this point, we need two pieces of information: the line's gradient and a point it passes through. The gradient is given by the derivative $f'(x_0)$, and the point of tangency is $(x_0, f(x_0))$. Applying the point-slope form of a line yields

$$y - f(x_0) = f'(x_0)(x - x_0).$$

This equation is a direct descendant of the straight-line equation, $y=mx+c$, where, given the gradient $m$ and one point $(x_1,y_1)$, the line is $y-y_1=m(x-x_1)$. In this case, $x_1=x_0, y_1=f(x_0) \text{ and } m=f'(x_0)$. This equation may be rearranged into other forms as needed. The derivative thus provides direct access to the tangent line at any point where the function is differentiable. Consider the figure below.

![Tangent line to the curve y = f(x) at the point (x_0, f(x_0))](../../resources/images/fig-073.svg)

*Tangent line to the curve $y = f(x)$ at the point $(x_0, f(x_0))$*

For clarity, let’s find the equation of the tangent line to $f(x) = x^2$ at $x = 3$.

First, find the $y$-coordinate at $x = 3$. This completes the coordinates of the point of tangency. Thus, when $x=3$, $$f(3) = 3^2 = 9.$$

So the point of tangency is $(3, 9)$.

Next, we compute the derivative. This gives us the gradient. Before substituting any point, the derivative gives a general gradient. $$f'(x) = 2x.$$

At $x = 3$, the gradient of the tangent line is $$f'(3) = 2(3) = 6.$$

Using the point-slope form on the equation, $$y - 9 = 6(x - 3).$$

Simplifying: $$y = 6x - 18 + 9 = 6x - 9.$$

Thus, the tangent line is $y = 6x - 9$.

![The tangent line to f(x) = x^2 at (3, 9) has equation y = 6x - 9 with gradient m = 6](../../resources/images/fig-074.svg)

*The tangent line to $f(x) = x^2$ at $(3, 9)$ has equation $y = 6x - 9$ with gradient $m = 6$*

#### Normal Lines to Curves

A *normal line* to a curve at a given point is defined as the line perpendicular to the tangent line at that point since two lines are perpendicular if and only if the product of their gradients equals $-1$, the gradient of the normal line can be determined from the gradient of the tangent line.

If the tangent line at $(x_0, f(x_0))$ has gradient $m_{\text{tangent}} = f'(x_0)$, then the gradient of the normal line is

$$m_{\text{normal}} = -\frac{1}{f'(x_0)},$$

provided $f'(x_0) \neq 0$.

The equation of the normal line is then obtained using the point-slope form:

$$y - f(x_0) = -\frac{1}{f'(x_0)}(x - x_0).$$

For example, let’s find the equation of the normal line to $f(x) = x^2$ at $x = 3$.

From the previous example, we know the point is $(3, 9)$ and the gradient of the tangent line is $f'(3) = 6$.

The gradient of the normal line is $$m_{\text{normal}} = -\frac{1}{6}.$$

Using the point-slope form: $$y - 9 = -\frac{1}{6}(x - 3).$$

Simplifying: $$y = -\frac{1}{6}x + \frac{1}{2} + 9 = -\frac{1}{6}x + \frac{19}{2}.$$

Thus, the equation of the normal line is $y = -\frac{1}{6}x + \frac{19}{2}$.

Consider the figure below.

![The tangent line to f(x) = x^2 at (3, 9) has equation y = 6x - 9 and the normal line has the equation y = -frac{1}{6}x +](../../resources/images/fig-075.svg)

*The tangent line to $f(x) = x^2$ at $(3, 9)$ has equation $y = 6x - 9$ and the normal line has the equation $y = -\frac{1}{6}x + \frac{19}{2}$*

> [!NOTE]
>
> When $f'(x_0) = 0$, the tangent line is horizontal, and consequently the normal line is vertical with equation $x = x_0$. Conversely, at points where the tangent line is vertical (if such points exist), the normal line is horizontal.
>

#### Related Rates

We now turn to a different class of problem that arises frequently in applications across physics, engineering, and the natural sciences. Consider a situation in which two or more quantities vary with time and are connected by a functional relationship. Given information about the rate of change of one quantity, can we determine the rate of change of another related quantity?

This is the fundamental question addressed by *related rates* problems. The term "related" emphasises that the quantities are connected through an equation, while "rates" refers to derivatives with respect to time.

To illustrate the concept, consider a circular ripple expanding outward on the surface of water. Both the radius $r$ and the area $A$ of the circle change as time progresses. These quantities are related by the formula $A = \pi r^2$. If we know the rate at which the radius increases, we can determine the rate at which the area increases by differentiating the relationship with respect to time.

#### Method for Solving Related Rates Problems

Solving related rates problems follows a systematic procedure. Although the specific details vary from problem to problem, the underlying approach remains consistent.

1.  **Identify the variables.** Assign symbols to all quantities that change with time. These might include lengths, areas, volumes, angles, or other measurable quantities.

2.  **Identify the given and required rates. **** Determine which rates of change are provided in the problem and which rate is to be found. Rates with respect to time are typically denoted $\frac{dx}{dt}$, $\frac{dy}{dt}$, and so forth.

3.  **Establish a relationship between the variables.** Find an equation that connects the quantities identified in step 1. This equation arises from the geometry or physics of the problem and might involve the Pythagorean theorem, formulas for area or volume, trigonometric relationships, or other relevant principles.

4.  **Differentiate the equation with respect to time. **** Apply differentiation to both sides of the equation. This step requires careful use of the Chain Rule, since each variable is a function of time even though $t$ may not appear explicitly in the equation.

5.  **Substitute known values and solve.** Insert the numerical values provided in the problem statement, including both the quantities themselves and their rates of change, then solve algebraically for the unknown rate.

The central mathematical tool in related rates problems is the Chain Rule. When differentiating an equation involving variables that depend on time, each variable must be treated as an implicit function of $t$. For instance, if $V = \frac{4}{3}\pi r^3$ describes the volume of a sphere in terms of its radius, then differentiating with respect to time yields

$$\frac{dV}{dt} = 4\pi r^2 \frac{dr}{dt}.$$

The factor $\frac{dr}{dt}$ appears because we are differentiating with respect to $t$, not $r$.

#### An Illustrative Example

Consider the following problem. The radius $r$ of a circle is increasing at a constant rate of $3$ cm/s. At the instant when the radius equals $5$ cm, at what rate is the area $A$ increasing?

![A circular ripple expanding on water. As time progresses, both the radius $ r$ and area $ A$ increase. The relationship A = pi](../../resources/images/fig-076.svg)

*A circular ripple expanding on water. As time progresses, both the radius $r$ and area $A$ increase. The relationship $A = \pi r^2$ connects these quantities.*

The relationship between area and radius is $A = \pi r^2$. Differentiating both sides with respect to time $t$,

$$\frac{dA}{dt} = \frac{d}{dt}[\pi r^2] = \pi \cdot 2r \cdot \frac{dr}{dt} = 2\pi r \frac{dr}{dt}.$$

We are given that $\frac{dr}{dt} = 3$ cm/s and asked to find $\frac{dA}{dt}$ when $r = 5$ cm. Substituting these values,

$$\frac{dA}{dt} = 2\pi (5)(3) = 30\pi \text{ cm}^2/\text{s}.$$

Therefore, when the radius is $5$ cm, the area is increasing at $30\pi$ square centimetres per second.

This example demonstrates the fundamental technique: differentiate a relationship between quantities with respect to time, using the Chain Rule to connect their rates of change.

#### Common Relationships

Certain formulas appear frequently in related rates problems. Familiarity with these relationships facilitates the identification of appropriate equations:

- **Pythagorean Theorem:** $a^2 + b^2 = c^2$ (relating the sides of a right triangle)

- **Circle:** Area $A = \pi r^2$, Circumference $C = 2\pi r$

- **Sphere:** Volume $V = \frac{4}{3}\pi r^3$, Surface Area $S = 4\pi r^2$

- **Cylinder:** Volume $V = \pi r^2 h$, Lateral Surface Area $A = 2\pi rh$

- **Cone:** Volume $V = \frac{1}{3}\pi r^2 h$

- **Similar Triangles:** Corresponding sides are proportional

- **Trigonometric Relationships:** $\sin\theta$, $\cos\theta$, $\tan\theta$ relating sides and angles

When approaching a related rates problem, identify which geometric or physical principle connects the quantities involved. Once the appropriate equation has been determined, differentiation with respect to time reveals the relationship between rates of change.

> [!NOTE] Key Observation
> Related rates problems require distinguishing between the value of a quantity at a particular instant and the rate at which that quantity is changing. For example, $r = 5$ cm specifies the radius at a given moment, while $\frac{dr}{dt} = 3$ cm/s describes how rapidly the radius is increasing. Both pieces of information are typically needed to solve for an unknown rate. The Chain Rule is indispensable in these problems, as it allows us to differentiate composite functions where time dependencies may be implicit.

### Worked Examples

> [!QUESTION]
> Find the equations of the tangent and normal lines to the curve $y = x^3 - 3x^2 + 2$ at the point where $x = 1$.

> [!SOLUTION]
> First, we determine the $y$-coordinate at $x = 1$: $$y = (1)^3 - 3(1)^2 + 2 = 1 - 3 + 2 = 0.$$
>
> The point of tangency is $(1, 0)$.
>
> Next, we find the derivative: $$f'(x) = 3x^2 - 6x.$$
>
> Evaluating at $x = 1$, $$f'(1) = 3(1)^2 - 6(1) = 3 - 6 = -3.$$
>
> The gradient of the tangent line is $-3$.
>
> **Equation of the tangent line:**
>
> Using the point-slope form, $$y - 0 = -3(x - 1).$$
>
> Simplifying, $$y = -3x + 3.$$
>
> **Equation of the normal line:**
>
> The gradient of the normal line is $$m_{\text{normal}} = -\frac{1}{-3} = \frac{1}{3}.$$
>
> Using the point-slope form, $$y - 0 = \frac{1}{3}(x - 1).$$
>
> Simplifying, $$y = \frac{1}{3}x - \frac{1}{3}.$$
>
> Therefore, the tangent line has equation $y = -3x + 3$, and the normal line has equation $y = \frac{1}{3}x - \frac{1}{3}$.

> [!QUESTION]
> Find the equations of the tangent and normal lines to the following curves at the specified points:
>
> 1)  $y = \sin x$ at $x = \dfrac{\pi}{4}$
>
> 2)  $y = e^{2x}$ at $x = 0$
>
> 3)  $y = \ln(x + 1)$ at $x = 0$

> [!SOLUTION]
> 1)  At $x = \dfrac{\pi}{4}$, the $y$-coordinate is $$y = \sin\frac{\pi}{4} = \frac{\sqrt{2}}{2},$$ giving the point $\left(\dfrac{\pi}{4},\, \dfrac{\sqrt{2}}{2}\right)$.
>
>     Since $f'(x) = \cos x$, the slope of the tangent at this point is $$f'\!\left(\frac{\pi}{4}\right) = \cos\frac{\pi}{4} = \frac{\sqrt{2}}{2}.$$
>
>     The equation of the tangent line is therefore $$y - \frac{\sqrt{2}}{2} = \frac{\sqrt{2}}{2}\!\left(x - \frac{\pi}{4}\right),$$ which simplifies to $$y = \frac{\sqrt{2}}{2}x - \frac{\pi\sqrt{2}}{8} + \frac{\sqrt{2}}{2}.$$
>
>     The slope of the normal line is $-\dfrac{1}{\frac{\sqrt{2}}{2}} = -\sqrt{2}$, so its equation is $$y - \frac{\sqrt{2}}{2} = -\sqrt{2}\!\left(x - \frac{\pi}{4}\right) \implies y=-\sqrt{2}\!\left(x - \frac{\pi}{4}\right)+\frac{\sqrt{2}}{2}x.$$
>
> 2)  At $x = 0$, the $y$-coordinate is $y = e^{0} = 1$, giving the point $(0,\, 1)$.
>
>     Since $f'(x) = 2e^{2x}$, the slope of the tangent at this point is $f'(0) = 2$. The equation of the tangent line is therefore $$y - 1 = 2(x - 0) \implies y = 2x + 1.$$
>
>     The slope of the normal line is $-\dfrac{1}{2}$, so its equation is $$y - 1 = -\frac{1}{2}(x - 0) \implies y = -\frac{1}{2}x + 1.$$
>
> 3)  At $x = 0$, the $y$-coordinate is $y = \ln(1) = 0$, giving the point $(0,\, 0)$.
>
>     Since $f'(x) = \dfrac{1}{x+1}$, the slope of the tangent at this point is $f'(0) = 1$. The equation of the tangent line is therefore $$y - 0 = 1(x - 0) \implies y = x.$$
>
>     The slope of the normal line is $-1$, so its equation is $$y - 0 = -1(x - 0) \implies y = -x.$$

> [!QUESTION]
> A spherical balloon is being inflated. If the radius of the balloon is increasing at a rate of $2$ cm/s, how fast is the volume increasing when the radius is $10$ cm?

> [!SOLUTION]
> Let $r$ denote the radius and $V$ the volume of the sphere. The volume of a sphere is given by $$V = \frac{4}{3}\pi r^3.$$
>
> Differentiating both sides with respect to time $t$, $$\frac{dV}{dt} = \frac{4}{3}\pi \cdot 3r^2 \cdot \frac{dr}{dt} = 4\pi r^2 \frac{dr}{dt}.$$
>
> We are given $\frac{dr}{dt} = 2$ cm/s and $r = 10$ cm. Substituting, $$\frac{dV}{dt} = 4\pi (10)^2 (2) = 4\pi (100)(2) = 800\pi \text{ cm}^3/\text{s}.$$
>
> Therefore, the volume is increasing at a rate of $800\pi$ cubic centimetres per second when the radius is $10$ cm.

> [!QUESTION]
> A ladder $10$ meters long leans against a vertical wall. If the bottom of the ladder slides away from the wall at $1$ m/s, how fast is the top of the ladder sliding down the wall when the bottom is $6$ meters from the wall?

> [!SOLUTION]
> Let $x$ denote the distance from the wall to the bottom of the ladder, and let $y$ denote the height of the top of the ladder above the ground.
>
> ![Ladder against wall: x^2 + y^2 = 100.](../../resources/images/fig-077.svg)
>
> *Ladder against wall: $x^2 + y^2 = 100$.*
>
> By the Pythagorean theorem, $$x^2 + y^2 = 10^2 = 100.$$
>
> Differentiating both sides with respect to time $t$, $$2x\frac{dx}{dt} + 2y\frac{dy}{dt} = 0.$$
>
> Simplifying, $$x\frac{dx}{dt} + y\frac{dy}{dt} = 0.$$
>
> When $x = 6$, we can find $y$ using the Pythagorean theorem: $$y^2 = 100 - 36 = 64 \quad \Rightarrow \quad y = 8 \text{ m}.$$
>
> We are given $\frac{dx}{dt} = 1$ m/s. Substituting into our equation, $$(6)(1) + (8)\frac{dy}{dt} = 0.$$
>
> Solving for $\frac{dy}{dt}$, $$8\frac{dy}{dt} = -6 \quad \Rightarrow \quad \frac{dy}{dt} = -\frac{6}{8} = -\frac{3}{4} \text{ m/s}.$$
>
> The negative sign indicates that the height is decreasing. Therefore, the top of the ladder is sliding down the wall at a rate of $\frac{3}{4}$ meters per second.

> [!QUESTION]
> Water is being poured into a conical tank at a rate of $10$ cubic meters per minute. The tank has a height of $12$ meters and a radius of $4$ meters at the top. How fast is the water level rising when the water is $3$ meters deep?

> [!SOLUTION]
> Let $V$ denote the volume of water in the tank, $h$ the depth of the water, and $r$ the radius of the water surface.
>
> ![Conical tank with water. Similar triangles give frac{r}{h} = frac{4}{12} = frac{1}{3}.](../../resources/images/fig-078.svg)
>
> *Conical tank with water. Similar triangles give $\frac{r}{h} = \frac{4}{12} = \frac{1}{3}$.*
>
> The volume of a cone is $$V = \frac{1}{3}\pi r^2 h.$$
>
> Since the tank has fixed dimensions, the radius and height of the water are related by similar triangles. The ratio of radius to height for the full tank is $$\frac{r}{h} = \frac{4}{12} = \frac{1}{3}.$$
>
> Therefore, $r = \frac{h}{3}$. Substituting into the volume formula, $$V = \frac{1}{3}\pi \left(\frac{h}{3}\right)^2 h = \frac{1}{3}\pi \cdot \frac{h^2}{9} \cdot h = \frac{\pi h^3}{27}.$$
>
> Differentiating with respect to time, $$\frac{dV}{dt} = \frac{\pi}{27} \cdot 3h^2 \cdot \frac{dh}{dt} = \frac{\pi h^2}{9}\frac{dh}{dt}.$$
>
> We are given $\frac{dV}{dt} = 10$ m$^3$/min and $h = 3$ m. Substituting, $$10 = \frac{\pi (3)^2}{9}\frac{dh}{dt} = \frac{9\pi}{9}\frac{dh}{dt} = \pi\frac{dh}{dt}.$$
>
Solving for $\frac{dh}{dt}$, we get: $$\frac{dh}{dt} = \frac{10}{\pi} \text{ m/min}.$$
>
> Therefore, the water level is rising at a rate of $\frac{10}{\pi}$ meters per minute when the depth is $3$ meters.

> [!QUESTION]
> A car is travelling north at $60$ km/h and a truck is travelling east at $80$ km/h. Both vehicles are approaching an intersection. At that instant, the car is $0.5$ km south of the intersection, and the truck is $1.2$ km west of the intersection. How fast is the distance between the vehicles changing at that instant?

> [!SOLUTION]
> Let $x$ denote the truck’s distance from the intersection (measured west), $y$ the car’s distance from the intersection (measured south), and $z$ the distance between the two vehicles.
>
> ![Geometric relationship between x, y, and z.](../../resources/images/fig-079.svg)
>
> *Geometric relationship between $x$, $y$, and $z$.*
>
> By the Pythagorean theorem, $$z^2 = x^2 + y^2.$$
>
> Differentiating with respect to time, $$2z\frac{dz}{dt} = 2x\frac{dx}{dt} + 2y\frac{dy}{dt}.$$
>
> Simplifying, $$z\frac{dz}{dt} = x\frac{dx}{dt} + y\frac{dy}{dt}.$$
>
> At the given instant, $x = 1.2$ km and $y = 0.5$ km. We can find $z$: $$z = \sqrt{(1.2)^2 + (0.5)^2} = \sqrt{1.44 + 0.25} = \sqrt{1.69} = 1.3 \text{ km}.$$
>
> The truck is approaching the intersection from the west, so $\frac{dx}{dt} = -80$ km/h (negative because $x$ is decreasing). The car is approaching from the south, so $\frac{dy}{dt} = -60$ km/h.
>
> Substituting into our equation, $$(1.3)\frac{dz}{dt} = (1.2)(-80) + (0.5)(-60).$$
>
> $$1.3\frac{dz}{dt} = -96 - 30 = -126.$$
>
> $$\frac{dz}{dt} = \frac{-126}{1.3} \approx -96.92 \text{ km/h}.$$
>
> The negative sign indicates the distance is decreasing. Therefore, the distance between the vehicles is decreasing at approximately $96.92$ km/h at that instant.

> [!QUESTION]
> A light is at the top of a $16$-ft pole. A $ 5$-ft-tall boy walks away from the pole at a rate of $4$ ft/sec.
>
> 1)  At what rate is the tip of his shadow moving when he is $18$ ft from the pole?
>
> 2)  At what rate is the length of his shadow increasing?

> [!SOLUTION]
> Let $x$ denote the boy’s distance from the base of the pole, and let $s$ denote the length of his shadow. The tip of the shadow is at distance $x + s$ from the pole.
>
> ![The light, the boy, and his shadow form two similar triangles.](../../resources/images/shadow.webp)
>
> *The light, the boy, and his shadow form two similar triangles.*
>
> By similar triangles, the large triangle (from the light source to the tip of the shadow) and the small triangle (from the boy’s head to the tip of the shadow) are similar: $$\frac{16}{x + s} = \frac{5}{s}.$$
>
> Cross-multiplying, $$16s = 5(x + s) = 5x + 5s \quad \Rightarrow \quad 11s = 5x \quad \Rightarrow \quad s = \frac{5}{11}x.$$
>
> **(b) Rate of change of shadow length:**
>
> Differentiating $s = \dfrac{5}{11}x$ with respect to $t$, $$\frac{ds}{dt} = \frac{5}{11}\frac{dx}{dt} = \frac{5}{11}(4) = \frac{20}{11} \text{ ft/sec}.$$
>
> The shadow length is increasing at $\dfrac{20}{11}$ ft/sec, regardless of where the boy is standing.
>
> **(a) Rate of movement of the shadow tip:**
>
> The position of the shadow tip is $x + s$. Differentiating, $$\frac{d}{dt}(x + s) = \frac{dx}{dt} + \frac{ds}{dt} = 4 + \frac{20}{11} = \frac{44}{11} + \frac{20}{11} = \frac{64}{11} \text{ ft/sec}.$$
>
> Therefore, the tip of the shadow is moving at $\dfrac{64}{11} \approx 5.82$ ft/sec, and the shadow length is increasing at $\dfrac{20}{11} \approx 1.82$ ft/sec.

> [!QUESTION]
> A man on a dock is pulling in a boat by means of a rope attached to the bow of the boat $1$ ft above water level, passing through a pulley located on the dock $8$ ft above water level. He pulls the rope in at a rate of $2$ ft/sec. How fast is the boat approaching the dock when the bow is $25$ ft from a point directly below the pulley?

> [!SOLUTION]
> The pulley is $8$ ft above water level, and the rope is attached to the bow $1$ ft above water level, so the vertical distance between them is $8 - 1 = 7$ ft. Let $x$ be the horizontal distance from the bow to the point directly below the pulley, and let $L$ be the length of rope between the bow and the pulley.
>
> ![The rope, bow, and pulley form a right triangle with fixed vertical leg 7 ft.](../../resources/images/pulling.webp)
>
> *The rope, bow, and pulley form a right triangle with fixed vertical leg $7$ ft.*
>
> By the Pythagorean theorem, $$L^2 = x^2 + 7^2 = x^2 + 49.$$
>
> Differentiating with respect to time, $$2L\frac{dL}{dt} = 2x\frac{dx}{dt}.$$
>
> We are given $\frac{dL}{dt} = -2$ ft/sec (rope shortening). When $x = 25$ ft, $$L = \sqrt{25^2 + 49} = \sqrt{674} \text{ ft}.$$
>
> Substituting, $$2\sqrt{674}(-2) = 2(25)\frac{dx}{dt} \quad \Rightarrow \quad \frac{dx}{dt} = \frac{-2\sqrt{674}}{25} \approx -2.08 \text{ ft/sec}.$$
>
> The negative sign confirms the boat is approaching the dock. Therefore, the boat is approaching the dock at approximately $\dfrac{2\sqrt{674}}{25} \approx 2.08$ ft/sec.

> [!QUESTION]
> A boy flying a kite holds the string $5$ ft above ground level and pays out string at a rate of $2$ ft/sec as the kite moves horizontally at an altitude of $105$ ft. Assuming there is no sag in the string, find the rate at which the kite is moving horizontally when $125$ ft of string has been paid out.

> [!SOLUTION]
> The kite is at an altitude of $ 105$ ft, and the string is held at $5$ ft, so the fixed vertical difference is $105 - 5 = 100$ ft. Let $x$ denote the horizontal distance between the boy and the kite, and let $L$ be the length of string paid out.
>
> ![The string, horizontal distance, and vertical height form a right triangle.](../../resources/images/kite.webp)
>
> *The string, horizontal distance, and vertical height form a right triangle.*
>
> By the Pythagorean theorem, $$x^2 + 100^2 = L^2.$$
>
> Differentiating with respect to time, $$2x\frac{dx}{dt} = 2L\frac{dL}{dt}.$$
>
> When $L = 125$ ft, $$x^2 = 125^2 - 100^2 = 15625 - 10000 = 5625 \quad \Rightarrow \quad x = 75 \text{ ft}.$$
>
> Substituting with $\frac{dL}{dt} = 2$ ft/sec, $$2(75)\frac{dx}{dt} = 2(125)(2) \quad \Rightarrow \quad \frac{dx}{dt} = \frac{500}{150} = \frac{10}{3} \text{ ft/sec}.$$
>
> Therefore, the kite is moving horizontally at $\dfrac{10}{3} \approx 3.33$ ft/sec.

> [!QUESTION]
> A weather balloon is rising vertically at a rate of $2$ ft/sec. An observer is situated $100$ ft from a point on the ground directly below the balloon. At what rate is the distance between the balloon and the observer changing when the balloon's altitude is $500$ ft?

> [!SOLUTION]
> Let $h$ denote the altitude of the balloon and $z$ the distance between the balloon and the observer. The observer’s horizontal distance from the point below the balloon is fixed at $100$ ft.
>
> ![The balloon, ground point, and observer form a right triangle.](../../resources/images/fig-080.svg)
>
> *The balloon, ground point, and observer form a right triangle.*
>
> By the Pythagorean theorem, $$z^2 = h^2 + 100^2.$$
>
> Differentiating with respect to time, $$2z\frac{dz}{dt} = 2h\frac{dh}{dt}.$$
>
> When $h = 500$ ft, $$z = \sqrt{500^2 + 100^2} = \sqrt{260000} = 100\sqrt{26} \text{ ft}.$$
>
> Substituting with $\frac{dh}{dt} = 2$ ft/sec, $$2(100\sqrt{26})\frac{dz}{dt} = 2(500)(2) \quad \Rightarrow \quad \frac{dz}{dt} = \frac{2000}{200\sqrt{26}} = \frac{10}{\sqrt{26}} = \frac{5\sqrt{26}}{13} \approx 1.96 \text{ ft/sec}.$$
>
> Therefore, the distance between the balloon and the observer is increasing at $\dfrac{5\sqrt{26}}{13} \approx 1.96$ ft/sec.

> [!QUESTION]
> The ends of a water trough $8$ ft long are equilateral triangles whose sides are $2$ ft long. If water is being pumped into the trough at a rate of $5$ ft$^3$/min, find the rate at which the water level is rising when the depth is $8$ inches.

> [!SOLUTION]
> Let $h$ denote the depth of the water and $w$ the width of the water surface. The full equilateral triangle end has side $2$ ft and height $\sqrt{3}$ ft.
>
> ![Cross-section of trough. By similar triangles, frac{w}{h} = frac{2}{sqrt{3}}.](../../resources/images/fig-081.svg)
>
> *Cross-section of trough. By similar triangles, $\frac{w}{h} = \frac{2}{\sqrt{3}}$.*
>
> By similar triangles, the water surface width relates to depth by $$\frac{w}{h} = \frac{2}{\sqrt{3}} \quad \Rightarrow \quad w = \frac{2h}{\sqrt{3}}.$$
>
> The triangular cross-sectional area of the water is $$A_{\text{cross}} = \frac{1}{2} \cdot w \cdot h = \frac{1}{2} \cdot \frac{2h}{\sqrt{3}} \cdot h = \frac{h^2}{\sqrt{3}}.$$
>
> The total volume is $$V = 8 \cdot \frac{h^2}{\sqrt{3}} = \frac{8h^2}{\sqrt{3}}.$$
>
> Differentiating with respect to time, $$\frac{dV}{dt} = \frac{16h}{\sqrt{3}}\frac{dh}{dt}.$$
>
> Converting $8$ inches to feet gives $h = \dfrac{2}{3}$ ft. Substituting with $\frac{dV}{dt} = 5$ ft$^3$/min, $$5 = \frac{16 \cdot \frac{2}{3}}{\sqrt{3}}\frac{dh}{dt} = \frac{32}{3\sqrt{3}}\frac{dh}{dt}.$$
>
> Solving, $$\frac{dh}{dt} = \frac{15\sqrt{3}}{32} \approx 0.812 \text{ ft/min}.$$
>
> Therefore, the water level is rising at $\dfrac{15\sqrt{3}}{32} \approx 0.812$ ft/min when the depth is $8$ inches.

> [!QUESTION]
> A softball diamond has the shape of a square with sides $60$ ft long. A player is running from second base to third base at $24$ ft/sec. At what rate is her distance from home plate changing when she is $20$ ft from third base?

> [!SOLUTION]
> Place home plate at the origin. Place third base at $(0, 60)$,, and let the player travel along $y = 60$. Let $x$ denote her horizontal distance from third base and $z$ her distance from home plate.
>
> ![The player runs along the top edge. Her distance from home is z = sqrt{x^2 + 60^2}.](../../resources/images/fig-082.svg)
>
> *The player runs along the top edge. Her distance from home is $z = \sqrt{x^2 + 60^2}$.*
>
> Since her height above home remains a constant $60$ ft throughout, $$z^2 = x^2 + 60^2.$$
>
> Differentiating with respect to time, $$2z\frac{dz}{dt} = 2x\frac{dx}{dt}.$$
>
> The player is running toward third base, so $\frac{dx}{dt} = -24$ ft/sec. When $x = 20$ ft, $$z = \sqrt{20^2 + 60^2} = \sqrt{4000} = 20\sqrt{10} \text{ ft}.$$
>
> Substituting, $$2(20\sqrt{10})\frac{dz}{dt} = 2(20)(-24) \quad \Rightarrow \quad \frac{dz}{dt} = \frac{-480}{20\sqrt{10}} = -\frac{24}{\sqrt{10}} = -\frac{12\sqrt{10}}{5} \approx -7.59 \text{ ft/sec}.$$
>
> The negative sign indicates she is getting closer to home plate. Therefore, her distance from home is decreasing at $\dfrac{12\sqrt{10}}{5} \approx 7.59$ ft/sec.

## Critical Points, Extrema, and Graph Sketching

### Core Insights

The derivative of a function encodes far more information than the gradient at a single point. By examining how the derivative behaves across an entire domain, we can determine where a function increases or decreases, locate its highest and lowest values, and understand the overall shape of its graph. This section develops the theoretical tools that make such analysis systematic.

#### Increasing and Decreasing Functions

A function $f$ is said to be *increasing* on an interval if, for any two points $a < b$ in that interval, $f(a) < f(b)$. Conversely, $f$ is *decreasing* on an interval if $a < b$ implies $f(a) > f(b)$. The derivative provides a direct test for these properties: if $f'(x) > 0$ throughout an open interval, the function is increasing there; if $f'(x) < 0$, the function is decreasing. This follows from the Mean Value Theorem, which guarantees that the derivative's sign controls the function's direction of change.

The figure illustrates this concretely. The red curve $y = e^x$ satisfies $f'(x) = e^x > 0$ everywhere and rises consistently from left to right. The blue curve $y = e^{-x}$ satisfies $f'(x) = -e^{-x} < 0$ everywhere and falls consistently. Neither curve changes direction because their derivatives never change sign.

![The curve y = e^x is increasing everywhere since f'(x) > 0, while y = e^{-x} is decreasing everywhere since f'(x) < 0.](../../resources/images/fig-083.svg)

*The curve $y = e^x$ is increasing everywhere since $f'(x) > 0$, while $y = e^{-x}$ is decreasing everywhere since $f'(x) < 0$.*

#### Critical Points

A *critical point* of a function $f$ is a point $x = c$ in the domain of $f$ at which either $$f'(c) = 0 \qquad \text{or} \qquad f'(c) \text{ does not exist.}$$

The value $f(c)$ at such a point is called a *critical value*. Geometrically, critical points occur where the tangent line to the curve is horizontal, or where the curve has a corner or cusp, and no well-defined tangent exists. These are precisely the locations where the function can potentially change direction, and they therefore serve as the primary candidates for local extrema.

However, not every critical point corresponds to an extremum. A function may have a horizontal tangent at a point where it continues increasing or decreasing on both sides, as occurs at $x = 0$ for $f(x) = x^3$. Identifying critical points is only the first step; further analysis is required to determine their nature.

#### Local and Global Extrema

A function $f$ has a *local maximum* at $x = c$ if $f(c) \geq f(x)$ for all $x$ sufficiently close to $c$, and a *local minimum* at $x = c$ if $f(c) \leq f(x)$ for all $x$ sufficiently close to $c$. Together, local maxima and local minima are referred to as *local* (or *relative*) *extrema*. These are the peaks and troughs of the curve near a point; they are not necessarily the largest or smallest values the function takes overall.

A *global* (or *absolute*) *maximum* is the largest value that $ f$ attains over its entire domain, and a *global minimum* is the smallest. On a closed interval $[a, b]$, the Extreme Value Theorem guarantees that a continuous function attains both its global maximum and global minimum. These occur either at critical points in the interior of the interval or at the endpoints $x = a$ and $x = b$. So the search for global extrema on a closed interval reduces to evaluating $f$ at a finite list of candidates.

The figure illustrates the distinction between local and global extrema on a typical curve.

![A curve illustrating local extrema. The local maximum and minimum occur at interior critical points where $ f ' (x) = 0$ and ](../../resources/images/fig-084.svg)

*A curve illustrating local extrema. The local maximum and minimum occur at interior critical points where $f'(x) = 0$ and the derivative changes sign.*

#### The First Derivative Test

Once the critical points of a function have been identified, the *first derivative test* determines whether each critical point corresponds to a local maximum, a local minimum, or neither. The key is to examine the sign of $f'(x)$ on either side of the critical point.

Let $x = c$ be a critical point of $f$. Then:

- if $f'(x)$ changes from positive to negative at $c$, then $f$ has a *local maximum* at $c$ — the function was rising and then began to fall;

- if $f'(x)$ changes from negative to positive at $c$, then $f$ has a *local minimum* at $c$ — the function was falling and then began to rise;

- if $f'(x)$ does not change sign at $c$, then $f$ has neither a local maximum nor a local minimum at $c$.

The first derivative test is reliable in all cases and is particularly useful when the second derivative is difficult to compute or undefined at the critical point.

#### Concavity and the Second Derivative

The second derivative $f''(x)$ describes how the gradient itself is changing. A function is *concave up* on an interval if $f''(x) > 0$ throughout that interval; the curve bends upward, like the inside of a bowl, and any tangent line drawn to the curve lies below it. A function is *concave down* on an interval if $f''(x) < 0$; the curve bends downward, and any tangent line lies above it.

A point at which the concavity changes — from up to down or from down to up — is called a *point of inflexion*. At such a point, $f''(c) = 0$ or $f''(c)$ does not exist, but the mere vanishing of the second derivative is not sufficient to guarantee an inflexion point: the concavity must actually change on either side.

![Concave up and concave down portions of a curve meeting at a point of inflection, where the concavity changes sign.](../../resources/images/fig-085.svg)

*Concave up and concave down portions of a curve meeting at a point of inflexion, where the concavity changes sign.*

#### The Second Derivative Test

The second derivative also provides a direct test for classifying critical points, often more efficient than the first derivative test when $f''(c)$ is easy to evaluate. If $f'(c) = 0$, then:

- if $f''(c) > 0$, the function is concave up at $c$, and $f$ has a *local minimum* there;

- if $f''(c) < 0$, the function is concave down at $c$, and $f$ has a *local maximum* there;

- if $f''(c) = 0$, the test is *inconclusive* and the first derivative test must be applied instead.

The geometric reasoning is transparent: a horizontal tangent at a point where the curve bends upward must be a valley; one where the curve bends downward must be a peak.

#### Asymptotes

Before sketching a curve, it is useful to identify any *asymptotes* — lines that the graph approaches arbitrarily closely but never reaches. A *vertical asymptote* at $x = a$ occurs when $f(x) \to \pm\infty$ as $x \to a$, which typically arises where the denominator of a rational function vanishes. A *horizontal asymptote* $y = L$ occurs when $f(x) \to L$ as $x \to +\infty$ or $x \to -\infty$, describing the long-run behaviour of the function. Some functions also possess *oblique asymptotes*, where the graph approaches a non-horizontal line as $x \to \pm\infty$; these arise in rational functions where the degree of the numerator exceeds that of the denominator by exactly one.

#### Curve Sketching

The techniques developed above combine into a systematic procedure for sketching the graph of a function. A thorough analysis proceeds through the following stages.

1.  **Domain.** Identify all values of $x$ for which $f$ is defined, noting any points of discontinuity or restriction.

2.  **Intercepts.** Find the $y$-intercept by evaluating $f(0)$, and locate any $x$-intercepts by solving $f(x) = 0$.

3.  **Symmetry.** Determine whether $f$ is even ($f(-x) = f(x)$), odd ($f(-x) = -f(x)$), or periodic. These properties can significantly reduce the work required by restricting attention to part of the domain.

4.  **Asymptotes.** Identify any vertical, horizontal, or oblique asymptotes.

5.  **Critical points and monotonicity. **** Compute $f'(x)$, find all critical points, and determine the intervals on which $f$ is increasing or decreasing by constructing a sign chart for $f'$.

6.  **Local extrema.** Classify each critical point using either the first or second derivative test.

7.  **Concavity and inflexion points. ** **** Compute $f''(x)$, determine the intervals of concavity, and locate any points of inflexion by constructing a sign chart for $f''$.

8.  **Sketch.** Plot the intercepts, critical points, and inflexion points, then join them with a curve that respects the monotonicity and concavity determined in the previous steps.

> [!NOTE] Key Observation
> It is important to distinguish between a critical point and an extremum. Every local extremum in the interior of the domain occurs at a critical point. Still, a critical point need not be an extremum; it may be a point of inflexion where the derivative is zero, but the function continues in the same direction on both sides. Careful sign analysis of $f'(x)$ around each critical point is therefore essential. It should not be skipped in favour of the second derivative test alone, which is inconclusive when $f''(c) = 0$.

### Worked Examples

> [!QUESTION]
> Let $f(x) = x^3 - 3x + 7$.
>
> 1)  Find the critical points of $f$.
>
> 2)  Determine the nature of each critical point.
>
> 3)  Use the information above to sketch the graph of $f(x)$.

> [!SOLUTION]
> 1)  Critical points occur where $f'(x) = 0$ or where $f'(x)$ does not exist. We begin by differentiating: $$f'(x) = 3x^2 - 3.$$ Setting this equal to zero, $$3x^2 - 3 = 0 \implies x^2 = 1 \implies x = \pm 1.$$ Since $f'(x)$ exists for all $x$, these are the only critical points. The corresponding $y$-values are $$f(1) = (1)^3 - 3(1) + 7 = 5, \qquad f(-1) = (-1)^3 - 3(-1) + 7 = 9.$$ The critical points are therefore $(1,\, 5)$ and $(-1,\, 9)$.
>
> 2)  To determine the nature of each critical point, we apply the second derivative test. Differentiating $f'(x)$, $$f''(x) = 6x.$$ Evaluating at each critical point: $$f''(1) = 6(1) = 6 > 0.$$ Since the second derivative is positive at $x = 1$, the function is concave up there, and $(1,\, 5)$ is a *local minimum*. $$f''(-1) = 6(-1) = -6 < 0.$$ Since the second derivative is negative at $x = -1$, the function is concave down there, and $(-1,\, 9)$ is a *local maximum*.
>
>     To confirm, we can also verify the sign of $f'(x)$ on either side of each critical point. Choosing test values in the intervals $(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$:
>
>     |    Interval     | Test value |     $f'(x)$     | Sign | Behaviour  |
>     |:---------------:|:----------:|:---------------:|:----:|:----------:|
>     | $(-\infty, -1)$ |  $x = -2$  | $3(4) - 3 = 9$  | $+$  | Increasing |
>     |   $(-1,\; 1)$   |  $x = 0$   | $3(0) - 3 = -3$ | $-$  | Decreasing |
>     | $(1,\; \infty)$ |  $x = 2$   | $3(4) - 3 = 9$  | $+$  | Increasing |
>
>     The derivative changes from positive to negative at $x = -1$, confirming a local maximum, and from negative to positive at $x = 1$, confirming a local minimum. This is consistent with the second derivative test.
>
> 3)  We now have enough information to sketch the graph. The function has a $y$-intercept at $f(0) = 7$, a local maximum at $(-1,\, 9)$, and a local minimum at $(1,\, 5)$. Since $f(x) = x^3 - 3x + 7$ is a cubic with a positive leading coefficient, it falls to $-\infty$ as $x \to -\infty$ and rises to $+\infty$ as $x \to +\infty$.
>
>     ![Graph of f(x) = x^3 - 3x + 7, showing the local maximum at (-1,, 9) and local minimum at (1,, 5).](../../resources/images/fig-086.svg)
>
>     *Graph of $f(x) = x^3 - 3x + 7$, showing the local maximum at $(-1,\, 9)$ and local minimum at $(1,\, 5)$.*

> [!QUESTION]
> Suppose $(-1,\, 3)$ is a critical point for the curve $f(x) = mx^3 + 3x^2 - 6x - 2$.
>
> 1)  Find the value of $m$.
>
> 2)  Determine whether the critical point $(-1,\, 3)$ is a local minimum, local maximum, or neither.

> [!SOLUTION]
> 1)  Since $(-1,\, 3)$ is a critical point, two conditions must hold simultaneously: the point lies on the curve, and the derivative equals zero there.
>
>     We first use the condition that the point lies on the curve. Substituting $x = -1$ and $f(-1) = 3$, $$m(-1)^3 + 3(-1)^2 - 6(-1) - 2 = 3.$$ Simplifying, $$-m + 3 + 6 - 2 = 3 \implies -m + 7 = 3 \implies m = 4.$$
>
>     We verify this is consistent with the derivative condition. With $m = 4$, $$f'(x) = 12x^2 + 6x - 6.$$ Evaluating at $x = -1$, $$f'(-1) = 12(1) + 6(-1) - 6 = 12 - 6 - 6 = 0.$$ This confirms that $x = -1$ is indeed a critical point, and therefore $m = 4$.
>
> 2)  With $m = 4$ established, we apply the second derivative test to classify the critical point. Differentiating $f'(x) = 12x^2 + 6x - 6$, $$f''(x) = 24x + 6.$$ Evaluating at $x = -1$, $$f''(-1) = 24(-1) + 6 = -24 + 6 = -18 < 0.$$ Since the second derivative is negative at $x = -1$, the function is concave down at this point, and $(-1,\, 3)$ is a *local maximum*.

> [!QUESTION]
> Use derivatives to sketch the graph of $f(x) = x^3 - 3x^2$.

> [!SOLUTION]
> We work through the curve-sketching procedure systematically.
>
> **Domain and intercepts.** The function is a polynomial, so its domain is all real numbers. The $y$-intercept is $f(0) = 0$. For the $x$-intercepts, we solve $$x^3 - 3x^2 = 0 \implies x^2(x - 3) = 0 \implies x = 0 \quad \text{or} \quad x = 3.$$ The curve crosses the $x$-axis at $(0,\, 0)$ and $(3,\, 0)$.
>
> **Critical points.** Differentiating, $$f'(x) = 3x^2 - 6x = 3x(x - 2).$$ Setting $f'(x) = 0$ gives $x = 0$ and $x = 2$. The corresponding $y$-values are $$f(0) = 0, \qquad f(2) = 8 - 12 = -4.$$ The critical points are $(0,\, 0)$ and $(2,\, -4)$.
>
> **Monotonicity.** The sign of $f'(x) = 3x(x-2)$ is determined by the signs of the two factors.
>
> |     Interval     | Sign of $3x$ | Sign of $(x-2)$ | Sign of $f'$ | Behaviour  |
> |:----------------:|:------------:|:---------------:|:------------:|:----------:|
> | $(-\infty,\, 0)$ |     $-$      |       $-$       |     $+$      | Increasing |
> |    $(0,\, 2)$    |     $+$      |       $-$       |     $-$      | Decreasing |
> | $(2,\, \infty)$  |     $+$      |       $+$       |     $+$      | Increasing |
>
> The derivative changes from positive to negative at $x = 0$, so $(0,\, 0)$ is a *local maximum*. It changes from negative to positive at $x = 2$, so $(2,\, -4)$ is a *local minimum*.
>
> **Concavity and inflection points.** Differentiating $f'(x)$, $$f''(x) = 6x - 6 = 6(x - 1).$$ Setting $f''(x) = 0$ gives $x = 1$, where $f(1) = 1 - 3 = -2$. Since $f''(x) < 0$ for $x < 1$ and $f''(x) > 0$ for $x > 1$, the concavity changes at this point, and $(1,\, -2)$ is a *point of inflection*.
>
> **Behaviour at infinity.** Since the leading term is $x^3$, we have $f(x) \to -\infty$ as $x \to -\infty$ and $f(x) \to +\infty$ as $x \to +\infty$.
>
> We now have all the features needed to produce an accurate sketch.
>
> ![Graph of f(x) = x^3 - 3x^2, showing the local maximum at (0,,0), local minimum at (2,,-4), point of inflection at (1,,-2](../../resources/images/fig-087.svg)
>
> *Graph of $f(x) = x^3 - 3x^2$, showing the local maximum at $(0,\,0)$, local minimum at $(2,\,-4)$, point of inflection at $(1,\,-2)$, and $x$-intercepts at $x = 0$ and $x = 3$.*

> [!QUESTION]
> Determine the critical points of each of the following functions.
>
> 1)  $f(x) = 8x^3 + 81x^2 - 42x - 8$
>
> 2)  $h(z) = 4z^3 - 3z^2 + 9z + 12$
>
> 3)  $\displaystyle f(z) = \frac{z + 4}{2z^2 + z + 8}$
>
> 4)  $f(x) = 5xe^{9-2x}$

> [!SOLUTION]
> 1)  Critical points occur where $f'(x) = 0$ or where $f'(x)$ does not exist. Differentiating, $$f'(x) = 24x^2 + 162x - 42 = 6(4x^2 + 27x - 7).$$ Since $f'(x)$ is a polynomial, it exists everywhere, so we set it equal to zero and solve. Factoring the quadratic $4x^2 + 27x - 7 = 0$ using the quadratic formula, $$x = \frac{-27 \pm \sqrt{729 + 112}}{8} = \frac{-27 \pm \sqrt{841}}{8} = \frac{-27 \pm 29}{8}.$$ This gives $x = \dfrac{2}{8} = \dfrac{1}{4}$ and $x = \dfrac{-56}{8} = -7$.
>
>     The critical points are $x = -7$ and $x = \dfrac{1}{4}$.
>
> 2)  Differentiating, $$h'(z) = 12z^2 - 6z + 9 = 3(4z^2 - 2z + 3).$$ Since $h'(z)$ exists everywhere, we set it equal to zero. Checking the discriminant of $4z^2 - 2z + 3$, $$\Delta = (-2)^2 - 4(4)(3) = 4 - 48 = -44 < 0.$$ A negative discriminant means the quadratic has no real roots. Since $h'(z) = 3(4z^2 - 2z + 3) > 0$ for all $z$, the derivative is never zero and never undefined.
>
>     Therefore $h(z)$ has *no critical points*.
>
> 3)  Since $f(z)$ is a rational function, $f'(z)$ may fail to exist wherever the denominator vanishes. Checking $2z^2 + z + 8 = 0$, the discriminant is $1 - 64 = -63 < 0$, so the denominator is never zero and $f$ is defined for all $z$. We therefore only need to solve $f'(z) = 0$.
>
>     Applying the quotient rule, $$f'(z) = \frac{(2z^2 + z + 8)(1) - (z + 4)(4z + 1)}{(2z^2 + z + 8)^2}.$$ Expanding the numerator, $$\begin{aligned} &(2z^2 + z + 8) - (z + 4)(4z + 1)\\ &= 2z^2 + z + 8 - (4z^2 + z + 16z + 4)\\ &= 2z^2 + z + 8 - 4z^2 - 17z - 4\\ &= -2z^2 - 16z + 4\\ &= -2(z^2 + 8z - 2). \end{aligned}$$ Setting the numerator equal to zero and applying the quadratic formula to $z^2 + 8z - 2 = 0$, $$z = \frac{-8 \pm \sqrt{64 + 8}}{2} = \frac{-8 \pm \sqrt{72}}{2} = \frac{-8 \pm 6\sqrt{2}}{2} = -4 \pm 3\sqrt{2}.$$
>
>     The critical points are $z = -4 + 3\sqrt{2} \approx 0.243$ and $z = -4 - 3\sqrt{2} \approx -8.243$.
>
> 4)  The function involves a product of a polynomial and an exponential, so we apply the product rule: $$f'(x) = 5e^{9-2x} + 5x \cdot (-2)e^{9-2x} = 5e^{9-2x}(1 - 2x).$$ Since $e^{9-2x} > 0$ for all $x$, it can never equal zero. The only way $f'(x) = 0$ is if $1 - 2x = 0$, giving $x = \dfrac{1}{2}$.
>
>     The critical point is $x = \dfrac{1}{2}$.

> [!QUESTION]
> For each of the following, determine the absolute extrema of the given function on the specified interval.
>
> 1)  $f(x) = 8x^3 + 81x^2 - 42x - 8$ on $[-8,\, 2]$
>
> 2)  $h(z) = 4z^3 - 3z^2 + 9z + 12$ on $[-2,\, 1]$
>
> 3)  $R(x) = \ln(x^2 + 4x + 14)$ on $[-4,\, 2]$

> [!SOLUTION]
> On a closed interval, the absolute extrema of a continuous function occur either at critical points lying within the interval or at the endpoints. The procedure is to find all critical points, discard those outside the interval, and evaluate the function at the remaining candidates and the two endpoints. The largest value is the absolute maximum, and the smallest is the absolute minimum.
>
> 1)  From part (a) of the previous example, the critical points are $x = -7$ and $x = \dfrac{1}{4}$, both of which lie in $[-8, 2]$. Evaluating $f$ at the critical points and endpoints, $$\begin{aligned} f(-8)   &= 8(-512) + 81(64) - 42(-8) - 8   = -4096 + 5184 + 336 - 8 = 1416,\\ f(-7)   &= 8(-343) + 81(49) - 42(-7) - 8   = -2744 + 3969 + 294 - 8 = 1511,\\ f\!\left(\tfrac{1}{4}\right) &= 8\!\left(\tfrac{1}{64}\right) + 81\!\left(\tfrac{1}{16}\right) - 42\!\left(\tfrac{1}{4}\right) - 8 = \frac{2 + 81 - 168 - 128}{16} = -\frac{213}{16},\\ f(2)    &= 8(8) + 81(4) - 42(2) - 8         = 64 + 324 - 84 - 8 = 296. \end{aligned}$$ Comparing these values, the absolute maximum is $f(-7) = 1511$ and the absolute minimum is $f\!\left(\dfrac{1}{4}\right) = -\dfrac{213}{16}$.
>
> 2)  Differentiating, $h'(z) = 12z^2 - 6z + 9 = 3(4z^2 - 2z + 3)$. As established in the previous example, the discriminant of $4z^2 - 2z + 3$ is negative, so $h'(z)$ has no real zeros. Therefore, there are no critical points, and the absolute extrema must occur at the endpoints. Evaluating, $$h(-2) = 4(-8) - 3(4) + 9(-2) + 12 = -32 - 12 - 18 + 12 = -50,$$ $$h(1) = 4(1) - 3(1) + 9(1) + 12 = 22.$$ The absolute maximum is $h(1) = 22$ and the absolute minimum is $h(-2) = -50$.
>
> 3)  Since $x^2 + 4x + 14 = (x+2)^2 + 10 > 0$ for all $x$, the logarithm is defined everywhere and $R$ is continuous on $[-4, 2]$. Differentiating using the chain rule, $$R'(x) = \frac{2x + 4}{x^2 + 4x + 14}.$$ The denominator is never zero, so we set the numerator equal to zero: $2x + 4 = 0$ gives $x = -2$, which lies in $[-4, 2]$. Evaluating at the critical point and endpoints, $$\begin{aligned} R(-4) &= \ln(16 - 16 + 14) = \ln 14 \approx 2.639,\\ R(-2) &= \ln(4 - 8 + 14) = \ln 10 \approx 2.303,\\ R(2)  &= \ln(4 + 8 + 14) = \ln 26 \approx 3.258. \end{aligned}$$ The absolute maximum is $R(2) = \ln 26$ and the absolute minimum is $R(-2) = \ln 10$.

> [!QUESTION]
> For each of the following functions: (a) identify the critical points, (b) determine the intervals on which the function increases and decreases, and (c) classify each critical point as a relative maximum, relative minimum, or neither.
>
> 1)  $f(x) = 2x^3 - 9x^2 - 60x$
>
> 2)  $h(t) = 50 + 40t^3 - 5t^4 - 4t^5$
>
> 3)  $y = 2x^3 - 10x^2 + 12x - 12$

> [!SOLUTION]
> 1)  Differentiating and factoring, $$f'(x) = 6x^2 - 18x - 60 = 6(x^2 - 3x - 10) = 6(x - 5)(x + 2).$$ Setting $f'(x) = 0$ gives $x = -2$ and $x = 5$, with corresponding values $f(-2) = 68$ and $f(5) = -275$.
>
>     To determine monotonicity, we examine the sign of each factor across the three intervals defined by the critical points.
>
>     |     Interval     | Sign of $(x+2)$ | Sign of $(x-5)$ | Sign of $f'$ | Behaviour  |
>     |:----------------:|:---------------:|:---------------:|:------------:|:----------:|
>     | $(-\infty,\,-2)$ |       $-$       |       $-$       |     $+$      | Increasing |
>     |    $(-2,\;5)$    |       $+$       |       $-$       |     $-$      | Decreasing |
>     |  $(5,\;\infty)$  |       $+$       |       $+$       |     $+$      | Increasing |
>
>     Since $f'$ changes from positive to negative at $x = -2$, there is a *relative maximum* at $(-2,\, 68)$. Since $f'$ changes from negative to positive at $x = 5$, there is a *relative minimum* at $(5,\, -275)$.
>
> 2)  Differentiating, $$h'(t) = 120t^2 - 20t^3 - 20t^4 = -20t^2(t^2 + t - 6) = -20t^2(t + 3)(t - 2).$$ Setting $h'(t) = 0$ gives $t = 0$, $t = -3$, and $t = 2$. The factor $-20t^2$ is non-positive for all $t$, which affects the sign analysis. We track the signs of $(t+3)$ and $(t-2)$ alongside $-20t^2$ across the four intervals.
>
>     |     Interval     | $-20t^2$ | $(t+3)$ | $(t-2)$ | $h'$ Behaviour  |
>     |:----------------:|:--------:|:-------:|:-------:|:---------------:|
>     | $(-\infty,\,-3)$ |   $-$    |   $-$   |   $-$   | $-$ Decreasing  |
>     |    $(-3,\;0)$    |   $-$    |   $+$   |   $-$   | $+$ Increasing  |
>     |    $(0,\;2)$     |   $-$    |   $+$   |   $-$   | $+$ Increasing  |
>     |  $(2,\;\infty)$  |   $-$    |   $+$   |   $+$   | $-$ Decreasing  |
>
>     At $t = -3$, the derivative changes from negative to positive, so there is a *relative minimum* at $(-3,\, -463)$. At $t = 0$, the derivative is positive on both sides — the sign does not change — so $(0,\, 50)$ is *neither* a maximum nor a minimum. At $t = 2$, the derivative changes from positive to negative, so there is a *relative maximum* at $(2,\, 162)$.
>
> 3)  Differentiating, $$y' = 6x^2 - 20x + 12 = 2(3x^2 - 10x + 6).$$ The quadratic $3x^2 - 10x + 6$ does not factor over the integers, so we apply the quadratic formula: $$x = \frac{10 \pm \sqrt{100 - 72}}{6} = \frac{10 \pm \sqrt{28}}{6} = \frac{5 \pm \sqrt{7}}{3}.$$ This gives two critical points: $$x_1 = \frac{5 - \sqrt{7}}{3} \approx 1.118, \qquad x_2 = \frac{5 + \sqrt{7}}{3} \approx 2.549.$$
>
>     We classify these using the second derivative. Differentiating $y'$, $$y'' = 12x - 20.$$ At $x_1 = \dfrac{5-\sqrt{7}}{3}$, $$y'' = 12 \cdot \frac{5-\sqrt{7}}{3} - 20 = 4(5 - \sqrt{7}) - 20 = -4\sqrt{7} < 0.$$ The function is concave down at $x_1$, so this is a *relative maximum*.
>
>     At $x_2 = \dfrac{5+\sqrt{7}}{3}$, $$y'' = 12 \cdot \frac{5+\sqrt{7}}{3} - 20 = 4(5 + \sqrt{7}) - 20 = 4\sqrt{7} > 0.$$ The function is concave up at $x_2$, so this is a *relative minimum*.
>
>     For monotonicity, since $y' = 2(3x^2 - 10x + 6)$ opens upward (positive leading coefficient), it is positive outside the roots and negative between them:
>
>     |           Interval            | Sign of $y'$ | Behaviour  |
>     |:-----------------------------:|:------------:|:----------:|
>     | $\left(-\infty,\, x_1\right)$ |     $+$      | Increasing |
>     |   $\left(x_1,\, x_2\right)$   |     $-$      | Decreasing |
>     | $\left(x_2,\, \infty\right)$  |     $+$      | Increasing |
>
>     This is consistent with the second derivative test: the function rises to a peak at $x_1$, falls to a trough at $x_2$, and rises again thereafter.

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

## Volumes of Solids of Revolution

### Core Insights

The techniques developed for computing areas between curves extend naturally to three dimensions. When a plane region is rotated about a fixed line, it sweeps out a three-dimensional solid whose volume can be determined by integration. Solids formed in this way are called *solids of revolution*, and the fixed line about which the region rotates is called the *axis of revolution*. This section develops two principal methods for computing such volumes: the *disc and washer method*, which slices the solid into thin circular cross-sections perpendicular to the axis, and the *shell method*, which decomposes the solid into thin cylindrical shells parallel to the axis.

> [!NOTE] Interactive Visualisation
> A live GeoGebra demonstration of rotating a curve about an axis to form a solid of revolution is available at:
>
> <https://www.geogebra.org/m/a8rfdptg>
>
> It is recommended to explore this interactively before reading the formal development below, as the visual intuition it builds is invaluable when setting up integrals.

#### The Disc Method

Consider a continuous, non-negative function $f(x)$ on $[a, b]$. When the region under the curve is revolved about the $x$-axis, each vertical slice of the region at position $x$ traces out a disc — a solid circular cylinder of radius $f(x)$ and infinitesimal thickness $dx$. The figure illustrates the idea: the shaded region on the left is the plane region to be revolved, and on the right a representative disc of volume $dV$ is visible at the sample point $(x, y)$.

![The plane region under y = f(x) on a,b, with a representative vertical strip of width dx at the sample point (x,y).](../../resources/images/disk1.webp)

*The plane region under $y = f(x)$ on $[a,b]$, with a representative vertical strip of width $dx$ at the sample point $(x,y)$.*

![Revolving the region about the x-axis. The strip at (x,y) sweeps out a disc of volume dV = pif(x)^2,dx.](../../resources/images/disc2.webp)

*Revolving the region about the $x$-axis. The strip at $(x,y)$ sweeps out a disc of volume $dV = \pi[f(x)]^2\,dx$.*

*The disc method: each vertical strip of the plane region produces one circular disc when revolved about the $x$-axis. Summing all such discs via integration gives the total volume.*

The volume of a single disc is $$dV = \pi\bigl[f(x)\bigr]^2\, dx,$$ and summing these contributions across the entire interval gives the total volume

$$V = \pi \int_a^b \bigl[f(x)\bigr]^2\, dx.$$

The formula arises from the same limiting process as the definite integral: we partition $[a, b]$ into $n$ subintervals, approximate the volume on each subinterval by a disc of radius $f(x_i^*)$, form the Riemann sum $\displaystyle\sum_{i=1}^n \pi\bigl[f(x_i^*)\bigr]^2 \Delta x$, and take the limit as $n \to \infty$.

The axis of revolution determines which variable is integrated over. The formula above applies when the axis is the $x$-axis. When the axis of revolution is the $y$-axis, the region is described by a function $x = g(y)$ on an interval $[c, d]$, and the volume becomes $$V = \pi \int_c^d \bigl[g(y)\bigr]^2\, dy.$$

The figure provides a concrete illustration. The region under $f(x) = \sqrt{x}$ on $[0, 4]$ is shaded on the left; revolving it about the $x$-axis produces the solid on the right, each cross-section being a disc of radius $\sqrt{x}$.

![(a) The region under f(x) = sqrt{x} on 0,,4. (b) The solid of revolution formed by rotating this region about the x-axis](../../resources/images/vol-6.webp)

*(a) The region under $f(x) = \sqrt{x}$ on $[0,\,4]$. (b) The solid of revolution formed by rotating this region about the $x$-axis. Each circular cross-section perpendicular to the axis is a disc of radius $\sqrt{x}$.*

#### The Washer Method

When the region being revolved is bounded between two curves $f(x) \geq g(x) \geq 0$ rather than between a single curve and the axis, the cross-sections are no longer full discs but *washers* — discs with a circular hole removed. At position $x$, the outer radius of the washer is $f(x)$ and the inner radius is $g(x)$, so the cross-sectional area is $$A(x) = \pi\bigl[f(x)\bigr]^2 - \pi\bigl[g(x)\bigr]^2.$$ Integrating this across $[a, b]$ gives the washer method formula:

$$V = \pi \int_a^b \left(\bigl[f(x)\bigr]^2 - \bigl[g(x)\bigr]^2\right) dx.$$

The disc method is the special case where the inner radius is zero. A critical point is that the two radii must be squared *separately* before subtracting — the formula involves $\bigl[f(x)\bigr]^2 - \bigl[g(x)\bigr]^2$, not $\bigl[f(x) - g(x)\bigr]^2$. Confusing these two expressions is one of the most common errors in this topic.

The axis of revolution determines the geometry of the resulting solid, as the figure illustrates. Revolving the region between $y = f(x)$ and $y = g(x)$ about the $x$-axis produces a hollow barrel-like solid, while revolving the region between $x = g(y)$ and $x = f(y)$ about the $y$-axis produces a different shape with the cavity running vertically.

![Top: the region between y = f(x) and y = g(x) on a,b. Bottom: the hollow solid formed by revolving it about the x-axis. ](../../resources/images/vol7.webp)

*Top: the region between $y = f(x)$ and $y = g(x)$ on $[a,b]$. Bottom: the hollow solid formed by revolving it about the $x$-axis. Each cross-section is a washer.*

![Top: the region between x = g(y) and x = f(y) on c,d. Bottom: the hollow solid formed by revolving it about the y-axis. ](../../resources/images/vol8.webp)

*Top: the region between $x = g(y)$ and $x = f(y)$ on $[c,d]$. Bottom: the hollow solid formed by revolving it about the $y$-axis. The washer formula applies with integration in $y$.*

*The washer method applied to two different axes of revolution. In each case, the resulting solid has a cavity whose size is determined by the inner curve.*

#### The Shell Method

The disc and washer methods slice the solid perpendicular to the axis of revolution. The *shell method* takes the complementary approach: it decomposes the solid into thin cylindrical shells whose axes coincide with the axis of revolution. Each shell is formed by revolving a thin vertical strip of the region about the axis.

Consider a region bounded by $y = f(x)$ above and the $x$-axis below on $[a, b]$, revolved about the $y$-axis. The figure shows the plane region on the left and the resulting solid on the right. A vertical strip at position $x$ of width $dx$ and height $f(x)$ generates a cylindrical shell of radius $x$, height $f(x)$, and wall thickness $dx$. The volume of this shell is approximately the product of its circumference, height, and thickness: $$dV = 2\pi x \cdot f(x)\, dx.$$ Integrating across $[a, b]$,

$$V = 2\pi \int_a^b x\, f(x)\, dx.$$

More generally, when the region is bounded between two curves $f(x) \geq g(x)$ and is revolved about the $y$-axis, the height of each shell is $f(x) - g(x)$, giving $$V = 2\pi \int_a^b x\bigl[f(x) - g(x)\bigr]\, dx.$$

If instead the region is revolved about the $x$-axis, the roles of $x$ and $y$ are reversed: the shell radius is $y$, the shell height is expressed in terms of $y$, and the integration proceeds along the $y$-axis.

![(a) A region R bounded by y = f(x) on a, b. (b) The solid of revolution formed when R is revolved about the y-axis. Unli](../../resources/images/cyl1.webp)

*(a) A region $R$ bounded by $y = f(x)$ on $[a, b]$. (b) The solid of revolution formed when $R$ is revolved about the $y$-axis. Unlike the disc method, the shell method does not require re-expressing the boundary as a function of $y$.*

The figure shows how the approximation builds up. A single representative strip produces one thin shell when revolved; stacking infinitely many such shells across the full interval fills the solid.

![(a) A representative vertical strip at position x. (b) Revolving the strip about the y-axis produces a single cylinder](../../resources/images/cyl2.webp)

*(a) A representative vertical strip at position $x$. (b) Revolving the strip about the $y$-axis produces a single cylindrical shell of radius $x$, height $f(x)$, and thickness $dx$. (c) Filling the entire region with shells and taking the limit as $dx \to 0$ gives the exact volume via $V = 2\pi\int_a^b x\,f(x)\,dx$.*

#### Choosing between the Methods

Both the washer method and the shell method can, in principle, be applied to any solid of revolution, and when carried out correctly, they always produce the same result. The practical question is which method leads to the simpler integral.

A useful rule of thumb is as follows. When the axis of revolution is parallel to the variable of integration, the washer method is natural: revolving about the $x$-axis and integrating with respect to $x$ produces washers directly. When the axis of revolution is perpendicular to the variable of integration, the shell method is often more convenient: revolving about the $y$-axis. At the same time, describing the region as a function of $x$ naturally suggests shells. When one method requires splitting the region into multiple pieces, the other may cover the entire region with a single integral, and the choice becomes clear.

> [!NOTE] Key Observation
> The factor of $2\pi$ in the shell method arises from the circumference of the cylindrical shell, not its cross-sectional area. Students sometimes write $\pi x$ (the area of a disc of radius $x$) instead of $2\pi x$ (the circumference of a cylinder of radius $x$). A quick dimensional check resolves any doubt: since $dV = \text{circumference} \times \text{height} \times \text{thickness}$, the factor must be $2\pi x$. Additionally, the washer formula requires $[f(x)]^2 - [g(x)]^2$, not $[f(x) - g(x)]^2$ because the radii are squared individually before subtracting.

### Worked Examples

> [!QUESTION]
> Find the volume of the solid formed by revolving the region under $f(x) = \sqrt{x}$ on $[0, 4]$ about the $x$-axis.

> [!SOLUTION]
> As shown in the figure, the region is bounded above by $f(x) = \sqrt{x}$ and below by the $x$-axis on $[0, 4]$. Since the axis of revolution is the $x$-axis itself (the lower boundary of the region), the cross-sections are full discs with no hole. The radius of the disc at position $x$ is simply the height of the region at that point, $R(x) = \sqrt{x}$.
>
> Applying the disc formula from the equation, $$V = \pi \int_0^4 \bigl[\sqrt{x}\bigr]^2\, dx = \pi \int_0^4 x\, dx = \pi \left[\frac{x^2}{2}\right]_0^4 = \pi \cdot \frac{16}{2} = 8\pi \text{ units}^3.$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region bounded by $g(y) = \sqrt{4 - y}$ and the $y$-axis, for $y \in [0, 4]$, about the $y$-axis.

> [!SOLUTION]
> ![(a) The plane region bounded on the right by g(y) = sqrt{4-y} and on the left by the y-axis, for y in 0,4. (b) The solid](../../resources/images/vol-ex1.webp)
>
> *(a) The plane region bounded on the right by $g(y) = \sqrt{4-y}$ and on the left by the $y$-axis, for $y \in [0,4]$. (b) The solid of revolution formed by rotating this region about the $y$-axis. Each horizontal cross-section is a disc of radius $g(y) = \sqrt{4-y}$.*
>
> The axis of revolution is the $y$-axis, so we integrate with respect to $y$. As shown in the figure, the region is bounded on the right by $g(y) = \sqrt{4-y}$ and on the left by the $y$-axis. At each height $y$, the horizontal strip extends from $x = 0$ to $x = \sqrt{4-y}$, and when revolved, it sweeps out a full disc of radius $R(y) = \sqrt{4-y}$.
>
> The curve meets the $y$-axis at $y = 4$ (where $g(4) = 0$) and the $x$-axis at $g(0) = 2$, so the region runs from $y = 0$ to $y = 4$. Applying the disk formula with integration in $y$,
>
> $$\begin{aligned} V &= \pi \int_0^4 \bigl[\sqrt{4-y}\bigr]^2\, dy \\ &= \pi \int_0^4 (4 - y)\, dy \\ &= \pi \left[4y - \frac{y^2}{2}\right]_0^4 \\ &= \pi \left(16 - 8\right) = 8\pi \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region bounded by $f(x) = x$ and $g(x) = \dfrac{1}{x}$ on $[1, 4]$ about the $x$-axis.

> [!SOLUTION]
> ![(a) The plane region bounded above by f(x) = x and below by g(x) = 1/x on 1, 4. (b) The solid of revolution formed by ro](../../resources/images/vol-ex2.webp)
>
> *(a) The plane region bounded above by $f(x) = x$ and below by $g(x) = 1/x$ on $[1, 4]$. (b) The solid of revolution formed by rotating this region about the $x$-axis. The cavity running through the centre arises from the inner curve $g(x) = 1/x$; each cross-section is a washer with outer radius $x$ and inner radius $1/x$.*
>
> On $[1, 4]$, we have $f(x) = x \geq \dfrac{1}{x} = g(x)$ for all $x \geq 1$, so $f$ is consistently the outer boundary and $g$ the inner boundary. As shown in the figure, revolving the region about the $x$-axis produces a solid with a tapering cavity: the outer surface comes from $f(x) = x$ and the inner surface from $g(x) = 1/x$. The outer and inner radii at position $x$ are
>
> $$R(x) = x, \qquad r(x) = \frac{1}{x}.$$
>
> Applying the washer formula from the equation,
>
> $$\begin{aligned} V &= \pi \int_1^4 \left(\bigl[x\bigr]^2 - \left[\frac{1}{x}\right]^2\right) dx \\ &= \pi \int_1^4 \left(x^2 - \frac{1}{x^2}\right) dx \\ &= \pi \left[\frac{x^3}{3} + \frac{1}{x}\right]_1^4 \\ &= \pi \left[\left(\frac{64}{3} + \frac{1}{4}\right) - \left(\frac{1}{3} + 1\right)\right] \\ &= \pi \left[\frac{63}{3} + \frac{1}{4} - 1\right] \\ &= \pi \left[21 - \frac{3}{4}\right] = \frac{81\pi}{4} \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region bounded by $f(x) = 4 - x$ and the $x$-axis about the line $y = -2$.

> [!SOLUTION]
> ![(a) The triangular region bounded by f(x) = 4 - x and the x-axis on 0, 4, with the axis of revolution y = -2 shown below](../../resources/images/vol-ex3.webp)
>
> *(a) The triangular region bounded by $f(x) = 4 - x$ and the $x$-axis on $[0, 4]$, with the axis of revolution $y = -2$ shown below the $x$-axis. (b) The solid of revolution. Because the axis lies below the region, every cross-section is a washer: the outer radius runs from $y = -2$ to the slanted upper boundary, and the inner radius runs from $y = -2$ to the $x$-axis.*
>
> The line $f(x) = 4 - x$ meets the $x$-axis at $x = 4$ and the $y$-axis at $y = 4$, so the region occupies $[0, 4]$ as shown in the figure(a). The axis of revolution $y = -2$ lies *below* the $x$-axis, which means it is entirely outside the region. Revolving about this line therefore produces washers at every cross-section, not discs, because the $x$-axis itself creates an inner radius.
>
> Since all radii are measured as vertical distances from the axis $y = -2$, at position $x$:
>
> - the **outer radius** is the distance from $y = -2$ up to the curve: $$R(x) = (4 - x) - (-2) = 6 - x,$$
>
> - the **inner radius** is the distance from $y = -2$ up to the $x$-axis: $$r(x) = 0 - (-2) = 2.$$
>
> These two radii are visible in the figure(b) — the dashed horizontal lines at $y = -2$ and $y = -4$ indicate the axis and the extent of the inner and outer radii at $x = 4$.
>
> Applying the washer formula over $[0, 4]$, $$V = \pi \int_0^4 \Bigl[(6-x)^2 - 2^2\Bigr]\, dx.$$
>
> Expanding the integrand, $$(6-x)^2 - 4 = 36 - 12x + x^2 - 4 = x^2 - 12x + 32.$$
>
> Integrating, $$\begin{aligned} V &= \pi \int_0^4 \bigl(x^2 - 12x + 32\bigr)\, dx \\ &= \pi \left[\frac{x^3}{3} - 6x^2 + 32x\right]_0^4 \\ &= \pi \left(\frac{64}{3} - 96 + 128\right) \\ &= \pi \left(\frac{64}{3} + 32\right) \\ &= \pi \cdot \frac{64 + 96}{3} = \frac{160\pi}{3} \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region bounded by $f(x) = 2x - x^2$ and the $x$-axis about the $y$-axis using the shell method.

> [!SOLUTION]
> ![(a) The region R bounded by f(x) = 2x - x^2 and the x-axis on 0,,2, to be revolved about the y-axis. (b) The resulting s](../../resources/images/vol-ex5.webp)
>
> *(a) The region $R$ bounded by $f(x) = 2x - x^2$ and the $x$-axis on $[0,\,2]$, to be revolved about the $y$-axis. (b) The resulting solid of revolution. The dashed horizontal line at $y = 0.5$ highlights a representative cross-section; the solid has a flat top at $y = 1$ corresponding to the vertex of the parabola.*
>
> The parabola $f(x) = 2x - x^2 = x(2-x)$ meets the $x$-axis at $x = 0$ and $x = 2$, and is non-negative throughout $[0, 2]$. Because the axis of revolution is the $y$-axis, integrating with respect to $x$ using the washer method would require re-expressing the boundary as $x = h(y)$, introducing two separate branches. The shell method avoids this entirely: each vertical strip at position $x$ remains as a strip in $x$, and revolving it about the $y$-axis directly produces a cylindrical shell.
>
> The shell at position $x$ has radius $x$, height $f(x) = 2x - x^2$, and thickness $dx$, contributing a volume $$dV = 2\pi x(2x - x^2)\, dx.$$
>
> Applying the equation,
>
> $$\begin{aligned} V &= 2\pi \int_0^2 x(2x - x^2)\, dx \\ &= 2\pi \int_0^2 (2x^2 - x^3)\, dx \\ &= 2\pi \left[\frac{2x^3}{3} - \frac{x^4}{4}\right]_0^2 \\ &= 2\pi \left(\frac{16}{3} - 4\right) \\ &= 2\pi \cdot \frac{4}{3} = \frac{8\pi}{3} \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region bounded by $f(x) = x^2$, $x = 0$, and $x = 2$ about the $y$-axis using both the shell method and the washer method, and confirm the results agree.

> [!SOLUTION]
> ![The region bounded by $ f(x) = x^2$, $ x = 2$, and the $ x$-axis, revolved about the $ y$-axis. The shell strip at a represent](../../resources/images/fig-093.svg)
>
> *The region bounded by $f(x) = x^2$, $x = 2$, and the $x$-axis, to be revolved about the $y$-axis. The shell strip at a representative $x$-value has radius $x$ and height $x^2$; the shading covers the full region.*
>
> **Shell method.** Each vertical strip at $x \in [0,2]$ generates a shell of radius $x$ and height $x^2$.
>
> $$\begin{aligned} V = 2\pi \int_0^2 x \cdot x^2\, dx = 2\pi \int_0^2 x^3\, dx = 2\pi \left[\frac{x^4}{4}\right]_0^2 = 2\pi \cdot 4 = 8\pi \text{ units}^3. \end{aligned}$$
>
> **Washer method.** Rewriting the boundaries as functions of $y$: the parabola gives the inner boundary $x = \sqrt{y}$ and the cylinder gives the outer boundary $x = 2$, with $y \in [0, 4]$.
>
> $$\begin{aligned} V &= \pi \int_0^4 \left[4 - y\right] dy = \pi \left[4y - \frac{y^2}{2}\right]_0^4 = \pi(16 - 8) = 8\pi \text{ units}^3. \end{aligned}$$
>
> Both methods yield $V = 8\pi$ cubic units, confirming that the choice of method affects only the complexity of the calculation, not the result.

> [!QUESTION]
> Find the volume of the solid formed by revolving the region $R$ bounded by $f(x) = \dfrac{1}{x}$, the $x$-axis, $x = 1$, and $x = 3$ about the $y$-axis.

> [!SOLUTION]
> ![(a) The region R under f(x) = 1/x on 1,,3. (b) The solid formed by revolving R about the y-axis. The resulting shape is ](../../resources/images/vol-ex4.webp)
>
> *(a) The region $R$ under $f(x) = 1/x$ on $[1,\,3]$. (b) The solid formed by revolving $R$ about the $y$-axis. The resulting shape is a flat disc-like solid with a hollow core, whose height at any radius $x$ equals $1/x$.*
>
> The axis of revolution is the $y$-axis, and the region is naturally described as a function of $x$. Rather than re-expressing $f(x) = 1/x$ as $x = 1/y$ and splitting the integral, the shell method handles this in a single pass. Each vertical strip at position $x \in [1, 3]$ generates a cylindrical shell of radius $x$ and height $f(x) = 1/x$.
>
> Applying the equation, $$\begin{aligned} V &= 2\pi \int_1^3 x \cdot \frac{1}{x}\, dx \\ &= 2\pi \int_1^3 1\, dx \\ &= 2\pi \bigl[x\bigr]_1^3 \\ &= 2\pi (3 - 1) = 4\pi \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region $R$ bounded by $f(x) = \sqrt{x}$ and $g(x) = \dfrac{1}{x}$ on $[1,\,4]$ about the $y$-axis.

> [!SOLUTION]
> ![(a) The region R between f(x) = sqrt{x} (outer, orange) and g(x) = 1/x (inner, blue) on 1,,4. (b) The flat disc-shaped s](../../resources/images/vol-ex8.webp)
>
> *(a) The region $R$ between $f(x) = \sqrt{x}$ (outer, orange) and $g(x) = 1/x$ (inner, blue) on $[1,\,4]$. (b) The flat disc-shaped solid formed by revolving $R$ about the $y$-axis. The width of each shell at position $x$ is the vertical gap $\sqrt{x} - 1/x$ between the two curves.*
>
> The two curves meet where $\sqrt{x} = 1/x$, i.e. $x^{3/2} = 1$, giving $x = 1$. For $x > 1$, $\sqrt{x} > 1/x$, so $f$ lies above $g$ throughout $[1, 4]$. Since the axis of revolution is the $y$-axis and the region is described naturally as a function of $x$, the shell method is the appropriate choice. The shell at position $x$ has radius $x$ and height equal to the vertical distance between the curves: $$h(x) = \sqrt{x} - \frac{1}{x}.$$
>
> Applying the equation, $$\begin{aligned} V &= 2\pi \int_1^4 x\left(\sqrt{x} - \frac{1}{x}\right) dx \\ &= 2\pi \int_1^4 \left(x^{3/2} - 1\right) dx \\ &= 2\pi \left[\frac{2x^{5/2}}{5} - x\right]_1^4 \\ &= 2\pi \left[\left(\frac{2 \cdot 32}{5} - 4\right) - \left(\frac{2}{5} - 1\right)\right] \\ &= 2\pi \left[\frac{64}{5} - 4 - \frac{2}{5} + 1\right] \\ &= 2\pi \left[\frac{62}{5} - 3\right] \\ &= 2\pi \cdot \frac{47}{5} = \frac{94\pi}{5} \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region $R$ bounded by $f(x) = x$, the $x$-axis, and $x = 2$ about the line $x = -1$.

> [!SOLUTION]
> ![(a) The triangular region R bounded by f(x) = x, the x-axis, and x = 2 on 0,,2, with the vertical axis x = -1 shown to t](../../resources/images/vol-ex7.webp)
>
> *(a) The triangular region $R$ bounded by $f(x) = x$, the $x$-axis, and $x = 2$ on $[0,\,2]$, with the vertical axis $x = -1$ shown to the left. (b) The solid of revolution about $x = -1$. Because the axis lies outside the region, the shell radius at position $x$ is the horizontal distance $x + 1$.*
>
> The axis of revolution $x = -1$ is a vertical line lying to the left of the region, so the shell method integrates naturally in $x$. The radius of the shell at position $x \in [0, 2]$ is the horizontal distance from the axis to the strip: $$\text{radius} = x - (-1) = x + 1,$$ and the height of each shell is $f(x) = x$. Applying the shell method,
>
> $$\begin{aligned} V &= 2\pi \int_0^2 (x + 1)\cdot x\, dx \\ &= 2\pi \int_0^2 (x^2 + x)\, dx \\ &= 2\pi \left[\frac{x^3}{3} + \frac{x^2}{2}\right]_0^2 \\ &= 2\pi \left(\frac{8}{3} + 2\right) \\ &= \frac{28\pi}{3} \text{ units}^3. \end{aligned}$$

> [!QUESTION]
> Find the volume of the solid formed by revolving the region $Q$ bounded by $g(y) = 2\sqrt{y}$, the $y$-axis, $y = 0$, and $y = 4$ about the $x$-axis.

> [!SOLUTION]
> ![(a) The region Q bounded on the right by g(y) = 2sqrt{y} and on the left by the y-axis, between y = 0 and y = 4. (b) The](../../resources/images/vol-ex6.webp)
>
> *(a) The region $Q$ bounded on the right by $g(y) = 2\sqrt{y}$ and on the left by the $y$-axis, between $y = 0$ and $y = 4$. (b) The solid of revolution about the $x$-axis. The solid extends symmetrically above and below the $x$-axis; each shell at height $y$ has radius $y$ and horizontal width $2\sqrt{y}$.*
>
> The axis of revolution is the $x$-axis, and the region is described as a function of $y$. The shell method is therefore the natural choice: a horizontal strip at height $y$ has radius $y$ (the distance from the strip to the $x$-axis) and length $2\sqrt{y}$ (the horizontal extent of the region at that height).
>
> Applying the shell method with integration in $y$,
>
> $$\begin{aligned} V &= 2\pi \int_0^4 y \cdot 2\sqrt{y}\, dy \\ &= 4\pi \int_0^4 y^{3/2}\, dy \\ &= 4\pi \left[\frac{2y^{5/2}}{5}\right]_0^4 \\ &= 4\pi \cdot \frac{2 \cdot 4^{5/2}}{5} \\ &= 4\pi \cdot \frac{2 \cdot 32}{5} \\ &= \frac{256\pi}{5} \text{ units}^3. \end{aligned}$$

## Arc Length and Surface Area

### Core Insights

The definite integral has so far been applied to compute areas and volumes by summing infinitely many thin slices. The same limiting process extends to two further geometric measurements: the length of a curve, and the area of the surface generated when a curve is revolved about an axis. Both quantities are derived by approximating a smooth curve with a sequence of short line segments and refining the approximation in the limit.

#### Arc Length

Consider a smooth curve $y = f(x)$ on an interval $[a, b]$, where smooth means that $f'(x)$ is continuous throughout. The curve cannot in general be measured directly, so we approximate it by partitioning $[a, b]$ into $n$ subintervals and connecting consecutive points on the curve with straight line segments, as shown in the figure. As the number of segments increases, the polygonal path hugs the curve more closely, and in the limit the total length of the path converges to the true arc length.

![The arc length of a curve is approximated by a polygonal path connecting sampled points f(x_0), f(x_1), ldots, f(x_5) on](../../resources/images/arc1.webp)

*The arc length of a curve is approximated by a polygonal path connecting sampled points $f(x_0), f(x_1), \ldots, f(x_5)$ on the curve. As the number of segments grows and the partition is refined, the total length of the polygonal path converges to the true length of the curve.*

The length of a typical segment joining $(x_{i-1},\, f(x_{i-1}))$ to $(x_i,\, f(x_i))$ is given by the distance formula. The figure shows the geometry of this segment in detail: it is the hypotenuse of a right triangle with horizontal leg $\Delta x$ and vertical leg $\Delta y_i$.

![A single segment of the polygonal approximation. The horizontal run is Delta x = x_i - x_{i-1} and the vertical rise is ](../../resources/images/arc2.webp)

*A single segment of the polygonal approximation. The horizontal run is $\Delta x = x_i - x_{i-1}$ and the vertical rise is $\Delta y_i = f(x_i) - f(x_{i-1})$. The segment length is the hypotenuse $\sqrt{(\Delta x)^2 + (\Delta y_i)^2}$.*

By the distance formula, $$\Delta s_i = \sqrt{(\Delta x_i)^2 + (\Delta y_i)^2}.$$ Factoring out $\Delta x_i$ and applying the Mean Value Theorem — which guarantees a point $x_i^*$ in each subinterval where $\Delta y_i = f'(x_i^*)\,\Delta x_i$ — the segment length becomes $$\Delta s_i = \sqrt{1 + \bigl[f'(x_i^*)\bigr]^2}\;\Delta x_i.$$ Summing over all segments and taking the limit as $n \to \infty$ yields the *arc length formula*:

$$L = \int_a^b \sqrt{1 + \bigl[f'(x)\bigr]^2}\, dx.$$

When the curve is expressed as $x = g(y)$ on $[c, d]$, the roles of $x$ and $y$ are exchanged and the formula becomes $$L = \int_c^d \sqrt{1 + \bigl[g'(y)\bigr]^2}\, dy.$$

The quantity $ds = \sqrt{1 + [f'(x)]^2}\, dx$ is called the *arc length element*. It represents the infinitesimal length of the curve at position $x$ and can be understood geometrically as the hypotenuse of a right triangle with legs $dx$ and $dy = f'(x)\,dx$: $$ds = \sqrt{dx^2 + dy^2}.$$ This interpretation carries directly into the surface area calculation that follows.

> [!NOTE] A Practical Note on Arc Length Integrals
> The integrand $\sqrt{1 + [f'(x)]^2}$ is rarely integrable in closed form. For most functions, the resulting integral requires numerical methods or a carefully chosen function whose derivative makes the expression under the radical a perfect square. When setting up arc length problems, it is always worth simplifying $1 + [f'(x)]^2$ fully before attempting to integrate, as algebraic simplification frequently reveals a perfect square that makes the integral tractable.

#### Surface Area of a Solid of Revolution

When a smooth curve $y = f(x)$ on $[a, b]$ is revolved about the $x$-axis, it sweeps out a surface rather than a solid, as illustrated in the figure. Finding the area of this surface is more subtle than finding the volume of the enclosed solid because the surface area depends on the slope of the curve, not just its height.

![(a) A smooth curve y = f(x). (b) The surface of revolution formed by rotating the curve about the x-axis. The area of th](../../resources/images/surf1.webp)

*(a) A smooth curve $y = f(x)$. (b) The surface of revolution formed by rotating the curve about the $x$-axis. The area of this surface is not simply the product of the curve’s length and the circumference it travels — the varying slope of the curve must be accounted for through the arc length element $ds$.*

To derive the surface area formula, we approximate the surface by a sequence of *frustums* — truncated cones obtained by revolving each line segment of the polygonal approximation. The figure shows a single frustum with top radius $r_2$, bottom radius $r_1$, and slant height $l$. The lateral surface area of such a frustum is $$S_{\text{frustum}} = \pi(r_1 + r_2)\,l.$$

![A frustum (truncated cone) with top radius r_2, base radius r_1, and slant height l. Its lateral surface area is pi(r_1 ](../../resources/images/surf2.webp)

*A frustum (truncated cone) with top radius $r_2$, base radius $r_1$, and slant height $l$. Its lateral surface area is $\pi(r_1 + r_2)l$. This is the basic building block from which the surface area integral is assembled.*

The figure shows how a representative frustum fits onto the curve. On the subinterval $[x_{i-1},\, x_i]$, the frustum has radii $f(x_{i-1})$ and $f(x_i)$ and slant height $\Delta s_i = \sqrt{(\Delta x)^2 + (\Delta y_i)^2}$. Taking the average radius $\bar{f} \approx f(x_i^*)$ and using the arc length element, the area of the band is approximately $$dS \approx 2\pi f(x_i^*)\,\Delta s_i.$$

![A representative frustum band on the surface of revolution. The band spans from x_{i-1} to x_i (a horizontal width of De](../../resources/images/surf3.webp)

*A representative frustum band on the surface of revolution. The band spans from $x_{i-1}$ to $x_i$ (a horizontal width of $\Delta x$), with radii $f(x_{i-1})$ and $f(x_i)$. Its lateral surface area approximates the true surface area of the corresponding strip of the surface of revolution.*

Replacing $\Delta s_i$ with the arc length element $ds = \sqrt{1 + [f'(x)]^2}\,dx$ and integrating across $[a, b]$ gives the *surface area formula* for revolution about the $x$-axis:

$$S = 2\pi \int_a^b f(x)\sqrt{1 + \bigl[f'(x)\bigr]^2}\, dx.$$

When the curve is revolved about the $y$-axis instead, the radius of each band is the horizontal distance $x$ from the axis rather than the height $f(x)$, giving $$S = 2\pi \int_a^b x\sqrt{1 + \bigl[f'(x)\bigr]^2}\, dx.$$

More generally, the factor $2\pi r$ in either formula should always be the perpendicular distance from the curve to the axis of revolution. When the curve is given as $x = g(y)$ on $[c, d]$ and revolved about the $y$-axis, the formula becomes $$S = 2\pi \int_c^d g(y)\sqrt{1 + \bigl[g'(y)\bigr]^2}\, dy.$$

#### Comparison with Volume Integrals

It is instructive to compare the structure of the arc length and surface area formulas with those for area and volume. The area between curves integrates the height of a region; the volume integrals integrate cross-sectional areas. Arc length integrates the infinitesimal segment length $ds$, which accounts for the slope of the curve through the factor $\sqrt{1 + [f'(x)]^2}$. Surface area integrates $2\pi r\, ds$, combining the circumference swept by the curve with its arc length element.

The appearance of $ds$ rather than $dx$ is what distinguishes these formulas from simpler integrals: it reflects the fact that a curved path is longer than its horizontal projection, and ignoring this factor would undercount both the arc length and the surface area.

> [!NOTE] Key Observation
> The factor $\sqrt{1 + [f'(x)]^2}$ appears in both the arc length and surface area formulas and serves the same geometric purpose in each: it corrects for the fact that a slanted curve element $ds$ is longer than its horizontal projection $dx$. A horizontal curve ($f'(x) = 0$ everywhere) reduces both formulas to their simplest cases — $L = b - a$ and $S = 2\pi \int_a^b f(x)\, dx$ — which is the formula for the lateral surface area of a cylinder. Any deviation from horizontal increases both the arc length and the surface area relative to these base cases. The factor $\sqrt{1 + [f'(x)]^2}$ is always greater than or equal to $1$, with equality only when the curve is flat.

### Worked Examples

> [!QUESTION]
> Find the arc length of the curve $f(x) = \dfrac{2}{3}x^{3/2}$ on $[0,\,1]$.

> [!SOLUTION]
> Differentiating, $f'(x) = x^{1/2}$, so $[f'(x)]^2 = x$. Substituting into the equation, $$L = \int_0^1 \sqrt{1 + x}\, dx.$$ Let $u = 1 + x$, so $du = dx$. When $x = 0$, $u = 1$; when $x = 1$, $u = 2$. $$L = \int_1^2 u^{1/2}\, du = \left[\frac{2}{3}u^{3/2}\right]_1^2 = \frac{2}{3}\left(2^{3/2} - 1\right) = \frac{2}{3}\left(2\sqrt{2} - 1\right) \text{ units}.$$

> [!QUESTION]
> Find the arc length of $f(x) = \dfrac{x^2}{2} - \dfrac{\ln x}{4}$ on $[1,\,2]$.

> [!SOLUTION]
> Differentiating, $f'(x) = x - \dfrac{1}{4x}$. Squaring, $$[f'(x)]^2 = x^2 - \frac{1}{2} + \frac{1}{16x^2}.$$ Adding $1$, $$1 + [f'(x)]^2 = x^2 + \frac{1}{2} + \frac{1}{16x^2} = \left(x + \frac{1}{4x}\right)^2.$$ The expression under the radical is a perfect square, so $$\sqrt{1 + [f'(x)]^2} = x + \frac{1}{4x}.$$ Applying the equation, $$L = \int_1^2 \left(x + \frac{1}{4x}\right) dx = \left[\frac{x^2}{2} + \frac{\ln x}{4}\right]_1^2 = \left(2 + \frac{\ln 2}{4}\right) - \frac{1}{2} = \frac{3}{2} + \frac{\ln 2}{4} \text{ units}.$$

> [!QUESTION]
> Find the arc length of $f(x) = \dfrac{1}{6}x^3 + \dfrac{1}{2x}$ on $[1,\,3]$.

> [!SOLUTION]
> Differentiating, $f'(x) = \dfrac{x^2}{2} - \dfrac{1}{2x^2}$. Squaring, $$[f'(x)]^2 = \frac{x^4}{4} - \frac{1}{2} + \frac{1}{4x^4}.$$ Adding $1$, $$1 + [f'(x)]^2 = \frac{x^4}{4} + \frac{1}{2} + \frac{1}{4x^4} = \left(\frac{x^2}{2} + \frac{1}{2x^2}\right)^2.$$ Therefore, $$L = \int_1^3 \left(\frac{x^2}{2} + \frac{1}{2x^2}\right) dx = \left[\frac{x^3}{6} - \frac{1}{2x}\right]_1^3 = \left(9 - \frac{1}{6} - \frac{1}{6} + \frac{1}{2}\right) = \frac{14}{3} \text{ units}.$$

> [!QUESTION]
> Find the arc length of the curve $g(y) = \dfrac{y^3}{3} + \dfrac{1}{4y}$ on $[1,\,2]$, where the curve is expressed as a function of $y$.

> [!SOLUTION]
> Since the curve is given as $x = g(y)$, we use the $y$-form of the arc length formula. Differentiating, $g'(y) = y^2 - \dfrac{1}{4y^2}$. Squaring, $$[g'(y)]^2 = y^4 - \frac{1}{2} + \frac{1}{16y^4}.$$ Adding $1$, $$1 + [g'(y)]^2 = \left(y^2 + \frac{1}{4y^2}\right)^2.$$ Therefore, $$L = \int_1^2 \left(y^2 + \frac{1}{4y^2}\right) dy = \left[\frac{y^3}{3} - \frac{1}{4y}\right]_1^2 = \left(\frac{8}{3} - \frac{1}{8}\right) - \left(\frac{1}{3} - \frac{1}{4}\right) = \frac{123}{24} = \frac{41}{8} \text{ units}.$$

> [!QUESTION]
> Find the arc length of $f(x) = \ln(\sin x)$ on $\left[\dfrac{\pi}{4},\, \dfrac{\pi}{2}\right]$.

> [!SOLUTION]
> Differentiating, $f'(x) = \dfrac{\cos x}{\sin x} = \cot x$. Squaring, $$[f'(x)]^2 = \cot^2 x.$$ Adding $1$ and using the identity $1 + \cot^2 x = \csc^2 x$, $$\sqrt{1 + \cot^2 x} = \sqrt{\csc^2 x} = |\csc x| = \csc x$$ since $\csc x > 0$ on $\left[\dfrac{\pi}{4}, \dfrac{\pi}{2}\right]$. Therefore, $$L = \int_{\pi/4}^{\pi/2} \csc x\, dx = \Bigl[-\ln|\csc x + \cot x|\Bigr]_{\pi/4}^{\pi/2}.$$ Evaluating: at $x = \pi/2$, $\csc x + \cot x = 1 + 0 = 1$; at $x = \pi/4$, $\csc x + \cot x = \sqrt{2} + 1$. Therefore, $$L = -\ln(1) + \ln(\sqrt{2} + 1) = \ln(\sqrt{2} + 1) \text{ units}.$$

> [!QUESTION]
> Find the surface area of the solid formed by revolving $f(x) = \sqrt{x}$ on $[0,\,4]$ about the $x$-axis.

> [!SOLUTION]
> ![(a) The curve f(x) = sqrt{x} on 0,,4 with representative radii shown at x = 1 and x = 4. (b) The surface of revolution f](../../resources/images/surf-ex1.webp)
>
> *(a) The curve $f(x) = \sqrt{x}$ on $[0,\,4]$ with representative radii shown at $x = 1$ and $x = 4$. (b) The surface of revolution formed by rotating the curve about the $x$-axis. The surface widens as $x$ increases, reflecting the growing radius $\sqrt{x}$.*
>
> Differentiating, $f'(x) = \dfrac{1}{2\sqrt{x}}$, so $[f'(x)]^2 = \dfrac{1}{4x}$. Applying the equation, $$S = 2\pi \int_0^4 \sqrt{x}\,\sqrt{1 + \frac{1}{4x}}\, dx = 2\pi \int_0^4 \sqrt{x + \frac{1}{4}}\, dx.$$ Let $u = x + \dfrac{1}{4}$, so $du = dx$. When $x = 0$, $u = \dfrac{1}{4}$; when $x = 4$, $u = \dfrac{17}{4}$. $$S = 2\pi \int_{1/4}^{17/4} u^{1/2}\, du = 2\pi \left[\frac{2}{3}u^{3/2}\right]_{1/4}^{17/4} = \frac{4\pi}{3}\left[\left(\frac{17}{4}\right)^{3/2} - \left(\frac{1}{4}\right)^{3/2}\right].$$ Simplifying, $$\left(\frac{17}{4}\right)^{3/2} = \frac{17\sqrt{17}}{8}, \qquad \left(\frac{1}{4}\right)^{3/2} = \frac{1}{8}.$$ Therefore, $$S = \frac{4\pi}{3} \cdot \frac{17\sqrt{17} - 1}{8} = \frac{\pi(17\sqrt{17}-1)}{6} \text{ units}^2.$$

> [!QUESTION]
> Find the surface area of the solid formed by revolving $g(y) = \dfrac{1}{3}y^3$ on $[0,\,2]$ about the $y$-axis.

> [!SOLUTION]
> ![(a) The curve x = g(y) = frac{1}{3}y^3 on 0,,2, expressed as a function of y. (b) The surface of revolution formed by ro](../../resources/images/surf-ex2.webp)
>
> *(a) The curve $x = g(y) = \frac{1}{3}y^3$ on $[0,\,2]$, expressed as a function of $y$. (b) The surface of revolution formed by rotating the curve about the $y$-axis. The surface flares outward rapidly as $y$ increases, reflecting the cubic growth of the radius $\frac{1}{3}y^3$.*
>
> Since the curve is given as $x = g(y)$ and is revolved about the $y$-axis, the radius of each band at height $y$ is $g(y) = \dfrac{1}{3}y^3$. Differentiating, $g'(y) = y^2$, so $[g'(y)]^2 = y^4$. The surface area formula with integration in $y$ gives $$S = 2\pi \int_0^2 \frac{y^3}{3}\,\sqrt{1 + y^4}\, dy.$$ Let $u = 1 + y^4$, so $du = 4y^3\, dy$, giving $y^3\, dy = \dfrac{du}{4}$. When $y = 0$, $u = 1$; when $y = 2$, $u = 17$. $$S = 2\pi \int_1^{17} \frac{1}{3} \cdot \sqrt{u} \cdot \frac{du}{4} = \frac{\pi}{6} \int_1^{17} u^{1/2}\, du = \frac{\pi}{6}\left[\frac{2}{3}u^{3/2}\right]_1^{17} = \frac{\pi}{9}\left(17^{3/2} - 1\right) \text{ units}^2.$$

> [!QUESTION]
> Find the surface area of the solid formed by revolving $f(x) = \sqrt{4 - x^2}$ on $[-1,\,1]$ about the $x$-axis.

> [!SOLUTION]
> The curve $y = \sqrt{4 - x^2}$ is the upper semicircle of radius $2$ centred at the origin. Hence, the resulting surface of revolution is a spherical band (a zone of a sphere of radius $2$). Differentiating, $$f'(x) = \frac{-x}{\sqrt{4-x^2}}, \qquad [f'(x)]^2 = \frac{x^2}{4-x^2}.$$ Adding $1$, $$1 + [f'(x)]^2 = \frac{4-x^2 + x^2}{4-x^2} = \frac{4}{4-x^2}.$$ Therefore, $$\sqrt{1 + [f'(x)]^2} = \frac{2}{\sqrt{4-x^2}}.$$ Applying the equation, $$S = 2\pi \int_{-1}^{1} \sqrt{4-x^2} \cdot \frac{2}{\sqrt{4-x^2}}\, dx = 2\pi \int_{-1}^{1} 2\, dx = 4\pi \bigl[x\bigr]_{-1}^{1} = 4\pi (2) = 8\pi \text{ units}^2.$$ This result matches the formula for the area of a spherical zone, $S = 2\pi R h$, where $R = 2$ is the radius and $h = 2$ is the height of the zone.

> [!QUESTION]
> Find the surface area of the solid formed by revolving $f(x) = x^3$ on $[0,\,1]$ about the $y$-axis.

> [!SOLUTION]
> The axis of revolution is the $y$-axis, so the radius of each band at position $x$ is the horizontal distance $x$ from the axis, not the height $f(x)$. Differentiating, $f'(x) = 3x^2$, so $[f'(x)]^2 = 9x^4$. Applying the $y$-axis surface area formula, $$S = 2\pi \int_0^1 x\,\sqrt{1 + 9x^4}\, dx.$$ Let $u = 1 + 9x^4$, so $du = 36x^3\, dx$. This substitution does not simplify cleanly because the integrand contains $x\, dx$, not $x^3\, dx$. We instead proceed numerically or note that a substitution $u = 9x^4$ also fails. Keeping the exact integral and evaluating, $$S = 2\pi \int_0^1 x\sqrt{1+9x^4}\, dx.$$ Using the substitution $u = 1 + 9x^4$, $du = 36x^3\,dx$ does not directly apply. We evaluate the integral by noting $x\,dx = \dfrac{1}{2}d(x^2)$. Let $w = x^2$, so $dw = 2x\,dx$ and $x^4 = w^2$: $$S = 2\pi \int_0^1 \frac{\sqrt{1+9w^2}}{2}\, dw = \pi \int_0^1 \sqrt{1+9w^2}\, dw.$$ Using the standard integral $\displaystyle\int \sqrt{1+a^2w^2}\, dw =
> \dfrac{w\sqrt{1+a^2w^2}}{2} + \dfrac{\sinh^{-1}(aw)}{2a} + C$ with $a = 3$, $$S = \pi\left[\frac{w\sqrt{1+9w^2}}{2} + \frac{\sinh^{-1}(3w)}{6}\right]_0^1 = \pi\left(\frac{\sqrt{10}}{2} + \frac{\sinh^{-1}3}{6}\right) \text{ units}^2.$$

> [!QUESTION]
> Find the surface area of the solid formed by revolving $f(x) = \dfrac{1}{3}x^3 + \dfrac{1}{4x}$ on $[1,\,2]$ about the $x$-axis.

> [!SOLUTION]
> Differentiating, $f'(x) = x^2 - \dfrac{1}{4x^2}$. Squaring, $$[f'(x)]^2 = x^4 - \frac{1}{2} + \frac{1}{16x^4}.$$ Adding $1$, $$1 + [f'(x)]^2 = x^4 + \frac{1}{2} + \frac{1}{16x^4} = \left(x^2 + \frac{1}{4x^2}\right)^2.$$ Therefore $\sqrt{1 + [f'(x)]^2} = x^2 + \dfrac{1}{4x^2}$. Applying equation the equation, $$S = 2\pi \int_1^2 \left(\frac{x^3}{3} + \frac{1}{4x}\right)\left(x^2 + \frac{1}{4x^2}\right) dx.$$ Expanding the product, $$\left(\frac{x^3}{3} + \frac{1}{4x}\right)\left(x^2 + \frac{1}{4x^2}\right) = \frac{x^5}{3} + \frac{x}{12} + \frac{x}{4} + \frac{1}{16x^3} = \frac{x^5}{3} + \frac{x}{3} + \frac{1}{16x^3}.$$ Integrating, $$\begin{aligned} S &= 2\pi \int_1^2 \left(\frac{x^5}{3} + \frac{x}{3} + \frac{1}{16x^3}\right) dx \\ &= 2\pi \left[\frac{x^6}{18} + \frac{x^2}{6} - \frac{1}{32x^2}\right]_1^2 \\ &= 2\pi \left[\left(\frac{64}{18} + \frac{4}{6} - \frac{1}{128}\right) - \left(\frac{1}{18} + \frac{1}{6} - \frac{1}{32}\right)\right] \\ &= 2\pi \left[\frac{63}{18} + \frac{3}{6} - \frac{1}{128} + \frac{1}{32}\right] \\ &= 2\pi \left[\frac{7}{2} + \frac{1}{2} + \frac{3}{128}\right] \\ &= 2\pi \cdot \frac{515}{128} = \frac{515\pi}{64} \text{ units}^2. \end{aligned}$$

## Summary

This concludes the Applications chapter. In this chapter, we looked at a combined study of the applications of differentiation and integration. The methods provided in this chapter are essential for a broader study in calculus including, but not limited to, Multivariable Calculus. These applications, like Related Rates, can also be essential in physics and science as a whole. From here, practice by working through the review exercises that follow.

## Chapter Review

Exercises 1 to 8: find the equation of the tangent line to each curve at the given point.

1.  $f(x) = x^2 - 4x + 1$ at $x = 3$

2.  $f(x) = x^3 + 2x$ at $x = -1$

3.  $f(x) = \sqrt{x}$ at $x = 9$

4.  $f(x) = \dfrac{1}{x}$ at $x = 2$

5.  $y = e^x$ at $x = 1$

6.  $y = \ln x$ at $x = e$

7.  $y = \sin x$ at $x = \dfrac{\pi}{6}$

8.  $y = \cos 2x$ at $x = \dfrac{\pi}{4}$

[//]: # (separator)

9.  Find all points on the curve $y = x^3 - 3x$ where the tangent line is horizontal.

10. Find all points on the curve $y = x^4 - 8x^2 + 3$ where the tangent line has gradient $0$. Verify your answers by sketching the curve.

11. At what point(s) on the parabola $y = x^2 - 6x + 5$ does the tangent line have gradient $4$? Find the equation of the tangent line at each such point.

12. The curve $y = ax^2 + bx + c$ passes through the point $(1, 3)$ and has a tangent line with equation $y = 5x - 2$ at that point. Determine the values of $a$, $b$, and $c$ given that $a \neq 0$.

13. Find the equation of the tangent line to $y = \dfrac{x^2 - 1}{x^2 + 1}$ at the point where $x = 1$.

14. Find the value(s) of $x$ at which the tangent line to $f(x) = x^3 - 6x^2 + 9x + 1$ is parallel to the line $y = 3x - 7$.

15. Show that the tangent lines to the curve $y = x^3$ at the points where $x = 1$ and $x = -1$ are parallel to each other. Are they the same line?

16. A curve is defined by $f(x) = 2x^3 - 5x^2 + x - 3$. Find all values of $x$ where the tangent gradient equals $-4$.

Exercises 17 to 22: find the equations of the normal lines to each curve at the given point.

17. $y = x^2 + 3x$ at $x = 1$

18. $y = x^3 - x$ at $x = 2$

19. $y = \sqrt{2x + 1}$ at $x = 4$

20. $y = e^{3x}$ at $x = 0$

21. $y = \cos x$ at $x = \dfrac{\pi}{3}$

22. $f(x) = \ln(2x)$ at $x = \dfrac{1}{2}$

[//]: # (separator)

23. For the curve $y = x^2 - 4x$, find the equations of both the tangent and normal lines at the point $(3,\,-3)$.

24. Show that the normal line to $y = x^2$ at the point $(a,\, a^2)$ has equation $$y = -\frac{1}{2a}x + a^2 + \frac{1}{2}, \qquad a \neq 0.$$

25. The normal line to the curve $y = \sqrt{x}$ at the point $(4, 2)$ meets the $x$-axis at point $P$. Find the coordinates of $P$.

26. At what point on the curve $y = x^3$ is the normal line parallel to the line $x + 3y = 6$?

27. The tangent line to $y = f(x)$ at the point $(2, 5)$ has equation $y = 3x - 1$.

    1)  What is the gradient of the normal line at that point?

    2)  Write the equation of the normal line.

28. For the curve $y = \sin x$ on $0 < x < 2\pi$, find all points where the normal line is vertical. Explain your reasoning.

29. The normal line to the curve $y = x^2 - 2x + 1$ at the point $(3, 4)$ intersects the curve again at a second point. Find the coordinates of that second intersection.

30. The curve $y = ax^3 + bx$ has a tangent line of gradient $3$ at the origin and a normal line at $x = 1$ that passes through the point $\left(1,\, -\tfrac{1}{4}\right)$. Find $a$ and $b$.

[//]: # (separator)

31. The radius of a circle is increasing at a rate of $4$ cm/s.

    1)  At what rate is the area increasing when the radius is $7$ cm?

    2)  At what rate is the circumference increasing?

32. The side of a square is increasing at a rate of $3$ m/s. How fast is the area increasing when the side length is $10$ m?

33. Air is being pumped into a spherical balloon at a rate of $100$ cm$^3$/s. At what rate is the radius of the balloon increasing when the radius is $5$ cm?

34. A ladder $13$ ft long rests against a vertical wall. If the bottom of the ladder slides away from the wall at $2$ ft/s, how fast is the top of the ladder sliding down the wall when the bottom is $5$ ft from the wall?

35. Water drains from a conical tank (vertex down) of height $10$ m and top radius $4$ m at a rate of $2$ m$^3$/min. Find the rate at which the water level is falling when the water depth is $6$ m.

36. A particle moves along the curve $y = \sqrt{1 + x^3}$. As it passes through the point $(2, 3)$, the $x$-coordinate is increasing at $3$ cm/s. How fast is the $y$-coordinate changing at that instant?

37. Two cars start from the same point. One car travels south at $60$ km/h, and the other travels west at $25$ km/h. At what rate is the distance between the cars increasing after $2$ hours?

38. A street light is mounted at the top of a $15$-ft-tall pole. A $ 6$-ft-tall man walks away from the pole at $5$ ft/s along a straight path.

    1)  How fast is the tip of his shadow moving when he is $40$ ft from the pole?

    2)  How fast is the length of his shadow increasing?

39. Gravel is dumped from a conveyor belt at $30$ ft$^3$/min and forms a conical pile whose base diameter always equals its height. How fast is the height increasing when the pile is $10$ ft high?

40. A water trough is $10$ m long and has a cross-section in the shape of an isosceles trapezoid that is $30$ cm wide at the bottom, $80$ cm wide at the top, and $50$ cm deep. If the trough is being filled with water at $0.2$ m$^3$/min, how fast is the water level rising when the depth is $30$ cm?

41. A kite flies at a fixed height of $150$ ft. It moves horizontally and directly away from the person holding the string. When $250$ ft of string has been paid out, the kite is moving at $10$ ft/s. At what rate is string being paid out at that instant?

42. A boat is pulled toward a dock by a rope attached to the bow at water level passing through a ring on the dock $3$ m above the water. If the rope is being hauled in at $1$ m/s, how fast is the boat approaching the dock when $5$ m of rope remain between the bow and the ring?

43. The volume of a cube is increasing at $12$ cm$^3$/s. How fast is the surface area increasing when the edge length is $8$ cm?

44. A weather balloon rises vertically from the ground. An observer stands $200$ m from the launch point. When the balloon is $300$ m high and rising at $5$ m/s:

    1)  At what rate is the distance between the observer and the balloon changing?

    2)  At what rate is the angle of elevation from the observer to the balloon increasing?

45. A baseball diamond is a square with side $90$ ft. A batter runs toward first base at $24$ ft/s. At what rate is his distance from second base decreasing when he is $30$ ft from first base?

Exercises 46 to 51: determine the intervals on which each function is increasing and the intervals on which it is decreasing.

46. $f(x) = x^2 - 6x + 5$

47. $f(x) = x^3 - 12x + 1$

48. $f(x) = 2x^3 - 3x^2 - 36x + 7$

49. $f(x) = x^4 - 8x^2 + 3$

50. $f(x) = xe^{-x}$

51. $f(x) = x^2 \ln x, \quad x > 0$

[//]: # (separator)

52. Show that $f(x) = x^3 + 3x - 2$ is increasing on all of $\mathbb{R}$.

53. Find the values of $a$ and $b$ such that $f(x) = ax^2 + bx + 5$ is increasing on the interval $(-\infty, 3)$ and decreasing on $(3, \infty)$.

54. Determine all intervals on which $f(x) = \dfrac{x}{x^2 + 1}$ is increasing.

55. Given $f'(x) = (x-1)^2(x+2)$, determine the intervals on which $f$ is increasing and decreasing without finding $f(x)$ explicitly.

Exercises 56 to 61: find all critical points of each function.

56. $f(x) = 4x^4 - 16x^2 + 17$

57. $f(x) = 3x^4 + 12x$

58. $f(x) = \dfrac{x + 1}{x^2 + 3}$

59. $f(x) = \dfrac{x^2}{x^3 + 8}$

60. $f(x) = \sqrt[3]{x^2 - 25}$

61. $f(x) = x^2(x - 1)^{2/3}$

[//]: # (separator)

62. $f(x) = |\sin x|$

63. $f(x) = \sin|x|$

64. The function $f(x) = x^3 + ax^2 + bx - 4$ has a critical point at $x = 1$ where $f(1) = -2$. Find the values of $a$ and $b$.

65. Show that $f(x) = e^x - x$ has exactly one critical point and determine its nature.

Exercises 66 to 71: Find the absolute maximum and absolute minimum values of each function on the given interval.

66. $f(x) = x^3 - 6x^2 + 1$ on $[-1, 5]$

67. $f(x) = 2x^3 - 3x^2 - 12x$ on $[-2, 3]$

68. $f(x) = x^4 - 4x^3$ on $[0, 4]$

69. $f(x) = \dfrac{x}{x^2 + 1}$ on $[0, 3]$

70. $f(x) = \ln(x^2 + 1)$ on $[-2, 2]$

71. $f(x) = xe^{-x}$ on $[-1, 3]$

[//]: # (separator)

72. A continuous function $f$ is defined on $[-3, 5]$. Its derivative satisfies $f'(x) < 0$ on $(-3, 1)$ and $f'(x) > 0$ on $(1, 5)$, with $f(-3) = 2$, $f(1) = -4$, and $f(5) = 6$. Identify the absolute maximum and minimum of $f$ on $[-3, 5]$.

73. Find the absolute extrema of $f(x) = \cos^2 x - \sin x$ on $\left[0, \tfrac{3\pi}{2}\right]$.

74. Determine the value of $k$ such that $f(x) = x^2 + \dfrac{k}{x}$ has an absolute minimum of $12$ on $(0, \infty)$.

75. The function $f(x) = ax^3 + bx^2$ has a local maximum value of $4$ at $x = 1$. Find $a$ and $b$, and determine the local minimum.

Exercises 76 to 81: Use the first derivative test to classify each critical point of the given function as a local maximum, local minimum, or neither.

76. $f(x) = x^2 - 4x + 3$

77. $f(x) = x^3 - 3x^2 - 9x + 2$

78. $f(x) = x^4 - 4x^3 + 4x^2$

79. $h(t) = 50 + 40t^3 - 5t^4 - 4t^5$

80. $f(x) = \dfrac{x + 3}{\sqrt{x - 2}}$

81. $f(x) = x^{2/3}(x - 4)$

[//]: # (separator)

82. Given $f'(x) = x^2(x-3)^3(x+1)$, determine the nature of each critical point of $f$ without computing $f(x)$ explicitly.

83. The graph of $f'$ is shown below. Assuming $f$ is continuous everywhere, identify all local extrema of $f$ and state whether each is a local maximum or local minimum. $$f'(x) = (x + 2)(x - 1)(x - 4)$$

84. Find all local extrema of $f(x) = |x^2 - 4|$ using the first derivative test. Account carefully for points where $f'$ does not exist.

85. Suppose $f'(c) = 0$ and $f'$ does not change sign at $x = c$. Construct an explicit example to illustrate that $c$ need not be a local extremum of $f$.

Exercises 86 to 91: determine the intervals on which each function is concave up and concave down, and find all points of inflexion.

86. $f(x) = 1 + 8x - 3x^2$

87. $f(x) = x^4 - 12x^3$

88. $f(x) = \sin 2x$, $0 < x < \pi$

89. $f(x) = x^2 e^x$

90. $\displaystyle f(x) = \frac{10x^3 - 3}{3x^2 - 5x + 8}$

91. $\displaystyle f(x) = \frac{x^3 - 1}{x^2 + 1}$

[//]: # (separator)

92. Find a cubic polynomial $f(x) = ax^3 + bx^2 + cx + d$ that has a point of inflection at $(1, 2)$ and passes through the origin with gradient $3$.

93. Show that $f(x) = x^4$ has $f''(0) = 0$ but no point of inflection at $x = 0$. Explain why this does not contradict the definition of a point of inflexion.

94. Determine all values of $x$ where $f(x) = \sin x + \cos x$ is concave down on $[0, 2\pi]$.

95. For $f(x) = xe^{-x^2}$, find all points of inflexion and state the concavity on each interval between them.

Exercises 96 to 101: Use the second derivative test to classify each critical point of the given function as a local maximum, local minimum, or state that the test is inconclusive.

96. $f(x) = x^3 - 6x^2 + 9x + 1$

97. $f(x) = 2x^3 + 3x^2 - 12x + 1$

98. $f(x) = x^4 - 4x^2$

99. $f(x) = \sin x - \cos x$, $0 \leq x \leq 2\pi$

100. $f(x) = x\ln x$, $x > 0$

101. $f(x) = x^2 e^{-x}$

[//]: # (separator)

102. A function $f$ satisfies $f'(c) = 0$ and $f''(c) = 0$. Give two distinct examples — one where $c$ is a local extremum and one where it is not — to show that the second derivative test is genuinely inconclusive in this case.

103. Suppose $(-1,\, 3)$ is a critical point for $f(x) = mx^3 + 3x^2 - 6x - 2$. Find $m$ and classify the critical point using the second derivative test.

104. For $f(x) = x^4 - ax^2 + b$, find the values of $a$ and $b$ such that $f$ has a local maximum of $5$ at $x = 0$ and local minima at $x = \pm 2$.

105. Determine all values of $k$ such that $f(x) = kx^3 - 9x^2 + 12x + 4$ has a local minimum at $x = 2$.

Exercises 106 to 111: identify all vertical, horizontal, and oblique asymptotes of each function.

106. $\displaystyle f(x) = \frac{\cos x}{2 - \cos x}$

107. $\displaystyle f(x) = \frac{\sin x}{x}$

108. $\displaystyle f(x) = \frac{x^2 - 1}{x^2 + x - 6}$

109. $\displaystyle f(x) = \frac{x^3 - 1}{x^2 - 4}$

110. $\displaystyle f(x) = \frac{\sqrt{4x^2 + 1}}{x - 3}$

111. $\displaystyle f(x) = \frac{x^3}{x^2 + 2x - 8}$

[//]: # (separator)

112. Show that $y = 2x - 1$ is an oblique asymptote to $f(x) = \dfrac{2x^3 - x^2 + x + 1}{x^2 + 1}$ by computing $\displaystyle\lim_{x \to \pm\infty}\bigl[f(x) - (2x - 1)\bigr]$.

113. Find all asymptotes of $\displaystyle f(x) = \frac{x^2 + 3x - 4}{x - 1}$ and determine whether the graph crosses any of its asymptotes.

114. Determine the horizontal asymptote(s) of $\displaystyle f(x) = \frac{3x - \sqrt{9x^2 + 1}}{x + 2}$, noting that the asymptote may differ as $x \to +\infty$ and $x \to -\infty$.

115. A rational function $f(x) = \dfrac{p(x)}{q(x)}$ has a vertical asymptote at $x = 2$, a horizontal asymptote at $y = 0$, and satisfies $f(0) = 1$. Write down a possible expression for $f(x)$ and verify your answer.

Exercises 116 to 125: use the full curve-sketching procedure (domain, intercepts, symmetry, asymptotes, monotonicity, local extrema, concavity, and inflexion points) to sketch the graph of each function.

116. $f(x) = x^3 - 3x^2 - 9x + 2$

117. $f(x) = x^4 - 4x^3 + 4x^2$

118. $f(x) = x + \dfrac{1}{x}$

119. $\displaystyle f(x) = \frac{x^2}{x^2 - 4}$

120. $\displaystyle f(x) = \frac{x^2 - 1}{x^2 + 1}$

121. $f(x) = xe^{-x}$

122. $f(x) = x^2 - \ln x, \quad x > 0$

123. $f(x) = \ln\!\left(\dfrac{1}{1 + x^2}\right)$

124. $f(x) = 2\cos x - \cos 2x$, $0 \leq x \leq 2\pi$

125. $f(x) = x^{2/3}(6 - x)^{1/3}$

[//]: # (separator)

126. For $f(x) = x^3(x-4)^2$, carry out the full curve-sketching analysis. In particular, determine all local extrema, inflexion points, and end behaviour, and confirm your conclusions by producing a clearly labelled sketch.

127. Sketch the graph of a continuous function $f$ that satisfies *all* of the following:

     1)  $f(0) = 1$ and $f(2) = 4$

     2)  $f'(x) > 0$ on $(-\infty, 2)$ and $f'(x) < 0$ on $(2, \infty)$

     3)  $f''(x) < 0$ on $(-\infty, 0)$ and $f''(x) > 0$ on $(0, \infty)$

     4)  $\displaystyle\lim_{x \to \pm\infty} f(x) = 0$

Exercises 127 to 134: identify the indeterminate form (if any) produced by direct substitution in each limit. Do *not* evaluate the limit.

127. $\displaystyle\lim_{x \to 1} \frac{x^2 - 1}{x - 1}$

128. $\displaystyle\lim_{x \to \infty} \frac{x^3 + 1}{2x^3 - x}$

129. $\displaystyle\lim_{x \to 0^+} x\ln x$

130. $\displaystyle\lim_{x \to \infty} \left(\sqrt{x^2 + x} - x\right)$

131. $\displaystyle\lim_{x \to 0^+} x^x$

132. $\displaystyle\lim_{x \to \infty} \left(1 + \frac{1}{x}\right)^x$

133. $\displaystyle\lim_{x \to 0} \frac{\sin x}{x^2 + 1}$

134. $\displaystyle\lim_{x \to \infty} x^{1/x}$

[//]: # (separator)

135. Explain why $\dfrac{1}{0}$ is not an indeterminate form, whereas $\dfrac{0}{0}$ is. Support your answer with two examples of $\dfrac{0}{0}$ limits that yield different finite values.

136. For each expression below, determine whether it is indeterminate. If it is not, state its value.

     1)  $\dfrac{0}{\infty}$

     2)  $\dfrac{\infty}{\infty}$

     3)  $0^{\infty}$

     4)  $\infty^{\infty}$

     5)  $(-1)^{\infty}$

     6)  $1^{\infty}$

Exercises 137 to 148: use l’Hôpital’s Rule to evaluate each limit. Verify the indeterminate form before applying the rule.

137. $\displaystyle\lim_{x \to 3} \frac{x^2 - 9}{x - 3}$

138. $\displaystyle\lim_{x \to 1} \frac{x^3 - 3x + 2}{x^3 - x^2 - x + 1}$

139. $\displaystyle\lim_{x \to 0} \frac{e^{3x} - 1}{x}$

140. $\displaystyle\lim_{x \to 0} \frac{1 - \cos 4x}{x^2}$

141. $\displaystyle\lim_{x \to 0} \frac{\tan x - x}{x^3}$

142. $\displaystyle\lim_{x \to \pi/2} \frac{1 - \sin x}{\cos^2 x}$

143. $\displaystyle\lim_{x \to \infty} \frac{x^5}{e^x}$

144. $\displaystyle\lim_{x \to \infty} \frac{\ln x}{\sqrt{x}}$

145. $\displaystyle\lim_{x \to \infty} \frac{x^2 + 3x}{5x^2 - 1}$

146. $\displaystyle\lim_{x \to 0} \frac{e^x - 1 - x}{x^2}$

147. $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{\sin 3x}$

148. $\displaystyle\lim_{x \to -\infty} \frac{\ln|x|}{x^2}$

[//]: # (separator)

149. Apply l’Hôpital’s Rule as many times as necessary to evaluate $$\lim_{x \to 0} \frac{e^x - 1 - x - \tfrac{1}{2}x^2}{x^3}.$$

150. Show that $\displaystyle\lim_{x \to \infty} \frac{x^n}{e^x} = 0$ for every positive integer $n$ by applying l’Hôpital’s Rule $n$ times.

151. Evaluate $\displaystyle\lim_{x \to 0} \frac{\cos mx - \cos nx}{x^2}$, where $m$ and $n$ are constants.

Exercises 152 to 159: each limit produces the indeterminate form $0 \cdot \infty$. Rewrite the expression as a quotient and apply l’Hôpital’s Rule.

152. $\displaystyle\lim_{x \to 0^+} x \ln x$

153. $\displaystyle\lim_{x \to \infty} x e^{-x}$

154. $\displaystyle\lim_{x \to 0^+} \sqrt{x}\,\ln x$

155. $\displaystyle\lim_{x \to \infty} x^2 e^{-x^2}$

156. $\displaystyle\lim_{x \to \infty} x\sin\!\left(\frac{1}{x}\right)$

157. $\displaystyle\lim_{x \to 0^+} \sin x \cdot \ln(\sin x)$

158. $\displaystyle\lim_{x \to \pi^-}(\pi - x)\tan\!\left(\frac{x}{2}\right)$

159. $\displaystyle\lim_{t \to \infty} t\ln\!\left(1 + \frac{3}{t}\right)$

[//]: # (separator)

160. For the limit $\displaystyle\lim_{x \to 0^+} x^2\ln(4x^2)$, demonstrate that writing the product as $\dfrac{\ln(4x^2)}{1/x^2}$ and writing it as $\dfrac{x^2}{1/\ln(4x^2)}$ lead to the same answer, but that one arrangement is significantly more efficient.

161. Evaluate $\displaystyle\lim_{x \to 0^+} (e^x - 1)\ln x$.

Exercises 162 to 169: each limit produces the indeterminate form $\infty - \infty$. Combine or rationalise as appropriate, then apply l’Hôpital’s Rule.

162. $\displaystyle\lim_{x \to 0}\left(\frac{1}{\sin x} - \frac{1}{x}\right)$

163. $\displaystyle\lim_{x \to 1}\left(\frac{1}{\ln x} - \frac{1}{x - 1}\right)$

164. $\displaystyle\lim_{x \to 0^+}\left(\frac{1}{x} - \cot x\right)$

165. $\displaystyle\lim_{x \to \infty}\left(\sqrt{x^2 + x} - x\right)$

166. $\displaystyle\lim_{x \to \infty}\left(\sqrt{x^2 + 4x} - \sqrt{x^2 - 2x}\right)$

167. $\displaystyle\lim_{x \to 0^+}\left(\frac{1}{x^2} - \frac{\cos x}{\sin^2 x}\right)$

168. $\displaystyle\lim_{x \to 1^+}\left(\frac{x}{x-1} - \frac{1}{\ln x}\right)$

169. $\displaystyle\lim_{x \to 0}\left(\csc x - \frac{1}{x}\right)$

[//]: # (separator)

170. Show that $\displaystyle\lim_{x \to \infty}\left(\sqrt{x^2 + bx} - x\right) = \dfrac{b}{2}$ for any constant $b$.

171. Evaluate $\displaystyle\lim_{x \to 0}\left(\dfrac{1}{x^2} - \dfrac{1}{\sin^2 x}\right)$ by first writing it as a single fraction over a common denominator.

Exercises 172 to 181: each limit involves an exponential indeterminate form. Take the natural logarithm, evaluate the resulting limit using l’Hôpital’s Rule, and exponentiate to recover the answer.

172. $\displaystyle\lim_{x \to 0^+} x^x$

173. $\displaystyle\lim_{x \to 0^+} x^{\sin x}$

174. $\displaystyle\lim_{x \to \infty} x^{1/x}$

175. $\displaystyle\lim_{x \to 0} (1 + 3x)^{1/(2x)}$

176. $\displaystyle\lim_{y \to 0^+} (\cos 2y)^{1/y^2}$

177. $\displaystyle\lim_{x \to 0^+} (\tan x)^x$

178. $\displaystyle\lim_{x \to \infty} \left(1 + \frac{a}{x}\right)^x$

179. $\displaystyle\lim_{x \to 0^+} \left(\frac{1}{x}\right)^{\!\sin x}$

180. $\displaystyle\lim_{x \to 1^+} x^{1/(x-1)}$

181. $\displaystyle\lim_{x \to \infty}(e^x + x)^{1/x}$

[//]: # (separator)

182. Verify that $\displaystyle\lim_{x \to \infty}\left(\frac{a^{1/x} + b^{1/x}}{2}\right)^{\!x} = \sqrt{ab}$ for $a, b > 0$ by carrying out the full l’Hôpital’s Rule argument.

183. Let $f(x) = (1 + kx)^{1/x}$.

     1)  Evaluate $\displaystyle\lim_{x \to 0} f(x)$.

     2)  Find the value of $k$ such that $\displaystyle\lim_{x \to 0}(1 + kx)^{1/x} = e^3$.

184. Show that $\displaystyle\lim_{x \to 0^+} x^{x^2} = 1$ and $\displaystyle\lim_{x \to 0^+} x^{1/\ln x} = e$.

185. A student claims that $\displaystyle\lim_{x \to \infty}\left(1 + \frac{1}{x}\right)^{x^2} = e$ on the grounds that $\left(1 + \frac{1}{x}\right)^x \to e$ and the extra factor of $x$ in the exponent does not matter. Evaluate the limit correctly and identify the error in the student’s reasoning.

186. Evaluate $\displaystyle\lim_{x \to 0^+} (\sin x)^{\tan x}$ by writing $\ln y = \tan x \cdot \ln(\sin x)$ and treating this as a $0 \cdot \infty$ form.

Exercises 187 to 192: given each position function $s(t)$, find the velocity function $v(t)$ and the acceleration function $a(t)$.

187. $s(t) = 3t^2 - 12t + 5$

188. $s(t) = t^3 - 6t^2 + 9t$

189. $s(t) = 2t^3 - 15t^2 + 36t + 2$

190. $\displaystyle s(t) = \frac{t}{t^2 + 1}$

191. $s(t) = e^{-t}\sin t$

192. $s(t) = \sqrt{t^2 + 4}$

[//]: # (separator)

193. For $s(t) = t^3 - 6t^2 + 9t - 4$, $t \geq 0$:

     1)  Find all times at which the particle is at rest.

     2)  Determine the direction of motion on each interval between these times.

     3)  At $t = 2$, is the particle speeding up or slowing down?

194. Find the total distance travelled by the particle with $s(t) = t^3 - 6t^2 + 9t - 4$ on the interval $[0, 5]$.

195. For $s(t) = 2t^3 - 15t^2 + 36t + 2$, determine all intervals on which the particle is speeding up and all intervals on which it is slowing down.

196. A stone is thrown vertically upward from a cliff $80$ m above the ground. The height at time $t$ is $h(t) = 80 + 20t - 5t^2$.

     1)  Find the maximum height reached by the stone.

     2)  At what time does the stone hit the ground?

     3)  Find the speed at impact.

197. For $\displaystyle s(t) = \frac{t^3}{3} - \frac{7t^2}{2} + 10t - 6$ on $[0, 6]$:

     1)  Find all turning points and the position at each.

     2)  Find the total distance travelled over the interval.

     3)  Find the instant at which the acceleration is zero and state the velocity at that instant.

198. A particle’s acceleration is $a(t) = 6t - 4$. Given $v(0) = -2$ and $s(0) = 5$, find the position function $s(t)$.

199. Find the displacement and total distance travelled by a particle with $s(t) = \sin(\pi t)$ on $[0, 3]$.

200. For $s(t) = t^4 - 8t^2$, find all times at which the particle is at rest, then classify the motion as speeding up or slowing down on each subinterval.

201. A particle moves with $s(t) = te^{-t}$. Show that the particle has exactly one turning point, and find the maximum displacement from the origin.

202. A ball is thrown vertically upward from the ground at $24.5$ m/s. Taking $g = 9.8$ m/s$^2$:

     1)  Find the maximum height reached.

     2)  Find the total time in the air.

     3)  Find the speed at which it returns to the ground.

203. Two particles have position functions $s_A(t) = t^2 + 3t$ and $s_B(t) = 2t^2 - t$. When do they have the same velocity?

204. If $a(t) = \cos t$, $v(0) = 0$, and $s(0) = 1$, find $s(t)$.

205. For $s(t) = t^3 + at^2 + bt$, find the values of $a$ and $b$ such that the particle is at rest at $t = 1$ and $t = 3$. With these values, find the total distance travelled between these two times.

Exercises 207 to 212: find the area of the region bounded by the given curves.

207. $y = x^2$ and $y = x + 2$

208. $y = x^2 - 4$ and $y = -x^2 + 4$

209. $y = x^3$ and $y = x$

210. $y = \sin x$ and $y = \cos x$ on $[0, \pi]$

211. $y = e^x$, $y = 0$, $x = 0$, $x = 2$

212. $x = y^2$ and $x = 2 - y^2$

[//]: # (separator)

213. Find the area enclosed by $y = x^3 - x$ and the $x$-axis.

214. Find the area between $y = x^2$ and $y = 4$ by integrating with respect to $y$.

215. Find the area of the region bounded by $y = \dfrac{1}{x}$, $y = x$, and $x = 4$ for $x \geq 1$.

216. Find the value of $k > 0$ such that the area of the region between $y = x^2$ and $y = k$ equals $36$.

217. Find the area of the region enclosed by $x = y^2 - 2$ and $x = y$ by integrating with respect to $y$. Show your limits clearly.

218. Find the total area between $y = x^3 - 3x^2 + 2x$ and $y = 0$ on $[0,\, 2]$.

219. Find the area between $y = \ln x$, $y = 0$, $x = 1$, and $x = e$.

220. Find the area of the region that lies inside the parabola $y = 4 - x^2$ and above the line $y = 3$.

221. Use integration with respect to $y$ to find the area enclosed by $x = y^2$ and $y = x - 2$.

222. A region $R$ is bounded above by $y = f(x)$ and below by $y = g(x)$ on $[0, 4]$, where the curves meet only at the endpoints. If $\displaystyle\int_0^4 f(x)\,dx = 10$ and $\displaystyle\int_0^4 g(x)\,dx = 4$, find the area of $R$.

Exercises 225 to 230: use the disc or washer method to find the volume of the solid formed by revolving each region about the $x$-axis.

225. $y = x^2$ on $[0, 2]$

226. $y = \sqrt{9 - x^2}$ on $[-3, 3]$

227. $y = \dfrac{1}{x}$ on $[1, 3]$

228. $y = x$ and $y = x^2$

229. $y = \cos x$ on $\left[0, \dfrac{\pi}{2}\right]$

230. $y = e^x$ on $[0, 1]$

[//]: # (separator)

231. Find the volume formed by revolving $y = \sqrt{x}$ about the $y$-axis by expressing the curve as $x = y^2$ and applying the disc formula in $y$.

232. Find the volume when the region bounded by $y = \sec x$ on $\left[-\dfrac{\pi}{4}, \dfrac{\pi}{4}\right]$ is revolved about the $x$-axis.

233. Find the volume when the region bounded by $y = 4 - x^2$ and $y = 0$ is revolved about:

     1)  the $x$-axis

     2)  the $y$-axis

234. The region bounded by $x = 0$, $y = 0$, and $y = 4 - x^2$ is revolved about the line $y = -1$. Find the volume.

235. Verify by integration that revolving $y = r$ (constant) on $[0, h]$ about the $x$-axis produces a cylinder of volume $V = \pi r^2 h$.

236. Find the volume of the solid formed by revolving the region between $y = x$ and $y = x^2$ about the $y$-axis using the washer method in $y$.

Exercises 237 to 242: use the shell method to find the volume of each solid.

237. $y = x^3$ on $[0, 2]$, about the $y$-axis

238. $y = 2x - x^2$, about the $y$-axis

239. $y = \sqrt{x}$, $y = 0$, $x = 4$, about the $y$-axis

240. $y = \sin x$ on $[0, \pi]$, about the $y$-axis

241. $y = x$ and $y = x^2$, about the $y$-axis

242. $y = e^x$ on $[0, 1]$, about the $y$-axis

[//]: # (separator)

243. Use both the shell method and the washer method to find the volume of the solid formed by revolving the region bounded by $y = x^2$, $x = 2$, and $y = 0$ about the $y$-axis. Confirm the results agree.

244. Find the volume formed by revolving $y = \ln x$ on $[1, e]$ about the $y$-axis.

245. Find the volume of the solid formed by revolving the region bounded by $y = x^2$ and $y = 4$ about the $y$-axis.

246. Revolve the region bounded by $y = x$, $y = 0$, and $x = 2$ about the line $x = -1$. Use the shell method.

247. Prove by integration that revolving $y = \dfrac{r}{h}x$ on $[0, h]$ about the $x$-axis produces a cone of volume $V = \dfrac{1}{3}\pi r^2 h$.

248. Find the volume formed by revolving the region between $y = \sqrt{x}$ and $y = x^2$ about $y = 1$.

249. Find the volume of the solid formed by revolving the region bounded by $y = x^2 + 1$ and $y = 5$ about the $y$-axis.

250. Find the volume formed by revolving $y = \sin(x^2)$ on $[0, \sqrt{\pi}]$ about the $y$-axis using the shell method.

251. Revolve the region bounded by $y = x$, $y = 0$, and $x = 1$ about the line $x = 2$ using the shell method.

252. Find the volume of the solid formed by revolving $y = \cosh x$ on $[-1, 1]$ about the $x$-axis.

Exercises 255 to 260: find the arc length of each curve on the given interval.

255. $f(x) = \dfrac{2}{3}x^{3/2}$ on $[0, 1]$

256. $f(x) = \dfrac{x^2}{2} - \dfrac{\ln x}{4}$ on $[1, 2]$

257. $f(x) = \dfrac{1}{6}x^3 + \dfrac{1}{2x}$ on $[1, 3]$

258. $g(y) = \dfrac{y^3}{3} + \dfrac{1}{4y}$ on $[1, 2]$

259. $f(x) = \ln(\sin x)$ on $\left[\dfrac{\pi}{4},\, \dfrac{\pi}{2}\right]$

260. $f(x) = \cosh x$ on $[0, \ln 2]$

[//]: # (separator)

261. Find the arc length of $f(x) = \dfrac{x^2}{4} - \dfrac{\ln x}{2}$ on $[1, e]$.

262. Show that the arc length of $y = mx + c$ on $[a, b]$ equals $(b-a)\sqrt{1 + m^2}$, and give a geometric interpretation.

263. A curve satisfies $1 + [f'(x)]^2 = (2x + 1)^2$ on $[0, 4]$. Find the arc length without finding $f(x)$ explicitly.

264. Set up but do not evaluate the arc length integral for $f(x) = \sin x$ on $[0, \pi]$.

265. Find the arc length of $g(y) = y^{3/2}$ on $[0, 4]$.

266. Find the arc length of $f(x) = \ln x$ on $[1, \sqrt{3}]$.

267. Find the arc length of $f(x) = \dfrac{1}{3}x^3 + \dfrac{1}{4x}$ on $[1, 2]$.

268. For $f(x) = \dfrac{x^4}{4} + \dfrac{1}{8x^2}$ on $[1, 2]$, show that $1 + [f'(x)]^2$ is a perfect square; then find the arc length.

Exercises 269 to 274: find the surface area of the solid formed by revolving each curve about the specified axis.

269. $f(x) = \sqrt{x}$ on $[0, 4]$, about $x$-axis

270. $g(y) = \dfrac{1}{3}y^3$ on $[0, 2]$, about $y$-axis

271. $f(x) = \sqrt{4 - x^2}$ on $[-1, 1]$, about $x$-axis

272. $f(x) = x^3$ on $[0, 1]$, about $y$-axis

273. $f(x) = \dfrac{1}{3}x^3 + \dfrac{1}{4x}$ on $[1, 2]$, about $x$-axis

274. $f(x) = x^2$ on $[0, 1]$, about $x$-axis

[//]: # (separator)

275. Verify by integration that revolving $f(x) = r$ (constant) on $[0, h]$ about the $x$-axis gives a lateral surface area of $S = 2\pi rh$.

276. Find the surface area of the sphere of radius $2$ by revolving $f(x) = \sqrt{4 - x^2}$ on $[-2, 2]$ about the $x$-axis, and verify the result equals $4\pi r^2$ with $r = 2$.

277. Find the surface area of the cone formed by revolving $y = \dfrac{r}{h}x$ on $[0, h]$ about the $x$-axis. Verify your answer agrees with the geometry formula $S = \pi r \ell$, where $\ell = \sqrt{r^2 + h^2}$ is the slant height.

278. Find the surface area of the paraboloid formed by revolving $f(x) = x^2$ on $[0, 2]$ about the $y$-axis.

279. Find the surface area of the solid formed by revolving $g(y) = \dfrac{2}{3}y^{3/2}$ on $[0, 3]$ about the $y$-axis.

280. Set up but do not evaluate the surface area integral for $f(x) = \sin x$ on $[0, \pi]$ revolved about the $x$-axis.

281. For $f(x) = \cosh x$ on $[0, 1]$, find:

     1)  the arc length of the curve, and

     2)  the surface area when the curve is revolved about the $x$-axis.

     (Use the identity $\cosh^2 x - \sinh^2 x = 1$ where appropriate.)

282. Find the surface area formed by revolving $x = \sqrt{1 - y^2}$ on $\left[-\dfrac{1}{2},\, \dfrac{1}{2}\right]$ about the $y$-axis.

283. Find the surface area of the solid formed by revolving $g(y) = \sqrt{2y}$ on $[0, 2]$ about the $y$-axis.

284. Find the arc length and surface area (about the $x$-axis) of $f(x) = \dfrac{1}{3}x^3 + \dfrac{1}{4x}$ on $[1, 2]$, noting that the same perfect square $1 + [f'(x)]^2$ simplifies both calculations.

285. A curve $y = f(x)$ on $[1, 4]$ satisfies $f(x) > 0$ and $1 + [f'(x)]^2 = 4x$. Without finding $f(x)$ explicitly:

     1)  Find the arc length of the curve on $[1, 4]$.

     2)  Express the surface area (about the $x$-axis) as a definite integral. Can it be evaluated without knowing $f(x)$? Explain.

Answers on **[Answers to Chapter Review Exercises](review-exercise-answers.md)** (Questions about proofs do not need answers)
