There are some commands that are built in to commander that enable the use of basic features, like `doc`, or for debugging purposes, like `say`.
### List of Builtin Commands:
 - [Say](https://github.com/Redninja106/Commander/wiki/Builtin-Commands#Say)
 - [Help](https://github.com/Redninja106/Commander/wiki/Builtin-Commands#Help)
 - [Doc](https://github.com/Redninja106/Commander/wiki/Builtin-Commands#Doc)
 - [Exit](https://github.com/Redninja106/Commander/wiki/Builtin-Commands#Exit)

# Say

C# Signature:
```C#
public static void Say(string text, int times = 1);
```
Command Invocation:
```
Commander:Say text [times = 1]
```

The `say` command prints a passed string a certain number of times. It is normally used for debug purposes. It can be used to test simple text input and output to Commander. 

`say` does not return a value for the next executed command and does not use the value from the last executed command.

### Arguments:
```C#
string text,
```
The text for Commander to repeat.

### Optional Arguments:
```C#
int times = 1,
```
The number of times for Commander to print the `text` argument. Default value is 1.

### Example:
passing "Hello World" (In quotes so it is not passed as two strings) and the number 3 to `say` results in "Hello World" printed 3 times.
```
Commander:Say "Hello World" 3
```
Outputs:
```
Hello World
Hello World
Hello World
```
# Help
C# Signature
```C#
public static void Help();
```
Command Invocation:
```
Commander:Help
```
Outputs all available commands and their descriptions.


### Arguments:
None

### Example
```
Commander:Help
```
Output:
```
Commander:Say - Prints the provided string a number of times.
Commander:Exit - Calls Environment.Exit() with either the provided code or 0
Commander:Help - Provides information on available commands.
Commander:Doc - Prints the documentation of the passed command.
```


# Doc
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```

# Exit
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
```
filler
```
