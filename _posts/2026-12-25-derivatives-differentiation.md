---
layout: post
title: "3.2 Derivatives and Differentiation"
date: 2026-12-25 00:00:00 -0800
categories:
   - machinelearning
---
Many critical phenomena cannot be represented with linear functions, and require non-linear functions such as polynominals, logarithmic functions, exponential functions, and rational functions where the shape of a graph is a curve instead of a straight line. Approximating the change at any point requires drawing a tangent line, which represents the rate of change given some infinitely small change. The derivative informs the slope of a function at some point. The derivative of a function is denoted by the following condition, where if a function f(x) has a point x = a, then the derivative, f'(a) at point a is given by (f(a + h) - f(a)) / h as h approaches zero, assuming that the limit exists, meaning that the function is continuious and differentiable at that point. This method is valid, but is tedious at larger scales, and multiple methods are used including the power rule, sum rule, product rule, quotient rule, and chain rules. In the context of machine learning (ML), gradient descent is an optimization technique that relies on derivatives and iteraction to minimize or maximize parameters to achieve some end objective. Other use cases of derivatives include linear regression, logistic regression, and neural networking. One also has higher-order derivatives, like the second derivative, which is the derivative of the derivative.

The first basic derivative rule is the treatment of constants. Since a constant value (C) does not change over the course of a the function, such as a straight line along the x-axis at y = 4, the slope of that function is always equal to zero. The power rule is used where x is raised to the power of an exponential. The power rule states that if f(x) = x^n, then the derivatives f'(x) = nx^(n-1). [include a proof for the power rule and example]

One baseline is the constant multiple rule. At times, a function will have a constant value at the start, such as 1/2 or 4. Any constant value can be extracted from the function and placed to the left-hand side of the equation, and the function with respect to the deriative will be performed as if the constant is not present. Then, multiply the constant by the computed derivative to obtain the final result. The general workflow is:

 f(x) = C*x^n
 f'(x) = d/dx Cx^n
 f'(x) = C * d/dx x^n
 f'(x) = C*nx^(n-1)

The constant can be represented by any symbol that is not the one being used with respect to the function, and may include symbols such as c, k, or others.

The second basic rule is the sum rule. This is the act of taking two separate functions of different orders (such as x^2 + x) being added together and directly taking the sum of the derivatives term-by-term to obtain a new function. The rule applies for subtraction for as many terms are added to the polynomial.  

 (f + g)(x) = f(x) + g(x)
 (f + g)'(x) = f'(x) + g'(x)
 
In Python, one can compute one-dimensional polynominal derivatives with Numpy using numpy.poly1d() and derive(), where numpy.poly1d() defines the polynomial function and derive() computes the derivative. One may also use SciPy, which achieves a similar function by creating objects of the "Derivative" class or using diff() and subs() functions to calculate the derivative at a given point. [include a visual example of computation with graph]

The third basic rule is the product rule, used when two functions are being multiplied with each other. The product rule states that the derivative of a function product is the first function times the deriative of the second plus the deriative of the first function times the second. The general workflow is:

 d/dx ((f(x)*g(x))
 (d/dx f(x) * g(x)) + (f(x) + d/dx g(x))

[include a visual proof explaining why this works]

The fourth basic function is the quotient rule is used when dividing two functions by each other. It is given by the the derivative of the first function times the second minus the first function times the derivative of the second, all over the second function squared. The general workflow is:

 d/dx (f(x) / g(x))
 (d/dx f(x) * g(x)) - (f(x) * d/dx (g(x)) / (g(x))^2

[include a visual proof explaining why this works]

The fifth basic function is the chain rule, where multiple functions are coupled together via nested functions. This concept is called encapsulation, and it keeps specific functions from engaging unless a previous condition has been met for a higher-level function. The general workflow is:

 d/dx f(g(x))
 f'(g(x)) * g'(x)

Another way to represent the chain rule is that given f is f(b) and b is b(h), then to link multiple derivatives,
 df/db * db/dh = df/dh

[include a visual proof explaining why this works]

[include example sets with conventional polynomials, logarithmic functions, exponentials to power of x, and trigonometric identities with work shown]
