# 102. Binary Tree Level Order Traversal

## Problem

Given the `root` of a binary tree, return its **level order** traversal as a list of levels.

Level order traversal visits nodes level by level, left to right:

- all nodes on depth 0 (the root)
- all nodes on depth 1
- all nodes on depth 2
- and so on

The result is a list of arrays, one array per level.

## Best Standard Solution

The most standard solution is **breadth-first search (BFS) with a queue**.

The key idea is:

- BFS explores nodes in the order they are discovered, which is exactly level by level
- a queue gives **first-in, first-out** order, so nodes are processed left to right
- the size of the queue at the start of each round equals the number of nodes on the current level
- using that size, we can split the nodes into separate levels

This is the natural and interview-friendly answer because the problem is fundamentally about levels,
and BFS is the tool that exposes levels directly.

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
4. Return `result`.

Locking the queue size before the inner loop is what keeps each level separate, because the children
added during the loop belong to the next level.

## Complexity

- Time: `O(n)`
- Space: `O(n)`

Here, `n` is the number of nodes. Each node is enqueued and dequeued once. The queue holds at most the
widest level, which is `O(n)` in the worst case (for example, a complete tree's last level).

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

function levelOrder(root: TreeNode | null): number[][] {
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

  return result;
}
```

## Note

The core pattern for level-splitting BFS:

- capture `levelSize = queue.length` **before** the inner loop
- loop exactly `levelSize` times to consume only the current level
- newly enqueued children automatically form the next level

A depth-first version is also valid. It recurses with a depth parameter and appends each node to the
matching level, growing the result array as needed:

```typescript
function levelOrder(root: TreeNode | null): number[][] {
  const result: number[][] = [];

  function visit(node: TreeNode | null, depth: number): void {
    if (node === null) {
      return;
    }

    if (result.length === depth) {
      result.push([]);
    }

    result[depth].push(node.val);
    visit(node.left, depth + 1);
    visit(node.right, depth + 1);
  }

  visit(root, 0);

  return result;
}
```

The BFS version is usually preferred for this problem, but the DFS version is a good comparison
because it shows the same result can be produced in preorder as long as the depth is tracked.
