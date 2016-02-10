## Overview

The ThinkOS kernel supports single instruction step per thread.
To enable single step support in the kernel the flag THINKOS_ENABLE_DEBUG_STEP (see config.h) must be set to one.

There are two cases when stepping a thread:

1. Ordinary instruction step
1. System call step (SVC)

It is technically possible, but not implemented, to step inside an interrupt handler. 

## Ordinary instruction step

Ordinary stepping starts by calling `dmon_thread_step()` on a privileged task (usually the debug monitor task).
This will set the flag **step_req** for the thread. The thread will resume execution and the scheduler will run.

The scheduler will then pick up a thread for execution, if the thread has the **step_req** flag set, the flag will be cleared and the scheduler will return invoking `__sched_exit_step()`, this in turn will set the 
**MON_STEP** on the **DEMCR** of the **Cortex-M**.

The core will return from the scheduler to the thread, step one instruction and raise the debug monitor exception. 

int dmon_thread_step(unsigned int thread_id, bool sync)

With the thread_id is the thread to be stepped. 

## System call step