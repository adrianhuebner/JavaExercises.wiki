# Autoboxing and Unboxing

- We can't do an `ArrayList<int>` 
  - This will cause an error, which is type argument cannot be of primitive type
    - A primitive is not a class, as we actually need that, a class reference to use that to able to save something to an ArrayList
- If we had a list of integers, we can't save them to an ArrayList

## Autoboxing

Converting a primitive value into an object of corresponding wrapper class
  - Passed as a parameter to a method that expects an object of the corresponding wrapper class
  - Assigned to a variable of the corresponding wrapper class

**Wrapper in Java**
- A Wrapper class is a class whose object wraps or contains a primitive data type

**Code Example**

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args){
        ArrayList<Integer> intArrayList = new ArrayList<Integer>();
        for (int i = 0; i < 10; i++)
            intArrayList.add(Integer.valueOf(i));
    }
}
```

**Types of Wrappers**

![Wrapper Class for Autoboxing](https://contribute.geeksforgeeks.org/wp-content/uploads/Wrapper-Class.png)
