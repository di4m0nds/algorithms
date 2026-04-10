# Graph Solutions

---

## 1. Number of Islands
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def num_islands(grid):
    count = 0
    def dfs(r, c):
        if r < 0 or r >= len(grid) or c < 0 or c >= len(grid[0]) or grid[r][c] != '1':
            return
        grid[r][c] = '0'
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            dfs(r+dr, c+dc)
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == '1':
                dfs(r, c); count += 1
    return count
```

---

## 2. Clone Graph
**Time**: $O(V+E)$ | **Space**: $O(V)$

```python
def clone_graph(node):
    if not node: return None
    clones = {}
    def dfs(n):
        if n in clones: return clones[n]
        clone = Node(n.val)
        clones[n] = clone
        for neighbor in n.neighbors:
            clone.neighbors.append(dfs(neighbor))
        return clone
    return dfs(node)
```

---

## 3. Course Schedule
**Time**: $O(V+E)$ | **Space**: $O(V+E)$

```python
def can_finish(numCourses, prerequisites):
    graph = defaultdict(list)
    for a, b in prerequisites: graph[b].append(a)
    # 0=unvisited, 1=visiting, 2=done
    state = [0] * numCourses
    def dfs(node):
        if state[node] == 1: return False  # cycle
        if state[node] == 2: return True
        state[node] = 1
        if not all(dfs(nb) for nb in graph[node]): return False
        state[node] = 2
        return True
    return all(dfs(i) for i in range(numCourses))
```

---

## 4. Pacific Atlantic Water Flow
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def pacific_atlantic(heights):
    m, n = len(heights), len(heights[0])
    def bfs(starts):
        visited = set(starts)
        queue = deque(starts)
        while queue:
            r, c = queue.popleft()
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r+dr, c+dc
                if 0<=nr<m and 0<=nc<n and (nr,nc) not in visited and heights[nr][nc] >= heights[r][c]:
                    visited.add((nr,nc)); queue.append((nr,nc))
        return visited
    pac = bfs([(0,c) for c in range(n)] + [(r,0) for r in range(m)])
    atl = bfs([(m-1,c) for c in range(n)] + [(r,n-1) for r in range(m)])
    return [[r,c] for r,c in pac if (r,c) in atl]
```

---

## 5. Rotting Oranges
**Time**: $O(m \cdot n)$ | **Space**: $O(m \cdot n)$

```python
def oranges_rotting(grid):
    m, n = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    for r in range(m):
        for c in range(n):
            if grid[r][c] == 2: queue.append((r,c,0))
            elif grid[r][c] == 1: fresh += 1
    minutes = 0
    while queue:
        r, c, t = queue.popleft()
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r+dr, c+dc
            if 0<=nr<m and 0<=nc<n and grid[nr][nc] == 1:
                grid[nr][nc] = 2; fresh -= 1
                queue.append((nr,nc,t+1)); minutes = t+1
    return minutes if fresh == 0 else -1
```

---

## 6. Word Ladder
**Time**: $O(n \cdot m^2)$ | **Space**: $O(n \cdot m)$

```python
def ladder_length(beginWord, endWord, wordList):
    word_set = set(wordList)
    if endWord not in word_set: return 0
    queue = deque([(beginWord, 1)])
    visited = {beginWord}
    while queue:
        word, steps = queue.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + c + word[i+1:]
                if new_word == endWord: return steps + 1
                if new_word in word_set and new_word not in visited:
                    visited.add(new_word); queue.append((new_word, steps+1))
    return 0
```

---

## 7. Network Delay Time
**Time**: $O((V+E)\log V)$ | **Space**: $O(V+E)$

```python
def network_delay_time(times, n, k):
    graph = defaultdict(list)
    for u, v, w in times: graph[u].append((v, w))
    dist = {k: 0}
    heap = [(0, k)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist.get(node, float('inf')): continue
        for neighbor, weight in graph[node]:
            new_dist = d + weight
            if new_dist < dist.get(neighbor, float('inf')):
                dist[neighbor] = new_dist
                heapq.heappush(heap, (new_dist, neighbor))
    return max(dist.values()) if len(dist) == n else -1
```
