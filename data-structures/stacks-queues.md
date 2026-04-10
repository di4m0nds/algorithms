# Stacks & Queues

## Stack

> **LIFO** — Last In, First Out. Think: browser back button, undo.

### Complexity

| Operation | Complexity |
|-----------|-----------|
| Push | $O(1)$ |
| Pop | $O(1)$ |
| Peek/Top | $O(1)$ |
| Search | $O(n)$ |

### Implementation
```python
# Python list as stack
stack = []
stack.append(1)   # push
stack.append(2)
stack.pop()       # → 2 (LIFO)
stack[-1]         # peek → 1
```

### Classic Problems

**Valid Parentheses**
```python
def is_valid(s):
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for c in s:
        if c in '([{':
            stack.append(c)
        elif not stack or stack[-1] != pairs[c]:
            return False
        else:
            stack.pop()
    return not stack
```

**Min Stack** (O(1) getMin)
```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        min_val = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(min_val)

    def pop(self):
        self.stack.pop()
        self.min_stack.pop()

    def get_min(self):
        return self.min_stack[-1]
```

---

## Queue

> **FIFO** — First In, First Out. Think: task queues, BFS.

### Complexity

| Operation | Complexity |
|-----------|-----------|
| Enqueue | $O(1)$ |
| Dequeue | $O(1)$ |
| Peek | $O(1)$ |
| Search | $O(n)$ |

### Implementation
```python
from collections import deque

queue = deque()
queue.append(1)     # enqueue
queue.append(2)
queue.popleft()     # → 1 (FIFO)
queue[0]            # peek
```

> ⚠️ Use `deque` over `list` — `list.pop(0)` is $O(n)$; `deque.popleft()` is $O(1)$.

---

## Monotonic Stack

> Stack maintaining elements in increasing/decreasing order. Used for "next greater/smaller element" problems.

```python
def next_greater(nums):
    result = [-1] * len(nums)
    stack = []  # stores indices
    for i, n in enumerate(nums):
        while stack and nums[stack[-1]] < n:
            result[stack.pop()] = n
        stack.append(i)
    return result

# [2,1,2,4,3] → [4,2,4,-1,-1]
```

---

## Use Cases

| Structure | Use Case |
|-----------|----------|
| Stack | DFS, expression parsing, undo/redo, call stack |
| Queue | BFS, task scheduling, rate limiting, print queue |
| Monotonic Stack | Next greater element, largest rectangle in histogram |
| Deque | Sliding window max/min |
