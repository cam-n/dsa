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


### Examples in Python

**Dynamic array**

```python
arr = [10, 20, 30]
arr.append(40)          # add at the end: O(1)*
print(arr[1])           # access by index: O(1) -> 20
arr.insert(0, 5)        # add at the front: O(N)
print(arr)              # [5, 10, 20, 30, 40]
```

**Linked list**

```python
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next

head = Node(1, Node(2, Node(3)))        # 1 -> 2 -> 3
head.next = Node(9, head.next)          # insert after the first node: O(1)

node = head
while node:                             # visit every node: O(N)
    print(node.value)                   # 1, 9, 2, 3
    node = node.next
```

**Stack**

```python
stack = []
stack.append("A")       # push: O(1)*
stack.append("B")
print(stack.pop())      # last in, first out: O(1)* -> B
```

**Queue**

```python
from collections import deque

queue = deque()
queue.append("A")       # add at the back: O(1)
queue.append("B")
print(queue.popleft())  # first in, first out: O(1) -> A
```

**Hash table**

```python
ages = {"An": 25, "Binh": 30}
ages["Chi"] = 28        # add: O(1)**
print(ages["An"])       # look up by key: O(1)** -> 25
print("Dung" in ages)   # check a key: O(1)** -> False
```

**Binary search tree**

```python
class TreeNode:
    def __init__(self, value, left=None, right=None):
        self.value = value
        self.left = left
        self.right = right

#       8
#      / \
#     3   10
root = TreeNode(8, TreeNode(3), TreeNode(10))

def search(node, value):                # O(log N) if the tree is balanced
    if node is None:
        return False
    if value == node.value:
        return True
    if value < node.value:
        return search(node.left, value)     # smaller: go left
    return search(node.right, value)        # larger: go right

print(search(root, 10))                 # True
```

**Heap (min-heap)**

```python
import heapq

heap = []
heapq.heappush(heap, 5)     # add: O(log N)
heapq.heappush(heap, 1)
heapq.heappush(heap, 3)
print(heap[0])              # peek at the smallest: O(1) -> 1
print(heapq.heappop(heap))  # remove the smallest: O(log N) -> 1
```

**Graph**

```python
graph = {                   # A - B, A - C
    "A": ["B", "C"],
    "B": ["A"],
    "C": ["A"],
}
print(graph["A"])           # neighbors of A -> ['B', 'C']
```