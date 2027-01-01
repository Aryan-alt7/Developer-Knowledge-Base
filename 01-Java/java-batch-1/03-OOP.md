# Object-Oriented Programming (OOP) in Java

## 1. What is OOP?

Object-oriented programming organises software around objects that combine state (data) and behaviour (methods).

A **class** is a blueprint. An **object** is an instance of a class.

```java
class Car {
    String brand;

    void start() {
        System.out.println(brand + " started");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car = new Car();
        car.brand = "Toyota";
        car.start();
    }
}
```

## 2. The four main OOP principles

### Encapsulation

Encapsulation bundles data and methods together and controls access to an object's internal state.

```java
class BankAccount {
    private double balance;

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

Why it matters:
- Prevents uncontrolled modification.
- Allows validation at the boundary.
- Hides implementation details.

A getter/setter for every field is not automatically good encapsulation. Expose operations that preserve valid state.

### Inheritance

Inheritance lets a class extend another class and reuse or specialise its behaviour.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

`Dog` inherits accessible members of `Animal`. Java classes support single class inheritance: a class can extend only one class.

Use inheritance when there is a genuine “is-a” relationship. Prefer composition when you only need to reuse functionality.

### Polymorphism

Polymorphism allows code to work with a parent type or interface while the actual object determines overridden instance-method behaviour at runtime.

```java
class Animal {
    void sound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}

Animal animal = new Dog();
animal.sound(); // Bark
```

The reference type controls which members are accessible at compile time. The runtime object determines which overridden instance method executes.

#### Compile-time polymorphism: method overloading

Methods share a name but have different parameter lists.

```java
class Calculator {
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

Changing only the return type is not enough to overload a method.

#### Runtime polymorphism: method overriding

A subclass supplies an implementation of an inherited instance method with a compatible signature.

```java
class Shape {
    double area() {
        return 0;
    }
}

class Circle extends Shape {
    private final double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}
```

Static methods are hidden, not overridden. Private methods are not overridden. Fields are also not polymorphic in the same way as instance methods.

### Abstraction

Abstraction exposes essential behaviour while hiding implementation details. Java provides abstract classes and interfaces.

#### Abstract class

```java
abstract class Payment {
    abstract void pay(double amount);

    void printReceipt() {
        System.out.println("Receipt generated");
    }
}

class CardPayment extends Payment {
    @Override
    void pay(double amount) {
        System.out.println("Paid by card: " + amount);
    }
}
```

An abstract class:
- Cannot be instantiated directly.
- Can contain abstract and concrete methods.
- Can have constructors, fields and instance state.
- Can be extended by one class.

#### Interface

```java
interface Notification {
    void send(String message);
}

class EmailNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

An interface defines a contract. A class can implement multiple interfaces. Interfaces can also contain `default`, `static` and (in modern Java) private helper methods. Interface fields are implicitly `public static final`.

## 3. Constructor

A constructor initialises a new object. Its name matches the class name and it has no return type.

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

- If you declare no constructor, the compiler provides a default no-argument constructor.
- Once you declare a constructor, Java does not automatically add a no-argument constructor.
- Constructors are not inherited and cannot be overridden.
- A constructor can be overloaded.

## 4. `this` and `super`

- `this` refers to the current object.
- `this(...)` invokes another constructor in the same class.
- `super` refers to the superclass portion of the current object.
- `super(...)` invokes a superclass constructor.

A constructor invocation using `this(...)` or `super(...)` must be the first statement in that constructor (subject to newer Java language features and their specific rules).

```java
class Person {
    String name;

    Person(String name) {
        this.name = name;
    }
}

class Employee extends Person {
    int id;

    Employee(String name, int id) {
        super(name);
        this.id = id;
    }
}
```

## 5. Association, aggregation and composition

These describe object relationships:

- **Association:** a general relationship between independent objects.
- **Aggregation:** a weaker whole-part relationship; the part can exist independently of the whole.
- **Composition:** a stronger ownership relationship; the part's lifecycle is typically controlled by the whole.

These are design concepts, not separate Java keywords.

## 6. `final`, `static` and `abstract`

| Keyword | Class | Method | Variable |
|---|---|---|---|
| `final` | Cannot be extended | Cannot be overridden | Can be assigned only once |
| `static` | Not applicable as a top-level class modifier in the same sense; nested classes can be static | Belongs to class | Class variable |
| `abstract` | Cannot be instantiated directly | Declares behaviour for subclasses | Not applicable |

A class cannot be both `abstract` and `final`: one requires extension while the other forbids it.

## 7. `==` and `equals()`

- For primitives, `==` compares values.
- For references, `==` checks whether both references identify the same object.
- `equals()` is a method whose default implementation in `Object` behaves like reference identity; classes can override it to define logical equality.

When overriding `equals()`, also override `hashCode()` consistently. Equal objects must have equal hash codes.

## 8. Object class methods

Every class ultimately extends `Object` (directly or indirectly), except interfaces.

Common methods:
- `toString()`: textual representation.
- `equals(Object obj)`: logical equality when overridden.
- `hashCode()`: hash code consistent with equality.
- `getClass()`: runtime class information.
- `wait()`, `notify()`, `notifyAll()`: coordination methods used with an object's monitor.

## 9. Composition vs inheritance

Example of composition:

```java
class Engine {
    void start() {
        System.out.println("Engine started");
    }
}

class Car {
    private final Engine engine = new Engine();

    void start() {
        engine.start();
    }
}
```

A car **has an** engine, so composition is a natural model. A dog **is an** animal, so inheritance may be appropriate.

## 10. Common interview comparisons

| Overloading | Overriding |
|---|---|
| Usually within one class, can also occur across inheritance | Requires inheritance/interface implementation |
| Different parameter lists | Compatible method signature |
| Resolved at compile time | Runtime dispatch for overridden instance methods |
| Return type alone cannot distinguish overloads | Return type must be same or covariant |

| Abstract class | Interface |
|---|---|
| A class extends one class | A class can implement multiple interfaces |
| Can hold instance state and constructors | Fields are constants (`public static final`) |
| Can have abstract and concrete methods | Can have abstract, default, static and private methods |
| Useful for shared base state/implementation | Useful for defining capabilities/contracts |

## 11. Common mistakes

- Thinking Java supports multiple inheritance of classes.
- Thinking constructors are inherited or overridden.
- Assuming overloading is decided by return type alone.
- Assuming fields are dynamically dispatched like overridden methods.
- Making every field public instead of protecting object invariants.
- Overriding `equals()` without a consistent `hashCode()`.

## Quick revision

- Class = blueprint; object = instance.
- Encapsulation protects state.
- Inheritance models an “is-a” relationship.
- Polymorphism lets a parent/interface reference point to different implementations.
- Abstraction exposes contracts and hides details.
- Prefer composition when the relationship is “has-a”.
- Override `hashCode()` whenever you override `equals()`.

## Practice

1. Create a `Student` class with private fields and validated methods.
2. Create a base `Shape` class and override `area()` in `Circle` and `Rectangle`.
3. Demonstrate method overloading with a calculator.
4. Create an interface `PaymentMethod` and implement two payment types.
5. Explain why `Animal a = new Dog()` calls the `Dog` implementation of an overridden method.
