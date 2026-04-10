# Trees

> Non-linear hierarchical structure. Nodes connected by edges. No cycles.

## Terminology

| Term | Definition |
|------|-----------|
| **Root** | Top node (no parent) |
| **Leaf** | Node with no children |
| **Height** | Longest path from root to leaf |
| **Depth** | Distance from root to node |
| **Subtree** | Tree rooted at any node |

## Binary Tree

> Each node has at most **2 children** (left, right).

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
```

### Traversals

```python
# Inorder: left → root → right (gives sorted order for BST)
def inorder(root):
    if not root: return []
    return inorder(root.left) + [root.val] + inorder(root.right)

# Preorder: root → left → right (copy tree)
def preorder(root):
    if not root: return []
    return [root.val] + preorder(root.left) + preorder(root.right)

# Postorder: left → right → root (delete tree)
def postorder(root):
    if not root: return []
    return postorder(root.left) + postorder(root.right) + [root.val]

# Level Order (BFS)
from collections import deque
def level_order(root):
    if not root: return []
    result, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        result.append(level)
    return result
```

---

## Binary Search Tree (BST)

> Left subtree < node < Right subtree. Enables $O(\log n)$ search.

| Operation | Average | Worst (unbalanced) |
|-----------|---------|-------------------|
| Search | $O(\log n)$ | $O(n)$ |
| Insert | $O(\log n)$ | $O(n)$ |
| Delete | $O(\log n)$ | $O(n)$ |

```python
def search(root, target):
    if not root or root.val == target:
        return root
    if target < root.val:
        return search(root.left, target)
    return search(root.right, target)

def insert(root, val):
    if not root: return TreeNode(val)
    if val < root.val: root.left = insert(root.left, val)
    else: root.right = insert(root.right, val)
    return root
```

---

## Balanced BST

> Height is $O(\log n)$ → guarantees $O(\log n)$ operations.

| Type | Notes |
|------|-------|
| **AVL Tree** | Strict balance (height diff ≤ 1) |
| **Red-Black Tree** | Relaxed balance, used in `TreeMap`/`dict` |

---

## Common Problems

### Max Depth
```python
def max_depth(root):
    if not root: return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

### Validate BST
```python
def is_valid_bst(root, lo=float('-inf'), hi=float('inf')):
    if not root: return True
    if root.val <= lo or root.val >= hi: return False
    return (is_valid_bst(root.left, lo, root.val) and
            is_valid_bst(root.right, root.val, hi))
```

### Lowest Common Ancestor
```python
def lca(root, p, q):
    if not root or root == p or root == q: return root
    left = lca(root.left, p, q)
    right = lca(root.right, p, q)
    return root if left and right else left or right
```

### Diameter of Binary Tree
```python
def diameter(root):
    result = [0]
    def dfs(node):
        if not node: return 0
        left = dfs(node.left)
        right = dfs(node.right)
        result[0] = max(result[0], left + right)
        return 1 + max(left, right)
    dfs(root)
    return result[0]
```

## Use Cases
- File systems (directory tree)
- HTML/XML DOM
- Database indexes (B-trees)
- Decision trees (ML)
- Expression parsing
- Autocomplete (Tries)
