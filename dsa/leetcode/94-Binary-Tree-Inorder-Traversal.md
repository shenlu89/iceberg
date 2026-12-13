# 94. Binary Tree Inorder Traversal

## Problem

Given the `root` of a binary tree, return the inorder traversal of its nodes' values.

Inorder traversal visits nodes in this order:

1. the left subtree
2. the current node
3. the right subtree

This is also called **left -> root -> right**.

## Best Standard Solution

The most standard solution is an **iterative traversal with an explicit stack**.

The key idea is:

- the traversal order is `left -> root -> right`
- unlike preorder, we cannot push the root and immediately record it
- we must first go as far left as possible before recording any node
- a `current` pointer walks down the tree, and a `stack` remembers the path back up

The recursive solution is simpler, but the iterative one is the more interview-friendly answer
because it avoids the recursion call stack and directly exposes how the traversal order is produced.
It also matches the classic follow-up: "could you do it iteratively?"

## Algorithm

1. Create an empty `result` array and an empty `stack`.
2. Set `current` to `root`.
3. While `current` is not `null` **or** the stack is not empty:
   - while `current` is not `null`:
     - push `current` onto the stack
     - move `current` to its left child
   - pop the top node, append its value to `result`
   - move `current` to the popped node's right child
4. Return `result`.

The inner loop pushes every node along the left spine. When it stops, the top of the stack is the
leftmost unvisited node, so popping it produces the correct `left -> root -> right` order.

## Complexity

- Time: `O(n)`
- Space: `O(h)`

Here, `n` is the number of nodes and `h` is the tree height. Each node is pushed and popped once, and
the stack holds at most one node per level. In the worst case (a skewed tree) `h` is `O(n)`; for a
balanced tree it is `O(log n)`.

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

function inorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];
  const stack: TreeNode[] = [];
  let current: TreeNode | null = root;

  while (current !== null || stack.length > 0) {
    // Go as far left as possible, remembering the path
    while (current !== null) {
      stack.push(current);
      current = current.left;
    }

    // The top of the stack is the leftmost unvisited node
    current = stack.pop()!;
    result.push(current.val);

    // Then process its right subtree
    current = current.right;
  }

  return result;
}
```

## Note

The difference from preorder is the moment a node is recorded:

- preorder records a node **before** visiting its children
- inorder records a node **after** its left subtree, **before** its right subtree

A recursive version is also valid and shorter:

```typescript
function inorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];

  function visit(node: TreeNode | null): void {
    if (node === null) {
      return;
    }

    visit(node.left);
    result.push(node.val);
    visit(node.right);
  }

  visit(root);

  return result;
}
```

For a binary search tree, inorder traversal visits values in ascending order, which makes this
traversal the standard tool for BST problems.
