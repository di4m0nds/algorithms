# Dynamic Programming Solutions

---

## 1. Climbing Stairs
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def climb_stairs(n):
    a, b = 1, 1
    for _ in range(n - 1):
        a, b = b, a + b
    return b
```

---

## 2. House Robber
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def rob(nums):
    prev2 = prev1 = 0
    for n in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + n)
    return prev1
```

---

## 3. Coin Change
**Time**: $O(n \cdot m)$ | **Space**: $O(n)$

```python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for c in coins:
            if c <= i:
                dp[i] = min(dp[i], dp[i-c] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

---

## 4. Longest Increasing Subsequence
**Time**: $O(n \log n)$ | **Space**: $O(n)$

```python
import bisect

def length_of_lis(nums):
    sub = []
    for n in nums:
        pos = bisect.bisect_left(sub, n)
        if pos == len(sub): sub.append(n)
        else: sub[pos] = n
    return len(sub)
```

---

## 5. Unique Paths
**Time**: $O(m \cdot n)$ | **Space**: $O(n)$

```python
def unique_paths(m, n):
    dp = [1] * n
    for _ in range(m - 1):
        for j in range(1, n):
            dp[j] += dp[j-1]
    return dp[-1]
```

---

## 6. Partition Equal Subset Sum
**Time**: $O(n \cdot S)$ | **Space**: $O(S)$

```python
def can_partition(nums):
    total = sum(nums)
    if total % 2: return False
    target = total // 2
    dp = {0}
    for n in nums:
        dp |= {s + n for s in dp if s + n <= target}
    return target in dp
```

---

## 7. Longest Common Subsequence
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def longest_common_subsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
```

---

## 8. Edit Distance
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def min_distance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i
    for j in range(n + 1): dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[m][n]
```

---

## 9. Burst Balloons
**Time**: $O(n^3)$ | **Space**: $O(n^2)$

```python
def max_coins(nums):
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n):
        for left in range(0, n - length):
            right = left + length
            for k in range(left + 1, right):
                dp[left][right] = max(
                    dp[left][right],
                    nums[left] * nums[k] * nums[right] + dp[left][k] + dp[k][right]
                )
    return dp[0][n-1]
```
