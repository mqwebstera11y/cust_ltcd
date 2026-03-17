# Topic 17 · Bit Manipulation

**Days 49 – 51 · 2 Easy + 4 Medium · 6 problems total**

Bit manipulation lets you perform fast, constant-space operations on integers
by treating them as arrays of bits. While rare in day-to-day data science code,
these problems appear in DS/MLE interviews because they test low-level reasoning
and are directly relevant to **feature hashing**, **bloom filters**, **bitmap
indices**, and **efficient set operations** used in large-scale data systems.

---

## Common Tricks Cheatsheet

### 1. Core bit operations
```python
x & y    # AND  — keep bits set in both
x | y    # OR   — set bit if set in either
x ^ y    # XOR  — set bit if set in exactly one (flip / toggle)
~x       # NOT  — flip all bits (= -(x+1) in Python)
x << k   # left shift  = x * 2^k
x >> k   # right shift = x // 2^k
```

### 2. Common patterns
```python
x & 1           # check if x is odd (last bit)
x & (x - 1)     # clear the lowest set bit (use to count set bits)
x & (-x)        # isolate the lowest set bit
x | (1 << k)    # set bit k
x & ~(1 << k)   # clear bit k
x ^ (1 << k)    # toggle bit k
(x >> k) & 1    # get bit k
```

### 3. XOR properties — find the unique element
XOR is its own inverse: `a ^ a = 0` and `a ^ 0 = a`. So XOR-ing all elements
cancels out pairs, leaving the odd-one-out:
```python
result = 0
for x in nums:
    result ^= x
# result == the single number that appears an odd number of times
```

### 4. Count set bits (popcount)
```python
bin(n).count('1')      # Pythonic O(log n)
n.bit_count()          # Python 3.10+  O(1) via hardware intrinsic
# Manual: Brian Kernighan's algorithm O(set bits)
count = 0
while n:
    n &= n - 1   # clear lowest set bit
    count += 1
```

### 5. Power of 2 check
```python
n > 0 and (n & (n - 1)) == 0   # True iff n is a power of 2
```

### 6. Enumerate all subsets of a bitmask
```python
mask = (1 << n) - 1   # n-bit mask
for sub in range(mask + 1):
    # sub is a bitmask representing a subset of {0, 1, ..., n-1}
    elements = [i for i in range(n) if sub & (1 << i)]
```

---

## Problems

### Easy

#### E1 · Number of 1 Bits — LeetCode #191
**Link:** https://leetcode.com/problems/number-of-1-bits/

**Problem:** Write a function that takes an unsigned integer and returns the
number of `1` bits it has (also known as the Hamming weight).

**Example:**
```
Input:  n = 00000000000000000000000000001011
Output: 3
```

**Hint:** Use `n & (n - 1)` in a loop to clear the lowest set bit one at a
time (Brian Kernighan's trick #4). Count the iterations.

---

#### E2 · Counting Bits — LeetCode #338
**Link:** https://leetcode.com/problems/counting-bits/

**Problem:** Given an integer `n`, return an array `ans` of length `n + 1` such
that for each `i`, `ans[i]` is the number of `1`s in the binary representation
of `i`.

**Example:**
```
Input:  n = 5
Output: [0,1,1,2,1,2]
```

**Hint:** DP with bit trick: `ans[i] = ans[i >> 1] + (i & 1)`. The count for
`i` equals the count for `i` right-shifted by 1 (dropping the last bit) plus
whether the last bit itself is `1`. O(n) time, O(1) extra space (beyond output).

---

### Medium

#### M1 · Single Number — LeetCode #136
**Link:** https://leetcode.com/problems/single-number/

**Problem:** Every element in `nums` appears twice except for one. Find that
single element. Must be O(n) time and O(1) space.

**Example:**
```
Input:  nums = [4,1,2,1,2]
Output: 4
```

**Hint:** XOR all elements (trick #3). Pairs cancel out; the unique element
remains. One-liner: `return functools.reduce(operator.xor, nums)`.

---

#### M2 · Reverse Bits — LeetCode #190
**Link:** https://leetcode.com/problems/reverse-bits/

**Problem:** Reverse the bits of a given 32-bit unsigned integer.

**Example:**
```
Input:  n = 00000010100101000001111010011100
Output: 00111001011110000010100101000000  (= 964176192)
```

**Hint:** Extract the last bit of `n` with `n & 1`, shift it into the result
from the left, then right-shift `n`. Repeat 32 times:
```python
result = 0
for _ in range(32):
    result = (result << 1) | (n & 1)
    n >>= 1
return result
```

---

#### M3 · Sum of Two Integers — LeetCode #371
**Link:** https://leetcode.com/problems/sum-of-two-integers/

**Problem:** Given two integers `a` and `b`, return their sum without using `+`
or `-`.

**Example:**
```
Input:  a = 1, b = 2
Output: 3
```

**Hint:** Use bit addition: `a ^ b` gives the sum without carry; `(a & b) << 1`
gives the carry. Repeat until carry is zero. In Python, mask to 32 bits to
handle negative numbers:
```python
mask = 0xFFFFFFFF
while b & mask:
    a, b = a ^ b, (a & b) << 1
return a if b == 0 else a & mask   # handle overflow
```

---

#### M4 · Maximum XOR of Two Numbers in an Array — LeetCode #421
**Link:** https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/

**Problem:** Given an integer array `nums`, return the maximum result of
`nums[i] XOR nums[j]`.

**Example:**
```
Input:  nums = [3,10,5,25,2,8]
Output: 28   # 5 XOR 25 = 28
```

**Hint:** Greedy bit-by-bit using a prefix set. For each bit from the MSB down,
try to set that bit in the answer: check if there exist two prefixes in the
current set whose XOR has that bit set (`prefix ^ (ans | (1 << bit)) in
prefix_set`). Build the answer greedily. O(32n) = O(n).

---
