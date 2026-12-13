# 145. Binary Tree Postorder Traversal

## Problem

Given the `root` of a binary tree, return the postorder traversal of its nodes' values.

Postorder traversal visits nodes in this order:

1. the left subtree
2. the right subtree
3. the current node

This is also called **left -> right -> root**.

## Best Standard Solution

The most standard solution is an **iterative traversal with an explicit stack**.

The key challenge is:

- the traversal order is `left -> right -> root`
- a node must be recorded **after** both of its subtrees
- when we pop a node, we cannot record it immediately, because we may need to visit its
  right subtree first

The cleanest trick is to notice that postorder is the reverse of a modified preorder:

- `root -> right -> left` reversed is `left -> right -> root`

So we run a preorder-style traversal that visits **right before left**, collect the values, and then
reverse the result.

The recursive solution is simpler, but the iterative one is the more interview-friendly answer
because it avoids the recursion call stack and directly exposes how the traversal order is produced.
It also matches the classic follow-up: "could you do it iteratively?"

## Algorithm

1. Create an empty `result` array and an empty `stack`.
2. If `root` is not `null`, push it onto the stack.
3. While the stack is not empty:
   - pop the top node and append its value to `result`
   - push its left child first (if any)
   - push its right child (if any)
4. Reverse `result` and return it.

Pushing the left child first makes the right child come out first, producing the order
`root -> right -> left`. Reversing that gives the required `left -> right -> root`.

## Complexity

- Time: `O(n)`
- Space: `O(h)`

Here, `n` is the number of nodes and `h` is the tree height. Each node is pushed and popped once and
appears once in `result`, and the stack holds at most one node per level. In the worst case (a skewed
tree) `h` is `O(n)`; for a balanced tree it is `O(log n)`.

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

function postorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];
  const stack: TreeNode[] = [];

  if (root !== null) {
    stack.push(root);
  }

  while (stack.length > 0) {
    const node = stack.pop()!;
    result.push(node.val);

    // Push left first so the right child is processed first
    if (node.left !== null) {
      stack.push(node.left);
    }
    if (node.right !== null) {
      stack.push(node.right);
    }
  }

  // Now result is root -> right -> left; reverse it to get left -> right -> root
  return result.reverse();
}
```

## Note

The traversal order is determined by the push order, the same idea behind preorder:

- pushing **right then left** gives preorder (`root -> left -> right`)
- pushing **left then right** gives `root -> right -> left`, whose reverse is postorder

A recursive version is also valid and shorter:

```typescript
function postorderTraversal(root: TreeNode | null): number[] {
  const result: number[] = [];

  function visit(node: TreeNode | null): void {
    if (node === null) {
      return;
    }

    visit(node.left);
    visit(node.right);
    result.push(node.val);
  }

  visit(root);

  return result;
}
```

An alternative iterative version records a node only after both subtrees are done, using a
`lastVisited` pointer to detect that the right subtree has already been handled. It avoids the final
reverse but is harder to get right, so the reverse trick is the preferred interview answer.
