# Study Guide: Mastering C++ Pointers

## 1. Core Concepts
*   **Pointer:** A variable that stores the memory address of another variable.
*   **Address-of Operator (&):** Used to get the memory address of a variable.
*   **Dereference Operator (*):** Used to access the value stored at the address held by a pointer.
*   **Initialization:** Always initialize pointers to `nullptr` if they aren't immediately assigned a valid address.

## 2. Visual Mental Model: The Mailbox
Imagine a row of mailboxes. 
*   **The Address:** Each mailbox has a unique number (e.g., 101, 102). This is the **Pointer**.
*   **The Value:** Inside the mailbox is a letter. This is the **Data**.
*   **Dereferencing:** When you use the key (*) to open mailbox 101, you are accessing the data inside.

## 3. Practical Exercises

### Exercise 1: The Classic Swap
Write a function `void swap(int* a, int* b)` that uses pointers to exchange the values of two integers in the `main` function.

### Exercise 2: Array Navigator
Create an integer array of size 5. Use a pointer and a `for` loop to print every element of the array by incrementing the pointer (`ptr++`) rather than using array indexing (`arr[i]`).


