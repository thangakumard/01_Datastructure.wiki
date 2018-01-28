Java Stack is a legacy Collection class. It extends Vector class with five operations to support LIFO (Last In First Out). It is available in Collection API since Java 1.0.

### Avoid this collection. 

Stack is deprecated. It still exists in the Java libraries for compatibility. When I looked for a Stack collection, it appeared in Eclipse.
### However:
This is not the best stack-like collection. The ArrayDeque and the Deque interface are faster and newer.

Refer : [ArrayDeque](https://www.dotnetperls.com/arraydeque-java)

### Namespace : `java.util.Stack;`
### Declaration
`Stack<Integer> stack = new Stack<>();`

`Stack<String> stack = new Stack<>();`


# Stack Methods
### boolean empty()
Tests if this stack is empty. Returns true if the stack is empty, and returns false if the stack contains elements.

### Object peek( )
Returns the element on the top of the stack, but does not remove it.

### Object pop( )
Returns the element on the top of the stack, removing it in the process.

### Object push(Object element)
Pushes the element onto the stack. Element is also returned.

### int search(Object element)
Searches for element in the stack. If found, its offset from the top of the stack is returned. Otherwise, .1 is returned.

Reference : [Tutorials Point](https://www.tutorialspoint.com/java/java_stack_class.htm)
