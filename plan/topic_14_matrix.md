# Topic 14 · Matrix & 2-D Arrays

**Days 40 – 42 · 2 Easy + 4 Medium · 6 problems total**

Matrices are native territory for Data Scientists — NumPy, images, grids, and
adjacency representations are all 2-D arrays. Interview matrix problems focus
on **in-place manipulation** (rotation, spiral traversal), **layered BFS/DFS
on a grid**, and **prefix-sum 2-D tricks**. Recognising the row/column index
arithmetic is the main skill to build.

---

## Common Tricks Cheatsheet

### 1. Four-directional grid traversal
```python
dirs = [(0,1),(0,-1),(1,0),(-1,0)]   # right, left, down, up

def in_bounds(r, c, rows, cols):
    return 0 <= r < rows and 0 <= c < cols

for dr, dc in dirs:
    nr, nc = r + dr, c + dc
    if in_bounds(nr, nc, rows, cols):
        ...
```

### 2. Rotate a matrix 90° clockwise in-place
Transpose then reverse each row:
```python
n = len(matrix)
# Transpose
for i in range(n):
    for j in range(i + 1, n):
        matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
# Reverse each row
for row in matrix:
    row.reverse()
```

### 3. Spiral traversal
Maintain four boundaries (`top`, `bottom`, `left`, `right`) and shrink them
inward after each side is consumed:
```python
top, bottom, left, right = 0, rows - 1, 0, cols - 1
while top <= bottom and left <= right:
    for c in range(left, right + 1):   result.append(matrix[top][c])
    top += 1
    for r in range(top, bottom + 1):   result.append(matrix[r][right])
    right -= 1
    if top <= bottom:
        for c in range(right, left - 1, -1): result.append(matrix[bottom][c])
        bottom -= 1
    if left <= right:
        for r in range(bottom, top - 1, -1): result.append(matrix[r][left])
        left += 1
```

### 4. 2-D prefix sums
Pre-compute `P[i][j]` = sum of all elements in the rectangle `[0,0] → [i-1,j-1]`:
```python
P = [[0]*(cols+1) for _ in range(rows+1)]
for i in range(1, rows+1):
    for j in range(1, cols+1):
        P[i][j] = matrix[i-1][j-1] + P[i-1][j] + P[i][j-1] - P[i-1][j-1]

# Sum of sub-rectangle (r1,c1) → (r2,c2)  (0-indexed, inclusive):
def query(r1, c1, r2, c2):
    return P[r2+1][c2+1] - P[r1][c2+1] - P[r2+1][c1] + P[r1][c1]
```
This is the 2-D analogue of NumPy's `cumsum` — essential for fast region sums.

### 5. BFS flood-fill / island counting
```python
from collections import deque
visited = set()

def bfs(r, c):
    q = deque([(r, c)])
    visited.add((r, c))
    while q:
        r, c = q.popleft()
        for dr, dc in dirs:
            nr, nc = r+dr, c+dc
            if in_bounds(nr,nc,rows,cols) and (nr,nc) not in visited and grid[nr][nc] == '1':
                visited.add((nr,nc))
                q.append((nr,nc))
```

---

## Problems

### Easy

#### E1 · Flood Fill — LeetCode #733
**Link:** https://leetcode.com/problems/flood-fill/

**Problem:** Given an `m × n` integer grid `image`, a starting pixel `(sr, sc)`,
and a `color`, flood-fill the connected region (4-directionally) with the new
color. Return the modified image.

**Example:**
```
Input:  image = [[1,1,1],[1,1,0],[1,0,1]], sr=1, sc=1, color=2
Output: [[2,2,2],[2,2,0],[2,0,1]]
```

**Hint:** BFS or DFS from `(sr, sc)`. Only expand to neighbours with the
original color. Be careful: if the starting pixel already has the target color,
return immediately to avoid infinite loops.

---

#### E2 · Transpose Matrix — LeetCode #867
**Link:** https://leetcode.com/problems/transpose-matrix/

**Problem:** Given an `m × n` matrix, return its transpose (rows become columns).

**Example:**
```
Input:  matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[1,4,7],[2,5,8],[3,6,9]]
```

**Hint:** `result[j][i] = matrix[i][j]`. One-liner with list comprehension:
`[[matrix[i][j] for i in range(rows)] for j in range(cols)]`. Equivalent to
NumPy's `matrix.T`.

---

### Medium

#### M1 · Rotate Image — LeetCode #48
**Link:** https://leetcode.com/problems/rotate-image/

**Problem:** Rotate an `n × n` matrix 90° clockwise **in-place**.

**Example:**
```
Input:  [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

**Hint:** Transpose then reverse each row (trick #2). Both steps are in-place
O(n²). Think of it as: after transposing, column `j` of the original becomes
row `j` of the transposed; reversing puts it in the right column order.

---

#### M2 · Spiral Matrix — LeetCode #54
**Link:** https://leetcode.com/problems/spiral-matrix/

**Problem:** Given an `m × n` matrix, return all elements in spiral order.

**Example:**
```
Input:  [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]
```

**Hint:** Four-boundary approach from trick #3. Advance the boundary after
consuming each side. Check `top <= bottom` and `left <= right` before the
bottom and left passes to avoid double-counting on non-square matrices.

---

#### M3 · Set Matrix Zeroes — LeetCode #73
**Link:** https://leetcode.com/problems/set-matrix-zeroes/

**Problem:** Given an `m × n` matrix, if an element is `0`, set its entire row
and column to `0`. Do it **in-place** with O(1) extra space.

**Example:**
```
Input:  [[1,1,1],[1,0,1],[1,1,1]]
Output: [[1,0,1],[0,0,0],[1,0,1]]
```

**Hint:** Use the first row and first column as marker arrays. First check
whether row 0 / col 0 themselves contain a zero (store in two boolean flags),
then mark, then zero out, then handle row 0 / col 0 using the flags.

---

#### M4 · Search a 2D Matrix — LeetCode #74
**Link:** https://leetcode.com/problems/search-a-2d-matrix/

**Problem:** Write an efficient algorithm to search for a value `target` in an
`m × n` matrix where rows are sorted left-to-right and each row's first element
is greater than the last element of the previous row.

**Example:**
```
Input:  matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: True
```

**Hint:** Treat the matrix as a flattened sorted array of length `m * n`.
Binary search on index `mid`: row = `mid // n`, col = `mid % n`.

---
