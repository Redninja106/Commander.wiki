All text printed by commander is printed directly to the `Service.Output`, which is of type `IConsole`. By default, `Service.Output` is set to an `IConsole` which passes all of the text it receives to the `System.Console` class.

## Using the Console Interface
The `IConsole` interface allows for the output of Commander to be completely redirected to any source. Implementing the IConsole interface is as simple as implementing a single method:
```C#
class MyConsoleOutput : IConsole
{
    public void Write(string text)
    {
        // Output to the debug output listeners instead of the system console.
        Debug.Write("text");
    }
}
```
And now to test it:
```C#
// Set Service.Output property to redirect Commander's output
Service.Output = new MyConsoleOutput();

// Goes to output tab in Visual Studio
Service.SubmitCommandString("say \"hi, Debug.Write!\"");
```

## Using The System Console

If you would like Commander to use the system commander, all you have to is call `Service.SetOutputToSystemConsole()` and `Service.Output` will get set to it's default value.
```C#
...
// Switch the service output to another IConsole. Commander will write all of it's text output to here.
Service.Output = new MyConsoleOutput();
Service.SubmitCommandString("say \"Hello, MyConsoleOutput!\"");

// Now set the service output to it's System.Console default... now all of Commander's output will be printed to the console.
Service.SetOutputToSystemConsole();
Service.Output.WriteLine("say \"Hello, System.Console\"");
...
```