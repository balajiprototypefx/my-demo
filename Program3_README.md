# Program 3: Stack Operations using Array

## Problem Statement

Develop a menu-driven Program in C for the following operations on a STACK of Integers (array implementation with maximum size MAX > 15):

a. Push an element onto the stack.

b. Pop an element from the stack.

c. Demonstrate overflow and underflow situations on the stack.

d. Display the status of the stack at any given point of time.

e. Exit.

Support a structured program with appropriate functions for each of the above operations.

## Program

```c
#include <stdio.h>
#define MAX 16
int stack[MAX];
int top = -1;
// Function to push an element
void push()
{
    int element;
    if (top == MAX - 1)
    {
        printf("\nStack Overflow! Cannot push element.\n");
    }
    else
    {
        printf("\nEnter the element to push: ");
        scanf("%d", &element);
        top++;
        stack[top] = element;
        printf("%d pushed into the stack.\n", element);
    }
}
// Function to pop an element
void pop()
{
    if (top == -1)
    {
        printf("\nStack Underflow! Stack is empty.\n");
    }
    else
    {
        printf("\n%d popped from the stack.\n", stack[top]);
        top--;
    }
}
// Function to display the stack
void display()
{
    int i;
    if (top == -1)
    {
        printf("\nStack is empty.\n");
    }
    else
    {
        printf("\nStack elements are:\n");
        for (i = top; i >= 0; i--)
        {
            printf("%d\n", stack[i]);
        }
        printf("\nTop = %d\n", top);
    }
}
// Function to demonstrate overflow
void demonstrateOverflow()
{
    int i;
    printf("\nDemonstrating Stack Overflow...\n");
    for (i = top + 1; i < MAX + 2; i++)
    {
        if (top == MAX - 1)
        {
            printf("Stack Overflow! Stack is full.\n");
            break;
        }
        top++;
        stack[top] = i;
    }
}
// Function to demonstrate underflow
void demonstrateUnderflow()
{
    printf("\nDemonstrating Stack Underflow...\n");
    while (top != -1)
    {
        top--;
    }
    // Attempt to pop from empty stack
    pop();
}
int main()
{
    int choice;
    while (1)
    {
        printf("\n========== STACK MENU ==========\n");
        printf("1. Push an Element\n");
        printf("2. Pop an Element\n");
        printf("3. Demonstrate Overflow\n");
        printf("4. Demonstrate Underflow\n");
        printf("5. Display Stack\n");
        printf("6. Exit\n");
        printf("================================\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        switch (choice)
        {
            case 1:
                push();
                break;
            case 2:
                pop();
                break;
            case 3:
                demonstrateOverflow();
                break;
            case 4:
                demonstrateUnderflow();
                break;
            case 5:
                display();
                break;
            case 6:
                printf("\nExiting program...\n");
                return 0;
            default:
                printf("\nInvalid choice! Please try again.\n");
        }
    }
    return 0;
}
```

## Compile and Run

```bash
gcc program.c -o program
./program
```
