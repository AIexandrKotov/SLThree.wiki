# Table of contents
- [Expression](#expression)
- [Condition](#сondition)
- [Cycles](#сycles)
  - [while](#while)
- [Switch](#switch)
- [Using](#using)
- [Return](#return)

## Expression
You can use any expression as an statement like in C:
```
2 + 2 * 2;
```

## Condition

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

## Cycles

The following is true for all cycles:
- `break;` breaks the cycle
- `continue;` start new iteration of cycle

### While
`while` in SLThree like in C:
```
a = 0;
while ((a += 1) < 10) { global.println(a); }
```

But you can't do that:
```
while (false) false;
```
## Switch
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
## Using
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
## Return
`return` works exactly like in C#:
```
func = a => {
    return a * 2;
};
func(2);
```

This article is actual for LANG 0.2.0