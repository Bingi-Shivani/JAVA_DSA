# Strings in Java

------------------------------------------------------------------------

## What is a String?

-   A String is a sequence of characters.
-   In Java, String is a predefined class available in the `java.lang`
    package.
-   Strings store text such as names, words, sentences, etc.
-   Strings are immutable in Java --- once a String object is created, it's value cannot be changed.

## Declaring and Initializing Strings

We can create Strings in two ways:

**1. Using String Literal**

``` java
String s = "Hello";
```

**2. Using the new Keyword**

``` java
String s = new String("Hello");
```

## Example Program

``` java
public class Main {
    public static void main(String[] args) {
        String s = "Hello";

        System.out.println(s);
        System.out.println(s.length());
    }
}
```

**Output:**

``` text
Hello
5
```

------------------------------------------------------------------------

## String Pooling

-   The String Pool is a special memory area inside the Java Heap where
    Java stores String literals so that identical strings can reuse the
    same object.
-   The main purpose is to save memory by avoiding duplicate String
    objects.

### Example: Using String Literal

``` java
String s1 = "Hello";
String s2 = "Hello";

System.out.println(s1 == s2);
```

**Output:**

``` text
true
```

**Why?**

-   `s1` creates a String object containing `"Hello"` in the String
    Pool.
-   `s2` checks whether `"Hello"` already exists in the pool.
-   Since it exists, `s2` refers to the same object.

``` text
s1 ──┐
     ├──> [ "Hello" ]
s2 ──┘
```

`s1` and `s2` point to the same memory location, which contains the
value `"Hello"`.

### Example: Using the `new` Keyword

``` java
String s1 = "Hello";
String s2 = new String("Hello");

System.out.println(s1 == s2);
```

**Output:**

``` text
false
```

**Why?**

-   `s1` refers to the pooled `"Hello"` object.
-   `new String("Hello")` explicitly creates a separate String object in
    the heap.
-   Both contain the same text, but they are different objects.

`new` creates a new object in memory, whereas a String literal reuses
the pooled object with the same value when one already exists.

-   **String Literal:** If the same literal already exists in the String
    Pool, Java reuses the existing pooled object.
-   **new String():** Explicitly creates a new String object in the
    heap, separate from the pooled object.

### Comparing References and Values

``` java
String s1 = "Hello";
String s2 = new String("Hello");

System.out.println(s1 == s2);       // Compares object references (instances): false
System.out.println(s1.equals(s2));  // Compares the value: true
```

------------------------------------------------------------------------

## String Immutability

-   Strings in Java are immutable.
-   Immutability means that once a String object is created, its value
    cannot be modified.
-   If we perform any operation that appears to modify a String, Java
    creates a new String object instead of changing the original object.
-   The reference variable can be reassigned to point to another String
    object.
-   Strings are immutable, but String reference variables can be
    reassigned.

### Example

``` java
String s1 = "Hello";
String s2 = s1;

s1 = s1 + " World";

System.out.println(s1); // Hello World
System.out.println(s2); // Hello
```

**Why?**

1.  Initially, both `s1` and `s2` refer to the same String object
    `"Hello"`.
2.  When `s1 = s1 + " World"` executes, Java creates a new String object
    containing `"Hello World"`.
3.  The reference `s1` now points to the new object.
4.  The reference `s2` still points to the original `"Hello"` object.

------------------------------------------------------------------------

## Important Points

1.  Strings are immutable.
2.  String indexing starts from 0.
3.  The `length()` method returns the number of characters.
4.  Strings can contain letters, numbers, symbols and spaces.

### String Pooling

5.  **String Literal:** If the same literal already exists in the String
    Pool, Java reuses the existing pooled object.
6.  **new String():** Explicitly creates a new String object in the
    heap, separate from the pooled object.

### String Immutability

7.  String objects cannot be modified after creation.
8.  Reassigning a String reference does not modify the original object.
9.  The original String object remains unchanged.
10. String immutability helps with security, thread safety and String
    Pool reuse.
11. Strings are immutable, but String reference variables can be
    reassigned.
