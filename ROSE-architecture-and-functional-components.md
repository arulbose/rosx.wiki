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