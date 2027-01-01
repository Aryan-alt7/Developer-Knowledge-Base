# Java 8 Features

## 1. Overview

Java 8 introduced major language and library features that made Java code more expressive, especially for collection processing and functional-style programming.

Important topics:
- Lambda expressions.
- Functional interfaces.
- Method references.
- Stream API.
- `Optional`.
- Default and static methods in interfaces.
- New Date and Time API.

## 2. Lambda expressions

A lambda is a concise way to provide an implementation of a functional interface.

Traditional anonymous class:

```java
Runnable task = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};
```

Lambda:

```java
Runnable task = () -> System.out.println("Running");
```

General syntax:

```java
(parameters) -> expression
(parameters) -> {
    // statements
}
```

Examples:

```java
(a, b) -> a + b
name -> name.toUpperCase()
() -> System.out.println("Hello")
```

The compiler infers parameter types when the target functional interface provides the required type information.

## 3. Functional interfaces

A functional interface has exactly one abstract method. It may also contain default and static methods.

Use `@FunctionalInterface` to document and let the compiler check the intention.

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

Calculator add = (a, b) -> a + b;
System.out.println(add.calculate(4, 5));
```

Common built-in functional interfaces:

| Interface | Main method | Purpose |
|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | Tests a condition |
| `Function<T, R>` | `R apply(T t)` | Converts a value |
| `Consumer<T>` | `void accept(T t)` | Consumes a value |
| `Supplier<T>` | `T get()` | Supplies a value |
| `UnaryOperator<T>` | `T apply(T t)` | T to T operation |
| `BinaryOperator<T>` | `T apply(T a, T b)` | Two T values to T |

Examples:

```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<String, Integer> length = s -> s.length();
Consumer<String> printer = s -> System.out.println(s);
Supplier<Double> randomValue = () -> Math.random();
```

## 4. Method references

Method references are a shorter form of certain lambdas.

```java
List<String> names = List.of("Aryan", "Riya", "Sam");

names.forEach(name -> System.out.println(name));
names.forEach(System.out::println);
```

Common forms:

```java
ClassName::staticMethod
object::instanceMethod
ClassName::instanceMethod
ClassName::new
```

Examples:

```java
Function<String, Integer> parser = Integer::parseInt;
Supplier<ArrayList<String>> factory = ArrayList::new;
```

A method reference must match the parameter and return types expected by the target functional interface.

## 5. Stream API

A stream represents a sequence of elements that can be processed through a pipeline.

Typical pipeline:
1. Obtain a stream from a collection or another source.
2. Apply intermediate operations such as `filter`, `map` and `sorted`.
3. Finish with a terminal operation such as `collect`, `forEach`, `count` or `reduce`.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);

List<Integer> evenSquares = numbers.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .toList();

System.out.println(evenSquares); // [4, 16, 36]
```

`Stream.toList()` returns an unmodifiable list. If you need a mutable result, use a collector such as `collect(Collectors.toCollection(ArrayList::new))`.

## 6. Intermediate and terminal operations

### Intermediate operations

They return another stream and are generally lazy.

- `filter()`: keeps matching elements.
- `map()`: transforms elements.
- `flatMap()`: maps each element to a stream and flattens the results.
- `distinct()`: removes duplicates.
- `sorted()`: sorts elements.
- `limit(n)`: keeps at most n elements.
- `skip(n)`: skips the first n elements.

### Terminal operations

They produce a result or side effect and consume the stream.

- `forEach()`
- `toList()`
- `collect()`
- `count()`
- `reduce()`
- `min()` and `max()`
- `anyMatch()`, `allMatch()`, `noneMatch()`
- `findFirst()` and `findAny()`

A stream cannot be reused after a terminal operation.

## 7. filter()

Select elements that satisfy a condition.

```java
List<Integer> result = numbers.stream()
    .filter(n -> n > 3)
    .toList();
```

## 8. map()

Transform each element.

```java
List<String> names = List.of("java", "spring", "redis");

List<String> upper = names.stream()
    .map(String::toUpperCase)
    .toList();
```

## 9. flatMap()

Use `flatMap` when each input element produces multiple elements and you want one flattened stream.

```java
List<List<Integer>> nested =
    List.of(List.of(1, 2), List.of(3, 4));

List<Integer> flat = nested.stream()
    .flatMap(List::stream)
    .toList();

// [1, 2, 3, 4]
```

## 10. sorted() and distinct()

```java
List<Integer> values = List.of(4, 2, 4, 1, 2);

List<Integer> result = values.stream()
    .distinct()
    .sorted()
    .toList();

// [1, 2, 4]
```

For custom ordering:

```java
List<String> sortedNames = names.stream()
    .sorted(Comparator.comparingInt(String::length))
    .toList();
```

## 11. reduce()

`reduce` combines stream elements into one result.

```java
int sum = numbers.stream()
    .reduce(0, Integer::sum);
```

The first argument is the identity value. The second is an accumulator operation. For parallel streams, the reduction operation should be associative and satisfy the relevant identity rules.

## 12. collect() and groupingBy()

`collect` gathers stream elements into a result container or summary.

```java
List<String> result = names.stream()
    .filter(name -> name.length() > 3)
    .collect(Collectors.toList());
```

Group values by a property:

```java
Map<Integer, List<String>> byLength = names.stream()
    .collect(Collectors.groupingBy(String::length));
```

Count elements by category:

```java
Map<Integer, Long> countByLength = names.stream()
    .collect(Collectors.groupingBy(
        String::length,
        Collectors.counting()
    ));
```

## 13. Optional

`Optional<T>` represents a value that may or may not be present. It can make absence explicit in APIs and reduce accidental null handling.

```java
Optional<String> name = Optional.of("Aryan");

String value = name.orElse("Unknown");
```

Creation:

```java
Optional<String> a = Optional.of("Java"); // value must be non-null
Optional<String> b = Optional.ofNullable(null); // empty
Optional<String> c = Optional.empty();
```

Useful methods:

```java
optional.isPresent();
optional.isEmpty();
optional.ifPresent(System.out::println);
optional.orElse("default");
optional.orElseGet(() -> "computed default");
optional.orElseThrow();
optional.map(String::toUpperCase);
optional.filter(s -> !s.isBlank());
```

`orElse` evaluates its argument immediately. `orElseGet` evaluates the supplier only when the Optional is empty.

Avoid calling `get()` without checking presence. Optional is generally most useful as a return type; it is not necessary to wrap every field or local variable in Optional.

## 14. Default and static methods in interfaces

Java 8 allowed interfaces to define default and static methods.

```java
interface Vehicle {
    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }

    static void info() {
        System.out.println("Vehicle interface");
    }
}
```

- Implementing classes provide the abstract method.
- Default methods can be inherited or overridden.
- Static interface methods are called using the interface name, e.g. `Vehicle.info()`.

## 15. Date and Time API

The `java.time` package provides immutable and clearer date/time types.

```java
LocalDate date = LocalDate.now();
LocalTime time = LocalTime.now();
LocalDateTime dateTime = LocalDateTime.now();

LocalDate nextWeek = date.plusWeeks(1);
LocalDate previousDay = date.minusDays(1);
```

For a date with a time-zone:

```java
ZonedDateTime nowInZone =
    ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
```

For a moment on the UTC timeline:

```java
Instant now = Instant.now();
```

Formatting:

```java
DateTimeFormatter formatter =
    DateTimeFormatter.ofPattern("dd-MM-yyyy");

String formatted = date.format(formatter);
```

`LocalDateTime` does not contain a time zone. Use `ZonedDateTime` or `Instant` when time-zone or global-timeline semantics matter.

## 16. Parallel streams

A parallel stream may process elements using multiple threads:

```java
long count = numbers.parallelStream()
    .filter(n -> n % 2 == 0)
    .count();
```

Parallel streams are not automatically faster. They can add scheduling and coordination overhead, and shared mutable state can cause bugs. Use them only after considering workload, data size and operation characteristics.

## 17. Common mistakes

- Reusing a stream after a terminal operation.
- Using `map` when flattening nested streams requires `flatMap`.
- Assuming `toList()` always returns a mutable list.
- Using `Optional.get()` without checking.
- Forgetting that `orElse` evaluates its argument eagerly.
- Putting side effects into stream operations unnecessarily.
- Assuming parallel streams always improve performance.
- Treating `LocalDateTime` as if it contains a time zone.

## Quick revision

- Lambda: concise implementation of a functional interface.
- Functional interface: one abstract method.
- Method reference: shorthand for a compatible lambda.
- Stream pipeline: source → intermediate operations → terminal operation.
- `filter` selects; `map` transforms; `flatMap` flattens.
- `reduce` combines; `collect` gathers.
- Optional represents possible absence.
- `java.time` provides modern date/time classes.

## Practice

1. Filter even numbers and square them using streams.
2. Convert a list of names to uppercase.
3. Find the maximum number using streams.
4. Group words by their length.
5. Count word frequency using `groupingBy` and `counting`.
6. Use Optional to provide a default value for a missing name.
7. Format today's date as `dd-MM-yyyy`.
