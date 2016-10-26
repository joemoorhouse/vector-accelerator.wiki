Welcome to the vector-accelerator wiki!

# About vector-accelerator
vector-accelerator is a maths library that provides high-performance vector operations. These are high-performance in that these can be run
* In immediate-execution mode, where vector operations are accelerated using Intel MKL (vectorised operations)
* In deferred-execution mode in which calculations are optimised by minimising the number of vector operations and reusing local storage

In deferred-execution mode, it is also possible to evaluate the differential of a function with respect to specified independent variables using the efficient adjoint algorithmic differentiation technique.

[Get Started](Get started)