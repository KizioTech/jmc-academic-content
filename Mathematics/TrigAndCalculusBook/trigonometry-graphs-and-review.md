---
id: mathematics.trigonometry.trigonometry-graphs-and-review
title: "Trigonometry: Graphs, Summary and Review"
subject: mathematics
topic: trigonometry
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Graphs of trigonometric functions, a summary and chapter review exercises."
order: 5
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.trigonometry.trigonometry
  - mathematics.trigonometry.trigonometry-functions-and-equations
  - mathematics.trigonometry.trigonometry-compound-angle-formulae
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

Answers on [Answers to Review Exercises](review-exercise-answers.md) (Proving identities questions do not need answers)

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
