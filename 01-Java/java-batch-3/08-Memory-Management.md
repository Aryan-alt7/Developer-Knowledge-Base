# Memory Management in Java

## 1. Overview

Java manages memory automatically. Objects are generally allocated on the heap, and the garbage collector can reclaim heap memory occupied by objects that are no longer reachable.

You do not normally free objects manually as you would in languages with explicit memory deallocation.

A useful conceptual model includes:

- **Heap:** memory area where objects and arrays are allocated.
- **Java stacks:** each thread has its own stack containing method frames, local variables and intermediate execution state.
- **Metaspace:** stores class metadata in native memory in modern HotSpot JVMs.
- **Program counter and native method stack:** additional runtime structures used by the JVM.

These are JVM runtime concepts. Exact physical placement and optimisation details can vary by JVM implementation.

## 2. Stack memory

Each thread has its own Java stack. A method call creates a stack frame; returning from the method removes that frame.

A frame conceptually contains:
- Local variables and parameters.
- Operand stack used by bytecode execution.
- Data needed for method return and runtime bookkeeping.

Example:

```java
static int add(int a, int b) {
    int result = a + b;
    return result;
}

public static void main(String[] args) {
    int answer = add(4, 5);
}
```

The calls use stack frames. The local primitive values are associated with those frames. A local variable holding an object reference stores that reference in the frame, while the object is generally on the heap.

If recursion becomes too deep, a thread may throw `StackOverflowError`.

## 3. Heap memory

The heap is the runtime area from which objects and arrays are allocated. It is shared by threads.

```java
class Student {
    String name;
}

Student student = new Student();
student.name = "Aryan";
```

Conceptually:
- `student` is a local reference variable in the executing method's frame.
- The `Student` object is allocated on the heap.
- The String object is also an object.

The JVM may optimise allocations, so this is a useful conceptual model rather than a promise about every physical allocation.

## 4. References and reachability

An object can be reclaimed when it is no longer reachable from any GC root through references that the garbage collector treats as live.

Common GC roots include:
- References in active thread stacks.
- Static references held by loaded classes.
- References from active JVM runtime structures.
- JNI references.

Example:

```java
Student student = new Student();
student.name = "Aryan";

student = null;
```

After the reference is cleared, the object may become eligible for garbage collection if no other reachable reference points to it.

**Eligible for garbage collection does not mean collected immediately.** The JVM decides when and how to run garbage collection.

## 5. Garbage Collection (GC)

Garbage collection automatically reclaims memory from objects that are no longer reachable.

A simplified view:
1. Identify live objects from GC roots.
2. Determine which objects are reachable.
3. Reclaim or reuse memory occupied by unreachable objects.
4. Depending on the collector, move or compact objects to reduce fragmentation.

The exact algorithm depends on the garbage collector.

### Generational hypothesis

Many garbage collectors use generations because many objects become unreachable quickly.

A simplified generational model:
- Young generation: where many new objects are allocated.
- Old generation: objects that survive long enough may be promoted.

Do not assume every collector has identical generation layouts or exact promotion rules.

## 6. `System.gc()`

```java
System.gc();
```

This requests that the JVM make an effort to perform garbage collection. It is only a suggestion, not a guarantee that GC will run immediately.

Do not use it as a normal memory-management strategy.

## 7. Memory leaks in Java

Java can still have memory leaks. A leak occurs when objects are no longer useful but remain reachable, so the garbage collector cannot reclaim them.

Common causes:
- Static collections that keep accumulating objects.
- Listeners or callbacks that are never unregistered.
- Caches without size limits or expiry.
- Long-lived references to objects that should have been released.
- Incorrectly managed `ThreadLocal` values in long-lived threads.

Example:

```java
class Cache {
    private static final List<Object> values = new ArrayList<>();

    static void add(Object value) {
        values.add(value); // objects remain reachable through static list
    }
}
```

Possible fixes depend on the use case: remove entries, bound the cache, use expiry, unregister listeners or clear references when finished.

## 8. `OutOfMemoryError` and `StackOverflowError`

- `OutOfMemoryError`: JVM cannot allocate memory as required, or a relevant memory area is exhausted.
- `StackOverflowError`: a thread's stack is exhausted, often due to deep or infinite recursion.

These are `Error` types, not ordinary exceptions.

## 9. Object lifecycle

A simplified object lifecycle:

1. Object allocation.
2. Object is used while reachable.
3. References are removed or become unreachable.
4. Object becomes eligible for garbage collection.
5. GC may reclaim its memory.

Java does not guarantee when an eligible object will be collected.

## 10. `finalize()` and cleanup

Do not use `finalize()` for resource cleanup. Finalization is deprecated and unreliable; execution timing is not guaranteed.

For resources such as files, sockets and database connections, use explicit resource management, especially try-with-resources:

```java
try (BufferedReader reader =
         Files.newBufferedReader(Path.of("input.txt"))) {
    System.out.println(reader.readLine());
}
```

Garbage collection manages memory; it is not a substitute for closing external resources promptly.

## 11. Strong, soft, weak and phantom references

Java provides reference types with different reachability semantics:

- **Strong reference:** ordinary reference; object remains strongly reachable while a strong path exists.
- **Soft reference:** may be cleared at the collector's discretion, historically useful for memory-sensitive caches but not a replacement for a well-designed cache.
- **Weak reference:** does not keep an object strongly reachable; commonly used in structures such as `WeakHashMap`.
- **Phantom reference:** used with a `ReferenceQueue` for post-mortem cleanup coordination; it does not provide access to the referent.

Most application code should use ordinary strong references and clear ownership/lifecycle rules. Use specialised references only when their semantics are genuinely needed.

## 12. Common mistakes

- Assuming `System.gc()` guarantees collection.
- Thinking setting one reference to `null` always makes an object collectible.
- Thinking Java cannot have memory leaks.
- Assuming all local variables are physically stored on the stack in every optimised execution.
- Using finalization to close files or database connections.
- Confusing `StackOverflowError` with `OutOfMemoryError`.

## Quick revision

- Heap: objects and arrays are generally allocated here; shared by threads.
- Stack: per-thread method frames and local execution state.
- GC reclaims unreachable heap objects.
- Eligible objects are not necessarily collected immediately.
- Java memory leaks can happen when unused objects remain reachable.
- Close external resources with try-with-resources, not garbage collection.

## Practice

1. Draw a conceptual stack/heap diagram for a method that creates an object.
2. Explain why an object can remain in memory even when the program no longer needs it.
3. Give three examples of memory leaks in Java applications.
4. Explain the difference between `StackOverflowError` and `OutOfMemoryError`.
5. Explain why `System.gc()` should not be used to fix a memory leak.
