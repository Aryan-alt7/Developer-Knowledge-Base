# Java Basics

## 1. What is Java?

Java is a high-level, class-based, object-oriented programming language. Java source code is compiled into **bytecode**, which runs on the Java Virtual Machine (JVM).

### Why Java is widely used
- Platform independence through the JVM.
- Strong standard library and mature ecosystem.
- Automatic memory management through garbage collection.
- Static typing and compile-time checks.
- Widely used in backend services, enterprise software and Android development.

## 2. JDK, JRE and JVM

| Term | Meaning | Responsibility |
|---|---|---|
| JVM | Java Virtual Machine | Executes Java bytecode |
| JRE | Java Runtime Environment | JVM plus runtime libraries needed to run Java applications |
| JDK | Java Development Kit | JRE/runtime components plus developer tools such as the compiler |

The JDK is what you install when you want to develop Java applications.

## 3. How a Java program runs

1. Write source code in a `.java` file.
2. The Java compiler (`javac`) compiles it into `.class` bytecode.
3. The JVM loads and executes the bytecode.

```bash
javac Main.java
java Main
```

Example:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

`main` is the conventional entry point:
- `public`: accessible to the launcher.
- `static`: can be called without creating a `Main` object.
- `void`: returns no value.
- `String[] args`: command-line arguments.

## 4. Variables and data types

A variable is a named storage location.

### Primitive types

| Type | Typical use | Example |
|---|---|---|
| `byte` | Small whole numbers | `byte age = 20;` |
| `short` | Whole numbers | `short year = 2027;` |
| `int` | General whole numbers | `int count = 100;` |
| `long` | Larger whole numbers | `long population = 8000000L;` |
| `float` | Decimal values, lower precision | `float price = 12.5f;` |
| `double` | Decimal values, higher precision | `double pi = 3.14159;` |
| `char` | One UTF-16 code unit | `char grade = 'A';` |
| `boolean` | `true` or `false` | `boolean active = true;` |

Do not rely on memorising sizes for every interview question. Understand the range, precision and use case; check the Java documentation when exact details matter.

### Reference types
Classes, arrays, interfaces, enums and records are reference types. A reference variable holds a reference to an object, not the object’s full contents directly.

```java
String name = "Aryan";
int[] numbers = {10, 20, 30};
```

## 5. Type conversion and casting

### Widening conversion
A value is converted to a type that can represent a broader range in the relevant numeric conversion.

```java
int x = 25;
double y = x;
```

### Narrowing conversion
An explicit cast is required and information may be lost.

```java
double price = 19.99;
int roundedDown = (int) price; // 19
```

## 6. Operators

- Arithmetic: `+`, `-`, `*`, `/`, `%`
- Relational: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Logical: `&&`, `||`, `!`
- Assignment: `=`, `+=`, `-=`, `*=`
- Unary: `++`, `--`
- Conditional: `condition ? value1 : value2`

For integer division, the fractional part is discarded:

```java
System.out.println(7 / 2);    // 3
System.out.println(7 / 2.0);  // 3.5
```

## 7. Control flow

```java
if (marks >= 40) {
    System.out.println("Pass");
} else {
    System.out.println("Fail");
}
```

```java
switch (day) {
    case 1 -> System.out.println("Monday");
    case 2 -> System.out.println("Tuesday");
    default -> System.out.println("Other day");
}
```

Loops:

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

int i = 0;
while (i < 5) {
    i++;
}

for (int value : numbers) {
    System.out.println(value);
}
```

Use `break` to exit a loop or switch, and `continue` to skip to the next loop iteration.

## 8. Arrays

Arrays have a fixed length and store elements of one declared type.

```java
int[] arr = {4, 8, 12};
System.out.println(arr[0]);     // 4
System.out.println(arr.length); // 3
```

- Indexing starts at `0`.
- Accessing an invalid index causes `ArrayIndexOutOfBoundsException`.
- A newly created numeric array is initialised with zero values; boolean elements with `false`; reference elements with `null`.

## 9. Methods

A method groups reusable behaviour.

```java
public static int add(int a, int b) {
    return a + b;
}

public static void main(String[] args) {
    int result = add(4, 6);
    System.out.println(result);
}
```

Java is always **pass-by-value**. For object arguments, the value copied is the object reference. A method can mutate the referenced object, but reassigning its local parameter does not reassign the caller's variable.

## 10. Access modifiers

| Modifier | Accessible from |
|---|---|
| `private` | Same class |
| package-private (no keyword) | Same package |
| `protected` | Same package, and subclasses subject to Java access rules |
| `public` | Wherever the declaring type/member is accessible |

Prefer the least permissive access that meets the design.

## 11. `static` and `final`

- `static` members belong to the class rather than each instance.
- `final` variable can be assigned only once.
- `final` method cannot be overridden.
- `final` class cannot be extended.

```java
class Counter {
    static int total = 0;
    final int id;

    Counter(int id) {
        this.id = id;
        total++;
    }
}
```

A `final` reference cannot be made to refer to another object, but the referenced object may still be mutable.

## 12. Common mistakes

- Comparing strings with `==` when content comparison is intended; use `.equals()`.
- Forgetting that integer division truncates the fractional part.
- Accessing arrays outside `0` to `length - 1`.
- Assuming Java passes objects by reference; Java passes reference values by value.
- Confusing `static` with `final`.

## Quick revision

- Java source (`.java`) is compiled into bytecode (`.class`).
- JVM executes bytecode; JDK provides development tools.
- Primitive variables hold primitive values; reference variables refer to objects.
- Arrays have fixed length.
- Java is pass-by-value.
- `static` is class-level; `final` restricts reassignment, overriding or inheritance depending on where it is used.

## Practice

1. Write a program that checks whether a number is even or odd.
2. Find the largest of three numbers.
3. Reverse an array in place.
4. Write a method that returns the factorial of a number.
5. Explain pass-by-value using a small object example.
