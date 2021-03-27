We already know that when a program is executed, it goes line-by-line through all the code you have written. However, sometimes you might want to control the flow of an application to either: skip a few lines, repeat them or exit. Controlling the flow of code will be the focus of our lesson.

Another part of the lesson will be about an array or how to store many things in a single variable and basic string operations.

## Control Flow

Let's say we have a function:

```cs
static void Run()
{
    Console.WriteLine("one  ");
    Console.WriteLine("three");
    Console.WriteLine("five ");
    Console.WriteLine("seven");
    Console.WriteLine("eleve");
    Console.WriteLine("thirt");
    Console.WriteLine("seven");
    // repeat n times
}
```

What does this code do? It might not be obvious at first, but it prints [prime numbers](https://www.khanacademy.org/math/pre-algebra/pre-algebra-factors-multiples/pre-algebra-prime-numbers/v/prime-numbers), but only first 5 characters. We could be more specific- it also starts at 1 and the same pattern is repeated a given number of times n. What we did could be defined as an algorithm:

```
1. start at number = 1
2. does number divide from any other number?
----true - do nothing
----false - print
--------1. take first 5 characters
--------2. pad right side by 5(spaces until string size totals to at least 5 characters)
3. add +1 to number
4. is number >= n
----true - end
----false - go back to start       
```

Without control flow, implementing such code is impossible. Let's make it possible!

### If-else

The most basic control statement is an `if` statement. The syntax is as follows:

```cs
if(logical expression)
{
    // then do something here.
}
```

`Logical expression` is an expression that evaluates to `true` or `false`. A result of such an expression is of `bool` type.

We get logical expression when we compare something: `>`, `<`, `==`, `>=`, `<=`, `!=`. Please don't confuse `=` and `==`. `=` - is assignment operator, `==` is equality (comparison) operator. One sets the value, the other checks if the values are euqal.

For example:

```
int age = 12;
if(age > 18)
{
    Console.WriteLine("Driving");
}
```

This block of code will do nothing because the age is under 18.

Let's update our example:

```cs
int age = 12;
bool isAdult = age > 18;
if(isAdult)
{
    Console.WriteLine("Driving");
}
```

This code does the exact same thing but reads a little bit better. Through code, we explained what does `age > 18` logically mean- it means whether a person `isAdult`. The code then reads easily, almost like natural English.

If statements can be chained multiple times. This is done through an `else if(logical expression)` and `else` statements. For example:

```cs
int age = 12;
bool isAdult = age > 18;
if(isAdult)
{
    Console.WriteLine("Driving");
}
else
{
    Console.WriteLine("Walking");
}
``` 

This will print `Walking` to the console.

Logical expressions support algebra, just like normal numbers. But the algebra of boolean expressions follows slightly different rules. We can:

```
!- invert
&& - and
|| - or/either
```

For example:

```
int age = 21;
bool hasACar = true;
bool isUnderaged = age <= 18;
bool hasMoney = true;
if(!isUnderaged  && hasACar)
{
    Console.WriteLine("Driving");
}
else
{
    Console.WriteLine("Walking");
}
```

This prints `Driving` to the console, because the requirement for that is being NOT being underaged and having a car. In other words `!false && true = true && true = true`.

Let's take another example: 

I can eat only if I have food or if money is enough to buy food.

```cs
bool haveFood = false;
decimal myMoney = 10m;
decimal neededMoneyToBuyFood = 5m;
bool enoughMoneyToBuyFood = myMoney  > neededMoneyToBuyFood ;
if(haveFood || enoughMoneyToBuyFood)
{
  Console.WriteLine("Eating");
}
```

This code will print `Eating` to the console because `false || true = true`.

Here is the full chart of boolean operations:

| Operator | Left operand | Right operand | Result | Comment             |
|----------|--------------|---------------|--------|---------------------|
| &&       | true         | true          | true   | both must be true   |
| &&       | true         | false         | false  |                     |
| &&       | false        | true          | false  |                     |
| &&       | false        | false         | false  |                     |
| \|\|     | true         | true          | true   | either must be true |
| \|\|     | true         | false         | true   |                     |
| \|\|     | false        | true          | true   |                     |
| \|\|     | false        | false         | false  |                     |
| !        | true         |               | false  | not                 |
| !        | false        |               | true   |                     |

### Does a number divide?

Let's go back to our problem. One of the steps of the algorithm requires checking whether a number can be divided from other numbers.
In most programming languages, this can be achieved with a `modulo operator`- `%`. Dividing a number using it will return only the remainder. For example: `4 % 2 = 0`, `4 % 3 = 1`, `1 % 2 = 1`.

We are very close to solving the key to our algorithm, determining whether a number is prime or not.

### For

A loop is something that is repeated multiple times. In programming, when we want to repeat the same block of code we will be normally using a kind of loop. 

### Foreach

### While

### Do...while

### Switch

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

