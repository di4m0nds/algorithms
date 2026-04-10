# Dynamic Programming Problems

---

## 🟡 1. Climbing Stairs
**Input**: `n = 5`
**Output**: `8`

Count distinct ways to climb `n` stairs (1 or 2 steps at a time).

**Hints**:
- `dp[i] = dp[i-1] + dp[i-2]` (Fibonacci pattern)

---

## 🟡 2. House Robber
**Input**: `nums = [2,7,9,3,1]`
**Output**: `12`

Rob houses without robbing adjacent ones. Maximize loot.

**Hints**:
- `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`
- Can optimize to two variables

---

## 🟡 3. Coin Change
**Input**: `coins = [1,5,11]`, `amount = 15`
**Output**: `3` (5+5+5)

Minimum coins to make `amount`. Return -1 if impossible.

**Hints**:
- `dp[i] = min(dp[i-c] + 1)` for each coin `c`

---

## 🟡 4. Longest Increasing Subsequence
**Input**: `nums = [10,9,2,5,3,7,101,18]`
**Output**: `4` (`[2,3,7,101]`)

**Hints**:
- $O(n^2)$: `dp[i] = max(dp[j]+1)` where `nums[j] < nums[i]`
- $O(n \log n)$: patience sorting with binary search

---

## 🟡 5. Unique Paths
**Input**: `m = 3`, `n = 7`
**Output**: `28`

Robot on m×n grid, move only right or down. Count paths from top-left to bottom-right.

**Hints**:
- `dp[i][j] = dp[i-1][j] + dp[i][j-1]`
- Can reduce to 1D array

---

## 🟡 6. Jump Game II
**Input**: `nums = [2,3,1,1,4]`
**Output**: `2`

Minimum jumps to reach last index.

**Hints**:
- Greedy: track furthest reachable per jump
- BFS layer by layer

---

## 🟡 7. Partition Equal Subset Sum
**Input**: `nums = [1,5,11,5]`
**Output**: `true` (subsets `[1,5,5]` and `[11]`)

Can the array be partitioned into two equal-sum subsets?

**Hints**:
- Target = `sum // 2`
- 0/1 Knapsack: `dp[j] = dp[j] or dp[j-num]`

---

## 🔴 8. Longest Common Subsequence
**Input**: `text1 = "abcde"`, `text2 = "ace"`
**Output**: `3` (subsequence `"ace"`)

**Hints**:
- `dp[i][j] = dp[i-1][j-1] + 1` if chars match
- Else `max(dp[i-1][j], dp[i][j-1])`

---

## 🔴 9. Edit Distance
**Input**: `word1 = "horse"`, `word2 = "ros"`
**Output**: `3`

Minimum operations (insert, delete, replace) to convert word1 to word2.

**Hints**:
- If chars match: `dp[i][j] = dp[i-1][j-1]`
- Else: `1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])`

---

## 🔴 10. Burst Balloons
**Input**: `nums = [3,1,5,8]`
**Output**: `167`

Burst all balloons to maximize coins. Bursting balloon `i` earns `nums[i-1]*nums[i]*nums[i+1]`.

**Hints**:
- Think in reverse: choose which balloon to burst **last** in interval `[i,j]`
- `dp[i][j]` = max coins from bursting all in `(i,j)` exclusive
- $O(n^3)$

---

## Real-World Scenarios

### Text Autocorrect
> Given a misspelled word and dictionary, find closest match.
- Apply: Edit Distance

### Route Planning
> Minimize fuel cost driving from city A to B with intermediate stops.
- Apply: DP on DAG / shortest path

### Resource Scheduling
> Assign tasks to workers over time to maximize throughput without conflicts.
- Apply: Interval DP / 0/1 Knapsack

### DNA Similarity
> Compare two DNA sequences; find longest common subsequence.
- Apply: LCS
