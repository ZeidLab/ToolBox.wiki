# What is `Maybe<T>` Type?

The concepts such as - the "Optional Nomad"  and using `Option<T>` or `Maybe<T>` instead of primitive nullable types
like `int?` - are rooted in functional programming paradigms and best practices for writing robust, maintainable code,
and It represents the presence or absence of a value explicitly, avoiding the pitfalls of `null`.

# Why Use `Maybe<T>` Instead of Nullable?

Here are some disadvantages of Using Nullable:

- **Null Reference Exceptions:** Forgetting to check for `null` can cause runtime crashes.
- **Ambiguity:** `null` can signify missing data, errors, or uninitialized values, making code harder to understand.
- **Poor Readability:** Excessive `null` checks clutter code and reduce readability.
- **Violates Functional Principles:** `null` contradicts functional programming's emphasis on explicitness and
  immutability.

Here are some advantages of Using `Maybe<T>`:

- **Explicit Handling of Missing Values:** Forces developers to handle the absence of a value explicitly.
- **Avoids Magic Numbers:** Eliminates the need for special values (e.g., `-1`) to represent missing data which is
  error-prone and unclear.
- **Type Safety:** Ensures compile-time handling of absent values, reducing runtime errors.
- **Functional Composition:** Supports operations like `Map` and `Bind`, enabling chaining without `null` concerns.

### Code examples of Maybe<T>

This is a simple example of how to create the `Maybe<T>` instance:

```csharp
 // Creating a Maybe with a value
 Maybe<int> someValue = Maybe.Some(10);
 Console.WriteLine(someValue.IsSome); // Output: true
 Console.WriteLine(someValue.IsNone); // Output: false

 // Creating a Maybe with a value implicitly
 Maybe<int> someValue2 = 10;
 Console.WriteLine(someValue2.IsSome); // Output: true
 Console.WriteLine(someValue2.IsNone); // Output: false

 // Creating a Maybe in the 'None' state
 Maybe<string> noneValue = Maybe.None<string>();
 Console.WriteLine(noneValue.IsSome); // Output: false
 Console.WriteLine(noneValue.IsNone); // Output: true
```

[^ Back To Top](#what-is-maybet-type)

---

# Extension Methods of `Maybe<T>` with Examples

The value of `Maybe<T>` instance is not accessible directly, therefore extension methods are provided to help
interacting with the `Maybe<T>` type. This section provides a brief overview of each extension method available in the
`ZeidLab.ToolBox.Options` namespace.

[^ Back To Top](#what-is-maybet-type)

---

## ToSome

Converts a non-null object to a `Maybe<TIn>` instance in the 'Some' state.

```csharp
var maybeInt = 10.ToSome(); // maybeInt is now a Maybe<int> in the 'Some' state.
```

[^ Back To Top](#what-is-maybet-type)

---

## ToNone

Creates a `Maybe<TIn>` instance in the None state, regardless of the input value.

```csharp
var maybeInt = ((int?)null).ToNone(); // maybeInt is now a Maybe<int> in the 'None' state.
```

[^ Back To Top](#what-is-maybet-type)

---

## `Bind<TIn,TOut>`

Transforms the value of a `Maybe<TIn>` into a new `Maybe<TOut>` using the specified mapping function. This method
enables chaining operations while automatically propagating the None state. If the original `Maybe<TIn>` is None, it
immediately returns `Maybe<TOut>.None` **without invoking the mapping function**, ensuring subsequent operations in the
chain are skipped for efficiency.In other words, you need only to focus on the happy path, the other one is already
taken care of.

Key Behavior:

- **Propagates None:** If the input `Maybe<TIn>` is None, the output `Maybe<TOut>` will also be None, and no mapping
  function will execute.
- **Chaining Support:** Designed for sequential operations where each step depends on the previous result, and you are
  absolutely sure your methods will receive a non-null value.

A simple example:

```csharp
Maybe<int> maybeInt = Maybe.Some(5);
// maybeString is now a Maybe<string> containing "5".
Maybe<string> maybeString = maybeInt.Bind(x => x.ToString().ToSome());
```

An example with method chaining and implicit conversions:

```csharp
// Initial Maybe value
Maybe<int> maybeNumber = Maybe.Some(10);

// Function that multiplies the number by 2 and
// returns an implicitly converted instance of Maybe<int> with the state of Some
Func<int, Maybe<int>> multiplyByTwo = x => x * 2;

// Function that converts the number to a string if it's even
// returns an implicitly converted instance of Maybe<string> with the state of Some
Func<int, Maybe<string>> convertToString = x => x.ToString();

// Chaining operations using Bind
Maybe<string> result = maybeNumber
	.Bind(multiplyByTwo)
	.Bind(convertToString);

// Output result
result.Do(
	some: val => Console.WriteLine($"Result: {val}"),
	none: () => Console.WriteLine("No result")
	);
```

Notes:

- The mapping function (`Func<TIn, Maybe<TOut>`) determines the next value in the chain.
- Implicit conversions (e.g., from `T` to `Maybe<T>.Some`) simplify returning values in the examples.

[^ Back To Top](#what-is-maybet-type)

---

## `Map<TIn,TOut>`

Transforms a `Maybe<TIn>` into a value of type `TOut` by executing either the **Some** or **None** handler, depending on
the Maybe's state. Both handlers must return the same output type `(TOut)`, enabling conversion of `Maybe<TIn>` to any *
*none-Maybe** and **none-null** type.

Key Behavior:

- **Dual Handling:** Requires two functions - one for **Some** state, one for **None** state
- **Type Conversion:** Converts Maybe<TIn> to any type TOut (strings, booleans, custom objects, etc.)

```csharp
var maybeAge = Maybe.Some(25);
var description = maybeAge.Map(
    some: age => $"Age is {age}",
    none: () => "Age unknown"
); // Returns "Age is 25"
```

[^ Back To Top](#what-is-maybet-type)

---

## `If<TIn>`

Checks whether a `Maybe<TIn>` value both **exists** and **satisfies a condition**. Designed as a terminal operation for
validation scenarios.

Key Behavior:

- **Conditional Check:** Only evaluates the predicate when the `Maybe<TIn>` instance is **Some**
- **Immediate Failure:** Returns false without predicate evaluation if the `Maybe<TIn>` instance is **None**
- **Chain Termination:** Cannot be chained further (must be last operation in a sequence)

```csharp
Maybe<int> maybeInt1 = Maybe.Some(10);
bool result1 = maybeInt1.If(x => x > 5); // result1 is true.

Maybe<int> maybeInt2 = Maybe.None<int>();
bool result2 = maybeInt2.If(x => x > 5); // result2 is false.
```

Notes:

- Think of this as a combination of "has value" and "value meets requirement"
- For pure **existence checks**, without conditions, use `Maybe<TIn>.IsSome` instead

[^ Back To Top](#what-is-maybet-type)

---

## Where

whenever there is an instance of `IEnumerable<Maybe<TIn>>` you can use this method. Filters a collection of `Maybe<TIn>`
values to include only `Maybe<TIn>.IsSome` instances that satisfy a **specified condition**. Automatically excludes
`Maybe<TIn>.IsNone` values and applies the **predicate** to the unwrapped `Maybe<TIn>.IsSome` values.

Key Behavior:

- **None Exclusion:** All `Maybe<TIn>.IsNone` entries are omitted from results
- **Predicate Filtering:** Only `Maybe<TIn>.IsSome` values matching the condition are retained
- **LINQ-like Syntax:** Designed for parity with standard collection filtering patterns

```csharp
var maybeList = new List<Maybe<int>> 
{
    Maybe.Some(5),
    Maybe.None<int>(),
    Maybe.Some(10)
};
// filtered contains only Maybe.Some(10).
var filtered = maybeList.Where(x => x > 5); 
```

Notes:

- Think of this as combination filter that:

  1. Removes `Maybe<TIn>.IsNone` values
  2. Applies your condition to remaining `Maybe<TIn>.IsSome` values
- Returns `IEnumerable<Maybe<TIn>>` containing only qualifying `Maybe<TIn>.IsSome` instances

[^ Back To Top](#what-is-maybet-type)

---

## `Filter<TIn>`

Applies a condition to a **single** `Maybe<TIn>` instance. Returns the original `Maybe<TIn>.IsSome` instance if it
satisfies the predicate, otherwise returns `Maybe<TIn>.IsNone`.

Key Behavior:

- **Single-Value Operation:** Works on individual `Maybe<TIn>` instances
- **State Transition:** Converts `Maybe<TIn>.IsSome` → `Maybe<TIn>.IsNone` if condition fails
- **No Unwrapping:** Maintains `Maybe<TIn>` type throughout

```csharp
var maybe1 = Maybe.Some(42);
var maybe2 = Maybe.Some(10);
// Returns Maybe.Some(42)
var filtered1 = maybe1.Filter(value => value > 10); 
// Returns Maybe.None<int>()
var filtered1 = maybe1.Filter(value => value > 10); 
```

[^ Back To Top](#what-is-maybet-type)

---

## Filter vs. Where


| Feature          | Filter                           | Where                         |
| ---------------- | -------------------------------- | ----------------------------- |
| Operates On      | Single`Maybe<TIn>`               | `IEnumerable<Maybe<TIn>>`     |
| Return Type      | `Maybe<TIn>`                     | `IEnumerable<Maybe<TIn>>`     |
| None Handling    | Converts Some → None            | Removes None entries          |
| Typical Use Case | Conditionally invalidate a value | Filter collections of Maybe's |

[^ Back To Top](#what-is-maybet-type)

---

## `Flatten<TIn>`

Converts a sequence of `Maybe<TIn>` values into an `IEnumerable<TIn>`, handling `Maybe<TIn>.IsNone` cases through three
strategies as three overloads.

Key Characteristics:

- **Type Conversion:** Always returns `IEnumerable<TIn>` (never contains `Maybe<TIn>` instances)
- **Null Safety:** Handles all `Maybe<TIn>.IsNone` cases explicitly through exclusion or substitution
- **Lazy Evaluation:** All versions preserve LINQ-like deferred execution

**Choosing an Overload:**

```mermaid
graph TD
    A[Need to handle Nones?] --> |No| B[Use Overload 1]
    A --> |Yes| C{Substitution Type?}
    C --> |Fixed Value| D[Use Overload 2]
    C --> |Dynamic Value| E[Use Overload 3]
```

**Overload 1:** Basic Flattening (Excludes `Maybe<TIn>.IsNone`)

```csharp
IEnumerable<TIn> Flatten<TIn>(this IEnumerable<Maybe<TIn>> self)
```

- **Behavior:** Returns only the values from `Maybe<TIn>.IsSome` instances, excluding all `Maybe<TIn>.IsNone` entries
- **Use Case:** When you want to discard missing values entirely.

Example:

```csharp
var maybeList = new List<Maybe<int>> 
{
    Maybe.Some(1),
    Maybe.<int>None(),
    Maybe.Some(3)
};
var result = maybeList.Flatten(); // Output: [1, 3]
```

**Overload 2:** Static Substitute Value

```csharp
IEnumerable<TIn> Flatten<TIn>(this IEnumerable<Maybe<TIn>> self, TIn substitute)
```

- **Behavior:** Replaces `Maybe<TIn>.IsNone` entries with a specified default value
- **Use Case:** When missing values should be represented with a known constant

Example:

```csharp
var maybeList = new List<Maybe<int>> 
{
    Maybe.Some(1),
    Maybe.None<int>(), 
    Maybe.Some(3)
};
var result = maybeList.Flatten(0); // Output: [1, 0, 3]
```

**Overload 3:** Dynamic Substitute Generator

```csharp
IEnumerable<TIn> Flatten<TIn>(this IEnumerable<Maybe<TIn>> self, Func<TIn> substitute)
```

- **Behavior:** Uses a function to generate substitutes for `Maybe<TIn>.IsNone` entries
- **Use Case:** When replacement values need dynamic computation (e.g., time-sensitive values)

Example:

```csharp
var maybeList = new List<Maybe<int>> 
{
    Maybe.Some(1),
    Maybe.None<int>(),
    Maybe.Some(3)
};
var result = maybeList.Flatten(() => 0); // Output: [1, 0, 3]
```

[^ Back To Top](#what-is-maybet-type)

---

## `Reduce<TIn>`

Unwraps a `Maybe<TIn>` instance to a concrete value, providing fallback strategies for `Maybe<TIn>.IsNone` cases. This
method always returns a `TIn` (never a `Maybe<TIn>`), ensuring you get either the contained **value** or an explicit *
*default**. This method has two overloads.

**Key Characteristics:**

- **Final Unwrapping:** Converts `Maybe<TIn>` → `TIn` (removes `Maybe<TIn>` wrapper)
- **Null Safety:** Guarantees a `non-nullable` return (assuming substitute isn't `null`)
- **Cost Control:** Substitute method is never invoked if `Maybe<TIn>.IsSome`

**When to Use Which:**


| Scenario                                        | Choose Overload |
| ----------------------------------------------- | --------------- |
| Simple constant default (e.g., 0, string.Empty) | 1st (Value)     |
| Default requires calculation (e.g., new GUID)   | 2nd (Factory)   |
| Avoid creating unused default objects           | 2nd (Factory)   |

**Overload 1:** Static Fallback Value

```csharp
TIn Reduce<TIn>(this Maybe<TIn> self, TIn substitute)
```

- **Behavior:** Returns the contained value for `Maybe<TIn>.IsSome`, or the provided substitute for `Maybe<TIn>.IsNone`
- **Use Case:** When you have a predetermined **default value** (e.g., 0, string.Empty)

Example:

```csharp
Maybe<int> maybeInt = Maybe.Some(10);
int result = maybeInt.Reduce(0);  // Returns 10 

Maybe<int> maybeNone = Maybe.None<int>();
int noneResult = maybeNone.Reduce(-1);  // Returns -1
```

**Overload 2:** Dynamic Fallback Generator

```csharp
TIn Reduce<TIn>(this Maybe<TIn> self, Func<TIn> substitute)
```

- **Behavior:** Returns the contained value for `Maybe<TIn>.IsSome` instances, or invokes **the substitute function**
  for `Maybe<TIn>.IsNone` instances
- **Use Case:** When the default value requires computation

Example:

```csharp
Maybe<int> maybeNone = Maybe.None<int>();
int result = maybeNone.Reduce(() => DateTime.Now.Second);  // returns current second
```

This unified approach provides consistent unwrapping behavior while offering both eager and lazy fallback strategies.

[^ Back To Top](#what-is-maybet-type)

---

## `Do<TIn>`

Executes specific actions based on whether a `Maybe<TIn>` is an instance of `Maybe<TIn>.IsSome` or `Maybe<TIn>.IsNone` .
Designed for side effects while preserving chain-ability.

**Key Behavior:**

- **Dual Path Handling:** Requires both some and none action parameters
- **Non-Intrusive:** Returns original Maybe<TIn> instance for continued processing
- **Side Effect Focus:** Ideal for logging, notifications, or conditional UI updates

Example 1: Basic Usage

```csharp
Maybe<int> maybeValue = Maybe.Some(42);

maybeValue.Do(
    some: value => Console.WriteLine($"Value received: {value}"),  // Executes
    none: () => Console.WriteLine("No value available")           // Skips
); // Output: "Value received: 42"
```

Example 2: None Case Handling

```csharp
Maybe<string> maybeName = Maybe.None<string>();

maybeName.Do(
    some: name => SendWelcomeEmail(name),
    none: () => ShowError("Profile not found")  // Executes
);
```

Example 3: Chaining in Pipeline

```csharp
GetUserData()
    .Do(
        some: data => AuditAccess(data.UserId),  // Log successful access
        none: () => IncrementMissingDataCounter()  // Track failures
    )
    .Bind(ProcessData)
    .Do(
        some: result => CacheResult(result),
        none: () => ScheduleRetry()
    );
```

**Notes:**

- **Mandatory Handlers:** Both actions must be provided (unlike separate `DoIfSome`/`DoIfNone`)
- **Diagnostic Utility:** Useful for adding observation points in Maybe chains
- **Null Safety:** The `some` action receives the **non-null** wrapped value
- **Chain Position:** Works at any point in a processing pipeline

[^ Back To Top](#what-is-maybet-type)

---

## `DoIfSome<TIn>`

Executes a **synchronous side effect** of `Action<TIn>` only if the `Maybe<TIn>` contains a value. Leaves the original
`Maybe<TIn>` instance unchanged. **Do not use this for asynchronous side effects.**

**Key Behavior:**

- **Conditional Execution:** Action runs if it is an instance of `Maybe<TIn>.IsSome`
- **No Value Return:** Purely for **synchronous side effects** (synchronous logging,synchronous updates)
- **Chain-Friendly:** Returns original `Maybe<TIn>` for continued processing

Example:

```csharp
Maybe<int> maybeInt = Maybe.Some(10);
maybeInt.DoIfSome(x => Console.WriteLine(x));  // Output: 10

// Chaining example
Maybe.Some(5)
    .DoIfSome(x => SaveToDatabase(x))  // Side effect
    .Bind(x => TransformValue(x));     // Continue processing
```

[^ Back To Top](#what-is-maybet-type)

---

## `DoIfNone<TIn>`

Executes a parameterless action **only when** the instance is of type `Maybe<TIn>.IsNone`. Designed for handling missing
values.

**Key Behavior:**

- **Absence Handler:** Executes the provided action if the `Maybe<TIn>` instance is `Maybe<TIn>.IsNone`.
- **No Context Access:** Action doesn't receive any value parameter.
- **Chain Position:** Typically used mid-chain to handle failures.

```csharp
Maybe<int> maybeNone = Maybe.None<int>();
maybeNone.DoIfNone(() => Console.WriteLine("No value."));  // Output: "No value."

// Practical usage
GetUserInput()
    .DoIfNone(() => ShowError("Input required"))  // UI feedback
    .Filter(IsValidEmail); // Continue validation
```

[^ Back To Top](#what-is-maybet-type)

---

## `ValueOrThrow<TIn>`

Unwraps a `Maybe<TIn>` with no **fallback**, throwing an exception if the value is missing. Use cautiously.

**Key Behavior:**

- **Assumed Presence:** Throws `InvalidOperationException` on `Maybe<TIn>.IsNone`.
- **Last-Resort Unwrap:** Prefer `Reduce()` for safer alternatives.
- **Diagnostic Aid:** Useful in contexts where `Maybe<TIn>.IsNone` indicates a code bug.

**When to Use:**

```mermaid
graph LR
    A[Should this code path ever receive `Maybe<TIn>.IsNone`?] --> |No| B[Use `ValueOrThrow`]
    A --> |Yes| C[Use `Reduce`]
```

Example:

```csharp
Maybe<int> maybeInt = Maybe.Some(10);
int value = maybeInt.ValueOrThrow();  // Returns 10

// Risky usage - avoid without explicit checks
var dangerous = Maybe.None<int>().ValueOrThrow();  
// Throws InvalidOperationException
```

This structure maintains technical precision while emphasizing each method's distinct role:

- **DoIfSome/DoIfNone:** Side-effect management
- **ValueOrThrow:** Assertive unwrapping with safety tradeoffs
- **Reduce:** Unwrapping with fallback options

[^ Back To Top](#what-is-maybet-type)

---
