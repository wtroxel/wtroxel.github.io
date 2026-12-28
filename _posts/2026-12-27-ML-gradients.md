---
layout: post
title: "4.1 to 4.4 Machine Learning Gradients"
date: 2026-12-27 01:00:00 -0800
categories:
   - machinelearning
---
Machine learning (ML) models seek to find parameters that maximize some defined performance outcome. ML optimization is based on the gradient, which describes how multivariable functions change and in what ways they change. Some multivariable function, f(x,y,z), includes x, y, and z as input variables and outputs some constant value, c. A scalar field takes a vector input and ouputs a single scalar as an output, assinging a numerical scalar value to every point in space, like temperature, pressure, or humidity at different points in the atmosphere. 

The gradient is the derivative of a function that accepts a vector as an input. This is obtained by taking a function and computing the derivative with respect to individual variables. The directional gradient informs how much a function changes when moving along some arbitrary unit vector, u. The maximal directional derivative is given by the following formula. The gradient always points in the direction of the maximal directional derivative.

[Include a visual example with the formula and a simple example]

The cost function, also known as the loss function or error function, compares the algorithmic predictions from the actual output from the neural network. The actual and predicted output values often do not match the first time, and there is a computable "error", or a difference between the predicted and true output. This loss function represents the prediction error in the neural network. The quadratic cost function, or mean squared error, is given by the following formula. w represents the weight, b represents the biases, yi represents the actual values, and yi' represents the prediction output from the neural network model. The objective of the ML model is to find edge weights to minimize the loss function, meaning that the actual and predicted differences are very small, to find combination of weights and biases to give the lowest possible error. This algorithm is called gradient descent, and it is popular for ML models. It is essential to know how the model performance changes with respect to each input parameter, and to compute the partial derivatives between the loss function and weights via the chain rule, and to update those weights iteratively. 

[include a visual example of a neural network]

Neural networks are made up of collections of neurons, where each neuron is performing calculations and exchanging the result with other neurons. Some neural networks use supervised learning with labeled data points to train the model to deliver some desired outputs. Weights are initialized to some random set of values, resulting in huge errors since the model and desired outputs are almost always different. Backpropagation is an algorithm that "backpropagates" errors from the output to the input by using the chain rule to compute the cost function gradeint, computes that layer-by-layer,a nd iterates backward from the last layer to prevent redunant computations of intermediate terms.

The backpropagation algorithm consists of five key steps:
	1. Initialization to determine input and desired output values
	2. Propagation to assign random weights altering input and output values and estimate each neuron's output 
	3. Error detection and calculation to use a loss function to compare the predicted and actual output
	4. Backpropagation based on the error calculations to reduce the error rate as much as possible via automatic differentiation (AD) to compute exact derivatives via repeated applications of the chain rule
	5. Updating weights and parameters using gradient descent to adjust and update parameters (weights and biases) to reduce the error rate iteratively until the desired output is reached

One of the most useful applications of differentiation is finding the minimia and maxima of functions. Optimization is how one finds the global minimia and maxima of functions, known as extremum. If x is either a minima or maxima of a function in f(x), then the derivative f'(x) corresponds to 0, also called "critical points." One then computes the second derivative, f''(x), or the second derivative test, and the positive or negative sign of this test indicates if it is a local minimum or maximum, respectively. If it is zero, there is not enough information to deduce if a particular point is found at the minimum or maximum.

[include an example to compute for local minima and maxima using the second derivative test]
