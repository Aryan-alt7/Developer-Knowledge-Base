# Strings in Java

## 1. What is a String?

`String` is a class representing a sequence of characters. String objects are **immutable**: once created, their character sequence cannot be changed.

```java
String language = "Java";
language.concat(" Backend");

System.out.println(language); // Java
```

`concat` returns a new string. It does not modify the original.

```java
language = language.concat(" Backend");
System.out.println(language); // Java Backend
```

## 2. Why are Strings immutable?

Immutability is useful because it:
- Makes strings safe to share between different parts of a program.
- Supports the String Pool.
- Helps make strings suitable for values such as file paths, class names and configuration keys.
- Makes their hash code stable, which is useful when strings are keys in hash-based collections.

Immutability does not mean a variable cannot be reassigned. It means the existing String object cannot be modified.

## 3. String creation and the String Pool

```java
String a = "hello";
String b = "hello";
String c = new String("hello");
```

String literals are interned and can share an object from the String Pool. `new String(...)` explicitly creates a distinct String object.

```java
System.out.println(a == b);      // true: same pooled reference
System.out.println(a == c);      // false: different references
System.out.println(a.equals(c)); // true: same content
```

Use `==` to compare references. Use `.equals()` to compare string content.

`intern()` returns the canonical pooled representation of a string:

```java
String pooled = c.intern();
System.out.println(a == pooled); // true
```

## 4. Important String methods

```java
String s = "  Java Backend  ";

s.length();                 // number of UTF-16 code units
s.charAt(2);                // character at index 2
s.substring(2);             // from index 2 to end
s.substring(2, 6);          // start inclusive, end exclusive
s.contains("Java");         // boolean
s.equals("Java");           // content comparison
s.equalsIgnoreCase("java"); // case-insensitive comparison
s.toLowerCase();
s.toUpperCase();
s.trim();                   // removes leading/trailing chars <= U+0020
s.strip();                  // Unicode-aware whitespace stripping
s.replace("Java", "Spring");
s.startsWith("  Java");
s.endsWith("  ");
s.isEmpty();                // length is zero
s.isBlank();                // empty or whitespace-only
```

Strings are indexed by UTF-16 code units. For many everyday English strings this behaves like character indexing, but some Unicode characters use two code units.

## 5. String concatenation

```java
String first = "Aryan";
String message = first + " is learning Java";
```

The `+` operator is convenient. For repeated concatenation in a loop, prefer `StringBuilder`:

```java
StringBuilder result = new StringBuilder();

for (int i = 0; i < 5; i++) {
    result.append(i);
}

String answer = result.toString();
```

## 6. String, StringBuilder and StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutable? | No | Yes | Yes |
| Thread-safe operations? | Immutable object is safe to share | No synchronisation guarantee | Methods are synchronised |
| Typical use | Fixed text | Repeated changes in one thread | Shared mutable text with synchronised methods |

`StringBuffer` synchronisation does not automatically make a larger multi-step operation atomic.

## 7. StringBuilder methods

```java
StringBuilder sb = new StringBuilder("Java");

sb.append(" Notes");       // add at end
sb.insert(4, " Core");     // insert at index
sb.replace(0, 4, "Spring");
sb.delete(0, 6);
sb.reverse();

int length = sb.length();
char ch = sb.charAt(0);
String text = sb.toString();
```

The end index in `replace` and `delete` is exclusive.

## 8. Common interview patterns

### Reverse a string

```java
String s = "hello";
String reversed = new StringBuilder(s).reverse().toString();
```

### Check palindrome

```java
static boolean isPalindrome(String s) {
    int left = 0;
    int right = s.length() - 1;

    while (left < right) {
        if (s.charAt(left) != s.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

### Count character frequency (lowercase English letters)

```java
int[] freq = new int[26];

for (int i = 0; i < s.length(); i++) {
    char ch = s.charAt(i);
    if (ch >= 'a' && ch <= 'z') {
        freq[ch - 'a']++;
    }
}
```

This array approach assumes the input is restricted to lowercase English letters. Use a map or a suitable Unicode-aware approach for a broader character set.

## 9. Common mistakes

- Using `==` instead of `.equals()` for content comparison.
- Expecting methods such as `replace` or `concat` to mutate a String.
- Forgetting that `substring(start, end)` excludes `end`.
- Repeatedly concatenating strings inside a large loop.
- Assuming `length()` always means the number of user-perceived characters.

## Quick revision

- String is immutable.
- String literals can share objects through the String Pool.
- `==` checks reference identity; `.equals()` checks content.
- Use StringBuilder for repeated modifications in typical single-threaded code.
- `substring` uses an inclusive start and exclusive end.

## Practice

1. Reverse a string without using `StringBuilder.reverse()`.
2. Check whether two strings are anagrams.
3. Find the first non-repeating character.
4. Count vowels and consonants.
5. Remove duplicate characters while preserving order.
