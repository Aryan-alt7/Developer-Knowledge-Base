# File Handling in Java

## 1. What is file handling?

File handling means reading data from and writing data to files or other I/O resources.

Java provides several APIs:
- `java.io`: classic streams, readers, writers and file classes.
- `java.nio.file`: modern path and file operations.
- `java.nio`: buffers and channels for lower-level I/O.

For many everyday file tasks, prefer `Path` and `Files` from `java.nio.file`.

## 2. File and Path

`File` is a legacy abstraction representing a file or directory path. `Path` is the newer path abstraction used with the NIO file APIs.

```java
Path path = Path.of("data.txt");

System.out.println(path.getFileName());
System.out.println(path.toAbsolutePath());
System.out.println(Files.exists(path));
```

A `Path` represents a path; it does not necessarily mean that a file exists.

## 3. Create a file

```java
Path path = Path.of("notes.txt");

try {
    Files.createFile(path);
} catch (FileAlreadyExistsException e) {
    System.out.println("File already exists");
} catch (IOException e) {
    System.out.println("Could not create file");
}
```

`Files.createFile` fails if the file already exists.

## 4. Write to a file

Write text:

```java
Path path = Path.of("notes.txt");

try {
    Files.writeString(path, "Learning Java");
} catch (IOException e) {
    e.printStackTrace();
}
```

By default, `writeString` creates the file if it does not exist and replaces existing content. Use explicit options when you need append behaviour.

Append text:

```java
Files.writeString(
    path,
    System.lineSeparator() + "Learning Spring Boot",
    StandardOpenOption.CREATE,
    StandardOpenOption.APPEND
);
```

For repeated or large text output, a buffered writer can be more suitable:

```java
try (BufferedWriter writer = Files.newBufferedWriter(path)) {
    writer.write("First line");
    writer.newLine();
    writer.write("Second line");
}
```

## 5. Read from a file

Read the complete file as a String:

```java
String content = Files.readString(Path.of("notes.txt"));
```

Read all lines:

```java
List<String> lines = Files.readAllLines(Path.of("notes.txt"));
```

For larger files, read line by line:

```java
try (BufferedReader reader =
         Files.newBufferedReader(Path.of("notes.txt"))) {

    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}
```

`readAllLines` loads all lines into memory. For a very large file, streaming line by line is generally more memory-friendly.

## 6. try-with-resources

Readers, writers and streams often hold operating-system resources. Use try-with-resources so they are closed automatically.

```java
try (BufferedReader reader =
         Files.newBufferedReader(Path.of("input.txt"))) {

    System.out.println(reader.readLine());
} catch (IOException e) {
    System.out.println("I/O error: " + e.getMessage());
}
```

The resource must implement `AutoCloseable` (or `Closeable`).

## 7. Copy, move and delete

```java
Path source = Path.of("input.txt");
Path copy = Path.of("copy.txt");
Path destination = Path.of("archive", "input.txt");

Files.copy(source, copy, StandardCopyOption.REPLACE_EXISTING);

Files.createDirectories(destination.getParent());
Files.move(source, destination, StandardCopyOption.REPLACE_EXISTING);

Files.deleteIfExists(copy);
```

- `createDirectory` creates one directory and requires its parent to exist.
- `createDirectories` creates missing parent directories too.
- `delete` fails if the path does not exist.
- `deleteIfExists` does nothing if the path is absent.

Move operations may not be atomic across different file systems. Use `StandardCopyOption.ATOMIC_MOVE` only when the file system supports it and handle failure appropriately.

## 8. Check file properties

```java
Path path = Path.of("notes.txt");

boolean exists = Files.exists(path);
boolean regularFile = Files.isRegularFile(path);
boolean directory = Files.isDirectory(path);
long size = Files.size(path);
```

These checks can become stale if the file system changes between checking and using a path. Handle I/O exceptions around the actual operation.

## 9. Byte streams and character streams

### Byte streams

Use byte streams for binary data such as images, PDFs and audio.

- `InputStream`
- `OutputStream`
- `FileInputStream`
- `FileOutputStream`
- `BufferedInputStream`
- `BufferedOutputStream`

Example:

```java
try (InputStream in = Files.newInputStream(Path.of("source.bin"));
     OutputStream out = Files.newOutputStream(Path.of("copy.bin"))) {

    byte[] buffer = new byte[8192];
    int bytesRead;

    while ((bytesRead = in.read(buffer)) != -1) {
        out.write(buffer, 0, bytesRead);
    }
}
```

### Character streams

Use readers and writers for text.

- `Reader`
- `Writer`
- `FileReader`
- `FileWriter`
- `BufferedReader`
- `BufferedWriter`

Text encoding matters. Prefer specifying a charset explicitly when the file's encoding is part of the format or contract.

```java
try (BufferedReader reader = Files.newBufferedReader(
        Path.of("notes.txt"), StandardCharsets.UTF_8)) {
    System.out.println(reader.readLine());
}
```

## 10. Serialization

Java object serialization converts an object graph into a byte representation that can be stored or transmitted.

A class traditionally opts in by implementing `Serializable`:

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;

    private String name;
    private int age;
}
```

Serialization uses `ObjectOutputStream`; deserialization uses `ObjectInputStream`.

**Security warning:** Do not deserialize untrusted data with Java native serialization. It can enable dangerous gadget-chain attacks. For APIs and persistent data, safer explicit formats such as JSON are often preferable, with suitable validation.

## 11. File handling exceptions

Common exceptions:
- `IOException`: general I/O failure.
- `FileNotFoundException`: a file cannot be found/opened by a relevant legacy API.
- `NoSuchFileException`: NIO path does not exist for an operation.
- `AccessDeniedException`: access is denied.
- `FileAlreadyExistsException`: create operation targets an existing path.

Many file APIs declare `IOException`, so handle it or declare it with `throws`.

## 12. Common mistakes

- Forgetting to close streams/readers/writers.
- Reading a huge file entirely into memory without considering its size.
- Using character streams for binary data.
- Assuming a `Path` means the file exists.
- Ignoring character encoding.
- Assuming a file existence check guarantees the next operation will succeed.
- Deserializing data from untrusted sources.

## Quick revision

- Prefer `Path` and `Files` for common modern file operations.
- Use byte streams for binary data and character streams for text.
- Use buffering for efficient sequential I/O.
- Use try-with-resources to close resources.
- `readString` reads text; `readAllLines` loads all lines; `newBufferedReader` supports line-by-line reading.
- Never deserialize untrusted Java object streams.

## Practice

1. Create a text file and write three lines.
2. Read the file line by line and count its lines.
3. Copy a file to another path and then delete the copy.
4. Append text without overwriting existing content.
5. Copy a binary file using a byte buffer.
6. Explain why try-with-resources is preferred over manually closing a reader.
