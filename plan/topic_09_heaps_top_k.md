# Topic 9 · Heaps & Top-K Elements

**Days 25 – 27 · 2 Easy + 4 Medium · 6 problems total**

A heap (priority queue) is a data structure that always gives you the
minimum (or maximum) element in O(1) and inserts/removes in O(log n). It's the
go-to tool for any problem asking for the **k-th largest/smallest**, **k most
frequent**, or **running median** — all operations that feel like `nlargest()` in
Python.

In Python, `heapq` is a **min-heap** by default. To simulate a max-heap, negate
values.

---

## Common Tricks Cheatsheet

### 1. Python heap basics
```python
import heapq

# Min-heap
heap = []
heapq.heappush(heap, val)
min_val = heapq.heappop(heap)   # removes and returns the smallest

# Build heap from a list (in-place, O(n))
heapq.heapify(lst)

# Peek without popping
top = heap[0]
```

### 2. Max-heap: negate values
```python
heapq.heappush(heap, -val)
max_val = -heapq.heappop(heap)
```

### 3. K largest elements — use a min-heap of size k
Keep a min-heap of the k largest seen so far. If the new element is larger than
the heap's minimum, pop the min and push the new element.

```python
heap = []
for num in nums:
    heapq.heappush(heap, num)
    if len(heap) > k:
        heapq.heappop(heap)   # removes the smallest → only k largest remain
return heap[0]   # k-th largest (smallest in the heap)
```

### 4. K smallest elements — use a max-heap of size k (negate)
```python
heap = []
for num in nums:
    heapq.heappush(heap, -num)
    if len(heap) > k:
        heapq.heappop(heap)
return -heap[0]
```

### 5. `heapq.nlargest` / `heapq.nsmallest`
```python
heapq.nlargest(k, nums)          # returns k largest values
heapq.nlargest(k, items, key=lambda x: x[1])   # with a custom key
```
These are O(n log k) — efficient for moderate k.

### 6. Frequency-based top-k
Count frequencies first, then push (frequency, element) tuples into a heap:

```python
from collections import Counter
freq = Counter(nums)
# K most frequent: max-heap on frequency (negate)
heap = [(-f, n) for n, f in freq.items()]
heapq.heapify(heap)
return [heapq.heappop(heap)[1] for _ in range(k)]
```

### 7. Merge k sorted lists — min-heap with (value, list_index, element_index)
Push the first element of each list. Each time you pop the minimum, push the next
element from the same list.

```python
heap = [(lst[0], i, 0) for i, lst in enumerate(lists) if lst]
heapq.heapify(heap)
while heap:
    val, i, j = heapq.heappop(heap)
    result.append(val)
    if j + 1 < len(lists[i]):
        heapq.heappush(heap, (lists[i][j+1], i, j+1))
```

---

## Problems

### Easy

#### E1 · Last Stone Weight — LeetCode #1046
**Link:** https://leetcode.com/problems/last-stone-weight/

**Problem:** You have a collection of stones with integer weights. Each turn, pick
the two heaviest stones and smash them. If equal, both are destroyed; if unequal,
the lighter is destroyed and the heavier is reduced. Return the weight of the last
remaining stone, or 0 if none remain.

**Example:**
```
Input:  stones = [2, 7, 4, 1, 8, 1]
Output: 1
```

**Hint:** Max-heap (negate values). Each turn: pop the two largest (`-heappop`),
compute the difference, and push it back if non-zero. Repeat until one or zero
stones remain.

---

#### E2 · Kth Largest Element in a Stream — LeetCode #703
**Link:** https://leetcode.com/problems/kth-largest-element-in-a-stream/

**Problem:** Design a class that accepts `k` and an initial list of numbers, and
finds the k-th largest element in a data stream. The `add(val)` method inserts a
new element and returns the current k-th largest.

**Example:**
```
KthLargest(3, [4,5,8,2])
add(3)  → 4
add(5)  → 5
add(10) → 8
```

**Hint:** Maintain a min-heap of size exactly `k`. The top of the heap (`heap[0]`)
is always the k-th largest. On `add(val)`: push `val`; if heap size exceeds `k`,
pop the minimum. Return `heap[0]`.

---

### Medium

#### M1 · Kth Largest Element in an Array — LeetCode #215
**Link:** https://leetcode.com/problems/kth-largest-element-in-an-array/

**Problem:** Given an integer array `nums` and an integer `k`, return the k-th
largest element (not the k-th distinct element).

**Example:**
```
Input:  nums = [3, 2, 1, 5, 6, 4], k = 2
Output: 5
```

**Hint:** Maintain a min-heap of size `k` (trick #3). After processing all
elements, `heap[0]` is the k-th largest. Alternatively, use Python's
`heapq.nlargest(k, nums)[-1]`. For O(n) average: QuickSelect partition, but the
heap approach is sufficient for interviews.

---

#### M2 · K Closest Points to Origin — LeetCode #973
**Link:** https://leetcode.com/problems/k-closest-points-to-origin/

**Problem:** Given an array of `points = [[x1,y1],[x2,y2],...]` and an integer `k`,
return the `k` closest points to the origin `(0,0)`. Distance is Euclidean but you
don't need the square root.

**Example:**
```
Input:  points = [[1,3],[-2,2]], k = 1
Output: [[-2, 2]]
```

**Hint:** Max-heap of size `k` on distance (negate distance). Push
`(-dist, point)` tuples. When size exceeds `k`, pop the farthest. What remains is
the `k` closest. Or just `heapq.nsmallest(k, points, key=lambda p: p[0]**2 + p[1]**2)`.

---

#### M3 · Top K Frequent Words — LeetCode #692
**Link:** https://leetcode.com/problems/top-k-frequent-words/

**Problem:** Given an array of strings `words` and an integer `k`, return the `k`
most frequent words. Sort by frequency descending; ties broken alphabetically.

**Example:**
```
Input:  words = ["i","love","leetcode","i","love","coding"], k = 2
Output: ["i","love"]
```

**Hint:** Count frequencies with `Counter`. Push `(-freq, word)` into a min-heap
(negating frequency turns the heap into a max-heap on frequency; Python's string
comparison handles alphabetical tie-breaking in the correct direction). Pop `k`
times for the result.

---

#### M4 · Task Scheduler — LeetCode #621
**Link:** https://leetcode.com/problems/task-scheduler/

**Problem:** You have a list of CPU tasks (letters A–Z) and a cooldown integer `n`.
Tasks with the same label must be at least `n` intervals apart. Idle slots are
allowed. Return the minimum number of intervals to finish all tasks.

**Example:**
```
Input:  tasks = ["A","A","A","B","B","B"], n = 2
Output: 8    # A→B→idle→A→B→idle→A→B
```

**Hint:** Greedy with a max-heap. Count task frequencies. At each "round" of `n+1`
slots, pick the most frequent available task (pop from heap), decrement count,
schedule `n+1` tasks (or pad with idle). Use a "cooldown queue" holding
`(count, available_at_time)` to re-add tasks after their cooldown expires.
