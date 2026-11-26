# 23. Merge k Sorted Lists

## Problem

You are given an array of `k` linked-lists `lists`, each linked-list is sorted in ascending order.

Merge all the linked-lists into one sorted linked-list and return it.

## Best Standard Solution

The most standard solution is divide and conquer: repeatedly merge lists pairwise.

The key idea is:

- merging two sorted lists is already a solved subproblem (`mergeTwoLists`, see [21](file:///Users/shenlu/codenotes/leetcode/typescript/21-Merge-Two-Sorted-Lists.md))
- splitting `k` lists in half and merging each half first reduces the total work
- this turns `k` sequential merges into `log k` rounds of pairwise merges

This is the best standard answer because:

- it achieves the optimal `O(N log k)` time without a heap
- it reuses the efficient `mergeTwoLists` building block
- it is compact and easy to reason about

## Algorithm

1. If the input array is empty, return `null`.
2. Define a recursive `divide(start, end)`:
   - if `start === end`, return `lists[start]`
   - compute `mid`, then divide and merge the left range `[start, mid]`
   - divide and merge the right range `[mid + 1, end]`
   - merge the two results with `mergeTwo`
3. Return `divide(0, lists.length - 1)`.
4. `mergeTwo` is the classic dummy-node merge of two sorted lists.

## Complexity

- Time: `O(N log k)`
- Space: `O(log k)`

Here, `N` is the total number of nodes across all lists and `k` is the number of lists.

`O(N log k)` comes from `log k` merge rounds, and each round touches `N` nodes in total.
The extra space `O(log k)` is the recursion stack; the merge itself uses `O(1)` extra space.

## TypeScript

```typescript
/**
 * Definition for singly-linked list.
 * class ListNode {
 *   val: number;
 *   next: ListNode | null;
 *   constructor(val?: number, next?: ListNode | null) {
 *     this.val = val === undefined ? 0 : val;
 *     this.next = next === undefined ? null : next;
 *   }
 * }
 */

function mergeKLists(lists: Array<ListNode | null>): ListNode | null {
  if (lists.length === 0) return null;

  const mergeTwo = (
    a: ListNode | null,
    b: ListNode | null
  ): ListNode | null => {
    const dummy = new ListNode(0);
    let tail = dummy;

    while (a !== null && b !== null) {
      if (a.val <= b.val) {
        tail.next = a;
        a = a.next;
      } else {
        tail.next = b;
        b = b.next;
      }
      tail = tail.next;
    }

    tail.next = a !== null ? a : b;

    return dummy.next;
  };

  const divide = (start: number, end: number): ListNode | null => {
    if (start === end) return lists[start];

    const mid = start + Math.floor((end - start) / 2);
    const left = divide(start, mid);
    const right = divide(mid + 1, end);

    return mergeTwo(left, right);
  };

  return divide(0, lists.length - 1);
}
```

## Key Points

- A min-heap solution is also valid and reaches the same `O(N log k)` time, but it needs `O(k)` extra space and more code, so divide and conquer is usually preferred in interviews.
- Merging all lists one by one into a running result takes `O(N * k)` time, which is too slow for large `k`.
- Always guard the empty-array case, otherwise `divide(-1)` indexing breaks.
