# Topic 2 · Two Pointers

**Days 4 – 6 · 2 Easy + 4 Medium · 6 problems total**

Two Pointers is the technique of maintaining two indices that move through an array
(or string) simultaneously to avoid a nested loop. It turns O(n²) brute-force into
O(n). Think of it like scanning a sorted DataFrame from both ends at once.

---

## Common Tricks Cheatsheet

### 1. Opposite-ends pattern (converging pointers)
Start one pointer at the left and one at the right. Move them inward based on a
comparison. Classic use: finding pairs that sum to a target in a **sorted** array.

```python
left, right = 0, len(nums) - 1
while left < right:
    s = nums[left] + nums[right]
    if s == target:
        return [left, right]
    elif s < target:
        left += 1
    else:
        right -= 1
```

### 2. Same-direction pattern (fast/slow or read/write)
Both pointers move in the same direction but at different speeds or roles.
Use for in-place filtering, removing duplicates, etc.

```python
write = 0
for read in range(len(nums)):
    if nums[read] != val:      # keep condition
        nums[write] = nums[read]
        write += 1
```

### 3. Sorting first unlocks two pointers
Many problems that seem to require O(n²) become O(n log n) if you sort first and
then apply the converging pattern. Sorting is your enabler.

### 4. Avoid duplicate triplets / pairs
After finding a valid answer, skip all duplicates by advancing the pointer while
the next value equals the current value.

```python
while left < right and nums[left] == nums[left - 1]:
    left += 1
```

### 5. Three-way partition (Dutch national flag)
For problems with three categories (e.g., 0/1/2), maintain three regions with
three pointers: `low`, `mid`, `high`. Swap elements to their correct region.

```python
low, mid, high = 0, 0, len(nums) - 1
while mid <= high:
    if nums[mid] == 0:
        nums[low], nums[mid] = nums[mid], nums[low]
        low += 1; mid += 1
    elif nums[mid] == 1:
        mid += 1
    else:
        nums[mid], nums[high] = nums[high], nums[mid]
        high -= 1
```

### 6. Area / capacity problems
For problems asking for the maximum area between two "walls", the greedy choice is
to always move the pointer on the *shorter* side — moving the taller side can only
decrease the area.

---

## Problems

### Easy

#### E1 · Valid Palindrome — LeetCode #125
**Link:** https://leetcode.com/problems/valid-palindrome/

**Problem:** A phrase is a palindrome if, after converting all uppercase letters to
lowercase and removing all non-alphanumeric characters, it reads the same forward
and backward. Given a string `s`, return `True` if it is a palindrome.

**Example:**
```
Input:  s = "A man, a plan, a canal: Panama"
Output: True
```

**Hint:** Use the opposite-ends pattern. Skip characters that are not alphanumeric
(`str.isalnum()`). Compare `s[left].lower()` and `s[right].lower()`; move inward.

---

#### E2 · Move Zeroes — LeetCode #283
**Link:** https://leetcode.com/problems/move-zeroes/

**Problem:** Given an integer array `nums`, move all `0`s to the end while
maintaining the relative order of the non-zero elements. Do it in-place.

**Example:**
```
Input:  nums = [0, 1, 0, 3, 12]
Output: [1, 3, 12, 0, 0]
```

**Hint:** Same-direction read/write pattern. `write` pointer tracks where the next
non-zero should go. After the loop, fill everything from `write` to end with `0`.

---

### Medium

#### M1 · 3Sum — LeetCode #15
**Link:** https://leetcode.com/problems/3sum/

**Problem:** Given an integer array `nums`, return all the unique triplets
`[nums[i], nums[j], nums[k]]` such that `i != j != k` and `nums[i] + nums[j] +
nums[k] == 0`.

**Example:**
```
Input:  nums = [-1, 0, 1, 2, -1, -4]
Output: [[-1, -1, 2], [-1, 0, 1]]
```

**Hint:** Sort the array first. Fix one element `nums[i]` and run the converging
two-pointer search on the rest to find pairs summing to `-nums[i]`. Skip duplicate
values for `i`, `left`, and `right` to avoid duplicate triplets.

---

#### M2 · Container With Most Water — LeetCode #11
**Link:** https://leetcode.com/problems/container-with-most-water/

**Problem:** You are given an integer array `height` of length n. There are n
vertical lines where the two endpoints of the i-th line are `(i, 0)` and
`(i, height[i])`. Find two lines that together with the x-axis form a container
that holds the most water.

**Example:**
```
Input:  height = [1,8,6,2,5,4,8,3,7]
Output: 49
```

**Hint:** Area = min(height[left], height[right]) × (right - left). Use the
opposite-ends pattern and always move the pointer on the *shorter* wall — the
greedy argument is that moving the taller wall can only shrink or keep area the
same.

---

#### M3 · Sort Colors — LeetCode #75
**Link:** https://leetcode.com/problems/sort-colors/

**Problem:** Given an array `nums` with `n` objects colored red (0), white (1), or
blue (2), sort them in-place so that objects of the same color are adjacent in the
order red → white → blue.

**Example:**
```
Input:  nums = [2, 0, 2, 1, 1, 0]
Output: [0, 0, 1, 1, 2, 2]
```

**Hint:** Dutch national flag algorithm — three pointers `low`, `mid`, `high`.
Everything before `low` is 0, everything after `high` is 2, and `mid` scans
through the middle. One pass, O(1) extra space.

---

#### M4 · Remove Duplicates from Sorted Array II — LeetCode #80
**Link:** https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/

**Problem:** Given a sorted array `nums` in non-decreasing order, remove duplicates
in-place such that each unique element appears **at most twice**. Return the length
of the modified array.

**Example:**
```
Input:  nums = [1, 1, 1, 2, 2, 3]
Output: 5   (array becomes [1, 1, 2, 2, 3, ...])
```

**Hint:** Same-direction read/write pattern with a count. A cleaner trick: allow
writing `nums[read]` if `write < 2` or `nums[read] != nums[write - 2]`. The
second condition ensures you never write a third copy of the same value.
