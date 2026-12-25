---
title: "站点说明：板块怎么用"
date: 2026-12-25T10:05:00+08:00
draft: false
tags: ["c-cpp", "voip", "qt", "embedded-linux"]
---

这是框架站的第一篇，用来占住菜单。之后每写一篇正式笔记，打上对应标签即可出现在顶部板块里。

| 菜单 | 标签（写在文章头） | 打算放什么 |
|---|---|---|
| C / C++ | `c-cpp` | 语言、内存、构建、小库 |
| VoIP | `voip` | SIP、SDP、RTP、ONT 语音应用层 |
| Qt | `qt` | Widgets、信号槽、CMake、小实验 |
| Embedded Linux | `embedded-linux` | 用户态、交叉编译、调试 |

一篇文章可以打多个标签。例如既讲 RTP 又讲 Linux socket，就同时写 `voip` 和 `embedded-linux`。

本地预览：

```powershell
cd C:\Work\Programming\blog
hugo server -D
```

满意后 `git add` / `commit` / `push`，等 GitHub Actions 绿灯，https://liliangnike.github.io/ 会更新。
