# Topic 13 · Intervals

**Days 37 – 39 · 2 Easy + 4 Medium · 6 problems total**

Interval problems ask you to reason about ranges `[start, end]` — merging
overlapping ranges, inserting new ones, or finding conflicts. They are extremely
common in DS/MLE interviews because they model real-world scenarios: scheduling
jobs, merging time-series windows, detecting overlap in A/B test cohorts, and
resource allocation.

The key insight in almost every interval problem: **sort by start time first**.

---

## Common Tricks Cheatsheet

### 1. Sort by start, then merge
```python
intervals.sort(key=lambda x: x[0])
merged = [intervals[0]]
for start, end in intervals[1:]:
    if start <= merged[-1][1]:          # overlaps with last merged interval
        merged[-1][1] = max(merged[-1][1], end)   # extend end
    else:
        merged.append([start, end])
```

### 2. Two intervals overlap iff
`a.start <= b.end and b.start <= a.end`

Equivalently: they do **not** overlap iff `a.end < b.start` or `b.end < a.start`.

### 3. Meeting rooms / resource counting — sweep line
To count the maximum number of simultaneous events, decompose each interval
into a `+1` event at `start` and a `-1` event at `end`, sort all events by
time, then sweep:

```python
events = []
for s, e in intervals:
    events.append((s, 1))
    events.append((e, -1))
events.sort()   # ties: end (-1) before start (+1) avoids overcounting
active = max_active = 0
for _, delta in events:
    active += delta
    max_active = max(max_active, active)
```

### 4. Insert into sorted intervals
Find the insertion point with binary search or a linear scan, then merge:
- All intervals completely to the left of `newInterval` → keep as-is.
- All intervals that overlap `newInterval` → merge into one.
- All intervals completely to the right → keep as-is.

### 5. Minimum intervals to cover a range — greedy
Sort by start; among all intervals that start at or before the current
position, always pick the one that extends the furthest. Use a max-heap on end
times.

---

## Problems

### Easy

#### E1 · Meeting Rooms — LeetCode #252
**Link:** https://leetcode.com/problems/meeting-rooms/

**Problem:** Given an array of meeting time intervals `[start, end]`, determine
if a person could attend all meetings (i.e. no two intervals overlap).

**Example:**
```
Input:  intervals = [[0,30],[5,10],[15,20]]
Output: False   # [0,30] overlaps with both others
```

**Hint:** Sort by start time. Check consecutive pairs — if `intervals[i][0] <
intervals[i-1][1]` an overlap exists.

---

#### E2 · Summary Ranges — LeetCode #228
**Link:** https://leetcode.com/problems/summary-ranges/

**Problem:** Given a sorted unique integer array `nums`, return the smallest
sorted list of ranges that cover all numbers. Each range `[a,b]` is formatted
as `"a->b"` (or just `"a"` if `a == b`).

**Example:**
```
Input:  nums = [0,1,2,4,5,7]
Output: ["0->2","4->5","7"]
```

**Hint:** Walk through `nums` tracking the start of the current consecutive
run. When `nums[i] + 1 != nums[i+1]` (or you reach the end), close the current
range and start a new one.

---

### Medium

#### M1 · Merge Intervals — LeetCode #56
**Link:** https://leetcode.com/problems/merge-intervals/

**Problem:** Given an array of intervals, merge all overlapping intervals and
return a list of non-overlapping intervals that cover all the input ranges.

**Example:**
```
Input:  intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

**Hint:** Sort by start. Use the merge template from trick #1. Two intervals
overlap when the next start ≤ current end.

---

#### M2 · Insert Interval — LeetCode #57
**Link:** https://leetcode.com/problems/insert-interval/

**Problem:** Given a list of **non-overlapping** intervals sorted by start, and
a new `newInterval`, insert it and merge if necessary.

**Example:**
```
Input:  intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
```

**Hint:** Three phases (trick #4): collect intervals ending before newInterval
starts; merge all overlapping intervals into newInterval; collect the rest.
O(n), no sorting needed since input is already sorted.

---

#### M3 · Meeting Rooms II — LeetCode #253
**Link:** https://leetcode.com/problems/meeting-rooms-ii/

**Problem:** Given an array of meeting time intervals, return the minimum number
of conference rooms required.

**Example:**
```
Input:  intervals = [[0,30],[5,10],[15,20]]
Output: 2
```

**Hint:** Use the sweep-line approach (trick #3) or a min-heap of end times.
Min-heap approach: sort by start; for each meeting, if the earliest-ending
room is free (heap top ≤ current start), reuse it; otherwise allocate a new
room. Heap size = answer.

---

#### M4 · Non-overlapping Intervals — LeetCode #435
**Link:** https://leetcode.com/problems/non-overlapping-intervals/

**Problem:** Given an array of intervals, return the minimum number of intervals
you need to **remove** to make the rest non-overlapping.

**Example:**
```
Input:  intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1   # remove [1,3]
```

**Hint:** Greedy — sort by **end** time (earliest deadline first). Greedily
keep intervals that end earliest; when two overlap, discard the one with the
later end time (it blocks more future intervals). Count discards.

---
