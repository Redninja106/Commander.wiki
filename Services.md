## Services
A "service" is like a namespace for commands. By default, a new command is placed into a service with a name the same as it's declaring type,
but you can declare it otherwise using the `Command` attribute:
```C#
[Command("MyService")] 
public static void MyCommand()
{
    // Do something here
}
```
To call a command in a specific service, use the `service:name` syntax:
```
MyService:MyCommand
```
This is required if there multiple commands of the same name in different services.
