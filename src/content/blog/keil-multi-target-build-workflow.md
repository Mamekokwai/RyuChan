---
title: Keil 多目标编译配置与双分支合并工作流
description: 一份源码配两个 Keil Target：产品目标宏默认 0，测试目标单独定义，git merge 时不必手动删一行测试代码。含 uVision 配置表、VS Code 切换、命令行双目标校验。
pubDate: 2026-11-27T20:50
image: https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/keil-multi-target-20261127.png
draft: false
tags:
  - Keil
  - 嵌入式
  - Git
  - 编译配置
categories:
  - 嵌入式
slug: keil-multi-target-build-workflow
cover: E:\Pic\注释\keil-multi-target-20261127.png
summary: 用编译期宏 + Keil 双 Target 隔离测试行为与产品逻辑，test 合并回 main 时零冲突、不必删代码。
type: tutorial
Release Platform:
  - blog.nywerya.xyz

original: "[[开发/嵌入式/笔记/Keil_多目标编译配置与双分支合并工作流.md|Keil_多目标编译配置与双分支合并工作流]]"
---

![Keil 多目标编译配置与双分支合并工作流](https://pic.nywerya.xyz/pic/%E6%B3%A8%E9%87%8A/keil-multi-target-20261127.png)

**一句话**：测试行为不要硬改在分支代码里。把差异做成编译期宏，Keil 建两个 Target（产品 / 测试），源码完全同构——`test` 合并回 `main` 时一行测试代码都不用删。

## 四步速查

| 步骤 | 做什么 | 落在哪 |
| --- | --- | --- |
| 1 | 配置头文件里给测试宏兜底 `#ifndef … #define 0` | `include/ca51f_config.h` |
| 2 | 源码里用 `#if` / `#if !` 包裹测试差异 | 所有涉及分支的 `.c` |
| 3 | Keil 复制一个 Target，只改宏与输出目录 | `Options for Target` |
| 4 | 两边各编一次，都是 `0 Error(s), 0 Warning(s)` 就 `git merge` | — |

```c
/* 默认 0 = 产品模式；测试 Target 通过预编译宏传 1 */
#ifndef CA51_TEST_USB_NO_AUTO_OFF
#define CA51_TEST_USB_NO_AUTO_OFF 0
#endif
```

---

以下是完整配置与原理说明。

## 解决什么问题

嵌入式开发中经常遇到这类需求：

- `main` 分支是**正式产品固件**（例如：插电强制安全关机、禁止训练）。
- `test` 分支在联调时需要**测试专用行为**（例如：插电不关机，方便接电源长时间调试）。

如果把测试行为直接硬改在 `test` 分支的代码里，每次功能测完准备 `git merge test` 回 `main` 时，都必须手动把测试代码删掉，既容易漏删造成线上事故，也会让两分支长期产生合并冲突。

## 核心思路

**同一份源码 + 编译期宏开关 + Keil 多 Target（双目标编译）**：

1. **源码默认产品行为**：在全局配置头文件中将测试宏默认设为 `0`，所有测试差异用 `#if` / `#if !` 宏包裹。
2. **Keil 工程配置两个 Target**：
   - 默认产品目标（如 `CA51F`）：不定义测试宏（默认 `0`），输出到默认目录 `output/`。
   - 测试目标（如 `CA51F_Test`）：仅在该目标的预编译宏里定义 `CA51_TEST_USB_NO_AUTO_OFF=1`，输出到独立目录 `output/test/` 与 `lst/test/`，避免覆盖正式固件。
3. **Git 无痛合并**：`test` 和 `main` 代码完全同构，验证通过后可直接 `git merge`，无需手动删改任何测试代码。

## 一、代码层配置

### 1. 全局配置头文件设定默认值

在配置头文件（如 `include/ca51f_config.h`）中用 `#ifndef` 兜底，确保默认编译永远是正式产品版：

```c
/* 默认 0 = 产品模式（插电自动关机）；
 * Keil 的测试 Target 通过预编译宏定义 CA51_TEST_USB_NO_AUTO_OFF=1 启用插电不关机。 */
#ifndef CA51_TEST_USB_NO_AUTO_OFF
#define CA51_TEST_USB_NO_AUTO_OFF 0
#endif
```

### 2. 源码中使用条件编译

- 只在产品模式生效的逻辑用 `#if !CA51_TEST_USB_NO_AUTO_OFF` 包裹。
- 只在测试模式生效的逻辑用 `#if CA51_TEST_USB_NO_AUTO_OFF` 包裹。
- **Keil C51 注意事项**：如果某个 `static` 函数或 `static` 变量在其中一个 Target 下不再被调用，也要一并用 `#if !CA51_TEST_USB_NO_AUTO_OFF` 包裹，保证**两个 Target 都能达到 `0 Error(s), 0 Warning(s)`**。

```c
bit power_control_charging_prompt_active(void)
{
#if CA51_TEST_USB_NO_AUTO_OFF
    return 0;
#else
    return charge_lockout_prompt_active;
#endif
}
```

## 二、Keil uVision 多目标配置步骤

### 1. 新增测试 Target

1. 打开 `Project -> Manage -> Project Items...`（工具栏三色方块图标）。
2. 在左侧 `Project Targets` 中点击新建图标，新增目标（例如 `CA51F_Test`）。
3. 确认两个 Target 的源文件列表与头文件路径一致（或直接复制现有 `<Target>` 节点后修改差异项）。

### 2. 为测试 Target 配置独立宏与输出路径

切换到 `CA51F_Test` 后，打开 `Options for Target`（魔术棒图标）：

| 选项卡 | 配置项 | 产品目标（如 `CA51F`） | 测试目标（如 `CA51F_Test`） |
| --- | --- | --- | --- |
| **C51** | `Preprocessor Symbols -> Define` | 留空（或默认宏） | `CA51_TEST_USB_NO_AUTO_OFF=1` |
| **Output** | `Select Folder for Objects...` | `.\output\` | `.\output\test\` |
| **Output** | `Name of Executable` | `ca51f3` | `ca51f3_test` |
| **Output** | `Create HEX File` | 勾选 | 勾选 |
| **Listing** | `Select Folder for Listings...` | `.\lst\` | `.\lst\test\` |

> **提示**：把正式版设为工程里的**第一个 Target**（默认目标），别人拉取仓库直接打开编译时，默认产出就是正式产品固件，不会误烧测试版。

## 三、在 VS Code（Keil Assistant）中切换与编译

如果平时使用 VS Code 的 **Keil Assistant** 插件编译：

1. **重新加载工程**：修改 `.uvproj` 新增 Target 后，在左侧 `Keil UVision Project` 面板的工程名上 **右键 → Reload Project**（或重载 VS Code 窗口）。
2. **切换目标**：在当前 Target 节点（如 `CA51F`）上 **右键 → Switch Target**（或悬停点击右侧切换图标），选择 `CA51F_Test`。
3. **正常编译**：点击 Build / Rebuild，插件会自动把 `-t CA51F_Test` 传入 `UV4.exe`，生成测试版 `.hex`；出正式包时再切回 `CA51F`。

## 四、命令行一次编译并校验双目标

适合在提交或合并前验证两个 Target 均 `0 Error(s), 0 Warning(s)` 且产物哈希不同：

```powershell
# 重建正式产品目标 CA51F
Start-Process -FilePath "C:\Keil_v5\UV4\UV4.exe" -ArgumentList "-r","ca51f3.uvproj","-t","CA51F","-j0","-o","$env:TEMP\keil_prod.log" -Wait
```

```powershell
# 重建测试目标 CA51F_Test
Start-Process -FilePath "C:\Keil_v5\UV4\UV4.exe" -ArgumentList "-r","ca51f3.uvproj","-t","CA51F_Test","-j0","-o","$env:TEMP\keil_test.log" -Wait
```

```powershell
# 对比两个目标的 HEX 哈希，确认宏开关已生效
Get-FileHash ".\output\ca51f3.hex",".\output\test\ca51f3_test.hex" -Algorithm SHA256
```

两个哈希相同说明宏没生效——检查 `Define` 是否填在了另一个 Target 上。

## 五、日常 Git 工作流

1. 在 `test` 分支开发新功能，VS Code / Keil 切换到 `CA51F_Test` 编译烧录，享受插电不关机等测试便利。
2. 功能验证通过后，同时编一次 `CA51F` 和 `CA51F_Test`，确认两者都是 `0 Error(s), 0 Warning(s)`。
3. 直接将 `test` 合并到 `main`（`git merge test`），**无需手动删除任何测试代码**。
4. 发布/量产时始终使用默认目标 `CA51F` 产出的固件。

## 小结

这套做法的收益不在"省几次删除"，而在**分支语义变干净**：`test` 只承载新功能，不承载"临时改坏的行为"，所以合并永远不需要人工判断哪几行是补丁、哪几行是功能。代价是所有测试差异都必须走宏，写代码时多想一步。
