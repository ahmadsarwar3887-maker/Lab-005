# Insertion Sort

A C++ implementation of Insertion Sort that sorts an array of ages in ascending order.

## File
`Insertion_Sort.cpp`

## How It Works
- `insertionSort(arr, size)` builds the sorted portion one element at a time, like sorting playing cards in your hand.
- For each element `key = arr[i]` (starting at `i = 1`):
  1. Compare it with the elements to its left.
  2. Shift every larger element one position to the right.
  3. Insert `key` into the gap.
- `display()` prints the array.

## Demonstration in `main()`
Input array (ages): `25 18 30 12 21`

## Sample Output
```
Before: 25 18 30 12 21 
After:  12 18 21 25 30 
```

## Complexity
- Best case: O(n) (already sorted)
- Average/worst case: O(n²)
- Space: O(1); in-place and stable
- Efficient for small or nearly sorted arrays.

## Compile & Run
```bash
g++ Insertion_Sort.cpp -o insertion_sort
./insertion_sort
```
