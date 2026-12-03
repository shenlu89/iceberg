# Complexity

Complexity describes how the resource usage of an algorithm grows as the input size grows.
It is the shared language for comparing algorithms without depending on the machine, language, or
constant factors.

- **Time complexity**: how the running time grows with the input size.
- **Space complexity**: how the extra memory usage grows with the input size.

Both are usually expressed with **Big O notation**, which describes the growth rate (asymptotic
upper bound) of a function.

## Big O Notation

Big O describes the trend, not the exact count of operations. It ignores:

- Constants: `O(2n)` becomes `O(n)`.
- Lower-order terms: `O(n^2 + n)` becomes `O(n^2)`.

For example, `O(n)`, `O(1)`, and `O(log N)` are all valid notation forms.

Notation families:

| Notation | Meaning |
| --- | --- |
| `O(f(n))` | Asymptotic upper bound (worst case, most common) |
| `Ω(f(n))` | Asymptotic lower bound (best case) |
| `Θ(f(n))` | Tight bound (both upper and lower) |

## Time Complexity

Time complexity measures how the number of basic operations grows with the input size `n`.

### Common Growth Rates (from fast to slow)

| Complexity | Name | Example |
| --- | --- | --- |
| `O(1)` | Constant | Array index access, hash map lookup |
| `O(log n)` | Logarithmic | Binary search, balanced BST lookup |
| `O(n)` | Linear | Single loop over an array |
| `O(n log n)` | Linearithmic | Merge sort, quick sort (average) |
| `O(n^2)` | Quadratic | Nested loops, bubble sort |
| `O(2^n)` | Exponential | Recursive Fibonacci, subsets |
| `O(n!)` | Factorial | Permutations of `n` items |

### How to Analyze

1. Look at loops: a single loop over `n` is `O(n)`; nested loops multiply.
2. Look at recursion: use the recursion tree or the Master Theorem.
3. Keep the dominant term: drop constants and lower-order terms.
4. Distinguish best, average, and worst cases when they differ.

## Space Complexity

Space complexity measures the total memory an algorithm needs as a function of the input size `n`.
It includes:

- **Input space**: memory used by the input itself (often excluded when analyzing algorithms).
- **Auxiliary space**: extra temporary memory used during execution (usually what we care about).

### Examples

- `O(1)`: a few variables that do not grow with `n` (in-place swap).
- `O(n)`: an array or hash map that stores one entry per input element.
- `O(n^2)`: a 2D matrix of size `n x n` (e.g. DP table).
- `O(log n)`: recursion depth of a binary search.

## Time vs Space Trade-off

Many algorithms trade memory for speed, or speed for memory.

- Caching results (memoization) uses extra space to reduce time.
- Sorting in place saves space but may cost stability or simplicity.
- A hash map gives `O(1)` lookup at the cost of `O(n)` extra space.

Choosing what to optimize depends on the constraints of the problem.

## Practical Notes

- Complexity describes growth, not raw speed. Small inputs may run faster with a "worse" algorithm.
- Always state what `n` refers to (e.g. array length, number of nodes).
- Amortized analysis averages cost over a sequence of operations (e.g. dynamic array push is `O(1)`
  amortized).
