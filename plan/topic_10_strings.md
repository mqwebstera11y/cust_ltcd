# Topic 10 · String Manipulation

**Days 28 – 30 · 2 Easy + 4 Medium · 6 problems total**

Strings are just arrays of characters, so many array techniques apply directly.
But strings have their own family of patterns: **anagram/frequency checks**,
**palindrome detection**, **substring matching**, and **building results with a
stack**. For Data Scientists, these skills are directly transferable to text
preprocessing, tokenization logic, and parsing.

---

## Common Tricks Cheatsheet

### 1. Frequency comparison (anagram check)
Two strings are anagrams iff their character counts are identical.

```python
from collections import Counter
Counter(s) == Counter(t)    # O(n), but creates two Counters
# Faster: sort-based
sorted(s) == sorted(t)
```

### 2. Subsequence check (two pointers)
Check if `s` is a subsequence of `t` in one pass:

```python
i = 0
for ch in t:
    if i < len(s) and ch == s[i]:
        i += 1
return i == len(s)
```

### 3. String builder pattern
Building strings by concatenation in a loop is O(n²) in Python. Use a list and
join at the end:

```python
parts = []
for ch in s:
    parts.append(transformed(ch))
result = ''.join(parts)
```

### 4. Stack for "reverse" / "undo" operations
Stacks are ideal when you need to process characters and occasionally "undo" the
last one (e.g., removing adjacent duplicates, evaluating expressions).

```python
stack = []
for ch in s:
    if stack and stack[-1] == ch:   # duplicate: undo
        stack.pop()
    else:
        stack.append(ch)
return ''.join(stack)
```

### 5. Palindrome check / expansion
For palindrome problems, expand from the center (see Topic 7 DP cheatsheet) or
use two pointers from both ends.

```python
left, right = 0, len(s) - 1
while left < right:
    if s[left] != s[right]: return False
    left += 1; right -= 1
return True
```

### 6. Word break / segmentation — DP with set lookup
Preload the word dictionary into a `set` for O(1) lookup. `dp[i]` = can the
first `i` characters be segmented?

```python
word_set = set(wordDict)
dp = [False] * (n + 1)
dp[0] = True
for i in range(1, n + 1):
    for j in range(i):
        if dp[j] and s[j:i] in word_set:
            dp[i] = True
            break
```

### 7. Zigzag / spiral patterns
Write characters into multiple "rows" or "diagonals" and read them back in order.
Use `row` and `direction` variables to control which row the current character goes
to.

```python
rows = [''] * min(numRows, len(s))
row, direction = 0, 1
for ch in s:
    rows[row] += ch
    if row == 0: direction = 1
    elif row == numRows - 1: direction = -1
    row += direction
return ''.join(rows)
```

---

## Problems

### Easy

#### E1 · Valid Anagram — LeetCode #242
**Link:** https://leetcode.com/problems/valid-anagram/

**Problem:** Given two strings `s` and `t`, return `True` if `t` is an anagram of
`s`, and `False` otherwise. Both strings consist of lowercase letters.

**Example:**
```
Input:  s = "anagram", t = "nagaram"
Output: True
```

**Hint:** Use `Counter(s) == Counter(t)` or build a frequency array of length 26
(one slot per letter). Increment for `s`, decrement for `t`. If all values are 0,
they are anagrams.

---

#### E2 · Is Subsequence — LeetCode #392
**Link:** https://leetcode.com/problems/is-subsequence/

**Problem:** Given two strings `s` and `t`, return `True` if `s` is a subsequence
of `t`. A subsequence maintains relative order but need not be contiguous.

**Example:**
```
Input:  s = "ace", t = "abcde"
Output: True
```

**Hint:** Apply the two-pointer subsequence check. Walk through `t` with one pointer
and advance the `s` pointer only when characters match. Return `True` if the `s`
pointer reaches the end.

---

### Medium

#### M1 · Palindromic Substrings — LeetCode #647
**Link:** https://leetcode.com/problems/palindromic-substrings/

**Problem:** Given a string `s`, return the number of palindromic substrings in it.
A substring is contiguous; single characters count as palindromes.

**Example:**
```
Input:  s = "aaa"
Output: 6    # "a","a","a","aa","aa","aaa"
```

**Hint:** Expand from center for each possible center (n odd centers + n-1 even
centers = 2n-1 total). For each center, expand while `s[left] == s[right]` and
increment the count. This is O(n²) time, O(1) space.

---

#### M2 · Zigzag Conversion — LeetCode #6
**Link:** https://leetcode.com/problems/zigzag-conversion/

**Problem:** The string `"PAYPALISHIRING"` written in a zigzag pattern on a given
number of rows reads `"PAHNAPLSIIGYIR"`. Given a string `s` and number of rows
`numRows`, return the string read line by line.

**Example:**
```
Input:  s = "PAYPALISHIRING", numRows = 3
Output: "PAHNAPLSIIGYIR"
```

**Hint:** Use the zigzag row-filling template. Maintain a `row` index and a
`direction` (+1 or -1). When `row` hits 0 or `numRows-1`, flip direction.
Append each character to its row string, then join all rows.

---

#### M3 · Word Break — LeetCode #139
**Link:** https://leetcode.com/problems/word-break/

**Problem:** Given a string `s` and a dictionary of strings `wordDict`, return
`True` if `s` can be segmented into a space-separated sequence of dictionary words.

**Example:**
```
Input:  s = "leetcode", wordDict = ["leet","code"]
Output: True
```

**Hint:** Apply the DP segmentation template. `dp[0] = True`. For each position
`i`, check all sub-strings `s[j:i]` where `dp[j]` is True; if `s[j:i]` is in the
word set, set `dp[i] = True`. Answer is `dp[len(s)]`. Loading `wordDict` into a
`set` makes each lookup O(1).

---

#### M4 · Multiply Strings — LeetCode #43
**Link:** https://leetcode.com/problems/multiply-strings/

**Problem:** Given two non-negative integers `num1` and `num2` represented as
strings, return the product of `num1` and `num2`, also as a string. You must not
convert the inputs to integers directly.

**Example:**
```
Input:  num1 = "123", num2 = "456"
Output: "56088"
```

**Hint:** Simulate the grade-school multiplication algorithm. The product of a
digit at position `i` (from the right) in `num1` and a digit at position `j` in
`num2` contributes to positions `i+j` and `i+j+1` in the result array. Initialize
a `result` array of length `len(num1) + len(num2)`. Iterate over all digit pairs
from right to left, accumulate products with carries, then strip leading zeros and
join.
