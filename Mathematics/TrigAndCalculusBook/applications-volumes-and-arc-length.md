---
id: mathematics.calculus.applications-volumes-and-arc-length
title: "Applications: Volumes and Arc Length"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Volumes of solids of revolution, arc length and surface area, with fully worked examples."
order: 24
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.applications
  - mathematics.calculus.applications-indeterminate-forms-and-kinematics
  - mathematics.calculus.applications-summary-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

