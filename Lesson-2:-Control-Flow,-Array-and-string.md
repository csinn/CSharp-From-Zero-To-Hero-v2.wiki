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

What does this code do? It might not be obvious at first, but it prints [prime numbers](https://www.khanacademy.org/math/pre-algebra/pre-algebra-factors-multiples/pre-algebra-prime-numbers/v/prime-numbers), but only the first 5 characters (if there are less than 5 characters, it adds padding on the right). We could be more specific- it also starts at 1 and the same pattern is repeated a given number of times n. What we did could be defined as an algorithm:

```
1. start at number = 1
2. does number divide from any other number?
----true - do nothing
----false - print
--------1. take the first 5 characters
--------2. pad right by 5(spaces until string size totals to at least 5 characters)
3. add +1 to number
4. is number >= n
----true - end
----false - go back to 2.    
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

A loop is something that is repeated multiple times. In programming, when we want to repeat the same block of code we will normally be using a kind of loop. The most common and basic kind of loop is a `for` loop.

Every loop has 2 parts:
```
1. Exit condition
2. Code to be repeated
```

For loop adds 2 more parts: the start and the change. A basic for loop looks like this:

```cs
for(int index = 0; index < timesToRepeat; index++)
{
    // Code to repeat.
}
```

This for loop starts at `0` (`int index = 0;`). Every iteration, it changes its value by `1` (`index++`) and due to an  increment of each iteration is `1`, it will repeat itself `timesToRepeat` times (`index < timesToReapeat`).

For example:

```cs
int timesToRepeat = 5;
for(int index = 1; index < timesToRepeat; index++)
{
    Console.WriteLine(index);
}
``` 

The loop starts at `1` and stops at `4` (because when index is 5, `5 < timesToRepeat = false` - so the loop stops). And on every iteration it prints the index:

```
0
1
2
3
4
```

Therefore, what happens in a loop can be summarized as:  
```
Start at some index  
REPEAT:  
    1) Can a loop continue?  
        - True - continue  
        - False - stop  
    2) Execute loop body  
    3) Increment loop index  
```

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

