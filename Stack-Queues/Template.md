## WHAT IS A STACK
> It is a linear data structure that follows LIFO (Last In First Out) order for it's operation. There are two types of stacks - Fixed Size & Dynamic Size. The fixed size stack can cause Overflow or Underflow issues. It is achieved using arrays. The dynamic size array is achieved using Linked list or ArrayList.

## REAL WORLD APPLICATION - STACK
> 1. Undo & Redo operation is achieved using stack. Save action is put on to the stack and redo is done by popping out the last entry from stack.
> 2. Function calls in Programming. A function call is pushed onto the stack and when the function finishes it is popped.
> 3. Expression Evaluation. Stacks are used to evaluate mathematical expressions and convert infix expressions into postfix or prefix expressions.

## QUESTIONS
| Question | Level |
|----------|-------|
| [Valid Parentheses (20)](https://leetcode.com/problems/valid-parentheses/description/) | Easy |
| [Infix to Postfix](https://www.geeksforgeeks.org/problems/infix-to-postfix-1587115620/1) | Medium |
| [Infix to Prefix](https://www.geeksforgeeks.org/problems/infix-to-prefix-notation/1) | Medium |
| [Next Greater Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1) | Medium |
| [Next Greater Element I (496)](https://leetcode.com/problems/next-greater-element-i/description/) | Medium |


## PATTERN 1 
> Min Stack
```java
// Approach 1: Stack<List<Integer, Integer>> where first value is the element and second value is the minimum element.

/* 
Approach 2: Modifying the value
minimum = Y, newMinimum = X
X < Y
X - Y < 0
2X - Y < X
> Z = 2X - Y | push(Z) and update minimum

minimum = X, newValue = Z (Z < X)
2X - Z = Y (previousMinimum)
> Condition: st.peek() < minimum
> originalValue = minimum | minimum = 2X - st.peek() | return originalValue
*/

```




## WHAT IS A QUEUE 
> Linked List data structure has a dynamic size. It can grow or shrink it's size as per requirement. Unlike Array which has a static size.

## REAL WORLD APPLICATION - QUEUE