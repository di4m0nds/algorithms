# Backend Security Solutions

---

## 1. IP Blocklist with CIDR Matching
**Time**: $O(n)$ | **Space**: $O(n)$

```python
import ipaddress

class IPBlocklist:
    def __init__(self, cidr_ranges):
        self.networks = [ipaddress.ip_network(r, strict=False) for r in cidr_ranges]

    def is_blocked(self, ip):
        addr = ipaddress.ip_address(ip)
        return any(addr in net for net in self.networks)

# Trie-based for O(32) lookup (bit-by-bit):
class IPTrie:
    def __init__(self):
        self.root = {}

    def add_cidr(self, cidr):
        net = ipaddress.ip_network(cidr, strict=False)
        ip_int = int(net.network_address)
        prefix_len = net.prefixlen
        node = self.root
        for i in range(31, 31 - prefix_len, -1):
            bit = (ip_int >> i) & 1
            node = node.setdefault(bit, {})
        node['block'] = True

    def is_blocked(self, ip):
        ip_int = int(ipaddress.ip_address(ip))
        node = self.root
        for i in range(31, -1, -1):
            if 'block' in node: return True
            bit = (ip_int >> i) & 1
            if bit not in node: return False
            node = node[bit]
        return 'block' in node
```

---

## 2. Log Deduplication
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def deduplicate_logs(logs):
    seen = set()
    result = []
    for log in logs:
        event_id = log.split(':')[0]
        if event_id not in seen:
            seen.add(event_id)
            result.append(log)
    return result
```

---

## 3. Audit Trail Sequence Validation
**Time**: $O(n)$ | **Space**: $O(1)$

```python
def validate_sequence(actions):
    """Valid: must start with login, end with logout, actions in between"""
    TRANSITIONS = {
        'start': {'login'},
        'login': {'action', 'logout'},
        'action': {'action', 'logout'},
        'logout': set()
    }
    state = 'start'
    for action in actions:
        if action not in TRANSITIONS.get(state, set()):
            return False, f"Invalid transition: {state} → {action}"
        state = action
    return state == 'logout', "Sequence must end with logout"
```

---

## 4. SQL Injection Detection
**Time**: $O(n \cdot m)$ | **Space**: $O(m)$

```python
import re

class SQLInjectionDetector:
    PATTERNS = [
        r"'\s*or\s*'1'\s*=\s*'1",
        r";\s*drop\s+table",
        r"--",
        r"union\s+select",
        r"'\s*;\s*",
        r"xp_cmdshell",
        r"exec\s*\(",
    ]
    COMPILED = [re.compile(p, re.IGNORECASE) for p in PATTERNS]

    def is_injection(self, value):
        return any(p.search(value) for p in self.COMPILED)

    def sanitize(self, value):
        """Parameterized queries are always preferred over sanitization"""
        return value.replace("'", "''")  # basic escaping - use params instead!
```

---

## 5. Privilege Escalation Detection
**Time**: $O(V+E)$ | **Space**: $O(V)$

```python
from collections import deque

def can_reach_admin(graph, start, target='admin'):
    """BFS to check if start role can escalate to target role"""
    visited = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        if node == target: return True
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return False

# graph = {'analyst': ['viewer'], 'viewer': ['user'], 'user': ['manager'], 'manager': ['admin']}
# can_reach_admin(graph, 'analyst')  → True (chain exists!)
```

---

## 6. Port Scan Detection
**Time**: $O(n)$ | **Space**: $O(n)$

```python
from collections import defaultdict, deque

def detect_port_scan(connections, k, t):
    # connections = [(src_ip, dst_port, timestamp)]
    ip_data = defaultdict(lambda: {'ports': set(), 'timestamps': deque()})
    flagged = set()

    for src_ip, port, ts in sorted(connections, key=lambda x: x[2]):
        data = ip_data[src_ip]

        # Slide window
        while data['timestamps'] and data['timestamps'][0] <= ts - t:
            data['timestamps'].popleft()

        data['timestamps'].append(ts)
        data['ports'].add(port)

        if len(data['ports']) >= k:
            flagged.add(src_ip)

    return list(flagged)
```

---

## 7. Stale Credential Detection
**Time**: $O(n \log n)$ | **Space**: $O(1)$

```python
import time

def find_stale_credentials(secrets, ttl_days):
    """secrets = [(name, created_timestamp)]"""
    now = time.time()
    ttl_seconds = ttl_days * 86400
    stale = [(name, ts) for name, ts in secrets if now - ts > ttl_seconds]
    return sorted(stale, key=lambda x: x[1])  # oldest first

def days_since(ts):
    return (time.time() - ts) / 86400
```
