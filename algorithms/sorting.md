# Sorting Algorithms

## Comparison

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | ✅ |
| Selection Sort | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | ❌ |
| Insertion Sort | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | ✅ |
| Merge Sort | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | ✅ |
| Quick Sort | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ | ❌ |
| Heap Sort | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | ❌ |
| Counting Sort | $O(n+k)$ | $O(n+k)$ | $O(n+k)$ | $O(k)$ | ✅ |
| Radix Sort | $O(nk)$ | $O(nk)$ | $O(nk)$ | $O(n+k)$ | ✅ |

> **Stable**: Preserves original order of equal elements.

## Implementations

### Insertion Sort
```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j+1] = arr[j]
            j -= 1
        arr[j+1] = key
    return arr
# Best for small/nearly-sorted arrays
```

### Merge Sort
```python
def merge_sort(arr):
    if len(arr) <= 1: return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result, i, j = [], 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    return result + left[i:] + right[j:]
```

### Quick Sort
```python
def quick_sort(arr, lo=0, hi=None):
    if hi is None: hi = len(arr) - 1
    if lo < hi:
        pivot = partition(arr, lo, hi)
        quick_sort(arr, lo, pivot - 1)
        quick_sort(arr, pivot + 1, hi)

def partition(arr, lo, hi):
    pivot = arr[hi]
    i = lo - 1
    for j in range(lo, hi):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i+1], arr[hi] = arr[hi], arr[i+1]
    return i + 1
```

### Counting Sort
```python
def counting_sort(arr, max_val):
    count = [0] * (max_val + 1)
    for n in arr: count[n] += 1
    result = []
    for i, c in enumerate(count):
        result.extend([i] * c)
    return result
# O(n+k) — best for integers in a known range
```

### Heap Sort
```python
import heapq

def heap_sort(arr):
    heapq.heapify(arr)
    return [heapq.heappop(arr) for _ in range(len(arr))]
```

## Python Built-in

```python
arr.sort()              # O(n log n), in-place, Timsort
sorted(arr)             # O(n log n), returns new list

# Custom key
arr.sort(key=lambda x: x[1])           # sort by second element
arr.sort(key=lambda x: (-x[0], x[1]))  # sort desc by first, asc by second
```

## When to Use What

| Situation | Algorithm |
|-----------|-----------|
| General use | Quick Sort / Timsort |
| Stable, guaranteed $O(n \log n)$ | Merge Sort |
| Nearly sorted data | Insertion Sort |
| Limited integer range | Counting Sort |
| No extra memory | Heap Sort |
| Large data, external storage | Merge Sort |
