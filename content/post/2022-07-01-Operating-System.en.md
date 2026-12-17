---
layout:     post

title: "Notes on Modern Operating Systems"
description: "Selected notes from chapters 1, 2, 3, and 6 of Modern Operating Systems."
author: "Jade Xie"
date:       2022-07-01
published: 2022-07-01
tags:
     - Operating Systems
     - Notes

categories: [ Tech ]
URL: "2022/07/01/Operating-System/"
---

# Chapter 1 Introduction

## 1.1 What Is an Operating System?

1. **An operating system (OS) manages a computer’s hardware and software resources.**
2. **Applications rely on the OS for access to hardware**, including memory and disks.
3. **The OS hides the complexity of the hardware.** It coordinates access to devices and gives programs a consistent way to use them.
4. **The kernel is the core of the OS.** It manages memory, devices, file systems, and applications. As the link between applications and hardware, it plays a central role in system performance and stability.

## 1.5 Operating System Concepts

### 1.5.1 Processes

A process is a program in execution.

Address Space

# Chapter 2 Processes and Threads

A process is the abstraction we use to describe a running program.

## 2.1 Processes

A single CPU core runs one process at a time, but it can switch among several processes in a second, creating the illusion of parallel execution.

### 2.1.1 The Process Model

A process is an instance of a running program, including the current values of the program counter, registers, and variables.

Each process runs at an unpredictable speed, so programs should avoid assumptions about timing.

A program and a process differ in much the same way as a recipe and the act of baking a cake. The recipe describes the steps. Baking the cake is the process of carrying them out.

A process is an activity with a program, inputs, outputs, and state. Several processes can share a single processor when the operating system switches between them.

### 2.1.2 Process Creation
* Four main events can trigger process creation.
  * The system starts up.
  * A running program issues a system call to create a process.
  * User requests to create a new process
  * Initialization of a batch
* Guardian process: Stay on the backstage for process.
* New process was created because an existing process implemented a system call to create process.
* In UNIX, only one system is called to create a new process:fork.

### 2.1.3 Process Termination
The termination of process is usually caused by:
1. Normal exit (voluntary)
2. Error exit (voluntary)
3. Serious errors (involuntarily)
4. Killed by other processes (involuntarily)

### 2.1.4 Process Hierarchies
* Process has only one father process (but can have zero, one, two or more children process).
* In UNIX, process together with all its sub-items process and descendants form a process group.
* In UNIX, all processes belong to a tree with init root.
* Windows does not have a process level concept, and all processes are in the same position.
  
### 2.1.5 Process States
When a process is logically unable to continue, it is blocked.

P52 Figure 2-2

### 2.1.6 Implementing Processes
* To achieve the process model, the operating system maintains a table (a structure array), or process table. Each process occupies one process table entry.
* Linked to each I/O category is a location known as the break vector (fixed area near the base of the memory). It contains the entry address of the terminal service application.

### 2.1.7 Modeling Multiprogramming
The introduction of multi-channel designs can increase the utilization of CPUs, although process is also to be considered for the I/O operation.
## 2.2 Threads
In the traditional operating system, each process has an address space and a control thread.

However, there are often quasi-parallel controls operating in the same address space thread The situation.

### 2.2.1 Thread Usage
Reason for introducing thread:
* The program design model becomes simpler by decomposing some applications into multiple sequences thread, which can be run in parallel. Parallel entities have the ability to share the same address space and all available data. For process, they have different address spaces and therefore need to introduce models and concepts like thread.
* Thread is lighter than process, so they are easier (i.e. faster) to create and to undo than process.
* Performance aspects. If there are large numbers of calculations and large volumes of I/O processing, there are multiple threads that allow these activities to overlap and thus speed up application implementation.
* In the multi-CPU system, multiple threads is useful.

Some typical examples to understand the benefits of introducing thread:
* Word-processing software
  * A thread interface with the user
  * A thread reformatted backstage.
  * The third thread can handle disk backup.
  * This example is not possible with three different processes, because three threads operate on the same file, and multiple threads can share public memory.
* Web server
  * Assignment procedure
  * Task thread
  * Highspeed Cache
  * Thread better improved the performance of the Web server, and each thread was programmed in the usual order.
  * A third possible design: a limited-state machine
  * For a comparison of the three options, see P57, figures 2-10.
* The application of huge amounts of data has to be addressed
  * An input thread
  * A process thread
  * An output thread

### 2.2.2 The Classical Thread Model
* process The model is based on two separate concepts: resource cluster treatment and implementation.
* One of the angles in understanding process is to pool the relevant resources in a certain way.
* Process has an executed thread, usually short **Thread**.
* Process is used to pool resources, while thread is the entity that has been deployed on CPU.
* Thread adds a component to the process model that allows multiple threads implementations with greater independence from each other in the same process environment.
* Runs multiple threads in the same process, multiple threads share the same address space and other resources, while multiple processes, multiple processes share physical memory, disks, printers and other resources on the same computer, so threads are also known as light process.
* When multiple threads process is running in a single CPU system, thread rotates. CPU switch quickly between thread and creates a false image of thread running in parallel.
* All threads have exactly the same address space, which means they share the same global variable. Since each thread can access every memory address in the process address space, one thread can read, write or even know about another thread stack. There is no protection between thread.
* The thread concept seeks to achieve the sharing of multiple threads implementation capabilities of a set of resources so that these threads can work together to accomplish a given task.
* Thread can be in any of several states: run, block, ready or terminated. The conversion between thread states and process states seems to be the same.
* Recognizing each and every one thread It's important to have your own stack. thread The stack contains a frame for each process that is called but not returned from it. It contains the local variable of the corresponding process and the return address used after the process has been called. thread Different processes are called upon, leading to a different history of implementation.
* process Usually from the current individual thread Here we go. Here we go. thread Capable of creating new by calling a library function (e. g. thread_create) thread Whatever. thread ♪ There's no hierarchy between you and me ♪ thread Usually back to one. thread Identifier. Identifier is new. thread Name.
* thread Exit: thread_exit
* thread_join: A thread can wait for a (specified) thread exit.
* thread_yield: Allow thread to automatically abandon the CPU and thus allow another thread to run. Such a call is important because unlike process, (thread library) cannot use the clock to interrupt the enforcement thread to release the CPU.

### 2.2.3 POSIX Threads
Thread package pthread.
* pthread_create
* pthread_exit
* pthread_join
* pthread_yield
* pthread_attr_init: Create and initialize a thread attribute structure
* pthread_attr_destroy: delete a thread attribute structure
### 2.2.4 User-Space Threads

**Advantage**
1. The user-level thread can be achieved on an operating system that does not support multiple threads.
2. One order of magnitude (perhaps more) is faster to perform thread switching than to get into the kernel.
3. The process of saving thread status and scheduler are only local processes, so it is more efficient to activate them than to conduct kernel calls. On the other hand, there is no need to get into the kernel, to switch the context or to refresh the memory's high-speed cache, which makes the thread schedule very fast.
4. It runs each process with its own custom schedule algorithm.
5. The user-level thread also has a better expanse, because the kernel thread in kernel space requires some fixed form space and stack space, and if the core thread is very large, problems arise.

* Accomplish more threads in user space, thread is running at the upper level of a running-time system, which is a collection of processes to manage thread.
* For user space management thread, each process needs a dedicated thread table to track thread in the process.

**Problems arising from user-level thread**
* The alternative is advance notice.
* If a thread starts running, the other threads in the process cannot run.

### 2.2.5 Kernel Threads
* The internal core contains a table of thread used to record all threads in the system.
* The kernel thread table saves the register, status and other information for each thread.
* All calls that can block thread are made in the form of a system call, which is a considerable cost compared to the running time system process.
* Because of the higher cost of creating and eliminating thread in the kernel, some systems are “environmentally friendly” to recover their thread.
* The kernel thread does not require any new, unobstructed system calls.

### 2.2.6 Hybrid Implementations
* One approach is to use kernel thread and then reuse kernel thread with some or all kernel thread multiple paths. In this model, each kernel thread has a user level thread assembly that can be used on a rotational basis.

### 2.2.7 Scheduler Activations
* The goal of the scheduler activation is to simulate the function of the kernel thread, but to provide the thread package with better performance and greater flexibility that is usually achieved in user space.
* Efficiency has been enhanced by avoiding unnecessary conversion between user space and kernel space.
* When using the scheduler activated mechanism, the kernel assigns a certain number of virtual processors to each process and allows the (user space) running time system to assign thread to the processor.

### 2.2.8 Pop-Up Threads
The arrival of a message led the system to create a thread to process the message, a thread called popup thread.

### 2.2.9 Making Single-Threaded Code Multithreaded
Slight

## 2.3 Interprocess Communication
process-Communication: Inter Access Corporation, IPC.

There are three main issues to be addressed by the process communications:
1. One process how to pass the information to another.
2. Ensure that two or more processes do not intersect in key activities.
3. It's about the right order.

### 2.3.1 Race Conditions
**Conditions of competition**: Two or more processes read and write some shared data, and the final result depends on the precise time series in which process runs. For example, the offline printing example is given in the book.

### 2.3.2 Critical Sections
* Avoiding competitive conditions requires **Crusades.**, i.e., some means to ensure that when a process uses a shared variable or file, the other processes cannot do the same.
* A program session to access shared memory is called **critical section Field** or **Critical section**. If we can arrange it properly, two processes cannot be in critical section at the same time, we can avoid competitive conditions.
* A good solution requires the following four conditions:
  1. Any two processes cannot be located in their critical sections at the same time.
  2. No assumptions should be made as to the speed and quantity of CPUs.
  3. The critical section-executed process shall not block other processes.
  4. process cannot wait indefinitely to enter critical section.

### 2.3.3 Mutual Exclusion with Busy Waiting
#### 1. Disabling Interrupts
* In the single processor system, the simplest way is for each process to block all interruptions immediately after entering critical section and open them before leaving.
* This is not a good approach. Blocking breaks are a very useful technology for the operating system itself, but not for users process as a suitable universal cross-repeated mechanism.

#### 2. Lock Variables
* Imagine a shared (lock) variable with an initial value of 0. 0 means that there is no process in critical section and 1 indicates that a process entered critical section already.
* Leak: One process reads the value of the lock variable 0, and before setting it to 1, the other processes is programmed to run and set the lock variable to 1. The first process runs again, setting the lock variable to 1, so that there are two processes in critical section.

#### 3. Strict Alternation
* For the preparation of the operating system, the C language is a powerful, effective, predictable and distinctive language.
* Continuous testing of a variable until a value appears, called **I'm busy waiting.**.
* As this is a waste of CPU time, it should normally be avoided. Busy waiting is used only if there is reason to believe that **Waiting time is very short.**. The lock used for busy waiting is called **Spin Lock**.
* Disadvantages: in one process It's a lot slower than the other one. critical section It's not a good idea. It's a violation of the condition 3 as described earlier. process Zero by one critical section Outside process Blocked.

#### 4. Peterson’s Solution
Slight

#### 5. The TSL Instruction
```
TSL RX,LOCK
```

This instruction, called **Test and lock** (test and set lock), reads a memory lock to the repository RX and then places a non-zero value on the memory address. The CPU implementing the TSL directive will lock down the memory bus to prevent other CPUs from accessing the memory before the end of this instruction.

* Locking the storage bus is different from blocking interruptions. In fact, blocking interruptions on processor 1 have no effect on processor 2. The only way to keep processor 2 away from memory until processor 1 is finished is to lock the bus, which requires a special hardware facility.
* To use the TSL command, a shared variable lock is used to coordinate access to shared memory.
* process Call enter_region before entering critical section, which will result in busy waiting until the lock is free, and then it gets the lock and returns. When process returns from critical section, it calls leave_region, which will set lock to zero. process must call enter_regions andleave_region at the right time to solve it.
* A replacement for the TSL directive is XCHG, which atomizes the content of two positions.

### 2.3.4 Sleep and Wakeup

* The Peterson and TSL or XCHG solutions are both correct, but they all have shortcomings. The essence of these solutions: when a process wants to enter critical section, check if access is allowed, and if not, the process will wait until it is allowed. Consider priority inversion.
* process Communications in original language: sleep and wakeup.

#### The Producer–Consumer Problem

* Two processes share a public fixed-size buffer zone. One is a producer, which puts information into the buffer zone, and the other, a consumer, which extracts information from the buffer zone.
* The problem is when the buffer zone is full and the producers want to put a new data item in it. The solution is to let the producer sleep and wake up when the consumer takes one or more data items out of the buffer zone. Likewise, when the consumer tries to extract data from the buffer zone and discovers that the buffer zone is empty, the consumer sleeps until the producer puts some data into it.
* There may be competitive conditions, as visits to country are not restricted.
* The essence of the problem is that the wakeup signal to an unsleep process has been lost. The quick fix is to change the rules and add an **Wake up the waiting slot.**. The wake-up call is actually a small warehouse for a wakeup signal. But, in principle, it does not solve the problem.

### 2.3.5 Semaphores

* Use an integer variable to accumulate the number of awakenings for later use, known as semaphore.
* Creates two operations down (P) and one (V) (generalized sleep and wakeup, respectively).
* Checking values, modifying variable values and possibly sleeping operations are completed as a single, indivisible atomic operation.
* Atomic operations are defined as a set of associated operations that are either carried out without interruption or are not carried out.
* Up-to-do value added for semaphore.
* If one or more processes sleeps on the semaphore and cannot complete a previous down operation, the system selects one of these (e.g. randomly selected) and allows the process to do its down operation.

#### Solving the Producer–Consumer Problem with Semaphores

* To ensure that semaphore works correctly, it's important to do it in an indivisible way.
* The program uses three semaphores:
  * Full: the number of buffers to be used to record the abundance of buffers;
  * empty: the number of buffers recorded as empty;
  * mutex: To ensure that producers and consumers do not visit the buffer zone at the same time. If each process conducts a down-to-down operation before entering critical section and aup-to-exit operation is implemented, it can achieve mutual rejection. The semaphore users are mutually exclusive, ensuring that only one process reading and writing buffer zone and related variables are available at any one time.
* Full and empty are used to ensure that the sequence of events occurs or does not occur.

### 2.3.6 Mutexes

* **Mutex** applies only to the management of shared resources or a small number of codes.
* Mutex is a variable that can be in one of two states: unlocking and locking.
* Often a whole volume is used, 0 is for unlocking, while all other values are for locking.
* When a thread (or process) needs access to critical section, it calls mutex_lock. If the mutex is currently unlocked (i.e. critical section is available), this call is successful and the thread call is free to access the critical section. On the other hand, if the mutex is locked, call thread is blocked until thread in critical section is completed and called mutex_unlock. If multiple threads are blocked on the mutex, choose a random thread and allow it to get locks.

### 2.3.7 Monitors

* Synchronizes the original language: a procedure. An application is a collection of processes, variables and data structures, which form a special module or software package. process can call the process in the pipeline whenever needed, but they cannot directly access the data structure in the pipeline during the process of declaring outside the application.
* There is an important feature of the pipeline, i.e., only one active process at any given time, which enables the pipeline to perform effectively each other.
* The typical method used by compilers to call the pipeline is that when a process calls the pipeline, the previous commands of that process will check if there are other active processes in the pipeline. If there is one, the call process will be hung until another process leaves the pipeline to awaken it. If there is no active process, the call process is available.
* The cross-frustration upon entering the pipeline is the responsibility of the compiler, but the usual practice is to use one mutex or binary semaphore.
* Blocks, conditions variables, and two related operations: wait and signature. When a pipe process finds it unable to continue, it executes the wait on a condition variable. The other processes, like the consumer, can wake up the sleeping partner process, which can be done through a condition variable that its partner is waiting for.
* Brinch Hansen recommends that process of Signal should be executed immediately, i.e. the Signal statement may only serve as the last statement of the pipeline.
* The reason why sleep and wakeup failed was because of being a process Another one when you want to sleep. process Try to wake it up. It doesn't happen when you use the pipe. scheduler It may be possible to switch to consumers before the wait is completed. Even, until the wait is completed and the producer is marked as inoperable, consumers will not be allowed into the pipeline at all.

Semaphore is too low, and the pipeline is not available in a few programming languages, and none of the original languages provide an exchange of information between machines. So other methods are needed, that is, transmission of information.

### 2.3.8 Message Passing

Two original words of the message, send and receive.

If no information is available, the recipient may be blocked until a message arrives, or return immediately with a wrong code.

#### 1. Design Issues in Message Passing

To prevent the information from being lost, the recipient returns a special confirmation message as soon as it is received.

For recipients, it is important to distinguish between new news and a re-transmitted old message. This problem is usually solved by embedding a serial number in each original message.

The message system also needs to address the issue of process naming, and the process specified in the send and receive calls must be non-diverse. Authentication is also a problem. There is also a performance problem.

#### 2. Producers and Consumers with Message Passing

N messages are used in this solution, similar to the N slot in the shared memory buffer. When producers pass on a data entry to consumers, they remove an empty message and send back a filled message.

One way is to assign a single address to each process and place the message at the process. The other way is to introduce the mailbox, which is used to buffer a certain amount of information.

### 2.3.9 Barriers

The barrier can be used for a group of process syncs. Execute the barrier language.

### 2.3.10 Avoiding Locks with Read-Copy-Update

The fastest lock is no lock at all.

In some cases, however, we can allow writing to update the data structure, even if there are other processes that are using it. The trick is to make sure that each reading operation either reads old versions of data or reads new versions of data, but it must not be some strange combination of old and new data.

Read-copy-updates to separate the removal and redistribution processes during the update.

## 2.4 Scheduling

### 2.4.1 Introduction to Scheduling

#### 1. Process Behavior

When a process is blocked pending completion of an external device, it is I/O activity.

Calculator-intensive and I/O-intensive. As CPU becomes faster, more processes tends to be I/O-rich.

#### 2. When to Schedule

First, after creating a new process, it is up to the running parent process or the running child process.

Second, movement decisions must be made when a process exits.

Third, when a process is blocked on I/O and semaphore or for other reasons, another process must be selected to run.

Fourth, when an I/O interruption occurs, movement decisions must be made.

Based on the treatment of clock breaks, the schedule algorithm can be divided into two categories:

* Non-grabbing
* Robbing.

#### 3. Categories of Scheduling Algorithms

Three environments:

* Batch processing. Non-grabbing algorithms.
* Interactive. The grab is necessary, and servers fall into this category.
* In real time. You don't need to take possession.

Real-time systems operate only those that are used to advance existing applications, while interactive systems are common and can operate randomly uncooperative or even maliciously.

#### 4. Scheduling Goals

All systems

* Equity - a fair CPU share for each process
* Strategy enforcement - Ensure that required strategies are implemented
* Balance - keep all parts of the system busy

Batch processing system

* Pumping - maximum number of jobs per hour
* Swing time - minimum time between submission and termination
* CPU utilization - keeping the CPU busy, the CPU utilization rate is not a good measurement parameter. What is really valuable is how many operations the system can perform per hour (input) and how long it takes to complete the operation (swing time).

Interactive system

* Response time — rapid response to request
* Balance - meeting user expectations

Real-time systems

* Meet the deadline - avoid loss of data
* Predictability — avoiding lower quality in multimedia systems

### 2.4.2 Scheduling in Batch Systems

#### 1. First-Come, First-Served

The simplest is the non-grabbing first-come first-served algorithm.

When the blocked process becomes ready, like a new job, line up to the end of the line of readiness, that is to say to all processes last.

The main advantage is that it is easy to understand and to run in the program. The disadvantage is obvious. For example, a one-second calculation-intensive process and a large number of I/O-intensive processes that rarely use CPUs but each requires 1,000 disk readings are present.

#### 2. Shortest Job First

Another non-possessable batch schedule algorithm that applies to the forecast of running time.

Shortest operational priority algorithms would be optimal only if all operations were capable of running simultaneously.

#### 3. Shortest Remaining Time Next

The minimum operating priority is the minimum remaining time priority version.

scheduler Always select the shortest remaining run time process Run. Reminds you again that the running time must be in advance.

This approach allows for good service for new short operations.

### 2.4.3 Scheduling in Interactive Systems

#### 1. Round Robin

One of the oldest, simplest, most equitable and most widely used algorithms is rotational dispatch. Each process is assigned a time period called a time-session in which the process is allowed to run.

The only interesting thing in the time-swap is the length of the time-swipe. It involves a context switch.

Too short a time frame can lead to too many processes switches, reducing the efficiency of CPUs; too long a time frame may lead to longer response times for short interactive requests. Setting the time frame to 20 ms-50 ms is usually a reasonable compromise.

#### 2. Priority Scheduling

The basic idea for priority movement is that each process is given a priority and that the highest priority can be run on the most operational process line.

To prevent high-priority process from running endlessly, scheduler may lower the current process priority by ticking at each clock (i.e. breaking at each clock). If this behaviour results in the process priority being lower than the next high-priority process, the process switch is made. Another approach is to give each process a maximum time piece that is allowed to run, and when this time frame is exhausted, the next high-prior process will be given the opportunity to run.

Priority can be given staticly or dynamically.

To achieve one purpose, priorities can be determined by system dynamics. A simple algorithm that gives I/O-intensive process access to better services is to set its priority level at 1/f, f for the portion of the process in the previous time series.

If priority is not adjusted occasionally, then low priority process is likely to cause hunger.

#### 3. Multiple Queues

The process runs a time tablet, the process runs two time sheets in a sub-high-priority class, and four time sheets in a second level, so push. When a process is spent, it moves to the next category.

As the priority level of process continues to decline, the frequency of its operation slows down, thus allowing the short interactive process to pass on CPU.

For those who have just started running for a long time and then need to interact. process, to prevent them from being punished forever, you can use the following strategy. process They're all moved to top priority because they're supposed to be at this point. process There will be a need for interaction.

#### 4. Shortest Process Next

First run the shortest operation to make the response time the shortest.

How to find the shortest process from the currently runable process. One way to do this is to speculate on the process past behaviour and implement the one with the shortest estimated running time.

Aging technology assumes that the estimated running time of a command on a terminal is $T_0$. It is now assumed that it will be $T_1$ until its next running time. These values can be weighted to improve the estimated time, or $aT_0+(1-a)T_1$. The value of $a$ can be selected as needed.

#### 5. Guaranteed Scheduling

Clear performance assurance is given to the user, and it is then achieved. If the user works with $n$ users, the user will acquire $1/n$ processing capability for CPU.

The system must track how much CPU time each process has used since it was created. Then it calculates the CPU time that each process should receive, i.e. the time since it was created divided by $n$. The algorithm turns to the lowest process rate.

#### 6. Lottery Scheduling

The basic idea is... process Provides lottery tickets for various system resources (e.g. CPU time). process Access to resources. When applied to CPU movements, the system is able to hold a lottery ticket 50 times a second as a reward to each recipient for 20 ms of CPU time.

All processes are equal, but some processes are more equal. processes with lottery $f$s receive approximately $f$s of system resources.

Lottery movements are quick to react.

Lottery scheduling can be used to solve problems that are difficult to resolve in other ways, such as video servers providing video streams, each with a different frame rate.

#### 7. Fair-Share Scheduling

Consider who owns the process factor.

### 2.4.4 Real-Time Scheduling

Real-time systems can usually be divided into hard-time and soft-time. The former means that absolute deadlines must be met, while the latter means that, while not wishing to miss deadlines occasionally, they can be tolerated.

Movement algorithms for real-time systems can be static or dynamic.

### 2.4.5 Policy and Mechanism

The solution to the problem is the consistent principle of separating the scheduling mechanism from the scheduling strategy.

### 2.4.6 Thread Scheduling

User-level thread: The use of a schedule algorithm by the running time system can be any of the algorithms described above, with a common rotational and priority movement.

kernel thread.

User Level thread And kernel level. thread The difference between this is performance. User level thread It's... thread Switches require a small number of machine commands, and kernel level. thread The complete context transition is required to modify the memory image to render the high-speed cache ineffective, resulting in several orders of magnitude delays. On the other hand, the kernel stage is being used thread ♪ When, once ♪ thread There's no need to be on the user level to block the I.O. thread That'll be the whole thing. process Hang up.

User-level thread allows the use of thread scheduler customized for applications. In kernel thread, kernels never understand the role of each thread. Generally, custom threadscheduler applications better meet application needs than kernels.

## 2.5 Classic IPC Problems

### 2.5.1 Dining Philosophers

One without deadlock, and one with the greatest parallel for any philosopher. Using an array of examples, track whether every philosopher is eating, thinking or starving (alleging to get a fork). A philosopher is allowed to eat only when two neighbors are not eating.

### 2.5.2 Readers and Writers

A model has been developed for database access.

# Chapter 3 Memory Management

* **Layer Storage System**
* The operating system manages the section of the layer memory system called **Storage Manager**. Its task is to manage memory effectively, i.e. to record which memory is in use and which memory is free; to allocate memory to process when required, and to release memory after process.

## 3.1 No Memory Abstraction

* The simplest memory is that there is no abstraction at all, and the model is a simple physical memory.

**Run multiple programs without using the memory abstract**

* The operating system simply saves all the contents of the current memory to a disk file, and then reads the next application into the memory and reruns it. As long as there is only one program in a given time, there will be no conflict.
* Runs multiple program defects in the form of memory keys: an incorrect access to the memory address occurs, and the key to the problem is that both programs refer to absolute physical addresses.

## 3.2 Address Spaces

Several questions about exposing physical addresses to process:

1. User programs can easily disrupt the operating system, thus slowly shutting down the system.
2. It is difficult to run multiple programs at the same time.

### 3.2.1 The Address Space Concept

* Two problems need to be resolved if multiple applications are to be in memory at the same time and do not affect each other: **Protection and repositioning**.
* The address space creates an abstract memory for the program. **Address Space** is a set of addresses that process can use to locate the memory of the address. Each process has its own address space and this address space is independent of other processes address spaces (except in some exceptional cases where process needs to share their address space).
* Examples of address space concepts
  * The address space for the phone number is from 0,000,000 to 9 999 999.
  * Address space for I/O ports at x 86 from 0 to 16 383
  * A collection of domain names ending with ".com" is also an address space.

**Base address registerer and limit registerer**

* Dynamically repositioned, simply mapping each process address space to different parts of the physical memory.
* When **Base address repository** and **Boundaries repository** are used, the program is loaded to a continuously idle location in the memory and does not need to reposition during the loading. When a program runs, **Initial physical address of the program** is loaded to the base repository, and **Length of the procedure** is loaded to the limit repository.
* Each time a process access memory, take a command, read or write a data word, the CPU hardware automatically adds the base address value to the process address value before sending the address to the memory bus. At the same time, it checks whether the address provided by the program is equal to or greater than the value in the boundary register, and if the visited address is beyond the limit, it creates an error and suspends access.
* The use of the base site repository and the boundary register is an easy way of providing private address space for each process, as each memory address automatically adds the contents of the base address repository before it is sent to the memory.
* The **Disadvantages** repositioning using base-site and boundary repositories is that each access memory requires additions and comparative calculations. Comparative calculations can be done very quickly, but add-ons can be slow without special circuits due to the problem of in-time transmission.

### 3.2.2 Swapping

* The total number of RAMs required for all processes is usually far beyond what the memory can support.
* There are two common methods for handling memory overloads.
  * **Switch.** technology, i.e. a complete transfer of a process into memory to allow the process to run for a period of time, and then to save it back on disk. Free process is stored mainly on disk, so they do not take up memory when they are not running.
  * **Virtual Memory**, the strategy allows the program to operate even if only part of the memory is transferred.
* The exchange of memory has created several free spaces, which can be consolidated into a large block by moving all of them down to process. The technology is called **Memory Austerity**. This is usually not done because it takes a lot of CPU time.
* If most process is to grow at the time of operation, and in order to reduce the cost of process swaps and moves caused by insufficient memory areas, one option is to allocate some additional memory to process when it is replaced or moved. However, when process is replaced on disk, only the content of the memory actually used in process should be exchanged, and it would be a waste to exchange the additional memory.
* If process has two growthable segments, the memory between them can be used for two segments.

### 3.2.3 Managing Free Memory

In general, there are two ways to track memory usage: bit maps and free-space chain tables.

**1. Use bitmap storage management**

* When using the bitmap method, the memory may be divided into units of distribution that are as small as several words or thousands of bytes. Each distribution unit corresponds to one of the bitmaps, 0 means free, 1 means possession (or vice versa),
* The size of the distribution unit is an important design factor. The smaller the distribution unit, the larger the bitmap. If the larger distribution unit is selected, the bitmap is smaller. But if the size of the process is not multiples of the distribution unit, a certain amount of memory is wasted in the last distribution unit.
* The main problem with this method is that, when deciding to drop a process of a k distribution unit into the memory, the storage manager must search for a bitmap to find a string of k in a bitmap. The continuous 0 string of the specified length in the bitmap is a time-consuming operation (because the string in the bitmart may cross the boundaries of the word), and this is **Shortcomings of the bitmap**.

**2. Use chain storage management**

* Maintains a chain table that records the assigned memory segment and the empty memory segment. One of the nodes in the chain table contains either a process or an empty area between two processes.
* Each node in the chain contains the following fields: an indicator sign for the empty area (H) or process (P), the initial address, the length and the pointer pointing to the next node.

Several algorithms can be used to allocate memory for the created process when the process and empty areas are stored in a chain table in order of address.

* **First fit.** algorithm. The storage manager searchs through the band table until a sufficiently large empty area is found, which is divided into two parts, one for process and the other into a new free area, unless the space area is the same size and the space allocated.
* **Next time.** Algorithm. It works in the same way as the first matching algorithm, and the difference is that every time a suitable spare area is found, the location is recorded, so that the search starts at the last end of the search, instead of starting from the beginning, as the first matching calculator does. The simulation shows that the next matching algorithm is slightly lower than the first matching algorithm.
* **Best fit.** Algorithms. Search the entire chain table (from start to end) to find the smallest empty area that can accommodate process. The best fit algorithm seeks to find the space closest to what is actually needed in order to best match the request with the available free area, rather than to break down a large empty area that may be used later.
* Because every time the best matching algorithm is used, it searchs the entire chain, so it's slower than the first. It's a little bit surprising that it wastes more memory than the first matching algorithm or the next matching algorithm, because it creates a lot of useless little idle areas. Normally, the first matching algorithm generates a much larger spare area.
* **The worst match** algorithms. The maximum available free space is always allocated, so that the new free space is larger and can continue to be used. Simulation programs show that the worst fit algorithms are not a good idea either.

If the process and the free area use different chains, the **Sort by size-to-space chain** can be used to increase the speed of the best fit algorithm. When the empty space table is sorted by size, the first matchable algorithm is as fast as the best matchable algorithm, and the next matchable algorithm is meaningless here.

**Quick Match** algorithms, which maintain separate chains for empty areas of commonly used size. The fast-adaptation algorithm is very quick to find an empty area of a specified size, but it has a common disadvantage, as is the case for all solutions that sort the free area by size, that is, when a process is terminated or replaced, it is very time-consuming to find its adjacent blocks and to see if they can be merged. Without consolidation, memory will quickly divide up a large number of small empty areas that process cannot use.

## 3.3 Virtual Memory

* There is another problem that needs to be addressed: the expansion of management software.
* The program is larger than memory, and one solution is to divide the program into lots of pieces called **Overwrite**. But it is very time-consuming and dry to divide a program into small, modular pieces, and it is easy to make mistakes. Few programmers are good at using the cover technology.
* **Virtual Memory** Technology. The basic idea is that each program has its own address space, which is divided into blocks, each called one **Page** or **Page**. Each page has a continuous address range. These pages are mapped to physical memory, but not all pages must be in memory to run the program. When the program refers to a part of the address space in the physical memory, the necessary map is immediately executed by hardware. When the application refers to a part of the address space that is not in the physical memory, the operating system is responsible for loading the missing part into the physical memory and re-executing the failed command.
* Virtual memory is, in one sense, a combination of base-site and boundary repositories.

### 3.3.1 Paging

* The addresses generated by the program are called **Virtual Address**, and they constitute an **Virtual address space**. When virtual memory is used, the virtual address is not sent directly to the memory bus, but to the **Memory Management Module** (Memory Management Unit, MMU), which maps the virtual address as a physical memory address.
* Virtual address space is divided by fixed size into several units called pages. The corresponding units in physical memory are called **Page frame**. The page and page frame are usually the same size. The exchange between RAM and disk is always made of the entire page.
* By setting MMU properly, 16 virtual pages can be mapped to any of the eight page frame.
* MMU, noting that the page was not mapd, plunged CPU into an operating system called **Page fault** or **Missing Page Error**. The operating system found a little-used page frame and wrote its contents to disks (if they were not on disks). Read the page to access to the page frame just recovered, modify the map relationship, and restart the command that caused the trap.
* MMU's internal structure, and we know why we're using two pages of the same size as a couple of times. The 16-bit virtual address entered is divided into 4-bit pages and 12-bit offsets. An index can be used for page number **Page table** seats to arrive at the page frame number corresponding to that virtual page. If the " In/not " position is 1, the page frame found in page table will be copied to the output repository in high 3 bits, plus the entry of a low 12-bit offset in the virtual address, which will constitute the 15-bit physical address. The contents of the output register are then sent as a physical address to the memory bus.

### 3.3.2 Page Tables

* A simple realization of virtual addresses to physical addresses can be summarized as the virtual addresses are divided into virtual page numbers (high part) and offsets (low part).
* The virtual page number can be used as an index for page table to find the page table item corresponding to the virtual page. The page frame number (if any) can be found by the page table entry. Then the page frame will be folded to the high end of the offset to replace the virtual page number and form the physical address to be sent to the memory.
* Page table aims to map the virtual page to page frame. In mathematical terms, page table is a function whose parameter is a virtual page number, with the result being a physical page frame. This function allows the virtual page area of a virtual address to be replaced with a page frame domain, thus creating a physical address.

**Structure of item page table**

* page frame
* “in/not” position
* The protection table points to the type of access allowed on a page.
* Changes and access points have been introduced to record the use of pages.
* Read and write, the system sets access slots when the page is accessed. The value is used to help the operating system select the page to be eliminated when page fault. The pages that are no longer in use are more suitable for phase-out than the pages that are in use.
* The last one was used to ban the page from being cached at high speed.

It should be noted that if a page is not in memory, the disk address used to protect that page is not part of page table.

**Virtual Memory Nature** is used to create a new abstraction - address space - that is an abstraction of physical memory, similar to process, the abstraction of physical processor (CPU). Virtual memory is achieved by decomposing virtual address space into pages and mapping each page to a physical memory of a page frame or (temporary) demography.

### 3.3.3 Speeding Up Paging

Two main issues need to be considered in any breakout system:

1. Virtual addresses must be mapd very quickly to physical addresses.
2. If the virtual address space is large, the page table will be large.

The first problem arises from the fact that each access memory requires a virtual address-to-physical address map, that all commands must ultimately come from memory and that many commands also access the number of operations in memory.

The second problem arises from the fact that modern computers use at least 32 virtual addresses and 64 are becoming more and more common.

The need for a large and fast map of the page is described as an important constraint on the construction of computers. A simple design is the use of a "quick hardware repository", which has the advantage of being simple and does not require access to memory during the mapping process. And the disadvantage is that when page table is big, it's expensive. And each context switch must load the whole page table, which reduces performance. Another extreme method is that the entire page table is in memory. The weakness of this approach is that one or more memory visits are required to complete the reading of page table items at a very slow pace in the implementation of each instruction.

**1. Convert detection buffers**

With a paging mechanism, more memory visits are generated by visits to page table.

One solution is based on the observation that most programs always make multiple visits to a small number of pages, not the other way around. As a result, only a small number of page table items are read over and over again, while other page table items are rarely accessed.

Sets a small hardware device for the computer to map the virtual address directly to the physical address without having to access page table. This device is called **Convert detection buffers** (Translation Lookaside Buffer, **TLB**), and is sometimes called **Connected memory** or **The schedule.**. It usually records, in MMU, the relevant information on a page in each table, including the virtual page number, changes to the page, the code of protection (read/ write/ execute) and the physical page frame that corresponds to the page.

If a valid match is found and the access operation to be performed does not violate the protection position, the page frame is removed directly from TLB without having to access page table. If the virtual page number is indeed in TLB, but the directive attempts to write on a read-only page, a protection error can occur, as in the case of illegal access to page table. If MMU detects no valid matches, a normal page table query is made. Then you can phase out a table from the TLB and replace it with the new page table item. When a table item is removed from TLB, the changes are copied to the memory page table entry, while the values remain unchanged except for access. All values are from memory when item page table is loaded from page table to TLB.

**2. Software TLB Management**

Many modern RISC machines, almost all of which are page management, are implemented in software. When TLB access fails, the desired page table items are no longer found and removed from MMU to page table, but instead generate a TLB failure and refer the problem to the operating system.

TLB software management becomes sufficiently effective when it is large (e.g. 64 tables) to reduce inefficiencies.

Whether to process TLB failures with hardware or software, the common method is to find page table and carry out indexing operations to locate the page to be visited. TLB failures can be reduced by maintaining a high-speed software cache of a large (e.g., 4KB) TLB schedule in a fixed location in the memory.

**Softly invalidated** will be generated when a page is viewed in memory and not in TLB. **Hard lapses** will be generated when the page itself is not in memory (and, of course, is not also in TLB).

There are several cases of missing pages:

* Minor missing page error
* Severely missing page error
* Paragraph Error

### 3.3.4 Page Tables for Large Memories

**1. Multiple page table**

The reason for introducing multi-level page table is to avoid keeping all page tables in memory. Especially those page tables that are never needed should not be kept.

An example from the Multi-understanding Letter.

**2. Backward page table**

In this design, each page frame in the actual memory corresponds to a table, rather than to a table on each virtual page, but it is also seriously deficient: conversion from a virtual to a physical address becomes difficult.

TLB can be used. One possible way to achieve a search is to create a bulk list with a virtual address. If there are as many slots in the bulk list as there are physical pages in the machine, the average length of the bulk list conflict chain will be a table length, which will greatly increase the speed of the map. Once page frame is found, the new (Virtual Pages, Physical page frame) will be loaded into TLB.

Back row page table is common in 64 machines.

## 3.4 Page Replacement Algorithms

When page fault occurs, the operating system must select a page in the memory to replace it so as to make room for pages to be moved. If the page that has been replaced has been modified during its memory, it must be returned to the disk to update a copy of the page on the disk; if the page has not been modified (e.g. a page containing the main text of the application), then it is the latest copy on the disk and does not need to be written back. Just use the inverted page to cover the out-of-date page.

When you need to switch a page from the memory, can it be only a missing process page? Can the page to be replaced belong to another process? In the former case, each process is validly limited to a fixed number of pages; the latter case is not.

### 3.4.1 Optimal Page Replacement

**Algorithmic working principles**: At the time of the page fault occurrence, one page (the page containing the next one immediately following) will be accessed shortly, while the other pages may not be accessed until 10, 100 or 1,000 commands, each of which can be marked with the number of commands to be executed before the page is first accessed.

The best page replacement method provides that the largest marked page should be replaced.

The only problem with this algorithm is that it cannot be achieved. When page fault happens, the operating system cannot know when the next page will be accessed. In this way, the optimal conversion method can be used to compare the performance of other achievable algorithms.

In order to avoid confusion, it is important to be clear that the above page access records are only for a newly tested program and a specific input to it.

### 3.4.2 Not Recently Used

The system sets two status bits for each page. Sets the R bit when the page is accessed (reading or writing); sets the M bit when the page has been written (i.e., modified). Once set to one, it keeps the one until the operating system returns it.

If the hardware does not have these bits, simulations can be performed using the page fault and Clock Break mechanism of the operating system.

A simple page replacement method can be constructed with R and M bits: when a process is activated, all of its pages are set to zero by the operating system, and R bits are regularly emptied (e.g. at each clock break) to distinguish between those that have not been visited recently and those that have been visited.

Category 4:

* Category 0: Not visited, not modified.
* Category 1: Not visited, modified.
* Category 2: visited, unmodified.
* Category 3: visited, modified.

The NRU algorithm immediately selects a page out of the smallest non-empty class number. The main advantage of the NRU algorithm is that it is easy to understand and can be effectively realized, although its performance is not the best, but it is enough.

### 3.4.3 First-In, First-Out

The operating system maintains a chain table of all current pages in memory, with the most recently entered page at the end of the table, and the first entered page at the head of the table at the end. When page fault occurs, the header page is eliminated and the newly transferred page added to the end of the list.

### 3.4.4 Second Chance

The second chance algorithm makes a simple change in the conversion method for the first-out page: check the R-bit of the oldest page. If the R-bit is zero, the page is old and not used, and can be replaced immediately; if it is one, the R-point is zero and the page is placed at the end of the chain table, it is loaded at the same time that it is loaded up, and the search continues.

The second chance algorithm is to look for a page that has not been visited during the latest clock interval.

### 3.4.5 Clock

Second chance algorithms often move pages in chains, which are not necessary to reduce efficiency. A better way is to keep all pages in a circle table like the clock's, and a watch points to the oldest.

### 3.4.6 Least Recently Used

A good approximation of the best algorithm is based on the observation that the pages frequently used in previous directives are likely to be used in the latter.

When page fault occurs, replace the longest unused page. This policy is called LRU (Lest recently least used) page replacement method.

### 3.4.7 Simulating LRU in Software

**NFU** (not most commonly used) algorithms. The algorithm links each page to a software counter with an opening value of 0. When each clock breaks, the operating system scans all the pages in the memory, adding the R-bit of each page (with a value of 0 or 1) to its calculator. The calculator largely tracks the frequency of page views. When page fault occurs, replaces the smallest page of the counter value. The problem with this algorithm is that it never forgets anything.

**Ageing** Algorithm: First, move the counter to one right before the R is added; second, add the R to the left side of the counter instead of the right side.

### 3.4.8 Working Set

**Request for page transfers** because pages are moved as needed and not preloaded.

**Local access** behaviour, that is, at any stage of the process operation, only a smaller part of the page is visited.

The collection of a page currently in use on a process page is called **Work Set**. If page fault occurs every time a few commands are executed, the **Wandering** occurs.

A number of page-scenario systems will try to track the process working set to ensure that it is already in the memory before process is run. The method is called **Workset Model** and is designed to significantly reduce the page fault rate. Preloading the process working set page is also known as **Forward Pages**.

At any given time t, there is a collection that contains all the pages visited by the most recent k memory access. This collection w(k,t) is the working set.

In fact, most programs will access a small number of pages at random, but this pool will change slowly over time, and this explains why the curve will rise rapidly at the beginning and rise slowly when k is larger. The pre-tip page is the pre-loading of the presumed work set before the program continues.

Page-to-work conversion method: When page fault occurs, phase out a page that is not in the work set. By definition, the work set is the collection of pages that have been used for the most recent k memory access.

Instead, a common approximation is not to look back for the latest k memory access, but to consider its execution time. A process total CPU time from its start to its current use is usually called **Current actual running time**. Through this approximative method, the process working set can be described as the collection of pages it visited during the past $\tau$-second actual run time.

Scan all pages to check R bits:

* If (R=1): Set the last time used as the current actual time
* If (R = 0 and survival > $\tau$: move this page
* If (R = 0 and survival < = $\tau$: remember the minimum time)

### 3.4.9 WSClock

Like clock algorithms, the required data structure is a circular table with a page frame element.

If the R position is set to one, the page is used in the current clock tick, and the page is not suitable for phase-out. Then the R position on the page is zero, the pointer is directed to the next page and the algorithm is repeated.

If the R bit is set to zero. If the page has a life time greater than $\tau$ and the page is clean, apply for this page frame and place a new page in it. On the other hand, if this page is modified, the page frame cannot be requested immediately and the pointer continues.

In principle, it is possible that all pages will be scheduled because disk I/O is being moved during a given clock cycle. In order to reduce disk congestion, a limit is required, i.e. the maximum is allowed to write back to n pages. Once this limit is met, no new writing operations are allowed.

### 3.4.10 Summary

| Algebra                    | Comment                   |
| ----------------------- | ---------------------- |
| Best Altitude                | Not achievable, but could be used as a baseline |
| NRU (not recently used) algorithm   | LRU's very rough approximation.      |
| FIFO algorithm    | Could discard Important Pages       |
| Second chance algorithm          | It's a lot better than FIO.     |
| Clock algorithm                | Real.                 |
| LRU (recent minimum) algorithm | It's good, but it's hard.     |
| NFU (most commonly used) algorithm | LRU's relative rough approximation    |
| **Aging algorithms**            | Very close to LRU's effective algorithm.  |
| Workset algorithm              | It costs a lot of money to make it happen.       |
| **Working set clock algorithm**      | Good and effective algorithm.           |

## 3.7 Segmentation

An example of a compiler. An intuitive and common method is to provide multiple address spaces on the machine called **Paragraph** that are separate from each other. Each segment consists of a linear address sequence from 0 to the largest. The length of each segment can be from 0 to any of the permissible maximum values. The length of the different segments can be different and usually different. The length of a segment can change dynamically during the run.

There is, of course, a risk that the paragraph will be filled, but it is usually very large, so that the possibility of this happening is very low. The procedure must provide two parts of the address, one part and one part of the address.

A paragraph is a logical entity. A paragraph may include a process, an array, a stack, a set of variables, but generally it does not contain multiple different types of content at the same time.

If each process is located in a separate section and the initial address is 0, then the operation of linking a separate compilation process can be greatly simplified.

It also facilitates the sharing of processes and data between several processes.

Because each paragraph is a logical entity known to programmers, such as a process or array, different paragraphs can have different types of protection.

| Check it out.                                   | Page Break                                               | Subparagraph                                                         |
| ---------------------------------------- | -------------------------------------------------- | ------------------------------------------------------------ |
| Do programmers need to know what kind of technology is being used?     | Yes                                                 | Yes.                                                           |
| How many linear address spaces exist?                   | 1                                                  | Many                                                         |
| Can the entire address space exceed the size of the physical memory? | Yes.                                                 | Yes.                                                           |
| Can processes and data be distinguished and protected separately?     | Yes                                                 | Yes.                                                           |
| Is it easy to provide a floating watch?         | Yes                                                 | Yes.                                                           |
| Is user process sharing convenient?                   | Yes                                                 | Yes.                                                           |
| Why did you invent this technology?                     | No need to purchase larger physical storage to obtain larger linear address space | To enable programs and data to be classified as logically independent address space and to facilitate sharing and protection |

### 3.7.1 Pure Segmentation

The realization of subparagraphs and break pages is essentially different: pages are long and not.

The memory is divided into blocks, some of which contain segments, and some are empty areas, known as **Chess pieces** or **External debris**. The existence of the free zone has wasted the memory, which can be addressed through memory austerity.

### 3.7.2 Segmentation with Paging in MULTICS

If a section is larger, it may not be convenient or even possible to keep it in its entirety in the memory, so the idea of a paging for it arises. Only those pages that are really needed will be transferred to the memory.

The designer of MULTICS decided to treat each paragraph as a virtual memory and to divide it into pages in order to combine the advantages of a paging (one single page size and not all of it being moved to memory only for part of the use of the paragraph) and the advantages of a segment (easy to program, modularize, protect and share).

Each MULTICS program has a paragraph table, each paragraph corresponds to a description. The paragraph table itself is also a paragraph and is separated by a page. A paragraph description contains a label as to whether a paragraph is in the memory, as long as any part of a paragraph is considered to be in the memory and its page table is in the memory.

Each segment is an ordinary virtual address space.

An address in MULTICS consists of two parts: a paragraph and a paragraph address. The address in the paragraph is further divided into the words on the page and the page. The algorithm is as follows:

1. Finds a paragraph descriptor according to the paragraph number.
2. Check if the page table of this paragraph is in memory. If it is, locate it; if it is not, there is an error. If the visit violates the paragraph's protection requirements, a cross-border error (trap) is made.
3. Check the page table item of the requested virtual page, and if the page is not in memory, create a page fault item, and if the memory is in, remove the starting address of the memory of the page from the page table.
4. Adds the offset to the starting address of the page and gets the address in the memory of the word you want to access.
5. Finally, you can read or write.

In fact, MULTICS hardware contains 16 words of high-speed TLB.

### 3.7.3 Segmentation with Paging on Intel x86

The core of virtual memory in x86 processors is two tables, i.e. LDT (local description list) and GDT (global description list). LDT describes the segment of each program, including its code, data, stacks, etc., and GDT describes the system segment, including the operating system itself.

In order to access a segment, an x86 program has to load the selection of this segment in one of the six segments of the machine’s register.

When the selected sub-designor is loaded into the sector register, the corresponding description is removed from the LDT or GDT into the micro-deposit register so that it can be accessed quickly. A description is made up of eight bytes, including the base, size and other information of the section.

Assumptions are in memory and within range, x86 processors then add the 32-bit base and offsets in the description to form a linear address.

Linear addresses are divided into three domains: directories, pages and offsets.

The X86 processor, like MULTICS, has a small TLB that maps the recently used Directory-page binary as page frame The physical address.

# Chapter 6 Deadlocks

Deadlock is possible for soft and hardware resources.

## 6.1 Resources

The objects that need exclusive use are called resources.

### 6.1.1 Preemptable and Nonpreemptable Resources

Resources are divided into two categories: disposable and non-possessable.

It can be looted from its process possession without having any side effects, and storage is one type of resource that can be seized.

Non-possession of resources means that it cannot be taken from process possession without causing the relevant computational failure.

Whether or not a given resource can be seized depends on the context.

In general, deadlock is related to non-possession of resources, and the potential for seizure of resources deadlock can generally be addressed by reallocating resources between process.

The sequence of events required to use a resource can be expressed in abstraction as follows:

1. Resources requested
2. Use of resources
3. Release resources

In the ensuing discussion, we assumed that if a process request failed, it went into hibernation.

### 6.1.2 Resource Acquisition

Deadlock is very easy to happen.
