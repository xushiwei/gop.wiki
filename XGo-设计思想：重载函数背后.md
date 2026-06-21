### Overload Funcs

Define `overload func` in `inline func literal` style (see [overloadfunc1/add.xgo](../demo/fullspec/overloadfunc1/add.xgo)):

```go
func add = (
	func(a, b int) int {
		return a + b
	}
	func(a, b string) string {
		return a + b
	}
)

echo add(100, 7)
echo add("Hello", "World")
```

Define `overload func` in `ident` style (see [overloadfunc2/mul.xgo](../demo/fullspec/overloadfunc2/mul.xgo)):

```go
func mulInt(a, b int) int {
	return a * b
}

func mulFloat(a, b float64) float64 {
	return a * b
}

func mul = (
	mulInt
	mulFloat
)

echo mul(100, 7)
echo mul(1.2, 3.14)
```

XGo 设计思想：重载函数背后

不是有多个相同名字的函数，然后有一个聪明的编译器选择了最合适的那一个。
而是有一个名字唯一的函数，它有多个原型，编译器依次匹配这些原型，直到匹配到第一个能够成功匹配的函数。