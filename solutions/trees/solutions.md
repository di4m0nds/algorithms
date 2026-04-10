# Tree Solutions

---

## 1. Maximum Depth
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def max_depth(root):
    if not root: return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

---

## 2. Invert Binary Tree
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def invert_tree(root):
    if not root: return None
    root.left, root.right = invert_tree(root.right), invert_tree(root.left)
    return root
```

---

## 3. Same Tree
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def is_same_tree(p, q):
    if not p and not q: return True
    if not p or not q or p.val != q.val: return False
    return is_same_tree(p.left, q.left) and is_same_tree(p.right, q.right)
```

---

## 4. Level Order Traversal
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def level_order(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

---

## 5. Validate BST
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def is_valid_bst(root, lo=float('-inf'), hi=float('inf')):
    if not root: return True
    if root.val <= lo or root.val >= hi: return False
    return (is_valid_bst(root.left, lo, root.val) and
            is_valid_bst(root.right, root.val, hi))
```

---

## 6. Kth Smallest in BST
**Time**: $O(h + k)$ | **Space**: $O(h)$

```python
def kth_smallest(root, k):
    stack = []
    while True:
        while root:
            stack.append(root); root = root.left
        root = stack.pop()
        k -= 1
        if k == 0: return root.val
        root = root.right
```

---

## 7. Construct from Preorder + Inorder
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def build_tree(preorder, inorder):
    idx_map = {v: i for i, v in enumerate(inorder)}
    pre = iter(preorder)
    def build(lo, hi):
        if lo > hi: return None
        root = TreeNode(next(pre))
        mid = idx_map[root.val]
        root.left = build(lo, mid - 1)
        root.right = build(mid + 1, hi)
        return root
    return build(0, len(inorder) - 1)
```

---

## 8. Right Side View
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def right_side_view(root):
    result, queue = [], deque([root]) if root else deque()
    while queue:
        for i in range(len(queue)):
            node = queue.popleft()
            if i == len(queue):  # last node in level (after popleft, queue shrank)
                result.append(node.val)
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        # simpler: just append last node val per level
    return result

# Cleaner version:
def right_side_view(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        result.append(queue[-1].val)
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
    return result
```

---

## 9. Lowest Common Ancestor
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def lowest_common_ancestor(root, p, q):
    if not root or root == p or root == q: return root
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    return root if left and right else left or right
```

---

## 10. Serialize / Deserialize Binary Tree
**Time**: $O(n)$ | **Space**: $O(n)$

```python
def serialize(root):
    result = []
    def dfs(node):
        if not node: result.append('N'); return
        result.append(str(node.val))
        dfs(node.left); dfs(node.right)
    dfs(root)
    return ','.join(result)

def deserialize(data):
    vals = iter(data.split(','))
    def dfs():
        v = next(vals)
        if v == 'N': return None
        node = TreeNode(int(v))
        node.left = dfs(); node.right = dfs()
        return node
    return dfs()
```

---

## 11. Binary Tree Maximum Path Sum
**Time**: $O(n)$ | **Space**: $O(h)$

```python
def max_path_sum(root):
    result = [root.val]
    def dfs(node):
        if not node: return 0
        left = max(dfs(node.left), 0)
        right = max(dfs(node.right), 0)
        result[0] = max(result[0], node.val + left + right)
        return node.val + max(left, right)
    dfs(root)
    return result[0]
```
