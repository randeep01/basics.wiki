STL List Functions with Code Snippets and Complexity Analysis
The STL list in C++ is a container that implements a doubly linked list. This provides efficient insertion and deletion operations at any position within the list. Here's a breakdown of common functions, code examples, and their time complexities:
Header: <list>
Initialization:

C++


#include <list>
std::list<int> myList = {1, 2, 3, 4, 5}; // Initialize with values
std::list<int> anotherList(10, 5); // Create a list with 10 elements, each initialized to 5


Element Access
front(): Returns a reference to the first element.
Time complexity: O(1)
C++
int first = myList.front(); 


back(): Returns a reference to the last element.
Time complexity: O(1)
C++
int last = myList.back();


Modifiers
push_front(element): Inserts an element at the beginning.
Time complexity: O(1)
C++
myList.push_front(0); 


push_back(element): Inserts an element at the end.
Time complexity: O(1)
C++
myList.push_back(6);


pop_front(): Removes the first element.
Time complexity: O(1)
C++
myList.pop_front();


pop_back(): Removes the last element.
Time complexity: O(1)
C++
myList.pop_back();


insert(iterator, element): Inserts an element before the specified position.
Time complexity: O(1) (for insertion), O(n) (for finding the position with an iterator in the worst case)
C++
std::list<int>::iterator it = myList.begin();
++it; // Move iterator to the second position
myList.insert(it, 10); 


erase(iterator): Removes the element at the specified position.
Time complexity: O(1) (for deletion), O(n) (for finding the position with an iterator in the worst case)
C++
it = myList.begin();
++it; // Move iterator to the second position
myList.erase(it);


clear(): Removes all elements.
Time complexity: O(n)
C++
myList.clear();


Capacity
empty(): Checks if the list is empty.
Time complexity: O(1)
C++
bool isEmpty = myList.empty(); 


size(): Returns the number of elements.
Time complexity: O(1)
C++
int size = myList.size();


Operations
sort(): Sorts the elements in ascending order.
Time complexity: O(n log n)
C++
myList.sort(); 


reverse(): Reverses the order of the elements.
Time complexity: O(n)
C++
myList.reverse();


merge(otherList): Merges two sorted lists into one sorted list.
Time complexity: O(n) (where n is the total number of elements in both lists)
C++
std::list<int> otherList = {7, 9, 11};
myList.sort();
otherList.sort();
myList.merge(otherList); 


remove(element): Removes all elements with the specified value.
Time complexity: O(n)
C++
myList.remove(3); 


unique(): Removes consecutive duplicate elements.
Time complexity: O(n)
C++
myList.unique();


Iterators
begin(): Returns an iterator to the beginning.
Time complexity: O(1)
end(): Returns an iterator to the end.
Time complexity: O(1)
Example using iterators:

C++


for (std::list<int>::iterator it = myList.begin(); it != myList.end(); ++it) {
    std::cout << *it << " ";
}


This covers the most frequently used functions for the STL list. Remember that the time complexities mentioned here are generally the average or amortized complexities.
If you have further questions or need more specific examples, feel free to ask!
