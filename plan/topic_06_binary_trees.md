# Topic 6 · Binary Trees

**Days 16 – 18 · 2 Easy + 4 Medium · 6 problems total**

Binary trees are everywhere in interview problems. The central insight is that
**almost every tree problem is a recursive sub-problem**: what information does
the left subtree give me? What does the right subtree give me? What do I combine
and return?

Think of it as a hierarchical structure similar to nested dicts or a file system —
recursion navigates it naturally.

---

## Common Tricks Cheatsheet

### 1. DFS — recursive post-order (bottom-up)
Most tree problems are solved by returning information upward from leaves:

```python
def dfs(node):
    if not node:
        return base_case
    left_result  = dfs(node.left)
    right_result = dfs(node.right)
    # combine and return
    return something_about(node, left_result, right_result)
```

Key: decide *what the function returns* for a single node, then trust the recursion.

### 2. BFS — level-order traversal with a deque
Use a queue to process nodes level by level:

```python
from collections import deque
queue = deque([root])
while queue:
    level_size = len(queue)
    level = []
    for _ in range(level_size):
        node = queue.popleft()
        level.append(node.val)
        if node.left:  queue.append(node.left)
        if node.right: queue.append(node.right)
    result.append(level)
```

### 3. Use a nonlocal / global variable for "across-subtree" answers
When the answer to a problem can span both left and right subtrees (e.g., diameter,
max path sum), maintain a `self.ans` variable and update it inside the DFS:

```python
self.ans = 0
def dfs(node):
    if not node: return 0
    left  = dfs(node.left)
    right = dfs(node.right)
    self.ans = max(self.ans, left + right)  # path through node
    return 1 + max(left, right)             # height returned upward
```

### 4. BST property: left < node < right
In a Binary Search Tree, an in-order traversal (left → root → right) yields a
sorted sequence. Use this to validate BSTs by passing bounds downward:

```python
def valid(node, lo=float('-inf'), hi=float('inf')):
    if not node: return True
    if not (lo < node.val < hi): return False
    return valid(node.left, lo, node.val) and valid(node.right, node.val, hi)
```

### 5. Height vs depth
- **Height** of a node = length of longest path from node to a leaf (computed
  bottom-up, post-order).
- **Depth** of a node = length of path from root to that node (computed top-down,
  pre-order).

### 6. Iterative DFS using a stack
When recursion depth is a concern, simulate the call stack explicitly:

```python
stack = [root]
while stack:
    node = stack.pop()
    # process node
    if node.right: stack.append(node.right)
    if node.left:  stack.append(node.left)   # left on top → processed first
```

---

## Problems

### Easy

#### E1 · Invert Binary Tree — LeetCode #226
**Link:** https://leetcode.com/problems/invert-binary-tree/

**Problem:** Given the root of a binary tree, invert it (mirror) and return its root.

**Example:**
```
Input:      4            Output:     4
           / \                      / \
          2   7                    7   2
         / \ / \                  / \ / \
        1  3 6  9                9  6 3  1
```

**Hint:** Post-order DFS. Recurse into both children, then swap them:
`node.left, node.right = node.right, node.left`. The function returns the node
itself after swapping.

---

#### E2 · Diameter of Binary Tree — LeetCode #543
**Link:** https://leetcode.com/problems/diameter-of-binary-tree/

**Problem:** Given the root of a binary tree, return the length of the *diameter*
of the tree — the longest path between any two nodes (the path may or may not pass
through the root).

**Example:**
```
Input tree with nodes 1,2,3,4,5 → Output: 3  (path: 4→2→1→3 or 5→2→1→3)
```

**Hint:** Use the `self.ans` trick. `dfs(node)` returns the height of the subtree.
At each node, the diameter through it = `left_height + right_height`. Update
`self.ans` with this value and return `1 + max(left_height, right_height)`.

---

### Medium

#### M1 · Binary Tree Level Order Traversal — LeetCode #102
**Link:** https://leetcode.com/problems/binary-tree-level-order-traversal/

**Problem:** Given the root of a binary tree, return the level-order traversal of
its nodes' values (i.e., from left to right, level by level).

**Example:**
```
Input:      3
           / \
          9  20
            /  \
           15   7
Output: [[3], [9, 20], [15, 7]]
```

**Hint:** BFS with a deque (see template). Process one full level per outer
iteration by looping `len(queue)` times before moving to the next level.

---

#### M2 · Binary Tree Right Side View — LeetCode #199
**Link:** https://leetcode.com/problems/binary-tree-right-side-view/

**Problem:** Given the root of a binary tree, imagine yourself standing on the
right side of it. Return the values of the nodes you can see, ordered from top to
bottom.

**Example:**
```
Input tree [1,2,3,null,5,null,4] → Output: [1, 3, 4]
```

**Hint:** BFS level-order traversal. At each level, the last element in the level
is the rightmost visible node. Add `level[-1]` to the result after processing each
level. DFS alternative: track depth and update the answer only for the first (or
last) node visited at each depth.

---

#### M3 · Validate Binary Search Tree — LeetCode #98
**Link:** https://leetcode.com/problems/validate-binary-search-tree/

**Problem:** Given the root of a binary tree, determine if it is a valid BST.
A valid BST requires: all left descendants are strictly less than the node, and all
right descendants are strictly greater.

**Example:**
```
Input:  2→(1, 3) → True
Input:  5→(1, 4→(3,6)) → False (4 is in right subtree of 5, but 4 < 5 is False)
```

**Hint:** Use the bounds-passing pattern: `valid(node, lo, hi)`. Pass
`(node.val as upper bound to the left subtree)` and `(node.val as lower bound to
the right subtree)`. Compare with `float('-inf')` and `float('inf')` for the root.

---

#### M4 · Count Good Nodes in Binary Tree — LeetCode #1448
**Link:** https://leetcode.com/problems/count-good-nodes-in-binary-tree/

**Problem:** Given a binary tree root, a node `X` is called *good* if in the path
from root to `X` there are no nodes with a value greater than `X`. Count the
number of good nodes.

**Example:**
```
Input tree [3,1,4,3,null,1,5] → Output: 4
```

**Hint:** DFS pre-order, passing down the maximum value seen so far on the path
from root. A node is good if `node.val >= max_so_far`. Recurse with
`max(max_so_far, node.val)` as the new maximum.
