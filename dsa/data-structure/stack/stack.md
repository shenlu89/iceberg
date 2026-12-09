# Stack

## What is a Stack?

A stack is a linear data structure that follows the **LIFO** (Last In, First Out) principle.
The last element added is the first one removed.

Think of a stack of plates: you can only take the top plate, and you add a new plate on top.

## Core Operations

| Operation | Description | Time Complexity |
| --- | --- | --- |
| `push(x)` | Add an element to the top | `O(1)` |
| `pop()` | Remove and return the top element | `O(1)` |
| `peek()` / `top()` | Return the top element without removing it | `O(1)` |
| `isEmpty()` | Check whether the stack has no elements | `O(1)` |

All operations run in constant time because they only touch the top of the stack.

## Key Properties

- **LIFO order**: elements come out in reverse order of insertion.
- **Single access point**: only the top element is reachable.
- **No random access**: you cannot index into the middle of a stack.

## Common Use Cases

- Function call stack (recursion and call frames).
- Undo / redo in editors.
- Expression evaluation and parsing (e.g. matching brackets, infix to postfix).
- Depth-first search (DFS) traversal, often via recursion.
- Backtracking algorithms.

## Implementation

A stack can be built on top of an array or a linked list.

- **Array-based**: use `push` / `pop` on the end, giving `O(1)` amortized operations.
- **Linked-list-based**: push / pop at the head, giving `O(1)` operations.

A stack only exposes the top, so it is an abstraction over these underlying structures.

## Stack in JavaScript

JavaScript does **not** provide a built-in Stack type, but an `Array` can implement every stack
operation on its own.

| Stack operation | Array equivalent | Notes |
| --- | --- | --- |
| `push(x)` | `arr.push(x)` | Add to the top |
| `pop()` | `arr.pop()` | Remove and return the top |
| `peek()` / `top()` | `arr[arr.length - 1]` | Read the top without removing |
| `isEmpty()` | `arr.length === 0` | Check whether empty |

```js
const stack = [];

stack.push(1); // [1]
stack.push(2); // [1, 2]

stack[stack.length - 1]; // 2  (peek)
stack.pop();             // 2  -> [1]

stack.length === 0;      // false
```

Because `Array.prototype.push` and `pop` operate at the end in `O(1)` amortized time, the array
serves as an efficient stack.
