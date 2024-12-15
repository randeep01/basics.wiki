= STL Vector Operations: Time and Space Complexity =

The **STL vector** is a dynamic array implementation in C++'s Standard Template Library (STL). Below is a list of operations along with their time and space complexities.

== 1. Initialization and Memory Management ==
* '''Default constructor''': `std::vector<int> v;`
  * Time: `O(1)`
  * Space: `O(1)` (only control block, no storage allocated yet)
* '''With size''': `std::vector<int> v(n);`
  * Time: `O(n)` (fills `n` elements with default values)
  * Space: `O(n)`
* '''With initializer list''': `std::vector<int> v = {1, 2, 3};`
  * Time: `O(n)`
  * Space: `O(n)`
* '''Copy constructor''': `std::vector<int> v2(v1);`
  * Time: `O(n)`
  * Space: `O(n)` (deep copy of elements)
* '''Move constructor''': `std::vector<int> v2(std::move(v1));`
  * Time: `O(1)`
  * Space: `O(1)` (ownership transferred without copying)
* '''Assignment operators''':
  * Copy assignment: `O(n)`
  * Move assignment: `O(1)`

== 2. Capacity ==
* '''`size()`''': Returns the number of elements.
  * Time: `O(1)`
  * Space: `O(1)`
* '''`capacity()`''': Returns allocated storage size (greater than or equal to `size()`).
  * Time: `O(1)`
  * Space: `O(1)`
* '''`resize(n)`''': Resizes the vector to hold `n` elements. Default or provided values are added if expanding.
  * Time: `O(n)` (new allocation and copying if expanding)
  * Space: `O(n)`
* '''`reserve(n)`''': Allocates capacity for at least `n` elements.
  * Time: `O(n)` (if reallocation occurs)
  * Space: `O(n)`
* '''`shrink_to_fit()`''': Reduces capacity to match the current size.
  * Time: `O(n)`
  * Space: `O(n)`

== 3. Element Access ==
* '''`operator[]` / `at()`''': Access elements by index.
  * Time: `O(1)`
  * Space: `O(1)`
* '''`front()` / `back()`''': Access first or last element.
  * Time: `O(1)`
  * Space: `O(1)`

== 4. Modifiers ==
* '''`push_back(value)`''': Adds an element to the end.
  * Time: `O(1)` (amortized); `O(n)` (if reallocation is needed)
  * Space: `O(n)`
* '''`pop_back()`''': Removes the last element.
  * Time: `O(1)`
  * Space: `O(1)`
* '''`insert(pos, value)`''': Inserts element(s) at `pos`.
  * Time: `O(n)` (shifting elements if needed)
  * Space: `O(n)`
* '''`emplace_back(args...)`''': Constructs and adds an element at the end.
  * Time: `O(1)` (amortized); `O(n)` (if reallocation is needed)
  * Space: `O(n)`
* '''`erase(pos)`''': Removes element(s) at `pos`.
  * Time: `O(n)` (shifting elements after `pos`)
  * Space: `O(1)`
* '''`clear()`''': Removes all elements.
  * Time: `O(n)`
  * Space: `O(1)` (size is reduced, but capacity remains)
* '''`swap(v)`''': Swaps the contents of two vectors.
  * Time: `O(1)`
  * Space: `O(1)`
* '''`assign(n, value)`''': Replaces the contents with `n` copies of `value`.
  * Time: `O(n)`
  * Space: `O(n)`

== 5. Iterators ==
* '''`begin()` / `end()`''': Returns iterators to the first and last element.
  * Time: `O(1)`
  * Space: `O(1)`
* '''`rbegin()` / `rend()`''': Returns reverse iterators.
  * Time: `O(1)`
  * Space: `O(1)`

== 6. Algorithms ==
* '''`sort(begin, end)`''': Sorts elements.
  * Time: `O(n log n)`
  * Space: `O(log n)` (for stack space in quicksort)
* '''`find(begin, end, value)`''': Finds an element.
  * Time: `O(n)`
  * Space: `O(1)`

== 7. Reallocation ==
If the size exceeds the capacity, a new block of memory is allocated with typically double the capacity.
* Time: `O(n)` (copying all elements)
* Space: `O(n)`

== Summary Table ==
{| class="wikitable"
|+ Common Cases
|-
! Operation !! Time Complexity !! Space Complexity
|-
| Access elements || `O(1)` || `O(1)`
|-
| Insert/remove (end) || `O(1)` amortized || `O(1)`
|-
| Insert/remove (mid) || `O(n)` || `O(n)`
|-
| Sort || `O(n log n)` || `O(log n)`
|-
| Resize || `O(n)` || `O(n)`
|}

`std::vector` is efficient for frequent additions/removals at the end and random access but less so for insertions/removals in the middle. Its dynamic resizing provides flexibility, but reallocation can be costly.







