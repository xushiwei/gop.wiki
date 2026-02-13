准备在 XGo 中引入 dql（DOM Query Language），一种通用的 DOM 查询文法，适用但不限于 json、yaml、html、xml、Go AST、XGo AST、file system 等等。它涉及以下概念：

* NodeSet：节点集（ns NodeSet）。Query 操作的输入输出都是 NodeSet。通常刚 Query 初始节点集只有根节点，不妨叫 doc NodeSet。
* Child：子节点。节点之间通过父子关系形成树。子节点可通过 ns.name 语法访问。允许有 - 出现在节点名（例如 elem-name）中，此时通过 ns."elem-name" 访问。可以通过通配语法（即 `ns.*`）来选择任意子节点。还可以通过 `ns.**.name` 查询 ns 子树下任意层级中名为 name 的节点。
* Select：节点筛选。语法为 `ns@cond`。例如 `user@($age < 18)` 表示筛选所有年龄小于 18 岁的用户。cond 可能是：
  - `fn(args)` // 返回 bool 的函数调用
  - `(condExpr)` // () 表达式
  - `name` 或 `"elem-name"` // 传入节点名，而不是一个 bool 表达式，它表示只选择相应名字的节点
* Attr：属性（节点自身携带的数据）。通过 ns.$name 语法访问。同样允许有 - 出现在属性名中，此时通过 ns.$"attr-name" 访问。
* Text：文本（节点除 Attr 外携带的典型数据）。通过 `ns._text` 访问。这类内容可以有若干，Text 只是一个例子，`_` 开头的名字保留给 Attr 之外的数据访问。如果子节点名以 _ 开头，需要带上 " 来访问，例如 node."_text" 代表是一个名为 _text 的子节点名，而非 Text。
