You can get list with:
```csharp
using SLThree.UsingStatement;
using linq;
linq.jts(UsingStatement.SystemTypes.Keys, " ");
```

## console
```csharp
SLThree.sys.console {
    context color;
    System.ConsoleColor fore { get; set; }
    System.ConsoleColor back { get; set; }
    string readln();
    void write(object);
    void writeln();
    void writeln(object);
}
```

## linq
```csharp
SLThree.sys.linq {
    IEnumerable<object> range(i64);
    IEnumerable<object> range(i64, i64);
    IEnumerable<object> range(i64, i64, i64);
    i64 sum_i64(IEnumerable<object>);
    i64 sum_i64(IEnumerable<object>, SLThree.Method);
    i64 sum_i64(IEnumerable<object>, SLThree.Method, context);
    f64 sum_f64(IEnumerable<object>);
    f64 sum_f64(IEnumerable<object>, SLThree.Method);
    f64 sum_f64(IEnumerable<object>, SLThree.Method, context);
    f64 sum(IEnumerable<object>);
    f64 sum(IEnumerable<object>, SLThree.Method);
    f64 sum(IEnumerable<object>, SLThree.Method, context);
    f64 average(IEnumerable<object>);
    f64 average(IEnumerable<object>, SLThree.Method);
    f64 average(IEnumerable<object>, SLThree.Method, context);
    object aggregate(IEnumerable<object>, SLThree.Method);
    object aggregate(IEnumerable<object>, SLThree.Method, context);
    object max(IEnumerable<object>, SLThree.Method, context);
    object max(IEnumerable<object>, SLThree.Method);
    object max(IEnumerable<object>);
    object min(IEnumerable<object>, SLThree.Method, context);
    object min(IEnumerable<object>, SLThree.Method);
    object min(IEnumerable<object>);
    object max_by(IEnumerable<object>, SLThree.Method);
    object max_by(IEnumerable<object>, SLThree.Method, context);
    object min_by(IEnumerable<object>, SLThree.Method);
    object min_by(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> group_by(IEnumerable<object>, SLThree.Method);
    IEnumerable<object> group_by(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> order_by(IEnumerable<object>, SLThree.Method);
    IEnumerable<object> order_by(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> order_by_desc(IEnumerable<object>, SLThree.Method);
    IEnumerable<object> order_by_desc(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> select(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> select(IEnumerable<object>, SLThree.Method);
    IEnumerable<object> select_many(IEnumerable<object>);
    IEnumerable<object> select_many(IEnumerable<object>, SLThree.Method);
    IEnumerable<object> select_many(IEnumerable<object>, SLThree.Method, context);
    bool any(IEnumerable<object>);
    bool any(IEnumerable<object>, SLThree.Method);
    bool any(IEnumerable<object>, SLThree.Method, context);
    bool all(IEnumerable<object>, SLThree.Method);
    bool all(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> where(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> where(IEnumerable<object>, SLThree.Method);
    i64 count(IEnumerable<object>);
    i64 count(IEnumerable<object>, SLThree.Method);
    i64 count(IEnumerable<object>, SLThree.Method, context);
    IEnumerable<object> entuple(tuple);
    IEnumerable<object> enumerate(IEnumerable<object>);
    dict to_dict(IEnumerable<object>, SLThree.Method, SLThree.Method);
    dict to_dict(IEnumerable<object>, SLThree.Method, SLThree.Method, context);
    list to_list(IEnumerable<object>);
    tuple to_tuple(IEnumerable<object>);
    array to_array(IEnumerable<object>);
    IEnumerable<object> skip(IEnumerable<object>, i64);
    IEnumerable<object> take(IEnumerable<object>, i64);
    object first(IEnumerable<object>);
    object first(IEnumerable<object>, SLThree.Method);
    object first(IEnumerable<object>, SLThree.Method, context);
    object last(IEnumerable<object>);
    object last(IEnumerable<object>, SLThree.Method);
    object last(IEnumerable<object>, SLThree.Method, context);
    object first_or(IEnumerable<object>, object);
    object first_or(IEnumerable<object>, SLThree.Method, object);
    object first_or(IEnumerable<object>, SLThree.Method, context, object);
    object last_or(IEnumerable<object>, object);
    object last_or(IEnumerable<object>, SLThree.Method, object);
    object last_or(IEnumerable<object>, SLThree.Method, context, object);
    object element_at(IEnumerable<object>, i64);
    object element_rand(IList<object>);
    string jts(IEnumerable<object>, string);
    string jts(IEnumerable<object>);
}
```

## convert
```
SLThree.sys.convert {
    string bin(i64);
    string oct(i64);
    string hex(i64);
    i64 fbin(string);
    i64 foct(string);
    i64 fhex(string);
    i64 from(string);
}
```

## repl
```
slt.sys.repl {
    i32 count { get; set; }
    void out_locals(context);
    void out_locals_typed(context);
    void new_context(context);
    void command(string);
    context run_file(string);
    context run_file(string, System.Text.Encoding);
    context run_file_in(string, context);
    context run_file_in(string, System.Text.Encoding, context);
}
```

## slt
```
SLThree.sys.slt {
    string repr(object);
    string context_repr(context);
}
```