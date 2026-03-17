# Topic 16 · Math & Statistics Problems

**Days 46 – 48 · 2 Easy + 4 Medium · 6 problems total**

Math problems in interviews test number theory (primes, GCD, modular
arithmetic), combinatorics (counting, probability), and statistics-adjacent
reasoning (running medians, sampling). For Data Scientists these patterns
recur in simulation code, feature engineering (hash tricks, mod-based
bucketing), and statistical algorithms.

---

## Common Tricks Cheatsheet

### 1. GCD & LCM — `math.gcd`
```python
import math
g = math.gcd(a, b)          # greatest common divisor
lcm = a * b // g            # least common multiple
# Python 3.9+: math.lcm(a, b)
```

### 2. Sieve of Eratosthenes — all primes up to n in O(n log log n)
```python
def sieve(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            for j in range(i*i, n+1, i):
                is_prime[j] = False
    return [i for i, p in enumerate(is_prime) if p]
```

### 3. Modular arithmetic — overflow prevention
When computing large numbers modulo `M`:
```python
MOD = 10**9 + 7
result = (a * b) % MOD       # always reduce at each step
result = pow(base, exp, MOD) # built-in fast modular exponentiation O(log exp)
```

### 4. Running median with two heaps
Maintain a max-heap `lo` (lower half) and min-heap `hi` (upper half). Keep
`len(lo) == len(hi)` or `len(lo) == len(hi) + 1`.
```python
import heapq
lo, hi = [], []   # lo is max-heap (negate values), hi is min-heap

def add_num(num):
    heapq.heappush(lo, -num)
    heapq.heappush(hi, -heapq.heappop(lo))   # balance
    if len(hi) > len(lo):
        heapq.heappush(lo, -heapq.heappop(hi))

def get_median():
    if len(lo) > len(hi): return -lo[0]
    return (-lo[0] + hi[0]) / 2
```

### 5. Fast power & combinatorics
```python
# n choose k modulo prime p
from math import factorial
def comb_mod(n, k, p):
    return factorial(n) * pow(factorial(k), p-2, p) % p * pow(factorial(n-k), p-2, p) % p

# Or use Python's built-in (no mod):
from math import comb
comb(n, k)
```

### 6. Digit manipulation
```python
digits = []
while n:
    digits.append(n % 10)
    n //= 10
digits.reverse()   # most-significant first
```

---

## Problems

### Easy

#### E1 · Fizz Buzz — LeetCode #412
**Link:** https://leetcode.com/problems/fizz-buzz/

**Problem:** Given integer `n`, return a list of strings for `1` to `n` using
the FizzBuzz rules: `"FizzBuzz"` for multiples of both 3 and 5, `"Fizz"` for
multiples of 3, `"Buzz"` for multiples of 5, and the number itself otherwise.

**Example:**
```
Input:  n = 5
Output: ["1","2","Fizz","4","Buzz"]
```

**Hint:** Prefer building the string with concatenation (`fizz + buzz`) rather
than four separate conditions — this pattern extends cleanly to more divisors.

---

#### E2 · Count Primes — LeetCode #204
**Link:** https://leetcode.com/problems/count-primes/

**Problem:** Given an integer `n`, return the number of prime numbers strictly
less than `n`.

**Example:**
```
Input:  n = 10
Output: 4   # primes: 2, 3, 5, 7
```

**Hint:** Use the Sieve of Eratosthenes (trick #2). A naïve O(n√n) approach
times out for large inputs; the sieve runs in O(n log log n).

---

### Medium

#### M1 · Happy Number — LeetCode #202
**Link:** https://leetcode.com/problems/happy-number/

**Problem:** A number is "happy" if repeatedly replacing it with the sum of
squares of its digits eventually leads to `1`. Detect whether `n` is happy.

**Example:**
```
Input:  n = 19
Output: True   # 1²+9²=82, 8²+2²=68, 6²+8²=100, 1²+0²+0²=1
```

**Hint:** The sequence either reaches `1` or enters a cycle not containing `1`.
Use Floyd's cycle detection (fast/slow pointers) or a hash set. If you've seen
the number before and it isn't `1`, it's not happy.

---

#### M2 · Pow(x, n) — LeetCode #50
**Link:** https://leetcode.com/problems/powx-n/

**Problem:** Implement `pow(x, n)` — raise `x` to the power `n`. Both positive
and negative `n` are possible.

**Example:**
```
Input:  x = 2.00000, n = 10
Output: 1024.00000
Input:  x = 2.00000, n = -2
Output: 0.25000
```

**Hint:** Fast exponentiation (exponentiation by squaring): if `n` is even,
`pow(x, n) = pow(x*x, n//2)`; if odd, `x * pow(x, n-1)`. Handle `n < 0` by
computing `pow(1/x, -n)`. O(log n) time.

---

#### M3 · Find the Duplicate Number — LeetCode #287
**Link:** https://leetcode.com/problems/find-the-duplicate-number/

**Problem:** Given an array of `n + 1` integers where each value is in `[1, n]`,
find the one duplicate number. Must not modify the array and use only O(1) extra
space.

**Example:**
```
Input:  nums = [1,3,4,2,2]
Output: 2
```

**Hint:** Treat the array as a linked-list where `nums[i]` points to the next
node. Because a duplicate exists, a cycle is guaranteed. Use Floyd's cycle
detection: find the intersection point in the cycle, then reset one pointer to
the head and advance both one step at a time — they meet at the cycle entrance
(the duplicate).

---

#### M4 · Find Median from Data Stream — LeetCode #295
**Link:** https://leetcode.com/problems/find-median-from-data-stream/

**Problem:** Design a data structure that supports `addNum(int num)` and
`findMedian()` in O(log n) and O(1) time respectively.

**Example:**
```
MedianFinder mf;
mf.addNum(1); mf.addNum(2);
mf.findMedian() → 1.5
mf.addNum(3);
mf.findMedian() → 2.0
```

**Hint:** Two-heap approach from trick #4 — this is the canonical solution.
`lo` stores the lower half (max-heap, negate values), `hi` stores the upper
half (min-heap). Rebalance after every insertion to keep sizes within 1 of each
other.

---
