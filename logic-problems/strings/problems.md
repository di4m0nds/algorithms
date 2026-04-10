# String Problems

---

## 🟢 1. Valid Anagram
**Input**: `s = "anagram"`, `t = "nagaram"`
**Output**: `true`

Determine if `t` is an anagram of `s`.

**Hints**:
- Count character frequencies
- `Counter(s) == Counter(t)` or sort both

---

## 🟢 2. Valid Palindrome
**Input**: `s = "A man, a plan, a canal: Panama"`
**Output**: `true`

Ignore non-alphanumeric, case-insensitive.

**Hints**:
- Two pointers, skip non-alphanumeric
- `s.lower()` + `isalnum()`

---

## 🟡 3. Longest Substring Without Repeating Characters
**Input**: `s = "abcabcbb"`
**Output**: `3` (substring `"abc"`)

**Hints**:
- Sliding window + set or dict
- Move left pointer past the duplicate

---

## 🟡 4. Longest Palindromic Substring
**Input**: `s = "babad"`
**Output**: `"bab"` or `"aba"`

**Hints**:
- Expand around center for each character
- Handle both odd and even length palindromes

---

## 🟡 5. Group Anagrams
**Input**: `strs = ["eat","tea","tan","ate","nat","bat"]`
**Output**: `[["bat"],["nat","tan"],["ate","eat","tea"]]`

**Hints**:
- Key = sorted string or character count tuple
- Use `defaultdict(list)`

---

## 🟡 6. Encode and Decode Strings
**Task**: Design encode/decode for a list of strings. Must handle any character including `#`, `/`, etc.

**Example**:
```
encode(["lint","code","love","you"]) → "4#lint4#code4#love3#you"
decode("4#lint4#code4#love3#you") → ["lint","code","love","you"]
```

**Hints**:
- Length-prefix encoding: `f"{len(s)}#{s}"`
- Decode: read length, jump past `#`, read `length` chars

---

## 🟡 7. Minimum Window Substring
**Input**: `s = "ADOBECODEBANC"`, `t = "ABC"`
**Output**: `"BANC"`

Find smallest substring of `s` containing all chars in `t`.

**Hints**:
- Sliding window + Counter
- Track how many characters are "satisfied"

---

## 🟡 8. Find All Anagrams in a String
**Input**: `s = "cbaebabacd"`, `p = "abc"`
**Output**: `[0, 6]`

**Hints**:
- Fixed-size sliding window = `len(p)`
- Compare character frequencies

---

## 🔴 9. Zigzag Conversion
**Input**: `s = "PAYPALISHIRING"`, `numRows = 3`
**Output**: `"PAHNAPLSIIGYIR"`

**Hints**:
- Simulate rows with direction flag
- Collect rows into result

---

## 🔴 10. Regular Expression Matching
**Input**: `s = "aa"`, `p = "a*"`
**Output**: `true`

Implement `.*` matching where `.` = any char, `*` = zero or more of preceding.

**Hints**:
- DP: `dp[i][j]` = does `s[:i]` match `p[:j]`?
- Handle `*` by considering zero or one+ use of preceding char

---

## Real-World Scenarios

### Search Engine Query Normalization
> Normalize user queries: lowercase, remove punctuation, dedup tokens.
- Apply: string manipulation + Counter

### Log Pattern Matching
> Given server logs, find all entries matching a pattern like `"GET * HTTP/1.1"`.
- Apply: sliding window or regex matching

### Username Availability
> Given a set of taken usernames, suggest closest available (anagram or +1 char).
- Apply: string frequency + hash set
