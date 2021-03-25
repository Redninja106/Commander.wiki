# Commander Wiki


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

