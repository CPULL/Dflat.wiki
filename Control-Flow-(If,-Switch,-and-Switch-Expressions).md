## Control Flow

### If Statements
Conditional branching using `if`, `else if`, and `else`.

```dflat
if x > 10 {
    Print("Greater");
} else if x == 10 {
    Print("Equal");
} else {
    Print("Smaller");
}
```

### Switch Statements
Value branching and pattern matching via `switch`.

```dflat
switch code {
    case 100, 201:
        Print("Success");
    case 400..=499:
        Print("Client Error");
    default:
        Print("Unknown");
}
```

### Switch Expressions
Yielding values directly from a switch expression.

```dflat
string status = switch statusCode {
    200 => "OK",
    404 => "Not Found",
    _ => "Error"
};
```