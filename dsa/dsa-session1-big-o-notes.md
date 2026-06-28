# DSA Session 1 — Big-O Notation

## What Is Big-O?
- Describes how runtime/space **grows relative to input size (n)** as n → ∞
- Represents the **worst-case upper bound**
- Constants and lower-order terms are dropped

## Complexity Classes (fastest → slowest)

| Big-O       | Name           | Example                              |
|-------------|----------------|--------------------------------------|
| O(1)        | Constant       | HashMap.get(), array[i]              |
| O(log n)    | Logarithmic    | Binary search, balanced BST lookup   |
| O(n)        | Linear         | Single loop, stream().filter()       |
| O(n log n)  | Linearithmic   | Arrays.sort(), merge sort            |
| O(n²)       | Quadratic      | Nested loops (same input)            |
| O(2ⁿ)       | Exponential    | Naive Fibonacci, recursive subsets   |

## Simplification Rules
1. Drop constants — O(2n) → O(n), O(500) → O(1)
2. Drop lower-order terms — O(n² + n) → O(n²), O(n log n + n) → O(n log n)
3. Nested loops **multiply** — O(n × n) = O(n²)
4. Sequential steps **add**, then drop the smaller — O(n) + O(n log n) → O(n log n)
5. Different inputs = different variables — O(a × b), NOT O(n²)

## Interview Pattern Shortcuts
- Single loop over input → O(n)
- Nested loops, same input → O(n²)
- Nested loops, different inputs → **O(a × b)** ← common trap
- Halving/doubling each step → O(log n)
- Sort + linear scan → O(n log n), sort always dominates
- HashMap/HashSet lookup → O(1)
- Single-branch recursion → O(n) time, O(n) space
- Branching recursion (two calls per level) → O(2ⁿ)

## Space Complexity
- New array/list of size n → O(n)
- In-place with a few variables → O(1)
- Recursive calls → O(depth) stack frames
- HashSet/HashMap storing up to n entries → O(n)

## Time-Space Tradeoff
- Classic example: containsDuplicate()
  - Brute force nested loops: O(n²) time, O(1) space
  - HashSet approach: O(n) time, O(n) space
  - Spend memory to buy faster execution

## Watch-Outs
- for-each (`for (int num : nums)`) gives **values**, not indices
- `j = i + 1` in nested loop is still O(n²) — n(n-1)/2 drops to n²
- `Arrays.sort()` on objects uses TimSort → O(n log n)
- `ArrayList.add()` is O(1) amortized despite occasional O(n) resize
