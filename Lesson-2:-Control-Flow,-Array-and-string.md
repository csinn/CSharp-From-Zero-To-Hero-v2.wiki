We already know that when a program is executed, it goes line-by-line through all the code you have written. However, sometimes you might want to control the flow of an application to either: skip a few lines, repeat them or exit. Controlling the flow of code will be the focus of our lesson.

Another part of the lesson will be about an array or how to store many things in a single variable and basic string operations.

## Control Flow

Let's say we have a function:

```cs
static void Run()
{
    Console.WriteLine(1);
    Console.WriteLine(3);
    Console.WriteLine(5);
    Console.WriteLine(7);
    Console.WriteLine(11);
    Console.WriteLine(13);
    Console.WriteLine(17);
}
```

What does this code do? It might not be obvious at first, but it prints [prime numbers](https://www.khanacademy.org/math/pre-algebra/pre-algebra-factors-multiples/pre-algebra-prime-numbers/v/prime-numbers). We could be more specific- it also starts at 1 and goes up to 13. What we did could be defined as an algorithm:

```
1. start at number = 1
2. does number divide from any other number?
----true - skip
----false - print it to console
3. add +1 to number
4. is number > 17
----true - end
----false - go back to start       
```

### If-else

### Switch

### For

### Foreach

### While

### Do...while

___

## Array

### New

### Expanding and Shrinking

### Slicing

___

## String operations

### Comparing strings

### Concatinating a Long string Dynamically

### Array To string

### Is Not Empty or Null string

___

## Homework

Create a method for each operation:
- Sort an array
- Add element at the start of an array
- Add element at the end of an array
- Add element at any position of an array
- Remove element at the start of an array
- Remove element at the end of an array
- Remove element at a given index of an array
- Login: takes username and password. If they match a hidden username and password- a message "Logged in!" is printed. Username capitalization does not matter, password capitalization must match.

## Did you understand the topic?

