# Interface

**Interface**, in Java terms, specifies methods that a particular class that implements the interface must implement.
- An interface is a sort of blueprint for for class, it tells it what it must do and not how.
- Collection of **abstract** methods
   - That means if there's no actual code for any of the methods, you only supply the actual method names and the parameters
   - The actual code still goes in the actual class that you're creating
- A class implements an interface, thereby inheriting the abstract methods of the interface.

## Standardizing

- The idea for an interface is to provide a common behavior that can be used by several classes by having them all implement the same interface.

### Code Example

``` java
// When creating interface, click create Class and then once to that pop-up change the kind from Class to Interface
// When you do interface, it is industry standard to start it with I

public interface ITelephone{
    void powerOn();
    void dial(int phoneNumber);
    void answer();
    boolean callPhone(int phoneNumber);
    boolean isRinging();
        // What we have said here for a class that is going to implement from this interface, these are the methods that need to be implemented.
        // You don't need to use public or private here because you are going to be doing that in the actual class
}

public class DeskPhone implements ITelephone {
     private int myNumber;
     private boolean isRinging;

     public DeskPhone(int muNumber){
          this.myNumber = myNumber;
     }

     @Override
     public void powerOn() {
    
     }


     @Override
     public void dial(int phoneNumber) {
    
     }


     @Override
     public void answer() {
    
     }


     @Override
     public void callPhone(int phoneNumber) {
         return false;
     }


     @Override
     public void isRinging() {
         return false;
     }
}

// In order to make the class happy we need to implement all of those methods from the interface
// From here this is where code would be created for all those override methods

public class Main{
    
    public static void main(String[] args){
         ITelephone adriansPhone;
         adriansPhone = new DeskPhone(1234567890);
         adriansPhone.powerOn();
         adriansPhone.callPhone(0987654321);
         adriansPhone.answer();
    }
}
```

### Other Notes

- An interface is a commitment, that the method's signatures and that those variables in the interface constants if you defined any will not change
- Interfaces can be created and use it, and provided the interface is stuck to, the code isn't going to change