# Linked Lists

> Sequential nodes where each node holds a **value** and a **pointer** to the next node. No index-based access.

## Types

| Type | Pointers | Memory |
|------|----------|--------|
| **Singly** | `next` only | Less |
| **Doubly** | `next` + `prev` | More |
| **Circular** | tail points to head | Varies |

## Complexity

| Operation | Singly | Doubly |
|-----------|--------|--------|
| Access by index | $O(n)$ | $O(n)$ |
| Insert at head | $O(1)$ | $O(1)$ |
| Insert at tail | $O(n)$ / $O(1)$* | $O(1)$* |
| Insert in middle | $O(n)$ | $O(n)$ |
| Delete at head | $O(1)$ | $O(1)$ |
| Delete at tail | $O(n)$ | $O(1)$* |
| Search | $O(n)$ | $O(n)$ |

*With tail pointer maintained

## Implementation

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, val):          # O(n)
        node = Node(val)
        if not self.head:
            self.head = node; return
        cur = self.head
        while cur.next:
            cur = cur.next
        cur.next = node

    def prepend(self, val):         # O(1)
        node = Node(val)
        node.next = self.head
        self.head = node

    def delete(self, val):          # O(n)
        if not self.head: return
        if self.head.val == val:
            self.head = self.head.next; return
        cur = self.head
        while cur.next:
            if cur.next.val == val:
                cur.next = cur.next.next; return
            cur = cur.next

    def to_list(self):              # O(n)
        result, cur = [], self.head
        while cur:
            result.append(cur.val)
            cur = cur.next
        return result
```

## Common Patterns

### Reverse a Linked List
```python
def reverse(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next
        cur.next = prev
        prev, cur = cur, nxt
    return prev
```

### Detect Cycle (Floyd's)
```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

### Find Middle Node
```python
def find_middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

### Merge Two Sorted Lists
```python
def merge(l1, l2):
    dummy = Node(0)
    cur = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            cur.next = l1; l1 = l1.next
        else:
            cur.next = l2; l2 = l2.next
        cur = cur.next
    cur.next = l1 or l2
    return dummy.next
```

## vs. Arrays

| | Array | Linked List |
|-|-------|-------------|
| Access | $O(1)$ | $O(n)$ |
| Insert/Delete (head) | $O(n)$ | $O(1)$ |
| Memory | Contiguous | Scattered |
| Cache performance | ✅ Better | ❌ Worse |

## Use Cases
- Implementing stacks/queues
- LRU cache (doubly linked)
- Undo/redo history
- Adjacency lists for graphs
