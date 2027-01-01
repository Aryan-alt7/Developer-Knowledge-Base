# Generics in Java

## 1. What are Generics?

Generics let classes, interfaces and methods work with types supplied as parameters. They improve compile-time type checking and reduce explicit casting.

Without generics:

```java
List values = new ArrayList();
values.add("Java");
String language = (String) values.get(0);
```

With generics:

```java
List<String> values = new ArrayList<>();
values.add("Java");
String language = values.get(0);
```

The compiler can detect many type mistakes before the program runs.

## 2. Generic classes

A type parameter is declared inside angle brackets.

```java
class Box<T> {
    private T value;

    public void set(T value) {
        this.value = value;
    }

    public T get() {
        return value;
    }
}

Box<String> box = new Box<>();
box.set("Hello");
String text = box.get();
```

`T` is a convention for “type”; it can be another valid identifier.

Common naming conventions:
- `T`: type
- `E`: element
- `K`: key
- `V`: value
- `N`: number

## 3. Multiple type parameters

```java
class Pair<K, V> {
    private final K key;
    private final V value;

    Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    K getKey() {
        return key;
    }

    V getValue() {
        return value;
    }
}

Pair<String, Integer> pair = new Pair<>("age", 21);
```

## 4. Generic methods

A generic method declares its own type parameter before its return type.

```java
static <T> void printArray(T[] array) {
    for (T item : array) {
        System.out.println(item);
    }
}

String[] names = {"A", "B"};
Integer[] numbers = {1, 2, 3};

printArray(names);
printArray(numbers);
```

A method's type parameter is independent of any type parameter declared by its containing class.

## 5. Bounded type parameters

Use `extends` to restrict a type parameter to a type and its subtypes. For type parameters, `extends` can also express an interface bound.

```java
static <T extends Number> double sum(T a, T b) {
    return a.doubleValue() + b.doubleValue();
}
```

Multiple bounds use `&`. If one bound is a class, it must come first:

```java
<T extends Number & Comparable<T>>
```

## 6. Wildcards

A wildcard `?` means an unknown type.

### Unbounded wildcard

```java
static void printAll(List<?> items) {
    for (Object item : items) {
        System.out.println(item);
    }
}
```

This method can read values as `Object`. You generally cannot add a non-null value to `List<?>`, because its actual element type is unknown.

### Upper-bounded wildcard: `? extends T`

```java
static double total(List<? extends Number> values) {
    double sum = 0;

    for (Number value : values) {
        sum += value.doubleValue();
    }

    return sum;
}
```

This accepts lists of `Number` or its subclasses. It is useful when a method primarily reads values as the upper-bound type.

### Lower-bounded wildcard: `? super T`

```java
static void addIntegers(List<? super Integer> values) {
    values.add(10);
    values.add(20);
}
```

This accepts a list whose element type is `Integer` or one of its supertypes. Values of type `Integer` can safely be added; values read from it are only safely treated as `Object`.

## 7. PECS rule

**Producer Extends, Consumer Super**

- If a structure produces values for your code to read, consider `? extends T`.
- If your code consumes values by adding `T` objects to it, consider `? super T`.

Example:

```java
static <T> void copy(
        List<? extends T> source,
        List<? super T> destination) {

    for (T item : source) {
        destination.add(item);
    }
}
```

The source produces `T` values; the destination consumes them.

## 8. Generics and primitive types

Generic type arguments must be reference types, not primitive types.

```java
List<Integer> numbers = new ArrayList<>(); // valid
// List<int> numbers = new ArrayList<>();  // invalid
```

Use wrapper classes such as `Integer`, `Double` and `Boolean`. Java supports autoboxing and unboxing:

```java
Integer boxed = 10; // int -> Integer
int primitive = boxed; // Integer -> int
```

Unboxing a `null` wrapper causes `NullPointerException`.

## 9. Type erasure

Java implements generics primarily through type erasure. Generic type information is largely removed during compilation, with compiler-generated casts and bridge methods used where needed.

Consequences:
- You cannot write `new T()`.
- You cannot create `new T[10]` directly.
- You cannot use primitive type arguments.
- You generally cannot check `value instanceof List<String>` at runtime.
- You cannot overload methods whose signatures become the same after erasure.

For example, `List<String>` and `List<Integer>` are not distinct runtime classes.

## 10. Generic interfaces

```java
interface Repository<T> {
    void save(T item);
    T findById(int id);
}

class UserRepository implements Repository<String> {
    @Override
    public void save(String item) {
        System.out.println("Saved " + item);
    }

    @Override
    public String findById(int id) {
        return "User-" + id;
    }
}
```

A generic interface can be implemented with a concrete type or with type parameters carried forward.

## 11. Raw types

A raw type omits generic type arguments:

```java
List raw = new ArrayList();
raw.add("Java");
raw.add(100);
```

Raw types bypass much of generic type checking and can cause runtime `ClassCastException`. Avoid them in new code unless interacting with legacy APIs.

## 12. Common mistakes

- Trying to use primitive types as generic arguments.
- Assuming `List<Integer>` is a subtype of `List<Number>`; it is not.
- Adding arbitrary values to `List<? extends Number>`.
- Treating values read from `List<? super Integer>` as `Integer` without a cast.
- Trying to instantiate `new T()`.
- Using raw types unnecessarily.

## Quick revision

- Generics provide compile-time type safety and reusable code.
- `<T>` declares a type parameter.
- `<T extends SomeType>` places an upper bound.
- `? extends T` is useful for producers/readers.
- `? super T` is useful for consumers/writers.
- PECS = Producer Extends, Consumer Super.
- Java generics use type erasure.

## Practice

1. Create a generic `Box<T>` class.
2. Write a generic method to swap two elements in an array.
3. Write a method that accepts a list of any subtype of `Number` and returns its sum.
4. Write a method that adds integers to a `List<? super Integer>`.
5. Explain why `List<Integer>` cannot be assigned to `List<Number>`.
