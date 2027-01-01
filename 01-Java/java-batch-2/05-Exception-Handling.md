# Exception Handling in Java

## 1. What is an exception?

An exception is an event that disrupts the normal flow of a program. Java represents exceptions and errors as objects in the `Throwable` hierarchy.

Exception handling lets code respond to certain failures instead of allowing them to terminate the current flow unexpectedly.

## 2. Throwable hierarchy

```text
Object
  └── Throwable
      ├── Error
      └── Exception
          ├── RuntimeException
          └── Other checked exceptions
```

- `Error`: serious problems generally not intended to be handled by ordinary application code.
- Checked exceptions: compiler requires them to be caught or declared, except for `RuntimeException` and its subclasses.
- Unchecked exceptions: `RuntimeException` and its subclasses; compiler does not require catch/declare.

Examples:
- Checked: `IOException`, `SQLException`.
- Unchecked: `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`.

## 3. try and catch

```java
try {
    int result = 10 / 0;
    System.out.println(result);
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero");
}
```

Put code that may fail in the `try` block and handle the relevant exception in `catch`.

Catch specific exception types where possible. Avoid catching `Exception` just to hide a failure.

## 4. Multiple catch blocks

```java
try {
    // risky operation
} catch (NumberFormatException e) {
    System.out.println("Invalid number");
} catch (IllegalArgumentException e) {
    System.out.println("Invalid argument");
}
```

Catch blocks are checked from top to bottom. A broader exception type must not appear before a more specific type that it would already catch.

Multi-catch is useful for unrelated exception types with the same handling:

```java
try {
    // operation
} catch (IOException | SQLException e) {
    System.out.println(e.getMessage());
}
```

## 5. finally

A `finally` block normally runs whether the `try` block completes normally or an exception is handled or propagates.

```java
try {
    System.out.println("Work");
} catch (Exception e) {
    System.out.println("Handled");
} finally {
    System.out.println("Cleanup");
}
```

Use `finally` for cleanup that must happen after a try/catch. Avoid relying on it for guaranteed execution during JVM termination or process crashes.

## 6. throw and throws

### throw

`throw` actually throws an exception object.

```java
static void validateAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("Age must be at least 18");
    }
}
```

### throws

`throws` declares that a method may pass specified checked exceptions to its caller.

```java
static String readFile(String path) throws IOException {
    return Files.readString(Path.of(path));
}
```

`throw` is used in a method body; `throws` is part of a method declaration.

## 7. Custom exceptions

Create a custom exception when a domain-specific failure deserves a clear type.

Checked custom exception:

```java
class InsufficientBalanceException extends Exception {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

Unchecked custom exception:

```java
class InvalidOrderException extends RuntimeException {
    public InvalidOrderException(String message) {
        super(message);
    }
}
```

Choose checked versus unchecked based on whether callers are expected to recover from the condition and on the API design. Do not create custom exception classes for every minor validation.

## 8. try-with-resources

Use try-with-resources for objects that implement `AutoCloseable`. Java closes them automatically when leaving the block, including when an exception occurs.

```java
try (BufferedReader reader =
         Files.newBufferedReader(Path.of("data.txt"))) {
    System.out.println(reader.readLine());
} catch (IOException e) {
    System.out.println("File operation failed: " + e.getMessage());
}
```

Resources are closed in reverse order of declaration.

## 9. Exception propagation

If a method does not handle an exception, it propagates to its caller. The JVM searches up the call stack for a matching handler.

```java
static void third() {
    int x = 10 / 0;
}

static void second() {
    third();
}

static void first() {
    second();
}
```

If no suitable handler is found, the thread terminates after the uncaught exception is reported.

## 10. Useful methods

```java
try {
    // operation
} catch (Exception e) {
    e.getMessage();       // message, may be null
    e.toString();         // type and message
    e.printStackTrace();  // stack trace to standard error
}
```

In production applications, use a logging framework rather than relying on `printStackTrace()`.

## 11. Best practices

- Catch exceptions you can meaningfully handle.
- Preserve the original cause when wrapping an exception.
- Do not silently swallow exceptions.
- Do not use exceptions for ordinary control flow.
- Validate inputs at clear boundaries.
- Include useful context in error messages, without exposing secrets.
- Prefer try-with-resources for closeable resources.
- Do not catch `Throwable` in normal application logic.

Example of preserving a cause:

```java
try {
    // call lower-level operation
} catch (IOException e) {
    throw new IllegalStateException("Could not load configuration", e);
}
```

## 12. Common mistakes

- Writing `catch` for a checked exception that the try block cannot throw.
- Catching a parent exception before its child.
- Returning from `finally`, which can suppress a return or exception from the try/catch.
- Ignoring an exception without logging or handling it.
- Confusing `throw` with `throws`.
- Assuming every exception is checked.

## Quick revision

- `Throwable` is the root of Java's throwable hierarchy.
- Checked exceptions must be caught or declared.
- Runtime exceptions are unchecked.
- `throw` throws; `throws` declares.
- `finally` is for cleanup; try-with-resources is preferred for `AutoCloseable`.
- Preserve causes when wrapping exceptions.

## Practice

1. Parse a number from user input and handle invalid input.
2. Create a checked custom exception for an invalid bank transaction.
3. Read a file using try-with-resources.
4. Write a method that declares `IOException` and handle it in the caller.
5. Explain the difference between `Error`, checked exceptions and runtime exceptions.
