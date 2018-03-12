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


### Folder structure
```
apps/          - The actual application using the kernel APIs
arch/          - Arch specific code
kernel/        - Rose kernel files
kernel/include - Rose kernel include files
drivers/       - All device drivers
include/       - Common include files
lib/           - Common C library routines
scripts/       - Build scripts
testapps/      - Kernel test applications
utils/         - Utilties for test or debugging
out/           - obj files for the build
```

### Building the rose kernel in the x86 simulator mode
```
git clone https://github.com/arulbose/rose.git
cd rose
make -f scripts/Makefile.x86 
```
thats it. It builds a executable named `rosex86` which has the kernel, applications and x86 simualtor port built-in.

To run

```
./rosex86
*************************************************************** 
*********** ROSE Real Time operating system experiment v0_x ***** 
***************************************************************
< The below are the application thread prints >
```
In the x86 simulator mode fake interruts are sent to the kernel interrupt management service using Linux signals. To run the Rose kernel, 'rosex86' process should be fed with clock ticks. There are 2 clock tick binaries in rose/utils/system_clk_100ms(100 ms ticks) and rose/utils/system_clk_10ms(10ms ticks). Please copy the tick executable to rose/ folder and run in a different terminal after executing 'rosex86'

```
cd rose
cp utils/system_clk_100ms .
./system_clk_100ms
```
## Running the tests
All application files should be in rose/apps folder. There is a reference application named main.c in rose/apps folder. The apps/rose_defines.h file has the kernel configuration for the application tasks. You can write you own application files with a different kernel configuration. Make sure to add the application file names in to makefile scripts/Makefile.x86. The other test reference applications c files are present in rose/testapps.

## ROSE architecture and functional components
**Initialization** :

After system reset port specific code present in arch/ executes and calls __kernel_enter():kernel/main.c. After kernel initialization application_init():apps/ is called which never returns. The application code then create tasks and use the kernel services as required and then invokes the scheduler from then onwards the kernel starts scheduling the tasks based on priority and time-slice(if enabled).
 
**Task execution states** : 

In ROSE there are 5 different task state. The tasks will be in one of the following state at any point in time.
* Ready state
* Suspended state
* Executing state
* Completed state
* Terminated state

**Task Priorities** : 

Task priority starts from 0 to the CONFIG_MAX_TASK number of task defined in the kernel configuration file. 0 has the highest priority and the least is the set to CONFIG_MAX_TASK. Whenever task is created priority must be assigned and the priority can be changed dynamically during runtime.

**Thread Scheduling** : 

* Preemptive scheduling 
ROSE support scheduling based on priority. Means always a highest priority thread which is in ready state is guaranteed to run. The lesser priority threads are preempted whenever a higher priority threads are ready. Threads having the same priority will be run in round-robin fashion.
* Time-slice scheduling
There is an option to give a time-slice argument while creating the threads where the threads are guaranteed to run for the time period if there are no other higher priority threads are in ready state. This feature is helpful to use the processor efficiently between a group of threads having same priority. Whenever time slice expires that particular thread is preempted and the next ready thread will be executed.
* Priority inheritence
ROSE supports priority inheritance which is implemented within it mutex services where a low priority thread holding a mutex can temporarily inherit the higher priority of a thread waiting in the mutex queue(for the mutex
) to be released by the low priority thread. This feature eliminated priority inversion scenarios where a higher priority thread is not ready because a lower priority thread holds the resource that the higher priority thread needs to become ready.