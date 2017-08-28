
## Style and Design

Simple things increase the clarity and avoid that mistakes go through.
* Identation
* Variables and functions names
* Comments

The best documentation is a clean structure.

## Use safe data structures
Or use unsafe data structures in a safe way.
A typical example is the buffer overrun:

``` C++
char *copy(const char *source)
{
     char *buffer = new char[10];
     strcpy(buffer, source);
     return buffer;
}
```

## Verify all returning values

* If it is a mistake it must be caught.
* Unexpected behavior.
* Remember that some functions return error in other shapes – in C, errno
* Treat exceptions in the appropriate level.

## Manage resources carefully
* Free precious resources as soon as possible.
* Memory, thread locks, files.
* DO NOT trust the OS or the garbage collector!
* You still need o think! Verify cyclic references or references yet active with no reason.

## Initialize variables on its declaration

* Make clear your intentions. The code evolves and becomes a problem later.
* C e C++ generate different values each time it runs.
* Declaring, initializing and then using it increase chances for errors.

## Declare variables as later as possible

* The closer to its uses the better, more clearity, restrict scope.
* Do not reutilize the same auxiliary variables names.
* Leave to the compiler solving the problems with efficiency.

## Use a logging system

* Do not remove the diagnostic's logging when the code is ready.
* This can help you when you need to see the code again.
* Use a system for turning on/off the loggings in runtime or compilation time.

## Make types casting carefully

* You are running over the compiler verifications!
* You can loose precision or throw exceptions. You must well the involved types.
* May work well in a platform, but not in everyone.

## Default Behavior

* In ifs, switches... If there's nothing to do leave it with clarity in a comment.
* If the default is to fail, make it clear.

## Follow the language's idiom

* Write as the developers majority do in that language.
* Avoid inventions.
* Example: throwing exceptions as a way to break a loop.

## Verify the numerical bounds

* Be careful with overflows and underflows.
* Be careful with precision and unsigned/signed types.
* Be careful with operations.

## Use constants

* Transform everything in constant if possible.
* Is easier to read, to understand and to do maintence.
* Avoid using magical numbers.

## Assert
