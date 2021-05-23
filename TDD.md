## Introduction

Professional programming is all about writing high quality code. Giving proof that the code you wrote works is an essential part of it. In today's lesson we will learn how to use tests to ensure expected behavior and quality.

## Why Automated Tests?

- **Fast**- it takes seconds to verify if your code works. It removes the monkey job of clicking and checking if your code works.
- **Documentation**- it talks about how the code should work under what conditions.
- **Fool proof**- if you have tests in place, changes are less likely to break things- your tests will prevent from doing unintentional.
- **First line of defence against bugs**- it's true that tests won't catch all bugs, but they will catch a lot of bugs before they even come into surface.
- **Localise mistakes**- if you write unit tests- you will know not just that code fails, but which function does not give the expected results and why.

## The 3 Options

As programmers, we will write an **automated tests** for our code. An automated test requires a framework to recognize, run and report them. In .NET, you have 3 testing frameworks to choose from. Below is a summary of each:

<table>
    <tr>
        <th>Framework<th/>
        <th>Logo</th>/>
        <th>First release<th/>
        <th>Remarks<th/>
    </tr>
    <tr>
        <th>xUnit<th/>
        <th><img src="./images/month2/xUnit.png" width ="300px"></img></th>/>
        <th>2008<th/>
        <th>
            Successor of NUnit (made by the same person.
            Most OOP. Author's recommendation.
        <th/>
    </tr>
        <tr>
        <th>NUnit<th/>
        <th><img src="./images/month2/nunit_logo.png" width ="300px"></img></th>/>
        <th>2000<th/>
        <th>
            Comes from JUnit. Very standard, similar to other languages. .NET started with this one. Most feature-full.
        <th/>
    </tr>
        <tr>
        <th>MSTest<th/>
        <th><img src="./images/month2/MSTest.png" width ="300px"></img></th>/>
        <th>2005<th/>
        <th>
            Microsoft wanted their own test framework.
            The slowest, least neat. Was reborn after open source community took over. Not recommended.
        <th/>
    </tr>
</table>

For a more detailed comparison, refer to [Testing P1: 3 Frameworks and 3 Steps, slides 11-19](https://docs.google.com/presentation/d/1TiHouJ_8wYzQwnkNPtlqLI4GtYkpZPPhSIoVhRYT2cI/edit?usp=sharing).

For the rest of this boot camp, we **will be using xUnit** as the testing framework.

## Setup

### New Project

Let's say we have a project called `Demo`. Create it. Next create a project called `Demo.Tests`- tests for the `Demo` project.

![New test project for xUnit](./images/month2/xUnit-New-Project.png)

### Linking Code Under Test to Tests

Code from 2 different projects is not accessible to each other, unless they are referenced. From the tests project, add a reference to the project under test.

![Link tests and project under tests](./images/month2/Reference-Project-Under-Tests.png)

## What Will Be Tested?

We will be testing `Point` logic. From math- a distance between two points is expressed by a formula: <img src="./images/month2/the_distance_formula.png" width=150px>

Let's implement it!

Create a `Point` class which is made of `X` and `Y` coordinates. Implement `DistanceTo` method to calculate distance between two points and `ToString` method to print the state of a point (coordinates).

```cs
    public class Point
    {
        public int X { get; }
        public int Y { get; }

        public Point(int x, int y)
        {
            X = x;
            Y = y;
        }

        public double DistanceTo(Point other)
        {
            if (other == null) throw new ArgumentNullException(nameof(other));

            return Math.Sqrt(
                Math.Pow(X-other.X, 2) + 
                Math.Pow(Y-other.Y, 2));
        }

        public override string ToString()
        {
            return $"X={X}, Y={Y}";
        }
    }
```

The only interesting bit here is the use of `nameof`. It allows us to convert the name of a anything into a string. We could have written `"other"` instead of `nameof(other)`, however, if we did and in the future we decided to rename `other`, we would need to change the value of a string as well. However with `nameof(other)`, we would be forced to update the input, rather than having to remember it, because it would not compile. Prefer to use `nameof` rather than hardcoding variable names.

## Facts and Theories

In xUnit, every test is either a fact or theory.

**Fact**- a statement that is always true. In other words- parameterless tests.

**Theory**- a statement that varies based on input. In other words- tests with parameters.

Without further ado, let's write some tests!

Inside the tests project, create a new class called `PointTests`.

### Parameterless Test

`ToString()` will always express the values of X and Y in a string. The way the values are printed will always be the same- it's a fact.

A test name is made of 3 parts:
- What method is being tested?
- What's the input/preconditions?
- What do we expect?

For `ToString` the answers are:
- We test `ToString`
- No input - it's a fact
- X and Y to be in the output

Every test is just 3 steps:
- Arrange- prepare for test, setup what will be tested
- Act- call a method under test
- Assert- verify the expectations

For `ToString` the steps will:
- Arrange- create a new point
- Act- call `ToString()`
- Expect `"X=XOfPoint, Y=YOfPoint"`

And so a test is born:

```cs
[Fact]
public void ToString_IncludesXandY()
{
    // Arrange
    var point = new Point(1, 2);

    // Act
    var description = point.ToString();

    // Assert
    const string expected = "X=1, Y=2";
    Assert.Equal(expected, description);
}
```

Please note, that while separating the parts of a test name we used an underscore (`_`). This is because test names tend to be way more descriptive than normal method names. When reading long names, it's scientifically proven that `_` helps more than Pascal Case.

`[Fact]`- is an attribute called `Fact`. Methods, classes and properties can be decorated with attributes. About them in future lessons. For now, it's enough to know that `[Fact]` is an attribute that allows the test to be detected by a test runner and it will run the test without any parameters. 

Writing tests might look intimidating, but it's only at the beginning. When you get into a habbit of writing tests, it will be easy and fun! Remember, it's just 3 steps :)

### Running Tests

In order to run tests, you will first need to open *Tests Explorer window*. Refer to the image below:

![Tests Explorer window with the first test passed](./images/month2/TestsExplorer.png)

Color green and a checkmark indicates a passing test. Color red and an "X" indicates a failing test. You should be seeing green.

Exciting, isn't it? Let's write more tests!

### Parameterised Test

This time we will test `DistanceTo` method. The output depends on the other point's coordinates. It's no longer a fact- it's a theory.

Our theory is that if we measure the distance between two points, it will be as expected. In cases like this, we cannot specify the expectation further, but it is intuitive enough that we're basing this on maths.

The test name:
- We're testing `DistanceTo`
- Our input is another existing point
- We expect a distance between those 2 points to be returned

The test content:
- Create 2 points
- Call DistanceTo
- Assert whether the distance is as expected

There are so many combinations that we could test for... How do you pick the input for test? It's all about the border cases and edge cases. Also, it's all about simplicity. Let's pick a few simple, yet covering-all scenarios:

Distance bwetween... is:
- Points in origin- `0`
- The same points- `0`
- Both points at the same places in Y axis, X is different- `|X2-X1|`
- Easy square root: `sqrt(3*3+4*4=sqrt(25)=5`
- Include negative coordinate

Our input will be the 4 coordinates and the expected distance.
In xUnit, we can pass primitive input through `[InlineData]` attribute.

Our test will look like this:

#### Primitive Parameters

```cs
[Theory]
[InlineData(0, 0, 0, 0, 0)]
[InlineData(1, 0, 1, 0, 0)]
[InlineData(1, 0, 0, 0, 1)]
[InlineData(3, 4, 0, 0, 5)]
[InlineData(0, 0, 3, 4, 5)]
[InlineData(5, -2, 8, 2, 5)]
public void DistanceTo_WhenTheOtherPointExists_Returns_DistanceBetween2Points(
    int x1, int y1, int x2, int y2, double expectedDistance)
{
    var point1 = new Point(x1, y1);
    var point2 = new Point(x2, y2);

    var distance = point1.DistanceTo(point2);

    const int precision = 2;
    Assert.Equal(expectedDistance, distance, precision);
}
```

Please note that we used a word `When` to specify the input part. If there are any preconditions (for example a file existing on a system) we will use a word `Given`.

`[Theory]` is just like a `[Fact]`- an attribute which helps the test runner detect actual test methods. The only difference between a `[Fact]` and a `[Theory]` is that a theory expects parameterised test method.

If you run the tests, you will see green. But please note that `DistanceTo_WhenTheOtherPointExists_Returns_DistanceBetween2Points` can be expanded and individual test cases (scenarios) inspected:

![Parameterised tests for DistanceTo](./images/month2/ParameterisedTest.png)

#### Non-Primitive Parameters

In this scenario- it was okay passing primitive parameters. However, 5 parameters on a method makes it harder to read. More so, there will be scenarios where objects are more complex and evaluating them through primitives might not be possible. In those cases, you will need to use a different kind of input source.

There are 3 input types you can choose from: `InlineData`, `MemberData` and `ClassData`. `ClassData` is rare and thus we will not talk about it. Let's Focus on `MemberData`.

`MemberData` solves the problem of passing non-primitives as a test argument. All we need is to specify the name of a static property which returns `IEnumerable<object[]>`.

Our distance between 2 points expectations could be expressed like this:

```cs
public static IEnumerable<object[]> ExpectedDistancesBetweenPoints
{
    get
    {
        yield return new object[]
        {
            new Point(0, 0), 
            new Point(0, 0), 
            0
        };

        yield return new object[]
        {
            new Point(1, 0),
            new Point(0, 0),
            1
        };

        yield return new object[]
        {
            new Point(1, 0),
            new Point(1, 0),
            0
        };

        yield return new object[]
        {
            new Point(3, 4),
            new Point(0, 0),
            5
        };

        yield return new object[]
        {
            new Point(0, 0),
            new Point(3, 4),
            5
        };

        yield return new object[]
        {
            new Point(5, -2),
            new Point(8, 2),
            5
        };
    }
}
```

And the new version of the test will look like this:

```cs
[Theory]
[MemberData(nameof(ExpectedDistancesBetweenPoints))]
public void DistanceTo_WhenTheOtherPointExists_Returns_DistanceBetween2Points(
    Point point1, Point point2, double expectedDistance)
{
    var distance = point1.DistanceTo(point2);

    const int precision = 2;
    Assert.Equal(expectedDistance, distance, precision);
}
```

### Verifying Exception

Tests shouldn't be all about happy paths. Testing failure is as important as testing success. Handle errors, but only when you can do so in a meaningful way.

In the case of `DistanceTo` method- if another point is null, we should not continue.

Key answers:
- Method under test- `DistanceTo`
- Input- null point
- Expectation- expection

Whenever `DistanceTo` takes `null`- it will fail- it's a fact.

Test:

```cs
[Fact]
public void Distance_WhenOtherPointIsNull_ThrowsArgumentNullException()
{
    var anyPoint = new Point(0, 0);
    Point nullPoint = null;

    Action distanceToNullPoint = () => anyPoint.DistanceTo(nullPoint);

    Assert.Throws<ArgumentNullException>(distanceToNullPoint);
}
```

Here, we introduced a new element in code- `Action`. Action allows to store methods as arguments. `() => anyPoint.DistanceTo(nullPoint)` stored the evaluation of a distance into `distanceToNullPoint` variable. `Assert.Throws<ArgumentNullException>` specified the expected exception and passing the `Action` as an argument tried executing the function. The function failed, the method caught the exception and verified it and all is well- test passed.