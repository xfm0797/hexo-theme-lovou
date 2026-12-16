---
title: 把 Hexo 收进一个窗口：HexoDesk 的初衷与进展
date: 2026-12-09 22:55:00
updated: 2026-12-09 22:55:00
categories: 作品
tags:
- 作品
- 开源
- Hexo
- Go
- Wails
- 桌面应用
---

# 把 Hexo 收进一个窗口：HexoDesk 的初衷与进展

> 一个用 Go + Wails v2 写的 Hexo 桌面管理器：安装后全程图形界面，新建站点 → 新建文章 → 预览 → 生成 → 部署，一个终端都不用开

仓库：[**github.com/xfm0797/hexodesk**](https://github.com/xfm0797/hexodesk)（MIT，v1.0.0，2026-11-28 发布）

---

## 一、初衷：Hexo 很好，但命令行不是所有人都能接受

Hexo 的命令行体验对开发者是享受——`hexo new`、`hexo g`、`hexo d`，干净、可脚本化。但对只是想写博客的人来说，它是四道门槛：装 Node、装 Hexo CLI、记住命令、在终端里切目录。

我已经做过 **HexoManager**（Tauri 2 + React + Rust），为什么又来一个 HexoDesk？答案在技术路线的选择上：

- <strong>HexoManager</strong> 是重前端路线：React + TypeScript 上)**，占 24,283 行，功能页面 16 个，适合把复杂管理做成工作台；
- **HexoDesk** 想验证的是另一条路：**Go 后端 + Web 前端 + 零 npm 构建链**。核心逻辑全在 Go 里，`internal/core` 不依赖 GUI 可独立测试，前端刻意写成零依赖静态页（`frontend/dist`，无 npm 无 Vite）。

两个项目回答同一个问题的两面：**Hexo 的桌面工具，最少需要多少前端框架？** HexoDesk 的答案是：不需要。

## 二、技术选型：Wails v2，而非 Fyne

开工前做了一张对比表，直接决定成败：

| 维度 | Wails v2 ✅ | Fyne |
| --- | --- | --- |
| 界面开发 | 复用 Web 前端（HTML/CSS/JS），Markdown 分栏预览、表格、表单非常自然 | Canvas 自绘，富文本/实时预览要大量自研 |
| 打包体积 | 复用系统 WebView（WebView2 / WKWebView / WebKitGTK），约 5–15 MB | 自带渲染层，体积更大 |
| Go 后端集成 | `Bind` 机制把 Go 方法直接暴露成 JS Promise，类型自动生成 | 回调/通道桥接，样板代码多 |

结论：**Wails v2 更适合富文本预览型工具**。复用系统 WebView 换来的小体积非常关键——一个装了才能用的博客工具，不该先让用户下载一个浏览器引擎。

## 三、进展：一天做出来的数字盘点

仓库 11-28 创建，**4 个提交全部在同一天完成**，连 CI 的 macOS 构建问题都是当天修掉的：

| 项 | 数值 |
| --- | --- |
| 提交数 | **4 个**（初始化 → CI 修复 → CI 修复 → 移除排查日志） |
| Go 代码 | **19 个文件，3,050 行**（含 5 个测试文件） |
| Go 测试 | **18 个**（`TestArticleLifecycle`、`TestRunnerCancel`、`TestResolveArticlePathBlocksTraversal` 等） |
| 打包脚本 | **6 个，197 行**（build / build-all / build-windows / build-macos / package-linux / package-macos） |
| CI | 三平台矩阵（Windows / macOS / Linux），tag 触发自动 Release 并上传产物 |
| 分发格式 | Windows 安装包（Inno Setup）/ macOS `.dmg` / Linux `.deb` + `.AppImage` |

## 四、关键设计：不阻塞、不破坏、不越界

**命令执行器（Runner）**：所有外部命令统一走 `internal/core.Runner`——`exec.CommandContext` 异步执行，UI 永不阻塞；stdout/stderr 按行扫描，通过 `task:log` 事件实时推到日志面板；Unix 下 `Setpgid`、Windows 下 `CREATE_NEW_PROCESS_GROUP`，取消时连同 npm/node 子进程一起终止；任务状态通过 `task:status` 事件推送。

**配置读写**：表单模式用 `yaml.Node` **原地修改**——保留原文件的注释、键顺序和未涉及的自定义配置，只覆盖界面暴露的字段；原始 YAML 模式写回前做语法校验并校验顶层必须是映射，非法配置拒绝写入；写入走「临时文件 + 原子重命名」，写一半断电也不会损坏配置。

**文章与路径**：新建文章直接生成带 front matter 的 Markdown，避免中文标题进入文件名；同时保留 `hexo new` / `hexo publish` 封装，草稿的「CLI 发布」按钮走 `hexo publish`。测试里专门钉死了 slug 生成、路径穿越防护、文章/草稿完整生命周期。

**依赖检测**：启动时检测 `node`、`npm`、`hexo`（含全局 npm prefix 与常见用户目录兜底），缺失时给中文安装引导和「一键安装 Hexo」按钮——**不内置 Node.js 运行时**，这是明确的边界，但至少不让用户对着报错发懵。

## 五、功能闭环

全程无命令行：

1. **新建站点**：选父目录和站点名 → 自动 `hexo init` → 打开
2. **新建文章**：填标题、文件名、日期、标签、分类 → 创建
3. **编辑**：左侧 Markdown、右侧实时预览 → `Ctrl/Cmd + S` 保存
4. **草稿**：新建、编辑、直接移动文件发布，或走 `hexo publish`
5. **站点配置**：表单改常用项；原始 YAML 模式改完整配置，保存前校验
6. **主题与插件**：输入包名安装（如 `hexo-theme-butterfly`），勾选设为当前主题
7. **构建与预览**：一键生成 / 启动预览（可配端口、自动开浏览器）
8. **部署**：先检查 `deploy.type` / `deploy.repo`，再一键部署
9. **日志**：底部抽屉实时显示任务输出，历史可查可复制，进行中的任务可取消

## 六、已知边界与下一步

诚实说清楚现状：

- **不内置 Node.js / Hexo CLI**，终端用户仍需先装好运行环境；
- **单站点操作**，批量管理多个 Hexo 站点是 HexoManager 的领域，两者定位不同；
- **仓库当前收的是 Go 后端、构建脚本与 CI**，README 中描述的零依赖静态前端（`frontend/dist`）需要单独就位——这是接下来要补齐的一环；
- **macOS CI** 曾因 Go 版本导致 wails CLI 缺少 `LC_UUID` 无法执行，已切到 Go 1.24.x 修复。

下一步：

1. 补齐并纳入零依赖静态前端，让仓库克隆下来就能构建出完整 GUI；
2. 增加 latest.json 自动更新，与 HexoManager 的更新链路对齐；
3. 把 HexoManager 里好用的 front-matter 模板功能移植过来。

仓库：[**github.com/xfm0797/hexodesk**](https://github.com/xfm0797/hexodesk) —— 4 个提交、18 个测试，把 Hexo 收进一个窗口的第一次尝试。
