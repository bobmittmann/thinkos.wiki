## Threads

### Maximum number of real time threads

`#define THINKOS_THREADS_MAX             8`

### Enable thread dynamic allocation

`#define THINKOS_ENABLE_THREAD_ALLOC     1`

### Enable thread info kernel 

`#define THINKOS_ENABLE_THREAD_INFO      1`

### Enable thread status 

`#define THINKOS_ENABLE_THREAD_STAT      1`

### Enable thread join call 

`#define THINKOS_ENABLE_JOIN             1`

### Enable thread pause call 

`#define THINKOS_ENABLE_PAUSE            1`

### Enable thread cancel call 

`#define THINKOS_ENABLE_CANCEL           1`

`#define THINKOS_ENABLE_EXIT             1`

`#define THINKOS_ENABLE_TERMINATE        1`

`#define THINKOS_ENABLE_BREAK            1`

`#define THINKOS_ENABLE_TIMESHARE        1`

`#define THINKOS_SCHED_LIMIT_MAX         32`

`#define THINKOS_SCHED_LIMIT_MIN         1`

`#define THINKOS_MUTEX_MAX               8`

`#define THINKOS_ENABLE_MUTEX_ALLOC      1`

`#define THINKOS_COND_MAX                8`

`#define THINKOS_ENABLE_COND_ALLOC       1`

`#define THINKOS_SEMAPHORE_MAX           8`

`#define THINKOS_ENABLE_SEM_ALLOC        1`

`#define THINKOS_EVENT_MAX               4`

`#define THINKOS_ENABLE_EVENT_ALLOC      1`

`#define THINKOS_FLAG_MAX                8`

`#define THINKOS_ENABLE_FLAG_ALLOC       1`

`#define THINKOS_ENABLE_FLAG_WATCH       1`

`#define THINKOS_GATE_MAX                8`

`#define THINKOS_ENABLE_GATE_ALLOC       1`

`#define THINKOS_ENABLE_TIMED_CALLS      1`

`#define THINKOS_ENABLE_CLOCK            1`

`#define THINKOS_ENABLE_ALARM            1`

`#define THINKOS_ENABLE_SLEEP            1`

`#define THINKOS_ENABLE_CTL              1`

`#define THINKOS_ENABLE_PREEMPTION       1`

`#define THINKOS_ENABLE_CRITICAL         1`

`#define THINKOS_ENABLE_ESCALATE         0`

## Interrupts

# Maximum number of interrupts handled by the kernel

`#define THINKOS_IRQ_MAX                 80`


# Enable IRQ control interface

`#define THINKOS_ENABLE_IRQ_CTL          0`


### Enable console interface

`#define THINKOS_ENABLE_CONSOLE          0`


### Enable COMM interface

`#define THINKOS_ENABLE_COMM             0`


### Enable MPU (Memory Protection Unit)

`#define THINKOS_ENABLE_MPU              0`

### Enable FPU (Floating Point Unit)

`#define THINKOS_ENABLE_FPU              0`

### Enable FP lazy context save

`#define THINKOS_ENABLE_FPU_LS           0`

`#define THINKOS_ENABLE_PROFILING        0`

`#define THINKOS_ENABLE_ARG_CHECK        1`

`#define THINKOS_ENABLE_DEADLOCK_CHECK   1`

`#define THINKOS_ENABLE_SANITY_CHECK     1`

`#define THINKOS_ENABLE_EXCEPTIONS       1`

`#define THINKOS_UNROLL_EXCEPTIONS       0`

`#define THINKOS_ENABLE_EXCEPT_CLEAR     1`

`#define THINKOS_STDERR_FAULT_DUMP       0`

`#define THINKOS_ENABLE_BUSFAULT         0`

`#define THINKOS_ENABLE_USAGEFAULT       0`

`#define THINKOS_ENABLE_MEMFAULT         0`

`#define THINKOS_ENABLE_HARDFAULT        0`

`#define THINKOS_ENABLE_ERROR_TRAP       0`

`#define THINKOS_SYSRST_ONFAULT          0`

`#define THINKOS_EXCEPT_STACK_SIZE       320`

`#define THINKOS_ENABLE_MONITOR          0`

`#define THINKOS_ENABLE_DMCLOCK          0`

`#define THINKOS_ENABLE_DEBUG_STEP       0`

`#define THINKOS_ENABLE_DEBUG_BKPT       0`

`#define THINKOS_ENABLE_DEBUG_WPT        0`

`#define THINKOS_ENABLE_DEBUG_FAULT      0`

`#define THINKOS_ENABLE_STACK_INIT       1`

`#define THINKOS_ENABLE_THREAD_VOID      1`

`#define THINKOS_ENABLE_IDLE_WFI         1`

`#define THINKOS_IDLE_STACK_BSS          0`

`#define THINKOS_IDLE_STACK_ALLOC    0`

`#define THINKOS_IDLE_STACK_ALLOC    1`

`#define THINKOS_ASM_SCHEDULER           1`

`#define THINKOS_ENABLE_OFAST            1`

`#define THINKOS_ENABLE_SCHED_DEBUG      0`

`#define THINKOS_ENABLE_RT_DEBUG         0`

`#define THINKOS_ENABLE_ALIGN            1`
