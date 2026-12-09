# 509. Fibonacci Number

## Problem

Given `n`, return the `n`th Fibonacci number.

The Fibonacci sequence is defined as:

- `F(0) = 0`
- `F(1) = 1`
- `F(n) = F(n - 1) + F(n - 2)` for `n > 1`

## Best Standard Solution

The best standard solution is bottom-up dynamic programming with space optimization.

Why this is the best interview-friendly answer:

- plain recursion is simple, but it repeats the same subproblems many times
- memoization fixes the repeated work, but still uses recursion and extra stack space
- bottom-up DP avoids recursion
- we only need the previous two values, so the array can be reduced to two variables

This gives a clean `O(n)` time solution with `O(1)` extra space.

## Algorithm

This problem is a classic introduction to dynamic programming because it shows a very clear progression from a slow solution to an optimal one.

### Solution 1: Plain Recursion

The most direct idea is to write the definition itself:

- `F(0) = 0`
- `F(1) = 1`
- `F(n) = F(n - 1) + F(n - 2)`

This solution is easy to understand, but it is very slow.

Why it is slow:

- `fib(n)` calls `fib(n - 1)` and `fib(n - 2)`
- those calls keep expanding into smaller calls
- the same subproblem is solved many times

For example, when computing `fib(40)`, values like `fib(38)`, `fib(37)`, and `fib(36)` are recomputed again and again.

This is the first key dynamic programming idea: overlapping subproblems.

Complexity:

- Time: `O(2^n)` approximately
- Space: `O(n)` because of recursion stack

```typescript
function fib(n: number): number {
  if (n < 2) {
    return n;
  }

  return fib(n - 1) + fib(n - 2);
}
```

### Solution 2: Recursion + Memoization

The usual fix is to cache results that have already been computed.

The idea is:

- if a value has been computed before, return it directly
- otherwise, compute it once and save it

This avoids repeated work and changes the time complexity from exponential to linear.

This approach is called:

- memoization
- top-down dynamic programming

Complexity:

- Time: `O(n)`
- Space: `O(n)`

```typescript
function fib(n: number): number {
  const memo = new Map<number, number>();

  function dfs(value: number): number {
    if (value < 2) {
      return value;
    }

    if (memo.has(value)) {
      return memo.get(value)!;
    }

    const result = dfs(value - 1) + dfs(value - 2);
    memo.set(value, result);

    return result;
  }

  return dfs(n);
}
```

### Solution 3: Bottom-Up DP with an Array

In interviews, many people prefer a non-recursive solution.

Instead of starting from `fib(n)` and going downward, we can start from the smallest known values and build upward:

- `dp[0] = 0`
- `dp[1] = 1`
- `dp[i] = dp[i - 1] + dp[i - 2]`

This is bottom-up dynamic programming, also called tabulation.

It still runs in linear time, and it avoids recursion stack overhead.

Complexity:

- Time: `O(n)`
- Space: `O(n)`

```typescript
function fib(n: number): number {
  if (n < 2) {
    return n;
  }

  const dp = [0, 1];

  for (let i = 2; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }

  return dp[n];
}
```

### Solution 4: Bottom-Up DP with Space Optimization

The array version is already good, but it stores more information than we actually need.

To compute the next Fibonacci number, we only need:

- the previous value
- the value before that

So we can replace the whole `dp` array with two variables.

This keeps the same `O(n)` time complexity and reduces extra space to `O(1)`.

This is the best standard solution for this problem.

Complexity:

- Time: `O(n)`
- Space: `O(1)`

```typescript
function fib(n: number): number {
  let [a, b] = [0, 1];

  for (let i = 0; i < n; i++) {
    [a, b] = [b, a + b];
  }

  return a;
}
```

### Why This Is a DP Problem

This problem has the two classic DP properties:

- overlapping subproblems
- optimal substructure

Optimal substructure means the answer for `F(n)` can be built from correct answers to smaller subproblems:

`F(n) = F(n - 1) + F(n - 2)`

This formula is also the state transition equation.

## Key Points

### From Recursion to DP

- Plain recursion is the easiest way to express the formula.
- It is inefficient because the same subproblems are solved again and again.
- Memoization turns it into top-down DP.
- Tabulation turns it into bottom-up DP.
- The full progression is: recursion -> memoization -> bottom-up DP array -> space-optimized DP.

### Why Bottom-Up Is Preferred

- no recursion stack
- linear time
- constant extra space after optimization
- easy to write in interview settings

### DP Terms

- Optimal substructure
- Overlapping subproblems
- State transition equation
- Memoization / Top-down
- Tabulation / Bottom-up

### Not Every Recursive Problem Is DP

Binary search is recursive, but it is not a dynamic programming problem:

- it does not have overlapping subproblems
- it does not combine multiple subproblem results into one optimal answer
