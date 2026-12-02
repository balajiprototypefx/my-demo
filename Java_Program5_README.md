# Program 5: Resizable Interface

## Problem Statement

Develop a Java program to create an interface Resizable with methods resizeWidth(int width) and resizeHeight(int height) that allow an object to be resized. Create a class Rectangle that implements the Resizable interface and implements the resize methods.

## `Main.java`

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

## Compile and Run

```bash
javac Main.java
java Main
```
