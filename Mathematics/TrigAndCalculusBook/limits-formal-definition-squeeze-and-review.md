---
id: mathematics.calculus.limits-formal-definition-squeeze-and-review
title: "Limits: Formal Definition, Squeeze Theorem and Review"
subject: mathematics
topic: calculus
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "The formal definition of a limit, the squeeze theorem, a summary and review exercises."
order: 12
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.calculus.limits-and-continuity
  - mathematics.calculus.limits-involving-infinity-and-continuity
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

## The Formal Definition of a Limit

### Core Insights

In earlier discussions of limits, we relied on intuitive descriptions such as “approaching,” “getting closer to,” or “tending toward.” While these ideas are useful for building intuition, they are not precise enough to support rigorous mathematical arguments. In particular, intuition alone cannot explain why certain limits exist, why others fail to exist, or how limits behave under algebraic operations.

The formal definition of a limit was introduced to resolve this lack of precision. Rather than describing what happens *at* a point, the definition focuses on the behaviour of a function *near* that point. This distinction is essential, since limits are concerned with proximity, not evaluation.

### From Informal Language to Mathematical Precision

Statements such as “$f(x)$ gets close to $L$ when $x$ is close to $a$” are meaningful at an intuitive level, but they leave several questions unanswered:

- How close is “close”?

- How small must the change in $x$ be?

- How do we guarantee this closeness, regardless of how strict the requirement becomes?

The formal definition replaces vague language with precise, quantifiable conditions. Instead of speaking informally about closeness, it introduces two adjustable tolerances:

- one that controls how close $f(x)$ must be to the limit value,

- and one that controls how close $x$ must be to the point of approach.

These tolerances are denoted by the symbols $\varepsilon$ and $\delta$, respectively.

### The Roles of $\varepsilon$ and $\delta$

The symbol $\varepsilon$ represents an arbitrarily small positive number that specifies a desired level of accuracy in the output of the function. It measures how close $f(x)$ must be to the proposed limit value $L$.

The symbol $\delta$ represents a positive number that restricts how close $x$ must be to the point $a$ in order to achieve the required accuracy in $f(x)$.

The central idea of the definition is that for *every* choice of accuracy $\varepsilon$, no matter how small, it is possible to find a corresponding restriction $\delta$ that guarantees the desired closeness in function values.

The formal definition of a limit is a statement about implication. It does not describe a process, nor does it claim that $x$ ever reaches the point $a$. Instead, it asserts the following logical relationship:

> If $x$ is sufficiently close to $a$, but not equal to $a$, then $f(x)$ is guaranteed to be sufficiently close to $L$.

This structure emphasizes that the definition is concerned with *control*. The choice of $\delta$ depends on the required accuracy $\varepsilon$, and the validity of the limit rests on the existence of such a choice.

We now state the formal definition of a limit.

> [!DEFINITION] Formal Definition of a Limit
> Let $f$ be a function defined on an open interval containing $a$, except possibly at $a$ itself. We say that $$\lim_{x \to a} f(x) = L$$ if for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $$0 < |x - a| < \delta,$$ it follows that $$|f(x) - L| < \varepsilon.$$

This definition makes no reference to the value of $f(a)$. The limit depends solely on the behaviour of the function in a neighbourhood of $a$, not on its value at the point.

![These graphs show possible values of delta, given successively smaller choices of varepsilon.](../../resources/images/formalimitdef.webp)

*These graphs show possible values of $\delta$, given successively smaller choices of $\varepsilon$.*

> [!NOTE]
>
> Visit the applet on the link below to practice finding $\delta$ given small values of $\varepsilon$
>
> - [The Epsilon-Delta Definition of a Limit Link](https://www.geogebra.org/m/Kz7cJrQ7)
>

### Why the Definition Is Structured This Way

Each component of the definition plays a specific role:

- The condition $0 < |x - a|$ excludes the point $a$ itself.

- The inequality $|x - a| < \delta$ describes proximity in the input.

- The inequality $|f(x) - L| < \varepsilon$ describes proximity in the output.

- The phrase “for every $\varepsilon > 0$” ensures arbitrary precision.

- The phrase “there exists a $\delta > 0$” asserts that such precision is achievable.

Together, these elements formalize the intuitive idea of approaching a value without relying on informal language.

### A Note on Interpretation

It is important to recognize that the definition does not prescribe how $\delta$ should be chosen. It merely asserts that such a value must exist. The challenge in applying the definition lies not in understanding its statement, but in constructing suitable values of $\delta$ for different types of functions.

The next section is devoted entirely to this task. Rather than treating all functions alike, we develop systematic methods for designing $\delta$ based on the structure of the function under consideration.

#### Designing $\delta$ in the Formal Definition of Limits

The formal definition of a limit is universal in form, but its application is not uniform across all functions. While the statement $$\lim_{x \to a} f(x) = L$$ always means that values of $f(x)$ can be made arbitrarily close to $L$ by taking $x$ sufficiently close to $a$, the method used to construct an appropriate value of $\delta$ depends strongly on the algebraic structure of the function involved.

A common source of confusion among students is the impression that every $\varepsilon$–$\delta$ proof should follow the same sequence of algebraic steps. In practice, different classes of functions require different control strategies. The purpose of this section is to present several systematic methods for choosing $\delta$ that simplify the proof process and reduce unnecessary complexity.

Throughout this section, we adopt the following guiding principle:

> *The goal is not to find the smallest possible value of $\delta$, but to find a value of $\delta$ that works.*

### A Universal Starting Point

Every proof using the formal definition of a limit begins with the same objective: given an arbitrary $\varepsilon > 0$, we seek a corresponding $\delta > 0$ such that $$0 < |x - a| < \delta
\quad \Longrightarrow \quad
|f(x) - L| < \varepsilon.$$

The challenge lies in rewriting the expression $|f(x) - L|$ into a form that allows it to be controlled by a restriction on $|x - a|$. Once this dependence is made explicit, the construction of $\delta$ becomes a design problem rather than a guessing game.

### The Linear Comparison Principle

The simplest case arises when $|f(x) - L|$ can be expressed as a constant multiple of $|x - a|$. In such situations, the inequality $$|f(x) - L| \le C|x - a|$$ holds for some positive constant $C$ in a neighbourhood of $a$.

Whenever this form is achieved, the problem reduces immediately to the linear case. To ensure that $$C|x - a| < \varepsilon,$$ it suffices to require $$|x - a| < \frac{\varepsilon}{C}.$$

This observation serves as a foundational benchmark. Many more complicated limits are handled by reducing them, through algebraic manipulation and estimation, to this linear comparison.

### Absorbing a Factor with $\delta$

In many situations, the expression $|f(x) - L|$ can be factored so that $|x - a|$ appears explicitly as one of its factors. When this occurs, it is natural to let $\delta$ control that factor directly.

The remaining factor is then treated separately and bounded by restricting $x$ to lie within a small neighbourhood of $a$. This approach separates the problem into two distinct tasks:

- using $\delta$ to control proximity to $a$,

- bounding auxiliary expressions that remain finite near $a$.

This method emphasizes structure over algebraic manipulation and is particularly effective for polynomial expressions.

### Local Boundedness and Numerical Restrictions

A recurring idea in $\varepsilon$–$\delta$ proofs is the use of deliberate numerical restrictions on $\delta$, such as assuming $$\delta \le 1.$$

Such restrictions are not imposed to optimize the value of $\delta$, but to simplify inequalities and ensure that certain expressions remain bounded. By restricting $x$ to a small interval around $a$, many functions become locally bounded, allowing complicated expressions to be replaced by constants.

This technique highlights an important philosophical point: it is often advantageous to make $\delta$ smaller than necessary in order to make the argument clearer and more manageable.

### Protecting Denominators in Rational Expressions

When working with rational functions, special care must be taken to prevent denominators from becoming arbitrarily small. In these cases, the construction of $\delta$ proceeds in two stages.

First, $\delta$ is chosen to ensure that the denominator remains bounded away from zero. Only after this condition is secured does one attempt to control the numerator. This ordering reflects the fact that division by small quantities poses a greater risk to the inequality than moderate growth in the numerator.

Once the denominator is protected, the remaining expression typically reduces to a form suitable for linear comparison.

### Rationalisation for Root Functions

Expressions involving roots often obscure the dependence of $|f(x) - L|$ on $|x - a|$. In such cases, rationalisation is used to rewrite the expression in a more revealing form.

This process typically introduces $|x - a|$ in the numerator while producing an auxiliary expression in the denominator that must be bounded below. The resulting inequality can then be handled using the same ideas developed for rational functions.

The key insight is that root functions are not treated by squaring inequalities, but by algebraic restructuring.

### Choosing $\delta$ as a Minimum

In most nontrivial proofs, multiple conditions are imposed on $\delta$ throughout the argument. Rather than selecting one condition over another, the final value of $\delta$ is chosen as the minimum of all requirements: $$\delta = \min\{\delta_1, \delta_2, \dotsc, \delta_n\}.$$

This guarantees that all necessary inequalities hold simultaneously. The use of the minimum construction is a formal expression of the idea that $\delta$ must satisfy every restriction introduced during the proof.

### A Unifying Perspective

Despite their apparent differences, the methods described in this section follow a common conceptual pattern:

1.  Rewrite $|f(x) - L|$ to expose its dependence on $|x - a|$.

2.  Use $\delta$ to control that dependence.

3.  Restrict $x$ to a small neighbourhood of $a$ to bound remaining expressions.

4.  Combine all restrictions into a single choice of $\delta$.

Understanding this pattern transforms $\varepsilon$–$\delta$ proofs from mechanical procedures into logical constructions guided by the structure of the function.

> [!NOTE] Design Philosophy
> The effectiveness of a $\varepsilon$–$\delta$ proof is measured by clarity, not by algebraic complexity. A correct proof is one that explains why the limit holds, not one that merely verifies it.

### Worked Examples

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x\to 1}(2x+1)=3.$$

> [!SOLUTION]
> From the formal definition of a limit, we must show that for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $0 < |x - 1| < \delta,$ it follows that $|(2x+1) - 3| < \varepsilon$
>
> We begin by simplifying the expression $|f(x)-L|$ as shown below. $$|(2x+1) - 3| = |2x - 2| = 2|x - 1|.$$
>
> After simplification, we find that this expression is a constant multiple of $|x-1|$. Since $|x-1| < \delta$, it follows that $$|(2x+1) - 3| = 2|x - 1| < 2\delta.$$
>
> To ensure that $|(2x+1) - 3| < \varepsilon$, it is sufficient to require $2\delta < \varepsilon$. And after solving for $\delta$, we choose $$\delta = \frac{\varepsilon}{2}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$|(2x+1) - 3| = 2|x - 1| < 2\delta = \varepsilon.$$
>
> Therefore, $$\lim_{x\to 1}(2x+1)=3.$$ Apart from the algebraic way, we can also find the values of $\delta$ using geometric methods.
>
> ![This graph shows how we find delta geometrically](../../resources/images/example1.webp)
>
> *This graph shows how we find $\delta$ geometrically*

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 2}(3x - 2) = 4.$$

> [!SOLUTION]
> To prove this limit using the formal definition, we must show that for every $\varepsilon > 0$, there exists a $\delta > 0$ such that whenever $0 < |x - 2| < \delta$, it follows that $|(3x - 2) - 4| < \varepsilon$.
>
> We begin by simplifying the expression $|f(x) - L|$. $$|(3x - 2) - 4| = |3x - 6| = 3|x - 2|.$$
>
> Now assume that $|x - 2| < \delta$. Then $$|(3x - 2) - 4| = 3|x - 2| < 3\delta.$$
>
> In order to guarantee that $|(3x - 2) - 4| < \varepsilon$, it is sufficient to require that $3\delta < \varepsilon$. Solving for $\delta$, we choose $\delta = \frac{\varepsilon}{3}$.
>
> With this choice of $\delta$, whenever $0 < |x - 2| < \delta$, we have $$|(3x - 2) - 4| = 3|x - 2| < 3\delta = \varepsilon.$$
>
> Therefore, by the $\varepsilon$–$\delta$ definition of a limit, $$\lim_{x \to 2}(3x - 2) = 4.$$

> [!QUESTION]
> Prove that $\displaystyle\lim_{x\to 4} (2x-5)=3$

> [!SOLUTION]
> Assume that $\varepsilon>0$, we would like to find $\delta>0$ such that whenever $|x-4|<\delta$, then $|(2x-5)-3|<\varepsilon$. That is, we will simplify $|f(x)-L$ to get $$(2x-5)-3=2x-8=2(x-4)$$ This means that
>
> $$\begin{aligned} |2(x-4)|&<\varepsilon \\ 2|x-4|&<\varepsilon \\ |x-4|&<\frac{\varepsilon}{2} \end{aligned}$$ So, it means that we have to choose $\frac{\varepsilon}{2}$ and with this choice, whenever $0<|x-4|<\delta$, we have $$0<|x-4|<\frac{\varepsilon}{2}$$ Which simplifies to to $|2x-8|<\varepsilon$ which is $|f(x)-L|<\varepsilon$. Therefore, $$\lim_{x\to 4} (2x-5)=3$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 2} \frac{1}{x} = \frac{1}{2}.$$

> [!SOLUTION]
> Let $\varepsilon > 0$ be given. We want to find a $\delta > 0$ such that whenever $0 < |x - 2| < \delta$, it follows that $\left| \frac{1}{x} - \frac{1}{2} \right| < \varepsilon$. We simplify the expression: $$\left| \frac{1}{x} - \frac{1}{2} \right| = \left| \frac{2 - x}{2x} \right| = \frac{|x - 2|}{2|x|}.$$
>
> To control the denominator, we restrict $x$ to be close to $2$. Here, we will choose $\delta \le 1$. Thus, $|x - 2| < 1$ and implies that $-1 < x-2 < 1$, if we add $2$ on all sides of the inequality, we get $1< x<3$. From here, we will find the restriction of $\frac{1}{x}$ by taking reciprocals everywhere on the inequality and reversing the the signs. That is, $\frac{1}{1}>\frac{1}{x}>\frac{1}{3}$. Therefore, $-1<\frac{1}{x}<1$ and hence $|x| > 1$. Which means that, $$\frac{|x - 2|}{2|x|} \le \frac{|x - 2|}{2}.$$
>
> Now we need $\frac{|x - 2|}{2} < \varepsilon$, which is guaranteed if $|x - 2| < 2\varepsilon$. Thus, we choose $$\delta = \min\{1,\, 2\varepsilon\}.$$ With this choice, whenever $0 < |x - 2| < \delta$, we have $$\left| \frac{1}{x} - \frac{1}{2} \right| < \varepsilon.$$
>
> Hence, $$\lim_{x \to 2} \frac{1}{x} = \frac{1}{2}.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 1} \frac{x+1}{x} = 2.$$

> [!SOLUTION]
> Let $\varepsilon > 0$ be given. We must find a $\delta > 0$ such that $$0 < |x - 1| < \delta \quad \Rightarrow \quad \left| \frac{x+1}{x} - 2 \right| < \varepsilon.$$
>
> We simplify the expression $$\left| \frac{x+1}{x} - 2 \right| = \left| \frac{x+1 - 2x}{x} \right| = \left| \frac{1 - x}{x} \right| = \frac{|x - 1|}{|x|}=|x-1|\frac{1}{|x|}.$$
>
> From here, we just have to find the restriction of $\frac{1}{|x|}$. Choose $\delta \le \frac{1}{2}$ [^4]. Then $|x - 1| < \frac{1}{2}$ implies $-\frac{1}{2} < x-1 < \frac{1}{2}$. After adding 1 in the inequality and taking reciprocals, we get $$\frac{1}{2} < x < \frac{3}{2} \quad \Rightarrow \quad \frac{2}{1} >\frac{ 1}{x} > \frac{2}{3} \quad \Rightarrow \quad -2 < \frac{2}{3}<\frac{1}{x} <2$$
>
> Hence $\frac{1}{|x|} <2$.
>
> Therefore, $$|x-1|\frac{1}{|x|} \le 2|x - 1|.$$
>
> To guarantee $2|x - 1| < \varepsilon$, it suffices to require $|x - 1| < \frac{\varepsilon}{2}$.
>
> Thus, we choose $$\delta = \min\left\{\frac{1}{2},\, \frac{\varepsilon}{2}\right\}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$\left| \frac{x+1}{x} - 2 \right| < \varepsilon.$$
>
> Hence, $$\lim_{x \to 1} \frac{x+1}{x} = 2.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove that $$\lim_{x \to 1} \frac{x}{x+1} = \frac{1}{2}.$$

> [!SOLUTION]
> Let $\varepsilon > 0$. We want $$0 < |x - 1| < \delta \quad \Rightarrow \quad \left| \frac{x}{x+1} - \frac{1}{2} \right| < \varepsilon.$$
>
> We simplify: $$\left| \frac{x}{x+1} - \frac{1}{2} \right| = \left| \frac{2x - (x+1)}{2(x+1)} \right| = \frac{|x - 1|}{2|x+1|}.$$
>
> Restrict $x$ by choosing $\delta \le 1$. Then $|x - 1| < 1$, $-1<x-1<1$ and $0<x<2$ which implies that $1 < x+1 < 3$,so $|x+1| > 1$.
>
> Therefore, $$\frac{|x - 1|}{2|x+1|} \le \frac{|x - 1|}{2}.$$
>
> To ensure $\frac{|x - 1|}{2} < \varepsilon$, it is sufficient to require $|x - 1| < 2\varepsilon$.
>
> Thus, we choose $$\delta = \min\{1,\, 2\varepsilon\}.$$
>
> With this choice of $\delta$, whenever $0 < |x - 1| < \delta$, we have $$\left| \frac{x}{x+1} - \frac{1}{2} \right| < \varepsilon.$$
>
> Therefore, $$\lim_{x \to 1} \frac{x}{x+1} = \frac{1}{2}.$$

> [!QUESTION]
> Prove the following limits
>
> 1)  $\displaystyle \lim_{x\to2} x^2 = 4$
>
> 2)  $\displaystyle \lim_{x\to -3} x^2 +4x +1=-2$
>
> 3)  $\displaystyle \lim_{x\to1} (x^2+2x)=3$
>
> 4)  $\displaystyle \lim_{x\to0} (x^2-3x)=0$
>
> 5)  $\displaystyle \lim_{x\to-1} (x^2+5x+6)=2$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want to find $\delta>0$ such that $$0<|x-2|<\delta \quad \Rightarrow \quad |x^2-4|<\varepsilon.$$ We simplify: $$|x^2-4|=|x-2||x+2|.$$ Choose $\delta\le1$. Then $|x-2|<1$ implies $1<x<3$, so $|x+2|<5$. Thus, $$|x^2-4|<5|x-2|.$$ To ensure $|x^2-4|<\varepsilon$, it suffices to require $$|x-2|<\frac{\varepsilon}{5}.$$ Therefore, choose $$\delta=\min\left\{1,\frac{\varepsilon}{5}\right\}.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x+3|<\delta \quad \Rightarrow \quad |x^2+4x+1+2|<\varepsilon.$$ Simplifying, $$|x^2+4x+3|=|(x+1)(x+3)|.$$ Choose $\delta\le1$. Then $|x+3|<1$ implies $-4<x<-2$, so $|x+1|<3$. Hence, $$|x^2+4x+3|<3|x+3|.$$ To guarantee this is less than $\varepsilon$, require $$|x+3|<\frac{\varepsilon}{3}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{3}\right\}.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad |(x^2+2x)-3|<\varepsilon.$$ Simplifying, $$|x^2+2x-3|=|(x-1)(x+3)|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $|x+3|<5$. Thus, $$|(x^2+2x)-3|<5|x-1|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{5}\right\}.$$
>
> 4)  Let $\varepsilon>0$. We want $$0<|x|<\delta \quad \Rightarrow \quad |x^2-3x|<\varepsilon.$$ Factor: $$|x^2-3x|=|x||x-3|.$$ Choose $\delta\le1$. Then $|x|<1$ implies $-1<x<1$, so $|x-3|<4$. Hence, $$|x^2-3x|<4|x|.$$ To guarantee $|x^2-3x|<\varepsilon$, it suffices to require $$|x|<\frac{\varepsilon}{4}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$
>
> 5)  Let $\varepsilon>0$. We want $$0<|x+1|<\delta \quad \Rightarrow \quad |(x^2+5x+6)-2|<\varepsilon.$$ Simplifying, $$|x^2+5x+4|=|(x+1)(x+4)|.$$ Choose $\delta\le1$. Then $|x+1|<1$ implies $-2<x<0$, so $|x+4|<4$. Thus, $$|(x^2+5x+6)-2|<4|x+1|.$$ To ensure this is less than $\varepsilon$, require $$|x+1|<\frac{\varepsilon}{4}.$$ Therefore, $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove the following limits
>
> 1)  $\displaystyle \lim_{x\to1} \frac{x^2-1}{x-1}=2$
>
> 2)  $\displaystyle \lim_{x\to2} \frac{x^2+2x-8}{x-2}=6$
>
> 3)  $\displaystyle \lim_{x\to-1} \frac{x^2+3x+2}{x+1}=1$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want to find $\delta>0$ such that $$0<|x-1|<\delta \quad \Rightarrow \quad \left|\frac{x^2-1}{x-1}-2\right|<\varepsilon.$$
>
>     For $x\neq1$, factor the numerator: $$\frac{x^2-1}{x-1}=\frac{(x-1)(x+1)}{x-1}=x+1.$$
>
>     Thus, $$\left|\frac{x^2-1}{x-1}-2\right|=|x+1-2|=|x-1|.$$
>
>     To ensure $|x-1|<\varepsilon$, simply choose $$\delta=\varepsilon.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x-2|<\delta \quad \Rightarrow \quad \left|\frac{x^2+2x-8}{x-2}-6\right|<\varepsilon.$$
>
>     Factor the numerator: $$\frac{x^2+2x-8}{x-2}=\frac{(x-2)(x+4)}{x-2}=x+4.$$
>
>     Thus, $$\left|\frac{x^2+2x-8}{x-2}-6\right|=|x+4-6|=|x-2|.$$
>
>     To guarantee this is less than $\varepsilon$, choose $$\delta=\varepsilon.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x+1|<\delta \quad \Rightarrow \quad \left|\frac{x^2+3x+2}{x+1}-1\right|<\varepsilon.$$
>
>     Factor the numerator: $$\frac{x^2+3x+2}{x+1}=\frac{(x+1)(x+2)}{x+1}=x+2.$$
>
>     Thus, $$\left|\frac{x^2+3x+2}{x+1}-1\right|=|x+2-1|=|x+1|.$$
>
>     To ensure $|x+1|<\varepsilon$, choose $$\delta=\varepsilon.$$

> [!QUESTION]
> Use the $\varepsilon$–$\delta$ definition to prove the following limits
>
> 1)  $\displaystyle \lim_{x\to1} x^3 = 1$
>
> 2)  $\displaystyle \lim_{x\to-2} (x^3+2x^2)=0$
>
> 3)  $\displaystyle \lim_{x\to1} \frac{x^3-1}{x-1}=3$
>
> 4)  $\displaystyle \lim_{x\to2} \frac{x^3-8}{x-2}=12$

> [!SOLUTION]
> 1)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad |x^3-1|<\varepsilon.$$ Factor: $$|x^3-1|=|x-1||x^2+x+1|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $$|x^2+x+1|<7.$$ Hence, $$|x^3-1|<7|x-1|.$$ To ensure this is less than $\varepsilon$, require $$|x-1|<\frac{\varepsilon}{7}.$$ Thus, $$\delta=\min\left\{1,\frac{\varepsilon}{7}\right\}.$$
>
> 2)  Let $\varepsilon>0$. We want $$0<|x+2|<\delta \quad \Rightarrow \quad |x^3+2x^2|<\varepsilon.$$ Factor: $$|x^3+2x^2|=|x^2||x+2|.$$ Choose $\delta\le1$. Then $|x+2|<1$ implies $-3<x<-1$, so $|x|<3$ and hence $|x^2|<9$. Thus, $$|x^3+2x^2|<9|x+2|.$$ To guarantee this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{9}\right\}.$$
>
> 3)  Let $\varepsilon>0$. We want $$0<|x-1|<\delta \quad \Rightarrow \quad \left|\frac{x^3-1}{x-1}-3\right|<\varepsilon.$$ For $x\neq1$, factor the numerator: $$\frac{x^3-1}{x-1}=\frac{(x-1)(x^2+x+1)}{x-1}=x^2+x+1.$$ Thus, $$\left|\frac{x^3-1}{x-1}-3\right|=|x^2+x-2|=|(x-1)(x+2)|.$$ Choose $\delta\le1$. Then $|x-1|<1$ implies $0<x<2$, so $|x+2|<4$. Therefore, $$|(x-1)(x+2)|<4|x-1|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{4}\right\}.$$
>
> 4)  Let $\varepsilon>0$. We want $$0<|x-2|<\delta \quad \Rightarrow \quad \left|\frac{x^3-8}{x-2}-12\right|<\varepsilon.$$ Factor the numerator: $$\frac{x^3-8}{x-2}=\frac{(x-2)(x^2+2x+4)}{x-2}=x^2+2x+4.$$ Thus, $$\left|\frac{x^3-8}{x-2}-12\right|=|x^2+2x-8|=|(x-2)(x+4)|.$$ Choose $\delta\le1$. Then $|x-2|<1$ implies $1<x<3$, so $|x+4|<7$. Hence, $$|(x-2)(x+4)|<7|x-2|.$$ To ensure this is less than $\varepsilon$, choose $$\delta=\min\left\{1,\frac{\varepsilon}{7}\right\}.$$

> [!QUESTION]
> Use the formal definition of an infinite limit to prove the following:
>
> 1)  $\displaystyle \lim_{x\to2} \frac{1}{(x-2)^2}=+\infty$
>
> 2)  $\displaystyle \lim_{x\to-1} \frac{1}{x+1}=-\infty$
>
> 3)  $\displaystyle \lim_{x\to0} \frac{x^2+1}{x^2}=+\infty$

> [!SOLUTION]
> 1)  We recall that $$\lim_{x\to2} f(x)=+\infty$$ means that for every $M>0$, there exists $\delta>0$ such that $$0<|x-2|<\delta \quad \Rightarrow \quad f(x)>M.$$
>
>     Let $M>0$ be given. We want $$\frac{1}{(x-2)^2}>M.$$ This inequality is equivalent to $$(x-2)^2<\frac{1}{M}.$$ Taking square roots, $$|x-2|<\frac{1}{\sqrt{M}}.$$ Thus, we choose $$\delta=\frac{1}{\sqrt{M}}.$$ With this choice, whenever $0<|x-2|<\delta$, we have $$\frac{1}{(x-2)^2}>M.$$ Therefore, $$\lim_{x\to2} \frac{1}{(x-2)^2}=+\infty.$$
>
> 2)  We recall that $$\lim_{x\to-1} f(x)=-\infty$$ means that for every $M>0$, there exists $\delta>0$ such that $$0<|x+1|<\delta \quad \Rightarrow \quad f(x)<-M.$$
>
>     Let $M>0$ be given. We want $$\frac{1}{x+1}<-M.$$ This inequality is satisfied when $$0<x+1<\frac{1}{M}.$$ Thus, we restrict $x$ to values greater than $-1$, and choose $$\delta=\frac{1}{M}.$$ With this choice, whenever $0<x+1<\delta$, we have $$\frac{1}{x+1}<-M.$$ Therefore, $$\lim_{x\to-1} \frac{1}{x+1}=-\infty.$$
>
> 3)  We want to prove $$\lim_{x\to0} \frac{x^2+1}{x^2}=+\infty.$$ Let $M>0$ be given. Observe that $$\frac{x^2+1}{x^2}=\frac{1}{x^2}+1.$$ Since $\frac{1}{x^2}>0$, it suffices to require $$\frac{1}{x^2}>M.$$ This inequality holds whenever $$x^2<\frac{1}{M},$$ or equivalently, $$|x|<\frac{1}{\sqrt{M}}.$$ Thus, choose $$\delta=\frac{1}{\sqrt{M}}.$$ With this choice, whenever $0<|x|<\delta$, we obtain $$\frac{x^2+1}{x^2}>M.$$ Hence, $$\lim_{x\to0} \frac{x^2+1}{x^2}=+\infty.$$

> [!QUESTION]
> Use the formal definition of limits at infinity to prove the following:
>
> 1)  $\displaystyle \lim_{x\to\infty} \frac{1}{x}=0$
>
> 2)  $\displaystyle \lim_{x\to\infty} \frac{3}{x^2}=0$
>
> 3)  $\displaystyle \lim_{x\to\infty} \frac{x^2+1}{x^2}=1$
>
> 4)  $\displaystyle \lim_{x\to\infty} \frac{2x^3+1}{x^3}=2$

> [!SOLUTION]
> 1)  Recall that $$\lim_{x\to\infty} f(x)=L$$ means that for every $\varepsilon>0$, there exists $N>0$ such that $$x>N \quad \Rightarrow \quad |f(x)-L|<\varepsilon.$$
>
>     Let $\varepsilon>0$ be given. We want $$\left|\frac{1}{x}-0\right|<\varepsilon,$$ which is equivalent to $$\frac{1}{x}<\varepsilon.$$ This inequality holds whenever $$x>\frac{1}{\varepsilon}.$$ Thus, we choose $$N=\frac{1}{\varepsilon}.$$ With this choice, whenever $x>N$, we have $$\left|\frac{1}{x}\right|<\varepsilon.$$ Hence, $$\lim_{x\to\infty} \frac{1}{x}=0.$$
>
> 2)  Let $\varepsilon>0$. We want $$\left|\frac{3}{x^2}\right|<\varepsilon.$$ This is equivalent to $$\frac{3}{x^2}<\varepsilon,$$ or $$x^2>\frac{3}{\varepsilon}.$$ Thus, it suffices to require $$x>\sqrt{\frac{3}{\varepsilon}}.$$ Choose $$N=\sqrt{\frac{3}{\varepsilon}}.$$ Then for all $x>N$, $$\left|\frac{3}{x^2}\right|<\varepsilon.$$ Therefore, $$\lim_{x\to\infty} \frac{3}{x^2}=0.$$
>
> 3)  Let $\varepsilon>0$. We want $$\left|\frac{x^2+1}{x^2}-1\right|<\varepsilon.$$ Simplifying, $$\left|\frac{x^2+1}{x^2}-1\right| =\left|\frac{1}{x^2}\right|.$$ Thus, we require $$\frac{1}{x^2}<\varepsilon,$$ which holds whenever $$x>\frac{1}{\sqrt{\varepsilon}}.$$ Choose $$N=\frac{1}{\sqrt{\varepsilon}}.$$ Then for all $x>N$, $$\left|\frac{x^2+1}{x^2}-1\right|<\varepsilon.$$ Hence, $$\lim_{x\to\infty} \frac{x^2+1}{x^2}=1.$$
>
> 4)  Let $\varepsilon>0$. We want $$\left|\frac{2x^3+1}{x^3}-2\right|<\varepsilon.$$ Simplifying, $$\left|\frac{2x^3+1}{x^3}-2\right| =\left|\frac{1}{x^3}\right|.$$ Thus, it suffices to require $$\frac{1}{x^3}<\varepsilon,$$ which holds whenever $$x>\frac{1}{\varepsilon^{1/3}}.$$ Choose $$N=\frac{1}{\varepsilon^{1/3}}.$$ Then for all $x>N$, $$\left|\frac{2x^3+1}{x^3}-2\right|<\varepsilon.$$ Therefore, $$\lim_{x\to\infty} \frac{2x^3+1}{x^3}=2.$$

## The Squeeze Theorem

### Core Insights

In our study of limits, we frequently encounter expressions whose direct evaluation is either undefined or algebraically intractable. In such cases, it can be useful to compare the function of interest with two simpler functions whose limits are already known. If both of these simpler functions approach the same value, then so must the function trapped between them. This idea is captured precisely by the *Squeeze Theorem*.

#### Motivating the Idea

Consider a function $g(x)$ whose limit at some point $x = a$ is difficult to evaluate directly. Suppose, however, that we can find two functions $f(x)$ and $h(x)$ such that

$$f(x) \leq g(x) \leq h(x)$$

for all $x$ near $a$. If both $f(x)$ and $h(x)$ approach the same limit $L$ as $x \to a$, then $g(x)$ is *squeezed* between them and must also approach $L$.

![The function g(x) is squeezed between f(x) and h(x). As x to a, both bounding functions approach L, forcing g(x) to L.](../../resources/images/fig-062.svg)

*The function $g(x)$ is squeezed between $f(x)$ and $h(x)$. As $x \to a$, both bounding functions approach $L$, forcing $g(x) \to L$.*

In the figure, the function $g(x)$ oscillates between $f(x)$ and $h(x)$, yet because neither bound can escape the value $L$ at $x = a$, neither can $g(x)$. This geometric picture motivates the formal statement of the theorem.

#### Formal Statement

> [!THEOREM] The Squeeze Theorem
> Let $f$, $g$, and $h$ be functions defined on an open interval containing $x = a$, except possibly at $x = a$ itself. Suppose that $$f(x) \leq g(x) \leq h(x)$$ for all $x$ in that interval. If $$\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L,$$ then $$\lim_{x \to a} g(x) = L.$$

The condition $f(x) \leq g(x) \leq h(x)$ need only hold *near* $x = a$, not necessarily at $x = a$ itself. What happens at the point is irrelevant to the value of a limit; only the behaviour in the surrounding neighbourhood matters.

> [!NOTE]
>
> The Squeeze Theorem is sometimes called the **Sandwich Theorem** or the **Pinching Theorem**. All three names describe the same result: the function $g(x)$ is trapped between two bounds that converge to the same limit, leaving $g(x)$ no choice but to converge as well.
>

#### Why Direct Substitution Fails Here

The most important application of the Squeeze Theorem arises when a function of the form

$$g(x) = \text{(bounded expression)} \cdot \text{(expression} \to 0\text{)}$$

is encountered. A representative example is

$$g(x) = x^2 \sin\!\left(\frac{1}{x}\right), \qquad x \neq 0.$$

Direct substitution of $x = 0$ is not possible, since $\sin\!\left(\tfrac{1}{x}\right)$ is undefined there. Moreover, $\sin\!\left(\tfrac{1}{x}\right)$ oscillates infinitely rapidly as $x \to 0$, so no algebraic manipulation will resolve the expression.

The key observation is that, regardless of its argument, the sine function satisfies $$-1 \leq \sin\!\left(\tfrac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$

Since $x^2 \geq 0$, we may multiply through by $x^2$ without reversing the inequalities: $$-x^2 \leq x^2\sin\!\left(\tfrac{1}{x}\right) \leq x^2.$$

Now the bounding functions are $f(x) = -x^2$ and $h(x) = x^2$, and both satisfy $$\lim_{x \to 0}(-x^2) = 0 \quad \text{and} \quad \lim_{x \to 0}(x^2) = 0.$$

By the Squeeze Theorem, it follows that $$\lim_{x \to 0} x^2 \sin\!\left(\frac{1}{x}\right) = 0.$$

![The function g(x) = x^2sin!left(tfrac{1}{x}right) oscillates between the bounds f(x)=-x^2 and h(x)=x^2. As xto 0, both b](../../resources/images/fig-063.svg)

*The function $g(x) = x^2\sin\!\left(\tfrac{1}{x}\right)$ oscillates between the bounds $f(x)=-x^2$ and $h(x)=x^2$. As $x\to 0$, both bounds converge to zero, squeezing $g(x) \to 0$.*

The figure illustrates this concretely. The rapid oscillation of $g(x)$ is clearly visible, yet the parabolic bounds confine it entirely. At $x = 0$, the corridor closes, and the limit is zero.

#### Identifying When to Apply the Squeeze Theorem

Not every limit requires the Squeeze Theorem. The following indicators suggest that it may be the appropriate tool:

- The function involves a **bounded factor**, such as $\sin$, $\cos$, or any expression constrained to a finite interval.

- This bounded factor is multiplied by a **factor that tends to zero**, such as $x$, $x^2$, or $|x|$.

- Direct substitution produces an **indeterminate form** or is undefined due to oscillation.

When these features are present, the strategy is to isolate the bounded factor using a known inequality such as $$-1 \leq \sin(\theta) \leq 1 \quad \text{or} \quad -1 \leq \cos(\theta) \leq 1,$$ and then construct the two bounding functions by multiplying through by the remaining factor. Care must be taken with **sign**: if the multiplying factor is non-negative, the inequality direction is preserved; if it is non-positive, the direction reverses.

> [!NOTE] Key Idea
> The Squeeze Theorem does not require us to find the exact behaviour of a complicated function. It only requires us to confine it between two simpler functions that share a common limit. The complicated function is then forced to follow.

#### An Important Trigonometric Limit

One of the most significant consequences of the Squeeze Theorem is the following result, which forms the foundation for differentiating trigonometric functions.

> [!THEOREM]
> $$\lim_{\theta \to 0} \frac{\sin\theta}{\theta} = 1.$$

> [!PROOF]
> Consider the unit circle, and let $\theta$ be a small positive angle measured in radians. Comparing the areas of the triangle $OAP$, the circular sector $OAP$, and the triangle $OAT$ (where $T$ is the point where the tangent at $A$ meets the line $OP$ extended), we obtain
>
> $$\frac{1}{2}\sin\theta \leq \frac{1}{2}\theta \leq \frac{1}{2}\tan\theta.$$
>
> Dividing through by $\tfrac{1}{2}\sin\theta > 0$ gives
>
> $$1 \leq \frac{\theta}{\sin\theta} \leq \frac{1}{\cos\theta}.$$
>
> Taking reciprocals and reversing the inequalities,
>
> $$\cos\theta \leq \frac{\sin\theta}{\theta} \leq 1.$$
>
> Since $\lim_{\theta\to 0}\cos\theta = 1$ and $\lim_{\theta\to 0}1 = 1$, the Squeeze Theorem gives
>
> $$\lim_{\theta \to 0}\frac{\sin\theta}{\theta} = 1.$$
>
> A symmetric argument covers $\theta < 0$, so the two-sided limit holds.

> [!NOTE]
>
> This limit is only valid when $\theta$ is measured in **radians**. If degrees are used, the result changes by a constant factor of $\dfrac{\pi}{180}$. Throughout this text, all trigonometric arguments are assumed to be in radians.
>

A closely related result, also derivable using the Squeeze Theorem and the limit above, is

$$\lim_{\theta \to 0} \frac{1 - \cos\theta}{\theta} = 0.$$

Both limits will appear repeatedly when we later differentiate $\sin x$ and $\cos x$ from first principles.

### Worked Examples

> [!QUESTION]
> Evaluate the following limits using the Squeeze Theorem:
>
> 1)  $\displaystyle\lim_{x \to 0} x^2 \cos\!\left(\dfrac{1}{x}\right)$
>
> 2)  $\displaystyle\lim_{x \to 0} x\sin\!\left(\dfrac{1}{x}\right)$
>
> 3)  $\displaystyle\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\dfrac{1}{x}\right)$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{\sin x}{x}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x \to 0} x^2 \cos\!\left(\frac{1}{x}\right)$  
>     Direct substitution is not possible since $\cos\!\left(\tfrac{1}{x}\right)$ is undefined at $x = 0$. However, we know that $$-1 \leq \cos\!\left(\frac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$ Since $x^2 \geq 0$, multiplying through by $x^2$ preserves the inequality: $$-x^2 \leq x^2\cos\!\left(\frac{1}{x}\right) \leq x^2.$$ The bounding functions satisfy $$\lim_{x \to 0}(-x^2) = 0 \quad \text{and} \quad \lim_{x \to 0}(x^2) = 0.$$ By the Squeeze Theorem, $$\lim_{x \to 0} x^2\cos\!\left(\frac{1}{x}\right) = 0.$$
>
> 2)  $\displaystyle\lim_{x \to 0} x\sin\!\left(\frac{1}{x}\right)$  
>     Again, direct substitution fails. Using the bound on sine, $$-1 \leq \sin\!\left(\frac{1}{x}\right) \leq 1 \quad \text{for all } x \neq 0.$$ Since we are considering all $x$ near zero, $x$ may be positive or negative. We instead use the absolute value form. Multiplying through by $|x| \geq 0$, $$-|x| \leq x\sin\!\left(\frac{1}{x}\right) \leq |x|.$$ Since $\lim_{x \to 0}(-|x|) = 0$ and $\lim_{x \to 0}|x| = 0$, the Squeeze Theorem gives $$\lim_{x \to 0} x\sin\!\left(\frac{1}{x}\right) = 0.$$
>
> 3)  $\displaystyle\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\frac{1}{x}\right)$   
>     This is a one-sided limit from the right, so $x > 0$ and $\sqrt{x}$ is well defined. Since $$-1 \leq \sin\!\left(\frac{1}{x}\right) \leq 1,$$ and $\sqrt{x} \geq 0$ for $x > 0$, multiplying through gives $$-\sqrt{x} \leq \sqrt{x}\,\sin\!\left(\frac{1}{x}\right) \leq \sqrt{x}.$$ As $x \to 0^+$, both $-\sqrt{x} \to 0$ and $\sqrt{x} \to 0$. By the Squeeze Theorem, $$\lim_{x \to 0^+} \sqrt{x}\,\sin\!\left(\frac{1}{x}\right) = 0.$$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{\sin x}{x}$  
>     As $x \to \infty$, the numerator $\sin x$ oscillates between $-1$ and $1$ and does not settle to a value, so the limit cannot be found by direct inspection of the numerator alone. However, since $$-1 \leq \sin x \leq 1 \quad \text{for all } x,$$ and $x > 0$ for large $x$, dividing through by $x$ preserves the inequality: $$-\frac{1}{x} \leq \frac{\sin x}{x} \leq \frac{1}{x}.$$ Since $\lim_{x \to \infty}\!\left(-\dfrac{1}{x}\right) = 0$ and $\lim_{x \to \infty}\dfrac{1}{x} = 0$, the Squeeze Theorem gives $$\lim_{x \to \infty} \frac{\sin x}{x} = 0.$$

> [!QUESTION]
> Evaluate the following limits:
>
> 1)  $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{x}$
>
> 2)  $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 7x}$
>
> 3)  $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x}$
>
> 4)  $\displaystyle\lim_{x \to 0} \frac{\tan x}{x}$

> [!SOLUTION]
> These limits all reduce to the standard result $\displaystyle\lim_{\theta \to 0}
> \dfrac{\sin\theta}{\theta} = 1$ through suitable substitution and algebraic manipulation.
>
> 1)  $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{x}$  
>     We rewrite the expression to introduce the standard form. Multiplying and dividing by $5$, $$\frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x}.$$ Let $u = 5x$. As $x \to 0$, we have $u \to 0$. Therefore, $$\lim_{x \to 0} \frac{\sin 5x}{x} = 5\lim_{u \to 0}\frac{\sin u}{u} = 5 \cdot 1 = 5.$$
>
> 2)  $\displaystyle\lim_{x \to 0} \frac{\sin 3x}{\sin 7x}$  
>     We rewrite the expression by introducing each standard form separately: $$\frac{\sin 3x}{\sin 7x} = \frac{\sin 3x}{3x} \cdot \frac{7x}{\sin 7x} \cdot \frac{3x}{7x} = \frac{3}{7} \cdot \frac{\sin 3x}{3x} \cdot \frac{7x}{\sin 7x}.$$ As $x \to 0$, both $\dfrac{\sin 3x}{3x} \to 1$ and $\dfrac{7x}{\sin 7x} \to 1$. Hence, $$\lim_{x \to 0}\frac{\sin 3x}{\sin 7x} = \frac{3}{7} \cdot 1 \cdot 1 = \frac{3}{7}.$$
>
> 3)  $\displaystyle\lim_{x \to 0} \frac{1-\cos x}{x}$  
>     Direct substitution gives $\tfrac{0}{0}$, an indeterminate form. We multiply numerator and denominator by the conjugate $(1 + \cos x)$: $$\frac{1 - \cos x}{x} = \frac{(1-\cos x)(1+\cos x)}{x(1+\cos x)} = \frac{1-\cos^2 x}{x(1+\cos x)} = \frac{\sin^2 x}{x(1+\cos x)}.$$ We now separate this into the standard form: $$\frac{\sin^2 x}{x(1+\cos x)} = \frac{\sin x}{x} \cdot \frac{\sin x}{1 + \cos x}.$$ Taking the limit, $$\lim_{x \to 0}\frac{1-\cos x}{x} = \lim_{x \to 0}\frac{\sin x}{x} \cdot \lim_{x \to 0}\frac{\sin x}{1+\cos x} = 1 \cdot \frac{0}{1+1} = 0.$$
>
> 4)  $\displaystyle\lim_{x \to 0} \frac{\tan x}{x}$  
>     Replacing $\tan x$ with $\dfrac{\sin x}{\cos x}$, $$\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x}.$$ Taking the limit, $$\lim_{x \to 0}\frac{\tan x}{x} = \lim_{x \to 0}\frac{\sin x}{x} \cdot \lim_{x \to 0}\frac{1}{\cos x} = 1 \cdot \frac{1}{\cos 0} = 1 \cdot 1 = 1.$$

> [!QUESTION]
> Use the Squeeze Theorem to evaluate the following limits:
>
> 1)  $\displaystyle\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}
>             \right)\right]$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{2 + \sin x}{x}$
>
> 3)  $\displaystyle\lim_{x \to 0^+} x\left\lfloor \frac{1}{x} \right\rfloor$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{x + \cos x}{x}$

> [!SOLUTION]
> 1)  $\displaystyle\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}\right)
>         \right]$  
>     Let $u = x - 3$, so the limit becomes $\displaystyle\lim_{u \to 0}
>         u^2\cos\!\left(\tfrac{1}{u}\right)$. Using the bound on cosine, $$-1 \leq \cos\!\left(\frac{1}{u}\right) \leq 1.$$ Since $u^2 \geq 0$, multiplying through gives $$-u^2 \leq u^2\cos\!\left(\frac{1}{u}\right) \leq u^2.$$ Both bounds tend to zero as $u \to 0$, so by the Squeeze Theorem, $$\lim_{x \to 3}\left[(x-3)^2\cos\!\left(\frac{1}{x-3}\right)\right] = 0.$$
>
> 2)  $\displaystyle\lim_{x \to \infty} \frac{2 + \sin x}{x}$  
>     Since $-1 \leq \sin x \leq 1$, we have $1 \leq 2 + \sin x \leq 3$. Dividing through by $x > 0$, $$\frac{1}{x} \leq \frac{2+\sin x}{x} \leq \frac{3}{x}.$$ Since $\displaystyle\lim_{x\to\infty}\frac{1}{x} = 0$ and $\displaystyle\lim_{x\to\infty}\frac{3}{x} = 0$, the Squeeze Theorem gives $$\lim_{x \to \infty}\frac{2+\sin x}{x} = 0.$$
>
> 3)  $\displaystyle\lim_{x \to 0^+} x\!\left\lfloor\frac{1}{x}\right\rfloor$   
>     Recall that for any real number $t$, the floor function satisfies $t - 1 < \lfloor t \rfloor \leq t$. Setting $t = \dfrac{1}{x}$, $$\frac{1}{x} - 1 < \left\lfloor\frac{1}{x}\right\rfloor \leq \frac{1}{x}.$$ Since $x > 0$, multiplying through by $x$ preserves the inequality: $$1 - x < x\!\left\lfloor\frac{1}{x}\right\rfloor \leq 1.$$ As $x \to 0^+$, the lower bound $1 - x \to 1$ and the upper bound is constantly $1$. By the Squeeze Theorem, $$\lim_{x \to 0^+} x\!\left\lfloor\frac{1}{x}\right\rfloor = 1.$$
>
> 4)  $\displaystyle\lim_{x \to \infty} \frac{x + \cos x}{x}$  
>     We bound $\cos x$ using $-1 \leq \cos x \leq 1$, giving $$x - 1 \leq x + \cos x \leq x + 1.$$ Dividing through by $x > 0$, $$1 - \frac{1}{x} \leq \frac{x + \cos x}{x} \leq 1 + \frac{1}{x}.$$ Since $\displaystyle\lim_{x\to\infty}\!\left(1 - \frac{1}{x}\right) = 1$ and $\displaystyle\lim_{x\to\infty}\!\left(1 + \frac{1}{x}\right) = 1$, the Squeeze Theorem gives $$\lim_{x \to \infty}\frac{x + \cos x}{x} = 1.$$
>
>
> At this stage, the key skill to develop is **recognising the structure** of a limit before choosing a method. When a function involves a bounded oscillating factor multiplied by something tending to zero, the Squeeze Theorem is almost always the correct approach. For limits of the form $\dfrac{\sin(\cdot)}{(\cdot)}$, the standard result $\lim_{\theta\to 0}\dfrac{\sin\theta}{\theta}=1$ should be the first tool reached for.
>

## Summary

Limits describe the behaviour of a function as its input approaches a particular value, forming the foundation of calculus. They allow us to analyse functions at points where direct substitution may fail, such as near discontinuities, infinity, or undefined expressions. By studying limits, we understand ideas like continuity, asymptotic behaviour, and rates of change. Techniques range from direct substitution and algebraic simplification to trigonometric identities and formal $\varepsilon$–$\delta$ arguments. Ultimately, limits provide the rigorous language needed to define derivatives and integrals and to model real-world phenomena accurately.

## Chapter Review Exercise

For exercises 1–2, consider the function $f(x) = \frac{x^2-1}{|x-1|}$.

1.  Complete the following table for the function. Round your solutions to four decimal places.

    |  $x$   | $f(x)$ |  $x$   | $f(x)$ |
    |:------:|:------:|:------:|:------:|
    |  0.9   |  a\.   |  1.1   |  e\.   |
    |  0.99  |  b\.   |  1.01  |  f\.   |
    | 0.999  |  c\.   | 1.001  |  g\.   |
    | 0.9999 |  d\.   | 1.0001 |  h\.   |

2.  What do your results in the preceding exercise indicate about the two-sided limit $\displaystyle\lim_{x \to 1} f(x)$? Explain your response.

In exercises 3–6, consider the graph of the function $y = f(x)$ shown here. Which of the statements about $y = f(x)$ are true and which are false? Explain why a statement is false.

![Graph of f(x)](../../resources/images/lim-ex1.webp)

*Graph of $f(x)$*

3.  $\displaystyle\lim_{x \to 10} f(x) = 0$

4.  $\displaystyle\lim_{x \to -2^+} f(x) = 3$

5.  $\displaystyle\lim_{x \to -8} f(x) = f(-8)$

6.  $\displaystyle\lim_{x \to 6} f(x) = 5$

In exercises 7–21, evaluate each limit if they exist

7.  $\displaystyle\lim_{x \to 0} (4x^2 - 2x + 3)$

8.  $\displaystyle\lim_{x \to 1} \frac{\sqrt{x+3} + 5}{3x^2}$

9.  $\displaystyle\lim_{x \to 1} \frac{4 - 7x}{x^2}$

10. $\displaystyle\lim_{x \to -1} (9x + 1)^2$

11. $\displaystyle\lim_{x \to 4} (8 - 3x + 12x^2)$

12. $\displaystyle\lim_{t \to 3} \frac{t^4 + 4t}{t^2 + 1}$

13. $\displaystyle\lim_{x \to 5} \frac{x^2 - 25}{x^2 + 2x - 15}$

14. $\displaystyle\lim_{x \to -2} \frac{2x^2 - 17x + 8}{x - 5}$

15. $\displaystyle\lim_{y \to 7} \frac{y^2 - 4y - 21}{3y^2 - 17y - 28}$

16. $\displaystyle\lim_{h \to 0} \frac{(a + h)^3 - 36}{h}$

17. $\displaystyle\lim_{x \to 1} \frac{\sqrt{x} - 2}{x - 1}$

18. $\displaystyle\lim_{x \to -3} \frac{\sqrt{2x + 22} - 4}{x + 3}$

19. $\displaystyle\lim_{x \to 0} \frac{x}{3 - \sqrt{x + 9}}$

20. Given the function $$f(x) = \begin{cases}
        7 - 4x & x < 1 \\
        x^2 + 2 & x \geq 1
    \end{cases}$$

    Evaluate the following limits, if they exist.

    1)  $\displaystyle\lim_{x \to 1^-} f(x)$

    2)  $\displaystyle\lim_{x \to 1^+} f(x)$

21. Given $$h(z) = \begin{cases}
        6z & z \leq -4 \\
        1 - 9z & z > -4
    \end{cases}$$

    Evaluate the following limits, if they exist.

    1)  $\displaystyle\lim_{z \to -4^-} h(z)$

    2)  $\displaystyle\lim_{z \to -4^+} h(z)$

Exercise 22–42, evaluate the limits below

22. $\displaystyle\lim_{x\to 0}\frac{\sin x}{2 + 4x}$

23. $\displaystyle\lim_{x\to \frac{\pi}{4}} \left( 3\sin x - 2\cos x \right)$

24. $\displaystyle\lim_{x\to \frac{\pi}{6}} \frac{2+\sin x}{3-\cos x}$

25. $\displaystyle\lim_{x\to \frac{\pi}{2}} \frac{\cos x + 2}{x - 1}$

26. $\displaystyle\lim_{x\to 0} \left( 5\sin x + 2\cos x \right)$

27. $\displaystyle \lim_{x \to 2} \frac{\sin(x-2)}{x^2 - 4}$

28. $\displaystyle \lim_{x \to 4} \frac{x^2 - 5x + 4}{\sin(x-4)}$

29. $\displaystyle \lim_{x \to -2} \frac{3\tan(x+2)}{x^2 + 3x + 2}$

30. $\displaystyle \lim_{x \to 1} \frac{x^2 - 2x + 1}{4\tan(x-1)}$

31. $\displaystyle \lim_{x \to 0} \frac{\sin 5x}{3x^3 + 2x}$

32. $\displaystyle \lim_{x \to 0} \frac{\cos 3x - 1}{x^2}$

33. $\displaystyle \lim_{x \to 2} \frac{1-\cos(x-2)}{(x-2)^2}$

34. $\displaystyle \lim_{x \to 0} \frac{5(1-\cos 3x)}{x^2}$

35. $\displaystyle \lim_{x \to -1} \frac{1-\cos(x+1)}{x^2 + 2x + 1}$

36. $\displaystyle \lim_{x \to 0} \frac{2(1-\cos 2x)}{3x^2}$

37. $\displaystyle \lim_{x \to 0} \frac{\sin 2x}{\sin 7x}$

38. $\displaystyle \lim_{x \to 0} \frac{\sin^2(3x)}{x^2}$

39. $\displaystyle \lim_{t \to 0} \frac{5t^2 - 2t\sin t}{t^2}$

40. $\displaystyle \lim_{x \to 0} \frac{1-\cos x}{\sin 2x}$

41. $\displaystyle \lim_{x \to 0} \frac{2x}{\tan x}$

42. $\displaystyle \lim_{x \to 0} \frac{\cos x - 1}{2x\sin x}$

Exercise 43–48 Evaluate $\displaystyle\lim_{x\to \infty}f(x)$ in the given functions

43. $f(x) = \frac{8 - 4x^2}{9x^2 + 5x}$

44. $f(x) = \frac{3x^3 - 4x^2 + 1}{5 - 10x^2}$

45. $f(x) = \frac{20x^4 - 7x^3}{2x + 9x^2 + 5x^3}$

46. $f(x) = \frac{x^3 - 2x + 11}{3 - 6x^5}$

47. $f(x) = \frac{x^6 - x^4 + x^2 - 1}{7x^6 + 4x^3 + 10}$

48. $f(x) = \frac{\sqrt{x + 9x^2}}{1 - 2x}$

49. $f(x) = \frac{x + 8}{\sqrt{2x^2 + 3}}$

50. $f(x) = \frac{8 + x - 4x^3}{\sqrt{6 + x^2 + x^4}}$

For exercises 51 - 58, determine the point(s), if any, at which each function is discontinuous. Classify any discontinuity as jump, removable, infinite, or other.

51. $\displaystyle f(x) = \frac{1}{x-\sqrt{x}}$

52. $\displaystyle f(x) = \frac{2}{x^2 + 1}$

53. $\displaystyle f(x) = \frac{x}{x - x^2}$

54. $\displaystyle g(t) = t^{-1} + 1$

55. $\displaystyle f(x) = \frac{5}{e^x - 2}$

56. $\displaystyle f(x) = \frac{|x- 2|}{x- 2}$

57. $\displaystyle H(x) = \tan 2x$

58. $\displaystyle f(t) = \frac{t + 3}{t^2 + 5t + 6}$

For exercises 59 - 64, decide if the function continuous at the given point. If it is discontinuous, what type of discontinuity is it?

59. $\displaystyle \frac{2x^2 - 5x+ 3}{x- 1}$ at $x = 1$

60. $\displaystyle h(\theta) = \frac{\sin \theta - \cos \theta}{\tan \theta}$ at $\theta = \pi$

61. $\displaystyle g(u) = \begin{cases}
            \frac{6u^2 + u - 2}{2u- 1}, & \text{if } u \neq \frac{1}{2}\\
            \frac{7}{2}, & \text{if } u = \frac{1}{2}
        \end{cases}$ at $u = \frac{1}{2}$

62. $\displaystyle f(y) = \frac{\sin(\pi y)}{\tan(\pi y)}$ at $y = 1$

63. $\displaystyle f(x) = \begin{cases}
            x^2 - e^x, & \text{if } x < 0\\
            x- 1, & \text{if } x \geq 0
        \end{cases}$ at $x = 0$

64. $\displaystyle f(x) = \begin{cases}
            x \sin(x), & \text{if } x \leq \pi\\
            x \tan(x), & \text{if } x > \pi
        \end{cases}$ at $x = \pi$

In exercises 65 - 69, find the value(s) of $k$ that makes each function continuous over the given interval.

65. $\displaystyle f(x) = \begin{cases}
            3x+ 2, & \text{if } x < k\\
            2x- 3, & \text{if } k \leq x \leq 8
        \end{cases}$

66. $\displaystyle f(\theta) = \begin{cases}
            \sin \theta, & \text{if } 0 \leq \theta < \frac{\pi}{2}\\
            \cos(\theta + k), & \text{if } \frac{\pi}{2} \leq \theta \leq \pi
        \end{cases}$

67. $\displaystyle f(x) = \begin{cases}
            \frac{x^2 + 3x+ 2}{x+ 2}, & \text{if } x \neq -2\\
            k, & \text{if } x = -2
        \end{cases}$

68. $\displaystyle f(x) = \begin{cases}
            e^{kx}, & \text{if } 0 \leq x < 4\\
            x+ 3, & \text{if } 4 \leq x \leq 8
        \end{cases}$

69. $\displaystyle f(x) = \begin{cases}
            \sqrt{kx}, & \text{if } 0 \leq x \leq 3\\
            x+ 1, & \text{if } 3 < x \leq 10
        \end{cases}$

[//]: # (separator)

70. Consider the graph (the figure) of the function $y = f(x)$ shown in the following graph.

    ![Graph of f(x)](../../resources/images/lim-ex2.webp)

    *Graph of $f(x)$*

    1)  Find all values for which the function is discontinuous.

    2)  For each value in part a., state why the formal definition of continuity does not apply.

    3)  Classify each discontinuity as either jump, removable, or infinite.

Exercise 71 – 79, use the $\varepsilon$–$\delta$ definition to prove the following limits

71. $\displaystyle\lim_{x\to 3} x = 3$

72. $\displaystyle\lim_{x\to 2}(5x+8)=18$

73. $\displaystyle\lim_{x\to -1} (x + 7) = 6$

74. $\displaystyle\lim_{x\to3}\frac{x^2-9}{x-3}=6$

75. $\displaystyle\lim_{x\to 2} x^2 = 4$

76. $\displaystyle\lim_{x\to -1} (x^2 + 4x + 1) = -2$

77. $\displaystyle \lim_{x\to2}\frac{2x^2 -3x -2}{x -2}=5$

78. $\displaystyle\lim_{x\to 1^+} \frac{1}{(x-1)^2} = \infty$

79. $\displaystyle \lim_{x →2}\,(x^2+2x)=8$

80. $\displaystyle\lim_{x\to 0^-} \frac{1}{x} = -\infty$

81. $\displaystyle\lim_{x\to \infty} \frac{1}{2x} = 0$

82. $\displaystyle \lim_{x\to0}\frac{1}{x^2}= \infty$

83. $\displaystyle \lim_{x \to -1}\frac{3}{(x+1)^2}= \infty$

84. $\displaystyle \lim_{x \to a}[f(x)g(x)]=LM$ (HINT: $|f(x)g(x) -LM|= |f(x)g(x) -f(x)M +f(x)M -LM| \leq|f(x)||g(x) -M| +|M||f(x) -L|.)$)

In exercises 85 – 92, Use the squeeze theorem to evaluate the given limits

85. $\displaystyle\lim_{x \to 0} x^4 \sin\!\left(\frac{1}{x^2}\right)$.

86. $\displaystyle\lim_{x \to \infty} \frac{3 + \cos x}{x}$.

87. $\displaystyle\lim_{x \to 0} \frac{\sin 4x}{x}$.

88. $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{\sin 2x}$.

89. $\displaystyle\lim_{x \to 0} \frac{1 - \cos 3x}{x}$.

90. $\displaystyle\lim_{x \to \infty} \frac{x^2 + \sin^2 x}{x^2}$.

91. $\displaystyle\lim_{x \to 0}
        \frac{\tan 3x}{\sin 5x}$.

[//]: # (separator)

92. Given that $3x \leq g(x) \leq x^3 + 2$ for all $x$ near $x = 1$, find $\displaystyle\lim_{x \to 1} g(x)$.

Answers on **Page ** (Questions about proofs do not need answers)

[^1]: Always recall that the limit of any function does not depend on the value of the function itself at a given point.

[^2]: We will look at this better in a topic of Indeterminate Forms of CALCULUS II

[^3]: More about continuous function on [Continuity of Functions](limits-involving-infinity-and-continuity.md#continuity-of-functions)

[^4]: Note that you can choose any value that is reasonable enough to simplify the proving process. In this case, choosing 1 can also work but certain values of $\delta$ might cause some confusions, Thus, let’s always be careful when making these choices
