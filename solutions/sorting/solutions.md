# Sorting Solutions

---

## 1. Sort Colors (Dutch Flag)
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def sort_colors(nums):
    lo, mid, hi = 0, 0, len(nums) - 1
    while mid <= hi:
        if nums[mid] == 0:
            nums[lo], nums[mid] = nums[mid], nums[lo]
            lo += 1; mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[hi] = nums[hi], nums[mid]
            hi -= 1
```

---

## 2. Merge Intervals
**Time**: $O(n \log n)$ | **Space**: $O(n)$

```python
def merge(intervals):
    intervals.sort()
    result = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= result[-1][1]:
            result[-1][1] = max(result[-1][1], end)
        else:
            result.append([start, end])
    return result
```

---

## 3. Meeting Rooms II
**Time**: $O(n \log n)$ | **Space**: $O(n)$

```python
def min_meeting_rooms(intervals):
    intervals.sort()
    heap = []
    for start, end in intervals:
        if heap and heap[0] <= start:
            heapq.heapreplace(heap, end)
        else:
            heapq.heappush(heap, end)
    return len(heap)
```

---

## 4. Largest Number
**Time**: $O(n \log n)$ | **Space**: $O(n)$

```python
from functools import cmp_to_key

def largest_number(nums):
    nums = list(map(str, nums))
    nums.sort(key=cmp_to_key(lambda a, b: (1 if a+b > b+a else -1)), reverse=True)
    result = ''.join(nums)
    return '0' if result[0] == '0' else result
```

---

## 5. Top K Frequent Elements
**Time**: $O(n)$ | **Space**: $O(n)$
> Bucket sort by frequency.

```python
def top_k_frequent(nums, k):
    count = Counter(nums)
    buckets = [[] for _ in range(len(nums) + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)
    result = []
    for i in range(len(buckets) - 1, -1, -1):
        result.extend(buckets[i])
        if len(result) >= k: return result[:k]
    return result
```

---

## 6. Insert Interval
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def insert(intervals, new_interval):
    result = []
    i, start, end = 0, new_interval[0], new_interval[1]
    while i < len(intervals) and intervals[i][1] < start:
        result.append(intervals[i]); i += 1
    while i < len(intervals) and intervals[i][0] <= end:
        start = min(start, intervals[i][0])
        end = max(end, intervals[i][1]); i += 1
    result.append([start, end])
    result.extend(intervals[i:])
    return result
```

---

## 7. Find Median from Data Stream
**Time**: $O(\log n)$ add, $O(1)$ find | **Space**: $O(n)$

```python
class MedianFinder:
    def __init__(self):
        self.small = []  # max-heap (negated)
        self.large = []  # min-heap

    def add_num(self, num):
        heapq.heappush(self.small, -num)
        if self.small and self.large and -self.small[0] > self.large[0]:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.small) > len(self.large) + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def find_median(self):
        if len(self.small) > len(self.large): return -self.small[0]
        return (-self.small[0] + self.large[0]) / 2
```
