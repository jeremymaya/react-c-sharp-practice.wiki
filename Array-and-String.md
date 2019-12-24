## Array and Dynamic Array
### Array
An array is a basic data structure with the following properties:
* Store a collection of elements sequentially
* Access elements randomly via index
* Can have one or more dimensions
* A fixed capacity
### Dynamic  Array
An array with a random access list data structure but with **variable size**. Most programming languages offer built-in dynamic array:
* Vector for C++
* ArrayList for Java
* List for C#
### 2D Array
A two-dimensional array also consists of a sequence of elements. But the elements can be laid out in a **rectangular grid** rather than a line.
* In Java and C#, the two-dimensional array is actually a one-dimensional array which contains M elements, each of which is an array of N integers

---

## String
A string is an array of **unicode characters** which means that a lot of array operations can be used with strings. However, we need to take consideration of the following:
* Compare Function
* Immutable vs. Mutable
* Time Complexity
### Compare Function
Java and C# do not support operator overloading, unlike C++.
* "==" operator CANNOT be used to compare two strings
* CompareTo() or Equals() methods are used instead
### Immutable vs. Mutable
**Immutable** means that the content of the string cannot be changed once it is initialized. A string is immutable for Java and C#, unlike C++.
### Time Complexity
Be aware of the time complexity of built-in and concatenation operations:
* If the length of the string is N, the time complexity of both finding operation and substring operation is O(N).
* The concatenation operation in languages which the string is immutable results O(n^2)
    * Operation works by first allocating enough space for the new string, copy the contents from the old string and append to the new string

---

### Credit
[Leetcode - Array and String](https://leetcode.com/explore/learn/card/array-and-string/201/introduction-to-array/)