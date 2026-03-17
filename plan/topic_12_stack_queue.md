# Topic 12 · Stack & Queue

**Days 34 – 36 · 2 Easy + 4 Medium · 6 problems total**

A **stack** (LIFO) and a **queue** (FIFO) are the two simplest abstract data
structures beyond arrays, yet they unlock a surprisingly large family of
interview problems: expression parsing, monotone-stack tricks, BFS scaffolding,
and sliding-window optimisations.

For Data Scientists, stacks underpin recursive call simulation, expression trees
in query engines, and undo/redo systems. Queues are the backbone of streaming
pipelines and BFS-based graph traversal.

---

## Common Tricks Cheatsheet

### 1. Python's stack — just a list
```python
stack = []
stack.append(x)   # push  O(1)
top = stack[-1]   # peek  O(1)
val = stack.pop() # pop   O(1)
```

### 2. Python's queue — `collections.deque`
```python
from collections import deque
q = deque()
q.append(x)       # enqueue at right  O(1)
val = q.popleft() # dequeue from left O(1)
```
Avoid using a plain list as a queue — `list.pop(0)` is O(n).

### 3. Monotonic stack — "next greater / smaller element"
Maintain a stack that is always increasing (or decreasing). When a new element
breaks the monotone property, pop and process all elements it "dominates":

```python
stack = []   # stores indices
for i, val in enumerate(nums):
    while stack and nums[stack[-1]] < val:  # val is greater than top
        idx = stack.pop()
        # nums[idx]'s "next greater element" is val
    stack.append(i)
```

### 4. Valid parentheses / matching pairs
Push opening brackets; on a closing bracket, check whether the top of the stack
is the matching opener:

```python
pairs = {')': '(', ']': '[', '}': '{'}
stack = []
for ch in s:
    if ch in '([{':
        stack.append(ch)
    elif not stack or stack[-1] != pairs[ch]:
        return False
    else:
        stack.pop()
return len(stack) == 0
```

### 5. Monotonic deque for sliding-window maximum
A deque where indices are kept in decreasing order of their values gives
the window maximum in O(1):

```python
from collections import deque
dq = deque()   # stores indices, decreasing by value
for i, val in enumerate(nums):
    while dq and nums[dq[-1]] < val:
        dq.pop()
    dq.append(i)
    if dq[0] < i - k + 1:   # evict out-of-window index
        dq.popleft()
    if i >= k - 1:
        result.append(nums[dq[0]])
```

---

## Problems

### Easy

#### E1 · Valid Parentheses — LeetCode #20
**Link:** https://leetcode.com/problems/valid-parentheses/

**Problem:** Given a string `s` containing only `(`, `)`, `{`, `}`, `[`, `]`,
determine if the input string is valid (brackets are correctly opened and closed
in order).

**Example:**
```
Input:  s = "()[]{}"
Output: True

Input:  s = "(]"
Output: False
```

**Hint:** Classic stack-matching problem. Use the `pairs` dict from trick #4.
The stack must be empty at the end for the string to be valid.

---

#### E2 · Implement Queue using Stacks — LeetCode #232
**Link:** https://leetcode.com/problems/implement-queue-using-stacks/

**Problem:** Implement a FIFO queue using only two stacks. Support `push`,
`pop`, `peek`, and `empty` operations.

**Example:**
```
MyQueue q = new MyQueue();
q.push(1); q.push(2);
q.peek()  → 1
q.pop()   → 1
q.empty() → False
```

**Hint:** Use two stacks: `inbox` and `outbox`. Push to `inbox`; when
`outbox` is empty and you need to pop/peek, reverse `inbox` into `outbox`.
The amortised cost of each operation is O(1).

---

### Medium

#### M1 · Min Stack — LeetCode #155
**Link:** https://leetcode.com/problems/min-stack/

**Problem:** Design a stack that supports `push`, `pop`, `top`, and retrieving
the minimum element in O(1).

**Example:**
```
MinStack ms = new MinStack();
ms.push(-2); ms.push(0); ms.push(-3);
ms.getMin() → -3
ms.pop()
ms.top()    → 0
ms.getMin() → -2
```

**Hint:** Maintain a parallel `min_stack` that always has the current minimum
at its top. On `push(val)`, also push `min(val, min_stack[-1])` to `min_stack`.

---

#### M2 · Daily Temperatures — LeetCode #739
**Link:** https://leetcode.com/problems/daily-temperatures/

**Problem:** Given an array `temperatures`, return an array `answer` where
`answer[i]` is the number of days until a warmer temperature. If no future day
is warmer, set `answer[i] = 0`.

**Example:**
```
Input:  temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]
```

**Hint:** Monotonic stack of indices (decreasing temperatures). When a day with
a higher temperature is found, pop the stack and compute the difference of
indices. This is trick #3 applied directly.

---

#### M3 · Evaluate Reverse Polish Notation — LeetCode #150
**Link:** https://leetcode.com/problems/evaluate-reverse-polish-notation/

**Problem:** Evaluate the value of an arithmetic expression in Reverse Polish
Notation (postfix). Valid operators are `+`, `-`, `*`, `/` (truncate toward zero).

**Example:**
```
Input:  tokens = ["2","1","+","3","*"]
Output: 9   # (2 + 1) * 3
```

**Hint:** Push numbers onto a stack. When you encounter an operator, pop two
operands, apply the operation, and push the result. Use `int(a / b)` (not `a //
b`) to truncate toward zero as required.

---

#### M4 · Largest Rectangle in Histogram — LeetCode #84
**Link:** https://leetcode.com/problems/largest-rectangle-in-histogram/

**Problem:** Given an array `heights` representing bar widths of 1 each, find
the area of the largest rectangle that fits in the histogram.

**Example:**
```
Input:  heights = [2,1,5,6,2,3]
Output: 10   # bars at indices 2 and 3, height 5
```

**Hint:** Monotonic increasing stack of indices. When a shorter bar is found
(or the end is reached), pop bars that are taller than the current and compute
the rectangle width using index arithmetic. Append a sentinel `0` at the end to
flush the stack. This is a classic stack problem worth mastering completely.

---
