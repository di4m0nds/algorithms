# Web Security Solutions

---

## 1. Rate Limiter (Sliding Window)
**Time**: $O(1)$ amortized | **Space**: $O(users \cdot k)$

```python
from collections import defaultdict, deque

class RateLimiter:
    def __init__(self, k, window_ms):
        self.k = k
        self.window = window_ms
        self.requests = defaultdict(deque)

    def is_allowed(self, user_id, timestamp):
        dq = self.requests[user_id]
        # Remove timestamps outside window
        while dq and dq[0] <= timestamp - self.window:
            dq.popleft()
        if len(dq) >= self.k:
            return False
        dq.append(timestamp)
        return True

# Usage:
# limiter = RateLimiter(k=5, window_ms=1000)
# limiter.is_allowed("alice", 100)  → True
```

---

## 2. Detect Login Brute Force
**Time**: $O(n)$ | **Space**: $O(n)$

```python
from collections import defaultdict, deque

def detect_brute_force(attempts, k, t):
    windows = defaultdict(deque)
    flagged = set()
    for user, ts in attempts:
        dq = windows[user]
        while dq and dq[0] <= ts - t:
            dq.popleft()
        dq.append(ts)
        if len(dq) >= k:
            flagged.add(user)
    return list(flagged)
```

---

## 3. URL Blocklist with Wildcard (Simple)
**Time**: $O(n \cdot m)$ | **Space**: $O(n)$

```python
import fnmatch

class URLBlocklist:
    def __init__(self, patterns):
        self.patterns = patterns

    def is_blocked(self, url):
        return any(fnmatch.fnmatch(url, p) for p in self.patterns)

# Advanced: Trie-based for O(m) per lookup
class TrieBlocklist:
    def __init__(self):
        self.root = {}

    def add(self, pattern):
        parts = pattern.split('.')
        node = self.root
        for p in parts:
            node = node.setdefault(p, {})
        node['$'] = True

    def is_blocked(self, url):
        parts = url.split('.')
        def match(node, i):
            if '$' in node: return True
            if i == len(parts): return False
            p = parts[i]
            return ('*' in node and match(node['*'], i+1)) or \
                   (p in node and match(node[p], i+1))
        return match(self.root, 0)
```

---

## 4. Session Token Store (LRU)
**Time**: $O(1)$ | **Space**: $O(N)$

```python
from collections import OrderedDict
import time

class SessionStore:
    def __init__(self, capacity, ttl_seconds):
        self.cap = capacity
        self.ttl = ttl_seconds
        self.store = OrderedDict()  # token → (data, expiry)

    def get_session(self, token):
        if token not in self.store: return None
        data, expiry = self.store[token]
        if time.time() > expiry:
            del self.store[token]; return None
        self.store.move_to_end(token)
        return data

    def create_session(self, token, data):
        if token in self.store: self.store.move_to_end(token)
        self.store[token] = (data, time.time() + self.ttl)
        if len(self.store) > self.cap:
            self.store.popitem(last=False)  # evict LRU
```

---

## 5. XSS Payload Detection
**Time**: $O(n \cdot m)$ simple | **Space**: $O(m)$

```python
class XSSDetector:
    PAYLOADS = ["<script", "javascript:", "onerror=", "onload=",
                "eval(", "document.cookie", "alert(", "src=x"]

    def is_malicious(self, user_input):
        lower = user_input.lower()
        return any(p in lower for p in self.PAYLOADS)

    def sanitize(self, user_input):
        """HTML-escape dangerous characters"""
        replacements = {'<': '&lt;', '>': '&gt;', '"': '&quot;',
                        "'": '&#x27;', '/': '&#x2F;'}
        return ''.join(replacements.get(c, c) for c in user_input)

# Usage:
# detector = XSSDetector()
# detector.is_malicious('<script>alert(1)</script>')  → True
# detector.sanitize('<b>hello</b>')  → '&lt;b&gt;hello&lt;&#x2F;b&gt;'
```

---

## 6. CSRF Token Validation
**Time**: $O(n \log n)$ | **Space**: $O(n)$

```python
import heapq, time

class CSRFValidator:
    def __init__(self, ttl):
        self.issued = {}    # token → issue_time
        self.used = set()   # used tokens
        self.ttl = ttl
        self.expiry_heap = []  # (expire_time, token)

    def issue(self, token):
        ts = time.time()
        self.issued[token] = ts
        heapq.heappush(self.expiry_heap, (ts + self.ttl, token))

    def validate(self, token):
        self._cleanup()
        if token not in self.issued: return "INVALID"
        if token in self.used: return "REUSED"
        if time.time() > self.issued[token] + self.ttl: return "EXPIRED"
        self.used.add(token)
        return "VALID"

    def _cleanup(self):
        now = time.time()
        while self.expiry_heap and self.expiry_heap[0][0] <= now:
            _, token = heapq.heappop(self.expiry_heap)
            self.issued.pop(token, None)
            self.used.discard(token)
```

---

## 7. Top-K CSP Violation Sources
**Time**: $O(n \log k)$ | **Space**: $O(n)$

```python
import heapq
from collections import defaultdict, deque

def top_k_violations(reports, k, window_secs):
    # reports = [(source, timestamp), ...]
    source_count = defaultdict(int)
    source_queue = defaultdict(deque)

    for source, ts in reports:
        dq = source_queue[source]
        while dq and dq[0] <= ts - window_secs:
            dq.popleft()
            source_count[source] -= 1
        dq.append(ts)
        source_count[source] += 1

    return heapq.nlargest(k, source_count.items(), key=lambda x: x[1])
```
