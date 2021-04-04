## File

A file is a computer resource to store data. It can contain any kind of, be in mixed formats. However, to make sense out of a file, we usually don't mix different formats within the same file.  

### File Extension

A file extension is how most filenames end: `.exe`, `.txt`, etc... However, an extension is just a part of a file name and it doesn't change what a file has or how it gets processed. All the extension does- it hints to the system that a file should be opened with some other program or treated in a specific way. We can completely mess up the file extensions, but that will not impact files processing. For example, I can store a text in `.png` or an image in `.txt` file and I will still be able to open each given I use the right software.

A file extension is just a part of a file name.

### Directory

A directory is a kind of file that contains other files. 

### Reading & Writing

#### Path

#### Verbatim String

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

