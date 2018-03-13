Mutex or Mutual exclusion object in very much useful to exercise control over shared data. For example when multiple threads are working on a data structure without any access control it can lead to data corruption and unexpected behavior. Mutex can have a value of 0 or 1 which may be treated as a binary semaphore. Only one thread can own a mutex at a time and thus access the shared data structure. All other threads are forcefully made to wait  in a FIFO mutex queue till the current mutex owner gives up the ownership

ROSE supports **mutex_lock** with timeout and **mutex_unlock** operations on mutex object.
Mutex can be created either statically or dynamically. ROSE does not place any restriction to the number of **static mutex** used but the maximum number of dynamic creation of mutex at any point of time is 32.

ROSE is planned to support recursive acquiring of Mutex lock. In this case to release the mutex the number of calls to mutex_lock should be same as the number of calls to mutex_unlock.

### Priority inheritance enabled with CONFIG_PRIO_INHERITANCE

ROSE supports priority inheritance which is implemented within it mutex services where a low priority thread holding a mutex can temporarily inherit the higher priority of a thread waiting in the mutex queue(for the mutex
) to be released by the low priority thread. This feature eliminated priority inversion scenarios where a higher priority thread is not ready because a lower priority thread holds the resource that the higher priority thread needs to become ready.

**Mutex structure**

`struct mutex{`
	        `int lock;`
		`TCB *owner; /* task which currently owns the mutex lock */`
	        `TCB *task; /* list of task waiting for the mutex lock */`
		`struct mutex *next;`
	`};`

**Static allocation of mutex**

DEFINE_MUTEX(m)

where m is the name of the mutex object

**Dynamic allocation of Mutex**

struct mutex * create_mutex(void);
void delete_mutex(struct mutex *p);

**Mutex operations**

int mutex_unlock(struct mutex *p);
int mutex_lock(struct mutex *p, int ticks); /* Ticks or Jiffies */
