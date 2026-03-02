# 1. What is main purpose of an operating system? Types?
>> `Is allow the user to interact with the computer hardware in an efficient way. It is main bridge between user and hardware.`
[
1. Batch OS: `Jobs are colledted and processed in batches without user interaction.`
2. Distributed OS: `Manages a group of individual computers and makes them work as single system.`
3. Multi-Tasking OS: `Runs multiple programs simultaneously.`
4. Time-Sharing OS: `Multiple users can access the system simultaneously(at the same time).`
5. Real-Time OS: `Provides immediate processing and response to input.(2 type -> Hard RTOS, Soft RTOS)`



# 2. Key features of OS.
[
1. Process Management : `• Handles process creation, scheduling, termination • Manages running programs  • Allocates CPU time.`
2. Memory Management : `Controls, allocates, de-allocates RAM to processes.`
3. File System Management : `Organizes data in files and folders.`
4. Security & Protection : `• Provides authentication (passwords, biometrics) • Prevents unauthorized access.`
5. User Interface : `Offers GUI (Graphical User Interface) or CLI (Command Line Interface).`


# 3. What is Pipe & Pipeline in OS?
>> Pipe: `A pipe is a method of inter-process communication that allows the output of one process to be used as input for another process.`
>> Pipeline: `Many processes are connected in a chain, where the output of one process becomes the input for the next process.`


# 4. What is Semaphore & Mutex in OS? Types?
>> Semaphore: `A semaphore is a synchronization mechanism that controls access to shared resources in multi-threaded systems. It ensures that two processes do not use the same resource at the same time, helping to prevent race conditions and deadlocks.`
[
1. Binary Semaphore: `Can take only two values, 0 and 1. Used for mutual exclusio (mean only one process can access a shared resource at a time).`
2. Counting Semaphore: `Can take non-negative integer values. It is used when there are multiple instances of a resource, and it keeps track of how many are available.`    
👉 It allows multiple processes to access the resource simultaneously up to a limit.

>> Mutex: `Mutex is a locking mechanism used to synchronize access to a shared resource in concurrent programming.`
` It ensures that only one thread can access the resource at a time, preventing race conditions.`

# 5 Difference between Semaphore and Mutex?
>> Semaphore: `Can allow multiple threads to access a resource simultaneously (if the count is greater than 1).`
>> Mutex: `Allows only one thread to access a resource at a time, so there is no conflict.`

# 6. What is Paging & Segmentation & Demand Paging?
>> Paging: `Paging is a memory management technique where OS divides memory into fixed-size blocks called frames and divides processes into same size blocks called pages.`
`So, When a process is executed, its pages are loaded into available memory frames, so they don't need to be stored in contiguous memory blocks, allowing efficient use of RAM.`

>> Segmentation: `Segmentation is a memory management technique where memory is divided into variable-sized segments .`

>> Demand Paging: `Demand paging is a memory management technique where pages are loaded into memory only when they are needed, reducing unnecessary memory usage.`


# 7. What is Thrashing in OS?
>> Thrashing: `Thrashing occurs when a computer's virtual memory is overused, leading to excessive paging and a significant slowdown in performance.`

>>`Thrashing occurs when a system wastes most of its time in swapping pages between RAM and disk due to insufficient physical memory, causing excessive paging and severe performance drop .`

# 7.1 What is Swapping in OS?
>> Swapping: `Swapping is a memory management technique where the OS moves entire processes from main memory (RAM) to secondary storage (like a hard drive) to free up RAM for other use.`  


# 8. What is Multiprogramming in OS?
>> `It is an operating system technique where multiple programs are loaded into memory at the same time, and the CPU switches between them to keep itself busy, and maximize CPU utilization by keeping the CPU busy as much as possible.`


# 9. Difference between Multitasking and multiprocessing OS?
>> Multitasking: `It allows multiple tasks or processes to run concurrently on a single CPU by rapidly switching between them.`
>> Multiprocessing: `Use of two or more CPUs within a single computer system to execute multiple processes simultaneously.`


# 10. What is Race Condition in OS?
>>`A Race Condition happens when two or more processes/threads access shared data at the same time, and the final outcome depends on the order of execution, which is unpredictable.`


# 11. Scheduling Algorithms in OS? Types?
>> Scheduling Algorithms: `Methods used by the OS to determine the order in which processes are executed by the CPU.`
`A scheduling algorithm is a process that is used to improve efficiency by utilizing maximum CPU and providing minimum waiting time to tasks.`
[1. First-Come, First-Served (FCFS): `Processes are executed in the order they arrive.`
[2. Shortest Job Next (SJN): `Processes with the shortest execution time are prioritized.`
[3. Priority Scheduling: `Processes are assigned priorities, and higher-priority processes are executed first.`
[4. Round Robin (RR): `Each process is given a fixed time slice (quantum) in a cyclic order.`
[5. Multilevel Queue Scheduling: `Processes are divided into multiple queues based on priority or type, each with its own scheduling algorithm.`


# 12. How the OS Decides Priority?
>> `The OS decides priority based on several factors:`
`1. Process Type`: System processes often have higher priority than user processes.
`2. CPU Burst Time`: Shorter CPU bursts may be given higher priority in some algorithms.
`3. I/O Bound vs CPU Bound`: I/O-bound processes may be prioritized to improve overall system responsiveness.
`4. Aging`: To prevent starvation, the OS may increase the priority of waiting processes over time.


# 13. What is Brust Time in OS?
>> `Total time required by a process for its execution on the CPU, not waiting for I/O.`


# 14 . What is difference between Starvation and Aging in OS?
>> Starvation: `Starvation happens when a process keeps waiting and never gets the CPU because higher-priority processes always go first.`
>> Aging: `A technique used to gradually increase the priority of a process that has been waiting in the system for a long time, to prevent starvation.`


# 15. Explain Kernel and its types?
>> Kernel: `The kernel is the core part of an OS that manages system resources(CPU, memory, I/O-devices) and lets communicate hardware and software components. It controls all running programs on the computer.`
[1. Monolithic Kernel: `All OS services run in kernel space, providing high performance but less modularity(if one module fails, the whole system can crash).`
[2. Micro kernel: `Only essential services run in kernel space, while others run in user space, enhancing modularity and stability.`
[3. Hybrid Kernel: `Combines aspects of both monolithic and microkernel designs, aiming to balance performance and modularity.`


# 16. Explain Program, Process, and Thread?
>> Program: `A program is a set of instructions written in code that performs a specific task when executed.`
>> Process: `A process is an instance of a program in execution, has its own memory space and resources.  It is basically a program that is currently under execution by one or more threads.`
>> Thread: `A thread is the smallest unit of execution within a process, Multiple threads can exist in a single process and share process’s memory and resources.`


# 17. Types of Processes and States?
>> Types of Processes:
`1. I/O-Bound Process`: Spends more time waiting for I/O operations than using the CPU.
`2. CPU-Bound Process`: Spends more time using the CPU for calculations or processing rather than waiting for I/O operations.

>> Process States:
`1. New`: The process is being created.
`2. Ready`: The process is waiting to be assigned to a CPU.
`3. Running`: The process is currently being executed by the CPU.
`4. Waiting (Blocked)`: The process is waiting for an event or resource (like I/O completion).
`5. Terminated (Exit)`: The process has finished execution and is being removed from the system.


# 18. Types of Threads?
>> Types of Threads:
`1. User-Level Threads (ULT)`: Managed by user-level libraries, the OS is unaware of them. They are lightweight and fast to create but if one thread blocks, all threads in the process block.
`2. Kernel-Level Threads (KLT)`: Managed directly by the OS kernel, allowing better multitasking and resource management. However, they are heavier and slower than user threads, but if one thread blocks, other threads in the process can continue.
`3. Hybrid Threads`: Combines both user-level and kernel-level threads, giving both speed and power.


# 19. Difference between Process and Thread?
>> Process: `A process is an independent program in execution with its own memory space and resources`
>> Thread: `A thread is a smaller unit of execution within a process that shares the same memory space and resources of the process.`


# 20. What is fragmentation in OS? Types?
>> Fragmentation: `Fragmentation is the condition where free memory is broken into small, non-contiguous blocks, making it difficult to allocate large contiguous memory blocks to processes.`

>>`Basically, When free memory exists but is not usable for allocation to new processes becoz it either to small or scattered.`

[1. External Fragmentation: `When free memory is broken into small scattered pieces, so large block of process cannot be allocated.`
\\ [Ex: Memory: [100KB free][200KB used][50KB free][150KB used]
A 120KB process cannot fit → external fragmentation (but also free space is 150KB).

[2. Internal Fragmentation: `Memory block allocated to a process is larger than required, leaving unused space inside the block.`
\\ [Ex: Process needs 18 KB, but allocated 20 KB → 2 KB wasted inside block → internal fragmentation.


# 21. What is Context Switching in OS?
>> Context Switching: `When the CPU saves the state of the current process and loads the state of the next process so multiple processes can run efficiently.`

# 22. What is cache memory?
>> `It stores frequently used data and instructions so CPU can retrieve them faster than the RAM, improving overall system performance.`

# 23. What is Deadlock in OS? Conditions? Avoidace?
>> Deadlock: `A situation in OS where a group of processes are blocked because each process is waiting for another process to release resources.`
```js
Process A has Resource 1 and needs Resource 2
Process B has Resource 2 and needs Resource 1
Both keep waiting → deadlock.
```

[1. Mutual Exclusion: `Resource can be used by only one process at a time,if another process requests it, it must wait.`
[2. Hold and Wait: `A process holding at least one resource and waiting to acquire additional resources held by other processes.`
[3. No Preemption: `Resources cannot be force-fully taken away from a process holding them; they must be released voluntarily.`
[4. Circular Wait: `When each process is waiting for the resource held by the next process in the circular chain.`

>> Deadlock Avoidance:
1. `Resource Allocation Graph (RAG)`.
2. `Banker's Algorithm`.


# 24. What is Volatile Memory?
>> `Volatile memory is a type of memory that loses all its data when the power is turned off.(RAM)`
