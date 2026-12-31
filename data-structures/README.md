## Data Structures

**Definition:** A data structure is a way of organizing and storing data in memory, together with the operations on that data (access, search, insert, delete).

Each structure is fast at some operations and slow at others. Which one to choose depends on the operations you use most.

### Common structures

| Structure | Definition | In Python |
|---|---|---|
| Dynamic array | Elements stored contiguously, accessed by index | `list` |
| Linked list | Each node holds data and a link to the next node | implement yourself |
| Stack | Last in, first out (LIFO) | `list` with `append`, `pop` |
| Queue | First in, first out (FIFO) | `collections.deque` |
| Hash table | Stores key-value pairs, located using a hash function | `dict`, `set` |
| Balanced binary search tree | Left side is smaller than the node, right side is larger, height is about log N | implement yourself |
| Heap (min-heap) | Binary tree with the smallest element at the root | `heapq` |
| Graph | A set of vertices and the edges connecting them | `dict` of adjacency lists |

### Complexity of operations

| Structure | Access by index | Search | Insert | Delete |
|---|---|---|---|---|
| Dynamic array | O(1) | O(N) | end: O(1)\*, front/middle: O(N) | end: O(1)\*, front/middle: O(N) |
| Linked list | O(N) | O(N) | O(1) given the preceding node | O(1) given the preceding node |
| Stack | - | O(N) | O(1)\* | O(1)\* |
| Queue (`deque`) | - | O(N) | O(1) | O(1) |
| Hash table | - | O(1)\*\* | O(1)\*\* | O(1)\*\* |
| Balanced tree | - | O(log N) | O(log N) | O(log N) |
| Heap | - | O(N), peek at smallest: O(1) | O(log N) | remove smallest: O(log N) |

\* Amortized, meaning averaged over many operations: an occasional operation takes O(N) because memory has to be reallocated.

\*\* Average case. The worst case is O(N), when many keys collide.
