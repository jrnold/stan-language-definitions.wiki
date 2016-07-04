# Lower and upper bounds

`<` can either be an operator or the start of a range constraint. If it is the start of a range constraint it is followed by `lower=` or `upper=`. It must also directly follow `int`, `real`, `vector`, `row_vector`, or `matrix` to be a range constraint.

Thus, this matches the start of a range constraint.
```
(int|real|vector|row_vector|matrix)\s*<(lower|upper)\s*=
```

However, since range constraints contain expressions, and expressions can include `>` the end cannot be determined by simply checking for `>`.
I think a look-ahead regex may work by finding the declaration of the variable.
```
>(?=\s*[A-Za-z][A-Za-z0-9_]*\[.*?\]\s*;)
```

## Variable declarations

There are several cases to consider

1. Type, name
2. Type, dimensions, name
3. Type, range constraints, name
4. Type, range constraints, dimensions, name

All of these can end in array brackets.

The range constraint regex is discussed above. To find the closing bracket for the array brackets, it must be followed by a ;.
```
\](?=\s*);
```
To find the closing bracket of the dimensions, it must be followed by the variable name with optional brackets.
```
\](?=\s*[A-Za-z][A-Za-z0-9_]*(\[.*?\])?;)
```
