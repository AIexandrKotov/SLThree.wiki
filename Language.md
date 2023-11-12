# All expressions
- [Literals](#literals)
  - [Numerics](#numerics)
    - [Type matches](#type-matches)
    - [Prefixes](#prefixes)
- [Simple initializers](#simple-initializers)
- [Chooser definition](#chooser-definition)
  - [Equalchance chooser](#equalchance-chooser)
  - [Chance chooser](#chance-chooser)
  - [Getting chooser as object](#getting-chooser-as-object)

### Expressions supporing
|Expression            |Versions   |
|----------------------|-----------|
|Chooser initializer   |LANG 0.4.0+|
|List initializer      |LANG 0.3.0+|
|Tuple initializer     |LANG 0.3.0+|
|Dictionary initializer|LANG 0.3.0+|

# Literals

## Numerics
- All numerics literals supports _ in definition
### Type matches
|SLThree type|C# type|bits|suffix|suffix required   |example        |
|-----------:|------:|:--:|-----:|:----------------:|:-------------:|
|         f64| double|64  |f64   |:heavy_minus_sign:|2.0, 1f64,     |
|         i64|   long|64  |i64   |:heavy_minus_sign:|10             |
|         f64| double|64  |%     |:heavy_plus_sign: |50%            |
|         u64|  ulong|64  |u64   |:heavy_plus_sign: |10u64          |
|         f32|  float|32  |f32   |:heavy_plus_sign: |0.25f32        |
|         i32|    int|32  |i32   |:heavy_plus_sign: |-16_000_000i32 |
|         u32|   uint|32  |u32   |:heavy_plus_sign: |0u32           |
|         i16|  short|16  |i16   |:heavy_plus_sign: |32000i16       |
|         u16| ushort|16  |u16   |:heavy_plus_sign: |65536u16       |
|          i8|  sbyte|8   |i8    |:heavy_plus_sign: |-128i8         |
|          u8|   byte|8   |u8    |:heavy_plus_sign: |255u8          |
### Prefixes

|prefix|meaning               |example          |
|-----:|----------------------|-----------------|
|0b    |binary numeric        |0b11111111u8     |
|0o    |octal numeric         |0o777_777i32     |
|0x    |hexadecimal numeric   |0xD15EA5E        |

## Other

### Strings and chars
```csharp
c1 = '\n'; c2 = ' '; c3 = 0 as char;
s1 = "\n\r\t\\ supporting escapes like in C# \" ";
s2 = $"{s1} supports interpolation like in C#, but without formating";
s3 = $"nested {$"2 + 2 = {2 + 2}"}";
```


# Simple initializers
- Tuples with < 2 elements doesn't supported
```python
list  = [1, 2, 3];
tuple = (1, 2, 3);
dict  = {1: 0, 2: 1, 3: 2};
```
# Chooser definition
Choosers is entities that returns random value.
There are two types of сhoosers:
### Equalchance chooser
Each value has the same chance of being returned
```
using console;
while (console.readln() != "") {
    console.writeln("yes" \ "no");
}
```
## Chance chooser
For each value, you set a certain chance of return
```
using console;
while (console.readln() != "") {
    console.writeln("yes": 30% \ "no": 70% \ "gtfo": 0.1%);
}
```

## Getting chooser as object
To get chooser, it is enough to use `as \`
```
x = (1 \ 2 \ 3) as \;
x.Choose();
```
See also chooser definitions:
- EqualchanceChooser&lt;T&gt;
- ChanceChooser&lt;T&gt;

# All statements
- [Expression](#expression)
- [Condition](#сondition)
- [Loops](#loops)
  - [while](#while)
  - [foreach](#foreach)
- [Switch](#switch)
- [Using](#using)
- [Return](#return)

## Statements supporing
|Statement             |Versions   |
|----------------------|-----------|
|Loops foreach         |LANG 0.3.0+|
|Switch                |LANG 0.2.0+|
|Using                 |LANG 0.2.0+|
|Return                |LANG 0.2.0+|
|Expression            |LANG 0.1.0+|
|Condition             |LANG 0.1.0+|
|Loops while           |LANG 0.1.0+|

# Expression
You can use any expression as an statement like in C:
```
2 + 2 * 2;
```

# Condition

`if` statement in SLThree like in C:
```
if (true) { }

if (true) { } else { }
```

But you can't do that:
```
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
```
a = 0;
while ((a += 1) < 10) { global.println(a); }
```
## Foreach
`foreach` in SLThree almost like in C#:
```
foreach (x in linq.range(1, 10)) { global.println(x); }
```
This example uses `linq`, see [more details](github.com/AIexandrKotov/SLThree/wiki/linq)

# Switch
`switch` statement in SLThree almost like in C#, but:
- You don't need to use `break;`
- You can use non-constant expressions in `case`
- Not supported yet `default:`
```
a = global.readln() as i64;
switch (a > 0) {
    case false: global.println("<=0");
    case true: global.println(">0");
}
```
# Using
Unlike C#, in SLThree `using` loads not a namespace, but a type. Loading types is needed to access static members:
```
using System.Math;
Math.Pow(2.5, 2);
```
In addition, `using` can be used for shortened initialization of objects:
```
rand = new System.Random();

using System.Random as r;
rand = new r();

r.Next(0i32, 100i32);
```
# Return
`return` works exactly like in C#:
```
func = a => {
    return a * 2;
};
func(2);
```

This article is actual for LANG 0.3.0