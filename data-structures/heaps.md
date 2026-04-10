# Heaps (Priority Queue)

> Complete binary tree satisfying the **heap property**. Used for efficient min/max retrieval.

| Type | Property | Root |
|------|----------|------|
| **Min-Heap** | Parent ≤ Children | Minimum |
| **Max-Heap** | Parent ≥ Children | Maximum |

## Complexity

| Operation | Complexity |
|-----------|-----------|
| Insert (push) | $O(\log n)$ |
| Remove min/max (pop) | $O(\log n)$ |
| Peek min/max | $O(1)$ |
| Build heap | $O(n)$ |
| Heapify | $O(\log n)$ |

## Python Usage

```python
import heapq

# Min-heap (default in Python)
heap = []
heapq.heappush(heap, 3)
heapq.heappush(heap, 1)
heapq.heappush(heap, 2)
heapq.heappop(heap)   # → 1
heap[0]               # peek → 2

# Build from list
nums = [3, 1, 4, 1, 5]
heapq.heapify(nums)   # O(n), in-place

# Max-heap trick: negate values
heapq.heappush(heap, -val)
max_val = -heapq.heappop(heap)

# Push with priority tuple
heapq.heappush(heap, (priority, item))
```

## Common Patterns

### K Largest Elements
```python
def k_largest(nums, k):
    return heapq.nlargest(k, nums)
    # Or: maintain min-heap of size k
```

### K Smallest Elements
```python
def k_smallest(nums, k):
    return heapq.nsmallest(k, nums)
```

### Merge K Sorted Lists
```python
def merge_k_sorted(lists):
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    result = []
    while heap:
        val, i, j = heapq.heappop(heap)
        result.append(val)
        if j + 1 < len(lists[i]):
            heapq.heappush(heap, (lists[i][j+1], i, j+1))
    return result
```

### Find Median from Data Stream
```python
class MedianFinder:
    def __init__(self):
        self.small = []  # max-heap (lower half)
        self.large = []  # min-heap (upper half)

    def add_num(self, num):
        heapq.heappush(self.small, -num)
        if self.small and self.large and -self.small[0] > self.large[0]:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.small) > len(self.large) + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def find_median(self):
        if len(self.small) > len(self.large):
            return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```

### Task Scheduler
```python
# Greedy: always process most frequent task
from collections import Counter
import heapq

def least_interval(tasks, n):
    freq = Counter(tasks)
    heap = [-f for f in freq.values()]
    heapq.heapify(heap)
    time = 0
    queue = []  # (available_time, -count)
    while heap or queue:
        time += 1
        if heap:
            cnt = 1 + heapq.heappop(heap)  # decrement
            if cnt: queue.append((time + n, cnt))
        if queue and queue[0][0] == time:
            heapq.heappush(heap, queue.pop(0)[1])
    return time
```

## Use Cases
- Priority queues (task scheduling)
- Dijkstra's algorithm
- Top-K problems
- Median finding in streams
- Event-driven simulation
- Huffman encoding (compression)
