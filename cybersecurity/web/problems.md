# Web Security Problems

---

## 🟡 1. Rate Limiter (Sliding Window)
**Scenario**: API endpoint must allow at most `k` requests per user per `t` seconds.

**Task**: Design a rate limiter.
- `is_allowed(user_id, timestamp)` → `True` if request allowed, `False` if rate-limited.

**Constraints**:
- Timestamps in milliseconds
- `k = 5`, `t = 1000` (5 requests per second)

**Hints**:
- Sliding window over recent timestamps per user
- Use `deque` to store timestamps; pop stale ones

---

## 🟡 2. Detect Login Brute Force
**Scenario**: A user has `n` failed login attempts. Given a list of `(user_id, timestamp)`, detect users with ≥ `k` failed attempts within `t` seconds.

**Input**: `attempts = [("alice", 100), ("alice", 200), ("alice", 300), ("bob", 100)]`, `k=3`, `t=500`
**Output**: `["alice"]`

**Hints**:
- Group by user, then sliding window on timestamps
- $O(n)$ time

---

## 🟡 3. URL Blocklist with Wildcard
**Scenario**: Security team maintains a blocklist of URL patterns. Check if a given URL matches any blocked pattern.

**Blocked patterns**: `["*.evil.com", "phish.*", "bad.site/*/login"]`
**Input URL**: `"login.evil.com"` → blocked

**Hints**:
- Trie for prefix/suffix matching
- Split URL into components, match segment-by-segment

---

## 🟡 4. Session Token Store (LRU)
**Scenario**: Web server manages active user sessions. Sessions expire after inactivity. Max `N` active sessions in memory.

**Task**: Implement session store with `get_session(token)`, `create_session(token, data)`.
- Evict least recently used session when full.

**Hints**:
- LRU Cache (doubly linked list + hash map)
- TTL: add expiry timestamp to each node

---

## 🔴 5. XSS Payload Detection
**Scenario**: Sanitize user input. Given a string, detect if it contains any pattern from a set of known XSS payloads.

**Payload patterns**: `["<script>", "javascript:", "onerror=", "onload="]`
**Input**: `'<img src=x onerror=alert(1)>'` → detected

**Hints**:
- Aho-Corasick (multi-pattern string matching) → $O(n + m)$
- Or Trie of patterns with BFS fallback links
- Simple version: `any(p in s.lower() for p in patterns)` → $O(n \cdot m)$

---

## 🔴 6. CSRF Token Validation
**Scenario**: Server generates CSRF tokens. Given a list of issued tokens and incoming request tokens, find:
1. Reused tokens (token used more than once)
2. Expired tokens (timestamp > TTL)
3. Tokens not in the issued set

**Hints**:
- Hash set for O(1) lookup
- Min-heap for TTL expiry
- Counter for reuse detection

---

## 🔴 7. Content Security Policy Violation Log Analysis
**Scenario**: Given a stream of CSP violation reports, find the top-`k` most reported violation sources in the last hour.

**Input**: `[(source_url, timestamp), ...]`
**Output**: Top-k sources

**Hints**:
- Sliding window over last 3600 seconds
- Counter + min-heap of size k

---

## Real-World Design

### WAF (Web Application Firewall) Rule Matching
> Given thousands of request attributes (headers, params, path), match against a set of rules efficiently.
- Apply: Trie for path matching, hash set for header checks

### OAuth Token Lifecycle
> Manage refresh and access tokens with automatic expiry and reuse detection.
- Apply: LRU + hash map + TTL queue
