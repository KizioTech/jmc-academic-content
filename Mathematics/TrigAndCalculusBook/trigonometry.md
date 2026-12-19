---
id: mathematics.trigonometry.trigonometry
title: Trigonometry
subject: mathematics
topic: trigonometry
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: draft
language: en
description: Angles, trigonometric functions and their graphs, with core ideas and fully worked examples.
order: 1
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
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

## Trigonometric Functions

### Core Insights

#### Definitions of Trigonometric Functions

For any acute angle $\theta$, we can construct a right-angled triangle with one angle being $\theta$. The three sides of this triangle are called the **adjacent** (denoted by **adj**, which is the leg of the right-angled triangle that forms one side of the angle $\theta$), the **opposite** (denoted by **opp**, which is the leg of the right-angled triangle that is opposite the angle $\theta$, i.e. does not form part of the angle), and the **hypotenuse** (denoted by **hyp**, which is the longest side of the right-angled triangle).

> [!DEFINITION] Quick review
> In secondary mathematics, we looked at three primary trig functions, namely,
>
> 1.  Sine (denoted as $\sin$)
>
> 2.  Cosine (denoted as $\cos$)
>
> 3.  Tangent (denoted as $\tan$)

![Right-angled triangle with names of its three sides](../../resources/images/fig-022.svg)

*Right-angled triangle with names of its three sides*

From the figure, these functions were defined as follows. $$\text{\textbf{S}ine}=\frac{\text{\textbf{O}pposite}}{\text{\textbf{H}ypotenuse}}$$ $$\text{\textbf{C}osine}=\frac{\text{\textbf{A}djacent}}{\text{\textbf{H}ypotenuse}}$$ $$\text{\textbf{T}angent}=\frac{\text{\textbf{O}pposite}}{\text{\textbf{A}djacent}}$$

> [!NOTE] Point to Note
> If you look carefully, you will notice that the first letter of every word has been highlighted in bold. If you take out these letters in order from Sine through Tangent, they spell **SOHCAHTOA**, the acronym we use to recall these trig definitions easily.

> [!DEFINITION] Reciprocal Functions
> In this book, we will also look at three other functions that are expressed as reciprocals of the primary ones. These include;
>
> 1.  Secant (denoted as $\sec$)
>
> 2.  Cosecant (denoted as $\csc$)
>
> 3.  Cotangent (denoted as $\cot$)

As reciprocals, these trigonometric functions are defined as follows. $$\text{Secant}=\frac{1}{\text{Cosine}}=\frac{\text{Hypotenuse}}{\text{Adjacent}}$$ $$\text{Cosecant}=\frac{1}{\text{Sine}}=\frac{\text{Hypotenuse}}{\text{Adjacent}}$$ $$\text{Cotangent}=\frac{1}{\text{Tangent}}=\frac{\text{Adjacent}}{\text{Opposite}}$$ That means, in total, we have six trigonometric functions to be studied in this document.

#### Trigonometric Identities

> [!DEFINITION]
> In mathematics, an ***identity*** is an equation that holds for all values of the variables within its domain of definition. In trigonometry, identities are fundamental equations that express relationships between trigonometric functions and are valid for all angles where the functions are defined.

In secondary school mathematics, we deduced the relationship between the three basic trigonometric ratios, namely $\ sin$, $ \cos$, and $\tan$. In that context, we saw that the tangent of an angle equals the ratio of its sine to cosine. Mathematically; $$\tan x = \frac {\sin x}{\cos x}$$ for any given angle $x$ in the same measure[^4].

![image](../../resources/images/right-angled.webp)

<https://pressbooks.online.ucf.edu/app/uploads/sites/372/2021/04/CNX_UPhysics_00_EE_Triangle2_img.jpg>

From the figure, we used this particular diagram to deduce the said relationship [^5].

Earlier in this topic, we dealt with trigonometric ratios. And we discussed that some are reciprocals of others. We consider these to fall under identities too, as they help manipulate complicated identities in the Proving Identities section that follows. This means that the next three identities shall be, $$\sec x = \frac{1}{\cos x}$$ $$\csc x =\frac{1}{\sin x}$$ $$\cot x = \frac{1}{\tan x}$$ But from identity 1.1, we have a definition of $\tan x$. As such, we can redefine $\cot x$. That is, given, $$\cot x = \frac{1}{\tan x}$$ we will substitute. $$\cot x = \frac{1}{\frac{\sin x}{\cos x}}$$. After a few algebraic manipulations, you will obtain the following identity. $$\cot x = \frac{\cos x}{\sin x}$$

Now consider a diagram of a right-angled triangle inside the unit circle.

![image](../../resources/images/fig-023.svg)

Using SOHCAHTOA, $\sin x = \frac{y}{1}$ and $\cos x = \frac{x}{1}$ which means that, $\sin x = y$ and $\cos x = x$ respectively. From the Pythagorean theorem, $x^2+y^2=r^2$, which means $x^2+y^2=1$.

If we substitute $\sin x$ and $\cos x$ for $y$ and $x$ respectively, we get $$(\cos x)^2+(\sin x)^2=1$$ Therefore, the next trig identity and the most useful one is: $$\cos^2 x + \sin^2 x = 1$$

> [!NOTE] Points to Note
> Trigonometric functions raised to custom powers do not behave like most algebraic functions. For example, $(\cos \theta)^2$ is not equal to $\cos \theta^2$. As such,
>
> - The general option for the powers is as follows. $$(\cos x)^n=\cos ^n x$$ for all $n$.
>
> - This rule applies to all the trigonometric ratios.
>
> - All identities from the first one through the reciprocals remain true for all powers, except the Pythagorean identities, which only allow power $2$. That means, $\tan^2 x =\frac{\sin^2 x}{\cos^2 x}$ is true but $\cos x + \sin x = 1$ is not true.

From this identity, we will derive additional trig identities. We can generate other identities that follow the same Pythagorean idea. From $\cos^2 x + \sin^2 x = 1$, we will devide by $\cos^2 x$ which will give us $$\frac{\cancel{\cos^2 x}}{\cancel{\cos^2 x}} +\frac{\sin^2 x}{\cos^2 x}=\frac{1}{\cos^2 x}$$. At this point we know that $\frac{\sin^2 x}{\cos^2 x}=\tan^2 x$ and $\frac{1}{\cos^2 x}=\sec^2 x$. This means that the next identity is $$1+\tan^2 x = \sec^2 x$$

What if we divide by $\sin^2 x$? Here, we will get $$\frac{\cos^2 x}{\sin^2 x} +\frac{\cancel{\sin^2 x}}{\cancel{\sin^2 x}}=\frac{1}{\sin^2 x}$$. At this point we know that $\frac{\cos^2 x}{\sin^2 x}=\cot^2 x$ and $\frac{1}{\sin^2 x}=\csc^2 x$. If we substitute; $$\cot^2 x +1 = \csc^2 x$$ These are the eight trigonometric identities that will be used in this book. But memorising these identities might not be enough in some occasions. We are, therefore, required to understand the simple derivation used here. These identities will be used in many ways like solving trig equations and proving trigonometric identities.

> [!NOTE] ON PROVING TRIGONOMETRIC IDENTITIES
> *Proving trigonometric identities involves verifying that two sides of a given equation are equivalent for all valid values of the variable.*  
> Below are the general steps:
>
> 1.  Start with the more complex side of the equation.
>
> 2.  Simplify using basic trigonometric identities:
>
>     - Reciprocal identities: $\sec x = \frac{1}{\cos x}$, $\csc x = \frac{1}{\sin x}$, $\cot x = \frac{1}{\tan x}$.
>
>     - Pythagorean identities: $\sin^2 x + \cos^2 x = 1$, etc.
>
> 3.  Convert all trigonometric functions to $\sin x$ and $\cos x$, if necessary, to simplify expressions.
>
> 4.  Combine fractions, factorise, or use common denominators when appropriate.
>
> 5.  Compare the simplified expression with the other side to ensure equivalence.

### Worked Examples

> [!QUESTION]
> Prove that $1 + \tan^2 x = \sec^2 x$
>
> **Solution:**
>
> 1.  Start with the left-hand side (LHS): $1 + \tan^2 x$.
>
> 2.  Substitute $\tan^2 x$ using its definition in terms of $\sin x$ and $\cos x$: $$\tan^2 x = \frac{\sin^2 x}{\cos^2 x}.$$ Thus, $$1 + \tan^2 x = 1 + \frac{\sin^2 x}{\cos^2 x}.$$
>
> 3.  Combine terms using a common denominator: $$1 + \frac{\sin^2 x}{\cos^2 x} = \frac{\cos^2 x}{\cos^2 x} + \frac{\sin^2 x}{\cos^2 x}.$$
>
> 4.  Add the fractions: $$\frac{\cos^2 x + \sin^2 x}{\cos^2 x}.$$
>
> 5.  Apply the Pythagorean **identity** the equation $\cos^2 x + \sin^2 x = 1$: $$\frac{1}{\cos^2 x}.$$
>
> 6.  Recognise that $\frac{1}{\cos^2 x} = \sec^2 x$, which is the right-hand side (RHS).
>
> $$\text{Therefore, } 1 + \tan^2 x = \sec^2 x \, \text{is proven.}$$
>
> **Tips for Proving Identities.**
>
> - Always work on one side of the equation unless instructed otherwise.
>
> - Look for opportunities to factorise or use conjugates.
>
> - Check your steps carefully to avoid algebraic errors.
>
> - The side you choose doesn’t matter provided you support your manipulations. From personal experience, choosing a side that looks a little bit more complicated than the other helps because I think it’s harder to expand than to simplify (not always)
>

> [!SOLUTION]
> We will prove the identity by working on the Left-Hand Side (LHS).
>
> $$\text{LHS: } \sin \theta \tan \theta.$$ We know that $\tan \theta = \frac{\sin \theta}{\cos \theta}$. If we substitute this, we will get; $$\sin \theta \tan \theta = \sin \theta \cdot \frac{\sin \theta}{\cos \theta}.$$ which then simplifies to: $$\frac{\sin^2 \theta}{\cos \theta}.$$ But, if we look at $\cos^2 \theta+\sin^2 \theta=1$, we can make $\sin^2 \theta$ subject of the formula and we will get, $\sin^2 \theta=1-\cos^2 \theta$. Thus, $$\frac{\sin^2 \theta}{\cos \theta}=\frac{1-\cos^2 \theta}{\cos \theta}$$. And if we distribute the denominator, we will get $$\frac{1}{\cos \theta}-\frac{\cos^2 \theta}{\cos \theta}=\frac{1}{\cos \theta}-\frac{\cancel{\cos \theta} \cdot \cos \theta}{\cancel{\cos \theta}}$$ Since we all know from **identity** that $\frac{1}{\cos \theta}=\sec \theta$, we will finalise this by plugging this into the main identity. Therefore, $$\frac{1}{\cos \theta}-\cos \theta=\sec \theta - \cos \theta$$ and this is equal to the **Right Hand Side (RHS)** and it’s now proved.  
>
> What if you decide to prove this from the **Right Hand Side (RHS)**? No problem!!!
>
> $$\text{RHS: } \sec \theta - \cos \theta$$ We know that we can eliminate $\sec \theta$ by substituting its equivalence. Hence, $$\frac{1}{\cos \theta}-\cos \theta$$ Use $\cos \theta$ as a common denominator, combine the two fractions. Here, we will get $$\frac{1-\cos^2 \theta}{\cos \theta}$$.  
> From the Pythagorean identity $\sin^2 \theta+\cos^2 \theta=1$, we saw that, $1-\cos^2 \theta=\sin^2 \theta$. If we substitute, we will get;$$\frac{\sin^2 \theta}{\cos \theta.}$$. Next, we will distribute the numerator. $$\frac{\sin \theta \cdot \sin \theta}{\cos \theta}=\sin \theta \cdot \frac{\sin \theta}{\cos \theta}$$ From **identity** the equation, we saw that $\frac{\sin \theta}{\cos \theta}=\tan \theta$. Therefore, $$\sin \theta \cdot \frac{\sin \theta}{\cos \theta}=\sin \theta \tan \theta=\text{LHS}$$ Hence this has been proved from RHS.[^6]

> [!QUESTION]
> Prove that $(\cot \theta - \csc \theta)^2 = \frac{1 - \cos \theta}{1 + \cos \theta}$

> [!SOLUTION]
> We will simplify the Left-Hand Side (LHS) to match the Right-Hand Side (RHS).
>
> **Start with LHS** $$\text{LHS: } (\cot \theta - \csc \theta)^2.$$ At this point we already know the following equivalences: $\cot \theta = \frac{\cos \theta}{\sin \theta}$ and $\csc \theta = \frac{1}{\sin \theta}$, If we substitute, we will get: $$(\cot \theta - \csc \theta)^2 = \left(\frac{\cos \theta}{\sin \theta} - \frac{1}{\sin \theta}\right)^2.$$ Using $\sin \theta$ as the common denominator, Combine terms: $$\left(\frac{\cos \theta - 1}{\sin \theta}\right)^2.$$ Now we will Simplify: $$\frac{(\cos \theta - 1)^2}{\sin^2 \theta}.$$ At this point we start with highlighting that $(\cos \theta - 1)^2=(1-\cos \theta)^2$ [^7] As such, we can factorise $(\cos \theta - 1)^2$ into $(1-\cos\theta)(1 -\cos \theta)$. $$\frac{(1-\cos\theta)(1 -\cos \theta)}{\sin^2 \theta}.$$ Since $\sin^2 \theta$ can be written as $1-\cos^2 \theta$ which is a difference of squares[^8], we are going to write it as $(1+\cos \theta)(1-\cos \theta)$. Thus, $$\frac{(1-\cos\theta)(1 -\cos \theta)}{\sin^2 \theta}=\frac{(1-\cos\theta)\cancel{(1 -\cos \theta)}}{(1+\cos \theta)\cancel{(1-\cos \theta)}}=\frac{1-\cos \theta}{1+\cos \theta}=\text{RHS}$$ Hence, this identity is proved from the Left Hand Side.  
>
> If we prove it from the Right Hand Side (RHS),
>
> $$\text{RHS:} \frac{1-\cos \theta}{1+\cos \theta}$$ Do you remember the concept of Rationalising a denominator[^9] in Surds? Here, we multiply the numerator and denominator by the conjugate of $(1+\cos \theta)$, which is $(1-\cos \theta)$. $$\frac{1-\cos \theta}{1+\cos \theta}\cdot\frac{1-\cos \theta}{1-\cos \theta}$$ Knowing that the denominator is a difference of squares, we will simplify it as follows: $$\frac{(1-\cos \theta)^2}{1-\cos^2 \theta}$$ At this point we know that $1-\cos^2 \theta=\sin^2 \theta$; we will simplify as follows. $$\frac{(1-\cos \theta)^2}{\sin^2 \theta}=\frac{(1-\cos \theta)^2}{(\sin \theta)^2}=\left(\frac{1-\cos \theta}{\sin \theta} \right)^2 =\left(\frac{1}{\sin \theta}-\frac{\cos \theta}{\sin \theta} \right)^2$$
>
> Since $\frac{1}{\sin \theta}=\csc\theta$ and $\frac{\cos \theta}{\sin \theta}=\cot\theta$; $$\boxed{(\csc \theta-\cot \theta)^2=(\cot \theta-\csc \theta)^2}=\text{LHS}$$.
>
> This is also proved from the Right Hand Side (RHS)

> [!QUESTION]
> Prove that $\tan^2 \theta - \sin^2 \theta = \tan^2 \theta \sin^2 \theta$.

> [!SOLUTION]
> Start with the left-hand side (LHS): $$\text{LHS: } \tan^2 \theta - \sin^2 \theta.$$
>
> Substitute $\tan^2 \theta = \frac{\sin^2 \theta}{\cos^2 \theta}$: $$\frac{\sin^2 \theta}{\cos^2 \theta} - \sin^2 \theta.$$
>
> Write $\sin^2 \theta$ with the denominator $\cos^2 \theta$: $$\frac{\sin^2 \theta}{\cos^2 \theta} - \frac{\sin^2 \theta \cos^2 \theta}{\cos^2 \theta}.$$
>
> Combine terms over the common denominator: $$\frac{\sin^2 \theta - \sin^2 \theta \cos^2 \theta}{\cos^2 \theta}.$$
>
> Factor out $\sin^2 \theta$: $$\frac{\sin^2 \theta (1 - \cos^2 \theta)}{\cos^2 \theta}.$$
>
> From $1 - \cos^2 \theta = \sin^2 \theta$, substitute: $$\frac{\sin^2 \theta \cdot \sin^2 \theta}{\cos^2 \theta}.$$
>
> Simplify: $$\frac{\sin^4 \theta}{\cos^2 \theta}.$$
>
> Rewrite as: $$\tan^2 \theta \sin^2 \theta.$$
>
> Thus, the LHS is equal to the RHS: $$\boxed{\tan^2 \theta - \sin^2 \theta = \tan^2 \theta \sin^2 \theta.}$$

> [!QUESTION]
> Prove that $\frac{\sin x}{\csc x} + \frac{\cos x}{\sec x} = 1$.

> [!SOLUTION]
> Start with the left-hand side (LHS): $$\text{LHS: } \frac{\sin x}{\csc x} + \frac{\cos x}{\sec x}.$$
>
> Substitute $\csc x = \frac{1}{\sin x}$ and $\sec x = \frac{1}{\cos x}$: $$\frac{\sin x}{\frac{1}{\sin x}} + \frac{\cos x}{\frac{1}{\cos x}}.$$
>
> Simplify each term: $$\sin x \cdot \sin x + \cos x \cdot \cos x.$$
>
> This becomes: $$\sin^2 x + \cos^2 x.$$
>
> From the Pythagorean identity: $$\sin^2 x + \cos^2 x = 1.$$
>
> Thus: $$\boxed{\frac{\sin x}{\csc x} + \frac{\cos x}{\sec x} = 1.}$$

> [!QUESTION]
> Prove that $\frac{\csc^2 \theta}{1 + \tan^2 \theta} = \cot^2 \theta$

> [!SOLUTION]
> We will simplify the Left-Hand Side (LHS) to match the Right-Hand Side (RHS).
>
> **Start with LHS:** $$\text{LHS: } \frac{\csc^2 \theta}{1 + \tan^2 \theta}.$$ Recall the identities: $$\csc^2 \theta = \frac{1}{\sin^2 \theta} \quad \text{and} \quad 1 + \tan^2 \theta = \sec^2 \theta.$$ Substitute these into the expression: $$\frac{\csc^2 \theta}{1 + \tan^2 \theta} = \frac{\frac{1}{\sin^2 \theta}}{\sec^2 \theta}.$$ Using $\sec^2 \theta = \frac{1}{\cos^2 \theta}$, the expression becomes: $$\frac{\frac{1}{\sin^2 \theta}}{\frac{1}{\cos^2 \theta}} = \frac{\cos^2 \theta}{\sin^2 \theta}.$$ This simplifies to: $$\cot^2 \theta.$$ Hence: $$\boxed{\frac{\csc^2 \theta}{1 + \tan^2 \theta} = \cot^2 \theta}.$$

> [!QUESTION]
> Prove that $\cot x + \tan x = \csc x \sec x$

> [!SOLUTION]
> We will simplify the Left-Hand Side (LHS) to match the Right-Hand Side (RHS).
>
> **Start with LHS:** $$\text{LHS: } \cot x + \tan x.$$ Recall the definitions: $$\cot x = \frac{\cos x}{\sin x}, \quad \tan x = \frac{\sin x}{\cos x}.$$ Substitute these into the expression: $$\cot x + \tan x = \frac{\cos x}{\sin x} + \frac{\sin x}{\cos x}.$$ Combine terms using a common denominator: $$\frac{\cos^2 x + \sin^2 x}{\sin x \cos x}.$$ Using $\cos^2 x + \sin^2 x = 1$, the numerator becomes: $$\frac{1}{\sin x \cos x}.$$ Finally: $$\frac{1}{\sin x \cos x} = \csc x \sec x.$$ Hence: $$\boxed{\cot x + \tan x = \csc x \sec x}.$$

> [!QUESTION]
> Prove that $(\cos \phi + \sin \phi)^2 + (\cos \phi - \sin \phi)^2 = 2$

> [!SOLUTION]
> We will simplify the Left-Hand Side (LHS) to match the Right-Hand Side (RHS).
>
> **Start with LHS:** $$\text{LHS: } (\cos \phi + \sin \phi)^2 + (\cos \phi - \sin \phi)^2.$$ Expand each term using the binomial expansion: $$(\cos \phi + \sin \phi)^2 = \cos^2 \phi + 2\cos \phi \sin \phi + \sin^2 \phi,$$ $$(\cos \phi - \sin \phi)^2 = \cos^2 \phi - 2\cos \phi \sin \phi + \sin^2 \phi.$$ Add the two results: $$\cos^2 \phi + 2\cos \phi \sin \phi + \sin^2 \phi + \cos^2 \phi - 2\cos \phi \sin \phi + \sin^2 \phi.$$ Combine like terms: $$2\cos^2 \phi + 2\sin^2 \phi.$$ Using $\cos^2 \phi + \sin^2 \phi = 1$, this simplifies to: $$2(1) = 2.$$ Hence: $$\boxed{(\cos \phi + \sin \phi)^2 + (\cos \phi - \sin \phi)^2 = 2}.$$

> [!QUESTION]
> Prove that $\frac{1}{1 - \sin \theta} + \frac{1}{1 + \sin \theta} = 2 \sec^2 \theta$

> [!SOLUTION]
> We will simplify the Left-Hand Side (LHS) to match the Right-Hand Side (RHS).
>
> **Start with LHS:** $$\text{LHS: } \frac{1}{1 - \sin \theta} + \frac{1}{1 + \sin \theta}.$$ Combine terms using a common denominator: $$\frac{(1 + \sin \theta) + (1 - \sin \theta)}{(1 - \sin \theta)(1 + \sin \theta)}.$$ The numerator simplifies to: $$2,$$ and the denominator becomes: $$1 - \sin^2 \theta = \cos^2 \theta.$$ Thus: $$\frac{2}{\cos^2 \theta}.$$ Using $\sec^2 \theta = \frac{1}{\cos^2 \theta}$, this simplifies to: $$2 \sec^2 \theta.$$ Hence: $$\boxed{\frac{1}{1 - \sin \theta} + \frac{1}{1 + \sin \theta} = 2 \sec^2 \theta}.$$

## Trigonometric Equations

### Core Insights

#### Quadrants and Their Signs

As we measure angles from $0^\circ$ to $360^\circ$, we form a plane that can be divided into four equal quadrants using the $x- \text{ and } y- \text{ axis}$. In these quadrants, the behaviour of trig functions differs. For example if you enter, $\sin 30^\circ$ or $\sin 150^\circ$ into a calculator you will get $+\frac{1}{2}$. But if you do the same with $210^\circ \text{ or } 330^\circ$, you will get $-\frac{1}{2}$. You can notice that the values are positive for some angles and negative for others. But it’s the same **sine**, isn’t it?  
Consider the figure of a unit circle (radius $=1$);

![Quadrants and their Signs](../../resources/images/fig-024.svg)

*Quadrants and their Signs*

Using **SOHCAHTOA**, you can define sine, cosine and tangent of $\theta$ across the quadrants as follows.  
**QUADRANT I:** For all angles between $0^\circ \text{ and } 90^\circ$: $$\left.
\begin{aligned}
    &\sin \theta = \frac{y}{r} = \frac{y}{1} = y, \\
    &\cos \theta = \frac{x}{r} = \frac{x}{1} = x, \\
    &\tan \theta = \frac{y}{x}.
\end{aligned}
\right\} \text{All Trig Functions are Positive in this quadrant.}$$

**QUADRANT II:** For all angles between $90^\circ \text{ and } 180^\circ$: $$\left.
\begin{aligned}
    &\sin \theta = \frac{y}{r} = \frac{y}{1} = y, \\
    &\cos \theta = \frac{-x}{r} = \frac{-x}{1} = -x, \\
    &\tan \theta = \frac{y}{-x}.
\end{aligned}
\right\} \text{Only Sine is Positive; Cosine and Tangent are Negative.}$$

**QUADRANT III:** For all angles between $180^\circ \text{ and } 270^\circ$: $$\left.
\begin{aligned}
    &\sin \theta = \frac{-y}{r} = \frac{-y}{1} = -y, \\
    &\cos \theta = \frac{-x}{r} = \frac{-x}{1} = -x, \\
    &\tan \theta = \frac{-y}{-x} = \frac{y}{x}.
\end{aligned}
\right\} \text{Only Tangent is Positive; Sine and Cosine are Negative.}$$

**QUADRANT IV:** For all angles between $270^\circ \text{ and } 360^\circ$: $$\left.
\begin{aligned}
    &\sin \theta = \frac{-y}{r} = \frac{-y}{1} = -y, \\
    &\cos \theta = \frac{x}{r} = \frac{x}{1} = x, \\
    &\tan \theta = \frac{-y}{x}.
\end{aligned}
\right\} \text{Only Cosine is Positive; Sine and Tangent are Negative.}$$

The above facts also correspond to the reciprocal functions associated with such primary ones. That is, the quadrants in which Sine, Cosine and Tangent are positive are also the quadrants in which Cosecant, Secant and Cotangent are positive, respectively.

> [!NOTE] SUMMARY
> Here, we will add quadrant labels for easy follow-up and recall when solving equations that require these quadrant signs of trig functions.
>
> 1.  In **QUADRANT I**, all the trig functions are **positive**. We will therefore label this **A**.
>
> 2.  In **QUADRANT II**, only **Sine** and its reciprocal (** cosecant **) are positive. We will label this with **S**.
>
> 3.  In **QUADRANT III**, only tangent and its reciprocal (Cotangent) are positive. We will label this with **T**.
>
> 4.  In **QUADRANT IV**, only **Cosine** and its reciprocal (Secant) are positive. We will label this **C**
>
> **NOTE:** If you arrange the labels in the order, $\text{IV}\to \text{I} \to\text{II}\to\text{III}$, we spell out **C.A.S.T** as shown in the figure.

![Signs of Trigonometric Functions Across the Quadrants](../../resources/images/fig-025.svg)

*Signs of Trigonometric Functions Across the Quadrants*

*The C.A.S.T. Table - The Table Showing Signs of Trigonometric Functions Across Quadrants*

| QUADRANT |               RANGE               | $\sin$ | $\cos$ | $\tan$ | $\csc$ | $\sec$ | $\cot$ |
|:--------:|:---------------------------------:|:------:|:------:|:------:|:------:|:------:|:------:|
|    I     |  $0^\circ \text{ to } 90^\circ$   |   \+   |   \+   |   \+   |   \+   |   \+   |   \+   |
|    II    | $90^\circ \text{ to } 180^\circ$  |   \+   |   \-   |   \-   |   \+   |   \-   |   \-   |
|   III    | $180^\circ \text{ to } 270^\circ$ |   \-   |   \-   |   \+   |   \-   |   \-   |   \+   |
|    IV    | $270^\circ \text{ to } 360^\circ$ |   \-   |   \+   |   \-   |   \-   |   \+   |   \-   |

#### The Range of Trigonometric Functions

> [!DEFINITION]
> Recall;
>
> - **Domain:** The complete set of all possible input values (usually represented by $x$) for which the function is defined.
>
> - **Range:** The complete set of all possible output values (usually represented by $y$) that the function can produce.

From College Algebra, we know that for sine and cosine, every known angle is part of the domain. Consider the figure

![The Range of Trigonometric Functions](../../resources/images/fig-026.svg)

*The Range of Trigonometric Functions*

Using Pythagoras theorem, $x^2 + y^2 = r^2$. From this, we know that $$x^2 \leq r^2 \text{ and } y^2 \leq r^2$$ If we take roots everywhere; $$-r \leq x \leq r \text{ and } -r \leq y \leq r$$ Which when divided by $r$ $$-1 \leq \frac{x}{r} \leq 1 \text{ and } -1 \leq \frac{y}{r} \leq 1$$ From definitions of trigonometric functions, $\sin \alpha = \frac{y}{r} \text{ and } \cos \alpha=\frac{x}{r}$. Thus $$-1 \leq \cos \alpha \leq 1 \text{ and } -1 \leq \sin \alpha \leq 1$$

From these, you can easily derive the ranges of $\csc \text{ and } \sec$ by applying reciprocals and basic algebraic manipulations.  
  
For **tangent**, we know it can be expressed as the ratio of **sine** to **cosine**. Hence, its value won’t exist for any angle whose cosine is zero. This is because, for those angles, we would be dividing by zero, which is impossible, and tangent will increase or decrease without bounds toward infinity ($\infty$).  
Therefore, for tangent, the domain consists of all angles $\alpha$ such that $\cos \alpha \neq 0$, while the range is $-\infty < \tan \alpha < +\infty$.

#### Confunctions

> [!DEFINITION]
> Cofunctions are pairs of trigonometric functions that have equal values when their arguments are complementary angles. Cofunction identities are trigonometric identities that show a relationship between trigonometric functions and complementary angles (angles that add up to $90^\circ$).

Consider the figure;

![Confunctions and Complementary Angles](../../resources/images/fig-027.svg)

* Co-functions and Complementary Angles*

Since the sum of the angles in a triangle is $180^\circ$, $\theta + \ alpha = 90^\circ$.That is, $\theta = 90^\circ - \alpha \text{ and } \alpha = 90^\circ - \theta$. From the figure; $$\sin \theta = \frac{a}{c} \text{ and } \cos \alpha = \frac{a}{b}$$. From this, we see that $\sin \theta = \cos \alpha$. Thus

$$\text{Substituting }\alpha = 90^\circ - \theta \text{ and } \theta = 90^\circ - \alpha \left\{
\begin{aligned}
    &\sin \theta = \cos (90^\circ - \theta)\\
    &\cos \alpha = \sin (90^\circ - \alpha)
\end{aligned}
\right.$$

This is the first set of cofunctions. From this, we can create 6 sets of cofunctions in total.

1.  Sine and **Co**sine $$\begin{aligned}
                &\sin \theta = \cos (90^\circ - \theta)\\
                &\cos \theta = \sin (90^\circ - \theta)
            \end{aligned}$$

2.  Secant and **Co**secant $$\begin{aligned}
                &\sec \theta = \csc (90^\circ - \theta)\\
                &\csc \theta = \sec (90^\circ - \theta)
            \end{aligned}$$

3.  Tangent and **Co**tangent $$\begin{aligned}
                &\tan \theta = \cot (90^\circ - \theta)\\
                &\cot \theta = \tan (90^\circ - \theta)
            \end{aligned}$$

**NOTE:** The **CO** in the trig functions means that those various functions are cofunctions. If you are working in radians, replace $90^\circ$ with $\frac{\pi}{2}$.

#### Trigonometric Functions and Quadrantal Angles

In the earlier sections of this document, we looked at quadrantal angles (the figure). You may use a unit circle to determine these values. The results are presented in the table below. If you consider the unit circle in standard position, you will notice that the quadrantal angles have values of only the radius, since the $x$ or $y$ value is 0 at that point.

|  $\theta$   | $\sin \theta$ | $\cos \theta$ | $\tan \theta$ | $\sec \theta$ | $\csc \theta$ | $\cot \theta$ |
|:-----------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
|  $0^\circ$  |      $0$      |      $1$      |      $0$      |      $1$      |   Undefined   |   Undefined   |
| $90^\circ$  |      $1$      |      $0$      |   undefined   |   Undefined   |      $1$      |      $1$      |
| $180^\circ$ |      $0$      |     $-1$      |      $0$      |     $-1$      |   Undefined   |   Undefined   |
| $270^\circ$ |     $-1$      |      $0$      |   Undefined   |   Undefined   |     $-1$      |      $1$      |
| $360^\circ$ |      $0$      |      $1$      |      $0$      |      $1$      |   Undefined   |   Undefined   |

#### Values of Trig Functions for Special Angles

**Special Angles** consists of $30^\circ$, $45^\circ$ and $60^\circ$. These are widely and commonly used in Mathematics. Their ratios are neat and, at worst, involve at most one root. The values of these special angles are found using two different types of triangles.

1.  **Isosceles Right-Angles Triangle** of adjacent sides $1$ unit each and the other $2$ angles are $45^\circ$ each. Use the Pythagorean theorem to find the length of the hypotenuse.

2.  **Equilateral Triangle** of sides $2$ units long. Remember that the sum of the angles in a triangle is $180^\circ$, so each angle in this triangle measures $60^\circ$. Then, a bisector of one angle bisects the opposite side. Using the Pythagorean theorem, find the length of the new line and keep it rolling.

Consider the figure:

![Special Angles](../../resources/images/fig-028.svg)

*Special Angles*

1.  Values of $45^\circ \text{ or } \frac{\pi}{4} \text{ rad}$  
    The figure (a) is a right-angled isosceles triangle. In this case, we will notice the following.

    $$\begin{aligned}
                &\sin 45^\circ = \frac{1}{\sqrt{2}}\\
                &\cos 45^\circ = \frac{1}{\sqrt{2}}\\
                &\tan 45^\circ = 1 
            \end{aligned}$$

2.  Values of $30^\circ \text{ and } 60^\circ$ or $\frac{\pi}{6} \text{ and } \frac{\pi}{3}$  
    Figure (b) is an equilateral triangle that has been bisected. From this, after knowing that $30^\circ \text{ and } 60^\circ$ are complementary angles and Sine and cosine are cofunctions, we can see that: $$\begin{aligned}
                &\sin 30^\circ = \cos 60^\circ=\frac{1}{2}\\
                &\sin 60^\circ = \cos 30^\circ = \frac{\sqrt{3}}{2}\\
                &\tan 30^\circ = \frac{1}{\sqrt{3}}, \tan 60^\circ = \sqrt{3}
            \end{aligned}$$

From these, the reciprocal of each ratio gives the values of secant, cosecant and cotangent for the special angles.

> [!NOTE] Tricks and General Knowledge
> Deriving these values from scratch is fun and smart, but in an exam you might not have time to do that; therefore, you might be forced to memorise them, which is also not reliable. So why not use a calculator instead?
>
> 1.  Three-line-display calculators like **CASIO** (not every version of Casio) have advanced programming that gives you all the values of special angles in fraction and root forms.
>
> 2.  Other basic calculators provide these values as long decimals, which are not easy to convert to fraction and root form.
>
>     1.  Start by finding the ratio on your calculator. For example, $\sin 60^\circ=0.86602540378443864676372317075294$
>
>     2.  Without clicking the cancel button, then square the result. This removes the conceptual roots entirely and gives you a fraction. In this case, $\frac{3}{4}$
>
>     3.  Assign your own roots for the new fraction for both the numerator and denominator. In this example, $\frac{\sqrt{3}}{\sqrt{4}}=\frac{\sqrt{3}}{2}$

#### Negative Angles

**Negative Angles** are angles that are measured in a clockwise direction. Consider the figure of a unit circle.

![Negative angles](../../resources/images/fig-029.svg)

*Negative angles*

From the figure, we see that: $$\begin{aligned}
    \cos(-\theta) &= x = \cos \theta, \\
    \sin(-\theta) &= -y = -\sin \theta \quad \text{since } \sin \theta = y, \\
    \tan(-\theta) &= \frac{-y}{x} = -\tan \theta \quad \text{since } \tan \theta = \frac{y}{x}.
\end{aligned}$$

In general, $$\begin{aligned}
        \cos(-\theta) &= \cos \theta, \\
        \sin(-\theta) &= -\sin \theta, \\
        \tan(-\theta) &= -\tan \theta.
    \end{aligned}$$

From these results, we can conclude that the cosine function is an **even** function, whereas the sine and tangent functions are **odd** functions.

#### Solving Trigonometric Equations

In secondary school mathematics, we learnt how to find an angle that corresponds to a certain ratio using the inverse of a given trigonometric function. For example, given that $\cos \theta = \frac{1}{\sqrt{2}}$, we found that $\theta=\cos^{-1} \left(\frac{1}{\sqrt{2}}\right)=45^\circ$. This process normally involves a calculator, and angles are typically found only in the first quadrant.  
  
But trigonometric functions are periodic; their values repeat, and for sine and cosine, the values range between $-1$ and $1$ as the angles increase from $0^\circ \text{ to } 360^\circ$ [^10]. Because of this, angles in other quadrants have the same ratios as the angles we find in the first quadrant [^11]. For example, $\sin 30^\circ = \sin 150^\circ=\frac{1}{2}$ despite the fact that $30^\circ \text{ text } 60^\circ$ are from two different quadrants. Finding these angles from other quadrants that relate to angles in the first quadrant is the new challenge to deal with, and we will be using the the theorem

> [!THEOREM]
> Given an angle $\theta^{(I)}$ in quadrant I, below is how to find the corresponding angles in every other quadrant. $$\begin{aligned}
>         &\theta^{(II)}=180^\circ - \theta ^{(I)} \quad \text{ or } \quad \theta^{(II)}=\pi - \theta ^{(I)}\\
>         &\theta^{(III)}=180^\circ + \theta ^{(I)} \quad \text{ or } \quad \theta^{(III)}=\pi + \theta ^{(I)}\\
>         &\theta^{(IV)}=360^\circ - \theta ^{(I)} \quad \text{ or } \quad \theta^{(IV)}=2\pi - \theta ^{(I)}
>     \end{aligned}$$

We apply everything in the segment above to solve the trig equations, following these simple points.

> [!NOTE] Solving Trig Equations
> This process is for solving single trig equations like $\sin \theta = k \text{ , } \cos \theta = k \text{ and }\tan \theta = k$ where $k$ is a constant.
>
> 1. Find the trig inverse of k. This will give you an angle in the first quadrant. If $k$ is negative, remove the negative first and find the angle in the first quadrant (this angle is not part of the final solution).
>
> 2. Check the quadrants that correspond to the trig function given and the sign of $k$.
>
> 3. Using the quadrantal equations in the theorem, find the other angles and present your solutions with all angles in a given range.
>
> **NOTE:** If the equations are compound and not single, simplify them using any suitable algebraic manipulations into their simplest single equations.

### Worked Examples

> [!QUESTION]
> Solve $\sin \theta = \frac{1}{3}$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> Firstly, we will take the inverse sine of $\frac{1}{3}$: $$\theta_1 = \sin^{-1}\left(\frac{1}{3}\right) = 19.47^\circ$$ Since sine is positive in the first and second quadrants and using $\theta^{(II)}=180^\circ - \theta ^{(I)}$ from the theorem: $$\theta_2 = 180^\circ - 19.47^\circ = 160.53^\circ$$ Therefore, the solutions are: $$\boxed{\theta = 19.47^\circ, 160.53^\circ}$$

> [!QUESTION]
> Solve $\cos \theta = -0.35$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> Take the inverse cosine of $0.35$: $$\theta_1 = \ cos^ {-1} (0.35) \approx 69.51^\circ$$ It’s important to note that this is not part of the solution; it's a reference to help us find the solutions. Since the ratio $-0.35$ is negative and cosine is negative in the second and third quadrants, we will use the theorem to find angles that correspond to $69^\circ$ in the second and third quadrants: $$\begin{aligned}
>     &\theta_2 = 180^\circ-\theta_1 = 180^\circ-69.51^\circ=110.49^\circ\\
>     &\theta_3 = 180^\circ + \theta_1 = 180^\circ+69.51^\circ = 249.51^\circ
> \end{aligned}$$ Therefore, the solutions are: $$\boxed{\theta = 110.49^\circ, 249.51^\circ}$$[^12]

> [!QUESTION]
> Solve $\tan \theta = 1.15$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> Taking the inverse tangent: $$\theta_1 = \tan^{-1}(1.15) \approx 48.99^\circ$$ Since tangent is positive in the first and third quadrants, using the formula for the third quadrant: $$\theta_2 = 180^\circ + 48.99^\circ = 228.99^\circ$$ Therefore, the solutions are: $$\boxed{\theta = 48.99^\circ, 228.99^\circ}$$

> [!QUESTION]
> Solve $5 \sin^2 \theta = 2 \sin \theta$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> This is not a single equation. As such, we will simplify it. Firstly, Rewrite the equation: $$5 \sin^2 \theta - 2 \sin \theta = 0$$[^13] This is a quadratic equation since the highest power is $2$. Therefore, factorise $$\sin \theta \left( 5 \sin \theta - 2 \right) = 0$$ Thus: $$\sin \theta = 0 \quad \text{or} \quad \sin \theta = \frac{2}{5} = 0.4$$ At this point, we have two sine equations. This means the final solution includes angles that satisfy both.  
> If $\sin \theta = 0$, we can use the values of quadrantal angles from the table: $$\theta = 0^\circ, 180^\circ$$ On the other hand, if $\sin \theta = 0.4$: $$\theta_1 = \sin^{-1}(0.4) \approx 23.58^\circ$$ Since sine is positive in the first and second quadrants: $$\theta_2 = 180^\circ - 23.58^\circ = 156.42^\circ$$ Therefore, the solutions are: $$\boxed{\theta = 0^\circ, 23.58^\circ, 156.42^\circ, 180^\circ}$$

> [!QUESTION]
> Solve $\sec \theta = 2.07$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> Recall **Identity the equation** $\sec \theta = \frac{1}{\cos \theta}$. Thus: $$\cos \theta = \frac{1}{2.07} \approx 0.4831$$ Taking the inverse cosine of $0.4831$: $$\theta_1 = \cos^{-1}(0.4831) \approx 61.11^\circ$$ Since cosine is positive in the first and fourth quadrants: $$\theta_2 = 360^\circ - 61.16^\circ = 298.84^\circ$$ Therefore, the solutions are: $$\boxed{\theta = 61.16^\circ, 298.84^\circ}$$

> [!QUESTION]
> Solve $6 \sin^2 \theta + 7 \sin \theta + 2 = 0$ for $0^\circ \leq \theta \leq 360^\circ$

> [!SOLUTION]
> Rewrite the quadratic equation: $$6 \sin^2 \theta + 7 \sin \theta + 2 = 0$$ This equation can be factorised since factors of $12$ that add up to 7 are $4 \text{ and } 3$ but lets try something different. Use the quadratic formula: $$\sin \theta = \frac{-7 \pm \sqrt{7^2 - 4(6)(2)}}{2(6)}$$ Simplify: $$\sin \theta = \frac{-7 \pm \sqrt{49 - 48}}{12} = \frac{-7 \pm 1}{12}$$ $$\sin \theta = -\frac{6}{12} = -\frac{1}{2}, \quad \sin \theta = -\frac{8}{12} = -\frac{2}{3}$$ For $\sin \theta = -\frac{1}{2}$, firstly remove the negative sign: $$\theta = \sin^{-1} \frac{1}{2} = 30^\circ$$ Since sine is negative in third and fourth quadrants, $$\begin{aligned}
>     &\theta_3 = 180^\circ + 30^\circ=210^\circ\\
>     &\theta_4 = 360^\circ - 30^\circ = 330^\circ
> \end{aligned}$$ For $\sin \theta = -\frac{2}{3}$: $$\theta_1 = \sin^{-1}\left(\frac{2}{3}\right) \approx 41.81^\circ$$ Finding negative equivalents: $$\begin{aligned}
>     &\theta_2 = 180^\circ + 41.81^\circ = 221.81^\circ\\
>     &\theta_4 = 360^\circ - 41.81^\circ = 318.19^\circ
> \end{aligned}$$ Therefore, $$\boxed{\theta = 210^\circ, 330^\circ, 221.81^\circ, 318.19^\circ}$$

> [!QUESTION]
> Solve $2 \sec^2 x = 3 - 5 \sec x$ for $0 \leq x \leq 2\pi$.

> [!SOLUTION]
> First, rewrite the equation as: $$2 \sec^2 x + 5 \sec x - 3 = 0.$$
>
> Let $y = \sec x$. The equation becomes a quadratic: $$2y^2 + 5y - 3 = 0.$$
>
> Factorise $2y^2 + 5y - 3$. Find two numbers that multiply to $-6$ and add to $5$: $6$ and $-1$. Rewrite $5y$: $$2y^2 + 6y - y - 3 = 0.$$
>
> Group and factorise: $$(2y^2 + 6y) - (y + 3) = 0 \quad \implies \quad 2y(y + 3) - 1(y + 3) = 0.$$
>
> Factor out $(y + 3)$: $$(2y - 1)(y + 3) = 0.$$
>
> Solve for $y$: $$2y - 1 = 0 \quad \implies \quad y = \frac{1}{2}, \quad y + 3 = 0 \quad \implies \quad y = -3.$$
>
> Return to $\sec x$: $$\sec x = \frac{1}{2} \quad \text{(invalid, as \( \sec x \geq 1 \text{ or } \sec x \leq -1 \))}.$$ $$\sec x = -3 \quad \implies \quad \cos x = -\frac{1}{3}.$$
>
> Find $x$ using $\cos x = -\frac{1}{3}$. The cosine function is negative in the second and third quadrants. First, find the reference angle: $$\theta_{\text{ref}} = \cos^{-1}\left(\frac{1}{3}\right).$$
>
> Using a calculator: $$\theta_{\text{ref}} \approx 1.2310 \, \text{radians}.$$
>
> Now find the solutions: $$x = \pi - \theta_{\text{ref}} \quad \text{(second quadrant)} \quad \implies \quad x \approx \pi - 1.2310 \approx 1.9106.$$ $$x = \pi + \theta_{\text{ref}} \quad \text{(third quadrant)} \quad \implies \quad x \approx \pi + 1.2310 \approx 4.3726.$$
>
> **Final Answer:**
>
> $$\boxed{x \approx 1.9106 \, \text{radians}, \, x \approx 4.3726 \, \text{radians}.}$$

> [!QUESTION]
> Solve the following equations for $\theta$ in the range $0 \leq \theta \leq 2\pi$:
>
> 1.  $2\sin\theta = \tan\theta$
>
> 2.  $2\sin\theta\cos\theta + \sin\theta = 0$
>
> 3.  $5\cos\theta - 4\sin^2\theta = 2$
>
> 4.  $4\csc^2\theta - 7 = 4\cot\theta$
>
> 5.  $5\cos\theta - \sec\theta = 4$
>
> 6.  $4\sec^2\theta - 3\tan\theta = 5$
>
> 7.  $3\cot 2\theta + 2\sin 2\theta = 0$
>
> 8.  $\cos\left(2\theta - \frac{\pi}{4}\right) = 0$
>
> 9.  $\tan(\theta - \pi/3) = 0$

> [!SOLUTION]
> 1.  $2\sin\theta = \tan\theta$
>
>     We know that $\tan\theta = \frac{\sin\theta}{\cos\theta}$. Substituting this gives: $$2\sin\theta = \frac{\sin\theta}{\cos\theta}.$$ Multiplying through by $\cos\theta$ (for $\cos\theta \neq 0$): $$2\sin\theta\cos\theta = \sin\theta.$$ Rearrange and factorise $$\sin\theta(2\cos\theta - 1) = 0.$$ Thus: $$\sin\theta = 0 \quad \text{or} \quad 2\cos\theta - 1 = 0.$$ For $\sin\theta = 0$: $$\theta = 0, \pi, 2\pi.$$ For $\cos\theta = \frac{1}{2}$: $$\theta = \frac{\pi}{3}, \frac{5\pi}{3}.$$ Final solution: $$\boxed{\theta = 0, \frac{\pi}{3}, \pi, \frac{5\pi}{3}, 2\pi}.$$
>
> 2.  $2\sin\theta\cos\theta + \sin\theta = 0$
>
>     factorise: $$\sin\theta(2\cos\theta + 1) = 0.$$ Thus: $$\sin\theta = 0 \quad \text{or} \quad 2\cos\theta + 1 = 0.$$ For $\sin\theta = 0$: $$\theta = 0, \pi, 2\pi.$$ For $\cos\theta = -\frac{1}{2}$: $$\theta = \pi - \frac{\pi}{3}, \pi + \frac{\pi}{3} = \frac{2\pi}{3}, \frac{4\pi}{3}.$$ Final solution: $$\boxed{\theta = 0, \pi, 2\pi, \frac{2\pi}{3}, \frac{4\pi}{3}}.$$
>
> 3.  $5\cos\theta - 4\sin^2\theta = 2$
>
>     Use $\sin^2\theta = 1 - \cos^2\theta$: $$5\cos\theta - 4(1 - \cos^2\theta) = 2.$$ Simplify: $$5\cos\theta - 4 + 4\cos^2\theta = 2.$$ Rearrange: $$4\cos^2\theta + 5\cos\theta - 6 = 0.$$ factorise: $$(4\cos\theta - 3)(\cos\theta + 2) = 0.$$ Thus: $$\cos\theta = \frac{3}{4}, \quad \cos\theta = -2 \quad (\text{not valid}).$$ For $\cos\theta = \frac{3}{4}$: $$\theta = \cos^{-1}\left(\frac{3}{4}\right), \quad 2\pi - \cos^{-1}\left(\frac{3}{4}\right).$$ Final solution: $$\boxed{\theta \approx 0.722, 5.561}.$$
>
> 4.  $4\csc^2\theta - 7 = 4\cot\theta$
>
>     Substitute $\csc^2\theta = 1 + \cot^2\theta$: $$4(1 + \cot^2\theta) - 7 = 4\cot\theta.$$ Simplify: $$4\cot^2\theta - 4\cot\theta - 3 = 0.$$ factorise: $$(2\cot\theta + 1)(2\cot\theta - 3) = 0.$$ Thus: $$\cot\theta = -\frac{1}{2}, \quad \cot\theta = \frac{3}{2}.$$ Solve for $\theta$ using the unit circle: $$\theta = \tan^{-1}(-2), \quad \theta = \tan^{-1}\left(\frac{2}{3}\right).$$
>
> 5.  $5\cos\theta - \sec\theta = 4$
>
>     Substitute $\sec\theta = \frac{1}{\cos\theta}$: $$5\cos\theta - \frac{1}{\cos\theta} = 4.$$ Multiply through by $\cos\theta$ (for $\cos\theta \neq 0$): $$5\cos^2\theta - 1 = 4\cos\theta.$$ Rearrange: $$5\cos^2\theta - 4\cos\theta - 1 = 0.$$ factorise: $$(5\cos\theta + 1)(\cos\theta - 1) = 0.$$ Thus: $$\cos\theta = -\frac{1}{5}, \quad \cos\theta = 1.$$ For $\cos\theta = -\frac{1}{5}$: $$\theta = \cos^{-1}\left(-\frac{1}{5}\right), \quad 2\pi - \cos^{-1}\left(-\frac{1}{5}\right).$$ For $\cos\theta = 1$: $$\theta = 0.$$ Final solution: $$\boxed{\theta = 0, \cos^{-1}\left(-\frac{1}{5}\right), 2\pi - \cos^{-1}\left(-\frac{1}{5}\right)}.$$
>
> 6.  $4\sec^2\theta - 3\tan\theta = 5$
>
>     Substitute $\sec^2\theta = 1 + \tan^2\theta$: $$4(1 + \tan^2\theta) - 3\tan\theta = 5.$$ Simplify: $$4\tan^2\theta - 3\tan\theta - 1 = 0.$$ factorise: $$(4\tan\theta + 1)(\tan\theta - 1) = 0.$$ Thus: $$\tan\theta = -\frac{1}{4}, \quad \tan\theta = 1.$$ For $\tan\theta = -\frac{1}{4}$: $$\theta = \tan^{-1}\left(-\frac{1}{4}\right), \quad \pi + \tan^{-1}\left(-\frac{1}{4}\right).$$ For $\tan\theta = 1$: $$\theta = \frac{\pi}{4}, \frac{5\pi}{4}.$$ Final solution: $$\boxed{\theta = \tan^{-1}\left(-\frac{1}{4}\right), \pi + \tan^{-1}\left(-\frac{1}{4}\right), \frac{\pi}{4}, \frac{5\pi}{4}}.$$
>
> 7.  $3\cot 2\theta + 2\sin 2\theta = 0$
>
>     factorise: $$\cot 2\theta(3 + 2\sin 2\theta) = 0.$$ Thus: $$\cot 2\theta = 0 \quad \text{or} \quad 3 + 2\sin 2\theta = 0.$$ For $\cot 2\theta = 0$: $$2\theta = \frac{\pi}{2}, \frac{3\pi}{2}.$$ $$\theta = \frac{\pi}{4}, \frac{3\pi}{4}.$$ For $2\sin 2\theta = -3$: $$\sin 2\theta = -\frac{3}{2} \quad \text{(not possible since } |\sin x| \leq 1\text{)}.$$ Final solution: $$\boxed{\theta = \frac{\pi}{4}, \frac{3\pi}{4}}.$$
>
> 8.  $\cos\left(2\theta - \frac{\pi}{4}\right) = 0$
>
>     The cosine function is zero when: $$2\theta - \frac{\pi}{4} = \frac{\pi}{2}, \frac{3\pi}{2}.$$ Solve for $\theta$: $$2\theta = \frac{\pi}{2} + \frac{\pi}{4}, \frac{3\pi}{2} + \frac{\pi}{4}.$$ $$2\theta = \frac{3\pi}{4}, \frac{7\pi}{4}.$$ $$\theta = \frac{3\pi}{8}, \frac{7\pi}{8}.$$ Final solution: $$\boxed{\theta = \frac{3\pi}{8}, \frac{7\pi}{8}}.$$
>
> 9.  $\tan(\theta - \pi/3) = 0$
>
>     The tangent function is zero when: $$\theta - \frac{\pi}{3} = n\pi, \quad n \in \mathbb{Z}.$$ Solve for $\theta$: $$\theta = \frac{\pi}{3} + n\pi.$$ In the range $0 \leq \theta \leq 2\pi$, the solutions are: $$\theta = \frac{\pi}{3}, \frac{4\pi}{3}.$$ Final solution: $$\boxed{\theta = \frac{\pi}{3}, \frac{4\pi}{3}}.$$

## Compound Angle Formulae

### Core Insights

#### Sum and Difference Formulae

In trigonometry, note that $\sin (\alpha + \beta) \neq \sin \alpha + \sin \beta$. A special set of equations called **Additional Angle Formulae** is defined to ensure that these computations are handled correctly. On the same concept, $\sin (\alpha - \beta) \neq \sin \alpha - \sin \beta$  
  
Consider the figure

![image](../../resources/images/sum-and-difference-of-two-angles.webp)

First, let’s use coordinate geometry to show why $\angle EAC = \angle DFE$, as shown in the figure. From the figure, line $AC$ is parallel to line $DE$. As such; $$\angle EAC = \angle AED \quad \text{(Alternate angles also known as Z-angles.)}$$ Since $\angle AEF = 90^\circ$, then, $\angle DEF = 90^\circ - \alpha$. From here, we will see that $\angle EDF = 90^\circ$. Logically, $$\angle DFE = \angle EAC = \alpha$$

Now that we have seen where this comes from, we will proceed with the derivation of the addition and subtraction angle formulae.  
  
Let,s say $\theta = (\alpha + \beta)$, using the definitions of trig functions on , $$\begin{aligned}
    &\sin (\alpha+\beta)=\frac{BF}{AF} \quad \text{(but ) BF=FD+DB}\\
    &\sin (\alpha + \beta)=\frac{FD+DB}{AF} \quad \text{And } DB = EC \text{ (opposite sides of a rectangle.)}\\
    &\sin (\alpha+\beta)=\frac{FD+EC}{AF}=\frac{FD}{AF}+\frac{EC}{AF}
\end{aligned}$$

At this point, we link the auxiliary sides in both fractions (numerators) to their hypotenuses. $FD$ is an adjacent to angle $\alpha$ and the hypotenuse is $FE$. On the other hand, $EC$ is opposite angle $\alpha$, and its hypotenuse is $AE$. We then set these hypotenuses to $1$, so the original statement remains unchanged. $$\begin{aligned}
    &\sin (\alpha + \beta)=\frac{FD}{AF} \cdot \frac{FE}{FE}+\frac{EC}{AF}\cdot \frac{AE}{AE}\\
    &\sin (\alpha + \beta)=\frac{FD}{FE} \cdot \frac{FE}{AF}+\frac{EC}{AE}\cdot \frac{AE}{AF}
\end{aligned}$$ From here, we can see that $\frac{FD}{FE}=\cos \alpha \text{ , }\frac{FE}{AF} = \sin \beta \text{ , } \frac{EC}{AE}=\sin \alpha \text{ and } \frac{AE}{AF}=\cos \beta$. Therefore the additional angle formula for Sine is, $$\boxed{\sin (\alpha+\beta)=\cos \alpha \sin \beta + \sin \alpha \cos \beta}$$

For Cosine, $$\begin{aligned}
    &\cos (\alpha+\beta) = \frac{AB}{AF} \quad \text{ but } AB=AC-BC \text{ and } BC=DE\\
    &\cos (\alpha+\beta) = \frac{AC-BC}{AF}=\frac{AC-DE}{AF}=\frac{AC}{AF}-\frac{DE}{AF}
\end{aligned}$$ Introduce and distribute hypotenuses. $$\begin{aligned}
    &\cos (\alpha + \beta)=\frac{AC}{AF} \cdot \frac{AE}{AE}-\frac{DE}{AF}\cdot \frac{FE}{FE}\\
    &\cos (\alpha + \beta)=\frac{AC}{AE} \cdot \frac{AE}{AF}-\frac{DE}{FE}\cdot \frac{FE}{AF}
\end{aligned}$$ And from here, we can see that $\frac{AC}{AE}=\cos \alpha \text{ , }\frac{AE}{AF} = \cos \beta \text{ , } \frac{DE}{FE}=\sin \alpha \text{ and } \frac{FE}{AF}=\sin \beta$. Therefore the additional angle formula for Cosine is $$\boxed{\cos (\alpha + \beta)=\cos \alpha \cos \beta - \sin \alpha \sin \beta}$$ For tangent, we will use these two formulae to derive the additional angle formula for tangent. From **identity the equation**, $\tan x = \frac{\sin x}{\cos x}$. That means, $$\tan (\alpha+\beta)=\frac{\sin(\alpha+\beta)}{\cos (\alpha+\beta)}=\frac{\cos \alpha \sin \beta + \sin \alpha \cos \beta}{\cos \alpha \cos \beta - \sin \alpha \sin \beta}$$ Divide by $\cos \alpha \cos \beta$ everywhere: $$\tan (\alpha+\beta)=\frac{\frac{\cancel{\cos \alpha} \sin \beta}{\cancel{\cos \alpha} \cos \beta} + \frac{\sin \alpha \cancel{\cos \beta}}{\cos \alpha \cancel{\cos \beta}}}{\frac{\cancel{\cos \alpha \cos \beta}}{\cancel{\cos \alpha \cos \beta}} - \frac{\sin \alpha \sin \beta}{\cos \alpha \cos \beta}}$$ $$\tan (\alpha+\beta)=\frac{\frac{\sin \alpha}{\cos \alpha}+\frac{\sin \beta}{\cos \beta}}{1-\frac{\sin \alpha}{\cos \alpha}\frac{\sin \beta}{\cos \beta}}$$ Therefore, the additional angle formula for tangent is $$\boxed{\tan (\alpha+\beta)=\frac{\tan \alpha + \tan \beta}{1-\tan \alpha \tan \beta}}$$  
Lastly; the additional angle formulae are: $$\boxed{\begin{aligned}
            &\sin (\alpha+\beta)=\sin \alpha \cos \beta + \cos \alpha \sin \beta\\
            &\cos (\alpha + \beta)=\cos \alpha \cos \beta - \sin \alpha \sin \beta\\
            &\tan (\alpha+\beta)=\frac{\tan \alpha + \tan \beta}{1-\tan \alpha \tan \beta}
    \end{aligned}}$$

Assuming $\beta$ is negative, we get the difference-angle formulae as follows. **For sine:** $$\sin \left( \alpha+(-\beta)\right) =\sin \alpha \cos (-\beta) + \cos \alpha \sin (-\beta)$$ From the section (Negative Angles), we noticed that the sine function is odd and cosine is even. Thus, $\sin(-\beta)=-\sin \beta \text{ and } \cos(-\beta)=\cos \beta$. If we substitute, we get the following:

$$\begin{aligned}
    &\sin(\alpha-\beta)=\sin \alpha \cos \beta+\cos \alpha(-\sin \beta)\\
    &\sin(\alpha-\beta)=\sin \alpha \cos \beta-\cos \alpha\sin \beta
\end{aligned}$$

Following the same process for cosine and tangent gives the following difference formulae.

$$\boxed{\begin{aligned}
            &\sin(\alpha-\beta)=\sin \alpha \cos \beta-\cos \alpha\sin \beta\\
            &\cos (\alpha - \beta)=\cos \alpha \cos \beta + \sin \alpha \sin \beta\\
            &\tan (\alpha - \beta)=\frac{\tan \alpha - \tan \beta}{1+\tan \alpha \tan \beta}
    \end{aligned}}$$

#### Double and Half Angle Formulae

From the addition-angle formulae, if the two angles are equal, the formulae become double-angle formulae.  
Consider $\sin (\alpha+\beta)=\sin \alpha \cos \beta + \cos \alpha \sin \beta$. If $\alpha = \beta,$, $$\sin (\alpha+\alpha)=\sin \alpha \cos \alpha + \cos \alpha \sin \alpha$$ $$\boxed{\sin 2\alpha = 2\sin\alpha\cos\alpha}$$

For Cosine, $\cos (\alpha + \beta)=\cos \alpha \cos \beta - \sin \alpha \sin \beta$. Thus, $$\cos (\alpha + \alpha)=\cos \alpha \cos \alpha - \sin \alpha \sin \alpha$$ $$\boxed{\cos 2\alpha=\cos^2 \alpha - \sin^2 \alpha}$$ From **identity the equation**, $\cos^2 \alpha+\sin ^2 \alpha = 1$. If we substitute $cos^2 \alpha = 1 -\sin^2 \alpha$, $$\cos 2\alpha = 1-\sin^2\alpha - \sin^2 \alpha$$ Thus, $$\boxed{\cos 2\alpha = 1 - 2\sin^2\alpha}$$

And if you substitute $\sin^2 \alpha=1-\cos^\alpha$, into $\cos 2\alpha=\cos^2 \alpha-\sin^2 \alpha$, $$\begin{aligned}
    &\cos 2 \alpha = \cos^2\alpha -(1-\cos^2 \alpha)\\
    &\cos 2 \alpha = \cos^2 \alpha -1 + \cos^2 \alpha
\end{aligned}$$ And, therefore, another double angle formula for Cosine is $$\boxed{\cos 2\alpha = 2\cos^2\alpha - 1}$$ And lastly, for Tangent, $\tan (\alpha+\beta)=\frac{\tan \alpha + \tan \beta}{1-\tan \alpha \tan \beta}$, that means $$\tan (\alpha+\alpha)=\frac{\tan \alpha + \tan \alpha}{1-\tan \alpha \tan \alpha}$$ $$\boxed{\tan2\alpha = \frac{2\tan \alpha}{1-\tan^2\alpha}}$$

That means the double-angle formulae are

$$\boxed{\begin{aligned}
            &\sin 2\alpha = 2\sin\alpha\cos\alpha\\
            &\cos 2\alpha=\cos^2 \alpha - \sin^2 \alpha\\
            &\cos 2\alpha = 1 - 2\sin^2\alpha\\
            &\cos 2\alpha = 2\cos^2\alpha - 1\\
            &\tan2\alpha = \frac{2\tan \alpha}{1-\tan^2\alpha}
    \end{aligned}}$$[^14]

From the cosine double-angle formula $\cos 2\alpha = 2\cos^2\alpha - 1$, we can make $\cos ^2 \alpha$ the subject of the formula. $$\cos^2 \alpha = \frac{\ cos 2\alpha+1}{2}$$ If we divide the angle by $2$, only the angle changes, so the identity remains true since the domain doesn’t change. Hence, $$\cos^2 \frac{\alpha}{2} = \frac{\cos \frac{\cancel{2}\alpha}{\cancel{2}}-1}{2}=\frac{\cos \alpha - 1}{2}$$And if we take square roots of both sides, the half-angle formula for cosine will be $$\boxed{\cos \frac{\alpha}{2}=\sqrt{\frac{\cos \alpha-1}{2}}}$$

And from $\cos 2\alpha = 1- 2\sin ^2 \alpha$, if we make $\sin ^2 \alpha$ subject, we get, $$\sin^2\alpha = \frac{1-\cos2\alpha}{2}$$ And following the other steps, $$\begin{aligned}
    &\sin^2 \frac{\alpha}{2}  = \frac{1-\cos \frac{\cancel{2}\alpha}{\cancel{2}}}{2}=\frac{1-\cos \alpha}{2}\\
    &\boxed{\sin \frac{\alpha}{2}=\sqrt{\frac{1-\cos \alpha}{2}}}
\end{aligned}$$

For tangent, we will use the fact that $\tan^2 \frac{\alpha}{2}=\frac{\sin
    ^2\frac{\alpha}{2}}{\cos^2\frac{\alpha}{2}}$. If we substitute, $$\tan^2 \frac{\alpha}{2}=\frac{\frac{1-\cos \alpha}{2}}{\frac{\cos\alpha+1}{2}}$$ After simplifying this algebraically, $$\tan^2 \frac{\alpha}{2}=\frac{\cos \alpha + 1}{1-\cos \alpha}$$ Therefore, $$\boxed{\tan \frac{\alpha}{2}=\sqrt{\frac{1+\cos \alpha}{1-\cos \alpha}}}$$ Lastly, the half angle formulae are $$\boxed{\begin{aligned}
            &\cos \frac{\alpha}{2}=\sqrt{\frac{\cos \alpha-1}{2}}\\
            &\sin \frac{\alpha}{2}=\sqrt{\frac{1-\cos \alpha}{2}}\\
            &\tan \frac{\alpha}{2}=\sqrt{\frac{1+\cos \alpha}{1-\cos \alpha}}
    \end{aligned}}$$

#### Product and Factor Formulae

So far we have looked at the sum and difference equations: $\sin(\alpha\pm\beta)\text{ and } \cos (\alpha\pm\beta)$, where we looked at the fact that $\sin(\alpha+\beta) \neq \sin \alpha + \sin \beta$ and this was true for all the sum and difference formulae. So, what if we have $\sin \alpha \pm \sin \beta \text{ or } \cos \alpha \pm \cos \beta$? In this section, we will derive the formulae for expressions of this kind.  
  
Recall from the equation, additional angle formulae, and the equation, Subtraction angle formulae; $$\begin{aligned}
    &\sin(\alpha+\beta) = \sin \alpha\cos\beta + \cos \alpha \sin \beta \quad \text{ and}\\
    &\sin (\alpha-\beta) = \sin \alpha \cos\beta - \cos\alpha\sin\beta
\end{aligned}$$If we add these two equations, we get $$\sin (\alpha+\beta)+\sin (\alpha - \beta) = \sin \alpha\cos\beta+\sin \alpha\cos\beta+\cancel{\cos \alpha \sin \beta-\cos\alpha\sin\beta}$$ $$\sin (\alpha+\beta)+\sin (\alpha - \beta) = 2\sin \alpha\cos\beta$$

Conversely, subtracting them yields: $$\sin(\alpha+\beta) - \sin (\alpha - \beta)=2\cos \alpha\sin \beta$$

For Cosine, we know that $\cos (\alpha + \beta)=\cos \alpha \cos \beta - \sin \alpha \sin \beta\text{ and } \cos (\alpha - \beta)=\cos \alpha \cos \beta + \sin \alpha \sin \beta$. If we add these two equations together, $$\cos (\alpha+\beta)+ \cos (\alpha-\beta)= 2\cos\alpha \cos \beta$$ And if we subtract them, $$\cos(\alpha+\beta)- \cos (\alpha-\beta)=-2\sin \alpha \sin\alpha \text{ or } \cos(\alpha-\beta)-\cos(\alpha+\beta)= 2\sin\alpha\sin\beta$$ Therefore, the product formulae for Sine and Cosine are $$\boxed{\begin{aligned}
            &\sin \alpha\cos\beta=\frac{\sin (\alpha+\beta)+\sin (\alpha - \beta)}{2}\\
            &\cos \alpha \sin\alpha= \frac{\sin (\alpha+\beta)-\sin (\alpha - \beta)}{2}\\
            &\cos\alpha\cos\beta = \frac{\cos (\alpha+\beta)+\cos (\alpha - \beta)}{2}\\
            &\sin\alpha\sin\beta = \frac{\cos (\alpha-\beta)-\sin (\alpha + \beta)}{2}
    \end{aligned}}$$

From the equation, let $\alpha+\beta$ be $u$ and $\alpha-\beta$ be $v$. This gives the following simultaneous equations. $$\alpha+\beta = u \quad (i) \quad \quad \text{ and } \quad \quad \alpha - \beta = v \quad (ii)$$Solving these two equations using any suitable method yields $$\alpha=\frac{u+v}{2} \quad \quad \text{ and } \quad \quad \beta = \frac{u-v}{2}$$. From here we will substitute these into the product formulae and do a little manipulation to obtain the factor formulae.  
Thus, the factor formulae for sin and cosine are $$\boxed{\begin{aligned}
            &\sin u + \sin v = 2\sin \left( \frac{u+v}{2}\right)  \cos \left( \frac{u-v}{2}\right) \\
            &\sin u - \sin v = 2 \cos \left( \frac{u+v}{2}\right)  \sin \left( \frac{u-v}{2}\right) \\
            &\cos u + \cos v = 2 \cos \left( \frac{u+v}{2}\right) \cos \left(\frac{u-v}{2}\right) \\
            &\cos u - \cos v = -2\sin \left( \frac{u+v}{2}\right) \sin \left( \frac{u-v}{2}\right) 
    \end{aligned}}$$

> [!NOTE] Points to Note
> 1.  It is advisable not to memorise any of the identities or compound angle formulae. Rather, you should be able to walk through the derivation process alone with ease.
>
> 2.  These compound angle formulae are used to prove identities involving them, evaluate values of trigonometric functions of compound angles, and solve equations.

### Worked Examples

> [!QUESTION]
> Evaluate the following, leaving your answer in surd form
>
> 1.  $\csc 105^\circ$
>
> 2.  $\sin \left( \frac{2\pi}{3}\right)$
>
> 3.  $\sin \left( \frac{\pi}{12}\right)$

> [!SOLUTION]
> 1.  $\csc 105^\circ$  
>     First of all, we will write the given angle as a sum or difference of any two special angles. That is, $105^\circ = 60^\circ + 45^\circ$. Since $\csc \, \alpha = \frac{1}{\sin \, \alpha}$, we first find the value of $\sin \, 105^\circ$. Thus: $$\sin \, 105^\circ = \sin \, (60^\circ + 45^\circ)$$. Using the additional angle formula for Sine, $\sin \, (A + B) = \sin A \cos B + \cos A \sin B$ We will expand it as follows: $$\sin \, 105^\circ = \sin 60^\circ \cos 45^\circ + \cos 60^\circ \sin 45^\circ$$ Substitute the trigonometric values of special angles from the section: $$\sin 60^\circ = \frac{\sqrt{3}}{2}, \quad \cos 60^\circ = \frac{1}{2}, \quad \sin 45^\circ = \frac{1}{\sqrt{2}}, \quad \cos 45^\circ = \frac{1}{\sqrt{2}}$$ $$\sin \, 105^\circ = \frac{\sqrt{3}}{2} \cdot \frac{1}{\sqrt{2}} + \frac{1}{2} \cdot \frac{1}{\sqrt{2}}$$ Simplify: $$\sin \, 105^\circ = \frac{\sqrt{3}}{2\sqrt{2}} + \frac{1}{2\sqrt{2}} = \frac{\sqrt{3} + 1}{2\sqrt{2}}$$Lastly, we will re-apply the definition of cosecant, $\csc \, 105^\circ = \frac{1}{\sin \, 105^\circ}$. Therefore, $$\boxed{\csc \, 105^\circ=\frac{1}{\frac{\sqrt{3} + 1}{2\sqrt{2}}}=\frac{2\sqrt{2}}{\sqrt{3}+1}}$$
>
> 2.  $\sin \left( \frac{2\pi}{3}\right)$  
>     $\frac{2\pi}{3} = \frac{\pi}{3} + \frac{\pi}{3}$, and hence: $$\sin \, \left( \frac{2\pi}{3} \right) = \sin \, \left( \frac{\pi}{3} + \frac{\pi}{3} \right)$$ Expand using $\sin \, (A + B) = \sin A \cos B + \cos A \sin B$ Therefore: $$\sin \, \left( \frac{2\pi}{3} \right) = \sin \, \left( \frac{\pi}{3} \right) \cos \, \left( \frac{\pi}{3} \right) + \cos \, \left( \frac{\pi}{3} \right) \sin \, \left( \frac{\pi}{3} \right)$$ Substitute the values: $$\sin \, \left( \frac{\pi}{3} \right) = \frac{\sqrt{3}}{2}, \quad \cos \, \left( \frac{\pi}{3} \right) = \frac{1}{2}$$ $$\sin \, \left( \frac{2\pi}{3} \right) = \frac{\sqrt{3}}{2} \cdot \frac{1}{2} + \frac{1}{2} \cdot \frac{\sqrt{3}}{2}$$ Simplify: $$\boxed{\sin \, \left( \frac{2\pi}{3} \right) = \frac{\sqrt{3}}{4} + \frac{\sqrt{3}}{4} = \frac{\sqrt{3}}{2}}$$
>
> 3.  $\sin \left( \frac{\pi}{12}\right)$  
>     $\frac{\pi}{2} = \frac{\pi}{3} + \frac{\pi}{6}$. Therefore: $$\sin \, \left( \frac{\pi}{2} \right) = \sin \, \left( \frac{\pi}{3} + \frac{\pi}{6} \right)$$ Expand using $\sin \, (A + B) = \sin A \cos B + \cos A \sin B$; $$\sin \, \left( \frac{\pi}{2} \right) = \sin \, \left( \frac{\pi}{3} \right) \cos \, \left( \frac{\pi}{6} \right) + \cos \, \left( \frac{\pi}{3} \right) \sin \, \left( \frac{\pi}{6} \right)$$ Substitute the values: $$\sin \, \left( \frac{\pi}{3} \right) = \frac{\sqrt{3}}{2}, \quad \cos \, \left( \frac{\pi}{6} \right) = \frac{\sqrt{3}}{2}, \quad \cos \, \left( \frac{\pi}{3} \right) = \frac{1}{2}, \quad \sin \, \left( \frac{\pi}{6} \right) = \frac{1}{2}$$ $$\sin \, \left( \frac{\pi}{2} \right) = \frac{\sqrt{3}}{2} \cdot \frac{\sqrt{3}}{2} + \frac{1}{2} \cdot \frac{1}{2}$$ After simplifying we get $$\boxed{\sin \, \left( \frac{\pi}{2} \right) = \frac{3}{4} + \frac{1}{4} = 1}$$

> [!QUESTION]
> Evaluate the exact values of the following compound angles
>
> 1.  $\cos \, 75^\circ$
>
> 2.  $\cos \, \left( \frac{\pi}{12}\right)$

> [!SOLUTION]
> 1.  $\cos 75^\circ$  
>     First of all, we have to break $75^\circ$ into either a sum or difference of two special angles. Hence, $$75^\circ=30^\circ+45^\circ$$. This will be expanded by the additional angle formulae for cosine, $\cos(A+B)=\cos A \cos B - \sin A \sin B$ (the equation), as follows: $$\cos 75^\circ = \cos 30^\circ \cos 45^\circ-\sin 30^\circ \sin 45^\circ$$ Using the values of special angles(the section), we will get the following $$\cos 75^\circ = \frac{\sqrt{3}}{2}\cdot\frac{1}{\sqrt{2}}-\frac{1}{2}\cdot\frac{1}{\sqrt{2}}$$ After simplifying; $$\boxed{\cos 75^\circ=\frac{\sqrt{3}}{2\sqrt{2}}-\frac{1}{2\sqrt{2}}=\frac{\sqrt{3}-1}{2\sqrt{2}}}$$
>
> 2.  $\cos \left( \frac{\pi}{12}\right)  = \cos \left( \frac{\pi}{3} - \frac{\pi}{4} \right)$  
>     In this case, $$\cos \left( \frac{\pi}{12}\right)=\cos \left( \frac{\pi}{4} \right) \cos \left( \frac{\pi}{3}\right) +\sin \left( \frac{\pi}{4}\right)  \sin \left( \frac{\pi}{3}\right)$$ Substituting the values $$\cos \left( \frac{\pi}{12}\right)=\frac{1}{2}\cdot\frac{1}{\sqrt{2}}+\frac{\sqrt{3}}{2}\cdot\frac{1}{\sqrt{2}}$$ $$\boxed{\cos \left( \frac{\pi}{12}\right)=\frac{1}{2\sqrt{2}}+\frac{\sqrt{3}}{2\sqrt{2}}=\frac{1+\sqrt{3}}{2\sqrt{2}}}$$
>
> [^15]

> [!QUESTION]
> Find the exact value of $\tan\left(\frac{7\pi}{12}\right)$.

> [!SOLUTION]
> $$\frac{7\pi}{12} = \frac{\pi}{3} + \frac{\pi}{4}.$$ Therefore, $$\tan\left(\frac{7\pi}{12}\right) = \tan\left(\frac{\pi}{3} + \frac{\pi}{4}\right),$$ using the formula for tangent of a sum, $$\tan(A + B) = \frac{\tan A + \tan B}{1 - \tan A \tan B},$$ we get: $$\tan\left(\frac{7\pi}{12}\right) = \frac{\tan\left(\frac{\pi}{3}\right) + \tan\left(\frac{\pi}{4}\right)}{1 - \tan\left(\frac{\pi}{3}\right)\tan\left(\frac{\pi}{4}\right)}.$$ Substituting the values: $$\tan\left(\frac{\pi}{3}\right) = \sqrt{3}, \quad \tan\left(\frac{\pi}{4}\right) = 1,$$ we have: $$\tan\left(\frac{7\pi}{12}\right) = \frac{\sqrt{3} + 1}{1 - \sqrt{3}}.$$

> [!QUESTION]
> Use the appropriate addition formulae to evaluate the following. Leave your answer in surd form.
>
> 1.  $\sec 105^\circ$
>
> 2.  $\tan\left(\frac{11\pi}{6}\right)$
>
> 3.  $\cot\left(\frac{\pi}{12}\right)$
>
> 4.  $\cos^2(75^\circ)$
>
> 5.  $\sin\left(\frac{4\pi}{3}\right)$
>
> 6.  $\csc\left(\frac{7\pi}{4}\right)$

> [!SOLUTION]
> 1.  $\sec 105^\circ =\frac{1}{\cos 105^\circ}$ $$105^\circ = 60^\circ + 45^\circ.$$ Using the addition formula for cosine: $$\cos(105^\circ) = \cos(60^\circ)\cos(45^\circ) - \sin(60^\circ)\sin(45^\circ).$$ Substituting values: $$\cos(105^\circ) = \frac{1}{2} \cdot \frac{\sqrt{2}}{2} - \frac{\sqrt{3}}{2} \cdot \frac{\sqrt{2}}{2} = \frac{\sqrt{2} - \sqrt{6}}{4}.$$ Thus, $$\sec(105^\circ) = \frac{1}{\cos(105^\circ)} = \frac{1}{\frac{\sqrt{2} - \sqrt{6}}{4}}=\frac{4}{\sqrt{2} - \sqrt{6}}.$$ You can stop here if you like. But, what if we go a little further and rationalise the denominator here $$=\frac{4}{\sqrt{2} - \sqrt{6}}\cdot \frac{\sqrt{2} + \sqrt{6}}{\sqrt{2} + \sqrt{6}}=\frac{4\left(\sqrt{2} + \sqrt{6}\right)}{\left(\sqrt{2}\right)^2 - \left(\sqrt{6}\right)^2}=\frac{4\left(\sqrt{2} + \sqrt{6}\right)}{2-6}$$ Therefore, $$\boxed{\sec 105^\circ=\frac{4\left(\sqrt{2} + \sqrt{6}\right)}{-4}=-\left(\sqrt{2}+\sqrt{6}\right)}$$
>
> 2.  $\tan\left(\frac{11\pi}{6}\right)$ $$\frac{11\pi}{6} =  \pi + \frac{5\pi}{6}$$ Using the additional angle formula for tangent $$\tan\left(\frac{11\pi}{6}\right)=\frac{\tan \pi+\tan \left(\frac{5\pi}{6}\right)}{1-\tan \pi \cdot \tan \left( \frac{5\pi}{6}\right) }$$ Since $\pi$ is a quadrantal angle, we will use the values from the table where $\tan \pi = 0$. On the other hand, $\frac{5\pi}{6}$ is in the second quadrant where tangent is negative, and its reference angle is $\frac{\pi}{6}$. Thus, $\tan \left(\frac{5\pi}{6}\right) =-\frac{\sqrt{3}}{3}$. Substituting these values gives $$\boxed{\tan\left(\frac{11\pi}{6}\right) = \frac{0+\left( -\frac{\sqrt{3}}{3}\right) }{1-(0)\left( -\frac{\sqrt{3}}{3}\right) }=\frac{-\frac{\sqrt{3}}{3}}{1}=-\frac{\sqrt{3}}{3}}$$
>
> 3.  $\cot\left(\frac{\pi}{12}\right)$ We know (from the example)that $\frac{\pi}{12} = \frac{\pi}{4} - \frac{\pi}{6}.$. Using the formula for $\tan(A - B)$: $$\tan\left(\frac{\pi}{12}\right) = \frac{\tan\left(\frac{\pi}{4}\right) - \tan\left(\frac{\pi}{6}\right)}{1 + \tan\left(\frac{\pi}{4}\right)\tan\left(\frac{\pi}{6}\right)}.$$ Substituting values: $$\tan\left(\frac{\pi}{12}\right) = \frac{1 - \frac{1}{\sqrt{3}}}{1 + 1 \cdot \frac{1}{\sqrt{3}}} = \frac{\frac{\sqrt{3} - 1}{\sqrt{3}}}{\frac{\sqrt{3} + 1}{\sqrt{3}}} = \frac{\sqrt{3} - 1}{\sqrt{3} + 1}.$$ Therefore: $$\boxed{\cot\left(\frac{\pi}{12}\right) = \frac{1}{\tan\left(\frac{\pi}{12}\right)} = \frac{\sqrt{3} + 1}{\sqrt{3} - 1}}$$
>
> 4.  $\cos^2(75^\circ)$ $$75^\circ = 45^\circ + 30^\circ.$$ Using the addition formula: $$\cos(75^\circ) = \cos(45^\circ)\cos(30^\circ) - \sin(45^\circ)\sin(30^\circ).$$ Substituting values: $$\cos(75^\circ) = \frac{\sqrt{2}}{2} \cdot \frac{\sqrt{3}}{2} - \frac{\sqrt{2}}{2} \cdot \frac{1}{2} = \frac{\sqrt{6} - \sqrt{2}}{4}.$$ Hence: $$\cos^2(75^\circ) = \left(\frac{\sqrt{6} - \sqrt{2}}{4}\right)^2 = \frac{(\sqrt{6} - \sqrt{2})^2}{16}.$$
>
> 5.  $\sin\left(\frac{4\pi}{3}\right)$ $$\sin\left(\frac{4\pi}{3}\right) = -\sin\left(\frac{\pi}{3}\right).$$ Using $\sin\left(\frac{\pi}{3}\right) = \frac{\sqrt{3}}{2}$, we get: $$\sin\left(\frac{4\pi}{3}\right) = -\frac{\sqrt{3}}{2}.$$
>
> 6.  $\csc\left(\frac{7\pi}{4}\right)$ $$\sin\left(\frac{7\pi}{4}\right) = -\sin\left(\frac{\pi}{4}\right) = -\frac{\sqrt{2}}{2}.$$ Hence: $$\csc\left(\frac{7\pi}{4}\right) = \frac{1}{\sin\left(\frac{7\pi}{4}\right)} = -\sqrt{2}.$$

> [!QUESTION]
> Prove the identity $2\cos^2(x) = 1 + \cos(2x)$ .

> [!SOLUTION]
> **Take RHS:** $$1 + \cos(2x)$$ Substitute the double angle formula for cosine. Since there are three different formulae, choose the one with properties similar to the other side of your identity. In this case, we substitute $\cos 2x = 2 \cos^2 x - 1$ since the other side has only cosine. Thus; $$\boxed{1+(2\cos^2 x -1)=2 \cos^2 x + 1-1 = 2\cos^2 x \cong \text{LHS}}$$

> [!QUESTION]
> Show that $\sin(A + B + C) = \sin A \cos B \cos C + \cos A \sin B \cos C + \cos A \cos B \sin C - \sin A \sin B \sin C$.

> [!SOLUTION]
> **LHS:**
>
> Expand $\sin(A + B + C)$ as $\sin((A + B) + C)$: $$\sin((A + B) + C) = \sin(A + B)\cos C + \cos(A + B)\sin C.$$ Using the addition formulas:  
>
> $\sin(A + B) = \sin A \cos B + \cos A \sin B, \quad \cos(A + B) = \cos A \cos B - \sin A \sin B$  
>
> Substitute these into the equation:  
>
> $\sin(A + B + C) = (\sin A \cos B + \cos A \sin B)\cos C + (\cos A \cos B - \sin A \sin B)\sin C.$  
>
> Distribute terms:  
>
> $\boxed{\sin(A + B + C) = \sin A \cos B \cos C + \cos A \sin B \cos C + \cos A \cos B \sin C - \sin A \sin B \sin C.}$

> [!QUESTION]
> Prove that $\sin(\pi - x) = \sin(x)$.

> [!SOLUTION]
> **We will take LHS to prove RHS:**  
> Using the subtraction angle formula for sine: $$\sin(\pi - x) = \sin(\pi)\cos x - \cos \pi \sin x.$$ Recall, the table, $\sin \pi = 0 \text{ and } \cos \pi = -1$. Substituting the values, $$\boxed{\sin(\pi-x)=0\cdot \cos x-(-1)\sin x=-(-1)\sin x= \sin x}$$

> [!QUESTION]
> Given that $\sin A = \frac{3}{5}$ and $\cos B = \frac{12}{13}$, find the exact values for the following:
>
> 1.  $\sin(A + B)$
>
> 2.  $\cos \frac{B}{2}$
>
> 3.  $\tan(2B)$
>
> 4.  $\cos(A - B)$

> [!SOLUTION]
> **Step 1: Define the triangles for $A$ and $B$**
>
> For $A$: $\sin A = \frac{3}{5}$, which implies the opposite side is $3$ and the hypotenuse is $5$. Using the Pythagorean theorem: $$\text{Adjacent side} = \sqrt{5^2 - 3^2} = \sqrt{16} = 4.$$ Thus: $$\cos A = \frac{4}{5}, \quad \tan A = \frac{3}{4}.$$
>
> For $B$: $\cos B = \frac{12}{13}$, which implies the adjacent side is $12$ and the hypotenuse is $13$. Using the Pythagorean theorem: $$\text{Opposite side} = \sqrt{13^2 - 12^2} = \sqrt{25} = 5.$$ Thus: $$\sin B = \frac{5}{13}, \quad \tan B = \frac{5}{12}.$$
>
> ![Illustration for the example.](../../resources/images/fig-030.svg)
>
> *Illustration for the example.*
>
> **Step 2: Solve each part**
>
> 1.  $\sin(A + B)$  
>     The formula is: $$\sin(A + B) = \sin A \cos B + \cos A \sin B.$$ Substituting the values: $$\sin(A + B) = \left(\frac{3}{5}\right)\left(\frac{12}{13}\right) + \left(\frac{4}{5}\right)\left(\frac{5}{13}\right).$$ Simplify: $$\sin(A + B) = \frac{36}{65} + \frac{20}{65} = \frac{56}{65}.$$
>
> 2.  $\cos \frac{B}{2}$  
>     The formula is: $$\cos \frac{B}{2} = \sqrt{\frac{1 + \cos B}{2}}.$$ Substituting $\cos B = \frac{12}{13}$: $$\cos \frac{B}{2} = \sqrt{\frac{1 + \frac{12}{13}}{2}} = \sqrt{\frac{\frac{25}{13}}{2}} = \sqrt{\frac{25}{26}} = \frac{5}{\sqrt{26}} = \frac{5\sqrt{26}}{26}.$$
>
> 3.  $\tan(2B)$  
>     The formula is: $$\tan(2B) = \frac{2 \tan B}{1 - \tan^2 B}.$$ Substituting $\tan B = \frac{5}{12}$: $$\tan^2 B = \left(\frac{5}{12}\right)^2 = \frac{25}{144}.$$ Then: $$\tan(2B) = \frac{2 \cdot \frac{5}{12}}{1 - \frac{25}{144}} = \frac{\frac{10}{12}}{\frac{119}{144}}.$$ Simplify: $$\tan(2B) = \frac{10}{12} \cdot \frac{144}{119} = \frac{120}{119}.$$
>
> 4.  $\cos(A - B)$  
>     The formula is: $$\cos(A - B) = \cos A \cos B + \sin A \sin B.$$ Substituting: $$\cos(A - B) = \left(\frac{4}{5}\right)\left(\frac{12}{13}\right) + \left(\frac{3}{5}\right)\left(\frac{5}{13}\right).$$ Simplify: $$\cos(A - B) = \frac{48}{65} + \frac{15}{65} = \frac{63}{65}.$$

> [!QUESTION]
> Prove that $2\sin^2x = \tan x \sin 2x$.

> [!SOLUTION]
> We simplify the RHS and show that it is equal to the LHS. $$\text{RHS} = \tan x \sin 2x \quad \text{expand } \sin 2x \text{ using the double-angle identity.}$$ $$= \tan x (2 \sin x \cos x)$$ $$= 2 \frac{\sin x}{\cancel{\cos x}} \sin x \cancel{\cos x}$$ $$= 2 \sin^2 x \quad = \text{LHS}.$$

> [!QUESTION]
> Show that $\tan \theta = \frac{\sin 2\theta}{\cos 2\theta + 1}$.

> [!SOLUTION]
> We simplify the RHS and show that it is equal to the LHS. Thus, $$\text{RHS} = \frac{\sin 2\theta}{\cos 2\theta + 1} \quad \text{expand } \sin 2\theta \text{ and } \cos 2\theta.$$ $$= \frac{2 \sin \theta \cos \theta}{2 \cos^2 \theta - 1 + 1}$$ $$= \frac{2 \sin \theta \cos \theta}{2 \cos^2 \theta}$$ $$= \frac{\sin \theta}{\cos \theta}$$ $$= \tan \theta \quad = \text{LHS}.$$

> [!QUESTION]
> Prove that $\sin 4A = 4 \sin A \cos A \cos 2A$

> [!SOLUTION]
> Using the identity $\sin 4A = \sin (2A + 2A)$, using the additional angle formulae for Sine $$\sin 4A = \sin 2A \cos 2A + \cos 2A \sin 2A$$ $$= 2\sin A \cos A \cdot \cos 2A + 2\sin A \cos A \cdot \cos 2A$$ $$= 4\sin A \cos A \cos 2A$$

> [!QUESTION]
> Prove that $\cos 3\theta = 4\cos^3\theta - 3\cos\theta$

> [!SOLUTION]
> Using the identity $\cos 3\theta = \cos (2\theta + \theta)$, $$\cos 3\theta = \cos 2\theta \cos \theta - \sin 2\theta \sin \theta$$ Expanding $\cos 2\theta$ and $\sin 2\theta$, $$= (2\cos^2\theta - 1)\cos\theta - (2\sin\theta\cos\theta)\sin\theta$$ $$= 2\cos^3\theta - \cos\theta - 2\sin^2\theta\cos\theta$$ Substituting $\sin^2\theta = 1 - \cos^2\theta$, $$= 2\cos^3\theta - \cos\theta - 2(1 - \cos^2\theta)\cos\theta$$ $$= 2\cos^3\theta - \cos\theta - 2\cos\theta + 2\cos^3\theta$$ $$= 4\cos^3\theta - 3\cos\theta$$

> [!QUESTION]
> Prove that $\sin 3\theta = 3\sin\theta - 4\sin^3\theta$

> [!SOLUTION]
> Using the identity $\sin 3\theta = \sin (2\theta + \theta)$, $$\sin 3\theta = \sin 2\theta \cos \theta + \cos 2\theta \sin \theta$$ Expanding $\sin 2\theta$ and $\cos 2\theta$, $$= (2\sin\theta\cos\theta)\cos\theta + (2\cos^2\theta - 1)\sin\theta$$ $$= 2\sin\theta\cos^2\theta + 2\cos^2\theta\sin\theta - \sin\theta$$ Substituting $\cos^2\theta = 1 - \sin^2\theta$, $$= 2\sin\theta(1 - \sin^2\theta) + (1 - \sin^2\theta)\sin\theta$$ $$= 2\sin\theta - 2\sin^3\theta + \sin\theta - \sin^3\theta$$ $$= 3\sin\theta - 4\sin^3\theta$$

> [!QUESTION]
> Let $\sin \theta = \frac{3}{5}$ and $\cos \theta = \frac{4}{5}$. Find:
>
> 1.  $\sin 2\theta$
>
> 2.  $\cos 2\theta$
>
> 3.  $\tan 2\theta$
>
> 4.  $\cos^2\frac{\theta}{2}$
>
> 5.  $\tan^2\frac{\theta}{2}$
>
> 6.  $\csc 2\theta$

> [!SOLUTION]
> 1.  $\sin 2\theta$  
>     Using $\sin 2\theta = 2\sin\theta\cos\theta$, $$\sin 2\theta = 2 \cdot \frac{3}{5} \cdot \frac{4}{5} = \frac{24}{25}$$
>
> 2.  $\cos 2\theta$  
>     Using $\cos 2\theta = \cos^2\theta - \sin^2\theta$, $$\cos 2\theta = \left(\frac{4}{5}\right)^2 - \left(\frac{3}{5}\right)^2 = \frac{16}{25} - \frac{9}{25} = \frac{7}{25}$$
>
> 3.  $\tan 2\theta$  
>     Using $\tan 2\theta = \frac{\sin 2\theta}{\cos 2\theta}$, $$\tan 2\theta = \frac{\frac{24}{25}}{\frac{7}{25}} = \frac{24}{7}$$
>
> 4.  $\cos^2\frac{\theta}{2}$  
>     Using $\cos^2\frac{\theta}{2} = \frac{1 + \cos\theta}{2}$, $$\cos^2\frac{\theta}{2} = \frac{1 + \frac{4}{5}}{2} = \frac{\frac{9}{5}}{2} = \frac{9}{10}$$
>
> 5.  $\tan^2\frac{\theta}{2}$  
>     Using $\tan^2\frac{\theta}{2} = \frac{1 - \cos\theta}{1 + \cos\theta}$, $$\tan^2\frac{\theta}{2} = \frac{1 - \frac{4}{5}}{1 + \frac{4}{5}} = \frac{\frac{1}{5}}{\frac{9}{5}} = \frac{1}{9}$$
>
> 6.  $\csc 2\theta$  
>     Using $\csc 2\theta = \frac{1}{\sin 2\theta}$, $$\csc 2\theta = \frac{1}{\frac{24}{25}} = \frac{25}{24}$$

> [!QUESTION]
> Find the exact value of $\sin \frac{\theta}{2}$ and $\cos \frac{\theta}{2}$ given $\cos \theta = -\frac{1}{8}$.

> [!SOLUTION]
> First, calculate $\sin^2\theta$: $$\sin^2\theta = 1 - \cos^2\theta = 1 - \left(-\frac{1}{8}\right)^2 = 1 - \frac{1}{64} = \frac{63}{64}$$ Thus, $\sin \theta = \pm\sqrt{\frac{63}{64}} = \pm\frac{\sqrt{63}}{8}$.
>
> Using the half-angle formulas: $$\sin \frac{\theta}{2} = \pm\sqrt{\frac{1 - \cos\theta}{2}}, \quad \cos \frac{\theta}{2} = \pm\sqrt{\frac{1 + \cos\theta}{2}}$$
>
> Substitute $\cos \theta = -\frac{1}{8}$: $$\sin \frac{\theta}{2} = \pm\sqrt{\frac{1 - \left(-\frac{1}{8}\right)}{2}} = \pm\sqrt{\frac{1 + \frac{1}{8}}{2}} = \pm\sqrt{\frac{\frac{9}{8}}{2}} = \pm\sqrt{\frac{9}{16}} = \pm\frac{3}{4}$$
>
> $$\cos \frac{\theta}{2} = \pm\sqrt{\frac{1 + \left(-\frac{1}{8}\right)}{2}} = \pm\sqrt{\frac{1 - \frac{1}{8}}{2}} = \pm\sqrt{\frac{\frac{7}{8}}{2}} = \pm\sqrt{\frac{7}{16}} = \pm\frac{\sqrt{7}}{4}$$

> [!QUESTION]
> Without using a calculator, evaluate the following, leaving your answer in surd form where possible:
>
> 1.  $\sin 75^\circ + \sin 15^\circ$
>
> 2.  $\cos 105^\circ - \cos 15^\circ$

> [!SOLUTION]
> 1.  $\sin 75^\circ + \sin 15^\circ$ $$\sin 75^\circ + \sin 15^\circ = 2 \sin \frac{75^\circ + 15^\circ}{2} \cos \frac{75^\circ - 15^\circ}{2}$$ $$= 2 \sin 90^\circ \cos 30^\circ = 2 \times 1 \times \frac{\sqrt{3}}{2} = \sqrt{3}.$$
>
> 2.  $\cos 105^\circ - \cos 15^\circ$ $$\cos 105^\circ - \cos 15^\circ = -2 \sin \frac{105^\circ + 15^\circ}{2} \sin \frac{105^\circ - 15^\circ}{2}$$ $$= -2 \sin 60^\circ \sin 45^\circ = -2 \times \frac{\sqrt{3}}{2} \times \frac{\sqrt{2}}{2} = -\frac{\sqrt{6}}{2}.$$

> [!QUESTION]
> Find the exact value of $\sin 52.5^\circ \cos 7.5^\circ$.

> [!SOLUTION]
> $$\sin 52.5^\circ \cos 7.5^\circ = \text{Exact value is calculated as shown.}$$ Applying the formula, we obtain: $$\sin (52.5^\circ \cos 7.5^\circ) = \frac{\sin (52.5^\circ + 7.5^\circ) + \sin (52.5^\circ - 7.5^\circ)}{2}$$ $$= \frac{\sin 60^\circ + \sin 45^\circ}{2} = \frac{\frac{\sqrt{3}}{2} + \frac{\sqrt{2}}{2}}{2}$$ $$= \frac{\sqrt{3} + \sqrt{2}}{4}.$$

> [!QUESTION]
> Prove that $\sin^2 x - \sin^2 y = \sin (x + y) \sin (x - y)$.

> [!SOLUTION]
> We simplify the LHS and show that it is equal to the RHS. $$\text{LHS} = \sin^2 x - \sin^2 y \quad \text{(apply difference of two squares)}$$ $$= (\sin x + \sin y)(\sin x - \sin y)$$ Applying the respective factor formulae $$= \left[2 \sin \left( \frac{x + y}{2}\right)  \cos \left( \frac{x - y}{2}\right) \right] \left[2 \sin \left( \frac{x - y}{2}\right)  \cos \left( \frac{x + y}{2}\right) \right]$$ $$= 4 \sin\left(  \frac{x + y}{2}\right)  \cos \left( \frac{x + y}{2}\right)  \sin\left(  \frac{x - y}{2} \right) \cos \left( \frac{x - y}{2}\right) .$$ Simplifying using the double angle formula: $$= \sin (x + y) \sin (x - y).$$ Thus, $$\text{LHS} = \text{RHS}.$$
>
> **If we prove this identity from RHS to LHS,** $$\text{RHS }=\sin(x+y)\sin(x-y)$$. But $\sin(x+y)=\sin x\cos y + \cos x\sin y$ and $\sin(x-y)=\sin x\cos y - \cos x\sin y$. If we substitute $$\sin(x+y)\sin(x-y)=\left[ \sin x\cos y + \cos x\sin y\right] \left[ \sin x\cos y - \cos x\sin y\right]$$ What we have here is a difference of squares which will then be simplified to $$(\sin x\cos y)^2 - (\cos x\sin y)^2$$ $$\sin^2 x\cos^2 y - \cos^2 x\sin^2 y$$ At this point we will eliminate cosine using **Identity the equation**. We know that $\cos^2 A = 1 - \sin^2 A$. Thus $$=\sin^2 x(1-\sin^2 y) - (1-\sin^2 x) \sin^2 y$$ $$\boxed{ = \sin^2 x -\cancel{\sin^2 x \sin^2 y} +\cancel{\sin^2 x \sin^2 y}-\sin^2 y = \sin^2 x - \sin^2 y = \text{LHS}}$$

> [!QUESTION]
> Write the expression $\cos 3x \cos 5x$ as a sum of two trigonometric functions.

> [!SOLUTION]
> $$\cos 3x \cos 5x = \frac{\cos(3x + 5x) + \cos(3x - 5x)}{2}$$ $$= \frac{\cos 8x + \cos (-2x)}{2}.$$ Since $\cos(-2x) = \cos 2x$, we have: $$\cos 3x \cos 5x = \frac{\cos 8x + \cos 2x}{2}.$$

> [!QUESTION]
> Express the following as a product of sine and cosine:
>
> 1.  $\sin 5x + \sin 3x$
>
> 2.  $\cos 2t - \cos 3t$

> [!SOLUTION]
> 1.  $\sin 5x + \sin 3x$ $$\sin 5x + \sin 3x = 2 \sin \frac{5x + 3x}{2} \cos \frac{5x - 3x}{2}$$ $$= 2 \sin 4x \cos x.$$
>
> 2.  $\cos 2t - \cos 3t$ $$\cos 2t - \cos 3t = -2 \sin \frac{2t + 3t}{2} \sin \frac{2t - 3t}{2}$$ $$= -2 \sin \frac{5t}{2} \sin \frac{-t}{2}.$$ Simplifying further: $$= 2 \sin \frac{5t}{2} \sin \frac{t}{2}.$$

> [!QUESTION]
> Evaluate the following, leaving your answer in surd form:
>
> 1.  $\sin 75^\circ - \sin 15^\circ$
>
> 2.  $\cos 75^\circ \cos 15^\circ$

> [!SOLUTION]
> 1.  $\sin 75^\circ - \sin 15^\circ$ $$\sin 75^\circ - \sin 15^\circ = 2 \cos \frac{75^\circ + 15^\circ}{2} \sin \frac{75^\circ - 15^\circ}{2}$$ $$= 2 \cos 45^\circ \sin 30^\circ = 2 \cdot \frac{\sqrt{2}}{2} \cdot \frac{1}{2}$$ $$= \frac{\sqrt{2}}{2}.$$
>
> 2.  $\cos 75^\circ \cos 15^\circ$ $$\cos 75^\circ \cos 15^\circ = \frac{\cos(75^\circ + 15^\circ) + \cos(75^\circ - 15^\circ)}{2}$$ $$= \frac{\cos 90^\circ + \cos 60^\circ}{2} = \frac{0 + \frac{1}{2}}{2}$$ $$= \frac{1}{4}.$$

> [!QUESTION]
> Prove that $\frac{\sin 4x + \sin 6x}{\cos 4x - \cos 6x} = \cot x$

> [!SOLUTION]
> $$\text{LHS} = \frac{2 \sin \frac{4x + 6x}{2} \cos \frac{4x - 6x}{2}}{-2 \sin \frac{4x + 6x}{2} \sin \frac{4x - 6x}{2}}$$ $$= -\cot \frac{4x - 6x}{2} = -\cot(-x) = \cot x.$$ Hence, $\text{LHS} = \text{RHS}$.

> [!QUESTION]
> Prove that $\frac{\sin x + 2 \sin 2x + \sin 3x}{\cos x + 2 \cos 2x + \cos 3x} = \tan 2x$

> [!SOLUTION]
> Using the sum-to-product identities: $$\text{Numerator: } \sin x + \sin 3x + 2 \sin 2x = 2 \sin 2x \cos x + 2 \sin 2x = 2 \sin 2x (\cos x + 1).$$ $$\text{Denominator: } \cos x + \cos 3x + 2 \cos 2x = 2 \cos 2x \cos x + 2 \cos 2x = 2 \cos 2x (\cos x + 1).$$ Simplifying: $$\text{LHS} = \frac{2 \sin 2x (\cos x + 1)}{2 \cos 2x (\cos x + 1)} = \tan 2x.$$ Hence, $\text{LHS} = \text{RHS}$.

## Graphs of Trigonometric Functions

### Core Insights

> [!DEFINITION] Periodicity of Trigonometric Functions
> A function is said to be periodic if $f(x)=f(x+c)$, where $c$ is a constant that we call the period of the function. Graphically, this means that if we shift the function by a constant "distance" along the horizontal axis, we see the same picture again.

The periods of the **primary trigonometric functions** are as follows:

- **Sine and Cosine:** The period is $2\pi$. $$\sin(x + 2\pi) = \sin x, \quad \cos(x + 2\pi) = \cos x$$

- **Tangent:** The period is $\pi$. $$\tan(x + \pi) = \tan x$$

This means the pattern of the sine and cosine waves repeats every $2\pi$. And for tangent, the pattern repeats after every interval of length $\pi$.

#### Graphs of $y=\sin x \text{, } y=\cos x \text{ and }y=\tan x$

Here, we will look at the basic forms of trigonometric functions. These forms determine the general traits of trig graphs before any graph-shifting agents (constants) are introduced. The angle used for the plotting of these graphs is always measured in **radians**. In addition, we mostly consider the values of quadrantal angles (the section) when determining the primary coordinates of the respective graphs.

1.  **Graph of $y = \sin x$**  
    Recall the section; we saw that the range of $\sin x$ is $-1 \leq \sin x \leq 1$. As such, the graph of sine oscillates between $-1 \text{ and } 1$, and it is enclosed between lines $y=-1 \text{ and } y = 1$.  
      
    When plotting the graph of sine, it is enough to plot only for $0 \leq x \leq 2\pi$ because, due to periodicity, the graph repeats after this interval. To extract the pattern, we will divide the interval into four sub-intervals based on the quadrants and use the values of quadrantal angles. These sub-intervals are,

    1.  $0 \text{ to } \frac{\pi}{2}$

    2.  $\frac{\pi}{2} \text{ to } \pi$

    3.  $\pi \text{ to }\frac{3\pi}{2}$

    4.  $\frac{3\pi}{2} \text{ to } 2\pi$

    |           Sub-Interval            |           Values           |                            |        Change in $\sin x$         |
    |:---------------------------------:|:--------------------------:|:--------------------------:|:---------------------------------:|
    |   $0 \text{ to } \frac{\pi}{2}$   |        $\sin 0 = 0$        |   $\sin \frac{\pi}{2}=1$   | Increases form $0 \text{ to } 1$  |
    |  $\frac{\pi}{2} \text{ to } \pi$  |   $\sin \frac{\pi}{2}=1$   |        $\sin \pi=0$        | Decreases from $1 \text{ to } 0$  |
    |  $\pi \text{ to }\frac{3\pi}{2}$  |        $\sin \pi=0$        | $\sin \frac{3\pi}{2} = -1$ | Decreases from $0 \text{ to } -1$ |
    | $\frac{3\pi}{2} \text{ to } 2\pi$ | $\sin \frac{3\pi}{2} = -1$ |      $\sin 2\pi = 0$       | Increases from $-1 \text{ to } 0$ |

    *Values and intervals for a Cosine graph*

    According to the table, we can plot a smooth **Sine wave** as shown below.

    ![Graph of y=sin x](../../resources/images/fig-031.svg)

    *Graph of $y=\sin x$*

2.  **Graph of $y=\cos x$**  
    Everything from range to period is the same except the values of quadrantal angles. As such, we will go straight to determining the pattern of the graph.

    |           Sub-Interval            |           Values           |                           |        Change in $\sin x$         |
    |:---------------------------------:|:--------------------------:|:-------------------------:|:---------------------------------:|
    |   $0 \text{ to } \frac{\pi}{2}$   |        $\cos 0 = 1$        |  $\cos \frac{\pi}{2}=0$   | Decreases form $1 \text{ to } 0$  |
    |  $\frac{\pi}{2} \text{ to } \pi$  |   $\cos \frac{\pi}{2}=0$   |       $\cos \pi=-1$       | Decreases from $0 \text{ to } -1$ |
    |  $\pi \text{ to }\frac{3\pi}{2}$  |       $\cos \pi=-1$        | $\cos \frac{3\pi}{2} = 0$ | Increases from $-1 \text{ to } 0$ |
    | $\frac{3\pi}{2} \text{ to } 2\pi$ | $\cos \frac{3\pi}{2} = -1$ |      $\cos 2\pi = 0$      | Increases from $0 \text{ to } 1$  |

    *Values and intervals for a Cosine graph*

    And its graph is as follows.

    ![Graph of y=cos x](../../resources/images/fig-032.svg)

    *Graph of $y=\cos x$*

3.  **Graph of $y=\tan x$**  
    The tangent function $y = \tan x$ has the following properties:

    The function $\tan x$ increases without bound (approaches $+\infty$) as $x \to \frac{\pi}{2}^-$ and $x \to \frac{3\pi}{2}^-$. Similarly, $\tan x$ decreases without bound (approaches $-\infty$) as $x \to \frac{\pi}{2}^+$ and $x \to \frac{3\pi}{2}^+$. These vertical asymptotes occur wherever $\cos x = 0$, because $\tan x = \frac{\sin x}{\cos x}$. This is because $\tan x$ is undefined when $x = \frac{\pi}{2} + k\pi$ for all integers $k$, since division by zero occurs. The domain of $y = \tan x$ is therefore: $$\text{Domain} = \{ x \in \mathbb{R} \mid x \neq \frac{\pi}{2} + k\pi, \, k \in \mathbb{Z} \}.$$

    The tangent function is periodic with a period of $\pi$. This means: $$\tan(x + \pi) = \tan(x) \quad \text{for all } x \in \mathbb{R}.$$

    The function crosses the x-axis whenever $\tan x = 0$, which occurs when $\sin x = 0$. These x-intercepts are located at: $$x = k\pi, \quad k \in \mathbb{Z}.$$

    The vertical asymptotes of tangent occur where the function is undefined: $$x = \frac{\pi}{2} + k\pi, \quad k \in \mathbb{Z}.$$ These asymptotes divide the graph into repeating segments over intervals of $\pi$, and between each pair of consecutive asymptotes, $y = \tan x$ is strictly increasing.

    The range of $y = \tan x$ is all real numbers: $$\text{Range} = (-\infty, \infty).$$

    The graph of $y = \tan x$ exhibits vertical asymptotes at $x = \frac{\pi}{2} + k\pi$, x-intercepts at $x = k\pi$, and repeats every $\pi$. The function increases monotonically within each interval, transitioning from $-\infty$ to $+\infty$ as $x$ approaches the asymptotes.

    ![Graph of y = tan x](../../resources/images/fig-033.svg)

    *Graph of $y = \tan x$*

#### Graphs of $y=\sec x$, $y=\csc x$ and $y=\cot x$

1.  **Graph of $y = \sec x$**

    The secant function is the reciprocal of the cosine function:

    $$\sec(x) = \frac{1}{\cos(x)}$$

    - **Domain:** All real numbers except where $\cos(x) = 0$, which occurs at $x = \frac{\pi}{2} + n\pi$, where $n$ is an integer.

    - **Range:** $(- \infty, -1] \cup [1, \infty)$

    - **Periodicity:** The function has a period of $2\pi$.

    - **Vertical Asymptotes:** At $x = \frac{\pi}{2} + n\pi$, due to $\cos(x) = 0$ at these points, making $\sec(x)$ undefined.

    The graph of $\sec(x)$ consists of a series of U-shaped curves opening upwards or downwards, depending on the sign of $\cos(x)$. Between each pair of vertical asymptotes, the secant graph mirrors the behaviour of the cosine graph, but with values inverted and stretched away from the x-axis.  
      
    ![Graph of y=sec x](../../resources/images/fig-034.svg)

    *Graph of $y=\sec x$*

2.  **Cosecant Function $y=\csc x$**

    The cosecant function is the reciprocal of the sine function:

    $$\csc(x) = \frac{1}{\sin(x)}$$

    - **Domain:** All real numbers except where $\sin(x) = 0$, which occurs at $x = n\pi$, where $n$ is an integer.

    - **Range:** $(- \infty, -1] \cup [1, \infty)$

    - **Periodicity:** The function has a period of $2\pi$.

    - **Vertical Asymptotes:** At $x = n\pi$, due to $\sin(x) = 0$ at these points, making $\csc(x)$ undefined.

    The graph of $\csc(x)$ consists of a series of U-shaped curves similar to those of the secant function. These curves open upwards or downwards, depending on the sign of $\sin(x)$. Between each pair of vertical asymptotes, the cosecant graph mirrors the behaviour of the sine graph, but with values inverted and stretched away from the x-axis.

    ![Graph of y=csc x](../../resources/images/fig-035.svg)

    *Graph of $y=\csc x$*

3.  **Cotangent Function ($\cot$)**

    The cotangent function is the reciprocal of the tangent function:

    $$\cot(x) = \frac{1}{\tan(x)} = \frac{\cos(x)}{\sin(x)}$$

    - **Domain:** All real numbers except where $\sin(x) = 0$, which occurs at $x = n\pi$, where $n$ is an integer.

    - **Range:** All real numbers $(- \infty, \infty)$

    - **Periodicity:** The function has a period of $\pi$.

    - **Vertical Asymptotes:** At $x = n\pi$, due to $\sin(x) = 0$ at these points, making $\cot(x)$ undefined.

    The graph of $\cot(x)$ consists of a series of decreasing curves that approach vertical asymptotes at $x = n\pi$. Unlike the tangent function, which increases from negative to positive infinity between asymptotes, the cotangent function decreases from positive to negative infinity between asymptotes.

    ![Graph of y=cot x](../../resources/images/fig-036.svg)

    *Graph of $y=\cot x$*

#### Graph Shifting

In College Algebra, we looked at how basic graphs of different functions change when constants are introduced. These changes of form were referred to as **graph shifting**, and they include:

1.  **Vertical shifts**  
    This is a change in which a graph is pushed upward or downward from its original position, depending on the sign of the constant. In this shift, the basic graph is shifted vertically upward if a constant is added to the output of the basic function, and it is shifted vertically downward if a constant is subtracted. Therefore, the shift is defined as $$\begin{aligned}
            &\text{Upward Shift:} \quad \quad y=f(x)+c\\
            &\text{Downward Shift:} \quad \quad y=f(x)-c
        \end{aligned}$$ To visualise how this works in terms of trigonometric functions, let’s look at the graphs of $y=\cos (x) +2$ and $y=\cos (x) -2$ in the figure

    ![Graph of y=cos (x)+2 and y=cos (x)-2](../../resources/images/fig-037.svg)

    *Graph of $y=\cos (x)+2$ and $y=\cos (x)-2$*

2.  **Horizontal Shifts**  
    In this change, the graph is shifted left or right from its original position. This occurs when a constant is added to or subtracted from the input of the original function. The graph is therefore pushed to the **right when a constant is subtracted and to the left when the constant is added**. $$\begin{aligned}
            &\text{Left Shift:} \quad \quad y=f(x+c)\\
            &\text{Right Shift:} \quad \quad y=f(x-c)
        \end{aligned}$$ Let’s visualise by looked at the graphs of $y=\sin(x+\frac{\pi}{5})$ and $y=\sin(x-\frac{\pi}{3})$.

    ![Graph of y=cos(x+frac{pi}{3}) and y=cos(x-frac{pi}{5})](../../resources/images/fig-038.svg)

    *Graph of $y=\cos(x+\frac{\pi}{3})$ and $y=\cos(x-\frac{\pi}{5})$*

    The figure may not be easy to understand. But you only need to focus on the idea. Using graphing calculators like [DESMOS](https://www.desmos.com/calculator) or [GEOGEBRA](https://www.geogebra.org/classic), you can try these plots to visualise how they switch positions when different constants are introduced. For better understanding, review the work on Functions from college algebra.  
      
    In addition, it can be noted that the graph of Sine is the graph of cosine shifted to the right by $\frac{\pi}{2}$ units and the graph of Cosine is the graph of sine that has been shifted $\frac{\pi}{2}$ units to the left. For example, the graph of $y=\cos \left(x-\frac{\pi}{2}\right)$ is the same as the graph of $y=\sin x$ in the figure.

    ![Graph of y=cos left(x-frac{pi}{2}right)](../../resources/images/fig-039.svg)

    *Graph of $y=\cos \left(x-\frac{\pi}{2}\right)$*

3.  **Stretching and Shrinking**  
    In this graph shift, the period is either increased or reduced. This occurs when the input angle changes; therefore, it is affected by multiplying the input angles (which involve the domain, $x$) by a constant.

    - If it is greater than $1$, the graph shrinks. This occurs because the period decreases as the input angles increase by larger multiples, and the function reaches its maximum value (say, $2\pi$) at a multiple of a smaller angle.

    - If the constant is a fraction ($0<c<1$), the graph stretches. In this case, the input angles are divided continuously, and the period increases.

    Consider the figure where the graphs of $y=\sin \left(\frac{1}{2}x \right)$ and $y=\sin (2x)$ have been plotted in relation to the graph of $y=\sin x$. Here, you will note that the graph of $y=\sin (2x)$ used a domain $\left[ 0,\pi \right]$ to complete one sine wave. That’s because the period shrinks to $\pi$, and multiplying the new period, $\pi$, by the constant $2$ gives the original period $2\pi$. On the other hand, the graph of $y=\sin \left(\frac{1}{2}x \right)$ needed a whole domain $\left[ 0,4\pi\right]$ to complete one sine wave. Here, the period stretches to $4\pi$, and even with the constant multiplier, you still get $2\pi$.

    ![Graphs of y=sin left(frac{1}{2}x right) and y=sin (2x) in relation to the graph of y=sin x](../../resources/images/fig-040.svg)

    *Graphs of $y=\sin \left(\frac{1}{2}x \right)$ and $y=\sin (2x)$ in relation to the graph of $y=\sin x$*

4.  **Amplitude and Inversion**  
    Amplitude is affected by the range of trigonometric functions because the highest value a graph can reach is the maximum value the function can produce. That means, to alter the amplitude, we should multiply the function's output by a constant. Depending on the sign of the constant, the resulting graphs behave differently.

    - **Positive Constants** increase or decrease (whole number and fraction, respectively) the amplitude of the graphs and don’t affect the original shape of the functions.

    - However, **Negative Constants** do the same task as the positive ones, except that they go ahead and invert the graphs.

    Consider the figure

    ![Graphs of y=frac{1}{2}sin left(x right), y=2sin (x) and y=-frac{3}{2}sin x](../../resources/images/fig-041.svg)

    *Graphs of $y=\frac{1}{2}\sin \left(x \right)$, $y=2\sin (x)$ and $y=-\frac{3}{2}\sin x$*

#### Graphs of $y=a\sin(bx+c)+d$ and $y=a\cos(bx+c)+d$

Here, we will try to combine all the concepts we have seen on graph shifting (the section). Here we will consider the graphs in the form $$\begin{aligned}
    &y=a\sin(bx+c)+d \text{ and } y=a\cos(bx+c)+d \\
    &\forall \text{ } a, b, c, d \in \mathbb{R}
\end{aligned}$$ For now we already know that $a$ affects the amplitude no matter the sign. Hence, the amplitude is always $|a|$. We also know that $d$ shows whether we are pushing the graph up, down, or leaving it in its original position. That means the real drama occurs inside the brackets on $bx+c$. Since the sine wave for the graph of $y = \sin(bx + c)$ is obtained if $bx + c$ varies from $0$ to $2\pi$, that is, if $x$ ranges from

$$-\frac{c}{b} \quad \text{to} \quad \frac{2\pi - c}{b} = \frac{2\pi}{b} - \frac{c}{b}.$$

Continuing with this approach to derive the phase shifts is complicated and not very clear (check your course modules and lecture notes). Since we know what every constant affects, let’s keep it simple and choose the easy approach. **Keep things simple and chill, guys!**  
  

1.  **Amplitude:**  
    This is the easiest. As shown already, amplitude is $|a|$.

2.  **Period:**  
    The period of sine and cosine is $2\pi$. As we said, the product of the constant on $x$ and the new period gives us the original period, $2\pi$. Hence $$\begin{aligned}
            &\text{Period} \times b=2\pi\\
            &\text{Period}=\frac{2\pi}{b}
        \end{aligned}$$

3.  **Step:**  
    The step is the distance between consecutive points on the plot. Since we use quadrantal angles, we technically divide the period into $4$ parts. Therefore, $$\text{Step}=\frac{Period}{4}$$

4.  **Domain:**  
    Since we have seen that $bx+c$ varies from $0$ to $2\pi$, our domain will run from where $bx+c=0$ to where $bx+c=2\pi$. Solving these two equations for $x$ will give us the domain, $\left[\text{Min}, \text{Max} \right]$. Then, we will add the step to the min value recursively until we reach the max value and create the set form of the domain. The angles in the domain set correspond to the quadrantal angles in the table and the sine and cosine trend tables, respectively.

> [!NOTE] Phase Shifts Hijacked!
> Knowing where the graph will be shifted to is useless with this approach since you know where your plot is starting from and you know where it ends. Therefore, we don’t need to apply any crazy concept here, and we can happily go ahead and make our plots.

### Worked Examples

> [!QUESTION]
> Sketch the graph of $y=4 \cos \frac{x}{2}$

> [!SOLUTION]
> - The amplitude is $|4|=4$.
>
> - The period is given by: $$\frac{2\pi}{b}=\frac{2\pi}{\frac{1}{2}}=4\pi$$
>
> - Step: $$\text{Step}=\frac{\text{Period}}{4}=\pi$$
>
> - Domain: $[0,4\pi]$. After adding the step to the minimum value of $x$ continuously, we get the function's domain. Thus, $0+\pi$ gives $\pi$, $\pi+\pi$ gives $2\pi$, $2\pi+\pi$ gives $3\pi$ and finally $3\pi+\pi$ gives $4\pi$. This gives the domain set as follows: $x=\{0,\pi,2\pi,3\pi,4\pi\}$.
>
> - Values: Here, we will combine these values with the corresponding quadrantal angles according to the amplitude.
>
>   - $x =0$, $y=4$ (maximum)
>
>   - $x =\pi$, $y=0$ (crosses axis)
>
>   - $x =2\pi$, $y=-4$ (minimum)
>
>   - $x =3\pi$, $y=0$ (crosses axis)
>
>   - $x =4\pi$, $y=4$ (maximum)
>
> ![Graph of y=4cosfrac{x}{2}.](../../resources/images/fig-042.svg)
>
> *Graph of $y=4\cos\frac{x}{2}$.*

> [!QUESTION]
> Sketch the graphs of $y = -\sin(2x)$

> [!SOLUTION]
> - The amplitude $| -1 | = 1$. Since the coefficient is negative, the graph is reflected across the x-axis.
>
> - The period is given by: $$\frac{2\pi}{2} = \pi$$
>
> - Step: $$\text{Step} = \frac{\pi}{4}$$
>
> - Domain: $[0, \pi]$. Key points: $x = 0, \frac{\pi}{4}, \frac{\pi}{2}, \frac{3\pi}{4}, \pi$.  
>   **Values:**
>
>   - $x = 0, \quad y = 0$
>
>   - $x = \frac{\pi}{4}, \quad y = -1 \quad \text{(minimum)}$
>
>   - $x = \frac{\pi}{2}, \quad y = 0 \quad \text{(crosses axis)}$
>
>   - $x = \frac{3\pi}{4}, \quad y = 1 \quad \text{(maximum)}$
>
>   - $x = \pi, \quad y = 0 \quad \text{(crosses axis)}$
>
> ![Graph of y = -sin(2x)](../../resources/images/fig-043.svg)
>
> *Graph of $y = -\sin(2x)$*

> [!QUESTION]
> Sketch the graph of $y=2+\tan(x)$

> [!SOLUTION]
> The graph of tangent has different characteristics than the others. So, always be careful:
>
> - **Amplitude:** Not applicable.
>
> - **Period:** $\pi$
>
> - **Step:** This is also not technically applicable, but we always need to know where the asymptotes will be. But now we have a vertical shift, instead of having a normal intercept. See the graphical call for Box $y = 2$ at the point $x$ on the normal intercept (marked with $x = 0$).
>
> - **Domain:** Includes vertical asymptotes ($x = \frac{\pi}{2}, x = \frac{3\pi}{2}, \ldots$)
>
>   **Values (with vertical shift $+2$):**
>
>   - $x = \frac{\pi}{6}, \quad y = 1$
>
>   - $x = 0, \quad y = 2$
>
>   - $x = \frac{\pi}{3}, \quad y = 3$
>
> ![Graph of y=2+tan(x)](../../resources/images/fig-044.svg)
>
> *Graph of $y=2+\tan(x)$*

> [!QUESTION]
> Sketch the graph of $y=-6\cos(2x)$

> [!SOLUTION]
> - The amplitude is $|-6|=6$.
>
> - The period is given by: $$\frac{2\pi}{b}=\frac{2\pi}{2}=\pi$$
>
> - Step: $$\text{Step}=\frac{\text{Period}}{4}=\frac{\pi}{4}$$
>
> - Domain: $[0,\pi]$. Key points: $x=0$, $\frac{\pi}{4}$, $\frac{\pi}{2}$, $\frac{3\pi}{4}$, $\pi$.
>
> - Values:
>
>   - $x=0, \quad y=-6\quad\text{(minimum)}$
>
>   - $x=\frac{\pi}{4}, \quad y=0\quad\text{(crosses axis)}$
>
>   - $x=\frac{\pi}{2}, \quad y=6\quad\text{(maximum)}$
>
>   - $x=\frac{3\pi}{4}, \quad y=0\quad\text{(crosses axis)}$
>
>   - $x=\pi, \quad y=-6\quad\text{(minimum)}$
>
> ![Figure of y=-6cos(2x)](../../resources/images/fig-045.svg)
>
> *Figure of $y=-6\cos(2x)$*

> [!QUESTION]
> Sketch the graphs of the following functions.
>
> - $f(x) = 2\sin\left( 2x - \frac{\pi}{2} \right)$
>
> - $y = \cos\left( x + \frac{\pi}{3} \right)$

> [!SOLUTION]
> 1.  Consider $f(x) = 2\sin\left( 2x - \frac{\pi}{2} \right)$:
>
>     - The amplitude is $|2| = 2$.
>
>     - The period is given by $\frac{2\pi}{b} = \frac{2\pi}{2} = \pi$.
>
>     - Step is $\frac{Period}{4}=\frac{\pi}{4}$
>
>     - Domain  
>       Minimum value: $2x - \frac{\pi}{2}=0$, if we solve, $x=\frac{\pi}{4}$  
>       Maximum value: $2x - \frac{\pi}{2}=2\pi$, after solving, $x=\frac{5\pi}{4}$  
>       Therefore, $\text{Domain}=[\frac{\pi}{4},\frac{5\pi}{4}]$.  
>       Here, we will find the domain in set form as follows: $\frac{\pi}{4} + \frac{\pi}{4} = \frac{\pi}{2}$, $\frac{\pi}{2} + \frac{\pi}{4} = \frac{3\pi}{4}$, and so on. Hence the domain is: $$x=\left\lbrace \frac{\pi}{4}, \frac{\pi}{2},\frac{3\pi}{4},\pi, \frac{5\pi}{4}\right\rbrace$$After all this, we will plot the graph.
>
>     ![Graph of y = 2sin(2x-frac{pi}{2})](../../resources/images/fig-046.svg)
>
>     *Graph of $y = 2\sin(2x-\frac{\pi}{2})$*
>
> 2.  Consider $y = \cos\left( x + \frac{\pi}{3} \right)$:
>
>     - The amplitude is $1$ (default for cosine).
>
>     - The period is $\frac{2\pi}{1} = 2\pi$.
>
>     - Step: $\frac{\text{period}}{4}=\frac{2\pi}{4}=\frac{\pi}{2}$
>
>     - Domain:
>
>       - Minimum point $(x)$: $x + \frac{\pi}{3}=-\frac{\pi}{3}$
>
>       - Maximum point $(x)$: $x + \frac{\pi}{3}=2\pi=\frac{5\pi}{3}$
>
>       - Therefore, Domain is $x=\left\lbrace -\frac{\pi}{3},\frac{\pi}{6}, \frac{2\pi}{3},\frac{7\pi}{6}, \frac{5\pi}{3}\right\rbrace$
>
> ![Graph of y = cos(x+frac{pi}{3})](../../resources/images/fig-047.svg)
>
> *Graph of $y = \cos(x+\frac{\pi}{3})$*

> [!QUESTION]
> Sketch the graph of $y = 3\sin\left(2x + \frac{\pi}{2}\right) - 1$

> [!SOLUTION]
> - The amplitude is $|3| = 3$.
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{2} = \pi$$
>
> - Vertical shift: Down by $1$ unit ($d = -1$).
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{\pi}{4}$$
>
> - Domain:
>
>   - Min Value, x: $2x + \frac{\pi}{2} = 0$; $x = -\frac{\pi}{4}$
>
>   - Max Value, x: $2x + \frac{\pi}{2} = 2\pi$; $x = \frac{3\pi}{4}$
>
> Therefore, the domain is $\left[-\frac{\pi}{4}, \frac{3\pi}{4}\right]$. Key points: $$x = \left\{-\frac{\pi}{4}, 0, \frac{\pi}{4}, \frac{\pi}{2}, \frac{3\pi}{4}\right\}$$
>
> - Values:
>
>   - $x = -\frac{\pi}{4}$, $y = -1$ (crosses axis)
>
>   - $x = 0$, $y = 2$ (maximum)
>
>   - $x = \frac{\pi}{4}$, $y = -1$ (crosses axis)
>
>   - $x = \frac{\pi}{2}$, $y = -4$ (minimum)
>
>   - $x = \frac{3\pi}{4}$, $y = -1$ (crosses axis)
>
> ![Graphs of y = cosleft(x + frac{pi}{3}right)](../../resources/images/fig-048.svg)
>
> *Graphs of $y = \cos\left(x + \frac{\pi}{3}\right)$*

> [!QUESTION]
> Sketch the graph of $y = -2\cos\left(\frac{x}{3} - \frac{\pi}{6}\right) + 4$

> [!SOLUTION]
> - The amplitude is $|-2| = 2$.
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{\frac{1}{3}} = 6\pi$$
>
> - Vertical shift: Up by $4$ units ($d = 4$).
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{6\pi}{4} = \frac{3\pi}{2}$$
>
> [//]: # (separator)
>
> - Domain:
>
>   - Min Value, x: $\frac{x}{3} - \frac{\pi}{6} = 0$; $x = \frac{\pi}{2}$
>
>   - Max Value, x: $\frac{x}{3} - \frac{\pi}{6} = 2\pi$; $x = \frac{13\pi}{6}$
>
>   Therefore, the Domain is $\left[\frac{\pi}{2}, \frac{13\pi}{2}\right]$. Key points: $$x = \left\{\frac{\pi}{2}, 2\pi, \frac{7\pi}{2}, 5\pi, \frac{13\pi}{2}\right\}$$
>
> - Values:
>
>   - $x = \frac{\pi}{2}$, $y = 2$ (minimum)
>
>   - $x = 2\pi$, $y = 4$ (crosses axis)
>
>   - $x = \frac{7\pi}{2}$, $y = 6$ (maximum)
>
>   - $x = 5\pi$, $y = 4$ (crosses axis)
>
>   - $x = \frac{13\pi}{2}$, $y = 2$ (minimum)
>
> ![Graph of y = -2cosleft(frac{x}{3} - frac{pi}{6}right) + 4](../../resources/images/fig-049.svg)
>
> *Graph of $y = -2\cos\left(\frac{x}{3} - \frac{\pi}{6}\right) + 4$*

> [!QUESTION]
> Sketch the graph of $y = 4\sin(3x - \pi) + 2$

> [!SOLUTION]
> - The amplitude is $|4| = 4$.
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{3}$$
>
> - Vertical shift: Up by $2$ units ($d = 2$), axis is $y = 2$.
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{2\pi}{12} = \frac{\pi}{6}$$
>
> - Domain:
>
>   - Min Value, x: $3x - \pi = 0$; $x = \frac{\pi}{3}$
>
>   - Max Value, x: $3x - \pi = 2\pi$; $x = \pi$
>
>   Hence, the domain is $\left[\frac{\pi}{3}, \pi\right]$. Key points: $$x = \left\{\frac{\pi}{3}, \frac{\pi}{2}, \frac{2\pi}{3}, \frac{5\pi}{6}, \pi\right\}$$
>
> - Values:
>
>   - $x = \frac{\pi}{3}$, $y = 2$ (crosses axis)
>
>   - $x = \frac{\pi}{2}$, $y = 6$ (maximum)
>
>   - $x = \frac{2\pi}{3}$, $y = 2$ (crosses axis)
>
>   - $x = \frac{5\pi}{6}$, $y = -2$ (minimum)
>
>   - $x = \pi$, $y = 2$ (crosses axis)
>
> ![Graph of y = 4sin(3x - pi) + 2](../../resources/images/fig-050.svg)
>
> *Graph of $y = 4\sin(3x - \pi) + 2$*

> [!QUESTION]
> Sketch the graph of $y = 5\sin\left(\frac{\pi}{2}x + \frac{\pi}{4}\right)$

> [!SOLUTION]
> - The amplitude is $|5| = 5$.
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{\frac{\pi}{2}} = 4$$
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{4}{4} = 1$$
>
> - Domain:
>
>   - Min Value, x: $\frac{\pi}{2}x + \frac{\pi}{4} = 0$; $x = -\frac{1}{2}$
>
>   - Max Value, x: $\frac{\pi}{2}x + \frac{\pi}{4} = 2\pi$; $x = \frac{7}{2}$
>
>   Thus, the domain is $\left[-\frac{1}{2}, \frac{7}{2}\right]$. Key points: $$x = \left\{-\frac{1}{2}, \frac{1}{2}, \frac{3}{2}, \frac{5}{2}, \frac{7}{2}\right\}$$
>
> - Values:
>
>   - $x = -\frac{1}{2}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{1}{2}$, $y = 5$ (maximum)
>
>   - $x = \frac{3}{2}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{5}{2}$, $y = -5$ (minimum)
>
>   - $x = \frac{7}{2}$, $y = 0$ (crosses axis)
>
> ![Graph of y = 5sinleft(frac{pi}{2}x + frac{pi}{4}right)](../../resources/images/fig-051.svg)
>
> *Graph of $y = 5\sin\left(\frac{\pi}{2}x + \frac{\pi}{4}\right)$*

> [!QUESTION]
> Sketch the graph of $y = -3\cos\left(4x - \frac{\pi}{3}\right)$

> [!SOLUTION]
> - The amplitude is $|-3| = 3$ (inverted).
>
> [//]: # (separator)
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{4} = \frac{\pi}{2}$$
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{\pi}{8}$$
>
> - Domain:
>
>   - Min Value, x: $4x - \frac{\pi}{3} = 0$; $x = \frac{\pi}{12}$
>
>   - Max Value, x: $4x - \frac{\pi}{3} = 2\pi$; $x = \frac{7\pi}{12}$
>
>   Hence, the domain is $\left[\frac{\pi}{12}, \frac{\pi}{12} + \frac{\pi}{2}\right]$. Key points: $$x = \left\{\frac{\pi}{12}, \frac{5\pi}{24}, \frac{\pi}{3}, \frac{11\pi}{24}, \frac{7\pi}{12}\right\}$$
>
> - Values:
>
>   - $x = \frac{\pi}{12}$, $y = -3$ (minimum)
>
>   - $x = \frac{5\pi}{24}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{\pi}{3}$, $y = 3$ (maximum)
>
>   - $x = \frac{11\pi}{24}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{7\pi}{12}$, $y = -3$ (minimum)
>
> ![Graph of y = -3cosleft(4x - frac{pi}{3}right)](../../resources/images/fig-052.svg)
>
> *Graph of $y = -3\cos\left(4x - \frac{\pi}{3}\right)$*

> [!QUESTION]
> Sketch the graph of $y = 2\sin\left(6x - \frac{\pi}{2}\right)$

> [!SOLUTION]
> - The amplitude is $|2| = 2$.
>
> - The period is given by: $$\frac{2\pi}{b} = \frac{2\pi}{6} = \frac{\pi}{3}$$
>
> - Step: $$\text{Step} = \frac{\text{Period}}{4} = \frac{\pi}{12}$$
>
> - Domain:
>
>   - Min Value, x: $6x - \frac{\pi}{2} = 0$; $x = \frac{\pi}{12}$
>
>   - Max Value, x: $6x - \frac{\pi}{2} = 2\pi$; $x = \frac{5\pi}{12}$
>
>   Hence, the domain is $\left[\frac{\pi}{12}, \frac{5\pi}{12}\right]$. Key points: $$x = \left\{\frac{\pi}{12}, \frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}, \frac{5\pi}{12}\right\}$$
>
> - Values:
>
>   - $x = \frac{\pi}{12}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{\pi}{6}$, $y = 2$ (maximum)
>
>   - $x = \frac{\pi}{4}$, $y = 0$ (crosses axis)
>
>   - $x = \frac{\pi}{3}$, $y = -2$ (minimum)
>
>   - $x = \frac{5\pi}{12}$, $y = 0$ (crosses axis)
>
> ![Graph of y = 2sinleft(6x - frac{pi}{2}right)](../../resources/images/fig-053.svg)
>
> *Graph of $y = 2\sin\left(6x - \frac{\pi}{2}\right)$*

> [!QUESTION]
> Sketch the graph of $y = \tan\left(2x - \frac{\pi}{6}\right) - 2$.

> [!SOLUTION]
> We know that the graph of tangent is a little different from the graphs of sine and cosine. Therefore, the approach will be different but not complicated. We will explore very simple ideas to manage a plot as follows:
>
> - Amplitude: Not applicable
>
> - Period: As we have seen so far, the coefficient of $x$ affects the period. And since the period of tangent is $\pi$, the period for this graph will be $\frac{\pi}{b} = \frac{\pi}{2}$
>
> - Domain: The graph of tangent is sandwiched between two vertical asymptotes at points where tangent is undefined. For a most basic cycle, these points are $-\frac{\pi}{2}$ and $\frac{\pi}{2}$. Therefore, to determine the domain, we find the points where $2x - \frac{\pi}{6} =-\frac{\pi}{2}$ and $ 2x- \ frac {\ pi} {6} = \frac{\pi}{2}$.
>
>   - $x$ - Min: $2x - \frac{\pi}{6} = -\frac{\pi}{2}$; $x = -\frac{\pi}{6}$
>
>   - $x$ - Max: $2x - \frac{\pi}{6} = \frac{\pi}{2}$; $x = \frac{\pi}{3}$
>
>   Therefore, the domain is $\left(-\frac{\pi}{6}, \frac{\pi}{3}\right)$.
>
> - $ x$-intercept: Here, we don’t need a step because the key points are just three: the left asymptote, right asymptote, and the $ x$-intercept. The asymptotes are just the limit points of the domain. The intercept lies at the midpoint of the domain. Thus, $$x\text{ - Intercept} = (x\text{ - Min}) + \frac{\text{Period}}{2} = -\frac{\pi}{6} + \frac{\pi}{4} = \frac{\pi}{12}$$
>
> - Vertical Shift: $-2$. This means the graph's horizontal resting point is no longer the $x$-axis ($y = 0$); the new resting point is $y = -2$. Therefore, at the $x$-intercept, the graph crosses $y = -2$, not $y = 0$.
>
> Consider the figure:
>
> ![Graph of y = tanleft(2x - frac{pi}{6}right) - 2](../../resources/images/fig-054.svg)
>
> *Graph of $y = \tan\left(2x - \frac{\pi}{6}\right) - 2$*

## Summary

This chapter has covered several concepts that are useful not only for trigonometry, but also for other upcoming challenges like Calculus. We have looked at measuring angles in degrees and radians, the six trigonometric functions, identities, and graphs. It is crucial to know that no formula or theorem derived in this book should be memorised, but understood, because that helps when the question changes form but stays in the same context; you can spot the relationships and apply the concepts better. And for proving identities, note that there is no fixed solution to the questions. The identities you choose to use in the process of proving determine the nature of the solution.

## Chapter Review Exercise

In Exercises 1 to 8, convert the angle from degree measure into radian measure, giving the exact value in terms of $\pi$.

1.  $0^{\circ}$

2.  $240^{\circ}$

3.  $135^{\circ}$

4.  $-270^{\circ}$

5.  $-315^{\circ}$

6.  $150^{\circ}$

7.  $45^{\circ}$

8.  $-225^{\circ}$

In Exercises 9 to 16, convert the angle from radians to degrees.

9.  $\pi$

10. $-\frac{2\pi}{3}$

11. $\frac{7\pi}{6}$

12. $\frac{11\pi}{6}$

13. $\frac{\pi}{3}$

14. $\frac{5\pi}{3}$

15. $-\frac{\pi}{6}$

16. $\frac{\pi}{2}$

In Exercises 17 to 22, calculate the arc lengths and sector areas with the following measurements.

17. $\theta = \frac{\pi}{6}$ $r = 12$ cm

18. $\theta = \frac{5\pi}{4}$ $r = 100$ cm

19. $\theta = 330^{\circ}$ $r = 9.3$ cm

20. $\theta = \pi$ $r = 1$ cm

21. $\theta = 240^{\circ}$ $r = 5$ cm

22. $\theta = 1^{\circ}$ $r = 117$ cm

[//]: # (separator)

23. A sector has a perimeter of 2 cm, radius of length $r$ and angle $\theta$ radians.

    1)  Show that $\theta = 2\left(\frac{1-r}{r}\right)$

    2)  Also show that area $A$ cm$^2$ of the sector is given by $A = r(1 - r)$

24. Study the figure of a sector $AOB$ inside a circle with centre $O$. If $AO$ and $OB$ are radii of length 5 cm and arc $AB$ is 7 cm long, Find

    1)  The angle $\theta$

    2)  The area of sector $AOB$

    3)  The difference in length between arc $AB$ and chord $AB$

    4)  The area of the shaded part

    (Hint: Area of triangle OAB = $\frac{1}{2}AB\sin\theta$)

    ![A circle of centre O, radius r and a chord AB that subtends an angle theta at the centre.](../../resources/images/fig-055.svg)

    *A circle of centre $O$, radius $r$ and a chord $AB$ that subtends an angle $\theta$ at the centre.*

    1)  Area of the shaded part in terms of $r$ and $\theta$

    2)  Given that the area of the shaded part is one-third of the area of triangle $AOB$, show that $3\theta - 4\sin\theta = 0$

25. In the figure the sector $OAB$ has centre $O$ and radius 6 cm, and $\angle AOB = \frac{\pi}{3}$ radians. $OC$ is the bisector of $\angle AOB$, and $P$ is the midpoint of $OC$. An arc $DE$ of a circle is drawn with centre $P$ to meet $OA$ and $OB$ at $D$ and $E$, respectively.

    1)  Find the size of $\angle OPD$.

    2)  Calculate the area of the shaded region.

    ![Sector OAB has centre O](../../resources/images/fig-056.svg)

    *Sector $OAB$ has centre $O$*

In Exercises 27 to 73, prove the identities.

27. $\cos(\theta)\sec(\theta) = 1$

28. $\tan(\theta)\cos(\theta) = \sin(\theta)$

29. $\sin(\theta)\csc(\theta) = 1$

30. $\tan(\theta)\cot(\theta) = 1$

31. $\csc(\theta)\cos(\theta) = \cot(\theta)$

32. $\frac{\sin(\theta)}{\cos^2(\theta)} = \sec(\theta)\tan(\theta)$

33. $\frac{\cos(\theta)}{\sin^2(\theta)} = \csc(\theta)\cot(\theta)$

34. $\frac{1+\sin(\theta)}{\cos(\theta)} = \sec(\theta) + \tan(\theta)$

35. $\frac{1-\cos(\theta)}{\sin(\theta)} = \csc(\theta) - \cot(\theta)$

36. $\frac{\cos(\theta)}{1-\sin^2(\theta)} = \sec(\theta)$

37. $\frac{\sin(\theta)}{1-\cos^2(\theta)} = \csc(\theta)$

38. $\frac{\sec(\theta)}{1+\tan^2(\theta)} = \cos(\theta)$

39. $\frac{\csc(\theta)}{1+\cot^2(\theta)} = \sin(\theta)$

40. $\frac{\tan(\theta)}{\sec^2(\theta)-1} = \cot(\theta)$

41. $\frac{\cot(\theta)}{\csc^2(\theta)-1} = \tan(\theta)$

42. $4\cos^2(\theta) + 4\sin^2(\theta) = 4$

43. $9 - \cos^2(\theta) - \sin^2(\theta) = 8$

44. $\tan^3(\theta) = \tan(\theta)\sec^2(\theta) - \tan(\theta)$

45. $\sin^5(\theta) = (1 - \cos^2(\theta))^2\sin(\theta)$

46. $\sec^{10}(\theta) = (1 + \tan^2(\theta))^4\sec^2(\theta)$

47. $\cos^2(\theta)\tan^3(\theta) = \tan^2(\theta) + \tan^4(\theta)$

48. $\sec^4(\theta) - \sec^2(\theta) = \tan^2(\theta) + \tan^4(\theta)$

49. $\frac{\cos(\theta)+1}{\cos(\theta)-1} = \frac{1+\sec(\theta)}{1-\sec(\theta)}$

50. $\frac{\sin(\theta)+1}{\sin(\theta)-1} = \frac{1+\csc(\theta)}{1-\csc(\theta)}$

51. $\frac{1-\cot(\theta)}{1+\cot(\theta)} = \frac{\tan(\theta)-1}{\tan(\theta)+1}$

52. $\frac{1-\tan(\theta)}{1+\tan(\theta)} = \frac{\cos(\theta)-\sin(\theta)}{\cos(\theta)+\sin(\theta)}$

53. $\tan(\theta) + \cot(\theta) = \sec(\theta)\csc(\theta)$

54. $\csc(\theta) - \sin(\theta) = \cot(\theta)\cos(\theta)$

55. $\cos(\theta) - \sec(\theta) = -\tan(\theta)\sin(\theta)$

56. $\cos(\theta)(\tan(\theta) + \cot(\theta)) = \csc(\theta)$

57. $\sin(\theta)(\tan(\theta) + \cot(\theta)) = \sec(\theta)$

58. $\frac{1}{1-\cos(\theta)} + \frac{1}{1+\cos(\theta)} = 2\csc^2(\theta)$

59. $\frac{1}{\sec(\theta)+1} + \frac{1}{\sec(\theta)-1} = 2\csc(\theta)\cot(\theta)$

60. $\frac{1}{\csc(\theta)+1} + \frac{1}{\csc(\theta)-1} = 2\sec(\theta)\tan(\theta)$

61. $\frac{1}{\csc(\theta)-\cot(\theta)} - \frac{1}{\csc(\theta)+\cot(\theta)} = 2\cot(\theta)$

62. $\frac{\cos(\theta)}{1-\tan(\theta)} + \frac{\sin(\theta)}{1-\cot(\theta)} = \sin(\theta) + \cos(\theta)$

63. $\frac{1}{\sec(\theta)+\tan(\theta)} = \sec(\theta) - \tan(\theta)$

64. $\frac{1}{\sec(\theta)-\tan(\theta)} = \sec(\theta) + \tan(\theta)$

65. $\frac{1}{\csc(\theta)-\cot(\theta)} = \csc(\theta) + \cot(\theta)$

66. $\frac{1}{\csc(\theta)+\cot(\theta)} = \csc(\theta) - \cot(\theta)$

67. $\frac{1}{1-\sin(\theta)} = \sec^2(\theta) + \sec(\theta)\tan(\theta)$

68. $\frac{1}{1+\sin(\theta)} = \sec^2(\theta) - \sec(\theta)\tan(\theta)$

69. $\frac{1}{1-\cos(\theta)} = \csc^2(\theta) + \csc(\theta)\cot(\theta)$

70. $\frac{1}{1+\cos(\theta)} = \csc^2(\theta) - \csc(\theta)\cot(\theta)$

71. $\frac{\cos(\theta)}{1+\sin(\theta)} = \frac{1-\sin(\theta)}{\cos(\theta)}$

72. $1 - \sin(\theta) = (\sec(\theta) - \tan(\theta))^2$

73. $\csc(\theta) - \cot(\theta) = \frac{\sin(\theta)}{1+\cos(\theta)}$

In Exercises 74 to 79, use the Even / Odd Identities (Negative Angles) to verify the identity. Assume all quantities are defined.

74. $\sin(3\pi - 2\theta) = -\sin(2\theta - 3\pi)$

75. $\cos\left(-\frac{\pi}{4} + 5t\right) = \cos\left(5t + \frac{\pi}{4}\right)$

76. $\tan(-t^2 + 1) = -\tan(t^2 - 1)$

77. $\csc(-\theta - 5) = -\csc(\theta + 5)$

78. $\sec(-6t) = \sec(6t)$

79. $\cot(9 - 7\theta) = -\cot(70 - 9)$

In Exercises 80 to 94, use the Sum and Difference Identities to find the exact value. You may also need the other identities.

80. $\cos(75^{\circ})$

81. $\sec(165^{\circ})$

82. $\sin(105^{\circ})$

83. $\csc(195^{\circ})$

84. $\cot(255^{\circ})$

85. $\tan(375^{\circ})$

86. $\cos\left(\frac{13\pi}{12}\right)$

87. $\sin\left(\frac{11\pi}{12}\right)$

88. $\tan\left(\frac{7\pi}{12}\right)$

89. $\cos\left(\frac{17\pi}{12}\right)$

90. $\sec\left(\frac{5\pi}{12}\right)$

91. $\sin\left(\frac{11\pi}{12}\right)$

92. $\cot\left(\frac{11\pi}{12}\right)$

93. $\csc\left(\frac{5\pi}{12}\right)$

94. $\sec\left(-\frac{\pi}{12}\right)$

[//]: # (separator)

95. If $\alpha$ is a Quadrant IV angle with $\cos(\alpha) = \frac{\sqrt{5}}{5}$, and $\sin(\beta) = \frac{\sqrt{10}}{10}$ where $\frac{\pi}{2} < \beta < \pi$, find

    1)  $\cos(\alpha + \beta)$

    2)  $\sin(\alpha + \beta)$

    3)  $\tan(\alpha + \beta)$

    4)  $\cos(\alpha - \beta)$

    5)  $\sin(\alpha - \beta)$

    6)  $\tan(\alpha - \beta)$

96. If $\csc(\alpha) = 3$, where $0 < \alpha < \frac{\pi}{2}$, and $\beta$ is a Quadrant II angle with $\tan(\beta) = -7$, find

    1)  $\cos(\alpha + \beta)$

    2)  $\sin(\alpha + \beta)$

    3)  $\tan(\alpha + \beta)$

    4)  $\cos(\alpha - \beta)$

    5)  $\sin(\alpha - \beta)$

    6)  $\tan(\alpha - \beta)$

97. If $\sin(\alpha) = \frac{3}{5}$, where $0 < \alpha < \frac{\pi}{2}$, and $\cos(\beta) = \frac{12}{13}$ where $\frac{3\pi}{2} < \beta < 2\pi$, find

    1)  $\sin(\alpha + \beta)$

    2)  $\cos(\alpha + \beta)$

    3)  $\tan(\alpha + \beta)$

    4)  $\sin(\alpha - \beta)$

    5)  $\cos(\alpha - \beta)$

98. If $\sec(\alpha) = \frac{5}{3}$, where $\frac{\pi}{2} < \alpha < \pi$, and $\tan(\beta) = \frac{24}{7}$, where $\pi < \beta < \frac{3\pi}{2}$, find

    1)  $\csc(\alpha - \beta)$

    2)  $\sec(\alpha + \beta)$

    3)  $\cot(\alpha + \beta)$

In Exercises 99 to 111, verify the identity.

99. $\cos(\theta - \pi) = -\cos(\theta)$

100. $\sin(\pi - \theta) = \sin(\theta)$

101. $\tan\left(\theta + \frac{\pi}{2}\right) = -\cot(\theta)$

102. $\sin(\alpha + \beta) + \sin(\alpha - \beta) = 2\sin(\alpha)\cos(\beta)$

103. $\sin(\alpha + \beta) - \sin(\alpha - \beta) = 2\cos(\alpha)\sin(\beta)$

104. $\cos(\alpha + \beta) + \cos(\alpha - \beta) = 2\cos(\alpha)\cos(\beta)$

105. $\cos(\alpha + \beta) - \cos(\alpha - \beta) = -2\sin(\alpha)\sin(\beta)$

106. $\tan(\alpha + \beta) = \frac{\tan(\alpha)+\tan(\beta)}{1-\tan(\alpha)\tan(\beta)}$

107. $\frac{\cos(\alpha+\beta)}{\cos(\alpha-\beta)} = \frac{1+\tan(\alpha)\tan(\beta)}{1-\tan(\alpha)\tan(\beta)}$

108. $\frac{\sin(t+h)}{h} = \frac{\sin(t)\cos(h)+\sin(h)\cos(t)}{h}$

109. $\frac{\sin(t+h)}{h} = \left(\frac{\sin(h)}{h}\right)\cos(t) + \left(\frac{\cos(h)-1}{h}\right)\sin(t)$

110. $\frac{\cos(t+h)-\cos(t)}{h} = \cos(t)\left(\frac{\cos(h)-1}{h}\right) - \sin(t)\left(\frac{\sin(h)}{h}\right)$

111. $\frac{\tan(t+h)-\tan(t)}{h} = \frac{\sec^2(t)\left(\frac{\tan(h)}{h}\right)}{1-\tan(t)\tan(h)}$

In Exercises 112 to 120, use the Half-Angle Formulas to find the exact value. You may also need the other identities.

111. $\cos(75^{\circ})$

112. $\sin(105^{\circ})$

113. $\cos(67.5^{\circ})$

114. $\sin(157.5^{\circ})$

115. $\tan(112.5^{\circ})$

116. $\cos\left(\frac{7\pi}{12}\right)$

117. $\sin\left(\frac{\pi}{12}\right)$

118. $\cos\left(\frac{5\pi}{8}\right)$

119. $\sin\left(\frac{5\pi}{8}\right)$

120. $\tan\left(\frac{7\pi}{8}\right)$

In Exercises 121 to 134, verify the identity. Assume all quantities are defined.

120. $(\cos(\theta) + \sin(\theta))^2 = 1 + \sin(2\theta)$

121. $(\cos(\theta) - \sin(\theta))^2 = 1 - \sin(2\theta)$

122. $\tan(2\theta) = \frac{1}{\tan(\theta)} = \frac{1+\tan(\theta)}{1-\tan(\theta)}$

123. $\cot(2\theta) = \frac{\cot(\theta)+\tan(\theta)}{2}$

124. $\cos(2\theta) = \cos^2(\theta) - \sin^2(\theta)$

125. $\tan(2\theta) = \frac{2\tan(\theta)}{1-\tan^2(\theta)}$

126. $\cot(2\theta) = \frac{1-\tan^2(\theta)}{2\tan(\theta)}$

127. $\sin(3\theta) = 3\sin(\theta) - 4\sin^3(\theta)$

128. $\cos(3\theta) = 4\cos^3(\theta) - 3\cos(\theta)$

129. $\sin(4\theta) = 4\sin(\theta)\cos(\theta) - 4\sin^3(\theta)\cos(\theta)$

130. $\cos(4\theta) = 8\cos^4(\theta) - 8\cos^2(\theta) + 1$

131. $\sin(5\theta) = 5\sin(\theta) - 20\sin^3(\theta) + 16\sin^5(\theta)$

132. $\cos(5\theta) = 16\cos^5(\theta) - 20\cos^3(\theta) + 5\cos(\theta)$

133. $\sin(6\theta) = 6\sin(\theta) - 32\sin^3(\theta) + 48\sin^5(\theta) - 32\sin^7(\theta)$

134. $\cos(6\theta) = 32\cos^6(\theta) - 48\cos^4(\theta) + 18\cos^2(\theta) - 1$

In Exercises 135 to 146, graph one cycle of the given function. State the period, amplitude, domain (set of key points) and vertical shift of the function.

135. $y = 3\sin(x)$

136. $y = \sin(3x)$

137. $y = -2\cos(x)$

138. $y = \cos\left(x - \frac{\pi}{2}\right)$

139. $y = \sin\left(x + \frac{\pi}{3}\right)$

140. $y = \sin(2x - \pi)$

141. $y = -\frac{1}{3}\cos\left(\frac{1}{2}x + \frac{\pi}{3}\right)$

142. $y = \cos(3x - 2\pi) + 4$

143. $y = \sin\left(-x - \frac{\pi}{4}\right) - 2$

144. $y = \frac{2}{3}\cos\left(\frac{\pi}{2} - 4x\right) + 1$

145. $y = -\frac{3}{2}\cos\left(2x + \frac{\pi}{3}\right) - \frac{1}{2}$

146. $y = 4\sin(2\pi x + \pi)$

In Exercises 147 to 149, graph one cycle of the given functions. State the period, domain, and $x$-intercept.

147. $y = \tan\left(x - \frac{\pi}{4}\right)$

148. $y = 2\tan\left(\frac{1}{4}x\right) - 3$

149. $y = \frac{1}{3}\tan(-2x - \pi) + 1$

Answers on **Page ** (Proving identities questions do not need answers)

[^1]: These angles are called **Quadrantal angles** because they divide the circle into four equal parts called **Quadrants**. We will use them in solving equations later in this section.

[^2]: Most of the time, it's best to keep it in surd form. Rounding off decimals might change the values.

[^3]: It is advisable to use the fraction form of $\theta$. Using rounded-off values can lead to several issues. For example, in this case $12 \times 2.083 = 24.996$, not exactly $25$ as in the final answer, although technically both answers might be considered true.

[^4]: Here, we are trying to highlight that the angle used **MUST** be in the same unit of measure. That is, it must be exclusively in degrees or radians, not mixed.

[^5]: Using **SOHCAHTOA**, we know that from the diagram, $\tan \theta = \frac{b}{a}$, $\sin \theta = \frac{b}{c}$ and lastly, $\cos \theta = \frac{a}{c}$. if checked properly, $\frac {\sin x}{\cos x}=\frac{b}{c} \div \frac{a}{c}=\frac{b}{c} \cdot \frac{c}{a}=\frac{b}{a}= \tan \theta$

[^6]: Although I solved this from both sides, you must solve this kind of question from only one side. *Always choose one side only and apply any suitable mathematical manipulation to make it match with the other side.*

[^7]: This is a very simple algebraic property of binomials.  
    For example, consider $(a-b)^2$, which equals $a^2-2ab+b^2$. On the other hand, $(b-a) ^2 = b^2 -2ab + a^2$. These two have the same terms.

[^8]: **Difference of Squares.**

    A difference of squares is a special case of quadratic expansions. In this case $a^2-b^2=(a+b)(a-b)$.

[^9]: **On Rationalising Denominators.**

    We used this concept in secondary school mathematics when handling irrational numbers (Surds). Given a binomial denominator, a ***Conjugate** is an expression similar to the original one but with an opposite sign. For example, the conjugate of $(a+b)$ is $(a-b)$. In surds, this is how the math looked: $$\frac{a}{\sqrt{b}+\sqrt{c}}=\frac{a\cdot(\sqrt{b}-\sqrt{c})}{(\sqrt{b}+\sqrt{c})(\sqrt{b}-\sqrt{c})}$$ And this finally leaves us with a difference of squares in the denominator.

[^10]: More about this on graphs of trigonometric functions and periodicity

[^11]: Some documents provide this concept separately under **Reference Angles**

[^12]: You can check your solution by taking the cosine of these angles; they should all be $-0.35$

[^13]: Please never think of dividing by $\sin \theta$.

[^14]: **Double Angle For Cosine.**

    Cosine has three different double-angle formulae that can be used to ease the work of solving a question, depending on the nature of the question. Each one produces the same answer if used correctly.

[^15]: **Value for $\sin 45^\circ \text{ and } \cos 45^\circ$.**

    In the section, we have seen that $\sin 45^\circ=\cos 45^\circ = \frac{1}{\sqrt{2}}$. But in some books, you will find that this value is not used. Instead, $\frac{\sqrt{2}}{2}$ is used. These values are mathematically the same, since the second value is found by rationalising the denominator of the first. You can use them interchangeably, and there is no significant problem.
