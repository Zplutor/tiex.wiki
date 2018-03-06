## Expression
```
Expression := <Rule> +
```

An expression consists of one or more rules. There is no delimiter between rules.

## Rule
```
Rule := <Condition> <Result>
```

A rule consists of two parts: condition and result. The condition is followed by the result.

If referenced time and formatted time satisfy the condition, then the result would be used to generate output.

## Condition
```
Condition := "[" <Boundary> "," <Boundary> "]"
```

A condition is represented by a pair of brackets, which include two boundaries, separated by a comma. 

The boundary on the left is a backward boundary before referenced time, and the boundary on the right is a forward boundary after referenced time. The condition is satisfied if formatted time is in the range between backward boundary and forward boundary. As the picture shows below:

![](Syntax-0.png)

## Boundary
```
Boundary := ( <Value> <Round> <Unit> ) | "*" | "0" 
```

Usually, a boundary consists of three parts: value, round and unit.

### Value
```
Value := [ "+" | "-" ] digit +
```

A value represents the relative quantity between boundary and referenced time. It can be either positive or negative. The positive sign can be omitted.

### Round
```
Round := "." | "~"
```

This part indicates that whether make boundary to round down. A period means yes and a tilde means no. 

### Unit
```
Unit := "s" | "min" | "h" | "d" | "w" | "mth" | "y"
```

This part indicates the time unit of boundary. It can be values listed below:
* `s`, second.
* `min`, minute.
* `h`, hour.
* `d`, day.
* `w`, week.
* `mth`, month.
* `y`, year.

Here is an example to explain how a boundary represents. Suppose that the referenced time is `00:30`, then a no rounded boundary `1~h` means `01:30`, and `-1~h` means `23:30`, as the picture shows below:

![](Syntax-1.png)

Then a rounded boundary `1.h` means `01:00`, and `-1.h` means `23:00`, as the picture shows below:

![](Syntax-2.png)

In addition, boundary also supports two special representations: infinite boundary and zero boundary.

### Infinite Boundary
Infinite boundary is represented by an asterisk `*`. If backward boundary is an infinite boundary, then it is an infinite early time to the referenced time; if forward boundary is an infinite boundary, then it is an infinite late time to the referenced time.

An infinite boundary is similar to a wildcard, it can be used to match any formatted time.

### Zero Boundary
Zero boundary is represented by a digit zero `0`. Zero boundary is equal to the referenced time. Note that the zero `0`  can not followed by any other signs.

## Result
```
Result := "{" ( <Specifier> | literal ) * "}"
```

A result is represented by a pair of braces. Any characters (including white space characters) inside braces would be outputted as the format result.

## Specifier
```
Specifier := standardSpecifier | <ExtendedSpecifier>
```

Specifiers can present in the braces of a result, to specify how to format the formatted time. There are two kinds of specifier: standard specifier and extended specifier.

### Standard Specifier
Standard specifiers are specifiers which used by `std::put_time`. For example, specifier `%H` outputs hour, and specifier `%M` outputs minute, etc. For more information, see also [here](http://en.cppreference.com/w/cpp/io/manip/put_time).

### Extended Specifier
An extended specifier starts with `%~`, and followed by a time unit. It represents a difference quality, counted by the specified time unit. For example, suppose that the referenced time is `00:00:00`, the formatted time is `01:02:03`, then specifier `%~h` outputs 1, specifier `%~min` outputs 62, and specifier `%~s` outputs 3723.