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

## Getting Started
Currently the kernel is not ported to any hardware. There are some porting code in the source for ARM Raspberry pi but not complete. I have ported the kernel to work on a 32-bit x86 simulator which runs on a x86 or x86_64 bit machine. The x86 simulator runs the Rose kernel threads as if running on a actual bare metal hardware(where the rose scheduler handles the application threads). As the priority is to stabilize the kernel the x86 simulator environment gives greater flexibility in debugging kernel using gdb.

### Prerequisites for running the rose kernel in the x86 simulator mode
Any Ubuntu, Debain, Fedora or any other Linux flavor should be able to build the kernel. I personally use Debain machine. If you are running on x86_64 please install libc 32-bit (/lib32/libc.so.6). Below are the library dependencies for the rose kernel to be built. `rosex86` is the Rose kernel binary which has the application threads as well the x86 simulator.
```
$ ldd rosex86
	linux-gate.so.1 (0xf77b3000)
	libc.so.6 => /lib32/libc.so.6 (0xf75fc000)
	/lib/ld-linux.so.2 (0xf77b6000)
```
