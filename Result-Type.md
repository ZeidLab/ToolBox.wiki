## Overview

This library provides robust result types for implementing railway-oriented programming (ROP) patterns in C#. The
`Result<TValue>` struct and `Result` static class enable explicit, exception-free error handling while adhering to
functional programming principles.

**Key Features**:

1. **Immutability & Thread Safety**: Instances cannot be modified after creation, ensuring predictable behavior in
   concurrent scenarios.
2. **Null Safety**: Success values are guaranteed non-null through guard clauses during initialization.
3. **Value Semantics**: Lightweight record struct design minimizes heap allocations and supports equality comparisons.
4. **Explicit State Handling**: Clear `IsSuccess`/`IsFailure` indicators and pattern matching eliminate ambiguous state
   checks.
5. **Error Conversion**: Automatic wrapping of exceptions into `ResultError` for consistent error handling.
6. **Seamless Interop**: Implicit conversions from values (`TValue`), errors (`ResultError`), and exceptions.
7. **Extension Methods**: Simplified workflows with methods like `Map`, `Bind`, and `Match`.

## Usage

### Basic Success/Failure creation

```csharp
// Successful result
Result<int> successResult = Result.Success(42);
Console.WriteLine(successResult.IsSuccess); // true

// Failure result
Result<int> failureResult = Result.Failure<int>("Operation failed");
Console.WriteLine(failureResult.IsFailure); // true

// Implicit conversions
Result<int> implicitSuccess = 100; // Auto-converted to success
Result<int> implicitFailure = new InvalidOperationException("Error"); // Auto-converted to failure
```

### Error Handling

```csharp
public Result<int> Divide(int numerator, int denominator)
{
    if (denominator == 0)
        return Result.Failure<int>("Division by zero");
  
    return numerator / denominator;
}

var result = Divide(10, 0);

Console.WriteLine(result.IsFailure); // true
result.Match(
    success: value => Console.WriteLine($"Got value: {value}"), // Skiped
    failure: error => Console.WriteLine($"Error: {error.Message}") // Executed
     ); // Prints: "Error: Division by zero"
```

## Public API Reference

### `Result<TValue>` Record Struct

#### Properties

| Property    | Type   | Description                                                        |
|-------------|--------|--------------------------------------------------------------------|
| `IsSuccess` | `bool` | Indicates if the operation succeeded (`true` = success)            |
| `IsFailure` | `bool` | Indicates if the operation failed (`true` = failure)               |
| `IsDefault` | `bool` | True if success value is default for`TValue` (e.g., `0` for `int`) |

#### Implicit Operators

```csharp
// From value
Result<int> result = 42; 

// From error
Result<int> result = ResultError.New("Error");

// From exception
Result<int> result = new InvalidOperationException();
```

### Result Static Class

#### Factory Methods

`Success<TValue>()`

```csharp
Result<int> success = Result.Success(42);
```

* **Parameters**:
    * `value`: Non-null success value
* **Throws**: `ArgumentNullException` if value is null

**Failure**<TValue>**(ResultError resultError)**

```csharp
Result<int> failure = Result.Failure<int>("Error message");
```

* **Parameters**:
    * `resultError`: Error details (implicitly converted from string)

**FromException**<TValue>**(Exception error)**

```csharp
Result<int> exResult = Result.FromException<int>(new Exception("Error"));
```

* **Parameters**:
    * `error`: Exception to convert to result error

```
