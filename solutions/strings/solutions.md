# String Solutions

---

## 1. Valid Anagram
**Time**: $O(n)$ | **Space**: $O(1)$ (26 chars)

```python
def is_anagram(s, t):
    return Counter(s) == Counter(t)
```

---

## 2. Valid Palindrome
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def is_palindrome(s):
    lo, hi = 0, len(s) - 1
    while lo < hi:
        while lo < hi and not s[lo].isalnum(): lo += 1
        while lo < hi and not s[hi].isalnum(): hi -= 1
        if s[lo].lower() != s[hi].lower(): return False
        lo += 1; hi -= 1
    return True
```

---

## 3. Longest Substring Without Repeating Characters
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def length_of_longest_substring(s):
    seen = {}
    lo = result = 0
    for hi, c in enumerate(s):
        if c in seen and seen[c] >= lo:
            lo = seen[c] + 1
        seen[c] = hi
        result = max(result, hi - lo + 1)
    return result
```

---

## 4. Longest Palindromic Substring
**Time**: $O(n^2)$ | **Space**: $O(1)$

```python
def longest_palindrome(s):
    result = ""
    for i in range(len(s)):
        for lo, hi in [(i, i), (i, i+1)]:  # odd, even
            while lo >= 0 and hi < len(s) and s[lo] == s[hi]:
                if hi - lo + 1 > len(result):
                    result = s[lo:hi+1]
                lo -= 1; hi += 1
    return result
```

---

## 5. Group Anagrams
**Time**: $O(n \cdot m \log m)$ | **Space**: $O(n)$

```python
def group_anagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        groups[tuple(sorted(s))].append(s)
    return list(groups.values())
```

---

## 6. Encode and Decode Strings
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def encode(strs):
    return "".join(f"{len(s)}#{s}" for s in strs)

def decode(s):
    result, i = [], 0
    while i < len(s):
        j = s.index('#', i)
        length = int(s[i:j])
        result.append(s[j+1:j+1+length])
        i = j + 1 + length
    return result
```

---

## 7. Minimum Window Substring
**Time**: $O(n)$ | **Space**: $O(t)$

```python
def min_window(s, t):
    need = Counter(t)
    missing = len(t)
    lo = best_lo = best_hi = 0
    result = ""
    for hi, c in enumerate(s, 1):
        if need[c] > 0: missing -= 1
        need[c] -= 1
        if missing == 0:
            while need[s[lo]] < 0:
                need[s[lo]] += 1; lo += 1
            if not result or hi - lo < len(result):
                result = s[lo:hi]
            need[s[lo]] += 1; missing += 1; lo += 1
    return result
```

---

## 8. Find All Anagrams in a String
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def find_anagrams(s, p):
    need = Counter(p)
    window = Counter(s[:len(p)])
    result = [0] if window == need else []
    for i in range(len(p), len(s)):
        window[s[i]] += 1
        c = s[i - len(p)]
        window[c] -= 1
        if window[c] == 0: del window[c]
        if window == need: result.append(i - len(p) + 1)
    return result
```

---

## 9. Zigzag Conversion
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def convert(s, numRows):
    if numRows == 1: return s
    rows = [''] * numRows
    row, direction = 0, 1
    for c in s:
        rows[row] += c
        if row == 0: direction = 1
        elif row == numRows - 1: direction = -1
        row += direction
    return ''.join(rows)
```

---

## 10. Regular Expression Matching
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def is_match(s, p):
    m, n = len(s), len(p)
    dp = [[False] * (n+1) for _ in range(m+1)]
    dp[0][0] = True
    for j in range(1, n+1):
        if p[j-1] == '*': dp[0][j] = dp[0][j-2]
    for i in range(1, m+1):
        for j in range(1, n+1):
            if p[j-1] in {s[i-1], '.'}:
                dp[i][j] = dp[i-1][j-1]
            elif p[j-1] == '*':
                dp[i][j] = dp[i][j-2]  # zero of preceding
                if p[j-2] in {s[i-1], '.'}:
                    dp[i][j] = dp[i][j] or dp[i-1][j]
    return dp[m][n]
```
