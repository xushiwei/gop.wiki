在以上 DSL 规格基础上，写一个新的 DSL NodeSet 实现规范。包括：

- ns.name 或 ns."elem-name" 对应 (NodeSet).XGo_Elem(name string) NodeSet
- ns.* 对应 (NodeSet).XGo_Child() NodeSet
- ns[index] 对应 (NodeSet).XGo_Index(index IndexType) NodeSet
- `ns.**.name` 或 `ns.**."elem-name"` 或 `ns.**.*` 对应 (NodeSet).XGo_Any(name string) NodeSet
- ns.$name 或 ns.$"attr-name" 对应 (NodeSet).XGo_Attr__0(name string) ValueType 以及 (NodeSet).XGo_Attr__1(name string) (val ValueType, err error)
- ns.method(args) 和普通的 XGo Method 一致
- ns._method(args) 除了函数名为 XGo_method，其他和普通 Method 也一样
- 对 for..in 的支持（包括 list comprehesion），实际上是因为实现了 (NodeSet).XGo_Enum() iter.Seq[NodeSet]。注意返回的是 iter.Seq[NodeSet] 而非 iter.Seq[Node]，这使得 for..in 语句得到的 val 仍然可以用 NodeSet 的所有语法。
- ns@name 或 ns@"elem-name" 对应 (NodeSet).XGo_Select(name string) NodeSet
- ns@cond，其中 cond 可能是 fn(args) 或 (expression)，它的实现由编译器提供。编译器会将 ns@cond 转换为：

```go
NodeSet_Cast(func(__xgo_yield func(NodeType) bool) {
    ns.XGo_Enum()(func(self NodeSet) bool {
        if cond {
            if __xgo_val, __xgo_err := self.XGo_first(); __xgo_err == nil {
                if !__xgo_yield(__xgo_val) {
                    return false
                }
            }
        }
        return true
    })
})
```

这里 NodeSet_Cast(seq func(func(NodeType) bool)) NodeSet 以及 (NodeSet).XGo_first() (NodeType, error) 需要由 NodeSet 的实现者提供。
