# Topic 3 · Sliding Window

**Days 7 – 9 · 2 Easy + 4 Medium · 6 problems total**

Sliding Window is an extension of Two Pointers. You maintain a contiguous
"window" over an array or string and slide it by expanding/contracting instead of
re-computing from scratch. It reduces O(n²) subarray problems to O(n).

Think of it as a rolling aggregation window — exactly like `pandas.rolling()` but
you control when to expand or shrink based on a constraint.

---

## Common Tricks Cheatsheet

### 1. Fixed-size window
When the window size `k` is given, slide a window of exactly `k` elements.

```python
window_sum = sum(nums[:k])
max_sum = window_sum
for i in range(k, len(nums)):
    window_sum += nums[i] - nums[i - k]   # add new, remove old
    max_sum = max(max_sum, window_sum)
```

### 2. Variable-size window (expand right, contract left)
When you want the *longest* window satisfying a condition: expand `right` always,
shrink `left` only when the condition is violated.

```python
left = 0
for right in range(len(s)):
    # add s[right] to window state
    while window_is_invalid():
        # remove s[left] from window state
        left += 1
    best = max(best, right - left + 1)
```

### 3. Variable-size window for *minimum* length
When you want the *shortest* window satisfying a condition: expand right, then
shrink left as long as the condition still holds.

```python
left = 0
for right in range(len(nums)):
    # add nums[right] to window state
    while window_satisfies_condition():
        best = min(best, right - left + 1)
        # remove nums[left] from window state
        left += 1
```

### 4. Use a hash map / Counter to track window contents
For character/element frequency problems, maintain a `Counter` of the current
window and compare against the target `Counter`.

```python
from collections import Counter
need = Counter(t)          # target frequencies
have = Counter()           # current window frequencies
satisfied = 0              # how many chars meet the 'need'
```

### 5. Template for "permutation in string" style problems
Check if the window's frequency matches the target's frequency:

```python
if have == need:           # O(26) comparison for lowercase letters → O(1)
    ...
```

### 6. Character replacement: the key insight
In "replace at most k characters" problems, the number of replacements needed =
window size − count of the most frequent character in the window.
If that exceeds `k`, shrink the window from the left.

```python
max_freq = max(count.values())
if (right - left + 1) - max_freq > k:
    count[s[left]] -= 1
    left += 1
```

---

## Problems

### Easy

#### E1 · Best Time to Buy and Sell Stock — LeetCode #121
**Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

**Problem:** You are given an array `prices` where `prices[i]` is the price of a
stock on day `i`. Maximize the profit by choosing a single day to buy and a later
day to sell. Return the maximum profit (0 if no profit is possible).

**Example:**
```
Input:  prices = [7, 1, 5, 3, 6, 4]
Output: 5    # buy on day 2 (price=1), sell on day 5 (price=6)
```

**Hint:** Think of a two-pointer window where `left` is the buy day and `right` is
the sell day. Expand `right` each step; if `prices[right] < prices[left]`, move
`left` to `right` (found a cheaper buy day). Track `max(prices[right] - prices[left])`.

---

#### E2 · Maximum Average Subarray I — LeetCode #643
**Link:** https://leetcode.com/problems/maximum-average-subarray-i/

**Problem:** Given an integer array `nums` and an integer `k`, find the contiguous
subarray of length `k` that has the maximum average and return that value.

**Example:**
```
Input:  nums = [1, 12, -5, -6, 50, 3], k = 4
Output: 12.75
```

**Hint:** Classic fixed-size window. Compute the sum of the first `k` elements,
then slide the window one step at a time: add the new right element and subtract
the element that fell off the left.

---

### Medium

#### M1 · Longest Substring Without Repeating Characters — LeetCode #3
**Link:** https://leetcode.com/problems/longest-substring-without-repeating-characters/

**Problem:** Given a string `s`, find the length of the longest substring without
repeating characters.

**Example:**
```
Input:  s = "abcabcbb"
Output: 3    # "abc"
```

**Hint:** Variable-size window (longest). Maintain a `set` or dict of characters in
the current window. When you add a character already in the set, move `left` forward
until that character is removed.

---

#### M2 · Longest Repeating Character Replacement — LeetCode #424
**Link:** https://leetcode.com/problems/longest-repeating-character-replacement/

**Problem:** You are given a string `s` and an integer `k`. You can change any `k`
characters in the string to any other character. Return the length of the longest
substring containing the same letter after at most `k` changes.

**Example:**
```
Input:  s = "AABABBA", k = 1
Output: 4
```

**Hint:** Apply the character replacement insight from the cheatsheet.
`replacements_needed = window_size - max_frequency`. If this exceeds `k`, shift
`left` by 1. Note: you don't need to recompute `max_freq` exactly when shrinking —
keeping the historical maximum is sufficient for correctness.

---

#### M3 · Permutation in String — LeetCode #567
**Link:** https://leetcode.com/problems/permutation-in-string/

**Problem:** Given two strings `s1` and `s2`, return `True` if `s2` contains a
permutation of `s1` (i.e., one of `s1`'s permutations is a substring of `s2`).

**Example:**
```
Input:  s1 = "ab", s2 = "eidbaooo"
Output: True    # "ba" is a permutation of "ab"
```

**Hint:** Fixed-size window of length `len(s1)` over `s2`. Use two Counters: one
for `s1` and one for the current window. When they match, return `True`. Maintain
a `matches` count (how many characters in the window have the right frequency) to
avoid comparing full Counters every step.

---

#### M4 · Minimum Size Subarray Sum — LeetCode #209
**Link:** https://leetcode.com/problems/minimum-size-subarray-sum/

**Problem:** Given an array of positive integers `nums` and a positive integer
`target`, return the minimal length of a subarray whose sum is greater than or
equal to `target`. Return 0 if no such subarray exists.

**Example:**
```
Input:  target = 7, nums = [2, 3, 1, 2, 4, 3]
Output: 2    # [4, 3]
```

**Hint:** Variable-size window for minimum length (shrink while valid). Maintain a
running `window_sum`. Once `window_sum >= target`, record the window size and shrink
from the left to try to find a shorter valid window.
