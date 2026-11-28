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

## Alternative Solution: Min-Heap

Another standard solution uses a min-heap that holds the current head of each list.

The key idea is:

- push the head of every non-empty list into a min-heap keyed by `val`
- repeatedly pop the smallest node, append it to the result, then push its `next` node
- the heap always contains at most one node per list, so its size is at most `k`

This is a good alternative because it naturally extends to streaming inputs, but it needs `O(k)` extra space and a heap implementation.

## Algorithm

1. Push every non-null head from `lists` into the min-heap.
2. Create a dummy node and let `tail` point to it.
3. While the heap is not empty:
   - pop the smallest node
   - attach it to `tail.next` and move `tail` forward
   - if the popped node has a `next`, push `next` into the heap
4. Return `dummy.next`.

## Complexity

- Time: `O(N log k)`
- Space: `O(k)`

Each node is pushed and popped once, and each heap operation costs `O(log k)`, so the total is `O(N log k)`.
The heap stores at most one node per list, so the extra space is `O(k)`.

## TypeScript

```typescript
class MinHeap {
  #data: ListNode[] = [];

  get size(): number {
    return this.#data.length;
  }

  push(node: ListNode): void {
    this.#data.push(node);
    let i = this.#data.length - 1;

    while (i > 0) {
      const parent = (i - 1) >> 1;
      if (this.#data[parent].val <= this.#data[i].val) break;
      this.#swap(i, parent);
      i = parent;
    }
  }

  pop(): ListNode | null {
    if (this.#data.length === 0) return null;

    const top = this.#data[0];
    const last = this.#data.pop()!;

    if (this.#data.length > 0) {
      this.#data[0] = last;
      let i = 0;

      while (true) {
        const left = i * 2 + 1;
        const right = left + 1;
        let smallest = i;

        if (left < this.#data.length && this.#data[left].val < this.#data[smallest].val) {
          smallest = left;
        }
        if (right < this.#data.length && this.#data[right].val < this.#data[smallest].val) {
          smallest = right;
        }
        if (smallest === i) break;

        this.#swap(i, smallest);
        i = smallest;
      }
    }

    return top;
  }

  #swap(i: number, j: number): void {
    [this.#data[i], this.#data[j]] = [this.#data[j], this.#data[i]];
  }
}

function mergeKLists(lists: Array<ListNode | null>): ListNode | null {
  const heap = new MinHeap();

  for (const node of lists) {
    if (node !== null) heap.push(node);
  }

  const dummy = new ListNode(0);
  let tail = dummy;

  while (heap.size > 0) {
    const node = heap.pop()!;
    tail.next = node;
    tail = node;

    if (node.next !== null) heap.push(node.next);
  }

  return dummy.next;
}
```

## Key Points

- Both solutions reach `O(N log k)` time; divide and conquer uses `O(log k)` space without a heap, while the min-heap uses `O(k)` space and more code, so divide and conquer is usually preferred in interviews.
- Merging all lists one by one into a running result takes `O(N * k)` time, which is too slow for large `k`.
- Always guard the empty-array case, otherwise `divide(-1)` indexing breaks.
