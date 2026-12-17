---
layout:     post

title: "Notes on The Art of Java Concurrency Programming"
description: "How Java implements concurrency, from volatile fields to locks."
author: "Jade Xie"
date:       2022-03-28
cover: "/img/2022-03-28-The-Art-of-Java-Concurrency-Programming/background.jpg"
published: 2022-03-28
tags:
    - Java
    - Concurrency

categories: [ Tech ]
URL: "2022/03/28/The-Art-of-Java-Concurrency-Programming/"
---

# Chapter 2 How Java Implements Concurrency
## 2.1 Using volatile
Two mechanisms help explain how volatile works on this architecture.
* A LOCK-prefixed instruction causes the processor to write cached data back to memory.
* Cache coherence invalidates stale copies of the same cache line on other processors.

## 2.2 How synchronized Works
Every Java object can act as a lock. The lock used by synchronized depends on the context.
* A synchronized instance method locks the current instance.
* A synchronized static method locks the corresponding Class object.
* A synchronized block locks the object specified in parentheses.

The JVM implements synchronization by entering and exiting an object’s monitor. Methods and explicit synchronized blocks use different bytecode mechanisms.

The compiler places monitorenter at the beginning of a synchronized block and monitorexit on both normal and exceptional exit paths.

### 2.2.1 Java Object Headers

# Chapter 3 The Java Memory Model

## 3.1 Fundamentals

### 3.1.1 Two Key Questions in Concurrent Programming

* How to communicate between thread
* How to synchronize between threads is the mechanism used in the program to control the relative sequence of different threads operations.

Communication mechanisms between thread: sharing memory and transmission of messages.

**Java uses shared memory models.**, Java thread communications are always hidden and the entire communication process is completely transparent to programmers.

### 3.1.2 Abstract Structure of the Java Memory Model

In Java, all the field of instance, static domain and array elements are stored in stack memory, shared between stacks of thread.

JMM defines the abstract relationship between thread and primary memory: **The shared variable between thread is stored in the main memory, each thread has a private local memory in which a copy of the thread variable is stored to read/write.**

### 3.1.3 Reordering from Source Code to Instructions

Reordering into three categories:

1. Reorder the compiler optimized
2. Parallel Reordering of Command Levels
3. Reorder Memory System

### 3.1.4 Types of Concurrent Programming Models

As the writing of the buffer zone is visible only to its own processor, it may result in the processor performing the memory operation in a sequence that is not consistent with the actual operation of the memory.

Common processors allow for the reordering of Store-Load, and common processors do not allow for the re-ordering of operations where data depend.

### 3.1.5 Introduction to Happens-Before

happens-before only requires that the previous operation (the results of the execution) be visible to the latter operation, and that the previous operation is sequentially ahead of the second operation.

A happes-before rule corresponds to the reordering of one or more compilers and processors.

## 3.2 Reordering
### 3.2.1 Data Dependencies
If both operations access the same variable and one of the two operations is a writing operation, data dependency exists between the two operations.

Compilers and processors do not change the order of execution of the two operations in which the data dependency exists.

### 3.2.2 As-If-Serial Semantics
As-if-serial: No matter how reordered (the compiler and the processor are to increase the parallel), the results of the (single thread) program cannot be changed.

### 3.2.3 Program Order Rule
A happens-before B, which can be implemented before A when actually implemented.
The common objective of software and hardware technology: to maximize parallelity without altering the results of programme implementation.

### 3.2.4 Reordering in Multithreaded Programs
When there is a control dependency in the code, it affects the parallelity of command sequence execution. For this reason, the compiler and processor use guess execution to control the effect of correlation on parallelity.

In multi-thread proceedings, the operational reordering of the existence of control dependencies may change the outcome of the execution of the procedure.

## 3.3 Sequential Consistency
### 3.3.1 Data Races and Sequential Consistency
If the procedure is correctly synchronized, the execution of the procedure will be sequentially consistent.

### 3.3.2 The Sequentially Consistent Memory Model
The sequenced memory model has two main characteristics:
1. All operations in a thread must be carried out in the sequence of the program.
2. All threads (whether or not the program is synchronized) can only see a single order of operation execution. In the sequenced memory model, each operation must be atomicly executed and immediately visible to all threads.

Not only is the sequence of implementation of the unsynchronized application in JMM randomly as a whole, it may also be inconsistent with the order of execution that all threads see.

### 3.3.3 Execution of Synchronized Programs
In JMM, the code in critical section can be reordered (but JMM does not allow the code in critical section to " escape " to critical section, which would undermine the semantic of the monitor).

### 3.3.4 Execution of Unsynchronized Programs
For multi-thread applications that are not synchronized or correctly synchronized, JMM only provides minimum security: the value read during thread execution is either a previous value written by a thread or a default value (0, Null, False), and JMM ensures that the value read by thread does not appear in vain.

JMM does not guarantee that the writing of 64 bits of long and double variables is atomic, while the sequential consistency model ensures that all memory reading/writing operations are atomic.

Starting with the JSR-133 memory model (i.e., starting with JDK5), only the writing of a 64-bit long/double variable is allowed to be split into two 32-bit writing operations, and any reading operation must be atomic in JSR-133 (that is, any reading operation has to be performed in a single reading service).

## 3.4 Memory Semantics of volatile
### 3.4.1 Properties of volatile
Reads/writes each of the vlatile variables as synchronizing these individual reading/writing operations with the same lock.
* Visibility. For a volatile variable, you can always see (any thread) the final writing of this volatile variant.
* Atomity: The reading/writing of any single volatile variable is atomic, but a complex operation similar to volatile++ is not atomic.

### 3.4.2 Happens-Before for Volatile Writes and Reads
The volatile writing and lock release have the same memory semantics; the volatile reads the same memory synonym as the lock acquisition.

### 3.4.3 Memory Semantics of Volatile Reads and Writes
JMM refreshs the share value of the thread local memory to the main memory when writing a volatile variable.
When you read a volatile variable, JMM will render invalid the local memory of the thread equivalent. thread will then read the shared variable from the main memory.

It can be seen as a transmission between two threads.

### 3.4.4 Implementation
* When the second operation is written by volatile, you cannot reorder whatever the first one is.
* When you read the first operation, you cannot reorder the second operation, whatever it is.
* volatile writes on the first operation, and the second action is volatile reading, which cannot be reordered.

The JMM memory barrier insertion strategy based on conservative policy:
* Inserts a StoreStore barrier in front of each volatile writing operation.
* Inserts a StoreLoad barrier after each volatile writing operation.
* Inserts a LoadLoad barrier after each volatile reading operation.
* Inserts a LoadStore barrier after each volatile reading operation.

As x86 only reorders the writing-reading operation, JMM only inserts a StoreLoad barrier after the volatile writing operation.

### 3.4.5 Why JSR-133 Strengthened volatile
Strictly restrict the reordering of the volatile variable and the normal variable by compilers and processors to ensure that volatile's writing-reading and lock release-to-release-to-recognizes the same memory semantics.

The lock is stronger functionally than volatile, which is better in scalability and performance.

## 3.5 Memory Semantics of Locks
### 3.5.1 Happens-Before for Lock Release and Acquisition
The lock, in addition to allowing critical section to repulse each other, allows the release of the lock thread to send a message to the thread to get the same lock.

### 3.5.2 Memory Semantics of Lock Release and Acquisition
Considers that messages are sent between two threads via the main memory.

### 3.5.3 Implementation
ReentrantLock relies on the Java Synchronization Framework AbstractQueedSynchronizer (AQS). The AQS uses an integer version of the volatile variable (named State) to maintain synchronization.

ReentrantLock is divided into fair and non-fair locks.

When using a fair lock, lock lock calls the trajectory as follows:
1. ReentrantLock:lock()
```java
public ReentrantLock() {
    sync = new NonfairSync(); // 默认构造器为非公平锁
}

public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync(); //true 为公平锁， false 为非公平锁
}

public void lock() {
    sync.lock(); // 如果为公平锁就调用FairSync的lock()，反之就调用NonfairSync.lock()
}
```

2. FairSync:lock() (ReentrantLock internal class)
```java
final void lock() {
    acquire(1);
}
```

3. AbstractQueuedSynchronizer:acquire(int arg)
```java
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```

4. ReentrantLock:tryAcquire(int acquires)
```java
static final class FairSync extends Sync {
    private static final long serialVersionUID = -3000897897090466540L;

    final void lock() {
        acquire(1);
    }

    /**
        * Fair version of tryAcquire.  Don't grant access unless
        * recursive call or no waiters or is first.
        */
    protected final boolean tryAcquire(int acquires) {
        final Thread current = Thread.currentThread();
        /*
        在AQS中有如下的变量 state 以及 getSatate()方法：
        private volatile int state;
        protected final int getState() {
            return state;
        }
        */
        int c = getState(); // 获取锁的开始，首先读 volatile 变量 state
        if (c == 0) {
            if (!hasQueuedPredecessors() &&
                compareAndSetState(0, acquires)) {
                setExclusiveOwnerThread(current);
                return true;
            }
        }
        else if (current == getExclusiveOwnerThread()) {
            int nextc = c + acquires;
            if (nextc < 0)
                throw new Error("Maximum lock count exceeded");
            setState(nextc);
            return true;
        }
        return false;
}
```

Unlock() calls track when using a fair lock:
1. ReentrantLock:unlock()
```java
public void unlock() {
    sync.release(1);
}
```
2. AbstractQueuedSynchronizer:release(int arg)
```java
public final boolean release(int arg) {
    if (tryRelease(arg)) {
        Node h = head;
        if (h != null && h.waitStatus != 0)
            unparkSuccessor(h);
        return true;
    }
    return false;
}
```
3. Sync:tryRelase(int releases)
```java
protected final boolean tryRelease(int releases) {
    int c = getState() - releases;
    if (Thread.currentThread() != getExclusiveOwnerThread())
        throw new IllegalMonitorStateException();
    boolean free = false;
    if (c == 0) {
        free = true;
        setExclusiveOwnerThread(null);
    }
    /*
    AQS中的setState方法：
    protected final void setState(int newState) {
        state = newState;
    }
    */
    setState(c); // 释放锁的最后，写 volatile变量state
    return free;
}
```
The fair lock is the last writing of the volatile variable state, which is first read when the lock is retrieved. Thus, the thread released from the lock is visible before writing the volatiles variable, and the thread is visible when the thread that takes the lock reads the same volatile variant.

Unfair locks capture locks in the same way as fair locks.
1. ReentrantLock:lock()
2. NonfairSync:lock()
```java
final void lock() {
    if (compareAndSetState(0, 1))
        setExclusiveOwnerThread(Thread.currentThread());
    else
        acquire(1);
}
```

3. AbstractQueuedSynchronizer:compareAndSetState(int expect, int update)
```java
protected final boolean compareAndSetState(int expect, int update) {
    // See below for intrinsics setup to support this
    return unsafe.compareAndSwapInt(this, stateOffset, expect, update);
}
```
This updates the state variable in the form of an atomic operation. Compare And SetSate() short CAS method. If the current status is equal to the expected value, the sync status is set as a given update in the form of the atom. This operation has the memory semantics of volatile reading and writing.

Source code for compare AnddSwapInt() method for sun.misc.Unsafe:
```java
public final native boolean compareAndSwapInt(Object var1, long var2, int var4, int var5);
```
This is a local call method, which calls the corresponding C++ code. It is important that the source code contains `cmpxchg`, and the program decides whether to add a lock prefix to the cmpxchg command depending on the type of current processor. If the processor is the processor, the lock command is omitted, and if the multiple processor is the lock prefix.

Intel manual for lock prefix:
1. Ensures that the memory reading-reform-writing operation is executed at the atom. Intel uses a cache lock to ensure the atomicity of the command. Cache lock will significantly reduce the cost of implementing the lock prefix command.
2. The directive is prohibited and is reordered with previous and subsequent reading and writing instructions.
3. Refreshs all data written in the buffer zone to memory.

The synonym of the fairlock and the non-fairlock:
* When a fairlock or a non-fairlock is released, it ends with a volatile variable state.
* When a fair lock is obtained, you first read the volatile variable.
* When a non-fair lock is taken, the volatile variable is first updated with CAS, which also has the memory semantics of the volatule reading and the volatile writing.

Lock release - the acquisition of memory semantics is achieved in at least two ways:
* Memory semantics that use the volatile variable for writing-reading.
* Read and write memory synonyms from volatile attached to CAS.

### 3.5.4 Inside java.util.concurrent
A generic implementation model:
* First of all, declare shared variable volatile.
* Then the thread sync is achieved using the atom conditions of the CAS.
* At the same time, the sync between thread is achieved in the vinyl reading/writing and in the volatile reading and writing of CAS.

## 3.6 Memory Semantics of Final Fields

### 3.6.1 Reordering of Final Fields

1. The writing of a Final domain in a construction function, and the subsequent attribution of the reference value of the constructed object to a reference variable, cannot be reordered.
2. The first reading of a reference to an object containing the Final domain and the subsequent first reading of the Final domain cannot be reordered between the two operations.

### 3.6.2 Write Reordering Rules

Write a rearranger rule for the Final domain that forbids the reordering of the Final domain beyond the construction function, by:

1. JMM prohibits the compiler from reordering the Final domain beyond the construction function.
2. The compiler will be able to construct a function before writing in the Final domain. **Insert a StoreStore barrier**. This barrier prevents the processor from reordering the Final domain beyond the construction function.

Writing the rearrangement of the Final domain ensures that before the object is quoted as any thread visible, the object 's Final domain has been correctly initialized and the common domain does not have this security.

### 3.6.3 Read Reordering Rules

In a thread, the first reading object reference cannot be reordered between the first reading object and the first reading of the Finnal domain contained in the object. Achieved:

1. JMM forbids the reordering of the processor.
2. Compiler **Insert a LoadLoad barrier** will be in front of the channel field operation.

There is an indirect dependency relationship between the two operations.

Read the rearranger rules for the Final domain to ensure that references to objects containing this Final domain are read before reading an object’s Final domain.

### 3.6.4 Final Reference Fields

For the reference type, the reordering rule for writing the Final domain adds the following restriction to the compiler and processor: the writing of the member field of a Final-referenced object in the construction function, and the subsequent attribution of the reference value to the constructed object outside the construction function to a reference variable, which cannot be reordered.

### 3.6.5 Why References Must Stay Inside the Constructor Until Initialization Completes

The reference to the constructed object cannot be seen in other threads before the construction function returns, since the Final domain may not have been initialized at this time. Any thread after the construction function returns will ensure that the value after the correct initialization of the Final domain is visible.

### 3.6.6 Implementing Final Field Semantics on Processors

The X86 processor only reorders the Store-Load. In accordance with the final field reordering rules, and the X86 processor does not reorder operations where there is an indirect dependency, so in the X86 processors, the read/write of the Final domain does not insert any memory barrier!

### 3.6.7 Why JSR-133 Strengthened final

By adding writing and reading reordering rules to the Final domain, the Java programmer can be given initial security: so long as the object is properly constructed (the reference to the constructed object does not “expire” in the construction function), the use of sync (the use of locks and volatile) is not required to ensure that any single thread area can be seen after initialization in the construction function.

## 3.7 happens-before

### 3.7.1 JMM Design

The core objective of the JSR-133 Group of Experts in designing JMM was to find a good balance between, on the one hand, providing programmers with sufficient assurance of memory visibility and, on the other hand, easing the restrictions on compilers and processors to the extent possible.

JMM has adopted different strategies for reordering different types:

* JMM requires compilers and processors to prohibit such reordering for which the result of the program execution will be changed.
* JMM does not require compilers and processors (JMM runs this sorting) to reorder the results of the program execution without changing them.

### 3.7.2 Definition of Happens-Before

The happens-before relationship is essentially one thing and the as-if-serial semantics are designed to maximize the parallelity of the process without altering the results of its execution.

### 3.7.3 Happens-Before Rules

1. Order of proceedings
2. Monitor Lock Rules
3. Volatile Variable Rule
4. Passivity
5. Start() rule: If threadA executes operation `ThreadB.start()` (start threadB), then `ThreadB.start()` of Athread operateshapens-before in threadB.
6. join() rule: If threadA executes `ThreadB.join()` and returns successfully, then any operation in Bthread hashens-before returned successfully in threadA from `ThreadB.join()`.

## 3.8 Double-Checked Locking and Lazy Initialization

### 3.8.1 Origins of Double-Checked Locking

It is hoped that the cost of synchronization will be reduced by a double check locking.

### 3.8.2 Root Cause

Create object `instance = new Instance();` can be broken down into three lines of pseudocode as follows:

```
memory = allocate();		// 1:分配对象的内存空间
ctorInstance(memory);		// 2:初始化对象
instance = memory;     		// 3:设置instance指向刚分配的内存地址
```

Between 2 and 3, there may be a reordering, which could lead to problems.

Two approaches to the delayed initialization of thread security:

1. Reordering of 2 and 3 is not permitted.
2. Allows two and three rearranges, but does not allow other threads "see" to rearrange.

### 3.8.3 Using volatile

Declare instance as volatile on the basis of a double check locking method.

```java
private volatile static Instance instance;
```

Reordering between 2 and 3 is prohibited in multiple threads environments.

### 3.8.4 Using Class Initialization

To be read.

## 3.9 Java Memory Model Overview

### 3.9.1 Processor Memory Models

Since the common processor memory model is weaker than JMM, the Java compiler, when generating byte code, inserts the memory barrier at the appropriate location of the command sequence to limit the reordering of the processor. The number and type of memory barriers that JMM needs to insert in different processors are different.

### 3.9.2 Relationships Between Memory Models

JMM is a linguistic-level memory model, a processor memory model is a hardware-level memory model and a sequenced memory model is a theoretical See model.

### 3.9.3 Visibility Guarantees in the JMM

Three categories:

* Single thread program.
* Correctly synchronized multiple threads programs.
* Multiple threads applications that are not synchronized/incorrectly synchronized. Provide a minimum security: the value read when thread is executed, either the previous value written by a thread or the default value (0, Null, false).

Minimum security does not conflict with non-atomic writing for 64 bits of data. Minimum security does not guarantee the value that thread reads, but must be the value after a thread. Minimum security guarantee thread does not appear in vain, but does not guarantee that the value that thread reads is correct.

### 3.9.4 Changes in JSR-133

There are two main ones:

* Enhances the memory semantics of volatile.
* Enhances the memory semantics of Final.

# Chapter 4 Java Threads

## 4.1 Introduction

### 4.1.1 What Is a Thread?

The smallest unit of the modern operating system is thread It's also called lightweight. process In one. process You can create more than one in it thread These. thread Both have their own attributes, such as counters, stacks and local variables, and are able to access shared memory variables.

Java is a natural multiple threads because the Main() method is performed by a thread named Main.

### 4.1.2 Why Use Multiple Threads?

* More processor core.
* Faster response time
* Better programming model

### 4.1.3 Thread Priority

In Java thread, the priority is controlled by an integer member variable, which ranges from 1 to 10, and can be modified by `setPriority(int)` when the thread is constructed. The default priority is 5, with a higher priority thread assigned time tabler number than the lower priority thread.

The program validity cannot depend on the thread priority, and some operating systems will ignore the setting of the thread priority.

### 4.1.4 Thread States

![LICENSE](/img/2022-03-28-The-Art-of-Java-Concurrency-Programming/LICENSE.png)

Thread will end with the Runnable `run()` method.

### 4.1.5 Daemon Threads

Damon thread is a support thread because it is mainly used for backstage scheduling and support work in the program, i.e. guarding thread. When there is no non-Daemon thread in a Java Virtual Machine, Java Virtual will exit.

Call `Thread.setDaemon(true)` to set thread to Daemon thread.

When the Java Virtual Machine exits, the Finally block in Damon thread is not necessarily implemented.

## 4.2 Starting and Stopping Threads

### 4.2.1 Creating a Thread

Construct a thread that calls the constructor in Thread.java:

```java
public Thread(Runnable target, String name) {
    init(null, target, name, 0);
}
```

Then call init:

```java
private void init(ThreadGroup g, Runnable target, String name,
                  long stackSize) {
    init(g, target, name, stackSize, null, true);
}
```

Call the following init method:

```java
private void init(ThreadGroup g, Runnable target, String name,
                  long stackSize, AccessControlContext acc,
                  boolean inheritThreadLocals) {
    if (name == null) {
        throw new NullPointerException("name cannot be null");
    }

    this.name = name;

  	// 当前线程就是该线程的父线程
    Thread parent = currentThread();
    SecurityManager security = System.getSecurityManager();
    if (g == null) {
        /* Determine if it's an applet or not */

        /* If there is a security manager, ask the security manager
           what to do. */
        if (security != null) {
            g = security.getThreadGroup();
        }

        /* If the security doesn't have a strong opinion of the matter
           use the parent thread group. */
        if (g == null) {
            g = parent.getThreadGroup();
        }
    }

    /* checkAccess regardless of whether or not threadgroup is
       explicitly passed in. */
    g.checkAccess();

    /*
     * Do we have the required permissions?
     */
    if (security != null) {
        if (isCCLOverridden(getClass())) {
            security.checkPermission(SUBCLASS_IMPLEMENTATION_PERMISSION);
        }
    }

    g.addUnstarted();

    this.group = g;
  	// 将 daemon、priority属性设置为父线程的对应属性
    this.daemon = parent.isDaemon();
    this.priority = parent.getPriority();
    if (security == null || isCCLOverridden(parent.getClass()))
        this.contextClassLoader = parent.getContextClassLoader();
    else
        this.contextClassLoader = parent.contextClassLoader;
    this.inheritedAccessControlContext =
            acc != null ? acc : AccessController.getContext();
    this.target = target;
    setPriority(priority);
  	// 将父线程的 inheritThreadLocal 复制过来
    if (inheritThreadLocals && parent.inheritableThreadLocals != null)
        this.inheritableThreadLocals =
            ThreadLocal.createInheritedMap(parent.inheritableThreadLocals);
    /* Stash the specified stack size in case the VM cares */
    this.stackSize = stackSize;

    /* Set thread ID */
    tid = nextThreadID(); // 分配一个线程ID
}
```

The newly constructed thread is designed for the space allocation by its parent thread, while the child thread inherits whether the parent is Daemon, the priority and loaded resource ContextClassLoader, and the inherited ThreadLocal, while a single ID will be assigned to identify the child thread.

### 4.2.2 Starting a Thread

Meaning of the threadstr() method: Current thread (i.e. parent thread) synchronizes with Java Virtual Machine. thread to call the start() method should be activated immediately as long as the thread planner is free.

### 4.2.3 Interruption

Interruption can be understood as an identification bit attribute for thread, which indicates whether a running thread operation was interrupted by another thread.

thread Responds by checking if it has been interrupted, and thread makes a determination by means of `isInterrupted()` whether it has been interrupted.

```java
public boolean isInterrupted() {
    return isInterrupted(false);
}

private native boolean isInterrupted(boolean ClearInterrupted);
```

Or call the static `Thread.interrupted()` to reset the current thread break mark.

```java
public static boolean interrupted() {
        return currentThread().isInterrupted(true);
}
```

If the thread is in an end state, even if the thread has been interrupted, returns false when the `isInterrupted()` of the thread object is called.

Before many of the methods are thrown out of InterruptedException, Java Virtual Opportunities clears the thread break mark and then throws out InterruptedException, at which point the call to IsInterrupted() will return to false.

```java
 /**
 * @throws  InterruptedException
 *          if any thread has interrupted the current thread. The
 *          <i>interrupted status</i> of the current thread is
 *          cleared when this exception is thrown.
 */
public static native void sleep(long millis) throws InterruptedException;
```

### 4.2.4 Deprecated Methods suspend(), resume(), and stop()

Suspend(), resume() and stop while playing music similar to CDs.

### 4.2.5 Safe Termination

* Interrupt Operation
* Use a boolean variable to control the need to stop the task and terminate the thread.

These two approaches provide an opportunity for thread to clean up resources upon termination.

## 4.3 Interthread Communication
### 4.3.1 volatile and synchronized
* Java supports multiple threads members who also access an object or object. Since each thread can have a copy of this variable, a thread variable may not be the latest in the process of implementation.
* Keyword volatile can be used to fix fields (member variables).
* Keywords, synchronized, can be used either as a fixation method or in the form of synchronized blocks.
* Through the class information, the monetorenter and monitorexit instructions are used for the realization of the synchronous block, which is done by ACC_SYNCHRONIZED on the method qualifier.
* In either way, the essence of the acquisition is the acquisition of an object's monitor, which is exclusive, i.e. only one thread can access at the same time a monitor protected by a synchronized object.
* Any object has its own monitor.
* Relationship between object, monitor, sync queue and thread execution

### 4.3.2 Wait and Notify
* The relevant method of waiting/notification, which is available to any Java object, is defined as the supercategory java.lang.Object.
* The waiting/notification mechanism refers to a wait() method used by one threadA for object O, while another threadB for object O's notify() or notifyAll() method, threadA returns from object O's water() method after receiving notification and then performs subsequent operations.

Details:
1. The use of wait(), notify() and notifyAll() requires the locking of the callee.
2. The thread status is changed from RUNNING to WAITING, with the current thread placed in the waiting queue of the object.
3. Notify() or notifyAll() method, wait thread Still won't return from water() and need to call notify() or notifyAll() thread After the locks are released, wait. thread It is only possible to return from the wait().
4. The notify() method moves a waiting thread in the waiting queue from the waiting queue to the synchronous queue, while the notifyAll() method moves all threads in the waiting queue to a synchronous queue with a moving thread state from WAITING to BLONKED.
5. The condition for returning from the water() method is the acquisition of the lock of the subject to be called.

### 4.3.3 A Wait and Notify Example
The waiting party is guided by the following principles:
   1. Get the lock on the object.
   2. If the conditions are not met, then the condition of the wait() method of calling the object is checked after notification.
   3. The corresponding logic is applied when the conditions are met.

The notifying party is guided by the following principles:
   1. Get the lock on the object.
   2. Change the conditions.
   3. Notify all threads waiting on object.

### 4.3.4 Piped I/O Streams
* Pipe input/output streams are used mainly for data transfer between thread, whereas the medium of transmission is memory.
* Four specific types of achievement: PipedOutputStream, PipedOutputStream; PipedReader; and PipedWriter, the first two bytes and the second two bytes.
* For Piped-type streams, binding is necessary, i.e., calling connect() method, and if the input/output stream is not bound, access to the stream will be thrown out of the ordinary.

### 4.3.5 Using Thread.join()
* If an threadA performs the thread.join() statement, it means that threadA waits for the thread thread to be terminated before returning from thread.jun()
* Each thread termination presupposes the termination of the front thread and each thread waits for the end of the front thread before returning from the join() method, which involves a waiting/notification mechanism.
* When thread terminates, the thread's own notifyAll() method is called and all threads waiting on the thread object are notified.

### 4.3.6 Using ThreadLocal
* ThreadLocal, or thread variable, is a storage structure of any object with a value of ThareadLocal. This structure is attached to thread, which means that a thread can search for a value bound to this thread based on a ThreadLocAL object.
* You can set a value by set(T) to obtain the original set value under the current thread method.
