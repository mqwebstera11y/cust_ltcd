# Topic 11 · Backtracking

**Days 31 – 33 · 5 Medium · 5 problems total**

Backtracking is **recursive enumeration with pruning**. You build a candidate
solution one piece at a time; whenever a partial candidate can't possibly lead
to a valid solution you *backtrack* (undo the last choice) and try the next
option. Think of it as a depth-first search over a decision tree where you
aggressively cut branches that are already invalid.

For Data Scientists this pattern shows up whenever you need to enumerate
combinations (feature subsets, hyperparameter grids), generate structured
outputs (parse trees, formula templates), or solve constraint-satisfaction
problems.

---

## Common Tricks Cheatsheet

### 1. The backtracking template
Every backtracking solution follows the same skeleton:

```python
def backtrack(start, path):
    if is_complete(path):          # base case: valid solution found
        result.append(path[:])     # store a *copy* (path is mutated in-place)
        return
    for choice in choices(start):
        if is_valid(choice):       # prune invalid branches early
            path.append(choice)    # make choice
            backtrack(next_start, path)
            path.pop()             # undo choice (backtrack)

result = []
backtrack(0, [])
return result
```

### 2. Avoid duplicates: sort + skip
When the input has duplicates and you want unique combinations, sort the array
first and skip elements equal to the previous one at the same recursion depth:

```python
nums.sort()
for i in range(start, len(nums)):
    if i > start and nums[i] == nums[i - 1]:
        continue   # skip duplicate at same level
    ...
```

### 3. Combination vs. permutation: the `start` index
- **Combinations** (order doesn't matter): pass `start = i + 1` so you never
  pick earlier elements again.
- **Combinations with reuse** (e.g. Combination Sum): pass `start = i` to
  allow the same element to be reused.
- **Permutations** (order matters): don't use `start`; use a `visited` set or
  boolean array instead.

### 4. Pruning for performance
Cut branches as early as possible. Example for Combination Sum: if the
remaining target becomes negative, stop immediately:

```python
if remaining < 0:
    return
```

### 5. Subsets = enumerate every possible "include/exclude" decision
For n elements there are 2ⁿ subsets. The backtracking tree has n levels; at
each level you either include the current element or skip it. Recording the
path at **every** node (not just leaves) gives all subsets.

```python
def backtrack(start, path):
    result.append(path[:])   # record subset at every node
    for i in range(start, len(nums)):
        path.append(nums[i])
        backtrack(i + 1, path)
        path.pop()
```

---

## Problems

### Medium

#### M1 · Subsets — LeetCode #78
**Link:** https://leetcode.com/problems/subsets/

**Problem:** Given an integer array `nums` of unique elements, return all
possible subsets (the power set). The solution set must not contain duplicate
subsets.

**Example:**
```
Input:  nums = [1, 2, 3]
Output: [[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]]
```

**Hint:** Use the "subsets" template from trick #5 — record the current path
at every recursive call (before the loop), not just at the base case. There
are 2ⁿ subsets for n elements.

---

#### M2 · Combination Sum — LeetCode #39
**Link:** https://leetcode.com/problems/combination-sum/

**Problem:** Given an array of distinct integers `candidates` and a target
integer `target`, return all unique combinations where the chosen numbers sum
to `target`. The same number may be used an unlimited number of times.

**Example:**
```
Input:  candidates = [2, 3, 6, 7], target = 7
Output: [[2,2,3], [7]]
```

**Hint:** Use the backtracking template. Because reuse is allowed, pass
`start = i` (not `i + 1`) when recurring. Prune when `remaining < 0`. Sort
`candidates` first so you can break early once `candidates[i] > remaining`.

---

#### M3 · Combinations — LeetCode #77
**Link:** https://leetcode.com/problems/combinations/

**Problem:** Given two integers `n` and `k`, return all possible combinations
of `k` numbers chosen from the range `[1, n]`.

**Example:**
```
Input:  n = 4, k = 2
Output: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
```

**Hint:** Classic backtracking with a `start` pointer. Recurse only if
`len(path) < k`. A useful pruning bound: you need at least `k - len(path)`
more numbers and the largest available is `n`, so you can stop the loop at
`n - (k - len(path)) + 1` to avoid pointless branches.

---

#### M4 · Letter Combinations of a Phone Number — LeetCode #17
**Link:** https://leetcode.com/problems/letter-combinations-of-a-phone-number/

**Problem:** Given a string of digits (2–9), return all possible letter
combinations that the number could represent (phone keypad mapping).

**Example:**
```
Input:  digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
```

**Hint:** Map each digit to its letters with a dict. Backtrack over positions
in `digits`; at each level iterate over the letters for `digits[index]` and
append to path. Base case: `index == len(digits)`.

```python
phone = {'2':'abc','3':'def','4':'ghi','5':'jkl',
         '6':'mno','7':'pqrs','8':'tuv','9':'wxyz'}
```

---

#### M5 · Generate Parentheses — LeetCode #22
**Link:** https://leetcode.com/problems/generate-parentheses/

**Problem:** Given `n` pairs of parentheses, generate all combinations of
well-formed parentheses.

**Example:**
```
Input:  n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]
```

**Hint:** Track `open` (count of `(` placed so far) and `close` (count of `)`
placed so far). Constraints: you may add `(` while `open < n`; you may add `)`
while `close < open`. No explicit "undo" needed if you pass `path + '('`
(immutable string) instead of mutating a list, but the mutable-list approach
with `pop()` is more memory efficient.

---
