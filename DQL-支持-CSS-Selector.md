考虑让 dql 支持部分常见但是和 dql 自身不太冲突的 CSS Selector 语法。例如，考虑 ns."div.foo" 等价于 ns.div@($class == "foo")，ns."div#foo" 等价于 ns.div@($id == "foo")。请给出相对完整的建议。

<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">CSS 选择器语法速查</h3>
<pre class="overflow-x-auto w-full px-2 mb-6">
类型 | 语法示例 | 说明
-- | -- | --
标签选择器 | div | 匹配所有 <div> 元素
ID 选择器 | #main | 匹配 id="main" 的元素
Class 选择器 | .btn | 匹配 class="btn" 的元素
属性选择器 | [type="text"] | 匹配 type="text" 的元素
属性存在 | [disabled] | 匹配有 disabled 属性的元素
属性前缀 | [href^="https"] | 属性值以 https 开头
属性后缀 | [src$=".png"] | 属性值以 .png 结尾
属性包含 | [class*="icon"] | 属性值包含 icon
后代 | div span | div 内部所有 span
子元素 | ul > li | ul 的直接子 li
相邻兄弟 | h1 + p | 紧跟 h1 后的 p
通用兄弟 | h1 ~ p | h1 之后所有兄弟 p
伪类 | :nth-child(2) | 第 2 个子元素
伪类 | :not(.disabled) | 排除某类元素
多选 | h1, h2, h3 | 同时匹配多个
组合 | div.card > .title | 组合使用
</pre>