# Topic 1 · Arrays & Hashing

**Days 1 – 3 · 2 Easy + 4 Medium · 6 problems total**

Arrays and hash maps are the bedrock of interview problems. A hash map turns an
O(n²) brute-force search into O(n) by storing information you've already seen.
Think of it the way you think of a Python `dict` or a Pandas `groupby` index.

---

## Common Tricks Cheatsheet

### 1. Trade space for time with a hash map
Whenever you find yourself writing a nested loop to "look something up", ask:
*"Can I store what I've already seen in a dict?"*

```python
seen = {}
for i, val in enumerate(nums):
    complement = target - val
    if complement in seen:
        return [seen[complement], i]
    seen[val] = i
```

### 2. Frequency counter with `collections.Counter`
Count occurrences in one line. Use it for anagram checks, top-k frequencies, etc.

```python
from collections import Counter
freq = Counter(nums)        # {element: count, ...}
most_common = freq.most_common(k)   # top k elements
```

### 3. Grouping by a canonical key
To group items that share a hidden property (e.g., same letters, same remainder),
map each item to its *canonical form* as the dict key.

```python
groups = {}
for word in words:
    key = tuple(sorted(word))   # canonical form for anagrams
    groups.setdefault(key, []).append(word)
```

### 4. Prefix sums for range queries
A prefix sum array lets you answer "sum of subarray [i, j]" in O(1) after O(n)
preprocessing — exactly like `cumsum()` in NumPy.

```python
prefix = [0] * (len(nums) + 1)
for i, v in enumerate(nums):
    prefix[i+1] = prefix[i] + v
# sum of nums[l..r] = prefix[r+1] - prefix[l]
```

### 5. Set for O(1) membership tests
When you only care *whether* something exists (not how many times), use a `set`.

```python
seen = set(nums)
if target in seen: ...
```

### 6. "Complement / pair" pattern
For problems asking for pairs that satisfy a condition, iterate once and check
whether the needed partner is already in your hash map.

---

## Problems

### Easy

#### E1 · Two Sum — LeetCode #1
**Link:** https://leetcode.com/problems/two-sum/

**Problem:** Given an array of integers `nums` and a target integer, return the
indices of the two numbers that add up to `target`. Each input has exactly one
solution and you may not use the same element twice.

**Example:**
```
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]   # nums[0] + nums[1] = 9
```

**Hint:** Use the complement pattern from the cheatsheet. For each number, the
complement is `target - num`. Check if you've seen it; if not, store the current
number and its index.

---

#### E2 · Contains Duplicate — LeetCode #217
**Link:** https://leetcode.com/problems/contains-duplicate/

**Problem:** Given an integer array `nums`, return `True` if any value appears at
least twice, `False` if every element is distinct.

**Example:**
```
Input:  nums = [1, 2, 3, 1]
Output: True
```

**Hint:** Add each number to a set. If you try to add a number that's already in
the set, you found a duplicate. Alternatively, `len(set(nums)) != len(nums)`.

---

### Medium

#### M1 · Group Anagrams — LeetCode #49
**Link:** https://leetcode.com/problems/group-anagrams/

**Problem:** Given an array of strings `strs`, group the anagrams together. Return
the groups in any order.

**Example:**
```
Input:  strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
```

**Hint:** Two strings are anagrams if and only if their sorted characters are equal.
Use `tuple(sorted(word))` as the hash map key (canonical form trick).

---

#### M2 · Top K Frequent Elements — LeetCode #347
**Link:** https://leetcode.com/problems/top-k-frequent-elements/

**Problem:** Given an integer array `nums` and an integer `k`, return the `k` most
frequent elements. You may return the answer in any order.

**Example:**
```
Input:  nums = [1,1,1,2,2,3], k = 2
Output: [1, 2]
```

**Hint:** Count frequencies with `Counter`, then use `Counter.most_common(k)`.
For an O(n) bucket-sort approach: create a list indexed by frequency; each bucket
holds all numbers with that frequency; sweep from high to low.

---

#### M3 · Product of Array Except Self — LeetCode #238
**Link:** https://leetcode.com/problems/product-of-array-except-self/

**Problem:** Given an integer array `nums`, return an array `output` where
`output[i]` is the product of all elements of `nums` except `nums[i]`. Solve it
in O(n) without using division.

**Example:**
```
Input:  nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

**Hint:** Think prefix products (left pass) × suffix products (right pass). First
pass: `left[i]` = product of all elements to the left of `i`. Second pass:
multiply in the running product from the right. This is just prefix sums but with
multiplication.

---

#### M4 · Valid Sudoku — LeetCode #36
**Link:** https://leetcode.com/problems/valid-sudoku/

**Problem:** Determine if a 9×9 Sudoku board is valid. Only the filled cells need
to be validated according to the rules: each row, column, and 3×3 box must contain
the digits 1–9 without repetition.

**Example:**
```
Input: a partially filled 9x9 board
Output: True / False
```

**Hint:** Use three dicts of sets: `rows`, `cols`, `boxes`. For each filled cell
`(r, c)` with value `v`, check whether `v` is already in `rows[r]`, `cols[c]`, or
`boxes[(r//3, c//3)]`. If it is, the board is invalid; otherwise add `v` to all
three. Classic "group by key" pattern applied to a 2-D grid.
