# Arrays & Strings

## Arrays

> Linear collection of values accessed by index (0-based).

### Types

| Type | Insert | Memory | Language |
|------|--------|--------|----------|
| **Dynamic** | $O(1)$ amortized (doubles when full) | Flexible | Python, JS |
| **Static** | $O(n)$ (must copy) | Fixed | C, Java |

### Complexity

| Operation | Dynamic | Static |
|-----------|---------|--------|
| Access by index | $O(1)$ | $O(1)$ |
| Update by index | $O(1)$ | $O(1)$ |
| Insert at end | $O(1)^*$ | $O(n)$ |
| Insert at start/middle | $O(n)$ | $O(n)$ |
| Delete at end | $O(1)$ | $O(1)$ |
| Delete at start/middle | $O(n)$ | $O(n)$ |
| Copy | $O(n)$ | $O(n)$ |

*Amortized

### Examples
```python
arr = [1, 2, 3, 4, 5]

arr[2]          # O(1) → 3
arr.append(6)   # O(1) → [1,2,3,4,5,6]
arr.pop(0)      # O(n) → removes first element
arr.insert(1, 9)# O(n) → inserts 9 at index 1
arr[1:3]        # O(k) slice → [9, 2]
```

### Common Patterns
- **Two Pointers** → opposite ends, same direction
- **Sliding Window** → subarray/subrange problems
- **Prefix Sum** → range sum queries in $O(1)$

```python
# Prefix sum
nums = [1, 2, 3, 4, 5]
prefix = [0] * (len(nums) + 1)
for i, n in enumerate(nums):
    prefix[i+1] = prefix[i] + n
# sum(i..j) = prefix[j+1] - prefix[i]
```

### Use Cases
- Caching / lookup tables
- Sliding window problems
- Matrix operations
- Storing ordered data

---

## Strings

> Immutable array of characters (in most languages). Each char mapped to an integer via ASCII/Unicode.

### Complexity

| Operation | Complexity |
|-----------|-----------|
| Access char | $O(1)$ |
| Concatenation | $O(n)$ per concat → use `join` |
| Substring/slice | $O(k)$ |
| Search (`in`) | $O(n \cdot m)$ naive |
| Length | $O(1)$ |

### ⚠️ Concatenation Trap
```python
# BAD → O(n²) — creates new string each iteration
result = ""
for char in string:
    result += char

# GOOD → O(n) — join at the end
result = "".join(list(string))
```

### Common Patterns
```python
s = "hello world"

s[::-1]              # reverse → "dlrow olleh"
s.split()            # → ['hello', 'world']
sorted(s)            # → sorted chars (anagram check)
s.count('l')         # → 3
s.replace('l', 'r')  # → "herro worrd"

# Frequency map
from collections import Counter
freq = Counter(s)    # O(n)
```

### Use Cases
- Anagram detection (`Counter` or sorted)
- Palindrome checks (two pointers)
- Pattern matching (sliding window)
- Tokenization / parsing
