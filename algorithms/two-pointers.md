# Two Pointers

> Use two indices to traverse a data structure — reduces $O(n^2)$ to $O(n)$.

## Patterns

### Opposite Ends
```
[←————————→]
 L          R
```
Use when: sorted array, finding pairs, palindrome check.

### Same Direction
```
[→→        ]
 slow fast
```
Use when: removing duplicates, linked list cycle, nth from end.

---

## Templates

### Two Sum (Sorted Array)
```python
def two_sum_sorted(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo < hi:
        s = arr[lo] + arr[hi]
        if s == target: return [lo, hi]
        elif s < target: lo += 1
        else: hi -= 1
    return []
```

### Three Sum
```python
def three_sum(nums):
    nums.sort()
    result = []
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i-1]: continue  # skip duplicates
        lo, hi = i + 1, len(nums) - 1
        while lo < hi:
            s = nums[i] + nums[lo] + nums[hi]
            if s == 0:
                result.append([nums[i], nums[lo], nums[hi]])
                while lo < hi and nums[lo] == nums[lo+1]: lo += 1
                while lo < hi and nums[hi] == nums[hi-1]: hi -= 1
                lo += 1; hi -= 1
            elif s < 0: lo += 1
            else: hi -= 1
    return result
```

### Remove Duplicates from Sorted Array
```python
def remove_duplicates(nums):
    slow = 1
    for fast in range(1, len(nums)):
        if nums[fast] != nums[fast-1]:
            nums[slow] = nums[fast]
            slow += 1
    return slow
```

### Palindrome Check
```python
def is_palindrome(s):
    lo, hi = 0, len(s) - 1
    while lo < hi:
        if s[lo] != s[hi]: return False
        lo += 1; hi -= 1
    return True
```

### Container With Most Water
```python
def max_area(height):
    lo, hi = 0, len(height) - 1
    max_water = 0
    while lo < hi:
        water = min(height[lo], height[hi]) * (hi - lo)
        max_water = max(max_water, water)
        if height[lo] < height[hi]: lo += 1
        else: hi -= 1
    return max_water
```

### Trapping Rain Water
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

### Merge Two Sorted Arrays
```python
def merge(arr1, arr2):
    result = []
    i = j = 0
    while i < len(arr1) and j < len(arr2):
        if arr1[i] <= arr2[j]:
            result.append(arr1[i]); i += 1
        else:
            result.append(arr2[j]); j += 1
    return result + arr1[i:] + arr2[j:]
```

## When to Use
- Sorted array pair/triplet problems
- Palindrome / string comparison
- Merge operations
- Removing in-place
- Linked list fast/slow pointer (cycle, middle, nth from end)
