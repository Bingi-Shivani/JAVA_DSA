# String Methods in Java

The String class in Java provides several built-in methods to perform operations on strings, such as finding characters, extracting substrings, comparing strings, searching and replacing characters.

## 1. length()

- Returns the total number of characters present in a String.
- Counts letters, numbers, spaces and special characters.

**Syntax:**
```java
s.length()
```

**Example:**
```java
String s = "Hello World";
System.out.println(s.length());
```

**Output:**
```text
11
```

**Important Points:**
1. Returns an integer (`int`).
2. Counts spaces and special characters too.
3. Strings use `length()`, whereas arrays use `length` (without parentheses).

## 2. charAt()

- Returns the character present at a specified index in a String.
- String indexing starts from 0.

**Syntax:**
```java
s.charAt(index)
```

**Example:**
```java
String s = "Java";

System.out.println(s.charAt(0));
System.out.println(s.charAt(2));
```

**Output:**
```text
J
v
```

**Important Points:**
1. Returns a character (`char`).
2. The last character is at index `s.length() - 1`.
3. An invalid index causes `StringIndexOutOfBoundsException`.

## 3. substring()

- Extracts a portion of a String.
- Returns a new String containing the specified characters.

**Syntax:**

```java
s.substring(startIndex)
s.substring(startIndex, endIndex)
```

**Example:**
```java
String s = "Programming";

System.out.println(s.substring(3));
System.out.println(s.substring(0, 4));
```

**Output:**
```text
gramming
Prog
```

**Important Points:**
1. The starting index is included.
2. The ending index is excluded.
3. `substring(startIndex)` extracts characters from the starting index to the end.
4. Invalid indices cause `StringIndexOutOfBoundsException`.

## 4. equals()

- Compares the contents of two Strings.
- Returns `true` if both Strings contain the same characters in the same order.

**Syntax:**
```java
s1.equals(s2)
```

**Example:**
```java
String s1 = "Java";
String s2 = "Java";
String s3 = "Python";

System.out.println(s1.equals(s2));
System.out.println(s1.equals(s3));
```

**Output:**
```text
true
false
```

**Important Points:**
1. It compares String contents, not object references.
2. It is case-sensitive.
3. Returns a boolean value.

## 5. equalsIgnoreCase()

- Compares two Strings without considering uppercase and lowercase differences.

**Syntax:**
```java
s1.equalsIgnoreCase(s2)
```

**Example:**
```java
String s1 = "JAVA";
String s2 = "java";

System.out.println(s1.equalsIgnoreCase(s2));
```

**Output:**
```text
true
```

## 6. compareTo()

- Compares two Strings lexicographically (dictionary-like character order).
- Returns an integer based on the comparison.

**Syntax:**
```java
s1.compareTo(s2)
```

**Example:**
```java
String s1 = "Apple";
String s2 = "Banana";
String s3 = "Apple";

System.out.println(s1.compareTo(s2));
System.out.println(s2.compareTo(s1));
System.out.println(s1.compareTo(s3));
```

**Output:**
```text
-1
1
0
```

**Important Points:**
1. Returns 0 if both Strings are equal.
2. Returns a negative value if the first String is lexicographically smaller.
3. Returns a positive value if the first String is lexicographically greater.
4. It is case-sensitive.
5. The exact non-zero result is not necessarily -1 or 1.

## 7. contains()

- Checks whether a String contains a specified sequence of characters.
- Returns `true` if the sequence is found; otherwise, returns `false`.

**Syntax:**
```java
s.contains("sequence")
```

**Example:**
```java
String s = "Hello World";

System.out.println(s.contains("World"));
System.out.println(s.contains("Java"));
```

**Output:**
```text
true
false
```

## 8. startsWith()

- Checks whether a String starts with a specified prefix.

**Syntax:**
```java
s.startsWith("prefix")
```

**Example:**
```java
String s = "Programming";

System.out.println(s.startsWith("Pro"));
System.out.println(s.startsWith("Java"));
```

**Output:**
```text
true
false
```

## 9. endsWith()

- Checks whether a String ends with a specified suffix.

**Syntax:**
```java
s.endsWith("suffix")
```

**Example:**
```java
String s = "Programming";

System.out.println(s.endsWith("ing"));
System.out.println(s.endsWith("Pro"));
```

**Output:**
```text
true
false
```

## 10. indexOf()

- Returns the index of the first occurrence of a specified character or substring.
- Returns -1 if the character or substring is not found.

**Syntax:**
```java
s.indexOf('character')
s.indexOf("substring")
```

**Example:**
```java
String s = "Programming";

System.out.println(s.indexOf('g'));
System.out.println(s.indexOf("gram"));
System.out.println(s.indexOf('z'));
```

**Output:**
```text
3
3
-1
```

**Important Points:**
1. Returns the first occurrence.
2. Indexing starts from 0.
3. Returns -1 if not found.
4. Can also accept a starting index: `s.indexOf('g', 4)`.

## 11. lastIndexOf()

- Returns the index of the last occurrence of a specified character or substring.
- Returns -1 if it is not found.

**Syntax:**
```java
s.lastIndexOf('character')
s.lastIndexOf("substring")
```

**Example:**
```java
String s = "Programming";

System.out.println(s.lastIndexOf('g'));
System.out.println(s.lastIndexOf('m'));
```

**Output:**
```text
10
7
```

## 12. toCharArray()

- Converts a String into a character array (`char[]`).
- Useful when we need to process individual characters.

**Syntax:**
```java
s.toCharArray()
```

**Example:**
```java
String s = "Java";

char[] arr = s.toCharArray();

for(int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

**Output:**
```text
J
a
v
a
```

**Important Point:**

Changes made to the character array do not modify the original String.

## 13. toLowerCase()

- Converts all uppercase letters in a String into lowercase letters.

**Syntax:**
```java
s.toLowerCase()
```

**Example:**
```java
String s = "HELLO JAVA";

System.out.println(s.toLowerCase());
```

**Output:**
```text
hello java
```

## 14. toUpperCase()

- Converts all lowercase letters in a String into uppercase letters.

**Syntax:**
```java
s.toUpperCase()
```

**Example:**
```java
String s = "hello java";

System.out.println(s.toUpperCase());
```

**Output:**
```text
HELLO JAVA
```

**Important Point:**

Both `toLowerCase()` and `toUpperCase()` return new Strings. They do not modify the original String.

## 15. trim()

- Removes leading and trailing whitespace (according to Java's `trim()` rules).
- Does not remove spaces between words.

**Syntax:**
```java
s.trim()
```

**Example:**
```java
String s = "   Hello Java   ";

System.out.println(s.trim());
```

**Output:**
```text
Hello Java
```

## 16. replace()

- Replaces all occurrences of a specified character or literal character sequence with another character or sequence.
- Returns a new String.

**Syntax:**
```java
s.replace(oldChar, newChar)
s.replace(oldString, newString)
```

**Example:**
```java
String s = "banana";

System.out.println(s.replace('a', 'o'));
System.out.println(s.replace("ban", "man"));
```

**Output:**
```text
bonono
manana
```

## 17. replaceAll()

- Replaces every substring matching a specified regular expression (regex) with another String.

**Syntax:**
```java
s.replaceAll(regex, replacement)
```

**Example:**
```java
String s = "Java123Programming456";

System.out.println(s.replaceAll("[0-9]", ""));
```

**Output:**
```text
JavaProgramming
```

**Important Points:**
1. Uses regular expressions.
2. Replaces all matching occurrences.
3. For simple literal replacements, prefer `replace()`.

## 18. split()

- Splits a String into multiple parts based on a specified delimiter.
- Returns an array of Strings (`String[]`).

**Syntax:**
```java
s.split("delimiter")
```

**Example:**
```java
String s = "Java,Python,C++";

String[] arr = s.split(",");

for(int i = 0; i < arr.length; i++) {
    System.out.println(arr[i]);
}
```

**Output:**
```text
Java
Python
C++
```

**Important Points:**
1. Returns a String array.
2. The delimiter is treated as a regular expression.
3. To split on a literal dot (`.`), use `s.split("\\.")`.
4. By default, trailing empty strings are discarded.

## 19. isEmpty()

- Checks whether a String has zero characters.
- Returns `true` if its length is 0.

**Syntax:**
```java
s.isEmpty()
```

**Example:**
```java
String s1 = "";
String s2 = "Java";

System.out.println(s1.isEmpty());
System.out.println(s2.isEmpty());
```

**Output:**
```text
true
false
```

**Important Point:**

A String containing spaces is not empty.

## 20. isBlank() (Java 11 onwards)

- Checks whether a String is empty or contains only whitespace characters.
- Returns `true` if it contains no characters or only whitespace.

**Syntax:**
```java
s.isBlank()
```

**Example:**
```java
String s1 = "";
String s2 = "   ";
String s3 = "Java";

System.out.println(s1.isBlank());
System.out.println(s2.isBlank());
System.out.println(s3.isBlank());
```

**Output:**
```text
true
true
false
```

## 21. String.join()

- Joins multiple Strings using a specified delimiter.
- Returns a single String.

**Syntax:**
```java
String.join(delimiter, elements)
```

**Example:**
```java
String result = String.join("-", "Java", "Python", "C++");

System.out.println(result);
```

**Output:**
```text
Java-Python-C++
```

## 22. String.valueOf()

- Converts different data types into their String representation.

**Syntax:**
```java
String.valueOf(value)
```

**Example:**
```java
int n = 123;
String s = String.valueOf(n);

System.out.println(s);
```

**Output:**
```text
123
```

**Important Point:**

The result is a String, not an integer.

## 23. intern()

- Returns the canonical representation of a String from the String Pool.
- If an equal String already exists in the pool, it returns that pooled reference.
- Otherwise, it adds the String to the pool.

**Syntax:**
```java
s.intern()
```

**Example:**
```java
String s1 = new String("Java");
String s2 = s1.intern();

System.out.println(s1 == s2);
```

**Output:**
```text
false
```

**Explanation:**

- `s1` refers to the separately created String object.
- `s2` refers to the pooled String object.
- Both contain the same value, but their references are different.

---

# Quick Revision Table



 `length()` ---> Returns String length 
 `charAt()` ---> Returns character at an index 
 `substring()` ---> Extracts part of a String 
 `equals()` ---> Compares String contents 
 `equalsIgnoreCase()` ---> Compares ignoring case 
 `compareTo()` ---> Lexicographical comparison 
 `contains()` ---> Checks for a sequence 
 `startsWith()` ---> Checks the beginning 
 `endsWith()` ---> Checks the ending 
 `indexOf()` ---> Finds first occurrence 
 `lastIndexOf()` ---> Finds last occurrence 
 `toCharArray()` ---> Converts String to char array 
 `toLowerCase()` ---> Converts to lowercase 
 `toUpperCase()` ---> Converts to uppercase 
 `trim()` ---> Removes leading/trailing basic whitespace 
 `replace()` ---> Replaces literal characters/sequences 
 `replaceAll()` ---> Replaces regex matches 
 `split()` ---> Splits String into an array 
 `isEmpty()` ---> Checks zero length 
 `isBlank()` ---> Checks empty/whitespace-only String |
 `String.join()` ---> Joins multiple Strings 
 `String.valueOf()` ---> Converts values to String 
 `intern()` ---> Gets pooled String reference 

# Important Notes for DSA

1. Strings are immutable. String methods do not modify the original String.
2. Always remember that String indexing starts from 0.
3. `substring(start, end)` excludes the ending index.
4. `indexOf()` returns -1 when an element is not found.
5. `charAt()` returns `char`, whereas `substring()` returns `String`.
6. `split()` returns a String array.
7. Use `equals()` to compare String contents, not `==`.
8. Use `toCharArray()` when you need to process characters individually.
