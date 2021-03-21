## C# For Loop

When you know exactly how many times you want to loop through a block of code, use the `for` loop instead of a `while` loop:

### Syntax

```csharp
for (statement 1; statement 2; statement 3) 
{
  // code block to be executed
}
```

**Statement 1** is executed (one time) before the execution of the code block.

**Statement 2** defines the condition for executing the code block.

**Statement 3** is executed (every time) after the code block has been executed.

The example below will print the numbers 0 to 4:

### Example

```csharp
for (int i = 0; i < 5; i++) 
{
  Console.WriteLine(i);
}
```

#### Example explained

Statement 1 sets a variable before the loop starts (`int i = 0`).

Statement 2 defines the condition for the loop to run (`i` must be less than `5`). If the condition is `true`, the loop will start over again, if it is `false`, the loop will end.

Statement 3 increases a value (`i++`) each time the code block in the loop has been executed.

------

## Another Example

This example will only print even values between 0 and 10:

### Example

```csharp
for (int i = 0; i <= 10; i = i + 2) 
{
  Console.WriteLine(i);
}
```

------

## The foreach Loop

There is also a `foreach` loop, which is used exclusively to loop through elements in an **array**:

### Syntax

```csharp
foreach (type variableName in arrayName) 
{
  // code block to be executed
}
```

The following example outputs all elements in the **cars** array, using a `foreach` loop:

### Example

```csharp
string[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
foreach (string i in cars) 
{
  Console.WriteLine(i);
}
```

> **Note:** Don't worry if you don't understand the example above. You will learn more about Arrays in the [C# Arrays](Arrays).