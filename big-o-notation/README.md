
## Big-O Notation

**Definition:** Big-O describes an upper bound on how fast the number of steps (or memory use) grows as the input size N grows.

We write `T(N) = O(g(N))` if there exist constants `c > 0` and `N₀` such that:

```
T(N) ≤ c · g(N)   for all N ≥ N₀
```

**Example:** `T(N) = 3N + 5` is `O(N)`, because `3N + 5 ≤ 4N` for all `N ≥ 5` (choose `c = 4`, `N₀ = 5`).

### Simplification rules

- **Drop constant factors:** `O(3N)` becomes `O(N)`
- **Keep only the fastest-growing term:** `O(N² + N)` becomes `O(N²)`
- **Sequential steps add:** `O(N) + O(N)` becomes `O(N)`
- **Nested steps multiply:** `O(N)` nested inside `O(N)` becomes `O(N²)`

### What is log N?

`log₂ N` is the number of times you can halve N until you reach 1.

```
8 → 4 → 2 → 1   (3 halvings, so log₂ 8 = 3)
```

Big-O does not need to state the base of the log, because changing the base only multiplies by a constant.

### Common complexities

From fastest to slowest:

| Big-O | Name | Steps when N = 100 | Example |
|---|---|---|---|
| O(1) | Constant | 1 | Read `a[0]` |
| O(log N) | Logarithmic | about 7 | Binary search |
| O(N) | Linear | 100 | Find the largest number |
| O(N log N) | Linearithmic | about 664 | Merge sort |
| O(N²) | Quadratic | 10,000 | Compare every pair |
| O(N³) | Cubic | 1,000,000 | Standard matrix multiplication |
| O(Bᴺ), B > 1 | Exponential | about 10³⁰ (B = 2) | Try every subset |
| O(N!) | Factorial | about 10¹⁵⁸ | Try every permutation |
