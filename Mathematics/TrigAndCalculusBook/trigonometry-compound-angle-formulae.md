---
id: mathematics.trigonometry.trigonometry-compound-angle-formulae
title: "Trigonometry: Compound Angle Formulae"
subject: mathematics
topic: trigonometry
resource_type: worked_examples
academic_level: undergraduate
author:
  name: Josophat Makawa & Wonderful Nyasa
  type: editorial
status: published
language: en
description: "Compound angle identities and their applications, with fully worked examples."
order: 4
related:
  - mathematics.trigonometry.trigonometry-and-elementary-calculus
  - mathematics.trigonometry.trigonometry
  - mathematics.trigonometry.trigonometry-functions-and-equations
  - mathematics.trigonometry.trigonometry-graphs-and-review
---

*This chapter is part of [Trigonometry and Elementary Calculus with Worked Examples](trigonometry-and-elementary-calculus.md).*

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

