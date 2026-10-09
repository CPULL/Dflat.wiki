## Control Flow

### If Statements
Conditional branching using `if`, `else if`, and `else`.<br>
Parentheses around the expression are not required. Expressions should be always castable to bools to be valid

```dflat
if x > 10 {
    Print("Greater");
} else if x == 10 {
    Print("Equal");
} else {
    Print("Smaller");
}
```

### Switch Statement
Value branching and pattern matching via `switch`.

```dflat
switch value {
    100, 201:
        Print("Success");
    400..=499:
        Print("Client Error");
    default:
        Print("Unknown");
}
```

It supports any possible literal value and enums, including sets of values (`2, 3, 5, 7, 11: Print("Prime")`) and ranges (`1..10: Print("It is between 1 and 9 included")`)

`break` is not required

`jump` can use used to fall back to another case if needed:
```
switch specialCases {
    0:
        Print("Is zero exactly")
        jump 1
    1..10:
        Print("Is less than 10")
    default:
        Print("10 or more")
}
```



### Switch Expressions
Yielding values directly from a switch expression. Switch expressions are done with the `?` symbol.
Then the values of the variable are compared to the cases, and the final value (or evaluated expression) is returned.

```
string status = statusCode ? {
    200: "OK",
    default: "Error"
}

bool isAlphaNum = charValue ? {
  'a'..='z': true, 
  'A'..='Z': true, 
  '0'..='9': true, 
  default: false
}

int sign = value ? { 
  ..-1: -1, 
  0:     0,
  1.. :  1
};

```