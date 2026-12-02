# Program 3: Student Details using Classes and Objects

## Problem Statement

Create a Java class called Student with the USN, Name, Branch, Phone details as variables within it. Write a Java program to create N Student objects and print the USN, Name, Branch, and Phone of these objects with suitable headings.

## `Main.java`

```java
import java.util.Scanner;

class Student {
    String USN;
    String Name;
    String Branch;
    String Phone;

    Student(String USN, String Name, String Branch, String Phone) {
        this.USN = USN;
        this.Name = Name;
        this.Branch = Branch;
        this.Phone = Phone;
    }

    void display() {
        System.out.printf("%-15s %-20s %-15s %-15s%n", USN, Name, Branch, Phone);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of students: ");
        int n = sc.nextInt();
        sc.nextLine();

        Student[] students = new Student[n];

        for (int i = 0; i < n; i++) {
            System.out.println("\nEnter details of Student " + (i + 1));
            System.out.print("USN: ");
            String usn = sc.nextLine();
            System.out.print("Name: ");
            String name = sc.nextLine();
            System.out.print("Branch: ");
            String branch = sc.nextLine();
            System.out.print("Phone: ");
            String phone = sc.nextLine();
            students[i] = new Student(usn, name, branch, phone);
        }

        System.out.println("\n---------------------- STUDENT DETAILS ------------------------");
        System.out.printf("%-15s %-20s %-15s %-15s%n", "USN", "Name", "Branch", "Phone");
        System.out.println("---------------------------------------------------------------");

        for (int i = 0; i < n; i++) {
            students[i].display();
        }

        sc.close();
    }
}
```

## Compile and Run

```bash
javac Main.java
java Main
```
