# Arrays

- Must be all the same types, unlike JS where you can have multiple types

## Declaring an array in Java:

```java
int[] myIntArray = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int[] mySecondIntArray = new int[5];
mySecondIntArray[0] = 10;
int[] myThirdIntArray = new int[10];
for(int i = 0; i < myThirdIntArray.length; i++){
    myThirdIntArray[i] = i * 10;
}
```
***
- What is happening in this:
  - Line 1: 
    - We defined an array that is called myVariable
    - We have told it that it is of type integer and we have assigned 10 elements to that array with the values of 1-10
  - Line 2:
    - Another way to initialize an array, in Line 3 it is an example of how you would add a value to that array
  - Line 4: 
    - Initializing an empty array that will store 10 elements in it
    - Line 5:
      - For loop to go through the array and assigning values to that array

## General Notes on Arrays in Java

- Arrays are objects
- Can be used as a static field, a local variable or a method parameter
- Dynamically allocated:
  - First you have to declare a variable of a desired array type
  - Second, you have to allocate the memory that will hold the array, using new and assign it to the array variable
- They have a fixed length, once the array has been created the size of that array can't be changed 
- It is very very fast to access any elements in the array in constant time
- An array can hold primitives or objects
