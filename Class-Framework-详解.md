一个 class framework 项目通常由一个 project classfile 和多个 work classfile 构成。

## spx class framework：2D 游戏引擎

该 class framework 位于 github.com/goplus/spx，其中的 gox.mod 文件内容如下：

```go.mod
xgo 1.7

project main.spx Game github.com/goplus/spx/v2 math

class -embed *.spx SpriteImpl
```

它表示：

* 用户的 project classfile 文件名为 `main.spx`，该 class 自动聚合 spx.Game 类（相当于继承）。XGo 文件允许有全局代码，这些代码会被 XGo 编译器放到 MainEntry 的函数内，作为 project classfile 的入口函数。
* 用户的 work classfile 文件名为 `*.spx`（除 main.spx 外），该 class 自动聚合 spx.SpriteImpl 类。全局代码被 XGo 编译器放到 Main 的函数内，作为 work classfile 的入口函数。其中 `-embed` 表示这些 work classfile 会被自动嵌入到 project classfile 中。

例如，假设有一个 ”飞机大战“ 游戏，它可能有如下这些代码文件：

* main.spx // 游戏主入口
* Bullet.spx // 子弹
* Enemy.spx // 敌机
* MyAircraft.spx // 我的飞机，玩家操作的对象

转化为 Go 代码后的关键代码如下：

```go
// main.spx 相关

type Game struct {
    spx.Game // 基类
    Bullet     *Bullet
    Enemy      *Enemy
    MyAircraft *MyAircraft
}

func (this *Game) MainEntry() { ... }
func (this *Game) Main() {
    ... // 创建 bullet, enemy, myAircraft 实例
    spx.XGot_Game_Main(this, bullet, enemy, myAircraft)
}

// Bullet.spx 相关

type Bullet struct {
    spx.SpriteImpl // 基类
    *Game // project 实例
    ...
}

func (this *Bullet) Main() { ... }

// Enemy.spx 相关

type Enemy struct {
    spx.SpriteImpl // 基类
    *Game // project 实例
    ...
}

func (this *Enemy) Main() { ... }

// MyAircraft.spx 相关

type MyAircraft struct {
    spx.SpriteImpl // 基类
    *Game // project 实例
    ...
}

func (this *MyAircraft) Main() { ... }

// 全局入口

func main() { // 只是一个平庸入口，真正代码在 (*Game).Main 函数，它由 XGo 自动合成
    new(Game).Main()
}
```

这些代码怎么串联的？关键是由该 class framework 提供的 XGot_Game_Main 函数，它是基于 XGo 的 [Template Recv Method](https://github.com/goplus/xgo/blob/main/doc/template-recv-method.md) 功能为 spx.Game 类实现的 Main 方法。其原型为：

```go
func XGot_Game_Main(game Gamer, sprites ...Sprite)
```

这个原型的意思是：project classfile 类型满足 Gamer 接口，而所有 work classfile 都满足 Sprite 接口。XGo 编译器根据它的规格会自动合成出 (*Game).Main 函数，它的逻辑如下：

* 创建所有的 work classfile 实例，也就是 new(Bullet), new(Enemy) 以及 new(MyAircraft)；
* 如果 class 指定了 -embed 参数（对 spx 来说确实如此），初始化 project classfile（即 Game 类）中的 Bullet, Enemy, MyAircraft 变量；
* 调用 XGot_Game_Main(this, bullet, enemy, myAircraft)。

XGot_Game_Main 做了什么？这个就是游戏引擎内部的事情了，无非是为每一个 sprite 加载资源，调用其 Main 函数执行业务代码等等。

类似的 class framework 挺多，例如：

### cobra class framework: 命令行工具

该 class framework 位于 github.com/goplus/cobra，其中的 gox.mod 文件内容如下：

```go.mod
xgo 1.7

project *_app.gox App github.com/goplus/cobra/xcmd

class -prefix=Cmd_ *_cmd.gox Command
```

它表示：

* 用户的 project classfile 文件名为 `*_app.gox`，该 class 自动聚合 xcmd.App 类。全局代码被放到 MainEntry 的函数内，作为 project classfile 的入口函数。
* 用户的 work classfile 文件名为 `*_cmd.gox`，该 class 自动聚合 xcmd.Command 类。全局代码被放到 Main 的函数内，作为 work classfile 的入口函数。其中 `-prefix=Cmd_` 表示这些 work classfile 的类名会被自动加 Cmd_ 前缀。例如 `run_cmd.gox` 这个 classfile 类名正常应该叫 `run`，现在编译器会将其类名取为 `Cmd_run` 而非 `run`。

而 xcmd.App 类的 Main 函数原型为：

```go
func XGot_App_Main(app iAppProto, cmds ...iCommandProto)
```

这个原型的意思是：project classfile 类型满足 iAppProto 接口，而所有 work classfile 都满足 iCommandProto 接口。

到此位置，和 spx 差别不大，但是我们看 iCommandProto 接口：

```go
type iCommandProto interface {
    ...
    Main(fname string)
}
```

它的特殊之处在于它定义了 work classfile 的 Main 函数的原型（XGo 编译器会去理解这一点）。最后，`run_cmd.gox` 这个 classfile 生成的代码大体为：

```go
type Cmd_run struct {
    xcmd.Command
    *xcmd.App
    ...
}

func (this *Cmd_run) Main(_xgo_arg0 string) {
    this.Command.Main(_xgo_arg0) // 先调用积基类的 Main 函数
    ...
}
```

不止如此，XGo 编译器也允许我们定义 project classfile 的 MainEntry 规格，逻辑和 work classfile 的 Main 函数自定义类似。

### yap class framework：Web 开发

该 class framework 位于 github.com/goplus/yap，其中的 gox.mod 文件内容如下：

```go.mod
xgo 1.7

project *.yap AppV2 github.com/goplus/yap

class *.yap Handler
```

而 yap.AppV2 类的 Main 函数原型为：

```go
func XGot_AppV2_Main(app AppType, handlers ...iHandlerProto)
```

而 iHandlerProto 是这样的：

```go
type iHandlerProto interface {
    ...
    Main(ctx *Context)
}
```

它和 cobra 类似，也自定义了 Main 函数的规格。

## mcp class framework: MCP Server 框架

该 class framework 位于 github.com/goplus/mcp，其中的 gox.mod 文件内容如下：

```go.mod
xgo 1.7

project *_mcp.gox MCPApp github.com/goplus/mcp/server

class *_res.gox ResourceApp ResourceProto
class *_tool.gox ToolApp ToolProto
class *_prompt.gox PromptApp PromptProto
```

它表示：

* 用户的 project classfile 文件名为 `*_mcp.gox`，该 class 自动聚合 server.MCPApp 类。全局代码被放到 MainEntry 的函数内，作为 project classfile 的入口函数。
* 用户的 work classfile 分为 3 类，有不同的文件名范式。其中：
  * Resource 类 work classfile 文件名为 `*_res.gox`，该 class 自动从 server.ResourceApp 类继承。由于有多种 work classfile 类型，所以 `gox.mod` 中的 class 指令比常规多了一个参数 ResourceProto，表示这一类 work classfile 支持的协议。
  * Tool 类 work classfile 文件名为 `*_tool.gox`，该 class 自动从 server.ToolApp 类继承。class 指令多了 ToolProto 参数，作为此类 work classfile 支持的协议。
  * Prompt 类 work classfile 文件名为 `*_prompt.gox`，该 class 自动从 server.PromptApp 类继承。class 指令多了 PromptProto 参数，作为此类 work classfile 支持的协议。

由此产生变化最大的是 server.MCPApp 类的 Main 函数原型：

```go
func Gopt_MCPApp_Main(app iAppProto, resources []ResourceProto, tools []ToolProto, prompts []PromptProto)
```

它不再像之前那些 class framework 那样用不定参数传入所有的 work classfile 实例，而是按 work 种类分组传入。
