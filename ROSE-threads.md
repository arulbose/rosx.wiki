### Initialization

After system reset port specific code present in arch/ executes and calls __kernel_enter():kernel/main.c. After kernel initialization application_init():apps/ is called which never returns. The application code then create tasks and use the kernel services as required and then invokes the scheduler from then onwards the kernel starts scheduling the tasks based on priority and time-slice(if enabled).
 
### Task execution states

In ROSE there are 5 different task state. The tasks will be in one of the following state at any point in time.
* Ready state
* Suspended state
* Executing state
* Completed state
* Terminated state

### Task Priorities 

Task priority starts from 0 to the CONFIG_MAX_TASK number of task defined in the kernel configuration file. 0 has the highest priority and the least is the set to CONFIG_MAX_TASK. Whenever task is created priority must be assigned and the priority can be changed dynamically during runtime.

### Thread Scheduling

**Preemptive scheduling**

ROSE support scheduling based on priority. Means always a higher priority thread which is in ready state is guaranteed to run. The lesser priority threads are preempted whenever a higher priority threads are ready. Threads having the same priority will be run in round-robin fashion.

**Time-slice scheduling**

There is an option to give a time-slice argument while creating the threads where the threads are guaranteed to run for the time period if there are no other higher priority threads are in ready state. This feature is helpful to use the processor efficiently between a group of threads having same priority. Whenever time slice expires that particular thread is preempted and the next ready thread will be executed.

### Priority inheritance

ROSE supports priority inheritance which is implemented within it mutex services where a low priority thread holding a mutex can temporarily inherit the higher priority of a thread waiting in the mutex queue(for the mutex
) to be released by the low priority thread. This feature eliminated priority inversion scenarios where a higher priority thread is not ready because a lower priority thread holds the resource that the higher priority thread needs to become ready.

### Creating threads
Threads can be created during initialization or from other application threads. There is no limit in the number of  creation of the threads. It is only limited to the availability of resources. The created threads can choose to either use their own static stack space or use the system available stack space. Threads can be deleted during runtime and the stack can be re-allocated to a new thread provided it uses the same size of the stack of the deleted thread. 

### TCB - Task Control Block
Each thread is associated with a task control block. The structure is defined in kernel/include/rose_task.h. It contains all the details of the task during runtime. TCB can be either statically allocated or dynamically allocated using the bytepool apis

### Thread currently executing
In multitasking system at any point of time only one thread executes. The application thread can know the current executing thread by accessing a global TCB pointer named __curr_running_task(will be moved to a task api for safe access). This is helpful to know during execution of shared code or while debugging the kernel.