# Mobile Security Solutions

---

## 1. Certificate Pinning Bypass Detection
**Time**: $O(n)$ | **Space**: $O(p)$

```python
def detect_pinning_bypass(pinned, attempts):
    pinned_set = set(pinned)
    violations = []
    for host, cert_hash in attempts:
        if cert_hash not in pinned_set:
            violations.append((host, cert_hash))
    return violations
```

---

## 2. Detect Duplicate Secrets
**Time**: $O(n)$ | **Space**: $O(n)$

```python
from collections import defaultdict

def find_reused_secrets(entries):
    hash_to_keys = defaultdict(list)
    for key_id, secret_hash in entries:
        hash_to_keys[secret_hash].append(key_id)
    return {h: keys for h, keys in hash_to_keys.items() if len(keys) > 1}
```

---

## 3. Minimum Permission Set
**Time**: $O(n \cdot m)$ | **Space**: $O(p)$

```python
def minimum_permissions(features):
    return set().union(*features)

# With coverage check (greedy set cover - NP-hard, greedy approx):
def greedy_permissions(features):
    required = set()
    for feature in features:
        required |= feature
    return required
```

---

## 4. Rooted Device Detection
**Time**: $O(n)$ | **Space**: $O(m)$

```python
def is_rooted(device_paths, root_indicators):
    indicators = set(root_indicators)
    return any(path in indicators for path in device_paths)

# Trie version for prefix matching
class RootDetector:
    def __init__(self, patterns):
        self.exact = set(patterns)
        # Add prefix patterns if needed
        self.prefixes = [p for p in patterns if p.endswith('*')]

    def check(self, paths):
        for path in paths:
            if path in self.exact: return True
            if any(path.startswith(p[:-1]) for p in self.prefixes): return True
        return False
```

---

## 5. Network Traffic Anomaly Detection
**Time**: $O(n)$ | **Space**: $O(window)$

```python
from collections import deque

def detect_anomalies(traffic, window, threshold):
    anomalies = []
    dq = deque()
    window_sum = 0

    for i, val in enumerate(traffic):
        dq.append(val)
        window_sum += val

        if len(dq) > window:
            window_sum -= dq.popleft()

        if len(dq) == window:
            avg = window_sum / window
            if val > threshold * avg:
                anomalies.append(i)

    return anomalies

# traffic = [100,105,98,102,99,5000,103,101], window=3, threshold=3
# → [5]
```

---

## 6. Deep Link Hijacking Prevention
**Time**: $O(n)$ | **Space**: $O(a)$

```python
from urllib.parse import urlparse, parse_qs

class DeepLinkValidator:
    def __init__(self, allowlist):
        self.allowlist = set(allowlist)

    def _is_allowed_host(self, host):
        return any(
            host == allowed or host.endswith('.' + allowed)
            for allowed in self.allowlist
        )

    def validate(self, links):
        suspicious = []
        for link in links:
            parsed = urlparse(link if '://' in link else 'https://' + link)
            host = parsed.netloc

            if not self._is_allowed_host(host):
                suspicious.append(link)
                continue

            # Check for open redirect in query params
            params = parse_qs(parsed.query)
            for key in ['redirect', 'url', 'next', 'return']:
                if key in params:
                    redirect_host = urlparse(params[key][0]).netloc
                    if redirect_host and not self._is_allowed_host(redirect_host):
                        suspicious.append(link)
                        break

        return suspicious

# validator = DeepLinkValidator(["app.example.com", "auth.example.com"])
# validator.validate(["app.example.com/home", "evil.com?redirect=app.example.com"])
# → ["evil.com?redirect=app.example.com"]
```
