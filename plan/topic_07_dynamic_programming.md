# Topic 7 · Dynamic Programming (1-D)

**Days 19 – 21 · 2 Easy + 4 Medium · 6 problems total**

Dynamic Programming (DP) solves problems by breaking them into overlapping
sub-problems and storing results so they're not recomputed. 1-D DP covers problems
where the state can be described by a **single index** along a sequence.

Think of the `dp` array as a lookup table you build left to right — similar to how
you'd build a rolling feature in a time-series model.

---

## Common Tricks Cheatsheet

### 1. The DP recipe
1. **Define `dp[i]`** precisely (e.g., "max profit up to day i", "number of ways
   to reach step i").
2. **Write the recurrence** (`dp[i]` as a function of previous states).
3. **Set base cases** (`dp[0]`, `dp[1]`, etc.).
4. **Determine the iteration order** (usually left to right).
5. **Read the answer** (often `dp[n-1]` or `max(dp)`).

### 2. Fibonacci-style recurrences
```python
dp = [0] * (n + 1)
dp[0], dp[1] = base0, base1
for i in range(2, n + 1):
    dp[i] = dp[i-1] + dp[i-2]   # or some combination
```

Space optimization: since you only look back 1 or 2 steps, replace the array with
two variables `prev2, prev1`.

### 3. "Take or skip" decision pattern
Classic for house-robber-style problems: at each position, decide to take the
current element (and skip the previous) or skip it (and keep the previous best).

```python
dp[i] = max(dp[i-1],          # skip: don't take nums[i]
            dp[i-2] + nums[i]) # take: can't use adjacent
```

### 4. Decode / count ways pattern
Count the number of ways to partition a string/array. Add contributions from
valid single-step and two-step (or multi-step) transitions:

```python
if valid_single(i):   dp[i] += dp[i-1]
if valid_double(i):   dp[i] += dp[i-2]
```

### 5. Palindrome expansion
To find palindromic substrings, expand from the center:

```python
def expand(s, left, right):
    while left >= 0 and right < len(s) and s[left] == s[right]:
        left -= 1; right += 1
    return s[left+1:right]   # or (right - left - 1) for the length
```
Call for both odd (`expand(i, i)`) and even (`expand(i, i+1)`) centers.

### 6. Memoization (top-down) as an alternative
Any DP can be written as recursive DFS + `@functools.lru_cache`:

```python
from functools import lru_cache
@lru_cache(maxsize=None)
def dp(i):
    if i <= 1: return base
    return dp(i-1) + dp(i-2)
```
Use this when the recurrence is cleaner to express recursively.

---

## Problems

### Easy

#### E1 · Climbing Stairs — LeetCode #70
**Link:** https://leetcode.com/problems/climbing-stairs/

**Problem:** You are climbing a staircase with `n` steps. You can climb 1 or 2
steps at a time. In how many distinct ways can you climb to the top?

**Example:**
```
Input:  n = 3
Output: 3    # (1+1+1), (1+2), (2+1)
```

**Hint:** This is exactly the Fibonacci sequence. `dp[i] = dp[i-1] + dp[i-2]`
because you can reach step `i` from step `i-1` (one step) or step `i-2` (two steps).
Base cases: `dp[1] = 1`, `dp[2] = 2`.

---

#### E2 · Min Cost Climbing Stairs — LeetCode #746
**Link:** https://leetcode.com/problems/min-cost-climbing-stairs/

**Problem:** You are given an integer array `cost` where `cost[i]` is the cost of
the i-th step. You can start from index 0 or 1. At each step you can climb 1 or 2
steps. Find the minimum cost to reach the top (past the last index).

**Example:**
```
Input:  cost = [10, 15, 20]
Output: 15
```

**Hint:** `dp[i]` = minimum cost to reach step `i`.
`dp[i] = cost[i] + min(dp[i-1], dp[i-2])`.
The answer is `min(dp[n-1], dp[n-2])` — you can jump over the last step.

---

### Medium

#### M1 · House Robber — LeetCode #198
**Link:** https://leetcode.com/problems/house-robber/

**Problem:** You are a robber. Houses are in a row; adjacent houses cannot be
robbed on the same night. Given `nums` where `nums[i]` is the money in house `i`,
return the maximum amount you can rob.

**Example:**
```
Input:  nums = [2, 7, 9, 3, 1]
Output: 12   # rob houses 1, 3, 5 (0-indexed: 0, 2, 4)
```

**Hint:** Apply the take-or-skip pattern: `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`.
Space-optimize to two variables: `prev2, prev1` since you only look back 2 steps.

---

#### M2 · House Robber II — LeetCode #213
**Link:** https://leetcode.com/problems/house-robber-ii/

**Problem:** Same as House Robber, but houses are arranged in a **circle** — the
first and last house are adjacent. Return the maximum amount you can rob.

**Example:**
```
Input:  nums = [2, 3, 2]
Output: 3
```

**Hint:** The circle constraint means you can't rob both `nums[0]` and `nums[-1]`.
Split into two sub-problems: rob `nums[0..n-2]` or rob `nums[1..n-1]`. Apply House
Robber I on each range and take the maximum. Don't forget the edge case `n == 1`.

---

#### M3 · Decode Ways — LeetCode #91
**Link:** https://leetcode.com/problems/decode-ways/

**Problem:** A string of digits can be decoded like `'A'→'1', 'B'→'2', ...,
'Z'→'26'`. Given a string `s`, return the number of ways to decode it.

**Example:**
```
Input:  s = "226"
Output: 3    # "2 2 6" = BBF, "22 6" = VF, "2 26" = BZ
```

**Hint:** Apply the count-ways pattern. `dp[i]` = number of ways to decode `s[:i]`.
- Single digit: if `s[i-1] != '0'`, add `dp[i-1]`.
- Double digit: if `10 <= int(s[i-2:i]) <= 26`, add `dp[i-2]`.
Base case: `dp[0] = 1` (empty string has one decoding).

---

#### M4 · Longest Palindromic Substring — LeetCode #5
**Link:** https://leetcode.com/problems/longest-palindromic-substring/

**Problem:** Given a string `s`, return the longest palindromic substring.

**Example:**
```
Input:  s = "babad"
Output: "bab"   (or "aba")
```

**Hint:** Expand-from-center approach. For each character (and each pair of
adjacent characters), expand outward as long as characters match. Track the start
and max length of the best palindrome found. Total time O(n²), space O(1) — better
than the DP table approach.
