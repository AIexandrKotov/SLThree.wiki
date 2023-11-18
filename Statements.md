

# All statements
- [Expression](#expression)
- [Condition](#сondition)
- [Loops](#loops)
  - [while](#while)
  - [foreach](#foreach)
- [Switch](#switch)
- [Using](#using)
- [Return](#return)

# Expression
You can use any expression as an statement like in C:
```csharp
2 + 2 * 2;
```

# Condition

`if` statement in SLThree like in C:
```csharp
if (true) { }

if (true) { } else { }
```

But you can't do that:
```csharp
if (true) true;
else false;
```

# Loops

The following is true for all loops:
- `break;` breaks the loop
- `continue;` start new iteration of loop
- As with the `if`, the loop body must be between `{` `}` 

## While
`while` in SLThree like in C:
```csharp
a = 0;
while ((a += 1) < 10) { global.println(a); }
```
## Foreach
`foreach` in SLThree almost like in C#:
```csharp
foreach (x in linq.range(1, 10)) { global.println(x); }
```
This example uses `linq`, see [more details](github.com/AIexandrKotov/SLThree/wiki/linq)

# Switch
`switch` statement in SLThree almost like in C#, but:
- You don't need to use `break;`
- You can use non-constant expressions in `case`
- Not supported yet `default:`
```csharp
a = global.readln() as i64;
switch (a > 0) {
    case false: global.println("<=0");
    case true: global.println(">0");
}
```
# Using
Unlike C#, in SLThree `using` loads not a namespace, but a type. Loading types is needed to access static members:
```csharp
using System.Math;
Math.Pow(2.5, 2);
```
In addition, `using` can be used for shortened initialization of objects:
```csharp
rand = new System.Random();

using System.Random as r;
rand = new r();

r.Next(0i32, 100i32);
```
# Return
`return` works exactly like in C#:
```csharp
func = a => {
    return a * 2;
};
func(2);
```

This article is valid for LANG 0.4