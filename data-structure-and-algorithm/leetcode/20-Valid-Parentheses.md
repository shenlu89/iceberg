# 20. Valid Parentheses

## Problem

Given a string `s` containing only the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`,
determine whether the input string is valid.

A string is valid if:

- open brackets are closed by the same type of bracket
- open brackets are closed in the correct order
- every close bracket has a matching open bracket before it

## Best Standard Solution

The most standard solution is a **stack** with a mapping of closing brackets to opening brackets.

The key idea is:

- push every opening bracket onto the stack
- for every closing bracket, the stack top must be its matching opening bracket
- if it matches, pop it; otherwise the string is invalid
- at the end, the stack must be empty

A stack is the right structure here because brackets close in **last-in, first-out** order: the most
recently opened bracket must be the first one closed.

## Algorithm

1. Create an empty `stack`.
2. Create a map from each closing bracket to its matching opening bracket.
3. Iterate over each character `char` in `s`:
   - if `char` is an opening bracket, push it onto `stack`
   - otherwise `char` is a closing bracket:
     - if the popped top is not equal to `pairs[char]`, return `false`
4. After the loop, return `stack.length === 0`.

Returning `false` as soon as a mismatch is found avoids redundant work.

## Complexity

- Time: `O(n)`
- Space: `O(n)`

Here, `n` is the length of `s`. Each character is pushed and popped at most once, and the stack can
hold up to `n` opening brackets.

## TypeScript

```typescript
function isValid(s: string): boolean {
  if (s.length % 2 !== 0) {
    return false;
  }
  const pairs: Record<string, string> = {
    ")": "(",
    "]": "[",
    "}": "{",
  };
  const stack: string[] = [];

  for (const char of s) {
    if (char === "(" || char === "[" || char === "{") {
      stack.push(char);
    } else if (stack.pop() !== pairs[char]) {
      return false;
    }
  }

  return stack.length === 0;
}
```

## Key Points

- Use a stack, not a counter: matching relies on order, not just counts.
- Checking `stack.pop()` against the expected opening bracket handles both mismatches.
- The final `stack.length === 0` check catches unmatched opening brackets.
- `stack.pop()` on an empty stack returns `undefined`, which never equals a bracket, so it fails safely.
