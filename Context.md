# Context
The context in SLThree is omnipresent term.

This code in SLThree:
```csharp
my = new context;
my.X = "X";
```
What does it look like?
#### JavaScript objects member access
```javascript
var my = {};
my.X = "X";
```
#### Lua tables dot notation
```lua
my = {}
my.X = "X"
```

## Functions in SLThree:
- Variables containers (but more fast than dictionaries)
- `return`/`break`/`continue` information container
- Definition of initializers
```csharp
// You may define any C# type with context expression:
a = new context { Value = 2; } as SLThree.LongLiteral;
a();
// or with context statement:
context a: SLThree.LongLiteral { Value = 2; }
a();
```

See also:
- [Special names](https://github.com/AIexandrKotov/SLThree/wiki/Expressions#special-names)