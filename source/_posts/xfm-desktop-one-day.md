---
title: 把 xfmpress 装进一个窗口：XFM Desktop 的一天
date: 2026-12-18 10:05:00
updated: 2026-12-18 10:05:00
categories: 作品
tags:
- 作品
- 开源
- xfmpress
- Go
- Wails
- 桌面应用
---

# 把 xfmpress 装进一个窗口：XFM Desktop 的一天

> 一个用 Go + Wails v2 包住 xfmpress CLI 的原生桌面工作台：扫站点、建站、写作、构建、预览、装主题、部署，全在图形界面里完成，终端可以关掉

仓库：[**github.com/xfm0797/xfm**](https://github.com/xfm0797/xfm) 的 `go-xfmpress` 分支 `desktop/` 目录（v1.1.0，2026-12-17 发布）

---

## 一、初衷：引擎够快，但最后一公里在终端里

xfmpress 是我自己写的静态站点生成器——零依赖、单文件 CLI，1000 篇文档冷构建六秒多。对写惯了命令行的人是享受，但它要面对一个现实：**真正想写博客的人，卡在装 Node、记命令、切目录这三道门槛上**。

这个矛盾我并不陌生。此前做过 **HexoManager**（Tauri + React + Rust）和 **HexoDesk**（Go + Wails v2），两个项目回答的是同一个问题的两面：博客引擎的桌面外壳，到底该多重？

XFM Desktop 是第三个答案，而且路线更激进：

- **不重写业务逻辑**。xfmpress CLI 已经把建站、构建、部署都做对了，桌面端只做一件事——把命令调用包装成按钮。业务层在 `internal/app`，CLI 封装在 `internal/xfm`，最终执行 `node bin/xfm.js`。
- **不引入前端框架**。界面是原生 HTML/CSS/JS，`frontend/build.js` 只把三个文件复制进 `dist/` 供 `go:embed` 嵌入，没有 npm 构建链、没有 Vite。
- **不绑定单一入口**。同一份前端既能跑在 Wails 原生窗口里（走 `window.go.main.App` 绑定），也能在普通浏览器里调试（回退到 `fetch('/api/...')`）。

一句话：给一台已经能跑的引擎，配一个不用碰方向盘就能开车的驾驶舱。

## 二、技术选型：Wails v2，以及一个当天就推翻的开局

开工时写的不是 Wails，而是一个 **localhost 浏览器壳**——Go 起一个本地服务，用系统浏览器当界面。第一版当天 07:03 提交，两小时后（07:54）就被整个换掉了：

| 维度 | localhost 浏览器壳 | Wails v2 原生窗口 ✅ |
| --- | --- | --- |
| 窗口归属 | 系统浏览器，地址栏和标签页都在 | 操作系统原生窗口，自绘标题栏、可无边框 |
| 绑定调用 | 全靠 HTTP 往返 | `window.go.main.App.*` 直接调 Go 方法，像调 Promise |
| 分发体验 | 像打开一个本地网页 | 双击 exe 就是应用，和 dmg / AppImage 一样 |

换成 Wails 的代价是引入了一个直接依赖 `github.com/wailsapp/wails/v2 v2.17.3`——但 go.mod 里除它之外全是 Wails 自己的间接依赖，业务代码依然是零第三方库。这个取舍很划算：一个桌面工具，窗口的"原生感"比依赖表干净更重要。

前端仍然零构建：`frontend/` 下就是 `index.html`、`style.css`、`app.js`，加上一个 `build.js` 负责复制到 `dist/`。`wails dev` 时由 `dev-server.js` 提供热重载，`wails build` 时资源被 `go:embed` 编进单个可执行文件。

## 三、进展：一天，10 个提交，两个版本

这是这个项目最夸张的地方——**从第一行代码到 v1.1.0，全部发生在 2026-12-17 这一天**：

| 项 | 数值 |
| --- | --- |
| 提交数 | **10 个**（首提 15:03 → 末提 18:52，约四小时） |
| 版本 tag | **desktop-v1.0.0、desktop-v1.1.0**（同日连发） |
| Go 代码 | **21 个文件，3,404 行**（入口层 196 + 业务层 2,516 + CLI 封装 672） |
| 前端代码 | **源码 5 文件 1,550 行** + 嵌入副本 3 文件 1,495 行 |
| Go 测试 | **23 个测试函数**（站点发现、配置字段替换、路径越界、部署校验、HTTP 路由等） |
| 直接依赖 | **1 个**：Wails v2.17.3（其余均为其间接依赖） |

四个功能提交勾出主线：

1. **15:03 · 第一版**：Go 单文件壳 + 内嵌界面，站点发现、构建、清理、新建、预览进程管理、CLI 定位，零第三方 Go 依赖、无 CGO；
2. **15:54 · 换 Wails**：浏览器壳整体重构为原生窗口，导出业务层并绑定，加入 dev server、wails.json 与嵌入资源，HTTP 模式保留作浏览器调试；
3. **17:24 · 站点管理**：配置与内容在线编辑、无边框标题栏、窗口按钮走 Wails runtime（未注入时回退到 Go 绑定）；
4. **18:52 · v1.1.0**：启动自动装工具链、内容删除、部署设置表单、一键部署。

中间还穿插了品牌图标（沿用 xfmpress 青绿到蓝的对角渐变与 2×2 点阵标志）、官网入口、五平台 Release CI，以及 CI 里的两个真实坑：Ubuntu 24.04 只有 webkit2gtk-4.1，构建要传 `webkit2_41` tag；macOS 产出的是 `.app` bundle 而非裸二进制，得先移动再打包。

## 四、关键设计：把 CLI 当成一条可以信赖的传送带

架构是一条四层单向链，每一层都能单独测试：

```
Wails 原生窗口 → app.go 绑定层 → internal/app 业务层 → internal/xfm → node bin/xfm.js
```

几个值得单独说的决定：

- **CLI 定位有优先级**：显式 hint → 工作区 → PATH → npm global。启动时后台自检 Node 与 xfmpress，缺 Node 就用 winget / choco（Windows）或 Homebrew（macOS）装 LTS，缺 xfmpress 就用同一个 node 跑 `npm-cli.js install -g xfmpress`，不依赖 PATH 刷新。Linux 只提示手动安装。
- **读写一律过 `siteFile` 路径校验**：内容文件必须落在 `content/`（或配置的内容目录）下且只能是 `.md`；配置文件只允许站点根部的已知文件名。这一层在测试里专门有 `TestSiteFileRejectsTraversal` 守着。
- **包安装只认官方前缀**：`xfmpress-theme-*` / `xfm-plugin-*`，`npm install --no-audit --no-fund`，超时三分钟，不经 shell——把命令注入的风险掐在入口。
- **配置原位替换**：站点设置、部署设置只改写配置里对应的字段或 `deploy` 块，不整文件重写；含表达式的字段提示用全文编辑，避免正则改坏配置格式。

## 五、功能闭环：从新建站点到一键部署

首页列出工作目录及一级子目录里识别到的站点（`xfm.config.*` 或 `package.json` 的 `xfm` 字段）。选中一个站点后，常用动作都在手边：

- **新建 / 构建 / 清理**：分别调 `xfm create`、`xfm build`、`xfm clean`，命令输出在底部抽屉里看；
- **写作**：`xfm new post|page|draft` 建好文件立刻弹出编辑器，`Ctrl+S` 写回磁盘，未保存关窗会提示；内容管理页列出全部 Markdown，可编辑、可删除（二次确认）；
- **预览**：`xfm dev` 从 4173 起自动找空闲端口，用系统浏览器打开，随时可停；
- **主题 / 插件**：输入短名如 `butterfly`、`rss` 就能 `npm install` 到站点，已装包可一键启用或卸载；
- **部署**：设好 `git`（仓库、分支、提交信息）或 `local`（目标目录、是否保留多余文件），首页一键执行 `xfm deploy`，支持试运行和强制推送；
- **杂项**：站点信息、打开目录、配置文件全文编辑、设置工作目录与 CLI 路径、标题栏地球图标直达官网。

Wails 绑定方法共 23 个（从 `GetState()` 到 `WindowToggleMaximise()`），业务层在 `internal/app/server.go` 还暴露了等价的 HTTP API，浏览器调试时不用重新编译。

## 六、发布：五平台自动化，两套 tag 互不干扰

推 `desktop-v*` 标签触发 `.github/workflows/desktop-release.yml`，一次编译五个目标：Windows x64、Linux x64 / ARM64、macOS Intel / Apple Silicon。每个压缩包带可执行文件、README、截图、图标和同名 `.sha256`，全部成功后统一创建 GitHub Release；也支持在 Actions 页手动运行并填版本号。

内核发版仍用 `vX.Y.Z`，桌面端用 `desktop-v*`，两条版本线互不干扰——这个约定解决了"引擎和外壳不同步"的老问题：xfmpress 内核 12-17 刚发 0.4.25，桌面端同日独立发到 v1.1.0。

## 七、已知边界与下一步

诚实地说，第一版还有几处刻意收窄的地方：

- 工作区**只扫一级子目录**，不递归；
- 站点标题和主题用正则从配置里读，不加载 JS 模块，复杂表达式读不到会回退到目录名；
- 预览在系统浏览器里打开，不是窗口内嵌页面（因为 `xfm dev` 的页面由 Node 服务提供）；
- 启动自动装工具链依赖 winget / choco / Homebrew，Windows 与 macOS 之外只给手动提示。

下一步自然是把这些边界逐个拆掉：递归扫描、配置解析改用更稳的方式、预览内嵌。但更重要的是那条已经验证过的路线——**引擎保持纯 CLI，桌面端只做外壳，两端各自发版**。这比把业务逻辑重写一遍省心得多。

从零到可发布，一天，10 个提交。这不是对速度的炫耀，而是对架构选择的回报：当核心能力已经在一台可靠的引擎里，造外壳就只需要一个周末。
