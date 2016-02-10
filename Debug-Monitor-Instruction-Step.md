## Overview

The ThinkOS kernel supports single instruction step per thread.
To enable single step support in the kernel the flag THINKOS_ENABLE_DEBUG_STEP (see config.h) must be set to one.

There are two cases when stepping a thread:

1. Ordinary instruction step
1. System call step (SVC)

It is technically possible, but not implemented, to step inside an interrupt handler. 

## Ordinary instruction step

Ordinary stepping starts by calling `dmon_thread_step()` on a privileged task (usually the debug monitor task).
This will set the step request flag (**step_req**) for the thread. The thread will resume execution and the scheduler will run by forcing the PentSV exception.

The scheduler will then pick up a thread for execution, if the thread has the **step_req** flag set a thread instruction step sequence will be initiated by invoking `__sched_exit_step()`:

1. set the base priority mask to **EXCEPT_PRIORITY** (1 << 5) disabling all interrupts except the debug monitor;
2. restore the thread context;
3. set the **MON_STEP** on the **Debug Exception and Monitor Control Register (DEMCR)** of the **Cortex-M** to force a instruction step;
4. return from the PendSV exception handler.

The core will return from the scheduler to the thread, step one instruction and raise the debug monitor exception. 

In the debug monitor exception handler the Debug Fault Status Register (DFSR) will be inspected if the **HALTED** flag is set and the **MON_STEP** in the **DEMCR** is active this is an indication that a instruction step just completed. We then process the step by:

1. clearing the base priority mask to reenable interrupts;
2. pause the thread, this will clear the **step_req** flag;
3. signal the monitor task with **DMON_THREAD_STEP**.

The monitor task will take care of reporting the state of the system to the debugger front end. 

## System call step

Same as in ordinary stepping, the system call step starts by calling `dmon_thread_step()` from a privileged task. This will set the flag **step_req** for the thread. The thread will resume execution and the scheduler will run. The scheduler will read the instruction pointed by the PC of the thread, if the opcode correspond to a service call, it will set the **step_svc** flag and resume the execution of the thread, resulting in a call to the service exception handler.

The service exception handler checks the **step_svc** flag of the calling thread and force the scheduler to run. If the system call does not block, returns immediately, the scheduler will execute just right after the service handler, prior returning to the thread.

Now the scheduler will pick a thread and checks if the **step_svc** flag is set, in which case the **step_id** attribute is set to the selected thread but the active thread will be set to **idle**.

At this point the processing will be similar to ordinary stepping with a call to `__sched_exit_step()`.