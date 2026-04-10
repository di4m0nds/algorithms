# Linked List Problems

---

## 🟢 1. Reverse Linked List
**Input**: `1 → 2 → 3 → 4 → 5`
**Output**: `5 → 4 → 3 → 2 → 1`

**Hints**:
- Three pointers: prev, cur, next
- Iterative or recursive

---

## 🟢 2. Merge Two Sorted Lists
**Input**: `l1 = 1→2→4`, `l2 = 1→3→4`
**Output**: `1→1→2→3→4→4`

**Hints**:
- Dummy head node simplifies logic
- Compare heads, advance the smaller

---

## 🟡 3. Linked List Cycle Detection
**Input**: List with a cycle at position 2
**Output**: `true`

**Hints**:
- Floyd's: slow/fast pointers
- If they meet → cycle exists

---

## 🟡 4. Find Start of Cycle
**Input**: List with cycle starting at node with val 3
**Output**: Node with val 3

**Hints**:
- Floyd's: after meeting, reset one pointer to head
- Move both at speed 1 → meet at cycle start

---

## 🟡 5. Remove Nth Node From End
**Input**: `1→2→3→4→5`, `n = 2`
**Output**: `1→2→3→5`

**Hints**:
- Two pointers: advance fast by n, then move both
- Delete slow.next when fast reaches end

---

## 🟡 6. Reorder List
**Input**: `1→2→3→4→5`
**Output**: `1→5→2→4→3`

**Hints**:
1. Find middle
2. Reverse second half
3. Merge two halves alternately

---

## 🟡 7. LRU Cache
**Task**: Design a cache with `get` and `put` in $O(1)$.

**Hints**:
- Doubly linked list + hash map
- Head = most recent, Tail = least recent
- On access: move to head; on overflow: evict tail

---

## 🔴 8. Merge K Sorted Lists
**Input**: `lists = [1→4→5, 1→3→4, 2→6]`
**Output**: `1→1→2→3→4→4→5→6`

**Hints**:
- Min-heap: push `(val, list_index, node)` for each list head
- Pop min, add to result, push next node from same list

---

## 🔴 9. Reverse Nodes in K-Group
**Input**: `1→2→3→4→5`, `k = 2`
**Output**: `2→1→4→3→5`

Reverse every k nodes. If remaining < k, leave as-is.

**Hints**:
- Count k nodes ahead, reverse group, connect to next group
- Recursion or iterative with pointers

---

## Real-World Scenarios

### Browser History
> Implement forward/back navigation with a doubly linked list.
- Apply: Doubly linked list with current pointer

### Music Playlist
> Circular playlist with shuffle and skip-to-next.
- Apply: Circular linked list

### Cache System (LRU)
> Web server caches recent responses. Evict least recently used when full.
- Apply: LRU Cache (doubly linked list + hashmap)
