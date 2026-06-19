我们知道，在 Go 语言的类型中并没有虚函数的概念，所以我们不能在基类中抽象某个方法让派生类去实现它以实现多态。例如，在 C++ 中我们可以：

```cpp
class Game {
public:
   virtual void OnDraw() = 0;
   void Run() { ... }
}

class MyGame : public Game {
    void OnDraw() { ... }
}
```

在 Go 中我们只能这样做：

```go
type Drawer interface {
    OnDraw()
}

class Game struct {
    drawer Drawer
    ...
}

func (g *Game) SetDrawer(drawer Drawer) {
    g.drawer = drawer
}

func (g *Game) Run() {
    ...
}

type MyGame struct {
    Game
    ...
}

func NewMyGame() *MyGame {
    g := new(MyGame)
    g.SetDrawer(g)
    ...
    return g
}

func (g *MyGame) OnDraw() { ... }
```

整体来说，Go 通过 interface 实现多态利大于弊。但是对于这种情况下框架的使用者来说确实会显得有点麻烦。为此 XGo 考虑引入 Template Recv Method 概念来解决。


