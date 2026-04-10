# Mobile Security Problems

---

## 🟡 1. Certificate Pinning Bypass Detection
**Scenario**: A mobile app validates server certificates against a pinned set. Given a list of connection attempts with certificate hashes, detect mismatches.

**Input**:
```python
pinned = {"sha256:abc123", "sha256:def456"}
attempts = [
    ("api.app.com", "sha256:abc123"),   # valid
    ("api.app.com", "sha256:hacked"),   # MISMATCH!
    ("api.app.com", "sha256:def456"),   # valid
]
```
**Output**: `[("api.app.com", "sha256:hacked")]`

**Hints**:
- Hash set lookup for pinned certs
- O(1) per check

---

## 🟡 2. Secure Storage: Detect Duplicate Secrets
**Scenario**: Mobile keystore has entries `(key_id, secret_hash)`. Detect if any secret is stored under multiple key IDs (secret reuse).

**Input**: `[("k1", "hashA"), ("k2", "hashB"), ("k3", "hashA")]`
**Output**: `{"hashA": ["k1", "k3"]}`

**Hints**:
- Invert the map: hash → [key_ids]
- Return entries with more than 1 key_id

---

## 🟡 3. Permission Scope Minimization
**Scenario**: App requests `n` permissions. Each feature requires a subset. Find the minimum set of permissions covering all features.

**Input**:
```python
features = [{"camera", "storage"}, {"camera"}, {"location", "storage"}]
```
**Output**: `{"camera", "storage", "location"}`

**Hints**:
- Union of all required permissions
- Greedy: add only permissions not yet covered

---

## 🔴 4. Rooted Device Detection Patterns
**Scenario**: Given a list of file paths present on device, check if the device is rooted. Compare against known root indicator patterns.

**Root indicators**: `["/system/bin/su", "/sbin/su", "/system/xbin/mu"]`
**Device paths**: `["/system/bin/sh", "/system/bin/su", "/data/app/com.myapp"]`
**Output**: `True` (device is rooted)

**Hints**:
- Store indicators in a Trie or hash set
- $O(1)$ per check with hash set

---

## 🔴 5. Network Traffic Anomaly Detection
**Scenario**: Monitor encrypted traffic sizes from a mobile app (bytes per second). Flag when traffic deviates significantly from historical baseline (potential data exfiltration).

**Input**: `traffic = [100, 105, 98, 102, 99, 5000, 103, 101]`, `window=3`, `threshold=3x`
**Output**: `[5]` (index of anomalous spike)

**Hints**:
- Sliding window to compute rolling average
- Flag when `current > threshold * rolling_avg`

---

## 🔴 6. Deep Link Hijacking Prevention
**Scenario**: App has registered deep link patterns. Given incoming deep links, detect if any could be used for open redirect attacks (redirect to non-allowlisted domains).

**Allowlist**: `["app.example.com", "auth.example.com"]`
**Input links**: `["app.example.com/home", "evil.com?redirect=app.example.com"]`
**Output**: `["evil.com?redirect=app.example.com"]`  ← redirect attack

**Hints**:
- Parse URL, extract host
- Check host against allowlist (exact match or suffix)
