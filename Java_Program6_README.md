# Program 6: User-Defined Package

## Problem Statement

Develop a Java program to create a package named mypackage and import and implement it in a suitable class.

## `mypackage/Calculator.java`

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

## `MainProgram.java`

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

## Compile and Run

```bash
javac mypackage/Calculator.java MainProgram.java
java MainProgram
```
