# STL Vector Operations: Time and Space Complexity

The **STL vector** is a dynamic array implementation in C++'s Standard Template Library (STL). Below is a list of operations along with their time and space complexities.

---

## Initialization and Memory Management
- **Default constructor**: `std::vector<int> v;`
  - Time complexity: `O(1)`
  - Space complexity: `O(1)` (only control block, no storage allocated yet)
- **With size**: `std::vector<int> v(n);`
  - Time complexity: `O(n)` (fills `n` elements with default values)
  - Space complexity: `O(n)`
- **With initializer list**: `std::vector<int> v = {1, 2, 3};`
  - Time complexity: `O(n)`
  - Space complexity: `O(n)`
- **Copy constructor**: `std::vector<int> v2(v1);`
  - Time complexity: `O(n)`
  - Space complexity: `O(n)` (deep copy of elements)
- **Move constructor**: `std::vector<int> v2(std::move(v1));`
  - Time complexity: `O(1)`
  - Space complexity: `O(1)` (ownership transferred without copying)
- **Assignment operators**:
  - Copy assignment: `O(n)`
  - Move assignment: `O(1)`

---

## Capacity
- **`size()`**: Returns the number of elements.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`capacity()`**: Returns allocated storage size (greater than or equal to `size()`).
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`resize(n)`**: Resizes the vector to hold `n` elements. Default or provided values are added if expanding.
  - Time complexity: `O(n)` (new allocation and copying if expanding)
  - Space complexity: `O(n)`
- **`reserve(n)`**: Allocates capacity for at least `n` elements.
  - Time complexity: `O(n)` (if reallocation occurs)
  - Space complexity: `O(n)`
- **`shrink_to_fit()`**: Reduces capacity to match the current size.
  - Time complexity: `O(n)`
  - Space complexity: `O(n)`

---

## Element Access
- **`operator[]` / `at()`**: Access elements by index.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`front()` / `back()`**: Access the first or last element.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`

---

## Modifiers
- **`push_back(value)`**: Adds an element to the end.
  - Time complexity: `O(1)` (amortized); `O(n)` (if reallocation is needed)
  - Space complexity: `O(n)`
- **`pop_back()`**: Removes the last element.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`insert(pos, value)`**: Inserts element(s) at `pos`.
  - Time complexity: `O(n)` (shifting elements if needed)
  - Space complexity: `O(n)`
- **`emplace_back(args...)`**: Constructs and adds an element at the end.
  - Time complexity: `O(1)` (amortized); `O(n)` (if reallocation is needed)
  - Space complexity: `O(n)`
- **`erase(pos)`**: Removes element(s) at `pos`.
  - Time complexity: `O(n)` (shifting elements after `pos`)
  - Space complexity: `O(1)`
- **`clear()`**: Removes all elements.
  - Time complexity: `O(n)`
  - Space complexity: `O(1)` (size is reduced, but capacity remains)
- **`swap(v)`**: Swaps the contents of two vectors.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`assign(n, value)`**: Replaces the contents with `n` copies of `value`.
  - Time complexity: `O(n)`
  - Space complexity: `O(n)`

---

## Iterators
- **`begin()` / `end()`**: Returns iterators to the first and last element.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`
- **`rbegin()` / `rend()`**: Returns reverse iterators.
  - Time complexity: `O(1)`
  - Space complexity: `O(1)`

---

## Algorithms
- **`sort(begin, end)`**: Sorts elements.
  - Time complexity: `O(n log n)`
  - Space complexity: `O(log n)` (for stack space in quicksort)
- **`find(begin, end, value)`**: Finds an element.
  - Time complexity: `O(n)`
  - Space complexity: `O(1)`

---

## Reallocation
If the size exceeds the capacity, a new block of memory is allocated with typically double the capacity.
- Time complexity: `O(n)` (copying all elements)
- Space complexity: `O(n)`

---

## Summary Table

| **Operation**         | **Time Complexity** | **Space Complexity** |
|------------------------|---------------------|-----------------------|
| Access elements        | `O(1)`             | `O(1)`               |
| Insert/remove (end)    | `O(1)` amortized   | `O(1)`               |
| Insert/remove (mid)    | `O(n)`             | `O(n)`               |
| Sort                   | `O(n log n)`       | `O(log n)`           |
| Resize                 | `O(n)`             | `O(n)`               |

---

**Note**: `std::vector` is efficient for frequent additions/removals at the end and random access but less so for insertions/removals in the middle. Its dynamic resizing provides flexibility, but reallocation can be costly.
