| Concept / C++ STL                          | Java Equivalent              | Python Equivalent   | JavaScript Equivalent                              |
| ------------------------------------------ | ---------------------------- | ------------------- | -------------------------------------------------- |
| **Array (`std::array`)**                   | `T[]`, `ArrayList`           | `list`              | `Array` (`[]`)                                     |
| **String (`std::string`)**                 | `String`                     | `str`               | `String`                                           |
| **Vector (`std::vector`)**                 | `ArrayList`                  | `list`              | `Array` (`[]`)                                     |
| **Stack (`std::stack`)**                   | `Stack`, `Deque`             | `list` / `deque`    | `Array` (`push`, `pop`)                            |
| **Queue (`std::queue`)**                   | `Queue`, `ArrayDeque`        | `deque`             | `Array` (`push`, `shift`) or custom class          |
| **Deque (`std::deque`)**                   | `ArrayDeque`                 | `collections.deque` | `Array` (`push`, `pop`, `shift`, `unshift`)        |
| **Priority Queue (`std::priority_queue`)** | `PriorityQueue`              | `heapq`             | No built-in → implement with `Array + custom heap` |
| **Set (`std::set`)**                       | `TreeSet` (sorted)           | `set`               | `Set` (insertion order, unique)                    |
| **Multiset (`std::multiset`)**             | `TreeMap<T,Integer>` / Guava | `Counter`           | No direct, use `Map` to count frequencies          |
| **Unordered Set (`std::unordered_set`)**   | `HashSet`                    | `set`               | `Set`                                              |
| **Map (`std::map`)**                       | `TreeMap` (sorted keys)      | `dict`              | `Map` (insertion order preserved)                  |
| **Multimap (`std::multimap`)**             | `Map<K,List<V>>`, Guava      | `defaultdict(list)` | `Map<K, Array>` manually                           |
| **Unordered Map (`std::unordered_map`)**   | `HashMap`                    | `dict`              | `Map` or plain `Object` `{}`                       |
| **Pair (`std::pair`)**                     | `Pair`, `SimpleEntry`        | `tuple (a, b)`      | `Array [a, b]` or `Object {a, b}`                  |
| **Tuple (`std::tuple`)**                   | Record / custom class        | `tuple`             | `Array [a, b, c]` (heterogeneous allowed)          |
