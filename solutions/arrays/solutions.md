# Array Solutions

---

## 1. Two Sum
**Time**: $O(n)$ | **Space**: $O(n)$
> Hash map to store complement → index.

```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        diff = target - n
        if diff in seen:
            return [seen[diff], i]
        seen[n] = i
```

---

## 2. Best Time to Buy and Sell Stock
**Time**: $O(n)$ | **Space**: $O(1)$
> Track minimum price seen; compute max profit at each step.

```python
def max_profit(prices):
    min_price = float('inf')
    max_profit = 0
    for p in prices:
        min_price = min(min_price, p)
        max_profit = max(max_profit, p - min_price)
    return max_profit
```

---

## 3. Product of Array Except Self
**Time**: $O(n)$ | **Space**: $O(1)$ (output array doesn't count)
> Prefix products left-to-right, then multiply suffix right-to-left.

```python
def product_except_self(nums):
    n = len(nums)
    result = [1] * n
    prefix = 1
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]
    return result
```

---

## 4. Maximum Product Subarray
**Time**: $O(n)$ | **Space**: $O(1)$
> Track both max and min (negatives can flip).

```python
def max_product(nums):
    res = max(nums)
    cur_min = cur_max = 1
    for n in nums:
        if n == 0:
            cur_min = cur_max = 1
            continue
        candidates = (n, cur_max * n, cur_min * n)
        cur_max = max(candidates)
        cur_min = min(candidates)
        res = max(res, cur_max)
    return res
```

---

## 5. Container With Most Water
**Time**: $O(n)$ | **Space**: $O(1)$
> Two pointers; move the shorter side inward.

```python
def max_area(height):
    lo, hi = 0, len(height) - 1
    best = 0
    while lo < hi:
        best = max(best, min(height[lo], height[hi]) * (hi - lo))
        if height[lo] < height[hi]: lo += 1
        else: hi -= 1
    return best
```

---

## 6. Rotate Array
**Time**: $O(n)$ | **Space**: $O(1)$
> Three reverses: whole → first k → rest.

```python
def rotate(nums, k):
    k %= len(nums)
    nums.reverse()
    nums[:k] = reversed(nums[:k])
    nums[k:] = reversed(nums[k:])
```

---

## 7. Find Minimum in Rotated Sorted Array
**Time**: $O(\log n)$ | **Space**: $O(1)$
> Binary search; compare mid with right to determine which half contains min.

```python
def find_min(nums):
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if nums[mid] > nums[hi]: lo = mid + 1
        else: hi = mid
    return nums[lo]
```

---

## 8. Trapping Rain Water
**Time**: $O(n)$ | **Space**: $O(1)$
> Two pointers tracking left_max and right_max.

```python
def trap(height):
    lo, hi = 0, len(height) - 1
    left_max = right_max = water = 0
    while lo < hi:
        if height[lo] < height[hi]:
            if height[lo] >= left_max: left_max = height[lo]
            else: water += left_max - height[lo]
            lo += 1
        else:
            if height[hi] >= right_max: right_max = height[hi]
            else: water += right_max - height[hi]
            hi -= 1
    return water
```

---

## 9. Largest Rectangle in Histogram
**Time**: $O(n)$ | **Space**: $O(n)$
> Monotonic stack; calculate area when a shorter bar is encountered.

```python
def largest_rectangle(heights):
    stack = []  # (index, height)
    max_area = 0
    for i, h in enumerate(heights):
        start = i
        while stack and stack[-1][1] > h:
            idx, height = stack.pop()
            max_area = max(max_area, height * (i - idx))
            start = idx
        stack.append((start, h))
    for i, h in stack:
        max_area = max(max_area, h * (len(heights) - i))
    return max_area
```

---

## 10. First Missing Positive
**Time**: $O(n)$ | **Space**: $O(1)$
> Use array as index map: place `n` at `nums[n-1]`, then scan for mismatch.

```python
def first_missing_positive(nums):
    n = len(nums)
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i]-1] != nums[i]:
            j = nums[i] - 1
            nums[i], nums[j] = nums[j], nums[i]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```
