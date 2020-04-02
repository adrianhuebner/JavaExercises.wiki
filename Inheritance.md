# Inheritance

- Objects can sometimes be very similar, there can be similar logic that both are using. Inheritance is a way to reuse common logic and extract that logic in a different class
  - You create a child class by deriving from another, parent, class
  - That child class reuses all the fields and methods from the parent class and can implement it's own as well

## **Example of what Inheritance would look like**

![Example of what Inheritance looks like in Java](https://media.geeksforgeeks.org/wp-content/uploads/inheritence1.png)

- While objects can share similar characteristics, they can also be different as well
- We can assign extra state, extra fields and extra behavior that are unique for the child class

## **Code written out to show Inheritance**

- This is the start to code, the parent class is Animal and it has a child class of Dog, you could have children classes for any type of creature that you wanted

- To get methods from Animals to Dog is using @Override, what it does is allows a child class to provide a specific implantation of a method that is already provided by one of its parent classes
  - Create a version of the same method that exists in the parent class but make it unique for child class
  - You will need to use super to call that method like: ```super.eat();``` if parent class had an eat method

- The child class can also serve as a parent class, like in the following example, there is a Dog class and from that dog class, you could have different classes that are for specific breeds of dogs

``` java
public class Animal {

  private String name;
  private int brain;
  private int body;
  private int size;
  private int weight;

  public Animal(String name, int brain, int body, int size, int weight) {
    this.name = name;
    this.brain = brain;
    this.body = body;
    this.size = size;
    this.weight = weight;
  }
  
  public String getName(){
    return name;
  }

  public int getBrain(){
    return brain;
  }

  public int getBody(){
    return body;
  }

  public int getSize(){
    return size;
  }

  public int getWeight(){
    return weight;
  }
}

public class Dog extends Animal {
  // by extending we are able to use the state of behavior from the Animal class

  private int eyes;
  private int legs;
  private int tail;
  private int teeth;
  private String coat;

  public Dog(String name, int size, int weight, int eyes, int legs, int tail, int teeth, String coat){
    super(name, 1, 1, size, weight);
    this.eyes = eyes;
    this.legs = legs;
    this.tail = tail;
    this.teeth = teeth;
    this.coat = coat;
      // super means is to call the constructor that is for the class that we're extending from
  }
}
```