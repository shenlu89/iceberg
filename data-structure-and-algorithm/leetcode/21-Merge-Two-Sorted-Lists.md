# 21. Merge Two Sorted Lists

## Problem

You are given the heads of two sorted linked lists `list1` and `list2`.

Merge the two lists into one sorted list and return the head of the merged list.

The merged list should be made by splicing together the nodes of the first two lists.

## Best Standard Solution

The most standard solution is iterative merge with a dummy node.

The key idea is:

- keep one pointer for `list1`
- keep one pointer for `list2`
- always attach the smaller current node to the result list

A dummy node makes the implementation clean because we do not need special handling for the first real node.

This is the most interview-friendly solution because it is simple, efficient, and easy to verify.

## Algorithm

1. Create a dummy node and let `tail` point to it.
2. While both lists are not empty:
   - compare `list1.val` and `list2.val`
   - attach the smaller node to `tail.next`
   - move that list pointer forward
   - move `tail` forward
3. After the loop, attach the remaining part of the non-empty list.
4. Return `dummy.next`.

## Complexity

- Time: `O(m + n)`
- Space: `O(1)`

Here, `m` and `n` are the lengths of the two linked lists.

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

function mergeTwoLists(
  list1: ListNode | null,
  list2: ListNode | null
): ListNode | null {
  const dummy = new ListNode(0);
  let tail = dummy;

  while (list1 !== null && list2 !== null) {
    if (list1.val <= list2.val) {
      tail.next = list1;
      list1 = list1.next;
    } else {
      tail.next = list2;
      list2 = list2.next;
    }

    tail = tail.next;
  }

  tail.next = list1 !== null ? list1 : list2;

  return dummy.next;
}
```

## Visualization

- Video: [Merge Two Sorted Lists Visualization](https://www.youtube.com/shorts/P8Mqmqd5Y-g)

## Note

This solution reuses the original nodes, so it does not need to create a new linked list.

A recursive solution is also valid, but the iterative version is usually the better standard answer because:

- it avoids extra call stack usage
- it is easier to trace step by step
- it is the most common implementation in interviews
