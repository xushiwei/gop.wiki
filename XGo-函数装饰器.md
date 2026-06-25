给 XGo 语言增加装饰器功能，类似 python，但是改为编译阶段完成。例如：

func Retry(times int, fn func()) { ... }

@retry(3)
func Foo(arg1 ArgT1, arg2 argT2, ...) (ret1 RetT1, ret2 RetT2, ...) { ... }

编译后原始的 Foo 会改名（比如叫 _xgo_Foo），装饰后的 Foo 如下：

func Foo(arg1 ArgT1, arg2 argT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    Retry(3, func() { ret1, ret2, ... = _xgo_Foo(arg1, arg2, ...) })
}

装饰器的查找范围：1）在函数所在的 package 内找；2）如果函数在 classfile 中，那么到该 classfile 所属的 class framework 对应的 package 找。