# Greedy Algorithms

> Make the **locally optimal choice** at each step, trusting it leads to a global optimum. No backtracking.

## When Greedy Works
- Problem has **greedy choice property** (local optimal → global optimal)
- Problem has **optimal substructure**
- Often proved by exchange argument or induction

## vs. Dynamic Programming

| | Greedy | DP |
|-|--------|-----|
| Approach | One pass, one choice | All subproblems |
| Backtracking | ❌ | ❌ (but considers all) |
| Speed | Faster | Slower |
| Correctness | Must prove | Always correct if formulated right |

---

## Classic Problems

### Activity Selection (Interval Scheduling)
```python
# Maximize number of non-overlapping intervals
def erase_overlap_intervals(intervals):
    intervals.sort(key=lambda x: x[1])  # sort by end time
    count = 0
    end = float('-inf')
    for start, finish in intervals:
        if start >= end:
            end = finish
        else:
            count += 1  # overlap, remove this
    return count
```

### Jump Game
```python
def can_jump(nums):
    max_reach = 0
    for i, n in enumerate(nums):
        if i > max_reach: return False
        max_reach = max(max_reach, i + n)
    return True
```

### Jump Game II (Minimum Jumps)
```python
def jump(nums):
    jumps = current_end = farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
    return jumps
```

### Gas Station
```python
def can_complete_circuit(gas, cost):
    if sum(gas) < sum(cost): return -1
    tank = start = 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:
            start = i + 1
            tank = 0
    return start
```

### Assign Cookies
```python
def find_content_children(children, cookies):
    children.sort()
    cookies.sort()
    i = j = 0
    while i < len(children) and j < len(cookies):
        if cookies[j] >= children[i]: i += 1
        j += 1
    return i
```

### Meeting Rooms II (Min Rooms)
```python
import heapq

def min_meeting_rooms(intervals):
    intervals.sort()
    heap = []  # end times of ongoing meetings
    for start, end in intervals:
        if heap and heap[0] <= start:
            heapq.heapreplace(heap, end)
        else:
            heapq.heappush(heap, end)
    return len(heap)
```

### Huffman Encoding (Greedy + Heap)
```python
import heapq

def huffman(freq):
    heap = [[f, [ch, ""]] for ch, f in freq.items()]
    heapq.heapify(heap)
    while len(heap) > 1:
        lo = heapq.heappop(heap)
        hi = heapq.heappop(heap)
        for pair in lo[1:]: pair[1] = '0' + pair[1]
        for pair in hi[1:]: pair[1] = '1' + pair[1]
        heapq.heappush(heap, [lo[0] + hi[0]] + lo[1:] + hi[1:])
    return sorted(heapq.heappop(heap)[1:], key=lambda p: len(p[1]))
```

### Fractional Knapsack
```python
def fractional_knapsack(items, capacity):
    # items = [(value, weight)]
    items.sort(key=lambda x: x[0]/x[1], reverse=True)
    total = 0
    for value, weight in items:
        if capacity >= weight:
            total += value
            capacity -= weight
        else:
            total += value * (capacity / weight)
            break
    return total
```

## Use Cases
- Interval scheduling / meeting rooms
- Shortest path (Dijkstra)
- Minimum spanning tree (Kruskal, Prim)
- Huffman coding (compression)
- Task scheduling
- Coin change (with canonical coin systems)
