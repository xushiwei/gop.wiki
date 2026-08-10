在 XGo 语言中，我们可能会看到这样的代码：

```go
times 3, => {
    ... // 循环执行这些代码3次
}

forEver => {
    ... // 无限循环执行这些代码
}

onKey KeySpace, => {
    ... // 按空格键时执行这些代码
}
```

现在我们希望在特定的 classfile 中它们可以简写为：

```go
times 3 {
    ... // 循环执行这些代码3次
}

forEver {
    ... // 无限循环执行这些代码
}

onKey KeySpace {
    ... // 按空格键时执行这些代码
}
```

这个特性我们把它叫做 `Auto Lambda`。

要激活该特性，我们首先要在期望激活该特性的 classfile 对应的 gox.mod 文件中加入以下指令：

```
autolambda times(1), forEver(0), onKey(1)
```

它告诉 XGo 的 parser，给 times, forEver, onKey 命令开启 `Auto Lambda` 功能。这些命令后 () 的内容记录的是这些命令除了最后的 Lambda 之外其他的参数个数。

请用英文 markdown 格式给 `Auto Lambda` 撰写一份 Proposal。
