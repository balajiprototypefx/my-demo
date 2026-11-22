# Program 1: Library Book Management

## Problem Statement

Develop a Program in C for the following:

a. Define a record (structure) titled `Book` with the following fields: Book_ID, Title, Author, Price, Availability Status (Available/Issued).

b. Dynamically allocate memory to store the details of N books, where N is entered by the user.

c. Implement the following functions:
   - `create()` – allocate memory and read the details of N books and store them in the allocated memory.
   - `display()` – display the details of all books available in the library.
   - `search()` – search for a book using Book ID and display the book details if found.
   - `issueBook()` – issue a book by updating its availability status and display an appropriate message.
   - `returnBook()` – return an issued book by updating its availability status and display an appropriate message.

d. Build a menu-driven interface with the following options: Add Book Records, Display Book Records, Search Book by Book ID, Issue a Book, Return a Book, Exit.

## Program

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
struct Book
{
    int id;
    char title[30];
    char author[30];
    float price;
    char status[10];
};
struct Book *b;
int n = 0;
/* Create Book Records */
void create()
{
    printf("Enter number of books: ");
    scanf("%d", &n);
    b = (struct Book *)malloc(n * sizeof(struct Book));
    for (int i = 0; i < n; i++)
    {
        printf("\nEnter Book %d Details\n", i + 1);
        printf("Book ID: ");
        scanf("%d", &b[i].id);
        printf("Title: ");
        scanf(" %[^\n]", b[i].title);
        printf("Author: ");
        scanf(" %[^\n]", b[i].author);
        printf("Price: ");
        scanf("%f", &b[i].price);
        strcpy(b[i].status, "Available");
    }
}
/* Display Only Available Books */
void display()
{
    int found = 0;
    printf("\nAvailable Books:\n");
    printf("ID\tTitle\t\tAuthor\t\tPrice\tStatus\n");
    for (int i = 0; i < n; i++)
    {
        if (strcmp(b[i].status, "Available") == 0)
        {
            printf("%d\t%s\t\t%s\t\t%.2f\t%s\n",
                   b[i].id,
                   b[i].title,
                   b[i].author,
                   b[i].price,
                   b[i].status);
            found = 1;
        }
    }
    if (!found)
        printf("No books are available.\n");
}
/* Search Book */
void search()
{
    int id, found = 0;
    printf("Enter Book ID: ");
    scanf("%d", &id);
    for (int i = 0; i < n; i++)
    {
        if (b[i].id == id)
        {
            printf("\n Book Found!\n");
            printf("ID: %d\n", b[i].id);
            printf("Title: %s\n", b[i].title);
            printf("Author: %s\n", b[i].author);
            printf("Price: %.2f\n", b[i].price);
            printf("Status: %s\n", b[i].status);
            found = 1;
            break;
        }
    }
    if (!found)
        printf("Book not found!\n");
}
/* Issue Book */
void issueBook()
{
    int id;
    printf("Enter Book ID: ");
    scanf("%d", &id);
    for (int i = 0; i < n; i++)
    {
        if (b[i].id == id)
        {
            if (strcmp(b[i].status, "Available") == 0)
            {
                strcpy(b[i].status, "Issued");
                printf("Book issued successfully.\n");
            }
            else
            {
                printf("Book is already issued.\n");
            }
            return;
        }
    }
    printf("Book not found!\n");
}
/* Return Book */
void returnBook()
{
    int id;
    printf("Enter Book ID: ");
    scanf("%d", &id);
    for (int i = 0; i < n; i++)
    {
        if (b[i].id == id)
        {
            if (strcmp(b[i].status, "Issued") == 0)
            {
                strcpy(b[i].status, "Available");
                printf("Book returned successfully.\n");
            }
            else
            {
                printf("Book is already available.\n");
            }
            return;
        }
    }
    printf("Book not found!\n");
}
int main()
{
    int choice;
    do
    {
        printf("\n\n===== LIBRARY MENU =====\n");
        printf("1. Add Book Records\n");
        printf("2. Display Available Books\n");
        printf("3. Search Book by ID\n");
        printf("4. Issue a Book\n");
        printf("5. Return a Book\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);
        switch (choice)
        {
            case 1:
                create();
                break;
            case 2:
                display();
                break;
            case 3:
                search();
                break;
            case 4:
                issueBook();
                break;
            case 5:
                returnBook();
                break;
            case 6:
                free(b);
                printf("Program exited successfully.\n");
                break;
            default:
                printf("Invalid choice!\n");
        }
    } while (choice != 6);
    return 0;
}
```

## Compile and Run

```bash
gcc program.c -o program
./program
```
