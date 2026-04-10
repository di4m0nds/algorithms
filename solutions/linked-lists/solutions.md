# Linked List Solutions

---

## 1. Reverse Linked List
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def reverse_list(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next
        cur.next = prev
        prev, cur = cur, nxt
    return prev
```

---

## 2. Merge Two Sorted Lists
**Time**: $O(n+m)$ | **Space**: $O(1)$

```python
def merge_two_lists(l1, l2):
    dummy = cur = ListNode(0)
    while l1 and l2:
        if l1.val <= l2.val: cur.next = l1; l1 = l1.next
        else: cur.next = l2; l2 = l2.next
        cur = cur.next
    cur.next = l1 or l2
    return dummy.next
```

---

## 3. Linked List Cycle
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast: return True
    return False
```

---

## 4. Find Cycle Start
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def detect_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next; fast = fast.next.next
        if slow == fast:
            slow = head
            while slow != fast:
                slow = slow.next; fast = fast.next
            return slow
    return None
```

---

## 5. Remove Nth From End
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def remove_nth_from_end(head, n):
    dummy = ListNode(0, head)
    fast = slow = dummy
    for _ in range(n + 1): fast = fast.next
    while fast:
        slow = slow.next; fast = fast.next
    slow.next = slow.next.next
    return dummy.next
```

---

## 6. Reorder List
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def reorder_list(head):
    # Find middle
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next; fast = fast.next.next
    # Reverse second half
    second, slow.next = slow.next, None
    prev = None
    while second:
        nxt = second.next; second.next = prev
        prev, second = second, nxt
    # Merge
    first, second = head, prev
    while second:
        t1, t2 = first.next, second.next
        first.next = second; second.next = t1
        first, second = t1, t2
```

---

## 7. LRU Cache
**Time**: $O(1)$ all ops | **Space**: $O(capacity)$

```python
class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = {}
        self.head = ListNode(0)
        self.tail = ListNode(0)
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert(self, node):
        node.prev = self.head
        node.next = self.head.next
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key not in self.cache: return -1
        node = self.cache[key]
        self._remove(node); self._insert(node)
        return node.val

    def put(self, key, value):
        if key in self.cache: self._remove(self.cache[key])
        node = ListNode(value); node.key = key
        self._insert(node); self.cache[key] = node
        if len(self.cache) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```

---

## 8. Merge K Sorted Lists
**Time**: $O(n \log k)$ | **Space**: $O(k)$

```python
def merge_k_lists(lists):
    heap = []
    for i, node in enumerate(lists):
        if node: heapq.heappush(heap, (node.val, i, node))
    dummy = cur = ListNode(0)
    while heap:
        val, i, node = heapq.heappop(heap)
        cur.next = node; cur = cur.next
        if node.next: heapq.heappush(heap, (node.next.val, i, node.next))
    return dummy.next
```
