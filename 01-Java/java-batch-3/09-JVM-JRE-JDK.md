# JVM, JRE and JDK

## 1. JVM

The **Java Virtual Machine (JVM)** is an abstract machine that executes Java bytecode. Different platforms can have different JVM implementations, allowing the same bytecode to run on compatible environments.

The JVM is responsible for areas such as:
- Class loading.
- Bytecode verification and linking.
- Runtime execution.
- Memory management and garbage collection.
- Thread and runtime support.

## 2. JRE

The **Java Runtime Environment (JRE)** is the runtime environment needed to run Java applications. Conceptually, it includes a JVM and the libraries/runtime components required by the application.

Modern Java distributions and deployment practices do not always provide a separately packaged JRE. A runtime image can be created for an application using tools such as `jlink`.

## 3. JDK

The **Java Development Kit (JDK)** includes the runtime plus tools for developing Java programs.

Common tools include:
- `javac`: Java compiler.
- `java`: launches Java applications.
- `jar`: creates and manages JAR files.
- `javadoc`: generates API documentation.
- `jshell`: interactive Java shell.
- `jdb`: debugger.

For Java development, install a JDK.

## 4. Relationship

```text
JDK
├── Development tools (javac, jar, javadoc, ...)
└── Runtime components
    └── JVM
```

This is a conceptual relationship; the exact packaging varies across modern Java distributions.

## 5. Compilation and execution flow

```text
Main.java
   |
   | javac
   v
Main.class (bytecode)
   |
   | java launcher
   v
JVM loads, verifies, links and executes bytecode
```

Commands:

```bash
javac Main.java
java Main
```

For a source file containing a public class `Main`, the filename should be `Main.java`.

## 6. Class loading

The JVM loads classes when they are needed.

The broad class-loading stages are:
1. **Loading:** locate the binary representation and create the class in the JVM.
2. **Linking:** verify bytecode, prepare static storage and resolve symbolic references as required.
3. **Initialisation:** execute class initialisation code, including static initialisers and static field initialisers in the defined order.

Class loaders are involved in loading classes. Java has built-in platform/application loading mechanisms, and applications can define custom class loaders.

## 7. Bytecode verification

The verifier checks bytecode for structural and type-safety properties before execution. This is one part of the JVM's safety model.

Verification does not mean that a program is free from all bugs or security issues.

## 8. Interpreter and JIT compiler

A JVM may execute bytecode using interpretation and compile frequently executed code into native machine code using a Just-In-Time (JIT) compiler.

A simplified view:
- Interpreter executes bytecode instructions.
- JIT compiler compiles hot code paths to native code.
- Runtime profiling can help the JVM optimise frequently executed code.

This helps Java combine portability with high performance. Exact strategies depend on the JVM implementation and runtime configuration.

## 9. JVM memory areas

Important runtime areas include:

| Area | Main purpose |
|---|---|
| Heap | Object and array allocation |
| Java stacks | Per-thread frames for method execution |
| Method area (JVM specification concept) | Runtime class structure and method data |
| Metaspace (HotSpot implementation) | Class metadata stored in native memory |
| PC register | Tracks the current JVM instruction per thread |
| Native method stacks | Support for native method execution |

The JVM specification defines the method area conceptually; HotSpot uses Metaspace for class metadata. Do not treat these terms as interchangeable implementation details across every JVM.

## 10. JAR files

A JAR (Java Archive) packages classes and resources in an archive format.

Create a JAR:

```bash
jar --create --file app.jar --main-class Main Main.class
```

Run an executable JAR:

```bash
java -jar app.jar
```

A JAR can include a manifest that specifies metadata such as the main class.

## 11. Check your Java installation

```bash
java -version
javac -version
```

If `java` works but `javac` is unavailable, you may have only a runtime installation or your JDK's `bin` directory may not be correctly configured in `PATH`.

## 12. Common interview questions

**Q: Why is Java platform independent?**

Java source is compiled to bytecode. A compatible JVM for the target platform can execute that bytecode.

**Q: Is Java fully interpreted?**

No. JVMs commonly combine interpretation and JIT compilation.

**Q: What is the difference between JDK, JRE and JVM?**

JDK provides development tools and runtime components; JRE describes the runtime environment; JVM executes bytecode.

**Q: What is class loading?**

It is the process through which the JVM loads class definitions when required, then links and initialises them according to JVM rules.

**Q: What is JIT?**

Just-In-Time compilation turns frequently executed bytecode into native machine code at runtime to improve performance.

## Quick revision

- JVM executes bytecode.
- JRE is the runtime environment.
- JDK is used to develop Java applications and includes development tools.
- `javac` compiles `.java` source into bytecode.
- JVM class loading includes loading, linking and initialisation.
- JVMs can use both interpretation and JIT compilation.
- JAR packages Java classes and resources.

## Practice

1. Explain the path from a `.java` file to program execution.
2. List five tools included in a JDK.
3. Explain the difference between class loading and class initialisation.
4. Explain why the JVM uses a JIT compiler.
5. Compare heap, Java stack and Metaspace.
