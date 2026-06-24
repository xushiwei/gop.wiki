## Class Framework

### Class Framework 的宏观结构

正常情况下，XGo Class Framework 由一个 Project Classfile 和多个 Work Classfile 构成。

Project Classfile 通常有 Main 和 MainEntry 方法。其中 MainEntry 是用户代码的入口。而 Main 函数则是整个 Class Framework 的入口，它如何工作下文详细展开。

Work Classfile 也有 Main 函数，它是这类 Classfile 用户代码的入口。 

Main 函数由它的基类（不妨叫它 Project BaseClass）亦即框架设计者提供（基于 XGo 的 Template Recv Method 方式）。