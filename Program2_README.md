# Program 2: Sparse Matrix Operations (Addition and Transpose)

## Problem Statement

Develop a C program for processing sparse matrices using an appropriate data structure. The program shall accept suitable sparse matrix data, use an appropriate representation, and perform operations such as addition and transpose. Demonstrate the correctness of the solution using suitable test cases.

## Program

```c
#include <stdio.h>
#define MAX 100
// Structure for storing sparse matrix elements
struct Sparse
{
    int row;
    int col;
    int value;
};
// Function to read a sparse matrix
void readSparse(struct Sparse a[])
{
    int rows, cols, n;
    printf("Enter number of rows and columns: ");
    scanf("%d %d", &rows, &cols);
    printf("Enter number of non-zero elements: ");
    scanf("%d", &n);
    a[0].row = rows;
    a[0].col = cols;
    a[0].value = n;
    printf("Enter row, column and value of each non-zero element:\n");
    for (int i = 1;i <= n;i++)
    {
        scanf("%d %d %d",&a[i].row, &a[i].col, &a[i].value);
    }
}
// Function to display sparse matrix in 3-tuple form
void displaySparse(struct Sparse a[])
{
    int n = a[0].value;
    printf("\nRow\tColumn\tValue\n");
    for (int i = 0;i <= n;i++)
    {
        printf("%d\t%d\t%d\n",a[i].row, a[i].col, a[i].value);
    }
}
// Function to add two sparse matrices
void addSparse(struct Sparse a[], struct Sparse b[], struct Sparse c[])
{
    int i = 1, j = 1, k = 1;
    // Check whether dimensions are same
    if (a[0].row != b[0].row || a[0].col != b[0].col)
    {
        printf("\nMatrix addition is not possible.\n");
        c[0].value = 0;
        return;
    }
    c[0].row = a[0].row;
    c[0].col = a[0].col;
    while (i <= a[0].value && j <= b[0].value)
    {
        if (a[i].row < b[j].row ||(a[i].row == b[j].row &&a[i].col < b[j].col))
        {
            c[k++] = a[i++];
        }
        else if (b[j].row < a[i].row || (a[i].row == b[j].row && b[j].col < a[i].col))
        {
            c[k++] = b[j++];
        }
        else
        {
            // Same row and column
            int sum = a[i].value + b[j].value;
            if (sum != 0)
            {
                c[k].row = a[i].row;
                c[k].col = a[i].col;
                c[k].value = sum;
                k++;
            }
            i++;
            j++;
        }
    }
    // Copy remaining elements of A
    while (i <= a[0].value)
    {
        c[k++] = a[i++];
    }
    // Copy remaining elements of B
    while (j <= b[0].value)
    {
        c[k++] = b[j++];
    }
    c[0].value = k - 1;
}
// Function to find transpose
void transpose(struct Sparse a[], struct Sparse t[])
{
    int k = 1;
    t[0].row = a[0].col;
    t[0].col = a[0].row;
    t[0].value = a[0].value;
    // Traverse columns
    for (int col = 0;col < a[0].col;col++)
    {
        for (int i = 1;i <= a[0].value;i++)
        {
            if (a[i].col == col)
            {
                t[k].row = a[i].col;
                t[k].col = a[i].row;
                t[k].value = a[i].value;
                k++;
            }
        }
    }
}
int main()
{
    struct Sparse A[MAX], B[MAX], C[MAX], T[MAX];
    printf("Enter details of Matrix A\n");
    readSparse(A);
    printf("\nEnter details of Matrix B\n");
    readSparse(B);
    // Display Matrix A
    printf("\nSparse Matrix A:\n");
    displaySparse(A);
    // Display Matrix B
    printf("\nSparse Matrix B:\n");
    displaySparse(B);
    // Addition
    addSparse(A, B, C);
    printf("\nAddition of A and B:\n");
    displaySparse(C);
    // Transpose of A
    transpose(A, T);
    printf("\nTranspose of Matrix A:\n");
    displaySparse(T);
    return 0;
}
```

## Compile and Run

```bash
gcc program.c -o program
./program
```
