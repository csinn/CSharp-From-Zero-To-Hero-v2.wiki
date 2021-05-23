## Introduction

Professional programming is all about writing high quality code. Giving proof that the code you wrote works is an essential part of it. In today's lesson we will learn how to use tests to ensure expected behavior and quality.

## The 3 Options

As programmers, we will write an **automatic test** for our code. An automated test requires a framework to recognize, run and report them. In .NET, you have 3 testing frameworks to choose from. Below is a summary of each:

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

For the rest of this boot camp, we will be using xUnit as the testing framework.

## Every Test is Just 3 Steps



