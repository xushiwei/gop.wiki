这是老版本的 DTL（Domain‐Specific Text Literals）文档：doc/domian-text-lit.md。

有如下重要更新：

* 除了 TPL，其他所有内置的 DTL 都在 encoding 目录下，目录名即为 DTL 名。当前支持的 DTL 列表：csv, json, yaml, html, xml, regexp, regexposix, golang, xgo, fs。
* 使用 html DTL 之前需要用户 import "golang.org/x/net/html"，以后不需要了。
* 与 DQL（DOM Query Language）的关系：很多 DTL 会得到一个 DOM，例如：json、yaml、xml、golang、xgo、fs。他们虽然通常不是 DQL 需要的 NodeSet，但是可以理解为只包含了单一根节点的 NodeSet，所以这些 DOM 也支持了 NodeSet 的 Query 操作，包括 ns.* 和 ns.** 等。所以你会看到我们可以直接 query 一个 DQL，而无需将它们先转换为 DQL 的 NodeSet。当然这里有一个特例是 fs DQL，它得到的结果直接就已经是 NodeSet 了。例如 fs\`.` 代表只包含当前目录的 NodeSet。
* 各类 DQL 都可以补充一下用法上的例子。尤其是 html、golang、xgo、fs 都是新增的，可以重点写。

