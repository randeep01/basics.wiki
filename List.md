## STL `std::list` Functions with Code Snippets and Complexity Analysis

`std::list` is a doubly linked list in the C++ Standard Template Library (STL). Here's an overview of its functions:

---

### 1. Constructor Functions

- **Default constructor**: Constructs an empty list.
- **Parameterized constructors**: Constructs a list with specified elements or a copy of another list.

#### Example:
```cpp
#include <list>
#include <iostream>

int main() {
    std::list<int> defaultList; // Default constructor
    std::list<int> fillList(5, 10); // Fill constructor (5 elements, all 10)
    std::list<int> rangeList(fillList.begin(), fillList.end()); // Range constructor
    std::list<int> copyList(rangeList); // Copy constructor

    return 0;
}
```
- **Complexity**: 
  - Default constructor: **O(1)**
  - Fill/Range/Copy constructors: **O(n)**, where `n` is the number of elements.

---

### 2. Element Access

- **`front`**: Accesses the first element.
- **`back`**: Accesses the last element.

#### Example:
```cpp
std::list<int> myList = {1, 2, 3, 4};
std::cout << myList.front() << std::endl; // Output: 1
std::cout << myList.back() << std::endl;  // Output: 4
```
- **Complexity**: **O(1)**

---

### 3. Iterators

- **`begin`, `end`**: Return iterators to the beginning and end.
- **`rbegin`, `rend`**: Return reverse iterators.

#### Example:
```cpp
for (auto it = myList.begin(); it != myList.end(); ++it) {
    std::cout << *it << " ";
}
```
- **Complexity**: **O(1)**

---

### 4. Capacity

- **`empty`**: Checks if the list is empty.
- **`size`**: Returns the number of elements.
- **`max_size`**: Returns the maximum number of elements the list can hold.

#### Example:
```cpp
std::cout << (myList.empty() ? "Empty" : "Not empty") << std::endl;
std::cout << myList.size() << std::endl;
```
- **Complexity**: **O(1)**

---

### 5. Modifiers

- **`clear`**: Removes all elements.
- **`insert`**: Inserts elements.
- **`emplace`**: Constructs elements in-place.
- **`erase`**: Removes elements by iterator.
- **`push_front`, `push_back`**: Add elements to the front or back.
- **`pop_front`, `pop_back`**: Remove elements from the front or back.
- **`resize`**: Changes the size of the list.
- **`swap`**: Swaps the contents of two lists.

#### Example:
```cpp
myList.push_back(5);
myList.push_front(0);
myList.pop_back();
myList.pop_front();
```
- **Complexity**:
  - `clear`, `resize`, `swap`: **O(n)**
  - `insert`, `erase`: **O(1)** for single elements, **O(n)** for range.
  - `push_front`, `push_back`, `pop_front`, `pop_back`: **O(1)**

---

### 6. Operations

- **`merge`**: Merges two sorted lists.
- **`splice`**: Transfers elements from one list to another.
- **`remove`**: Removes elements with a specific value.
- **`remove_if`**: Removes elements satisfying a condition.
- **`reverse`**: Reverses the list.
- **`unique`**: Removes consecutive duplicates.
- **`sort`**: Sorts the list.

#### Example:
```cpp
myList.sort();
myList.reverse();
myList.remove(3);
myList.unique();
```
- **Complexity**:
  - `merge`, `sort`, `reverse`: **O(n log n)**
  - `remove`, `remove_if`, `unique`, `splice`: **O(n)**

---

### 7. Relational Operators

- **`==, !=, <, >, <=, >=`**: Compare two lists.

#### Example:
```cpp
std::list<int> list1 = {1, 2, 3};
std::list<int> list2 = {1, 2, 3};
std::cout << (list1 == list2) << std::endl; // Output: 1 (true)
```
- **Complexity**: **O(n)**

---

### Summary Table

| Functionality         | Example                          | Complexity |
|-----------------------|----------------------------------|------------|
| Constructor           | `std::list<int> l;`             | O(1)/O(n)  |
| Access                | `front`, `back`                | O(1)       |
| Capacity              | `empty`, `size`                | O(1)       |
| Modifiers             | `push_back`, `insert`, `clear` | O(1)/O(n)  |
| Operations            | `sort`, `reverse`, `unique`    | O(n log n)/O(n) |
| Iterators             | `begin`, `end`                 | O(1)       |
| Comparison Operators  | `==`, `<`                      | O(n)       |

---
