# ROSE-Real Time Operating System Experiment

## Introduction to ROSE
ROSE focus is to develop a high-performance and scalable and fully configurable real-time operating system to be used specifically for embedded applications.

### Features of ROSE
* ROSE is fully configurable. The application can choose what kernel services is needed and thus can determine the size of the run-time image which is crucial for small micro-controllers as well can have all the kernel services for a complex embedded application.
* ROSE is designed to have high performance. There is no layering of kernel functions. Kernel services directly interact with the kernel core which results in faster context switching and service call performance. 
* The kernel is written fully in C and some assembly code and compiled using a GCC compiler. The kernel is easily portable due to the careful source arrangement of architecture specific code and thus the kernel can be ported quickly to any new hardware platform. The source code structure follows the very well familiar Linux kernel structure