---
id: mathematics.trigonometry.trigonometry
title: "Trigonometry"
subject: mathematics
topic: trigonometry
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Angles, angular measure, arcs and sectors, with core ideas and fully worked examples."
order: 2
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.trigonometry.trigonometry-functions-and-equations
  - mathematics.trigonometry.trigonometry-compound-angle-formulae
  - mathematics.trigonometry.trigonometry-graphs-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## Introduction

Trigonometry is a branch of mathematics that deals with the relationships between the angles and sides of triangles, particularly right-angled triangles. Its applications extend far beyond geometry, finding relevance in fields such as physics, engineering, astronomy, computer graphics, and even music. By understanding the principles of trigonometry, we gain the ability to model periodic phenomena, solve spatial problems, and analyse data in innovative ways.

At its core, trigonometry revolves around six primary trigonometric ratios: sine ($\sin$), cosine ($\cos$), tangent ($\tan$), cosecant ($\csc$), secant ($\sec$), and cotangent ($\cot$). These ratios describe specific relationships between the lengths of a triangle’s sides, offering powerful tools for solving a variety of problems involving angles and distances.

### Historical Context

The word *"trigonometry"* comes from the Greek words **trigonon** (triangle) and **metron** (measure). The [origins](https://sites.math.rutgers.edu/~cherlin/History/Papers2000/hunt.html) of trigonometry, as described by **Joseph Hunt**, can be traced back to ancient civilisations, where it was first developed to aid astronomy and land surveying. Over centuries, mathematicians like Hipparchus, Ptolemy, and al-Khwarizmi refined trigonometric principles, laying the groundwork for advanced applications we see today

### Success Criteria

By the end of this chapter, you should be able to:

- understand how angles are measured in degrees and radians

- calculate lengths of arcs and areas of sectors

- manipulate trigonometric functions,

- solve trigonometric equations,

- prove trigonometric identities,

- sketch graphs of trigonometric functions.

Let us embark on this journey of discovery, unlocking the power of angles and ratios to solve problems and uncover new insights.

## Angular Measure

### Core Insights

> [!DEFINITION]
> An **angle** is a geometric figure formed by two rays (called the **arms** or **sides** of the angle) sharing a common endpoint, known as the **vertex** of the angle. Angles measure the amount of rotation between the two arms, and this rotation can be described in degrees ($^{\circ}$) or radians.

![An Angle Formed by Two Rays Sharing a Common Vertex](../../resources/images/fig-003.svg)

*An Angle Formed by Two Rays Sharing a Common Vertex*

An angle that is measured in an anticlockwise direction with respect to the initial side is a **POSITIVE** angle and an angle measured in a clockwise direction with respect to the initial side is a **Negative** angle. To visualise these said directions, look at the figure below:

![Positive Angle](../../resources/images/fig-004.svg)

*Positive Angle*

![Negative Angle](../../resources/images/fig-005.svg)

*Negative Angle*

*Positive and negative angles*

#### Standard Position of an Angle

An angle is said to be in **standard position** if:

- Its vertex is located at the origin of the Cartesian plane.

- One arm (the initial side) lies along the positive $x$-axis.

- The other arm (the terminal side) is rotated from the initial side either counterclockwise (positive angle) or clockwise (negative angle).

![Angle in Standard Position](../../resources/images/fig-006.svg)

*Angle in Standard Position*

A special case of the angles in standard position arises in situations where the terminal side aligns with either the $x-\text{axis}$ or the $y-\text{axis}$. These angles include $0^{\circ}$, $90^{\circ}$, $180^{\circ}$, $270^{\circ}$ and $360^{\circ}$. In addition, these angles have a special name, **QUADRANTAL ANGLES**[^1].  
  
The figure below shows these quadrantal angles in their standard positions.

![Quadrantal Angles](../../resources/images/fig-007.svg)

*Quadrantal Angles*

#### Coterminal Angles

> [!THEOREM]
> Two angles are **coterminal** if they share the same initial side and terminal side, but differ by a full rotation of $360^{\circ}$. For any given angle $\theta$, the coterminal angles can be expressed as: $$\boxed{\theta + 360^{\circ}k \quad \text{where } k \in \mathbb{Z}}.$$

For visualisation, below are two angles that share the same initial and terminal sides in the figure

![Corteminal angles](../../resources/images/fig-008.svg)

* Coterminal angles*

Another simple method to find coterminal angles is to continuously add or subtract $360^{\circ}$ to the given angle. Each time you add or subtract $360^{\circ}$ to an angle, you find a coterminal angle.

#### Degree Measure

A complete revolution, i.e. when the initial and terminal sides are in the same position after rotating clockwise or anticlockwise, is divided into 360 units called degrees. So, if the rotation from the initial side to the terminal side is $\left(\frac{1}{360}\right)$ TH of a revolution, then the angle is said to measure one degree. It is denoted as $1^\circ$.

Mathematically, consider a unit circle in the figure below.

![Unit Circle - Degree Measure](../../resources/images/fig-009.svg)

*Unit Circle - Degree Measure*

As $\theta = \angle AOP$ increases, the length of arc $AP$ increases as well. Thus, $AP$ is proportional to $\theta$. Then, we shall say that $\angle AOP$ has degree measure if and only if $$\frac{\text{Length of arc } AP}{\text{Circumference}} = \frac{\theta}{360^\circ}$$ Making $\theta$ the subject of the formula yields $$\theta = \frac{360^\circ \times \text{Length of arc } AP}{2\pi}$$ Note that Circumference $= 2\pi r$ where $r = 1$. Also, the angle is measured anticlockwise from $A$.

#### Radian Measure

> [!DEFINITION]
> **Radian Measure** is the standard unit of angular measurement which is based on the ratio of the arc’s length to the radius of the circle it is part of. The unit used in this method is the **"radian"** (commonly denoted by **(**"rad"))

In a circle of radius $r$, centre $O$, we take an arc $AB$ also of length $r$ (the figure). Then the angle $\angle AOB$ is the unit of radian measurement, called **one radian**.

- For example, in the figure, if arc $AC = 2r$, then $\angle AOC = 2$ radians, and so on.

- If the arc is $kr$, the angle subtended is $k$ radians.

- **Key Note**: The size of $1$ radian does not depend on the length of $r$ or any arbitrary number.

> [!THEOREM]
> We define $1$ radian as: $$1 \text{ radian} = \text{Angle subtended at the centre by an arc of length equal to the radius.}$$

![Radian Measure](../../resources/images/fig-010.svg)

*Radian Measure*

Since an angle in radians is based on multiples of the radius, and the circumference of a circle is given by $\text{Circumference}=2{\pi}r$, the angle subtended by the circumference at the centre of a circle is $2\pi$. In degree measure, a complete revolution is $360^{\circ}$; hence, a complete revolution in radians is $2\pi$.

> [!NOTE] Radian-Degree Conversions
> Converting angles from degrees to radians or vice versa is based on the fact that $$2{\pi} \text{ rad}=360^{\circ}$$ or, in its simpler form, $$\pi \text{ rad}=180^{\circ}$$. Given an angle $x$, you can use if-then relations or use the following
>
> 1.  If you are given an angle in degrees to be converted to radians, multiply the angle by a conversion factor $\frac{\pi}{180^{\circ}}$
>
> 2.  And if the angle is in radians to be converted to degrees, multiply by $\frac{180^{\circ}}{\pi}$

### Worked Examples

> [!QUESTION]
> Find the negative coterminal angle of $30^\circ$

> [!SOLUTION]
> To find a negative coterminal angle, we subtract multiples of $360^\circ$ from the given angle until the result is negative. Starting with $30^\circ$:
>
> **Start with the formula for coterminal angles:** $$\theta + 360^{\circ}k.$$ $$\text{Negative coterminal angle} = 30^{\circ} + 360^{\circ}(-1)$$
>
> $$= 30^{\circ} - 360^{\circ}=-330^{\circ}$$
>
> Thus, the negative coterminal angle of $30{\circ}$ is $-330^{\circ}$ and the representation is shown in the the figure.
>
> ![Corteminal Angles for 30^{circ}](../../resources/images/fig-011.svg)
>
> *Corteminal Angles for $30^{\circ}$*

> [!QUESTION]
> Find one positive and one negative coterminal angle for $\theta = 45^{\circ}$.

> [!SOLUTION]
> **Start with the formula for coterminal angles:** $$\theta + 360^{\circ}k.$$ **For one positive coterminal angle:** $$45^{\circ} + 360^{\circ}(1) = 405^{\circ}.$$ **For one negative coterminal angle:** $$45^{\circ} + 360^{\circ}(-1) = -315^{\circ}.$$ Therefore, the coterminal angles are $405^{\circ}$ and $-315^{\circ}$ as shown in the figure:
>
> ![Corteminal angles for 45^{circ}](../../resources/images/fig-012.svg)
>
> *Corteminal angles for $45^{\circ}$*

> [!QUESTION]
> Find the least possible measure coterminal with each angle

> [!SOLUTION]
> We recall that coterminal angles differ by integer multiples of $360^\circ$. That is, to find a coterminal angle, we add or subtract $360^\circ k$ (where $k \in \mathbb{Z}$) until the angle lies in the range $0^\circ \leq \text{angle} < 360^\circ$ (for the least positive coterminal angle) or $-360^\circ < \text{angle} \leq 0^\circ$ (for the least negative coterminal angle).
>
> 1.  $908^\circ$:
>
>     Start with the given angle: $$908^\circ.$$ Subtract multiples of $360^\circ$ until the angle falls within $0^\circ \leq \text{angle} < 360^\circ$: $$908^\circ - 360^\circ \cdot 2 = 908^\circ - 720^\circ = 188^\circ.$$ Thus, the least positive coterminal angle is: $$\boxed{188^\circ}.$$
>
> **Another Method.**
>
> If the angle is positive, then divide the angle by $360^\circ$. The remainder will be a coterminal angle between $0^\circ$ and $360^\circ$. If the given angle is negative, divide the angle by $360^\circ$. The remainder gives a negative coterminal angle between $-360^\circ$ and $0^\circ$. Finally, add $360^\circ$ to this angle to get a coterminal angle between $0^\circ$ and $360^\circ$.
>
>
> 2.  For $-75^\circ$:
>
>     Start with the given angle: $$-75^\circ.$$ Add multiples of $360^\circ$ until the angle falls within $0^\circ \leq \text{angle} < 360^\circ$: $$-75^\circ + 360^\circ = 285^\circ.$$ Thus, the least positive coterminal angle is: $$\boxed{285^\circ}.$$
>
>     If we need the least negative coterminal angle, it is the angle itself since $-75^\circ$ is already within the range $-360^\circ < \text{angle} \leq 0^\circ$: $$\boxed{-75^\circ}.$$

> [!QUESTION]
> Check whether the following pairs of angles are coterminal.
>
> **NOTE:.**
>
> Two angles are coterminal if they differ by a multiple of $360^\circ$ (or $2\pi$ radians).
>
>
> 1.  $30^\circ$ and $330^\circ$ $$330^\circ - 30^\circ = 300^\circ$$ Since $300^\circ$ is not a multiple of $360^\circ$, these angles are *not* coterminal.
>
> 2.  $125^\circ$ and $845^\circ$ $$845^\circ - 125^\circ = 720^\circ$$ Since $720^\circ = 2 \times 360^\circ$, these angles *are* coterminal.
>
> 3.  $\frac{\pi}{3}$ and $\frac{7\pi}{3}$ $$\frac{7\pi}{3} - \frac{\pi}{3} = \frac{6\pi}{3} = 2\pi$$ Since the difference is $2\pi$, these angles *are* coterminal.
>
> 4.  $-60^\circ$ and $250^\circ$ $$250^\circ - (-60^\circ) = 250^\circ + 60^\circ = 310^\circ$$ Since $310^\circ$ is not a multiple of $360^\circ$, these angles are *not* coterminal.

> [!SOLUTION]
> 1.  $\frac{\pi}{3}$: $$\text{Degrees} = \frac{\pi}{3} \times \frac{180^\circ}{\pi} = \frac{180^\circ}{3} = 60^\circ.$$ **Answer:** $60^\circ$
>
> 2.  $\frac{\pi}{6}$: $$\text{Degrees} = \frac{\pi}{6} \times \frac{180^\circ}{\pi} = \frac{180^\circ}{6} = 30^\circ.$$ **Answer:** $30^\circ$
>
> 3.  $\frac{3\pi}{4}$: $$\text{Degrees} = \frac{3\pi}{4} \times \frac{180^\circ}{\pi} = \frac{3 \cdot 180^\circ}{4} = 135^\circ.$$ **Answer:** $135^\circ$
>
> 4.  $2$: $$\text{Degrees} = 2 \times \frac{180^\circ}{\pi} \approx \frac{360^\circ}{3.14159} \approx 114.59^\circ.$$ **Answer:** $114.59^\circ$
>
> 5.  $\frac{\pi}{8}$: $$\text{Degrees} = \frac{\pi}{8} \times \frac{180^\circ}{\pi} = \frac{180^\circ}{8} = 22.5^\circ.$$ **Answer:** $22.5^\circ$
>
> 6.  $\frac{3\pi}{2} \text{ rads}$ $$\frac{3\pi}{2} \times \frac{180^\circ}{\pi} = 270^\circ$$ **Answer:** $270^\circ$
>
> 7.  $3 \text{ rads}$ $$3 \times \frac{180^\circ}{\pi} = 3 \times 57.296 = 171.9^\circ$$ **Answer:** $171.9^\circ$
>
> 8.  $\frac{\pi}{4} \text{ rads}$ $$\frac{\pi}{4} \times \frac{180^\circ}{\pi} = 45^\circ$$ **Answer:**$45^\circ$

> [!QUESTION]
> Convert the following to radian measure as a multiple of $\pi$

> [!SOLUTION]
> 1.  $30^\circ$: $$\text{Radians} = 30^\circ \times \frac{\pi}{180^\circ} = \frac{\pi}{6}.$$ **Answer:** $\frac{\pi}{6}$
>
> 2.  $135^\circ$: $$\text{Radians} = 135^\circ \times \frac{\pi}{180^\circ} = \frac{3\pi}{4}.$$ **Answer:** $\frac{3\pi}{4}$
>
> 3.  $540^\circ$: $$\text{Radians} = 540^\circ \times \frac{\pi}{180^\circ} = 3\pi.$$ **Answer:** $3\pi$
>
> 4.  $105^\circ$: $$\text{Radians} = 105^\circ \times \frac{\pi}{180^\circ} = \frac{7\pi}{12}.$$ **Answer:** $\frac{7\pi}{12}$
>
> 5.  $75^\circ$: $$\text{Radians} = 75^\circ \times \frac{\pi}{180^\circ} = \frac{5\pi}{12}.$$ **Answer:** $\frac{5\pi}{12}$
>
> 6.  $135^\circ$ If $180^\circ = \pi \text{ radians}$, then $135^\circ$ is less.  
>     Thus, we have: $$135^\circ \times \frac{\pi}{180^\circ} = \frac{3\pi}{4} \text{ rads}$$ **Answer:** $\frac{3\pi}{4}$
>
> 7.  $210^\circ$ If $180^\circ = \pi \text{ radians}$, then $210^\circ$ is more.  
>     Hence, we have: $$210^\circ \times \frac{\pi}{180^\circ} = \frac{7\pi}{6} \text{ rads}$$ **Answer:** $\frac{7\pi}{6}$

## Arcs and Sectors

### Core Insights

> [!DEFINITION]
> Before we start anything, let’s define the following terms:
>
> - **Arc:** An arc is a portion of the circumference of a circle. It is defined by two points on the circle and the continuous portion of the circle between them. An arc can either be a minor arc (less than half the circle) or a major arc (more than half the circle).
>
> - **Sector:** A sector is a region of a circle enclosed by two radii and the arc between them. It resembles a "slice of pie" or "pizza slice."

Below are diagrams to illustrate an arc and a sector:

![image](../../resources/images/fig-013.svg) ![Illustrations of an Arc and a Sector.](../../resources/images/fig-014.svg)

*Illustrations of an Arc and a Sector.*

From the definition of degree measure (the figure), we looked at the relationship between the length of arc and the circumference as follows. $$\frac{\text{Length of arc AP}}{\text{Circumference}} = \frac{\theta}{360^\circ} = \frac{\theta}{2\pi}$$ $$\text{Length of arc AP} = \frac{\theta \times \text{Circumference}}{2\pi}$$ $$= \frac{\theta \times 2\pi r}{2\pi} \quad \text{Since Circumference} = 2\pi r$$

$$= r\theta$$ $$\text{Therefore, the Length of arc AP} = r\theta, \text{where} \ \theta \ \text{is in radians.}$$

> [!THEOREM]
> In general, length is commonly denoted as $s$ and is given by $$s=r{\theta}$$ for any $\theta$ in radian measure.

In the figure, AOB is a sector of angle $\theta$ radians in a circle with centre O and radius $r$. By the same similarity principle, the area of the sector is proportional to $\theta$. $$\frac{\text{Area of sector AOB}}{\text{Area of circle}} = \frac{\theta}{2\pi}$$ Hence, $$\text{Area of sector AOB} = \frac{\theta}{2\pi} \times \pi r^2 = \frac{1}{2} r^2 \theta$$

> [!THEOREM]
> In general, area of a sector is given by $$\text{Area of sector of angle } \theta = \frac{1}{2} r^2 \theta$$ for any $\theta$ in **radian measure**.

### Worked Examples

> [!NOTE] On Solving Questions in this Section
> Follow the guidelines below to get accurate answers and clearer explanations of your work.
>
> 1.  You must create a diagrammatic representation of the information given in the question when none is provided in advance. This helps you better understand what the question really wants.
>
> 2.  Convert any angle given in degrees to radians, since our formulas in practice only allow angles in radians.
>
> 3.  Keep your solved values that will be used in the next stages of the question in fraction or surd form. **Do not round them off**, as this might change the values compared to the originals. Although those changes might not affect the final answer, we shouldn’t take chances.

> [!QUESTION]
> Find the length of an arc that subtends the central angle of $30^{\circ}$ in a circle of radius $4 \text{ cm}$.

> [!SOLUTION]
> First, draw a diagram representing the given question. You have to do this for each and every question. Consider the figure for this question.
>
> ![Illustration for the example](../../resources/images/fig-015.svg)
>
> *Illustration for the example*
>
> Since the given angle is in degrees, it must be converted to radians to use our formula. As such, we will multiply $30^{\circ}$ by a factor, and we will get $$30^{\circ}\cdot\frac{\pi}{180^{\circ}}=\frac{\pi}{6}$$ Then we will use the theorem to find the length of the arc. Thus’$$AB=(4)\left( \frac{\pi}{6}\right) =\frac{2{\pi}}{3}$$ Therefore, the length of the arc is $2.094 \text{ cm}$ to 3 decimal places.

> [!QUESTION]
> The length of an arc in a circle of radius $5 \text{ cm}$ is $6 \text{ cm}$. Find the angle subtended by the arc at the centre of the circle.
>
> ![Illustration for the example](../../resources/images/fig-016.svg)
>
> *Illustration for the example*
>
> **solution**
>
> We have been given a radius of a circle and an arc length. Using the theorem, $s=r\theta$. Thus, $$6=5\theta$$ $$\theta=\frac{6}{5}=1.2 \text{ rad}$$
>
> **solution**
>
> The perimeter of the sector $= r + r + r\theta = r(2 + \theta)$.
>
> Then $r(2 + \theta) = \frac{1}{2}\times2\pi r$ and $$2 + \theta = \pi$$ giving $\theta = \pi - 2 \approx 1.14$ rad.

> [!SOLUTION]
> $$\text{Area} = \frac{1}{2} r^2 \theta = 5 \text{ so } r^2 \theta = 10 \quad \text{(i)}$$ $$\text{Perimeter} = r + r + r \theta = 2r + r \theta = 9 \quad \text{(ii)}$$ We solve these two equations.
>
> From (i), $\theta = \frac{10}{r^2}$.
>
> Substitute in (ii), $2r + r \frac{10}{r^2} = 9$ which gives $2r^2 + 10 = 9r$ or $2r^2 - 9r + 10 = 0$.
>
> Hence $(2r - 5)(r - 2) = 0$ and $r = 2\frac{1}{2}$ or 2 cm.
>
> From (i), the corresponding values of $\theta$ are 1.6 or 2.5 rad.

> [!QUESTION]
> In a circle with centre O, $AOB$ and $COD$ are two concentric sectors as shown in Fig. 6.18. The lengths of the arcs AB and DC are 2.8 cm and 2 cm, respectively, and AD = 2 cm. Calculate:
>
> 1.  the length of OC,
>
> 2.  $\angle AOB$ in radians,
>
> 3.  the area of ABCD.
>
> ![Illustration for the example](../../resources/images/fig-017.svg)
>
> *Illustration for the example*

> [!SOLUTION]
> We have seen from the earlier theorem that $s=r\theta$. Hence, if we let $ OC=r$, we have $OA=r+2$. From here we will define two simultaneous equations.  
> From the inner sector, $$2=r\theta \quad \text{(i)}$$ and from the outer sector, $$2.8=(r+2)\theta \quad \text{(ii)}$$ If we simplify equation 2, we will get $2.8=r\theta+2\theta$. Let’s use the substitution method to solve this system of equations. We will then substitute $ r\theta=2$ from (i) into the equation above. $$2.8=2+2\theta \text{ and }2.8-2=0.8=2\theta$$ That means $$\theta=\frac{0.8}{2}=0.4 \text{ rad}$$
>
> 1.  $OC$ is the radius to the inner sector. So we use $s=r\theta$ to solve this part. $$2=r(0.4) \text{ and }r=\frac{2}{0.4}=5 \text{ cm}$$
>
> 2.  $\angle AOB = \theta$. Therefore, $\angle AOB = 0.4 \text{ rad} \approx 22.92 ^{\circ}$.
>
> 3.  The area of $ABCD$ is bordered. That is, the area is the difference between the outer sector and the inner sector. Using $A=\frac{1}{2}r^2 \theta$; $$ABCD=\left(\frac{1}{2}\times (5+2)^2 \times 0.4\right)-\left(\frac{1}{2}\times 5^2 \times 0.4\right)$$ $$ABCD = \frac{49}{5}-5=\frac{24}{5}=4.8 \text{ cm}^2$$

> [!QUESTION]
> A piece of wire, $10 \text{ cm}$ long, is formed into the shape of a sector of a circle of radius $r$ cm and angle $\theta$ radians.
>
> 1.  Show that $\theta = \frac{10 - 2r}{r}$.
>
> 2.  Show also that $A \text{ cm}^2$ of the sector is given by $a=5r-r^2$

> [!SOLUTION]
> ![Illustration for the example](../../resources/images/fig-018.svg)
>
> *Illustration for the example*
>
> 1.  The length equals the sector's perimeter. $$\text{The length of the wire} = r\theta + 2r = 10.$$ $$r\theta + 2r = 10.$$
>
>     $$r(\theta + 2) = 10.$$
>
>     $$\theta + 2 = \frac{10}{r}.$$
>
>     $$\theta = \frac{10}{r} - 2.$$
>
>     Therefore
>
>     $$\theta = \frac{10 - 2r}{r}.$$
>
> 2.  Using $\theta$ from (a) above, $$A = \frac{1}{2} r^2 \theta.$$ $$A = \frac{1}{2} r^2 \left( \frac{10 - 2r}{r} \right).$$ $$A = \frac{1}{2} r(10 - 2r).$$
>
>     $$A = \frac{1}{2} \times(10r - 2r^2).$$
>
>     $$A = 5r - r^2.$$

> [!QUESTION]
> The figure shows a semicircle $AOBC$ with centre $O$. $CD$ is an arc of another circle with centre $A$. If $AO$ has length $4 \text{ cm}$, calculate the area of the shaded part.
>
> ![Illustration for the example](../../resources/images/fig-019.svg)
>
> *Illustration for the example*

> [!SOLUTION]
> In this figure, you might notice that $AO=OC=OB=4 \text{ cm}$ since those are just radii of the semicircle. For the same reason, $AC=AD \text{ (radii of the sector ADC)}$.  
> Using Pythagoras theorem, $AC^2=AO^2+OC^2$. Thus, $$AC=\sqrt{4^2+4^2}=\sqrt{32}=4{\sqrt{2}}\text{ cm}$$ [^2] Now, for us to be able to find the area of the sector $ADC$, we need to know the value of $\angle CAD$; since $\triangle AOC$ is right-angled, then $\tan AOC = \frac{OC}{AO}=\frac{4}{4}=1$.  
> Thus, $$\angle A = \tan^{-1} 1=45^{\circ}=\frac{\pi}{4}\text{ rad}$$ If you look at the picture carefully, you will notice that the area of the shaded part is simply the difference between the area of triangle $AOC$ and the area of the sector $ACD$.
>
> 1.  Area of $\triangle AOC$  
>     Recall, $\text{area of triangle}=\frac{1}{2} \times \text{base}\times\text{height}$. Thus, $$\text{Area of } \triangle AOC = \frac{1}{2}\cdot4\cdot4=8\text{ cm}^2$$
>
> 2.  Area of sector $ACD$  
>     Using the earlier theorem, $\text{area of sector } = \frac{1}{2}r^{2}\theta$ in this case, $$\text{Area of }ACD = \frac{1}{2}\cdot\left(\sqrt{32} \right)^2 \cdot \left(\frac{\pi}{4} \right) = \frac{1}{2}\cdot32\cdot \left(\frac{\pi}{4} \right)$$ This means that $$\text{Area of }ACD = 4\pi \text{ cm}^2$$
>
> Lastly, $$\text{Area of the shaded part }=\text{area of sector }ACD - \text{Area of triangle }AOC$$ $$\text{Area of the shaded part }=(4\pi-8) \text{ cm}^2$$ Therefore, the area of the shaded part is $4.566 \text{ cm}^2$ to 3 decimal places.

> [!QUESTION]
> The area of the sector $OAB$ (the figure) is $150 \text{ cm}^2$. Calculate
>
> 1.  $\theta$ (in radians),
>
> 2.  The length of arc $AB$,
>
> 3.  If this sector is folded up to form a cone, what is the cone's radius?
>
> ![Illustration for the example](../../resources/images/fig-020.svg)
>
> *Illustration for the example*

> [!SOLUTION]
> 1.  We’ve been given the area of a sector and its radius. Using the earlier theorem, $\text{Area }=\frac{1}{2}r^2 \theta$. Thus; $$150 \text{ cm}^2 = \frac{1}{2}(12 \text{ cm})^2 \theta=\frac{1}{2}(144  \text{ cm}^2)\theta=72\theta  \text{ cm}^2$$ If we make $\theta$ subject of the formula, $$\theta = \frac{150 \cancel{\text{ cm}^2}}{72 \cancel{\text{ cm}^2}}=2.083 \text{ rad}$$
>
> 2.  Since we have the radius given and the angle found in (a) above, using the earlier theorem, $$AB=12\times\frac{150}{72}=25 \text{ cm.}$$[^3]
>
> 3.  Once a sector is transformed into a cone, the arc length of the sector is eventually the circumference of the cone. From the figure, $AB$ will be a circle of radius $R$. Thus; $$2\pi R =25$$ And $$R=\frac{25}{2\pi} =3.98 \text{ cm}$$
>
> ![Illustration for the example part (c)](../../resources/images/fig-021.svg)
>
> *Illustration for the example part (c)*

