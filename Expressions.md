# Literals

## Numerics
- All numerics literals supports _ in definition
### Type matches
|SLThree type|C# type|bits|suffix|suffix required   |example        |
|-----------:|------:|:--:|-----:|:----------------:|:-------------:|
|         f64| double|64  |f64   |:heavy_minus_sign:|2.0, 1f64      |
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
### Bool and null
```csharp
b = true \ false;
b == true;
```
```csharp
x = null;
```

# Operators

## Priorities
|group       |operators                                       |
|------------|------------------------------------------------|
|binary 9    |[`=`, `+=`, `-=`, `*=`, `/=`, `&=`, `│=`, `^=`](#assigns)<br/>[`=>`](#method-definition)|
|ternary     |[x`?`y`:`z](#ternary-operator)|
|binary 8    |[x `\` y](#equalchance-chooser)<br/>[x`:` 10% `\` y`:` 20%](#chance-chooser)|
|binary 7    |[`││`](#logical-and-bit-operators)|
|binary 6    |[`&&`](#logical-and-bit-operators)|
|binary 5    |[`^`, `&`, `│`](#logical-and-bit-operators)|
|binary 4    |[`==`, `!=`, `is`](#comparison-operators)|
|binary 3    |[`>=`, `<=`, `>`, `<`](#comparison-operators)|
|binary 2    |[`+`, `-`](#arithmetic-operators)|
|binary 1    |[`*`, `/`, `%`](#arithmetic-operators)|
|binary 0    |[`as`](#cast-operator)|
|unary       |[`+`, `-`](#arithmetic-operators)<br/>[`!`, `~`](#logical-and-bit-operators)|
|primary     |[`(`x`)`](#arithmetic-operators)<br/>[x`.`y](#access-operator)<br/>[x`[`y`]`](#indexator)<br/>[x`(` `)`](#invoke-operator)<br/>[`(`x, y`)`, `[`x, y`]`, `{`x`:` y`}`](#simple-initializers)<br/>[`new` x`(` `)`](#new-expression)<br/>[`typeof(`x`)`, `typeof(`x`<`T`>)`](#typeof-expression)<br/>[`@`x, `@`x`::`y, `@`x`::`y`(``)` ](#reflection-operator)<br/>[`global`, `upper`, `this`, `self`](#special-names)|

## Arithmetic operators
List of arithmetic operators:
- Unary `+`, `-`
- Binary `+`, `-`, `*`, `/`, `%`
- Brackets `(`, `)`

```
1 + (2 * -3 / 4.0) % 5 - 6;   // -6.5
```

## Logical and bit operators
### Logical
List of thoose operators:
- Unary not `!`
- Binary and `&&`, or `||`, xor `^`
- Binary and `&`, or `|`
  - For the `&` and `|`, it is true that their right part will be executed independently of the left
```csharp
a = 0; (a += 1) == 0 && (a += 1) != 0; a; //1
a = 0; (a += 1) == 0 &  (a += 1) != 0; a; //2
a = 0; (a += 1) != 0 || (a += 1) == 0; a; //1
a = 0; (a += 1) != 0 |  (a += 1) == 0; a; //2
```

### Bit
List of thoose operators:
- Unary `~`
- Binary bit and `&`, bit or `|`, bit xor `^`
  - It is planned to add a bitwise shift later

## Assigns
You can assign a value to a variables, indexators and tuples
List of extended assigns:
- `=`, `+=`, `-=`, `*=`, `/=`, `&=`, `|=`, `^=`
```csharp
a = 2; a += 3;
b = [1]; b[0] = 4;
(self.a, self.b) = (0, 0);
```
There is also an operation to calculate the name on the right side

It works with:
- contextes
- slt methods
- any types declared property with `[WrapperInjectContextName]`

```csharp
? = new context A;
```

## Method definition
It looks like the definition of a lambda expression in C#:
```csharp
x = () => 2;
sum = (a, b) => {
    return a + b;
};
```
Methods can have modifiers:
- The `implicit` modifier will allow an implicit cast in the method
- The `recursive` modifier will force the method to create a new context for each of its execution
```csharp
this.fib = recursive n => {
    if (n < 2) { 
        return n;
    }
    else { 
        return this.fib(n - 2) + this.fib(n - 1);
    }
};
(implicit (a, b) => a + b))(2i32, 1u16);
```

## Ternary operator
The ternary operator is identical to C
```csharp
to_bool = num => num == 0 ? false : true;
```

## Comparison operators
- Obviously, what do the operators `>=`, `<=`, `>`, `<` do
- Operators `==` and `!=` proceed to compare links if they have not compared anything else
```csharp
x = (a, b) => a == b;
x(3i16, 3i16); //False, because in explicit mode supports only 64-bit nums
```
- Operator `is` not is pattern matching, it is needed to check the type
```csharp
(1 is i64, 1.0 is f64);
```
## Cast operator
Similar to the explicit cast in C#, but:
- If the cast failed, it will return the original object
```csharp
sum = (a, b) => a as i64 + b as i64;
```
Type support:
- `<IConvertible> as <primitive type>`
- `<primitive> as <enum>`
- `<string> as <enum>` — Parsing str to enum
- `<context> as <System.Type>` — uwnrapping object in type
- `<Type> as context` — wrapping static elements of type in context
- `<any> as context` — wrapping object in context
- `<any> as string` — object.ToString()

## Reflection operator
It helps to get types, methods and properties
Differences between `@T` and `typeof(T)`:
- `@` works in runtime, due to which it has access to types obtained through `using`
- `@` does not support generics

Getting a specific method overload:
```csharp
write_bool = @System.Console::WriteLine(bool);
write_obj = @System.Console::WriteLine(object);
```

## Typeof expression
Similar to `typeof` in C#
- Does not support generic definitions of types (such C# `typeof(Tuple<,>)`)
```csharp
a = typeof(i64);
b = typeof(System.Collections.Generic.List<i32>);
```

## Special names
There are 4 special context names
- `global` gives access to the global context, in the C# language it is a field of a static class
- `self` gives access to the current context. In any case, when you use a variable `a`, you can also get it by `self.a`
- `this` gives access to the current context. The difference from `self` is that some entities have their own context (for example, methods)
```csharp
context x {
    a = 1;
    // self.a is argument
    // this.a is variable of context A
    sum_with = (a) => self.a + this.a;
}
```
- `upper` gives access to the top level context
```csharp
b = 2;
context x {
    get_upper_b = () => upper.b;
}
```


# Simple initializers
- Tuples with < 2 elements aren't supported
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
```csharp
using console;
while (console.readln() != "") {
    console.writeln("yes" \ "no");
}
```
## Chance chooser
For each value, you set a certain chance of return
```csharp
using console;
while (console.readln() != "") {
    console.writeln("yes": 30% \ "no": 70% \ "gtfo": 0.1%);
}
```

## Getting chooser as object
To get chooser, it is enough to use `as \`
```csharp
x = (1 \ 2 \ 3) as \;
x.Choose();
```
See also chooser definitions:
- [EqualchanceChooser&lt;T&gt;](https://github.com/AIexandrKotov/SLThree/blob/master/SLThree/Tools/Generic/EqualchanceChooser.cs)
- [ChanceChooser&lt;T&gt;](https://github.com/AIexandrKotov/SLThree/blob/master/SLThree/Tools/Generic/ChanceChooser.cs)

*This article is valid for LANG 0.5*