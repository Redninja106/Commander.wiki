# Commander Wiki

## Command Arguments
Adding arguments to your command is as simple as adding parameters to your command method:

> Note: arguments *are* case sensitive. 
```C#
[Command("MyService")] 
public static void MyCommand(string myArg0, int myArg1, decimal myArg2)
{
    // Do something with myArg0, myArg1, and myArg2 here
}
```
Arguments can be strings or any primitive type.


## Optional Arguments
Commander does not support overloading, but does support optional arguments. For example, take the builtin `say` command:
```C#
[Command]
public static void Say(string words, int times = 1)
{
    for(int i = 0; i < times; i++)
        Console.WriteLine(words);
}
```

Since times is an optional parameter, `say "hello world"` and `say "hello world" 1` both run without errors, and the same output.

