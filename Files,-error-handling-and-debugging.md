## File

A file is a computer resource to store data. It can contain any kind of information, be in mixed formats. However, to make sense out of a file, we usually don't mix different formats within the same file.  

### File Extension

A file extension is how most filenames end: `.exe`, `.txt`, etc... However, an extension is just a part of a file name and it doesn't change what a file has or how it gets processed. All the extension does- it hints to the system that a file should be opened with some other program or treated in a specific way. We can completely mess up the file extensions, but that will not impact files processing. For example, I can store a text in `.png` or an image in `.txt` file and I will still be able to open each given I use the right software.

A file extension is just a part of a file name.

### Directory

A directory is a kind of file that contains other files. There are many cases when even files with extensions are actually directories (for example .docx, .zip...). The only key difference between a directory and a file is that a directory can contain other files (or directories).

### Reading & Writing

There are multiple ways how you can work with files in C#. However, the most simple one is through `File` class.

- `File.ReadAllText(path)`- reads contents of a file at a given `path` (as a string).
- `File.WriteAllText(path, text)`- writes `text` to a file at a given `path`.

There are variations of how a file could be written or read: you can read lines (string[]), raw bytes (byte[]), etc... However, for most simple cases, `ReadAllText` and `WriteAllText` (or ..`AllLines`) will be enough.

#### Path

A path is where the file is located. Let's try to local a hidden file called "Invisible Man" in our wiki. We are here:

![wiki root](./images/month1/wiki-root.png)

##### Hidden Files

Let me tell you a secret: the Invisible Man hides in the `month1/images` folder:

![images](./images/month1/images.png)

However, even if you go to that folder, you might miss him (he is that well hidden!). The actual reason is that our file is a hidden file. If you are in Windows 10, you can unhide hidden files using the menu item -> View -> "Hidden Items" (make sure it's checked). While you're there, also make sure "File name extensions" are checked as well. You should see file extensions AND the `invisible-man.jpg` :)

![revealed](./images/month1/reavelaed.png)

![Invisible-Man](./images/month1/invisible-man.jpg)

##### Absolute

A file could be located by full path- starting from the root of the disc all the way to the place it is at. This kind of path is called `absolute path` (or full).

##### Relative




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

Almost like going back in time, you can go back to the previous executed line of code. You will not revert the state, but you will be able to execute the code once again, from before.

![Time Magician](./images/month1/Time-Magician.png)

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

## You Might Also Be Interested In

These reads are optional for beginners, but if you are planning to go deep into programming, it's recommended that you go through it at least once.

### Encoding

When you start familiarising more with files, text specifically, you will notice that some characters will not be saved properly in files. That's because some characters require a specific encoding. You can read more about it here:  

Encoding lesson from boot camp v1:

- [Slides](https://docs.google.com/presentation/d/1xLch_r4sAV47Eek8fzDh2tY9DMgTVGoMe2Sb6CP_3hk/edit?usp=sharing)  
- [Code examples](https://github.com/csinn/CSharp-From-Zero-To-Hero/blob/Chapter1/Lesson/Encoding/Src/BootCamp.Chapter/Program.cs)  
- [Video](https://youtu.be/SykWr2LAr0s)  

### Byte & Binary

`Binary` is unlikely to be used as-is when you program in C#. But it is quite fundamental knowledge that will supplement your understanding of programming.

[What Is Binary - Computerphille](https://youtu.be/thrx3SBEpL8)

`Byte` is a fundamental unit of data. This is more a genesis story, rather than a necessity for you to use it. Great to supplement your understanding.

[What Is Byte - Computerphille](https://youtu.be/ixJCo0cyAuA)  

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

