# 以后怎么更新网站

网站地址：https://liliangnike.github.io/  
源码目录：`C:\Work\Programming\blog`  
不用买服务器。改 Markdown → `git push` → 一两分钟后网页更新。

作者名显示为 **liliangnike**。不要把文章文件名起成和标签完全一样（例如不要叫 `c-cpp.md`），否则构建会失败。

---

## 每次更新：按这个做

### 1. 打开目录，先拉最新

PowerShell：

```powershell
cd C:\Work\Programming\blog
git pull
```

### 2. 写新文章（或改旧文章）

**新文章：** 在 `content\posts\` 下新建一个 `.md` 文件。文件名用英文短横线，例如 `sip-invite-ack.md`。

文件开头必须是这样（两行 `---` 之间是头信息，下面才是正文）：

```markdown
---
title: "文章标题，会显示在网页上"
date: 2026-12-25T20:00:00+08:00
draft: false
tags: ["voip"]
---

这里开始写正文，用 Markdown。
```

- `draft: false` 才会出现在网上。`true` 表示草稿，不发布。
- `date` 改成你写的当天时间。
- `tags` 决定进哪个顶部菜单，可以写多个：

| 顶部菜单 | 标签必须写成 |
|---|---|
| C / C++ | `c-cpp` |
| VoIP | `voip` |
| Qt | `qt` |
| Embedded Linux | `embedded-linux` |

例子：一篇既讲 RTP 又讲 Linux socket：

```yaml
tags: ["voip", "embedded-linux"]
```

**改旧文章：** 直接打开 `content\posts\` 或 `content\about.md` 修改即可。`about.md` 是 About 页。

**改首页那两句介绍：** 打开根目录 `hugo.yaml`，改 `homeInfoParams` 下面的 `Title` 和 `Content`。

### 3. 提交并推送到 GitHub

```powershell
cd C:\Work\Programming\blog
git add content
git status
git commit -m "Add post: 文章标题"
git push
```

如果改了 `hugo.yaml` 或 About，把对应文件也 `git add` 进去。

### 4. 等网上更新

1. 打开 https://github.com/liliangnike/liliangnike.github.io/actions  
2. 最新一条 **Deploy Hugo site to Pages** 变成绿勾（大约 1～2 分钟）。  
3. 刷新 https://liliangnike.github.io/ （必要时 Ctrl+F5 强刷）。

不要提交 `public\` 文件夹（生成结果由 GitHub 自动做）。

---

## 可选：本机先看一眼再推

电脑上已经安装 Hugo，并且 `hugo version` 能跑时：

```powershell
cd C:\Work\Programming\blog
hugo server -D
```

浏览器打开 http://localhost:1313/ 。看完那个窗口里 `Ctrl+C` 停掉。  
没装 Hugo 也可以，直接 push，用 GitHub 预览网上的结果。

---

## 复制用的空模板

把下面存成 `content\posts\你的英文短名.md`：

```markdown
---
title: "标题"
date: 2026-12-25T20:00:00+08:00
draft: false
tags: ["voip"]
---

正文从这里开始。
```

把 `tags` 换成 `c-cpp` / `voip` / `qt` / `embedded-linux` 之一或几个。

---

## 常见问题

| 现象 | 处理 |
|---|---|
| push 了网站没变 | 看 Actions 是不是还在转圈或红叉；绿了再强刷浏览器 |
| 文章网上看不到 | 头信息里是不是 `draft: true`；标签是不是写错 |
| Actions 红叉，提示 ambiguous / GetPage | 文章文件名不要和标签相同（不要 `voip.md`、`qt.md`、`c-cpp.md`） |
| 只想改 About | 编辑 `content\about.md`，然后 `git add` / `commit` / `push` |

Git 提交时作者用 GitHub 账号 **liliangnike** 即可（本仓库以往提交已按这个身份）。
