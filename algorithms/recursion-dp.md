# Recursion & Dynamic Programming

## Recursion

> Function calls itself with a smaller subproblem until a **base case** is reached.

```
recursion = base case + recursive case
```

### Template
```python
def solve(problem):
    if base_case(problem):      # stop condition
        return base_result
    sub = smaller(problem)      # reduce problem
    result = solve(sub)         # recursive call
    return combine(result)      # build answer
```

### Classic Examples

**Factorial**
```python
def factorial(n):
    if n <= 1: return 1         # base case
    return n * factorial(n-1)  # O(n) time, O(n) space
```

**Fibonacci (naive → memoized)**
```python
# Naive: O(2^n)
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)

# Memoized: O(n) time, O(n) space
from functools import lru_cache
@lru_cache(maxsize=None)
def fib(n):
    if n <= 1: return n
    return fib(n-1) + fib(n-2)
```

---

## Dynamic Programming

> Solve overlapping subproblems **once**, store results. Two approaches:

| Approach | Direction | Method |
|----------|-----------|--------|
| **Top-down** | Recursive + memoization | Cache subproblem results |
| **Bottom-up** | Iterative (tabulation) | Fill table from base cases up |

### Identifying DP Problems
- "How many ways..."
- "Maximum/minimum..."
- "Can you reach..."
- Overlapping subproblems + optimal substructure

---

## Core Patterns

### 1D DP

**Climbing Stairs**
```python
def climb_stairs(n):
    if n <= 2: return n
    dp = [0] * (n + 1)
    dp[1], dp[2] = 1, 2
    for i in range(3, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
    # Space-optimized: track only last 2
```

**House Robber**
```python
def rob(nums):
    prev2 = prev1 = 0
    for n in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + n)
    return prev1
```

**Coin Change**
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

### 2D DP

**Unique Paths**
```python
def unique_paths(m, n):
    dp = [[1] * n for _ in range(m)]
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]
```

**Longest Common Subsequence**
```python
def lcs(text1, text2):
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

**0/1 Knapsack**
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            dp[i][w] = dp[i-1][w]
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w], dp[i-1][w-weights[i-1]] + values[i-1])
    return dp[n][capacity]
```

**Edit Distance**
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

### Interval DP

**Longest Palindromic Substring**
```python
def longest_palindrome(s):
    n = len(s)
    result = s[0]
    for i in range(n):
        for odd, even in [(i,i), (i,i+1)]:
            lo, hi = odd, even
            while lo >= 0 and hi < n and s[lo] == s[hi]:
                if hi - lo + 1 > len(result):
                    result = s[lo:hi+1]
                lo -= 1; hi += 1
    return result
```

## Complexity Guide

| Problem | Time | Space |
|---------|------|-------|
| Fibonacci (DP) | $O(n)$ | $O(1)$ optimized |
| Coin Change | $O(n \cdot m)$ | $O(n)$ |
| LCS | $O(m \cdot n)$ | $O(m \cdot n)$ |
| Knapsack | $O(n \cdot W)$ | $O(n \cdot W)$ |
| Edit Distance | $O(m \cdot n)$ | $O(m \cdot n)$ |
