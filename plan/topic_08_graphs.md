# Topic 8 · Graphs – BFS / DFS

**Days 22 – 24 · 2 Easy + 4 Medium · 6 problems total**

A graph is a set of nodes connected by edges. Most graph problems in interviews can
be reduced to: **explore all reachable nodes** (DFS/BFS) from a starting point,
possibly tracking state along the way.

For Data Scientists, think of a graph as an adjacency structure — similar to a
sparse matrix or a network in NetworkX.

---

## Common Tricks Cheatsheet

### 1. DFS on a grid (flood fill)
4-directional grid traversal. Mark cells visited in-place or with a `visited` set.

```python
def dfs(grid, r, c):
    if r < 0 or r >= len(grid) or c < 0 or c >= len(grid[0]):
        return
    if grid[r][c] != target:   # out of bounds or wrong value
        return
    grid[r][c] = visited_marker   # mark in-place
    for dr, dc in [(-1,0),(1,0),(0,-1),(0,1)]:
        dfs(grid, r + dr, c + dc)
```

### 2. BFS on a grid (shortest path / min steps)
BFS guarantees shortest path in an unweighted graph.

```python
from collections import deque
queue = deque([(start_r, start_c, 0)])   # (row, col, distance)
visited = set([(start_r, start_c)])
while queue:
    r, c, dist = queue.popleft()
    for dr, dc in [(-1,0),(1,0),(0,-1),(0,1)]:
        nr, nc = r + dr, c + dc
        if in_bounds(nr, nc) and (nr, nc) not in visited and valid(nr, nc):
            visited.add((nr, nc))
            queue.append((nr, nc, dist + 1))
```

### 3. BFS on a general graph
```python
from collections import deque
def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

### 4. DFS on a general graph (iterative)
```python
def dfs(graph, start):
    visited = set()
    stack = [start]
    while stack:
        node = stack.pop()
        if node in visited: continue
        visited.add(node)
        for neighbor in graph[node]:
            stack.append(neighbor)
```

### 5. Count connected components
Iterate over all nodes; for each unvisited node, launch a DFS/BFS and increment
the component count.

```python
components = 0
for node in all_nodes:
    if node not in visited:
        dfs(node)          # marks all reachable nodes
        components += 1
```

### 6. Multi-source BFS
When you want the minimum distance from *any* of several source nodes, add all
sources to the queue at the start (with distance 0). BFS will naturally spread
outward from all sources simultaneously.

```python
queue = deque()
for r, c in sources:
    queue.append((r, c, 0))
    visited.add((r, c))
```

### 7. "Surround" / border-first trick
For problems where cells connected to the border are "safe", first DFS/BFS from
all border cells to mark them, then process the remaining cells.

---

## Problems

### Easy

#### E1 · Flood Fill — LeetCode #733
**Link:** https://leetcode.com/problems/flood-fill/

**Problem:** Given a 2-D image (grid of integers), a starting pixel `(sr, sc)`,
and a new color, perform a flood fill: change the color of the starting pixel and
all connected pixels of the same color to the new color.

**Example:**
```
Input:  image = [[1,1,1],[1,1,0],[1,0,1]], sr=1, sc=1, color=2
Output: [[2,2,2],[2,2,0],[2,0,1]]
```

**Hint:** Classic DFS on grid. Handle the edge case where `image[sr][sc] == color`
already (return immediately to avoid infinite recursion). Recursively fill the four
neighbors that have the original color.

---

#### E2 · Find the Town Judge — LeetCode #997
**Link:** https://leetcode.com/problems/find-the-town-judge/

**Problem:** In a town of `n` people, the town judge trusts nobody and everybody
trusts the judge. Given a list of trust pairs `[a, b]` (a trusts b), find the
judge or return -1.

**Example:**
```
Input:  n = 3, trust = [[1,3],[2,3]]
Output: 3
```

**Hint:** Think in terms of in-degree and out-degree. Build two arrays: `trust_in[i]`
(how many people trust person i) and `trust_out[i]` (how many people person i
trusts). The judge has `trust_in[judge] == n - 1` and `trust_out[judge] == 0`.
Alternatively, use a single `score` array: `+1` for being trusted, `-1` for trusting
someone. The judge has score `n - 1`.

---

### Medium

#### M1 · Number of Islands — LeetCode #200
**Link:** https://leetcode.com/problems/number-of-islands/

**Problem:** Given a 2-D binary grid where `'1'` is land and `'0'` is water, return
the number of islands. An island is surrounded by water and is formed by connecting
adjacent lands horizontally or vertically.

**Example:**
```
Input:
11110
11010
11000
00000
Output: 1
```

**Hint:** Count connected components using DFS. For each unvisited `'1'`, launch a
DFS that marks all connected land cells as visited (change to `'0'` or use a `visited`
set). Increment the island count each time you start a new DFS.

---

#### M2 · Clone Graph — LeetCode #133
**Link:** https://leetcode.com/problems/clone-graph/

**Problem:** Given a reference to a node in a connected undirected graph, return a
deep copy of the graph. Each node has a `val` and a list of `neighbors`.

**Example:**
```
Input:  Node 1 connected to 2, 4; Node 2 connected to 1, 3; etc.
Output: Deep copy of the entire graph
```

**Hint:** Use a `visited` dict mapping original nodes to their clones. DFS (or BFS)
from the start node. When you encounter a node not yet in `visited`, create its
clone and add it. For each neighbor, recursively clone and add to the current
clone's neighbors list. Return `visited[node]`.

---

#### M3 · Rotting Oranges — LeetCode #994
**Link:** https://leetcode.com/problems/rotting-oranges/

**Problem:** You are given a grid where `0` = empty, `1` = fresh orange, `2` =
rotten orange. Every minute, each fresh orange adjacent to a rotten orange becomes
rotten. Return the minimum number of minutes until no fresh orange remains, or -1
if impossible.

**Example:**
```
Input:
[[2,1,1],[1,1,0],[0,1,1]]
Output: 4
```

**Hint:** Multi-source BFS. Start with all rotten oranges in the queue at time 0.
BFS spreads rottenness one layer per minute. Count remaining fresh oranges. If any
remain after BFS ends, return -1. Time = number of BFS levels - 1.

---

#### M4 · Pacific Atlantic Water Flow — LeetCode #417
**Link:** https://leetcode.com/problems/pacific-atlantic-water-flow/

**Problem:** You are given an `m × n` island. The Pacific ocean touches the top and
left borders; the Atlantic touches the bottom and right borders. Water flows from
higher or equal elevation to lower. Return all cells from which water can flow to
both oceans.

**Example:**
```
Input: heights = [[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]
Output: [[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
```

**Hint:** Reverse the flow direction. BFS/DFS *from the ocean borders* uphill
(to equal or higher cells). Run two separate BFS passes — one from Pacific borders,
one from Atlantic borders. A cell that is reachable from both is in the answer.
Use the border-first trick.
