# Big O Notation

> Describes **worst-case** time/space an algorithm uses as input grows → $O(F(n))$

## Complexity Table

| Notation | Name | Example |
|----------|------|---------|
| $O(1)$ | 🟢 Constant | Array index access |
| $O(\log n)$ | 🟢 Logarithmic | Binary search |
| $O(n)$ | 🟡 Linear | Linear scan |
| $O(n \log n)$ | 🟠 Linearithmic | Merge sort |
| $O(n^2)$ | 🟠 Quadratic | Nested loops |
| $O(2^n)$ | 🔴 Exponential | Recursive subsets |
| $O(n!)$ | 🔴 Factorial | All permutations |

**Order**: $O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n) < O(n!)$

## Simplification Rules

- Drop constants → $O(2n) = O(n)$
- Drop lower terms → $O(n^2 + n) = O(n^2)$
- Separate inputs → $O(a + b)$ if loops on different arrays

## Examples

### O(1) — Constant
```python
def get_first(arr):
    return arr[0]
```

### O(log n) — Binary Search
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

### O(n) — Linear
```python
def find_max(arr):
    max_val = arr[0]
    for x in arr:        # O(n)
        if x > max_val:
            max_val = x
    return max_val
```

### O(n log n) — Merge Sort
```python
def merge_sort(arr):
    if len(arr) <= 1: return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    return result + left[i:] + right[j:]
```

### O(n²) — Quadratic
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):           # O(n)
        for j in range(n - i - 1):  # O(n)
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
```

### O(2ⁿ) — Exponential (Fibonacci naive)
```python
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)  # branches double each call
```

## Space Complexity

| Algorithm | Time | Space |
|-----------|------|-------|
| Binary Search (iterative) | $O(\log n)$ | $O(1)$ |
| Merge Sort | $O(n \log n)$ | $O(n)$ |
| Hash Table lookup | $O(1)$ avg | $O(n)$ |
| DFS on graph | $O(V+E)$ | $O(V)$ |
| BFS on graph | $O(V+E)$ | $O(V)$ |

> **Tip**: Recursive calls add to the call stack → space = $O(\text{depth})$
