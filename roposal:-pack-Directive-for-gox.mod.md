写一个 propsal（用英文 markdown 文件以供下载），给 gox.mod 增加新的指令：

```
pack directory
```

在 xgo run 一个 XGo 项目时，如果该项目的 gox.mod 里面有 pack 指令，那么 xgo 在运行项目前会先在 directory 目录（相对 go.mod 所在目录的位置）执行 xgo pack 指令生成 index_pack 配置文件。
