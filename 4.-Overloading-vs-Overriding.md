# Method Overloading vs Method Overriding

## Method Overloading

- Providing two or more separate methods in a class with the same name but with different parameters
- Method return type may or may not be different and that allows us to reuse the same method name
- **Overloading** is very handy, it reduces duplicated code and we don't have to remember multiple method names
- Does not have anything to do with **polymorphism** but Java developers often refer to overloading as **Compile Time Polymorphism**
  - Compiler decided which method is going to be called based on the method name, return type and argument list
- Both **static** and **instance** methods can be overloaded
- Usually happens in a single class, but a method from parents class and then the subclass can have another overloaded version of the method
- Rules:
  - Methods must have the same method name
  - Methods must have different parameters
- If methods follow those rules, then they may or may not:
  - Have different return types
  - Have different access modifiers
  - Throw different checked or unchecked exceptions

## Method Overriding

- Defining a method in a child class that already exists in the parent class with the same signature(same name, same arguments)
- By extending parent class the child class gets all the methods defined in the parent class (those methods can be called derived methods)
- Method overriding is also known as **Runtime Polymorphism** and **Dynamic Method Dispatch**, because the method that is going to be called is decided at runtime by the JVM
- When doing this, it's recommended to put **@Override** immediately above the method definition
  - This is an annotation that the compiler reads and will then show us an error if we don't follow overriding rules currently
- Can't override static methods only instance methods
- Rules:
  - Must have the same name and same arguments
  - Return type can be a subclass of the return type in the parent class
  - It can't have a lower access modifier
    - For example, if the parent method is protected then using private in the child is not allowed but using public in the child would be allowed
- **Important Points**
  - Only inheritated methods can be overridden, methods can be overridden only in child classes
  - Constructors and private methods cannot be overridden
  - Methods that are final cannot be overridden
  - A subclass can use `super.methodName()` to call the superclass version of an overridden method

**OVERLOADING VS OVERRIDING EXAMPLE**
****
![Code image showing difference between overloading and overriding](https://www.programcreek.com/wp-content/uploads/2009/02/overloading-vs-overriding.png)

**OVERLOADING VS OVERRIDING RULES**
***
![Table comparing the rules of overloading and overriding](https://qph.fs.quoracdn.net/main-qimg-2dbff592e8f3698ebb6a59021a326961-c)