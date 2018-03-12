# ROSE-Real Time Operating System Experiment

## Introduction to ROSE
ROSE focus is to develop a high-performance and scalable real-time operating system to be used specifically for embedded applications.

### Features of ROSE
* **Scalable** - ROSE is fully configurable. The application can choose what kernel services is needed and thus can determine the size of the run-time image which is crucial for small micro-controllers as well can have all the kernel services for a complex embedded application.
* **Performance** - ROSE is designed to have high performance. There is no layering of kernel functions. Kernel services directly interact with the kernel core which results in faster context switching and service call performance. 
* **Portable** - The kernel is written fully in GCC C and some assembly code. The kernel is easily portable due to the careful source arrangement of architecture specific code and thus the kernel can be ported quickly to any new hardware platform. 
* **Multitasking** - ROSE is designed to handle multitasking very well as embedded application has to work on different tasks with various priorities to accomplish a specific purpose. 
* **Ease of use** - ROSE architecture is designed in a way which is easy to understand. Application developers can quickly grasp all of the kernel services and its functionalities. The source code structure follows the very well familiar Linux kernel code structure.
* **Free** - The Kernel is release under GPL hence it is completely free to be shared