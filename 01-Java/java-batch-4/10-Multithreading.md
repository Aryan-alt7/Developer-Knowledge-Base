# Multithreading in Java

## 1. What is a thread?

A thread is an independent path of execution within a process. A Java application can use multiple threads to perform tasks concurrently.

- **Concurrency:** multiple tasks make progress during overlapping periods.
- **Parallelism:** multiple tasks literally execute at the same time, often on different CPU cores.

Threads in the same process share heap objects, but each thread has its own Java stack.

## 2. Creating a thread

### Extending Thread

```java
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in a separate thread");
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread thread = new MyThread();
        thread.start();
    }
}
```

Call `start()` to ask the JVM to start a new thread. The new thread then invokes `run()`.

Calling `run()` directly is just an ordinary method call on the current thread; it does not start a new thread.

### Implementing Runnable

```java
class Task implements Runnable {
    @Override
    public void run() {
        System.out.println("Task is running");
    }
}

Thread thread = new Thread(new Task());
thread.start();
```

This separates the task from the thread object and leaves the class free to extend another class.

### Lambda expression

```java
Thread thread = new Thread(() ->
    System.out.println("Running with a lambda")
);

thread.start();
```

## 3. Thread lifecycle

Java's `Thread.State` includes:

- `NEW`: created but not started.
- `RUNNABLE`: eligible to run or currently running.
- `BLOCKED`: waiting to acquire a monitor lock.
- `WAITING`: waiting indefinitely for another thread's action.
- `TIMED_WAITING`: waiting for a specified time.
- `TERMINATED`: execution has finished.

The JVM scheduler controls when runnable threads execute. Do not assume a fixed execution order.

## 4. Important Thread methods

```java
Thread t = new Thread(() -> System.out.println("Work"));

t.start();
t.join();                 // current thread waits for t to finish
Thread.sleep(1000);       // current thread pauses for about 1 second
boolean alive = t.isAlive();
String name = t.getName();
t.setName("worker");
```

- `sleep()` pauses the currently executing thread; it does not release locks it holds.
- `join()` waits for another thread to terminate.
- `isAlive()` checks whether a thread has been started and has not terminated.
- `interrupt()` requests interruption; code should respond appropriately.

## 5. Race condition

A race condition occurs when the program's result depends on unpredictable timing between concurrent operations.

```java
class Counter {
    int count = 0;

    void increment() {
        count++;
    }
}
```

`count++` is a read-modify-write operation, not one atomic action. If multiple threads call it, updates can be lost.

## 6. synchronized

`synchronized` provides mutual exclusion using an object's monitor and establishes memory-visibility guarantees around lock acquisition and release.

```java
class Counter {
    private int count = 0;

    synchronized void increment() {
        count++;
    }

    synchronized int getCount() {
        return count;
    }
}
```

Only one thread at a time can execute a synchronized instance method for the same object monitor. A static synchronized method locks the corresponding `Class` object.

You can also use a synchronized block:

```java
synchronized (lock) {
    count++;
}
```

Keep critical sections small and avoid holding locks while doing slow external operations.

## 7. volatile

`volatile` provides visibility and ordering guarantees for reads and writes of a variable across threads.

```java
class Worker {
    private volatile boolean running = true;

    void stop() {
        running = false;
    }

    void work() {
        while (running) {
            // perform work
        }
    }
}
```

`volatile` does **not** make compound operations such as `count++` atomic. Use an atomic class or a lock for that.

## 8. Atomic classes

The `java.util.concurrent.atomic` package provides classes for atomic operations.

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
count.addAndGet(5);
int current = count.get();
```

Atomic classes are useful for simple thread-safe updates without manually synchronizing a small counter. They do not replace locks for multi-variable invariants or complex critical sections.

## 9. wait(), notify() and notifyAll()

These methods belong to `Object` and coordinate threads using an object's monitor.

- `wait()` releases the monitor and waits.
- `notify()` wakes one thread waiting on that monitor.
- `notifyAll()` wakes all threads waiting on that monitor; they must compete to reacquire it.

Call them while holding the same object's monitor, normally inside a synchronized block or method.

```java
synchronized (lock) {
    while (!condition) {
        lock.wait();
    }

    // condition is now true; proceed
}
```

Use a `while` loop, not just `if`, because a thread may wake up without the condition being satisfied (spurious wakeup) or another thread may change the condition first.

For most application code, prefer higher-level concurrency utilities such as `BlockingQueue`, executors and semaphores instead of writing low-level wait/notify coordination.

## 10. ExecutorService

Creating raw threads manually for every task is usually not ideal. An executor manages task execution and can reuse a pool of threads.

```java
ExecutorService executor = Executors.newFixedThreadPool(3);

try {
    executor.submit(() -> {
        System.out.println("Task executed");
    });
} finally {
    executor.shutdown();
}
```

- `execute()` submits a `Runnable` without returning a result.
- `submit()` accepts a task and returns a `Future`.
- `shutdown()` stops accepting new tasks and allows submitted tasks to finish.
- `shutdownNow()` attempts to stop active tasks and returns tasks that never started; interruption is cooperative, not a guarantee of immediate termination.

Always shut down an executor when its lifecycle is finished.

## 11. Callable and Future

`Runnable` does not return a result. `Callable<V>` can return a value and throw checked exceptions.

```java
ExecutorService executor = Executors.newSingleThreadExecutor();

try {
    Future<Integer> future = executor.submit(() -> 10 + 20);
    int result = future.get(); // waits if result is not ready
    System.out.println(result);
} finally {
    executor.shutdown();
}
```

`Future.get()` can throw checked exceptions such as `InterruptedException` and `ExecutionException`.

## 12. Deadlock

A deadlock occurs when threads wait forever for locks held by one another.

Example pattern:
- Thread A holds lock 1 and waits for lock 2.
- Thread B holds lock 2 and waits for lock 1.

Ways to reduce deadlock risk:
- Acquire locks in a consistent global order.
- Avoid unnecessary nested locks.
- Keep lock scope small.
- Consider `tryLock()` with a timeout when using `ReentrantLock`.

## 13. Other concurrency problems

- **Starvation:** a thread repeatedly fails to get the resources or CPU time it needs.
- **Livelock:** threads keep reacting to each other but make no useful progress.
- **Visibility issue:** one thread does not observe another thread's update as expected because there is no suitable happens-before relationship.
- **Race condition:** outcome depends on timing of concurrent operations.

## 14. Concurrent collections

Java provides thread-safe collections for concurrent access.

Examples:
- `ConcurrentHashMap`
- `CopyOnWriteArrayList`
- `BlockingQueue` implementations such as `ArrayBlockingQueue` and `LinkedBlockingQueue`

Choose based on workload. A concurrent collection does not automatically make a multi-step operation across several calls atomic.

## 15. Virtual threads

Modern Java supports virtual threads, which are lightweight threads managed by the Java runtime. They can be useful for applications with many tasks that spend much of their time waiting, such as blocking I/O.

```java
Thread.startVirtualThread(() -> {
    System.out.println("Hello from a virtual thread");
});
```

Virtual threads are not a way to make CPU-bound work execute faster. They are designed to make high-concurrency blocking workloads easier to manage.

## 16. Common mistakes

- Calling `run()` instead of `start()` when a new thread is intended.
- Assuming thread execution order is predictable.
- Thinking `volatile` makes `count++` atomic.
- Calling `wait()` without owning the object's monitor.
- Using `if` instead of `while` around a wait condition.
- Forgetting to shut down an executor.
- Swallowing `InterruptedException` without restoring the interrupt status or otherwise handling the cancellation request.

A common interruption-handling pattern:

```java
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

## Quick revision

- `start()` starts a new thread; direct `run()` does not.
- `synchronized` provides mutual exclusion and visibility guarantees.
- `volatile` provides visibility/order guarantees, not compound-operation atomicity.
- `AtomicInteger` supports atomic counter updates.
- `wait()` releases the monitor; `sleep()` does not.
- Executors manage task execution and thread reuse.
- Deadlock involves threads waiting on locks held by each other.

## Practice

1. Create two threads that print different messages.
2. Demonstrate a race condition with a shared counter.
3. Fix the counter using `synchronized`, then using `AtomicInteger`.
4. Submit a `Callable<Integer>` to an executor and retrieve its result with `Future`.
5. Explain the difference between `sleep()` and `wait()`.
