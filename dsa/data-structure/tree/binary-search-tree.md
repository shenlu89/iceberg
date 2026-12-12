# Binary Search Tree

A binary search tree (BST), also called a sorted binary tree, is a binary tree that keeps its
nodes in a searchable order.

## What is a Binary Search Tree?

A **binary search tree** is a binary tree where every node satisfies the **BST property**:

- all values in the **left subtree** are smaller than the node's value
- all values in the **right subtree** are greater than the node's value

This property holds for every node, not just the root, so the whole tree stays ordered.

Because of it, a comparison at each node tells you which side to follow, so a search behaves like
binary search on a sorted array.

## Core Operations

| Operation | Description | Average Time | Worst Time |
| --- | --- | --- | --- |
| `search(x)` | Find a node by value | `O(log n)` | `O(n)` |
| `insert(x)` | Add a value | `O(log n)` | `O(n)` |
| `delete(x)` | Remove a value | `O(log n)` | `O(n)` |
| `min()` / `max()` | Smallest / largest value | `O(log n)` | `O(n)` |
| `inorder()` | Sorted traversal | `O(n)` | `O(n)` |

The average costs assume the tree is **balanced**, so its height is `O(log n)`. In the worst case
(a skewed tree that looks like a linked list) the height becomes `O(n)`.

## Key Properties

- **In-order traversal is sorted**: visiting `left -> node -> right` yields values in ascending order.
- **Ordered structure**: supports range queries, predecessor, successor, and nearest lookups.
- **No random access**: you cannot index by position; you reach a node by comparisons from the root.
- **Shape depends on insertion order**: a BST is only fast when it stays balanced.

## Common Use Cases

- Ordered maps and sets (keys kept sorted).
- Range queries (all keys between two bounds).
- Finding the minimum, maximum, predecessor, or successor of a value.
- As the ordered base for self-balancing trees (AVL, red-black).

## Implementation

A BST is built from nodes that each hold a value and two child pointers.

- **insert / search**: compare the value with the current node and move left or right until you
  find a spot (insert) or a match (search).
- **delete**: handle three cases:
  1. **Leaf** node: remove it directly.
  2. **One child**: replace the node with its only child.
  3. **Two children**: replace the node's value with its **in-order successor** (the smallest value
     in the right subtree), then delete that successor from the right subtree.

The successor is the smallest value larger than the node, so the BST property is preserved.

## Binary Search Tree in JavaScript

```js
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

class BinarySearchTree {
  constructor() {
    this.root = null;
  }

  insert(value) {
    const node = new TreeNode(value);

    if (this.root === null) {
      this.root = node;
      return;
    }

    let current = this.root;
    while (true) {
      if (value < current.value) {
        if (current.left === null) {
          current.left = node;
          return;
        }
        current = current.left;
      } else {
        if (current.right === null) {
          current.right = node;
          return;
        }
        current = current.right;
      }
    }
  }

  search(value) {
    let current = this.root;
    while (current !== null) {
      if (value === current.value) {
        return true;
      }
      current = value < current.value ? current.left : current.right;
    }
    return false;
  }

  delete(value) {
    this.root = this.#deleteNode(this.root, value);
  }

  // Returns the new subtree root after removing `value`
  #deleteNode(node, value) {
    if (node === null) {
      return null;
    }

    if (value < node.value) {
      node.left = this.#deleteNode(node.left, value);
      return node;
    }
    if (value > node.value) {
      node.right = this.#deleteNode(node.right, value);
      return node;
    }

    // Found the node to delete
    if (node.left === null) {
      return node.right; // covers leaf (both null) and one-child cases
    }
    if (node.right === null) {
      return node.left;
    }

    // Two children: replace with in-order successor (min of right subtree)
    let successor = node.right;
    while (successor.left !== null) {
      successor = successor.left;
    }
    node.value = successor.value;
    node.right = this.#deleteNode(node.right, successor.value);
    return node;
  }

  // In-order traversal returns values in ascending order
  inorder() {
    const result = [];
    const walk = (node) => {
      if (node === null) {
        return;
      }
      walk(node.left);
      result.push(node.value);
      walk(node.right);
    };
    walk(this.root);
    return result;
  }
}

const bst = new BinarySearchTree();
[8, 3, 10, 1, 6, 14].forEach((v) => bst.insert(v));

bst.inorder();     // [1, 3, 6, 8, 10, 14]  (sorted)
bst.search(6);     // true
bst.delete(8);     // replace with in-order successor 10
bst.inorder();     // [1, 3, 6, 10, 14]
```

## Note

- A plain BST does **not** rebalance itself. Insert values in sorted order and it degrades to a
  linked list with `O(n)` operations.
- Self-balancing variants (AVL, red-black tree) add rotations after insert/delete to keep the
  height at `O(log n)`.
- The in-order traversal is the quickest way to **verify** that a tree is a valid BST: the output
  must be strictly increasing.
