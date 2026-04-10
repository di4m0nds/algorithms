# Tries (Prefix Trees)

> Tree-based structure where each node represents a **character**. Optimized for string prefix operations.

## Complexity

| Operation | Time | Space |
|-----------|------|-------|
| Insert | $O(m)$ | $O(m)$ |
| Search | $O(m)$ | $O(1)$ |
| Prefix search | $O(m)$ | $O(1)$ |
| Delete | $O(m)$ | $O(1)$ |

*$m$ = length of word*

## Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):             # O(m)
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word):             # O(m)
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def starts_with(self, prefix):      # O(m)
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True

    def get_words_with_prefix(self, prefix):   # O(m + k)
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        results = []
        self._dfs(node, prefix, results)
        return results

    def _dfs(self, node, current, results):
        if node.is_end:
            results.append(current)
        for char, child in node.children.items():
            self._dfs(child, current + char, results)
```

## Wildcard Search

```python
def search_wildcard(self, word):
    """Supports '.' as wildcard matching any char"""
    def dfs(node, i):
        if i == len(word):
            return node.is_end
        c = word[i]
        if c == '.':
            return any(dfs(child, i+1) for child in node.children.values())
        if c not in node.children:
            return False
        return dfs(node.children[c], i+1)
    return dfs(self.root, 0)
```

## vs. Hash Map for Strings

| | Hash Map | Trie |
|-|----------|------|
| Exact lookup | $O(m)$ | $O(m)$ |
| Prefix search | ❌ $O(n \cdot m)$ | ✅ $O(m)$ |
| Sorted iteration | ❌ | ✅ |
| Memory | Less | More |

## Use Cases
- Autocomplete / typeahead
- Spell checking
- IP routing tables
- Word games (Boggle, Scrabble)
- DNA sequence matching
- Search engine indexing
