# Graph Problems

---

## 🟡 1. Number of Islands
**Input**:
```
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
```
**Output**: `3`

Count distinct islands (connected groups of `"1"`).

**Hints**:
- DFS/BFS from each unvisited `"1"`, mark visited
- Each DFS call = one island

---

## 🟡 2. Clone Graph
**Input**: Node with val 1 connected to nodes 2 and 4, etc.
**Output**: Deep copy of graph

**Hints**:
- BFS/DFS + hash map of `original → clone`
- Create clone before recursing on neighbors

---

## 🟡 3. Course Schedule (Cycle Detection)
**Input**: `numCourses = 2`, `prerequisites = [[1,0]]`
**Output**: `true` (possible to finish)

Detect if there's a cycle in a directed graph.

**Hints**:
- Topological sort (Kahn's algorithm)
- If all nodes are processed → no cycle

---

## 🟡 4. Pacific Atlantic Water Flow
**Input**: `heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]`
**Output**: `[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]`

Find cells that can flow to both Pacific and Atlantic oceans.

**Hints**:
- Reverse BFS from each ocean's border
- Answer = intersection of reachable sets

---

## 🟡 5. Rotting Oranges
**Input**: `grid = [[2,1,1],[1,1,0],[0,1,1]]`
**Output**: `4` (minutes until all rotten)

**Hints**:
- Multi-source BFS from all rotten oranges simultaneously
- Track fresh orange count; return -1 if any remain

---

## 🟡 6. Walls and Gates
**Input**: Grid with -1 (wall), 0 (gate), INF (empty)
**Output**: Fill each empty room with distance to nearest gate

**Hints**:
- Multi-source BFS from all gates at once

---

## 🔴 7. Word Ladder
**Input**: `beginWord = "hit"`, `endWord = "cog"`, `wordList = ["hot","dot","dog","lot","log","cog"]`
**Output**: `5` (hit → hot → dot → dog → cog)

Find shortest transformation sequence changing one letter at a time.

**Hints**:
- BFS, each word = node, edge = one-letter difference
- Use wildcard patterns `"*it"` to build adjacency list

---

## 🔴 8. Alien Dictionary
**Input**: `words = ["wrt","wrf","er","ett","rftt"]`
**Output**: `"wertf"` (character order)

Derive character ordering from a sorted alien language dictionary.

**Hints**:
- Compare adjacent words to extract ordering rules
- Topological sort on characters

---

## 🔴 9. Network Delay Time
**Input**: `times = [[2,1,1],[2,3,1],[3,4,1]]`, `n = 4`, `k = 2`
**Output**: `2` (time for signal to reach all nodes)

**Hints**:
- Dijkstra from source `k`
- Return max distance; -1 if any node unreachable

---

## 🔴 10. Minimum Cost to Connect All Points
**Input**: `points = [[0,0],[2,2],[3,10],[5,2],[7,0]]`
**Output**: `20`

Minimum spanning tree using Manhattan distance.

**Hints**:
- Prim's algorithm with min-heap
- Or Kruskal's with Union-Find

---

## Real-World Scenarios

### Social Network
> Given a friendship graph, find friend-of-friend suggestions (nodes 2 hops away).
- Apply: BFS with depth limit

### Dependency Resolution
> Package manager: install packages in order respecting dependencies.
- Apply: Topological sort + cycle detection

### City Navigation
> Find shortest route between two cities on a weighted road graph.
- Apply: Dijkstra's algorithm

### Fraud Detection
> Model transactions as a graph. Detect suspicious circular payment chains.
- Apply: Cycle detection (DFS)
