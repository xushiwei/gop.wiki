LLGo 提供了 Go 对 C/C++ 开源项目原生支持能力。我们做了这样一些工作：

* llgo 支持通过 //go:linkname 或 //llgo:link 直接在 Go 里面直接引用一个 C/C++ 函数。
* llar 基于 XGo class framework 定义了一种 formula，失效了类似 conan 对 C/C++ 开源项目 Hub。它支持 llar install user/repo 或 llar install domain/repo 或 llar install domain/user/repo 来安装一个 C/C++ 开源项目的分发包（bin + lib + include）。这里 user/repo 假设是 github 托管的项目，项目主页是 github.com/user/repo。而 domain/repo 或 domain/user/repo 是非 gihub 托管项目，项目主页是 domain/repo 或 domain/user/repo。
* llcppg 支持对 C/C++ include 文件分析，自动生成对应的 Go package。大部分情况下，生成的 Go package 是独立的，并不依赖 C/C++ include 文件，但 inline 函数是例外，llcppg 会在 _wrap 目录下生成 inline 函数的 C wrapper（对于简单的 inline 函数，llcppg 会直接生成对应的 Go 代码，但是复杂 inline 函数会做 C wrapper）。从自洽的角度，在存在 _wrap 的情况下，Go package 最好也包含所有 include 文件，可以放在 include 或 _wrap/include 下，详细规范待定）。
* 创建了 github.com/llarhub 这个组织，并注册了 llar.io 域名。我们计划用 github.com/llarhub/proj 和 llar.io/proj 唯一确定一个项目，也就是说 proj 是 user/repo，domain/repo 或 domain/user/repo 的短名。llar install 也支持基于短名来安装 C/C++ 项目：llar install proj，它等价于 llar install llar.io/proj。

现在我们需要进一步完善这个工作。目标是要实现：

* 用户无需主动 llar install 来安装 C/C++ 开源项目的分发包（bin + lib + include）。用户只需要 go get 或 llar get 该项目，茹：go get llar.io/zlib（这完全兼容 Go 程序员既有的习惯），然后就可以 llgo build/install/test 自己依赖 zlib 的代码了。llgo 在编译时，会自动执行 llar install 安装必要的依赖。

在 llgo build/install/test 发现依赖 llar.io/zlib 后发生哪些事情？

* go get llar.io/zlib（而 llar.io/zlib 的物理位置是 github.com/llarhub/zlib，最终到这里下载了 Go package）
* 在 link 阶段会调用 llar install llar.io/zlib 得到 C/C++ 开源项目的分发包（只需要 bin + lib，不需要 include）。
