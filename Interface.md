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
public class Gearbox {
    private boolean clutchIsIn;

    public void operateClutch
}
```