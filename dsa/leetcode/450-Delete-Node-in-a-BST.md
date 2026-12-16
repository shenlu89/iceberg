# 450. Delete Node in a BST

## Problem

Given the `root` of a binary search tree and a `key`, delete the node with that value if it exists,
then return the (possibly updated) root.

The tree must stay a valid BST after the deletion. A common rule for the two-children case is to
replace the deleted node with its **in-order successor** (the smallest value in its right subtree).

## Best Standard Solution

The most standard solution is a **recursive delete that returns the new subtree root**.

The key idea is:

- use the BST property to find the target node: go left if `key` is smaller, go right if larger
- once the node is found, handle its children, which gives three cases
- return the child (or successor) upward so the parent link is updated automatically

### The three cases when the node is found

1. **No left child**: return the right child, which takes the node's place.
2. **No right child**: return the left child, which takes the node's place.
3. **Two children**: find the in-order successor, copy its value into the current node, then delete
   the successor from the right subtree.

The recursive approach is the interview-friendly answer because returning the new subtree root keeps
the parent pointers correct without any manual tracking, and it reads exactly like the three-case
description.

## Algorithm

1. If `root` is `null`, return `null` (the key is not present).
2. If `key < root.val`, set `root.left = deleteNode(root.left, key)`.
3. If `key > root.val`, set `root.right = deleteNode(root.right, key)`.
4. Otherwise `key === root.val`:
   - if `root.left === null`, return `root.right`
   - if `root.right === null`, return `root.left`
   - else find the in-order successor, set `root.val = successor.val`, and set
     `root.right = deleteNode(root.right, successor.val)`
5. Return `root`.

For case 3, the successor is found by walking all the way left in the right subtree.

## Complexity

- Time: `O(h)`
- Space: `O(h)`

Here, `h` is the tree height. The search follows a single root-to-leaf path, and the extra space is
the recursion call stack along that path. For a balanced tree `h` is `O(log n)`; for a skewed tree it
is `O(n)`.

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

function deleteNode(root: TreeNode | null, key: number): TreeNode | null {
  if (root === null) {
    return null;
  }

  if (key < root.val) {
    root.left = deleteNode(root.left, key);
  } else if (key > root.val) {
    root.right = deleteNode(root.right, key);
  } else {
    // Found the node to delete.

    // Case 1: no left child -> right child replaces it.
    if (root.left === null) {
      return root.right;
    }

    // Case 2: no right child -> left child replaces it.
    if (root.right === null) {
      return root.left;
    }

    // Case 3: two children -> replace value with the in-order successor.
    let successor = root.right;
    while (successor.left !== null) {
      successor = successor.left;
    }

    root.val = successor.val;
    root.right = deleteNode(root.right, successor.val);
  }

  return root;
}
```

## Note

Why the in-order successor works:

- it is the smallest value greater than the deleted node, so it keeps the left subtree smaller and
  the right subtree larger
- the predecessor (largest value in the left subtree) is an equally valid choice

A common mistake is deleting the successor by value without confirming it is unique. If the tree may
contain duplicates, define a clear convention (for example, only delete the first match found on the
search path).

The recursive version uses `O(h)` stack space. An iterative version can delete in `O(1)` extra space
by tracking the parent node, but it is longer and easier to get wrong, so the recursive one is
preferred in interviews.
