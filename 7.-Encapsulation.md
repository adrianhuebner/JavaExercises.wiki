# Encapsulation

- Fundamental object orientating concept
- Allows you to restrict access to certain to components in the objects that you are creating
  - Protect members of a class from external access in order to guard against unauthorized access
  - **NOT SECURITY**
- Stopping classes or code outside of the class that you are working on, from accessing the inner workings of a class
- Enables you to change things without breaking things elsewhere

**CODE EXAMPLE**
****

- With encapsulation we can make all these changes to EnhancedPlayer class, can create private fields and private functions that we don't want to be exposed to any other class, and we can change the names at any time in this code without affecting any other code, kind of like a black box

```java
public class Player {
    public String fullName;
    public int health;
    public String weapon;

    public void loseHealth(int damage){
        this.health = this.health - damage;
        if(this.health <= 0){
            System.out.println("Player Knocked Out");
            // reduce number of lives remaining for the player
        }
    }

    public int healthRemaining(){
        return this.health;
    }
}

public class EnhancedPlayer {
    private String name;
    private int hitPoints = 100;
    private String weapon;

    public EnhancedPlayer(String name, int health, String weapon) {
        this.name = name;
        if(health > 0 && health <= 100){
            this.hitPoints = health;
        }
        this.weapon = weapon;
    }

    public void loseHealth(int damage){
        this.hitPoints = this.hitPoints - damage;
        if(this.hitPoints <= 0){
            System.out.println("Player knocked out");
        }
    }

    public int getHealth() {
        return hitPoints;
    }
}
```