---
id: mathematics.calculus.applications
title: "Applications"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Tangents, normals, related rates, extrema and curve sketching, with fully worked examples."
order: 22
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.applications-indeterminate-forms-and-kinematics
  - mathematics.calculus.applications-volumes-and-arc-length
  - mathematics.calculus.applications-summary-and-review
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

