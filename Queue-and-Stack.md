## Queue
A **queue** is a typical First In First Out Data Structure (FIFO) data structure. The Queue uses the following operations to add and remove elements:
* Enqueue -  insert operation which always adds the new element at the end of the queue
* Dequeue -  delete operation which always removes the first element from the queue

Using a queue may be a good choice when **processing the elements in order**.

### Queue Implementation
A queue can be implemented using a dynamic array and an index pointing to the head of the queue.

  Queue Implementation
  ```C#
  ```
However, it has the following drawback:
* Space is wasted with the movement of the start pointer
    * Unacceptable when we only have a space limitation
Above limitation can be solved by using the circular queue

### Circular Queue Implementation
The goal of using the circular queue is to reuse the wasted storage to overcome the previous queue implementation. This can be done by using a fixed-size array and two pointers to indicate the starting position and the ending position. 

  Circular Queue Implementation
  ```C#
  ```

## Credits
[Leetcode - Stack and Queue](https://leetcode.com/explore/learn/card/queue-stack/228/first-in-first-out-data-structure/)