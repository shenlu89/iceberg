# Breadth-First Search

Breadth-first search (BFS) is a traversal algorithm that explores a tree or graph **level by level**.
It visits all nodes at the current distance before moving one step farther out.

## What is Breadth-First Search?

**Breadth-first search (BFS)** starts from a source node and visits every reachable node in order of
increasing distance from that source:

- first the source itself
- then all of its direct neighbors
- then their unvisited neighbors
- and so on, expanding outward

The key point: BFS finishes one "layer" before starting the next, so it always discovers nodes in
order of their distance from the start. That is why BFS is the standard tool for **shortest path**
problems on unweighted graphs.

## How It Works

BFS relies on a **queue** (first-in, first-out):

1. Put the start node in the queue and mark it as visited.
2. While the queue is not empty:
   - remove the front node
   - process it
   - add all of its unvisited neighbors to the back of the queue, and mark them visited

Because the queue is FIFO, nodes are processed in the exact order they are discovered. Marking nodes
visited **when they are enqueued** (not when they are dequeued) is what prevents the same node from
being queued twice.

## The Queue

| Operation | Description | Time Complexity |
| --- | --- | --- |
| `enqueue(x)` | Add an element to the back | `O(1)` |
| `dequeue()` | Remove the front element | `O(1)` |
| `peek()` | Read the front element without removing it | `O(1)` |
| `isEmpty()` | Check whether the queue has no elements | `O(1)` |

A stack (DFS) removes the most recent node; a queue (BFS) removes the oldest node. That single
difference is what makes DFS go deep and BFS go wide.

## Template

```js
function bfs(start) {
  const queue = [start];
  const visited = new Set([start]);

  while (queue.length > 0) {
    const node = queue.shift();

    // process node here

    for (const next of neighbors(node)) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push(next);
      }
    }
  }
}
```

This template works for both trees and graphs. For a tree, a `visited` set is usually unnecessary
because a tree has no cycles and every node has one parent; for a graph it is required.

## Level by Level

To handle nodes one level at a time, freeze the queue length before processing each level:

```js
function bfsByLevel(start) {
  const result = [];
  const queue = [start];

  while (queue.length > 0) {
    const levelSize = queue.length; // nodes on the current level
    const level = [];

    for (let i = 0; i < levelSize; i++) {
      const node = queue.shift();
      level.push(node.value);

      for (const child of children(node)) {
        queue.push(child);
      }
    }

    result.push(level);
  }

  return result;
}
```

Capturing `levelSize` before the inner loop is the standard pattern for level-order problems and for
tracking the depth of each node.

## Complexity

- Time: `O(V + E)` for a graph, where `V` is the number of vertices and `E` the number of edges.
- Time: `O(n)` for a tree, where `n` is the number of nodes.
- Space: `O(V)` / `O(w)`, where `w` is the widest level of a tree.

Each node is enqueued and dequeued once, and each edge is examined once. The queue (plus the visited
set) holds at most the widest frontier, which can be `O(V)` in the worst case.

## BFS vs DFS

| Aspect | BFS | DFS |
| --- | --- | --- |
| Data structure | Queue (FIFO) | Stack / recursion (LIFO) |
| Exploration | Level by level (wide) | Branch by branch (deep) |
| Shortest path (unweighted) | Yes | No |
| Space | Widest level | Deepest path |
| Natural for | Nearest-first, level order | Exhaustive search, backtracking |

Choose BFS when the answer depends on **distance** or **levels**; choose DFS when you need to explore
a full path or enumerate possibilities.

## Common Use Cases

- Shortest path in an unweighted graph (fewest edges).
- Level-order traversal of a tree.
- Finding connected components / flood fill.
- Word ladder and other "minimum number of steps" puzzles.
- Grid search (maze, islands) using 4-directional or 8-directional moves.
- Topological sorting (Kahn's algorithm) and cycle detection in some cases.

## BFS in JavaScript

JavaScript has no built-in queue, but an array can implement the BFS queue.

```js
// Graph as an adjacency list
const graph = {
  A: ['B', 'C'],
  B: ['A', 'D'],
  C: ['A', 'D'],
  D: ['B', 'C'],
};

function bfs(graph, start) {
  const queue = [start];
  const visited = new Set([start]);
  const order = [];

  while (queue.length > 0) {
    const node = queue.shift();
    order.push(node);

    for (const next of graph[node]) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push(next);
      }
    }
  }

  return order;
}

bfs(graph, 'A'); // ['A', 'B', 'C', 'D']
```

Note on performance: `Array.prototype.shift()` is `O(n)` because it re-indexes the array. For large
inputs, use a head index pointer, or a real queue, to keep dequeue at `O(1)`:

```js
function bfsFast(graph, start) {
  const queue = [start];
  const visited = new Set([start]);
  let head = 0; // index of the front element

  while (head < queue.length) {
    const node = queue[head++];

    for (const next of graph[node]) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push(next);
      }
    }
  }
}
```

## Note

- BFS guarantees the **shortest number of edges** from the start to any reachable node. This only
  holds for unweighted graphs; for weighted graphs use Dijkstra's algorithm.
- Mark nodes visited **when enqueuing**, otherwise they may be added to the queue multiple times.
- A graph needs a `visited` set to avoid infinite loops on cycles; a tree does not.
- The same BFS template covers trees, graphs, and grids — only the `neighbors` step changes.
