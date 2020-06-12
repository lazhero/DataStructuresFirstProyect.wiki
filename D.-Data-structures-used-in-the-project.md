## Linked Lists
Linked lists are data structures where each element (node) is a separate object and no necessarily adjacent in memory. The linked lists used in "Datos party" contain T type objects, that way these were generics. These nodes contain a data field reference to another node. This is how the nodes are linked. 

### Double Linked Lists
Most of the lists used were double linked lists, these are a variation of linked lists where each node has two references to other nodes instead of one.
The first is a link to the next node, like a simple list. The second
is the previous node. That way it's possible to move back and forward through the list.

These double linked lists were the pillars of this project, they were used in almost every situation in which storing information was necessary.

![](https://prepinsta.com/wp-content/uploads/elementor/thumbs/Introduction-to-Circular-Linked-Lists-onkiack0i5jb0qkns9ufgdrxhqpop7vkj5d6l630n4.png)

### Circular Lists
A circular list is a list in which every node has a successor and
the “last” element is succeeded by the “first” element.

A circular list is implemented in the board's logic to travel across every square in a loop.

***

## Matrix
A matrix can be thought of as a two-dimensional array or an array of arrays.

The matrix was implemented in minigames as tilemaps.

![](https://i.pinimg.com/originals/d1/bc/c3/d1bcc31daa4d09ca488af753b2c32dd8.jpg)

***

## Stack
A stack is an abstract data type that serves as a collection of elements, with two principal operations: pop and push. **Pop** which removes the element on the top of the stack, **push** add a new element on the top of the stack. Additionally, a **peek** operation may give access to the top without modifying the stack.

![](https://cdn.iconscout.com/icon/free/png-256/stack-overflow-2-569317.png)