---
layout:     post

title: "Asynchronous Programming in Rust"
description: "My notes on asynchronous I/O and programming models in Rust."
author: "Jade Xie"
date:         2022-07-07
published:    2022-07-07
tags:
     - Rust
     - Async

categories:   [ Tech ]
URL:          "2022/07/07/Rust-async/"
---

This chapter takes a bottom-up approach to asynchronous programming.

1. Asynchronous I/O Model
2. asynchronous programming Model:
   - Event-driven model
   - Futures
   - Generator with Pin
   - async/await
   - Async runtimes including async-std, Tokio, Bastion, and smol

## Asynchronous I/O Models

### Basic Concepts

- Synchronous and asynchronous describe how the caller receives a result. Think about boiling water.
  - A synchronous call returns once the result is ready. You stay by the kettle until the water boils.
  - An asynchronous call returns before the result is ready. You can go do something else while the water heats up.
- Blocking and nonblocking describe what happens to the waiting thread.
  - A blocking operation suspends the thread while it waits.
  - A nonblocking operation lets the thread keep running.

Blocking here refers to the behavior of system calls.

### I/O Models

```text
                                 +-+ 阻 塞 I/O (BIO)
                                 |
                                 +-+ 非 阻 塞 I/O (NIO)
                                 |
              +----+ 同 步 I/O +--+
              |                  |
              |                  +-+ I/O 多 路 复 用
              |                  |
              |                  +-+ 信 号 驱 动 I/O
I/O 模 型  +---+
              |
              |
              |                  +-+ Linux (AIO)
              |                  |         (io_uring)
              +----+ 异 步 I/O +--+
                                 |
                                 +-+ windows (IOCP)
```

### Synchronous Blocking I/O

```text
Application               kernel
+---------+            +-----------+  +---+
|         |   syscall  | no        |      |
|   Read  | +--------> | datagram  |      |
| recvfrom|            | ready     |      |
|         |            |    +      |      +-+ wait for
|         |            |    |      |      +-+ data
|         |            |    v      |      |
|         |            | datagram  |      |
|         |            | ready     |  +---+
|         |            |           |
|         |            | copy      |  +---+
|         |            | datagram  |      |
|process  |            |    +      |      +-+ copy data
|datagram |   return   |    |      |      +-+ from kernel to user
|         | <--------+ |    v      |      |
|         |            |  copy     |  +---+
|         |            |  complete |
+---------+            +-----------+
```

Enter two stages of operation:

1. process Waits for the kernel to get the data ready; this stage can be blocked or not blocked by setting up the socket properties.
   - Block: recvfrom block thread until the data is ready.
   - Unblocked: return an error immediately and rotate until the data are ready.
2. Copy data from the kernel buffer zone to the process buffer zone. (Always blocked)

Asynchronous I/O, recvfrom always returns immediately and both phases are completed by the kernel.

### I/O Multiplexing

IO multi-routing is a synchronized IO model that achieves a thread that can monitor multiple file handles.

The system that supports I/O multi-routing calls is simulating I/O, because copies of data are blocked. Self/epoll determines whether the data is ready, i.e., readable.

### Further Reading

I/O model and I/O call is not clear, See [Understand 5 IO models, block IO and non-block IO, sync IO and walk IO](https://cloud.tencent.com/developer/article/1684951).

First understand what IO is:

![image-20220815091311443](/img/2022-07-07-Rust-async/image-20220815091311443.png)

The output data to be entered are divided into two stages: user process space <--> kernel space, kernel <--> equipment space (disk, network, etc.).

1. Block IO models

   ![image-20220815091553220](/img/2022-07-07-Rust-async/image-20220815091553220.png)

   process After launching the IO system, process Blocked, transferred to kernel space for processing, complete IO processing and return. process. The operation is successful process Access to data.

2. Unblocked IO model

   ![image-20220815091819969](/img/2022-07-07-Rust-async/image-20220815091819969.png)

   process When the IO system is activated, if data are not available in the kernel buffer zone, it needs to be read in the IO equipment. process Returning an error without being blocked; process Once the IO system is activated, if data are available in the kernel, the kernel returns the data. process 。

3. IO reuse model

   ![image-20220815092054045](/img/2022-07-07-Rust-async/image-20220815092054045.png)

   Multiple processes IOs can be registered on a reuser, and then call the process on this selfact, so they monitor all registered IOs;

   If there is no readable data in the nuclear buffer zone that is not monitored by select, select’s call process will be blocked; and when any IO has available data in the buffer zone, sselect’s call will return;

   The latter calls process and then you can start reading IO again by yourself or by notifying another process (Registration process).

   select、poll、epoll

   * In Linux, IO reuses are mainly achieved through self-direction, Poll and Poll.
   * Select: Registered IOs, blocked scans, with no more IOs than FD_SIZE.
   * Poll: The principles are similar to those of Select, and there are no quantitative limits, but IOs have reduced the performance of large numbers of scanning lines.
   * Epoll: Event driven unblocked, map achieves kernel and user space transmission in large numbers, with kernel support after Linux 2.6.

4. Signal Drive IO Model

   ![image-20220815093027374](/img/2022-07-07-Rust-async/image-20220815093027374.png)

   When process initiates an IO operation, a signal processing function is registered to the kernel, and the process returns unblocked; a signal to process occurs when the kernel data is ready, process calls IO to read the data in the signal processing function.

   Characteristics: Reaction mechanisms, which are difficult to achieve and develop.

5. IO Model

   ![image-20220815093324750](/img/2022-07-07-Rust-async/image-20220815093324750.png)

   When process initiates an IO operation, process returns (without blocking), but cannot return the result; when the kernel has processed the entire IO, the process result is notified. If the IO operation is successful, the process directly gets the data.

Summary of the figure:

![img](/img/2022-07-07-Rust-async/rust_async_I:O_model.png)

## epoll

```text
                        +--------------------------------+     +-------------------------+
                        | epoll_ctl                      |     | epoll_wait              |
                        |                                |     |                         |
                        |                                |     |         +----+          |
                        |                 +---+          |     |         |    |          |
                        |                 |   |          |     |         |    |          |
                        |               +-+---+--+       |     |         +--+-+          |
                        |               |        |       |     |            |            |
                        |            +--++     +-++      |     |            |            |
epoll_create  +---->    |            |   |     |  |      |     |         +--+-+          |
                        |            +-+-+     +--+      +---->+         |    |          |
                        |              |                 |event|         |    |          |
                        |         +----+--+              |     |         +--+-+          |
                        |         |       |              |     |            |            |
                        |         ++      |              |     |            |            |
                        |        +--+   +-+-+            |     |         +--+-+          |
                        |        |  |   |   |            |     |         |    |          |
                        |        +--+   +---+            |     |         |    |          |
                        |                                |     |         +----+          |
                        |                    红 黑 树     |     |                 链 表    |
                        +--------------------------------+     +-------------------------+
```

- Epoll_create (int size): kernel produces an epoll case data structure and returns an epfd
- Epoll_ctl (int epfd, int op, infd, strull_event *event): Add the bug character to the red tree or remove it from the red tree or modify it.
- Epold_wait (int epfd, strull_event *events, int maxevents, not timeout): Blocking incidents awaiting registration, number of returns, and writing triggers into events arrays

Two trigger mechanisms:

- The buffer zone triggers reading and writing whenever data are available.
- nginx uses this method to avoid frequent reading and writing.

Question of surprise:

When multiple processes / thread The call to the Poll_waits when the kernel triggers a read-writing event, all processes / thread There's always a response, but there's only one. process / thread Liux 4.5, by introducing the EPOLLEXLUSIVE logo, ensures that there is only one incident at the time of its occurrence. thread They'll be awakened to avoid the sensational problems they hear.

### Further Reading

[Under Linux, I/O reuse with Poll.](https://www.cnblogs.com/lojunren/p/3856290.html)

select、poll、epoll

- In Linux, IO reuses are achieved mainly through self-element, Poll and Poll:
- Select: Registered IOs, blocked scans, with a maximum number of IOs listening to no more than FD_SIZE;
- Poll: The principle is similar to Select and there is no quantitative limit, but the performance of large numbers of IO scans is reduced;
- Epoll: Event driven unobstructed, map achieves a large number of kernel and user space messages, with kernel support after Linux 2.6.

Self's defect:

* Self estimate is wrong about one thing: when hundreds of thousands of combined connections exist, there may be only hundreds of active connections per millisecond, while the remaining hundreds of thousands of connections are inactive at that millisecond.
* In the Linux kernel, the FD_SET used by select is limited, i.e. there is an parameter in the kernel — FF_SETSIZE defines the number of sentences per FF_SET.
* The kernel achieves self-realization using the **Rotation** method, i.e. each test will run through the handles of all FF_SETs, and apparently the execution time of the serect function has a ratio to the number of PD_SET handles, that is, the greater the number of stats to be tested, the more time it takes.

Compared to the Self-Mechanism, Poll simply removes the maximum number of control document descriptive characters and does not fundamentally solve the problem of Self-Mechanic.

Epoll has used three sophisticated methods to achieve what is to be done in the self-direct approach:

1. New Poll Descriptor =poll_create()
2. Poll_ctl (enumerator, add or delete all connections to be monitored)
3. Active connection returned =poll_wait (poll description)

In comparison to select, a distinction is drawn between frequent and non-frequent calls. For example, poll_ctl is less frequently called, while poll_wait is very frequently called. At this point, the poll_wait is hardly involved, which is much more efficient than select, and it will not increase participation as co-opt links increase, leading to a decrease in the efficiency of kernel implementation.

 To understand Poll in depth, you need to first understand the three key elements of Poll: **Map, red and black trees, chains.**.

Poll is achieved through the same memory of the kernel as the user space mamp. Map maps both a physical memory address in the user space and an address in the kernel space to the same physical memory address (both in the user space as in the kerb space, and ultimately through the address map to the physical address), making the physical memory accessible to the kernel and the user and reducing data exchange between the user and kernel. The kernel has direct access to the Poll wires and is efficient.

[Red and black trees.](https://zh.m.wikipedia.org/zh/%E7%BA%A2%E9%BB%91%E6%A0%91) will store the socket that Epoll is listening to. The memory of the socket that is being monitored by Epoll above will necessarily have to have a data structure. Epoll will use the red tree to store all sockets, and when an socket (epoll_ctl) is added or deleted, it will be handled by the red tree, which itself has a better ability to insert and delete, and has an O (logN) complexity of time.

 Events added through the Poll_ctl function are placed within a certain node of the red tree, so repeated additions are useless. When an event is added, a key step is completed, i.e. the event will have a callback relationship with the corresponding device (netcard) driver, and this callback function will be called when the corresponding event occurs. The callback function is known in the kernel as: ep_poll_callback, **This echo function actually adds this event to the rdllist binary.**. In case of an incident, the incident is added to the two-way chain table. So when we call Poll_wait, it's very efficient to check whether there are registered events in the rdlist two-way chain. It is also necessary to copy the event that occurred into the user-state memory.

![img](/img/2022-07-07-Rust-async/rust_async_epoll.jpeg)

  Workstream for the Poll_wait:

1. Epolll_wait calls p_poll and hangs the current process when rdlist is empty (no readiness fd) until rdlist is not available until process is awakened.
2. A change in the fd status of the document (from unreadable to readable or from unwritten to write) results in a call on the corresponding fd return function, p_poll_callback().
3. Pep_poll_callback joins the rdlist with the corresponding fd against epitem, resulting in rdlist not empty, process awakened, and Poll_wait continues.
4. The ep_events_transfer functions to copy the epitem in the rdlist to txlist and to empty the rdlist.
5. The p_send_events function (critical) scans each epitem in txlist and calls its association fd-matched Poll method. At this point, the call to Poll was simply to get the newer ones on fd (preventing previous updates), and then send the acquired ones and the corresponding fds to the user space (encaptured in stuct epoll_event, returned from epoll_wait).  

Comparison of three I/O reuse models:

| System Call                               | select                                                       | poll                                                         | epoll                                                        |
| -------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Event setup                               | Users reset the three parameters each time they call through online modifications of the 3 parameters that are available for reading, writeable, and extravagant kernels that feed back into the readiness events. | All types of events are dealt with in a uniform manner and therefore only one set of event parameters is required. Users pass through Pollfd.events to enter events of interest, and kernel updates the events that are ready through pollfd.revents | kernels directly manage all events of interest to users through an event sheet. Therefore, every time you call Poll_wait, it is not necessary to repeat events of interest to the user. Parameters used by the Poll_wait system for feedback only on events that are ready |
| Time complexity of application indexing file description | O(n)                                                         | O(n)                                                         | O(1)                                                         |
| Maximum number of support file describeors                   | Usually with maximum value limit                                             | 65535                                                        | 65535                                                        |
| Working mode                               | LT                                                           | LT                                                           | Support ET-efficient mode                                               |
| kernel realization and working efficiency                     | Query to detect compliance, time complexity: O (n)                   | Query to detect compliance, time complexity: O (n)                   | Testing of readiness events using back-to-back, time complexity: O(1)                   |

## Asynchronous I/O with io_uring

Linux AIO did not achieve that ideal, so a new step I/O interface io_uring was introduced.

```text
+----+ Head  +---------+               +----------+ Head
|            |         |               |          |
|            |         |               |          |
|            +---------+               +----------+
|            |         |               |          |
|            |         |               |          |
|            +---------+               +----------+
|            |         |               |          |
|            |         |               |          |
|            +---------+               +----------+
|            |         |               |          |
|      Tail  +---------+               +----------+ Tail <--+
|        +--------------------------------------------+     |
|        | Kernel                                     |     |
|        |                                            |     |
|        |        +-------+              +-------+    |     |
|        |        |       |              |       |    |     |
+---------------> | SQ    |              |  CQ   | +--------+
         |        |       |              |       |    |
         |        +-------+              +-------+    |
         |                                            |
         +--------------------------------------------+
```

The io_uring interface works through two main data structures:

- Submit queue entry (sqe)
- Queue entry completed (cqe)

Examples of these structures are located between the core and the application. **Share Memory** Single-producer single-consumer ring buffer zone.

See :

* [How io_uring and eBPF Will Revolutionize Programming in Linux](https://thenewstack.io/how-io_uring-and-ebpf-will-revolutionize-programming-in-linux/)
* [A Universal I/O Abstraction for C++](https://cor3ntin.github.io/posts/iouring/#io_uring)

![image-20220815104458456](/img/2022-07-07-Rust-async/image-20220815104458456.png)

## Event-Driven Programming

Because of the complexity of processing I/O duplicate programming models, the following two models have been introduced to simplify programming.

- Reactor (reactive) mode, which corresponds to the sync I/O, passive event separation and distribution model. The service waits for the requested event to arrive, and then reacts by processing the event in an uninterrupted sync.
- Preactor (proposer) model, corresponding to a different step I/O, active event separation and distribution model. This design allows multiple tasks to be carried out together, thereby increasing throughput; and can perform time-consuming tasks (the tasks do not affect each other).

Reactor Model:

```text
                                                     +----------------+
req                                        Dispatch  |                |
+------+                                  +--------> | req handler    |
|      |                                  |          +----------------+
|      | +----+                           |
+------+      | event    +------------+   |
              |          |            |   |
              +--------> |  Service   |   |Dispatch  +----------------+
                         |  Handler   +------------> |                |
req          +---------> |            |   |          | req handler    |
+------+     |           +------------+   |          +----------------+
|      |     | event                      |
|      +----+                             |
+------+                                  | Dispatch +----------------+
                                          +--------->+                |
                                                     | req handler    |
                                                     +----------------+
```

Three ways to achieve it:

- Single thread mode. Accept(), read(), write() and connect() operations are the same thread.
- Worker thread pool mode. Non-I/O operations are assigned to thread pool processing
- Multiple threads mode. Main Reactor (master) is responsible for listening to the network, and subReactor (worker) reads and writes web data.

Read-write operation:

1. Apply registered reading and writing readiness events and associated event processor
2. Incident separator awaiting incident
3. When a read-and-writing-ready event occurs, the event separator calls the registered event processor
4. Event processor performs reading and writing operations

Participants:

1. Descriptor (handle): The resources provided by the operating system, identification socket etc.
2. Synchronizes the event multiple road separators. Starts the event cycle and waits for the event to occur. Encapsulates multiplexing functions such as self/poll/poll.
3. Event processor. Provides a callback function to describe the operation of an event associated with the application.
4. Specific event processor. Event processor interfaces are implemented. Use a description to identify events and the services provided by the program.
5. Reactor manager. The event processor's schedule core. Separates each event, schedule events manager, and calls for a specific function to handle an event.

### Further Reading

[Event-driven and its design mode](https://segmentfault.com/a/1190000022048085)

From an incident perspective, the basic structure of the event driver is composed of an event collector, an event sender and an event processor.

**Event Circle Realization**

Incident Circulator continues to accept requests from the client (Clint), which are forwarded by the Circulator to work thread (Worker) for the registration of certain types of events.

![image-20220815105703262](/img/2022-07-07-Rust-async/image-20220815105703262.png)

Depending on the manner in which it is achieved, there are two main design models for an event-based driver in the network programming: Reactor and Proactor.

**Reactor Mode Framework**

Using the Reactor model, several components are required: source of event, Reactor framework, event multi-routing mechanism and event handling program, starting with the overall framework of the Reactor models, followed by an individual description of each component.

1) Source of event: Linux is a document describer, Windows is Socket or Handle, which is referred to here as the "Holders " ; the program registers events of interest on the specified handle, such as the I/O event.

2) Incident Multiroad Re-use Mechanisms: The I/O Multiroad Re-entry Mechanism provided by the operating system, e.g., select and poll. The program first registers its handles of interest (source of event) and events on the Multiroad Re-Use Mechanism. When an incident arrives, the Multi-Range Re-Use Mechanism will notify that “the registered handle is in place and one or more handles are in place”. Upon notification of the program, the event can be dealt with without hindrance.

3) Reactor. is an interface for event management, where events are registered and cancelled using an internal multi-routing mechanism; and runs a cycle of events, which calls the callback function of a registered event when an event is "ready ".

4) The event management program provides a set of interfaces, each of which corresponds to a type of event, which is called by Reactor at the time of the corresponding event and is handled by the corresponding event. It usually binds a valid handle.

Following the Reactor model, what's the event control stream look like? See the sequences below.

![img](/img/2022-07-07-Rust-async/rust_async_reactor.webp)

Let's take reading and writing as examples of the specific Steps in Reactor:

1) Application registration for read-ready events and associated event processors;

2) (a) The event separator awaits the event;

3) When a read-ready event occurs, the event separator calls the event processor that registered the first step;

4) The event processor first performs the actual reading operation, then further processing according to the contents that are read.

Writing operations are similar to reading operations, except that the first step registered is a write-ready event.

**Proactor**

Let's look at the process of reading and writing in Proctor mode:

1) Application initializes an off-step reading operation and then registers the corresponding event processor, where the event processor does not focus on the read-ready event, but on the read-completed event, which is the key that distinguishes it from Reactor.

2) The event separator is waiting to read the operation to finish the event.

3) While the event separator is waiting for the reading to be completed, the operating system calls the core thread to complete the reading operation (the altruistic I/O is the operating system responsible for reading data to the buffer zone that is being passed on to the application for the application) and puts the read into the cache that the user is passing on. This is also the point that is different from Reactor.

4) After the event separator is captured to read the completed event, activate the event processor for application registration, which directly reads the data from the cache without the need for actual reading.

Proctor writes and reads operations, except that the event of interest is written to the completed event.

As can be seen above, the main difference between the Reactor and Proctor models is who does the real reading and writing operation, which requires the application to read or write the data itself, and the Proctor model, which does not require a physical reading and writing process, is simply to read or write from the cache, and the operating system will read the cache or write to the real I/O device.

## Working with epoll

See [rust-epoll-example](https://github.com/zupzup/rust-epoll-example/blob/main/src/main.rs).

## Implementing a Reactor

See [rust-reactore-executor-example](https://github.com/zupzup/rust-reactor-executor-example).

## Working with MiniMio

Poll only supports use under the Linux system, while [minimio](https://github.com/cfsamson/examples-minimio) achieves cross-platform.

The commands of each platform are taken out. Selector, for example, has abstracted, and each platform is actually different.

```rust
#[cfg(target_os = "windows")]
mod windows;
#[cfg(target_os = "windows")]
pub use windows::{Event, Registrator, Selector, TcpStream};

#[cfg(target_os = "macos")]
mod macos;
#[cfg(target_os = "macos")]
pub use macos::{Event, Registrator, Selector, TcpStream};

#[cfg(target_os = "linux")]
mod linux;
#[cfg(target_os = "linux")]
pub use linux::{Event, Registrator, Selector, TcpStream};
```

The structure that crosses the platform is abstracted in lib.rs.

```rust
#[derive(Debug)]
pub struct Poll {
    registry: Registry,
    is_poll_dead: Arc<AtomicBool>,
}
```

Poll has a rotational method.

```rust
pub fn poll(&mut self, events: &mut Events, timeout_ms: Option<i32>) -> io::Result<usize>{
  // ...
}
```

## Working with Mio

Multiroad reuse in production environment using cross-platform code [mio](https://github.com/tokio-rs/mio).

The [Poll](https://docs.rs/mio/0.8.4/mio/struct.Poll.html) structure is abstracted.

```rust
pub struct Poll {
    registry: Registry,
}
```

The design mode is used here - the look mode, and the knowledge about the look mode is found in [Here.](https://www.runoob.com/design-pattern/facade-pattern.html).

Facade Patterson hides the complexity of the system and provides the client with an interface that the client can access to the system. This type of design model is structured in a way that adds an interface to the existing system to hide the complexity of the systems.

The model involves a single category, which provides simplified methods for client requests and commissioning calls for existing system-type methods.

## Asynchronous Programming Models

Let's start with the overall conceptual framework for the asynchronous programming model, without going into the details.

**What are the characteristics of Rust's offering in parallel with other languages?**

1. Rust language provides only a zero-cost asynchronous programming abstract, instead of an inline running time.
2. Based on what Generator achieves, Future provides async/await glucose. The essence is a state machine.

Views images of README compared to other programming languages.

![node](/img/2022-07-07-Rust-async/node_async.png)

![go](/img/2022-07-07-Rust-async/go_async.png)

![rust](/img/2022-07-07-Rust-async/rust_async_01.png)

![rustasync](/img/2022-07-07-Rust-async/async_01.png)

**Why do you need a walk?**

1. The pursuit of extreme performance.
2. The quest for programming experience.

**asynchronous programming Model development phase:**

1. Callback
2. Promise/Future
3. async/await

You can view the back-to-hell example of the project README.

![callback_hell](/img/2022-07-07-Rust-async/callback-hell.gif)

```text
A
+------+
|      |
|      |
|      +-------------------+
|      |                   |
|      |                   |
|      |                  Bv
+------+                +-----+
|      |                |     |
|      |                | do1 |
|      |                |     |
|      |                +-----+
|      |                |     |
|      |                | do2 |
|      |                +-+---+
|      |                  |
|      |                  |
| A    |                  |
+------+                  |
|      |                  |
|      |                  |
|      |                  |
|      | <----------------+
|      |
|      |
|      |
+------+
```

Early Rust by step:

```rust
let future = id_rpc(&my_server).and_then(|id| {
    get_row(id)
}).map(|row| {
    json::encode(row)
}).and_then(|encoded| {
    write_string(my_socket, encoded)
});
```

This way there's a lot of embedded Future, and it's a bad development experience.

After introducing async/await:

```rust
let id = id_rpc(&my_server).await;
let row = get_row(id).await;
let encoded = json::encode(row);
write_string(my_socket, encoded).await;
```

It's got the same experience as the synchronous code.

**The mission can be seen as a green thread.**

View README related icons

![process](/img/2022-07-07-Rust-async/process_thread_coroutine.png)

![process](/img/2022-07-07-Rust-async/swap_problem.jpg)

It can be said that the act of a different mission is to mimic thread in abstraction.

1. thread In process, the walker is in thread.
2. thread can be rotated by dispatch (Linux default grab), or a walker can be moved (cooperative rather than grab). The difference is that the walker is only user-like and there is no thread context switch cost.
3. thread Context information is available and context information is available for the walker task.
4. thread is capable of communication, as well as between different missions.
5. There is competition between thread and between different tasks.

The whole asynchronous programming concept, including the hiccup syntax, is based on the abstraction of how this "green thread" is built.

What's [Green thread](https://zh.m.wikipedia.org/zh-hans/%E7%BB%BF%E8%89%B2%E7%BA%BF%E7%A8%8B)?

> In the design of the computer program, **Green thread** It's a way to make a living. [Operating environment](https://zh.m.wikipedia.org/wiki/运行时系统) or [Virtual machine](https://zh.m.wikipedia.org/wiki/虛擬機器) Scheduled, not by local bottom operating systems thread Green. thread Simulations were achieved more than once without relying on bottom system functionality. thread ♪ THE RUN, THIS ♪ thread They can be deployed in user space rather than in kernel space, so they can be uninvited. thread Work in a supportive environment.

## Future and futures-rs

[Future](https://doc.rust-lang.org/std/future/index.html): Arcular calculations are provided.

Future trait：

```rust
pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

The Poll method is important, trying to get a final value for the future. If the final value is not ready, it will not be blocked.

[task](https://doc.rust-lang.org/std/task/index.html): Understandable to create green thread.

What matters is Enum [std](https://doc.rust-lang.org/std/index.html) [task](https://doc.rust-lang.org/std/task/index.html) [Poll](https://doc.rust-lang.org/std/task/enum.Poll.html#)

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

[futures-rs](https://github.com/rust-lang/futures-rs): Future has been extended.

## Writing an Async Echo Service

What's [File Description](https://zh.m.wikipedia.org/zh-hans/%E6%96%87%E4%BB%B6%E6%8F%8F%E8%BF%B0%E7%AC%A6)?

> **File Description** (File descriptor) is a term in computer science and is an abstract concept used to describe references to [Documentation](https://zh.m.wikipedia.org/wiki/文件).
>
> The file description is a non-negative integer in form. In fact, it is an index value pointing to [Core](https://zh.m.wikipedia.org/wiki/内核) ♪ For every single one ♪ [Process](https://zh.m.wikipedia.org/wiki/进程) Maintained process Opens the file log. kernel when the program opens an existing file or creates a new file process Returns a file description. In [Program design](https://zh.m.wikipedia.org/wiki/程序设计), some of the lower-level programming often revolves around the document descriptor. However, the concept of the document descriptors is often applied only [UNIX](https://zh.m.wikipedia.org/wiki/UNIX) 、 [Linux](https://zh.m.wikipedia.org/wiki/Linux) Such an operating system.

See [async-echo-server](https://github.com/ZhangHanDong/inviting-rust/tree/master/async-echo-server) for code.

Flowchart:

![image-20220816104218814](/img/2022-07-07-Rust-async/image-20220816104218814.png)

First look at the structure of the document:

* main
* epoll
* tcp_listener
* executor
* reactor
* util

tcp_listener:

![image-20220816104414073](/img/2022-07-07-Rust-async/image-20220816104414073.png)

This is mainly the result of several different steps, namely, AccpectFuture, ReadFuture, WriterFuture.

Poll: Cover of Linux under Poll.

![image-20220816104808295](/img/2022-07-07-Rust-async/image-20220816104808295.png)

The main thing is to call the system, but what matters is that the three approaches of Poll are Poll_create, Poll_ctl, and Poll_wait.

Execurator: Executor, how to move these green threads and how to carry out the mission.

![image-20220816105016908](/img/2022-07-07-Rust-async/image-20220816105016908.png)

Reactor: Add the event, detect the event and wake it up, let the implementer execute it.

![image-20220816105146577](/img/2022-07-07-Rust-async/image-20220816105146577.png)

## The Async Task Model

Retrospect Rust StepTsk Model

```text
    +------------------------------------------------------------------+
    |                                                                  |
    |    +--------------------------------------------------------+    |
    |    |                                                        |    |
    |    |   +-------------------------------------------------+  |    |
    |    |   |-------------+ +----------+ +--------------+     |  |    |
    |    |   || futureobj  | | futureobj| |  futureobj   |     |  |    |
    |    |   +-------------+ +----------+ +--------------+     |  |    |
    |    |   | 协 程  task                                      |  |    |
    |    |   +-------------------------------------------------+  |    |
    |    |                                                        |    |
    |    | 线 程                                                   |    |
    |    +--------------------------------------------------------+    |
    |                                                                  |
    |                                                                  |
    |    +--------------------------------------------------------+    |
    |    |  +--------------------------------------------------+  |    |
    |    |  |                                                  |  |    |
    |    |  |   +------------+ +-------------------------------+  |    |
    |    |  |   | futureobj  | |  futureobj      || futureobj ||  |    |
    |    |  |   +------------+ +-------------------------------+  |    |
    |    |  |  协 程 task                                      |  |    |
    |    |  +--------------------------------------------------+  |    |
    |    | 线 程                                                   |    |
    |    +--------------------------------------------------------+    |
    |                                                                  |
    | 进  程                                                            |
    +------------------------------------------------------------------+
```

What's [Coroutine](https://zh.m.wikipedia.org/zh-hans/%E5%8D%8F%E7%A8%8B)?

> **Coroutine** (English: Coroutine) is part of a computer program. [Collaborative multitask](https://zh.m.wikipedia.org/wiki/协作式多任务) It's... [Subroutine](https://zh.m.wikipedia.org/wiki/子例程) If you want, you will be allowed to hang up and resume your execution. coroutine It is more general and flexible, but in practice it is used as widely as there is no subroutine. coroutine More suitable for achieving familiar components, e.g. [Collaborative multitask](https://zh.m.wikipedia.org/wiki/协作式多任务) 、 [Unusual treatment](https://zh.m.wikipedia.org/wiki/异常处理) 、 [Event Cycle](https://zh.m.wikipedia.org/wiki/事件循环) 、 [Organisation](https://zh.m.wikipedia.org/wiki/迭代器) 、 [Infinite List](https://zh.m.wikipedia.org/wiki/惰性求值) and [Pipes](https://zh.m.wikipedia.org/wiki/管道_(软件)) 。

Comparison with thread

> coroutine It's very similar. [Thread](https://zh.m.wikipedia.org/wiki/线程) But... coroutine Yes. [Collaborative](https://zh.m.wikipedia.org/wiki/协作式多任务) multitasking, and thread Typically. [Robbing.](https://zh.m.wikipedia.org/wiki/抢占式多任务) [Multi-task](https://zh.m.wikipedia.org/wiki/多任务) Yes. That means... coroutine Provision [Symptoms](https://zh.m.wikipedia.org/wiki/并发性) Not [Parallelity](https://zh.m.wikipedia.org/wiki/并行计算) 。 coroutine More than thread The advantage is that they can be used. [Hard in real time.](https://zh.m.wikipedia.org/wiki/实时计算) ♪ In the middle of the night ♪ coroutine Between [Switch](https://zh.m.wikipedia.org/wiki/上下文切换) There's no need to involve anything. [System Call](https://zh.m.wikipedia.org/wiki/系统调用) Or anything. [Block.](https://zh.m.wikipedia.org/wiki/阻塞_(计算)) No need to guard here. [Key sectors](https://zh.m.wikipedia.org/wiki/关键区段) I'm not sure if I'm going to be able to do that. [Cross-lock.](https://zh.m.wikipedia.org/wiki/互斥锁) 、 semaphore Wait, and don't need support from the operating system. It's possible to use a grab schedule in a way that is transparent to the call code. thread Achieved coroutine, but certain benefits are lost (especially the suitability of hard real-time operations and relatively cheap trade-offs).
>
> A lightweight [thread](https://zh.m.wikipedia.org/wiki/线程) using [cooperative](https://zh.m.wikipedia.org/wiki/协作式多任务) multitasking is closely related to a coroutine. A coroutine is a language-level [control flow](https://zh.m.wikipedia.org/wiki/控制流) construct, while a thread is a system-level construct. The relationship can be viewed in either direction. Threads can be implemented with coroutines [6](https://zh.m.wikipedia.org/zh-hans/协程#cite_note-flounder-6), or they can provide a foundation for coroutines [7](https://zh.m.wikipedia.org/zh-hans/协程#cite_note-msdn-wrap-7).

1. Understands "leaf-futures vs. Non-leaf-fuutes" (async/await)
   * Leaf futures: Like AccpectFuture, ReadFuture, WriterFuture, dealing with Reactor, compared to the bottom.
   * Non-leaf futures: achieved with async or wait, at the operational level.
2. Waker:

> When the source of the event is registered that Future will wait on an event, it must store a wake-up call so that it can be called later so that the wake-up call can start the awakening phase. In order to introduce complication, it is important to be able to wait for multiple events at the same time, so that the wakeer cannot be the sole source of a single event.

- Struct [std](https://doc.rust-lang.org/std/index.html)::[task](https://doc.rust-lang.org/std/task/index.html)::[Waker](https://doc.rust-lang.org/std/task/struct.Waker.html#)

  ```rust
  #[repr(transparent)]
  #[stable(feature = "futures_api", since = "1.36.0")]
  pub struct Waker {
      waker: RawWaker,
  }
  ```

  Waker can wake up a task by notifying the implementer.

  Waker achieved some tripit.

  ```rust
  #[stable(feature = "futures_api", since = "1.36.0")]
  impl Unpin for Waker {}
  #[stable(feature = "futures_api", since = "1.36.0")]
  unsafe impl Send for Waker {}
  #[stable(feature = "futures_api", since = "1.36.0")]
  unsafe impl Sync for Waker {}
  ```

  ```rust
  #[derive(PartialEq, Debug)]
  #[stable(feature = "futures_api", since = "1.36.0")]
  pub struct RawWaker {
      /// A data pointer, which can be used to store arbitrary data as required
      /// by the executor. This could be e.g. a type-erased pointer to an `Arc`
      /// that is associated with the task.
      /// The value of this field gets passed to all functions that are part of
      /// the vtable as the first parameter.
      data: *const (),
      /// Virtual function pointer table that customizes the behavior of this waker.
      vtable: &'static RawWakerVTable,
  }
  ```

  Rawwaker here has two elements, a data to save the context, and a vtable is a false watch.

3. Understand side-off (waker side-off and pol)

Futures-rs:

- [Future](https://doc.rust-lang.org/std/future/index.html) and [task](https://doc.rust-lang.org/std/task/index.html)
- [futures-rs](https://github.com/rust-lang/futures-rs)
- [futures-lite](https://github.com/smol-rs/futures-lite)

## Behind async and await

### History

Three ways to deal with the event:

- Callback
- Promise/Future
- async/await

Async/await is the best way to experience it now, Rust is not easy to support.

### The async/await Syntax

See : [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/01_getting_started/01_chapter.html)

Two uses for `async`: `async fn ` function and `async {}` block.

```rust
// async 函数，真正会返回 `Future<Output = u8>`，而不是表面看上去的 `u8`
async fn foo() -> u8 { 5 }

// async 块用法，返回 `impl Future<Output = u8>`
fn bar() -> impl Future<Output = u8> {
    // 这里 `async` 块返回  `impl Future<Output = u8>`
    async {
        let x: u8 = foo().await;
        x + 5
    }
}
```

`await` will suspend the performance of the current function until the implementer ends Future. This provides an opportunity for other Future tasks to calculate.

## Generators

Future bottom realization depends on the generator. `async/await` corresponds to the bottom generator `resume/yield`.

```rust
#![feature(generators, generator_trait)]
use std::ops::Generator;
use std::pin::Pin;

fn main() {
    let mut gen = || {
        yield 1;
        yield 2;
        yield 3;
        return 4;
    };
    // for _ in 0..4 {
    //     // 为了给嵌入式支持异步，多传入了一个空的unit给resume方法
    //     let c = Pin::new(&mut gen).resume(());
    //     println!("{:?}", c);
    // }


    let c = Pin::new(&mut gen).resume(());
    println!("{:?}", c);
    let c = Pin::new(&mut gen).resume(());
    println!("{:?}", c);
    let c = Pin::new(&mut gen).resume(());
    println!("{:?}", c);
    let c = Pin::new(&mut gen).resume(());
    println!("{:?}", c);
}
```

Generate equivalent code:

```rust
#![allow(unused)]
#![feature(generators, generator_trait)]
use std::ops::{Generator, GeneratorState};
use std::pin::Pin;

enum __Gen {
    // (0) 初始状态
    Start,
    // (1) resume方法执行以后
    State1(State1),
    // (2) resume方法执行以后
    State2(State2),
    // (3) resume方法执行以后
    State3(State3),
    // (4) resume方法执行以后，正好完成
    Done
}


struct State1 { x: u64 }
struct State2 { x: u64 }
struct State3 { x: u64 }

impl Generator for __Gen {
    type Yield = u64;
    type Return = u64;

    fn resume(self: Pin<&mut Self>, _: ()) -> GeneratorState<u64, u64> {
        let mut_ref = self.get_mut();
        match std::mem::replace(mut_ref, __Gen::Done) {
            __Gen::Start => {
                *mut_ref = __Gen::State1(State1{x: 1});
                GeneratorState::Yielded(1)
            }
            __Gen::State1(State1{x: 1}) => {
                *mut_ref  = __Gen::State2(State2{x: 2});
                GeneratorState::Yielded(2)
        }
            __Gen::State2(State2{x: 2}) => {
                *mut_ref = __Gen::State3(State3{x: 3});
                GeneratorState::Yielded(3)
            }
            __Gen::State3(State3{x: 3}) => {
                *mut_ref  = __Gen::Done;
                GeneratorState::Complete(4)
            }
            _ => {
                panic!("generator resumed after completion")
            }
        }
    }
}

fn main(){
    let mut gen = {
        __Gen::Start
    };

    for _ in 0..4 {
        println!("{:?}", unsafe{ Pin::new(&mut gen).resume(())});
    }
}
```

Generator basic use:

```rust
#![allow(unused)]
#![feature(generators, generator_trait)]
use std::pin::Pin;

use std::ops::Generator;

pub fn up_to(limit: u64) -> impl Generator<Yield = u64, Return = u64> {
    move || {
        for x in 0..limit {
            yield x;
        }
        return limit;
    }
}
fn main(){
    let a = 10;
    let mut b = up_to(a);
    unsafe {
        for _ in 0..=10{
            let c = Pin::new(&mut b).resume(());
            println!("{:?}", c);
        }
    }
}
```

The generator becomes an iterative:

```rust
#![allow(unused)]
#![feature(generators, generator_trait)]
use std::pin::Pin;

use std::ops::{Generator, GeneratorState};

pub fn up_to() -> impl Generator<Yield = u64, Return = ()> {
    move || {
        let mut x = 0;
        loop {
            x += 1;
            yield x;
        }
        return ();
    }
}
fn main(){
    let mut gen = up_to();
    unsafe {
    for _ in 0..10{
        match Pin::new(&mut gen).resume(()) {
            GeneratorState::Yielded(i) => println!("{:?}", i),
            _ => println!("Completed"),
        }
    }
    }
}
```

Generating:

```rust
#![allow(unused)]
#![feature(generators, generator_trait)]

use std::ops::{Generator, GeneratorState};
use std::pin::Pin;

pub fn up_to(limit: u64) -> impl Generator<Yield = (), Return = Result<u64, ()>> {
    move || {
        for x in 0..limit {
            yield ();
        }
        return Ok(limit);
    }
}
fn main(){
    let limit = 2;
    let mut gen = up_to(limit);
    unsafe {
    for i in 0..=limit{
        match Pin::new(&mut gen).resume(()) {
            GeneratorState::Yielded(v) => println!("resume {:?} : Pending", i),
            GeneratorState::Complete(v) => println!("resume {:?} : Ready", i),
        }
    }
    }
}
```

Within the standard library Future, it can be converted from Generator to Future.

```rust
#[lang = "from_generator"]
#[doc(hidden)]
#[unstable(feature = "gen_future", issue = "50547")]
#[rustc_const_unstable(feature = "gen_future", issue = "50547")]
#[inline]
pub const fn from_generator<T>(gen: T) -> impl Future<Output = T::Return>
where
    T: Generator<ResumeTy, Yield = ()>,
{
    #[rustc_diagnostic_item = "gen_future"]
    struct GenFuture<T: Generator<ResumeTy, Yield = ()>>(T);

    // We rely on the fact that async/await futures are immovable in order to create
    // self-referential borrows in the underlying generator.
    impl<T: Generator<ResumeTy, Yield = ()>> !Unpin for GenFuture<T> {}

    impl<T: Generator<ResumeTy, Yield = ()>> Future for GenFuture<T> {
        type Output = T::Return;
        fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
            // SAFETY: Safe because we're !Unpin + !Drop, and this is just a field projection.
            let gen = unsafe { Pin::map_unchecked_mut(self, |s| &mut s.0) };

            // Resume the generator, turning the `&mut Context` into a `NonNull` raw pointer. The
            // `.await` lowering will safely cast that back to a `&mut Context`.
            match gen.resume(ResumeTy(NonNull::from(cx).cast::<Context<'static>>())) {
                GeneratorState::Yielded(()) => Poll::Pending,
                GeneratorState::Complete(x) => Poll::Ready(x),
            }
        }
    }

    GenFuture(gen)
}
```

## Async in no_std Environments

* [futures-micro](https://github.com/irrustible/futures-micro) Minimum realization for futures
* [embassy](https://github.com/embassy-rs/embassy) Embedded Ecology
* [executor for no-std](https://github.com/richardanaya/executor) no-std implementer available on embedded and WebAssembly

## Implementing an Async Cache

See [retainer](https://github.com/ChaosStudyGroup/retainer) for code.

Here's to analyze the code structure, starting with the entry.rs.

Cache entry structure:

```rust
#[derive(Debug)]
pub struct CacheEntry<V> {
    pub(crate) value: V,
    pub(crate) expiration: Option<CacheExpiration>,
}
```

There is a corresponding value of value and expiry time, and here the expiry time is an option because some may not have expired.

CacheExpiration：

```rust
#[derive(Debug)]
pub struct CacheExpiration {
    instant: Instant,
}
```

Represents the expiry time in the cache, where an Instant is packaged to facilitate the realization of some methods.

```rust
#[derive(Debug)]
pub struct CacheEntryReadGuard<'a, V> {
    pub(crate) entry: *const CacheEntry<V>,
    pub(crate) marker: PhantomData<&'a CacheEntry<V>>,
}
```

A reading protection for the reference to the bottom cache structure. When using the lock, the structure returns a reference pointing to the internal cache intestries, which is a pointer. Meanwhile, CacheEntry ReadGuard achieves Send and Sync.

```rust
// Stores a raw pointer to `T`, so if `T` is `Sync`, the lock guard over `T` is `Send`.
unsafe impl<V> Send for CacheEntryReadGuard<'_, V> where V: Sized + Sync {}
unsafe impl<V> Sync for CacheEntryReadGuard<'_, V> where V: Sized + Send + Sync {}
```

cache.rs

Cache structure:

```rust
pub struct Cache<K, V> {
    store: RwLock<BTreeMap<K, CacheEntry<V>>>,
    label: String,
}
```

Watch if there is an expired cache:

```rust
pub async fn monitor(&self, sample: usize, threshold: f64, frequency: Duration) {
  let mut interval = Interval::platform_new(frequency);
  loop {
    interval.as_mut().await;
    self.purge(sample, threshold).await;
  }
}
```

You can see that the purge function eventually achieves a different step cleanup.

Here's how Redis' cache expired:

* Inertity deletes. When you search for a key, delete it when it expires.
* Regularly delete. Every other time, randomly select a certain number of keys to see if the cache exists, and if a threshold of 20 per cent, for example, is reached, delete it, or if it is not reached, delete it.

See [Redis Cache Summary: Phase-out Mechanisms, Cache Avalanches, Unsatisfactory Data...](https://segmentfault.com/a/1190000039020626) for the Redis cache.

## The Async Runtime Ecosystem

* Tokio and rust walk standards are somewhat different, mature.
* Async-std allows developers to write a walk-in to the standard library.
* smol lightweight, more generic
* glommio production level application
* high-available distribution error tolerance framework

## The smol Runtime

Look at the cargo.toml in the smol.

```toml
[dependencies]
async-channel = "1.4.2"
async-executor = "1.3.0"
async-fs = "1.3.0"
async-io = "1.1.2"
async-lock = "2.3.0"
async-net = "1.4.3"
async-process = "1.0.0"
blocking = "1.0.0"
futures-lite = "1.11.0"
once_cell = "1.4.1"
```

Smol has integrated these components, which can also be used separately.

### [smol Documentation](https://docs.rs/smol/latest/smol/)

[Modules](https://docs.rs/smol/latest/smol/#modules)

| Name                                                         | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [channel](https://docs.rs/smol/latest/smol/channel/index.html) | An async multi-producer multi-consumer channel.              |
| [fs](https://docs.rs/smol/latest/smol/fs/index.html)         | Async filesystem primitives.                                 |
| [future](https://docs.rs/smol/latest/smol/future/index.html) | Combinators for the [`Future`](https://docs.rs/smol/latest/smol/prelude/trait.Future.html) trait. |
| [io](https://docs.rs/smol/latest/smol/io/index.html)         | Tools and combinators for I/O.                               |
| [lock](https://docs.rs/smol/latest/smol/lock/index.html)     | Async synchronization primitives.                            |
| [net](https://docs.rs/smol/latest/smol/net/index.html)       | Async networking primitives for TCP/UDP/Unix communication.  |
| [prelude](https://docs.rs/smol/latest/smol/prelude/index.html) | Traits [`Future`](https://docs.rs/smol/latest/smol/prelude/trait.Future.html), [`Stream`](https://docs.rs/smol/latest/smol/stream/trait.Stream.html), [`AsyncRead`](https://docs.rs/smol/latest/smol/prelude/trait.AsyncRead.html), [`AsyncWrite`](https://docs.rs/smol/latest/smol/prelude/trait.AsyncWrite.html), [`AsyncBufRead`](https://docs.rs/smol/latest/smol/prelude/trait.AsyncBufRead.html), [`AsyncSeek`](https://docs.rs/smol/latest/smol/prelude/trait.AsyncSeek.html), and their extensions. |
| [process](https://docs.rs/smol/latest/smol/process/index.html) | Async interface for working with processes.                  |
| [stream](https://docs.rs/smol/latest/smol/stream/index.html) | Combinators for the [`Stream`](https://docs.rs/smol/latest/smol/stream/trait.Stream.html) trait. |

[Structs](https://docs.rs/smol/latest/smol/#structs)

| Name                                                         | Description                                                  |
| :----------------------------------------------------------- | ------------------------------------------------------------ |
| [Async](https://docs.rs/smol/latest/smol/struct.Async.html)  | Async adapter for I/O types. |
| [Executor](https://docs.rs/smol/latest/smol/struct.Executor.html) | An async implementer.                              |
| [LocalExecutor](https://docs.rs/smol/latest/smol/struct.LocalExecutor.html) | A new-local expert. thread Executor.                      |
| [Task](https://docs.rs/smol/latest/smol/struct.Task.html)    | A spawned task.                                       |
| [Timer](https://docs.rs/smol/latest/smol/struct.Timer.html)  | A future that expires at a point in time.                    |
| [Unblock](https://docs.rs/smol/latest/smol/struct.Unblock.html) | Runs blocking I/O on a thread pool.                          |

### Inside smol

src/spawn.rs

```rust
use once_cell::sync::Lazy;

/// 将异步任务加入到 task 中，交给 Global 执行器
pub fn spawn<T: Send + 'static>(future: impl Future<Output = T> + Send + 'static) -> Task<T> {
    static GLOBAL: Lazy<Executor<'_>> = Lazy::new(|| {
        let num_threads = {
            // Parse SMOL_THREADS or default to 1.
            std::env::var("SMOL_THREADS")
                .ok()
                .and_then(|s| s.parse().ok())
                .unwrap_or(1)
        };

        for n in 1..=num_threads {
            thread::Builder::new()
                .name(format!("smol-{}", n))
                .spawn(|| loop {
                    // catch_unwind 方法
                    // 可以捕获栈展开，运行panic线程存活并继续运行。使用标准库中的std::panic::catch_unwind()函数。
                    catch_unwind(|| block_on(GLOBAL.run(future::pending::<()>()))).ok();
                })
                .expect("cannot spawn executor thread");
        }

        Executor::new()
    });

    GLOBAL.spawn(future)
}
```



### Chat Application Examples
#### chat-server
_Other Organiser

```rust
/// An event on the chat server.
enum Event {
    /// A client has joined.
    Join(SocketAddr, Arc<Async<TcpStream>>),

    /// A client has left.
    Leave(SocketAddr),

    /// A client sent a message.
    Message(SocketAddr, String),
}
```

Distribution of events to client:

```rust
/// Dispatches events to clients.
async fn dispatch(receiver: Receiver<Event>) -> io::Result<()> {
    // Currently active clients.
    let mut map = HashMap::<SocketAddr, Arc<Async<TcpStream>>>::new();

    // Receive incoming events.
    while let Ok(event) = receiver.recv().await {
        // Process the event and format a message to send to clients.
        let output = match event {
            Event::Join(addr, stream) => {
                map.insert(addr, stream);
                format!("{} has joined\n", addr)
            }
            Event::Leave(addr) => {
                map.remove(&addr);
                format!("{} has left\n", addr)
            }
            Event::Message(addr, msg) => format!("{} says: {}\n", addr, msg),
        };

        // Display the event in the server process.
        print!("{}", output);

        // Send the event to all active clients.
        for stream in map.values_mut() {
            // Ignore errors because the client might disconnect at any point.
            stream.write_all(output.as_bytes()).await.ok();
        }
    }
    Ok(())
}
```

Servicemain function:
```rust
fn main() -> io::Result<()> {
    smol::block_on(async {
        // Create a listener for incoming client connections.
        let listener = Async::<TcpListener>::bind(([127, 0, 0, 1], 6000))?;

        // Intro messages.
        println!("Listening on {}", listener.get_ref().local_addr()?);
        println!("Start a chat client now!\n");

        // Spawn a background task that dispatches events to clients.
        // 通过 channel 实现消息传递
        let (sender, receiver) = bounded(100);
        // detach 函数
        // 分离任务，让它在后台运行
        smol::spawn(dispatch(receiver)).detach();

        loop {
            // Accept the next connection.
            let (stream, addr) = listener.accept().await?;
            let client = Arc::new(stream);
            let sender = sender.clone();

            // Spawn a background task reading messages from the client.
            smol::spawn(async move {
                // Client starts with a `Join` event.
                sender.send(Event::Join(addr, client.clone())).await.ok();

                // Read messages from the client and ignore I/O errors when the client quits.
                read_messages(sender.clone(), client).await.ok();

                // Client ends with a `Leave` event.
                sender.send(Event::Leave(addr)).await.ok();
            })
            .detach();
        }
    })
}
```

#### chat-client
```rust
fn main() -> io::Result<()> {
    smol::block_on(async {
        // Connect to the server and create async stdin and stdout.
        let stream = Async::<TcpStream>::connect(([127, 0, 0, 1], 6000)).await?;
        let stdin = Unblock::new(std::io::stdin());
        let mut stdout = Unblock::new(std::io::stdout());

        // Intro messages.
        println!("Connected to {}", stream.get_ref().peer_addr()?);
        println!("My nickname: {}", stream.get_ref().local_addr()?);
        println!("Type a message and hit enter!\n");

        let reader = &stream;
        let mut writer = &stream;

        // Wait until the standard input is closed or the connection is closed.
        future::race(
            async {
                let res = io::copy(stdin, &mut writer).await;
                println!("Quit!");
                res
            },
            async {
                let res = io::copy(reader, &mut stdout).await;
                println!("Server disconnected!");
                res
            },
        )
        .await?;

        Ok(())
    })
}
```

### futures_lite
Document: Light version of [futures_lite](https://docs.rs/futures-lite/latest/futures_lite/), Futures library.

[Modules](https://docs.rs/futures-lite/latest/futures_lite/#modules)

| Name                                                         | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [future](https://docs.rs/futures-lite/latest/futures_lite/future/index.html) | Combinators for the [`Future`](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html) trait. |
| [io](https://docs.rs/futures-lite/latest/futures_lite/io/index.html) | Tools and combinators for I/O.                               |
| [prelude](https://docs.rs/futures-lite/latest/futures_lite/prelude/index.html) | Traits [`Future`](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html), [`Stream`](https://docs.rs/futures-core/0.3.15/futures_core/stream/trait.Stream.html), [`AsyncRead`](https://docs.rs/futures-io/0.3.15/futures_io/if_std/trait.AsyncRead.html), [`AsyncWrite`](https://docs.rs/futures-io/0.3.15/futures_io/if_std/trait.AsyncWrite.html), [`AsyncBufRead`](https://docs.rs/futures-io/0.3.15/futures_io/if_std/trait.AsyncBufRead.html), [`AsyncSeek`](https://docs.rs/futures-io/0.3.15/futures_io/if_std/trait.AsyncSeek.html), and their extensions. |
| [stream](https://docs.rs/futures-lite/latest/futures_lite/stream/index.html) | Combinators for the [`Stream`](https://docs.rs/futures-core/0.3.15/futures_core/stream/trait.Stream.html) trait. |

These four modules are the main ones.

### async_io
Document: [async_io](https://docs.rs/async-io/latest/async_io/)

Two structures are defined in async_io/lib.rs, one Timer and the other Async.
* Timer: Future due at a certain point in time.
* Async: An adaptor used in asynchronous programming for standard network types (many other types).

```rust
#[derive(Debug)]
pub struct Timer {
    /// This timer's ID and last waker that polled it.
    ///
    /// When this field is set to `None`, this timer is not registered in the reactor.
    id_and_waker: Option<(usize, Waker)>,

    /// The next instant at which this timer fires.
    when: Instant,

    /// The period.
    period: Duration,
}

#[derive(Debug)]
pub struct Async<T> {
    /// A source registered in the reactor.
    source: Arc<Source>,

    /// The inner I/O handle.
    io: Option<T>,
}
```

It's working here. [polling](https://docs.rs/polling/latest/polling/) Crate. The library has a cross-platform pol and provides many interfaces.

> Portable interface to epoll, kqueue, event ports, and wepoll.
> Supported platforms:
>
> * epoll : Linux, Android
> * kqueue : macOS, iOS, FreeBSD, NetBSD, OpenBSD, DragonFly BSD
> * event ports : illumos, Solaris
> * poll : VxWorks, Fuchsia, other Unix systems
> * wepoll : Windows

Look at this, async_io/reactor.rs

```rust
pub(crate) struct Reactor {
    /// Portable bindings to epoll/kqueue/event ports/wepoll.
    ///
    /// This is where I/O is polled, producing I/O events.
    poller: Poller,

    /// Ticker bumped before polling.
    ///
    /// This is useful for checking what is the current "round" of `ReactorLock::react()` when
    /// synchronizing things in `Source::readable()` and `Source::writable()`. Both of those
    /// methods must make sure they don't receive stale I/O events - they only accept events from a
    /// fresh "round" of `ReactorLock::react()`.
    ticker: AtomicUsize,

    /// Registered sources.
    sources: Mutex<Slab<Arc<Source>>>,

    /// Temporary storage for I/O events when polling the reactor.
    ///
    /// Holding a lock on this event list implies the exclusive right to poll I/O.
    events: Mutex<Vec<Event>>,

    /// An ordered map of registered timers.
    ///
    /// Timers are in the order in which they fire. The `usize` in this type is a timer ID used to
    /// distinguish timers that fire at the same time. The `Waker` represents the task awaiting the
    /// timer.
    timers: Mutex<BTreeMap<(Instant, usize), Waker>>,

    /// A queue of timer operations (insert and remove).
    ///
    /// When inserting or removing a timer, we don't process it immediately - we just push it into
    /// this queue. Timers actually get processed when the queue fills up or the reactor is polled.
    timer_ops: ConcurrentQueue<TimerOp>,
}
```

There are also async_io/driver.rs, which has the Main_loop function, which is the main cycle of async_o thread, and the block_on function, which blocks the current thread in case of a different task, and handles IO events during free time.

### async_task
Document: [async_task](https://docs.rs/async-task/latest/async_task/)


Task abstraction for building executors.

To spawn a future onto an executor, we first need to allocate it on the heap and keep some state attached to it. The state indicates whether the future is ready for polling, waiting to be woken up, or completed. Such a stateful future is called a task.

All executors have a queue that holds scheduled tasks:
```rust
let (sender, receiver) = flume::unbounded();
```
This is a third-party bank [flume](https://docs.rs/flume/0.10.14/flume/). It's lighter than crossbeam-channel, achieving mpmc.

Next look at the function of async_task:
* Spawn creates a new task.
* Spawn_local creates a new local task.
* spawn_unchecked⚠	Creates a new task without Send, Sync, and 'static bounds.

Structure of async_task:
* FallibleTask:	A spawned task with a fallible response.
* Runnable:	A handle to a runnable task.
* Task:	A spawned task.

Async_task/raw.rs defines the bottom of TaskVTable, TaskLayout, RawTask.

Structure Header is defined in async_task/header.rs.
```rust
pub(crate) struct Header {
    /// Current state of the task.
    ///
    /// Contains flags representing the current state and the reference count.
    pub(crate) state: AtomicUsize,

    /// The task that is blocked on the `Task` handle.
    ///
    /// This waker needs to be woken up once the task completes or is closed.
    pub(crate) awaiter: UnsafeCell<Option<Waker>>,

    /// The virtual table.
    ///
    /// In addition to the actual waker virtual table, it also contains pointers to several other
    /// methods necessary for bookkeeping the heap-allocated task.
    pub(crate) vtable: &'static TaskVTable,
}
```
It is equivalent to some task processing and provides the functions of notify, take, register.

The status state of the task is defined in the state.rs.
```rust
/// Set if the task is scheduled for running.
pub(crate) const SCHEDULED: usize = 1 << 0;

/// Set if the task is running.
pub(crate) const RUNNING: usize = 1 << 1;

/// Set if the task has been completed.
pub(crate) const COMPLETED: usize = 1 << 2;

/// Set if the task is closed.
pub(crate) const CLOSED: usize = 1 << 3;

/// Set if the `Task` still exists.
pub(crate) const TASK: usize = 1 << 4;

/// Set if the `Task` is awaiting the output.
pub(crate) const AWAITER: usize = 1 << 5;

/// Set if an awaiter is being registered.
pub(crate) const REGISTERING: usize = 1 << 6;

/// Set if the awaiter is being notified.
pub(crate) const NOTIFYING: usize = 1 << 7;

/// A single reference.
pub(crate) const REFERENCE: usize = 1 << 8;
```

### async_executor
Step executioner.
```rust
use async_executor::Executor;
use futures_lite::future;

// Create a new executor.
let ex = Executor::new();

// Spawn a task.
let task = ex.spawn(async {
    println!("Hello world");
});

// Run the executor until the task completes.
future::block_on(ex.run(task));
```

### blocking
Document: [blocking](https://docs.rs/blocking/latest/blocking/)

A thread pool was provided in the walker to isolate the blocking IO.

Unblock function: Instantisation of blocked codes.

Unblock type: The blocking IO is staggered. Handled by maintaining a ring queue.

[async-fs](https://docs.rs/async-fs/latest/async_fs/) of which uses blocking this library.

## async-std
Document: [async_std](https://docs.rs/async-std/1.12.0/async_std/), a step-by-step version of the RustStandard Library.

The use of task and abstract API interfaces are similar to thread and easy to handle.

Async_std and smol run a number of structures and components that are common, and it provides an abstract of different steps like thread, and it is compatible with tokio.

## tokio
Gythub repository address: [tokio](https://github.com/tokio-rs/tokio)

Official website: [tokio.rs](https://tokio.rs/)

Document: [tokio](https://docs.rs/tokio/latest/tokio/)

Introduction to official documents:

A runtime for writing reliable network applications without compromising speed.

Tokio is an event-driven, non-blocking I/O platform for writing asynchronous applications with the Rust programming language. At a high level, it provides a few major components:
* Tools for working with asynchronous tasks, including synchronization primitives and channels and timeouts, sleeps, and intervals.
* APIs for performing asynchronous I/O, including TCP and UDP sockets, filesystem operations, and process and signal management.
* A runtime for executing asynchronous code, including a task scheduler, an I/O driver backed by the operating system’s event queue (epoll, kqueue, IOCP, etc…), and a high performance timer.

Remark: Loom module is used to detect interspecies and simultaneous movements.

### mini-redis
* Gythub repository address: [mini-redis](https://github.com/tokio-rs/mini-redis)

[Redis tutorial](https://www.runoob.com/redis/redis-tutorial.html)

`#[tokio::main]` Macro, defined in tokio-macros/lib.rs.
```rust
#[tokio::main]
async fn main() {
    println!("Hello world");
}
```
The macro will be expanded to read:
```rust
fn main() {
    tokio::runtime::Builder::new_multi_thread()
        .enable_all()
        .build()
        .unwrap()
        .block_on(async {
            println!("Hello world");
        })
}
```

```rust
#[proc_macro_attribute]
#[cfg(not(test))] // Work around for rust-lang/rust#62127
pub fn main(args: TokenStream, item: TokenStream) -> TokenStream {
    entry::main(args, item, true)
}
```
In entry.rs:
```rust
#[cfg(not(test))] // Work around for rust-lang/rust#62127
pub(crate) fn main(args: TokenStream, item: TokenStream, rt_multi_thread: bool) -> TokenStream {
    // If any of the steps for this macro fail, we still want to expand to an item that is as close
    // to the expected output as possible. This helps out IDEs such that completions and other
    // related features keep working.
    let input: syn::ItemFn = match syn::parse(item.clone()) {
        Ok(it) => it,
        Err(e) => return token_stream_with_error(item, e),
    };

    let config = if input.sig.ident == "main" && !input.sig.inputs.is_empty() {
        let msg = "the main function cannot accept arguments";
        Err(syn::Error::new_spanned(&input.sig.ident, msg))
    } else {
        AttributeArgs::parse_terminated
            .parse(args)
            .and_then(|args| build_config(input.clone(), args, false, rt_multi_thread))
    };

    match config {
        Ok(config) => parse_knobs(input, false, config),
        Err(e) => token_stream_with_error(parse_knobs(input, false, DEFAULT_ERROR_CONFIG), e),
    }
}
```

There is also a self macro, which can be found in the official course [Select](https://tokio.rs/tokio/tutorial/select). For example:
```rust
use tokio::sync::oneshot;

#[tokio::main]
async fn main() {
    let (tx1, rx1) = oneshot::channel();
    let (tx2, rx2) = oneshot::channel();

    tokio::spawn(async {
        let _ = tx1.send("one");
    });

    tokio::spawn(async {
        let _ = tx2.send("two");
    });

    tokio::select! {
        val = rx1 => {
            println!("rx1 completed first with {:?}", val);
        }
        val = rx2 => {
            println!("rx2 completed first with {:?}", val);
        }
    }
}
```

Tokio is run through Builder. Tokio has two types of thread, core thread specializing in stethometry, blocking thread processing sync.

```rust
pub struct Builder {
    /// Runtime type
    kind: Kind,

    /// Whether or not to enable the I/O driver
    enable_io: bool,

    /// Whether or not to enable the time driver
    enable_time: bool,

    /// Whether or not the clock should start paused.
    start_paused: bool,

    /// The number of worker threads, used by Runtime.
    ///
    /// Only used when not using the current-thread executor.
    worker_threads: Option<usize>, // core 线程

    /// Cap on thread usage.
    max_blocking_threads: usize, // blocking线程最大数量

    /// Name fn used for threads spawned by the runtime.
    pub(super) thread_name: ThreadNameFn,

    /// Stack size used for threads spawned by the runtime.
    pub(super) thread_stack_size: Option<usize>,

    /// Callback to run after each thread starts.
    pub(super) after_start: Option<Callback>,

    /// To run before each worker thread stops
    pub(super) before_stop: Option<Callback>,

    /// To run before each worker thread is parked.
    pub(super) before_park: Option<Callback>,

    /// To run after each thread is unparked.
    pub(super) after_unpark: Option<Callback>,

    /// Customizable keep alive timeout for BlockingPool
    pub(super) keep_alive: Option<Duration>,

    /// How many ticks before pulling a task from the global/remote queue?
    pub(super) global_queue_interval: u32,

    /// How many ticks before yielding to the driver for timer and I/O events?
    pub(super) event_interval: u32,

    #[cfg(tokio_unstable)]
    pub(super) unhandled_panic: UnhandledPanic,
}
```

tokio/park：

There's an incident that wakes up thread and lets go spawn task, and if not, wait for Park.

Mission queue in tokio tokio/src/runtime/thread_pool/worker.rs.

```rust
/// A scheduler worker
pub(super) struct Worker {
    /// Reference to shared state
    shared: Arc<Shared>,

    /// Index holding this worker's remote state
    index: usize,

    /// Used to hand-off a worker's core to another thread.
    core: AtomicCell<Core>,
}

/// Core data
struct Core {
    /// Used to schedule bookkeeping tasks every so often.
    tick: u32,

    /// When a task is scheduled from a worker, it is stored in this slot. The
    /// worker will check this slot for a task **before** checking the run
    /// queue. This effectively results in the **last** scheduled task to be run
    /// next (LIFO). This is an optimization for message passing patterns and
    /// helps to reduce latency.
    lifo_slot: Option<Notified>, // 后进先出队列，做了优化

    /// The worker-local run queue.
    run_queue: queue::Local<Arc<Shared>>, // 本地队列

    /// True if the worker is currently searching for more work. Searching
    /// involves attempting to steal from other workers.
    is_searching: bool,

    /// True if the scheduler is being shutdown
    is_shutdown: bool,

    /// Parker
    ///
    /// Stored in an `Option` as the parker is added / removed to make the
    /// borrow checker happy.
    park: Option<Parker>,

    /// Batching metrics so they can be submitted to RuntimeMetrics.
    metrics: MetricsBatch,

    /// Fast random number generator.
    rand: FastRand,

    /// How many ticks before pulling a task from the global/remote queue?
    global_queue_interval: u32,

    /// How many ticks before yielding to the driver for timer and I/O events?
    event_interval: u32,
}
```
Provides a method to block_in_place to convert the current thread into a block thread.

```rust
pub(crate) fn block_in_place<F, R>(f: F) -> R
where
    F: FnOnce() -> R,
{
    ...
}
```

### Stream Processing
Document See: [tokio_util::codec](https://docs.rs/tokio-util/0.7.3/tokio_util/codec/index.html).

Adaptors from AsyncRead/AsyncWrite to Stream/Sink

Raw I/O objects work with byte sequences, but higher-level code usually wants to batch these into meaningful chunks, called “frames”.

This module contains adapters to go from streams of bytes, AsyncRead and AsyncWrite, to framed streams implementing Sink and Stream. Framed streams are also known as transports.

Tokio-stream abstracts a frame result and provides the corresponding adapter for walk-and-write. If you want to do better, you can use abstract codec or even lower-level Sink/Stream.

[tonic](https://github.com/hyperium/tonic): Make gRPC clients and service providers self-realize Stream, so as to be able to read and write differently.

[wrap](https://github.com/seanmonstar/warp): The uploading of documents is also self-fulfilling of Stream.

[redis-rs](https://github.com/redis-rs/redis-rs): Rebis library. Use this for dialysis group [combine](https://github.com/Marwes/combine).

### Further Reading
* [Tokio Internals - Source Decoding and Design Analysis](https://tony612.github.io/tokio-internals/)

## References

[Zhang Han-dong's Rust War Course.](https://time.geekbang.org/course/intro/348)

[Example of Rust's video course code from Handong.](https://github.com/ZhangHanDong/inviting-rust)
