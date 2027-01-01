# Java Collections Framework

## 1. What is the Collections Framework?

The Java Collections Framework provides interfaces and classes for storing and manipulating groups of objects.

It includes:
- Interfaces such as `List`, `Set`, `Queue`, `Deque` and `Map`.
- Implementations such as `ArrayList`, `HashSet`, `PriorityQueue` and `HashMap`.
- Utility algorithms through the `Collections` class.

**Important:** `Map` is part of the Collections Framework, but it does not extend the `Collection` interface.

## 2. Main collection interfaces

| Interface | Main property | Common implementations |
|---|---|---|
| `List` | Ordered; allows duplicates | `ArrayList`, `LinkedList` |
| `Set` | No duplicate elements | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Holds elements for processing | `PriorityQueue`, `LinkedList` |
| `Deque` | Supports operations at both ends | `ArrayDeque`, `LinkedList` |
| `Map` | Key-value pairs; keys are unique | `HashMap`, `LinkedHashMap`, `TreeMap` |

## 3. ArrayList

`ArrayList` is a resizable-array implementation of `List`.

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(1, 15);          // insert at index 1
numbers.get(0);              // read
numbers.set(0, 5);           // replace
numbers.remove(1);           // remove by index
numbers.contains(20);
numbers.size();
```

Typical performance:
- Access by index: O(1).
- Append: amortised O(1).
- Insert/remove in the middle: O(n), because elements may need shifting.
- Search by value: O(n).

Use `ArrayList` as the usual default when you need a general-purpose list with frequent indexed access and iteration.

## 4. LinkedList

`LinkedList` is a doubly linked list and implements both `List` and `Deque`.

```java
LinkedList<String> names = new LinkedList<>();
names.add("A");
names.addFirst("Start");
names.addLast("End");
names.removeFirst();
names.removeLast();
```

- Access by index is O(n).
- Adding/removing at either end is O(1).
- Removing through an iterator is efficient once the node has been reached.

Do not assume `LinkedList` is automatically faster than `ArrayList` for insertions. Finding the insertion position can still take O(n), and linked nodes have memory/cache overhead.

## 5. HashSet, LinkedHashSet and TreeSet

### HashSet

Stores unique elements and does not guarantee iteration order.

```java
Set<Integer> set = new HashSet<>();
set.add(10);
set.add(20);
set.add(10); // duplicate ignored

System.out.println(set.contains(20));
set.remove(10);
```

Expected average time for `add`, `remove` and `contains` is O(1), assuming a good hash distribution.

### LinkedHashSet

Maintains insertion order while keeping elements unique.

```java
Set<String> set = new LinkedHashSet<>();
set.add("Java");
set.add("SQL");
set.add("Redis");
```

### TreeSet

Stores unique elements in sorted order.

```java
Set<Integer> sorted = new TreeSet<>();
sorted.add(30);
sorted.add(10);
sorted.add(20);

System.out.println(sorted); // [10, 20, 30]
```

Basic operations are O(log n). Elements need a natural ordering or a supplied `Comparator`.

## 6. HashMap

A `HashMap` stores key-value pairs. Keys are unique; values may repeat. It permits one `null` key and multiple `null` values.

```java
Map<String, Integer> scores = new HashMap<>();

scores.put("A", 90);
scores.put("B", 85);
scores.put("A", 95); // replaces previous value

int a = scores.get("A");
int c = scores.getOrDefault("C", 0);
boolean exists = scores.containsKey("B");
scores.remove("B");
```

### Traversing a Map

```java
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + " -> " + entry.getValue());
}
```

Other common traversals:

```java
for (String key : scores.keySet()) {
    System.out.println(key);
}

for (int value : scores.values()) {
    System.out.println(value);
}
```

Use `entrySet()` when you need both key and value; it avoids looking up each value again.

### How HashMap works conceptually

1. It calls `hashCode()` on the key to obtain a hash.
2. The hash helps determine a bucket.
3. If multiple keys land in the same bucket, collisions are handled within that bucket.
4. `equals()` is used to distinguish keys that share a bucket.
5. Inserting an equal key updates its associated value.

Modern Java implementations can use linked structures and may treeify heavily-collided buckets under implementation-specific conditions. Treat exact internal thresholds as implementation details, not as the core contract.

### equals() and hashCode()

The contract:
- If two objects are equal according to `equals()`, they must have the same `hashCode()`.
- Unequal objects may still have the same hash code.
- A key's equality/hash-relevant state should not change while it is being used as a map key or set element.

```java
class Student {
    private final int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Student other)) return false;
        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

## 7. LinkedHashMap and TreeMap

- `LinkedHashMap` maintains a defined encounter order, normally insertion order; it can also be configured for access order.
- `TreeMap` keeps keys sorted and offers O(log n) basic operations.

```java
Map<Integer, String> ordered = new LinkedHashMap<>();
Map<Integer, String> sorted = new TreeMap<>();
```

## 8. Queue, Deque and PriorityQueue

### Queue

A queue commonly follows FIFO (first in, first out).

```java
Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);
queue.offer(20);

int first = queue.peek(); // inspect head; null if empty
int removed = queue.poll(); // remove head; null if empty
```

Prefer `offer`, `poll` and `peek` when you want special return values for capacity/empty cases. `add`, `remove` and `element` may throw exceptions in those cases.

### Deque

A double-ended queue supports both ends and can be used as a queue or stack.

```java
Deque<Integer> deque = new ArrayDeque<>();
deque.offerFirst(10);
deque.offerLast(20);
deque.pollFirst();
deque.pollLast();
```

`ArrayDeque` is often a good stack/queue choice. It does not permit `null` elements.

### PriorityQueue

A priority queue removes the head according to priority, not insertion order. By default, Java's `PriorityQueue` is a min-heap.

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(30);
pq.offer(10);
pq.offer(20);

System.out.println(pq.peek()); // 10
System.out.println(pq.poll()); // 10
```

For a max-heap:

```java
PriorityQueue<Integer> maxHeap =
    new PriorityQueue<>(Comparator.reverseOrder());
```

Typical operations:
- `peek`: O(1).
- `offer` and `poll`: O(log n).
- `contains` and arbitrary `remove(Object)`: O(n).

Iteration over a `PriorityQueue` is not guaranteed to be sorted. Repeatedly call `poll()` if you need priority order.

## 9. Comparable and Comparator

`Comparable` defines a type's natural ordering through `compareTo`.

```java
class Student implements Comparable<Student> {
    int marks;

    Student(int marks) {
        this.marks = marks;
    }

    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.marks, other.marks);
    }
}
```

`Comparator` defines an external/custom ordering:

```java
students.sort(Comparator.comparingInt(s -> s.marks));

PriorityQueue<Student> byMarks =
    new PriorityQueue<>(Comparator.comparingInt(s -> s.marks));
```

Prefer `Integer.compare(a, b)` over `a - b`, because subtraction can overflow.

## 10. Collections utility methods

```java
List<Integer> list = new ArrayList<>(List.of(4, 1, 3));

Collections.sort(list);
Collections.reverse(list);
Collections.shuffle(list);
int max = Collections.max(list);
int min = Collections.min(list);
```

`List.of(...)` creates an unmodifiable list. Use `new ArrayList<>(List.of(...))` when you need a mutable list.

## 11. Choosing a collection

| Requirement | Good starting choice |
|---|---|
| Indexed, resizable sequence | `ArrayList` |
| Unique elements, no order requirement | `HashSet` |
| Unique elements, insertion order | `LinkedHashSet` |
| Unique sorted elements | `TreeSet` |
| Key-value lookup | `HashMap` |
| Keys in sorted order | `TreeMap` |
| FIFO queue | `ArrayDeque` |
| Stack behaviour | `ArrayDeque` |
| Repeatedly retrieve smallest/largest by priority | `PriorityQueue` |

## 12. Common mistakes

- Assuming `HashMap` or `HashSet` iteration order is stable.
- Using `==` to compare String keys by content.
- Overriding `equals()` but not `hashCode()`.
- Mutating a key after placing it in a hash-based collection.
- Assuming a `PriorityQueue` iterator returns sorted order.
- Using `LinkedList` for every insertion-heavy task without considering traversal cost.
- Expecting `Map` to be a subtype of `Collection`.

## Quick revision

- List: ordered, duplicates allowed.
- Set: uniqueness.
- Map: unique keys mapped to values.
- Hash-based structures rely on `hashCode()` and `equals()`.
- Tree-based structures maintain sorted order.
- PriorityQueue is a heap, not a fully sorted collection.
- `ArrayDeque` is a useful stack/queue implementation.

## Practice

1. Count the frequency of each number using a `HashMap`.
2. Find the first non-repeating character in a string.
3. Remove duplicates from an array while preserving insertion order.
4. Find the k largest elements using a `PriorityQueue`.
5. Group words that are anagrams.
6. Sort custom objects by two fields using a `Comparator`.
