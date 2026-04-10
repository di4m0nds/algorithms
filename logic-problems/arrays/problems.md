# Array Problems

---

## 🟢 1. Two Sum
**Input**: `nums = [2,7,11,15]`, `target = 9`
**Output**: `[0,1]`

Find two indices such that `nums[i] + nums[j] == target`. Each input has exactly one solution.

**Constraints**: `2 ≤ nums.length ≤ 10⁴`, `-10⁹ ≤ nums[i] ≤ 10⁹`

**Hints**:
- Brute force: nested loops → $O(n^2)$
- Optimal: what if you stored what you've seen?

---

## 🟢 2. Best Time to Buy and Sell Stock
**Input**: `prices = [7,1,5,3,6,4]`
**Output**: `5` (buy at 1, sell at 6)

Find the maximum profit from one buy and one sell. Return `0` if no profit possible.

**Hints**:
- Track minimum price seen so far
- At each price, check: current - min_so_far

---

## 🟡 3. Product of Array Except Self
**Input**: `nums = [1,2,3,4]`
**Output**: `[24,12,8,6]`

Return array where `output[i]` is the product of all elements except `nums[i]`. **No division allowed.**

**Hints**:
- Prefix product pass (left to right)
- Suffix product pass (right to left)
- Combine in $O(n)$ time, $O(1)$ extra space

---

## 🟡 4. Maximum Product Subarray
**Input**: `nums = [2,3,-2,4]`
**Output**: `6` (subarray `[2,3]`)

Find the contiguous subarray with the largest product.

**Hints**:
- Track both max and min (negatives can flip sign)
- Reset when `0` is encountered

---

## 🟡 5. Container With Most Water
**Input**: `height = [1,8,6,2,5,4,8,3,7]`
**Output**: `49`

Find two lines that together with the x-axis forms a container holding the most water.

**Hints**:
- Two pointers from both ends
- Move the shorter line inward

---

## 🟡 6. Rotate Array
**Input**: `nums = [1,2,3,4,5,6,7]`, `k = 3`
**Output**: `[5,6,7,1,2,3,4]`

Rotate array to the right by `k` steps **in-place**.

**Hints**:
- `k = k % n` to handle k > n
- Reverse whole → reverse first k → reverse rest k+1..n

---

## 🟡 7. Find Minimum in Rotated Sorted Array
**Input**: `nums = [3,4,5,1,2]`
**Output**: `1`

Find the minimum in a rotated sorted array (no duplicates).

**Hints**:
- Binary search — which half contains the min?
- Compare `nums[mid]` with `nums[hi]`

---

## 🔴 8. Trapping Rain Water
**Input**: `height = [0,1,0,2,1,0,1,3,2,1,2,1]`
**Output**: `6`

Calculate how much rainwater can be trapped.

**Hints**:
- Two pointers with `left_max` and `right_max`
- Water at index `i` = `min(left_max, right_max) - height[i]`

---

## 🔴 9. Largest Rectangle in Histogram
**Input**: `heights = [2,1,5,6,2,3]`
**Output**: `10`

Find the largest rectangle that can be formed in a histogram.

**Hints**:
- Monotonic stack — track indices of increasing heights
- When a shorter bar is found, pop and calculate area

---

## 🔴 10. First Missing Positive
**Input**: `nums = [3,4,-1,1]`
**Output**: `2`

Find the smallest missing positive integer. Must be $O(n)$ time and $O(1)$ space.

**Hints**:
- Use the array itself as a hash map
- Place each number `n` at index `n-1` if `1 ≤ n ≤ len`
- First index where `nums[i] != i+1` is the answer

---

## Real-World Scenarios

### Stock Trading System
> You receive a live stream of prices. Design a system that alerts when profit potential exceeds a threshold.
- Apply: sliding window + running min

### Warehouse Inventory
> Items have weights. Find all pairs of items that can fill a truck of exact capacity.
- Apply: Two Sum with hash map

### Log Aggregation
> Given server response times, find the time window where average latency is highest.
- Apply: Fixed sliding window
