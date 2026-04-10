# Graphs

> Collection of **nodes (vertices)** connected by **edges**. Models relationships and networks.

## Types

| Type | Description |
|------|-------------|
| **Directed** | Edges have direction (A → B) |
| **Undirected** | Edges go both ways (A — B) |
| **Weighted** | Edges have cost/distance |
| **Cyclic** | Contains cycles |
| **DAG** | Directed Acyclic Graph (no cycles) |

## Representation

### Adjacency List (preferred for sparse graphs)
```python
# Undirected
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A'],
    'D': ['B']
}
```

### Adjacency Matrix (dense graphs / quick edge lookup)
```python
# 0 = no edge, 1 = edge
#     A  B  C  D
mat = [[0, 1, 1, 0],   # A
       [1, 0, 0, 1],   # B
       [1, 0, 0, 0],   # C
       [0, 1, 0, 0]]   # D
```

## Traversals

### DFS — Depth First Search
```python
def dfs(graph, start, visited=None):
    if visited is None: visited = set()
    visited.add(start)
    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
    return visited

# Iterative DFS
def dfs_iter(graph, start):
    visited, stack = set(), [start]
    while stack:
        node = stack.pop()
        if node not in visited:
            visited.add(node)
            stack.extend(graph[node])
    return visited
```

### BFS — Breadth First Search
```python
from collections import deque

def bfs(graph, start):
    visited, queue = {start}, deque([start])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order
```

| | DFS | BFS |
|-|-----|-----|
| Data structure | Stack | Queue |
| Memory | $O(h)$ height | $O(w)$ width |
| Shortest path | ❌ | ✅ (unweighted) |
| Cycle detection | ✅ | ✅ |

## Shortest Path

### Dijkstra's (weighted, no negative edges) — $O((V+E)\log V)$
```python
import heapq

def dijkstra(graph, start):
    dist = {start: 0}
    heap = [(0, start)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist.get(node, float('inf')): continue
        for neighbor, weight in graph[node]:
            new_dist = d + weight
            if new_dist < dist.get(neighbor, float('inf')):
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))
    return dist
```

### Bellman-Ford (handles negative edges) — $O(V \cdot E)$
```python
def bellman_ford(edges, n, start):
    dist = [float('inf')] * n
    dist[start] = 0
    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    return dist
```

## Topological Sort (DAG only)

```python
from collections import deque

def topo_sort(graph, n):
    in_degree = [0] * n
    for u in graph:
        for v in graph[u]:
            in_degree[v] += 1
    queue = deque([i for i in range(n) if in_degree[i] == 0])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    return order if len(order) == n else []  # [] = cycle detected
```

## Union-Find (Disjoint Set)

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py: return False
        if self.rank[px] < self.rank[py]: px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]: self.rank[px] += 1
        return True
```

## Complexity Summary

| Algorithm | Time | Space |
|-----------|------|-------|
| DFS / BFS | $O(V+E)$ | $O(V)$ |
| Dijkstra | $O((V+E)\log V)$ | $O(V)$ |
| Bellman-Ford | $O(V \cdot E)$ | $O(V)$ |
| Topological Sort | $O(V+E)$ | $O(V)$ |
| Union-Find | $O(\alpha(n))$ per op | $O(n)$ |

## Use Cases
- Social networks (friend connections)
- Maps & navigation (Dijkstra)
- Task scheduling (topological sort)
- Network routing
- Cycle detection
- Connected components
