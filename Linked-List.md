## Singly Linked List
A **linked list** is a linear data structure that links separate elements by the reference field.

### Structure
A node in a singly linked list has the value field, and a "next" reference field to link nodes sequentially.

Each node in a singly-linked list contains not only the value but also a reference field to link to the next node
Unlike the array, we are not able to access a random element in a singly-linked list in constant time

### Operations
#### Add
Unlike an array, we don’t need to move all elements past the inserted element. Therefore, you can insert a new node into a linked list in O(1) time complexity, which is very efficient.
#### Delete
the time complexity of deleting a node will be O(N)
The space complexity is O(1) because we only need constant space to store our pointers.

#### Two Pointer Technique
Given a linked list, determine if it has a cycle in it.
1. Always examine if the node is null before you call the next field.
  Getting the next node of a null node will cause the null-pointer error. For example, before we run fast = fast.next.next, we need to examine both fast and fast.next is not null.
2. Carefully define the end conditions of your loop.
  Run several examples to make sure your end conditions will not result in an endless loop. And you have to take our first tip into consideration when you define your end conditions.

the space complexity will be O(1)
the time complexity is O(N)

#### Reverse Linked List

Therefore, the time complexity is O(N), where N is the length of the linked list. We only use constant extra space so the space complexity is O(1).

## Doubly Linked List
The doubly linked list works in a similar way but has one more reference field which is known as the "prev" field.

We are not able to access a random position in constant time.  
We have to traverse from the head to get the i-th node we want.  
The time complexity in the worse case will be O(N), where N is the length of the linked list.

## Operations
### Add
### Delete


If you need to add or delete a node frequently, a linked list could be a good choice.

If you need to access an element by index often, an array might be a better choice than a linked list.

## Credit
[Leetcode - Linked List]()