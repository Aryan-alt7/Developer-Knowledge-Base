# Wrapper Classes in Java

## 1. What are wrapper classes?

Wrapper classes represent primitive values as objects. Each primitive type has a corresponding wrapper class.

| Primitive | Wrapper |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

Example:

```java
int number = 10;
Integer wrapped = Integer.valueOf(number);
```

Wrapper objects are useful when an API requires objects, such as Java collections:

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(10); // autoboxing
```

Generic type arguments cannot be primitive types, so use wrappers such as `Integer`, not `int`.

## 2. Autoboxing and unboxing

**Autoboxing** is the automatic conversion from a primitive to its wrapper object.

**Unboxing** is the automatic conversion from a wrapper object to its primitive value.

```java
int a = 10;
Integer boxed = a; // autoboxing

Integer b = 20;
int primitive = b; // unboxing
```

The compiler inserts the relevant conversion calls.

### Important: null unboxing

A wrapper reference can be `null`. Trying to unbox it causes `NullPointerException`.

```java
Integer value = null;
// int result = value; // NullPointerException
```

Check for `null` before unboxing when null is possible.

## 3. Parsing strings

Use `parseXxx` methods when you need a primitive:

```java
int age = Integer.parseInt("21");
double price = Double.parseDouble("99.50");
boolean active = Boolean.parseBoolean("true");
```

Use `valueOf` when you need a wrapper object:

```java
Integer ageObject = Integer.valueOf("21");
Double priceObject = Double.valueOf("99.50");
```

Invalid numeric text generally causes `NumberFormatException`.

`Boolean.parseBoolean` is different: it returns `true` only when the text equals `"true"` ignoring case; other text returns `false`.

## 4. Converting wrapper values

```java
Integer number = 25;

int a = number.intValue();
long b = number.longValue();
double c = number.doubleValue();

String text = number.toString();
```

Modern Java code often relies on unboxing and `String.valueOf(...)` where appropriate, but explicit conversion methods can make intent clear.

## 5. Comparing wrapper objects

Do not use `==` when you mean numeric/value equality.

```java
Integer x = 1000;
Integer y = 1000;

System.out.println(x == y);      // usually false: reference comparison
System.out.println(x.equals(y)); // true: value comparison
```

Some wrapper values may be cached, so `==` can appear to work for certain values. Never rely on that behaviour for value comparison.

For nullable wrappers, `Objects.equals(x, y)` safely compares values and handles `null`:

```java
boolean same = Objects.equals(x, y);
```

For two non-null numeric wrapper values, unboxing and comparing primitives is also valid.

## 6. Immutability

Wrapper objects are immutable. An operation does not change the existing wrapper object; it produces or uses another value.

```java
Integer count = 10;
count = count + 1;
```

The variable is assigned a new wrapper value; the original object is not mutated.

## 7. Useful constants and methods

```java
int max = Integer.MAX_VALUE;
int min = Integer.MIN_VALUE;

long big = Long.MAX_VALUE;

String binary = Integer.toBinaryString(10);
String hex = Integer.toHexString(255);

int parsed = Integer.parseInt("101");
```

For `Character`:

```java
char ch = 'A';

Character.isLetter(ch);
Character.isDigit(ch);
Character.isWhitespace(ch);
Character.toLowerCase(ch);
Character.toUpperCase(ch);
```

## 8. Common mistakes

- Comparing wrapper values with `==`.
- Unboxing a `null` wrapper.
- Using `Integer.parseInt` when the input may contain invalid text without handling `NumberFormatException`.
- Assuming all wrapper values are cached.
- Using wrapper objects unnecessarily in performance-sensitive primitive calculations.

## Quick revision

- Wrapper classes represent primitive values as objects.
- Autoboxing: primitive to wrapper.
- Unboxing: wrapper to primitive.
- `parseInt` returns `int`; `valueOf` returns `Integer`.
- Wrapper classes are immutable.
- Use `.equals()` or `Objects.equals()` for wrapper value comparison, not `==`.

## Practice

1. Convert a string to an integer and handle invalid input.
2. Find the maximum of an array of `Integer` values, considering possible `null` elements.
3. Explain why comparing two `Integer` objects with `==` can give surprising results.
4. Demonstrate the `NullPointerException` caused by unboxing `null`.
