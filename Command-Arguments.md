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

