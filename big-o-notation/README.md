## Big-O Notation

**Definition:** Big-O describes an upper bound on how fast the number of steps (or memory use) grows as the input size N grows.

We write `T(N) = O(g(N))` if there exist constants `c > 0` and `N₀` such that:

```
T(N) ≤ c · g(N)   for all N ≥ N₀
```

**Example:** `T(N) = 3N + 5` is `O(N)`, because `3N + 5 ≤ 4N` for all `N ≥ 5` (choose `c = 4`, `N₀ = 5`).

- `c` is a constant factor.
- `N₀` is the starting point: the inequality must hold for every `N` from `N₀` onward. Smaller values of `N` do not matter.

### Simplification rules

- **Drop constant factors:** `O(3N)` becomes `O(N)`
- **Keep only the fastest-growing term:** `O(N² + N)` becomes `O(N²)`
- **Sequential steps add:** `O(N) + O(N)` becomes `O(N)`
- **Nested steps multiply:** `O(N)` nested inside `O(N)` becomes `O(N²)`

### Is Big-O the worst case?

Not exactly. The case (best, average, worst) says **which input** we look at. Big-O gives an **upper bound** on growth for that case.

Example, linear search for `x` in N elements:

| Case | When | Big-O |
|---|---|---|
| Best | `x` is first | O(1) |
| Average | `x` is at a random position | O(N) |
| Worst | `x` is last or missing | O(N) |

When no case is stated, people usually mean the worst case.

### What is log N?

`log₂ N` is the number of times you can halve N until you reach 1.

```
8 → 4 → 2 → 1   (3 halvings, so log₂ 8 = 3)
```

Big-O does not need to state the base of the log, because changing the base only multiplies by a constant.

### Common complexities

From fastest to slowest:

| Big-O | Name | Rating | Steps when N = 100 | Example |
|---|---|---|---|---|
| O(1) | Constant | 🟢 Excellent | 1 | Read `a[0]` |
| O(log N) | Logarithmic | 🟢 Excellent | about 7 | Binary search |
| O(N) | Linear | 🔵 Good | 100 | Find the largest number |
| O(N log N) | Linearithmic | 🔵 Good | about 664 | Merge sort |
| O(N²) | Quadratic | 🟠 Slow | 10,000 | Compare every pair |
| O(N³) | Cubic | 🟠 Slow | 1,000,000 | Standard matrix multiplication |
| O(Bᴺ), B > 1 | Exponential | 🔴 Very slow | about 10³⁰ (B = 2) | Try every subset |
| O(N!) | Factorial | 🔴 Very slow | about 10¹⁵⁸ | Try every permutation |

Ratings are relative and apply to large N. For small N, even O(N²) can be fast enough.

### Charts

Each chart has its own vertical scale, so compare the shapes of the curves, not their heights.

#### O(1): Constant

The number of steps stays the same however large N gets. Example: reading `a[0]`.

<img src="images/o-1.png?v=2" alt="O(1) growth chart" width="450">

#### O(log N): Logarithmic

Doubling N adds only one more step, so the curve is almost flat for large N. Example: binary search.

<img src="images/o-log-n.png?v=2" alt="O(log N) growth chart" width="450">

#### O(N): Linear

Doubling N doubles the steps, which gives a straight line. Example: finding the largest number.

<img src="images/o-n.png?v=2" alt="O(N) growth chart" width="450">

#### O(N log N): Linearithmic

Slightly worse than linear: the line bends upward a little. Example: merge sort.

<img src="images/o-n-log-n.png?v=2" alt="O(N log N) growth chart" width="450">

#### O(N²): Quadratic

Doubling N makes the steps 4 times larger. Example: comparing every pair.

<img src="images/o-n2.png?v=2" alt="O(N²) growth chart" width="450">

#### O(N³): Cubic

Doubling N makes the steps 8 times larger. Example: standard matrix multiplication.

<img src="images/o-n3.png?v=2" alt="O(N³) growth chart" width="450">

#### O(Bᴺ), B > 1: Exponential

Each extra element multiplies the steps by B. The chart uses B = 2 and stops at N = 20. Example: trying every subset.

<img src="images/o-2n.png?v=2" alt="O(Bᴺ), B > 1 growth chart" width="450">

#### O(N!): Factorial

Going from N - 1 to N multiplies the steps by N. The chart stops at N = 10. Example: trying every permutation.

<img src="images/o-n-factorial.png?v=2" alt="O(N!) growth chart" width="450">
