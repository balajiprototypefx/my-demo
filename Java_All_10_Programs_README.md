# Object Oriented Programming with Java Lab (1BCS302)

Programs 1 to 10.

## Contents

1. [Matrix Addition](#program-1-matrix-addition)
2. [Stack Operations](#program-2-stack-operations-using-a-user-defined-stack-class)
3. [Student Details](#program-3-student-details-using-classes-and-objects)
4. [Polymorphism](#program-4-polymorphism-using-shape-circle-triangle-and-square)
5. [Resizable Interface](#program-5-resizable-interface)
6. [User-Defined Package](#program-6-user-defined-package)
7. [Custom Exception](#program-7-user-defined-exception-for-division-by-zero)
8. [Multithreading](#program-8-multithreading-using-mythread-class)
9. [Enumeration](#program-9-enumeration-using-department)
10. [Wrapper Classes and Autoboxing](#program-10-wrapper-classes-autoboxing-and-unboxing)

---

## Program 1: Matrix Addition

### Problem Statement

Develop a Java program to add TWO matrices of suitable order N.

### `Main.java`

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the order of the matrices (N): ");
        int n = sc.nextInt();

        int[][] A = new int[n][n];
        int[][] B = new int[n][n];
        int[][] C = new int[n][n];

        System.out.println("Enter elements of Matrix A:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                A[i][j] = sc.nextInt();
            }
        }

        System.out.println("Enter elements of Matrix B:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                B[i][j] = sc.nextInt();
            }
        }

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                C[i][j] = A[i][j] + B[i][j];
            }
        }

        System.out.println("Sum of the two matrices:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(C[i][j] + " ");
            }
            System.out.println();
        }

        sc.close();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 2: Stack Operations using a User-Defined Stack Class

### Problem Statement

Develop a stack class to hold a maximum of 10 integers with suitable methods. Develop a Java main method to illustrate Stack operations.

### `Main.java`

```java
import java.util.Scanner;

class Stack {
    private int[] stack = new int[10];
    private int top = -1;

    void push(int value) {
        if (top == 9) {
            System.out.println("Stack Overflow!");
        } else {
            stack[++top] = value;
            System.out.println(value + " pushed into stack.");
        }
    }

    int pop() {
        if (top == -1) {
            System.out.println("Stack Underflow!");
            return -1;
        } else {
            return stack[top--];
        }
    }

    int peek() {
        if (top == -1) {
            System.out.println("Stack is empty!");
            return -1;
        } else {
            return stack[top];
        }
    }

    void display() {
        if (top == -1) {
            System.out.println("Stack is empty!");
        } else {
            System.out.println("Stack elements:");
            for (int i = top; i >= 0; i--) {
                System.out.println(stack[i]);
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Stack s = new Stack();
        int choice, value;

        do {
            System.out.println("\n--- STACK MENU ---");
            System.out.println("1. Push");
            System.out.println("2. Pop");
            System.out.println("3. Peek");
            System.out.println("4. Display");
            System.out.println("5. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter value to push: ");
                    value = sc.nextInt();
                    s.push(value);
                    break;
                case 2:
                    value = s.pop();
                    if (value != -1)
                        System.out.println("Popped element: " + value);
                    break;
                case 3:
                    value = s.peek();
                    if (value != -1)
                        System.out.println("Top element: " + value);
                    break;
                case 4:
                    s.display();
                    break;
                case 5:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice!");
            }
        } while (choice != 5);

        sc.close();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 3: Student Details using Classes and Objects

### Problem Statement

Create a Java class called Student with the USN, Name, Branch, Phone details as variables within it. Write a Java program to create N Student objects and print the USN, Name, Branch, and Phone of these objects with suitable headings.

### `Main.java`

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

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 4: Polymorphism using Shape, Circle, Triangle and Square

### Problem Statement

Develop a Java program to create a class named Shape. Create three sub classes, namely: Circle, Triangle and Square. Each class has two member functions named draw and erase. Demonstrate the concepts of polymorphism by developing appropriate methods, defining member data, and implementing the main program.

### `Main.java`

```java
class Shape {
    void draw() {
        System.out.println("Drawing a shape");
    }

    void erase() {
        System.out.println("Erasing a shape");
    }
}

class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a Circle");
    }

    @Override
    void erase() {
        System.out.println("Erasing a Circle");
    }
}

class Triangle extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a Triangle");
    }

    @Override
    void erase() {
        System.out.println("Erasing a Triangle");
    }
}

class Square extends Shape {
    @Override
    void draw() {
        System.out.println("Drawing a Square");
    }

    @Override
    void erase() {
        System.out.println("Erasing a Square");
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s;

        s = new Circle();
        s.draw();
        s.erase();

        s = new Triangle();
        s.draw();
        s.erase();

        s = new Square();
        s.draw();
        s.erase();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 5: Resizable Interface

### Problem Statement

Develop a Java program to create an interface Resizable with methods resizeWidth(int width) and resizeHeight(int height) that allow an object to be resized. Create a class Rectangle that implements the Resizable interface and implements the resize methods.

### `Main.java`

```java
import java.util.Scanner;

interface Resizable {
    void resizeWidth(int width);
    void resizeHeight(int height);
}

class Rectangle implements Resizable {
    private int width;
    private int height;

    Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public void resizeWidth(int width) {
        this.width = width;
    }

    public void resizeHeight(int height) {
        this.height = height;
    }

    void display() {
        System.out.println("Width: " + width);
        System.out.println("Height: " + height);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner ip = new Scanner(System.in);

        System.out.print("Enter initial width: ");
        int width = ip.nextInt();
        System.out.print("Enter initial height: ");
        int height = ip.nextInt();

        Rectangle r = new Rectangle(width, height);
        System.out.println("Original Rectangle:");
        r.display();

        System.out.print("Enter new width: ");
        width = ip.nextInt();
        System.out.print("Enter new height: ");
        height = ip.nextInt();

        r.resizeWidth(width);
        r.resizeHeight(height);
        System.out.println("Resized Rectangle:");
        r.display();

        ip.close();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 6: User-Defined Package

### Problem Statement

Develop a Java program to create a package named mypackage and import and implement it in a suitable class.

### `mypackage/Calculator.java`

```java
package mypackage;

public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public double divide(int a, int b) {
        if (b != 0) {
            return (double) a / b;
        } else {
            System.out.println("Error: Division by zero!");
            return 0;
        }
    }
}
```

### `MainProgram.java`

```java
import java.util.Scanner;
import mypackage.Calculator;

public class MainProgram {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first number: ");
        int a = sc.nextInt();
        System.out.print("Enter second number: ");
        int b = sc.nextInt();

        Calculator calc = new Calculator();
        System.out.println("Add: " + calc.add(a, b));
        System.out.println("Sub: " + calc.subtract(a, b));
        System.out.println("Multi: " + calc.multiply(a, b));
        System.out.println("Divi: " + calc.divide(a, b));

        sc.close();
    }
}
```

### Compile and Run

```bash
javac mypackage/Calculator.java MainProgram.java
java MainProgram
```

---

## Program 7: User-Defined Exception for Division by Zero

### Problem Statement

Develop a Java program to raise a custom exception (user-defined exception) for DivisionByZero using try, catch, throw and finally.

### `Main.java`

```java
import java.util.Scanner;

class DivisionByZeroException extends Exception {
    public DivisionByZeroException(String message) {
        super(message);
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter numerator: ");
        int a = sc.nextInt();
        System.out.print("Enter denominator: ");
        int b = sc.nextInt();

        try {
            if (b == 0) {
                throw new DivisionByZeroException("Division by zero is not allowed!");
            }
            double result = (double) a / b;
            System.out.println("Result: " + result);
        } catch (DivisionByZeroException e) {
            System.out.println("Exception caught: " + e.getMessage());
        } finally {
            System.out.println("Finally block executed.");
            sc.close();
        }
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 8: Multithreading using MyThread Class

### Problem Statement

Develop a program to create a class MyThread with a class constructor, call the base class constructor, using super and start the thread. The run method of the class starts after this. It can be observed that both main thread and created child thread are executed concurrently.

### `Main.java`

```java
import java.util.Scanner;

class MyThread extends Thread {
    MyThread(String name) {
        super(name);
    }

    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Child Thread: " + i + " - " + Thread.currentThread().getName());
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(e);
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter thread name: ");
        String name = sc.nextLine();
        System.out.print("Enter number of times to print: ");
        int n = sc.nextInt();

        MyThread t = new MyThread(name);
        t.start();

        for (int i = 1; i <= n; i++) {
            System.out.println("Main Thread: " + i + " - " + Thread.currentThread().getName());
            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {
                System.out.println(e);
            }
        }

        sc.close();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 9: Enumeration using Department

### Problem Statement

Develop a Java program using an enumeration called Department containing CSE, ISE, ECE, and MECH. Accept a department name as input and display the selected department using valueOf().

### `Main.java`

```java
import java.util.Scanner;

enum Department {
    CSE, ISE, ECE, MECH
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter student name: ");
        String name = sc.nextLine();
        System.out.print("Enter roll number: ");
        int rollNo = sc.nextInt();
        System.out.print("Enter department: ");
        String dept = sc.next();

        try {
            Department d = Department.valueOf(dept);
            System.out.println("\nStudent Details");
            System.out.println("Name: " + name);
            System.out.println("Roll Number: " + rollNo);
            System.out.println("Department: " + d);
        } catch (IllegalArgumentException e) {
            System.out.println("Invalid department!");
        } finally {
            sc.close();
        }
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```

---

## Program 10: Wrapper Classes, Autoboxing and Unboxing

### Problem Statement

Develop a Java program to read the marks of three subjects as strings, convert them into wrapper objects, calculate the total and average using autoboxing/unboxing and display the result.

### `Main.java`

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter Student Name: ");
        String name = sc.nextLine();
        System.out.print("Enter Roll Number: ");
        int rollNo = sc.nextInt();
        System.out.print("Enter Subject 1: ");
        String s1 = sc.next();
        System.out.print("Enter Subject 2: ");
        String s2 = sc.next();
        System.out.print("Enter Subject 3: ");
        String s3 = sc.next();

        try {
            Integer m1 = Integer.valueOf(s1);
            Integer m2 = Integer.valueOf(s2);
            Integer m3 = Integer.valueOf(s3);

            int total = m1 + m2 + m3;
            Double average = total / 3.0;

            System.out.println("\nStudent Details");
            System.out.println("Name: " + name);
            System.out.println("Roll Number: " + rollNo);
            System.out.println("Total Marks: " + total);
            System.out.println("Average Marks: " + average);

            if (m1 >= 35 && m2 >= 35 && m3 >= 35) {
                System.out.println("Result: PASS");
            } else {
                System.out.println("Result: FAIL");
            }
        } catch (NumberFormatException e) {
            System.out.println("Enter numbers only.");
        }

        sc.close();
    }
}
```

### Compile and Run

```bash
javac Main.java
java Main
```
