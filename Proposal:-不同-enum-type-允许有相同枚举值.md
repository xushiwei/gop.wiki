前面我们已经有 [Proposal: Simplified Enum Type Declaration](https://github.com/goplus/xgo/issues/2751) 提案实现了 enum type：

```go
type Identifier const (
    Name1 [= Expr1]
    Name2 [= Expr2]
    ...
)
```

- `Identifier` becomes a new named type.
- Each `Name` becomes a constant of type `Identifier`.
- `Expr` follows the same rules as ordinary `const` declarations, including
  `iota` support and the "repeat previous expression" shorthand:

```go
type Weekday const (
    Sunday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)
```

This expands to underlying type `int` (the default type of `iota`) and is
equivalent to:

```go
type Weekday int

const (
    Sunday Weekday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)
```

现在我们希望多个 enum type 允许有相同的枚举值，如下面例子中的 None：

```go
type RepeatMode const (
    None    = ""
    Once    = "Once"
    Daily   = "Daily"
    Weekly  = "Weekly"
    Monthly = "Monthly"
    Yearly  = "Yearly"
)

type MonthlyRepeatOnDay const (
    None       = ""
    Sunday     = "Sunday"
    Monday     = "Monday"
    Tuesday    = "Tuesday"
    Wednesday  = "Wednesday"
    Thursday   = "Thursday"
    Friday     = "Friday"
    Saturday   = "Saturday"
    Day        = "day"
    Weekday    = "weekday"
    WeekendDay = "weekend day"
)
```

但是这样是不合法的：

```go
type RepeatMode const (
    None = "none"
)

type MonthlyRepeatOnDay const (
    None = "no repeate"
}
```
