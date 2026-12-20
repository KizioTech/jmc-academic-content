---
id: mathematics.trigonometry.trigonometry-functions-and-equations
title: "Trigonometry: Functions and Equations"
subject: mathematics
topic: trigonometry
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Trigonometric functions and trigonometric equations, with fully worked examples."
order: 3
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.trigonometry.trigonometry
  - mathematics.trigonometry.trigonometry-compound-angle-formulae
  - mathematics.trigonometry.trigonometry-graphs-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

