# 706. Design HashMap

## Problem

Design a HashMap without using any built-in hash table libraries.

Implement the `MyHashMap` class:

- `MyHashMap()` initializes the object with an empty map.
- `void put(int key, int value)` inserts a `(key, value)` pair into the HashMap. If the key already exists, update the corresponding value.
- `int get(int key)` returns the value to which the specified key is mapped, or `-1` if this map contains no mapping for the key.
- `void remove(key)` removes the key and its corresponding value if the map contains the mapping for the key.

## Best Standard Solution

The most standard solution here is direct addressing.

The key observation is:

- `0 <= key <= 10^6`

Because the key range is fixed and not too large, we can create an array of size `1_000_001` and use the key itself as the index.

This gives:

- `put` in `O(1)`
- `get` in `O(1)`
- `remove` in `O(1)`

It is simpler than building a real hash table with chaining or open addressing.

## Algorithm

### `put(key, value)`

Store `value` at `#data[key]`.

### `get(key)`

Return `#data[key]`.

### `remove(key)`

Set `#data[key]` back to `-1`.

## Complexity

- Time:
  - `put`: `O(1)`
  - `get`: `O(1)`
  - `remove`: `O(1)`
- Space: `O(10^6)`

## TypeScript

```typescript
class MyHashMap {
  #data: number[];

  constructor() {
    this.#data = new Array(1_000_001).fill(-1);
  }

  put(key: number, value: number): void {
    this.#data[key] = value;
  }

  get(key: number): number {
    return this.#data[key];
  }

  remove(key: number): void {
    this.#data[key] = -1;
  }
}

/**
 * Your MyHashMap object will be instantiated and called as such:
 * const obj = new MyHashMap();
 * obj.put(key, value);
 * const param_2 = obj.get(key);
 * obj.remove(key);
 */
```

## Note

If the key range were very large or unknown, direct addressing would waste space.

In that case, a usual HashMap implementation would use:

- separate chaining, or
- open addressing

For this problem, direct addressing is the cleanest choice because the key range is small and fixed.

This note follows the local TypeScript class member naming rule, so the private field uses `#data`.
