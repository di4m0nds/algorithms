# Hash Tables

> Key-value store using a **hash function** to map keys to indices. Average $O(1)$ for all operations.

## Complexity

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | $O(1)$ | $O(n)$ |
| Delete | $O(1)$ | $O(n)$ |
| Lookup | $O(1)$ | $O(n)$ |

> Worst case occurs with hash collisions. Good hash functions minimize this.

## Collision Resolution

| Method | Description |
|--------|-------------|
| **Chaining** | Each bucket holds a linked list |
| **Open Addressing** | Probe for next empty slot |
| **Robin Hood** | Steal from rich buckets |

## Python Usage

```python
# dict → hash map
freq = {}
freq['a'] = freq.get('a', 0) + 1

# defaultdict
from collections import defaultdict
graph = defaultdict(list)
graph['A'].append('B')

# Counter
from collections import Counter
c = Counter("hello")  # {'l':2, 'h':1, 'e':1, 'o':1}

# set → hash set (keys only)
seen = set()
seen.add(3)
3 in seen       # O(1)
```

## Common Patterns

### Two Sum
```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        diff = target - n
        if diff in seen:
            return [seen[diff], i]
        seen[n] = i
```

### Frequency Count / Anagram
```python
def is_anagram(s, t):
    return Counter(s) == Counter(t)
```

### Group Anagrams
```python
def group_anagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        key = tuple(sorted(s))
        groups[key].append(s)
    return list(groups.values())
```

### Subarray Sum Equals K (Prefix Sum + HashMap)
```python
def subarray_sum(nums, k):
    count = 0
    prefix = 0
    seen = {0: 1}
    for n in nums:
        prefix += n
        count += seen.get(prefix - k, 0)
        seen[prefix] = seen.get(prefix, 0) + 1
    return count
```

## Use Cases
- Caching / memoization
- Frequency counting
- Fast deduplication (`set`)
- Graph adjacency lists
- Index building (search engines)
- Session tokens (auth systems)
