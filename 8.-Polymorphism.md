# Polymorphism

- Method or mechanism in object oriented programming that allows actions to act differently based on the actual object that the object is being performed on
- The ability of an object to take on many forms 
- Common usage:
  - When a parent class reference is used to refer to a child class object

**CODE EXAMPLE**
***

- Going to create the classes all within the main public class, another way of creating classes that aren't going to be reused
  - Only advantage to this, is it's really only useful to create classes, usually in the same Java source files if they are quite small and compact
  - If creating big classes and you have multiple classes in the same file it can be very confusing

```java
class Movie {
    private String name;

    public Movie(String name) {
        this.name = name;
    }

    public String plot(){
        return "No plot here";
    }

    public String getName() {
        return name;
    }
}

class Jaws extends Movie {

    public Jaws(){
        super("Jaws");
    }

    public String plot(){
        return "A shark eats a lot of people";
    }
}

class IndependenceDay extends Movie {

    public IndependenceDay() {
        super("Independence Day");
    }

    @Override
    public String plot() {
        return "Aliens attempt to take over planet earth";
    }
}

class MazeRunner extends Movie {

    public MazeRunner() {
        super("Maze Runner");
    }

    @Override
    public String plot() {
        return "Kids try and escape a maze";
    }
}

class StarWars extends Movie {

    public StarWars(String name) {
        super("Star Wars");
    }

    @Override
    public String plot() {
        return "Imperial Forces try to take over the universe";
    }
}

class Forgettable extends Movie {

    public Forgettable() {
        super ("Forgettable");
    }

    // No plot method
}

public class Main {

    public static void main(String[] args) {
	for(int i = 1; i < 11; i++){
           Movie movie = randomMovie();
           System.out.println("Movie #" + i +
                           " : " + movie.getName() + "\n" +
                           "Plot:" + movie.plot() + "\n");
        } 
    }

    public static Movie randomMovie() {
        int randomNumber = (int) (Math.random() * 5) + 1;
        System.out.println("Random number that was generated was: " + randomNumber);
        switch (randomNumber) {
           case 1:
             return new Jaws();
           case 2:
             return new IndependenceDay();
           case 3:
             return new MazeRunner();
           case 4:
             return new StarWars();
           case 5:
             return new Forgettable();
        }
        return null;
    }
}
```
- We are going to @Override the plot method from the parent class and change what the String says
- With the movie class Forgettable, the plot will return "No plot here"
- We have a base class of Movie, a field called name, a constructor that initializes the value of name, and a method called plot
  - We have 5 classes that extend or inherit from that movie class
    - They all initialize via the constructor, their own constructor, passing the parameter of the name of the particular movie
      - That gets saved in the base class
    - Four of the Five classes have their own plot method
- In that movie.plot() this is what is happening:
  - The variable that was created, that was returned from the random movie method
  - It's going down and looking into that object and seeing, has it got a plot method
    - Every class does but the last class
       - It's smart enough to go, I'm going to execute this method plot here in the Jaws class
       - When it hits the class Forgettable, there is no plot method there, so Java looks at that and sees that there is no Overridden plot method in there, and sees that it is extending from the Movie class, and in there is a plot method in Movie so it returns that