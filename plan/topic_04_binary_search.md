# Topic 4 · Binary Search

**Days 10 – 12 · 2 Easy + 4 Medium · 6 problems total**

Binary search is not just "find a number in a sorted array". The real power is
**searching on the answer space**: when a problem asks for the minimum/maximum
value satisfying a condition, you can binary search over all possible answers.

This maps perfectly to the Data Science mindset: think of it as a 1-D grid search
over a monotone boolean function.

---

## Common Tricks Cheatsheet

### 1. Classic template (search for a value)
```python
left, right = 0, len(nums) - 1
while left <= right:
    mid = left + (right - left) // 2   # avoids overflow
    if nums[mid] == target:
        return mid
    elif nums[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
return -1
```

### 2. Find leftmost / rightmost occurrence
```python
# Leftmost: keep going right even when found
if nums[mid] < target:
    left = mid + 1
else:
    right = mid - 1   # also when equal → push right boundary inward
# After loop: left is the leftmost index (check bounds!)
```

### 3. Search on the answer space ("binary search on value")
When the problem says "find the minimum X such that condition(X) is True":
1. Identify the **range** of possible answers `[lo, hi]`.
2. Write a `feasible(mid)` function that returns True/False.
3. Binary search: if `feasible(mid)` is True, record answer and try smaller
   (`right = mid - 1`); otherwise try larger (`left = mid + 1`).

```python
lo, hi = min_possible, max_possible
ans = hi
while lo <= hi:
    mid = (lo + hi) // 2
    if feasible(mid):
        ans = mid
        hi = mid - 1
    else:
        lo = mid + 1
return ans
```

### 4. Rotated sorted array — identify the sorted half
After rotation, one half is always sorted. Compare `nums[mid]` with `nums[left]`
to determine which half is sorted, then decide which side to continue on.

```python
if nums[left] <= nums[mid]:   # left half is sorted
    if nums[left] <= target < nums[mid]:
        right = mid - 1
    else:
        left = mid + 1
else:                         # right half is sorted
    ...
```

### 5. 2-D matrix as a 1-D sorted array
A row-major sorted matrix can be treated as a flat sorted array: index `k` maps to
`matrix[k // cols][k % cols]`.

### 6. Off-by-one guide
- Use `left <= right` when you need to check every element (standard search).
- Use `left < right` when you're searching for a boundary and `left == right` is
  your answer.
- The final answer after the loop is often at `left` (not `mid`).

---

## Problems

### Easy

#### E1 · Binary Search — LeetCode #704
**Link:** https://leetcode.com/problems/binary-search/

**Problem:** Given a sorted array of distinct integers `nums` and a target value,
return the index of `target` or `-1` if it does not exist.

**Example:**
```
Input:  nums = [-1, 0, 3, 5, 9, 12], target = 9
Output: 4
```

**Hint:** Straight application of the classic template. Focus on getting the
`left <= right`, `mid = left + (right - left) // 2`, and boundary updates exactly
right. This is the foundation for every other binary search problem.

---

#### E2 · First Bad Version — LeetCode #278
**Link:** https://leetcode.com/problems/first-bad-version/

**Problem:** You have `n` versions `[1, 2, ..., n]` and an API `isBadVersion(v)`
that returns True/False. Find the first bad version with the fewest API calls.

**Example:**
```
Input:  n = 5, bad = 4
Output: 4    # versions 4 and 5 are bad
```

**Hint:** Search for the leftmost True. When `isBadVersion(mid)` is True, record
`mid` as a candidate and move `right = mid - 1` to search for an earlier bad
version. When it's False, move `left = mid + 1`.

---

### Medium

#### M1 · Search a 2D Matrix — LeetCode #74
**Link:** https://leetcode.com/problems/search-a-2d-matrix/

**Problem:** You are given an `m × n` integer matrix where each row is sorted and
the first integer of each row is greater than the last integer of the previous row.
Given a `target`, return `True` if it exists in the matrix.

**Example:**
```
Input:  matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: True
```

**Hint:** Flatten the matrix into a virtual 1-D sorted array of length `m*n`. Use
the 2-D index mapping: `matrix[mid // cols][mid % cols]`. Run standard binary search
on this virtual array.

---

#### M2 · Find Minimum in Rotated Sorted Array — LeetCode #153
**Link:** https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/

**Problem:** Given a sorted array that has been rotated between 1 and n times, find
the minimum element. All values are unique.

**Example:**
```
Input:  nums = [3, 4, 5, 1, 2]
Output: 1
```

**Hint:** The minimum is the only element smaller than its predecessor. When
`nums[mid] > nums[right]`, the minimum is in the right half (`left = mid + 1`).
Otherwise, the minimum is in the left half (including `mid`): `right = mid`.
Use `left < right` and the answer is `nums[left]` after the loop.

---

#### M3 · Search in Rotated Sorted Array — LeetCode #33
**Link:** https://leetcode.com/problems/search-in-rotated-sorted-array/

**Problem:** Given a rotated sorted array and a `target`, return the index of
`target` or `-1`. All values are unique.

**Example:**
```
Input:  nums = [4, 5, 6, 7, 0, 1, 2], target = 0
Output: 4
```

**Hint:** Use the "identify the sorted half" trick. At each step, determine which
half is sorted by comparing `nums[left]` with `nums[mid]`. If `target` falls in
the sorted half, narrow search there; otherwise search the other half.

---

#### M4 · Koko Eating Bananas — LeetCode #875
**Link:** https://leetcode.com/problems/koko-eating-bananas/

**Problem:** Koko has `n` piles of bananas. She can eat at most `k` bananas per
hour. Guards return in `h` hours. Find the minimum integer eating speed `k` such
that she can eat all bananas within `h` hours.

**Example:**
```
Input:  piles = [3, 6, 7, 11], h = 8
Output: 4
```

**Hint:** Classic "binary search on the answer". The range of `k` is `[1, max(piles)]`.
Write `feasible(k)`: total hours = `sum(ceil(pile/k) for pile in piles)`. If
`total_hours <= h`, the speed is sufficient. Binary search for the minimum feasible
`k`. Use `math.ceil(pile / k)` or the integer trick `(pile + k - 1) // k`.
