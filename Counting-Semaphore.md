ROSE  supports semaphore_wait with timeout and semaphore_post operations for the counting semaphore of size 32-bit. The counting range is from 0 to 4,294,967,295. The semaphore wait operation decreases the the semaphore by one and the semaphore pend operation increases the semaphore by one.

The semaphore can be either created statically or dynamically. ROSE does not place restriction to the number of semaphore used if creates statically. It do restricts the semaphore to be 32 in case the semaphore is created dynamically using ROSE bytepool. Semaphore can be used for mutual exclusion or for event notification.

A thread waiting on a semaphore is suspended and queued in the semaphore object till it acquires the semaphore or to the given timeout which ever is earlier. If multiple threads are suspended in the queue they are resumed in the same order as in FIFO

**Semaphore structure**

`struct semaphore `
 `{`
    `int init_val;       /* Initial value of semaphore */`
    `int curr_val;     /* Current value of semaphore */`
    `TCB *task;      /* task waiting on the semaphore are queued */`
    `struct semaphore *next;`
`};`

**Static allocation:**

DEFINE_SEMAPHORE(s,v)

where ’s’ is name of the semaphore object and 
       v is the initial value of the semaphore 


**Dynamic allocation of Semaphore**

struct semaphore * create_semaphore(int val);
void delete_semaphore(struct semaphore *sem);

**Semaphore operations**

int semaphore_wait(struct semaphore *sem, int timeout);
int semaphore_post(struct semaphore *sem);
