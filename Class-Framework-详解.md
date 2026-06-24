一个 class framework 项目通常由一个 project classfile 和多个 work classfile 构成。

### spx class framework：2D 游戏引擎

gox.mod 文件内容如下：

```mod
xgo 1.7

project main.spx Game github.com/goplus/spx/v2 math

class -embed *.spx SpriteImpl
```

它表示：

* 用户的 project classfile 文件名为 main.spx，该 class 自动从 spx.Game 类继承（XGo 没有继承，其实是聚合）。XGo 文件允许有全局代码，这些代码会被自动被放到 MainEntry 的函数内，作为 project classfile 的入口函数。
* 用户的 work classfile 文件名为 *.spx（除 main.spx 外），该 class 自动从 spx.SpriteImpl 类继承。XGo 文件允许有全局代码，这些代码会被自动被放到 Main 的函数内，作为 work classfile 的入口函数。其中 `-embed` 表示这些 work classfile 会被自动嵌入到 project classfile 中。

例如，假设有一个 ”飞机大战“ 游戏，它可能有如下这些代码文件：

* main.spx // 游戏主入口
* Bullet.spx // 子弹
* Enemy.spx // 敌机
* MyAircraft.spx // 我的飞机，玩家操作的对象

转化为 Go 代码后的关键代码如下：

// main.spx 相关

```go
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
```
