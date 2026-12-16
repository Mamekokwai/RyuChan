---
title: MameKeyNote：把快捷键画在键盘上的可视化记录工具
description: 开源免费的快捷键可视化记录工具，Obsidian 插件 + Tauri 桌面端 + 在线编辑器三端一体：点键帽即可记录、修饰键分层、跨层搜索、纯矢量 PNG/SVG 出图、KLE 自定义配列导入，数据纯 JSON 本地存储。
pubDate: 2026-12-16T09:09
image: https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/mamekeynote-cover.png
draft: false
tags:
  - MameKeyNote
  - Obsidian
  - 快捷键
  - 开源
  - 工具
categories:
  - 工具
slug: mamekeynote
cover: E:\Pic\注释\mamekeynote-cover.png
summary: 开源免费的快捷键可视化记录工具，Obsidian 插件 + 桌面端 + 在线编辑器三端一体，点键帽记录、修饰键分层、矢量出图。
type: tutorial
Release Platform:
  - blog.nywerya.xyz

original: "E:/Github/MameKeyNote/README.zh-CN.md"
---

![MameKeyNote 快捷键可视化记录工具](https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/mamekeynote-cover.png)

**一句话**：MameKeyNote 是一个**快捷键可视化记录工具**——在键盘图上点按键，就能给不同软件记下各自的快捷键，支持修饰键分层、跨层搜索、纯矢量出图。Obsidian 插件、桌面端、在线编辑器三端一体，数据用纯 JSON 本地存储，开源免费。

## 📦 获取（三种方式，任选）

| 方式 | 入口 | 说明 |
| --- | --- | --- |
| **Obsidian 插件**（推荐） | 设置 → 第三方插件 → 搜索 **MameKeyNote** | 桌面端 + iOS / Android 移动端都可用 |
| **在线编辑器** | <https://mamekeynote.nywerya.xyz/> | 零安装，浏览器直接打开体验 |
| **Windows 桌面端** | [GitHub Releases](https://github.com/Mamekokwai/MameKeyNote/releases) | Tauri v2 轻量安装包（`.exe`） |
| 源码 | [github.com/Mamekokwai/MameKeyNote](https://github.com/Mamekokwai/MameKeyNote) | MIT 开源 |

## 🚀 快速上手（Obsidian，3 步）

1. 安装插件并启用。
2. `Ctrl + P` 打开命令面板，执行 **`MameKeyNote: 插入快捷键代码块`**，选一个 JSON 文件。
3. 笔记里出现键盘图，**点击任意键帽** → 录入操作名与分类 → 回车保存。

![命令面板一键插入快捷键图块](https://raw.githubusercontent.com/Mamekokwai/MameKeyNote/master/apps/web/public/demos/obsidian-command.gif)

引用块支持**双向实时编辑**：点键帽弹出编辑窗，保存后自动通过三方合并安全写回 JSON。

![笔记内点击键帽直接编辑](https://raw.githubusercontent.com/Mamekokwai/MameKeyNote/master/apps/web/public/demos/obsidian-edit.gif)

## ⚙️ 功能速查

| 功能 | 说明 |
| --- | --- |
| 修饰键分层 | `Ctrl` / `Shift` / `Alt` / `Meta` 固定顺序分层，同一按键在不同组合下记不同操作 |
| 跨层搜索 | 输入关键词高亮匹配键、收起无关层 |
| 矢量出图 | 纯矢量 SVG / PNG，`1x / 2x / 3x` 倍率、浅色 / 深色背景，一键复制高清图 |
| KLE 配列导入 | 支持 `keyboard-layout-editor.com` JSON（ISO 回车、旋转、装饰键），自动识别 `KeyboardEvent.code` |
| 双排模式 | 中文上 2 下 2 / 上 2 下 1，英文单词一上一下 |
| 紧凑 / 完整切换 | 默认隐藏无绑定的功能区，随时切换完整键盘 |
| 双语与字体 | 自动跟随系统 / 简体中文 / English，三处独立字体字号，设置存 `localStorage` 不污染数据 |

![实时搜索与悬停源码切换](https://raw.githubusercontent.com/Mamekokwai/MameKeyNote/master/apps/web/public/demos/obsidian-search-source.gif)

![紧凑模式切换与一键复制高清图](https://raw.githubusercontent.com/Mamekokwai/MameKeyNote/master/apps/web/public/demos/obsidian-export.gif)

## ✅ 它做什么 / ❌ 它不做什么

| ✅ 做 | ❌ 不做 |
| --- | --- |
| 可视化记录并编辑各软件的快捷键 | 不是截图/录屏工具 |
| 把快捷键图嵌入 Obsidian 笔记（`mamehotkey` 代码块） | 不是键盘改键工具（不映射按键，只记录） |
| 导出干净的高清键盘图用于文档/博客 | 不做云同步（数据本地 JSON，自己同步） |
| 纯 JSON 本地存储，随时可迁移 | 不收集任何数据 |

## 赞助

MameKeyNote 免费开源，赞助自愿、不影响功能：[Ko-fi](https://ko-fi.com/nywerya) / 微信赞赏（软件内「关于与更新 → 赞助项目」）。

---

以下是原理与设计说明（只想用起来的可以到此为止）。

## 为什么做成三端一体

核心是一套**无头纯 TypeScript 核心层**（`packages/core`）：100% 纯 TS，不依赖 React、Tauri 或任何 DOM API。界面组件（`packages/ui`）通过 `Storage` 接口注入持久化，因此**同一套引擎与界面**能同时跑在 Obsidian 插件、Tauri 桌面端和网页编辑器三个宿主里，双端（插件 / 桌面）都能独立完整地新建、重命名、复制、删除软件与编辑快捷键。

## 三个值得留意的设计

1. **安全合并**：笔记内编辑快捷键时走三方合并 + 外部修改冲突检测，损坏文件只读保护、绝不静默覆盖——这是数据纯 JSON 本地存储还敢于"双向实时编辑"的底气。
2. **出图是"生成的"不是"截的"**：SVG / PNG 直接由数据渲染，只拼接当前展开且未被筛选的层，不含按钮、搜索框、折叠箭头这些界面元素，所以图干净、分辨率无损。
3. **自定义配列可回退**：KLE 导入的自定义配列存在 `<dataDir>/layouts/`，缺失或损坏时自动回退 ANSI 87 并明确提示，不会让仓库打不开。

## 小结

如果你经常被"某个软件的快捷键到底按哪几个键"困扰，或者想给团队写一份干净的快捷键对照图，MameKeyNote 值得一试：Obsidian 用户装插件、其他人开网页版，零门槛；数据是你自己的 JSON，随时带走。

- Obsidian 插件页：<https://community.obsidian.md/plugins/mamekeynote>
- 在线编辑器：<https://mamekeynote.nywerya.xyz/>
- 源码与 Releases：<https://github.com/Mamekokwai/MameKeyNote>
