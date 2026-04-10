# Sorting Problems

---

## 🟢 1. Sort Colors (Dutch Flag Problem)
**Input**: `nums = [2,0,2,1,1,0]`
**Output**: `[0,0,1,1,2,2]`

Sort in-place using only values 0, 1, 2. One pass.

**Hints**:
- Three pointers: lo, mid, hi
- Swap 0s left, 2s right, 1s stay in mid

---

## 🟡 2. Merge Intervals
**Input**: `intervals = [[1,3],[2,6],[8,10],[15,18]]`
**Output**: `[[1,6],[8,10],[15,18]]`

**Hints**:
- Sort by start time
- Merge if current start ≤ previous end

---

## 🟡 3. Meeting Rooms II
**Input**: `intervals = [[0,30],[5,10],[15,20]]`
**Output**: `2` (min rooms needed)

**Hints**:
- Min-heap of end times
- Sort by start; if room is free (heap top ≤ start), reuse it

---

## 🟡 4. Largest Number
**Input**: `nums = [3,30,34,5,9]`
**Output**: `"9534330"`

Arrange numbers to form the largest possible number.

**Hints**:
- Custom comparator: `a+b > b+a` → a should come first
- Python: `functools.cmp_to_key`

---

## 🟡 5. Top K Frequent Elements
**Input**: `nums = [1,1,1,2,2,3]`, `k = 2`
**Output**: `[1,2]`

**Hints**:
- Counter + heap (or bucket sort by frequency)
- Bucket sort: $O(n)$

---

## 🟡 6. Insert Interval
**Input**: `intervals = [[1,3],[6,9]]`, `newInterval = [2,5]`
**Output**: `[[1,5],[6,9]]`

**Hints**:
- Skip intervals that end before new starts
- Merge while overlap (new start ≤ interval end)
- Add remaining

---

## 🔴 7. Find Median from Data Stream
**Task**: Support `add_num` and `find_median` efficiently.

**Hints**:
- Two heaps: max-heap (lower half) + min-heap (upper half)
- Keep sizes balanced

---

## 🔴 8. Wiggle Sort II
**Input**: `nums = [1,5,1,1,6,4]`
**Output**: `[1,6,1,5,1,4]` (nums[0] < nums[1] > nums[2] < ...)

**Hints**:
- Sort, then interleave: medians first, then smaller values
- Place larger half at odd indices, smaller at even

---

## Real-World Scenarios

### Event Scheduling System
> Given a list of events with start/end times, find the minimum number of conference rooms needed.
- Apply: Meeting Rooms II (heap)

### Log File Sorting
> Merge sorted log files from multiple servers into one chronological stream.
- Apply: Merge K Sorted Lists / External Sort

### Leaderboard
> Maintain top-K players by score with frequent updates.
- Apply: Heap + hash map
