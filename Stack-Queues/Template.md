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
| [Next Greater Element II (496)](https://leetcode.com/problems/next-greater-element-ii/description/) | Medium |
| [Next Smaller Element](https://www.geeksforgeeks.org/problems/immediate-smaller-element1142/1) | Medium |

## PATTERN 1: MONOTONIC STACK
> 1. (Next Greater Element) In this approach we iterate the array from the right end and push them in a stack.
> 2. If an element is greater than the current peek of the stack, we perform pop operation until we find an element in stack which is greater than the current element.  
> 3. For each iteration, the pair (current element & next greater element) can be stored in a map or an array.

```java
class Solution{
    public static void main(String[] args){
        for(int index = arr.length-1;index>=0;index--){
            if(st.isEmpty()){
                st.push(arr[index]);
                map.put(arr[index], -1);
            }
            else{
                while(!st.isEmpty() && arr[index] >= st.peek()) st.pop();
                map.put(arr[index], st.isEmpty() ? -1 : st.peek());
                st.push(arr[index]);
            }
        }
    }
}
```

## PATTERN 2: MIN STACK
> Min Stack
```java
// Approach 1: Stack<List<Integer, Integer>> where first value is the element and second value is the minimum element.

// Approach 2: Modifying the value
class MinStack{
    int minimum = Integer.MAX_VALUE;
    Stack<Integer> st = new Stack<>();
    
    void push(int element){
        if(st.isEmpty()){
            st.push(element);
            minimum = element;
        }
        else{
            if(element < minimum){
                // modify the element
                /*
                    minimum = X and element = Y (Y < X)
                    > Y-X < 0
                    > 2Y-X < Y
                    > new minimum = Y and push Z (Z = 2Y-X)
                */
                st.push(2*element - minimum);

                // update the minimum
                minimum = element;
            }
            else st.push(element);
        }
    }

    int pop(){
        if(st.peek() < minimum){
            // top element is the previously pushed modified element Z and Z < Y (current minimum)
            // Y or current minimum is the original element which was less than previous minimum

            int originalElement = minimum;

            // extract previous minimum (X)
            // 2Y - Z : 2Y - (2Y - X)
            minimum = 2*minimum - st.peek();

            return originalElement;
        }

        return st.pop();
    }
}
```




## WHAT IS A QUEUE 
> Linked List data structure has a dynamic size. It can grow or shrink it's size as per requirement. Unlike Array which has a static size.

## REAL WORLD APPLICATION - QUEUE