# 107. Binary Tree Level Order Traversal II

## Problem

Given the `root` of a binary tree, return its **bottom-up level order** traversal.

This is the same as the normal level order traversal, but the levels are returned from the deepest
level to the root:

- first the deepest level
- then the level above it
- and so on, ending with the root level

Each level is an array, and the result is a list of these arrays.

## Best Standard Solution

The most standard solution is **breadth-first search (BFS) with a queue**, reusing the normal level
order logic and then reversing the level list.

The key idea is:

- a queue gives **first-in, first-out** order, so BFS produces levels from the root downward
- the size of the queue at the start of each round equals the number of nodes on the current level
- using that size, we split the nodes into separate levels
- the only difference from problem 102 is that we reverse the final list of levels

Reversing at the end is cleaner than trying to build the answer in reverse order, because BFS always
discovers nodes top-down. This is the natural and interview-friendly answer.

## Algorithm

1. If `root` is `null`, return an empty array.
2. Create an empty `result` array and a `queue` holding `root`.
3. While the queue is not empty:
   - record `levelSize` = current queue length
   - create an empty `level` array
   - repeat `levelSize` times:
     - shift the front node out of the queue
     - append its value to `level`
     - enqueue its left child (if any)
     - enqueue its right child (if any)
   - push `level` into `result`
4. Reverse `result` and return it.

Locking the queue size before the inner loop keeps each level separate. Reversing the collected levels
turns the top-down order into the required bottom-up order.

## Complexity

- Time: `O(n)`
- Space: `O(n)`

Here, `n` is the number of nodes. Each node is enqueued and dequeued once, and the reverse costs
`O(number of levels)`, which is at most `O(n)`. The queue holds at most the widest level, which is
`O(n)` in the worst case.

## TypeScript

```typescript
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *   val: number;
 *   left: TreeNode | null;
 *   right: TreeNode | null;
 *   constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *     this.val = val === undefined ? 0 : val;
 *     this.left = left === undefined ? null : left;
 *     this.right = right === undefined ? null : right;
 *   }
 * }
 */

function levelOrderBottom(root: TreeNode | null): number[][] {
  if (root === null) {
    return [];
  }

  const result: number[][] = [];
  const queue: TreeNode[] = [root];

  while (queue.length > 0) {
    // Freeze the current level size before adding children
    const levelSize = queue.length;
    const level: number[] = [];

    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift()!;
      level.push(node.val);

      if (node.left !== null) {
        queue.push(node.left);
      }
      if (node.right !== null) {
        queue.push(node.right);
      }
    }

    result.push(level);
  }

  // BFS built the levels top-down; reverse to get bottom-up
  return result.reverse();
}
```

## Note

The relationship to problem 102:

- 102 returns levels top-down (`root` first)
- 107 returns the same levels bottom-up, so it is 102 plus a final `reverse()`

The core level-splitting BFS pattern is unchanged:

- capture `levelSize = queue.length` **before** the inner loop
- loop exactly `levelSize` times to consume only the current level
- newly enqueued children automatically form the next level

A depth-first version is also possible by recursing with a depth parameter and unshifting each node's
level, but the BFS approach is simpler because it produces levels naturally and only needs one reverse.
