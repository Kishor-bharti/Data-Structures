# Core Java Collections Framework (Equivalent to STL)

## Core Collection Types

- **Array**
  - Native arrays in Java  
  - Fixed size  
  - Stored in contiguous memory  
  - Example: `int[] arr = new int[10];`

- **String**
  - Immutable sequence of characters  
  - Part of `java.lang`  
  - Mutable alternatives: `StringBuilder`, `StringBuffer`

- **ArrayList**
  - Dynamic array  
  - Fast random access  
  - Equivalent to `vector` in C++

- **Stack**
  - LIFO structure  
  - Legacy class (extends `Vector`)  
  - Recommended alternative: `Deque`

- **Queue**
  - FIFO structure  
  - Implemented via interfaces  
  - Common implementations: `LinkedList`, `ArrayDeque`

- **Deque**
  - Double-ended queue  
  - Can act as stack or queue  
  - Implemented using `ArrayDeque`, `LinkedList`

- **PriorityQueue**
  - Heap-based queue  
  - By default, min-heap  
  - Custom ordering using `Comparator`

- **LinkedList**
  - Doubly linked list  
  - Implements both `List` and `Deque`  
  - Slower random access, faster insert/delete

- **Set**
  - Stores unique elements  
  - No indexing  
  - Common implementations: `HashSet`, `LinkedHashSet`, `TreeSet`

- **HashSet**
  - Unordered  
  - Uses hashing  
  - Similar to `unordered_set` in C++

- **TreeSet**
  - Ordered set  
  - Implemented using Red-Black Tree  
  - Similar to `set` in C++

- **Map**
  - Stores key-value pairs  
  - Keys are unique  

- **HashMap**
  - Unordered key-value storage  
  - Uses hashing  
  - Similar to `unordered_map` in C++

- **TreeMap**
  - Ordered map  
  - Implemented using Red-Black Tree  
  - Similar to `map` in C++

- **LinkedHashMap**
  - Maintains insertion order  

- **Pair (No direct built-in)**
  - Common alternatives:
    - `AbstractMap.SimpleEntry<K, V>`
    - Custom class
    - `Map.Entry`

- **Tuple (No direct built-in)**
  - Achieved using:
    - Custom classes
    - Records (Java 16+)
    - Third-party libraries

---

## Java Common Imports (Comparable to `<bits/stdc++.h>`)

Java does **not** have a single mega-header like C++.  
Instead, it relies on packages.

```java
import java.util.*;
import java.io.*;
import java.lang.*;