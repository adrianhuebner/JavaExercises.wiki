# this vs super

- **this** and **super** are two special keywords in Java

## super and this

- **super** used to access the parent class variables and methods
- **this** used to call the current class variables and methods, this is required when we have a parameter with the same name as an instance variable(field)
- We can use both of them anywhere in a class, except static areas, any attempt to do so will lead to compile-time errors

### this

- commonly used with constructors and setters, optionally in getters

### super

- commonly used with **method overriding**
  - when we call a method with the same name from the parent class
- without the keyword **super** it would be a recursive call, meaning that the method would keep calling itself forever or until all of the memory is used

## this() vs super() call

- **this()** is used to call a constructor from another overloaded constructor in the same class
  - can only be used in a constructor
  - it has to be the first statement in a constructor
  - used with **constructor chaining:** when one constructor calls another constructor
  - helps to reduce duplicated code
- **super()** only way to call a parent constructor
  - Java Compiler puts a default **super()** if it isn't added, and it is always the no-args **super** which is inserted by compiler(constructor without arguments)
  - first statement in each constructor
  - even abstract classes have constructors, although you can never instantiate an abstract class using a new keyword
  - an abstract class is still a **super** class, so its constructors run when someone makes an instance of a concrete subclass

**NOTE**
***
A constructor can have a call to **super()** or **this()** but never both

**CODE EXAMPLE CONSTRUCTOR CHAINING**
***
``` java
class Rectangle {
  private int x;
  private int y;
  private int width;
  private int height;

  // 1st constructor
  public Rectangle() {
    this(0,0) // calls 2nd constructor
  }

  // 2nd constructor
  public Rectangle(int width, int height) {
    this(0,0, width, height) // calls 3rd constructor
  }

  // 3rd constructor
  public Rectangle(int x, int y, int width, int height) {
    // initialize variables
    this.x = x;
    this.y = y;
    this.width = width;
    this.length = length;
  }
}
```

In this example we have three constructors
- The 1st constructor calls the 2nd, the 2nd constructor calls the 3rd constructor, and the 3rd constructor initializes the instance variables
- The 3rd constructor does all the work
- No matter what constructor we call, the variables will always be initialized in 3rd constructor
- This is known as **constructor chaining**, the last constructor has the "responsibility" to initialize the variables

**CODE EXAMPLE USING SUPER()**
***
```java
class Shape {
  private int x;
  private int y;

  public Shape(int x, int y){
    this.x = x;
    this.y = y;
  }
}

class Rectangle extends Shape {
  private int width;
  private int height;

  // 1st constructor
  public Rectangle(int x, int y){
    this(x, y, 0, 0); // calls 2nd constructor
  }

  // 2nd constructor
  public Rectangle(int x, int y, int width, int height){
    super(x, y); // calls constructor from parent (Shape)
    this.width = width;
    this.height = height;
  }
}
```
In this example there is a parent class Shape with x, y variables and a child class Rectangle that extends Shape with width, height variables
- In Rectangle, the 1st constructor we are calling the 2nd constructor
- The 2nd constructor calls the parent constructor with parameters x and y
- The parent constructor will initialize x and y variables while the 2nd Rectangle constructor will initialize the width and height variable