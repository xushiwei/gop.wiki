Proposal: Type as Arguments (based on generic)

在 Go 语言中假设有一个泛型函数 foo，原型为：

```go
func foo[T1 I1, T2 I2, ..., Tm Im, ..., Tn In](arg1 ArgT1, arg2 ArgT2, ...)
```

其中 T1, T2, ..., Tm 类型参数在函数调用时无法推导，而 Tm+1, ..., Tn 可以被推导。那么函数调用时用户需要主动提供类型参数，语法为 `foo[T1, T2, ..., Tm](arg1, arg2, ...)`。这个语法对初学者来说并不友好，我们希望在 XGo 中支持把它写作 `foo(T1, T2, ..., Tm, arg1, arg2, ...)`。但是为了降低这个特性的影响面，我们并不希望对所有的泛型函数都支持这样做，而是让函数 foo 的名字带上 XGox_ 前缀，即：

```go
func XGox_foo[T1 I1, T2 I2, ..., Tm Im, ..., Tn In](arg1 ArgT1, arg2 ArgT2, ...)
```

调用它时写作：

```go
foo(T1, T2, ..., Tm, arg1, arg2, ...)
```

或：

```go
foo T1, T2, ..., Tm, arg1, arg2, ...
```
