# Sliding Window

> Maintain a window (subarray/substring) that grows or shrinks to satisfy a constraint. Avoids recomputing — reduces $O(n^2)$ to $O(n)$.

## Types

| Type | Window Size | Use Case |
|------|-------------|----------|
| Fixed | Constant `k` | Max/min of all subarrays of size k |
| Dynamic | Variable | Longest/shortest subarray satisfying condition |

---

## Fixed Window Template

```python
def fixed_window(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i-k]
        max_sum = max(max_sum, window_sum)
    return max_sum
```

---

## Dynamic Window Template

```python
def dynamic_window(arr):
    lo = 0
    result = 0
    window_state = ...  # dict, counter, integer, etc.

    for hi in range(len(arr)):
        # Expand: add arr[hi] to window
        ...

        # Shrink: while condition violated, remove arr[lo]
        while not valid(window_state):
            # remove arr[lo] from window
            lo += 1

        result = max(result, hi - lo + 1)

    return result
```

---

## Examples

### Max Sum Subarray of Size K
```python
def max_sum_k(arr, k):
    window = sum(arr[:k])
    result = window
    for i in range(k, len(arr)):
        window += arr[i] - arr[i-k]
        result = max(result, window)
    return result
```

### Longest Substring Without Repeating Characters
```python
def length_of_longest_substring(s):
    seen = {}
    lo = result = 0
    for hi, c in enumerate(s):
        if c in seen and seen[c] >= lo:
            lo = seen[c] + 1
        seen[c] = hi
        result = max(result, hi - lo + 1)
    return result
```

### Longest Substring with At Most K Distinct Characters
```python
from collections import defaultdict

def longest_k_distinct(s, k):
    count = defaultdict(int)
    lo = result = 0
    for hi, c in enumerate(s):
        count[c] += 1
        while len(count) > k:
            count[s[lo]] -= 1
            if count[s[lo]] == 0: del count[s[lo]]
            lo += 1
        result = max(result, hi - lo + 1)
    return result
```

### Minimum Window Substring
```python
from collections import Counter

def min_window(s, t):
    need = Counter(t)
    missing = len(t)
    lo = result_lo = result_hi = 0
    result = ""
    for hi, c in enumerate(s, 1):
        if need[c] > 0: missing -= 1
        need[c] -= 1
        if missing == 0:
            while need[s[lo]] < 0:
                need[s[lo]] += 1
                lo += 1
            if not result or hi - lo < len(result):
                result = s[lo:hi]
            need[s[lo]] += 1
            missing += 1
            lo += 1
    return result
```

### Subarray Product Less Than K
```python
def num_subarrays(nums, k):
    if k <= 1: return 0
    product = 1
    count = lo = 0
    for hi, n in enumerate(nums):
        product *= n
        while product >= k:
            product //= nums[lo]
            lo += 1
        count += hi - lo + 1
    return count
```

### Sliding Window Maximum (Monotonic Deque)
```python
from collections import deque

def sliding_max(nums, k):
    q = deque()  # stores indices, decreasing order of values
    result = []
    for i, n in enumerate(nums):
        while q and nums[q[-1]] <= n: q.pop()
        q.append(i)
        if q[0] == i - k: q.popleft()  # out of window
        if i >= k - 1: result.append(nums[q[0]])
    return result
```

## When to Use
- Subarray / substring with constraint (sum, distinct, product)
- All subarrays of fixed size
- Longest/shortest satisfying condition
- Anagram matching in a string
