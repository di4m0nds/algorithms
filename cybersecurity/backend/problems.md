# Backend / Server Security Problems

---

## 🟡 1. IP Blocklist with CIDR Matching
**Scenario**: Server must block IPs matching CIDR ranges. Given an incoming IP, determine if it's blocked.

**Blocklist**: `["192.168.1.0/24", "10.0.0.0/8"]`
**Input**: `"192.168.1.42"` → blocked

**Hints**:
- Convert IP to 32-bit integer
- Check if IP falls within each CIDR range using bitmask
- Trie on bits for efficient prefix matching

---

## 🟡 2. Log File Deduplication
**Scenario**: Server logs contain duplicate entries (same event_id). Deduplicate while preserving order.

**Input**: `["e1:login", "e2:request", "e1:login", "e3:logout"]`
**Output**: `["e1:login", "e2:request", "e3:logout"]`

**Hints**:
- Hash set to track seen IDs
- Preserve insertion order

---

## 🟡 3. Audit Trail: Detect Sequence Anomalies
**Scenario**: User actions must follow a valid sequence: `login → action → logout`. Detect invalid sequences.

**Valid**: `[login, action, action, logout]`
**Invalid**: `[action, logout]` (action without login)

**Hints**:
- Stack or state machine
- Define valid transitions as a graph

---

## 🟡 4. SQL Injection Pattern Detection
**Scenario**: Detect common SQL injection patterns in query parameters.

**Known patterns**: `["' OR '1'='1", "'; DROP TABLE", "--", "UNION SELECT"]`
**Input**: `"username=admin'--"` → detected

**Hints**:
- Multi-string search (Aho-Corasick or simple)
- Normalize input (strip extra spaces, lowercase)

---

## 🔴 5. Privilege Escalation Detection (Graph)
**Scenario**: User permissions form a directed graph (role A → role B = A can impersonate B). Detect if a user can reach `admin` role.

**Graph**: `{user → manager → admin}`
**Input**: user `"analyst"`, role graph
**Output**: `True/False` — can analyst reach admin?

**Hints**:
- BFS/DFS from user node
- Check if `admin` is reachable

---

## 🔴 6. Intrusion Detection: Port Scan Detection
**Scenario**: Given a list of `(src_ip, dst_port, timestamp)` entries, detect if any source IP scanned more than `k` distinct ports within `t` seconds (port scan).

**Input**: `[("attacker", 22, 100), ("attacker", 80, 200), ("attacker", 443, 300)]`, `k=3`, `t=500`
**Output**: `["attacker"]`

**Hints**:
- Per IP: sliding window over timestamps + set of ports
- Flag when distinct ports ≥ k in window

---

## 🔴 7. Secret Rotation: Stale Credential Detection
**Scenario**: System stores secrets with creation timestamps. Flag secrets older than TTL days.

**Input**: `[("db_pass", 1700000000), ("api_key", 1680000000)]`, `ttl_days=30`
**Output**: stale secrets

**Hints**:
- Compare `now - created_at > ttl * 86400`
- Sort by age, return those exceeding TTL

---

## Real-World Design

### Distributed Rate Limiter (Redis-style)
> Handle rate limiting across multiple backend servers using a shared token bucket or sliding window.
- Apply: Sliding window counter in distributed KV store

### Honeypot Detection
> Flag requests that access known honeypot endpoints (endpoints that no legitimate user should reach).
- Apply: Trie of honeypot paths + hash set

### Zero-Trust Network: Shortest Trust Path
> In a zero-trust network where nodes must have explicit trust relationships, find if two services can communicate.
- Apply: BFS / shortest path on trust graph
