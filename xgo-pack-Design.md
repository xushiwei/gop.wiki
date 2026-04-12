为了配置的解耦，XGo 的一些 classfile 的采用了分离式的配置设计，比如 spx 的配置文件有：

* assets/index.json: 游戏级（包括Stage，舞台级）的配置
* assets/sprites/<SpriteName>/index.json: 某个精灵的配置
* assets/sounds/<SoundName>/index.json: 某个声音的配置

但是从加载效率的角度，我们希望配置文件是一个大文件，而不是散落在各处。于是就有了 xgo pack 命令。它的行为是：

遍历目录树，找到所有最顶层的 index.json 文件，以它们为根合并该子目录树下的所有 index.json 为一个 index_pack.json。对于 spx，它的位置位于 assets/index_pack.json，内容如下：

```
{
  // index.json 的内容，classfile 的设计者需要保证 index.json 的第一层子节点不会包含 sprites 和 sounds 字段
  sprites: {
    <SpriteName1>: {
      // sprites/<SpriteName1>/index.json 的内容
    }
    <SpriteName2>: {
      // sprites/<SpriteName2>/index.json 的内容
    }
  }
  sounds: {
    <SoundName1>: {
      // sounds/<SoundName1>/index.json 的内容
    }
    <SoundName2>: {
      // sounds/<SoundName2>/index.json 的内容
    }
  }
}
```

