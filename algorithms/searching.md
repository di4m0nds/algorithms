# Searching Algorithms

## Binary Search

> Finds target in **sorted** array by halving search space each step. $O(\log n)$

```python
def binary_search(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target: return mid
        elif arr[mid] < target: lo = mid + 1
        else: hi = mid - 1
    return -1
```

### Variants

**First occurrence of target:**
```python
def first_occurrence(arr, target):
    lo, hi, result = 0, len(arr) - 1, -1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            result = mid
            hi = mid - 1   # keep searching left
        elif arr[mid] < target: lo = mid + 1
        else: hi = mid - 1
    return result
```

**Last occurrence of target:**
```python
def last_occurrence(arr, target):
    lo, hi, result = 0, len(arr) - 1, -1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            result = mid
            lo = mid + 1   # keep searching right
        elif arr[mid] < target: lo = mid + 1
        else: hi = mid - 1
    return result
```

**Search in rotated sorted array:**
```python
def search_rotated(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if arr[mid] == target: return mid
        if arr[lo] <= arr[mid]:  # left half sorted
            if arr[lo] <= target < arr[mid]: hi = mid - 1
            else: lo = mid + 1
        else:                    # right half sorted
            if arr[mid] < target <= arr[hi]: lo = mid + 1
            else: hi = mid - 1
    return -1
```

**Find minimum in rotated sorted array:**
```python
def find_min(arr):
    lo, hi = 0, len(arr) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] > arr[hi]: lo = mid + 1
        else: hi = mid
    return arr[lo]
```

**Binary search on answer (search space is a range):**
```python
# Template: find smallest x such that condition(x) is True
def binary_search_condition(lo, hi, condition):
    while lo < hi:
        mid = (lo + hi) // 2
        if condition(mid): hi = mid
        else: lo = mid + 1
    return lo

# Example: find square root (integer)
import math
def sqrt(n):
    return binary_search_condition(0, n, lambda x: x * x >= n)
```

---

## Linear Search

```python
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target: return i
    return -1
# O(n) — use when unsorted or small dataset
```

---

## Search Summary

| Algorithm | Complexity | Requires Sorted |
|-----------|-----------|----------------|
| Linear Search | $O(n)$ | ❌ |
| Binary Search | $O(\log n)$ | ✅ |
| Hash Lookup | $O(1)$ avg | ❌ |
| BFS (graph) | $O(V+E)$ | ❌ |
| DFS (graph) | $O(V+E)$ | ❌ |

## Use Cases
- Binary search: sorted arrays, finding boundaries, optimal value problems
- Linear search: small or unsorted data
- BFS: shortest path in unweighted graphs, level-order
- DFS: path existence, cycle detection, topological order
