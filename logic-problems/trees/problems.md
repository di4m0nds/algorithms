# Tree Problems

---

## 🟢 1. Maximum Depth of Binary Tree
**Input**: `root = [3,9,20,null,null,15,7]`
**Output**: `3`

**Hints**:
- DFS: `1 + max(depth(left), depth(right))`
- BFS: count levels

---

## 🟢 2. Invert Binary Tree
**Input**: `root = [4,2,7,1,3,6,9]`
**Output**: `[4,7,2,9,6,3,1]`

**Hints**:
- Swap left and right at each node recursively

---

## 🟢 3. Same Tree
**Input**: `p = [1,2,3]`, `q = [1,2,3]`
**Output**: `true`

**Hints**:
- Base cases: both None → True, one None → False
- Recurse on both children

---

## 🟡 4. Binary Tree Level Order Traversal
**Input**: `root = [3,9,20,null,null,15,7]`
**Output**: `[[3],[9,20],[15,7]]`

**Hints**:
- BFS with deque
- Process all nodes at each level before moving to next

---

## 🟡 5. Validate Binary Search Tree
**Input**: `root = [5,1,4,null,null,3,6]`
**Output**: `false`

**Hints**:
- Pass min/max bounds down recursively
- `validate(node, min=-inf, max=+inf)`

---

## 🟡 6. Kth Smallest Element in BST
**Input**: `root = [3,1,4,null,2]`, `k = 1`
**Output**: `1`

**Hints**:
- Inorder traversal gives sorted order
- Return kth element encountered

---

## 🟡 7. Construct Binary Tree from Preorder and Inorder
**Input**: `preorder = [3,9,20,15,7]`, `inorder = [9,3,15,20,7]`
**Output**: Tree rooted at `3`

**Hints**:
- First of preorder = root
- Find root in inorder → splits left/right subtrees

---

## 🟡 8. Binary Tree Right Side View
**Input**: `root = [1,2,3,null,5,null,4]`
**Output**: `[1,3,4]`

**Hints**:
- BFS level order, take last element of each level

---

## 🟡 9. Lowest Common Ancestor
**Input**: `root = [6,2,8,0,4,7,9]`, `p = 2`, `q = 8`
**Output**: `6`

**Hints**:
- If `p` and `q` are in different subtrees → current node is LCA
- Recurse into the subtree containing both

---

## 🔴 10. Serialize and Deserialize Binary Tree
**Task**: Design encode/decode for binary trees to/from strings.

**Hints**:
- BFS or preorder with null markers
- Deserialize using a queue

---

## 🔴 11. Binary Tree Maximum Path Sum
**Input**: `root = [-10,9,20,null,null,15,7]`
**Output**: `42` (path: 15 → 20 → 7)

**Hints**:
- DFS: at each node, track max gain from left and right
- Update global max with `node.val + left_gain + right_gain`
- Return `node.val + max(left_gain, right_gain)` to parent

---

## Real-World Scenarios

### File System Navigation
> Model a directory tree. Find all files matching a pattern (prefix search).
- Apply: DFS + Trie

### Org Chart
> Given a company hierarchy tree, find the common manager of two employees.
- Apply: Lowest Common Ancestor

### Version Control DAG
> Git commits form a DAG. Find the merge base of two branches.
- Apply: LCA on a DAG (BFS from both nodes)
