---
layout: post
title: "3.1 to 3.4 Multivariate Calculus"
date: 2026-12-25 00:00:00 -0800
categories:
   - machinelearning
---
Multivariable functions are equations with more than one variable, such as a function f(x,z) = (1/2)xz^2 being a function of two variables, x and z. Function f(w,x,y) = 2wx^3 - 6wy^2 + 4x^2yw^3 is a function of three variables, w, x, and y. To find the derivative of a multivariable function, one must separately compute the derivative of the whole equation with respect to each individual variable. A partial derivative describes the derivative of a function that has more than one input variable, such as x and y, by taking the other variable as a constant 

[include an example to compute a partial derivative for a multivariable function with respect to one variable and the other variable]

A two-variable function requires computing two derivatives. If a function f(x,y) is present, then the derivatives must be computed with respect to x and with respect to y, treating y and x as constants, respectively.

[include an example to compute the value of the derivative of a function given known points for x and y]
[include an example to compute the value of the derivative of a function given known points for x, y, and z]
[include a visual figure to compute partial derivatives using sympy]

One can compute derivatives iteratively. The same idea applies to partial derivatives of multi-variable functions, taking multiple derivatives of one variable with respect to the other variable. These are known as higher-order partial derivatives (first-order, second-order, third-order, etc.)

[include an example to compute higher-order partial derivatives with respect to one variable]

The chain rule also applies for partial derivatives, where one can compute the derivative of nested equations. In the multivariable case, it is necessary to apply the chain rule for all variables involved, and to draw a "tree diagram" to track if all steps have been done properly. One must identify the dependent, intermediate, and independent variables. The dependent variable is the highest level in the tree, being the parent function with all the intermediates. The intermedites are made up of the independent variables.

[include an example to compute the chain rule for higher level partial derivatives]
