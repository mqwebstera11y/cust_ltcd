# Topic 5 · Linked Lists

**Days 13 – 15 · 2 Easy + 4 Medium · 6 problems total**

A linked list is a chain of nodes where each node holds a value and a pointer to
the next node. You can't index it like an array — you navigate by following `next`
pointers. The key insight for most problems: **manipulate pointers carefully**,
use a **dummy head node** to simplify edge cases, and leverage the **fast/slow
pointer** (tortoise-and-hare) trick.

---

## Common Tricks Cheatsheet

### 1. Dummy head node — eliminate edge cases
Instead of handling the head as a special case, prepend a dummy node:

```python
dummy = ListNode(0)
dummy.next = head
curr = dummy
# ... do work ...
return dummy.next
```

This lets you always write `curr.next = ...` without worrying whether `curr` is
`None`.

### 2. Fast / slow pointers
Move two pointers through the list at different speeds:

```python
slow, fast = head, head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
# When fast reaches the end, slow is at the middle
```

Use cases: finding the middle, detecting cycles, finding the k-th node from end.

### 3. Detect cycle — Floyd's algorithm
If `fast` and `slow` meet, there's a cycle. The meeting point can be used to find
the cycle entrance.

```python
slow, fast = head, head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:       # cycle detected
        # to find entrance: reset one pointer to head, move both at speed 1
        slow = head
        while slow != fast:
            slow = slow.next
            fast = fast.next
        return slow        # cycle entrance
return None
```

### 4. Reverse a linked list (iterative)
```python
prev, curr = None, head
while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt
return prev   # new head
```

### 5. Find n-th node from the end (two-pointer gap)
Move one pointer `n` steps ahead, then move both until the lead hits the end.

```python
lead = head
for _ in range(n):
    lead = lead.next
trail = head
while lead.next:
    lead = lead.next
    trail = trail.next
# trail is now at the (n+1)-th from end; trail.next is the target
```

### 6. Merging two sorted lists
Use a dummy head and always attach the smaller current node to the result.

```python
dummy = ListNode(0)
curr = dummy
while l1 and l2:
    if l1.val <= l2.val:
        curr.next = l1; l1 = l1.next
    else:
        curr.next = l2; l2 = l2.next
    curr = curr.next
curr.next = l1 or l2
return dummy.next
```

---

## Problems

### Easy

#### E1 · Reverse Linked List — LeetCode #206
**Link:** https://leetcode.com/problems/reverse-linked-list/

**Problem:** Given the head of a singly linked list, reverse the list and return
the new head.

**Example:**
```
Input:  1 → 2 → 3 → 4 → 5 → None
Output: 5 → 4 → 3 → 2 → 1 → None
```

**Hint:** Use the iterative reversal template: `prev = None`, walk through with
`curr`, set `curr.next = prev`, then advance both. The recursion is also elegant:
`head.next.next = head; head.next = None; return new_head`.

---

#### E2 · Merge Two Sorted Lists — LeetCode #21
**Link:** https://leetcode.com/problems/merge-two-sorted-lists/

**Problem:** You are given the heads of two sorted linked lists `l1` and `l2`.
Merge them into one sorted list and return its head.

**Example:**
```
Input:  l1 = 1→2→4,  l2 = 1→3→4
Output: 1→1→2→3→4→4
```

**Hint:** Use a dummy head node and the merging template above. This problem is
essentially the "merge" step of merge-sort applied to linked lists.

---

### Medium

#### M1 · Remove Nth Node From End of List — LeetCode #19
**Link:** https://leetcode.com/problems/remove-nth-node-from-end-of-list/

**Problem:** Given the head of a linked list, remove the n-th node from the end of
the list and return its head. Do it in one pass.

**Example:**
```
Input:  head = 1→2→3→4→5, n = 2
Output: 1→2→3→5
```

**Hint:** Combine the dummy head with the n-th-from-end two-pointer gap trick.
Attach the dummy to head. Move `lead` n+1 steps forward (n steps ahead of `trail`
starting at dummy), then walk both until `lead` is `None`. Now `trail.next` is the
node to remove; set `trail.next = trail.next.next`.

---

#### M2 · Add Two Numbers — LeetCode #2
**Link:** https://leetcode.com/problems/add-two-numbers/

**Problem:** You are given two non-empty linked lists representing two non-negative
integers stored in reverse order. Add the two numbers and return the sum as a
linked list (also in reverse order).

**Example:**
```
Input:  l1 = 2→4→3  (represents 342),  l2 = 5→6→4  (represents 465)
Output: 7→0→8  (represents 807)
```

**Hint:** Walk both lists simultaneously with a carry variable. At each step:
`total = l1.val + l2.val + carry`. New node gets `total % 10`, carry = `total // 10`.
Use a dummy head. Handle the case where carry remains after both lists end.

---

#### M3 · Reorder List — LeetCode #143
**Link:** https://leetcode.com/problems/reorder-list/

**Problem:** Given a linked list `L0 → L1 → ... → Ln`, reorder it to
`L0 → Ln → L1 → Ln-1 → L2 → Ln-2 → ...`. Do it in-place.

**Example:**
```
Input:  1→2→3→4
Output: 1→4→2→3
```

**Hint:** Break into three steps:
1. Find the middle (fast/slow pointers).
2. Reverse the second half.
3. Merge the two halves by interleaving.
Each step is a pattern you've already seen.

---

#### M4 · Linked List Cycle II — LeetCode #142
**Link:** https://leetcode.com/problems/linked-list-cycle-ii/

**Problem:** Given the head of a linked list, return the node where the cycle begins.
Return `None` if there is no cycle.

**Example:**
```
Input:  3→2→0→-4→(back to node 2), pos = 1
Output: node at position 1 (value 2)
```

**Hint:** Use Floyd's cycle detection. After `slow` and `fast` meet inside the
cycle, reset `slow` to `head`. Move both at speed 1. The point where they meet
again is the cycle entrance — this is a mathematical property of the algorithm.
