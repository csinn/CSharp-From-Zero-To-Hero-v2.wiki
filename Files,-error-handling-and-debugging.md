## File

### Reading & Writing

#### Path

#### Verbatim String

### Directory

### File Extension

### Stream

#### StreamReader

#### StreamWriter

### Unmanaged Resources

#### The Problem - No Garbage Collection

#### The Solution - Manual Cleanup - Dispose

## Debugging

### Put a Breakpoint

### Start Debugging

### Navigate Code

#### Move Forward

#### Move Deeper

#### Go Back

#### Get Out

### Inspect the State

#### Locals

#### Watch

### Change the State

#### Basic

#### Intermediate Window

## Errors and How to Handle Them

### Exception

#### Raising Error

#### Handling

#### Must Execute

#### Tips

## Homework

You have a file called `Users.txt`. It contains usernames and passwords.
A user open your application and they have 3 options:

1. Login- enter their username and password, which should match any one line in `Users.txt`. Successful login will result in "Hello!" printed.
2. Register- enter their username and password, which should append their credentials at the end of the file. In case of a duplicate user- try again.
3. Exit- close the application

Users.txt file should be at the same directory as the application start .exe.

### Errors

- If there is no `Users.txt` file- the application should not throw "`UsersNotFoundException`.
- If a `Users.text` file contains duplicate users, throw a `DuplicateUserCredentialsException`.

## Did You Understand the Topic?

