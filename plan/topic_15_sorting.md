# Topic 15 · Sorting & Searching

**Days 43 – 45 · 2 Easy + 4 Medium · 6 problems total**

Sorting is the most fundamental preprocessing step in competitive programming
and real-world data work alike. Understanding **comparison-based sorts**
(O(n log n) lower bound), **non-comparison sorts** (counting, radix — O(n)),
and **custom key functions** is crucial. Many problems that look hard become
trivial once the right sort order is established.

For Data Scientists, custom sort keys map directly to `DataFrame.sort_values`
lambdas and `sorted(..., key=...)` — you use these every day.

---

## Common Tricks Cheatsheet

### 1. Custom sort key — `key=` parameter
Python's `sorted` and `list.sort` accept any callable as `key`:
```python
# Sort strings by length, then alphabetically
words.sort(key=lambda w: (len(w), w))

# Sort intervals by end time
intervals.sort(key=lambda x: x[1])
```
For complex multi-criteria sorts, return a tuple — Python compares tuples
lexicographically.

### 2. Counting sort (O(n + k)) — when values have a small range
```python
count = [0] * (max_val + 1)
for x in nums:
    count[x] += 1
# Reconstruct sorted array
result = [x for x, c in enumerate(count) for _ in range(c)]
```
Equivalent to `numpy.bincount`. Use when k (range) is small.

### 3. Relative sort / custom order
When you need to sort items according to a given reference order:
```python
order = {v: i for i, v in enumerate(order_list)}
arr.sort(key=lambda x: order.get(x, len(order_list) + x))
# Items not in order_list go to the end, sorted by value
```

### 4. Sort + two pointers for pair/triplet problems
After sorting, use two pointers to find pairs summing to a target in O(n):
```python
nums.sort()
lo, hi = 0, len(nums) - 1
while lo < hi:
    s = nums[lo] + nums[hi]
    if s == target: ...
    elif s < target: lo += 1
    else: hi -= 1
```

### 5. `heapq.nlargest` / `nsmallest` — O(n log k) top-k
```python
import heapq
top_k = heapq.nlargest(k, nums)          # k largest
bottom_k = heapq.nsmallest(k, nums)      # k smallest
# With key: heapq.nlargest(k, items, key=lambda x: x[1])
```
Use when you only need the extremes, not the full sort.

---

## Problems

### Easy

#### E1 · Merge Sorted Array — LeetCode #88
**Link:** https://leetcode.com/problems/merge-sorted-array/

**Problem:** You are given two sorted integer arrays `nums1` and `nums2`.
Merge `nums2` into `nums1` in-place. `nums1` has enough trailing zeros for the
extra elements.

**Example:**
```
Input:  nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
```

**Hint:** Merge from the **back** so you never overwrite unread elements. Use
three pointers: one at the end of the valid part of `nums1`, one at the end of
`nums2`, one at the very end of `nums1`.

---

#### E2 · Largest Number After Digit Swaps by Parity — LeetCode #2231
**Link:** https://leetcode.com/problems/largest-number-after-digit-swaps-by-parity/

**Problem:** Given a positive integer `num`, swap any two digits that have the
same parity (both odd or both even) any number of times, and return the largest
possible value.

**Example:**
```
Input:  num = 1234
Output: 3412
```

**Hint:** Odd-position digits and even-position digits can be independently
sorted in descending order (same-parity digits can always be swapped to any
relative order). Sort odds descending, sort evens descending, then place them
back in their original parity positions.

---

### Medium

#### M1 · Sort Colors — LeetCode #75
**Link:** https://leetcode.com/problems/sort-colors/

**Problem:** Given an array `nums` with values `0`, `1`, `2` (representing red,
white, blue), sort them in-place so that all reds come first, then whites, then
blues. Do it in one pass with O(1) extra space (Dutch National Flag problem).

**Example:**
```
Input:  nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
```

**Hint:** Three-pointer approach: `lo` (next 0 position), `mid` (current
element), `hi` (next 2 position from right). Scan `mid` left to right; when
`nums[mid] == 0` swap with `lo` and advance both; when `nums[mid] == 2` swap
with `hi` and only retreat `hi` (don't advance `mid`).

---

#### M2 · Largest Number — LeetCode #179
**Link:** https://leetcode.com/problems/largest-number/

**Problem:** Given a list of non-negative integers `nums`, arrange them so they
form the largest possible number. Return the result as a string.

**Example:**
```
Input:  nums = [3, 30, 34, 5, 9]
Output: "9534330"
```

**Hint:** Custom comparator: number `a` should come before `b` if `str(a)+str(b)
> str(b)+str(a)`. Use `functools.cmp_to_key` to convert to a key function.
Edge case: if the largest number is `0`, return `"0"`.

```python
import functools
nums.sort(key=functools.cmp_to_key(lambda a,b: (str(b)+str(a) > str(a)+str(b)) - (str(a)+str(b) > str(b)+str(a))))
```

---

#### M3 · Maximum Gap — LeetCode #164
**Link:** https://leetcode.com/problems/maximum-gap/

**Problem:** Given an unsorted array, find the maximum difference between
successive elements in its sorted form. Must run in O(n) time and O(n) space.

**Example:**
```
Input:  nums = [3, 6, 9, 1]
Output: 3
```

**Hint:** Bucket (pigeonhole) approach: with n elements, the max gap is at
least `(max - min) / (n - 1)`. Create `n - 1` buckets of that width; the max
gap must span at least one empty bucket, so you only need to track each
bucket's min/max — not all elements.

---

#### M4 · Relative Sort Array — LeetCode #1122
**Link:** https://leetcode.com/problems/relative-sort-array/

**Problem:** Given two arrays `arr1` and `arr2` where all elements of `arr2`
are distinct and appear in `arr1`, sort `arr1` so that the relative ordering of
items in `arr1` are grouped by their occurrence order in `arr2`. Elements not in
`arr2` should be placed at the end in ascending order.

**Example:**
```
Input:  arr1 = [2,3,1,3,2,4,3,1,2], arr2 = [1,3,2]
Output: [1,1,3,3,3,2,2,2,4]
```

**Hint:** Build an `order` dict from `arr2` (trick #3). Sort `arr1` with key
`lambda x: (order.get(x, len(arr2)), x)` — this places `arr2` items first by
their given order, then non-`arr2` items by value.

---
