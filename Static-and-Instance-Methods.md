# Static and Instance Methods

## Static Methods

- Declared using the **static** modifier
- Can't access instance methods and instance variables directly
- Usually used for operations that don't require data from an instance of the class
- Don't have access to **this**
- If you see a method that doesn't use instance variables in that method, it should be declared as a **static method**
- Main is a static method and it is called by the JVM when it starts an application

**STATIC METHODS EXAMPLE**
***
![Image of code for a static method](https://introcs.cs.princeton.edu/java/21function/images/function-scope.png)

## Instance Methods

- **Instance methods** belong to a specific instance of a class
- Have to instantiate the class first usually by using the **new** keyword
- Can access instance methods and instance variables directly
- Can also access static methods and static variables directly

**INSTANCE METHODS EXAMPLE**
***
![Instance code example](https://introcs.cs.princeton.edu/java/11cheatsheet/images/class.png) 

**CHOOSING BETWEEN STATIC AND INSTANCE**
***
![Flow chart for how to choose static or instance methods](https://www.cis.upenn.edu/~matuszek/cit591-2006/Images/method.gif)