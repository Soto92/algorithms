# Sorting Algorithms

Twenty sorting implementations in JavaScript. Each file exports one function and returns a new array (the input is not mutated, except where noted by the algorithm's nature). Most accept an optional comparator `(a, b) => number`.

```js
const mergeSort = require("./mergeSort");
mergeSort([3, 1, 2]);                     // [1, 2, 3]
mergeSort(users, (a, b) => a.age - b.age); // custom order
```

## Comparison sorts

| File | Best | Average | Worst | Space | Stable |
| --- | --- | --- | --- | --- | --- |
| `bubbleSort.js` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| `cocktailShakerSort.js` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| `insertionSort.js` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| `binaryInsertionSort.js` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| `selectionSort.js` | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | No |
| `gnomeSort.js` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes |
| `combSort.js` | `O(n log n)` | `O(n²/2^p)` | `O(n²)` | `O(1)` | No |
| `shellSort.js` | `O(n log n)` | ~`O(n^1.5)` | `O(n²)` | `O(1)` | No |
| `mergeSort.js` | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(n)` | Yes |
| `quickSort.js` | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(log n)` | No |
| `heapSort.js` | `O(n log n)` | `O(n log n)` | `O(n log n)` | `O(1)` | No |
| `timSort.js` | `O(n)` | `O(n log n)` | `O(n log n)` | `O(n)` | Yes |
| `treeSort.js` | `O(n log n)` | `O(n log n)` | `O(n²)` | `O(n)` | Yes* |
| `cycleSort.js` | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | No |
| `pancakeSort.js` | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | No |
| `bitonicSort.js` | `O(log² n)` | `O(log² n)` | `O(log² n)` | `O(n)` | No |

\* Tree sort is stable when duplicate counts are stored on the node, as in this implementation. Bitonic sort requires a power-of-two length and is mainly interesting for parallel hardware.

## Non-comparison (integer) sorts

| File | Average | Space | Stable | Constraint |
| --- | --- | --- | --- | --- |
| `countingSort.js` | `O(n + k)` | `O(k)` | Yes | Small integer range `k`. |
| `pigeonholeSort.js` | `O(n + k)` | `O(k)` | Yes | Integers in a small range. |
| `bucketSort.js` | `O(n + k)` | `O(n + k)` | Yes* | Numeric values; worst case `O(n²)`. |
| `radixSort.js` | `O(d(n + b))` | `O(n + b)` | Yes | Non-negative integers (this version handles negatives by splitting). |

\* Bucket sort stability depends on the inner sort; this implementation uses insertion sort, so equal values keep their order. Non-comparison sorts beat `O(n log n)` only when the key range/digit count is small relative to `n`.

## Concepts to compare

- **Stable**: equal keys keep their original relative order (important for multi-key sorting).
- **In-place**: uses `O(1)` (or `O(log n)`) extra memory.
- **Adaptive**: gets faster on nearly sorted input (insertion, bubble, tim, gnome).
- **Divide and conquer**: merge sort, quick sort, tim sort.
- **Partitioning**: quick sort, cycle sort, pancake sort.
- **Heap property**: heap sort.
- **Digit/range distribution**: counting, radix, bucket, pigeonhole.

## Run

```bash
node src/sort/quickSort.js
node src/sort/radixSort.js
```

The functions are also easy to import into tests:

```js
const bubbleSort = require("./bubbleSort");
const { strictEqual } = require("assert");
strictEqual(bubbleSort([3, 1, 2]).join(","), "1,2,3");
```
