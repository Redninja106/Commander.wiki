
## Command Documentation

Commander uses attribuutes for command documentation, along with the `doc` command. 
Calling `doc` and passing any command name will print a nicely formatted description of the command, it's parameters, and how to use it.

### Writing Command Documentation

To write documenation for your command, you need to use attributes. Take this command:
```C#
[Command]
public static void Add(int a, int b)
{
    Console.WriteLine(a + b);
}
```

To add a description of the command, use the `Doc` attribute:

```C#
[Command]
[Doc("Adds two numbers together")]
public static void Add(int a, int b)
{
    Console.WriteLine(a + b);
}
```
To add information about arguments, use the `DocArg` attribute:
```C#
[Command("Adder")]
[Doc("Adds two numbers together")]
[DocArg("int", "a", "The first number to add")]
[DocArg("int", "b", "The second number to add")]
public static void Add(int a, int b)
{
    Console.WriteLine(a + b);
}
```
Calling `doc add` results in the following output:
```
+=========================================== Program:Add ===========================================+

        Description: Adds two numbers together

        Parameters:
                "a" (int): The first number to add
                "b" (int): The second number to add

        Usage: Adder:Add a b

+===================================================================================================+
```