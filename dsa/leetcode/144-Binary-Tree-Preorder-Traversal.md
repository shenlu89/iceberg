# 144. Binary Tree Preorder Traversal

## Problem

Given the `root` of a binary tree, return the preorder traversal of its nodes' values.

Preorder traversal visits nodes in this order:

1. the current node
2. the left subtree
3. the right subtree

This is also called **root -> left -> right**.

## Best Standard Solution

The most standard solution is an **iterative traversal with an explicit stack**.

The key idea is:

- the traversal order is `root -> left -> right`
- a stack naturally gives **last-in, first-out** order
- push the right child before the left child, so the left child is popped first

The recursive solution is simpler, but the iterative one is the more interview-friendly answer
because it avoids the recursion call stack and directly exposes how the traversal order is produced.
It also matches the classic follow-up: "could you do it iteratively?"

## Algorithm

1. Create an empty `result` array and an empty `stack`.
2. If `root` is not `null`, push it onto the stack.
3. While the stack is not empty:
   - pop the top node and append its value to `result`
   - push its right child first (if any)
   - push its left child (if any)
4. Return `result`.

Pushing the right child first is what makes the left child come out first, preserving the
`root -> left -> right` order.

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

function preorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];
  const stack: TreeNode[] = [];

  if (root !== null) {
    stack.push(root);
  }

  while (stack.length > 0) {
    const node = stack.pop()!;
    result.push(node.val);

    // Push right first so the left child is processed first
    if (node.right !== null) {
      stack.push(node.right);
    }
    if (node.left !== null) {
      stack.push(node.left);
    }
  }

  return result;
}
```

## Note

The traversal order is determined by the push order:

- pushing **right then left** gives preorder (`root -> left -> right`)
- to get a mirrored order, push left then right

A recursive version is also valid and shorter:

```typescript
function preorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];

  function visit(node: TreeNode | null): void {
    if (node === null) {
      return;
    }

    result.push(node.val);
    visit(node.left);
    visit(node.right);
  }

  visit(root);

  return result;
}
```
