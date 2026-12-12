# Binary Tree

A binary tree is a tree in which every node has at most two children, called the **left child** and
the **right child**.

## What is a Binary Tree?

A **binary tree** is a hierarchical structure made of nodes. Each node holds:

- a **value**
- an optional **left child**
- an optional **right child**

The single top node is the **root**. A node with no children is a **leaf**. The tree is recursive:
every child is itself the root of a smaller binary tree, so most binary-tree logic is written
recursively.

Unlike a binary search tree, a binary tree does **not** require any ordering between values.

## Terminology

- **Root**: the top node, with no parent.
- **Leaf**: a node with no children.
- **Height of a node**: number of edges on the longest path down to a leaf.
- **Height of the tree**: height of the root.
- **Depth of a node**: number of edges from the root down to the node.
- **Subtree**: a node together with all of its descendants.

## Common Shapes

| Shape | Definition |
| --- | --- |
| Full | Every node has either 0 or 2 children. |
| Complete | All levels are full except possibly the last, which is filled left to right. |
| Perfect | All internal nodes have 2 children and all leaves are at the same depth. |
| Balanced | Left and right subtree heights differ by at most a small bound. |
| Degenerate | Every node has a single child; the tree looks like a linked list. |

## Core Operations

| Operation | Description | Time | Space |
| --- | --- | --- | --- |
| Traversal (DFS) | Visit every node via recursion or stack | `O(n)` | `O(h)` |
| Traversal (BFS) | Visit every node level by level via queue | `O(n)` | `O(w)` |
| `height()` | Longest path from a node down to a leaf | `O(n)` | `O(h)` |
| `count()` | Number of nodes | `O(n)` | `O(h)` |
| Search (unordered) | Scan all nodes for a value | `O(n)` | `O(h)` |

Here `n` is the number of nodes, `h` is the tree height, and `w` is the maximum width (nodes on the
widest level).

## Traversal Orders

Depth-first traversal comes in three orders, defined by when a node is visited relative to its
subtrees:

| Order | Visit sequence |
| --- | --- |
| Preorder | node -> left -> right |
| Inorder | left -> node -> right |
| Postorder | left -> right -> node |

**Breadth-first (level-order)** traversal visits nodes level by level, using a queue.

For a binary search tree, in-order traversal yields values in sorted order; for a plain binary tree,
the order only reflects structure.

## Key Properties

- **At most two children** per node.
- **Recursive structure**: a tree is a value plus two smaller trees.
- **No random access**: you reach a node by following parent-to-child links.
- **Height bounds the DFS space**, so a degenerate (skewed) tree costs `O(n)` space.
- A tree with `n` nodes has exactly `n - 1` edges.

## Common Use Cases

- Representing hierarchical data (file systems, DOM, organization charts).
- Expression trees for parsing and evaluating arithmetic.
- Binary search trees and heaps, which are built on binary trees.
- Recursion and divide-and-conquer practice (tree DP, backtracking).

## Implementation

A binary tree is built from nodes that each hold a value and up to two child pointers.

- **DFS traversal** visits a node, then recurses on its children; an explicit stack replaces the
  call stack in the iterative version.
- **BFS traversal** uses a queue to process nodes level by level.

Because the structure is recursive, most operations are short recursive functions with a
`node === null` base case.

## Binary Tree in JavaScript

```js
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

// Preorder: node -> left -> right
function preorder(root, result = []) {
  if (root === null) {
    return result;
  }
  result.push(root.value);
  preorder(root.left, result);
  preorder(root.right, result);
  return result;
}

// Inorder: left -> node -> right
function inorder(root, result = []) {
  if (root === null) {
    return result;
  }
  inorder(root.left, result);
  result.push(root.value);
  inorder(root.right, result);
  return result;
}

// Postorder: left -> right -> node
function postorder(root, result = []) {
  if (root === null) {
    return result;
  }
  postorder(root.left, result);
  postorder(root.right, result);
  result.push(root.value);
  return result;
}

// Level-order (BFS) with a queue
function levelOrder(root) {
  if (root === null) {
    return [];
  }

  const result = [];
  const queue = [root];

  while (queue.length > 0) {
    const node = queue.shift();
    result.push(node.value);

    if (node.left !== null) {
      queue.push(node.left);
    }
    if (node.right !== null) {
      queue.push(node.right);
    }
  }

  return result;
}

// Height: edges on the longest path to a leaf
function height(root) {
  if (root === null) {
    return -1;
  }
  return 1 + Math.max(height(root.left), height(root.right));
}

/*
 *         1
 *        / \
 *       2   3
 *      / \
 *     4   5
 */
const root = new TreeNode(1);
root.left = new TreeNode(2);
root.right = new TreeNode(3);
root.left.left = new TreeNode(4);
root.left.right = new TreeNode(5);

preorder(root);   // [1, 2, 4, 5, 3]
inorder(root);    // [4, 2, 5, 1, 3]
postorder(root);  // [4, 5, 2, 3, 1]
levelOrder(root); // [1, 2, 3, 4, 5]
height(root);     // 2
```

## Note

- A plain binary tree stores no ordering, so searching is `O(n)`. Add the BST property to get
  `O(log n)` average lookups.
- Recursive traversals are the simplest; iterative versions trade clarity for avoiding the call
  stack (useful for very deep trees).
- The three DFS orders produce the same set of values, just in different positions, so choose the
  order that matches the problem (e.g. postorder for bottom-up aggregation).
